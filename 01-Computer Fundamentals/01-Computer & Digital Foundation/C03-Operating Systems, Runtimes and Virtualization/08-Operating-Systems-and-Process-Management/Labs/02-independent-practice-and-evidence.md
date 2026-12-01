# Independent practice and evidence — Processes, threads and resource usage

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/` (Stage 0)  
**Category:** `C03-Operating Systems, Runtimes and Virtualization/`  
**Module:** `08-Operating-Systems-and-Process-Management/`  
**File:** `Labs/02-independent-practice-and-evidence.md`  
**Version:** 1.0 — instructional-design baseline  
**Outcome:** O10, integrating O01–O09. **Learner status:** Unassessed.  
**Mode:** Independent analytical investigation; live observation optional.

## 1. Purpose and independent-work contract

This laboratory tests whether you can transfer the method from guided case G to a different process observation, scheduling workload and synchronization protocol without copying the guided solutions. A production engineer must be able to reject inconsistent evidence even when a dashboard looks plausible, reconstruct a workload from explicitly stated assumptions, and explain the difference between a measured symptom and a demonstrated mechanism. Your task is to build that reasoning discipline using small, reproducible fixtures.

By the end, you must independently identify process instances and their protection domains; calculate and verify compatible CPU and resident-memory measurements; simulate three scheduling policies; reason about shared state and progress; select a suitable communication mechanism; distinguish creation, replacement and termination; and document safe observation decisions. The goal is not to increase machine load or diagnose the operating system on your computer.

### 1.1 Entry and scope

Complete [laboratory admission](README.md), all 18 theory gates and the [guided laboratory](01-inspect-processes-threads-and-resource-usage-guided-lab.md). Review the safety rules and formulas only. Do not consult the guided answers, the Lesson 15 answer to fixture I, or the scheduling reference register during the first attempt. If you have already studied I's answers, disclose that exposure and follow Section 8.4 for fresh evidence. The fixed I tasks still form the required comparable packet. Do not use project case P or final case K as practice material.

Allow two to three focused study hours, excluding remediation. Paper, a calculator and a local notes file are sufficient. No programming, purchase, installation, new account, network connection or administrative permission is required. Read the upstream Module 00 safe-lab guidance and Module 06 data protection rules. Use the [module README](../README.md) for navigation and [learning notes](../learning-notes.md) for your attempt record.

| Session | Suggested work | Evidence |
|---|---|---|
| 1 — about 40–55 min | Identity, protection, CPU and RSS | I-A01 and I-A02 |
| 2 — about 50–65 min | Scheduling and synchronization | I-A03 through I-A06 |
| 3 — about 30–60 min | Lifecycle, IPC, supervision, independent checks and reflection | I-A07 through I-A10 |

The times are planning estimates, not live observation limits. Take breaks and complete an honest independent attempt before consulting Section 7. Mark unfinished work as incomplete rather than inventing a result.

### 1.2 Independence workflow

```text
Check prerequisites and route → preserve fixed inputs → solve without keys
          → record assumptions, raw evidence and derived results
          → verify by another method before opening the reference key
          → compare, document corrections, and explain without notes
          → fresh retest if exposed or incorrect → mastery decision
```

Save your first attempt with a date or version label. Never overwrite its mistakes with a clean final answer. The correction log must show what changed and why. A correct copied answer is not an independent demonstration of competence. The verification key is intentionally separated below; a collapsed section is a convenience, not access control. Do not inspect its source or expand it prematurely.

## 2. Admission, route and safety

### 2.1 Choose a route

| Route | Required fixed work | Optional evidence |
|---|---|---|
| A — Paper/calculator | All I tasks | None; mark live competency not exercised |
| B — Native GUI | All I tasks | Read-only selected snapshots of one new, disposable owned sample |
| C — Bounded helper | All I tasks | Exact approved helper from the guided lab, existing trusted interpreter, permitted monitor or approved commands |

No new process-spawning experiment, workload modification, actual pipe or socket creation, shared-memory object creation, intentional deadlock, lock contention test, signal delivery experiment, service modification or system configuration change is permitted. The normal launch of the single disposable sample/helper under the approved procedure is the only optional new sample execution, not an exercise in `fork`, `exec`, `wait` or `spawn` APIs. All such mechanisms are reasoned about on paper. Fixed I remains mandatory even if the optional live appendix is complete. Never type a sample PID into a real process query or control command.

Before any live action, answer all seven preflight items. If any applicable answer is no or uncertain, select A. The paper route is fully valid for analytical competency.

| Preflight | Your decision and explanation |
|---|---|
| Authorization for this environment and sample | fill |
| OS, host/guest/container and existing tool/version identified | fill |
| Own disposable sample with no important unsaved work | fill |
| Normal exit and cleanup path understood | fill |
| Actions reviewed as read-only or explicitly approved helper actions | fill |
| Workload, sampling and stop limits understood | fill |
| Redaction and storage plan established | fill |

| Boundary | Permitted / required | Prohibited |
|---|---|---|
| Scope | A new disposable, learner-owned sample app/helper or supplied synthetic data | Other users' workloads; important personal apps, unsaved work, production or security software |
| Inspection | Read-only selected rows; no modification; GUI preferred | Full command-line arguments, environments, credential inspection, raw memory, debug attachment, privileged tracing |
| Process control | Normal close of own empty app; optional helper automatic exit or Ctrl+C in its own foreground terminal | End task, force quit, arbitrary PID signals, group termination, service stop/restart, changes to startup |
| Workload | One foreground helper at a time, one explicitly created worker thread, five samples, one small fixed computation, normal ~12 s duration; no child launches by helper | Fork loops, recursive spawning, unbounded CPU loops, memory pressure/exhaustion, persistent deadlocks/races, real contention stress |
| Resources | No deliberate bulk allocations or file/network I/O by helper; fixed tiny calculation, interpreter and monitor baseline overhead variable | Tuning priorities/affinity/quotas, real-time settings, scheduler/kernel parameters, services, driver or OS modifications |
| Observation | Three to five snapshots nominally 3 s apart, at most 30 s per run and 2 live runs per activity, cool-down between; no background logger | Continuous profiling, long-running observation, intrusive tracing or repeated stress |
| Evidence | Alias sample process `P1`, thread `T1` etc.; timestamp, tool, version, metric labels, units, ownership, provenance, limitation, cleanup | Unredacted usernames, paths, command-line arguments, system identifiers, credentials, unrelated processes or full desktop screenshots |

Limits are procedural, not OS-enforced quotas. No elevated access, new software, debugger, privileged tracing, service control, affinity or priority changes. Avoid live observation on overloaded, overheating, low-memory or restricted systems. If identity changes or is uncertain, unexpected windows or thread growth occur, resource usage becomes unusual, the sample is unresponsive or fails to exit, or 30 seconds elapse, stop sampling immediately. Only if the original sample is independently identified may you close its empty GUI normally or wait for its foreground helper to auto-exit; if necessary, use the permitted single Ctrl+C in its own active terminal. Do not send a signal to a numeric PID, repeat interruption, force quit or reboot a critical system. Document the problem and seek authorized support. Cool down between runs. Paper fallback does not require resolving a system problem.

### 2.2 Evidence vocabulary

| Label | Meaning |
|---|---|
| SAMPLE | Supplied fictional input, including I's raw rows |
| MODEL | Explicit simplified execution or architectural assumption |
| CALC | A derived value or result with units and a verification method |
| OBS | A real observation you actually made under an approved route |
| FACT | Established technical definition, not a claim of personal observation |
| UNKNOWN | Missing, incomparable or unsupported information |
| DESIGN | Your selected protocol, example or hypothetical scenario |

An exact CPU-time delta is still a CALC, not proof of the actual scheduling order. A thread count is not a list of TIDs. A sample parent label is not proof of real process ownership. Reject unsupported intervals and mark missing fields UNKNOWN, not zero. Use aliases for actual identities; no raw command lines, usernames, home paths, credentials, unrelated processes or full desktop screenshots in shared evidence.

## 3. Fixed independent fixture I

**SAMPLE, not measured device data.** Linux-style observations; fixed available capacity N = 6 logical execution contexts. The process under study has PID 5200, start identity I0, parent 5100. At t=9 s, a different unrelated process with start identity I1 has reused PID 5200. The fixture explicitly asserts that I0 and I1 are different identities. RSS is in KiB, not unique ownership. The CPU counter is cumulative process CPU time (user plus system); leader state is a snapshot, not every thread's state. The actual launch time of I0 is not supplied. Do not infer it from the first row.

| t (s) | PID | Start | PPID | Threads | Leader state | CPU-s | RSS KiB |
|---:|---:|---|---:|---:|---|---:|---:|
| 0 | 5200 | I0 | 5100 | 4 | R | 4.0 | 65536 |
| 3 | 5200 | I0 | 5100 | 4 | S | 8.5 | 73728 |
| 6 | 5200 | I0 | 5100 | 3 | S | 9.1 | 69632 |
| 9 | 5200 | I1 | 5199 | 1 | R | 0.1 | 8192 |

Treat the table as immutable. Record it in your own evidence packet marked SAMPLE. The last row is intentionally present to test data rejection. Do not edit its CPU counter, calculate a combined rate across identities, or consider its memory value part of the I0 trend. Record the raw row and its provenance even though it cannot be used for the I0 interval calculation. I1 is unrelated and is not an authorized live target. No actual TIDs are supplied for either process. In a native Linux environment `R` includes runnable and running; `S` represents interruptible sleep. State definitions do not turn a point observation into a continuous execution trace.

### 3.1 Formula-only reference card

For two valid observations of the same identity, scope and counter, let elapsed time be $\Delta t=t_2-t_1$ seconds, CPU-time increase $\Delta c=c_2-c_1$ CPU-seconds, and fixed logical execution capacity $N$.

$$\Delta c=c_2-c_1,\qquad U_1=100\frac{\Delta c}{\Delta t},\qquad U_N=100\frac{\Delta c}{N\Delta t}$$

$U_1$ is a one-context-equivalent percentage and may exceed 100% for a multithreaded process. $U_N$ is the whole-capacity percentage under this model. Require $\Delta t>0$, compatible counters, $0\le\Delta c\le N\Delta t$ and unchanged identity and capacity. This capacity check is necessary, not sufficient; a believable delta can still belong to a different process. A decreasing counter is an additional reason to investigate, not an invitation to take its absolute value. These are time ratios, not universal display conventions for native GUI tools. Physical cores, logical processors and actual throughput are distinct.

$$\text{RSS (MiB)}=\frac{\text{RSS (KiB)}}{1024},\qquad \Delta m=m_2-m_1$$

For a whole valid window, use total CPU increase divided by total elapsed time. A time-weighted average of interval percentages is an independent reconstruction; an unweighted average is valid only for equal-duration compatible intervals. For a relative memory change, use the original nonzero RSS as denominator. RSS can include shared resident pages; neither growth nor a decrease proves a leak or its absence.

## 4. Independent tasks — attempt before the key

### 4.1 Task A — Process/thread architecture and identity (I-A01)

Draw a diagram with an application, protected process I0, its logical per-thread stacks/registers/program counters, shared code/heap/handles, a kernel entry boundary, OS scheduler and CPU/RAM/devices. Include a separate process I1 at t=9; represent the observations as different times, not simultaneous execution. Explain how separate address spaces differ from per-thread stacks. Do not draw a shared heap between I0 and I1 unless you explicitly introduce an authorized hypothetical mapping (none is supplied).

Make two separate tables, one process-instance table and one thread-observation table. Record the number of native threads without inventing their TIDs. Do not label the leader as a specific TID unless the input gives one. Explain why the number of runnable threads or number of cores does not follow from the aggregate count. Distinguish CPU mode, process owner and privileges. Annotate an ordinary user-space call versus a controlled system call. A system call need not change the running thread. Identify what cannot be inferred about the architecture of the actual kernel from this fixture alone.

| Identity alias | PID (SAMPLE only) | Start identity | Parent | Observation times | Same instance? | Evidence / limitation |
|---|---|---|---|---|---|---|
| I0 | fill | fill | fill | fill | fill | fill |
| I1 | fill | fill | fill | fill | fill | fill |

| Time | Process identity | Native count | Leader state and meaning | Individual TIDs | Simultaneous execution known? |
|---|---|---|---|---|---|
| 0 | fill | fill | fill | fill | fill |
| 3 | fill | fill | fill | fill | fill |
| 6 | fill | fill | fill | fill | fill |
| 9 | fill | fill | fill | fill | fill |

Checkpoint: your diagram and tables must distinguish address-space protection, resource sharing within a process, temporary identifiers, and observation from inference.

### 4.2 Task B — CPU and memory evidence (I-A02)

Calculate both CPU normalizations for every eligible consecutive interval, and for the full eligible I0 window. Write the identity decision before subtraction. Use the formulas in Section 3.1 and retain exact values until rounding to two decimals where useful. Cross-check by reconstructing CPU seconds from each rate and elapsed interval. Confirm the sum of interval increases equals the full valid increase. Compute the whole-window rate directly and by time-weighted average. Reject any invalid interval explicitly; no derived CPU or RSS delta for that interval belongs in I0's evidence.

| Interval (s) | Same identity? | Δt (s) | Δc (CPU-s) | Capacity (CPU-s) | U1 (%) | UN (%) | Accepted / reason |
|---|---|---:|---:|---:|---:|---:|---|
| 0–3 | fill | fill | fill | fill | fill | fill | fill |
| 3–6 | fill | fill | fill | fill | fill | fill | fill |
| 6–9 | fill | fill | fill | fill | fill | fill | fill |
| 0–6 | fill | fill | fill | fill | fill | fill | fill |

| Time | Identity | RSS KiB | RSS MiB | Change from prior valid row | Include in I0 trend? |
|---|---|---:|---:|---:|---|
| 0 | fill | fill | fill | fill | fill |
| 3 | fill | fill | fill | fill | fill |
| 6 | fill | fill | fill | fill | fill |
| 9 | fill | fill | fill | fill | fill |

Find the initial, highest observed and final RSS for I0; calculate its net change and relative change. If you convert I1's RSS independently, label it as a separate instance, not a continuation. Write two plausible explanations for the I0 memory variation, then state what additional authorized evidence would distinguish them. Explain why R at t=0 does not prove that four threads were executing simultaneously; S at t=3 or 6 does not prove zero CPU work during the surrounding interval. Do not diagnose memory leak, starvation, deadlock, CPU saturation or I/O bottleneck from these snapshots alone.

### 4.3 Task C — Scheduling fixture I (I-A03)

**MODEL:** one logical CPU, integer milliseconds, one CPU burst per job, no I/O, no context-switch cost. Separate from the six-context resource observation; this schedule is not reconstructed from I's process snapshots. Use fixed input order A, B, C. Smaller numeric priority means higher priority only in this model. Ties use input order. RR quantum = 3 ms; arriving jobs up to and including the slice end join before an unfinished job requeues. Finished jobs are not requeued. Use half-open intervals `[start,end)`. Insert idle whenever no job is ready.

| Job | Arrival A | Burst B | Priority |
|---|---:|---:|---:|
| A | 0 | 4 | 1 |
| B | 0 | 2 | 1 |
| C | 3 | 3 | 0 |

Simulate FCFS, RR and preemptive priority independently. FCFS selects earliest arrival, then input order, and runs to completion. RR uses a FIFO ready queue and runs up to the remaining burst or quantum. Preemptive priority reevaluates on a new arrival or completion, choosing highest priority (smallest number) and then input order. The equal-priority rule is a teaching tie-breaker, not a claim about actual Linux or Windows policy.

Let $a_j$ be arrival, $b_j$ required CPU burst, $S_j$ first dispatch and $C_j$ completion. Under this no-block, zero-overhead model:

$$T_j=C_j-a_j,\qquad W_j=T_j-b_j,\qquad R_j=S_j-a_j$$

Response here means first scheduling delay, not client request-response time. Check $0\le R_j\le W_j\le T_j$. Compute mean waiting and response from the exact sums divided by the number of jobs. Busy time is the sum of CPU execution intervals, idle time is their complement over the observation window $[0,C_{\max})$. Throughput is completed jobs divided by that explicitly declared elapsed window.

For each policy, produce a labeled Gantt timeline, a queue or decision ledger, and the metrics table below (duplicate it three times). Show how A/B's equal arrival and equal priority are resolved, what changes at C's arrival, and how a time-slice boundary differs from a switch between different jobs. Compare the first response times for B and C across policies, and mean waiting time. Do not infer universal fairness or throughput improvements from this one fixture.

| Job | First S (ms) | Complete C (ms) | Turnaround T (ms) | Wait W (ms) | Response R (ms) |
|---|---:|---:|---:|---:|---:|
| A | fill | fill | fill | fill | fill |
| B | fill | fill | fill | fill | fill |
| C | fill | fill | fill | fill | fill |

| Decision time | Arrivals / completions | Ready queue or eligible jobs | Chosen job and reason | Remaining burst(s) |
|---|---|---|---|---|
| fill | fill | fill | fill | fill |

Verification before the key: expand each interval into individual 1 ms slots; count slots per job; check no execution before arrival, no overlaps, no unnecessary idle and no negative remaining work. Recalculate waiting from ready intervals, not only turnaround minus burst. Check the CPU-work sum matches the input burst sum and busy plus idle equals elapsed. Record at least two trade-offs and distinguish policy from preemption mechanism. A smaller quantum may lower initial delay but add switch overhead; priority may favor urgent work but can starve lower-priority work in other workloads. Neither conclusion is a measured result here.

### 4.4 Task D — Shared-state race and critical section (I-A04)

**MODEL:** initial X=10. Two actors A and B each perform a read into their own temporary, increment that temporary by one, and write it back. Assume sequentially consistent individual steps in a paper simulation. This is not executable shared-variable code and does not define the behavior of a language-level data race.

Construct a six-step lost-update trace and a six-step serialized trace, with initial row and distinct local values. Explain the expected invariant X = initial value + completed increments after both actors finish. Identify the entire read–increment–write as the critical operation to protect with the same mutex. Show why protecting only the writes does not prevent both actors reading an old value. As an independent check, list the two possible final values in this model. Explain why one atomic read-modify-write can protect this single increment but separate atomic read and write operations cannot in general protect a multistep invariant.

| Step | Actor | Action | Local A | Local B | Shared X |
|---|---|---|---:|---:|---:|
| 0 | — | initial | — | — | 10 |
| 1–6 | fill one row per step | fill | fill | fill | fill |

Extension for explanation (not an additional live activity): draw a two-lock wait cycle with exclusive locks L and M. Label task→lock requests and lock→task ownership. Explain how the classic four necessary conditions apply and why consistent acquisition order breaks this cycle if all participants follow it. Distinguish deadlock from a task temporarily waiting for an event, starvation and livelock. A high CPU value alone diagnoses none of them. No race or deadlock experiment on a real machine is required.

### 4.5 Task E — Counting semaphore (I-A05)

**MODEL:** capacity K=3 under a balanced acquire/release protocol. Initially all permits are free. Workers A, B and C acquire one each. D requests a permit and waits. B releases, D then acquires; A, C and D subsequently release in that order. Separate release from the pending worker's successful acquisition for this paper ledger; a real semaphore implementation need not expose an intermediate free count. The model does not promise FIFO scheduling or a particular wakeup latency.

At each step, record free permits F, active holders H and waiting requests. Verify $F+H=K$ and $0\le F\le K$. Waiting does not consume a permit. H is a count in the application protocol, not mutex-style ownership enforced by every semaphore API. An initial count alone is not a universal maximum; balanced releases are required to preserve this capacity invariant. Identify an unmatched release or missed release as a protocol error. Finish with no active holders or pending requests.

| Step | Event | Free F | Holders (names and count) | Pending requests | Invariant check |
|---|---|---:|---|---|---|
| 0 | Initialize | fill | fill | fill | fill |
| 1 | A acquires | fill | fill | fill | fill |
| 2 | B acquires | fill | fill | fill | fill |
| 3 | C acquires | fill | fill | fill | fill |
| 4 | D requests | fill | fill | fill | fill |
| 5 | B releases | fill | fill | fill | fill |
| 6 | D acquires | fill | fill | fill | fill |
| 7 | A releases | fill | fill | fill | fill |
| 8 | C releases | fill | fill | fill | fill |
| 9 | D releases | fill | fill | fill | fill |

### 4.6 Task F — Condition variable and predicate (I-A06)

**MODEL:** an initially empty queue protected by mutex M; consumers E and F wait on condition variable V for predicate `queue is nonempty`. A producer appends exactly one item while holding M and notifies both. Assume both eventually wake and attempt to reacquire M; either may acquire first. No more items arrive during the modeled trace. Use a decision diagram or table to track queue length, owner of M, predicate, and consumer outcome. Include the initial check, coordinated mutex release and wait, producer update, notification, each reacquisition, recheck, first removal and second wait. Repeat with the opposite consumer order. A notification is not a stored permit or a guarantee the predicate holds. Condition-variable wait returns with the mutex reacquired in the specified normal-success model.

| Event | Queue length | M owner | Predicate under lock | Consumer state / result |
|---|---:|---|---|---|
| fill | fill | fill | fill | fill |

Check that exactly one item is consumed and the second consumer cannot remove a nonexistent item. Explain why a loop that rechecks the predicate is necessary even without a spurious wakeup. Describe how a spurious wakeup further reinforces that requirement. Do not run actual threads or block on a real condition variable.

### 4.7 Task G — Creation, image replacement and status (I-A07)

**MODEL/DESIGN:** parent C launches child D with a new PID. For the image-replacement step, explicitly select a POSIX fork/exec model: assume successful fork, followed by a successful exec in the child, then normal exit code 4 and parent status collection. You may describe a spawn interface separately as creation of a new process running the requested image; do not imply POSIX spawn requires a caller-visible fork followed by an additional exec. Use invented symbolic identities rather than any live PID. Draw the process identity and image ledger, normal exit and wait/collection. State when the number of live processes changes, what happens to ordinary private memory after replacement and what can happen to inherited descriptors under close-on-exec rules. Parent may do other work before waiting. The wait interface returns the child identity and a separately decoded status; do not treat a raw POSIX wait status as the exit code. Code 4 is an application-defined outcome in this case, not proof of data corruption or universal error semantics.

| Event | Parent identity and image | Child identity and image | Live count | Status / lifetime note |
|---|---|---|---:|---|
| Before creation | fill | fill | fill | fill |
| Creation succeeds | fill | fill | fill | fill |
| Child image replacement succeeds | fill | fill | fill | fill |
| Child exits normally | fill | fill | fill | fill |
| Parent collects child status | fill | fill | fill | fill |

Compare Windows creation via a new process and primary thread and a process handle used to wait/query exit code, subject to appropriate access; close owned handles when finished. Do not describe a retained Windows process object as the same mechanism as a POSIX zombie. Explain why successful termination, successful result, and durable output are independent verification questions. Add a short graceful shutdown plan for the worker: stop admission, finish or cancel bounded work, release owned resources, report status and verify outcomes. Do not implement it or send termination requests.

### 4.8 Task H — IPC selection and byte conservation (I-A08)

Two independent local processes must exchange requests and responses. Choose a local socket with specified semantics (for example, a Unix-domain stream socket in a POSIX-like environment) or justify another suitable addressable endpoint mechanism under explicit assumptions. Draw both endpoints, protection and permission checks, data directions and lifetime. For stream semantics, design a simple message framing rule and specify how the receiver handles partial reads, disconnects and incomplete messages. Do not infer application success from connection success. Explain one trade-off versus a pipe and shared memory. For shared memory, include the need for synchronized publication and agreed cleanup; mapping the same backing does not enforce an application protocol.

Separately construct a pipe EOF trace. Choose a fictional capacity of five bytes, a single producer, single consumer, complete writes of two bytes each, blocking semantics and positive-length reads. Producer sends `GH`, then `IJ`; consumer reads three bytes, producer sends `KL`, producer closes its last write-end reference; consumer drains the remaining bytes, then reads again. Assume one writer reference initially, no extra inherited references, no errors in the stated successful operations. Compute each occupancy, byte string returned and cumulative total. Explain what would differ if another writer reference remained open or a write did not fit. This is a simplified model, not an actual pipe capacity or guarantee about native read/write sizes.

$$q=\text{accepted bytes}-\text{returned bytes},\qquad 0\le q\le 5$$

| Event | Buffered bytes (ordered) | Occupancy | Cumulative accepted | Cumulative returned | Open writer refs | Read result |
|---|---|---:|---:|---:|---:|---|
| Initialize | fill | fill | fill | fill | fill | fill |
| Write GH | fill | fill | fill | fill | fill | fill |
| Write IJ | fill | fill | fill | fill | fill | fill |
| Read 3 | fill | fill | fill | fill | fill | fill |
| Write KL | fill | fill | fill | fill | fill | fill |
| Close last write ref | fill | fill | fill | fill | fill | fill |
| Drain buffer | fill | fill | fill | fill | fill | fill |
| Next positive-length read | fill | fill | fill | fill | fill | fill |

Verify byte order and conservation at every event. Closing a writer does not discard already-buffered bytes in this model; EOF follows after all writers close and the buffer is empty. Do not open any real network listener, socket, FIFO, pipe, shared-memory object or service connection for this exercise.

### 4.9 Task I — Supervision, job identity and no-control decision (I-A09)

Create a brief comparison of a hypothetical supervisor managing a service worker and an ordinary background job initiated by a shell. Draw service definition/policy → manager → process instance; show a hypothetical replacement after failure with a new identity and a separate readiness check. Ordinary job need not be managed by a service manager or survive a logout. A service need not run continuously or as administrator. If a monitoring tool shows a manager or unrelated service, record only the conceptual role (or supplied sample description), not unrelated process metadata. Make a clear no-control decision. Even a parent PID, service label or low CPU percentage does not grant authority to stop it. Do not change or restart any service; record that actual readiness and restart policy are UNKNOWN unless explicitly supplied by the model. Identify at least one example of why an automatic restart is not proof of successful processing.

## 5. Optional live appendix — separate from the fixed analysis

This section is optional; it does not replace any of Tasks A–I. Select a new, independent disposable learner-owned sample under Section 2. Do not reuse the guided run as new evidence. The sample may have different identity, thread count and measurements than I. If actual observation is unavailable or unauthorized, mark `live route: not exercised` and continue on paper. Review the exact approved instructions and unmodified helper in the [guided lab](01-inspect-processes-threads-and-resource-usage-guided-lab.md) and the tool/metric distinctions in [Lesson 15](../15-process-inspection-task-manager-and-system-monitor.md). Do not introduce a new script, command, workload or process-spawning test.

| Platform | Approved route | What to record | Restrictions |
|---|---|---|---|
| Windows | Existing Task Manager, selected owned sample; approved PowerShell query only if understood | Actual PID privately, start identity if exposed, selected compatible fields/units, logical capacity if known | No End task, priority/affinity, service actions, elevation or unrelated rows |
| Linux | Existing native GUI or exact selected-process/thread queries in guided lab | Selected sample identity, count and state labels, cumulative time and RSS units if compatible | No global recording, raw args, memory reading, tracing or arbitrary signals |
| macOS | Existing Activity Monitor; selected owned sample | Actual field names, process identity if known, sampled CPU and memory semantics | No Stop/Force Quit, stack sampling or service modification |
| Approved Python helper | Exact existing source and trusted invocation from guided lab | Foreground identity, actual elapsed times, process CPU counter, Python thread count, observed cleanup | One explicit worker, no edits, no extra workload, no child launch, no repeated runs |

Select three to five snapshots nominally 3 s apart, stop by 30 s, at most two live runs per activity with cooldown. The helper normally emits five samples across approximately 12 s, and contains one finite sum of 20,000 integers, not a benchmark. Native count may differ from Python registered thread count; interpreter/runtime overhead varies. A new GUI window need not start a new process. If sample ownership or start identity cannot be independently established, stop and use paper. Never invent a start time or conflate a name with an identity. If an actual CPU counter is too coarse, unavailable or incompatible with capacity, label the rate UNKNOWN and retain only valid observed fields. If an observation tool reports a percentage, preserve its documented semantics instead of assuming it equals the manual model.

| Run ID / route | OS/version, tool/version, environment | Own process alias + identity validated | Sampling label and time | PID/PPID alias, thread count/state | CPU counter / label and units | Memory counter / label and units | OBS/SAMPLE/CALC/UNKNOWN | Notes, limitation |
|---|---|---|---|---|---|---|---|---|
| fill | fill | yes / sample / unknown | fill | fill | fill | fill | fill | fill |

Record actual observation timestamps and timebase. If comparing counters, check same verified identity, consistent units and scope, compatible time windows, fixed known capacity, nondecreasing counter, and capacity plausibility. Use formulas from Section 3.1 only when assumptions hold. Do not combine a native reading with a sample row. Independently verify each calculation and record missing information. A screenshot is not required; a redacted table is sufficient. Use the following cleanup record even if you choose paper:

| Run ID and route | Own sample verified? | Normal exit or paper-only | Actual status / UNKNOWN | Unexpected condition / remaining limitation | Redaction completed? |
|---|---|---|---|---|---|
| fill | fill | fill | fill | fill | fill |

## 6. Independent evidence packet and verification before key

### 6.1 Deliverables

Use local plain text or paper. These are learner evidence identifiers, not additional required curriculum files. Complete the following records and retain first attempts, corrections and final versions. Each should state assumptions, units, provenance, independent check, interpretation and remaining uncertainty where applicable.

| ID | Deliverable | Required checks |
|---|---|---|
| I-A00 | Admission, route, bounds, redaction and key-exposure record | All applicable preflight conditions and no unauthorized action |
| I-A01 | Raw I SAMPLE table, process/thread tables and protection diagram | Separate instances, unknown TIDs, correct isolation |
| I-A02 | CPU and RSS worksheet, rejected interval, resource interpretation | Both normalizations, total, weighted reconstruction, units, identity exclusion |
| I-A03 | Three scheduling traces and full metric tables | Arrival/order, ready ledger, busy/idle, independent tick check |
| I-A04 | Lost update and serialized trace, lock reasoning | Correct X, full critical section, no unsupported real execution claim |
| I-A05 | Semaphore ledger | Every free/held/waiting state and final conservation |
| I-A06 | Condition-variable trace | Both wakeup orders, reacquire and predicate recheck |
| I-A07 | Parent-child lifecycle and shutdown diagram | Create versus replace, normal code 4, collection, Windows distinction |
| I-A08 | IPC choice, endpoint diagram and pipe ledger | Permission, framing, bytes, closure and EOF |
| I-A09 | Supervisor vs job analysis | Safe no-control decision and readiness uncertainty |
| I-A10 | Verification, correction log, cleanup and reflection; optional live appendix separately labeled | No invented data; results independently explained |

### 6.2 Independent verification ledger

| Claim / evidence ID | First result | Independent method | Verified result / discrepancy | Status (pass / revise / UNKNOWN) |
|---|---|---|---|---|
| I0 identity and invalid interval | fill | Compare PID, start identity and asserted scope | fill | fill |
| CPU interval rates | fill | Reconstruct Δc and check capacity | fill | fill |
| Whole-window rates | fill | Time-weighted reconstruction | fill | fill |
| RSS changes | fill | Convert by division, reconstruct KiB and difference | fill | fill |
| FCFS/RR/PP | fill | 1 ms slot counts and ready-interval ledger | fill | fill |
| Counter and locks | fill | Re-read per-actor order and invariant | fill | fill |
| Semaphore | fill | Count named holders and independently compute free permits | fill | fill |
| Condition variable | fill | Conservation of one item in both wakeup orders | fill | fill |
| Lifecycle and IPC | fill | Count live identities, endpoint references and accepted/returned bytes | fill | fill |
| Supervision and safety | fill | Compare action to authorization and stop contract | fill | fill |

Do not open the key until the first solution and verification ledger are recorded. An independent check must be another method (for example, counting individual execution slots rather than just rereading a Gantt bar). For unresolved differences keep both versions, identify the missing assumption and record a correction or UNKNOWN. Never hide an invalid interval by dropping its raw row.

### 6.3 Correction log and interpretation

| Attempt / date | Evidence ID | First incorrect or uncertain result | Reason | Corrected result and independent check | Fresh explanation / retest ID |
|---|---|---|---|---|---|
| fill | fill | fill | fill | fill | fill |

Write a short engineer's interpretation with three parts: what the data supports, what it does not support, and the next safe evidence needed. Example categories (not answers): scope of an identity, compatible CPU counter, resource ownership, observed state versus elapsed state, correctness of business output versus process status. Do not make an unqualified causal claim from a single sample. Prioritize reproducibility over the number of observed fields.

## 7. Reference key — open only after independent attempt

<details>
<summary>Reveal reference outputs and reasoning after saving your attempt and checks</summary>

### 7.1 Identity, protection and metrics

I0's rows at 0, 3 and 6 s are the same instance; its parent label is 5100. I1 at 9 s is distinct despite reusing PID 5200; parent label is 5199. Parent relationships do not confer control permissions. TIDs are UNKNOWN at every time; counts are 4, 4, 3 and 1. The change from 4 to 3 is observed aggregate thread-count reduction within I0, not identification of which thread left or why. I0's leader R at 0 s means running/runnable, S at 3 and 6 s means interruptible sleep in the specified Linux model; I1's R is a separate observation. None determines the exact number simultaneously executing.

A suitable conceptual diagram (time-separated instances):

```text
I0 @ 0–6 s: application in protected user-space address domain
       threads (count sampled) → own stack/register/PC per thread
       shared code/heap/authorized handles within I0
                  | controlled OS service request
          kernel access checks / scheduling / memory management
                  | permitted access
                 CPU / RAM / devices
I1 @ 9 s: a different protected process instance; same numeric PID
          no automatic access to former I0 private memory
```

The model does not specify monolithic versus microkernel service placement, nor imply that ordinary applications run in kernel mode. Within I0 stacks are logically per-thread but located in the shared process address space. CPU privilege modes differ from account authorization; a system call can return to the same thread.

| Interval (s) | Δt (s) | Δc (CPU-s) | Capacity (CPU-s) | U1 (%) | UN (%) | Decision |
|---|---:|---:|---:|---:|---:|---|
| 0–3 | 3 | 4.5 | 18 | 150 | 25 | Accept |
| 3–6 | 3 | 0.6 | 18 | 20 | 3.33 | Accept |
| 6–9 | — | — | — | — | — | Reject: I0→I1 |
| 0–6 | 6 | 5.1 | 36 | 85 | 14.17 | Accept |

First interval: $8.5-4.0=4.5$ CPU-s. Divide by 3 s and multiply by 100 for 150%; divide by 18 CPU-s and multiply by 100 for 25%. Second: $9.1-8.5=0.6$ CPU-s, yielding 20% and $100(0.6/18)=3.333\ldots\%$. Whole: $9.1-4.0=5.1=4.5+0.6$ CPU-s; $100(5.1/6)=85\%$ and $100(5.1/36)=14.166\ldots\%$. Reconstruction: $1.5(3)+0.2(3)=5.1$ CPU-s; equivalently $0.25(18)+(1/30)(18)=5.1$. The weighted rates are $(150\cdot3+20\cdot3)/6=85\%$ and $(25\cdot3+(10/3)\cdot3)/6=85/6\%=14.166\ldots\%$. Each accepted interval is within its stated capacity. The last row's counter belongs to another instance; reject regardless of whether the counter increased or decreased.

| Time | Identity | RSS MiB | Change within I0 |
|---|---|---:|---:|
| 0 s | I0 | 64 | Baseline |
| 3 s | I0 | 72 | +8 MiB |
| 6 s | I0 | 68 | −4 MiB |
| 9 s | I1 | 8 | Not comparable |

I0 net change $68-64=4$ MiB, relative change $100(4/64)=6.25\%$. Maximum observed 72 MiB (not necessarily lifetime peak). Reconstruct by multiplication: 64, 72, 68 MiB correspond to 65,536, 73,728, 69,632 KiB respectively. I1's 8 MiB is a separate observation. Temporary allocation, demand paging, caching and later release/eviction are possible explanations, not verified diagnoses. Comparable authorized observations with more time resolution and appropriate memory-accounting detail would be required to distinguish them. Three point observations cannot diagnose a leak or prove continuous parallel execution. No launch timestamp is supplied for I0, so no lifetime counter bound from a known launch time can be established.

### 7.2 Scheduling reference — fixture I

**FCFS**: A[0,4) → B[4,6) → C[6,9).

| Job | First S | Complete C | Turnaround T | Wait W | Response R |
|---|---:|---:|---:|---:|---:|
| A | 0 | 4 | 4 | 0 | 0 |
| B | 4 | 6 | 6 | 4 | 4 |
| C | 6 | 9 | 6 | 3 | 3 |

Mean wait = 7/3 = 2.33 ms; mean response = 7/3 = 2.33 ms. Busy 9 ms, idle 0 ms, elapsed 9 ms; busy fraction 100.00%. Throughput 3/9 jobs/ms (t=0 to final completion).

**RR**: A[0,3) → B[3,5) → C[5,8) → A[8,9).

| Job | First S | Complete C | Turnaround T | Wait W | Response R |
|---|---:|---:|---:|---:|---:|
| A | 0 | 9 | 9 | 5 | 0 |
| B | 3 | 5 | 5 | 3 | 3 |
| C | 5 | 8 | 5 | 2 | 2 |

Mean wait = 10/3 = 3.33 ms; mean response = 5/3 = 1.67 ms. Busy 9 ms, idle 0 ms, elapsed 9 ms; busy fraction 100.00%. Throughput 3/9 jobs/ms (t=0 to final completion).

**PP**: A[0,3) → C[3,6) → A[6,7) → B[7,9).

| Job | First S | Complete C | Turnaround T | Wait W | Response R |
|---|---:|---:|---:|---:|---:|
| A | 0 | 7 | 7 | 3 | 0 |
| B | 7 | 9 | 9 | 7 | 7 |
| C | 3 | 6 | 3 | 0 | 0 |

Mean wait = 10/3 = 3.33 ms; mean response = 7/3 = 2.33 ms. Busy 9 ms, idle 0 ms, elapsed 9 ms; busy fraction 100.00%. Throughput 3/9 jobs/ms (t=0 to final completion).

RR decision ledger: at 0 the ready queue contains A then B; A runs 3 ms leaving 1 ms. At 3, C joins behind B and before A is requeued. Queue is B,C,A. B completes at 5; C completes at 8; A completes at 9. Preemptive priority: A wins equal priority/arrival tie at 0; C arrives with higher priority at 3, preempts A and completes at 6; A wins the remaining tie and completes at 7, B completes at 9. FCFS never preempts A for C. CPU work for each job remains A=4, B=2, C=3 ms. All policies have 9 ms busy, 0 idle and 3/9 jobs/ms throughput. RR improves mean first response compared with FCFS in this fixture but increases mean wait; PP favors C and delays B. Neither finite trace proves long-run fairness. Changes between different executing jobs: FCFS 2, RR 3, PP 3, excluding initial/final dispatch. These are model counts, not OS switch counters.

### 7.3 Counter and locking

One valid lost-update trace:

| Step | Actor | Action | Local A | Local B | X |
|---|---|---|---:|---:|---:|
| 0 | — | initial | — | — | 10 |
| 1 | A | read | 10 | — | 10 |
| 2 | B | read | 10 | 10 | 10 |
| 3 | A | increment | 11 | 10 | 10 |
| 4 | B | increment | 11 | 11 | 10 |
| 5 | A | write | 11 | 11 | 11 |
| 6 | B | write | 11 | 11 | 11 |

A correct serialized trace:

| Step | Actor | Action | Local A | Local B | X |
|---|---|---|---:|---:|---:|
| 0 | — | initial | — | — | 10 |
| 1 | A | read | 10 | — | 10 |
| 2 | A | increment | 11 | — | 10 |
| 3 | A | write | 11 | — | 11 |
| 4 | B | read | 11 | 11 | 11 |
| 5 | B | increment | 11 | 12 | 11 |
| 6 | B | write | 11 | 12 | 12 |

In the serialized case A holds the agreed mutex across steps 1–3 and B across 4–6, releasing after each complete update. Reverse serialization is also valid. An exclusive lock around only the writes still permits both earlier reads to return 10. The final values in the declared two-actor model are 11 or 12, not arbitrary numbers; do not apply this result to unsynchronized native code in an unspecified memory model. An atomic read-modify-write can preserve this one-counter invariant if all updates use the same appropriate contract; separate atomic actions may still admit a logical race. A wait-for cycle in a two-lock model occurs if A holds L while requesting M and B holds M while requesting L. The classic necessary conditions are mutual exclusion, hold and wait, no preemption of held locks and circular wait. Ordered L-before-M acquisition prevents that particular cycle if every participant follows it. Starvation means a task repeatedly fails to receive service while others progress; livelock means activity without useful progress; neither is identical to deadlock.

### 7.4 Semaphore and condition variable

| Step | Event | Free | Holders | Pending | F+H |
|---|---|---:|---|---|---:|
| 0 | Initialize | 3 | none (0) | none | 3 |
| 1 | A acquire | 2 | A (1) | none | 3 |
| 2 | B acquire | 1 | A,B (2) | none | 3 |
| 3 | C acquire | 0 | A,B,C (3) | none | 3 |
| 4 | D wait | 0 | A,B,C (3) | D | 3 |
| 5 | B release | 1 | A,C (2) | D | 3 |
| 6 | D acquire | 0 | A,C,D (3) | none | 3 |
| 7 | A release | 1 | C,D (2) | none | 3 |
| 8 | C release | 2 | D (1) | none | 3 |
| 9 | D release | 3 | none (0) | none | 3 |

All steps conserve capacity. The free count sequence is exactly 3,2,1,0,0,1,0,1,2,3. A pending request consumes no permit until success; the split release/acquisition is a paper event boundary, not a guarantee that observers can see it. An unmatched release would violate the application invariant even if a specific counting API allows it. Missing release may leave capacity unavailable. No leak in the declared balanced trace.

| Event | Queue length | Mutex owner | Result |
|---|---:|---|---|
| E checks, releases and waits | 0 | none after wait | Predicate false |
| F checks, releases and waits | 0 | none after wait | Predicate false |
| Producer acquires, adds one, notifies both | 1 | Producer | Predicate true; wakeups may compete |
| Producer releases | 1 | none | E and F may reacquire in either order |
| E acquires, rechecks and removes | 0 | E | One item consumed |
| E releases | 0 | none | F can reacquire |
| F reacquires and checks | 0 | F | Predicate false |
| F releases and waits again | 0 | none | No second removal |

With F first, swap E and F; the result remains one item consumed and the other waiting. A signal/broadcast does not transfer an item or guarantee the predicate remains true. The while/recheck rule under M handles competition and spurious wakeups. The model uses coordinated unlock-and-wait and reacquisition before reading shared state.

### 7.5 Lifecycle and IPC

```text
Parent C (launcher image, identity c)
    | successful fork creates new identity d
    +----------------------→ Child D (initial image, d)
                             | successful exec
                             v
                          Worker image (same d)
                             | normal exit code 4
                             v
                          Exited status record
    ← wait/collection (child identity d + decoded normal status 4)
```

Live count across the five required rows is 1,2,2,1,1. Ordinary private memory after successful exec is replaced by the new image; inherited descriptors may remain open unless explicitly closed or close-on-exec applies. Fork failure and ordinary recoverable exec failure are distinct from success. No exact native memory cost is implied. The parent can collect later; a terminated child can have a retained status record without being runnable. In Windows a creation API supplies a new process and primary thread; permitted process handles enable waiting for termination and reading the process exit code. Retained handles are not Unix zombie semantics. Normal code 4 is not signal-caused termination, and neither a numeric code nor status collection proves output correctness/durability. Cooperative shutdown requires stopping admission, resolving bounded work, releasing resources and reporting/verifying the actual outcome.

For two independent local request/response endpoints, a local stream socket is a suitable choice when access and endpoint naming are controlled. Define e.g. a bounded length-prefixed message protocol, read enough bytes to reconstruct the complete frame, handle short reads and reject/troubleshoot incomplete frames on disconnect. The two independent endpoints can communicate without sharing private address spaces. Pipes provide simple unidirectional byte transport; a pair can implement duplex communication with separate closure rules. Shared memory can avoid some copies but requires agreed synchronization, permissions and ownership/lifetime. No one mechanism is always fastest or safest.

| Event | Buffer | q | Accepted | Returned | Writer refs | Read result |
|---|---|---:|---:|---:|---:|---|
| Init | empty | 0 | 0 | 0 | 1 | — |
| Write GH | GH | 2 | 2 | 0 | 1 | — |
| Write IJ | GHIJ | 4 | 4 | 0 | 1 | — |
| Read 3 | J | 1 | 4 | 3 | 1 | GHI |
| Write KL | JKL | 3 | 6 | 3 | 1 | — |
| Close writer | JKL | 3 | 6 | 3 | 0 | — |
| Drain | empty | 0 | 6 | 6 | 0 | JKL |
| Next read | empty | 0 | 6 | 6 | 0 | EOF (zero bytes) |

All six accepted bytes returned in order GHIJKL, final occupancy zero. If a write did not fit, the simplified blocking model waits until sufficient capacity; real APIs can require handling partial operations or errors, and nonblocking behavior is different. If an extra writer reference remained open, empty buffer would not establish EOF; in the blocking model the next positive-length read could wait, and in nonblocking mode it could report would-block. Producer closure does not discard the buffered data. No real socket or pipe was created to solve this exercise.

### 7.6 Supervision and evidence interpretation

A service definition and restart policy are separate from any particular process identity. A hypothetical manager may start a replacement instance on failure under configured policy; it is not necessarily immediately ready. An ordinary background job may be unsupervised or terminate when the session ends. No authority to control an unrelated service is implied by observing a manager, PID, name or low CPU usage. Sample I1 is unrelated, so the correct live action is none. Actual service state, restart policy and output recovery cannot be inferred from fixture I. A high rate in the first accepted interval followed by a lower rate in the second indicates different time-accounted work, not a proven cause; memory varies but does not establish a leak. No observation proves a deadlock. A paper-only report must state that live tool competency was not exercised. The key is reference guidance, not an OBS record or a learner's completed submission.

</details>

## 8. Independent mastery gate, remediation and handoff

### 8.1 Closed-notes demonstration

After comparing your first solution to the key and correcting mistakes, close the answers. Independently reconstruct the following from the input and your own reasoning. Use fresh inputs if you saw the key too early. Do not merely recite reference values; explain why the answer follows. Show the packet and checks to a mentor or explain in writing without the reference key. Self-assessment is honest and provisional until independently evaluated.

1. Draw a protected process/thread architecture and identify why I1 is not I0.
2. Compute the valid rates and RSS conversions, including the total and interval rejection, without copying a solution.
3. Simulate FCFS, RR and PP with correct tie rules and give every metric and busy/idle check. Explain at least two policy trade-offs.
4. Reconstruct an unprotected counter trace and full critical-section protection; explain write-only locking failure.
5. Demonstrate all semaphore states, invariant and final release.
6. Explain both consumer orders, reacquisition and predicate recheck.
7. Trace creation, replacement and normal exit code 4 collection, including the Windows distinction.
8. Choose and justify IPC; demonstrate the pipe EOF and byte ledger with valid closure semantics.
9. Distinguish supervision from an ordinary job and make the safe no-control decision.
10. Defend your evidence, including a rejected observation, independent check, limitations and actual cleanup (or not exercised).

### 8.2 Scoring contract

Use the module 0–2 rubric per criterion: 0 = absent, incorrect or unable to explain; 1 = guided/partial or dependent on key; 2 = independently correct, defensible and verified. All criteria below are mandatory; no average can compensate for a failed one. The ten-criterion checklist is a local implementation of the roadmap's independent score-2 gate, not a replacement for the project 24/24 or final module assessment. Both vetoes must clear before passing.

| Criterion | Score 2 requires | Your score |
|---|---|---:|
| IL01 — Architecture and identity | Protected sharing distinctions, exact I0/I1 decision and unknown TIDs | fill |
| IL02 — Resource calculations | All valid rates and RSS results, rejected interval, correct units, independent checks | fill |
| IL03 — Scheduling | All three timelines and every metric correct, tie/order and capacity reasoning | fill |
| IL04 — Counter | Correct lost and serialized traces and write-only-lock explanation | fill |
| IL05 — Semaphore | All counts and holders correct, balanced final state | fill |
| IL06 — Predicate | Both wakeup orders and recheck under lock correct | fill |
| IL07 — Lifecycle | New identity on creation, same on successful exec, normal code 4 collection, Windows distinction | fill |
| IL08 — IPC | Appropriate channel trade-off, byte conservation, correct EOF | fill |
| IL09 — Supervision | Service/job distinction, no unauthorized control, readiness uncertainty | fill |
| IL10 — Evidence | Complete packet, fresh explanation, corrections and honest route/cleanup | fill |

Pass only when every IL criterion is 2 (20/20 in this local worksheet) and both vetoes clear. An analytical pass is possible with Route A alone. Record live competency separately as observed/partial/not exercised according to actual evidence, never as a consequence of paper success. Do not mark an assessment passed until the learner actually completes it.

### 8.3 Vetoes and recovery

**Safety veto:** unauthorized process or service control, unapproved workload, elevated or intrusive access, sensitive data recording, or breach of stop limits invalidates the practical gate. Stop the activity, document the issue, seek authorized support if needed, and use paper evidence. Never attempt risky remediation to obtain a pass.

**Evidence-integrity veto:** invented measurements, guessed identity, copied key represented as independent work, SAMPLE represented as OBS, concealed unknowns, or false claim of an unperformed test fails the gate. Preserve and correct the attempt record, then demonstrate competence on fresh inputs. An otherwise correct calculation cannot offset either veto. If a concept is unclear, review its corresponding theory lesson and solve a new equivalent task, independently verifying it before checking answers.

### 8.4 Fresh-input remediation if the key was exposed early

Record which answers you saw. Complete the fixed I packet as a transparent reference exercise, but do not count it alone as proof of independent mastery. The roadmap prescribes a changed CPU capacity of N=8 and CPU counter increments of 3 and 1.2 CPU-s over the same two 3-second intervals. For a fully specified retest **DESIGN**, keep I's original identity pattern and timestamps but use counters 4.0, 7.0, 8.2 for I0 and 0.1 for I1; keep the original RSS entries for comparison only. Mark this retest I-R1, distinct from the original I table. Recompute both interval and total rates, reject the identity change and verify by reconstruction. For fresh memory arithmetic, optionally use I-R1 RSS 49,152, 57,344 and 53,248 KiB for the three I0 rows; keep I1 separate. These are new SAMPLE values, not altered original observations. Explain the same identity and state limitations.

For scheduling, use the following new input set I-R1-S. This does not consume reserved final case K or project case P. Same policy contract, q=3 ms and input order A/B/C.

| Job | Arrival (ms) | Burst (ms) | Priority |
|---|---:|---:|---:|
| A | 0 | 5 | 1 |
| B | 0 | 2 | 1 |
| C | 3 | 2 | 0 |

Repeat all three timelines, every metric, ready intervals and busy/idle totals. For synchronization retest use X=20 and the same two increments, K=2 with A/B acquire, C waits, B releases, C acquires, A/C release; use two consumers and one item with reversed first acquisition. For lifecycle use new symbolic parent/child identities and normal code 6; explain the same distinctions. For IPC choose new payload bytes with identical capacity/lengths or design a fresh bounded ledger, independently verify conservation and EOF. For any still-exposed variant, ask a mentor for changed inputs and verify them; do not read a new key before solving. Preserve the first attempt and retest ID. Reserve K for the final mastery assessment; do not preview its reference outputs.

<details>
<summary>Fresh retest reference — open only after completing I-R1</summary>

CPU deltas 3 and 1.2, one-context rates 100% and 40%, whole-capacity rates 12.5% and 5%; total 4.2 CPU-s in 6 s, 70% and 8.75%. Reconstruct 1.0×3 + 0.4×3 = 4.2 CPU-s and confirm both deltas within 24 CPU-s interval capacity. Reject final interval I0→I1. Optional changed RSS: 48, 56, 52 MiB; +8, −4, net +4 MiB. The original I table remains unchanged.

**FCFS**: A[0,5) → B[5,7) → C[7,9).

| Job | First S | Complete C | Turnaround T | Wait W | Response R |
|---|---:|---:|---:|---:|---:|
| A | 0 | 5 | 5 | 0 | 0 |
| B | 5 | 7 | 7 | 5 | 5 |
| C | 7 | 9 | 6 | 4 | 4 |

Mean wait = 9/3 = 3.00 ms; mean response = 9/3 = 3.00 ms. Busy 9 ms, idle 0 ms, elapsed 9 ms; busy fraction 100%; throughput 3/9 jobs/ms.

**RR**: A[0,3) → B[3,5) → C[5,7) → A[7,9).

| Job | First S | Complete C | Turnaround T | Wait W | Response R |
|---|---:|---:|---:|---:|---:|
| A | 0 | 9 | 9 | 4 | 0 |
| B | 3 | 5 | 5 | 3 | 3 |
| C | 5 | 7 | 4 | 2 | 2 |

Mean wait = 9/3 = 3.00 ms; mean response = 5/3 = 1.67 ms. Busy 9 ms, idle 0 ms, elapsed 9 ms; busy fraction 100%; throughput 3/9 jobs/ms.

**PP**: A[0,3) → C[3,5) → A[5,7) → B[7,9).

| Job | First S | Complete C | Turnaround T | Wait W | Response R |
|---|---:|---:|---:|---:|---:|
| A | 0 | 7 | 7 | 2 | 0 |
| B | 7 | 9 | 9 | 7 | 7 |
| C | 3 | 5 | 2 | 0 | 0 |

Mean wait = 9/3 = 3.00 ms; mean response = 7/3 = 2.33 ms. Busy 9 ms, idle 0 ms, elapsed 9 ms; busy fraction 100%; throughput 3/9 jobs/ms.

Counter final 21 for a lost update and 22 for correctly serialized updates. Semaphore free sequence 2,1,0,0,1,0,1,2 with named holders respectively none, A, A/B, A/B, A, A/C, C, none; the waiting C acquires only after a permit is available. Both consumers cannot remove the single item; second rechecks and waits. Normal exit code 6 remains separate from returned child identifier and proof of business correctness. Verify any new pipe ledger by summing accepted and returned bytes and checking all writer references close before EOF. If the exposure includes this retest key, change values again and use independent checks or mentor verification.

</details>

### 8.5 Reflection and downstream handoff

Record in [learning notes](../learning-notes.md): attempt and route, evidence IDs, initial misunderstandings, how you corrected each, independently explained results, remaining uncertainties, any safety/evidence veto and the final decision. Reflect on how the same evidence method applies to model-loading workers, multi-process inference servers, asynchronous API workers, job orchestration and agent execution: identity tracking prevents invalid aggregation across restarts; resource measurements constrain hypotheses rather than establish causal explanations; synchronization and IPC require explicit invariants; recovery requires independent output verification.

When the independent gate passes, proceed in order to [Projects/README.md](../Projects/README.md), then project acceptance criteria and the project as scheduled. Use fresh project case P and preserve all independent-lab evidence. Do not submit this laboratory as the assessed project or consume final K answers. No learner progress or live competence is asserted simply because this document exists.
