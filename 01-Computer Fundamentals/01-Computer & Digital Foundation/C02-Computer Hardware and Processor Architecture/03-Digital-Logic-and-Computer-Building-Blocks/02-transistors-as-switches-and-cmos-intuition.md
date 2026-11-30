# 02 — Transistors as Switches and CMOS Intuition

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/` (Stage 0)  
**Category:** `C02-Computer Hardware and Processor Architecture/`  
**Module:** `03-Digital-Logic-and-Computer-Building-Blocks/`  
**File:** `02-transistors-as-switches-and-cmos-intuition.md`  
**Version:** 1.0 | **Level:** Beginner | **Mode:** Theory, paper tracing and functional digital simulation

## 1. Introduction: how a physical circuit becomes a logical operation

In the preceding lesson, you learned that a bit is an abstract value, and that a digital system interprets certain ranges of physical voltages as logical 0 or 1. That explains how a signal can represent information. But it leaves a more fundamental question: how does a circuit actually *change* that information?

Suppose a circuit receives a 0 and produces a 1. When it receives a 1, it produces a 0. A computer programmer might describe this as a logical NOT operation. At the hardware level, however, the circuit must create a suitable output voltage without executing a software instruction. It does so through the behavior of physical electronic components called transistors.

A transistor can use an electrical signal to control conduction along a path. By connecting transistors in carefully chosen arrangements, engineers create circuits that produce predictable logical outputs. A logic gate is one such circuit. Gates can then be connected to create arithmetic units, storage elements and ultimately processors. In this lesson we study one widely used implementation approach, complementary metal–oxide–semiconductor (CMOS) logic, using a deliberately simplified switch model.

```text
Physical voltage at input
          |
          v
[Transistor switching network]  <--- electrical supply and reference
          |
          v
Physical voltage at output
          |
          v
Interpret output as a logical value (0 or 1)
```

This is an abstraction diagram, not a wiring plan. The supply provides the electrical energy for changing the output; the input controls that process. No electrical experiment or physical hardware is required.

### 1.1 Why this matters

- It connects the representation of bits to the physical implementation of computation.
- It explains how an electronic circuit can implement a logical function without software.
- It introduces the distinction between functional correctness and physical implementation constraints such as switching delay, loading and energy use.
- It prepares you to understand Boolean expressions, logic gates, adders, registers and processor datapaths later in this module and curriculum.

## 2. Prerequisites, outcomes and scope

### 2.1 Readiness check

Review `01-electric-signals-voltage-and-digital-states.md` and the hardware/software distinction from `01-Computer-Systems-and-Digital-Literacy/`. You should be able to answer these questions without help before beginning the dependent work.

1. What is the difference between a voltage and a logical bit?
2. What are voltage and current measured in?
3. Why does logic 1 not necessarily mean 1 volt?
4. Why does a circuit need a reference when specifying a voltage?
5. Why is an intermediate input voltage not necessarily a valid logic state?
6. What is the difference between a predicted output and a personally observed simulator output?

**Self-check:** A voltage is a physical potential difference; a bit is a logical value. Voltage uses volts (V), current uses amperes (A). A logic family defines its valid voltage ranges, not a universal mapping of bit to volts. Voltage is relative to another point. Intermediate levels may have no guaranteed interpretation under the receiver specification. A prediction comes from the circuit contract or manual reasoning; an observation comes from an actual run. If you cannot explain these distinctions independently, return to topic 01. Do not treat reading the answer as mastery.

### 2.2 Learning objectives

By the end, independently explain the MOSFET's gate, source and drain; distinguish nMOS and pMOS behavior in the stated model; trace series and parallel switch connections; draw and explain the CMOS inverter and two-input NAND; compare NAND with NOR; explain why the two networks must complement each other; predict all six required inverter/NAND cases; and compare predictions with a functional gate-level simulation. Recognize real-device limitations without attempting circuit fabrication or physical testing.

### 2.3 Depth boundaries

| Level | Required depth |
|---|---|
| M — master now | MOSFET switch abstraction, terminal roles, nMOS/pMOS control, series/parallel paths, pull-up and pull-down, inverter and NAND reasoning, NOR comparison, six stable cases and model limitations. |
| I — introductory | Capacitive charging/discharging, switching speed, leakage, dynamic power and loading. Explain qualitatively. |
| D — deferred | Semiconductor band theory, fabrication, detailed threshold equations, transistor sizing, VLSI (very-large-scale integration) layout, electrical component selection and advanced hardware design. |

You do not need calculus, electrical circuit assembly, coding, hardware description languages, FPGA boards or paid computing resources. Boolean algebra is taught systematically in topic 03; only the notation needed for this lesson appears here.

## 3. From a switch to a transistor

### 3.1 Open and closed paths

Imagine a conceptual switch in a wire. When it is closed, the wire has a conducting path through the switch. When open, that path is interrupted. A closed switch alone does not guarantee that current flows: there must be an appropriate electrical circuit and potential difference. This analogy is useful for reasoning, not a model of all real electrical behavior.

```text
Closed (ON):  P ----[ closed ]---- Q
Open (OFF):   P ----[ open   ]---- Q
```

P and Q are two path endpoints. The first permits conduction in the ideal model; the second blocks conduction. No physical construction is implied.

A transistor can act like an electrically controlled switch. Unlike a manually operated mechanical switch, its conducting behavior depends on electrical conditions at its terminals. Transistors can also serve other purposes, such as amplification. We focus only on their role in digital CMOS.

### 3.2 What is a MOSFET?

MOSFET stands for **metal–oxide–semiconductor field-effect transistor**. The name describes its device family; modern implementations may use different materials and structures. For our purpose, a MOSFET is a voltage-controlled device whose conduction between source and drain can be changed by the gate's voltage relative to the source.

| Terminal | Symbol | Role in this lesson |
|---|---|---|
| Gate | G | Electrical control terminal. Its voltage affects the channel's conduction. |
| Source | S | One of the two channel-path terminals; also the reference for gate-to-source voltage. |
| Drain | D | The other channel-path terminal. |
| Body (bulk) | Often B or bulk in device diagrams | Additional device region/terminal. Its bias matters in real circuits; omitted from our functional drawings. Not the logical input B used later. |

```text
       control signal at G
                |
                v   (control relationship, not a wire to the path)
   D ------[ controlled channel ]------ S
```

The insulated gate influences channel conduction through an electric field. It is not a direct conducting link between the gate wire and the channel. A real gate has capacitance and may have leakage; changing the input requires energy. The simple picture omits the body terminal, internal structure and nonideal effects. It is not a component pinout.

**Important distinction:** a MOSFET gate is a *terminal*. A logic gate is a *circuit implementing a logical function*. The terms are related but not interchangeable. Also, do not treat source, drain and gate as freely interchangeable physical terminals; orientation, device construction and bias conditions matter.

### 3.3 What does gate-to-source voltage mean?

A voltage is measured between two points. Define `V_GS = V_G − V_S`, where `V_G` and `V_S` are the gate and source voltages measured relative to the same reference, and `V_GS` is the gate voltage relative to the source. The subscript GS indicates gate-to-source, and the minus sign is ordinary subtraction.

For an illustrative supply of 3.3 V, consider a simplified inverter with its nMOS source at the reference (0 V) and its pMOS source at the positive supply (3.3 V).

| Input gate voltage | nMOS V_GS calculation | pMOS V_GS calculation |
|---|---|---|
| 0 V | 0 − 0 = 0 V | 0 − 3.3 = −3.3 V |
| 3.3 V | 3.3 − 0 = 3.3 V | 3.3 − 3.3 = 0 V |

The negative sign means the gate is at a lower potential than the source, not that the circuit necessarily has a negative power supply. These values illustrate a difference of voltages only. They are not actual turn-on thresholds or instructions to apply voltages to a component. Whether a real device conducts adequately depends on its specifications, bias, load and operating conditions. The 3.3 V value is hypothetical, consistent with the illustrative supply used in topic 01; it is not a universal CMOS supply.

## 4. nMOS and pMOS switch intuition

### 4.1 Two complementary types

An n-channel MOSFET (nMOS, sometimes NFET) and a p-channel MOSFET (pMOS, sometimes PFET) differ in their physical operation. In the conventional complementary static CMOS network studied here, we use nMOS devices for paths toward ground and pMOS devices for paths toward the positive supply.

For ordinary enhancement-mode devices under appropriate bias and stable rail-level input assumptions:

- An nMOS is modeled as ON when its control is logic 1 and OFF when it is logic 0.
- A pMOS is modeled as ON when its control is logic 0 and OFF when it is logic 1.

These simplified rules are relative to the devices' appropriate source/bias conditions; they are not a universal law for every MOSFET connection or every analog input voltage. ON means a conducting path in the ideal switch model, not output logic 1. OFF means the path is interrupted, not output logic 0.

| Control A | nMOS switch | pMOS switch |
|---|---|---|
| 0 | OFF | ON |
| 1 | ON | OFF |

**Example:** When A is 0, the pMOS path may conduct, while the nMOS path does not. Whether a particular circuit's output is 0 or 1 depends on where those switches connect, not just their names.

### 4.2 A single controlled switch

```text
Path endpoint P --[nMOS controlled by A]-- path endpoint Q

A=0: path interrupted
A=1: path conducting (ideal model)
```

The corresponding pMOS reverses those two switch states. Draw both on paper. Label the control separately from the conduction path. If you can explain why closing a path does not by itself define the output voltage, you understand the difference between switch state and logical value.

## 5. Series and parallel connections: building logic from paths

Before connecting CMOS networks, understand how paths combine. A path is a route between two endpoints. We write `1` for a conducting switch/path and `0` for an interrupted switch/path in this subsection. These are path-state labels, not actual voltages.

### 5.1 Series: every switch must conduct

```text
P ----[ switch A ]----[ switch B ]---- Q
```

Both switches lie on one route. If either is open, no complete route exists. Both must be closed to form a conducting path.

### 5.2 Parallel: at least one route must conduct

```text
P ----+----[ switch A ]----+---- Q
      |                    |
      +----[ switch B ]----+
```

The two branches share their endpoints. A complete conducting route exists when either branch conducts, including when both conduct. Two paths do not imply two different logic values.

| Switch A conducts? | Switch B conducts? | Series path | Parallel path |
|---|---|---|---|
| 0 | 0 | 0 | 0 |
| 0 | 1 | 0 | 1 |
| 1 | 0 | 0 | 1 |
| 1 | 1 | 1 | 1 |

**Minimal logical notation:** `¬` means NOT (reverse 0 and 1); `∧` means AND (both true); `∨` means inclusive OR (at least one true). For example, `0 ∨ 1 = 1`, `0 ∧ 1 = 0`, and `¬1 = 0`. Parentheses group expressions. A truth table lists the expected output for each allowed input combination. Formal Boolean identities and expression manipulation belong to topic 03.

A series path of two switches with conduction states A and B implements the path condition `A ∧ B`; a parallel path implements `A ∨ B`. For pMOS devices, a switch's conduction state is the inverse of its logical control in the assumed model, so you must first convert each control to an ON/OFF state before evaluating paths.

## 6. Complementary CMOS: pull-up and pull-down

CMOS stands for **complementary metal–oxide–semiconductor**. The kind of CMOS logic considered here is static, complementary, rail-to-rail logic. In its ideal stable-input model, two networks determine an output node Y.

- `VDD` is the positive supply rail in our diagrams.
- `GND` is the circuit voltage reference, not necessarily protective earth.
- The pull-up network (PUN) uses pMOS paths to connect Y toward VDD.
- The pull-down network (PDN) uses nMOS paths to connect Y toward GND.

```text
             VDD
              |
       [pMOS pull-up]
              |
              +---- Y (output)
              |
       [nMOS pull-down]
              |
             GND
```

Both networks receive logical controls. Those controls are not shown as additional conduction paths. For stable, valid rail-level inputs in the correct ideal network, one and only one of the networks conducts. When the PUN conducts, Y settles to a high logic level; when the PDN conducts, Y settles to a low logic level. The physical circuit takes time to charge or discharge its output.

| PUN conducts? | PDN conducts? | Ideal interpretation |
|---|---|---|
| Yes | No | Y = 1 after settling |
| No | Yes | Y = 0 after settling |
| Yes | Yes | Contention: both rails connected through conducting paths; no valid Boolean guarantee. |
| No | No | Floating output: neither rail drives Y; no guaranteed new logical value. |

The last two rows are design-fault cases in this static model, not additional valid Boolean values. A real transition can involve temporary overlap or changing conduction conditions; the stable-input guarantee is not a guarantee about every instant during switching. A floating node may temporarily retain charge, but it is not a reliable static output. Never deliberately create a physical rail-to-rail short or floating input as part of this course.

## 7. CMOS inverter (NOT)

An inverter changes a logical 0 to 1 and a logical 1 to 0. It uses one pMOS pull-up and one nMOS pull-down in the simple complementary implementation. Both gate terminals receive the same input A. The original functional connection diagram follows.

```text
               VDD (positive supply)
                    |
              [pMOS controlled by A]
                    |
                    +---- Y
                    |
              [nMOS controlled by A]
                    |
                   GND
```

**Legend:** brackets name controlled devices; a vertical line represents the conduction connection; the junction connects the two networks to Y. `A` is one logical input, not a wire connecting the conduction path directly to the supply. GND and VDD are the two rail references. This is not a pin-level schematic.

### 7.1 Trace A = 0

1. The pMOS receives a low control and conducts in the model.
2. The nMOS receives the same low control and does not conduct.
3. The upper network forms a path from VDD to Y; the lower network does not connect Y to GND.
4. Once the output settles, Y represents logical 1.

### 7.2 Trace A = 1

1. The pMOS receives a high control and does not conduct.
2. The nMOS receives the same high control and conducts.
3. The upper path is interrupted; the lower path connects Y toward GND.
4. Once the output settles, Y represents logical 0.

| A | pMOS path | nMOS path | Y |
|---|---|---|---|
| 0 | on | off | 1 |
| 1 | off | on | 0 |

`Y = ¬A` means that the output is the logical complement of the input. It does not mean that the output voltage is the negative of the input voltage. With a hypothetical 3.3 V supply, the ideal rail outputs would be approximately represented by 3.3 V and 0 V; real guaranteed levels depend on conditions as explained in topic 01.

## 8. Two-input CMOS NAND

NAND means NOT-AND. Its output is 0 only when both logical inputs are 1. A complementary implementation uses two pMOS switches in parallel above the output and two nMOS switches in series below it. Each pair of devices controlled by the same input receives that input at its gate terminal.

```text
VDD --+--[pMOS A]--+-- Y --[nMOS A]--[nMOS B]-- GND
      +--[pMOS B]--+
```

**Legend:** `[pMOS A]` means a pMOS controlled by A. The pMOS branches share both endpoints. The nMOS devices lie consecutively in one route from Y to GND. A and B are separate one-bit inputs. No gate terminal is wired to a rail simply because a device label appears on a rail path.

### 8.1 Derive the output from the network

The nMOS series path conducts only when A and B are both 1. Its condition is `PDN = A ∧ B`. The pMOS parallel network conducts when A is 0 or B is 0. Its condition is `PUN = (¬A) ∨ (¬B)`. Here PUN and PDN denote conduction indicators, with 1 meaning the network conducts. With valid stable inputs, the two conditions are complements. Therefore the output is `Y = ¬(A ∧ B)`.

### 8.2 Trace all four stable combinations

**A=0, B=0:** both pMOS switches conduct, both nMOS switches are interrupted. Either upper branch can connect Y to the positive supply. The lower route is broken. Y=1.

**A=0, B=1:** pMOS A conducts; pMOS B is interrupted. nMOS A is interrupted; nMOS B conducts. One upper branch is sufficient, whereas one open device breaks the lower series route. Y=1.

**A=1, B=0:** pMOS A is interrupted; pMOS B conducts. nMOS A conducts; nMOS B is interrupted. The B upper branch connects Y to VDD, and the lower route remains broken. Y=1.

**A=1, B=1:** neither pMOS conducts. Both nMOS switches conduct, completing the lower route. Y=0.

| A | B | pMOS A | pMOS B | nMOS A | nMOS B | PUN | PDN | Y |
|---|---|---|---|---|---|---|---|---|
| 0 | 0 | ON | ON | OFF | OFF | 1 | 0 | 1 |
| 0 | 1 | ON | OFF | OFF | ON | 1 | 0 | 1 |
| 1 | 0 | OFF | ON | ON | OFF | 1 | 0 | 1 |
| 1 | 1 | OFF | OFF | ON | ON | 0 | 1 | 0 |

Read the output column in binary input order 00, 01, 10, 11: `1, 1, 1, 0`. This is the expected truth table, not a simulator observation.

## 9. Two-input CMOS NOR and a faulty network

### 9.1 NOR: reverse the series/parallel arrangements

NOR means NOT-OR. It returns 1 only when both inputs are 0. In complementary CMOS, the pMOS pull-up devices must be in series and the nMOS pull-down devices in parallel.

```text
VDD --[pMOS A]--[pMOS B]-- Y --+--[nMOS A]--+-- GND
                               |            |
                               +--[nMOS B]--+
```

The lower parallel branches share their endpoints; the upper series path needs both devices ON. For this conceptual model, `PUN = (¬A) ∧ (¬B)` and `PDN = A ∨ B`. The resulting logical function is `Y = ¬(A ∨ B)`.

| A | B | pMOS A | pMOS B | nMOS A | nMOS B | PUN | PDN | Y |
|---|---|---|---|---|---|---|---|---|
| 0 | 0 | ON | ON | OFF | OFF | 1 | 0 | 1 |
| 0 | 1 | ON | OFF | OFF | ON | 0 | 1 | 0 |
| 1 | 0 | OFF | ON | ON | OFF | 0 | 1 | 0 |
| 1 | 1 | OFF | OFF | ON | ON | 0 | 1 | 0 |

For 01, the upper path is broken at pMOS B, but the lower B branch conducts, so Y=0. For 00, both upper devices conduct, while neither lower device conducts, so Y=1. Work out the other two cases yourself using the table to check.

### 9.2 Comparison

| Feature | NAND | NOR |
|---|---|---|
| pMOS pull-up | Parallel | Series |
| nMOS pull-down | Series | Parallel |
| Output for 00 | 1 | 1 |
| Output for 01 and 10 | 1 | 0 |
| Output for 11 | 0 | 0 |

The inverter, NAND and NOR examples use two, four and four MOSFETs respectively in these simple core static implementations. Do not infer transistor counts for real gates, standard cells, packaged devices or processors from functional gate icons; buffering and additional implementation circuitry may alter the count.

### 9.3 Independent fault analysis (paper only)

A learner proposes converting NAND into NOR by changing only the nMOS series path into a parallel path, leaving the pMOS branches parallel. Is this valid?

Before reading the solution, draw the proposed topology on paper. Evaluate the four stable inputs. Look for any case in which both networks conduct or neither conducts. Do not build this on hardware or deliberately short two simulated outputs.

<details>
<summary>Worked solution — reveal after your attempt</summary>

| A | B | Unchanged parallel PUN | Changed parallel PDN | Outcome |
|---|---|---|---|---|
| 0 | 0 | 1 | 0 | 1 |
| 0 | 1 | 1 | 1 | Contention; no guaranteed logic value |
| 1 | 0 | 1 | 1 | Contention; no guaranteed logic value |
| 1 | 1 | 0 | 1 | 0 |

For 01, pMOS A forms an upper path and nMOS B forms a lower path. Thus both rails are connected to the output through conducting devices. The same fault occurs for 10 with the opposite branches. This violates complementarity and can cause unwanted current in a real circuit. To form NOR correctly, replace the pMOS parallel path with series as well. The correct pair yields 1,0,0,0. No particular output voltage can be inferred for the faulty mixed cases from this ideal model.

</details>

## 10. Real transistor behavior and engineering trade-offs

### 10.1 The switch abstraction is not the device

| Ideal model | Real implementation |
|---|---|
| ON is a perfect conducting path | A conducting MOSFET has nonzero effective resistance and behavior that depends on electrical conditions. |
| OFF is perfectly open | Small leakage currents may exist. |
| A changes instantaneously | Input voltages move continuously over time. |
| Y settles immediately | Output capacitance and finite drive lead to propagation delay. |
| Complementary paths never overlap at stable valid inputs | During switching, both networks can briefly conduct, depending on circuit conditions. |

A device has physical threshold behavior; do not confuse its channel-conduction threshold with the guaranteed input logic levels of a complete gate. The guaranteed input/output levels from topic 01 refer to the interface of a logic circuit, not a transistor alone.

### 10.2 Capacitance and delay (I)

An output node can hold electrical charge because it has capacitance, including contributions from its wires and connected inputs. Capacitance describes how much charge changes for a given voltage change. When a pull-up begins conducting, the node charges toward the high level; when a pull-down conducts, it discharges toward the low level. This change requires time, because the paths have finite drive capability.

```text
Conceptual inverter transition (not to scale)

A: low _________/---------- high
Y: high ------------\_____ low
         time increases ---------->
```

The slopes represent continuous voltage changes; Y responds after finite delay. The drawing is qualitative, not a measured waveform or a claim about a particular device. Real timing specifications depend on supply, loading, temperature and other conditions.

Connecting more gate inputs to one output can increase its capacitive load. That can make the output transition slower for the same driver. Engineers balance driving strength, speed, area and power, but we will not calculate actual transistor sizes or delays here. Topic 10 covers clock and timing intuition at the appropriate level.

### 10.3 Power and energy (I)

In the ideal settled complementary network, there is no continuous conducting route directly from the positive supply to ground through the two networks. That is why the ideal model can suggest little steady-state power for an unloaded gate. Real CMOS is not zero-power: leakage, switching-related current, and connected loads can consume energy.

When signals change, charging/discharging capacitance requires energy. Repeated transitions contribute to dynamic power. Brief overlap of pull-up and pull-down conduction can also contribute to switching power. More frequent switching or greater capacitance generally increases switching-related power when other conditions are held fixed. This is a qualitative relationship, not a hardware power estimate.

### 10.4 Application to downstream engineering

| Area | Connection and boundary |
|---|---|
| Computer architecture | Gates form adders, selection circuits and storage structures. CPU instruction execution is a later module. |
| Software engineering | Boolean operations have an underlying digital implementation, but a source-code operation need not map to one physical gate. |
| Data engineering | Data representation and fixed-width operations depend on digital computation. Pipeline performance requires separate measurements. |
| DevOps and infrastructure | Physical power, heat and timing limitations motivate monitoring and capacity planning; gate counts alone cannot predict server behavior. |
| ML and deep learning | Arithmetic operations ultimately run on hardware circuits; tensor throughput also depends on architecture, data movement and software. |
| AI infrastructure | Hardware performance per watt and capacity/cost trade-offs matter, but the toy switch network cannot estimate GPU throughput, power or cloud bills. |

## 11. Guided functional simulation: NOT and NAND

**Purpose:** compare the expected logical behavior derived from transistor paths with the outputs of functional digital gate blocks. This is not transistor-level electrical simulation. A gate simulator can verify the configured logical function, not prove that a physical transistor circuit works or meets electrical specifications.

### 11.1 Environment and safety

Use the local, authorized graphical simulator described in `Labs/README.md` (Logisim-evolution or a suitable equivalent). Follow its installation and preflight instructions. Record your OS, simulator name/version and local circuit revision. Refer to installed component help if labels or properties differ by version. No account, external board, physical wiring, elevated privileges merely for this exercise or paid tool is required.

Use a disposable working location, not an existing final project. Do not connect real components, probe power supplies, open devices or work with exposed conductors. Do not wire two independent outputs together in the simulator. If you cannot use the simulator safely, complete the paper predictions and leave simulation pending.

### 11.2 Draw and predict first

On paper, draw the inverter and NAND switch networks from memory. Mark A/B controls, output Y, supply, reference and the two networks. Prepare the six predicted rows below before running anything. This prevents circular verification where the displayed output becomes its own expected answer.

### 11.3 Build the functional circuit

Use ordinary input pins, a NOT block, a two-input NAND block and two output pins or probes. Select one-bit data width on each applicable component. In the installed simulator, ensure normal (non-inverted) inputs on the NAND, a normal NOT function, and a non-floating binary input setting. Use separate names for the two output signals.

```text
A ----+------> [NOT] ------> Y_NOT
      |
      +------> [NAND input A]
               [NAND         ] ----> Y_NAND
B -----------> [NAND input B]
```

The three bracketed NAND lines depict one two-input gate with separate ports, not three gates. Branch A feeds both gate inputs as appropriate; B feeds only the NAND's second port. No two outputs share a wire.

1. Start a new local circuit and save an initial revision in the approved working location.
2. Add input pins A and B. Set their data widths to one bit. Check that they drive the circuit, rather than act as outputs.
3. Add a NOT block and a NAND block configured for two inputs. Verify their orientation and port locations using the installed help.
4. Add two one-bit output pins/probes labeled `Y_NOT` and `Y_NAND`.
5. Connect A to NOT and to one NAND input; connect B to the other NAND input. Connect each output to its own indicator. Inspect junctions and endpoints.
6. Enable normal simulation if necessary and use the simulator's interaction/Poke tool to change binary input values. Wait for the displayed values to settle before recording.
7. Hold B at 0 while testing the inverter's two rows. Then test all four NAND combinations. If an output is unresolved or erroneous, record it as such rather than guessing a value.
8. Save the circuit revision, record observed outputs, compare against the independent predictions, and repeat failed cases after correction. Reopen the saved circuit and reproduce at least one case from each gate.

### 11.4 Evidence record (all observations left blank)

| Test | Function | A | B | Expected | Observed | Pass/fail/pending | Evidence reference |
|---|---|---|---|---|---|---|---|
| I0 | NOT | 0 | 0 (unused by NOT) | 1 | — | Pending | — |
| I1 | NOT | 1 | 0 (unused by NOT) | 0 | — | Pending | — |
| N00 | NAND | 0 | 0 | 1 | — | Pending | — |
| N01 | NAND | 0 | 1 | 1 | — | Pending | — |
| N10 | NAND | 1 | 0 | 1 | — | Pending | — |
| N11 | NAND | 1 | 1 | 0 | — | Pending | — |

A pass requires an actual observed binary result matching the prediction. Pending is not pass. Keep the tool/version, circuit revision and evidence references in L02 of `learning-notes.md`. If the same inputs give unexpected results, do not change the prediction to match the display; check the contract and correct the error, preserving the original record.

### 11.5 Troubleshooting

| Symptom | Check | Corrective action |
|---|---|---|
| A pin cannot be changed | Pin direction and interaction tool | Use an input pin and the appropriate interaction mode. |
| NAND output equals AND | Gate choice or output inversion | Verify it is NAND, not AND, and check the component properties. |
| One NAND input appears unused | Wires and terminals | Connect each input to its own gate port; confirm continuity. |
| Width error | Data bits on pins and gates | Match widths at one bit. |
| Unknown/error value | Floating inputs, incomplete wiring, conflicting drivers | Record the displayed error and repair the wiring/configuration. |
| Output does not change | Simulation enablement and input changes | Confirm simulation is running and the input changes; inspect the output connection. |

An optional NOR functional gate may be tested with the four expected outputs from Section 9. It is an extension, not a replacement for the six required NOT/NAND checks.

## 12. Practice and independent mastery

Attempt without looking at the worked examples or keys. Explain each answer aloud or in your own written words. Use fresh diagrams, not screenshots of the supplied diagrams.

### 12.1 Concept questions

1. What does MOSFET stand for, and what are the roles of G, S and D?
2. Is a MOSFET's gate terminal the same thing as a NAND gate? Explain.
3. In our stated CMOS switch model, which type conducts for input 0? Which conducts for input 1?
4. Why is the statement “an ON transistor always outputs a logical 1” incorrect?
5. Why must a static complementary CMOS output have a valid path to one rail and not the other after settling?
6. Why is `Y = ¬A` not the equation `V_Y = −V_A`?
7. Describe two reasons why actual CMOS does not consume zero energy.
8. Does successful NOT/NAND simulation establish physical voltage thresholds, device current or propagation delay? Why?

### 12.2 Path and voltage reasoning

9. A hypothetical inverter uses 2.5 V and 0 V rails. For a gate control at 0 V, find `V_GS` for each transistor if the nMOS source is at 0 V and pMOS source is at 2.5 V. Repeat at gate voltage 2.5 V. Explain why these are not turn-on specifications.
10. Draw two ideal switches in series and in parallel. When the first conducts but the second does not, which arrangement conducts end-to-end?
11. Draw the inverter from scratch; complete the two rows showing which network conducts and why.
12. Draw the NAND from scratch; derive all four rows, showing each switch state and complete rail path.
13. Draw a NOR; trace 01 and 10 and explain why NAND differs on those inputs.
14. Repeat the faulty-network exercise in Section 9.3 from memory. Identify both contention combinations and specify the correction.
15. As a fresh fault case, imagine both networks use *series* switches with the usual pMOS/nMOS controls. What happens for 01 and 10? Explain why this does not form a correct static gate.

<details>
<summary>Answer key — open after completing the attempt</summary>

1. Metal–oxide–semiconductor field-effect transistor. The gate controls conduction; source/drain are channel-path terminals. The body and electrical bias matter in real hardware.
2. No. One is a device terminal; the other is a circuit function.
3. pMOS at 0, nMOS at 1 in this ideal stable rail-input model.
4. ON describes a conduction condition, not a rail or logical output. The conducting path may connect to GND or VDD.
5. Both paths conducting can cause contention; neither leaves the output floating. Correct complementarity provides a defined output after settling.
6. NOT complements a logical bit; it is not arithmetic negation of a physical voltage.
7. Capacitive switching and leakage; short-duration overlap current is another possible contributor.
8. No. Functional gate blocks establish logical behavior under the tested configuration, not analog hardware characteristics.
9. At 0 V input: nMOS `0−0=0 V`, pMOS `0−2.5=−2.5 V`. At 2.5 V input: nMOS `2.5−0=2.5 V`, pMOS `2.5−2.5=0 V`. Actual device behavior requires specifications and operating conditions.
10. Parallel conducts via the first switch; series does not because the second interrupts its only route.
11. A=0: PUN on, PDN off, Y=1. A=1: PUN off, PDN on, Y=0. Compare your topology and labels with Section 7 only after drawing it.
12. In order 00,01,10,11: PUN=1,1,1,0; PDN=0,0,0,1; Y=1,1,1,0. Check each individual switch and branch against Section 8.
13. For mixed inputs, one pMOS in the NOR series path is off, while one nMOS parallel branch is on, so Y=0. NAND has an available upper parallel branch and an interrupted lower series path, so Y=1.
14. Mixed inputs 01 and 10 enable both networks. Replace the pMOS parallel network with a series network as well to obtain NOR.
15. Both series paths are interrupted for 01 and 10, leaving Y floating in the ideal model. For 00 only PUN conducts, for 11 only PDN conducts. The mixed cases have no guaranteed new value. This is not a valid complementary static gate.

</details>

### 12.3 Fresh mastery demonstration

Close the answer key and use blank paper. Without help, draw and label both inverter and NAND networks, trace the NAND cases in a shuffled order (10,00,11,01), then both inverter cases. Identify the complete conducting route for every case. Explain stable input assumptions, at least two nonideal switching effects, and why a gate-level simulator cannot prove physical device behavior. Demonstrate the six required functional cases, preserving observations separately.

Use the module's 0/1/2 scale: 0 = cannot do/explain, 1 = with guidance, 2 = independently correct with explanation. Do not average away any missing competency.

| Required competency | Independent acceptance standard | Score (0/1/2) | Evidence |
|---|---|---|---|
| Terminal and model understanding | Distinguish G/S/D, gate terminal vs logic gate, ON/OFF vs output | — | — |
| Inverter diagram and reasoning | Both networks, controls, rails and Y correct; 2/2 cases correct | — | — |
| NAND diagram and reasoning | Parallel pMOS, series nMOS, correct junction; 4/4 cases correct | — | — |
| NOR and fault analysis | Compare correct NOR with faulty mixed-case contention | — | — |
| Stable and switching limitations | Explain model assumptions, finite delay, leakage and possible overlap | — | — |
| Functional simulation and documentation | Six required observed results match predictions; saved/reopened evidence | — | — |

All required competencies must reach 2; all six stable inverter/NAND predictions must be correct. Both safety and evidence-integrity vetoes must be clear. If simulation is unavailable, paper reasoning can be completed but the practical evidence remains pending. Never claim simulation or hardware verification that has not been performed.

### 12.4 Remediation and learning notes

For a missed switch-state case, reconstruct the individual device states before tracing network conduction. For a mistaken series/parallel interpretation, draw routes with only one conducting switch and repeat. For an incorrect circuit, preserve the failed record, diagnose the cause, save a new revision, retest and perform a fresh independent check. If you confuse transistor thresholds and logic interface thresholds, revisit topic 01. Clear any safety or evidence misconception before progressing.

Complete the L02 entry in `learning-notes.md`: date, prerequisite status, your own explanation, symbols and assumptions, original diagrams, manual predictions, independent variation, tool/version, actual observations, discrepancy/correction, evidence references, source record as prescribed by the module, depth label, mastery and next action. Do not copy the supplied solution as personal evidence.

## 13. Summary and next topic

The MOSFET gate controls a conduction path. nMOS and pMOS have complementary switch behavior in the stated rail-input static CMOS abstraction. Series paths need every switch ON; parallel paths need at least one. The inverter, NAND and NOR connect the output to the appropriate rail using complementary networks. Stable truth tables describe expected logical behavior, not every physical transition. Real transistors have finite switching time, loading and leakage; a functional simulator does not measure them.

You have now seen how physical switch arrangements implement logical operations. The next lesson develops the formal language needed to specify and verify those operations systematically.

**Next topic:** [`03-boolean-algebra-and-truth-tables.md`](03-boolean-algebra-and-truth-tables.md). Proceed only after the required mastery and evidence checks are satisfied.
