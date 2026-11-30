# 05 — Combinational versus Sequential Logic

**Version:** 1.0 | **Level:** Beginner, Stage 0 | **Type:** Theory, manual reasoning and guided functional simulation

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C02-Computer Hardware and Processor Architecture/`  
**Module:** `03-Digital-Logic-and-Computer-Building-Blocks/`

## 1. Introduction: computation and memory

Imagine a device that turns on an indicator whenever two switches are on. If both switches are currently on, the indicator is on, regardless of what happened previously (after the circuit has settled). Now imagine a device that changes an indicator from off to on, or on to off, every time it receives a permitted update event. To know the next value, it must know the value it already holds. The second device needs memory of a previous event.

These examples introduce two major classes of digital logic:

- **Combinational logic:** a circuit whose settled outputs are determined by its current valid inputs under its functional contract.
- **Sequential logic:** a system containing logical state that can be retained across events and can influence later behavior. Its outputs may depend on stored state and, in some designs, on current inputs as well.

The distinction is not about whether a circuit is simple or complex, or whether electricity moves instantaneously. It is about whether the functional behavior needs stored information. A large arithmetic circuit may be combinational; a one-bit storage element may be sequential.

This topic connects the six logic gates from topic 04 to the routing circuits, arithmetic circuits, registers, counters and datapaths in the rest of this module. You will learn to identify the functional boundary of a circuit before attempting to design it.

## 2. Prerequisites, outcomes and scope

### 2.1 Readiness

Complete the applicable gates from topics 01–04. Before proceeding, independently answer these questions.

| Question | Your answer | Score (0–2) |
|---|---|---|
| What do logic 0 and logic 1 represent at the digital abstraction? | | |
| What does a two-input XOR produce for 00, 01, 10, 11? | | |
| What is the meaning of a truth table? | | |
| What is propagation delay at an introductory level? | | |
| How do you connect one output to several gate inputs without tying separate drivers together? | | |

Expected reasoning: 0 and 1 are abstract logical values represented by valid physical signal ranges; XOR yields 0, 1, 1, 0; a truth table describes a function over valid input combinations, not a sequence of times; propagation delay concerns the time needed for an input change to affect an output; a wire can branch from one driver to several compatible input ports. If any answer requires help, revisit the relevant previous lesson and retry independently. Apply the existing 0/1/2 scale: 0 = cannot do or explain, 1 = with guidance, 2 = independently with explanation.

### 2.2 Learning objectives

By completion, you should independently:

1. Distinguish current input, settled output, stored state and next state.
2. Explain why a combinational truth table does not describe timing or retained state.
3. Draw and interpret combinational and clocked sequential architectures.
4. Explain the role of feedback and a state register in a clocked system.
5. Evaluate the one-bit toggle rule for every current-state/input pair.
6. Trace multiple rising edges from a declared initial state.
7. Classify six circuits with reasoning, not merely by their names.
8. Test the same AND input combination after different histories and record actual observations.

### 2.3 Learning depth

| Depth | Content |
|---|---|
| M — Master now | Combinational versus sequential behavior; current and next state; block diagrams; one-bit toggle trace; independent classification; settled AND experiment |
| I — Introductory | Clock edges, latch and flip-flop distinction, feedback, propagation delay, glitches and asynchronous sequential logic |
| D — Deferred | Detailed latch/DFF/register implementation (09); timing and synchronization (10); counter and FSM design (11); datapath implementation (12); hazard-free asynchronous design, HDL and physical timing sign-off (later specialist work) |

You do not need programming, a physical board, calculus or transistor-level circuit design.

## 3. Combinational logic

### 3.1 Inputs, outputs and functional contracts

An input is a signal received by a circuit. An output is a signal produced by it. A functional contract states what the output must be for allowed inputs. For a combinational circuit, write `Y = f(A, B, ...)`, where `Y` is the output, `f` is a function (a rule), and `A`, `B` and any further names are current input signals. For several outputs, each output has its own rule. A function assigns a definite output to each valid input combination.

For the AND gate, `Y = A ∧ B`. The symbol `∧` means logical AND. It produces 1 only when both inputs are 1.

| A | B | Y |
|---|---|---|
| 0 | 0 | 0 |
| 0 | 1 | 0 |
| 1 | 0 | 0 |
| 1 | 1 | 1 |

If you receive `A=1` and `B=1`, the expected settled result is 1. Knowing whether A or B was previously 0 is not necessary to predict that settled result. Do not confuse a truth table row with a moment on a clock. Each row is a possible input assignment.

### 3.2 Internal working mechanism

Logic gates transform their input signals into output signals. Connecting gates creates a network of transformations. A circuit built from combinational blocks with no circular dependency remains combinational when its functional and timing assumptions are respected. For example, the signal from an AND gate may be fed into an OR gate, with the latter also receiving another input:

```text
A ----> AND input 1
B ----> AND input 2
AND output ----> OR input 1
C -------------> OR input 2
OR output -----> Y
```

The resulting rule is `Y = (A ∧ B) ∨ C`. Here `∨` means inclusive OR. If `A=1`, `B=0`, `C=1`, first compute `A ∧ B = 0`; then compute `0 ∨ 1 = 1`. This ordering is how we reason about dependencies; physical gates respond as signals propagate, not by running a software instruction for each gate.

### 3.3 Worked example: inverter and history

An inverter implements `Y = ¬A`, where `¬` means NOT. Suppose the circuit is tested twice:

| Trial | Previous settled A | Current A | Expected settled Y |
|---|---|---|---|
| 1 | 0 | 1 | 0 |
| 2 | 1 | 1 | 0 |

In trial 1 the signal changes; in trial 2 it does not. The intermediate behavior may differ, but after settling the correct output is 0 in both cases. No retained logical state is needed.

### 3.4 Propagation delay and glitches (I)

The physical output of a gate takes time to respond to a changing input. Propagation delay was introduced in topic 01. In a multi-path circuit, signals can arrive at different times and temporarily produce an undesired output, called a glitch. This is a timing effect, not automatically intended state.

For example, `Y = A ∨ ¬A` has a settled truth-table output of 1 for either value of A. In a particular physical implementation with a direct path and an inverter path, a transition from 1 to 0 can temporarily make both OR inputs low if the direct path changes first and the inverse path changes sufficiently later. Whether a visible glitch occurs depends on path delays and gate response. The truth table alone cannot predict it.

```text
Illustration of different path arrivals (not a measured waveform):
Before transition: direct A=1, inverse=0, Y=1
Possible transient: direct A=0, inverse=0, Y may briefly be 0
After settling:    direct A=0, inverse=1, Y=1
```

Do not assume every implementation glitches or every digital simulator reproduces the physical behavior. This lesson checks settled function, not transient timing. More rigorous timing constraints are introduced in topic 10.

## 4. Sequential logic and stored state

### 4.1 What is state?

State is information retained by a system that can affect its subsequent behavior. A one-bit state can be either 0 or 1. A register containing `n` bits can encode up to `2^n` different bit patterns; not all encodings must be used by a specific design. For a simple toggle device, one bit is sufficient: it remembers whether the output is currently 0 or 1.

A signal is a value conveyed through an interface; a state is retained information in the functional system. A clock provides timing events; it is not itself the stored data of the toggle. A wire carries a signal and is not a deliberately designed logical storage element merely because it has physical capacitance or delay.

### 4.2 Current state, next state and output

Use the following notation throughout this lesson:

| Symbol | Meaning |
|---|---|
| `Q` | Current stored state (one bit in our example) |
| `Q_next` | Value to be stored at the next permitted update event under the specified rule |
| `T` | One-bit toggle request input |
| `CLK` | Clock signal in a clocked example |
| `D` | Data input of a D flip-flop; the candidate value to capture |
| `Y` | A named external output, if used |
| `⊕` | Exclusive OR (XOR) for two bits |
| `→` | Information flow or a state transition, depending on diagram context |

The candidate next-state signal can change before an update. The stored Q does not change just because the candidate changes in our ideal edge-triggered model. We use `Q_next` to denote the state that will result at the next active edge, assuming valid, stable inputs and the relevant timing conditions.

A sequential model can use a next-state rule `Q_next = g(Q, T)` and an output rule `Y = h(Q, T)` or `Y = h(Q)`. Here `g` and `h` name functions. In our toggle example the external value is simply Q. Some sequential systems also have outputs that respond to current inputs between updates; not every output in a sequential circuit must wait for a clock edge.

### 4.3 Storage elements and update events (I)

- A **latch** is a storage element that can be level-sensitive. For instance, a D latch may follow its input while its enable is active and hold the last value when the enable becomes inactive.
- A **D flip-flop (DFF)** is an edge-triggered storage element in the model used here. It captures one input bit at its specified active clock edge and retains the value between active edges, assuming no other active controls and valid operation.
- A **register** is a storage unit for one or more bits, commonly constructed from flip-flops in synchronous circuits. It may include load, hold or reset controls.

These descriptions prepare you for topic 09; they do not define the pinout or reset behavior of every component. Do not assume startup state is zero. A circuit needs an explicit initialization contract or a known initial state for a reproducible test. In our manual examples the initial Q is supplied as a premise, not as a claim about physical power-on behavior.

## 5. Architecture and feedback

### 5.1 Original functional diagrams

```text
Combinational: inputs ---> [logic] ---> outputs
Clocked sequential:
 inputs ------> [next-state logic] ------> [state register] ---> state Q
                       ^                         |                  |
                       |                      clock                 |
                       +--------------------------------------------+
```

The upper line illustrates a combinational network. The lower diagram shows a clocked sequential architecture. The arrow returning from Q to the next-state logic represents feedback of the stored value. The clock is a separate input to the state register. The diagram shows information flow, not standardized electrical symbols or literal physical wiring.

### 5.2 Explicit port interpretation

```text
External input T -------------------> [next-state logic]
Current state Q --------------------> [next-state logic]
[next-state logic] -- candidate D --> [state register]
CLK --------------------------------> [state register clock port]
[state register Q output] ----------> observed state Q
                         \----------> feedback input of next-state logic
```

The final branch is from the same Q driver, not a second independently driven wire. Inputs T and Q feed separate ports. D is the candidate input to storage, not an extra stored bit. The state register separates one update from the next, so feedback through it is controlled by the declared update behavior. In an implementation, do not wire an output directly back into another output.

### 5.3 Why feedback alone is insufficient

Suppose you connect the output of a NOT gate directly to its input, without storage or timing control. For a settled binary value q, the circuit would demand `q = ¬q`. If q=0, the right-hand side is 1. If q=1, the right-hand side is 0. Neither is a consistent stable Boolean solution. Actual behavior depends on the physical implementation; it may oscillate or behave outside the assumed digital model. Do not construct this uncontrolled loop as an exercise.

Carefully designed feedback circuits can store state, as will be shown in topic 09. The distinction is controlled, specified storage versus an arbitrary loop. A register in a clocked feedback path allows the next-state computation to use the currently stored value without recursively updating it through a purely combinational loop.

### 5.4 Clocked and non-clocked sequential systems (I)

A clock is a timing signal that alternates between logical values. In our positive-edge model, a rising edge is a transition from 0 to 1; a falling edge is 1 to 0. Not every clocked design uses the rising edge. Check its contract. A steady high clock is not a repeated series of rising edges.

Not all sequential circuits need a periodic clock. A basic latch may be controlled by a level or by asynchronous inputs. An asynchronous sequential circuit can change state in response to events without a common periodic clock. Such designs require careful treatment of timing, races and hazards; designing them is outside this topic.

## 6. Worked sequential example: one-bit toggle

### 6.1 Functional contract

The device has input T and stored output Q. When T=0, keep the previous state at the next rising edge. When T=1, invert the previous state at that edge. Assume the input is valid and stable around the active edge; Q has been initialized to a known value; no other reset or enable is active. The Boolean expression is:

`Q_next = Q ⊕ T`

| Q (before edge) | T | Q_next (after edge) | Meaning |
|---|---|---|---|
| 0 | 0 | 0 | Hold 0 |
| 0 | 1 | 1 | Toggle to 1 |
| 1 | 0 | 1 | Hold 1 |
| 1 | 1 | 0 | Toggle to 0 |

This is a next-state table, not a record of four consecutive events. Each row states what would happen at one permitted edge given those inputs and initial state.

Two trials with the same T=1 can have different outputs after the edge: if Q was 0, it becomes 1; if Q was 1, it becomes 0. That dependence on prior state distinguishes this behavior from a combinational output that depends only on T.

### 6.2 Conceptual implementation

```text
T ------------------> XOR input 1
Q ------------------> XOR input 2
XOR output ---------> D input of rising-edge DFF
CLK ----------------> DFF clock input
DFF Q output -------> observed Q and feedback to XOR input 2
```

At a rising edge, the storage element captures the settled XOR result. After the update, the new Q feeds the XOR again, so its candidate D may change. Q remains held until the next active edge. This explains how the feedback works without requiring a new state on every combinational propagation. Do not implement this circuit in the simulator until topic 09, when storage component properties and initialization are covered.

### 6.3 Manual trace: required roadmap sequence

Initial Q = 0. The input sequence at four rising edges is `1, 0, 1, 1`.

| Rising edge | Q before | T sampled | Calculation | Q after |
|---|---|---|---|---|
| 1 | 0 | 1 | 0 ⊕ 1 = 1 | 1 |
| 2 | 1 | 0 | 1 ⊕ 0 = 1 | 1 |
| 3 | 1 | 1 | 1 ⊕ 1 = 0 | 0 |
| 4 | 0 | 1 | 0 ⊕ 1 = 1 | 1 |

The resulting post-edge sequence is `1, 1, 0, 1`. The after-state from one row becomes the before-state in the next row. Do not restart the state at zero each time. The values are theoretical predictions, not observations.

To understand the importance of initial state, use the same input sequence with Q initially 1:

| Rising edge | Q before | T sampled | Q after |
|---|---|---|---|
| 1 | 1 | 1 | 0 |
| 2 | 0 | 0 | 0 |
| 3 | 0 | 1 | 1 |
| 4 | 1 | 1 | 0 |

### 6.4 Event trace versus truth table

Consider the following idealized event sequence, with Q initially 0 and clock initially low. Observe Q after each event has settled. For this exercise T is stable sufficiently long before and after the rising edges.

| Event | CLK before → after | T after event | Expected Q after event |
|---|---|---|---|
| Set T to 1 while clock low | 0 → 0 | 1 | 0 |
| Rising edge | 0 → 1 | 1 | 1 |
| Set T to 0 while clock high | 1 → 1 | 0 | 1 |
| Falling edge | 1 → 0 | 0 | 1 |
| Rising edge | 0 → 1 | 0 | 1 |
| Falling edge | 1 → 0 | 0 | 1 |
| Set T to 1 while clock low | 0 → 0 | 1 | 1 |
| Rising edge | 0 → 1 | 1 | 0 |

There are eight events but only three active edges. Input changes and falling edges do not update Q in this particular edge-triggered model. This is not a universal description of latches or all flip-flops. No numerical time is specified, and the table is not timing sign-off.

### 6.5 Independent cross-check

The toggle rule changes Q exactly once for every sampled 1 in the input sequence. Consequently an even number of toggles returns Q to its initial value; an odd number inverts it. This parity reasoning is an independent check of the final value, not a replacement for the intermediate trace. The roadmap sequence has three ones; the final value must be the complement of its initial value. Both tables satisfy that rule.

## 7. Comparing common circuits

| Circuit | Stored state? | Example |
|---|---|---|
| Half adder | no | sum and carry follow operands |
| Multiplexer | no | selected input reaches output |
| D flip-flop | yes | captures one bit at active edge |
| Counter | yes | remembers count |
| ALU | no for our design | result follows operands/op |

A half adder adds two single-bit operands and produces a sum and carry (topic 07). A multiplexer selects one input (topic 06). An arithmetic logic unit (ALU) computes a selected arithmetic or logical function (topic 08). For our design the ALU itself has no register; an enclosing datapath has one. A counter remembers a count and updates according to its rule (topic 11). A DFF remembers a bit (topic 09).

| Property | Combinational | Clocked sequential example |
|---|---|---|
| Settled behavior | Current inputs determine outputs | State and potentially current inputs determine behavior |
| Retained logical state | Not part of contract | Required |
| Functional description | Truth table or Boolean rule | Next-state rule, output rule and update contract |
| Initialization | No logical state to initialize | Known state needed for deterministic traces |
| Timing | Propagation and settling matter | Propagation, update events and storage timing matter |
| Verification | Enumerate input combinations | Include initial states, ordered events, and before/after observations |

Always identify the boundary first. A combinational adder connected to a register is not itself stateful, but their combined accumulator is. A component name alone is not enough: some commercial arithmetic blocks include registered inputs or outputs. Our ALU definition is explicitly combinational.

## 8. Practical activity: settled AND output after different histories

### 8.1 Purpose and safe environment

Use the authorized graphical simulator established in [Labs/README.md](Labs/README.md). Recommended: Logisim-evolution; consult your installed version's help for exact component and tool names. Use a disposable local circuit in your authorized workspace, not a physical electrical setup. No paid service, account, physical wiring, elevated privileges or board is required. Keep evidence free of personal identifiers. If the simulator is unavailable, complete the manual predictions and record simulation as pending; do not fill in observations from predictions.

### 8.2 Build the circuit

| Component | Configuration | Purpose |
|---|---|---|
| Input pin A | 1 bit, driven manually | First operand |
| Input pin B | 1 bit, driven manually | Second operand |
| AND gate | 2 inputs, data width 1, no inversions | Implements A ∧ B |
| Output pin or probe Y | 1 bit, receiving/observing only | Displays result |

1. Open a new circuit or a disposable copy of the validated topic 04 AND circuit. Record simulator name/version, operating system and local circuit revision in [learning-notes.md](learning-notes.md), entry L05.
2. Place the two input pins and the gate; configure and check width and input count. Connect A and B to distinct input ports. Connect the gate output to the receiving indicator. Label signals.
3. Inspect all connections; ensure no unused intended input and no two independently driven outputs on one wire. If the installed version provides an option to require connected inputs, use it where appropriate; verify the actual wiring regardless of defaults.
4. Save a working copy in your authorized disposable workspace. Use the simulator's interactive input tool (often called Poke) to set pins; read the display after propagation settles. Ensure simulation is running or advance propagation as directed by the installed help.
5. Verify all four AND combinations against the truth table in section 3. If any fail, correct the configuration before doing the history experiment.

### 8.3 Required history experiment

For each trial, set the prior values and observe them after settling. Then change only the indicated input, observe after settling and record the result. These are two different histories leading to identical current inputs.

| Trial | A before | B before | Expected prior Y | A final | B final | Expected final Y | Observed prior Y | Observed final Y | Evidence ID |
|---|---|---|---|---|---|---|---|---|---|
| H1 | 0 | 1 | 0 | 1 | 1 | 1 | | | |
| H2 | 1 | 0 | 0 | 1 | 1 | 1 | | | |

Optional extra trial: reach 11 via 00 → 10 → 11, observing after each change. Predict outputs 0, 0, 1 before testing. Do not infer simultaneous changes from two manual clicks. The target conclusion is that both required trials should settle at Y=1 despite different previous inputs. Two observations demonstrate these cases; they do not prove every real hardware implementation or all timing behavior.

### 8.4 Troubleshooting and evidence

If a result differs, do not overwrite the first observation. Save the revision and record expected versus observed, then test one hypothesis at a time. Inspect input values, pin direction, bit widths, gate type, inversion settings, unintended connections and whether propagation has completed. If you see an unknown or error state, label it explicitly (`X` in your notes if unresolved), not as zero. Use the installed documentation to interpret actual simulator symbols. Repeat the original failing case and all required cases after any correction. Record new results under a new revision or test attempt.

For each test, include circuit revision, input history, expected outputs, observed outputs, pass/fail/pending and an evidence reference. Retain the actual saved circuit and a reproducible observation record in the approved workspace. Screenshots alone do not establish every observation or physical timing. Do not create extra curriculum files merely to store these artifacts; use the workspace described in the lab orientation.

## 9. Independent practice and worked solutions

Attempt all questions before reading the solution key. Use fresh reasoning rather than copying the previous trace.

1. Classify these six circuits and explain why: a two-input AND, a half adder, a multiplexer without storage, an edge-triggered DFF, a counter, and our unregistered ALU.
2. For `Y = (A ∧ B) ∨ C`, determine the settled result for `A=1, B=0, C=0` and for `A=1, B=0, C=1`. Does the previous C value matter after settling?
3. Starting with Q=1, trace T values `0, 1, 0, 1` over four rising edges. Give before and after states.
4. Starting with Q=0, T becomes 1 while the clock is low. The clock rises, stays high, falls, then rises again; T stays 1. Give Q after each event in that order.
5. Explain why a plain inverter connected to itself cannot satisfy a settled two-valued Boolean contract.
6. Draw both functional architectures from memory, label the clock port, candidate next-state signal and feedback path, and explain why they differ.
7. If an AND gate temporarily produces a transition-related intermediate output, is it automatically sequential? Explain the observation boundary.
8. Explain how a combinational adder can be reused across many addition events with a separate register, without claiming the adder itself stores the running total.

<details>
<summary>Solution key — open after independent attempt</summary>

1. AND, half adder, multiplexer and our ALU are combinational; DFF and counter are sequential. The first four have a settled function of current inputs, and the latter two retain information (DFF bit or count).
2. `1 ∧ 0 = 0`; OR with 0 gives 0 and OR with 1 gives 1. No previous C value is required for the settled result.
3. Before-state sequence `1,1,0,0`; after-state sequence `1,0,0,1`. Two toggles return to the initial value.
4. After setting T: 0; first rising edge: 1; while high: 1; falling edge: 1; second rising edge: 0.
5. A fixed binary q must equal its opposite, which is impossible for either 0 or 1. This does not predict a specific real analog outcome.
6. Compare your drawing to section 5. The sequential drawing must include storage, a separate clock input and a valid feedback connection from the stored state to the next-state logic.
7. No. A transient is not by itself retained logical state; classify based on the functional contract and observe after settling.
8. Use the stored total as one operand and the new number as another. Compute the next sum combinationally, then capture it at the specified update event. A later topic defines exact widths, overflow and control behavior.

</details>

## 10. Engineering relevance, limitations and trade-offs

A combinational circuit provides a direct functional transformation: suitable for decoding, selection and arithmetic. Its complexity and delay depend on implementation and paths. A sequential circuit enables repeated operations and retention of intermediate values, at the cost of storage, control and timing constraints. Storing intermediate results can allow hardware reuse across multiple operations, but can require additional update cycles. Neither architecture is universally faster or cheaper.

| Discipline | Connection at this stage |
|---|---|
| CPU organization | Arithmetic logic transforms operands; registers store values between instruction-related events. Exact instruction execution is module 04. |
| Computer memory and GPU architecture | Stored bits and arithmetic circuits are foundational components. Real memory technologies and accelerator pipelines have additional behavior. |
| Software engineering | Distinguish a pure function from logic that depends on retained application state. Software execution is not a hardware gate network. |
| Data engineering | Stateless transformations and stateful processing are useful analogies; event ordering and persistence semantics are later engineering concerns. |
| DevOps and SRE | Reproducible tests specify initial conditions, inputs and expected results. Stateful services need additional recovery and lifecycle controls. |
| ML, deep learning and AI infrastructure | Arithmetic computations and stored intermediate values underlie accelerator designs; actual throughput, memory bandwidth and energy cannot be inferred from this toy model. |
| AI engineering | Agent workflow state can affect later decisions, but is implemented through software and storage systems, not necessarily a single hardware register. |

Common mistakes:

| Mistake | Correction |
|---|---|
| All digital circuits need clocks. | Combinational gates do not require a clock for each operation; not all sequential designs are clocked. |
| The clock stores the result. | Storage elements retain the value; the clock identifies update timing in our model. |
| A steady high clock repeatedly updates Q. | Only the specified active transition updates this edge-triggered model. |
| Q_next and Q are always equal. | The candidate can differ until the next active edge. |
| A wire is a register because it holds a voltage briefly. | Physical delay or capacitance is not a specified retained logical state. |
| A truth table gives gate delay. | Functional output and timing are separate specifications. |
| Any feedback is a safe memory element. | Feedback must be engineered and verified; arbitrary loops may not have a valid stable solution. |
| Simulation proves hardware timing and reliability. | Functional simulation is limited by its abstraction and configuration. |
| The initial value must be 0. | Use an explicitly declared or verified initial state. |

## 11. Independent mastery and completion gate

Do not look at the answer key until you have completed the tasks independently. Use the prior learning-notes and evidence rules. The gate requires all six classifications correct with explanation, and a fresh four-edge trace from both initial state values. The AND experiment and diagrams remain required practice; an unavailable simulator is a pending practical item, not a pass.

### 11.1 Six circuit classifications (fresh order)

| Circuit and declared boundary | Classification and explanation (learner) |
|---|---|
| Two-input XOR gate | |
| Counter with stored count | |
| Two-to-one MUX with no storage | |
| One-bit edge-triggered DFF | |
| Half adder with only sum and carry outputs | |
| Four-operation ALU without registered outputs | |

### 11.2 Fresh trace

Use `T = 0, 1, 1, 0` at four rising edges. Perform the entire trace twice, starting from Q=0 and Q=1 respectively. Record each before/after state. All rows must be independently correct for both starts.

| Edge | T | Q before (start 0) | Q after (start 0) | Q before (start 1) | Q after (start 1) |
|---|---|---|---|---|---|
| 1 | 0 | | | | |
| 2 | 1 | | | | |
| 3 | 1 | | | | |
| 4 | 0 | | | | |

<details>
<summary>Mastery key — open only after independent attempt</summary>

Classifications in order: combinational (XOR function), sequential (stored count), combinational (current selection/data), sequential (stored bit), combinational (current operands), combinational (current operands and operation).

| Edge | T | Q before (start 0) | Q after (start 0) | Q before (start 1) | Q after (start 1) |
|---|---|---|---|---|---|
| 1 | 0 | 0 | 0 | 1 | 1 |
| 2 | 1 | 0 | 1 | 1 | 0 |
| 3 | 1 | 1 | 0 | 0 | 1 |
| 4 | 0 | 0 | 0 | 1 | 1 |

Two toggles return each state to its initial value. All intermediate results must still be correct.

</details>

### 11.3 Record and remediation

| Requirement | Score 0/1/2 or pending | Evidence / remediation |
|---|---|---|
| Six classifications with justification | | |
| Four-edge trace from Q=0, all rows correct | | |
| Four-edge trace from Q=1, all rows correct | | |
| Both architectures drawn and explained | | |
| AND experiment: actual settled observations from both histories | | |
| Explain timing/state distinction and safe feedback boundary | | |
| Safety veto cleared | | |
| Evidence-integrity veto cleared | | |

The scores must reflect actual independent work; no averaging away a failed requirement. Safety and evidence integrity are separate vetoes, not compensable points. If a conceptual item fails, restudy that section, solve a different input sequence or classification set, and record the new attempt rather than erasing the old one. If simulation is pending, record the blocker and resolve it before claiming practical completion. If a tool produces a mismatch, follow section 8.4 and retest. Save your L05 entry with assumptions, diagrams, manual derivations, observations, discrepancies and next actions. The later topic 09 toggle implementation is a revisit, not a current claim of completed DFF simulation.

## 12. Summary and next topic

Combinational logic maps current valid inputs to settled outputs. Sequential systems retain state and use it to determine later behavior. In our rising-edge toggle model, `Q_next = Q ⊕ T`; T=0 holds the state and T=1 toggles it at the active edge. A feedback path through a specified storage element is different from an uncontrolled combinational loop. Functional correctness, physical timing, and simulation evidence are distinct.

The next file is [06-multiplexers-decoders-and-encoders.md](06-multiplexers-decoders-and-encoders.md), covering routing and selection with combinational circuits. You will revisit storage in topic 09, timing in topic 10, and counter/FSM behavior in topic 11. Proceed only after satisfying the applicable current mastery gate.
