# Formative Practice Questions — Digital Logic and Computer Building Blocks

**Version:** 1.0  
**Module:** `03-Digital-Logic-and-Computer-Building-Blocks/`  
**Purpose:** Identify and remediate gaps before the summative module assessment.  
**Prerequisites:** Study the corresponding theoretical lesson; complete its required activities before claiming mastery. This resource is not a replacement for the lesson gates, labs, project or fresh module assessment.

## 1. How to use this file

Complete questions 1–36 after their corresponding lessons; complete 37–40 after topic 12. Do not read the solution sections before attempting the corresponding questions. No programming, purchased tools, hardware wiring or physical measurements are necessary for the written questions. Draw circuits on paper or in an approved local simulator; use synthetic inputs. Actual simulations required by lessons, labs and the project remain separate requirements.

1. Read the question, identify its contract, write assumptions and choose the required bit width or units.
2. Predict the answer from definitions and equations, showing intermediate steps. For a circuit, label inputs, outputs, widths, selectors, clock and active polarity. For sequential examples, mark the starting state, event and state after settling.
3. Compare to the key only after recording your reasoning. Record the first mismatch, not merely the final corrected answer. A correct guess without an explanation does not establish independent mastery.
4. Revisit the relevant lesson and attempt a fresh variant with different inputs or conditions. Section 5 supplies one corresponding retry for every question. If that key is already familiar, select a new variant and derive an independent expectation before consulting a reference.
5. Record score, evidence and next action in `learning-notes.md`. Preserve original failed reasoning and append the correction. Reopen and retest any circuit that is required for live evidence.

### 1.1 Conventions

- `¬`, `∧`, `∨`, `⊕` denote NOT, AND, inclusive OR and XOR. `+` denotes ordinary arithmetic. A named signal is not its numeric width. MSB is leftmost, LSB rightmost.
- Binary strings use explicit widths. Single hexadecimal digits `0`–`F` represent four bits where specified; e.g. operand `C` in hexadecimal is `1100`, not the carry flag. `A` in a hex-valued state means `1010`.
- Four-bit unsigned range is 0–15; signed two's complement range is −8…7. Arithmetic results are modulo 16. `C` is carry for ADD, no-borrow for SUB; `Vflag` is signed overflow. AND/XOR force C and Vflag to zero. Z indicates zero result and N is result bit 3.
- ALU4 OP: `00` ADD, `01` SUB, `10` bitwise AND, `11` bitwise XOR. All ALU outputs are combinational. `Q` is stored state. Use rising clock edges, active-high synchronous RST and settled outputs; no reset or data capture without a rising edge. Unless stated, no asynchronous override is active.
- Register E=1 loads input; E=0 holds. Accumulator priority at an edge: RST, then WE=0 hold, then LOAD=1 direct X, else ALU result R. The ALU continuously sees A=Q and B=X.
- Unknown means unresolved, not zero. `any` means either legal bit value. The request FSM uses IDLE=00, BUSY=01, DONE=10, unused=11 (recover to IDLE at next rising edge). Unless stated, reset is deasserted.

## 2. Coverage and sequence

| Lesson | Core questions | Retry questions |
|---|---|---|
| 01 — [Electric signals, voltage and digital states](01-electric-signals-voltage-and-digital-states.md) | 1–3 | R01–R03 |
| 02 — [Transistors as switches and CMOS intuition](02-transistors-as-switches-and-cmos-intuition.md) | 4–6 | R04–R06 |
| 03 — [Boolean algebra and truth tables](03-boolean-algebra-and-truth-tables.md) | 7–9 | R07–R09 |
| 04 — [AND, OR, NOT, XOR, NAND and NOR gates](04-and-or-not-xor-nand-and-nor-gates.md) | 10–12 | R10–R12 |
| 05 — [Combinational versus sequential logic](05-combinational-versus-sequential-logic.md) | 13–15 | R13–R15 |
| 06 — [Multiplexers, decoders and encoders](06-multiplexers-decoders-and-encoders.md) | 16–18 | R16–R18 |
| 07 — [Half adders, full adders and binary arithmetic](07-half-adders-full-adders-and-binary-arithmetic.md) | 19–21 | R19–R21 |
| 08 — [Arithmetic logic unit from gates](08-arithmetic-logic-unit-from-gates.md) | 22–24 | R22–R24 |
| 09 — [Latches, flip-flops and registers](09-latches-flip-flops-and-registers.md) | 25–27 | R25–R27 |
| 10 — [Clocks, clock edges and synchronization](10-clocks-clock-edges-and-synchronization.md) | 28–30 | R28–R30 |
| 11 — [Counters and finite-state machines](11-counters-and-finite-state-machines.md) | 31–33 | R31–R33 |
| 12 — [Datapaths and control signals](12-datapaths-and-control-signals.md) | 34–36 | R34–R36 |
| Integrated engineering reasoning | 37–40 | R37–R40 |

## 3. Core question bank — 40 questions

Keep the answer key hidden. Each question is a separate diagnostic competency check; show your reasoning even when only a short answer is requested. The question IDs match the module roadmap exactly.

| ID | Question |
|---|---|
| 1 | A hypothetical receiver accepts ≤0.7 V low and ≥2.1 V high within 0–3.3 V. Classify 0.5,1.2,2.8 V. |
| 2 | If VOL(max)=0.3 V and VOH(min)=2.6 V for the same hypothetical interface, compute both noise margins. |
| 3 | Explain why a simulator's blue/red wire colors do not measure voltage or current. |
| 4 | Draw a conceptual CMOS inverter and label which path conducts for A=0 and A=1. |
| 5 | Explain the series/parallel switch networks in a CMOS NAND and predict Y for 11 and 10. |
| 6 | Why is CMOS not literally zero-power? Distinguish a MOS gate terminal from a logic gate. |
| 7 | How many truth-table rows for 4 independent binary inputs? |
| 8 | Simplify A∨(A∧B); justify using an identity. |
| 9 | Derive a Boolean expression that is true only for ABC=001 and 110. |
| 10 | For AB=11, give AND,OR,XOR,NAND,NOR and NOT A. |
| 11 | Build NOT and AND from NAND only; write equations. |
| 12 | Prove ¬(A∨B)=¬A∧¬B with four rows. |
| 13 | Classify MUX, ALU4, D latch and counter as combinational/sequential. |
| 14 | For Q_next=Q⊕T and Q=1, trace T=1,1,0,1 on four rising edges. |
| 15 | Why can a combinational circuit have transient behavior without intentionally storing state? |
| 16 | For MUX S=1,D0=0,D1=1, compute Y; then S=0. |
| 17 | What is active-high 2-to-4 decoder output D3..D0 for input 10? |
| 18 | One-hot encoder receives 1001: compute raw E1E0 and valid. Why not trust raw value? |
| 19 | HA inputs 1,1: S and C? |
| 20 | FA inputs 1,0,Cin=1: S,Cout? Show equations. |
| 21 | At 4-bit width calculate 0101+0100; give result, carry and signed overflow. |
| 22 | ALU4 A=9,B=3,OP=01: R,C,Vflag,Z,N? Interpret both unsigned and signed. |
| 23 | ALU4 A=C,B=5,OP=10: R,C,Vflag,Z,N? |
| 24 | ALU4 A=F,B=F,OP=11: R,C,Vflag,Z,N? Why should C and Vflag be masked? |
| 25 | For NOR SR latch S=R=0, what if previous Q unknown? What if S=R=1? |
| 26 | D latch G=1 vs rising DFF: D changes twice during high clock; compare Q. |
| 27 | REG4 Q=A, E=0, IN=3, RST=1 at rising edge. Q_next? What if no rising edge? |
| 28 | Calculate frequency for T=20 ns, period for f=125 MHz. |
| 29 | Simple path max 2+4+1 ns; T=6 ns. Setup passes? Min path 0.2+0.3 ns, hold=0.4 ns. Hold passes? |
| 30 | Explain why two DFFs cannot guarantee safe synchronization of an arbitrary multi-bit bus. |
| 31 | Two-bit enabled counter Q=10, EN sequence 1,1,0,1, no reset. State trace? |
| 32 | FSM starts IDLE. REQ=1→ next; FIN=0→ next; FIN=1→ next; ACK=1→ next. Give outputs after each. |
| 33 | Why is state 11 defined in the FSM although not a valid nominal state? |
| 34 | Datapath Q=5,X=2,OP=00,WE=1,LOAD=0,RST=0: pre-edge R and post-edge Q? Post-edge R if inputs held? |
| 35 | Same prior Q=5, X=2, WE=0, LOAD=1 and no reset: Q_next? What if RST=1? |
| 36 | Explain how Q feedback through a register differs from a combinational loop. |
| 37 | Draw FA→ADD4→ALU4→LOAD/WE/RST→REG4; label c3,c4 and flags as combinational. |
| 38 | A simulator shows incorrect sum only when carry crosses bit 1. Propose two checks and a discriminating vector. |
| 39 | A register resets as soon as RST changes even while clock low. What implementation error is likely? |
| 40 | Explain what can and cannot be claimed after all functional simulator cases match; distinguish observed, expected, and independently verified evidence. |

---

## 4. Worked solutions — open only after attempting Section 3

A solution explains the expected result, not an observation from a simulator. Equivalent logical expressions and diagrams are acceptable if their interfaces and behavior are correct.

### 01. Solution

The valid-low interval is 0–0.7 V inclusive; valid-high is 2.1–3.3 V inclusive. Thus 0.5 V is low (0), 1.2 V is outside both guaranteed ranges, and 2.8 V is high (1). Undefined by the contract does not mean a physical third logic level or a predictable output. These thresholds are hypothetical, not universal device specifications.

### 02. Solution

Use `NML = VIL(max) − VOL(max) = 0.7 − 0.3 = 0.4 V` and `NMH = VOH(min) − VIH(min) = 2.6 − 2.1 = 0.5 V`. A compatible driver and receiver can tolerate those specified worst-case voltage disturbances in the simplified static model. Do not substitute supply voltage for VOH(min).

### 03. Solution

A functional simulator maps internal digital states (and possibly error/unknown states) to display colors. Color depends on the tool and configuration. It does not measure a real voltage, current, leakage, timing margin or power. Inspect the numeric value, width and error status rather than relying on color. No physical experiment is required.

### 04. Solution

Both transistor gates receive A; the common output is Y. In the ideal complementary model:

```text
       VDD
        |
    [pMOS]  gate=A
        |
        +---- Y
        |
    [nMOS]  gate=A
        |
       GND
```

| A | pMOS | nMOS | Y |
|---|---|---|---|
| 0 | on | off | 1 |
| 1 | off | on | 0 |

The diagram is a switch abstraction, not a transistor-level electrical schematic or fabrication drawing.

### 05. Solution

The pull-down network uses two nMOS switches in series; the pull-up network uses two pMOS switches in parallel. For AB=11 both nMOS conduct, both pMOS are off, Y=0. For AB=10 the series path is interrupted by the B-controlled nMOS, and B-controlled pMOS conducts, giving Y=1. NAND = `¬(A∧B)`. The two networks are complementary for stable valid inputs.

### 06. Solution

Real CMOS consumes energy charging/discharging capacitances and can have leakage and transition-related conduction. Ideal static switch analysis is not a power measurement. A MOS gate is the control terminal of a transistor; a logic gate is a functional circuit such as AND or NOT, often made of multiple transistors.

### 07. Solution

Each independent bit has two possibilities. Multiplying four choices gives `2 × 2 × 2 × 2 = 2^4 = 16` rows, from `0000` to `1111`. Do not confuse the input count with the number of combinations.

### 08. Solution

The absorption identity states `A∨(A∧B)=A`. Derivation: `A∨(A∧B)=(A∧1)∨(A∧B)=A∧(1∨B)=A∧1=A`. When A=0 both terms vanish; when A=1 the first term already makes the OR true.

### 09. Solution

For `001`, the product term is `¬A∧¬B∧C`; for `110`, it is `A∧B∧¬C`. OR them:

`Y=(¬A∧¬B∧C)∨(A∧B∧¬C)`.

| ABC | Y |
|---|---|
| 000 | 0 |
| 001 | 1 |
| 010 | 0 |
| 011 | 0 |
| 100 | 0 |
| 101 | 0 |
| 110 | 1 |
| 111 | 0 |

Each product selects exactly one input row. This is sum-of-products (logical OR, not ordinary addition).

### 10. Solution

For A=B=1: AND=1, OR=1, XOR=0, NAND=0, NOR=0, NOT A=0. XOR requires different two-input values; OR includes the case where both are high.

### 11. Solution

Let `N(A,B)=¬(A∧B)`. Tie both inputs to A: `N(A,A)=¬A`. Let `T=N(A,B)`. Then `N(T,T)=¬T=A∧B`. The latter uses two NAND gates, not two independent drivers joined together. Test all four input cases for AND.

### 12. Solution

Evaluate both sides rather than assuming equivalence:

| A | B | A∨B | ¬(A∨B) | ¬A | ¬B | ¬A∧¬B |
|---|---|---|---|---|---|---|
| 0 | 0 | 0 | 1 | 1 | 1 | 1 |
| 0 | 1 | 1 | 0 | 1 | 0 | 0 |
| 1 | 0 | 1 | 0 | 0 | 1 | 0 |
| 1 | 1 | 1 | 0 | 0 | 0 | 0 |

Both output columns are identical for all allowed inputs; therefore the functions are equivalent.

### 13. Solution

MUX and ALU4 are combinational: once inputs settle, their outputs follow current inputs alone. The D latch and counter are sequential: the latch retains its state when closed, and the counter retains and updates its count at defined clock events. A latch need not use a periodic clock.

### 14. Solution

Starting at Q=1, evaluate XOR using the old Q before each edge:

| Edge | Q before | T | Q after |
|---|---|---|---|
| 1 | 1 | 1 | 0 |
| 2 | 0 | 1 | 1 |
| 3 | 1 | 0 | 1 |
| 4 | 1 | 1 | 0 |

Trace `0,1,1,0`. T=1 toggles and T=0 holds.

### 15. Solution

Gates have finite propagation delays, and different paths can settle at different times. A transient glitch can appear even if the final stable output depends only on current valid inputs. That is different from a designed memory state used in a later computation. A truth table describes settled logical behavior, not the waveform during transitions.

### 16. Solution

`Y=(¬S∧D0)∨(S∧D1)`. For S=1, the first term is 0 and the second is 1: Y=1. For S=0, the first term is D0=0 and the second is 0: Y=0. Selection routes data; it is not arithmetic addition.

### 17. Solution

Input `10` represents index 2. The active-high decoder asserts D2 only. In order D3 D2 D1 D0 the result is `0100`. Check the output labels rather than their top-to-bottom positions.

### 18. Solution

For I3 I2 I1 I0=`1001`, `E1=I2∨I3=0∨1=1`; `E0=I1∨I3=0∨1=1`. Raw E=`11`. Two asserted bits violate exactly-one-hot validity, so valid=0. The raw code may look like a legal index but must not be consumed as one under this contract.

### 19. Solution

`S=A⊕B=1⊕1=0`; `C=A∧B=1`. Integer check: `1+1=0+2×1=2`. A half adder has no carry-in.

### 20. Solution

`P=1⊕0=1`, `G=1∧0=0`, `S=P⊕Cin=1⊕1=0`, `Cout=G∨(P∧Cin)=0∨1=1`. Integer check: `1+0+1=0+2×1=2`.

### 21. Solution

Width 4, c0=0. The bit-by-bit carry chain is:

| i | Ai | Bi | ci | Si | c(i+1) |
|---|---|---|---|---|---|
| 0 | 1 | 0 | 0 | 1 | 0 |
| 1 | 0 | 0 | 0 | 0 | 0 |
| 2 | 1 | 1 | 0 | 0 | 1 |
| 3 | 0 | 0 | 1 | 1 | 0 |

`S=1001`, `C=c4=0`, `Vflag=c3⊕c4=1`. Unsigned 5+4=9 fits 0–15; signed +9 exceeds +7, so the stored bit pattern represents −7 under signed decoding. Carry and overflow are not interchangeable.

### 22. Solution

A=`1001` (unsigned 9, signed −7); B=`0011` (3). SUB computes `A+¬B+1=9+12+1=22`, stored `0110` (6), c4=1. Since 9≥3, there is no unsigned borrow. The signed exact result −7−3=−10 is outside −8…7, so Vflag=1. R is nonzero and its MSB is 0. Final `R=6, C=1, Vflag=1, Z=0, N=0`. N=0 does not mean overflow is absent.

### 23. Solution

Hex C=`1100`, hex 5=`0101`. Pairwise AND gives `0100` (4). Logic mode forces arithmetic flags to zero. `R=4,C=0,Vflag=0,Z=0,N=0`. Here the operand written C is hexadecimal, not the output flag.

### 24. Solution

`1111⊕1111=0000`. The selected result is zero, so Z=1 and N=0. C=0 and Vflag=0 by the logic-mode contract even though the unselected arithmetic circuit may calculate a different result and flags. `R=0,C=0,Vflag=0,Z=1,N=0`.

### 25. Solution

S=R=0 holds the previous valid Q. If the prior state is unknown, it remains unspecified until a legal set/reset establishes a known value. For active-high cross-coupled NOR latch S=R=1, both Q and Qbar are 0 while asserted. This violates the complementary-state requirement and is forbidden for normal use; release need not resolve deterministically. Do not claim analog recovery from a functional simulator.

### 26. Solution

With G=1, the D latch is transparent and follows each stable D change after settling. A positive-edge DFF captures only the D value at the rising edge, then holds despite later changes during the high phase. For example, if both initially capture 0 and D changes 0→1→0 while the clock stays high, the latch outputs 0→1→0, while the DFF remains 0. Assume no asynchronous overrides.

### 27. Solution

Hex A is the old state `1010`. RST=1 overrides E and IN, so at a rising edge Q becomes `0000`. With no rising edge Q remains `1010` after any previous transition settles. The reset MUX may change D before the edge; that is not a Q update.

### 28. Solution

`f=1/T=1/(20×10^-9 s)=50×10^6 Hz=50 MHz`. `T=1/f=1/(125×10^6 Hz)=8×10^-9 s=8 ns`. Frequency and period are reciprocals; convert units before dividing.

### 29. Solution

Simplified setup requires `T≥tCQ_max+tlogic_max+tsetup=2+4+1=7 ns`. T=6 ns gives setup slack −1 ns: fail. Hold requires `tCQ_min+tlogic_min≥thold`; `0.2+0.3=0.5 ns≥0.4 ns`: pass with +0.1 ns slack. These are idealized no-skew/no-jitter decisions, not physical timing sign-off.

### 30. Solution

Two cascaded DFFs in a destination clock domain can reduce metastability propagation probability for a suitable single-bit level. Arbitrary bus bits may settle or be sampled on different cycles, creating an incoherent word; short pulses may be missed. Independently synchronizing all bits is not a general coherence guarantee. Real systems use a suitable transfer protocol, handshake or FIFO; detailed CDC design is deferred.

### 31. Solution

With EN=1 increment modulo 4, otherwise hold. Starting `10` (2), the steps are `10→11→00→00→01`. The output after each edge is `11,00,00,01`. The wrap 3→0 is expected, not a fault.

### 32. Solution

Assume each listed condition is applied at its own rising edge and reset is inactive. The current state chooses which input matters.

| Event | State after | BUSY_OUT | DONE_OUT |
|---|---|---|---|
| REQ=1 in IDLE | BUSY (01) | 1 | 0 |
| FIN=0 in BUSY | BUSY (01) | 1 | 0 |
| FIN=1 in BUSY | DONE (10) | 0 | 1 |
| ACK=1 in DONE | IDLE (00) | 0 | 0 |

Moore outputs above decode the state after capture, not the earlier state.

### 33. Solution

Two storage bits represent four encodings, but the specification uses only three as nominal states. Defining `11→00` at the next rising edge makes the transition function complete and gives an explicit recovery policy; outputs in 11 are both zero. This is not a guarantee of fault tolerance, safety or physical recovery from metastability.

### 34. Solution

Before the edge Q=5 and X=2, so ADD R=7 (`0111`). With RST=0, WE=1, LOAD=0, D=R and the rising edge captures Q=7. After settling, the ALU now sees Q=7 and X=2, so R=9 (`1001`) if inputs stay fixed. The post-edge R is not the captured value. It is a newly computed candidate.

### 35. Solution

With WE=0 and RST=0, hold overrides LOAD: Q remains 5 at the next rising edge, even if L selects X=2. With RST=1, reset dominates both WE and LOAD and Q becomes 0 at the next rising edge. Before the edge, Q remains 5.

### 36. Solution

The accumulator feedback path traverses a register, whose stored Q does not follow D continuously. The ALU and MUXes compute from stable old Q until an active edge. Unregistered combinational feedback lacks that storage boundary and can oscillate, be ambiguous or violate the intended acyclic functional model. Deliberately designed latches are sequential circuits, not arbitrary combinational loops.

### 37. Solution

The hierarchy below shows both composition and data flow. ADD4 is inside ALU4's shared arithmetic path, not a separate ALU input; all datapath signals are four bits unless noted.

```text
HA x2 + OR -> FA (A_i,B_i,Cin -> S_i,Cout)
FA0 -> FA1 -> FA2 -> FA3   (carry LSB to MSB)
        ADD4: SUM[3:0], c3, c4
                    |
Q ----> ALU4.A      | arithmetic path within ALU4
X ----> ALU4.B      | AND/XOR parallel; OP[1:0] selects
        ALU4 -> R[3:0], C,Vflag,Z,N (1 bit each)
R -> D0 LOAD MUX; X -> D1; LOAD selects L
Q -> D0 WE MUX;   L -> D1; WE selects W
W -> D0 RST MUX;  0000 -> D1; RST selects D
D -> REG4.D; CLK -> REG4.CLK (rising)
REG4.Q -> Q -> ALU4.A and WE MUX D0
```

`C=(¬OP1)∧c4`, `Vflag=(¬OP1)∧(c3⊕c4)`, `Z=¬(R3∨R2∨R1∨R0)`, `N=R3`. The flags and carry probes are not stored. Connect native asynchronous clear inactive and native enable active when using explicit feedback/reset MUXes. See lesson 12 for the exact diagram and port table.

### 38. Solution

First examine FA1's inputs and Cout to check it generates c2; second check c2 actually reaches FA2.Cin with the right bit index and no width/driver issue. Use `0011+0001` (Cin=0), expected `0100`, c1=1, c2=1, c3=0, c4=0. Contrast `0010+0001→0011`, c2=0. The pair discriminates a carry-boundary defect from cases that need no carry across bit 1. Preserve the failing observation, repair one cause and rerun both vectors plus other affected carry cases. These are predictions, not a reported defect.

### 39. Solution

Likely the synchronous RST was wired to an asynchronous clear input instead of the explicit reset MUX, or storage is configured as level-sensitive or wrong-edge. Inspect the trigger, native override polarity and wiring. In a disposable copy, load a nonzero Q, keep clock low, assert RST and verify Q stays unchanged until the next rising edge. Repair by routing RST through the priority MUX and tying native async clear inactive. Do not hide the mismatch.

### 40. Solution

Expected means independently predicted from the interface and equations; observed means actually obtained from a named simulator version, saved revision, inputs and clock event; verified means compared with the independent expectation and documented with evidence. A matching test suite supports functional correctness only for the tested conditions/model. It does not establish electrical safety, analog behavior, timing sign-off, fabrication correctness, exhaustive verification unless every applicable combination was actually tested, or production readiness. A copied expectation is not an observed value.

## 5. Fresh remediation bank

These questions are supplementary, not replacements for the 40 original questions or the separate final assessment. Attempt only the variants corresponding to your gaps, or complete all for extra practice. Reuse the conventions from Section 1. Hide Section 6. For a second retry, change the input values, initial state or fault case and derive an independent key.

| Retry ID | Fresh question |
|---|---|
| R01 | A receiver guarantees low at ≤0.8 V and high at ≥2.0 V in 0–3.3 V. Classify 0.8, 1.4 and 2.0 V. |
| R02 | For the R01 interface, VOL(max)=0.2 V and VOH(min)=2.8 V. Calculate NML and NMH. |
| R03 | A wire is displayed as a high state. Can you infer its physical current or exact voltage? Explain. |
| R04 | Draw the CMOS inverter with A=1 and explain the inactive path. |
| R05 | Draw a two-input CMOS NOR. Identify the pull-up and pull-down networks and predict Y for 00 and 01. |
| R06 | Explain energy use when a CMOS output repeatedly switches even though ideal static current is zero. |
| R07 | How many rows are needed for five independent Boolean inputs? |
| R08 | Simplify A∧(A∨B) and name the identity. |
| R09 | Derive a three-variable expression true only for ABC=011 and 100. |
| R10 | For AB=01, calculate AND, OR, XOR, NAND, NOR and NOT A. |
| R11 | Build NOT and OR using only NOR gates. |
| R12 | Prove ¬(A∧B)=¬A∨¬B using four rows. |
| R13 | Classify decoder, half adder, DFF and four-bit register. |
| R14 | Q initially 0; apply T=0,1,0,1 at successive rising edges. Trace Q. |
| R15 | Two unequal-delay paths drive an OR gate whose settled output stays high before and after an input change. Could a short low glitch prove memory? |
| R16 | Four-bit MUX D0=0011,D1=1100. Predict Y for S=0 and S=1. |
| R17 | Active-high decoder B1B0=01: give D3D2D1D0. |
| R18 | Encoder I3..I0=0000 and then 0100: compute raw E and valid. |
| R19 | HA A=0,B=1: compute S,C and check arithmetic identity. |
| R20 | FA A=1,B=1,Cin=0: calculate P,G,S,Cout. |
| R21 | Width 4: 1101+0011. Find result, carry, overflow and explain interpretations. |
| R22 | ALU4 A=2,B=4,OP=01. Find R,C,Vflag,Z,N and interpret signed/unsigned. |
| R23 | ALU4 A=B hexadecimal B and OP=10. Find all outputs. |
| R24 | ALU4 A=8,B=9,OP=11. Find all outputs and explain arithmetic masking. |
| R25 | NOR SR latch initially reset, then (S,R)=(1,0),(0,0),(0,1),(0,0). Trace Q. |
| R26 | D latch open and DFF capture D=1 at rising edge. D becomes 0 then 1 while high. What does each output do? |
| R27 | REG4 Q=6,E=1,IN=9,RST=1. Predict Q on a falling edge and then on a rising edge. |
| R28 | Find frequency for T=16 ns and period for f=40 MHz. |
| R29 | Max path 1.5+3+0.5 ns, T=6 ns; min path 0.1+0.2 ns, hold=0.4 ns. Give setup and hold slack and decisions. |
| R30 | A narrow asynchronous pulse enters a two-DFF single-bit synchronizer. Is capture guaranteed? |
| R31 | Counter starts 01; EN=0,1,1,1 over four edges, no reset. Trace states. |
| R32 | FSM starts BUSY, all REQ/FIN/ACK high for three successive edges. Predict states and Moore outputs. |
| R33 | FSM starts 11 with all three request inputs high. What are outputs before and state/outputs after a rising edge? |
| R34 | Accumulator Q=4,X=3,OP=11,WE=1,LOAD=0,RST=0. Give R before, Q after and R after with X held. |
| R35 | Accumulator Q=9,X=6,WE=1,LOAD=1. What is captured with RST=0 and RST=1? |
| R36 | A proposed accumulator connects ALU R straight to its A input with no register. Explain why that is not equivalent to feedback through REG4. |
| R37 | Draw the accumulator with the LOAD MUX feeding an already-tested enabled/reset REG4. Identify exactly which MUXes are internal and which are external. |
| R38 | A ripple adder fails only when carry crosses from bit 2 to bit 3. Give two checks and two discriminating vectors. |
| R39 | Q changes when clock falls, but not when it rises. What configuration should you inspect and how can you verify the repair? |
| R40 | All 28 lesson ALU cases pass. Can you claim all 1,024 possible input/opcode combinations passed? What evidence is needed? |

---

## 6. Remediation answer key — open after attempting Section 5

| Retry ID | Expected answer and rationale |
|---|---|
| R01 | Low, undefined, high. The boundary points are included. |
| R02 | NML=0.8−0.2=0.6 V; NMH=2.8−2.0=0.8 V. |
| R03 | No. A digital representation does not measure current or establish a particular physical voltage. |
| R04 | nMOS on to GND, pMOS off to VDD, Y=0. Both gates receive A, drains form the ideal output junction. |
| R05 | Series pMOS, parallel nMOS. Y=1 for 00, Y=0 for 01. |
| R06 | Capacitance charges and discharges; real devices also have leakage and transition conduction. A transistor gate is a terminal, not a complete logic function. |
| R07 | 2^5=32. |
| R08 | A by the dual absorption law. If A=0 result 0; if A=1 result 1. |
| R09 | (¬A∧B∧C)∨(A∧¬B∧¬C). Evaluate all eight rows to confirm only 011 and 100 are true. |
| R10 | 0,1,1,1,0,1 in the given order. |
| R11 | Let H(A,B)=¬(A∨B). NOT A=H(A,A); OR=H(H(A,B),H(A,B)). |
| R12 | AB=00,01,10,11: each side returns 1,1,1,0. Evaluate both sides independently. |
| R13 | Decoder and half adder are combinational; DFF and register are sequential. |
| R14 | 0,1,1,0. |
| R15 | No. Unequal path delays may produce a temporary low; that does not establish intended state. A settled function can remain combinational. |
| R16 | S=0:0011; S=1:1100. Same selector for all bits. |
| R17 | 0010; only D1 is asserted. |
| R18 | 0000: E=00,valid=0; 0100: E=10,valid=1. |
| R19 | S=1,C=0; 0+1=1+2×0. |
| R20 | P=0,G=1,S=0,Cout=1; 1+1+0=0+2. |
| R21 | 13+3=16, R=0000,C=1; signed −3+3=0, Vflag=0. c3=c4=1. |
| R22 | R=E,C=0,Vflag=0,Z=0,N=1. Unsigned 2−4 borrows, signed −2 fits. |
| R23 | R=B,C=0,Vflag=0,Z=0,N=1. AND identical operands leaves them unchanged. |
| R24 | R=1,C=0,Vflag=0,Z=0,N=0. Unselected addition 8+9 has carry and signed overflow; both must be masked. |
| R25 | 1,1,0,0 after settling. Never use the forbidden combination as a normal operation. |
| R26 | Latch follows 1→0→1; DFF holds 1 throughout the high phase. |
| R27 | Falling:6; rising:0. Reset priority applies at capture, not on falling edge. |
| R28 | 62.5 MHz and 25 ns. |
| R29 | Setup slack=6−5=+1 ns pass. Hold slack=0.3−0.4=−0.1 ns fail. Slower clock does not fix the simplified hold inequality. |
| R30 | No. It may fall between sampling edges; synchronization reduces metastability propagation risk but does not guarantee pulse capture. Appropriate protocol needed. |
| R31 | 01,10,11,00. |
| R32 | DONE (0,1), IDLE (0,0), BUSY (1,0). One transition per edge, based on current state. |
| R33 | Before: (0,0). Next state IDLE=00, outputs (0,0). The unused-state recovery is independent of request inputs. |
| R34 | Pre R=4 XOR 3=7; post Q=7; recomputed R=7 XOR 3=4. |
| R35 | At an edge with RST=0:6; RST=1:0. OP is irrelevant to captured value in both cases. |
| R36 | No explicit state/capture boundary; unregistered feedback need not have a unique stable result. Insert register and use old Q to compute candidate D. |
| R37 | External LOAD MUX D0=R,D1=X, selector LOAD; its output to REG4.IN. Internal E MUX chooses Q or IN using WE; RST MUX selects 0000 last. CLK feeds storage, Q feeds ALU A and hold route. Flags are separate combinational probes. |
| R38 | Check FA2.Cout and c3→FA3.Cin mapping. With Cin=0, 0111+0001→1000 crosses c3; 0110+0001→0111 does not. Probe both before/after repair and rerun regression. |
| R39 | Check trigger is rising rather than falling; inspect CLK level and override inputs. With known Q and different IN, hold through falling edge, capture on rise. Record actual results only after executing. |
| R40 | No. Report 28 tested cases and configuration; full claim needs every one of the 1,024 valid vectors actually exercised and compared, or clearly separate mathematical proof from simulation. Keep expected and observed distinct. |

## 7. Diagnostic scoring and remediation

Use the same mastery scale as the module README. Each original question can receive 0, 1 or 2. A two-point score requires correct independent reasoning and the required diagram/calculation/interpretation, not just an answer copied from Section 4. If you used a hint or the key, record 1 at most until a fresh independent retry succeeds. If not attempted, mark Pending, not a numeric score. No threshold below 2 on a core item establishes mastery. The optional initial diagnostic total has a maximum of 80; it is not an advancement threshold or the summative 20-item test.

| Score | Meaning | Next action |
|---|---|---|
| 0 | Cannot independently perform or explain the task | Review the lesson, locate the prerequisite gap and try a new input |
| 1 | Performs with guidance, or gives partial reasoning | Attempt fresh variant without guidance; explain each step |
| 2 | Performs correctly and explains why without assistance | Retain evidence and proceed to the next required checkpoint |
| Pending | No attempt or required evidence not yet available | Schedule work; never treat pending as passed |

### 7.1 Record individual questions

Fill this table in your own copy. Keep the initial score unchanged and append retry records with dates rather than replacing failed evidence. Link the related lesson note and any practical observation. No prefilled score or observation is learner evidence.

| ID | Initial score | Gap / cause | Retry ID and evidence | Latest independent score | Next action |
|---|---|---|---|---|---|
| 01 | Pending | — | R01 / — | Pending | — |
| 02 | Pending | — | R02 / — | Pending | — |
| 03 | Pending | — | R03 / — | Pending | — |
| 04 | Pending | — | R04 / — | Pending | — |
| 05 | Pending | — | R05 / — | Pending | — |
| 06 | Pending | — | R06 / — | Pending | — |
| 07 | Pending | — | R07 / — | Pending | — |
| 08 | Pending | — | R08 / — | Pending | — |
| 09 | Pending | — | R09 / — | Pending | — |
| 10 | Pending | — | R10 / — | Pending | — |
| 11 | Pending | — | R11 / — | Pending | — |
| 12 | Pending | — | R12 / — | Pending | — |
| 13 | Pending | — | R13 / — | Pending | — |
| 14 | Pending | — | R14 / — | Pending | — |
| 15 | Pending | — | R15 / — | Pending | — |
| 16 | Pending | — | R16 / — | Pending | — |
| 17 | Pending | — | R17 / — | Pending | — |
| 18 | Pending | — | R18 / — | Pending | — |
| 19 | Pending | — | R19 / — | Pending | — |
| 20 | Pending | — | R20 / — | Pending | — |
| 21 | Pending | — | R21 / — | Pending | — |
| 22 | Pending | — | R22 / — | Pending | — |
| 23 | Pending | — | R23 / — | Pending | — |
| 24 | Pending | — | R24 / — | Pending | — |
| 25 | Pending | — | R25 / — | Pending | — |
| 26 | Pending | — | R26 / — | Pending | — |
| 27 | Pending | — | R27 / — | Pending | — |
| 28 | Pending | — | R28 / — | Pending | — |
| 29 | Pending | — | R29 / — | Pending | — |
| 30 | Pending | — | R30 / — | Pending | — |
| 31 | Pending | — | R31 / — | Pending | — |
| 32 | Pending | — | R32 / — | Pending | — |
| 33 | Pending | — | R33 / — | Pending | — |
| 34 | Pending | — | R34 / — | Pending | — |
| 35 | Pending | — | R35 / — | Pending | — |
| 36 | Pending | — | R36 / — | Pending | — |
| 37 | Pending | — | R37 / — | Pending | — |
| 38 | Pending | — | R38 / — | Pending | — |
| 39 | Pending | — | R39 / — | Pending | — |
| 40 | Pending | — | R40 / — | Pending | — |

### 7.2 Topic-level readiness checklist

Mark complete only when all three corresponding questions have independently reached 2 and all applicable lesson-specific gates are completed. Integrated questions require their own reasoning and any related required live evidence. No score can compensate for unsafe activity or fabricated evidence.

- [ ] Topic 01: Electric signals, voltage and digital states — questions 1–3, all corrected independently.
- [ ] Topic 02: Transistors as switches and CMOS intuition — questions 4–6, all corrected independently.
- [ ] Topic 03: Boolean algebra and truth tables — questions 7–9, all corrected independently.
- [ ] Topic 04: AND, OR, NOT, XOR, NAND and NOR gates — questions 10–12, all corrected independently.
- [ ] Topic 05: Combinational versus sequential logic — questions 13–15, all corrected independently.
- [ ] Topic 06: Multiplexers, decoders and encoders — questions 16–18, all corrected independently.
- [ ] Topic 07: Half adders, full adders and binary arithmetic — questions 19–21, all corrected independently.
- [ ] Topic 08: Arithmetic logic unit from gates — questions 22–24, all corrected independently.
- [ ] Topic 09: Latches, flip-flops and registers — questions 25–27, all corrected independently.
- [ ] Topic 10: Clocks, clock edges and synchronization — questions 28–30, all corrected independently.
- [ ] Topic 11: Counters and finite-state machines — questions 31–33, all corrected independently.
- [ ] Topic 12: Datapaths and control signals — questions 34–36, all corrected independently.
- [ ] Integrated questions 37–40 independently corrected; diagrams, diagnosis and evidence distinctions explained.
- [ ] Every identified gap has an explicit retry, result and remediation record.
- [ ] Required simulator checks are complete where prescribed; unresolved live gates are marked pending.
- [ ] Safety veto cleared: only authorized local simulation, no unsafe physical experiments, no credential exposure.
- [ ] Evidence-integrity veto cleared: no invented observations, concealed mismatches or copied expected values marked as actual results.

### 7.3 Example of a remediation entry (illustrative only)

A learner who confuses carry and overflow might answer question 21 with C=1 because 9 exceeds 7. That confuses unsigned and signed ranges. Review topic 07, derive c3 and c4 for a new pair, and attempt R21 without the key. The predicted new result is not an actual simulator measurement. Leave the observed result and score pending until the learner performs the work. Preserve the original error, then append the correction and any independently observed evidence.

### 7.4 Evidence template for practical follow-up

| Case ID | Tool/version and revision | Width and event | Inputs and initial Q | Independently derived expected values | Actual observed values | Evidence reference | Status |
|---|---|---|---|---|---|---|---|
| — | — | — | — | — | — | — | Pending |

For combinational cases allow outputs to settle. For sequential tests use manual clock, keep inputs stable around the rising edge, log pre-edge R/flags and post-edge Q separately. Do not assume a tick is a complete cycle. Retain non-edge observations and compare all applicable outputs. The written solution key is never an actual test log. If the simulator is unavailable, complete the paper work and mark live gates pending; use an approved environment later. Do not connect independent outputs or use a physical circuit for these exercises.

## 8. Completion decision and next activity

This file is complete as formative preparation only when all 40 core items are independently corrected and recorded. The initial diagnostic score is not a grade or substitute for individual mastery. Continue to the guided laboratory only after prerequisite lesson gates are met; use formative results to target remediation during practical work. The guided lab is `Labs/01-simulate-an-adder-register-and-mini-datapath-guided-lab.md`, followed by independent lab practice and the assessed project. The distinct `module-review-and-mastery-check.md` provides the fresh summative assessment after the required work; its questions and thresholds are not replaced by this bank. Passing written questions alone is not module exit, production readiness or professional certification.

