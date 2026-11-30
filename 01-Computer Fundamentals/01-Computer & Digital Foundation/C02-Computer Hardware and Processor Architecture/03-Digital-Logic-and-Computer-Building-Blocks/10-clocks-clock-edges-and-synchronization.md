# 10 — Clocks, Clock Edges and Synchronization

**Module:** `03-Digital-Logic-and-Computer-Building-Blocks`  
**Level:** Stage 0 — beginner | **Version:** 1.0  
**File:** `10-clocks-clock-edges-and-synchronization.md`

## 1. Why timing matters

A circuit that computes the right answer eventually is not necessarily a circuit that can reliably store that answer. In topic 08 you constructed an ALU whose outputs depend on its operands and operation selector. In topic 09 you used a register to remember a result. Now imagine connecting the ALU output to that register. If the register samples while the ALU is still computing, which value will it store? A correct Boolean expression alone cannot answer that question.

A clock coordinates the moments at which storage elements capture new information. The surrounding timing contract determines when their inputs must be stable and when their outputs may be used. This lesson explains both the ideal edge-based model used in the module's simulator and the physical timing constraints that motivate that model.

The central engineering principle is **functional correctness and timing correctness are separate requirements**. A truth table specifies what a circuit computes; a timing contract specifies when that result can be relied upon. The project will use a manually controlled shared clock and stable data/control inputs. You are not designing an actual clock distribution network or certifying a processor's operating frequency.

## 2. Prerequisites, outcomes and scope

Read topic 01 (physical signals and digital abstraction), topic 05 (combinational versus sequential behavior), and topic 09 (storage elements). Recall that a rising-edge DFF captures a data bit at a low-to-high clock transition and otherwise holds its state, provided there is no active asynchronous override. Review the synchronous reset and enable selection used by the four-bit register. Topic 08 provides an example of a combinational computation between registers.

Before proceeding, answer these questions without the answer key:

1. Does an AND gate need a clock to compute its truth function?
2. Can a stable high clock level repeatedly update a positive-edge DFF?
3. If `RST=1` is applied to the explicit synchronous-reset register while its clock remains low, must Q immediately become zero?
4. Is a logic 1 literally one fixed voltage for every circuit technology?

Answers: (1) No. (2) No. (3) No; the next rising edge captures zero, assuming valid timing. (4) No; logic levels denote specified voltage ranges and depend on the device. Remediate any gap before using the practical procedure.

| Depth | Learning outcome |
|---|---|
| M | Identify low/high levels, rising/falling transitions, period, frequency and duty cycle. |
| M | Convert between seconds, nanoseconds, hertz, megahertz and gigahertz using consistent units. |
| M | Trace ideal positive-edge DFF captures and holds, including data changes between edges. |
| M | Calculate simplified setup and hold constraints and explain the stable-input discipline. |
| I | Explain clock-to-Q delay, variation, asynchronous inputs, metastability and the purpose and limitations of a two-stage synchronizer. |
| D | Detailed static timing analysis, clock distribution, CDC verification, specialist synchronization protocols and physical timing closure. |

M means demonstrate independently with explanation now; I means understand the purpose and limitations now; D means revisit in the later hardware/infrastructure specialist work. No physical electronics, HDL, programming or paid infrastructure is required. The optional simulator features are not prerequisites for the manual event trace.

## 3. Clock signal fundamentals

### 3.1 Clock level versus clock edge

A clock is a repeating electrical signal used as a timing reference. In the ideal positive-logic digital model its value alternates between 0 and 1. A rising edge is the transition `0→1`. A falling edge is `1→0`. A steady 0 or 1 is a level, not an edge. Manually toggling a clock input is useful for testing the same state-event rules even when the toggles are not periodic.

```text
             rising       falling      rising       falling
                |            |            |            |
CLK high        +------------+            +------------+
                |            |            |            |
CLK low  -------+            +------------+            +----> time
                |<--------- period ------>|
                |<-- high -->|<--- low --->|
```

Functional waveform, not an electrical schematic and not to scale. Horizontal segments show stable levels; vertical segments represent idealized transitions. Real transitions have nonzero rise and fall times. The period is measured between equivalent points on successive cycles, e.g. rising edge to rising edge, not between a rising and falling edge.

| Clock before | Clock after | Event | Positive-edge DFF behavior |
|---|---|---|---|
| 0 | 0 | No edge, low | Hold |
| 0 | 1 | Rising edge | Capture D |
| 1 | 0 | Falling edge | Hold |
| 1 | 1 | No edge, high | Hold |

A falling-edge-triggered component uses a different active transition. A level-sensitive latch instead can be transparent throughout its active level. The name of a clock pin alone does not establish which behavior is implemented: check the component's trigger configuration. A clock is not a data value or an instruction; its repeated edges only provide update opportunities. A register whose enable is inactive may capture its own old value on each active edge and therefore appear unchanged.

### 3.2 Period, frequency and duty cycle

- `T` is the period, measured in seconds or submultiples of a second.
- `f` is the frequency, the number of complete cycles per second, in hertz (Hz).
- `tHIGH` and `tLOW` are the durations spent at the two levels in one ideal cycle.
- Duty cycle is the fraction of one period spent high, often expressed as a percentage.

For a periodic clock with positive period:

```text
T = tHIGH + tLOW
f = 1/T
T = 1/f
Duty cycle (%) = 100 × tHIGH/T
```

Units must agree. Hertz is inverse seconds. If T is expressed in seconds, its reciprocal is in Hz. If T is expressed in nanoseconds, the following shortcuts are useful, but derive them rather than memorizing disconnected numbers:

```text
1 ns = 10^-9 s
1 µs = 10^-6 s
1 MHz = 10^6 Hz
1 GHz = 10^9 Hz
f_MHz = 1000/T_ns
T_ns = 1000/f_MHz
f_GHz = 1/T_ns
```

The shortcuts apply only when the subscripts' units are used. In particular, `1/10 ns` is not 0.1 Hz. A frequency of 100 MHz describes 100 million complete cycles each second, not automatically 100 million instructions per second. Instruction throughput is owned by the processor architecture module (module 04); applications also depend on memory, parallelism and workloads.

### 3.3 Worked conversions

**Example A — period to frequency.** T = 10 ns = `10 × 10^-9 s = 10^-8 s`. Then `f = 1/(10^-8 s) = 10^8 Hz = 100 MHz`. In each ideal 50% duty cycle, high and low each last 5 ns.

**Example B — frequency to period.** f = 250 MHz = `250 × 10^6 Hz`. Thus `T = 1/(250 × 10^6) s = 4 × 10^-9 s = 4 ns`. This is the time between successive rising edges. A 50% high phase lasts 2 ns; a 25% high phase lasts 1 ns. Both clocks have the same 250 MHz frequency.

**Example C — asymmetric waveform.** Let high time = 3 ns and low time = 9 ns. T = 12 ns. Duty cycle = `3/12 × 100 = 25%`. Frequency = `1000/12 ≈ 83.333 MHz`. The falling edge occurs 3 ns after each rising edge, not halfway through the period. A 50% duty cycle is a common teaching choice, not a universal requirement. Real devices can specify minimum high and low pulse widths; frequency alone does not establish compliance.

| Period (ns) | Frequency (MHz) | Frequency (GHz) |
|---:|---:|---:|
| 1 | 1000 | 1 |
| 2 | 500 | 0.5 |
| 4 | 250 | 0.25 |
| 5 | 200 | 0.2 |
| 10 | 100 | 0.1 |
| 12.5 | 80 | 0.08 |
| 20 | 50 | 0.05 |

At 100 MHz with 40% duty cycle, the period is 10 ns, high time = 4 ns, low time = 6 ns. Over 3 complete cycles, 30 ns elapse. Counting edges in a finite observation interval requires knowing the starting phase and whether endpoints are included; three complete rising-to-rising periods span four rising-edge instants if both boundary edges are counted.

## 4. Ideal sequential behavior and event tracing

### 4.1 The capture rule

Consider one DFF with data input `D`, clock input `CLK`, stored output `Q` and inactive asynchronous controls. All signals are one bit. The module uses rising-edge capture. With known valid binary input, after the circuit has settled:

```text
if CLK_before = 0 and CLK_after = 1:
    Q_after = D_at_capture
otherwise:
    Q_after = Q_before
```

This is a behavioral rule, not code you must implement. It assumes D was stable around capture, the device is powered and operating normally, and any native reset/preset is inactive. The actual storage element has a clock-to-output delay; the ideal model records a stable observation after the event. It is not a claim that all signals change instantaneously.

The distinction between `Q_before` and `Q_after` is essential. At an active edge a storage element samples its input as prepared by the previous state and the current valid inputs. After its output changes, downstream combinational logic may recalculate. The recalculated candidate is not captured again simply because the clock remains high.

### 4.2 Original worked timing trace

Start Q=0, CLK=0 and D=0. These are given initial conditions, not assumed power-on guarantees. Each row is a settled observation; D is stable around capture. The table below is the required baseline.

| Event | Clock before→after | D | Q after |
|---|---|---|---|
| initial | 0→0 | 0 | 0 (given) |
| set D | 0→0 | 1 | 0 |
| capture | 0→1 | 1 | 1 |
| change D | 1→1 | 0 | 1 |
| falling | 1→0 | 0 | 1 |
| capture | 0→1 | 0 | 0 |

```text
sample index   0   1   2   3   4   5
CLK            0   0   1   1   0   1
                       ↑           ↑
D              0   1   1   0   0   0
Q              0   0   1   1   1   0
```

The sample indices are ordered event observations, not equally spaced nanosecond measurements. The arrows mark the two rising-edge events (indices 2 and 5). The discrete waveform intentionally omits clock-to-Q delay. In real hardware Q is not guaranteed to change at the exact edge. `—`, if used in a handwritten trace, means no transition; it does not mean unknown. Use `X` or the simulator's documented unknown/error indication for unresolved values.

Reason through the rows: at sample 1 D changes without an active edge, so Q stays 0. At sample 2 the rising edge captures 1. At sample 3 D becomes 0, but Q stays 1 because CLK remains high. Sample 4 is a falling edge, so Q still holds. At sample 5 D=0 is finally captured. There are two active capture events, not five.

### 4.3 Transfer to the register from topic 09

The four-bit register implements synchronous reset RST and enable E as data-path selections before its rising-edge storage. On each rising edge, reset wins over load, then hold is selected if E=0. Without a rising edge the entire word is retained. Assume Q begins `0010` and CLK=0. Example predictions (not measurements):

| Event | CLK before→after | RST | E | IN | Q after |
|---|---|---|---|---|---|
| Prepare load | 0→0 | 0 | 1 | 1100 | 0010 |
| Capture load | 0→1 | 0 | 1 | 1100 | 1100 |
| Change data | 1→1 | 0 | 1 | 0001 | 1100 |
| Fall | 1→0 | 0 | 1 | 0001 | 1100 |
| Prepare hold | 0→0 | 0 | 0 | 0001 | 1100 |
| Capture hold | 0→1 | 0 | 0 | 0001 | 1100 |
| Fall | 1→0 | 0 | 0 | 0001 | 1100 |
| Prepare reset and load | 0→0 | 1 | 1 | 1111 | 1100 |
| Capture reset | 0→1 | 1 | 1 | 1111 | 0000 |
| Deassert reset | 1→1 | 0 | 1 | 1111 | 0000 |

Here RST and E are active-high. The reset MUX selects zero when RST=1. The DFFs capture that selected input together in the ideal model. Do not use a native asynchronous clear to reproduce this trace: it can change Q before the rising edge and violate the contract. Do not gate the clock with an ordinary AND gate to create enable; keep the shared clock and select the data path as in topic 09. Real clock gating uses specialized design practices, deferred here.

## 5. Why real circuits take time

A physical gate uses transistor networks whose currents charge or discharge capacitances at internal nodes and on wires. Loading, supply conditions, temperature and device characteristics affect the time required for a signal to reach a valid output range. The digital abstraction hides detailed voltages while giving us a timing contract.

### 5.1 Propagation and contamination delays

For the introductory bounded-delay model, `tlogic_max` describes a conservative upper bound on a combinational path's settling time after its inputs are valid and stable. `tlogic_min` is a lower bound on how soon a previously stable value can first be disturbed by a relevant input transition. This lower-bound concept is also called contamination delay. A particular output may change before the maximum bound, or may not need to change at all. It is wrong to assume its earliest change occurs exactly at its maximum propagation delay.

Consider two stages, each with hypothetical delay bounds:

| Stage | Minimum delay (ns) | Maximum delay (ns) |
|---|---:|---:|
| Stage A | 0.3 | 2 |
| Stage B | 0.2 | 3 |
| Serial path bound | 0.5 | 5 |

In a simple serial path, using these bounds, the earliest disturbance is bounded below by 0.5 ns, and the result is guaranteed valid by 5 ns after a valid stable input, under the model's assumptions. Other parallel paths must be considered separately. For example, if another path has max delay 7 ns and min delay 0.1 ns, use the largest max and smallest min when checking the respective worst cases. The longest and shortest paths need not be the same path. Actual timing analysis also considers path feasibility, routing, transitions and operating conditions.

A transient glitch can occur when separate signals arrive at different times. A combinational circuit still has no intended stored state merely because its output temporarily glitches. An ideal truth table cannot describe that transient timing. Likewise the fact that an ideal simulator settles to the correct value does not provide real gate delays in nanoseconds.

### 5.2 Four timing quantities for a receiving storage element

| Quantity | Meaning in this lesson | Why it matters |
|---|---|---|
| `tsetup` | Required stable-data interval before the capture edge | Receiver needs the intended value ready before sampling. |
| `thold` | Required stable-data interval after the capture edge | Receiver needs that same value to remain valid long enough to complete capture. |
| `tCQ_max` | Upper bound on clock-to-Q settling time of a launching register | Determines latest arrival of new data downstream. |
| `tCQ_min` | Lower bound on clock-to-Q disturbance of the launching register's old output | Determines earliest possible arrival of a change downstream. |

The first two describe a requirement on a receiver's input. The last two describe output timing of a source register, measured relative to its active edge. Clock-to-Q is not the clock period and is not setup time. In this beginner model all example intervals are nonnegative. Actual library timing definitions can be more nuanced; use the applicable device specification in specialist work.

```text
                        active edge
                            |
Time -----------------------+--------------------------->
                  |<setup-->|<--hold>|
D valid/stable ===+=========+========+=== (same value throughout)
CLK low  ___________________|------------------- high
                            |
Q old  =====================|-- uncertain window --|=== Q new
                            |<----- tCQ_max ------->|
```

Functional illustration, not to scale. The uncertain window shown is a conservative representation, not a claim that Q is invalid for the entire interval. The old Q remains guaranteed for at least its minimum clock-to-Q bound after the edge if it was previously valid; the new Q is guaranteed by the maximum bound when requirements are satisfied. If the new and old values are equal, Q may simply stay valid. The required stable window for D surrounds the active edge; it is not the whole high phase.

Example: at a capture edge at time 20 ns, `tsetup=2 ns`, `thold=1 ns`. D must be stable and valid throughout 18–21 ns in the simplified model. If `tCQ_max=3 ns` and requirements are satisfied, Q is guaranteed settled by 23 ns. D changing at 19.5 ns violates the setup requirement; changing at 20.5 ns violates hold. Neither violation predicts a particular wrong binary output. A simulator reporting the intended value anyway cannot establish hardware reliability.

## 6. Simplified single-clock setup and hold analysis

### 6.1 A register-to-register path

A synchronous system separates state storage from combinational computation. Consider two positive-edge registers driven by one ideal clock, with a combinational path between them.

```text
                Q_launch           D_receive
[REG launch] ------------> [logic] -----------> [REG receive]
      ^                                             ^
      |                                             |
      +------------------- CLK ---------------------+
```

The diagram is a functional interface, not a physical routing drawing. Both registers receive the same rising edge in this simplified zero-skew, zero-jitter model. At the launch edge, the source starts producing its new output. The receiver samples the old intended data at that same edge; at the next rising edge it samples the new result, provided it meets timing. There must be no uncontrolled combinational loop.

Assumptions for every calculation below: one shared ideal clock; one full period between launch and intended next capture; no clock skew or jitter; valid input signals; specified max/min bounds include wiring as appropriate; no other timing exceptions; stable asynchronous controls. A period calculated from this toy path is not a certified system frequency.

### 6.2 Setup: latest arrival before the next edge

Let the launch edge be at time 0. The source output becomes valid by `tCQ_max`. The logic output becomes valid by `tCQ_max + tlogic_max`. The receiving register needs that result stable `tsetup` before the next rising edge at time T. Therefore:

```text
tCQ_max + tlogic_max ≤ T - tsetup
T ≥ tCQ_max + tlogic_max + tsetup
Required period = tCQ_max + tlogic_max + tsetup
Setup slack = T - Required period
```

Nonnegative slack satisfies this simplified constraint; negative slack means the stated requirement is not met. Zero slack has no spare margin in this model. The calculated minimum period yields a theoretical upper bound on frequency from setup alone, not a guarantee that other constraints pass.

**Roadmap example.** `tCQ_max=2 ns`, `tlogic_max=5 ns`, `tsetup=1 ns`. Required period = `2+5+1=8 ns`. At T=10 ns, setup slack = `10-8=2 ns` (passes). At T=6 ns, slack = `6-8=-2 ns` (fails). Setup-only frequency limit = `1000/8=125 MHz`. A longer period gives the signal more time to settle before the next capture.

```text
Launch edge                                    Next capture edge
    |                                                   |
    0 -------- 2 ----------------- 7 ---------- 9 ----- 10 ns
       CQ max        logic max          slack     setup
        2 ns            5 ns            2 ns      1 ns
```

The numeric endpoints, rather than visual spacing, define the intervals. Data valid by 7 ns; must be ready by 9 ns. The remaining 1 ns is setup time. When the period is 6 ns, data would need to be ready by 5 ns, but its latest allowed arrival is 7 ns.

### 6.3 Hold: earliest disturbance after the same edge

Immediately after the launch/capture edge, the receiving register still needs the old intended value stable for `thold`. The first possible change from the source is bounded by `tCQ_min`; the earliest possible disturbance through the logic is then bounded by `tCQ_min + tlogic_min`. The simplified check is:

```text
tCQ_min + tlogic_min ≥ thold
Hold slack = tCQ_min + tlogic_min - thold
```

**Roadmap example.** `tCQ_min=0.3 ns`, `tlogic_min=0.2 ns`, `thold=0.7 ns`. The earliest arrival bound is `0.3+0.2=0.5 ns`. Hold slack is `0.5-0.7=-0.2 ns`: the hold requirement fails by 0.2 ns. A fast new value could disturb the input before the old value's required stable interval ends.

Notice T does not appear in this equation. Increasing the time until the next edge does not postpone a new value launched by the current edge, under these assumptions. Therefore reducing the clock frequency alone does not repair this hold violation. Physical repairs may involve qualified changes to path delay, cell selection or clock arrival; such fixes must be rechecked for setup and other constraints. Do not add arbitrary delays to the simulator and claim a hardware fix.

### 6.4 Compare independent decisions

| Case | T (ns) | CQ max | Logic max | Setup | CQ min | Logic min | Hold | Setup slack | Hold slack |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| A | 10 | 2 | 5 | 1 | 0.3 | 0.2 | 0.7 | 2 | -0.2 |
| B | 6 | 2 | 5 | 1 | 0.3 | 0.2 | 0.7 | -2 | -0.2 |
| C | 8 | 1 | 6 | 2 | 0.5 | 0.6 | 0.7 | -1 | 0.4 |
| D | 10 | 1 | 6 | 2 | 0.5 | 0.6 | 0.7 | 1 | 0.4 |
| E | 8 | 2 | 5 | 1 | 0.4 | 0.3 | 0.7 | 0 | 0 |

All quantities in the table are hypothetical nanoseconds. A passes setup but fails hold; B fails both; C fails setup but passes hold; D passes both; E just meets both ideal inequalities. Do not report E as robust real hardware merely because both slacks are zero. Clock skew (difference in arrival time of the nominally same clock edge), jitter (variation in edge timing), voltage, temperature, process variability and margin are relevant in actual timing analysis. Other paths and device conditions must also be checked. That deeper static timing analysis is deferred.

## 7. Synchronization and metastability (introductory)

### 7.1 Why asynchronous inputs are different

A clock domain is a collection of storage elements whose timing is coordinated by a clock with a defined timing relationship. Two independent clocks can have the same nominal frequency without a fixed edge relationship. An external signal from a button, sensor or independent clock domain may change at any moment relative to a receiving clock. Such a signal is asynchronous to that receiver. In lesson 09 you intentionally prepared each input before toggling CLK; an uncontrolled external signal cannot promise that behavior.

The receiver may see a valid 0 or 1 well before the capture edge, or the input may change within the required setup/hold window. In the latter situation the ordinary timing guarantee no longer applies. Simply increasing the receiving clock period does not guarantee that an arbitrary external transition never falls close to an edge.

### 7.2 Metastability is a physical phenomenon

A bistable storage circuit has two stable logical states. Under certain timing conditions, its internal analog voltages may temporarily remain near an unstable equilibrium instead of quickly resolving to either stable state. This is metastability. The time to resolve is not deterministically bounded by a fixed finite interval in the ideal theoretical treatment. A setup/hold violation creates a risk; it does not mean the circuit always becomes metastable or always captures the wrong value. The final state can depend on the physical conditions of that particular event.

A downstream consumer may sample before the first storage element has resolved, potentially producing inconsistent or unreliable behavior. This is why the functional assumption that a DFF captures a valid value on an edge requires a timing discipline. An unknown symbol `X` in a digital simulator is a model-level indication of unresolved or invalid information, not a measurement of analog metastability. Do not deliberately create a physical timing violation for this lesson.

### 7.3 Two-flip-flop synchronizer intuition

For a suitable single-bit level signal that remains asserted long enough to be sampled, a common pattern uses two positive-edge DFFs clocked by the destination clock. The first stage samples the asynchronous input; its output feeds only the second stage for this simple pattern. The second stage samples on the next rising edge, allowing the first stage additional resolution time. Downstream destination-domain logic uses the second output, not the potentially unsettled first one.

```text
Source / external domain       Destination clock domain

async level U -------> D [FF1] Q1 -------> D [FF2] Q2 ----> consumer
                          ^                    ^
                          |                    |
                          +------ CLK_dst -----+
```

This is a conceptual functional diagram, not a complete production CDC circuit. Assume valid power, appropriate initialization, no active asynchronous overrides, and a suitable implementation. The pattern lowers the probability of unresolved metastability reaching downstream logic; it never guarantees probability zero. The actual resolution time available is less than a whole period once timing overhead is included. Real synchronizer design depends on device properties, event rate, clock frequency, placement and reliability objectives. Do not calculate a production failure rate from this lesson's hypothetical examples.

Ideal event example: initialize Q1=Q2=0. Let U become 1 sufficiently before the first rising edge and remain stable. Both stages capture their own pre-edge inputs. This example intentionally has no metastability.

| Destination edge | U stable | Q1 before | Q2 before | Q1 after | Q2 after |
|---|---|---|---|---|---|
| 1 | 1 | 0 | 0 | 1 | 0 |
| 2 | 1 | 1 | 0 | 1 | 1 |
| 3 | 0 | 1 | 1 | 0 | 1 |
| 4 | 0 | 0 | 1 | 0 | 0 |

For edge 3 assume U has returned to 0 sufficiently before capture. Notice Q2 captures the OLD Q1 at each edge, not Q1's newly updated value. This demonstrates functional latency through two storage stages. An asynchronous transition's exact latency from its arrival time is phase-dependent; possible resolution delay adds uncertainty. Do not claim that every external change appears exactly two full periods later.

### 7.4 What this pattern does not solve

| Situation | Why the simple two-stage level synchronizer is insufficient |
|---|---|
| Narrow pulse entirely between destination sampling edges | It can be missed by both stages. |
| Arbitrary multi-bit word changing across domains | Separately synchronized bits may arrive in different cycles and form a mixed word. |
| Mechanical button bouncing | Synchronization does not by itself remove repeated transitions. |
| Reset release or special clock-control signal | Additional reset/clock-domain requirements can apply. |
| Requirement for zero failure probability | Finite resolution time cannot supply that absolute guarantee. |

A handshake coordinates when data is sent and accepted; an asynchronous FIFO buffers data across clock domains; pulse-transfer protocols preserve events when used under their own constraints. Recognize these as later specialist approaches, not implementation requirements today. CDC means clock-domain crossing. It is distinct from software thread synchronization, although both require explicit coordination contracts.

## 8. Guided practical work — one-bit clock-event trace

### 8.1 Environment and safety

Use the approved local graphical simulator described in `Labs/README.md` (Logisim-evolution is the recommended option). No physical hardware or programming is required. Work in a disposable local folder. Save a new circuit revision rather than overwriting earlier evidence. Record tool name, exact installed version, circuit filename/revision and date in `learning-notes.md`. Never put personal identifiers into screenshots or logs.

Use one-bit input pins for CLK and D, one positive-edge DFF, and a one-bit Q probe/output pin. The recommended clock source for this experiment is a manually changed input pin rather than a free-running clock component. Stop automatic clock ticks; keep combinational propagation enabled. If using a clock component instead, configure and verify the high/low durations and inspect its level on every manual action. A tick is a simulator scheduling unit; depending on the tool and configuration it may advance only part of a cycle or may not change the clock level. Do not count actions as rising edges without observing the actual transition. Menus and component names differ by release; consult installed help for precise behavior.

### 8.2 Wiring and preflight

```text
D (1-bit input) -----> D  [positive-edge DFF] Q -----> Q probe
CLK (1-bit input) ---> CLK
                         async set/reset: inactive
```

- Set the trigger property to rising edge explicitly. Verify one-bit widths and the actual labeled clock/data ports; a triangle often marks the edge-triggered clock input.
- If the storage component has asynchronous set or clear/reset ports, connect their documented inactive values. For the standard active-high controls, this is logic 0. If it has native enable, configure or drive it active. Do not rely on floating pins.
- Connect only one driver to each net. Q is an output, not an input to drive. Avoid wiring Q and its complement together. Inspect every connection for unintended junctions.
- Initialize Q=0 by preparing D=0 and creating a deliberate rising edge, then lowering CLK. Observe Q=0 and CLK=0 after settling. Record this initialization separately from the six-row baseline. If initialization fails, stop and troubleshoot instead of assuming zero.

### 8.3 Predict first, then execute

Reproduce Section 4.2 without switching D and CLK in the same manual action. Wait for the simulated combinational values and outputs to settle before proceeding. For each capture, set D in advance and leave it unchanged until after the observation. This is qualitative stable-input discipline, not a measurement of real setup time. Complete the table below during the actual run. Expected values are supplied predictions; observed cells must be filled by you.

| Test ID | Action | CLK before→after | D | Expected Q after | Observed Q after | Evidence ref |
|---|---|---|---|---|---|---|
| T10-00 | Initialized state | 0→0 | 0 | 0 | — | — |
| T10-01 | Set D high | 0→0 | 1 | 0 | — | — |
| T10-02 | Raise CLK | 0→1 | 1 | 1 | — | — |
| T10-03 | Set D low | 1→1 | 0 | 1 | — | — |
| T10-04 | Lower CLK | 1→0 | 0 | 1 | — | — |
| T10-05 | Raise CLK | 0→1 | 0 | 0 | — | — |

Here an em dash in the **observed** or **evidence** column is an unfilled placeholder, not a logic value. Preserve any actual unknown/error indication exactly. Do not replace it with a predicted value. A screenshot of only the final Q cannot establish that the preceding state remained unchanged. Record all events, including falling edges and changes while CLK is held low or high. A handwritten trace is sufficient if it records actual observations; optional chronogram/logging may be used if supported by the installed version. Its time scale is simulator time, not calibrated physical nanoseconds.

### 8.4 Independent variation and register connection

Start with a new initialized state Q=1 and CLK=0, D=1. Predict this sequence on paper before executing it: set D=0 while low; raise clock; set D=1 while high; lower clock; set D=0 while low; raise clock. The expected Q values after these six events are `1,0,0,0,0,0`. Verify against live observations. Explain why the brief D=1 interval did not get captured. Save a separate revision or label this run separately so the guided trace is not mistaken for independent work.

Reopen your topic 09 register circuit and inspect its explicit reset MUX and enable MUX. With nonzero stored Q, set RST=1 without creating a rising edge: Q must hold. Then raise CLK while RST=1; Q becomes zero. Deassert RST without changing CLK: Q stays zero. This transfer check reinforces that reset changes the prepared candidate input, not the stored output until capture. The full register testing matrix belongs to topic 09 and the project acceptance criteria; this check does not replace either.

If a GUI simulator cannot run, complete all paper predictions and log the tool blocker. Mark actual observation and practical mastery pending; paper-only work does not satisfy required live evidence. Do not use software-generated reference predictions as if they were observed GUI results.

## 9. Troubleshooting and engineering evidence

| Symptom | Possible cause | Diagnostic action |
|---|---|---|
| Q follows D throughout high clock | Level-sensitive trigger or latch instead of rising-edge DFF | Verify component/trigger; repeat high-phase data change with clock held high. |
| Q changes on falling edge | Wrong trigger polarity or inverted CLK | Observe clock at actual component port; set rising edge; repeat both edges. |
| Q never captures | Clock not connected, enable inactive, override asserted or simulator paused | Inspect labeled ports, control levels, one-bit widths and propagation setting. |
| Q clears when RST changes without an edge in REG4 | Native asynchronous reset used instead of explicit data MUX | Disconnect active override safely in disposable circuit, tie it inactive, restore synchronous data MUX and retest. |
| Unexpected extra captures | Automatic ticking enabled or manual control advanced a full cycle | Disable auto-ticks; inspect clock before/after each action; use manual pin. |
| Q unknown or error | Uninitialized storage, invalid driver or miswired connection | Initialize deliberately; trace D and CLK, eliminate conflicting drivers, retain actual unknown in evidence. |
| Chronogram time seems unlike hand calculations | Simulator schedule/ticks are not physical device delay specifications | Verify event ordering; do not compare simulated ticks directly with hypothetical ns. |

A disciplined debug loop is: predict → observe → isolate the first divergence → state a possible cause → change one thing → repeat the failed test → run earlier passing tests. Record both failed and corrected traces; do not erase original evidence. If a manual clock pin stays high, a changed data pin must not cause another capture. This is a useful minimal regression test whenever storage wiring is changed.

In `learning-notes.md`, create the L10 record. Include the exact assumptions used in your setup/hold calculations, a hand-drawn timing diagram with labeled edge and stable window, manual conversion and slack calculations, actual event table references, independent variation, discrepancies and corrections. Use the roadmap source register IDs R1, R5, R7 and R16 when recording consulted learning sources; record the actual section and access date. Keep the evidence paths and revision identifiers reproducible. No source ID, screenshot or calculation substitutes for a live circuit observation where required.

## 10. Engineering significance and common misconceptions

A processor's registers coordinate the movement of data between computation stages. A memory interface may transfer data according to defined sampling events. Digital accelerator pipelines must respect timing constraints along every relevant path. The next topic will use shared rising edges to update counters and state machines, and topic 12 will use a manually clocked accumulator. In that accumulator the ALU result can change as Q or the operands change; the stored Q changes only on the defined edge under the control contract. Flags are combinational, not separate stored values in this module.

Design trade-offs appear even in the simplified model. A larger combinational operation can increase the longest path and limit the feasible clock rate. Introducing additional register boundaries can shorten individual paths, but increases storage, control complexity and cycle latency. A higher frequency may improve throughput only if the architecture and workload support it; it may also increase power and thermal constraints. None of these statements implies that the module's toy ALU can run at a particular real frequency. Detailed pipelining and processor throughput belong to module 04; physical timing closure belongs to hardware specialization.

Common errors to eliminate:

- Treating half a cycle as a full period; use equivalent edges for period measurement.
- Confusing frequency with number of instructions completed per second.
- Treating every high clock level as a capture event; a rising edge is a transition.
- Using only maximum propagation delay when deciding hold; the earliest disturbance matters.
- Assuming a slower clock fixes every timing problem; the simplified hold constraint has no period term.
- Assuming a setup/hold violation always produces a deterministic wrong bit; the usual guarantee is lost.
- Assuming two synchronizer stages capture every pulse or preserve arbitrary bus coherence.
- Equating a simulator unknown with measured metastability, or a GUI tick with physical ns.

## 11. Practice exercises

Attempt these without the answers. State units and assumptions and show intermediate reasoning. Unless explicitly stated, the numerical values are hypothetical and use the single-clock model in Section 6. Do not open the solution section until you have attempted each problem.

1. Convert a 5 ns period to MHz, then express it in seconds.
2. Convert 80 MHz to ns. At 50% duty cycle, find both phase durations.
3. A clock has high time 2 ns and low time 6 ns. Find period, frequency and duty cycle.
4. Explain the difference between a rising edge, a falling edge and a high clock level. Give a case where a clock edge occurs but a register's output does not change.
5. A DFF begins at Q=0 with CLK=0, D=0. Set D=1; raise clock; set D=0; lower clock; set D=1; raise clock. Trace Q after every action. Explain why Q can stay 1 at a capture.
6. With CQ max 1 ns, logic max 6 ns and setup 2 ns, evaluate T=8 ns. Find minimum period and setup slack, and explain the result.
7. With CQ min 0.4 ns, logic min 0.1 ns and hold 0.8 ns, calculate hold slack. Does changing T from 8 ns to 20 ns fix this inequality?
8. A capture edge is at 40 ns with setup 2 ns and hold 1.5 ns. Identify the required stable window. If D changes at 41 ns, which constraint is violated? What cannot be concluded about Q?
9. Two independent clocks have the same frequency. Explain why this does not guarantee the setup/hold discipline across domains.
10. In a two-stage synchronizer's ideal model, initial Q1=0, Q2=0, and stable U=1 just before a rising edge. Give both outputs after that edge and the next edge if U remains 1.
11. Explain why two independent two-stage synchronizers for two bits do not ensure a coherent two-bit word. Give a possible mixed result when the source changes from `01` to `10`.
12. Your register changes when reset is asserted while CLK is held low. Identify the likely contract mismatch and describe the correction and regression test.

### 11.1 Worked solutions

1. `5 ns = 5 × 10^-9 s`. `1000/5=200 MHz`.
2. `T=1000/80=12.5 ns`. Each phase is `12.5/2=6.25 ns`.
3. `T=2+6=8 ns`; `f=1000/8=125 MHz`; duty cycle = `100×2/8=25%`.
4. Rising is 0→1, falling is 1→0, high is simply level 1. A rising edge with selected D equal to stored Q leaves the output unchanged; an enabled register may load the same word, or a disabled register may select feedback.
5. Q sequence `0,1,1,1,1,1`. At the final rising edge D=1 and old Q=1; a capture need not produce an observable change. D was set separately while the clock was low.
6. Required period = `1+6+2=9 ns`; slack = `8-9=-1 ns`, fails setup. The latest data arrival is 7 ns while the receiver needs it by 6 ns. Setup-only frequency limit ≈111.111 MHz; other constraints remain unchecked.
7. Earliest bound = `0.4+0.1=0.5 ns`; slack = `0.5-0.8=-0.3 ns`. Changing the period does not affect the simplified same-edge hold inequality.
8. Stable window = 38–41.5 ns. A change at 41 ns violates hold. The captured value or physical resolution time is not deterministically specified by this observation alone.
9. Equal nominal rates need not mean aligned edges or stable phase. An arriving transition may occur close to a sampling edge. A verified timing relationship or suitable CDC mechanism is required.
10. After the first edge `(Q1,Q2)=(1,0)`; after the second `(1,1)`. Each stage captures its own pre-edge input, so Q2 first captures old Q1.
11. Bits may be captured/resolved on different cycles; a transition from `01` to `10` could be seen as `00` or `11` during the transfer. Separate level synchronizers do not provide a coherent word protocol.
12. A native asynchronous reset or other override may be active. Check actual control pin wiring and configuration; tie native overrides inactive and select zeros using the explicit RST data MUX. Initialize nonzero Q, assert RST while CLK stays low (Q holds), then raise CLK (Q becomes zero). Deassert reset without an edge and verify no unintended update.

## 12. Independent mastery assessment and completion gate

Use fresh problems, without copying the worked solutions. This assessment requires actual reasoning, not merely choosing a correct final number. Keep evidence and scores in `learning-notes.md`. The following assessment is specific to lesson 10 and does not replace the module/project gates.

**M1 — Three conversions.** Convert (a) 16 ns to MHz; (b) 125 MHz to ns; (c) 0.5 GHz to ns. For (c), if the duty cycle is 40%, calculate the high and low times. State the unit conversion used.

**M2 — Two simplified timing decisions.** With CQ max=1.5 ns, logic max=4 ns, setup=1 ns and T=6 ns, decide setup and calculate slack. Separately with CQ min=0.2 ns, logic min=0.35 ns and hold=0.5 ns, decide hold and calculate slack. Explain which path each inequality constrains and what changing T can and cannot improve.

**M3 — Fresh six-event trace.** Initialize Q=1, CLK=0 and D=1. Predict each observation before using the simulator. Execute these events independently, preserving clock and data stability around each capture. Fill actual values and evidence references separately.

| Event | CLK before→after | D | Your predicted Q | Observed Q | Evidence ref |
|---|---|---|---|---|---|
| 1 Set D low | 0→0 | 0 | — | — | — |
| 2 Raise CLK | 0→1 | 0 | — | — | — |
| 3 Set D high | 1→1 | 1 | — | — | — |
| 4 Lower CLK | 1→0 | 1 | — | — | — |
| 5 Raise CLK | 0→1 | 1 | — | — | — |
| 6 Set D low | 1→1 | 0 | — | — | — |

This trace differs from the Section 8.4 independent variation in the final two events; keep the prediction and actual observations separate. Draw an indexed timing diagram, mark both rising edges, and explain each hold. For a further unseen variation during remediation, begin at Q=0, CLK=0 and invert the data values in these six events; derive the result rather than copying.

**M4 — Synchronization explanation.** Draw a two-stage single-bit level synchronizer with both clock inputs connected to the destination clock. Explain why a setup/hold violation can lead to metastability, why the extra resolution interval reduces risk but does not eliminate it, why narrow pulses can be lost, and why arbitrary buses require coherent transfer mechanisms. Explain why neither a deterministic functional trace nor an X value demonstrates physical metastability testing.

### 12.1 Answer key and evaluation guide

M1: (a) `1000/16=62.5 MHz`; (b) `1000/125=8 ns`; (c) `0.5 GHz=500 MHz`, so `T=2 ns`; high=`0.4×2=0.8 ns`, low=`1.2 ns`.

M2: setup required=`1.5+4+1=6.5 ns`; slack=`6-6.5=-0.5 ns`, fails. Hold earliest bound=`0.2+0.35=0.55 ns`; slack=`0.55-0.5=0.05 ns`, passes in the simplified model. Setup constrains latest data arrival at next edge; hold constrains earliest disturbance after same edge. Increasing T to at least 6.5 ns addresses the stated setup constraint, not other paths or physical margin. T does not enter this hold inequality.

M3: Q after events = `1,0,0,0,1,1`. Rising edges occur at events 2 and 5. All other events hold. For the inverted-data remediation variation with Q initially 0, the trace is `0,1,1,1,0,0`. A correct prediction is not sufficient without actual simulator observations for the practical gate.

M4: the drawing should match the interface and sequencing concepts in Section 7, with no use of Q1 as the normal downstream result. A complete explanation identifies asynchronous transition risk, the additional resolution opportunity, residual nonzero failure probability, possible pulse loss and word incoherence, and the boundary of ideal simulation. Exact transistor physics and quantitative failure rates are not required.

| Criterion | Score (0/1/2, learner entry) | Evidence / correction |
|---|---|---|
| M1 — All three conversions and units | — | — |
| M2 — Both decisions and reasoning | — | — |
| M3 — All six events and actual observations | — | — |
| M4 — Synchronizer mechanism and limitations | — | — |

Score 0 if unable to perform/explain, 1 if dependent on guidance, 2 if independently correct with explanation and required evidence. All four criteria must reach 2; do not average away a gap. Safety and evidence-integrity vetoes also apply. Mark blockers explicitly. If any item is below 2, revisit its section, correct the notes without erasing failed reasoning, and attempt a fresh variation. For M3, an unavailable simulator means practical mastery is pending even if the paper trace is correct.

Completion checklist:

- [ ] I can distinguish levels, edges, period, frequency and duty cycle and perform conversions independently.
- [ ] I can explain the stable-input discipline and clock-to-Q delay without claiming instantaneous physical updates.
- [ ] I can calculate setup and hold slack separately with the stated assumptions.
- [ ] I reproduced the baseline and independent event traces in an approved simulator, recording actual observations and evidence references.
- [ ] I explained why reset/enable alter next state only at the active edge in this module's register contract.
- [ ] I explained synchronizer benefits and limitations without claiming physical metastability measurements.
- [ ] I completed the L10 learning record and independently scored 2 on each criterion, with no unresolved veto.

## 13. Summary and handoff

A periodic clock provides recurring timing references; its rising edges are the capture events in this module. Period and frequency are reciprocals, while duty cycle specifies the high fraction. Ideal event traces record settled logical values, not actual nanosecond measurements. Real devices require stable data around capture and have bounded propagation behavior under specified conditions. Setup checks the available full-cycle time for the latest data arrival; hold checks the earliest same-edge change. Asynchronous signals require appropriate crossing mechanisms, and a two-stage level synchronizer only reduces risk for suitable signals. It does not guarantee pulse capture or multi-bit coherence.

The next topic, `11-counters-and-finite-state-machines.md`, combines stored state, next-state logic and the same rising-edge discipline to implement a two-bit synchronous modulo-4 counter and a small finite-state machine. Bring the ability to distinguish old state, prepared next state and settled post-edge state. Advance only after the lesson mastery gate is satisfied or any unresolved blocker has been explicitly addressed.
