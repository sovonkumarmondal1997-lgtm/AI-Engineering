# 09 — Latches, Flip-Flops and Registers

**Module:** 03-Digital-Logic-and-Computer-Building-Blocks  
**Category:** C02-Computer Hardware and Processor Architecture  
**Stage:** Computer Fundamentals — Computer & Digital Foundation  
**Lesson type:** Core theory, mathematical reasoning and guided digital simulation  
**Version:** 1.0

## 1. Why a computer needs storage

In lesson 08 you built an ALU whose output depends on its current operands and opcode. Suppose its input changes immediately after a calculation. Even if the old result was correct, the ALU does not preserve it. To use that result later, a computer needs a separate mechanism that remembers bits. A storage element is a circuit whose logical state can depend on past input events, not just the present input.

Consider an accumulator that must add three numbers in succession. The first addition produces a result; the second must use that result as an operand. A register retains the first result while the ALU prepares the next computation. The register captures a new result only at a specified event. Arithmetic and state storage together make repeated computation possible.

```text
                 combinational                  sequential
 operands ----> [ ALU ] ---- result ----> [ register ] ----> stored Q
                    ^                         ^                 |
                    |                     capture event         |
                    +------ optional feedback via routing ------+
```

This is a functional illustration, not a complete accumulator or electrical wiring diagram. The feedback path passes through storage; it is not an uncontrolled combinational loop. A stored value can be read continuously from Q while the candidate next value changes at D. A register in this lesson stores data while powered and operated within its design constraints; it is not persistent storage such as an SSD.

## 2. Prerequisites, objectives and learning depth

Review [05-combinational-versus-sequential-logic.md](05-combinational-versus-sequential-logic.md), [06-multiplexers-decoders-and-encoders.md](06-multiplexers-decoders-and-encoders.md) and [08-arithmetic-logic-unit-from-gates.md](08-arithmetic-logic-unit-from-gates.md). Use [10-clocks-clock-edges-and-synchronization.md](10-clocks-clock-edges-and-synchronization.md) later for detailed timing; the edge definitions needed here are provided below. No programming, HDL, paid infrastructure or physical electronics work is required.

Before proceeding, independently answer these readiness checks:

| Prompt | Expected reasoning |
|---|---|
| What does a NOR gate output when both inputs are 0? | 1; it negates inclusive OR. |
| What is the output of a 2-to-1 MUX when its select is 0? | D0, regardless of D1, once settled and with valid inputs. |
| Does a combinational ALU remember its previous output? | No; the settled result follows current inputs. |
| What does a four-bit vector contain? | Four bits, conventionally written bit 3 to bit 0. |
| What is the difference between present state and next state? | Present state is the stored value now; next state is the value to be captured at the defined update event. |

If an answer is missing, revisit the relevant earlier lesson and solve a different example before continuing. Record the date, prerequisite status and any correction in [learning-notes.md](learning-notes.md), entry L09.

By the end you should be able to:

1. Derive the stable behavior of an active-high NOR SR latch and explain the forbidden input combination.
2. Distinguish transparent D latches from positive-edge D flip-flops using identical input waveforms.
3. Trace a four-bit register with load enable, synchronous reset and non-edge hold.
4. Explain and construct a feedback MUX and reset MUX connected to an edge-triggered storage primitive.
5. Demonstrate reset priority, including a reset asserted while the clock remains unchanged.
6. Independently implement and test a three-bit variation, and record expected and actual results separately.

| Depth | Scope |
|---|---|
| M — Master | SR table, D latch and DFF behavior, rising and falling edges, four-bit register contract, synchronous reset, enable priority, safe functional simulation and independent traces. |
| I — Introductory | Bistability, opposite-phase master/slave architecture, setup/hold intuition, storage versus RAM and real implementation trade-offs. |
| D — Deferred | Detailed timing and synchronization (10); counter/FSM (11); datapath (12); processor register files (module 04 and later); transistor-level latch characterization, SRAM/DRAM cells, physical timing closure and HDL (later specialist work). |

## 3. Notation and event model

We use positive logic and the same Boolean notation as lessons 03–08. `¬` means NOT, `∧` AND, `∨` OR, `⊕` XOR. `Q` is the current stored state; `Q_next` is the state after the next specified capture event. `Qbar` denotes the second output of the SR latch, not a promise that it is always complementary. `D` denotes data in this lesson. `X` in an observation denotes unknown/unresolved, not the binary digit zero. `IN[3:0]` is an input vector, bit 3 on the left.

| Signal | Width | Meaning |
|---|---:|---|
| S, R | 1 each | Active-high set and reset of the conceptual NOR SR latch (R here is not the ALU result). |
| G | 1 | Active-high D latch gate; high means transparent. |
| D, Q | 1 each for a DFF | Data input and stored output. |
| CLK | 1 | Clock, a timing reference; rising transition is 0→1 and falling is 1→0. |
| IN, Q | 4 each for REG4 | External register input and current register output. |
| E | 1 | Synchronous load enable, active high. |
| RST | 1 | Module's active-high synchronous reset, priority over E. |

A clock level and a clock edge are different. The sequence `0, 1, 1, 0` contains one rising edge, a steady high interval, and one falling edge. A steady 1 is not a second rising edge. A positive-edge storage device samples data on 0→1 only. All tables refer to settled observations after each event, under valid input and stable-control assumptions; they omit physical propagation times. Set inputs while the clock is low and allow settling before capture; keep them stable until the captured output has settled. Detailed setup and hold constraints are addressed in lesson 10.

## 4. SR latch: how feedback stores a bit

### 4.1 Stable state and feedback

An SR (set/reset) latch is a basic one-bit memory element. Feedback means a signal from a circuit is routed back to affect its input. Two mutually reinforcing stable configurations can encode one bit. A circuit with two stable states is called bistable. Feedback alone does not guarantee reliable storage: an inappropriate loop can oscillate, fail to initialize, or produce unresolved signals. We analyze a specific cross-coupled NOR circuit, not arbitrary feedback.

In the active-high NOR convention used here the equations are:

- `Q = ¬(R ∨ Qbar)`
- `Qbar = ¬(S ∨ Q)`

The original functional circuit is:

```text
 R ------> [NOR] ----> Q ---------+
             ^                    |
             |                    v
             +------ Qbar <----- [NOR] <--- S
                         feedback from Q to lower NOR
```

Each NOR has two independent input ports. The upper NOR takes R and the lower NOR output Qbar; the lower NOR takes S and the upper NOR output Q. The outputs are not shorted together. Wires carry a value from one output to one or more inputs. The feedback connections are intentional for this conceptual storage circuit.

### 4.2 Deriving every stable input case

**Set:** S=1, R=0. The lower NOR receives a 1, so Qbar=0 independent of Q. The upper NOR receives 0 and 0, yielding Q=1. Substitution into both equations gives (Q,Qbar)=(1,0), a self-consistent state.

**Reset:** S=0, R=1. The upper NOR is forced to Q=0; the lower NOR sees 0 and 0, yielding Qbar=1. The state (0,1) is stable.

**Hold:** S=0, R=0. The equations reduce to Q=¬Qbar and Qbar=¬Q. Both (0,1) and (1,0) satisfy the equations. The previous legal state determines which solution the circuit retains, under valid operating conditions. The equations do not identify a unique power-on value. If there is no known prior initialization, mark Q unknown.

**Forbidden:** S=1, R=1. Both NOR gates are forced to zero while those inputs are asserted. This violates the normal complementary-output relationship. When both inputs are released, the eventual legal state depends on physical timing and other effects. Do not predict a particular stored bit from an ideal truth table or simulator warning. The pair is forbidden for ordinary operation, even though its asserted steady outputs can be calculated.

| S | R | Expected stable behavior |
|---|---|---|
| 0 | 0 | Hold previous valid Q (unknown if never initialized) |
| 1 | 0 | Set Q=1 |
| 0 | 1 | Reset Q=0 |
| 1 | 1 | Both outputs 0 while asserted; forbidden for normal use; release can resolve unpredictably |

The stable solutions are listed below to make the hold ambiguity explicit.

| S | R | Stable (Q,Qbar) pairs satisfying both equations |
|---|---|---|
| 0 | 0 | (0,1) or (1,0) |
| 0 | 1 | (0,1) |
| 1 | 0 | (1,0) |
| 1 | 1 | (0,0), forbidden for normal storage |

This is the active-high NOR latch. A cross-coupled NAND SR latch typically has active-low set/reset controls, and its input table differs. Do not exchange the tables. We do not require physical SR latch construction or an uncontrolled feedback simulation.

### 4.3 Worked legal sequence

Initially Q is unknown. Assert reset alone, then release it. Set, then hold, then reset and hold again. The expected settled pairs are:

| Event | S | R | Q | Qbar | Reason |
|---|---|---|---|---|---|
| S1 | 0 | 1 | 0 | 1 | Reset initializes |
| S2 | 0 | 0 | 0 | 1 | Hold |
| S3 | 1 | 0 | 1 | 0 | Set |
| S4 | 0 | 0 | 1 | 0 | Hold |
| S5 | 0 | 1 | 0 | 1 | Reset |
| S6 | 0 | 0 | 0 | 1 | Hold |

No clock is needed for the conceptual SR latch. Each event is an input change followed by settling; a particular input event can change state. These are paper predictions only.

## 5. D latch: level-sensitive controlled storage

### 5.1 Derive the control inputs

The SR latch has two independent controls and a forbidden combination. A data latch can instead accept one desired data bit D and a gate input G. In an ideal gated NOR SR design, derive:

`S = G ∧ D`, `R = G ∧ ¬D`

| G | D | S | R | Settled Q behavior |
|---|---|---|---|---|
| 0 | 0 | 0 | 0 | Hold |
| 0 | 1 | 0 | 0 | Hold |
| 1 | 0 | 0 | 1 | 0 |
| 1 | 1 | 1 | 0 | 1 |

For valid, settled Boolean inputs, S and R cannot both be 1 because `S ∧ R = G ∧ D ∧ ¬D = 0`. This is a steady-state identity, not a guarantee that arbitrary physical gates never glitch during transitions. If G=1, the latch is transparent: Q follows D after settling. When G returns to 0, the latch retains the value captured at closing, provided timing constraints are met. G=0 is the hold condition, not a command to store zero.

```text
 D ----> AND1 input 0       AND1 output S ----> S of [NOR SR latch]
 G ----> AND1 input 1                                | Q output
 ¬D ---> AND2 input 0       AND2 output R ----> R of [same latch]
 G ----> AND2 input 1                                |
 D ----> [NOT] ----> ¬D                              +----> Q
```

The two AND blocks each receive G on their second port; the upper data port receives D, the lower receives ¬D. They feed the corresponding S and R pins separately. This is a conceptual connection map rather than a lab build requirement.

An alternative functional model is a feedback selector: MUX data input 0 receives Q, data input 1 receives D, select G chooses which value is presented to the storage implementation. It yields `Q_after = (¬G ∧ Q_before) ∨ (G ∧ D)` for a stable observation under the latch assumptions. An arbitrary unqualified MUX with a wire loop is not a reliable physical latch; implementations need suitable switching behavior and timing. Use a documented built-in level-sensitive latch if available; otherwise do paper traces. Do not emulate it by repeatedly poking the stored bit itself.

### 5.2 Compare open and closed behavior

Start with Q=0, G=0, D=0. Raise G while D=0: Q stays 0. With G high, change D to 1: Q becomes 1. Change D back to 0 while G stays high: Q becomes 0. Change D to 1 again, allow settling, then lower G: Q remains 1. Now change D to 0 while G remains low: Q stays 1. The latch follows data throughout its open interval, not just at the opening transition.

## 6. D flip-flop: edge-triggered capture

A D flip-flop (DFF) stores one bit. Under our positive-edge convention, the DFF captures D only at the rising edge of CLK, assuming no asynchronous override and stable input around that edge. If no rising edge occurs, its settled output holds. A falling-edge DFF is a different configuration; a level-sensitive trigger is different again.

```text
 D --------> | D       Q | ------> Q
 CLK ------> | >         |
             |   DFF     |
```

The `>` represents the edge-trigger clock port. This is a functional symbol; the simulator may use different shapes. Verify the actual trigger setting, not only the drawing. A clock input is neither the data input nor the reset input.

### 6.1 Why opposite-phase latches work conceptually

A positive-edge master/slave DFF can be understood as two latches in series. While CLK=0 the master is open and follows D; the slave is closed and preserves the previous external Q. At the rising edge the master closes and the slave opens to the captured master value. During the high phase the master's value remains fixed, so subsequent D changes do not propagate to Q. At the falling edge the slave closes before the master becomes transparent again under the intended timing discipline.

```text
 D ----> [master latch] ---- M ----> [slave latch] ----> Q
            open CLK=0                 open CLK=1
                  ^                          ^
                  +------ clock phases ------+
```

This is a conceptual implementation; real clocking circuitry must avoid unintended transparency overlap and meet timing constraints. Do not build this by simply connecting arbitrary inverted-clock gates and assuming a reliable DFF. Use a built-in DFF in required simulations. No exact internal circuit, area or transistor count is asserted for all flip-flops.

| Component | Control event | Output behavior |
|---|---|---|
| D latch | G high | Follows D while open |
| D latch | G low | Holds |
| DFF (positive edge) | 0→1 | Captures D |
| DFF (positive edge) | No rising edge | Holds (assuming no asynchronous override) |

### 6.2 Same data, same control, different behavior

Compare an active-high latch whose G receives the control waveform with a positive-edge DFF whose CLK receives the same waveform. Both start with Q=0, control=0. The data is stable around each edge. Each row is a new settled observation, not an equally spaced physical time interval.

| Event | Control before→after | D | Latch Q | DFF Q |
|---|---|---|---|---|
| W0 | 0→0 | 0 | 0 | 0 |
| W1 | 0→0 | 1 | 0 | 0 |
| W2 | 0→1 | 1 | 1 | 1 |
| W3 | 1→1 | 0 | 0 | 1 |
| W4 | 1→1 | 1 | 1 | 1 |
| W5 | 1→1 | 0 | 0 | 1 |
| W6 | 1→0 | 0 | 0 | 1 |
| W7 | 0→0 | 1 | 0 | 1 |
| W8 | 0→0 | 0 | 0 | 1 |
| W9 | 0→1 | 0 | 0 | 0 |

```text
Event    W0 W1 W2 W3 W4 W5 W6 W7 W8 W9
G/CLK     0  0  1  1  1  1  0  0  0  1
                ^                    ^  rising-edge captures
D         0  1  1  0  1  0  0  1  0  0
Latch Q   0  0  1  0  1  0  0  0  0  0
DFF Q     0  0  1  1  1  1  1  1  1  0
```

At W3 and W5 the latch changes because it is open; the DFF holds despite the same D. At W6 the falling edge closes the latch and does not trigger the DFF. At W9 the DFF captures 0. Real outputs settle after propagation or clock-to-Q delay; the diagram does not specify numeric timing. If data changes too close to a real edge, capture cannot be guaranteed by this ideal model.

## 7. Four-bit register: parallel storage with controlled update

A register groups storage bits into a word. Four positive-edge DFFs sharing one clock can store a four-bit vector. Each bit captures its own data input at the same specified logical event. The model assumes valid timing at all bits, not physically simultaneous output transitions with zero delay.

```text
 D3 ---> D of [DFF3] ---> Q3    CLK ---> clock of DFF3
 D2 ---> D of [DFF2] ---> Q2    CLK ---> clock of DFF2
 D1 ---> D of [DFF1] ---> Q1    CLK ---> clock of DFF1
 D0 ---> D of [DFF0] ---> Q0    CLK ---> clock of DFF0
 (All four CLK labels denote branches of the same clock signal.)
```

This is parallel capture, not a serial shift register. Bit i at D connects to bit i of storage; use splitters with verified bit mapping if representing a bus. A four-bit register has 16 possible bit patterns. It does not contain 16 addressable words: RAM includes an address selection mechanism and a collection of memory locations. The register may be volatile even when it can remember a value over many clock cycles.

### 7.1 Derive synchronous load enable

The requirement is to retain old Q when E=0 and capture IN when E=1. Reuse the two-input MUX equation from lesson 06. For each bit i:

`L_i = (¬E ∧ Q_i) ∨ (E ∧ IN_i)`

When E=0, L_i=Q_i. When E=1, L_i=IN_i. Without reset, L is the candidate D for all storage bits. Even when E changes, Q does not change until a rising edge. Feed Q back to the MUX, not directly to a second driver on the D wire. The MUX is combinational, and the DFF interrupts the feedback path.

### 7.2 Add explicit active-high synchronous reset

Reset must override load enable. Insert another 2-to-1 MUX after the enable MUX: data input 0 receives L; input 1 receives a four-bit zero constant; select is RST.

`D_i = (¬RST ∧ L_i) ∨ (RST ∧ 0) = ¬RST ∧ L_i`

The Boolean simplification shows why the input becomes zero when reset is high. Implement the explicit reset MUX for consistency with this module's circuit architecture, not a native asynchronous clear pin.

```text
 IN[3:0] ----> D1 of MUX E ----> D0 of MUX RST ----> D of REG4 ----> Q
 Q[3:0] -----> D0 of MUX E       D1 = 0000          CLK rising      |
     ^                                                               |
     +---------------------------------------------------------------+
```

The notation `D0 of MUX E` and `D1 of MUX E` names the two MUX data ports, not bit positions. `D0 of MUX RST` receives the whole L vector. The feedback originates at the stored output Q and goes only to the enable MUX's data input 0. CLK goes only to the storage clock port. In this diagram REG4 denotes the bare four-bit storage stage, not a second already-wrapped register containing more enable/reset MUXes.

| Component | Port | Connection |
|---|---|---|
| Enable MUX, 4-bit | D0 | Q[3:0] |
| Enable MUX | D1 | IN[3:0] |
| Enable MUX | select | E |
| Reset MUX, 4-bit | D0 | L (enable MUX output) |
| Reset MUX | D1 | constant 0000 (4-bit) |
| Reset MUX | select | RST |
| Bare storage, 4-bit | D | reset MUX output |
| Bare storage | clock | CLK, rising-edge configured |
| Bare storage | native enable, if present | documented active level, normally 1 |
| Bare storage | native asynchronous clear/preset, if present | documented inactive levels, normally 0 for active-high pins |
| Bare storage | Q | output probe and enable MUX D0 |

The wrapper interface is called REG4 in the project acceptance criteria: IN, E, RST, CLK → Q. Do not duplicate its internal MUXes when instantiating the already tested wrapper in a later datapath. For an approved alternative simulator, verify the exact active levels and trigger configuration in the installed component help. Do not infer enable or reset polarity from location or color.

### 7.3 Functional contract and priority

| RST | E | Q_next at rising edge |
|---|---|---|
| 0 | 0 | Q (hold) |
| 0 | 1 | IN (load) |
| 1 | 0 | 0000 (reset) |
| 1 | 1 | 0000 (reset overrides load) |

At any non-rising event Q_after=Q_before, even if E or RST changes. If RST remains high across several rising edges, each captures zero. Releasing RST does not itself capture new data. If Q is unknown at startup, hold cannot initialize it; a reset edge or known load edge establishes a known value. The reset MUX output may change immediately after asserting RST, but this is D, not stored Q. This distinction is essential.

Synchronous means that reset affects the stored state only at the defined clock event. Asynchronous clear acts on storage without waiting for an edge, subject to physical delay. Real circuits may choose either for legitimate reasons, but they are not interchangeable here. An explicit reset MUX also avoids blocking reset when E=0 because the native storage enable is kept active.

## 8. Worked register traces

### 8.1 Original roadmap example

Assume a known initial Q=0010 with CLK=0. For a real simulation, establish it by a reset edge followed by a load edge with IN=0010, then return CLK to 0. The following trace starts after initialization. Change one or more inputs with the clock steady, then settle; at a rising edge keep data and controls stable. **Trace convention throughout section 8 and the assessment:** L and D are the settled candidate values with the row’s inputs and Q_before, before applying the clock transition. Q_after is observed after the event settles. After capture, feedback can change L and D again; record those post-edge candidates separately if needed. For example, at M15 in the fresh assessment, pre-edge L=0110 and D=0000; after capture Q=0000, L=0000 and D=0000.

| Event | CLK before→after | E | RST | IN | Q before | L (pre-edge) | D (pre-edge) | Q after |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T0 | 0→0 | 1 | 0 | 0010 | 0010 | 0010 | 0010 | 0010 |
| T1 | 0→0 | 1 | 0 | 1100 | 0010 | 1100 | 1100 | 0010 |
| T2 | 0→1 | 1 | 0 | 1100 | 0010 | 1100 | 1100 | 1100 |
| T3 | 1→1 | 1 | 0 | 0001 | 1100 | 0001 | 0001 | 1100 |
| T4 | 1→0 | 1 | 0 | 0001 | 1100 | 0001 | 0001 | 1100 |
| T5 | 0→0 | 0 | 0 | 0001 | 1100 | 1100 | 1100 | 1100 |
| T6 | 0→1 | 0 | 0 | 0001 | 1100 | 1100 | 1100 | 1100 |
| T7 | 1→0 | 0 | 0 | 0001 | 1100 | 1100 | 1100 | 1100 |
| T8 | 0→0 | 1 | 1 | 0001 | 1100 | 0001 | 0000 | 1100 |
| T9 | 0→1 | 1 | 1 | 0001 | 1100 | 0001 | 0000 | 0000 |
| T10 | 1→1 | 1 | 0 | 0001 | 0000 | 0001 | 0001 | 0000 |
| T11 | 1→0 | 1 | 0 | 0001 | 0000 | 0001 | 0001 | 0000 |
| T12 | 0→1 | 1 | 0 | 0001 | 0000 | 0001 | 0001 | 0001 |

Before T2, L=1100 and D=1100, but Q remains 0010. At T2 the rising edge captures 1100. At T3 data changes to 0001; D changes but Q holds. T4 falling holds. T6 rising with E=0 holds. T8 asserts RST while clock low, D becomes 0000 but Q remains 1100. T9 captures zero even though E=1. T10 releases RST while clock high, so Q remains zero. This matches the roadmap's original state sequence. T11 and T12 demonstrate a second nonzero data capture after reset. They are an additional exercise.

### 8.2 Independent three-bit adaptation

Use the same two MUXes and positive-edge storage, but set data width to three and zero constant to `000`. Q has eight possible bit patterns, not eight memory addresses. The following event trace tests reset, load 101, hold with input 010, then load 010. Do the calculations before testing.

| Event | CLK before→after | E | RST | IN | Q before | L (pre-edge) | D (pre-edge) | Q after |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| U0 | 0→0 | 0 | 1 | 000 | XXX | XXX | 000 | XXX |
| U1 | 0→1 | 0 | 1 | 000 | XXX | XXX | 000 | 000 |
| U2 | 1→0 | 0 | 1 | 000 | 000 | 000 | 000 | 000 |
| U3 | 0→0 | 1 | 0 | 101 | 000 | 101 | 101 | 000 |
| U4 | 0→1 | 1 | 0 | 101 | 000 | 101 | 101 | 101 |
| U5 | 1→0 | 1 | 0 | 101 | 101 | 101 | 101 | 101 |
| U6 | 0→0 | 0 | 0 | 010 | 101 | 101 | 101 | 101 |
| U7 | 0→1 | 0 | 0 | 010 | 101 | 101 | 101 | 101 |
| U8 | 1→0 | 0 | 0 | 010 | 101 | 101 | 101 | 101 |
| U9 | 0→0 | 1 | 0 | 010 | 101 | 010 | 010 | 101 |
| U10 | 0→1 | 1 | 0 | 010 | 101 | 010 | 010 | 010 |

At U1 reset initializes an unknown state. U4 captures 101. U7 holds despite IN=010 because E=0. U10 captures 010. U8 explicitly checks falling-edge hold. This test is independent of any four-bit example; save a separate disposable revision and label its width. The project still uses four bits. Do not alter the project contract to three bits.

## 9. Safe simulation: preparation and reproducible construction

Read [Labs/README.md](Labs/README.md) before using Logisim-evolution or another approved graphical tool. Record operating system, actual simulator version and revision in L09. Work in a local disposable circuit design, not an existing frozen project. Do not install from an untrusted source, change system security settings, connect physical electronics or expose any personal information in screenshots. No code or HDL is necessary.

Use the Poke/interaction tool only on explicit input controls. Do not click a storage cell to force its value; that bypasses the normal interface and invalidates the test. Configure one-bit input pins, appropriate bus-width inputs, and output pins/probes. Use a manual CLK input (initially 0) and disable automatic clock ticks. Keep propagation enabled; verify outputs settle. If a tool uses a stepping control, check actual clock level after every step. A tick need not be a complete period or rising edge.

### 9.1 Activity A — SR latch and D latch (paper permitted)

1. Reconstruct the two NOR equations, annotate each input port and evaluate the four SR rows. Explain why `(0,0)` at S=R=1 is not a legitimate normal remembered bit.
2. Reproduce the six legal SR events in section 4.3 without looking at the solution. If you choose a documented built-in SR latch, verify it is level-sensitive with active-high set and reset; an edge-triggered SR flip-flop is not equivalent. If unavailable, use the paper model only.
3. For a documented active-high D latch, connect D and G to separate one-bit inputs; monitor Q. Confirm that a level-high trigger really provides transparency and does not merely respond to a rising edge. If no such component is available, trace W0–W9 on paper.
4. An optional NOR feedback experiment may be attempted only if the selected simulator explicitly supports such storage behavior. Stop if it reports oscillation or unresolved signals. Do not force forbidden-state release or claim the simulator predicts physical metastability. No live SR/D latch run is required when documented support is absent; mark the method honestly.

### 9.2 Activity B — required one-bit DFF

1. Place a DFF from the storage/memory library. Set trigger to rising edge. Inspect port labels and actual component help; connect D and CLK to independent input pins, Q to an output probe. Tie any asynchronous set/clear to the documented inactive levels and any native enable to its active level. If the selected component cannot satisfy this contract, choose a documented equivalent rather than changing the lesson rules.
2. Initialize through the D input: with CLK=0, D=0 stable, raise CLK to 1, wait for Q=0, then lower CLK. Do not assume power-on zero. Record the initialization edge.
3. Execute W0–W9 in section 6.2 with manual input changes. Use a separate D latch if available to observe both outputs; otherwise compare the measured DFF to the paper latch trace. Do not treat paper data as observed values.
4. Confirm two data captures (1 and 0), high-phase changes that leave Q fixed, and falling-edge hold. Monitor low-phase input changes too. If Q changes during the high phase after prior settling, inspect the trigger, asynchronous controls and clock history.

### 9.3 Activity C — required four-bit register wrapper

1. Draw the four-DFF parallel architecture and the two-MUX wrapper in your own notes. Mark width, port direction, enable/reset active levels, and clock event. Choose either four built-in DFFs with a shared clock and correctly mapped splitters, or one equivalent bare register primitive set to width 4. The project permits an equivalent register primitive but still requires the conceptual diagram.
2. Place IN, E, RST and CLK input pins. IN is four bits; the others are one bit. Place two 2-to-1 MUXes with data width 4 and one selector bit; if a native MUX enable is exposed, connect it to the documented enabling value. Check that selector 0 means D0 and selector 1 means D1. Label the outputs L and D. Add a 4-bit zero constant. Do not use one-bit zero wired to a four-bit port without an explicit correct-width component.
3. Wire the exact port map in section 7.2. Inspect built-in register trigger and native asynchronous clear/preset. Tie unused controls to known inactive values; if native enable exists, assert it continuously. A synchronous RST must reach only the reset MUX select, never a native asynchronous clear. Do not use an AND gate on CLK to implement E.
4. Use probes at IN, L, D and Q and controls so that a failure can be localized. With CLK=0, assert RST=1 and verify D=0000. Raise CLK to initialize Q=0000; lower CLK, release RST, load IN=0010 at a rising edge, and lower CLK again. Now reproduce T0–T12. Observe at every event after settling. For the required priority case assert RST with E=1 and nonzero IN, prove Q does not change until the next rising edge, then verify Q=0000.
5. Also initialize a nonzero Q, lower CLK, set E=0 and RST=1, and observe no change before a rising edge; verify the edge resets even with E=0. Release RST and test a later load. This guards against mistakenly using E as a native enable which blocks synchronous reset.
6. Reproduce the independent three-bit trace U0–U10 in a separate circuit revision. Change all data widths and constant width together. Observe every event and preserve the source of the two designs separately. If the tool does not allow a suitable implementation, use paper reasoning for preparation and record required live simulation as pending. Do not award practical mastery on paper alone.

### 9.4 Return to lesson 05's toggle example

After the basic DFF test passes, use a separate DFF with D=Q⊕T from a one-bit XOR gate. Initialize Q=0 through a known D capture in a separate setup or a documented synchronous initialization selector; do not rely on native default power-on state. Remove or deassert the initialization selection before the test. With T stable at each rising edge and no overrides, use T=1,0,1,1. Expected Q values are 1,1,0,1. The candidate D may change after Q changes because the XOR recomputes; Q does not change again without the next rising edge. This is legitimate sequential feedback through a storage element, not an uncontrolled inverter loop.

## 10. Evidence and troubleshooting

Use the expected tables as test specifications, not observations. Record each event with both clock levels, controls, pre/post Q, candidate D when applicable, and actual observed value. An unknown or error must be recorded rather than converted into a zero. For each design, preserve its editable circuit source in your authorized local workspace, record revision and simulator version, and link an evidence ID in L09. Screenshots may supplement the event log but do not replace it. Include failed attempts and regression evidence after correction. A sample blank row is provided below; duplicate it for each W, T, U and toggle test.

| Case ID | Clock before→after / event | Inputs and prior Q | Expected pre-edge D / Q after | Observed pre-edge D / Q after | Evidence ID | Status |
|---|---|---|---|---|---|---|
| — | — | — | — | — | — | Pending |

Use separate IDs for paper exercises and actual simulation observations. Do not add new curriculum files just to complete this template; use your learning-notes and authorized lab workspace. Record screenshots only after removing personal identifiers and unrelated data. The actual project acceptance criteria are in [Projects/project-acceptance-criteria.md](Projects/project-acceptance-criteria.md); this lesson is preparation and does not replace those tests.

| Symptom | Likely cause to investigate | Discriminating test and correction |
|---|---|---|
| Q follows D throughout CLK=1 | Latch or level-sensitive trigger configured | Change D while high without a new edge; set trigger to rising and rerun W trace. |
| Q changes when RST is asserted without a rising edge | Native async clear connected to RST | Set Q nonzero, hold CLK low, assert RST; disconnect native clear from RST, tie inactive and use reset MUX. |
| Reset fails with E=0 | Native enable connected to E, preventing capture | Assert reset with E=0 and Q nonzero, then rise; keep native enable asserted and use external E MUX. |
| E=0 loads new value | Feedback MUX inputs reversed or incorrect selector | Probe L with IN different from Q; confirm selector 0 routes Q. |
| E=1 never loads | Trigger, enable, MUX disable or clock issue | Trace IN→L→D, inspect native enable and actual 0→1 edge. |
| Q appears to update on falling edge | Falling-edge configuration or misread clock | Record both clock levels, inspect trigger and rerun known distinct captures. |
| Incorrect pattern such as 0011 instead of 1100 | Reversed bit mapping or wrong width | Load one-hot values 0001,0010,0100,1000 and check each bit end to end. |
| Unknown or error at a probe | Undefined input, mismatched width, multiple drivers or unsafe loop | Check single driver, bit width, initialized state and every intended control. Fix wiring; do not substitute zero. |
| Q changes repeatedly after a capture | Unintended combinational loop or level-sensitive storage | Inspect feedback path and storage trigger. Stop unsafe/oscillating simulation and use the documented primitive. |
| Final screenshot looks right but trace is incomplete | Missing event evidence | Rerun all cases from explicit initialization; record before/after values, including non-edge cases. |

After a correction, first rerun the failing case, then the neighboring cases and complete core trace. Save the new revision and record the failure, cause hypothesis, distinguishing test, correction and regression outcome. Do not erase the original failure in your notes.

## 11. Engineering relevance, trade-offs and scope

Registers hold intermediate results, instruction-related state and control information in a processor. A register-based datapath enables hardware to apply a series of operations across clock events. In a parallel arithmetic unit, storage can retain the result while new operands are prepared. In AI accelerators, clocked storage is used to coordinate movement of data through compute structures; actual architectures use many additional techniques and are beyond this module. No claim is made that the tiny teaching register is production-equivalent to an accelerator or CPU register file.

| Choice | Benefit | Limitation / appropriate use |
|---|---|---|
| D latch | Can make useful level-sensitive storage in a carefully designed system | Transparency requires careful timing reasoning; unsuitable as a drop-in rising-edge primitive. |
| DFF | Clear capture boundary in single-clock sequential designs | Storage and clock distribution have area, power and timing costs; still needs timing discipline. |
| External feedback MUX | Explicit hold/load behavior and inspectable path | Adds selection logic and possible delay; native enabled storage may implement equivalent behavior differently. |
| Synchronous reset | Defined at the same capture event as normal update | Requires a suitable clock edge; cannot promise immediate reset while clock is stopped. |
| Asynchronous reset | Can force state without waiting for a capture edge | Different timing/implementation requirements; violates this lesson's specified reset contract if substituted. |

Do not infer real clock frequency, power, metastability rate, setup/hold margin or transistor count from an ideal graphical result. Real storage elements operate under specified power, voltage and timing conditions. A latch/flip-flop does not guarantee deterministic startup state or preservation across power loss. A clock is not itself storage; a plain wire carrying feedback does not automatically create a safe register. A reset intended to be synchronous must be checked both at an active edge and in the absence of that edge. Actual CPU register files, multiport memory, SRAM, DRAM, clock gating implementation and physical timing closure remain deferred. Lesson 10 addresses timing and synchronization, while 11–12 build on these storage semantics.

## 12. Practice questions — solve before reading the answers

1. With the NOR SR latch at a known Q=1, what are Q and Qbar for S=0,R=0? Then assert R=1 alone. Explain both using the equations.
2. For S=R=1, derive Q and Qbar while asserted. Why is the release behavior not specified by the table?
3. For G=1,D=0, derive the gated latch's S,R and Q. Now set G=0 and D=1; what changes?
4. A DFF begins Q=1, CLK=0. Set D=0, raise CLK, change D to 1 while CLK is high, lower CLK, raise CLK again with D=1. List Q after each event.
5. The register begins Q=1001. Compute L,D and Q_next with E=0,RST=0,IN=0110; then with E=1,RST=0; then with E=1,RST=1.
6. Why must native asynchronous clear be tied inactive in our explicit synchronous reset architecture? What test detects a mistaken connection?
7. Why is it incorrect to connect E to a native enable if the external MUX already implements hold and synchronous RST must override E?
8. Draw a four-DFF register with a shared clock, then modify the interface to make it three bits. What must change and what remains one bit?
9. Explain why a register with four bits is not a 16-word RAM.
10. A positive-edge register holds 1010; CLK remains high while RST rises. What are D and Q after settling? What happens at the next falling and then rising edge if RST stays high?
11. A simulator shows Q=0 at startup. May you treat this as guaranteed hardware initialization? Explain how to initialize properly.
12. Using Q_next=Q⊕T, predict four rising-edge captures from initial Q=1 and T=0,1,1,0. Explain why a candidate D changing after an edge does not trigger another capture.

### Worked answers

1. For hold, the prior Q=1 implies Qbar=0 in a legal stable state; substituting R=1 forces Q=0 and with S=0 the lower NOR yields Qbar=1.
2. Both NOR outputs are 0 because each has an asserted input. The normal complement relation fails. After simultaneous release both legal complementary solutions are possible; do not claim a guaranteed outcome from the ideal table.
3. S=1∧0=0; R=1∧1=1; Q=0. Then G=0 gives S=R=0, holding Q=0 despite D=1.
4. Q sequence after the five events: 1,0,0,0,1. Only the two rising edges capture.
5. With E=0,RST=0, L=D=1001, Q_next=1001. With E=1,RST=0, L=D=0110, Q_next=0110. With E=1,RST=1, L=0110, D=0000, Q_next=0000. Treat each as a separate scenario from the stated initial state.
6. A native asynchronous clear changes Q independently of CLK and would break the contract. Load a nonzero Q, hold clock low, assert RST and check Q stays nonzero while D=0000 until the rising edge.
7. Native enable E=0 would prevent the storage from accepting the reset MUX's zero at the edge. Assert native enable constantly, let the E MUX choose hold/load, and let the later RST MUX override.
8. Use four data inputs and four Q outputs with one common CLK; for three bits use three DFFs or width-three equivalent, both MUXes width three and zero constant 000. E, RST and CLK stay one bit each.
9. Four bits encode 16 possible patterns in a single location. A 16-word RAM requires 16 addressable words and selection/control logic.
10. D=0000, Q=1010 during the high interval. At falling, Q stays 1010. At the next rising with RST still 1, Q=0000.
11. No. Establish a known state using a specified rising edge with reset or known load. Record the event and result.
12. Starting Q=1, the next values are 1,0,1,1. The XOR changes D when Q updates, but the DFF holds until a later rising edge. This distinction separates computation from capture.

## 13. Independent mastery assessment

Close the worked solutions, draw your own diagrams, and solve all tasks before comparing with the answer key. Do not copy predicted values into observation fields. Use the 0/1/2 scheme: 0 = missing, incorrect or unable; 1 = partial or correct only with guidance; 2 = independent, correct explanation and required evidence. A correct paper answer does not award live simulation credit.

**M1 — SR latch.** Complete the four-row active-high NOR table from the equations, show both hold solutions and explain why forbidden release is not guaranteed. Draw the two feedback paths with separate inputs.

**M2 — latch versus DFF.** Both start Q=0, control=0. Use the following fresh waveform. Fill each output after the event; explain the high-phase and falling-edge rows. If a documented latch is not available, paper comparison is acceptable, but actual DFF observations are required.

| Event | Control before→after | D | Latch Q | DFF Q |
| --- | --- | --- | --- | --- |
| F0 | 0→0 | 0 | — | — |
| F1 | 0→0 | 1 | — | — |
| F2 | 0→1 | 1 | — | — |
| F3 | 1→1 | 0 | — | — |
| F4 | 1→0 | 0 | — | — |
| F5 | 0→0 | 1 | — | — |
| F6 | 0→0 | 0 | — | — |
| F7 | 0→1 | 0 | — | — |
| F8 | 1→1 | 1 | — | — |
| F9 | 1→0 | 1 | — | — |

**M3 — fresh four-bit register.** Start at known Q=0101 and CLK=0, established by a documented load. Fill L, D and post-event Q. The fresh trace includes two ordinary nonzero captures, hold, falling edge, simultaneous reset/load and a reset with E=0. Explain why changes between rising edges affect D but not Q. Execute the trace in your wrapper and record actual observations. An initialized simulation setup may include additional reset/load edges before row M0.

| Event | CLK before→after | E | RST | IN | Q before | L (pre-edge) | D (pre-edge) | Q after |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| M0 | 0→0 | 1 | 0 | 0011 | — | — | — | — |
| M1 | 0→1 | 1 | 0 | 0011 | — | — | — | — |
| M2 | 1→1 | 1 | 0 | 1010 | — | — | — | — |
| M3 | 1→0 | 1 | 0 | 1010 | — | — | — | — |
| M4 | 0→1 | 1 | 0 | 1010 | — | — | — | — |
| M5 | 1→0 | 1 | 0 | 1010 | — | — | — | — |
| M6 | 0→0 | 0 | 0 | 0110 | — | — | — | — |
| M7 | 0→1 | 0 | 0 | 0110 | — | — | — | — |
| M8 | 1→0 | 0 | 0 | 0110 | — | — | — | — |
| M9 | 0→0 | 1 | 1 | 0110 | — | — | — | — |
| M10 | 0→1 | 1 | 1 | 0110 | — | — | — | — |
| M11 | 1→0 | 1 | 1 | 0110 | — | — | — | — |
| M11a | 0→0 | 1 | 0 | 0110 | — | — | — | — |
| M12 | 0→1 | 1 | 0 | 0110 | — | — | — | — |
| M13 | 1→0 | 1 | 0 | 0110 | — | — | — | — |
| M14 | 0→0 | 0 | 1 | 1001 | — | — | — | — |
| M15 | 0→1 | 0 | 1 | 1001 | — | — | — | — |

**M4 — independent implementation.** Without referring to the earlier wiring picture, reconstruct a three-bit register with two external MUXes. Initialize using the defined reset, load 101, hold when IN=010, and load 010. Demonstrate that merely changing RST does not change Q. Record source, event log, before/after values and evidence IDs. Compare your design with the port map only after completing your first attempt, then remediate and rerun if needed.

**M5 — engineering explanation and recovery.** Explain the difference between transparent latch and DFF, synchronous and asynchronous reset, and why native enable must be active in this implementation. Diagnose the symptom “Q becomes zero before any rising edge” and design a corrective and regression test. Explain that stored Q remains unchanged on falling edges and on steady clock levels after settling. Show real observation evidence for the corrected or already-correct behavior; do not intentionally create unsafe physical or unstable feedback.

### Independent assessment answer key (predictions, not observations)

M1: S/R=00 holds either prior legal pair, 10 sets (1,0), 01 resets (0,1), 11 forces (0,0) while asserted and is forbidden for ordinary use. Correct diagram uses Q to the S-side NOR input and Qbar to the R-side NOR input. No guaranteed release result.

| Event | Control before→after | D | Latch Q | DFF Q |
| --- | --- | --- | --- | --- |
| F0 | 0→0 | 0 | 0 | 0 |
| F1 | 0→0 | 1 | 0 | 0 |
| F2 | 0→1 | 1 | 1 | 1 |
| F3 | 1→1 | 0 | 0 | 1 |
| F4 | 1→0 | 0 | 0 | 1 |
| F5 | 0→0 | 1 | 0 | 1 |
| F6 | 0→0 | 0 | 0 | 1 |
| F7 | 0→1 | 0 | 0 | 0 |
| F8 | 1→1 | 1 | 1 | 0 |
| F9 | 1→0 | 1 | 1 | 0 |

| Event | CLK before→after | E | RST | IN | Q before | L (pre-edge) | D (pre-edge) | Q after |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| M0 | 0→0 | 1 | 0 | 0011 | 0101 | 0011 | 0011 | 0101 |
| M1 | 0→1 | 1 | 0 | 0011 | 0101 | 0011 | 0011 | 0011 |
| M2 | 1→1 | 1 | 0 | 1010 | 0011 | 1010 | 1010 | 0011 |
| M3 | 1→0 | 1 | 0 | 1010 | 0011 | 1010 | 1010 | 0011 |
| M4 | 0→1 | 1 | 0 | 1010 | 0011 | 1010 | 1010 | 1010 |
| M5 | 1→0 | 1 | 0 | 1010 | 1010 | 1010 | 1010 | 1010 |
| M6 | 0→0 | 0 | 0 | 0110 | 1010 | 1010 | 1010 | 1010 |
| M7 | 0→1 | 0 | 0 | 0110 | 1010 | 1010 | 1010 | 1010 |
| M8 | 1→0 | 0 | 0 | 0110 | 1010 | 1010 | 1010 | 1010 |
| M9 | 0→0 | 1 | 1 | 0110 | 1010 | 0110 | 0000 | 1010 |
| M10 | 0→1 | 1 | 1 | 0110 | 1010 | 0110 | 0000 | 0000 |
| M11 | 1→0 | 1 | 1 | 0110 | 0000 | 0110 | 0000 | 0000 |
| M11a | 0→0 | 1 | 0 | 0110 | 0000 | 0110 | 0110 | 0000 |
| M12 | 0→1 | 1 | 0 | 0110 | 0000 | 0110 | 0110 | 0110 |
| M13 | 1→0 | 1 | 0 | 0110 | 0110 | 0110 | 0110 | 0110 |
| M14 | 0→0 | 0 | 1 | 1001 | 0110 | 0110 | 0000 | 0110 |
| M15 | 0→1 | 0 | 1 | 1001 | 0110 | 0110 | 0000 | 0000 |

M4: at rising edges the expected sequence is 000,101,101,010; non-rising events retain Q. MUX data ports: Q and IN with selector E; resulting L and 000 with selector RST; output into positive-edge storage. Native async controls inactive, native enable active. M5: an early zero suggests asynchronous clear or an unintended capture; first confirm actual clock levels, then confirm explicit MUX wiring and native clear inactivity, reset again only on a rising edge, and rerun hold/load/non-edge checks.

| Mastery item | Independent requirement | Score (0/1/2) | Evidence / remediation |
|---|---|---|---|
| M1 | SR table, forbidden case, feedback diagram | Pending | — |
| M2 | Same waveform correctly traced; live DFF captures and holds | Pending | — |
| M3 | Live register trace, two captures, hold, falling edge, reset/load priority, reset at E=0, non-edge hold | Pending | — |
| M4 | Independent three-bit design and actual event observations | Pending | — |
| M5 | Explain explicit reset wiring, no unintended updates, troubleshoot and retest | Pending | — |

All core items must reach 2 independently; do not average away an error. Missing required observations, unsafe work or fabricated evidence blocks mastery. If live simulation is unavailable, record the theory evidence but keep practical requirements pending. If any item is 0 or 1, revisit the corresponding lesson section, solve a new trace, record the correction, and repeat the failed checks. Update L09 in learning-notes with your own words, original diagrams, assumptions, derivations, observation IDs, remediation and mastery status. Do not treat completion of the document as completion of the learner's work.

## 14. Summary and handoff

- An SR latch stores a bit through designed feedback; its active-high NOR forbidden input forces both outputs low while asserted, without a guaranteed release state.
- An active-high D latch follows D while G=1 and holds when G=0. A positive-edge DFF captures only at a rising edge under the defined timing assumptions.
- Four DFFs with one shared clock store a four-bit word. The enable MUX selects Q or IN; the reset MUX selects that result or zero. Synchronous reset overrides load and holds until a capture event.
- Check actual clock transitions, width, native reset and enable settings, known initialization and settled output. Predictions and real observations are separate evidence.

**Next topic:** [10-clocks-clock-edges-and-synchronization.md](10-clocks-clock-edges-and-synchronization.md). The ideal event model introduced here assumes data and control stability. The next lesson explains clock periods and frequencies, setup/hold requirements, clock-to-Q delay and synchronization intuition. Advance only after the independent mastery gate is satisfied.
