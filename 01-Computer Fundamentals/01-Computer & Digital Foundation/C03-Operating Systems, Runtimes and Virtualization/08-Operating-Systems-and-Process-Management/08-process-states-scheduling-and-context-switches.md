# 08 — Process States, Scheduling and Context Switches

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/` (Stage 0)  
**Category:** `C03-Operating Systems, Runtimes and Virtualization/`  
**Module:** `08-Operating-Systems-and-Process-Management/`  
**File:** `08-process-states-scheduling-and-context-switches.md`  
**Lesson:** L08 — Runnable work, waiting, dispatch and execution context  
**Version:** 1.0 — reviewed instructional-design baseline  
**Module outcome:** O03; supports O04, O05, O07 and O10.

## 1. Introduction: why running programs must sometimes wait

Imagine that a document editor requests bytes from storage while a second application performs a calculation. The editor's request may take time. The calculation does not need to wait for the editor's file to arrive. A general-purpose operating system (OS) can arrange for the processor to execute the calculation while the editor's requesting thread waits. When the bytes become available, the editor's thread becomes eligible to continue. It need not resume immediately: another eligible thread may still be using the processor.

This lesson is about the distinction between **being eligible to execute**, **actually executing**, and **being unable to proceed until an event occurs**. It also explains how the OS transfers execution between threads without starting their computations from the beginning each time.

This is not just theoretical terminology. A backend request that waits 100 ms may have consumed only a small amount of CPU time. A machine with many threads may have little runnable work. A server with substantial runnable work may have a CPU bottleneck, but a long delay may also be caused by storage, a dependency or a lock. You need to distinguish these situations before interpreting monitoring data.

### 1.1 Learning objectives

After completing L08, independently demonstrate that you can:

1. Explain creation, ready, running, blocked and exited states and the transitions between them.
2. Explain why runnable work may wait for a logical CPU, while blocked work waits for an event.
3. Distinguish scheduling policy, dispatch and a context switch.
4. Explain how the OS preserves and restores execution context, including the role of the program counter and registers.
5. Distinguish a user/kernel privilege transition from a change of scheduled thread, including an interrupt that does not switch tasks.
6. Calculate CPU time, ready waiting time, blocked time, turnaround time, first-dispatch response time and CPU idle time for a declared paper model.
7. Interpret Linux procps `R`, `S`, `D`, `T` and `Z` labels without treating them as universal OS states or complete histories.
8. Explain direct switch overhead, indirect locality effects and why no single switch latency is universal.
9. Record and verify safe sample or optional live evidence without modifying scheduling or process settings.

### 1.2 Depth contract

| Depth | Required competency |
|---|---|
| M — Master independently | State transitions, runnable versus blocked, CPU execution versus waiting, context-switch versus mode-transition distinction, original trace and fresh variant, evidence interpretation |
| I — Introductory awareness | Cache and translation lookaside buffer (TLB) locality effects, preemption and yield, scheduler/dispatcher roles, multicore eligibility |
| D — Defer implementation | Context-switch assembly, kernel scheduler internals, wait-queue implementation, detailed process accounting, priority and affinity tuning, tracing and production profiling |

L09 teaches specific FCFS, Round Robin and priority scheduling policies. L10 teaches concurrency versus parallelism. L15 develops resource measurements, and module 09 develops operating-system memory management. Do not implement an OS scheduler or change an existing scheduler to study L08.

## 2. Prerequisites and foundational recall

| Earlier material | Required recall |
|---|---|
| Module 02 — Number Systems and Digital Data Representation | Time units, basic arithmetic and percentages |
| Module 04 — CPU Organization and Instruction Execution | Instruction pointer/program counter, registers, instruction execution, logical CPU contexts |
| Module 05 — Memory Architecture and Hierarchy | Cache, spatial/temporal locality, virtual-address awareness |
| Module 06 — Storage Devices and Data Persistence | Device latency, I/O waiting, cache/buffering and durability distinctions |
| Module 07 — Motherboard, Buses, Devices and System Boot | Clocks, interrupts, drivers and DMA awareness |
| [L03 — Kernel, User Space and Privilege Modes](03-kernel-user-space-and-privilege-modes.md) | Privilege boundaries, account versus CPU privileges |
| [L04 — System Calls and Hardware Access](04-system-calls-and-hardware-access.md) | Kernel entry, validation, cached and blocked I/O paths |
| [L05 — Programs, Executables, Processes and Process Identifiers](05-programs-executables-processes-and-process-identifiers.md) | Process identity, PID/TID, identifier reuse |
| [L06 — Process Creation, Lifecycle and Exit Status](06-process-creation-lifecycle-and-exit-status.md) | Creation, termination and status collection |
| [L07 — Threads and Process Resource Sharing](07-threads-and-process-resource-sharing.md) | Per-thread registers, stack, shared address space and logical CPU contexts |

Before proceeding, answer these five recall questions without notes:

1. What does a program counter (PC) represent, and why must two threads maintain distinct execution positions?
2. Why can a file read require a wait even when the application is valid and authorized?
3. What is the difference between a hardware execution context and a native software thread?
4. Does entering kernel mode automatically mean that another thread takes over?
5. Convert 0.004 s into milliseconds (ms).

**Recall key:** (1) PC identifies an instruction position under the architecture's convention; each thread has its own execution stream. (2) Data may be unavailable in cache and require device completion or another event. (3) The hardware context executes instructions; the software thread is the OS-managed execution unit. (4) No, the kernel can execute on behalf of the same thread. (5) 4 ms. Correct every missed distinction before continuing; return to the corresponding prerequisite if needed.

## 3. Fundamental process and thread states

### 3.1 The educational state model

A process is a resource-owning execution environment. In a modern native-thread model, the operating system commonly schedules individual threads or tasks. We use single-threaded jobs A and B in the numerical examples, so each job can be described by one execution state. Do not apply a single job state to every thread of a multithreaded process.

| State or lifecycle point | Meaning | Can execute application instructions now? |
|---|---|---|
| Creation/new | The OS prepares the execution environment; not necessarily eligible yet | Not yet in this model |
| Ready | Eligible for execution but awaiting selection on an eligible logical CPU | No, until dispatched |
| Running | Selected and executing on a logical CPU in this model | Yes, subject to interrupts and mode changes |
| Blocked/waiting | Cannot continue until a required event or resource becomes available | No, until made eligible again |
| Exited/terminated | Execution has finished; status metadata may remain | No; no resumption of that execution |

Here, creation is an entry point, ready/running/blocked are active states, and exit is the terminal point. This is the roadmap's compact teaching model, not a full kernel state machine. A real OS may support additional creation, stopped, suspended, tracing, migration, termination and transitional conditions. For example, asynchronous termination of a non-running task is possible in actual systems; the main exit arrow below illustrates the ordinary execution-to-exit path and is not an exhaustive list of all kernel transitions.

### 3.2 State-transition diagram

Read every arrow from its source toward its destination. The following diagram is the module's original teaching model.

```text
creation → READY --dispatch--> RUNNING --normal/abnormal exit--> EXITED
             ^                   |
             |<--preempt/yield---|
             |                   | wait for event
             |                   v
             +--event ready--- BLOCKED
```

| Transition | Trigger in the model | Example |
|---|---|---|
| Creation → ready | Initialization completes and the task is eligible | New worker is admitted to execution |
| Ready → running | Scheduler selection and dispatch | Worker receives a logical CPU |
| Running → ready | Preemption or voluntary yield, while remaining eligible | Timer-related scheduling decision chooses another task |
| Running → blocked | Current execution needs an unavailable event/resource | Synchronous file-read wait |
| Blocked → ready | Required event completes or a qualifying wakeup occurs | Data becomes available; task can compete for CPU |
| Running → exited | Normal completion or abnormal termination in the illustrated execution path | Worker finishes its calculation |

Being woken does not guarantee immediate execution or successful completion of an entire application request. Some waits resume to check whether a condition is satisfied, and may wait again. Synchronization details belong to L17.

### 3.3 Ready is not blocked

Consider one logical CPU and three tasks. A is running, B is eligible but waiting for that CPU, and C is waiting for storage. Only B belongs to the ready set. If A exits, B can be chosen immediately. C cannot be chosen for useful continuation merely because a CPU becomes free: its required event has not yet occurred. A ready task competes for CPU time; a blocked task is not competing for execution at that moment.

```text
Eligible work                         Currently ineligible work
READY:   B                           BLOCKED: C (waiting for data)
RUNNING: A on CPU 0                         |
   ^                                         | event completes
   |             <------ becomes READY ------+
   +-- dispatch from READY when selected
```

This is a functional model. The internal ready and wait structures, locking rules and migration mechanisms differ across kernels; the word queue does not require a literal FIFO data structure.

### 3.4 One process can contain several states

If P has threads T1, T2 and T3, T1 might be running, T2 ready and T3 blocked. These states can coexist inside the same protected process address space. T3's blocked state does not by itself prevent T1 or T2 from executing. A dependency on T3 could still delay their useful work. A process-level state shown by a tool may describe a leader or aggregated information, rather than every thread.

## 4. Scheduling and dispatch

### 4.1 Why a scheduler exists

A finite number of CPU execution contexts cannot simultaneously execute an unlimited number of native threads. A scheduler selects eligible work to execute subject to the applicable OS policy, priorities, resource limits and hardware availability. A dispatcher is the mechanism that carries out the decision. Different kernels organize and name these functions differently.

Separate three questions:

| Question | Concept |
|---|---|
| Who should run next? | Scheduling policy |
| How does the selected task receive execution? | Dispatch mechanism |
| How is the previous task's execution state preserved and another's restored? | Context switching mechanism |

Preemption means the system can stop a running task's current execution interval and select other work without waiting for the task to voluntarily finish. A voluntary yield offers an opportunity for other work to run; it does not guarantee a different task will be selected. Blocking makes a task temporarily ineligible. Exit ends its execution. These events differ even when they all lead to selection of another task.

### 4.2 How events create scheduling opportunities

A timer interrupt can transfer control to kernel code. The kernel can decide to continue the interrupted task or schedule another task. A system call that cannot complete immediately may block its caller, creating an opportunity to schedule another task. Device completion can make a blocked task ready. Such events are not themselves a particular policy; the policy determines what happens when eligible tasks compete.

```text
Task A executing
       |
       +-- timer / system call / event enters OS handling
       |
       v
Update relevant state; determine eligible tasks
       |
       +-- select A again ---------> resume A (no A-to-B switch)
       |
       +-- select task B ----------> preserve A if needed; restore B
       |
       +-- no eligible task -------> idle execution / wait for event
```

No real-time deadline, ordering guarantee or time-slice length is implied. On multiple logical CPUs, selection also involves where a thread is eligible to execute. Simultaneous multithreading (SMT) can expose several contexts on one physical core, without multiplying physical execution capacity by the same factor. CPU affinity and scheduling configuration are deferred.

## 5. Context switching: preserving execution

### 5.1 What must be preserved?

A context is the information necessary to resume an execution stream correctly. At the introductory level, think of the current instruction position, processor registers, stack pointer, status and other architectural/OS-managed state. The stack pointer identifies a position in the thread's stack, which holds information used during calls and returns. The actual representation, save location, and which registers are saved at each entry or switch depend on the architecture and kernel. The OS need not copy an entire process's RAM or executable for each switch.

Suppose A has completed some instructions and its next instruction operates on a value in a register. If the processor simply began executing B without preserving A's required state, B could overwrite that register. A would later resume with a wrong value or at the wrong instruction. Context switching avoids that corruption by preserving the state needed by A and restoring the state needed by B.

### 5.2 Conceptual save and restore

```text
Before switch           OS-managed preserved state        After switch
CPU: executing A        A: PC_A, registers_A, SP_A        CPU: executing B
   |                    B: PC_B, registers_B, SP_B               ^
   +---- preserve A ----> [A context]                            |
                           [B context] ---- restore B -----------+
```

PC means program counter; SP means stack pointer. This drawing does not describe an actual kernel memory layout. Some state may already have been saved as part of interrupt or system-call entry. Some state may be managed lazily or differently depending on the hardware. If A is finished, its context need not be retained to resume A.

A switch between two native threads of one process generally uses their distinct execution contexts while retaining the shared process address space. A switch between threads of different processes may also require changing address-space-related state. This does not imply all memory contents are copied or all cache/TLB entries must be discarded. Hardware translation tags and kernel implementation choices can affect which translations remain usable.

### 5.3 Privilege-mode transitions are not synonymous with context switches

Use two independent labels: current thread identity and processor privilege mode. For a kernel service handled on behalf of the current thread, the mode may change while the thread identity stays the same.

```text
Case 1 — same thread, controlled kernel entry and return
A user -> A kernel service -> A user
         mode changes           mode changes
No A-to-B task switch

Case 2 — blocking operation leads to different scheduled thread
A user -> kernel handling for A -> A blocks -> scheduler/dispatch -> B executes
         mode transition                            task switch
A resumes only after it becomes eligible and is selected again
```

In Case 2, the kernel may switch to B in a kernel execution context before returning to user mode as B; the actual return sequence is platform-specific. An interrupt handler is not automatically a separately scheduled user thread. A timer interrupt that returns to A does not prove that a context switch occurred. An A1-to-A2 switch within one process is a thread context switch even when the process ID stays the same.

| Scenario | Thread switch required by the description? |
|---|---|
| Ordinary arithmetic in A | No |
| System call by A completes and returns directly to A | No |
| Interrupt handled and interrupted A resumes | No |
| A blocks and B is dispatched | Yes, A-to-B in the model |
| A1 yields and A2 of the same process is selected | Yes, thread-to-thread |
| A1 is ready after event completion but A2 continues running | No switch implied yet |

Do not equate CPU privilege mode with the permissions of the user account. L03 establishes that distinction; L04 establishes the service boundary.

### 5.4 Costs of a switch

| Cost category | Mechanism | Why it matters |
|---|---|---|
| Direct | Saving/restoring state, selecting work, maintaining scheduling structures | Consumes processor time that could otherwise contribute to workload execution |
| Indirect | A different task's code or data competes for cache; useful address translations may no longer be available | Later execution may experience cache/TLB misses or reduced locality |

A TLB (translation lookaside buffer) is a processor cache of address translations. Detailed page tables and translation mechanisms are deferred to module 09. Cache/TLB effects are architecture- and workload-dependent, not a promise that every context switch clears every cache. Some kernel work may be accounted to a thread, while other work may be accounted differently by a monitoring tool. Do not assign a universal microsecond value to every switch. More switches do not necessarily mean worse total application performance: allowing another ready task to use otherwise idle CPU time can improve useful progress and responsiveness.

## 6. Mathematical toolkit and notation

All numerical examples in this lesson are **MODEL** or derived **CALC**, not measurements of a real scheduler. The default assumptions are: one eligible logical CPU, independent single-threaded jobs, explicitly stated arrival and completion events, no separate modeled kernel/interrupt/switch overhead, and work-conserving dispatch (if ready work exists, it is selected unless a specified running task continues). No preemption within a listed CPU burst unless explicitly declared. We treat creation/admission as instantaneous at arrival. Time is in ms and intervals are half-open: `[a,b)` includes a and excludes b, with duration `b − a`. At an event boundary, update state and then select the eligible task. A completed job is not eligible again.

| Symbol | Meaning | Units |
|---|---|---|
| a | Arrival/admission time of one job | ms |
| s | Time of first dispatch of that job | ms |
| c | Time of its exit/completion | ms |
| B | Sum of its executing CPU intervals (CPU burst total) | ms |
| D | Sum of its blocked intervals | ms |
| W | Sum of its ready-but-not-executing intervals | ms |
| T | Turnaround, elapsed lifetime from arrival to completion | ms |
| R | First-dispatch response delay; not application request latency | ms |
| H | Length of the selected CPU observation window | ms |
| U | CPU busy time in that window, under this zero-overhead model | ms |
| I | Idle time in that window | ms |

Calculate a duration by subtraction. Example: `[2,5)` lasts `5 − 2 = 3 ms`. To convert from ms to seconds, divide by 1000. To convert seconds to ms, multiply by 1000.

For these models, one job's lifetime is partitioned into execution, ready waiting and blocked waiting:

- `T = c − a`
- `R = s − a`
- `T = B + W + D`
- `W = T − B − D`

The last equation is not the no-I/O shortcut `W = T − B` unless blocked duration is zero. If overhead or additional lifecycle states are modeled separately, account for them explicitly instead of applying this partition blindly. Ready waiting and blocked waiting are not interchangeable. First-dispatch response is part of ready waiting in the simple model; later ready delays can increase total W without changing R.

For one logical CPU, with no separate overhead:

- `H = window end − window start`
- `U = sum of all non-overlapping execution intervals within H`
- `I = H − U`
- `busy percentage = (U / H) × 100%`, when `H > 0`

Idle time belongs to the CPU timeline, not to every individual job. The sum of jobs' lifetimes can exceed the observation window because ready and blocked intervals overlap execution of other jobs. These formulas do not specify how an actual OS accounts interrupt time, idle threads or per-process CPU usage; L15 addresses measurement conventions.

## 7. Worked example — original roadmap trace

### 7.1 Input and event order (MODEL)

Two jobs A and B are admitted at `t = 0`. Select A first, by declared tie rule. A requires a first 2 ms CPU burst, then waits for an I/O completion at `t = 5`, then needs another 2 ms burst. B requires one 3 ms burst. Both share one logical CPU. No switch cost is added. When A blocks, B runs to completion. The I/O wait does not occupy the modeled CPU; the device can make progress while B executes. The event completes at the given time, not a prediction of a storage device's speed.

```text
Time (ms)     0         2              5         7
CPU           |---- A --|------ B -----|---- A --|
A             RUNNING   BLOCKED (I/O)  RUNNING    EXITED
B             READY     RUNNING        EXITED
```

At time 2, A transitions from running to blocked, B from ready to running. At time 5, B exits and A's completion event makes it ready; A is dispatched at the same modeled instant. At time 7, A exits. Because ready-to-running takes zero modeled time at 5, A acquires no additional positive-length ready delay there.

### 7.2 State ledger

| Interval (ms) | CPU owner | A state | B state | Duration (ms) |
|---|---|---|---|---:|
| [0,2) | A | Running | Ready | 2 |
| [2,5) | B | Blocked | Running | 3 |
| [5,7) | A | Running | Exited | 2 |

State tables describe intervals, not merely events at endpoints. Check that no job runs before arrival, no job runs while blocked, and no CPU interval has two owners. There is no gap in this trace.

### 7.3 Calculate A's metrics step by step (CALC)

1. First start `s = 0`; completion `c = 7`.
2. CPU burst total `B = (2 − 0) + (7 − 5) = 2 + 2 = 4 ms`.
3. Blocked duration `D = 5 − 2 = 3 ms`.
4. Turnaround `T = 7 − 0 = 7 ms`.
5. Ready wait `W = 7 − 4 − 3 = 0 ms`.
6. Response `R = 0 − 0 = 0 ms`.
7. Lifetime check: `4 + 0 + 3 = 7 ms`.

A's 7 ms wall duration does not mean it executes for 7 ms. It consumes 4 ms of modeled CPU execution and waits for data for 3 ms.

### 7.4 Calculate B's metrics (CALC)

B is admitted at 0, starts at 2 and exits at 5. CPU burst total `B = 5 − 2 = 3 ms`. Blocked time is zero. Turnaround `T = 5 − 0 = 5 ms`. Ready wait `W = 5 − 3 − 0 = 2 ms`. Response `R = 2 − 0 = 2 ms`. Check: `3 + 2 + 0 = 5 ms`.

| Job | a | s | c | B | D | W | T | R |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| A | 0 | 0 | 7 | 4 | 3 | 0 | 7 | 0 |
| B | 0 | 2 | 5 | 3 | 0 | 2 | 5 | 2 |

All values are ms. The symbol B in the column heading means CPU burst total, while job B is the name of the second task.

### 7.5 CPU conservation and switches

Observation window `[0,7)` has `H = 7 ms`. Useful modeled execution totals `U = 2 + 3 + 2 = 7 ms`. Idle time `I = 7 − 7 = 0 ms`. Busy percentage is `7 / 7 × 100% = 100%`. This is one logical CPU in the model, not a computer's measured overall CPU utilization. There are two changes between named executing tasks: A→B at 2 and B→A at 5. We exclude initial dispatch and final transition to idle from this named-task-switch count. A real OS may count more transitions, including idle-thread scheduling.

Suppose at `t = 1` A makes a system call that immediately returns to A and does not cause a task switch. In the declared zero-extra-overhead model the CPU ownership remains A for `[0,2)`. Do not create a fictitious A→B transition or add an unmodeled delay. The fact that the privilege mode changed does not alter the named-task-switch count.

## 8. Guided practical activity — delayed I/O variant

### 8.1 Instructions (paper or spreadsheet, no programming)

Use the same A/B arrival times, CPU bursts and tie rule as section 7. Change only A's I/O completion to `t = 6 ms`. Do not look at the key until you have independently constructed a timeline. Use two paper cards, each marked with job name, current state, remaining CPU burst and next event. Draw labeled ready, running, blocked and exited areas.

1. Put both cards in READY at 0. Dispatch A and reduce its first burst by 2 ms.
2. Move A to BLOCKED at 2. Move B from READY to RUNNING. Advance B until completion at 5.
3. At time 5 ask which task, if any, is eligible. Do not dispatch A before its specified event. Record the CPU interval accordingly.
4. At 6 mark A READY and dispatch it. Run its remaining 2 ms and mark EXITED.
5. Fill a state ledger, then independently compute all T, B, D, W and R values, the window, busy and idle durations. Use a calculator after writing your equations. Compare the original and delayed cases, and explain what changed and what did not.

### 8.2 Reference solution (consult after attempt)

```text
Time (ms)     0         2              5    6         8
CPU           |---- A --|------ B -----|idle|---- A --|
A             RUNNING   BLOCKED until 6      RUNNING    EXITED
B             READY     RUNNING        EXITED
```

| Interval (ms) | CPU owner | A state | B state | Duration (ms) |
|---|---|---|---|---:|
| [0,2) | A | Running | Ready | 2 |
| [2,5) | B | Blocked | Running | 3 |
| [5,6) | Idle | Blocked | Exited | 1 |
| [6,8) | A | Running | Exited | 2 |

| Job | a | s | c | B | D | W | T | R |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| A | 0 | 0 | 8 | 4 | 4 | 0 | 8 | 0 |
| B | 0 | 2 | 5 | 3 | 0 | 2 | 5 | 2 |

A's blocked duration `6 − 2 = 4 ms`; its ready wait `8 − 4 − 4 = 0 ms`. B's metrics are unchanged. CPU busy time remains 7 ms; H increases to 8 ms; idle is 1 ms. Busy percentage `7 / 8 × 100% = 87.5%`. In this variant the CPU moves from A to B, then idle, then A; there is no direct B→A transition at time 5. State the switch counting convention rather than giving a universal hardware counter value.

The delayed I/O lengthens A's lifetime by 1 ms without increasing its CPU demand. The CPU is idle from 5 to 6 because no eligible task exists in this model. In a real system other runnable tasks or interrupt handling could occupy that interval; this is not an observed system trace.

### 8.3 Small overhead reasoning exercise (MODEL)

This independent example isolates switch cost without changing the I/O fixture. Two ready jobs each require 3 ms of useful computation on one logical CPU; the model specifies one 0.25 ms direct handoff penalty between the jobs, no overhead at initial dispatch/exit, no I/O, no idle time and no change of order. CPU timeline: X `[0,3)`, modeled handoff `[3,3.25)`, Y `[3.25,6.25)`.

Useful execution is `3 + 3 = 6 ms`; direct handoff is `0.25 ms`; elapsed window is `6.25 ms`. Useful-work fraction is `6 / 6.25 × 100% = 96%`. Handoff fraction is `0.25 / 6.25 × 100% = 4%`. CPU idle time is zero. The processor is executing OS work during the penalty, not necessarily idle. This 0.25 ms is an invented modeling parameter, not a measured context-switch latency. Indirect cache/TLB effects are not included. More advanced overhead accounting appears in L09.

## 9. State labels and safe observation

### 9.1 Linux procps state semantics

Linux procps tools can report state codes; the following descriptions are for that implementation family. The mapping is approximate because OS classifications and the lesson model are different.

| Code | Meaning in procps-style state output | Safe interpretation |
|---|---|---|
| `R` | Running or runnable | May be executing or eligible and awaiting CPU; cannot distinguish the two from R alone |
| `S` | Interruptible sleep | Waiting for an event in an interruptible sleep state; does not identify the specific event |
| `D` | Uninterruptible sleep | Often associated with I/O, not necessarily a disk problem or permanent hang |
| `T` | Stopped (job-control stop) | Not equivalent to the ordinary ready queue or event wait; no action authorized |
| `Z` | Zombie | Terminated task with retained status information; not a runnable process |

Other codes and suffix flags exist. For example, `stat` can include extra flags after its leading state code. Do not strip meaning from an unfamiliar field or classify it without the relevant tool documentation. Windows Task Manager and macOS Activity Monitor have different views; they may not expose a comparable per-thread state at all. Do not translate a platform's word "running" into a precise Linux `R` or assume a suspended/responsive label describes scheduler state. Use `UNKNOWN` when unavailable or unclear.

### 9.2 Snapshot versus history

The supplied G thread-state subset in the module roadmap is a fictional Linux-style sample. Use only the thread/leader state observations here. The cumulative CPU counter and launch-time assumptions in G have a previously documented inconsistency (L06); do not infer lifetime CPU utilization from them. No changes are made to the original fixture.

| Sample time (s) | Process alias | Native thread count | Leader state | Evidence |
|---:|---|---:|---|---|
| 0 | G-worker | 3 | S | SAMPLE |
| 3 | G-worker | 3 | R | SAMPLE |
| 6 | G-worker | 3 | S | SAMPLE |

At t=3 the original fixture lists TID 4100 R, TID 4101 S and TID 4102 R. These are fictional identifiers. The two R rows do not establish simultaneous execution, and a count of three threads does not say how much CPU time each received. The S/R/S pattern does not establish exactly 3 s of sleep, exactly 3 s of execution or any particular event sequence between samples. There may have been multiple unobserved transitions. An instantaneous state and cumulative time in a state are different measurements. A full time-in-state trace would require trustworthy timestamped transition data, which we do not collect here.

### 9.3 Choose a safe observation route

The SAMPLE route is sufficient for the analytical mastery gate. Optional live practice is strictly read-only except for ordinary opening/closing of your own disposable empty application. You need no new tools, administrator privileges, debugger, tracing setup, code or workload generator.

Before a live activity, satisfy all seven preflight conditions: authorization; identify OS and native/guest environment and existing tool; own sample with no important unsaved data; known normal exit/cleanup path; verify the selected operation is read-only inspection or normal own-window activity; understand duration/workload limits; plan redacted evidence storage. If any condition fails, use the SAMPLE route. Do not inspect or control unrelated workloads. Do not change priorities, affinity, suspension state, scheduler configuration, quotas, services, drivers or kernel parameters. Do not create artificial CPU contention or persistent waits to make a state appear.

Open your existing platform's monitor only if permitted, select an identifiable disposable learner-owned sample, and record only permitted selected fields. Use Task Manager on Windows, an existing System Monitor on Linux, or Activity Monitor on macOS. If it does not expose documented state semantics, leave state UNKNOWN and use G for interpretation. Do not install another tool. If comfortable with an existing non-elevated Linux terminal, the optional read-only procps command below selects only thread rows of the confirmed current owned process. Replace `1234` solely with its verified PID; it is not an actual target.

```bash
ps -L -p 1234 -o pid,lwp,stat,comm
```

`-L` selects thread display; `-p` restricts the process ID; `-o` chooses columns. `pid` identifies the thread group/process in this context, `lwp` identifies native tasks, `stat` reports state and flags, and `comm` is a command name rather than full arguments. This command is Linux procps-specific, not a Windows/macOS command. It performs one snapshot and returns. If the implementation or fields differ, do not install software or elevate privileges; use the fixture. No particular state is promised. Verify same current sample identity, start information if available, tool/version and timestamp; if identity becomes uncertain, stop the comparison. No permission to act on a process follows from knowing a PID.

Use three to five snapshots nominally 3 s apart within at most 30 s per run, at most two runs per activity with cool-down. These are procedural bounds, not OS-enforced quotas. Avoid running on a restricted, overloaded or overheating machine. Stop sampling for unexpected behavior, missing ownership, unusual resource growth, elapsed limit or unresponsive system. Close your own empty application normally; do not force quit, terminate by PID, suspend, signal other tasks or modify any service. If ordinary cleanup fails, stop and seek authorized support, use SAMPLE instead. No need to observe any particular state or provoke an exit. Record live competency as exercised or not exercised separately from analytical competency.

### 9.4 Evidence template

| Run ID / route | Date/time and platform/tool version | Sample alias and identity check | Visible label and documented meaning | Evidence label | Limitations |
|---|---|---|---|---|---|
| Fill | Fill | Fill | Fill or UNKNOWN | OBS/SAMPLE/UNKNOWN | Fill |

Never copy G as OBS. Redact unrelated names, paths, identifiers, command arguments and confidential information. Keep the actual source of an observation distinct from your prediction and calculation. Log normal cleanup or note that live work was not performed. Include source/section consulted in learning-notes, using the module's separate source register. Do not label unknown fields as zero or diagnose a fault from a single snapshot.

## 10. Independent practice — attempt before the solutions

### Exercise 1: State cards

A has just finished initialization; B has been selected on CPU 0; C waits for a synchronization event; D completed its execution. Classify each task. If C's event completes but B continues executing, what changes? If B voluntarily yields and A is chosen, what transitions occur?

### Exercise 2: Fresh state ledger

Single logical CPU, zero overhead. X and Y arrive at 0, X chosen first. X executes 1 ms, blocks from t=1 until t=5, then executes 3 ms. Y executes 2 ms in one uninterrupted burst after X blocks. Build the CPU timeline and the state table. Find each job's B, D, W, T and R; calculate the CPU busy and idle duration and fraction.

### Exercise 3: Wakeup is not dispatch

Single logical CPU, zero overhead. M and N arrive at 0; M executes first for 2 ms, blocks until t=3 and needs another 2 ms. N runs a non-preemptive 4 ms burst immediately when M blocks. M cannot preempt N on wakeup. Construct the timeline; find M's blocked and ready-wait times separately, both jobs' turnaround and first response, and the CPU busy percentage. Explain why M's event at t=3 does not imply it runs then.

### Exercise 4: Context reasoning

Three events occur in a declared sequence. T1 enters the kernel and returns to itself. Later a timer interrupt occurs and the kernel returns to T1 again. Later T1 blocks and T2 of the same process is dispatched. Identify the task switches and privilege transitions, and explain what state changes between T1 and T2 even though their process ID is unchanged. Do not assign a specific instruction-level switch latency.

### Exercise 5: Evidence classification

A fictional procps observation shows T1=R and T2=S at 10:00:00; T1=S and T2=R at 10:00:03. State two supported conclusions and three conclusions not supported. What if a later row has the same PID but different start identity? Explain why a missing state field should be UNKNOWN rather than R.

### Worked solutions — consult only after independent attempt

1. A ready (assuming eligible), B running, C blocked, D exited. C becomes ready when its required event makes it eligible, while B remains running. B→ready on yield; A→running on dispatch. No claim that every yield selects another task.
2. Timeline X `[0,1)`, Y `[1,3)`, idle `[3,5)`, X `[5,8)`. X: B=4, D=4, W=0, T=8, R=0. Y: B=2, D=0, W=1, T=3, R=1. Window 8, busy 6, idle 2, busy 75%. Ledger: X running/blocked/blocked/running; Y ready/running/exited/exited. Every duration is ms.
3. M `[0,2)`, N `[2,6)`, M `[6,8)`. M blocked `[2,3)` (1 ms), ready `[3,6)` (3 ms), CPU 4, T=8, R=0. N CPU 4, D=0, W=2, T=6, R=2. H=8, U=8, idle 0, busy 100%. M becomes eligible at 3 but the stated policy permits N to finish its burst; no switch at 3. Check M lifetime `4 + 1 + 3 = 8`.
4. The first two events involve no change of scheduled thread. The third changes T1 to T2. Kernel entry/return can involve mode transitions (assuming entry from user mode); neither first event requires a switch. Each thread has distinct PC, registers, stack and scheduling state; process mappings can remain shared. Exact return modes and accounting depend on architecture and OS. No fixed latency can be inferred.
5. At the sampled times one task was R and the other S according to the given tool; labels changed across snapshots for the stipulated identities. Cannot infer exact CPU execution duration, continuous sleep interval, specific wait cause or exact transition count. Reject a comparison across different start identities; same PID is insufficient. Unknown fields are not evidence of running or runnable state.

## 11. Engineering relevance and trade-offs

Scheduling allows limited CPU contexts to serve multiple execution streams. Keeping the CPU productive when a task waits can improve overall work completion; scheduling decisions also impose overhead and interact with locality. Ready delay can reflect contention, policy, eligibility or CPU availability. A blocked state may be expected: many services spend time waiting for requests. An idle CPU may indicate absent runnable work or waiting for external events rather than an error. A high busy percentage alone does not reveal useful throughput, latency or correctness.

| Engineering situation | Apply this lesson | What not to conclude |
|---|---|---|
| Backend service waiting for database response | Separate CPU execution from dependency wait and ready delay | Long response means CPU saturation |
| Data pipeline reading storage | Understand device waiting and opportunities for other work | All file I/O requires a physical-device wait |
| DevOps/SRE incident investigation | Distinguish snapshots from timelines, ask for valid evidence and denominators | A single blocked state proves deadlock |
| ML data-loader and inference worker | Understand host-side thread readiness, CPU contention, storage/network waits | More threads guarantee accelerator throughput |
| MLOps/agent orchestration | Distinguish active work from waiting for external tools or events | All workflow waiting maps directly to one native OS thread |
| AI infrastructure | Recognize possible direct and locality-related scheduling costs | A universal switch penalty predicts production capacity |

A design with more runnable threads may overlap some waits, but can also increase scheduler overhead, cache contention and memory usage. Process separation provides protection boundaries while switching between address spaces can carry additional costs; the actual cost depends on hardware, configuration and workload. Dedicated CPU capacity, thread pools, queueing, asynchronous systems and profiling are downstream topics. At Stage 0, the task is correct reasoning and safe evidence, not optimization by changing settings.

## 12. Common mistakes and misconceptions

| Misconception | Correction |
|---|---|
| Every launched process is executing continuously. | Its threads may be ready, blocked, running or finished at different times. |
| Ready and blocked both mean the same thing. | Ready competes for CPU; blocked awaits a prerequisite event. |
| Waking a task makes it run immediately. | It becomes eligible; dispatch may occur later. |
| A system call always causes a context switch. | It can complete on behalf of the current thread and return to it. |
| A context switch only occurs when PID changes. | Two native threads of the same process can switch. |
| All interrupts switch tasks. | An interrupt can be handled and execution can resume the interrupted task. |
| The OS copies the entire process memory during a switch. | It preserves/restores necessary execution state; address-space state may change, not wholesale RAM copying. |
| All switches flush all caches and TLBs. | Effects depend on architecture, address spaces and implementation. |
| `R` means definitely executing on a CPU in Linux procps. | It includes runnable tasks awaiting CPU. |
| `D` proves a failing disk or deadlock. | It indicates an uninterruptible sleep state; cause needs more evidence. |
| Exit means immediately absent from every process list. | Status retention or observation refresh may leave a record (L06). |
| Wall duration equals CPU duration. | It includes ready and blocked waiting under the stated model. |
| Waiting time equals turnaround minus CPU time for every job. | Subtract blocked time too when applying the lesson partition. |
| The CPU is idle whenever one thread blocks. | Other eligible work may run. |
| An overhead interval is automatically idle time. | OS work can consume execution time even if not useful application work. |
| A snapshot shows duration in that state. | It identifies a sampled label, not a history. |

## 13. Independent assessment and mastery gate

### 13.1 Closed-notes assessment

Use the definitions and formulas independently. Do not reproduce the original trace from memory as evidence of mastery.

1. Draw the original conceptual lifecycle with creation, ready, running, blocked and exit. Label dispatch, preempt/yield, wait and wakeup, and ordinary exit.
2. Explain why a ready thread can be selected but a blocked thread cannot continue until the required event. What changes on wakeup before dispatch?
3. Define scheduling, dispatch and context switching. Name at least three kinds of state that may be preserved across a switch.
4. A system call by T1 returns to T1; a later operation blocks T1 and dispatches T2 within the same process. Identify the task switches and privilege-boundary distinction.
5. Fresh trace: one logical CPU, zero overhead; J and K arrive at 0. J first runs 3 ms, blocks until time 8, then needs 2 ms. K runs 2 ms immediately after J blocks. Draw every interval and calculate both jobs' B, D, W, T, R, plus CPU H, U, I and busy percentage.
6. Explain why the fresh trace has idle time even though J has not exited. Can a waiting J be forced to make useful progress by an available CPU alone?
7. Interpret Linux procps R, S, D, T and Z. Explain which label alone cannot distinguish ready from strictly running.
8. Give one direct and one indirect context-switch cost. Explain why one fixed latency or unconditional cache flush cannot be assumed.
9. In a process with three native threads, one waits for I/O and two remain eligible. Does the process necessarily stop? Do two R rows establish simultaneous execution?
10. Prepare a SAMPLE or safe OBS evidence record with identity, tool/platform, sampling time, state meaning and limitations. State what you would do if identity or state semantics were unclear, and why changing priority or suspending another task is outside this lesson.

### 13.2 Assessment key — only after independent attempt

1. Creation→ready; ready→running on dispatch; running→ready on preempt/yield; running→blocked on wait; blocked→ready on event; running→exited on illustrated normal/abnormal exit. No direct automatic blocked→running transition; actual kernels have additional paths.
2. Ready is eligible, blocked lacks an event/resource prerequisite. Wakeup makes work eligible under the model, not necessarily selected immediately.
3. Policy chooses eligible work; dispatch implements the choice; context switch preserves/restores necessary state. PC, registers, stack pointer and status/control state are acceptable with architecture qualification.
4. First call may cross user/kernel boundary and return to the same T1 without a task switch. Later T1→T2 is a task switch despite shared process address space. Mode and identity are separate dimensions.
5. J `[0,3)`, K `[3,5)`, idle `[5,8)`, J `[8,10)`. J B=5, D=5, W=0, T=10, R=0. K B=2, D=0, W=3, T=5, R=3. H=10, U=7, I=3, busy=70%. Units ms. J lifetime `5+5+0=10`; K lifetime `2+0+3=5`.
6. J remains blocked between 5 and 8 while K is exited; no eligible work. CPU availability does not itself complete the required I/O event.
7. R running/runnable; S interruptible sleep; D uninterruptible sleep, often I/O; T stopped; Z terminated with retained status (zombie). R does not establish strict running. State definitions are tool/OS-specific.
8. Direct: state save/restore, scheduler/dispatcher work. Indirect: cache or translation locality loss. Actual impact depends on hardware, workload and implementation.
9. Remaining threads may run independently unless additional dependencies prevent progress. R includes runnable; two R rows do not prove parallel execution.
10. Record actual accessible fields or sample data with correct label; reject changed/uncertain identity, use UNKNOWN and sample route if needed, no unauthorized control or scheduler settings changes. Never fabricate live evidence.

### 13.3 Mandatory mastery checklist

Use the module's 0–2 scale: 0 = unable or incorrect; 1 = partial or guided; 2 = independent correct explanation and reproducible evidence. Do not average away failed criteria. Use a fresh variant if the assessment answer was seen prematurely.

| Gate | Required score-2 evidence | Remediation if below 2 |
|---|---|---|
| L08-G1 | Draw and label every required state transition; correctly distinguish eligible work, blocked work and exit | Redraw from cards; review L06–07; retest with new event order |
| L08-G2 | Solve original delayed-I/O variant independently, including CPU, ready, blocked and idle times; solve fresh J/K trace and demonstrate lifetime and CPU-window conservation | Rebuild state ledger, check half-open intervals and formulas; change arrivals/bursts and I/O completion for a new trace |
| L08-G3 | Explain switching versus privilege modes, including same-thread system call and same-process thread switch | Review L03–04 and L07; classify four new events |
| L08-G4 | Correctly interpret all five required Linux codes; explicitly explain R versus strict running and snapshot versus history | Compare documented labels; classify fresh sample snapshots |
| L08-G5 | Explain both overhead categories, submit labeled and redacted SAMPLE/OBS evidence, obey all safety limits | Review locality and evidence definitions; redo paper-only evidence if live route unsuitable |

All five gates must score 2 independently. A safety/evidence-integrity violation fails the gate regardless of numerical results. No assertion that every system call switches processes, that a ready task is blocked, or that R proves execution is acceptable. No native inspection is required to pass the analytical gate; record live tool competency separately. If you saw the fresh trace key before attempting it, construct a new trace with different positive burst and event durations, state assumptions, have a peer or independent ledger check the result, and record the retest rather than claiming unseen mastery.

## 14. Learning record and downstream handoff

In [learning-notes.md](learning-notes.md), record L08 with date, topic path, prerequisite recall, definitions in your own words, the state diagram, original/variant and fresh trace calculations, separate state ledgers, one overhead explanation, a corrected misconception, an evidence row and its limitations, source/section from the module's separate reference register, and mastery scores/remediation. Keep FACT (documented behavior), MODEL (assumed trace), CALC (derived values), SAMPLE (fictional inputs), OBS (your actual observation), UNKNOWN and DESIGN distinct. The roadmap's source register identifies R01, R05, R12 and R13 for this lesson; consult the relevant sources through that register, and record only the source/section actually reviewed. Research references are maintained outside the lesson body. Do not infer lifetime CPU use from the inconsistent G counter assumptions. Link to your private evidence without sharing confidential system information.

Record whether live observation was exercised. Passing L08 is evidence toward O03, not completion of the entire module. Continue according to [README.md](README.md) only after independent mastery.

**Next lesson:** [09-preemptive-scheduling-priorities-and-fairness.md](09-preemptive-scheduling-priorities-and-fairness.md). You will use state and execution timelines to compare explicit FCFS, Round Robin and priority policies, including response, waiting, turnaround and fairness trade-offs. Do not change an actual scheduler to learn those models.
