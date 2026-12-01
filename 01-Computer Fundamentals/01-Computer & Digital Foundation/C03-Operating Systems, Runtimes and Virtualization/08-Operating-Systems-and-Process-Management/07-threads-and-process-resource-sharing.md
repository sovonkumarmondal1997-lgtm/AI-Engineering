# 07 — Threads and Process Resource Sharing

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/` (Stage 0)  
**Category:** `C03-Operating Systems, Runtimes and Virtualization/`  
**Module:** `08-Operating-Systems-and-Process-Management/`  
**File:** `07-threads-and-process-resource-sharing.md`  
**Lesson:** L07 — Threads, execution contexts and shared process resources  
**Version:** 1.0 — reviewed instructional-design baseline  
**Module outcome:** O02 (with L05–06 and L16); supports O03, O05, O07 and O10.

## 1. Introduction: one workspace, multiple execution streams

Imagine a document editor. One part of the application responds to your keyboard, another prepares a spelling suggestion, and another may wait for storage or network data. These activities need not be implemented by separate processes. An application can organize some of its work into multiple threads within a process. The precise design varies by application: an editor might also use separate processes or runtime-managed asynchronous tasks.

A process provides an OS-managed environment containing resources and an address space. A thread represents an execution stream within that environment. Threads can share the same program code, memory and open resources while maintaining their own execution positions. This makes cooperation convenient but creates a need to coordinate access to shared mutable data.

The operating system (OS) can schedule native threads independently. Therefore, a thread waiting for an I/O operation does not necessarily prevent another thread in its process from running. Conversely, the presence of many threads does not guarantee that they are all running, or that adding threads makes work finish faster.

### 1.1 Learning objectives

After completing this lesson, independently demonstrate that you can:

1. Distinguish a process, a native software thread, a physical CPU core and a logical CPU execution context.
2. Explain which resources normally belong to a process and which execution-state attributes belong to individual threads.
3. Draw two or more threads within one protected process address space, including separate stacks and shared heap.
4. Explain why a per-thread stack or thread-local storage is not a separate process-protection boundary.
5. Classify all eight required resource cards in their applicable POSIX-style model.
6. Calculate a simultaneous-execution upper bound for a specified set of runnable native threads and available logical CPU contexts.
7. Explain why a blocked thread does not necessarily block the entire process and why shared data may need synchronization.
8. Inspect or count a supplied sample thread set, record the timestamp and evidence label, and distinguish observations from assumptions.

### 1.2 Depth contract

| Depth | Required competency |
|---|---|
| M — Master independently | Process/thread distinction; shared versus per-thread resources; address-space isolation; thread-to-CPU relationship; eight-card classification; sample thread count and evidence |
| I — Introductory awareness | Thread-local storage (TLS), runtime-managed tasks and fibers, simultaneous multithreading (SMT), process versus thread design trade-offs |
| D — Defer implementation | Native threading APIs, thread pools, Python runtime and Global Interpreter Lock (GIL), memory ordering, advanced thread scheduling, debugging and production tuning |

This lesson requires no programming, installation, elevated privileges or concurrent-workload creation. Detailed states and context switching belong to L08, scheduling policies to L09, concurrency and parallelism to L10, shared-state failures to L11, IPC to L12 and synchronization primitives to L17. Do not attempt those implementations now.

## 2. Prerequisites and foundational recall

| Earlier material | Required recall |
|---|---|
| Module 04 — CPU Organization and Instruction Execution | CPU registers, program counter (PC), instructions, physical cores, hardware execution contexts and SMT awareness |
| Module 05 — Memory Architecture and Hierarchy | Virtual address-space concept, RAM, memory protection, shared backing, cache and locality |
| [L03 — Kernel, User Space and Privilege Modes](03-kernel-user-space-and-privilege-modes.md) | Address-space protection and privilege boundaries |
| [L05 — Programs, Executables, Processes and Process Identifiers](05-programs-executables-processes-and-process-identifiers.md) | Program versus process, PID/TID, identifier reuse and process versus window |
| [L06 — Process Creation, Lifecycle and Exit Status](06-process-creation-lifecycle-and-exit-status.md) | Creation, runnable work, waiting, exit and identity |

Before proceeding, answer these without notes:

- What information does a program counter represent?
- What is a CPU register, and why does execution state need to be preserved when work pauses?
- Is a process address space identical to a physical RAM chip?
- Can the same stored executable produce two distinct processes?
- Does a process that is waiting necessarily have exited?
- Is a software thread the same thing as a hardware thread?

**Recall check:** The PC identifies an instruction execution position under the architecture's conventions. Registers hold execution state; resuming interrupted work requires preserving the necessary state. Address spaces are mappings, not physical chips. Multiple executions can be distinct processes. Waiting is not termination. A software thread is a managed execution unit, while a hardware thread is an architectural execution context. If any distinction is unclear, revisit the corresponding prerequisite before continuing.

## 3. Fundamental terminology

| Term | Meaning in this lesson |
|---|---|
| Process | OS-managed resource and execution environment with an identity and an address-space arrangement |
| Native thread | OS-recognized execution unit that can be scheduled independently in the model used here |
| Thread identifier (TID) | Identifier for a thread within the relevant platform/API scope; not necessarily permanent |
| Program counter (PC) | Architecture-dependent register/state identifying an instruction execution position; also called instruction pointer (IP) on some architectures |
| Execution context | Information necessary to continue a particular execution stream, including register state and execution position |
| Stack | Memory used for function-call state, temporary values and related execution bookkeeping according to the runtime/ABI |
| Heap | A region or set of regions used for dynamic allocation under the program's memory-management mechanisms |
| Thread-local storage (TLS) | Mechanism through which individual threads have separate instances or slots of thread-associated data |
| File descriptor | In a POSIX-style system, a small integer referring to an open resource through a process's descriptor table |
| Handle | A platform-specific reference to an OS-managed object; Windows commonly uses handles |
| Logical CPU context | A hardware execution context exposed to the OS in this lesson's native-machine model |
| Runnable | Eligible to execute, including currently executing threads when counting the runnable population in the numerical models below |
| Blocked | Unable to proceed until a specified condition or event becomes available |
| Synchronization | Coordination of execution or resource access to maintain required ordering and correctness |

The word *thread* is overloaded: a conversation thread, hardware thread, OS thread and runtime task are not the same entity. Always identify the layer being discussed. A TID shown by an OS tool may also differ from a language-runtime identifier. POSIX `pthread_t` identifiers are process-scoped thread-library identifiers and should not be assumed to equal Linux native numeric TIDs. Identifiers can be reused after their applicable lifetimes; neither a PID nor a TID grants permission to manipulate a target.

## 4. The architecture of a multithreaded process

### 4.1 The process supplies resources; threads supply execution streams

Consider one process P running a program. Its virtual address space contains mappings for program instructions, data, dynamic allocations, libraries, stacks and possibly other regions. OS-maintained metadata identifies the process and describes its permitted resources. In a conventional native-thread model, each thread uses the process's address space and may access its shared memory subject to mappings, permissions and program rules.

A thread is not an independent copy of the entire process. Two threads may execute the same function at different times, or different functions at the same time. They have their own execution positions, register state and call state. The OS maintains scheduling information for the native execution units and can select different runnable threads when resources become available.

The following functional model reproduces the module roadmap's original diagram. File descriptors/handles are OS-managed resources associated with the process, not literal bytes placed inside the user heap. The diagram is not a precise memory-layout or CPU topology diagram.

```text
Process P: one protected address space
  code / heap / shared data / open files or handles
        |                |                |
   Thread T1         Thread T2         Thread T3
   PC registers      PC registers      PC registers
   stack, TLS        stack, TLS        stack, TLS
        \         OS scheduling         /
         CPU logical context 0 | context 1
```

Read the diagram from top to bottom:

1. P supplies a shared process context for T1, T2 and T3.
2. Each thread has an independent execution position and associated execution state.
3. The OS chooses eligible native threads for available logical CPU contexts.
4. There are three threads but only two available contexts in this model. All three cannot execute CPU instructions simultaneously in this simplified model.
5. The association changes over time; the diagram does not bind T1 permanently to context 0 or T3 permanently to context 1.

### 4.2 One address space, separate stacks

A stack is a useful example of logical ownership rather than hardware isolation. When a thread calls a function, its execution needs to preserve information required to resume the caller. Different threads can be at different stages of different function calls, so each thread normally has its own stack and stack pointer. Some execution data may instead remain in registers or other storage, depending on compiler, architecture and ABI.

```text
          Process P — conceptual user virtual address space
 +-----------------------------------------------------------+
 | Shared program code and mapped libraries                  |
 | Shared global data                                        |
 | Shared heap: [buffer B] [counter C]                       |
 |                                                           |
 | Thread T1 stack: call state A     Thread T2 stack: state B |
 | Thread T1 TLS slot                Thread T2 TLS slot       |
 +-----------------------------------------------------------+
      T1: PC, registers, stack pointer   T2: PC, registers, stack pointer
                     \                     /
                  OS-managed execution contexts
```

The two stacks are distinct regions in this illustrative process address space. They are not separate processes. If a valid reference to a stack object is passed to another thread, that thread may be able to access it under the same memory mappings and the applicable language/runtime rules. Whether that access is valid also depends on the object's lifetime and synchronization requirements. Do not experiment with reading another thread's stack: this is a conceptual explanation, not a memory-inspection exercise.

Thread-specific execution state is not all stored in the same place. Active registers are used by the CPU while a thread executes; saved context and scheduling state may be maintained by the OS. A thread may also have a kernel stack in a protected OS domain, distinct from its user stack. The diagram above intentionally shows only the user-space memory organization and an abstract execution context.

### 4.3 Thread-local storage (TLS)

Suppose T1 and T2 execute the same logging function. Both may use one shared logging configuration, while each keeps an independent thread-associated request label.

| Data item (MODEL) | T1 | T2 | Interpretation |
|---|---|---|---|
| Shared configuration | format A | format A | Both refer to the same shared configuration object in this example |
| Thread-local request label | Request 11 | Request 12 | Separate per-thread values, even when accessed using the same TLS key |

TLS reduces the need to share some mutable state. It does not make the entire thread private: a TLS value can contain a reference to a shared object, and implementation-dependent access to memory is not ruled out merely by calling it thread-local. TLS is not a security sandbox, and in a runtime that multiplexes tasks, native-thread-local state need not identify the current logical request. Request-context propagation and runtime task-local mechanisms are later topics.

## 5. Shared resources versus per-thread execution state

### 5.1 Eight mandatory resource cards

Use a typical native POSIX-thread process as the context for this table. These classifications describe ownership and access arrangements, not a claim that all kernel implementations or programming-language runtimes are identical.

| Card | Resource | Classification | Why |
|---|---|---|---|
| C1 | Program counter (PC) | Per-thread execution state | Different threads can be at different instructions. |
| C2 | CPU register state | Per-thread execution state | Each execution stream must be able to resume with its required state. |
| C3 | User stack | Logically per-thread | Independent function-call state; located in the process's shared address space. |
| C4 | Program code | Shared process mapping | Threads can execute the same mapped instructions; they need not have the same PC. |
| C5 | Heap | Shared process memory | Allocated objects can be accessible to threads with valid references; individual allocations may be used exclusively by one thread. |
| C6 | Open file descriptor table | Shared process resource (POSIX threads) | Threads normally access the same set of descriptors; actions on shared descriptors can affect others. |
| C7 | Signal mask | Per-thread attribute (POSIX) | The thread has its own set of blocked signals; signal dispositions are a separate process-wide attribute. |
| C8 | Thread-local storage | Logically per-thread data | Thread-associated values or slots can differ; not a separate protected address space. |

**Four common ambiguities:**

- “Shared code” does not mean one shared PC. Each thread can execute the same instructions at a different position.
- “Per-thread stack” does not mean the OS creates a separate protected process address space for each stack.
- “Shared heap” does not mean all objects are simultaneously accessed by every thread. Application ownership and valid references still matter.
- “Shared descriptor table” does not mean every underlying file or device is always safe to access concurrently. File positions, protocol state and application invariants may require coordination.

### 5.2 Additional attributes — introductory awareness

| Attribute | Typical native-thread interpretation | Qualification |
|---|---|---|
| PID | Process-wide | Numeric scope depends on platform and namespace. |
| TID | Thread-associated | OS-native TID and POSIX library identifier can differ. |
| Virtual address space | Process-wide | Separate mappings and protection boundaries between processes; deliberate IPC sharing is possible. |
| Scheduling state | Thread-associated | A process summary may not describe every thread's state. |
| Signal disposition | Process-wide in POSIX | Distinguish disposition (how a signal is handled) from mask (which signals are blocked for a thread). |
| Open handles | Many are process-associated in Windows | Not an assertion that all objects, permissions or security contexts are shared identically. |
| Security context | Depends on platform and mechanism | For example, a Windows thread can have an impersonation context. Do not infer authority from process membership alone. |

A platform may provide specialized runtime or kernel objects that change these conventions. Learn the common model first, identify the actual platform in an engineering investigation, and avoid making universal claims from a single monitoring tool.

### 5.3 Two separate processes

```text
  +------------------ Process P ------------------+
  | Shared code, heap and resource references P   |
  |   T1: PC/regs/stack/TLS   T2: PC/regs/stack/TLS |
  +-----------------------------------------------+
                 OS-enforced address-space boundary
  +------------------ Process Q ------------------+
  | Shared code, heap and resource references Q   |
  |   U1: PC/regs/stack/TLS   U2: PC/regs/stack/TLS |
  +-----------------------------------------------+
```

Within P, T1 and T2 can cooperate using P's shared heap. Within Q, U1 and U2 can cooperate using Q's heap. P's counter and Q's counter are not automatically the same object merely because the programs use identical variable names or originated from the same executable. Separate process address spaces do not forbid controlled interprocess sharing; the OS may arrange shared mappings or other IPC mechanisms. This diagram assumes no explicitly shared region between P and Q. Physical backing can sometimes be shared for read-only code or other permitted mappings without merging the processes' identities.

## 6. From native software threads to hardware execution

### 6.1 Keep the layers separate

| Layer | Entity | Responsibility |
|---|---|---|
| Application | Work item or task | Describes a unit of application work, such as handling a request |
| Language/runtime | Coroutine, fiber or managed task (where supported) | May arrange multiple logical activities on one or more OS threads |
| OS | Native thread/task | Scheduling unit in the model; owns execution state |
| Hardware | Logical CPU context | Executes a scheduled native thread's instructions during a selected interval |
| Hardware | Physical core | Provides actual instruction execution resources; may support multiple logical contexts with SMT |

A native thread is an OS object, not a core. It may run on different eligible logical CPUs at different times as the scheduler makes decisions. Affinity, permissions, virtual-machine allocation, CPU availability and policy can constrain choices. A logical context can execute different threads in different intervals. At this depth, assume no changes to these settings.

A runtime-managed task may be paused and resumed by the runtime rather than directly selected by the OS. For instance, a runtime may organize ten logical tasks over two native threads; the OS sees the native threads, not necessarily ten independently schedulable OS objects. A fiber is one example of application-scheduled execution on a native thread. Coroutines and fibers differ by runtime and programming model; they are not universally equivalent. Do not use task counts to infer native-thread counts without knowing the implementation.

```text
          application tasks A, B, C, D, E
                         |
                 runtime scheduling (if used)
                         |
              native T1      native T2
                         |
                      OS scheduling
                         |
           logical CPU 0      logical CPU 1
```

This model does not specify which task runs on which thread. Runtime scheduling, blocking behavior and worker-pool implementation are deferred.

### 6.2 Physical cores versus SMT contexts

A physical core contains hardware for executing instructions. Some cores expose more than one hardware execution context through simultaneous multithreading (SMT). Two SMT contexts on one core can share execution units and cache resources. This differs from two independent physical cores, even if the OS sees two logical CPUs in both cases.

| MODEL topology | Physical cores | Exposed logical CPU contexts | Interpretation |
|---|---:|---:|---|
| A: no SMT, one context per core | 2 | 2 | Two cores, two logical contexts |
| B: SMT, two contexts per core | 1 | 2 | One core, two logical contexts sharing resources |
| C: SMT, two contexts per core | 4 | 8 | Four cores, eight logical contexts |

These are declared examples, not a universal hardware rule. Actual hardware may expose different counts or disable SMT. The count of logical contexts gives a useful bound on simultaneously scheduled native execution units in the simplified model; it does not establish equal speed or twice the throughput when the count doubles. In a guest environment a visible logical CPU may be virtual rather than dedicated physical execution capacity. Distinguish guest-visible capacity from physical host resources, and do not infer host topology from a guest's count alone.

## 7. Worked examples and computational reasoning

### 7.1 Upper bound on simultaneous execution

Define the following counts for a fixed instant under a simplified model:

- `N` = number of available logical execution contexts that the selected native threads can use (contexts).
- `R` = number of eligible runnable native threads, counting those currently executing (threads).
- `E` = number of those threads actually executing at that instant (threads).
- `B` = number of those runnable threads not currently executing (threads). This is a ready-but-not-executing count, not a count of event-blocked threads.

Assumptions: one selected native thread per logical context at the instant, each thread can execute on only one context at once, fixed eligible capacity, and no additional constraints in the illustrative fully occupied examples. Other workloads or affinity constraints can reduce actual execution below the upper bound. We count execution streams, not individual instructions issued in a CPU pipeline.

```text
E_max = min(R, N)
0 <= E <= E_max
B = R - E
B_min = R - E_max = max(0, R - N)
```

`min` chooses the smaller input; `max` chooses the larger. All quantities are counts. This formula does not specify which thread runs, its time slice, latency, or work completion rate.

**Roadmap worked case (MODEL):** process P has T1, T2, T3; process Q has U1, U2. Two logical contexts are available. Initially all five threads are runnable.

1. Total native threads = 3 + 2 = 5.
2. Runnable count R = 5.
3. Capacity N = 2.
4. E_max = min(5, 2) = 2.
5. At least 5 − 2 = 3 runnable threads are not executing at a given instant.

Now suppose P's T1 waits for data, while the other four remain runnable. The total number of live threads is still five, but R = 4. E_max = min(4, 2) = 2; at least two runnable threads are not executing, plus T1 is blocked. T2 and U1 may execute while T1 waits, so neither P nor Q must stop entirely. This is one possible dispatch decision, not a prediction of an actual OS scheduler.

| Situation (MODEL) | Total live threads | Runnable R | Contexts N | Maximum E | Minimum runnable not executing |
|---|---:|---:|---:|---:|---:|
| All runnable | 5 | 5 | 2 | 2 | 3 |
| T1 blocked | 5 | 4 | 2 | 2 | 2 |
| Four blocked | 5 | 1 | 2 | 1 | 0 |
| All blocked | 5 | 0 | 2 | 0 | 0 |

Check: the runnable threads partition into executing and ready-but-not-executing threads at each modeled instant. Blocked threads are not counted in R. The scheduler may choose fewer than E_max under constraints; the table gives bounds, not measurements.

### 7.2 One possible execution sequence

The following timeline uses three artificial 1 ms intervals, two logical contexts and five persistent native threads. It is a selected demonstration, not a specified scheduling algorithm. A time interval `[a,b)` includes its start and excludes its end. T1 waits throughout `[1,2)`; data becomes available at t=2 ms. Other threads remain eligible; no exit or setup overhead is modeled.

```text
Time (ms)       0          1          2          3
               |----------|----------|----------|
Logical CPU 0 | P:T1     | P:T2     | Q:U2     |
Logical CPU 1 | Q:U1     | Q:U1     | P:T1     |
P:T1 state     running     waiting    running
```

At `[0,1)`, P:T1 and Q:U1 execute. At `[1,2)`, P:T1 is blocked, but P:T2 executes. At t=2 an event makes T1 eligible again; it is selected on context 1 for `[2,3)`. It previously executed on context 0. T3 remains runnable but unselected in these illustrative intervals. No conclusion about long-term fairness follows from this short model.

The interval ledger is:

| Thread | Selected intervals | Modeled CPU execution time |
|---|---|---:|
| P:T1 | [0,1), [2,3) | 2 ms |
| P:T2 | [1,2) | 1 ms |
| P:T3 | none | 0 ms |
| Q:U1 | [0,1), [1,2) | 2 ms |
| Q:U2 | [2,3) | 1 ms |
| Total | six occupied context-intervals | 6 ms |

Independent conservation check: two contexts × three milliseconds = six context-ms of capacity. The selected threads sum to 2 + 1 + 0 + 2 + 1 = 6 CPU-ms. No thread appears on both contexts in the same interval. The wall-clock interval is 3 ms, not 6 ms. These are modeled values, not observed CPU counters. Full CPU-utilization normalization and scheduling metrics are covered in L15 and L08–09 respectively.

### 7.3 Why sharing creates a correctness requirement

P's T1 and T2 both refer to a shared counter C, initially 4. In a simplified sequential reasoning model, each increments it once. If the updates occur one after the other, the result is 6. If both read 4 before either writes a replacement value, both may compute 5 and store 5; the intended result is not obtained. This is an educational interleaving, not a claim about every language-level memory model or a request to execute unsafe concurrent code.

| Step (MODEL) | T1 | T2 | Shared C |
|---|---|---|---:|
| 1 | reads 4 | — | 4 |
| 2 | — | reads 4 | 4 |
| 3 | computes and stores 5 | — | 5 |
| 4 | — | computes and stores 5 | 5 |

The intended two increments yield 4 + 1 + 1 = 6; the illustrated final value is 5. The difference is one lost increment. The problem is not that P has too few cores: even interleaving on one core can create ordering failures. Appropriate synchronization or a different ownership design can protect the required update. Detailed race-condition and synchronization rules are deferred to L11 and L17; do not implement a live race.

Q has a different private counter under the no-shared-mapping assumption. Q does not automatically modify P's counter, but deliberate shared resources and external systems may still require coordination across processes.

### 7.4 Why thread counts do not establish memory consumption

Assume a fictional process-level monitor reports resident set size (RSS) of 32 MiB for process P, which has three native threads. RSS is a process memory-accounting indicator for currently resident mappings; detailed semantics and limitations are deferred to the memory-management module. It is **not** a per-thread allocation. Multiplying 32 MiB × 3 gives 96 MiB arithmetically, but that is not a justified estimate of P's actual memory footprint. Threads share the address-space mappings, and per-thread stacks and OS metadata add costs that are not obtained by duplicating process RSS. Even across separate processes, shared physical backing complicates unique-memory accounting.

Record the process-level RSS as 32 MiB in the sample and the native count as 3. Do not infer individual stack resident sizes, total unique physical memory, or a memory leak from those two values. A larger stack reservation is not necessarily equivalent to resident or committed memory. Preserve the actual metric label and unit rather than relabeling a tool's working-set or memory column as RSS without verification.

## 8. Guided paper-based practice

### 8.1 Draw a two-thread process

**Tools:** paper, pencil or a plain Markdown editor. No additional software is required.

1. Draw a box labeled `P: protected process address space`.
2. Inside it draw one region for shared code, one for a heap object and two regions for thread stacks.
3. Draw T1 and T2 with independent PC/register state and TLS slots. Attach their stacks to the corresponding execution streams.
4. Mark the OS-managed descriptor table or handles as associated resources, not heap objects.
5. Draw two logical CPU contexts outside the address-space box and connect the native threads through an OS scheduler label.
6. Draw a second process Q with its own shared heap and two threads. Mark the process boundary and absence of deliberate IPC sharing.
7. Explain one way T1 could wait while T2 continues. State the reason that Q cannot automatically access P's private counter.

**Verification:** point to each of the eight cards in §5.1. Confirm that the diagram includes both independent execution state and common resource access. The arrows should indicate associations or possible scheduling, not permanent CPU bindings. Check whether your diagram could falsely suggest that stack isolation is the same as process isolation; correct it if necessary.

### 8.2 Sort the eight resource cards

Copy only the names C1–C8 from §5.1 onto cards or paper. Sort them into `shared process`, `per-thread execution state or attribute` and `needs qualification`. For stack and TLS, write the qualification about logical ownership and shared address-space access; for signal mask and file descriptors identify the POSIX context. Close the lesson and explain why each belongs to its category. Verify the eight results only after completing your own explanation. All eight classifications are mandatory at the final gate.

### 8.3 Dispatch tokens

Use five paper tokens labeled P:T1, P:T2, P:T3, Q:U1, Q:U2 and two empty boxes representing contexts. Place at most one token in each context and move the others to a ready area. Move P:T1 to an event-wait area. Choose different ready tokens for the next interval. Return T1 to ready after a fictional event. Explain how a different logical context could be selected on resumption. This is a demonstration of eligibility, not a real scheduling experiment.

Check independently that each token occurs exactly once across the executing, ready or waiting areas at each step. Never change actual system affinity, priority or thread settings to reproduce the model.

## 9. Thread count observation and evidence

### 9.1 Choose an authorized route

The paper route is sufficient for all analytical gates. Live observation is optional and recorded separately as exercised or not exercised. Review the module [README.md](README.md) safety contract and the Stage 0 safe lab guidance before any live action. No code writing, thread creation loop, profiler, debugger, system-wide inspection or elevated access is required.

Mandatory preflight for live observation:

1. You are authorized to use the device and inspect the sample, and it is not a production or restricted workload.
2. Identify the current OS, native/guest environment and existing monitoring tool.
3. Select only a disposable learner-owned sample application or the exact previously authorized bounded module helper; no important unsaved data.
4. Know how to identify the same execution and close it normally; do not control any process based on PID alone.
5. Confirm that the action is limited to read-only observation and normal closure of the owned sample. No additional software or administrator rights.
6. Respect three to five snapshots nominally 3 s apart, no more than 30 s per observation run and no more than two live runs per activity, with cool-down between them. These are procedural limits, not enforced hardware quotas.
7. Plan evidence redaction. Do not collect unrelated process information, paths, arguments, credentials or raw memory.

If authorization, identity, tool availability or cleanup is uncertain, skip live observation and use the sample. Stop immediately if the sample unexpectedly changes identity, the system becomes unresponsive, unusual resource use persists, unrelated windows appear, or the observation limit is reached. Close the owned sample normally if safe; never force quit, terminate an unknown PID, repeat signals, elevate, modify services, or reboot a critical system to satisfy the exercise. Seek authorized support if needed. Record the limitation rather than inventing data.

### 9.2 Route A — supplied thread fixture (SAMPLE)

The following subset is preserved from the roadmap's guided fixture G. It is a fictional Linux-style sample. P is alias `G-worker`, PID 4100, start identity G0, PPID 4000; N = 4 available logical contexts under the original stated model. The rows below show the native thread count at three observation times. No live inspection is implied.

| t (s) | PID | Start identity | PPID | Native threads | Leader state |
|---:|---:|---|---:|---:|---|
| 0 | 4100 | G0 | 4000 | 3 | S |
| 3 | 4100 | G0 | 4000 | 3 | R |
| 6 | 4100 | G0 | 4000 | 3 | S |

At t=3, the original fixture supplies a separate thread snapshot:

| Process PID | Native TID | State (Linux-style snapshot) |
|---:|---:|---|
| 4100 | 4100 | R |
| 4100 | 4101 | S |
| 4100 | 4102 | R |

`R` means running or runnable in this tool context; `S` means interruptible sleep. The first row is the thread-group leader in this sample. One row per TID gives three observed-in-fixture native threads, matching the process count at the same supplied time. The native count is 3, 3, 3 over the three snapshots, so differences are 0 and 0. No change was reported at these times; threads could still have changed between snapshots. Two R rows do not prove both were simultaneously executing. A leader's state is not the state of every thread in the process. Detailed interpretation of these states belongs to L08 and L15.

The source fixture's initial cumulative CPU counter is inconsistent with the stated launch timestamp and four-context lifetime bound, as noted in L06. This lesson uses only its supplied thread identities, counts and state labels, not its cumulative CPU times or any lifetime-rate calculation. The original data is not changed; using the thread subset does not resolve or validate that earlier counter discrepancy.

### 9.3 Route B — optional native graphical observation

Choose **one** native environment. The name and placement of controls depend on version, localization and permissions. The tools may show only aggregate thread counts rather than individual TIDs. No attempt to reveal hidden fields by elevating is allowed.

| Environment | Existing tool | Permitted observation |
|---|---|---|
| Windows 10/11 family | Task Manager | Select the known sample under Processes/Details; where available, view PID and Threads column. View selection only. |
| Linux distribution | Existing System Monitor or KDE System Monitor | Select the known owned sample; record available PID and thread-count field without changing process settings. |
| macOS | Activity Monitor | Select the known sample in CPU view; record available PID/Threads labels if present. No Stop/Force Quit or intrusive sampling. |

Procedure:

1. Identify the sample and privately verify that it is the intended owned execution. A new window does not always create a new process. If ambiguous, use SAMPLE. For the preapproved bounded helper, the exact identity and launch output are required; do not create a new helper or change its code for this lesson.
2. Record the date, environment, OS/tool version if available, process alias, start identity or other reliable evidence of the same execution. Do not publish raw identifiers unnecessarily.
3. Read only the selected row. Write the tool's exact thread-count label and count; if individual IDs are unavailable, record `UNKNOWN`, not zero. Do not guess which thread owns a given window or function.
4. Obtain three to five permitted snapshots nominally 3 s apart, recording actual time labels. If the selected sample exits, stop the run; do not relaunch repeatedly to force the expected count.
5. Compare counts only for a verified same process identity and comparable field. A different count may reflect real lifecycle changes or observation/refresh differences; do not diagnose a failure from count alone. If identity changes, reject comparisons and stop.
6. Close the learner-owned disposable sample normally or allow the preapproved foreground helper to exit automatically. Close the monitor normally. Document actual cleanup and limitations; a disappearing row does not by itself prove clean termination or result durability.

Do not run a new thread-creation script merely to make a monitor show two threads. Real applications may create multiple runtime or native helper threads. The module's preapproved helper explicitly creates one Python worker in addition to the main thread, but registered Python threads need not equal OS-native threads. Use the actual observed metric, not an assumed count of two. Details of Python runtime behavior are deferred.

### 9.4 Optional Linux read-only thread rows

Only if you already understand the module's approved single-command procedure, have an existing procps-ng `ps` implementation on Linux, and can independently verify the exact current PID of the authorized sample. This is not a portable macOS or Windows command, and no installation is required. Replace the example number with your verified own sample PID; the example is **not** a PID to inspect. If unfamiliar with the terminal, use the graphical or paper route.

```bash
ps -p 1234 -o pid,ppid,stat,nlwp,time,rss,comm
ps -L -p 1234 -o pid,lwp,stat,time,comm
```

`-p` selects only the given PID; `-L` requests thread display; `-o` selects specific columns. `pid` identifies the process, `ppid` its parent as observed, `stat` reports a state code with possible flags, `nlwp` is the native thread count, `lwp` is the native thread ID, `time` is CPU time as formatted by the tool, `rss` is the resident size in KiB under procps conventions, and `comm` is the command name without full arguments. The commands are read-only selected snapshots, not continuous tracing. Do not use additional options to gather unrelated processes or full arguments. Avoid these commands if `comm` would disclose sensitive names; redact before sharing. A missing row is an uncertainty or possible exit, not an instruction to signal anything. If the commands produce different counts or states, consider their different sampling instants; do not manufacture a match. Do not sum RSS across thread rows or treat CPU time with coarse resolution as a high-resolution metric. Stop as specified above.

### 9.5 Evidence template and check

| Evidence ID / label | Timestamp | OS / tool / environment | Process alias / verified same identity? | Exact thread field / count | TID list (aliases or UNKNOWN) | Limitation / cleanup |
|---|---|---|---|---|---|---|
| Fill / OBS or SAMPLE | Fill | Fill | Fill | Fill | Fill | Fill |
| Fill / OBS or SAMPLE | Fill | Fill | Fill | Fill | Fill | Fill |
| Fill / OBS or SAMPLE | Fill | Fill | Fill | Fill | Fill | Fill |

Record a separate calculation of the change `later count − earlier count` as CALC, with raw row IDs. A count difference of −1 establishes a lower reported count, not which thread terminated or why. Use FACT for documented behavior with source/version in the separate learning record, MODEL for declared assumptions, SAMPLE for supplied fictional input, CALC for derived quantities, OBS for actual dated observations, UNKNOWN for inaccessible or unverified fields, and DESIGN for learning decisions. Do not label SAMPLE data as OBS. Keep actual and sample records separate and identify `live tool competency: exercised/not exercised` honestly.

**Evidence verification:** compare the aggregate count to the distinct TIDs only when the observations refer to the same process identity and comparable time. If not, explicitly record why the comparison cannot establish equality. A sample count can satisfy the analytical gate; live competency remains separate.

## 10. Independent practice — attempt before reading the solutions

### Exercise A — resources and protection

Draw a process with two native threads, a shared counter and two stacks. Draw a second process with two threads and its own counter. Classify C1–C8 independently. A colleague says, “Because T1 has its own stack, T2 can never access data located there.” Explain the error without proposing a live access test.

### Exercise B — capacity and waiting

In a MODEL, A has four native threads, B has three, and all seven are initially runnable. Three logical execution contexts are available. Determine the maximum simultaneous count and minimum runnable-but-not-executing count. Then two of A's threads become blocked; recalculate, distinguishing blocked threads from those waiting for CPU selection.

### Exercise C — a time ledger

Two logical contexts are available for 4 ms. All entries below are native threads. Assume each interval is 2 ms long; no overhead, hidden work or additional contexts.

| Interval (ms) | Context 0 | Context 1 |
|---|---|---|
| [0,2) | A:T1 | B:U1 |
| [2,4) | A:T2 | A:T1 |

Find each thread's CPU execution time, A's total, B's total and the wall time. Check the total against context capacity. Did A:T1 remain permanently assigned to a single context? Can throughput in requests per second be derived without completed-work data?

### Exercise D — fresh observation fixture (SAMPLE)

A fictional selected process J has a verified unchanged start identity J0 and is in one unchanged platform/tool scope. The aggregate count at t=0 is 4; at t=3 it is 5; at t=6 it is 3. A simultaneous supplied thread list at t=3 is T21, T22, T23, T24, T25. At t=6 the TID list is unavailable. Compute changes, verify the t=3 count and describe what cannot be inferred. A second row at t=9 has the same PID but start identity J1. Is it valid to extend J0's interval to t=9?

### Exercise E — design reasoning

A local application must display a responsive UI while waiting for a small file read. A second scenario executes untrusted plugins that should not automatically access the application's private memory. Compare multithreading with process separation for these situations. Include one potential benefit and one cost for each, and explain why neither pattern alone guarantees security or performance. No implementation or real workload is required.

### Worked solutions

**A:** C1 PC, C2 registers, C3 stack, C7 POSIX signal mask and C8 TLS are per-thread state/attributes or logically per-thread storage; C4 code, C5 heap and C6 POSIX descriptor table are shared. Stacks and TLS do not create separate process address spaces. The second process has its own private counter under the no-IPC-sharing assumption. If an object is validly referenced within one process, access is possible under relevant memory and language rules; do not test arbitrary memory access.

**B:** Initially R=7, N=3, maximum E=3, minimum ready-but-not-executing=4. Later R=5, N=3, maximum E=3, minimum ready-but-not-executing=2; additionally two live threads are event-blocked. Total live count stays 7. With maximum occupancy in the second case, 3 executing + 2 ready + 2 blocked = 7. Actual E may be lower than the bound.

**C:** A:T1 executes 2+2=4 ms; A:T2 executes 2 ms; B:U1 executes 2 ms. A total = 6 CPU-ms; B total = 2 CPU-ms; combined = 8 CPU-ms. Capacity = 2 × 4 = 8 context-ms; wall time = 4 ms. T1 is on context 0 first, context 1 later, so no permanent assignment in this model. No requests-per-second calculation is justified without a completed-request count and an applicable interval.

**D:** Changes are 5−4=+1 and 3−5=−2; net 3−4=−1. Five distinct listed TIDs match the supplied count at t=3. No TID list at t=6 means UNKNOWN, not an empty thread set. Cannot infer which exact threads started or ended, what they were doing, or why count changed. J1 indicates different execution identity under the fixture's assumptions; reject the continuation comparison rather than joining counters from different executions.

**E:** Multiple threads or asynchronous tasks can let UI activity progress while other work waits, subject to shared-state design and runtime behavior. Process separation is generally the stronger address-space boundary for an untrusted component, but permissions, IPC validation, sandboxing and external resources still matter. Threads can share memory with low coordination overhead for some operations but introduce synchronization and failure-propagation risks. Separate processes may incur initialization, IPC, serialization and memory costs, yet support clearer isolation and failure containment. Neither design guarantees a responsive UI, correctness or security without further design and evidence.

## 11. Engineering trade-offs and downstream relevance

### 11.1 Threads versus processes

| Dimension | Multiple native threads in one process | Multiple processes |
|---|---|---|
| Memory relationship | Common address space, logically distinct execution stacks | Separate address spaces by default, explicit sharing possible |
| Data exchange | Can use shared data directly under program rules | IPC or another explicit communication mechanism often needed |
| Coordination | Shared mutable state needs careful synchronization | Distributed or shared external state still needs coordination |
| Failure containment | A serious memory error or process crash may affect other threads | Separate process failure may be better contained; shared dependencies remain risks |
| Resource costs | Thread stack, scheduling state and shared-resource contention | Process address-space metadata, initialization, IPC and potentially duplicated state |
| Responsiveness | Can overlap waiting work with other activities | Can isolate slow work from another process, subject to resource availability |
| Security | Not an independent address-space boundary between threads | Stronger default memory-isolation boundary, not a complete security solution |

Do not treat this table as a universal performance ranking. Some processes share read-only code or memory-backed data; thread-heavy programs may contend on memory, locks or CPU resources. Additional threads can increase scheduling overhead and resource usage, while blocked threads may consume little CPU time but still retain memory and other resources. A thread count does not reveal how much useful work has completed. Choose the design only after identifying the workload, isolation requirements, correctness invariants, and measurement goals.

### 11.2 Where this knowledge is used

| Discipline | Foundational connection | Deferred engineering depth |
|---|---|---|
| Software Engineering | Shared application state and execution ownership | Native threading, async programming, thread pools and testing |
| Data Engineering | Data-loading workers, shared buffers and independent pipeline work | Parallel processing libraries, bounded concurrency, scheduling and backpressure |
| Backend & Distributed Systems | Request execution, worker isolation and blocking I/O | Concurrency models, worker sizing, IPC and distributed coordination |
| DevOps, SRE & Platform Engineering | Interpret thread counts without equating them to CPU utilization | Capacity planning, profiling, isolation, resource controls and incident diagnosis |
| ML & Deep Learning Engineering | CPU preparation of data and model execution coordination | Data-loader implementation, framework runtime behavior, parallel training |
| MLOps & AI Infrastructure | Worker processes/threads serving training and inference jobs | Scheduling, quotas, hardware-aware optimization and reliability |
| Generative AI & LLM Engineering | Concurrent requests, token streaming and shared service state | Inference scheduling, batching, resource and latency/cost evaluation |
| Agentic AI Engineering | Many agent tasks may share backend workers; task count is not native-thread count | Task orchestration, isolation, bounded execution and workflow recovery |
| AI Solution Architecture | Decide when component isolation matters more than local communication convenience | Quality-attribute analysis, threat modeling, scalability and evidence-based trade-offs |

An AI inference service may contain multiple worker processes, native threads, runtime tasks, and accelerator workloads. These operate at different layers; GPU execution does not convert every CPU software thread into a GPU execution unit. GPU internals remain in their later module, and programming runtimes are not prerequisites to this lesson. At Stage 0 you should be able to read such an architecture diagram and identify the resource and execution boundaries, not tune production worker counts.

## 12. Common mistakes and misconceptions

| Misconception | Correct interpretation |
|---|---|
| A thread is a miniature independent process. | A native thread has its own execution state but typically shares its process address space/resources. |
| A thread has its own RAM chip or private protected address space. | Its stack is a separate logical region within process mappings; it does not imply process isolation. |
| All threads use the same PC because code is shared. | Each execution stream has its own instruction position and register state. |
| Three threads require three physical cores. | Native threads can be scheduled over fewer logical contexts; some may be ready or blocked. |
| Four SMT contexts are always equivalent to four independent cores. | SMT contexts may share execution resources. |
| A native thread is permanently assigned to one core. | It may migrate among eligible contexts unless constrained. |
| A blocked thread means the process has stopped. | Other eligible threads may continue; a process summary is not a full state view. |
| Two R rows prove simultaneous execution. | In Linux-style snapshots R includes runnable as well as running. |
| Native TID and language-runtime thread ID are always equal. | Identifier definitions, scope and reuse rules vary. |
| A signal mask is the same as signal disposition. | In the POSIX model, mask is per-thread; disposition is process-wide. |
| A shared heap guarantees safe simultaneous updates. | Correct synchronization or ownership is necessary for relevant shared mutable data. |
| TLS is a security boundary. | TLS provides thread-associated data, not independent memory protection. |
| Thread count equals CPU utilization or throughput. | Count, CPU time, and completed work per unit time are different metrics. |
| Process RSS should be multiplied by the thread count. | Process-level resident memory already accounts for process mappings; per-thread cost cannot be derived this way. |
| An absent thread field means zero threads. | Record UNKNOWN if inaccessible; do not invent a value. |

## 13. Knowledge assessment and mastery gate

### 13.1 Closed-notes assessment

Answer without consulting the keys or copying the roadmap. Use paper and a calculator if desired. The questions assess this lesson's foundations, not advanced scheduler implementation.

1. Define process, native thread, hardware thread and logical CPU context. Explain the relationship among them.
2. Draw two threads sharing one heap but having separate execution state and stack regions. Show another process with its own heap and no deliberate IPC mapping.
3. Classify all eight cards: PC, registers, stack, code, heap, POSIX file descriptor table, POSIX signal mask and TLS. Explain at least two qualifications.
4. Why can threads access shared code but execute different instructions? Does a distinct stack guarantee memory isolation?
5. A process has six native threads and another has two; all are runnable. Four eligible logical contexts exist. Find the maximum executing and minimum runnable-not-executing counts. Now three threads block; recalculate.
6. Explain why a thread waiting for a file read does not necessarily prevent another thread in the same process from running.
7. Two logical CPUs are supplied by one SMT-enabled physical core. Why is that not a guarantee of twice the throughput of one logical CPU?
8. A runtime has twenty logical tasks but two native worker threads; can you infer twenty native threads? Explain the role of the runtime and OS.
9. A sample reports RSS 40 MiB and four native threads. Is 160 MiB a valid estimate of the process's resident footprint? Two thread snapshots report 4 and 6 for the same identity; what can and cannot be concluded?
10. Provide a safe sample or live evidence record with count, timestamp, identity, platform/tool, provenance and limitation. State what to do if identity is uncertain or the TID list cannot be accessed. Explain why neither PID nor TID authorizes process control.

### 13.2 Assessment key — consult only after independent attempt

1. Process is the OS-managed resource environment; native thread is an OS-schedulable execution unit within it; hardware thread/logical CPU context is an architectural execution context exposed for scheduling in this native model. Threads are not cores or resource containers by themselves.
2. P has shared code/heap and two stack/TLS regions, independent PCs/registers; Q has its own heap; mark the process-level protection boundary. No claim that P's two stacks are mutually protected.
3. Per-thread: PC, registers, stack (logical), signal mask in POSIX, TLS (logical). Shared: code, heap, POSIX descriptor table. Stack/TLS are not isolated process mappings; mask differs from signal disposition; specific platform and application rules apply.
4. Shared code is a mapping, not one instruction pointer. Each thread has its own execution position. Stack ownership is logical, not an independent process-protection boundary.
5. Initially R=8 and N=4: E_max=4; minimum ready-not-executing=4. After three block, R=5: E_max=4; minimum ready-not-executing=1; three event-blocked threads remain. At maximum occupancy 4+1+3=8 live threads.
6. The OS commonly schedules native threads separately; waiting may make one ineligible while others remain runnable. Shared locks, dependencies or runtime behavior may still prevent progress in specific cases.
7. SMT contexts may share core execution units/cache, and useful throughput depends on resource contention, workload, synchronization and memory behavior.
8. No. Runtime tasks may be multiplexed over native threads. Native-thread count is determined by actual runtime/OS behavior, not logical task count.
9. No: 160 MiB duplicates the same process-level metric four times. Count increased by 2 across comparable samples; no proof of exact start/exit events, simultaneous CPU execution, throughput, or malfunction.
10. Label data SAMPLE or genuine OBS, record the selected process identity and context, use UNKNOWN where fields are missing and reject uncertain comparisons. Stop or use paper route; never elevate, inspect unrelated memory or control a target from identifiers alone. Describe actual cleanup separately.

### 13.3 Mandatory gate — all criteria must score 2

Use the Stage 0 scale: **0** = incorrect or unable; **1** = guided or partial; **2** = independently correct explanation and reproducible evidence. Do not average away a failed criterion. The sample route can satisfy the analytical gate; live observation competency is tracked separately.

| Criterion | Required evidence for score 2 | Remediation and fresh retest |
|---|---|---|
| L07-G1 — eight-card classification | Classify all eight cards correctly, including POSIX context, logical stack/TLS ownership and shared heap/code/descriptor distinctions. | Re-sort cards without notes and explain each in a different order; revisit §4–5 and L03. |
| L07-G2 — scheduling and hardware reasoning | Correctly explain excess thread count over logical CPU count, compute both bounds in fresh runnable/blocked cases, and distinguish physical cores, logical contexts and native threads. | Redraw token model with different counts; revisit Module 04 and §6–7. |
| L07-G3 — process separation and sharing | Independently draw two processes with at least two threads each, shared heap within each, separate stacks and execution state, and a labeled interprocess boundary. Explain that sharing across processes requires an applicable mechanism. | Redraw with different thread and resource names; explain stack access distinction and shared-counter hazard. |
| L07-G4 — thread set and evidence | Inspect an authorized selected sample or correctly count a supplied set, verify comparable count/TIDs where available, label observation times and missing fields, compute a count change, and avoid false RSS aggregation. | Use a fresh fixture with changed counts and one missing field; reject mismatched identities. |
| L07-G5 — safety and integrity | Explain why PID/TID alone do not authorize access or control, choose the safe route, preserve raw versus derived evidence, state cleanup and uncertainty honestly. | Review module safety contract and use SAMPLE-only analysis until all restrictions are independently understood. |

All five must reach score 2. Safety, identity, isolation and scheduling distinctions are mandatory. If you have read the assessment key, use fresh thread counts, process names, intervals and resource examples for the independent retest. Reading or reproducing memorized answers is not independent mastery. A safety or evidence-integrity violation fails the gate regardless of other scores.

## 14. Learning record and downstream handoff

In [learning-notes.md](learning-notes.md), complete the L07 entry using your own words. Include date and topic path, prerequisite recall, the two-process diagram, eight-card classification, one capacity calculation with an independent conservation check, one sample or actual evidence table, a misconception and correction, source ID/section from the separate module source register, assumptions, limitation and remediation if needed. The roadmap identifies R01, R05 and R11 for this lesson; use the actual source and section consulted when recording your reference. For observation tool semantics, the module register also includes R06/R07/R13. Do not claim a source was read or a tool was used unless that happened.

Record whether live tool competency was exercised. If using G, retain the original supplied thread subset and the previously documented lifetime-counter limitation; do not splice its values with actual observations. Do not mark O02 complete solely because you passed L07; its associated lessons and module exit evidence are also required.

**Next lesson:** [08-process-states-scheduling-and-context-switches.md](08-process-states-scheduling-and-context-switches.md). Having learned what a thread owns and what it shares, you will examine how eligible work becomes running, waits for events and is dispatched again, including context switching and its costs. Continue only after satisfying the present mastery gate.
