# 08 — What Happens When a Program Starts

## 1. Lesson identity, prerequisites and learning objectives

| Curriculum level | Original designation |
|---|---|
| Discipline | `01-Computer Fundamentals/` |
| Stage | `01-Computer & Digital Foundation/` |
| Category | `C03-Operating Systems, Runtimes and Virtualization/` |
| Module | `12-Programs-Languages-and-Runtime-Foundations/` |
| Current lesson | `08-what-happens-when-a-program-starts.md` |
| Level | Foundational computer systems and runtime reasoning |

### 1.1 Central question

When you type `python3 hello_runtime.py` and press Enter, what happens between that action and the moment the output appears? What is prepared before the first statement in the script runs? What happens to the computation and its resources when it finishes?

Earlier lessons explained the distinction between a program and a process, how native artifacts are built, how libraries are linked, how a runtime evaluates bytecode, and how to start Python. In this lesson, you connect those ideas into a single execution lifecycle. The objective is not to implement a loader, scheduler or interpreter. It is to understand their distinct responsibilities and locate the layer at which a startup failure occurs.

### 1.2 Prerequisites

| Earlier topic | Knowledge to retrieve |
|---|---|
| Lessons 01–03 | Program vs process; source vs instructions; translation vs execution. |
| Lesson 04 | Compilation, linking, loading and symbols. |
| Lesson 05 | Executable images, shared libraries and loadable segments. |
| Lesson 06 | Language runtimes, native instructions and bytecode. |
| Lesson 07 | Existing interpreter, shell prompt, REPL and script execution. |
| `04-CPU-Organization-and-Instruction-Execution/` | Instruction pointer/program counter, registers, fetch/decode/execute mental model. |
| `05-Memory-Architecture-and-Hierarchy/` | RAM, caches, storage and locality. |
| `07-Motherboard-Buses-Devices-and-System-Boot/` | Machine boot is different from launching an application. |
| `08-Operating-Systems-and-Process-Management/` | Processes, threads, scheduling and system calls. |
| `09-Operating-System-Memory-Management/` | Virtual addresses, mapping, permissions and pages. |
| `10-Filesystems-Files-and-Data-Formats/` | File paths, permissions and stored artifacts. |
| `11-Terminal-Shell-and-Linux-Fundamentals/` | Command resolution, working directory, streams and exit status. |

Readiness check: explain the difference between a file and a process; name the layer that resolves a shell command; explain what a virtual address represents; identify the kind of instructions a CPU can execute. Revisit the corresponding upstream lesson if any explanation is unclear. No prior C programming, process API programming or assembly programming is required.

### 1.3 Learning objectives

By the end, independently:

- Trace a trusted program from launch request through process setup, executable mapping, runtime initialization, execution and termination.
- Separate a launcher, an executable file, a process, a thread, a runtime and a script.
- Explain why Linux `execve` replaces a process image and does not itself allocate a new PID; contrast it with Windows `CreateProcess`.
- Explain the purposes of virtual address-space mappings, initial thread context, executable entry points and runtime initialization.
- Distinguish a runnable thread from a running or waiting thread, and explain why a live process need not continuously consume CPU time.
- Identify your own short-lived interpreter process and capture its normal completion and exit status.
- Separate observed process evidence from inferred loader, scheduler and CPU mechanisms.
- Locate likely launch, loading, initialization, execution and termination failure boundaries without changing system configuration.

### 1.4 Scope and working method

Core: ordinary user-space program startup and termination, PID identity, executable mappings, interpreter startup and safe process observation. Awareness: copy-on-write, demand paging, entry point versus `main`, dynamic relocation, inherited resources and readiness of services. Deferred: detailed stack frame layout (lesson 09), application argument and stream contracts (lesson 10), dependency compatibility (lesson 11), error taxonomy (lesson 12), complete source-to-CPU tracing (lesson 13), ABI details (lesson 14), process API programming, kernel implementation, advanced tracing and profiling. The subsequent virtualization and performance modules deepen isolation and measurement.

Use the sequence **understand → predict → observe → compare → explain → independently repeat**. Do not install new tools, alter PATH, edit system files or inspect other users' processes. All diagrams are conceptual unless explicitly marked as actual observations.

## 2. Fundamental mental model — a program begins a lifecycle

### 2.1 Stored instructions are not running instructions

A file on storage can remain there for years without executing. Reading its contents in an editor displays a representation of those contents. The editor is a running program, but the source text displayed by it is not automatically a running computation.

A launch request asks an operating system, usually through an existing launcher, to arrange an execution context for a program. A native executable contains machine instructions and supporting format metadata. A Python source file contains text that must be evaluated by an appropriate implementation. For a normal `python3 script.py` invocation, the executable selected for startup is the interpreter; the source file is input to that interpreter.

| Object | Role | Typical lifetime |
|---|---|---|
| `hello_runtime.py` | Stored source text | Until modified or removed |
| Python interpreter executable | Native launchable artifact | May be used by many launches |
| Shell | Running command interpreter | Often persists across multiple commands |
| Interpreter process | Running OS-managed execution context | From creation to termination |
| Thread | Schedulable flow of execution | Within a process |
| PID | OS-assigned process identifier in its relevant scope | Temporary; may be reused |
| Runtime state | Objects, code representations, configuration and execution state | Generally tied to the executing runtime |

A useful analogy is a recipe in a kitchen. The recipe is a stored description, the kitchen session is a context for preparing a meal, and a cook carries out operations. Opening a recipe is not cooking. The analogy stops here: an OS manages addresses, protection, scheduling and resources with technical rules; it is not a literal cook, and the CPU does not read source code like a person reading a recipe.

### 2.2 The lifecycle at a glance

```text
Persistent storage                 Existing execution context
------------------                 --------------------------
Executable or interpreter          Shell / GUI launcher / service manager
        |                                      |
        |                             request to launch
        +-------------------+------------------+
                            v
                  OS process / image setup
                  virtual address space, initial context
                            |
                     loader preparation
                            |
                native entry point / runtime startup
                            |
                 application instructions and data
                    ^       |        ^
                    |       v        |
                    +-- scheduler ---+   (throughout execution)
                            |
                I/O, results, termination
                            |
                   status available to launcher
```

The diagram is a teaching ordering, not a universal exact event timeline. Scheduling is needed for user-space loader and runtime code itself. Mapping and initialization can occur incrementally. Threads may wait and resume many times. Libraries may also be loaded after startup. The OS kernel and hardware mechanisms are already operating while the launch request is being handled.

### 2.3 Application startup versus system boot

System boot brings up the machine's operating environment, including the kernel and essential system services. Application startup happens within that environment. Starting a script does not reset the processor, initialize firmware or reboot the operating system. An application may start automatically during OS boot, but these remain different lifecycles. Similarly, opening a new shell or container does not necessarily boot a new machine.

## 3. The launcher — turning a request into a program invocation

### 3.1 What happens at the shell

A shell is already running when you enter a command. It reads and interprets the command line according to its own grammar. For an ordinary external command it determines the program to invoke and arranges its arguments, environment, working directory and standard streams. It then uses an appropriate OS facility to run it.

Example (POSIX-style shell):

```bash
python3 hello_runtime.py
```

This is a command typed at the shell, not Python source. In the normal invocation, `python3` is resolved through the shell's command rules, including search paths where applicable, and `hello_runtime.py` is the script argument. Aliases, functions, built-ins, launchers and platform-specific resolution can change what the command does. A built-in like a shell's `cd` often executes within the shell itself; it need not start a child process. A command line is therefore not proof of an additional process.

Use the verified launcher from lesson 07. On Windows it may be `py -3` or `python`; `py` can select and launch another interpreter. Do not assume the first word on a command line is the eventual OS process name. Do not alter search paths to make an exercise work.

### 3.2 Information prepared for an ordinary child launch

| Item | Why it matters |
|---|---|
| Executable identity | Determines which machine-code artifact is requested. |
| Arguments | Supply startup instructions or input strings to the application. |
| Environment | Carries inherited or explicitly supplied configuration. |
| Working directory | Provides a reference point for ordinary relative paths. |
| Standard streams / applicable handles | Establish input and output connections, possibly to files or pipes. |
| Security context | Constrains which resources the process may access. |

These values are not necessarily all independent copies or all inherited unchanged. A launcher may explicitly configure them, and OS-specific inheritance and security rules apply. This lesson establishes the boundary; lesson 10 examines application-visible inputs and streams in detail.

### 3.3 Launch failures can precede application execution

If the requested executable cannot be found, is not permitted to run, or is incompatible with the host's loader, the intended program may never execute its own initialization code. A shell may display an error, but that does not prove the application's error handler ran. Ask whether the error came from the launcher, the OS, the dynamic loader or application code. Error strings are clues, not infallible classifications.

## 4. Process creation and program-image replacement

### 4.1 What is a process image?

A process is an OS-managed execution context. Its program image, in the sense used here, is the set of executable code, initialized execution data and associated address-space structures prepared for the program being run. Distinguish this in-memory execution context from the executable image stored as a file. The two are related, not identical: the in-memory layout includes resources and mappings beyond the original file.

A process is associated with an identifier, protection context, address space, resource references and one or more threads while executing. A thread has a context including registers, instruction pointer and stack-related state. Creating a process and replacing the executable image of a process are different operations.

### 4.2 Linux: the conventional fork-and-exec model

A common conceptual route for an external command on Unix-like systems is:

1. An existing process calls a process-creation facility, such as `fork`.
2. In the conventional `fork` model, the child is created with its own PID and a separate virtual address space initially resembling the parent's. The OS may use copy-on-write to avoid eagerly copying every memory page.
3. The child arranges any required launch details.
4. The child requests `execve` for the desired executable, arguments and environment.
5. On success, `execve` replaces that child's old program image with a new one. It does **not** create a second new process ID, and it does not return to the old application's next instruction.
6. The parent can wait for the child or continue other work, depending on how the command was launched.

```text
Before creation        After child creation       After successful execve

Shell PID 100          Shell PID 100              Shell PID 100
     |                     |                           |
     |                     +-- Child PID 101           +-- Child PID 101
     |                         inherited-like image        new executable image
     |                         (initially)                 e.g. interpreter

                        new PID assigned             same child PID retained
```

All PID numbers in this diagram are fictional. Actual PIDs are assigned by the OS; they need not be consecutive.

`fork` creates the child; `execve` replaces the calling process image. Some launchers use other facilities such as `posix_spawn` or optimized creation paths. Do not assert that every command or shell always uses a particular fork/exec implementation. A shell can also deliberately replace its own image instead of creating a child; do not experiment with the shell's `exec` command in this beginner exercise.

### 4.3 Copy-on-write and replacement intuition

In a conventional Linux fork, pages can initially refer to shared physical backing. If a process writes to a page that must be private, the memory system can arrange a private copy. This reduces unnecessary copying for a child that soon replaces its image. It is not the same as both processes sharing all mutable variables. A deliberately shared memory mapping has different semantics. This is an awareness topic, not a claim that all pages or resources are copied or shared in the same way.

On a successful exec, the old program mappings are replaced, a new execution environment is prepared, and many attributes change. Some process attributes and resources survive according to the API rules (for example, open file descriptors that are not marked close-on-exec in the ordinary case). Do not conclude that everything survives just because the PID survives, or that every resource is discarded.

A failed `execve` normally returns an error to the calling context; rare failures after the old image has been destroyed can terminate the process instead. You only need the ordinary distinction: success means the old program does not continue; failure does not guarantee a successful launch.

### 4.4 Windows: CreateProcess creates a process and initial thread

For a native Windows application, a launcher can request creation through `CreateProcessW`, a Windows API. This creates a new process and its primary thread. The supplied executable, command line, environment, working directory and other parameters help define the new execution context. Handles and security settings follow Windows rules. The caller receives information identifying the new process and thread. Process creation can return successfully before the new application's initialization is complete; a created process is not necessarily a ready service.

```text
Existing launcher process
         |
         | CreateProcess request
         v
New process + primary thread
         |
         +-- executable image and dependent DLL preparation
         +-- runtime and application initialization
         +-- scheduling, execution, termination
```

This is a Windows API-level mental model, not a claim about the private sequence of Windows kernel internals. Windows command-line parsing differs from POSIX argument-vector conventions; the interpreter or language runtime exposes its own application-level interface.

### 4.5 Compare the operations

| Question | Linux `fork` | Linux `execve` | Windows `CreateProcessW` |
|---|---|---|---|
| Creates a new process? | Yes | No, replaces calling image | Yes |
| Allocates new process identity for resulting execution? | Child gets its own PID | Existing PID retained on success | New process receives identity |
| What happens to original execution context? | Parent continues separately; child starts from fork return | Old image is replaced | Caller remains a separate process |
| What code runs afterward? | Initially inherited child context | New program | New executable and its startup code |
| Does the call prove app initialization succeeded? | No | No | No |

Worked paper example: launcher A has PID 200. It creates child B with hypothetical PID 420. B successfully requests execution of Python. B is now running the Python program image and still has PID 420. A remains PID 200. If A later launches another child, that child has its own identity during its lifetime. Neither source file names nor PIDs alone establish what the child is doing.

### 4.6 Why a PID is temporary evidence

A PID identifies a process within an OS's relevant identifier scope at a particular time. It is not a permanent application identity, user identity, source file ID or proof of readiness. PIDs can be reused after termination and can differ across PID namespaces. Two instances of a script normally have distinct interpreter processes, provided the launcher actually starts distinct processes. In an already-running REPL, evaluating a new expression does not by itself create another OS process.

For the practical activity, observe the PID printed by your own currently running fixture during its short wait. Do not later use an old PID as proof that the original program is still present; never send a signal to a PID copied from a tutorial.

## 5. Loading the executable and preparing virtual memory

### 5.1 Why the OS cannot simply copy a file into RAM and run it

An executable format communicates more than raw instruction bytes: it tells the loader about the target machine, entry point, relevant regions, alignment and access requirements. A loader must establish appropriate mappings and prepare the environment for execution. An ordinary operating system also enforces protection and compatibility constraints. An incompatible file format or architecture may prevent native startup even if the file exists.

The stored artifact and memory representation can differ in size and structure. Debugging metadata may remain on disk. A region intended to begin with zero-valued data may occupy memory without corresponding initialized data bytes in the file. Shared libraries, stacks, runtime allocations and other mappings can increase the total address space. Some pages may be backed by files, others may be anonymous. Some are resident, others not.

### 5.2 Virtual address space and mappings

A virtual address is an address used by executing code in its address-space context. The OS and processor's memory-management mechanisms cooperate to translate addresses and enforce access permissions. It is not simply a raw physical RAM location. A mapping associates a virtual region with backing or rules for supplying its contents.

Conceptual address-space sketch (not actual addresses, sizes or order):

```text
Process virtual address space                 Possible backing
+---------------------------+
| Executable code           | -------------> executable file pages
| read / execute            |
+---------------------------+
| Initialized data          | -------------> file-backed/private pages
| read / write              |
+---------------------------+
| Zero-initialized data     | -------------> zero-filled memory as needed
+---------------------------+
| Shared-library mappings   | -------------> library-backed pages
+---------------------------+
| Runtime allocations       | -------------> anonymous memory and other mappings
+---------------------------+
| Thread stack region(s)    | -------------> memory managed under OS rules
+---------------------------+
| Unmapped / reserved gaps  | -------------> no immediately accessible data
+---------------------------+
```

The regions are not required to appear in this order; the OS, loader, compiler and runtime affect actual layout and permissions. An executable image may contain multiple segments with different access rights. Some mappings can be created or modified later. Different processes may have the same numerical virtual address referring to different physical backing; read-only file-backed pages can also be shared.

### 5.3 Demand paging and resident memory

Demand paging means the system can arrange for page contents to be supplied when needed instead of making every mapped page physically resident before user code begins. When a needed page is not currently available in the appropriate translation state, a page fault can allow the OS to resolve the access. A valid demand-page fault is not necessarily a program crash. An invalid access can instead cause a protection failure or application termination. Some systems also prefetch or populate pages earlier.

Example using explicitly hypothetical values:

- File-backed region mapped: 16 MiB.
- Assume only 4 MiB of that region is resident at a chosen moment.
- Resident portion of that region: `4 ÷ 16 × 100 = 25%`.
- If pages are 4 KiB, then 16 MiB corresponds to 4,096 pages and 4 MiB to 1,024 pages (`1 MiB = 1,024 KiB`).

This is a simplified example for a single region, not a real process memory measurement. It does not imply the process uses exactly 4 MiB of physical RAM, because stacks, libraries and other pages may be resident, and shared pages complicate accounting. Actual page sizes, residency and memory accounting vary. Never infer resident RAM from executable file size or PID evidence. Measuring process memory properly belongs to the performance and OS memory modules.

### 5.4 The initial thread context and entry point

The OS establishes a runnable execution context containing architecture-specific register state, instruction pointer and stack-related state. In a typical native launch, an entry point is determined from the executable and applicable loader configuration. If a dynamic loader is involved, execution may initially begin in that loader before transferring control toward the executable's startup code. An entry point is not automatically the first line of a high-level `main` function.

The initial stack or startup data can communicate arguments and environment information to the program under the applicable platform conventions. Native runtime startup then prepares the abstractions required by the program. Lesson 09 explores function calls and stack frames, but no particular stack addresses, offsets or calling conventions are required here.

### 5.5 Dynamic loader and runtime setup

For a dynamically linked Linux ELF executable, the executable metadata can designate an interpreter for dynamic linking, commonly the dynamic loader. It prepares required shared objects and the references needed for execution. Some symbols may be resolved lazily, depending on the build and loader policy. For Windows PE images, the loader prepares executable and dependent DLL mappings using Windows conventions. This is the practical continuation of lessons 04 and 05; it is not another compilation step.

Native code may require startup code to initialize runtime state before the application's main logic. An interpreter may require additional setup of language objects, built-in functions, module search configuration and other runtime structures. An executable can be valid yet fail because a required library or configuration is unavailable. That failure can occur before the first user-level application statement. Do not try to reproduce it by removing real system libraries.

## 6. Native execution versus interpreter startup

### 6.1 Native path: a compiled C example

Recall the two-file C program from the previous lessons. Once the build has produced a suitable executable, launching it normally does not invoke the compiler again. The build stage has already produced native machine code and supporting metadata.

```text
Earlier build (not repeated on every launch)
C source -> compiler / assembler -> object files -> linker -> executable

Ordinary launch
launcher -> OS execution setup -> executable mappings
         -> dynamic loader if applicable -> native runtime startup
         -> application main logic -> native instructions on CPU
         -> output / termination
```

The CPU executes native instructions in both the loader and application. Ordinary user-space calculations do not require a system call for every arithmetic operation. When the program needs OS-managed resources, it may invoke a library or OS interface, which can lead to kernel execution. The exact instruction and system-call sequence depends on implementation and is not established by this diagram.

### 6.2 Interpreter path: a Python script

In the normal shell invocation `python3 hello_runtime.py`, the OS prepares the selected Python interpreter executable. CPython's native startup code initializes the language runtime. It reads the selected script, parses and compiles source to a code representation (normally Python bytecode), then evaluates it. CPU hardware executes native instructions from the interpreter and its supporting libraries. If the implementation uses native optimizations or JIT compilation, some execution paths can differ.

```text
hello_runtime.py (source text) ----------------------+
                                                     |
launcher -> OS setup -> native Python executable      |
                      -> loader / library preparation |
                      -> CPython runtime initialization
                                    |
                                    v
                      script read / parse / compile
                                    |
                               code / bytecode
                                    |
                      interpreter / execution engine
                                    |
                 CPU executes native machine instructions
                                    |
                         output, cleanup and exit
```

This is the ordinary standalone CPython script path, not a statement about all Python implementations or embedded interpreters. A script may be executable through an OS-specific interpreter declaration or file association; an interpreter can also already be running, as in a REPL or notebook kernel. Such cases change how the runtime is reached, but Python source still is not directly a native CPU instruction sequence.

### 6.3 Worked example — what is prepared before `print(2 + 3)`?

Imagine the saved `hello_runtime.py` from lesson 07:

```python
print(2 + 3)
```

| Stage | What happens conceptually | What a basic terminal session can establish |
|---|---|---|
| Request | Shell receives command and resolves launcher | Command entered; selected version can be checked |
| Launch | OS establishes execution context for interpreter | A PID can be observed if the process lives long enough |
| Load | Executable and necessary library regions are prepared | Not established by output alone |
| Initialize | Runtime establishes interpreter state | Inferred from successful execution and runtime model |
| Source handling | Script is read and compiled by CPython | Source text is known; exact internal sequence not observed |
| Evaluate | Integer addition or equivalent evaluation produces 5 | Expected output is 5; actual output if run |
| Output | Runtime writes formatted result to configured stream | Output can be captured |
| Terminate | Runtime ends; OS makes outcome available | Exit status can be recorded |

CPython can optimize constant expressions such as `2 + 3` before evaluation. Do not infer that an actual addition instruction executed merely because source contains `+`. The important distinction is the behavior and the execution layers, not a guessed native instruction trace.

## 7. Scheduling, execution, waiting and termination

### 7.1 Process lifetime is not continuous CPU occupation

A process provides resources and address space for its threads. The scheduler assigns processor execution opportunities to eligible threads according to OS policy. The CPU runs instructions of a scheduled thread, and the OS can suspend or resume it when it needs to schedule other work. A thread may voluntarily wait for data or a timer, or be preempted.

A simplified state model:

```text
                          scheduler selects
       runnable / ready ---------------------> running
              ^                                  |
              |                                  | wait for I/O or timer
              |                                  v
              +----------------------------- waiting / blocked
                     event or timer permits progress

running ------ preemption / yield ------> runnable
running ------ normal exit / failure ---> terminated
```

This is an abstract teaching model; actual OS state names and transitions vary. A process can have several threads in different states. A process waiting for I/O can still exist and retain a PID. On a multicore CPU, multiple threads can execute at once; a single thread executes on a CPU at a time in this ordinary model. A scheduler does not interpret Python statements and does not have to be invoked for every instruction.

### 7.2 The difference between elapsed time and CPU time

When a program requests `time.sleep(15)`, Python suspends execution of the calling thread for a requested duration. The thread does not need to busy-loop for 15 seconds. After the wait it can become runnable again; actual resumption can be later due to scheduling and other factors. The demonstration is intentionally finite, not an exact timing guarantee. Other threads or processes can continue during the wait.

Hypothetical accounting example: suppose a single-threaded program spends 20 ms on CPU before a wait, waits for 15,000 ms, then needs 10 ms of CPU to finish. Ignoring all other delays:

- CPU execution time for these two intervals: `20 + 10 = 30 ms`.
- Elapsed time: `20 + 15,000 + 10 = 15,030 ms = 15.03 s`.
- CPU time divided by elapsed time: `30 ÷ 15,030 × 100 ≈ 0.20%`.

These are invented values for one teaching example, not measurements of the fixture or the whole system. The real timing depends on platform and scheduling; aggregate CPU time can exceed elapsed time for a multithreaded program using multiple cores. Do not calculate CPU utilization from the PID or the sleep duration alone.

### 7.3 Output and I/O during execution

A computation can update memory without producing terminal output. When it prints, the language implementation may convert a value to text, buffer the result, and eventually use OS-provided mechanisms to write to a stream. The stream may be connected to a terminal, file or pipe. Buffering and the receiving application affect when output appears. Output does not establish that a particular number of system calls occurred, nor that data was made durable on storage.

The fixture will use `flush=True` when displaying its PID to request immediate flushing of Python's output stream, so the observation can begin while the child remains active. This does not force every downstream buffer to display instantly or guarantee a disk flush. Keep this distinction for lesson 10.

### 7.4 Normal termination and failure

When a simple standalone program finishes, it may return an exit code through runtime and OS mechanisms. In a normal foreground shell launch, the shell waits for the command and makes its reported exit status available. By convention, zero commonly represents success, while nonzero often indicates failure. Applications and launchers define particular meanings, and abnormal termination may be represented differently. The convention is not proof that the result is logically correct.

The OS releases process resources according to its rules. On Linux a terminated child can retain a minimal status record until the parent collects it through a wait mechanism; this is not a still-running computation. On Windows, the process object can remain while other handles refer to it, even though execution has ended. Shared resources or separately running child processes can outlive the process. Normal application cleanup, such as flushing buffers, is not guaranteed for every abnormal termination. A remaining on-disk output file is not a live process.

Worked distinction:

| Observation | What it supports | What it does not prove |
|---|---|---|
| PID printed | Runtime reached a statement reporting its process ID | Ready service, exact instruction trace or RAM usage |
| Matching current PID snapshot | Process exists during that observation, in the inspected scope | Continuous CPU usage, exact thread state or future existence |
| `done` printed | Runtime reached the final print statement | Successful exit by itself |
| Exit status 0 | Reported successful termination for this simple invocation | All output is correct, durable or secure |
| Nonzero status | Reported abnormal or unsuccessful outcome under the relevant convention | The exact cause without further evidence |

## 8. Engineering applications and startup failure boundaries

### 8.1 Locate the earliest failing boundary

| Boundary | Illustrative symptom | Safe first diagnostic |
|---|---|---|
| Command resolution | Launcher reports command not found | Recheck known approved launcher and spelling from lesson 07. |
| Executable access / format | Permission or executable-format diagnostic | Check trusted artifact identity, platform and authorization; do not bypass security. |
| Native loading | A required shared library is unavailable | Review known build/dependency metadata and deployment documentation. |
| Runtime initialization | Interpreter cannot initialize normally | Confirm interpreter version and approved environment; read the diagnostic. |
| Script selection / compilation | Missing script path or invalid syntax | Check the intended file and read the relevant source. |
| Application execution | Unhandled exception, invalid input, incorrect output | Use the smallest trusted reproducible example and compare result to the contract. |
| Service readiness | Process exists but intended work cannot yet be performed | Check application-defined readiness evidence, not merely the PID. |
| Termination | Nonzero reported status or incomplete output | Record status immediately, inspect the relevant diagnostic and avoid unsupported conclusions. |

The same message can surface at different layers. For example, a missing file might be the executable requested by a launcher, a script read by an interpreter, a shared library or a data file opened during application execution. Always identify which component attempted the access. Avoid broad repair actions such as reinstalling Python, changing global permissions or deleting libraries merely because startup failed.

### 8.2 Industry applications

**Backend services:** starting an HTTP service can include OS launch, language runtime initialization, configuration, imports and opening a listening socket. A process manager may report a PID before the application is actually able to respond. Later modules teach liveness/readiness checks and health probes; here, understand that process creation and readiness are distinct.

**Data engineering:** a batch worker can start successfully and then fail when attempting to access an input file. Separate the executable launch from source handling and data access, then use exit status and output evidence to locate the failure.

**AI engineering:** a model-serving process may load Python, native numerical libraries, model parameters and device-specific runtime resources. It may exist long before it can serve predictions. Startup latency, initialization time and steady-state inference latency are different metrics. Memory and accelerator allocation must be measured using appropriate tools, not guessed from the size of the Python file.

**Deployment and reliability:** a process supervisor may report that a child was started, but an early initialization failure can terminate it before it becomes useful. Repeated restarts are not a substitute for diagnosing incompatible dependencies or incorrect configuration. Packaging, dependency management, health probes, orchestration and profiling belong to later modules.

### 8.3 Example startup timeline for a service

Suppose an illustrative service is launched at relative time 0, has a process at 30 ms, completes runtime initialization at 200 ms, finishes application initialization at 1,500 ms, and accepts its first request at 1,600 ms. Then process creation is visible after 30 ms, but application readiness takes 1.5 s in this simplified example. The first request happens 1.6 s after launch. The 1,470 ms difference between process visibility and readiness shows why a PID cannot establish application readiness. These are hypothetical times, not a measured trace or recommended timeout.

## 9. Guided practical activity — observe a trusted process from launch to exit

### 9.1 Purpose, tools and boundaries

The shared `runtime_demo.py` fixture belongs to the roadmap's practical learning sequence. This lesson uses it primarily to observe startup and termination; later lessons and the guided lab expand the same fixture's argument, stream, compatibility and error cases. It is supplied rather than written from scratch because this is a runtime foundations course, not a Python programming test.

Use a dedicated private workspace on a device you are authorized to use, an existing text editor, two local terminal sessions and an already-installed verified Python 3 interpreter. Use only synthetic values. Do not use administrator privileges, install new tools, change PATH, dump the environment, inspect broad process listings, send signals or run any untrusted executable. The directory is an organizational boundary, not a security sandbox. If execution is unavailable, complete the paper activity and mark the live evidence pending. If the environment does not allow two terminals or local process inspection, observe output and exit status where possible; leave the PID snapshot gate pending.

### 9.2 Prepare the original shared fixture

Save the following exact supplied source as `runtime_demo.py` in your approved private workspace. If it already exists from the roadmap activities, compare its content before proceeding; do not overwrite unknown files. Read the complete script before execution. Only use the modes specified in this lesson. If you later use the `file` mode, confirm that the synthetic absent filename is absent; never delete an existing file to create a failure.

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

Reading guide:

| Line or construct | What to understand now |
|---|---|
| `import os`, `import sys`, `import time` | Obtain access to library facilities. |
| `from pathlib import Path` | Obtain a file-path abstraction. |
| `sys.argv[1]` | Select a supplied mode; the next lesson on arguments develops this further. |
| `if`, `elif`, `else` | Select one branch of the provided program. |
| `os.getpid()` | Ask for the current process ID through Python's OS interface. |
| `flush=True` | Request flushing of the Python output stream. |
| `time.sleep(15)` | Suspend the calling thread for a requested duration, allowing a bounded observation opportunity. |
| `print("done")` | Indicates the program reached the statement after the wait. |
| `sys.exit(2)` | Deliberately reports unsuccessful termination for invalid input in this script. |
| `normal` / `wrong` | Perform addition or intentional subtraction respectively. |

Do not infer that reading the script has already executed it. Saving the file prepares a source artifact; the next launch starts the interpreter.

### 9.3 Verify launcher and environment

Reuse the launcher confirmed in lesson 07. Example POSIX commands:

```bash
python3 --version
python3 -c "import sys; print(sys.executable)"
```

Windows PowerShell equivalents, only if this is your verified launcher:

```powershell
py -3 --version
py -3 -c "import sys; print(sys.executable)"
```

If your verified command is `python`, substitute it consistently. `py -3` is not universally available. Record only the Python version, implementation if known, OS family, architecture (from existing authorized system information) and a redacted executable path when needed. Do not dump the environment or record your actual user directory in shared evidence. Run the fixture in the directory containing the saved file. If the launcher is not resolved, stop the live steps and record the blocker; do not install or modify global settings.

### 9.4 Predict a normal launch and observe its outcome

Before executing, fill in predicted input, output, error stream and exit status. The program intends to add the two integers.

POSIX shell:

```bash
python3 runtime_demo.py normal 7 5
echo $?
```

PowerShell with verified `py -3`:

```powershell
py -3 runtime_demo.py normal 7 5
$LASTEXITCODE
```

Expected application stdout: `total=12`. Expected stderr: `trace: mode=normal`. Expected status: `0`. Both streams may appear on the same terminal, and their relative display order is not guaranteed. Record the status immediately after the native command, before another command can alter it. The numeric result proves the observed case agrees with its expected arithmetic; it does not prove every input is correct.

Optional if you need clear separation and the following file names are unused in your workspace:

```bash
python3 runtime_demo.py normal 7 5 > out.txt 2> err.txt
echo $?
cat out.txt err.txt
```

PowerShell:

```powershell
py -3 runtime_demo.py normal 7 5 > out.txt 2> err.txt
$LASTEXITCODE
Get-Content out.txt, err.txt
```

Do not overwrite existing unrelated evidence; use a fresh private directory or unused names. PowerShell versions can differ in native output redirection behavior and encoding. Compare logical text content, not exact bytes. The separate stream exercise is a preview of lesson 10.

### 9.5 Observe the short-lived interpreter process

Prepare both terminals before launching so you can act during the requested 15-second wait. Terminal A runs the fixture; terminal B performs only a targeted read-only observation of the PID printed by your own program. Neither terminal needs administrator privileges.

**Terminal A — launch:**

```bash
python3 runtime_demo.py hold
```

On Windows, use your verified launcher, for example `py -3 runtime_demo.py hold`. The program should display `pid=` followed by an actual number, wait, then display `done`. While A is active, do not type the inspection command into the Python program's input.

**Terminal B — observe:**

For Linux or macOS, substitute the actual printed numeric PID for `12345`:

```bash
ps -p 12345 -o pid,comm
```

For Windows PowerShell, substitute the actual numeric PID:

```powershell
Get-Process -Id 12345
```

`12345` is a placeholder. Never run the example with that arbitrary value. Do not use an unfiltered process listing. In the result, compare only the PID and process name with the expected interpreter. The process name may reflect the actual interpreter executable rather than the original launcher or script filename. Some `ps` and PowerShell versions format their output differently. If the fixture already printed `done` or the PID lookup did not return a matching live interpreter, do not continue inspecting that number. A PID can be reused. Rerun once from terminal A if necessary, and inspect only the new printed PID while that particular run is active. If the observation is still unavailable, mark it pending.

Example of the *shape* of a successful Linux observation, not actual learner evidence:

```text
    PID COMMAND
  12345 python3
```

This is a fictional placeholder example. You must record your own actual PID and process name if observed. If your own command yields no result, record the actual outcome, not the sample.

**Terminal A — normal completion:** let the fixture finish on its own. After `done` and the shell prompt return, immediately run `echo $?` on a POSIX shell or `$LASTEXITCODE` in PowerShell. Expected status: `0`. Do not terminate the process manually. A requested sleep duration is not a strict execution deadline; scheduling can delay resumption. If completion does not occur as expected, stop advancing, use the authorized environment's normal troubleshooting procedure and record the issue rather than manipulating unrelated processes.

### 9.6 Interpret the observed lifecycle

Draw your own version of this conceptual chain:

```text
source file -> launcher request -> OS interpreter process
            -> interpreter runtime -> script branch executes
            -> PID output -> calling thread waits -> runnable again
            -> done output -> termination -> shell reports status
```

Remember the scheduler supports the launcher, loader and runtime too. The process existence and output are directly observable here; OS internal implementation details and exact scheduling transitions are inferred from the model and source behavior, not captured by the PID snapshot.

| Claim | Appropriate evidence classification |
|---|---|
| "The source file contains a hold branch." | Observed by reading the saved file. |
| "The run printed this PID." | Observed only if captured from this run. |
| "The filtered process listing matched this PID." | Observed only if the inspection succeeded during the run. |
| "The runtime requested a sleep." | Source-derived explanation, supported by expected behavior. |
| "The thread was in a particular kernel scheduling state at a particular instant." | Not established by the specified PID/name snapshot. |
| "The executable and libraries were mapped according to ordinary platform mechanisms." | Inferred from the platform model, not a measured map. |
| "The program consumed 4 MiB of physical RAM." | Unsupported by the exercise. |
| "The process returned status 0." | Observed only if captured immediately after this run. |

### 9.7 Compare a simple application-level failure

Use the same trusted program, with intentionally insufficient synthetic input:

```bash
python3 runtime_demo.py normal 7
echo $?
```

PowerShell equivalent:

```powershell
py -3 runtime_demo.py normal 7
$LASTEXITCODE
```

Expected stdout: empty. Expected stderr: `expected two integers`. Expected status: `2`. The expected diagnostic originates from the fixture's own validation branch, not from a missing native library or a shell command-resolution failure. If you observe it, the interpreter started and the script reached that branch. Compare with the earlier successful normal run. The program can begin correctly and still return an unsuccessful result. Rerun `normal 7 5` to confirm the fixture is still usable; no global repair is required.

### 9.8 Record evidence and complete the activity

Use an actual private evidence table. Leave actual-result cells blank until you perform the step; use `pending environment` or `not observed` rather than copying expected outcomes. Store sanitized notes rather than full system dumps.

| Run | Prediction | Actual stdout / stderr | Actual exit status | Evidence or limitation |
|---|---|---|---|---|
| G1 normal 7 5 | total=12; trace; 0 | | | |
| G2 hold | own PID, matching snapshot, done; 0 | | | |
| G3 normal 7 | validation diagnostic; 2 | | | |
| G4 normal 7 5 recovery | total=12; trace; 0 | | | |

For G2, separately record actual printed PID, matched process name, whether observation was within the run, and confirmation of normal completion. Record OS family, architecture, verified interpreter, commands, synthetic input, date, discrepancy explanation and evidence category. Do not share credentials, environment dumps, personal file paths, or unrelated process information. Retain useful evidence in the private workspace; close temporary terminals normally when done. Do not delete unrelated data.

Completion requires the correct paper lifecycle, an accurately classified successful and unsuccessful run, and actual matching PID observation and completion evidence where authorized. If the live steps are blocked, your conceptual understanding can still be assessed, but practical mastery remains pending. No later laboratory or assessed project has been completed merely by reading this lesson.

## 10. Common misconceptions and corrections

| Misconception | Correct mental model |
|---|---|
| Opening a `.py` file executes it. | A text editor normally reads and displays source; launching an interpreter to evaluate it is a different action. |
| Starting any app boots the computer. | The OS already exists; application startup occurs within it. |
| Every shell command creates a child. | Built-ins, functions and other shell constructs may execute in existing contexts. |
| `execve` creates a new PID. | A successful Linux exec replaces the calling process image. Process creation is distinct. |
| A PID never changes or gets reused. | It identifies a process in a relevant scope during its lifetime and can later be reused. |
| The process named `python3` is necessarily running my file. | Name alone is insufficient; correlate the PID reported by your own active run. |
| Windows `CreateProcess` is simply the same operation as Linux `execve`. | The Windows API creates a new process and primary thread; Linux exec replaces an image. |
| All bytes of an executable must be resident before any code runs. | Mappings can be prepared before all pages are resident; demand paging and other mechanisms apply. |
| Executable file size equals resident RAM usage. | File bytes, virtual mappings, resident pages and shared backing are different measures. |
| The CPU always starts at the source-level `main`. | Entry point, loader and runtime startup can precede application main logic. |
| The OS directly executes every Python line. | CPython handles source and bytecode; CPU executes native instructions from the runtime and libraries. |
| A process with a PID is using the CPU continuously. | Its threads can be runnable, executing or waiting, and can change state. |
| `sleep(15)` proves precisely 15 seconds of elapsed time. | It requests a suspension duration; actual resume time varies. |
| Printed `done` proves successful exit. | Capture the reported exit status separately. |
| A zero exit status guarantees correct results. | Zero is a convention; logic errors may still produce wrong output. |
| Process created means service ready. | Runtime and application initialization may still be incomplete. |
| Termination deletes the executable file. | It ends execution and releases applicable resources; stored files generally remain. |

## 11. Independent practice, knowledge assessment and mastery verification

### 11.1 Independent exercises (attempt before checking answers)

**Exercise 1 — Draw the execution path.** On paper draw a native executable launch and an ordinary CPython script launch. Identify where native instructions are first executed by the CPU, where source is interpreted or compiled, and where OS services support I/O. Include scheduling throughout rather than only at the end. Label the diagrams conceptual.

**Exercise 2 — Process identity.** A hypothetical shell with PID 310 creates a child with PID 920. The child successfully calls `execve` to run a native program. Which PID identifies the new program's execution context? Does the parent's original image change? What would a Windows `CreateProcess` request do instead? What evidence would establish whether the native application's own initialization completed?

**Exercise 3 — Virtual memory and timing.** A hypothetical region maps 32 MiB and 8 MiB is resident. Compute its resident percentage and page counts assuming 4 KiB pages. A single-threaded computation uses 25 ms of CPU, waits 2,000 ms, then uses 15 ms of CPU. Assuming no other delays, compute total CPU time, elapsed time and CPU/elapsed percentage. Explain why neither calculation measures your actual Python process.

**Exercise 4 — Repeat the practical trace with independent input.** Before execution predict `normal 13 -4`, then run it using your verified launcher, capture status immediately and explain the result. Repeat `hold` with a fresh PID, observing only that live run, then record its normal completion. Do not reuse the previous PID or assume it changes to a consecutive value. For an independent failure case, predict and run `normal abc 5`. Record both output channels where available and the status. If environment access is unavailable, mark the practical evidence pending and do the paper portion.

**Exercise 5 — Diagnose startup and readiness.** Consider three hypothetical services: A's executable cannot be located; B's process starts but the runtime reports a missing dependency; C reports a PID and initializes but is not yet ready to serve requests. For each, locate the likely boundary, identify one additional piece of safe evidence to seek and explain why immediately reinstalling the runtime or retrying indefinitely would be a poor first step.

### 11.2 Knowledge assessment (closed notes)

1. What is the difference between a stored executable and a process image?
2. What role does a shell or launcher play before a program runs?
3. In the conventional Linux model, which operation creates a child and which operation replaces its image?
4. Why does successful `execve` retain the PID but not continue the old application's instructions?
5. How does Windows `CreateProcess` differ from Linux `execve` at the API level?
6. Why can a live process have a PID while its calling thread is not executing CPU instructions?
7. Why does file size not establish resident RAM consumption?
8. Why is the executable entry point not necessarily `main`?
9. What is the native artifact prepared by the OS when you invoke `python3 runtime_demo.py hold`?
10. What can a matching PID-filtered process listing establish? Name two things it cannot establish.
11. Why should a printed `done` message and exit status be recorded separately?
12. Why is application startup different from machine boot, and why is process creation not the same as service readiness?

### 11.3 Answer checkpoints — open only after attempting

**Independent exercises:**

1. Native path: launcher → OS process/image and memory setup → loader/runtime startup → native application code → I/O and exit. CPython path: launcher → OS prepares interpreter executable → native runtime initialization → script read/compile → runtime evaluates representation → I/O and exit. CPU executes native instructions during startup and evaluation, including launcher/loader code. OS and scheduler support many stages. These diagrams do not establish an actual trace.
2. PID 920 remains after successful image replacement; the parent remains PID 310 in its separate context. Windows `CreateProcess` creates a new process with its own identity and primary thread. Application-specific output, diagnostic or readiness evidence is needed to establish initialization; a PID alone is insufficient.
3. `8/32 × 100 = 25%`; mapped pages = `32 × 1,024 ÷ 4 = 8,192`; resident pages = `8 × 1,024 ÷ 4 = 2,048`. CPU time = `25 + 15 = 40 ms`; elapsed time = `25 + 2,000 + 15 = 2,040 ms`; percentage = `40/2,040 × 100 ≈ 1.96%`. These are hypothetical inputs, not observations or total process memory accounting.
4. `normal 13 -4`: `total=9` on stdout, `trace: mode=normal` on stderr, status 0. `normal abc 5`: no stdout, `expected two integers` on stderr, status 2. `hold`: own actual PID, then `done`, expected status 0. A matching snapshot must be your own evidence; no fixed PID or exact elapsed time is predicted.
5. A: launcher/executable resolution or access; inspect verified command identity. B: loader/runtime/application dependency boundary, refine using the actual diagnostic and when it was emitted. C: application readiness; inspect the application's appropriate readiness evidence. Repair only after identifying the failing layer.

**Assessment answers:**

1. A stored executable is persistent encoded artifact plus metadata; a process image is the prepared execution representation within an OS context, with mappings and state.
2. Interpret the request, resolve the invocation, arrange inputs and applicable resources, and use OS launch mechanisms.
3. Conventional `fork` creates a child; successful `execve` replaces the caller's program image.
4. Process identity survives but the old code and execution state are replaced by the new image on success.
5. `CreateProcess` creates a new process and initial thread; `execve` replaces the existing process image. Neither proves that application initialization succeeded.
6. The process can exist while the thread waits or is ready but not currently scheduled.
7. Virtual mappings, backing, residency, runtime allocations and shared pages differ from the stored file's byte count.
8. Native loader and runtime startup code can execute before source-level application logic.
9. The selected Python interpreter executable (possibly reached through a launcher). The script is input to it.
10. It supports that a matching process was present during the snapshot; it does not establish exact instruction sequence, memory use, exact scheduling states or readiness.
11. Printed output is a communication event; exit status is a separate termination outcome. One alone does not establish the other.
12. Machine boot establishes the OS environment; application startup happens within it. A created process may still be initializing, blocked or failing.

### 11.4 Mastery criteria

Recommended formative gate for this lesson (not the later module assessment rubric): achieve at least 10/12 accurate assessment answers, including questions 3, 4, 5, 7, 9 and 10. Explain corrections in your own words and redo a changed example. The following checklist also applies:

- [ ] I can draw the lifecycle for native and Python programs without memorizing implementation-specific internals.
- [ ] I can distinguish launcher, process, thread, executable, runtime and source file.
- [ ] I can explain Linux process creation versus image replacement and the Windows API contrast.
- [ ] I can explain why mapping does not imply residency and why a live process need not be running on a CPU at all times.
- [ ] I captured the actual own-PID observation, normal completion and exit status, or accurately marked that practical requirement pending.
- [ ] I independently predicted and verified changed-input success and validation failure, or marked unavailable execution pending.
- [ ] I labeled all evidence honestly, avoided unsafe commands and retained only sanitized notes.

If any critical concept is weak, return to the corresponding section and draw a new diagram. If an observation is blocked, revisit the safe tooling readiness guidance rather than bypassing restrictions. Conceptual pass and practical pass are separate; claim full lesson mastery only after both are complete. These are learning checks, not certification of production expertise.

## 12. Learning notes, retention and next lesson

In `learning-notes.md`, record the lesson filename, a diagram of the startup chain, your explanation of the fork/exec distinction, the Windows contrast, an explanation of demand paging, one misconception you corrected, actual sanitized process evidence if available, any unresolved blocker, and one example of how you would diagnose a startup failure in an AI service. Distinguish what you observed from what you inferred. Do not copy a hypothetical PID into your notes as real evidence.

Retain these core distinctions: **launch request ≠ process creation ≠ image replacement ≠ runtime initialization ≠ application readiness ≠ termination**. These events can be connected without being equivalent. A process is an execution context, not a filename or an output line. A program's existence in a process listing alone says little about its correctness, CPU utilization or memory residency.

The next scheduled lesson is `09-function-calls-stack-frames-and-return-address-intuition.md`. It develops the function invocation and return mechanism inside the execution context you have just studied. Keep the distinction between abstract language frames and machine-level frames in mind; detailed calling conventions and stack layout are not required to complete this lesson.
