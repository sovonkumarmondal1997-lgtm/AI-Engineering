# Reproducible investigation of a tiny RV32I instruction sequence

**File:** `Projects/01-trace-a-tiny-instruction-sequence-in-a-simulator.md`  
**Version:** 1.0  
**Discipline:** Computer Fundamentals  
**Stage:** Computer & Digital Foundation  
**Category:** Computer Hardware and Processor Architecture  
**Module:** 04 — CPU Organization and Instruction Execution  
**Phase:** F — Assessed project

## 1. Project brief

A processor must produce the correct architectural state for the instructions it executes. In engineering, observing a plausible output is not enough: you must establish the initial conditions, predict the behavior independently, observe the actual process, check invariants, and repeat the test. In this project you will validate a small supplied program that reads two 32-bit integers, chooses a path based on equality, computes and stores two results, reads them back, and attempts a write to the zero register.

The project is a small, controlled processor-validation investigation. It integrates instruction reading, binary representation, arithmetic, logic, state transitions, memory addressing, control flow, execution timing, and architecture compatibility. It does not require writing new assembly instructions, implementing a CPU, running foreign machine code directly on the host, or benchmarking hardware. The results apply to this fixture and the documented environment, not to every RISC-V processor.

### 1.1 Start and finish conditions

Read [Projects/README.md](README.md) before starting; use [Labs/README.md](../Labs/README.md) as the common operational and safety procedure. Review [project-acceptance-criteria.md](project-acceptance-criteria.md) before doing the work and apply it after preparing evidence. If that file has not yet been developed, its twelve acceptance areas are summarized in section 9; do not invent a completed evaluation. Record your progress in [learning-notes.md](../learning-notes.md). This project is not a replacement for the independent lab or the separate final module gate.

| Entry requirement | Evidence to retrieve |
|---|---|
| Theory lessons 01–04 | CPU, datapath, architectural state and ISA boundary |
| Theory lessons 05–09 | Four instruction formats, offsets, trace and assembly reading |
| Theory lessons 10–14 | CPI/IPC, pipeline and hazards, ILP and threads |
| Theory lessons 15–16 | ISA families, execution mode and compatibility |
| [Guided lab](../Labs/01-trace-a-tiny-instruction-sequence-in-a-simulator-guided-lab.md) | G and its controlled data variation, actual evidence |
| [Independent lab](../Labs/02-independent-practice-and-evidence.md) | I, independent prediction, actual run and reset-separated repeat |
| Safety and evidence | Setup gate at 2 independently; both vetoes clear before execution |

If a required prerequisite is weak, revisit the corresponding lesson and solve a fresh problem before proceeding. If actual simulator access is unavailable, do the paper portion and label live criteria pending. Do not award yourself a project grade from the answer key.

### 1.2 Learning objectives and scope

By the end you should independently be able to:

- Translate a written functional contract into expected results and a finite test plan.
- Interpret the supplied R/I/S/B instructions, reconstruct signed immediates, and verify all raw instruction words and byte offsets.
- Predict both dynamic paths and explain every architectural update, including a discarded write to x0 and an arithmetic wrap.
- Configure an authorized educational simulator, verify initialization, manually observe each executed instruction, and preserve the actual evidence.
- Check effective addresses, little-endian representations, control-flow decisions, unchanged inputs, and memory readback.
- Repeat a run from a verified initial state and identify the first discrepancy rather than forcing a match.
- Calculate model-scoped performance quantities and explain pipeline hazards without extrapolating to real silicon.
- Explain ISA and ABI compatibility; submit a reproducible report that another reviewer can inspect.

## 2. Environment, model and safety

### 2.1 Required tools

An authorized computer capable of running a compatible Ripes release v2.3.0 or later; its RV32 single-cycle model with all optional ISA extensions disabled; a learner-owned local workspace; Markdown or a spreadsheet/notebook for evidence; optional calculator after manual reasoning. No C compiler, paid cloud account, native assembly execution or hardware acquisition is required. Use the official distribution and platform-admission checks in the laboratory README; the experimental browser build is an alternative only if all required features work and you can save evidence. Do not assume that a release supports your host architecture, OS, or every interface feature. If the required model or evidence capability is missing, stop at the paper phase and record U with the reason.

| Property | Contract for mandatory runs |
|---|---|
| ISA | Ratified RV32I base integer v2.1 |
| Model | Ripes RV32 single-cycle, not ISS or incomplete hazard-handling model |
| XLEN | 32 bits; x0–x31, x0 always reads zero |
| Instructions | 4 bytes each, optional extensions including C and M off |
| Data | Four synthetic naturally aligned 32-bit words; little-endian |
| Arithmetic | Modulo 2^32, with signed interpretation explicitly labeled |
| Status flags | N/A for general integer condition flags; BEQ compares register values |
| Entry | P = actual program entry byte address, verified for each run |
| Base | B = actual address of `values` in mapped data memory; x5=B |
| Stop | PC=P+52 before executing the sentinel |
| Bound | At most 13 completed instruction steps per mandatory run |

Notation: R[xn] denotes the current 32-bit register value; M32[a] is the word at byte address a; EA is effective address; T/N mean branch taken/not taken; `—` means no applicable action; U means unknown/unavailable and requires a reason. P and B are symbols, not assumed absolute addresses. Relative offsets are decimal byte counts unless stated; actual addresses and bit patterns are written in hex. Preserve both the relative path and actual PC in your evidence. All reference results in this document are supplied or derived, never observations.

### 2.2 Safety and evidence contract

Use only the supplied nonprivileged instructions, synthetic data and an authorized environment. No real host-memory accesses, other processes, devices, MMIO, firmware/BIOS, privileged operations, system calls, administrator changes or native execution of the fixture. Do not bypass platform restrictions. Confirm that P through P+55 and B through B+15 are valid, aligned, separate mapped instruction/data regions in the selected simulator, with no address overflow or device overlap. If an unsupported instruction, trap, unexpected PC, invalid memory address or unclear model appears, stop immediately and retain the evidence. Do not use automatic run or auto-clock in the mandatory experiment. Never continue beyond the sentinel to see what happens.

Keep original curriculum files unchanged. Use a separate workspace, synthetic values only, and redact incidental private identifiers from screenshots without modifying numeric evidence. The evidence codes are S (supplied fixture/specification), D (derived prediction/calculation), O (actual observation with date, run ID, context and evidence), and U (unknown/unavailable plus reason). A value in an answer key, a reference evaluator, or a screenshot mock-up is never O. A correct paper solution cannot substitute for a live simulator run.

## 3. Functional contract and experiment design

Define the two input words as a=M32[B] and b=M32[B+4]. Both are 32-bit bit patterns. Let d=(a−b) mod 2^32, let y=(a+b) mod 2^32 if d=0 and y=a OR b otherwise, and let z=(d−1) mod 2^32. The expected architectural behavior is:

| Location | Contract |
|---|---|
| x6, x7 | a, b |
| x8 | d |
| x9 | y |
| x10 | z |
| M32[B+8], M32[B+12] | y, z |
| x11, x12 | y, z read back from memory |
| x0 | 0, even after an attempted write of (y+1) mod 2^32 |
| x5 | B, unchanged |
| M32[B], M32[B+4] | a, b, unchanged |
| PC | P+52 before marker executes |

All other architectural registers hold their initial values. Stores are permitted only at B+8 and B+12; this is a test of the instruction/address evidence and inspected synthetic memory, not a scan of the entire address space. The conditional instruction checks d=0 rather than a condition-flags register. The two input words are equal exactly when their 32-bit difference is zero modulo 2^32. The supplied always-true `beq x0,x0,save` is a deliberate B-format teaching example; an unconditional jump would generally be preferable for unconditional transfer in normal RISC-V code. Do not alter it in this project.

### 3.1 Fixture P1 (unequal)

Use this exact listing. `.data` and `.text` designate sections; `.word` initializes synthetic data. Labels mark addresses and occupy no instruction word themselves. The final `addi x0,x0,0` is an ordinary marker, not a halt.

```asm
.data
values: .word 9, 5, 0, 0
.text
lw x6, 0(x5)
lw x7, 4(x5)
sub x8, x6, x7
beq x8, x0, equal
or x9, x6, x7
beq x0, x0, save
equal:
add x9, x6, x7
save:
sw x9, 8(x5)
addi x10, x8, -1
sw x10, 12(x5)
lw x11, 8(x5)
lw x12, 12(x5)
addi x0, x9, 1
stop:
addi x0, x0, 0
```

### 3.2 Fixture P2 (equal)

Create a separate learner-owned copy. Replace only the `.word` line with `values: .word 5, 5, 0, 0`. Keep all instructions and labels identical. The following is the full listing for convenience; it is not a new instruction sequence.

```asm
.data
values: .word 5, 5, 0, 0
.text
lw x6, 0(x5)
lw x7, 4(x5)
sub x8, x6, x7
beq x8, x0, equal
or x9, x6, x7
beq x0, x0, save
equal:
add x9, x6, x7
save:
sw x9, 8(x5)
addi x10, x8, -1
sw x10, 12(x5)
lw x11, 8(x5)
lw x12, 12(x5)
addi x0, x9, 1
stop:
addi x0, x0, 0
```

Both cases start with x0=0, x5=B, x6–x12=0. Record actual initial values of other registers; tool defaults such as a stack pointer need not be zero and are not read by these instructions. The two output words start at zero. Data changes alone must not change the static instruction bytes.

| Run ID (suggested) | Inputs at B, B+4 | Outputs before execution | Purpose |
|---|---|---|---|
| P1-01 | 9, 5 | 0, 0 | Unequal branch path |
| P2-01 | 5, 5 | 0, 0 | Equal branch path, arithmetic wrap |
| P1-02 | 9, 5 | 0, 0 | Required reset-separated repeat |

Use fresh initialized sessions or verified reset/reloads. Record actual address mappings for each; if P/B change, explain and compare equivalent relative paths and base-relative state. Do not carry over computed output words or registers. Extra retests have new IDs. The independent fresh input case from the acceptance rubric is a transfer check, not a substitute for P1, P2 or the P1 repeat.

## 4. Implementation milestones — work with the reference key closed

The order is intentional: contract → static review → independent prediction → actual simulation → invariant/repeat test → analytical supplement → report. Use the key only after your independent predictions have been recorded. If you need a worked trace to proceed, label that attempt guided and later demonstrate independence on a fresh input. The following directions define outputs, not pre-filled results.

### Milestone 1 — Charter and architecture model

Create a short charter that states the objective, fixture IDs, environment, safety and stop boundaries, functional contract, acceptance tests and source provenance. Explain that the host runs the simulator as software while the simulated core obeys the RV32I ISA. A model of a core is not a claim about a physical CPU's gates, pipeline, clock frequency or performance.

Draw your own CPU block diagram; show the PC, instruction memory, decoder/control, register file, immediate generator, ALU, data memory, next-PC selector and writeback selector. The following scaffold identifies component relationships, not a complete circuit diagram. Redraw it and annotate the data and control paths for a load, a store and a branch.

```text
Instruction and control path:
  PC --> instruction memory --> instruction --> decoder / control
                                      |                 |
                                      v                 +--> mux selects,
                           register indices / immediate     write enables
                                      |
Operand and data path:                v
  register file --> rs1 ------------> ALU / compare <-- operand mux
       |                                  |                 ^    ^
       +--> rs2 --------------------------------------------+    |
       |                                  |                  immediate
       +--> store data --> data memory <--+ ALU address
                              |           |
                         load result      +--> arithmetic result
                              |                    |
                              +--> writeback mux <-+
                                       |
                                       v
                              register file (rd)

Next-PC path:
  PC --> PC+4 -------------> next-PC mux --> next PC --> PC (clock edge)
   |                              ^  ^
   +--> PC+signed displacement ---+  |
                       branch condition / control
```

Conceptual data routes: `lw` uses a base and signed offset to form an address, then selects loaded data for writeback; `sw` uses the same address mechanism and a second register as write data, without rd writeback; BEQ uses two register operands to select a PC, without writing a register or data memory. The drawing omits details such as clock distribution and signal widths. The PC target calculation is distinct from a data-memory address. An IR may be an internal implementation element, not an RV32I architectural register. Do not draw RFLAGS/NZCV as part of this ISA.

Exit artifact: charter, architecture diagram, explanation and setup admission evidence.

### Milestone 2 — Static review and setup

Use [lesson 05](../05-opcodes-operands-and-machine-code.md), [lesson 06](../06-load-store-arithmetic-logic-and-branch-instructions.md), [lesson 07](../07-memory-addressing-and-addressing-modes.md) and [lesson 09](../09-assembly-language-reading-without-writing-programs.md). On paper annotate every executable line with purpose, source/destination, immediate or label, and memory action. Identify the exact offsets of `equal`, `save` and `stop`; count all instruction words including the marker. Distinguish `.word` data and label declarations from instruction encodings.

Follow all seven common steps from the laboratory README. Specifically:

1. Record host OS/architecture, tool version/build, official release source, model and disabled extensions. Select the correct single-cycle RV32 model. Use assembly input and the supplied source; verify assembly success and instruction count/spacing. If `.word` comma lists are rejected in an otherwise compatible release, use separate `.word` directives only if the resulting data words are verified and the adaptation is documented; never silently change an instruction.
2. Inspect the program view and data-memory section. Locate actual P and B; confirm alignment, section boundaries, initialized words and label offsets. The tool may display decimal values or ABI aliases rather than the raw register names. Compare the actual indices and bits.
3. Set x5=B through the documented register initialization facility and x6–x12=0. Reset/reload and reverify PC=P, x0=0, x5=B and all initial data. Record other registers as actually displayed; do not presume they are zero.
4. Verify the static code layout and record the raw assembled words. Decode `sub`, `addi x10`, `sw x10`, and `beq x8` manually before checking the reference key. Decode by isolating the fields, reconstructing the immediate, sign-extending it if relevant, and deriving the target/address. The other words must also be checked against the assembly view and reference static table before the actual run.
5. Preserve your independent decoding attempts separately before corrections. On any mismatch, resolve encoding/model/layout first; do not execute questionable code. If the simulator cannot show raw words or equivalent verifiable information, record the blocker instead of guessing.

| Offset | Mnemonic and operands | Format | Sources / destination | Immediate or target | Raw word / bytes | Match to assembled display / evidence |
|---|---|---|---|---|---|---|
| ___ | ___ | ___ | ___ | ___ | ___ | ___ |

Copy the row for every static word. For the four manual decodes, include full 32-bit binary fields, opcode, funct3, funct7 if applicable, register indices, immediate pieces, sign extension, effective target/address interpretation and little-endian bytes. A reference table is available in section 10 after the independent work. Do not treat a disassembler's text alone as manual field decoding.

Exit artifact: source listings, static table, four independent manual decodes, tool layout/initialization records.

### Milestone 3 — Independent predictions for P1 and P2

Use the contract to calculate final state without stepping the simulator. Then use the instruction sequence to produce a second, independent trace for each input. Write arithmetic as both decimal reasoning and 32-bit hex, and show the OR calculation in binary. For P2 explain the signed and unsigned interpretation of a modular result. Do not infer any flags. Record both predictions with date and order of attempt, then compare them against each other before opening any reference answers.

For each executed instruction, use its current PC, read operands from the current predicted state, calculate EA for a memory operation or target for a branch, predict register and memory updates, and calculate next PC. Copy the prior state forward except for specified changes. Record when a register write leaves the same bits and when a write is suppressed by x0. A branch target is current PC plus the signed displacement, not the fall-through PC plus displacement. Identify skipped static offsets; do not give them fabricated executed rows. Stop at the marker address, not after executing it.

| Dynamic step | PC before (relative / actual) | Raw word / instruction | Inputs and EA or target | Expected write / hold | Expected memory action | T/N or — | Expected next PC |
|---|---|---|---|---|---|---|---|
| ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ |

| Final state item | Contract result (D) | Trace result (D) | Agree? | Explanation |
|---|---|---|---|---|
| x0, x5, x6–x12 (one row per register) | ___ | ___ | ___ | ___ |
| M32[B], M32[B+4], M32[B+8], M32[B+12] (one row per word) | ___ | ___ | ___ | ___ |
| PC, executed offsets and dynamic count | ___ | ___ | ___ | ___ |

Record initial and final little-endian bytes for each word. Use four bytes per word, low-order byte first. Check that each store writes exactly the intended address and that the two loads of output words use the corresponding address. Identify which register-producing instructions are never executed in each path. If contract and trace differ, preserve both, locate the first wrong assumption and correct before executing.

Exit artifact: two timestamped independent predictions, arithmetic, expected byte tables, branch paths and final-state cross-check. No actual observation is required to complete this prediction phase.

### Milestone 4 — Actual simulator execution and comparison

Before every run, use the verified setup of milestone 2. Capture actual initial PC/register/data state and counter values where available. Use manual clock steps only, checking PC before every step. The marker at P+52 must not execute. At most thirteen completed steps are permitted; if the boundary is not reached, stop. Check after each step that the instruction completed as intended; if the tool exposes a different notion of stepping, determine the model's behavior before continuing. Never assume animation is an instruction-retirement event.

Record the observed state separately from the prediction. At minimum collect evidence at initialization, a load, each store, conditional branch, attempted x0 write and final state; add further observations sufficient to substantiate every trace row and the skipped paths. For each data access, inspect the appropriate memory address and word view (and bytes if available). For the x0 check, record the instruction at P+48 and x0 before/after, not merely a zero at initialization. Retain the executed PC sequence. If a signal is not available, label it U and explain its predicted semantics separately. An absent signal display is not an observed zero.

| Step | Actual pre-PC / word | Actual source values / EA | Actual reg write or hold | Actual data read/write | Actual T/N / next PC | Difference vs prediction | Evidence ID |
|---|---|---|---|---|---|---|---|
| ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ |

Use this table for P1-01, P2-01 and P1-02. Compare each observed row to the corresponding prediction. If mismatched, preserve the earliest mismatch and initial state, stop safely, diagnose and correct. Do not discard a failed run. Record counter endpoints before and after the measured interval, not after an extra step. Do not use reverse stepping to manufacture a different historical observation; if you inspect a previous state using reverse, document it distinctly and preserve the original run.

Exit artifact: two complete actual traces with evidence references, initial/final snapshots and comparison log, or explicit U/pending reason.

### Milestone 5 — Negative tests, invariants and repeatability

An invariant is a property that must hold despite the allowed differences between inputs. For P1 and P2 evaluate each of these tests independently. A correct final answer is insufficient if a wrong path temporarily performed an architectural store or a required step was skipped.

| Invariant | Required inspection | Expected | Actual / evidence / status |
|---|---|---|---|
| x0 protected | Before/after P+48; attempted result | x0 stays zero | ___ |
| Base protected | x5 before/after each run and relevant steps | x5=B | ___ |
| Inputs preserved | B and B+4, store audit | Original words unchanged | ___ |
| Output addresses | Every store and corresponding bytes | B+8 and B+12 only | ___ |
| Readback | x11/x12 vs output words | Same 32-bit patterns | ___ |
| Control flow | Actual PC and operands at branches | Correct T/N, skipped offsets not executed | ___ |
| Always-true branch | P1's second branch | Taken | ___ |
| Marker excluded | Last actual step and next PC | P+52 before executing marker | ___ |
| Unrelated state | Relevant register and synthetic memory audit | No unauthorized architectural change | ___ |
| Flags | Trace notes | N/A | ___ |

Repeat P1 using a fresh session or documented reset/reload. Explicitly restore both initial inputs and both zero output words; reset x6–x12 and verify x5=B and PC=P. Capture a new initial snapshot and separate complete run trace. Compare required register/word states, relative executed PC sequence, branch results and dynamic count with P1-01. A different P/B can be normalized only if the mapping remains valid and the difference is documented; record x5 against the actual B in each run. Do not assert identical absolute addresses if they moved. Verify and record actual counter definitions, but exact counters are not a substitute for architectural state.

| Comparison item | P1-01 observed | P1-02 observed | Equivalent? / evidence |
|---|---|---|---|
| Initial state and configuration | ___ | ___ | ___ |
| Relative PC path and branch outcomes | ___ | ___ | ___ |
| Per-step register and memory effects | ___ | ___ | ___ |
| Final state, readbacks and invariants | ___ | ___ | ___ |
| Count and measurement boundary | ___ | ___ | ___ |

Do not claim reproducibility if either run lacks actual evidence. A repeated incorrect result is reproducible but not correct. A correct result with unknown prestate is not a valid controlled repeat.

Exit artifact: completed invariant matrix for all runs, P1 repeat evidence and discrepancy/retest log.

### Milestone 6 — Analytical supplement

Use [lesson 10](../10-clock-cycles-frequency-cpi-and-ipc.md) and [lesson 11](../11-instruction-pipelining-and-hazards.md). For both mandatory paths calculate static word count (including marker), dynamic count N (excluding marker), ideal single-cycle active cycles C=N, CPI=C/N and IPC=N/C. Record actual raw statistic values and compute deltas only over matching boundaries; if unavailable or differently defined, record U or explain the mismatch. For the actual counts use the actual trace, not the ideal equation. Do not report physical frequency or execution time from simulator clock controls.

| Run | Static words | Dynamic N (D / O) | Raw cycles start / end (O) | Raw retired start / end (O) | Ideal C, CPI, IPC (D) | Measured interval / limitations |
|---|---|---|---|---|---|---|
| P1-01 | ___ | ___ | ___ | ___ | ___ | ___ |
| P2-01 | ___ | ___ | ___ | ___ | ___ | ___ |
| P1-02 | ___ | ___ | ___ | ___ | ___ | ___ |

Separate hypothetical calculation: a processor retires 300 million instructions at CPI 1.5 and constant 2.5 GHz. Derive total cycles, CPU execution time and IPC with units; do not use this as the project's observed runtime.

Draw an ideal IF–ID–EX–MEM–WB schedule for four independent instructions assuming single issue, equal stage cycles, no hazards and separate access resources. Compute fill/drain and finite-interval CPI/IPC. Identify the RAW dependency from the second `lw` to `sub` in the project; explain why forwarding may not remove an immediate load-use delay in a classic pipeline. Identify a control hazard at BEQ and explain that incorrect-path work must not change architectural state. Explain ILP and how independent instructions could overlap when dependencies and resources permit. Do not estimate the total actual project pipeline cycles without a specified model and validated boundary.

**Optional pipeline comparison:** only if the installed version offers the full five-stage model with forwarding and hazard detection. Reset and reinitialize the same fixture, then inspect architecture state and stage/retirement information. Fetch PC=P+52 does not prove that all preceding instructions have retired; older stores and writeback can still be pending. Use a bounded manual investigation (at most 80 cycles), and confirm preceding instructions complete/retire and state settles before counting the pre-marker path. If the simulator handles end-of-program or marker execution differently, record it; do not count the marker or treat fetch PC as retirement. If the boundary cannot be observed safely, stop and mark the comparison inconclusive. Compare final architectural state only for the required interval; optional cycles are not a benchmark. Never use an intentionally incomplete hazard-handling model as the correctness baseline. Optional success is not an acceptance requirement.

Exit artifact: performance calculations with units, pipeline timing diagram and hazard explanations, optional comparison only if actually done.

### Milestone 7 — Technical report and acceptance

Use [lesson 15](../15-x86-64-arm64-and-risc-v-risc-cisc-intuition.md) and [lesson 16](../16-32-bit-64-bit-and-instruction-set-compatibility.md). Explain why an x86-64 or Arm64 host can run a compatible simulator that represents RV32I state, but does not thereby natively execute RV32I instructions. Native binary compatibility depends on ISA, mode, extensions, OS, ABI, executable format and dependencies; 32-/64-bit width alone is insufficient. The same ISA can have different microarchitectures; do not infer hardware latency or energy from the model. Relate this to later deployment checks for native ML libraries and container artifacts without installing anything.

Produce a report with the following structure. Keep actual evidence paths relative to your workspace and provide enough context for another reviewer to reproduce the investigation.

| Report section | Required content |
|---|---|
| Objective and scope | Charter, contract, exclusions, safety boundaries |
| Environment and provenance | Run IDs, date, tool version/source, host, model/extensions, P/B, admission checks |
| Model and instruction layout | Datapath diagram, initial state, source, all static words, four manual decodes |
| Predictions | Original independent contract results, both complete traces, bit and address math |
| Actual execution | All actual traces with state/evidence references; U if unavailable |
| Comparison | Initial/final register/memory snapshots, both branch outcomes, invariant matrix |
| Reproducibility | Reset-separated P1 repeat and comparison |
| Diagnosis | First discrepancy, causes, correction, retest and remaining limitations |
| Analysis | Counts, CPI/IPC, hypothetical CPU time, pipeline diagram and hazard explanations |
| Compatibility | Host/simulator distinction, ISA/ABI/mode and architecture checks |
| Conclusion and review | Evidence-supported findings, unresolved issues, acceptance record and next-step readiness |

For your report cite the ISA specification (R1), official simulator distribution/introduction/release documentation (R6–R8) and relevant performance reference (R12) from the module source register. Record the actual sections/version accessed; do not copy an unsupported reference or claim it proves your run. Complete one independent project note and evidence index in the learning notebook. Apply the rubric only after the report is prepared; no grade is assigned automatically.

## 5. Reproducibility and evidence worksheets

Store learner work outside the curriculum tree. Suggested names (not required new instructional files): `P1-prediction.md`, `P2-prediction.md`, `P1-observed.csv`, `P2-observed.csv`, `P1-repeat-observed.csv`, `run-manifest.md`, `architecture.svg` (or text diagram), `review.md`, `project-report.md`, and an evidence folder. Equivalent notebook sections are acceptable. Do not name nonexistent files as evidence; record U and a reason until created.

### 5.1 Run manifest (one per actual attempt)

| Field | Entry |
|---|---|
| Run ID / date / fixture / attempt order | ___ |
| Listing identity / source version / changes | ___ |
| Host OS / architecture / tool version / official distribution source | ___ |
| Model / ISA / enabled extensions / layout | ___ |
| Actual P / B / ranges / alignment / data-section evidence | ___ |
| Initial PC, x0, x5, x6–x12 and other registers | ___ |
| Initial four words and byte representations | ___ |
| Static layout, label offsets, raw words and marker | ___ |
| Prediction record / time before key access | ___ |
| Stop boundary / actual executed count / counter start/end | ___ |
| Actual traces / snapshots / invariant record | ___ |
| Reset/reload method / previous run reference | ___ |
| Discrepancy record / redactions / limitations | ___ |
| Status (unassessed, pending, reviewed) | ___ |

### 5.2 Full-state audit (repeat for each run)

| Location | Expected initial (D/S) | Observed initial (O or U) | Expected final (D) | Observed final (O or U) | Evidence / comparison |
|---|---|---|---|---|---|
| PC | ___ | ___ | ___ | ___ | ___ |
| x0 | ___ | ___ | ___ | ___ | ___ |
| x5 | ___ | ___ | ___ | ___ | ___ |
| x6 | ___ | ___ | ___ | ___ | ___ |
| x7 | ___ | ___ | ___ | ___ | ___ |
| x8 | ___ | ___ | ___ | ___ | ___ |
| x9 | ___ | ___ | ___ | ___ | ___ |
| x10 | ___ | ___ | ___ | ___ | ___ |
| x11 | ___ | ___ | ___ | ___ | ___ |
| x12 | ___ | ___ | ___ | ___ | ___ |
| Other registers (attach individual comparison) | ___ | ___ | ___ | ___ | ___ |
| M32[B+0] | ___ | ___ | ___ | ___ | ___ |
| M32[B+4] | ___ | ___ | ___ | ___ | ___ |
| M32[B+8] | ___ | ___ | ___ | ___ | ___ |
| M32[B+12] | ___ | ___ | ___ | ___ | ___ |

| Word address | Initial bytes expected / observed | Final bytes expected / observed | Evidence / match |
|---|---|---|---|
| B+0 | ___ | ___ | ___ |
| B+4 | ___ | ___ | ___ |
| B+8 | ___ | ___ | ___ |
| B+12 | ___ | ___ | ___ |

### 5.3 Evidence index and discrepancy log

| Evidence ID | Run ID | S/D/O/U | Description and relative file path | Linked trace step / criterion |
|---|---|---|---|---|
| ___ | ___ | ___ | ___ | ___ |

| Run ID / first divergence | Expected | Actual / evidence | Cause or hypothesis | Corrective action | New run ID / outcome |
|---|---|---|---|---|---|
| ___ | ___ | ___ | ___ | ___ | ___ |

A blank discrepancy table is not proof of agreement. Only after actual row-by-row review may you record “no discrepancies observed” with the relevant run IDs and evidence. If no run occurred, explicitly mark U, not “none.” Do not overwrite original predictions or observations; preserve revisions and link to retests.

## 6. Troubleshooting and safe recovery

| Symptom | First check | Corrective action / limit |
|---|---|---|
| Assembly rejected or unexpected word length | Model, C extension, version, operand syntax | Restore required RV32I selection, reassemble; stop if unresolved |
| Load produces unexpected data | x5=B, section mapping, byte offset, initial words | Verify initial state; do not substitute an arbitrary address |
| Wrong SUB result | Operand order, 32-bit truncation | Recalculate rs1−rs2; compare hex patterns |
| Wrong branch target | Current PC, sign extension, B-format immediate fragments | Verify label offset and 4-byte spacing; distinguish target from fall-through |
| OR confused with addition or XOR | Individual bit positions | Recompute bitwise truth table, do not change program |
| Store/readback mismatch | EA, source register, memory width and endian order | Inspect correct synthetic word and bytes; retain mismatch |
| −1 displayed as 4294967295 | Signed versus unsigned interpretation | Both equal 0xFFFFFFFF in 32 bits |
| x0 appears changed | Actual register index and selected model | Stop, recheck; do not accept altered architectural x0 |
| Repeated output differs | Restore four words, x5, x6–x12 and PC | Record first divergence and reinitialize in new run |
| Instruction count differs | Static vs dynamic, sentinel exclusion, counter interval | Compare actual executed PC sequence and raw counter deltas |
| UI does not expose needed evidence | Release/model capability, approved alternative | Mark practical gate pending if unresolved; do not invent observation |
| Trap, unsupported instruction, unexpected mapped address | Safety boundary and actual PC | Stop; preserve evidence and diagnose without bypass or unsafe experiments |

Root-cause discipline: distinguish an observed discrepancy from a hypothesis. Identify the earliest differing state rather than only comparing final x11/x12; test one correction at a time; record the changed setup; re-run the original fixture from verified initial state. A correction to a prediction does not justify modifying the observed evidence.

## 7. Submission checklist

- [ ] Original P1 and P2 listings and exact static layout evidence.
- [ ] Four independent manual decodes, signed immediate and byte-order reasoning.
- [ ] Independent predictions for both input pairs, recorded before reference key consultation.
- [ ] Actual traces and initial/final register, memory and branch evidence for P1 and P2.
- [ ] Verified reset-separated P1 repeat with separate run manifest and trace.
- [ ] Invariant matrix including x0 attempted write, x5, input words, store addresses, readback, skipped path and marker exclusion.
- [ ] Counter boundaries, scoped CPI/IPC calculations, separate hypothetical CPU time, pipeline/hazard explanation.
- [ ] Datapath diagram, ISA/ABI and host compatibility explanation.
- [ ] Source provenance, evidence index, discrepancy log and retained corrections/retests.
- [ ] Final report, independent project note and acceptance review.

An unchecked mandatory item remains pending. No optional pipeline experiment can compensate for missing actual baseline evidence.

## 8. Independent defense and transfer

With the report and key closed, explain why the equality branch compares x8 with x0 rather than status flags, how a discarded x0 destination differs from a skipped instruction, and how the two stored words are read back. Explain the effect of changing inputs without changing the instruction bytes. A reviewer should select one instruction and ask for its operands, exact effective address or next PC, state update and invariant implications. Then use the fresh input case prescribed in the acceptance rubric; predict from the contract, explain the branch path and wrap behavior, and compare only after recording the independent attempt. No new assembly program is needed. If the key was consulted, record guided performance and repeat with an independently selected fresh safe pair. Do not use arbitrary memory addresses or change the fixture instructions.

## 9. Acceptance requirements

Apply the detailed [project acceptance criteria](project-acceptance-criteria.md). The roadmap uses the inherited scale 0=absent/incorrect, 1=guided/partial, 2=independently correct with evidence and explanation. All twelve criteria require 2 (24/24) and both safety/evidence-integrity vetoes must be cleared. No averaging or compensation; any pending mandatory criterion blocks acceptance. The following is an index, not the full rubric and not assigned learner scores.

| ID | Area | Status / evidence (learner entry) |
|---|---|---|
| A1 | Scope, ISA and environment | ___ |
| A2 | Datapath/state model | ___ |
| A3 | Initial states and static layout | ___ |
| A4 | Manual machine-code decoding | ___ |
| A5 | P1 trace prediction and run | ___ |
| A6 | P2 trace prediction and run | ___ |
| A7 | Address and memory correctness | ___ |
| A8 | Control and state invariants | ___ |
| A9 | Reproducibility and discrepancy diagnosis | ___ |
| A10 | Performance and pipeline reasoning | ___ |
| A11 | Architecture/compatibility explanation | ___ |
| A12 | Evidence quality and independence | ___ |

Safety veto: pending until reviewed. Evidence-integrity veto: pending until reviewed. Unsafe or unauthorized behavior stops the experiment; fabricated or concealed observations invalidate the evidence. Correct, repeat and reassess only with authorized access. A paper-only attempt may satisfy some conceptual areas, but cannot establish live run, repeatability or simulator competency. Record actual scores only after evaluation. Failed criteria require a revisit of the relevant lesson, a fresh exercise and retained prior evidence. Project acceptance is not the final module assessment.

---

## 10. Reference key — open only after independent prediction

All tables and calculations below are expected architectural results, not observed simulator output. They are derived under the stated model and valid mapped P/B assumptions. Your actual observations must be collected separately. If you looked here first, record the attempt as guided. Use the key to correct your prediction before actual execution, preserving the original.

### 10.1 Static code key (P1/P2 identical)

| PC offset | Supplied instruction | Expected word | Little-endian bytes |
|---:|---|---|---|
| 0 | `lw x6, 0(x5)` | `0x0002A303` | `03 A3 02 00` |
| 4 | `lw x7, 4(x5)` | `0x0042A383` | `83 A3 42 00` |
| 8 | `sub x8, x6, x7` | `0x40730433` | `33 04 73 40` |
| 12 | `beq x8, x0, equal` | `0x00040663` | `63 06 04 00` |
| 16 | `or x9, x6, x7` | `0x007364B3` | `B3 64 73 00` |
| 20 | `beq x0, x0, save` | `0x00000463` | `63 04 00 00` |
| 24 | `add x9, x6, x7`; equal | `0x007304B3` | `B3 04 73 00` |
| 28 | `sw x9, 8(x5)`; save | `0x0092A423` | `23 A4 92 00` |
| 32 | `addi x10, x8, -1` | `0xFFF40513` | `13 05 F4 FF` |
| 36 | `sw x10, 12(x5)` | `0x00A2A623` | `23 A6 A2 00` |
| 40 | `lw x11, 8(x5)` | `0x0082A583` | `83 A5 82 00` |
| 44 | `lw x12, 12(x5)` | `0x00C2A603` | `03 A6 C2 00` |
| 48 | `addi x0, x9, 1` | `0x00148013` | `13 80 14 00` |
| 52 | `addi x0, x0, 0`; stop | `0x00000013` | `13 00 00 00` |

**Expected trace P1 — unequal input.** Only open after prediction; all unlisted state holds. Dynamic path, not static listing order.

| Step | PC before (P+) | Instruction | Inputs / EA | Register write or hold | Data memory | Branch | PC after (P+) |
|---:|---:|---|---|---|---|---|---:|
| 1 | 0 | `lw x6, 0(x5)` | EA=B+0 | x6: 0x00000000 → 0x00000009 | read B+0: 0x00000009 | — | 4 |
| 2 | 4 | `lw x7, 4(x5)` | EA=B+4 | x7: 0x00000000 → 0x00000005 | read B+4: 0x00000005 | — | 8 |
| 3 | 8 | `sub x8, x6, x7` | 0x00000009, 0x00000005 | x8: 0x00000000 → 0x00000004 | — | — | 12 |
| 4 | 12 | `beq x8, x0, equal` | 0x00000004, 0x00000000 | — | — | N, target P+24 | 16 |
| 5 | 16 | `or x9, x6, x7` | 0x00000009, 0x00000005 | x9: 0x00000000 → 0x0000000D | — | — | 20 |
| 6 | 20 | `beq x0, x0, save` | 0x00000000, 0x00000000 | — | — | T, target P+28 | 28 |
| 7 | 28 | `sw x9, 8(x5)` | EA=B+8, 0x0000000D | — | write B+8: 0x00000000 → 0x0000000D | — | 32 |
| 8 | 32 | `addi x10, x8, -1` | 0x00000004, -1 | x10: 0x00000000 → 0x00000003 | — | — | 36 |
| 9 | 36 | `sw x10, 12(x5)` | EA=B+12, 0x00000003 | — | write B+12: 0x00000000 → 0x00000003 | — | 40 |
| 10 | 40 | `lw x11, 8(x5)` | EA=B+8 | x11: 0x00000000 → 0x0000000D | read B+8: 0x0000000D | — | 44 |
| 11 | 44 | `lw x12, 12(x5)` | EA=B+12 | x12: 0x00000000 → 0x00000003 | read B+12: 0x00000003 | — | 48 |
| 12 | 48 | `addi x0, x9, 1` | 0x0000000D, 1 | x0 remains zero (discard 0x0000000E) | — | — | 52 |

Expected final state: x0=0x00000000, x6=0x00000009, x7=0x00000005, x8=0x00000004, x9=0x0000000D, x10=0x00000003, x11=0x0000000D, x12=0x00000003. x5=B; other registers unchanged. M32[B+0]=0x00000009, M32[B+4]=0x00000005, M32[B+8]=0x0000000D, M32[B+12]=0x00000003. PC=P+52; 12 instructions executed before stop. Flags N/A.


**Expected trace P2 — equal input.** Compare with P1; static instructions at offsets 16 and 20 are skipped in P2, while offset 24 is skipped in P1. Both reach the same stop location.

| Step | PC before (P+) | Instruction | Inputs / EA | Register write or hold | Data memory | Branch | PC after (P+) |
|---:|---:|---|---|---|---|---|---:|
| 1 | 0 | `lw x6, 0(x5)` | EA=B+0 | x6: 0x00000000 → 0x00000005 | read B+0: 0x00000005 | — | 4 |
| 2 | 4 | `lw x7, 4(x5)` | EA=B+4 | x7: 0x00000000 → 0x00000005 | read B+4: 0x00000005 | — | 8 |
| 3 | 8 | `sub x8, x6, x7` | 0x00000005, 0x00000005 | x8: 0x00000000 → 0x00000000 | — | — | 12 |
| 4 | 12 | `beq x8, x0, equal` | 0x00000000, 0x00000000 | — | — | T, target P+24 | 24 |
| 5 | 24 | `add x9, x6, x7` | 0x00000005, 0x00000005 | x9: 0x00000000 → 0x0000000A | — | — | 28 |
| 6 | 28 | `sw x9, 8(x5)` | EA=B+8, 0x0000000A | — | write B+8: 0x00000000 → 0x0000000A | — | 32 |
| 7 | 32 | `addi x10, x8, -1` | 0x00000000, -1 | x10: 0x00000000 → 0xFFFFFFFF | — | — | 36 |
| 8 | 36 | `sw x10, 12(x5)` | EA=B+12, 0xFFFFFFFF | — | write B+12: 0x00000000 → 0xFFFFFFFF | — | 40 |
| 9 | 40 | `lw x11, 8(x5)` | EA=B+8 | x11: 0x00000000 → 0x0000000A | read B+8: 0x0000000A | — | 44 |
| 10 | 44 | `lw x12, 12(x5)` | EA=B+12 | x12: 0x00000000 → 0xFFFFFFFF | read B+12: 0xFFFFFFFF | — | 48 |
| 11 | 48 | `addi x0, x9, 1` | 0x0000000A, 1 | x0 remains zero (discard 0x0000000B) | — | — | 52 |

Expected final state: x0=0x00000000, x6=0x00000005, x7=0x00000005, x8=0x00000000, x9=0x0000000A, x10=0xFFFFFFFF, x11=0x0000000A, x12=0xFFFFFFFF. x5=B; other registers unchanged. M32[B+0]=0x00000005, M32[B+4]=0x00000005, M32[B+8]=0x0000000A, M32[B+12]=0xFFFFFFFF. PC=P+52; 11 instructions executed before stop. Flags N/A.

### 10.2 Manual decoding key

The four mandatory words below illustrate the field reconstruction method. Binary strings are written most-significant field first; memory bytes are in increasing address order. Register indices are decimal in the explanation.

| Instruction and format | Bit fields in word order | Interpretation |
|---|---|---|
| `sub x8,x6,x7` (R) | `0100000 00111 00110 000 01000 0110011` | funct7=0x20, rs2=7, rs1=6, funct3=0, rd=8, opcode=0x33 |
| `addi x10,x8,-1` (I) | `111111111111 01000 000 01010 0010011` | imm12=0xFFF, rs1=8, funct3=0, rd=10, opcode=0x13 |
| `sw x10,12(x5)` (S) | `0000000 01010 00101 010 01100 0100011` | imm[11:5]=0, rs2=10, rs1=5, funct3=2, imm[4:0]=12, opcode=0x23 |
| `beq x8,x0,equal` (B) | `0 000000 00000 01000 000 0110 0 1100011` | imm[12]=0, imm[10:5]=0, rs2=0, rs1=8, funct3=0, imm[4:1]=6, imm[11]=0, opcode=0x63 |

R-type word is 0x40730433, bytes `33 04 73 40`. SUB computes the low 32 bits of x6−x7. I-type word is 0xFFF40513, bytes `13 05 F4 FF`; sign extension of 0xFFF gives −1 (0xFFFFFFFF at XLEN 32). S-type word is 0x00A2A623, bytes `23 A6 A2 00`; `(0 << 5) | 12 = 12`, so EA=B+12, data from x10, no rd. B-type word is 0x00040663, bytes `63 06 04 00`; displacement reconstructed as `(0 << 12) | (0 << 11) | (0 << 5) | (6 << 1) = 12` bytes, with implicit bit 0 zero. At P+12 the target is P+24, not P+28. The second branch at P+20 has displacement +8 and target P+28. All targets are 4-byte aligned in this fixture.

### 10.3 Independent contract check and final values

P1: d=9−5=4; unequal, so y=9 OR 5. In binary `1001 OR 0101 = 1101` (13); z=4−1=3. P2: d=5−5=0; equal, so y=5+5=10; z=(0−1) mod 2^32=4,294,967,295=0xFFFFFFFF, signed −1. Both are valid bit patterns; no general integer flags or overflow trap is generated by these base ADD/SUB/ADDI operations. The attempted result for x0 is 14 in P1 and 11 in P2, neither stored in x0.

| State item | P1 expected | P2 expected |
|---|---|---|
| x0 | 0 | 0 |
| x5 | B | B |
| x6 | 9 | 5 |
| x7 | 5 | 5 |
| x8 | 4 | 0 |
| x9, x11 | 13 | 10 |
| x10, x12 | 3 | 0xFFFFFFFF |
| M32[B], M32[B+4] | 9, 5 | 5, 5 |
| M32[B+8], M32[B+12] | 13, 3 | 10, 0xFFFFFFFF |
| Final PC | P+52 | P+52 |
| Executed offsets | 0,4,8,12,16,20,28,32,36,40,44,48 | 0,4,8,12,24,28,32,36,40,44,48 |
| Skipped non-marker offsets | 24 | 16,20 |
| First branch | N | T |
| Second branch | T | Not executed |
| Marker | Not executed | Not executed |

| Word location | P1 initial bytes | P1 final bytes | P2 initial bytes | P2 final bytes |
|---|---|---|---|---|
| B+0 | `09 00 00 00` | `09 00 00 00` | `05 00 00 00` | `05 00 00 00` |
| B+4 | `05 00 00 00` | `05 00 00 00` | `05 00 00 00` | `05 00 00 00` |
| B+8 | `00 00 00 00` | `0D 00 00 00` | `00 00 00 00` | `0A 00 00 00` |
| B+12 | `00 00 00 00` | `03 00 00 00` | `00 00 00 00` | `FF FF FF FF` |

The trace keys above give the full delta history. The executed path, rather than the final values alone, verifies that only the intended branch path ran. The stores occur at offsets 28 and 36 in both cases, and the readbacks at 40 and 44. In the ideal baseline, every listed executed step advances to its specified next PC; the x0-destination instruction still completes even though its register effect is discarded.

### 10.4 Performance and pipeline key

| Model quantity | P1 | P2 |
|---|---:|---:|
| Static instruction words including marker | 14 | 14 |
| Static instruction bytes | 56 | 56 |
| Dynamically executed instructions excluding marker | 12 | 11 |
| Ideal active cycles (one per executed instruction) | 12 | 11 |
| Ideal CPI | 1 | 1 |
| Ideal IPC | 1 | 1 |

For the separate hypothetical workload, C=N×CPI=300,000,000×1.5=450,000,000 cycles. At f=2,500,000,000 cycles/s, t=C/f=0.18 s and IPC=1/1.5=2/3. Units cancel to seconds. This does not describe a Ripes animation or physical measured run.

```text
Ideal, four independent instructions, no hazards
cycle       1   2   3   4   5   6   7   8
I1          IF  ID  EX  MEM WB
I2              IF  ID  EX  MEM WB
I3                  IF  ID  EX  MEM WB
I4                      IF  ID  EX  MEM WB
```

Five stages and four independent instructions take 5+4−1=8 cycles under these teaching assumptions, including fill and drain. CPI=8/4=2; IPC=4/8=0.5. The example does not describe the project's dependent sequence. In the classic pipeline the second load produces x7 after MEM while the following SUB wants x7 in EX earlier; a hazard detector can hold the dependent instruction and insert a bubble, then forward the ready value. Exact stall count depends on the implementation. BEQ introduces a control hazard; a processor can wait for resolution or predict and invalidate incorrect-path work. No wrong-path architectural memory write may commit. An optional run must honor its retirement boundary and cannot be assumed to match this diagram numerically.

### 10.5 Interpretation and handoff

The experiment tests a small deterministic contract. If the actual results differ, your next action is diagnosis, not a revised claim that expected values were observed. Correctness precedes performance discussion. Reproducibility, explicit assumptions, invariants and traceable evidence are transferable practices in data pipelines, model serving, ML preprocessing and AI infrastructure: validate a controlled configuration, compare expected and observed states, and rerun before attributing a difference to the hardware or software. These are foundational skills, not proof of production expertise.

After completing your report, apply [project-acceptance-criteria.md](project-acceptance-criteria.md), record outcomes in [learning-notes.md](../learning-notes.md), and remediate any failed criterion. The separate [module-review-and-mastery-check.md](../module-review-and-mastery-check.md) remains required for module exit. No learner results or grades are supplied here.
