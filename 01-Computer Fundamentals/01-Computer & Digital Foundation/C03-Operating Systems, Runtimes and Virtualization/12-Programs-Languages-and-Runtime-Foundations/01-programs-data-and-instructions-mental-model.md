# 01 — Programs, Data and Instructions: Mental Model

## 1. Lesson identity and purpose

| Curriculum level | Original designation |
|---|---|
| Discipline | `01-Computer Fundamentals/` |
| Stage | `01-Computer & Digital Foundation/` |
| Category | `C03-Operating Systems, Runtimes and Virtualization/` |
| Module | `12-Programs-Languages-and-Runtime-Foundations/` |
| Lesson | `01-programs-data-and-instructions-mental-model.md` |
| Level | Foundational |

**Central question:** What is the difference between describing a computation and actually performing it on a computer?

A computer can store a program without running it. It can run the same program more than once with different data. And a running program can change its working state without changing the original source file. These distinctions form the foundation for understanding programming languages, runtimes, operating systems and production AI services.

### 1.1 Prerequisites

Read the module's `README.md` first. Recall the following earlier modules:

| Earlier module | Knowledge to retrieve |
|---|---|
| `01-Computer-Systems-and-Digital-Literacy/` | Computation, input, processing, output and storage |
| `02-Number-Systems-and-Digital-Data-Representation/` | Bits, bytes, binary numbers and text encoding |
| `04-CPU-Organization-and-Instruction-Execution/` | CPU instructions, registers, arithmetic and the instruction cycle |

Recall the distinction between a stored file and a process from `08-Operating-Systems-and-Process-Management/` where helpful. No ability to write Python or assembly programs is required.

**Readiness check:** Explain how the value 7 may be represented in binary, what an addition operation does, and why saving a calculation description is different from performing the calculation. If any answer is uncertain, revisit the relevant earlier lesson before continuing.

### 1.2 Learning objectives

By the end of this lesson, you should independently be able to:

1. Distinguish a problem, an algorithm, a program and its data.
2. Explain the difference between source code, a stored executable and a process.
3. Identify inputs, operations, intermediate values, output and execution state in a simple computation.
4. Describe how software execution relates to CPU instructions without treating source text as native machine code.
5. Explain why the meaning of bytes depends on their interpretation and execution context.
6. Explain how two launches of the same program can have distinct process identities and working state.
7. Produce a small computation trace and distinguish a predicted result from an observed result.

## 2. Fundamental mental model: description versus action

Imagine that you write the following instructions on paper:

1. Obtain two numbers.
2. Add the numbers.
3. Display the sum.

The paper contains a description of a computation. It does not perform the addition. A person who follows the description performs the work. On a computer, a suitable execution system performs operations specified by a program.

| Concept | Meaning in this example |
|---|---|
| Problem | Determine the sum of two numbers. |
| Algorithm | A procedure for obtaining, adding and reporting the numbers. |
| Program | An expression of the procedure in a form usable by a computing system. |
| Data | The values being processed, such as 7 and 5. |
| Execution | The actual performance of the operations. |
| Result | The computed value, 12. |
| Output | The representation of the result communicated outside the computation, such as the displayed text `12`. |

The recipe analogy helps distinguish an inactive description from activity. Its limitation is that a computer does not interpret ambiguous instructions using human common sense. Programs must obey the rules of their language and execution environment.

```text
Problem: What result is needed?
            |
            v
Algorithm: What procedure can solve it?
            |
            v
Program: How is the procedure expressed for a computing system?
            |
            v
Execution: The system performs operations on data
            |
            v
Result: What value was produced?
```

These are conceptual relationships, not a mandatory sequence of tools used by every program.

## 3. Algorithm, program and data

### 3.1 Algorithm — the method

An algorithm is a well-defined computational procedure for obtaining an intended result from specified inputs. It describes the method rather than requiring one particular programming language.

For example, a procedure to find the larger of two numbers is:

```text
Obtain a and b.
If a is greater than b, report a.
Otherwise, report b.
```

For equal numbers, this procedure reports `b`, which has the same numeric value as `a`. The steps can be written in English, pseudocode or a programming language. Pseudocode is a readable description for reasoning; it is not necessarily executable.

The method is reusable: the same comparison procedure works for 7 and 5, 2 and 9, and 4 and 4. Different implementations can express the same method. A larger application can implement many algorithms and also include configuration, error handling and user interaction. Not every running service is intended to terminate after one result; a server may repeatedly handle requests.

### 3.2 Program — the expressed computation

A program specifies behavior for a computing system. It may be expressed as source code, or distributed in another form suitable for execution. A program may consist of multiple files and depend on supporting software.

For example, this is a complete, tiny Python source program:

```python
print(7 + 5)
```

Read it as: evaluate the addition of 7 and 5 and ask Python to output the resulting value as text. The expected output, if this source runs successfully in an ordinary Python 3 environment with standard output connected normally, is:

```text
12
```

The quotation-free `7` and `5` in the source are numeric literals: text representing numeric values. The `+` symbol expresses addition here. The `print(...)` call requests output. These source-level elements are not a listing of native CPU instructions.

In this particular program the numbers are embedded in the source. They are operands of the addition, not values supplied by a user at runtime. A general-purpose addition program could obtain its numbers from a user, a file or another application without requiring the programmer to edit the source for every calculation.

### 3.3 Data — the values being interpreted or processed

Data is information represented in a form suitable for storage, communication or computation. Examples include integers, text, images, audio samples and recorded measurements.

Data is not always supplied from outside a program. It can be embedded in its source, received while it runs, or generated by earlier operations. Output from one computation can become input to another.

| Role | Example in an addition program |
|---|---|
| Input data | Two values, 7 and 5 |
| Intermediate data | The sum, 12, before it is reported |
| Output data | Text representing the value 12 |
| Configuration | A setting indicating which permitted operation to perform |

Code defines or selects operations; data supplies values for those operations. Configuration is also data, but it can control the program's behavior. Keeping these roles distinguishable helps engineers identify whether a failure originated in the logic, the input or the environment.

## 4. Instructions and internal working mechanisms

### 4.1 What is an instruction?

At the algorithm level, an instruction can mean a human-readable step such as “add two values.” At the machine level, a CPU instruction is an encoded operation defined by the processor's instruction set architecture (ISA). These meanings are related but not interchangeable.

A native instruction may specify an arithmetic operation, transfer data, compare values or change the execution path. The CPU interprets its encoding according to the ISA. Values used by an operation are called operands.

| Level | Example | Who or what interprets it? |
|---|---|---|
| Algorithm step | Add two values. | A person or an implementation of the method |
| Source expression | `7 + 5` | A language implementation |
| Native CPU instruction | An encoded integer-add operation on a particular ISA | The compatible processor |

A language implementation connects the source-level behavior to machine execution. The processor ultimately performs native operations, including operations belonging to the implementation itself. A source expression can require multiple machine instructions, or be simplified before execution. Do not assume that each `+` in source code produces exactly one hardware addition instruction.

### 4.2 The CPU, memory and state

Recall the simplified CPU model from module 04:

```text
        Instruction information
                   |
                   v
         Fetch and decode operation
                   |
                   v
     Obtain operands from appropriate locations
                   |
                   v
           Perform the operation
                   |
                   v
      Update relevant registers / memory / control state
                   |
                   v
         Continue with the execution path
```

The CPU's registers hold working information; arithmetic hardware can operate on values; memory provides instructions and data as required. The program counter participates in tracking the instruction execution position. Real processors may overlap operations or use other internal optimizations. The diagram describes the logical model, not an exact hardware timing diagram.

For a conceptual addition, imagine two working registers holding 7 and 5. An arithmetic operation produces 12 and places the result in another register. A later operation may transfer the result to memory. This example illustrates what machine-level operations can do; it does **not** establish that the Python expression above actually uses these registers or this precise sequence.

### 4.3 State — what is true at a given point during execution

Execution state is the information that describes the computation at a particular point: its current values, progress and relevant context. Some of it belongs to the application, and some belongs to the runtime, CPU or operating system.

Consider this source example, which you only need to read:

```python
total = 7
total = total + 5
print(total)
```

Here `total` is a name used to refer to a value. Read `=` as assignment rather than mathematical equality. The second line computes a new value from the previous value and 5, then rebinds the name `total` to the result.

| Point in the conceptual trace | Value referred to by `total` | Output so far |
|---|---:|---|
| Before the first statement | Not yet assigned by this example | None |
| After the first statement | 7 | None |
| After the second statement | 12 | None |
| After the third statement | 12 | `12` |

The working state changes during execution. The saved source need not change at all. Python integers themselves are immutable; in this example it is the name binding and overall execution state that change, not the integer object 7 turning into 12. Actual memory layout and instruction execution are not established by this conceptual trace.

### 4.4 Instructions and data are both represented by bits

Stored information does not carry a universal meaning simply because it is binary. For example, consider this eight-bit pattern:

```text
01000001
```

| Interpretation | Meaning |
|---|---|
| Unsigned 8-bit integer | 65 (64 + 1) |
| ASCII character encoding | `A` |
| Part of a native instruction encoding | Depends on the ISA, surrounding bytes and decoding context |

The third row does not claim this byte is a complete or valid instruction on every processor. An ISA may require multiple bytes, particular alignment and specific encoding rules.

A processor fetches instruction information along an execution path and decodes it according to its ISA. A data access instead obtains values for computation. In a system with stored programs, instruction bytes can also be read or copied as data by appropriately authorized software. Source text can likewise be examined as data by an editor or processed by a language implementation as source code. Execution permissions and other controls can restrict where instruction fetching is allowed.

**Key distinction:** A byte pattern alone does not tell you whether it represents an instruction, a character or a number. The representation rules, access context and system behavior determine its role. Do not try to execute arbitrary bytes to investigate this principle.

## 5. From stored program to running process

### 5.1 Source file, executable and process

| Entity | Definition | Example |
|---|---|---|
| Source file | Stored text expressing a program in a programming language. | `add.py` containing `print(7 + 5)` |
| Native executable image | An artifact with machine-code and supporting format information usable by a compatible execution environment. | A built calculator executable |
| Language implementation | Software that implements a programming language's behavior. | A Python interpreter/runtime |
| Process | An operating-system-managed execution context for a running program. | An instance of Python executing a script |
| Thread | A path of execution within a process that the OS can schedule in ordinary desktop/server systems. | The thread evaluating a simple script |
| PID | A process identifier assigned within the relevant operating-system context. | An illustrative PID of 2101 |

A source file is not necessarily a native executable. A Python script is ordinarily processed by a Python implementation, which itself runs as software. A native program can instead be launched from a compatible executable image. The detailed translation and loading mechanisms belong to later lessons.

### 5.2 What changes when the program is executed?

For a conventional OS-hosted program, the following is a useful high-level model:

```text
Stored artifact                 Active execution context
-------------------             --------------------------
Source / executable   ------->   Process with assigned resources
                                 |-- Working memory and data
                                 |-- One or more threads
                                 |-- Process identity (PID)
                                 `-- Access to permitted I/O resources
                                            |
                                            v
                                  CPU executes native instructions
                                            |
                                            v
                                  Effects, results or output
```

A process is not merely a copy of a file placed in RAM. It includes a set of resources and an execution context. While a process exists, its threads may be running, ready to run or waiting. A process need not occupy a CPU continuously. The OS coordinates scheduling and access to resources.

The diagram is intentionally abstract. It does not prescribe whether launching creates a new process, replaces an existing process image, or reuses an already-running language environment. Here we use the simple case of separately launched instances. Lesson 08 will explain launch mechanisms more precisely.

### 5.3 Same program, two separate executions

Imagine a general addition application that accepts two numbers when it runs. Launch two separate instances of that application and give them different input values.

```text
                  Same stored addition program
                         /            \
                        /              \
              Separate launch A      Separate launch B
                      |                      |
              Process A (PID 2101)   Process B (PID 2102)
              Input: 7, 5            Input: 20, 3
              Working sum: 12        Working sum: 23
              Output: 12             Output: 23
```

Both PIDs are fictional. This is a paper illustration, not an observation of actual processes.

The application logic is the same in both cases, but the execution contexts and their ordinary private working state are distinct. Some read-only code or explicitly shared resources may be common. The processes may even interact with the same external file or service, so separate processes do not imply that all data or effects are isolated.

If process A terminates normally, process B does not automatically terminate merely because it uses the same program. The stored program is not ordinarily deleted by either termination. A particular application could deliberately implement different behavior, such as deleting a file or coordinating a shutdown. The diagram assumes no such coupling.

A PID identifies a process, not the program's filename or permanent identity. Identifiers can be reused after processes end. A PID is therefore not proof, on its own, of what code a process is executing.

## 6. Worked example — trace a computation from input to output

**Problem:** Calculate the sum of 7 and 5.

**Algorithm:** Obtain the two values, add them, and report the result.

| Step | Operation (conceptual) | Data / state after the step | Classification |
|---|---|---|---|
| 1 | Obtain first value | A = 7 | Input data |
| 2 | Obtain second value | A = 7, B = 5 | Input data |
| 3 | Add A and B | A = 7, B = 5, sum = 12 | Processing and intermediate result |
| 4 | Report sum | Text `12` communicated to output | Output |

Arithmetic check: 7 + 5 = 12, and 12 - 5 = 7.

```text
    7  ----\
            + ----> 12 ----> Report result
    5  ----/
```

This trace models a general procedure; the earlier Python example hard-codes the values instead of reading them from an external input. The table represents the intended logical behavior, not actual CPU instructions, runtime events or an OS trace.

Change the inputs to 9 and 4 without changing the abstract addition algorithm. The predicted sum becomes 13. If the application instead reports 5, the output disagrees with its intended behavior. A wrong result can arise from different logic, wrong input, or other execution conditions. Inspect the evidence before attributing the failure to a specific component.

## 7. Why this mental model matters in engineering

| Application | Program / logic | Data and execution context | Engineering significance |
|---|---|---|---|
| Batch data-processing job | Validate and transform records | A particular batch and job state | Separate input problems from transformation defects. |
| Backend service | Handle a request | Request fields, application state and service resources | Investigate individual requests without confusing them with a whole service process. |
| ML inference service | Run preprocessing and model inference | Input features, model parameters and request state | Distinguish implementation problems, model behavior and input quality. |
| AI agent application | Apply orchestration logic to a task | User input, workflow state and permitted tool results | Keep untrusted data distinct from authority to perform an action. |

In an inference service, model weights are numerical data used by computation. The model architecture and runtime determine how the weights and inputs are used. A request is not necessarily a separate OS process: one worker can serve many requests, and multiple workers may use the same implementation.

Separating code, configuration and inputs allows a team to change approved settings or process new data without editing application logic every time. It can also make debugging, testing and reproducibility easier. Reproducibility may additionally require recording the runtime version, dependency versions, model version, inputs and relevant execution settings. Identical source alone is not sufficient to guarantee identical behavior.

## 8. Guided practical activity — predict, compute and classify

**Purpose:** Reinforce the mental model using a trusted local calculator and a paper trace. This is a lesson-level micro-activity, not the module's later guided lab or assessed project.

**Tools:** Paper or an existing plain-text editor; an already available calculator on an authorized device. Use synthetic numbers only. If saving notes, use the private workspace established in module 00. No installation, administrator access, shell command, network service or process inspection is required. If a calculator is unavailable, do the paper trace and mark application observation pending.

1. Write the four-step addition procedure from section 6 in your own words.
2. Before touching the calculator, predict the result for each row below.
3. Use the calculator to enter the arithmetic expression and evaluate it. Record the actual displayed result and whether it agrees with the prediction. A calculator may require an equals key or a similar evaluate action.
4. Label the operands, addition operation, result and output in each case.
5. Draw the two-instance diagram from section 5.3, using different fictional PIDs and your own inputs. This is a paper exercise only. Do not claim that two processes were observed; a particular calculator may reuse an existing process.
6. Read the provided Python expression `print(7 + 5)` and predict its output. Python execution is not required until the later interpreter lesson.

| Case | Input values | Operation | Predicted result (fill first) | Observed calculator result (fill after running) | Evidence class |
|---|---|---|---|---|---|
| A | 7, 5 | Addition | | | |
| B | 9, 4 | Addition | | | |
| C | 20, 3 | Addition | | | |

**Answer check after predicting:** A = 12; B = 13; C = 23.

**Evidence record:** Record the case, expression, predicted value, actual displayed value if obtained, and any discrepancy. Label a paper result as predicted or calculated on paper; label a result as observed only if you actually saw it in the application. The calculator output verifies that particular calculation at the interface, not the application's internal instruction sequence, PID or memory contents.

**Completion check:** Explain what stayed the same and what changed across the three computations. Demonstrate that you can separate the operation from its operands and the resulting value. If access is unavailable, record the blocker instead of inventing observations.

## 9. Common misconceptions and corrections

| Misconception | Correct mental model |
|---|---|
| A program and a process are the same. | A program specifies behavior; a process is an active execution context. |
| Reading a script runs it. | Reading source as text is not executing the program described by it. Some editors have separate execution features. |
| Every source statement is one CPU instruction. | Translation and runtime work can change the number and arrangement of native instructions. |
| The CPU directly executes Python source characters. | A language implementation supplies the execution machinery; the CPU executes compatible machine instructions. |
| A number always has the same meaning regardless of encoding. | The interpretation depends on the representation and context. |
| Changing a working value changes the source file. | Execution state and persistent program artifacts are distinct. |
| Two instances always share all state, or always share none. | Ordinary process-private state is distinct, while selected resources can be shared. |
| Closing a running instance deletes its program. | Termination ordinarily releases execution resources rather than deleting the stored program. |
| A correct-looking output proves every internal mechanism is correct. | Output is evidence of a result; internal mechanisms require appropriate additional evidence. |

## 10. Independent practice

Attempt these exercises without copying the worked examples. Use paper first; an authorized calculator is optional for confirming arithmetic.

### Exercise A — computation classification

A warehouse tool obtains counts of 18 and 7 items from two bins, adds them and reports the combined count. Identify the problem, algorithm, program (describe its role), input data, operation and output. Draw a four-step trace.

### Exercise B — working state

Read the following source without executing it:

```python
count = 10
count = count + 3
count = count + 2
print(count)
```

Record the value referred to by `count` after each assignment, and the expected output. Does any of this require rewriting the source file while it runs?

### Exercise C — representation

Explain two interpretations of `01000001`. Then explain what additional knowledge is needed before deciding whether bytes form a valid native instruction.

### Exercise D — process identity and independence

Imagine two separately launched instances of an addition program. One receives 14 and 6; the other receives 3 and 8. Draw both contexts, including fictional PIDs, inputs, working sum and output. Explain what ordinarily happens to the stored program and to the other instance when the first one terminates normally. Name one possible shared resource.

### Exercise E — classify the saved artifact and result

For a hypothetical program run, classify each entry: saved `add.py`; a separate input file holding numeric values; PID 3104; addition operation; displayed text `12`. Explain why the PID and displayed value are not instructions merely because they can be represented as numbers or bytes.

### Self-check answers — open only after attempting

- **A:** Determine combined count; obtain both counts, add and report; software expressing that procedure; 18 and 7; addition; 25 (reported output). The trace should distinguish input acquisition, processing and reporting.
- **B:** 10, 13, 15; expected output `15`. The source does not need to be rewritten; the binding of `count` changes.
- **C:** Unsigned integer 65; ASCII character `A`. An ISA, relevant byte sequence, alignment/format rules and execution context are needed to interpret native instructions correctly.
- **D:** Sums 20 and 11. The process contexts are separate; normal termination of the first does not by itself remove the stored program or terminate the other. Both could access a shared read-only file, for example.
- **E:** Source artifact; input data artifact; process identifier; operation; output data. The role of a representation depends on its context and use, not its numeric appearance.

## 11. Knowledge assessment and mastery verification

Answer these questions in your own words before consulting the checks.

| ID | Question | Checkpoint after attempting |
|---|---|---|
| Q1 | What is the difference between an algorithm and a program? | Method versus an expression usable by an execution system. |
| Q2 | Why does a saved script not compute anything merely by being stored? | Storage alone does not perform the specified operations. |
| Q3 | In `print(7 + 5)`, what are the values, operation and expected output? | 7 and 5; addition and output request; text `12`. |
| Q4 | Is the source expression itself a native CPU instruction? | No; a language implementation mediates execution. |
| Q5 | What changes when the name `total` is assigned a new value? | Working execution state; the original source need not change. |
| Q6 | Can the same bits represent different kinds of information? | Yes, under different representation and interpretation rules. |
| Q7 | How does a process differ from a source file or stored executable? | The process is an OS-managed execution context, not merely a stored artifact. |
| Q8 | Why can two launches of the same program produce different outputs? | Inputs and execution contexts may differ. |
| Q9 | Does closing one of two independently launched instances delete the program? | No, not as a normal consequence of process termination. |
| Q10 | Does calculator output establish the precise CPU instructions used? | No; interface observation and internal execution evidence are distinct. |

### 11.1 Lesson completion gate

Use this formative self-assessment; it does not replace the final module mastery assessment or project acceptance contract.

- [ ] Explain algorithm, program, data, instruction and process without relying on memorized wording.
- [ ] Trace 7 + 5 and label the inputs, operation, result and output.
- [ ] Distinguish source text from native CPU instructions.
- [ ] Demonstrate the difference between saved source and changing execution state.
- [ ] Explain the context-dependent meaning of instruction and data bytes.
- [ ] Draw two independent process contexts referring to the same program and explain ordinary termination behavior.
- [ ] Complete exercises A–E and correct any mistakes.
- [ ] Complete the guided activity, or clearly record any pending calculator observation.
- [ ] Answer all ten knowledge questions correctly after remediation, including Q4, Q6, Q7, Q9 and Q10 without notes.

If you struggle with binary interpretation, revisit module 02. If you confuse source expressions and CPU instructions, revisit module 04 and the distinction in section 4. If you confuse programs and processes, revisit section 5 and module 08. Repeat a different example after correcting the misconception; do not merely memorize the answer. If a practical observation is pending, mark it separately from conceptual mastery.

## 12. Learning notes and next lesson

In `learning-notes.md` (or temporary private notes until that file is available), record:

- The distinction between a program and a process in your own words.
- One analogy and its limitation.
- Your computation trace and two-process diagram.
- One corrected misconception about instructions, data or state.
- Any actual calculator evidence, remaining uncertainty and revisit plan.

**Remember:** A program describes behavior. Data supplies or represents values. Execution carries out operations and changes state. A process provides the operating-system context in which ordinary application execution occurs. The result is not the same thing as the instructions used to obtain it.

**Next scheduled lesson:** `02-high-level-languages-assembly-and-machine-language.md`.

The next lesson distinguishes the representations used to express programs. Detailed translation, linking, loading, interpreter operation, runtime compatibility and the full program lifecycle remain in their designated later lessons.
