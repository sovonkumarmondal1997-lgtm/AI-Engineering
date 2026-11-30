# Independent Practice and Engineering Evidence — Three-Bit Datapath, Counter and FSM

**Module:** `03-Digital-Logic-and-Computer-Building-Blocks/`  
**File:** `Labs/02-independent-practice-and-evidence.md`  
**Version:** 1.0 | **Level:** Stage 0 — independent transfer (M) | **Status:** Instructional reference; learner evidence pending

## 1. Purpose and admission requirements

The guided laboratory taught you how to construct and verify a four-bit ADD/XOR accumulator. This laboratory changes the width to three bits and asks you to make the design decisions yourself. Reuse your own verified full adder (FA) primitive, not a finished four-bit top-level answer. You will also build a separate counter and request-controller finite-state machine (FSM), then deliberately introduce and repair a functional error. This is an exercise in engineering independence: derive a specification, implement it, predict behavior, compare the observation against an independent calculation, investigate a discrepancy, repair it and demonstrate reproducibility.

The intended results are not a new CPU, an automatic instruction controller, a production handshake protocol or a physical device. The counter and FSM are separate exercises; they are not required to be wired into the accumulator. The subsequent assessed project returns to four bits and expands the ALU to ADD, SUB, AND and XOR. Do not substitute the project contract for this two-mode exercise.

### 1.1 Entry checklist

- [ ] Completed lessons 01–12 and their prerequisite mastery checks.
- [ ] Completed the guided laboratory with actual observations and saved/reopened source.
- [ ] Can explain why carry and signed overflow are different, including a fixed-width example.
- [ ] Can distinguish a combinational candidate from stored Q and explain rising-edge capture.
- [ ] Can derive a selector, enable and synchronous-reset priority independently.
- [ ] Can explain the lesson 11 counter and FSM before reading their keys.
- [ ] Can create an authorized local sandbox, record tool/version and preserve evidence without revealing personal data.

Review the [lab orientation](README.md), [guided laboratory](01-simulate-an-adder-register-and-mini-datapath-guided-lab.md), [learning notes](../learning-notes.md) and [project acceptance criteria](../Projects/project-acceptance-criteria.md). Use lessons [07](../07-half-adders-full-adders-and-binary-arithmetic.md), [09](../09-latches-flip-flops-and-registers.md), [10](../10-clocks-clock-edges-and-synchronization.md), [11](../11-counters-and-finite-state-machines.md) and [12](../12-datapaths-and-control-signals.md) for remediation, not as a circuit to copy during an independent attempt.

### 1.2 What you must demonstrate

| Deliverable | Observable competency |
|---|---|
| Three-bit ripple-carry adder | Independent width adaptation, carry chain, Cin=1, overflow derivation and five operand-pair tests |
| Three-bit register | Capture, hold, high-phase change, falling-edge retention and synchronous reset priority |
| Three-bit two-mode accumulator | Eight prescribed captures, two self-generated variants, control and non-edge verification |
| Two-bit synchronous counter | Modulo wrap, enable hold and reset dominance with shared clock |
| Request-controller FSM | Complete combinational truth function, state/outputs, sequential paths, unused-state policy |
| Fault and repair | Predict, observe, localize, repair and regress an injected functional fault |
| Evidence and reproduction | Reopen saved source and demonstrate a representative case without step-by-step help |

## 2. Independent working method and safe environment

Use Logisim-evolution or an authorized equivalent that supports the required gate, bus, selector, storage and manual-clock functions. Use the same approved environment as the guided lab, unless you document why it changed. Work on synthetic input values only. No physical electronics, mains wiring, FPGA, HDL, programming, paid cloud service, privileged access or internet connection during the actual lab is required. Do not install software from untrusted files, change system security settings or use someone else's finished circuit as your submission.

Create a new user-owned circuit document in a separate local working area; keep the guided source unchanged. If you import your own FA primitive, record the source revision and recheck its eight input cases in the new context. Do not import a ready-made ADD4, REG4 or top-level guided accumulator as the implementation. A built-in adder or ALU is not an acceptable substitute for your gate-built arithmetic; it can be a reference in a separate test-only design. A configured MUX or register primitive is permitted when its interface and behavior are checked. Use one intended driver per signal, verify bit mapping, give every relevant input a known value, disable automatic clock ticks and inspect actual numeric values rather than relying on wire colors.

### 2.1 Environment and provenance record

| Field | Learner entry |
|---|---|
| Date and approved local working location (redacted) | — |
| OS / simulator / version / download provenance | — |
| Manual clock method and trigger setting | — |
| Propagation enabled / settling check | — |
| Native clear/preset/enable settings and actual port names | — |
| Reused FA circuit revision and evidence IDs | — |
| New design revision / evidence index E03 | — |
| Independent attempt conditions / assistance, if any | — |

If the tool cannot run, complete the conceptual worksheets and mark all affected live cases Pending or Blocked. A paper prediction, printed expected value or screenshot from another person is not your observation. Do not claim independent lab completion without actual simulation. If a particular test-vector feature is not available, manual pin interaction is sufficient; do not assume a test-vector mode retains sequential state unless its behavior has been checked. Use the installed component help to verify pins and attributes.

### 2.2 Workflow (not a wiring recipe)

```text
Contract → independent diagram and port map → expected-value calculation
    → unit implementation → unit observations → integration
    → state/event observations → injected fault in disposable copy
    → repair and regression → reopen and reproduce → mastery decision
```

For each unit, first produce your own port-level diagram showing widths, direction, active levels, bit order, drivers and storage boundary. Write a prediction independently of the circuit output, then build and test. Use a separate worksheet for the expected values and hide supplied keys until your own calculations are finished. If you require step-by-step assistance, record score 1 for that attempt and repeat on fresh inputs without guidance. Do not erase an original failure after correcting it.

### 2.3 Common notation and contracts

`A[2:0]` is a three-bit bus, with bit 2 the MSB and bit 0 the LSB. Three-bit values are displayed as `000`–`111`, or explicitly as integers 0–7. For signed two's complement, values 4–7 represent −4 to −1; values 0–3 remain 0–3. Do not widen results to make overflow disappear. `¬`, `∧`, `∨`, `⊕` mean NOT, AND, inclusive OR, XOR. `+` denotes integer addition. `C` is the final unsigned addition carry, not a signed-overflow indication. `Vflag` is signed overflow. `X` names the external data operand, whereas `unknown` describes an unresolved observation. Neither unknown nor an irrelevant input is silently treated as 0. In a test table, `—` is an unfilled field, and `any` means either valid logic value. State observations are after settling; there is no modeled analog timing sign-off.

| Width | Number of patterns | Unsigned range | Signed range | Addition modulus |
|---|---:|---|---|---:|
| 2 | 4 | 0–3 | −2..1 | 4 |
| 3 | 8 | 0–7 | −4..3 | 8 |
| 4 (later project) | 16 | 0–15 | −8..7 | 16 |

## 3. Task A — independently adapt the ripple-carry adder to three bits

### 3.1 Functional specification

Design `ADD3` (a suggested learner subcircuit name). Inputs are A[2:0], B[2:0], Cin (one bit). Outputs are SUM[2:0], c2, c3 (one bit each); you must compute and observe carry and signed overflow using those carry signals. You may expose Vflag separately or calculate it from probes. Build from three instances of your verified one-bit FA, not a single built-in adder. The design must include a defined incoming carry and distinguish the carry entering the sign position from the final carry.

Before building, derive the FA relation from the integer identity `Ai + Bi + ci = Si + 2c(i+1)`. Show how the output bus is ordered and what changes when width changes from four bits to three. Label c0, c1, c2, c3 on your original diagram. Your specification must satisfy:

- `SUM = (A + B + Cin) mod 8` under unsigned interpretation.
- `C = c3 = 1` exactly when the unsigned total is at least 8.
- `Vflag = c2 ⊕ c3`; cross-check against signed `a + b + Cin` outside −4..3, where `a` and `b` are signed interpretations of the original operands.
- No clock or state; stable output follows current valid inputs.

For example, a three-bit signed value `110` represents 6−8=−2. With Cin=0, addition of `110` and `001` represents −2+1=−1, which fits. The unsigned total is 7. This illustration is not one of the required five pairs; derive the full carry trace yourself.

### 3.2 Required arithmetic worksheet

Reverify your reused FA against all eight input combinations from lesson 07; store that log under E03. Derive each of the following five distinct operand pairs with a bit-by-bit table (i, Ai, Bi, ci, Si, c(i+1)), then derive the independent integer reference including signed range. At least one case includes carry, one signed overflow and one Cin=1. These are selected test inputs; the key is at the end. You can add cases, but not replace these five unless a reviewer specifies an equivalent fresh set with the same coverage.

| ID | A | B | Cin | Your SUM | Your c2,c3 | Your Vflag | Actual / evidence |
| --- | --- | --- | --- | --- | --- | --- | --- |
| DA01 | 000 | 000 | 0 | — | — | — | — |
| DA02 | 011 | 001 | 0 | — | — | — | — |
| DA03 | 111 | 001 | 0 | — | — | — | — |
| DA04 | 100 | 100 | 0 | — | — | — | — |
| DA05 | 010 | 001 | 1 | — | — | — | — |

For every pair record two independent predictions, then actual SUM, c2, c3 and Vflag. If a carry is incorrect, find the first stage where the integer identity fails. Do not infer all internal carries from a correct final sum. Include one original labeled diagram and at least one complete manual bit trace; the five cases require actual results, not just a diagram. Check Cin=1 using its own one-bit input. If the FA is correct but the multi-bit result is wrong, examine the mapping of bit indices and the intermediate carry signal rather than rewriting the FA immediately.

**Checkpoint A:** all five pairs pass, every carry and overflow interpretation is explained, and FA revalidation has matching evidence. Keep the corrected revision separate if any failure occurred.

## 4. Task B — three-bit clocked register

### 4.1 Contract and independent design questions

Design a three-bit register wrapper, suggested name `REG3`, with IN[2:0], E, RST and CLK inputs and Q[2:0] output. Control pins are one bit, active high. Clock capture is rising-edge only. Reset is synchronous and overrides enable. With stable data and controls, on a rising edge:

| RST | E | Next Q |
|---|---|---|
| 1 | any | 000 |
| 0 | 0 | Q (hold) |
| 0 | 1 | IN |

On a falling edge or without a rising edge, Q holds (after propagation from any prior capture settles). No assumption about power-on Q is permitted; explicitly reset before relying on numeric state. If the simulator provides a built-in native asynchronous clear/preset, set it to the documented inactive level. Implement synchronous reset via data selection; never connect RST to asynchronous clear to mimic synchronous reset. If the storage element has an internal enable and your wrapper already implements enable by selection, hold native enable active. A prebuilt three-bit register or three positive-edge DFFs may be used. Use a shared clock without clock gating.

Before implementation, answer in your own notes: How will the next-data path choose Q rather than IN? Where should the reset selection be applied to override hold? How will you establish that a high clock level is not the same as an edge? Draw the storage boundary and your own port map. Do not consult the guided pin-by-pin implementation until you have recorded your independent attempt.

### 4.2 Event test sheet

Each row is a separate event with the previous row's Q retained. Set inputs while clock is low for rising-edge tests; settle after each action. The high-phase change explicitly occurs without a new rising edge. Falling rows may repeat data and controls from the preceding row. To make reset dominance observable, first establish a nonzero Q. First row initializes by rising-edge reset; record the actual pre-state if known, but do not compare an unknown as a numeric value. Derive expected Q before running.

| ID | CLK before→after | RST | E | IN | Your Q before | Your Q after | Actual / evidence |
| --- | --- | --- | --- | --- | --- | --- | --- |
| DR01 | 0→1 | 1 | 0 | 000 | — | — | — |
| DR02 | 1→0 | 0 | 0 | 000 | — | — | — |
| DR03 | 0→1 | 0 | 1 | 101 | — | — | — |
| DR04 | 1→1 | 0 | 1 | 010 | — | — | — |
| DR05 | 1→0 | 0 | 1 | 010 | — | — | — |
| DR06 | 0→1 | 0 | 0 | 010 | — | — | — |
| DR07 | 1→0 | 0 | 0 | 010 | — | — | — |
| DR08 | 0→1 | 0 | 1 | 010 | — | — | — |
| DR09 | 1→0 | 0 | 1 | 010 | — | — | — |
| DR10 | 0→0 | 1 | 1 | 111 | — | — | — |
| DR11 | 0→1 | 1 | 1 | 111 | — | — | — |
| DR12 | 1→1 | 0 | 1 | 011 | — | — | — |
| DR13 | 1→0 | 0 | 1 | 011 | — | — | — |
| DR14 | 0→1 | 0 | 1 | 011 | — | — | — |
| DR15 | 1→0 | 0 | 1 | 011 | — | — | — |
| DR16 | 0→1 | 1 | 0 | 111 | — | — | — |

Explain DR10 versus DR11 and DR16: asserting reset without a rising edge cannot immediately clear nonzero Q; reset dominates both enabled load and disabled write at a rising edge. In DR04 data changes while CLK stays high. In DR12 reset is deasserted and data changes while CLK stays high. A correctly configured edge-triggered register does not write at either event. The expected-value sheet is in Section 10.

**Checkpoint B:** observe all events, explain the capture decision at each row and prove that a change in IN or RST alone does not write Q. If Q changes on a falling edge, examine trigger configuration; if reset clears immediately, inspect native clear/preset wiring. Mark any unresolved case failed/pending and repair before integration.

## 5. Task C — three-bit ADD/XOR accumulator (independent variant D)

### 5.1 Exact contract

The independent datapath is a width-adapted version of the guided variant. Its arithmetic path uses ADD3 with Cin=0. Its logical path computes the three corresponding bitwise XORs. The one-bit MODE selects the result; there is no SUB or AND mode here. The two-bit OP and mandatory four flags belong to the later assessed ALU4, not this exercise. Optional raw adder probes must be labeled as such; do not report them as selected-operation flags.

| Port | Width | Direction | Meaning |
|---|---:|---|---|
| X | 3 | Input | External operand / direct-load value |
| MODE | 1 | Input | 0=ADD, 1=XOR |
| RST | 1 | Input | Synchronous active-high reset |
| WE | 1 | Input | Write enable |
| LOAD | 1 | Input | 1 selects X rather than computed R |
| CLK | 1 | Input | Rising-edge capture |
| Q | 3 | Output | Stored accumulator state |
| R | 3 | Output/probe | Combinational selected result |

`R=(Q+X) mod 8` when MODE=0, and `R=Q ⊕ X` when MODE=1. R responds to Q, X and MODE irrespective of write authorization. On a rising edge the priority is:

| RST | WE | LOAD | Captured value |
|---|---|---|---|
| 1 | any | any | 000 |
| 0 | 0 | any | Q |
| 0 | 1 | 1 | X |
| 0 | 1 | 0 | R |

At any non-rising event Q remains unchanged. The ALU can recompute after the register writes; do not compare a post-edge R to a pre-edge expected R. If REG3 already implements E and RST selection, reuse it once; do not add duplicate reset/enable stages. Decide your own exact port wiring and record why it implements the above priority. Only state storage receives the clock. Feedback passes through the register, not an uncontrolled combinational loop.

### 5.2 Independent design and verification plan

Before connecting blocks, submit to your own notes an original datapath drawing, port list and priority derivation. Decide which signal to probe at the operation selection, direct-load selection and storage input. Explain how you avoid duplicating wrapper logic. Choose subcircuit names (e.g. `D_ALU`, `D_TOP`) and record them. Test the combinational ALU standalone before adding feedback; derive four discriminating rows with at least two operand pairs whose ADD and XOR differ. For example two nonzero equal operands often distinguish the operations, but check the width before relying on the difference. Choose your own values and record them below.

| ID | A | B | MODE | Expected R | Observed R | Evidence |
| --- | --- | --- | --- | --- | --- | --- |
| DU01 | — | — | — | — | — | — |
| DU02 | — | — | — | — | — | — |
| DU03 | — | — | — | — | — | — |
| DU04 | — | — | — | — | — | — |

### 5.3 Required rising-edge integration sequence

The following exact roadmap table uses numbers 0–7, not four-bit vectors. R is the pre-edge result, Q after is the stored value after settling. D01 resets from unknown. Cover the supplied expected columns and calculate independently on paper before checking. Lower CLK between captures; while low, set controls and operand, wait for stable pre-edge values, record Q and R, raise CLK once, wait for settling and record Q after. Lower CLK and confirm no further state change. Do not reset between the numbered rows. In D01 the known required outcome is reset to 0; numeric pre-edge comparisons are not required for an unspecified initial state. Preserve any actual initial observation.

| ID | X | MODE | RST | WE | LOAD | Q before | R before | Q after |
|---|---|---|---|---|---|---|---|---|
| D01 | 7 | 0 | 1 | 0 | 0 | unknown | unknown | 0 |
| D02 | 5 | 0 | 0 | 1 | 1 | 0 | 5 | 5 |
| D03 | 3 | 0 | 0 | 1 | 0 | 5 | 0 | 0 |
| D04 | 6 | 1 | 0 | 1 | 0 | 0 | 6 | 6 |
| D05 | 1 | 0 | 0 | 0 | 1 | 6 | 7 | 6 |
| D06 | 5 | 0 | 0 | 1 | 0 | 6 | 3 | 3 |
| D07 | 4 | 1 | 1 | 1 | 1 | 3 | 7 | 0 |
| D08 | 3 | 0 | 0 | 1 | 1 | 0 | 3 | 3 |

Use the separate observation log below. A correct pre-edge value must be based on the actual prior state; if a row fails, stop the sequence, preserve the failure, restore a known starting state by reproducing previous valid steps and retest. Do not overwrite a failure by silently changing Q or forcing the circuit state.

| ID | Revision | Q before actual | R before actual | Q after actual | Q after falling | Status / evidence |
| --- | --- | --- | --- | --- | --- | --- |
| D01 | — | — | — | — | — | — |
| D02 | — | — | — | — | — | — |
| D03 | — | — | — | — | — | — |
| D04 | — | — | — | — | — | — |
| D05 | — | — | — | — | — | — |
| D06 | — | — | — | — | — | — |
| D07 | — | — | — | — | — | — |
| D08 | — | — | — | — | — | — |

### 5.4 Self-generated transfer cases (mandatory)

Extend the sequence by two learner-selected input/control combinations D09 and D10. Start from the actual verified D08 final Q=3. Make at least one selected ALU operation write a different result and one case test a control distinction with different X and R (e.g. direct load or hold). Derive both the pre-edge and post-edge values using three-bit arithmetic and your priority table. Do not select a pair where X=R if you intend to distinguish load selection. If the first case changes Q, propagate that new value into the second prediction. No answer values are supplied for these two cases; your independent predictions and actual observations are required.

| ID | X | MODE | RST | WE | LOAD | Q before | Predicted R | Predicted Q after | Observed R/Q | Evidence |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| D09 | — | — | — | — | — | — | — | — | — | — |
| D10 | — | — | — | — | — | — | — | — | — | — |

### 5.5 Explicit non-edge and priority checks

Use a separate test sequence or insert these tests only where controls can be restored without changing prescribed state. Start with known nonzero Q and record your chosen values. Change X and MODE at CLK=0 without an edge; predict changing R and unchanged Q. Repeat at CLK=1 after a capture. Lower CLK with WE=1 and verify Q holds. Assert RST at CLK=0 with nonzero Q, verify no immediate write, then raise CLK with WE=1 and LOAD=1 to verify reset dominance. Reload a nonzero state and repeat rising-edge reset with WE=0. These extra checks reinforce the same contract, not a different project rubric.

| ID | Event | Expected Q behavior | Actual Q / R / evidence |
| --- | --- | --- | --- |
| DN01 | Low-phase operand/mode change | Hold | — |
| DN02 | High-phase operand/mode change | Hold | — |
| DN03 | Falling edge with WE=1 | Hold | — |
| DN04 | Assert reset at low clock | Hold | — |
| DN05 | Rising edge, RST=1, WE=1, LOAD=1 | 000 | — |
| DN06 | Rising edge, RST=1, WE=0; prior Q nonzero | 000 | — |

**Checkpoint C:** standalone ALU expectations, all eight original rows, two fresh rows and non-edge tests agree with actual observations. Explain why R can change without Q changing, including one example you observed. All exact widths and port choices must be shown in your own diagram.

## 6. Task D — two-bit synchronous modulo-4 counter

### 6.1 Derive and implement

Return to lesson 11. Build an independent counter, not a ripple-clock counter and not a counter integrated into D_TOP. Inputs EN, RST and CLK are one bit each. Q[1:0] is the current count. At the rising edge, RST=1 sets 00; otherwise EN=0 holds; EN=1 increments modulo 4. Two DFFs must capture together using the old Q, or an equivalent two-bit positive-edge storage block may be used. Implement the next-state logic from your derived Boolean equations or a two-bit incrementer constructed from basic gates. Derive both output bits for the increment case before applying enable/reset priority. Show the shared clock and the state-feedback boundary. Use no gated clock or native asynchronous reset as the implementation of synchronous reset.

Write the complete transition table for all 16 combinations of Q, EN and RST. The compressed specification below is the contract, not a measured result. To verify the combinational next-state block, expose Q as a test input in an isolated unit harness; do not add a competing driver to the normal counter Q wire. If using a separate test circuit, link its revision to the instantiated next-state block used in the sequential counter.

| Case | Q | EN | RST | Your next Q | Actual next Q / evidence |
| --- | --- | --- | --- | --- | --- |
| CT01 | 00 | 0 | 0 | — | — |
| CT02 | 00 | 0 | 1 | — | — |
| CT03 | 00 | 1 | 0 | — | — |
| CT04 | 00 | 1 | 1 | — | — |
| CT05 | 01 | 0 | 0 | — | — |
| CT06 | 01 | 0 | 1 | — | — |
| CT07 | 01 | 1 | 0 | — | — |
| CT08 | 01 | 1 | 1 | — | — |
| CT09 | 10 | 0 | 0 | — | — |
| CT10 | 10 | 0 | 1 | — | — |
| CT11 | 10 | 1 | 0 | — | — |
| CT12 | 10 | 1 | 1 | — | — |
| CT13 | 11 | 0 | 0 | — | — |
| CT14 | 11 | 0 | 1 | — | — |
| CT15 | 11 | 1 | 0 | — | — |
| CT16 | 11 | 1 | 1 | — | — |

### 6.2 Sequential counter evidence

The following minimum sequence includes every wrap transition, nonzero hold and reset priority. Each listed capture is preceded by CLK low and followed by lowering CLK (record retention). Initialize with reset; do not compare numeric pre-state before reset. On CN07 assert RST while CLK stays low with Q=10; log that Q remains 10 before CN08 rises. This distinguishes synchronous reset from an accidentally active asynchronous clear.

| ID | Event | RST | EN | Your before | Your after | Actual / evidence |
| --- | --- | --- | --- | --- | --- | --- |
| CN01 | rise | 1 | 1 | — | — | — |
| CN02 | rise | 0 | 1 | — | — | — |
| CN03 | rise | 0 | 1 | — | — | — |
| CN04 | rise | 0 | 0 | — | — | — |
| CN05 | rise | 0 | 1 | — | — | — |
| CN06 | rise | 0 | 1 | — | — | — |
| CN07a | rise | 0 | 1 | — | — | — |
| CN07b | rise | 0 | 1 | — | — | — |
| CN07 | low hold | 1 | 1 | — | — | — |
| CN08 | rise | 1 | 1 | — | — | — |

**Checkpoint D:** demonstrate all count transitions 00→01→10→11→00, a nonzero hold, no unintended capture and reset overriding an enabled increment. The wrap is normal modulo arithmetic, not a fault. Explain why bit 1 uses the pre-edge value of bit 0 rather than the already-updated bit. Record actual state transitions and one original diagram.

## 7. Task E — Moore request-controller finite-state machine

### 7.1 Exact state-machine contract

Build the lesson 11 controller with a two-bit state register, a combinational next-state block and two Moore outputs. The example is a manually stimulated abstract request controller, not a production job protocol. Define the current-state register Q1Q0, one-bit inputs REQ, FIN, ACK and synchronous active-high RST, and the one-bit outputs BUSY_OUT and DONE_OUT. CLK is shared by both state bits and captures the next state only on rising edges. Reset establishes IDLE. Unknown power-on state is not the known unused encoding 11. Do not assume a deterministic power-on state.

| Current state | Encoding | Rule with RST=0 | BUSY_OUT | DONE_OUT |
|---|---|---|---|---|
| IDLE | 00 | REQ=1 → BUSY, else IDLE | 0 | 0 |
| BUSY | 01 | FIN=1 → DONE, else BUSY | 1 | 0 |
| DONE | 10 | ACK=1 → IDLE, else DONE | 0 | 1 |
| Unused | 11 | → IDLE regardless of other inputs | 0 | 0 |

RST=1 selects IDLE at the next rising edge from every state. The Moore outputs decode the current state even if RST asserts before an edge. Do not combinationally suppress them using RST: they reflect the stored state until capture. Irrelevant inputs are ignored according to current state; simultaneous REQ, FIN and ACK do not allow multiple transitions in one edge. A request held through a return to IDLE can start another job on a later edge; a request pulse while BUSY may be ignored. These are consequences of the teaching contract, not reliability guarantees.

Independently derive state decodes I, B and D; from the state rules derive both next-state bit expressions and add reset priority. Derive the Moore outputs from current state. Draw the state diagram with self-loops and reset/unused-state rules; label edges as rising-edge transitions, not asynchronous jumps. Make a port map for the next-state function and storage. Do not read the answer key before attempting the derivation.

### 7.2 Exhaustive combinational verification

The next-state block takes Q[1:0], REQ, FIN, ACK, RST and produces NEXT[1:0], BUSY_OUT, DONE_OUT. There are four current encodings × eight input triples × two reset values = 64 combinations. Test all of them in an isolated harness with independent state inputs. The Moore outputs in this table are outputs **of current Q**, not decoded NEXT. Log both outputs and NEXT for every row. This is an actual combinational simulation task; the supplied reference later is not observed evidence. Do not use two independently driven wires or force state in the normal sequential design. An authorized test-state facility or test-load MUX in a separate disposable copy can be used later for sequential unused-state injection.

#### Current state 00

| ID | REQ | FIN | ACK | RST | Your NEXT | Your B,D | Actual NEXT/B,D / evidence |
| --- | --- | --- | --- | --- | --- | --- | --- |
| FT01 | 0 | 0 | 0 | 0 | — | — | — |
| FT02 | 0 | 0 | 0 | 1 | — | — | — |
| FT03 | 0 | 0 | 1 | 0 | — | — | — |
| FT04 | 0 | 0 | 1 | 1 | — | — | — |
| FT05 | 0 | 1 | 0 | 0 | — | — | — |
| FT06 | 0 | 1 | 0 | 1 | — | — | — |
| FT07 | 0 | 1 | 1 | 0 | — | — | — |
| FT08 | 0 | 1 | 1 | 1 | — | — | — |
| FT09 | 1 | 0 | 0 | 0 | — | — | — |
| FT10 | 1 | 0 | 0 | 1 | — | — | — |
| FT11 | 1 | 0 | 1 | 0 | — | — | — |
| FT12 | 1 | 0 | 1 | 1 | — | — | — |
| FT13 | 1 | 1 | 0 | 0 | — | — | — |
| FT14 | 1 | 1 | 0 | 1 | — | — | — |
| FT15 | 1 | 1 | 1 | 0 | — | — | — |
| FT16 | 1 | 1 | 1 | 1 | — | — | — |

#### Current state 01

| ID | REQ | FIN | ACK | RST | Your NEXT | Your B,D | Actual NEXT/B,D / evidence |
| --- | --- | --- | --- | --- | --- | --- | --- |
| FT17 | 0 | 0 | 0 | 0 | — | — | — |
| FT18 | 0 | 0 | 0 | 1 | — | — | — |
| FT19 | 0 | 0 | 1 | 0 | — | — | — |
| FT20 | 0 | 0 | 1 | 1 | — | — | — |
| FT21 | 0 | 1 | 0 | 0 | — | — | — |
| FT22 | 0 | 1 | 0 | 1 | — | — | — |
| FT23 | 0 | 1 | 1 | 0 | — | — | — |
| FT24 | 0 | 1 | 1 | 1 | — | — | — |
| FT25 | 1 | 0 | 0 | 0 | — | — | — |
| FT26 | 1 | 0 | 0 | 1 | — | — | — |
| FT27 | 1 | 0 | 1 | 0 | — | — | — |
| FT28 | 1 | 0 | 1 | 1 | — | — | — |
| FT29 | 1 | 1 | 0 | 0 | — | — | — |
| FT30 | 1 | 1 | 0 | 1 | — | — | — |
| FT31 | 1 | 1 | 1 | 0 | — | — | — |
| FT32 | 1 | 1 | 1 | 1 | — | — | — |

#### Current state 10

| ID | REQ | FIN | ACK | RST | Your NEXT | Your B,D | Actual NEXT/B,D / evidence |
| --- | --- | --- | --- | --- | --- | --- | --- |
| FT33 | 0 | 0 | 0 | 0 | — | — | — |
| FT34 | 0 | 0 | 0 | 1 | — | — | — |
| FT35 | 0 | 0 | 1 | 0 | — | — | — |
| FT36 | 0 | 0 | 1 | 1 | — | — | — |
| FT37 | 0 | 1 | 0 | 0 | — | — | — |
| FT38 | 0 | 1 | 0 | 1 | — | — | — |
| FT39 | 0 | 1 | 1 | 0 | — | — | — |
| FT40 | 0 | 1 | 1 | 1 | — | — | — |
| FT41 | 1 | 0 | 0 | 0 | — | — | — |
| FT42 | 1 | 0 | 0 | 1 | — | — | — |
| FT43 | 1 | 0 | 1 | 0 | — | — | — |
| FT44 | 1 | 0 | 1 | 1 | — | — | — |
| FT45 | 1 | 1 | 0 | 0 | — | — | — |
| FT46 | 1 | 1 | 0 | 1 | — | — | — |
| FT47 | 1 | 1 | 1 | 0 | — | — | — |
| FT48 | 1 | 1 | 1 | 1 | — | — | — |

#### Current state 11

| ID | REQ | FIN | ACK | RST | Your NEXT | Your B,D | Actual NEXT/B,D / evidence |
| --- | --- | --- | --- | --- | --- | --- | --- |
| FT49 | 0 | 0 | 0 | 0 | — | — | — |
| FT50 | 0 | 0 | 0 | 1 | — | — | — |
| FT51 | 0 | 0 | 1 | 0 | — | — | — |
| FT52 | 0 | 0 | 1 | 1 | — | — | — |
| FT53 | 0 | 1 | 0 | 0 | — | — | — |
| FT54 | 0 | 1 | 0 | 1 | — | — | — |
| FT55 | 0 | 1 | 1 | 0 | — | — | — |
| FT56 | 0 | 1 | 1 | 1 | — | — | — |
| FT57 | 1 | 0 | 0 | 0 | — | — | — |
| FT58 | 1 | 0 | 0 | 1 | — | — | — |
| FT59 | 1 | 0 | 1 | 0 | — | — | — |
| FT60 | 1 | 0 | 1 | 1 | — | — | — |
| FT61 | 1 | 1 | 0 | 0 | — | — | — |
| FT62 | 1 | 1 | 0 | 1 | — | — | — |
| FT63 | 1 | 1 | 1 | 0 | — | — | — |
| FT64 | 1 | 1 | 1 | 1 | — | — | — |

### 7.3 Sequential state-transition coverage

After the standalone truth-function tests, integrate the state register. Start by applying a synchronous reset edge. Observe Q before, actual next-state candidate before capture, Q after and both outputs decoded from Q after. Lower the clock between rows. The sequence includes the minimum required path IDLE→BUSY→BUSY→DONE→DONE→IDLE, each self-loop and advance, irrelevant input combinations, reset in BUSY and a simultaneous-input case. It also demonstrates that the reset candidate can change before a rising edge without immediately changing Moore outputs. Keep any unused-state injection separate from this normal sequence.

| ID | Event | RST | REQ | FIN | ACK | Your state before→after | Your outputs after | Actual / evidence |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| FS01 | rise | 1 | 0 | 0 | 0 | — | — | — |
| FS02 | rise | 0 | 0 | 1 | 1 | — | — | — |
| FS03 | rise | 0 | 1 | 1 | 1 | — | — | — |
| FS04 | rise | 0 | 1 | 0 | 1 | — | — | — |
| FS05 | rise | 0 | 1 | 1 | 1 | — | — | — |
| FS06 | rise | 0 | 1 | 1 | 0 | — | — | — |
| FS07 | rise | 0 | 1 | 1 | 1 | — | — | — |
| FS08 | rise | 0 | 1 | 0 | 0 | — | — | — |
| FS09 | low hold | 1 | 1 | 1 | 1 | — | — | — |
| FS10 | rise | 1 | 1 | 1 | 1 | — | — | — |
| FS11 | rise | 0 | 1 | 1 | 1 | — | — | — |
| FS12 | rise | 0 | 1 | 1 | 1 | — | — | — |
| FS13 | rise | 0 | 1 | 1 | 1 | — | — | — |

For FS09, lower the clock after FS08 and assert reset while low. Observe BUSY_OUT stays asserted before capture. Restore normal low phase after each later capture. If all request inputs are high, explain why IDLE advances to BUSY, BUSY advances to DONE, and DONE advances to IDLE on successive edges rather than skipping states in a single edge.

### 7.4 Unused-state recovery and reset tests

The unused state 11 is a known two-bit value, not an undefined wire. The 16 truth-function rows with Q=11 must all predict NEXT=00 and both Moore outputs low. When supported, use a separate disposable sequential test copy with an authorized state injection mechanism or a temporary test-load MUX: establish Q=11 by a controlled test operation, restore normal selection, observe outputs 0,0 and on the next rising edge observe IDLE (00). Repeat with reset if desired. Remove the temporary mechanism or keep the test copy clearly isolated; it is not part of the normal FSM. If injection is not supported, use the combinational block tests for 11 and document why sequential injection was unavailable. That is the allowed alternative for this specific test, not a waiver of the required sequential path. Do not interpret unused-state recovery as proof of metastability recovery or physical fault tolerance.

| Case | Required evidence | Actual result / limitation |
|---|---|---|
| FU01 | All 16 unused-state combinational cases pass | — |
| FU02 | Sequential unused-state recovery in disposable test copy, if available | — |
| FU03 | Reset in BUSY and low-phase retention observed in normal circuit | — |
| FU04 | No permanent override or competing driver in normal circuit | — |

**Checkpoint E:** all 64 combinational cases, required sequential transitions and reset cases agree with independent predictions; unused-state recovery verified at least at the combinational level; explain Moore versus Mealy outputs and simultaneous-input behavior. Moore outputs can have physical propagation delay after a state change; this ideal simulation is not a hardware timing measurement.

## 8. Task F — deliberate functional fault, localization and regression

This is a required engineering experiment even if the original design works correctly. First save a known-good independent circuit revision and its passing test log. Duplicate it into a clearly labeled disposable test copy. Introduce exactly one functional fault (such as reversing D0 and D1 of the LOAD selector, swapping two data bit mappings or disconnecting a carry connection in a simulation-only unit). Choose a defect that can be isolated safely and produces a meaningful mismatch. Do not modify real hardware, introduce a short circuit or change the original known-good source. Mark the new revision as **injected fault**, not a spontaneous defect or real incident.

Before making the change, write the prediction and the reason the test discriminates. For a swapped LOAD selector, choose Q, X and MODE such that R and X are different, with RST=0 and WE=1. Predict the correct capture and the faulty capture for both LOAD values; do not merely use a reset or hold row, which masks the selection fault. A vector where X=R also fails to discriminate. Use your own operands rather than a supplied answer. If investigating an arithmetic carry fault, pick operands that require that carry to propagate and a control vector that does not require it.

Use a known Q established by a legitimate reset/load sequence. Verify pre-edge ALU R. Run the exposing test in the injected copy and record the actual mismatch. Find the first wrong signal by comparing expected versus observed values along the path, not by changing several wires at once. If the injected fault has no observable effect for your chosen test, retain that result and improve the discriminating vector. A plausible hypothetical mismatch alone is insufficient. Record the suspected cause, observation that supports it, single repair, revised source and regression tests. Return to the known-good functional contract without leaving a permanent test override. Verify both values of LOAD for the selection fault, a hold case and a reset-dominance case; if you chose another fault, justify an equally relevant regression set. Re-run D01–D08 on the corrected integrated revision if the fault affects that design. For a unit-only fault re-run its unit cases and affected integration behavior.

### 8.1 Fault report template

| Field | Your record |
|---|---|
| Known-good revision and baseline case | — |
| Injected revision and single intentional change | — |
| Discriminating vector and predicted correct result | — |
| Predicted faulty result and why | — |
| Actual faulty observation / evidence | — |
| First incorrect internal signal / hypothesis | — |
| Repair and corrected revision | — |
| Actual corrected result / evidence | — |
| Related regression IDs / outcomes | — |
| Remaining limitations / natural discrepancies (if any) | — |

| Regression ID | Scenario | Expected | Observed | Status / evidence |
|---|---|---|---|---|
| FR01 | Exposing vector after repair | — | — | — |
| FR02 | Alternate path or unaffected control | — | — | — |
| FR03 | Hold with nonzero state | — | — | — |
| FR04 | Reset priority with nonzero state | — | — | — |
| FR05+ | Affected unit/integration cases | — | — | — |

**Checkpoint F:** actual mismatch, reasoning, repaired observation and regression evidence all present. Do not claim a fault was spontaneously discovered if it was deliberately introduced. If no other unexpected fault occurred, record that only after completing the run.

## 9. Evidence, reproduction and independent assessment

### 9.1 Evidence package (E03)

Keep these learner-generated artifacts in the authorized sandbox, separate from the curriculum source files. The names below are suggestions for evidence only, not new required curriculum-tree files. Preserve revisions and document which circuit each log refers to. Redact account names, device identifiers, credentials and personal paths from anything shared. Keep actual circuit files editable, not just screenshots. Document any reused primitive and the revision it came from.

| Evidence item | Required contents | Learner location / status |
|---|---|---|
| Circuit source | ADD3, REG3, D_ALU, D_TOP, counter, FSM and relevant unit harnesses; verified revisions | — |
| Contract and original diagrams | Widths, port order, active levels, storage boundary, carry path, priority and state diagram | — |
| Independent calculations | Five arithmetic traces, independent expected results, fresh D09/D10 and state derivations | — |
| Unit logs | FA recheck, ADD3, REG3, D_ALU, counter and FSM truth function | — |
| Integration/event logs | D01–D10, non-edge cases, counter and FSM sequential tests | — |
| Fault report | Known-good, injected and repaired revisions, exposing case, regression evidence | — |
| Reproduction note | Saved source, reopening procedure, initialization, actual representative test | — |
| Reflection and remediation | Open issues, independent retries, assistance disclosure and limitations | — |

Use the evidence templates in `../learning-notes.md`. For each record include case ID, revision, timestamp, width, input and control values, clock event, independently derived prediction, actual observation, status and evidence location. For combinational rows omit state/clock fields where not applicable. For state tests record before/after separately and identify whether each output refers to current state or next state. Mark supplied expected values as supplied, independently calculated values as derived, and actual values as observed. A case passes only after an actual observation agrees with the independently established applicable contract. No evidence field has been populated for you.

```text
Case ID / revision / date:
Circuit, width, active levels and event:
Inputs, current Q or state:
Expected result, derivation and source (supplied / independently derived):
Observed pre-edge R or candidate, observed post-edge Q and outputs:
Status (Pending / Pass / Fail / Blocked):
Evidence path or identifier:
Discrepancy / first wrong signal / correction / linked retest:
```

### 9.2 Reproducibility exercise

Save the corrected circuit source. Close it and reopen it from disk in the approved simulator; verify the intended revision rather than an older copy. Record simulator version, how to select the appropriate subcircuit and how to set input values and manually generate a rising edge. Reinitialize storage explicitly. Select a representative independent case (preferably D09 or D10) and reconstruct its prior Q through reset/load or the recorded sequence. Predict the expected output independently, execute it, record actual results and compare. A reviewer or future self should be able to repeat the case using your written procedure without oral prompts. Reopen the separate FSM and counter source if those are separate circuit documents and reproduce a representative state transition as an additional confidence check. Do not claim full regression from one representative case.

### 9.3 Competency and mastery decision

Score each criterion 0 (cannot do/explain), 1 (guided or partial) or 2 (correct independently and explain why). Pending means not assessed; Blocked is not a pass. These seven criteria organize the independent laboratory; they are not the final project's P01–P12 rubric. The score is a tracker, not an average-based gate.

| Criterion | Score | Required evidence | Evidence ID / next action |
|---|---|---|---|
| L2-A: arithmetic transfer | Pending | Five ADD3 pairs, FA check, c2/c3 and signed-range reasoning | — |
| L2-B: clocked storage | Pending | Register event observations and reset dominance | — |
| L2-C: integrated control | Pending | D01–D10, ALU unit cases, non-edge invariants and original port map | — |
| L2-D: synchronous counter | Pending | Full next-state table, wrap, hold and reset priority observed | — |
| L2-E: request FSM | Pending | Full 64-case combinational verification and sequential coverage | — |
| L2-F: fault and repair | Pending | Injected mismatch, localized cause, repaired run and regressions | — |
| L2-G: evidence/reproduction | Pending | Reopen and demonstrate independently with traceable evidence | — |

**Completion gate:** all seven criteria reach 2 (14/14 as a convenience total), all mandatory cases match, both safety and evidence-integrity vetoes clear, and live work is complete. Do not average away a missing observation, failed case or incomplete competency. Assistance on the first attempt is acceptable for learning but cannot establish independent mastery; repeat with fresh input values and without step-by-step help. The accepted combinational-only fallback for unused-state injection is limited to that specific optional sequential injection mechanism, not the required 64 actual combinational tests or normal sequential FSM path.

**Safety veto:** unsafe physical work, unauthorized access, untrusted files or unsafe environment changes block advancement. **Evidence-integrity veto:** invented observations, hidden errors, copied answers represented as independent work or unsupported claims block advancement. Record remediation and conduct fresh independent verification before clearing the relevant veto. If you cannot perform live simulation, leave this gate pending even when the calculations are correct.

### 9.4 Reflection questions

1. Explain why a three-bit design needs different overflow reasoning from a four-bit design, with one observed boundary test.
2. Explain which signal controls *what* is captured and which controls *whether* it is captured. Why does synchronous reset have highest priority?
3. Describe a case where R changed but Q did not; identify the exact event and control values.
4. Explain how a counter and the request FSM both use stored state but have different next-state rules.
5. Explain why testing Q=11 in the FSM's standalone next-state block is useful, but does not prove physical recovery from metastability.
6. Describe the first incorrect signal found during deliberate fault injection and why the regression cases are relevant.
7. State two limits of ideal functional simulation and one action that makes your evidence reproducible.

## 10. Expected-value reference (open only after independent derivation)

The following are mathematical expectations, not simulator observations. Hide them while making your initial predictions. Compare each independently calculated result against the reference, then use the actual simulator and record observed values separately. If your result differs from the reference, check width, signed interpretation, prior state and clock event first. If the tool and reference disagree, do not silently change either value.

### 10.1 ADD3 key

| ID | Unsigned total | Signed total | SUM | c0,c1,c2,c3 | C | Vflag |
| --- | --- | --- | --- | --- | --- | --- |
| DA01 | 0 | 0 | 000 | 0,0,0,0 | 0 | 0 |
| DA02 | 4 | 4 | 100 | 0,1,1,0 | 0 | 1 |
| DA03 | 8 | 0 | 000 | 0,1,1,1 | 1 | 0 |
| DA04 | 8 | -8 | 000 | 0,0,0,1 | 1 | 1 |
| DA05 | 4 | 4 | 100 | 1,1,1,0 | 0 | 1 |

For DA02, 3+1=4 fits unsigned width but signed range ends at +3, so Vflag=1 while C=0. For DA03, 7+1=8 gives carry but signed −1+1=0 fits, so Vflag=0. DA04 gives both unsigned carry and signed overflow, because −4+−4=−8 is outside range. DA05 includes Cin=1, and 2+1+1=4 overflows the signed range. Re-derive the bit trace yourself.

### 10.2 REG3 event key

| ID | Expected Q before | Expected Q after |
| --- | --- | --- |
| DR01 | unknown | 000 |
| DR02 | 000 | 000 |
| DR03 | 000 | 101 |
| DR04 | 101 | 101 |
| DR05 | 101 | 101 |
| DR06 | 101 | 101 |
| DR07 | 101 | 101 |
| DR08 | 101 | 010 |
| DR09 | 010 | 010 |
| DR10 | 010 | 010 |
| DR11 | 010 | 000 |
| DR12 | 000 | 000 |
| DR13 | 000 | 000 |
| DR14 | 000 | 011 |
| DR15 | 011 | 011 |
| DR16 | 011 | 000 |

### 10.3 Counter transition reference

The enabled increment candidate bits are `n0=¬Q0` and `n1=Q1⊕Q0`. Select held Q when EN=0, and zero when RST=1. In the compressed table below both EN values are covered for RST=1; expand them when testing the 16 individual combinations.

| Q | EN=0,RST=0 | EN=1,RST=0 | RST=1 (any EN) |
| --- | --- | --- | --- |
| 00 | 00 | 01 | 00 |
| 01 | 01 | 10 | 00 |
| 10 | 10 | 11 | 00 |
| 11 | 11 | 00 | 00 |

| ID | Expected before | Expected after |
| --- | --- | --- |
| CN01 | unknown | 00 |
| CN02 | 00 | 01 |
| CN03 | 01 | 10 |
| CN04 | 10 | 10 |
| CN05 | 10 | 11 |
| CN06 | 11 | 00 |
| CN07a | 00 | 01 |
| CN07b | 01 | 10 |
| CN07 | 10 | 10 |
| CN08 | 10 | 00 |

### 10.4 FSM derivation and compact exhaustive key

For current state Q1Q0, `I=¬Q1∧¬Q0`, `B=¬Q1∧Q0`, `D=Q1∧¬Q0`. The equations with reset included are:

```text
next1 = ¬RST ∧ ((B ∧ FIN) ∨ (D ∧ ¬ACK))
next0 = ¬RST ∧ ((I ∧ REQ) ∨ (B ∧ ¬FIN))
BUSY_OUT = B
DONE_OUT = D
```

For state 11 all three decodes are zero, so both next bits and both Moore outputs are zero. For reset=1 the next-state bits are zero regardless of REQ/FIN/ACK; the Moore outputs still depend on current state. The table below lists 8 input triples for each Q with RST=0 and the shared RST=1 result, covering all 64 combinations. B,D denote BUSY_OUT,DONE_OUT of the current state. The displayed next state is a combinational candidate, not an immediate change of Q.

| Q | REQ FIN ACK | NEXT, RST=0 | NEXT, RST=1 | Current B,D (both reset values) |
| --- | --- | --- | --- | --- |
| 00 | 000 | 00 | 00 | 0,0 |
| 00 | 001 | 00 | 00 | 0,0 |
| 00 | 010 | 00 | 00 | 0,0 |
| 00 | 011 | 00 | 00 | 0,0 |
| 00 | 100 | 01 | 00 | 0,0 |
| 00 | 101 | 01 | 00 | 0,0 |
| 00 | 110 | 01 | 00 | 0,0 |
| 00 | 111 | 01 | 00 | 0,0 |

| Q | REQ FIN ACK | NEXT, RST=0 | NEXT, RST=1 | Current B,D (both reset values) |
| --- | --- | --- | --- | --- |
| 01 | 000 | 01 | 00 | 1,0 |
| 01 | 001 | 01 | 00 | 1,0 |
| 01 | 010 | 10 | 00 | 1,0 |
| 01 | 011 | 10 | 00 | 1,0 |
| 01 | 100 | 01 | 00 | 1,0 |
| 01 | 101 | 01 | 00 | 1,0 |
| 01 | 110 | 10 | 00 | 1,0 |
| 01 | 111 | 10 | 00 | 1,0 |

| Q | REQ FIN ACK | NEXT, RST=0 | NEXT, RST=1 | Current B,D (both reset values) |
| --- | --- | --- | --- | --- |
| 10 | 000 | 10 | 00 | 0,1 |
| 10 | 001 | 00 | 00 | 0,1 |
| 10 | 010 | 10 | 00 | 0,1 |
| 10 | 011 | 00 | 00 | 0,1 |
| 10 | 100 | 10 | 00 | 0,1 |
| 10 | 101 | 00 | 00 | 0,1 |
| 10 | 110 | 10 | 00 | 0,1 |
| 10 | 111 | 00 | 00 | 0,1 |

| Q | REQ FIN ACK | NEXT, RST=0 | NEXT, RST=1 | Current B,D (both reset values) |
| --- | --- | --- | --- | --- |
| 11 | 000 | 00 | 00 | 0,0 |
| 11 | 001 | 00 | 00 | 0,0 |
| 11 | 010 | 00 | 00 | 0,0 |
| 11 | 011 | 00 | 00 | 0,0 |
| 11 | 100 | 00 | 00 | 0,0 |
| 11 | 101 | 00 | 00 | 0,0 |
| 11 | 110 | 00 | 00 | 0,0 |
| 11 | 111 | 00 | 00 | 0,0 |

| ID | Expected state before | Expected state after | Outputs after B,D |
| --- | --- | --- | --- |
| FS01 | unknown | 00 | 0,0 |
| FS02 | 00 | 00 | 0,0 |
| FS03 | 00 | 01 | 1,0 |
| FS04 | 01 | 01 | 1,0 |
| FS05 | 01 | 10 | 0,1 |
| FS06 | 10 | 10 | 0,1 |
| FS07 | 10 | 00 | 0,0 |
| FS08 | 00 | 01 | 1,0 |
| FS09 | 01 | 01 | 1,0 |
| FS10 | 01 | 00 | 0,0 |
| FS11 | 00 | 01 | 1,0 |
| FS12 | 01 | 10 | 0,1 |
| FS13 | 10 | 00 | 0,0 |

## 11. Final handoff and learning boundaries

Add the E03 evidence index, your own diagrams, unresolved items, remediation attempts and mastery decisions to `../learning-notes.md`. The required competencies are arithmetic transfer, register control, datapath integration, synchronous counting, state-machine design, verification, fault isolation and evidence reproduction. A successfully completed paper exercise is useful but is not a replacement for the live lab or assessed project.

When all gates pass, the next learning document is `../Projects/README.md`. Read its project scope and the existing `../Projects/project-acceptance-criteria.md` before attempting the assessed four-bit configurable accumulator. Reuse verified primitives with recorded provenance, but derive and verify the complete ALU4 interface, including all four operations and flags. Do not carry three-bit test expectations or the one-bit MODE interface into the four-bit project. Detailed CPU instruction execution, hardware timing closure, formal verification, real electrical testing and accelerator design belong to later modules or specialist study.

**Learner completion status:** Pending. Record the decision date, evidence identifiers, actual scores and outstanding blockers only after executing the independent laboratory.
