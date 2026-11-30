# 01 — Electric Signals, Voltage and Digital States

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/` (Stage 0)  
**Category:** `C02-Computer Hardware and Processor Architecture/`  
**Module:** `03-Digital-Logic-and-Computer-Building-Blocks/`  
**Level:** Beginner | **Version:** 1.0 | **Lesson record:** L01

## 1. Orientation: how does a computer represent a bit physically?

In Module 02, you learned to use `0` and `1` to represent numbers and other data. But the symbols written on paper do not exist as written digits inside a processor. A physical computer needs a way to distinguish these two abstract values and communicate them between components.

Imagine a circuit that sends a signal to another circuit. Instead of requiring one perfectly exact voltage for each bit, the receiving circuit accepts a range of lower voltages as one state and a range of higher voltages as the other state. This is a digital abstraction: a rule that lets us reason about a complicated physical system using a simpler model.

This lesson explains the relationship between electrical behavior and binary information. It does not require you to construct an electrical circuit or calculate transistor characteristics. The next lesson will explain how transistors can implement elementary digital functions.

### 1.1 Why this matters

A computer has billions of physical components that must exchange information reliably. A physical signal can vary, change over time or be disturbed. Designing a receiver to recognize valid ranges rather than exact voltages makes reliable logical communication possible under specified conditions. Later, you will use these ideas to understand logic gates, adders, registers, processor datapaths and hardware timing.

## 2. Prerequisites and learning objectives

Before starting, review:

- `00-Stage-0-Overview/`: safe local work, learning evidence and mastery rules.
- `01-Computer-Systems-and-Digital-Literacy/`: hardware, CPU, RAM and abstraction layers.
- `02-Number-Systems-and-Digital-Data-Representation/`: bits and basic binary representation, especially topics 01–03.
- Root `README.md`, `learning-notes.md` (L01), `Labs/README.md` and the project acceptance criteria.

You need to be able to compare positive decimal numbers, subtract simple decimal quantities and explain the difference between a bit and the number it may represent. Complete the module readiness requirements before dependent work. No calculus, programming, electronic equipment or paid tools are required.

### 2.1 Quick recall (attempt before checking)

1. How many possible states does one binary bit have?
2. Which is larger: 0.8 or 0.4? By how much?
3. What is the difference between a physical hardware component and an abstract representation of its behavior?
4. What is the difference between a predicted result and an observed result?

**Recall key:** two (`0` and `1`); 0.8 by 0.4; a physical component is a real device whereas an abstraction describes selected properties while hiding other details; a prediction is an expectation whereas an observation is evidence collected from an actual activity. Explain these independently and revisit the owning module if needed.

### 2.2 Outcomes

By the end, you should independently be able to:

- Distinguish electric charge, voltage, current, supply and reference.
- Explain what an electrical signal is and how a digital abstraction represents bits.
- Interpret positive logic, valid low/high ranges and the unspecified interval.
- Distinguish input thresholds from output guarantees and calculate low and high noise margins.
- Draw a voltage-versus-time signal and map valid points into logical states.
- Explain introductory noise, propagation delay and the limitations of digital simulation.
- Record a simple functional simulation honestly, with predictions separate from observations.

**Depth policy:** M = independently explain and apply now; I = introductory recognition and intuition; D = deferred. Threshold classification, signal interpretation and the elementary margin calculations are assessed at mastery level. Broader noise mechanisms and propagation delay are introductory. Detailed electrical circuit analysis, hardware selection, signal integrity and electrical experiments are deferred.

## 3. Electrical foundations (M)

### 3.1 Charge, voltage and current are different concepts

Electric charge is a physical property of matter. Electrons carry negative charge; protons carry positive charge. In electrical devices, the distribution and movement of charge affect how the device behaves. Charge is measured in coulombs (C). You do not need to calculate charge in this module.

**Voltage** is the difference in electric potential between two points, measured in volts (V). Electric potential difference describes a difference in electric potential energy per unit charge. A voltage is always relative to a reference: a statement such as “this signal is at 3.3 V” normally means its potential is 3.3 V higher than the stated circuit reference.

One volt corresponds to one joule of potential-energy difference per coulomb of charge. A joule (J) is a unit of energy. This relationship explains what voltage measures, not how much charge moves.

**Current** describes the rate of flow of electric charge and is measured in amperes (A). One ampere corresponds to one coulomb of charge passing a point per second. Voltage can exist between points without a sustained current flowing through an open path. Current depends on the circuit and its conditions; knowing the voltage or the bit alone does not tell you the current.

A useful, limited analogy is water pressure difference versus water flow rate. A pressure difference resembles voltage, and flow rate resembles current. They describe different quantities. The analogy does not model all electrical behavior and should not be used to decide electrical safety.

| Quantity | Meaning | Unit | Question it answers |
|---|---|---|---|
| Charge | Electrical property | Coulomb (C) | How much charge? |
| Voltage | Electric potential difference | Volt (V) | What potential difference exists between these points? |
| Current | Rate of charge flow | Ampere (A) | How quickly is charge passing? |
| Time | Duration | Second (s) | When or for how long? |

These are definitions, not instructions to measure a physical circuit. Detailed current, resistance, power and energy calculations are outside this lesson.

### 3.2 Supply voltage and ground/reference

An electronic circuit requires an appropriate energy supply to operate. A supply rail is a conductor or network that distributes a supply potential. A reference rail provides the reference against which relevant signal voltages are described. In many single-supply digital circuits the reference is called ground (GND) and is assigned 0 V for analysis. Ground in a circuit is not automatically the same as protective earth, and a ground label does not establish physical safety.

```text
Conceptual supply and signal relationships (not a wiring schematic)

 Positive supply rail (e.g., VDD = 3.3 V relative to GND)
                      |
             [powered digital device] ----> signal output
                      |
 Reference rail (GND = 0 V in this model)
```

The device can produce a signal output whose voltage changes relative to the reference. The signal output is not necessarily exactly equal to either rail. The label VDD is common in MOS-based circuits; VCC is another supply label. Actual devices may use different supply arrangements. Do not infer pin functions or permissible connections from these names.

**Important safety boundary:** the numbers in this document are conceptual or datasheet examples only. Do not probe outlets, power supplies (PSUs), exposed boards, or physical pins; do not open equipment, connect wires to supplies, or conduct electrical experiments. A voltage value alone is insufficient to determine safety.

## 4. Electrical signals and the digital abstraction (M)

### 4.1 What is a signal?

A signal is a physical quantity that conveys information. Here we consider a voltage signal on an electrical connection, described relative to a reference. Its value may change over time. A waveform is a representation of that change: the horizontal axis shows time and the vertical axis shows voltage.

A driver is a circuit that produces the signal; a receiver is a circuit that interprets it. A physical interconnection carries the signal between them. The receiver has specifications that govern which voltages it must recognize.

```text
Information-flow view (functional, not an electrical schematic)

  abstract bit             physical voltage              abstract bit
       b       ---> [driver] ----------------> [receiver] ---> b_received
                              connection
```

The intended result is `b_received = b` after the necessary settling time, when the interface specifications and operating conditions are met. A driver is not necessarily a single component; a receiver is not necessarily a processor.

### 4.2 Analog and digital

An analog representation can use continuously varying values to describe information, such as a sensor voltage representing temperature. A digital representation uses a set of discrete symbols. In this module the set is binary: two symbols, `0` and `1`.

Physical voltages in a digital circuit still vary continuously, including during transitions. The digital abstraction assigns discrete logical meanings to valid voltage ranges. Thus, “digital” describes the way information is represented and processed; it does not mean the underlying electrical signal has no analog behavior.

| Aspect | Analog representation | Binary digital representation |
|---|---|---|
| Information model | Continuously varying quantity | Two abstract states |
| Example | Temperature represented by a varying voltage | One bit conveyed by a valid voltage range |
| Effect of disturbance | May alter the represented value | May leave the bit unchanged if it remains valid |
| Physical implementation | Electrical behavior can vary continuously | Electrical behavior can also vary continuously |

A digital system is not immune to disturbances. Its reliability depends on satisfying its electrical and timing specifications.

### 4.3 Positive logic and logic levels

In **positive logic**, the lower valid signal range represents `0` (LOW), and the higher valid range represents `1` (HIGH). A logic level is a physical signal range representing an abstract logical state. A logic value is the abstract symbol itself.

For this lesson we assume positive logic. Other encoding conventions exist, so the mapping must be stated. LOW does not mean no current, and HIGH does not mean one ampere or one volt. A bit value is dimensionless.

## 5. Input voltage thresholds (M)

A receiving circuit must correctly recognize valid low and high inputs when operated within its specified conditions. Two parameters describe the boundaries of these valid ranges:

| Symbol | Meaning |
|---|---|
| `V_IL(max)` | Maximum input voltage guaranteed to be interpreted as LOW |
| `V_IH(min)` | Minimum input voltage guaranteed to be interpreted as HIGH |

The subscript `I` means input, `L` low, `H` high; `max` means maximum and `min` means minimum. Both quantities are voltages. In the following illustrative model, all input values must lie inside the stated allowable input range. Values outside that range are outside the model, not automatically valid low or high.

### 5.1 Worked example — the roadmap's hypothetical 3.3 V receiver

Assume a 3.3 V supply, a permitted illustrative input range of 0–3.3 V, `V_IL(max) = 0.8 V` and `V_IH(min) = 2.0 V`. These are not specifications for an actual component.

```text
Hypothetical input interpretation
0 V ---- 0.8 V ............ 2.0 V ---- 3.3 V
  valid LOW    no guarantee    valid HIGH
      0             ?               1
```

The diagram is a voltage-axis illustration, not a time waveform. Its boundaries are included in the respective valid regions. The dots indicate the open interval between the two thresholds, not a third stable logic value.

For an input voltage `V_in` within the illustrative 0–3.3 V range:

- `0 ≤ V_in ≤ 0.8 V`: LOW, interpreted as `0`.
- `0.8 V < V_in < 2.0 V`: no guaranteed binary interpretation.
- `2.0 V ≤ V_in ≤ 3.3 V`: HIGH, interpreted as `1`.

Here `≤` means less than or equal to; `<` means strictly less than. Classify a value by comparing it with the specified endpoints, not by rounding it to the nearest voltage.

| Input voltage | Reasoning | Guaranteed interpretation |
|---:|---|---|
| 0.2 V | 0.2 ≤ 0.8 | 0 |
| 0.8 V | Exactly the low boundary | 0 |
| 1.3 V | 0.8 < 1.3 < 2.0 | Not guaranteed |
| 2.0 V | Exactly the high boundary | 1 |
| 2.8 V | 2.8 ≥ 2.0 | 1 |

A receiver may in practice respond with a zero or one in the unspecified region, but the specification does not guarantee which interpretation is correct. Do not assign a predictable value to it, treat it as a stable third Boolean value, or assume that it is always a specific simulator unknown state. Out-of-range voltages require separate electrical limits and are not part of this exercise.

## 6. Driver guarantees and noise margins (M/I)

### 6.1 Why output limits differ from input limits

Suppose a driver is instructed to send a zero. Rather than demanding a perfect 0 V, its specification guarantees that its settled low output voltage will not exceed a particular value, under specified supply, loading, temperature and other operating conditions. Similarly it guarantees a minimum high output voltage.

| Symbol | Meaning |
|---|---|
| `V_OL(max)` | Maximum guaranteed LOW output voltage |
| `V_OH(min)` | Minimum guaranteed HIGH output voltage |

The letter `O` means output. Input values are receiver acceptance limits; output values are driver promises. They are not interchangeable.

The difference between the driver's guaranteed output and the receiver's acceptance threshold is the voltage headroom available for disturbances under a simplified static model. Noise is an unwanted disturbance to a signal. A noise margin quantifies this headroom; it does not guarantee immunity to all forms of noise.

### 6.2 Low and high noise-margin formulas

For a specified compatible driver/receiver pair:

```text
NM_L = V_IL(max) − V_OL(max)
NM_H = V_OH(min) − V_IH(min)
```

`NM_L` is the low noise margin; `NM_H` is the high noise margin. Both are in volts. The low formula asks how much a worst-case low output may rise before reaching the receiver's low threshold. The high formula asks how much a worst-case high output may fall before reaching the high threshold.

### 6.3 Worked example — continuation of the roadmap's hypothetical contract

Use the receiver in Section 5.1. Now assume the driver promises a low output of at most 0.4 V and a high output of at least 2.4 V under the stated hypothetical conditions.

| Parameter | Value |
|---|---:|
| `V_IL(max)` | 0.8 V |
| `V_IH(min)` | 2.0 V |
| `V_OL(max)` | 0.4 V |
| `V_OH(min)` | 2.4 V |

```text
0     0.4     0.8              2.0     2.4     3.3 V
|------|-------|----------------|-------|-------|
     VOL max VIL max          VIH min VOH min
       |<0.4 V>|                |<0.4 V>|
          NM_L                     NM_H
```

**Step 1 — low margin.** Substitute: `NM_L = 0.8 V − 0.4 V = 0.4 V`.

**Step 2 — high margin.** Substitute: `NM_H = 2.4 V − 2.0 V = 0.4 V`.

**Step 3 — interpret.** In this simplified model, a worst-case low signal of 0.4 V that increases by 0.3 V reaches 0.7 V, still a valid low. A worst-case high of 2.4 V that decreases by 0.3 V reaches 2.1 V, still a valid high. An adverse 0.5 V disturbance would move those worst-case signals to 0.9 V and 1.9 V respectively, both in the unspecified interval. These are arithmetic predictions only; no circuit has been measured.

With zero margin, the two guaranteed boundaries just meet and there is no headroom in that direction. With a negative margin, the relevant worst-case output does not meet the receiver's guaranteed input threshold; static compatibility is not assured. Positive margins are desirable but do not by themselves establish compatibility. The signal must also meet the applicable electrical limits, loading, reference, transition-rate and timing requirements. The simple model assumes the relevant voltages remain within the permitted ranges.

### 6.4 Practice: a second hypothetical receiver

For a 0–3.3 V illustrative receiver with low threshold 0.6 V and high threshold 1.8 V, classify 0.5 V, 1.0 V and 2.1 V.

**Check:** 0.5 V is LOW; 1.0 V is not guaranteed; 2.1 V is HIGH. If a hypothetical driver guarantees `V_OL(max) = 0.2 V` and `V_OH(min) = 2.2 V`, then the low margin is `0.6 − 0.2 = 0.4 V` and the high margin is `2.2 − 1.8 = 0.4 V`.

### 6.5 Reading a real specification (paper-only)

A real logic family illustrates why hypothetical numbers must not be copied into a hardware design. The SN74HC00 is a CMOS NAND device. In its recommended operating conditions, when the supply is 4.5 V, the low input maximum is 1.35 V and the high input minimum is 3.15 V. At a 2 V supply, the corresponding values are 0.5 V and 1.5 V. These are different from the 3.3 V teaching contract above. They are input thresholds, not output promises.

For example, its electrical-characteristics table at a 4.5 V supply, over the specified commercial temperature range and with the listed output-current test conditions, gives different output limits for a light 20 µA load versus a 4 mA load. (µA means microampere and mA means milliampere.) You do not need to perform load calculations or select a physical component here. The lesson is to read the correct parameter, supply condition, temperature range and load condition together.

Use the module roadmap's existing reference register for the digital-abstraction reading and this component's recommended operating conditions and electrical characteristics. Record the exact section and access date in L01 of `learning-notes.md`. Do not treat a datasheet reading as proof of a physical build or assume the same numbers apply to other families. This is a document-reading activity only.

## 7. Waveforms, transitions and propagation delay (M/I)

A physical signal cannot be assumed to switch between valid ranges instantaneously. The time spent moving from lower to higher voltage is part of the transition. While the input is in the unspecified region, the logic contract does not guarantee the interpretation.

```text
Conceptual rising signal (not to scale)
Voltage (V)
  3.3 |                         ___________
  2.0 |-----------------------/------------  high boundary
      |                    /
  0.8 |------------------/-----------------  low boundary
      |     ___________/
  0.0 +-----------------------------------> Time
       valid LOW    transition    valid HIGH
```

The sloping path is the physical voltage signal; the dashed horizontal guides are thresholds, not additional signals. At the low and high boundaries the corresponding input interpretation is valid under the stated contract. Between the boundaries it is not guaranteed. The diagram does not specify actual transition times.

For a hypothetical monotonic transition with the Section 5.1 thresholds, suppose we are given these samples. They are invented for paper reasoning, not measurements.

| Time (ns) | Voltage | Logical interpretation |
|---:|---:|---|
| 0 | 0.2 V | 0 |
| 1 | 0.8 V | 0 |
| 2 | 1.3 V | ? — not guaranteed |
| 3 | 2.0 V | 1 |
| 4 | 2.8 V | 1 |

`ns` means nanosecond, one billionth of a second. The logical trace at these five points is `0, 0, ?, 1, 1`. This does not establish what happened between samples. The question mark is a notation for missing logical guarantee, not a new Boolean state.

**Propagation delay** is the time associated with a change at a circuit input producing the corresponding change at its output. In a functional timing contract, a valid stable input must lead to the specified valid output within the relevant bound. Real datasheets specify timing with particular measurement definitions and test conditions. Transition time describes the signal's own changing voltage; propagation delay describes the input-to-output response. They are related but different. We will revisit delay and clock timing in topic 10. Do not derive delay from the example samples above.

**Independent drawing task:** draw your own waveform that begins LOW, crosses the unspecified interval, settles HIGH and later returns LOW. Label voltage/time axes and both thresholds. Mark at least five selected points; show the logical trace at valid points and `?` at any unspecified point. Explain why the trace has fewer details than the physical signal.

## 8. Guided functional simulation — one-bit signal path

### 8.1 Purpose and environment

Use this activity to observe an abstract digital value traveling along a simulated connection. It is not an electrical-voltage simulation. Use Logisim-evolution or an authorized equivalent that can provide one-bit input and output components. Follow the approved setup and preflight in `Labs/README.md`. Check the release requirements for your OS, use the approved official download, and record the installed version. No physical circuit, external board, paid service or privileged access is required. If a graphical tool is unavailable, do the paper trace and mark the practical activity pending.

### 8.2 Interface and expected behavior

```text
[one-bit input pin A] -------> [one-bit output pin Y]
```

This is a functional connection. `A` is the input signal name, `Y` the output signal name. Each has width one bit. The expected function is `Y = A`. No gate, clock, register, power supply component or analog source is needed.

| Case | Input A | Expected Y | Observed Y | Evidence ID | Status |
|---|---|---|---|---|---|
| L01-S01 | 0 | 0 | — | — | Pending |
| L01-S02 | 1 | 1 | — | — | Pending |
| L01-S03 | 0 | 0 | — | — | Pending |

### 8.3 Procedure

1. Create a new simulator project in your authorized local sandbox; do not alter the instructional Markdown files. Save a working circuit with a descriptive revision name.
2. Place an input pin and configure its width to one bit. Label it `A`. Choose ordinary binary input behavior rather than a three-state mode if available.
3. Place a receiving output pin, or an equivalent one-bit indicator/probe, and label it `Y`. Check the component's direction and width properties using the help for the installed version.
4. Use the wiring or selection tool appropriate to your version to connect the input's driven port to the indicator's receiving port. Ensure only one driver supplies the wire. Do not connect two output drivers together.
5. Before toggling the input, record the expected values in the test table. Select the Poke/interaction tool and set `A` to 0. Allow the simulated circuit to settle; read the indicator and record only the actual observed value.
6. Set `A` to 1, then return it to 0. Repeat the observation and record each case separately. Record any error or unknown exactly as displayed. Do not substitute an expected value for an observation.
7. Save the circuit, close/reopen the saved revision, and independently repeat one test. Record the repeat result and artifact location. Preserve the initial failed evidence if correction is needed.
8. In the L01 notes record the OS, simulator/version, revision, signal widths, input sequence, expected and observed outputs, discrepancy if any, and evidence reference. Do not include sensitive paths, personal identifiers or credentials in shared screenshots.

If the output is unexpected, check whether simulation is active, the input is binary, the indicator receives rather than drives, the wire touches both ports, and both widths agree. Use a separate corrected revision, repeat all affected tests, and retain the earlier result. Never infer a bit solely from wire color; use the displayed value and installed help.

### 8.4 What the activity establishes and what it cannot establish

Matching all cases would establish that this particular simulated signal path exhibits the expected binary function under the tested conditions. It would not establish physical voltage, current, noise margins, transition times, actual propagation delay, hardware performance or reliability. A simulated unknown or error has simulator-defined semantics; it is not a measurement of the analog unspecified voltage interval. Paper-only results are predictions, not observations. A saved circuit and genuine observation log are required for claiming successful live practice.

## 9. Engineering applications, trade-offs and scope boundaries

| Engineering context | How this foundation helps | Detailed treatment belongs later |
|---|---|---|
| CPU architecture | Understand that control and data signals convey bits through physical logic | Module 04 and subsequent hardware topics |
| Memory and storage | Distinguish a stored abstract bit from its physical encoding | Dedicated memory and storage modules |
| Buses and devices | Understand the need for compatible interfaces and timing | Motherboards, buses and devices module |
| GPU and AI accelerators | Recognize that arithmetic and control ultimately depend on physical circuitry | GPU and AI accelerator architecture |
| Software engineering | Separate a logical value from its underlying implementation | Python and systems programming |
| Data engineering and DevOps | Apply specification-based reasoning and distinguish predicted behavior from observed evidence | Data and DevOps roadmaps |
| ML, deep learning and AI infrastructure | Distinguish numerical representation, computation and hardware execution constraints | ML foundations and infrastructure specialization |

A larger static noise margin generally offers more tolerance to the bounded voltage disturbances represented by the model. Higher signal rates can make timing, loading and noise more consequential. Neither a higher voltage nor a higher signal rate automatically means a better design. Real circuit trade-offs include power, performance, electrical limits and device technology; their quantitative analysis is deferred. An engineer evaluates the complete interface contract rather than assuming that identical nominal supply voltages imply compatibility.

## 10. Common mistakes and corrections

| Mistake | Correct reasoning |
|---|---|
| A logical 1 is 1 V. | `1` is an abstract bit, represented by a specified valid physical range. |
| Every digital device uses 5 V. | Supply and signal thresholds depend on the device and operating conditions. |
| HIGH means current flows and LOW means it does not. | Current cannot be inferred from the bit alone. |
| Ground is always protective earth and safe to touch. | Ground is a circuit reference in this model; safety requires context. |
| All voltages below `V_IH(min)` are LOW. | Some lie in the unspecified interval. |
| The unspecified region is a stable third Boolean state. | No binary interpretation is guaranteed there. |
| Input thresholds are output guarantees. | A receiver accepts; a driver promises output limits. |
| A negative margin proves the circuit can never work. | It means worst-case compatibility is not guaranteed by that margin. |
| Positive margins prove complete hardware compatibility. | Other electrical and timing constraints must also be satisfied. |
| Digital transitions have no duration. | Physical signals vary over time. |
| A green simulated wire proves a physical voltage. | Simulator indications represent model values, not electrical measurements. |

## 11. Practice and independent mastery assessment

Complete the following without reading the answer key. Use paper or a local text editor. Make corrections in your learning notes rather than erasing initial errors.

### 11.1 Conceptual and intermediate questions

1. Explain voltage and current using their respective units. Can a potential difference exist without sustained current through an open path?
2. Explain why a signal voltage needs a reference and why circuit ground is not automatically protective earth.
3. Explain how a physical signal in a digital system can vary continuously while binary information has two possible values.
4. In positive logic, is 1.0 V always a logic 1? Explain.
5. Distinguish `V_IL(max)` from `V_OL(max)` and `V_IH(min)` from `V_OH(min)`.
6. A hypothetical receiver with low threshold 0.7 V and high threshold 2.0 V accepts values in 0–3.3 V. The driver promises a low maximum of 0.9 V and a high minimum of 2.5 V. Calculate both margins and interpret the negative value, if any.
7. Explain the difference between signal transition time and propagation delay at the introductory level.
8. Explain why the one-bit digital simulation cannot measure voltage or validate physical noise immunity.

### 11.2 Required fresh mastery problem

Use a **new hypothetical** positive-logic receiver whose illustrative permitted range is 0–2.5 V, with `V_IL(max) = 0.7 V` and `V_IH(min) = 1.7 V`. A driver guarantees `V_OL(max) = 0.3 V` and `V_OH(min) = 2.0 V` under the assumed conditions.

Classify all five values independently:

| Case | Input voltage | My classification | My reasoning |
|---|---:|---|---|
| A | 0.1 V | — | — |
| B | 0.7 V | — | — |
| C | 1.2 V | — | — |
| D | 1.7 V | — | — |
| E | 2.3 V | — | — |

Then calculate both noise margins, showing the substitutions and units. Draw a waveform and mark its interpretation at the five listed voltages (you may select increasing times for them). Explain what happens to a worst-case high signal when it decreases by 0.2 V and when it decreases by 0.4 V. Finally explain why this paper analysis and the one-bit digital simulation are not physical voltage measurements. Record all work under L01.

<details>
<summary>Answer key — open only after completing the exercises</summary>

**Conceptual/intermediate:**

1. Voltage: electric potential difference, volts. Current: charge flow rate, amperes. Yes, a potential difference can exist without a sustained current through an open path.
2. Voltage compares electric potential at two points. A circuit reference assigned zero is not necessarily protective earth or safe to touch.
3. The continuous physical signal is mapped into discrete abstract states using specified valid ranges.
4. No. It depends on the specified thresholds and permitted operating conditions.
5. IL/IH describe input acceptance; OL/OH describe output guarantees. The maximum LOW and minimum HIGH limits are distinct.
6. `NM_L = 0.7 − 0.9 = −0.2 V`; `NM_H = 2.5 − 2.0 = 0.5 V`. The worst-case low output may exceed the maximum guaranteed low input, so low compatibility is not assured.
7. Transition time describes how a signal changes; propagation delay describes how long a circuit response takes from input to output, according to the relevant timing definition.
8. Functional digital simulation processes logical values; it does not measure an actual electrical signal or its disturbances.

**Fresh mastery problem:** A = 0 (0.1 ≤ 0.7); B = 0 (low endpoint); C = not guaranteed (0.7 < 1.2 < 1.7); D = 1 (high endpoint); E = 1 (2.3 ≥ 1.7). `NM_L = 0.7 − 0.3 = 0.4 V`; `NM_H = 2.0 − 1.7 = 0.3 V`. A high output of 2.0 V reduced by 0.2 V becomes 1.8 V (HIGH); reduced by 0.4 V it becomes 1.6 V (not guaranteed). The sampled logical trace is `0, 0, ?, 1, 1`. The drawing must identify both axes and threshold boundaries; paper calculations and functional simulation cannot establish actual voltage behavior.

</details>

If the key was opened early, do not count this attempt as independent mastery. Obtain a new threshold pair, five fresh voltage cases including both exact boundaries and an intermediate value, and a new driver pair; repeat the task without assistance. Use the same requirement that all classifications and calculations be correct.

## 12. Completion gate and remediation

Use the module's 0/1/2 scoring standard: 0 = cannot perform/explain; 1 = with guidance; 2 = independently correct with explanation. Do not average scores to hide a missing competency. The module's safety and evidence-integrity vetoes apply regardless of the score.

| Mastery requirement | Score (0/1/2) | Evidence reference |
|---|---|---|
| Distinguish voltage, current, supply and reference | Pending | — |
| Explain analog behavior, digital abstraction and positive logic | Pending | — |
| Classify five fresh input values correctly, including threshold boundaries | Pending | — |
| Calculate both noise margins correctly and explain their limitations | Pending | — |
| Draw and explain a waveform and corresponding logical interpretation | Pending | — |
| Explain why a digital simulation is not voltage or physical timing evidence | Pending | — |
| Perform the safe functional practice and record actual observations separately | Pending | — |

All five classifications and both calculations must be correct. Correct all safety misconceptions before proceeding. Do not mark an unperformed simulation as complete; if access is blocked, record the conceptual gate separately and the live activity as pending. Readiness for dependent work follows the module requirements; paper evidence cannot satisfy live practical requirements. Record corrections and fresh attempts, including any simulator mismatch, in `learning-notes.md` (L01). No scores or observations are supplied as learner evidence.

### 12.1 Remediation guide

- If you confuse volts with bits, explain the same abstract value represented by two different valid voltages.
- If you confuse input and output parameters, redraw the driver-to-receiver interface and label each limit.
- If you reverse a noise-margin subtraction, reason from a worst-case low rising and a worst-case high falling.
- If you misclassify a boundary, explicitly write the inclusive inequalities before comparing the numbers.
- If the simulation fails, isolate the input pin, wire and output indicator, verify component properties, correct and rerun. Keep the original observations.
- If a safety or evidence-integrity issue occurs, stop the activity, address the issue and repeat under approved conditions before claiming completion.

## 13. Lesson summary and next topic

A bit is an abstract binary symbol. Physical electrical signals represent bits through valid voltage ranges defined by an interface contract. Voltage and current are different quantities; a signal voltage is relative to a reference. Input thresholds specify what a receiver accepts, while output limits specify what a driver guarantees. Noise margins describe simplified worst-case static headroom, and real signals take time to change. A functional digital model is useful for learning logic but cannot certify actual electrical behavior.

Complete L01 in `learning-notes.md`, including your own explanation, diagrams, manual calculations, independent variation, actual observations if performed, source-reading record, discrepancies and mastery status. Retain open issues for remediation.

**Next topic:** [`02-transistors-as-switches-and-cmos-intuition.md`](02-transistors-as-switches-and-cmos-intuition.md). You will use the signal-level abstraction to understand how complementary transistor networks can implement logical inversion and other elementary functions. Do not begin transistor-level calculations or physical electrical experimentation here.
