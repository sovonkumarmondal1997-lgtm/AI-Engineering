# Guided laboratory — simulate an adder, register and mini-datapath

**Module:** 03-Digital-Logic-and-Computer-Building-Blocks  
**Discipline:** 01-Computer Fundamentals  
**Stage:** 01-Computer & Digital Foundation  
**Category:** C02-Computer Hardware and Processor Architecture  
**File:** `Labs/01-simulate-an-adder-register-and-mini-datapath-guided-lab.md`  
**Version:** 1.0  
**Depth:** M — guided functional implementation; independent transfer follows in the next lab.  
**Estimated study time:** 3–5 focused hours, excluding remediation.  
**Mode:** local graphical digital simulation and manual reasoning; no programming prerequisite.

## 1. Purpose and learning outcomes

In the theory lessons you learned that gates compute values, selectors route values, and registers store values at defined clock events. This lab combines those building blocks in an actual editable simulator circuit. Build a small accumulator: it holds a four-bit number Q, continuously computes a candidate result R from Q and an external four-bit operand X, and updates Q only when the specified control signals authorize a rising-edge capture.

The circuit is small enough that you can predict each result by hand, inspect individual carries, diagnose a mistaken connection, and explain every state change. That is the essential engineering cycle: specification → independent prediction → implementation → observation → comparison → correction → regression → reproducible handoff.

By completion you should be able to:

- Construct, save and instantiate `HA`, `FA`, `ADD4`, `REG4`, `G_ALU` and `G_TOP` in a graphical simulator.
- Derive and verify every half-adder and full-adder row and eight prescribed four-bit adder vectors, including carry-in, carry-out and signed overflow.
- Configure a positive-edge storage primitive and build explicit synchronous load-enable and reset selection.
- Distinguish combinational output changes from committed register state and demonstrate all eight guided integration rows and non-edge invariants.
- Record reproducible evidence, isolate a mismatch, and reopen the saved design to reproduce a test.

### 1.1 Scope and prerequisites

Read [laboratory orientation](README.md), [module orientation](../README.md), and [project acceptance criteria](../Projects/project-acceptance-criteria.md) before building. Complete theory topics 01–12 at their applicable readiness level and correct formative gaps using [practice questions](../practice-questions.md). Theory-only prerequisites for the final datapath may be prepared on paper before this integrated lab; actual required live gates remain pending until performed.

| Prior lesson | Apply it here |
|---|---|
| 01–04 | Valid binary levels, transistor abstraction, Boolean equations and primitive gates |
| 05–06 | Combinational/state distinction, MUX port order and width |
| 07 | HA, FA, carry chain, fixed-width arithmetic |
| 08 | ALU composition and flag meanings; use only ADD/XOR here |
| 09–10 | DFF, register, reset priority and stable-input rising-edge discipline |
| 11 | State-transition reasoning, not a counter/FSM integration requirement in this lab |
| 12 | Accumulator, LOAD/WE/RST routing and pre-/post-edge distinction |

This is the **guided variant G**, not the independent three-bit variant D or the assessed four-bit ALU4 project. G uses `MODE=0` ADD, `MODE=1` XOR, with optional G_ALU flags. ADD4 carry and overflow verification is mandatory. The project later uses a two-bit OP and four operations with mandatory flags. Do not use the project opcode table for MODE.

No physical circuit, mains electricity, soldering, HDL, scripts, CPU instruction memory, program counter, real hardware timing validation, cloud compute or privileged access is required. The simulator represents logical behavior, not measured voltages or metastability.

## 2. Environment and safe workspace

Use an authorized graphical digital simulator such as Logisim-evolution. If it is already installed, consult the Help/About information and component help for that exact version. If installation is needed, follow the approved provenance and OS/runtime instructions in `Labs/README.md`; use the official project distribution only. Do not install arbitrary plug-ins, execute downloaded scripts, open untrusted circuit files or bypass organizational restrictions. Offline local construction is sufficient once the tool is available.

Create a dedicated user-owned workspace outside the immutable curriculum tree. Suggested learner-created evidence names: `guided-r01.circ`, `guided-r01-predictions.md`, `guided-r01-observations.md`, `guided-r01-diagrams/`. These are illustrative workspace names, not additional curriculum deliverables. Use the simulator's real extension if different. Keep personal paths, account names, credentials and other private data out of shared evidence; use synthetic values. Save before major changes. If a correction is needed, save a new revision and retain the old record.

| Environment property | Learner entry |
|---|---|
| Date / session | — |
| Operating system / version | — |
| Simulator / exact version | — |
| Download provenance or approved installation | — |
| Relative workspace reference / circuit revision | — |
| Propagation enabled / automatic clock ticks disabled | Pending |
| Actual pin, splitter, MUX, DFF/register help inspected | Pending |
| Native clear/preset/enable polarities and trigger | — |
| Data radix / bit mapping verified | Pending |

### 2.1 Tool navigation and component selection

The simulator is a visual editor: choose a component in the library, place it on the canvas, configure its attributes, draw wires between ports, and interact with input pins using the input-interaction (often Poke) tool. Edit component properties with the selection tool. Menu labels and available controls may differ by version. Confirm propagation is active and automatic ticking is off. A manual one-bit input pin called `CLK` is the recommended clock source; it is controlled directly and does not need an oscillator.

Use these functional components (library names are navigation hints, not universal UI guarantees).

| Component | Configuration / reason |
|---|---|
| Input/output pin | Direction, width, label, binary or hex display; circuit interface |
| Probe | Observe signal value; not a driver |
| XOR / AND / OR / NOT | Explicit gate input count; one-bit except optional four-bit XOR |
| Splitter | Combined width 4, fan-out 4, one bit per branch; verify explicit bit-to-branch assignment |
| Constant | Width 1 or 4 as specified; known logic value |
| Multiplexer | Two inputs, one select bit, four-bit data; enable active if present |
| DFF / register | Positive-edge trigger; one or four data bits; overrides inactive |
| Subcircuit | Reuse validated component with labeled input and output pins |

A subcircuit's output pin is an interface boundary; a display probe alone is not a substitute for it. Use the subcircuit feature in your installed version (typically add a circuit in the project, then select that named circuit in the library of your own project). Place instances in their parent circuits and verify each pin's direction, width and label. Never edit a reusable primitive without rechecking the dependents.

### 2.2 Notation and prediction discipline

`A[3:0]` is a four-bit vector; bit 0 is LSB and bit 3 MSB. In four-bit arithmetic the unsigned range is 0–15; signed two's complement is −8..7. Hex is a compact encoding of the same four bits: A=1010, B=1011, C=1100, D=1101, E=1110, F=1111. Distinguish the hex digit C from the one-bit carry output C; X as a named external operand is different from an unknown observation. Write `unknown` if not known; do not substitute 0. `⊕` is XOR, `∧` is AND, `∨` is OR, `¬` is NOT; `+` means arithmetic addition.

Every expected table below is a prediction sheet. Cover the expected columns, derive your own results, compare to the supplied expectations, then run the circuit. Do not fill actual fields until you observe them. A row can be Pending, Pass, Fail or Blocked. Pass requires correct observations, not just matching paper calculations. If the tool cannot run, do the paper work and mark the live checks Blocked/Pending; do not claim completion.

## 3. Phase A — preflight: learn the simulator controls

### A1. One-bit pin, probe and gate checks

1. Create a new document and save it in your sandbox. Add a circuit called `PREFLIGHT` (or use the main canvas for preflight and create named circuits later).
2. Place an input pin, set it to 1 bit, label it A. Place an output probe and wire A to it. Use the input-interaction tool to set A=0 then A=1. Wait until propagation settles each time. A probe must read the same value; wire color alone is not evidence of the bit value.
3. Add a NOT gate, wire A to its input and attach a separate output probe. Verify both input values. The two outputs are distinct nets.
4. Add a second independent one-bit input B and a two-input AND gate. Feed A and B into different ports; observe all four combinations. Explicitly connect both inputs; an unconnected input may behave differently depending on version.
5. Write actual values in the log and save the design revision. If a wire is flagged erroneous, stop and inspect width, port direction, junctions and competing drivers. Never connect two outputs to one driven net.

| ID | A | B | Expected observation | Actual / evidence |
|---|---|---|---|---|
| PF01 | 0 | N/A | Direct=0 | — |
| PF02 | 1 | N/A | Direct=1 | — |
| PF03 | 0 | N/A | NOT=1 | — |
| PF04 | 1 | N/A | NOT=0 | — |
| PF05 | 0 | 0 | AND=0 | — |
| PF06 | 0 | 1 | AND=0 | — |
| PF07 | 1 | 0 | AND=0 | — |
| PF08 | 1 | 1 | AND=1 | — |

### A2. Split and join a four-bit bus

Place a four-bit input pin V and configure its display. Create a splitter with four one-bit branches. Configure the assignment of bit 0 to the branch you label `V0`, bit 1 to `V1`, bit 2 to `V2`, bit 3 to `V3`. Attach a probe to each. Do not infer bit number from the branch's physical position. Use a second splitter with the same mapping in reverse to join four separate wires to a four-bit output. The joiner's combined side is a bus, not a numerical addition.

```text
V[3:0] --> [splitter] --> V0 --> [joiner bit 0]
                         V1 --> [joiner bit 1]
                         V2 --> [joiner bit 2]
                         V3 --> [joiner bit 3]
                                 [combined] --> V_joined[3:0]
```

| ID | V | V3 | V2 | V1 | V0 | V_joined | Actual / evidence |
|---|---|---|---|---|---|---|---|
| PF09 | 1001 | 1 | 0 | 0 | 1 | 1001 | — |
| PF10 | 0010 | 0 | 0 | 1 | 0 | 0010 | — |
| PF11 | 0100 | 0 | 1 | 0 | 0 | 0100 | — |
| PF12 | 0001 | 0 | 0 | 0 | 1 | 0001 | — |
| PF13 | 1000 | 1 | 0 | 0 | 0 | 1000 | — |

The roadmap's first two patterns are required. The extra one-hot checks isolate every branch: 1001 alone is symmetric and would not expose some swapped branches. Keep numeric bit labels even if wires are rearranged later.

### A3. One-bit positive-edge storage check

Place a DFF with D input, Q output, one-bit CLK and optional asynchronous override/enable inputs. Read the component help, configure rising edge, tie all asynchronous reset/preset inputs to their inactive values and any native enable to its active value. For the documented active-high native reset convention this means reset=0; do not assume that for an undocumented alternative. Leave no used control pin floating. A reset of the simulator session is not the same as your circuit's explicit synchronous reset.

Set CLK=0, D=0, then rise once and wait for Q=0. Lower CLK. Set D=1; Q must remain 0. Raise CLK; Q becomes 1. Change D=0 while high; Q must hold 1. Lower clock; Q holds 1. Rise again; Q becomes 0. Stable D before and after the active edge is required. A manual tick in a clock component may represent only part of a cycle; always inspect the actual clock transition rather than assuming a tick is a full cycle.

| ID | Clock before→after | D | Expected Q after | Actual / evidence |
|---|---|---|---|---|
| PF14 | 0→1 | 0 | 0 | — |
| PF15 | 1→0 | 0 | 0 | — |
| PF16 | 0→0 | 1 | 0 | — |
| PF17 | 0→1 | 1 | 1 | — |
| PF18 | 1→1 | 0 | 1 | — |
| PF19 | 1→0 | 0 | 1 | — |
| PF20 | 0→1 | 0 | 0 | — |

**Checkpoint A:** record all preflight observations. Explain why 1→0 is not a capture, why a joined bus retains width, and why numeric observations matter. If an unknown persists, trace the input, clock, control and connection properties. Resolve or mark Blocked before proceeding to dependent live tests.

## 4. Phase B — gate-built arithmetic

### B1. Construct HA (half adder)

A half adder adds two one-bit values. Its XOR output represents the low bit and its AND output the carry to the next bit. The integer identity is `A+B=S+2C`.

Create a reusable circuit named `HA`. Add input pins A,B, each one bit, and output pins S,C, each one bit. Place one two-input XOR and one two-input AND. Branch A to one input of each gate and B to the other input of each. Attach XOR output to S and AND output to C; do not join the gate outputs. Label and save the circuit. Test directly on the HA canvas before instantiating it elsewhere.

```text
A,B --> [XOR] --> S
A,B --> [AND] --> C
```

| A | B | S | C |
|---|---|---|---|
| 0 | 0 | 0 | 0 |
| 0 | 1 | 1 | 0 |
| 1 | 0 | 1 | 0 |
| 1 | 1 | 0 | 1 |

Use IDs HA01–HA04 in row order. For example A=B=1 gives arithmetic 2, represented as S=0 and C=1 (2C+S=2). Observe each row and log both output bits, not just S. Four passing rows are mandatory.

### B2. Construct FA (full adder)

The full adder adds A, B and incoming carry Cin. Define `P=A⊕B`, `G=A∧B`, `H=P∧Cin`, `S=P⊕Cin`, `Cout=G∨H`. The identity is `A+B+Cin=S+2Cout`. Here G is an internal generate signal, not the guided variant name.

1. Create circuit `FA`; inputs A,B,Cin and outputs S,Cout, all one bit.
2. Place two instances of HA. Connect A,B to HA1's A,B inputs. HA1.S is P and HA1.C is G.
3. Connect P to HA2.A and Cin to HA2.B. HA2.S drives S. HA2.C is H.
4. Place a two-input OR: inputs G,H; output to Cout. Add internal probes P,G,H if helpful. Inspect the pin labels of both subcircuits, not their positions.
5. Save, derive all eight rows and observe every output pair. Use FA01–FA08 in row order.

```text
A,B --> HA1.A,B
HA1.S (P) --> HA2.A      Cin --> HA2.B
HA2.S --> S
HA1.C (G) --> OR input 0
HA2.C (H) --> OR input 1
OR output --> Cout
```

| A | B | Cin | S | Cout |
|---|---|---|---|---|
| 0 | 0 | 0 | 0 | 0 |
| 0 | 0 | 1 | 1 | 0 |
| 0 | 1 | 0 | 1 | 0 |
| 0 | 1 | 1 | 0 | 1 |
| 1 | 0 | 0 | 1 | 0 |
| 1 | 0 | 1 | 0 | 1 |
| 1 | 1 | 0 | 0 | 1 |
| 1 | 1 | 1 | 1 | 1 |

Worked example: A=1,B=0,Cin=1. P=1,G=0,H=1,S=0,Cout=1. Exact integer sum 2 agrees with `0+2×1`. In an error case inspect P and G before H and S; a correct Cout on one vector does not prove correct wiring.

### B3. Construct ADD4 (four-bit ripple-carry adder)

Build the four-bit adder using your FA, not a built-in adder as the computation core. If desired, a built-in adder may serve only as a separate reference design. The carry chain is directional from bit 0 to bit 3. The sum is modulo 16, with final carry available separately. `Vflag = c3⊕c4` detects signed overflow for this addition contract. `c3` enters the sign-bit adder, `c4` leaves it.

| Port | Direction | Width | Function |
|---|---|---|---|
| A, B | Input | 4 each | Operands |
| Cin | Input | 1 | c0 |
| SUM | Output | 4 | Low four sum bits |
| c3, c4 | Output | 1 each | Carry into / out of MSB |

1. Add circuit `ADD4`. Place input/output pins and set widths exactly as above. Place two four-way splitters and four FA instances `FA0`–`FA3`.
2. Route each split bit Ai to FAi.A and Bi to FAi.B. Connect external Cin to FA0.Cin (`c0`). Connect FA0.Cout→FA1.Cin (`c1`), FA1.Cout→FA2.Cin (`c2`), FA2.Cout→FA3.Cin (`c3`). Branch c3 to its output pin. FA3.Cout drives c4 output. Add c1,c2 probes for debugging.
3. Join FAi.S to the joiner's bit i branch; combined output drives SUM. Check width and mapping with a one-hot operand and B=0,Cin=0 before the required test sequence.
4. In an ADD4 test canvas (or directly in ADD4 with internal probes), observe SUM and c4 and compute Vflag using a one-bit XOR of c3,c4. Expose optional Vflag in the test harness, not necessarily in the reusable ADD4 interface. Keep the arithmetic result four bits even if carry is 1.
5. Verify c0 is explicitly set for each row; no clock is needed for ADD4. Wait until the carry chain and SUM have settled.

```text
c0 --> [FA0] --c1--> [FA1] --c2--> [FA2] --c3--> [FA3] --c4
       A0 B0         A1 B1         A2 B2         A3 B3
         |S0           |S1           |S2           |S3
Output S3 S2 S1 S0; carry out c4. Carry travels LSB to MSB.
```

| Bit | FA operand inputs | Incoming carry | Outgoing carry | Sum join position |
|---|---|---|---|---|
| 0 | A0,B0 | Cin/c0 | c1 | 0 |
| 1 | A1,B1 | c1 | c2 | 1 |
| 2 | A2,B2 | c2 | c3 | 2 |
| 3 | A3,B3 | c3 | c4 | 3 |

### B4. Required ADD4 expectations

Before observing, use two independent reasoning methods: (1) manually propagate carry bit by bit; (2) compute the exact unsigned integer total `u=A+B+Cin`, `SUM=u mod 16`, `C=1 if u≥16`, and the signed total using two's-complement interpretations. Signed overflow is 1 if signed A + signed B + Cin lies outside −8..7. The final carry and signed overflow are distinct. Cin is an arithmetic bit, not the operation selector.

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

Example A02: 3+5=8. In binary `0011+0101=1000`.

| i | Ai | Bi | ci | Si | c(i+1) |
|---|---|---|---|---|---|
| 0 | 1 | 1 | 0 | 0 | 1 |
| 1 | 1 | 0 | 1 | 0 | 1 |
| 2 | 0 | 1 | 1 | 0 | 1 |
| 3 | 0 | 0 | 1 | 1 | 0 |

So c3=1 and c4=0, Vflag=1, although C=0. The unsigned result 8 is representable; the exact signed result +8 is not. For A03, F+1=16 unsigned, SUM=0, C=1; signed −1+1=0, Vflag=0. These two examples show why a carry is not signed overflow. A07 has Cin=1 and A=F,B=0; it is not a subtraction operation, simply F+0+1.

Fill the following required result log after running each case. Retain a hand-drawn carry chain with bit labels for at least one vector.

| ID | Independently derived SUM/C/Vflag | Observed SUM/c3/c4/Vflag | Pass/Fail/Pending | Evidence / revision |
|---|---|---|---|---|
| A01 | — | — | Pending | — |
| A02 | — | — | Pending | — |
| A03 | — | — | Pending | — |
| A04 | — | — | Pending | — |
| A05 | — | — | Pending | — |
| A06 | — | — | Pending | — |
| A07 | — | — | Pending | — |
| A08 | — | — | Pending | — |

**Checkpoint B:** HA 4/4 rows, FA 8/8 rows, ADD4 8/8 rows; independently explain a carry chain and distinguish carry from signed overflow. Retest the primitive if the integrated output is wrong. Do not proceed on the basis of a screenshot of a single vector.

## 5. Phase C — construct and verify REG4

### C1. Storage contract and architecture

A register stores a value, unlike ADD4. The reusable wrapper `REG4` has IN[3:0], E, RST and CLK inputs and Q[3:0] output. Q changes only at a rising clock edge after settling. E is a synchronous enable, RST is active-high synchronous reset and overrides E. Define a four-bit MUX with selector s: `MUX(s,D0,D1)=D0 if s=0 else D1`.

```text
IN[3:0] ----> D1 of MUX E ----> D0 of MUX RST ----> D of REG4 ----> Q
Q[3:0] -----> D0 of MUX E       D1 = 0000          CLK rising      |
    ^                                                               |
    +---------------------------------------------------------------+
```

Here the block labeled REG4 inside the drawing is **bare storage**; the outer reusable circuit named REG4 includes both MUXes. The ports and selection rules remove ambiguity in the drawing. The Q feedback passes through the storage element, not a combinational loop.

| RST | E | Value captured at rising edge |
|---|---|---|
| 1 | any | 0000 |
| 0 | 0 | Q (hold) |
| 0 | 1 | IN |

Without a rising edge Q holds, assuming no asynchronous overrides. Do not infer Q from initial power-on state. Establish known Q with a deliberate synchronous reset capture. `any` means either legal 0 or 1, not an unknown voltage or undefined value.

### C2. Build the register wrapper

1. Create `REG4`, input pins IN (4 bits), E, RST, CLK (1 bit each), Q output (4 bits). Place a four-bit register primitive with rising trigger or four positive-edge DFFs wired to one shared CLK. If using four DFFs, split D by bit and join Q in corresponding bit order. Do not gate CLK using AND or OR.
2. Place two two-input four-bit MUXes with 1-bit select. First MUX `E`: D0=Q, D1=IN, select=E; output W (enable candidate). Second MUX `RST`: D0=W, D1=four-bit constant 0000, select=RST; output D.
3. Connect D to storage data input; storage Q branches to Q output and E MUX D0. Connect CLK directly to storage clock. If the storage primitive has native async reset, keep it inactive, and native enable active. In documented active-high clear implementations tie native clear to 0 and enable to 1; inspect your version's help. Never connect RST to asynchronous clear. Configure MUX enable active if present.
4. Add W,D probes for troubleshooting. Check Q and IN are separate signals. Set CLK=0, then set all controls. Inspect D before capture. Confirm positive-edge behavior using the preflight procedure. Save and label the revision.

### C3. Required register test sequence

Start with unknown/not yet established Q. Perform events in order; each row represents a stable observation after the indicated event. Lower CLK before the next intended rising edge. D may change before capture and after capture when feedback recomputes. Q is the stored value. The explicit first reset establishes the known state even if the tool happened to initialize Q to 0. Do not use direct poking of register state as a substitute for the reset test.

| ID | CLK before→after | IN | E | RST | Expected Q after | Actual / evidence |
|---|---|---|---|---|---|---|
| RG01 | 0→1 | 1010 | 0 | 1 | 0000 | — |
| RG02 | 1→0 | 1010 | 0 | 1 | 0000 | — |
| RG03 | 0→0 | 0110 | 1 | 0 | 0000 | — |
| RG04 | 0→1 | 0110 | 1 | 0 | 0110 | — |
| RG05 | 1→1 | 1001 | 1 | 0 | 0110 | — |
| RG06 | 1→0 | 1001 | 1 | 0 | 0110 | — |
| RG07 | 0→0 | 1111 | 0 | 0 | 0110 | — |
| RG08 | 0→1 | 1111 | 0 | 0 | 0110 | — |
| RG09 | 1→0 | 1111 | 0 | 0 | 0110 | — |
| RG10 | 0→0 | 1001 | 1 | 0 | 0110 | — |
| RG11 | 0→1 | 1001 | 1 | 0 | 1001 | — |
| RG12 | 1→0 | 1001 | 1 | 0 | 1001 | — |
| RG13 | 0→0 | 1111 | 1 | 1 | 1001 | — |
| RG14 | 0→1 | 1111 | 1 | 1 | 0000 | — |
| RG15 | 1→1 | 1111 | 1 | 0 | 0000 | — |
| RG16 | 1→0 | 1111 | 1 | 0 | 0000 | — |

For rows with control changes and no edge, apply those changes while clock is at the indicated level, then observe. For a rising row, prepare inputs at CLK=0 and hold them stable around the edge. RG13 is the critical reset-negative check: D=0000 but Q must still be 1001 before the edge. RG14 demonstrates reset dominates load. RG15 demonstrates deassertion of reset does not load data while high. Draw your own timeline including all clock events and Q predictions; add actual observations after running. Illustrative portion (not scaled to real time):

```text
Event          RG03 RG04 RG05 RG06 RG07 RG08
CLK after        0    1    1    0    0    1
                      ^                   ^
IN              6    6    9    9    F    F
E               1    1    1    1    0    0
Q after         0    6    6    6    6    6
```

**Checkpoint C:** correct initialization, two independent loads, high-phase and falling-edge hold, disabled rising-edge hold, non-edge reset assertion, simultaneous reset/load priority. Record all actual events, not just final Q. If native clear is accidentally active, Q may reset without a clock edge; if E port order is reversed, hold/load will be interchanged. Fix those causes before feedback integration.

## 6. Phase D — build the mini-datapath (guided G variant)

### D1. G_ALU: two-operation combinational unit

G_ALU accepts A,B (4 bits each) and MODE (1 bit), produces R (4 bits). There is no state or clock. `MODE=0: R=(A+B) mod 16`; `MODE=1: R=A⊕B` bitwise. Build with validated ADD4, a bitwise XOR path and a two-input four-bit MUX. G flags are optional, unlike the assessed ALU4; do not misrepresent an unselected adder flag as the selected operation's flag. If you choose to expose diagnostic c3/c4 or SUM, label them as raw ADD-path values.

1. Create circuit `G_ALU`, configure pins. Instantiate ADD4; connect A and B, tie Cin to a **one-bit 0** constant. Use SUM as ADD result. Optional probes show c3,c4.
2. Place XOR configured for two four-bit inputs or use four one-bit XOR gates with splitter/joiner. Connect corresponding bits of A and B. The XOR result is bitwise, not arithmetic addition.
3. Place two-input MUX, width 4, select width 1; connect D0=SUM, D1=XOR4, selector MODE, output R. Tie enable active if present; verify port numbering in help.
4. Test both modes with operands that distinguish outputs, not only zero. No clock input is used. Save and record before integration.

```text
A,B --> [ADD4, Cin=0] --> SUM  --> D0 of MUX MODE
A,B --> [XOR4] -----------------> D1 of MUX MODE
MODE --------------------------> selector
MUX output --------------------> R[3:0]
```

| ID | A | B | MODE | Expected R | Actual / evidence |
|---|---|---|---|---|---|
| GA01 | 3 | 5 | 0 | 8 | — |
| GA02 | 3 | 5 | 1 | 6 | — |
| GA03 | F | 1 | 0 | 0 | — |
| GA04 | F | 1 | 1 | E | — |
| GA05 | 8 | 8 | 0 | 0 | — |
| GA06 | 8 | 8 | 1 | 0 | — |
| GA07 | 0 | 0 | 0 | 0 | — |
| GA08 | 0 | 0 | 1 | 0 | — |

In GA02, `0011 XOR 0101=0110`, whereas GA01 gives `1000`; this pair exposes a reversed MODE port assignment. GA05/GA06 alone cannot discriminate that fault. These eight pre-integration checks are additional scaffolding; they do not replace the eight G sequence captures.

### D2. G_TOP: connect data and control

The top-level interface uses X[3:0], MODE, RST, WE, LOAD, CLK as inputs, Q[3:0] and R[3:0] as visible outputs. WE authorizes updating state, LOAD selects direct input versus computed result. A reset is authorized regardless of WE and LOAD at a rising edge. The circuit is a manually controlled accumulator, not an instruction-executing CPU.

| Signal | Width | Role |
|---|---|---|
| X | 4 | External operand/direct load value |
| MODE | 1 | ADD=0, XOR=1 |
| LOAD | 1 | 0 selects R; 1 selects X |
| WE | 1 | 0 holds; 1 permits selected value capture |
| RST | 1 | Active-high synchronous reset, highest priority |
| CLK | 1 | Manual positive-edge capture |
| R | 4 | Continuously computed ALU result |
| Q | 4 | Stored accumulator value |
| L, W, D | 4 each | Optional internal probes for load, write and reset candidates |

```text
Q[3:0] -----> G_ALU A        X[3:0] -----> G_ALU B
MODE -------> G_ALU MODE     G_ALU output R

R ----------> D0 |MUX LOAD| --> L (load candidate)
X ----------> D1 |        |     selector = LOAD
Q ----------> D0 |MUX WE  | --> W (write candidate)
L ----------> D1 |        |     selector = WE
W ----------> D0 |MUX RST | --> D (register input)
0000 -------> D1 |        |     selector = RST
D ----------> [bare positive-edge storage] --> Q[3:0]
CLK --------> [storage clock port]            Q feeds back above
```

**Use the tested wrapper, not duplicated control logic.** Create circuit G_TOP and instantiate your validated G_ALU and REG4 wrapper from Phase C. Only the LOAD MUX is external; the WE and RST MUXes are already inside REG4, where WE maps to E. This is exactly equivalent to the expanded diagram. If you use bare storage instead, implement all three MUXes explicitly and retest; do not combine both designs. The following exact connections are your wiring checklist.

| Source | Destination |
|---|---|
| REG4.Q | G_ALU.A and top output Q |
| X | G_ALU.B and LOAD MUX.D1 |
| MODE | G_ALU.MODE |
| G_ALU.R | LOAD MUX.D0 and top output R |
| LOAD | LOAD MUX selector |
| LOAD MUX output L | REG4.IN |
| WE | REG4.E |
| RST | REG4.RST (wrapper control, not native clear) |
| CLK | REG4.CLK |

1. Set widths before wiring. Place probes Q, R and L (W/D via internal inspection if available). Ensure no driver is connected to another output. Verify subcircuit pins by their labels. Every MUX uses known select and enable values.
2. Check LOAD selection in isolation with different R and X (use a separate test copy if needed); check G_ALU independently using GA01–GA08; check REG4 independently using RG01–RG16. Then connect the feedback from Q to A. Avoid unregistered feedback loops.
3. Set CLK=0. Set MODE, X, RST, WE, LOAD explicitly. At reset, D must be zero even if WE=1, LOAD=1. Record Q before edge if known, but do not assume it. Capture once, wait, lower clock. Now Q=0 is established.
4. Keep clock low while preparing controls for every subsequent test; inspect Q and R. Capture once on 0→1, observe Q after settling, then lower and verify hold. Never count a rising edge twice because R recomputes. If you change inputs while high for a specified negative test, restore controls before the next row.

### D3. Exact next-state and priority equations

```text
R = (Q+X) mod 16       when MODE=0
R = Q XOR X            when MODE=1
L = R                  when LOAD=0; else X
W = Q                  when WE=0; else L
D = W                  when RST=0; else 0000
Q_after = D_before     on rising edge; else Q_before
```

| RST | WE | LOAD | Q after rising edge |
|---|---|---|---|
| 1 | any | any | 0000 |
| 0 | 0 | any | Q before |
| 0 | 1 | 1 | X |
| 0 | 1 | 0 | R before |

R and L can change even when Q holds. If WE=0, the feedback route is selected, so D=Q unless reset overrides. A single rising edge captures the **pre-edge** D, and after propagation the new Q can cause a different R. This does not itself create another clock edge.

### D4. Required G01–G08 trace

Each row is a rising-edge event; lower the clock after every row. All data values in the table are hex shorthand for four-bit vectors; MODE, RST, WE and LOAD are one-bit controls. The first pre-edge Q/R is not part of the comparison because it may be unknown. Preserve actual values separately from the supplied oracle.

| ID | X | MODE | RST | WE | LOAD | Q before | R before | Q after |
|---|---|---|---|---|---|---|---|---|
| G01 | A | 0 | 1 | 1 | 1 | unknown | unknown | 0 |
| G02 | 6 | 0 | 0 | 1 | 1 | 0 | 6 | 6 |
| G03 | 3 | 0 | 0 | 1 | 0 | 6 | 9 | 9 |
| G04 | 5 | 1 | 0 | 1 | 0 | 9 | C | C |
| G05 | F | 0 | 0 | 0 | 1 | C | B | C |
| G06 | 2 | 0 | 0 | 1 | 0 | C | E | E |
| G07 | 7 | 1 | 1 | 1 | 1 | E | 9 | 0 |
| G08 | 9 | 1 | 0 | 1 | 1 | 0 | 9 | 9 |

How to derive the trace:

- G01: regardless of previous state, RST=1 selects zero before capture. G02: Q=0, ADD R=6; direct load captures X=6.
- G03: Q=6, X=3, ADD R=9; ALU capture sets Q=9. If controls remain, post-edge R recomputes to C (9+3=12). Record R=9 before and Q=9 after, not R=C as the pre-edge result.
- G04: Q=9 (`1001`), X=5 (`0101`), XOR R=C (`1100`), Q becomes C. Post-edge R becomes 9 if X/MODE unchanged.
- G05: C+F=27, low four bits B; LOAD=1 selects F, but WE=0 selects Q=C. The output R=B remains meaningful without committing it.
- G06: C+2=E; WE=1, LOAD=0 captures E. G07: E XOR 7=9; reset wins over direct load, captures 0. G08: 0 XOR 9=9; direct load captures 9.

### D5. Required non-edge observations

Insert these events without advancing the prescribed rising-edge trace. The controls and values below are specified to expose errors; if using a clock component, inspect the actual clock level. Always restore the next trace row's inputs before its intended edge.

| ID | When / action | Expected Q | Expected R while changed | Actual / evidence |
|---|---|---|---|---|
| GN01 | Immediately after G03 while CLK=1, change X from 3 to 1, MODE stays ADD | 9 | A | — |
| GN02 | Restore X=3 at CLK=1 | 9 | C | — |
| GN03 | Lower CLK after G03 | 9 | C | — |
| GN04 | Before G06, CLK=0 after G05, set RST=0, WE=1, LOAD=1, X=F, MODE=0 | C | B | — |
| GN05 | Still CLK=0 with Q=C, assert RST=1 | C | B | — |
| GN06 | Still CLK=0, deassert RST and restore G06 inputs (X=2, MODE=0, WE=1, LOAD=0) | C | E | — |

At GN04, L=F and W=F; D=F because reset is low. Q stays C without edge. At GN05 D becomes 0 but Q remains C. GN06 restores the actual G06 candidate E. These tests discriminate an improperly level-sensitive storage element or asynchronous reset. Falling-edge hold must also be observed after **each** G row; GN03 is one explicitly indexed example. Record all falling observations in the G log.

### D6. Integration observation worksheet

Fill this table with actual observations and your own independently derived predictions. The oracle is above; do not copy expected values into actual columns. For the first row, record the actual observed pre-edge state if shown, but do not require a match to a particular prior value.

| ID | Derived R_before/Q_after | Actual Q_before/R_before | Actual Q_after | Actual Q after falling edge | Status | Evidence / revision |
|---|---|---|---|---|---|---|
| G01 | — | — | — | — | Pending | — |
| G02 | — | — | — | — | Pending | — |
| G03 | — | — | — | — | Pending | — |
| G04 | — | — | — | — | Pending | — |
| G05 | — | — | — | — | Pending | — |
| G06 | — | — | — | — | Pending | — |
| G07 | — | — | — | — | Pending | — |
| G08 | — | — | — | — | Pending | — |

**Checkpoint D:** GA test results, all G01–G08 rising-edge observations, every falling-edge hold, non-edge control changes and reset assertion must match the functional contract. Explain G03's pre-/post-edge arithmetic and G05's hold. If you cannot explain them, return to topics 05, 09, 10 and 12 before claiming completion.

## 7. Phase E — verify, troubleshoot, document and reproduce

### E1. Evidence record and traceability

Use the practical register E02 in [learning-notes.md](../learning-notes.md). Store actual circuit source, labeled diagrams/screenshots and the test log in the approved local workspace. Use a case ID plus circuit revision to relate a test to the exact circuit. The table below is a blank template; create one row per actual execution (including failed attempts and regressions). For combinational tests, mark Q and clock N/A; for unknown state record unknown. For every row, record exact input width and controls. A screenshot is supplemental evidence, not proof of every vector.

| Case ID | Revision | Input bits / controls | Clock event | Q_before | Predicted R/Q_after or unit outputs | Observed R/Q_after or unit outputs | Status | Evidence / notes |
|---|---|---|---|---|---|---|---|---|
| — | — | — | — | — | — | — | Pending | — |

Keep three distinct categories:

- **Supplied expectation:** an instructional oracle in this document.
- **Independent prediction:** your own written Boolean evaluation, integer check or state trace prepared before simulation.
- **Observed result:** the numeric value you actually obtained under a recorded circuit revision. Verified means the actual result was compared with the independently justified expected result and supported by traceable evidence.

For each HA/FA row log all outputs; for ADD4 log SUM,c3,c4,Vflag; for REG4 log every event; for G_ALU log both MODE results; for G_TOP log pre-edge Q and R, post-edge Q, falling-edge Q and explicit non-edge observations. Add separate records if a test is repeated. Actual fields throughout this document are intentionally blank.

### E2. Troubleshooting by signal isolation

If a test fails, first check whether your independent prediction is valid. Next inspect the earliest incorrect signal, not just the final output. Change one cause at a time, save a revision and rerun the failed case plus related tests. Never hide a mismatch by changing expected values to match observation.

| Symptom | Likely cause | Discriminating check / corrective action |
|---|---|---|
| Unknown or error-valued wire | Floating port, wrong width, competing outputs | Inspect inputs and junctions; connect explicit constants; use one driver per net |
| One-hot bus positions wrong | Splitter mapping reversed | Use 0001,0010,0100,1000; map branch by bit number |
| Carry missing across bit 1 | Wrong FA carry connection | Test 0011+0001=0100 versus 0010+0001=0011; inspect c2 and FA1.Cout |
| Carry-in has no effect | Cin disconnected or wrongly tied | 2+4 with Cin=0→6 and Cin=1→7; inspect c0 |
| Carry reported as overflow | c3/c4 confused or flag wired to c4 | A03 and A04 discriminate; inspect XOR of c3,c4 |
| ADD/XOR reversed | MODE MUX D0/D1 swapped | 3,5 gives ADD=8 and XOR=6; correct port mapping |
| Direct load captures R | LOAD MUX reversed | Use Q=6,X=3,MODE=0; R=9 differs from X=3 |
| WE=0 still updates Q | E MUX order reversed, feedback wrong | Compare G05 with WE=1 in a separate controlled test |
| RST clears immediately | Native async clear wired to RST | With known nonzero Q and CLK=0 check RST assertion; use reset data MUX and tie clear inactive |
| Capture occurs falling or high phase | Wrong trigger or latch instead of DFF | Repeat PF17–PF20; select positive-edge storage |
| Repeated unexpected captures | Automatic clock/ticks or manual transitions miscounted | Disable auto ticks, inspect CLK level before and after each operation |
| Post-edge R appears incorrect | Compared against pre-edge R | Log Q_before/R_before, Q_after and recomputed R separately |

For a diagnostic prediction, consider a separate test state Q=6,X=3,MODE=0, RST=0,WE=1. LOAD=0 should capture 9; LOAD=1 should capture 3 when starting again from the same Q. An incorrect selector mapping reverses those results. Use explicit reset and direct load to reestablish Q for each comparison. This is a hypothetical discriminating test, not an observed fault. You need not deliberately inject a fault in this guided lab (the independent lab requires one). If there was no fault after actual tests, record that fact, not an invented repair.

| Fault ID | Failing case / revision | Expected vs observed | Suspected cause | Discriminating test | Corrected revision | Regression evidence / status |
|---|---|---|---|---|---|---|
| — | — | — | — | — | — | — |

### E3. Save, reopen and reproduce

1. Save the verified circuit with meaningful names and revision; preserve its reusable subcircuits and note dependencies. Save a diagram of the full circuit with port labels, widths, selector mapping and feedback path. Capture only necessary synthetic values, not identifying paths.
2. Close and reopen the saved circuit in the same approved environment. Verify named subcircuits and pin settings remain correct. Do not assume runtime state persists across reopening.
3. Execute an explicit synchronous reset, then direct load Q=6 and reproduce G03 with X=3, MODE=0, RST=0,WE=1,LOAD=0. Predict R=9 before edge, Q=9 after, R=C after settling if inputs held. Lower clock and record Q holds. This is a proposed reproducibility check, not an additional supplied G sequence row.
4. Record revision, reopening procedure, exact controls, actual observations and evidence references. If a reopened test fails, inspect dependencies and configuration; do not mark reproducible until the rerun succeeds.

| Evidence item | Required content | Learner reference / status |
|---|---|---|
| Environment | OS, version, provenance, configuration and date | — / Pending |
| Circuit source | Editable circuit, named HA/FA/ADD4/REG4/G_ALU/G_TOP | — / Pending |
| Architecture diagrams | Labeled data and control paths, widths, carry and clock | — / Pending |
| Prediction sheet | Independent derivations and state traces | — / Pending |
| Unit observations | Preflight, HA/FA, ADD4, REG4, G_ALU | — / Pending |
| Integration observations | G01–G08, non-edge and falling-edge tests | — / Pending |
| Remediation log | Actual discrepancies and regressions, or verified no-fault statement | — / Pending |
| Reopen and reproduce | Actual reset/load/reproduction results | — / Pending |
| Reflection | Explanation of hold versus ALU change and simulation limits | — / Pending |

## 8. Guided completion, reflection and handoff

Before marking this lab complete, answer without relying on the supplied prose:

1. Why are two HA blocks and an OR sufficient for FA? Explain one input row and its integer identity.
2. Why does a four-bit result of 0 not necessarily mean no carry or no signed overflow? Give A03/A05 contrasts.
3. Why does RST alone not clear Q in REG4? Describe the two MUXes and the rising edge.
4. In G03 why can R change from 9 to C after Q captures 9? Why does this not perform a second addition into Q?
5. During G05 why does LOAD=1 not override WE=0? During G07 why does reset override both?
6. How could you distinguish a swapped MODE MUX from an adder problem? Name a test and the internal probes.
7. What does successful ideal functional simulation establish, and what does it not establish about real hardware timing, analog voltages and exhaustive correctness?

Self-check: 1 uses P,G,H and `Cout=G∨H`; 2 F+1 has C=1,V=0 while 8+8 has C=1,V=1; 3 synchronous RST changes D, not stored Q until rising; 4 combinational feedback uses newly captured Q with no new edge; 5 priority reset > hold > selected route; 6 compare raw SUM/XOR for distinct operands and observe selected R; 7 tested functional behavior under recorded conditions, not physical measurements, hardware timing sign-off, or universal correctness.

Use the module 0/1/2 scale: 0 cannot perform/explain; 1 guided or partial performance; 2 independent correct performance with explanation. Guided score 1 is acceptable as a learning checkpoint, not final mastery. All required live observations still need to agree for guided completion. Safety and evidence integrity are vetoes, not points to trade off. Paper-only completion is not the live gate.

| Competency | Completion condition | Score / evidence |
|---|---|---|
| Environment readiness | Preflight live tests observed and recorded | Pending / — |
| Gate composition | HA 4/4 and FA 8/8 correct | Pending / — |
| Four-bit arithmetic | A01–A08 correct; carry and overflow explained | Pending / — |
| Register | Initialization, two loads, hold, non-edge, synchronous reset dominance | Pending / — |
| G_ALU | Both modes verified independently before integration | Pending / — |
| G_TOP | G01–G08 match; falling/non-edge tests and reset invariants pass | Pending / — |
| Reproducibility | Saved/reopened circuit and one representative case reproduced | Pending / — |
| Reflection and evidence | Actual artifacts, traceability, mismatch handling and explanation | Pending / — |

- [ ] I have recorded actual results for all required rows, not only copied expected results.
- [ ] I have corrected and rerun any failed cases and retained the original failure record.
- [ ] I have reproduced a case after reopening the editable source.
- [ ] I have cleared safety and evidence-integrity vetoes.
- [ ] I can explain why R can change while Q is held and why pre-edge values matter.
- [ ] I have indexed the evidence in learning-notes E02.

**Decision:** Pending until the learner completes the live checks. Record date, circuit revision, evidence links, gaps, corrective action and fresh recheck date in learning-notes. Do not manufacture a score or assume completion because this guide was read. If the simulator is unavailable, retain your paper predictions, report the blocker and obtain approved access before declaring guided completion.

**Next scheduled learning file:** `02-independent-practice-and-evidence.md`. The next lab transfers the method to three-bit arithmetic/storage/ADD-XOR, counter and FSM verification, fresh cases and a deliberate fault in a disposable copy. Do not treat this guided implementation as independent evidence or silently change its width to claim independent mastery. The assessed project later expands to four operations and its own 24/24 acceptance criteria. The current lab is not production hardware or a CPU.
