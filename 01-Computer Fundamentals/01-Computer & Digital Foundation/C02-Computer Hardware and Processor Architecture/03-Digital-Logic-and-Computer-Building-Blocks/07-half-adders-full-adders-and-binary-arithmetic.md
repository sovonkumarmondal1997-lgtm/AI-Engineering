# 07 — Half Adders, Full Adders and Binary Arithmetic

**Version:** 1.0 | **Level:** Beginner — Stage 0 | **Lesson:** L07

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C02-Computer Hardware and Processor Architecture/`  
**Module:** `03-Digital-Logic-and-Computer-Building-Blocks/`

**Previous:** [06-multiplexers-decoders-and-encoders.md](06-multiplexers-decoders-and-encoders.md)  
**Next:** [08-arithmetic-logic-unit-from-gates.md](08-arithmetic-logic-unit-from-gates.md)

## 1. Introduction: how hardware adds numbers

You already know how to add binary numbers on paper. A computer cannot use a pencil: it must produce a result through electrical signals and circuits. An **adder** is a combinational circuit that computes addition on binary inputs. It combines gates whose truth tables you know to produce sum bits and carry bits. Larger arithmetic circuits are constructed by connecting smaller ones with explicit interfaces.

The purpose of this lesson is not to memorize the layout of an adder but to derive it, explain its internal behavior, construct it, and verify its outputs. A half adder handles two bits. A full adder includes a carry from a less significant position. Connecting full adders gives a ripple-carry adder. The resulting circuit will become the arithmetic core of the four-bit ALU in topic 08 and the later mini-datapath project.

A four-bit circuit does not magically become five bits when the answer is too large. It returns four result bits and a separate carry output. The same result bits can be interpreted as unsigned or signed two's-complement values. The meaning of an out-of-range result depends on that interpretation. We will distinguish those cases explicitly.

## 2. Prerequisites and outcomes

Review Module 02's binary place value, fixed width, unsigned ranges, two's-complement representation and binary addition/subtraction. Recall Boolean operations from topic 03, gate functions from topic 04, combinational behavior from topic 05 and signal selection and bit mapping from topic 06. Use the readiness and safety rules in [README.md](README.md) and [Labs/README.md](Labs/README.md).

### 2.1 Readiness diagnostic

Attempt without the key. Explain each answer, not just the number.

1. What decimal number is `1011` unsigned? What is it as four-bit two's complement?
2. What are the unsigned and signed ranges for four bits?
3. What are `1 ⊕ 1`, `1 ∧ 1`, and ordinary integer `1 + 1`?
4. Calculate `1111 + 0001` at width four, with carry kept separately.
5. Identify the LSB and MSB in `0101`. Does a combinational circuit need a clock to compute?
6. Explain why a four-bit bus cannot be connected directly to a one-bit gate port without a suitable mapping.

**Key:** 1. 11 unsigned, −5 signed. 2. 0–15 and −8–7. 3. 0, 1 and 2. 4. `0000`, carry 1. 5. LSB is rightmost 1, MSB is leftmost 0; no clock is required by a combinational adder. 6. The port expects one bit, so choose a specific bit with a splitter or use a compatible multi-bit gate. If any response requires guidance, review the owning lesson and retry with fresh inputs.

### 2.2 Learning objectives

By the end, independently derive and test all half-adder and full-adder rows; build a four-stage ripple adder from full adders; trace the carry from bit 0 to bit 3; compute four-bit sums, final carry and signed overflow by two methods; explain subtraction by complement-plus-one and its no-borrow convention; collect actual simulator evidence separately from expected results; and explain why ripple delay grows with the carry path.

**M (master now):** the HA, FA, four-bit ripple chain, fixed-width addition, carry and overflow, and required functional simulation. **I (introductory):** complement-plus-one subtraction as a reuse of the adder and the existence of faster carry structures. **D (deferred):** carry-lookahead derivation, detailed timing optimization, transistor sizing, HDL, processor-specific flags, and physical circuit design. Subtraction's operation selection is developed in topic 08.

## 3. Notation and arithmetic foundations

| Symbol | Meaning |
|---|---|
| A, B | Input bits or vectors, depending on the declared width |
| S, SUM | Sum output; S is a bit in HA/FA and a vector in ADD4 |
| Cin, Cout | Incoming and outgoing carry bits |
| c0 ... c4 | Carry wires of the four-stage adder; c0 enters bit 0, c4 exits bit 3 |
| Ai, Bi, Si | Bit i of the relevant vector, i=0 for LSB |
| ¬, ∧, ∨, ⊕ | NOT, AND, inclusive OR, XOR respectively |
| +, − | Ordinary integer addition and subtraction, not Boolean operators |
| mod 16 | Nonnegative remainder after division by 16 |
| C | HA carry or final carry of ADD4 as explicitly defined |
| Vflag | Signed overflow indicator, not a voltage |

The least significant bit (LSB) is rightmost and has weight 1; the most significant bit (MSB) of a four-bit word is leftmost and has unsigned weight 8. `A[3:0]` denotes four bits, from A3 through A0. In a four-bit signed two's-complement interpretation the weights are −8, 4, 2, 1. The same `1010` means 10 unsigned and −6 signed. The circuit operates on bits, not on an invisible label saying signed or unsigned.

### 3.1 Why a carry exists

Ordinary decimal addition carries when a column reaches ten. Binary carries when a column reaches two. When you add one and one, the exact total is two, written `10` in binary. The low bit is zero and the next-position contribution is one. That is the origin of the separate sum and carry signals.

| Column arithmetic | Binary total | Sum bit | Carry to next position |
|---|---|---|---|
| 0+0 | 00 | 0 | 0 |
| 0+1 | 01 | 1 | 0 |
| 1+0 | 01 | 1 | 0 |
| 1+1 | 10 | 0 | 1 |
| 1+1+1 | 11 | 1 | 1 |

If the total is t, the sum bit is the remainder on division by two and carry is the integer quotient. For totals 0 through 3 the quotient is also a single bit. This is why the next stage needs only a one-bit carry input. The identity `t = S + 2C` checks that no numerical information has been lost at the single-column boundary.

## 4. Half adder (HA)

The half adder adds two individual bits without an incoming carry. It has two input ports A,B and two separate output ports S,C. The sum is one when exactly one input is one; the carry is one when both are one. The truth table immediately gives two familiar gate functions.

`S = A ⊕ B`  
`C = A ∧ B`

The arithmetic identity is `A+B = S+2C`. The expressions on the left of the gate equations are bit signals; the plus sign in the identity is ordinary arithmetic.

| A | B | S | C |
| --- | --- | --- | --- |
| 0 | 0 | 0 | 0 |
| 0 | 1 | 1 | 0 |
| 1 | 0 | 1 | 0 |
| 1 | 1 | 0 | 1 |

```text
A ──> [XOR input 0] ┐
B ──> [XOR input 1] ┘ XOR ──> S
A ──> [AND input 0] ┐
B ──> [AND input 1] ┘ AND ──> C
```

For clarity, the labels describe two independent nets A and B; they are never joined. Implement the following explicit connections: A feeds XOR input 0 and AND input 0; B feeds XOR input 1 and AND input 1. The two gate outputs are distinct.

### 4.1 Worked example

A=1 and B=1. XOR returns 0 because both operands are equal. AND returns 1 because both are asserted. Therefore S=0 and C=1. The two-bit exact answer is `CS=10`, or 2 decimal. Verify: `1+1=0+2×1=2`.

A=0 and B=1 gives S=1, C=0, and the exact total is `01`. Notice that the result of XOR differs from OR when both inputs are 1. Using OR for the sum would incorrectly make the pair `11` represent three for 1+1.

### 4.2 Why the half adder is not enough

In a multi-bit calculation the next column may already receive a carry. For example, when adding `0011` and `0001`, bit 0 creates a carry; bit 1 must add its two local operand bits and that incoming carry. A half adder has no port to accept the third bit. The full adder solves this problem.

## 5. Full adder (FA)

A full adder adds A, B and Cin, producing S and Cout. The arithmetic contract is `A+B+Cin=S+2Cout`. Its three independent binary inputs give eight possible rows. Sum equals the parity of the three bits (1 for an odd number of ones); carry equals 1 if at least two inputs are one.

| A | B | Cin | S | Cout |
| --- | --- | --- | --- | --- |
| 0 | 0 | 0 | 0 | 0 |
| 0 | 0 | 1 | 1 | 0 |
| 0 | 1 | 0 | 1 | 0 |
| 0 | 1 | 1 | 0 | 1 |
| 1 | 0 | 0 | 1 | 0 |
| 1 | 0 | 1 | 0 | 1 |
| 1 | 1 | 0 | 0 | 1 |
| 1 | 1 | 1 | 1 | 1 |

### 5.1 Derivation using two half adders

First add A and B using HA1. Its outputs are the intermediate sum P and intermediate carry G. Then add P and Cin using HA2. Its outputs are final sum S and intermediate carry H. Either carry indicates a contribution to the next column, so OR them.

- `P=A⊕B` (propagate term), `G=A∧B` (generate term).
- `S=P⊕Cin` and `H=P∧Cin`.
- `Cout=G∨H=G∨(P∧Cin)`.

Why can we OR the two carries instead of adding them? G=1 requires A=B=1; then P=0, so H=0. Conversely H=1 requires P=1, which means A and B differ; then G=0. They cannot both be 1 for valid binary inputs. Thus G+H as ordinary arithmetic equals G∨H here. Combining the two half-adder identities yields the full-adder identity: `A+B=P+2G`, `P+Cin=S+2H`, therefore `A+B+Cin=S+2(G+H)=S+2Cout`.

Original functional diagram:

```text
A,B --> [HA1] --P--> [HA2] --> S
          |G           ^ |H
          |          Cin |
          v              v
         input 0 [OR] input 1
                   |
                  Cout
```

The two wires entering OR are G and H; Cin feeds HA2, not the OR directly. This is a functional diagram, not a standardized electrical schematic. Explicit port wiring takes precedence over visual position.

### 5.2 Intermediate signal verification

| A | B | Cin | P | G | H | S | Cout |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 0 | 0 | 1 | 0 | 0 | 0 | 1 | 0 |
| 0 | 1 | 0 | 1 | 0 | 0 | 1 | 0 |
| 0 | 1 | 1 | 1 | 0 | 1 | 0 | 1 |
| 1 | 0 | 0 | 1 | 0 | 0 | 1 | 0 |
| 1 | 0 | 1 | 1 | 0 | 1 | 0 | 1 |
| 1 | 1 | 0 | 0 | 1 | 0 | 0 | 1 |
| 1 | 1 | 1 | 0 | 1 | 0 | 1 | 1 |

For `A=1,B=0,Cin=1`: P=1, G=0, S=1⊕1=0, H=1∧1=1, Cout=0∨1=1. Check `1+0+1=0+2×1`.

For `A=B=Cin=1`: P=0, G=1, S=0⊕1=1, H=0, Cout=1. Check `3=1+2×1`.

The carry can also be expressed as `(A∧B)∨(A∧Cin)∨(B∧Cin)`: at least two asserted bits. This is useful as an independent reasoning method. Do not replace the required two-HA implementation with a black-box adder.

## 6. Four-bit ripple-carry adder

A ripple-carry adder connects the carry output of each stage to the carry input of the next more significant stage. Each stage also receives its own A and B bit. The sum bits are collected in MSB-to-LSB order. Carry propagation is from LSB to MSB, which is the opposite direction to reading a printed binary number from left to right.

Original functional diagram:

```text
c0 --> [FA0] --c1--> [FA1] --c2--> [FA2] --c3--> [FA3] --c4
       A0 B0         A1 B1         A2 B2         A3 B3
         |S0           |S1           |S2           |S3
Output S3 S2 S1 S0; carry out c4. Carry travels LSB to MSB.
```

### 6.1 ADD4 interface and connection contract

| Port | Direction | Width | Meaning |
|---|---|---:|---|
| A[3:0] | input | 4 | Operand A |
| B[3:0] | input | 4 | Operand B |
| Cin (c0) | input | 1 | External carry-in; set to 0 for ordinary addition |
| SUM[3:0] | output | 4 | Four-bit result |
| c3 | output | 1 | Carry into sign position |
| c4 | output | 1 | Final carry-out |

Expose internal c1 and c2 using probes in the circuit; they are not required ADD4 external ports. Derive Vflag with XOR of c3 and c4 in a test wrapper (or as a labeled additional observation), without changing the core interface used by the later ALU. C is the final carry, c4. There is no clock or state in ADD4. Inputs and outputs must be allowed to settle.

| Stage | Inputs | Outputs | Connection of carry |
|---|---|---|---|
| FA0 | A0, B0, c0 | S0, c1 | c1 goes to FA1 |
| FA1 | A1, B1, c1 | S1, c2 | c2 goes to FA2 |
| FA2 | A2, B2, c2 | S2, c3 | c3 goes to FA3 and flag observation |
| FA3 | A3, B3, c3 | S3, c4 | c4 is final carry |

Each stage implements the same function. No stage counts time or stores the carry. A carry is just a signal from combinational logic; the gates react as their inputs change. Four full adders are used here even though FA0 could be simplified to a half adder if Cin were permanently zero. Keeping it a full adder supports external carry-in and later subtraction.

### 6.2 Why this gives the correct multi-bit sum

At each position i, `Ai+Bi+ci=Si+2c(i+1)`. Multiply by the place weight `2^i` and add all four equations. Every internal carry contribution cancels with its use at the next stage. This leaves the exact unsigned identity:

`A_unsigned + B_unsigned + c0 = SUM_unsigned + 16×c4`.

Therefore `SUM=(A+B+Cin) mod 16`. For ordinary addition, c0=0. For n bits, replace 16 by `2^n`; the final carry is cn. The identity concerns unsigned bit-pattern values and does not by itself define signed overflow.

### 6.3 Original worked trace: 0111 + 0011

Set c0=0. From the rightmost column, compute each FA row and send its carry to the next stage.

| i | Ai | Bi | ci | Si | c(i+1) |
| --- | --- | --- | --- | --- | --- |
| 0 | 1 | 1 | 0 | 0 | 1 |
| 1 | 1 | 1 | 1 | 1 | 1 |
| 2 | 1 | 0 | 1 | 0 | 1 |
| 3 | 0 | 0 | 1 | 1 | 0 |

Read S3S2S1S0=`1010`. The final carry c4=0. Exact unsigned sum is 7+3=10, within 0–15. Signed interpretation of the operands is also 7+3=10, but 10 lies outside −8…7. `1010` as signed is −6, so signed overflow occurred. Carry into sign position c3=1, carry out c4=0, hence `Vflag=1⊕0=1`.

### 6.4 Contrast: 1111 + 0001

| i | Ai | Bi | ci | Si | c(i+1) |
| --- | --- | --- | --- | --- | --- |
| 0 | 1 | 1 | 0 | 0 | 1 |
| 1 | 1 | 0 | 1 | 0 | 1 |
| 2 | 1 | 0 | 1 | 0 | 1 |
| 3 | 1 | 0 | 1 | 0 | 1 |

All four result bits are zero, final carry 1. Unsigned 15+1=16 is not representable in four bits, but the exact unsigned total is recoverable as `16×1+0`. Signed operands are −1 and +1; exact signed sum 0 fits. Here c3=c4=1, so Vflag=0. Never conclude that the carry always indicates signed overflow.

## 7. Fixed-width arithmetic: carry versus signed overflow

For width four, unsigned numbers range from 0 through 15, and signed two's-complement numbers range from −8 through 7. The hardware produces four result bits regardless of interpretation. The unsigned carry flag C is 1 for addition with exact unsigned total at least 16. Signed overflow means the exact signed sum cannot be represented at the declared width.

### 7.1 Two independent methods

**Method A — gate/bit trace:** calculate the four stages, record c0…c4, then calculate `C=c4` and `Vflag=c3⊕c4`.

**Method B — arithmetic oracle (independent expected-result rule):** convert both inputs to unsigned integers; compute exact total including Cin, divide by 16 for carry, retain remainder for SUM. Then independently decode the original operands as signed integers, add Cin and check whether the signed total is below −8 or above +7. Do not decide overflow merely by decoding the already truncated result. For valid inputs both methods must agree.

For ordinary addition with Cin=0 the sign rule is: two operands with the same sign bit produce a result with the opposite sign bit exactly when signed overflow occurs. Opposite-sign operands cannot overflow in ordinary two-operand addition. The carry-XOR rule remains suitable for the adder with external Cin as well; use the exact signed total to cross-check that case.

### 7.2 Why XOR of the sign-position carries works

At the MSB let the input bits be A3 and B3. If both are 0, c4 is 0, and S3=c3. A negative sign in the result occurs exactly when c3=1. If both are 1, c4 is 1 and S3=c3. A nonnegative sign occurs exactly when c3=0. When A3 and B3 differ, the carry out is equal to the incoming carry and overflow is absent. Thus the XOR detects the two cases where the signed range is exceeded. The four-bit calculation uses c3 and c4; for width n the corresponding pair is c(n−1), cn.

| A3 | B3 | c3 | S3 | c4 | Vflag |
| --- | --- | --- | --- | --- | --- |
| 0 | 0 | 0 | 0 | 0 | 0 |
| 0 | 0 | 1 | 1 | 0 | 1 |
| 0 | 1 | 0 | 1 | 0 | 0 |
| 0 | 1 | 1 | 0 | 1 | 0 |
| 1 | 0 | 0 | 1 | 0 | 0 |
| 1 | 0 | 1 | 0 | 1 | 0 |
| 1 | 1 | 0 | 0 | 1 | 1 |
| 1 | 1 | 1 | 1 | 1 | 0 |

### 7.3 Boundary examples

| A | B | Cin | S | c0,c1,c2,c3,c4 | C | Vflag | Unsigned exact total | Signed exact total |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 0000 | 0000 | 0 | 0000 | 0,0,0,0,0 | 0 | 0 | 0 | 0 |
| 0011 | 0101 | 0 | 1000 | 0,1,1,1,0 | 0 | 1 | 8 | 8 |
| 1111 | 0001 | 0 | 0000 | 0,1,1,1,1 | 1 | 0 | 16 | 0 |
| 0111 | 0001 | 0 | 1000 | 0,1,1,1,0 | 0 | 1 | 8 | 8 |
| 1000 | 1000 | 0 | 0000 | 0,0,0,0,1 | 1 | 1 | 16 | -16 |

Notice the four possible (C,Vflag) pairs: (0,0), (0,1), (1,0), and (1,1). They occur in ordinary addition. In `1000+1000` both flags are 1: unsigned 8+8=16, signed −8−8=−16; both are outside their respective four-bit ranges. Neither flag is a universal indication that the bit-level result is wrong: the truncated result is exactly what the interface specifies.

A five-bit sum formed by prepending C is useful for unsigned arithmetic; it is not a general signed extension. For signed widened arithmetic, first sign-extend the operands and perform the wider addition. Do not widen the required ADD4 output to avoid documenting overflow.

## 8. Introductory subtraction by reusing addition

At a fixed width, complementing every bit of B gives `¬B`. For four bits, its unsigned value equals `15−B_unsigned`. Adding one gives the additive inverse modulo 16: `B+¬B+1=16`. Hence `A−B` has the same four-bit result as `A+¬B+1`. In this specific implementation feed the complemented B into ADD4 and set c0=1. No new subtractor gates are required for this demonstration except the bitwise inversion; the next lesson implements configurable inversion and selection.

### 8.1 Original example: 0011 − 0101

A=`0011` (3), B=`0101` (5), Bprime=`1010` (10 unsigned). Add `0011+1010+1` = 14 unsigned, giving `1110`, c4=0. As signed, `1110` means −2, the exact difference 3−5. No signed overflow.

| i | Ai | Bi | ci | Si | c(i+1) |
| --- | --- | --- | --- | --- | --- |
| 0 | 1 | 0 | 1 | 0 | 1 |
| 1 | 1 | 1 | 1 | 1 | 1 |
| 2 | 0 | 0 | 1 | 1 | 0 |
| 3 | 0 | 1 | 0 | 1 | 0 |

For this complement-plus-one convention C=1 means **no unsigned borrow** because the exact transformed unsigned total is `A + (15−B) + 1 = 16 + A−B`, which reaches 16 exactly when A≥B. When C=0, the unsigned subtraction required a borrow. The signed overflow output is still c3 XOR c4 of the transformed adder, which can be independently checked using the exact signed difference of the original operands. Other instruction sets may expose borrow with opposite polarity; this lesson does not impose a universal processor convention.

| Original A | Original B | Bprime | SUM | c3 | C (c4) | Vflag | Exact signed difference |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 0011 | 0101 | 1010 | 1110 | 0 | 0 | 0 | -2 |
| 0101 | 0011 | 1100 | 0010 | 1 | 1 | 0 | 2 |
| 1000 | 0001 | 1110 | 0111 | 0 | 1 | 1 | -9 |
| 0000 | 0000 | 1111 | 0000 | 1 | 1 | 0 | 0 |

The result of `1000−0001` has unsigned meaning 7 but signed operands −8 and 1 give −9, outside range. The result `0111` and Vflag=1 demonstrate why the signed subtraction check uses the original B, not its complemented interpretation alone.

## 9. Engineering trade-offs and applications

Ripple carry is easy to explain, implement and debug: use one repeated FA contract. But a change at a low-order input can affect many later carry stages. With nonzero physical gate delays, the longest relevant path may grow with width. A wider circuit is not guaranteed to take exactly n times a fixed delay: actual paths, loads, gate implementation and timing constraints matter. Faster carry structures exist, but their derivation and physical timing optimization are deferred. The logical truth table proves neither propagation delay nor maximum clock frequency.

An adder is a building block in CPU arithmetic, address calculation, counters and arithmetic units. In the next lesson the ALU will select addition, subtraction and bitwise results. Later registers hold values between clock events; an adder itself does not. In AI infrastructure and ML engineering, integer arithmetic is part of numerical kernels, quantized operations and address generation, but real accelerators have many additional circuits and architectures. This four-bit exercise is not a model of accelerator throughput. Software and data engineering benefit from understanding fixed-width boundaries and explicit numerical contracts; production language overflow behavior must be checked separately. In DevOps/SRE, the same discipline of specifying invariants, verifying boundaries, and retaining evidence applies to reliability tests. These are downstream connections, not additional mastery requirements.

## 10. Guided simulation: build and test, not just observe

Read [Labs/README.md](Labs/README.md) and [Projects/project-acceptance-criteria.md](Projects/project-acceptance-criteria.md). Use an authorized local graphical simulator such as Logisim-evolution, paper, calculator and a text editor. Check the installed tool version and component help; UI names and defaults can vary. Use a disposable work area and save circuit revisions before changing them. No accounts, cloud resources, physical wiring, outlet probing, soldering, HDL or elevated privileges are required. Do not connect independently driven outputs. Do not infer real voltages or transistor timing from a functional digital simulation.

### 10.1 Preflight and component inventory

Create a new local circuit project in the authorized workspace. Record OS, tool version, project revision and binary display radix in [learning-notes.md](learning-notes.md). Use input pins, output pins, 2-input XOR, AND and OR gates (1-bit data width for HA and FA), subcircuit instances, splitters for four-bit buses, and probes for intermediate carries. Inspect the pin direction, width, connected net and actual bit numbering. An output probe displays a value; an output pin defines an external interface. Use the proper pin for a reusable subcircuit port. Select the circuit-edit tool to place components and the input-interaction/Poke tool to toggle values. Enable ordinary functional propagation; there is no clock to tick. If inputs can float or be undefined, drive them explicitly. Save a copy before troubleshooting.

### 10.2 Construct HA

1. Add a reusable circuit named HA. Place two one-bit input pins, A and B, and two one-bit output pins, S and C. Label them.
2. Place one two-input XOR and one two-input AND. Fan out A to each input 0; fan out B to each input 1. Check that the separate A and B nets are not shorted.
3. Wire XOR output to S and AND output to C. Check each connection and width; neither output may drive the other output.
4. Predict the four rows by hand, using the integer identity. Toggle A and B, wait for settling, then record both outputs for each row. Save the editable HA.

| ID | A | B | Expected S | Expected C | Observed S,C | Evidence / status |
| --- | --- | --- | --- | --- | --- | --- |
| HA01 | 0 | 0 | 0 | 0 | Not run | Pending |
| HA02 | 0 | 1 | 1 | 0 | Not run | Pending |
| HA03 | 1 | 0 | 1 | 0 | Not run | Pending |
| HA04 | 1 | 1 | 0 | 1 | Not run | Pending |

### 10.3 Construct FA from two HA instances

1. Add a reusable FA circuit with three one-bit input pins A, B, Cin and two output pins S, Cout.
2. Instantiate two copies of HA and an OR gate. Use port labels or installed tool help to identify inputs and outputs; do not guess based on drawing position.
3. Connect A and B to HA1. Connect HA1.S (P) to HA2.A; Cin to HA2.B. Connect HA2.S to S. Connect HA1.C (G) and HA2.C (H) to the two OR inputs; OR output goes to Cout.
4. Add probes to P, G and H if desired. Check all eight input rows, including all ones and both cases where a carry can be produced. Save and retain the earlier HA evidence.

| ID | A | B | Cin | Expected S | Expected Cout | Observed S,Cout | Evidence / status |
| --- | --- | --- | --- | --- | --- | --- | --- |
| FA01 | 0 | 0 | 0 | 0 | 0 | Not run | Pending |
| FA02 | 0 | 0 | 1 | 1 | 0 | Not run | Pending |
| FA03 | 0 | 1 | 0 | 1 | 0 | Not run | Pending |
| FA04 | 0 | 1 | 1 | 0 | 1 | Not run | Pending |
| FA05 | 1 | 0 | 0 | 1 | 0 | Not run | Pending |
| FA06 | 1 | 0 | 1 | 0 | 1 | Not run | Pending |
| FA07 | 1 | 1 | 0 | 0 | 1 | Not run | Pending |
| FA08 | 1 | 1 | 1 | 1 | 1 | Not run | Pending |

### 10.4 Construct ADD4

1. Add ADD4 with 4-bit input pins A and B, one-bit Cin and output pins SUM (4), c3 (1), c4 (1). Instantiate four copies of FA. Label FA0 through FA3 in increasing significance.
2. For A and B, use a splitter configured for a four-bit combined width and four single-bit branches. Inspect mapping in the actual component properties. Confirm A0 and B0 are the weight-one bits, not the leftmost printed bit. Alternatively test with four individual one-bit inputs per operand first, then assemble the required bus interface.
3. Connect each Ai/Bi to FAi.A/B. Connect Cin to FA0.Cin. Wire FA0.Cout→FA1.Cin, FA1.Cout→FA2.Cin and FA2.Cout→FA3.Cin. Label c1, c2, c3 and connect c3 to the external c3 port. FA3.Cout feeds c4.
4. Combine the sum outputs using a correctly mapped splitter, connecting Si to bit i. Join the combined output to SUM. Never join separate sum wires directly into a single one-bit wire. Label/probe c0…c4. Create a test wrapper or separate indicator XOR for Vflag. No feedback path or clock is needed.
5. Verify mapping using one-hot input values: B=0000, Cin=0, A=0001, 0010, 0100, 1000. SUM should match A each time, C=0 and Vflag=0. These preflight predictions do not replace the ten required test cases.
6. For each required test below, predict every bit and carry on paper; independently calculate the exact unsigned and signed totals; set the inputs and observe only after settling. Record the actual SUM, carry chain and Vflag. Check that the output width remains four and c0 is explicitly zero in ordinary addition.

### 10.5 Required multi-bit test plan

The first five cases are prescribed by the roadmap. The last five are additional practice cases. Predict them before opening the key in Section 12. All ten must be verified in your simulator. Project P04 later has a distinct set of eight supplied plus at least four fresh ADD4 cases including Cin=1; do not treat this lesson as automatic project acceptance.

| ID | A | B | Cin | My expected SUM/C/Vflag and carries | Observed SUM/C/Vflag and carries | Evidence / status |
| --- | --- | --- | --- | --- | --- | --- |
| L07-A01 | 0000 | 0000 | 0 | — | Not run | Pending |
| L07-A02 | 0011 | 0101 | 0 | — | Not run | Pending |
| L07-A03 | 1111 | 0001 | 0 | — | Not run | Pending |
| L07-A04 | 0111 | 0001 | 0 | — | Not run | Pending |
| L07-A05 | 1000 | 1000 | 0 | — | Not run | Pending |
| L07-A06 | 0101 | 0010 | 0 | — | Not run | Pending |
| L07-A07 | 1001 | 0110 | 0 | — | Not run | Pending |
| L07-A08 | 1100 | 0111 | 0 | — | Not run | Pending |
| L07-A09 | 1111 | 1111 | 0 | — | Not run | Pending |
| L07-A10 | 0110 | 1001 | 0 | — | Not run | Pending |

Use a second run with Cin=1, A=0110 and B=0001, and predict the carry chain, SUM and Vflag (answer in Section 12). This is supplemental practice, not a replacement for any required case. To demonstrate subtraction, set B to 1010 and Cin=1 with A=0011; label this as transformed-input subtraction. Check against Section 8, keeping the original and transformed B values distinct.

## 11. Evidence, fault isolation and common mistakes

For each test record the exact circuit revision, inputs, width, independently derived expected SUM/carries/flags, actual observed values, comparison and evidence path. Use `Not run` for unexecuted tests and `X` for unresolved observed bits; neither is a pass. Do not enter the expected answer as an observation without running the simulator. Save actual editable circuit source; a screenshot by itself cannot demonstrate all cases. Use the following reusable evidence record in learning-notes or authorized workspace.

| Test ID | Revision / tool | Inputs | Expected (method A/B) | Observed | Evidence location | Status / discrepancy |
|---|---|---|---|---|---|---|
| — | — | — | — | Not run | — | Pending |

If no suitable simulator is available, complete the paper derivations but mark the practical gate pending. Do not claim that paper or a reference-model calculation is a simulator observation.

| Symptom | Possible cause | Diagnostic and correction |
|---|---|---|
| HA gives S=1 for A=B=1 | OR substituted for XOR | Compare gate truth table; replace with XOR and repeat all four cases. |
| FA fails when Cin=1 | HA2 or carry OR miswired | Probe P, G, H for A=1,B=0,Cin=1; expect 1,0,1. Check Cin enters HA2. |
| `0001+0001` gives 0000 rather than 0010 | Carry chain disconnected | Expect c1=1; trace from FA0 to FA1. Repair and retest all cases. |
| One-hot preflight maps 0001 to 1000 | Splitter reversed | Inspect branch-to-bit mapping; verify each position independently. |
| Every input has wrong output or unresolved value | Width mismatch or missing input | Confirm all one-bit and four-bit ports, defined c0, connected pins and propagation settings. |
| SUM correct but Vflag wrong | XOR uses c4 twice or wrong internal carry | Probe c3/c4 separately; test `0111+0001` and `1111+0001`. |
| SUB produces result one too small modulo 16 | Cin left at 0 | Confirm Bprime and c0=1; retry transformed subtraction. |
| Results change while inputs change | Transient propagation | Let signals settle; no clock is needed. Do not claim timing measurements from this observation. |

For independent fault practice, use a disposable copy: disconnect c1 from FA1 and explicitly drive FA1.Cin=0, never leave it floating. Predict `0001+0001` with Cin=0; the faulty circuit gives `0000` rather than `0010`. Record the fault and repair in the notes; restore the original carry connection and rerun the boundary tests. Do not alter a frozen evidence copy. If a failure is observed, preserve the original result, explain the hypothesis and link the corrected run separately.

## 12. Practice exercises and worked answer key

Attempt these before checking the solutions. Show the intermediate gates, carry chain and decimal checks where relevant.

1. Derive the HA equations from its four rows. Explain the binary representation of 1+1.
2. For A=0,B=1,Cin=1 and A=B=Cin=1, derive P,G,H,S,Cout and verify the arithmetic identity.
3. Explain why G and H cannot both be 1 in the two-HA design.
4. Draw the carry path for four full adders and label which carry enters/exits the sign position.
5. Trace `0111+0011` by hand, then explain its signed and unsigned interpretations.
6. Compute the ten required tests in Section 10.5 by both methods.
7. Compute `0110+0001+Cin` for Cin=1.
8. Compute four-bit `0011−0101` using complement-plus-one. Interpret C and Vflag.
9. Can C and Vflag both be 1? Give a four-bit example. Can Vflag=1 while C=0?
10. Explain why a working HA, FA and ADD4 are not proof of the physical timing or power of a manufactured circuit.

<details>
<summary>Worked answers — open after attempting</summary>

1. Sum is 1 exactly for differing inputs, so XOR; carry is 1 exactly when both inputs are 1, so AND. The exact total is `10`, with sum 0 and carry 1.
2. For 0,1,1: P=1,G=0,H=1,S=0,Cout=1; 2=0+2. For 1,1,1: P=0,G=1,H=0,S=1,Cout=1; 3=1+2.
3. G=1 requires A=B=1, so P=0 and H=0. H=1 requires P=1, so A≠B and G=0.
4. c0→FA0→c1→FA1→c2→FA2→c3→FA3→c4. c3 enters bit 3, c4 leaves it. Each FA also takes its local operand bits and produces its local sum.
5. See Section 6.3: `1010`, c3=1,c4=0,Vflag=1. Unsigned 10 fits; signed 10 does not.

6. Required test key (the carry list is ordered c0 through c4):

| A | B | Cin | S | c0,c1,c2,c3,c4 | C | Vflag | Unsigned exact total | Signed exact total |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 0000 | 0000 | 0 | 0000 | 0,0,0,0,0 | 0 | 0 | 0 | 0 |
| 0011 | 0101 | 0 | 1000 | 0,1,1,1,0 | 0 | 1 | 8 | 8 |
| 1111 | 0001 | 0 | 0000 | 0,1,1,1,1 | 1 | 0 | 16 | 0 |
| 0111 | 0001 | 0 | 1000 | 0,1,1,1,0 | 0 | 1 | 8 | 8 |
| 1000 | 1000 | 0 | 0000 | 0,0,0,0,1 | 1 | 1 | 16 | -16 |
| 0101 | 0010 | 0 | 0111 | 0,0,0,0,0 | 0 | 0 | 7 | 7 |
| 1001 | 0110 | 0 | 1111 | 0,0,0,0,0 | 0 | 0 | 15 | -1 |
| 1100 | 0111 | 0 | 0011 | 0,0,0,1,1 | 1 | 0 | 19 | 3 |
| 1111 | 1111 | 0 | 1110 | 0,1,1,1,1 | 1 | 0 | 30 | -2 |
| 0110 | 1001 | 0 | 1111 | 0,0,0,0,0 | 0 | 0 | 15 | -1 |

7. A=6,B=1,Cin=1 gives exact total 8, SUM=1000, carries 1,1,1,1,0, C=0,Vflag=1. Signed +8 lies outside the four-bit range.
8. Bprime=1010, add 3+10+1=14→1110, c4=0,c3=0,Vflag=0. Unsigned borrow is required; signed −2 fits.
9. `1000+1000`: C=1,Vflag=1. `0111+0001`: C=0,Vflag=1. The unsigned and signed ranges differ.
10. These are functional checks after settling. They do not measure electrical loading, propagation delays in physical gates or energy consumption.

</details>

## 13. Independent mastery and completion gate

Use the roadmap 0/1/2 scale: 0 = cannot do or explain; 1 = can with guidance; 2 = independently correct with explanation. A score of 2 is required for each applicable item. Do not average away a failed requirement. Safety or evidence-integrity failures veto completion. Complete every one-bit case and the ten multi-bit cases in a real authorized simulator before marking the practical requirement complete.

### 13.1 Fresh independent assessment

Without opening the key, reconstruct the HA and FA diagrams from memory. Explain their two arithmetic identities. Choose fresh inputs not copied from the guided examples if an assessor supplies them. As a starter set, independently compute the following additional cases with both methods, and record c0…c4, SUM,C,Vflag. The final case includes an external carry. Explain which flags refer to unsigned and signed arithmetic.

| A | B | Cin | Your prediction |
| --- | --- | --- | --- |
| 0010 | 0110 | 0 | — |
| 1110 | 0011 | 0 | — |
| 1000 | 1111 | 0 | — |
| 0100 | 0011 | 1 | — |

Explain why `c3` and `c4` differ in at least one case. Derive subtraction for `1000−0001`; explain the result, no-borrow and signed overflow. Describe why a broken c1 wire cannot be diagnosed by checking only the final carry. For a fresh test of independence, repeat with different inputs if you consulted the key prematurely.

<details>
<summary>Assessment key — open only after attempting</summary>

| A | B | Cin | S | c0,c1,c2,c3,c4 | C | Vflag | Unsigned exact total | Signed exact total |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 0010 | 0110 | 0 | 1000 | 0,0,1,1,0 | 0 | 1 | 8 | 8 |
| 1110 | 0011 | 0 | 0001 | 0,0,1,1,1 | 1 | 0 | 17 | 1 |
| 1000 | 1111 | 0 | 0111 | 0,0,0,0,1 | 1 | 1 | 23 | -9 |
| 0100 | 0011 | 1 | 1000 | 1,1,1,1,0 | 0 | 1 | 8 | 8 |

For `1000−0001`, Bprime=1110 and Cin=1, unsigned transformed total 23, SUM=0111, C=1, c3=0, c4=1, Vflag=1. Original unsigned 8−1=7 needs no borrow, but signed −8−1=−9 does not fit. A disconnected c1 may produce a wrong low or intermediate sum even when the final carry happens to match; probe the chain and compare all output bits.

</details>

### 13.2 Checklist

| Required evidence | Acceptance | Score (0/1/2) | Evidence reference |
|---|---|---|---|
| Half adder | 4/4 input rows, explain sum and carry | — | — |
| Full adder | 8/8 input rows, built from two HA and OR | — | — |
| Ripple adder | Four FA stages, correct bit mapping and defined c0 | — | — |
| Ten multi-bit cases | All ten correct SUM,C,Vflag; two derivation methods; actual observations | — | — |
| Independent flag reasoning | Explain c3, c4 and signed range independently | — | — |
| Evidence and remediation | Saved editable circuit and test records; any discrepancy resolved and retested | — | — |
| Safety and integrity | No unsafe activity or fabricated observations | Pending | — |

Remediate incorrect items by returning to the appropriate section or earlier module, re-deriving the equations, repairing the disposable circuit, and retesting with new inputs. The ten required multi-bit tests include boundary cases; supplemental assessments support independence. Record what was corrected rather than erasing the failure. The project's additional tests remain separate and pending until performed.

## 14. Summary and next lesson

A half adder implements XOR for sum and AND for carry. Two half adders and OR form a full adder. A ripple chain passes carry toward the more significant bits. The result has a fixed width; c4 is unsigned carry in addition, and c3 XOR c4 is signed overflow in this model. Complementing B and setting Cin=1 reuses the chain for subtraction. Good engineering separates specification, derivation, implementation and observed test evidence. Carry signals are not state and require no clock. Preserve the validated reusable HA, FA and ADD4 designs for [08-arithmetic-logic-unit-from-gates.md](08-arithmetic-logic-unit-from-gates.md), where operation selection, logical results and flag conventions will be combined. Do not proceed until the required mastery and safety/evidence gates are satisfied.

