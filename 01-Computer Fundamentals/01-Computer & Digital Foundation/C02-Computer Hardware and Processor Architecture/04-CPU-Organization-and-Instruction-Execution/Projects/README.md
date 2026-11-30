# CPU Organization and Instruction Execution — Assessed Project Guide

**File:** `Projects/README.md`  
**Version:** 1.0  
**Discipline:** Computer Fundamentals  
**Stage:** Computer & Digital Foundation  
**Category:** Computer Hardware and Processor Architecture  
**Module:** 04 — CPU Organization and Instruction Execution  
**Phase:** F — Assessed project

## 1. Start here

This folder contains the assessed project: **Reproducible investigation of a tiny RV32I instruction sequence**. You will investigate a supplied program, predict its behavior for two input pairs, observe the architectural state in a controlled educational processor simulator, compare your predictions with the actual execution and demonstrate reproducibility. You will then assemble an engineering evidence report and apply the project acceptance rubric.

This is a validation project, not an assembly-programming assignment or a processor implementation. The main question is whether the observed register, memory and program-counter changes satisfy a written functional contract for both control-flow paths, including modular integer arithmetic and protection of register x0. A matching final answer alone does not establish correctness: the sequence of intermediate changes, skipped instructions, data accesses, initial state and stop boundary also matter.

### 1.1 Folder navigation

| File | Responsibility | When to use |
|---|---|---|
| [Module README](../README.md) | Curriculum scope, prerequisites and overall exit requirements | Before the module and at checkpoints |
| [Laboratory README](../Labs/README.md) | Common simulator setup, safety and evidence procedures | Before any simulator run |
| [Guided laboratory](../Labs/01-trace-a-tiny-instruction-sequence-in-a-simulator-guided-lab.md) | Fixture G and controlled variation | Before the independent lab |
| [Independent laboratory](../Labs/02-independent-practice-and-evidence.md) | Fixture I, independent reasoning and reset-separated repeat | Before project admission |
| `Projects/README.md` (this file) | Project orientation, admission, execution plan and evidence requirements | Before undertaking the project |
| [Project brief](01-trace-a-tiny-instruction-sequence-in-a-simulator.md) | Exact fixture P1/P2, task, implementation milestones and reference keys | During the project; keep keys closed while predicting |
| [Project acceptance criteria](project-acceptance-criteria.md) | Detailed twelve-row evaluation rubric, vetoes and acceptance workflow | Review requirements at entry; apply at submission |
| [Learning notebook](../learning-notes.md) | Independent project note, evidence index, correction record and mastery tracker | Throughout |
| [Practice questions](../practice-questions.md) | Formative remediation and transfer practice | As needed and before module review |
| [Module review and mastery check](../module-review-and-mastery-check.md) | Separate fresh knowledge and practical assessment and module exit decision | After project acceptance and remediation |

Links retain the original curriculum paths. A later file may not yet be present in a developing curriculum. Record it as pending rather than inventing its content or substituting another task. Do not modify original instructional files to store project work. The project brief owns the exact source listing and answer keys; the acceptance file owns the detailed scoring rules. This README explains how to use them together.

### 1.2 Learning outcomes

By completing the project independently, you should be able to:

- State the ISA, implementation model, initial state, functional contract and limits of a test before execution.
- Read a supplied sequence and decode representative R-, I-, S- and B-type instructions without writing a new program.
- Predict and explain register, memory and PC changes, both branch paths, two stores, readback and discarded writes to x0.
- Distinguish static instruction words from dynamically executed instructions; calculate aligned byte addresses and little-endian data representations.
- Collect actual simulator evidence with known provenance and compare it with a separately recorded prediction at each instruction boundary.
- Repeat the experiment from a verified initial state, investigate the first divergence and preserve the correction trail.
- Explain the relevance and limits of CPU performance equations, pipeline reasoning and ISA compatibility to this project.
- Produce a reproducible technical report and independently defend the evidence against the acceptance criteria.

### 1.3 Scope and boundaries

| Required in this project | Not required / deferred |
|---|---|
| RV32I instruction reading, tracing and manual field decoding | Designing an ISA, processor, decoder, RTL or simulator |
| Fixed synthetic fixtures and controlled input changes | Arbitrary assembly authoring or random program generation |
| Manual graphical simulation and evidence | Native execution of RISC-V binaries or host debugging |
| Architectural correctness and a reset-separated repeat | Exhaustive ISA conformance testing, formal verification |
| Hypothetical CPU time and pipeline calculations | Physical performance benchmarking, compiler optimization |
| ISA/ABI compatibility explanation | Setting up emulation, cross-compilation or containers |
| Plain Markdown or notebook report with evidence | Paid software, cloud account, hardware purchase or deployment |

The project does not establish that Ripes is correct for all programs or that a physical CPU behaves identically internally. It investigates a restricted set of instructions and test cases. It is foundational engineering practice, not a certification or proof of production AI-engineering proficiency.

## 2. Admission and readiness

This is Phase F. Complete all sixteen theory gates, the laboratory README's admission/safety gate, the guided G run and variation, the independent I run and its reset-separated repeat, and any required remediation before beginning the assessed live project. You must be able to work without the guided lab's step-by-step answers. A previous guided result cannot substitute for independent evidence.

| Prerequisite | Independent readiness check | Revisit if blocked |
|---|---|---|
| CPU organization and state (01–04) | Sketch PC, control, registers, ALU, memory and next-PC/writeback paths; distinguish ISA from implementation | Lessons 01–04 |
| Encodings, addressing and execution (05–09) | Decode one word, reconstruct a branch displacement, calculate a byte address and trace a supplied instruction | Lessons 05–09 |
| Performance and parallelism (10–14) | Calculate CPI/IPC with matched intervals; explain load-use/control hazards and why timing models differ | Lessons 10–14 |
| Architecture and compatibility (15–16) | Explain why an x86-64 or Arm64 host can simulate RV32I without natively executing its binaries | Lessons 15–16 |
| Laboratory setup | Identify actual P/B, initialize and verify registers/data, explain manual stop condition and safety | Laboratory README |
| Guided competence | Both G paths recorded and compared with predictions | Guided lab |
| Independent competence | I independently predicted, observed and repeated; discrepancies addressed and fresh case explained | Independent lab |
| Evidence discipline | S/D/O/U separated; original failed attempts retained; evidence locatable | Learning notebook |

### 2.1 Entry record (complete before starting)

| Item | Score or evidence reference | Status |
|---|---|---|
| Theory gates 01–16 | ___ | Pending |
| Lab admission and safety | ___ | Pending |
| Guided G and variation | ___ | Pending |
| Independent I and repeat | ___ | Pending |
| Required remediation and independent retest | ___ | Pending |
| Authorized tool/workspace available | ___ | Pending |
| Project brief and rubric available | ___ | Pending |

Use the inherited scale: 0 = absent or incorrect; 1 = partial or guided; 2 = independently correct with explanation and appropriate evidence. The readiness check is not the project grade. If a prerequisite is missing, return to that material and complete a fresh attempt. If no authorized simulator is available, complete the paper portion if useful, mark the live gate pending (U + reason), and do not claim project acceptance.

## 3. Environment, safety and reproducibility contract

Use the common seven-step setup in the [laboratory README](../Labs/README.md). Do not replace that workflow with guesses about a particular tool version. The project requires an authorized, compatible Ripes release v2.3.0 or later supporting the specified assembly syntax and relevant inspection controls. Verify the actual release, features and platform requirements before admission. Record the installed version/build and host operating system/architecture; do not assume a current or universal minimum hardware specification.

| Parameter | Required project convention |
|---|---|
| ISA | Ratified RV32I base integer ISA v2.1 |
| Functional model | Ripes RV32 single-cycle; optional extensions including M and C disabled |
| Integer registers | x0 always zero; x1–x31 general-purpose, 32 bits |
| Instruction size | 4 bytes in the supplied base fixtures |
| Data | Synthetic naturally aligned 32-bit words, little-endian |
| Integer operations | Results reduced modulo 2^32; interpretation stated separately |
| Flags | General integer condition flags N/A; BEQ compares registers directly |
| P | Actual program entry address verified in the program viewer |
| B | Actual data base verified in the memory view; x5 initialized to B |
| Starting registers | x6–x12 = 0, x0 = 0; x5 = B; other tool defaults recorded as relevant |
| Initial data | Four supplied words, with two output words initially zero |
| Execution | Manual steps; verify pre/post architectural state |
| Stop | Before executing sentinel `addi x0, x0, 0` at P+52 |

Notation: `R[xn]` is the current register bit pattern; `M32[a]` is a 32-bit word beginning at byte address a; `EA` is effective address. `P+offset` denotes an instruction's relative byte address, `B+offset` a data address. A label denotes an address, not an executed instruction. A PC offset is relative to the verified P; do not confuse it with the actual address or assume P=0 or B=0x10000000. Store an actual address in hex in your evidence and retain relative offsets for comparing runs.

### 3.1 Safety requirements — mandatory

Only use approved software, an authorized computer and a learner-owned workspace. Use the supplied synthetic inputs, not private or organizational data. No native RISC-V execution, real hardware or host-memory access, MMIO, privileged instructions, firmware changes, security bypass, administrator privileges, external-device access or unbounded programs are required. Do not modify installation settings, OS scheduling or CPU settings for this project. Do not upload personal data to browser tooling.

Check that the simulator's mapped data region includes the four words at B through B+15 and is separate from the instruction region and device ranges. Verify alignment and that no required address wraps around the end of the 32-bit address space. Do not proceed if the mapping is unknown. If assembly fails, a trap occurs, an unsupported opcode appears or data moves outside the allowed region, stop immediately, preserve the evidence and diagnose safely. Do not bypass controls or substitute an unverified executable. If only a paper route is available, retain predictions without inventing actual output.

The sentinel is an ordinary base instruction used as a marker, not a halt. Before each manual step check the PC. Stop when it equals P+52, before executing that instruction. There are fourteen static instruction words (56 bytes) including the marker and at most thirteen non-marker words; use thirteen as an upper bound on completed manual steps for each acyclic project run. If that bound is reached without the required stop, stop and investigate, rather than continuing. No automatic run or auto-clock is required.

### 3.2 What is controlled and what is observed?

A controlled experiment changes a specified input while holding the test method constant. Here the instruction sequence, model and initialization procedure are fixed. The input words differ between P1 and P2. P1 has unequal inputs; P2 has equal inputs. Both have two output words initially zero. The project brief provides the actual input values and exact listing. Do not alter instruction text or labels. For the required repeat, restore P1's original inputs and all starting state. Distinguish repeatability (same contract and inputs) from a controlled variation (different inputs under the same contract).

| Dimension | Control / required record |
|---|---|
| Instruction sequence | Identical static words for P1 and P2, verified against the brief after independent prediction |
| Inputs | Only the stipulated input data change between the two cases |
| Output initialization | B+8 and B+12 start at zero on every run |
| Processor | Same RV32I single-cycle model, release and extension selection |
| Address mapping | Verify actual P and B each time; if changed, document why and compare equivalent relative paths |
| Stop boundary | Same marker offset; exclude marker execution |
| Observations | Actual PC, register/data changes, branch path, counters and evidence references |
| Repeat | P1 from reset or fresh reload, verified prestate, separate run ID |

If an environmental difference cannot be explained, do not claim repeatability. A matching output under unknown initial conditions is not evidence of a controlled experiment. Retest after restoring the specified contract.

## 4. Project strategy: contract before execution

The functional contract tells you **what** the program must accomplish, independently of its instruction listing. The instruction trace explains **how** each architectural effect is produced. The observed trace shows **what actually occurred** in the specified simulator run. Use all three representations: independently computing the contract gives a second check on a mistaken trace.

For input words `a = M32[B]` and `b = M32[B+4]`, the contract in the brief computes a 32-bit difference, chooses an equal/unequal path, writes two outputs and reads them back. It also tests that a destination of x0 cannot change x0. The memory contract allows reads from the mapped data words, and writes only to the two output locations. Input words and the base register must hold. Derive the concrete results from the brief before opening its key. Do not treat this overview as a substitute for the actual fixture or functional contract.

```text
Written contract + supplied listing + verified initial state
                         |
                         v
             Independent prediction (D)
                 /                  \
       Contract result          Instruction trace
                 \                  /
                  Compare predictions
                         |
                         v
              Manual simulator run (O)
                         |
            Row-by-row expected vs actual
                 /                   \
          Match with evidence      First divergence
                 |                   |
                 |            Diagnose / correct / retest
                 |                   |
                 +-------------------+
                         |
           Repeatability + invariants + report
                         |
              Acceptance review (not automatic)
```

The run should not begin until the prediction has been recorded. Checking a static disassembly to establish the actual source or layout is not the same as reading a worked trace. If you consulted a worked solution before predicting, record that honestly as guided practice, and arrange a fresh case for independent evaluation.

## 5. Project execution milestones

Use the detailed instructions in the project brief; the following milestones describe your responsibilities and exit artifacts. Budget the module roadmap's suggested 5–8 focused hours for Phase F as an adjustable estimate, excluding remediation. Work at your own pace, pausing at evidence boundaries rather than rushing the result.

| Milestone | Work to complete | Exit artifact |
|---|---|---|
| 1. Charter | Define objective, functional contract, ISA/model, initial state, safety, stop boundary and test criteria; draw a CPU block diagram | Charter and annotated diagram |
| 2. Static review | Read every line, label and operand; verify all fourteen words and offsets; manually decode four distinct formats (SUB, ADDI, SW, BEQ as specified) | Static layout and decoding worksheet |
| 3. Independent prediction | Derive contract outputs, both dynamic paths, all PC updates, effective addresses, register writes and memory actions before viewing keys | D trace and final-state prediction for P1 and P2 |
| 4. Actual simulation | Run each case manually; capture pre/post state and evidence at the required operations; compare every row | Separate observed traces, snapshots and comparison |
| 5. Invariants and repeat | Check x0, x5, inputs, store boundaries, skipped instructions, readbacks and marker; repeat P1 from verified initialization | Invariant matrix and repeatability record |
| 6. Analysis | Compare static/dynamic counts, scoped CPI/IPC and raw counter deltas; solve the brief's hypothetical performance question and explain pipeline hazards and compatibility | Performance and architecture worksheet |
| 7. Report and acceptance | Assemble the evidence report, retain revisions, apply the twelve criteria and independently defend a fresh case | Report, evidence index and evaluated rubric |

### 5.1 Static review versus dynamic evidence

A static listing describes what exists in instruction memory. A dynamic trace describes instructions that complete in a particular execution. A conditional branch can skip a static word; its presence in the program viewer does not mean it executed. Similarly, the stop marker is assembled but deliberately not executed. Record the actual dynamic path in order, including the PC before and after each step. Count retired/completed instructions only within the defined single-cycle interval.

Use the instruction-field methods in [lesson 05](../05-opcodes-operands-and-machine-code.md), the addressing methods in [lesson 07](../07-memory-addressing-and-addressing-modes.md) and the execution method in [lesson 08](../08-fetch-decode-execute-and-writeback.md). The full encoding key is in the project brief and is intentionally not repeated here. If the disassembly uses register aliases, compare actual register indices and instruction words; aliases do not change the encoding.

### 5.2 Minimum run plan

| Run ID (suggested) | Test purpose | Required evidence |
|---|---|---|
| P1-01 | Unequal path | Independent prediction, manifest, complete actual trace, invariant checks |
| P2-01 | Equal path and wrap boundary | Independent prediction, manifest, complete actual trace, invariant checks |
| P1-02 | Repeat P1 | Reset/reload, reverified prestate, separate complete actual trace, comparison |
| Fresh-case ID | Transfer assessment | Independent explanation/prediction for a fresh supplied pair under reviewer rubric; actual run only if required by the assessment instructions |

Additional corrective runs receive new IDs; keep the original run. The fresh-case assessment is not a replacement for the mandatory P1/P2 and P1 repeat. Do not confuse the fresh project acceptance case with the separate final module practical assessment.

### 5.3 Required invariant checks

For each run record expected and observed status, with evidence. A write of the same value may leave a register or memory bit pattern unchanged; that is not proof the instruction was skipped. Use PC path, instruction semantics and, if available, control information to distinguish a hold, write of the same value and skipped instruction. Never infer a successful x0 check just because the initial value was zero: observe the specified attempted destination write and the subsequent zero value.

| Invariant / test | Evidence to retain |
|---|---|
| x0 is zero before and after attempted destination write | Pre/post register and instruction/PC record |
| x5 remains B | Initial/final base and full step comparison |
| Input words unchanged | Initial/final memory and per-step store audit |
| Stores target only B+8 and B+12 | Actual effective addresses and post-store word/byte values |
| Both readbacks match stored bits | Store and corresponding load evidence, x11/x12 final values |
| Both specified control-flow paths correct | Actual PC transitions and comparison operands; skipped offsets identified |
| Marker not executed | Last completed instruction and PC=P+52 |
| No general integer flags invented | N/A in the trace and explanation |
| Other architectural state not unexpectedly modified | Register comparison and bounded memory-write checks within inspected synthetic region |

Do not claim to have observed every address in a 32-bit space. The no-unintended-write claim is scoped to the inspected mapped region and executed instruction/address evidence.

## 6. Evidence, report and revision control

Use the S/D/O/U discipline from the laboratory and learning notebook. S = supplied fixture or specification; D = derived prediction, calculated value or model result; O = actual observation with run context and evidence; U = unavailable or unknown with a reason. A reference key is not O. A screenshot without known model, initial state or run ID may not establish the required behavior. If you cannot observe a specific internal control signal, mark it U and explain the corresponding architectural reasoning separately. Do not turn an unavailable observation into a zero.

### 6.1 Workspace organization

Keep the work outside the frozen instructional tree in a folder you own. The following names are suggestions only, not new required curriculum files. A notebook with equivalent clearly indexed content is also acceptable.

```text
cpu-project-workspace/
  run-manifest.md
  P1-prediction.md
  P2-prediction.md
  P1-observed.csv
  P2-observed.csv
  P1-repeat-observed.csv
  static-decoding.md
  architecture.svg (or text diagram)
  evidence/    (actual snapshots or equivalent state records)
  review.md
  project-report.md
```

Record the release source and version, model and extensions, host OS/architecture, run date, fixture identity, listing version, actual P/B, initialization, initial words and register values, stop offset, raw counter boundaries, observation files and any changes. Retain the original source and prediction separately from corrected versions. Use a unique run ID per attempt and relate any correction to its original run. Use meaningful relative evidence paths and avoid machine-specific private paths. Keep actual numeric state intact when redacting personal identifiers; note redactions.

### 6.2 Manifest and evidence index (blank template)

| Field | Learner entry |
|---|---|
| Run ID, date, fixture and listing identity | ___ |
| Tool version/build and official distribution source | ___ |
| Host OS/architecture, processor model, enabled extensions | ___ |
| P, B, mapped data range and alignment | ___ |
| Initial register state and four data words | ___ |
| Static layout evidence and stop offset | ___ |
| Prediction record and order of attempt | ___ |
| Observed trace, snapshots and counter start/end | ___ |
| Discrepancies, original run reference and retest | ___ |
| Result status, limitations or U + reason | ___ |

| Evidence ID | Run ID | S/D/O/U | Description and relative path | Associated criterion |
|---|---|---|---|---|
| ___ | ___ | ___ | ___ | ___ |

The next file provides the project-specific trace worksheets. Record both expected and actual PC, decoded word, operands, effective address, register and memory actions and next PC for every completed instruction. Preserve actual screenshot or equivalent state evidence for load, store, branch, attempted x0 write and final state. Record initial state as well. The trace must identify skipped offsets and why they were not executed. Keep enough evidence to make the claim reproducible, not a collection of unlabeled screenshots.

### 6.3 Discrepancy management

When an observation differs from the prediction, identify the first divergent state rather than adjusting the final answer to fit. Recheck the static instruction word, actual P/B and initial state before arithmetic. Classify the issue: instruction decode, operand/sign interpretation, addressing, branch path, initialization, simulator model/configuration, observation boundary, counter definition or unknown. Change only a justified factor, record the reason, repeat from a verified initial state and compare again. An unknown remains unknown until investigated. A reset without a new trace does not prove a fix. Do not conceal a failed attempt, including a failed repeat.

| Discrepancy ID/run | First divergence | Expected (D) | Actual (O or U) | Cause hypothesis | Correction | Retest ID/result |
|---|---|---|---|---|---|---|
| ___ | ___ | ___ | ___ | ___ | ___ | ___ |

Record 'no discrepancies observed' only after a real row-by-row review, with its scope and evidence. Paper-only work cannot have an observed comparison result. Retain an empty or pending log rather than asserting success without a run.

### 6.4 Report contents

Your report should be understandable by a reviewer who did not watch the simulator session. Use plain Markdown or a notebook with supporting evidence. Include:

1. Objective, scope, functional contract, ISA/model and limitations.
2. Environment and source provenance, actual P/B, initial states and stop boundary.
3. Annotated CPU/datapath diagram and explanation, static instruction table and manual four-format decode.
4. Independently saved P1 and P2 predictions, including independently calculated contract results.
5. Actual pre/post instruction traces and initial/final snapshots with evidence references.
6. Invariant matrix, both branch paths, both stores/readbacks, byte order and wrap interpretation.
7. P1 repeat evidence, discrepancy log, retained revisions and corrective retest where needed.
8. Performance supplement, ideal pipeline diagram, hazard reasoning and architecture/compatibility paragraph.
9. Conclusion based on evidence, unresolved limitations, evaluated rubric and next-step readiness.

Use the module roadmap's source register through the [module README](../README.md) to locate the required architecture specification and official Ripes documentation (and performance source for the analytical supplement). In your learner report cite the relevant source section/version and official tool/release links, distinct from your own observations. Do not claim that reading documentation is proof that your platform executed the test.

## 7. Analytical supplement and optional extension

Use [lesson 10](../10-clock-cycles-frequency-cpi-and-ipc.md) for performance calculations and [lesson 11](../11-instruction-pipelining-and-hazards.md) for the pipeline model. Complete the specified hypothetical CPU-time problem in the brief without using simulated clock speed as a GHz measurement.

For an interval with N retired instructions and C cycles, CPI=C/N when N>0, IPC=N/C when C>0. With constant frequency f, execution time t=C/f=N×CPI/f. Ideal single-cycle CPI and IPC are 1 if exactly one instruction retires per counted active cycle and the interval contains no other cycles. Record actual before/after simulator counters and the boundary if available; report differences honestly rather than forcing those ratios. A zero denominator is undefined, not zero. Simulator animation speed is not a physical CPU clock. Explain why a real pipeline can have hazards, varying CPI and memory waits.

Optional only: use a full five-stage model with correct forwarding/hazard detection if the installed version supports it. Reinitialize and compare final architectural results, not assumed cycle equivalence. Apply the brief's separate retirement-boundary and manual step-bound rules (example maximum 80 cycles). A pipeline's fetch PC at the marker is not evidence that earlier architectural effects have retired; verify drain/completion and the scope of retired counts. If the correct stop/retirement boundary cannot be established, record the optional comparison as inconclusive. Do not use a deliberately hazard-incorrect model as a correctness baseline. Optional exploration cannot offset a missing mandatory single-cycle run.

In the report, explain why an x86-64 or Arm64 host may run a compatible Ripes application that models RV32I, while the supplied RV32I machine instructions themselves are not native x86-64 or Arm64 instructions. Native software compatibility also depends on mode, supported extensions, OS, ABI and dependencies. No emulator installation, cross-compilation, container deployment or real hardware measurement is required.

## 8. Project acceptance and learning gate

Review [project-acceptance-criteria.md](project-acceptance-criteria.md) before undertaking the work and use its detailed evidence rules at assessment. The index below is a navigation aid, not a substitute for that rubric or an awarded grade. All twelve criteria must independently meet score 2; safety and evidence-integrity vetoes must both be clear. A total of 24/24 is necessary under the proposed rubric, but it does not compensate for either veto. Scores remain unassessed until an actual evaluation.

| ID | Acceptance area | Evidence location / score |
|---|---|---|
| A1 | Scope, ISA and environment | Pending |
| A2 | Datapath/state model | Pending |
| A3 | Initial states and static layout | Pending |
| A4 | Manual machine-code decoding | Pending |
| A5 | P1 trace prediction and run | Pending |
| A6 | P2 trace prediction and run | Pending |
| A7 | Address and memory correctness | Pending |
| A8 | Control and state invariants | Pending |
| A9 | Reproducibility and discrepancy diagnosis | Pending |
| A10 | Performance and pipeline reasoning | Pending |
| A11 | Architecture/compatibility explanation | Pending |
| A12 | Evidence quality and independence | Pending |

**Safety veto:** any unauthorized activity, tool/security bypass, unsafe host execution or private data exposure blocks acceptance. Stop, remediate and only retry when safe.  
**Evidence-integrity veto:** fabricated observations, copied expected results labelled actual, hidden discrepancies or unsupported completion claims block acceptance. Correct the evidence record, then repeat independently. Neither veto is cleared merely by reading these requirements.

A paper-only attempt can provide useful conceptual evidence but cannot satisfy the live-run or repeatability criteria. If any row is pending, partial or incorrect, the project is not accepted. Review the evidence, explain a selected instruction without the key and complete the fresh-input assessment specified by the rubric. Address each weak criterion with the corresponding lesson and a fresh attempt rather than averaging scores or repeating a memorized result. Save the evaluation date, reviewer/self-assessment context and evidence references. Do not award a project grade in this README.

### 8.1 Readiness self-check before opening the project brief

Answer independently; revisit the indicated material if needed. These questions check project procedure, not the project fixture's answer key.

| Question | Expected reasoning (check only after attempting) |
|---|---|
| Why are both P1 and P2 required? | They cover different specified control-flow cases under the same instruction contract. |
| Why repeat P1 separately? | Reproducibility requires a new observation from verified restored state, not merely another input or a reset action. |
| Can a matching final register prove the entire trace? | No; PC path, addresses, intermediate state and invariants must also be checked. |
| Why not execute the sentinel? | It is a marker, not a halt; executing it changes the measurement boundary. |
| What should be recorded if a required observation is inaccessible? | U + reason, relevant evidence and pending live criterion, not a copied expected value. |
| What if eleven criteria score 2 and one scores 1? | Not accepted; every criterion must be at 2, and both vetoes must be clear. |

If you cannot answer independently, revisit the relevant lesson or laboratory procedure and reassess readiness. This check does not replace any theory, lab, project or module gate.

## 9. Handoff and engineering relevance

The practical method here mirrors small-scale engineering validation: declare a contract, control variables, predict independently, observe actual behavior, compare, reproduce and explain limits. Later in data engineering, ML systems, MLOps and AI infrastructure, similar reasoning supports regression tests, pipeline investigations, architecture compatibility checks and reproducible performance analysis. These are analogous engineering methods, not claims that this tiny CPU experiment measures a model-serving system or establishes production readiness.

Complete one independent project note in [learning-notes.md](../learning-notes.md), including a diagram, calculation, limitation, independent attempt, evidence references, discrepancy/retest and status. Preserve the accepted report, static decoding, trace records, manifest and evaluation for future review. Follow the remaining formative practice and fresh knowledge/practical mastery requirements. Project acceptance alone does not establish module exit; all core competencies at 2, the accepted project, fresh assessments and both vetoes cleared are required. The next module after successful exit is `05-Memory-Architecture-and-Hierarchy/`, not an automatic progression after this document.

**Next file in the project sequence:** [01-trace-a-tiny-instruction-sequence-in-a-simulator.md](01-trace-a-tiny-instruction-sequence-in-a-simulator.md). Begin only after the entry requirements are met and the brief and rubric requirements are available. Review the acceptance requirements at entry, keep worked keys closed during predictions, and apply the full rubric at submission. Learner/project status: **unassessed**.
