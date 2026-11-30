# Learning Notes — Digital Logic and Computer Building Blocks

**Document:** `learning-notes.md` | **Template version:** 1.0  
**Level:** Beginner — Stage 0  
**Purpose:** Personal engineering learning record, independent reasoning, evidence index and remediation tracker.

| Level | Original curriculum identifier |
|---|---|
| Discipline | `01-Computer Fundamentals/` |
| Stage | `01-Computer & Digital Foundation/` |
| Category | `C02-Computer Hardware and Processor Architecture/` |
| Module | `03-Digital-Logic-and-Computer-Building-Blocks/` |

## 1. How to use this document

Open this file before lesson 01, alongside the module-root [README](README.md). Keep it throughout the module. This is your own record, not a replacement textbook or a completed answer sheet. The prompts, checklists and examples supplied here are instructional scaffolding; no learner work, successful observation or assessment score has been recorded.

1. Confirm prerequisite evidence, safe workspace and tool readiness. Review [lab orientation](Labs/README.md) and [project acceptance](Projects/project-acceptance-criteria.md) before building anything. If a referenced curriculum file has not yet been authored, mark it pending and do not invent its contents.
2. Study lessons 01–12 in numerical order. Before looking at worked keys, write a prediction or derivation; after reading, explain the mechanism in your own words.
3. Draw a circuit or relevant conceptual diagram from understanding. Label inputs, outputs, widths, state, controls and legend as applicable. Do not claim that a supplied diagram is your simulation.
4. Complete guided work, then a new independent variation. For required simulations, record real outputs and compare against your independent expectations. Where access is blocked, mark live work pending; paper traces do not pass a mandatory live gate.
5. Record gaps and append corrections with dates and evidence, then solve a fresh case independently. Do not erase original errors or average away a failed competency.
6. Complete the guided lab, independent lab, assessed project, formative practice and fresh summative knowledge/practical checks. Use this file to link their evidence, not to replace the actual circuit files, test records or assessment documents.

### 1.1 Status and depth conventions

| Label | Meaning |
|---|---|
| M | Master now: independently calculate, explain and apply at this module's depth |
| I | Introductory: recognize and explain intuitively |
| D | Deferred: identify later owning module or specialist study |
| Pending | No assessment or observation yet, or blocked; not a score |
| 0 | Cannot yet perform or explain |
| 1 | Can perform with guidance |
| 2 | Can perform correctly and independently with explanation |

Use a separate status for each required check: pending, failed or passed. Score only after attempting a check. Mark nonapplicable observation fields N/A with a reason (for example, a paper-only theoretical derivation), not as a substitute for a required simulation.

### 1.2 Evidence integrity and safety

- **Expected:** prediction or supplied reference result, clearly labelled as such.
- **Independently derived:** your own calculation or logical trace, prepared before seeing the simulator outcome or the answer key; record reasoning separately.
- **Observed:** actual output from a run you personally perform, with tool/version, revision, conditions and evidence path.
- **Verified:** observed result compared with a justified expectation under a specified contract; record pass/fail and any discrepancy. This is functional verification only, not hardware sign-off.

Use only an authorized local workspace, approved simulator and permitted downloads. No physical probing, wiring of live electronics, FPGA, paid compute or elevated privileges are needed. Do not capture identifiers, private paths, credentials or personal data in screenshots or logs; use sanitized relative references. Do not overwrite prior evidence. Unknown values remain unknown, not zero. Both safety and evidence-integrity vetoes apply regardless of numerical scores.

## 2. Readiness and environment record

| Prior module | Evidence reference | Date checked | Gap / next action | Status |
|---|---|---|---|---|
| `00-Stage-0-Overview/` | — | — | — | Pending |
| `01-Computer-Systems-and-Digital-Literacy/` | — | — | — | Pending |
| `02-Number-Systems-and-Digital-Data-Representation/` | — | — | — | Pending |

Use the ten entry diagnostic questions in the root README. Attempt each before consulting its key. Record a fresh retest where necessary. All ten must reach 2 before dependent work.

| Item | My reasoning / demonstration reference | Score 0/1/2 | Gap and fresh retry reference |
|---|---|---|---|
| 1 | — | Pending | — |
| 2 | — | Pending | — |
| 3 | — | Pending | — |
| 4 | — | Pending | — |
| 5 | — | Pending | — |
| 6 | — | Pending | — |
| 7 | — | Pending | — |
| 8 | — | Pending | — |
| 9 | — | Pending | — |
| 10 | — | Pending | — |

| Environment field | Learner entry |
|---|---|
| Authorized local workspace (sanitized relative alias) | — |
| Operating system / version | — |
| Simulator name / exact version (recommended: Logisim-evolution) | — |
| Official release requirements checked / date / source ID | — |
| Installation permission / approved alternative if necessary | — |
| Clock stepping method / automatic ticks setting | — |
| Save, reopen and revision procedure | — |
| Live simulation access status / blocker | Pending |

Keep actual files in the authorized workspace, not in newly invented curriculum directories. Check installed help for component pin order, width, clock and reset settings. Do not assume a tick is a rising edge. If you cannot run a simulator, use paper first and retain pending live gates.

## 3. Lesson index

Use the record IDs L01–L12 as local evidence labels, not changes to the curriculum filenames. Fill each score and evidence pointer only after work. A date or number of hours is not mastery.

| ID | Theory file | Status | Score | Evidence / retry |
|---|---|---|---|---|
| L01 | [01-electric-signals-voltage-and-digital-states.md](01-electric-signals-voltage-and-digital-states.md) | Pending | — | — |
| L02 | [02-transistors-as-switches-and-cmos-intuition.md](02-transistors-as-switches-and-cmos-intuition.md) | Pending | — | — |
| L03 | [03-boolean-algebra-and-truth-tables.md](03-boolean-algebra-and-truth-tables.md) | Pending | — | — |
| L04 | [04-and-or-not-xor-nand-and-nor-gates.md](04-and-or-not-xor-nand-and-nor-gates.md) | Pending | — | — |
| L05 | [05-combinational-versus-sequential-logic.md](05-combinational-versus-sequential-logic.md) | Pending | — | — |
| L06 | [06-multiplexers-decoders-and-encoders.md](06-multiplexers-decoders-and-encoders.md) | Pending | — | — |
| L07 | [07-half-adders-full-adders-and-binary-arithmetic.md](07-half-adders-full-adders-and-binary-arithmetic.md) | Pending | — | — |
| L08 | [08-arithmetic-logic-unit-from-gates.md](08-arithmetic-logic-unit-from-gates.md) | Pending | — | — |
| L09 | [09-latches-flip-flops-and-registers.md](09-latches-flip-flops-and-registers.md) | Pending | — | — |
| L10 | [10-clocks-clock-edges-and-synchronization.md](10-clocks-clock-edges-and-synchronization.md) | Pending | — | — |
| L11 | [11-counters-and-finite-state-machines.md](11-counters-and-finite-state-machines.md) | Pending | — | — |
| L12 | [12-datapaths-and-control-signals.md](12-datapaths-and-control-signals.md) | Pending | — | — |

## 4. Individual lesson records

Complete the following twelve records, adding dated entries inside each section as needed. Draw your own diagrams in a fenced text block, on paper with a sanitized evidence pointer, or in an authorized simulator. In each diagram identify whether it is conceptual, functional, timing or an actual observed circuit screenshot. Label ports separately; crossings are not junctions unless explicitly indicated. Record signal polarity and width; distinguish `X` (operand) from unknown simulator state using context.

For every record, source IDs are suggested navigation from the module roadmap's Section 11, not proof that you personally read those references. Record only sources actually consulted with their exact section and access date. Keep depth labels per concept, not per whole document. If a concept is deferred, name its owner or the later specialist topic.

### 4.1 L01 — `01-electric-signals-voltage-and-digital-states.md`

**Prerequisite reminder:** 01–02 readiness: bit representation; compare numerical values.  
**Notation and assumptions to capture:** Thresholds, units, reference point, undefined range and driver/receiver contract.  
**Diagram and reasoning prompt:** Sketch a voltage waveform with labelled axes and valid/unspecified ranges; separately log digital toggles.  
**Independent variation prompt:** Change the hypothetical threshold pair and explain the classification.  
**Mastery target:** Classify five fresh values, compute both margins, draw physical-to-logical mapping and explain why simulation is not voltage evidence.  
**Suggested source register IDs:** R1, R2, R13.

- **Date / topic file / prerequisite status and evidence:** —
- **Concept in my own words (what, why, how and one limitation):** —
- **Notation, widths, signal meanings and assumptions:** —
- **My drawn diagram / legend / interface / evidence reference:** —
- **Manual derivation / supplied expected output (separately labelled):** —
- **Independent variation and reasoning:** —
- **Tool/version / circuit revision (if simulated):** —
- **Observed values / evidence reference / result (if performed):** —
- **Discrepancy / possible cause / test / correction / regression:** —
- **Source ID / exact section / access date:** —
- **Depth label M/I/D / future revisit owner:** —
- **Mastery 0/1/2 / evidence / next action:** Pending / — / —

| Case ID | Inputs / event / initial state | Expected (source) | My derivation reference | Observed | Evidence ID | Status |
|---|---|---|---|---|---|---|
| — | — | — | — | — | — | Pending |

### 4.2 L02 — `02-transistors-as-switches-and-cmos-intuition.md`

**Prerequisite reminder:** 01 signals; module 01 hardware abstraction.  
**Notation and assumptions to capture:** pMOS/nMOS, VDD/GND, control versus conduction path, stable-input assumptions.  
**Diagram and reasoning prompt:** Draw both complementary networks; label pull-up/pull-down and output.  
**Independent variation prompt:** Explain why changing only one network does not produce a valid complementary NOR.  
**Mastery target:** Draw inverter and NAND switch paths; six stable cases correct; explain switching limitations.  
**Suggested source register IDs:** R2, R3.

- **Date / topic file / prerequisite status and evidence:** —
- **Concept in my own words (what, why, how and one limitation):** —
- **Notation, widths, signal meanings and assumptions:** —
- **My drawn diagram / legend / interface / evidence reference:** —
- **Manual derivation / supplied expected output (separately labelled):** —
- **Independent variation and reasoning:** —
- **Tool/version / circuit revision (if simulated):** —
- **Observed values / evidence reference / result (if performed):** —
- **Discrepancy / possible cause / test / correction / regression:** —
- **Source ID / exact section / access date:** —
- **Depth label M/I/D / future revisit owner:** —
- **Mastery 0/1/2 / evidence / next action:** Pending / — / —

| Case ID | Inputs / event / initial state | Expected (source) | My derivation reference | Observed | Evidence ID | Status |
|---|---|---|---|---|---|---|
| — | — | — | — | — | — | Pending |

### 4.3 L03 — `03-boolean-algebra-and-truth-tables.md`

**Prerequisite reminder:** 01–02; bits.  
**Notation and assumptions to capture:** Boolean operators, variable order, parentheses, independent inputs.  
**Diagram and reasoning prompt:** Record truth table and intermediate terms; derive expression from true rows.  
**Independent variation prompt:** Prove equivalence with a new input enumeration.  
**Mastery target:** All rows of a fresh three-input function correct; derive an expression from four rows, demonstrate both De Morgan laws and justify a simplification.  
**Suggested source register IDs:** R4, R8.

- **Date / topic file / prerequisite status and evidence:** —
- **Concept in my own words (what, why, how and one limitation):** —
- **Notation, widths, signal meanings and assumptions:** —
- **My drawn diagram / legend / interface / evidence reference:** —
- **Manual derivation / supplied expected output (separately labelled):** —
- **Independent variation and reasoning:** —
- **Tool/version / circuit revision (if simulated):** —
- **Observed values / evidence reference / result (if performed):** —
- **Discrepancy / possible cause / test / correction / regression:** —
- **Source ID / exact section / access date:** —
- **Depth label M/I/D / future revisit owner:** —
- **Mastery 0/1/2 / evidence / next action:** Pending / — / —

| Case ID | Inputs / event / initial state | Expected (source) | My derivation reference | Observed | Evidence ID | Status |
|---|---|---|---|---|---|---|
| — | — | — | — | — | — | Pending |

### 4.4 L04 — `04-and-or-not-xor-nand-and-nor-gates.md`

**Prerequisite reminder:** 03 Boolean reasoning; 02 switch intuition.  
**Notation and assumptions to capture:** Input count, bit width, named output, inversion, separate drivers.  
**Diagram and reasoning prompt:** Draw six gate functions and derived NAND-only OR and NOR-only AND; save observations.  
**Independent variation prompt:** Reconstruct one derived gate without the original drawing.  
**Mastery target:** 22 primitive checks, four cases each for derived OR/AND, eight three-input-rule cases; explain width and mismatch diagnosis.  
**Suggested source register IDs:** R3, R4, R8.

- **Date / topic file / prerequisite status and evidence:** —
- **Concept in my own words (what, why, how and one limitation):** —
- **Notation, widths, signal meanings and assumptions:** —
- **My drawn diagram / legend / interface / evidence reference:** —
- **Manual derivation / supplied expected output (separately labelled):** —
- **Independent variation and reasoning:** —
- **Tool/version / circuit revision (if simulated):** —
- **Observed values / evidence reference / result (if performed):** —
- **Discrepancy / possible cause / test / correction / regression:** —
- **Source ID / exact section / access date:** —
- **Depth label M/I/D / future revisit owner:** —
- **Mastery 0/1/2 / evidence / next action:** Pending / — / —

| Case ID | Inputs / event / initial state | Expected (source) | My derivation reference | Observed | Evidence ID | Status |
|---|---|---|---|---|---|---|
| — | — | — | — | — | — | Pending |

### 4.5 L05 — `05-combinational-versus-sequential-logic.md`

**Prerequisite reminder:** 04 gates.  
**Notation and assumptions to capture:** Stable output, Q, Q_next, input history and rising-edge assumption.  
**Diagram and reasoning prompt:** Draw combinational and sequential block diagrams; trace toggle state.  
**Independent variation prompt:** Compare identical present inputs with distinct prior states.  
**Mastery target:** Classify six circuits; trace a fresh four-edge sequence from both initial Q values.  
**Suggested source register IDs:** R4, R5, R6.

- **Date / topic file / prerequisite status and evidence:** —
- **Concept in my own words (what, why, how and one limitation):** —
- **Notation, widths, signal meanings and assumptions:** —
- **My drawn diagram / legend / interface / evidence reference:** —
- **Manual derivation / supplied expected output (separately labelled):** —
- **Independent variation and reasoning:** —
- **Tool/version / circuit revision (if simulated):** —
- **Observed values / evidence reference / result (if performed):** —
- **Discrepancy / possible cause / test / correction / regression:** —
- **Source ID / exact section / access date:** —
- **Depth label M/I/D / future revisit owner:** —
- **Mastery 0/1/2 / evidence / next action:** Pending / — / —

| Case ID | Inputs / event / initial state | Expected (source) | My derivation reference | Observed | Evidence ID | Status |
|---|---|---|---|---|---|---|
| — | — | — | — | — | — | Pending |

### 4.6 L06 — `06-multiplexers-decoders-and-encoders.md`

**Prerequisite reminder:** 03–05 logic and state.  
**Notation and assumptions to capture:** Selector mapping, active-high decoder, one-hot encoder and valid.  
**Diagram and reasoning prompt:** Draw MUX/decoder/encoder interfaces; log all required input patterns.  
**Independent variation prompt:** Use a different bus MUX pair and an invalid encoder input.  
**Mastery target:** 8/8 MUX, 4/4 decoder, 16/16 encoder patterns; explain invalid policy and predict a new selector.  
**Suggested source register IDs:** R4, R8.

- **Date / topic file / prerequisite status and evidence:** —
- **Concept in my own words (what, why, how and one limitation):** —
- **Notation, widths, signal meanings and assumptions:** —
- **My drawn diagram / legend / interface / evidence reference:** —
- **Manual derivation / supplied expected output (separately labelled):** —
- **Independent variation and reasoning:** —
- **Tool/version / circuit revision (if simulated):** —
- **Observed values / evidence reference / result (if performed):** —
- **Discrepancy / possible cause / test / correction / regression:** —
- **Source ID / exact section / access date:** —
- **Depth label M/I/D / future revisit owner:** —
- **Mastery 0/1/2 / evidence / next action:** Pending / — / —

| Case ID | Inputs / event / initial state | Expected (source) | My derivation reference | Observed | Evidence ID | Status |
|---|---|---|---|---|---|---|
| — | — | — | — | — | — | Pending |

### 4.7 L07 — `07-half-adders-full-adders-and-binary-arithmetic.md`

**Prerequisite reminder:** Module 02 arithmetic; 03–06.  
**Notation and assumptions to capture:** Fixed width, Cin, S, Cout, c0…c4, signed/unsigned interpretation.  
**Diagram and reasoning prompt:** Draw HA, FA and ripple chain; trace carries bit by bit.  
**Independent variation prompt:** Choose new operands including Cin=1; compare exact sum and stored sum.  
**Mastery target:** 4/4 HA, 8/8 FA and ten multi-bit cases including boundaries; explain c3, c4 and signed overflow.  
**Suggested source register IDs:** R4, R9.

- **Date / topic file / prerequisite status and evidence:** —
- **Concept in my own words (what, why, how and one limitation):** —
- **Notation, widths, signal meanings and assumptions:** —
- **My drawn diagram / legend / interface / evidence reference:** —
- **Manual derivation / supplied expected output (separately labelled):** —
- **Independent variation and reasoning:** —
- **Tool/version / circuit revision (if simulated):** —
- **Observed values / evidence reference / result (if performed):** —
- **Discrepancy / possible cause / test / correction / regression:** —
- **Source ID / exact section / access date:** —
- **Depth label M/I/D / future revisit owner:** —
- **Mastery 0/1/2 / evidence / next action:** Pending / — / —

| Case ID | Inputs / event / initial state | Expected (source) | My derivation reference | Observed | Evidence ID | Status |
|---|---|---|---|---|---|---|
| — | — | — | — | — | — | Pending |

### 4.8 L08 — `08-arithmetic-logic-unit-from-gates.md`

**Prerequisite reminder:** 04, 06, 07 and signed/unsigned representations.  
**Notation and assumptions to capture:** A/B/R widths, OP order, C no-borrow for SUB, Vflag, Z, N.  
**Diagram and reasoning prompt:** Draw arithmetic/logic candidates, selection and flag paths.  
**Independent variation prompt:** Pick operands with distinct candidates and independently calculate all flags.  
**Mastery target:** All four OPs and flags explained; four or more operand pairs across all OPs including both roadmap overflow cases; demonstrate logic-mode masks.  
**Suggested source register IDs:** R4, R9, R14.

- **Date / topic file / prerequisite status and evidence:** —
- **Concept in my own words (what, why, how and one limitation):** —
- **Notation, widths, signal meanings and assumptions:** —
- **My drawn diagram / legend / interface / evidence reference:** —
- **Manual derivation / supplied expected output (separately labelled):** —
- **Independent variation and reasoning:** —
- **Tool/version / circuit revision (if simulated):** —
- **Observed values / evidence reference / result (if performed):** —
- **Discrepancy / possible cause / test / correction / regression:** —
- **Source ID / exact section / access date:** —
- **Depth label M/I/D / future revisit owner:** —
- **Mastery 0/1/2 / evidence / next action:** Pending / — / —

| Case ID | Inputs / event / initial state | Expected (source) | My derivation reference | Observed | Evidence ID | Status |
|---|---|---|---|---|---|---|
| — | — | — | — | — | — | Pending |

### 4.9 L09 — `09-latches-flip-flops-and-registers.md`

**Prerequisite reminder:** 05 state; 06 MUX; 08 combinational datapath.  
**Notation and assumptions to capture:** Latch enable, active edge, synchronous RST, E, IN, Q; initial state.  
**Diagram and reasoning prompt:** Draw storage interfaces and reset/enable priority; log pre/post-edge values.  
**Independent variation prompt:** Use a three-bit register and change input without an active edge.  
**Mastery target:** SR table including forbidden state; D latch vs DFF waveform; register two captures, hold, falling edge and simultaneous reset/load.  
**Suggested source register IDs:** R5, R7, R15.

- **Date / topic file / prerequisite status and evidence:** —
- **Concept in my own words (what, why, how and one limitation):** —
- **Notation, widths, signal meanings and assumptions:** —
- **My drawn diagram / legend / interface / evidence reference:** —
- **Manual derivation / supplied expected output (separately labelled):** —
- **Independent variation and reasoning:** —
- **Tool/version / circuit revision (if simulated):** —
- **Observed values / evidence reference / result (if performed):** —
- **Discrepancy / possible cause / test / correction / regression:** —
- **Source ID / exact section / access date:** —
- **Depth label M/I/D / future revisit owner:** —
- **Mastery 0/1/2 / evidence / next action:** Pending / — / —

| Case ID | Inputs / event / initial state | Expected (source) | My derivation reference | Observed | Evidence ID | Status |
|---|---|---|---|---|---|---|
| — | — | — | — | — | — | Pending |

### 4.10 L10 — `10-clocks-clock-edges-and-synchronization.md`

**Prerequisite reminder:** 01, 05, 09.  
**Notation and assumptions to capture:** T, f, ns, MHz, setup/hold, clock-to-Q; simplified no-skew model.  
**Diagram and reasoning prompt:** Draw timing trace and annotate edge, setup and hold; record event observations.  
**Independent variation prompt:** Use new timing values; explain why slower clock alone cannot fix every hold violation.  
**Mastery target:** Three conversions, two simplified setup/hold decisions, fresh six-event trace; explain single-bit synchronizer limitations.  
**Suggested source register IDs:** R1, R5, R7, R16.

- **Date / topic file / prerequisite status and evidence:** —
- **Concept in my own words (what, why, how and one limitation):** —
- **Notation, widths, signal meanings and assumptions:** —
- **My drawn diagram / legend / interface / evidence reference:** —
- **Manual derivation / supplied expected output (separately labelled):** —
- **Independent variation and reasoning:** —
- **Tool/version / circuit revision (if simulated):** —
- **Observed values / evidence reference / result (if performed):** —
- **Discrepancy / possible cause / test / correction / regression:** —
- **Source ID / exact section / access date:** —
- **Depth label M/I/D / future revisit owner:** —
- **Mastery 0/1/2 / evidence / next action:** Pending / — / —

| Case ID | Inputs / event / initial state | Expected (source) | My derivation reference | Observed | Evidence ID | Status |
|---|---|---|---|---|---|---|
| — | — | — | — | — | — | Pending |

### 4.11 L11 — `11-counters-and-finite-state-machines.md`

**Prerequisite reminder:** 05, 07, 09, 10.  
**Notation and assumptions to capture:** Current and next state, EN, RST, REQ/FIN/ACK, Moore outputs.  
**Diagram and reasoning prompt:** Draw state diagram with labelled transitions; separate output and transition tables.  
**Independent variation prompt:** Trace wrap, hold, simultaneous inputs and illegal-state handling.  
**Mastery target:** Complete counter table and trace; derive both FSM next-state functions or equivalent logic; transition coverage, illegal-state recovery and simultaneous inputs.  
**Suggested source register IDs:** R5, R6.

- **Date / topic file / prerequisite status and evidence:** —
- **Concept in my own words (what, why, how and one limitation):** —
- **Notation, widths, signal meanings and assumptions:** —
- **My drawn diagram / legend / interface / evidence reference:** —
- **Manual derivation / supplied expected output (separately labelled):** —
- **Independent variation and reasoning:** —
- **Tool/version / circuit revision (if simulated):** —
- **Observed values / evidence reference / result (if performed):** —
- **Discrepancy / possible cause / test / correction / regression:** —
- **Source ID / exact section / access date:** —
- **Depth label M/I/D / future revisit owner:** —
- **Mastery 0/1/2 / evidence / next action:** Pending / — / —

| Case ID | Inputs / event / initial state | Expected (source) | My derivation reference | Observed | Evidence ID | Status |
|---|---|---|---|---|---|---|
| — | — | — | — | — | — | Pending |

### 4.12 L12 — `12-datapaths-and-control-signals.md`

**Prerequisite reminder:** 06–11; ALU and register contracts.  
**Notation and assumptions to capture:** X, Q, R, OP, LOAD, WE, RST, CLK, flags; pre-edge versus post-edge.  
**Diagram and reasoning prompt:** Draw datapath with labelled feedback, widths and controls; reference live project.  
**Independent variation prompt:** Derive a fresh sequence and explain recomputation after a write.  
**Mastery target:** Exact datapath diagram, four priority rows, two ALU captures, direct load, hold, simultaneous reset/load; live project verification.  
**Suggested source register IDs:** R4, R5, R9, R14.

- **Date / topic file / prerequisite status and evidence:** —
- **Concept in my own words (what, why, how and one limitation):** —
- **Notation, widths, signal meanings and assumptions:** —
- **My drawn diagram / legend / interface / evidence reference:** —
- **Manual derivation / supplied expected output (separately labelled):** —
- **Independent variation and reasoning:** —
- **Tool/version / circuit revision (if simulated):** —
- **Observed values / evidence reference / result (if performed):** —
- **Discrepancy / possible cause / test / correction / regression:** —
- **Source ID / exact section / access date:** —
- **Depth label M/I/D / future revisit owner:** —
- **Mastery 0/1/2 / evidence / next action:** Pending / — / —

| Case ID | Inputs / event / initial state | Expected (source) | My derivation reference | Observed | Evidence ID | Status |
|---|---|---|---|---|---|---|
| — | — | — | — | — | — | Pending |

## 5. Supplied example — not learner evidence

This sample illustrates how to write a note, not how to mark a lesson completed. Do not copy it into your own completed record as if you derived or observed it.

| Field | Illustrative template entry |
|---|---|
| Lesson | L07 — half/full adders and binary arithmetic |
| Assumptions | Four-bit addition, Cin=0, operands `1111` and `0001` |
| Expected result | S=`0000`, C=1, Vflag=0 |
| Supplied derivation | Unsigned 15+1=16, stored remainder 0. Signed −1+1=0, within −8…7, so no signed overflow. Carry into bit 3 and carry out of bit 3 are both 1; their XOR is 0. |
| State Q | N/A — this adder is combinational |
| Misconception to check | Carry and signed overflow are not the same flag. |
| Independent variation | Pending; choose new operands and derive their result before observing. |
| Tool / actual observed value / evidence | Not run; none supplied |
| Score / next action | Pending; complete fresh calculation and actual simulation. |

The supplied arithmetic is a theoretical prediction, not a measured result. A different model or bit width needs its own contract.

## 6. Personal glossary

The following separate glossary contains all 20 required terms. Fill each definition in your own words, explain a contrast, give an example and identify the later owner or revisit depth. The topic numbers are navigation hints, not pre-filled learner definitions. An example may be a drawing, calculation or trace, but identify its evidence class. Add terms as needed without changing curriculum structure.

| Term | Lesson | My definition | Contrast (not the same as…) | My example | Later owner / revisit depth |
|---|---|---|---|---|---|
| Voltage | L01 | — | — | — | — |
| Logic level | L01 | — | — | — | — |
| Gate | L04 | — | — | — | — |
| Transistor | L02 | — | — | — | — |
| Truth table | L03 | — | — | — | — |
| Combinational | L05 | — | — | — | — |
| State | L05 | — | — | — | — |
| MUX | L06 | — | — | — | — |
| Decoder | L06 | — | — | — | — |
| Encoder | L06 | — | — | — | — |
| Carry | L07 | — | — | — | — |
| ALU | L08 | — | — | — | — |
| Latch | L09 | — | — | — | — |
| DFF | L09 | — | — | — | — |
| Register | L09 | — | — | — | — |
| Clock | L10 | — | — | — | — |
| Setup/hold | L10 | — | — | — | — |
| FSM | L11 | — | — | — | — |
| Datapath | L12 | — | — | — | — |
| Control | L12 | — | — | — | — |

Suggested later owners (verify depth against the lesson): processor instruction execution and actual ISA flags belong to module 04; memory hierarchy belongs to module 05; signal interface/boot detail belongs to module 07; GPU arithmetic and parallel architecture belong to module 16; real system measurements belong to module 17. Semiconductor fabrication, transistor sizing, detailed clock-domain crossing and physical timing closure remain specialist study. Do not promote introductory intuition to implementation competence.

## 7. Practical evidence register

The following index points to required activities. These identifiers are only local tracking aids; use the actual lab/project test IDs when recording evidence. Add rows for every required test, not merely a representative screenshot. Retain the original circuit source, test results and rerun evidence in the authorized workspace. This index is not proof that any listed activity has occurred.

| Index | Activity / owning file | Required evidence summary | Actual reference / status |
|---|---|---|---|
| E01 | Lesson checks (L01–L12) | All lesson-specific calculations, diagrams and applicable observations | — / Pending |
| E02 | [Guided lab](Labs/01-simulate-an-adder-register-and-mini-datapath-guided-lab.md) | HA, FA, ADD4, REG4, ADD/XOR accumulator, trace, non-edge checks, reopen and reproduce | — / Pending |
| E03 | [Independent practice](Labs/02-independent-practice-and-evidence.md) | Three-bit adder/register/accumulator, counter, FSM, fresh predictions, deliberate fault/repair/regression | — / Pending |
| E04 | [Assessed project](Projects/01-simulate-an-adder-register-and-mini-datapath.md) | Gate-built arithmetic, ALU4, integration, required fresh vectors, negative and non-edge tests, six or more fresh rising edges | — / Pending |
| E05 | [Acceptance criteria](Projects/project-acceptance-criteria.md) | P01–P12 all at 2, 24/24 and vetoes cleared | — / Pending |
| E06 | [Formative questions](practice-questions.md) | Attempt before key, record gaps and fresh remediation | — / Pending |
| E07 | [Module review](module-review-and-mastery-check.md) | Fresh knowledge and practical checks, all competency rows at 2, exit decision | — / Pending |

### 7.1 Detailed test entry (duplicate for each run)

| Field | Learner entry |
|---|---|
| Run ID / owning test ID / date | — |
| Simulator / OS / exact version | — |
| Circuit revision / saved relative evidence path | — |
| Contract / bit width / port mapping | — |
| Initial condition / reset procedure | — |
| Input vector or clock event / stable-control assumptions | — |
| Supplied expected result (if any) / source | — |
| My independently derived expected result / derivation path | — |
| Actual observed values (not predicted) | — |
| Pass/fail/pending and explanation | Pending |
| Screenshot/log/test table reference (sanitized) | — |
| Reopen / reproduction attempt and result | — |
| Discrepancy and remediation ID | — |

Use the following row format for repeated combinational tests; append one row per input combination. Include flags only where the circuit contract defines them; use N/A for irrelevant fields. For arithmetic, preserve the carry chain when required.

| Run/test | Width / inputs / OP | Derived result and flags | Actual result and flags | Evidence path | Status |
|---|---|---|---|---|---|
| — | — | — | — | — | Pending |

For clocked tests, distinguish a stable sample immediately before the event and a stable sample after the event; do not confuse a falling edge, a high-phase change or a low-phase change with capture. In the module's accumulator R and flags are combinational; Q is stored. The selected direct load X does not change the definition of R.

| Run/test | Clock before→after | X / OP / RST / WE / LOAD | Q before | Expected R/flags before | Observed R/flags before | Expected Q after | Observed Q after | R/flags after (if tested) | Evidence / status |
|---|---|---|---|---|---|---|---|---|---|
| — | — | — | — | — | — | — | — | — | Pending |

For a counter or FSM, record inputs, current state, expected next state, observed next state and current/next output as separate columns. Label the state encoding and reset semantics. For a paper timing decision, record the inequality, units and assumptions separately from ideal simulated edge observations.

### 7.2 Project acceptance tracking

Copy actual criterion results from the project acceptance document only after review; do not score from the summaries in this table. Each row needs independent evidence at score 2.

| Criterion | Evidence reference | Score | Blocking gap / next test |
|---|---|---|---|
| P01 | — | Pending | — |
| P02 | — | Pending | — |
| P03 | — | Pending | — |
| P04 | — | Pending | — |
| P05 | — | Pending | — |
| P06 | — | Pending | — |
| P07 | — | Pending | — |
| P08 | — | Pending | — |
| P09 | — | Pending | — |
| P10 | — | Pending | — |
| P11 | — | Pending | — |
| P12 | — | Pending | — |

**Project total:** Pending / 24. No partial or averaged score can establish project acceptance. Required live cases include 4 HA and 8 FA rows, eight supplied and at least four fresh ADD4 cases including Cin=1, 32 supplied and eight fresh ALU vectors, integration trace, I01–I07, independent sequence of at least six rising edges and reproducibility. Follow the owning project document for all boundary and test details.

## 8. Discrepancy, correction and remediation log

When actual output differs from a justified expectation, keep the original record. Check the expectation independently before blaming the circuit. Inspect widths and port mappings, trace the first mismatching internal signal, hypothesize a cause, test one change at a time, and rerun the failed and related cases. A deliberately injected functional fault must be labelled as such and restricted to a disposable copy. Do not induce physical failures or bypass safety restrictions.

| Gap ID | Date / lesson or test | Original reasoning or observation reference | Expected vs actual | Possible cause | Discriminating test | Correction / new revision | Regression evidence | Fresh score / status |
|---|---|---|---|---|---|---|---|---|
| — | — | — | — | — | — | — | — | Pending |

### 8.1 Explicit remediation list

| Priority | Blocking concept or skill | Owning lesson / prerequisite | Evidence of gap | Next action / fresh variant | Recheck date | Score / closure evidence |
|---|---|---|---|---|---|---|
| — | — | — | — | — | — | Pending |

If no gaps remain after actual review, record the date and evidence for that determination. A blank table does not mean there are no gaps. Safety or integrity problems block completion until corrected and demonstrated on a fresh check.

## 9. Independent reconstruction challenge

After all 12 records are populated, choose three different lesson entries. Close the worked answer and your original notes. Independently reproduce the reasoning of all three, and redraw at least one original diagram from memory/understanding. State the interface, widths, signal meanings, assumptions and expected outputs or state behavior. Open the original only afterward to compare. If a difference changes meaning or behavior, record it in the remediation log and perform another fresh reconstruction. A cosmetic difference alone is not a functional error.

| Attempt | Lesson ID | Fresh input / reasoning task | Independent result / evidence | Diagram reference (at least one overall) | Comparison and correction | Score |
|---|---|---|---|---|---|---|
| 1 | — | — | — | — | — | Pending |
| 2 | — | — | — | — | — | Pending |
| 3 | — | — | — | — | — | Pending |

For a circuit reconstruction, describe the data flow, selection and state update (if present). Verify against a new input case. If the original task requires live simulation, reopen or build the circuit in a clean authorized copy and record actual results. A paper reproduction alone cannot replace a required run.

## 10. Learning-notes mastery and module handoff

Mark a checkbox only when you have actual evidence. Notes mastery is a learning-support gate, separate from project acceptance and the final module assessment.

- [ ] All ten readiness items independently reach 2 before dependent work.
- [ ] All 12 lesson records are indexed, dated and contain my own explanations, assumptions, diagrams, derivations and independent variations.
- [ ] All 20 glossary terms have my definition, contrast, example and later owner/revisit label.
- [ ] Actual practical evidence is referenced for every applicable check; blocked and not-run tests remain pending.
- [ ] Expected, independently derived and observed values are distinguishable.
- [ ] My original errors and corrections remain traceable; the remediation list is explicit and reviewed.
- [ ] Three lesson entries have been independently reproduced, including at least one diagram.
- [ ] Safety and evidence-integrity requirements are satisfied; no personal identifiers or invented observations.
- [ ] I can explain why these notes are not project source, actual hardware measurements or certification.

**Notes mastery status:** Pending. Evidence reference: —. Review date: —. Next action: —.

### 10.1 Module exit cross-reference

The final exit decision belongs to `module-review-and-mastery-check.md`. Use this summary for tracking only. Do not substitute it for the owning gate.

| Gate | Required result | Status / evidence |
|---|---|---|
| Readiness and lesson gates | All required readiness and lesson competencies independently demonstrated | Pending / — |
| Guided and independent labs | Required live observations, transfer, fault repair and reproduction complete | Pending / — |
| Project | 24/24, all mandatory observed tests correct | Pending / — |
| Formative remediation | All core gaps independently corrected using fresh variants | Pending / — |
| Knowledge gate | At least 16/20 initially; critical items 1, 4, 13–16, 18 correctly explained before advancement; core competencies at 2 | Pending / — |
| Fresh practical gate | Fresh arithmetic/ALU/control cases, fault localization and reproducibility passed | Pending / — |
| Final competency tracker | Every row 2 and both vetoes cleared | Pending / — |

After full module mastery and explicit instruction, proceed to `04-CPU-Organization-and-Instruction-Execution/`. The current module does not implement an instruction-executing processor, physical hardware timing sign-off, or production AI infrastructure. Preserve these notes as the conceptual and evidence bridge to later study.

**End of reusable learning-notes template.**
