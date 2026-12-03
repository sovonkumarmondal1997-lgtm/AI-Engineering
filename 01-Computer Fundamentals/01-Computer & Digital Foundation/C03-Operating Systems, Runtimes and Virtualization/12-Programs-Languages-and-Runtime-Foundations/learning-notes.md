# Learning Notes — Programs, Languages and Runtime Foundations

**Document version:** v1.0  
**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C03-Operating Systems, Runtimes and Virtualization/`  
**Module:** `12-Programs-Languages-and-Runtime-Foundations/`  
**File:** `learning-notes.md`  
**Purpose:** personal knowledge consolidation, evidence indexing and targeted remediation.

## 1. Purpose and how to use this workbook

This is your personal understanding record, not another theory lesson, an answer sheet, or a replacement for the laboratory and project evidence. Begin keeping notes at the start of the module. If you already kept temporary notes, transfer your own reasoning and sanitized evidence here; distinguish a recollection from a recorded observation. Finalize the notes after the formative assessment and before the [module review](module-review-and-mastery-check.md).

The blank records below are intentionally unfilled. The prompts tell you what to reconstruct, not what you have achieved. Maintain a private learner copy; the curriculum template remains unchanged. Do not overwrite original laboratory or project records. No new package, network connection, elevated privilege, compiler or extra system access is required to maintain this workbook.

For each session:

1. Read the relevant lesson and its final learning-notes guidance. Close the lesson and explain the mechanism from memory.
2. Write a concrete example or original diagram. State which parts are abstractions and where your analogy ceases to apply.
3. Identify an actual incorrect initial belief or incomplete assumption, correct it, and test the correction with a changed example. If no misconception is identified, write that honestly and record a boundary you checked; do not invent a mistake.
4. Link your own sanitized observation if one exists. Record expected and actual results separately. If the task was paper-only or blocked, label it accordingly.
5. Record an unresolved question or explicitly record that none is currently identified. Assign every unresolved issue a remediation action and a recheck before considering it closed.
6. Attempt the lesson mastery check and record the outcome without confusing completion of notes with mastery.

**Starting point:** [module README](README.md). Complete the [guided laboratory](Labs/01-trace-a-provided-program-from-file-to-process-guided-lab.md), [independent laboratory](Labs/02-independent-practice-and-evidence.md), [project](Projects/01-trace-a-provided-program-from-file-to-process.md) and [practice questions](practice-questions.md) according to their own requirements. This workbook indexes those records rather than rescoring them.

### Personal record header

| Field | Learner entry |
|---|---|
| Learner identifier (optional, non-identifying) | |
| First session date | |
| Last updated | |
| Private evidence directory alias | |
| Current study status | |
| Authorized environment or blocker | |

## 2. Evidence and note-writing standard

Use these evidence classes consistently:

| Label | Meaning | Example of appropriate use |
|---|---|---|
| Observed | Directly captured during your own authorized run or inspection | Actual output, a captured exit status, a verified current PID |
| Inferred | Reasoned from a model, documentation or direct observations; not itself measured | A likely runtime-to-kernel interaction inferred from output |
| Simulated | Paper trace, fictional architecture, modeled calculation or hypothetical scenario | A conceptual stack frame or wheel-tag compatibility decision |
| Pending environment | Required observation cannot yet be made safely | Interpreter unavailable or process ended before inspection |

These labels describe the evidence, not a score. One diagram may contain all three evidence classes; label each claim separately. A predicted output never becomes observed simply because the predicted value is correct. A missing mandatory live observation stays pending; paper reasoning does not substitute for it. Use the actual laboratory and project documents to decide which observations are mandatory.

Keep credentials, real customer data, full environment dumps, unrelated process lists, personal file paths and other private identifiers out of your notes. Use synthetic inputs, redacted paths and private links or evidence IDs. A link should identify a real artifact that you can retrieve; an example path or filename alone proves nothing. Retain enough sanitized detail to support reproduction.

### Evidence index template

Duplicate a row per artifact. The ID is a local note reference, not a replacement for existing project or lab identifiers.

| Evidence ID | Lesson/lab/project and case ID | Date/platform/runtime | Command or paper method | Prediction | Actual result or pending reason | Evidence class | Private relative path or note reference |
|---|---|---|---|---|---|---|---|
| | | | | | | | |
| | | | | | | | |

For a run with streams, retain stdin or argument values, stdout, stderr and immediate exit status separately. For live process evidence, associate the PID with the same bounded run and record completion. For a diagram, record whether it is your own drawing and which parts are conceptual. Reuse an evidence ID when several notes genuinely refer to the same artifact; never relabel old lab output as a new project run.

### Illustrative note-writing pattern (not a learner entry)

Suppose a person expects a synthetic calculation to give 20 and makes a paper trace yielding 18. A useful note records the two values, the input and rule, and investigates the discrepancy; it does not claim that a terminal produced 18 if no terminal was used. An analogy might compare a written recipe to a program, with the limitation that a recipe is not necessarily machine-executable. To correct an overgeneralization, write the original statement, explain why it fails, and test a different example. This illustration is not a completed record or an assessment answer.

## 3. Individual lesson records — all fourteen theory lessons

Complete each record in your own words. The focus and prompts are guidance only; a note is not complete because the prompts are present. Repeat the session fields if a lesson takes multiple sessions. Add diagrams below the table or refer to a private attachment. Use the final section of each linked lesson for its specific retention guidance.

### 3.1 — Lesson 01: Programs, Data and Instructions: Mental Model

**Filename:** [`01-programs-data-and-instructions-mental-model.md`](01-programs-data-and-instructions-mental-model.md)  
**Focus:** Program, process, data, instruction and state.

**Reconstruction prompts**

- Mechanism in your own words: Describe a computation without treating its description as execution. Explain how two launches of one stored script can have distinct execution contexts.
- Original example or diagram: Draw two process contexts connected to one stored program; add a new input → operation → result example.
- Evidence to index: Calculator or trusted script result, if actually obtained; otherwise your paper computation trace.
- Boundary to check: Distinguish an instruction from an input value and a result.
- Suggested revisit route: Revisit modules 01, 02 or 04 for computation, encoding or instruction-cycle gaps; connect to lesson 02.

| Required record | Your own notes |
|---|---|
| Session date and prerequisite check | |
| Concept and mechanism in my own words | |
| My analogy | |
| Where my analogy breaks down | |
| Original diagram or example (or private reference) | |
| Incorrect initial belief or incomplete assumption | |
| Corrected explanation and changed-example recheck | |
| Predicted result (if applicable) | |
| Observed evidence link/ID and actual result, or explicit pending reason | |
| Evidence class (observed, inferred, simulated or pending environment) | |
| Question still open (or none identified) | |
| Next prerequisite/revisit and remediation ID | |
| Lesson mastery check attempted and result | |

**Additional sketch, example or reasoning:**


### 3.2 — Lesson 02: High-Level Languages, Assembly and Machine Language

**Filename:** [`02-high-level-languages-assembly-and-machine-language.md`](02-high-level-languages-assembly-and-machine-language.md)  
**Focus:** High-level source, assembly, native machine code, ISA and microarchitecture.

**Reconstruction prompts**

- Mechanism in your own words: Compare three representations of the same intent. Explain what the ISA specifies and why one source statement need not map to one instruction.
- Original example or diagram: Redraw the abstraction ladder, then decode one word using the lesson’s fictional ISA. Mark that encoding as fictional.
- Evidence to index: Your independently completed instruction-state table or actual trusted observation, with evidence class.
- Boundary to check: Distinguish source portability, instruction-set compatibility and identical instruction encodings.
- Suggested revisit route: Revisit modules 02–04 if binary or CPU concepts are weak; connect to lesson 03.

| Required record | Your own notes |
|---|---|
| Session date and prerequisite check | |
| Concept and mechanism in my own words | |
| My analogy | |
| Where my analogy breaks down | |
| Original diagram or example (or private reference) | |
| Incorrect initial belief or incomplete assumption | |
| Corrected explanation and changed-example recheck | |
| Predicted result (if applicable) | |
| Observed evidence link/ID and actual result, or explicit pending reason | |
| Evidence class (observed, inferred, simulated or pending environment) | |
| Question still open (or none identified) | |
| Next prerequisite/revisit and remediation ID | |
| Lesson mastery check attempted and result | |

**Additional sketch, example or reasoning:**


### 3.3 — Lesson 03: Source Code, Compiler, Assembler and Interpreter

**Filename:** [`03-source-code-compiler-assembler-and-interpreter.md`](03-source-code-compiler-assembler-and-interpreter.md)  
**Focus:** Source, compiler, assembler, interpreter and intermediate representation.

**Reconstruction prompts**

- Mechanism in your own words: Explain translation versus evaluation. Why can CPython use both compilation and interpretation? What executes on the physical CPU?
- Original example or diagram: Draw native C and CPython routes. Label translation, artifacts and execution separately; include a small syntax-error example.
- Evidence to index: Compile-only and execution outputs if performed, or paper paths; distinguish generated artifacts from results.
- Boundary to check: Distinguish a compile-time diagnostic from failure to evaluate valid code.
- Suggested revisit route: Revisit lessons 01–02 for representations; connect to lesson 04.

| Required record | Your own notes |
|---|---|
| Session date and prerequisite check | |
| Concept and mechanism in my own words | |
| My analogy | |
| Where my analogy breaks down | |
| Original diagram or example (or private reference) | |
| Incorrect initial belief or incomplete assumption | |
| Corrected explanation and changed-example recheck | |
| Predicted result (if applicable) | |
| Observed evidence link/ID and actual result, or explicit pending reason | |
| Evidence class (observed, inferred, simulated or pending environment) | |
| Question still open (or none identified) | |
| Next prerequisite/revisit and remediation ID | |
| Lesson mastery check attempted and result | |

**Additional sketch, example or reasoning:**


### 3.4 — Lesson 04: Compilation, Linking and Loading Overview

**Filename:** [`04-compilation-linking-and-loading-overview.md`](04-compilation-linking-and-loading-overview.md)  
**Focus:** Translation unit, symbol, relocation, linking, loading and dynamic linking.

**Reconstruction prompts**

- Mechanism in your own words: Trace the four conventional native build stages; explain why one object may refer to a definition elsewhere. Explain the difference between linking and loading.
- Original example or diagram: Draw a two-object build and a missing-library-at-startup scenario. Include one illustrative relocation calculation and assumptions.
- Evidence to index: Actual build artifact or diagnostic if authorized GCC was available; otherwise a labeled paper trace.
- Boundary to check: Classify undefined reference versus missing shared library and identify the first safe check.
- Suggested revisit route: Revisit lesson 03 or modules 06, 08–10; connect to lesson 05.

| Required record | Your own notes |
|---|---|
| Session date and prerequisite check | |
| Concept and mechanism in my own words | |
| My analogy | |
| Where my analogy breaks down | |
| Original diagram or example (or private reference) | |
| Incorrect initial belief or incomplete assumption | |
| Corrected explanation and changed-example recheck | |
| Predicted result (if applicable) | |
| Observed evidence link/ID and actual result, or explicit pending reason | |
| Evidence class (observed, inferred, simulated or pending environment) | |
| Question still open (or none identified) | |
| Next prerequisite/revisit and remediation ID | |
| Lesson mastery check attempted and result | |

**Additional sketch, example or reasoning:**


### 3.5 — Lesson 05: Executables, Object Files and Shared Libraries

**Filename:** [`05-executables-object-files-and-shared-libraries.md`](05-executables-object-files-and-shared-libraries.md)  
**Focus:** Object file, executable image, archive, shared library, section and segment.

**Reconstruction prompts**

- Mechanism in your own words: Describe artifact roles and consumers. Distinguish ELF sections from segments and ELF from PE/COFF at recognition depth.
- Original example or diagram: Sketch static archive and dynamic-library paths; classify add.o, libmath.a, libmath.so, app.exe and math.dll as naming conventions.
- Evidence to index: Sanitized artifact/header inspection from the optional exercise, or paper classification.
- Boundary to check: Explain why an extension or matching header is not sufficient proof of safe execution or compatibility.
- Suggested revisit route: Revisit lessons 02, 04 or module 10; connect to lesson 06.

| Required record | Your own notes |
|---|---|
| Session date and prerequisite check | |
| Concept and mechanism in my own words | |
| My analogy | |
| Where my analogy breaks down | |
| Original diagram or example (or private reference) | |
| Incorrect initial belief or incomplete assumption | |
| Corrected explanation and changed-example recheck | |
| Predicted result (if applicable) | |
| Observed evidence link/ID and actual result, or explicit pending reason | |
| Evidence class (observed, inferred, simulated or pending environment) | |
| Question still open (or none identified) | |
| Next prerequisite/revisit and remediation ID | |
| Lesson mastery check attempted and result | |

**Additional sketch, example or reasoning:**


### 3.6 — Lesson 06: Runtime Virtual Machines, Bytecode and JIT Intuition

**Filename:** [`06-runtime-virtual-machines-bytecode-and-jit-intuition.md`](06-runtime-virtual-machines-bytecode-and-jit-intuition.md)  
**Focus:** Runtime, process VM, full-system VM, virtual environment, bytecode, AOT and JIT.

**Reconstruction prompts**

- Mechanism in your own words: Explain runtime services, the abstract machine, interpretation and compilation strategies. Distinguish warm-up from guaranteed performance improvement.
- Original example or diagram: Draw a bytecode operand trace and compare the CPython and JVM paths; mark conceptual instructions and any version-specific observation.
- Evidence to index: Version and disassembly output if obtained; label JIT cost calculations hypothetical, not measured speedups.
- Boundary to check: Distinguish a package environment from a VM or security boundary; distinguish adaptive interpretation from native JIT.
- Suggested revisit route: Revisit lessons 02–05, modules 08–09; connect to lesson 07.

| Required record | Your own notes |
|---|---|
| Session date and prerequisite check | |
| Concept and mechanism in my own words | |
| My analogy | |
| Where my analogy breaks down | |
| Original diagram or example (or private reference) | |
| Incorrect initial belief or incomplete assumption | |
| Corrected explanation and changed-example recheck | |
| Predicted result (if applicable) | |
| Observed evidence link/ID and actual result, or explicit pending reason | |
| Evidence class (observed, inferred, simulated or pending environment) | |
| Question still open (or none identified) | |
| Next prerequisite/revisit and remediation ID | |
| Lesson mastery check attempted and result | |

**Additional sketch, example or reasoning:**


### 3.7 — Lesson 07: Python Interpreter and REPL Orientation

**Filename:** [`07-python-interpreter-and-repl-orientation.md`](07-python-interpreter-and-repl-orientation.md)  
**Focus:** Launcher, interpreter executable, shell, REPL, expression, assignment and script.

**Reconstruction prompts**

- Mechanism in your own words: Explain interactive display versus explicit output and why a fresh session does not inherit ordinary in-memory variables from a previous one.
- Original example or diagram: Draw shell → interpreter → source evaluation. Produce a new REPL versus script prediction, then compare results if possible.
- Evidence to index: Redacted interpreter identity and actual transcript, or pending access record.
- Boundary to check: Distinguish the command used to launch Python from the actual executable and script file.
- Suggested revisit route: Revisit lessons 03, 06 and module 11 shell basics; connect to lesson 08.

| Required record | Your own notes |
|---|---|
| Session date and prerequisite check | |
| Concept and mechanism in my own words | |
| My analogy | |
| Where my analogy breaks down | |
| Original diagram or example (or private reference) | |
| Incorrect initial belief or incomplete assumption | |
| Corrected explanation and changed-example recheck | |
| Predicted result (if applicable) | |
| Observed evidence link/ID and actual result, or explicit pending reason | |
| Evidence class (observed, inferred, simulated or pending environment) | |
| Question still open (or none identified) | |
| Next prerequisite/revisit and remediation ID | |
| Lesson mastery check attempted and result | |

**Additional sketch, example or reasoning:**


### 3.8 — Lesson 08: What Happens When a Program Starts

**Filename:** [`08-what-happens-when-a-program-starts.md`](08-what-happens-when-a-program-starts.md)  
**Focus:** Launch, process creation, image replacement, mappings, scheduling and termination.

**Reconstruction prompts**

- Mechanism in your own words: Explain Linux execve versus Windows CreateProcess, demand paging and process versus thread. Separate application startup from machine boot.
- Original example or diagram: Draw launch → mapped execution context → scheduled work → exit; compare Linux and Windows in a separate sketch.
- Evidence to index: Own bounded PID observation and status, if actually captured; never copy a sample PID.
- Boundary to check: Explain why a PID or file size alone cannot establish CPU use, residency or correctness.
- Suggested revisit route: Revisit modules 07–11 and lessons 04–07; connect to lesson 09.

| Required record | Your own notes |
|---|---|
| Session date and prerequisite check | |
| Concept and mechanism in my own words | |
| My analogy | |
| Where my analogy breaks down | |
| Original diagram or example (or private reference) | |
| Incorrect initial belief or incomplete assumption | |
| Corrected explanation and changed-example recheck | |
| Predicted result (if applicable) | |
| Observed evidence link/ID and actual result, or explicit pending reason | |
| Evidence class (observed, inferred, simulated or pending environment) | |
| Question still open (or none identified) | |
| Next prerequisite/revisit and remediation ID | |
| Lesson mastery check attempted and result | |

**Additional sketch, example or reasoning:**


### 3.9 — Lesson 09: Function Calls, Stack Frames and Return Address Intuition

**Filename:** [`09-function-calls-stack-frames-and-return-address-intuition.md`](09-function-calls-stack-frames-and-return-address-intuition.md)  
**Focus:** Caller, callee, parameters, local state, conceptual frame and return address.

**Reconstruction prompts**

- Mechanism in your own words: Explain nested calls, normal return order, a native calling convention and why a language frame need not map to a hardware stack frame.
- Original example or diagram: Sketch main → double(4) → add(4,4) and then a changed-input example; show state before and after the inner return.
- Evidence to index: Sanitized traceback or successful nested-call result; distinguish output from inferred native layout.
- Boundary to check: Distinguish return address from return value and failing expression from proven root cause.
- Suggested revisit route: Revisit modules 04, 05, 09 or lesson 08; connect to lesson 10.

| Required record | Your own notes |
|---|---|
| Session date and prerequisite check | |
| Concept and mechanism in my own words | |
| My analogy | |
| Where my analogy breaks down | |
| Original diagram or example (or private reference) | |
| Incorrect initial belief or incomplete assumption | |
| Corrected explanation and changed-example recheck | |
| Predicted result (if applicable) | |
| Observed evidence link/ID and actual result, or explicit pending reason | |
| Evidence class (observed, inferred, simulated or pending environment) | |
| Question still open (or none identified) | |
| Next prerequisite/revisit and remediation ID | |
| Lesson mastery check attempted and result | |

**Additional sketch, example or reasoning:**


### 3.10 — Lesson 10: Arguments, environment and standard streams

**Filename:** [`10-arguments-environment-and-standard-streams.md`](10-arguments-environment-and-standard-streams.md)  
**Focus:** Arguments, environment, working directory, stdin, stdout, stderr and exit status.

**Reconstruction prompts**

- Mechanism in your own words: Explain which values the launcher provides, how streams can be connected, and why buffering and status are separate concerns.
- Original example or diagram: Draw a process I/O contract and predict argv, outputs and status for a new synthetic argument or stdin case.
- Evidence to index: Separated stream files and immediate status record if executed; record only a synthetic environment key.
- Boundary to check: Explain why stderr can accompany a successful exit and why status 0 does not prove correctness.
- Suggested revisit route: Revisit lesson 07, 08 or module 11 shell/streams; connect to lesson 11.

| Required record | Your own notes |
|---|---|
| Session date and prerequisite check | |
| Concept and mechanism in my own words | |
| My analogy | |
| Where my analogy breaks down | |
| Original diagram or example (or private reference) | |
| Incorrect initial belief or incomplete assumption | |
| Corrected explanation and changed-example recheck | |
| Predicted result (if applicable) | |
| Observed evidence link/ID and actual result, or explicit pending reason | |
| Evidence class (observed, inferred, simulated or pending environment) | |
| Question still open (or none identified) | |
| Next prerequisite/revisit and remediation ID | |
| Lesson mastery check attempted and result | |

**Additional sketch, example or reasoning:**


### 3.11 — Lesson 11: Application dependencies and runtime compatibility

**Filename:** [`11-application-dependencies-and-runtime-compatibility.md`](11-application-dependencies-and-runtime-compatibility.md)  
**Focus:** Standard, local, third-party and native dependencies; direct/transitive dependencies and compatibility.

**Reconstruction prompts**

- Mechanism in your own words: Explain import discovery versus initialization, dependency graphs, runtime versions, architecture and isolation.
- Original example or diagram: Draw a three-node dependency graph with a missing transitive dependency; compare three hypothetical environments.
- Evidence to index: Sanitized runtime inventory and missing-module/recovery results if obtained; do not record complete environment values.
- Boundary to check: Explain why package version alone cannot guarantee successful import or binary compatibility.
- Suggested revisit route: Revisit lessons 05–10 and module 10; connect to lesson 12.

| Required record | Your own notes |
|---|---|
| Session date and prerequisite check | |
| Concept and mechanism in my own words | |
| My analogy | |
| Where my analogy breaks down | |
| Original diagram or example (or private reference) | |
| Incorrect initial belief or incomplete assumption | |
| Corrected explanation and changed-example recheck | |
| Predicted result (if applicable) | |
| Observed evidence link/ID and actual result, or explicit pending reason | |
| Evidence class (observed, inferred, simulated or pending environment) | |
| Question still open (or none identified) | |
| Next prerequisite/revisit and remediation ID | |
| Lesson mastery check attempted and result | |

**Additional sketch, example or reasoning:**


### 3.12 — Lesson 12: Syntax errors, runtime errors and system errors

**Filename:** [`12-syntax-errors-runtime-errors-and-system-errors.md`](12-syntax-errors-runtime-errors-and-system-errors.md)  
**Focus:** Syntax, linking/loading, runtime, OS-originated and logic failures.

**Reconstruction prompts**

- Mechanism in your own words: Explain the phase at which each failure can surface; distinguish broad categories from Python exception class names.
- Original example or diagram: Construct a failure-boundary matrix and a minimal independent expected-result example that detects a wrong calculation.
- Evidence to index: Redacted controlled traceback, separated channels, status and recovery record, or pending observation.
- Boundary to check: Explain why a nonzero status does not establish the root cause and a zero status does not establish semantic correctness.
- Suggested revisit route: Revisit lessons 03–05, 07–11; connect to lesson 13.

| Required record | Your own notes |
|---|---|
| Session date and prerequisite check | |
| Concept and mechanism in my own words | |
| My analogy | |
| Where my analogy breaks down | |
| Original diagram or example (or private reference) | |
| Incorrect initial belief or incomplete assumption | |
| Corrected explanation and changed-example recheck | |
| Predicted result (if applicable) | |
| Observed evidence link/ID and actual result, or explicit pending reason | |
| Evidence class (observed, inferred, simulated or pending environment) | |
| Question still open (or none identified) | |
| Next prerequisite/revisit and remediation ID | |
| Lesson mastery check attempted and result | |

**Additional sketch, example or reasoning:**


### 3.13 — Lesson 13: Tracing Source to Operating System to CPU

**Filename:** [`13-tracing-source-to-operating-system-to-cpu.md`](13-tracing-source-to-operating-system-to-cpu.md)  
**Focus:** Native and CPython execution paths, user/kernel boundary, CPU, memory and I/O.

**Reconstruction prompts**

- Mechanism in your own words: Explain the entire program lifecycle, ordinary user-mode instructions and the OS-backed resource interfaces.
- Original example or diagram: Draw both source-to-CPU paths and annotate the OS boundary; explain at least one inference and one direct observation.
- Evidence to index: Actual outputs, status and own-PID evidence if available; do not infer an exact instruction or syscall count.
- Boundary to check: Explain why a Python source statement or print call is not a one-to-one CPU instruction or syscall.
- Suggested revisit route: Revisit the weakest of lessons 01–12; connect to lesson 14.

| Required record | Your own notes |
|---|---|
| Session date and prerequisite check | |
| Concept and mechanism in my own words | |
| My analogy | |
| Where my analogy breaks down | |
| Original diagram or example (or private reference) | |
| Incorrect initial belief or incomplete assumption | |
| Corrected explanation and changed-example recheck | |
| Predicted result (if applicable) | |
| Observed evidence link/ID and actual result, or explicit pending reason | |
| Evidence class (observed, inferred, simulated or pending environment) | |
| Question still open (or none identified) | |
| Next prerequisite/revisit and remediation ID | |
| Lesson mastery check attempted and result | |

**Additional sketch, example or reasoning:**


### 3.14 — Lesson 14: API, ABI and Binary Compatibility Fundamentals

**Filename:** [`14-api-abi-and-binary-compatibility-fundamentals.md`](14-api-abi-and-binary-compatibility-fundamentals.md)  
**Focus:** API, ABI, ISA, alignment, binary format, loader and runtime compatibility.

**Reconstruction prompts**

- Mechanism in your own words: Explain the three contracts, distinguish source from binary compatibility and describe CPython Limited API/Stable ABI qualifications.
- Original example or diagram: Sketch a changed structure layout and interpret cp313-cp313-win_amd64 and py3-none-any; build a compatibility checklist.
- Evidence to index: Actual safe layout or runtime inventory if performed; tag decisions remain hypothetical unless separately verified.
- Boundary to check: Explain why a matching ISA, API, extension or wheel tag alone is insufficient.
- Suggested revisit route: Revisit lessons 02, 04, 05, 09, 11, 13; connect to Labs/README.md and the project.

| Required record | Your own notes |
|---|---|
| Session date and prerequisite check | |
| Concept and mechanism in my own words | |
| My analogy | |
| Where my analogy breaks down | |
| Original diagram or example (or private reference) | |
| Incorrect initial belief or incomplete assumption | |
| Corrected explanation and changed-example recheck | |
| Predicted result (if applicable) | |
| Observed evidence link/ID and actual result, or explicit pending reason | |
| Evidence class (observed, inferred, simulated or pending environment) | |
| Question still open (or none identified) | |
| Next prerequisite/revisit and remediation ID | |
| Lesson mastery check attempted and result | |

**Additional sketch, example or reasoning:**


## 4. Personal compact glossary

Build the glossary after completing the theory notes. In the second column, explain each term in one or two sentences in your own words; add a contrasting example in the third. The lesson numbers identify where to revisit. Cover every required term; add rows only as useful. Do not copy the boundary-check guide before attempting your own definitions.

| Term | My definition | My example or contrast | Revisit lesson(s) |
|---|---|---|---|
| Program | | | 01 |
| Process | | | 01, 08 |
| ISA | | | 02, 14 |
| Source code | | | 02, 03 |
| Compiler | | | 03, 04 |
| Assembler | | | 03, 04 |
| Linker | | | 04, 05 |
| Loader | | | 04, 08 |
| Runtime | | | 06 |
| Bytecode | | | 06 |
| JIT | | | 06 |
| REPL | | | 07 |
| Frame | | | 09 |
| argv | | | 10 |
| Environment | | | 10, 11 |
| Stream | | | 10 |
| Exit status | | | 10, 12 |
| API | | | 14 |
| ABI | | | 14 |

### Boundary-check guide — read after writing your definitions

Use these concise checkpoints to detect misconceptions, not as completed glossary entries. If a definition is inaccurate, correct it in your own words and attach a remediation ID when needed. For unresolved technical questions, consult the relevant lesson and the technical source register in section 11 of the supplied module roadmap; record the resolved principle and your independent recheck here rather than copying research documentation into the educational file.

| Term | Meaning to verify |
|---|---|
| Program | Stored description of computation; not the running context. |
| Process | OS-managed execution context, with resources and one or more threads in ordinary application execution. |
| ISA | Instruction set architecture: the processor-visible instruction and architectural-state contract. |
| Source code | Program representation written in a source language. |
| Compiler | Translates a program from one representation to another; native output is not required. |
| Assembler | Converts target assembly notation into encoded instructions and associated artifact information. |
| Linker | Combines link inputs, connects symbols and applies or prepares relocations as appropriate. |
| Loader | Prepares executable images for execution; dynamic loaders can also load and connect required shared objects. |
| Runtime | Execution support supplied by a language implementation or related libraries; exact responsibilities vary. |
| Bytecode | Encoded operations for an abstract execution machine; CPython encodings vary by implementation/version. |
| JIT | Just-in-time compilation: translation during execution, often to native code; performance benefit is workload-dependent. |
| REPL | Read–evaluate–print loop for interactive evaluation; not the operating-system shell. |
| Frame | An invocation’s execution context; an abstract language frame is not necessarily a physical machine-stack frame. |
| argv | Argument strings supplied to the program; Python exposes its script-oriented list as sys.argv. |
| Environment | Process configuration represented by named string values; distinguish this from a package environment and the current directory. |
| Stream | An input/output interface for a sequence of data; may be connected to a terminal, file or pipe. |
| Exit status | Completion signal reported to the parent or launcher; not the printed diagnostic or proof of correctness. |
| API | Application programming interface: callable or otherwise usable interface contract, including expected behavior. |
| ABI | Application binary interface: binary interoperability conventions such as calling, data layout and symbol conventions. |

## 5. Four integrated mental models

Reconstruct each model without looking at the theory diagrams. Then compare against lessons and identify missing boundaries. The diagram slots are deliberately blank; write or attach your own work. The following prompts define the task, not the solution.

| Model ID | Mental model | Required distinction | My diagram/reference and evidence class | Recheck outcome |
|---|---|---|---|---|
| M1 | Source-to-artifact | Native C build stages, intermediate representations, artifact roles, CPython translation | | |
| M2 | Artifact-to-process | Launcher, creation vs replacement, loader, address space, runtime startup, termination | | |
| M3 | Function/runtime-to-CPU and I/O | Calls and frames, runtime evaluation, native instructions, user/kernel boundary, streams and status | | |
| M4 | Compatibility/failure-boundary matrix | API, ABI, ISA, platform, dependencies, build/load/runtime/OS/logic failure | | |

For M1 and M2 explain why a valid artifact may fail at a later boundary. For M3 mark the operations you observed and the mechanisms you inferred; do not claim a measured syscall count, register value or memory mapping without appropriate evidence. For M4 distinguish a potentially compatible candidate from verified operation. Give one unfamiliar example for each model.

**Original diagrams or private references:**

- M1:
- M2:
- M3:
- M4:

**Cross-layer engineering reflection:** Choose one synthetic software, data or AI engineering failure. Identify the most plausible boundary, a safe first diagnostic, evidence needed before concluding, and one alternative cause. This is a reasoning exercise, not a claim that you diagnosed a production incident.

## 6. Consolidate laboratory, project and formative evidence

Use these links to locate the actual learning records. Record your own evidence IDs and outcomes; do not copy expected outputs or author test results into actual fields. The project requires fresh runs with new inputs; earlier evidence can explain the method, not replace those runs.

| Activity | Record to consult | My evidence reference | Status or blocker | Next action |
|---|---|---|---|---|
| Laboratory orientation | [Labs/README.md](Labs/README.md) | | | |
| Guided laboratory | [Guided lab](Labs/01-trace-a-provided-program-from-file-to-process-guided-lab.md) | | | |
| Independent laboratory | [Independent lab](Labs/02-independent-practice-and-evidence.md) | | | |
| Project orientation | [Projects/README.md](Projects/README.md) | | | |
| Project assessment contract | [Acceptance criteria](Projects/project-acceptance-criteria.md) | | | |
| Integrated practical project | [Project guide](Projects/01-trace-a-provided-program-from-file-to-process.md) | | | |
| Formative assessment | [Practice questions](practice-questions.md) | | | |

### Assessment reflection (not a new scoring rubric)

| Check | My record/reference |
|---|---|
| Guided and independent laboratory gates and any pending real observation | |
| Project dossier D1–D8 and score record P1–P8 | |
| Project veto conditions checked; unresolved blockers | |
| Formative score out of 14 and critical questions Q03, Q08, Q10, Q13, Q14 | |
| Explanation of each corrected formative answer | |
| Weakest mental model and planned independent recheck | |

The formative gate remains at least 12/14 correct, including all five critical questions, with every correction explained. The project rubric remains the separate P1–P8 contract: stated threshold 14/16, P1–P5/P7/P8 must each score 2, P6 must be nonzero, and no veto may apply (effective minimum 15/16). Do not award yourself scores based on this note workbook alone. Refer to the original assessment records and mandatory evidence criteria.

## 7. Unresolved issues and remediation tracker

Every unresolved issue needs a label and an assigned action, even when access is unavailable. Distinguish a conceptual gap from a practical environment blocker. Do not silently remove a question because it is difficult or because a later lesson mentions it.

Use issue identifiers such as `N-01` (a sample identifier only). A record can be `open`, `in progress`, `pending environment`, or `resolved` with a dated independent recheck. A scheduled or attempted remedy is not a resolution. When no issues are identified, record that explicitly after checking all lesson notes rather than manufacturing a question.

| Issue ID | Lesson / prerequisite | Unresolved question or blocker | Impact (critical / noncritical) | Status | Assigned remediation (action and owner) | Target date or access condition | Independent recheck and evidence | Resolution date |
|---|---|---|---|---|---|---|---|---|
| | | | | | | | | |
| | | | | | | | | |
| | | | | | | | | |

### Remediation procedure

1. State the precise gap. For example, identify whether the confusion is process creation versus image replacement, rather than writing only “OS weak.”
2. Locate the relevant lesson and upstream prerequisite. Use the module roadmap's source register if the supplied explanations are insufficient.
3. Correct the original explanation in your notes, preserving what changed. Draw or explain the mechanism without copying the solution.
4. Use a different synthetic input or scenario and compare predicted with actual behavior if safe. For a paper exercise, label it simulated. If real observation is mandatory and unavailable, retain the pending status.
5. Reattempt the original mastery check and explain why the correction holds. Record a date and evidence reference. If the answer is still weak, repeat the process instead of declaring resolution.

Give priority to the critical misconceptions about process identity, bytecode versus native instructions, the user/kernel boundary and ABI. A practical blocker is not a learner failure in theory, but it cannot be counted as completed mandatory practical evidence.

## 8. Lesson note inventory and retention checklist

Use this inventory only after reading your records above. Mark a note complete when every required field has a meaningful entry or an honest explicit not-applicable/pending reason, with open issues assigned remediation. This does not convert pending execution to completed practical work.

| Lesson | Note completed? | Mastery check attempted? | Open issue IDs / none identified | Recheck date or condition |
|---|---|---|---|---|
| 01 | | | | |
| 02 | | | | |
| 03 | | | | |
| 04 | | | | |
| 05 | | | | |
| 06 | | | | |
| 07 | | | | |
| 08 | | | | |
| 09 | | | | |
| 10 | | | | |
| 11 | | | | |
| 12 | | | | |
| 13 | | | | |
| 14 | | | | |

### Downstream handoff

Retain the glossary, four original mental models, sanitized project dossier and unresolved-issue tracker for module 15 (Virtualization, Containers and Cloud Compute Foundations), module 17 (System Performance Measurement and Troubleshooting), module 18 (Developer Workstation and Programming Readiness), module 19 (Integrated Capstone and Programming Readiness), the Linux stage and the Python Programming & DSA discipline. Later data engineering, backend, DevOps and AI work extends these models to runtime dependencies, inference workers, deployment compatibility, measurement and accelerator libraries. Do not treat a foundational note as proof of production expertise.

**My retention plan:**

| Retained artifact | Private location/ID | Where I will reuse it | Remaining question |
|---|---|---|---|
| Compact glossary | | | |
| Four mental models | | | |
| Sanitized laboratory evidence | | | |
| Sanitized project dossier | | | |
| Remediation tracker | | | |

## 9. Notes completion and transition to final mastery review

- [ ] All fourteen individual lesson records contain my own explanations and filenames.
- [ ] Each lesson has an analogy and its limitation, an original diagram or example, and a corrected belief or honest checked boundary.
- [ ] Predictions are distinguished from actual observations; unavailable observations are explicitly pending.
- [ ] All required glossary terms have my definitions and examples or contrasts.
- [ ] All four integrated mental models are reconstructed and annotated.
- [ ] Lab, project and formative evidence is indexed without treating earlier observations as new runs.
- [ ] Each unresolved issue is labeled and assigned a remediation action; resolved issues have independent recheck evidence.
- [ ] No private paths, secrets or unrelated system information are included in shared records.
- [ ] I can identify the weakest remaining concept and the next safe action.

**Notes completion record (learner fills in):**

| Field | Entry |
|---|---|
| Number of completed lesson notes (out of 14) | |
| Number of unresolved issues with assigned actions | |
| Number of unresolved issues without assigned actions | |
| Outstanding mandatory observations | |
| Notes status and date | |
| Next action | |

The learning-notes document is complete for its purpose when each lesson has a note and every unresolved issue has a label and assigned remediation. It can still contain openly recorded gaps. The final module assessment is separate: conceptual, formative, practical and integration gates must all pass before claiming module mastery. Pending environment work and unresolved critical misconceptions must not be treated as a pass.

**Next scheduled file:** [module-review-and-mastery-check.md](module-review-and-mastery-check.md). Use it when supplied to perform the final teach-back, reassessment and mastery decision. Do not start the next module until the applicable mastery requirements and your learning instructions allow it.
