# 08 — Arithmetic Logic Unit from Gates

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C02-Computer Hardware and Processor Architecture/`  
**Module:** `03-Digital-Logic-and-Computer-Building-Blocks/`  
**Level:** Beginner — Stage 0  
**Version:** 1.0

## 1. Introduction: from a single operation to a configurable unit

A half adder adds two bits. A full adder also accepts an incoming carry. A ripple-carry adder connects several full adders so that a binary number can be added to another number. These circuits have a fixed job. What if the same component must sometimes add two values, sometimes subtract them, and sometimes compare individual bits using logic?

An **arithmetic logic unit (ALU)** is a digital component that performs specified arithmetic and logical operations on input bit patterns. A control input determines which operation's result appears at its output. It may also produce status bits, called **flags**, that describe the result or the arithmetic operation.

In this lesson you will construct a small ALU from the gates, multiplexers and adder subcircuits you already know. It will be called **ALU4**, because it operates on four-bit operands and produces a four-bit result. This is a teaching design, not a commercial processor specification.

Think of a calculator that has two numbers entered and an operation selected. The same two inputs can yield different answers when the operation changes. Our ALU is more primitive than a calculator: it has no keyboard, display software, memory or program execution. Its inputs are signals, its operations are Boolean networks, and its output follows the current inputs after the circuit settles.

```text
              OP (operation selection)
                       |
                       v
 A (4 bits) ------> [ ALU4 ] ------> R (4 bits)
 B (4 bits) ------> [      ] ------> C, Vflag, Z, N (1 bit each)
```

A and B are independent input ports, not connected to one another. OP is a two-bit control port. The diagram is a functional interface, not a physical electrical schematic. There is no clock input. Later, a register will capture an ALU result on a clock edge; here the ALU itself never remembers a previous result.

## 2. Prerequisites, objectives and boundaries

Before continuing, verify that you can independently:

- From Module 02: decode unsigned and four-bit two's-complement numbers; calculate fixed-width addition and subtraction; explain why `1111` can mean either 15 or −1.
- From topic 04: evaluate AND, OR, NOT and XOR; connect gates with the intended number of inputs and bit widths.
- From topic 05: explain the difference between combinational computation and stored state.
- From topic 06: derive a 2-to-1 MUX; identify the four inputs of a 4-to-1 MUX using two selection bits; split and join a bus without reversing bit order.
- From topic 07: construct HA, FA and ADD4, explain `Cin`, `c3`, `c4`, and distinguish carry from signed overflow.
- From [Labs/README.md](Labs/README.md): use a safe local simulator, save a working copy and distinguish expected from observed behavior.

### 2.1 Readiness questions

Attempt these without looking at the answers. Record your evidence in [learning-notes.md](learning-notes.md).

1. What are the unsigned and signed interpretations of `1001`?
2. If a MUX has `D0=0011`, `D1=1100`, what does it output with S=1?
3. What are the four-bit result and final carry of `1111 + 0001`?
4. Calculate `0111 + 0001` at width four. Does signed overflow occur? Does unsigned carry occur?
5. Why is a full adder combinational even when its carry input comes from another full adder?
6. What should you do if a simulator probe shows an unresolved value rather than a bit?

**Check after attempting:** (1) 9 and −7; (2) `1100`; (3) `0000`, carry 1; (4) `1000`, signed overflow 1, final carry 0; (5) each output depends only on the present operands/carry after settling; (6) leave it unresolved in your record, inspect wiring, widths, connections and controls; do not change it into zero in the evidence. Revisit missed prerequisites with different inputs. Each needs score 2 before dependent work.

### 2.2 Learning objectives

At the end of this lesson you should independently be able to explain the ALU4 interface and all four opcodes, derive conditional subtraction from XOR and the carry-in, assemble the arithmetic and bitwise paths, route the selected result, compute all four flags, test boundary and mixed cases, diagnose a wrong result without guessing, and explain why a functional simulation cannot establish physical circuit timing or power.

**Learning depth:** M = master now; I = introductory recognition; D = deferred. Master the exact four-bit contract and verification workflow. Recognize that other ALUs may implement shifts, comparisons, multiplication and other functions (I). Leave processor instruction sets and pipeline scheduling, floating-point, vector/matrix units, timing optimization, HDL and fabrication to later owning modules or specialist study (D).

## 3. Notation, bit widths and the exact contract

### 3.1 How to read the signals

| Symbol | Meaning |
|---|---|
| `A[3:0]`, `B[3:0]` | Four-bit input operands, bit 3 on the left and bit 0 on the right |
| `OP[1:0]` | Two-bit operation selector; OP1 is its most significant bit |
| `R[3:0]` | Four-bit selected result |
| `Bprime` or `B'` | Operand B after optional per-bit inversion |
| `SUM[3:0]` | Low four bits produced by ADD4, even when another path is selected |
| `c0` through `c4` | Carry entering bit 0, through to the carry leaving bit 3 |
| `C` | Visible unsigned carry (ADD) or no-borrow (SUB) flag; zero for logic modes |
| `Vflag` | Visible signed overflow flag; zero for logic modes; not voltage |
| `Z` | Zero-result flag |
| `N` | Selected result's sign-bit flag |
| `¬`, `∧`, `∨`, `⊕` | NOT, AND, OR, XOR |
| `+`, `−`, `mod` | Integer addition, subtraction and nonnegative remainder at the stated modulus |

A bus is a group of signals. The subscript i denotes a particular bit; for example, B2 is the bit with unsigned weight 4. A prime on B in this design specifically names the conditionally complemented operand, not always its complement. `X` in an observation denotes an unknown/unresolved value; do not confuse it with a legitimate operand label in another module.

For a four-bit unsigned pattern `b3 b2 b1 b0`, its numeric value is `8b3 + 4b2 + 2b1 + b0`. For four-bit two's complement it is `−8b3 + 4b2 + 2b1 + b0`. Unsigned range: 0–15. Signed range: −8 to +7. The same wires carry the same bit pattern in both interpretations. An ALU does not magically know which interpretation the surrounding program intends.

### 3.2 Operation contract (M)

The four-bit project ALU accepts every valid binary combination of its operands and OP. It is combinational: no storage or clock. The following is the exact operation table used in the module.

| OP | Function | Result | C | Vflag |
|---|---|---|---|---|
| 00 | ADD | (A+B) mod 16 | c4 | c3⊕c4 |
| 01 | SUB | (A−B) mod 16 | c4 (no borrow) | c3⊕c4 |
| 10 | AND | A∧B bitwise | 0 | 0 |
| 11 | XOR | A⊕B bitwise | 0 | 0 |

`Z=1` exactly when `R=0000`; `N=R3`. Both are defined for all four operations. `C` and `Vflag` are explicitly forced to zero on AND and XOR; the unused adder may internally produce other carry values. Flags are combinational and are NOT stored in our later datapath. This no-borrow convention is specific to this design, not a universal instruction-set rule. All output expectations assume valid binary inputs and settled behavior.

There are 16 possible A patterns, 16 B patterns and 4 OP choices: 1,024 valid input combinations. Exhaustively specifying their meaning does not require printing every row: the operation table and flag equations are a complete compact contract. Functional verification compares particular circuit observations with that contract.

## 4. Internal architecture: assemble reusable blocks

A useful engineering method is to solve small problems separately, verify the subcircuits, then connect them by a declared interface. Reuse the verified ADD4 from topic 07 rather than building a hidden arithmetic component from scratch. The same rule applies to routing logic from topic 06.

The roadmap's functional decomposition is reproduced below.

```text
                 OP ---> sub/control, result MUX and flag gate
 B ---> XOR with sub ---> B' ---\
 A -----------------------------> [ripple adder] ---> SUM,c3,c4
 A,B ---------------------------> [AND4] -----------> AND result
 A,B ---------------------------> [XOR4] -----------> XOR result
 SUM,SUM,AND4,XOR4 ---> [MUX, OP] ---> R ---> Z,N
 c3,c4 ---> [overflow XOR / arithmetic mask] ---> C,Vflag
```

The arrows indicate information flow; a comma-separated list denotes distinct ports or signals. The shared OP signal goes to three destinations: subtraction control, result MUX and arithmetic flag mask. No output feeds an input of the ALU. Each candidate is produced by its own path, but one arithmetic path is shared by ADD and SUB. SUM feeds two distinct data inputs of the result MUX; this is safe fan-out, not two output drivers connected together.

### 4.1 Component responsibilities

| Block | Input | Output | Responsibility |
|---|---|---|---|
| Operation control | OP1, OP0 | sub, arith | Select inversion and arithmetic flag visibility |
| Conditional B inverter | B, sub | Bprime (4) | Pass B or invert all four bits |
| ADD4 | A, Bprime, Cin=sub | SUM, c3, c4 | Four full adders with carry propagation |
| AND4 | A, B | AND_result (4) | Pairwise AND |
| XOR4 | A, B | XOR_result (4) | Pairwise XOR |
| Result MUX | four candidates, OP | R (4) | Route exactly the specified candidate |
| Flag logic | c3, c4, arith, R | C, Vflag, Z, N | Produce visible status bits |

The blocks operate concurrently in the functional abstraction. A change in input propagates through several layers; real paths may settle at different times. An opcode does not cause software to execute individual gates one after another. This circuit has no instruction decoder or stored program; OP is supplied manually in the lesson.

## 5. Shared arithmetic path: ADD and SUB

### 5.1 Conditional inversion and operation control

For subtraction, use `A + ¬B + 1` at width four, as established in topic 07. The complement of a four-bit unsigned value b is `15−b`. Consequently `A + (15−B) + 1 = A−B+16`. Both expressions have the same remainder modulo 16, so the same addition circuit can implement subtraction.

Only OP=`01` should invert B and supply the extra carry-in. OP0 by itself would also be high for XOR (`11`), which would make the internal arithmetic control incorrect for this design. Derive:

```text
sub  = ¬OP1 ∧ OP0
arith = ¬OP1
Bprime_i = B_i ⊕ sub  (i = 0, 1, 2, 3)
c0 = sub
```

| OP1 | OP0 | Operation | sub | arith |
|---|---|---|---|---|
| 0 | 0 | ADD | 0 | 1 |
| 0 | 1 | SUB | 1 | 1 |
| 1 | 0 | AND | 0 | 0 |
| 1 | 1 | XOR | 0 | 0 |

XOR acts as a controlled inverter because `b ⊕ 0 = b` and `b ⊕ 1 = ¬b`. Use four one-bit XOR gates, sharing the one-bit sub control among them. Do not connect a one-bit control directly to a four-bit gate input and assume it is replicated automatically. A width-four XOR block is acceptable only if you explicitly create the four-bit replicated control `[sub,sub,sub,sub]`.

For B=`0011`, sub=0 yields `0011`; sub=1 yields `1100`. Cin changes from 0 to 1 at the same time in the functional model. In an actual circuit, allow the paths to settle before reading the outputs.

### 5.2 Ripple-carry computation

For each bit i from 0 to 3, the full adder operates on A_i, Bprime_i, and c_i:

```text
P_i = A_i ⊕ Bprime_i
G_i = A_i ∧ Bprime_i
SUM_i = P_i ⊕ c_i
c_(i+1) = G_i ∨ (P_i ∧ c_i)
```

The first stage takes c0=sub. The last stage produces SUM3 and c4. Preserve c3, which is the carry entering that last stage. The complete ADD4 interface remains A, B (four bits each), Cin (one bit), SUM (four bits), c3 and c4 (one bit each); at the ALU level, Bprime connects to the ADD4 B port. You can keep c1 and c2 visible as internal probes without changing the external contract.

### 5.3 Carry and no-borrow

For ADD, `C=c4` (in arithmetic mode). If the unsigned sum is 16 or greater, c4=1; otherwise it is 0. The low four bits remain the result. For SUB, the full unsigned adder sum is `A−B+16`, with the original operands interpreted unsigned. When A≥B, the sum is at least 16 and c4=1. When A<B, the sum is below 16 and c4=0. Therefore in this particular subtraction construction C=1 means **no borrow**, including equality, while C=0 means borrow. Example: `0011−0101` gives `1110` with C=0; it represents unsigned wraparound to 14 and signed −2.

### 5.4 Signed overflow

For signed arithmetic, Vflag detects a mathematical result that is not representable in four-bit two's complement. The raw arithmetic overflow signal is `v_raw = c3 ⊕ c4`. These two carries can differ even when the final carry is zero.

Independent mental check: decode A and B as signed, perform the selected integer operation without truncation, then check whether the answer is in −8..+7. If outside that range, Vflag=1 in arithmetic mode. For addition, overflow also occurs exactly when the operands have the same sign and the result sign differs. For subtraction, overflow occurs exactly when the operands have opposite signs and the result sign differs from A. Those sign tests are independent checks of the carry equation, not additional requirements on logic modes.

Do not negate B as a four-bit signed integer, interpret the truncated intermediate as a mathematical integer, then use that as your signed overflow oracle: negating −8 at this width is itself unrepresentable. Use the original signed operands and exact arithmetic instead.

## 6. Logical paths and operation selection

AND and XOR each compare corresponding bits of the **original** operands A and B. They must not use the conditionally inverted operand Bprime.

```text
AND_result_i = A_i ∧ B_i
XOR_result_i = A_i ⊕ B_i
```

For example A=`0110`, B=`0011`:

```text
         0 1 1 0    A
         0 0 1 1    B
AND      0 0 1 0    (both bits must be 1)
XOR      0 1 0 1    (bits must differ)
```

These are bitwise operations, not whole-number truth tests. An AND4 is four independent two-input AND gates (or an equivalent width-four gate). XOR4 is likewise four independent two-input XOR gates.

### 6.1 Result MUX

| OP | MUX input | Connection |
|---|---|---|
| 00 | D0 | SUM |
| 01 | D1 | SUM |
| 10 | D2 | AND_result |
| 11 | D3 | XOR_result |

Both arithmetic modes select SUM, but sub changes how SUM is computed. The MUX is a four-input selector with two selection bits and four-bit data paths. If a built-in MUX is used, explicitly confirm input numbering and enable behavior. Alternatively, construct it from three 2-to-1 four-bit MUXes: select D0/D1 and D2/D3 using OP0, then select between their outputs using OP1. Each data port must be connected, including both copies of SUM. This is not an electrical short between independently driven outputs.

## 7. Status flags and why they matter

### 7.1 Complete flag logic

```text
arith = ¬OP1
C     = arith ∧ c4
Vflag = arith ∧ (c3 ⊕ c4)
Z     = ¬(R3 ∨ R2 ∨ R1 ∨ R0)
N     = R3
```

The raw adder carry and overflow do not depend on the final selection of R. The mask is therefore essential. If OP1=1, both arithmetic flags become zero regardless of their raw values. Zero and sign, however, describe the selected result, so compute them *after* the MUX. A width-four OR gate with two bus inputs is not a reduction OR over a single bus. To implement Z, split R into four one-bit signals, OR them with a four-input one-bit OR (or a tree of two-input ORs), and invert that output. Connect R3 directly to N.

| Flag | What it tells you | What it does not tell you |
|---|---|---|
| C | ADD exceeded unsigned range; SUB had no unsigned borrow when C=1 | Signed overflow; general-purpose CPU carry policy |
| Vflag | ADD/SUB exact signed result outside −8..+7 | Whether unsigned carry occurred |
| Z | All four result bits are zero | Whether the mathematical result before truncation was zero |
| N | Most significant result bit is 1 | Whether signed overflow occurred or the exact mathematical result was negative |

For example, `1000 + 1000` gives a four-bit zero even though the signed result before truncation is −16. Thus Z=1 and Vflag=1 can occur together. On a logic result `1000`, N=1 because bit 3 is 1; do not infer that an arithmetic overflow occurred or that the application interprets the result as signed.

### 7.2 Raw versus visible status example

For A=B=`1000`, in ADD the raw carries are c3=0 and c4=1. The visible flags are C=1 and Vflag=1. With OP=`10` or `11`, sub remains 0 and the arithmetic path still computes the same raw carry values. However, arith=0 and both visible arithmetic flags must be zero. AND selects `1000` (Z=0,N=1), while XOR selects `0000` (Z=1,N=0). This is a strong masking test because merely wiring C to c4 would fail it.

## 8. Worked examples: calculate before you simulate

### 8.1 All four operations for A=0110, B=0011

Both patterns are positive signed and unsigned values, 6 and 3.

**ADD (OP=00):** sub=0; Bprime=`0011`; c0=0.

| i | Ai | Bprime_i | c_i | SUM_i | c_(i+1) |
|---:|---|---|---|---|---|
| 0 | 0 | 1 | 0 | 1 | 0 |
| 1 | 1 | 1 | 0 | 0 | 1 |
| 2 | 1 | 0 | 1 | 0 | 1 |
| 3 | 0 | 0 | 1 | 1 | 0 |

SUM=`1001` (unsigned 9). c3=1, c4=0, so C=0 and Vflag=1. Exact signed sum is 9, outside the signed range. The selected R has bit 3 high and is nonzero, so Z=0,N=1. In four-bit signed interpretation R is −7, not the exact result +9.

**SUB (OP=01):** sub=1; Bprime=`1100`; c0=1. The ordinary unsigned intermediate is 6+12+1=19.

| i | Ai | Bprime_i | c_i | SUM_i | c_(i+1) |
|---:|---|---|---|---|---|
| 0 | 0 | 0 | 1 | 1 | 0 |
| 1 | 1 | 0 | 0 | 1 | 0 |
| 2 | 1 | 1 | 0 | 0 | 1 |
| 3 | 0 | 1 | 1 | 0 | 1 |

SUM=`0011`, c4=1, c3=1; C=1 (no borrow), Vflag=0. Exact signed difference is 3, within range. Z=0,N=0.

**AND (OP=10):** `0110 ∧ 0011 = 0010`, from the bit pairs in Section 6. Both arithmetic flags are masked. Z=0,N=0.

**XOR (OP=11):** `0110 ⊕ 0011 = 0101`. Both arithmetic flags are masked. Z=0,N=0.

| OP | Function | R | C | Vflag | Z | N |
|---|---|---|---|---|---|---|
| 00 | ADD | 1001 | 0 | 1 | 0 | 1 |
| 01 | SUB | 0011 | 1 | 0 | 0 | 0 |
| 10 | AND | 0010 | 0 | 0 | 0 | 0 |
| 11 | XOR | 0101 | 0 | 0 | 0 | 0 |

### 8.2 Two required signed overflow cases

**ADD A=1000, B=1000:** unsigned 8+8=16; the low four bits are `0000`. Carries c3=0, c4=1. C=1, Vflag=1, Z=1, N=0. The exact signed sum is −8+−8=−16, not representable. Notice that N=0 although overflow occurred.

**SUB A=1000, B=0001:** Bprime=`1110`, c0=1; 8+14+1=23 gives `0111`, c3=0, c4=1. C=1 because unsigned 8≥1; Vflag=1 because signed −8−1=−9. Z=0,N=0. Again, a zero sign bit does not imply absence of overflow.

### 8.3 Other important boundary examples

- `1111+0001`: unsigned 15+1=16 → `0000`, C=1, Vflag=0, Z=1,N=0. Signed −1+1=0, so no signed overflow.
- `0011−0101`: unsigned 3−5=−2, remainder 14 → `1110`, C=0, Vflag=0, Z=0,N=1. Signed 3−5=−2 fits.
- `0000−0000`: result `0000`, C=1, Vflag=0, Z=1,N=0. Equality is no-borrow.
- `1000 XOR 0001`: `1001`, C=0,Vflag=0,Z=0,N=1. The sign bit alone says nothing about an arithmetic error.

## 9. Practical implementation: staged graphical simulation

### 9.1 Environment and preflight

Use the authorized local graphical simulator described in [Labs/README.md](Labs/README.md), preferably Logisim-evolution. Record the installed version, operating system, circuit revision and relevant component settings in your notes. Use the installed help to verify the actual pinout and attributes; labels and appearance vary between versions. Do not use online tools with confidential inputs, physical probes, mains electricity, or exposed electronic boards. No coding, FPGA, HDL, paid cloud or physical electrical activity is required.

Open a saved working copy of your topic 07 circuit, not the only copy of its evidence. Confirm HA (4 cases), FA (8 cases) and ADD4 (the previously tested boundary and fresh cases). If evidence is missing or you changed their implementation, rerun the applicable tests. If you cannot run the simulator, finish the paper exercises and mark all practical observations Pending. A paper trace is a prediction, not execution evidence.

### 9.2 Stage A: ADD/XOR subset

This is a preliminary design, not ALU4. Use one-bit MODE=0 for ADD, MODE=1 for XOR, matching the guided laboratory convention. Do not confuse MODE with the final two-bit OP.

1. Create a subcircuit with A and B four-bit input pins, one-bit MODE input, and four-bit result output.
2. Place your verified ADD4. Connect A and B directly and tie Cin to a one-bit constant 0. Keep c3 and c4 observable in the test wrapper.
3. Add XOR4 with two four-bit inputs, or four single-bit XOR gates and splitters. Connect the original A and B to this block as well.
4. Place a 2-to-1 MUX with one select bit and four data bits. Connect SUM to D0, XOR_result to D1, and MODE to the select port. If there is an enable input, drive it to its documented active level or remove the optional enable using supported attributes.
5. Test `A=0110,B=0011`: MODE 0 gives `1001`, MODE 1 gives `0101`. With A=B=`1000`, both modes give `0000`; this is a useful zero test but does not discriminate selection.
6. Record the inputs, predictions and actual outputs after settling. Change MODE several times with operands held stable. No clock should be needed. Save this known-good revision separately before extending the design.

The preliminary result-only block does not satisfy the final ALU4 flag or subtraction contract. Do not label it complete ALU4. The full guided lab later integrates its own ADD/XOR subset with storage; this activity prepares the combinational part only.

### 9.3 Stage B: construct ALU4 interface and control

Create a separate ALU4 subcircuit. Add input pins A (4), B (4), OP (2), and outputs R (4), C (1), Vflag (1), Z (1), N (1). Use named ports, and check them against Section 3. Prefer a test wrapper with extra probes rather than changing the ALU4 external interface expected by the later datapath.

| Simulator component | Required configuration or purpose |
|---|---|
| Input/output pins | Widths matching the declared interface, correct input/output role |
| Splitters | OP: width 2, two one-bit ends; A/B/R: width 4, four one-bit ends where needed |
| NOT gate | One-bit OP1 inversion; one-bit Z inversion |
| AND gate | Two inputs, one bit for sub and flag masks; two inputs, four bits for AND4 if using a bus gate |
| XOR gate | Two inputs, one bit per conditional B bit and overflow calculation; two inputs, four bits for XOR4 if using a bus gate |
| ADD4 subcircuit | Verified FA chain, four-bit SUM, c3 and c4 exposed |
| Multiplexer | Select Bits=2, Data Bits=4, four data inputs, optional enable handled explicitly |
| OR gate | Four one-bit inputs (or equivalent two-input tree) for zero reduction |
| Probes | sub, arith, Bprime, SUM, c3, c4, AND_result, XOR_result, R and flags as needed |

1. Split OP into OP1 and OP0, using the actual bit mappings. Verify each separately by setting OP=`01` and `10` and inspecting both bits. Never assume a graphical top port represents a particular bit.
2. NOT OP1 gives arith. AND arith with OP0 to generate sub. Test all four control rows before wiring the rest of the circuit.
3. Split B into four one-bit signals. XOR each with sub; join the outputs to make Bprime with the correct bit positions. With B=`0011`, verify pass-through for OP=`00`,`10`,`11` and complement for `01`.
4. Place ADD4, wire A to its A port, Bprime to its B port, sub to Cin. Inspect c3 and c4. First check ADD and SUB without connecting the result MUX; compare SUM and the raw carry signals to a manual trace.
5. Build AND4 and XOR4 using original A and B. Check them independently with A=`0110`, B=`0011`, then a mixed fresh pair. Observe that their outputs do not change simply because OP changes.
6. Add the four-way MUX. Connect both D0 and D1 to SUM (branch the one driving output). D2 connects to AND_result; D3 to XOR_result. OP connects to the select port. Check width, input order and any enable. Observe R with A=`0011`, B=`0101` for every OP; the four expected results differ (`1000`, `1110`, `0001`, `0110`).
7. Create an AND gate with c4 and arith; output C. XOR c3 and c4, then AND with arith; output Vflag. Split R and use OR then NOT for Z, and connect R3 to N.
8. Inspect all pins for width conflicts, missing wires and accidental multiple drivers. Every intended input must be driven. Set stable input values; observe only after settling. Do not ignore error/unknown indications even if an output happens to match.
9. Create or reopen an ALU-only test wrapper with input controls and output probes. No accumulator feedback or clock should be present. Run the full lesson matrix below. Save the final revision and reopen it to reproduce representative ADD, SUB and logic-masking results.

### 9.4 Wiring review before full testing

```text
OP1 --[NOT]--> arith ---+--> [AND with OP0] --> sub
                        +--> [AND with c4]  --> C
                        +--> [AND with v_raw] --> Vflag

B_i ----+--> [XOR with sub] --> Bprime_i --> ADD4 B_i
        +--> AND4 B_i
        +--> XOR4 B_i

R3 --> N
R0,R1,R2,R3 --> [OR, then NOT] --> Z
```

The grouped labels on the last line refer to four separate one-bit inputs. Branches indicate one source driving multiple receivers. R is the selected result, not SUM. The diagram is intentionally separate from the roadmap's architecture diagram to make the individual control paths easy to check.

## 10. Functional test matrix and engineering evidence

### 10.1 Independent prediction method (no programming required)

For each test, first write the original A and B bit patterns, OP and operation. Decode the operands unsigned and signed. For ADD/SUB compute the exact unsigned integer result and take its remainder modulo 16. For SUB, a negative difference wraps into 0–15; for example −2 mod 16 = 14. Use the unsigned result to determine C under the contract. Separately compute the exact signed result to determine Vflag. For AND/XOR calculate corresponding bits manually and set C and Vflag to zero. Finally inspect R for Z and N. In arithmetic modes also perform a carry trace on selected boundary and overflow cases and compare the flags against your independent signed-range method.

Do not use a second copy of the same ALU as your only oracle. It could contain the same defect. Make predictions before inspecting actual results. The supplied reference values are a checking key, not an observation log.

### 10.2 Required lesson matrix

The roadmap requires at least four operand pairs in all four modes, including the two signed overflow cases in Section 8. Here seven pairs (28 cases) provide broader learning coverage, including zero operands, all ones, distinct MUX outputs, carry without overflow and both signed-overflow cases. These are **theoretical expectations**, not measured results. Cover the expected column before making your predictions. Each row requires all five fields to match; a correct R with an incorrect flag is a failed row. The order in each output field is `R / C / Vflag / Z / N`.

| ID | A | B | OP | Expected R / C / Vflag / Z / N | Observed R / C / Vflag / Z / N | Evidence / status |
|---|---|---|---|---|---|---|
| L01-ADD | `0110` | `0011` | `00` | 1001 / 0 / 1 / 0 / 1 | — | — / Pending |
| L01-SUB | `0110` | `0011` | `01` | 0011 / 1 / 0 / 0 / 0 | — | — / Pending |
| L01-AND | `0110` | `0011` | `10` | 0010 / 0 / 0 / 0 / 0 | — | — / Pending |
| L01-XOR | `0110` | `0011` | `11` | 0101 / 0 / 0 / 0 / 0 | — | — / Pending |
| L02-ADD | `1000` | `1000` | `00` | 0000 / 1 / 1 / 1 / 0 | — | — / Pending |
| L02-SUB | `1000` | `1000` | `01` | 0000 / 1 / 0 / 1 / 0 | — | — / Pending |
| L02-AND | `1000` | `1000` | `10` | 1000 / 0 / 0 / 0 / 1 | — | — / Pending |
| L02-XOR | `1000` | `1000` | `11` | 0000 / 0 / 0 / 1 / 0 | — | — / Pending |
| L03-ADD | `1000` | `0001` | `00` | 1001 / 0 / 0 / 0 / 1 | — | — / Pending |
| L03-SUB | `1000` | `0001` | `01` | 0111 / 1 / 1 / 0 / 0 | — | — / Pending |
| L03-AND | `1000` | `0001` | `10` | 0000 / 0 / 0 / 1 / 0 | — | — / Pending |
| L03-XOR | `1000` | `0001` | `11` | 1001 / 0 / 0 / 0 / 1 | — | — / Pending |
| L04-ADD | `0000` | `0000` | `00` | 0000 / 0 / 0 / 1 / 0 | — | — / Pending |
| L04-SUB | `0000` | `0000` | `01` | 0000 / 1 / 0 / 1 / 0 | — | — / Pending |
| L04-AND | `0000` | `0000` | `10` | 0000 / 0 / 0 / 1 / 0 | — | — / Pending |
| L04-XOR | `0000` | `0000` | `11` | 0000 / 0 / 0 / 1 / 0 | — | — / Pending |
| L05-ADD | `1111` | `1111` | `00` | 1110 / 1 / 0 / 0 / 1 | — | — / Pending |
| L05-SUB | `1111` | `1111` | `01` | 0000 / 1 / 0 / 1 / 0 | — | — / Pending |
| L05-AND | `1111` | `1111` | `10` | 1111 / 0 / 0 / 0 / 1 | — | — / Pending |
| L05-XOR | `1111` | `1111` | `11` | 0000 / 0 / 0 / 1 / 0 | — | — / Pending |
| L06-ADD | `0011` | `0101` | `00` | 1000 / 0 / 1 / 0 / 1 | — | — / Pending |
| L06-SUB | `0011` | `0101` | `01` | 1110 / 0 / 0 / 0 / 1 | — | — / Pending |
| L06-AND | `0011` | `0101` | `10` | 0001 / 0 / 0 / 0 / 0 | — | — / Pending |
| L06-XOR | `0011` | `0101` | `11` | 0110 / 0 / 0 / 0 / 0 | — | — / Pending |
| L07-ADD | `1111` | `0001` | `00` | 0000 / 1 / 0 / 1 / 0 | — | — / Pending |
| L07-SUB | `1111` | `0001` | `01` | 1110 / 1 / 0 / 0 / 1 | — | — / Pending |
| L07-AND | `1111` | `0001` | `10` | 0001 / 0 / 0 / 0 / 0 | — | — / Pending |
| L07-XOR | `1111` | `0001` | `11` | 1110 / 0 / 0 / 0 / 1 | — | — / Pending |

Check all 28 lesson cases; the roadmap's minimum is 16 across four operand pairs, but this lesson deliberately practices all seven pairs. If a test fails, retain the failed observation and add a corrected rerun with its own revision and evidence identifier. Never fill an observed field from the expected column. The ALU project later has its own 32 supplied plus eight fresh vectors in [Projects/project-acceptance-criteria.md](Projects/project-acceptance-criteria.md); this lesson does not automatically establish project acceptance. Full exhaustive graphical simulation of 1,024 combinations is optional, not a beginner requirement.

### 10.3 Focused masking and statelessness checks

With A=B=`1000`, set OP to `00`, then `10`, then `11`, then `00` again. Preserve both raw c3/c4 and visible C/Vflag in the evidence. The ADD raw flags are 1/1; logic modes must clear both visible flags without changing the definition of the raw addition. Observe Z and N from the selected result, not SUM.

With A=`0011`, B=`0101`, cycle OP `00→01→10→11→00`. Observe the distinct result sequence `1000→1110→0001→0110→1000` after settling. Reach the same inputs from a different prior mode and check that the final stable result is identical. This demonstrates the functional statelessness of the tested circuit, not the absence of transient physical glitches.

### 10.4 Evidence template

Record the following for each run in [learning-notes.md](learning-notes.md), attaching only safe local evidence references:

```text
Date / simulator version / circuit revision:
Case ID / A / B / OP:
Independent arithmetic or bitwise prediction:
Predicted R / C / Vflag / Z / N:
Observed R / C / Vflag / Z / N:
Observed internal sub, Bprime, c3, c4 (where relevant):
Settled? Any unresolved values or width warnings?
Evidence location / result (pass, fail, pending):
Discrepancy / suspected cause / test / correction / rerun ID:
```

Reproducibility means another authorized run can reopen the editable circuit, set the documented inputs, and obtain the same stable values. A screenshot alone does not establish every test. A simulated logic level is not a voltage measurement. A documented simulator test is not a physical performance benchmark.

## 11. Troubleshooting and engineering trade-offs

Start with the smallest upstream signal that can explain the mismatch. Do not change several connections at once; you would lose the ability to identify the actual cause. Work on a disposable copy, keep your previous known-good revision, and rerun relevant tests after each correction.

| Symptom | Likely issue | Isolation test and correction |
|---|---|---|
| ADD correct, SUB always one low | Cin incorrectly held at 0 | A=B=0 with OP=01 should give R=0,C=1; check sub and c0, then connect sub to Cin |
| SUB produces incorrect arithmetic result | B inversion disabled or sub decoder wrong | A=6,B=3, OP=01 must yield Bprime=1100, c0=1; inspect OP bit order and XOR wiring |
| AND/XOR modes have unexpected C or Vflag | Missing arithmetic mask | A=B=8, switch from ADD to AND; raw c4=1 but visible C must be 0; repair mask |
| Correct R but wrong Z | Z computed from SUM or wrong reduction | A=B=8, OP=10 has SUM=0 but R=8, so Z must be 0; trace R into four-bit split and one-bit OR |
| Correct R but wrong N | Sign connected to bit 0 or SUM | A=3,B=5, OP=01 gives R=1110; R3=1 while R0=0; reconnect N to bit 3 of R |
| Two modes appear swapped | MUX input numbering or OP mapping wrong | A=3,B=5 has four distinct results; label D0–D3 and verify OP1/OP0 separately |
| Vflag equals final carry | Raw overflow not computed from both carries | A=7,B=1 ADD has C=0,Vflag=1; verify XOR(c3,c4) and mask |
| Unresolved value or error wire | Floating enable/input, width conflict, conflicting drivers | Inspect all ports and component settings; use correct width and one source per signal; do not coerce unknown to 0 |

### 11.1 Deliberate fault-recovery activity

In a disposable test copy only, disconnect the correct input to Vflag's mask and replace it with c4 (do not connect two driven outputs together). Predict why ADD `0111+0001` fails and why ADD `1111+0001` also fails in the opposite way. Record the actual observations if you execute the fault. Restore the correct XOR(c3,c4) path, and rerun both tests plus one logic masking test. Keep failed and repaired records distinct. If you cannot safely perform the simulation, describe the predicted fault on paper and mark observation pending.

### 11.2 Design trade-offs and downstream relevance

A shared ripple adder avoids duplicating a complete arithmetic path for ADD and SUB in this teaching design. It adds conditional inversion and operation-selection logic. More separate hardware could simplify some control or shorten certain paths, but consumes resources. A ripple chain may require a carry to propagate across many stages; a longer chain can increase worst-case settling delay. Actual area, power and latency depend on implementation technology, topology, loading and synthesis. The number of gates alone cannot establish a commercial performance estimate. Functional equivalence is not physical timing equivalence.

A CPU combines arithmetic units, registers and instruction/control mechanisms; Module 04 will teach that relationship. GPUs and AI accelerators also use arithmetic and logic circuits, but matrix arithmetic, numerical precision, parallel execution, storage bandwidth and specialized compute units require their own later treatment. This simple integer ALU does not implement floating-point or neural-network matrix multiplication.

For software and data engineering, fixed-width behavior matters when selecting numeric types, validating data, reasoning about counters and interpreting bit masks. For DevOps and infrastructure work, hardware abstractions help explain why measurement matters when comparing compute resources, although actual service bottlenecks require real profiling. For ML/AI engineering, overflow and representation help build intuition for finite precision, quantization and hardware compatibility; do not extrapolate this ALU's integer flags directly to floating-point or quantized kernels. The transferable engineering habit is to declare interfaces, reuse tested components, verify boundary behavior and preserve reproducible evidence.

## 12. Independent practice and answer key

Attempt each exercise before opening the key. Use diagrams and equations, not only mental shortcuts. Record which were independent and which required guidance.

1. Explain the difference between a full adder, ADD4 and ALU4. Does the ALU hold its last result?
2. Reconstruct the two-bit operation table, the sub control and arith mask from memory.
3. For B=`1010`, compute Bprime and c0 for all four opcodes.
4. For A=`1010`, B=`0101`, compute R and every flag for every opcode. Verify both signed arithmetic flags by exact signed range.
5. For A=`0111`, B=`0001`, trace all four full-adder carries for ADD. Compare C with Vflag.
6. For A=`1000`, B=`0001`, derive SUB and explain the no-borrow flag even though the signed result is out of range.
7. Explain why ADD `1000+1000` has both Z=1 and Vflag=1.
8. If Z is incorrectly computed from SUM, identify a failing logic case using A=B=`1000`.
9. Which signals would you inspect if AND produces a correct result but C remains high?
10. Draw the MUX input map and the flag path. Explain why D0 and D1 share a source.
11. Why cannot a single test with all operands zero prove that all four MUX inputs are correctly connected?
12. In a width-four design with two operation bits, why are there 1,024 combinations? Explain what complete binary functional coverage cannot establish.

<details>
<summary>Worked answers — open only after independent practice</summary>

1. FA operates on two bits and incoming carry. ADD4 chains four FAs and yields a four-bit sum plus carries. ALU4 selects among arithmetic/logic functions and reports flags. It is stateless.
2. `00 ADD`, `01 SUB`, `10 AND`, `11 XOR`; sub=¬OP1∧OP0, arith=¬OP1. See the control table in Section 5.
3. For 00, 10 and 11: Bprime=`1010`, c0=0; for 01: Bprime=`0101`, c0=1.
4. A=10 unsigned or −6 signed, B=5. ADD exact unsigned 15 and signed −1, both representable: `1111 / 0 / 0 / 0 / 1`. SUB exact unsigned 5, signed −11 outside range: `0101 / 1 / 1 / 0 / 0`. AND=`0000 / 0 / 0 / 1 / 0`; XOR=`1111 / 0 / 0 / 0 / 1`.
5. c0=0; c1=1 (1+1), c2=1 (1+0+1), c3=1 (1+0+1), c4=0 (0+0+1). R=1000, C=0,Vflag=1. Signed 7+1=8 is outside range.
6. `1000 + 1110 + 1 = 1 0111`; c3=0,c4=1. Unsigned 8−1=7 needs no borrow, C=1. Signed −8−1=−9 is out of range, Vflag=1. Z=0,N=0.
7. The low four bits of both unsigned 16 and signed −16 are zero, so Z=1. Signed −16 does not fit, so Vflag=1.
8. AND `1000 ∧ 1000 = 1000`; the unselected SUM is `0000`. The correct Z is 0, not 1.
9. Inspect OP1, arith, raw c4, and the AND mask producing C. A=B=8 isolates this fault; raw c4 may stay 1 but visible C must be 0 in logic mode.
10. D0=SUM, D1=SUM, D2=AND_result, D3=XOR_result. The subtraction control changes the shared adder's operands. Arithmetic flags are masked by ¬OP1; R provides Z and N.
11. All result candidates can be zero for the same pair. Wrong selection may be invisible. A=3,B=5 differentiates all four result paths.
12. Four bits allow 2^4=16 choices per operand. Two bits allow 2^2=4 choices of OP. Multiplication gives 16×16×4=1,024. Functional binary coverage cannot establish behavior for electrically invalid inputs, real propagation delays, physical power or reliability.

</details>

## 13. Independent mastery and completion gate

Without copying the worked examples, calculate all four operations for the two assessment pairs below. They are supplied for this lesson's independent assessment, not claimed as fresh project vectors. Use the same full test method as Section 10. Attempt before opening the key.

| Pair | A | B | Operations |
|---|---|---|---|
| M1 | `0111` | `0001` | 00, 01, 10, 11 |
| M2 | `1001` | `0110` | 00, 01, 10, 11 |

Calculate R and all flags for each, explain the exact signed/unsigned difference, and predict the internal raw carry behavior where applicable. Perform the cases on your own circuit without step-by-step wiring guidance. Explain how you could detect a swapped OP or missing arithmetic flag mask. If M1 has already been used during learning, have a reviewer choose an additional pair not in the lesson or project supplied set for an independent attempt.

<details>
<summary>Assessment key — expected values, not observations</summary>

| ID | A | B | OP | Expected R / C / Vflag / Z / N | Observed R / C / Vflag / Z / N | Evidence / status |
|---|---|---|---|---|---|---|
| M01-ADD | `0111` | `0001` | `00` | 1000 / 0 / 1 / 0 / 1 | — | — / Pending |
| M01-SUB | `0111` | `0001` | `01` | 0110 / 1 / 0 / 0 / 0 | — | — / Pending |
| M01-AND | `0111` | `0001` | `10` | 0001 / 0 / 0 / 0 / 0 | — | — / Pending |
| M01-XOR | `0111` | `0001` | `11` | 0110 / 0 / 0 / 0 / 0 | — | — / Pending |
| M02-ADD | `1001` | `0110` | `00` | 1111 / 0 / 0 / 0 / 1 | — | — / Pending |
| M02-SUB | `1001` | `0110` | `01` | 0011 / 1 / 1 / 0 / 0 | — | — / Pending |
| M02-AND | `1001` | `0110` | `10` | 0000 / 0 / 0 / 1 / 0 | — | — / Pending |
| M02-XOR | `1001` | `0110` | `11` | 1111 / 0 / 0 / 0 / 1 | — | — / Pending |

For M1 ADD, exact signed 7+1=8 overflows, although unsigned 8 fits. For M2 SUB, exact signed −7−6=−13 overflows but unsigned 9−6=3 does not borrow. These cases establish why unsigned carry/no-borrow and signed overflow must be reasoned about independently.

</details>

### 13.1 Mastery checklist and scoring

Score every applicable requirement using the established 0/1/2 scale: 0 = cannot perform or explain; 1 = with guidance; 2 = independently correct with explanation. Pending means evidence is missing, not a score of 2. No average substitutes for an individual requirement. Safety and evidence integrity are separate vetoes.

| Requirement | Evidence to provide | Score / status |
|---|---|---|
| Explain all four OP modes and all flags | Reconstruct the exact operation table and explain each flag | Pending |
| Derive shared arithmetic path | Control table, XOR inversion, c0=sub, ADD4 carry trace | Pending |
| Explain selection and mask | Correct MUX mapping, raw versus visible flags, Z/N from R | Pending |
| Verify required operand combinations | All lesson matrix rows match, including both required signed overflow examples | Pending |
| Explain N and overflow independently | Use examples with N=0 and overflow=1 and N=1 with overflow=0 | Pending |
| Demonstrate arithmetic flag masking | Observed ADD→AND/XOR case where raw flags are high, visible flags zero | Pending |
| Demonstrate fresh independent reasoning | Correct mastery calculations and relevant reproducible simulator evidence | Pending |
| Explain and isolate a mismatch | Preserve fault record or appropriate independent explanation and corrected rerun evidence where executed | Pending |

- [ ] Prerequisite gaps resolved.
- [ ] All required theoretical and practical checks independently passed (score 2).
- [ ] Saved editable circuit, test evidence, version and reproducibility details recorded.
- [ ] No safety veto; no physical electrical experimentation required.
- [ ] No evidence-integrity veto; actual observations kept separate from theoretical expectations.
- [ ] Incorrect or unresolved results remediated and rerun with fresh cases.

Do not advance on the basis of this file's completed writing alone. If you lack a simulator, your theory work may be complete but the practical gate remains pending. Return to topic 06 for routing errors or topic 07 for arithmetic/carry errors. For a flag defect, rederive the flag from the original operation contract, then isolate the wiring. Repeat the independent assessment after remediation rather than memorizing its answers.

## 14. Summary and next topic

An ALU is a configurable combinational circuit. In our exact design, two opcode bits choose ADD, SUB, AND or XOR. ADD/SUB reuse a four-bit ripple adder; conditional inversion and an incoming carry implement subtraction. Parallel AND/XOR paths operate on the original operands. A four-way MUX selects the result, arithmetic flags are masked in logic modes, and zero/sign flags follow the selected result. The circuit has no stored state, no clock, and no instruction execution. Verification requires both correct results and correct flags, not just a few examples that happen to match.

Update your [learning-notes.md](learning-notes.md) with your own functional diagram, equations, manual trace, observed values, discrepancies, source identifiers from the module reference register, and mastery status. Keep the project acceptance criteria distinct from the lesson gate.

**Next topic:** [09-latches-flip-flops-and-registers.md](09-latches-flip-flops-and-registers.md). A combinational ALU cannot retain a previous value after its inputs change. In the next lesson you will learn how storage elements preserve state and how a register captures a value at a defined event. Do not add a register, clock, or CPU control system to ALU4 itself.
