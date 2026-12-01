# 05 — Programs, Executables, Processes and Process Identifiers

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/` (Stage 0)  
**Category:** `C03-Operating Systems, Runtimes and Virtualization/`  
**Module:** `08-Operating-Systems-and-Process-Management/`  
**File:** `05-programs-executables-processes-and-process-identifiers.md`  
**Lesson:** L05 — Program representations, running instances and process identity  
**Version:** 1.0 — reviewed instructional-design baseline  
**Module outcome:** O02 (contributes to mastery with L06–07 and L16)

## 1. Introduction: a program is not its execution

Imagine a recipe stored in a notebook. The recipe tells someone what to do, but it does not cook a meal by itself. Two cooks can follow the same recipe simultaneously, use different ingredients, and reach different stages of preparation. Stopping one cook does not erase the recipe or necessarily stop the other cook.

A computer program is similar to the recipe. Its instructions may be stored in a file even when nobody is executing them. When the operating system (OS) prepares an execution environment for a program, that environment is a **process**. The execution streams within that environment are **threads**. The analogy is useful for separating stored instructions from ongoing activity, but a real process also includes protected memory, operating-system-managed resources, permissions and execution state.

A process need not be performing CPU instructions at the exact moment you look at it. It may be waiting for input, data from storage, or another event. It is still an existing process. Conversely, a saved program that has not been launched does not automatically have a process of its own.

Why does this matter? A backend application can have several workers running the same program. A data pipeline may start separate jobs from the same executable. An AI inference service may run multiple model-serving processes. To investigate such a system correctly, an engineer must know which particular execution instance a measurement or event describes. Mistaking an executable name or a reused numeric identifier for permanent identity can result in incorrect diagnostics and unsafe operations.

### 1.1 Learning objectives

By the end of this lesson, independently demonstrate that you can:

1. Distinguish a program, source code, an executable representation, a process and a thread.
2. Explain the roles of a loader, runtime, kernel and scheduler in preparing execution, without implementing them.
3. Draw two distinct processes launched from the same program representation, showing their protected address spaces and three threads in total.
4. Explain process identifiers (PIDs), thread identifiers (TIDs) and parent process identifiers (PPIDs) in their platform-specific contexts.
5. Recognize a reused PID, a missing identity field, a changed parent and a changed process name without making unsupported identity claims.
6. Explain why a window, application name, process and thread are not interchangeable.
7. Produce two evidence rows using an authorized read-only observation or the supplied fictional fixture, clearly separating evidence, inference and uncertainty.

### 1.2 Depth contract

| Depth | Required competency |
|---|---|
| M — Master now | Source/executable/process/PID/TID distinctions; multiple runs; identifier lifetime and scope; process versus window; safe identity and ownership reasoning |
| I — Introductory awareness | Loader and runtime responsibilities; parent-child relationships; process image replacement; namespaces; thread-group leader convention; memory sharing and accounting limits |
| D — Defer | Compiler design, binary loader implementation, ABI details, process-creation APIs (L16), process lifecycle details (L06), thread architecture (L07), accounting (L15), virtual memory internals (Module 09), containers and cgroups (later modules) |

A paper notebook is sufficient for every mandatory analytical activity. Programming, shell commands, administrative privileges and new software installations are not prerequisites.

## 2. Prerequisites and foundational recall

| Earlier reference | Recall before proceeding |
|---|---|
| Module 01 — Computer Systems and Digital Literacy | Distinguish hardware, software, firmware, data and running applications. |
| Module 02 — Number Systems and Digital Data Representation | Interpret decimal identifiers, bytes, KiB and MiB. A numeric label is not necessarily a quantity. |
| Module 04 — CPU Organization and Instruction Execution | Explain registers, program counter, instruction execution and ISA compatibility. |
| Module 05 — Memory Architecture and Hierarchy | Distinguish addresses, physical RAM and protected address-space abstractions. |
| Modules 06–07 — Storage and System Boot | Distinguish a stored file from data in RAM; recall the OS's role in device access. |
| [L01](01-what-an-operating-system-does.md) | OS resource management, abstraction and isolation. |
| [L02](02-windows-linux-macos-and-unix-like-systems.md) | Kernel family, executable format, ISA, APIs and ABI compatibility. |
| [L03](03-kernel-user-space-and-privilege-modes.md) | Protected address spaces, hardware privilege and OS authorization. |
| [L04](04-system-calls-and-hardware-access.md) | Controlled kernel requests and the distinction between ordinary instructions and kernel services. |

**Recall challenge (answer before reading the key):** What does the program counter represent? Where is a saved executable ordinarily stored? Why cannot one ordinary process freely read another process's private memory? Can a process exist without currently executing on a CPU? Convert 4,096 KiB to MiB. Does a compatible CPU alone guarantee that an executable runs?

**Recall key:** the program counter represents instruction location/state according to the ISA; a saved file resides in persistent storage under ordinary assumptions; OS-configured hardware protection restricts private memory access; yes, a process can wait; 4 MiB; no, format, ABI, OS, dependencies and permissions also matter. Review the corresponding prior material if any distinction is unclear.

## 3. From an idea to a running instance

### 3.1 Program and source code

A **program** is an organized set of instructions intended to accomplish a computational task. The term can describe the logical software as well as a stored representation of it. For this lesson, distinguish the abstract task from its representations and from each running instance.

**Source code** is a representation written in a programming language, ordinarily intended to be read and maintained by people and processed by language tools. For example, a programmer might write instructions to accept two numbers, calculate their sum and display the result. Source is data until an appropriate execution mechanism gives it computational effect.

This is a conceptual algorithm, not executable syntax or a required programming exercise:

```text
INPUT two numbers
ADD the numbers
DISPLAY the result
```

The CPU does not understand the natural-language labels in this model. A software implementation must express the operations through the appropriate programming language and execution mechanism. Learning how to implement this is reserved for the programming discipline.

### 3.2 Executable representation

An **executable representation** is a form of a program that an appropriate loader or runtime can use for execution. In everyday OS terminology, an executable file often means a native program file accepted by the OS loader. Here, executable representation is deliberately broader to include scripts or intermediate representations that require an interpreter or runtime.

A native executable can contain machine instructions, information about how parts of the file should be mapped, and references to dependencies. The CPU runs instructions from appropriately mapped memory, not directly from the filename or extension. The file format and execution environment must be compatible with the machine and OS.

Compilation translates source into another representation, often native machine code or an intermediate representation. Interpretation executes a program through a runtime that reads or processes the program representation; a runtime may also compile parts of the program. These are not mutually exclusive language categories. A script is not necessarily a native executable binary, and an executable permission or `.exe` suffix alone does not establish compatibility.

| Representation | Example (illustrative only) | What is needed for execution? |
|---|---|---|
| Source text | `calculator.c` | Appropriate language tools and a compatible resulting execution environment |
| Native executable | `calculator.exe` in a Windows model | Compatible ISA, format, ABI, loader, dependencies and authorization |
| Native executable | `calculator` in a Linux model | Compatible ISA, ELF format where applicable, ABI, loader, dependencies and authorization |
| Script | `calculator.py` | Compatible interpreter/runtime and dependencies; launch mechanism varies |
| Intermediate code | A managed runtime's bytecode file | Compatible runtime, which may interpret or compile instructions |

These filenames are fictional. Do not create, download or execute them for this activity. File extensions are conventions rather than proof of what bytes a file contains. ABI means application binary interface: binary-level conventions allowing compiled components to cooperate. ISA means instruction set architecture: the instruction and architectural-state contract exposed by a processor.

### 3.3 Execution paths (simplified models)

```text
Native route:
  source --language/build tools--> native executable
                                      |
                          authorized launch request
                                      v
                             OS + loader/runtime
                                      v
                              process + thread(s)
                                      v
                               CPU instructions

Interpreter route:
  source/script ---------> compatible interpreter/runtime
                                      |
                      running in an OS-managed process
                                      v
                               CPU instructions
```

The arrows represent transformations or execution relationships, not a required sequence of system calls. In the second route the interpreter itself executes machine instructions and processes the script. It may use pre-existing or newly created execution resources, depending on how it was launched. A script is not necessarily a separate process from its interpreter, and a runtime can serve multiple scripts within one process.

### 3.4 Process image versus file image

A file on storage contains a persistent representation. A process image describes the execution-time program and associated memory mappings in a particular process. This may include executable code, libraries, runtime data, working storage and stacks. A process also has OS-managed resources and metadata that are not simply bytes copied from the executable file.

An executable file may remain unchanged while a process modifies its own runtime data. It is also possible to replace a process's program image under the appropriate OS mechanism. On Unix-like systems a successful `exec`-family operation can replace the image while preserving the process ID. Do not infer that changing the program name always means a new process has been created. The details of `fork`, `exec`, `wait` and spawn belong in L16; no implementation is required now.

## 4. What is a process?

A **process** is an OS-managed execution environment associated with a running or otherwise existing program instance. It provides a context in which threads can execute using permitted resources. Depending on the platform and phase of its lifecycle, the OS maintains information about the process even when it is waiting or has terminated but some status information is still retained. Do not assume that the presence of a metadata row proves active execution.

### 4.1 What the OS manages

| Component | Purpose in the conceptual model |
|---|---|
| Virtual address space | Defines the addresses accessible within the process and their mappings, subject to protection. |
| Program code and mapped libraries | Supply instructions that execution threads can use. |
| Runtime data | Holds variables, temporary allocations and application working state. |
| Thread execution state | Includes registers, instruction location and stack context for each thread. |
| Open resource references | Allow controlled access to files, communication endpoints and other OS objects. |
| Security context | Supplies identity and applicable access restrictions for resource requests; details vary by OS and thread. |
| Process metadata | Provides identifiers, lifecycle information and other kernel-maintained attributes. |

This is an explanatory model, not a universal process-control-block layout. A process-control block is a textbook term for OS-maintained information about a process; an implementation may distribute it across several objects and structures. Thread-specific state is discussed in L07.

```text
Persistent storage          Process A (virtual address space)
[program file] ----map/load--> [code / libraries] ----+
                               [runtime data]        |
                               [stack A1]            |--> thread A1 execution
                               [stack A2]            +--> thread A2 execution
                                        |
                      controlled OS-managed resource references
                                        |
                                 kernel / hardware
```

Arrows show conceptual association, not unrestricted access. A thread has its own execution state, but threads in one ordinary process generally share the address space. Their separate stacks are not normally separate process-level protection domains. Code mappings may use shared physical backing; process isolation does not imply a dedicated RAM chip for each process.

### 4.2 Loader, runtime and scheduler: who does what?

Suppose a user launches a compatible desktop editor. The following is a simplified successful fresh-process case, not a guarantee that every click creates a new process.

1. A launcher requests execution using an OS interface. A running application may instead handle the request in an existing process; assume a new process here.
2. The OS and loader check applicable format, compatibility and access requirements. Failure may stop the launch or occur later during initialization.
3. They establish the process's execution environment and address mappings. Depending on the OS, the initial thread and identifier are established as part of creation, or an existing process replaces its image.
4. Required code and runtime support become available through mappings or loading. Not all file contents must be copied into RAM immediately; detailed memory mechanisms are deferred.
5. Initial execution state is prepared. A stack is a region used for execution-related data such as function call information; the program counter identifies instruction execution location under the applicable ISA.
6. A runnable thread becomes eligible for scheduling. The scheduler chooses an eligible execution unit according to its policy and available CPU resources.
7. The CPU executes instructions in the selected thread's context. If the application requires an OS service, it uses controlled interfaces as described in L04.

The kernel coordinates protected resources, the loader prepares program representations, the runtime provides execution support, the scheduler selects runnable work, and the CPU executes machine instructions. These roles cooperate and may be divided differently across operating systems.

### 4.3 Process versus active execution

A process can contain runnable threads, waiting threads or a mixture of both. A snapshot showing an existing process does not tell you whether a thread executed during the entire sampling interval. On a multicore system several threads may execute simultaneously, subject to scheduling and available hardware contexts. On a single logical CPU context, multiple runnable threads can take turns. Exact state transitions and scheduling calculations are covered in L08–09.

## 5. One executable, multiple processes, multiple threads

The following diagram preserves the module's foundational example. All identifiers are fictional.

```text
program on disk (one representation)
     ├─ launch → Process A PID 2100 (example) → thread A1, A2
     └─ launch → Process B PID 2101 (example) → thread B1
separate protected address spaces unless authorized sharing
```

Interpretation:

- One stored program representation is used by two fresh process instances in the same illustrative OS context.
- Process A and Process B have distinct PIDs while they coexist.
- A has two execution threads; B has one. These are three threads distributed across two processes, not three independent processes.
- A and B can execute the same instructions while holding different runtime data. An intentional shared mapping is a controlled exception to private-data isolation, not a loss of all protection.
- Closing or terminating A does not inherently terminate B, although application-specific dependencies may cause related behavior. The original file is not automatically deleted by ordinary process exit.

### 5.1 A worked numerical model: count the right objects

Assume both process instances above have exactly the indicated native threads in a single snapshot. Let `F` be the number of distinct stored program representations in the example, `P` the count of distinct process instances, and `T_i` the number of threads in process `i`.

```text
F = 1 stored representation
P = 2 process instances
T_A = 2 threads
T_B = 1 thread
T_total = T_A + T_B = 2 + 1 = 3 threads
```

The counts describe different kinds of objects and are not interchangeable. Do not compute a workload's throughput from thread count. For a simplified model with `N` available logical CPU contexts, the number of simultaneously executing selected native threads cannot exceed `min(T_total, N)`; actual runnable state, affinity, scheduling and other work may reduce it. For example, if N = 2 and all three are runnable, at most two of those three execute at a particular instant in this model. It does not mean the third is terminated or that the two finish twice as fast.

The count of three threads applies to this snapshot only. Counts may change. An application-level task, coroutine or runtime-managed thread label is not automatically the same as an OS-native thread. No real CPU measurements are inferred from this calculation.

### 5.2 Independent data and shared backing

Consider a toy editor launched twice with two unsaved documents. A holds the text `alpha` in private writable data, while B holds `beta`. Both may refer to the same stored code file, but their private data can differ. Changing A's private text to `gamma` does not change B's text to `gamma` under the model's isolation assumptions. Deliberate IPC (interprocess communication) or shared mappings could let them exchange data; the application and OS must support and authorize that arrangement.

A thread in A may read the process's shared data and modify it under appropriate coordination. That is different from B freely accessing A's private data. Shared-address-space coordination and IPC mechanisms are addressed in L07, L11 and L12.

## 6. Process and thread identifiers

### 6.1 What a PID means

A **process identifier**, abbreviated PID, is a numeric identifier the operating system exposes for a process within an applicable identifier scope. The number helps software and tools refer to the process. It is not the program's filename, a memory address, a CPU number, a measure of importance or a permission token.

For example, PID 2100 is a decimal label in the earlier model. Subtracting PID 2100 from PID 2101 yields the integer 1, but that difference does not establish that they were launched one second apart, that one is a child of the other, or that their addresses differ by one byte. Do not apply arithmetic to identifiers as though they were metrics.

An identifier can be unique among relevant existing processes at a particular time while not being permanently unique over history. The exact reuse rules depend on the OS and object lifetime. A numeric label alone cannot prove that the process at a later time is the original instance.

### 6.2 TID and process membership

A **thread identifier**, abbreviated TID, identifies a thread according to the OS or runtime interface's conventions. In the Linux native thread model, threads within the same thread group share the process ID reported by `getpid`, while each has its own native thread ID reported by `gettid`. The thread-group leader's TID equals that group's PID. A tool that displays a process row and several thread rows can therefore repeat the PID while showing different TIDs. This is expected, not evidence of duplicate independent processes.

On Windows, a native thread also has its own identifier, and process and thread identifiers are different kinds of references. Do not import Linux's leader-ID equality into the Windows or macOS model. Runtime-specific identifiers (for example a language's managed thread ID) may have a different scope or representation. Record the tool label and the identity convention before interpreting the number.

| Linux-style SAMPLE row | PID (thread group) | TID (native thread) | Meaning |
|---|---:|---:|---|
| A1 | 4100 | 4100 | Leader in process A |
| A2 | 4100 | 4101 | Another thread in A |
| B1 | 4200 | 4200 | Leader in process B |

There are two process groups and three native threads in this fully specified snapshot. The first two rows belong to the same process group; their resources are not two independent copies of the process's address space. A process monitor might show only a single row for A with thread count 2. Do not equate row count from arbitrary tool views with process count without checking the grouping.

### 6.3 PPID and creation relationships

A **parent process identifier**, abbreviated PPID, is a process relationship label supplied by the relevant OS or tool. In a typical Unix-like creation model, a parent creates a child and the child has a parent relationship while both exist. A parent can later exit; on Linux, an orphaned process may be reparented to an appropriate reaper process. Parent relationships and namespace visibility may therefore change. A changed PPID is not sufficient evidence of a new child process instance.

Windows exposes creation-related process information but does not implement the identical Unix parent/wait/reparenting model. Avoid applying Unix assumptions to Windows task trees or assuming a displayed parent still exists. A numerical parent label is not permission to inspect or control the parent. In particular, an unrelated service that appears in a process tree remains outside this module's allowed operational scope.

```text
SAMPLE: Unix-like relationship at one observation time

  parent P (PID 4000)
       |
       | creation/parent relationship, not a permission grant
       v
  child C (PID 4100)
       |-- thread T1 (TID 4100)
       `-- thread T2 (TID 4101)

At a later time, parent P may exit and C may have a new parent.
The same C instance can continue to exist.
```

### 6.4 Identifier scope, namespaces and restarts

A PID is meaningful within its operating-system context. Two different computers, virtual machines or OS environments can independently assign the same PID to different processes. A Linux PID namespace can give one process different visible identifiers from different namespace perspectives, and different processes in disjoint namespaces may have the same visible number. A namespace is an OS mechanism that provides a scoped view of resources or identifiers; its implementation is deferred.

For example, two Linux guests can each show PID 700 without identifying the same execution instance. Do not combine their records. Conversely, a process visible in both a container view and a host view can have different numeric identifiers; do not assert that they are the same process without an authorized mapping. A reboot introduces a new observation context; boot-relative start times and identifiers must not be compared across boots without appropriate context.

| Platform context | Process identity awareness | What not to infer |
|---|---|---|
| Linux | PID namespace and thread-group conventions; start information may be available from a process monitor | PID is permanently or globally unique |
| Windows | Process identifier and process object/handle are distinct concepts; ID can be reused after the applicable lifetime | Numeric PID or handle value confers unrestricted access |
| macOS | Native process tools expose identifiers; column availability varies by release | A process row necessarily corresponds to a window |
| Guest/VM/container view | Visible identifiers and resources may differ from those in a host view | Same number in two views proves shared identity |

A handle is an OS-mediated reference to an object, with platform-specific lifetime and rights; it is not required for this lesson's practical work. Robust production identity mechanisms may use appropriate object references, lifecycle events and authenticated scope information rather than relying on a process name or integer alone. Implementing them is deferred.

## 7. PID reuse and the evidence problem

### 7.1 Required worked case — identical PID, different start identity

Assume a single fictional OS environment and boot, an observer with the same identifier view, reliable start timestamps on the same clock, and two snapshots. No real process was inspected to create these rows.

| Observation | Displayed name | PID | Start time | Evidence |
|---|---|---:|---|---|
| A at 10:00:10 | `sample` | 4100 | 10:00:00 | SAMPLE |
| B at 10:05:10 | `other` | 4100 | 10:05:00 | SAMPLE |

Step 1: compare identifier scope. By assumption, it is the same environment and boot.

Step 2: compare PIDs. They are equal. This is insufficient to establish identity.

Step 3: compare start information. The start times differ by five minutes (300 seconds). Under the stipulated reliable observations these are distinct execution instances, even if both names were `sample`. A reused PID can designate a new process after the earlier identifier becomes available for reuse.

Step 4: distinguish elapsed age from CPU time. At the two snapshots, each fictional instance has an elapsed age of ten seconds (10:00:10 minus 10:00:00 and 10:05:10 minus 10:05:00). Neither number gives CPU execution time. Do not concatenate cumulative CPU counters across these instances.

Step 5: reject a comparison claiming that the first process survived for the full five-minute interval. If a monitoring tool cannot provide a reliable start identity, record UNKNOWN instead of asserting continuity. If there is a known mismatch, keep the records separate and reject the cross-instance interval.

### 7.2 Identity is not authority

An observed PID does not grant access to the corresponding process. A matching PID, name and start time improve confidence that an observation refers to the intended instance in a specified context. They do not constitute a security credential or proof of ownership, and they cannot eliminate every race between checking and acting. Timestamps can have coarse resolution, and metadata can be stale. Ownership must be established through an authorized learner-owned sample and its known launch context. This lesson permits read-only inspection and normal closure of the disposable application only.

The following is an evidence reasoning procedure, not a process-control algorithm:

```text
Observation of the intended sample
   |
   +-- scope unknown/different? --> UNKNOWN / do not merge records
   |
   +-- PID changed? -------------> reject same-visible-PID interval;
   |                                if scope changed, identity may be ambiguous
   |
   +-- reliable start differs? --> distinct instance in stated context
   |
   +-- start missing/uncertain? -> UNKNOWN / do not merge counters
   |
   +-- reliable identity matches, ownership and context established?
         | yes --> record consistent observations with limitations
         ` no  --> stop live inspection; use SAMPLE
```

The diagram is conservative and applies to the module's evidence workflow. A name change alone does not establish a new process; an image replacement can retain the PID. A parent change alone does not establish a new process; reparenting is possible. A match of reported identity fields is consistent with continuity under the specified assumptions, not a guarantee on arbitrary platforms.

### 7.3 Guided decision table

All rows are fictional. Compare only within the same scope and boot unless a row explicitly says otherwise. Assume reliable start tokens where present.

| Case | First record | Later record | Evidence decision |
|---|---|---|---|
| D1 | PID 600, start S1, name editor | PID 600, start S2, name editor | Distinct instance; reject interval even with equal names. |
| D2 | PID 610, start S3, name worker | PID 611, start S4, name worker | Distinct instances in the same view; same program name is insufficient. |
| D3 | PID 620, start S5, name worker | PID 620, start S5, name helper | Consistent with same instance in model; name changed; cause unknown. |
| D4 | PID 630, start S6, PPID 500 | PID 630, start S6, PPID 1 | Consistent with same instance; parent change possible; no proof of exact cause. |
| D5 | PID 640, start S7 | PID 640, start UNKNOWN | Identity continuity unknown; reject counter comparison. |
| D6 | Guest X, PID 650, start S8 | Guest Y, PID 650, start S8 | In separate guests, distinct identity scopes; do not merge. |
| D7 | PID 660, start S9, boot B1 | PID 660, start S9, boot B2 | Different boot contexts; do not merge even with equal label. |

Here S1–S9 are fictional tokens representing reliably distinguished start instances, not wall-clock values. The `PPID 1` in D4 is illustrative of a possible reparenting outcome, not a universal reaper rule. The observations in D3 and D4 cannot distinguish all plausible mechanisms. Do not manufacture a cause or assume a security incident from a name or parent change alone.

## 8. Applications, windows, processes and threads

A graphical window is a user-interface object. A process is an OS-managed execution environment. A single process may own several windows, and some processes may have none. An application product (such as a browser) can also use several cooperating processes.

| Scenario (SAMPLE) | Possible organization | Lesson |
|---|---|---|
| Two editor documents | One process with two windows | Two windows do not necessarily mean two PIDs. |
| Two editor launches | Two processes from the same executable | One executable can supply multiple independent execution instances. |
| Browser | Several cooperating processes, multiple threads | A single application name can hide several process roles. |
| Batch worker | One process, no graphical window | Window presence is not necessary for execution. |
| Launcher redirects to existing instance | Existing process opens another document | A launch request is not proof that a new process survives. |

These are possibilities, not statements about the architecture of every product/version. A monitor may aggregate child processes, display application names rather than executable names, or refresh after the event. An application may start an auxiliary process that exits during observation. Use only fields you can interpret reliably; do not infer a complete process tree from a single window or partial monitor view.

### 8.1 Memory use is not executable size

Consider a model where the stored executable is 8 MiB and a tool reports 24 MiB of resident memory for A. Resident set size (RSS) is an indicator of resident mapped memory under a particular accounting convention; it is not simply the executable file length. Depending on the program, resident pages may include code, runtime allocations, libraries and shared mappings. Some portions of a file may not be resident.

If a tool reports 24,576 KiB of RSS under a stated KiB convention, conversion is:

```text
1 MiB = 1,024 KiB
24,576 KiB / 1,024 = 24 MiB
```

If another process using the same executable reports 20 MiB, the numerical sum of the reported values is 44 MiB. This does not prove 44 MiB of unique physical RAM because shared pages may be counted in both reports. Nor does it establish memory overhead relative to the file size, a leak, or poor design. Detailed residency, working-set definitions, memory sharing and pressure are reserved for Module 09 and L15. All numbers here are SAMPLE inputs; the conversion and sum are CALC, not OBS.

## 9. Guided practice: create a paper process map

**Goal:** explain how two process instances relate to one executable and identify three threads without confusing stored files and running objects.

**Materials:** notebook, pencil and calculator if desired. No machine or software installation is needed.

1. Draw a rectangle named `calculator program` in persistent storage. It represents a compatible executable, not an executing CPU context.
2. Draw two separate protected rectangles named process A and process B, and arrows from the executable to each. Label the arrows `authorized launch, simplified`.
3. Assign SAMPLE PIDs 2100 and 2101, within one fictional environment and boot.
4. Draw threads A1 and A2 inside A and B1 inside B. Give A private data `2`, B private data `7`. Draw separate thread execution contexts and label the process-level shared address space.
5. Mark the kernel boundary; show controlled resource requests and CPU scheduling. Do not draw one application's arbitrary access to the other's private data as a permitted path.
6. Count one stored representation, two process instances and three native threads. Explain what remains on storage when A closes normally, assuming B is independent and the executable is not deleted.
7. Compare your drawing with Section 5 after completing it. In your own words, distinguish what is stored, what is mapped, what the scheduler selects, and what identifiers refer to.

**Verification:** count the objects independently from their labels. Confirm that no thread arrow crosses into the other process's private data without an explicitly authorized sharing mechanism. Explain why a process can wait and why two windows do not establish two process identities. Save the diagram or a typed description as your own analytical evidence, not live system data.

## 10. Optional safe process identification activity

### 10.1 Purpose and admission

The live route is optional. Its purpose is to identify a learner-owned disposable process with existing graphical tools and record limited observations. It is not a benchmark, a debugging exercise, a process-control exercise or proof of kernel internals. The fictional route in Section 10.5 provides equally valid analytical practice when a native environment is unavailable or authorization is unclear. Record live tool competency separately as exercised or not exercised.

Use an existing authorized desktop or VM with an existing editor and monitor. Read the safety guidance in the [module README](README.md) and your Stage 0 lab guidance. Confirm all seven preflight conditions before opening any tool:

- You are authorized to use the system and inspect the specific sample.
- You can identify your OS and whether your view is native, guest or otherwise restricted.
- The sample is a new empty, disposable learner-owned application/window with no important unsaved work.
- You know how to close that sample normally through its own interface.
- All monitoring actions are read-only; you will not inspect unrelated rows or alter system settings.
- You understand the limits: one sample at a time, three to five snapshots nominally 3 seconds apart, no more than 30 seconds per run, no more than two runs with cooldown; stop early if uncertain.
- You have a redaction and evidence-storage plan and will not reveal identifiers or private system details unnecessarily.

If any condition fails, use SAMPLE. Do not elevate privileges, install monitoring tools, attach a debugger, inspect command-line arguments, credentials, raw memory, environments or unrelated processes. Do not change priority, CPU affinity, services or security settings. Never use an arbitrary PID to terminate a process. The time and sampling limits are procedural learning rules, not enforced OS quotas. No helper program or command is required for this lesson.

### 10.2 Select only your own sample

Open the existing monitor before starting the sample so you can observe the launch context without needing to inspect many unrelated processes. If the system is busy, overheated, low on memory or restricted by organizational policy, stop and choose SAMPLE instead. Launch only one new disposable empty editor window; use a distinct instance only if the application naturally creates one. If the editor may reuse a process containing important documents, do not treat that process as disposable. Do not close other windows to force a new process. Use SAMPLE if you cannot establish the sample's association safely.

Choose one of these native routes. Interface labels may differ by version, language and policy; do not search for inaccessible fields through privileged tools.

| Environment | Existing read-only tool | Safe action |
|---|---|---|
| Windows | Task Manager | Open via the Start menu or Ctrl+Shift+Esc; select only the identifiable disposable sample. Where available, Details or view columns expose the process name and PID. Start time may not be exposed. Never choose End task or change priority. |
| Linux desktop | Installed System Monitor or KDE System Monitor | View the selected owned sample's process name, PID and any available start/thread fields. Do not use kill, suspend or resource settings. If no existing monitor is available, use SAMPLE. |
| macOS | Activity Monitor | Open the existing utility and locate only the identifiable sample. Read displayed name/PID and any appropriate visible fields; avoid intrusive sample/trace controls. Do not use Stop or Force Quit. |
| Restricted or unsupported environment | Paper fixture | Record `route=SAMPLE`, no actual inspection. |

Do not use every route. No terminal command, system-call programming or advanced process enumeration is required. If a start field is missing, use UNKNOWN rather than assuming the launch time equals the process start time. If you record the time you opened the window, label it as your own observation of the window action, not necessarily process creation time.

### 10.3 Collect evidence

Record the tool name and release if already accessible, platform/version, observation context, sample alias, reported process name (redact if sensitive), privately observed PID, start information when available, and observation timestamps. Take three to five bounded snapshots where safely possible. Do not include full screenshots or process paths. You may redact raw identifiers using stable per-instance aliases that preserve the distinction between sample instances. If actual continuity cannot be established, record that explicitly; do not invent the missing field. Use separate SAMPLE rows for the analytical identity exercise.

| Run/route | Timestamp | OS/view/tool | Alias | Reported name | PID (private or alias) | Start identity | Ownership/context | Evidence label and limitation |
|---|---|---|---|---|---|---|---|---|
| learner fills | | | | | | | | |
| learner fills | | | | | | | | |
| learner fills | | | | | | | | |

**OBS** means your actual dated observation. **SAMPLE** means supplied fictional data. **CALC** is a derived result. **MODEL** states simplifying assumptions. **FACT** is documented behavior with appropriate provenance. **UNKNOWN** means unavailable or uncertain. **DESIGN** identifies an instructional choice. Do not replace UNKNOWN with zero or transform supplied SAMPLE rows into OBS. Keep model and live records separate.

### 10.4 Stop, clean up and interpret

Stop sampling if identity changes or becomes uncertain, the application launches unexpected related processes/windows, resource use becomes unusual, the system is unresponsive or the 30-second observation limit is reached. Close only the disposable window through its own normal Close/Quit interface if this is safe and clearly within your ownership. Close the monitor normally. If the sample does not respond, do not force termination, repeat signals, elevate or reboot; seek authorized assistance and use SAMPLE instead. Never change services or important applications.

A window disappearing does not guarantee the process ended, and a process row disappearing does not independently prove its exit status or cleanup. The monitor may lag, the application may remain resident, or the selected view may change. Record what was actually seen, not a claim about all lifecycle events. If a process still appears, note that limitation rather than trying to remove it. There is no requirement to create or delete a file in this exercise.

### 10.5 Alternative fictional observation (mandatory analytical fallback)

This fixture is an original educational model. All times are on the same fictional Linux-style environment/boot and identifier view. Names, PIDs, PPIDs and TIDs are invented. Reliable start timestamps are assumed for this exercise only. A learner-owned sample is stipulated within the scenario, not established on your actual machine.

| Time | Alias | Name | PID | Start time | PPID | Native thread count | Label |
|---|---|---|---:|---|---:|---:|---|
| 10:00:10 | A | sample | 4100 | 10:00:00 | 4000 | 2 | SAMPLE |
| 10:00:13 | A | sample | 4100 | 10:00:00 | 4000 | 2 | SAMPLE |
| 10:00:16 | A | sample | 4100 | 10:00:00 | 4000 | 2 | SAMPLE |
| 10:05:10 | B | other | 4100 | 10:05:00 | 4050 | 1 | SAMPLE |

The first three rows describe a modeled bounded six-second observation with three snapshots, spaced 3 seconds apart. The fourth is a separate later fictional observation, not permission to extend a live run. A thread-detail snapshot for A at 10:00:13 contains TID 4100 and TID 4101, both belonging to PID 4100 under Linux conventions. The PPID is not authority to inspect or control the parent.

**Tasks:** explain why the first three rows are consistent with one instance; reject the interval from the last A row to B; identify two native threads within A; explain what is not known about simultaneous execution; identify what a missing start time would change; produce two redacted evidence rows and a cleanup note stating no actual process was launched or stopped on the paper route.

**Reference reasoning:** A's start identity and scope remain the same in the stipulated model. B has a different start time despite PID equality. Two TIDs belong to A and do not establish two separate processes. The snapshots do not report CPU execution simultaneity, actual memory use, process output correctness or exit status. With missing start time, continuity may be UNKNOWN. All four rows remain SAMPLE.

## 11. Independent practice — attempt before reading solutions

### Exercise 1 — Classify representations

A colleague has written a text file containing source instructions, built a compatible native binary, and launched it twice. Each launch creates a distinct process with one thread. Classify the source file, binary, process instances and threads. Explain what can persist after both processes end and why the CPU does not execute a filename.

### Exercise 2 — Count objects

One stored executable launches three separate process instances in a single fictional OS view. Process A has 3 native threads, B has 2 and C has 1. Compute the number of representations, process instances and native threads. In a simplified model with two available logical CPU contexts and all threads runnable, state the upper bound on those threads executing at the same instant. Does this predict throughput?

### Exercise 3 — Identity ledger

The following fictional records use the same reliable Linux-style observation scope, same boot and start-token convention unless indicated otherwise.

| Record | PID | Start token | Name | PPID |
|---|---:|---|---|---:|
| E1 | 810 | X1 | worker | 100 |
| E2 | 810 | X1 | worker | 101 |
| E3 | 810 | X2 | worker | 101 |
| E4 | 810 | UNKNOWN | worker | 101 |

Classify E1→E2, E2→E3 and E3→E4 for same-instance evidence. Explain the significance of the parent change, same name and missing start token. Would any of these records authorize you to stop a process?

### Exercise 4 — Windows and application windows

In a hypothetical Windows desktop, an editor shows two windows under one process row. Another launch request opens a third window under that same verified process instance. A separate headless calculation worker has its own process row and two threads. What can you conclude about process count for these two verified rows, window count and minimum known thread count? Why should you not apply Linux's TID-equals-PID leader convention to Windows?

### Exercise 5 — Memory and evidence

A fictional monitor reports one executable size of 6 MiB, RSS of 18,432 KiB for A and RSS of 12,288 KiB for B. Convert RSS for each to MiB and compute the numerical sum. Can this establish unique physical RAM or a memory leak? What evidence label applies to the inputs and derived values?

### Solutions (read only after your attempt)

**Exercise 1:** The source file is a language representation, the binary is a native executable representation, the two running instances are separate process environments, and each thread is an execution stream. The source and binary can remain in persistent storage; ordinary process exit does not automatically erase the files. The CPU executes appropriate mapped machine instructions, not the filename.

**Exercise 2:** One stored representation, three process instances, and 3 + 2 + 1 = 6 threads. The idealized instantaneous upper bound is min(6, 2) = 2 selected threads. It does not predict throughput, execution times or CPU utilization.

**Exercise 3:** E1→E2 is consistent with continuity under the stipulated reliable identity model, with a changed parent; it does not prove how the parent changed. E2→E3 indicates distinct instances (different start token). E3→E4 is UNKNOWN and cannot support combining counters. Name equality is insufficient. No record grants authorization to stop a process.

**Exercise 4:** Two verified process rows describe two process instances in this scenario, one editor and one headless worker. The editor has three windows; the headless worker has none. The worker has two threads, and the existing ordinary editor process has at least one execution thread under the active-process assumptions; minimum known total is three, exact editor thread count is unspecified. Thread ID conventions differ; do not infer equality between Windows process and primary thread identifiers.

**Exercise 5:** 18,432 / 1,024 = 18 MiB; 12,288 / 1,024 = 12 MiB. Sum = 30 MiB of reported RSS values. Shared mappings can be counted more than once, and a single snapshot cannot diagnose a leak. Inputs are SAMPLE; calculations are CALC. Neither is a live observation.

## 12. Engineering trade-offs and downstream relevance

### 12.1 Process boundaries versus thread sharing

Processes provide a useful resource and protection boundary. Separating workers into different processes can reduce some kinds of fault propagation and simplify ownership of private mutable data. It can also require communication between processes, separate runtime state and resource management. Sharing code or data through OS mechanisms can reduce duplicated storage, but synchronization and authorization still matter.

Threads within a process generally share its address space and resources, making some communication convenient. That sharing also introduces coordination requirements and the possibility that an erroneous thread affects other work in the same process. Neither multiple processes nor multiple threads is always faster, cheaper or safer. Performance depends on workload, memory sharing, I/O behavior, runtime and hardware. Choose engineering architecture based on evidence rather than a universal rule.

### 12.2 Application and infrastructure examples

| Discipline | Example of the present concept | Deferred engineering depth |
|---|---|---|
| Software Engineering | Distinguish saved software from runtime instance and diagnose launch failure. | Language tooling, runtime APIs, concurrency implementation |
| Backend and Distributed Systems | Identify a particular worker instance without conflating its executable with service identity. | Worker pools, distributed identity, service discovery |
| Data Engineering | Multiple pipeline jobs may run the same executable using different inputs. | Workflow orchestration, retries, data correctness |
| DevOps, SRE and Platform Engineering | Correlate measurements with an instance's lifetime and environment. | Supervisors, lifecycle telemetry, deployment identities, cgroups |
| Machine Learning and Deep Learning | A training process uses an execution environment and can create several threads or cooperating workers. | Distributed training and accelerator scheduling |
| MLOps and ML Platform Engineering | Separate model artifact version from serving process identity. | Model registries, rollout and replica lifecycle |
| Generative AI and LLM Engineering | A model-serving replica may be a process or several cooperating processes. | Inference engines, batching, memory optimization |
| AI Agent Engineering | Agent tasks and OS-native processes are different layers of abstraction. | Durable agent workflow identity, sandboxing and tool authorization |
| AI Infrastructure and Solution Architecture | Resource isolation and trustworthy observations inform capacity and reliability decisions. | Tenant isolation, fleet monitoring, GPU orchestration and FinOps |

For example, an inference service restart can create a new worker that later receives a previously used PID. Comparing cumulative counters across these two instances without recognizing the boundary can produce an invalid rate or false failure diagnosis. A reliable production monitoring design needs scope-aware instance identity and lifecycle handling. The specific architecture and tooling are outside Stage 0.

## 13. Common mistakes and misconceptions

| Incorrect assumption | Correction |
|---|---|
| A saved program is a process. | The stored representation is distinct from an OS-managed execution instance. |
| An executable must be a native binary. | Scripts and intermediate representations can require an appropriate runtime. |
| Every launch request creates a lasting new PID. | An existing application may handle the request or an auxiliary process may exit quickly. |
| A process must always execute on a CPU. | It can wait; presence is not evidence of continuous CPU activity. |
| Every window is a separate process. | Windows and processes have different roles and mappings. |
| A process name uniquely identifies one instance. | Multiple instances can use the same name; names can also change. |
| A PID is globally and permanently unique. | Scope and lifetime matter; reuse is possible. |
| A matching PID and start time grant permission. | Observation identity and authorization are separate. |
| Changed PPID necessarily means a new child. | Reparenting or visibility differences are possible. |
| A changed program name necessarily means a new PID. | Image replacement and name changes can occur without a new process. |
| Three thread rows mean three processes. | Interpret group membership and tool conventions. |
| Linux leader TID/PID equality applies everywhere. | It is a Linux native-thread convention, not a universal rule. |
| Thread count equals CPU-core count or throughput. | Threads are software execution units; hardware and workload constrain execution. |
| RSS equals executable size or unique physical memory. | Resident memory includes other mapped data and may include shared backing. |
| A missing field means zero. | Record UNKNOWN and avoid unsupported comparisons. |
| Closing a window proves exit code zero. | Window closure alone establishes neither termination nor status. |

## 14. Independent knowledge assessment and mastery gate

Close these notes and answer the following without copying earlier explanations. Draw and calculate where required. Label every fictional input SAMPLE and derived result CALC.

1. Define source code, executable representation, process, PID and TID in your own words. Add the distinction between a program and its execution.
2. Draw one executable launched into two distinct process instances, A with two threads and B with one. Label private address spaces, controlled sharing, kernel and scheduling roles.
3. Explain the loader/runtime, scheduler and CPU responsibilities in a successful authorized launch. Name one reason a launch can fail.
4. A fictional Linux view shows PID 900, start J1, name `worker` at time 0; later the same PID and name appear with start J2. What can you conclude and why?
5. A Linux thread view contains PID 920/TID 920 and PID 920/TID 921. How many process groups and native threads are represented by those rows? Explain the leader convention.
6. Explain why two observations with equal PID and start labels in different guest systems cannot be joined as a single process. What if a start field is unavailable?
7. Explain one way a process can retain its PID while its program image changes, and why a parent change need not establish a new child instance.
8. Explain why three windows in an editor do not establish three PIDs, and give an example of a process without a window.
9. One compatible executable supplies A with three threads and B with two threads. Calculate process and thread counts. If N = 3 available logical contexts, state the idealized instantaneous upper bound on selected executing native threads when all are runnable. Why is this not a throughput estimate?
10. Produce two correctly labeled evidence rows from the safe live route or Section 10.5. Explain your ownership and start-identity reasoning, rejected comparisons, uncertainty, privacy safeguards and cleanup decision. No unsafe operation is required.

### 14.1 Check answers after independent attempt

1. Source is a language representation, executable representation is accepted by the appropriate loader/runtime, process is the OS-managed execution environment, PID identifies a process within scope/lifetime, TID identifies a thread under its applicable convention. Stored instructions differ from execution.
2. One stored representation, two distinct protected process environments, three threads; kernel coordinates permitted access and scheduler selects runnable threads. Shared physical backing does not negate isolation of private data.
3. OS/loader prepares resources and mappings; runtime supplies execution support, scheduler selects work, CPU executes instructions. Format, ISA, ABI, permission or dependency failure are possible examples.
4. Distinct process instances under the stipulated reliable same-scope start information. Numeric PID and name equality cannot override the start mismatch.
5. One Linux thread group and two native threads. Leader TID equals group PID in this convention.
6. Scopes differ; equal labels do not establish one identity. Missing start information means UNKNOWN for this conservative comparison, not zero or proof of sameness.
7. A successful Unix-like exec-family operation can replace the image while retaining the process ID. Reparenting can change the parent relationship without creating a new child.
8. Several windows may be owned by one process; an automated batch worker may be headless. Neither window count nor name establishes process count.
9. Two process instances, 3 + 2 = 5 threads; upper bound min(5, 3) = 3. No timing, utilization or throughput follows from that bound alone.
10. Two valid evidence rows have context, alias, identifier/start field or UNKNOWN, provenance and limitations. Same-instance comparisons must be justified; mismatches and unknowns rejected. Live route must be authorized and read-only, with normal cleanup only; SAMPLE route must not claim any live inspection or cleanup action.

### 14.2 Measurable gate

Use the established 0–2 scale: 0 = incorrect/unable; 1 = partially correct or guided; 2 = independently correct with reproducible explanation/evidence. Do not average away any mandatory criterion. A completed worksheet is not evidence of mastery until independently assessed.

| Gate | Score 2 requires | Evidence | Remediation if below 2 |
|---|---|---|---|
| L05-G1 | Explain all five required terms correctly; distinguish representation, instance and execution unit. | Closed-notes answer Q1 and Q3 | Redraw source → executable/runtime → process → thread → CPU. |
| L05-G2 | Identify two distinct runs from one representation and correctly count threads, with isolation and window distinctions. | Diagram Q2; Q8–9 | Repeat with one program and three differently sized thread groups. |
| L05-G3 | Correctly reject stale PID identity in a fresh sample; distinguish scope, start identity, names and parent changes. | Q4, Q6–7 and fresh ledger | Change PID/start tokens and guest context; explain every decision. |
| L05-G4 | Interpret native PID/TID grouping without treating every row as an independent process; distinguish platform conventions. | Q5 and one fresh thread table | Group rows by process identity; label each thread and convention. |
| L05-G5 | Provide at least two valid evidence rows with provenance, ownership/context, identity limits, unknowns and safe cleanup/route note. | Q10 and notebook entry | Switch to SAMPLE if needed; redo evidence audit without unsupported claims. |

All five gates must be at 2. **Safety and integrity vetoes:** unauthorized access, process control outside the allowed sample, fabricated observations, unsupported identity continuity, or conflating PID with authorization invalidate the relevant evidence regardless of scores. Review Sections 6–10, remediate and attempt a fresh version before claiming mastery. Using the SAMPLE route can establish analytical competency but must not be reported as exercised live tool competency.

### 14.3 Fresh retest construction

If you consulted the key or did not pass, create a fresh fictional instance table using a different PID, two distinct start tokens, two names, one unknown start field, and two different environment labels. Ask a peer if available to assign the ordering without telling you the answers; otherwise derive your decisions from the stated identity assumptions and check each independently against Section 7. Include a new process/thread grouping with two processes and a different thread count. Verify arithmetic from the row counts rather than repeating memorized values. Do not run live experiments to manufacture PID reuse. Log the original error category (concept, identity, assumption, arithmetic, evidence or safety) and the new result.

## 15. Learning records and handoff

In [learning-notes.md](learning-notes.md), create your L05 entry with:

- Prerequisite recall results, your own five definitions and a brief explanation of why process identity matters.
- One labeled process/thread/OS diagram, one count calculation, and the stale-identity decision with explicit scope and assumptions.
- Two evidence rows, route, source/provenance record, uncertainties, safety/cleanup and live competency status.
- One corrected misconception, a process-versus-thread trade-off, a downstream engineering use case and the five gate scores; record a fresh retest if any criterion is below 2.

Keep your source/provenance notes separate from the instructional topic file. Use the supplied module roadmap's source register for the introductory process abstraction, platform-specific identifiers and process creation context; select only appropriate read-only documentation sections. Record what you actually consulted and the platform/version where relevant. Source reading is not authorization to execute commands found in documentation. Do not duplicate the module-level learning tracker or report unperformed work as completed.

**Next lesson:** [06-process-creation-lifecycle-and-exit-status.md](06-process-creation-lifecycle-and-exit-status.md). It explains creation, ready/waiting execution, exit and status collection. L07 develops thread resource sharing; L16 revisits creation versus image replacement. Complete the L05 gate before advancing as a learner. This lesson does not assume those later files have already been developed or mastered.
