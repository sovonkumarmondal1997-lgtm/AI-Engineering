# 06 — Process Creation, Lifecycle and Exit Status

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/` (Stage 0)  
**Category:** `C03-Operating Systems, Runtimes and Virtualization/`  
**Module:** `08-Operating-Systems-and-Process-Management/`  
**File:** `06-process-creation-lifecycle-and-exit-status.md`  
**Lesson:** L06 — Lifecycle, parent-child relationships and termination status  
**Version:** 1.0 — reviewed instructional-design baseline  
**Module outcome:** O02 (contributes to mastery with L05–07 and L16); supports O03, O06 and O10

## 1. Introduction: a process has a lifetime

When you open a simple calculator, the computer needs more than the instructions saved on storage. It must prepare an execution environment, arrange for instructions to execute, handle periods of waiting, and eventually release resources. The stored program can remain available even after its execution has ended.

In L05 you learned that two executions of the same program can be different processes. In this lesson you will follow one execution from its creation until termination and the reporting of its outcome. You will also distinguish the end of execution from the later collection of a termination record. These distinctions matter whenever one program starts another, such as a shell launching an application, a data-processing coordinator launching a worker, or an AI job manager tracking a model-evaluation task.

A process that is not executing right now may still be alive. A process that has exited is not merely waiting for a turn to execute. A process that reports success may still have produced an incorrect result. The operating system (OS) supplies lifecycle and status mechanisms, but the application must establish what success means.

### 1.1 Learning objectives

After studying this file, independently demonstrate that you can:

1. Explain how a creation request prepares an OS-managed process and its initial execution context.
2. Draw the lifecycle with initialization, ready, running, waiting and exit, including the event that makes a waiting execution unit ready again.
3. Describe the roles of a parent, child, kernel, scheduler and optional supervisor without assuming every platform behaves identically.
4. Distinguish a normal exit, signal-caused termination in a Unix-like environment, other abnormal termination and an uncompleted execution.
5. Explain why a normal exit with a nonzero code is not necessarily a crash, and why zero does not prove application correctness or persistence.
6. Distinguish Unix-like child-status collection and zombie records from Windows process-object and handle retention.
7. Calculate elapsed lifecycle duration, shutdown-response duration and collection lag under declared assumptions.
8. Document a controlled or supplied run with explicit provenance, uncertainty, identity and safety boundaries.

### 1.2 Depth contract

| Depth | Required competency |
|---|---|
| M — Master independently | Process creation overview; lifecycle and exit; parent-child awareness; normal versus abnormal termination; status versus outcome; elapsed duration; safe evidence |
| I — Introductory awareness | Status collection, zombies, retained Windows handles, supervised jobs and failure classification |
| D — Defer implementation | Process-control APIs and `fork`/`exec`/`wait`/spawn mechanisms (L16); thread internals (L07); detailed scheduling (L08–09); signal handling and graceful shutdown mechanisms (L13); service configuration (L14); core dumps, debugging and kernel internals |

No programming, privileged access or advanced shell knowledge is required. All mandatory analytical tasks can be completed on paper.

## 2. Prerequisites and foundational recall

| Earlier material | Recall |
|---|---|
| Module 02 — Number Systems and Digital Data Representation | Numeric identifiers are labels; subtract timestamps and convert seconds to milliseconds. |
| Module 04 — CPU Organization and Instruction Execution | Registers, program counter, instruction execution, hardware execution contexts. |
| Module 05 — Memory Architecture and Hierarchy | Address spaces, physical memory, protected and shared regions. |
| Module 06 — Storage Devices and Data Persistence | A write acknowledgment is not necessarily proof of durable storage. |
| Module 07 — Motherboard, Buses, Devices and System Boot | OS startup, driver-mediated I/O, completion events. |
| [L03 — Kernel, User Space and Privilege Modes](03-kernel-user-space-and-privilege-modes.md) | Account authority differs from hardware privilege; protected domains. |
| [L04 — System Calls and Hardware Access](04-system-calls-and-hardware-access.md) | A request can complete immediately or wait for an event. |
| [L05 — Programs, Executables, Processes and Process Identifiers](05-programs-executables-processes-and-process-identifiers.md) | Program versus process; PID, PPID, TID; start identity and PID reuse. |

**Closed-notes recall:** What is a process? Can a process exist without running on a CPU? What is a PID? Why is a process name insufficient as identity? What can happen when a file read waits? Convert 250 ms to seconds. Does a successful write guarantee persistence?

**Check after answering:** An OS-managed execution environment; yes; a scoped process identifier; multiple executions can share a name and PIDs can be reused; another ready execution unit may run while the requesting thread waits; 0.25 s; no. If you cannot explain these answers, revisit L03–05 or the indicated foundation module before proceeding.

## 3. Creation: from a request to an execution environment

### 3.1 What initiates a process?

A process is not created simply because a program is stored on disk. A request must be accepted by the OS through a suitable interface. A user may launch an application from a desktop. A shell may request execution of a command. A service manager or job coordinator may request a worker. These are examples of initiating activity, not a guarantee that each click creates a fresh process: an existing application can open another window without creating another process.

A **parent process** is a process associated with the creation of a child in a particular OS model. A **child process** is the resulting execution instance. Parent-child relationships have platform-specific meaning. A parent may perform other work while the child runs. A child may also outlive its original parent; parent exit is not a universal instruction to stop descendants. Parent identity can change through reparenting in Unix-like systems. Windows creation relationships and object handles follow different rules.

The OS mediates creation. A parent requesting a child does not grant the child arbitrary privileges or the right to access private memory belonging to other processes.

### 3.2 What the OS and runtime prepare

A typical high-level creation model includes these steps. They are logical responsibilities rather than a guaranteed implementation sequence for every platform.

| Responsibility | What it means | Why it matters |
|---|---|---|
| Validate the request | Check relevant permissions, parameters and available resources. | Creation can fail; a caller must handle failure. |
| Establish identity | Allocate or assign a process identity within the applicable scope and record lifecycle metadata. | Events and measurements must refer to the correct execution. |
| Prepare the address space | Establish code/data mappings and execution storage, using platform-specific loading or inheritance. | A process needs a protected environment in which to execute. |
| Set up resources and rights | Initialize or inherit selected resources, permissions and interfaces according to policy. | A child does not necessarily receive every parent resource or right. |
| Prepare execution context | Establish an initial execution unit, register state, stack and appropriate starting instruction location. | The scheduler needs a valid execution context. |
| Admit execution | Make an execution unit eligible to run when appropriate. | The CPU may already be busy; admission and execution are different. |
| Initialize the application | Runtime and program initialization can occur after OS creation succeeds. | Process existence does not prove that application initialization succeeded. |

A creation request can fail because of unavailable resources, denied access or an incompatible executable. The caller may receive an error instead of a usable child. Even a successful OS-level creation does not establish that the application is ready to accept work. For example, a worker may have been created but subsequently fail to load its dependencies. The exact point at which an interface reports success differs between APIs.

```text
MODEL — responsibilities, not a fixed native API sequence

Parent / launcher
    | creation request
    v
OS interface and kernel
    | validate / allocate / establish execution context
    +---- failure --> report error to caller
    |
    v
Child process identity + protected resources
    |
    v
Initial execution unit eligible to run
    | scheduler selects it
    v
Runtime/application initialization --> application work or failure
```

The launcher requests; the OS manages resources and protection; the scheduler selects runnable execution units; the CPU executes instructions. The application determines the meaning of its work and its reported result. The storage device may supply executable bytes or application data, but it does not decide which process runs.

### 3.3 Creation versus image replacement

An execution image is the program code, data and associated execution environment currently installed for a process. In a Unix-like setting a successful `exec` operation replaces a process image while preserving the process identity, including its PID in the same namespace. Creating a new process and replacing an existing image are not the same operation. The new image changes what executes; this is not a return to an already terminated process.

Do not infer image replacement just because a name changes. Conversely, a newly started process that happens to reuse an old numeric PID is not the previous process continuing. See L05 for identity reasoning; the mechanisms themselves are reserved for L16.

## 4. Process lifecycle and state transitions

### 4.1 Simplified state model

For this introductory model, assume one initial thread and no special suspension, tracing or real-time policy. State names describe the modeled execution unit. An actual multi-threaded process can contain threads in different states; an OS monitor's process-level state need not summarize all threads accurately. L07 and L08 develop this further.

| State | Meaning | Example |
|---|---|---|
| New / initializing | Creation and execution preparation are in progress. | OS prepares an initial execution context. |
| Ready | Eligible to execute, but not currently assigned CPU execution in this model. | A worker awaits its next CPU turn. |
| Running | Executing instructions on a CPU context. | The worker calculates a result. |
| Blocked / waiting | Cannot continue this execution until a required event or condition occurs. | A file read has not yet completed. |
| Terminated / exited | Execution has ended; an outcome or status may remain available. | The worker returns after finishing its task. |

A ready task and a blocked task are both not necessarily running, but only the ready task is eligible for immediate dispatch under the simplified model. When the required event occurs, the blocked unit can become ready; it need not run at the exact instant of completion. An exited execution cannot be made ready again as that same execution.

### 4.2 Original lifecycle map

The following is the module's conceptual lifecycle diagram. It is an educational model, not a reproduction of a particular kernel's internal state machine.

```text
request creation → initialized → ready ↔ running → exit status available
                                   ↑       ↓
                                   └─ waiting for event
terminated child (Unix example) → parent wait collects status → record reclaimed
```

Read the lower loop as `running → waiting for event → ready`. The upper arrow from ready to running represents dispatch; the reverse represents loss of a CPU turn while remaining eligible. The exit-status branch represents termination and status availability, not a schedulable state. Creation can fail before the ready stage, and some real termination paths do not require the execution unit to run another user instruction. The diagram models an ordinary lifecycle; it is not an exhaustive transition table.

### 4.3 Events that drive transitions

| From | To | Illustrative event |
|---|---|---|
| New / initializing | Ready | Execution context becomes eligible. |
| Ready | Running | Scheduler dispatches the thread. |
| Running | Ready | Preemption or a yield leaves the thread eligible. |
| Running | Waiting | Request requires an event that has not occurred. |
| Waiting | Ready | Required event completes or a relevant condition changes. |
| Running | Terminated | Ordinary exit in this model. |
| Live execution | Terminated | Abnormal termination under platform-specific rules. |
| Terminated | Status collected | An eligible observer obtains the record; execution does not resume. |

Do not equate application initialization with the OS's new/initializing state in every implementation. A running thread can perform its own initialization while the process already exists. Also do not equate waiting with an application malfunction: a well-designed worker may spend much of its lifetime waiting for useful work.

### 4.4 A worked single-thread execution trace

**MODEL:** One CPU context, one sample thread, no overlapping intervals, no switch cost. These values are invented for learning, not measured. Other tasks can use the context while the sample is not running. Times are milliseconds (`ms`); `[a,b)` means from time `a` inclusive to `b` exclusive.

| Interval (ms) | State of sample | Event at interval end | Duration (ms) |
|---|---|---|---:|
| [0,1) | Initializing | Becomes eligible | 1 |
| [1,3) | Ready | Dispatched | 2 |
| [3,5) | Running | Requests data not immediately available | 2 |
| [5,9) | Waiting | Data completion makes it ready | 4 |
| [9,10) | Ready | Dispatched again | 1 |
| [10,13) | Running | Normal exit | 3 |

```text
0       1       3       5               9      10           13 ms
| INIT  | READY | RUN   | WAIT          |READY | RUN         | EXIT
          ready -> running -> waiting -> ready -> running -> ended
```

The elapsed duration from creation-request time 0 to exit at 13 is 13 ms. In the declared model, running time is `2 + 3 = 5 ms`, ready time is `2 + 1 = 3 ms`, waiting time is 4 ms and initialization interval is 1 ms. Check the partition: `1 + 3 + 5 + 4 = 13 ms`. The initialization interval is deliberately not charged to the sample's running time in this model; real accounting may include setup work differently. This is not a utilization measurement of a real CPU and does not reveal actual scheduler policy.

**Prediction:** If the I/O completes at 8 ms instead of 9 ms and dispatch remains at 10 ms, the waiting interval becomes 3 ms and the second ready interval becomes 2 ms. Elapsed duration is unchanged at 13 ms. Faster device completion need not improve final completion when another delay remains. Check that the intervals still sum to 13 ms.

## 5. Parent-child coordination and termination records

### 5.1 Two timelines, not one

A parent can create a child, continue its own activity and later collect the child's outcome. A wait operation is a mechanism for obtaining information about a child under the applicable interface. Some waits can block; others return immediately if the status is already available or if a nonblocking option is used. Do not assume the parent must wait immediately after creation.

```text
MODEL — ordinary Unix-like parent-child relationship

Time progresses downward
Parent P (creator)                    Child C
    | creation request -----------------> | initialized
    | continues own work                  | ready / running
    | continues own work                  | waits for I/O
    | continues own work                  | ready / running
    |                                     | exits, status retained
    | wait / collect <------------------- | termination record
    | validates result                    X no further execution of C
    v
```

The last arrow represents retrieval of OS-maintained status, not a message sent by a child after its execution has ended. Parent work can overlap the child's lifetime, even if a single CPU interleaves both tasks. Actual scheduling is a later lesson.

### 5.2 Unix-like child-status collection and zombies

In the ordinary Unix-like model, a terminated child can leave a small status record so an eligible parent can retrieve its termination information. A **zombie** is an exited child whose termination record has not been collected under that model. It is not a runnable program, not a sleeping worker and not necessarily an application using CPU. Its earlier address space and execution resources are generally released; limited bookkeeping remains, including identity and status information. A wait that collects the termination record is often described as reaping the child.

A zombie can appear in a process list while a parent has not yet collected its status. The exact behavior depends on the OS and parent notification/reaping configuration. Some configurations arrange automatic collection or do not retain the ordinary zombie record. If a parent exits before a child, the system can arrange for another eligible process to adopt the child and handle collection. Do not infer parentage from an old PPID snapshot.

Never deliberately create zombies to demonstrate this lesson, and do not attempt to stop a zombie. Its execution already ended. The engineering issue is collection of status or lifecycle ownership; investigating actual production cleanup is out of scope.

### 5.3 Windows process object and handles

In Windows, a process is represented by an OS object. A **handle** is a reference used through a platform interface with specified access rights. A creator can receive a handle to the created process. When the process terminates, its process object signals completion; eligible observers waiting on that object can learn that termination occurred. A permitted query can obtain the exit code. The object can be retained while another process still holds a relevant handle, even after execution ends. This is not the same mechanism as Unix-like zombie collection.

| Question | Ordinary Unix-like child model | Native Windows process-object model |
|---|---|---|
| How is termination observed? | Appropriate child wait/status mechanism | Wait on process object and permitted status query |
| What may remain after exit? | Limited child record awaiting collection | Process object while references/handles remain |
| Is the ended process runnable? | No | No |
| Is a retained record evidence of a live worker? | No | No |
| Is PID alone permission to control it? | No | No |

Closing an observer's handle does not by itself mean the worker was terminated. Likewise, retrieving an exit code is different from forcing a termination. Native handle-access rules and object lifetime details are deferred.

### 5.4 What termination does and does not guarantee

The OS reclaims or releases process-associated resources according to its rules. Some shared objects continue to exist while other references remain. An external file or remote database update may outlive the process. An application's own cleanup routines are not guaranteed to run for every termination mechanism. An OS cleanup action is not equivalent to completing a business transaction, flushing all buffered data to durable media, sending every pending message or deleting every external resource.

Consider a process that writes an intermediate result and ends. The kernel may release its file handles; the result can still be incomplete, malformed or not durable. The OS cannot infer that the result is correct merely from the process ending.

## 6. Exit status: three separate questions

### 6.1 Meaning of status and exit code

**Termination status** describes an execution's outcome at the OS interface, such as normal exit or signal-caused termination. **Exit code** is a numeric value reported or assigned for an ended process under an interface's conventions. The two terms are sometimes used loosely in tools; record the exact interface and meaning rather than assuming every numeric value is identical.

Ask three separate questions:

1. **Has the process ended?** An existing or waiting process may have no final status yet.
2. **How did execution end, and what was reported?** Interpret the OS/runtime status correctly.
3. **Did the required work succeed?** Validate the result against the application contract and, where relevant, its persistence requirements.

Normal termination means that a process followed an ordinary exit path, not necessarily that its operation succeeded. A normal exit code `7` can be a deliberately reported failure, for example. A nonzero number has no universal meaning across all programs; consult the specific application contract. Zero is a common success convention for command-line programs, especially Unix-like environments, not an OS guarantee of correct work.

### 6.2 Unix-like status interpretation

A traditional POSIX-style wait interface can return the child's identity separately from encoded status information. In an ordinary successful `waitpid` call that reports a child, its return value identifies that child; the status is provided separately. It is not correct to treat the returned PID as the exit code.

For awareness only, the following names illustrate how a C program can interpret status; no C programming or process creation is required now.

| Status test or field | Interpretation |
|---|---|
| `WIFEXITED(status)` | Whether the reported child state is normal termination. |
| `WEXITSTATUS(status)` | Extracts the child's ordinary exit code when the normal-exit test is true. |
| `WIFSIGNALED(status)` | Whether termination was caused by a signal. |
| `WTERMSIG(status)` | Identifies the terminating signal when the signal-termination test is true. |

In this ordinary interface, the exit code recovered by `WEXITSTATUS` is the low eight bits of the supplied exit value. Eight bits represent 256 unsigned values, from 0 through 255. Do not treat this as a universal limit of all OS or runtime status representations. Do not manually decode status bits; appropriate interfaces carry the intended semantics.

A wait interface can also report nontermination state changes depending on options, such as a stopped child. Do not label every wait notification as an exit. If the wait reports an error or no status is available yet, record that separately.

### 6.3 Shells and other runtime conventions

Shells are user-space programs that launch and coordinate commands. A shell's reported command status may be a transformed representation, not the original OS wait record. For example, Bash uses `128 + N` for a command terminated by fatal signal number `N`. For a fictional signal number 15, this is `128 + 15 = 143`. This is a Bash convention, not the child's ordinary exit code or a universal Unix rule. A command might also deliberately return 143 normally. If all you have is the shell number, you cannot necessarily distinguish those two possibilities.

Some runtime interfaces choose different representations. For example, a direct child process observed through Python's `subprocess` interface on POSIX can have a negative return code `-N` if terminated by signal `N`. This is a runtime convention, not a portable interpretation of any negative status. In Windows, native application exit codes and exception-related exit values use Windows-specific semantics. Do not apply Unix signal decoding to a Windows number.

A caught interruption can result in an ordinary exit: a program handles the event, completes cleanup and deliberately reports code `2`. This is different from termination caused directly by an uncaught signal. The roadmap's optional helper is designed to demonstrate the former in its protected sampling loop, not to guarantee a particular OS outcome when interrupted at any moment.

### 6.4 Required worked examples

**SAMPLE A — child C reports failure normally.** Parent P creates C to compute a disposable calculation. The application contract declares code 0 success and code 7 failure. C detects an invalid input and returns code 7 through its ordinary exit path. P later retrieves the termination status. Under the stated POSIX model, the normal-exit test is true and the extracted code is 7. P reports application failure, not an OS crash.

**SAMPLE B — child C is terminated by an uncaught signal.** This is a fictional event, not a practical instruction. A valid wait record indicates signal-caused termination. The parent records the signal identity rather than applying ordinary exit-code extraction. Application completion and cleanup are not established. The parent must not assume that the number 7 would have the same meaning in both cases.

**SAMPLE C — normal exit, wrong output.** A second run is expected to compute `8 + 5 = 13`. It writes a fictional result value `12` and reports code 0. The parent compares expected and reported output: `12 ≠ 13`. The process ended normally and claimed success under its convention, but the work failed the result check. This is an application failure despite the reported success code. No real file write is required.

**SAMPLE D — no terminal outcome.** A worker is waiting for data. Its status is not yet a final exit status. A monitor does not expose a status field. Record the worker's known state and mark final exit status `UNKNOWN` or not yet available. Do not replace missing information with zero, and do not assume that waiting means the worker has failed.

| Sample | Termination classification | Reported code | Application conclusion |
|---|---|---|---|
| A | Normal exit | 7 | Failure under declared contract |
| B | Signal-caused termination | No ordinary exit code extracted | Completion unverified; investigate safely |
| C | Normal exit | 0 | Incorrect result; fails validation |
| D | No confirmed exit | Not available | No final conclusion |

## 7. Lifecycle mathematics and evidence

### 7.1 Definitions and formulas

A duration is the difference between two timestamps expressed using a common time origin and compatible units. A timestamp identifies an instant, while a duration represents an interval. Use elapsed/monotonic time where available for live duration calculations; wall-clock calendar time can be adjusted. If timestamps come from different machines, time bases or identities, do not subtract them as though they were one trace.

Let `t_start` be the defined launch or creation timestamp in a model, `t_exit` the termination timestamp, `t_request` the timestamp of a specified cooperative stop request, and `t_collect` the time the termination status is collected.

- Lifecycle elapsed time: `t_exit − t_start`.
- Stop-to-exit duration: `t_exit − t_request` (only when such a request and corresponding exit are identified).
- Exit-to-collection lag: `t_collect − t_exit` (only for a valid collection event).
- Launch-to-collection elapsed time: `t_collect − t_start`.

`1 s = 1,000 ms`. In the lesson's ordered trace, all differences must be nonnegative. A negative difference can mean mismatched clocks, wrong identity, incorrect assumptions or recording error. Do not silently take the absolute value. Retain exact intermediate values before rounding. These durations are not necessarily CPU execution time, CPU usage percentages, or readiness latency.

### 7.2 Guided fixture G from the module roadmap

**SAMPLE — not a live observation.** Linux-style educational environment, four available logical CPU contexts (N = 4); unchanged context count during the sampled interval. Parent PID 4000, child alias `G-worker`, PID 4100, start identity `G0`, three native threads. The snapshot state refers to the selected leader, not all threads. CPU-s denotes cumulative process CPU seconds and RSS denotes resident memory in KiB; these are retained from the original fixture for continuity, not analyzed in detail until L15.

| t (s) | PID | Start identity | PPID | Native threads | Leader state | CPU-s | RSS (KiB) |
|---:|---:|---|---:|---:|---|---:|---:|
| 0 | 4100 | G0 | 4000 | 3 | S | 10.0 | 32768 |
| 3 | 4100 | G0 | 4000 | 3 | R | 13.0 | 36864 |
| 6 | 4100 | G0 | 4000 | 3 | S | 13.6 | 36864 |

In this Linux-style snapshot, R covers running/runnable and S denotes interruptible sleep. Do not infer that the entire process is continuously executing or sleeping from one leader snapshot. Thread snapshots and CPU ratios are later tasks.

Original hypothetical lifecycle events:

| t (s) | Event |
|---:|---|
| −2 | Parent launches child G-worker. |
| 0 | First recorded snapshot. |
| 3 | Second snapshot. |
| 6 | Third snapshot. |
| 7 | Cooperative stop requested in the scenario. |
| 8 | Cleanup completed; ordinary exit code 0. |
| 8.1 | Parent collects ordinary child status. |

Negative launch time means the launch occurred two seconds before the observation origin `t=0`; it does not mean a negative duration. The trace supplies lifecycle events as hypothetical facts; do not try to derive launch or exit times from the three monitor snapshots alone.

```text
SAMPLE G — event ordering (spacing schematic, not to scale)

-2       0          3          6       7        8     8.1 s
 |       |          |          |       |        |      |
 launch  snap 1     snap 2     snap 3  request  exit   collect
 |<------------------- 10 s ------------------->|
                                       |<-1 s-->|0.1 s|
```

**Important fixture limitation:** G is a synthetic teaching fixture carried forward unchanged. Under its stated launch time and fixed four-context capacity, the 10.0 cumulative CPU-s at t=0 exceeds the maximum of `4 × 2 = 8 CPU-s` if that counter is assumed to begin at launch. The roadmap's cumulative counter origin and launch origin therefore cannot both be taken as a physically consistent complete lifetime record. For this lesson use the supplied event timestamps for lifecycle calculations only; do not derive lifetime CPU utilization or repair the original fixture silently. Later interval calculations use explicitly supplied counter differences and must be interpreted as a separate model. Record the limitation in your notes.

### 7.3 Independent calculation of G lifecycle durations

| Quantity | Substitution | Result |
|---|---|---|
| Launch to exit | `8 − (−2)` | 10 s |
| Snapshot observation span | `6 − 0` | 6 s |
| Stop request to exit | `8 − 7` | 1 s |
| Exit to status collection | `8.1 − 8` | 0.1 s = 100 ms |
| Launch to status collection | `8.1 − (−2)` | 10.1 s |
| Last snapshot to exit | `8 − 6` | 2 s |

Check independently by adding sequential intervals: launch to first snapshot 2 s, then 3 s, 3 s, 1 s, 1 s and 0.1 s. The sum is `2 + 3 + 3 + 1 + 1 + 0.1 = 10.1 s`. The record collection is 0.1 s after exit, not 0.1 s of further execution. Normal exit code 0 indicates the fictional outcome reported by the process; it does not prove any output value or storage durability. The timeline has no live authorization associated with its fictional PID.

### 7.4 Fresh calculation example

**SAMPLE H — independent hypothetical run.** Launch at 2.25 s; first snapshot at 3 s; cooperative request at 5.75 s; exit at 6.5 s; status collection at 6.8 s. All times share one monotonic origin. The application reports normal exit code 4, defined as failure in this scenario.

Compute launch-to-exit: `6.5 − 2.25 = 4.25 s`. Stop-to-exit: `6.5 − 5.75 = 0.75 s = 750 ms`. Exit-to-collection: `6.8 − 6.5 = 0.3 s = 300 ms`. Launch-to-collection: `6.8 − 2.25 = 4.55 s`. Check `4.25 + 0.3 = 4.55 s`. The first snapshot is not the launch timestamp. Code 4 is a normal reported failure, not evidence of a crash.

## 8. Safe guided practice

### 8.1 Admission and route selection

Use paper and a calculator for the required analytical exercises. Optional live work is restricted to the module's authorized environment and bounded helper, not a general process-management exercise. Review the [module README](README.md) and its safety guidance. Do not install anything or use administrator/root privileges for this lesson.

Before choosing a live route, verify all seven conditions:

- [ ] You have permission to use the existing system and the selected sample.
- [ ] OS/version, native or guest context and existing observation tool are identified.
- [ ] The sample is disposable, learner-owned and contains no important unsaved data.
- [ ] You know the normal exit and cleanup route.
- [ ] Every intended action is read-only inspection or the explicitly permitted bounded helper action.
- [ ] Time, workload and stop limits are understood.
- [ ] Evidence will be redacted and stored according to applicable policy.

If any answer is no or uncertain, choose the paper route. Do not terminate other applications, services or processes. Do not issue arbitrary PID signals, force-stop commands, debugger attachment, priority changes or system configuration changes. No deliberate failure injection, fork loops, persistent zombie creation or stress experiments are permitted. No new script is required for the paper route.

### 8.2 Guided analytical activity — required

1. Draw the process lifecycle from memory with a parent and child, and label creation, ready, running, waiting, exit and collection. Explain who owns each event.
2. Copy the G event ledger into your learning notes and calculate the six durations in §7.3 before consulting the key. Check all intervals using a second sum. Preserve the original G data, including its stated limitation.
3. Draw a second parent-child timeline where a parent waits before the child exits. Compare it with G, where collection happens later. Mark the parent as waiting when appropriate and the child as independently progressing.
4. Classify the four cases in §6.4 using a status table. In particular, keep signal termination separate from normal-exit codes and record the absence of final status honestly.
5. State one result-validation check that would be required for case C, and one reason why the kernel's cleanup does not establish persistence.

Use the evidence labels `SAMPLE` for supplied event rows, `MODEL` for assumptions and diagrams, and `CALC` for derived durations. Do not call your paper trace `OBS`.

### 8.3 Optional live route — bounded helper already specified by the roadmap

If you have an authorized native environment and an existing trusted Python 3.8+ interpreter, the supplied Module 08 roadmap §5.3 contains the exact prewritten `os08_observe.py` helper and its explanation. Use that existing example unchanged only if you understand how to locate and run the disposable file in a foreground terminal. It is not an additional required curriculum file. The roadmap permits a GUI-only route as well; an empty owned editor can illustrate normal closure, but does not ordinarily establish its numeric exit status. If the helper is not available to you or the terminal is unfamiliar, use fixture G; do not improvise a replacement or install an interpreter.

For the helper, the intended bounded user code creates one explicit worker thread, launches no child processes, performs one fixed sum of 20,000 integers, and takes five samples nominally at 0, 3, 6, 9 and 12 seconds. The worker waits for an event with an 18-second timeout and the main thread attempts a bounded one-second join during cleanup. Runtime overhead and native thread counts can differ. The procedural observation limit is 30 seconds per run, at most two live runs per activity, with a cool-down. These are not OS-enforced resource quotas.

Use only the corresponding command in the known disposable folder if the interpreter and shell are already familiar. The `-I` option isolates Python from certain user/environment configuration; `-S` skips automatic site initialization. Neither is an OS sandbox. The command runs the reviewed sample and changes only the execution state of that sample plus ordinary runtime activity.

| Environment | Already-installed interpreter invocation |
|---|---|
| Windows, known Python launcher | `py -3 -I -S os08_observe.py` |
| Windows, known local interpreter | `python -I -S os08_observe.py` |
| Linux/macOS, known local interpreter | `python3 -I -S os08_observe.py` |

Choose only one compatible invocation. Never use an unknown interpreter alias or run a modified script. Do not redirect output or start a background logger.

For the optional normal-run observation:

1. Predict the sample's ordinary auto-exit and cleanup message; use the roadmap's expected behavior only as a prediction. Record the time origin as the helper's printed elapsed-time origin, not an assumed OS creation timestamp.
2. Record only permitted, redacted information for your own foreground helper. If monitoring, select only the known sample identity; no more than three to five snapshots nominally three seconds apart. Verify identity using the live owned foreground sample and start identity when available. Do not infer an exact state sequence from occasional snapshots.
3. Allow the helper to end automatically. Record actual cleanup output and whether the foreground command returned. The expected normal sample code is 0, but do not fill it in unless the actual status is captured. A reported `worker_alive=False` refers to the explicit worker, not every possible runtime activity or durable external state.
4. If using an existing POSIX-compatible shell, `echo $?` immediately after the sample command returns displays the shell's preceding command status; `$?` is that shell's status variable and `echo` displays it. In PowerShell, entering `$LASTEXITCODE` immediately after the native sample command returns displays the previous native exit code. These are read-only status observations in their stated shells; another command can overwrite the relevant status. Do not apply one shell's syntax to another, and mark status `UNKNOWN` if the environment or sequence is uncertain.
5. Record actual elapsed observations with the precise event labels and known units. The final printed sample time precedes any subsequent cleanup/exit; it is not automatically the exact exit timestamp. If a precise start/exit event was not measured, record the lifecycle duration as `UNKNOWN` or a separately labeled approximation with its basis. A command's return establishes completion of the command under the stated foreground context but does not necessarily measure child-status collection latency.

Do not send an interruption just to manufacture a nonzero status. If early stop is necessary, use only the own foreground helper's Ctrl+C once as permitted by the roadmap; its protected loop may catch interruption, request worker cleanup and deliberately exit with code 2. If the interrupt occurs outside that loop or console behavior differs, outcomes may differ. A join timeout can produce code 3 by the helper's contract. Record actual status and cleanup rather than treating an expected code as an observation. In case of uncertainty, do not repeat the experiment merely to obtain a preferred outcome.

Stop sampling at 30 seconds, changed or unverifiable identity, unexpected resource activity, unexpected threads/processes, unresponsiveness, or missing sample exit. Allow normal auto-exit or the single permitted foreground interruption when needed. Do not force terminate or repeatedly interrupt. If cleanup cannot be verified, seek authorized assistance and switch to paper evidence. Normal GUI closure is permitted only for your own disposable sample. Remove only known disposable files by ordinary approved file-manager action if needed. Keep redacted evidence. No other application may be altered.

### 8.4 Evidence record

Use your [learning-notes.md](learning-notes.md). Keep model predictions separate from actual observations. The following table is a blank template, not evidence that you have performed a run.

| Run alias / route | Platform and tool version | Identity / authority | Event and time origin | Timestamp or duration + units | Status type / reported code | Evidence label | Limitation |
|---|---|---|---|---|---|---|---|
| Fill | Fill | Fill | Fill | Fill | Fill | Fill | Fill |

Record actual date, setup, prediction, raw evidence, formula, result, verification method, unknowns, and cleanup. Redact usernames, paths, identifiers and unrelated rows. `UNKNOWN` is acceptable when a field is inaccessible or a measurement has not been performed. A paper route can satisfy analytical mastery, but live tool competency must be recorded as not exercised. The sample event timestamps are not actual learner observations.

## 9. Independent practice (attempt before reading solutions)

### Exercise 1 — lifecycle reconstruction

A fictional thread is prepared, becomes eligible, runs, starts a read that must wait, receives a completion event, waits for a CPU turn, runs, and returns from its program. Draw states and transitions, including the status-retention stage. Label the device completion, scheduler dispatch and ordinary exit separately. Explain why the event that completes a read does not necessarily cause immediate CPU execution.

### Exercise 2 — outcome reasoning

Use the following independent fictional cases; the application contract declares 0 as success and 9 as an invalid-input failure. For each case, classify termination, reported status, and application success or uncertainty.

| Case | Supplied evidence |
|---|---|
| E1 | Normal-exit indication; code 9; input invalid. |
| E2 | Wait record indicates signal-caused termination; no result verification. |
| E3 | Normal exit code 0; expected result 42; output 41. |
| E4 | Windows process object still unsignaled; no confirmed exit; worker currently waiting. |

### Exercise 3 — timestamps and consistency

One fictional process launches at −1.5 s, is first sampled at 0 s, receives a cooperative stop request at 4.2 s, exits at 5.0 s, and is collected at 5.25 s. All events refer to the same identity and time origin. Compute lifetime, stop-to-exit, collection lag and launch-to-collection time. Check by adding consecutive intervals. Explain why the collection lag is not execution time. If the collection time were recorded as 4.8 s for this stated termination event, explain why that entry would need investigation.

### Exercise 4 — platform comparison and identity

A Unix-like monitor displays an exited child awaiting collection. A Windows observer retains a handle to a terminated process object. A third monitor lists PID 4100 with a different start identity after the original sample has ended. Compare the three cases. Is any of them evidence of the original worker being runnable? Is any permission to control an arbitrary process? What should you record?

### Exercise 5 — choose a production-oriented conclusion

A fictional model-evaluation job exits with code 0. A coordinator expects 100 result records, but the sample output contains 96. It has no evidence that persistence was completed. Calculate the missing record count and percentage of expected records. Explain why the job must not be marked successful solely from the exit code. Identify one next verification step on paper; do not run any real workflow or retry the job.

### Worked solutions (use only after an independent attempt)

1. `initializing → ready → running → waiting → ready → running → terminated → status collected`. The read completion satisfies the waiting condition; the scheduler may select another runnable unit first. Status collection concerns an ended execution, not a dispatch.
2. E1: ordinary reported failure code 9, not a crash. E2: signal-caused termination, no ordinary exit-code extraction, result unverified. E3: normal reported success but output check fails (`41 ≠ 42`). E4: no confirmed final exit, no final code to interpret, application outcome unknown.
3. Lifetime `5.0 − (−1.5) = 6.5 s`; stop-to-exit `5.0 − 4.2 = 0.8 s`; lag `5.25 − 5.0 = 0.25 s = 250 ms`; launch-to-collection `5.25 − (−1.5) = 6.75 s`. Check: `1.5 + 4.2 + 0.8 + 0.25 = 6.75 s`. The record lag follows exit, not execution. A collection time 4.8 would precede the declared exit 5.0, contradicting the trace's assumption of collection of that termination record; verify clocks, identity and event type, rather than using an absolute value.
4. The first is a Unix-like retained child status, the second is Windows object retention, neither means the original process is running. The third describes a different execution under the stated identity evidence. Record platform, event, current start identity, status provenance and access boundary. None authorizes control from a PID alone.
5. Missing `100 − 96 = 4` records; `4 / 100 × 100 = 4%` missing. Status and data completeness disagree. A safe next conceptual step is validating all expected record IDs and a completion manifest; durability requires separate evidence. No successful outcome should be claimed from the code alone.

## 10. Engineering trade-offs and downstream relevance

### 10.1 Creating new workers versus reusing existing workers

A new process can establish a separate protected environment and provide a distinct lifecycle. Creation can require setup, executable/runtime initialization, memory mappings and resource acquisition. A reusable worker can avoid repeated startup work, but may retain state between tasks and requires explicit recovery, cleanup and readiness management. The appropriate choice depends on isolation, workload characteristics, resource limits and reliability needs.

| Consideration | New process per job | Reused worker |
|---|---|---|
| Startup cost | May recur on each job | Can be amortized across jobs |
| State boundary | Separate execution instance | Must manage retained state deliberately |
| Failure recovery | New instance can provide a fresh boundary | Needs health checks and recovery policy |
| Coordination | Track creation, exit, and collection | Track task completion separately from process lifetime |
| Capacity | Too many concurrent processes can consume resources | Needs bounded work admission and lifecycle ownership |

These are design trade-offs, not benchmark results. Do not claim that one model is universally faster or more secure. Detailed worker-pool construction, concurrency and resource accounting are deferred.

### 10.2 Example: startup amortization (paper model)

Assume three sequential tasks, each requiring 4 ms of useful work, with 2 ms of startup per fresh worker. Ignore all other costs and assume one reusable worker can execute the three tasks with only one startup.

- Fresh-worker model: `3 × (2 + 4) = 18 ms`.
- Reused-worker model: `2 + 3 × 4 = 14 ms`.
- Modeled elapsed difference: `18 − 14 = 4 ms`.

The assumptions exclude queueing, cleanup, cache effects, failures, isolation and state reset. Do not infer actual savings from these invented values. A reused process can finish several tasks without exiting; therefore, job completion and process exit cannot always be treated as the same event.

### 10.3 Downstream applications (awareness)

| Discipline | Why the lifecycle matters |
|---|---|
| Software and backend engineering | Application startup, worker readiness, exit handling and validation of responses. |
| Data engineering | Pipeline coordinators distinguish finished subprocesses from complete, valid and durable datasets. |
| DevOps, SRE and platform engineering | Service managers and orchestration systems track workload health, restart policy and cleanup. Process existence alone is insufficient. |
| Machine learning and MLOps | Training or evaluation jobs report termination; separate checks verify metrics, model artifacts and reproducibility. |
| Generative AI and AI infrastructure | Model-serving workers may take time to load weights; creation success is not model readiness. Resource reuse requires controlled lifecycle management. |
| Agentic AI engineering | An action executor must distinguish process termination, reported status and completion of the requested business action. Blind retries may duplicate effects. |

Readiness, graceful termination protocols, retries and supervisor configuration require additional knowledge and will be covered later. Do not implement them in this lesson.

## 11. Common mistakes and misconceptions

| Mistake | Correction |
|---|---|
| A process exists only when executing CPU instructions. | Ready or waiting executions can still be alive. |
| Every launch succeeds and creates a new process. | Creation may fail or a request may reuse an existing process. |
| Parent always waits immediately. | The parent may do other work and collect later. |
| A stopped or sleeping process is a zombie. | A zombie in the ordinary Unix-like model has already exited. |
| Status collection restarts the child. | It retrieves a record; terminated execution does not resume. |
| Windows retained process handles are Unix zombies. | Their mechanisms and ownership rules differ. |
| Exit code 7 necessarily means a crash. | A program can deliberately return 7 normally. |
| Any wait return value is the exit code. | Identity, wait result and encoded status are distinct. |
| Bash status 143 always proves signal 15 termination. | The number alone can also reflect an ordinary exit value; decode a suitable status record when available. |
| Exit 0 proves output correctness and durable storage. | Independent result and persistence evidence may be needed. |
| CPU time equals launch-to-exit duration. | Wall time includes waiting and other delays; CPU accounting has its own semantics. |
| A known PID authorizes process control. | Identity and authority are different; never control arbitrary PIDs. |
| A missing exit-status field is zero. | Record unavailable information as UNKNOWN. |

## 12. Independent knowledge assessment and mastery gate

Answer the following closed-notes questions. Draw diagrams independently and show all calculations. Use the key only afterward.

1. What are four OS responsibilities when preparing a process, and why might creation fail?
2. Draw the ready/running/waiting loop and ordinary exit; label dispatch and I/O completion. Can an exited process resume as the same execution?
3. Explain why a parent can perform work while its child runs and collect status later.
4. Distinguish a waiting process, a Unix-like zombie and a Windows retained terminated process object.
5. A child normally exits with code 7; the application contract defines 7 as failure. Is it a crash? What is the parent entitled to conclude?
6. A wait record explicitly indicates signal-caused termination. Should the normal-exit extraction be used? Why might a shell's numeric representation alone be ambiguous?
7. A worker exits with zero but an expected result of 25 is actually 24. Is the task successful? Does OS cleanup establish durability?
8. Fresh case: launch 1.2 s; stop request 5.4 s; exit 6.1 s; status collection 6.3 s. Calculate lifetime, request-to-exit and exit-to-collection durations, and verify launch-to-collection by addition.
9. A previously used PID appears with a new start identity. What can you infer, and why must you not control it from that number alone?
10. Name the information needed to label a duration as an observation, and explain what to do if the exit timestamp or status is inaccessible.

### Assessment key

1. Examples: validate request, establish identity, prepare address space/resources, prepare execution state and admit execution; creation can fail from authorization, incompatibility or resource availability.
2. Running may return to ready or wait; completion can make a waiting unit ready; dispatch selects it; ordinary exit ends execution. No resumption of that ended execution.
3. Parent and child lifetimes are distinct; creation need not block until completion, and appropriate status collection can occur later.
4. Waiting is live but not currently eligible under the model; zombie is an exited child awaiting status collection in the ordinary Unix model; Windows object retention depends on handles/references and is not Unix zombie semantics. Neither terminated case is runnable.
5. Ordinary reported failure under its contract, not necessarily a crash. Result verification is separate.
6. No; interpret the signal-termination fields. Numeric shell conventions can collide with deliberate normal exit codes.
7. No: output fails the check. OS resource reclamation does not prove durable persistence.
8. `6.1 − 1.2 = 4.9 s`; `6.1 − 5.4 = 0.7 s`; `6.3 − 6.1 = 0.2 s = 200 ms`; `6.3 − 1.2 = 5.1 s = 4.9 + 0.2 s`.
9. Given the stated distinct start identity, the old PID has been reused for a different execution in the same scope; a numeric identifier is not authorization. Verify ownership and use sample-only analysis if uncertain.
10. Date, platform/tool, owned verified identity, measurement time origin, event labels, units, raw evidence, method and limitations. Record unavailable details as UNKNOWN; do not invent them or substitute sample values as observations.

### Mandatory gate — all criteria must score 2

Use the module's 0–2 rubric: 0 = unable or incorrect; 1 = guided or partial; 2 = independent correct explanation and reproducible evidence. No averaging away a failed mandatory criterion. A reading checklist is not proof of mastery.

| Criterion | Evidence required for score 2 | Remediation if below 2 |
|---|---|---|
| L06-G1 — lifecycle | Independently draw initialization, ready, running, blocked loop, exit and status collection; correctly label all transitions and distinguish retained record from execution. | Redraw using a fresh read-completion scenario; revisit L04–05. |
| L06-G2 — termination classification | Correctly classify all four independent cases E1–E4; distinguish signal termination, normal failure and pending status; explain Unix/Windows retention difference. | Review §5–6 and create four different fictional cases. |
| L06-G3 — outcome | Independently explain why zero is not proof of correctness/durability; provide a valid output check and separate persistence question. | Review §6.4 and storage Module 06; choose a new expected result. |
| L06-G4 — duration/status evidence | Produce controlled or supplied run record, correct durations with units, independent arithmetic check, explicit status interpretation and provenance; record unknown fields honestly. | Recalculate using fresh ordered timestamps; check common time origin and identity. |
| L06-G5 — safety and ownership | State why PID alone cannot authorize control, choose safe route, describe stop/cleanup and redact evidence; no fabricated observations or unsafe actions. | Review safety rules; use paper only until cleared. |

All five must reach 2 independently. The normal/abnormal distinction, no proof from zero, and ownership/evidence integrity are mandatory. If you have already read a key, use a fresh equivalent case with changed times, output values and status codes for your retest. Do not claim a memorized answer is independent evidence. Record a safety or integrity violation as a failed gate even if all arithmetic is correct.

## 13. Learning record and handoff

In [learning-notes.md](learning-notes.md), record a dated L06 entry with your own definitions, the lifecycle diagram, at least one duration calculation with an independent check, one exit-status decision table, one misconception and its correction, evidence label and source ID/section in the separate module source register, a limitation, and remediation if necessary. The module roadmap's relevant source IDs are R01, R05, R09 and R10; record the actual source/section you consulted in your notes. No source reading or live exercise is implied by this lesson alone.

Preserve the original G fixture; record its lifetime-counter limitation separately. Mark `live tool competency: exercised` only if actually completed under the authorized route, otherwise `not exercised`. Link your actual evidence and distinguish predictions from observations. Do not fabricate a start time, CPU measurement, code or cleanup result.

**Next lesson:** [07-threads-and-process-resource-sharing.md](07-threads-and-process-resource-sharing.md). Having understood a process's lifetime, you will examine what its threads share and which execution-state elements belong to each thread. Later revisit L06 after L16 to clarify creation versus image replacement, and after L13–14 to connect graceful termination and supervision. Do not advance your learning until the current core gate is satisfied.
