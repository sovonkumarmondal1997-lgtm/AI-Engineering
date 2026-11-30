# Digital Logic and Computer Building Blocks

**Module:** `03-Digital-Logic-and-Computer-Building-Blocks/`  
**Level:** Beginner — Stage 0  
**Document:** Module-root `README.md` | Version 1.0  
**Purpose:** Navigation, readiness, learning sequence and completion requirements.

## 1. Where you are in the curriculum

| Level | Original identifier |
|---|---|
| Discipline | `01-Computer Fundamentals/` |
| Stage | `01-Computer & Digital Foundation/` |
| Category | `C02-Computer Hardware and Processor Architecture/` |
| Module | `03-Digital-Logic-and-Computer-Building-Blocks/` |

In module 01 you learned what the components of a computer do. In module 02 you learned how bits represent values and how fixed-width arithmetic works. Here you will discover how physical signals can represent bits, how logic circuits transform them, how storage circuits remember state, and how control signals coordinate computation.

A digital logic circuit represents information using discrete logical states. The underlying electrical behavior is physical and continuous; the digital model deliberately abstracts away details that are unnecessary for reasoning about a specified logical function. A logic gate computes a small Boolean function. Connecting gates produces more complex circuits, such as adders. Storage elements preserve state, and a datapath combines computation, routing and storage.

This module is the bridge to `04-CPU-Organization-and-Instruction-Execution/`. You will build a manually controlled educational accumulator, not an instruction-executing CPU.

## 2. What you will be able to do

After completing the module, independently:

1. Explain how voltage ranges represent digital states, distinguish voltage and current, and recognize indeterminate input levels.
2. Trace conceptual complementary MOS (CMOS) inverter and NAND switch networks.
3. Construct truth tables, interpret Boolean expressions and combine AND, OR, NOT, XOR, NAND and NOR gates.
4. Distinguish combinational behavior from sequential behavior with stored state.
5. Build and test multiplexers, decoders and encoders, including invalid encoder inputs.
6. Derive half adders, full adders and ripple-carry arithmetic; distinguish fixed-width result, carry and signed overflow.
7. Construct an arithmetic logic unit (ALU) with defined operations and status flags.
8. Explain latches, edge-triggered flip-flops and registers, including hold, load and reset.
9. Reason about clocks, propagation delay, setup/hold constraints and synchronization at an introductory level.
10. Trace a counter and finite-state machine (FSM), separating current state, inputs, outputs and next state.
11. Build and verify a four-bit datapath with explicit control signals and reusable subcircuits.
12. Produce reproducible evidence, diagnose mismatches and independently verify circuit behavior.

## 3. Prerequisites and readiness check

Review the following modules and their actual completion evidence:

| Previous module | Required knowledge or skill |
|---|---|
| `00-Stage-0-Overview/` | Safe workspace, learning method, evidence integrity and mastery rubric |
| `01-Computer-Systems-and-Digital-Literacy/` | CPU, RAM, hardware/software distinction and abstraction |
| `02-Number-Systems-and-Digital-Data-Representation/` | Binary and hexadecimal conversion, bit width, signed/unsigned ranges, two's complement, carry and overflow |

A roadmap or downloaded lesson is not proof of learning. No programming, calculus, electronics fabrication, FPGA board or paid cloud resources are required.

### 3.1 Entry diagnostic

Attempt these without looking at the key. Write your reasoning and demonstrate the workspace and evidence procedures.

1. Convert binary `1011` to decimal.
2. Convert decimal 13 to four-bit binary.
3. Convert hexadecimal `0xA` to four-bit binary.
4. How many patterns are possible with four bits? What is the unsigned range?
5. Interpret `1101` as four-bit two's complement.
6. Add `1111 + 0001` at four-bit width. Record carry separately.
7. Add `0111 + 0001` at four-bit width. Identify carry and signed overflow separately.
8. Explain the different roles of CPU and RAM.
9. Identify an authorized disposable local workspace and demonstrate saving a copy without overwriting evidence.
10. Distinguish a supplied expected output from an output personally observed during a run.

<details>
<summary>Answer key — open only after attempting</summary>

| Item | Expected answer or demonstration |
|---|---|
| 1 | 8 + 0 + 2 + 1 = 11 |
| 2 | `1101` = 8 + 4 + 0 + 1 |
| 3 | `1010` = 8 + 0 + 2 + 0 |
| 4 | 2⁴ = 16 patterns; unsigned range 0–15 |
| 5 | Unsigned value 13; signed value 13 − 16 = −3 |
| 6 | Exact unsigned sum 16; stored result `0000`, carry 1 |
| 7 | Stored result `1000`, carry 0, signed overflow 1 because +7 + 1 exceeds +7 |
| 8 | CPU executes operations; RAM holds working data and instructions for use by the system |
| 9 | Demonstrate a user-owned approved workspace and a separate saved revision; do not overwrite the original |
| 10 | Expected = prediction or supplied reference; observed = actual result recorded from a run |

</details>

Each item must reach score 2 before its dependent work. Review module 02 topics 01–03 and 05–07 for arithmetic gaps, and module 00 for safety or evidence gaps. Reattempt with fresh values, not memorized answers.

## 4. Scope and learning depth

Use the following labels throughout the module:

| Label | Meaning |
|---|---|
| M — Master | Independently calculate, explain and apply now |
| I — Introductory | Recognize and explain intuitively |
| D — Deferred | Revisit in the owning later module or specialist study |

The required depth is small functional digital circuits, not semiconductor physics or production hardware design. Learn CMOS through idealized switch reasoning; learn clocks and synchronization through conceptual and simplified timing models. Defer transistor sizing, fabrication, VLSI layout, detailed signal integrity, physical timing closure, advanced clock-domain crossing, hardware description languages (HDL), and processor microarchitecture. Floating-point hardware is also outside this module.

## 5. Original module project tree

The directory tree below is the navigation contract. The filenames describe intended learning resources; a listed path alone does not establish that a lesson has been authored or completed.

```text
03-Digital-Logic-and-Computer-Building-Blocks/
├── 01-electric-signals-voltage-and-digital-states.md
├── 02-transistors-as-switches-and-cmos-intuition.md
├── 03-boolean-algebra-and-truth-tables.md
├── 04-and-or-not-xor-nand-and-nor-gates.md
├── 05-combinational-versus-sequential-logic.md
├── 06-multiplexers-decoders-and-encoders.md
├── 07-half-adders-full-adders-and-binary-arithmetic.md
├── 08-arithmetic-logic-unit-from-gates.md
├── 09-latches-flip-flops-and-registers.md
├── 10-clocks-clock-edges-and-synchronization.md
├── 11-counters-and-finite-state-machines.md
├── 12-datapaths-and-control-signals.md
├── Labs/
│   ├── 01-simulate-an-adder-register-and-mini-datapath-guided-lab.md
│   ├── 02-independent-practice-and-evidence.md
│   └── README.md
├── Projects/
│   ├── 01-simulate-an-adder-register-and-mini-datapath.md
│   ├── README.md
│   └── project-acceptance-criteria.md
├── README.md
├── learning-notes.md
├── module-review-and-mastery-check.md
└── practice-questions.md
```

## 6. How to study the module

### 6.1 Before topic 01

Read this README, then open `learning-notes.md`, `Labs/README.md` and `Projects/project-acceptance-criteria.md` for orientation. Consult `Projects/README.md` when preparing the assessed project. Read all applicable acceptance rules before construction. Start the notes immediately and maintain them throughout the module.

### 6.2 Theory files in required numerical order

| Topic file | What you study | Main evidence and prerequisite |
|---|---|---|
| `01-electric-signals-voltage-and-digital-states.md` | Physical signals, logic ranges, noise margins | Classifications and margin calculations; module 02 bits |
| `02-transistors-as-switches-and-cmos-intuition.md` | MOSFET switch abstraction and CMOS inverter/NAND | Switch diagrams and stable cases; topic 01 |
| `03-boolean-algebra-and-truth-tables.md` | Boolean operators, identities, equivalence and expressions | Fresh truth tables and derivations; topics 01–02 |
| `04-and-or-not-xor-nand-and-nor-gates.md` | Six gate functions and universal NAND/NOR constructions | Primitive and composed gate tests; topic 03 |
| `05-combinational-versus-sequential-logic.md` | Present inputs versus stored state | Classification and state traces; topic 04 |
| `06-multiplexers-decoders-and-encoders.md` | Routing, selection, one-hot encoding and validity | MUX, decoder and valid/invalid encoder tests; topics 03–05 |
| `07-half-adders-full-adders-and-binary-arithmetic.md` | Sum, carry, ripple addition and signed overflow | HA/FA and adder verification; topics 03–06 and module 02 |
| `08-arithmetic-logic-unit-from-gates.md` | Arithmetic and bitwise paths, selection and flags | ALU4 result/flag vectors; topics 06–07 |
| `09-latches-flip-flops-and-registers.md` | Storage, level versus edge behavior, hold/load/reset | Latch/DFF/register traces; topics 04–05 and 06 |
| `10-clocks-clock-edges-and-synchronization.md` | Clock period, frequency, setup/hold and synchronization | Timing calculations and edge traces; topic 09 |
| `11-counters-and-finite-state-machines.md` | State transitions, enabled counter and request FSM | Counter wrap and state/input/output tests; topics 05, 07, 09–10 |
| `12-datapaths-and-control-signals.md` | ALU, routing, register and manual control integration | Priority table, diagram, pre/post-edge reasoning; topics 06–11 |

Dependency overview (arrows show preparation, not electrical wires):

```text
00 orientation → 01 computer literacy → 02 bit representation
                              |
                 01 signals → 02 transistor intuition
                              |
                 03 Boolean reasoning → 04 basic gates
                              |
                    05 circuit/state distinction
                        /                    \
        06 routing → 07 adders → 08 ALU    09 storage → 10 clocks
                        \                    |           /
                         +------------- 11 counter/FSM -+
                                         |
                               12 datapath/control
                                         |
            Guided simulation → independent work → assessed project
                                         |
                        Fresh knowledge and practical gates
                                         |
                                 04 CPU organization
```

Read topics numerically even where the conceptual dependencies branch. The topic numbers inside this diagram refer to the local lesson numbers after the initial prerequisite modules.

### 6.3 Labs, project and assessment navigation

| Relative path | When and why to use it |
|---|---|
| `README.md` | First: orientation, scope, diagnostic and navigation |
| `learning-notes.md` | Start before lessons; record reasoning, tests and corrections continuously |
| `Labs/README.md` | Read before constructing circuits; lab safety, evidence and setup |
| `Projects/project-acceptance-criteria.md` | Read at entry; use as a test-first checklist and again at final review |
| `Labs/01-simulate-an-adder-register-and-mini-datapath-guided-lab.md` | After theory gates: guided construction of HA, FA, ADD4, REG4 and ADD/XOR mini-datapath |
| `Labs/02-independent-practice-and-evidence.md` | After guided lab: three-bit variation, counter/FSM, fault injection and regression |
| `Projects/README.md` | Before the assessed project: scope, interfaces, dependencies and submission |
| `Projects/01-simulate-an-adder-register-and-mini-datapath.md` | After independent practice: implement and verify four-operation four-bit accumulator |
| `practice-questions.md` | After corresponding lessons and before the final gate: formative questions and remediation |
| `module-review-and-mastery-check.md` | Last: fresh knowledge/practical assessment and module exit |

The formative practice file may be used throughout theory study; it is not a replacement for the fresh final assessment.

### 6.4 Suggested study blocks

| Block | Activity | Focused hours |
|---|---|---:|
| A | Readiness, environment, topics 01–02 | 3–5 |
| B | Topics 03–05 | 5–7 |
| C | Topics 06–08 | 6–9 |
| D | Topics 09–10 | 4–6 |
| E | Topics 11–12 | 5–7 |
| F | Guided lab | 3–5 |
| G | Independent practice and assessed project | 7–12 |
| H | Practice, fresh mastery assessment and remediation | 3–5 |
| **Total** | **Planning estimate, not a deadline** | **36–56** |

Allow additional time for remediation. Advance by demonstrated mastery rather than elapsed hours.

For each lesson: prerequisite recall → concept → mechanism → worked example → manual calculation or reasoning → simulation where applicable → independent variation → evidence → mastery. Attempt exercises before reading answers.

## 7. Tools and safe working environment

Required resources: paper, pencil, ordinary calculator, a local text editor and access to an authorized graphical digital logic simulator.

**Recommended simulator:** Logisim-evolution, an open-source educational digital circuit design and simulation tool. Its official project provides packages for Windows, macOS and Linux, and a Java-based portable option. Consult the official release requirements for your operating system and processor architecture. At the time of preparation, the main project's requirements specify Java 21 or later; applicable packaged distributions include a runtime. Confirm the requirements for the release you actually select rather than assuming every version is identical. Obtain approval before installing anything on a managed machine. Record the tool version and source.

An authorized graphical equivalent is acceptable only if it can implement and verify the same interfaces, widths, gates, multiplexers, reusable circuits, edge-triggered storage and manual clock events. The Nand2Tetris HDL route is optional further study, not a required graphical substitute.

### Safe boundaries

- Use synthetic bit patterns and a user-owned local sandbox. Never use personal, customer or confidential data.
- Obtain software from authorized official distribution channels. Do not bypass device restrictions or grant unnecessary privileges.
- Do not probe electrical outlets, power supplies, exposed boards or live circuits. No physical experiments, soldering or FPGA boards.
- No mandatory payment, external account, cloud resource or remote service.
- Do not open untrusted circuit projects or run bundled scripts from strangers.
- Work on fresh copies. Preserve original evidence and identify corrected revisions.
- During clocked exercises, use a controlled manual rising edge, with automatic ticks disabled. Confirm the configured trigger, active levels and unused port behavior against your installed component help.
- If simulator access is blocked, complete paper reasoning and record live simulation as pending. Paper work cannot satisfy the live practical gates.

Before any lab, demonstrate that you can toggle a one-bit input, read an output, save and reopen a circuit, and locate component properties. Complete the formal bus and clock preflight in the guided lab before using wider or sequential circuits.

## 8. Shared notation and model assumptions

| Notation | Meaning |
|---|---|
| `0`, `1` | Abstract Boolean values, not fixed voltages |
| `A[3:0]`, `A0` | Four-bit bus and its least significant bit |
| MSB / LSB | Most / least significant bit; vectors written MSB left |
| `¬A`, `A ∧ B`, `A ∨ B`, `A ⊕ B` | NOT, AND, inclusive OR, XOR |
| `+` | Arithmetic addition, not Boolean OR in this module |
| `2^n`, `mod 16` | Two raised to n; remainder after division by 16 |
| `Q`, `Q_next` | Current state, next state after active edge for clocked examples |
| `C`, `Vflag`, `Z`, `N` | Defined carry/no-borrow, signed overflow, zero and sign-bit flags |
| `X` | Operand when named X; unknown/unresolved when explicitly used as an observation |

Assume positive logic unless a lesson states otherwise. Functional circuit diagrams show connections and information flow, not standardized electrical schematics or transistor layouts. Timing drawings are idealized unless numeric times are stated. Do not infer electrical measurements from simulator wire colors. Never replace unknown values with zero merely to make a test pass.

## 9. Practical progression and project contract

You will progress through three distinct practical activities.

| Activity | Required outcome |
|---|---|
| Guided lab | Build reusable half adder (HA), full adder (FA), four-bit adder (ADD4), four-bit register (REG4) and guided ADD/XOR accumulator. Follow the provided trace and record actual values. |
| Independent practice | Transfer to a three-bit design, derive fresh expected results, verify the counter and FSM, and detect and repair one deliberately injected functional fault in a disposable copy. |
| Assessed project | Four-bit configurable accumulator with gate-built arithmetic and four ALU operations; independently derive, observe, document and reproduce required tests. |

The assessed ALU4 contract uses `OP=00` ADD, `01` SUB, `10` AND, `11` XOR. Arithmetic returns a four-bit result, with carry for ADD and no-borrow for SUB; `Vflag` indicates signed overflow. Logic modes mask C and Vflag to zero. Z and N describe the selected result. These are educational conventions, not universal CPU flags.

The accumulator uses external operand X, result R and stored state Q. `LOAD` chooses direct X or ALU result, `WE` controls whether a write occurs, and synchronous `RST` has priority on a rising edge.

| At rising edge | Next Q |
|---|---|
| RST=1 | `0000` |
| RST=0, WE=0 | Hold current Q |
| RST=0, WE=1, LOAD=1 | X |
| RST=0, WE=1, LOAD=0 | ALU result R |

Without a rising edge, Q holds in this design. Initial state is unknown until explicitly reset. R is combinational and may change after Q updates; do not confuse pre-edge R with post-edge R. The complete wiring and test requirements belong to the theory, lab and project files, not this navigation document.

No built-in adder or ALU may replace the submitted gate-built arithmetic core. A configured MUX or storage primitive is allowed when its contract is verified. Counter/FSM evidence is separate independent practice, not mandatory integration into the accumulator. No instruction memory, program counter or instruction decoder is required.

## 10. Evidence and troubleshooting

Expected values are predictions. Independently derived values come from your own calculations or logical reasoning. Observed values are actual results you personally collect. Verification compares observations against an independently justified contract. Keep all three categories distinct.

Use `learning-notes.md` for reasoning, diagrams, assumptions and remediation. Save actual circuit sources and test records in the approved workspace; they are learner artifacts, not new curriculum files.

Example evidence record (blank observation fields intentionally):

| Case | Width | Input | Expected | Observed | Status |
|---|---:|---|---|---|---|
| Illustrative entry | 4 | `1111 + 0001` | Result `0000`, carry 1, overflow 0 | — | Pending |

Record date, OS, simulator version, circuit revision, bit widths, event, inputs, expected and actual values, pass/fail, and evidence reference. For clocked tests also distinguish Q before and after the edge. A screenshot alone cannot prove that every test ran.

When an observation differs, check inputs and widths, trace the first incorrect internal signal, inspect port mappings, change one cause at a time and rerun the failed and related regression tests. Preserve before/after evidence. Do not invent a failure or claim that an expected result was observed. Clearly label the deliberate fault injection required for independent practice.

## 11. Completion and mastery gates

Use the inherited 0/1/2 scale:

| Score | Meaning |
|---|---|
| 0 | Cannot yet perform or explain |
| 1 | Can perform with guidance |
| 2 | Can independently perform correctly and explain why |

The following gates are cumulative; scores are not averaged to hide a failure.

| Gate | Required evidence |
|---|---|
| Readiness | All ten diagnostic items reach 2 before dependent work |
| Theory | Twelve lesson gates completed, including required live checks at their prescribed checkpoints |
| Guided lab | HA/FA/ADD4/REG4 and guided trace/non-edge observations match, saved circuit reopens and representative case reproduces |
| Independent lab | Prescribed three-bit and counter/FSM tests plus independent variations, deliberate fault detection/repair and regression evidence; criteria reach 2 |
| Project | All 12 acceptance criteria reach 2 (24/24), including 4/4 HA, 8/8 FA, eight supplied and at least four fresh ADD4 cases including Cin=1, 32 supplied and eight fresh ALU vectors, integration/non-edge tests, independent sequence of at least six rising edges and reproducibility |
| Formative practice | Correct all core gaps independently using fresh variants |
| Fresh knowledge | Initial threshold at least 16/20, critical items 1, 4, 13–16 and 18 correctly explained before advancement; remediate every core competency to 2 |
| Fresh practical | Independently verify fresh arithmetic, ALU and rising-edge cases, localize a fault and reproduce a saved circuit |
| Final exit | Every competency row reaches 2, all mandatory live gates passed and both vetoes cleared |

**Safety veto:** unauthorized activity, unsafe physical electrical experimentation or bypassing restrictions blocks completion regardless of score.

**Evidence-integrity veto:** fabricated observations, concealed mismatches, copied predictions presented as measurements or unsupported claims block completion regardless of score.

Record pending, failed and passed states accurately. No simulator access means pending live gates, even if conceptual work is correct. Passing this module is not Stage 0 completion, professional certification, CPU design competency or production hardware sign-off.

## 12. Downstream relevance and handoff

| Later area | What this module prepares you to understand |
|---|---|
| CPU organization | ALU, registers and control; actual instruction execution belongs to module 04 |
| Memory and storage | Stored state and selection; real memory hierarchy and durable storage belong to later modules |
| Motherboards, buses and boot | Signal and interface intuition, not actual bus protocols or boot implementation |
| GPU and AI accelerators | Arithmetic and storage building blocks, not GPU microarchitecture or tensor kernels |
| Python Programming & DSA | Boolean reasoning, bitwise operations, state and edge cases |
| Data Engineering & Architecture | Explicit representation and deterministic transformations |
| Backend & Distributed Systems | State and interface contracts, verification; software state is not a hardware flip-flop |
| DevOps and AI infrastructure | Reproducibility, versioning, failure localization and evidence discipline |
| Machine Learning Foundation and Specialization | Arithmetic precision and representation intuition; model math and quantization are later work |
| Full Stack AI, Cloud AI, Solution Engineering, Product Strategy, Portfolio and Agentic Workflow | Abstraction, state/control reasoning and honest acceptance evidence; no claim that this module teaches their implementations |

For detailed later-module ownership, consult Sections 10.1 and 10.2 of the module learning roadmap.

## 13. Reference navigation

Use Section 11 of the supplied **03-Digital-Logic-and-Computer-Building-Blocks — Learning Roadmap** as the authoritative resource register. Its identifiers map to the applicable lessons:

| Area | Register IDs |
|---|---|
| Signals and CMOS | R1–R3, R13 |
| Boolean logic and routing | R4, R8 |
| Arithmetic and ALU | R4, R9 |
| Storage | R5, R7, R15 |
| Timing, synchronization and FSM | R6, R7, R16 |
| Simulator and release requirements | R10–R12 |
| CPU conceptual handoff | R14 |
| Optional HDL and further practice | R17–R18 |

Record source ID, section and date in your notes when consulting a reference. Use only the introductory sections relevant to the current topic. The module's own circuits and flag conventions take precedence over different educational architectures when checking the module's assessments.

## 14. Orientation exercise and start checklist

Locate all 22 distinct relative file paths in Section 5. If a file has not yet been authored, mark its intended path as pending rather than claiming it exists. Explain the difference between the root README, the lab README and the project README. Explain why `Labs/02-independent-practice-and-evidence.md` establishes independent transfer while `Projects/project-acceptance-criteria.md` establishes assessed project acceptance.

- [ ] I can identify the discipline, stage, category and module.
- [ ] I can locate or identify the intended path of all 22 files.
- [ ] I have actual prerequisite evidence and completed the diagnostic.
- [ ] I know which topics must be studied in numerical order.
- [ ] I have started learning notes and reviewed lab orientation and project acceptance requirements.
- [ ] I know my authorized workspace and simulator plan, including how to mark blocked live work.
- [ ] I can distinguish expected, derived and observed values.
- [ ] I can explain the guided, independent and assessed stages.
- [ ] I can explain the mastery scale and both vetoes.
- [ ] I can explain why a functional simulated accumulator is not an entire CPU or production hardware.

Orientation mastery means completing these actions independently and explaining which file to use at each step. Do not mark a checklist item completed until the relevant action has been performed.

**Next learning resource:** `learning-notes.md`. Keep it open from the beginning; review lab orientation and project acceptance before implementation, then start lesson `01-electric-signals-voltage-and-digital-states.md` when ready.

**Next module after all exit gates:** `04-CPU-Organization-and-Instruction-Execution/`. Do not advance automatically; complete the current module and obtain explicit instruction to proceed.
