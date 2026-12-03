# 13 — Tracing Source to Operating System to CPU

**Lesson v1.0 | Foundational systems engineering | Integrated execution model**

## 1. Lesson identity, prerequisites and learning objectives

| Curriculum level | Original designation |
|---|---|
| Discipline | `01-Computer Fundamentals/` |
| Stage | `01-Computer & Digital Foundation/` |
| Category | `C03-Operating Systems, Runtimes and Virtualization/` |
| Module | `12-Programs-Languages-and-Runtime-Foundations/` |
| File | `13-tracing-source-to-operating-system-to-cpu.md` |

**Central question:** When you run a program that adds two numbers and displays the result, what work belongs to the source program, language implementation, operating system, CPU, memory system and output device?

This is an integration lesson. Earlier lessons examined each component separately. Now connect them into a coherent execution trace that is useful for reasoning about actual software. You do not need to write a compiler, inspect kernel internals or measure CPU instructions to complete it.

### 1.1 Prerequisites and readiness

Review lessons 01–12 of this module and upstream modules 04 (CPU organization), 05 (memory hierarchy), 08 (process management), 09 (OS memory management) and 11 (terminal and shell). In particular, recall source versus instructions, compilation versus interpretation, executable versus process, virtual addresses, call frames, arguments, streams and failure categories.

Try these questions before continuing:

| Question | Minimum correct explanation |
|---|---|
| What does a CPU directly execute? | Native instructions compatible with its instruction set architecture (ISA). |
| What is a process? | An executing program context with resources, address space and one or more threads, rather than merely a file. |
| Does the kernel interpret Python source? | No; a language implementation evaluates Python, while the OS provides resource management and services. |
| Is stdout an exit status? | No; it is an output stream. A completion status is separate. |
| Is a virtual address necessarily a physical RAM address? | No; mappings and translation determine access to backing memory. |

If you cannot explain an answer, revisit the relevant earlier lesson. The practical exercise requires only an authorized existing Python 3 interpreter and a private workspace. A native C comparison is optional, using an already-approved GCC toolchain. No new installation is required.

### 1.2 Learning outcomes

By the end, independently:

- Draw the native and CPython execution paths from stored source to process completion.
- Explain how source representations, runtime operations and CPU machine instructions differ.
- Identify process creation, executable mapping, language evaluation and scheduling responsibilities.
- Explain user-mode computation, kernel-mode services and the role of virtual memory.
- Trace arguments, integer conversion, arithmetic, streams and status for a provided program.
- Distinguish direct evidence, inference and simulation; identify what a demonstration cannot prove.
- Classify likely failure boundaries and propose safe first-line diagnostics.

**Scope:** foundational mechanisms and evidence. Defer syscall tracing tools, assembly programming, page-table inspection, kernel debugging, profiling, hardware counters, advanced scheduling and performance tuning. Do not confuse the ability to draw an architecture with having measured its actual internal execution.

## 2. Fundamental mental model — one computation, several cooperating layers

Suppose a person wants the sum of 7 and 5. On paper, the algorithm is simple: obtain two numbers, add them and communicate the answer. On a computer, the same intent crosses multiple abstraction boundaries. A text editor may store the source; a shell requests execution; a language implementation realizes the operations; the operating system provides an execution environment; the CPU carries out native instructions. The output can travel through several software and hardware layers before becoming visible.

### 2.1 Responsibilities, not a single giant program

| Layer or component | Its responsibility | It does not necessarily do |
|---|---|---|
| Source code | Describes intended behavior in a language | Execute itself when stored |
| Compiler/assembler/linker | Produce translated or linked artifacts | Perform every future execution of the artifact |
| Shell or launcher | Resolve a command, prepare inputs and request execution | Evaluate every Python statement |
| Language runtime | Implement language operations and supporting services | Replace the OS scheduler |
| OS kernel | Manage protected resources, scheduling, mappings and system services | Translate ordinary application arithmetic one statement at a time |
| CPU | Execute machine instructions, in user or privileged modes as appropriate | Understand Python keywords directly |
| Memory hierarchy | Hold or supply instructions and data at different levels | Guarantee all mapped bytes are resident in RAM |
| I/O subsystem | Transfer data toward or from endpoints using platform facilities | Guarantee a displayed line corresponds to one system call |

A runtime is software executing on the same underlying hardware. It is not another physical CPU. Similarly, the kernel is software executing on CPU cores with privileges appropriate to its work, not a separate chip that all application instructions must pass through.

### 2.2 Two dimensions of a trace

Separate **representation** (what form is the program in?) from **execution context** (what resources and mechanisms allow it to run?). The native compiler may generate machine code before launching a program; the OS later maps its executable image. CPython typically compiles source into bytecode and evaluates that bytecode in an existing interpreter process. Both require an execution context.

```text
REPRESENTATION DIMENSION
  human-readable source -> translated representation(s)

EXECUTION DIMENSION
  launcher -> process/address space -> executing thread -> completion
                        |                   |
                        |                   +--> CPU executes native code
                        +--> mappings, arguments, streams, runtime state
```

These dimensions overlap in time. In a normal CPython script invocation, the interpreter process starts before compilation of the script's main code block. In a native ahead-of-time build, the executable is normally prepared before its launch. Do not force the same timeline onto both implementations.

## 3. Native execution path — from C source to machine instructions

### 3.1 Build phase and run phase

Consider this complete, intentionally small C example. Its constants and result are within the normal range of C `int`; no input parsing is needed. Read it as a provided example, not an exercise in writing C.

```c
#include <stdio.h>
int main(void) {
    int a = 7;
    int b = 5;
    int total = a + b;
    printf("total=%d\n", total);
    return 0;
}
```

`#include` supplies declarations from a header during preprocessing. `main` is the program's conventional C entry function in this hosted example, `int` represents an integer type, and `printf` formats output using a library interface. `return 0` reports successful completion through the C runtime. The literal `\n` represents a newline in the format string.

```text
BUILD PHASE (typical GCC route)
  native_trace.c
       | preprocessing
       v
  preprocessed source
       | compilation proper
       v
  assembly representation
       | assembly
       v
  relocatable object
       | linking with required runtime/library inputs
       v
  executable artifact

RUN PHASE (typical dynamically linked Linux executable)
  shell / launcher
       | request to execute executable
       v
  kernel prepares program image and initial execution context
       | maps executable, prepares initial thread state
       v
  dynamic loader / runtime startup (where applicable)
       |
       v
  main and called library code run as native instructions
       | user-mode computation / I/O service requests
       v
  runtime termination -> kernel records termination -> parent receives status
```

The build tools themselves are running programs. Their CPU use is real computation, but it is not the later execution of your target program. Building twice and running once are three different activities.

### 3.2 What the OS prepares

For a normal native application, a launcher requests that the OS execute the selected program. On Linux, a launcher may create a child and then use `execve` to replace that child's program image. A successful `execve` does not itself allocate a new PID. The executable format provides information required to set up the new address space. A dynamically linked ELF program commonly starts through a dynamic loader that prepares dependencies before control reaches application startup code. Some references can be resolved later; not every binary uses dynamic linking.

The OS sets up the initial execution state and resource connections. A thread becomes eligible to run, and the scheduler decides when it executes. The C runtime performs startup work before calling `main`; the first instruction executed need not belong to `main`.

### 3.3 Where arithmetic happens

For intuition, imagine a fictional instruction sequence:

```text
LOAD R1, 7
LOAD R2, 5
ADD  R1, R2
```

This is **not actual x86-64 or Arm assembly**. It expresses the idea of supplying operands and computing their sum. Conceptually R1 initially contains 7, R2 contains 5, and R1 becomes 12 after the addition. A real compiler may instead compute the constant at build time, use different registers, or generate a different sequence. Library formatting and runtime startup may execute many additional instructions. Source lines do not provide an instruction count.

When running ordinary user-space instructions, the CPU can perform arithmetic without entering the kernel for each operation. Hardware still enforces memory protection, and an interrupt or fault may occur while the program is running. The OS's involvement in scheduling or memory management does not make it the interpreter of the source language.

## 4. CPython execution path — source evaluated inside a native process

### 4.1 What is launched?

With `python3 runtime_demo.py normal 7 5`, the shell resolves `python3` and passes arguments to the selected interpreter. The native interpreter executable and its required libraries are loaded as appropriate for the platform. The source file is normally read by the interpreter, not loaded by the OS as a native executable. The distinction matters when diagnosing which component is missing.

```text
shell command
    |
    v
OS launches selected Python interpreter executable
    |
    v
CPython startup and configuration
    |
    v
read script source -> parse / compile to code object containing bytecode
    |
    v
runtime evaluates bytecode and invokes built-in/library operations
    |
    v
native instructions of interpreter and native libraries run on CPU
    |
    +--> user-mode calculations, object operations and memory accesses
    +--> OS services as required (file access, I/O, memory, waiting)
    |
    v
runtime cleanup -> process termination -> status to parent
```

This is a conceptual path for a normal source-script invocation using CPython. Imported modules may use cached bytecode, native extensions or other loaders; optimized interpreter versions may specialize bytecode, and some builds support JIT compilation. Those details do not change the rule that hardware executes native instructions. Do not assume all Python implementations follow CPython's strategy.

### 4.2 Source operations and runtime operations

In `a + b`, the meaning depends on the operand types. Adding integers differs from concatenating strings. CPython must carry out the language semantics using its implementation, which is itself machine code when running natively. A single source expression can involve name access, type-related behavior, integer operations, result object handling and other work. Exact operations depend on implementation, types and execution conditions.

The runtime also handles functions and execution frames. As studied in lesson 09, a Python frame describes a language-level execution context; it is not necessarily a native stack frame. The CPU may execute many native operations for a single bytecode operation. Conversely, optimization may remove or combine operations in an implementation-specific way.

### 4.3 Comparative trace

| Question | Native C example | CPython fixture |
|---|---|---|
| What is the application source? | C text | Python text |
| What executable is launched? | Linked native application | Selected native Python interpreter |
| When is main source translated? | Typically before launching the application | Typically during this interpreter invocation |
| What directly evaluates application behavior? | Native application code and libraries | Python runtime and supporting native code |
| What does the CPU execute? | Native machine instructions | Native machine instructions |
| Who provides protected system services? | OS kernel | OS kernel |
| What can be observed at the command boundary? | Output, diagnostic text, completion status | Same kinds of evidence |

The fact that both examples print `total=12` does not establish identical execution time, memory consumption, machine instructions or syscalls.

## 5. Processes, virtual memory, scheduling and CPU execution

### 5.1 The process as the resource container

A source file stored on disk does not have a PID merely because it exists. A running interpreter or native program has a process context. The process provides a virtual address space and access to resources, such as stream handles. Threads carry execution state, including registers and a location in their instruction sequence. Multiple processes may use the same executable or library, while their private writable state remains separate unless sharing is explicitly arranged.

```text
Conceptual process address space (not a real memory map)
+---------------------------------------------------+
| mapped application/interpreter machine code       |
| mapped libraries                                  |
| runtime data / heap / allocated objects           |
| thread stacks and other mapped regions            |
+---------------------------------------------------+
           virtual addresses issued by CPU
                         |
                         v
         MMU + translation cache / page tables
                         |
                         v
           physical backing / memory hierarchy
```

The boxes show logical categories, not actual address ordering, fixed sizes, residency or physical placement. Source text, parsed representations and runtime objects may reside in different allocations. Some mapped pages may not be resident yet; a fault can cause the OS to provide backing when appropriate. The file size on disk does not tell you the process's resident memory. Shared read-only code pages and private data pages are also distinct.

### 5.2 Address translation and memory access

In the conventional virtual-memory systems studied here, software works with virtual addresses. The memory management unit (MMU) translates these addresses using the current mappings and checks permissions. The translation lookaside buffer (TLB) caches translation information. CPU caches may serve instruction or data accesses without a new DRAM access for each instruction. A translation miss is not automatically a page fault; the translation may be present in page tables. A page fault can be a normal demand-paging event or an access violation, depending on its cause and the OS response.

**Paper example:** Assume an illustrative page size of 4 KiB = 4,096 bytes. A virtual region of 16 KiB comprises four such pages. If only two pages are resident and private in this simplified model, their physical backing is 8 KiB. That is not the total resident size of a real process: executable mappings, other allocations, page sharing, page sizes and accounting matter. The example merely separates virtual range size from selected resident backing.

### 5.3 Scheduling and execution

A process need not execute continuously from launch until exit. The scheduler selects runnable threads, which execute on logical CPUs. A thread may wait for a timer or input, become runnable again, and later receive CPU time. Hardware interrupts and scheduling decisions can interrupt ordinary execution. In a conventional thread context switch, the system saves the necessary execution state and restores another context; the exact mechanism is platform-specific.

```text
Runnable --> Running --> Waiting for event
    ^          |              |
    |          | preemption   | event becomes available
    +----------+--------------+
               |
               +--> termination (when execution completes)
```

This simplified diagram is not a complete OS state machine. A waiting thread does not necessarily use a CPU throughout the wait. A runnable thread may also have to wait for its turn. The `hold` mode in the shared fixture requests a 15-second sleep; it is not a 15-second CPU-intensive loop, and elapsed completion time is not guaranteed to be exactly 15 seconds.

**Timing example (hypothetical):** A single-threaded job takes 100 ms of elapsed time and accumulates 30 ms of CPU time. Its average use over that interval is 30/100 = 0.30, or 30% of one logical CPU under this simplified calculation. The other 70 ms could include blocking, scheduling delays or other off-CPU time. Timing alone does not prove how the 70 ms was spent. Multiple active threads can accumulate CPU time greater than elapsed time.

### 5.4 User mode and kernel mode

A common protected-system distinction is between ordinary application execution (user mode) and privileged kernel execution. The instruction set and system configuration determine what is allowed. User-space code cannot directly perform arbitrary privileged operations merely because it wants to. To request an OS service, software typically calls an API or library function that may eventually issue a system call. The CPU switches to a privileged entry path under controlled rules, the kernel validates the request and performs the relevant work, and control can return to user space.

Not every user-space function calls the kernel. Some APIs do their work entirely in user space; some use cached information or other optimized mechanisms. A system call is a controlled service boundary, not the same as an ordinary function call or every source-level operation. A user/kernel transition also does not necessarily imply a switch to a different process.

## 6. I/O and termination — from a value to observable output

### 6.1 Trace the output path

Suppose the runtime has computed integer 12 and needs to display `total=12`. Formatting converts the value into text. In typical Python execution, `print()` writes text to the selected stream, which may encode it to bytes and buffer data before the underlying I/O layer transfers it. C's `printf` likewise uses a library stream in the sample. Buffering and encoding policies differ by implementation, stream and endpoint.

```text
User space:
  result value 12
     -> formatted text "total=12\n"
     -> stdout stream / encoding / possible buffering
     -> low-level I/O interface
================ protected OS service boundary ================
Kernel space (when OS-backed transfer is needed):
     -> file descriptor or handle / endpoint management
     -> terminal, pipe, file, or other supported destination
================ consumer/device path (if applicable) ===========
     -> terminal program / renderer / display system
        OR another process reading a pipe
        OR filesystem cache and storage path
```

On Linux, `write` is one possible syscall underlying a transfer to a file descriptor. Its return value reports bytes accepted by that operation (or an error); the requested count is not always fully written. Higher-level libraries can combine, split, retry or delay transfers. A terminal program can receive text through a pseudo-terminal and render it later; a file write may first enter a cache rather than immediately reaching persistent storage. Other stream implementations, such as in-memory streams, need not perform OS-backed output at all.

Therefore, a successful `print()` does not establish an exact syscall count, screen refresh count or durable-storage guarantee. `flush=True` requests a flush of the stream's buffering; it is not equivalent to persistence on disk. A displayed line is evidence of visible text, not proof of every implementation step in the path.

### 6.2 Streams and status are independent

The fixture writes `total=12` to stdout and `trace: mode=normal` to stderr. Both may appear together on a terminal, but are logically separate. Their relative visible ordering can vary with buffering. Redirection lets you collect them independently. The parent also receives a completion status. A status of 0 normally signals success according to the program's convention, not an independently verified mathematical result. A validation error can deliberately return 2; an unhandled exception typically returns a nonzero status in this simple script.

On normal termination, runtime cleanup may flush output, and the OS releases or closes process-owned resources as appropriate. The OS retains termination information for collection according to platform rules. Data stored in files or sent elsewhere can persist independently of the process. Ending a process does not delete its source file.

## 7. Worked example — trace the original shared fixture

### 7.1 The exact program

Use the following trusted program, saved as `runtime_demo.py` in your private workspace. It is the original shared module fixture, not a new curriculum file. If you already have the identical fixture from earlier lessons, reuse it; do not overwrite unrelated files. The special error modes are deliberate teaching cases. Read the program before execution.

```python
import os
import sys
import time
from pathlib import Path

mode = sys.argv[1] if len(sys.argv) > 1 else "normal"
if mode == "zero":
    print(1 / 0)
elif mode == "missing":
    import runtime_demo_missing_module_9f4a
elif mode == "file":
    Path("runtime_demo_absent_9f4a.txt").read_text(encoding="utf-8")
elif mode == "hold":
    print(f"pid={os.getpid()}", flush=True)
    time.sleep(15)
    print("done")
elif mode in ("normal", "stdin", "wrong"):
    values = sys.stdin.readline().split() if mode == "stdin" else sys.argv[2:]
    if len(values) != 2:
        print("expected two integers", file=sys.stderr)
        sys.exit(2)
    try:
        a, b = map(int, values)
    except ValueError:
        print("expected two integers", file=sys.stderr)
        sys.exit(2)
    total = a - b if mode == "wrong" else a + b
    print(f"total={total}")
    print(f"trace: mode={mode}", file=sys.stderr)
elif mode == "env":
    print(os.environ.get("RUNTIME_DEMO_MODE", "unset"))
else:
    print("unknown mode", file=sys.stderr)
    sys.exit(2)
```

### 7.2 Walk through `normal 7 5`

The launcher is invoked as:

```bash
python3 runtime_demo.py normal 7 5
```

Use your verified launcher instead of `python3` if needed. The following table describes the program's expected semantics and a conceptual system interpretation. It is not a recorded kernel trace.

| Step | Application-level meaning | System-level interpretation |
|---:|---|---|
| 1 | Shell receives command | Shell resolves interpreter and prepares invocation inputs |
| 2 | Python starts | OS establishes interpreter execution context; runtime initializes |
| 3 | Script is read and compiled | Runtime reads source and constructs executable language representation |
| 4 | Imports are processed | Runtime obtains module services; imports can involve file access and native libraries |
| 5 | `mode` becomes `normal` | `sys.argv` exposes script arguments; runtime binds a name |
| 6 | `values` becomes `['7', '5']` | Python selects argument strings, not integer operands yet |
| 7 | Length equals 2 | Runtime evaluates validation condition; no failure exit |
| 8 | `a, b` become integers 7 and 5 | Runtime performs string-to-integer conversions |
| 9 | `total` becomes 12 | Runtime executes addition semantics using native code on CPU |
| 10 | Result is printed | Stream formatting, encoding and output path as applicable |
| 11 | Trace message is printed | Separate stderr stream receives diagnostic text |
| 12 | Script ends normally | Runtime cleanup and OS termination reporting |

Expected observations (not your measured results until you run it):

| Channel | Expected value |
|---|---|
| stdout | `total=12` followed by newline |
| stderr | `trace: mode=normal` followed by newline |
| exit status | `0` |

### 7.3 Trace the arithmetic and input distinction

The argument strings `"7"` and `"5"` are text. Concatenating the strings would yield `"75"`; converting them to integers and adding produces 12. The fixture checks the number of values and performs conversion with `map(int, values)`. It does not treat command-line strings as native integers automatically. The arithmetic result is later formatted back into text. In `stdin` mode the input values come from a line of the input stream instead, but the subsequent validation, conversion and arithmetic are similar.

For the `wrong 7 5` case, the program intentionally subtracts: 7 − 5 = 2. It still prints its result, emits a trace and returns 0 on normal completion. The CPU and OS may have operated correctly; the application violated its intended addition contract. Do not diagnose a hardware or kernel fault simply because an answer is incorrect.

### 7.4 What can you claim?

| Statement | Evidence class | Reason |
|---|---|---|
| The source contains an addition expression | Observed source | You can read the supplied file |
| The run printed `total=12` | Observed execution, if captured | stdout is direct application-boundary evidence |
| The exit status was 0 | Observed execution, if captured immediately | Parent reports the status |
| The CPU executed native instructions | Architecture-based inference about this run | The runtime is a native program; exact instruction trace not captured |
| The exact runtime instruction sequence contained 10 operations | Unsupported | No measurement; not derivable from source line count |
| The program made exactly one Linux `write` syscall for stdout | Unsupported | No syscall trace captured |
| Four illustrative pages occupy 16 KiB | Simulated/model calculation | Assumed page size and page count, not actual process metrics |

Keep these labels in your lab and project evidence. An inference can be well-supported by architecture knowledge without being a direct observation of the specific run.

## 8. Failure boundaries and engineering applications

When a system produces an incorrect output or runs slowly, avoid diagnosing by intuition alone. Start at the observable boundary, identify competing explanations and gather the smallest safe evidence that distinguishes them. The earlier lessons provide the individual tools; the value of this lesson is connecting their outputs.

| Symptom | Candidate layer | Safe first check |
|---|---|---|
| Shell cannot find `python3` | Launcher/installation selection | Confirm an authorized existing interpreter command |
| File cannot be opened | Working directory/path/access | Check only the intended sandbox file and current directory |
| Syntax diagnostic | Language parsing/compilation | Read the indicated source location |
| Undefined reference during native build | Link stage | Check supplied object files and definitions |
| Required shared library unavailable | Native loader/dependency | Review expected build artifact and dependency metadata |
| `ModuleNotFoundError` | Python import/dependency | Check selected environment and exact missing name; distinguish direct and transitive imports |
| Status 0 but wrong result | Application semantics | Compare observed result to independently calculated expectation |
| Output delayed | Buffering, scheduling or I/O | Compare terminal versus redirected output; avoid assuming cause |
| High elapsed time, low CPU time | Waiting or scheduling, among other possibilities | Collect bounded evidence later using approved performance tools |
| Native binary cannot run on target | ISA/format/ABI/loader mismatch | Identify target platform and build assumptions |

### 8.1 Example: model-serving request

An AI inference service might accept a request in Python, validate input, call a native numerical library, and return serialized output over a network. Some workloads use accelerators. The host CPU executes application/runtime and driver-related native code; a GPU may execute separately dispatched accelerator work. OS services govern access to resources and communication. The request can be delayed by application processing, model computation, memory movement, waiting, network I/O or resource contention. Do not automatically attribute all latency to the language runtime or GPU.

The following is conceptual, not a measurement of a specific inference engine:

```text
request -> Python service -> validation -> native inference library
                                         -> accelerator work (if used)
        <- serialized result <- application receives inference result
OS services support scheduling, memory, I/O and device access as required.
```

### 8.2 Example: batch data pipeline

A batch worker might read a file, parse records, transform values and write another file. A successful status does not prove every record is correct or output is durably stored. Establish independent expectations, validate outputs, capture errors separately and preserve reproducible invocation evidence. This applies equally to feature pipelines, training jobs and backend tasks.

### 8.3 Engineering trade-offs

Native compilation can reduce some runtime work and provide target-specific optimizations, but binary compatibility and deployment dependencies matter. Interpreted or managed runtimes can offer portability of source, dynamic behavior and development convenience, while the runtime and native dependencies still need compatible environments. Neither execution strategy guarantees performance. Measure a defined workload before drawing conclusions. Buffering may improve throughput by reducing transfer overhead but can delay visibility. Logging improves diagnosis but can consume time and storage; log only relevant, privacy-safe information.

## 9. Guided practical activity — build an evidence-backed execution trace

### 9.1 Objective and safety contract

Trace a trusted program through source, process, inputs, runtime evaluation, CPU/OS reasoning and completion. Use the existing private sandbox established in module 00, an authorized non-administrator account, an existing editor and verified Python 3. Use synthetic inputs only. Do not install packages, modify PATH, inspect unrelated processes, dump environment variables, attach debuggers or run unknown executable files. No network or cloud service is needed.

Create a new empty lesson workspace using your existing editor/file manager, or use an existing approved workspace with confirmed-unused output filenames. The redirection operator `>` can overwrite files. Do not proceed if the output names already refer to something you need. Use the exact shared fixture above. For each step, predict before running, record actual values afterwards, and label unavailable observations as pending.

### 9.2 Confirm the launcher and record platform

On Linux/macOS, use the already verified `python3` command where available. In PowerShell on Windows use `py -3` or the verified `python` command. Do not change system configuration if no authorized interpreter resolves. The commands use these example launchers; consistently substitute the verified one.

| Purpose | POSIX shell | Windows PowerShell |
|---|---|---|
| Version | `python3 --version` | `py -3 --version` |
| Interpreter identity | `python3 -c "import sys; print(sys.executable)"` | `py -3 -c "import sys; print(sys.executable)"` |
| OS and reported machine | `python3 -c "import platform; print(platform.system(), platform.machine())"` | `py -3 -c "import platform; print(platform.system(), platform.machine())"` |

Record version and OS family. Keep only a redacted interpreter path if it contains personal details. A reported machine identifier does not alone prove every library's ABI or build architecture. If the reported interpreter path is empty or unavailable, record that limitation rather than invent a path.

### 9.3 Run and separate the normal case

In the sandbox, run:

```bash
python3 runtime_demo.py normal 7 5 > out.txt 2> err.txt
echo $?
cat out.txt err.txt
```

In PowerShell use:

```powershell
py -3 runtime_demo.py normal 7 5 > out.txt 2> err.txt
$LASTEXITCODE
Get-Content out.txt, err.txt
```

Run commands one at a time. Capture the native status immediately before inspecting files. The predicted output files contain `total=12` and `trace: mode=normal`, respectively; predicted status is 0. Text encodings and newline details can differ by platform or shell version; compare logical text. Write down the channels separately rather than treating the combined display as one stream.

### 9.4 Compare argument and stream input

Run `python3 runtime_demo.py stdin` (or equivalent verified launcher). Type `7 5` and press Enter. The fixture has no explicit prompt. It is waiting for a line of input. Capture the status immediately on return. Predict and check stdout `total=12` and stderr `trace: mode=stdin`. Distinguish text typed into the terminal from data emitted by the application. On a terminal, input echo may also be visible.

### 9.5 Observe a live process without broad inspection

In terminal A, execute `python3 runtime_demo.py hold`. The fixture prints `pid=` followed by its process identifier and requests a bounded wait. In terminal B, while the run is still active, inspect only that PID using the appropriate command (replace the illustrative 12345 with the just-printed number):

| Environment | Command |
|---|---|
| Linux/macOS where supported | `ps -p 12345 -o pid,comm` |
| Windows PowerShell | `Get-Process -Id 12345` |

Record the PID and process name as a snapshot of the authorized run. If the run finishes before inspection, repeat once and use the new PID. Do not inspect a stale PID that might be reused by another process. Do not list every process or inspect other users' data. Let terminal A complete naturally; expect `done` and status 0. If the tool is unavailable, label live observation pending. The snapshot does not identify all memory mappings, scheduler events or instruction addresses.

### 9.6 Observe failure and recovery

Run these separately, capturing each status immediately. Use the known Python launcher. Do not execute the `missing` or `file` modes for this activity unless the earlier lesson's synthetic absence preconditions have been met; they are not necessary here.

| Invocation suffix | Predicted stdout | Predicted stderr or diagnostic | Status |
|---|---|---|---:|
| `normal 7` | empty | `expected two integers` | 2 |
| `zero` | empty | traceback including `ZeroDivisionError` | nonzero |
| `wrong 7 5` | `total=2` | `trace: mode=wrong` | 0 |
| `normal 7 5` | `total=12` | `trace: mode=normal` | 0 |

Explain why the validation failure is deliberate, the arithmetic exception happens during runtime and the wrong result is a logic error even with status 0. The final baseline establishes recovery for this specific test case, not proof of universal correctness.

### 9.7 Optional native comparison (approved GCC on Linux only)

If a trusted GCC toolchain is already authorized, save the C example in section 3 as `native_trace.c` in a fresh private workspace with no conflicting filenames. Otherwise, complete the native diagram on paper. Do not install a compiler just for this lesson. Use only this supplied source, not an arbitrary downloaded binary.

```bash
gcc -S native_trace.c -o native_trace.s
gcc -c native_trace.s -o native_trace.o
gcc native_trace.o -o native_trace
./native_trace
echo $?
```

Run one command at a time and stop if a build command fails. `-S` produces assembly; `-c` produces an object without linking; the final build command links the executable. Do not execute a stale artifact after a failed build. Expected program output is `total=12` and status 0. Read the generated assembly as text if desired; do not assume it matches the fictional instructions in section 3 or infer its dynamic execution count. Explain why the OS launches the resulting executable instead of the C source. This command sequence is GNU/Linux-oriented, not a universal Windows build procedure.

### 9.8 Create two evidence-labeled diagrams

Draw both execution routes without copying the diagrams. Include a source artifact, translator/runtime, launch, process context, scheduled thread, CPU, user/kernel boundary, OS-backed I/O and completion. Mark the directly captured interpreter version, output and PID snapshot separately from conceptual mappings and inferred instruction execution. Do not draw a kernel transition between each source line. Connect the I/O path back to the user-space code requesting the transfer.

### 9.9 Evidence record and completion gate

Use a plain-text or Markdown table in your private learning notes. `Pending` is a valid result if the environment blocks an activity.

| Field | Your record |
|---|---|
| Case ID, date, OS, interpreter/version | |
| Source identity and redacted workspace | |
| Command and synthetic input | |
| Predicted stdout/stderr/status | |
| Actual stdout/stderr/status | |
| Observed, inferred or simulated claims | |
| Discrepancy and safe diagnostic | |
| Rerun result and remaining limitation | |

Completion requires a correct normal run, input comparison, controlled failure and recovery, own-PID observation, and two accurate diagrams. Native compilation is optional; a paper diagram is acceptable for that route. No fabricated observation satisfies the live process gate. Leave the process to finish, close temporary terminal sessions, retain only useful sanitized evidence, and avoid deleting unrelated data.

## 10. Common misconceptions and corrections

| Misconception | Correct model |
|---|---|
| Source is directly executed by the CPU | Native instructions are executed; translation/evaluation depends on implementation |
| Every Python statement is interpreted by the OS | The runtime implements the language; the OS provides system services |
| All applications must first be compiled into standalone native executables | Some execute within a language runtime or use other strategies |
| CPython bytecode is the CPU instruction set | It is an implementation-specific abstract instruction representation |
| The shell adds the integers passed as script arguments | The script performs conversion and arithmetic in this example |
| `execve` by itself creates a PID | Successful exec replaces the calling process image |
| `main` must be the first instruction of a native application | Loader/runtime startup may execute first |
| Each source line equals one machine instruction | Translation, optimization and runtime operations break that correspondence |
| Arithmetic always requires a syscall | User-mode arithmetic can occur without one |
| Every syscall switches to another process | A privilege transition is not necessarily a context switch |
| Every memory access goes to DRAM | Caches and translations can satisfy accesses differently |
| All mapped memory is resident | Demand paging and sharing affect physical backing |
| Waiting for 15 seconds consumes 15 seconds of CPU time | Waiting and CPU execution time are distinct |
| A print call is one write syscall | Buffering, encoding and library behavior can alter the transfer pattern |
| Flushing a stream guarantees durable storage | Stream flushing and storage persistence are different guarantees |
| A diagnostic on stderr always means failure | stderr is a stream, independent of exit status |
| Status 0 guarantees the answer is correct | Correctness needs independent validation |
| A PID snapshot proves every startup event | It only reports selected process information at that moment |

## 11. Independent practice, knowledge assessment and mastery verification

### 11.1 Independent exercises

Attempt these without referring to the guided answers. For unavailable execution, mark the practical evidence pending rather than inventing results.

**Exercise A — changed-input argument trace.** Predict the outputs and status for `normal 13 -4`. Trace the string operands, integer conversion, result, output streams and completion. Execute and compare.

**Exercise B — stream-based input.** Predict and execute `stdin` with the line `9 6`. Explain what changes in the acquisition of inputs and what remains the same in the computation path. Capture separate logical channels.

**Exercise C — native versus CPython.** Draw the two paths from memory. Mark the point at which source is translated, what artifact is launched, where the CPU executes native instructions, and where the kernel is needed. If you do not have GCC, use the paper route only.

**Exercise D — evidence audit.** A teammate claims, "The program printed one result, so it executed one CPU addition and one write syscall." Identify what was observed, what is unsupported and what additional instrumentation would be needed (name the type of evidence only; no tracing tools required). Explain possible effects of constant folding and buffering.

**Exercise E — timing and memory model.** Assume a single-threaded task takes 200 ms elapsed and 50 ms CPU time. Compute the average use of one logical CPU. In a simplified model with six 4 KiB virtual pages, three resident private pages, compute virtual range and selected physical backing. Explain why neither calculation reveals the precise waiting cause or total process memory.

### 11.2 Checkpoints — read only after attempting

| Exercise | Expected checkpoint |
|---|---|
| A | stdout `total=9`, stderr `trace: mode=normal`, status 0 |
| B | stdout `total=15`, stderr `trace: mode=stdin`, status 0 |
| C | Native build precedes target launch; CPython interpreter launch precedes script evaluation; both execute native instructions and use OS services |
| D | Output observed if captured; exact machine sequence and syscall count unsupported; need dynamic instruction and syscall evidence for exact claims |
| E | 50/200 = 25%; six × 4 KiB = 24 KiB; three × 4 KiB = 12 KiB; assumptions are illustrative |

### 11.3 Formative knowledge assessment

Answer in your own words before consulting the checkpoints.

| ID | Question | Checkpoint |
|---|---|---|
| Q01 | What is the difference between build and launch? | Translation/artifact preparation versus establishing an execution context |
| Q02 | What executable runs in `python3 runtime_demo.py`? | The resolved interpreter executable; script is its input |
| Q03 | What does the CPU directly execute in the Python path? | Native instructions belonging to runtime/library code and any generated native code if applicable |
| Q04 | Does every ordinary addition enter kernel mode? | No; ordinary user-mode arithmetic can run directly |
| Q05 | Why does a process need virtual mappings? | Address-space abstraction, protection and controlled backing/sharing |
| Q06 | What is the difference between a thread being runnable and running? | Eligible for execution versus actually executing at a given instant |
| Q07 | Is sleeping for 15 seconds equivalent to using 15 CPU seconds? | No; off-CPU waiting is distinct from CPU execution |
| Q08 | Does successful `execve` itself create a new PID? | No; replaces program image of calling process |
| Q09 | Why can stdout appear later than stderr? | Different buffering, destinations and scheduling; no guaranteed global display ordering |
| Q10 | Does one print imply one write syscall? | No; implementation, streams, encoding and buffering may alter mapping |
| Q11 | Why does `wrong 7 5` return 0 with result 2? | Valid execution of intentionally wrong subtraction logic; status is not a correctness proof |
| Q12 | What is observed versus inferred in a PID-and-output exercise? | Captured PID/output/status observed; internal instruction and syscall path inferred unless independently measured |

### 11.4 Mastery gate

This is a lesson-level formative gate, not the module's final assessment. Suggested threshold: at least 10 of 12 questions correct, with Q02, Q03, Q04, Q10 and Q12 all correct. Correct every missed answer and attempt a changed example. In addition, demonstrate:

- [ ] I can trace both source-to-execution routes without notes.
- [ ] I can annotate the user/kernel boundary correctly.
- [ ] I can explain why a Python source line is not a CPU instruction.
- [ ] I captured and reconciled normal and failure outputs with exit status.
- [ ] I observed the bounded process using its own current PID, or recorded a pending environment gate.
- [ ] I separated direct observations from architectural inferences and simulations.
- [ ] I can propose a safe first diagnostic for a wrong result or startup failure.

Mark the lesson `pass` only when required practical and conceptual gates are satisfied. Otherwise mark `needs remediation` or `pending environment` and identify the missing evidence. A paper trace supports conceptual learning but does not replace an actual process observation. Repeat the weakest topic using new synthetic inputs before advancing.

## 12. Learning notes, retention and next lesson

Write a brief explanation of the whole journey in your own words: source is a description; translation or evaluation realizes behavior; the OS establishes and manages execution resources; the CPU executes native instructions; libraries and kernel services support I/O; results and status are captured separately. Include a diagram, one misconception you corrected, and one observation you could not make with the provided commands. Keep your evidence private and redact personal paths and process details if sharing it later.

Retain the layered trace for the guided laboratory and practical project. In later software, data, DevOps and AI engineering, it becomes a diagnostic framework for distinguishing application bugs, interpreter configuration, native dependency problems, scheduling, memory pressure and I/O. Module 17 will revisit measurements and troubleshooting at greater depth. Do not infer that foundational understanding already qualifies you to tune an actual production runtime.

**Next scheduled lesson:** `14-api-abi-and-binary-compatibility-fundamentals.md`. It will connect source-level interfaces, binary-level interoperability and instruction-set compatibility. Continue only after reviewing this lesson's mastery gate.
