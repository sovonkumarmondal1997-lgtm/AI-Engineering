# 03 — Source Code, Compiler, Assembler and Interpreter

## 1. Lesson identity, prerequisites and learning objectives

| Curriculum level | Original designation |
|---|---|
| Discipline | `01-Computer Fundamentals/` |
| Stage | `01-Computer & Digital Foundation/` |
| Category | `C03-Operating Systems, Runtimes and Virtualization/` |
| Module | `12-Programs-Languages-and-Runtime-Foundations/` |
| Lesson | `03-source-code-compiler-assembler-and-interpreter.md` |
| Depth | Foundational understanding and guided observation |

**Central question:** How does source code written for a human become a computation that a physical processor can carry out?

In lesson 01, you distinguished a stored program from a running computation. In lesson 02, you learned that high-level source, assembly and machine code represent operations at different abstraction levels. This lesson explains the software components that connect those levels. It also explains why the same programming language can have different execution strategies.

### 1.1 Prerequisite check

Before proceeding, explain these ideas without memorizing definitions:

| Question | Readiness checkpoint |
|---|---|
| Is a saved program already a process? | No. A file is a stored artifact; execution requires a running context. |
| What does an ordinary physical CPU execute? | Native instructions for an instruction set it supports. |
| What is assembly language? | Symbolic notation for instructions and related assembly constructs for a target architecture. |
| Why can the same arithmetic operation have different instruction encodings? | Different instruction sets can express equivalent operations differently. |
| Is the fictional instruction set in lesson 02 a real processor? | No. It is a teaching model. |

If necessary, revisit lessons 01–02 and the CPU instruction-set material in `04-CPU-Organization-and-Instruction-Execution/`. No ability to write C, assembly or a compiler is expected. Read the small provided programs as examples rather than as programming assignments.

### 1.2 Learning objectives

By the end, you should be able to:

- distinguish source code, syntax, meaning and execution;
- explain the purpose, inputs and outputs of a compiler, assembler and interpreter;
- recognize parsing, an abstract syntax tree (AST) and an intermediate representation (IR) without implementing them;
- draw a typical native C build/execution path and the ordinary CPython execution path;
- explain how Python can be compiled to bytecode and then interpreted;
- distinguish ahead-of-time translation from runtime evaluation;
- classify a compiler diagnostic, interpreter exception and loader failure at a foundational level;
- predict and verify the results of a small, trusted translation/execution demonstration.

### 1.3 Scope

Learn the responsibilities of these components and the relationships between their representations. Linking and loading appear only as neighboring stages; their mechanisms are developed in lesson 04. Executable formats belong to lesson 05, runtime virtual machines and JIT to lesson 06, and interactive Python use to lesson 07. Full compiler construction, grammar theory, optimization algorithms, assembly programming and package management are deferred.

## 2. Fundamental mental model — translation versus execution

Imagine a recipe written in a language that a cook understands. Translating the recipe into another language changes its representation. Cooking the food carries out the operations specified by the recipe. Translation and execution are distinct activities, even when one person performs both.

Computing has a similar separation:

```text
A description of the computation
             |
             v
  Translation (if required)
             |
             v
 Another representation of the computation
             |
             v
     Execution mechanism
             |
             v
  Changes in state and/or observable results
```

The key distinction is **representing a computation is not the same as performing that computation**.

For example, suppose a program specifies adding 7 and 5 and displaying the result. A translator can produce a new representation of that program without displaying 12. An execution mechanism can subsequently carry out the addition and display 12. Some translators may calculate constant expressions during translation, but that internal optimization is not the same as executing the entire user's program and its requested effects.

A language implementation is software that makes a programming language usable on a computer. It can contain several translation and execution components. A compiler and an interpreter need not be competing alternatives; they may work together.

**Limit of the analogy:** a computer translator follows formal language rules rather than the flexible judgment of a human translator. It may transform an entire program and remove unnecessary work, not merely replace words. Also, translation itself is computation: the CPU runs the translator's own native instructions. When we say the target program has not executed, we do not mean the CPU was idle.

## 3. Source code

### 3.1 What source code is

Source code expresses a program in the notation of a source language. Often it is ordinary text in a file. It contains constructs such as names, values, operators, expressions, statements and declarations. High-level code is designed so that people can express intended computations without specifying every machine-level operation.

Consider this small Python program:

```python
first = 7
second = 5
total = first + second
print(total)
```

Read it as four instructions at the language level: associate the name `first` with 7, associate `second` with 5, calculate their sum and associate the result with `total`, then request display of that result. `print` is a function that can write a textual representation of a value to an output stream. The expected visible result is `12` followed by a newline in an ordinary terminal run.

| Source fragment | Role in this example |
|---|---|
| `first`, `second`, `total` | Names used to refer to values |
| `7`, `5` | Integer literals, notation for values |
| `=` | Assignment syntax, not an instruction to compare two values |
| `+` | Addition operator here, because the operands are integers |
| `print(total)` | A request to call the output function with the result |

The source text can be stored in a file named `lesson03_sum.py`. Its bytes encode characters, not a sequence of native CPU instructions ready for execution. The `.py` suffix is a useful convention, not proof of a file's contents or safety. Assembly can also be source code, so the term source code does not mean high-level code exclusively.

### 3.2 Syntax versus semantics

**Syntax** is the set of rules governing valid arrangements of language constructs. **Semantics** is the behavior or meaning associated with those constructs.

| Example | Syntax | Meaning or outcome |
|---|---|---|
| `print(7 + 5)` | Valid Python | Requests display of 12 |
| `print(` | Invalid as a complete script | Unclosed expression; normal execution of the invalid script cannot begin |
| `print(7 / 0)` | Valid Python | Division by zero raises an exception when evaluated |
| `print(7 - 5)` | Valid Python | Displays 2, which is wrong if the requirement was to add |

Syntax checking does not establish that a program meets a business requirement. The last example could pass language checks and finish normally, but fail the intended addition contract. This distinction is essential when designing tests for data pipelines and AI systems.

### 3.3 Source code as a translator's input

From the compiler's perspective, source is input data to analyze. From the developer's perspective, it is a program description. From the processor's perspective, its bytes are data until a language implementation gives them meaning.

Do not confuse the three perspectives. Merely opening `lesson03_sum.py` in a plain-text editor does not run the script. An editor may perform its own analysis or other actions, but a text display is not evidence that the program's requested computation occurred.

## 4. Compiler — translating between representations

### 4.1 What a compiler does and why it matters

A compiler transforms a program from a source representation into a target representation. The target might be native machine code, assembly text, bytecode or another language. The goal is to preserve the required behavior according to the rules of the source language, subject to the compiler's supported features and configuration.

A typical native compiler prepares code for a target architecture. Its output may subsequently need assembly and linking before it can be launched. A bytecode compiler instead produces instructions for an abstract execution machine. Not every compiler creates a standalone executable.

```text
Source program ----> [ COMPILER ] ----> Target representation
                         |
                         +----> Diagnostics if problems are detected
```

A diagnostic is a message describing a detected issue or relevant condition. A warning does not necessarily prevent translation, whereas an error generally prevents successful completion of the affected compilation. The exact treatment depends on the implementation and options.

### 4.2 How a compiler works internally — recognition depth

The following is a common conceptual pipeline, not a rule that all compilers must implement in exactly this order. Real implementations can combine, repeat or omit stages.

```text
Source characters
      |
      v
Recognize tokens (meaningful lexical units)
      |
      v
Parse structure according to language rules
      |
      v
Structured representation, e.g. AST
      |
      v
Language-specific analysis / intermediate representation
      |
      v
Optional behavior-preserving transformations
      |
      v
Generate target representation
```

| Component or concept | Beginner interpretation | Example |
|---|---|---|
| Lexical analysis | Identify meaningful units in text | Recognize the name `total` and operator `+` |
| Parsing | Determine how units form larger constructs | Identify which two expressions belong to an addition |
| AST | Tree showing meaningful grammatical structure | An addition node with two operands |
| Semantic analysis | Check or resolve applicable language rules | Check operand types where the language permits static checks |
| IR | An internal representation useful for later transformations | Represent a calculation in a simpler form than the source |
| Optimization | Transform code while respecting required behavior | Precompute a known constant sum when allowed |
| Code generation | Express the program in the target representation | Produce native instructions or bytecode |

Some languages leave checks until execution. Do not assume that all compilers can determine all errors before the program runs. Nor is an AST necessarily a separate saved file; it may exist only inside the translator's memory. An IR may be an AST, or a different representation produced later. The pipeline above separates their roles to help you reason about translation.

### 4.3 Worked example — a tree for a calculation

Read the expression `7 + 5 * 2`. Multiplication has higher precedence than addition in ordinary Python arithmetic. A simplified conceptual AST is:

```text
          Add
         /   \
        7    Multiply
             /     \
            5       2
```

The tree shows that 5 and 2 belong to the multiplication, and that its result is an operand of addition.

1. Multiply 5 by 2: 10.
2. Add 7 to 10: 17.

For `(7 + 5) * 2`, the parentheses change the structure:

```text
        Multiply
         /     \
       Add      2
      /   \
     7     5
```

The result is now 24. This demonstrates why identifying individual tokens is insufficient: the same numbers and operators can represent different computations when organized differently.

An AST represents structure; the fact that a diagram of it has been drawn does not show that a program has actually run. The diagrams are simplified teaching models, not dumps of a particular compiler's data structures.

### 4.4 Translation time versus target execution time

Ahead-of-time (AOT) compilation translates code before the relevant target execution. For example, a native executable may be prepared by a build system and distributed to a server for later use. Running the server does not ordinarily require recompiling that application source at every invocation.

A native compiler may remove unnecessary computations or precompute constants. In a program that simply displays `7 + 5`, the target code might directly use the value 12. It is therefore incorrect to predict that every `+` in the original source necessarily yields one machine addition instruction executed later.

There are costs and benefits. Preparing a target artifact takes time and may require a toolchain. Specialized output can reduce runtime translation work, but native artifacts must match the intended platform. Performance depends on the actual program, compiler, runtime and workload; translation in advance does not guarantee faster end-to-end operation.

## 5. Assembler — from symbolic instructions to encoded instructions

### 5.1 What an assembler does

An assembler translates assembly-language input for a specified target into an encoded representation, commonly a relocatable object file. It recognizes instruction mnemonics, operands, labels and directives, and can provide additional information needed by later build steps.

```text
Assembly source text ----> [ ASSEMBLER ] ----> Object representation
                                                |
                                                +-- encoded instructions/data
                                                +-- relevant linking metadata
```

An object file is an intermediate build artifact. It may contain instructions, data and references that are not fully resolved. It is not generally something the OS can launch as a normal application. You will study the distinctions among objects, libraries and executables later in lessons 04–05.

### 5.2 How the translation works

Return to the symbolic-instruction model from lesson 02. In the following **fictional** notation, `R1` is a register and `a`, `b`, `total` represent named storage locations:

```text
LOAD R1, a
ADD R1, b
STORE total, R1
```

This is not runnable assembly for a real ISA. Read it as: bring the value from `a` into the register, add the value from `b`, and put the result into the named destination.

A real assembler uses a particular architecture's rules to encode supported instructions and operands. Depending on the instruction, it may encode a register number, immediate value or information about how an address is to be determined. A label can mark a location; the assembler can resolve some local references and leave other references for later processing. Directives may specify data or organizational information rather than directly representing processor instructions.

The assembler's task is not to perform this target addition. It produces the representation that can participate in a later build and execution. The CPU executing the assembler itself is running a separate program.

### 5.3 Compiler versus assembler

A high-level compiler must understand the meaning of language constructs such as expressions, types and functions. An assembler deals with the closer-to-hardware representation and the encoding rules of the selected target. Although both are translators, they typically accept different inputs and operate at different abstraction levels.

| Question | Typical high-level compiler | Typical assembler |
|---|---|---|
| Input | High-level program source or internal representation | Assembly source |
| Output | Assembly, native object code, bytecode or other target | Object code or another machine representation |
| Main concern | Express source-language behavior in target form | Encode target instructions and associated information |
| Runs target program? | Translation alone does not establish a target run | Assembly alone does not establish a target run |

Some toolchains combine these roles inside a single program or produce object code directly without a visible assembly file. The distinction is functional, not a requirement for separate executables in every toolchain.

## 6. Interpreter — carrying out language operations

### 6.1 What an interpreter does

An interpreter implements the behavior of a program or its intermediate representation during execution. It can read a syntax tree, bytecode or another form and perform the operations described there. Unlike a translation-only step, evaluation can produce the target program's observable effects: calculations, outputs and changes in state.

A simplified execution engine might receive an operation representing addition, find the operands, perform the appropriate addition and store the result for the next operation. The real behavior depends on the language and implementation.

```text
Program or intermediate representation
              |
              v
      [ EXECUTION ENGINE ] <---- Runtime state and input
              |
              v
     Updated state and output
```

The interpreter is itself software. On a normal computer, native instructions from the interpreter and the routines it invokes run on the physical processor. The physical CPU does not need to understand a Python statement as a Python statement. The interpreter bridges that gap.

### 6.2 The runtime

The term runtime can refer to the period when a program executes or to supporting software that supplies execution services. A language runtime may manage values, calls, errors, memory and interactions with libraries. An interpreter may be one component of that runtime.

Do not equate an interpreter with the operating system. The OS supplies process, memory and I/O services; the language implementation gives the source language its operational meaning. Also, interpreted execution is not automatically a security sandbox. Running untrusted source can still cause harmful actions under the process's permissions.

### 6.3 Common execution strategies

| Strategy | What is prepared | What performs the requested computation |
|---|---|---|
| Native AOT route | Native executable or compatible native artifact | Native instructions, runtime support and libraries |
| Tree-walking interpretation | Parsed program structure | An engine that evaluates that structure |
| Bytecode interpretation | Bytecode and associated metadata | A bytecode evaluation engine |
| Hybrid execution | One or more translated representations | A combination of interpretation and compilation, potentially at runtime |

These are implementation strategies, not permanent labels assigned to language names. C is commonly implemented using native compilation. Python is commonly used through CPython, which compiles source to bytecode and normally evaluates it using a runtime interpreter. Other implementations may choose different approaches. A JIT compiler can translate selected code during execution; its deeper treatment belongs to lesson 06.

## 7. Worked comparison — native C and CPython

### 7.1 Path A: a typical native C program

Consider this complete small C source example:

```c
#include <stdio.h>

int main(void) {
    int first = 7;
    int second = 5;
    printf("%d\n", first + second);
    return 0;
}
```

Read the unfamiliar parts as follows: `#include <stdio.h>` makes declarations from the standard I/O header available through preprocessing; `main` is the ordinary application entry function in a hosted C program; `int` denotes an integer type; `printf` formats and writes output; `%d` requests decimal representation of an `int`; `\n` requests a newline; `return 0` indicates successful termination from `main`. No C programming mastery is required.

The expected result is 12 followed by a newline. The compiler may optimize the sum, so this result does not reveal the precise instructions used.

```text
TRANSLATION / BUILD (typical GCC-style route)

C source (.c)
     |
     v  preprocessor
Expanded source representation
     |
     v  compiler proper
Assembly representation (.s if saved)
     |
     v  assembler
Relocatable object (.o on typical Unix-like systems)
     |
     v  linker
Native executable artifact

EXECUTION (later, when requested)

Executable artifact --> OS launch / loading --> Running process
                                                     |
                                                     v
                                 Native instructions + library/runtime support
                                                     |
                                                     v
                                           CPU execution and output: 12
```

The linker prepares a combined artifact from relevant build inputs; the loader helps prepare execution in the OS context. These are not synonyms for the compiler or assembler. Some library code can be supplied separately when the program is run. Details are intentionally deferred to lesson 04. The diagram is a functional model of a conventional hosted C build, not a universal trace of all C implementations.

A command such as `gcc lesson03_sum.c -o lesson03_sum_native` uses the GCC driver to coordinate build steps. It does not launch the resulting target program. The driver can also stop after earlier stages; you can observe this in the optional demonstration.

### 7.2 Path B: Python source under CPython

Use the Python example from section 3. CPython is one implementation of the Python language. In its ordinary bytecode-evaluation path, it translates source into code objects containing bytecode and other execution information. It then evaluates the relevant code using its runtime.

```text
Python source text (.py)
     |
     v  CPython front end / compiler
Code object (bytecode + associated information)
     |
     v  CPython evaluation engine
Language operations on runtime values
     |
     v  Native implementation instructions on physical CPU
     |
     v  Output: 12
```

The final two levels are an abstraction relationship rather than a literal succession in which the CPU waits until evaluation finishes: CPU instructions execute throughout the operation, including during parsing and translation. OS services support the running interpreter process and its I/O.

Conceptually, for the four-line script:

| Language operation | Meaning during execution |
|---|---|
| `first = 7` | Bind a name to the integer value |
| `second = 5` | Bind another name |
| `total = first + second` | Obtain the operands, apply addition and bind the result |
| `print(total)` | Invoke the output function |

Actual bytecode is implementation- and version-dependent. The table describes semantics, not opcode names or an exact bytecode trace. CPython can keep compiled bytecode in memory; a separate `.pyc` file is not required to execute a script. Imported modules may use cached bytecode under appropriate conditions. The absence of a visible bytecode file is not evidence of an absence of compilation.

### 7.3 One result, different mechanisms

| Property | Typical native C route | Ordinary CPython route |
|---|---|---|
| Initial program | C source | Python source |
| Translation target of interest | Native target code in a build artifact | Code object containing bytecode |
| Where translation occurs | Commonly during a separate build | Commonly as part of loading/processing source for execution |
| Target execution | CPU executes native program instructions and supporting code | CPU executes interpreter/runtime and supporting native code while bytecode is evaluated |
| Output | 12 | 12 |
| Does same output prove same native instructions? | No | No |

The phrase "Python is interpreted" describes a common usage model but is incomplete if it implies that no compilation happens. Likewise, calling C a compiled language describes a common toolchain, not a restriction on every possible implementation.

### 7.4 Where failures occur

| Scenario | Likely boundary | First safe diagnostic |
|---|---|---|
| C source contains an invalid expression | Compilation | Read the compiler message and affected source location |
| Assembly contains an unsupported mnemonic for its target | Assembly | Check target and mnemonic, without altering system settings |
| Required external symbol is unresolved during the build | Linking | Inspect the build inputs and linker diagnostic |
| A required shared library cannot be found when launching an executable | Loading/startup | Inspect the launch diagnostic and expected runtime dependencies |
| Complete Python script contains `print(` | Parsing/compilation of the invalid source block | Check the incomplete expression |
| Valid Python source attempts `7 / 0` | Evaluation | Read the exception and operands |
| Valid program displays 2 when expected to add 7 and 5 | Program logic / requirement validation | Compare actual output to expected result |

Diagnostics can be reported by a toolchain driver on behalf of another component. A process may already exist when loading fails, and an interpreter may have started before it discovers a syntax error in its input. Classify the failing **operation**, not merely the program name in the command. Detailed error handling belongs to lesson 12.

## 8. Real-world engineering applications and trade-offs

| Engineering situation | Why this mental model matters |
|---|---|
| CI/CD builds a backend service | Separate compiler failures from missing deployment dependencies and application test failures. |
| A Python data transformation job refuses to start | Invalid source may fail before any transformation; inspect the diagnostic before investigating data. |
| An AI application uses a native numerical library | Python can call routines compiled for a particular platform; do not assume every operation is implemented in Python bytecode. |
| An inference service moves from x86-64 to ARM64 | The native build and runtime dependencies must be compatible with the destination, even if source is unchanged. |
| An ML training job runs slowly | Identify whether time is spent in Python-level evaluation, native computation, data movement or other work before selecting an optimization. |
| A build produces a file successfully | Translation success alone does not establish correct execution, security, performance or business behavior. |

Native AOT builds can move translation cost outside the request path and enable target-specific optimization. Bytecode-based runtimes can simplify distribution of source or intermediate representations across environments with compatible implementations. Both may depend on additional libraries, and both require testing on the intended platform. Neither label alone determines total latency, memory use or reliability.

For example, if a job spends most of its time inside optimized native numerical routines, replacing its Python control code with C may have little effect on overall time. That is a hypothesis to measure, not a performance guarantee. Later modules will teach benchmarking and profiling.

## 9. Guided practical activity — separate translation and execution

**Purpose:** verify that translation and target execution are different operations, observe two failure boundaries, and identify artifacts without writing a compiler. This is lesson-level practice, not the later module laboratory or assessed project.

### 9.1 Safety and preparation

Use only an authorized, non-administrator local account and a new private subfolder of your existing learning workspace. Use synthetic numbers and the provided programs only. No packages, network access, cloud resources or paid tools are needed. Do not change PATH, permissions or system configuration. Do not execute unknown downloaded files. Choose unused filenames to avoid overwriting earlier work. If a required tool is unavailable, complete the paper variant and mark the live activity pending or optional as appropriate.

For Python demonstrations, use a verified existing CPython 3 launcher. Commands below use `python3`; if your environment uses `py -3` or `python`, substitute only the verified launcher. Open a terminal in your private lesson workspace using the methods learned in module 11. Run commands one at a time; do not include shell prompts in commands. A version check such as `python3 --version` identifies the version; `python3 -c "import sys; print(sys.implementation.name)"` identifies the implementation (expect `cpython` for this demonstration). If another implementation is present, do not infer identical bytecode behavior.

### 9.2 Activity A — observe ordinary source execution

Save the complete example from section 3 as `lesson03_sum.py`. Before running it, write the predicted result and explain why the source is not native machine code.

```sh
python3 lesson03_sum.py
```

Expected output:

```text
12
```

Record the actual output and whether the command succeeded. You have observed script behavior, not individual CPU instructions or bytecode instructions.

### 9.3 Activity B — observe translation without target execution

Save the following complete trusted example in a separate file `lesson03_translate.py`.

```python
source = "print(7 + 5)"
compiled = compile(source, "lesson03_example", "exec")
print(type(compiled).__name__)
print("Translation finished")
exec(compiled)
```

The text between quotation marks is the tiny target program. `compile` prepares a Python code object from that text in statement-execution mode (`"exec"`). The second argument is a diagnostic label, not a file that must exist. The returned object is assigned to `compiled`. `type(compiled).__name__` obtains the name of its type. `exec(compiled)` evaluates the prepared code object. Do not use `exec` on user input, external documents, downloads or arbitrary strings; here its only input is the fixed, trusted teaching example.

```sh
python3 lesson03_translate.py
```

Expected output on CPython 3:

```text
code
Translation finished
12
```

The first two lines are output from the enclosing demonstration program. The third is the target program's output. If `compile` had already carried out the target `print`, 12 would appear before the translation-finished message. As a controlled comparison, make a separate copy named `lesson03_translate_only.py` with only the final `exec(compiled)` line omitted, and run it. Expected output: `code` and `Translation finished`, with no 12. This demonstrates the separation for this specific input; it is not a claim that all translation tools have no side effects.

Optional observation: to inspect the prepared bytecode rather than run it, use the following trusted command:

```sh
python3 -c "import dis; dis.dis(compile('print(7 + 5)', 'lesson03_example', 'exec'))"
```

`dis` displays a textual description of CPython bytecode. Do not memorize its operation names, exact instruction count or offsets. Depending on the version, the compiler may precompute the constant sum. The disassembly is not native machine code and does not execute the target `print` operation.

### 9.4 Activity C — distinguish parsing and evaluation failures

Create `lesson03_bad_syntax.py` with exactly these two lines:

```python
print("This should not appear")
print(
```

Predict whether the first line runs when this file is passed as a normal complete script. Run:

```sh
python3 lesson03_bad_syntax.py
```

Expect a `SyntaxError` and unsuccessful exit. The first line's intended output should not appear on stdout because the whole script block cannot be successfully compiled for normal execution. The diagnostic might contain source excerpts and its wording varies across versions. This behavior does not imply that previous, separate interactive commands or other code blocks could never have executed.

Now create `lesson03_bad_runtime.py` containing:

```python
print("Execution started", flush=True)
print(7 / 0)
```

Run it:

```sh
python3 lesson03_bad_runtime.py
```

Expect `Execution started` on stdout and a traceback with `ZeroDivisionError` on stderr, with unsuccessful exit. This time the source is valid enough to begin evaluation. The first output operation succeeds before division fails. The two files deliberately fail; do not repair system settings to make them work. If you want a corrected run, make a new copy of each and use valid source, e.g. `print(7 + 5)` and `print(7 / 1)` respectively. Rerun the original successful example to confirm normal operation.

### 9.5 Activity D — optional native build observation (existing GCC only)

This extension is optional, not a requirement to install C tooling. Use it only if GCC and its ordinary local build prerequisites are already available and authorized on Linux or another Unix-like environment. On Windows, do the paper version unless you already have an approved, working equivalent toolchain; the launch commands and file conventions differ. Do not download a compiler or run an unrecognized binary for this activity.

Save the complete C example from section 7.1 as `lesson03_sum.c`. Check that `gcc --version` succeeds and that the output filenames are unused. The following commands create local build artifacts only, provided the toolchain is configured normally.

```sh
gcc -S lesson03_sum.c -o lesson03_sum.s
gcc -c lesson03_sum.s -o lesson03_sum.o
gcc lesson03_sum.o -o lesson03_sum_native
./lesson03_sum_native
```

Run each next command only if the previous step completed successfully. The `-S` step produces assembly text without assembling; the `-c` step assembles that input to an object without linking; the third command links the object into a native executable. In the last command, `./` tells the shell to launch the named file in the current directory. This runs only the artifact you just built from the trusted example.

| Step | Expected artifact or effect |
|---|---|
| 1 | Assembly text `lesson03_sum.s`; no target-program output |
| 2 | Object `lesson03_sum.o`; no target-program output |
| 3 | Executable `lesson03_sum_native`; no target-program output |
| 4 | Program output 12 and normal termination |

Use the already-known file listing method to confirm each artifact exists. You may inspect the assembly file as text, but do not interpret its lines as universal instructions. Do not try to run the assembly or object file. Do not open binary objects in a text editor for modification. No specific compiler version or optimization output is required. If a step fails, record the diagnostic and stop the native demonstration rather than trying unapproved fixes.

**Paper alternative:** Draw the native pipeline from section 7.1 and label each artifact, including the executable. Explain which step translates assembly, which combines build inputs, and which finally runs the target program. Mark the evidence as conceptual, not a real build.

### 9.6 Evidence and completion

Use a table like this in your private notes. Fill actual observations yourself; the expected results are not observations.

| Case | Predicted result | Actual result | Evidence class | Interpretation |
|---|---|---|---|---|
| A | 12 | | | Normal evaluation |
| B | code; Translation finished; 12 | | | Translation followed by target execution |
| B comparison | code; Translation finished | | | No target execution requested |
| C syntax | SyntaxError; no first-line stdout | | | Invalid complete block |
| C runtime | Execution started; ZeroDivisionError | | | Failure after evaluation begins |
| D optional | Assembly, object, executable, then 12 | | | Build artifacts before target run |

Record version, implementation, command, expected result, actual output, whether it succeeded and discrepancies. If using the POSIX shell, `echo $?` immediately after a command reports its exit status; PowerShell users can inspect `$LASTEXITCODE` immediately after a native command. Exact diagnostic messages vary. Do not record unrelated files or sensitive paths. If live execution is unavailable, paper answers are valuable conceptual evidence, but actual execution is pending. Keep optional artifacts private; close the sessions when finished. Do not delete anything outside this lesson workspace.

## 10. Common misconceptions and corrections

| Misconception | Correct explanation |
|---|---|
| Source text is already executable CPU instructions. | Source text expresses a program; a suitable implementation prepares or evaluates it. |
| A compiler must output an executable. | Its target can be assembly, bytecode, object code or another representation. |
| A compiler and an assembler are the same thing. | Their normal abstraction levels and inputs differ, although both translate. |
| An assembler executes the addition described by its input. | It encodes instructions; target execution is a separate event. |
| Python is never compiled. | CPython typically compiles source to bytecode before evaluating it. |
| An interpreter reads every source line individually and immediately executes it. | Implementations can parse entire blocks and evaluate intermediate forms. |
| A syntax error on a later line of a complete Python script allows the earlier lines to run normally. | The invalid complete script cannot be compiled for normal execution; separate blocks are a different case. |
| Bytecode can directly run on any physical CPU. | Ordinary CPython bytecode needs its compatible evaluation machinery. |
| A successful build proves correct behavior. | Execution and requirement validation remain necessary. |
| The language alone determines performance. | Implementation, libraries, algorithms, inputs, configuration and hardware all matter. |
| A missing runtime library is a compiler syntax error. | It can be a loading/startup issue even after a successful build. |

## 11. Independent practice and mastery verification

Attempt these tasks without reading the answer checkpoints first. Use paper diagrams and synthetic numbers. Repeat the safe Python demonstration only if an authorized interpreter is available.

### Exercise A — classify components and artifacts

Identify each as source, compiler, assembler, intermediate artifact, execution engine, native executable or result: (1) `lesson03_sum.c`, (2) GCC's high-level translation component, (3) `lesson03_sum.s`, (4) the assembly encoding component, (5) `lesson03_sum.o`, (6) the linked native application, (7) CPython's bytecode evaluation engine, (8) the visible number 12. Some categories overlap: explain why.

### Exercise B — draw and reason about structure

Draw simplified trees for `9 - 2 * 3` and `(9 - 2) * 3`. Predict each result. Explain what parsing establishes and what evaluation establishes.

### Exercise C — separate the two stages independently

On paper, adapt the trusted Activity B example so the target source is `print(13 - 4)` and the enclosing program prints `Ready` before executing the code object. Predict the output sequence. If performing it locally, save a separate copy under a new unused name. Then omit the final execution request in another copy and predict the difference. Do not accept arbitrary input as source. Record actual results or mark the activity conceptual.

### Exercise D — choose the diagnostic boundary

For each case, select the first boundary to investigate: invalid C syntax, unsupported assembly instruction, unresolved external reference at build time, missing library at launch, valid Python expression dividing by zero, valid program using subtraction instead of addition. Explain why rerunning the same command without a change is unlikely to fix a deterministic invalid expression.

### Exercise E — teach the two routes

Draw the native C route and CPython route from memory. Use two labels, `T` for translation and `E` for execution of the target computation. Label the assembler's input and usual output. Mark the CPU and OS context. Explain why the translator's own execution is different from execution of its target program. Explain why the result alone does not identify the native instruction sequence.

### Answer checkpoints

- A: C source; compiler; assembly source (also an intermediate build representation); assembler; relocatable object; native executable; interpreter; observable result.
- B: multiplication first gives 9 - 6 = 3; parentheses first give 7 × 3 = 21. Parsing establishes structure, not the program's observed effects.
- C: with the type-name line retained, the outputs are `code`, `Ready`, `9`. Without `exec(compiled)`, only `code` and `Ready` appear. If you chose not to retain the type-name line, the corresponding output omits `code` in both runs.
- D: compiler, assembler, linker, loader/startup, runtime evaluation, logic validation. Read the phase-specific evidence before making changes.
- E: compare your diagrams with section 7. The native example translates before the executable run; the ordinary CPython example translates before bytecode evaluation, in its runtime context. Both use physical CPU instructions and OS support.

### 11.1 Knowledge assessment

Answer in your own words before consulting the checkpoints.

| ID | Question |
|---|---|
| Q01 | Why does opening a source file not establish that the source program ran? |
| Q02 | What is the distinction between syntax and semantics? |
| Q03 | What does a compiler consume and what are two possible output representations? |
| Q04 | What does an assembler consume and commonly produce? |
| Q05 | What is an AST, and why can parentheses change the tree? |
| Q06 | What is the purpose of an intermediate representation? |
| Q07 | What is the difference between AOT translation and evaluation? |
| Q08 | How can CPython compile source and still interpret bytecode? |
| Q09 | Why is a bytecode instruction not necessarily a native CPU instruction? |
| Q10 | Why can `print(` prevent normal execution of a complete script while `print(7 / 0)` fails during evaluation? |
| Q11 | How would you distinguish a compiler diagnostic from a loader failure? |
| Q12 | Why does successful compilation not prove correctness or performance? |

**Self-check:** Q01 stored representation versus execution; Q02 grammar versus behavior; Q03 source or IR to another representation, e.g. assembly or bytecode; Q04 assembly to object/machine representation; Q05 structural tree grouping operations; Q06 useful representation for analysis/transformation; Q07 preparation before execution versus carrying out behavior; Q08 compile to code object then evaluate; Q09 abstract machine instructions versus physical ISA; Q10 invalid syntax versus valid source with an exception during execution; Q11 translation diagnostic versus failure preparing a program for execution; Q12 valid translation does not prove that requirements are met or measure runtime cost.

### 11.2 Lesson completion gate

The following is a formative self-assessment for this lesson, not a replacement for the module's final acceptance criteria. Aim for at least 10/12 accurate answers, with Q03, Q04, Q08 and Q11 correct. Explain and correct every missed question before considering the concept mastered.

- [ ] I can classify source, assembly, bytecode and native code without confusing their roles.
- [ ] I can draw both execution paths independently and identify where translation and evaluation happen.
- [ ] I can explain the assembler input and output, including why an object may need further build steps.
- [ ] I can distinguish syntax, runtime and loader failures from their evidence.
- [ ] I can reject the claim that interpreted languages never compile.
- [ ] I completed the guided and independent practice at the available evidence level, recording any pending live observations honestly.
- [ ] I can explain why successful output does not prove the exact instructions or production readiness.

If a critical item is weak, reread the matching section, draw a new diagram, use a different synthetic arithmetic example, then repeat the assessment. If a tool is unavailable, distinguish conceptual readiness from practical verification. Optional C activity may remain unperformed without blocking conceptual mastery; do not claim native build evidence in that case.

## 12. Learning notes and next lesson

Record the date, lesson filename, your own definition of compiler/assembler/interpreter, the two execution diagrams, one initially incorrect belief, the correction, the predicted versus observed results, any tool limitations, and the weakest remaining concept in `learning-notes.md` when maintaining your module notes. Do not copy expected output into the actual-results column. The notes should help you reconstruct the reasoning later, not just reproduce terms.

**Retention summary:** source is a representation of a program; compilers translate representations; assemblers encode target-specific assembly; interpreters evaluate language operations; implementations can combine translation and evaluation. The CPU ultimately executes native instructions, including those belonging to the implementation itself. Build success, successful execution and fulfillment of a requirement are different claims.

**Next scheduled lesson:** `04-compilation-linking-and-loading-overview.md`.

You will extend the native build route into separate compilation, object files, symbol resolution, linking and loading. Do not attempt to implement a linker or loader at this stage. Complete the current lesson's conceptual checks and record any practical blocker before advancing.
