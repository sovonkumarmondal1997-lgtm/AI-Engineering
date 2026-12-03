# 12 — Programs, Languages and Runtime Foundations

## 1. Module identity

| Field | Details |
|---|---|
| Parent discipline | `01-Computer Fundamentals/` |
| Parent stage | `01-Computer & Digital Foundation/` |
| Parent category | `C03-Operating Systems, Runtimes and Virtualization/` |
| Module | `12-Programs-Languages-and-Runtime-Foundations/` |
| Level | Foundational, beginner-friendly |
| Learning format | Theory, small demonstrations, guided lab, independent practice, integrated project and mastery assessment |

This README is the starting point and navigation guide for the module. Read it before the first theoretical lesson. Return to it after the final assessment to check whether you have achieved the objectives. It does not replace the individual lessons, laboratory instructions or project acceptance criteria.

## 2. What you will learn and why

The central question is: **How does a human-readable program become a running computation on a real computer?**

You already have a foundation in computer hardware, data representation, CPU instructions, operating systems, memory, files and terminal operation. This module connects those ideas through the lifecycle of a program.

Consider the following Python source:

```python
print(7 + 5)
```

The text is a description of computation, not a running computation. The values 7 and 5 are inputs to an addition operation, and the expected displayed result is 12. To produce that result, a suitable Python implementation must execute the program. The computer's CPU executes native machine instructions, including those used by the runtime. Output reaches its destination through the runtime and the operating system's I/O facilities.

Two conceptual execution paths will organize your learning:

```text
Illustrative native build and execution path

Source files
    |
    v
Compilation and assembly
    |
    v
Object files -- linking --> Executable image
                               |
                               v
                    OS loading / process context
                               |
                               v
                    Native instruction execution
                               |
                               v
                      I/O and termination
```

```text
Illustrative CPython execution path

Python source file
    |
    v
CPython interpreter process (started by a launcher)
    |
    v
Source compilation to Python bytecode
    |
    v
Runtime evaluation of bytecode
    |
    v
Native CPU instructions executed by the runtime
    |
    v
I/O and termination
```

These diagrams show typical conceptual relationships, not recorded execution traces or universal implementation sequences. The OS supports process execution, scheduling, memory and I/O throughout; it does not translate every line of source code. Native libraries, dynamic loading, runtime initialization and implementation-specific optimizations can add further steps.

### Why this matters in engineering

| Situation | How this module helps |
|---|---|
| A Python script does not start | Separate interpreter selection, command resolution and source errors. |
| An application cannot find a library | Identify the difference between a language-level import and a native library dependency. |
| A program produces incorrect output | Separate semantic correctness from a successful exit status. |
| A service runs on one machine but fails on another | Investigate architecture, runtime, operating system and binary compatibility. |
| An AI application uses a compiled numerical library | Understand that a Python interface can depend on native components and compatible runtime artifacts. |
| A service exits unexpectedly | Identify the relevant failure boundary before attempting a fix. |

You are learning the systems reasoning needed to build and diagnose software later, not implementing compilers or training models in this module.

## 3. Prerequisites and readiness

Review the following upstream modules at the depth needed for this module. The numbers identify original curriculum modules; the table is a readiness guide, not a new mandatory curriculum ordering.

| Upstream module | Knowledge to retrieve |
|---|---|
| `01-Computer-Systems-and-Digital-Literacy/` | Computation, program, data, hardware/software and abstraction. |
| `02-Number-Systems-and-Digital-Data-Representation/` | Bits, bytes, binary representation and text encoding. |
| `03-Digital-Logic-and-Computer-Building-Blocks/` | Digital operations, state and basic CPU building blocks. |
| `04-CPU-Organization-and-Instruction-Execution/` | ISA, registers, program counter, instruction execution. |
| `05-Memory-Architecture-and-Hierarchy/` | Memory addresses, memory hierarchy and locality. |
| `06-Storage-Devices-and-Data-Persistence/` | Persistent files versus volatile execution state. |
| `07-Motherboard-Buses-Devices-and-System-Boot/` | System boot versus launching an application. |
| `08-Operating-Systems-and-Process-Management/` | Processes, threads, scheduling, user/kernel boundary and system calls. |
| `09-Operating-System-Memory-Management/` | Virtual memory, address spaces, stack and heap concepts. |
| `10-Filesystems-Files-and-Data-Formats/` | Paths, file types, permissions and file access. |
| `11-Terminal-Shell-and-Linux-Fundamentals/` | Commands, arguments, working directory, streams, quoting and exit status. |

### 3.1 Readiness diagnostic

Answer in your own words before consulting previous notes.

1. How is a stored program file different from a running process?
2. What does a CPU execute, and what are the roles of registers and the program counter?
3. Why is a virtual address not necessarily a physical RAM address?
4. What are a path, current working directory, environment variable and exit status?
5. How do standard output and standard error differ? How can you safely inspect a process you launched?
6. What is the difference between an ordinary user-space function call and a system call?

For each answer, mark **ready**, **needs revisit**, or **not yet understood**. Revisit the corresponding module if your explanation is unclear. You do not need to memorize implementation details to begin. Basic arithmetic, short command reading and safe use of a private workspace are sufficient.

No prior ability to write Python or C programs, assembly code, compilers or package-management configurations is required. Provided examples will be explained as you encounter them.

## 4. Learning objectives

By the end of the module, you should be able to independently:

- [ ] Distinguish programs, source files, data, instructions, processes, threads and runtimes.
- [ ] Explain high-level languages, assembly, native machine code and bytecode at the appropriate abstraction levels.
- [ ] Distinguish compiler, assembler, interpreter, linker, loader and runtime responsibilities.
- [ ] Describe a typical native build path and a CPython execution path, including the role of just-in-time (JIT) compilation where applicable.
- [ ] Launch a trusted local script using an identified interpreter and distinguish shell commands from the Python REPL.
- [ ] Trace a running program through its process context, memory, CPU execution and I/O.
- [ ] Explain function calls, conceptual stack frames and return addresses without assuming one universal physical frame layout.
- [ ] Identify arguments, environment configuration, standard streams and exit status.
- [ ] Recognize application dependencies, runtime mismatches and different failure boundaries.
- [ ] Distinguish API (application programming interface), ABI (application binary interface) and ISA (instruction set architecture) compatibility.
- [ ] Produce a reproducible, privacy-safe execution dossier that distinguishes predictions, observations, inferences and simulations.

An objective is not complete merely because its lesson has been read.

## 5. Scope and depth

| Depth | What belongs here |
|---|---|
| Core learning | Execution mental models, translation and artifact roles, interpreter use, process launch, calls and frames, I/O, dependencies, error classification, compatibility and evidence. |
| Awareness only | Abstract syntax trees, relocation, symbol resolution, JIT warm-up, native calling conventions, wheel compatibility tags and dynamic libraries. |
| Deferred | Compiler construction, assembly programming, loader implementation, reverse engineering, advanced debugging and profiling, garbage collector implementation, Python packaging workflows, GPU kernels and runtime performance tuning. |

Learn to explain the mechanisms accurately without needing to implement them. The later programming, systems, DevOps and AI disciplines provide deeper practical treatment.

## 6. Original module project tree

```text
12-Programs-Languages-and-Runtime-Foundations/
├── 01-programs-data-and-instructions-mental-model.md
├── 02-high-level-languages-assembly-and-machine-language.md
├── 03-source-code-compiler-assembler-and-interpreter.md
├── 04-compilation-linking-and-loading-overview.md
├── 05-executables-object-files-and-shared-libraries.md
├── 06-runtime-virtual-machines-bytecode-and-jit-intuition.md
├── 07-python-interpreter-and-repl-orientation.md
├── 08-what-happens-when-a-program-starts.md
├── 09-function-calls-stack-frames-and-return-address-intuition.md
├── 10-arguments-environment-and-standard-streams.md
├── 11-application-dependencies-and-runtime-compatibility.md
├── 12-syntax-errors-runtime-errors-and-system-errors.md
├── 13-tracing-source-to-operating-system-to-cpu.md
├── 14-api-abi-and-binary-compatibility-fundamentals.md
├── Labs/
│   ├── 01-trace-a-provided-program-from-file-to-process-guided-lab.md
│   ├── 02-independent-practice-and-evidence.md
│   └── README.md
├── Projects/
│   ├── 01-trace-a-provided-program-from-file-to-process.md
│   ├── README.md
│   └── project-acceptance-criteria.md
├── README.md
├── learning-notes.md
├── module-review-and-mastery-check.md
└── practice-questions.md
```

The module contains **24 files**: 14 numbered theory lessons, three laboratory documents, three project documents and four root-level supporting documents (including this README).

## 7. Theory lesson navigation

Study lessons 01–14 in numerical order. Each entry identifies what you should be able to explain after studying the corresponding file. Follow its worked examples, small activities and mastery checks before advancing.

| Lesson file | Learning focus and checkpoint |
|---|---|
| [01 — programs, data and instructions](01-programs-data-and-instructions-mental-model.md) | Distinguish stored descriptions, inputs, operations, execution state and results. |
| [02 — high-level languages, assembly and machine language](02-high-level-languages-assembly-and-machine-language.md) | Explain the abstraction ladder from human-readable code to ISA-specific instructions. |
| [03 — source code, compiler, assembler and interpreter](03-source-code-compiler-assembler-and-interpreter.md) | Identify translation and execution responsibilities without assuming a language always uses a single strategy. |
| [04 — compilation, linking and loading](04-compilation-linking-and-loading-overview.md) | Trace a typical native build and distinguish build-time linking from launch-time loading. |
| [05 — executables, object files and shared libraries](05-executables-object-files-and-shared-libraries.md) | Classify artifacts by purpose, not merely extension. |
| [06 — runtime virtual machines, bytecode and JIT](06-runtime-virtual-machines-bytecode-and-jit-intuition.md) | Explain abstract execution machines, runtime evaluation and implementation-dependent optimization. |
| [07 — Python interpreter and REPL](07-python-interpreter-and-repl-orientation.md) | Identify the interpreter, use an interactive session and run a trusted script. |
| [08 — what happens when a program starts](08-what-happens-when-a-program-starts.md) | Explain process creation or image replacement, initialization, scheduling and termination. |
| [09 — function calls, stack frames and return addresses](09-function-calls-stack-frames-and-return-address-intuition.md) | Draw nested calls and returns; distinguish logical frames from native storage. |
| [10 — arguments, environment and standard streams](10-arguments-environment-and-standard-streams.md) | Predict the program's inputs, outputs and exit status separately. |
| [11 — application dependencies and runtime compatibility](11-application-dependencies-and-runtime-compatibility.md) | Identify missing dependencies and platform/runtime constraints. |
| [12 — syntax, runtime and system errors](12-syntax-errors-runtime-errors-and-system-errors.md) | Classify failure boundaries and distinguish errors from incorrect successful computations. |
| [13 — tracing source to OS to CPU](13-tracing-source-to-operating-system-to-cpu.md) | Integrate all layers into a trace, with explicit evidence boundaries. |
| [14 — API, ABI and binary compatibility](14-api-abi-and-binary-compatibility-fundamentals.md) | Explain interface, binary-level and ISA constraints on interoperability. |

## 8. Recommended study sequence

The directory listing is an inventory, not a literal execution schedule. In particular, read the project acceptance criteria before attempting the project.

| Phase | Study order | Exit checkpoint |
|---|---|---|
| Orientation | `README.md`; readiness diagnostic; initialize personal learning notes | State the central question, prerequisites and scope. |
| A — Representation | Lessons 01–03 | Classify artifacts and translation responsibilities. |
| B — Build and runtime | Lessons 04–07 | Draw build stages and contrast CPython with a native execution path. |
| C — Process and environment | Lessons 08–11 | Describe launch, calls, inputs, outputs and dependencies. |
| D — Failure and integration | Lessons 12–14 | Classify failures, trace all layers and reason about compatibility. |
| Guided laboratory | `Labs/README.md`, then `Labs/01-trace-a-provided-program-from-file-to-process-guided-lab.md` | Record predictions, real observations and corrections. |
| Independent laboratory | `Labs/02-independent-practice-and-evidence.md` | Repeat the reasoning with different synthetic inputs. |
| Project | `Projects/README.md`, then `Projects/project-acceptance-criteria.md`, then `Projects/01-trace-a-provided-program-from-file-to-process.md` | Produce and defend a reproducible execution dossier. |
| Formative assessment and review | `practice-questions.md`, finalize `learning-notes.md`, then `module-review-and-mastery-check.md` | Remediate gaps and verify all applicable gates. |

Initialize notes during orientation, using the roadmap's note-taking approach until the supporting file is available. Update them throughout the module; do not postpone recording misconceptions and evidence until the end.

Optional pacing: one 45–75 minute session per theory lesson and four to six 45–90 minute sessions for labs, project and review. Adjust according to readiness and demonstrated understanding, not a fixed deadline.

### 8.1 How to study each lesson

1. Retrieve the relevant prerequisite concepts without looking at notes.
2. Read the new explanation and identify the participating components.
3. Draw a mental model or write a small example.
4. Predict what the example or practical activity should produce.
5. Perform the authorized activity, or complete the specified paper exercise.
6. Compare predictions with observations; explain any discrepancy.
7. Answer the mastery questions independently and update personal notes.
8. Revisit any weak concept and use a different example to test your correction.

## 9. Practical environment and safety

Use the private, authorized workspace established in the stage overview. A normal non-administrator account, a plain-text editor, a terminal and an already-installed Python 3 interpreter are sufficient for the core practical exercises. The roadmap uses CPython 3.13 as a teaching reference, not a required installation version.

| Preparation | Safe approach |
|---|---|
| Workspace | Dedicated folder for synthetic exercises; avoid unrelated or shared files. |
| Interpreter | Use the approved existing Python 3 launcher; verify its identity in lesson 07 before script execution. |
| Platform | Use the instructions for your actual shell and OS. Do not assume PowerShell and POSIX shell syntax are interchangeable. |
| Data | Use synthetic numbers, filenames and configuration values only. |
| Process inspection | Observe only the identified short-lived process launched for the exercise. |
| Cost and permissions | No paid service, GPU, network access, administrator rights or third-party package installation is required for core activities. |
| Cleanup | Close temporary sessions, confirm the bounded exercise process ended, and retain only useful sanitized evidence. |

The module uses a provided teaching fixture, `runtime_demo.py`, in later lessons and practical work. This is a learner-created sandbox artifact, not an additional curriculum-tree entry. Do not create or execute it during this orientation; follow the applicable lesson instructions when you reach them.

Read any code before running it. Do not execute unknown downloaded programs, alter global PATH or system configuration, inspect unrelated processes, print full environment variables, or expose sensitive paths or credentials. Do not deliberately trigger resource exhaustion or permission failures. If required tooling is unavailable, record the blocker and follow the earlier approved tooling guidance. Paper activities can continue; they cannot substitute for mandatory live execution evidence.

## 10. Laboratory navigation

| File | Purpose |
|---|---|
| [Labs/README.md](Labs/README.md) | Establish practical scope, prerequisites, safe preparation and the evidence protocol. |
| [Labs/01-trace-a-provided-program-from-file-to-process-guided-lab.md](Labs/01-trace-a-provided-program-from-file-to-process-guided-lab.md) | Trace a trusted script, capture outputs and status, observe its process and diagnose failures with guidance. |
| [Labs/02-independent-practice-and-evidence.md](Labs/02-independent-practice-and-evidence.md) | Repeat with changed inputs and produce an independent execution trace and failure explanation. |

The guided lab teaches the method. The independent lab demonstrates transfer without copying the guided answers.

## 11. Project navigation

The integrated project is **trace a provided program from file to process**. Your task is to explain and demonstrate its execution, not build a new application or a runtime.

| File (study order) | Purpose |
|---|---|
| [Projects/README.md](Projects/README.md) | Understand the charter, expected artifacts, scope and preparation. |
| [Projects/project-acceptance-criteria.md](Projects/project-acceptance-criteria.md) | Understand the assessment contract before executing the project. |
| [Projects/01-trace-a-provided-program-from-file-to-process.md](Projects/01-trace-a-provided-program-from-file-to-process.md) | Produce independent success/failure cases, process evidence, layered diagrams, compatibility checklist and reproducible report. |

Your final dossier should explain the problem, trusted input program, environment, expected behavior, actual outputs and exit statuses, process identity, failure reasoning, compatibility constraints, limitations, remediation and cleanup. Follow the actual project file and acceptance criteria for the specific procedures and scoring.

## 12. Evidence and engineering reasoning

Distinguish these evidence classes throughout the module.

| Class | Meaning | Example |
|---|---|---|
| Predicted | Expected before performing the activity | Predict that 7 + 5 produces 12. |
| Observed | Directly captured from an authorized run | Record the actual displayed result and reported exit status. |
| Inferred | Reasoned from the system model, without direct measurement | Explain that native instructions were executed without claiming an exact instruction sequence. |
| Simulated or paper-only | Demonstrated using a model rather than live execution | Draw what would happen if a required native library were unavailable. |

Example evidence record (illustrative; not an actual run):

| Field | Example |
|---|---|
| Case | Orientation calculation |
| Expected result | 12 |
| Actual result | Not run |
| Actual exit status | Not recorded |
| Evidence class | Predicted |
| Next action | Complete the authorized script activity in the appropriate lesson. |

Later practical records should include the case ID, platform and interpreter identity, sanitized command and inputs, expected and actual outputs/status, evidence class, discrepancy, corrective action and rerun result. Never invent observations. A zero exit status alone does not establish that a calculation is correct.

## 13. Supporting files and mastery

| File | Purpose |
|---|---|
| [learning-notes.md](learning-notes.md) | Track explanations in your own words, diagrams, corrections, evidence and open questions. |
| [practice-questions.md](practice-questions.md) | Test recall, reasoning and transfer; explain corrections after attempting questions independently. |
| [module-review-and-mastery-check.md](module-review-and-mastery-check.md) | Integrate the conceptual, formative, practical and project assessments and record remediation. |

### 13.1 Completion gates

| Gate | Demonstration |
|---|---|
| Conceptual | Attempt all 14 lesson mastery checks and resolve critical misconceptions. |
| Formative | Demonstrate independent reasoning through practice questions and corrected answers. |
| Practical | Complete required guided and independent laboratory activities with honest evidence. |
| Integration | Meet the project acceptance criteria and defend the execution trace and compatibility reasoning. |

Use `pass`, `needs remediation` or `pending environment` to record each gate. The detailed thresholds and mandatory conditions belong in the corresponding assessment documents. An unresolved mandatory practical observation remains pending; it is not proof of completed mastery. Unauthorized actions or fabricated evidence are unacceptable.

After a weak result, revisit the corresponding lesson, correct your understanding, repeat an independent example and reassess. Claim module mastery only after all required gates pass. Reading the README or completing the theory alone does not establish practical competence.

## 14. Downstream curriculum connections

| Later curriculum area | What this module contributes |
|---|---|
| `15-Virtualization-Containers-and-Cloud-Compute-Foundations/` | Processes, runtime dependencies and execution boundaries for isolation and packaging. |
| `17-System-Performance-Measurement-and-Troubleshooting/` | Layered diagnosis of CPU, memory, I/O and runtime behavior. |
| `18-Developer-Workstation-and-Programming-Readiness/` | Interpreter identity, developer environment and tool compatibility. |
| `19-Integrated-Capstone-and-Programming-Readiness/` | Integrated execution models and evidence. |
| `02-Linux_Fundamentals/` | Practical shell, processes, files, streams and system operation at greater depth. |
| `02-Python Programming & DSA/` | Actual program construction, debugging and dependency workflows. |
| Data engineering, DevOps and backend engineering | Reproducible services, batch execution, dependency management and runtime diagnostics. |
| Machine learning and AI engineering | Python/native library interoperability, model-serving processes and runtime compatibility. |

Retain your conceptual diagrams, glossary and sanitized project evidence for these downstream activities. This module provides foundations, not a qualification in advanced systems or AI infrastructure engineering.

## 15. Orientation checkpoint and next lesson

Before advancing, confirm that you can:

- [ ] Locate all 24 files and distinguish the two nested folders.
- [ ] Explain the central module question and the difference between a program and a running computation.
- [ ] Identify your prerequisite gaps and plan the relevant revisits.
- [ ] State the intended depth and deferred topics.
- [ ] Describe the study sequence and explain why acceptance criteria precede project execution.
- [ ] Identify a safe workspace and the environment prerequisites, or record what is unavailable.
- [ ] Distinguish predicted, observed, inferred and simulated evidence.
- [ ] Explain the four mastery gates and why reading alone is insufficient.

**Next theoretical lesson:** [01-programs-data-and-instructions-mental-model.md](01-programs-data-and-instructions-mental-model.md).

Begin that lesson only after completing orientation and addressing prerequisite gaps relevant to its scope.
