# Independent Laboratory — Practice and Evidence

**File:** `Labs/02-independent-practice-and-evidence.md`  
**Version:** 1.0  
**Discipline:** Computer Fundamentals  
**Stage:** Computer & Digital Foundation  
**Category:** Computer Hardware and Processor Architecture  
**Module:** 04 — CPU Organization and Instruction Execution  
**Phase:** E — Independent laboratory learning

## 1. Purpose and learning contract

This is the second laboratory in the CPU organization module. In the guided lab, you followed an annotated sequence. Here, you are responsible for the prediction, execution record, comparison, repeatability test and explanation. You are not being asked to write assembly programs or construct a processor. The supplied program is a small test fixture: fixed instructions and known initial data used to investigate the architectural behavior of a processor. The aim is to demonstrate that you can reason from an instruction contract to a reproducible state transition without relying on a worked answer.

The central question is: **Can I independently predict and verify every relevant architectural state change, including an executed instruction whose result is zero, a skipped register write, and an overwrite of a nonzero memory word?** A correct final number alone is insufficient. You must demonstrate the PC path and distinguish a write of zero from no write at all. The independent lab is practice and competency evidence, not the assessed project.

### 1.1 Prerequisites and entry gate

Complete the theory gates 01–16, the laboratory README's safety/readiness gate, and guided fixture G and its data-only variation. Retrieve these resources as needed before beginning, then close their worked solutions.

| Resource | What to retrieve independently |
|---|---|
| [Module README](../README.md) | Learning sequence and progression rules |
| [Laboratory README](README.md) | Seven-step common workflow and evidence requirements |
| [Guided lab](01-trace-a-tiny-instruction-sequence-in-a-simulator-guided-lab.md) | Method, not answers |
| [02 — CPU datapath](../02-cpu-datapath-control-unit-and-alu.md) | ALU, write enables and writeback |
| [03 — Registers and PC](../03-registers-program-counter-instruction-register-and-status-flags.md) | x0, state, flags N/A |
| [05 — Encodings](../05-opcodes-operands-and-machine-code.md) | R/I/S/B field extraction |
| [06 — Instruction categories](../06-load-store-arithmetic-logic-and-branch-instructions.md) | SUB, XOR, BEQ, loads and stores |
| [07 — Memory addressing](../07-memory-addressing-and-addressing-modes.md) | Alignment, offsets, byte order |
| [08 — Instruction cycle](../08-fetch-decode-execute-and-writeback.md) | Before/after state and controls |
| [09 — Assembly reading](../09-assembly-language-reading-without-writing-programs.md) | Labels, directives and operands |
| [10 — Performance](../10-clock-cycles-frequency-cpi-and-ipc.md) | Dynamic counts and matching intervals |
| [Learning notebook](../learning-notes.md) | Independent prediction and evidence records |

Before starting, independently explain how to identify the actual `.text` entry and `.data` base; how to confirm initial registers and memory after reset; how to stop safely before a sentinel; how to calculate a signed branch displacement; and why an expected value cannot be called an observation. If you cannot, revisit the indicated lesson or the common lab workflow. If the guided run is pending, the independent live gate also remains pending. Paper practice may continue without claiming practical completion.

### 1.2 Outcomes and boundaries

At completion you should be able to locate the actual P/B addresses, decode SUB and BEQ, derive effective addresses and bytes, independently predict an entire dynamic trace, execute and verify the trace on the authorized simulator, reproduce it after reset, explain branch and XOR behavior and preserve evidence of all discrepancies. No host-native execution, physical memory access, I/O, privileged instructions, arbitrary binaries, benchmarking, paid tools or new assembly programming are needed. Use a notebook or Markdown worksheet and optional calculator only after your first manual calculations. The learning target is independent reasoning, not a race.

## 2. Configuration and evidence contract

Use the same authorized Ripes release v2.3.0 or later and RV32 single-cycle processor as in the guided lab. Optional ISA extensions including M and C must be disabled. Record exact release, layout and configuration, rather than relying on a remembered setting. Extended layout may assist inspection; it does not change the selected model. No pipeline timing comparison is required in this lab. Follow the common seven-step method in the lab README, not a new configuration recipe.

| Convention | Required interpretation |
|---|---|
| ISA | RV32I v2.1, integer registers 32 bits |
| Instructions | Four bytes each in the supplied base-only listing |
| PC | Current instruction byte address; usual next PC = PC+4 |
| P | Actual program entry, verified in simulator |
| B | Actual aligned data base of `values`, verified in simulator |
| R[xn] | Current 32-bit bit pattern in register xn |
| M32[a] | 32-bit memory word starting at byte address a |
| x0 | Always zero, writes discarded |
| Arithmetic | Low 32 bits, modulo 2^32 |
| Memory | Synthetic, aligned, little-endian words only |
| Flags | N/A: RV32I has no general integer NZCV/RFLAGS |
| Stop | Before executing `stop: addi x0,x0,0`; not a halt instruction |

Use actual simulator addresses, not guessed mappings. Relative offsets in the supplied tables are decimal bytes; record absolute PCs and memory addresses in hex and use decimal for counts. Record signed interpretations explicitly when relevant. A 32-bit word can be displayed as a signed decimal, unsigned decimal or hex without changing its bits. Use `—` for a genuinely non-applicable action, not for missing data. If a signal is unavailable, mark U and explain, rather than inferring its actual value from the prediction.

### 2.1 Evidence classes

| Class | Meaning | Example of how to label the record |
|---|---|---|
| S | Supplied fixture or specification | Listing and initial data in this document |
| D | Derived prediction | Your calculation made before executing |
| O | Actual observation | Your run ID, clock step, date and evidence path |
| U | Unknown or unavailable | GUI unavailable, signal missing, or unresolved blocker with reason |

All answer keys below are reference predictions, not observed states. A copied key is supplied material (S), not independent competency evidence. A correct prediction is D, not O. Preserve your original calculations even if wrong; append a correction with the reason and new test. Do not paste a tutorial screenshot or create mock output as evidence. A screenshot may be redacted for personal paths or usernames if numeric evidence remains intact and the redaction is recorded.

### 2.2 Safety and workspace

Use only the approved simulator and supplied synthetic data. Do not access a host process, physical address, device memory, or a real processor debugger. Do not change host firmware, privileges, security controls or scheduling settings. If the model, mapping, assembly or reset state cannot be established, stop and record U. If an unexpected fault, unsupported opcode or out-of-range address appears, stop before any further clock step and document it. Never use the Run/Auto-clock buttons for this lab. Use a known stop boundary, manual steps, and the bound of eight completed instructions. If the marker is not reached by that bound, stop and investigate; do not continue stepping.

Keep a separate user-owned evidence directory, not new files in the original curriculum tree. Suggested names (not required new curriculum files): `I-prediction`, `I-run-01`, `I-run-02`, `I-variant-prediction`, `I-variant-run`, `I-corrections`. Use unique run IDs and references; preserve earlier versions. No private data or online uploads are required.

## 3. Independent challenge — complete before opening the key

Read the following supplied listing. Do not copy a solution from the guided lab. Close or collapse the answer section until you have preserved your own first attempt. The only data change allowed later is the specified data-only variation (or a mentor-approved fresh synthetic variation). No new program is required.

### 3.1 Fixture I (supplied)

```asm
.data
values: .word 12, 12, 99
.text
lw x6, 0(x5)
lw x7, 4(x5)
sub x8, x6, x7
beq x8, x0, equal
addi x9, x0, 7
equal:
xor x10, x6, x7
sw x10, 8(x5)
lw x11, 8(x5)
stop:
addi x0, x0, 0
```

The first two input words are 12 and 12; the third word begins at 99. Your job is to discover how this starting state changes. `.data`, `.text`, labels and comments are not executed instructions. This fixture uses explicit base instructions, not pseudo-instruction expansion. Do not assume that source lines and instruction counts are generally interchangeable.

### 3.2 Independent work requirements

Use the common setup method from the lab README. This section describes the deliverables, not the answers or step-by-step trace.

1. **Environment and prestate:** assemble the listing without errors, locate actual P and B, verify `values` starts at B and that the three words are correctly initialized. Verify PC=P, x0=0, x5=B and x6–x12=0 after reset; record other registers' actual defaults if relevant. Preserve the prestate and counter start values. Confirm the data addresses are aligned and inside the synthetic data region. If a multi-value `.word` is rejected, document the error; a separate directive per value is permitted only if the identical word layout is verified and the adaptation is recorded. Do not modify instructions.
2. **Static analysis:** annotate each line, record nine static instruction words including the marker, determine the byte offsets of `equal` and `stop`, and record the expected versus assembled words. Independently decode at least SUB and BEQ using the bit-field charts in lesson 05. Calculate the sign-extended branch displacement from the encoding and the target from the current PC, not the next sequential PC. Record the instruction bytes in increasing address order.
3. **Prediction:** before any execution, calculate every effective address, source operand, arithmetic/bitwise result, possible register write, memory effect and next PC. Identify which static offset is skipped, whether x9 is written, which register receives the readback, and exactly when the memory word is overwritten. Predict initial and final bytes for all three words, final x0/x5/x6–x12, and dynamic instruction count. Save the original timestamped or ordered attempt as D. Use the worksheet below rather than consulting the answer key.
4. **Observation:** step manually through the actual dynamic path. Record pre-PC, raw word and relevant source values before each step; record post-PC and all relevant architectural effects after each step. Observe rather than assume. Confirm whether an instruction completed even when a destination's value did not change. Inspect signals if displayed; register/memory snapshots and instruction completion are essential. Stop before the marker. Record the raw counter end values and screenshots or equivalent actual state evidence.
5. **Comparison:** compare each row, not only the final word. Check x0, x5, unchanged registers, input words, expected output, PC path, skipped write, static and dynamic counts, and byte layout. Identify the first divergence if one exists. Do not rewrite the original prediction to agree with a run. Review the key only after the independent prediction has been saved; if you needed the key during execution, record that guidance honestly.
6. **Repeatability:** save the first run and then reset/reload the same fixture. Reapply initialization if required and verify the original 99 is present again before stepping. Use a separate run ID. Predict from the same contract; record the complete actual trace again and compare the two runs, including actual P/B and prestate. A reset alone is not repeatability evidence. If actual addresses differ, compare the relative paths and equivalent data mapping, recording the reason; if you cannot establish the same contract, mark the repeat unresolved.
7. **Transfer and remediation:** attempt the fresh supplied data-only variation in section 5 before opening its key. If the original independently generated answer was wrong or guided, diagnose the first error and redo the method on the variation. If you have already consulted that answer, use a new mentor-selected or self-assessment pair as described in section 6. Show independent reasoning, not recall of the key. Keep both original and corrected evidence.

### 3.3 Questions to answer in your own words

- Why does the instruction at the branch compare two register contents rather than read a subtraction flag?
- Which instructions read data memory and which write it? Which uses the ALU to generate an address rather than to produce a register result?
- Why can a zero register result be a real executed write? What distinguishes that from a skipped destination write?
- How do the initial 99 and the final output demonstrate an overwrite, rather than an output that happened to start at zero?
- Why is the memory operation in Ripes not a host-memory write to the numerical address shown?
- Which input and base registers must retain their values and why?
- Why do static and dynamic instruction counts differ? Why is the marker excluded from the executed count?
- What would make a repeat run invalid even if its final output matches?

## 4. Worksheets — copy before the first run

Fill the prediction portion with your own work. The blank cells below are not evidence. An unknown actual value must be marked U with reason; do not fill it from a key. Duplicate all applicable worksheets for the repeat and the variation. The prediction and actual record can be in separate files linked by ID.

### 4.1 Run manifest

| Field | Entry |
|---|---|
| Run ID, date/time or attempt order | ___ |
| Fixture and data variant | ___ |
| Tool version/build, approved release reference | ___ |
| Host OS and architecture, without identifiers | ___ |
| Model, layout, enabled extensions | ___ |
| Listing ID and assembled words evidence | ___ |
| Actual P and B (hex), alignment and synthetic mapping | ___ |
| Initial PC and x0/x5/x6–x12 | ___ |
| Initial words and twelve data bytes | ___ |
| Reset/reload and initialization evidence | ___ |
| Stop address, maximum steps, counter boundary | ___ |
| Prediction ID and time/order before run or key | ___ |
| Observation trace and screenshot references | ___ |
| Repeat ID, discrepancies, corrections or U + reason | ___ |

### 4.2 Instruction field extraction

For each of SUB and BEQ, copy a row per field; include all operation selectors and register indices, plus branch-immediate fragments when applicable. Do not confuse a register index with its value. Write the reconstructed signed displacement in bytes separately.

| Instruction / word | Field / bit range | Binary bits | Numeric value | Meaning |
|---|---|---|---|---|
| ___ | ___ | ___ | ___ | ___ |
| ___ | ___ | ___ | ___ | ___ |

| Static offset | Expected word (D) | Assembled word (O or U) | Expected bytes (D) | Observed bytes (O or U) / evidence |
|---|---|---|---|---|
| ___ | ___ | ___ | ___ | ___ |

Copy nine rows, one per static instruction. Mark the unexecuted marker as static only. A disassembler may render register aliases or a numerical target; compare the actual word and semantics instead of textual spelling alone.

### 4.3 Initial and final state

Record the entire relevant state at both boundaries, not merely the output. If checking other registers, record their actual initial defaults and compare after the run. Record word bits in eight-digit hex; record bytes in increasing address order, and signed interpretation where applicable.

| State | Initial expected (S/D) | Initial observed (O/U) | Final expected (D) | Final observed (O/U) | Evidence |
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
| M32[B+0] | ___ | ___ | ___ | ___ | ___ |
| M32[B+4] | ___ | ___ | ___ | ___ | ___ |
| M32[B+8] | ___ | ___ | ___ | ___ | ___ |
| Other registers / memory invariants | ___ | ___ | ___ | ___ | ___ |

| Word address | Initial bytes S/D | Actual initial bytes O/U | Final bytes D | Actual final bytes O/U | Evidence |
|---|---|---|---|---|---|
| B+0 | ___ | ___ | ___ | ___ | ___ |
| B+4 | ___ | ___ | ___ | ___ | ___ |
| B+8 | ___ | ___ | ___ | ___ | ___ |

### 4.4 Dynamic trace and observation

Record one row per actually executed instruction; before running, use the same worksheet to record your predicted path. Do not include a skipped row as executed. Note skipped offsets separately and record the unexecuted sentinel boundary. If the prediction and actual paths diverge, keep each path in its original order and identify the first divergence; do not align rows in a misleading way.

| Step | PC before D/O | Word D/O | Operands and EA D/O | Expected reg/mem effect D | Actual reg/mem effect O/U | Next PC D/O | Match / evidence |
|---|---|---|---|---|---|---|---|
| 1 | ___ | ___ | ___ | ___ | ___ | ___ | ___ |
| 2 | ___ | ___ | ___ | ___ | ___ | ___ | ___ |
| 3 | ___ | ___ | ___ | ___ | ___ | ___ | ___ |
| 4 | ___ | ___ | ___ | ___ | ___ | ___ | ___ |
| 5 | ___ | ___ | ___ | ___ | ___ | ___ | ___ |
| 6 | ___ | ___ | ___ | ___ | ___ | ___ | ___ |
| 7 | ___ | ___ | ___ | ___ | ___ | ___ | ___ |
| 8 | ___ | ___ | ___ | ___ | ___ | ___ | ___ |

Skipped offset(s): ___; branch comparison and T/N: ___; executed instruction with unchanged bit pattern: ___; write-enable or completion evidence where available: ___; flags: N/A; marker not executed evidence: ___; unresolved observations: ___.

Capture at least four evidence views per actual run: initial state, around branch resolution, memory overwrite (before/after or equivalent), and final state. Use additional screenshots or state export/record where needed to substantiate the trace. A screenshot of a highlighted datapath signal alone is not proof of architectural state change. Save evidence paths tied to the actual run and step. If signal inspection is missing, use actual before/after state and completion evidence to establish behavior and mark the missing signal U. If a required architectural observation is missing, the practical check remains pending.

### 4.5 Counters and reproducibility

| Metric | Prediction D | Run 01 O/U | Run 02 O/U | Difference / context |
|---|---|---|---|---|
| Static instruction words | ___ | ___ | ___ | ___ |
| Dynamic instructions by PC trace | ___ | ___ | ___ | ___ |
| Retired counter start/end/delta | ___ | ___ | ___ | ___ |
| Cycle counter start/end/delta | ___ | ___ | ___ | ___ |
| CPI = delta cycles / delta instructions | ___ | ___ | ___ | ___ |
| IPC = delta instructions / delta cycles | ___ | ___ | ___ | ___ |
| Stop boundary and full final state | ___ | ___ | ___ | ___ |

Use the same interval for both counters. In the ideal single-cycle teaching model, if each counted active cycle completes exactly one instruction and no other cycles are included, CPI=IPC=1. If the actual counter convention differs, record it without forcing equality. A zero denominator makes that ratio undefined. A simulator animation speed is not a hardware clock-frequency measurement. No GHz or end-to-end latency claim is required.

## 5. Fresh data-only variation — attempt before checking

After the first two reset-separated runs of I, or as directed during remediation, use the exact same instruction sequence with only the two supplied input values adjusted as below. Preserve the first output initialization of 99 in the third word. Save a new prediction before execution. The sequence is the same nine static instruction words; the dynamic path must be independently determined.

```asm
.data
values: .word 12, 5, 99
.text
lw x6, 0(x5)
lw x7, 4(x5)
sub x8, x6, x7
beq x8, x0, equal
addi x9, x0, 7
equal:
xor x10, x6, x7
sw x10, 8(x5)
lw x11, 8(x5)
stop:
addi x0, x0, 0
```

Apply the same configuration, prestate, decoding, byte order, trace, evidence and stopping requirements. Compare the two data cases: which path changes, what happens to x9, when is the write to B+8 made, what does x11 read, and why? Do not treat a data-only variant as a change in ISA or instruction encoding. If you cannot run it, write U and state which practical evidence is pending. The required reproducibility demonstration is two reset-separated runs of the original fixture; the supplied variant is required as a fresh retest when the first attempt was wrong or guided, and useful as an additional independent transfer task otherwise.

## 6. Discrepancy handling and retest policy

A mismatch is an engineering finding. Keep the original D/O records, then locate the first divergent PC, word, operand, register or memory value. Determine whether the error is in the prediction, configuration, observation, execution boundary or unresolved tool behavior. Change only one justified factor for a correction. Verify the prestate again, make a fresh prediction, perform a bounded retest and record its result. Never run repeatedly until a desired result appears without explaining the difference.

| Symptom | What to check before another run |
|---|---|
| Assembly fails | Version, extensions, exact listing and supported offset syntax |
| First load does not match initial input | Actual B, x5, byte order and restored data |
| SUB result has unexpected sign | Source operand order, 32-bit modular representation, display radix |
| Unexpected branch path | Current PC, decoded displacement, comparison operands, actual branch completion |
| x9 differs from prediction | Whether its instruction was executed, initialization and skipped offset |
| XOR differs | Bitwise XOR, not OR or Boolean truthiness |
| Output word already zero before store | Stale state or wrong address; restore 99 and verify before proceeding |
| Store not visible | Actual B+8, width, state before and after instruction completion |
| x11 differs from output | Correct readback address and preceding store completion |
| PC reaches marker then goes beyond | Stop boundary violated; record, reset and redo safely |
| Counter mismatch | Start/end boundary, reset and tool counting convention |
| No approved GUI or missing required state | U with reason; paper-only practice, practical gate pending |

| Issue ID / run | First divergence | Expected D | Observed O/U | Cause or hypothesis | Correction | Retest ID / outcome |
|---|---|---|---|---|---|---|
| ___ | ___ | ___ | ___ | ___ | ___ | ___ |

If you needed a key to follow instructions, score 1 (guided), not 2. Use the supplied variation if its answer has not been consulted. Otherwise, have a mentor select two new small nonnegative synthetic input words (e.g., in the range 0–31), preserving the output initializer 99 and the exact program. For self-assessment, choose a pair and record it before calculating, select the opposite equality relationship from the guided case where feasible, hide all solutions and use the same independently derived contract. Verify any selected pair is within the simulator's supported data syntax, and do not change addresses or instructions. Explain the fresh case without notes; record the source of the variation and whether assistance was used. A fresh paper explanation checks reasoning; actual simulator competence still requires real observations of the required original runs and any necessary retest. Do not present a new variant as an original roadmap fixture.

## 7. Deliverables and independent mastery gate

Submit the following in your working evidence folder, linking them in the learning notebook (section 8.2). The project follows this lab but does not replace it.

| Deliverable | Minimum evidence |
|---|---|
| Original independent prediction | Timestamp/order, annotated listing, expected path, calculations and final state before key/run |
| Static encoding worksheet | All nine words and bytes compared; SUB and BEQ manually decoded |
| Run 01 | Manifest, actual initial/final state, per-step PC/reg/memory trace and branch/store evidence |
| Run 02 | Separate reset/reload, verified 99 restoration, new trace and comparison to run 01 |
| Controlled variation / retest | Fresh prediction, actual evidence when required, correction and explanation |
| Discrepancy log | First divergence and retest; explicitly record no discrepancy only after checking |
| Engineering explanation | Branch comparison, skipped write, XOR, overwrite, readback, x0, counters, simulator boundary |
| Learning notebook entry | Independent reasoning, evidence links, corrections, mastery score and next revisit |

### 7.1 Noncompensatory scoring

Score each criterion independently: 0 = cannot perform or incorrect/unresolved; 1 = correct with guidance; 2 = correct independently with reasoning and evidence. Mark unperformed practical work pending/U, not passed. Averages do not compensate for a failed essential check. A safety or evidence-integrity veto blocks progression regardless of score.

| Criterion | Requirement for score 2 | Score/evidence |
|---|---|---|
| Configuration and prestate | Correct authorized model, P/B, initialization and verified synthetic mapping | ___ |
| Static interpretation | Correct nine words, offsets and bytes; independent SUB and BEQ decode | ___ |
| Independent prediction | Saved before key/run; all addresses, operands, PC and state transitions correct | ___ |
| Actual execution | Complete observed dynamic trace, safe stop, skipped-write and overwrite verified | ___ |
| Architectural invariants | x0/x5, other unchanged state, input words, output and readback checked | ___ |
| Repeatability | Two reset-separated runs with verified starting state and matching results | ___ |
| Analysis | Correct branch/XOR explanation, dynamic count and counter boundary | ___ |
| Transfer and correction | Fresh independent case explained; any required retest completed and evidence preserved | ___ |

Safety veto: clear / blocked / pending ___. Evidence-integrity veto: clear / blocked / pending ___. Overall gate: pending until all applicable criteria are independently correct at 2, required live evidence is present, and both vetoes are clear. A guided attempt is valuable practice but requires a fresh independent attempt. This rubric is an educational checklist, not an externally calibrated certification. A paper-only result cannot satisfy the actual execution or repeatability criteria.

## 8. Reference key — open only after preserving your independent attempt

Everything in this section is S or D, never O. If you have not yet recorded your own prediction, return to section 3. Use the key to diagnose, not to replace your work. All offsets below are decimal bytes relative to P or B; convert to actual hex addresses using your run's recorded bases.

### 8.1 Static instruction words (both cases)

| PC offset | Supplied instruction | Expected word | Little-endian bytes |
|---:|---|---|---|
| 0 | `lw x6, 0(x5)` | `0x0002A303` | `03 A3 02 00` |
| 4 | `lw x7, 4(x5)` | `0x0042A383` | `83 A3 42 00` |
| 8 | `sub x8, x6, x7` | `0x40730433` | `33 04 73 40` |
| 12 | `beq x8, x0, equal` | `0x00040463` | `63 04 04 00` |
| 16 | `addi x9, x0, 7` | `0x00700493` | `93 04 70 00` |
| 20 | `xor x10, x6, x7`; equal | `0x00734533` | `33 45 73 00` |
| 24 | `sw x10, 8(x5)` | `0x00A2A423` | `23 A4 A2 00` |
| 28 | `lw x11, 8(x5)` | `0x0082A583` | `83 A5 82 00` |
| 32 | `addi x0, x0, 0`; stop | `0x00000013` | `13 00 00 00` |

`equal` points to P+20 (hex displacement from P: 0x14); `stop` points to P+32 (0x20). There are nine static instruction words, 36 bytes of instruction payload. The three data words occupy 12 bytes. Labels and section directives do not add executed instructions. The marker is not an exit/halt and is never executed here.

### 8.2 Manual decoding checks

SUB word `0x40730433`: R-type. The binary fields are:

| Field | Bits | Binary | Interpretation |
|---|---|---|---|
| funct7 | 31:25 | 0100000 | SUB selector with funct3=000 |
| rs2 | 24:20 | 00111 | x7, subtrahend |
| rs1 | 19:15 | 00110 | x6, minuend |
| funct3 | 14:12 | 000 | Arithmetic selector |
| rd | 11:7 | 01000 | x8 |
| opcode | 6:0 | 0110011 | Register-register operation |

Thus `R[x8] ← (R[x6] − R[x7]) mod 2^32`. Equal inputs give 0. In the variation, 12−5=7. Neither result is a flag-register update.

BEQ word `0x00040463`: B-type. Reconstruct its signed byte displacement from the scattered bits.

| Field | Bits | Binary | Interpretation |
|---|---|---|---|
| imm[12] | 31 | 0 | Sign bit |
| imm[10:5] | 30:25 | 000000 | Displacement fragment |
| rs2 | 24:20 | 00000 | x0 |
| rs1 | 19:15 | 01000 | x8 |
| funct3 | 14:12 | 000 | Equal comparison |
| imm[4:1] | 11:8 | 0100 | Displacement fragment |
| imm[11] | 7 | 0 | Displacement fragment |
| opcode | 6:0 | 1100011 | Conditional branch |

The implicit bit 0 is zero. Reconstruct `0b0000000001000` = +8 bytes (13-bit signed immediate). At current PC=P+12 the taken target is P+20; the not-taken target is P+16. The branch itself completes either way. There is no delay slot and no destination register.

### 8.3 Expected trace key — fixture I

All unlisted architectural state holds. The initial state is PC=P, x0=0, x5=B, x6–x12=0, three words [12,12,99]. Other registers retain their actual initialized values. A `0 → 0` row describes the specified write result even when the displayed bits do not change.

| Step | PC before (P+) | Instruction | Inputs / EA | Register write or hold | Data memory | Branch | PC after (P+) |
|---:|---:|---|---|---|---|---|---:|
| 1 | 0 | `lw x6, 0(x5)` | EA=B+0 | x6: 0x00000000 → 0x0000000C | read B+0: 0x0000000C | — | 4 |
| 2 | 4 | `lw x7, 4(x5)` | EA=B+4 | x7: 0x00000000 → 0x0000000C | read B+4: 0x0000000C | — | 8 |
| 3 | 8 | `sub x8, x6, x7` | 0x0000000C, 0x0000000C | x8: 0x00000000 → 0x00000000 | — | — | 12 |
| 4 | 12 | `beq x8, x0, equal` | 0x00000000, 0x00000000 | — | — | T, target P+20 | 20 |
| 5 | 20 | `xor x10, x6, x7` | 0x0000000C, 0x0000000C | x10: 0x00000000 → 0x00000000 | — | — | 24 |
| 6 | 24 | `sw x10, 8(x5)` | EA=B+8, 0x00000000 | — | write B+8: 0x00000063 → 0x00000000 | — | 28 |
| 7 | 28 | `lw x11, 8(x5)` | EA=B+8 | x11: 0x00000000 → 0x00000000 | read B+8: 0x00000000 | — | 32 |

Expected PC path in relative byte offsets: 0,4,8,12,20,24,28, then stop at 32. Offset 16 is skipped. The memory store occurs on step 6 at P+24, writing B+8. The readback occurs on step 7. Final x6=x7=12; x8=x9=x10=x11=x12=0; x5=B and x0=0. Both input words are unchanged, and the output changes from 99 to 0. Seven instructions complete before the marker.

### 8.4 Expected variation trace — inputs 12 and 5

| Step | PC before (P+) | Instruction | Inputs / EA | Register write or hold | Data memory | Branch | PC after (P+) |
|---:|---:|---|---|---|---|---|---:|
| 1 | 0 | `lw x6, 0(x5)` | EA=B+0 | x6: 0x00000000 → 0x0000000C | read B+0: 0x0000000C | — | 4 |
| 2 | 4 | `lw x7, 4(x5)` | EA=B+4 | x7: 0x00000000 → 0x00000005 | read B+4: 0x00000005 | — | 8 |
| 3 | 8 | `sub x8, x6, x7` | 0x0000000C, 0x00000005 | x8: 0x00000000 → 0x00000007 | — | — | 12 |
| 4 | 12 | `beq x8, x0, equal` | 0x00000007, 0x00000000 | — | — | N, target P+20 | 16 |
| 5 | 16 | `addi x9, x0, 7` | 0x00000000, 7 | x9: 0x00000000 → 0x00000007 | — | — | 20 |
| 6 | 20 | `xor x10, x6, x7` | 0x0000000C, 0x00000005 | x10: 0x00000000 → 0x00000009 | — | — | 24 |
| 7 | 24 | `sw x10, 8(x5)` | EA=B+8, 0x00000009 | — | write B+8: 0x00000063 → 0x00000009 | — | 28 |
| 8 | 28 | `lw x11, 8(x5)` | EA=B+8 | x11: 0x00000000 → 0x00000009 | read B+8: 0x00000009 | — | 32 |

The variation executes offsets 0,4,8,12,16,20,24,28, then stops at 32. Eight instructions complete; x9 is now written. The store occurs on step 7 and the readback on step 8. Both traces preserve x0, x5, x12 and the input words. Notice that the same store and readback instructions occur on both paths.

### 8.5 Effective addresses and byte reconstruction

Every data access is to one of B+0, B+4, B+8. Since B is word-aligned, all these addresses are aligned. At the illustrative B=0x1000, the addresses are 0x1000, 0x1004, 0x1008; this is not a required Ripes mapping. The store occupies bytes B+8 through B+11; it must not change either input word. The final load reads the stored word. The instruction fetch addresses belong to the program listing, not the data-access sequence.

| Address | I initial bytes | I final bytes | Variant initial bytes | Variant final bytes |
|---|---|---|---|---|
| B+0 | 0C 00 00 00 | 0C 00 00 00 | 0C 00 00 00 | 0C 00 00 00 |
| B+4 | 0C 00 00 00 | 0C 00 00 00 | 05 00 00 00 | 05 00 00 00 |
| B+8 | 63 00 00 00 | 00 00 00 00 | 63 00 00 00 | 09 00 00 00 |

The value 99 is 0x63 (6×16+3). In little-endian memory its least significant byte is at B+8. Reconstruct 09 00 00 00 as 9×256^0=9. The initial 99 being overwritten by 0 demonstrates an actual expected change in the word; it is not an unchanged initial zero. Actual verification still requires a live pre/post observation.

### 8.6 Branch, XOR and state explanations

The following diagram is a functional control-flow illustration, not a circuit or measured pipeline schedule.

```text
P+0, P+4: load operands
          |
P+8:      SUB -> x8
          |
P+12:     BEQ x8,x0,equal
          |                |
     not equal           equal
          |                |
P+16: ADDI x9,x0,7         | (skip P+16)
          |                |
          +----------------+
          |
P+20: XOR -> x10
P+24: SW x10 -> M32[B+8]
P+28: LW M32[B+8] -> x11
P+32: stop BEFORE marker execution
```

With equal inputs, the low four bits are `1100 XOR 1100 = 0000`; with 12 and 5, `1100 XOR 0101 = 1001`, or 9. XOR is bitwise exclusive OR: exactly one set input bit produces a set output bit at that position. All remaining high bits are zero in these inputs. Subtraction and XOR write zero in the equal case; x9 retains its initial zero because the ADDI was skipped. These identical numerical zeros have different causal histories. The final load writes zero to x11 in the equal case even though it also started at zero. Verify completion, not simply a GUI highlight for a changed register.

For the selected subset, a conceptual datapath table is:

| Instruction | ALU / compare action | RegWrite | Data-memory action | Next PC |
|---|---|---:|---|---|
| `lw` | Base + offset | 1 | Read aligned word | PC+4 |
| `sub` | Subtraction | 1 | None | PC+4 |
| `beq` | Compare equality; target from PC+offset | 0 | None | Target if equal, else PC+4 |
| `addi` | Register + immediate | 1 | None | PC+4 |
| `xor` | Bitwise XOR | 1 | None | PC+4 |
| `sw` | Base + offset | 0 | Write aligned word | PC+4 |

This table describes educational control intentions; exact implementation signals can differ. The branch compares operands directly without relying on architectural condition flags. The store receives its data from x10, not the computed address. The final load selects memory for writeback. The data memory belongs to the simulator; the address is interpreted in that simulated system, not as an instruction to modify host physical memory.

### 8.7 Expected final state and measurement contract

| State | I | Variant |
|---|---|---|
| x0 | 0 | 0 |
| x5 | B | B |
| x6 | 12 | 12 |
| x7 | 12 | 5 |
| x8 | 0 | 7 |
| x9 | 0 (skipped write) | 7 |
| x10 | 0 | 9 |
| x11 | 0 | 9 |
| x12 | 0 | 0 |
| M32[B+0] | 12 | 12 |
| M32[B+4] | 12 | 5 |
| M32[B+8] | 0 | 9 |
| PC | P+32 | P+32 |
| Static words including marker | 9 | 9 |
| Completed instructions before marker | 7 | 8 |
| Ideal active cycles | 7 | 8 |
| Ideal CPI | 1 | 1 |
| Ideal IPC | 1 | 1 |

The original repeated run should have identical architectural results when the initial state and model are restored. The cycle predictions assume one active counted cycle per completed instruction and no additional overhead. Example: for I, C=7 and N=7, so C/N=1 cycle/instruction and N/C=1 instruction/cycle. For the variation C=N=8, giving the same ratios. The difference is one executed instruction, not a difference in the static program. Actual counter values depend on the simulator and interval; no physical clock frequency, wall time or throughput benchmark follows from these numbers.

## 9. Review and handoff

Complete the independent explanation and the scoring table before advancing. If an encoding is wrong, return to lesson 05; if an address or byte lane is wrong, return to 07; if a state transition is wrong, use 06 and 08; if the counter reasoning is wrong, revisit 10. Correct the specific error, save the original evidence and retest on a fresh case. Record the results in the learning notebook. If the required GUI access is unavailable, finish the paper trace and leave practical mastery pending; do not manufacture screenshots or observations.

The engineering pattern exercised here is useful in backend, data processing and AI infrastructure: establish an input contract, predict invariants, isolate one variable, compare outputs with state-level evidence and reproduce the result from a clean initial state. A passing final output does not establish that the internal path or environment was correct. Later projects apply this same reasoning to larger systems; this lab is not a system benchmark or a production deployment.

After the practical gate is satisfied, read [Projects/README.md](../Projects/README.md) for the separate assessed project. That file may be pending development; preserve its prescribed location rather than creating a substitute. Do not treat the guided or independent laboratory as project completion. Do not advance to the next module until the project and fresh mastery gates are satisfied.
