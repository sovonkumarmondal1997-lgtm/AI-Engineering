# CPU Organization and Instruction Execution — Project Acceptance Criteria

**File:** `Projects/project-acceptance-criteria.md`  
**Version:** 1.0  
**Discipline:** Computer Fundamentals  
**Stage:** Computer & Digital Foundation  
**Category:** Computer Hardware and Processor Architecture  
**Module:** 04 — CPU Organization and Instruction Execution  
**Phase:** F — Assessed project  
**Learner status:** Unassessed

## 1. Purpose and use

This document defines how to evaluate the project **Reproducible investigation of a tiny RV32I instruction sequence**. It is the acceptance contract, not another laboratory, a project implementation tutorial, a certificate or the final module examination. It specifies what evidence is sufficient, how each criterion is scored, how an independent explanation is tested, and what happens when an observation is missing or a test fails.

Read the criteria before beginning the project. Use them to plan evidence, not to copy expected results. After completing the project, apply the same criteria to your report and actual run records. If self-assessing, label the reviewer as self and keep the first independent attempt separate from the checked solution. If an external reviewer is available, let that reviewer select the fresh case and verify evidence. Neither route implies accredited certification.

| Related instructional file | Role |
|---|---|
| [Project orientation](README.md) | Admission, milestones, evidence plan |
| [Project implementation](01-trace-a-tiny-instruction-sequence-in-a-simulator.md) | Exact P1/P2 listings, required experiments, report, reference keys |
| [Laboratory setup](../Labs/README.md) | Safe common environment, initialization, stopping and evidence rules |
| [Guided lab](../Labs/01-trace-a-tiny-instruction-sequence-in-a-simulator-guided-lab.md) | G and controlled variation |
| [Independent lab](../Labs/02-independent-practice-and-evidence.md) | I and reset-separated repeat |
| [Module README](../README.md) | Prerequisites and learning sequence |
| [Learning notebook](../learning-notes.md) | Independent notes, evidence index and correction history |
| [Practice questions](../practice-questions.md) | Formative remediation |
| [Module review and mastery check](../module-review-and-mastery-check.md) | Separate fresh module-exit assessment |

Complete theory gates 01–16, the lab setup gate, G and its variation, I and its repeat before undertaking the assessed live project. Where a later curriculum file does not yet exist, retain the original path and mark its use pending. Keep all learner work in an authorized workspace outside the instructional tree. This rubric does not create evidence files or award any score automatically.

## 2. Scoring contract and acceptance decision

The inherited 0/1/2 scale applies to every criterion. Score the weakest mandatory component within a criterion; do not average its subcomponents. An independent explanation is the learner's own reasoning, not a recitation of a checked key.

| Score/status | Meaning | Example |
|---|---|---|
| 0 | Absent or incorrect demonstrated competence | Wrong branch displacement or no submitted required decoding after evaluation |
| 1 | Guided or partial competence | Correct output but trace requires answer-key guidance, or a required check is incomplete |
| 2 | Independently correct, with required evidence and explanation | Correct decode and explanation, independently reconstructed, with verifiable worksheet |
| Pending (unscored) | Not yet evaluated or essential access/evidence unavailable | Authorized Ripes cannot be opened; observation marked U with reason |

Pending is not an additional numerical score. Distinguish a task not yet assessable from an evaluated failure: missing required evidence in an otherwise assessable submission can justify 0 or 1; unavailable live access leaves relevant practical requirements pending. Do not turn U into a fabricated O or award 2 by assumption. A paper-only attempt can meet genuinely conceptual requirements but cannot establish live run, reset or simulator proficiency. A guided result cannot receive 2 until independently demonstrated on an appropriate fresh task and the required original evidence is also complete.

Let A1 through A12 be the twelve criterion scores, when all are evaluated. Maximum total = 12 × 2 = 24. The rule is noncompensatory: acceptance requires A1=A2=...=A12=2, no pending mandatory requirement, and both safety and evidence-integrity vetoes cleared. A total of 23/24 is not acceptance. A total of 24/24 with a failed or unresolved veto is not acceptance. Do not use percentages, weighted averages, extra credit or optional pipeline work to compensate for a missing mandatory item.

| Hypothetical review situation (not learner results) | Decision |
|---|---|
| All 12 criteria independently at 2; both vetoes cleared | Accepted |
| Eleven at 2 and one at 1; both vetoes cleared | Not accepted; remediate and retest |
| Conceptual work correct but live runs unavailable | Pending live requirements; not accepted |
| All numerical scores 2 but evidence integrity failed | Not accepted; invalidate affected evidence |
| All scores 2 but safety status unresolved | Pending review; not accepted |

Keep the threshold fixed during assessment. A proposed change needs explicit curriculum review, versioning and reassessment, not an ad hoc exemption. The project is only one required component of the separate module gate. No external certification or production readiness follows from this result.

## 3. Original twelve acceptance criteria

The following table defines the required score-2 evidence. All rows are mandatory. The detailed anchors in section 4 operationalize the same requirements; they do not replace or relax them.

| ID | Criterion | Required evidence for score 2 |
|---|---|---|
| A1 | Scope, ISA and environment | RV32I selected, model/version recorded, extensions off, safe workspace, source provenance, no unsupported claims. |
| A2 | Datapath/state model | Accurate diagram and written explanation of control, ALU, PC, registers, memory, writeback; IR/flags limitations. |
| A3 | Initial states and static layout | P/B verified, correct registers/data both runs, all static words/offsets including sentinel verified, no fabricated addresses. |
| A4 | Manual machine-code decoding | Four distinct formats decoded correctly, branch immediate reconstructed, signed/byte order reasoning. |
| A5 | P1 trace prediction and run | All 12 pre/post steps, PC path, branch outcomes and register/memory actions agree, evidence attached. |
| A6 | P2 trace prediction and run | All 11 steps, correct skipped path, wrap result and PC, actual observation separately recorded. |
| A7 | Address and memory correctness | Correct EA, aligned accesses, both stores/readbacks, initial input words unchanged, byte-order explanation. |
| A8 | Control and state invariants | x0 unchanged on attempted write, x5 unchanged, skipped instruction/stop not executed, no flags invented. |
| A9 | Reproducibility and discrepancy diagnosis | Fresh P1 repeat with correct initialization, same required architectural results, first mismatch analysis or verified no discrepancy, retained revisions. |
| A10 | Performance and pipeline reasoning | Dynamic/static count, scoped CPI/IPC arithmetic, hypothetical time, correct hazard/timeline explanation; no simulator-to-silicon extrapolation. |
| A11 | Architecture/compatibility explanation | ISA versus implementation, x86-64/Arm64/RV32I difference, native vs simulation and ABI/extension checks. |
| A12 | Evidence quality and independence | Complete report with expected/observed separation, reproducible steps, source links and evidence refs, independently explains fresh case. |

## 4. Detailed scoring anchors and verification procedure

For each row, inspect the referenced artifact, check it against the project contract, ask the learner to justify a selected detail, and record the precise evidence reference. The examples of 0 and 1 below are illustrative, not an exhaustive classification. Apply the general scoring contract if a different problem occurs. A single evidence item may support more than one criterion, but every criterion must be independently checked. In all rows, unsafe behavior and dishonest evidence are evaluated separately under section 8.

### A1 — Scope, ISA and environment

**What to establish:** the test concerns a small synthetic RV32I program, not a real hardware benchmark or full processor implementation. The primary model is the authorized RV32 single-cycle Ripes processor, version v2.3.0 or later with the necessary features; optional extensions disabled. The host architecture and simulated ISA are different layers.

- Inspect the charter, source provenance, environment/version, actual model name, extension setting, authorization and workspace. Require a date/run ID and evidence of configuration. If a platform cannot provide required features, mark the practical work pending.
- Ask why optional compressed instructions are disabled, why host ISA need not be RV32I, and why the simulator's animation speed is not a physical clock frequency.
- Check stated limitations and safe scope. No native execution, arbitrary host addresses, privileged operations, or uncontrolled run. Confirm the sentinel rule before opening the simulator.

**0:** scope or ISA fundamentally wrong, or required environment record absent after evaluation. **1:** scope understood with prompts or an incomplete manifest. **2:** correct independently, with recorded authorized configuration, provenance and limits. An unresolved authorization is a separate safety blocker.

Revisit [01](../01-stored-program-concept-and-von-neumann-harvard-architectures.md), [04](../04-instruction-set-architecture-versus-microarchitecture.md), [15](../15-x86-64-arm64-and-risc-v-risc-cisc-intuition.md), [16](../16-32-bit-64-bit-and-instruction-set-compatibility.md) and the lab setup guide.

### A2 — Datapath/state model

**What to establish:** the diagram and explanation connect instructions to state updates rather than merely name components. Inspect PC, instruction memory/fetch path, decoder/control, register file, ALU, data memory, immediate path, next-PC selector and register-writeback selector. A single-cycle teaching model may use combinational instruction signals rather than a mandatory dedicated instruction register (IR). RV32I has no general integer condition-flags register. An internal comparison signal is not persistent architectural flags.

Ask the learner to follow one load, one store and one branch through the diagram. Load: base plus offset, data-memory read and writeback. Store: address from ALU, data from source register, no destination register write. Branch: compare source register values and select next PC. Verify that ordinary PC progression uses PC+4 in the selected uncompressed fixture, not a fixed rule for every ISA.

**0:** diagram or explanation reverses essential paths or confuses flags/state. **1:** labels mostly correct but unable to independently explain a path or limitation. **2:** diagram, selectors, control and state explanation all correct independently; evidence is the annotated diagram and oral/written defense.

Revisit [02](../02-cpu-datapath-control-unit-and-alu.md), [03](../03-registers-program-counter-instruction-register-and-status-flags.md), [08](../08-fetch-decode-execute-and-writeback.md).

### A3 — Initial states and static layout

**What to establish:** each required run begins with verified state, not a plausible assumption. Inspect manifests, source listing, assembly/disassembly, raw words and initial snapshots for P1 and P2. P1 repeat initialization is additionally checked in A9. Record actual P (entry) and B (first data word) separately for each run; don't substitute example addresses. Four aligned data words occupy 16 bytes. Fourteen 4-byte static instruction words occupy 56 bytes, including the sentinel at P+52. These counts describe the selected fixture, not dynamic execution.

Check P1 initial words 9,5,0,0; P2 5,5,0,0; x0=0, x5=B, x6–x12=0 and PC=P. Record other register defaults rather than assume all registers start at zero. Both listings have identical instruction words. Labels and directives are not instructions. Check every static word and byte offset against the project key after the learner's worksheet is recorded. The labels `equal`, `save`, `stop` are resolved to instruction addresses; the final marker must be present but not executed.

**0:** wrong initial inputs/base or instruction layout, no valid verification. **1:** partial layout or correct values with missing independent checks. **2:** all static and initial-state requirements independently verified with actual evidence for both runs. If live state cannot be observed, pending.

Revisit [03](../03-registers-program-counter-instruction-register-and-status-flags.md), [05](../05-opcodes-operands-and-machine-code.md), [07](../07-memory-addressing-and-addressing-modes.md), [09](../09-assembly-language-reading-without-writing-programs.md).

### A4 — Manual machine-code decoding

**What to establish:** four distinct formats are decoded manually: the project SUB (R), ADDI to x10 (I), SW from x10 (S) and BEQ comparing x8 to x0 (B). Inspect raw word, bit fields, register numbers, opcode/funct3/funct7 where applicable, immediate reconstruction, sign extension, semantics and increasing-address little-endian bytes. The branch displacement is measured from the current branch PC, not PC+4 or the data base. The implicit low bit of the B immediate is zero. No rd field for store or branch.

Do not require a learner to write assembly or install an assembler. An available encoding chart may be used as a reference, but decoding must be done by the learner without the completed answer. Ask for one selected field or reconstructed immediate with the key closed. Compare against the project reference keys after recording the attempt.

**0:** cannot decode a required format or interprets it incorrectly. **1:** some correct formats but requires a worked answer or omits a required reasoning step. **2:** all four formats and associated byte/sign/target reasoning correct independently, with worksheet and explanation. Revisit [05](../05-opcodes-operands-and-machine-code.md), [06](../06-load-store-arithmetic-logic-and-branch-instructions.md), [07](../07-memory-addressing-and-addressing-modes.md), [09](../09-assembly-language-reading-without-writing-programs.md).

### A5 — P1 trace prediction and run

**What to establish:** full independent predicted trace and actual P1 execution agree at each of the twelve relevant instruction boundaries. Require original prediction, run ID, pre/post PC, raw instruction, operand values, effective addresses where applicable, destination/register holds, memory read/write, branch direction and final snapshot. Inspect skipped offsets and stop condition, not merely final output. Confirm unequal path uses OR and the always-true BEQ to skip the equality ADD. Check the x0 destination attempt was executed and the marker was not.

Ask the learner to derive the result from the input pair using the functional contract, then justify a reviewer-selected trace row without the key. Check all twelve rows against the project reference and actual evidence; mark unresolved discrepancies, including unexplained counter differences. A corrected result must have a separately recorded fresh test, not a modified observation.

**0:** wrong path or incorrect state trace without correction, or no trace after assessment. **1:** partial or guided trace or incomplete evidence. **2:** independent correct twelve-row prediction and matching complete actual trace, evidence and explanation. Live access missing: pending. Revisit [06](../06-load-store-arithmetic-logic-and-branch-instructions.md), [07](../07-memory-addressing-and-addressing-modes.md), [08](../08-fetch-decode-execute-and-writeback.md), guided lab, project milestones 3–4.

### A6 — P2 trace prediction and run

**What to establish:** change only input data, not code. Verify all eleven required actual and predicted rows. Equal input words yield a zero difference; BEQ compares register contents and skips the unequal path (both OR and the always-true branch). The decrement from zero gives 0xFFFFFFFF as a 32-bit bit pattern, unsigned 4,294,967,295 or signed −1. Inspect the actual stores, readbacks, discarded x0 write and PC boundary. Different decimal display formats do not change the bits. The wrap itself does not set general RV32I condition flags or cause an arithmetic overflow trap.

Ask why the branch is taken without a saved zero flag and how the static code can be the same while the dynamic path changes. Preserve the learner's independent prediction, actual trace and evidence separately.

**0:** incorrect equal path or wrap interpretation not corrected. **1:** guided or incomplete trace, including missing branch/byte evidence. **2:** all eleven steps, skipped path, wrap result and actual observation correct independently. Live access missing: pending. Revisit [03](../03-registers-program-counter-instruction-register-and-status-flags.md), [05](../05-opcodes-operands-and-machine-code.md), [06](../06-load-store-arithmetic-logic-and-branch-instructions.md), [08](../08-fetch-decode-execute-and-writeback.md).

### A7 — Address and memory correctness

**What to establish:** effective address (EA) equals the base register plus sign-extended immediate, under the stated RV32I aligned synthetic-memory contract. For the fixtures, x5=B, B is aligned and B+0, B+4, B+8, B+12 are distinct aligned byte addresses. Inspect all loads and both stores; compare memory before/after and verify x11/x12 read exactly the stored bit patterns. Input words must be unchanged. Only the two intended output words may be written in the fixture. Establish this from the observed executed instructions, addresses and inspected mapped words, not from a claim to have scanned host memory.

Ask the learner to convert one output to four little-endian bytes in increasing address order. Check that a 32-bit word uses four bytes rather than four words. Distinguish the store's source data from the address base. Reject stale memory carried over from earlier runs.

**0:** incorrect EA, wrong store/readback or input corruption uncorrected. **1:** addresses correct with missing memory/byte checks or prompts. **2:** correct independent EA, alignment, both stores/readbacks, unchanged inputs and byte reasoning, supported by actual evidence. Revisit [07](../07-memory-addressing-and-addressing-modes.md), [08](../08-fetch-decode-execute-and-writeback.md), lab setup.

### A8 — Control and state invariants

An invariant is a property that must hold at the relevant observation boundary regardless of branch path. Inspect the invariant matrix for P1, P2 and repeat where applicable.

| Invariant | Verification action |
|---|---|
| x0 always reads zero | Before and after attempted ADDI to x0, and all recorded boundaries |
| x5 remains B | Initial, relevant address calculations and final state |
| Only specified destinations change | Compare observed state deltas; unchanged values are meaningful |
| Branch selection correct | Compare operands, target, fall-through and actual next PC |
| Skipped instructions never execute | Compare full executed PC sequence; do not infer from final values alone |
| Sentinel not executed | Stop with PC=P+52 before the marker's clock step |
| No invented status flags | Record N/A for general RV32I integer flags; internal signals distinct |
| No unintended stores | Cross-check executed store words, effective addresses and memory evidence |

A write of the same value and no write can leave identical snapshots. Distinguish them using the decoded instruction, control information if available, executed path and evidence, not value equality alone. The x0 destination attempt is an executed instruction with a discarded register result; it is not a skipped instruction. Do not perform fault injection or unsafe memory experiments to test invariants.

**0:** an invariant is violated or misunderstood and not corrected. **1:** some correct but incomplete evidence or prompted explanation. **2:** all relevant invariants correct independently and supported by the required traces. Revisit [03](../03-registers-program-counter-instruction-register-and-status-flags.md), [06](../06-load-store-arithmetic-logic-and-branch-instructions.md), [08](../08-fetch-decode-execute-and-writeback.md), [12](../12-branch-prediction-and-speculative-execution-intuition.md).

### A9 — Reproducibility and discrepancy diagnosis

**What to establish:** P1 is repeated after a reset or fresh load, using the same instruction bytes and verified initial values. A new run ID, manifest, actual trace and initial/final evidence are mandatory. If actual P/B differ across runs, compare equivalent relative offsets and base-relative values and explain the mapping change; do not pretend absolute addresses are identical. Verify required intermediate/final state and path, not just the same final output. The repeat is not P2 and cannot be a copy of the first run's trace.

Inspect discrepancy log. For each mismatch locate earliest differing instruction/state, compare expected and observed, classify likely cause, justify a correction and link the new actual run. Preserve failed predictions and observations. If no discrepancy is found, require the comparison record that supports that conclusion. Repeating an erroneous result proves neither correctness nor acceptance. If counters use different boundaries, document them before interpreting metrics.

**0:** no valid repeat after assessment or unresolved wrong required state. **1:** partial repeat, incomplete prestate verification or guided diagnosis. **2:** actual fresh P1 repeat with correct initialization and matching required architectural results, independent diagnosis or verified no discrepancy, retained evidence history. No simulator access: pending. Revisit [independent lab](../Labs/02-independent-practice-and-evidence.md), lab setup and project milestone 5.

### A10 — Performance and pipeline reasoning

**What to establish:** distinguish fourteen static words from the two dynamic instruction counts and exclude sentinel. For a specified one-retirement-per-active-cycle single-cycle model, ideal CPI=1 and IPC=1; this is a conditional model result. Inspect actual counter start/end values and scope if exposed; if unavailable, record U and explain rather than invent counters. Record actual manually counted executed path. An unavailable optional statistics display is not a substitute for the required instruction trace, and a mismatch with the ideal requires explanation rather than forced numbers.

The learner must solve the separate supplied hypothetical problem (300 million retired instructions, CPI 1.5, clock 2.5 GHz), with units, cycle count, CPI/IPC and execution time. Check the four-independent-instruction five-stage schedule including fill/drain, one project load-use dependency and one branch control hazard, with appropriate stall/forwarding/flush explanation. Ideal stage assumptions must be explicit. Do not infer actual hardware timing, energy or speedup from simulator controls. Optional full-pipeline observations are not required; a fetch PC at a marker is not a retirement boundary.

**0:** incorrect calculations or unsupported physical timing claim not corrected. **1:** some correct reasoning but missing derivation, timing diagram or hazard explanation. **2:** all mandatory performance and pipeline reasoning independently correct, statistics addressed honestly, no physical extrapolation. Revisit [10](../10-clock-cycles-frequency-cpi-and-ipc.md), [11](../11-instruction-pipelining-and-hazards.md), [12](../12-branch-prediction-and-speculative-execution-intuition.md), [13](../13-superscalar-and-out-of-order-execution-intuition.md).

### A11 — Architecture/compatibility explanation

**What to establish:** ISA is the software-visible instruction contract, microarchitecture its implementation, ABI the software binary interface. An x86-64 or Arm64 host runs a simulator compiled for a compatible host environment; the simulator represents RV32I instructions and state, rather than requiring native RV32I execution. Compare instruction families and relevant widths/encodings. Do not infer compatible machine code from identical mnemonics, a shared 64-bit label, or RISC/CISC category. Native execution also depends on execution mode, extensions, OS, executable format, ABI and dependencies. A compatible rebuild or supported translation/emulation may solve a mismatch, but requires separate checks.

Ask a fresh hypothetical: could an x86-64 Linux binary be executed directly on an Arm64 Linux CPU just because both use Linux and 64-bit registers? Explain the provisional decision and missing requirements. No installation or actual execution is required.

**0:** confuses native execution, ISA or simulation. **1:** correct broad distinction but missing compatibility constraints or independent explanation. **2:** complete independent architecture comparison and explanation with explicit limits. Revisit [04](../04-instruction-set-architecture-versus-microarchitecture.md), [15](../15-x86-64-arm64-and-risc-v-risc-cisc-intuition.md), [16](../16-32-bit-64-bit-and-instruction-set-compatibility.md).

### A12 — Evidence quality and independence

**What to establish:** report contains the project charter, scope, environment, model, original listings, static layout/decodes, both independent predictions, actual traces and final snapshots, invariant checks, reset-separated repeat, discrepancy history, analysis, compatibility explanation, conclusions and unresolved limitations. Evidence links resolve to actual artifacts; source links/sections in the learner report refer to sources actually consulted (use the established module source register). Verify S/D/O/U classification and ordering of attempts. Inspect one independently written project note and correction register. Ask learner to explain a selected instruction and a fresh input case with completed keys closed.

**0:** report or core evidence absent after evaluation, or independent explanation incorrect. **1:** incomplete report, guided explanation or missing fresh-case check. **2:** complete, auditable report with reproducible instructions, actual evidence and independent defense plus fresh-case transfer. Pending when essential actual evidence or the defense has not been assessed. Misrepresentation is also an evidence-integrity veto, regardless of row score. Revisit [learning notes](../learning-notes.md), project milestone 7, and lab evidence procedures.

## 5. Evidence inspection and mandatory run matrix

S = supplied contract or fixture. D = derived prediction/calculation. O = actual observed run with context/date and evidence reference. U = unknown or unavailable with reason. These labels describe provenance, not quality grades. Correct D does not become O when it matches a supplied key. A learner-authored prediction remains D even after successful comparison. For a source or tool claim, distinguish documented capability from actual observed operation.

| Required run | Initial data words (S) | Required evidence | Status |
|---|---|---|---|
| P1 initial | 9, 5, 0, 0 | Independent prediction; actual trace; verified initial/final state; invariant checks | Pending |
| P2 initial | 5, 5, 0, 0 | Independent prediction; actual trace; verified initial/final state; invariant checks | Pending |
| P1 repeat | 9, 5, 0, 0 | Separate run ID; verified reset/reload; actual repeat trace; comparison | Pending |
| Fresh case | Reviewer-selected safe input pair, other words zero | Independent written reasoning and defense; actual run if used, separately evidenced | Pending |

The fresh case tests transfer and does not replace any of the three required live runs. A fresh paper trace is sufficient for this specific transfer check when the original practical evidence is complete; it never substitutes for those runs. Optional pipeline comparison is additional only and cannot affect the mandatory threshold.

### 5.1 Evidence manifest checklist

| Evidence category | Inspection check | Actual reference / status |
|---|---|---|
| Authorization and configuration | Version, host OS/architecture, model, extensions, source and run date | ___ |
| Fixture and static worksheet | Exact listing and all words, offsets, bytes; four manual decodes | ___ |
| Initialization | P/B, PC, x0, x5, x6–x12, input/output words and other register defaults | ___ |
| Prediction | Original independently recorded attempts for P1/P2 before checking keys | ___ |
| Actual trace | All executed instructions; observed pre/post PC and affected state | ___ |
| Memory and branch evidence | Both stores/readbacks, direction, skipped offsets, final state | ___ |
| Invariants | x0 destination attempt, x5, unchanged inputs, correct stop | ___ |
| Repeat | New manifest, reset state and repeat trace, comparison | ___ |
| Analysis | Datapath, performance exercise, timeline/hazards, compatibility | ___ |
| Discrepancy/revisions | Original evidence retained, correction, retest or verified no discrepancy | ___ |
| Report/notebook | Complete report, source provenance, independent note, evidence index | ___ |
| Independent defense | Selected instruction and fresh-case prediction, assessment record | ___ |

Evidence need not be a screenshot of every instruction if equivalent actual state records are adequate, but every required row must be traceable. Representative initial, branch, memory-write, x0 attempt and final screenshots or equivalent evidence must substantiate the claims. Keep raw traces and preserve relevant numeric values when redacting personal identifiers; note the redaction. Never submit private data or credentials. Link only to existing artifacts; blank entries are not evidence.

### 5.2 Comparison record (blank template)

Use for each run and repeat. State comparisons must include no-change cases and the reason an observation is missing. Use absolute PC and relative offset together when useful.

| Run / step | Expected PC / state (D) | Actual PC / state (O or U) | Match / mismatch / pending | Evidence ID | Explanation or action |
|---|---|---|---|---|---|
| ___ | ___ | ___ | ___ | ___ | ___ |

Inspect the original prediction before seeing any corrected version. If an instructor provides the correct value, mark that attempt guided. Do not relabel corrections as independent first attempts. A later independent demonstration and actual retest may establish score 2 once all mandatory evidence is valid.

## 6. Reviewer workflow

```text
Check admission / safety / evidence provenance
       |
       v
Verify manifests and actual P1, P2, repeat traces
       |
       v
Compare contract, independent predictions and observations
       |
       v
Review all A1-A12 and conduct independent defense / fresh case
       |
       v
Record scores and both veto decisions
       |
       +-- any required criterion below 2 or pending, or veto not clear
       |       -> not accepted / pending -> remediate -> fresh review
       |
       +-- all 12 at 2 and both vetoes clear -> project accepted
                                               (module gate still separate)
```

1. Confirm admission and safety before the project. If blocked, stop live work; do not bypass restrictions.
2. Inspect evidence manifest and actual artifacts before assigning scores. Verify that run IDs, data, code, model and state align.
3. Compare complete trace rows with the project reference, checking address and PC boundaries. Inspect first mismatches before final values. Verify reset-separated repeat.
4. Evaluate each criterion using section 4. Ask the learner to explain one selected instruction and then attempt a new safe input pair with keys closed. Preserve the original response.
5. Score only evaluated rows; record pending requirements distinctly. Review both vetoes, including any earlier issue and evidence of remediation. No score overrides a veto.
6. Record decision, affected criteria, corrective actions, reviewer/date and evidence paths. Do not issue a completion claim without meeting the threshold.
7. Transfer actual project status and references to the learning notebook. If accepted, complete formative remediation and the separate final module assessment; if not, revisit and retest the affected skills.

## 7. Independent defense and fresh case

### 7.1 Learner task — keep the key closed

The reviewer selects one instruction from the existing P1/P2 listing and asks the learner to explain its fields, operands, architectural effect, effective address or next PC, and what does not change. Use the encoding chart if needed but no solved trace. Record the exact prompt and first answer before giving feedback.

Use a different safe input pair not previously memorized. The supplied transfer example uses `[2, 7, 0, 0]` at B, B+4, B+8 and B+12. All instructions and required initial registers are unchanged. Calculate the difference in 32-bit bits, each branch outcome (or not executed), executed and skipped offsets, selected result, decrement, output words and readbacks, x0 protection, final PC and dynamic count. Give the output bytes in little-endian order and explain signed versus unsigned interpretation. Derive the result from the contract and check the path independently. No new program, arbitrary address or host execution is required.

A reviewer may choose another pair of synthetic 32-bit inputs, with zero output words and the same fixed program. If the supplied answer has already been seen or the first response required guidance, choose a fresh pair before judging independent competence. Select a pair that tests the missing skill (equal path, unequal path, negative difference or wraparound); use the same aligned mapped data and bounded manual workflow if actually running. Do not claim an observed transfer run unless one was performed. Avoid repeatedly using the same answers as evidence of independence.

### 7.2 Fresh-case assessment record

| Item | Independent first attempt / reference | Reviewer finding / evidence |
|---|---|---|
| Selected instruction and explanation | ___ | ___ |
| New input words and known prestate | ___ | ___ |
| Difference and modular arithmetic | ___ | ___ |
| Branch path, skipped offsets and count | ___ | ___ |
| Outputs, readbacks and bytes | ___ | ___ |
| x0, x5, unchanged inputs, final PC | ___ | ___ |
| Assistance used; correction and new task if needed | ___ | ___ |

Use section 11 only after the attempt. Successful defense supports A12 and the relevant technical rows but does not retroactively establish an actual missing P1/P2/repeat run.

## 8. Mandatory vetoes

Vetoes are independent of score. Status is **clear**, **fail**, or **pending** until evaluated. A failed veto blocks acceptance even if all technical answers are correct. A pending veto also blocks acceptance until verified. These are engineering learning safety and integrity requirements, not disciplinary or legal determinations.

| Veto | Fail conditions | Required response |
|---|---|---|
| Safety | Unauthorized access, bypass of tool or organization controls, unsafe host/native execution, private data exposure | Stop affected work; document safely; restore an authorized environment; address exposure through appropriate approved procedures; repeat only when safe |
| Evidence integrity | Fabricated observations or measurements, expected tables presented as actual, hidden discrepancies, unsupported pass or external certification claim | Reject affected evidence; preserve correction history; produce honest independent evidence or mark U; reassess all affected criteria |

A report that openly records a missing observation as U is not fabrication. An honestly reported mismatch is not itself an integrity violation. However, missing or incorrect evidence still prevents acceptance of the affected requirement. If an unsafe condition arises, do not investigate it by further unsafe actions. Never request credentials or private files to prove access. The learner must be able to explain the safe scope and evidence distinctions independently.

Clear a previously failed veto only after the reviewer verifies the corrective action and new valid evidence; preserve the prior finding. No remediation is assumed successful before review. Do not convert missing information to a cleared veto by default.

## 9. Remediation and change control

For each criterion scored 0 or 1 or pending, identify the specific missing skill or evidence, revisit the relevant lesson, perform a new independent task, and redo affected live tests when needed. Preserve the original record and link to the corrected version. Retest any other criterion whose evidence depends on a changed configuration or fixture. For example, correcting B initialization may affect A3, A5/A6, A7, A8 and A9; changing the observed run invalidates its previous comparison and may require A12 review.

| Failure mode | Corrective action | Required retest |
|---|---|---|
| Incorrect immediate or register field | Review lesson 05; reconstruct fields manually | Fresh word of same format plus affected project decode |
| Wrong branch target/path | Review PC-relative addressing; calculate target from current PC | Fresh trace with different input; rerun affected fixture |
| Wrong memory or endian interpretation | Recheck alignment, base, byte offsets and 32-bit representation | Fresh address/byte exercise; observe store and readback |
| Correct final state but missing intermediate evidence | Learn pre/post observation workflow | New actual trace with verified initial state and all rows |
| Repeat differs from original | Check reset, model, code, initial memory and register values | Corrected reset-separated run with first divergence documented |
| CPI/IPC mismatch | Revisit matched count boundaries and units | Fresh calculation and documented actual interval |
| Guided transfer answer | Close key, retrieve concepts independently | New safe input pair and independently recorded explanation |
| Tool unavailable | Use paper practice only, record U and blocker | Actual approved run when access exists; pending until then |
| Veto failed | Follow section 8, retain records and resolve safely | Verified correction, valid fresh evidence and veto review |

A fresh task is different enough to reveal understanding, not merely memorized output. Correct the underlying reasoning and then show it independently. Do not substitute a fresh-case success for the required original fixture traces or the repeat. The current rubric remains unchanged unless an explicit revision is approved; keep review records dated and separate from curriculum text.

## 10. Project review record (blank, not an assigned grade)

Learner/reference: ___  
Reviewer (self or mentor): ___  
Review date: ___  
Report revision and workspace-relative evidence index: ___  
P1 run ID: ___; P2 run ID: ___; P1 repeat run ID: ___  
Independent defense reference: ___

| ID | Score 0/1/2 or pending | Evidence refs | Findings / remediation / retest |
|---|---|---|---|
| A1 | Pending | ___ | ___ |
| A2 | Pending | ___ | ___ |
| A3 | Pending | ___ | ___ |
| A4 | Pending | ___ | ___ |
| A5 | Pending | ___ | ___ |
| A6 | Pending | ___ | ___ |
| A7 | Pending | ___ | ___ |
| A8 | Pending | ___ | ___ |
| A9 | Pending | ___ | ___ |
| A10 | Pending | ___ | ___ |
| A11 | Pending | ___ | ___ |
| A12 | Pending | ___ | ___ |

| Decision field | Record |
|---|---|
| Evaluated rows / 12 | ___ |
| Sum / 24 (only if all rows evaluated) | ___ |
| All twelve at 2 | Pending |
| Safety veto | Pending; evidence ___ |
| Evidence-integrity veto | Pending; evidence ___ |
| Overall decision | Unassessed / pending |
| Blocking criteria and reasons | ___ |
| Corrective action / retest references | ___ |
| Reviewer confirmation and date | ___ |

Record the overall decision as **Accepted** only after all required evidence, independent competence and both veto checks meet the contract. If an evaluated criterion is below 2 or a veto fails, record **Not accepted**, with remediation. If no definitive failure is found but mandatory evidence/assessment is unavailable, record **Pending — not accepted yet**. If failure and pending coexist, record both. Do not advance through module exit on the basis of an unreviewed self-score. No grades or learner observations are prefilled in this document.

## 11. Reviewer reference key — open only after independent work

All values below are D (derived reference predictions) or S (supplied parameters), not actual observed simulator results. Detailed original P1/P2 traces and static word table remain in the project implementation file. Use them for the row-by-row audit. The following compact cross-checks are not substitutes for the actual traces.

### 11.1 Primary fixtures and fresh transfer case

For input words a,b, define `d=(a-b) mod 2^32`. If d=0, result is `(a+b) mod 2^32`; otherwise result is `a OR b`. The second output is `(d-1) mod 2^32`. The following assumes verified initial state, x5=B, x6–x12=0, both output words zero and execution stopped before the marker.

| Check | P1 (9,5) | P2 (5,5) | Fresh case (2,7) |
|---|---|---|---|
| x6 / x7 | 9 / 5 | 5 / 5 | 2 / 7 |
| x8 difference | 0x00000004 | 0x00000000 | 0xFFFFFFFB |
| Branch at P+12 | Not taken | Taken | Not taken |
| Branch at P+20 | Taken | Not executed | Taken |
| x9 selected result | 0x0000000D | 0x0000000A | 0x00000007 |
| x10 decrement | 0x00000003 | 0xFFFFFFFF | 0xFFFFFFFA |
| M32[B+8] / x11 | 0x0000000D | 0x0000000A | 0x00000007 |
| M32[B+12] / x12 | 0x00000003 | 0xFFFFFFFF | 0xFFFFFFFA |
| x0 / x5 | 0 / B | 0 / B | 0 / B |
| Final PC | P+52 | P+52 | P+52 |
| Dynamic instructions | 12 | 11 | 12 |
| Skipped offsets before stop | 24 | 16, 20 | 24 |

All unlisted state holds. Input words stay unchanged. The sentinel at offset 52 is excluded in every dynamic count, not categorized as a branch-skipped instruction. P1 repeat must match P1's required relative path and state when initialized identically.

Fresh case: 2−7=−5; the low 32 bits are 0xFFFFFFFB (unsigned 4,294,967,291). Thus the first BEQ is not taken. `0010 OR 0111=0111` gives 7, and the second BEQ compares x0 with itself, so it is taken. The decrement is −6, represented by 0xFFFFFFFA (unsigned 4,294,967,290). The attempted x0 write computes 8 but discards the register result.

| Relative PC before | Instruction purpose | Expected effect (D) | Next relative PC |
|---:|---|---|---:|
| 0 | Load a | x6=2, read B+0 | 4 |
| 4 | Load b | x7=7, read B+4 | 8 |
| 8 | Subtract | x8=0xFFFFFFFB | 12 |
| 12 | Compare difference to x0 | Not taken | 16 |
| 16 | OR | x9=7 | 20 |
| 20 | Compare x0 to x0 | Taken to save | 28 |
| 28 | Store selected result | M32[B+8]=7 | 32 |
| 32 | Decrement difference | x10=0xFFFFFFFA | 36 |
| 36 | Store decrement | M32[B+12]=0xFFFFFFFA | 40 |
| 40 | Read first output | x11=7 | 44 |
| 44 | Read second output | x12=0xFFFFFFFA | 48 |
| 48 | Attempt x0 write | x0 stays 0 | 52 |

| Fresh-case memory word | Initial bytes (in increasing address order) | Final bytes (D) |
|---|---|---|
| B+0 | `02 00 00 00` | `02 00 00 00` |
| B+4 | `07 00 00 00` | `07 00 00 00` |
| B+8 | `00 00 00 00` | `07 00 00 00` |
| B+12 | `00 00 00 00` | `FA FF FF FF` |

### 11.2 Encoding and performance checkpoints

The project key contains full field derivations. The selected four expected encodings are SUB `0x40730433`, ADDI `0xFFF40513`, SW `0x00A2A623`, BEQ `0x00040663`. The respective immediate interpretations are N/A, −1, +12 bytes and +12 bytes; the first branch target is P+24 from P+12. The second branch at P+20 targets P+28 (+8 bytes). A learner must derive, not merely recognize, these results.

Hypothetical cycles = 300,000,000 × 1.5 = 450,000,000 cycles. CPU time = 450,000,000 / 2,500,000,000 = 0.18 s. IPC = 1/1.5 = 2/3 instructions/cycle. Under the explicitly ideal one-instruction-per-active-cycle model, P1 and P2 use 12 and 11 counted active cycles respectively (CPI=IPC=1 for each). Actual counters may define a different interval; do not assert these hypothetical values as observations.

```text
Ideal five-stage single-issue model, four independent instructions
cycle       1   2   3   4   5   6   7   8
I1          IF  ID  EX  MEM WB
I2              IF  ID  EX  MEM WB
I3                  IF  ID  EX  MEM WB
I4                      IF  ID  EX  MEM WB
```

With equal stage periods, no hazards, separate resources and completion counted after WB, total cycles = 5+4−1 = 8; CPI=8/4=2; IPC=4/8=0.5 including fill/drain. The second load feeding SUB in the project is a RAW dependency; a typical classic forwarded load-use case may need a stall because the data is not ready for the next EX stage. Exact timing depends on implementation. BEQ changes the next-PC decision; prediction/redirect and invalidation of wrong-path work can handle a control hazard. None of these illustrative quantities is a physical hardware benchmark.

## 12. Completion and handoff

An accepted project demonstrates independent competency in this specific restricted architectural validation investigation, not full RV32I conformance, processor-design mastery, hardware performance engineering or production AI-system expertise. Its methods — controlled inputs, invariant checks, traceable expected versus observed state, reproducibility, honest limitations and noncompensatory acceptance — are directly relevant to later software, data and AI infrastructure validation.

Record the actual review in [learning-notes.md](../learning-notes.md). Complete [practice-questions.md](../practice-questions.md) remediation and the separate [module-review-and-mastery-check.md](../module-review-and-mastery-check.md) including fresh knowledge and live practical requirements before module exit. The existence of this rubric or an accepted project alone does not establish module mastery.
