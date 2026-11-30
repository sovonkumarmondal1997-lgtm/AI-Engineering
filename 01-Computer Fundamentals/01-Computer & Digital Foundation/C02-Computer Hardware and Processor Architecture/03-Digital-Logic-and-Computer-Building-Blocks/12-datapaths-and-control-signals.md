# 12 — Datapaths and Control Signals

**Module:** `03-Digital-Logic-and-Computer-Building-Blocks`  
**Level:** Stage 0 — beginner | **Version:** 1.0  
**File:** `12-datapaths-and-control-signals.md`

## 1. Introduction: from individual circuits to a coordinated system

An adder can calculate a sum, a multiplexer can select a value, and a register can remember a word. Individually they solve small problems. Connected through carefully defined interfaces, these blocks become a system capable of repeatedly calculating, choosing and storing results. This lesson brings together the work of lessons 01–11 into a four-bit configurable accumulator. You will learn how to reason about an entire circuit without losing track of the responsibilities of each part.

A **datapath** is the collection of storage, computation and routing components through which data values move. A **control signal** is a signal that determines what a component does: which arithmetic operation it performs, which input it selects, or whether the next clock edge should write a new value. Control and data are both represented by bits. Their difference is their assigned meaning at a particular interface, not a fundamentally different kind of electrical signal.

An **accumulator** is a register used to retain a running result. In this teaching system, the register's current value is one operand of the ALU, and the external input is the other. The circuit can directly load a value, retain it, compute a new value, or reset it. The ALU can compute continuously, but only a rising edge can commit the selected next state. The controls are manually supplied; there is no instruction execution or automatic controller.

Why this matters: complex computing systems are composed of many small modules whose interfaces must agree. Separating the computation path from its control rules makes a design easier to understand, test and diagnose. A wrong output is not necessarily an arithmetic fault; it may be a wrong selector, a width mismatch, a missing capture event or a control-priority error. These distinctions are fundamental preparation for processor architecture and, much later, AI infrastructure engineering.

## 2. Prerequisites, objectives and scope

Complete the theory gates for topics 06–11: routing, fixed-width adders, ALU4, register behavior, clock edges and sequential state. Recall the signal abstraction and Boolean logic from 01–05 and four-bit signed and unsigned representation from module 02. Read the module README, laboratory orientation and project acceptance criteria before attempting graphical construction.

### 2.1 Readiness check (attempt before reading answers)

1. Which input of a two-input MUX is selected when its selector is 1?
2. What is the four-bit result and carry of `1111 + 0001`? Does signed overflow occur?
3. What does OP=`01` select in ALU4? What does its C flag mean?
4. Does a positive-edge register capture D when the clock falls?
5. Can a combinational ALU output change while the register holds Q?
6. How does a synchronous reset differ from a native asynchronous clear?

Key: (1) D1. (2) `0000`, carry 1, signed overflow 0 because −1 + 1 = 0. (3) SUB; C=1 means unsigned no borrow in this design. (4) No. (5) Yes, if external input or operation changes. (6) Synchronous reset is captured at the active edge; asynchronous clear can change storage independently of the edge. Revisit the corresponding lesson for any answer you cannot justify.

| Depth | Learning outcome |
|---|---|
| M | Distinguish datapath, data operands, controls, current state and next-state candidate. |
| M | Specify the exact four-bit accumulator interface and all four ALU operations and flags. |
| M | Derive and draw the three-MUX priority network and explain the feedback path through storage. |
| M | Trace reset, hold, direct load and arithmetic/logic capture; calculate both pre-edge R and post-edge Q. |
| M | Verify control priority, non-edge invariance and arithmetic flag interpretation in the local graphical project. |
| I | Explain datapath/control separation, reuse, critical-path intuition and later processor integration. |
| D | Instruction fetch/decode, PC, CPU instruction set, register files, memory buses, pipelining, HDL, physical timing closure, vector/matrix compute and GPU architecture. |

M = independent mastery, I = introductory recognition, D = deferred. All examples use an ideal settled functional model and explicitly valid binary inputs unless marked unknown. No physical circuit, programming, paid service or cloud infrastructure is required. The project requires live graphical evidence, not just paper predictions.

## 3. The building blocks and exact interface

### 3.1 Data versus control

A four-bit value such as `0101` represents a word. A selector such as LOAD=1 tells a routing component to choose one of two word inputs. An opcode such as `01` tells the ALU to subtract. A clock signal defines when storage may capture data; it is not itself the value to store. Status signals such as Z describe a computed result. In another design, a controller might use status signals to choose its next action, but here they are exposed for observation only.

| Block | Input(s) | Output(s) | State? | Role |
|---|---|---|---|---|
| ALU4 | A,B,OP | R,C,Vflag,Z,N | No | Compute selected result and flags |
| LOAD MUX | R,X,LOAD | L | No | Choose result or external input |
| WE MUX | Q,L,WE | W | No | Choose old state or load candidate |
| RST MUX | W,0000,RST | D | No | Apply reset priority |
| Bare REG4 | D,CLK | Q | Yes | Capture four bits together on rising edge |
| Manual controls | Learner changes pins | OP,LOAD,WE,RST,CLK | External | Specify operation, route and capture event |

The term **bare REG4** in this lesson means storage without additional active external enable or reset selection. It can be made from four positive-edge DFFs or an equivalent configured register primitive. Topic 09 also defines a reusable REG4 *wrapper* with E and RST MUXes; those functions may be reused instead of duplicating the top-level MUXes. See section 7.

### 3.2 Top-level interface contract

| Signal | Direction | Width | Exact meaning |
|---|---|---:|---|
| X[3:0] | input | 4 | External data; ALU operand B; direct load value |
| OP[1:0] | input | 2 | 00 ADD, 01 SUB, 10 AND, 11 XOR |
| RST | input | 1 | Active-high synchronous reset, highest priority |
| WE | input | 1 | Write enable; 0 selects hold unless reset asserted |
| LOAD | input | 1 | 1 selects X, 0 selects ALU result R |
| CLK | input | 1 | Rising edge 0→1 captures candidate D |
| Q[3:0] | output | 4 | Stored accumulator; also ALU operand A |
| R[3:0] | output | 4 | Current combinational ALU result |
| C | output | 1 | ADD carry; SUB no-borrow; 0 in logic modes |
| Vflag | output | 1 | Signed overflow in arithmetic modes; 0 in logic modes |
| Z | output | 1 | 1 exactly when R=0000 |
| N | output | 1 | R3, the most significant result bit |

Internal buses L, W and D are four bits each. The constant `0000` has width four, not one. The carry wires and overflow, zero and sign-bit flags are single bits. They are not connected to the register data input or stored as a flag register. X always denotes the external operand here; write `unknown` for unresolved observations to avoid ambiguity.

Notation: MSB on left, LSB on right; `A[3:0]` is bits 3 through 0. `¬`, `∧`, `∨`, `⊕` are NOT, AND, OR, XOR. `+` is arithmetic addition. `Q_before` is the settled stored value before an event; `Q_after` is the settled stored value after it. `Q_next` is the prescribed capture value at the next rising edge given the stated inputs. The distinction between candidate and actual state is essential. All logic is positive logic unless stated otherwise.

### 3.3 Recap of ALU4

A is continuously wired to Q. B is continuously wired to X. OP selects the result. The four-bit result wraps modulo 16. Signed values are interpreted using two's complement: an unsigned value u represents u if u≤7 and u−16 otherwise. The four-bit signed range is −8 through +7. An operation's four-bit output does not by itself tell you whether a signed or unsigned interpretation was intended.

| OP | Operation | R | C | Vflag |
|---|---|---|---|---|
| 00 | ADD | (Q+X) mod 16 | c4 | c3⊕c4 |
| 01 | SUB | (Q−X) mod 16 | c4 (no borrow) | c3⊕c4 |
| 10 | AND | Q∧X bitwise | 0 | 0 |
| 11 | XOR | Q⊕X bitwise | 0 | 0 |

In each mode Z is 1 if R=0000 and N=R3. For subtraction, the ripple adder receives Bprime_i=X_i⊕sub and c0=sub, where sub=¬OP1∧OP0. Its SUM is used for both arithmetic selections. ADD carry is 1 if the unsigned sum is at least 16; SUB no-borrow is 1 if unsigned Q≥X. Signed overflow is checked by exact signed arithmetic outside −8..7, or by c3⊕c4. Mask both arithmetic flags by ¬OP1. Z and N always refer to the *selected* result, not the unselected adder.

Example: Q=`1000`, X=`0001`, OP=`01`. Unsigned 8−1=7, no borrow, so C=1. Signed −8−1=−9, outside range, so Vflag=1. R=`0111`, Z=0, N=0. Although N=0, overflow occurred. Under OP=`10`, R=`0000`, C=Vflag=0, Z=1, N=0. Do not use a carry or sign flag as a substitute for signed overflow.

## 4. The exact datapath and control priority

### 4.1 Original functional architecture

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

The drawing describes functional wiring, not physical layout or standardized electrical symbols. Every arrow denotes a connection between named ports. Draw the branches of Q separately in the simulator: Q feeds ALU4 A and the hold input of MUX WE. X feeds ALU4 B and the direct-load input of MUX LOAD. An output may drive several inputs, but two independently driven outputs must not be joined. Control pins select routes and clock the storage; they do not form part of the four-bit data bus.

| Component | D0/input A | D1/input B | Selector or clock | Output |
|---|---|---|---|---|
| ALU4 | A=Q | B=X | OP (2 bits) | R and flags |
| MUX LOAD | R | X | LOAD | L |
| MUX WE | Q | L | WE | W |
| MUX RST | W | 0000 | RST | D |
| Bare REG4 | D (data) | — | CLK (rising) | Q |

The return path from Q passes through the register. No combinational cycle exists in the specified path when the register is treated as a storage boundary. It is not a plain wire from D to Q. All combinational functions must settle before capture and the source controls must remain stable around the edge. Topic 10 owns the setup/hold and physical timing discussion.

### 4.2 Derive each MUX function

A 2-to-1 MUX with one-bit selector s and four-bit words U,V has output bit i: `Y_i=(¬s∧U_i)∨(s∧V_i)` for i=0,1,2,3. Apply this independently to each bit. A selector does not add its two inputs, and it does not select only one bit from a four-bit word. It chooses the entire word.

For the first MUX: `L_i=(¬LOAD∧R_i)∨(LOAD∧X_i)`.

For the second MUX: `W_i=(¬WE∧Q_i)∨(WE∧L_i)`.

For the final MUX: `D_i=(¬RST∧W_i)∨(RST∧0)=¬RST∧W_i`.

Substituting gives the combined expression for every bit:

`D_i = ¬RST ∧ ((¬WE ∧ Q_i) ∨ (WE ∧ ((¬LOAD ∧ R_i) ∨ (LOAD ∧ X_i))))`.

The three conditional terms describe mutually exclusive capture paths. When RST=1, D_i=0 independently of the others. When RST=0 and WE=0, the Q term survives and the L term disappears. When RST=0 and WE=1, the selected L term reaches D; LOAD then determines which word becomes L. This is why the final reset MUX has highest priority: it can override the candidate already selected by the earlier stages. The gate-level expression is equivalent to the MUX network but the project uses the explicit routing architecture.

### 4.3 Next-state contract

```
Q_next = 0000       if RST=1
       = Q          if RST=0 and WE=0
       = X          if RST=0 and WE=1 and LOAD=1
       = ALU(Q,X,OP) if RST=0 and WE=1 and LOAD=0
```

| RST | WE | LOAD | Captured value at rising edge |
|---|---|---|---|
| 1 | any | any | 0000 |
| 0 | 0 | any | Q (hold) |
| 0 | 1 | 1 | X |
| 0 | 1 | 0 | R |

`any` means either valid binary value, not an unknown electrical level. Expand the four compressed rows into eight combinations to confirm there are no missing cases. This priority applies **only at a rising edge**. The combinational input D follows the rule at any stable time, but Q is not committed until the capture event. RST can change D immediately without changing Q.

| RST | WE | LOAD | D (settled candidate) |
|---:|---:|---:|---|
| 0 | 0 | 0 | Q |
| 0 | 0 | 1 | Q |
| 0 | 1 | 0 | R |
| 0 | 1 | 1 | X |
| 1 | 0 | 0 | 0000 |
| 1 | 0 | 1 | 0000 |
| 1 | 1 | 0 | 0000 |
| 1 | 1 | 1 | 0000 |

For valid stable binary inputs, OP does not affect *captured Q* when reset, hold or direct load has priority. OP can still change R and flags, since the ALU has no enable input and is not disabled by those controls. The output of the LOAD MUX may change without affecting W if WE=0. The output of W may change without affecting D if RST=1. This is a useful fault-isolation property.

### 4.4 The event rule and the meaning of feedback

| Clock before | Clock after | Event | Stored Q after settling |
|---:|---:|---|---|
| 0 | 0 | Steady low | Q_before |
| 0 | 1 | Rising edge | D_before |
| 1 | 1 | Steady high | Q_before |
| 1 | 0 | Falling edge | Q_before |

D_before is calculated using Q_before and stable controls. After a rising edge, the stored value feeds back to the ALU and hold MUX, so R, L, W and D may all change again. Do not interpret D_after as the captured D_before. There is no second write until another rising edge, even if WE remains high. The ideal event model assumes no asynchronous overrides, defined binary inputs and sufficient settling. Real storage is volatile and initial state should not be relied on; reset explicitly.

## 5. Worked examples and event tracing

### 5.1 The most important example: pre-edge versus post-edge result

Assume Q=`0011` (3), X=`0101` (5), OP=`00`, RST=0, WE=1 and LOAD=0, with CLK low. First calculate the ALU output: 3+5=8, so R=`1000`. Unsigned carry C=0; signed 3+5 exceeds 7, Vflag=1. Z=0, N=1. LOAD=0 passes R into L=`1000`; WE=1 passes L into W=`1000`; RST=0 passes W into D=`1000`. The register still stores Q=`0011`.

Raise CLK once. The register captures D_before=`1000`, so Q_after=`1000`. If X and OP remain unchanged, the ALU now sees 8 and 5. R_after=`1101` (13), not `1000`. Its new arithmetic flags are C=0, Vflag=0 (signed −8+5=−3), Z=0, N=1. With the controls unchanged D_after is also `1101`, but it cannot be stored during this steady high phase. A second rising edge would be needed for that.

```text
Observation           before rise       after rise/settling       steady high
CLK                    0                  1                         1
Q                      0011               1000                      1000
X                      0101               0101                      0101
OP                     00                 00                        00
R                      1000               1101                      1101
D                      1000               1101                      1101
                        | capture D_before |
```

This is a discrete observation diagram, not a measured voltage or timing waveform. During propagation, intermediate signals may briefly be unsettled; record settled values. The result `1000` is the value committed by the rising edge; `1101` is the next combinational candidate. Do not compare a post-edge probe against a pre-edge expectation.

### 5.2 Hold, direct load, reset priority and subtraction

Continue after the previous example. Lower CLK; Q remains `1000`. Set LOAD=1, X=`0001`, WE=0, RST=0. L=`0001`, W=`1000`, D=`1000`. Raising CLK holds Q even though a different direct-load candidate is visible. Lower CLK and set WE=1. With LOAD still 1, the next rising edge captures `0001`. Now lower CLK, assert RST=1 while WE=LOAD=1, and choose an arbitrary X. D becomes `0000`, but Q stays `0001` until the rising edge. At that edge Q becomes `0000` regardless of OP or X. This is synchronous reset, not asynchronous clear.

Independent example from the roadmap: Q=`0110`, X=`0010`, OP=`01`, WE=1, LOAD=0, RST=0. Bprime=`1101`, c0=1. Unsigned 6+13+1=20, modulo 16=4 (`0100`), c4=1, so no borrow. Signed 6−2=4, Vflag=0; Z=0, N=0. L=W=D=`0100`; capture `0100`. The ALU recomputes 4−2=2 after the edge. If WE=0 for the next capture and X=`1111`, Q remains `0100`; with OP still SUB the ALU result is `0101` and C=0, because unsigned 4<15. The register state is independent of this candidate.

### 5.3 Complete worked sequence

All rows below represent one rising edge with controls set while CLK is low. Observe R and flags before the edge, then Q and optionally R after it; return CLK low between rows. C/Vflag/Z/N is a compact order for four separate one-bit flags. The initial Q is not assumed known. W01 initializes it. The first row's non-reset paths are deliberately not compared, even if the tool supplies a particular startup value.

| ID | Q before | X | OP | RST | WE | LOAD | R before | C/Vflag/Z/N | L | W | D | Q after | R after |
|---|---|---|---|---:|---:|---:|---|---|---|---|---|---|---|
| W01 | unknown | 1111 | 00 | 1 | 1 | 1 | unknown | unknown | not compared | not compared | 0000 | 0000 | 1111 |
| W02 | 0000 | 0011 | 00 | 0 | 1 | 1 | 0011 | 0/0/0/0 | 0011 | 0011 | 0011 | 0011 | 0110 |
| W03 | 0011 | 0101 | 00 | 0 | 1 | 0 | 1000 | 0/1/0/1 | 1000 | 1000 | 1000 | 1000 | 1101 |
| W04 | 1000 | 0001 | 00 | 0 | 0 | 1 | 1001 | 0/0/0/1 | 0001 | 1000 | 1000 | 1000 | 1001 |
| W05 | 1000 | 0001 | 00 | 0 | 1 | 1 | 1001 | 0/0/0/1 | 0001 | 0001 | 0001 | 0001 | 0010 |
| W06 | 0001 | 1111 | 11 | 1 | 1 | 1 | 1110 | 0/0/0/1 | 1111 | 1111 | 0000 | 0000 | 1111 |
| W07 | 0000 | 0110 | 00 | 0 | 1 | 1 | 0110 | 0/0/0/0 | 0110 | 0110 | 0110 | 0110 | 1100 |
| W08 | 0110 | 0010 | 01 | 0 | 1 | 0 | 0100 | 1/0/0/0 | 0100 | 0100 | 0100 | 0100 | 0010 |
| W09 | 0100 | 1111 | 01 | 0 | 0 | 0 | 0101 | 0/0/0/0 | 0101 | 0100 | 0100 | 0100 | 0101 |

W03 is the central pre/post example. W04 holds the old state even with LOAD=1. W05 performs the direct load. W06 verifies simultaneous reset and load; W07 initializes a fresh operand for subtraction; W08 and W09 demonstrate computation followed by hold. These are predictions, not simulator observations. Write them in your notes before using a circuit.

## 6. Engineering method: specification, decomposition and verification

A component interface is an agreement between designer and consumer: input names, widths, valid values, expected outputs and event conditions. It permits one block to be verified independently before it is integrated. This avoids debugging a full design when only one component is wrong. A **unit test** checks one component's contract; an **integration test** checks the interaction of multiple components; an **invariant** is a property that must remain true over a class of events. A **negative test** deliberately introduces a known fault in a disposable copy to verify that a test detects it. A **regression** reruns earlier cases after repair to make sure the change has not broken previously working behavior.

For this system, start with HA, FA, ADD4, then ALU4, then the register, then the control MUXes and integration. Validate the flags when ALU4 is independent, and only then attach feedback. Otherwise an arithmetic bug can propagate across multiple clock captures and make diagnosis difficult. Reuse verified subcircuits with documented revisions. This resembles software and hardware component integration, but the clocked signal semantics must still be understood rather than treated as a software loop.

### 6.1 Observable invariants

| Property | Condition | Expected behavior |
|---|---|---|
| No-edge hold | CLK stable or falling, no asynchronous override | Q unchanged even if X, OP or control bits change |
| Reset dominance | Rising edge with RST=1 | Q=0000 for all WE, LOAD, X, OP |
| Hold dominance over LOAD | Rising edge, RST=0, WE=0 | Q_after=Q_before for both LOAD values |
| Direct load | Rising edge, RST=0, WE=1, LOAD=1 | Q_after=X, independent of OP |
| Compute capture | Rising edge, RST=0, WE=1, LOAD=0 | Q_after=R_before |
| Live ALU | Valid stable Q, X, OP | R and flags reflect current inputs regardless of write controls |
| Flag masking | OP=10 or 11 | C=Vflag=0, even if unselected addition overflows |

A test with zero Q is insufficient to establish reset timing: both an incorrect asynchronous reset and correct synchronous reset could leave zero unchanged. Test with nonzero Q and assert reset while CLK remains low. Similarly, hold tests must use a candidate different from Q; otherwise a broken enable path can appear correct. Deliberately select contrasting data to expose faults.

### 6.2 Choose independent expectations

For ADD, compute unsigned Q+X, take remainder modulo 16, and check carry; separately convert each operand to signed and check the signed range. For SUB, compute Q−X, take modulo 16, and check unsigned Q≥X; separately check signed difference range. For bitwise AND/XOR, compare each position directly. Compute Z from the result being zero, N from its leftmost bit. Then select L, W and D using the control table. Determine whether a rising edge occurred. Finally compute R_after using Q_after if the inputs stay stable. This method does not depend on the simulator's internal implementation.

For example, if X is `0101`, Q is `1010`, and OP is `11`, XOR selects `1111`. If WE=0 and LOAD=0, L=`1111`, W=Q=`1010`, D=`1010` when RST=0. On the edge Q remains `1010`. The ALU result remains `1111`. A test that only reads Q would miss a wrong XOR circuit, and a test that only reads R would miss an incorrect hold. Both must be recorded.

## 7. Guided construction preparation and exact wiring

The next guided laboratory uses ADD and XOR only as a rehearsal. It is not the complete four-operation ALU4 project. Use the exact operation mapping and flag expectations from the corresponding lab instructions, not an invented shared opcode convention. For the final ALU4 architecture use the four OP codes in this lesson. Complete the guided lab, independent practice and assessed project in their prescribed order. This section is an integration tutorial, not a replacement for their deliverables or criteria.

### 7.1 Safe environment and preflight

Use a supported, authorized local graphical digital logic simulator (such as Logisim-evolution), obtained through the official project. Open its component help for the installed version. Follow `Labs/README.md`. Use a dedicated local sandbox; save a fresh working copy, preserve original evidence and use synthetic input values. Do not run untrusted circuit files or bundled scripts. No privileged access or physical wiring is required. If unavailable, complete paper derivations and mark live verification pending. Do not purchase tools simply for this lesson.

Record OS, simulator name/version, source of installer, circuit revision, date, configured widths, clock trigger and reset polarity. Turn automatic clock ticks off. Use a manual one-bit input pin for CLK. Confirm propagation is enabled and settle before reading. Verify one-bit pin interaction and four-bit pin/splitter ordering using `1001` and `0010`. Check which specific bit index changes, not drawing position. Confirm a test DFF captures on 0→1 and holds during 1→0 or steady levels.

### 7.2 Unit components to reuse

1. Open your verified HA, FA and ADD4 implementations from topic 07. Preserve the revision, retest the primitive rows, and confirm Cin, c3 and c4 are correctly exposed. Do not use a built-in adder as the submitted computation core.
2. Open your ALU4 from topic 08. Confirm conditional inversion of B and c0, the four-way selector mapping D0=SUM,D1=SUM,D2=AND4,D3=XOR4, and the arithmetic flag mask. Retest contrasting opcodes and the boundary cases `0111+0001`, `1000−0001`, and `1111+0001`. Confirm output widths before adding feedback.
3. Open the register from topic 09. Verify it captures all four bits together, and native asynchronous controls are held inactive. If the block already contains the explicit E and RST MUXes, identify that wrapper rather than treating it as bare storage. Verify reset does not change Q until rising edge.

### 7.3 Build the three-MUX form

Create a new top-level circuit in the learner sandbox, using named subcircuits and explicit port labels. Draw the architecture on paper first. Set all external pin widths and directions according to section 3. Connect Q to A and X to B of ALU4; OP connects to its two-bit selector. Expose R and all four flags as independent output probes or pins. Keep the ALU result distinct from register output.

Place three 2-to-1 MUX components, each configured for four data bits and one select bit. Connect the LOAD selector to LOAD, D0 to R and D1 to X. Label output L. Connect WE MUX D0 to Q, D1 to L, selector WE; label output W. Connect RST MUX D0 to W and D1 to a four-bit zero constant, selector RST; label output D. Disable optional MUX enable pins where supported or tie them to documented active values. Confirm port numbering using component help and contrasting inputs; never infer D0 and D1 from vertical position alone.

Place bare four-bit positive-edge storage. Connect D to data input and CLK to its clock port. If using a built-in register, tie native async clear to the documented inactive level (0 for active-high clear), and native enable to its documented asserted level (1 for active-high enable). If using four DFFs, split D into its bits, connect each to the corresponding DFF, share the clock and join outputs in correct order; tie any unused asynchronous inputs inactive. Wire Q to the top-level output and branch it to ALU4 A and WE MUX D0. Check every port's width, direction and label. Avoid combinational loops, conflicting drivers and clock gating. Only the register clock port receives CLK.

Set CLK=0. Set valid values for X, OP, WE and LOAD. Assert RST=1. Verify D=0000 before raising clock. Raise CLK once; Q becomes `0000` after settling. Lower CLK, deassert RST and leave CLK low. Do not assume startup state. Save the reset-initialized test log and a labeled architecture diagram, recording what you actually observed.

### 7.4 Equivalent reuse of the register wrapper

The topic 09 register wrapper REG4 already implements `Q_next=0 if RST=1 else IN if E=1 else Q`. If you reuse it, instantiate only the LOAD MUX externally and connect L to REG4 IN, WE to E, RST to RST, CLK to CLK. Its internal enable and reset MUXes implement W and D. This is functionally equivalent to the three-top-level-MUX version, because substituting IN=L into the register equation yields exactly the accumulator rule. If the wrapper has probe access, use it to observe the internal W and D; otherwise use documented internal inspection or equivalent diagnostic test copies. Do not add duplicate enable/reset MUXes or route RST to an asynchronous native clear. The original diagram remains the required conceptual architecture in either implementation.

### 7.5 Observe one complete capture correctly

- Set CLK=0, verify Q_before, then apply X, OP, RST, WE and LOAD. Do not change inputs and CLK at the same instant.
- Wait for stable R, flags, L, W and D. Compare them to the independent paper expectation; if they disagree, stop before the edge and isolate the fault.
- Raise CLK once and wait for settling. Record actual Q_after, and optionally R_after and flags_after in separate fields. A changing R_after does not automatically indicate a failed capture.
- Keep CLK high and change a data input without another rising edge as a separate no-edge test. Q must stay fixed. Restore or explicitly set the next values only after lowering CLK, then repeat.
- Lower CLK and verify no state change. Label the evidence with case ID, circuit revision and before/after edge. Save and reopen the circuit after testing to verify reproducibility, and explicitly reset after reopening.

Use actual numeric values and port names, not wire color alone. If any required value is unknown, record it and investigate. A circuit that reaches a correct final Q only after an unintended extra edge has not passed the original case.

## 8. Practice matrix and negative tests

### 8.1 Integration practice before the full project

The following is a separate lesson-level sequence; it does not replace the project P01–P13 or I01–I07 tests. Compute the expected values yourself before comparing to the table. Start with unknown Q, apply the explicit reset, and then execute each row with one rising edge. It exercises all four ALU modes, write enable, direct load, signed overflow, carry/no-borrow, zero and reset dominance.

| ID | Q before | X | OP | RST | WE | LOAD | R before | C/Vflag/Z/N | L | W | D | Q after | R after |
|---|---|---|---|---:|---:|---:|---|---|---|---|---|---|---|
| T01 | unknown | 0000 | 00 | 1 | 0 | 0 | unknown | unknown | not compared | not compared | 0000 | 0000 | 0000 |
| T02 | 0000 | 0111 | 00 | 0 | 1 | 1 | 0111 | 0/0/0/0 | 0111 | 0111 | 0111 | 0111 | 1110 |
| T03 | 0111 | 0001 | 00 | 0 | 1 | 0 | 1000 | 0/1/0/1 | 1000 | 1000 | 1000 | 1000 | 1001 |
| T04 | 1000 | 0001 | 01 | 0 | 1 | 0 | 0111 | 1/1/0/0 | 0111 | 0111 | 0111 | 0111 | 0110 |
| T05 | 0111 | 1001 | 11 | 0 | 1 | 0 | 1110 | 0/0/0/1 | 1110 | 1110 | 1110 | 1110 | 0111 |
| T06 | 1110 | 1111 | 10 | 0 | 0 | 1 | 1110 | 0/0/0/1 | 1111 | 1110 | 1110 | 1110 | 1110 |
| T07 | 1110 | 0101 | 10 | 0 | 1 | 0 | 0100 | 0/0/0/0 | 0100 | 0100 | 0100 | 0100 | 0100 |
| T08 | 0100 | 1111 | 01 | 1 | 1 | 1 | 0101 | 0/0/0/0 | 1111 | 1111 | 0000 | 0000 | 0001 |

During T03, signed 7+1 overflows. T04 gives signed overflow for −8−1 and no borrow. T05 is an XOR capture. T06 demonstrates that direct LOAD is overridden by hold. T07 is an AND capture; T08 proves reset priority. After every rising edge, drop CLK and check that Q is unchanged. Use an independent log with columns for actual observations. If you have not yet completed the guided and independent labs, retain this as a paper exercise and use the full live project for the required mastery evidence.

### 8.2 Non-edge and priority tests

Initialize Q to nonzero `0101` by direct load on an earlier rising edge. Lower CLK. This is a separate experiment, not a continuation of T08. Record the following test expectations (Q must be measured, not assumed).

| ID | Clock event | Action | Expected Q |
|---|---|---|---|
| E01 | 0→0 | X=0011, OP=00, RST=0, WE=1, LOAD=0 | 0101 |
| E02 | 0→0 | Assert RST=1 while WE=1 and LOAD=1 | 0101 |
| E03 | 0→0 | Deassert RST; set WE=0, LOAD=1, X=1001 | 0101 |
| E04 | 0→1 | Keep WE=0, RST=0, LOAD=1 | 0101 |
| E05 | 1→1 | Change X to 0110, OP to 11, WE=1 | 0101 |
| E06 | 1→0 | Keep controls | 0101 |
| E07 | 0→0 | Assert RST=1, WE=0 | 0101 |
| E08 | 0→1 | Keep RST=1 and WE=0 | 0000 |
| E09 | 1→1 | Deassert RST while clock remains high | 0000 |
| E10 | 1→0 | Keep controls | 0000 |

E02 catches asynchronous reset misuse. E05 catches latch-like or level-triggered behavior. E08 demonstrates reset overriding hold, not merely direct load. Compare R and flags separately in E01 and E05: E01 R=`1000` with Vflag=1; E05 R=`0011` with C=Vflag=0. These results can be different even though Q is unchanged.

### 8.3 Fault isolation as an engineering exercise

Work only in a disposable circuit copy, never damage the working circuit or hardware. Choose one injected fault and predict a test case before applying it. Do not claim a mismatch or a repair until actually observed. Example: swap the LOAD MUX D0 and D1. Starting Q=`0011`, X=`0101`, OP=ADD, WE=1, RST=0, LOAD=0, expected L=`1000`. The swapped inputs produce L=`0101` instead. The first discrepancy occurs at L although R is correct. Restore the correct mapping and rerun both LOAD=0 and LOAD=1 with contrasting X and R. Verify Q_after and non-edge hold as well. Mark the fault synthetic, record its revision and the corrected revision.

| Symptom | Inspect first | Distinguishing check |
|---|---|---|
| R wrong even without capture | ALU4 operand mapping and OP | Use independent ALU unit vectors; verify Q=A and X=B |
| R correct, L wrong | LOAD MUX port numbers, width and selector | Contrast R=1000 and X=0101; both LOAD values |
| L correct, W wrong | WE MUX hold input and selector | WE=0 and a candidate different from Q |
| W correct, D wrong | RST MUX D1 constant and selector | RST=1 forces D=0000 before edge |
| D correct, Q wrong after rise | Trigger, native enable/clear and D/Q mapping | Manual edge with stable D; read actual CLK level |
| Q changes before rise | Async clear, latch or wrong trigger | Nonzero Q, assert synchronous RST without rise |
| Correct Q, unexpected R after edge | Recalculation from new Q | Recompute ALU with Q_after, same X and OP |
| C or Vflag nonzero in logic mode | Arithmetic flag mask | OP=10/11 with inputs that make unselected ADD overflow |
| Unknown or width error | Missing drivers, mismatched splitters, optional enable pins | Check component ports, bit widths and driver conflicts |

Debug from the first incorrect boundary, not from the final output alone. Change one cause at a time. A successful repair requires re-running affected cases plus representative previous passing tests. Preserve original incorrect evidence, corrected results and explanations.

## 9. Evidence and reproducibility

Record predictions before observing the simulator. Expected tables are not actual observations; an arithmetic answer key is not circuit evidence. Retain the editable local circuit, tool/version, revision, labeled architecture, interface table, clock-event logs and relevant screenshots without personal identifiers. Use the learning-notes template for topic 12. A reviewer should be able to reconstruct which state and controls were present at each edge from the records. Do not write `pass` unless all relevant observed fields match the predicted values. Mark blocked, unknown or N/A explicitly and explain why. Preserve initial errors and append remediation rather than rewriting history.

Suggested observation form (repeat for each actual case):

| Field | Learner entry |
|---|---|
| Case ID, date, simulator/version, revision | |
| Clock before→after | |
| Q_before, X, OP, RST, WE, LOAD | |
| Expected R_before and C/Vflag/Z/N | |
| Observed R_before and flags | |
| Expected L, W, D / actual L, W, D | |
| Expected Q_after / observed Q_after | |
| Expected R_after / observed R_after (if recorded) | |
| Falling-edge hold observation | |
| Evidence reference, status, discrepancy | |
| Correction / regression results (if needed) | |

Do not include credentials, personal information, unrelated screenshots or screenshots of sensitive paths. If graphical simulation is unavailable, keep paper expectations but label all practical items pending. Paper models cannot establish installed component behavior or actual evidence. Do not claim physical propagation times, metastability risk, power, chip area or production readiness based on an ideal simulator.

## 10. Engineering applications, trade-offs and boundaries

A processor datapath can contain ALUs, registers, multiplexers, buses and control interfaces. A processor also needs mechanisms for instructions, program sequencing and memory access, which this system does not have. A control unit may generate control signals based on instruction fields and state. Here a human supplies those signals. Topic 11's request FSM teaches how combinational next-state logic and storage can generate behavior over time; this accumulator does not integrate that FSM. Do not add a controller, program counter, instruction decoder or RAM to the assessed project unless a later module explicitly assigns it.

Modular arithmetic and storage are useful for understanding why later computer architectures have defined word widths, flags, instruction semantics and data routing. Parallel execution units can replicate arithmetic lanes and use vector or matrix operations; that is a later subject. This four-bit scalar accumulator is not a CPU, GPU, vector processor, neural network accelerator or model-training system. Its value is the engineering method: specification, modular design, explicit data and control interfaces, independent expectations, and reproducible integration tests.

| Design choice | Benefit | Cost or limitation |
|---|---|---|
| Shared ADD/SUB ripple path | Reuses arithmetic blocks and carry outputs | Conditional inversion and ripple delay |
| Parallel bitwise candidates plus MUX | Simple selection, independent operation tests | Additional gates and selection paths |
| Explicit WE feedback MUX | Clear hold semantics and testable candidate | Additional route and combinational delay |
| Explicit synchronous reset MUX | Unambiguous priority and edge behavior | Reset waits for a valid capture edge |
| Manual control pins | Easy to inspect and exercise | No automated instruction execution |
| Modular subcircuits | Local testing and reuse | Interfaces, width and revision discipline required |

Physical critical paths can include register clock-to-Q, combinational ALU and MUX delays, wiring and setup time. Increasing selection stages can increase delay or area; actual implementation trade-offs depend on technology and optimization. Do not infer a numerical operating frequency from this functional model. Topic 10 introduced simplified timing constraints; actual implementation and timing closure are deferred. Likewise, no claims are made about optimal area, power, hazards or physical CDC correctness. The functional test suite concerns valid settled values and defined events only.

## 11. Independent practice and solutions

Attempt each problem on paper first, using a separate sheet. Explain the reason behind each value. After checking, redo failed problems with new operands rather than copying an answer.

1. Draw the entire datapath using separate labels for data and control. Explain why feedback is not a combinational loop. List each signal's width.
2. Starting Q=0101, X=0011, OP=00, RST=0, WE=1, LOAD=0, compute R and flags, L/W/D, Q after a rising edge and R after it.
3. Use the same starting Q and X, OP=00, but WE=0 and LOAD=1. Compute L/W/D and Q after a rising edge. Why might R differ from Q?
4. Starting Q=1100, X=0001, OP=01, RST=0, WE=1, LOAD=0, compute R, all flags and Q after an edge. Calculate R after the edge if X and OP remain.
5. Starting Q=1000, X=1000, OP=10, WE=1, LOAD=0, RST=0, compute the selected R and flags. Why must C and Vflag be zero even though ADD overflows?
6. Starting Q=0010, X=1111, OP=11, WE=1, LOAD=1, assert RST=1 while CLK=0. Compute R, L/W/D and Q both before and after the edge.
7. A learner observes Q change from 0110 to 0000 immediately after raising RST while CLK remains low. Is this correct? Which wiring should be inspected?
8. A test of hold uses Q=0000 and X=0000 with OP=ADD. Explain why it is weak. Propose stronger controls and a contrasting value.
9. Give two equivalent implementations of enable and reset without duplicating the priority MUX network.
10. From Q=1110, X=0101, OP=01, WE=1, LOAD=0, RST=0, compute R, C, Vflag, Z and N. Does signed overflow occur? What is R after capture if X and OP stay?
11. Explain the difference between a datapath, a control unit and an entire CPU. Which is actually constructed here?
12. A design uses LOAD as the register's clock. Explain why this violates the interface and give the correct solution.

### Solutions (open only after attempting)

1. Use the port mapping in section 4. The register output Q feeds computation and hold selection, and D captures only at the rising edge. Widths: Q/X/R/L/W/D 4, OP 2, all individual flags and controls 1. No raw D-to-Q wire. Feedback passes through storage.
2. 5+3=8 → R=1000, flags 0/1/0/1. L=W=D=1000; Q_after=1000. Post-edge R=1011 (8+3=11 unsigned, signed −8+3=−5).
3. R=1000; L=X=0011, W=Q=0101, D=0101. Q_after=0101. The ALU still computes from current operands, regardless of WE.
4. Unsigned 12−1=11 (`1011`), C=1, signed −4−1=−5 in range, Vflag=0, Z=0,N=1. Q_after=1011. Post-edge R=1010.
5. AND result 1000, C=0,Vflag=0,Z=0,N=1. The selected mode masks arithmetic flags. Unselected ADD would give 0000 with carry and signed overflow, neither is selected.
6. XOR R=1101, flags 0/0/0/1; L=W=1111, D=0000. Q_before=0010 and stays that way until rising edge, when Q_after=0000. Afterwards R recomputes to 1111. Reset does not disable the ALU.
7. No. For the synchronous contract Q must hold until the edge; verify native asynchronous clear wiring, trigger and actual clock event. Use the explicit reset MUX and inactive native clear.
8. A hold error could write 0000 and appear correct. For example Q=0101, X=0011, RST=0, WE=0, LOAD=1 and OP=ADD. L=0011 differs from Q; correct Q_after=0101. Also test LOAD=0, where R=1000 differs from Q.
9. Bare positive-edge storage plus LOAD, WE and RST MUXes, or external LOAD MUX feeding the topic 09 wrapper's IN with WE→E and RST→RST. Both implement the same priority rule.
10. 14−5=9 → R=1001, C=1, signed −2−5=−7 in range, Vflag=0,Z=0,N=1. Q_after=1001; post-edge R=0100 (9−5=4 unsigned; signed −7−5=−12 overflows). Flags can change after capture.
11. A datapath computes, routes and stores; a control unit generates operations and routing decisions. A CPU integrates instruction execution, data and control paths and other required architecture. We construct a manually controlled accumulator datapath, not a CPU or a separate controller.
12. LOAD is a data-selection bit, not a timing reference. Use LOAD as the MUX selector and an independent CLK connected only to storage; WE selects hold versus candidate without gating the clock.

## 12. Independent mastery gate

Do this fresh assessment without consulting the solution. The module scale is 0 = not demonstrated or incorrect, 1 = correct only with assistance or incomplete, 2 = independently correct with explanation and required evidence. Safety and evidence-integrity vetoes override numerical scores. Do not declare mastery based on reading the key. The final practical evidence must come from the live project. If the simulator is unavailable, mark the live gate pending even if the paper work is perfect.

### 12.1 Assessment tasks

A. Draw the exact architecture from memory, label every external and internal interface, distinguish data and control paths, state the four priority rows and explain why there is no combinational loop.

B. Starting from Q=0010 after a prior authorized direct load, trace the following six *new* rising-edge cases in order. Assume stable inputs and return clock low between rows. Predict R_before and all flags, L/W/D, Q_after and R_after. Use the control priority, not simply the result of the ALU.

| ID | X | OP | RST | WE | LOAD |
|---|---|---|---:|---:|---:|
| M01 | 0110 | 00 | 0 | 1 | 1 |
| M02 | 0011 | 01 | 0 | 1 | 0 |
| M03 | 1100 | 11 | 0 | 1 | 0 |
| M04 | 0010 | 10 | 0 | 0 | 1 |
| M05 | 1001 | 00 | 0 | 1 | 1 |
| M06 | 0111 | 00 | 1 | 1 | 1 |

C. Design a non-edge test with nonzero Q that exposes incorrect async reset or a falling-edge write. Predict the candidate and stored value at each event. Explain why observing only final Q cannot prove correct edge behavior. In the eventual live project, actually perform and record the required cases, including a contrasting test of reset with WE=0 and a fresh sequence.

D. Given a wrong Q with correct pre-edge R, describe how to isolate LOAD, WE, RST and storage issues. Explain how to test both branches of each selector and distinguish an incorrect R_after expectation from a real fault. Demonstrate a disposable-copy negative test and repair in the project. Retain the evidence.

### 12.2 Assessment key (do not read until independent attempt)

For A, compare to section 4's diagram, port list and priority table. For B, the independent expectation is:

| ID | Q before | X | OP | RST | WE | LOAD | R before | C/Vflag/Z/N | L | W | D | Q after | R after |
|---|---|---|---|---:|---:|---:|---|---|---|---|---|---|---|
| M01 | 0010 | 0110 | 00 | 0 | 1 | 1 | 1000 | 0/1/0/1 | 0110 | 0110 | 0110 | 0110 | 1100 |
| M02 | 0110 | 0011 | 01 | 0 | 1 | 0 | 0011 | 1/0/0/0 | 0011 | 0011 | 0011 | 0011 | 0000 |
| M03 | 0011 | 1100 | 11 | 0 | 1 | 0 | 1111 | 0/0/0/1 | 1111 | 1111 | 1111 | 1111 | 0011 |
| M04 | 1111 | 0010 | 10 | 0 | 0 | 1 | 0010 | 0/0/0/0 | 0010 | 1111 | 1111 | 1111 | 0010 |
| M05 | 1111 | 1001 | 00 | 0 | 1 | 1 | 1000 | 1/0/0/1 | 1001 | 1001 | 1001 | 1001 | 0010 |
| M06 | 1001 | 0111 | 00 | 1 | 1 | 1 | 0000 | 1/0/1/0 | 0111 | 0111 | 0000 | 0000 | 0111 |

For C, example: load `0101` on a rising edge, lower CLK, assert RST=1 while no rise. D=0000, Q remains `0101`. Raise CLK once; Q=0000. Deassert reset and set a different candidate while high, then lower CLK; Q must not change. To make falling-edge miscapture visible, set WE=1, LOAD=1 and a nonzero X during the high phase after reset deassertion. Correct Q remains zero until the next rise. No native clear or extra rising edges. Your independently designed variant must establish the same properties with different values and observed evidence.

For D, compare R→L→W→D→Q in that order using contrasting values and actual edge state. Swap a selector mapping only in a disposable copy, predict an exposing input, observe, repair, and regress. Recompute R_after with Q_after. Never pass an actual fault because the answer key predicts the desired behavior.

| Criterion | Independent evidence needed | Score (0/1/2) |
|---|---|---|
| M1 Architecture and priority | Exact diagram, four priority rows, explanation of ports and feedback | |
| M2 Arithmetic and control trace | Two ALU captures, direct load, hold, reset/load conflict, correct pre/post values | |
| M3 Edge and reset invariants | Independent reasoning and actual graphical evidence in project | |
| M4 Integration diagnosis | Correct isolation plan and actual negative-test repair/regression in project | |

Target 8/8 with all criteria 2 and both vetoes cleared. No automatic completion: this is a lesson-specific self-assessment, not the final project 24/24 rubric or the module's final knowledge and practical gates. Record date, actual evidence references and next action in learning-notes. Revisit the appropriate topic if stuck: 06 routing, 07 arithmetic, 08 flags, 09 storage, 10 timing, 11 state tracing. Reattempt using fresh cases. If live evidence is pending, theory can be prepared for the guided lab but full mastery remains pending until the practical project checks.

## 13. Summary and handoff

The accumulator is a small system built from combinational ALU4, routing MUXes and one four-bit storage element. Q is stored state; R and flags are current combinational outputs. LOAD chooses R or X; WE chooses hold or the selected candidate; RST overrides both; CLK's rising edge is the only capture event. Control bits and data bits share a physical representation but have different roles. Pre-edge candidate and post-edge recomputation must be recorded separately. Unit-test blocks before connecting feedback, derive expectations independently, test conflicting controls and non-edge events with contrasting values, and preserve actual evidence. No clockless, asynchronous or CPU-level extensions are required.

This is the last theoretical lesson in the module. Apply the same interface and evidence discipline in the guided lab `Labs/01-simulate-an-adder-register-and-mini-datapath-guided-lab.md`, then independent practice, project orientation and the assessed four-operation project. Use `practice-questions.md` throughout as it becomes available. The final module review follows the prescribed theoretical and practical gates. The next module (04, CPU organization) will build on this understanding of datapaths and control without treating the current circuit as a processor.
