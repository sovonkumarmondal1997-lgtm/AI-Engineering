# 15 — x86-64, Arm64 and RISC-V: RISC and CISC Intuition

**Instructional version:** 1.0  
**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C02-Computer Hardware and Processor Architecture/`  
**Module:** `04-CPU-Organization-and-Instruction-Execution/`  
**Depth:** Master architecture-family recognition, instruction representation, and preliminary binary compatibility reasoning; introductory historical design philosophies and implementation trade-offs.

## 1. Introduction and learning objectives

A CPU does not execute the words of a programming language directly merely because those words express a valid algorithm. It executes machine instructions defined by an instruction set architecture (ISA). Three important ISA families are x86-64, AArch64 (often called Arm64) and RISC-V. They can perform similar useful computations, but their instruction encodings, register conventions, architectural rules and supported features are not interchangeable.

Think of three machines that accept different instruction languages. A request to add two integers can be expressed in all three languages, but each machine must receive instructions in the language it implements. A compiler can translate a portable source program separately for each target. It does not follow that the resulting machine code is portable across targets. The analogy is about architectural contracts, not about differences in the underlying physics of computation.

After studying this lesson, you should independently be able to:

- Distinguish an ISA family, a specific ISA or execution mode, a processor implementation and a software platform.
- Explain the historical meanings of reduced instruction set computer (RISC) and complex instruction set computer (CISC).
- Compare x86-64, A64 and RISC-V base integer instructions by encoding, operands, architectural state and compatibility.
- Interpret the supplied ADD examples without needing to write assembly programs.
- Calculate the code size of consecutive fixed-width instructions and explain why the same count need not occupy the same bytes on another ISA.
- Explain how optional extensions and architecture profiles affect the software contract.
- Distinguish a native executable, a compatible rebuild and execution through a supported translation or emulation environment.
- Explain why RISC/CISC, frequency and instruction count alone cannot establish performance, energy efficiency or financial cost.

### 1.1 Readiness check

Attempt each question independently before reading its expected answer.

| Question | Expected answer / revisit |
|---|---|
| What is a machine instruction? | An encoding of an architectural operation and its applicable operands. Review lesson 05. |
| What is an ISA? | The software-visible hardware contract. Review lesson 04. |
| How does microarchitecture differ? | It is the organization implementing the contract. Review lessons 04 and 13. |
| What is an ABI? | A set of binary-level software conventions, including calling conventions and data layout. Review lesson 04. |
| What does `add x8,x6,x7` do in RV32I? | Writes the low 32 bits of the sum of x6 and x7 to x8. Review lessons 05–06. |
| How many bytes are in a 32-bit instruction? | Four bytes, because 8 bits = 1 byte. Review module 02. |
| Does RV32I maintain an integer NZCV or RFLAGS register? | No. Review lesson 03. |
| What determines CPU time in the model of lesson 10? | Dynamic instruction count × CPI / effective clock frequency, with matching measurement scope. |

Use 0 = cannot explain, 1 = guided or incomplete, 2 = independently correct with reasoning. Remediate missing ISA/ABI, arithmetic and byte-count knowledge before advancing. A high average does not compensate for a mistaken compatibility assumption.

### 1.2 Model and scope

The module's primary ISA is ratified RV32I v2.1. Its integer registers have XLEN=32; in this base-only model every instruction is four bytes, x0 reads zero, writes to x0 are discarded, and there are no general integer condition-code flags. PC denotes the byte address of the current instruction. Unless control flow changes, it advances by four. Integer arithmetic is modulo 2^32. Our Ripes functional lab uses the RV32 single-cycle configuration with optional extensions disabled.

The x86-64 and A64 examples in this lesson are **reading comparisons**, not instructions to run them in the RV32I simulator. Each comparison explicitly identifies the target and operand width. For A64, the examples use ordinary 64-bit X-register forms; for x86-64 they use conventional Intel syntax and ordinary 64-bit ADD forms, not special extension-specific variants. Any supplied binary bytes are for inspection, not native execution. The examples assume ordinary instruction completion without exceptions, and do not compare measured timings.

Master family distinctions and the basic compatibility decision now. Defer complete vector instruction sets, system instructions, exception/privilege mechanisms, compiler backend implementation, detailed ABIs and 32-/64-bit compatibility rules. Lesson 16 extends compatibility; later modules cover executable formats, runtime environments, accelerators, and quantitative performance measurement.

## 2. The contract, the implementation and the platform

### 2.1 Architecture family versus product

An ISA family groups related architectural contracts. x86-64 is the 64-bit x86 family (AMD64 and Intel 64 are common names); AArch64 is the 64-bit Arm execution state in which the A64 instruction set is used; Arm64/arm64 is frequently a platform or software-target label. RISC-V is an open standardized ISA family with base variants and extensions. These labels are not the names of a particular physical processor or a guarantee of its exact features.

A CPU product is an implementation with design choices: number of cores, clock frequencies, caches, execution units, pipeline organization, power constraints and other resources. Multiple vendors can implement an architecture. Even two processors of the same family can differ in supported optional architectural features. A model's exact supported instruction set must therefore be checked rather than inferred from its brand or family alone.

RISC-V's specification is open; a particular implementation may nevertheless be proprietary. An open ISA is not a promise that a chip, its firmware, its tools or all supporting intellectual property are open source or free of cost. Likewise, the commercial terms of one implementation tell you nothing by themselves about its throughput.

### 2.2 Software-to-hardware relationship

```text
                      Portable source / algorithm
                                  |
                      Choose target + toolchain
                 +----------------+----------------+
                 |                |                |
           x86-64 code        A64 code         RISC-V code
           + OS/ABI           + OS/ABI         + OS/ABI + extensions
                 |                |                |
           compatible         compatible       compatible
           x86-64 cores       AArch64 cores     RISC-V cores
                 |                |                |
           implementation     implementation   implementation
           resources/timing   resources/timing resources/timing
```

The three code paths are not a single machine-code binary. Portable source may also require platform-dependent changes, libraries and build tools. A compiler or assembler targets an ISA; a linker and platform conventions determine additional properties of the resulting artifact. These are different concerns even though a complete build coordinates them.

| Layer | Example question | Example answer |
|---|---|---|
| Source | What computation is required? | Add two integers. |
| ISA | How is that computation encoded and what state changes? | RV32I ADD writes its destination, modulo 2^32. |
| Microarchitecture | How are the instruction and dependencies processed? | Single-cycle or pipelined core; possibly out-of-order. |
| ABI/platform | How do separately compiled components cooperate? | Calling convention, data layout, executable environment. |
| Product/system | How much work can the system do in practice? | Measure relevant workloads, resources and constraints. |

## 3. RISC and CISC: historical intuition

### 3.1 Complex instruction set computer (CISC)

Historically, CISC instruction sets offer many instruction forms, addressing choices and operations that can combine multiple conceptual actions. For example, a conventional x86 arithmetic instruction can read a memory operand, combine it with a register and update a destination. Variable-length encodings can represent short common instructions compactly and allocate more bytes for complex operand descriptions. This does not mean every CISC instruction is complicated or slow.

A conceptual decoder must identify instruction boundaries, interpret opcode and operand fields, and determine the operation. For variable-length encodings, some fields are present only in selected forms. Actual high-performance implementations may use parallel decoding, caches of decoded operations and other optimizations. Complex architectural instructions may be decoded into one or more internal micro-operations. The internal representation is not the public instruction encoding.

### 3.2 Reduced instruction set computer (RISC)

Historically, RISC designs emphasize relatively regular instruction encodings and operations suitable for straightforward data paths. Load-store organization is characteristic of the base integer operations studied here: register arithmetic computes on register values or immediate constants, while separate instructions access memory. Regular field positions can simplify parts of operand selection and decoding. A program may need more architectural instructions for a particular operation than another ISA needs, but that is only one factor in performance.

RISC does not mean an ISA contains only a small number of instructions forever. Extensions can introduce many additional operations, and implementations can have sophisticated pipelines, speculation, renaming and multiple execution units. RISC-V also supports optional compressed instructions. Thus fixed-length base encoding does not mean all RISC instruction sets have only one length.

### 3.3 Why these are not performance categories

RISC and CISC describe broad historical tendencies, not mutually exclusive, mathematically defined implementation classes. Some modern x86 cores translate architectural instructions into smaller internal operations; modern A64 and RISC-V cores may use equally sophisticated scheduling machinery. Neither style promises one instruction per cycle, one internal operation per architectural instruction, particular frequency, core count, cost or energy efficiency.

```text
Architectural instruction stream (software-visible)
                       |
          fetch, decode, optional translation
                       |
          internal operations (implementation-specific)
                       |
            scheduling / execution / completion
                       |
             correct architectural effects
```

This conceptual path applies to sophisticated implementations of multiple ISAs; it is not a required pipeline or a claim that every instruction is split. The ISA defines what software can rely on. The implementation defines how to achieve it.

## 4. The three ISA families

### 4.1 x86-64 (AMD64 / Intel 64)

The 64-bit x86 architecture extends the x86 family. In ordinary 64-bit operation it includes 64-bit general-purpose register forms such as RAX, RBX and RCX, an instruction pointer RIP, and RFLAGS. Individual instructions may operate on smaller widths as well. The architecture has variable-length encodings with a maximum instruction length of 15 bytes. That is a maximum, not the length of every instruction.

An instruction may contain prefixes, opcode fields, register/memory operand selectors, displacement or immediate fields as required. Not all fields occur in every instruction, and field interpretation is instruction-specific. The following is a conceptual picture, not a universal exact bit layout.

```text
Optional prefix(es) | opcode-related fields | operand description | optional constants
                       actual format depends on the instruction
```

Many instructions support memory operand forms, but this does not mean arbitrary memory-to-memory arithmetic is allowed. For ordinary ADD, for example, the destination and source can be registers, or one can be memory subject to encoding rules; there is no ordinary ADD form with two independent memory operands. See the reading example in section 5.

x86-64 is used in desktop, workstation and server platforms, among other environments. Its presence alone does not establish whether a binary requiring an additional instruction-set feature is supported. An operating system and suitable libraries must also be present.

### 4.2 Arm AArch64 and A64

AArch64 is the 64-bit Arm execution state. A64 is its instruction set; A64 instructions use 32-bit encodings. General-purpose register operands commonly appear as X0–X30 for 64-bit values or W0–W30 for 32-bit values. Some encoding fields can refer to the stack pointer or zero register depending on the instruction; there is no general-purpose X31 register with ordinary X0–X30 semantics. PC-related behavior and NZCV condition flags are part of the architectural contract. Ordinary ADD without the S suffix does not update NZCV; ADDS is the flag-setting form.

A64 integer arithmetic typically uses registers or immediate operands, with explicit loads/stores for memory access. Regular four-byte instruction boundaries help establish where the next sequential instruction begins. Instruction width is not register width: a 32-bit encoded instruction can specify a 64-bit arithmetic operation.

AArch64 processors can be found in mobile, embedded, desktop and server platforms. Different vendors and product families implement different microarchitectures and may support different architectural features. A software label such as `arm64` identifies a target family, not all of the capabilities or software dependencies of that target.

### 4.3 RISC-V (RV32I / RV64I)

RISC-V specifies base integer architectures and optional extensions. RV32I has XLEN=32; RV64I has XLEN=64. Both I bases use 32-bit instruction encodings. The I base has 32 integer registers x0–x31, with x0 fixed to zero. Its integer branch comparisons use explicit operands rather than a general condition-code register like NZCV or RFLAGS.

RISC-V is modular. For example, M adds integer multiply/divide operations, while C provides compressed 16-bit instruction forms for selected common operations. The C extension changes the instruction-alignment constraints and permits a mix of lengths. Do not assume that every operation has a compressed form, or that the base-only simulator supports it. Other base variants and instruction-length extensions exist; the scope here is RV32I/RV64I and the C extension as introductory examples.

A profile defines a collection of architectural requirements for a target class; optional features and implementation/platform support can still matter. A bare label `RISC-V` does not specify the base width, profile, extension set or OS ABI. `RV64I` alone does not imply M or C. An executable requiring an unsupported instruction cannot assume native execution of that instruction merely because the target belongs to the same ISA family.

### 4.4 Required comparison matrix

| Feature | x86-64 (Intel 64 / AMD64 family) | Arm AArch64 (A64 ISA; often called arm64) | RISC-V (RV32I / RV64I) |
|---|---|---|---|
| Historical style | CISC | RISC/load-store | RISC/load-store |
| Instruction encoding | variable-length, up to 15 bytes per x86 instruction | A64 instructions 32 bits | base I instructions 32 bits; C extension permits 16-bit compressed encodings |
| Integer operand style | many instructions support register or memory operand forms | arithmetic generally register/immediate; explicit loads/stores | base arithmetic register/immediate, explicit loads/stores |
| Example state | general registers, RIP, RFLAGS | general registers, PC semantics, NZCV | x0–x31 in I base, PC; no base integer condition flags |
| Portability | ISA features + OS/ABI/extension checks | same checks; not x86 binary compatible | width, extensions, profile and OS/ABI checks |

The table describes the stated architectural forms. It is not a ranking of processor brands. It does not claim that every operation has the listed operand style, that every member of a family supports the same features, or that every implementation has the same clock frequency or CPI.

## 5. Worked reading comparison: addition

### 5.1 Same mathematical operation, different architectural rules

Read these supplied examples only. Assume source values 7 and 3 are already present in the specified registers, with the ordinary register ADD forms. The initial destination value is irrelevant for the first two instructions; it is an input for the last one.

| Target | Supplied assembly | Initial operands | Architectural result |
|---|---|---|---|
| RV32I | `add x8,x6,x7` | x6=7, x7=3 | x8=10 (32-bit) |
| A64 | `add x8,x6,x7` | X6=7, X7=3 | X8=10 (64-bit) |
| x86-64, Intel syntax | `add rax,rbx` | RAX=7, RBX=3 | RAX=10 (64-bit) |

Step by step:

1. RV32I reads x6 and x7, computes (7 + 3) mod 2^32, writes x8 and leaves the source registers unchanged. There is no general integer status-flag write. Under our base-only fixture, next PC=current PC+4.
2. A64 reads X6 and X7, computes (7 + 3) mod 2^64, writes X8 and leaves the sources unchanged. Ordinary ADD leaves NZCV unchanged. Next sequential instruction is four bytes later.
3. x86-64 reads RAX as both destination and first source and RBX as the second source. It computes (7 + 3) mod 2^64, writes RAX, leaves RBX unchanged and updates arithmetic status flags. For this result CF=0, OF=0, SF=0, ZF=0, AF=0 and PF=1 (the low byte 0x0A has even parity). The other RFLAGS bits are not being described. The next sequential RIP depends on the actual encoding length.

Do not identify RISC-V x8 with Arm X8 simply because their text looks alike. They are registers in different architectural namespaces, with different width in this example. In x86 syntax the destination is also a source for this ordinary two-operand form. Treating it as an independent third register would change the operation.

### 5.2 Representative machine-code encodings

The following encodings are valid for the named instruction forms. The x86-64 form is one possible encoding, not a unique byte string for all assemblers or equivalent forms. For the two 32-bit instruction words, the table shows the numerical word and its bytes in increasing address order in little-endian code artifacts. x86-64 is shown as an ordered byte sequence rather than as a fabricated fixed-width word.

| Target and instruction | Instruction word, if applicable | Bytes in increasing address order | Length |
|---|---|---|---:|
| RV32I `add x8,x6,x7` | `0x00730433` | `33 04 73 00` | 4 bytes |
| A64 `add x8,x6,x7` | `0x8B0700C8` | `C8 00 07 8B` | 4 bytes |
| x86-64 `add rax,rbx` | N/A | `48 01 D8` | 3 bytes |

For the RV32I example, recall lesson 05: rs2=7, rs1=6, rd=8, funct7=0, funct3=0 and opcode=0x33. The word is `7×2^20 + 6×2^15 + 8×2^7 + 0x33 = 0x00730433`. The A64 and x86-64 encodings are supplied for reading only; you do not need to memorize their fields or learn their assemblers.

Even if two ISAs use the same instruction length, the meanings of the bit fields and the architectural effects are not necessarily the same. An unrelated ISA might interpret the bytes differently or reject them. Therefore it would be unsafe to rely on direct binary reuse. We will not test this by executing foreign machine code on a host.

### 5.3 Boundary example: why operand width matters

Set the corresponding source values to 4,294,967,295 (`0xFFFFFFFF`) and 1. In the 64-bit examples assume the first value is zero-extended, not a sign-extended representation of −1.

| Target | Width | Unbounded sum | Stored result |
|---|---:|---:|---|
| RV32I ADD | 32 bits | 4,294,967,296 | `0x00000000` |
| A64 ADD (X registers) | 64 bits | 4,294,967,296 | `0x0000000100000000` |
| x86-64 ADD (RAX/RBX) | 64 bits | 4,294,967,296 | `0x0000000100000000` |

Derive the RV32I result by subtracting 2^32 from the mathematical sum. For 64 bits the sum is smaller than 2^64, so no unsigned wrap occurs. The mathematical carry out of 32 bits does not imply that the 64-bit instruction sets its 64-bit carry flag. In the x86-64 case CF=0, OF=0, ZF=0 and SF=0; A64 ordinary ADD does not change NZCV. RV32I has no integer flags to record. This is not a comparison of floating-point precision.

## 6. Instruction lengths and code density

### 6.1 Fixed-width example (required learning-notes exercise)

Assume five consecutive base RV32I instructions, no compressed extension and no intervening padding or data. Each uses 32 bits = 4 bytes.

$$
\text{code bytes}=5\times\frac{32}{8}=20\text{ bytes}.
$$

If the first instruction is at P=0x100, the five addresses are 0x100, 0x104, 0x108, 0x10C and 0x110. The byte interval is 0x100–0x113 inclusive; if execution is sequential, the next PC is 0x114. Static size is 20 bytes, whether those instructions execute once, many times in a loop, or not at all. The dynamic retired instruction count is a different quantity.

Five consecutive A64 instructions also occupy 20 bytes under the same no-padding assumptions. This equality does not imply identical encodings or identical work.

### 6.2 Variable-length example

Consider these three consecutive supplied x86-64 instruction encodings, assuming P=0x100 and sequential execution.

| Instruction | Bytes | Start address | Next sequential address |
|---|---|---|---|
| `add rax,rbx` | `48 01 D8` | `0x100` | `0x103` |
| `nop` | `90` | `0x103` | `0x104` |
| `add rax,1` | `48 83 C0 01` | `0x104` | `0x108` |

The total is 3 + 1 + 4 = 8 bytes. These examples use particular valid encodings; other encodings may be possible. For five unspecified x86 instructions, knowing only the count cannot establish their exact byte size. One theoretical upper bound from the 15-byte maximum is 75 instruction bytes, excluding padding and non-instruction data. Do not report 75 bytes as the actual size.

### 6.3 Compressed RISC-V example

In an illustrative RISC-V C-enabled stream, suppose five legal instructions have lengths 2, 4, 2, 4 and 2 bytes. This is a length calculation, not an assertion that arbitrary mnemonics can be encoded with those sizes. Total size = 14 bytes. At P=0x100, the addresses are 0x100, 0x102, 0x106, 0x108, 0x10C; the end-exclusive address is 0x10E. The base-only simulator uses four-byte instruction alignment and is not to be used for this mixed stream.

Compared to a hypothetical five-instruction 20-byte representation of the same work, the code-byte reduction is (20−14)/20 × 100 = 30%. Smaller code can reduce instruction-fetch traffic or improve cache residency in some workloads, but actual benefit depends on implementation, access patterns and the required operation mix. Code density is not a direct measure of runtime, total executable size, memory capacity or energy use.

## 7. Explicit memory operations versus memory operand forms

Suppose a program needs the sum of a register value 7 and an aligned memory word containing 3, and wants a register result. In the RV32I teaching model, let x5 contain an authorized synthetic data address B, x6=7 and M32[B]=3. Read the supplied pair:

```asm
lw x7,0(x5)
add x8,x6,x7
```

The load writes x7=3; the add writes x8=10. The memory word remains 3. No data-memory access is needed by the ADD itself. In A64, comparable scalar integer work may use a load and an arithmetic instruction. In ordinary x86-64 Intel syntax, `add rax,[rbx]` can read a memory operand and update RAX. With RAX=7, RBX pointing to an authorized 64-bit operand of value 3, the register result is 10 and the memory operand is not changed. Note the differing operand width and destination. This is a conceptual comparison of operation styles, not a claim of instruction-for-instruction equivalence or a recommendation to access host memory.

```text
Load-store example                      Memory operand example
 register base --> memory read           register address --> memory read
                       |                                      |
                   temp register                  arithmetic with destination
                       |                                      |
 register value --> arithmetic --> rd                destination register update
```

One architectural instruction may use several internal activities. Consequently fewer architectural instructions do not guarantee fewer cycles. Conversely a regular load-store encoding does not guarantee the fastest execution. Compiler optimization can change the instruction count and order under the applicable architectural rules.

## 8. What determines performance and engineering suitability?

Use the measurement discipline from lesson 10. For a specified CPU execution interval with matching counts and constant or consistently calculated effective frequency:

$$
t = \frac{N\times CPI}{f}.
$$

Instruction count N depends on the program, compiler and target. Effective CPI depends on implementation, instruction mix, dependencies, memory stalls, branch behavior and available execution resources. Frequency f depends on the implementation and operating conditions. Comparing these quantities separately without measuring useful work is not a valid architecture ranking.

### 8.1 Two implementations of the same RV32I ISA

Suppose two compatible cores execute the same 120 million retired instructions and produce the same correct output. Assume the following constructed performance values, not measurements.

| Metric | Core A | Core B |
|---|---:|---:|
| Retired instructions | 120 million | 120 million |
| Frequency | 2 GHz | 1.5 GHz |
| CPI | 2.0 | 1.2 |
| Total cycles | 240 million | 144 million |
| IPC | 0.5 | 5/6 ≈ 0.8333 |
| CPU time | 0.120 s | 0.096 s |

Core A takes 240×10^6 / (2×10^9) = 0.12 s. Core B takes 144×10^6 / (1.5×10^9) = 0.096 s. For this interval, B has a speedup of 0.12/0.096 = 1.25× and execution-time reduction of 20%. B has lower clock frequency but also fewer cycles per instruction. The same ISA does not make the cores equally fast. Do not extrapolate these invented numbers to any existing product.

### 8.2 Different instruction counts across targets

For two hypothetical builds doing the same useful work with correct output, assume target A retires 100 million instructions at CPI 2 and 2 GHz; target B retires 150 million at CPI 1 and 2 GHz. Target A takes 0.10 s, target B 0.075 s. B executes 50% more instructions but completes in 25% less CPU time in this model. The example does not assign either case to an ISA family. It demonstrates why an instruction count alone cannot be used as a cross-ISA performance metric.

### 8.3 Trade-offs and workload dependence

| Design dimension | Potential benefit | Constraint or possible cost |
|---|---|---|
| Regular encoding | More predictable instruction boundaries and fields | Some operations require additional instructions or extension formats. |
| Compact encoding | Less instruction storage or fetch traffic | Decoding may need additional length or field handling. |
| Memory operand forms | Can express selected computations in fewer architectural instructions | Still requires memory access and execution resources. |
| Optional extensions | Specialized capabilities for appropriate workloads | Software must target and check the supported feature set. |
| More issue resources | Potentially higher utilization and IPC | Area, power, validation and dependency constraints. |
| Mature software ecosystem | More readily available tools and libraries for a particular workload | Availability and maintenance depend on the target and software vendor. |

No universal winner follows from this matrix. Energy per task requires measured power integrated over time and a defined task; lower power alone is not proof of lower energy if the workload runs longer. Cost per useful task depends on pricing, execution time, concurrency, software support and operational constraints, not merely the ISA name. Detailed benchmarking and cost modeling are deferred.

## 9. Native execution and binary compatibility

### 9.1 Why source portability is different from binary portability

A portable algorithm can be translated into code for multiple architectures. A compiled native executable contains architecture-specific machine instructions and platform-level conventions. It may also depend on dynamic libraries, the operating system's system-call interface and specific optional instruction features. The fact that two systems run Linux does not mean all of their native binaries are interchangeable.

Consider an ordinary Linux x86-64 native executable and a Linux arm64 machine. The machine does not natively implement the executable's x86-64 instructions simply because both environments use Linux. A compatible AArch64 rebuild, or a supported translation/emulation environment with the necessary OS/ABI and dependencies, is required. Whether a particular translated program actually works or performs adequately must be verified; do not assume the existence or completeness of translation.

```text
Candidate binary + host specification
                   |
        Determine ISA / mode / features
                   |
      Are required instructions supported natively?
           | Yes                 | No / unknown
           v                     v
      Check OS/ABI         Obtain supported translation
      and libraries        or compatible build; otherwise
           |               not native / unresolved
           v
      Potentially runnable only after authorized validation
```

An unknown requirement is not evidence of either compatibility or incompatibility. State what information is missing. Even if ISA support is confirmed, the application can fail because of platform dependencies, privileges or configuration. This is a preliminary reasoning exercise, not a full deployment procedure.

### 9.2 Worked compatibility cards

| Candidate and target | Provisional conclusion | Reason / additional check |
|---|---|---|
| Linux x86-64 executable → Linux arm64 host | Not directly native | Need a compatible rebuild or supported translation/emulation. |
| Linux arm64 executable → Linux arm64 host | Potentially native, not guaranteed | Check supported features, OS ABI and libraries. |
| RV64IM executable → platform known to support only RV64I | Not guaranteed native for required M instructions | M must be supported or an appropriate alternative provided. |
| Two RV32I cores with the required features | Same supported base instruction semantics | Their microarchitectures can yield different timing; platform/ABI still matters for a complete binary. |
| AArch64 executable requiring an unspecified additional feature → host labeled arm64 | Unknown feature compatibility | Identify the exact feature requirements and host capabilities. |

### 9.3 Deployment artifact example

A container image contains a user-space filesystem and may include native executable code and compiled libraries. A container does not automatically translate machine instructions. A multi-platform image can have separate architecture-specific variants; a platform-aware runtime can select a suitable variant, or an explicitly configured translation environment may support another architecture. For now, compare the target labels `linux/amd64` and `linux/arm64`; do not build, pull or execute containers in this lesson. Container and executable mechanics are deferred to later DevOps and runtime study.

## 10. Engineering relevance

### 10.1 Backend and distributed systems

A service may move from one CPU family to another when cloud hardware or deployment targets change. Its application code might be portable, yet its packaged binary or a native dependency might not be. An engineer must inspect artifact targets, required architecture features and dependency availability. Compare the same useful request workload with the same correctness criteria before drawing performance conclusions.

### 10.2 Data engineering and AI systems

Data pipeline libraries and ML inference runtimes often include native components, even when the main application is written in a high-level language. A Python script may remain unchanged while a compiled extension requires a platform-specific build. Data preprocessing, tokenization, scheduling, memory movement and inference orchestration may run on CPU cores. The CPU's ISA affects which binaries and instruction features can be used, while core organization, memory behavior and application design affect throughput.

For a cloud or edge AI deployment, the relevant engineering questions are: does the target support the software artifact and its dependencies; what accelerator/runtime support is needed; what are workload latency, throughput, memory, energy and cost constraints? A CPU architecture label does not establish accelerator compatibility or neural-network precision. Keep those questions separate.

### 10.3 Procurement and architecture selection

Select requirements before selecting a processor family. Compare available runtimes, supported build targets, device integration and operational constraints. Evaluate representative workloads using comparable measurement boundaries. Architectural families are meaningful technical categories for binary contracts, but not enough to rank cloud instances or hardware vendors. Do not infer performance from an open specification or commercial licensing model alone.

## 11. Guided learning activities (read and reason; no programming)

### Activity A — Build an architecture comparison card

Use the required comparison matrix and official architecture manuals identified in the module source register in `README.md` (R1/R2 and R9–R11). For each family, record the exact ISA/mode, encoding width or range, typical integer operand style, example architectural state and an optional-feature caveat. Mark each source fact S with its reference ID, version or section in `learning-notes.md`. If a manual or section is not accessible, mark U with the reason and do not claim it was checked. Do not memorize a complete instruction catalog or copy the source text as evidence of independent understanding.

### Activity B — Read the supplied ADD instructions

Cover the answers in section 5. For each instruction, identify destination, source values, operand width, mathematical result, affected flags (or N/A) and next sequential instruction address for the supplied encoding starting at 0x100. Compare your predictions against the tables. Expected next addresses are 0x104, 0x104 and 0x103 respectively. Explain why the first two identical spellings still have different machine-code bytes.

### Activity C — Calculate and annotate instruction lengths

Complete the learning-notes prompt independently: five consecutive RV32I instructions occupy 20 bytes with C disabled. Draw the five instruction start addresses at a new P, and distinguish static size from dynamic execution count. Compare with the variable-length example, and explain why a byte count cannot be obtained from the count alone on x86-64. Choose a new five-length sequence using legal illustrative C-enabled lengths of 2 and 4 bytes and calculate its end-exclusive address.

### Activity D — Preliminary deployment compatibility

Use the five cases in section 9.2. For each, record the target ISA, required features, OS/ABI evidence, missing information, provisional decision and acceptable next step. Do not download or execute any foreign binary. Explain the difference between native execution and translation. As a further scenario, assume an x86-64-only Python native extension is packaged in a Linux application intended for arm64; explain why the Python source being unchanged does not establish compatibility.

### Activity E — Performance reasoning

Recompute section 8.1 with exact units and demonstrate both CPI and IPC. Then alter Core B's CPI to 1.5 at the same 1.5 GHz. B's cycles become 180 million and time becomes 0.12 s, tying A under the stipulated model. Explain why identical elapsed CPU time does not imply identical power, energy or core organization. Mark all supplied data S (synthetic) and calculations D, not O.

## 12. Common misconceptions and corrections

| Misconception | Correct reasoning |
|---|---|
| RISC always runs faster than CISC. | Runtime depends on the actual implementation, workload and execution conditions. |
| CISC instructions are always long and slow. | x86 instructions vary in length and behavior; internal processing is implementation-specific. |
| A 64-bit A64 instruction is 64 bits long. | A64 instructions are 32-bit encodings; an X-register operation can manipulate 64-bit data. |
| RISC-V always has four-byte instructions. | The base I model uses four bytes; optional C permits selected two-byte forms. |
| x8 in RISC-V and Arm means the same architectural register. | The names belong to different ISA contracts, with distinct widths and encodings here. |
| Every ADD updates flags. | RV32I has no general integer flags; ordinary A64 ADD leaves NZCV unchanged; ordinary x86 ADD updates arithmetic flags. |
| A container makes foreign machine code native. | It packages software; a compatible variant or supported translation is still needed. |
| Open ISA means every CPU is open-source hardware. | The standard and the implementation's intellectual property are distinct. |
| A supported ISA ensures a complete application will run. | OS/ABI, optional features, libraries and environment must also match. |
| One machine instruction always becomes one micro-operation. | Internal operations may split or fuse depending on the implementation. |

## 13. Independent practice

Attempt these before opening the answer key. Label each architecture and assumption. Do not assemble or execute cross-ISA examples as native host code.

1. Define ISA, microarchitecture, ABI and processor product in your own words. Give one example of each.
2. Draw software targeting the three ISA families with separate implementation choices. Explain why A64 and RV32I having four-byte base instructions does not establish binary compatibility.
3. What are the historical meanings of RISC and CISC? Explain one encoding and one operand-style tendency, then provide a counterexample to a rigid classification.
4. For `add x8,x6,x7` in RV32I and A64, let source values be 12 and 5. For `add rax,rbx`, let RAX=12, RBX=5. Identify destinations, widths, results and flag effects.
5. With base-only RV32I and no padding, seven instructions start at P=0x200. Calculate total bytes, all start addresses and the next sequential address after the last instruction.
6. An x86-64 listing has supplied instruction lengths 3, 1, 4 and 6 bytes. Calculate total size and start addresses from P=0x300. Why is the number of instructions alone insufficient?
7. A hypothetical C-enabled RISC-V stream has legal instruction lengths 2, 2, 4, 2 and 4. Compare byte count with five base-only instructions. Calculate percentage reduction relative to the base-only count.
8. Interpret `lw x7,0(x5)` followed by `add x8,x6,x7` when x5=B, x6=8, M32[B]=11. What changes? Explain how an ordinary x86 register-plus-memory ADD can express a similar computation but is not necessarily a one-cycle operation.
9. A binary requires RV64I plus M, but host features beyond RV64I are unknown. Is compatibility proven? What additional evidence is required?
10. Classify a Linux x86-64 binary on a Linux arm64 system; explain the possible role of a rebuild, translation and platform dependencies.
11. Two same-ISA cores retire 60 million instructions. A has CPI=2 and 2 GHz, B has CPI=1 and 1.5 GHz. Calculate cycles, IPC, CPU times, B's speedup and time reduction relative to A.
12. A colleague says that a CPU family is universally cheaper for AI inference because it is RISC. Explain why this inference fails and specify at least three pieces of workload or deployment evidence required instead.

### 13.1 Answer key

1. ISA is the software-visible operation and state contract (e.g. RV32I ADD); microarchitecture is how it is implemented (e.g. five-stage core); ABI is a binary software convention (e.g. calling convention); product is a concrete implementation with specified resources. These categories overlap in documentation but answer different questions.
2. Source targets separate compiled artifacts for x86-64, A64 and RISC-V, and each can have multiple compatible implementations. Instruction width does not specify opcode values, field semantics or register state. The diagram in section 2 is one valid organization.
3. Reduced and complex instruction set computer, respectively. Regular encodings and explicit loads/stores are characteristic of the RISC examples; variable encodings and memory operand forms occur in x86. RISC-V C supports shorter encodings; modern implementations of either style can be sophisticated. No universal speed ranking follows.
4. Both destination-first three-register examples write 17 to x8/X8, respectively modulo 2^32 and 2^64; RV32I flags N/A, A64 ADD leaves NZCV unchanged. x86 writes 17 to RAX at 64 bits and updates its arithmetic flags (CF=0, OF=0, SF=0, ZF=0, AF=1, PF=1 for low byte 0x11). Source registers remain unchanged except for RAX, which is also the destination in the x86 example.
5. 28 bytes; 0x200, 0x204, 0x208, 0x20C, 0x210, 0x214, 0x218; next PC=0x21C.
6. 14 bytes; starts 0x300, 0x303, 0x304, 0x308; end-exclusive 0x30E. Different instruction forms have different lengths, so the actual encoding sequence matters.
7. 14 bytes versus 20 bytes; 6 fewer bytes, 30% reduction relative to 20. This does not establish a runtime gain.
8. x7 becomes 11, x8 becomes 19, x5 and x6 are unchanged and M32[B] remains 11. PC advances by eight in the supplied base model if executed sequentially. Memory-operand ADD still requires memory data and arithmetic resources; timing depends on the implementation and memory behavior.
9. No. Check whether M is supported (and required instructions are legal in the selected mode), then the platform, ABI, libraries and other dependencies. Mark unknown if feature evidence is missing.
10. Not directly native. Use an appropriate arm64 build or a supported translation/emulation environment if available. The OS name alone is insufficient; verify software dependencies and actual behavior in a safe environment.
11. A cycles=120 million, IPC=0.5, time=0.06 s. B cycles=60 million, IPC=1, time=0.04 s. Speedup=1.5×; time reduction=(0.06−0.04)/0.06=1/3≈33.33%. Same ISA does not mean same time.
12. ISA style alone does not give useful-work throughput, energy, pricing or compatibility. Evidence could include supported model runtime and native dependencies, comparable inference requests/s and latency distributions at the required accuracy, memory capacity, actual cloud price and energy per completed task. Do not confuse CPU compatibility with accelerator support.

## 14. Mastery gate and remediation

Complete the following fresh tasks independently, without the worked solutions. Use the module's 0/1/2 scale. All four must score 2; a compatibility or evidence-integrity misconception must be remediated, not averaged away.

| Task | Required demonstration for score 2 |
|---|---|
| M1 — Compare families | Produce a three-family card with at least four accurate distinctions (encoding, operands, state/flags, compatibility); qualify the historical labels. |
| M2 — Read instructions | Given RV32I and A64 `add x8,x6,x7` and x86 `add rax,rbx`, explain destination roles, width, flag behavior and why text or width alone does not establish compatibility. |
| M3 — Compute and reason | Eight base RV32I instructions start at 0x400. Calculate byte count and next sequential address; explain why eight x86 instructions have no uniquely inferable size. Compare two same-ISA cores using fresh supplied data: 90 million instructions, A at CPI 2 and 3 GHz, B at CPI 1 and 2 GHz. |
| M4 — Compatibility and trade-offs | Classify Linux x86-64 code on Linux arm64 and RV64I code requiring an optional extension on a host with unknown feature support. Explain why no universal RISC/CISC speed, cost or energy ranking follows. |

**Mastery check answers (read after attempting):** M1: at minimum the four distinctions in section 4.4 with appropriate qualifications. M2: three-operand RV32I/A64 versus the specified two-operand x86 form; 32/64/64-bit data, N/A/unchanged/updated arithmetic flags; different encodings and contracts. M3: 32 bytes, next PC=0x420; x86 size depends on actual instructions. A cycles=180 million and time=0.06 s; B cycles=90 million and time=0.045 s; speedup=4/3≈1.333×, 25% less CPU time. M4: first not native; second unknown until the required feature and platform support are established. Need measured workload and relevant cost/energy evidence.

If M1 fails, revisit the matrix and redraw the diagram from memory. If M2 fails, revisit lessons 03–06 and section 5; use new source values and state the exact widths and flag rules. If M3 fails, revisit lesson 10 and compute a new example with six base instructions, then a two-core comparison with changed counts and frequency. If M4 fails, reconstruct the compatibility decision diagram and classify a new platform pair without assuming missing features. Reattempt the failed skill with a different example and record the correction before advancing.

## 15. Learning notes and handoff

Create one independent entry in [learning-notes.md](learning-notes.md) for this lesson. Include your own definition of ISA family and RISC/CISC; the three-family diagram; the five-instruction byte-count calculation; a counterexample to architecture-based speed ranking; your first independent answer and corrected reasoning; and one downstream engineering connection. Record source facts with source-register IDs and applicable versions/sections, synthetic inputs S, derived results D, actual observations O only if you obtained them and can link evidence, or U with reason. No live processor observation is required here. Do not copy the answer key as learner evidence.

Completion checklist:

- [ ] I can distinguish ISA families from processor products and microarchitecture.
- [ ] I can compare x86-64, A64 and RV32I/RV64I using at least four accurate distinctions.
- [ ] I can interpret the supplied ADD examples, including the operand roles and flags.
- [ ] I can compute base instruction lengths and explain variable-length and compressed cases.
- [ ] I can identify missing ISA features and OS/ABI requirements without claiming unsupported compatibility.
- [ ] I can explain why performance, power, energy and cost must be evaluated for a workload.
- [ ] I completed the four mastery tasks independently at score 2 and corrected all errors.

Next lesson: [16-32-bit-64-bit-and-instruction-set-compatibility.md](16-32-bit-64-bit-and-instruction-set-compatibility.md). It builds on the architecture-family comparison to examine register width, instruction length, address-space capacity, pointer/ABI distinctions and conditional compatibility. Do not start the next lesson until you can independently explain this lesson's four mastery tasks.
