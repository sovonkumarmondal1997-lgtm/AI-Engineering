# 06 — Multiplexers, Decoders and Encoders

**Version:** 1.0 | **Level:** Beginner — Stage 0 | **Lesson:** L06

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C02-Computer Hardware and Processor Architecture/`  
**Module:** `03-Digital-Logic-and-Computer-Building-Blocks/`

**Previous:** [05-combinational-versus-sequential-logic.md](05-combinational-versus-sequential-logic.md)  
**Next:** [07-half-adders-full-adders-and-binary-arithmetic.md](07-half-adders-full-adders-and-binary-arithmetic.md)

## 1. Introduction: choosing a path for information

In the earlier lessons you learned how electrical signals represent bits, how gates implement Boolean rules, and how combinational circuits differ from circuits that remember state. Now imagine a computer with two available values. A control signal must decide which value should travel to a particular component. Alternatively, a two-bit number might need to select exactly one of four destinations, or four request lines might need to be represented by a two-bit index. These are three different problems, solved by a multiplexer, decoder and encoder respectively.

A **multiplexer (MUX)** chooses which data input appears at a common output. A **decoder** translates a binary index into a set of selection signals. An **encoder** translates an active input's position into a binary index under an explicit input contract. The circuits in this lesson are combinational: after the signals settle, their outputs depend on current valid binary inputs, not on a stored previous selection.

These building blocks are useful because computers must not only calculate values but also decide where to send them and which components may act. In the later ALU (arithmetic logic unit), a MUX selects an arithmetic or logical result. In register circuits, selection and enable signals control which value may be stored at an update event. In memory systems, address decoding helps select resources. Here we learn the small functional blocks, not the full processor or memory architecture.

## 2. Readiness, objectives and learning depth

Review topics 03–05 before beginning: Boolean AND, OR, NOT, XOR, truth tables, gate construction, signal width, and combinational versus sequential behavior. Recall binary place value from Module 02. Complete earlier applicable mastery gates; reading a solution is not mastery evidence.

### 2.1 Quick diagnostic (attempt first)

1. Convert `10` and `11` from two-bit binary to decimal.
2. Enumerate all four patterns of two independent bits.
3. Evaluate `¬0`, `1 ∧ 0`, and `1 ∨ 0`.
4. How many rows does a truth table with three independent binary inputs require?
5. Does a settled AND gate need the preceding input values to compute its result? Explain.
6. Explain why a four-bit wire group cannot be connected directly to a one-bit gate input without a defined width conversion or bit selection.

**Key:** 2 and 3; `00, 01, 10, 11`; 1, 0, 1; eight; no, the stable output follows current inputs; the interfaces represent different numbers of bits, so an explicit matching connection is necessary. Correct any missed item using fresh examples.

### 2.2 Outcomes

By the end, independently:

- Derive the one-bit 2-to-1 MUX expression and verify all eight input patterns against its selector rule.
- Explain a four-bit data MUX and a four-way selection with two selector bits.
- Derive and build a 2-to-4 active-high decoder without an enable input; verify all four output vectors.
- Derive a one-hot 4-to-2 encoder with a separate `valid` output; verify all 16 input patterns, including invalid ones.
- Explain the difference between ordinary one-hot and priority encoding, and why a raw binary output alone cannot indicate validity.
- Build, test, document and troubleshoot circuits in an authorized graphical simulator; distinguish expected results from actual observations.

### 2.3 Depth boundaries

**M (master):** the interfaces, expressions, hand calculations, exhaustive small truth tables and simulations above. **I (introductory):** priority encoding, demultiplexing, wider MUX trees, timing and hardware-resource trade-offs. **D (deferred):** electrical bus arbitration, detailed decoder timing implementation, transistor-level optimization, hardware description languages (HDLs), physical experiments and full processor control. No programming, paid service, FPGA board or real electronics is required.

## 3. Notation and interface contracts

A signal name labels a value at a point in a circuit. A **port** is an interface through which a component receives or produces a signal. A **bus** groups several signals into a vector. A four-bit data bus is written `D[3:0]`; the most significant bit (MSB) is on the left and the least significant bit (LSB) on the right. `D0` in a MUX names its input number zero; it is not necessarily bit zero of a bus. To name bit zero of that port use `D0[0]`.

| Notation | Meaning |
|---|---|
| `¬A` | NOT A |
| `A ∧ B` | A AND B |
| `A ∨ B` | inclusive OR |
| `A ⊕ B` | two-input XOR |
| `S` | selector in the 2-to-1 MUX |
| `S1,S0` | selector bits, MSB then LSB, in the 4-to-1 MUX |
| `B1,B0` | decoder's two-bit index |
| `D3D2D1D0` | decoder's ordered four-output vector |
| `I3I2I1I0` | encoder's ordered four-input vector |
| `E1E0` | raw encoder output code |
| `valid` | one-bit indicator that exactly one encoder input is asserted |
| `X` in observations | unknown/unresolved; never silently replace with 0 |

**Active-high** means that a signal is asserted when its logical value is 1. Active-low interfaces exist but are not used in the decoder and encoder contracts here. A logical 1 does not specify a particular voltage; that was the subject of topic 01. A **one-hot** vector has exactly one 1 and all remaining bits 0. `0001` and `1000` are one-hot; `0000` and `0011` are not. A **binary index** is a binary value identifying a numbered choice. It is not a one-hot vector.

All drawings below are functional illustrations, not physical wiring schematics. Arrows represent information flow, bracketed names indicate functional blocks, and every separately named input denotes a distinct port. Evaluate stable binary inputs after settling. `+` in ordinary arithmetic denotes addition, not OR. No clock is required for the circuits in this lesson.

## 4. Multiplexers (MUX)

### 4.1 The 2-to-1 one-bit MUX

Suppose two one-bit values `D0` and `D1` are available and a single control bit `S` determines which one reaches the output `Y`. If `S=0`, choose D0; if `S=1`, choose D1. The selector is a control input rather than another data value. Even if both data inputs are 1, the MUX output is 1, not the arithmetic sum 2.

```text
D0 (1 bit) ---> [ D0       ]
D1 (1 bit) ---> [ D1  MUX  ] ---> Y (1 bit)
S  (1 bit) ---> [ SEL      ]
```

The interface has three independent binary inputs and one output. There are `2^3=8` possible rows. Construct two terms: one should pass D0 when S is 0, the other should pass D1 when S is 1. An AND with 0 blocks a bit; an AND with 1 passes it unchanged. NOT S is 1 exactly when S is 0. Combine the two terms using OR:

`L = ¬S ∧ D0`  
`H = S ∧ D1`  
`Y = (¬S ∧ D0) ∨ (S ∧ D1)`

The original functional diagram is:

```text
D0 ---> [AND with ¬S] --\
                          [OR] ---> Y
D1 ---> [AND with S ] --/
```

The diagram abbreviates the two AND input ports. Wire `¬S` and `D0` to separate ports of the first AND; wire `S` and `D1` to separate ports of the second AND. Connect each AND output to its own OR input. The NOT gate creates the complement of S. Never join the two AND outputs directly.

### 4.2 Derive the rule and evaluate it step by step

For `S=0`, `¬S=1`. Thus `L=1 ∧ D0=D0` and `H=0 ∧ D1=0`. The output is `D0 ∨ 0=D0`. For `S=1`, `¬S=0`, so `L=0` and `H=D1`. The output is `0 ∨ D1=D1`. This proves the expression implements the selector rule for all binary data inputs.

Worked case: S=1, D0=1, D1=0. First compute ¬S=0; then L=0∧1=0 and H=1∧0=0; finally Y=0∨0=0. Although D0 is 1, the selected input D1 is 0. A correct MUX therefore outputs 0.

### 4.3 Original truth table

| S | D0 | D1 | Y |
|---|---|---|---|
| 0 | 0 | 0 | 0 |
| 0 | 0 | 1 | 0 |
| 0 | 1 | 0 | 1 |
| 0 | 1 | 1 | 1 |
| 1 | 0 | 0 | 0 |
| 1 | 0 | 1 | 1 |
| 1 | 1 | 0 | 0 |
| 1 | 1 | 1 | 1 |

Read the rows in ascending order of the input tuple S,D0,D1. For a second independent check, compute Y by looking up the selected data bit instead of evaluating the gate formula. Both methods must agree.

### 4.4 Wider data buses

A 2-to-1 four-bit MUX has two four-bit data inputs and one four-bit output, but still only one selector bit. For each bit position i (0 through 3), `Y[i]=(¬S ∧ D0[i]) ∨ (S ∧ D1[i])`. The same S drives all four bit-selection circuits. It selects an entire vector; it does not select a different source independently for each bit.

```text
D0[3:0] ---> [ D0            ]
D1[3:0] ---> [ D1  MUX (4b)  ] ---> Y[3:0]
       S ---> [ SEL           ]
```

`4b` means four data bits. If D0=`1010` and D1=`0101`, then:

| S | D0 | D1 | Y |
|---|---|---|---|
| 0 | 1010 | 0101 | 1010 |
| 1 | 1010 | 0101 | 0101 |

For example at S=1, bit 3 is selected from D1[3]=0, bit 2 from D1[2]=1, bit 1 from D1[1]=0 and bit 0 from D1[0]=1. Reassemble them in MSB-to-LSB order to obtain `0101`. No arithmetic or carry takes place.

### 4.5 Four data inputs: 4-to-1 MUX

One binary selector bit distinguishes two choices. Two selector bits distinguish four choices because `2^2=4`. With `S1` as MSB and `S0` as LSB, the selection index is `2 × S1 + S0` in ordinary arithmetic. Define four data ports D0 through D3, each with the same width.

| S1S0 | Index | Selected input |
|---|---:|---|
| 00 | 0 | D0 |
| 01 | 1 | D1 |
| 10 | 2 | D2 |
| 11 | 3 | D3 |

A 4-to-1 one-bit MUX has the following expression:

`Y = (¬S1 ∧ ¬S0 ∧ D0) ∨ (¬S1 ∧ S0 ∧ D1) ∨ (S1 ∧ ¬S0 ∧ D2) ∨ (S1 ∧ S0 ∧ D3)`

Each term contains one unique selector pattern. Exactly one selector condition is true, and the associated AND term passes its data value. When S1S0=10, the first, second and fourth conditions are false and the third is true, so Y=D2. The same principle extends bit by bit to buses. More generally, k selector bits address `2^k` choices for a fully populated binary MUX; the selector width and data width are independent.

A useful alternate organization uses three 2-to-1 MUXes:

```text
D0,D1 ---> [MUX A; SEL=S0] ---> L
D2,D3 ---> [MUX B; SEL=S0] ---> H
L,H   ---> [MUX C; SEL=S1] ---> Y
```

D0 and L occupy input 0 of their respective MUXes; D1 and H occupy input 1. For S1S0=11, MUX A selects D1, MUX B selects D3, and MUX C selects H=D3. For 01, MUX C selects L=D1. The first stage contains two parallel selectors; the second stage selects between their outputs. This is a functional design, not a statement about an actual chip's internal implementation or delay.

## 5. Decoders

### 5.1 From a binary index to one-hot selection

A 2-to-4 decoder receives a two-bit index and asserts the corresponding one of four output lines. Our decoder has no enable port, uses active-high outputs and requires both index bits to be stable valid binary values. It asserts exactly one output in this contract. The index `10` represents decimal 2, so D2=1 and all other outputs are 0.

```text
B1 (MSB) ---> [ B1   2-to-4 decoder  ] ---> D3
B0 (LSB) ---> [ B0                   ] ---> D2
              [                      ] ---> D1
              [                      ] ---> D0
```

These are four separate one-bit outputs; the vertical drawing order is just a presentation choice. When writing a combined vector, use `D3D2D1D0`.

### 5.2 Derive the four expressions

Use the truth-table-to-expression method from topic 03. To detect index 00, both B1 and B0 must be zero; use the AND of their complements. To detect 01, require B1=0 and B0=1. For 10, require B1=1 and B0=0. For 11, both must be 1.

| Output | Matching input | Boolean expression |
|---|---|---|
| D0 | 00 | `¬B1 ∧ ¬B0` |
| D1 | 01 | `¬B1 ∧ B0` |
| D2 | 10 | `B1 ∧ ¬B0` |
| D3 | 11 | `B1 ∧ B0` |

A gate construction requires two NOT gates and four two-input AND gates. The complements are reusable. For B1=1,B0=0, the complemented values are 0 and 1. D0=0∧1=0; D1=0∧0=0; D2=1∧1=1; D3=1∧0=0. Concatenate in the declared order to get `0100`.

### 5.3 Original decoder table

| B1B0 | D3D2D1D0 |
|---|---|
| 00 | 0001 |
| 01 | 0010 |
| 10 | 0100 |
| 11 | 1000 |

An independent correctness check is to convert the input to an index k, then expect a four-bit vector representing the integer `2^k`. For k=3 this is 8, or `1000`. The invariant is exactly one asserted output for each stable binary input. It is not a guarantee that real outputs are glitch-free during transitions. No real memory write-enable should be designed from this toy circuit alone.

### 5.4 Selection, enables and demultiplexing (introductory)

A decoder can help select a register or operation. The full design may combine the selection signal with a separate write permission and an appropriate clocked storage element. This lesson's decoder itself does not store anything or perform a write. Some decoder components include an enable port or active-low outputs. Read the component's contract before applying this table to another device.

A demultiplexer (DEMUX) routes one data value to a selected output. For an active-high one-bit DEMUX with unselected outputs defined as 0, let `W` be its data input. With the decoder conditions above, each output is `Yk = W ∧ Dk`. For W=0 all outputs are 0, regardless of index. For W=1 the selected output is 1, so its behavior matches our active-high decoder. That equivalence holds only for the specified polarities and unselected-output behavior. An optional simulation appears later.

## 6. Encoders

### 6.1 One-hot 4-to-2 encoder: define the input contract first

Our encoder takes four one-bit input lines I3,I2,I1,I0. Exactly one input must be 1 for its index to be meaningful. The output has two code bits E1,E0 and a separate one-bit `valid` flag. This validity flag is not an optional detail: it distinguishes a meaningful index from a raw code obtained from invalid inputs.

```text
I3 ---> [ I3                     ] ---> E1 (MSB)
I2 ---> [ I2   one-hot 4-to-2    ] ---> E0 (LSB)
I1 ---> [ I1   encoder           ] ---> valid
I0 ---> [ I0                     ]
```

If only I0 is high, the input vector is `0001` and index 0 has code `00`. If only I2 is high, vector `0100` produces `10`. The position of the asserted line, not the numerical value of the four-bit vector, determines the binary index.

### 6.2 Derive the code equations

On valid one-hot inputs E1=1 only for index 2 or 3, and E0=1 only for index 1 or 3. Thus use two OR gates:

`E1 = I2 ∨ I3`  
`E0 = I1 ∨ I3`

These formulas always produce raw bits for stable binary inputs, but their interpretation as an index requires `valid=1`. For input `0100`, I3=0,I2=1,I1=0,I0=0: E1=1∨0=1 and E0=0∨0=0, code `10`. For `1000`, E1=0∨1=1 and E0=0∨1=1, code `11`. For `0001`, both OR gates output 0. Notice that I0 is not needed by the raw code equations, but is essential to the validity logic.

### 6.3 Derive the exactly-one validity flag

Define terms T0 through T3, each true for a different legal input:

`T0 = ¬I3 ∧ ¬I2 ∧ ¬I1 ∧ I0`  
`T1 = ¬I3 ∧ ¬I2 ∧ I1 ∧ ¬I0`  
`T2 = ¬I3 ∧ I2 ∧ ¬I1 ∧ ¬I0`  
`T3 = I3 ∧ ¬I2 ∧ ¬I1 ∧ ¬I0`  
`valid = T0 ∨ T1 ∨ T2 ∨ T3`

These terms are mutually exclusive. Each includes one asserted input and the negations of the other three. Any vector with no 1s or two or more 1s makes every term false. Build the validity network with four NOT gates, four four-input AND gates, and one four-input OR gate. If only two-input gates are available, cascade three two-input ANDs for each term and three two-input ORs to combine the terms. Parentheses may make grouping explicit. The result is the same Boolean function after settling, though depth may differ.

A separate mathematical check is to count asserted inputs using ordinary integer addition: `count = I3 + I2 + I1 + I0`. `valid=1` if and only if count equals 1. This is a reference test, not a requirement to build an arithmetic adder. A four-input XOR is not an exactly-one detector: three asserted bits can have odd parity and incorrectly yield 1. Do not substitute XOR for this validity contract.

### 6.4 Full encoder table (all 16 patterns)

The code column shows the **raw** equations even for invalid inputs. A dash in the interpreted index column means no index may be consumed.

| I3I2I1I0 | Count | Raw E1E0 | valid | Interpreted index |
|---|---:|---|---:|---|
| 0000 | 0 | 00 | 0 | — |
| 0001 | 1 | 00 | 1 | 0 |
| 0010 | 1 | 01 | 1 | 1 |
| 0011 | 2 | 01 | 0 | — |
| 0100 | 1 | 10 | 1 | 2 |
| 0101 | 2 | 10 | 0 | — |
| 0110 | 2 | 11 | 0 | — |
| 0111 | 3 | 11 | 0 | — |
| 1000 | 1 | 11 | 1 | 3 |
| 1001 | 2 | 11 | 0 | — |
| 1010 | 2 | 11 | 0 | — |
| 1011 | 3 | 11 | 0 | — |
| 1100 | 2 | 11 | 0 | — |
| 1101 | 3 | 11 | 0 | — |
| 1110 | 3 | 11 | 0 | — |
| 1111 | 4 | 11 | 0 | — |

Worked invalid case `0011`: two inputs are asserted, I1=I0=1. E1=0∨0=0, E0=1∨0=1, so raw E=`01`. But each exactly-one term is false; for T1, ¬I0=0, and for T0, ¬I1=0. Thus valid=0, and the index must be rejected. For `0000`, raw E=`00`, valid=0. For `0001`, raw E=`00`, valid=1. The same raw code has two different meanings depending on validity.

**Important:** invalid in this table means a known binary pattern that violates the exactly-one precondition. It is different from an unresolved or floating simulator signal. If an input is unknown, do not claim a valid result simply because the displayed raw bits happen to resemble a code; mark the observation unresolved and fix the test setup.

### 6.5 Encoder versus priority encoder (introductory)

A priority encoder intentionally resolves multiple simultaneous requests according to an ordering policy. Suppose a hypothetical priority encoder ranks I3 highest and I0 lowest, and its valid flag means at least one request. For `0011` it would choose index 1 (`01`) and report valid=1. Our one-hot encoder reports valid=0 for that same pattern. For `1010` the priority design selects index 3 (`11`), whereas our raw equations yield `11` with valid=0. A priority encoder is therefore not a substitute for the required circuit. Actual components may use other priorities, polarities and enable conventions. Detailed arbitration and priority design are deferred.

### 6.6 Decoder–encoder round trip

Connect D0 to I0, D1 to I1, D2 to I2, D3 to I3. For all four binary indices, the decoder produces a legal one-hot vector and the encoder returns the original two-bit index, with valid=1.

| B1B0 | D3D2D1D0 = I3I2I1I0 | Raw E1E0 | valid |
|---|---|---|---|
| 00 | 0001 | 00 | 1 |
| 01 | 0010 | 01 | 1 |
| 10 | 0100 | 10 | 1 |
| 11 | 1000 | 11 | 1 |

The reverse direction (encoder followed by decoder) reconstructs the original vector only when it was legal one-hot. Example: `0011` encodes raw `01`, valid=0; decoding `01` produces `0010`, losing the fact that I0 was also asserted. Never discard the validity flag or treat these functions as unrestricted mathematical inverses.

## 7. Comparison and engineering applications

| Block | Data/control contract in this lesson | Result | Example use |
|---|---|---|---|
| MUX | Two equal-width data inputs and one selector | Selected data | Choose an ALU result or register input |
| Decoder | Two-bit index | Four active-high one-hot selection signals | Select a register or logical resource |
| Encoder | Four one-hot lines | Two-bit raw index plus exactly-one valid | Encode a selected position |
| DEMUX (I) | One data input and two-bit selector | Four output lines, selected line carries data | Route a signal to one destination |

A MUX chooses *what data* to pass; a decoder identifies *which selection line* to assert; an encoder identifies *which line* is asserted under a stated precondition. A decoder used together with AND gating and OR combining can express a MUX. These are related building blocks, not interchangeable interfaces.

### 7.1 Downstream relevance

- **Computer architecture:** operation selectors choose one ALU result; decoding and selection participate in control and address interpretation. Detailed CPU instruction decoding belongs to Module 04, not this lesson.
- **Software engineering:** conditional selection and explicit validity checks resemble hardware selection contracts at an abstract level. A software `if` is not literally a hardware MUX in every compiled implementation.
- **Data engineering:** explicit routing and validity checks are useful analogies for selecting processing paths and rejecting malformed data. These circuits do not themselves implement a data pipeline.
- **DevOps, platform engineering and SRE:** preconditions, deterministic routing, negative tests and documented failures are transferable engineering habits; hardware propagation delay is not service latency.
- **Machine learning and AI infrastructure:** computation devices use digital selection networks within datapaths. Model routing or one-hot categorical features are conceptual analogies, not proof that a learned model or accelerator has this exact circuit. Detailed accelerator architecture and performance analysis are deferred.

### 7.2 Trade-offs and limitations

Wider data buses generally require more routing resources for a bitwise implementation. More choices may require larger gates or cascaded selection stages; either may affect area, fan-out and propagation delay. A single selector may feed many bit slices, increasing its load in real hardware. An exactly-one validity network costs extra logic but prevents downstream consumers from silently interpreting invalid codes. A priority encoder intentionally trades rejection of multiple inputs for a deterministic choice policy; which policy is correct depends on requirements. Functional equivalence alone does not establish equivalent timing, energy or silicon area. During input transitions, intermediate values can appear before the logic settles. Do not infer electrical margins, physical speed or glitch-free behavior from this simulator exercise.

## 8. Practical preparation and safety

Read [Labs/README.md](Labs/README.md) before simulation. Use an authorized local copy of Logisim-evolution or an equivalent graphical tool implementing the same functional contracts. Paper, pencil and a local text editor are sufficient for the theoretical part. Check the installed version's help, supported platform and component options. Record the simulator version and operating system. No paid compute, external service, accounts, administrator-level actions just for this lab, or physical electrical equipment is required. Do not open or probe powered hardware.

Use a disposable working location permitted by the module's safety policy; save circuit revisions separately from original instructional documents. Do not create additional curriculum files or rename the original tree. Your circuit files and observation notes are learner evidence in the approved work area, not new required syllabus files. Use synthetic bit patterns only. Do not include personal identifiers in evidence.

Preflight checklist:

- The tool opens an empty circuit and lets you save and reopen a test design.
- Input pins can be set to known 0/1 values; output indicators can be read in binary.
- Gates have explicit input counts and one-bit data widths for scalar circuits.
- Input and output direction, selector width, data width, enable polarity, and port mapping are checked in installed component help.
- All intended ports are connected; no two independent drivers share a net. A branch from one driver to multiple receivers is allowed in the functional model.
- A multi-bit connection uses a matching bus width; where needed, use a splitter configured with explicit bit mapping.
- Do not assume unconnected inputs are zero. Fix unknown, floating or error indications before accepting results.

The graphical simulator may model discrete logic and some timing behavior; it does not substantiate actual voltage, current, transistor behavior, or physical timing sign-off. No live observation is supplied below. If simulation is unavailable, complete hand calculations, mark practical tests pending, and do not award practical mastery.

## 9. Guided simulation sequence

### 9.1 Gate-built MUX and configured MUX comparison

1. Start a disposable combinational circuit and place three one-bit input pins labeled `S`, `D0`, `D1`. Set them to known values. Add one NOT, two AND gates and one OR; ensure both AND gates and the OR have two input ports. Add a one-bit output indicator `Y_gate`.
2. Connect S to NOT and also branch S to the second AND. Label the NOT output `notS`. Connect `notS` and D0 to the first AND. Connect S and D1 to the second AND. Keep D0 and D1 separate.
3. Connect the two AND outputs to different OR input ports. Connect the OR output to `Y_gate`. Check the wiring against the formula in Section 4.
4. Place a configured Multiplexer from the simulator's selection/plexers library. Set selector width to 1 and data width to 1. Disable the optional enable port if supported, or explicitly assert it with the proper one-bit constant after checking its active polarity. Our functional contract is always enabled. Connect D0 to its input 0, D1 to input 1, and S to the selector. Do not infer port numbers from orientation; verify with a distinguishing pair D0=0, D1=1 and toggle S.
5. Connect a separate output indicator `Y_block`. Do not join Y_gate and Y_block. The same three input pins may branch to both circuit implementations.
6. Before toggling a row, predict Y using the selector rule. Set all three inputs to the specified values with the interaction tool, let the signals settle and record both outputs. Repeat for all eight rows.

| ID | S | D0 | D1 | Expected Y | Observed Y_gate | Observed Y_block | Match / evidence |
|---|---|---|---|---|---|---|---|
| M01 | 0 | 0 | 0 | 0 | — | — | — |
| M02 | 0 | 0 | 1 | 0 | — | — | — |
| M03 | 0 | 1 | 0 | 1 | — | — | — |
| M04 | 0 | 1 | 1 | 1 | — | — | — |
| M05 | 1 | 0 | 0 | 0 | — | — | — |
| M06 | 1 | 0 | 1 | 1 | — | — | — |
| M07 | 1 | 1 | 0 | 0 | — | — | — |
| M08 | 1 | 1 | 1 | 1 | — | — | — |

Acceptance for this exercise: eight cases with both observed outputs equal to the prediction. A comparison between two implementations alone is insufficient if both use the wrong mapping. Reopen the saved circuit and repeat a distinguishing case; record the evidence reference.

### 9.2 Four-bit MUX exercise

Create a new disposable circuit or clearly separated subcircuit. Place two four-bit input pins and a one-bit selector. Configure a 2-to-1 MUX for four data bits and one selector bit. Ensure it is always enabled. Add a four-bit output pin or probe with a binary display. Enter D0=`1010`, D1=`0101`; verify the input display before reading the output. Toggle S between 0 and 1.

| ID | S | Expected output | Observed output | Match / evidence |
|---|---|---|---|---|
| B01 | 0 | 1010 | — | — |
| B02 | 1 | 0101 | — | — |

Try a new pair independently in Section 11. Do not use four selector bits simply because the data are four bits wide.

### 9.3 Gate-built 2-to-4 decoder

1. Place two one-bit input pins `B1`, `B0`, two NOT gates and four two-input AND gates. Label the NOT outputs `notB1` and `notB0`.
2. Connect each AND gate according to this explicit port map:

| Gate output | Input port 1 | Input port 2 |
|---|---|---|
| D0 | notB1 | notB0 |
| D1 | notB1 | B0 |
| D2 | B1 | notB0 |
| D3 | B1 | B0 |

3. Connect four separate output probes or pins labeled D0 through D3. Do not tie the four outputs together. Read the probes in D3,D2,D1,D0 order. If using a four-bit output vector, explicitly map D0 to bit 0, D1 to bit 1, D2 to bit 2 and D3 to bit 3 using a splitter configured to combine the four one-bit lines.
4. Predict each vector by its index, set the two input bits, allow settling and record the four values. Count observed 1s and confirm there is exactly one for every case.

| ID | B1B0 | Expected D3D2D1D0 | Observed vector | Observed count of 1s | Match / evidence |
|---|---|---|---|---|---|
| D01 | 00 | 0001 | — | — | — |
| D02 | 01 | 0010 | — | — | — |
| D03 | 10 | 0100 | — | — | — |
| D04 | 11 | 1000 | — | — | — |

The gate-built decoder is required. An optional built-in decoder comparison is acceptable if configured for two selector bits, no enable or explicitly enabled, and driven active-high 0/1 outputs rather than floating unselected outputs. Verify actual polarity and output numbering in your version. The configured component does not replace your construction.

### 9.4 One-hot 4-to-2 encoder with explicit validity

1. Place four one-bit input pins labeled I3,I2,I1,I0. Place two two-input OR gates for E1 and E0, and separate one-bit indicators for each.
2. Wire I2 and I3 to E1's OR. Wire I1 and I3 to E0's OR. Branch the input wires when necessary. Keep output nets separate.
3. Place four NOT gates to compute `notI3`, `notI2`, `notI1`, `notI0`. Place four four-input AND gates (or cascades of two-input gates), one for each validity term. Wire the following port map:

| Term | Port 1 | Port 2 | Port 3 | Port 4 |
|---|---|---|---|---|
| T0 | notI3 | notI2 | notI1 | I0 |
| T1 | notI3 | notI2 | I1 | notI0 |
| T2 | notI3 | I2 | notI1 | notI0 |
| T3 | I3 | notI2 | notI1 | notI0 |

4. Connect the four term outputs to distinct inputs of a four-input OR gate. Connect its output to a probe labeled `valid`. Temporary probes on terms can help localize errors; do not change the functional contract.
5. Draw the circuit from the port map in your learning notes. Check all input widths, input counts, branch junctions and labels. The validity logic must include I0 even though the raw E equations do not.
6. Enumerate all sixteen input patterns. Before each simulation, count the ones to predict validity independently, and calculate the raw code from the OR expressions. Toggle the four inputs, wait for settling, record the observed E1,E0 and valid. In invalid cases test the raw values as well as the validity indicator; a correct raw code cannot excuse an incorrect valid bit.

| ID | I3I2I1I0 | Expected raw E | Expected valid | Observed raw E | Observed valid | Match / evidence |
|---|---|---|---|---|---|---|
| E01 | 0000 | 00 | 0 | — | — | — |
| E02 | 0001 | 00 | 1 | — | — | — |
| E03 | 0010 | 01 | 1 | — | — | — |
| E04 | 0011 | 01 | 0 | — | — | — |
| E05 | 0100 | 10 | 1 | — | — | — |
| E06 | 0101 | 10 | 0 | — | — | — |
| E07 | 0110 | 11 | 0 | — | — | — |
| E08 | 0111 | 11 | 0 | — | — | — |
| E09 | 1000 | 11 | 1 | — | — | — |
| E10 | 1001 | 11 | 0 | — | — | — |
| E11 | 1010 | 11 | 0 | — | — | — |
| E12 | 1011 | 11 | 0 | — | — | — |
| E13 | 1100 | 11 | 0 | — | — | — |
| E14 | 1101 | 11 | 0 | — | — | — |
| E15 | 1110 | 11 | 0 | — | — | — |
| E16 | 1111 | 11 | 0 | — | — | — |

Acceptance: all sixteen input rows match both code and validity predictions. For `0000` and the eleven multi-hot vectors the circuit must reject the index (valid=0). For the four one-hot vectors it must accept the correct index. A priority encoder primitive, an OR of all inputs, or an XOR of all inputs is not a valid replacement for this exact-one network.

### 9.5 Optional extension: demultiplexer and round trip

If time permits, add one bit W and use four AND gates to combine W with D0–D3. Predict all eight combinations of W and B1B0: with W=0 all outputs are 0; with W=1 the decoder vector passes through. If using a built-in DEMUX, check that disabled and unselected outputs match the contract; do not assume floating outputs are zeros.

You may also connect the decoder's four outputs to the corresponding encoder inputs in an additional disposable circuit. Verify the four round-trip rows in Section 6.6. To test an invalid encoder input, use a separate test circuit or disconnect the original source before attaching a different driver. Do not drive the same net from both a decoder and manual pin.

## 10. Evidence, troubleshooting and remediation

Use the L06 record in [learning-notes.md](learning-notes.md). Required mastery counts are 8 MUX input combinations (compare both implementations), 4 decoder combinations and 16 encoder combinations: 28 distinct input cases. The two four-bit MUX checks and independent selector variation also belong in your learning evidence; optional extension cases do not substitute for any required cases. Counts describe required cases, not observations already made.

For each test record: date, circuit revision, tool/version, OS, interface/width/enable assumptions, test ID, input, expected result, observed result, pass/fail/unresolved status and evidence reference. Use saved editable circuits plus test logs; a screenshot of one correct case does not prove exhaustive behavior. Record corrections separately from initial failed runs. Do not copy supplied expected values into observation columns without performing the simulation.

| Symptom | Possible cause | Diagnostic test / correction |
|---|---|---|
| MUX selects opposite data | D0/D1 swapped or select polarity misunderstood | Use D0=0,D1=1 with S=0 then S=1; confirm actual port numbering |
| MUX output floating or unknown | Enable inactive, undefined selector or undriven port | Check enable contract; set known values and inspect connections |
| Bus MUX width mismatch | Data Bits or pin width configured incorrectly | Match both data inputs and output to four bits; keep selector one bit |
| Decoder output index reversed | B1 and B0 swapped | Input `01` must assert D1, `10` D2 |
| Decoder display vector reversed | Probe read order or splitter mapping wrong | Compare individual labeled outputs; map Dk to bit k |
| Decoder asserts multiple lines after settling | Wrong term wiring or missing complement | Trace each AND term for the failing input and check all four cases |
| Encoder `0000` reports valid=1 | Invalid validity logic or inverted indicator | Inspect term probes; all must be zero for no request |
| Encoder `0011` reports valid=1 | Used at-least-one OR or incorrect term | Confirm T0 includes ¬I1, T1 includes ¬I0; test multi-hot patterns |
| Encoder `0111` reports valid=1 | XOR/parity mistaken for exactly-one | Count three asserted bits; reconstruct exact-one terms |
| Encoder `0001` gives valid=0 | I0 omitted from the validity network | Trace T0 with I0=1, all complements of other inputs high |
| Output appears temporarily inconsistent | Inputs changed and logic not settled | Wait for simulator settling; distinguish transient from stable mismatch |
| Unknown/error remains | Width, driver conflict, incomplete wiring or tool-specific state | Record unresolved, isolate and repair; do not force a pass |

When a test fails, write down expected and actual values before editing. Form a hypothesis, isolate the smallest suspect gate or term, test it with distinguishing inputs, change one cause, and rerun the failed case plus the complete small truth table. Preserve the old circuit revision and evidence. If your tool behaves differently from the assumed contract, consult installed help or use a verified equivalent. A paper explanation is not a replacement for the live practical gate.

## 11. Independent practice

Attempt the following without reading Section 12. Use paper first and verify by a second method. Explain your reasoning, not merely the final bits.

1. Evaluate the 2-to-1 MUX at S=0, D0=0, D1=1. Write the two product terms and Y. Repeat with S=1.
2. A 4-to-1 four-bit MUX has D0=`0011`, D1=`1000`, D2=`0110`, D3=`1101`. Predict outputs for all four selector codes. Trace the three-MUX organization for `10`.
3. For a four-bit 2-to-1 MUX with D0=`1100`, D1=`0011`, draw and label both data ports, the selector and output. Predict both outputs and verify if the simulator is available. This is a suggested fresh variation; the independent mastery variation in Section 13 uses a different pair selected by you.
4. Derive the decoder term for D2 from the matching row and calculate D3D2D1D0 for index `01`.
5. For decoder index `11`, what index and valid flag does the connected one-hot encoder produce? Explain the wiring.
6. Compute raw E, count and valid for encoder inputs `0000`, `1000`, `0110`, `1111`. State when the code may be used.
7. A learner claims `valid = I3 ∨ I2 ∨ I1 ∨ I0`. Provide one counterexample, explain the difference between at-least-one and exactly-one, and name the correct implementation method.
8. A learner uses four-input XOR for `valid`. Show a three-hot pattern that exposes the error for an XOR parity function.
9. If a DEMUX has W=1 and B1B0=`10`, predict its four outputs under the defined contract. Repeat with W=0.
10. Explain why a MUX does not store the selected data, why a one-hot encoder cannot uniquely recover all sixteen input patterns from a two-bit code, and why functional correctness does not establish physical delay.
11. A MUX returns D1 when S=0. Choose input values that expose the issue and list the first checks to perform.
12. In the hypothetical priority design with I3 highest, compare behavior for `0011` to our one-hot design. Explain why substituting the built-in priority encoder might appear correct on legal inputs but fail the negative tests.

## 12. Practice solutions (open only after attempting)

1. With S=0, ¬S=1, L=1∧0=0, H=0∧1=0, Y=0. With S=1, ¬S=0, L=0, H=1∧1=1, Y=1.
2. `00→0011`, `01→1000`, `10→0110`, `11→1101`. For 10, S0=0 so the first-stage MUXes yield D0=`0011` and D2=`0110`. S1=1 selects the latter.
3. S=0 gives `1100`; S=1 gives `0011`. The diagram must show four-bit data widths and a one-bit select input. Keep observed values separate.
4. D2 is true for B1=1 and B0=0, hence `B1 ∧ ¬B0`. For 01 the decoder asserts D1 only: `0010`.
5. D3=1, other lines 0; the encoder receives `1000` and outputs `11`, valid=1. Each Dk connects to the same numbered Ik.
6. `0000`: E=00,count=0,valid=0; `1000`: E=11,count=1,valid=1; `0110`: E=11,count=2,valid=0; `1111`: E=11,count=4,valid=0. Only the `1000` case is interpretable.
7. `0011` is a counterexample: the OR gives 1 but there are two asserted inputs. Exactly-one logic uses four mutually exclusive terms with the other three inputs negated, then ORs the terms.
8. `0111` has three ones; the XOR parity function returns 1, but required valid=0. Some configurable simulator XOR blocks have other multi-input semantics; use the stated SOP validity implementation, not the XOR block.
9. With W=1 the index 2 is selected: `0100`. With W=0 all four outputs are `0000`.
10. A MUX here has no state; its stable output tracks the chosen current input. Sixteen raw patterns cannot have unique two-bit codes because two bits encode only four values, and the ordinary encoder's accepted domain is only four patterns. Physical delay depends on implementation, loads and operating conditions.
11. Use D0=0,D1=1; for S=0 expect 0, for S=1 expect 1. Check the selector and input numbering, enable, gate complement, then trace the two intermediate product terms. Rerun all eight cases after repair.
12. Priority encoding selects I1, outputs `01`, valid=1 under that hypothetical policy. Our raw output is also `01` but valid=0. On legal one-hot patterns the two functions agree in code, but multi-hot acceptance differs.

## 13. Independent mastery gate and completion

### 13.1 Required demonstration

Complete this without copying the worked diagrams or supplied answer tables:

| Requirement | Independent pass condition | Evidence / score (0–2) |
|---|---|---|
| One-bit MUX | Derive formula, build gate circuit and compare to configured MUX; 8/8 cases correct for both | — |
| Decoder | Derive four terms and build active-high no-enable decoder; 4/4 output vectors correct | — |
| Encoder | Derive raw code and exact-one validity; 16/16 input patterns correct on both outputs and validity | — |
| Invalid-input reasoning | Explain no-request versus multi-hot; show why raw E cannot be interpreted when valid=0 and why priority encoding differs | — |
| Fresh selector | Choose a new unequal pair of four-bit values, draw the selector with widths and predict outputs for S=0 and 1 independently | — |
| Evidence and reasoning | Save circuit revisions, predictions and observations separately; explain any mismatch, diagnostic test and correction | — |

For a fresh independent challenge, choose new data values not used in Sections 4, 9 or 11, record them before testing, and explain each bit of the selected vector. Reconstruct one decoder term and one exact-one term from their accepted input rows. To test negative reasoning, choose a multi-hot pattern whose raw E matches a legal input's code and explain why the flags differ. Use a second method (index calculation, one-count, or selector rule) to confirm your answers.

The scoring convention is 0 = unable, 1 = correct only with guidance, 2 = independently correct with explanation. Every required item must reach 2; do not use an average to hide gaps. Preserve the separate safety and evidence-integrity vetoes. A pending simulation, unknown output, unsafe procedure, or unsupported evidence prevents declaring the corresponding requirement passed. Revisit topics 03–05 for Boolean, wiring or state misconceptions; repeat this lesson's failed tests using fresh inputs and retain the correction record. Record mastery status and next action in L06 of the learning notes. Complete the practical gate before progressing to dependent work.

## 14. Learning summary and handoff

A MUX copies a selected data input, a decoder converts a binary index into a one-hot vector, and our encoder converts a one-hot vector into a raw index with a separate exactly-one validity indicator. All three are combinational in the specified models. Data width is different from selector width. Port ordering and invalid-input behavior belong to the functional contract, not to assumptions based on symbols. Exhaustive small truth tables establish expected functional behavior; learner simulation evidence must independently demonstrate the implemented circuit.

Next study [07-half-adders-full-adders-and-binary-arithmetic.md](07-half-adders-full-adders-and-binary-arithmetic.md). You will combine gates to add bits and carry information across a fixed-width vector. Topic 08 will reuse selection logic to choose an ALU result, topic 09 will use selection in storage-related circuits, and topic 12 will integrate a small datapath. Detailed physical implementation and processor control remain outside this lesson.
