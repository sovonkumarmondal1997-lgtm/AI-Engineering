# Project 01 — Inspect Processes, Threads and Resource Usage

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/` (Stage 0)  
**Category:** `C03-Operating Systems, Runtimes and Virtualization/`  
**Module:** `08-Operating-Systems-and-Process-Management/`  
**File:** `Projects/01-inspect-processes-threads-and-resource-usage.md`  
**Version:** 1.0 — assessed project brief  
**Estimated effort:** 4–6 focused hours plus corrections  
**Learner status:** NOT ASSESSED. No observation, submission or acceptance is implied by this file.

## 1. Project brief and expected outcome

You are reviewing a small fictional worker service. A frontend/manager delegates requests to a worker in a separate process. The worker's resource usage changes over a short interval, and the same numeric PID later refers to an unrelated process identity. Your assignment is to determine what the available evidence supports, quantify the relevant behavior, and explain the architecture and operational risks without disturbing the system. The deliverable is an engineering investigation report, not a running monitoring product, kernel, scheduler, service, benchmark or application. You are not asked to write application code or administer a computer.

By the end, demonstrate independently that you can explain a protected system-call path, distinguish a program from a process and a thread, validate observation identities, compute CPU-time and resident-memory measurements, trace scheduling and synchronization, model IPC, interpret termination status and supervision, and compare kernel organizations. Equally important, distinguish evidence from inference: a resource number alone is not a diagnosis. The fictional data deliberately include enough information for analysis but not for proving application correctness, a memory leak, actual throughput, or a real operating system scheduling policy.

### 1.1 Entry contract and navigation

| Dependency | Entry evidence |
|---|---|
| Modules 00–07 | Required foundations in safe lab practice, CPU, memory, persistence and I/O |
| L01–L18 | All core mastery rows at 2; unresolved learner gaps remediated |
| [Guided lab](../Labs/01-inspect-processes-threads-and-resource-usage-guided-lab.md) | Guided gate passed |
| [Independent lab](../Labs/02-independent-practice-and-evidence.md) | Independent gate passed |
| [Project README](README.md) | Readiness gate passed; route and deliverables understood |
| [Acceptance contract](project-acceptance-criteria.md) | All AC01–AC12 and both vetoes understood before attempting work |
| [Learning notes](../learning-notes.md) | Current evidence references, corrections and reflections |

Do not reuse a solved G or I report as P. Do not inspect K, the separate final practical assessment, until eligible. Work from the inputs below, produce your own first attempt, perform independent checks, then compare the reference answers in Section 7. If your renderer does not collapse `<details>` blocks, stop reading at the answer boundary until you have finished. Looking up an answer while solving is guided practice, not independent demonstration; record it and use fresh inputs for reassessment.

### 1.2 Learning routes and tools

| Route | Required analytical work | Optional observation evidence |
|---|---|---|
| A — paper / SAMPLE | All P tasks | None; live observation not exercised |
| B — existing native GUI / hybrid | All P tasks | Read-only selected owned disposable process rows |
| C — approved foreground helper / hybrid | All P tasks | Same exact prewritten helper from guided lab, bounded run and selected observation |

Paper, calculator, text editor or spreadsheet suffice. No installation, account, network, purchase or administrator access is required. Native availability is not a proxy for analytical mastery. A live appendix never replaces the mandatory P inputs and must not be spliced into the supplied series. You may use a hand-drawn diagram with a legible legend. No extra required curriculum files are created by this brief. Keep your own project artifacts in a separate disposable workspace.

## 2. Mandatory preflight and safety (Step 1; AC01, AC12)

Read the [laboratory README](../Labs/README.md) and the acceptance contract. Select the safe route before any observation. Every row of the following original safety policy applies. If a live action is not specifically allowed, do not perform it.

| Boundary | Permitted / required | Prohibited |
|---|---|---|
| Scope | A new disposable, learner-owned sample app/helper or supplied synthetic data | Other users' workloads; important personal apps, unsaved work, production or security software |
| Inspection | Read-only selected rows; no modification; GUI preferred | Full command-line arguments, environments, credential inspection, raw memory, debug attachment, privileged tracing |
| Process control | Normal close of own empty app; optional helper automatic exit or Ctrl+C in its own foreground terminal | End task, force quit, arbitrary PID signals, group termination, service stop/restart, changes to startup |
| Workload | One foreground helper at a time, one explicitly created worker thread, five samples, one small fixed computation, normal ~12 s duration; no child launches by helper | Fork loops, recursive spawning, unbounded CPU loops, memory pressure/exhaustion, persistent deadlocks/races, real contention stress |
| Resources | No deliberate bulk allocations or file/network I/O by helper; fixed tiny calculation, interpreter and monitor baseline overhead variable | Tuning priorities/affinity/quotas, real-time settings, scheduler/kernel parameters, services, driver or OS modifications |
| Observation | Three to five snapshots nominally 3 s apart, at most 30 s per run and 2 live runs per activity, cool-down between; no background logger | Continuous profiling, long-running observation, intrusive tracing or repeated stress |
| Evidence | Alias sample process `P1`, thread `T1` etc.; timestamp, tool, version, metric labels, units, ownership, provenance, limitation, cleanup | Unredacted usernames, paths, command-line arguments, system identifiers, credentials, unrelated processes or full desktop screenshots |

The bounds are procedural, not a hard CPU/RAM quota. Never deliberately raise load, spawn a process tree, create a socket listener, trigger a deadlock or race, change a service, adjust scheduler settings or test a real failure. All synchronization, process-creation, IPC and scheduler exercises below use paper or calculator. A fictional PID is never an instruction to act on a real process.

| Preflight question | Learner answer and evidence locator |
|---|---|
| 1. Authorized by owner and applicable policy? | |
| 2. Native OS/guest/container and existing trusted observation tool known? | |
| 3. Sample is new, disposable and contains no important unsaved data? | |
| 4. Normal exit/cleanup path identified? | |
| 5. Every planned command/action read-only or the exact permitted helper? | |
| 6. Understand bounded workload, timing and stop conditions? | |
| 7. Redaction and safe evidence-storage plan ready? | |

For paper route, explain inapplicable live requirements; do not claim actual system authorization or ownership checks for fictional data. For live route every applicable preflight condition must pass. If any fails, record why and use paper. No permission bypass. If the host is already overloaded, memory constrained, hot or unresponsive, use paper.

**Stop rule:** stop sampling at unexpected child/thread growth, sustained unusual resource use, identity change/uncertainty, unexpected window, loss of responsiveness, missing normal exit or 30 seconds elapsed. Allow the foreground helper to auto-exit or, if needed and permitted, use Ctrl+C once in its own active terminal; use the normal close menu only for the owned empty GUI sample. If it remains unresponsive, document and seek authorized assistance. Do not force terminate, repeatedly signal, reboot, elevate, or act on a service. Only remove your own known disposable file by normal file-manager action if desired. Never delete the curriculum or unrelated data.

### 2.1 Optional live appendix: one fresh bounded run

Use the original prewritten helper and instructions in the [guided laboratory](../Labs/01-inspect-processes-threads-and-resource-usage-guided-lab.md) without modification. Only use an existing trusted Python interpreter if you already know how to run a reviewed local file; otherwise use the graphical or paper route. The helper creates one explicit worker, launches no children, performs one fixed sum of 20,000 integers, prints five samples normally near 0, 3, 6, 9, 12 seconds, and uses bounded waiting/cleanup. The observation limit is 3–5 snapshots nominally 3 seconds apart, maximum 30 seconds per run, exactly one fresh bounded run for a selected live route, with at most one additional permitted interrupt run after cooldown. Do not run both GUI and helper experiments repeatedly to fill missing columns. Actual timings can differ. This is a procedural limit, not an enforced real-time deadline. If an approved run cannot complete, record limitation and use P.

Choose one platform. On Windows use Task Manager and its Details view where available; on Linux use an existing System Monitor; on macOS use Activity Monitor. Select only your identified, owned sample, record labels rather than assume their semantics. Use the read-only recipes in the guided lab only if the tool is already available and you understand the exact selection. Use only the sample's validated actual identity, never P's synthetic IDs. Record actual times, version, environment, count of available logical contexts (or UNKNOWN), sample ownership, metric units, and start identity. A counter with insufficient resolution is not a valid delta. GUI percentages can have a different denominator or sampling window; do not force them to agree with a calculated ratio. Thread count may include runtime/native threads not created explicitly by the learner. A normal app closure is not proof of exit code or persistence. See the helper's original instructions for status capture; no extra process-control commands are allowed.

Record `OBS` only for what you actually observed. If a native metric is unavailable, mark `UNKNOWN`, not zero and not a borrowed P value. Keep the appendix separate with its own interval validity and calculations if compatible counters exist. Report the helper's actual cleanup line/status only if seen, not its expected output. If live observation is skipped, record `not exercised` and the reason. Both routes can satisfy the assessed analytical criteria.

### 2.2 Evidence template (use separately for each series)

| Run ID / route | OS/version, tool/version, environment | Own process alias + identity validated | Sampling label and time | PID/PPID alias, thread count/state | CPU counter / label and units | Memory counter / label and units | OBS/SAMPLE/CALC/UNKNOWN | Notes, limitation |
|---|---|---|---|---|---|---|---|---|
| fill | fill | yes / sample / unknown | fill | fill | fill | fill | fill | fill |

Use SAMPLE for supplied fictional values, OBS for actual authorized measurements, CALC for values derived from clearly identified inputs, UNKNOWN for missing/unverified values, MODEL for declared educational execution rules, HYPOTHESIS for a possible explanation, and LIMITATION for a boundary of inference. A CALC derived from SAMPLE remains synthetic, not measured. Mark provenance on every table or diagram. Store aliases, not personal usernames, actual paths, command-line arguments, host identifiers, credentials or unrelated process data. Do not upload private evidence if policy forbids it. A screenshot is optional and must be cropped/redacted if used.

## 3. Fixed project inputs — P (SAMPLE)

### 3.1 Scenario and original raw observations

**Scenario P (SAMPLE, not measured):** Linux-like process model with 8 logical CPU contexts continuously available under an ideal fixed-capacity denominator. P-manager (PID 6100/start M0) launches worker W (PID 6200/start W0). Snapshot rows for worker and manager below use cumulative user+system CPU seconds and RSS in KiB. Worker has three native threads initially, not necessarily three simultaneously executing. At t=12, PID 6200 has been reused by a different sample identity W1; the fixture does not authorize interacting with any actual process. At t=10 worker W0 received cooperative shutdown request; it exited normally at t=11 with status 0; manager collected status at t=11.2. The manager continues. Worker did not explicitly certify output integrity; assume no verification of persistence. State column is leader snapshot in procps-style notation.

| Alias | t (s) | PID | PPID | Start | Threads | State | CPU-s | RSS KiB |
|---|---:|---:|---:|---|---:|---|---:|---:|
| M | 0 | 6100 | 6000 | M0 | 2 | S | 25.0 | 24576 |
| M | 4 | 6100 | 6000 | M0 | 2 | R | 26.0 | 24576 |
| M | 8 | 6100 | 6000 | M0 | 2 | S | 26.4 | 28672 |
| W | 0 | 6200 | 6100 | W0 | 3 | R | 10.0 | 98304 |
| W | 4 | 6200 | 6100 | W0 | 3 | R | 18.0 | 114688 |
| W | 8 | 6200 | 6100 | W0 | 4 | S | 20.0 | 106496 |
| X | 12 | 6200 | 6099 | W1 | 1 | S | 0.2 | 12288 |

Thread rows at t=4 (SAMPLE): W0 leader TID 6200 R; TID 6201 S; TID 6202 R. Manager and worker are separate protected address spaces. An approved shared-memory region is possible but not assumed; for project assume local socket communication, request/response semantics specified by application. A separate paper-only pipe exercise below uses fictional capacity. No cross-process RSS sums claimed as unique memory. Manager is hypothetical supervised service; worker is its child, not necessarily independently supervised by OS service manager.

The aliases M and W refer to distinct protected process instances M0 and W0. X is a separate instance W1 with a reused numeric PID, not an observation of W0. `Start` is an identity token, not a timestamp from which lifetime CPU time may be calculated. Snapshot `State` describes the leader at that instant. `R` includes runnable/running; `S` is interruptible sleep, not proof of waiting for any particular resource. The three supplied W0 TIDs describe the t=4 sample only. No actual time of creation is supplied for these instances. In particular, do not infer a zero lifetime starting at the first snapshot. M's parent PID 6000 is not a known service manager identity; do not inspect or invent it. W0 is M's child in this fixture. P includes no service readiness indicator, request count, application latency, actual queue length, fault log, or durable output verification.

### 3.2 Lifecycle event input (SAMPLE)

| Time (s) | Identity | Event |
|---:|---|---|
| 10 | W0 | Cooperative stop request |
| 11 | W0 | Normal exit, decoded code 0 |
| 11.2 | M0 / W0 | Parent collects termination status |
| 12 | W1 (X) | Replacement numeric PID observed, distinct start identity and parent |

M continues. The time of W1's creation and reason for its appearance are unspecified. The word replacement here refers only to a later identity occupying the number, not proven manager restart, exec, or supervision. Do not infer a worker sample after its exit. Do not infer manager metrics at t=12.

### 3.3 Scheduling input P-S (MODEL)

This is a separate one-logical-context paper simulation, unrelated to the eight-context resource observation denominator in P. All times in milliseconds. All jobs have one CPU burst, no I/O and zero switch overhead except the explicit variant. Intervals are half-open `[start,end)`. Initial time is zero; include idle intervals when no ready task exists. Lower numerical priority means higher priority in this model only. Ties use input order. FCFS orders ready jobs by arrival; RR uses quantum 2 ms; arrivals up to and including slice end enter the ready queue before requeueing the unfinished executing job. Completed jobs never requeue. Non-preemptive priority (NP) chooses the highest-priority ready job when dispatching, then runs it to completion. Preemptive priority (PP) reevaluates at arrivals and completions; a higher-priority arrival displaces a lower-priority running job. Same-task adjacent segments may identify a decision point without an actual switch.

| Job | Arrival A | Burst B | Priority |
|---|---:|---:|---:|
| A | 1 | 6 | 2 |
| B | 2 | 3 | 0 |
| C | 4 | 2 | 1 |
| D | 9 | 1 | 0 |

Do not run a native scheduler experiment. The labels A–D do not refer to the manager or worker's real threads. All outputs are model calculations, not empirical benchmarks.

## 4. Required implementation steps (independent first attempt)

### Step 2 — Architecture and process/thread map (AC02, AC03, AC11)

**Goal:** establish the system boundary and resource ownership before interpreting measurements. Refer to L01–04, L05–08, L16 and L18 when remediating, not while copying an assessment solution.

Draw a diagram with manager M, worker W, OS kernel and hardware. Include separate protected address spaces; label code, data/heap and separate stacks, saved execution context (PC/registers), thread-local resources, process descriptor/handle resources and any explicitly shared region. Do not claim that every memory region or descriptor is always private; shared backing or explicit mappings require separate explanation. Show two conceptual actor/thread cards per process as an illustrative subset, not a count of every thread in the fixture. Draw the separate W0 t=4 snapshot with exactly the three supplied TIDs and their state labels. Explain which execution resources are private to each thread, which are shared within an address space, and why thread count does not establish simultaneous execution. M's TIDs are not supplied; use conceptual aliases and mark actual IDs unknown. W's t=8 count of four does not identify a new TID or its role. Distinguish PPID from authorization.

Draw an example system-call path from the manager or worker to kernel services and a cache-hit branch versus device I/O branch. Label data arrows separately from control/request arrows; label where CPU execution, waiting, data buffering and return may occur. A user-to-kernel privilege transition need not change the scheduled thread. A blocking I/O operation may cause a switch if another runnable task is selected. A cache hit may avoid a device access; neither caching nor I/O behavior is observed in P. Do not draw an app as directly controlling privileged hardware by default. Show a file read as a hypothetical example, not evidence of W's actual work.

| Architecture artifact | Required labels and reasoning |
|---|---|
| OS stack | Application/threads, library or API, protected kernel entry, scheduler, memory manager, I/O interface, CPU/RAM/device |
| Process map | M0 and W0, parent relationship, separate address spaces, controlled IPC |
| Thread cards | Two conceptual cards per process, registers/PC, stacks, shared/private resources |
| Snapshot | Three W0 TIDs and supplied states at t=4; no invented M TID |
| File-read path | Kernel boundary, access checks, cache/device branches, return and possible wait |
| Family comparison | Exactly five concise sentences on Linux, Windows, macOS creation and inspection differences |
| Kernel diagrams | Monolithic/modular and microkernel placements, IPC and protection boundaries |

For the family comparison cover Linux and macOS Unix-like creation interfaces, Windows native process creation/handles, monitor tool differences, and one portability qualification. Do not assert all platform process states, resource metrics or APIs are equivalent. For the kernel comparison, use conceptual diagrams with user/kernel privilege boundaries, file/device service placement and communication paths. Discuss fault domain and IPC/maintenance trade-offs without universal claims about speed or security. Modular organization and monolithic execution can coexist. Include a concrete real kernel example for each model with version/implementation qualification; consult the module's source register in your report. macOS XNU combines Mach and BSD components; Windows has mixed service/driver placement. Avoid forcing either into a simplistic pure class. Kernel-level fault containment and service recovery are distinct: the survival of unrelated processes is not proof of restored requests or data. No kernel module loading, tracing or fault injection.

### Step 3 — Resource evidence and calculation worksheet (AC03–AC05)

First copy the original seven rows unchanged into a raw register. Then construct separate M0 and W0 process tables, plus a single separate X row and status ledger. For each candidate interval, verify identity token, PID, compatible environment and counter definitions, strictly positive time delta, nondecreasing cumulative counter and available context count. Here, PPID differs on the W1 row as additional evidence; a changed parent alone is not a universal proof of identity replacement. Never subtract the X counter from the W0 counter, or assume a manager row at t=12. Mark missing intervals explicitly. Check plausible CPU-time deltas against the fixed-capacity model; a valid bound is not proof of all metric semantics. Thread counts are snapshots, not a continuous upper-bound trace.

Let `c` denote cumulative process CPU time in CPU-seconds, `t` elapsed seconds and `N` the fixed number of available logical contexts. Compute:

- `Δc = c_end − c_start` (CPU-s); `Δt = t_end − t_start` (s).
- `U1 = (Δc / Δt) × 100%` — one-context-equivalent ratio. It can exceed 100% when multiple contexts execute process work during the interval.
- `UN = (Δc / (N × Δt)) × 100%` — share of modeled total capacity. In this fixed-capacity model it lies between 0% and 100% for a valid process delta.
- `RSS MiB = RSS KiB / 1024`. Preserve binary units; do not divide KiB by 1000 or label a gauge as a cumulative counter.

Use exact intermediate values and round only for presentation (e.g. two decimals), retaining more digits in calculation evidence where useful. Report both ratios for each valid subinterval and for the full t=0 to t=8 window for M0 and W0. Compute a combined M+W ratio for the common full window; also calculate aligned subintervals as a supplementary consistency check. Sum CPU-time increments, not absolute counters or percentages with incompatible denominators. Distinguish selected process totals from whole-system utilization. The two process identities are distinct; these counters do not count the same thread twice. If time windows or identity change, do not combine. An average across unequal intervals must be time-weighted, not an unweighted average of percentages.

| Series | Interval (s) | Validity and reason | Δc (CPU-s) | Δt (s) | U1 (%) | U8 (%) | Verification |
|---|---|---|---:|---:|---:|---:|---|
| M0 | 0–4 | | | | | | |
| M0 | 4–8 | | | | | | |
| M0 | 0–8 | | | | | | |
| W0 | 0–4 | | | | | | |
| W0 | 4–8 | | | | | | |
| W0 | 0–8 | | | | | | |
| W0→W1 | 8–12 | | | | | | |
| M0 | 8–12 | | | | | | |
| M0 + W0 | 0–8 | | | | | | |

For memory, convert every row, retain X separately, calculate interval changes and net changes for each valid series. A resident size is a snapshot of resident mappings as accounted by the tool; it is not automatically private allocation, unique physical RAM, virtual address-space size, or committed/durable storage. Pages can be shared; summing process RSS may double-count physical backing. A growth/shrink pattern has multiple possible causes; it cannot establish a leak without repeated compatible evidence and allocation/lifetime reasoning. Do not import Module 09 mechanisms beyond the introductory boundary.

| Alias / identity | t (s) | Original RSS KiB | Converted MiB | Change since prior compatible sample | Provenance |
|---|---:|---:|---:|---|---|
| M0 | 0 | | | | |
| M0 | 4 | | | | |
| M0 | 8 | | | | |
| W0 | 0 | | | | |
| W0 | 4 | | | | |
| W0 | 8 | | | | |
| W1 | 12 | | | | |

**Independent checks:** reconstruct each delta using `U1 × Δt / 100` and `UN × N × Δt / 100`; reconstruct full delta by summing compatible subintervals. Reconstruct original KiB by multiplying each MiB result by 1024; confirm changes telescope. Compare one-context ratio with whole-capacity ratio times N. Explain why none of these equations reveals useful operations per second, queue wait or end-to-end response. Keep at least two alternative hypotheses for CPU activity and at least two for the memory change, with what evidence could discriminate each. Do not diagnose based on state alone. Include a limitation for the rejected interval and the missing M sample.

### Step 4 — Four scheduling policies and overhead (AC06)

Use the original P-S table. Represent each job by a card containing arrival, remaining burst, and priority. Build FCFS, RR, NP and PP timelines independently. At each dispatch or arrival record the time, ready queue, selected job, run length, remaining work and reason for next event. For RR explicitly show arrivals during a time slice and queue order at its end. For priority distinguish an arrival that triggers a preemption from one that only triggers reevaluation. In the absence of ready work, advance to the next arrival and mark idle. Do not skip the initial idle interval. At completion, stop running the job. Use half-open intervals consistently; do not count the endpoint twice.

Use `S` = first start, `C` = completion, `A` = arrival, `B` = burst. Here `T = C − A`, `W = T − B`, `R = S − A`. These formulas are specific to the one-burst, no-blocking model; W includes time not executing from arrival through completion (including the ready wait in the explicit overhead variant). Response is first-dispatch delay, not application latency. Mean wait and mean response are arithmetic sums divided by four. Throughput is completed jobs / elapsed window from t=0 to last completion (jobs/ms), not native request throughput. Useful busy fraction is total required burst / elapsed × 100%; in the zero-overhead model this equals modeled busy fraction.

| Policy | Segment start/end | Ready queue at decision | Running job or idle | Remaining work | Reason for next event |
|---|---|---|---|---|---|
| | | | | | |

Complete one metrics table for each policy.

| Job | A | B | S | C | T | W | R |
|---|---:|---:|---:|---:|---:|---:|---:|
| A | | | | | | | |
| B | | | | | | | |
| C | | | | | | | |
| D | | | | | | | |

| Policy | Elapsed (ms) | Useful busy (ms) | Idle (ms) | Mean W (ms) | Mean R (ms) | Throughput (jobs/ms) | Busy fraction (%) |
|---|---:|---:|---:|---:|---:|---:|---:|
| FCFS | | | | | | | |
| RR | | | | | | | |
| NP | | | | | | | |
| PP | | | | | | | |

For the overhead variant, keep FCFS job order unchanged and insert 0.1 ms between consecutive different jobs, excluding initial dispatch, final exit and idle transitions. Preserve the original arrivals and bursts. Produce a fifth labeled timeline, per-job S/C/T/W/R, switch count and overhead duration, total useful work, idle, elapsed and useful fraction. Compare job D's ready wait and first response with zero-overhead FCFS. Scheduler work consumes time and is not automatically idle; distinguish useful fraction from total non-idle accounting. Do not extrapolate this chosen constant to hardware or a real OS.

Verify the schedule a second way: for each job sum all execution segments to its burst; sum ready-queue residence to W; check arrival eligibility, never-negative remaining work, no overlap on one logical context, full elapsed conservation, and `0 ≤ R ≤ W ≤ T` in this model. Verify completion of all four jobs and absence of idle while a job is ready except the defined overhead. Explain the trade-off for one short and one long task using your computed metrics. A finite schedule is not a general starvation proof. Give a separate example of a privilege-mode transition without context switching and a switch following a blocked thread. Native scheduling policies, CPU topology, priorities, timer events, runtime behavior and workload differ from this paper model. No priority, affinity or scheduler configuration changes.

### Step 5 — Concurrency, parallelism and synchronization (AC07–AC08)

**Two explicitly distinct workloads.** The original implementation step specifies 4 ms versus 2 ms and its reference calculations specify 6 ms versus 4 ms. Preserve both by treating them as separate teaching models; task durations below are an instructional clarification, not additional observations or a change to the original raw fixture. Use zero launch/switch/communication overhead, equal modeled logical contexts, no contention, and two independent jobs ready at time 0. Model P-PAR-A has durations 2 ms and 2 ms; model P-PAR-B has durations 4 ms and 2 ms. For each model draw one-context and two-context timelines; compute serial time, parallel makespan, ideal speedup and total CPU work. Then assume the second task must wait for the first result and calculate the dependency-limited time. Explain why concurrency can be interleaved on one context and why parallel execution requires multiple execution resources. Neither the observed native thread count nor the P CPU ratios guarantee ideal speedup.

**Counter trace.** Start with shared integer 20. Two actors each read, compute `old + 1`, and write. Draw an interleaving in which both increments are attempted but one update is lost. Then draw the serialized critical section protecting the entire read-modify-write. Show separate local temporaries and shared counter at every event. The original expected outcomes are explicitly specified by the roadmap: lost update 21, protected 22. Your task is to demonstrate the mechanism, not merely write the final value. A mutex must protect every access that participates in the invariant using the same lock and correct ownership discipline.

**Deadlock reasoning.** In a paper model, A holds lock L and waits for lock R while B holds R and waits for L. Draw a wait-for graph with correct edge direction (waiter → holder). Identify mutual exclusion, hold-and-wait, no forced preemption of held resources and circular wait. Explain how consistent global acquisition order prevents this circular-wait pattern if all participants follow it. Distinguish starvation (one actor indefinitely denied progress while others may progress) and livelock (actors keep responding/changing without useful progress) from blocked deadlock. Do not simulate these by running threads.

**Permit ledger.** Use a counting semaphore initialized to 2 in a balanced permit protocol for two worker slots. A obtains one, B obtains one, C requests while both held, A releases, C successfully obtains, B releases, C releases. Treat release and later successful acquisition as separate events for ledger clarity; this is a declared order, not a universal fairness guarantee. The invariant is `F + H = 2`, with free permits F and held permits H nonnegative. Waiting actors do not hold permits. A semaphore need not have mutex-style owner semantics; a semaphore initialized to one is not necessarily intrinsically capped at one. Balance releases by protocol.

| Event | Free F | Held H | Holding actors | Waiting actors | Invariant check |
|---|---:|---:|---|---|---|
| Initial | | | | | |
| A acquires | | | | | |
| B acquires | | | | | |
| C attempts | | | | | |
| A releases | | | | | |
| C acquires | | | | | |
| B releases | | | | | |
| C releases | | | | | |

**Queue readiness.** Queue starts empty; consumers C1 and C2 both wait using the same mutex and a condition variable; producer appends exactly one item while holding the mutex, notifies both, then releases. Show both possible consumer reacquisition orders. For each, the successful consumer removes one item under the lock; the other must recheck the predicate under the lock before acting. A wait releases the mutex as part of the wait operation and returns after reacquiring it under the specified model. Notification or spurious wakeup is not a reservation. Draw a predicate loop in plain language or pseudocode; no actual threading program. Keep condition state distinct from notification. At most one item can be removed, queue length must remain nonnegative.

**Atomic workflow.** A single atomic increment is useful for an isolated counter, provided the required memory-model and access contract holds. For limited inventory initially one, trace two actors each doing an atomic read then a separate conditional atomic decrement. Show how both can read one and both decrement, despite each individual operation being atomic. Propose a protected check-and-reserve critical section; explain the invariant `inventory ≥ 0` and why the whole logical operation must be guarded. Do not assume two separately atomic operations are one transaction. Native memory ordering and lock-free algorithm implementation are deferred.

| Requirement | Primitive selection and rationale | Invariant / failure mode |
|---|---|---|
| Exclusive counter update | | |
| Two worker slots | | |
| Wait for nonempty queue | | |
| Single indivisible increment | | |
| Limited-inventory check + reservation | | |

### Step 6 — IPC, creation, lifecycle and supervision (AC09–AC10)

**IPC architecture.** Draw manager request → local socket → worker and worker response → local socket → manager with separate address spaces, kernel-mediated endpoints and application-level framing for a stream protocol. A stream carries bytes, not one application message per read; choose an illustrative length-prefixed or delimiter framing contract, describe partial reads and bounded input interpretation without implementing it. A request identifier can associate a response with a request; it does not establish correctness by itself. Compare a shared-memory design: an explicitly mapped common region plus ownership/synchronization and a clear lifetime contract. Shared memory does not make all process heaps common; socket use does not mean a network connection is required in this local model. Discuss copying/coordination, isolation, backpressure and cleanup trade-offs without unmeasured latency claims. Do not start a socket, create a mapping, or run a pipe experiment.

**Original pipe model.** Capacity 5 bytes, initially empty, single writer endpoint reference and one reader. All listed writes/reads succeed as specified; byte-stream FIFO order, no extra writes. Producer writes `abc` (3 bytes), reader requests 2; producer writes `defg` (4), reader requests 3; writer closes its last write reference; reader requests remaining 2, then performs another positive-length read. Track occupancy and returned data. A close of the last writer does not discard buffered bytes; EOF occurs after drain, not merely on any close. A positive read request after the last writer closes and the buffer empties returns zero in the modeled POSIX pipe, not a data byte. If other write references existed, EOF would require their closure too. Real capacities and blocking/short I/O behavior depend on implementation and flags. This capacity is fictional, not a claim about PIPE_BUF or OS defaults.

| Step | Operation | Buffer before | Bytes written | Bytes returned / sequence | Buffer after | Writer refs | Result / reasoning |
|---|---|---|---:|---|---|---:|---|
| 0 | Initial | | | | | | |
| 1 | Write abc | | | | | | |
| 2 | Read 2 | | | | | | |
| 3 | Write defg | | | | | | |
| 4 | Read 3 | | | | | | |
| 5 | Close last write ref | | | | | | |
| 6 | Read 2 | | | | | | |
| 7 | Read again | | | | | | |

Verify after every step that `total written − total read = buffered bytes`, occupancy remains 0–5, and concatenated output equals the input byte sequence. No bytes are manufactured at EOF. Contrast empty-buffer waiting while a writer remains with EOF when all writers are closed.

**Lifecycle.** Draw an abstract Unix-like parent/child fork→exec→exit→wait sequence, mapping manager M to parent and W to child. Fork creates a new identity with a separate address-space abstraction, often initially shared physical backing via copy-on-write. The child can replace its program image with exec while retaining PID; the new image is not a second live identity. Spawn is a creation interface; on Windows CreateProcess creates a process with a primary thread and returns handles/IDs, and handle-based waiting and exit-code retrieval differ from POSIX wait status. Use the comparison as a conceptual path, not proof that P used a particular API. Explain ordinary fork/exec failures, why creation success does not certify service readiness, and decoded normal exit versus termination by signal. POSIX wait/waitpid reports child status; use the correct status interpretation, not raw status as an exit code or returned PID as exit code. No native process creation is required. The W1 row is not evidence of exec: the prior identity exited and was collected, the new start token differs and the parent differs.

Use original P lifecycle events to calculate request-to-exit latency and exit-to-collection delay separately. Explain cooperative shutdown: request recognized, stop accepting work, finish or safely cancel bounded work, release resources, exit, then verify outcome and status. Code 0 conventionally denotes normal success under the application contract, not proof of output integrity or persistence. P supplies normal exit and collection, not actual request completion, data flush or recovery guarantee. Do not compute lifetime from t=0 (first observation is not a creation time). Discuss a supervised manager, its child worker and an unrelated background job as distinct roles. A service definition/policy and a PID are different objects; restarting a process is not proof of readiness or recovery, and W1 cannot be assumed to be a supervised replacement. State explicitly that no real services or unrelated processes may be controlled.

### Step 7 — Engineering findings (AC04–AC05, AC10–AC12)

Write a short report structured as scope → evidence → calculations → interpretation → limitations → next diagnostic question. Use each conclusion's evidence locator. Distinguish factual supplied data from model calculations and hypotheses. Include at least two alternative CPU explanations and two memory explanations; for example, more useful compute versus more runtime overhead or spinning, and transient buffering versus changing resident mappings. These are alternatives to evaluate, not proven explanations. A sleeping leader does not establish all worker threads blocked. More CPU time is not necessarily better throughput; no completed request count or service time is supplied. A rise in RSS does not prove a memory leak; a normal exit does not prove persisted output. No observed lock acquisition history supports declaring deadlock. No inference about real workload speed, health, performance bottleneck or latency is justified by the paper scheduler. State the rejected interval and missing data explicitly. For a live appendix compare only actual helper behavior to its own specification, not P, and explain any mismatch without modifying the host.

Propose one future diagnostic question appropriate to Module 17 (`17-System-Performance-Measurement-and-Troubleshooting/`), not a new live experiment. For instance, formulate a question about whether increased CPU time corresponds to useful completed requests or overhead; identify metrics that would be needed, with units and observation scope. Do not collect them now or claim their values. Include a redaction and cleanup statement and a source-claim register. Tie kernel architecture claims and tool semantics to relevant module source register entries (R01/R04/R05/R09–R13/R16/R19–R27 as appropriate). In your learner report record source title, link, version/archive context if known, and the exact claim supported; do not invent versions or claim full normative verification. The project brief itself does not include an external bibliography. A source validates a mechanism or metric definition, not the fictional numerical outputs.

| Finding | Evidence locator and provenance | Interpretation / hypothesis | What would disambiguate | Limitation |
|---|---|---|---|---|
| | | | | |

### Step 8 — Independent verification, correction and assessment (AC12 and all criteria)

Before viewing answers, complete a second check using independent reasoning. Reconstruct counters from ratios, memory units from conversions, schedules by ready-time accounting and a second queue trace, synchronization from invariants, pipe output from byte sequences, lifecycle intervals from event timestamps, and architecture from privilege/ownership boundaries. A duplicate copy of the same equation is not an independent check. Compare against Section 7 only after preserving your first attempt. Record mismatches, cause, corrections and fresh recheck. A failed or unknown check is not silently passed; keep the original input and record changes in derived results only. Do not turn a source limitation into a fabricated observation.

| Check ID | Input and artifact locator | Independent method / invariant | Actual result PASS/FAIL/UNKNOWN | Correction and recheck |
|---|---|---|---|---|
| | | | | |

If a source or fixture conflict prevents an unambiguous conclusion, preserve it, state the model under which your claim is valid, and withhold unsupported conclusions. The earlier G cumulative-counter/lifetime inconsistency is specific to G and does not contaminate P. The two P parallelism descriptions are explicitly distinct workload models in Step 5. No original source values have been changed. The additional teaching assumptions and supplementary checks are not observations.

## 5. Report submission and evidence packet

Use these evidence identifiers consistently with the acceptance contract. Plain Markdown, calculator worksheets and legible hand-drawn diagrams are sufficient. If files are private, use local locators instead of uploading them. Do not edit the module tree. An optional appendix must be clearly separated from the fixed fictional data.

| ID | Deliverable | Assessment mapping |
|---|---|---|
| P-A00 | Project introduction, scope and environment; preflight and route | AC01, AC12 |
| P-A01 | Raw input and observation register; separate optional live appendix | AC03–05, AC12 |
| P-A02 | Architecture, process/thread and kernel diagrams | AC02–03, AC11 |
| P-A03 | Resource worksheet; CPU, RSS, validity, limitations | AC03–05 |
| P-A04 | Scheduling worksheet and overhead variant | AC06 |
| P-A05 | Concurrency and synchronization traces | AC07–08 |
| P-A06 | IPC, creation and shutdown diagrams and ledgers | AC09–10 |
| P-A07 | Engineering findings, hypotheses, future diagnostic question | AC04–05, AC10, AC12 |
| P-A08 | Verification, source records, corrections and cleanup | AC11–12, both vetoes |
| P-A09 | Acceptance register, reflection and retest evidence | AC01–12 |

### 5.1 Submission template (blank)

| Field | Learner record |
|---|---|
| Date, project alias and version | |
| Scope, route and tool/environment (if applicable) | |
| Authorization/preflight and stop rule | |
| P raw data locator, optional appendix locator | |
| Architecture and thread diagrams | |
| Resource worksheet and rejected intervals | |
| Four schedules and overhead variant | |
| Parallelism, counter, deadlock, permit and predicate traces | |
| IPC and lifecycle diagrams and ledgers | |
| Findings, hypotheses and next question | |
| Source claim record, redaction and cleanup | |
| Independent checks, corrections and acceptance register | |

| Claim ID | Supported claim | Register ID, title and source link | Version/archive context and section | Limitation |
|---|---|---|---|---|
| | | | | |

| Correction ID | Original derived result and reason | Corrected calculation / explanation | Fresh input and independent recheck | Date and status |
|---|---|---|---|---|
| | | | | |

## 6. Troubleshooting and acceptance procedure

| Problem | Safe response and remediation |
|---|---|
| CPU percentage unexpected | Check CPU-s vs ms, cumulative vs interval, denominator, identity and elapsed units; revisit L15 |
| Memory number inconsistent | Check KiB vs bytes, label, shared pages and same identity; revisit L07/L15 |
| PID reused or start unknown | Reject interval; do not signal or assume restart; revisit L05–06/L15–16 |
| Missing native field | UNKNOWN, separate P analysis; no extra installation or privilege |
| Incorrect scheduler trace | Check arrivals, RR queue order, tie rule, remaining work, initial idle, conservation; revisit L08–09 |
| Incorrect lock/semaphore/predicate | Check full critical section, ownership, permit balance and predicate recheck; revisit L11/L17 |
| Pipe ledger mismatch | Track FIFO bytes, occupancy and write-reference lifetime; revisit L12 |
| Confusing exit status with success | Distinguish request, exit, status collection and result verification; revisit L06/L13/L16 |
| Misclassified service or kernel | Separate purpose, management policy, process identity, privilege and modularity; revisit L14/L18 |
| Live sample unexpected or fails | Stop under safety rule, record unknown, use P; do not escalate |
| Evidence is copied or falsely labeled | Block grading, correct provenance, perform independent fresh-input work |

Read the formal [project acceptance criteria](project-acceptance-criteria.md) before scoring. 0 = unable/incorrect; 1 = guided/partial; 2 = independent correct explanation with verified evidence. Every AC01–AC12 must be 2; total 24/24 only after both mandatory vetoes pass. No grade until safety and evidence integrity pass. A high score cannot compensate for a single weak core criterion. A paper route may meet all analytical criteria; record live competency separately. No time-based pass. Use the blank register in the contract, with actual evidence, date, correction and recheck. Learner status remains NOT ASSESSED until genuine submission and verification. If a veto fails, stop unsafe activity and seek authorized help as needed; do not attempt dangerous remediation.

For a score below 2, revisit its listed lesson, explain the error, solve a fresh analogous model and verify independently. Fresh inputs should change arrival times/bursts or identity/counter values consistently; do not modify P itself or use final K as practice. An assistant/mentor can supply a new bounded paper case without requiring host actions. Preserve the first attempt. Only the failed criterion plus affected dependencies need retest unless a veto invalidates the evidence packet. See the contract for the full decision process. Project acceptance is not final module mastery. Continue to [practice questions](../practice-questions.md) and the separate [module review](../module-review-and-mastery-check.md) only at the prescribed readiness point; reserve K for that review.

---

## 7. Reference answer register — open only after independent attempt

The following are model calculations, not actual host observations or a learner's completed submission. Do not fill the acceptance register from this section. If you see these before attempting, treat the exercise as guided and arrange fresh-input verification. These explanations model the expected reasoning; your report must have your own diagrams, evidence and checks.

<details>
<summary>Open architecture and identity reference after completing Steps 2–3</summary>

### 7.1 Architecture and identity reference

```text
USER SPACE (separate protected address spaces)
+-----------------------------+    +-----------------------------+
| M0 manager (PID 6100)       |    | W0 worker (PID 6200)        |
| code, data/heap, descriptors|    | code, data/heap, descriptors|
| M-a PC/registers + stack    |    | W-a PC/registers + stack    |
| M-b PC/registers + stack    |    | W-b PC/registers + stack    |
+-----------------------------+    +-----------------------------+
   | control / data via API           | control / data via API
================ privilege and address-space checks ================
             Kernel: scheduler | memory | local IPC | I/O
                  | dispatch       | mapping         | driver
                  v                v                 v
                CPU               RAM              device
```

The conceptual cards are subsets, not actual TIDs. For t=4 W0 has 6200 R, 6201 S, 6202 R, and M has two native threads but unknown individual IDs/states. W0 has four at t=8; individual new thread details unknown. Shared code/data/heap and process-level resources coexist with per-thread execution state, stack and TLS. Separate address spaces are enforced by OS/hardware; controlled IPC or deliberate shared mappings allow exchange without granting arbitrary access. PID/PPID identity is scoped and not permission. M0 remains M0 in its three rows; W0 remains W0 in its first three; W1 cannot extend W0's series.

```text
Hypothetical file read (not observed P activity)
app/thread --control: read request--> library / syscall entry
                         | protected kernel access checks
                         v
                      cache lookup
              hit / data       miss / request
                |                    v
                |              I/O interface / driver --control--> device
                |                   data / completion <-- device
                +--------------------+ (possible blocking and wakeup)
                                     v
                      result/data copied or made available by OS contract
                                     v
                          return to user-space caller
```

A call may return to the same thread without a task switch; a block may allow the scheduler to dispatch another thread. The diagram is a simplified conventional kernel path, not a hardware trace. A valid five-sentence platform comparison: Linux supports Unix-like fork/exec/wait and spawn interfaces. macOS is Unix-like and exposes related interfaces, while also using its own kernel architecture and runtime policies. Windows CreateProcess creates a process and primary thread and exposes handle-based waiting/status APIs. Linux System Monitor or procps `ps`, Windows Task Manager/PowerShell, and macOS Activity Monitor expose process resource information under distinct definitions. Available columns, state notation, accounting windows, security checks and process-start behavior vary by platform and version.

```text
Modular monolithic (e.g. conventional Linux)     Microkernel (e.g. seL4-based design)
User: [App]                                     User: [App] [File svc] [Driver svc]
-------- privilege boundary --------             -------- privilege boundary --------
Kernel: scheduler, memory, VFS, drivers          Kernel: core scheduling, address
        built-in and loadable modules                    spaces, IPC mediation
-------- hardware interface --------             -------- hardware interface --------
CPU / RAM / devices                              CPU / RAM / devices
```

Service placement is implementation-dependent; the seL4 example illustrates possible user-space components around the kernel, not a claim that every seL4 system includes them. Modularity can ease organization and maintenance without moving a component into another protection domain. A monolithic in-kernel call may avoid a user-service IPC path, but a privileged bug can have broader consequences. A microkernel-based service split may aid fault containment and independent restart yet adds coordination/IPC and recovery design obligations. Neither model is universally faster or immune to faults. XNU and Windows are not pure examples of either simplified drawing. Tie actual architecture and platform claims to the register in your report.

</details>

<details>
<summary>Open resource calculations only after completing Step 3</summary>

### 7.2 CPU and RSS reference (CALC from P)

| Series | Interval (s) | Δc (CPU-s) | Δt (s) | U1 (%) | U8 (%) |
|---|---|---:|---:|---:|---:|
| M0 | 0–4 | 1 | 4 | 25 | 3.125 |
| M0 | 4–8 | 0.4 | 4 | 10 | 1.25 |
| M0 | 0–8 | 1.4 | 8 | 17.5 | 2.1875 |
| W0 | 0–4 | 8 | 4 | 200 | 25 |
| W0 | 4–8 | 2 | 4 | 50 | 6.25 |
| W0 | 0–8 | 10 | 8 | 125 | 15.625 |
| M0 + W0 | 0–4 | 9 | 4 | 225 | 28.125 |
| M0 + W0 | 4–8 | 2.4 | 4 | 60 | 7.5 |
| M0 + W0 | 0–8 | 11.4 | 8 | 142.5 | 17.8125 |
| W0→W1 | 8–12 | rejected | — | — | — |
| M0 | 8–12 | missing | — | — | — |

| Identity | t (s) | RSS KiB | RSS MiB | Change from compatible prior row (MiB) |
|---|---:|---:|---:|---:|
| M0 | 0 | 24576 | 24 | — |
| M0 | 4 | 24576 | 24 | 0 |
| M0 | 8 | 28672 | 28 | 4 |
| W0 | 0 | 98304 | 96 | — |
| W0 | 4 | 114688 | 112 | 16 |
| W0 | 8 | 106496 | 104 | -8 |
| W1 | 12 | 12288 | 12 | — |

Example for W0 first interval: `18 − 10 = 8 CPU-s`; `4 − 0 = 4 s`; `8/4 × 100 = 200%`; `8/(8×4) × 100 = 25%`. Reconstruct `25/100 × 8 × 4 = 8 CPU-s`. Its full delta is `8 + 2 = 10 CPU-s`, not an average of raw counters. M0's full delta is `1 + 0.4 = 1.4 CPU-s`. The combined common-window delta is `11.4 CPU-s`, total capacity `64 CPU-s`; selected process capacity share `17.8125%`. This does not describe unobserved processes, kernel accounting outside the selected counters, application throughput or system utilization. The aligned subinterval totals 9 and 2.4 add to 11.4. Both subintervals are four seconds; time-weighting the subinterval ratios gives the same full-window ratios. For W0 the `R` leader state and high average CPU ratio are compatible with multithreaded activity but not proof of which threads ran at which instant.

W1's 0.2 CPU-s is a separate cumulative counter; reject W0→W1 even if a numerical subtraction were nonnegative. M0 has no t=12 row; no extrapolation. Memory: M0 +0 then +4 MiB; net +4; W0 +16 then −8 MiB; net +8; W1 12 MiB separately. Reconstruct e.g. `104×1024 = 106496 KiB`. Do not add M and W RSS to estimate unique RAM: shared physical backing can be counted more than once. A changed count or RSS can motivate a question, not a leak diagnosis.

</details>

<details>
<summary>Open scheduling reference only after completing Step 4</summary>

### 7.3 Original scheduling register (CALC; no native scheduling observed)

**FCFS**: idle[0,1) → A[1,7) → B[7,10) → C[10,12) → D[12,13).

| Job | First S | Complete C | Turnaround T | Wait W | Response R |
|---|---:|---:|---:|---:|---:|
| A | 1 | 7 | 6 | 0 | 0 |
| B | 7 | 10 | 8 | 5 | 5 |
| C | 10 | 12 | 8 | 6 | 6 |
| D | 12 | 13 | 4 | 3 | 3 |

Mean wait = 14/4 = 3.50 ms; mean response = 14/4 = 3.50 ms. Busy 12 ms, idle 1 ms, elapsed 13 ms; busy fraction 92.31%. Throughput 4/13 jobs/ms (t=0 to final completion).

**RR**: idle[0,1) → A[1,3) → B[3,5) → A[5,7) → C[7,9) → B[9,10) → A[10,12) → D[12,13).

| Job | First S | Complete C | Turnaround T | Wait W | Response R |
|---|---:|---:|---:|---:|---:|
| A | 1 | 12 | 11 | 5 | 0 |
| B | 3 | 10 | 8 | 5 | 1 |
| C | 7 | 9 | 5 | 3 | 3 |
| D | 12 | 13 | 4 | 3 | 3 |

Mean wait = 16/4 = 4.00 ms; mean response = 7/4 = 1.75 ms. Busy 12 ms, idle 1 ms, elapsed 13 ms; busy fraction 92.31%. Throughput 4/13 jobs/ms (t=0 to final completion).

**NP**: idle[0,1) → A[1,7) → B[7,10) → D[10,11) → C[11,13).

| Job | First S | Complete C | Turnaround T | Wait W | Response R |
|---|---:|---:|---:|---:|---:|
| A | 1 | 7 | 6 | 0 | 0 |
| B | 7 | 10 | 8 | 5 | 5 |
| C | 11 | 13 | 9 | 7 | 7 |
| D | 10 | 11 | 2 | 1 | 1 |

Mean wait = 13/4 = 3.25 ms; mean response = 13/4 = 3.25 ms. Busy 12 ms, idle 1 ms, elapsed 13 ms; busy fraction 92.31%. Throughput 4/13 jobs/ms (t=0 to final completion).

**PP**: idle[0,1) → A[1,2) → B[2,4) → B[4,5) → C[5,7) → A[7,9) → D[9,10) → A[10,13).

| Job | First S | Complete C | Turnaround T | Wait W | Response R |
|---|---:|---:|---:|---:|---:|
| A | 1 | 13 | 12 | 6 | 0 |
| B | 2 | 5 | 3 | 0 | 0 |
| C | 5 | 7 | 3 | 1 | 1 |
| D | 9 | 10 | 1 | 0 | 0 |

Mean wait = 7/4 = 1.75 ms; mean response = 1/4 = 0.25 ms. Busy 12 ms, idle 1 ms, elapsed 13 ms; busy fraction 92.31%. Throughput 4/13 jobs/ms (t=0 to final completion).

Independent checks: all four jobs complete; the total required work is `6+3+2+1 = 12 ms`, the initial idle is 1 ms, elapsed 13 ms. Per-job time must be conserved; ready-time trace reproduces W. In RR at time 3 B has arrived and enters before A requeues; at 5 C is behind A but ahead of B requeue; at 9 D arrives before C would requeue, but C has completed and does not requeue. The next job is B, already waiting, not D. At time 4 in PP B remains running despite C's arrival because B has higher priority; adjacent B segments are not a B→B context switch. D arrives at 9 and preempts A. A lower mean response under a particular policy does not guarantee every job has improved turnaround or no starvation under continued arrivals. Compare D's response and A's turnaround from your own table.

### FCFS with 0.1 ms switching penalty

```text
idle [0,1) → A [1,7) → overhead [7,7.1) → B [7.1,10.1)
→ overhead [10.1,10.2) → C [10.2,12.2) → overhead [12.2,12.3)
→ D [12.3,13.3)
```

| Job | S | C | T | W | R |
|---|---:|---:|---:|---:|---:|
| A | 1 | 7 | 6 | 0 | 0 |
| B | 7.1 | 10.1 | 8.1 | 5.1 | 5.1 |
| C | 10.2 | 12.2 | 8.2 | 6.2 | 6.2 |
| D | 12.3 | 13.3 | 4.3 | 3.3 | 3.3 |

Mean W and R each `(0+5.1+6.2+3.3)/4 = 3.65 ms`; throughput `4/13.3 ≈ 0.300752 jobs/ms`; useful work 12, idle 1, overhead `3×0.1 = 0.3 ms`, elapsed 13.3 ms; useful fraction `12/13.3 × 100 ≈ 90.23%`. If overhead is counted as non-idle CPU activity in this model, non-idle fraction is `12.3/13.3 × 100 ≈ 92.48%`, a distinct quantity. D response and wait 3.3 vs 3.0 ms with no overhead. The exact sum `12+1+0.3=13.3` verifies elapsed conservation. No claim about actual hardware cost.

</details>

<details>
<summary>Open concurrency and synchronization reference only after completing Step 5</summary>

### 7.4 Parallelism and synchronization

```text
P-PAR-A (2 ms + 2 ms):
One context: C0: J1[0,2) J2[2,4)
Two contexts: C0: J1[0,2); C1: J2[0,2)
P-PAR-B (4 ms + 2 ms):
One context: C0: J1[0,4) J2[4,6)
Two contexts: C0: J1[0,4); C1: J2[0,2) idle[2,4)
```

| Model | Total useful work | Serial time | Parallel makespan | Ideal speedup | Dependent makespan |
|---|---:|---:|---:|---:|---:|
| P-PAR-A | 4 CPU-ms | 4 ms | 2 ms | 2× | 4 ms |
| P-PAR-B | 6 CPU-ms | 6 ms | 4 ms | 1.5× | 6 ms |

Independent tasks use ideal `max(b1,b2)` on two contexts; a dependency requires `b1+b2` here. These are two different workloads, not competing answers for the same input. Both retain the original roadmap timing examples. No host performance is established.

| Event | Actor A local | Actor B local | Shared counter |
|---|---|---|---:|
| Initial | — | — | 20 |
| A reads | 20 | — | 20 |
| B reads | 20 | 20 | 20 |
| A computes | 21 | 20 | 20 |
| B computes | 21 | 21 | 20 |
| A writes | 21 | 21 | 21 |
| B writes | 21 | 21 | 21 |

Serialized: A acquires mutex, reads 20, computes 21, writes 21, releases; B acquires same mutex, reads 21, computes 22, writes 22, releases. Reverse serialized order also yields 22. Wait graph `A → B → A` exists if both wait while retaining opposite locks. Acquiring L before R consistently removes this circular pattern; it is not a general guarantee against all liveness failures. Starvation differs from deadlock; livelock involves activity without useful progress.

| Event | Free F | Held H | Holders | Waiter | F+H |
|---|---:|---:|---|---|---:|
| Initial | 2 | 0 | — | — | 2 |
| A acquires | 1 | 1 | A | — | 2 |
| B acquires | 0 | 2 | A,B | — | 2 |
| C attempts | 0 | 2 | A,B | C | 2 |
| A releases | 1 | 1 | B | C | 2 |
| C acquires | 0 | 2 | B,C | — | 2 |
| B releases | 1 | 1 | C | — | 2 |
| C releases | 2 | 0 | — | — | 2 |

The temporary free permit at A release is a modeled boundary before C's acquisition; real handoff details and ordering differ. For condition variables, first C1 or C2 reacquires the mutex, sees Q=1, removes it (Q=0), releases. The second reacquires, sees Q=0, waits again by releasing the mutex through the condition wait. Both orders produce one removal. The correct protocol is `acquire mutex; while queue empty: wait (releases and later reacquires mutex); remove one item; release mutex`. Notification is not ownership. Atomic inventory read A=1, read B=1, decrement A→0, decrement B→−1 violates inventory nonnegativity. Guard check and reserve together; if the first reserves, the second sees 0 and declines. Mutex for critical section, semaphore for bounded slots, condition variable for predicate wait, atomic increment for isolated counter; not interchangeable contracts.

</details>

<details>
<summary>Open IPC, lifecycle and findings reference only after completing Steps 6–8</summary>

### 7.5 IPC and lifecycle reference

```text
M0 [request frame + request ID] -> local endpoint
          | kernel-mediated byte stream / application framing |
W0 [parse complete request, process, produce response] <- local endpoint
W0 response frame -> kernel-mediated channel -> M0 parse/match request ID
Alternative: M0 mapping <-> explicitly shared region <-> W0 mapping
             access/synchronization and lifetime policy required
```

The schematic does not promise that every request is delivered, decoded or persisted. Partial read and write behavior must be handled by real application code later. The pipe trace:

| Event | Buffer before | Bytes in | Bytes out / returned | Buffer after | Writer refs |
|---|---|---:|---|---|---:|
| Initial | empty | 0 | 0 | empty | 1 |
| Write abc | empty | 3 | 0 | abc | 1 |
| Read 2 | abc | 0 | 2 / ab | c | 1 |
| Write defg | c | 4 | 0 | cdefg | 1 |
| Read 3 | cdefg | 0 | 3 / cde | fg | 1 |
| Close last writer | fg | 0 | 0 | fg | 0 |
| Read 2 | fg | 0 | 2 / fg | empty | 0 |
| Read again | empty | 0 | 0 / EOF | empty | 0 |

Total written `3+4=7`, returned `2+3+2=7`, concatenated `ab+cde+fg = abcdefg`. At every boundary buffer length equals cumulative in minus out, never above 5. Closure preserves the remaining 2 bytes until consumed. A further positive-length read returns EOF with last writer closed and empty buffer. With writer still open and no bytes a blocking read would wait instead. No assumption about real buffer sizes.

```text
Conceptual Unix-like route (not proof of API used in P):
M0 parent -> fork -> child W0 with new identity -> exec (same child PID)
M0 continues / waits for status                     |
                          normal exit (decoded 0) <-+
M0 collects child status -> no remaining unreaped termination record for W0
Windows alternative: create process + primary thread; wait on handle;
                     query exit code according to API contract; close owned handles.
```

P events: request 10 s, exit 11 s, parent collection 11.2 s. Request-to-exit `11−10=1 s`; collection delay `11.2−11=0.2 s`; request-to-collection 1.2 s is distinct. Neither establishes the worker's total lifetime, successful persistence or the actual time of request recognition. Exit code 0 is a convention under an application contract; distinguish a decoded normal exit from signal termination. The parent must distinguish the returned child identifier from decoded exit code. W1 at 12 s is another process identity, not evidence of an exec or manager restart. M continues as a fictional supervised service, its worker is a child (not necessarily a separately managed service), and a background job need not be supervised or survive logout. No actual manager/control operation is authorized.

### 7.6 Findings reference (illustrative, not a learner report)

W0's selected-process CPU-time ratio falls across the two valid windows, and the RSS first increases then decreases; M0 changes more modestly. Possible CPU interpretations include useful parallel work in the first window or computation/runtime overhead; possible memory interpretations include temporary buffering or changing resident page populations. To distinguish them would require compatible workload, request outcome and resource accounting evidence beyond P. No request count or completion latency is supplied; a high CPU ratio is not throughput. Three snapshots cannot establish a leak, sustained blocking or a deadlock. The W1 counter and RSS are excluded from W0's trend; no M observation is supplied at 12 s. Normal exit and collected code are known but not application persistence or service recovery. One future diagnostic question: how does verified completed work per unit of elapsed time change alongside process CPU-time ratios for a fixed workload? Future evidence could include time-aligned completed-work counts, CPU seconds, workload definition and a compatible observation window; do not perform this investigation here.

A complete report must attach its own raw register, diagrams, calculations, alternative hypotheses, verification, source locators, redaction and cleanup records. If a paper route was selected, record SAMPLE and live not exercised. If live selected, record only actual facts and any unknowns. The reference answer provides neither an acceptance score nor a completed evidence packet. Recheck every required criterion independently.

</details>

## 8. Final handoff and completion record

Update [learning notes](../learning-notes.md) with project artifact locators, unresolved gaps, corrections, one new insight and a later diagnostic question. Complete the actual acceptance register only after all criteria and both vetoes are independently satisfied. Record project status, evidence path, route, live observation exercised/not exercised, date and reviewer/self-review. Acceptance is 24/24 with both vetoes passing; if not achieved, remediate and repeat fresh checks. The separate final module knowledge/practical gate remains mandatory; K is reserved. Do not advance to Module 09 until the module-level mastery requirements are met. File development and learner mastery are different statuses.
