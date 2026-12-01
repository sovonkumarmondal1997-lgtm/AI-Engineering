# 10 — Concurrency versus Parallelism

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/` (Stage 0)  
**Category:** `C03-Operating Systems, Runtimes and Virtualization/`  
**Module:** `08-Operating-Systems-and-Process-Management/`  
**File:** `10-concurrency-versus-parallelism.md`  
**Lesson:** L10 — Overlapping work, simultaneous execution and resource constraints  
**Version:** 1.0 — reviewed instructional-design baseline  
**Module outcome:** O05; supports O03, O04, O07 and O10.

## 1. Introduction and purpose

Imagine a person preparing two meals. While water heats without needing continuous attention, the person chops vegetables for the other meal. Both meals are in progress during overlapping periods, but the person is only chopping one ingredient at a time. If a second person chops another ingredient at the same time, the chopping itself can happen simultaneously.

Computers face a similar distinction. Many tasks can be in progress together even when only one execution context is available. With multiple suitable contexts, some of their computation can actually happen simultaneously. The first idea is **concurrency**; the second is **parallelism**. These are related ideas, not competing definitions of the same mechanism.

In L07 you learned what a thread owns and shares. In L08 you learned ready, running and blocked states. In L09 you learned how a scheduler chooses among runnable work. This lesson combines those concepts to explain why overlapping work can be useful, why additional CPU capacity can shorten computation, and why simply creating more threads does not guarantee better performance.

A backend server may manage many outstanding requests while waiting for databases. A data-processing application may compute on independent partitions simultaneously. An AI service may coordinate several requests while an accelerator performs computation. In each case, an engineer must identify which work is overlapping, which work is actually executing together, which resources are limiting progress, and what evidence supports the claim.

### 1.1 Learning objectives

After studying this lesson, independently demonstrate the ability to:

1. Define concurrency, parallelism, sequential execution, interleaving and asynchrony in your own words.
2. Distinguish a task's lifetime from its CPU execution intervals and classify runnable, running, blocked and completed work.
3. Construct one-context interleaved and two-context simultaneous-execution timelines for independent tasks.
4. Calculate useful CPU time, elapsed wall time, idle capacity and ideal speedup under stated assumptions.
5. Explain how a strict dependency limits useful parallel execution and how overlapping external waits can reduce completion time without parallel CPU work.
6. Explain the roles of the OS scheduler, native threads, logical CPU contexts and runtime-managed tasks without treating these as interchangeable.
7. Predict how a shared lock, finite memory bandwidth, scheduling overhead and external services can limit improvement.
8. Interpret a bounded process observation without claiming that two visible processes or runnable threads prove simultaneous execution.

### 1.2 Depth and scope boundaries

| Depth | Competency |
|---|---|
| M — Master independently | Definitions; one/two-context timelines; independent versus dependent work; waiting versus execution; CPU-time and wall-time calculations; ideal versus actual speedup; evidence limitations |
| I — Introductory awareness | Asynchronous initiation and completion, runtime scheduling, SMT resource sharing, lock and bandwidth contention, dependency-limited improvement |
| D — Defer implementation | Native threading APIs, event-loop implementation, CPython internals, advanced concurrent programming, quantitative Amdahl's law (Module 17), GPU execution kernels (Module 16), profiling and production performance tuning |

No programming, advanced terminal skills, new software, administrator privileges, scheduler modifications or actual parallel workload experiments are required. All numerical examples are deterministic educational models, not benchmark measurements.

## 2. Prerequisites and recall

| Prerequisite | Required recall |
|---|---|
| Module 00 | Evidence labels, safety veto, 0–2 mastery scale and remediation |
| Module 02 | Integer arithmetic, division, percentages, time units |
| Module 04 | CPU cores, hardware threads, instruction execution, simultaneous multithreading (SMT) |
| Module 05 | Cache locality, latency versus bandwidth, shared physical resources |
| Modules 06–07 | Device I/O, waiting, interrupts and completion |
| L05–07 | Processes, native threads, identifiers, resource sharing and isolation |
| L08 | Ready versus running versus blocked; dispatch and context switch |
| L09 | CPU bursts, arrival, response, waiting, turnaround and scheduling timelines |

**Closed-notes recall:** (1) Can five native threads all execute at the same instant on two logical contexts in the simple model? (2) Does a blocked thread need another CPU time slice before its awaited event occurs? (3) Is entering kernel mode always a thread switch? (4) Convert 3 ms to seconds. (5) If a task's lifetime is 9 ms, CPU execution 4 ms and blocked time 3 ms, calculate ready waiting time. (6) Why do two threads in one process require coordination when writing shared data?

**Recall key:** (1) At most two in the stated model. (2) No; the event must make it eligible again, then dispatch is needed. (3) No. (4) 0.003 s. (5) 9 − 4 − 3 = 2 ms, with no additional separately accounted states. (6) Their address space can contain common mutable data, and conflicting operation orders can change outcomes. Correct all six independently before continuing. If the distinction between ready and blocked is unclear, revisit [08-process-states-scheduling-and-context-switches.md](08-process-states-scheduling-and-context-switches.md).

## 3. Fundamental concepts

### 3.1 Task, process, thread and execution context

A **task** is a unit of work that we wish to complete. In this lesson it is represented by a label such as A or B. A task may be carried out by a native thread, a process's worker thread, or a runtime-managed activity; the teaching timelines assume one native execution unit per task unless stated otherwise. A process supplies resources and an execution environment. A thread supplies an execution stream, with its own instruction pointer, register state and stack. A logical CPU context is a hardware execution resource on which a native thread can be dispatched. These are distinct abstraction levels.

The work that makes up a task has a lifetime: from arrival or admission to completion. That lifetime can include computation, ready-queue waiting and external-event waiting. A task that has begun but is blocked remains outstanding, even if it is consuming no CPU time on behalf of that blocked thread. Another thread, kernel activity or device may still be working.

### 3.2 Sequential execution

Sequential execution means completing one task before starting the next in the comparison being considered. A single sequence of instructions does not itself establish that an entire machine has no concurrency. A desktop may run other work simultaneously. In a two-task isolated model, if B begins only after A completes, the two task lifetimes do not overlap. This can be necessary when B depends on A's result or when a shared resource enforces serialization.

### 3.3 Concurrency

Concurrency means organizing or handling multiple outstanding tasks so that their progress or lifetimes can overlap. It does not require simultaneous execution of instructions from different tasks. On a single logical CPU, the OS can alternate between eligible native threads; when one waits for an event, another may execute. Runtime-level scheduling can also alternate activities within one OS thread. A task waiting for a result and another task executing can be concurrent without being parallel on the CPU.

Consider two requests received by a server. The first waits for a permitted file read, while the second performs a calculation. Both requests remain in progress during some of the same wall-clock time. The server does not need a dedicated physical core for every outstanding request.

### 3.4 Parallelism

Parallelism means that distinct units of work execute simultaneously at the level being analyzed. In our native-thread CPU model, two tasks are executing in parallel during a time interval only if each is executing on its own logical CPU context during that interval. They must be eligible to run, and resources must support simultaneous execution. This does not imply identical progress rates: contexts on the same physical core can share execution resources, and memory or I/O bottlenecks can affect both tasks.

Parallel execution can occur for only part of a workload. Two independent preprocessing tasks may run simultaneously, then the program may have to perform a single sequential aggregation. Describe the relevant interval and level, rather than labeling the entire system as always parallel.

### 3.5 Interleaving, multitasking and asynchrony

**Interleaving** is alternating steps or intervals of distinct activities. An OS can interleave threads by scheduling and switching; a runtime can interleave its own activities by transferring control within an OS thread. The observable order can affect results when resources are shared. Detailed correctness mechanisms are introduced in L11 and L17.

**Multitasking** is the management of multiple tasks, often by time-sharing and blocking/wakeup mechanisms. It may include true simultaneous execution on multiple contexts but does not guarantee it.

**Asynchrony** describes an interface or execution pattern in which initiation of an operation and receipt of its completion are separated. A caller can submit an operation, arrange notification or later result retrieval, and do other work rather than synchronously wait for the entire operation. An event loop is a runtime mechanism that can choose eligible activities and resume them when they can continue. It can enable concurrency on a single thread. Asynchrony does not itself guarantee multiple threads, CPU parallelism, or absence of waiting anywhere in the system. A synchronous call on one thread can block while another native thread runs concurrently. The asynchronous operation can also involve separate device or worker execution; the caller's nonblocking behavior alone does not establish that implementation.

| Concept | Question to ask | Example |
|---|---|---|
| Sequential | Must one entire task finish before the other starts? | Process A's result is needed before B starts |
| Concurrent | Can the tasks be outstanding and make progress over overlapping lifetimes? | A waits while B executes |
| Parallel | Are distinct tasks executing simultaneously during a specified interval? | A on context 0 and B on context 1 |
| Interleaved | Are execution intervals alternated? | A, B, A, B on one context |
| Asynchronous | Can initiation return before the operation completes? | Submit a read and later receive a completion notification |

These classifications refer to a specified workload and abstraction. A CPU may use instruction-level mechanisms internally, and a storage device may work while a CPU thread runs; neither changes the fact that two modeled native tasks cannot execute simultaneously on one logical context.

## 4. How the OS enables overlapping and simultaneous execution

### 4.1 From application work to hardware

```text
Application work:   A (compute)    B (read)      C (compute)
                         |             |             |
Runtime / threads:    native T1     native T2     native T3
                         |             |             |
OS scheduler:         eligible work      T2 waiting for event
                         |       |           ^
                     dispatch  dispatch     | completion/wakeup
                         v       v           |
Hardware:            context 0  context 1   device/controller
```

**MODEL:** The figure is a functional illustration, not a trace. T1 and T3 may execute together if both are eligible and selected; T2 may remain blocked while a device completes work. The scheduler coordinates native threads; the application/runtime can manage finer-grained tasks. L04 established that an I/O request may be fulfilled immediately, use cached data, or require device work; not every request blocks. L08 established that completion makes a waiting thread eligible rather than guaranteeing immediate CPU execution.

A typical sequence for one logical CPU is:

1. A and B are ready. The scheduler dispatches A.
2. A executes until it finishes, blocks, yields, or is preempted according to the applicable policy.
3. If A blocks or is preempted, the OS may preserve enough state to resume A later and dispatch B.
4. If an event completes for A, A becomes ready. It can wait until a context is available and it is selected.
5. The scheduler eventually dispatches A again if policy and conditions permit.

On two logical contexts, the scheduler may dispatch eligible A on one and B on the other at the same time. If B blocks, its context may execute some other eligible work. There is no permanent one-to-one mapping between software threads and CPU cores in this general model. A thread may migrate between eligible contexts; our paper timelines fix placement only for clarity. Context switching has direct costs and can disturb locality; these costs are excluded in the initial models.

### 4.2 Logical contexts versus physical capacity

Recall that physical cores and hardware threads are different. Simultaneous multithreading can expose multiple logical CPU contexts from one physical core. The contexts have their own architectural execution state but may share the core's functional units and other resources. Two equal-capability independent contexts in a model are not automatically equivalent to two SMT siblings on a particular CPU.

If an OS reports eight logical processors, it does not follow that eight independent tasks will complete eight times faster. They may share memory bandwidth, execution resources, caches, or external dependencies; the available capacity can also be limited by workload placement, VM or container constraints, and other activity. The scheduling model's capacity is an explicitly declared input, not a universal property inferred from a computer's marketing specification.

### 4.3 A necessary distinction about runtime scheduling

A programming runtime may implement an execution model different from a one-task-per-native-thread model. Several coroutine tasks can be managed by an event loop running on one native thread, while the OS schedules that thread. Several native threads may run on several contexts if eligible; the runtime's rules still determine which parts of the application can progress simultaneously.

For example, conventional GIL-enabled CPython restricts simultaneous execution of Python bytecode by threads within a single interpreter. Some native extension operations can release that lock; I/O waits can overlap; and CPython also offers free-threaded builds starting with version 3.13, with behavior depending on build, runtime configuration and extensions. Consequently neither "Python threads always run in parallel" nor "Python threads can never run in parallel" is an adequate rule. GIL means Global Interpreter Lock. This is awareness only: do not configure the runtime, create thread pools, install software, or attempt a throughput experiment. Detailed runtime behavior belongs in later programming and runtime modules.

## 5. Mathematical foundations and timeline conventions

A timeline separates elapsed time (wall time) from time spent executing useful modeled work. Use milliseconds consistently; 1000 ms = 1 s. An interval `[a,b)` includes a and excludes b, so its duration is `b − a`. Adjacent intervals can meet at a boundary without overlapping. Each 1 ms slot numbered t denotes `[t,t+1)`.

The following quantities are used in this lesson. The L09 scheduling formulas continue to apply to their stated models.

| Symbol | Meaning | Unit |
|---|---|---|
| N | Number of available logical execution contexts, constant in the model | count |
| A_i | Arrival/admission time of task i | ms |
| S_i | First actual dispatch of task i | ms |
| C_i | Completion time of task i | ms |
| B_i | Total useful CPU execution of task i across its intervals | CPU-ms |
| D_i | Duration blocked on external events or declared dependency | ms |
| W_i | Ready-queue waiting time | ms |
| T_i | Turnaround or task lifetime, C_i − A_i | ms |
| R_i | First-dispatch response delay, S_i − A_i | ms |
| E | Elapsed comparison window, from declared start t0 to final completion | ms |
| U | Total useful modeled CPU execution, sum of B_i | CPU-ms |
| I | Sum of idle intervals over all contexts | context-ms |
| H | Sum of separately modeled CPU overhead intervals | context-ms |
| K | Total available context-time, N × E | context-ms |

One millisecond of execution on one context contributes one CPU-ms in these idealized models. Two contexts executing for the same wall-clock millisecond contribute two CPU-ms. Treat CPU-ms and context-ms as the corresponding accounting units for one context occupied for one millisecond. They are not instructions, FLOPs, energy, or monetary cost.

### 5.1 Lifetime and capacity conservation

For a task admitted at A_i with no additional states or separately attributed overhead:

`T_i = C_i − A_i = B_i + W_i + D_i`

`W_i = T_i − B_i − D_i`

`R_i = S_i − A_i`

All time terms must be nonnegative. Do not classify an external wait as a ready-queue delay. A task that has not yet arrived is not waiting in the ready queue. A task admitted but prevented from beginning by a strict dependency can be modeled as dependency-blocked; explicitly state whether you use that convention or instead admit it only when its predecessor completes. The same numerical wall-time comparison can yield different per-task response/turnaround values under different admission conventions.

For all N contexts across the same window:

`K = N × E`

`K = U + I + H`

In the zero-overhead fixtures H = 0. Thus `I = N × E − U`. The useful capacity fraction is `U / (N × E) × 100%` when E is positive. If N = 1 and overhead = 0, this is also the model's busy fraction. With explicit overhead, an active processor can be doing scheduler work rather than useful application computation. Real monitoring tools may account CPU time and normalize percentages differently; do not equate the model's fraction with a measured utilization field.

### 5.2 Speedup and comparable baselines

For the same workload, output, start boundary and completion condition:

`speedup = reference elapsed time / comparison elapsed time`

It is a dimensionless ratio, e.g., 2×. A ratio greater than one means the comparison finished sooner; equal to one means no elapsed-time improvement; below one means it took longer. Name the baseline: sequential execution versus interleaving is a different comparison from one context versus two equivalent contexts. A lower elapsed time does not establish that less CPU work was performed or that energy or financial cost decreased.

If two independent tasks require b1 and b2 milliseconds of useful CPU execution, both arrive at 0, neither waits on I/O, their contexts have equal throughput, and all overhead and contention are zero:

- One context: `E1 = b1 + b2` for a work-conserving schedule.
- Two contexts, each task on its own context from t = 0: `E2 = max(b1,b2)`.
- Ideal speedup for this specific assignment: `(b1 + b2) / max(b1,b2)`.

The function max selects the larger duration. These are simple two-task formulas, not general performance laws. They assume the same CPU work on both contexts and no task splitting. Do not apply them to a workload with dependencies, variable execution rates, overhead or I/O without constructing a new timeline.

### 5.3 How to check a timeline independently

For every example, record assumptions and use both a per-context ledger and a per-task ledger. Check each slot has at most one task on each context; each task occupies at most one context at a time in this model; execution starts only after eligibility; required bursts are conserved; blocked intervals never contain execution of that same task; completion follows the final required work; and total idle, overhead and useful occupancy add up to available context-time. Include the time interval even if it contains idle capacity. A completed task cannot appear in later execution slots.

## 6. Worked examples — the original roadmap models

### 6.1 Independent tasks on one and two contexts

The original roadmap diagram is reproduced below. It depicts the same independent CPU work under two resource configurations.

```text
Time slots      0 1 2 3 4 5
One logical CPU A B A B A B     concurrent interleaving
Two contexts 0  A A A - - -
             1  B B B - - -     parallel (independent, idealized)
```

**MODEL assumptions:** A and B arrive at t=0; each needs 3 ms of useful CPU execution; no I/O, dependencies, context-switch cost, background work or contention; one-ms illustrative alternating slices on one context; two equivalent contexts for the parallel case. The '-' slots on the parallel rows are padding to the six-ms display horizon. Both tasks complete at t=3; the actual comparison window is `[0,3)`, not the six-ms drawing extent.

| Time slot | One context | A state in one-context case | B state in one-context case | Two contexts (0, 1) |
|---:|---|---|---|---|
| 0 | A | Running | Ready | A, B |
| 1 | B | Ready | Running | A, B |
| 2 | A | Running | Ready | A, B |
| 3 | B | Ready | Running | Finished, finished |
| 4 | A | Running | Ready | Finished, finished |
| 5 | B | Completed | Running | Finished, finished |

A and B are eligible from t=0; B does not start running until t=1 in the alternating trace. Both are outstanding until A finishes at t=5. In none of the one-context slots are A and B executing simultaneously. The two-context case has simultaneous execution over `[0,3)` and both tasks finish at t=3.

| Case / task | A_i | S_i | C_i | B_i | D_i | W_i | T_i | R_i |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| One context / A | 0 | 0 | 5 | 3 | 0 | 2 | 5 | 0 |
| One context / B | 0 | 1 | 6 | 3 | 0 | 3 | 6 | 1 |
| Two contexts / A | 0 | 0 | 3 | 3 | 0 | 0 | 3 | 0 |
| Two contexts / B | 0 | 0 | 3 | 3 | 0 | 0 | 3 | 0 |

All values above are in ms, except B_i which is CPU-ms. Calculate:

1. One context: A has 3 occupied slots and B has 3 occupied slots. U = 3 + 3 = 6 CPU-ms. E = 6 − 0 = 6 ms. K = 1 × 6 = 6 context-ms. I = 6 − 6 = 0. Useful fraction = 6/6 × 100 = 100%.
2. Two contexts: each has three occupied slots before completion. U = 3 + 3 = 6 CPU-ms. E = 3 − 0 = 3 ms. K = 2 × 3 = 6 context-ms. I = 6 − 6 = 0. Useful fraction = 100% within the comparison window.
3. Ideal speedup = 6/3 = 2×. Both cases complete identical work. The parallel case has less elapsed time, not less useful CPU time.

If a learner deliberately uses the six-ms display horizon for the parallel capacity fraction instead, K becomes 12 context-ms and the six extra post-completion context-ms are idle in the isolated model. The fraction becomes 50%. That is a different measurement window, not a contradiction or a reason to change the 3 ms completion time. Always specify the window.

### 6.2 Strict dependency: why two contexts may not improve completion

Now change only one assumption: B must receive the completed output of A before any of B's computation can start. Both still need 3 ms of CPU work, with zero coordination overhead. Admit both at t=0 for this trace; B is dependency-blocked until t=3. The execution cannot be overlapped.

```text
Time slot          0 1 2 3 4 5
One context        A A A B B B
Two contexts: 0    A A A - - -
              1    - - - B B B
B dependency       w w w r r r
```

`w` = dependency-blocked; `r` = running. A completes at 3. B becomes eligible and starts at 3, then finishes at 6. The placement on context 1 after t=3 is only one valid assignment; B could instead reuse context 0. Neither choice permits simultaneous A/B computation.

| Metric | One context | Two contexts |
|---|---:|---:|
| Useful CPU time | 6 CPU-ms | 6 CPU-ms |
| Wall time | 6 ms | 6 ms |
| Available context-time | 6 context-ms | 12 context-ms |
| Idle context-time | 0 context-ms | 6 context-ms |
| Useful fraction | 100% | 50% |

Speedup = 6/6 = 1×. With admission at 0, B has 3 ms dependency-blocked time, 0 ready waiting, response 3 ms and turnaround 6 ms. If admitted at 3 instead, B has response 0 and turnaround 3 ms. The batch still completes at 6 in either accounting convention. Extra capacity is not sufficient when work is constrained by data availability. Do not infer that idle capacity should always be filled: the required work may not be ready.

### 6.3 Overlap an external wait without parallel CPU execution

A needs 2 ms of CPU work, then 4 ms of external waiting, then 1 ms of CPU work. B needs 3 ms of CPU work and can run independently. Assume both arrive at t=0, one logical CPU, no switching cost, no other work, and the external wait begins at 2 and completes at 6. A is blocked throughout `[2,6)`. The OS may dispatch B while A waits.

```text
Boundary (ms)    0     2        5   6   7
CPU              | A A | B B B  | - | A |
A state          RUN   BLOCKED------- READY/RUN → EXIT
B state          READY RUN------ EXITED
```

The state labels describe the following exact half-open intervals. At t=6, A becomes ready and is dispatched immediately in this model; there is no positive ready-wait duration for A at that boundary.

| Interval | CPU | A state | B state | Duration |
|---|---|---|---|---:|
| [0,2) | A | Running | Ready | 2 ms |
| [2,5) | B | Blocked | Running | 3 ms |
| [5,6) | Idle | Blocked | Completed | 1 ms |
| [6,7) | A | Running | Completed | 1 ms |

A: B_A = 2 + 1 = 3 CPU-ms; D_A = 6 − 2 = 4 ms; T_A = 7 − 0 = 7 ms; W_A = 7 − 3 − 4 = 0 ms; R_A = 0 ms. B: B_B = 3 CPU-ms; D_B = 0; T_B = 5 − 0 = 5 ms; W_B = 5 − 3 = 2 ms; R_B = 2 − 0 = 2 ms.

Useful CPU work U = 3 + 3 = 6 CPU-ms. Elapsed E = 7 ms. Idle I = 7 − 6 = 1 context-ms. Useful fraction = 6/7 × 100 ≈ 85.71%. There is never more than one executing task per CPU slot.

Compare a deliberately sequential baseline: A runs `[0,2)`, waits `[2,6)`, finishes its final burst `[6,7)`, then B runs `[7,10)`. Treat B as admitted and ready at 0, but deliberately delay its dispatch until A completes; this baseline is not work-conserving during A's wait. Both complete by t=10. Useful work remains 6 CPU-ms; idle = 4 context-ms; useful fraction = 60%. The batch completion speedup from overlapping waiting is 10/7 ≈ 1.43×. B's first-dispatch delay improves from 7 to 2 ms and its completion from 10 to 5 ms; A still completes at 7. No second CPU context was added. The improvement is from concurrency, not simultaneous CPU execution of A and B.

## 7. Resource constraints and real-world interpretation

### 7.1 Shared resource serialization

A lock is a coordination mechanism that can restrict access to a protected resource. If A and B each need exclusive access to the same lock throughout their 3 ms computation, only the holder may perform that protected work at a time. Under an ideal paper model with immediate handoff, no lock overhead and no other work, two contexts still take 6 ms for those protected regions. One context can execute A first and another can execute B afterward. The waiting implementation may block or use some CPU work; do not assume all locks necessarily make a waiting thread consume zero CPU. L11 and L17 cover the correctness mechanisms; do not reproduce contention with live locks now.

### 7.2 Memory bandwidth and other shared resources

Memory bandwidth is the amount of data that can be transferred per unit time. Two execution contexts can compute at the same time yet slow each other down if they request data from a shared resource that cannot supply their combined demand. Cache locality can change with placement and switching. Similar constraints can apply to disk I/O, network capacity, connection pools and remote service quotas. No general numeric penalty can be inferred without a workload and measurements.

A hypothetical illustration: two independent tasks each need 3 ms when running alone. In a different model, because both compete for one limited resource, each takes 5 ms of active execution when run simultaneously on two contexts. Sequential baseline = 6 ms; comparison = 5 ms; speedup = 6/5 = 1.2×, not the ideal 2×. Total active CPU time in that comparison = 10 CPU-ms, not 6. The equality of total CPU time in §6.1 depended on its equal-service-time assumption. These numbers are invented for reasoning, not predictions of a particular memory system.

### 7.3 When more concurrency can hurt

| Constraint | Possible consequence | Question to investigate later |
|---|---|---|
| Too many ready threads | Increased scheduling delay and switching overhead | How much time is spent ready rather than executing? |
| Shared mutable data | Incorrect results or serialization due to coordination | Which resource must be protected? |
| Cache or bandwidth pressure | Slower progress for each active task | Is useful throughput limited by data movement? |
| Strict dependency chain | Available contexts cannot all perform useful work | Which results must exist before successors start? |
| External service or quota | Longer queues and possible rejection or timeouts | Is another resource saturated? |
| Worker creation and cleanup | Additional time and memory use | Does saved elapsed time outweigh coordination costs? |

These are hypotheses to investigate, not diagnoses based on one CPU percentage or thread count. In production engineering, choose a bounded amount of in-flight work, measure relevant outcomes, and preserve correctness and reliability. Advanced tuning and performance measurement are deferred.

## 8. Guided paper-based practical activity

**Goal:** Build and audit three traces by hand. Materials: paper, pencil, calculator if necessary and six labeled cards (A, B, Ready, Running, Blocked, Done). No software or OS modifications are needed.

### 8.1 Trace construction

1. Draw two rows of six one-ms slots. Mark the time origin and interval convention. Set up cards A and B, each with 3 ms remaining. Both arrive at 0.
2. For the one-context independent trace, alternate A/B in one-ms slots until both finish. Remove one remaining unit per dispatch slot. Record when each first runs and completes.
3. For the two-context independent trace, assign A to context 0 and B to context 1 for three slots. Stop the measurement at the final completion. Add display padding only if comparing visually with the longer trace.
4. Add a strict dependency A→B. Use one or two contexts, but do not dispatch B until A is done. Count unused capacity and explain why it is idle.
5. Use the external-wait fixture from §6.3. After A's first 2 ms, move its card to Blocked until t=6. Run B for 3 ms, mark the idle slot, then finish A. Verify the response, blocked time and ready waiting time separately.
6. For each trace, compare your per-context ledger with the per-task ledger. Then compare against the worked solutions, retaining any corrected mistakes.

### 8.2 Reusable ledger

| Slot or interval | Context 0 | Context 1 (if used) | A state/remaining | B state/remaining | Event or assumption |
|---|---|---|---|---|---|
| Fill | Fill | Fill or N/A | Fill | Fill | Fill |

| Task | Arrival | First dispatch | Complete | CPU time | Blocked time | Ready wait | Turnaround | Response |
|---|---|---|---|---|---|---|---|---|
| Fill | Fill | Fill | Fill | Fill | Fill | Fill | Fill | Fill |

Independently predict what would happen if both tasks needed one exclusive resource, or if both shared a bandwidth-limited device. Do not calculate a precise slowdown without explicit service-time assumptions. Give a reasoned qualitative prediction and state what measurements would be needed in later modules.

## 9. Optional safe observation — concurrency is not proven by a process list

The required analytical route is paper-only. An optional native observation connects the model to a normal desktop with the existing idle helper and a read-only process monitor. Use the bounded `os08_observe.py` example in the supplied module roadmap §5.3 only if it is already available in your disposable learning workspace and you have a trusted existing Python interpreter and understand how to run it. The existing L06 lesson explains the permitted launch and cleanup route. Do not create replacement workloads to force simultaneous execution. If unavailable, use the fictional observation in §9.3.

### 9.1 Preflight and limits

Before observing, confirm all seven requirements: authorization; known native/guest context and existing tool; no important unsaved data in the disposable sample; normal exit and cleanup path; only read-only observation or the explicitly permitted helper; understood observation and workload limits; planned redaction. If any condition fails, use SAMPLE. Review [README.md](README.md) and the module safety guide.

- One own foreground helper at a time; its unchanged user code creates one explicit worker, no child processes, one tiny fixed sum of 20,000 integers, and five samples approximately three seconds apart over about 12 seconds. It does not deliberately allocate bulk memory, perform file-data/network I/O, or stress the CPU. Runtime overhead and native thread counts may vary.
- Use at most three to five snapshots nominally three seconds apart, no more than 30 seconds per run and at most two runs per activity, with a cool-down. These are procedural limits, not enforced OS quotas. This lesson needs only one permitted run, if any.
- Do not change priority, CPU affinity, thread count, system settings or security policy. Do not run busy loops, artificial contention or uncontrolled thread/process creation. Do not attach debuggers, inspect unrelated processes, use privileged tracing or obtain full command lines/environments.
- Stop sampling for changed/uncertain identity, unusual load, unexpected thread/child growth, unresponsiveness or time limit. Allow normal auto-exit; if early interruption is necessary, Ctrl+C once only in the verified own foreground helper's terminal, as in L06. Close the monitor normally. If the sample does not respond, seek authorized support rather than escalating or repeating signals. Record unknowns honestly.

### 9.2 Procedure

1. Use the existing monitor on your own authorized system: Windows Task Manager (select the known sample row, Details/Performance where available), Linux System Monitor if already installed, or macOS Activity Monitor. Use the platform identification and tool conventions from L02 and L07. Do not install a utility. Only record the known sample's metadata; avoid collecting unrelated rows.
2. Predict that the helper may appear in the list while one of its threads is waiting and that the desktop can remain usable. Neither prediction is a guarantee. Launch only the exact existing permitted helper according to L06, if all preflight conditions are met.
3. Record its alias, platform, tool/version, timestamp and visible process/thread count or state labels; verify the foreground identity and start identity when available. If the tool shows only an aggregate thread count or process-level CPU field, record precisely that field. If unavailable, write UNKNOWN.
4. Observe the helper normally finishing and record the actual outcome and cleanup if visible. No need to force a nonzero exit. Do not infer a time-resolved thread schedule from the snapshots.
5. Explain two distinct possibilities consistent with an outstanding helper and another application being visible: time-shared execution on one context, or simultaneous execution during some intervals on multiple contexts. Also consider that either listed process may be entirely waiting at the sampled instant. A process listing is not evidence of which possibility occurred. A CPU graph or cumulative total does not identify exact overlapping intervals for particular threads; stronger time-resolved evidence is deferred to performance modules.

### 9.3 Supplied fictional observation

If you cannot safely perform the live route, analyze this illustrative subset of the roadmap G thread snapshot. These are sample records, not measured results. Linux-style context; one process alias G-worker; 3 native threads; 4 available logical contexts in the fixture; snapshot t=3 s. The original G fixture's inconsistent lifetime CPU counter identified in L06 is not used here.

| Evidence label | Task alias | Native TID (fictional) | State at snapshot |
|---|---|---:|---|
| SAMPLE | G-T1 | 4100 | R |
| SAMPLE | G-T2 | 4101 | S |
| SAMPLE | G-T3 | 4102 | R |

Under Linux procps conventions, R denotes running or runnable and S denotes interruptible sleep. The two R labels indicate that two tasks were reported running/runnable, not that both executed simultaneously. They could have been on separate contexts or one could have been ready without executing. A snapshot may also involve sampling skew; it does not establish duration of the states. S does not identify which external event is awaited. Four available contexts do not establish four executing threads. Therefore the number of simultaneously executing G threads in the actual system at a precise instant is not established by these rows. Mark `live tool competency: not exercised` if you used this fixture only.

### 9.4 Evidence and privacy record

| Date/time / route | OS/version / native or guest | Tool/version | Sample alias and identity check | Exact field / units | Evidence label | Interpretation and limitation | Cleanup |
|---|---|---|---|---|---|---|---|
| Fill | Fill | Fill | Fill | Fill | OBS or SAMPLE / UNKNOWN | Fill | Fill |

Use aliases in shared notes. Do not include actual user names, private paths, unnecessary raw process IDs, credentials, full screenshots or unrelated process information. Distinguish observations from predictions and derived calculations. If using the paper route, record sample data as SAMPLE, your calculations as CALC, and actual live competency separately. A missing measurement is not zero.

## 10. Independent practice — attempt before consulting the key

All problems use deterministic models, one native unit per task, no background work and zero overhead unless specified. All tasks are admitted at 0; intervals are half-open. Use ms and CPU-ms. Do not run these as actual workloads.

**Exercise 1 — Unequal independent bursts.** A needs 4 ms, B needs 2 ms. On one context alternate one-ms slices while both are ready, then finish the remaining task. On two equivalent contexts dispatch both at 0. Construct timelines, completion times, useful work, idle capacity, useful fractions and speedup. State which intervals exhibit parallel execution.

**Exercise 2 — Dependency.** Use exercise 1, but B cannot execute any work until A finishes. Draw a two-context trace, compare with one context, and classify B's waiting. Calculate batch speedup and idle context-time on two contexts.

**Exercise 3 — Overlapping external waits.** A needs 1 ms CPU, 4 ms external wait, then 2 ms CPU. B needs 3 ms CPU. One context: A begins first, B runs while A waits. Draw the timeline. Compute both lifetimes and ready/blocked times, total useful work, idle and elapsed time, and compare against the deliberately sequential A-then-B baseline.

**Exercise 4 — Contention.** A and B each take 4 ms when run alone. Suppose simultaneous execution on two contexts makes each take 6 ms active CPU time because of a declared shared resource constraint. Compute the elapsed comparison, total useful modeled execution time for each case, and speedup. Explain why this is not an actual bandwidth measurement. Predict qualitatively what happens if a common lock instead requires all useful work to be serialized.

**Exercise 5 — Interpret evidence.** A monitor shows two native threads in process P and two logical CPU contexts. A later row reports R for each of the two threads in a Linux-style snapshot. Can you conclude simultaneous execution? If the second task is an asynchronous request in an event loop on one native thread, must it run on the second logical context? State two explanations consistent with the monitor, one unknown, one safe next learning action, and why no actual stress experiment is warranted.

### 10.1 Worked solutions

**Exercise 1.** One context `A[0,1) → B[1,2) → A[2,3) → B[3,4) → A[4,6)`. A completes at 6, B at 4. U=6 CPU-ms, E=6 ms, I=0, useful fraction 100%. Two contexts: context 0 A[0,4), context 1 B[0,2) then idle[2,4). E=4 ms, U=6, I=2 context-ms, K=8, useful fraction 6/8=75%. Speedup 6/4=1.5×. Parallel interval [0,2); afterwards only A executes. On the one-context trace both are outstanding over [0,4), but no simultaneous execution occurs.

**Exercise 2.** Context 0 A[0,4), idle[4,6); context 1 idle[0,4), B[4,6). U=6 CPU-ms, E=6 ms, K=12, I=6 context-ms, useful fraction 50%. One context completes in 6 ms. Speedup 1×. B is dependency-blocked from 0 to 4 with the stated admission convention; its ready waiting is 0 and its CPU time is 2 ms. It cannot be dispatched early even if a context is idle.

**Exercise 3.** CPU trace A[0,1) → B[1,4) → idle[4,5) → A[5,7). A blocks [1,5). A: first start 0, finish 7, CPU=3, blocked=4, ready wait=0, turnaround=7, response=0. B: first start 1, finish 4, CPU=3, blocked=0, ready wait=1, turnaround=4, response=1. U=6 CPU-ms, E=7 ms, I=1 context-ms, useful fraction 85.71%. Sequential A completes at 7, B then executes [7,10); E=10, U=6, I=4, useful fraction 60%. Batch speedup 10/7≈1.43×. No task-level parallel CPU work.

**Exercise 4.** Sequential E=4+4=8 ms and total execution=8 CPU-ms. Simultaneous E=6 ms, total execution=12 CPU-ms. Speedup 8/6=4/3≈1.33×. The service-time increase is an assumed model input, not empirical evidence. If the whole work must be protected by one exclusive lock, simultaneous protected execution is impossible; if each protected region takes the original 4 ms and handoff costs zero, their total duration is 8 ms, before any additional overhead. No universal lock or bandwidth cost follows.

**Exercise 5.** No: R means running or runnable in the Linux-style snapshot and thread count does not show exact co-execution. Both might have run on different contexts, or one might be ready while another runs. Time-resolved placement and execution overlap remain unknown. A runtime can interleave asynchronous activities in one native thread without using the second context. A safe next step is to audit the fictional slot ledger and record exact monitor labels in the existing permitted observation route, not generate stress, inspect other processes or change affinity.

## 11. Engineering applications and downstream relevance

| Discipline | Foundational application | Later depth |
|---|---|---|
| Software Engineering | Keep interfaces responsive during slow operations; identify shared state | Thread-safe programming and asynchronous APIs |
| Data Engineering | Overlap data reads and computation; process independent partitions | Pipeline concurrency, partitioning, backpressure and orchestration |
| Backend Engineering | Handle overlapping requests that wait on external services | Event loops, worker pools and queue sizing |
| Distributed Systems | Identify dependencies and concurrent remote activities | Ordering, coordination, retries and distributed correctness |
| DevOps / SRE / Platform Engineering | Separate CPU execution, ready delay and I/O wait | Telemetry, capacity planning and safe production diagnosis |
| Machine Learning / Deep Learning | Prepare independent input batches while other work proceeds | Data loaders, vectorized computation, accelerator scheduling |
| MLOps | Schedule independent jobs while respecting dependencies | Workflow orchestration and resource-aware deployment |
| GenAI / Agentic AI | Coordinate concurrent inference requests or independent tool calls | Serving queues, bounded in-flight requests, cancellation and evaluation |
| AI Infrastructure | Distinguish throughput from logical processor count | CPU/GPU performance analysis, scheduling and cost optimization |

For a conceptual AI serving example, two requests can be outstanding while one waits for retrieval. Their request lifetimes overlap; this alone says nothing about whether their model computations run simultaneously. If the model server processes batches on an accelerator, the accelerator has a different execution model from the host CPU slots in this lesson. Do not infer GPU kernel parallelism, token throughput, latency improvement or cost savings from thread counts. The engineering principle is to identify the resource, the dependency, the metric and the comparison boundary before making a performance claim.

## 12. Common mistakes and corrective reasoning

| Mistake | Correction |
|---|---|
| Concurrency requires many cores | One context can interleave work or overlap waiting with computation |
| Parallelism just means many outstanding requests | It requires simultaneous execution at the specified level |
| Asynchronous means parallel | Asynchrony describes initiation and completion; it may use one execution thread |
| A blocked thread is ready for a CPU | A blocked thread needs its event before becoming eligible |
| More threads automatically improve speed | Dependencies, coordination, locality, quotas and contention can limit or reverse improvement |
| Two logical contexts equal twice the physical throughput | SMT contexts may share a physical core's resources |
| CPU time always equals wall time | They measure different quantities; simultaneous CPU work can accumulate more CPU-ms than elapsed ms |
| Equal CPU work is universal across schedules | It is an assumption of the ideal fixtures; overhead and contention can change actual execution demand |
| A 2× speedup means half the compute cost | Elapsed improvement alone establishes neither energy, CPU work nor cost reduction |
| A listed thread or R state proves it is executing | A list/snapshot can include runnable, waiting or stale information depending on the tool |
| Idle capacity always signals a fault | Work may be blocked by a dependency, waiting for an event, or already completed |
| A high CPU percentage proves useful throughput | CPU occupancy and completed correct work are different metrics |

## 13. Independent assessment and mastery gate

### 13.1 Assessment instructions

Close notes. Solve the following fresh tasks and make your own diagram and ledger before checking the key. All numerical tasks are MODEL; no real workload execution is required. Use one-ms slots, all tasks admitted at 0, no background work or switching overhead unless indicated. Tasks are indivisible native execution units in these models.

1. Define concurrency, parallelism and asynchrony without using each term as a synonym of another.
2. Explain why A and B may be concurrent on one CPU while no two tasks execute simultaneously, and why an outstanding blocked task is not a running task.
3. Fresh independent pair: C needs 4 ms CPU, D needs 3 ms CPU. Draw an alternating one-context schedule and a two-equivalent-context schedule. Identify first starts, completion times, simultaneous intervals, total useful execution, elapsed time, idle context-time, useful fraction and speedup.
4. Fresh dependency pair: C must finish before D begins. Both are admitted at 0, D dependency-blocked initially. Draw one/two-context traces. Compute elapsed times, D blocked and ready waiting times, idle capacity and speedup.
5. Fresh wait scenario: C needs 2 ms CPU, then 3 ms external wait, then 1 ms CPU; D needs 4 ms CPU. C executes first. Once C blocks, D runs to completion without preemption, and C then finishes. Draw the timeline, including the interval after C's event becomes ready but before C is dispatched. Compute both tasks' CPU, ready waiting, blocked, response and turnaround times, batch elapsed, idle and useful fraction. Compare with C then D sequentially, holding D until C completes.
6. Explain how a single exclusive resource, a strict dependency and limited memory bandwidth differ as limits on parallel progress.
7. Explain why SMT contexts do not guarantee equal independent throughput; why two threads reported as R do not prove parallelism; and what evidence would be needed to assert exact simultaneous execution.
8. Explain why a single-threaded event loop can manage overlapping tasks, yet a long synchronous calculation on that same thread can delay them.
9. Distinguish ideal speedup from measured throughput and compute cost. Explain one possible benefit and one risk of overlapping independent AI service requests.
10. Produce a redacted notes entry with your assumptions, timeline, calculations, evidence labels, source/section record, independent verification and any correction. State whether live competency was exercised. State which operations are prohibited.

### 13.2 Assessment key — consult only after attempting

**Independent pair:** One-context timeline C[0,1), D[1,2), C[2,3), D[3,4), C[4,5), D[5,6), C[6,7). First starts C=0 and D=1; C finishes at 7 and D at 6. U=7 CPU-ms, E=7 ms, I=0, useful fraction 100%. Two contexts C[0,4) and D[0,3), context 1 idle[3,4). Both start 0; finish 4 and 3. Simultaneous interval [0,3); U=7, E=4, K=8, I=1, useful fraction 87.5%; speedup 7/4=1.75×. No task-level parallelism on the single context.

**Dependent pair:** One context C[0,4), D[4,7); two contexts can use context 0 for C and context 1 for D at the same times. Both cases E=7 ms, U=7 CPU-ms. D is blocked by dependency for 4 ms, not ready-waiting; response=4 and turnaround=7 ms with admission at 0. Two-context K=14, I=7 context-ms, useful fraction 50%, speedup 1×. There is no simultaneous C/D execution.

**Wait scenario:** C[0,2), D[2,6), C[6,7). C is blocked [2,5), ready [5,6), running again [6,7). D was ready [0,2). C: CPU=3, blocked=3, wait=1, response=0, turnaround=7. D: CPU=4, blocked=0, wait=2, response=2, turnaround=6. E=7, U=7, I=0, useful fraction 100%. Sequential baseline C[0,2), idle[2,5), C[5,6), D[6,10); E=10, U=7, I=3, useful fraction=70%; speedup=10/7≈1.43×. A ready transition is not necessarily immediate dispatch; C completes 1 ms later in the overlapping trace than in the sequential baseline, even though the batch finishes 3 ms sooner. This illustrates a workload-level versus individual-latency trade-off.

For conceptual tasks, compare your answers against §§3–4 and 7–12. Correct answers must explain mechanisms and boundaries, not merely reproduce definitions. In particular, time-resolved evidence would need to identify both tasks, their actual running intervals and their execution contexts with sufficient time resolution; native profiling is not required here. Do not confuse a prediction with OBS. Assess your own work independently; the supplied key is a reference, not your evidence.

### 13.3 Score-2 mastery gates

Use the module's 0–2 scale: 0 = unable/incorrect; 1 = partial/guided; 2 = independently correct with reproducible evidence. Each row must reach 2. No averaging away a failed mandatory distinction or safety violation.

| Gate | Required evidence for score 2 | Remediation |
|---|---|---|
| L10-G1 | Correct definitions, interleaving versus simultaneous execution, ready versus blocked, asynchrony and runtime distinction; redraw the original two-context diagram from memory | Rebuild resource and state cards; classify a new independent example |
| L10-G2 | Fresh independent and dependent pair timelines on one/two contexts; all elapsed/useful/idle calculations and speedups correct | Check per-context and per-task ledgers; use a fresh unequal burst pair |
| L10-G3 | Fresh waiting trace with correct ready/blocked intervals, all time metrics, same workload baseline and explanation of individual versus batch latency | Recalculate with a different external wait; check event readiness before dispatch |
| L10-G4 | Explain resource, dependency and SMT constraints, why runnable threads do not prove parallelism, and why runtime/async labels do not establish CPU overlap | Use an alternate fictional state snapshot and explain two consistent hypotheses |
| L10-G5 | Reproducible redacted notes, correct evidence labels and independently checked calculations; honest live/sample status and safety compliance | Repeat with a fresh paper fixture; correct provenance/safety record before proceeding |

If you saw the key before attempting, use a different positive pair of CPU bursts and a different external-wait duration, retain the same model assumptions, and derive new answers using independent per-slot and per-task ledgers or a peer check. A copied answer is not mastery. Score all mandatory distinctions independently. A sample-only route satisfies analytical competency; it does not establish native live tool competency. Do not advance after a failed gate.

## 14. Learning record and handoff

Complete the L10 entry in [learning-notes.md](learning-notes.md): date and exact topic path, prerequisites recalled, your definitions, original or fresh interleaving/parallel timeline, independent and dependency calculations, wait-overlap ledger, trade-offs, misconception correction, uncertainty, evidence ID and score. For documented behavior, record the actual reviewed reference and section in the separate notes/source record using the roadmap register (R01, R05, R11); keep research links and validation commentary outside this theoretical topic file. Mark MODEL, SAMPLE, CALC, OBS, FACT, UNKNOWN and DESIGN accurately; do not report fictional state labels as measurements. The known G CPU-counter issue is excluded from L10 arithmetic. The note must distinguish actual learner observation from the sample route and preserve correction history.

L10 contributes to outcome O05; its later application and independent acceptance evidence remain required. Revisit [07-threads-and-process-resource-sharing.md](07-threads-and-process-resource-sharing.md), L08 and [09-preemptive-scheduling-priorities-and-fairness.md](09-preemptive-scheduling-priorities-and-fairness.md) as needed. Consult [practice-questions.md](practice-questions.md) and [module-review-and-mastery-check.md](module-review-and-mastery-check.md) at the prescribed assessment points; neither replaces the lesson gate.

**Next lesson:** [11-race-conditions-locks-and-deadlock-intuition.md](11-race-conditions-locks-and-deadlock-intuition.md). It builds on overlapping execution to explain why operation order and shared mutable state can affect correctness. Advance only after L10 mastery and explicit instruction.
