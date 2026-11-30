# Projects — Four-bit Configurable Accumulator

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C02-Computer Hardware and Processor Architecture/`  
**Module:** `03-Digital-Logic-and-Computer-Building-Blocks/`  
**File:** `Projects/README.md`  
**Version:** 1.0 | **Level:** Beginner, Stage 0 | **Purpose:** Assessed project orientation and reproducible execution plan

## 1. Project purpose and learning outcomes

**Project title:** Four-bit configurable accumulator with gate-built arithmetic and explicit clocked control.

An accumulator is a register whose stored value can be reused as an operand for a later computation. This project asks you to build a small digital system that receives an external four-bit operand, calculates one of four arithmetic or logical results, and conditionally commits a value to storage on a rising clock edge. A correct circuit is necessary but not sufficient: you must derive expectations independently, run tests, diagnose a controlled defect, retain evidence and reproduce the final design from a saved file.

Consider a stored value of 3. If the external input is 5 and ADD is selected, the arithmetic candidate is 8. The candidate exists before the rising edge; only the specified control combination can authorize its capture. The accumulator might instead hold 3, load the external 5, or reset to 0. That distinction is the reason this project combines data processing with state and control. A calculation is not automatically a state update.

The result is a **local functional simulation**, not a complete processor, a production hardware design, or a physical electrical implementation. You supply control bits manually; there is no instruction decoder or automatic controller. The project prepares you to understand later CPU organization by making the boundary between combinational processing and stored state concrete.

By completion, you must independently be able to:

- Define an explicit digital interface with named ports, bit widths, operation codes, flag conventions, active levels, initialization policy and update event.
- Reuse your own verified HA, FA, ADD4 and register components, explaining their internal behavior and identifying the revision actually submitted.
- Implement all four ALU4 operations using gate-built arithmetic, bitwise logic and multiplexer selection; explain carry, no-borrow, signed overflow, zero and sign-bit flags.
- Integrate arithmetic, routing and a register with reset, write-enable and direct-load priority; distinguish pre-edge candidates from post-edge state and recomputed outputs.
- Independently derive expected outputs, verify unit and integration cases, detect an intentionally introduced functional defect, isolate it, repair it and rerun affected tests.
- Supply inspectable circuit source and traceable evidence so a reviewer or your future self can reproduce a representative independent case without oral assistance.

## 2. Navigation and relationship to prior learning

The three project files have different roles. Use the acceptance contract before building, not just after testing.

| File | Purpose | When to use |
|---|---|---|
| `Projects/README.md` (this file) | Project orientation, exact scope, dependencies, run order and evidence plan | Before implementing; revisit at handoff |
| [01-simulate-an-adder-register-and-mini-datapath.md](01-simulate-an-adder-register-and-mini-datapath.md) | Detailed assessed implementation phases, test instructions and deliverables | After admission and orientation |
| [project-acceptance-criteria.md](project-acceptance-criteria.md) | Binding rubric, mandatory vectors, invariants, evidence and acceptance decision | Read before design; apply throughout and at final review |

The following learning resources support this project. A relative link may refer to a curriculum file that is scheduled for later development; its presence does not imply that the file has already been authored or that you have completed it.

| Resource | Required contribution |
|---|---|
| [Module README](../README.md) | Prerequisites, safety, notation and complete learning sequence |
| [Learning notes](../learning-notes.md) | Lesson reasoning, revision references, remediation, E02/E03/E04 evidence indexing |
| [Practice questions](../practice-questions.md) | Formative gap detection and corrected independent attempts |
| [Laboratory README](../Labs/README.md) | Approved environment, preflight and observation method |
| [Guided lab](../Labs/01-simulate-an-adder-register-and-mini-datapath-guided-lab.md) | Four-bit ADD/XOR practice, reusable HA/FA/ADD4/REG4 and guided evidence |
| [Independent lab](../Labs/02-independent-practice-and-evidence.md) | Independent three-bit transfer, counter/FSM, fault diagnosis and reproduction |
| [07 — Adders](../07-half-adders-full-adders-and-binary-arithmetic.md) | Carry chain, fixed-width arithmetic and overflow |
| [08 — ALU](../08-arithmetic-logic-unit-from-gates.md) | Exact four-mode ALU4 architecture and flags |
| [09 — Storage](../09-latches-flip-flops-and-registers.md) | Positive-edge storage and explicit reset/enable behavior |
| [10 — Timing](../10-clocks-clock-edges-and-synchronization.md) | Manual clock discipline, timing abstraction and limits |
| [12 — Datapaths](../12-datapaths-and-control-signals.md) | Integrated routing, control priority, pre/post-edge observations |
| [Module review](../module-review-and-mastery-check.md) | Separate final knowledge and fresh practical assessment after project acceptance |

### 2.1 Guided practice versus independent practice versus assessed implementation

| Characteristic | Guided laboratory (E02) | Independent laboratory (E03) | Assessed project (E04) |
|---|---|---|---|
| Data width | Four bits | Three bits | Four bits |
| Operation selector | MODE, 1 bit | MODE, 1 bit | OP, 2 bits |
| Arithmetic/logic operations | ADD, XOR | ADD, XOR | ADD, SUB, AND, XOR |
| Main purpose | Learn construction with instructions | Transfer principles without copying a full solution | Integrate, verify, document and justify a complete implementation |
| Additional circuits | HA/FA/ADD4, REG4 | ADD3, REG3, modulo-4 counter and FSM | HA/FA/ADD4, ALU4, storage/control and accumulator |
| Evidence | Guided actual runs | Independent cases, counter/FSM, fault recovery | Required unit/integration cases, fresh sequence, fault/repair and reproduction |

Do not submit a four-bit copy of the guided two-mode circuit or a widened three-bit independent circuit without implementing the additional SUB, AND and full flag contracts. The counter and FSM are separate independent-lab deliverables, not required blocks in the assessed accumulator. Preserve their evidence in E03 rather than complicating the project. In E04, credit reuse only when the reused components are yours and their behavior is revalidated on the assessed revision.

## 3. Admission and safe environment

### 3.1 Readiness checklist (complete before building)

- [ ] Prior modules 00–02 completed; fixed-width binary, hexadecimal and two's-complement reasoning from module 02 recalled independently.
- [ ] All twelve theory gates completed at the required depth; remaining prerequisite gaps addressed with fresh attempts.
- [ ] Formative questions attempted and core misconceptions remediated in learning notes.
- [ ] Guided lab E02 completed with actual observations, saved circuit and successful reopen/reproduction.
- [ ] Independent lab E03 completed at all seven criteria at score 2 (14/14), mandatory live tests and both vetoes cleared.
- [ ] Existing project acceptance criteria P01–P12 read and located; mandatory tests and evidence requirements understood.
- [ ] Authorized graphical simulator, local approved workspace and manual clock method available; installation and component semantics checked.

An unchecked requirement is not a passing result. If fixed-width arithmetic is weak, revisit module 02 and lesson 07 before building; if clock or reset behavior is weak, revisit lessons 09–10. If the simulator is blocked, complete design and arithmetic preparation on paper, mark live requirements pending, and obtain authorized access before project acceptance.

### 3.2 Tools and safety boundaries

Use Logisim-evolution or an approved graphical simulator that supports the required logic gates, explicit bit widths, MUXes, splitters, constants, clocked storage, input pins and numeric observations. Paper, an ordinary calculator and a local text editor are sufficient for expectations and records. No programming, paid resources, cloud service, FPGA, external hardware, physical electrical testing or privileged access is necessary. Follow the official release and installation instructions identified by the laboratory orientation; check the selected release against your operating system, architecture and runtime. Do not assume that every package has the same runtime requirements or component defaults.

Work inside an authorized user-owned sandbox. Use only synthetic operands and controls. Do not download untrusted circuit files, execute unknown scripts, bypass installation policies, share credentials, or expose personal paths in screenshots. Do not physically wire circuits or probe electrical equipment for this project. Save an immutable-in-practice baseline copy of known-good work, then make a new working revision; use a separate disposable copy for intentional faults. A screenshot cannot replace an editable circuit or a test log.

| Environment field | Record your actual value |
|---|---|
| OS and architecture | — |
| Simulator name and exact version | — |
| Release provenance and runtime (if required) | — |
| Approved workspace reference (redact private details) | — |
| Circuit revision and dependencies | — |
| Manual CLK method; verified rising-edge trigger | — |
| Native enable/clear/preset pin semantics | — |
| Date and preflight evidence ID | — |

Recheck the lab preflight after tool/version changes. Verify numeric values rather than relying on wire colors. Check splitter bit order using distinct patterns such as `1001` and `0010`. Check that the register holds when D changes without a rising edge. Keep automatic clock ticks off for required manual traces. If a clock component is used instead of a pin, verify actual low/high levels and individual edge behavior. An automatic simulator tick is not necessarily one full cycle.

## 4. Exact project interface and functional contract

### 4.1 Data and notation

All operand, result and accumulator buses are four bits. Bit 3 (MSB) is written left; bit 0 (LSB) right. Hex digits `0`–`F` represent four-bit patterns; for example `A=1010` and `F=1111`. Unsigned range 0–15; signed two's-complement range −8 to +7. The same bits may be interpreted as either. `¬`, `∧`, `∨`, `⊕` mean NOT, AND, OR and XOR. `mod 16` is the nonnegative remainder in 0–15. All required controls are one bit except OP. Positive logic is assumed. `any` means 0 or 1, not an unresolved value. Unknown initial state is not assumed to be zero. An explicit reset edge establishes a known Q. `Vflag` denotes signed overflow, not voltage.

| Top-level port | Direction | Width | Meaning |
|---|---|---:|---|
| X[3:0] | Input | 4 | External operand or direct-load value |
| OP[1:0] | Input | 2 | Arithmetic/logic operation code |
| RST | Input | 1 | Active-high synchronous reset, highest priority |
| WE | Input | 1 | Active-high write enable |
| LOAD | Input | 1 | 1 selects X; 0 selects ALU candidate R |
| CLK | Input | 1 | 0→1 captures next state |
| Q[3:0] | Output | 4 | Stored accumulator value; feeds back to ALU A |
| R[3:0] | Output | 4 | Current combinational ALU result |
| C | Output | 1 | ADD carry or SUB no-borrow; 0 in logic modes |
| Vflag | Output | 1 | Signed overflow in arithmetic modes; 0 otherwise |
| Z | Output | 1 | 1 iff selected R is 0000 |
| N | Output | 1 | Selected R bit 3, sign-bit indication |

### 4.2 Reusable component interfaces

| Component | Inputs (width) | Outputs (width) | Required design |
|---|---|---|---|
| HA | A,B (1 each) | S,C (1 each) | XOR and AND |
| FA | A,B,Cin (1 each) | S,Cout (1 each) | Two HA blocks plus OR |
| ADD4 | A,B (4 each), Cin (1) | SUM (4), c3,c4 (1 each) | Four FA stages; carry LSB→MSB |
| ALU4 | A,B (4 each), OP (2) | R (4), C,Vflag,Z,N (1 each) | Shared ADD/SUB, parallel AND/XOR, 4:1 result selection and flags |
| REG4 | IN (4), E,RST,CLK (1 each) | Q (4) | Positive-edge storage plus explicit enable/reset MUXes |
| Accumulator | X (4), OP (2), RST,WE,LOAD,CLK (1 each) | Q,R (4 each), C,Vflag,Z,N (1 each) | ALU4 feedback and control |

Allowed: primitive Boolean gates, MUXes, splitter/joiners, constants, DFF or register primitives, pins and probes. A built-in adder or ALU may be used as a separate reference but must not be the submitted computation core. A configured MUX or storage primitive is permissible; inspect and test its behavior. Do not leave required inputs floating or connect two active output drivers to the same wire.

### 4.3 ALU4 operations and flags

| OP | Function | R | C | Vflag |
|---|---|---|---|---|
| 00 | ADD | (A+B) mod 16 | c4, unsigned carry | c3 ⊕ c4 |
| 01 | SUB | (A−B) mod 16 | c4, unsigned no-borrow | c3 ⊕ c4 |
| 10 | AND | A ∧ B bit by bit | 0 | 0 |
| 11 | XOR | A ⊕ B bit by bit | 0 | 0 |

In all modes `Z=1` iff `R=0000`, and `N=R3`. C and Vflag must actually be zero in AND/XOR, not just hidden on the display. C in SUB denotes no-borrow for this contract (1 iff unsigned A≥B). It is not a universal processor convention. N alone does not indicate signed overflow. No flags are stored in a separate register.

The arithmetic path uses `sub=¬OP1∧OP0`, `Bprime_i=B_i⊕sub`, `c0=sub`. `ADD4` generates SUM, c3 (carry into sign bit) and c4 (carry out). For the result MUX, D0=SUM, D1=SUM, D2=AND4, D3=XOR4. Mask carry and overflow by `¬OP1`; derive Z and N from the selected R, not SUM. This summary defines the expected contract; the implementation procedure is in the assessed project specification and lesson 08.

### 4.4 Datapath routing and update priority

```text
Q[3:0] -----> ALU4 A        X[3:0] -----> ALU4 B
OP[1:0] ----> ALU4 OP       ALU4 outputs: R, C, Vflag, Z, N

R ----------> D0 |MUX LOAD| --> L (load candidate)
X ----------> D1 |        |     selector = LOAD
Q ----------> D0 |MUX WE  | --> W (write candidate)
L ----------> D1 |        |     selector = WE
W ----------> D0 |MUX RST | --> D (register input)
0000 -------> D1 |        |     selector = RST
D ----------> [REG4, positive-edge] --> Q[3:0]
CLK --------> [REG4 clock port]         Q feeds back above
```

This is a functional port map, not a physical schematic. The diagram uses bare positive-edge storage at its final stage. If using your tested REG4 wrapper instead, connect the LOAD MUX output L to REG4 IN, WE to E, RST to RST and CLK to CLK. The wrapper already implements the WE and RST selections; do not duplicate them. Both implementations have the same functional contract. Keep any native asynchronous reset or preset inactive at its documented level. If using external enable selection, native storage enable must be active. Do not gate CLK with a simple AND gate. Feedback goes through storage, not an uncontrolled combinational loop.

| RST | WE | LOAD | Captured value at rising edge |
|---|---|---|---|
| 1 | any | any | 0000 |
| 0 | 0 | any | Q (hold) |
| 0 | 1 | 1 | X |
| 0 | 1 | 0 | R |

The equivalent explicit priority rule at a rising edge is:

```text
Q_next = 0000       if RST=1
       = Q          if RST=0 and WE=0
       = X          if RST=0 and WE=1 and LOAD=1
       = ALU(Q,X,OP) if RST=0 and WE=1 and LOAD=0
```

If there is no rising edge, Q holds after the previous output has settled. Reset and enable are synchronous; changes while CLK is high or low do not by themselves write Q. The ALU receives A=Q, B=X continuously. OP may be irrelevant to the captured value during reset, hold or direct load, but the combinational result and flags are still meaningful when inputs are known.

### 4.5 Example: separate the candidate and committed state

With `Q=0011`, `X=0101`, OP=`00`, RST=0, WE=1, LOAD=0, the pre-edge ADD is 3+5=8. R=`1000`, C=0, Vflag=1 (signed 8 is outside −8..7), Z=0 and N=1. The rising edge captures `1000`. If X and OP remain unchanged, the post-edge ALU recomputes 8+5=13 and R becomes `1101` (C=0, Vflag=0, Z=0, N=1); the new Q remains `1000`. In signed interpretation the recomputed operands are −8 and +5, sum −3. This is not a second state update. A later falling edge leaves Q unchanged. With LOAD=1 but WE=0 at a later rising edge, Q still holds. With RST=1 at a rising edge, Q becomes `0000` regardless of LOAD and WE.

Record the pre-edge R and all four pre-edge flags before raising CLK; after settling record Q. Do not compare the recomputed R to the pre-edge oracle. An example is a prediction, not a measured simulator run.

## 5. Test-first project execution plan

Complete the following phases in order. Do not integrate unverified subcircuits simply because their symbols look right. Read the detailed project specification and acceptance file alongside this navigation plan.

| Phase | Work and checkpoint | Rubric coverage |
|---|---|---|
| 1 — Specification | Write charter, interfaces, exact port map and expected results; reserve independent test cases | P01, P02 |
| 2 — Unit implementation | Reuse and revalidate HA/FA/ADD4; implement ALU4, verify each operation and flag independently before feedback | P03–P07 |
| 3 — Storage and integration | Verify REG4, choose one equivalent routing implementation and assemble top-level circuit | P08, P09 |
| 4 — Verification | Prescribed trace, I01–I07, fresh sequence, controlled fault and regression; retain actual evidence | P09–P11 |
| 5 — Documentation and handoff | Save final source, test logs, evidence index and reflection; reopen, reproduce and score every criterion | P01, P12 and complete rubric |

### 5.1 Before construction: charter and revision reuse

Write a one-page specification in your learner evidence folder. State the problem, included and excluded features, the port tables, bit widths, operation codes and flag semantics, initialization and state priority. Draw your own diagram with separate data/control labels, clear port IDs, bus widths and storage boundary. Write the unit and integration predictions before execution. Keep fresh test derivations separate from supplied expectations. Reserve the new independent sequence until you can devise it yourself. Record what each test is intended to distinguish, not merely the number of tests.

Record the actual reused components before you create the final candidate. These are learner-owned circuits, not reference solutions obtained from another person.

| Component | Original lab evidence / revision | Assessed revision | Changes and revalidation result |
|---|---|---|---|
| HA | — | — | Pending |
| FA | — | — | Pending |
| ADD4 | — | — | Pending |
| REG4 or bare storage plus explicit control | — | — | Pending |

If a component is correct and compatible, reuse it rather than rebuilding without reason. If the interface or width is incompatible, create a separately named revision, document the change and repeat its tests. Do not modify the old evidence to imply it refers to the new revision. Do not reuse someone else's complete submission. Acknowledge reference ideas and explain how they informed your own work.

### 5.2 Unit testing checkpoints

| Suite | Minimum actual tests on assessed revision | Required reasoning and outputs |
|---|---|---|
| HA | 4/4 | S,C and `A+B=S+2C` |
| FA | 8/8 | S,Cout and `A+B+Cin=S+2Cout` |
| ADD4 | 8 supplied A01–A08 + at least 4 fresh (including Cin=1) | SUM, carry, signed overflow; carry chain and bit indexing |
| ALU4 | 32 supplied + 8 fresh (two new operand pairs × all four OP modes) | R,C,Vflag,Z,N for every vector, logic flag masking |
| REG4 | REG01–REG09 in acceptance file, plus intervening falling-edge holds | Rising-edge capture, enable hold, reset priority, no asynchronous change |

For ALU4 use the eight prescribed operand pairs in the acceptance file. The additional two pairs must be distinct from those pairs and each other. Evaluate ADD and SUB using exact unsigned totals/differences with modulo 16, and signed interpretations with range −8..7. Evaluate AND/XOR bitwise and derive Z,N from R. Do not copy expected values into actual columns. Test selection with distinguishable results, including logic operations when the unselected arithmetic path has nonzero carry or overflow. The optional 1,024-case exhaustive ALU test is not necessary for acceptance and must not be claimed unless actually run. No programming is required.

### 5.3 Integration run order (repeatable from disk)

1. Open the saved, named assessed circuit in the approved simulator; check version, dependency availability and top-level circuit selection. Ensure propagation is enabled and automatic ticks disabled. Identify CLK, inputs, Q, R and flag probes using your diagram.
2. Before a prescribed rising-edge sequence, start CLK low. Do not assume a stored value survives reopen. For the first reset row, set RST and the prescribed other inputs; mark the unspecified initial pre-edge values unknown/not compared for acceptance, while retaining any actual displayed values separately. Raise CLK once and wait for Q to settle; verify zero.
3. Lower CLK and verify Q holds. For each subsequent row, set X, OP, WE, LOAD and RST while low. Wait for outputs to settle. Record Q_before, R_before, C/Vflag/Z/N_before and the clock level. Compare these with the independent expectation for the current state and inputs.
4. Raise CLK once, let the circuit settle and record Q_after. If R recomputes, label it R_after rather than confusing it with R_before. Lower CLK and record the expected hold. Do not silently reset between rows or skip required intermediate states.
5. Execute all 13 original Integration/P01–P13 rows in order, using the exact supplied controls and inputs in the acceptance file. Then execute I01–I07 with the stated preparation state, including a nonzero Q wherever necessary to detect an unintended reset/hold. Change inputs without a rising edge and observe ALU behavior separately from storage.
6. Design a genuinely fresh sequence of at least six rising-edge captures starting from a new reset, covering SUB, XOR, hold, direct load and reset dominance. Include both borrow and no-borrow, signed overflow and zero-result arithmetic in the overall project tests. Write the predictions first, then record actual outputs. Preserve all preparation and falling-edge observations.
7. Save the corrected circuit and results. Reopen from disk in a fresh session, establish known initial conditions and reproduce one representative independent case using only the recorded instructions. If reopening changes behavior, investigate before acceptance.

The prescribed integration trace has 13 rising-edge rows; the initial unknown pre-edge fields are intentionally exempt from comparison. I01–I07 contain both edge and non-edge actions, so do not count them as seven additional rising edges. The acceptance file supplies exact cases, not observed results. Its rubric IDs P01–P12 overlap with integration IDs P01–P13: use `Rubric/P01` and `Integration/P01` in the evidence index to avoid ambiguity.

### 5.4 Controlled negative test and regression

Use a separate disposable copy, never the known-good circuit. Select one functional defect (e.g., reverse MUX input order or break a carry connection). Predict an input that distinguishes correct and faulty behavior. Record the actual mismatch and localize it by inspecting the first incorrect signal. Restore or repair the affected wiring in a new revision, rerun the exposing vector, then rerun affected boundary and integration cases. Document which tests were repeated and why. An intentional defect is a learning experiment, not a real incident. If the attempted injection is not detected, improve the discriminating test rather than inventing a mismatch.

| Symptom | First checks | Diagnostic principle |
|---|---|---|
| Wrong sum only on carry propagation | FA Cout, c_i mapping, splitter index | Isolate stage where carry first differs |
| Wrong operation when OP changes | Selector bit order, MUX D0–D3 mapping, sub | Use operands with distinct candidate values |
| C or Vflag nonzero in logic mode | Mask signal ¬OP1 and flag output wiring | Inspect actual flag output, not visibility |
| Q updates when reset asserts without rising edge | Native asynchronous clear, RST MUX, trigger setting | Distinguish reset selection from storage capture |
| Q holds unexpectedly on rising edge | WE, RST, native enable, actual edge and D candidate | Compare L/W/D with pre-edge expectation |
| Post-edge R differs from expected pre-edge R | New Q feedback and observation timing | Confirm Q_after; calculate R_after separately |

Record failures, unknowns, errors and corrected reruns. Do not replace all unknown values with zero, or edit the specification to match a defective circuit. Update the remediation register in learning notes and repeat fresh checks independently where guidance was needed.

## 6. Submission package and evidence ownership

The original module has exactly three project instructional files. The files below are **suggested learner-created artifacts in a separate approved sandbox**, not new curriculum paths and not files already supplied. Store source, logs and documentation using relative references. A single .circ with reusable named subcircuits is acceptable; if split across files, document every dependency.

```text
<approved-local-project-workspace>/
  accumulator-assessed.circ
  project-report.md
  architecture-and-interface.md
  unit-tests.md
  integration-tests.md
  fault-and-regression.md
  evidence-index.md
  reflection.md
  evidence/                     # actual observations and labeled exports
  disposable-fault-copy/        # separate intentional-defect source
```

| Deliverable | Minimum content |
|---|---|
| Editable circuit source | HA/FA/ADD4/ALU4 and register/control hierarchy, top-level accumulator, exact revision and dependencies |
| Project report | Purpose, scope, version/OS/runtime, startup instructions, input format, explicit reset, clock interaction and reproducible test order |
| Architecture and contract | Data/control diagram, widths, named ports, OP table, flags, control priority and non-edge invariant |
| Unit log | HA/FA all rows, ADD4 supplied and fresh tests, ALU4 40+ vectors, register evidence |
| Integration log | Prescribed and fresh sequences, I01–I07, actual pre-edge R/flags and post-edge Q, falling-edge holds |
| Fault/repair log | Original expected result, faulty observed mismatch, diagnosis, corrected revision and regression observations |
| Evidence index | Case IDs, revision, source provenance, local references, expected/derived/observed classification and limitations |
| Reflection | Carry versus overflow, SUB no-borrow, state priority, pre/post-edge feedback and at least two simulation limitations |

Use learning-notes **E04** to reference this package; E02 and E03 remain distinct. Your report is not this curriculum README. It describes the actual built circuit and actual execution environment. You may learn from reference designs but must acknowledge borrowed ideas, own your implementation and demonstrate independent reasoning. Do not present a peer's circuit or a supplied answer as your own work. Never fill observation cells from the key or fabricated screenshots.

### 6.1 Evidence templates

Use one row per actual execution and keep prior failed rows. When a field is irrelevant (e.g. Q for HA), use N/A. When unresolved, record unknown. When not attempted, use Pending. Expected values may be provided by the specification; independent derivation is your reasoning before execution; observed values come only from the actual run. Verified means observations were compared against independently derived expectations under the documented conditions. It does not imply physical testing.

| Suite/case ID | Circuit revision | Inputs / width / event | Q before | Expected R/flags/Q after or unit outputs | Independent derivation ref | Actual values | Status / evidence ID |
|---|---|---|---|---|---|---|---|
| — | — | — | — | — | — | — | Pending |

| Evidence ID | Suite/case IDs | Relative artifact path / row | Version and revision | Type and provenance | Limitations |
|---|---|---|---|---|---|
| — | — | — | — | — | — |

A local file path or screenshot filename is meaningful only if it exists and matches the specified test and revision. Do not include personal identifiers. Evidence ownership requires explaining how you obtained each artifact. For a reproduction, record the exact steps needed to reset/load the initial state, select the circuit, enter input values, generate edges and observe output. A successful reproduction of one representative case does not imply every case was rerun.

## 7. Project acceptance and orientation mastery

The binding acceptance contract is [project-acceptance-criteria.md](project-acceptance-criteria.md). Its 12 criteria are mandatory; this summary does not replace their exact requirements. Rate each criterion separately: 0 = cannot do/explain, 1 = guided or partial, 2 = independently correct with explanation and evidence. Pending is not passing. No averaging or compensating score is permitted.

| Criterion | Review focus |
|---|---|
| P01 | Scope, safety and reproducibility |
| P02 | Architecture and interface |
| P03 | Gate-level HA/FA |
| P04 | ADD4 |
| P05 | Arithmetic ALU4 |
| P06 | Logic and flags |
| P07 | ALU tests |
| P08 | Register behavior |
| P09 | Datapath integration |
| P10 | Negative and non-edge tests |
| P11 | Independent sequence |
| P12 | Review, explanation and evidence |

**Acceptance requires all mandatory live results correct, all twelve criteria at score 2 (24/24), and both vetoes cleared.** A paper-only demonstration is not project acceptance. The safety veto blocks unauthorized or unsafe activity. The evidence-integrity veto blocks fabricated observations, concealed mismatches, unjustified claims or passing with missing mandatory evidence. If a test or tool is blocked, retain the pending status and address the blocker; do not lower the bar. Use the scorecard in the acceptance file to record the actual decision.

Before starting the implementation file, independently answer these orientation checks without copying the text:

1. How do the guided lab, independent lab and assessed project differ in widths, selector codes, scope and evidence? Which components can you legitimately reuse?
2. Where are the exact operation/flag contract, full implementation procedure and acceptance rubric? Locate each file using its relative path.
3. Describe the four priority cases and what happens if RST changes while CLK is low without a rising edge. Why are the ALU flags not stored?
4. Explain the distinction among expected, independently derived and observed evidence, and why a final screenshot is insufficient.
5. Describe how a reviewer can reproduce one independent case from your saved revision. What does a project pass establish, and what does it not establish?

**Orientation gate:** explain each answer independently, locate the specification and rubric, identify your actual environment and required prior evidence, and resolve gaps. This is readiness to begin the project, not a new scoring rubric or a replacement for the 24/24 project gate. Record the decision and any next action in learning notes. No learner completion is prefilled.

## 8. Engineering handoff and scope boundaries

The project connects small functional blocks to a system contract. Modular interfaces make verification and reuse possible: you can verify arithmetic without state, verify storage without arithmetic, and isolate integration errors at the point a value is selected or captured. Sharing one adder for ADD and SUB reduces duplicated arithmetic logic in this teaching architecture but adds control and routing; the ripple-carry structure is easy to explain but may have a longer carry dependency. These are architectural trade-offs, not measured performance results for your circuit.

In later CPU organization, instruction decoding and sequencing automate control, and additional registers, memories and interfaces extend the datapath. This project deliberately omits program counter, instruction memory, instruction decoder, RAM, automatic controller and bus arbitration. HDL, FPGA, physical wiring, transistor-level behavior, actual voltage/current, timing closure, clock-domain crossing verification and fabrication remain outside the required implementation. Successful functional simulations verify the tested contract under the selected simulator configuration; they do not establish production readiness or analog/electrical reliability. No timing or energy claims should be made from this ideal model. Preserve the labeled architecture, evidence and reasoning for module `04-CPU-Organization-and-Instruction-Execution/` and later module 19; the accumulator is not a CPU or a GPU model.

After orientation, open [the assessed implementation file](01-simulate-an-adder-register-and-mini-datapath.md) and work through its phases, applying the rubric during development. Once accepted, proceed to the separate [module review and mastery check](../module-review-and-mastery-check.md). Project acceptance does not by itself grant module exit; theory, both labs, notes, formative remediation, fresh knowledge/practical tests and safety/evidence requirements still apply. Advance to the next module only after the complete module mastery gate and explicit instruction.
