# Practice Questions — Module 08: Operating Systems and Process Management

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/` (Stage 0)  
**Category:** `C03-Operating Systems, Runtimes and Virtualization/`  
**Module:** `08-Operating-Systems-and-Process-Management/`  
**File:** `practice-questions.md`  
**Version:** 1.0 — formative assessment and remediation reference  
**Learner status:** Not assessed.

## 1. Purpose and assessment contract

This question bank checks understanding across all eighteen theoretical lessons. It is a learning tool, not a substitute for the independent lesson gates, the guided and independent laboratories, project acceptance or the final module mastery check. Begin using the relevant pair of questions after each lesson; revisit the complete bank during the exit phase. The final assessment uses separate inputs and is not reproduced here.

### 1.1 Three levels of formative assessment

| Level | What you demonstrate | Evidence of understanding |
|---|---|---|
| Foundation | Define, distinguish, label and diagram | Explain concepts in your own words and draw correct boundaries |
| Application | Calculate, simulate and trace | Show inputs, assumptions, units, intermediate states and independent checks |
| Integration | Diagnose, compare and make bounded engineering decisions | Explain mechanisms, trade-offs, limitations and safe actions |

The levels describe the dominant task, not relative importance. A correct numerical result with incorrect assumptions is not a correct answer. A statement reproduced from memory without an explanation is not independent mastery. A calculator and paper are sufficient for all questions in this file; no code execution or live process intervention is required.

### 1.2 How to use this bank

1. Read the paired lesson and attempt its independent practical gate at the appropriate point in the study sequence. Close the reference answers and make a first attempt on paper or in your private learning notebook. Record the date, question IDs and assumptions.
2. For a diagram, identify ownership, direction of operations, privilege boundaries and any explicitly modeled event. For a trace, write every relevant state change; use half-open time intervals `[start,end)` and label units.
3. For calculations, write the formula before substitution. Check conservation, capacity, units, identity and whether assumptions allow the formula. For a diagnostic question, separate the observation from the hypothesis and specify an authorized next check.
4. Consult the reference explanations only after committing your answer. Record discrepancies; do not erase the original attempt. Remediate using the linked lesson and complete a new question with changed inputs or context.
5. Record a result for each question and the separate practical gate. Both questions for each topic must be correct independently after remediation. Repeat any incorrect or only guided explanation with a fresh problem. Do not proceed solely on a high aggregate count.

Use the [learning notes](learning-notes.md) for the actual learner record, the [module README](README.md) for the study sequence and [laboratory README](Labs/README.md) for the safety contract. Complete the [project acceptance contract](Projects/project-acceptance-criteria.md) separately. The [final module review](module-review-and-mastery-check.md) remains reserved until its entry requirements are satisfied.

### 1.3 Safety and evidence

All data and hypothetical actions here are SAMPLE or MODEL, not observations. Derived results are CALC. An actual permitted observation belongs in a separate OBS record with tool, version, identity, time, units and scope. FACT requires a documented source in the learner's notes; UNKNOWN is the correct label for unavailable evidence; DESIGN denotes an instructional choice. Keep evidence redacted and retain original inputs. Do not invent a process identifier, tool result or successful cleanup.

Use paper only for scheduling, race, deadlock, synchronization, IPC and process-control questions. Do not send signals, change services or priorities, run stress workloads, execute process-creation experiments or inspect unrelated process data to answer questions. Where a question asks for a safe action, describe the action, do not execute it. If revisiting the separate authorized laboratory, use its seven-condition preflight, disposable owned sample, normal exit and workload/time limits; no forced termination, escalation or repeated interruption. Missing authorization or tooling means select the paper route. Safety and evidence integrity remain mandatory regardless of question accuracy.

## 2. Topic-to-question study map

The 36 original questions are retained, two per lesson. The level assignments below are instructional classifications. The practice bank covers O01–O09 directly; O10 is demonstrated through evidence integrity, safe decisions and the independent practical gates, not merely question recall.

| Lesson and remediation reference | Questions | Level of first / second | Primary check |
|---|---|---|---|
| [L01](01-what-an-operating-system-does.md) | Q01, Q02 | Foundation / Application | OS responsibilities and abstraction |
| [L02](02-windows-linux-macos-and-unix-like-systems.md) | Q03, Q04 | Foundation / Integration | OS ecosystems and compatibility |
| [L03](03-kernel-user-space-and-privilege-modes.md) | Q05, Q06 | Foundation / Integration | Protection and authorization |
| [L04](04-system-calls-and-hardware-access.md) | Q07, Q08 | Foundation / Application | API and syscall boundaries |
| [L05](05-programs-executables-processes-and-process-identifiers.md) | Q09, Q10 | Foundation / Integration | Process identity and reuse |
| [L06](06-process-creation-lifecycle-and-exit-status.md) | Q11, Q12 | Application / Integration | Lifecycle and result validation |
| [L07](07-threads-and-process-resource-sharing.md) | Q13, Q14 | Foundation / Application | Thread state and resource sharing |
| [L08](08-process-states-scheduling-and-context-switches.md) | Q15, Q16 | Foundation / Integration | Scheduling states and switch costs |
| [L09](09-preemptive-scheduling-priorities-and-fairness.md) | Q17, Q18 | Application / Application | FCFS and RR metrics |
| [L10](10-concurrency-versus-parallelism.md) | Q19, Q20 | Application / Integration | Concurrency and parallel work |
| [L11](11-race-conditions-locks-and-deadlock-intuition.md) | Q21, Q22 | Application / Integration | Lost updates and progress failures |
| [L12](12-interprocess-communication-pipes-shared-memory-and-sockets.md) | Q23, Q24 | Application / Integration | IPC byte accounting and design choice |
| [L13](13-signals-and-graceful-termination.md) | Q25, Q26 | Foundation / Application | Cooperative shutdown and latency |
| [L14](14-services-daemons-and-background-jobs.md) | Q27, Q28 | Foundation / Integration | Service identity and supervision |
| [L15](15-process-inspection-task-manager-and-system-monitor.md) | Q29, Q30 | Application / Application | CPU and resident memory interpretation |
| [L16](16-process-creation-fork-exec-wait-and-spawn.md) | Q31, Q32 | Application / Integration | Process creation and status |
| [L17](17-mutexes-semaphores-condition-variables-and-atomic-operations.md) | Q33, Q34 | Application / Integration | Synchronization and logical invariants |
| [L18](18-monolithic-microkernel-and-modular-kernel-architecture.md) | Q35, Q36 | Foundation / Integration | Kernel responsibility placement |

## 3. Original formative questions — attempt before opening the key

The following table preserves the roadmap question wording and IDs. Use the assumptions in Section 4 for ambiguous cases. Write a complete response to each question; where a question references a lesson, reconstruct the model independently instead of copying its diagram. The question IDs do not imply a sequence of native OS operations.

| ID | Question |
|---|---|
| Q01 | Name six OS responsibilities and explain one abstraction. |
| Q02 | Draw an editor/file-read request through the OS; why can a device wait release CPU for another task? |
| Q03 | Distinguish Linux kernel, Ubuntu distribution, Windows and macOS user environments. |
| Q04 | Why can two x86-64 executables for different OSs be incompatible? |
| Q05 | Distinguish user-space address domain, privilege mode and account privileges. |
| Q06 | Does an administrator's editor run all instructions in kernel mode? Explain. |
| Q07 | Distinguish API, library, syscall and CPU instruction; give an operation not requiring a syscall. |
| Q08 | Read requests 10 bytes with 4 remaining in a simple regular-file case. What count can return? Why might read not access disk? |
| Q09 | Explain why one program may have several PIDs and one PID may appear later for another process. |
| Q10 | A process has 3 threads; how many separate processes does that establish? Why is one window not one PID? |
| Q11 | Draw process creation→ready→running→blocked→ready→exit and status collection. |
| Q12 | Normal exit code 0 but wrong output; is application correctness established? |
| Q13 | Name four process-wide resources and three per-thread execution state items. |
| Q14 | 7 runnable native threads, 4 logical contexts; at most how many execute at once in simple model? |
| Q15 | Distinguish ready, running and blocked; interpret Linux R vs educational running. |
| Q16 | Does a kernel entry always switch threads? Name two switch overhead types. |
| Q17 | A arrives 0 needs 3 ms, B arrives 1 needs 2 ms; FCFS timelines and all T,W,R. |
| Q18 | Same data RR q=2, arrival before requeue; compute timeline and T,W,R. Compare B response. |
| Q19 | Independent 4 and 4 ms jobs on one vs two identical contexts; elapsed and ideal speedup. |
| Q20 | Two active tasks overlap lifetimes but share one CPU; is that proof of parallel execution? |
| Q21 | Two read-increment-write operations on X=7 interleaved as L11; possible lost update vs serialized result. |
| Q22 | Four deadlock conditions and one way to break cycle; distinguish starvation/livelock. |
| Q23 | A pipe gets 3 bytes, reader consumes 2, writer closes last end. What is left and when EOF? |
| Q24 | Choose IPC for high-volume local shared buffer vs local request/response; why synchronization? |
| Q25 | Compare SIGTERM and SIGKILL in POSIX-like systems. Does a SIGTERM request guarantee cleanup? |
| Q26 | Stop request at 5 s, exit at 8.2 s. Calculate latency and choose safe owned-sample action. |
| Q27 | Compare a supervised service, daemon and one-off background job. |
| Q28 | Supervisor restarts after exit; same service name implies same PID? Can you stop a low-CPU security service? |
| Q29 | Over 2 s, process CPU time rises by 3 s, N=4. Compute both ratios. |
| Q30 | RSS 20480→24576 KiB, same process; change in MiB? Can leak be diagnosed? |
| Q31 | Fork parent 700 creates child 701; child execs. Which PID after successful exec? What if fork fails? |
| Q32 | What does wait return vs child exit code? Compare CreateProcess. |
| Q33 | Semaphore initialized 2: two acquisitions, third attempt waits, one release then third obtains. Free counts? |
| Q34 | Consumer notified but queue empty. What does it do? Why do separate atomic check and decrement fail? |
| Q35 | Draw monolithic vs microkernel service placement; compare fault isolation and communication. |
| Q36 | Why is a loadable kernel module not a microkernel? What does hybrid classification miss? |

## 4. Calculation and modeling contract (permitted formula sheet)

Use these definitions during application practice. If attempting a closed-notes retest, reconstruct them first. This section does not contain completed question answers.

| Quantity | Meaning and units | Formula or check |
|---|---|---|
| A | Arrival time, ms | Job becomes eligible in model |
| B | Total CPU burst, ms | Sum of CPU execution intervals |
| S | First dispatch time, ms | First time actually executing |
| C | Completion time, ms | End of last CPU interval |
| T | Turnaround, ms | C − A |
| W | Ready waiting, ms | T − B only with no blocked time and the stated no-overhead model; otherwise account for actual intervals |
| R | Response time, ms | S − A |
| Δc | Change in cumulative CPU counter, CPU-s | Final counter minus initial counter |
| Δt | Wall elapsed time, s | Positive time difference |
| N | Available logical execution contexts | Fixed positive integer for this model |
| U1 | One-context-equivalent CPU usage, % | 100 × Δc / Δt |
| UN | Whole-capacity time ratio, % | 100 × Δc / (N × Δt) |
| RSS change | Resident memory change, MiB | (Final KiB − initial KiB) / 1024 |
| Stop latency | Request-to-exit elapsed seconds | Exit time − request time |
| Ideal speedup | Dimensionless ratio | Serial elapsed time / parallel elapsed time |
| F, H, K | Free permits, held permits, modeled capacity | F + H = K with balanced protocol |
| Q | Buffered bytes | Total accepted bytes − total returned bytes, assuming initially empty and no discarded bytes |

**Scheduling:** Q17–18 assume one logical context, deterministic arrivals and CPU bursts, no I/O, no blocking, no switching cost and arrivals processed before requeue at a quantum boundary. RR means Round Robin; FCFS means First-Come, First-Served. All timelines use milliseconds. CPU demand is conserved; the final completion time equals total busy plus idle time under this model. A scheduling state is not a CPU-utilization measurement.

**Read and pipe:** Q08 assumes an authorized ordinary regular file, a positive requested count, no competing offset changes, no error, and all four remaining bytes available to read. The expected simple-model count is not a general guarantee against short reads. Q23 assumes an initially empty pipe, successful write of three bytes, successful read of two, a positive subsequent read, all write references closed and an open read endpoint. Do not assume reads return message boundaries.

**Concurrency and resources:** Q14 counts modeled simultaneous native execution slots, not throughput. Q19 assumes identical contexts, independent jobs ready at zero and zero overhead. Q21 uses a paper-level read/compute/write interleaving, not a claim about the behavior of an unsynchronized native-language data race. Q29–30 assume verified same process identity, compatible counters and fixed capacity where stated; reject negative deltas, incompatible metrics and identity changes. Resident memory is a gauge, not accumulated allocation. Q33 uses an abstract balanced permit protocol with a release then a successful acquisition represented as separate events; a concrete implementation may transfer a permit directly.

**Platform context:** Linux, macOS and Windows are not interchangeable. Q25, Q31–34 use the specified POSIX-like or abstract model; Windows comparisons are at API/architecture awareness level. PID scope and reuse matter. Do not infer successful cleanup or business correctness from an exit status. The theoretical kernel models in Q35–36 are simplified service-placement models, not a universal performance ranking.

## 5. Reference answers — only after independent attempt

<details>
<summary>Open worked solutions Q01–Q36 after completing your first attempt.</summary>

These are model/reference solutions, not observed evidence. A semantically equivalent diagram or explanation is valid if it satisfies the mechanism, assumptions, units and safety requirements. For each question, the final sentence gives a check to perform before marking your work correct.

### L01 — Operating system responsibilities

**Q01 — Six responsibilities and abstraction.** The OS schedules execution, manages memory, coordinates devices and I/O, manages files and storage, enforces protection and authorization, and manages program/process execution. A file provides a named logical byte-oriented object without the application tracking physical disk sectors. The abstraction does not remove permissions, capacity limits, latency or durability requirements. Check that six distinct responsibilities and one concrete abstraction are present.

**Q02 — Editor request and blocking.** A user-space editor asks a file API for bytes. A library may satisfy a buffered request locally; if kernel service is required, an authorized syscall enters the kernel, which checks the descriptor and access context, then obtains bytes from cache or initiates I/O through a driver. On a cache miss requiring a wait, the calling thread can block; the scheduler may dispatch a ready thread on the freed context. A device completion can make the blocked thread ready, but does not guarantee immediate dispatch. The result returns through the appropriate interface.

```text
Editor (user space) -> file API / library
                         | syscall if needed
-------------------------| protection boundary -------------------
                         v
Kernel validation -> file/cache subsystem -> driver -> device
                         | cache hit              | wait/completion
                         +------ result ----------+
Scheduler: blocked caller -> ready after event -> running on dispatch
```

Check that the device path is optional and that blocked is not synonymous with ready or immediately executing.

### L02 — Operating system families

**Q03 — Kernel versus distribution and ecosystem.** Linux is a kernel; Ubuntu is a distribution combining a Linux kernel with user-space libraries, tools, packaging and configuration. Windows provides a different OS ecosystem based on the NT architecture; macOS provides the Darwin/XNU-based ecosystem plus its own user environment and frameworks. A kernel is not the complete installed OS. These systems implement similar categories of services but differ in executable loaders, APIs, configuration and management mechanisms. Check that Ubuntu is not treated as a separate kernel architecture and that macOS is not called a Linux distribution.

**Q04 — Compatibility.** A common x86-64 instruction set allows the processor to decode suitable instructions; it does not guarantee the executable's file format, ABI, dynamic linker, libraries or system-call/API contracts match the host OS. For example, native Windows PE and Linux ELF binaries can target the same ISA but need different loading and runtime contracts. Compatibility layers or virtualization may provide a different environment; they are not automatic ISA compatibility. Check at least two non-ISA factors.

### L03 — Privilege and address domains

**Q05 — Three distinct dimensions.** An address space is a mapping and protection domain for virtual addresses. CPU privilege mode constrains which instructions and resources the executing context may access. Account privileges are OS-level credentials and permissions evaluated when requesting resources. A privileged user can request authorized operations through OS interfaces, but this does not grant unrestricted execution of CPU privileged instructions. A user process can be isolated even from another process running under the same account. Check that account privilege, mode and mapping are separately labeled.

**Q06 — Administrator editor.** No. Ordinary application instructions still generally execute in user mode. An authorized request can cause kernel code to execute in a privileged mode and return a result. The requesting account may influence access checks; it does not make the application's ordinary instructions kernel code. Check that elevated OS authorization is not identified with CPU mode.

### L04 — System calls

**Q07 — Four layers.** An API is a contract available to software; a library implements callable routines, some entirely in user space. A syscall is a controlled entry to an OS service. A CPU instruction is a hardware-defined operation executed by a context; an integer addition on values in registers needs no syscall. A library routine can use zero, one or several system calls. A system call need not change the scheduled thread. Check that an API call is not automatically a syscall.

**Q08 — Short read.** The simple model yields four bytes, not ten. Requested count = 10 B; available = 4 B; min(10,4) = 4 B. If the bytes are returned successfully and no other changes occur, the offset advances by four; a later positive read at EOF returns zero in the regular-file model. Real interfaces can return fewer bytes or an error; the program must inspect the actual count and distinguish EOF from error. A file cache can supply bytes without a new physical disk read. Check actual-return-count reasoning rather than assuming requested count equals delivered count.

### L05 — Processes and identifiers

**Q09 — One image, several instances.** A program is executable code/data; launching it twice may create separate process identities and address spaces. PIDs identify processes only within a scope and lifetime. After exit and relevant OS lifetime handling, the identifier can be reused. In a monitoring series, require matching scope and start identity in addition to PID. A changed or unknown identity invalidates a cross-row delta. Check that a repeated number is not treated as proof of continuity.

**Q10 — Threads and windows.** Given one process with three threads, the description establishes one process and three threads in it, not three separate processes or three physical CPU cores. A process can own no windows, one window or several; an application may involve multiple processes and windows. Grouped UI rows are not automatically native process counts. Check that you distinguish the given process from the number of processes elsewhere in the system, which is unknown.

### L06 — Lifecycle and exit status

**Q11 — Lifecycle.** A possible educational trace is:

```text
create -> ready -> running -> blocked (await event)
running -- preempted ---------> ready
blocked -- event completion --> ready
ready   -- dispatched --------> running
running -- finishes ----------> exit -> parent collects child status
```

Read the preemption path as running to ready; a blocked thread returns to ready when the event occurs. Dispatch is required to run it again. An executing task can exit without blocking; the diagram is one possible route. In a POSIX-like child model, exit and status collection are separate lifecycle events; collection need not coincide with actual exit. Check the state transitions and do not draw blocked directly to running as a guaranteed consequence of completion.

**Q12 — Status versus correctness.** Normal exit code zero commonly indicates success under an application convention. Wrong output contradicts the desired outcome even if the process exits normally. Verify output content, completeness and any required persistence separately. A successful status alone cannot prove durable writes, correct computation or completed downstream work. Check that termination classification, application result and durability remain separate.

### L07 — Threads and shared resources

**Q13 — Shared and per-thread state.** Four process-wide examples: address space/mappings, executable code, heap, open file descriptor table in the conventional POSIX thread model. Three per-thread examples: program counter, register state and execution stack; thread-local storage is another thread-specific facility. The stack is logically associated with a thread but mapped within the shared address space, not automatically protected from every other thread. Check that shared code and heap are not claimed to be private per thread.

**Q14 — Execution capacity.** With seven runnable native threads and four available logical contexts, at most min(7,4) = four can execute simultaneously in the simple model. Others may wait ready; scheduling and blocking change assignments over time. SMT contexts may share physical execution resources, so four simultaneously scheduled threads do not establish fourfold throughput. Check that the bound refers to the available contexts, not all threads or physical cores.

### L08 — States and context switching

**Q15 — Ready, running, blocked.** Ready means eligible but not currently executing; running means executing on a context; blocked means unable to continue until an event or resource condition changes. The procps-style Linux `R` state includes runnable and running tasks; a single observation does not distinguish them or prove simultaneous execution. Check that blocked time is not CPU time and that a snapshot is not an interval trace.

**Q16 — Mode change versus context change.** No. The current thread may enter the kernel for a syscall and return without switching to another thread. A switch can incur direct work such as register save/restore and scheduler selection, plus indirect effects such as cache or translation locality losses. Not every switch causes a full TLB flush; actual costs depend on architecture and implementation. Check that privilege transition and scheduling transition are separately defined.

### L09 — Scheduling calculations

**Q17 — FCFS.** A arrives at 0 ms with B_A = 3 ms. B arrives at 1 ms with B_B = 2 ms. At time zero only A is eligible; at time one B joins the ready queue; A finishes at three, then B runs to completion at five.

```text
FCFS: 0       3     5 ms
      |   A   |  B  |
```

| Job | Arrival | Burst | First start | Completion | T | W | R |
|---|---:|---:|---:|---:|---:|---:|---:|
| A | 0 | 3 | 0 | 3 | 3 | 0 | 0 |
| B | 1 | 2 | 3 | 5 | 4 | 2 | 2 |

All table times are ms. For B, T = 5 − 1 = 4; W = 4 − 2 = 2; R = 3 − 1 = 2. A has no waiting. The CPU serves 3 + 2 = 5 ms and has no idle time. Independent check: B waits in [1,3); A never waits. Mean W = 1 ms and mean R = 1 ms. Check both per-job rows, not only the total.

**Q18 — Round Robin.** Quantum = 2 ms. A executes [0,2), with one ms remaining; B has arrived and is ahead of the requeued A. B executes [2,4) and finishes. A executes [4,5) and completes.

```text
RR:   0     2     4   5 ms
      |  A  |  B  | A |
```

| Job | Arrival | Burst | First start | Completion | T | W | R |
|---|---:|---:|---:|---:|---:|---:|---:|
| A | 0 | 3 | 0 | 5 | 5 | 2 | 0 |
| B | 1 | 2 | 2 | 4 | 3 | 1 | 1 |

A waits [2,4), B waits [1,2); total wait = 3 ms and mean W = 1.5 ms. B's response improves from 2 ms to 1 ms, while A's turnaround increases from 3 ms to 5 ms. Mean response improves from 1 to 0.5 ms. FCFS has one inter-job switch and RR has two under a convention excluding initial dispatch and final exit. Both conserve 5 ms of CPU work with no idle time. Zero overhead is an assumption, not a universal result; a real workload may favor another policy. Check queue order, service conservation and every metric.

### L10 — Concurrency and parallelism

**Q19 — Ideal independent jobs.** With two 4 ms jobs on one context, elapsed time = 8 ms. On two identical contexts, both start at zero and finish at 4 ms, so elapsed time = max(4,4) = 4 ms. Ideal speedup = 8/4 = 2×. Total work is 8 CPU-ms in both cases. If the second depends on the first, the simple two-context model also needs 8 ms. Real synchronization, contention, overhead and differing hardware may reduce speedup. Check the difference between elapsed time and aggregate CPU work.

**Q20 — Overlap is not simultaneous execution.** No. On one context, A can begin, yield or block, then B can run before A finishes. Their lifetimes overlap, but their executed intervals do not overlap on that context. This is concurrency, not proof of parallel computation. Separate time intervals or other appropriate execution evidence are necessary to support parallel-execution claims. Check that overlapping lifetimes, readiness and executing intervals are not conflated.

### L11 — Race conditions and deadlock

**Q21 — Lost update.** In the educational interleaving, both actors read X=7, compute 8 privately, and independently write 8. Two successful writes leave X=8 rather than the expected 9.

| Event | Actor A local | Actor B local | Shared X |
|---|---:|---:|---:|
| Initial | — | — | 7 |
| A reads | 7 | — | 7 |
| B reads | 7 | 7 | 7 |
| A computes | 8 | 7 | 7 |
| B computes | 8 | 8 | 7 |
| A writes | 8 | 8 | 8 |
| B writes | 8 | 8 | 8 |

With the whole read-compute-write sequence protected by a common mutex, one actor increments 7→8 and the other 8→9. A correctly specified atomic read-modify-write increment may also meet the simple counter invariant. A lock around only the final write is insufficient. The interleaving is an abstract trace, not an execution guarantee for a native-language data race. Check that the protected final value is 9 for both actor orders.

**Q22 — Progress failures.** The classic four necessary deadlock conditions are mutual exclusion, hold-and-wait, no preemption of the held resource, and circular wait. Example: A holds L and requests M; B holds M and requests L. Requiring all participants to acquire resources in a consistent global order can prevent that cycle if all relevant acquisition paths obey the rule. Starvation means a participant is repeatedly denied progress while others may progress; livelock means participants continue reacting without useful progress. Deadlock means a set cannot progress because of its dependency cycle in this model. Check that breaking a condition prevents the modeled deadlock but does not prove fairness or absence of all failure modes.

### L12 — IPC

**Q23 — Byte ledger.** Initially zero bytes. Three bytes accepted → three buffered. Two consumed → one buffered. Closing the last write reference does not discard that byte; a positive read can drain it. A subsequent positive read on the empty pipe with all writers closed returns zero (EOF) in the POSIX pipe model. An empty pipe with a writer reference still open is different: a blocking read may wait. Check that total accepted bytes = total delivered bytes + remaining bytes, and that EOF requires closure and draining, not simply an empty buffer.

**Q24 — Mechanism selection.** Shared memory is a plausible choice for high-volume local shared buffers because participants can map the same region and avoid some copying. They must coordinate ownership, visibility, readiness, bounds and lifetime; the mapping alone does not provide an application protocol. A local socket is a plausible choice for request/response between local endpoints; define framing, backpressure, permissions and failure behavior. Pipes may be simpler for a unidirectional stream. Benchmarking and workload constraints determine the actual best choice. Check that no mechanism is claimed universally fastest and that shared-state synchronization is explicit.

### L13 — Signals and termination

**Q25 — TERM versus KILL.** In POSIX-like systems, SIGTERM conventionally requests termination and may have default termination action or a supported handler/ignore disposition. On Linux SIGKILL cannot be caught, blocked or ignored. A TERM request alone does not prove the process received it, cooperated, completed cleanup, exited or persisted output. Forced termination offers no ordinary application cleanup guarantee. Platform-specific Windows console and service events are not equivalent to universal POSIX signals. Check the difference between request, delivery and observed outcome; no action is authorized by this conceptual question.

**Q26 — Stop latency and safe action.** 8.2 s − 5 s = 3.2 s. This is elapsed request-to-exit latency, not CPU time or time spent solely on cleanup. For a known disposable owned sample in an authorized lab, normal app closure or the approved helper's auto-exit is preferred; the specific helper allows one Ctrl+C in its own foreground terminal under the lab rules. If identity, authorization or response is uncertain, stop sampling, document and seek authorized help; never target an arbitrary PID or force a stop. Check units and the safe-action boundary.

### L14 — Supervision and background work

**Q27 — Roles.** A supervised service provides functionality with a manager or supervisor responsible for lifecycle actions under configured policy. A daemon is a Unix-like background-service convention; it may be managed, on demand or long running. A one-off background job may execute and exit without a persistent supervisor. None of these labels alone determines privilege, readiness, survival after logout or native scheduling policy. Check that a service definition is not confused with a process identity.

**Q28 — Restart identity and safety.** No. A service can retain its definition/name while a replacement process has a different identity and perhaps a different PID. A PID can also be reused, so verify start identity. The new worker's existence does not establish readiness or recovery of accepted work. Low CPU use does not justify stopping a security or essential service: it may be waiting normally and still be critical. Record a permitted observation or ask an authorized operator. Check the distinction between low measured resource use and operational importance.

### L15 — Process inspection

**Q29 — Two CPU ratios.** Δt = 2 s, Δc = 3 CPU-s, N = 4. U1 = 100 × (3/2) = 150%. UN = 100 × 3/(4×2) = 37.5%. Capacity is 8 CPU-s; 3 is within the stated capacity. Cross-check: 37.5% of 8 CPU-s = 3 CPU-s. The average execution-context equivalent is 1.5; that does not specify which threads ran, their exact overlap, instructions per second or the native UI's normalization. Check that 150% is legitimate for the one-context-equivalent ratio but not the whole-capacity ratio here.

**Q30 — RSS.** Initial = 20480/1024 = 20 MiB; final = 24576/1024 = 24 MiB; change = 4096/1024 = +4 MiB. This is a 20% increase relative to initial RSS, not proof of a memory leak. Possible explanations include cache warming or newly resident pages; a leak diagnosis requires suitable further evidence and comparable metrics. Shared pages can contribute to RSS; summed RSS is not necessarily unique physical memory. Check binary units and identity before interpreting.

### L16 — Creation and image replacement

**Q31 — Identity.** Successful fork creates a child 701 from parent 700; parent receives child PID, child receives zero in the fork return model. Successful exec replaces the child's image while keeping its PID 701. Fork failure returns −1 to the caller in the POSIX model and creates no child; the caller must handle the error rather than wait for a nonexistent new child. A failed exec normally returns an error to the old image; rare unrecoverable cases are outside this question. Check that fork is creation and exec is replacement, not another child creation.

**Q32 — Status handling.** A successful termination-status collection with wait/waitpid returns the relevant child PID; the encoded status is separately interpreted to determine normal exit and code or signal termination. A nonblocking wait with no ready state or an error requires separate handling. Windows CreateProcess creates a new process and primary thread and returns information including handles; an appropriate handle-based wait and exit-code query are distinct operations. Close owned handles through authorized program logic in later study, not this exercise. No decoded status alone proves application correctness. Check that child identity, API return, encoded status and application exit code are not equated.

### L17 — Synchronization primitives

**Q33 — Permit accounting.** Under the specified balanced sequential model:

| Operation | Free F | Held H | Pending third request |
|---|---:|---:|---|
| Initialize | 2 | 0 | No |
| First obtains | 1 | 1 | No |
| Second obtains | 0 | 2 | No |
| Third attempts and waits | 0 | 2 | Yes |
| One release | 1 | 1 | Yes |
| Third obtains | 0 | 2 | No |

Free counts 2→1→0→0→1→0. F+H=2 each row. Waiting alone is not acquisition; some implementations represent wakeup and transfer differently. The capacity bound depends on balanced releases, not simply initializing an arbitrary semaphore to two. Check the invariant after every event.

**Q34 — Predicate and compound atomicity.** A condition-variable wait returns with the associated mutex reacquired in the usual POSIX contract. If the queue predicate is still false, the consumer waits again using the condition-variable operation, which releases the mutex as part of waiting. A notification may be spurious or another consumer may already have taken the item. Use a predicate loop rather than assuming a notification is a resource. Separate atomic reads and decrements can allow two actors to see available=1 and both reserve; the modeled result is −1 despite each primitive being indivisible. Protect the combined check-and-reserve with a common mutex or a suitable conditional atomic update protocol. Check that the resource invariant is maintained for the entire operation, not merely one access.

### L18 — Kernel architecture

**Q35 — Service placement and trade-offs.**

```text
Modular monolithic                  Microkernel teaching model
User: App A                         User: App A | File server | Driver server
     | syscall                         |         |             |
-----+-- privilege boundary ------- ---+---------+-------------+--
Kernel: scheduler, memory,           Kernel: core scheduling, address-space
        filesystem, driver modules          control, IPC mediation
     | hardware                        | hardware (authorized paths)
Hardware                            Hardware
```

The monolithic model places many services within the privileged domain; in-kernel interfaces may avoid some inter-domain communication. A defect in privileged code can affect more of the system. A microkernel model moves selected services into separate protection domains, which may improve containment, but introduces communication, coordination and recovery design requirements. Fault isolation does not guarantee restart success; actual performance depends on implementation, workload and configuration. Check where each service executes and avoid an unconditional speed/reliability ranking.

**Q36 — Modularity versus placement.** A loadable kernel module can execute in kernel mode with the same privileged fault domain as other kernel components. The term modular describes decomposition and loading/linking, not necessarily isolation. A microkernel design describes selected core mechanisms and the placement of other services outside the kernel. Hybrid is a broad label that does not determine exact service placement, communication contract, driver privilege, security boundaries or performance. Check the actual design, not the taxonomy alone.

</details>

## 6. Targeted remediation and fresh-input retests

The following eighteen supplementary retests are DESIGN: each assesses the same concepts as its original pair using a different scenario. They are not additional required curriculum files or replacements for the lesson-specific independent practical gates. Use the relevant row only after classifying an error and studying the linked lesson. If you have already read a retest answer, generate another bounded variation and independently verify it before attempting it. Keep the final summative fixture unused until the final review. No retest requires native system control.

| Error category | Typical symptom | Correction method and verification |
|---|---|---|
| Conceptual | Treating a process as a thread or kernel module as a protection domain | Redraw ownership and privilege boundaries from memory; explain a counterexample |
| Arithmetic | Incorrect turnaround, throughput or CPU ratio | Derive formula; recalculate independently; compare conservation or inverse calculation |
| Unit | Mixing ms and s or KiB and decimal kB | Write units at each operation, convert before calculating |
| Identity | Combining two different processes with the same PID | Check scope, time and start identity; reject the incompatible interval |
| Assumption | Ignoring quantum order, blocking or IPC endpoint lifetime | State initial conditions, event order and model limits; retrace |
| Safety | Proposing control of an unknown or essential process | Reject the action; state authorization, safe route and stop rule |
| Evidence | Calling sample values observed or claiming a test not run | Preserve provenance, relabel correctly, distinguish unknowns |
| Tool mismatch | Comparing two CPU or memory fields with different meanings | Check field semantics, version, window and denominator; withhold unsupported comparison |

### 6.1 Retest questions — independent attempt

| Retest ID | Target lesson | Fresh task |
|---|---|---|
| F01 | L01 | A photo viewer requests an image while its storage device is busy. Draw the cache-hit and cache-miss paths, name six OS responsibilities and explain the scheduling opportunity. |
| F02 | L02 | A native Linux executable is copied to a Windows machine with the same ISA. Explain why execution is not guaranteed, and distinguish kernel, distribution and complete OS. |
| F03 | L03 | Two ordinary applications run under the same administrator account. Does this alone allow either to read the other's private memory directly or execute privileged instructions? Explain mappings, CPU mode and authorization. |
| F04 | L04 | A regular file has 6 bytes remaining; an authorized positive read requests 11 bytes. Predict the simple-model count and the next read. Explain why arithmetic in a library may not need a syscall and why a cache hit may avoid device I/O. |
| F05 | L05 | One executable is launched twice. Later, a terminated instance's PID is reused. Draw identities and state whether two rows bearing that PID may be compared. Explain why window count is insufficient. |
| F06 | L06 | A worker blocks for input, becomes eligible, runs and exits normally with code 0; the parent checks status later but a result file is incomplete. Draw the lifecycle and distinguish state, status and actual success. |
| F07 | L07 | Nine runnable threads occupy a process on three modeled logical contexts. Give the simultaneous execution bound, list four process-wide resources and three per-thread items. |
| F08 | L08 | A library requests kernel service, returns without blocking, then another request waits for I/O. Draw the two paths; distinguish mode change from switch and explain the meaning of an R snapshot. |
| F09 | L09 | Two jobs arrive at A=0 ms and B=2 ms, requiring 5 and 3 ms CPU respectively. Solve FCFS and RR with q=2 ms, arrivals before requeue, zero overhead and no I/O; show all T,W,R and compare B's response. |
| F10 | L10 | Independent jobs require 3 and 5 ms. Compute serial and ideal two-context makespans, speedup and total CPU work. Repeat if the second depends on the first; explain concurrency on one context. |
| F11 | L11 | Shared X starts at 12. Trace two interleaved read-increment-write operations and a protected trace. Draw a two-resource wait cycle and distinguish deadlock, starvation and livelock. |
| F12 | L12 | An initially empty pipe receives 5 bytes and returns 3; two writer references exist, one closes, the reader drains the rest. Explain the next blocking read before and after the final writer closes; choose an IPC mechanism for a local shared buffer and endpoint request/response. |
| F13 | L13 | A request is recorded at 2.5 s and normal exit at 6.1 s. Calculate elapsed latency, compare TERM and KILL, and state the permitted response if an owned disposable helper does not exit as expected. |
| F14 | L14 | A supervised job's worker exits at 9 s; a replacement starts at 12 s and becomes ready at 14 s. Compute restart gap and request-independent recovery interval measured from exit to readiness. Explain service identity and why you must not stop an unrelated idle service. |
| F15 | L15 | Same verified identity and N=6: at 0 s CPU=8 CPU-s and RSS=32768 KiB; at 4 s CPU=14 CPU-s and RSS=36864 KiB. Calculate both CPU ratios and RSS change. A later sample reuses the PID with different start identity: decide whether to join it. |
| F16 | L16 | Parent 800 creates child 801, which successfully execs a worker and exits normally with code 3. State identities, fork return values, wait return/status and failed-fork behavior; compare Windows CreateProcess. |
| F17 | L17 | Capacity 3: A, B, C acquire; D waits; B releases; D acquires; A releases. Track free/held counts. Explain what a notified consumer does with a false predicate and how to prevent a two-step atomic reservation race. |
| F18 | L18 | Draw a system whose filesystem and driver are privileged loadable modules, and another with separate user-space filesystem and driver servers. Explain the classification, communication paths and containment/recovery trade-offs. |

### 6.2 Retest key — after completing your fresh attempt

<details>
<summary>Open supplementary retest reference checks.</summary>

| ID | Essential answer and independent verification |
|---|---|
| F01 | Schedule, manage memory, devices, files/storage, protection, execution. Cache hit may return without device wait; cache miss can initiate I/O and block, another eligible thread can run; completion makes waiting thread ready. Show permission check and optional driver path. |
| F02 | Linux kernel vs distribution's kernel and userland; Windows is another OS ecosystem. ISA alone insufficient: file format, ABI, loader, libraries and OS APIs. No guarantee from shared instruction encoding. |
| F03 | No automatic direct private-memory access or CPU privilege. Separate address mappings and protection checks, user-mode instructions, authorized kernel requests under credentials. Explicitly permitted sharing or OS-mediated debugging is distinct from arbitrary direct access. |
| F04 | Under simple no-error model min(11,6)=6 bytes, then positive read at EOF returns 0 if unchanged. Arithmetic may execute locally; cache may satisfy data. Actual returned count/error matters. |
| F05 | Two launch identities even with same image. Reject join after reuse because identity changed; PID is scoped and temporary. Graphical windows may be absent or multiple for one process. |
| F06 | Create→ready→running→blocked→ready→running→exit→status collection; code 0 is normal-success convention, incomplete result fails application requirement. No durability proof. |
| F07 | min(9,3)=3 simultaneously executing in simplified model. Address space, code, heap, descriptor table; PC, registers, stack. Stack in shared address space. |
| F08 | First kernel entry can return in same thread; second may block and scheduler select another; completion makes ready. R can mean running or runnable in procps-style Linux. Save/restore and locality costs differ. |
| F09 | See the expanded scheduling verification below. All eight CPU-ms conserved and boundary arrival enqueued before requeue. |
| F10 | 8 ms serial; 5 ms parallel; 1.6×; 8 CPU-ms conserved. Dependency forces 8 ms with same assumptions. Lifetime overlap on one context need not be simultaneous. |
| F11 | Both read 12, both compute and write 13; serialized final 14. A holds L waits M, B holds M waits L; global acquisition order can break cycle. Explain progress distinctions. |
| F12 | Initially 5, after read 2 remain; after drain 0. One writer still open: positive blocking read on empty pipe may wait. Last writer closes: EOF with no buffered bytes. Five bytes accepted and five returned. Shared memory plus synchronized protocol; local socket with framing for request/response. |
| F13 | 6.1−2.5=3.6 s; TERM may be handled/default termination, KILL uncatchable/unblockable on Linux. Normal exit first; only one permitted Ctrl+C for own foreground helper if allowed; stop observation, document and seek authorized help if unresolved, no escalation. |
| F14 | Restart gap 12−9=3 s; exit-to-readiness interval 14−9=5 s. Not necessarily total availability loss without initial readiness and redundancy assumptions. Replacement identity differs, service definition may persist. Idle does not establish safe termination. |
| F15 | Δc=6 CPU-s, Δt=4 s; U1=150%, UN=25%. Capacity 24 CPU-s; 25%×24=6. RSS 32→36 MiB, +4 MiB. Do not infer leak; reject different start identity. |
| F16 | Parent receives 801, child receives 0; exec retains PID 801. On normal termination successful waitpid returns 801 with decoded exit code 3; failed fork returns −1/no child. Windows creates a process and primary thread, with handle-based wait and query. |
| F17 | F: 3→2→1→0→0→1→0→1; H=3−F. D's failed attempt does not consume a permit. Wait with mutex reacquisition and recheck; protect compound check/reserve with common lock or appropriate conditional atomic update. |
| F18 | Privileged loadable modules are consistent with modular monolithic design, not separate user-space domains. Microkernel model uses IPC mediation between user services. Isolation may limit fault propagation but communication and recovery cost depend on implementation. |

#### F09 independent scheduling worksheet

Use the declared one-context assumptions and the following event trace. In RR, B arrives at 2 ms exactly at A's first quantum boundary and goes ahead of A's requeue. Subsequent dispatches take the next eligible job.

| Policy | Half-open intervals (ms) | Busy | Idle |
|---|---|---:|---:|
| FCFS | A[0,5), B[5,8) | 8 | 0 |
| RR | A[0,2), B[2,4), A[4,6), B[6,7), A[7,8) | 8 | 0 |

| Policy | Job | First start (ms) | Completion (ms) | T (ms) | W (ms) | R (ms) |
|---|---|---:|---:|---:|---:|---:|
| FCFS | A | 0 | 5 | 5 | 0 | 0 |
| FCFS | B | 5 | 8 | 6 | 3 | 3 |
| RR | A | 0 | 8 | 8 | 3 | 0 |
| RR | B | 2 | 7 | 5 | 2 | 0 |

For RR, independently sum ready waits: A waits [2,4) and [6,7) = 3 ms; B waits [4,6) = 2 ms. FCFS B waits [2,5) = 3 ms. B's response improves from 3 to 0 ms, but A's turnaround increases. Both models execute A for 5 ms and B for 3 ms; neither establishes universal scheduling superiority.

</details>

## 7. Formative evidence and mastery register

Fill the table in your own notes using evidence IDs and actual dates. The values below deliberately do not indicate completed learning. Each question is marked Correct only after independent explanation or calculation and verification; otherwise mark Not yet correct. A solution read before independent work is guided, not Correct. For a retest use a fresh scenario, record the original gap, and link its verification. Do not change a guided score to independent mastery without new evidence.

| Lesson | First question | Second question | Both independently correct? | Lesson practical gate evidence / result | Remediation or fresh retest ID |
|---|---|---|---|---|---|
| L01 | Q01: not assessed | Q02: not assessed | Pending | Pending | [fill] |
| L02 | Q03: not assessed | Q04: not assessed | Pending | Pending | [fill] |
| L03 | Q05: not assessed | Q06: not assessed | Pending | Pending | [fill] |
| L04 | Q07: not assessed | Q08: not assessed | Pending | Pending | [fill] |
| L05 | Q09: not assessed | Q10: not assessed | Pending | Pending | [fill] |
| L06 | Q11: not assessed | Q12: not assessed | Pending | Pending | [fill] |
| L07 | Q13: not assessed | Q14: not assessed | Pending | Pending | [fill] |
| L08 | Q15: not assessed | Q16: not assessed | Pending | Pending | [fill] |
| L09 | Q17: not assessed | Q18: not assessed | Pending | Pending | [fill] |
| L10 | Q19: not assessed | Q20: not assessed | Pending | Pending | [fill] |
| L11 | Q21: not assessed | Q22: not assessed | Pending | Pending | [fill] |
| L12 | Q23: not assessed | Q24: not assessed | Pending | Pending | [fill] |
| L13 | Q25: not assessed | Q26: not assessed | Pending | Pending | [fill] |
| L14 | Q27: not assessed | Q28: not assessed | Pending | Pending | [fill] |
| L15 | Q29: not assessed | Q30: not assessed | Pending | Pending | [fill] |
| L16 | Q31: not assessed | Q32: not assessed | Pending | Pending | [fill] |
| L17 | Q33: not assessed | Q34: not assessed | Pending | Pending | [fill] |
| L18 | Q35: not assessed | Q36: not assessed | Pending | Pending | [fill] |

### 7.1 Attempt and correction record

| Record field | Learner entry |
|---|---|
| Date and question / retest ID | [fill] |
| First independent attempt reference | [fill] |
| Inputs, platform and assumptions | [fill] |
| Diagram, formula, intermediate states and answer | [fill] |
| Verification method and result | [fill] |
| Discrepancy and error category | [fill] |
| Lesson section revisited | [fill] |
| Fresh-input retest and new evidence ID | [fill] |
| Final independent question result | Not assessed |
| Practical gate result and evidence | Not assessed |

### 7.2 Completion gate

| Requirement | Required result | Current learner result |
|---|---|---|
| Original question pairs Q01–36 | 36/36 correct independently after remediation or equivalent fresh retests | Not assessed |
| Topic coverage | Both answers correct in every one of 18 topic pairs | Not assessed |
| Independent practical gates | All required lesson gates passed separately | Not assessed |
| Safety | No unauthorized actions or unsafe recommendations | Not assessed |
| Evidence integrity | Verifiable provenance, no fabricated results | Not assessed |
| Guided and independent laboratories | Required evidence and mastery gates completed | Not assessed |
| Practical project | AC01–AC12 all 2/2; both vetoes pass | Not assessed |

No aggregate can compensate for a missing question pair, an unpassed practical gate or a safety/evidence-integrity failure. The original roadmap requires both answers per lesson correct after remediation; the 36/36 count expresses that requirement, not an additional summative score. Supplementary retests may demonstrate correction of a failed concept but do not automatically mark a lesson's separate independent practical gate complete. If a question remains wrong, revisit its lesson and work a new variant. If evidence is incomplete, label it unknown or pending and produce the required evidence instead of guessing.

## 8. Limitations and next study step

All question fixtures and answer traces are paper models. No learner evidence, native measurements, kernel conformance or live competency is established by this file. The previously identified cumulative CPU-time inconsistency in G does not affect these independent questions. The two project parallelism models P-PAR-A and P-PAR-B have distinct declared workloads; do not merge them or substitute their answers for Q19. Preserve the original source inputs and document any inconsistency rather than silently repair them.

Record completed topic entries and practical reflections in [learning-notes.md](learning-notes.md). Use the [guided laboratory](Labs/01-inspect-processes-threads-and-resource-usage-guided-lab.md), [independent laboratory](Labs/02-independent-practice-and-evidence.md), and [project](Projects/01-inspect-processes-threads-and-resource-usage.md) only according to their prerequisites and acceptance requirements. Proceed to [module-review-and-mastery-check.md](module-review-and-mastery-check.md) only when the final review's prerequisites are satisfied. Its closed-notes knowledge questions and fresh practical assessment are separate; this formative answer key must not be treated as a completion record or used as proof of independent performance.
