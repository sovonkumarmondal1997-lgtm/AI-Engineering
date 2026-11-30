# CPU Organization and Instruction Execution — Laboratory Guide

**File:** `Labs/README.md`  
**Version:** 1.0  
**Discipline:** Computer Fundamentals  
**Stage:** Computer & Digital Foundation  
**Category:** Computer Hardware and Processor Architecture  
**Module:** 04 — CPU Organization and Instruction Execution  
**Phase:** E — Guided and independent laboratory learning

## 1. Start here

This guide is the entry point for the laboratory folder. You will learn to prepare a controlled processor simulation, predict instruction behavior, execute a supplied listing one instruction at a time, and compare the predicted and observed architectural state. The laboratory is a place to practice, make mistakes safely, correct them and collect reproducible evidence. It is not the assessed project, and reading this guide is not proof of practical mastery.

The central engineering question is: **Can I explain exactly why the next program counter, register values and data-memory contents have changed after an instruction, and demonstrate that explanation with evidence?**

| File | Purpose | When to use |
|---|---|---|
| [Module README](../README.md) | Scope, prerequisites, learning order and module gates | Before starting |
| `Labs/README.md` (this file) | Environment admission, common execution method and evidence contract | Before any run |
| [Guided lab](01-trace-a-tiny-instruction-sequence-in-a-simulator-guided-lab.md) | Fixture G and its data-only variant, with instruction-level guidance | After this guide's readiness gate |
| [Independent practice](02-independent-practice-and-evidence.md) | Fixture I, independent predictions, reproducibility and correction | After guided lab |
| [Learning notebook](../learning-notes.md) | Predictions, evidence, discrepancies and mastery | Throughout |
| [Project README](../Projects/README.md) | Separate assessed experiment | After laboratory completion |
| [Module mastery check](../module-review-and-mastery-check.md) | Fresh assessment and module exit decision | After project and remediation |

The relative paths are the prescribed curriculum paths. A link to a later file may not resolve until that file is developed. Do not create substitute lessons or rename curriculum files. Use the guided and independent files for their actual programs and answer keys; this guide defines the common method rather than duplicating them.

### 1.1 Learning outcomes

After independently completing this guide's readiness checkpoint and the practical tasks, you should be able to:

- Select an authorized compatible educational simulator and record its version and configuration.
- Explain the distinction between the host computer and the simulated processor.
- Identify the instruction listing, PC, register file, memory display, control signals and clock-step control.
- Establish and verify actual program and data addresses, initialize registers, and confirm known starting values.
- Decode supplied instructions, predict effective addresses and state changes, and safely trace each executed instruction.
- Distinguish static instruction count from dynamic count, and a theoretical cycle calculation from observed statistics.
- Preserve evidence of both successful and unsuccessful runs, determine the first divergence, and perform a controlled retest.
- Explain and demonstrate the exact stop boundary without executing the stop marker.

### 1.2 Prerequisites and retrieval practice

Recall the safety and evidence conventions from module 00, binary and byte order from module 02, and ALU, mux, register and clock logic from module 03. Complete the 16 theory lessons in this module first. In particular, keep these nearby:

| Required reference | Retrieve independently |
|---|---|
| [02 — Datapath and ALU](../02-cpu-datapath-control-unit-and-alu.md) | ALU operand selection, RegWrite and store write enable |
| [03 — Registers and PC](../03-registers-program-counter-instruction-register-and-status-flags.md) | x0, current PC, architectural state, flags N/A |
| [05 — Encodings](../05-opcodes-operands-and-machine-code.md) | R/I/S/B field chart and sign extension |
| [06 — Instruction categories](../06-load-store-arithmetic-logic-and-branch-instructions.md) | Load, store, arithmetic, logic and branches |
| [07 — Addressing](../07-memory-addressing-and-addressing-modes.md) | Base plus signed byte offset; word alignment; byte order |
| [08 — Execution](../08-fetch-decode-execute-and-writeback.md) | Fetch/decode/execute/memory/writeback and next PC |
| [09 — Assembly reading](../09-assembly-language-reading-without-writing-programs.md) | Directives, labels, aliases and supplied listings |
| [10 — Performance](../10-clock-cycles-frequency-cpi-and-ipc.md) | Dynamic instructions, cycle interval, CPI and IPC |
| [11 — Pipeline hazards](../11-instruction-pipelining-and-hazards.md) | Optional full pipeline comparison only |
| [16 — Compatibility](../16-32-bit-64-bit-and-instruction-set-compatibility.md) | Host executable architecture versus guest ISA |

Before opening a tool, answer on paper: What does `lw x6,4(x5)` do if x5 contains an aligned base B? Does `sw` change its source register? How many bytes separate adjacent RV32I base instructions? Can a highlighted wire alone prove a write occurred? Why is the stop marker not a halt? If any answer is uncertain, revisit the relevant lesson. You do not need programming proficiency, an external C compiler, real RISC-V hardware, electronics equipment, GPU access or paid cloud compute.

## 2. The laboratory contract

### 2.1 Host versus simulated machine

```text
Authorized host computer (Windows / Linux / macOS / approved browser)
  |
  +-- Ripes application or experimental web build
       |
       +-- assembly editor --> assembled instruction listing
       +-- RV32 single-cycle model --> simulated PC/registers/datapath
       +-- simulated data memory --> synthetic .word values
       +-- manual controls --> state observations and evidence

No fixture is executed directly by the host CPU as native machine code.
```

Ripes is an educational visual processor simulator. Its host application may be compiled for x86-64 or Arm64 while the processor it models is RISC-V. Select a host-compatible application artifact first, and select the simulated ISA separately. A 64-bit host can simulate RV32I; this does not make an RV32I executable host-native. The visible circuit is a teaching implementation, not a verified model of the host hardware.

### 2.2 Fixed baseline for required runs

| Item | Required configuration |
|---|---|
| ISA | RV32I base integer ISA v2.1 |
| Model | RISC-V 32-bit single-cycle processor; not RV64, ISS, multicycle or a pipeline |
| Optional extensions | Disable M, C and all optional extensions offered |
| Input | Supplied assembly, explicit base instructions only |
| Instruction length | 4 bytes in these listings |
| Architectural registers | x0–x31, XLEN=32; x0 reads zero and ignores writes |
| PC | Address of current instruction before stepping; normally PC+4 |
| Data memory | Simulator-owned synthetic aligned 32-bit words, little-endian |
| Flags | General integer NZCV/RFLAGS not present; use N/A |
| Initialization | x5=B; x6–x12=0; x0=0; other registers recorded as applicable |
| Termination | PC reaches `stop` before its instruction is executed |
| Exclusions | No system calls, traps as intentional tests, privilege, I/O, self-modification, host memory or real benchmarking |

The layout option (standard versus extended) changes what is displayed, not the intended selected processor behavior. Start with standard layout if needed; use extended layout for signal observations where available. A pipeline model without correct hazard detection is not a correctness baseline. The optional full five-stage investigation in lesson 11 is separate from all required single-cycle runs; its completion and cycle boundaries are different.

### 2.3 Notation and evidence vocabulary

- `P`: actual address of first instruction; `B`: actual first data-word address. Find both in your own run. Never assume P=0 or B=0x10000000.
- `R[xn]`: register bit pattern; `M32[a]`: four-byte word beginning at byte address a. `←` denotes an update. Addresses and word values use hexadecimal (`0x`); offsets/counts use decimal unless marked otherwise.
- `rd`, `rs1`, `rs2`, `imm`, `sext`: destination, source register indices, encoded constant and sign extension. An index is not the value stored in its register.
- Arithmetic/address calculations in the model use 32-bit values (modulo 2^32); fixtures do not require wraparound addresses or misaligned accesses. EA means effective address.
- T/N means branch taken/not taken. `—` means no relevant action; `N/A` means not applicable. `U` means unknown/unavailable with reason; it never means zero.

| Class | Meaning | Example |
|---|---|---|
| S | Supplied input or specification | Fixture says `.word 7, 3, 0` |
| D | Derived prediction or calculation | 7+3=10; expected address B+8 |
| O | Actual observed result, with run context and evidence | Learner records actual word after stepping, with screenshot/file |
| U | Unknown/unavailable, with reason | Simulator could not start; no actual memory observation |

All examples and sample table values in this guide are S or D, not observations. A successful assembly alone does not prove an instruction executed. A computed expectation does not become O when copied into a spreadsheet. A correct final value alone does not prove the intermediate path.

## 3. Obtain an approved simulator

### 3.1 Tool selection and source verification

Use a released **Ripes v2.3.0 or later** with the required features. This minimum is chosen because the v2.3.0 release introduced support for GNU-style memory operands such as `lw x6, 0(x5)`. Do not assume a version number alone establishes host compatibility or support for all operations. Read the release information before downloading. Prefer an approved stable released artifact compatible with the host rather than an arbitrary continuous build.

The following operational links are provided specifically to locate and admit the required tool (not a theoretical bibliography):

| Resource | Operational purpose |
|---|---|
| [Official Ripes repository](https://github.com/mortbopet/Ripes) | Confirm publisher and documented distribution routes |
| [Official releases](https://github.com/mortbopet/Ripes/releases) | Select release, check assets, host requirements and notes |
| [Official introduction](https://github.com/mortbopet/Ripes/blob/master/docs/introduction.md) | Locate configuration, editor, processor and memory controls |
| [Official experimental browser deployment](https://ripes.dk/) | Secondary route if authorized and feature-complete |

Verify that links lead to the actual project, rather than a lookalike or unrelated fork. Record the selected release tag and asset name (or browser URL and build/version information). If the publisher provides a checksum or signature, use the approved verification procedure; do not assume one exists or claim verification without checking. Do not download from random mirrors, disable protection, bypass signing warnings or install unapproved dependencies. No mandatory hardware purchase or administrative access is needed for this curriculum. If your organization's policies block the tool, request an approved environment rather than circumventing restrictions.

### 3.2 Platform-specific admission

| Host | Documented route | What to verify before use |
|---|---|---|
| Windows | Compatible official release binary/archive | OS and architecture, release notes, approved launch; official C++ runtime only if required and authorized |
| Linux | Compatible official AppImage | Architecture, distro/runtime requirements, executable permission on the downloaded file, approved user-owned folder |
| macOS | Compatible official macOS release | Actual supported OS and architecture; v2.3.0 notes describe a universal Intel/Apple Silicon build, but inspect selected artifact |
| Browser | Official experimental web deployment | Approved browser, version/build or attributable release, required features, evidence export and synthetic data only |

**Windows:** Use the system information method from module 01 to identify architecture and OS. Download only the appropriate official asset; extract it using the operating system's approved method if packaged. Open the application normally. A missing `msvcp140.dll` or similar runtime error may indicate a missing C++ runtime; follow the official repository's guidance and organization approval process. Do not fetch individual DLLs from third-party sites. If the runtime cannot be installed under your authorization, stop and record the blocker.

**Linux:** Identify the host architecture and distribution. Put the matching official AppImage in an approved user-owned directory. If permission changes are allowed, set executable permission on that particular file, not on a folder tree. The following example assumes you are already in that directory and have renamed the approved downloaded artifact to `Ripes.AppImage` (or substitute the exact actual filename):

```bash
chmod u+x ./Ripes.AppImage
./Ripes.AppImage
```

These are host application launch commands, not RISC-V program execution. No `sudo` is needed for this example. If the AppImage cannot launch because of missing runtime support, consult the release notes and administrator rather than installing system components or bypassing policy. Renaming is optional; record the original asset name in your manifest.

**macOS:** Check whether your Mac uses an Intel or Apple Silicon processor and verify the chosen release. Follow the documented standard installation/open procedure for that package. If macOS security controls or organization management block it, stop and seek approval. Do not remove quarantine attributes or disable Gatekeeper.

**Browser:** Open the official experimental site only if permitted. Use only supplied synthetic data. Check that processor selection, extension settings, register initialization, memory display, static words, manual stepping, reset and saving evidence all work. Do not assume the web session persists. Store your own local evidence and manifest. If the build/version or required features cannot be established, record the browser attempt as U for the required admission and use a compatible approved desktop release instead.

### 3.3 Launch and feature-admission checklist

Check the following before running any instructions. Record pass, fail or U (with reason) in the manifest; no unchecked item is an implicit pass.

- [ ] Source/release identity and host compatibility checked; launch authorized.
- [ ] Ripes opens and version/build is recorded; version is v2.3.0 or later, or attributable equivalent official browser build.
- [ ] RV32 single-cycle model and extension controls are available.
- [ ] Assembly input and assembled listing (raw binary or disassembly) can be inspected.
- [ ] Actual program entry and data section addresses can be identified.
- [ ] Register initialization, current register values and PC can be verified.
- [ ] Data-memory words can be examined at explicit addresses.
- [ ] Manual clock control, reset and evidence capture are available.

This is a capability checklist, not a claim that these features have been tested on your device. Host-specific minimum RAM, supported OS versions and runtime requirements must come from the selected release and actual admission checks. If unavailable, use paper tracing for theory practice, classify simulator observations as U and keep practical mastery pending. Do not substitute a host debugger or unverified simulator.

## 4. Safety, scope and stop rules

The simulator represents its own address space. Do not use these examples to attempt to read or modify host physical memory or another process. All listings and data are provided by the curriculum; no program authoring is required.

- Work on a computer and in a workspace you are authorized to use.
- Use only supplied tiny listings and data-only variations explicitly requested in the task.
- No I/O peripherals, memory-mapped I/O, firmware, BIOS, privileged instructions, system calls, host-native execution of the assembled RISC-V program, or external devices.
- No unrestricted run, automatic stepping, long-running loops or execution beyond the prescribed boundary. Manual clock stepping is the required method.
- Do not edit the original curriculum files. Store learner artifacts separately and avoid credentials, private paths, personal data and unrelated screenshots.
- Stop immediately on an unexpected trap, unsupported instruction, assembly failure, unverified base address, unmapped/misaligned address, unexpected PC or exceeded step bound. Save the relevant context; diagnose and reset/reload before another attempt.
- Do not change the expected answer to hide a mismatch, silently change the fixture, skip a failed step, or claim unperformed observations.

The stop label identifies the address of `addi x0,x0,0`. This instruction is an ordinary no-effect integer instruction (apart from PC advancement and any accounting); **it is not a halt instruction**. Required runs end before executing it. Set a breakpoint if the tool permits, but the manually checked current PC is authoritative for this task's single-cycle boundary. Stop as soon as PC equals the recorded stop address. For a supplied acyclic listing with W static words including the sentinel, the maximum allowed number of manual instruction steps is W−1. If the stop has not been reached by that bound, stop anyway and record a discrepancy. Never use this bound as a general limit for arbitrary programs with loops.

## 5. Workspace and run records

Create an approved local folder outside the curriculum tree. The example below is only a suggested evidence layout, not new curriculum files or a required naming standard. Create files as you collect evidence; do not prepopulate observed values.

```text
cpu-lab-evidence/                 (learner-owned workspace)
  G-01/                          (first guided run)
    manifest.md
    listing.asm
    prediction.md
    observed-trace.csv
    initial.png
    store.png
    branch.png
    final.png
    comparison.md
  G-variant-01/                  (guided changed input)
  I-01/                          (independent first run)
  I-repeat-01/                   (independent repeat)
  corrections.md
  evidence-index.md
```

Suggested run IDs must be unique. A retest receives a new ID; retain the original attempt. If screenshots cannot be saved, equivalent actual state exports or contemporaneous records with clear origin/context may be used where the task permits. Mark evidence that cannot be obtained as U and follow the gate. Never create an empty image named `final.png` and cite it as evidence.

### 5.1 Blank run manifest (copy for each run)

| Field | Record |
|---|---|
| Run ID / date and time / timezone | ___ |
| Fixture and variant / listing path | ___ |
| Host OS and architecture | ___ |
| Authorized route / tool version or build | ___ |
| Official release URL, asset and source checks | ___ |
| Model name / width / layout / extensions | ___ |
| Input type / assembly success | ___ |
| Actual P / B / stop address and how located | ___ |
| Static count / word and offset comparison | ___ |
| Initial x0, x5, x6–x12 / other relevant values | ___ |
| Initial data words and byte order / evidence ref | ___ |
| Reset/reload action and behavior verified | ___ |
| Step control / stop criterion / maximum steps | ___ |
| Start/end raw counters and interval definition | ___ |
| Actual dynamic PC path and count | ___ |
| Final register and memory evidence | ___ |
| Discrepancies / adaptation / first divergence | ___ |
| Conclusion / corrections / retest ID | ___ |
| Safety and integrity status | Pending until reviewed |

Record only host architecture/OS information necessary for reproduction. Avoid full local usernames, serial numbers and private directories. Save redacted copies of screenshots when needed; note redaction without obscuring PC, operands, register values, addresses, tool configuration or relevant memory evidence.

## 6. Common reproducible setup — seven steps

Use these steps for G, its guided variant, I, its repeat/variant and later project/fresh fixtures when those instructions reference this guide. The assessed project defines its own additional criteria. Interface labels can differ by release. Use the documented feature and inspect what your build actually shows.

### Step 1 — Select and record the model

Start a new authorized session. Record the version/build, host, official source and date. Open the processor-selection control, choose the 32-bit single-cycle model and turn off optional ISA extensions including M and C. Choose standard or extended view and record which. Do not choose a similarly named multicycle, ISA-only or pipelined model for baseline work. If the configuration cannot be verified, stop. Record the model and extension settings before entering a fixture.

### Step 2 — Load supplied assembly and verify static layout

Open the editor, choose assembly input and paste the supplied `.data` and `.text` listing exactly. No compiler configuration is required. Save a copy of the exact input in the evidence workspace. Confirm assembly succeeds. In the assembled program viewer, compare instruction words and relative offsets with the task's static table (including `stop`). A disassembler may print register aliases such as `t0` for x5, or show a numeric branch destination instead of a label. Compare bits and semantics rather than requiring identical text. Each explicit base instruction in our fixtures occupies four bytes. Directives, labels and comments are not executed instructions.

If the assembler rejects the comma-separated `.word` declaration, first check version, input type and exact syntax. Only if the release permits separate `.word` directives, the roadmap allows splitting the initialization into one directive per value with the same layout. For example, the following two **data-layout declarations** are intended to describe the same three words (S); verify addresses and resulting bytes before accepting the adaptation:

```asm
values: .word 7, 3, 0
```

```asm
values: .word 7
.word 3
.word 0
```

Document the adaptation in the manifest and retain the original fixture. Do not rewrite operations, labels or offsets to force execution. If layout or static encoding does not match, do not execute. This compatibility fallback has not been live-tested on every Ripes build.

### Step 3 — Locate actual P and B

Use the assembled program view and section/symbol navigation to find the address of the first instruction (P) and the label `stop`. In the memory viewer navigate to the `.data` section or its actual address. Confirm `values` is the first data object and its actual address B. Verify B mod 4 = 0, that all required data bytes lie in the simulator's synthetic data region (not code or device memory), and that the expected initial words occupy B+0, B+4 and B+8 (also B+12 for the project). If a section or label is unavailable, record U and stop; never guess B from a tutorial or default stack/global pointer.

```text
Instruction region                   Data region
P+0   first instruction              B+0   input word 1
P+4   second instruction             B+4   input word 2
...                                  B+8   output word 1
P+s   stop marker (not executed)     B+12  second output, project only
```

The diagram uses offsets, not actual observed addresses. Instruction/data views may be separate interfaces while sharing an architectural address space. Do not infer physical memory organization from the display.

### Step 4 — Initialize, reset and verify the full prestate

In the processor selection/register initialization interface, set x5 to the actual B and x6 through x12 to zero. The documented initialization settings are applied when the processor is reset. If your release supports direct register edits instead, apply them **after** reset and reapply after every subsequent reset. Use only the selected simulator's documented controls. Do not modify x0 or unrelated host state.

Reset or reload the program as required by the release. Inspect the current state before any clock event. Confirm PC=P, x0=0, x5=B, x6–x12=0, and exact initial data words. Other registers may have defaults (e.g. stack pointer); none are read by the required fixtures outside the stated subset. Record relevant defaults if needed to compare unchanged state. Capture an initial snapshot. If reset did not restore the supplied data, reload the fresh listing and reverify the addresses, initialization and data. A stale register or old store output invalidates a comparison.

| Initial check | Expected (S) | Actual (O or U) | Evidence / match |
|---|---|---|---|
| PC | P | ___ | ___ |
| x0 | 0x00000000 | ___ | ___ |
| x5 | B | ___ | ___ |
| x6–x12 (each) | 0x00000000 | ___ | ___ |
| M32[B+0] | Fixture input 1 | ___ | ___ |
| M32[B+4] | Fixture input 2 | ___ | ___ |
| M32[B+8] | Fixture initial output | ___ | ___ |
| M32[B+12] if required | Fixture initial output 2 | ___ | ___ |
| `stop` address | P + task offset | ___ | ___ |

### Step 5 — Predict first, then manually step

Before running, complete a prediction for the entire dynamic path without looking at the full key (especially the independent task). For each step record current PC, instruction word, decoded operands, values, effective address if applicable, register/memory effect, branch result and next PC. Preserve the original prediction. In the single-cycle model, use the manual clock button (not auto-clock or Run). If the version calls a control "step", verify whether it advances a cycle or an instruction. Capture the prestate, advance once, then capture the resulting architectural state. Check that the intended one instruction has completed; compare PC, changed values and, if exposed, retired count. Stop when PC reaches `stop` before executing its instruction; stop earlier if anything is unexpected.

```text
Before edge: PC, instruction, inputs, old state
                     |
           predict expected next state (D)
                     |
                 manual clock
                     |
After edge: current PC, actual registers and memory (O)
                     |
              compare D with O
                 /         \
              match       mismatch --> record first divergence; stop
                |
       next PC equals stop?
          yes: finish     no: repeat if within bound
```

### Step 6 — Collect state and control evidence

For each completed instruction record the actual PC path and changes in the trace table. Use the same radix or explicitly convert numeric display formats. Check x0 invariant and x5 unchanged. Verify no unintended register or data-memory changes. For loads record EA and read value; for stores record EA, stored value and old/new memory; for branches record both comparison values, actual outcome and selected PC. For arithmetic record the operation, input values and 32-bit result. All integer flags are N/A. If a port's value is shown, record the pre-edge value and what it represents. A combinational signal may show a value even with its write enable disabled. Do not claim an architectural write until the state changes or the write action is otherwise evidenced (a write of the same value can leave bits unchanged).

Save representative evidence at initial state, memory write, branch and final state; use additional captures for discrepancies and any observation the task specifically requires. Identify pre/post edge in every reference. If a needed signal is unavailable in standard view, switch to extended layout only when permitted and reverify configuration/prestate before starting a new run; do not guess a signal value. You may derive it separately as D using lesson 02.

### Step 7 — Compare final state, counters and repeatability

Compare all required final registers, touched and untouched fixture data words, exact PC path, stop address, and dynamic count to the original prediction and checked key. Verify no sentinel execution. If statistics exist, record raw cycle and retired-instruction counters at both boundaries and their deltas. Do not force a displayed counter to match the manual count. Diagnose boundary differences or unavailable counter definitions; mark unresolved items. Save the listing, manifest, trace, snapshots, comparison and corrections in the workspace, update the learning notebook and close or reset the sandbox. For a repeat, start from freshly verified identical inputs and a new run ID; don't overwrite prior evidence.

## 7. Worked reasoning checkpoint (paper, not simulator evidence)

This small excerpt demonstrates the method used in the next guided file without replacing its full trace or revealing the independent answer key. Suppose illustrative P=0x20, B=0x1000, x5=B, x6=0, x8=10, M32[B+4]=3 and M32[B+8]=0. Assume the two supplied operations below are at P and P+4. These addresses and values are S for this example only.

```asm
lw x6, 4(x5)
sw x8, 8(x5)
```

1. Load: EA = 0x1000 + 4 = 0x1004, aligned. Read word 3. R[x6] ← 0x00000003. Memory unchanged. PC ← 0x24.
2. Store: EA = 0x1000 + 8 = 0x1008, aligned. Write R[x8]=10 to memory; no register write. PC ← 0x28. x5, x6 and x8 retain their current values through the store.
3. Word 10 = 0x0000000A. In little-endian memory, the four bytes at 0x1008 through 0x100B become `0A 00 00 00`. These are predicted bytes, not an observed screenshot.

| Step | Pre-PC | Word (D) | EA | Expected register effect | Expected data-memory effect | Next PC |
|---|---|---|---|---|---|---|
| 1 | 0x20 | 0x0042A303 | 0x1004 | x6 ← 3 | read 3, no write | 0x24 |
| 2 | 0x24 | 0x0082A423 | 0x1008 | no write | M32[0x1008] ← 10 | 0x28 |

Both instructions execute. A data-memory write is not a register write; a load read does not change the supplied memory. If these exact two instructions were followed by a stop marker at 0x28, the permitted step bound would be two. In the actual labs, use the provided complete listing and its actual P/B and stop offset, not these invented addresses.

### 7.1 Counter calculation and measurement boundaries

For a specific run interval, let N be the retired instruction count and C the number of counted cycles. CPI=C/N for N>0; IPC=N/C for C>0. Under an ideal single-cycle boundary of exactly two completed instructions and two active cycles, N=2, C=2, CPI=1, IPC=1. That is D, not measured performance. If a counter includes reset, warm-up, drain or other activity, its interval may not be the same as the manually counted path. Record both raw readings and the definition if known. N=0 with C>0 gives IPC=0 and undefined CPI; do not divide by zero. The animation rate or host elapsed time is not the simulated CPU's physical clock frequency.

## 8. Evidence templates for all required runs

### 8.1 Per-instruction trace (copy rows as needed)

| Step | PC before expected / actual | Word expected / actual | Operand values / EA | Expected reg/mem / next PC | Observed reg/mem / next PC | Match? | Evidence ref |
|---|---|---|---|---|---|---|---|
| ___ | ___ / ___ | ___ / ___ | ___ | ___ | ___ | ___ | ___ |

Use actual pre/post PC in hex; optionally include decimal relative offsets. In a separate row note the expected and actual branch T/N, compared operands, memory read/write and flags N/A. The word column is the instruction encoding, not a data value. A skipped static instruction is recorded as skipped, not an executed row. If actual data is unavailable enter U + reason, not the predicted value. Record expected and observed even if equal. A table can be implemented in a plain text file, notebook or spreadsheet; no specific software is required.

### 8.2 Final-state comparison

| Architectural item | Initial | Expected final (D) | Actual final (O or U) | Match / evidence |
|---|---|---|---|---|
| PC | ___ | ___ | ___ | ___ |
| x0 | ___ | ___ | ___ | ___ |
| x5 | ___ | ___ | ___ | ___ |
| x6–x12 (expand to one row each) | ___ | ___ | ___ | ___ |
| Each fixture memory word (expand) | ___ | ___ | ___ | ___ |
| Other checked unchanged state | ___ | ___ | ___ | ___ |
| Executed PC sequence | N/A | ___ | ___ | ___ |
| Dynamic instruction count | 0 at start of task | ___ | ___ | ___ |
| Sentinel executed? | No | No | ___ | ___ |

### 8.3 Counter record

| Metric | Start raw | End raw | Delta or value | Class / interpretation |
|---|---|---|---|---|
| Retired instruction counter | ___ | ___ | ___ | ___ |
| Cycle counter | ___ | ___ | ___ | ___ |
| Manual dynamic count | 0 | ___ | ___ | O if actually traced; D if predicted |
| CPI | N/A | N/A | ___ | D from stated interval; U if undefined |
| IPC | N/A | N/A | ___ | D from stated interval; U if undefined |

### 8.4 Evidence index and discrepancy log

| Evidence ID | Run ID | Class S/D/O/U | Actual path | Description / date / context / redaction |
|---|---|---|---|---|
| ___ | ___ | ___ | ___ | ___ |

| Run ID / step | Predicted state | Actual state or U | First divergence / suspected cause | Correction | Retest ID / result / evidence |
|---|---|---|---|---|---|
| ___ | ___ | ___ | ___ | ___ | ___ |

When investigating, work from the first discrepancy rather than the final error. For example, a wrong loaded value can invalidate all later arithmetic and branch outcomes even if those operations are themselves correct. Preserve the prediction, raw record and initial failing trace. Test one correction at a time and compare against a fresh run with explicitly verified initial conditions. Do not retroactively rewrite original evidence.

## 9. Troubleshooting and recovery

| Symptom | Likely check | Safe response |
|---|---|---|
| Application will not launch | Host architecture/OS/runtime, approved release | Consult official notes; seek authorization; do not bypass protection |
| Assembly syntax error | v2.3.0+, assembly mode, `offset(base)`, exact listing | Correct transcription; use only documented equivalent data-layout fallback if necessary |
| Offsets not spaced four bytes | Model/extensions, pseudo expansion, wrong listing | Disable optional C, reassemble exact base listing, verify static words |
| Wrong initial PC | Entry point, stale program, reset | Reload/reset and identify actual P |
| Load returns unexpected zero | x5, B, initial data, memory address/radix | Compare prestate; reinitialize and reverify |
| Store output not visible | Correct EA, data-memory viewer, word width, step completion | Inspect correct address and post-edge state; do not write memory manually to conceal error |
| Unexpected branch PC | Compare actual operands, signed displacement, target, current PC, stop | Record first divergence; check instruction word and prediction |
| Decimal 4294967295 displayed | Same bits as 0xFFFFFFFF or signed −1 | Choose explicit interpretation; no need to alter register |
| Signal changes but register holds | Write enable or x0, pre/post clock distinction | Inspect relevant control and state; record D if signal inaccessible |
| Reset retains unexpected values | Register initialization or stale loaded data | Reload approved listing, reapply initialization, verify full starting state |
| Counters disagree | Wrong model or measurement boundaries, sentinel execution | Preserve raw values, compare manual trace, investigate; never force a match |
| Stop not reached within bound | Wrong PC, instruction, branch, or tool control | Stop immediately; save state; troubleshoot before new run |
| Missing evidence | Screenshot/export failure or absent feature | Use permitted equivalent actual record; otherwise mark U and gate pending |

Never troubleshoot by installing unknown executables, changing BIOS or OS configuration, probing host memory, executing arbitrary assembly or disabling security controls. If you cannot achieve a reliable baseline, complete paper analysis and leave simulator competency pending.

## 10. Laboratory progression and deliverables

### Guided task G

Follow the next file. Predict the supplied input `[7,3,0]`, trace each instruction and verify both final state and PC sequence. Repeat with the specified data-only variation `[4,4,0]` after reset/reload. Verify static instructions and branch path, decode the required words, capture actual state and document differences. The guided task teaches the method; a successful guided run alone is not independent mastery.

### Independent task I

Only after guided work, open the independent file, hide the key and predict the supplied listing and data without copying guidance. Verify both the actual path and repeatability with an identical initial state. Follow the task's remediation variant when required. Compare the original prediction with actual evidence and key after attempting independently. If you needed step-by-step help, record guided status and perform a fresh task before scoring 2.

### Optional pipeline observation

Lesson 11 permits a separate exploration using the full five-stage model with hazard detection and forwarding. It is optional and not a substitute for the required baseline. A pipelined processor can contain older unfinished instructions when the fetch PC first reaches the marker. Do not reuse the single-cycle stop rule or step bound as a retirement/drain rule. Follow that lesson's separate boundary and record model, final architectural state, stage observation and assumptions. Do not assume numerical equality with a paper timing diagram. If the boundary or controls cannot be established, skip the optional exploration.

| Deliverable group | Guided | Independent |
|---|---|---|
| Exact supplied listing(s) and environment records | Both guided input configurations | First run and repeat; remediation variant if required |
| Predictions | Before checking key | Independent, retained before key |
| Static encoding checks | As specified in guided task | As specified in independent task |
| Expected/observed instruction traces | Both guided paths | Independent run and repeat evidence |
| Initial, store, branch, final evidence | Actual required snapshots/records | Actual required snapshots/records |
| Discrepancy/correction record | Any mismatch, including unresolved items | Any mismatch, original attempt and retest |
| Notebook | Lab note and references | Independent note and references |
| Practical gate | Guided explanation and comparison | Independently correct, reproducible trace |

Planning allocation for all Phase E work is 5–8 focused hours, excluding remediation. This is adjustable, not a deadline. Do not advance solely because time elapsed. Project evidence is separate and must not be used to replace the independent laboratory requirement.

## 11. README admission assessment and mastery checkpoint

Answer independently before opening the full guided listing. Do not use the sample answers until you have written your own.

1. Identify the actual guided and independent filenames and explain how they differ from the assessed project.
2. State the required version, model, width, enabled optional extensions and input mode. Explain host versus simulated ISA.
3. Reproduce the seven setup steps in order and explain why P and B must be observed from the run.
4. Write an initialization record for a supplied hypothetical P=0x40, B=0x2000 with three words `[7,3,0]`. Identify x0, x5, x6–x12 and initial addresses. Explain how a reset could affect state.
5. If there are nine static words including a stop marker at P+32, what is the maximum number of single-cycle steps, and when do you stop? Is the marker a halt?
6. Classify a supplied data word, a hand-calculated address, a screenshot of a genuine state change, and an unavailable observation. Explain why evidence classes cannot be interchanged.
7. For `sw x8,8(x5)` with x5=0x2000 and x8=10, predict EA and memory bytes; explain why x8 remains unchanged.
8. Explain what you would do if assembly failed, an unexpected PC appeared, or an approved simulator was unavailable.

### Answer key (read after independent attempt)

1. `01-trace-a-tiny-instruction-sequence-in-a-simulator-guided-lab.md` and `02-independent-practice-and-evidence.md` are the guided and independent tasks in Labs. They build evidence and skills; the assessed project is separate.
2. Approved Ripes v2.3.0+ with required features; RV32 single-cycle, base RV32I, all optional extensions off, assembly input. The host executes the simulator application; the simulator models RISC-V instructions.
3. Select/record; load/verify static words; locate P/B; initialize/reset/verify; predict/manual step; capture/compare state; verify final state/counters/save evidence. P/B depend on actual loaded layout; guessing can address the wrong region.
4. PC=0x40, x0=0, x5=0x2000, x6–x12=0. Word addresses 0x2000, 0x2004, 0x2008, with values 7, 3, 0. This is a hypothetical S/D record, not O. Reset should restore supplied data and configured register defaults according to the documented behavior; verify actual state after every reset/reload.
5. At most eight manual instruction steps. Stop before executing the marker when PC=P+32=0x60 in this example. It is not a halt. If the bound is reached without the stop address, stop and diagnose.
6. S, D, O, U respectively; actual evidence requires context. U must include the reason, not guessed data. The answer key is not personal competence evidence.
7. EA=0x2008; bytes `0A 00 00 00` in increasing addresses. Store writes memory, not a destination register.
8. Stop, record context, investigate using approved sources/controls; reload and reverify before retesting. If no authorized tool is available, paper practice only and actual practical gate pending.

### Noncompensatory readiness rubric

Score each item below: **0** = cannot explain or perform; **1** = guided/partially correct; **2** = independently correct with reasoning and applicable evidence. No average substitutes for a missing prerequisite. Safety and evidence-integrity vetoes are separate from the numeric scores.

| Competency | Required evidence for 2 | Learner score / ref |
|---|---|---|
| Navigation and scope | Correct files/order, lab versus project | Pending |
| Configuration and source admission | Correct model/version/extensions, authorized route, actual capabilities checked | Pending |
| Setup and initialization | Seven steps, correct manifest, P/B and verified prestate | Pending |
| Manual execution and stop | Correct step semantics and bounded stop explanation | Pending |
| Evidence classification and comparison | Correct S/D/O/U and expected/actual separation | Pending |
| Safety and troubleshooting | All prohibitions and safe failure response understood | Pending |

The README knowledge checkpoint must be independently correct before executing the guided fixture. Actual tool admission (feature checklist and verified configuration/prestate) must be satisfied before clocking instructions. Paper-only success does not prove simulator proficiency. If blocked, complete the knowledge component but leave practical admission and evidence pending. If any item scores below 2, revisit the relevant section and answer a different example before moving on. If either veto fails, halt and correct it; do not proceed merely because numerical scores are high.

**Completion record:** Date ___; independently answered readiness questions ___; source and environment admission ___; safety veto ___; evidence integrity veto ___; unresolved constraints ___; evidence reference ___; mentor/self-assessment ___; next action ___ . No learner completion or mastery is asserted in this guide.

## 12. Engineering relevance and handoff

Reliable engineering experiments control inputs, record software versions and configurations, predict behavior, observe outputs, preserve failures and reproduce results. These same habits will later apply to data pipeline debugging, backend runtime diagnostics, model evaluation and AI infrastructure cost/performance investigations. This simulator is not a production benchmark and does not demonstrate AI inference performance. Cache, OS memory translation, native debugging, compiler internals and physical performance profiling are deferred to their appropriate modules.

When your README readiness gate is met, continue to [the guided instruction-tracing lab](01-trace-a-tiny-instruction-sequence-in-a-simulator-guided-lab.md). Complete both guided paths and then [independent practice](02-independent-practice-and-evidence.md). Record the actual work in [learning-notes.md](../learning-notes.md). Do not begin the assessed project until the required independent practical checkpoint is satisfied.
