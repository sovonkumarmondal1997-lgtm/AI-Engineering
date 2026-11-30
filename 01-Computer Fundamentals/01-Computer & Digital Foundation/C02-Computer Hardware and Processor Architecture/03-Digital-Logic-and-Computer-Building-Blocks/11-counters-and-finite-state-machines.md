# 11 — Counters and Finite-State Machines

**Module:** `03-Digital-Logic-and-Computer-Building-Blocks`  
**Level:** Stage 0 — beginner | **Version:** 1.0  
**File:** `11-counters-and-finite-state-machines.md`

## 1. Introduction: circuits that remember where they are

An adder computes the sum of its current operands. A register can remember a result. What if a circuit must perform a sequence of actions, such as counting four events and starting over, or waiting for a request, working on it, then waiting for an acknowledgement? It must remember something about earlier events and decide what to do at the next clock edge. This is the purpose of sequential control logic.

A **counter** is a sequential circuit that moves through a sequence of numerical states. A **finite-state machine (FSM)** is a model of behavior in which a system has a finite collection of possible states and explicit rules for moving between them. A counter is a useful numerical example of this broader idea. The controller in this lesson is not a processor, a network protocol or a software program: it is a small two-bit hardware state machine constructed from gates and storage.

The central engineering principle is that **next-state calculation and state capture are distinct operations**. Combinational gates prepare a candidate state from the currently stored state and inputs. A shared rising clock edge causes storage elements to capture the candidate. After the edge, the gates may prepare a different candidate, but that value is not stored until another rising edge. This pattern lets engineers reason about a complicated sequence in small, testable steps.

## 2. Prerequisites, learning objectives and scope

Study topics 05 (combinational versus sequential logic), 07 (binary arithmetic), 09 (latches, flip-flops and registers) and 10 (clocks and timing). Topic 06's multiplexers are used for explicit enable and reset selection. Recall the two-bit unsigned range 0–3 and binary ordering from module 02.

Before proceeding, answer without reading the key:

1. What is the result of `11 + 01` at a fixed width of two bits, and what is discarded?
2. Does a DFF capture data continuously while the clock is high?
3. Can a register with synchronous reset change Q immediately when RST becomes 1 while no rising edge occurs?
4. If a combinational output changes, must the stored state change too?
5. What does a 2-to-1 MUX output when selector E=0?

Key: (1) `00`, with a carry beyond the two-bit width. (2) No, a positive-edge DFF captures on the rising edge. (3) No, assuming the explicit reset contract and no other overrides. (4) No. (5) D0. Revisit the relevant prerequisite if any answer or explanation is uncertain.

| Depth | Outcome |
|---|---|
| M | Distinguish present state, next-state candidate, next stored state, input, output and reset policy. |
| M | Derive, construct and verify a two-bit synchronous modulo-4 counter with enable and synchronous reset. |
| M | Identify the states, transitions and output rules of a finite-state machine; read and draw state diagrams and tables. |
| M | Derive the request controller's Boolean next-state functions; test every valid binary state/input combination including unused state 11. |
| M | Trace and observe rising edges, holds, simultaneous inputs, reset priority and unused-state recovery. |
| I | Compare Moore and Mealy outputs, synchronous and ripple counters, and encoding trade-offs. |
| D | State minimization at scale, encoding optimization, formal model checking, asynchronous counter implementation, CDC verification and physical timing closure. |

M means independent mastery with evidence; I means introductory understanding; D means deferred. The activities use a local approved graphical digital simulator, not physical components, HDL or programming. Required experiments use synthetic binary data. No paid infrastructure is required. Do not advance to later projects based only on supplied answers.

## 3. State and event notation

### 3.1 What a state represents

A state is the information a machine retains between events. For a counter, it is the current count. For a controller, it may be the current phase of an operation. A state does not need to store the full history of input values; it stores the information relevant to future behavior. For example, a controller waiting for acknowledgement need not remember exactly which earlier cycle contained the request, unless its specification requires that information.

Two bits can represent four different patterns. We write the most significant bit first, so `Q1Q0` has numeric value `2Q1 + Q0` (ordinary arithmetic). Q0 is the least significant bit (LSB). Q1 is the most significant bit (MSB). The same physical two-bit register can represent a number or a symbolic state, according to its interface contract.

| Q1 | Q0 | Vector | Unsigned value |
|---|---|---|---:|
| 0 | 0 | 00 | 0 |
| 0 | 1 | 01 | 1 |
| 1 | 0 | 10 | 2 |
| 1 | 1 | 11 | 3 |

Throughout this lesson `¬` denotes NOT, `∧` AND, `∨` OR and `⊕` XOR. `+` denotes ordinary arithmetic. `Q_next` means the value prescribed for the next rising edge, given stable current state and controls; `Q_after` means the state actually present after an event and settling. A combinational candidate is labeled `Dreg` or `candidate`. It must not be mistaken for stored Q. `CLK` is one bit. A rise is `0→1`; a fall is `1→0`. A steady level, whether 0 or 1, is not an edge.

### 3.2 Sequential architecture

```text
Inputs ---> [next-state logic] ---> Dreg ---> D [REG] Q ---> Q
                 ^                              ^          |
                 |                             CLK         |
                 +-----------------------------------------+
Q ----------------> [output logic] ----------------> outputs
```

Read this functional drawing by its port contract: next-state logic inputs are current Q and external controls, its output Dreg goes to the register D port, the register Q output feeds back to the next-state logic, CLK goes to the register clock port, and output logic consumes Q (and, for a Mealy machine, external inputs). The return path represents a branch of Q, not an additional driver or wire joining inputs. Draw only one Dreg-to-D connection in the simulator. Output logic does not itself store state. This is a feedback path through storage, not an uncontrolled combinational loop.

A positive-edge register obeys the ideal event rule:

- On `0→1`, `Q_after = Dreg_before`, assuming stable valid inputs around the edge.
- Otherwise, `Q_after = Q_before`, assuming no active asynchronous override.

If reset is synchronous, RST chooses the candidate; it is not a signal to the native asynchronous clear pin. Even an asserted reset leaves Q unchanged until a rising edge. The initial state is not assumed known merely because a simulator displays zeros. Initialize with a deliberate reset event; record the unknown state before that event as unknown if it is not established. For worked paper examples an initial Q may be explicitly given.

## 4. Two-bit synchronous modulo-4 counter

### 4.1 Purpose and interface

A counter records how many enabled sampling events have occurred, within its finite width. The two-bit modulo-4 counter has four states and increments by one when enabled, returning to zero after three. Modulo 4 is the remainder after division by 4: `4 mod 4 = 0`, `5 mod 4 = 1`. For a two-bit counter, wrap is intended behavior, not an arithmetic malfunction. An n-bit natural binary counter can represent `2^n` values; if it increments by one with no extra limit, it wraps modulo `2^n`. A different modulus, such as modulo 3, requires an explicit alternative next-state rule.

| Signal | Width | Role |
|---|---:|---|
| CLK | 1 | Shared rising-edge capture event |
| EN | 1 | Active-high count enable |
| RST | 1 | Active-high synchronous reset, highest priority |
| Q | 2 | Current count Q1Q0 |
| Dreg | 2 | Combinational candidate, optional debug probe |

At a rising edge, the counter contract is `Q_next = 00` if RST=1; otherwise `(Q+1) mod 4` if EN=1; otherwise Q. At every non-rising event Q holds. No terminal-count output or asynchronous reset is part of this contract.

| Present Q | Next when EN=1,RST=0 | Next when EN=0,RST=0 | Next when RST=1 |
|---|---|---|---|
| 00 | 01 | 00 | 00 |
| 01 | 10 | 01 | 00 |
| 10 | 11 | 10 | 00 |
| 11 | 00 | 11 | 00 |

The compact table has three behavior columns: reset overrides either enable value. It therefore describes all 16 binary combinations of Q, EN and RST. It does not describe physical time delays.

```text
         EN=1, RST=0
  00 ------> 01 ------> 10 ------> 11
  ^                                |
  +--------------------------------+
Each state self-loops on EN=0,RST=0;
each goes to 00 on RST=1 at the next rising edge.
```

Each arrow describes a rising-edge state transition. A self-loop means a transition that returns to the same state. Starting at `00`, counting progresses through `01`, `10`, `11`, and wraps to `00`. Reset has an arrow from every possible state to `00` and supersedes EN. Because every two-bit pattern is a valid count, there is no unused binary state in this counter.

### 4.2 Derive the incrementer from gates

First ignore EN and RST. Add binary `01` to Q. At bit 0, adding one toggles Q0. The carry into bit 1 equals the old Q0. At bit 1, the sum bit is Q1 XOR that carry. Thus:

```text
I0 = ¬Q0
I1 = Q1 ⊕ Q0
I  = I1I0
```

Here I means increment candidate, not the FSM's IDLE decode used later. Derive the four cases manually:

| Q1 | Q0 | I1 = Q1 XOR Q0 | I0 = NOT Q0 | I |
|---|---|---|---|---|
| 0 | 0 | 0 | 1 | 01 |
| 0 | 1 | 1 | 0 | 10 |
| 1 | 0 | 1 | 1 | 11 |
| 1 | 1 | 0 | 0 | 00 |

Example: old Q=`01`. Q0=1, so I0=0 and I1=0 XOR 1=1. The candidate is `10`. If you use the already-updated Q0=0 instead, you would incorrectly calculate I1=0. Both DFFs must capture values calculated from the **same old Q**. A common clock implements this synchronous rule when timing constraints are met.

Add EN using a two-bit MUX: D0=Q, D1=I, selector EN. Let W be its output. Then add the reset MUX: D0=W, D1=`00`, selector RST. The output is Dreg. At the bit level:

```text
W0 = (¬EN ∧ Q0) ∨ (EN ∧ ¬Q0)
W1 = (¬EN ∧ Q1) ∨ (EN ∧ (Q1 ⊕ Q0))
Dreg0 = ¬RST ∧ W0
Dreg1 = ¬RST ∧ W1
```

The enable expression is simply a MUX equation. The reset expression is equivalent to a MUX with constant zero on its selected reset input. The module's implementation uses explicit MUXes for clarity. A two-bit adder with constant `01` and defined carry-in zero is also a valid incrementer. Its fixed-width sum must be used, not its carry as a third state bit.

```text
Q[1:0] --> [increment logic] --> I[1:0]
Q -------> D0 [MUX EN ]
I -------> D1 [       ] --> W
W -------> D0 [MUX RST]
00 ------> D1 [       ] --> Dreg --> D [REG2] Q --> Q[1:0]
CLK ---------------------------------> clock
```

Use one common CLK for the register or both DFFs; use the exact D0/D1 mapping above. Label the Q feedback branch. If using native register enable, tie it to the documented active value; if using native asynchronous clear/preset, tie it to the documented inactive value. Never use an AND gate to stop the clock for EN. Enable changes which value is captured, not whether the clock edge reaches one storage bit.

### 4.3 Worked sequence and reset priority

Given initial Q=`00`, RST=0 throughout, and five rising edges with EN=1,1,0,1,1:

| Rising edge | EN | Q before | Increment candidate I | Q after |
|---|---|---|---|---|
| 1 | 1 | 00 | 01 | 01 |
| 2 | 1 | 01 | 10 | 10 |
| 3 | 0 | 10 | 11 | 10 |
| 4 | 1 | 10 | 11 | 11 |
| 5 | 1 | 11 | 00 | 00 |

On edge 3 the incrementer prepares `11`, but the enable MUX chooses old Q=`10`. No count is lost from the logical sequence; the counter simply counts enabled events. On edge 5 the two-bit result wraps. If Q=`10`, EN=1 and RST=1, the incrementer prepares `11`, W=`11`, yet Dreg=`00` and the next rising edge resets Q. Before that edge Q still equals `10`. After the edge, Dreg may recompute from Q=`00`; do not interpret that new candidate as another count.

### 4.4 Synchronous versus ripple counters (I)

A synchronous counter feeds all its state bits from the same intended active edge. A ripple (asynchronous) counter may derive the clock of one stage from a preceding stage's output. A change can propagate through the stages at different times, producing temporary intermediate values. The two-bit counter built here is synchronous only. Even synchronous hardware has nonzero clock-to-Q delays and potential glitches in downstream decode logic; “synchronous” does not mean every physical output changes at the same instant. In the ideal settled model, both state bits are derived from the same pre-edge state.

## 5. Finite-state-machine fundamentals

### 5.1 A complete behavioral specification

To design a machine, define: the possible states; initial/reset policy; inputs; outputs; a next-state rule for every state and allowed input; and an output rule for every relevant condition. A state transition is an edge-sampled change from one state to another, including a possible self-loop. In a hardware implementation we also define clock polarity, widths and valid timing assumptions. If a transition has no stated behavior for a possible binary input, the specification is incomplete.

A state diagram gives a compact picture of states and conditional arrows. A transition table enumerates their rules. A Boolean implementation realizes those rules as gates connected to storage. These are different views of the same intended behavior. Test them against each other. For k distinct states, at least enough bits to distinguish k values are required if using a compact binary encoding: choose the smallest n with `2^n ≥ k`. Three states need at least two bits; there is one unused code. One-hot encoding instead allocates one state bit per legal state; this is a different representation with a different set of unused patterns. Do not change the current lesson's encoding.

### 5.2 Moore versus Mealy behavior

| Model | Output rule | Ideal timing implication |
|---|---|---|
| Moore | Output depends on current stored state | Stable input changes alone do not change the specified output while Q holds. |
| Mealy | Output may depend on current stored state and current input | A stable input change may change the output before the next state-capture edge. |

For example, `BUSY_OUT = B` is Moore when B is the decoded BUSY state. A hypothetical separate signal `READY_TO_FINISH = B ∧ FIN` is Mealy-style: with BUSY state unchanged, FIN can change that signal. This hypothetical signal is not part of our actual controller. Neither output style guarantees glitch-free physical logic by itself. A Moore decoder can glitch when multiple state bits change, and a Mealy output can also respond to input changes. Timing analysis and appropriate registered interfaces remain necessary in real systems.

## 6. Exact request-controller specification

This is an abstract exercise. IDLE means waiting for a request, BUSY means work is in progress, DONE means work is reported complete and awaiting acknowledgement. The machine is not performing the work; FIN represents an external indication. REQ, FIN and ACK are one-bit inputs, not automatically queued events. RST is active high and synchronous; CLK is the common rising-edge input.

| Port | Width | Meaning |
|---|---:|---|
| REQ | 1 | Request work when current state is IDLE |
| FIN | 1 | Indicate finish when current state is BUSY |
| ACK | 1 | Acknowledge completion when current state is DONE |
| RST | 1 | Override next state to IDLE on rising edge |
| CLK | 1 | Rising-edge capture |
| Q | 2 | Stored state: 00 IDLE, 01 BUSY, 10 DONE, 11 unused |
| BUSY_OUT | 1 | Moore output: 1 only in BUSY |
| DONE_OUT | 1 | Moore output: 1 only in DONE |
| Dreg | 2 | Candidate state (debug output) |

| State | Rule when RST=0 (other inputs ignored) | BUSY_OUT | DONE_OUT |
|---|---|---|---|
| IDLE (00) | REQ=1→BUSY; REQ=0→IDLE | 0 | 0 |
| BUSY (01) | FIN=1→DONE; FIN=0→BUSY | 1 | 0 |
| DONE (10) | ACK=1→IDLE; ACK=0→DONE | 0 | 1 |
| unused (11) | always→IDLE | 0 | 0 |

```text
IDLE --REQ=1--> BUSY --FIN=1--> DONE --ACK=1--> IDLE
  | REQ=0         | FIN=0        | ACK=0
  +-- self        +-- self       +-- self
11 --> IDLE (any input); RST=1 from any state --> IDLE.
```

All normal arrows apply only when RST=0 and a rising edge occurs. RST=1 directs every state to IDLE on the next rising edge, regardless of other input values. RST does not directly mask the two Moore outputs: while Q remains BUSY before a reset edge, BUSY_OUT remains 1 after settling. Invalid code `11` gives both outputs zero and a candidate of `00` for all valid input combinations. Before an initializing reset, an unknown Q is not equivalent to the binary invalid code `11`.

### 6.1 Input relevance and simultaneous inputs

The current state determines which input matters. IDLE reads REQ only; FIN and ACK are ignored. BUSY reads FIN only; REQ and ACK are ignored. DONE reads ACK only; REQ and FIN are ignored. The unused state ignores all three. Ignored does not mean leave a simulator pin floating: set every input to a known binary value.

Suppose REQ=FIN=ACK=1 and RST=0. From IDLE the next edge enters BUSY, not DONE or IDLE. From BUSY the next edge enters DONE. From DONE the next edge enters IDLE. From `11` it recovers to IDLE. One active edge produces one transition because the logic sees the current state and the register captures once. If the three inputs remain high across successive edges, the machine cycles IDLE→BUSY→DONE→IDLE→BUSY. A REQ held high can start another job after a return to IDLE. A short request sampled only during BUSY may be ignored; even a pulse within IDLE can be missed if not sampled at an appropriate edge. This contract has no request queue, edge detector, synchronizer, timeout, retry, or completion guarantee. Do not describe it as a reliable production handshake.

## 7. Derive the next-state and output logic

### 7.1 Decode state

Use two NOT gates and three two-input AND gates to produce active-high decodes of legal states:

```text
I = ¬Q1 ∧ ¬Q0     (IDLE)
B = ¬Q1 ∧ Q0      (BUSY)
D = Q1 ∧ ¬Q0      (DONE)
BUSY_OUT = B
DONE_OUT = D
```

D here is the DONE decode, not the D port of a flip-flop; use `Dreg` for the two-bit candidate bus. The decodes are mutually exclusive for valid binary Q. In the unused state 11, all three equal zero. No decode is stored independently. The output rules use only Q, so the machine is Moore.

| Q | I | B | D | BUSY_OUT | DONE_OUT |
|---|---|---|---|---|---|
| 00 | 1 | 0 | 0 | 0 | 0 |
| 01 | 0 | 1 | 0 | 1 | 0 |
| 10 | 0 | 0 | 1 | 0 | 1 |
| 11 | 0 | 0 | 0 | 0 | 0 |

### 7.2 Derive each next-state bit

Work with RST=0 first. In the encoding, next1 is high exactly when the next state is DONE (`10`). This occurs in BUSY with FIN=1, or in DONE with ACK=0. next0 is high exactly when the next state is BUSY (`01`). This occurs in IDLE with REQ=1, or in BUSY with FIN=0. In all other cases both bits are zero. Translating these conditions into Boolean algebra:

```text
next1 = (B ∧ FIN) ∨ (D ∧ ¬ACK)
next0 = (I ∧ REQ) ∨ (B ∧ ¬FIN)
Dreg1 = ¬RST ∧ next1
Dreg0 = ¬RST ∧ next0
```

For reset, either mask both bits by ¬RST or use the explicit two-bit reset MUX with D0=next1next0 and D1=`00`. The normal design below uses the MUX. These are equivalent for valid binary inputs; do not route RST to the native asynchronous clear. With unused Q=`11`, all terms are zero and no additional gate is required for recovery under this chosen encoding and equations.

```text
Q1,Q0 ---> [state decoder] --> I,B,D
B ---------------------------> [AND with FIN] -----> OR1 input 0
D ---------------------------> [AND with NOT ACK] -> OR1 input 1
OR1 output ---------------------------------------> next1
I ---------------------------> [AND with REQ] -----> OR0 input 0
B ---------------------------> [AND with NOT FIN] -> OR0 input 1
OR0 output ---------------------------------------> next0
next1next0 ---> D0 [MUX RST] --> Dreg --> D [REG2] --> Q
00 -----------> D1 [       ]                  ^
CLK ------------------------------------------+
B -------------------------------------------> BUSY_OUT
D -------------------------------------------> DONE_OUT
```

OR1 and OR0 are distinct OR gates with separate input ports. Use separate wires and actual gate ports. The two AND terms for next1 enter one two-input OR; the two for next0 enter a different two-input OR. Join next1 to bit 1 and next0 to bit 0. The stored Q feedback connects only to decoder inputs. RST controls only the external reset selection. The two outputs are direct decoded values, not candidate-state decodes.

### 7.3 Worked evaluations

**BUSY with FIN=1, all other inputs high.** Q=01 → I=0,B=1,D=0. `next1=(1∧1)∨(0∧0)=1`; `next0=(0∧1)∨(1∧0)=0`. With RST=0, Dreg=10. Before the edge outputs are 1,0. After the rising edge Q=10 and outputs settle to 0,1. FIN still high does not cause another capture while CLK remains high.

**DONE with ACK=0.** Q=10 → I=0,B=0,D=1. `next1=(0∧FIN)∨(1∧1)=1`; `next0=0`. The candidate is 10. This is a self-loop, independent of REQ and FIN.

**Invalid state recovery.** Q=11 → I=B=D=0. Both next-state expressions evaluate to zero for any REQ, FIN, ACK, including simultaneous ones. Before the edge both outputs are 0. After the next rising edge Q=00 and outputs remain 0. A zero output pair does not uniquely identify IDLE because unused state also has zero outputs. Always probe Q when diagnosing state.

**Reset while BUSY.** Q=01, FIN=1, RST=1. Ungated next is 10, but Dreg=00. If the clock stays high or low, Q remains 01 and BUSY_OUT=1. At the next rising edge Q becomes 00, then BUSY_OUT and DONE_OUT both become zero. Do not confuse the candidate with the output state.

## 8. Exhaustive functional expectations and test-first coverage

### 8.1 Counter candidate table

Before constructing the circuit, cover every combination of current count, enable and reset. The values below are predictions, not observations. For a direct combinational test, expose Q as a synthetic input in a separate next-state test circuit; for the integrated counter, reach the desired count by clocking the normal counter. Check all rows independently. Never drive the live register's output wire with an input pin.

| Q | EN | RST | Expected Dreg | Observed Dreg |
| --- | --- | --- | --- | --- |
| 00 | 0 | 0 | 00 | — |
| 00 | 0 | 1 | 00 | — |
| 00 | 1 | 0 | 01 | — |
| 00 | 1 | 1 | 00 | — |
| 01 | 0 | 0 | 01 | — |
| 01 | 0 | 1 | 00 | — |
| 01 | 1 | 0 | 10 | — |
| 01 | 1 | 1 | 00 | — |
| 10 | 0 | 0 | 10 | — |
| 10 | 0 | 1 | 00 | — |
| 10 | 1 | 0 | 11 | — |
| 10 | 1 | 1 | 00 | — |
| 11 | 0 | 0 | 11 | — |
| 11 | 0 | 1 | 00 | — |
| 11 | 1 | 0 | 00 | — |
| 11 | 1 | 1 | 00 | — |

### 8.2 Complete FSM table when reset is inactive

For three independent one-bit inputs there are `2^3=8` combinations. Four possible current state codes, including unused, give 32 rows. Including the one-bit reset doubles the complete function to 64 rows. The B,D columns here are Moore outputs **of present state**; the output after a rising edge must instead be derived from the captured state. Fill observed candidate and output triple in the final column during the independent logic-block test. Values in the printed key are expected only.

| Q | REQ | FIN | ACK | Expected Dreg | BUSY_OUT | DONE_OUT | Observed Dreg/B/D |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 00 | 0 | 0 | 0 | 00 | 0 | 0 | — |
| 00 | 0 | 0 | 1 | 00 | 0 | 0 | — |
| 00 | 0 | 1 | 0 | 00 | 0 | 0 | — |
| 00 | 0 | 1 | 1 | 00 | 0 | 0 | — |
| 00 | 1 | 0 | 0 | 01 | 0 | 0 | — |
| 00 | 1 | 0 | 1 | 01 | 0 | 0 | — |
| 00 | 1 | 1 | 0 | 01 | 0 | 0 | — |
| 00 | 1 | 1 | 1 | 01 | 0 | 0 | — |
| 01 | 0 | 0 | 0 | 01 | 1 | 0 | — |
| 01 | 0 | 0 | 1 | 01 | 1 | 0 | — |
| 01 | 0 | 1 | 0 | 10 | 1 | 0 | — |
| 01 | 0 | 1 | 1 | 10 | 1 | 0 | — |
| 01 | 1 | 0 | 0 | 01 | 1 | 0 | — |
| 01 | 1 | 0 | 1 | 01 | 1 | 0 | — |
| 01 | 1 | 1 | 0 | 10 | 1 | 0 | — |
| 01 | 1 | 1 | 1 | 10 | 1 | 0 | — |
| 10 | 0 | 0 | 0 | 10 | 0 | 1 | — |
| 10 | 0 | 0 | 1 | 00 | 0 | 1 | — |
| 10 | 0 | 1 | 0 | 10 | 0 | 1 | — |
| 10 | 0 | 1 | 1 | 00 | 0 | 1 | — |
| 10 | 1 | 0 | 0 | 10 | 0 | 1 | — |
| 10 | 1 | 0 | 1 | 00 | 0 | 1 | — |
| 10 | 1 | 1 | 0 | 10 | 0 | 1 | — |
| 10 | 1 | 1 | 1 | 00 | 0 | 1 | — |
| 11 | 0 | 0 | 0 | 00 | 0 | 0 | — |
| 11 | 0 | 0 | 1 | 00 | 0 | 0 | — |
| 11 | 0 | 1 | 0 | 00 | 0 | 0 | — |
| 11 | 0 | 1 | 1 | 00 | 0 | 0 | — |
| 11 | 1 | 0 | 0 | 00 | 0 | 0 | — |
| 11 | 1 | 0 | 1 | 00 | 0 | 0 | — |
| 11 | 1 | 1 | 0 | 00 | 0 | 0 | — |
| 11 | 1 | 1 | 1 | 00 | 0 | 0 | — |

### 8.3 Reset coverage

The following four rows exercise reset from each code with all functional inputs asserted; derive the other seven input combinations for each state using the same reset priority. In the later independent lab, test the full 64-row next-state/Moore-output combination table, including all 32 reset-asserted cases. Reset does not mask present-state output decodes; if Q=01 before capture, BUSY_OUT=1 even though candidate is 00. If Q=10, DONE_OUT=1 until the reset edge.

| Q | REQ FIN ACK | RST | Expected Dreg | BUSY_OUT | DONE_OUT | Observed Dreg/B/D |
| --- | --- | --- | --- | --- | --- | --- |
| 00 | 111 | 1 | 00 | 0 | 0 | — |
| 01 | 111 | 1 | 00 | 1 | 0 | — |
| 10 | 111 | 1 | 00 | 0 | 1 | — |
| 11 | 111 | 1 | 00 | 0 | 0 | — |

### 8.4 What coverage proves and does not prove

A complete truth table can establish the intended finite combinational function of the tested circuit, assuming every observation matches and signals are valid. Sequential event tests additionally establish correct storage and clock behavior for the exercised sequence. A combinational test of `11` verifies the recovery candidate but is not evidence that a live state register was injected with `11`. A simulator test at ideal logic level does not verify metastability, electrical limits, physical timing closure or all possible faults. No finite functional exercise here certifies a production controller.

## 9. Guided practical implementation

### 9.1 Prepare the environment

Use the approved local graphical simulator and follow `Labs/README.md`. Create a fresh user-owned working sandbox. Use your verified components from topics 04, 06 and 09. Record OS, simulator version and source provenance, date and circuit revision in `learning-notes.md` (L11). Make two independent top-level test circuits, one for the counter and one for the FSM, in a local learner-owned circuit document. These are working evidence artifacts, not new curriculum files. Use only known binary inputs; do not load untrusted circuit files or scripts. No physical devices, cloud access, administrative privilege or personal data is required.

Turn automatic clock ticks off. Enable propagation and wait for signals to settle after each manual change. Set a one-bit input CLK initially to zero, then manually change it to one for a single capture. Lower it before another rising edge. Confirm the actual clock value, not merely a tick count. Use input/output pin labels and numeric probe values rather than wire colors alone. Read the installed component help for bit widths, trigger setting, port names, enable and reset behavior. Record those actual settings. If your version has asynchronous clear, preset or native enable pins, tie each to its known documented inactive/active value as appropriate. Never leave a required input unconnected.

Preflight: test a 2-bit pin and splitter with values `01`, `10` to confirm that bit 0 and bit 1 are not reversed. Rejoin the bits and compare the displayed bus. Test a 2-bit MUX for both select values using distinct inputs. Verify a rising-edge register by setting D, toggling CLK once, changing D during high phase, falling, then capturing again. Observe each step. If any mismatch occurs, stop and repair the primitive before building sequential feedback.

### 9.2 Construct the counter

1. Create two-bit storage using either a verified REG2 or two positive-edge DFFs. If using a register primitive, configure width 2 and rising-edge trigger. If using DFFs, attach both clock ports to the same CLK; join the two outputs to a bus with explicit bit mapping. Expose Q using a probe or output pin. Do not use the simulator's complete built-in counter as the submitted implementation.
2. Split Q into Q1,Q0. Build `I0=NOT Q0`, `I1=Q1 XOR Q0`; join into I with I1 as bit 1. Probe I0,I1 and I. With a separate synthetic combinational harness, verify all four incrementer cases.
3. Configure two two-input, two-bit MUXes. Confirm their data port numbering from help. First D0=Q, D1=I, selector EN, output W. Second D0=W, D1=00, selector RST, output Dreg. If a MUX has an enable input, configure or tie it to its documented enabled value. All selectors are one bit. If using gate-based MUXes, replicate the one-bit construction from topic 06 for each bus bit, sharing selector signals only.
4. Connect Dreg to storage D, CLK to the clock port, Q feedback to the increment and enable paths. Test the candidate logic using the 16-row table separately. Do not attach synthetic Q and actual register Q to the same net.
5. Assert RST=1 and execute a rising edge to establish Q=00, even if initial display is already zero. Lower CLK and release reset before the next active edge. Save a known-good baseline revision before attempting variations.
6. Execute the trace below. Record clock before/after, Q before, predicted candidate, actual candidate before the event, Q after settling and evidence reference. Change controls in a stable interval before an active edge; for a no-edge row, keep the same CLK level or lower it as specified. Record intermediate control changes separately if needed. Each row is a planned event, not a measured duration.

| ID | CLK | EN | RST | Q before | Candidate | Q after (expected) | Observed Q |
| --- | --- | --- | --- | --- | --- | --- | --- |
| C00 | 0→1 | 1 | 1 | 00 | 00 | 00 | — |
| C01 | 1→0 | 1 | 0 | 00 | 01 | 00 | — |
| C02 | 0→1 | 1 | 0 | 00 | 01 | 01 | — |
| C03 | 1→0 | 1 | 0 | 01 | 10 | 01 | — |
| C04 | 0→1 | 1 | 0 | 01 | 10 | 10 | — |
| C05 | 1→1 | 0 | 0 | 10 | 10 | 10 | — |
| C06 | 1→0 | 0 | 0 | 10 | 10 | 10 | — |
| C07 | 0→1 | 0 | 0 | 10 | 10 | 10 | — |
| C08 | 1→0 | 1 | 0 | 10 | 11 | 10 | — |
| C09 | 0→1 | 1 | 0 | 10 | 11 | 11 | — |
| C10 | 1→0 | 1 | 0 | 11 | 00 | 11 | — |
| C11 | 0→1 | 1 | 0 | 11 | 00 | 00 | — |
| C12 | 1→0 | 1 | 0 | 00 | 01 | 00 | — |
| C13 | 0→1 | 1 | 0 | 00 | 01 | 01 | — |
| C14 | 1→1 | 1 | 1 | 01 | 00 | 01 | — |
| C15 | 1→0 | 1 | 1 | 01 | 00 | 01 | — |
| C16 | 0→1 | 1 | 1 | 01 | 00 | 00 | — |

The trace assumes a paper initial Q=00, CLK=0; in the real circuit the initial state may be unknown until C00, so record the real pre-reset state without inventing a value. C02, C04, C07, C09, C11, C13 give six operational rising edges after reset, including a hold and wrap. C14 and C15 demonstrate that asserting reset and lowering the clock do not themselves change nonzero Q. C16 checks reset priority with EN=1. If you cannot initialize the paper starting state in the tool, record the limitation and begin assertions at the successful reset edge.

### 9.3 Construct the FSM next-state logic independently

1. Build a combinational subcircuit `FSM_LOGIC` with two-bit input Q, one-bit REQ, FIN, ACK, RST, two-bit Dreg and one-bit BUSY_OUT/DONE_OUT outputs. In this test harness Q is a manually set input, not a register output. Place probes on I,B,D, next1,next0 and Dreg. Every input is defined.
2. Use the state decoder and four AND terms from Section 7. Use two OR gates, one for each next-state bit. Join next1 and next0 into a two-bit bus. Route through a two-bit reset MUX with D0=next, D1=00, select RST. Connect B and D directly to output pins. Do not implement reset by masking these Moore outputs.
3. Test Q=00,01,10,11 in ascending order and REQ FIN ACK=000 through 111 for each at RST=0. Compare Dreg and both outputs with all 32 rows in Section 8. With RST=1 test all four Q codes at minimum here and verify all eight functional input combinations in the later independent lab (or do all 64 now). Record actual values for all executed rows, not just PASS. Verify `11` with every input triple and confirm recovery candidate 00.
4. Create a separate top-level `FSM` circuit; instantiate your tested FSM_LOGIC block. Connect REG2 Q to its Q input, Dreg output to REG2 D, and CLK to the storage clock port. Pass REQ, FIN, ACK and RST from the top-level one-bit pins. Observe Q and both Moore outputs. Use the same storage configuration as the counter. There is no load-enable control for the FSM state register in normal operation; each rising edge captures the prepared candidate. Tie native enable active and native async reset inactive. Connect only one driver to each wire.
5. Reset explicitly at a rising edge. Execute the planned path below with stable inputs and manual clock changes. Use probes for pre-edge candidate and post-edge state/outputs. Lower CLK before each new capture. When a row changes inputs and raises CLK, prepare inputs first, wait for settling, then raise CLK; do not toggle both simultaneously. For non-edge rows observe the expected hold. At each row record the pre-edge and post-edge values and an evidence reference.

| ID | CLK | REQ FIN ACK | RST | Q before | Candidate | Q after | Outputs after B,D | Observed Q/B/D |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| F00 | 0→1 | 000 | 1 | 00 | 00 | 00 | 00 | — |
| F01 | 1→0 | 111 | 0 | 00 | 01 | 00 | 00 | — |
| F02 | 0→1 | 111 | 0 | 00 | 01 | 01 | 10 | — |
| F03 | 1→1 | 001 | 0 | 01 | 01 | 01 | 10 | — |
| F04 | 1→0 | 101 | 0 | 01 | 01 | 01 | 10 | — |
| F05 | 0→1 | 101 | 0 | 01 | 01 | 01 | 10 | — |
| F06 | 1→0 | 111 | 0 | 01 | 10 | 01 | 10 | — |
| F07 | 0→1 | 111 | 0 | 01 | 10 | 10 | 01 | — |
| F08 | 1→0 | 110 | 0 | 10 | 10 | 10 | 01 | — |
| F09 | 0→1 | 110 | 0 | 10 | 10 | 10 | 01 | — |
| F10 | 1→0 | 111 | 0 | 10 | 00 | 10 | 01 | — |
| F11 | 0→1 | 111 | 0 | 10 | 00 | 00 | 00 | — |
| F12 | 1→0 | 011 | 0 | 00 | 00 | 00 | 00 | — |
| F13 | 0→1 | 011 | 0 | 00 | 00 | 00 | 00 | — |
| F14 | 1→0 | 100 | 0 | 00 | 01 | 00 | 00 | — |
| F15 | 0→1 | 100 | 0 | 00 | 01 | 01 | 10 | — |
| F16 | 1→1 | 111 | 1 | 01 | 00 | 01 | 10 | — |
| F17 | 1→0 | 111 | 1 | 01 | 00 | 01 | 10 | — |
| F18 | 0→1 | 111 | 1 | 01 | 00 | 00 | 00 | — |

This trace assumes initial paper Q=00 and CLK=0. In the live circuit establish the state at F00. F02,F05,F07,F09,F11 cover IDLE→BUSY→BUSY→DONE→DONE→IDLE. F13 covers the IDLE self-loop while irrelevant inputs are high. F15–F18 verify reset in BUSY, including high-phase and falling-edge hold and the final rising-edge reset. Simultaneous asserted functional inputs test relevance without implying multiple transitions. If a live trace is abbreviated, at minimum simulate the named five-transition path and reset in BUSY; complete remaining coverage during independent practice. A paper trace alone does not satisfy the live requirement.

### 9.4 Unused-state recovery experiment

The normal FSM should never enter `11` from a legal state under the ideal binary contract. To test recovery at the sequential level, use a disposable test copy, not your normal implementation. If your approved simulator supports a documented test-state facility, use it only in that copy. Otherwise insert a two-bit test-load MUX between Dreg and the register D port: D0=normal Dreg, D1=11, selector TEST_LOAD. Clock with TEST_LOAD=1 to deliberately capture 11; then lower the clock, set TEST_LOAD=0, keep RST=0 and choose a known input combination, wait for next-state logic to settle. Observe Q=11, BUSY_OUT=0, DONE_OUT=0 and normal candidate 00. At the next rising edge observe Q=00. Remove the test copy from normal execution and retain its labeled evidence separately. Do not permanently add this override to the assessed controller or use the tool's force-state control as ordinary operating logic.

If safe test-state injection is unavailable, the separate combinational harness already verifies all eight `11` cases at RST=0 and the reset cases. Record that sequential injection was not performed and distinguish the verified recovery logic from the unexecuted integrated test. The roadmap explicitly permits this logic-level fallback. Unknown or simulator error values are not legal binary code 11. A logical default path cannot guarantee recovery from metastability or all physical faults.

## 10. Evidence, troubleshooting and trade-offs

For each run, retain the versioned circuit, labeled diagram with port/width/edge legend, expected worksheet, actual observations, date, tool/version, revision and test identifiers. Use the L11 section in `learning-notes.md` and evidence log. Capture the trace as values, not only a screenshot of final Q. Use synthetic inputs and remove usernames, directory paths containing personal identifiers and unrelated screen contents. A supplied expected table is never an actual measurement. If a simulator is unavailable, complete the paper derivations, explicitly mark live tests pending and seek an approved environment before claiming mastery. No learner score is prefilled.

Suggested observation record (one row per event or combinational vector):

| Test ID / revision | Q before | Inputs / CLK event | Expected candidate | Observed candidate before edge | Expected Q after / outputs | Observed Q after / outputs | Evidence / discrepancy |
|---|---|---|---|---|---|---|---|
| — | — | — | — | — | — | — | — |

Debug systematically: isolate combinational next-state logic first, then clock and storage, then integrated feedback. Compare expected and actual at the first point of disagreement. Keep the failed evidence; record hypothesis, discriminating test, correction and regression. Do not guess a correction based solely on an unexpected final value.

| Symptom | Candidate cause | Discriminating check and correction |
|---|---|---|
| Count changes on falling edge | Wrong trigger selection | Probe CLK and Q at both edges; configure rising edge and retest. |
| Count jumps from 01 to 00 | Bit order or use of new Q0 | Probe old Q, I0,I1 and Dreg; confirm both DFFs sample same old state. |
| Count ignores EN=0 | MUX D0/D1 reversed or EN disconnected | Set nonzero Q and compare W with Q and I; verify D0=Q. |
| Reset occurs before rising edge | Native asynchronous clear used | Hold CLK steady, assert reset, inspect storage pins; tie async clear inactive and use external MUX. |
| FSM stays in BUSY with FIN=1 | Wrong B decode, FIN wire or next1 term | Test Q=01, FIN=1 in harness; B=1 and next1=1 should be seen. |
| BUSY_OUT goes high in IDLE | Output decode attached to candidate rather than Q | With Q=00 and REQ=1, candidate 01 but BUSY_OUT must still be 0 before capture. |
| Both FSM outputs high in a settled valid state | Decoder/bit mapping error | Test four state codes separately; B and D never simultaneously high. |
| State remains 11 at next edge | Illegal-state recovery or capture fault | Verify normal Dreg=00 from 11, then verify trigger and no override. |
| Output unknown or wire error | Undefined inputs, mismatched width or competing drivers | Inspect bit widths and every port; isolate the first invalid signal. Never silently substitute zero. |
| Machine seems to advance twice | Automatic ticks or incorrect event logging | Disable ticks, record CLK before and after, verify one capture per rising edge. |

### 10.1 Independent fault-isolation practice

In a disposable copy of your counter, swap the enable MUX's D0 and D1. Predict a distinguishing test before running: for Q=01, EN=0, RST=0 at a rising edge the correct counter holds 01; the faulty route captures 10. Observe W before the edge and Q afterward. Repair the mapping in the copy, repeat the same test and also an enabled increment and reset-priority case. Record actual results and correction. This is an intentionally introduced functional fault, not evidence of a spontaneous hardware failure. This optional practice helps prepare for the later lab's mandatory fault injection; it does not replace the later independent lab.

### 10.2 Engineering applications and boundaries

Counters appear in clocked sequencing, address progression, event counting and control logic. Hardware counters count sampled events; a physical asynchronous event source may need synchronization or a dedicated event-transfer scheme. A counter with two bits cannot remember the absolute number of events beyond wrap without extra state or external tracking. Software metrics may also wrap or saturate depending on their defined representation, but software counters execute through instructions and may face concurrency issues not modeled by the hardware counter here.

FSM reasoning appears in hardware controllers and transaction sequencing. In software, a workflow with states such as pending, running and completed can be specified similarly. Data pipelines, infrastructure orchestration and AI inference workflows can benefit from explicit transition conditions, legal/illegal states, error handling and test coverage. The analogy is conceptual: distributed workflows require persistence, retries, concurrency, failure and recovery policies that are not supplied by this two-bit controller. A GPU/AI accelerator contains control logic, but this circuit is not a GPU scheduler or a model of accelerator execution.

A compact state encoding uses fewer storage bits for this example than a one-hot encoding, but area and speed depend on the next-state and decode logic, storage cells and implementation technology. A one-hot encoding can simplify some decodes at the cost of additional state bits. Neither encoding is universally superior. More states and inputs can make manual transition tables large: k states and m binary inputs yield k×2^m combinations before reset or unused encodings are considered. Complete small examples develop the discipline needed for larger verification methods; formal model checking, state minimization and encoding optimization are later topics. Real hardware must satisfy setup and hold timing and appropriate clock-domain crossing constraints. A two-FF synchronizer for a suitable level signal reduces risk but does not guarantee detection of arbitrary pulses or coherent multi-bit transfer. Do not rely on the ideal simulator for physical timing claims.

## 11. Practice exercises and worked solutions

Attempt these before reading the answers. For each, distinguish candidate state from post-edge state and include bit width and active edge in your reasoning.

1. List all states of a three-bit natural binary counter. Starting at `110`, compute three enabled rising edges with no reset. Explain the modulus.
2. For the two-bit counter, derive I1 and I0 at Q=10. Find W and Dreg for EN=0,RST=0, then EN=1,RST=1. What happens if CLK remains high in both cases?
3. Starting at Q=01, trace EN=0,1,1,1 at four rising edges with RST=0. Why is the last state not an error?
4. Classify the counter's Q output and the FSM's BUSY_OUT as present-state-dependent or input-dependent. Give a hypothetical Mealy output for the DONE state.
5. For the request controller, explain why REQ=0,FIN=1,ACK=1 cannot leave IDLE. Derive both candidate bits.
6. For Q=01, REQ=1,FIN=0,ACK=1, calculate I,B,D, next1,next0, candidate and present Moore outputs. Repeat for FIN=1.
7. For Q=10, all functional inputs high and RST=1, identify the candidate, outputs before the edge, and outputs after the edge. What if the clock is falling instead?
8. Calculate the state path from IDLE for five rising edges with all functional inputs high and reset inactive. Does this prove a reliable handshake?
9. Explain how unused state 11 is handled and why an unknown simulator state is not equivalent to 11. How would you test the unused state without changing the normal circuit?
10. A proposed implementation connects two independent AND outputs directly together to form an OR. Identify the error and give the correct implementation.
11. If a controller has five legal states, how many compact binary bits are minimally required? How many code patterns are unused under that encoding? Does this determine which encoding is fastest?
12. Sketch a two-bit counter and a request FSM from memory. Label present Q, next-state logic, Dreg, CLK, reset selection, and outputs. Explain the difference between their rules. Use the port contracts to check the sketch after finishing.

### Worked solutions

1. States are 000,001,010,011,100,101,110,111. Starting from 110 (6), the next three enabled edges are 111,000,001. Three bits encode eight unsigned values; the next count is modulo 8.
2. Q1=1, Q0=0. I1=1 XOR 0=1, I0=1, I=11. With EN=0 and RST=0, W=10, Dreg=10. With EN=1 and RST=1, W=11, Dreg=00. If CLK remains high, no rising edge occurs and Q stays 10; the candidate can change.
3. States after edges are 01,10,11,00. The last step wraps modulo 4; the fixed-width state has no extra carry bit.
4. Q is stored state and BUSY_OUT is decoded present state. A hypothetical Mealy output is `D ∧ ACK`, which changes with ACK while the machine is in DONE. It is not an output of the specified machine.
5. Q=00 gives I=1,B=D=0. REQ=0 yields next0=0; neither DONE-producing term is active, so next1=0. The next state is IDLE; FIN/ACK have no effect there.
6. Q=01 gives I=0,B=1,D=0. FIN=0: next1=0,next0=1 → 01. FIN=1: next1=1,next0=0 → 10. Present outputs are BUSY_OUT=1,DONE_OUT=0 in both cases. After a rising edge in the second case, outputs change to 0,1.
7. Reset overrides to candidate 00. With Q=10 before edge, outputs are 0,1. After a rising edge Q=00 and outputs 0,0. A falling edge holds Q=10 and outputs 0,1.
8. BUSY,DONE,IDLE,BUSY,DONE. Each edge selects the relevant input from current state. There is no queuing or protection against missed requests or repeated held requests, so the sequence does not establish a reliable handshake.
9. All legal decodes are zero for binary 11, so Dreg=00 with either reset value. At a rising edge it recovers to IDLE. An unknown is not a binary pattern and must be investigated. Test in a disposable copy with an authorized test facility/test-load MUX, or verify candidate 00 in the independent logic harness and disclose the lack of state injection.
10. Competing driven outputs must not share a net. Place a two-input OR gate; connect each AND output to a distinct input, and use the OR output as the result.
11. Three bits, since 2²=4 < 5 and 2³=8 ≥ 5. Three of eight patterns are unused for five legal states. The fastest or smallest implementation depends on logic, encoding and technology, not solely on count of bits.
12. Compare to Sections 4 and 7. Both use storage and next-state logic with one common clock, but the counter advances numerical state when enabled, while the FSM selects an event-specific transition and decodes Moore outputs. Confirm reset priority and the absence of combinational feedback without storage.

## 12. Independent mastery assessment

Hide the supplied answer material and circuit drawings. Complete each task independently. For live tests save a new revision or a fresh design and derive expected values before observing. A self-review with a hidden key is allowed; guidance-dependent work scores 1 until independently repeated. Do not use supplied tables as evidence.

**M1 — Counter table and trace.** Derive the full 16-row counter next-state table and explain why both state bits use old Q. Reconstruct the gate-based counter independently. Given initial Q=11, CLK=0, perform the following eight events: (1) rise with EN=1,RST=0; (2) fall with EN=0,RST=0; (3) rise with EN=0,RST=0; (4) fall with EN=1,RST=0; (5) rise with EN=1,RST=0; (6) keep CLK high and assert RST=1,EN=1; (7) fall with those controls; (8) rise with those controls. Establish Q=11 by reset and counting before live test. Record candidate and actual state after each event. Explain wrap, hold and priority.

**M2 — Output versus transition.** Draw the state diagram of the exact request FSM, identify Moore output rules and explain a Mealy contrast. State the output pair before and after an edge from BUSY with FIN=1. Explain why reset assertion without a rising edge does not change the specified Moore outputs.

**M3 — Next-state equations and full coverage.** Derive both candidate bits from the symbolic transition rules, including reset override. Enumerate the 32 input combinations at RST=0 and derive reset for all four states. Reconstruct the decoder and logic without copying the saved guided circuit; test each legal transition, each self-loop and ignored input conditions, with recorded actual evidence. Verify the 11 recovery candidate for all eight functional input patterns. If injection is supported, perform the separate sequential recovery experiment; otherwise document the allowed logic-level fallback. Test reset in BUSY.

**M4 — Fresh simultaneous-input trace.** Initial Q=10, CLK=0. Use the sequence below (prepare controls before each edge). Derive candidate, Q after and both outputs after each row. Establish DONE in the real circuit by reset, REQ then FIN before starting. Explain why held REQ can restart work and why this machine may ignore a request during BUSY. Capture observations on the rebuilt circuit.

| ID | CLK | REQ FIN ACK | RST |
|---|---|---|---|
| MF1 | 0→1 | 110 | 0 |
| MF2 | 1→0 | 101 | 0 |
| MF3 | 0→1 | 101 | 0 |
| MF4 | 1→0 | 111 | 0 |
| MF5 | 0→1 | 111 | 0 |
| MF6 | 1→0 | 010 | 0 |
| MF7 | 0→1 | 010 | 0 |
| MF8 | 1→0 | 111 | 1 |
| MF9 | 0→1 | 111 | 1 |

### 12.1 Self-review key (read only after attempting)

M1 reference predictions:

| ID | CLK | EN | RST | Q before | Candidate | Q after (expected) | Observed Q |
| --- | --- | --- | --- | --- | --- | --- | --- |
| MC1 | 0→1 | 1 | 0 | 11 | 00 | 00 | — |
| MC2 | 1→0 | 0 | 0 | 00 | 00 | 00 | — |
| MC3 | 0→1 | 0 | 0 | 00 | 00 | 00 | — |
| MC4 | 1→0 | 1 | 0 | 00 | 01 | 00 | — |
| MC5 | 0→1 | 1 | 0 | 00 | 01 | 01 | — |
| MC6 | 1→1 | 1 | 1 | 01 | 00 | 01 | — |
| MC7 | 1→0 | 1 | 1 | 01 | 00 | 01 | — |
| MC8 | 0→1 | 1 | 1 | 01 | 00 | 00 | — |

M2: Moore output pair depends on stored Q. From BUSY with FIN=1 and reset inactive, before edge B,D=1,0 and candidate=10. After rise Q=10 and B,D=0,1. With RST=1 the candidate instead becomes 00; the outputs still reflect BUSY until the next rising edge. A hypothetical Mealy signal `B ∧ FIN` can depend directly on FIN without capture.

M3: next1=(B∧FIN)∨(D∧¬ACK); next0=(I∧REQ)∨(B∧¬FIN); both masked by ¬RST or selected by the explicit reset MUX. Compare the independently derived table against Section 8. All unused code 11 cases prepare 00. Legal transition coverage comprises IDLE self/advance, BUSY self/advance and DONE self/advance; reset from BUSY and ignored inputs also need evidence. Verify the documented logic-level recovery fallback if necessary.

M4 reference predictions:

| ID | CLK | REQ FIN ACK | RST | Q before | Candidate | Q after | Outputs after B,D | Observed Q/B/D |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| MF1 | 0→1 | 110 | 0 | 10 | 10 | 10 | 01 | — |
| MF2 | 1→0 | 101 | 0 | 10 | 00 | 10 | 01 | — |
| MF3 | 0→1 | 101 | 0 | 10 | 00 | 00 | 00 | — |
| MF4 | 1→0 | 111 | 0 | 00 | 01 | 00 | 00 | — |
| MF5 | 0→1 | 111 | 0 | 00 | 01 | 01 | 10 | — |
| MF6 | 1→0 | 010 | 0 | 01 | 10 | 01 | 10 | — |
| MF7 | 0→1 | 010 | 0 | 01 | 10 | 10 | 01 | — |
| MF8 | 1→0 | 111 | 1 | 10 | 00 | 10 | 01 | — |
| MF9 | 0→1 | 111 | 1 | 10 | 00 | 00 | 00 | — |

### 12.2 Mastery gate

| Criterion | Score (0/1/2, learner entry) | Evidence / correction |
|---|---|---|
| M1 — Complete counter table, trace, implementation and explanation | — | — |
| M2 — Output/transition distinction and state diagram | — | — |
| M3 — FSM next-state derivation, coverage, reset and recovery logic | — | — |
| M4 — Fresh sequential trace and simultaneous-input explanation | — | — |

Score 0 if unable to perform or explain, 1 if correct only with guidance, 2 if independently correct with the required evidence. All four criteria must reach 2 (8/8), with safety and evidence-integrity vetoes cleared. This rubric makes the roadmap's gate measurable; it does not replace any later module or project acceptance criterion. If live simulation cannot be performed, mark practical portions pending, not passed. If a logic error is found, preserve initial work, diagnose, correct and retest a fresh variation. Mark unused-state injection unavailable only where genuinely unsupported and record the actual logic-level test instead.

Completion checklist:

- [ ] I derived the counter's complete truth table and reproduced a fresh trace, including wrap, hold and reset priority.
- [ ] I demonstrated the shared rising-edge clock and no updates on steady/falling clock events.
- [ ] I defined state, transition, output and initial/reset behavior and contrasted Moore and Mealy models.
- [ ] I derived both next-state functions, tested all 32 non-reset rows and reset from every code, and can explain input relevance for simultaneous inputs.
- [ ] I verified the unused-state recovery logic and disclosed whether sequential injection was performed.
- [ ] I captured the required sequential path, reset in BUSY and actual before/after evidence.
- [ ] I completed L11 learning notes, evidence references, remediation and achieved all four criteria independently without vetoes.

## 13. Summary and handoff

A synchronous counter uses stored state and a next-state function to count enabled clock events within a defined width. The two-bit incrementer uses NOT for the low bit and XOR for the high bit; feedback enable selection and a highest-priority reset MUX produce its candidate. Wrap is the expected modulo behavior. A finite-state machine instead uses a finite collection of symbolic states and explicit transition/output functions. The request controller uses IDLE=00, BUSY=01, DONE=10 and recovers from unused code 11. Its Moore outputs are decoded from present state, and only one relevant input controls a transition per edge. A synchronous reset changes state on the active edge, not at assertion. Test the combinational function exhaustively where practical, then test the integrated sequential behavior; preserve the distinction between expected and observed results.

Next topic: `12-datapaths-and-control-signals.md`. It integrates arithmetic, selectors, storage and explicit control into the module's miniature four-bit accumulator. The counter and FSM are separate learning and independent-lab tasks: you do not need to integrate this request FSM into the accumulator or build a CPU. Transfer the interface-contract, next-state reasoning, clock discipline and verification method. Advance after meeting the lesson gate or explicitly resolving any blocker.
