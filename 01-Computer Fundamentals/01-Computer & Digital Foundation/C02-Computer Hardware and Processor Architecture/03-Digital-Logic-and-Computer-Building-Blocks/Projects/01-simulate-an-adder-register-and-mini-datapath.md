# Four-bit Configurable Accumulator with Gate-built Arithmetic and Explicit Clocked Control

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C02-Computer Hardware and Processor Architecture/`  
**Module:** `03-Digital-Logic-and-Computer-Building-Blocks/`  
**File:** `Projects/01-simulate-an-adder-register-and-mini-datapath.md`  
**Version:** 1.0 | **Level:** Stage 0 | **Type:** Independent assessed engineering implementation

## 1. Project mission and admission

Your task is to develop a small configurable digital system that receives a four-bit external operand X, calculates an arithmetic or logical candidate from the current accumulator Q and X, and commits a value only when the controls and rising clock edge authorize it. The engineering challenge is not simply making a result appear on screen. It is producing a circuit whose interfaces are explicit, whose arithmetic is explainable, whose state updates are predictable, and whose behavior can be reproduced from saved source and test evidence.

An accumulator is a register with a feedback path that permits its stored value to become an operand in a later operation. This provides a bridge from individual logic blocks to computer organization. It is not a CPU: there is no program counter, instruction memory, instruction decoder, automatic controller, address bus or instruction execution engine. The clock does not select the operation; the manually supplied opcode selects the ALU function. This is an educational functional simulation, not a physical hardware design, timing sign-off or production implementation.

Read [project orientation](README.md) and [project acceptance criteria](project-acceptance-criteria.md) before starting. The acceptance document is binding; this implementation guide explains how to satisfy it. Use [learning notes](../learning-notes.md) and [practice questions](../practice-questions.md) to remediate gaps. The final module review follows this project.

### Admission checklist (complete independently)

- [ ] Module 02 fixed-width binary, hexadecimal, signed two's complement and overflow understanding established.
- [ ] All twelve theoretical lesson gates completed at score 2; fresh formative retries corrected.
- [ ] [Guided four-bit ADD/XOR lab](../Labs/01-simulate-an-adder-register-and-mini-datapath-guided-lab.md) complete, with editable source and observed evidence.
- [ ] [Independent three-bit lab](../Labs/02-independent-practice-and-evidence.md) complete, including counter/FSM, fault isolation and reproduction.
- [ ] Read the [lab environment rules](../Labs/README.md), project orientation and all twelve acceptance criteria.
- [ ] Authorized local simulator available; version and component semantics verified; manual clock and synthetic data only.

If any prerequisite is missing, record it as a blocking gap, return to the relevant lesson or lab, and obtain the missing evidence before declaring project admission. Paper derivation is valuable but cannot replace live simulation. A separate counter or FSM is not required inside the assessed accumulator. The guided four-bit two-mode design and independent three-bit design are prior practice, not substitutes for the four-operation ALU4.

### Learning outcomes

By completion you can specify a digital system, reuse verified circuits, construct and test a four-operation ALU, implement synchronous control priority, distinguish candidate outputs from committed state, reason about signed and unsigned arithmetic, detect and repair a controlled defect, and communicate reproducible results. A reviewer should be able to follow your source, test sequence and evidence without relying on an oral explanation. You must also be able to explain the design yourself, not merely present a working circuit.

## 2. Safe workspace and repeatable simulator preflight

Use Logisim-evolution or an approved equivalent graphical simulator. Install only from an authorized provenance using the approved installation method. Use a user-owned local sandbox. No administrative privileges, bypass of machine restrictions, paid resources, cloud infrastructure, physical wiring, electrical probing, FPGA, HDL or programming is required. Do not import unknown circuit files or execute untrusted scripts. If access is unavailable, record `Blocked — live simulation pending`, complete paper design only and arrange approved access before claiming acceptance.

Record the actual operating system, tool/version and runtime if applicable, installation provenance, local non-identifying workspace reference, revision naming convention and date. Use binary or hexadecimal numeric displays rather than wire colors. Menu labels and component orientations differ across versions; consult installed component help. Verify pins by names and properties, not screen position. Use one manual one-bit CLK input. Disable automatic ticking; enable propagation and allow values to settle before recording. A tick is not necessarily a full clock period. Do not rely on simulator initialization defaults.

| Preflight check | How to demonstrate | Evidence / status |
|---|---|---|
| Tool and sandbox | Open an authorized fresh local circuit and save/reopen it | Pending |
| One-bit input | Toggle 0 and 1 and read numeric probe | Pending |
| Four-bit data | Test `1001` and `0010`; split and rejoin with explicit bit mapping | Pending |
| MUX selector | Verify D0 and D1 (and D2/D3 for 4:1) with distinct values | Pending |
| Storage primitive | Verify rising capture, high-phase hold, falling hold | Pending |
| Native enable and override | Confirm documented active/inactive values and wire them explicitly | Pending |
| Manual clock | Set low, raise once, lower once; inspect actual level | Pending |

No required control or input pin may float. Never connect two independently driven outputs to one net. Fan-out (one driver to several inputs) is permitted. Treat width mismatches and unresolved states as defects to investigate, not as zeros. Stop if the tool or access is not authorized.

Example learner evidence layout (not additions to the curriculum tree):

```text
assessed-accumulator-evidence/
    circuit/accumulator-r01.circ
    report.md
    architecture.md
    unit-tests.md
    integration-tests.md
    fault-and-regression.md
    evidence-index.md
    reflection.md
```

The names are illustrative. Use actual filenames and revisions, not invented evidence references. Keep earlier lab source intact and work on copies; save the final candidate separately from intentional fault copies. Avoid personal identifiers, credentials and unrelated data in screenshots or paths. No observed values are supplied by this document.

## 3. Phase 1 — Specification and test-first design

### 3.1 Write a one-page project charter

Before drawing gates, write your own specification. State the purpose, included/excluded features, source revisions, interfaces, signed/unsigned conventions, initialization, clock event, control priority, failure handling and verification strategy. Draw the architecture yourself with explicit port names and widths, arrows for data paths, dashed or labeled control paths and the storage boundary. Reserve four fresh ADD4 inputs, two fresh ALU operand pairs and an independent integration sequence for your own derivation. Do not use a supplied answer as your independent proof.

| Charter field | Learner entry |
|---|---|
| Objective and boundaries | — |
| Environment, revision and provenance | — |
| Port names, widths, polarity | — |
| ALU operation and flag conventions | — |
| Initialization and state-update rule | — |
| Test suites and expected evidence | — |
| Known risks and mitigation | — |

### 3.2 Interface and notation

Four-bit patterns run from `0000` through `1111` (hex 0–F). MSB is bit 3 on the left, LSB is bit 0 on the right. Unsigned range 0–15; signed range −8..7. If the unsigned integer u is at least 8, its signed interpretation is u−16; otherwise it is u. `¬`, `∧`, `∨`, `⊕` are NOT, AND, OR, XOR. Arithmetic plus is ordinary addition; `mod 16` means a remainder in 0–15. c3 is the carry into bit 3, c4 is final carry. `Vflag` means overflow rather than voltage. `any` means either legal Boolean value, not an unresolved signal.

| Component | Inputs (widths) | Outputs (widths) |
|---|---|---|
| HA | A,B (1 each) | S,C (1 each) |
| FA | A,B,Cin (1 each) | S,Cout (1 each) |
| ADD4 | A,B (4 each), Cin (1) | SUM (4), c3,c4 (1 each) |
| ALU4 | A,B (4 each), OP (2) | R (4), C,Vflag,Z,N (1 each) |
| REG4 | IN (4), E,RST,CLK (1 each) | Q (4) |
| Accumulator | X (4), OP (2), RST,WE,LOAD,CLK (1 each) | Q,R (4 each), C,Vflag,Z,N (1 each) |

Inputs use positive logic. RST is active-high synchronous reset; WE is write enable; LOAD selects the external input rather than the computed result. CLK rising (0→1) is the only capture event. OP controls the ALU independently of whether the register writes. Q is the stored value; R and all flags are purely combinational and not stored. Do not treat a displayed initial 0 as proof of initialization. Establish known state through a reset edge.

### 3.3 ALU4 functional contract

| OP | Function | R | C | Vflag |
|---|---|---|---|---|
| 00 | ADD | (A+B) mod 16 | c4, unsigned carry | c3 ⊕ c4 |
| 01 | SUB | (A−B) mod 16 | c4, unsigned no-borrow | c3 ⊕ c4 |
| 10 | AND | A ∧ B bit by bit | 0 | 0 |
| 11 | XOR | A ⊕ B bit by bit | 0 | 0 |

Z=1 exactly when the selected R is `0000`; N=R3 (sign-bit indicator, not a general test for signed overflow). SUB C=1 means no unsigned borrow; C=0 means borrow. This convention is local to the project, not universal across processor instruction sets. Logic modes explicitly mask C and Vflag to zero, even if the unselected arithmetic result has a nonzero carry or overflow. Compute the logic results bit by bit, not arithmetic truthiness.

### 3.4 Datapath and control contract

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

The drawing is a functional port map, not an electrical schematic. The register at the bottom represents bare positive-edge storage in this drawing. LOAD MUX D0=R, D1=X; WE MUX D0=Q, D1=L; RST MUX D0=W, D1=`0000`. OP connects to ALU4; CLK connects to storage only. Use **one** of two equivalent architectures: the explicit three-MUX route shown above, or the LOAD MUX followed by your verified REG4 wrapper (which already contains WE/E and RST MUXes). The wrapper route is the recommended implementation in this guide. Do not duplicate control logic. Verify the native register enable is active and asynchronous clear/preset inactive as documented; do not use an asynchronous clear to implement synchronous reset.

| RST | WE | LOAD | Captured value at rising edge |
|---|---|---|---|
| 1 | any | any | 0000 |
| 0 | 0 | any | Q (hold) |
| 0 | 1 | 1 | X (direct load) |
| 0 | 1 | 0 | R (ALU result) |

The candidate for capture is selected by `L = X if LOAD=1 else R`, `W = L if WE=1 else Q`, `D = 0000 if RST=1 else W`. At a rising edge Q becomes D as evaluated just before the edge; otherwise Q holds. The register breaks the feedback loop; there is no uncontrolled combinational loop. Do not gate the clock using AND. Reset takes priority even if WE=0; a direct load is ignored when WE=0. Flags can change even when Q holds. This is why you need both a state probe and combinational result probes.

### 3.5 Test-first arithmetic oracle

Before using the circuit, calculate the expected result with a method independent of the gate network. For ADD calculate the exact unsigned total t=A+B, R=t mod 16, C=1 when t≥16. For SUB calculate exact unsigned difference t=A−B, R=t mod 16, C=1 when A≥B. For both, calculate the exact signed result from signed(A), signed(B) and set Vflag=1 when outside −8..7. For logical modes use bitwise operations and zero arithmetic flags. For all modes derive Z,N from R. Record each prediction and explain the distinguishing property of each fresh vector.

Worked prediction: A=`1000` (unsigned 8, signed −8), B=`0001` (1), SUB. Unsigned 8−1=7, no borrow, C=1. Signed −8−1=−9 is outside range so Vflag=1. Stored R=`0111`, Z=0,N=0. N=0 does not negate overflow. In gate form B'=1110, c0=1, total 8+14+1=23, lower four bits 7, c4=1. Carry into bit 3 is 0, giving Vflag=1. The two methods agree. You should reproduce this reasoning with a new operand pair.

### 3.6 Revision and traceability plan

| Reused component | Lab revision / evidence | Project revision | Changes / revalidation |
|---|---|---|---|
| HA | — | — | Pending |
| FA | — | — | Pending |
| ADD4 | — | — | Pending |
| REG4 | — | — | Pending |

Retain your verified learner-owned components; rebuild only when necessary. If you alter a port, width or internal connection, create a new revision and rerun its tests and affected dependent tests. Borrowed ideas may be acknowledged; do not submit someone else's complete circuit. The charter checkpoint is reached only when you independently explain the interface, arithmetic conventions, diagram, initial state and all controls. Map this to Rubric/P01 and Rubric/P02.

## 4. Phase 2 — Construct and revalidate arithmetic units

### 4.1 Half adder (HA)

Open your reusable HA. Confirm that two one-bit inputs each fan out to an XOR and AND. Connect XOR output to S and AND output to C. If starting from your saved subcircuit, inspect it and verify that neither output is produced by a built-in arithmetic block. The identities are `S=A⊕B`, `C=A∧B` and the ordinary integer equation `A+B=S+2C`. In a sum of 1+1 the two-bit binary representation is 10, so S=0,C=1. Run each row with manual inputs; fill observed fields only after settlement. Compare against your independent arithmetic, then save the revision and evidence.

| ID | A | B | Expected S | Expected C | Observed S | Observed C | Status |
|---|---|---|---|---|---|---|---|
| H01 | 0 | 0 | 0 | 0 | — | — | Pending |
| H02 | 0 | 1 | 1 | 0 | — | — | Pending |
| H03 | 1 | 0 | 1 | 0 | — | — | Pending |
| H04 | 1 | 1 | 0 | 1 | — | — | Pending |

### 4.2 Full adder (FA)

Verify your two HA blocks plus OR construction. HA1 inputs A,B output P,G. HA2 inputs P,Cin output S,H. OR G,H produces Cout. Keep each branch labeled; no accidental connection of the two carry drivers. The Boolean form is `P=A⊕B`, `G=A∧B`, `S=P⊕Cin`, `Cout=G∨(P∧Cin)`. Arithmetic gives `A+B+Cin=S+2Cout`. For 1,0,1, P=1,G=0,H=1,S=0,Cout=1, confirming 2=0+2. Run all eight rows, retain actual outputs and explain both functions.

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

### 4.3 Four-bit ripple-carry adder (ADD4)

The four FA stages are indexed 0 through 3. Split A and B by bit number; connect Ai,Bi to FAi. Connect external Cin to FA0; each FA Cout goes to the next FA Cin. Join S0..S3 into SUM using correct splitter mapping. Expose c3 (FA2 Cout) and c4 (FA3 Cout) as one-bit outputs. Optionally probe c1,c2 for diagnosis. Do not substitute the simulator's adder component as the computation core. A separate built-in reference can supplement, not replace, independent arithmetic. Confirm split/join by using one-hot test patterns.

```text
Cin=c0 -> FA0 -> c1 -> FA1 -> c2 -> FA2 -> c3 -> FA3 -> c4
          A0,B0        A1,B1        A2,B2        A3,B3
           S0           S1           S2           S3
SUM[3:0] = S3 S2 S1 S0; Vflag for addition = c3 XOR c4
```

For ADD4 with Cin=1, include Cin in both the unsigned and signed exact total. This makes the independent arithmetic check valid for carry-in tests. Example A=F, B=0, Cin=1: unsigned 15+0+1=16, SUM=0,C=1; signed −1+0+1=0,Vflag=0. All four carry-outs are 1. The carry goes from low-order bits toward high-order bits; do not reverse the sequence just because the MSB is displayed at the left.

Run all eight original guided vectors on the assessed revision. Expected values are hexadecimal, flags binary. Compare c4 and `c3⊕c4` as C and Vflag. Record actual outputs and carry-chain evidence for at least one trace.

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

Choose at least four new distinct (A,B,Cin) combinations not in the supplied eight, including Cin=1. Use boundary cases and identify which wiring or arithmetic misunderstanding each detects. These cases remain unfilled so you can derive them independently.

| ID | A | B | Cin | Expected SUM/C/Vflag | Actual SUM/C/Vflag | Evidence/status |
|---|---|---|---|---|---|---|
| A-F01 | — | — | — | — | — | Pending |
| A-F02 | — | — | — | — | — | Pending |
| A-F03 | — | — | — | — | — | Pending |
| A-F04 | — | — | — | — | — | Pending |

Carry-trace worksheet (duplicate for each new trace):

| i | Ai | Bi | ci | Expected Si | Expected c(i+1) | Observed Si / c(i+1) |
|---|---|---|---|---|---|---|
| 0 | — | — | — | — | — | — |
| 1 | — | — | — | — | — | — |
| 2 | — | — | — | — | — | — |
| 3 | — | — | — | — | — | — |

Checkpoint: all 4 HA and 8 FA rows plus 12 or more ADD4 cases observed and matched, all required source structure inspected, and carry/overflow reasoning independently explained. Record Rubric/P03 and Rubric/P04 evidence; do not integrate an unverified adder.

### 4.4 Build the complete combinational ALU4

Create a reusable circuit ALU4, initially in isolation, with ports from Section 3.2. Use a two-bit OP input, split into OP1,OP0. Create a single-bit `sub = ¬OP1 ∧ OP0`. This is 1 only for opcode 01. For each bit of B construct `Bprime_i=B_i⊕sub` (four separate XOR gates or a configured bitwise XOR with a replicated four-bit sub mask). Route Bprime to ADD4.B, A to ADD4.A, sub to ADD4.Cin. This implements A+B when sub=0 and A+¬B+1 when sub=1. Do not connect a single bit directly to a four-bit port. A common control can fan out to four one-bit XOR inputs.

In parallel construct a four-bit AND path and a four-bit XOR path from the original A and B (not Bprime). Use correctly configured four-bit gates or four individual gates and join outputs. Connect SUM to both D0 and D1 of a 4:1 MUX; AND4 to D2; XOR4 to D3. Set selector width 2, data width 4, connect OP and explicitly configure/tie enable if present. Verify port numbering with distinct values. Output is R. Compute `C=c4∧¬OP1`, `Vflag=(c3⊕c4)∧¬OP1`. Use a four-input OR of R bits followed by NOT for Z; split R to get R3 for N. Verify actual outputs, not just hidden probes. The arithmetic core may still compute while logic is selected; that is expected.

```text
OP1, OP0 -> sub = NOT(OP1) AND OP0
A --------------------------> ADD4.A
B[i] XOR sub -> Bprime[i] --> ADD4.B
sub ------------------------> ADD4.Cin
ADD4.SUM -------------------> result MUX D0 and D1
A,B -> bitwise AND4 --------> result MUX D2
A,B -> bitwise XOR4 --------> result MUX D3
OP -------------------------> result MUX selector
result MUX.Y --------------> R -> zero detector and R3
ADD4.c4 AND NOT(OP1) -------> C
(ADD4.c3 XOR ADD4.c4) AND NOT(OP1) -> Vflag
```

| OP | sub | Arithmetic mask | MUX input | Selected result |
|---|---|---|---|---|
| 00 | 0 | 1 | D0 | A+B mod 16 |
| 01 | 1 | 1 | D1 | A−B mod 16 |
| 10 | 0 | 0 | D2 | A AND B |
| 11 | 0 | 0 | D3 | A XOR B |

Check each intermediate signal in isolation. For A=3,B=5, the four outputs are 8,E,1,6 respectively, so this pair can distinguish every MUX selection. For A=8,B=8, the internal unselected addition produces carry=1 and overflow=1; AND and XOR visible C,Vflag must still be zero. Change OP with stable operands and no clock. Verify R and flags settle without storage. If an output changes only on an edge, inspect for an unintended register or feedback path. If SUB looks like ADD, probe sub, Bprime, c0 and MUX D1. If flags are incorrect only on AND/XOR, inspect the mask. If zero/sign flags reflect a nonselected result, reroute the detector to selected R.

### 4.5 Required ALU4 unit tests (32 supplied + at least 8 fresh)

Predict all five outputs separately before reading the supplied oracle. Use the eight required pairs, each across all four opcodes. Each compact cell represents one test, not a single aggregate pass. Log `R/C/Vflag/Z/N` exactly in that order. R is hexadecimal and the flags are binary. The following is an expected-value reference only.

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

Choose two additional distinct operand pairs not in the eight supplied. For each pair predict all four modes using independent arithmetic and bitwise reasoning. Run all eight and compare all five outputs. Do not select only easy zero cases. Use cases that distinguish arithmetic carry from overflow and examine no-borrow. The required count is 40 actual ALU vectors; optional full 1,024-vector coverage is an extension, not an acceptance prerequisite. If you use a test-vector facility, verify syntax and sequential semantics in the installed version; do not claim tests ran merely because you created a vector file. No programming needed.

| ID | A | B | OP | Expected R/C/Vflag/Z/N | Actual R/C/Vflag/Z/N | Evidence/status |
|---|---|---|---|---|---|---|
| ALU-F01 | — | — | 00 | — | — | Pending |
| ALU-F02 | — | — | 01 | — | — | Pending |
| ALU-F03 | — | — | 10 | — | — | Pending |
| ALU-F04 | — | — | 11 | — | — | Pending |
| ALU-F05 | — | — | 00 | — | — | Pending |
| ALU-F06 | — | — | 01 | — | — | Pending |
| ALU-F07 | — | — | 10 | — | — | Pending |
| ALU-F08 | — | — | 11 | — | — | Pending |

Checkpoint: ALU4 has no clock, all 40 or more vectors match the independently derived values, every opcode selects the correct path, C/Vflag masking is visibly verified, and Z/N are derived from selected R. Record Rubric/P05–P07 evidence. Explain how sharing the ripple adder saves duplicated logic but introduces conditional inversion and selection delay; no timing measurements are claimed.

## 5. Phase 3 — Storage and integration

### 5.1 Revalidate REG4 in isolation

Use the previously verified REG4 wrapper. If starting from a bare storage primitive, create a 4-bit positive-edge register with explicit MUX selection. E MUX D0=Q, D1=IN; RST MUX D0=E MUX output, D1=0000. Connect final MUX to storage D, CLK to clock only. Configure native trigger for rising edge, native enable active and asynchronous reset/preset inactive, according to actual help. If using four DFFs, connect all four to the same clock and define every override. Do not mix native asynchronous reset with the synchronous reset contract. The reset MUX controls D, not Q directly.

When RST=1 at a rising edge, Q becomes zero; when RST=0 and E=1, Q captures IN; otherwise holds. Between rising edges Q stays unchanged after earlier propagation settles. Test reset with E=0 and E=1. A simultaneous reset and load must clear, not capture data. Do not merely observe final zero; start from a nonzero state to detect an unintended immediate reset.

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

REG01 initializes from unspecified state. In REG02 and REG08 record the lowered clock and changes separately, proving no premature update. Record every intervening falling edge. For REG08, verify Q remains 9 while reset is asserted with clock low; REG09 clears Q. Complete actual observations in your event log. If a native asynchronous clear fires, tie it inactive and use only explicit data MUX logic. If a high-phase input change alters Q, verify trigger is edge-sensitive rather than a latch; check manual clock level.

### 5.2 Integrate the assessed accumulator

Create the top-level circuit (choose a clear name such as `P_TOP`). Use the verified ALU4 and REG4 wrapper as instances. Expose input pins X[3:0], OP[1:0], RST,WE,LOAD,CLK and outputs Q[3:0], R[3:0], C,Vflag,Z,N. Connect each signal in the following list, checking width and direction before proceeding.

| Source | Destination | Width |
|---|---|---:|
| REG4.Q | ALU4.A and top-level Q output | 4 |
| X | ALU4.B and LOAD MUX D1 | 4 |
| OP | ALU4.OP | 2 |
| ALU4.R | LOAD MUX D0 and top-level R output | 4 |
| LOAD | LOAD MUX select | 1 |
| LOAD MUX.Y | REG4.IN | 4 |
| WE | REG4.E | 1 |
| RST | REG4.RST | 1 |
| CLK | REG4.CLK | 1 |
| ALU4.C,Vflag,Z,N | Corresponding top-level output probes | 1 each |

Probe L and internal candidate D if useful; keep them optional top-level outputs. Verify the wrapper already implements both enable and reset. If using bare storage instead, connect the explicit three MUXes per Section 3.4; do not use both implementations in series. No clock connection to ALU or MUXes; no separate clock domain. Record which topology is chosen in the charter and draw your actual circuit. Ensure no required control pin is undriven. Verify Q feedback branches reach both the ALU A input and the hold path, not the ALU B input.

### 5.3 Bring-up and first integration reasoning

Start with CLK low. Set RST=1 and controls to known values, raise once and wait; verify Q=0. Lower and deassert RST, then test direct load with WE=1, LOAD=1 and nonzero X. Confirm Q holds until rising edge. Next set WE=0 and a different X; confirm hold even with LOAD=1. Only after load and hold work, test ALU capture with WE=1 and LOAD=0. These bring-up cases supplement the prescribed sequence, not replace it.

For example, Q=3, X=5, OP=00, RST=0, WE=1, LOAD=0: pre-edge R=8,C=0,Vflag=1,Z=0,N=1. At the edge capture 8. With X and OP held, R becomes D (13) after feedback settles, because 8+5=13. That post-edge R is not the value captured at the previous edge. On the next rising edge with WE still enabled, another operation could occur, so manually lower the clock and configure each new row. The register does not update again merely because R recomputes. Distinguish pre-edge R/flags from Q_after and optional post-edge R/flags in your log.

Checkpoint: REG4 trace complete, explicit reset/enable routing verified, top-level wiring inspected, direct load/hold tested, and saved source reopened. Map to Rubric/P08 and P09. Do not proceed if any control causes unintended storage changes.

## 6. Phase 4 — Integrated functional verification

### 6.1 Repeatable per-row procedure

1. Open the candidate revision and select top-level accumulator. Confirm all dependencies, configured ports, numeric display, automatic ticks off and propagation enabled.
2. For the first reset row, treat the initial pre-edge values as unspecified; if the tool displays a value, record it separately without assuming it is contract-guaranteed. For subsequent rows use the actual preceding settled Q.
3. With CLK low, enter X, OP, RST, WE and LOAD. Wait for settled outputs. Record Q_before, R_before, C/Vflag/Z/N_before, control values and clock level. Compare to your independently written expectation. Keep R_before even when hold, reset or direct load makes it irrelevant to the chosen D.
4. Raise CLK exactly once. Wait for settlement, record Q_after and optional R_after separately. Check the selected value against the priority rule.
5. Lower CLK, verify Q remains the captured value. Record falling-edge hold. Do not silently reset between rows; the prior Q_after becomes the next Q_before.
6. If any value differs, preserve the original observation and predicted value. Diagnose the first incorrect signal; correct the circuit or separately correct the reasoning, and rerun affected cases on the new revision. Never edit a failed observation into a pass.

### 6.2 Original prescribed integration trace

X, Q and R are hex; OP is two-bit binary. C,Vflag,Z,N are pre-edge flags. All values below are predictions. In P01 the unknown pre-edge entries are intentionally not compared; the reset edge must establish Q=0. Use `Integration/P01` etc. in the log to distinguish these case IDs from `Rubric/P01` etc.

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

Check the contrast between P03 and P04: P03 adds 7+1 to produce 8 with signed overflow, P04 subtracts 1 from pattern 8 to produce 7 with signed overflow and no borrow. P05 has WE=0 so Q stays 7 even though LOAD=1. P08 captures F, not R=9. P09 wraps F+1 to zero with carry=1 and no signed overflow. P10 computes 0−1=F with unsigned borrow. P12 reset wins despite simultaneous write and load; R=5 before the edge but Q becomes zero. Explain the transitions in your own words; the supplied key is not your independent derivation.

### 6.3 Non-edge and reset/priority invariants

Run all seven original checks. Begin from known nonzero Q wherever necessary to make a reset or unwanted write visible. Record preparation loads, reset and falling edges as actual events. For I01 and I02 observe ALU outputs before/after the deliberate input changes; they may change without changing Q. Keep CLK at the specified level. For I07 reload a nonzero state before asserting reset with WE=0. Do not collapse several actions into a single unlabeled screenshot.

| Test | Action | Expected Q |
|---|---|---|
| I01 | CLK=0; change X, OP and LOAD/WE; no rising edge | unchanged |
| I02 | CLK=1 after capture; change X,OP | unchanged |
| I03 | lower CLK while WE=1 | unchanged |
| I04 | assert RST while CLK=0 with nonzero Q, before rising | unchanged |
| I05 | rise with RST=1 and WE=1, LOAD=1 | 0 |
| I06 | deassert RST while clock high | unchanged |
| I07 | rise with RST=1, WE=0 and nonzero Q (first re-load nonzero) | 0 |

Suggested preparations: direct-load a nonzero value with RST=0, WE=1, LOAD=1. For I01 use distinct X and OP values that produce different R; for I02 change X or OP while CLK is high without a new rising edge. For I03 lower the clock while a write would be authorized on a rising edge. I04 asserts RST while CLK=0 with Q nonzero and must not clear immediately; I05 raises with RST=1 and WE=LOAD=1 and must clear. I06 deasserts reset while CLK is high and must not load. For I07 verify reset override even with WE=0. These are individual event checks, not seven additional rising-edge captures.

### 6.4 Independent sequence (at least six new captures after a new reset)

Plan a fresh sequence from explicit reset that exercises SUB, XOR, hold, direct load and reset dominance. Choose inputs independently rather than repeating P01–P13 or the lab trace. Include both unsigned borrow and no-borrow, signed overflow and arithmetic zero result across the project tests; index the cases that demonstrate each. Write your expectations before running. Include at least six new rising edges after initialization; preparation edges must also be recorded. Use extra rows if necessary. Keep controls stable around capture and test falling-edge holds. Do not use a worked example as your independent sequence.

| ID | Q before | X | OP | RST/WE/LOAD | Expected R/flags | Expected Q after | Observed R/flags/Q | Evidence/status |
|---|---|---|---|---|---|---|---|---|
| IND-RESET | — | — | — | — | — | — | — | Pending |
| IND01 | — | — | — | — | — | — | — | Pending |
| IND02 | — | — | — | — | — | — | — | Pending |
| IND03 | — | — | — | — | — | — | — | Pending |
| IND04 | — | — | — | — | — | — | — | Pending |
| IND05 | — | — | — | — | — | — | — | Pending |
| IND06 | — | — | — | — | — | — | — | Pending |

| Required coverage | Case IDs / evidence |
|---|---|
| SUB and XOR captures | — |
| Hold with contrasting candidate | — |
| Direct load with contrasting candidate | — |
| Reset dominance | — |
| Unsigned borrow and no-borrow | — |
| Signed overflow | — |
| Zero-result arithmetic | — |

You must independently explain why each predicted Q becomes the next row's Q_before. Compare against actual results, not a duplicate of the same circuit. If one test does not discriminate two different potential behaviors, add a test. For example, a direct load with X equal to R cannot distinguish correct LOAD selection from swapped inputs. Select distinct candidate and direct values when verifying routing.

### 6.5 Controlled negative test, localization and repair

Create a disposable copy of a known-good revision; label it explicitly as an intentional fault. Never damage the accepted baseline. Reverse the LOAD MUX D0/D1 inputs or disconnect/misroute a single carry connection within this copy. Predict a discriminating vector independently, run the original correct design first, and then run the faulty copy under identical initialization and controls. A negative test is successful when it detects the intended wrong behavior, not when the defective design passes.

Illustrative reasoning only: if Q=3,X=5, ADD selected, WE=1,LOAD=0,RST=0, correct R=8 and correct capture is 8. A reversed LOAD MUX would select X=5. R could remain correct; the first incorrect value is L. A different fault, a broken carry between bit 1 and bit 2, can be exposed with 3+1, expected 4. Compare against a nearby case 2+1=3 which does not require carry across that boundary. These are hypotheses; no mismatch has been observed until you actually run the faulty copy. Choose your own exposing input or explain why the example discriminates the fault.

Follow the signal chain in order: inputs → sub and Bprime → ADD4 carry stages / logic candidates → selected R → L → W → D → captured Q. Determine the first signal that differs from your independent expectation. Avoid changing unrelated wiring. Repair in a new revision, rerun the exposing case and affected cases (for swapped LOAD include both computed capture and direct load, hold and reset, and relevant integration rows). Then verify the complete required suite on the final candidate. If no mismatch appears, revisit fault setup and vector choice; do not fabricate an observed failure. Document naturally discovered errors separately from intentional experiments.

| Fault record | Learner entry |
|---|---|
| Correct baseline revision / case | — |
| Disposable faulty revision / exact change | — |
| Independent correct and predicted faulty result | — |
| Actual mismatch and evidence | — |
| First incorrect internal signal / diagnosis | — |
| Repair, final revision | — |
| Regression case IDs / expected and observed results | — |
| Reason for regression scope / remaining limitation | — |

### 6.6 Troubleshooting reference

| Symptom | First investigation | Discriminating test |
|---|---|---|
| Wrong SUM only when carry propagates | Inspect FA Cout→next Cin and splitter bit numbers | 3+1 vs 2+1 |
| Correct ADD, incorrect SUB | Check sub, Bprime, Cin and D1 | 0−1; 8−1 |
| Correct R, incorrect C/Vflag in logic modes | Check arithmetic mask | A=B=8, AND and XOR |
| Wrong Z or N with correct R | Detector connected to selected R and bit 3? | XOR identical operands; R=8 |
| ALU works but capture wrong | Probe L, W, D before edge, then Q | LOAD with X≠R; WE=0 with differing D candidates |
| RST causes immediate clear | Native async override or level-sensitive storage | Assert reset with Q nonzero and CLK low |
| Q changes on falling edge | Trigger configuration or unintended extra rising edge | Lower CLK with WE=1 |
| Only final R seems wrong | Check whether comparing post-edge R with pre-edge prediction | Q=3,X=5,ADD capture |
| Unknown or error signal | Port direction, bit widths, undefined pins, competing drivers | Isolate one component, use known inputs |

Work from the first incorrect boundary, not from the final symptom alone. Keep successful unit tests as baselines. If a primitive changes, rerun downstream tests. Use only local authorized simulator features. Checkpoint: all 13 prescribed rows, seven invariants, independent sequence and controlled repair/regression have actual evidence, and every relevant final-revision case passes. Map evidence to Rubric/P09–P11.

## 7. Phase 5 — Documentation, evidence and reproduction

### 7.1 Required submission package

| Evidence | Required content |
|---|---|
| Circuit source | Editable simulator circuit with named reusable subcircuits; version and dependencies |
| README/report | Objective, scope, tool version, startup steps, input interaction, reset, test procedure |
| Architecture diagram | Labeled widths, ALU, MUX routes, accumulator, control/clock and outputs |
| Interface/contract table | OP codes, priority, flag conventions and unknown state handling |
| Unit test log | HA/FA all rows, ADD4 guide cases and fresh tests, 40+ ALU vectors including required 32 |
| Integration log | Provided and independent sequences, non-edge tests, pre-edge flags, actual Q and evidence links |
| Fault and repair note | Injected mismatch, expected/observed, localization, corrected design and regression |
| Evidence index | Case IDs mapped to artifacts; provenance, revision, supplied/derived/observed status, limitations |
| Reflection | Explain carry/overflow, clock edge/reset, post-edge recomputation and two limitations of simulation |

Use the evidence index E04 from the module's learning record for the assessed project, keeping guided E02 and independent E03 evidence distinct. The editable simulator circuit must include the actual gate hierarchy, named ports and subcircuits. A screenshot alone does not allow a reviewer to inspect the logic or reproduce a sequence. Include your own labeled architecture and actual implementation revision; if it differs from the original functional drawing, explain the equivalent topology and why it meets the contract.

### 7.2 Test log and evidence index

Use a separate row for every test and event. In the unit log mark state-related fields N/A; for reset initialization mark unspecified pre-edge values unknown/not compared, and retain any actual display separately. Do not treat unknown as zero. For integration label actual pre-edge result and flags, and actual post-edge Q separately. If testing I01–I07 include actual clock levels and preparation state. Every case needs an independent derivation and actual observation; supplied expectations are a reference, not observed values.

| Case ID | Revision | Width | Inputs / OP / controls / event | Q before | Expected R/flags/Q after or unit outputs | Independent derivation | Actual R/flags/Q after or unit outputs | Status / evidence |
|---|---|---|---|---|---|---|---|---|
| — | — | — | — | — | — | — | — | Pending |

| Evidence ID | Suite/case IDs | Actual local artifact reference | Revision / tool version | Provenance / type | Limitations |
|---|---|---|---|---|---|
| — | — | — | — | — | — |

Keep original predictions, discrepancies and corrected predictions. A failure record should show both wrong actual values and the test configuration. Reuse a common log format but preserve distinct suite names. Use `Integration/P01` versus `Rubric/P01`; do not rename the original IDs. If you revise a component, do not retroactively relabel old observations as the new revision. A complete index contains actual file references rather than placeholders or imagined artifacts. Protect personal information in all images and logs. Clearly identify supplied expectations, learner-derived results, and actual simulator observations.

### 7.3 Reopen and reproduce

Save the final candidate with a revision label and close it. Reopen the saved file in a fresh simulator session; confirm all dependencies, correct top-level circuit, clock setting, active levels and test inputs. Establish known state with reset rather than assuming Q survived reopening. Follow only your report instructions to reproduce a representative independent case, checking all relevant outputs. Record new actual results and evidence. If another learner is available, invite them to reproduce it; independent self-reproduction is the minimum. If a test cannot be reproduced, inspect version, settings, dependencies and revision, correct the report or circuit and repeat. No reproducibility claim from a successful screenshot alone.

Report outline: problem and scope; actual tool/version and setup; source revision and dependencies; block and interface map; reset and input-entry procedure; unit/integration run order; actual results with references; fault experiment and regression; independent reproduction; limitations and lessons learned. Include a brief reflection on carry versus signed overflow, subtraction no-borrow, reset/hold timing, pre/post-edge recomputation, and at least two limitations of functional simulation. Do not claim electrical measurement, propagation-delay sign-off, fabrication readiness, complete processor functionality, exhaustive live coverage unless actually run, or professional certification.

## 8. Mandatory project acceptance

The binding rubric is in [project-acceptance-criteria.md](project-acceptance-criteria.md). The table below preserves its twelve criteria. Score 0 if unable to perform or explain; 1 if dependent on guidance or partial; 2 only for independently correct demonstration and explanation. Pending denotes unattempted/blocked/missing evidence, not a passing score. No averaging away a failure.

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

| Rubric ID | Score (0/1/2 or Pending) | Actual evidence reference | Gap / next action |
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

Safety veto: unauthorized access/download, bypassing restrictions, physical probing or unsafe experimentation prevents acceptance regardless of score. Evidence-integrity veto: fabricated observations, predictions presented as measurements, hidden mismatches or unknowns, missing mandatory evidence represented as complete, or unsupported hardware/CPU claims prevents acceptance. Both vetoes must be cleared. Stop, remediate and demonstrate new evidence. Paper-only work cannot pass the live project. Total is **24/24**, with every criterion independently scoring 2 and all mandatory test results correct. No optional test can replace required coverage.

### Final acceptance checklist (learner completes)

- [ ] All 4 HA and 8 FA rows observed on assessed revision.
- [ ] Eight supplied ADD4 cases and at least four fresh cases including Cin=1 observed; carry chain explained.
- [ ] 32 supplied ALU vectors and eight fresh vectors observed with all five outputs; logic flags masked.
- [ ] REG01–REG09 and intervening falling-edge holds observed; explicit synchronous reset and enable checked.
- [ ] All 13 Integration/P01–P13 rows, I01–I07, and a new reset plus at least six independent captures observed.
- [ ] Borrow/no-borrow, signed overflow, arithmetic zero and all routing modes covered.
- [ ] Actual fault mismatch, diagnosis, repair, regression and final candidate suite documented.
- [ ] Complete editable source, report, architecture, interface, logs, index and reflection delivered.
- [ ] Fresh reopen and representative independent case reproduced; explanation provided.
- [ ] All P01–P12 independently score 2; both vetoes cleared.

Status: **Pending learner execution and review**. Do not mark completed on the basis of this guide. For each gap identify the relevant topic and a fresh test; preserve the failed evidence, repair and retest. Record review date and revision in learning notes. Only after project acceptance proceed to the final module review, which includes fresh knowledge and practical assessment and is distinct from this project.

## 9. Engineering handoff and reflection

This project combines modular interfaces, combinational arithmetic, selection, stored state, test-first reasoning, controlled experiments and reproducibility. These principles transfer to later CPU organization and instruction execution, where hardware control logic selects operations and updates registers rather than a person setting pins. Subsequent modules will address memory, instruction processing, parallelism and performance; this design does not implement those features. Carry the source and evidence forward to module 04 and module 19 as a reference for reasoning about hardware/software boundaries. Keep the counter and FSM as separate independent-lab evidence.

A complete submission answers: What value is computed? Which value is selected? When can the state change? How do you know? What would invalidate your claim? Explain each with one concrete independently derived and actually tested case. Preserve the reviewed final revision; a later modification is a new revision and requires regression. The next scheduled instructional file is `../module-review-and-mastery-check.md`.
