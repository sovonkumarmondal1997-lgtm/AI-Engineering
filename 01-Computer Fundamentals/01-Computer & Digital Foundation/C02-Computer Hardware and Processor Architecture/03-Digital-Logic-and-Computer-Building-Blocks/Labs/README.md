# Laboratory Orientation — Digital Logic and Computer Building Blocks

**Version:** 1.0  
**Level:** Beginner — Stage 0  
**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C02-Computer Hardware and Processor Architecture/`  
**Module:** `03-Digital-Logic-and-Computer-Building-Blocks/`  
**File:** `Labs/README.md`

Read this guide before launching a simulator or constructing a circuit. Return to it before every new lab session. It defines the common environment, safety, testing and evidence rules for both laboratory exercises. It does not replace their detailed construction instructions or the assessed project specification.

## 1. Purpose and learning outcomes

A digital logic laboratory connects a mathematical prediction to the behavior of a circuit model. You will calculate what a circuit should do, build a model, supply known inputs, observe its outputs and investigate discrepancies. A correct answer on paper is essential preparation, but is not evidence that a circuit was constructed or tested.

By the end of this orientation, you should be able to:

- Distinguish guided construction, independent variation and an assessed project, and identify their correct learning order.
- Prepare an authorized, user-owned local sandbox and explain how to protect original evidence.
- Identify the simulator, exact installed version, relevant operating system and download provenance.
- Explain bit widths, port directions, control polarities and active clock edges before running a circuit.
- Separate supplied expected results, your own derived results and actual observations.
- Describe a repeatable test, preserve its evidence and troubleshoot a mismatch without hiding it.
- Explain what a functional digital simulator can and cannot establish.

The orientation gate is independent explanation and demonstration of the sandbox and tool details without exposing private identifiers. The lab gates additionally require actual circuit observations. Reading this file alone does not pass those gates.

## 2. Laboratory navigation and order

```text
Labs/
├── 01-simulate-an-adder-register-and-mini-datapath-guided-lab.md
├── 02-independent-practice-and-evidence.md
└── README.md
```

| Order | File | Purpose |
|---|---|---|
| Orientation | `Labs/README.md` (this file) | Environment, safety, common procedures and evidence requirements |
| 1 | [Guided laboratory](01-simulate-an-adder-register-and-mini-datapath-guided-lab.md) | Construct and test a four-bit adder, register and ADD/XOR mini-datapath with guidance |
| 2 | [Independent practice](02-independent-practice-and-evidence.md) | Transfer the design to three bits, test a counter and FSM, diagnose a deliberately introduced fault and reproduce results independently |
| Handoff | [Project orientation](../Projects/README.md) | Prepare the later assessed four-bit, four-operation implementation |

Also open the [module README](../README.md), [learning notes](../learning-notes.md) and [project acceptance criteria](../Projects/project-acceptance-criteria.md) before implementation. If a linked curriculum file is not yet authored, mark it pending; do not invent its instructions. The project criteria are read at entry to understand the eventual quality bar, not to replace the lab checkpoints.

```text
Prerequisite modules 00–02 and entry diagnostic
                      |
                      v
Theory 01–12 in numerical order, with applicable lesson checks
                      |
                      v
Guided lab: preflight -> adder -> register -> four-bit G_TOP -> verification
                      |
                      v
Independent lab: three-bit design + counter/FSM + fault/repair
                      |
                      v
Assessed project: four-bit ALU4 and accumulator
                      |
                      v
Fresh knowledge and practical assessments -> module exit
```

This is a study-flow diagram, not a circuit. Allow 3–5 focused hours for the guided lab; independent practice and the assessed project together have a planning estimate of 7–12 hours in the module roadmap. Remediation may take additional time. Do not advance simply because the estimated time has elapsed.

### 2.1 Three kinds of practical work

| Dimension | Guided laboratory | Independent laboratory | Assessed project |
|---|---|---|---|
| Intent | Learn a method by constructing and testing with instructions | Demonstrate transfer without step-by-step construction hints | Integrate and document a complete specified model |
| Width | Four bits in the mini-datapath | Three bits in the mini-datapath | Four bits |
| Operation selection | One-bit `MODE`: 0 ADD, 1 XOR | Same two-operation contract, independently wired | Two-bit `OP`: ADD, SUB, AND, XOR |
| Flags | Guided mini-datapath flags optional; ADD4 checks still required | Required adder carry/overflow checks; follow independent lab contract | All specified ALU4 flags mandatory |
| Verification | Prescribed vectors and non-edge observations | Prescribed and fresh vectors, counter/FSM tests and fault recovery | Full acceptance rubric P01–P12 |
| Assistance | Guidance allowed during rehearsal | Independent reasoning and construction required | Independent implementation and explanation required |

The guided circuit is not the final project. Reusing your own verified primitives is encouraged, but copying a complete guided datapath into the independent exercise without rederiving its connections defeats the independent gate. The project must satisfy its own contract and tests.

## 3. Prerequisites and readiness

First establish the actual completion evidence of `00-Stage-0-Overview/`, `01-Computer-Systems-and-Digital-Literacy/` and `02-Number-Systems-and-Digital-Data-Representation/`. Attempt the ten diagnostic items in the module README before viewing the answers. Record outcomes in Section 2 of `../learning-notes.md`. Each must reach 2 before its dependent work. A completed roadmap is not completion evidence.

Before the integrated guided lab, complete the corresponding theory gates. Earlier lesson-level simulations may be performed at their prescribed checkpoints, after reading this orientation and establishing the safe environment.

| Preparation | What you should be able to demonstrate | Owning topic(s) |
|---|---|---|
| Electrical abstraction | Distinguish a Boolean bit from a physical voltage and explain an ideal model's limits | 01–02 |
| Logic | Read truth tables, evaluate Boolean expressions, construct basic gates | 03–05 |
| Routing | Identify selectors, decoder outputs and encoder validity | 06 |
| Arithmetic | Calculate fixed-width sum, carry and signed overflow independently | 07–08 |
| Storage and timing | Explain load, hold, synchronous reset, rising/falling edges and stable-input assumptions | 09–10 |
| State and integration | Trace counters, FSM transitions, control priority and datapath feedback | 11–12 |

If you cannot explain a prerequisite, stop the dependent activity and revisit its owning lesson. Record the gap, a new practice input, and the result of the independent retry. Do not compensate for a failed prerequisite by averaging other scores.

## 4. Safe local laboratory environment

### 4.1 Required resources

- A computer with an authorized graphical desktop environment, a writable local working folder and permission to run the selected software.
- Paper, pencil, ordinary calculator if needed, and a local text editor for predictions and evidence logs.
- A graphical digital logic simulator, preferably Logisim-evolution, with basic gates, inputs, outputs/probes, splitters, multiplexers, constants, edge-triggered storage and reusable subcircuits.

No mandatory purchase, account, cloud service, GPU, FPGA, HDL programming, breadboard or electrical measuring equipment is needed. The laboratory is local after approved acquisition of the software and any required runtime. The learner does not need an external network connection during circuit experiments.

### 4.2 Selecting and preparing the simulator

Logisim-evolution is an educational digital logic circuit editor and simulator available for multiple desktop operating systems. Use a supported numbered release from the official project rather than a nightly build or an unofficial download. The exact release is not fixed by this curriculum: check its requirements for your operating system and processor architecture before downloading.

| Environment | What to check before obtaining the package |
|---|---|
| Windows | System type (x64 or ARM64), OS support and authorization for the matching official package |
| macOS | Apple silicon or Intel processor, OS support, official package and local security policy |
| Linux | Distribution, processor architecture and compatibility of the official package or Java runtime |
| Portable Java archive (JAR) | Compatible Java runtime for the selected release, graphical desktop and permission to launch it |

Recent official documentation specifies Java 21 or newer for its current Java archive; do not assume this applies to every past release. Official platform-specific packages identified as bundling a runtime do not require a separate Java installation. Check the particular release documentation for your chosen artifact. If using a JAR and the runtime is already authorized, the optional read-only command `java -version` can identify the available Java version. It does not install software or establish that the simulator actually works. Verify the application's own version separately.

Use the approved acquisition and installation procedure for your machine. If an installer needs administrative privileges, requires a security exception or is blocked by device policy, stop and obtain approved access or use an authorized alternative. Never disable security controls merely to complete a lab. No need to accept inbound network connections or install extra libraries for these exercises. If installation is not available, do not improvise with an untrusted web application or binary.

A different authorized graphical simulator is permitted only if you can demonstrate the same required functional contracts: independent input values, explicit widths and bit mapping, all necessary gates, selectors, reusable circuits, manual edge-triggered captures, stable output inspection, saving and reopening. Document interface differences. Nand2Tetris is optional background or later HDL practice, not a drop-in replacement for the graphical exercises. Do not add an HDL requirement to this module.

### 4.3 Safety and authorization boundaries

**Use simulation only.** All values and circuits in this module are hypothetical educational models. Do not apply their logic levels to real pins, probe an outlet or power supply, open powered equipment, wire physical components, attach an FPGA board, or attempt to reproduce an electrical fault. The tool's hardware integration and advanced export features are outside the required work.

Use only synthetic test vectors (made-up bit patterns). Do not upload private, customer or organizational data; do not include credentials, personal identifiers, usernames, home paths or notifications in screenshots. Do not open untrusted circuit documents or execute scripts distributed with them. Use built-in primitives only unless a later authorized lesson explicitly requires otherwise.

Stop immediately if work would violate access permissions, spending rules, electrical safety or data-handling rules. Record a sanitized blocker in `../learning-notes.md`. Neither a correct calculation nor a high score overrides a safety or evidence-integrity veto.

### 4.4 Prepare an isolated working copy

A **sandbox** here is a dedicated user-owned local folder for disposable learning work. A folder is not a security isolation technology; do not use it as protection for untrusted programs.

1. In your approved local area, create a dedicated workspace for this module, outside original instructional material. Choose a neutral alias such as `digital-logic-lab-work` for reporting.
2. Save a clean starting circuit. For each run, create a fresh working copy before editing. Use a new circuit revision when making corrections; do not overwrite an earlier source file or its logs.
3. Keep the circuit source, prediction sheet, observation log, diagrams/screenshots and correction notes together in the workspace. Names such as `guided-r01.circ`, `guided-r01-test-log.md` and `guided-r02.circ` are illustrative names for learner-created evidence, not additions to the curriculum project tree. Use the actual extension supported by your simulator.
4. Verify that you can save, close and reopen a working copy. Confirm that subcircuits and labels persist. Reinitialize state by the documented reset sequence; do not assume reopening preserves a prior runtime state.
5. Report only the sanitized relative alias and evidence filenames. Keep personal absolute paths private.

| Environment and run field | Learner entry (complete when checked) |
|---|---|
| Sandbox alias and permission status | — |
| Operating system/version and relevant processor architecture | — |
| Simulator name and exact installed version | — |
| Official download provenance (source ID, release tag, artifact name, date) | — |
| Runtime/installation requirements checked | — |
| Installation/launch approval or blocker | — |
| Circuit filename, revision and parent revision (if any) | — |
| Test date and run identifier | — |
| Clock control method, active edge and automatic-tick setting | — |
| Control polarities and native override settings | — |
| Widths and port-to-bit mappings | — |
| Save/reopen procedure and actual preflight evidence reference | — |
| Live simulation status | Pending |

Keep this information in the learning-notes environment record and repeat run-specific values in each detailed test record. Do not fill it with guessed tool details.

## 5. Common simulator components and conventions

The names below describe functional roles. Inspect the installed simulator's help and attributes for exact labels, pin positions and behavior. Screen layouts, defaults, keyboard shortcuts and menu names may differ between releases.

| Component | Purpose | What to inspect |
|---|---|---|
| Input pin | Supplies a selected bit or vector | Direction, width, current value, radix |
| Output pin/probe | Displays a signal | Direction if applicable, width and numeric representation |
| Wire | Connects ports | Joined endpoints, absence of competing drivers |
| AND/OR/NOT/XOR | Compute Boolean functions | Width, number of input ports, inversion settings |
| Constant | Provides a fixed vector | Width and exact value (e.g. four-bit `0000`) |
| Splitter/joiner | Maps individual bits or groups to/from a bus | Bit indices, mapping, combined width and branch widths |
| Multiplexer (MUX) | Selects a data input | Data width, selector width, D0/D1 order, enable polarity if present |
| D flip-flop (DFF) | Captures one bit at configured edge | Trigger, D/Q ports, asynchronous controls and enables |
| Register | Stores a multi-bit vector | Width, active edge, native override semantics |
| Subcircuit | Reuses a tested circuit with named ports | Port names, directions, widths and source revision |

A bit width is the number of bits carried by a signal. A four-bit bus such as `A[3:0]` holds bits A3 through A0. The rightmost bit in a written binary vector is bit 0 (least significant bit). Splitter branch position on screen need not match bit significance.

```text
A[3:0] = 1010
              bit index  ->  3  2  1  0
              bit value  ->  1  0  1  0

4-bit bus ---- [splitter] ---- A3 (1 bit)
                         +---- A2 (1 bit)
                         +---- A1 (1 bit)
                         +---- A0 (1 bit)
```

The four branch lines represent distinct bit routes, not shorted wires. This is a functional mapping illustration, not a claim about an installed tool's graphical orientation. Verify the actual mapping using different patterns, including the guided preflight values `1001` and `0010`. A splitter can also combine separate correctly mapped bits into a bus; this is wiring, not arithmetic addition.

### 5.1 Numeric and control conventions

- Binary is the primary representation. A single hexadecimal digit (0–F) may abbreviate exactly four bits. In the independent three-bit exercise use only values 0–7 with explicit three-bit width.
- `¬`, `∧`, `∨`, `⊕` denote NOT, AND, OR and XOR. `+` denotes arithmetic addition. Do not mix these meanings.
- `C` denotes carry (or no-borrow for subtraction under the later ALU4 contract); `Vflag` denotes signed overflow, not electrical voltage. `Z` and `N` denote zero and sign-bit flags when defined.
- `RST`, `WE`, `LOAD` and register enable `E` are active high in the module's logical interface. Check native simulator controls separately; a native clear pin is not automatically the module's synchronous reset.
- `CLK` is a one-bit clock, `Q` the stored value, `D` the register input, `X` the external operand and `R` the combinational result. Unknown observations must be labeled unknown; the operand name `X` is not an unknown marker.
- Only connect one intended driver to a signal. Fan-out from an output to multiple inputs is allowed. Never join independent output drivers to implement selection.

### 5.2 Clock and reset discipline

A combinational output follows the current valid input values after propagation settles. A clocked register retains its stored value until a defined capture event. In this module's register contract the capture event is a rising transition of `CLK` from 0 to 1. A falling transition from 1 to 0 does not capture. A high level alone does not mean another capture has occurred.

Disable automatic clock ticks for required tests. Prefer a manual one-bit input as `CLK`. Ensure logic propagation is enabled so combinational signals settle. If an approved tool instead uses a clock component and manual advancement, inspect actual clock levels before and after each action; a simulator tick is not necessarily a complete cycle or rising edge.

Initialize through an explicit rising edge with `RST=1`. Do not rely on the simulator's default power-on state. Configure the storage primitive for the positive edge; use the specified explicit MUX-based feedback and reset selection. Where native asynchronous clear/preset ports exist, tie them to the documented inactive levels and native enable to the active level if present. Do not guess these levels from icon orientation. Native async controls must not override the module's synchronous behavior.

```text
Event:       setup     capture   change IN     lower CLK
CLK:            0   ->    1          1      ->     0
Stored Q:      old       new        new           new
```

This is an illustrative sequence under stable, valid input conditions and the specified rising-edge contract. It is not a measured timing waveform. Set controls while clock is low, wait for settled values, record the pre-edge sample, advance the edge, then wait and record the post-edge sample. Deliberate non-edge tests may change inputs while high or low to demonstrate hold; restore the prescribed inputs before subsequent captures. A functional simulator cannot establish physical setup/hold margins, metastability rates or maximum hardware frequency.

## 6. Preflight before construction

This is an orientation checklist. The guided laboratory contains the actual detailed exercises and required observations. Do not mark any row passed until performing it yourself.

| Check | Required demonstration | Evidence/status |
|---|---|---|
| Workspace | Fresh working copy in authorized sandbox; earlier evidence intact | — / Pending |
| Launch | Correct simulator version, accessible component library and help | — / Pending |
| One-bit signal | Toggle a one-bit input, inspect both values at an output | — / Pending |
| Basic logic | NOT and AND behave as predicted for tested inputs | — / Pending |
| Bus mapping | Split and rejoin four bits, confirm bit-index order with distinct vectors | — / Pending |
| Manual clock | Automatic ticks disabled; identify actual rising and falling events | — / Pending |
| Storage | Configured DFF captures on intended edge; unused controls correctly set | — / Pending |
| Save/reopen | Editable source saved, reopened and representative case reproduced | — / Pending |

To use the simulator, start a new circuit document, place the required components using the library and drawing tools, set their properties, connect named ports, then use the input-interaction tool (often called the Poke tool) to set input values. Inspect numeric outputs rather than relying on wire colors. Use built-in help to find equivalent commands in your version. If a circuit is unknown or inconsistent, inspect its widths, input settings, connections and clock before integrating anything larger.

## 7. Test-first circuit engineering workflow

```text
Contract -> Independent prediction -> Construct -> Run -> Compare
                                                            |
                                            +---------------+---------------+
                                            |                               |
                                         mismatch                          match
                                            |                               |
                                  preserve failure / repair          preserve evidence
                                            |                               |
                                  rerun / compare again               review / reuse
```

The diagram describes a procedure, not electrical connections.

1. **Specify:** declare every input and output, its direction, width and meaning. Identify whether the circuit is combinational or clocked, the active edge, allowed controls, reset semantics and initial state requirements.
2. **Predict:** derive expected results by Boolean reasoning, fixed-width arithmetic or a state trace. Make your prediction before looking at the simulator output or supplied key.
3. **Construct:** implement the smallest building block first. Label its ports and internal signals; preserve a saved revision. Do not substitute a built-in adder for the required gate-built HA/FA/ADD4 implementation. A separate built-in reference may be used where allowed.
4. **Run:** apply one specified vector or clock event at a time, set all relevant pins, wait until the output settles and record actual values. Note unknown or error states rather than replacing them with zero.
5. **Compare:** use the specified contract. If expected and observed agree, record the matching values and evidence. If they disagree, preserve the failure and investigate; a wrong prediction may also be the cause.
6. **Repair and regress:** change one suspected cause at a time in a new revision. Repeat the failed vector and related previously passing tests (regression tests). Document both the earlier and the corrected state.
7. **Reuse:** integrate only validated building blocks; check new connections and system-level behavior independently. Save, reopen, reset if necessary and reproduce a representative case.

### 7.1 Worked orientation example: expectation versus observation

Consider a half adder with one-bit inputs A and B. It has a one-bit sum S and carry C. From the contract, `S=A⊕B` and `C=A∧B`. For input `A=1, B=1`, ordinary binary addition gives `10` (decimal 2): S is the low bit 0 and C is the high bit 1. This also satisfies `A+B=S+2C`, since `1+1=0+2×1`.

| A | B | Expected S | Expected C | Observed S | Observed C | Status |
|---|---|---|---|---|---|---|
| 0 | 0 | 0 | 0 | — | — | Pending |
| 0 | 1 | 1 | 0 | — | — | Pending |
| 1 | 0 | 1 | 0 | — | — | Pending |
| 1 | 1 | 0 | 1 | — | — | Pending |

The table contains supplied theoretical expectations only. Redo the arithmetic independently, then fill the observation columns after actual simulation. A screenshot of one row does not prove the other three rows were tested. This is a small illustration of the workflow, not a substitute for the guided lab's HA and FA acceptance tests.

### 7.2 Capturing pre-edge and post-edge signals

The accumulator stores Q but its ALU continuously computes a combinational result R from Q, X and the operation selection. In the guided variant, `MODE=0` selects addition; `MODE=1` selects bitwise XOR. The control priority at a rising edge is the same as the module's datapath contract.

| RST | WE | LOAD | Value captured on rising edge |
|---|---|---|---|
| 1 | any | any | All-zero vector of the circuit width |
| 0 | 0 | any | Existing Q |
| 0 | 1 | 1 | X |
| 0 | 1 | 0 | R |

Here `any` means either valid Boolean value, not an unknown electrical signal. No falling-edge writes. A reset signal asserted without a rising edge does not change stored Q in this design. R may still change even when Q holds or the direct-load path is selected.

For example, assume an already initialized four-bit guided accumulator, `Q=0011`, `X=0101`, `MODE=0`, `RST=0`, `WE=1`, `LOAD=0`. The pre-edge sum is `1000` because 3+5=8. After a rising edge Q becomes `1000`. If X and MODE remain unchanged, R then recomputes as `1101` (8+5=13). The new combinational result is not a second capture. These are predictions under the declared functional contract, not observations. Record pre-edge R separately from post-edge Q and any recomputed R.

## 8. Laboratory deliverables and completion requirements

Read the detailed lab file before running each activity. This section is a navigation and acceptance summary; it does not replace the original test tables or reduce their coverage.

### 8.1 Guided laboratory: four-bit variant G

| Block | Required work and checkpoint |
|---|---|
| Preflight | One-bit and basic gate checks, split/join mapping, manual clock and DFF checks |
| `HA` and `FA` | Gate-level half adder and full adder, all 4 and 8 input rows respectively |
| `ADD4` | Four FA stages, carries from bit 0 toward bit 3, all eight A01–A08 cases including Cin=1; trace at least one carry chain |
| `REG4` | Initialization, two loads, high-phase change, falling-edge hold, disabled rising-edge hold, synchronous reset and reset dominance |
| `G_ALU`, `G_TOP` | ADD/XOR selection, direct load, write enable, reset priority; all G01–G08 trace rows and prescribed non-edge tests |
| Verification | Saved editable circuit, labeled design evidence, predicted/observed results, reopen and reproduce at least one representative case |

The guided ALU has one-bit `MODE`; do not silently replace it with the project's two-bit `OP`. Flags are optional for G_ALU, but the ADD4 test contract requires carry and overflow. The four-bit adder reports the low four sum bits, final carry `c4`, and uses `c3 ⊕ c4` for signed overflow (where `c3` enters the sign bit and `c4` leaves it).

All prescribed live results must match the applicable expected results, except that an unknown pre-reset state is not an arithmetic comparison case. Explain why R can change while Q holds. Guidance and a score of 1 are acceptable during this rehearsal, not as final independent mastery. Record unresolved cases as pending or failed, not passed.

### 8.2 Independent laboratory: three-bit variant

Admission requires completing the guided lab and lessons 01–12. Begin in a separate fresh working copy. Reuse your own verified FA primitive if appropriate, but derive the three-bit wiring, widths, controls and predicted outcomes yourself.

| Block | Required work and checkpoint |
|---|---|
| Three-bit ripple adder | Five input pairs including carry and signed overflow; include Cin=1; derive overflow from carries into/out of bit 2 |
| Three-bit register | Load, hold, high-phase input changes and synchronous reset priority |
| Three-bit ADD/XOR accumulator | D01–D08 plus two independently chosen and derived additional inputs; record matching actual results |
| Two-bit counter | Reset, count 00→01→10→11→00, hold at a nonzero value, reset priority with enable high |
| FSM from lesson 11 | Full Moore output/next-state combination table on combinational logic; at least one sequential path; self-loops/advances, irrelevant inputs, unused-state recovery and reset |
| Deliberate fault | Predict an exposing vector, inject a functional fault in a disposable copy, observe and localize mismatch, repair and capture regression results |
| Reproduction | Reopen saved circuit, reproduce representative case; explain the method without oral prompts |

Three-bit unsigned range is 0–7; the three-bit two's-complement signed range is −4 to 3. Do not apply four-bit expected results to three-bit arithmetic. The FSM is the particular lesson 11 machine, not an arbitrary substitute. If direct illegal-state injection is unavailable, test the applicable combinational block and record that limitation as specified in the independent lab; do not force state during normal operation.

All prescribed and self-generated test results must be independently reasoned and observed as correct, with fault-detection, repair, regression and reproduction evidence. Each independent criterion reaches 2. Missing live access prevents passing the live gate.

### 8.3 Handoff to the assessed project

Only after guided and independent requirements are satisfied, follow the [project specification](../Projects/01-simulate-an-adder-register-and-mini-datapath.md) and [acceptance criteria](../Projects/project-acceptance-criteria.md). The final project expands the datapath to a four-bit ALU with ADD, SUB, AND and XOR, mandatory status flags and independent verification. Project P01–P12 require each criterion to reach 2 (24/24), both vetoes clear, and all mandatory tests correct. Do not claim project acceptance based on the lab circuit alone.

## 9. Evidence collection and reproducibility

Evidence must permit a reviewer (including your future self) to understand the contract, repeat the inputs and reproduce the actual result. Use the detailed test-entry templates in Section 7 of `../learning-notes.md`. E02 indexes guided lab evidence and E03 independent lab evidence; retain the actual A, G and D test IDs from the corresponding files. These indexes are not observations.

| Artifact | What to preserve |
|---|---|
| Editable circuit source | Exact version, revision, named subcircuits, correct ports and connections |
| Interface/diagram | Original labeled drawing or actual circuit export; signal widths, polarity, direction and clock/reset semantics |
| Prediction sheet | Supplied reference values separated from your own derivation; assumptions and intermediate calculations |
| Observation log | Input/test IDs, clock events, actual outputs, unknowns, date and revision; pass/fail/pending |
| Screenshots or exports | Legible labels and relevant settings; sanitized and linked to case IDs; supplemental, not sole proof |
| Fault/remediation note | Original discrepancy, cause hypothesis, diagnostic test, changes, corrected revision and actual regression results |
| Reproduction record | Reopen procedure, explicit initialization, representative test, result and evidence path |

The supplied diagrams illustrate contracts; they are not screenshots or learner evidence. Do not copy an answer table into an observation column. Report a missing observation as pending, an unknown as unknown, and a nonapplicable field as N/A with a reason. A test that was executed but mismatched is failed, not pending. An unknown during a defined-output test requires investigation; it must not be silently accepted as zero.

### 9.1 Reusable combinational test record

Record the run ID, date, simulator version, OS, circuit revision, signal widths and mapping first. Then create one row for each required case. Include carry and overflow where the contract requires them.

| Case ID | Inputs and width | Supplied expected | Independently derived (reason/reference) | Observed | Evidence reference | Status |
|---|---|---|---|---|---|---|
| — | — | — | — | — | — | Pending |

For addition, retain carry-in and relevant internal carries in the log. Use `C` and `Vflag` as separate columns or label them distinctly within each result field. A single numerical result can conceal wrong carry or overflow flags. If the circuit uses hex display, record the declared width and corresponding bit vector when necessary.

### 9.2 Reusable sequential test record

Declare the active edge and initial/reset procedure. Record all controls for every case even when a control is irrelevant to capture. For non-edge checks record the actual event, not a fictional rising edge. Use separate pre-edge R and post-edge Q fields.

| Case ID | Clock before→after/event | X, MODE, RST, WE, LOAD | Q before | Expected R before | Observed R before | Expected Q after | Observed Q after | Evidence/status |
|---|---|---|---|---|---|---|---|---|
| — | — | — | — | — | — | — | — | — / Pending |

Add a field for supplied expectations and your own derivation in the linked prediction sheet. Record recomputed R after the event when needed; do not compare it to the pre-edge result. For the register-only checks record IN/E/RST/CLK rather than accumulator controls. For the later ALU4 project replace MODE with OP and include pre-edge flags as its contract specifies.

For the independent counter/FSM, record the state encoding, current state, input(s), clock event, expected and observed next state, and applicable current and subsequent outputs. For a Moore FSM the output is a function of state; specify the sampled state rather than confusing current output with the output after a transition.

### 9.3 Evidence integrity and versioning

- **Supplied expected:** reference value in the lesson or lab; not a run.
- **Independently derived:** your own prediction from the contract before observing the result; not a run.
- **Observed:** a real simulator output from your own executed test, with context.
- **Verified:** actual observation matches a justified expectation under the stated model; not physical hardware certification.

Use fresh revision identifiers after edits. Retain failed rows and old circuit sources; do not erase a mistake after correcting it. Link revised tests to the earlier failed case. A deliberate fault must be labeled injected, not a spontaneous incident or an actual hardware failure. In the guided lab, if no unexpected discrepancy occurred, state that only after running the tests; do not invent one. In the independent lab, the deliberate fault exercise remains required even if the correct design worked on the first attempt.

## 10. Troubleshooting and remediation

When a case fails, first preserve the inputs, result and circuit revision. Recheck the expected calculation independently. Identify the first incorrect internal signal by following the functional path, not by changing many settings at once. Use one hypothesis and one targeted change at a time, then rerun the exposing case and related previously passing cases.

| Symptom | Possible cause (hypothesis, not diagnosis) | Diagnostic action |
|---|---|---|
| Wrong bus value | Width mismatch or reversed bit mapping | Inspect each bit index and port width; test distinct patterns |
| Unknown/error output | Unset input, disconnected wire, competing drivers or disabled propagation | Inspect input values, connections, directions and simulation state |
| Wrong sum/carry | Reversed or disconnected carry chain, omitted Cin | Trace HA/FA internal signals and carry progression from bit 0 |
| Carry mistaken for overflow | Unsigned and signed meanings mixed | Compare c3/c4 for four bits or carries into/out of bit 2 for three bits; recalculate signed result |
| Wrong selected value | MUX D0/D1 swapped, selector or enable incorrect | Use unequal candidate data values; inspect actual port mapping and documented enable level |
| Register captures on wrong edge | Trigger configured incorrectly or uncontrolled clock | Inspect trigger and actual clock transitions; disable automatic ticks |
| Register changes on reset without edge | Native asynchronous clear overrides explicit reset path | Inspect native override settings and synchronous MUX path |
| Hold fails | WE/E selection or feedback incorrect | Observe Q, data candidate and selected input while enable is inactive |
| Result appears wrong after capture | Comparing recomputed R with pre-edge expectation | Record Q and R before edge and Q and R after settling separately |
| Feedback does not settle | Unintended combinational loop | Verify feedback passes through configured storage as specified |

For the required independent fault exercise, choose an allowed functional fault such as reversed LOAD MUX input order in a disposable copy. Predict a discriminating test with unequal X and R and controls that exercise the path. Record the actual mismatch, repair the connection, then rerun the failed case and affected regressions. Never modify real hardware to imitate this exercise.

| Discrepancy ID / case | Earlier revision and actual mismatch | Hypothesis / targeted test | Corrected revision | Actual regression result / evidence | Next action |
|---|---|---|---|---|---|
| — | — | — | — | — | Pending |

Transfer unresolved items and correction evidence to the remediation register in `../learning-notes.md`. If an issue concerns tool availability or permissions rather than logic, record the blocker rather than weakening the acceptance standard.

## 11. Paper-only fallback and model limitations

If the approved simulator is unavailable, complete the paper predictions, truth tables, arithmetic, interface sketches and state traces. Use them to prepare for a future authorized run. Record precisely which checks were performed on paper and which live tests are blocked. Do not present paper results as observations, and do not score mandatory live work as passed or N/A merely because the tool was unavailable.

This lab uses functional digital simulation. It can demonstrate the specified logical relationships and idealized state transitions under declared conditions. It does not measure voltage, current, energy, analog threshold margins, physical propagation delays, maximum safe clock frequency, metastability probability or electrical reliability. A simulated transient or unknown is a model observation, not a measurement of actual electrical behavior. Functional model clocks and simulator execution speed do not establish real hardware timing. Do not claim CPU implementation, hardware sign-off or production readiness from these circuits.

The transferable engineering principles are test-first development, explicit interfaces, decomposition, independent verification, reproducibility and transparent error handling. Later CPU organization explains how datapaths connect to instructions. Later system and accelerator modules add hardware architecture and performance concepts. No detailed instruction decoding, processor pipeline, physical timing analysis, HDL or FPGA implementation is required here.

## 12. Authorized documentation navigation

The roadmap explicitly identifies R10–R12 for tool setup and operation. Consult these authoritative project resources when selecting a release and checking your installed help. Record the source ID, exact section, access date and selected version in your learning notes; do not assume that all historical releases share the same menus or pin defaults.

| Source ID | Resource | Use |
|---|---|---|
| R10 | [Logisim-evolution official repository](https://github.com/logisim-evolution/logisim-evolution) | Tool identity, platform support and installation guidance |
| R11 | [Official releases](https://github.com/logisim-evolution/logisim-evolution/releases) | Choose compatible numbered release and artifact; check requirements |
| R12 | [Official documentation index](https://github.com/logisim-evolution/logisim-evolution/blob/main/docs/docs.md) | Known model limitations and documentation navigation; use installed help for exact component settings |

For the mathematical and logic foundations refer to the lesson files and the module roadmap's source register. Do not follow additional hardware or HDL exercises from external resources as mandatory work in this module.

## 13. Orientation mastery and start checklist

Use the module's 0/1/2 scale: 0 = cannot yet perform or explain; 1 = can perform with guidance; 2 = can independently perform correctly and explain. Pending is a status, not a score. Do not average away an unmet competency. Keep the safety and evidence-integrity vetoes separate.

Before the integrated lab, independently demonstrate:

- [ ] I can locate both laboratory files, the learning notes, project specification and acceptance criteria, and explain their distinct purposes and order.
- [ ] I can reproduce the authorized sandbox location privately, identify it by a sanitized alias in records, save a working copy and protect earlier evidence.
- [ ] I can identify the exact simulator version, OS, official download provenance, relevant requirements and any access blocker without exposing personal identifiers.
- [ ] I can explain the required functional component settings, bit width, active clock edge and control polarities, and check the installed help rather than guessing defaults.
- [ ] I can distinguish supplied expected, independently derived and observed values, with an example of how to record them.
- [ ] I can explain why the guided four-bit design, independent three-bit work and assessed four-bit project are different deliverables.
- [ ] I can describe the safety limits, paper-only fallback and conditions for passing live gates.
- [ ] I can identify the applicable theory gates, preflight checks, required artifacts and reproduction procedure.

| Orientation record | Learner entry |
|---|---|
| Date and evidence reference | — |
| Guided/independent/project distinction (0/1/2) | Pending |
| Sandbox and tool details reproduction (0/1/2) | Pending |
| Remaining prerequisites or tool blockers | — |
| Safety veto cleared? | Pending |
| Evidence-integrity veto cleared? | Pending |
| Orientation decision / next action | Pending |

Orientation mastery requires independent demonstration of the distinctions and reproduction of the sandbox/tool details (score 2), plus compliance with safety and evidence integrity. Readiness for actual integrated construction additionally requires the preceding theory gates and functional preflight. If access is blocked, proceed only with authorized paper preparation and keep the live gate pending.

Next, follow the prescribed study order in the [module README](../README.md). Read the project acceptance criteria at entry; complete theory before the integrated guided laboratory. Open [01-simulate-an-adder-register-and-mini-datapath-guided-lab.md](01-simulate-an-adder-register-and-mini-datapath-guided-lab.md) when ready, then complete independent practice before attempting the assessed project.
