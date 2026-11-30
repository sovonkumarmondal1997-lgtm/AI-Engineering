# 04 — AND, OR, NOT, XOR, NAND and NOR Gates

**Version:** 1.0 | **Level:** Beginner, Stage 0 | **Depth:** M (master), I (introductory), D (deferred)

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C02-Computer Hardware and Processor Architecture/`  
**Module:** `03-Digital-Logic-and-Computer-Building-Blocks/`

## 1. Introduction: turning Boolean rules into hardware functions

In the previous lesson you described decisions with Boolean expressions. A logic gate is a digital circuit component that implements one of those functions. It receives one or more signals representing bits and produces an output signal representing a bit. The output is determined by the gate's function after the signals settle, provided its inputs are valid and its operating assumptions hold.

For example, suppose a digital module should assert an output only when two conditions are true. Encode each condition as a bit, A and B. An AND gate implements the rule `Y = A ∧ B`. If A is 1 but B is 0, the output is 0. When both become 1 and the circuit settles, the output is 1. This example is a logical specification, not an electrical wiring instruction or a safety-certified controller.

The abstraction ladder you have studied is:

```text
Physical signals → transistor switching → Boolean function
                                      → logic gate → interconnected gates
                                      → arithmetic, routing and state systems
```

The arrows describe levels of explanation, not physical wires. A transistor is a physical electronic device; a gate is a circuit function realized by electronic devices; a Boolean expression describes that function mathematically. Knowing all three perspectives helps you understand what a gate does without needing to manufacture it.

A program can calculate AND using instructions. A hardware AND circuit instead responds to its input signals through its physical network. No software loop or clock edge is required for the basic combinational gate function. A simulator models the behavior on a computer, but that does not mean a real gate executes simulation software.

## 2. Prerequisites and learning objectives

### 2.1 Readiness check

Complete topics 01–03 and consult [the module orientation](README.md), [laboratory orientation](Labs/README.md) and [learning notes](learning-notes.md). Before proceeding, answer without assistance:

1. What distinguishes a logical 1 from a particular voltage?
2. In the ideal CMOS inverter, which network conducts when A=0? What is Y?
3. Write all four combinations of two binary inputs in ascending binary order.
4. Evaluate `¬(1 ∧ 0)` and `1 ⊕ 1`.
5. State both De Morgan identities.
6. Explain why an expected truth-table value is not an observation from a simulator.

<details>
<summary>Readiness answers — open after attempting</summary>

1. A bit is an abstract value. A voltage range under a stated interface contract can represent it; there is no universal voltage for 1.
2. The pMOS pull-up conducts and the nMOS pull-down is off in the ideal stable switch model; Y=1.
3. 00, 01, 10, 11.
4. 1 and 0 respectively.
5. `¬(A ∧ B) = ¬A ∨ ¬B`; `¬(A ∨ B) = ¬A ∧ ¬B`.
6. A prediction follows a model or calculation. An observation must come from an actual run and be recorded with evidence.

</details>

Use the existing 0/1/2 mastery scale: 0 = cannot perform/explain; 1 = with guidance; 2 = independently with explanation. Remediate missed prerequisite concepts before using them here. Do not mark prerequisites complete merely because you possess the instructional files.

### 2.2 Outcomes

By the end, independently identify each of the six gates and its ports; calculate and verify all primitive truth-table cases; translate a Boolean expression into a connected functional circuit; construct NOT, AND and OR using either NAND or NOR alone; explain why each is universal; predict bitwise operations on a small bus; build and test the prescribed graphical simulations; diagnose a width or connection fault; distinguish logical equivalence from physical equivalence.

### 2.3 Scope and depth

| Depth | Coverage |
|---|---|
| M | Six functions, standard symbol recognition, ports, truth tables, Boolean composition, simple universal-gate constructions, simulation and functional verification |
| I | Fan-in, fan-out, bitwise bus operation, settling and physical trade-offs |
| D | Detailed electrical loading, timing closure, real netlists, technology mapping, fabrication, hardware description language (HDL) syntax and physical circuit design |

No programming, physical electrical experiment, FPGA board or paid infrastructure is required. Use positive logic and stable valid binary inputs unless explicitly stated otherwise.

## 3. Gate interfaces, notation and symbol recognition (M)

### 3.1 Inputs and outputs

A port is an interface through which a signal enters or leaves a component. In the following functional models, A and B are input signals and Y is the output. `G` denotes a gate instance. A wire connects a source output to one or more compatible receiving inputs. A branch copies the same signal to several destinations; it does not create an independent driver or a new bit value. A junction joins wires electrically in a real schematic (or logically in a simulator). Crossing wires without a junction need not be connected; check the tool's convention.

```text
A ────> input 1 ┌───────┐
                │   G   ├───> Y
B ────> input 2 └───────┘
```

A and B reach distinct input ports. The gate combines the *values* internally. Do not join the two source wires to try to implement a logical operation.

### 3.2 Notation

| Notation | Meaning |
|---|---|
| `A, B, Y` | Named one-bit signals unless a width is declared |
| `¬A` | NOT A; complement or inversion |
| `A ∧ B` | AND; conjunction |
| `A ∨ B` | Inclusive OR; disjunction |
| `A ⊕ B` | XOR; exclusive OR for two inputs |
| `N(A,B)` | NAND, defined as `¬(A ∧ B)` in this lesson |
| `R(A,B)` | NOR, defined as `¬(A ∨ B)` in this lesson |
| `=` | Defines or states equality of values/functions, according to context |
| `→` | Signal direction or a mapping, depending on context |
| `A[3:0]` | Four-bit vector with bit 3 on the left and bit 0 on the right |

Use parentheses to make evaluation order explicit. Arithmetic `+` is addition, not Boolean OR in this curriculum. Some circuit textbooks use overbars, dots and plus signs for Boolean functions; translate them before reasoning. Do not confuse NAND function name `N(A,B)` with the later ALU status flag N, whose meaning is defined in topic 08.

### 3.3 Recognizing graphical symbols

The distinctive gate shapes and rectangular symbols are two common representation styles. A bubble is a small circle that denotes inversion at the port where it appears. These descriptions help you recognize the symbols in your installed simulator; they are not dimensioned or standardized schematic artwork.

| Gate | Distinctive shape cue | Rectangular representation cue |
|---|---|---|
| AND | Flat input side, rounded output side (D-like) | `&` |
| OR | Curved input side and pointed output | `≥1` |
| NOT | Triangle with output bubble | One-input block marked `1` with output bubble |
| XOR | OR-like outline with an additional curved input-side line | `=1` for the two-input case |
| NAND | AND with output bubble | `&` with output bubble |
| NOR | OR with output bubble | `≥1` with output bubble |

The rectangular XOR cue is specifically for two inputs. Do not infer the meaning of a multi-input XOR symbol from it alone. The simulator may offer different appearances or options. Identify the component name, port count, orientation, bit width and configured behavior as well as its shape. A NOT symbol without its inversion bubble can be confused with a buffer.

Original module functional drawings (not formal gate-symbol schematics):

```text
A ----> |AND|
B ----> |   | ----> Y=A∧B
A ----> [NOT] ----> Y=¬A
A ----> |XOR|
B ----> |   | ----> Y=A⊕B
```

Each two-input drawing has separate input ports, even though the compact text layout does not show them precisely. The output on the right is driven by the gate. In your simulator use its actual graphical symbols and connect each input to a separate port. A bubble on an input denotes inversion of that input, not an extra source or a junction.

## 4. The six basic gates (M)

### 4.1 AND — all conditions must be true

`Y = A ∧ B`. The output is 1 only for A=B=1. Think of two conditions that must be satisfied together. The word *and* is a useful intuition, but the truth table is the exact specification. For A=1 and B=0, only one condition holds, so Y=0. For A=B=1, both hold, so Y=1.

At the conceptual CMOS level of topic 02, one possible AND implementation is a NAND circuit followed by an inverter. The NAND network computes the complement of the desired result; inversion restores it. The abstract AND icon does not specify a particular transistor layout, device count or measured timing.

### 4.2 OR — at least one condition must be true

`Y = A ∨ B`. The output is 1 for 01, 10 and 11; it is 0 only for 00. This is *inclusive* OR: if both conditions hold, the result is still 1. For A=1 and B=1, OR is 1, not the arithmetic sum 2. A possible conceptual implementation is NOR followed by NOT.

### 4.3 NOT — reverse one condition

`Y = ¬A`. Unlike the other five gates in this lesson, NOT has only one input. Its complete table is:

| A | Y=¬A |
|---|---|
| 0 | 1 |
| 1 | 0 |

The CMOS inverter studied in topic 02 illustrates a possible physical realization. A valid low input causes the output to settle high through the pull-up path; a valid high input causes it to settle low through the pull-down path, under the simplified operating assumptions. Applying NOT twice gives the original value, logically: `¬(¬A)=A`. Two real inversions need not have zero delay.

### 4.4 XOR — detect different input bits

`Y = A ⊕ B`. For two inputs, the result is 1 when exactly one input is 1. Equivalently, the bits differ. The result is 0 when they agree. Derive the function from the two true rows:

```text
A=0, B=1: term (¬A ∧ B)
A=1, B=0: term (A ∧ ¬B)
Y = (¬A ∧ B) ∨ (A ∧ ¬B)
```

For A=1, B=1: `¬A=0`, `¬B=0`; the first term is `0 ∧ 1=0`, the second is `1 ∧ 0=0`, and OR of the terms is 0. This explains precisely why XOR and OR differ in this case. XOR is useful later as the sum bit of a half adder and for bit comparison or toggling; XOR alone does not retain an arithmetic carry. For more than two inputs, a cascade of two-input XORs computes odd parity (an odd count of 1 bits); some configurable simulator blocks offer a different exactly-one rule. Use exactly two inputs throughout the required lesson.

### 4.5 NAND — invert the AND result

`Y = ¬(A ∧ B)`. Compute AND first, then invert. The output is 0 only for 11. For example, `N(0,1)=¬(0 ∧ 1)=¬0=1`. In the conceptual static CMOS NAND, pMOS devices are parallel in the pull-up network and nMOS devices are series in the pull-down network. This explains why both high inputs are required to drive the stable output low. Review topic 02 for physical assumptions. A dedicated NAND gate already computes the inversion; adding NOT after it would produce AND instead.

### 4.6 NOR — invert the OR result

`Y = ¬(A ∨ B)`. Compute OR first, then invert. Only 00 produces 1. For example, `R(0,1)=¬(0 ∨ 1)=¬1=0`. The conceptual static CMOS NOR uses series pMOS and parallel nMOS, opposite to NAND. NAND and NOR are not interchangeable: for 01 they give 1 and 0 respectively.

### 4.7 Complete combined two-input truth table

| A | B | AND | OR | XOR | NAND | NOR |
|---|---|---|---|---|---|---|
| 0 | 0 | 0 | 0 | 0 | 1 | 1 |
| 0 | 1 | 0 | 1 | 1 | 1 | 0 |
| 1 | 0 | 0 | 1 | 1 | 1 | 0 |
| 1 | 1 | 1 | 1 | 0 | 0 | 0 |

Read the table by choosing one input row and then reading across each gate column. Every column is a separate output, not a sequence of operations. For A=B=1, AND and OR both give 1, XOR gives 0, NAND and NOR give 0. For A=B=0, AND, OR and XOR give 0, and NAND and NOR give 1. Each five-gate column must contain four results (20 total), and the separate NOT table has two results, giving 22 primitive checks. Do not count the duplicate NOT(A) values in the four two-input rows as additional unique unary checks.

## 5. From expressions to circuits (M)

### 5.1 A repeatable construction method

1. Declare input and output names and widths. Here all are one bit.
2. Write the Boolean expression and enumerate the expected truth table before building.
3. Break the expression into subexpressions; assign each a named signal.
4. Allocate a gate for each operation and connect each named output to its consumers.
5. Check port counts, wire junctions, inversion settings and widths.
6. Apply every allowed input combination and compare settled output with the independent expected value.

For `Y = ¬(A ∨ B) ∧ C`, define `T=¬(A ∨ B)` and `Y=T ∧ C`. NOR(A,B) produces T; AND(T,C) produces Y. No gate needs to wait for a software instruction; signals propagate and eventually settle. Use this port map to reconstruct the design:

| Instance | Function | Input 1 | Input 2 | Output |
|---|---|---|---|---|
| G1 | NOR | A | B | T |
| G2 | AND | T | C | Y |

Example 001: T=¬(0∨0)=1, Y=1∧1=1. Example 101: T=¬(1∨0)=0, Y=0∧1=0. The complete expected table is shown here as a paper example, not simulation evidence.

| A | B | C | T | Y |
|---|---|---|---|---|
| 0 | 0 | 0 | 1 | 0 |
| 0 | 0 | 1 | 1 | 1 |
| 0 | 1 | 0 | 0 | 0 |
| 0 | 1 | 1 | 0 | 0 |
| 1 | 0 | 0 | 0 | 0 |
| 1 | 0 | 1 | 0 | 0 |
| 1 | 1 | 0 | 0 | 0 |
| 1 | 1 | 1 | 0 | 0 |

### 5.2 Revisiting topic 03: the three-input decision

A represents permission, B readiness and E an emergency-stop request in an abstract decision model. F is asserted when both A and B are 1 and E is 0. This rule is illustrative only, not a real emergency-stop design.

`T = A ∧ B`, `U = ¬E`, `F = T ∧ U`.

```text
A ----> G1.input1
B ----> G1.input2     G1 = AND ---- T ----> G3.input1
E ----> G2.input      G2 = NOT ---- U ----> G3.input2
                                            G3 = AND ----> F
```

The port labels specify exact connectivity. For ABE=110, T=1, U=1 and F=1. For ABE=111, T=1, U=0 and F=0. All eight cases will be tested in section 9.3. In a physical circuit, gate outputs may momentarily change as intermediate signals settle; the truth table is a stable functional contract, not a proof of transient behavior.

## 6. Universal gates: NAND and NOR (M)

A gate family is functionally universal if circuits made exclusively from gates of that family can implement arbitrary Boolean functions of finitely many inputs. From topic 03, AND, OR and NOT are sufficient to form Boolean expressions by sum of products. If a single family can implement all three, it is sufficient for that construction method. This establishes logical universality, not a claim that every chip should use a single gate type or that every implementation is optimal.

### 6.1 NAND-only NOT

Connect the same input signal A to both distinct input ports of one NAND. This is valid fan-out from a single source, not a connection between independent outputs.

`N(A,A) = ¬(A ∧ A) = ¬A` by idempotence.

```text
A --+--> N1.input1
    +--> N1.input2     N1=NAND ---> Y
```

For A=0: `N(0,0)=1`. For A=1: `N(1,1)=0`.

### 6.2 NAND-only AND

Let `T=N(A,B)`; feed T into both inputs of a second NAND. Then `Y=N(T,T)=¬T=¬(¬(A∧B))=A∧B`. The first gate calculates the complement, and the second inverts it. This uses two NAND instances, not three (the repeated T is the same signal).

| Instance | Input 1 | Input 2 | Output |
|---|---|---|---|
| N1 | A | B | T |
| N2 | T | T | Y |

### 6.3 NAND-only OR

Inversion of each input followed by NAND implements OR:

`P=N(A,A)=¬A`; `Q=N(B,B)=¬B`; `Y=N(P,Q)=¬(¬A ∧ ¬B)=A ∨ B` by De Morgan's law.

```text
A ---> N1.input1 AND N1.input2 (both ports receive A)
B ---> N2.input1 AND N2.input2 (both ports receive B)
N1.out=P ---> N3.input1
N2.out=Q ---> N3.input2
N3.out=Y
All N1,N2,N3 are two-input NAND gates.
```

Here the English word AND in the wiring instructions means both ports receive the same wire; it is not an AND gate. N1 and N2 work on their separate inputs, and N3 combines the inverted signals. For the roadmap's worked example A=0, B=1, P=1, Q=0, Y=N(1,0)=1. The direct OR also gives 1.

| A | B | T=N(A,B) | NAND-only AND | P=N(A,A) | Q=N(B,B) | NAND-only OR |
|---|---|---|---|---|---|---|
| 0 | 0 | 1 | 0 | 1 | 1 | 0 |
| 0 | 1 | 1 | 0 | 1 | 0 | 1 |
| 1 | 0 | 1 | 0 | 0 | 1 | 1 |
| 1 | 1 | 0 | 1 | 0 | 0 | 1 |

Compare the AND and OR columns against section 4.7 independently; every row agrees. Thus NAND alone can synthesize NOT, AND and OR.

### 6.4 NOR-only NOT and OR

`R(A,B)=¬(A∨B)`. When both ports receive A, `R(A,A)=¬(A∨A)=¬A`. For OR, first calculate `T=R(A,B)`, then `Y=R(T,T)=¬T=A∨B`. This is a two-gate implementation.

### 6.5 NOR-only AND (independent practical task)

First attempt this yourself: use De Morgan's laws to derive AND using only NOR. How can you generate each complemented input, then combine them to obtain AND? Draw three instances, naming both intermediate signals. Do not open the solution until you have made your own port map.

<details>
<summary>Derivation and predicted reference results</summary>

`P=R(A,A)=¬A`; `Q=R(B,B)=¬B`; `Y=R(P,Q)=¬(¬A∨¬B)=A∧B`.

| Instance | Input 1 | Input 2 | Output |
|---|---|---|---|
| R1 | A | A | P |
| R2 | B | B | Q |
| R3 | P | Q | Y |

For A=1, B=0: P=0, Q=1, Y=¬(0∨1)=0. For A=B=1: P=Q=0, Y=¬(0∨0)=1.

| A | B | T=R(A,B) | NOR-only OR | P=R(A,A) | Q=R(B,B) | NOR-only AND |
|---|---|---|---|---|---|---|
| 0 | 0 | 1 | 0 | 1 | 1 | 0 |
| 0 | 1 | 0 | 1 | 1 | 0 | 0 |
| 1 | 0 | 0 | 1 | 0 | 1 | 0 |
| 1 | 1 | 0 | 1 | 0 | 0 | 1 |

The two target columns agree with section 4.7. Because NOR can implement NOT, OR and AND, it too is universal.

</details>

### 6.6 Functional equivalence is not physical equivalence

Two circuits are functionally equivalent here if they deliver identical settled Boolean outputs for every allowed input. The direct OR and the three-NAND OR are equivalent in that sense. The latter has two successive gate levels from either input to Y. A gate level counts a component along a signal path. It does not measure actual nanoseconds. In a real implementation, gate delay, area, drive strength, loading, switching energy and implementation technology matter. One abstract gate may conceal several physical stages. Thus gate count and depth are useful design clues but not actual silicon measurements or guarantees of speed.

## 7. Fan-in, fan-out and multi-bit gates (I)

Fan-in is the number of inputs accepted by a gate: NOT has fan-in one; each two-input gate here has fan-in two. A gate with four input ports is not the same as a gate with two four-bit input buses. Fan-out describes the load driven by a source output: at the simplified diagram level, count its receiving input ports; in physical engineering, permissible fan-out depends on driver capability, receiver input loading, timing and electrical conditions. One source feeding multiple gate inputs is permitted in this functional model. Multiple independent active outputs tied together are not permitted in our circuits.

A bus is a group of bits. A four-bit bitwise gate applies its one-bit rule independently to corresponding bit positions. Use A=1010 and B=1100 (MSB left). At bit 3 both are 1; AND produces 1, XOR produces 0. At bit 2 they are 0 and 1; AND produces 0, XOR produces 1. Repeat for each bit.

| Operation | Four-bit expected result |
|---|---|
| A AND B | `1000` |
| A OR B | `1110` |
| NOT A | `0101` |
| A XOR B | `0110` |
| A NAND B | `0111` |
| A NOR B | `0001` |

There is no carry propagation between bit positions in these functions. Do not interpret the entire bus as a single truth value (for example, software logical operators may do that). Complement preserves the declared width: NOT of `1010` is `0101` at width four, not an unbounded negative integer. Topic 07 introduces arithmetic carries; topic 08 uses bitwise logic in an ALU.

## 8. Practical preparation: safe simulator environment

Use an authorized, supported Logisim-evolution installation as specified in the laboratory orientation, or an authorized graphical equivalent that satisfies the same functional contract. Obtain tools only from their official distribution channels, check your OS requirements and installed-version help, and request permission where needed. Do not use physical circuits, expose electrical equipment, probe real pins, bypass policies, install untrusted software or use paid resources for this lesson.

Use a disposable local working copy, not the original curriculum files. The simulator work product belongs in your authorized learner workspace; no new curriculum path is required. Record the simulator name/version, OS, circuit revision and date. Start a new circuit or use a fresh copy for each activity so an old connection cannot silently alter the design. Choose a location you can write to safely and save a copy before intentionally introducing any fault.

### 8.1 Component settings and preflight

| Component or setting | Required configuration |
|---|---|
| Input pins | A and B; E only for the three-input task; one bit, normal two-state input |
| AND, OR, XOR, NAND, NOR | Two inputs, one data bit, ordinary binary outputs; no additional input negation |
| NOT | One input, one data bit, ordinary binary output |
| Observation endpoints | Separate named one-bit probes or output pins; binary display where applicable |
| Clock | None; this lesson uses combinational gates only |
| Undefined inputs | Connect every intended input; enable strict undefined-input handling if supported and record the setting |

In Logisim-evolution, select the component and inspect its attributes (names and placement can vary by version). Confirm `Data Bits`, `Number of Inputs` where applicable, orientation and negation options. Use exactly two inputs for XOR so parity and exactly-one options agree. The tool may ignore truly unconnected inputs depending on its configuration; an unused or floating port is not acceptable for our required contract. Ensure the input pin is a driver and an output pin or probe is a receiving observation endpoint, not another driver. If menu wording differs, use the installed component help rather than guessing. Set the input to 0 and then 1 using the interaction/Poke tool and verify a directly connected receiving endpoint follows it before constructing the gates.

Do not substitute an unknown, floating or error symbol for 0. Record its actual appearance and mark that case invalid or failed until diagnosed. If no authorized graphical simulator is available, complete all paper derivations and mark the practical gate pending. Paper results are not graphical simulation observations.

## 9. Guided and independent functional simulations

### 9.1 Activity A — six primitive gates (22 unique checks)

**Purpose:** confirm each primitive matches its functional specification on all legal inputs.

1. Place two one-bit input pins A and B on the left. Place five two-input gates (AND, OR, XOR, NAND, NOR) and a one-input NOT on the canvas, allowing enough room to see distinct wires.
2. Wire A to input 1 and B to input 2 of each two-input gate. Branch A to the NOT input. Keep A and B separate. When using a branch, verify its junction visually and by toggling one input independently.
3. Wire each gate output to its own observation endpoint: `Y_AND`, `Y_OR`, `Y_XOR`, `Y_NAND`, `Y_NOR`, `Y_NOT`. Never join these output wires.
4. Inspect every component's bit width and port count. Save the circuit with a revision identifier before testing.
5. Choose the Poke/interaction tool. Set A and B to 00, wait for the simulator's propagation to settle, then record each of the five two-input outputs in the observation table. Repeat for 01, 10 and 11. Set A=0 and A=1 and independently record NOT on each distinct input. Keep B at 0 for that unary test; B is not part of NOT's interface.
6. Compare each observation to section 4.7 and the NOT table. If any case is wrong or unresolved, stop and follow section 10, preserve the failed run and retest after correction.

Connection checklist (the named input pins may be shared; output endpoints are separate):

| Gate | Input 1 | Input 2 | Output probe |
|---|---|---|---|
| AND | A | B | Y_AND |
| OR | A | B | Y_OR |
| NOT | A | — | Y_NOT |
| XOR | A | B | Y_XOR |
| NAND | A | B | Y_NAND |
| NOR | A | B | Y_NOR |

Expected values are in section 4.7. Complete this separate actual-observation record after running the circuit; a dash means not yet observed, never a passing result.

| A | B | Observed AND | Observed OR | Observed XOR | Observed NAND | Observed NOR | Evidence ID |
|---|---|---|---|---|---|---|---|
| 0 | 0 | — | — | — | — | — | — |
| 0 | 1 | — | — | — | — | — | — |
| 1 | 0 | — | — | — | — | — | — |
| 1 | 1 | — | — | — | — | — | — |

| A | Expected NOT | Observed NOT | Evidence ID |
|---|---|---|---|
| 0 | 1 | — | — |
| 1 | 0 | — | — |

Record each of the 22 unique comparisons as matched, mismatched or pending in your notes. All 22 must match. A screenshot alone does not establish that the other cases were run. Preserve the saved circuit and a complete observation record.

### 9.2 Activity B — NAND-only OR and independent NOR-only AND (8 row checks)

**Guided NAND-only OR:** in a fresh circuit, place A, B, N1, N2, N3 (all NAND), a direct OR gate as a separate reference and two output probes. Connect A to both N1 inputs and B to both N2 inputs. Connect N1.out and N2.out to different N3 input ports. Connect A and B separately to the reference OR. Observe `Y_DERIVED` and `Y_REFERENCE` independently; optional probes on P and Q aid diagnosis. Do not join the reference and derived outputs. Save and test 00,01,10,11. Both results must equal the expected OR output on all four rows.

**Independent NOR-only AND:** without copying the guided schematic, reconstruct the circuit from your own derivation in section 6.5. Use only NOR gates in the derived network. A direct AND is allowed as a separate reference circuit, not inside the NOR-only implementation. Connect both networks to the same A and B pins and use separate output probes. Run all four cases. If you need the solution or intervention, record score 1, practice with a fresh arrangement, and later repeat independently.

| Test ID | A | B | Expected OR | Observed NAND-only OR | Observed direct OR | Expected AND | Observed NOR-only AND | Observed direct AND | Evidence ID(s) |
|---|---|---|---|---|---|---|---|---|---|
| U00 | 0 | 0 | 0 | — | — | 0 | — | — | — |
| U01 | 0 | 1 | 1 | — | — | 0 | — | — | — |
| U10 | 1 | 0 | 1 | — | — | 0 | — | — | — |
| U11 | 1 | 1 | 1 | — | — | 1 | — | — | — |

There are four required OR row checks and four required AND row checks. A row passes for its construction only if both derived and reference observations equal the expected value. Comparing two wrong outputs is not a successful verification. Explain why XOR cannot replace OR in the 11 case.

### 9.3 Activity C — three-input decision circuit (8 checks)

Build the topic 03 decision rule `F=(A∧B)∧¬E`. It is a toy rule, not a safety controller. Place three one-bit pins A, B and E, two AND gates and one NOT gate. Wire A and B to separate G1 AND inputs; wire E to G2 NOT; wire G1.out (T) and G2.out (U) to the two G3 AND inputs. Connect separate probes for T, U and F. Save the design. Test all eight rows, setting inputs explicitly in ABE order and observing after settling. T and U are useful diagnostics; the required eight row checks are for F, with correct intermediate reasoning.

| A | B | E | T expected | U expected | F expected | T observed | U observed | F observed | Evidence ID |
|---|---|---|---|---|---|---|---|---|---|
| 0 | 0 | 0 | 0 | 1 | 0 | — | — | — | — |
| 0 | 0 | 1 | 0 | 0 | 0 | — | — | — | — |
| 0 | 1 | 0 | 0 | 1 | 0 | — | — | — | — |
| 0 | 1 | 1 | 0 | 0 | 0 | — | — | — | — |
| 1 | 0 | 0 | 0 | 1 | 0 | — | — | — | — |
| 1 | 0 | 1 | 0 | 0 | 0 | — | — | — | — |
| 1 | 1 | 0 | 1 | 1 | 1 | — | — | — | — |
| 1 | 1 | 1 | 1 | 0 | 0 | — | — | — | — |

Explain why E=1 forces F=0, regardless of A and B. The only asserted row is 110. Do not test a physical emergency-stop mechanism.

### 9.4 Optional extension — four-bit XOR

If your simulator supports bitwise gates, build a separate circuit with two four-bit inputs, a two-input XOR configured for four data bits, and a four-bit output. Predict A=1010, B=1100 before entering them; expected 0110. Toggle one position and explain why only its corresponding output bit changes after settling. If the pin displays hexadecimal, choose binary or convert values using topic 02; record the representation. This is introductory practice, not part of the mandatory 38 checks.

## 10. Evidence collection, fault diagnosis and remediation

In `learning-notes.md` under L04, record your own explanations, port maps, expected calculations, actual observations, tool/version, circuit revision, evidence references, discrepancies and mastery score. Keep files in an authorized local workspace and protect personal information. Do not manufacture screenshots or mark a test passed without actual observations. Store the initial failing evidence and corrected run separately; do not erase or overwrite the failure.

| Run ID / revision | Input vector | Signal / width | Expected | Observed | Verdict | Evidence ID / path | Notes |
|---|---|---|---|---|---|---|---|
| — | — | — | — | — | Pending | — | — |

The following debugging workflow is reusable:

1. Reproduce the mismatch with a single explicit input vector, not random clicking. Record the expected and observed values.
2. Check the specification and truth table independently. A faulty expectation is also a defect.
3. Inspect input pins at their source, bit widths, port count, inversion settings, wire endpoints and junctions. Ensure the circuit is stable before reading the output.
4. Trace intermediate signals in dependency order. The first divergence narrows the likely defect. A suspected cause is not established until tested.
5. Change one relevant configuration or wire in a new revision, retest the failing vector and then rerun every required input row for the affected circuit. Compare and preserve both runs.

| Symptom | Possible cause | Safe diagnostic action |
|---|---|---|
| OR produces 0 for 11 | XOR or extra inversion used | Check gate name and inversion settings; test all four rows |
| NAND and AND always match | Unexpected inversion or wrong component | Compare 00 and 11 and inspect output bubbles/settings |
| NOR-only AND fails for 11 | Inverter stage incorrectly connected | Inspect P and Q; both must be 0 for 11 |
| Signal is floating/unknown/error | Unconnected port, missing driver, conflict, or invalid setting | Inspect actual wires and configured input count; do not interpret unknown as 0 |
| Tool reports width mismatch | Different data widths on source and receiving port | Read both attributes; set all primitive ports to one bit; do not silently truncate |
| T or U correct but F wrong | Fault at final AND or its receiving wires | Probe both G3 input ports and check output settings |
| Inputs appear to change together | Accidental junction between independent signals | Inspect and separate routes in a disposable copy; test 01 and 10 |

**Independent diagnosis drill (simulation only):** save a separate copy of a working one-bit gate design. Change a receiving gate data width to four while leaving its sources at one, if the tool permits. Predict incompatibility; inspect the reported symptom rather than assuming a particular wire color. Do not force a conversion. Restore the receiving gate to one bit, verify all intended connections and repeat all cases. If the tool prevents the mismatch, record the refusal and explain why the design is invalid. Alternatively disconnect an intended input in a disposable copy and inspect the connection and strict undefined-input behavior; the tool may ignore the disconnected port under some settings, so verify the port count and actual topology, not merely an expected error symbol. Never deliberately short independent active outputs. Keep evidence of the fault, diagnosis and corrected revision.

## 11. Engineering applications, trade-offs and common mistakes

At the hardware level, logic gates combine to create routing and decoding circuits, arithmetic units and state-control networks. The next lesson distinguishes circuits that compute solely from inputs from circuits with stored state. Later modules explain how those circuits become registers, datapaths and processor execution mechanisms. This lesson does not design a complete CPU.

| Downstream discipline | Why these concepts matter |
|---|---|
| Software Engineering | Precise Boolean predicates, logical testing, bitwise operations; software evaluation order and types require their own semantics |
| Data Engineering | Filter composition, conditions, bit masks and understanding that missing/unknown data is not automatically Boolean false |
| DevOps/SRE | Explicit health and deployment conditions, test coverage and diagnosing dependencies without confusing software logic with a physical circuit |
| Machine Learning / Deep Learning | Understanding that numeric computation eventually uses physical digital circuitry; Boolean gates are not the same as trained neurons |
| AI Infrastructure | Hardware abstraction, bit-level operations, and later reasoning about datapath width, switching and hardware limitations |
| AI Engineering | Precisely specified deterministic guard conditions and regression tests; toy Boolean circuits do not establish production AI safety |

Common errors to eliminate:

- Confusing inclusive OR and XOR at 11; evaluate both explicitly.
- Reading a truth table as a time sequence; it enumerates independent combinations, not clock cycles.
- Adding binary digits arithmetically when the rule is logical OR; `1∨1=1`.
- Treating a bubble as a connection point or forgetting that an inverted output already includes NOT.
- Mistaking tied inputs from one source for tied outputs from different sources.
- Assuming a gate icon specifies actual transistor count or measured latency.
- Assuming universal gates are always the fastest or smallest choice.
- Leaving unused ports unconnected and relying on simulator defaults.
- Marking a test as passed merely because the expected answer is known.

## 12. Practice, independent mastery and completion

Attempt all questions before opening answers. Use paper for calculations and the graphical simulator for the required practical checks.

### 12.1 Formative exercises

1. Name the gate that produces 0 only for input 11. Name the gate that produces 1 only for input 00.
2. For A=1, B=0, calculate all six outputs (NOT uses A).
3. Draw a two-input OR and a NOR using the symbol descriptions. Label ports and explain the output bubble.
4. Evaluate `¬(A∧B) ∧ (A∨B)` for all four combinations. Which primitive function is equivalent?
5. Rewrite NOT and AND with NAND only. Explain the number of gate instances.
6. Rewrite NOT and OR with NOR only. Explain the signal that feeds both ports of the second gate.
7. At four-bit width, compute XOR and NAND of A=`0011`, B=`0101`.
8. A gate has two input ports, each four bits wide. State its fan-in and input-vector width, then explain why they differ.
9. A circuit claims to implement OR using NAND. Its outputs in binary-counting order are 0,1,1,0. Which known primitive has this pattern, and which test disproves OR?
10. Explain why a successful functional truth table cannot establish physical power consumption or propagation delay.

<details>
<summary>Formative answer key</summary>

1. NAND; NOR.
2. AND=0, OR=1, NOT=0, XOR=1, NAND=1, NOR=0.
3. OR has two receiving ports and one output; NOR has the same OR shape with output inversion. The bubble means complement the underlying result. Verify your chosen representation against component help.
4. Rows 00,01,10,11 give 0,1,1,0. For 00 the second factor is 0; for 01 and 10 both factors are 1; for 11 the first factor is 0. Thus XOR.
5. NOT is `N(A,A)` (one instance); AND is `N(T,T)` with `T=N(A,B)` (two instances).
6. NOT is `R(A,A)`; OR is `R(T,T)` with `T=R(A,B)`; T is one source driving two separate input ports.
7. XOR=`0110`, AND=`0001`, therefore NAND=`1110`.
8. Fan-in two; width four per vector. Port count and bits per port are separate interface properties.
9. XOR; the 11 case should be 1 for OR but is 0.
10. The table specifies stable logical outputs only. Physical delay and energy depend on implementation and operating conditions, not solely on a Boolean function.

</details>

### 12.2 Fresh independent reasoning assessment

Without using the preceding examples, derive a gate circuit for `Y=(A⊕B) ∧ ¬C`. Declare every input and output width, give a port map and enumerate all eight cases. Explain the distinction between the XOR and OR alternatives for A=B=1, C=0. Separately reconstruct the NAND-only OR and NOR-only AND from the laws of topic 03 rather than copying the drawings. Finally, describe how you would diagnose a one-bit/four-bit width mismatch and an unintended input inversion. The fresh task supplements the required practical tests; it does not replace them.

<details>
<summary>Fresh assessment reference — check after independent attempt</summary>

Let P=A⊕B, Q=¬C, Y=P∧Q. Use G1=XOR with A and B, G2=NOT with C, and G3=AND with P and Q. All ports are one bit. The two intermediate outputs are separate signals.

| A | B | C | P | Q | Y |
|---|---|---|---|---|---|
| 0 | 0 | 0 | 0 | 1 | 0 |
| 0 | 0 | 1 | 0 | 0 | 0 |
| 0 | 1 | 0 | 1 | 1 | 1 |
| 0 | 1 | 1 | 1 | 0 | 0 |
| 1 | 0 | 0 | 1 | 1 | 1 |
| 1 | 0 | 1 | 1 | 0 | 0 |
| 1 | 1 | 0 | 0 | 1 | 0 |
| 1 | 1 | 1 | 0 | 0 | 0 |

For 110 the XOR version gives 0; replacing XOR with OR gives 1. Universal-gate reconstructions must use the same algebraic equivalences as section 6, with separate stages and a single driver for each signal. Diagnose a width mismatch by examining both endpoints' declared widths; diagnose an inversion by checking the component name, bubbles, negate-input attributes and intermediate expected values. Preserve failed evidence and rerun all affected rows after correction.

</details>

### 12.3 Mandatory mastery gate (roadmap contract)

| Criterion | Required evidence | Result / score (learner fills) |
|---|---|---|
| Primitive gate functions | 20 two-input outputs plus 2 NOT outputs, all 22 correct | Pending |
| NAND-only OR | All 4 rows agree with direct OR and expected truth table | Pending |
| NOR-only AND | Independently constructed; all 4 rows agree with direct AND and expected truth table | Pending |
| Three-input rule | All 8 F rows correct, with intermediate reasoning | Pending |
| Explanation and diagnosis | Independently recognize symbols and ports, explain XOR vs OR at 11, diagnose a width/connection mismatch and describe correction | Pending |

Total required functional observations: 22 + 4 + 4 + 8 = 38 checks at the stated case granularity. The reference probes and intermediate traces are supporting evidence, not additional required case counts. Every required comparison must match and the explanation criteria must reach score 2 independently. The score is not an average: a failed criterion cannot be compensated by another. Safety and evidence-integrity vetoes must both be cleared. A simulation that has not been performed remains pending, even if all paper predictions are correct.

If a required result fails, revisit the appropriate subsection and use a corrected revision. After guided support, repeat with a fresh independent reconstruction and all required rows; retain prior failed records. Record final status, evidence IDs, remaining issues and next action in `learning-notes.md` L04. Do not proceed on an unresolved prerequisite or falsely claim mastery.

## 13. Summary and handoff

You have learned how Boolean functions become functional digital circuit components. AND requires both inputs, OR at least one, NOT reverses one bit, XOR identifies differing bits, NAND negates AND and NOR negates OR. Acyclic combinations of these gates implement more complex Boolean functions; NAND and NOR alone are each universal for combinational Boolean functions. Functional correctness requires testing all allowed input patterns in these small circuits, keeping predictions separate from observations, checking interfaces and preserving reproducible evidence. Physical electrical and timing behavior remains outside the ideal functional model.

**Next topic:** [05-combinational-versus-sequential-logic.md](05-combinational-versus-sequential-logic.md). You will learn why a combinational circuit's settled output depends on current inputs, while a sequential system has stored state and may depend on past events. Only advance after the current gate is satisfied.
