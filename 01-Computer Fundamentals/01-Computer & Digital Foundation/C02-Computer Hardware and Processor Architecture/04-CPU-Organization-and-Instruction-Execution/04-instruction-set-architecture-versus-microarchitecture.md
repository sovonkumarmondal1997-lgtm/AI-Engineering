# 04 — Instruction Set Architecture versus Microarchitecture

**Instructional version:** 1.0  
**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C02-Computer Hardware and Processor Architecture/`  
**Module:** `04-CPU-Organization-and-Instruction-Execution/`  
**Phase:** A — CPU organization and architectural contracts  
**Depth:** Master now — ISA, microarchitecture and ABI distinctions; introductory — implementation optimizations, extensions and deployment compatibility.

**Previous lesson:** [03-registers-program-counter-instruction-register-and-status-flags.md](03-registers-program-counter-instruction-register-and-status-flags.md)  
**Learning record:** [learning-notes.md](learning-notes.md) · [Module README](README.md)

## 1. Introduction: what must a processor do, and how does it do it?

Suppose two processors receive the same instruction to add the contents of two registers. One processor uses a simple datapath, completing one instruction before beginning the next. Another overlaps the processing of several instructions. Their internal organization can differ considerably, yet both must produce the correct result for the instruction they support.

This is possible because processor designers and software developers share an agreed specification: the **Instruction Set Architecture (ISA)**. It defines the machine-level behavior that software can rely on. A processor's **microarchitecture** is the particular internal organization used to realize that behavior.

Think of an ISA as the rules of arithmetic for a calculator and the microarchitecture as the circuitry used to implement those rules. The analogy is limited: an ISA specifies much more than arithmetic, including machine instruction encodings, registers, control flow and rules governing memory accesses and exceptions.

A third concept is the **Application Binary Interface (ABI)**. Even if two processors understand the same instruction set, independently compiled pieces of software must agree on conventions such as which registers carry function arguments, how data is laid out, and how calls return results. The ISA alone does not specify all these agreements.

The central distinction for this lesson is:

- **ISA:** what machine instructions mean and which architectural behavior is promised.
- **Microarchitecture:** how a particular processor implements that behavior.
- **ABI:** how compiled software components cooperate at the binary interface.

This distinction prevents a common engineering error: choosing a compatible instruction set and assuming that the application will therefore run correctly, efficiently or at all in every software environment.

## 2. Prerequisites and learning objectives

### 2.1 Retrieve the prerequisite knowledge

| Prerequisite | Where to revisit | Required ability |
|---|---|---|
| Binary and hexadecimal values | Module 02 | Interpret a register bit pattern as a value |
| Logic gates, multiplexers, registers and ALU | Module 03 | Distinguish combinational output from stored state |
| Stored-program execution | Lesson 01 | Explain fetching instructions from memory |
| Datapath and control | Lesson 02 | Identify the ALU, decoder, register file and writeback selector |
| Architectural registers and PC | Lesson 03 | Predict a basic register and PC update |
| Hardware and software layers | Module 01 | Explain that a program and its executing hardware are different |

Before reading further, answer these questions without notes:

1. What is the difference between a register and an ALU?
2. If `x6=7` and `x7=3`, what result should `add x8,x6,x7` produce?
3. In our RV32I-only fixture, what is the next PC after a normal instruction at `0x00000020`?
4. Why does writing to `x0` not change its architectural value?
5. Does a register write occur simply because the ALU produces an output?

**Readiness answers:** A register stores state; an ALU computes a result. The addition produces 10 in x8. The next PC is `0x00000024`. RV32I requires x0 to read as zero. An ALU output becomes a register update only when the instruction and implementation authorize that write, and the destination permits it.

If any answer is unclear, return to the relevant prerequisite lesson and try again with different values. The module admission diagnostic and safety requirements in the README remain in force.

### 2.2 Learning objectives

By the end, you should independently be able to:

- Define ISA, microarchitecture and ABI in your own words.
- Separate instruction semantics, encodings and architectural state from internal hardware resources and timing.
- Explain how two implementations execute the same supported machine instruction correctly despite differences in their internal organization.
- Trace the required RV32I addition and compare its architectural effects across two conceptual cores.
- Classify all ten terms in the roadmap's required exercise and explain important boundary cases.
- Explain why ISA extensions and binary software conventions matter for compatibility.
- Explain why the ISA alone is insufficient to predict processor speed, power or application compatibility.
- Draw the software-to-hardware abstraction diagram and supply one independently reasoned counterexample.

### 2.3 Scope boundaries

Master the contract and its consequences now. Pipeline depth, forwarding, prediction, register renaming and issue width are introduced only to classify them. Their mechanisms are taught later in lessons 11–13. Detailed ISA comparisons belong to lesson 15; width and binary compatibility belong to lesson 16. Cache hierarchy and coherence belong to module 05, operating-system execution to module 08, virtual memory to module 09, and compiler and executable internals to later modules. No assembly programming, processor design, HDL, privileged experimentation or benchmarking is required.

## 3. The abstraction layers

An abstraction describes a system through a well-defined interface while hiding implementation details that users do not need to know. The programmer need not know the exact number of logic gates in a CPU to use an addition instruction.

```text
  Human-readable program
           |
           v
  Compiler / assembler / other language tools
           |
           v
  Machine instructions + software binary conventions
           |                       |
           |                       +--> ABI / platform agreements
           v
  ISA: required machine-level behavior
           |
           v
  Microarchitecture: datapath, control and execution resources
           |
           v
  Digital circuits: gates, registers, multiplexers and interconnects
```

This diagram shows relationships, not a mandatory software execution sequence. Some languages use interpreters or just-in-time compilers, and not every program is distributed as a native executable. ABI conventions constrain compiled code; they are not extra circuitry inserted between the ISA and hardware.

A hardware implementation may expose certain implementation information through defined interfaces. An abstraction is not a promise that all machines behave identically in every respect. It is a promise about the behavior and limits actually specified by the contract.

## 4. Instruction Set Architecture (ISA)

### 4.1 Definition and purpose

The ISA defines the instruction-level contract between software and its execution environment. It specifies the operations software may request, the binary encodings that identify those operations, the relevant state visible to software, and the rules governing the resulting behavior.

For example, a machine instruction may require an integer addition, a memory load or a conditional branch. A processor that supports that instruction must implement its specified semantics under the stated conditions. The ISA need not prescribe whether the addition is performed in a particular type of adder circuit.

An ISA is not a chip, a manufacturer, a programming language or a performance rating. RISC-V, x86-64 and AArch64 identify instruction-set architectures or architectural families; individual processors implement particular versions, subsets, extensions and operating modes.

### 4.2 What belongs to an ISA?

| Contract element | Meaning | Example in our learning context |
|---|---|---|
| Instruction repertoire | Which operations are defined | `add`, `addi`, `lw`, `sw`, `beq` in RV32I |
| Instruction encoding | Which bit patterns represent instructions | A defined encoding for register-register ADD |
| Operand interpretation | How instruction operands are interpreted | `add x8,x6,x7` reads x6 and x7 and targets x8 |
| Architectural registers | Registers and properties visible in the instruction model | RV32I x0–x31, 32-bit integer register width |
| Program counter and control flow | How instruction addresses and next execution locations are determined | Sequential PC+4 in the base fixture; branch targets when taken |
| Memory-access rules | Permitted accesses and their architectural effects | `lw` reads a word; `sw` stores a word, subject to access rules |
| Exceptions and ordering | Required behavior for defined exceptional conditions and memory interactions | Defined alignment and memory-ordering rules, with execution-environment qualifications |
| Extensions | Additional specified instructions or behavior | M extension for integer multiplication and division |

Memory behavior and exceptions may depend on the execution environment and additional architectural specifications. A base unprivileged ISA does not by itself define the whole operating system or every platform resource.

### 4.3 RV32I contract for this module

We use the RV32I base integer ISA version 2.1. Our examples omit optional extensions, exceptions and privileged operations. The required educational lab uses Ripes with the RV32 single-cycle processor model and optional extensions disabled.

| Symbol or term | Meaning |
|---|---|
| XLEN | Integer register width; 32 bits for RV32I |
| `x0` | Architectural register that always reads zero; destination writes are discarded |
| `x1`–`x31` | Remaining integer registers |
| `PC` | Program counter; byte address of the instruction in a sequential architectural trace |
| `rd` | Destination register |
| `rs1`, `rs2` | Source registers |
| `R[xn]` | Current bit pattern in register xn |
| `M32[a]` | A 32-bit memory word starting at byte address a |
| `←` | State update rather than an equality test |
| `0x` | Hexadecimal notation prefix |

For the selected base-only fixtures, instructions are four bytes long. The ordinary sequential next PC is `PC+4`. Word memory accesses in the exercises are naturally aligned and little-endian. Register arithmetic keeps the low 32 bits. RV32I has no general integer NZCV/RFLAGS-style condition-code register; mark its condition flags N/A, not zero.

These are architecture-specific teaching assumptions. Do not generalize the instruction length, register count or flag behavior to other architectures or all RISC-V configurations.

### 4.4 The state-transition view

A useful way to reason about an instruction is to describe the state before and after it. For a normal RV32I ADD in our fixture:

```text
Input:     current architectural PC, source registers and instruction
Operation: sum the source register bit patterns
Effect:    write low 32 bits of sum to rd, except when rd=x0
Next PC:   current PC + 4
Memory:    no data-memory write or load
```

The ISA specifies the relevant outcome, not the intermediate electrical signals. This model is deliberately sequential. Real processors may fetch ahead or temporarily hold internal results that are not yet architectural state. They must still meet the applicable architectural rules. In concurrent or exceptional execution, the ISA may permit multiple outcomes; do not demand one universal state trace for all circumstances.

## 5. Microarchitecture: implementing the contract

### 5.1 Definition

Microarchitecture is the organization of the processor's internal computational, storage and control resources. It determines how instructions are fetched, decoded, scheduled, executed and made architecturally visible. The familiar datapath from lesson 02 is one example of a microarchitecture.

A designer might implement the same ISA using a simple single-cycle datapath, a multicycle datapath or a pipelined design. More advanced processors may provide multiple execution units, branch prediction, internal register renaming or out-of-order scheduling.

None of those mechanisms changes the meaning of RV32I ADD. They change how that meaning is realized.

### 5.2 Internal components and design choices

| Component or property | Introductory meaning | Why implementation may vary |
|---|---|---|
| Datapath | Paths and units that move and transform values | Simplicity, throughput, area and power |
| Decoder/control | Interprets instructions and controls internal actions | Encodings, parallelism and design complexity |
| Pipeline depth | Number of stages into which processing is divided | Clock timing and overlap of instructions |
| Forwarding | Supplies a produced value directly to a dependent operation | Reduce waiting for register writeback |
| Cache capacity | Amount of fast local storage in a cache | Locality, latency, physical area and cost |
| Branch predictor | Estimates future branch behavior | Reduce disruption to instruction supply |
| Issue width | Potential number of internal operations or instructions issued per cycle, according to the design | Exploit available independent work |
| Rename resources | Internal storage and mappings that can separate architectural register names from physical resources | Avoid some false dependencies |
| Retirement mechanism | Makes completed instructions architecturally effective according to the design's ordering requirements | Preserve required architectural behavior |

The detailed workings of these mechanisms are deferred. An implementation can be correct without using all of them. The terms describing issue and retirement may have specific meanings for a given processor; do not assume every design uses identical stage names or metrics.

### 5.3 Architectural state versus internal state

```text
 Architectural view                    Example internal implementation
 ------------------                    -------------------------------
 x6 = 7  ---- logical operand -------> register file / mapped storage
 x7 = 3  ---- logical operand -------> register file / mapped storage
 ADD     ---- defined operation -----> decoder, control, arithmetic unit
 x8 = 10 <--- committed result ------- writeback / retirement mechanism
 PC      <--- defined progression ---- next-PC and fetch-control logic
```

The architectural x8 is a name with a defined meaning. One simple core might store it in a directly indexed register file; a more complex core might temporarily map it to a different physical register. The exact mapping is not a normal RV32I software operand. Likewise, a fetch unit may hold an address ahead of the current instruction in a reference trace.

A microarchitecture can evaluate an internal value without changing architectural state. Recall lesson 02: an ALU output is not the same thing as a writeback. An instruction targeting x0 illustrates this distinction. Similarly, internal arithmetic comparison signals do not automatically become architectural status flags.

### 5.4 Architectural instructions versus micro-operations

An architectural instruction is an operation in the ISA. An internal micro-operation is a smaller unit of work used by some implementations. A processor can split an instruction into several internal operations or combine certain operations internally where permitted. A simple design may not use a micro-operation abstraction at all.

For illustration, a hypothetical design could represent one load as address calculation plus a memory-read operation. Another might treat the same load differently. Both still execute one architectural load instruction. Counting the internal work does not change the architectural instruction count.

Do not infer an exact number of micro-operations from an assembly mnemonic without implementation-specific evidence. This lesson does not teach micro-operation encoding, register-renaming algorithms or speculative execution internals.

## 6. One ISA, multiple implementations

The original conceptual comparison for this module is:

```text
Source program -> compiler/assembler -> ISA machine code + ABI conventions
                                          |
                           +--------------+---------------+
                           v                              v
                    simple RV32I core             pipelined RV32I core
                     same final result             same final result
                    different internal timing / resources / power
```

The shared binary must use supported instructions and be executed under compatible software and execution-environment assumptions. The diagram refers to deterministic examples, not every concurrent or nondeterministic workload. Differences in resources, timing and power are possible, not guaranteed for all pairs of processors.

### 6.1 Required worked example: identical ADD behavior

Read the supplied instruction; you do not need to write an assembly program.

```asm
add x8,x6,x7
```

Assume the instruction is located at `P=0x00000000`, both cores start with x6=7, x7=3, x8=0, and no exception occurs. The two processors support the same RV32I operation.

The result is calculated as follows:

1. Read x6: decimal 7, hexadecimal `0x00000007`.
2. Read x7: decimal 3, hexadecimal `0x00000003`.
3. Add the values: 7 + 3 = 10.
4. In hexadecimal, `0x00000007 + 0x00000003 = 0x0000000A`.
5. Retain the low 32 bits (10 is already within range).
6. Write `0x0000000A` to x8. Leave x6 and x7 unchanged.
7. Advance the sequential PC from `0x00000000` to `0x00000004`.

The register-update rule is:

\[
R[x8] \leftarrow (R[x6]+R[x7]) \bmod 2^{32}
\]

Here, modulo means keep the remainder after division by 2 raised to the power 32; it is equivalent to retaining the low 32 bits of an unsigned bit-pattern sum. The same bit-level result applies when those bits are interpreted as signed values. This rule concerns RV32I integer ADD, not every arithmetic instruction in every ISA.

| Architectural field | Before | Expected after on simple core | Expected after on pipelined core |
|---|---|---|---|
| PC at architectural boundary | `0x00000000` | `0x00000004` | `0x00000004` |
| x0 | `0x00000000` | `0x00000000` | `0x00000000` |
| x6 | `0x00000007` | `0x00000007` | `0x00000007` |
| x7 | `0x00000003` | `0x00000003` | `0x00000003` |
| x8 | `0x00000000` | `0x0000000A` | `0x0000000A` |
| Data memory | Unchanged initial state | Unchanged | Unchanged |
| General integer status flags | N/A | N/A | N/A |

The table compares the architectural state after the same instruction completes, not the two cores at the same clock edge. The pipelined core's live fetch PC may already point elsewhere. These are derived expectations (D), not observed simulator outputs.

### 6.2 Boundary example: fixed-width addition

Suppose x6 contains `0xFFFFFFFF` and x7 contains `0x00000001`. The mathematical unsigned sum is `0x100000000`, which needs 33 bits. RV32I retains the low 32 bits:

\[
(4294967295+1)\bmod 4294967296=0
\]

Both compatible cores must produce `0x00000000` in x8, without a base integer arithmetic overflow trap. Under signed interpretation this particular sum is −1 + 1 = 0. It is not a signed overflow case. Internal carry may exist, but it is not a saved integer condition flag in RV32I.

Now change the destination to x0, using `add x0,x6,x7`. Regardless of an internal arithmetic result, x0 remains zero. With no exception, sequential PC progression still occurs. A core cannot legitimately replace x0 with a writable ordinary register.

### 6.3 Why performance can differ

A simple single-cycle implementation processes the instruction's required work within a clock period. Its ideal minimum period must accommodate the slowest relevant supported path plus timing requirements. A pipelined implementation divides processing into stages and can overlap instructions, often permitting a shorter clock period and higher throughput. It may need additional hardware and must handle dependencies and control-flow changes correctly.

Consider this illustrative schedule for three independent instructions A, B and C. F, D and E denote abstract fetch, decode and execute/complete steps; the numbered slots are conceptual, not measured RV32I processor cycles. A dot means the instruction is not active in that slot.

```text
Serial processing       slot:  1 2 3 4 5 6 7 8 9
                         A:    F D E . . . . . .
                         B:    . . . F D E . . .
                         C:    . . . . . . F D E

Overlapping processing  slot:  1 2 3 4 5 6 7 8 9
                         A:    F D E . . . . . .
                         B:    . F D E . . . . .
                         C:    . . F D E . . . .
```

This is intentionally not a literal five-stage pipeline or a timing benchmark. It only illustrates possible overlap. Correct handling of dependencies is necessary; pipeline stages, hazards and timing are taught in later lessons.

As a small quantitative illustration, suppose two hypothetical cores both complete the same 100 instructions correctly. Core A takes 100 cycles of 4 ns each, and Core B takes 125 cycles of 2 ns each. Assuming a constant cycle time and a measurement interval covering all work:

| Quantity | Core A | Core B |
|---|---:|---:|
| Completed instructions | 100 | 100 |
| Cycles | 100 | 125 |
| Cycle duration | 4 ns | 2 ns |
| Total execution time | 400 ns | 250 ns |

Total execution time equals cycle count multiplied by cycle duration in this model. Core B takes more cycles but less time; the ratio of times is 400/250 = 1.6. This is an illustrative calculation, not a benchmark or evidence that pipelined designs are always faster. Lesson 10 develops performance metrics systematically.

## 7. ISA extensions and compatibility

### 7.1 Base ISA versus extensions

An ISA family name alone does not identify every instruction available on a processor. In RISC-V, RV32I is a base integer ISA. Additional extensions define further capabilities. For example, M adds integer multiply and divide instructions; Zmmul provides the multiplication subset.

Consider two conceptual execution environments:

| Capability | Environment A | Environment B |
|---|---|---|
| Base ISA | RV32I | RV32I |
| M extension | Absent | Present |
| Zmmul | Absent | Not separately needed for MUL when M is present |
| `add x8,x6,x7` | Supported | Supported |
| `mul x8,x6,x7` | Not supported as a base instruction | Supported |

With 7 and 3 as input, ADD produces 10 on both; MUL would produce 21 where supported. A binary containing MUL cannot assume native support on Environment A. The execution environment may handle an unsupported instruction through a trap or software emulation, but that must be established separately. For the required module fixtures, do not introduce MUL or deliberately execute unsupported instructions.

The counterexample shows why a stable base contract and a specific extension contract are both important. Adding a capability can improve the software options available to designers, but increases the need to verify target features. Support does not guarantee a performance benefit for a particular workload.

### 7.2 Cache-control boundary case

A cache is local storage that may help reduce memory-access latency. Its exact capacity, organization and replacement policy are normally implementation choices unless a relevant architectural or platform contract specifies a property.

Some ISAs and extensions specify instructions that operate on cache blocks or related memory locations. The behavior of such an instruction is part of the applicable architectural contract. It does not follow that the ISA dictates every aspect of the cache design. For example, RISC-V defines cache-block management operations in optional extensions; this module does not require those extensions or their instructions.

Therefore distinguish a defined cache operation from the underlying resource implementing it. Avoid the absolute statement that caches can never be an ISA topic.

## 8. Application Binary Interface (ABI) and platform

### 8.1 Why instructions alone are not enough

Suppose a compiled function expects its first integer argument in register x10. A caller that instead places that argument only in x11 is using a different convention. The processor may execute every instruction correctly and still produce an incorrect application result.

The ISA defines the integer registers and instructions. The ABI provides conventions that let separately compiled functions, libraries and operating environments cooperate. An application binary is machine-readable software, not simply its source code.

A calling convention describes how function arguments and return values are passed and which registers must be preserved across calls. A data-layout convention describes sizes, alignment and representation expected by compiled components. An executable or object-file ABI defines how binary artifacts describe their contents and how tooling can use them. System-call and loader compatibility may additionally depend on the operating system and platform.

### 8.2 An introductory RISC-V example

The standard RISC-V integer calling convention assigns x10–x17 the software names `a0`–`a7`, used for arguments; `a0` and `a1` are also used for return values as applicable. x1 is commonly named `ra` (return address), and x2 `sp` (stack pointer). These are ABI conventions, not a general RV32I requirement that an ADD instruction can only use those registers for those roles.

For a simplified function `increment(n)` returning `n+1`, imagine a compatible caller places 7 in `a0` (x10), and the function returns 8 in x10. If the caller only places 7 in x11 while x10 still contains 3, the same function would instead calculate 4 from x10. That is a software-interface mismatch, not a defective adder or incompatible ADD opcode.

```text
Compatible caller     calling convention      compatible callee
  x10 = 7  ----------------------------------> reads x10 = 7
  result 8 <---------------------------------- returns x10 = 8

Mismatched caller
  x11 = 7  ----------------------------------> callee still reads x10 = 3
  result 4 <---------------------------------- returns x10 = 4
```

This is an educational data-flow illustration, not a complete function call or assembly program. Actual calling conventions have more rules and variants; no stack layout or calling sequence is required in this lesson.

### 8.3 Distinguishing the layers

| Question | Primary layer | Reason |
|---|---|---|
| Does the CPU understand the instruction bits? | ISA | Defines encodings and semantics |
| Does a supported ADD compute the required result? | ISA, realized by microarchitecture | Required behavior versus mechanism |
| How many execution units are used? | Microarchitecture | Internal resource organization |
| Which register carries a compiled function's first integer argument? | ABI | Agreement between caller and callee |
| Can the operating system load this executable format? | ABI/platform | Requires compatible format and loader |
| Are the required libraries available? | Software environment | Not established by ISA alone |

An object-file format such as ELF is a structured binary format. A particular platform's ABI can specify how that format is used. Merely recognizing an ELF file does not prove that its machine code, ABI, interpreter or library requirements match the destination system. Detailed object formats and loading are deferred.

## 9. Engineering applications and trade-offs

A stable ISA lets software compiled for a supported target continue working across different microarchitectures when its execution-environment requirements remain satisfied. This can reduce the need to rewrite software every time a processor implementation changes. Designers can pursue better latency, throughput, energy efficiency, cost or physical size without changing the base instruction contract.

| Engineering trade-off | Potential benefit | Limitation or cost |
|---|---|---|
| Stable ISA | Software portability across compatible implementations | Architectural constraints must continue to be respected |
| Additional ISA extensions | New capabilities for suitable software | More feature detection, build targeting and testing |
| Simpler microarchitecture | Easier reasoning and potentially lower complexity | May have lower throughput for some workloads |
| More advanced microarchitecture | Potential performance improvement | Additional control, validation, area or power requirements |
| Consistent ABI | Reusable compiled libraries and tooling | Requires software components to follow common conventions |

### 9.1 Software deployment example

An engineer is deploying a compiled service to a second machine. Both machines are advertised as members of the same ISA family. Before assuming the service is portable, the engineer should establish:

1. The exact target ISA and supported instruction extensions.
2. Compatible word size and applicable software ABI.
3. Compatible operating system and executable loading environment.
4. Required runtime and native library availability.
5. Functional test results in the target environment.
6. Measured workload performance and resource utilization if performance matters.

The first four are compatibility conditions, the fifth provides evidence of correct functioning, and the sixth evaluates engineering suitability. A correct functional run does not prove an application's performance or reliability under production load.

### 9.2 Downstream AI engineering relevance

| Discipline | Practical relevance |
|---|---|
| Software and backend engineering | Select compatible native binaries and diagnose failures when loading compiled dependencies |
| Data engineering | Choose appropriate builds of database engines and data-processing libraries; measure actual workloads |
| DevOps and platform engineering | Distinguish image architecture labels, native-library requirements and CPU resource characteristics |
| Distributed systems | Avoid treating nodes sharing an ISA as performance-identical; measure workloads before capacity decisions |
| ML and deep learning | Understand why numerical kernels and native libraries can depend on CPU features and build targets |
| MLOps and AI infrastructure | Validate deployment compatibility and benchmark supported runtime configurations before production selection |

These are introductory engineering connections. Container build systems, CPU-specific optimization, inference benchmarks and heterogeneous fleet scheduling are deferred to their dedicated modules. A processor ISA is distinct from an AI model architecture such as a transformer.

## 10. Common misconceptions

| Misconception | Correct reasoning |
|---|---|
| ISA and CPU are the same thing | An ISA is a contract; a processor is an implementation of supported architecture features |
| A 64-bit CPU can run any 64-bit executable | Register width alone does not establish instruction-set or software-environment compatibility |
| The same ISA means the same performance | Internal organization, timing, memory system, workload and environment can differ |
| All RISC-V processors support MUL | MUL needs a supported extension or an explicitly provided emulation mechanism |
| Register x2 must be a stack pointer for every instruction | The standard ABI uses x2 as sp, but ordinary RV32I instruction semantics do not assign it an exclusive role |
| Every architectural instruction is one micro-operation | Internal decomposition or fusion is implementation-dependent |
| Every CPU must have a particular pipeline depth | The ISA does not generally prescribe a pipeline organization |
| All cache-related behavior is outside the ISA | Some architectural extensions specify cache-control operations |
| An ABI is another ISA | It is a set of software binary conventions, using an ISA and platform |
| A simulator's displayed fetch PC always equals a sequential reference trace PC | Compare the correct instruction and architectural completion boundary, not unrelated internal fetch state |

## 11. Guided practical activity — contract versus implementation

**Goal:** Learn to describe a processor at two levels without confusing them. This activity is paper-based and requires no installation. Use synthetic values only.

### Step 1 — Identify the contract

Draw the lesson 02 datapath from memory. Mark the architectural integer registers, the PC, the instruction input and the intended instruction result. Mark the decoder, ALU, multiplexers and internal signals as implementation resources. The existence of arithmetic operations and architectural registers is specified by the ISA; the depicted physical organization is only one realization.

### Step 2 — Trace an instruction on two conceptual cores

Use `add x8,x6,x7` with the initial state from section 6. Predict x8 and the next PC without looking at the worked table. Write separate rows for the simple and pipelined cores. Leave unmeasured timing and power unknown.

### Step 3 — Modify one input

Change x6 to 11 and retain x7=3. Predict the output: decimal 14 or `0x0000000E`. The instruction's result changes with its operand, but the two compatible implementations should still agree on the architectural result.

### Step 4 — Annotate an architectural boundary

Choose one internal signal, for example an ALU result, and explain why its existence does not guarantee an architectural write. Include the x0 destination counterexample. Draw one arrow for register writeback and a separate arrow for next-PC selection.

### Step 5 — Record evidence

Enter your independent prediction, drawing, assumptions and correction in `learning-notes.md`. Label manual predictions D (derived), educational setups S (synthetic), actual recorded run evidence O (observed), and unresolved evidence U (unknown, with reason). A correct manual trace is valid derived evidence, not an observed run.

### Optional observation using the existing module simulator

This is an optional familiarization exercise, not the required guided laboratory or an additional project. Use the authorized local Ripes environment described in the module README if already available. Choose the RV32 single-cycle model with optional extensions disabled. Read the supplied snippet below; no assembly authoring is expected.

```asm
addi x6,x0,7
addi x7,x0,3
add x8,x6,x7
```

Load the snippet into the simulator's assembly editor, assemble it and confirm the displayed instruction listing matches the three instructions. Reset before starting. Find the actual entry address P in the listing; do not assume P=0. Step the three instructions, stopping after the ADD completes. Record the actual version, model, extensions, entry address, relevant register values and evidence reference. Expected values are x6=7 after the first instruction, x7=3 after the second and x8=10 after the third. Expected sequential PC offsets after those instructions are P+4, P+8 and P+12 respectively at architectural boundaries. Do not execute beyond the supplied snippet.

If you later compare with another supported, correctly functioning RV32 pipelined model, reset and check the same architectural configuration and instruction listing. Use a model that handles dependencies correctly; some teaching models deliberately omit hazard handling. Compare completed instruction results rather than individual clock ticks or the live fetch PC. The required single-cycle laboratory remains unchanged. Do not infer physical CPU performance from simulated cycle displays. If the simulator is unavailable or its interface differs, complete the paper activity and record U with the reason; do not fabricate a run.

## 12. Independent practice — attempt before reading the solutions

### Exercise A — Required ten-term classification

Classify each term as **ISA**, **microarchitecture/implementation**, or **ABI/platform**. Use its ordinary meaning in the context of this lesson. Give a reason for each answer, including the scope of any qualification.

| No. | Term | Your classification | Reason |
|---|---|---|---|
| 1 | Opcode | | |
| 2 | PC | | |
| 3 | Branch result | | |
| 4 | Cache capacity | | |
| 5 | Forwarding | | |
| 6 | Issue width | | |
| 7 | Register width | | |
| 8 | Calling convention | | |
| 9 | Executable format | | |
| 10 | Predictor | | |

### Exercise B — State reasoning

Two compatible RV32I processors execute `add x8,x6,x7` at PC `0x00000020`. Let x6=19, x7=6, and x8=99 before execution.

1. Calculate the new x8 in decimal and hexadecimal.
2. Determine the next architectural PC and the values of x6 and x7.
3. State whether data memory or general integer condition flags are updated.
4. Explain whether one implementation may take additional internal steps without violating the ISA.
5. Repeat with `add x0,x6,x7` and explain the result.

### Exercise C — Compatibility counterexamples

1. CPU A supports only RV32I; CPU B supports RV32I with M. Is a binary using MUL automatically natively compatible with both? Why?
2. Two processors support all instructions in a particular application, but their software environments use different executable loader conventions. What still needs to be checked?
3. A processor provides twice the cache capacity of another processor using the same ISA. Can you conclude that the first runs every workload faster? Why?
4. Explain why a cache-control instruction can be defined by an ISA without fixing every cache resource.

### Exercise D — Draw and explain

From memory, draw source program, compiler/assembler, machine instructions, ISA/ABI and two microarchitectures. Explain why the two cores must agree on the ADD result but need not agree on timing. Add a note explaining that binary compatibility also depends on the execution environment.

### Exercise E — Quantitative intuition

Two hypothetical machines perform the same task with 80 completed instructions each. Machine A uses 80 cycles at 5 ns per cycle. Machine B uses 100 cycles at 3 ns per cycle. Determine each total duration and explain why the cycle count alone is insufficient. All quantities are synthetic.

## 13. Solutions and corrective feedback

### Exercise A

| No. | Term | Classification | Reason |
|---|---|---|---|
| 1 | Opcode | ISA | Architectural instruction-encoding field |
| 2 | PC | ISA | Architectural instruction-location and control-flow state; internal fetch PCs may differ |
| 3 | Branch result | ISA | Actual defined taken/not-taken outcome and target, not prediction |
| 4 | Cache capacity | Implementation | Internal resource size in the usual case; specific contracts may impose constraints |
| 5 | Forwarding | Implementation | Internal delivery of a produced value to another operation |
| 6 | Issue width | Implementation | Resource/scheduling characteristic |
| 7 | Register width | ISA | Architectural register width, not physical rename-resource width |
| 8 | Calling convention | ABI | Agreement among compiled software components |
| 9 | Executable format | ABI/platform | Binary organization and compatible loader conventions |
| 10 | Predictor | Implementation | Mechanism that estimates future branch behavior |

### Exercise B

19+6=25, which is `0x00000019`. The next PC is `0x00000024`. x6 remains 19 and x7 remains 6. No data-memory update occurs, and RV32I general integer flags are N/A. Internal steps can differ provided the architectural behavior is correct. When rd is x0, x0 remains 0, x8 remains its initial 99, and the next PC is still `0x00000024` under the same assumptions.

### Exercise C

MUL is not a base RV32I instruction, so Environment A cannot be assumed to execute it natively. The executable format, ABI, loader, OS and dependencies still need verification even when all required opcodes are supported. More cache can benefit some access patterns but cannot guarantee faster execution of every workload; many other factors matter. A cache-control instruction specifies required architectural effects, while the precise hardware organization may remain an implementation choice.

### Exercise D

Compare your drawing to sections 3 and 6. It must show one contract and two realizations, not two different ADD meanings. A valid explanation identifies the ISA as required behavior, the ABI as software conventions, and the microarchitecture as how the processor realizes the behavior. Timing differences do not imply a semantic difference.

### Exercise E

Machine A: 80 × 5 ns = 400 ns. Machine B: 100 × 3 ns = 300 ns. The second has more cycles but a shorter total duration. Neither machine represents actual measured hardware. If you confused cycles with instructions, revisit section 6.3 and later study lesson 10.

## 14. Mastery gate and remediation

Use the module's 0/1/2 mastery scale: 0 = cannot perform or explain; 1 = guided or incomplete; 2 = independently correct with reasoning. Do not assign scores based on reading alone.

| Competency | Required evidence for score 2 | Score |
|---|---|---|
| ISA definition | Explain instruction semantics, encoding and architectural state without notes | Pending |
| Microarchitecture definition | Describe internal implementation and two different possible designs | Pending |
| ABI definition | Explain a calling-convention mismatch independently | Pending |
| Classification | All ten required classifications correct with reasons, including cache qualification | Pending |
| Architectural trace | Fresh ADD example correctly traced on two compatible conceptual cores | Pending |
| Architecture drawing | Draw the shared contract and two implementations accurately | Pending |
| Counterexample | Give an independently reasoned extension or ABI compatibility counterexample | Pending |
| Performance reasoning | Explain why timing may differ and why ISA alone is not a speed metric | Pending |
| Evidence discipline | Correctly distinguish derived results from observed data | Pending |

**Completion requirement:** All core competencies in this lesson must reach 2, including all ten classifications and at least one independent counterexample. Any applicable safety or evidence-integrity veto must be clear. A high average does not compensate for a missing core competency. Record the date, independent attempt, correction and retest in `learning-notes.md`. Optional simulation is not required to pass this lesson, and does not replace the required module laboratories and project.

### Remediation route

| If you struggled with… | Revisit | Fresh retest |
|---|---|---|
| Registers or ALU output | Lessons 02–03 | Trace an ADD with a different destination and inputs |
| ISA versus implementation | Sections 4–6 | Classify a new internal resource and an architectural instruction |
| ABI | Section 8 | Explain what happens if caller and callee disagree on the argument register |
| Extensions | Section 7 | Explain why an optional instruction cannot be assumed available |
| Performance | Section 6.3 | Recalculate duration with a different cycle count and period |
| Evidence labels | Module README and learning notebook | Separate a manual prediction from a real observation |

## 15. Summary and next learning step

An ISA specifies the supported machine-level behavior. A microarchitecture implements that behavior using internal resources and execution mechanisms. An ABI defines conventions that compiled software uses to cooperate. Supported instructions can execute correctly on different implementations while their timing and resource consumption differ. Binary compatibility additionally depends on extensions, ABI and the execution environment.

Before advancing, explain the three layers without notes, complete the classification exercise, trace a fresh ADD and provide a compatibility counterexample. These activities close the organization and contract portion of Phase A; complete the Phase A checkpoint in the module README before moving to Phase B.

**Next scheduled lesson:** `05-opcodes-operands-and-machine-code.md` — learn how instruction encodings represent operations and operands using the RV32I instruction-field charts. This lesson intentionally does not decode complete R/I/S/B formats; those are the next lesson's responsibility.
