# Project Acceptance Criteria — Four-bit Configurable Accumulator

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C02-Computer Hardware and Processor Architecture/`  
**Module:** `03-Digital-Logic-and-Computer-Building-Blocks/`  
**File:** `Projects/project-acceptance-criteria.md`  
**Version:** 1.0 | **Level:** Beginner, Stage 0 | **Purpose:** Project assessment and evidence contract

## 1. Purpose and how to use this file

Read these criteria before the first theory lesson so that you understand the eventual engineering quality bar. Return to this document before designing the assessed project, while testing it, and during final review. This is the acceptance contract, not a substitute for the lessons or step-by-step project implementation.

The assessed project is a **four-bit configurable accumulator with gate-built arithmetic and explicit clocked control**. An accumulator is a register that can retain a result and supply it to a subsequent operation. Your circuit computes a candidate result from its current stored value and an external operand, then updates state only according to the declared clock and control rules. Acceptance means that you can independently explain, build, test, repair and reproduce that behavior in a safe local digital simulator.

| Resource | Role |
|---|---|
| [Module README](../README.md) | Entry requirements, scope, learning sequence |
| [Learning notes](../learning-notes.md) | Reasoning, evidence references, remediation and mastery record |
| [Laboratory orientation](../Labs/README.md) | Safe workspace, simulator preflight and evidence method |
| [Guided laboratory](../Labs/01-simulate-an-adder-register-and-mini-datapath-guided-lab.md) | Guided four-bit ADD/XOR variant and component practice |
| [Independent laboratory](../Labs/02-independent-practice-and-evidence.md) | Independent three-bit transfer, counter/FSM and fault recovery |
| [Project README](README.md) | Project navigation and reproducible run order |
| [Project specification](01-simulate-an-adder-register-and-mini-datapath.md) | Full assessed implementation instructions |
| [Module review](../module-review-and-mastery-check.md) | Separate final knowledge and fresh practical assessment |

A linked resource that has not yet been authored remains pending. Do not invent its contents or treat reading this document as project completion. The independent counter and finite-state machine (FSM) are separate lab evidence; do not add them to the accumulator as mandatory features. The guided two-mode circuit is not the final four-operation ALU (arithmetic logic unit). No program counter, instruction memory, instruction decoder, automated controller, RAM, HDL programming, FPGA or physical circuit is required.

## 2. Admission, safety and evidence boundaries

Before attempting final acceptance, verify the following in your learning notes:

- [ ] Preceding modules 00, 01 and 02 completed, including the fixed-width arithmetic readiness checks.
- [ ] All twelve theory gates independently demonstrated at the required depth, with prerequisite gaps remediated.
- [ ] Guided lab completed with its mandatory primitive, register, trace, non-edge and reopen observations.
- [ ] Independent three-bit lab completed with prescribed and fresh tests, counter/FSM evidence, deliberate fault recovery and independent reproduction.
- [ ] Approved local workspace and authorized simulator available; simulator release, operating system, runtime requirements and component pin semantics checked.
- [ ] Acceptance contract understood; supplied expectations, independent derivations and actual observations kept separate.

Use paper, pencil, ordinary calculator, local text editor and Logisim-evolution (or an authorized equivalent meeting the same functional contract). Use the official project/release and installed component documentation identified in the lab orientation, and record the actual version. Use the release appropriate to your operating system and architecture; verify any runtime requirement for the selected distribution. Do not assume the same installer, Java requirements, pin names or defaults across releases. No mandatory spending, cloud accounts, physical electronics or elevated privileges are required. Do not bypass machine policies. If unable to install or access a permitted tool, record the practical gate as blocked, complete paper preparation only and resolve access safely.

Use synthetic bit patterns, not personal or customer information. Save the assessed circuit in a dedicated approved workspace and keep a separate disposable copy for negative tests. Do not overwrite a known-good revision or conceal failed attempts. Use no electrical probing, exposed boards, mains electricity or power-supply experiments. A digital simulation cannot demonstrate physical voltage margins, current, timing closure, metastability rates or silicon reliability.

## 3. Exact functional contract (reference for P02, P05, P06, P08, P09)

### 3.1 Conventions and interfaces

All data buses are four bits, with the most significant bit (MSB, bit 3) written on the left and least significant bit (LSB, bit 0) on the right. Hexadecimal digits 0–F represent exactly four bits: e.g. `A = 1010`, `F = 1111`. The unsigned range is 0–15; the signed two's-complement range is −8 to 7. A pattern interpreted as signed has value `u` for unsigned `u < 8`, otherwise `u − 16`. Keep the physical bit pattern and its interpretation distinct.

`¬` means NOT, `∧` AND, `∨` OR, `⊕` XOR. `mod 16` means the nonnegative remainder in 0–15. `c_i` denotes carry into bit i (`c0` is initial carry and `c4` final carry). `Vflag` is signed overflow, not voltage. The flags are single bits. Unknown or unresolved values must be explicitly recorded; they are not zero and not a third stable Boolean value. `any` in a priority row means either valid binary value.

| Block | Inputs | Outputs | Role |
|---|---|---|---|
| HA | A,B (1 each) | S,C (1 each) | Half adder |
| FA | A,B,Cin (1 each) | S,Cout (1 each) | Full adder built from two HA and OR |
| ADD4 | A,B (4 each), Cin (1) | SUM (4), c3,c4 (1 each) | Four FA stages, bit 0 to bit 3 |
| ALU4 | A,B (4 each), OP (2) | R (4), C,Vflag,Z,N (1 each) | Stateless selected arithmetic/logic and flags |
| REG4 | IN (4), E,RST,CLK (1 each) | Q (4) | Positive-edge register with explicit synchronous reset and enable |
| Integrated accumulator | X (4), OP (2), RST,WE,LOAD,CLK (1 each) | Q,R (4 each), C,Vflag,Z,N (1 each) | Manual data selection and state capture |

For the bare-storage implementation, use D[3:0], CLK and Q[3:0] on the storage block instead of a REG4 that already contains the enable/reset selection. The named REG4 contract remains required as a separately verified storage/control function. Use a single manually controlled clock. Positive logic is assumed. Tie unused override/enable pins to the documented inactive/active levels as appropriate; verify rather than infer pin polarity from its location. No floating required inputs or multiple active drivers on the same wire.

### 3.2 Arithmetic and logic specification

| OP | Function | R | C | Vflag |
|---|---|---|---|---|
| 00 | ADD | (A+B) mod 16 | c4, unsigned carry | c3 ⊕ c4 |
| 01 | SUB | (A−B) mod 16 | c4, unsigned no-borrow | c3 ⊕ c4 |
| 10 | AND | A ∧ B bit by bit | 0 | 0 |
| 11 | XOR | A ⊕ B bit by bit | 0 | 0 |

In all modes `Z=1` exactly when R is `0000`, and `N=R3`. N is a sign-bit indication, not by itself proof of signed overflow or a correct signed mathematical result. On SUB, C=1 means no unsigned borrow and C=0 means borrow; this is the module's chosen convention, not a universal CPU rule. Flags are continuously computed from the selected operation and are not stored.

The arithmetic core must be gate-built. For the half adder `S=A⊕B`, `C=A∧B`. For the full adder `P=A⊕B`, `S=P⊕Cin`, `Cout=(A∧B)∨(P∧Cin)`. Construct four FA stages with carry from bit 0 through bit 3. For ALU subtraction use `sub=¬OP1∧OP0`, `Bprime_i=B_i⊕sub` and `c0=sub`; select `[SUM,SUM,AND4,XOR4]` on D0–D3 of the 4:1 result MUX. A MUX (multiplexer) selects one input value according to its selector. Mask arithmetic C and Vflag using `¬OP1`. Derive Z from the selected four-bit R (NOT of the OR of its bits) and N from bit 3.

Allowed primitives include Boolean gates, MUXes, splitters, constants, D flip-flops or register primitives, input pins and output probes. Built-in arithmetic blocks may be used in a separate reference circuit, not as the submitted computation core. Do not substitute a built-in adder or ALU for your gate-built implementation. Reuse your own verified subcircuits and record their revisions.

### 3.3 Datapath and state specification

The following is a functional port map, not a physical electrical schematic. Arrows indicate data flow; select inputs are shown as labels. `Q` is current state, `Q_next` is state after the next rising edge, and `R` is the combinational result.

```text
Q[3:0] -----> ALU4 A        X[3:0] -----> ALU4 B
OP[1:0] ----> ALU4 OP       ALU4 outputs: R, C, Vflag, Z, N

R ----------> D0 |MUX LOAD| --> L (load candidate)
X ----------> D1 |        |     selector = LOAD
Q ----------> D0 |MUX WE  | --> W (write candidate)
L ----------> D1 |        |     selector = WE
W ----------> D0 |MUX RST | --> D (register input)
0000 -------> D1 |        |     selector = RST
D ----------> [REG4, positive-edge] --> Q[3:0]
CLK --------> [REG4 clock port]         Q feeds back above
```

Here the diagram's register is bare positive-edge storage. Alternatively feed L into the tested REG4's IN, WE into E, RST into RST and clock into CLK. Do not duplicate enable/reset MUXes or combine synchronous and asynchronous resets. Native asynchronous override pins must be inactive; when using external enable selection, native enable must be active. Feedback must cross storage; do not create an uncontrolled combinational loop. Do not gate the clock with a simple AND gate.

| RST | WE | LOAD | Captured value at rising edge |
|---|---|---|---|
| 1 | any | any | 0000 |
| 0 | 0 | any | Q (hold) |
| 0 | 1 | 1 | X (direct load) |
| 0 | 1 | 0 | R (ALU result) |

RST is active-high synchronous reset; WE is write enable; LOAD selects direct input when WE allows capture. OP controls the ALU even when its result is not written. The priority is reset > hold when WE=0 > direct load > ALU capture. CLK rises from 0 to 1 to capture D. No change to Q on a falling edge, during a stable high or low clock phase, or on reset assertion alone (after any previous propagation settles). Treat initial Q as unknown until an explicit reset edge, even if a simulator chooses a default initialization.

### 3.4 Worked acceptance reasoning (not actual observations)

Take Q=`0011` (3), X=`0101` (5), OP=00, RST=0, WE=1, LOAD=0. The exact unsigned sum is 8, so R=`1000`, C=0. Signed 3+5=8 lies outside −8..7, so Vflag=1; Z=0 and N=1. At the rising edge Q becomes `1000`. If X and OP remain unchanged, the ALU recomputes 8+5=13, R=`1101`. That is the **post-edge** result, not the previously captured value. With WE=0, the next rising edge retains Q even if R changes. With RST=1 and WE=LOAD=1, the next rising edge instead clears Q. This illustrates why the logs must separate Q before, R and flags before, and Q after capture.

## 4. Mandatory rubric and scoring method

Use the same 0/1/2 mastery scale as the module: 0 = cannot perform or explain; 1 = can perform with guidance; 2 = independently demonstrates correct behavior and explains the evidence. `Pending` is an administrative state for unattempted, blocked or missing evidence, not a passing score. A failed functional case cannot receive 2. Assess each criterion individually. A guided successful run alone cannot establish independent mastery. No weighted average or compensating strengths are allowed.

The rubric IDs P01–P12 are kept exactly as in the roadmap. The integration trace also uses P01–P13: cite them as **Rubric/P01** and **Integration/P01**, for example. This namespacing is for evidence logs only and does not rename either original ID.

| ID | Mandatory criterion | Evidence for score 2 |
|---|---|---|
| P01 | Scope, safety and reproducibility | Authorized sandbox; tool/version and reopen procedure verified; no physical electrical or paid resources |
| P02 | Architecture and interface | Correct diagram and bit widths, explicit OP and flag semantics, no implicit state or undefined controls |
| P03 | Gate-level HA/FA | Inspect implementation; 4/4 + 8/8 rows match observed; explain sum/carry |
| P04 | ADD4 | Four correctly connected FA stages, all 8 supplied cases plus >=4 fresh cases including Cin=1; carry path and overflow explained |
| P05 | Arithmetic ALU4 | ADD/SUB from conditional B inversion and gate-built adder; correct no-borrow and signed flags |
| P06 | Logic/flags | AND/XOR and OP mux, C/Vflag mask; Z,N derived from selected result |
| P07 | ALU tests | 32 supplied + 8 fresh observed vectors all match independently derived R/flags |
| P08 | Register behavior | Correct positive edge, hold/load and synchronous reset; no native asynchronous override conflict |
| P09 | Datapath integration | All supplied trace rows match, with correct Q_before/R/Q_after separation |
| P10 | Negative/non-edge tests | All I01–I07 pass; injected fault detected and repaired, regression captured |
| P11 | Independent sequence | Six or more new rising edges and prescribed boundary cases, reasoning and actual observed evidence |
| P12 | Review, explanation and evidence | Complete index, no fabricated observations, saved circuit reproduced, limitations and downstream handoff explained |

### 4.1 How to assess each criterion

| ID | Review actions | Typical reason to withhold score 2 |
|---|---|---|
| P01 | Inspect authorization, workspace, tool version and preflight; reopen saved source and follow the recorded run steps. | Unsafe or unauthorized activity, inaccessible source, missing tool/version, or no reproducible run. |
| P02 | Trace the labeled port map to the actual circuit; check width, opcodes, flags, control priority, clock and initialization. | Undeclared widths, implicit initial state, misleading diagram, undefined required inputs. |
| P03 | Inspect HA and FA gate hierarchy; compare every row with arithmetic and actual outputs; explain both sum and carry. | Built-in arithmetic used as core, missing rows, wrong outputs or copied explanations. |
| P04 | Trace c0 through c4 and each bit mapping; inspect four FAs; compare supplied and fresh cases; explain overflow independently of carry. | Reversed bit order, broken carry path, missing Cin=1 fresh case or incorrect Vflag. |
| P05 | Inspect conditional inversion and initial carry; demonstrate ADD/SUB and explain unsigned no-borrow and signed overflow with examples. | Hard-wired ADD, wrong SUB carry convention, built-in arithmetic core or inability to explain overflow. |
| P06 | Inspect AND/XOR bitwise paths and OP selector; check C/Vflag zero in logic modes, Z/N from R. | Unmasked arithmetic flags, swapped MUX ports, stale or incorrectly stored flags. |
| P07 | Audit all 40 or more ALU observations and independent predictions, checking each output and input/mode. | Any missing, duplicate-as-fresh, unknown or mismatching required output. |
| P08 | Inspect storage and explicit enable/reset; reproduce known loads, hold, reset priority and non-edge behavior. | Asynchronous reset conflict, wrong edge, unexpected state change, uninitialized assumption. |
| P09 | Follow all 13 prescribed integration rows in order, including reset and pre/post-edge boundaries. | Wrong state or flags, comparing post-edge R against the pre-edge expectation, hidden reset. |
| P10 | Exercise all seven event invariants, inspect deliberate faulty copy, mismatch, localized repair and rerun. | Omitted event, no observed fault, altered good source, missing regression. |
| P11 | Inspect a newly devised sequence, prediction timestamps/order and live observations; check at least six rising edges and required cases. | Replaying supplied sequence as fresh, missing boundary cases, unsupported prediction or observation. |
| P12 | Audit all deliverables and evidence links, recreate one representative independent case after reopening, discuss limitations and downstream handoff. | Unreproducible run, missing raw observations or ownership, false production/hardware claim. |

These review actions clarify the original criteria; they do not introduce a new mandatory scoring category. A score of 2 requires both correct functional evidence and independent explanation. If a case is blocked, record what is missing, what you could demonstrate and the next remediation step. Reassess after the correction; do not quietly change the expected behavior to match a broken circuit.

## 5. Unit test acceptance (P03–P07)

### 5.1 General test protocol

1. Freeze a candidate circuit revision for a run and record the simulator version, subcircuit, signal widths and display radix (binary or hex).
2. Read the contract and derive expected outputs independently before exposing the answer table or simulator output. Use the supplied tables to cross-check your prediction; investigate any discrepancy before starting the live test. The expected columns below are theoretical values, not observations.
3. Set every input and allow the functional simulation to settle. Record actual outputs separately. Combinational blocks need no clock.
4. Compare every required output field. Only mark Pass when all applicable fields match and evidence exists. Record unknown/unresolved signals as such, not zero. Any unexpected unknown in a required valid-input case fails or remains blocked until resolved.
5. Save evidence with case ID and circuit revision. If fixing a failure, retain the original record, save a corrected revision and rerun the failed case and affected regressions. Use the final accepted revision for the evidence set (or revalidate any reused unaffected revision with a documented compatibility reason).

### 5.2 Half adder (4 required rows)

| ID | A | B | Expected S | Expected C | Observed S | Observed C | Status |
|---|---|---|---|---|---|---|---|
| H01 | 0 | 0 | 0 | 0 | — | — | Pending |
| H02 | 0 | 1 | 1 | 0 | — | — | Pending |
| H03 | 1 | 0 | 1 | 0 | — | — | Pending |
| H04 | 1 | 1 | 0 | 1 | — | — | Pending |

Explain why 1+1 is binary `10`, so S=0 and C=1. Inspect the XOR and AND branches. Pass only when all four observed rows match and you can reconstruct the expressions.

### 5.3 Full adder (8 required rows)

| ID | A | B | Cin | Expected S | Expected Cout | Observed S | Observed Cout | Status |
|---|---|---|---|---|---|---|---|---|
| F01 | 0 | 0 | 0 | 0 | 0 | — | — | Pending |
| F02 | 0 | 0 | 1 | 1 | 0 | — | — | Pending |
| F03 | 0 | 1 | 0 | 1 | 0 | — | — | Pending |
| F04 | 0 | 1 | 1 | 0 | 1 | — | — | Pending |
| F05 | 1 | 0 | 0 | 1 | 0 | — | — | Pending |
| F06 | 1 | 0 | 1 | 0 | 1 | — | — | Pending |
| F07 | 1 | 1 | 0 | 0 | 1 | — | — | Pending |
| F08 | 1 | 1 | 1 | 1 | 1 | — | — | Pending |

Verify independently using `A+B+Cin=S+2×Cout` for each row. For 1+1+1=3, binary `11` gives S=1 and Cout=1. Show the two HA subcircuits and the OR of their carries. All eight rows must match; retain actual evidence for the full 12 primitive rows, not only the last case.

### 5.4 ADD4 (8 supplied + at least 4 fresh)

Use the original guided adder vectors again on the assessed revision. A and B, SUM are hexadecimal four-bit patterns; Cin, C, Vflag are single bits. The following supplied table is the expectation sheet.

| ID | A | B | Cin | SUM | C | Vflag |
|---|---:|---:|---:|---:|---:|---:|
| A01 | 0 | 0 | 0 | 0 | 0 | 0 |
| A02 | 3 | 5 | 0 | 8 | 0 | 1 |
| A03 | F | 1 | 0 | 0 | 1 | 0 |
| A04 | 7 | 1 | 0 | 8 | 0 | 1 |
| A05 | 8 | 8 | 0 | 0 | 1 | 1 |
| A06 | 7 | 3 | 0 | A | 0 | 1 |
| A07 | F | 0 | 1 | 0 | 1 | 0 |
| A08 | 2 | 4 | 1 | 7 | 0 | 0 |

For an independent arithmetic check, compute the exact unsigned total `T=A+B+Cin`, SUM=`T mod 16`, C=1 if T≥16. Compute the signed total using the signed interpretations of A and B plus Cin; Vflag=1 exactly when the result falls outside −8..7. In the gate implementation obtain Vflag from c3 XOR c4. For A03, F+1=16 unsigned gives SUM=0 and C=1; signed −1+1=0 has Vflag=0. For A04, 7+1=8 yields SUM=8 and C=0 but Vflag=1. Trace at least one carry chain from bit 0 to bit 3 using your observed intermediate carries or documented circuit tracing. Verify c3 means carry into the sign bit, not the final carry.

Create at least four new `(A,B,Cin)` combinations distinct from the eight supplied and from each other. Include Cin=1; choose boundary cases and explain what each detects. Record predictions before running. A built-in adder used only as a reference is not independent arithmetic reasoning.

| Fresh ID | A | B | Cin | Predicted SUM/C/Vflag | Observed SUM/C/Vflag | Evidence / status |
|---|---|---|---|---|---|---|
| A-F01 | — | — | — | — | — | Pending |
| A-F02 | — | — | — | — | — | Pending |
| A-F03 | — | — | — | — | — | Pending |
| A-F04 | — | — | — | — | — | Pending |

Acceptance: all eight supplied plus at least four fresh cases match the independently derived SUM, C and Vflag. Record c3 and c4 and their relation to Vflag where needed to substantiate the carry/overflow explanation. Exhaustive 512 combinations of A, B and Cin are not mandatory.

### 5.5 ALU4 (32 supplied + 8 fresh)

Test the ALU without register feedback first. The original compact oracle has eight operand pairs, each tested in all four modes. Each slash-separated entry means `R/C/Vflag/Z/N`, in precisely that order. R is hexadecimal; the four flags are binary. Each cell is a separate test, not a single row-level pass. Use case identifiers such as `ALU-7-1-ADD` and keep the actual output for each mode in your separate evidence log.

| A | B | ADD R/C/V/Z/N | SUB R/C/V/Z/N | AND R/C/V/Z/N | XOR R/C/V/Z/N |
|---|---|---|---|---|---|
| 0 | 0 | 0/0/0/1/0 | 0/1/0/1/0 | 0/0/0/1/0 | 0/0/0/1/0 |
| 7 | 1 | 8/0/1/0/1 | 6/1/0/0/0 | 1/0/0/0/0 | 6/0/0/0/0 |
| F | 1 | 0/1/0/1/0 | E/1/0/0/1 | 1/0/0/0/0 | E/0/0/0/1 |
| 8 | 8 | 0/1/1/1/0 | 0/1/0/1/0 | 8/0/0/0/1 | 0/0/0/1/0 |
| 0 | 1 | 1/0/0/0/0 | F/0/0/0/1 | 0/0/0/1/0 | 1/0/0/0/0 |
| 8 | 1 | 9/0/0/0/1 | 7/1/1/0/0 | 0/0/0/1/0 | 9/0/0/0/1 |
| 3 | 5 | 8/0/1/0/1 | E/0/0/0/1 | 1/0/0/0/0 | 6/0/0/0/0 |
| A | 5 | F/0/0/0/1 | 5/1/1/0/0 | 0/0/0/1/0 | F/0/0/0/1 |

Independent arithmetic oracle: ADD uses exact unsigned sum and modulo 16; SUB uses exact difference and modulo 16 (e.g. −1 mod 16 = 15 = F), C=1 when A≥B unsigned. For arithmetic modes Vflag=1 if the exact signed result is outside −8..7. For AND/XOR compute bit by bit and set C=Vflag=0. Z and N always follow R. Verify the gate-built result and its flags against this arithmetic method, not against a second instance of the same circuit.

Check mode selection where results differ. For instance A=7 and B=1, ADD=8, SUB=6, AND=1, XOR=6; use other pairs (e.g. 3,5 where ADD=8, SUB=E, AND=1, XOR=6) to distinguish all four paths. For A=8, B=8, ADD has C=1 and Vflag=1; with OP=10 or 11 the unused adder may still calculate those bits internally but visible C and Vflag must both be zero. Change OP with stable operands and observe combinational output changes without a clock. Confirm arithmetic flags are actually masked, not just omitted from display.

Choose two distinct new operand pairs not in the supplied set. For each pair predict and observe all four modes. Use these empty rows, expanding into individual records for all eight cases:

| Fresh ID | A | B | OP | Predicted R/C/Vflag/Z/N | Observed R/C/Vflag/Z/N | Evidence / status |
|---|---|---|---|---|---|---|
| ALU-F01 | — | — | 00 | — | — | Pending |
| ALU-F02 | — | — | 01 | — | — | Pending |
| ALU-F03 | — | — | 10 | — | — | Pending |
| ALU-F04 | — | — | 11 | — | — | Pending |
| ALU-F05 | — | — | 00 | — | — | Pending |
| ALU-F06 | — | — | 01 | — | — | Pending |
| ALU-F07 | — | — | 10 | — | — | Pending |
| ALU-F08 | — | — | 11 | — | — | Pending |

Acceptance: all 40 or more vectors match all five fields, with actual evidence for every case. Full 1,024-vector ALU coverage (16×16×4) is optional if the tool supports automation; no programming or automation is required. Never claim exhaustive simulation on the basis of this table alone.

## 6. Register acceptance (P08)

Test the four-bit storage/control function separately, using the tested REG4 interface IN, E, RST, CLK and Q (or equivalent explicitly routed storage). IN and Q are four-bit hex patterns; CLK, E, RST are single bits. The following table organizes the guided REG4 checkpoint in reproducible event order. The initial state is not assumed. All listed values are expected, not observed. Set signals while CLK is low before each capture except the deliberate high-phase test. After each edge let the output settle. Record the falling edges between successive captures as hold observations.

| Event | Input / action | Expected Q after event |
|---|---|---|
| REG01 | CLK low; RST=1,E=0,IN=A; rise | 0 |
| REG02 | Lower CLK; RST=0,E=1,IN=6; no rising edge yet | 0 |
| REG03 | Rise with the above inputs | 6 |
| REG04 | CLK high; change IN to 9 | 6 |
| REG05 | Lower CLK | 6 |
| REG06 | E=0,IN=F; rise | 6 |
| REG07 | Lower CLK; E=1,IN=9; rise | 9 |
| REG08 | Lower CLK; RST=1,E=1,IN=F; do not rise yet | 9 |
| REG09 | Rise with the above inputs | 0 |

Retain the complete Q trace and a diagram or screenshot of explicit reset/enable routing. Explain why synchronous reset must wait for the rising edge, why reset wins over enable, and why changing IN when CLK is high does not produce a new capture. If the simulator offers native asynchronous reset or preset, verify the inactive level and prove it does not conflict. A state update caused by an accidental falling edge or asynchronous override is a failure even if the final Q coincidentally matches.

## 7. Integrated datapath acceptance (P09–P11)

### 7.1 Required 13-row integration trace

Use the full four-operation final project, not G_TOP from the guided exercise. Before each row, lower CLK, set X, OP, RST, WE and LOAD, allow combinational signals to settle and record Q_before, R_before and the four flags before the rising edge. Raise CLK once; after settling record Q_after. Lower CLK and verify Q holds. P01 explicitly resets the accumulator; pre-edge Q/R/flags are treated as unknown and are not compared in that first row. Do not prefill actual observations from the expectation table. X and Q/R are hexadecimal; OP is binary. Flags are in C,Vflag,Z,N order.

| ID | X | OP | RST | WE | LOAD | Q before | R before | C,Vflag,Z,N before | Q after |
|---|---|---|---|---|---|---|---|---|---|
| P01 | F | 00 | 1 | 1 | 1 | unknown | unknown | unknown | 0 |
| P02 | 7 | 00 | 0 | 1 | 1 | 0 | 7 | 0,0,0,0 | 7 |
| P03 | 1 | 00 | 0 | 1 | 0 | 7 | 8 | 0,1,0,1 | 8 |
| P04 | 1 | 01 | 0 | 1 | 0 | 8 | 7 | 1,1,0,0 | 7 |
| P05 | F | 10 | 0 | 0 | 1 | 7 | 7 | 0,0,0,0 | 7 |
| P06 | 9 | 11 | 0 | 1 | 0 | 7 | E | 0,0,0,1 | E |
| P07 | 5 | 01 | 0 | 1 | 0 | E | 9 | 1,0,0,1 | 9 |
| P08 | F | 10 | 0 | 1 | 1 | 9 | 9 | 0,0,0,1 | F |
| P09 | 1 | 00 | 0 | 1 | 0 | F | 0 | 1,0,1,0 | 0 |
| P10 | 1 | 01 | 0 | 1 | 0 | 0 | F | 0,0,0,1 | F |
| P11 | A | 10 | 0 | 1 | 0 | F | A | 0,0,0,1 | A |
| P12 | F | 11 | 1 | 1 | 1 | A | 5 | 0,0,0,0 | 0 |
| P13 | 6 | 00 | 0 | 1 | 1 | 0 | 6 | 0,0,0,0 | 6 |

P08 demonstrates direct load overriding the ALU result: Q before=9, X=F, AND gives 9 but LOAD=1 writes F. P05 demonstrates hold even with direct load selected. P12 proves reset dominates WE and LOAD with nonzero Q; P01 alone cannot demonstrate an observable clearing from a known nonzero state. P09 demonstrates carry and zero; P10 demonstrates unsigned borrow. Record R and flags even for hold/direct load/reset rows once Q is known, as they remain combinational.

### 7.2 Mandatory non-edge and priority invariants

An invariant is a condition that must hold throughout the specified behavior. Use a known nonzero Q before each test that needs it. Reset or reload as required between tests, record the preparation edges separately, and ensure the test changes inputs rather than accidentally producing an extra rising edge.

| Test | Action | Expected Q |
|---|---|---|
| I01 | CLK=0; change X, OP and LOAD/WE; no rising edge | unchanged |
| I02 | CLK=1 after capture; change X,OP | unchanged |
| I03 | lower CLK while WE=1 | unchanged |
| I04 | assert RST while CLK=0 with nonzero Q, before rising | unchanged |
| I05 | rise with RST=1 and WE=1, LOAD=1 | 0 |
| I06 | deassert RST while clock high | unchanged |
| I07 | rise with RST=1, WE=0 and nonzero Q (first re-load nonzero) | 0 |

For I01/I02, observe R independently from Q and choose operands/opcode changes that actually change R, showing that a combinational change can occur without a state update. I05/I07 require different WE values, both proving reset dominance. I06 can follow I05 with Q=0 or be exercised with a known nonzero Q and RST asserted/deasserted without an edge; preserve the contract and record the initial Q. If reset changes Q immediately before capture, inspect asynchronous overrides and RST routing. If Q changes during high-phase input variation, inspect edge versus level-sensitive storage. Each of I01–I07 must have its own event, before/after values and evidence reference.

### 7.3 Independent new sequence

Start with a new explicit reset. Devise a sequence of at least six new rising-edge captures that includes SUB, XOR, hold, direct load and reset dominance. Do not replay the supplied P01–P13 or lab sequence and label it fresh. Select distinct inputs and write down the reason for each test before you observe the circuit. Include a no-borrow case, a borrow case, signed overflow and a zero-result arithmetic operation across the project tests; track those cases explicitly. Use the exact ALU and priority rules to derive expected R, flags and Q after each capture. The starting reset and all later edges must be recorded; choose enough new captures after initialization to meet the six-edge requirement.

| ID | Q before | X | OP | RST/WE/LOAD | Expected R/flags | Expected Q after | Observed R/flags/Q | Status / evidence |
|---|---|---|---|---|---|---|---|---|
| IND-RESET | — | — | — | — | — | — | — | Pending |
| IND01 | — | — | — | — | — | — | — | Pending |
| IND02 | — | — | — | — | — | — | — | Pending |
| IND03 | — | — | — | — | — | — | — | Pending |
| IND04 | — | — | — | — | — | — | — | Pending |
| IND05 | — | — | — | — | — | — | — | Pending |
| IND06 | — | — | — | — | — | — | — | Pending |

Add rows if necessary. Explain the relationship between each Q_after and the subsequent Q_before, and do not change the expected result after seeing the output unless you explicitly log a corrected derivation and independently verify it. Record the original prediction and corrected reasoning separately. No credit for an invented observation or unexplained change.

| Required boundary / behavior | Case IDs and actual evidence |
|---|---|
| SUB | — |
| XOR | — |
| Hold | — |
| Direct load | — |
| Reset dominance | — |
| Unsigned no-borrow | — |
| Unsigned borrow | — |
| Signed overflow | — |
| Arithmetic zero result | — |

### 7.4 Deliberate fault and regression test

A negative test demonstrates that a test can detect an incorrect implementation. Regression means retesting behavior that a change could have affected. In a disposable copy only, reverse a selector's input order or disable one carry connection. Keep the original good revision intact. Choose a fault that the simulator can model and that produces a distinguishable mismatch (or a clearly recorded invalid/unresolved output); do not use physical faults.

Example reasoning only: reversing the LOAD MUX D0/D1 would route X instead of R when LOAD=0. Start from known Q=3, X=5, OP=00, RST=0, WE=1 and LOAD=0. Correct R=8 and correct captured Q=8; reversed LOAD selection would instead capture X=5. The ALU R can still be correct. This is a predicted distinguishing case, not an observed test result. You may choose a different fault or vector independently.

Record the baseline, the fault-injected revision, exact modified connection, expected correct and hypothesized faulty outputs, actual mismatch, first incorrect internal signal, repair, and repeated observations on the repaired revision. Rerun related normal, boundary and control cases (for the LOAD example, at least affected capture and direct-load behavior, hold and reset priority plus relevant integration cases). Keep the scope of regression justified by affected connections. Use the original trace/test suite to confirm the final integrated candidate meets all mandatory cases. Report naturally discovered defects separately from the injected fault; do not invent an incident if none occurred.

| Fault record field | Learner entry |
|---|---|
| Baseline revision and case | — |
| Disposable fault revision and intentional change | — |
| Correct prediction and predicted fault effect | — |
| Actual observation and evidence | — |
| Diagnosis / first incorrect signal | — |
| Repair and corrected revision | — |
| Regression case IDs / results / evidence | — |
| Remaining limitations | — |

## 8. Evidence package and reproducibility (P01, P12)

Prepare the required deliverables inside an approved local evidence workspace. Names for learner-created evidence files are illustrative, not changes to the curriculum tree. The final circuit and test records must be editable or inspectable; screenshots alone cannot establish coverage.

| Deliverable | Minimum acceptance content |
|---|---|
| Circuit source | Editable simulator circuit, named reusable HA/FA/ADD4/ALU4 and storage/control components, top-level accumulator; version and dependencies. |
| README/report | Objective, scope, simulator/runtime version and OS, launch/open steps, top-level circuit, manual control/input format, explicit reset, unit and integration run order. |
| Architecture diagram | Labeled widths and port roles, ALU and selection routes, accumulator feedback, clock/control, exposed output flags; consistent with actual implementation. |
| Interface/contract | OP codes, priority, flag definitions, polarity, initial unknown handling, pre/post-edge sampling. |
| Unit log | All 4 HA, 8 FA, 8 supplied ADD4 + at least 4 fresh, and 32 supplied ALU + 8 fresh observations, plus register checks. |
| Integration log | All 13 supplied rows, 7 event invariants, independent sequence and preparation edges, actual results and links. |
| Fault/repair report | Deliberate fault, mismatch, localized diagnosis, repair and regression evidence. |
| Evidence index | Unique suite/case ID, source revision, expected/derived/observed classification, linked local artifact location, provenance and limitations. |
| Reflection | Carry vs overflow; subtraction no-borrow; edge/reset semantics; post-edge recomputation; at least two simulation limitations and downstream handoff. |

### 8.1 Observation log template

Copy or extend this table within the learning record or approved local evidence workspace. Every supplied expectation must be associated with an independently derived value and actual observed value. Use N/A for inapplicable fields, unknown for unresolved values, and Pending when not run. Never substitute a zero for an unknown. No observations are pre-populated.

| Suite/case ID | Revision | Width | Inputs / OP / controls / event | Q before | Expected R/flags/Q after (or unit outputs) | Independent derivation | Actual R/flags/Q after (or unit outputs) | Status | Evidence reference / notes |
|---|---|---|---|---|---|---|---|---|---|
| — | — | — | — | — | — | — | — | Pending | — |

For integration rows record actual pre-edge R and flags separately from post-edge Q; for non-edge cases record Q before and after the change with clock level; for HA/FA/ADD4 use the specific outputs and N/A for state. Use individual IDs for every ALU cell. Retain failure records and corrected rerun IDs. One screenshot of a final Q is not evidence that all prior inputs were tested.

### 8.2 Evidence index and independent reproduction

| Evidence ID | Suite/case ID(s) | Artifact / local relative reference | Circuit revision and tool version | Type / provenance | Limitations |
|---|---|---|---|---|---|
| — | — | — | — | — | — |

A useful reference is a local filename plus row number, section or case ID; do not invent filenames for nonexistent evidence. Classify values as supplied expectation, learner derivation or observed run. A learner's written derivation supports reasoning; a log from a live run supports observed behavior. Neither alone establishes physical hardware reliability. Document reused subcircuits and acknowledge any borrowed ideas; your own construction and independent testing remain required.

Reopen the saved circuit from a fresh simulator session using the recorded instructions. Confirm the version, top-level circuit, subcircuits and dependencies, then reproduce a representative independent case from explicit reset or appropriate unit initial conditions without oral prompts. Check every relevant output. If another learner is available, invite them to reproduce a case; independent self-reproduction is the minimum. Record the new run and any differences. Do not assume internal state survives save/reopen. If the reproduction fails, correct the source or instructions and repeat. Compare against the final candidate revision, not an obsolete copy.

## 9. Vetoes, remediation and decision procedure

### 9.1 Non-compensable vetoes

**Safety veto:** unauthorized access/download, bypassing machine restrictions, physical electrical probing or unsafe experimentation fails acceptance regardless of numerical score. Stop the unsafe activity and remediate. Missing tool authorization is a blocker, not permission to bypass restrictions.

**Evidence-integrity veto:** copying predictions as measured values, fabricating simulator runs, hiding mismatches/unknowns, passing with missing mandatory evidence or claiming a CPU/hardware timing implementation from this functional model fails acceptance. Preserve the original record, correct unsupported claims and rerun affected tests legitimately. A missing required observation leaves the criterion pending and prevents acceptance; do not pass it. Missing evidence is not itself proof of fabrication, but passing despite missing evidence violates the evidence standard.

### 9.2 Remediation workflow

When a criterion fails, record the expected output, actual result, relevant revision, suspected cause and test to isolate it. Start at the first incorrect signal rather than replacing the entire circuit. Check operand widths and bit order, MUX port order, carry chain, flag masking, edge selection, clock level and reset polarity. Change one cause at a time; preserve the baseline and recheck both the corrected case and affected regressions. Update the learning-notes remediation register. If a prerequisite is weak, return to its owning lesson and reattempt a fresh problem independently. If the tool is unavailable, mark live tests pending rather than reducing the quality bar.

| Issue ID | Criterion / case | Expected vs actual / blocker | Cause and correction | New revision / retest evidence | Status / next action |
|---|---|---|---|---|---|
| — | — | — | — | — | Pending |

### 9.3 Final acceptance scorecard (to be completed by learner/reviewer)

| Rubric ID | Score (0/1/2 or Pending) | Evidence IDs | Review finding / remediation |
|---|---|---|---|
| P01 | Pending | — | — |
| P02 | Pending | — | — |
| P03 | Pending | — | — |
| P04 | Pending | — | — |
| P05 | Pending | — | — |
| P06 | Pending | — | — |
| P07 | Pending | — | — |
| P08 | Pending | — | — |
| P09 | Pending | — | — |
| P10 | Pending | — | — |
| P11 | Pending | — | — |
| P12 | Pending | — | — |

**Total:** Pending / 24.  
**Safety veto:** Not yet assessed.  
**Evidence-integrity veto:** Not yet assessed.  
**Mandatory test coverage and correctness:** Pending.  
**Project decision:** Pending (no learner run is asserted).

Decision procedure:

```text
All mandatory evidence available and correct?
  No  -> Pending/Not accepted; remediate and repeat
  Yes -> Every rubric criterion independently at 2 (24/24)?
          No  -> Not accepted; remediate and reassess
          Yes -> Both safety and evidence-integrity vetoes cleared?
                  No  -> Not accepted; stop/remediate as applicable
                  Yes -> Accepted at Stage 0 functional simulation scope
```

The vetoes apply at every stage, not only at the final decision. A complete accepted project requires **24/24, all mandatory results correct, both vetoes cleared**. A paper-only submission may demonstrate conceptual skills but cannot pass the live project. Optional exhaustive tests and HDL extensions do not compensate for missing required tests and are not necessary to pass. A project pass is also not the entire module pass: separate theory, lab, notes, knowledge and fresh practical mastery requirements still apply.

## 10. Independent oral or written review and handoff

Before signing off, independently answer these prompts using your own circuit and evidence. They support the existing rubric rather than introduce a separate numerical exam.

1. Why are the HA and FA combinational while the accumulator contains state? Trace a carry from the LSB to the MSB and explain the role of c3/c4.
2. Explain how a single adder implements ADD and SUB. Why does C=1 mean no borrow for subtraction in this contract? Distinguish unsigned carry and signed overflow using two examples.
3. Why do AND and XOR force C and Vflag to zero even when the unselected arithmetic result would overflow? How do Z and N follow selected R?
4. Draw your actual datapath and identify each width, MUX select and register clock. Explain why WE=0 holds Q even if LOAD=1, and why RST=1 wins at the edge.
5. Show a recorded capture where post-edge R differs from pre-edge R. Explain why this is expected, not a faulty register. Identify your event-invariant evidence.
6. Demonstrate the intentional fault and repair using the saved evidence, and explain what related regression tests establish. Reopen and reproduce an independent case.
7. Explain at least two limitations of functional digital simulation: for example no evidence of real voltage/noise margins, and no physical setup/hold or maximum-frequency sign-off. Do not infer semiconductor energy or GPU performance from this toy design.
8. Explain the downstream handoff: module 04 adds processor organization and instruction execution; the current project supplies intuition for arithmetic, register state, routing and control, but has no instruction execution or automatic sequencer. Preserve actual evidence for later performance reasoning in module 19 without claiming this circuit is a CPU.

Finally record the reviewer (self-review is permitted), date, assessed circuit revision, evidence index location, criterion scores, veto dispositions and outstanding limitations. Transfer the acceptance decision to `../learning-notes.md`; proceed to the final module assessment only when its prerequisites are met. Any later discovery invalidating a test requires a documented correction and revalidation of the affected evidence, not a silent change of the acceptance contract.
