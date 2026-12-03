# 02 — High-Level Languages, Assembly and Machine Language

## 1. Lesson identity and purpose

| Curriculum level | Original designation |
|---|---|
| Discipline | `01-Computer Fundamentals/` |
| Stage | `01-Computer & Digital Foundation/` |
| Category | `C03-Operating Systems, Runtimes and Virtualization/` |
| Module | `12-Programs-Languages-and-Runtime-Foundations/` |
| Current file | `02-high-level-languages-assembly-and-machine-language.md` |
| Technical depth | Foundational: understanding and tracing representations |

In the previous lesson, you learned to distinguish an algorithm, a stored program, data, instructions and a running process. You now need to understand how the same computational intention can be represented at different levels of abstraction.

**Central question:** How can a statement that a human understands eventually cause a processor to perform an operation using machine instructions?

This lesson teaches the relationships between high-level programming languages, assembly language and native machine language. It also introduces why a program prepared for one processor architecture may not run natively on another, even if both computers can perform the same mathematical operation.

You are learning to read and reason about representations, not to write real assembly programs, build compilers or manually encode real processor instructions. Those activities require additional knowledge and are not prerequisites for this module.

### 1.1 Prerequisites and readiness

Recall the following from earlier modules. These are conceptual prerequisites, not a requirement to memorize all the details of those modules.

| Earlier module or lesson | Knowledge to retrieve |
|---|---|
| `02-Number-Systems-and-Digital-Data-Representation/` | Bits, bytes, binary and hexadecimal place value; encoding is a convention. |
| `03-Digital-Logic-and-Computer-Building-Blocks/` | Logic operations, registers, ALU and state transitions. |
| `04-CPU-Organization-and-Instruction-Execution/` | ISA, opcodes, operands, registers, memory access, fetch/decode/execute and microarchitecture. |
| `01-programs-data-and-instructions-mental-model.md` | Program versus process; instructions versus data; computation and changing state. |

Before continuing, answer these four questions:

1. What decimal number does binary `00000101` represent when interpreted as an unsigned integer?
2. What is the difference between a register and a memory location?
3. What does the CPU execute when a normal native program runs?
4. Does opening a source file in a text editor execute the program described by that file?

Check: 5; a register is processor-accessible architectural storage while memory locations belong to an addressable memory space; native machine instructions; no. Revisit the relevant prerequisite if you cannot explain your answer. The rest of the lesson supplies a short refresher rather than repeating the entire CPU module.

### 1.2 Learning objectives

By the end of this lesson, you should independently be able to:

- Describe high-level languages, assembly language and machine language in simple technical terms.
- Identify source statements, mnemonics, operands, instruction encodings and data values in examples.
- Explain what abstraction hides and why programmers use different representations.
- Distinguish an instruction set architecture (ISA) from its implementation (microarchitecture).
- Trace a small, fictional instruction sequence through register and memory state changes.
- Explain the conceptual role of language implementations and assemblers in connecting representations.
- Explain why a source statement need not translate to one machine instruction.
- Distinguish source portability from native binary compatibility, particularly for x86-64 and ARM64.
- Separate a conceptual trace, a mathematical prediction and an actual runtime observation.

## 2. Fundamental mental model — one intention, different representations

Imagine that you want a computer to add two quantities: 7 and 5, and retain the result.

At the level of the problem, you care that the result is 12. You do not necessarily care which processor register holds 7, which encoded instruction performs the addition or where the result is stored temporarily.

A computer system, however, must eventually perform concrete operations. The representation used to describe an operation changes depending on the layer at which you are working.

| Level | Example | What it expresses |
|---|---|---|
| Computational intention | Add two quantities and retain the result. | The desired behavior. |
| High-level expression | `total = a + b` | Addition and assignment using names and language rules. |
| Assembly-like representation | `LOAD R1, a`; `ADD R1, b`; `STORE total, R1` | Explicit operations involving a register and memory, in a fictional instruction set. |
| Native machine instructions | Encoded bit patterns for those operations in the same fictional ISA. | Operations and operands in a format that a compatible processor can decode. |
| Hardware implementation | Register reads, arithmetic, memory operations and state changes. | How a processor implements the required instruction behavior. |

The last three rows describe an illustrative native execution route. They are not a claim that Python or another particular language must translate the expression to those three instructions. A runtime may execute intermediate instructions, call other native code, or produce native instructions dynamically.

### 2.1 What is abstraction?

An **abstraction** is a model or interface that lets you work with selected properties of something while hiding details that are not needed at the current level.

For example, the expression `a + b` lets you reason about the values and the addition operation without naming a CPU register or specifying the machine instruction encoding.

The hidden details do not disappear. They are handled by the language implementation, supporting software or hardware, depending on the execution route.

```text
 More human-oriented description

       High-level program
              |
              | translation or runtime implementation
              v
       Lower-level representation(s)
              |
              | native code generation or execution of runtime code
              v
       Native machine instructions
              |
              | hardware implementation
              v
       Changes to machine state

 More hardware-oriented description
```

This is a conceptual abstraction ladder, not a mandatory pipeline with identical stages for every language. Assembly text is a useful way to represent native instructions, but a compiler may emit machine code without saving a separate assembly text file. A runtime may execute native instructions that implement an abstract instruction rather than generate native code for every source expression.

### 2.2 Analogy and its limits

A customer orders a meal by name, a recipe specifies preparation steps, and a cook performs physical actions. Each representation serves a different purpose. Ordering a meal does not require specifying the temperature of every pan at every moment.

Likewise, a high-level program can express an operation without describing all hardware actions. However, a recipe is not literally an ISA and a cook is not a CPU. Programming languages, machine instructions and their implementations have much more precise rules than a human conversation.

## 3. High-level programming languages

### 3.1 What is a high-level language?

A high-level programming language expresses computations using abstractions that are generally closer to the problems programmers solve than to a particular processor's instruction encoding. Python, C, Java and JavaScript are examples, though their abstractions and typical implementation strategies differ. C is relatively close to hardware compared with Python, but it still provides a source-language abstraction above a particular machine instruction set.

Common abstractions include names, expressions, conditions, repeated operations, functions and structured data. These let programmers express what should happen and, when necessary, control how the computation is organized without manually encoding each CPU operation.

Consider this small Python program. It is provided for reading, not as a requirement to learn Python syntax in advance.

```python
a = 7
b = 5
total = a + b
print(total)
```

Read the lines as follows:

1. Associate the name `a` with the integer value 7.
2. Associate the name `b` with the integer value 5.
3. Evaluate the addition and associate `total` with the resulting value 12.
4. Request that the value be displayed using the program's output mechanism.

Expected output when this complete program runs normally:

```text
12
```

The source describes computation and output. It does not say which CPU registers must be used, how the integer objects are represented internally, how the implementation performs addition or which native instructions will implement the output operation.

### 3.2 Syntax and semantics

Two terms are important when reading any programming language:

- **Syntax** is the set of rules that determines how valid program text is formed.
- **Semantics** describes the meaning or behavior of valid program constructs.

The expression `a + b` has a recognizable textual structure. Its meaning depends on the programming language and the values involved. In the example above, `a` and `b` refer to integers, so it represents integer addition. In Python, adding two strings instead performs concatenation. Therefore, seeing a plus sign does not tell you which native arithmetic instruction will execute.

Do not assume that a source-language variable is always a single fixed location in physical RAM. A name may be implemented through registers, memory, language runtime objects or optimized representations. The precise implementation is not determined by the spelling of the name.

### 3.3 Why high-level languages matter

High-level languages make programs easier to express, modify, test and communicate. A data engineer can describe a transformation, and an AI engineer can call a numerical operation, without encoding every CPU instruction involved.

Abstraction also has trade-offs. Some languages and implementations require additional runtime services, such as type handling or memory management. Others give programmers more direct control over representations and resource use. The actual performance depends on the workload, implementation, generated code, libraries and hardware; a language's abstraction level is not a universal speed ranking.

### 3.4 Source code is not automatically native code

Source code is a representation of a program under a source language's rules. Its characters can be stored as bytes in a file. Those text bytes are not automatically the processor's native instructions for the operation described by the text.

For ordinary Python execution using CPython, a runtime compiles Python source into an internal bytecode representation and evaluates it using its implementation. The CPU executes native instructions of the implementation and other native code involved. Other Python implementations may use different techniques.

For a typical native C build, a compiler toolchain can produce target-specific machine instructions. Detailed distinctions between compiler, assembler and interpreter belong to lesson 03; native build artifacts and their loading belong to lessons 04–05; bytecode and JIT mechanisms belong to lesson 06.

## 4. Assembly language

### 4.1 What is assembly language?

Assembly language is a textual, symbolic representation closely associated with a processor instruction set. It uses recognizable operation names and operand notation rather than requiring programmers to read raw instruction bits directly.

An **instruction mnemonic** is a symbolic operation name, such as `ADD`. An **operand** identifies a value, register, immediate constant or memory reference involved in an operation, according to the ISA and assembly syntax.

For example:

```text
ADD R1, b
```

In the fictional ISA used throughout section 6, this means: read the value in register R1, add the value at the data memory location named `b`, and replace R1 with the result.

This particular syntax and operand behavior are defined for the teaching model only. A real ISA may require a separate load of `b` into a register before performing register-to-register addition. Other real ISAs may allow certain arithmetic instructions to read a memory operand. Do not transfer this syntax directly to an assembler.

### 4.2 Elements of assembly notation

| Element | Meaning | Fictional example |
|---|---|---|
| Mnemonic | Symbolic name for an instruction operation. | `ADD` |
| Register operand | Names a processor register. | `R1` |
| Memory reference | Identifies an address or a symbolic location that can be resolved to an address. | `b` |
| Immediate operand | A literal constant represented by an instruction field or related encoding. | A hypothetical instruction adding the constant 5. |
| Label or symbol | A name associated with a location or other value used when translating code. | `total` |

Real assembly files can also contain comments, directives and pseudo-instructions. A directive can guide the assembler rather than become a CPU instruction. A pseudo-instruction is a convenient notation that the assembler can translate into one or more actual instructions. Consequently, assembly source lines and machine instructions are not universally in a one-to-one relationship.

### 4.3 What does an assembler do?

An assembler processes assembly source and produces encoded instruction bytes, often in an object file with additional metadata that later build stages can use. It must understand the selected instruction set and assembly conventions. Some symbolic references may require later resolution.

```text
Assembly notation                 Encoded instruction(s)
    ADD ...        -- assembler -->  bit pattern(s)
```

This arrow illustrates the translation of an instruction representation, not the execution of the addition. The assembler does not normally execute every application instruction as it translates it. The resulting bytes can participate in a runnable program after any necessary build and loading steps.

The reverse activity, interpreting native instruction bytes as assembly-like text, is called **disassembly**. That interpretation requires the correct architecture and instruction boundaries. It does not necessarily reconstruct original source-level names, comments or program structure. You will not use a disassembler or inspect arbitrary binaries in this lesson.

### 4.4 Why assembly is useful

Assembly gives systems engineers a view closer to the processor's defined instruction behavior. It is useful for understanding compiler output, diagnosing architecture-specific problems and investigating low-level performance. Specialized engineers may use it in embedded development, operating systems or optimized libraries.

The trade-off is that assembly is more architecture-dependent and usually less convenient for expressing large applications. Correctness requires careful reasoning about instruction behavior, storage, control flow and the surrounding binary interfaces. Most AI application development does not require handwritten assembly.

## 5. Machine language and processor architecture

### 5.1 What is machine language?

Native machine language consists of encoded instructions that a processor can decode and execute according to the instruction set it supports. The instructions are represented by bits. Binary and hexadecimal notation are two ways humans can display those bits.

A processor does not need an English word such as `ADD` to perform addition. Its instruction decoder interprets a valid encoding as an instruction operation with particular operand information. Depending on the instruction, the processor may read registers, access memory, calculate a result, update architectural state or change control flow.

An **opcode** identifies an operation or contributes to identifying it together with other encoding fields. Instructions may contain register fields, constants, offsets or other information. Real ISAs differ in their encoding layouts, instruction lengths and decoding rules; not every instruction has the same field structure.

### 5.2 Bits, bytes and context

The pattern `00000101` is eight bits. As an unsigned integer, it represents 5. As part of an instruction stream, its meaning depends on the selected ISA, surrounding instruction bytes and instruction boundary. As text in a file, the eight characters `00000101` themselves have character encodings.

These are three distinct cases. The appearance of a binary number on a page does not make it executable machine code. Likewise, hexadecimal is a display notation, not a separate type of processor instruction.

### 5.3 How the processor uses native instructions

Recall the fetch/decode/execute mental model from module 04:

```text
 Instruction bytes in the executing program's memory mapping
                        |
                        v
             Fetch using instruction address
                        |
                        v
              Decode instruction encoding
                        |
                        v
          Perform the instruction's required operation
                        |
                        v
          Update architectural state / select next instruction
```

In a real processor, these activities may overlap, use caches, split instructions into internal operations or execute parts speculatively. The diagram represents logical instruction behavior, not an exact hardware timing trace. Memory reads need not go directly to physical DRAM; the memory hierarchy can satisfy them.

### 5.4 ISA versus microarchitecture

The **instruction set architecture (ISA)** is the software-visible architectural contract of a processor family. It specifies supported instructions and their behavior, architectural registers, encodings and other relevant rules.

The **microarchitecture** is a particular hardware design that implements an ISA. It determines many details of how instruction behavior is realized, such as pipeline organization, execution units and cache structures.

```text
          Native instructions targeting a supported ISA
                               |
                    ISA: architectural contract
                    /                          \
                   v                            v
          Microarchitecture A            Microarchitecture B
          implementation design          implementation design
```

Two compatible processors can execute the same supported instruction sequence and provide the specified architectural behavior while using different internal mechanisms and taking different amounts of time. Compatibility also depends on required ISA extensions and relevant system conditions. Identical ISA family names alone do not establish every available feature.

### 5.5 Examples of native instruction sets

| ISA family or execution architecture | Foundational example of use |
|---|---|
| x86-64 (also commonly called AMD64) | Many desktop, laptop and server processors. |
| ARM64 (AArch64 execution state, using the A64 instruction set) | Many mobile devices, personal computers, servers and embedded systems. |
| RISC-V | Processors implementing RISC-V base instruction sets and applicable extensions, including embedded and other systems. |

The same high-level arithmetic intention can be implemented on all three. Their instruction encodings and architectural register conventions are not interchangeable. For example, x86-64 instructions use variable-length encodings, whereas A64 instructions have a fixed 32-bit instruction length. This does not mean A64 arithmetic is automatically faster or slower than x86-64 arithmetic. Encoding length is only one property of an ISA.

A 64-bit architecture designation is not a statement that every instruction is 64 bits long. Do not confuse register/data width, address width and instruction encoding length.

## 6. Worked example — trace an addition across the abstraction ladder

This section defines an original **fictional educational ISA**. All mnemonics, registers, data addresses and encoded instruction words below belong to this made-up model. They are not x86, Arm, RISC-V or actual compiler output. Do not run them as commands or machine code.

### 6.1 Define the intended operation

Given two small integer values, `a = 7` and `b = 5`, calculate their sum and store it as `total`.

```text
total = a + b
```

The intended result is 12. Displaying the result is not part of this three-instruction model; a real application that prints the result would require additional behavior.

### 6.2 Define the toy machine state and instruction rules

Assume the model has registers R0 through R15 and a separate conceptual data memory containing locations numbered 0 through 255. Use small nonnegative integer values that fit the model's examples; no overflow or exceptional behavior is needed. The symbolic data locations for this exercise are:

| Symbol | Data address (decimal) | Initial value |
|---|---:|---:|
| `a` | 1 | 7 |
| `b` | 2 | 5 |
| `total` | 3 | 0 |

R1 initially contains 0. Its initial value does not affect the result because the first instruction replaces it.

| Toy instruction | Defined meaning |
|---|---|
| `LOAD R1, a` | R1 receives the value at address `a`. |
| `ADD R1, b` | R1 receives its current value plus the value at address `b`. |
| `STORE total, R1` | The value at address `total` becomes the current value in R1. |

In this model, `ADD` can read a data memory operand. This is a modeling choice, not a rule for real CPUs. Program instruction storage is represented separately from data memory for clarity; the model does not assert a particular real memory architecture.

### 6.3 Trace the state step by step

```text
LOAD R1, a
ADD R1, b
STORE total, R1
```

| State after operation | R1 | Memory[a] | Memory[b] | Memory[total] |
|---|---:|---:|---:|---:|
| Before execution | 0 | 7 | 5 | 0 |
| `LOAD R1, a` | 7 | 7 | 5 | 0 |
| `ADD R1, b` | 12 | 7 | 5 | 0 |
| `STORE total, R1` | 12 | 7 | 5 | 12 |

Observe that the value 12 first appears in the register in this trace. It reaches the designated memory location only after the store instruction. Neither source input is changed.

```text
 Data memory              Processor register           Data memory

 [a: 7] -- LOAD --------> [R1: 7]
                              |
 [b: 5] -- ADD input -------->+  (7 + 5)
                              |
                          [R1: 12] -- STORE --------> [total: 12]
```

This is a state-transition diagram for a paper model. It does not represent actual CPU wiring, measured memory traffic or pipeline timing.

### 6.4 Define an illustrative machine encoding

For recognition and reasoning only, assume every toy instruction has a 16-bit encoding:

```text
 Bits 15..12    Bits 11..8       Bits 7..0
+-------------+--------------+----------------+
| Opcode (4)  | Register (4) | Data address(8)|
+-------------+--------------+----------------+
```

The opcode definitions are:

| Operation | Opcode bits | Register field identifies |
|---|---|---|
| LOAD | `0001` | Destination register |
| ADD | `0010` | Register read and then updated |
| STORE | `0011` | Source register |

R1 is encoded as `0001`. The three data addresses are encoded in eight bits: 1 is `00000001`, 2 is `00000010`, and 3 is `00000011`.

The encoding rules give the following words:

| Assembly-like text | Opcode | Register | Address | Complete word (binary) | Hexadecimal |
|---|---|---|---|---|---|
| `LOAD R1, a` | `0001` | `0001` | `00000001` | `0001 0001 0000 0001` | `0x1101` |
| `ADD R1, b` | `0010` | `0001` | `00000010` | `0010 0001 0000 0010` | `0x2102` |
| `STORE total, R1` | `0011` | `0001` | `00000011` | `0011 0001 0000 0011` | `0x3103` |

Each word is shown as four groups of four bits because one hexadecimal digit represents four bits. For example, the groups `0010 0001 0000 0010` become `2 1 0 2`, producing `0x2102`.

These are numerical instruction words in the model, not a physical byte dump. The model does not specify byte order, instruction-memory addresses, file format, loading or termination; do not infer those details. In a real executable, identifying an instruction from its bytes also depends on the actual ISA and encoding rules.

### 6.5 Decode one instruction manually

Given the fictional word `0x2102`:

1. Convert each hexadecimal digit to four bits: `0010 0001 0000 0010`.
2. Read the opcode field `0010`: ADD.
3. Read the register field `0001`: R1.
4. Read the address field `00000010`: address 2, corresponding to `b`.
5. Apply the instruction rule: replace R1 with its old value plus the value at address 2.

If R1 is 7 and address 2 contains 5, the new R1 is 12. Notice that the instruction encodes the address 2, not the value 5 stored at that address.

If the value at address 2 becomes 9 before the same instruction is executed, and R1 starts at 7 again, the new result is 16. The instruction encoding is unchanged. This reinforces the distinction between instructions and data from lesson 01.

### 6.6 Why this is not a universal source-to-machine mapping

The model deliberately uses three simple operations. Actual machine code for a similar expression may be different. A compiler may already have the input values in registers, choose other registers, use different instruction forms, keep the result in a register rather than store it immediately, or compute a known constant before execution.

For example, a compiler might determine the value of `7 + 5` during translation and use 12 directly instead of producing a runtime addition instruction. This is an example of constant folding. The exact result of optimization depends on the language's semantic requirements, the program and the compiler configuration. Observable behavior must be preserved according to the applicable language rules.

In Python, evaluating `a + b` may involve checking operand types and invoking implementation code that handles the addition. The single expression is not a promise of one native `ADD` instruction.

The important conclusion is that **you cannot reliably determine the actual native instruction sequence from one high-level source statement alone**. You need information about the implementation, target architecture, build or runtime configuration and actual generated or executed code.

## 7. Source portability, native binary compatibility and engineering trade-offs

### 7.1 Same behavior does not imply identical encoding

Imagine two machines, one x86-64 and one ARM64. Both should be able to calculate 7 + 5. A language implementation available on each can provide the equivalent source-language behavior, but the native instructions implementing that behavior are encoded according to each target.

```text
              Shared source-level intention
                      total = a + b
                    /               \
          x86-64 target           ARM64 target
                |                      |
      x86-64 native code          A64 native code
                |                      |
     Compatible x86-64 CPU       Compatible ARM64 CPU
                    \               /
                 Intended result: 12
```

The diagram assumes a suitable build or runtime, matching dependencies and the same intended semantics. It does not imply that all source programs compile unchanged or behave identically across platforms.

**Source portability** is the ability to use or adapt source code across supported environments. **Native binary compatibility** is the ability to use an already-built native artifact in another environment that supports the required machine instructions and surrounding binary contracts.

A native x86-64 executable is generally not directly executable as native ARM64 instructions. It may run through a supported emulation or binary translation mechanism, or you may be able to build an ARM64 version from source. Such mechanisms do not make the original instruction bytes ARM64 native code. Their availability, behavior and performance depend on the platform.

### 7.2 Architecture is necessary but not sufficient

Even two computers with the same ISA family may not be able to run the same executable. Consider the target OS, executable format, required ISA extensions, runtime versions, libraries and binary-level interfaces. Detailed API and ABI compatibility is scheduled for lesson 14.

| Scenario | Foundational reasoning |
|---|---|
| Python script on Windows and Linux | Source may be portable if compatible Python implementations and dependencies are available and platform-specific assumptions are satisfied. |
| Native x86-64 executable on ARM64 | Not a matching direct native ISA target; look for a supported ARM64 build or compatible translation mechanism. |
| Native x86-64 Windows executable on an x86-64 Linux host | ISA family matches, but the OS and executable environment may not; do not assume direct execution. |
| Binary requires an ISA extension absent on the target CPU | Some instructions may be unsupported; check the actual requirements and supported features. |

A container packages application artifacts and dependencies, but does not inherently translate one CPU ISA into another. Container and virtualization mechanisms are covered later in module 15. For now, recognize that selecting the correct target architecture is an engineering requirement.

### 7.3 Where this knowledge is used

| Engineering context | Why representation and architecture matter |
|---|---|
| Backend engineering | Select service builds that match deployment hosts; investigate errors caused by incompatible artifacts. |
| Data engineering | Native database drivers and numerical libraries can have platform-specific components. |
| DevOps and platform engineering | Build and distribute appropriately targeted deployment artifacts and container images; test rather than assume compatibility. |
| Machine learning engineering | Python interfaces may call optimized native libraries whose CPU architecture and supported features matter. |
| AI inference infrastructure | A model-serving application may depend on native runtime libraries built for a particular host; additional accelerator requirements are separate concerns. |

The correct decision is not to replace every high-level operation with assembly. It is to choose an appropriate abstraction, understand where native dependencies exist and verify deployment requirements when crossing platform boundaries.

Performance comparisons require measured evidence. Counting the lines of source code or assembly is not enough to predict latency or throughput. Workload, instruction behavior, compiler optimizations, memory access, libraries and processor implementation all contribute.

## 8. Guided practical activity — representation and instruction trace

**Purpose:** Practise distinguishing the representations and tracing the fictional CPU state. This is a lesson-level activity, not the module's later guided laboratory or assessed project.

**Tools:** Paper or a private plain-text editor and, optionally, an ordinary calculator. No assembler, compiler, disassembler, shell command, administrator permission, package installation, internet service or execution of instruction bytes is required. Do not run any fictional notation in this lesson.

### 8.1 Classify the representations

Write the following examples in a table. Label each as computational intention, high-level source, assembly-like notation, fictional encoded machine instruction or numeric data.

| Example | Classification |
|---|---|
| Add two input quantities and keep the result. | Computational intention |
| `total = a + b` in a Python example | High-level source expression/assignment |
| `ADD R1, b` | Fictional assembly-like instruction |
| `0x2102` in the toy instruction stream | Fictional encoded instruction word |
| The number 5 stored at data address 2 | Numeric data in this context |

Now explain why `0x2102` could also be a numeric data value in another context. A displayed pattern alone does not determine its execution role.

### 8.2 Predict, trace and verify

Use the toy machine from section 6 with changed inputs: `a = 9`, `b = 6`, `total = 0`, and R1 initially 0.

1. Predict the final result before tracing.
2. Copy the three assembly-like instructions from section 6.3.
3. After each instruction, record the state of R1 and `total`.
4. Calculate the same addition by hand or with the calculator, if available.
5. Compare the arithmetic result with the modeled trace. Explain why this comparison does not prove that the calculator executed the fictional instructions.

Expected checkpoints after attempting:

| Step | R1 | Memory[total] |
|---|---:|---:|
| Initial | 0 | 0 |
| LOAD | 9 | 0 |
| ADD | 15 | 0 |
| STORE | 15 | 15 |

The expected result is 15. If the calculator is available, record the actual displayed result separately. If it is unavailable, mark the result as paper verification; no calculator observation is required to complete the representation exercise.

### 8.3 Optional high-level source observation

If an authorized local Python execution method is already available and you know how to use it safely from earlier learning, you may run the exact four-line example from section 3.1 in a private workspace. Read the program first. Do not install or configure an interpreter for this optional activity; lesson 07 provides interpreter and REPL orientation. Expected output is 12. Record the actual output only if you run it.

An observed output demonstrates the result of the program in that environment. It does not reveal its exact native instruction sequence. Do not call the toy encoding the machine code of the Python program.

### 8.4 Evidence and completion

Record the activity name, inputs, prediction, modeled state transitions, any observed output, discrepancy and explanation. Mark the instruction trace as a fictional simulation on paper, not a real hardware trace. Use synthetic values only and avoid recording private system information. The essential evidence is a correct paper trace and a clear explanation of the representation boundaries.

## 9. Common misconceptions and corrections

| Misconception | Correction |
|---|---|
| A high-level source line is a CPU instruction. | Source expresses behavior under language rules; an implementation must realize it. |
| Assembly and machine language are identical representations. | Assembly uses symbolic text; machine instructions use architecture-defined encodings. |
| Every assembly line becomes exactly one instruction. | Directives, labels, pseudo-instructions and other translation details can break that correspondence. |
| Every high-level addition becomes exactly one native ADD. | Translation, types, optimization and runtime implementation determine the actual sequence. |
| An opcode by itself always describes an entire instruction. | Other fields and decoding rules can determine operands and sometimes operation details. |
| All 64-bit CPUs use 64-bit instruction encodings. | Data/address architecture and instruction encoding length are different properties. |
| ISA and microarchitecture are the same. | ISA defines the software-visible contract; microarchitecture implements it. |
| A program using the same source is guaranteed to have the same binary everywhere. | Native code depends on target and build configuration; source portability has conditions. |
| A container makes every binary architecture-independent. | Container packaging alone does not translate instructions. |
| High-level languages are always slower than assembly. | Performance depends on actual implementations, workload and measured behavior. |
| A correct calculation proves which CPU instructions ran. | It establishes a result, not the precise execution path. |

## 10. Independent practice

Attempt these exercises without copying the worked examples. Keep the fictional notation separate from real processor syntax.

### Exercise A — Identify the representation

Classify the following and explain the reason for each: (a) the instruction to calculate the total of two prices in ordinary English, (b) Python's `total = price1 + price2`, (c) `LOAD R1, a` in the toy model, (d) `0x1101` in the toy instruction stream, (e) a value of 7 stored at address 1.

### Exercise B — Trace a changed input

Use the same three toy instructions with `a = 14`, `b = 3`, `total = 0` and initial R1 = 99. Fill in R1 and `total` after every instruction. Explain why the initial R1 value does not affect the final sum.

### Exercise C — Read an encoding

Decode `0x2302` using the toy ISA. Identify the opcode, register number and data address. If R3 initially holds 4 and data address 2 contains 8, calculate the new R3. State whether the memory location is changed by this instruction.

### Exercise D — Compare platforms

A teammate has an x86-64 native executable but wants to run it on an ARM64 server. Write a short explanation of why direct native compatibility is not guaranteed, and identify two possible legitimate engineering approaches. Then explain why a second x86-64 machine running a different OS still may not run the executable directly.

### Exercise E — Explain a changed instruction sequence

A compiler produces different native code for two builds of the same source. Name at least two possible causes. Explain how both builds can be correct without having identical instruction bytes, and describe what information would be needed to determine which instructions actually execute.

### Answer checkpoints (use after attempting)

- **A:** Intention, high-level source, fictional assembly notation, fictional machine encoding, numeric data.
- **B:** R1/total after LOAD: 14/0; after ADD: 17/0; after STORE: 17/17. LOAD replaces the initial value 99.
- **C:** Opcode 2 (ADD), register 3 (R3), address 2. R3 becomes 12; the data memory location is unchanged.
- **D:** Different native instruction contracts; seek a suitable native ARM64 build or a supported translation/emulation mechanism. The OS/executable environment and other dependencies also matter even when ISA families match.
- **E:** Examples include target ISA, optimization settings, compiler version and runtime configuration where applicable. Correct implementations can realize the same required semantics through different instruction sequences. Inspect target-specific generated artifacts or suitable execution evidence; a source line alone is insufficient.

## 11. Knowledge assessment and mastery verification

Answer the questions in your own words. Use diagrams where useful. Avoid treating the sample answers as text to memorize.

| ID | Question | Expected understanding |
|---|---|---|
| Q01 | What is a high-level programming language? | A language providing abstractions for expressing computation above a particular instruction encoding. |
| Q02 | Why is abstraction useful? | It lets programmers reason about relevant behavior without explicitly managing every implementation detail. |
| Q03 | What are a mnemonic and an operand? | A symbolic operation name and information identifying the values or locations used by the operation. |
| Q04 | What does an assembler produce? | Encoded instructions and, often, object-file metadata for subsequent build steps. |
| Q05 | How does machine language differ from assembly? | Architecture-defined instruction encodings versus symbolic text. |
| Q06 | What is the difference between an ISA and a microarchitecture? | Software-visible instruction contract versus a hardware implementation. |
| Q07 | Why is the exact machine code not inferable from `total = a + b` alone? | Language semantics, types, target, translation strategy and optimization can change the sequence. |
| Q08 | Why can two ISAs calculate the same result using different bytes? | Their encodings and architectural operations differ despite equivalent intended computation. |
| Q09 | Does matching CPU ISA guarantee executable compatibility? | No; OS, binary format, extensions and other runtime/binary dependencies also matter. |
| Q10 | What does the fictional word `0x3103` do in this model? | Stores R1 to data address 3; it does not encode the current value of R1. |
| Q11 | Is CPython bytecode native CPU machine language? | No; it is an implementation-specific intermediate instruction representation. Native code carries out its behavior. |
| Q12 | Does an observed output of 12 verify the fictional instruction sequence? | No; output is evidence of a result, not proof of a particular internal trace. |

### 11.1 Lesson completion gate

Use this formative checklist; it is not a substitute for the module's final assessment.

- [ ] Explain the abstraction ladder without implying every program follows a fixed translation pipeline.
- [ ] Identify high-level source, assembly mnemonics and operands, native machine encodings and data values.
- [ ] Trace the fictional LOAD/ADD/STORE example, including a changed input, without notes.
- [ ] Decode at least one provided fictional instruction word using the stated fields.
- [ ] Explain ISA versus microarchitecture, and why a 64-bit architecture does not imply a 64-bit instruction encoding.
- [ ] Explain source portability, architecture-specific native code and additional compatibility requirements.
- [ ] Explain why high-level statements need not map one-to-one to native instructions.
- [ ] Complete exercises A–E, correct mistakes, and answer Q01–Q12 correctly after remediation.
- [ ] Label paper simulations, expected outputs and actual observations honestly.

If you confuse encodings and values, revisit module 02 and sections 5–6. If you confuse register state with memory state, revisit module 04 and redo the trace with new inputs. If you confuse the ISA and the processor implementation, redraw the contract diagram. If you confuse portable source with portable machine code, work through a changed deployment scenario from section 7. Retest using a different example rather than memorizing the answer.

The optional Python and calculator observations are not mandatory for this lesson's conceptual gate. The later module laboratories contain separate required practical evidence.

## 12. Learning notes and next lesson

In `learning-notes.md` (or temporary private notes until that file is available), record the following:

- Your explanation of the differences between high-level languages, assembly and machine language.
- Your original abstraction ladder diagram and one limitation of the diagram.
- The completed fictional instruction-state trace and one decoded word.
- An explanation of ISA versus microarchitecture and source versus binary portability.
- A corrected misconception and a changed example demonstrating the correction.
- Any actual observation, clearly separated from predictions or modeled execution.

**Remember:** High-level source describes computation using language abstractions. Assembly expresses instructions in symbolic, architecture-related notation. Native machine instructions encode operations for a compatible processor. The same intended behavior can be realized by different instruction sequences, and an ISA describes a contract rather than one particular internal processor design.

**Next scheduled lesson:** `03-source-code-compiler-assembler-and-interpreter.md`.

The next lesson explains the responsibilities of source-language translators and execution implementations in greater detail. Compilation stages, linking, executable formats, runtime virtual machines, JIT, interpreter operation and the complete program lifecycle will be studied in their own scheduled lessons.
