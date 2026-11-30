# Module Review and Mastery Check — Digital Logic and Computer Building Blocks

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C02-Computer Hardware and Processor Architecture/`  
**Module:** `03-Digital-Logic-and-Computer-Building-Blocks/`  
**File:** `module-review-and-mastery-check.md`  
**Version:** 1.0 | **Level:** Beginner, Stage 0 | **Purpose:** Summative assessment and module exit

## 1. Purpose and assessment boundary

This is the final assessment for module 03, not another guided lab. Its purpose is to demonstrate that you can independently explain the abstraction from electrical signals to logic, derive combinational functions, reason about stored state and clock events, and implement and verify a small configurable datapath. You must show both understanding and actual engineering evidence. Reading the solution, obtaining a correct final number without reasoning, or copying a previously completed project trace is not proof of independent mastery.

The module is foundational. Passing it does not certify professional hardware design competence, physical timing closure, Stage 0 completion, CPU construction or production readiness. The assessed circuit is a teaching accumulator; its controls are manually selected and it has no instruction memory, program counter or instruction decoder.

### 1.1 Admission checklist

| Requirement | Where to check | Status/evidence |
|---|---|---|
| Prior modules 00–02 and binary arithmetic readiness | [Module orientation](README.md) | Pending |
| Twelve theoretical topic gates at independent mastery | [Learning notes](learning-notes.md) | Pending |
| Formative gaps corrected with fresh attempts | [Practice questions](practice-questions.md) | Pending |
| Guided lab completed, with actual observations | [Guided lab](Labs/01-simulate-an-adder-register-and-mini-datapath-guided-lab.md) | Pending |
| Independent three-bit lab, counter/FSM and fault recovery completed | [Independent lab](Labs/02-independent-practice-and-evidence.md) | Pending |
| Assessed four-bit project accepted | [Project specification](Projects/01-simulate-an-adder-register-and-mini-datapath.md) | Pending |
| All twelve project criteria independently at 2 (24/24) | [Acceptance criteria](Projects/project-acceptance-criteria.md) | Pending |
| Approved local simulator and safe workspace available | [Lab orientation](Labs/README.md) | Pending |

If a prerequisite is incomplete, return to its owning file, remediate the gap, and record a new attempt. Do not skip the independent lab because the project works. Counter and FSM evidence is separate from the accumulator. If access to a permitted simulator is blocked, you may prepare paper predictions; all live gates remain pending. No physical circuit, paid tool, cloud environment, programming, HDL or privileged access is required. Never bypass machine policy.

### 1.2 Assessment protocol

1. Read the assessment instructions, not the keys. Use a separate copy of your own circuit and record its revision and the simulator version. Hide Sections 7–8 until predictions have been recorded. A self-review is acceptable but is not an external certification.
2. Attempt the knowledge test without lesson answers or assistance. Write reasoning, not just final numbers; especially explain the critical questions. A calculator may be used for arithmetic, not as a replacement for Boolean reasoning.
3. For practical tasks, independently derive expectations, then run the simulator. Use a single manual clock, disable automatic ticks, and confirm actual clock level. Do not copy predictions into observation fields. Record mismatches, unknown states and blocked cases honestly.
4. Compare actual observations to independent expectations and review the key only after the attempt. A previously studied key makes that attempt rehearsal; choose reviewer-selected variants before a fresh assessment.
5. Remediate each incorrect or incomplete core competency, then demonstrate it on a fresh variant with explanation and evidence. Reopen and reproduce a representative case. Do not average away failure.

### 1.3 Scoring and evidence vocabulary

| Score or status | Meaning |
|---|---|
| 0 | Cannot perform or explain independently |
| 1 | Partial understanding or correct only with guidance |
| 2 | Independently correct, with explanation and applicable evidence |
| Pending | Required attempt or evidence absent; not a pass or numerical zero |
| Blocked | Cannot execute a required step safely or with available authorized tools |

The knowledge test has 20 items worth one point each. The initial readiness threshold is at least 16/20, with critical explanations correct before advancement. This is a proposed instructional threshold, not an externally calibrated examination standard. Any wrong answer must be remediated independently; a high score does not waive a core competency. Practical tasks A–D are mandatory, not bonus marks. The fourteen competency rows each must reach 2 (28/28); this is separate from the 24/24 project rubric. Safety and evidence-integrity vetoes are non-compensable.

**Expected:** a value predicted from the specification. **Observed:** a value actually obtained from a particular simulation run. **Verified:** a comparison against an independently derived expectation, supported by identifiable evidence. A supplied answer is not an observation. A successful model check is not a hardware measurement. An unresolved value is not automatically zero.

## 2. Review map — twelve theoretical topics

Use this map for targeted remediation after the attempt. It is not a substitute for the detailed lessons. The assessment also checks integration, safe tool use and reproducibility.

| Topic | Independent capability | Return to |
|---|---|---|
| 01 | Classify valid levels and compute margins; distinguish a voltage from a simulated state | [Signals](01-electric-signals-voltage-and-digital-states.md) |
| 02 | Explain complementary pull-up/pull-down paths, inverter and NAND | [CMOS](02-transistors-as-switches-and-cmos-intuition.md) |
| 03 | Evaluate and derive Boolean functions using truth tables | [Boolean algebra](03-boolean-algebra-and-truth-tables.md) |
| 04 | Construct and verify primitive and derived logic gates | [Gates](04-and-or-not-xor-nand-and-nor-gates.md) |
| 05 | Distinguish stable combinational function from history-dependent state | [Logic classes](05-combinational-versus-sequential-logic.md) |
| 06 | Explain MUX selection, decoder order and one-hot validity | [Routing](06-multiplexers-decoders-and-encoders.md) |
| 07 | Trace HA, FA, ripple carry, fixed-width sum and overflow | [Adders](07-half-adders-full-adders-and-binary-arithmetic.md) |
| 08 | Calculate all four ALU operations and all flags | [ALU4](08-arithmetic-logic-unit-from-gates.md) |
| 09 | Distinguish latch/DFF and prove register load/hold/reset priority | [Storage](09-latches-flip-flops-and-registers.md) |
| 10 | Convert period/frequency, check setup/hold and explain synchronization limits | [Timing](10-clocks-clock-edges-and-synchronization.md) |
| 11 | Derive counter and FSM transitions, output logic and unused-state policy | [Counter/FSM](11-counters-and-finite-state-machines.md) |
| 12 | Trace datapath routes and pre-edge versus post-edge values | [Datapath](12-datapaths-and-control-signals.md) |

## 3. Fresh knowledge test — attempt before opening key

**Instructions:** Each item is one point. Items 1, 4, 13–16 and 18 require correct explanations before advancement. For item 2 use the receiver thresholds in item 1. In arithmetic questions use the module's four-bit two's-complement and unsigned conventions; in decoder questions output order is D3..D0. Use the enabled counter with reset inactive for item 19, and RST=0 for item 20. These clarifications fix the intended context without changing the questions.

1. Hypothetical valid-low max 0.5 V, high min 1.5 V: classify 1.0 V.
2. If output low max 0.2 V and high min 1.8 V, compute margins.
3. Describe inverter pMOS/nMOS for input 1.
4. Explain why a digital simulation is not an analog transistor simulation.
5. Evaluate `(A∨B)∧¬C` at 0,1,0.
6. List number of rows for 3 inputs.
7. NAND(1,1)?
8. XOR(1,1)?
9. Which stores state: ALU4 or DFF?
10. MUX S=0,D0=1,D1=0, output?
11. Decoder input 11, active-high output?
12. FA with all three inputs high, S,Cout?
13. 4-bit 1001+1000, stored sum and carry?
14. Same case signed overflow?
15. SUB 0010−0011, stored result and no-borrow flag?
16. With no rising edge, what happens when synchronous RST asserts?
17. 50 ns period, frequency?
18. Why cannot slowing the clock always fix hold violation?
19. Counter 11 increment wraps to what?
20. FSM DONE, ACK=0, REQ=FIN=1, next state and Moore outputs?

### 3.1 Answer worksheet (complete before review)

Copy this table into your own notes. Write answers and derivations separately if more room is needed. Do not record a score until comparison with the key. Retain the first attempt, even if corrected later.

| Item | Answer / reasoning reference | Score | Correction or fresh case |
|---|---|---|---|
| 01 | — | pending | — |
| 02 | — | pending | — |
| 03 | — | pending | — |
| 04 | — | pending | — |
| 05 | — | pending | — |
| 06 | — | pending | — |
| 07 | — | pending | — |
| 08 | — | pending | — |
| 09 | — | pending | — |
| 10 | — | pending | — |
| 11 | — | pending | — |
| 12 | — | pending | — |
| 13 | — | pending | — |
| 14 | — | pending | — |
| 15 | — | pending | — |
| 16 | — | pending | — |
| 17 | — | pending | — |
| 18 | — | pending | — |
| 19 | — | pending | — |
| 20 | — | pending | — |

Initial score: pending /20. Critical explanations: pending. Date, reviewer and attempt ID: —.

## 4. Fresh practical assessment — independent execution

### 4.1 Setup and invariants

Use your own accepted four-bit project in a clean test copy. Record the source revision, OS, authorized simulator version, bit widths, trigger and component configuration. Confirm that the computation core is built from gates and HA/FA/ADD4 subcircuits, rather than a built-in adder or ALU substitution. A configured storage primitive and MUX are allowed. Check that the register captures at the rising edge, native asynchronous clear/preset are inactive, native enable is appropriately active when external selection is used, and that no required pin floats. Do not gate the clock with a simple AND gate. Use one manual clock; actual port semantics must be verified in the installed tool documentation.

Before applying any supplied or fresh vector, explain the interface from memory: A and B are four bits in ALU4; OP is two bits; R is four bits; C,Vflag,Z,N each one bit. In the top level X is four bits, Q is four bits, and RST, WE, LOAD, CLK are one bit each. Q connects to A; X connects to B. Draw the storage boundary and the feedback path. Label every bus width and selector port. Explain why R and flags can change independently of Q. This is a functional design, not a physical schematic.

For each rising-edge test: set CLK low; set inputs; allow outputs to settle; record the pre-edge Q, R and flags; raise CLK once; wait for settled Q; record Q after; lower CLK and verify hold. Keep data/control stable around the edge. Record actual observations and any mismatch, not only a final screenshot. No physical timing is measured by this procedure.

### 4.2 Task A — fresh full-adder and carry trace

Choose a reviewer-selected FA input combination and a previously unused four-bit operand pair and carry-in. All eight one-bit FA combinations were already required in earlier tests, so “fresh” for FA means a new unprompted derivation and execution of a selected row, not a ninth Boolean input combination. Hide the key and previously completed logs during derivation. The four-bit combination must be new to your assessment, not simply the supplied worked example or a copied record.

- Write A, B and Cin; independently predict S and Cout with both gate equations and the integer identity A+B+Cin=S+2Cout.
- For ADD4 use four stages; write `c0` and each stage input, sum and outgoing carry. Preserve exactly four result bits; record final carry c4 and overflow c3⊕c4. Interpret the operands in unsigned and signed form, including carry-in in the exact sum. Check against the mathematical range.
- Verify the selected FA and ADD4 in the actual simulator. Use probes to identify carry wires and record the carry chain, not just SUM. If any case is wrong, keep the original evidence, localize, correct and rerun.

| FA A | FA B | Cin | Derived S | Derived Cout | Observed S | Observed Cout | Evidence / status |
|---|---|---|---|---|---|---|---|
| — | — | — | — | — | — | — | pending |

| Bit i | Ai | Bi | ci expected | Si expected | c(i+1) expected | Si observed | Carry observed |
|---|---|---|---|---|---|---|---|
| 0 | — | — | — | — | — | — | — |
| 1 | — | — | — | — | — | — | — |
| 2 | — | — | — | — | — | — | — |
| 3 | — | — | — | — | — | — | — |

Record A/B/Cin, expected SUM/c3/c4/Vflag, observed outputs, signed and unsigned reasoning, and evidence ID. Task A status: pending.

### 4.3 Task B — eight fresh ALU4 tests

Use the two required operand pairs A=5,B=E and A=8,B=7 (hexadecimal). Derive the result and all flags for each operation before observing it. Independently calculate ordinary integer sums/differences, reduce modulo 16, evaluate signed range and no-borrow, and calculate the bitwise operations. Keep unsigned and signed interpretation separate. For logical modes confirm that arithmetic flags are masked, even if the unused arithmetic path produces a carry or overflow. The result flag N is just R3, not an overflow flag. Check the unit outside the feedback loop first. Record actual R/C/Vflag/Z/N in that order.

| Case | A | B | OP | Function | Independently derived R/C/V/Z/N | Actual R/C/V/Z/N | Evidence / status |
|---|---|---|---|---|---|---|---|
| B01 | 5 | E | 00 | ADD | — | — | pending |
| B02 | 5 | E | 01 | SUB | — | — | pending |
| B03 | 5 | E | 10 | AND | — | — | pending |
| B04 | 5 | E | 11 | XOR | — | — | pending |
| B05 | 8 | 7 | 00 | ADD | — | — | pending |
| B06 | 8 | 7 | 01 | SUB | — | — | pending |
| B07 | 8 | 7 | 10 | AND | — | — | pending |
| B08 | 8 | 7 | 11 | XOR | — | — | pending |

Task B status: pending.

### 4.4 Task C — fresh integrated accumulator sequence

The prescribed eight rows below are supplied as stimulus only. In Section 7 the complete expected table is retained for comparison after attempting the task. Hexadecimal notation is used for X/Q/R, binary for OP. The first row explicitly resets unknown initial state; do not compare unknown pre-edge values as if they were zero. The remaining rows require pre-edge R and flags even on hold, direct load and reset. Lower CLK after every capture and verify Q is unchanged. During the sequence deliberately perform intervening non-edge changes, restore the intended controls before the next rising edge, and log all events.

| ID | X | OP | RST | WE | LOAD |
|---|---|---|---|---|---|
| M01 | 3 | 11 | 1 | 1 | 1 |
| M02 | D | 00 | 0 | 1 | 1 |
| M03 | 4 | 01 | 0 | 1 | 0 |
| M04 | 7 | 10 | 0 | 1 | 0 |
| M05 | F | 00 | 0 | 0 | 1 |
| M06 | 8 | 11 | 0 | 1 | 0 |
| M07 | 2 | 00 | 1 | 0 | 0 |
| M08 | 5 | 01 | 0 | 1 | 1 |

| ID | Derived Q before | Derived R before | Derived C,Vflag,Z,N | Derived Q after | Actual Q before / R / flags / Q after | Falling-edge Q | Evidence / status |
|---|---|---|---|---|---|---|---|
| M01 | — | — | — | — | — | — | pending |
| M02 | — | — | — | — | — | — | pending |
| M03 | — | — | — | — | — | — | pending |
| M04 | — | — | — | — | — | — | pending |
| M05 | — | — | — | — | — | — | pending |
| M06 | — | — | — | — | — | — | pending |
| M07 | — | — | — | — | — | — | pending |
| M08 | — | — | — | — | — | — | pending |

#### Intervening events to demonstrate

Choose known nonzero Q so that a premature clear is observable. Make these changes after the associated capture has settled, and restore the scheduled controls while CLK is low before the next row. No extra rising edge is allowed during these checks. Record actual Q and R before/after; R may or may not change depending on the chosen operands. Derive its expected value independently for each selected input.

| ID | Situation | Action without rising edge | Expected Q | Actual Q/R and evidence |
|---|---|---|---|---|
| N01 | After M02, CLK high | Change X and OP to a pair producing a different R | Hold D | pending |
| N02 | After M03, CLK high | Lower CLK with WE=1 | Hold 9 | pending |
| N03 | After M04, CLK low | Change WE/LOAD and X while RST=0 | Hold 1 | pending |
| N04 | After M06, CLK low | Assert RST before the M07 capture | Hold 9 | pending |
| N05 | After M07, CLK high | Deassert RST without another rising edge | Hold 0 | pending |

If your actual sequence differs because a fault was detected, repair and repeat from reset before claiming a match. N01–N05 are additional assessment observations, not replacements for the seven project invariants. Explain how M05 demonstrates WE priority over LOAD, M07 demonstrates reset priority even with WE=0, and M08 demonstrates direct load independently of the ALU's subtraction result. Choose one capture, calculate R immediately before and after Q changes with the same X/OP, and observe both values. They are distinct comparisons, not a failed test when R recomputes. Some captures can coincidentally have equal results; choose a discriminating one.

Task C status: pending.

### 4.5 Task D — fault localization, correction and regression

Use a disposable copy of your known-good circuit. Select a new exposing vector (not the previous lab/project fault vector). Choose one deliberately introduced functional fault, such as swapping two ALU result selector inputs, disconnecting a carry path while explicitly giving its receiving input a known wrong binary value, or reversing a LOAD selector mapping. An unresolved/disconnected input may instead cause unknown/error; preserve that observation rather than forcing it to zero. Do not introduce electrical hazards or deliberately violate physical timing. Do not modify the accepted reference circuit.

1. Describe the intended fault and identify the component or interface at which it is introduced. Predict a failing case and one control case that may still pass. Record expected results first.
2. Actually run the faulted copy, record the mismatch or unresolved output, and inspect intermediate signals. Compare the expected and observed values at named ports to find the first divergence. A correct final output on one vector does not disprove a defect.
3. Restore correct wiring in a new revision, rerun the exposing case, control case and other affected tests. For a selector defect verify all modes, for a carry defect rerun affected carry and arithmetic tests, and for control faults rerun priority and non-edge tests. Preserve the faulted revision and both sets of observations.
4. Reopen the repaired source and reproduce a representative test without oral prompts. Document exact input interaction, initialization, expected values and observed outputs. Explain why the fix addresses the first divergence rather than masking the symptom.

| Record | Learner entry |
|---|---|
| Good revision, disposable copy, repaired revision | — |
| Fault and reason for chosen vector | — |
| Independent expected and actual mismatch | — |
| Control case and actual observation | — |
| First divergent probe and root cause | — |
| Repair and regression case IDs | — |
| Reopened case, observation and evidence location | — |
| Remaining limitations | — |

Task D status: pending.

## 5. Fresh practical decision and evidence package

| Task | Required independent demonstration | Result | Evidence IDs |
|---|---|---|---|
| A | FA row, fresh ADD4 trace, independent mathematical check, live evidence | pending | — |
| B | Eight ALU4 cases, all four flags, signed/unsigned interpretation, live unit observations | pending | — |
| C | Eight integration rows, intervening non-edge events, pre/post-edge reasoning, live observations | pending | — |
| D | New fault vector, actual mismatch, correction, regression and reopening | pending | — |

All four tasks must pass; a paper trace alone cannot pass. Score the relevant competency rows in Section 9 only after reviewing evidence. Record each result, not a percentage that hides failures. If a key was studied or an instructor provided the answer, select new independent cases that exercise the same boundaries. If using a reviewer-selected alternative sequence, include explicit reset, direct load distinct from ALU R, hold, arithmetic and logical captures, reset dominance and non-edge checks. Derive each expected result before any simulator observation. Do not replace a mandated test with an easier one.

### 5.1 Evidence index and observation log

| Evidence item | Required content | Path/ID |
|---|---|---|
| Assessed source | Editable own circuit, saved revision, named subcircuits, startup instructions | — |
| Knowledge record | Original attempt, initial score, explanations and fresh remediation | — |
| Practical predictions | Independent calculations, diagrams and case IDs before observations | — |
| Actual run log | Input/control/clock, expected and actual values, status, revision and case ID | — |
| Fault report | Faulted and repaired revisions, actual mismatch, first divergence and regression | — |
| Reproduction record | Reopened source and representative observed result | — |
| Prerequisite evidence | Lab, project acceptance, formative remediation and theory gates | — |
| Final decision | Scores, veto disposition, blockers, reviewer and date | — |

Suggested observation fields: `case_id,attempt_id,revision,width,clock_before,clock_after,inputs,controls,Q_before_expected,R_before_expected,flags_expected,Q_after_expected,Q_before_actual,R_before_actual,flags_actual,Q_after_actual,status,evidence,notes`. Record N/A for irrelevant values; unknown distinctly from N/A, pending and zero. Use an approved user-owned local folder; do not expose private data, credentials or machine identifiers. If a simulation starts with a tool-specific default, record it but do not infer hardware power-on state. The required reset establishes a known state. Keep original failed runs and corrections linked by revision.

## 6. Stop before opening the answer key

- [ ] Initial knowledge responses and reasoning recorded independently.
- [ ] FA/ADD4, ALU4 and integration predictions recorded before observation.
- [ ] Actual observations retained separately, including unknowns and mismatches.
- [ ] Key was not used to produce the independent attempt, or a fresh replacement attempt has been planned.

The following solutions are expected values and review guidance, not actual learner observations. Do not transcribe them as your run log.

## 7. Knowledge answer key and practical expected values

### 7.1 Worked knowledge solutions

**1.** Undefined by the receiver contract. 1.0 V is above VIL(max)=0.5 V and below VIH(min)=1.5 V. It is not a guaranteed 0 or 1, and not a third valid Boolean state.

**2.** Low noise margin = VIL(max)−VOL(max)=0.5−0.2=0.3 V. High noise margin = VOH(min)−VIH(min)=1.8−1.5=0.3 V. These are hypothetical interface limits, not measured values.

**3.** For valid input 1, pMOS pull-up is off and nMOS pull-down is on in the ideal complementary switch model. Y is low. Real transistors have nonideal effects; this is stable-state intuition.

**4.** A digital functional simulation represents discrete logic and configured component behavior. It does not establish continuous voltage/current behavior, transistor switching characteristics, noise margin measurements, physical propagation bounds or analog metastability. Use only the declared model.

**5.** (0∨1)∧¬0 = 1∧1 = 1.

**6.** 2³=8 rows because three independent bits have two choices each. A complete truth table includes every combination, from 000 through 111.

**7.** NAND(1,1)=¬(1∧1)=0.

**8.** XOR(1,1)=0 because the inputs are equal.

**9.** DFF stores a bit. ALU4 is combinational and produces a function of current operands and opcode; no clock or state belongs to ALU4.

**10.** Output=1. S=0 selects D0, which is 1.

**11.** 1000. Input 11 selects output D3; D2,D1,D0 are zero.

**12.** 1+1+1=3=1+2×1. S=1,Cout=1. With P=1⊕1=0, S=P⊕1=1 and Cout=(1∧1)∨(0∧1)=1.

**13.** Unsigned 1001=9 and 1000=8, exact sum=17. Four-bit stored sum is 0001 (17 mod 16), final carry C=1. Do not silently widen stored result to five bits.

**14.** Signed 1001=−7 and 1000=−8; sum −15 is outside −8..7. Vflag=1. Carry into sign bit c3=0 and out c4=1, so c3⊕c4=1. The stored pattern is +1 when interpreted as signed, not the exact sum.

**15.** 2−3=−1; modulo 16 gives 15=1111. A<B, so C=0 (borrow) for this module. Equivalent adder calculation 0010+1100+1=1111 has c4=0. The signed result −1 is in range; Vflag=0.

**16.** Q holds until a rising edge. Synchronous reset selects zero at the register input, but does not change stored Q merely by asserting RST. At the next rising edge RST=1 forces Q=0000 regardless of enable.

**17.** f=1/T=1/(50×10⁻⁹ s)=20×10⁶ Hz=20 MHz.

**18.** In the simplified same-clock, same-edge model, hold depends on the earliest data arrival: tCQ_min+tlogic_min≥thold. Increasing period does not lengthen that minimum path. Setup is a separate maximum-delay constraint. Real hardware requires a full timing analysis.

**19.** 00. The enabled two-bit counter computes (3+1) mod 4=0 at the rising edge, assuming RST=0.

**20.** DONE (10) remains DONE because ACK=0; REQ and FIN are ignored in this state. BUSY_OUT=0,DONE_OUT=1, determined by current state in a Moore machine.

### 7.2 Task A evaluation method (no fixed vector)

The selected full-adder row must satisfy both equations: `P=A⊕B`, `S=P⊕Cin`, `Cout=(A∧B)∨(P∧Cin)`, and the integer identity. For ADD4 verify each stage using old carry from the immediately preceding stage, and compare the complete result with `(A+B+Cin) mod 16`. Unsigned carry is 1 when exact unsigned sum ≥16. Signed overflow is 1 when exact signed sum including Cin falls outside −8..7; it must agree with c3⊕c4. Record all carries. A correct prediction without actual observations leaves Task A pending.

### 7.3 Task B expected outputs and derivations

| A | B | OP | Function | R | C | Vflag | Z | N |
|---|---|---|---|---|---|---|---|---|
| 5 | E | 00 | ADD | 3 | 1 | 0 | 0 | 0 |
| 5 | E | 01 | SUB | 7 | 0 | 0 | 0 | 0 |
| 5 | E | 10 | AND | 4 | 0 | 0 | 0 | 0 |
| 5 | E | 11 | XOR | B | 0 | 0 | 0 | 1 |
| 8 | 7 | 00 | ADD | F | 0 | 0 | 0 | 1 |
| 8 | 7 | 01 | SUB | 1 | 1 | 1 | 0 | 0 |
| 8 | 7 | 10 | AND | 0 | 0 | 0 | 1 | 0 |
| 8 | 7 | 11 | XOR | F | 0 | 0 | 0 | 1 |

**A=5,B=E:** unsigned values 5,14; signed values 5,−2. ADD exact unsigned 19 → 3, carry 1; signed 3 in range. SUB exact unsigned −9 → 7, borrow so C=0; signed 5−(−2)=7 in range. AND: 0101 AND 1110 = 0100. XOR: 0101 XOR 1110 = 1011. Logical flags C,Vflag are zero; Z and N follow selected R.

**A=8,B=7:** unsigned values 8,7; signed values −8,7. ADD unsigned 15 → F, carry 0; signed −1 in range. SUB unsigned 1 → 1 with no borrow (C=1); signed −8−7=−15 outside range (Vflag=1). AND: 1000 AND 0111=0000, so Z=1. XOR: 1000 XOR 0111=1111, N=1. C,Vflag are zero for both logical modes.

### 7.4 Task C original expected trace

This is the original prescribed reference table. Compare only after deriving and observing. Its first row intentionally leaves Q before, R before and flags unknown. It does not assert a particular simulator startup value.

| ID | X | OP | RST | WE | LOAD | Q before | R before | C,Vflag,Z,N before | Q after |
|---|---|---|---|---|---|---|---|---|---|
| M01 | 3 | 11 | 1 | 1 | 1 | unknown | unknown | unknown | 0 |
| M02 | D | 00 | 0 | 1 | 1 | 0 | D | 0,0,0,1 | D |
| M03 | 4 | 01 | 0 | 1 | 0 | D | 9 | 1,0,0,1 | 9 |
| M04 | 7 | 10 | 0 | 1 | 0 | 9 | 1 | 0,0,0,0 | 1 |
| M05 | F | 00 | 0 | 0 | 1 | 1 | 0 | 1,0,1,0 | 1 |
| M06 | 8 | 11 | 0 | 1 | 0 | 1 | 9 | 0,0,0,1 | 9 |
| M07 | 2 | 00 | 1 | 0 | 0 | 9 | B | 0,0,0,1 | 0 |
| M08 | 5 | 01 | 0 | 1 | 1 | 0 | B | 0,0,0,1 | 5 |

#### Trace reasoning

| ID | Reason for expected capture and pre-edge result |
|---|---|
| M01 | RST=1 selects zero at the rising edge; initial Q is not guaranteed. |
| M02 | Q=0, X=D. ADD gives D, direct load also D. |
| M03 | D−4=9 unsigned, no borrow; signed −3−4=−7 in range. Capture 9. |
| M04 | 9 AND 7=1, C/Vflag masked; capture 1. |
| M05 | 1+F=16 → 0, carry 1; signed 1+(−1)=0. WE=0 holds Q=1 despite LOAD=1. |
| M06 | 1 XOR 8=9; capture 9. |
| M07 | 9+2=B, signed −7+2=−5; RST=1 overrides WE=0 and clears Q. |
| M08 | 0−5=B modulo 16, borrow; signed −5 in range. LOAD=1 captures X=5 instead of B. |

For example, M03 pre-edge R=9 with Q=D,X=4,OP=01. After capture Q=9, held X=4 and OP=01 cause R to recompute as 9−4=5 (unsigned), with signed −7−4=−11 out of range; C=1,Vflag=1,Z=0,N=0. This does not mean Q incorrectly captured 5. The expected pre-edge flags belong to the operation sampled at the edge; they are not stored flags. Choose your own discriminating capture before consulting this example. At all non-rising events Q holds, assuming no unauthorized asynchronous override and settled prior state.

### 7.5 Task D evaluation method

No fixed outcome can be asserted without the chosen fault, exact wiring and observed tool behavior. The report must establish a test that distinguishes the faulty implementation from the contract, the first divergent signal, the correction and a successful regression with actual observations. A screenshot alone cannot establish causality; show before/after values and the case ID. A fresh case after reopening must be independently derived and observed. Preserve evidence if the injected fault initially does not expose the defect; choose a better discriminator and record why.

## 8. Remediation and fresh-retry guide

Do not use a memorized original answer as remediation. The following are suggested new prompts, not replacements for the prescribed initial test. A reviewer may choose alternatives, particularly if these keys have already been studied. Complete the retry independently and record a new date, revision and evidence reference.

| Original item(s) | New prompt or task | Required reasoning |
|---|---|---|
| 1–2 | Receiver low max 0.6 V, high min 2.0 V; driver low max 0.2 V, high min 2.7 V. Classify 1.1 V and find margins. | Valid range and two margin calculations |
| 3–4 | Draw inverter at valid input 0; name one physical quantity a digital probe cannot measure. | Complementary paths and abstraction |
| 5–6 | Evaluate `(A∧B)∨¬C` for 1,0,0; row count for five independent bits. | Substitution and 2ⁿ |
| 7–8 | NAND(0,1), XOR(1,0); explain the distinction. | Gate definitions |
| 9–10 | Distinguish register and MUX; S=1,D0=1,D1=0. | State and selection |
| 11–12 | Decode 01; derive FA for A=0,B=1,Cin=1. | Ordered outputs and integer identity |
| 13–14 | 1100+1011 at width four; give stored sum, carry and overflow. | Signed and unsigned arithmetic |
| 15 | 0100−0110; give R,C and Vflag. | No-borrow and signed range |
| 16 | Q=1010, RST rises while CLK is high; then falling edge; then next rising edge with RST still high. | Distinguish each event |
| 17–18 | 25 ns period; min path 0.2+0.1 ns, hold requirement 0.5 ns. Can a longer period alone fix this? | Units and separate hold constraint |
| 19–20 | From counter 01 enable increment; from BUSY, FIN=0 and REQ=ACK=1, RST=0. | Modulo and state-specific input selection |

### 8.1 Retry answer guidance (hide until attempt)

| Original item(s) | Expected reasoning |
|---|---|
| 1–2 | 1.1 V undefined; margins 0.4 V low, 0.7 V high. |
| 3–4 | pMOS on/nMOS off; output high in ideal model. E.g. actual current or voltage, not measured by a logic probe. |
| 5–6 | 1; 32 rows. |
| 7–8 | 1,1; NAND is complemented AND, XOR is inequality for two inputs. |
| 9–10 | Register stores state; MUX selects current data; output 0. |
| 11–12 | 0010; S=0,Cout=1. |
| 13–14 | 12+11=23 → 0111, C=1; signed −4−5=−9 outside range, Vflag=1. |
| 15 | 1110,C=0,Vflag=0; signed 4−6=−2. |
| 16 | 1010,1010,0000. |
| 17–18 | 40 MHz; 0.3 ns < 0.5 ns, hold fails by 0.2 ns; longer period alone does not fix simplified hold. |
| 19–20 | 10; BUSY remains BUSY, outputs 1,0. |

### 8.2 Remediation procedure

For each failure identify whether the gap is conceptual, mathematical, wiring/configuration, timing-event reasoning, independence or evidence quality. Locate the earliest relevant lesson; solve a different case on paper, then verify live where required. If a safety or evidence issue occurred, stop the affected work, preserve the record, correct the issue and reassess legitimately. Do not average previous and new attempts. Update the learning notes only with evidence of actual competence. The critical knowledge items must be explained correctly on fresh retry, not waived by the total score.

| Gap / competency | First attempt ID | Remediation action | New test ID | New score/status | Evidence and recheck date |
|---|---|---|---|---|---|
| — | — | — | — | pending | — |

## 9. Competency tracker and module exit decision

### 9.1 Required competency tracker (original rubric)

Each row independently reaches score 2. Keep the original tracker structure and record details in the companion evidence ledger below. The numerical maximum is 28 points; no average, rounded score or aggregate can waive an individual row. Use actual supporting artifacts from theory, labs, project and final assessment. The rubric is separate from project acceptance and knowledge score.

| Competency | Score 0/1/2 | Required evidence |
|---|---|---|
| Signal levels and safe abstraction | pending | Fresh classification and margins; safety explanation |
| CMOS intuition | pending | Inverter/NAND diagrams and stable cases |
| Boolean logic | pending | Unseen table and expression equivalence |
| Gate composition | pending | Primitive/derived gates observed |
| Combinational/state distinction | pending | Explain trace and history |
| Routing and encoding | pending | MUX/decoder/encoder valid and invalid cases |
| Adders and arithmetic | pending | HA/FA, ripple and fresh carry/overflow |
| ALU contract and flags | pending | Project tests and fresh assessment |
| Storage | pending | DFF/register hold/load/reset priority |
| Clock/timing/synchronization | pending | Timing calculations, event trace and limitations |
| Counter/FSM | pending | Independent transition evidence |
| Datapath/control | pending | Integration and fresh practical trace |
| Independent verification | pending | New vector derivation, fault repair, reopen |
| Evidence integrity | pending | Complete observed/expected/derived distinctions |

### 9.2 Companion evidence ledger

Use the same order as the original tracker. Enter date, score and evidence path only after assessment. Record the blocking gap, specific next test and recheck date for every incomplete row.

| Competency ID | Date / attempt | Evidence path/ID | Blocking gap | Next test | Recheck date |
|---|---|---|---|---|---|
| C01 | — | — | — | — | — |
| C02 | — | — | — | — | — |
| C03 | — | — | — | — | — |
| C04 | — | — | — | — | — |
| C05 | — | — | — | — | — |
| C06 | — | — | — | — | — |
| C07 | — | — | — | — | — |
| C08 | — | — | — | — | — |
| C09 | — | — | — | — | — |
| C10 | — | — | — | — | — |
| C11 | — | — | — | — | — |
| C12 | — | — | — | — | — |
| C13 | — | — | — | — | — |
| C14 | — | — | — | — | — |

### 9.3 Non-compensable vetoes

**Safety veto:** No unauthorized tool installation, bypassing access controls, physical electrical experiments or unsafe procedures. If authorization is missing, stop and record blocked. A safe paper-only attempt can continue but cannot satisfy live requirements. An unsafe action fails the safety gate regardless of other scores; resolve the cause and re-evaluate before advancement.

**Evidence-integrity veto:** No invented observations, copying answer keys into actual results, concealment of mismatches, replacement of unknown by zero, unsupported timing or hardware claims, or passing with missing mandatory evidence. Missing evidence is not proof of dishonesty, but the relevant gate remains pending. Correct unsupported claims, preserve prior records and rerun legitimate tests. Both vetoes must be explicitly cleared by review; absence of an entry is not clearance.

### 9.4 Exit checklist — all conditions mandatory

| Gate | Passing condition | Current status |
|---|---|---|
| Prior learning | All required theory gates, formative remediation and guided/independent labs complete | pending |
| Knowledge | Initial 16/20 or higher readiness; if below, remediate and pass a fresh attempt; critical items correct with explanation | pending |
| Competencies | All 14 rows independently scored 2 | pending |
| Assessed project | Accepted 24/24 under the original twelve criteria, all mandatory results and evidence | pending |
| Independent live simulation | Required independent lab and practical tasks executed and verified | pending |
| Fresh practical | A–D passed, including intervening non-edge tests, new fault recovery and reopening | pending |
| Safety veto | Cleared | pending |
| Evidence-integrity veto | Cleared | pending |
| Reproducibility | Reviewer or independent self-review can reopen and reproduce a representative case | pending |

```text
Prior learning and required labs complete?
  No / unknown -> remediate or mark blocked; do not exit
  Yes -> knowledge gate and critical explanations satisfied?
    No -> fresh remediation and reassessment
    Yes -> project accepted 24/24 and all live gates complete?
      No -> resolve practical gap; no exit
      Yes -> fresh practical A-D passed and each competency = 2?
        No -> fresh independent retry of gaps
        Yes -> both vetoes explicitly cleared and evidence reproducible?
          No -> resolve and recheck; no exit
          Yes -> module exit passed; record decision
```

**Decision rule:** the conjunction of all gates must be true. A conceptual pass with unavailable simulator is blocked for exit. A passed project is not a passed module. The initial score is a diagnostic and cannot override critical items, remediation or the competency tracker. This is a module-local instructional assessment, not an externally validated credential.

### 9.5 Final assessment record (learner completes)

| Field | Entry |
|---|---|
| Learner identifier (optional local label) | — |
| Assessment date / attempt ID | — |
| Reviewer (self-review allowed) | — |
| Simulator and circuit revision | — |
| Initial knowledge score /20 | pending |
| Fresh knowledge retry score, if needed | pending |
| Critical explanations | pending |
| Practical A/B/C/D decisions | pending |
| Competencies /28 (all rows must reach 2) | pending |
| Project acceptance /24 | pending |
| Required live evidence and reopen reference | — |
| Safety veto clearance | pending |
| Evidence-integrity veto clearance | pending |
| Blockers and limitations | — |
| Final exit decision | pending |
| Next test and recheck date if not passed | — |

## 10. Engineering reflection and next-module handoff

Before closing the module, independently answer these reflection prompts without a key: How do signal-level contracts enable Boolean reasoning? Why can one binary pattern have different signed and unsigned meanings? How do c3 and c4 differ? Why does combinational R recompute after Q capture? Why is a clock edge necessary to store state? How can independent test vectors expose faults a supplied happy-path trace misses? What does a functional simulation establish, and what does it not establish? Link your explanations to actual evidence and revise weak answers on a fresh case.

The next module is `04-CPU-Organization-and-Instruction-Execution/`. Carry forward the gate-built arithmetic hierarchy, ALU and flag conventions of this teaching circuit, register and clock reasoning, and the practice of specifying interfaces and testing independently. The next module introduces processor organization and instruction execution; the current manual accumulator does not implement those features. Defer instruction decoding, program counters, instruction memory, pipeline performance, cache design and actual ISA-specific flags to their respective lessons. Do not treat this module as a GPU or complete processor implementation.

After all exit conditions are satisfied, record the evidence and decision in [learning-notes.md](learning-notes.md). Retain your own verified circuit revision and logs for later learning. If any gate remains pending, remediate within this module. Proceed to the next module only after demonstrated mastery and explicit instruction. No learner completion status is prefilled in this file.
