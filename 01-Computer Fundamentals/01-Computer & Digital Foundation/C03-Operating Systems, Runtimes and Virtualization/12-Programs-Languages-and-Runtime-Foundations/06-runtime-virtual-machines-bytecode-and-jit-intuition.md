# 06 — Runtime Virtual Machines, Bytecode and JIT Intuition

## 1. Lesson identity, prerequisites and learning objectives

| Curriculum level | Original designation |
|---|---|
| Discipline | `01-Computer Fundamentals/` |
| Stage | `01-Computer & Digital Foundation/` |
| Category | `C03-Operating Systems, Runtimes and Virtualization/` |
| Module | `12-Programs-Languages-and-Runtime-Foundations/` |
| Current lesson | `06-runtime-virtual-machines-bytecode-and-jit-intuition.md` |
| Level | Foundational understanding; no runtime implementation required |

### 1.1 The central question

When you write a Python expression or a Java method, the processor does not directly understand the source language. Yet the program executes on a physical machine. What connects these two levels, and why do some implementations translate parts of a program while it is already running?

In lessons 02–05, you learned about source representations, translation, compilation, linking, loading and native artifacts. This lesson adds a new layer: the **language runtime** and, where applicable, an abstract execution machine. You will follow the same addition through several execution strategies and reason about their trade-offs.

### 1.2 Prerequisites and readiness

Recall the following before starting:

| Prerequisite | What you need from it |
|---|---|
| Lesson 02 | Source, assembly, machine instructions and ISA |
| Lesson 03 | Compiler, assembler and interpreter responsibilities |
| Lesson 04 | Build-time translation and executable loading |
| Lesson 05 | Executable images and shared libraries |
| `08-Operating-Systems-and-Process-Management/` | Process, thread, scheduling and OS services |
| `09-Operating-System-Memory-Management/` | Virtual addresses, memory mappings and separate process address spaces |

Answer these three questions before reading further: What executes machine instructions? Can a compiler produce an intermediate representation rather than native code? Does a running process have its own execution context? The short answers are: a compatible processor; yes; and yes. Review the corresponding earlier lesson if you cannot explain why.

### 1.3 Learning objectives

By the end, independently:

- Define a language runtime and distinguish it from the time at which a program runs.
- Distinguish a process virtual machine, a full-system virtual machine and a Python virtual environment.
- Explain bytecode as instructions for an abstract machine, not necessarily native CPU instructions.
- Trace a simple CPython expression from source to code object, evaluation and result.
- Explain the distinction between the JVM specification and a particular JVM implementation such as HotSpot.
- Compare interpretation, ahead-of-time compilation (AOT) and just-in-time compilation (JIT).
- Explain hot code, profiling, startup, warm-up and the costs of runtime compilation qualitatively.
- Recognize version-dependent bytecode and interpret a small disassembly without memorizing opcodes.
- Distinguish actual observations from conceptual and simulated evidence.

### 1.4 Scope boundary

This lesson teaches the mental model. Compiler optimizers, garbage collector algorithms, actual JIT compilation logs, VM internals, assembly programming, virtual machine installation, virtual environment creation, GPU kernel generation and production performance tuning are deferred. The JVM example is for recognition and comparison; learning Java programming is not a prerequisite. No new packages, Java installation or cloud resources are necessary.

## 2. Fundamental mental model — a machine inside a program

### 2.1 One operation, several execution paths

Imagine a calculator that receives the values 7 and 5 and returns 12. The intended arithmetic is the same whether the calculator is implemented using C, Python or Java. What differs is the machinery used to realize it.

A native C build can prepare a machine-code executable before launch. A typical CPython implementation compiles Python source into its internal instruction representation and evaluates it. A JVM implementation can initially execute Java bytecode using an interpreter and later compile selected operations into native code.

```text
              Intended behavior: add 7 and 5
                            |
          +-----------------+-----------------+
          |                 |                 |
       C source        Python source      Java source
          |                 |                 |
   Native build       CPython compiler    Java compiler
          |                 |                 |
   Native artifact     Python bytecode     Class file
          |                 |                 |
   Loaded program     CPython runtime     JVM implementation
          |                 |                 |
          |           Native runtime      Interpreter and/or
          |           instructions       generated native code
          +-----------------+-----------------+
                            |
                   Physical CPU executes
                            |
                       Result: 12
```

This is a conceptual comparison, not a universal build diagram. The C route can also use runtime libraries, and the Python and Java routes have operating-system loading and initialization stages. Native libraries, additional translation stages and platform-specific mechanisms are omitted to keep the essential idea visible.

### 2.2 The abstraction contract

An abstraction provides a simpler interface without exposing every underlying mechanism. The CPU has an instruction set architecture (ISA), which defines operations and their machine-level meaning. A software-defined execution machine can establish a different instruction vocabulary and state model. A program targeting that model depends on an implementation that carries out its operations.

Think of a board game: the rules specify legal moves, the board state and how a move changes it. The rules are not themselves a physical player. Different people can implement the same rules. Similarly, an abstract machine defines behavior; a runtime implements that behavior using actual computing resources. The analogy stops there: a real runtime must also handle precise data representations, errors, memory and interactions with its host environment.

The key distinction is **what operation is requested versus how that operation is implemented**. An instruction such as abstract addition can be realized by different native instruction sequences on different processors.

### 2.3 Do not collapse the layers

| Layer | Question answered |
|---|---|
| Source language | What behavior did the programmer express? |
| Abstract instruction representation | What operations does a software execution model describe? |
| Runtime implementation | How are the language's operations realized? |
| Operating system | How are processes, memory, scheduling and resource access managed? |
| Native CPU | Which machine instructions actually execute? |

The OS need not interpret the source language. The CPU need not implement the abstract bytecode instruction set. The runtime connects the language-level behavior to native computation and can request OS services when needed. These layers cooperate rather than competing to be the one component that “runs the program.”

## 3. Language runtimes — the machinery that supports execution

### 3.1 What runtime means

The word *runtime* has two common meanings. It may refer to the period when a program is executing, as in a runtime error. It may also refer to the software machinery that provides execution support, as in the Python runtime. In this lesson, the second meaning is central.

A language runtime may include an interpreter or execution engine, object representations, memory management, exception handling and mechanisms for calling libraries. Its precise boundary depends on the language and implementation. Standard libraries provide related services, but not every library is part of the core execution engine.

For example, Python's addition operation needs to respect Python's rules for the values being added. A runtime may determine the kinds of objects involved, select the appropriate operation and return the result. Integer addition and string concatenation are both expressed using `+`, but have different behavior.

```python
print(7 + 5)
print("7" + "5")
```

Expected output:

```text
12
75
```

The quotation marks in the second expression identify text. The second result is the string consisting of two characters, not the number seventy-five calculated by arithmetic. You do not need to learn Python's complete type system here; observe that the meaning of a high-level operation can depend on its operands.

### 3.2 What the runtime does internally

The following responsibilities illustrate a managed language implementation. Different runtimes divide the responsibilities differently.

| Responsibility | What it means | Simple example |
|---|---|---|
| Execution state | Retain the current location and values needed to continue | Remember which function is running |
| Value representation | Represent language values in memory | Represent an integer or text object |
| Operation dispatch | Select behavior for an operation | Choose integer addition or text concatenation |
| Memory management | Allocate, retain and reclaim memory according to the implementation | Manage a temporary result object |
| Error propagation | Represent and report language-level failures | Handle invalid operand combinations |
| Library and native interfaces | Connect to supporting implementation code | Call a compiled numerical routine |
| OS interaction | Request services through appropriate host interfaces | Write output to a stream |

A managed runtime does not imply that all memory is reclaimed immediately, or that a program cannot leak resources. Automatic management of some objects is different from managing files, sockets, GPU allocations and other resources. The details of memory reclamation are intentionally deferred.

### 3.3 Runtime and the operating system

```text
Application source / intermediate code
                 |
         Language runtime
    +------------+------------+
    | native implementation   |
    | runtime data and state  |
    | supporting libraries    |
    +------------+------------+
                 |
        Host OS process
       /               \
  Scheduled threads     OS services when needed
       |                       |
       +---- CPU and memory ---+
```

The runtime commonly runs within one or more host processes. The OS schedules runnable threads and manages their virtual address spaces. Ordinary computation can execute in user space without a system call for every arithmetic operation. The runtime is not a replacement for the OS, and an abstract machine's execution state is not identical to the OS process state.

A Python script may need a suitable interpreter and libraries even if the source is identical across systems. A native executable also may depend on runtime startup code and libraries; “native” does not mean “without a runtime.”

**Checkpoint:** Name two things a runtime may do that a CPU's instruction set alone does not provide. For example, implement the Python rules for object addition and propagate Python exceptions.

## 4. Virtual machines and virtual environments — four distinct ideas

### 4.1 Process virtual machine

A **process virtual machine** (also called a language or application VM in this context) supplies an execution model for a program. It defines or uses an abstract instruction set, execution state and rules for operations. A host implementation realizes that model. The JVM is a familiar example; CPython's bytecode evaluation machinery is another example of an abstract execution machine.

A process VM typically exists as part of a program's execution environment and does not require a separate guest operating system. The term does not imply a one-to-one relationship between an OS process and every internal VM instance. A VM can include multiple threads, and runtimes can be embedded inside other programs.

```text
Application targeting abstract instructions
                    |
       Process VM / execution engine
                    |
         Host OS and its processes
                    |
              Physical machine
```

The abstraction may help portability because compatible implementations on different systems can execute the same abstract program representation. This is not a guarantee that every program is portable: native dependencies, OS-specific features, runtime versions and library availability remain relevant.

### 4.2 Full-system virtual machine

A **full-system VM** presents a virtual hardware environment in which a guest OS can run. A hypervisor or virtual machine monitor manages the virtualized resources. Virtual CPUs, memory and devices form the guest's computing environment. Hardware-assisted virtualization may let substantial guest code execute on a real CPU directly under virtualization controls; it is not necessary to interpret every guest instruction in software.

```text
     Guest application A       Guest application B
             |                         |
         Guest OS A                Guest OS B
             |                         |
       Virtual hardware A        Virtual hardware B
             +------------+------------+
                          |
              Virtualization layer
                          |
                    Physical host
```

This diagram is a simplified hypervisor-based arrangement; actual hypervisors may run directly on hardware or use a host OS. Virtual CPUs are not necessarily dedicated physical cores. Full-system virtualization, resource isolation and container comparisons belong to the later virtualization module.

A process VM and a full-system VM may coexist: for example, an application using a JVM can run inside a Linux guest operating system on a virtualized server. The two abstractions solve different problems.

### 4.3 Python virtual environment

A Python virtual environment is primarily a way to organize a project-specific interpreter environment and package installation locations. It normally builds on an existing Python installation and separates package sets by default. Projects can therefore use different library versions without necessarily changing the base environment.

```text
                  Same host OS
             +---------+---------+
             |                   |
     Project A environment   Project B environment
       Python + packages       Python + packages
             |                   |
       Application A          Application B
```

The two projects still use the host OS. A virtual environment does not create virtual CPUs, a guest OS or a hardware virtualization boundary. It does not, by itself, prevent untrusted Python code from reading files that the executing user has permission to access. Dependency isolation and security isolation are distinct concepts. Later programming lessons teach environment creation; do not create one just to study this distinction.

### 4.4 Comparison and selection

| Concept | Main purpose | Separate guest OS? | Example |
|---|---|---|---|
| Language runtime | Provide the machinery to execute language behavior | Not required | CPython runtime |
| Process VM | Provide a software-defined instruction/execution model | Not required | JVM |
| Full-system VM | Present virtual computing hardware | A guest OS normally runs in it | Virtualized Linux server |
| Python virtual environment | Separate project-specific Python dependencies | No | Project-specific package environment |

These are not four mutually exclusive categories: a process VM can be part of a runtime, and both can run in a virtual environment where relevant or in a guest OS. Also, no security guarantee follows solely from the word *virtual*. Security depends on the actual isolation mechanism, configuration, permissions and trust model.

**Worked selection:** A developer needs two incompatible Python package versions for two projects: consider separate Python environments. A team needs to run a guest OS with independently managed virtual hardware: consider full-system virtualization. A Java program needs an implementation of the JVM's execution contract: use a compatible Java runtime. Each solves a different requirement.

## 5. Bytecode — instructions for an abstract machine

### 5.1 What bytecode represents

Bytecode is an intermediate instruction representation designed for execution or further translation by a compatible software implementation. It can contain operation codes (opcodes), operands and related metadata. It does not have to be human-readable, nor does the name imply that each complete instruction occupies exactly one byte. Encoding rules depend on the particular instruction format.

Recall from lesson 02 that a native machine instruction has meaning under a target CPU ISA. A bytecode operation instead has meaning under its abstract machine's instruction contract. Similar names do not make the encodings interchangeable.

| Representation | Example (conceptual) | Consumer |
|---|---|---|
| Source | `a + b` | Language compiler or interpreter |
| Bytecode | Load two values; add; return | Compatible abstract-machine implementation |
| Native assembly | ISA-specific instruction mnemonics | Assembler |
| Native machine code | Encoded instructions for a target ISA | Compatible physical processor |

Bytecode can be stored in memory or in an artifact, depending on the implementation. A CPython code object contains bytecode and additional information used for execution. CPython can cache compiled modules in `.pyc` files under appropriate import conditions. Such a cache avoids some source-to-bytecode translation; it does not store a program's final arithmetic result or necessarily contain native instructions. Running a script directly does not guarantee creation of a `.pyc` file for that script.

### 5.2 An abstract operand stack

An **operand stack** is a last-in, first-out structure used to hold temporary values in some abstract execution machines. Imagine placing cards on top of a pile. The last card placed is the first removed. A stack-based machine can specify an addition in terms of pushing values, consuming operands and pushing a result.

Here is a fictional teaching instruction set. These mnemonics are deliberately not CPython or JVM opcodes, and no machine-code encoding is implied. Assume operands `a = 7`, `b = 5`. The rightmost value is the top of the stack.

| Step | Fictional operation | Stack before | Stack after |
|---|---|---|---|
| 1 | `PUSH a` | `[]` | `[7]` |
| 2 | `PUSH b` | `[7]` | `[7, 5]` |
| 3 | `ADD` | `[7, 5]` | `[12]` |
| 4 | `RETURN` | `[12]` | `[]` (result 12 returned) |

In step 3 the abstract machine removes the two values, computes their sum and places the result on the stack. In step 4 it passes the result to the caller. Real implementations may store references rather than raw values, combine operations, or optimize away a physical stack access. The abstract stack is not necessarily the processor's call stack or a set of physical CPU registers. Function-call frames are taught in lesson 09.

Order matters. If the abstract operation is subtraction, define it to pop the right operand first and the left operand second. With `[7, 5]`, it computes `7 - 5 = 2`, not `5 - 7 = -2`.

### 5.3 Portability and version compatibility

A compatible abstract machine can execute instructions independent of the host CPU's exact instruction encoding. However, the abstract instruction representation must be supported. Java class files have a specified format and version requirements. CPython bytecode is an internal implementation representation that can change between releases and is not a portable exchange format across arbitrary Python implementations. Never assume a `.pyc` artifact from another interpreter is compatible.

**Checkpoint:** If you transfer bytecode to another computer, what must be present? A compatible implementation and its required environment, plus compatible libraries and other dependencies. The physical CPU ultimately executes native code from the implementation or its translated output.

## 6. Execution strategies — interpretation, AOT and JIT

### 6.1 Interpretation

An interpreter carries out the specified behavior of source or intermediate instructions. A simple bytecode interpreter can be understood as a repeated operation: determine the next abstract operation, locate its implementation, apply it to execution state, then determine what to do next. Branching, errors and returns may alter the next operation.

```text
Read next abstract instruction
             |
Identify its required operation
             |
Execute native implementation of that operation
             |
Update abstract execution state
             |
Continue, branch, return or report failure
```

This is an illustrative dispatch loop, not an exact implementation of CPython or HotSpot. The processor also has its own native fetch/decode/execute mechanisms. Software dispatch of bytecode and hardware decoding of native instructions occur at different levels. A single bytecode operation may lead to many native instructions, library calls or optimized paths. No fixed conversion ratio is implied.

Interpretation can avoid the cost of generating optimized native code for every portion of a program. It can also involve repeated dispatch and dynamic checks. Neither property alone determines end-to-end performance.

### 6.2 Ahead-of-time compilation (AOT)

AOT compilation prepares translated code before the relevant execution. In a familiar native C workflow, compilation, assembly and linking produce a target-native executable before the user launches it. The loading and runtime work still happen during launch and execution. Other AOT systems may generate native libraries or intermediate artifacts, so specify what representation is produced rather than assuming the term always means an executable.

```text
Before launch:  Source -> native build -> executable artifact
After launch:   OS and loader -> initialized program -> native execution
```

The work invested before launch can reduce translation work during execution. The build output must be compatible with its target, and loading, initialization, dynamic libraries and other startup costs still matter. AOT programs are not guaranteed to start quickly or use less memory.

### 6.3 Just-in-time compilation (JIT)

A JIT compiler translates code during execution or as part of runtime preparation. In many managed runtimes, a JIT produces native machine code for selected regions, such as frequently executed methods or loops. It can use information collected during the current run to choose optimizations.

Consider a task repeated many times. An interpreter might perform dispatch and dynamic checks on every iteration. A JIT can spend additional work preparing optimized code that avoids some of those costs. The generated code can be retained in a code cache and used on later calls where its assumptions remain valid.

```text
      Intermediate instructions
                  |
       Initial execution strategy
                  |
        Collect runtime information
                  |
          Select code to compile
                  |
       Generate optimized native code
                  |
       Execute / reuse native code
```

This is a common strategy, not a mandatory JIT design. Some implementations compile immediately; some use several optimization tiers; some use interpretation for less frequently executed code. Optimistic optimizations may require checking assumptions and falling back to another execution path when those assumptions no longer hold. Detailed compiler and deoptimization mechanisms are beyond this lesson.

### 6.4 Comparing the strategies

| Question | Interpretation | Native AOT route | JIT native-code generation |
|---|---|---|---|
| When does key execution work occur? | During evaluation | Much translation before launch | Translation during runtime |
| What performs the operations? | Runtime's execution engine | Native program and libraries | Generated native code plus runtime support |
| Can runtime information guide optimization? | Some implementations specialize execution | Build-time profile data may guide compilation | Often uses current execution data |
| Typical trade-off | Dispatch cost versus low compilation investment | Build work versus runtime translation work | Compilation and memory costs versus potential repeated-execution gains |

These strategies can coexist. A language can have multiple implementations. A single runtime can combine an AOT-built native interpreter, bytecode compilation, interpretation and runtime native-code generation. Avoid assigning a language permanently to only one column.

## 7. Worked example — trace addition in CPython and the JVM

### 7.1 CPython source and code object

CPython is a particular implementation of the Python language. In its conventional bytecode evaluation path, source is compiled into a code object and then evaluated. The code object describes executable operations and metadata, not the complete live state of a function call. Calling a function supplies input values and creates the execution context needed for that invocation.

```python
def add(a, b):
    return a + b

print(add(7, 5))
```

Read `def` as defining a function, `a` and `b` as parameters, `return` as providing the computed result to its caller, and `print` as displaying it. The expected output is `12`. You are reading an already-provided program; writing functions independently will be taught in the Python discipline.

The compiler creates a representation for the function body. When the call is evaluated, the runtime binds the two inputs and evaluates addition under Python's rules. A conceptual sequence is to retrieve the two operand values, perform addition, and return the result. The host CPU executes the implementation's native instructions. Displaying the result is an additional operation performed by the surrounding program, not by the function's `return` alone.

```text
Python function source
          |
   CPython compilation
          |
   Code object and bytecode
          |
   Invocation with 7 and 5
          |
   Execution state: a -> 7, b -> 5
          |
   Evaluate addition
          |
   Return 12 to caller
          |
   print displays 12
```

Do not interpret this as a direct record of native registers, memory addresses or actual processor instructions. It is an explanation of behavior and responsibility across layers.

### 7.2 CPython specialization and optional JIT awareness

Modern CPython versions can adapt some bytecode operations to observed conditions. For example, an execution engine may specialize an operation for common operand types. Specialized bytecode is still not automatically native machine code. CPython 3.13 introduced an experimental JIT option for suitably configured builds; this is implementation- and build-dependent. Do not assume JIT is available or active merely because a Python version is installed. There is no need to enable it or rebuild Python for this lesson.

For the foundational disassembly exercise, you only need the standard `dis` module. Its output describes CPython instructions and can change between versions, including combined operations, hidden cache entries and adaptive instructions. Reading the default listing does not prove which exact path a later call took.

### 7.3 JVM specification versus HotSpot implementation

The Java Virtual Machine specification describes an abstract machine with class-file structure, instructions, execution state and operation semantics. HotSpot is a JVM implementation that can use interpretation, profiling and tiered compilation. It is not the specification itself. An implementation is free to optimize the internal execution strategy as long as the specified behavior is preserved.

Consider this illustrative Java method for addition of small integers:

```java
static int add(int a, int b) {
    return a + b;
}
```

This is a method fragment, not a complete runnable Java program. `int` identifies a Java integer type; `static` identifies a method associated with its class. You do not need to understand class design now. Use 7 and 5 as input values; the result is 12. Java `int` and Python integers have different representation and overflow semantics, so the equivalent result for these small inputs does not mean the languages are identical for all inputs.

A conventional Java compiler can produce JVM bytecode. An illustrative method body uses the following JVM mnemonics for this simple static method:

```text
iload_0     load the first integer argument
iload_1     load the second integer argument
iadd        add the two integers
ireturn     return the integer result
```

This sequence illustrates a possible straightforward compiler output. It is not a promise that all compilers emit this exact sequence or that the processor executes those four instructions natively. The words on the right are explanations, not part of runnable bytecode.

### 7.4 How a hot method may become compiled

Suppose a service repeatedly calls `add` as part of a larger task. During early execution, HotSpot may collect information about program behavior through interpreted or compiled profiling code. Frequently executed code can be selected for compilation. A later call may use optimized native code, or a larger compiled caller may contain inlined behavior rather than a separate call. Tiered compilation can use several strategies of differing optimization effort.

```text
Java source -> Java compiler -> class file / bytecode
                                      |
                             JVM implementation
                                      |
                  initial execution and profiling
                                      |
                            selected hot code
                                      |
                         JIT compilation (if used)
                                      |
                     native code for current target CPU
                                      |
                           execution with runtime support
```

The diagram describes a plausible sequence, not a measured trace. HotSpot need not compile a particular tiny method separately. Frequency alone does not determine all compiler decisions. The language-level result must remain correct for the relevant input and semantics. The machine code generated for x86-64 and ARM64 can differ even when the same class file is used.

### 7.5 Compare the two traces

| Question | CPython conventional evaluation | Illustrative JVM with HotSpot |
|---|---|---|
| Intermediate artifact | Code object containing CPython bytecode | Class file containing JVM bytecode |
| Abstract operations | Implementation-dependent CPython operations | Specified JVM instructions |
| Possible runtime optimization | Adaptive specialization; JIT in some configurations | Profiling and tiered native compilation |
| Final execution | Native runtime code and any generated/native library code | Native JVM implementation and/or generated native code |
| Addition result for given small integers | 12 | 12 |

The analogy between these paths is useful, but the intermediate formats, language semantics and implementation details are distinct. A JVM cannot execute arbitrary CPython bytecode simply because both use abstract instruction representations.

## 8. JIT intuition — hot code, startup, warm-up and engineering trade-offs

### 8.1 Cold code and hot code

A **cold** part of a program has not yet executed much in the current run; **hot** code is executed sufficiently often or consumes enough execution resources to attract optimization attention. These are relative, implementation-specific terms. There is no universal number of calls that makes a method hot. Some cold code can still be expensive, and the runtime may compile code for reasons other than a simple invocation count.

Imagine a program with two operations: a configuration check performed once at startup and an addition function called repeatedly. Investing heavily in optimizing the one-time check may waste effort. Investing in the repeated function may repay the cost many times. Actual decisions also depend on code size, observed behavior, compiler resources and the implementation's policies.

**Profiling** is the collection of information about execution, such as how often a method runs, which branches are common or what kinds of values are encountered. Such information can help a runtime decide what code to compile or how to specialize it. A profiling observation is not a guarantee that future inputs will follow the same pattern.

### 8.2 Startup versus warm-up versus steady behavior

These terms must be defined precisely when used in engineering measurements.

| Term | Meaning in this lesson |
|---|---|
| Startup | Time and work from launching the process until a chosen readiness condition |
| Warm-up | Early execution during which initialization, cache filling, profiling, compilation or other changes may affect performance |
| Warm or steady behavior | A later observation window in which the chosen workload behaves relatively consistently; not a promise of permanent stability |

A runtime can reach readiness before all optimizations are complete. A first request can therefore take longer than a later request. But JIT is only one possible reason: file access, library loading, model loading, connection establishment, lazy initialization, CPU frequency changes and caching can also matter. Measurements can fluctuate; warm-up is not necessarily a smooth progression from slow to fast.

```text
Process launched
      |
Initialization / loading
      |
Chosen readiness condition
      |
First requests: possibly cold execution
      |
Additional initialization / profiling / compilation may occur
      |
Later requests: potentially more stable behavior
```

This timeline is conceptual. Readiness, cold-start and warm-up boundaries should be specified for the workload rather than assumed to be universal.

### 8.3 Worked arithmetic example — does compilation pay for itself?

Use an intentionally simplified cost model, not an actual benchmark. Suppose a repeated operation has these hypothetical costs:

- Interpretation: 10 microseconds (µs) per execution.
- Optimized native execution: 2 µs per execution.
- One-time compilation: 800 µs.

One microsecond is one millionth of a second. Assume all execution costs are constant, both routes share any other initialization cost, compilation happens once before the counted optimized executions, and there is no profiling overhead, concurrency, fallback or recompilation. For `N` executions, the total hypothetical costs are:

```text
Interpretation cost = 10 × N µs
Compiled route cost = 800 + 2 × N µs
Saving per optimized execution = 10 - 2 = 8 µs
Break-even N = 800 / 8 = 100 executions
```

At 100 executions both routes cost 1,000 µs. The compiled route becomes cheaper only above 100 executions under these assumptions. At 20 executions it is much more expensive; at 500 executions it is much cheaper.

| Executions after the decision | Interpretation (µs) | Compiled route (µs) | Cheaper route |
|---:|---:|---:|---|
| 20 | 200 | 840 | Interpretation by 640 µs |
| 100 | 1,000 | 1,000 | Equal |
| 500 | 5,000 | 1,800 | Compiled by 3,200 µs |

If a runtime first interprets 30 calls before making the compilation decision, those calls cost another `30 × 10 = 300 µs` in either comparison. Under the same simplified assumptions, 100 *additional* calls after that decision are required to recover the compilation investment. The total number of calls at break-even is then 130. This is not an estimate of when HotSpot actually compiles a method.

The model deliberately separates the cost already incurred from the future cost. A real runtime has varying per-operation costs, profiling and compilation schedules, possible recompilations, concurrent work and different optimization benefits. If optimized execution is not cheaper per call, there is no finite positive break-even point for a positive one-time compilation cost in this model. Even a positive speedup for one operation need not improve overall response time.

### 8.4 Runtime resource trade-offs

Native JIT compilation requires work to translate code; that work consumes CPU time and can consume additional memory for compiler state, profiling metadata and generated code. Retaining optimized code can improve later executions but also contributes to process memory use. Multiple service workers may independently perform initialization or optimization, depending on their runtime and deployment design.

| Potential benefit | Associated cost or condition |
|---|---|
| Reduced repeated dispatch or checks | Initial compilation work and implementation-dependent optimization effectiveness |
| Adaptation to observed behavior | Profiling overhead; assumptions may stop matching future inputs |
| Reuse of optimized code | Storage for generated code and related metadata |
| Target-specific optimization | Generated native instructions depend on target and runtime |

The result is a trade-off, not a universal rule. A short CLI task may not benefit from expensive optimization, while a long-running service may amortize its costs. In other cases a native AOT approach, a simpler interpreter or a hybrid approach may be suitable. The right choice depends on the actual workload, deployment and requirements.

## 9. Real-world software, data and AI engineering applications

### 9.1 Model-serving and backend service readiness

An AI inference service may initialize a language runtime, import libraries, load model weights, allocate resources and establish connections before accepting requests. Its first request may trigger additional work, including model-specific execution preparation. The language runtime's JIT, if applicable, is only one component of this larger system.

Imagine the following synthetic observations:

| Request | End-to-end latency (illustrative only) |
|---|---:|
| First | 180 ms |
| Second | 75 ms |
| Later | 45 ms |

These values are not measured results. They demonstrate why reporting only a later request can hide a cold-start cost. The difference between the first and later latency is `180 - 45 = 135 ms`. You cannot attribute all 135 ms to JIT compilation without separate evidence. A measured comparison should identify runtime/version, model, workload, platform, readiness criteria and observation window. Advanced benchmarking is deferred to the performance module.

### 9.2 Python applications and native numerical libraries

A Python-based model training application may use Python code to coordinate work and compiled libraries to perform numerical operations. The Python runtime executes orchestration logic; native CPU instructions execute native numerical routines; some libraries may dispatch work to an accelerator through an appropriate runtime and driver. This is an example of multiple implementation layers, not a claim that every Python library uses a GPU.

```text
Python application
        |
CPython runtime
        |
Library interface
        |
Native numerical library
        |
CPU computation and/or accelerator dispatch
```

When a service is slow, rewriting all Python code into a native language or enabling a JIT without evidence is not a justified first decision. The actual limiting component might be storage, network access, a native library or model computation. Recognize the layers first; measure and diagnose in later modules.

### 9.3 Compatibility and deployment

A runtime version change can affect intermediate instruction formats, supported libraries, startup behavior and performance. A JVM class file needs an implementation supporting its class-file version and required libraries. Python source may remain valid while a native extension or dependency becomes incompatible. A virtual environment can help separate Python dependencies but cannot resolve every native-library or host compatibility issue.

A useful first diagnostic is to identify the runtime implementation and version, the artifact's intended consumer and the failing boundary. Do not install or replace components blindly. Detailed dependency diagnosis and API/ABI compatibility are taught in lessons 11 and 14.

### 9.4 Distinguish different uses of JIT in AI systems

A language JIT may translate part of a running application's intermediate instructions into native CPU code. An AI framework may also compile computational graphs or generate specialized CPU/GPU kernels. Both can involve compilation near execution time, but they operate at different layers and may use different representations, caches and target devices. Do not assume Python bytecode disassembly reveals a framework's generated accelerator instructions. Framework compilation and inference optimization belong to later AI engineering disciplines.

## 10. Guided practical activity — observe CPython bytecode without changing the system

### 10.1 Purpose, prerequisites and safety

This lesson-level activity demonstrates the distinction between an operation's representation and the operation's execution. It is not the module's later guided laboratory or a performance benchmark. Use an already-installed, authorized CPython 3 interpreter, a private workspace and an ordinary terminal. Use only the supplied synthetic expressions. No new package, administrator permission, internet access, JIT configuration, compiler installation, Java installation or system VM is required.

Confirm the launcher through the existing module 11 guidance. On Linux/macOS, `python3` may be suitable; on Windows, `py -3` or `python` may be suitable. Use the verified launcher in every command below. Do not type shell prompt symbols. The double-quoted command arguments below are intended for ordinary POSIX shells and PowerShell. If quoting differs in your environment, use the supplied file-based alternative instead of changing global settings. Avoid directories containing untrusted Python files that could shadow standard-library modules.

If CPython is unavailable, complete the paper alternative using the example listing and explicitly label it simulated. Do not report a local execution as observed. Practical access is optional in this lesson; an unavailable environment remains a recorded blocker for any future mandatory live lab.

### 10.2 Identify the interpreter

Run:

```sh
python3 --version
python3 -c "import sys; print(sys.implementation.name)"
```

For example, the second command may display `cpython`. Record your actual version and implementation name. Do not assume your result matches the examples in this lesson. If it is another Python implementation, its instruction representation and disassembly may differ; use the paper alternative or an approved CPython installation when available. Do not install one just for this activity.

### 10.3 Observe the function's instruction representation

Predict the result of addition for inputs 7 and 5. Then run the roadmap's optional demonstration:

```sh
python3 -c "import dis; dis.dis(lambda a,b: a+b)"
```

Read `lambda a,b: a+b` as a compact anonymous function that receives two values and returns their sum. You are not yet required to construct lambda expressions independently. `dis` is a standard-library tool for examining CPython bytecode; `dis.dis(...)` displays a disassembly of the supplied function. The command evaluates the outer expression that constructs and inspects the function; it does **not** invoke the addition function with any arguments.

A sample listing from CPython 3.13.5, with line numbers and formatting simplified, is:

```text
RESUME                   0
LOAD_FAST_LOAD_FAST      1 (a, b)
BINARY_OP                0 (+)
RETURN_VALUE
```

Interpret the roles, not the numeric operands:

| Sample operation | Foundational meaning in this example |
|---|---|
| `RESUME` | An internal execution bookkeeping instruction; no arithmetic result is produced by this instruction |
| `LOAD_FAST_LOAD_FAST` | Combined operation retrieving the two local operands |
| `BINARY_OP` with `+` | The addition operation |
| `RETURN_VALUE` | Return the computed value to the caller |

Your listing may have separate `LOAD_FAST` instructions or different names and formatting. Some instructions and cache details may not be shown by default. Do not require the same count or exact sequence to pass. The listing contains information about an abstract execution representation, not a native disassembly or a history of actual CPU operations. Record what your version displays.

### 10.4 Compare representation with execution

Run:

```sh
python3 -c "f = lambda a,b: a+b; print(f(7,5))"
python3 -c "f = lambda a,b: a+b; print(f(13,-4))"
```

Expected outputs are `12` and `9` respectively, each on its own command's output line. Unlike the disassembly command, these commands invoke the function with supplied values. The outer `print` displays its returned result. Record any discrepancy before trying to correct it.

The function representation is useful for describing the computation independently of the specific input. Different inputs can result in different values and possibly different runtime execution paths. Observing the same function listing and two correct results does not establish that both calls used the same native instruction sequence.

### 10.5 Compare different operand types

```sh
python3 -c "f = lambda a,b: a+b; print(f(7,5)); print(f('7','5'))"
```

Expected output:

```text
12
75
```

Explain why the same abstract addition expression can yield arithmetic addition for integers and concatenation for strings. The second line contains text. The disassembly alone cannot establish the actual operand values or every internal decision made for a particular call.

### 10.6 Optional file-based alternative

If your terminal quoting is difficult, use an ordinary editor to create a new, nonconflicting `lesson06_demo.py` file within the private sandbox. This is a temporary learner artifact, not a new curriculum entry. Read this code before running it. Do not overwrite existing work.

```python
import dis
import sys


def add(a, b):
    return a + b


print(sys.version.split()[0])
print(sys.implementation.name)
dis.dis(add)
print(add(7, 5))
print(add(13, -4))
print(add("7", "5"))
```

Run the file from its own sandbox directory using the verified launcher:

```sh
python3 lesson06_demo.py
```

Expected output includes the version, implementation name, a function disassembly and the final three lines `12`, `9`, `75`. The disassembly and version-dependent information can vary. The named function and the lambda have equivalent addition behavior for these inputs; their displayed source metadata can differ. This file-based alternative covers the same observation goal without needing all the separate shell commands.

### 10.7 Paper alternative and evidence record

Without an approved interpreter, use the fictional stack trace from section 5 and the sample disassembly above. Label the evidence **simulated**. For inputs 13 and -4, draw `[13]`, then `[13, -4]`, then `[9]`, then an empty stack with result 9 returned. Do not claim you observed your own interpreter version or opcode names.

Use this evidence template for either route:

| Evidence field | Your record |
|---|---|
| Environment | OS family, interpreter implementation and version if observed |
| Command or paper case | Exact supplied command or simulated case |
| Prediction | Expected result or expected role of the abstract operation |
| Actual observation | Your own listing or output, if run; otherwise not observed |
| Evidence class | Observed / inferred / simulated |
| Interpretation | Explain what the result establishes and what it does not |
| Discrepancy or limitation | Version differences, unavailable interpreter or other issue |
| Correction / repeat | What you checked and what changed |

Keep the record local and sanitized. Do not copy secrets, unrelated environment values or personal file paths. The practical exercise is complete when you can interpret the roles of the instructions and explain the results; mark live observation separately from paper practice. There is no need to modify system settings or provoke a crash. Keep only the useful lesson evidence and your own temporary artifacts.

## 11. Independent practice, misconceptions and mastery verification

### 11.1 Common misconceptions

| Misconception | Correction |
|---|---|
| A runtime is the same thing as an operating system. | A language runtime implements language execution support and uses host OS services where necessary. |
| Python is only interpreted; it never compiles. | CPython normally compiles source to bytecode and evaluates it; implementations can combine strategies. |
| A bytecode instruction is a native CPU instruction. | Its meaning belongs to the abstract machine; native execution occurs through implementation or generated code. |
| Every bytecode instruction is one byte long. | Instruction formats and sizes depend on their encoding rules. |
| The disassembly must be identical on all Python versions. | CPython bytecode is implementation- and version-dependent. |
| JVM and HotSpot are interchangeable names. | The JVM is an abstract execution specification; HotSpot is an implementation. |
| A process VM must have a guest operating system. | A process VM can execute application-level instructions without a separate guest OS. |
| A Python virtual environment securely contains arbitrary code. | It mainly organizes package environments; it is not an independent security boundary. |
| A JIT always compiles every method before the first call. | Compilation decisions and timing depend on implementation and workload. |
| Every specialization generates native code. | Some specializations optimize abstract instruction evaluation without native compilation. |
| JIT always makes a program faster. | Compilation, profiling, memory costs and workload characteristics determine outcomes. |
| A faster second request proves JIT occurred. | Many effects can explain the difference; additional evidence is required. |

### 11.2 Independent exercises

Attempt these without looking at the answer checkpoints. Explain your reasoning and use diagrams wherever possible.

**Exercise 1 — classify the abstraction.** A team needs (a) separate dependency sets for two Python applications, (b) two guest operating systems on one host, (c) execution of JVM bytecode, and (d) native instructions for ARM64. Identify the relevant component or abstraction in each case. Explain why (a) is not a security isolation guarantee.

**Exercise 2 — trace the abstract stack.** Using the fictional instructions from section 5, compute `9 - 4` with `PUSH a`, `PUSH b`, `SUB`, `RETURN`. Define subtraction as consuming the right operand before the left. Show all stack states. Label your diagram simulated.

**Exercise 3 — compare execution strategies.** Draw the route for a native C application and the two routes for a managed-language application (interpreted and JIT-compiled). Identify the artifact, runtime, OS and native CPU in each. Explain where translation occurs and why a compiled C application can still depend on a runtime library.

**Exercise 4 — cost model.** Suppose interpretation costs 12 µs per call, compiled execution costs 4 µs, and compilation costs 400 µs. Under the simplified model in section 8, compute break-even, the costs at 25 calls and at 100 calls. If compilation is considered only after 20 initial interpreted calls, calculate the total number of calls needed to reach break-even. Explain why these values do not predict the behavior of a real runtime.

**Exercise 5 — independent disassembly and evidence.** With the approved interpreter, run the following supplied commands:

```sh
python3 -c "import dis; dis.dis(lambda a,b: a-b)"
python3 -c "f = lambda a,b: a-b; print(f(9,4))"
```

Predict the result before running. Record your actual version, the operation corresponding to subtraction if identifiable, output and evidence class. Compare the role of subtraction with addition; do not require a specific opcode. If CPython is unavailable, trace the paper equivalent and leave live evidence pending. Explain whether this activity proves JIT-generated native code executed.

### 11.3 Answer checkpoints

Open these only after making an independent attempt.

| Exercise | Expected reasoning |
|---|---|
| 1 | (a) Python virtual environments; (b) full-system VMs; (c) a compatible JVM implementation; (d) a target-native artifact or runtime code for the ARM64 ISA. Package separation does not revoke user permissions. |
| 2 | `[]` → `[9]` → `[9, 4]` → `[5]` → `[]`, with 5 returned. |
| 3 | Native source is translated to native code before launch in the illustrated AOT route; managed bytecode is evaluated or translated during execution; all routes eventually use physical CPU instructions and host OS resources. Runtime libraries can support native programs. |
| 4 | Saving = 8 µs per optimized call; break-even = 400/8 = 50 calls. At 25: interpretation 300 µs, compiled 500 µs. At 100: interpretation 1,200 µs, compiled 800 µs. With 20 initial interpreted calls, break-even is 70 total calls under the stated assumptions. |
| 5 | Result 5; the listing may show an abstract subtraction operation. It does not establish native code generation, JIT activation or a particular CPU trace. |

### 11.4 Knowledge assessment

Answer each question in your own words. Use the right-hand column for feedback only after attempting the answer.

| ID | Question | Answer checkpoint |
|---|---|---|
| Q01 | What is a language runtime? | Implementation machinery supporting program execution; not merely the execution period. |
| Q02 | Does a process VM require a guest OS? | No; a language execution model can run within host processes. |
| Q03 | How does a Python virtual environment differ from a full-system VM? | Package environment versus virtual hardware supporting a guest OS; different isolation boundaries. |
| Q04 | Why is bytecode not necessarily machine code? | It targets an abstract instruction contract, rather than a physical processor ISA. |
| Q05 | Can a compiler emit bytecode instead of native code? | Yes; the CPython compiler is an example. |
| Q06 | Describe the CPython route for `a+b`. | Compile to code object; bind inputs on call; evaluate addition; return value using runtime execution. |
| Q07 | Why might disassembly change across versions? | CPython's instruction formats and optimization mechanisms are implementation details. |
| Q08 | What is the distinction between the JVM and HotSpot? | Abstract specification versus a concrete implementation. |
| Q09 | Compare AOT and JIT. | AOT translates before relevant execution; JIT translates during runtime preparation or execution. |
| Q10 | What is hot code and why can profiling matter? | Repeated or significant execution may justify optimization; observations guide decisions, not guarantees. |
| Q11 | Why can JIT hurt short workloads? | Compilation/profiling costs may exceed savings; additional memory may be needed. |
| Q12 | What does a faster second inference request establish about JIT? | Nothing conclusive about JIT by itself; other causes must be investigated. |

### 11.5 Mastery checklist and remediation

Use this formative checkpoint for the lesson; it does not replace the later module-level assessment.

- [ ] I can distinguish a runtime, process VM, full-system VM and Python virtual environment, including the security boundary distinction.
- [ ] I can explain why bytecode is not native CPU machine code and why a bytecode instruction need not correspond to a single CPU instruction.
- [ ] I can draw and explain the CPython and illustrative JVM execution paths, including the host OS and CPU.
- [ ] I can distinguish JVM specification from HotSpot and explain why JIT is implementation-dependent.
- [ ] I can compute the hypothetical break-even point and explain why actual performance is not guaranteed.
- [ ] I can interpret an observed or supplied example disassembly by operation roles rather than memorizing names or counts.
- [ ] I can distinguish observed evidence from simulation and inferred implementation behavior.
- [ ] I have attempted all five independent exercises and all twelve assessment questions, and corrected mistakes.

Suggested lesson gate: at least 10/12 correct on the initial or remediated assessment, including Q03, Q04, Q07, Q08, Q11 and Q12; all checklist concepts must be explainable without notes. For a failed item, revisit its section, redraw a diagram or work a changed-input example, explain the corrected reasoning, and recheck. Record the conceptual gate separately from the optional local observation. A paper-only result is not evidence of live execution. A pass indicates foundational understanding, not proficiency in JVM implementation, performance tuning or compiler construction.

## 12. Learning notes, retention and next lesson

Update `learning-notes.md` with your own explanations of runtime, abstract machine, bytecode, interpreter, AOT, JIT, hot code, profiling, warm-up and virtual environment. Draw one layered diagram without copying the lesson and record one earlier misconception that you corrected. Add your evidence class, observed version and output if applicable, and any unresolved environment limitation.

Retain three principles: the CPU ultimately executes native instructions; a language implementation can use several translation and execution strategies; and the presence of an abstraction or optimization does not prove security or performance. Later modules build on these principles for native dependencies, model serving, accelerator execution, deployment and performance measurement.

**Next scheduled file:** `07-python-interpreter-and-repl-orientation.md`. That lesson will focus on identifying and launching the interpreter, distinguishing shell and interactive prompts, and running a trusted script. Do not advance until you have completed the current lesson's conceptual review and recorded any outstanding practical access limitations.
