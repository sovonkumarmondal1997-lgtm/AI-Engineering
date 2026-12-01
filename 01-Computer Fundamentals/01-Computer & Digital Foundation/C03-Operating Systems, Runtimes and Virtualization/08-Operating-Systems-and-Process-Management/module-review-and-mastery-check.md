# Module Review and Mastery Check — Module 08: Operating Systems and Process Management

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/` (Stage 0)  
**Category:** `C03-Operating Systems, Runtimes and Virtualization/`  
**Module:** `08-Operating-Systems-and-Process-Management/`  
**File:** `module-review-and-mastery-check.md`  
**Version:** 1.0 — independent summative assessment reference  
**Learner completion status:** Not assessed. Do not interpret the existence of this file, the answer key or the curriculum tree as evidence of mastery.

## 1. Purpose and assessment contract

This is the final independent assessment for Module 08, not another guided lesson and not the final Stage 0 capstone. You must independently explain OS responsibilities and protection boundaries, trace execution, calculate resource and scheduling quantities, reason about synchronization, select IPC and lifecycle mechanisms, compare kernel architectures, and substantiate conclusions with safe, reproducible evidence. The earlier lessons explain the mechanisms; this file tests whether you can transfer that knowledge to unfamiliar inputs.

The assessment has a closed-notes knowledge component (KQ01–KQ20), a fresh practical component (K), and a cumulative evidence audit. No new live experiment is required. Paper, calculator and the supplied fictional data are sufficient. Live-tool competency is recorded separately, and never inferred from a sample. Complete the assessment in the stated order. This document contains a reference key later; do not scroll to or open it until the corresponding independent attempt is saved. A collapsed section is a convenience, not an exam-security mechanism; some Markdown viewers render it openly. If necessary have an assessor hold the key and present only the task sections. If you have already seen K, use a new assessed instance with different inputs; do not declare it unseen.

| Gate | Requirement | Evidence |
|---|---|---|
| Entry | All 18 lesson gates and notes, guided and independent labs, project AC01–AC12 at 2, both vetoes pass | Prior learner records |
| Knowledge | At least 16/20, every starred core item correct and explained | Closed-notes answer packet |
| Practical | Eight K tasks, each scored 2 | Independent K evidence, then verification |
| Cumulative competencies | O01–O10 each independently demonstrated at 2 (O07 analytical) | Cross-reference actual prior and K evidence |
| Safety and evidence integrity | Both pass, no grade on failed veto | Signed/dated or self-attested audit |
| Exit | All applicable gates pass; record separate live status | Final register, corrections, evidence links |

### 1.1 Sequence and navigation

```text
Prior learning and actual evidence
  -> admission audit (do not open K until ready)
  -> closed-notes KQ attempt -> save original answers
  -> fresh K attempt -> save original traces and assumptions
  -> independent verification -> reference comparison
  -> classify errors -> targeted review -> fresh reassessment where required
  -> both vetoes pass + knowledge threshold + every practical and outcome gate
  -> dated module exit decision -> handoff readiness (await instruction)
```

Use the following files to locate evidence, not as proof of competency. If an earlier gate has not passed, stop at the admission audit and remediate there first. Use the references after the closed-notes attempt, not during it.

| File | Role |
|---|---|
| [README](README.md) | Module scope, route and prerequisites |
| [Learning notes](learning-notes.md) | Actual lesson scores, observations, source and correction records |
| [Practice questions](practice-questions.md) | Formative Q01–Q36, remediation and retests |
| [Lab README](Labs/README.md) | Laboratory route, preflight and evidence contract |
| [Guided lab](Labs/01-inspect-processes-threads-and-resource-usage-guided-lab.md) | Guided G methodology and verified learner work |
| [Independent lab](Labs/02-independent-practice-and-evidence.md) | Independent I evidence |
| [Project README](Projects/README.md) | Project admission and deliverable map |
| [Project acceptance contract](Projects/project-acceptance-criteria.md) | Detailed AC01–AC12 scoring and vetoes |
| [Practical project](Projects/01-inspect-processes-threads-and-resource-usage.md) | Project P evidence and acceptance record |

### 1.2 Outcome-to-evidence map

The following are the module's original outcomes. The outcome evidence column describes where to find the relevant tasks; the assessor must inspect the learner's actual work, not just the reference solution.

| ID | Independently demonstrate (master now) | Evidence |
|---|---|---|
| O01 | Describe abstraction, isolation, resource ownership, and OS versus kernel | L01–04 diagrams and comparison |
| O02 | Distinguish program, process, PID, TID, parent and child, exit and image replacement | L05–07, L16 lifecycle trace |
| O03 | Trace ready/running/blocked states and distinguish mode transitions from switches | L08 timeline |
| O04 | Solve FCFS, RR and priority scheduling examples under stated assumptions | L09 calculations, project |
| O05 | Distinguish concurrency, parallelism and common concurrency failures | L10–11 interleaving and wait graph |
| O06 | Select IPC, graceful shutdown and supervised execution patterns | L12–14 workflow |
| O07 | Inspect permitted sample processes/threads, interpret CPU time and memory metrics | L15, labs and project |
| O08 | Compare mutex, semaphore, condition variable and atomic operations | L17 table and traces |
| O09 | Compare kernel architectures without treating modularity as exclusive | L18 diagram |
| O10 | Perform an evidence-backed investigation, distinguish unknown from absent, clean up safely | project and final gate |

| Review gap | Revisit the exact lesson(s) | Fresh evidence to produce |
|---|---|---|
| Abstraction and hardware mediation | [L01](01-what-an-operating-system-does.md), [L02](02-windows-linux-macos-and-unix-like-systems.md), [L03](03-kernel-user-space-and-privilege-modes.md), [L04](04-system-calls-and-hardware-access.md) | Authorized request path, family comparison, distinct protection and scheduling events |
| Identity and execution resources | [L05](05-programs-executables-processes-and-process-identifiers.md), [L06](06-process-creation-lifecycle-and-exit-status.md), [L07](07-threads-and-process-resource-sharing.md), [L16](16-process-creation-fork-exec-wait-and-spawn.md) | New process identity ledger, program-image trace, resource ownership and status decoding |
| Scheduling and execution | [L08](08-process-states-scheduling-and-context-switches.md), [L09](09-preemptive-scheduling-priorities-and-fairness.md) | Fresh timelines, all per-job metrics and independent ready-time check |
| Concurrency | [L10](10-concurrency-versus-parallelism.md), [L11](11-race-conditions-locks-and-deadlock-intuition.md), [L17](17-mutexes-semaphores-condition-variables-and-atomic-operations.md) | Lost update and serialized correction, permit and predicate ledger, wait-for graph |
| Communication and service lifecycle | [L12](12-interprocess-communication-pipes-shared-memory-and-sockets.md), [L13](13-signals-and-graceful-termination.md), [L14](14-services-daemons-and-background-jobs.md) | New IPC flow, byte accounting, shutdown and readiness distinction |
| Observation and interpretation | [L15](15-process-inspection-task-manager-and-system-monitor.md) | New identity-validated CPU/RSS worksheet, limitations and evidence labels |
| Kernel design | [L18](18-monolithic-microkernel-and-modular-kernel-architecture.md) | Privilege and service placement comparison with qualified trade-offs |

### 1.3 Admission record (complete before the assessment)

| Admission item | Actual evidence ID / location | Decision |
|---|---|---|
| Stage 0 prerequisite gates (00–07), Module 08 entry diagnostic | [fill] | Pending |
| 18 lesson notes and independent lesson gates | [fill] | Pending |
| Formative Q01–Q36 and remediation records | [fill] | Pending |
| Guided lab G gate | [fill] | Pending |
| Independent lab I gate | [fill] | Pending |
| Project P acceptance AC01–AC12 = 24/24 | [fill] | Pending |
| Safety and evidence integrity passed in prior activities | [fill] | Pending |
| K not previously seen, or new equivalent assessment designated | [fill] | Pending |
| Current route and evidence workspace | [fill] | Pending |
| Entry decision and date | [fill] | Not assessed |

The formative question bank is a learning tool; its results are not a replacement for either the knowledge or practical summative assessment. Where a prior file specifies an additional gate, record its actual result. Missing permission or native tools is not a mastery failure on the analytical route: select SAMPLE instead. No software installation, new account, administrator access or GPU is necessary.

## 2. Safety, provenance and assessment boundaries

Use paper and the provided fictional K data for the final check. The table below reproduces the module-wide safety contract so earlier evidence can be audited. It does **not** authorize a new live experiment during K. Never obtain real PIDs matching the fictional PIDs, send signals, alter priority or start workloads to simulate K. All scheduling, lock, pipe, process-creation and shutdown traces are paper models only. Do not run the optional helper again simply to pass K.

| Boundary | Permitted / required | Prohibited |
|---|---|---|
| Scope | A new disposable, learner-owned sample app/helper or supplied synthetic data | Other users' workloads; important personal apps, unsaved work, production or security software |
| Inspection | Read-only selected rows; no modification; GUI preferred | Full command-line arguments, environments, credential inspection, raw memory, debug attachment, privileged tracing |
| Process control | Normal close of own empty app; optional helper automatic exit or Ctrl+C in its own foreground terminal | End task, force quit, arbitrary PID signals, group termination, service stop/restart, changes to startup |
| Workload | One foreground helper at a time, one explicitly created worker thread, five samples, one small fixed computation, normal ~12 s duration; no child launches by helper | Fork loops, recursive spawning, unbounded CPU loops, memory pressure/exhaustion, persistent deadlocks/races, real contention stress |
| Resources | No deliberate bulk allocations or file/network I/O by helper; fixed tiny calculation, interpreter and monitor baseline overhead variable | Tuning priorities/affinity/quotas, real-time settings, scheduler/kernel parameters, services, driver or OS modifications |
| Observation | Three to five snapshots nominally 3 s apart, at most 30 s per run and 2 live runs per activity, cool-down between; no background logger | Continuous profiling, long-running observation, intrusive tracing or repeated stress |
| Evidence | Alias sample process `P1`, thread `T1` etc.; timestamp, tool, version, metric labels, units, ownership, provenance, limitation, cleanup | Unredacted usernames, paths, command-line arguments, system identifiers, credentials, unrelated processes or full desktop screenshots |

Seven preflight questions for reviewing any earlier live observation: (1) Was the environment and process authorized? (2) Was the OS/guest and existing tool identified? (3) Was the sample disposable, without important unsaved data? (4) Was a normal exit and cleanup route known? (5) Was every action read-only or explicitly permitted? (6) Were duration and resource limits understood? (7) Was redaction and evidence storage planned? For the K paper route, record SAMPLE, no real target, no commands and no runtime cleanup required. Do not mark a fictional process as actually owned or inspected. Retain sample values separately from your calculations.

Earlier optional live runs are bounded: one helper, one explicitly created worker, no children, five samples, one fixed sum, approximately 12 seconds under ordinary conditions, three to five snapshots nominally 3 seconds apart, no more than 30 seconds per run, no more than two runs per activity, cooldown. These are procedural limits, not guaranteed OS quotas. If authorization or identity is uncertain, stop. Never remediate an unsafe condition with elevation or a forced stop. For a prior live helper only, its existing approved procedure allows automatic exit or one Ctrl+C in its own foreground terminal if necessary; a normal close is the alternative for an owned empty GUI sample. Do not repeatedly interrupt, kill, reboot or modify a service. Seek authorized support if normal recovery fails. If evidence contains sensitive information, follow the authorized correction procedure, not a broader collection.

| Label | Meaning | Required provenance |
|---|---|---|
| FACT | Documented mechanism | Relevant source, platform/version, access date |
| MODEL | Simplifying assumptions | Stated execution rules, scope and exclusions |
| SAMPLE | Fictional supplied input | Fixture and unchanged rows |
| CALC | Derived result | Inputs, formula, units and verification |
| OBS | Actual dated observation | Approved environment, process identity, tool, timestamp, metric and units |
| UNKNOWN | Not accessible or not established | Reason and consequence |
| DESIGN | Educational choice | Declared, not a measurement or platform guarantee |

Two mandatory vetoes apply to the complete evidence record. A safety violation (unauthorized control, critical service changes, elevated actions, unbounded workloads, sensitive data collection or disregarding a stop rule) blocks practical assessment regardless of other scores. A provenance violation (invented observations, guessed values, hidden failures, SAMPLE presented as OBS, or claiming an unperformed test passed) invalidates the affected evidence. No grade until both vetoes pass. Record the incident, stop any unsafe activity, correct with authorized support where appropriate and reassess with fresh inputs and honest records. Never rewrite the raw record to conceal a problem. A missing metric honestly labeled UNKNOWN is not the same as an invented zero.

## 3. Closed-notes knowledge assessment — KQ01–KQ20

**Stop if admission is incomplete.** Set up paper or a private document and a calculator. No notes, answer key, prior solutions, search, AI assistance or worked examples during the first attempt. An assessor may present the questions without the remainder of this file. No time-based grading requirement. Record start/end time for reproducibility if useful, not as a performance score. Draw and explain, not merely select a term. Use units and specify the model when relevant. Save the original attempt before checking. The star is the original mandatory core marker; every starred answer must be correct with explanation. Each question is worth exactly one point if fully correct and explained, otherwise zero. No half credit.

| ID | Summative question |
|---|---|
| KQ01* | Draw path from two protected processes through kernel to storage and show an allowed syscall and forbidden direct memory access. |
| KQ02 | Explain OS kernel vs distro vs complete OS and two OS compatibility factors. |
| KQ03* | In an authorized read that blocks, separate mode transition, scheduling and device event. |
| KQ04* | Two rows PID 900 with different start time; can CPU deltas be joined? Why? |
| KQ05 | Distinguish parent ID, process ID, native thread ID and window. |
| KQ06* | Child exits normally code 4, parent waits: what values/meaning are separate? |
| KQ07 | Two threads share heap, separate stacks; why aren't stacks necessarily protected from each other? |
| KQ08* | Model task CPU 3 ms, ready wait 2 ms, blocked 5 ms; turnaround? Why can't W=T−B alone be used? |
| KQ09 | Explain RR quantum trade-off and one starvation possibility in priority scheduling. |
| KQ10 | Four tasks on two contexts; why is physical core count not equivalent to software thread count? |
| KQ11* | X=2; A/B read then both increment then write; explain lost update and safe protection. |
| KQ12 | Draw two-lock circular wait and explain one condition removal; distinguish livelock. |
| KQ13 | Compare pipe, shared memory and socket, with one failure/overhead consideration each. |
| KQ14* | A pipe's producer closes but another write end remains open; does empty imply EOF? |
| KQ15* | Unknown important process uses high CPU; what is safe action? Why not force termination? |
| KQ16 | Service restarts unexpectedly; why process existence doesn't prove readiness? |
| KQ17* | 5 s wall, Δc=12 CPU-s, N=8; both ratios and limitation. |
| KQ18* | In Unix fork+exec, distinguish new PID from changed image and compare Windows CreateProcess. |
| KQ19* | Condition wait returns, predicate false; explain mutex and recheck, atomicity limitation. |
| KQ20 | Compare modular monolithic vs microkernel and why taxonomy doesn't guarantee reliability. |

Record the initial attempt without pre-filling any answer. For each KQ write your own answer, diagram or calculation and a short justification. At the end of the attempt record whether it was genuinely closed notes. A prior attempt with the answers visible is useful practice but not independent evidence. Use new prompts for the reassessment. Do not consult the key yet.

| Attempt ID | Date | Closed-notes status | Original answer packet | Assistance/answer exposure | Assessor/self-check |
|---|---|---|---|---|---|
| [fill] | [fill] | [yes/no/unknown] | [path or ID] | [none or explain] | [fill] |

## 4. Fresh practical assessment — K (SAMPLE)

**Do not start until ready.** No new live experiment. These are supplied fictional data for a Linux-style native observation model, not a promise about the learner's machine or a benchmark. K0 uses PID 7300 and PPID 7200, has the same start identity for the first three rows and two native threads in the supplied snapshot. The fourth row is a different identity, K1, even though the numeric PID matches. Fixed available logical CPU contexts N = 4. CPU-s is cumulative user-plus-system process CPU time in the model. RSS KiB is resident memory under the sample accounting convention; it is not unique physical memory ownership. At t=3 s, TIDs 7300 and 7301 are both R (running/runnable in this Linux-style model); this is a state snapshot, not proof of simultaneous execution. At t=7 s cooperative stop is requested for K0; at t=8 s it exits normally with code 0; at t=8.1 s the parent collects its status. The actual physical CPU, launch instant, application output and other system workloads are not specified. Do not infer them.

| t (s) | PID | Identity | Threads | CPU-s | RSS KiB |
|---:|---:|---|---:|---:|---:|
| 0 | 7300 | K0 | 2 | 1.0 | 16384 |
| 3 | 7300 | K0 | 2 | 5.5 | 20480 |
| 6 | 7300 | K0 | 2 | 6.1 | 18432 |
| 9 | 7300 | K1 | 1 | 0.2 | 8192 |

Treat the scheduling experiment below as a **separate** one-context paper model. It is not an observed scheduling trace of K0 or K1. All jobs have one CPU burst, integer milliseconds, no I/O, zero switching overhead, no additional work. Lower priority number means higher priority in this teaching model. Ties use input order. RR quantum = 2 ms; admit arrivals up to a slice end before requeueing the unfinished job. Use half-open intervals [start,end). Non-preemptive priority is an optional cross-check, not an additional mandatory K task. The original task requires FCFS, RR and preemptive priority. Do not alter original inputs.

| Job | Arrival A | Burst B | Priority |
|---|---:|---:|---:|
| A | 0 | 2 | 1 |
| B | 1 | 5 | 2 |
| C | 6 | 3 | 0 |

### 4.1 Eight required tasks

Complete the following without the reference answers. Save your own traces, equations and diagrams, then independently verify them using a calculator, manual second derivation or relevant permitted documentation. You may use the previous lesson material and authoritative register for verification after producing the independent initial solution, but cannot substitute a copied trace for reasoning. Explain any source-assisted correction. Task scores are 0 = incorrect/unable, 1 = partial/guided, 2 = independently correct with reproducible evidence. All eight at 2 are required; a total is not an averaging mechanism.

#### KT01 — Architecture, state, identity and route

Draw two separate address spaces (K0 and a conceptual parent), each with program image, private execution resources, shared per-process resources and thread cards. Represent K0's two supplied TIDs explicitly; label parent thread count as unspecified. Include scheduler, memory management, device/I/O interface, permitted syscall path, hardware and privilege boundary. Label an authorized read branch that hits a cache and one that waits for a device; indicate a forbidden direct access to another process's private memory in the absence of permission. Distinguish a process identifier from start identity and a thread identifier. Explain R and the difference between ready, executing and blocked; state why two R entries do not prove two contexts execute simultaneously. Choose a safe route for K. Explain why neither a parent ID nor a PID gives permission to stop the target. Evidence: K-A01 diagram and identity table. A valid diagram may use ASCII and need not match the reference layout.

#### KT02 — Resource accounting and identity validation

Keep the original observation table unchanged. Build an interval ledger for 0–3, 3–6, 0–6 and 6–9 s. For valid intervals show start and end identities, elapsed time, counter difference, one-context-equivalent CPU usage and fixed N whole-capacity percentage. Reject invalid intervals with a reason before arithmetic; never treat a reused PID as a continuous counter. Convert all RSS values to MiB but do not append K1 to the K0 series. Report K0's changes by interval and overall; name a limitation of RSS and at least two plausible hypotheses for changes without diagnosing a leak. Verify all calculations using a second derivation (weighted interval reconstruction and inverse unit conversion). Keep units CPU-s, s, KiB, MiB distinct. Explain why process CPU rate alone does not establish latency, throughput, correctness or whole-system utilization. Evidence: K-A02 worksheet, exact equations, invalid interval record and verification.

#### KT03 — Scheduling and metric verification

Construct FCFS, RR q=2 and preemptive priority timelines from the separate scheduling input. In RR retain quantum boundaries even when the same job runs consecutive slices; in preemptive priority re-evaluate on arrival, but do not count a non-switch as a switch. Indicate first start S, completion C, turnaround T, ready waiting W, first response R for every job, mean wait and mean response, useful busy time, idle time, elapsed time, busy fraction and throughput. Write the equations and units. Show why W=T−B is valid for this single-burst no-block model and would not suffice for a blocked job. Verify each burst is fully conserved, no run begins before arrival, no negative remaining work, no idle interval with runnable work, and independently sum ready intervals. Compare at least one response and waiting trade-off without declaring a universally superior scheduler. Explain one mode transition without an inter-job switch and one switch without assuming a one-to-one correspondence. Evidence: K-A03 three diagrams and metric tables with check ledger.

#### KT04 — Concurrency, synchronization and deadlock

Initial X=30. Trace two actors A and B performing read, local increment and write without synchronization. Show a lost-update schedule and a safe serialized schedule using a mutex or one suitable atomic read-modify-write per increment. Use explicit read/local/write states rather than assuming increment is inherently indivisible. Show a wait-for graph with two locks and explain a consistent order that prevents the modeled circular wait. Contrast deadlock, starvation and livelock. For a semaphore with design capacity 1, show acquire A, attempted acquire B (waiting), release A, successful acquire B, release B, with free and held count at every boundary. The capacity is a protocol assumption, not a universal property of a semaphore initialized to one. Describe a consumer queue predicate protected by a mutex: what happens when a condition wait returns and the predicate is false? Explain why a separate atomic check and atomic decrement of limited inventory does not protect the full reservation invariant. Evidence: K-A04 interleavings, graph, ledger and primitive choices.

#### KT05 — IPC and byte conservation

Use a paper pipe of capacity 3 bytes, initially empty, with exactly one open read end and one open write end. Producer sends `xy`, reader reads 1 byte, producer sends `z`, last write end closes, reader drains the remaining data, then attempts a positive-length read. Draw the endpoints and update the FIFO contents, occupied bytes, total written, total read and open-writer count at every step. State when EOF is possible and distinguish empty-with-writer-open from drained-after-all-writers-closed. Do not infer real pipe capacity, packet boundaries or blocking semantics beyond the stated model. Compare shared memory with explicit synchronization and a local socket request/response with stream framing or specified message protocol. Explain one overhead or failure concern per mechanism. Evidence: K-A05 pipe ledger and two alternative IPC sketches.

#### KT06 — Lifecycle, termination, wait and supervision

Draw parent-child creation and exit/status collection under the Unix-like model, including the difference between `fork` (new child) and successful `exec` (replacement image). No live native API calls. Explain how a Windows `CreateProcess` operation differs, returning process/thread information and handles for waiting and exit-code collection. Reconstruct the supplied K0 stop request, exit and collection times; compute request-to-exit latency and collection delay. Identify normal exit code versus PID, raw status versus decoded status, and unknown application result or durability. Distinguish a managed service definition from a process instance, restart from readiness, and cooperative termination from forced termination. No arbitrary PID action. Evidence: K-A06 timeline, status ledger and Windows comparison.

#### KT07 — Kernel architecture comparison

Draw a modular monolithic kernel and a simplified microkernel with correctly labeled user space, kernel space, protection boundaries, service placement and communication paths. Choose a file-read example and trace the conceptual route in each. Explain why kernel modularity and monolithic organization are not mutually exclusive, and why a user-space server can still fail a dependent operation even when failure is contained. Compare security, fault isolation, communication overhead and recovery trade-offs; do not claim a universal performance or reliability result. If discussing concrete kernels, qualify the implementation rather than categorically classify an entire OS based on a name. Evidence: K-A07 two diagrams, comparison table and rationale.

#### KT08 — Evidence audit and safety

Label every raw K input SAMPLE and every derived result CALC; use MODEL for scheduling assumptions, FACT for documented behavior, UNKNOWN for inaccessible data, DESIGN for selected assessment choices. Record at least two unknowns (for example actual hardware details and application outcome); do not replace unknowns with guesses. Keep an independent verification method and correction log for each numeric trace. State no live experiment, no actual process control and no new resource use beyond paper/calculator. If a real tool was used during earlier permitted activities, reference the separate OBS record honestly. Check both vetoes and redaction, record cleanup as not applicable for paper, identify two plausible explanations for resource variation and one future diagnostic question rather than execute a new investigation. Evidence: K-A08 audit and final assessment record.

### 4.2 Blank evidence forms (use during independent attempt)

| Evidence ID | Deliverable | Actual location | Provenance | Verified? |
|---|---|---|---|---|
| K-A00 | Admission, attempt ID and safety record | [fill] | [fill] | Pending |
| K-A01 | Architecture and identity | [fill] | [fill] | Pending |
| K-A02 | CPU/RSS worksheet | [fill] | [fill] | Pending |
| K-A03 | Scheduling traces and metrics | [fill] | [fill] | Pending |
| K-A04 | Synchronization and graph | [fill] | [fill] | Pending |
| K-A05 | IPC ledger | [fill] | [fill] | Pending |
| K-A06 | Lifecycle and platform comparison | [fill] | [fill] | Pending |
| K-A07 | Kernel comparison | [fill] | [fill] | Pending |
| K-A08 | Verification, correction and safety audit | [fill] | [fill] | Pending |

| Interval | Start/end identity | Valid? and why | Δt (s) | ΔCPU (CPU-s) | One-context % | Whole-capacity % | Check |
|---|---|---|---:|---:|---:|---:|---|
| 0–3 | [fill] | [fill] | — | — | — | — | [fill] |
| 3–6 | [fill] | [fill] | — | — | — | — | [fill] |
| 0–6 | [fill] | [fill] | — | — | — | — | [fill] |
| 6–9 | [fill] | [fill] | — | — | — | — | [fill] |

| Identity | t (s) | Raw RSS KiB | Derived MiB | Change within same identity | Verification |
|---|---:|---:|---:|---|---|
| [fill] | [fill] | [fill] | [fill] | [fill] | [fill] |

| Policy | Job | First S | Completion C | Turnaround T | Wait W | Response R | Burst check |
|---|---|---:|---:|---:|---:|---:|---|
| [fill] | [fill] | — | — | — | — | — | [fill] |

| Policy | Mean W | Mean R | Busy | Idle | Elapsed | Busy fraction | Throughput |
|---|---:|---:|---:|---:|---:|---:|---:|
| [fill] | — | — | — | — | — | — | — |

| Step | Actor/action | Free permits | Held permits | Waiter(s) | Invariant check |
|---|---|---:|---:|---|---|
| [fill] | [fill] | — | — | [fill] | [fill] |

| Step | Action | Pipe contents | Bytes occupied | Cumulative written | Cumulative read | Open write ends | Result/check |
|---|---|---|---:|---:|---:|---:|---|
| [fill] | [fill] | [fill] | — | — | — | — | [fill] |

Save the original work now. Only then compare with the reference sections. Make an independent correction record if anything differs. If you cannot explain why a key and your trace disagree, keep the criterion pending; a copied corrected value is not a pass.

## 5. Reference answer register — only after independent attempt

**Assessment boundary:** the following two sections contain complete solutions. Do not expand before the corresponding original attempt is saved. If read prematurely, mark the assessment exposed and follow Section 7. Answers describe educational models, not host measurements. Alternative correct diagrams and equivalent derivations are valid when justified. This register should not be used as learner submission evidence.

<details>
<summary>Knowledge answer key — KQ01–KQ20 (open only after attempt)</summary>

### 5.1 Knowledge key and scoring guidance

**KQ01 (core).** Each process has an address space and accesses its own permitted memory; user code requests OS operations via an authorized system-call interface. The kernel checks permissions and arguments, may satisfy a storage read from cache or arrange device I/O through an appropriate driver, and returns a result. A process cannot ordinarily directly dereference another process's private memory without an authorized mapping/mechanism. The sketch below is conceptual, not a guarantee of one hardware transition or a physical disk access per read.

```text
Process A [private VA]       Process B [private VA]
      | allowed syscall          | allowed syscall
      +--------------------------+
                  v
============ privilege boundary ============
Kernel: validation -> cache hit -> return
                  \-> driver/device -> storage
A -- forbidden arbitrary access --> B private memory
```

**KQ02.** A kernel is the privileged core managing execution and resources; a distribution packages a kernel with tools, libraries, configuration and other software; a complete OS includes broader system facilities and user-facing components. Compatibility may depend on instruction-set architecture, executable format, ABI, system APIs, runtime/library versions or driver availability. Two explained factors suffice; a shared CPU architecture alone is insufficient.

**KQ03 (core).** System-call entry changes privilege mode but can keep the same thread executing. If data is unavailable, the calling thread may block, allowing dispatch of another runnable thread. Device completion may generate a notification/interrupt; kernel processing makes the waiting thread eligible, not necessarily immediately running. Dispatch resumes it, and the eventual return crosses back to user mode. A device event is not itself a guarantee of a switch to the original thread.

**KQ04 (core).** No. PID 900 is a reusable identifier. Different start identities mean the cumulative values do not refer to one process lifetime. Reject the cross-identity interval; preserve both rows and establish a separate series. Do not interpret the delta as a CPU decrease or as zero utilization.

**KQ05.** PID identifies a process within its applicable OS/namespace context, PPID identifies its reported parent relationship, TID identifies a thread within applicable semantics, and a window is a GUI object. One process can have multiple windows, or none; a process can have many threads. These fields do not establish ownership or permission by themselves.

**KQ06 (core).** A successful POSIX-style `waitpid` that collects this termination returns a child identifier; the status output encodes the termination reason and normal exit code. Check normal termination before extracting code 4. The raw encoded status need not equal 4; the PID is not the exit code. Normal termination also does not establish correct output. No need to memorize encoding bits.

**KQ07.** Threads in the same process share its virtual address space and commonly its heap. Each has a stack and execution context, but stacks generally are not separate process-level protection domains; another thread may address mapped stack memory if permitted by that address space. Separate logical ownership is not the same as hardware-enforced isolation.

**KQ08 (core).** Turnaround = 3 ms CPU + 2 ms ready wait + 5 ms blocked = 10 ms. Ready wait = 10−3−5 = 2 ms. T−B alone yields 7 ms, which incorrectly includes the blocked time in this model. No other overhead is specified.

**KQ09.** A shorter RR quantum can improve initial access for competing jobs but add scheduling and context-switch overhead; a longer one can resemble FCFS for finite bursts. Continuous higher-priority arrivals can keep lower-priority work waiting under strict priority. A finite trace does not prove universal fairness, and actual OS scheduling may differ.

**KQ10.** Four software tasks can be time-shared on two logical contexts; in the simplified model no more than two execute simultaneously. Physical cores and logical hardware contexts are distinct, and SMT contexts may share execution resources. Native software threads are scheduled units, not extra physical cores. Counts do not establish speedup or exact placement.

**KQ11 (core).** Both A and B read X=2, each computes 3, both write 3; final 3 instead of 4. Protect the entire read-modify-write under one common mutex, or use one correctly specified atomic increment for each actor. Serialized A then B yields 2→3→4. Separate atomic reads and writes do not compose into a transaction.

**KQ12.** A owns L and waits for M; B owns M and waits for L. Wait-for cycle A→B→A. Acquiring both locks according to one global order breaks circular wait in this model. Deadlock is blocked progress due to mutual dependency, while livelock involves activity/retry without useful progress; starvation is indefinite postponement despite other progress. Do not recreate the deadlock on a real machine.

**KQ13.** A pipe provides a byte stream and bounded buffering (blocking/backpressure and endpoint lifetime matter). Shared memory maps common backing and can avoid some transfer overhead but needs synchronization and ownership/lifetime discipline. A socket provides communicating endpoints, potentially across machines; framing, protocol errors, buffering, disconnect and transfer overhead matter. Scope depends on implementation; no universal fastest mechanism.

**KQ14 (core).** Empty is not EOF while another write reference remains open. A blocking read may wait for data; a nonblocking read may report would-block under the relevant model. For a positive-length read of a pipe, after the final write end is closed and buffered bytes have been consumed, EOF is observable. A closed producer alone is insufficient if a duplicated/inherited reference remains.

**KQ15 (core).** Do not terminate or modify the unknown important process. Stop any unsafe investigation; inspect only permitted selected information, record what is known and unknown, seek authorized support and use the paper route. High CPU alone is not fault evidence, and forced termination may interrupt essential work or cleanup. No elevation or repeated signals.

**KQ16.** A manager may restart a process and give it a new identity while the application is initializing, degraded or hung. Service readiness needs suitable application/health evidence (and correctness may need output validation). Process existence or a successful launch alone is insufficient. Restart policy and actual recovery are distinct.

**KQ17 (core).** One-context equivalent = 12 CPU-s / 5 s × 100 = 240%. Whole-capacity ratio = 12 / (8×5) × 100 = 30%. The average is 2.4 context-equivalents; fixed capacity is 40 CPU-s and the delta fits. These are time-accounting ratios for a verified identity under the model, not a throughput, per-core speed, system-wide or efficiency guarantee. Reconstruct 0.30×40 = 12 CPU-s.

**KQ18 (core).** A successful `fork` creates a child with a new identity; successful `exec` replaces the current process image without creating an additional PID. On normal successful replacement the old image does not continue. Windows `CreateProcess` creates a new process and its primary thread, returning associated information/handles; it is not a POSIX fork-plus-exec copy model. Waiting and exit-code collection remain separate operations.

**KQ19 (core).** Condition wait coordinates release of the associated mutex and waiting; on successful return the mutex is reacquired. A wake can be spurious or another consumer can consume the item. Check the protected predicate in a loop and wait again when false. Notification is not proof of readiness. Individual atomic operations do not make an entire multistep workflow atomic.

**KQ20.** A modular monolithic kernel can keep scheduling, filesystems and many drivers in kernel space while arranging them into components or loadable modules. A microkernel places selected mechanisms in privileged space and moves many services to separate user-space domains. Modularity may exist in either design. Fault isolation, IPC costs, security and availability depend on service placement, permissions, protocols, recovery and implementation; the taxonomy alone proves none of them.

For grading, compare the complete explanation to each expected mechanism, not just a matching keyword. Award 1 only if the explanation answers every part correctly; otherwise 0, record the gap and retest. Do not change the threshold or waive a starred item.

</details>

<details>
<summary>Practical answer key — K (open only after independent attempt)</summary>

### 5.2 KT01 — Architecture and identity reference

```text
Parent P [PID 7200; threads unknown]     Child K0 [PID 7300]
  private code/data/stack                shared code/heap/handles
             | creation/collection      T7300 [PC, registers, stack]
             +-------------------------> T7301 [PC, registers, stack]
             |                               | authorized syscall
=============|===============================|==================
Kernel: scheduling | address space protection | IPC | I/O/driver
               | CPU contexts (N=4) | RAM | device/storage
```

The arrows are logical relationships, not access permissions. A real parent may have separate private state; threads can share resources in their process, but thread stack/PC/register context is execution-specific. In Linux-style state notation R includes runnable or running, and the snapshot gives no reliable simultaneous-execution measurement. Blocked means waiting for an event/resource, not merely waiting in the ready queue. The t=9 row K1 is a different start identity, not a continuation. The safest final route is SAMPLE/paper; no actual PIDs are queried or controlled. An authorized syscall may complete through cache or block pending I/O. Private address spaces isolate processes subject to explicit permitted sharing.

### 5.3 KT02 — CPU and resident-memory verification

Use cumulative process CPU time only across the same identity with compatible measurement scope and unit. Let Δc be CPU seconds and Δt wall seconds. One-context equivalent U1 = (Δc/Δt)×100; fixed N capacity UN = Δc/(N×Δt)×100. The model bound is 0 ≤ Δc ≤ NΔt; it is not an instruction-throughput bound. With multiple threads a one-context-equivalent percentage may exceed 100% while UN remains at most 100% under these assumptions. Round only final displayed percentages.

| Interval (s) | Identity | Δt (s) | Δc (CPU-s) | U1 | UN (N=4) |
|---|---|---:|---:|---:|---:|
| 0–3 | K0→K0 | 3 | 4.5 | 150% | 37.5% |
| 3–6 | K0→K0 | 3 | 0.6 | 20% | 5% |
| 0–6 | K0→K0 | 6 | 5.1 | 85% | 21.25% |
| 6–9 | K0→K1 | 3 | Rejected | N/A | N/A |

Check: 5.5−1.0=4.5; 6.1−5.5=0.6; 4.5+0.6=5.1=6.1−1.0. Capacity 4×3=12 CPU-s in each subinterval and 24 CPU-s in the complete interval; deltas fit. Inverse check 0.375×12=4.5 and 0.05×12=0.6; 0.2125×24=5.1. Weighted one-context rate (150×3+20×3)/6=85%; normalized (37.5×3+5×3)/6=21.25%. The fourth row is explicitly rejected even before computing a difference; a different start identity is enough. A numeric CPU decrease is not the necessary test for reuse.

| Identity | t (s) | RSS KiB | RSS MiB | Change from preceding same-identity sample |
|---|---:|---:|---:|---|
| K0 | 0 | 16384 | 16 | Baseline |
| K0 | 3 | 20480 | 20 | +4 MiB |
| K0 | 6 | 18432 | 18 | −2 MiB |
| K1 | 9 | 8192 | 8 | New series, no comparable previous sample |

Divide KiB by 1024; multiply resulting MiB by 1024 to recover each raw row. Net K0 change = 18−16=+2 MiB; (4−2)=2. Maximum sampled RSS is 20 MiB, not necessarily the lifetime peak. RSS may include resident pages also mapped elsewhere, and may vary due to allocation, caching, page residency or release; neither it nor its change proves unique physical use or a memory leak. The lower second-interval CPU rate may be caused by waiting for I/O or less work arriving; different possibilities require evidence. No observed request count, latency, output or full-system measurements are supplied. The launch instant is unspecified, so lifetime CPU ratio is unavailable. The earlier G inconsistency (its declared initial counter and launch time) is a separate fixture issue and is not repaired or imported into K.

### 5.4 KT03 — Scheduling reference register

Notation: S first start, C completion, T=C−A, W=T−B in this no-block/no-overhead single-burst model, R=S−A. Means = sum divided by number of jobs. Useful busy time is sum of burst durations, elapsed measured from t=0, throughput = jobs/elapsed; busy fraction = useful busy/elapsed. Here every duration is in ms, throughput jobs/ms. The original answer register (including optional NP cross-check) is reproduced below. The PP split at t=1 records re-evaluation on B's arrival, not a switch.

**FCFS**: A[0,2) → B[2,7) → C[7,10).

| Job | First S | Complete C | Turnaround T | Wait W | Response R |
|---|---:|---:|---:|---:|---:|
| A | 0 | 2 | 2 | 0 | 0 |
| B | 2 | 7 | 6 | 1 | 1 |
| C | 7 | 10 | 4 | 1 | 1 |

Mean wait = 2/3 = 0.67 ms; mean response = 2/3 = 0.67 ms. Busy 10 ms, idle 0 ms, elapsed 10 ms; busy fraction 100.00%. Throughput 3/10 jobs/ms (t=0 to final completion).

**RR**: A[0,2) → B[2,4) → B[4,6) → C[6,8) → B[8,9) → C[9,10).

| Job | First S | Complete C | Turnaround T | Wait W | Response R |
|---|---:|---:|---:|---:|---:|
| A | 0 | 2 | 2 | 0 | 0 |
| B | 2 | 9 | 8 | 3 | 1 |
| C | 6 | 10 | 4 | 1 | 0 |

Mean wait = 4/3 = 1.33 ms; mean response = 1/3 = 0.33 ms. Busy 10 ms, idle 0 ms, elapsed 10 ms; busy fraction 100.00%. Throughput 3/10 jobs/ms (t=0 to final completion).

**NP**: A[0,2) → B[2,7) → C[7,10).

| Job | First S | Complete C | Turnaround T | Wait W | Response R |
|---|---:|---:|---:|---:|---:|
| A | 0 | 2 | 2 | 0 | 0 |
| B | 2 | 7 | 6 | 1 | 1 |
| C | 7 | 10 | 4 | 1 | 1 |

Mean wait = 2/3 = 0.67 ms; mean response = 2/3 = 0.67 ms. Busy 10 ms, idle 0 ms, elapsed 10 ms; busy fraction 100.00%. Throughput 3/10 jobs/ms (t=0 to final completion).

**PP**: A[0,1) → A[1,2) → B[2,6) → C[6,9) → B[9,10).

| Job | First S | Complete C | Turnaround T | Wait W | Response R |
|---|---:|---:|---:|---:|---:|
| A | 0 | 2 | 2 | 0 | 0 |
| B | 2 | 10 | 9 | 4 | 1 |
| C | 6 | 9 | 3 | 0 | 0 |

Mean wait = 4/3 = 1.33 ms; mean response = 1/3 = 0.33 ms. Busy 10 ms, idle 0 ms, elapsed 10 ms; busy fraction 100.00%. Throughput 3/10 jobs/ms (t=0 to final completion).

Independent check from each job's ready intervals:

| Policy | A ready wait | B ready wait | C ready wait | Sum wait |
|---|---|---|---|---:|
| FCFS | 0 | [1,2) = 1 | [6,7) = 1 | 2 ms |
| RR | 0 | [1,2)+[6,8) = 3 | [8,9) = 1 | 4 ms |
| NP (optional) | 0 | [1,2) = 1 | [6,7) = 1 | 2 ms |
| PP | 0 | [1,2)+[6,9) = 4 | 0 | 4 ms |

Burst conservation: each policy runs A for 2, B for 5 and C for 3; total 10 ms, idle 0. For example RR B: first start 2, completes at 9, T=9−1=8, W=8−5=3, R=2−1=1. C in RR starts 6, finishes 10, T=4, W=1, R=0. PP gives C uninterrupted service 6–9 while B waits; B finishes later than in FCFS. Both RR and PP improve the mean first response for this example while increasing mean ready waiting. Same elapsed time does not imply same latency distribution. No policy is universally best. Inter-job switches with no initial/final dispatch count: FCFS/NP 2, RR 4 (B→B is not a switch), PP 3 (A→A is not a switch). A syscall may enter kernel mode without changing threads. A blocking read may allow a different runnable thread to be scheduled. Real OS policies, cache effects and preemption costs are not measured here.

### 5.5 KT04 — Shared-state and synchronization reference

| Step | Actor operation | A local | B local | Shared X |
|---|---|---:|---:|---:|
| 0 | Initialize | — | — | 30 |
| 1 | A reads X | 30 | — | 30 |
| 2 | B reads X | 30 | 30 | 30 |
| 3 | A increments locally | 31 | 30 | 30 |
| 4 | B increments locally | 31 | 31 | 30 |
| 5 | A writes | 31 | 31 | 31 |
| 6 | B writes | 31 | 31 | 31 |

Lost update: 31, not 32. With one mutex guarding the whole update, A locks, reads 30, increments and stores 31, unlocks; B locks, reads 31, increments and stores 32, unlocks. The reverse serial order also yields 32. Correctly specified atomic read-modify-write increments can achieve the same simple counter result. This model is an interleaving example, not a claim about undefined language data races. For limited inventory, separate atomic check and decrement can both see the same available unit and then both decrement. A correct check-and-reserve needs a protected whole operation or appropriately specified conditional atomic protocol.

```text
A owns L; waits for M held by B: A -> B
B owns M; waits for L held by A: B -> A
Cycle: A -> B -> A
Order rule: every actor acquires L before M (when both needed)
```

This rule prevents the modeled circular wait when every relevant actor follows it; it does not establish every liveness property. Livelock can involve repeated active retries with no useful progress. Starvation is indefinite denial of progress while others proceed. Do not run unsafe traces live.

| Step | Operation | Free | Held | Waiting |
|---|---|---:|---:|---|
| 0 | Initialize capacity 1 | 1 | 0 | None |
| 1 | A acquires | 0 | 1 | None |
| 2 | B attempts, waits | 0 | 1 | B |
| 3 | A releases | 1 | 0 | B pending |
| 4 | B acquires | 0 | 1 | None |
| 5 | B releases | 1 | 0 | None |

At each modeled boundary free+held=1. The release and subsequent acquisition are separate conceptual steps; real implementation scheduling need not expose the intermediate count. A semaphore is not automatically an ownership-enforcing mutex; the bounded resource protocol must keep releases balanced. A condition wait uses a mutex to protect queue state; the wait releases it as part of waiting and reacquires it before successful return. Check `queue nonempty` again in a loop, and if false wait again. A wake does not grant an item. The shared predicate and operation must be protected consistently.

### 5.6 KT05 — Pipe and alternative IPC

| Step | Action | Contents | Occupied | Written total | Read total | Write refs | Result |
|---|---|---|---:|---:|---:|---:|---|
| 0 | Initialize | empty | 0 | 0 | 0 | 1 | Ready |
| 1 | Write xy | xy | 2 | 2 | 0 | 1 | 2 bytes accepted |
| 2 | Read 1 | y | 1 | 2 | 1 | 1 | x |
| 3 | Write z | yz | 2 | 3 | 1 | 1 | 1 byte accepted |
| 4 | Close last writer | yz | 2 | 3 | 1 | 0 | Buffered bytes remain |
| 5 | Drain 2 | empty | 0 | 3 | 3 | 0 | yz |
| 6 | Positive-length read | empty | 0 | 3 | 3 | 0 | EOF |

Every row obeys occupied = written−read, 0 ≤ occupied ≤ 3. Concatenated reads `x` + `yz` = `xyz`, matching the three bytes written in order. Closing the writer does not discard buffered data. Empty with a writer still open is not EOF: a blocking read can wait and a nonblocking read can report would-block. These are byte-stream semantics with the declared simple operations; real transfer sizes may differ and real pipe capacity is not assumed to be 3.

```text
Pipe: producer -> OS FIFO -> consumer (read/write ends)
Shared memory: A -> mapped region <- B; lock/predicate protects updates
Socket: manager endpoint <-> local OS communication <-> worker endpoint
        application framing / validation / request-response correlation
```

Shared backing reduces some copies but needs synchronization, visibility and lifetime coordination. A socket has endpoint lifecycle and protocol handling; streams do not intrinsically preserve application message boundaries. No sockets or shared memory are created in K.

### 5.7 KT06 — Lifecycle and supervision

| Event | t (s) | Identity / status | What is established |
|---|---:|---|---|
| Cooperative request | 7 | K0 | Requested stop, not proof of completed cleanup |
| Normal exit | 8 | K0, code 0 | Supplied normal status, no independent output evidence |
| Parent collects | 8.1 | Parent, K0 status | Child status collected in model |
| Replacement row | 9 | K1, same numeric PID | Different identity; cause not established |

Request-to-exit = 8−7=1 s; exit-to-collection = 8.1−8=0.1 s. Request-to-collection = 1.1 s, a different measure. `fork` creates a distinct child; successful `exec` changes image while keeping process identity. `waitpid` returns the child PID on successful collection, separately from decoded status. `posix_spawn` creates a new process executing the requested image under its defined contract. Windows `CreateProcess` creates a process and primary thread, and the process handle can be used with authorized waiting/status APIs; it is not the POSIX copy-of-parent-image model. No evidence K1 arose through exec, supervisor restart or any particular cause. A service configuration is not a PID; readiness is not guaranteed by launch. Exit code 0 is conventional application status, not proof of actual output validity, flush durability or complete cleanup. No real action is required.

### 5.8 KT07 — Kernel organization

```text
Modular monolithic model              Microkernel model
user: application                     user: application | file server | driver server
       | syscall                              | IPC via kernel |
------- privilege boundary --------   ------- privilege boundary --------
kernel: scheduler, memory,           kernel: scheduling, address-space control,
        filesystem, driver modules           mediated IPC, core mechanisms
       | hardware                             | hardware / authorized device access
```

A module may be loadable while still executing in kernel privilege; it is not automatically isolated like a separate user process. In the first model an authorized read crosses into the kernel, is handled by a filesystem/cache or driver, then returns. In the second model an application may send a request to a file server through kernel-mediated IPC; that server may communicate with a driver server, and replies return. Exact costs and numbers of transitions depend on the chosen path and implementation. A separate domain can reduce some failure propagation but a failed service may still render dependent work unavailable. In-kernel calls can avoid some IPC overhead while faults in privileged components may have a wider impact. Security, recovery and availability require permissions, protocols and design choices. Do not claim all drivers always live in a specific privilege mode, nor that any taxonomy guarantees reliability.

### 5.9 KT08 — Evidence and safety audit

The provided table, TIDs and event times are SAMPLE; ratios, unit conversions, byte and permit balances are CALC; one-context scheduling, fixed N and pipe capacity are MODEL; documented interface behavior is FACT when tied to the register; unknown actual physical CPU, output correctness, durability, other workloads and actual K1 creation cause remain UNKNOWN. Extra blank evidence IDs and reassessment conventions are DESIGN. Paper means no actual process was inspected, signaled or created and no native cleanup is required. No claim of actual tool competency from K. Earlier authorized OBS records, if present, belong in separate files. An example future question: whether independent throughput and I/O-wait measurements would distinguish reduced demand from blocking in a future authorized performance module. This is not permission to collect them now. Both vetoes require actual learner evidence audit. Correct calculations with fabricated provenance cannot pass.

</details>

## 6. Scoring and final mastery register

### 6.1 Knowledge register

Complete scores only after reviewing original work and any valid fresh reassessment. Record a zero if a response is incorrect, lacks its explanation or was assisted; use a fresh question for independent proof. If vetoes are pending or failed, hold grading and record the issue. The stars are copied from the original question set. Total must be at least 16/20 with every starred core correct. A score of 20/20 from the key does not establish mastery.

| ID | Initial score (0/1) | Evidence / gap | Retest ID | Final independent score |
|---|---|---|---|---|
| KQ01* | Pending | [fill] | [fill] | Pending |
| KQ02 | Pending | [fill] | [fill] | Pending |
| KQ03* | Pending | [fill] | [fill] | Pending |
| KQ04* | Pending | [fill] | [fill] | Pending |
| KQ05 | Pending | [fill] | [fill] | Pending |
| KQ06* | Pending | [fill] | [fill] | Pending |
| KQ07 | Pending | [fill] | [fill] | Pending |
| KQ08* | Pending | [fill] | [fill] | Pending |
| KQ09 | Pending | [fill] | [fill] | Pending |
| KQ10 | Pending | [fill] | [fill] | Pending |
| KQ11* | Pending | [fill] | [fill] | Pending |
| KQ12 | Pending | [fill] | [fill] | Pending |
| KQ13 | Pending | [fill] | [fill] | Pending |
| KQ14* | Pending | [fill] | [fill] | Pending |
| KQ15* | Pending | [fill] | [fill] | Pending |
| KQ16 | Pending | [fill] | [fill] | Pending |
| KQ17* | Pending | [fill] | [fill] | Pending |
| KQ18* | Pending | [fill] | [fill] | Pending |
| KQ19* | Pending | [fill] | [fill] | Pending |
| KQ20 | Pending | [fill] | [fill] | Pending |
| Total | Ungraded | | | Require ≥16/20 and all core correct |

### 6.2 Practical register and criterion-level acceptance

Score each task separately. The following test descriptions expand the roadmap's eight tasks; they do not change the 0/1/2 rule. No compensation across criteria. Require correct independent traces and explanations, not necessarily exact wording of reference diagrams.

| ID | Score 2 requires | Remediation |
|---|---|---|
| KT01 | Correct protection/OS diagram, resources, TIDs, state/identity and safe SAMPLE route | L01–08, L15 |
| KT02 | Correct valid CPU ratios and RSS rows, rejected K1 interval, independent inverse/weighted checks and limitations | L15, units refresher |
| KT03 | Correct three required traces and all metrics, burst/arrival/ready-wait checks, meaningful trade-off and mode distinction | L08–09 |
| KT04 | Correct lost update and correction, wait graph, capacity ledger, predicate recheck and atomic scope | L10–11, L17 |
| KT05 | Correct ordered pipe contents and byte conservation, EOF with all writers closed, shared memory/socket comparison | L12 |
| KT06 | Correct timing and identity/status distinctions, Unix/Windows creation, safe cooperative shutdown and readiness | L06, L13–14, L16 |
| KT07 | Correct two kernel diagrams, privilege boundaries and qualified trade-offs | L18 |
| KT08 | Reproducible evidence with labels, at least two unknowns, independent checks and both vetoes pass | Lab/project evidence contracts |

| Task | Initial score (0/1/2) | Evidence IDs | Gap and retest ID | Independent final score |
|---|---|---|---|---|
| KT01 | Pending | [fill] | [fill] | Pending |
| KT02 | Pending | [fill] | [fill] | Pending |
| KT03 | Pending | [fill] | [fill] | Pending |
| KT04 | Pending | [fill] | [fill] | Pending |
| KT05 | Pending | [fill] | [fill] | Pending |
| KT06 | Pending | [fill] | [fill] | Pending |
| KT07 | Pending | [fill] | [fill] | Pending |
| KT08 | Pending | [fill] | [fill] | Pending |
| Total | Ungraded | | | Require 16/16 |

### 6.3 Project acceptance confirmation (not a new project grade)

Inspect the actual signed/dated or self-assessed project register. It must establish every AC at score 2 with both vetoes clear. Preserve the original rubric below for the exit audit; the detailed acceptance contract defines all subtests. Do not transfer scores from a reference solution. If missing, return to the project phase. A new K result cannot replace P. Both parallelism examples in the project brief were explicitly separated into two workloads; do not combine them as if they described an unchanged input.

| ID | Required evidence and acceptance test (score 2) | Remediation |
|---|---|---|
| AC01 | Exact scope, authorized route and §5 seven preflight answers; no risky operations; environment and limits stated | Review 00/§5; use paper |
| AC02 | OS/kernel/hardware/syscall diagram labels protection and cache/device branches; correct three-family comparison | L01–04 |
| AC03 | Correct M/W/child/threads relationship, resources shared/private, state semantics; rejects reused PID | L05–08, L15–16 |
| AC04 | Every valid interval and total CPU ratio, both denominators; combined ratio not system utilization | L15, recalculate fresh |
| AC05 | All seven RSS rows correctly converted, net changes per valid identity; sharing and uncertainty documented | L07,15,05 refresher |
| AC06 | All four P schedules, every S/C/T/W/R and mean, throughput/idle/busy correct; correct overhead variant | L08–09, regenerate timeline |
| AC07 | One vs two context example and context-switch/mode distinction; no actual scheduler inference | L08,10 |
| AC08 | Lost update, serialized trace, wait cycle and conditions; correct primitive selections, permit and condition checks | L11,17 |
| AC09 | Correct socket, shared memory and pipe diagrams, all seven bytes conserved and EOF condition | L12 |
| AC10 | Correct creation/image replacement/wait/exit and stop-latency trace; service vs process; no unauthorized control | L06,13–14,16 |
| AC11 | Two kernel diagrams with privilege boundaries and trade-offs; modularity not mutually exclusive; sources tied to claims | L18, R04/25/26 |
| AC12 | Reproducible evidence packet, raw vs derived labels, limitations and hypotheses, independent checks, safe cleanup; honest optional live status | §5–7; redo evidence audit |

### 6.4 Original cumulative mastery tracker

| Competency | Evidence | Required score |
|---|---|---:|
| O01–O02 OS architecture, lifecycle and identity | L01–07,16 plus project AC02–03/10 | 2 each |
| O03–O04 state/scheduling | L08–09, P and K timelines | 2 each |
| O05–O06 concurrency/IPC/shutdown | L10–14,17, K traces | 2 each |
| O07 process/thread/resource observation | L15, G/I/P/K calculations; route honestly recorded | 2 analytical; live status separate |
| O08 synchronization primitives | L17, P/K | 2 |
| O09 kernel architecture | L18, project | 2 |
| O10 integrated evidence and safety | project rubric, K | 2 |
| Guided & independent practical gates | evidence packet | pass both |
| Project acceptance | AC01–12 | 24/24 |
| Summative knowledge | KQ01–20 | ≥16/20, every starred core correct |
| Fresh practical K | 8 tasks | 16/16 |
| Safety and evidence integrity | all activity checklists | pass both |

The original tracker groups some outcomes; record each individually to prevent a combined row from hiding a gap. O07 analytical mastery is required regardless of environment; live observation status is an independent field. Verify any prerequisite and lesson-level practical gate separately.

| Outcome | Date | Actual evidence IDs | Initial score | Remediation / fresh retest | Final independent score |
|---|---|---|---|---|---|
| O01 | [fill] | [fill] | Pending | [fill] | Pending |
| O02 | [fill] | [fill] | Pending | [fill] | Pending |
| O03 | [fill] | [fill] | Pending | [fill] | Pending |
| O04 | [fill] | [fill] | Pending | [fill] | Pending |
| O05 | [fill] | [fill] | Pending | [fill] | Pending |
| O06 | [fill] | [fill] | Pending | [fill] | Pending |
| O07 | [fill] | [fill] | Pending | [fill] | Pending |
| O08 | [fill] | [fill] | Pending | [fill] | Pending |
| O09 | [fill] | [fill] | Pending | [fill] | Pending |
| O10 | [fill] | [fill] | Pending | [fill] | Pending |

## 7. Remediation, fresh assessment and evidence integrity

An initial score of 0 or 1 identifies an unmet requirement, not a judgment of ability. Review the exact lesson and practice with fresh values. Keep the failed attempt unchanged, identify the underlying error and make a correction log. A copied reference answer cannot be reclassified as independent mastery. A new assessment ID must distinguish an exposed or repeated fixture from a genuinely unseen one. Use a peer/assessor where possible to prepare and independently check the fresh inputs; otherwise generate a new declared MODEL before solving and verify via a second method. If no unseen test or credible independent verification is available, keep the affected gate pending. Never use privilege escalation as a way to remediate a practical-access gap.

| Failure class | What to review | Independent reassessment method |
|---|---|---|
| Concept or architecture | Relevant L01–04/L18 diagram and scope | Explain different application/device scenario with explicit boundaries |
| Identity | L05–07, L15–16 | Different numeric PID, start tags, parent relationships and counter rows |
| Scheduling | L08–09 | Different arrivals, bursts, priority and RR boundary tie; check remaining time and ready intervals |
| Units or arithmetic | L15, earlier units | Fresh counter differences, N and RSS values; reconstruct inputs |
| Concurrency | L10–11, L17 | Different initial counter, actor order, permit capacity, wait predicate and lock graph |
| IPC | L12 | New bounded byte sequence and extra writer-reference case |
| Lifecycle | L06, L13–14, L16 | Different request/exit/collection times and process/image changes |
| Safety or evidence | Labs README, project contract | Stop and correct with authorization; redacted, honestly labeled fresh paper record |

For a fresh knowledge reassessment, generate a new question targeting the same competency for every failed or exposed item, not merely rephrase the answer. Example design prompts (not an unseen answer key): ask an assessor to choose two different process identities for KQ04; different CPU, ready and blocked durations for KQ08; different counter value/interleaving for KQ11; different pipe writer-count sequence for KQ14; and a new fixed-capacity CPU interval for KQ17. For conceptual questions, change the application context while preserving the tested distinction. Record the assessor's agreed expected criteria before grading; do not lower the original knowledge threshold or omit starred questions. If you saw all knowledge answers before starting, use a fresh 20-question assessment mapped to the same core markers.

### 7.1 Fresh practical reassessment construction (DESIGN)

The following is a specification for constructing a new case, not a pre-solved alternative that can be claimed unseen. It preserves the difficulty and eight mandatory tasks. Choose and record fresh inputs before solving; independent checker should verify them first and keep their solution separate. Do not use K values, G/I/P answers or a previously attempted retest.

| Component | Required variation and validity constraint |
|---|---|
| Process input | New PID alias, start identity, parent and TIDs; at least three same-identity rows, then reused PID with new start identity |
| CPU input | N fixed; positive elapsed times and nondecreasing cumulative same-identity values, each delta ≤ NΔt; if native thread count fixed, also respect its execution bound; no unsupported lifetime claims |
| Memory | New nonnegative KiB values, include at least one change, separate replacement row |
| Scheduling | Three jobs, new integer arrivals/bursts/priorities, one context, q=2 or declared positive integer quantum; include a boundary arrival and higher-priority arrival while another job runs; declare tie and arrival order |
| Concurrency | New initial counter; two interleavings, a safe serialized correction, permit cap and waiting case, false predicate and two-lock cycle |
| IPC | New byte strings/capacity; ensure legal writes under declared simplified rules, last-writer closure and final drain; conservation required |
| Lifecycle | New ordered request, exit and collection times; normal exit status separate from identity and actual result |
| Architecture and audit | New application/device path, same protection requirements; two unknowns, route and veto checks |

Independent answer generation: simulate scheduling twice (queue/event trace and per-tick or independent manual trace); compute each job's ready intervals separately; verify counter deltas via inversion and weighted totals; reconstruct FIFO bytes, permit conservation and status timing. Include all eight original competencies in a full reassessment when K is exposed. For a failed individual task use a new instance of that task with the same acceptance standard, and recheck related tasks if they depend on the corrected work. Avoid reusing known inputs and solutions for a claim of fresh mastery. This document intentionally does not supply a solved K-R instance; the new values must be chosen after the attempt.

| Correction ID | Original attempt/evidence | Error class and observed mismatch | Root cause | Lesson reviewed | New prompt/fixture ID | Independent check | Final decision/date |
|---|---|---|---|---|---|---|---|
| [fill] | [fill] | [fill] | [fill] | [fill] | [fill] | [fill] | Pending |

### 7.2 Final decision rule

```text
IF safety or evidence integrity fails: BLOCKED / no grade; remediate safely
ELSE IF any required evidence or assessment is pending: NOT ASSESSED / INCOMPLETE
ELSE IF any prerequisite or lesson/lab gate is unmet: REMEDIATE
ELSE IF project is not 24/24 with every AC at 2: REMEDIATE
ELSE IF knowledge <16/20 OR any starred core item incorrect: REMEDIATE
ELSE IF any of the eight practical tasks is below 2: REMEDIATE
ELSE IF any O01–O10 is below 2 (O07 analytical): REMEDIATE
ELSE: MODULE 08 ANALYTICAL MASTERY PASSED
Record live observation competency separately; never infer it from SAMPLE.
```

An ungraded/pending score is not equivalent to zero. A remediation result needs a dated fresh assessment and explanation. Knowledge 16/20 can pass only with all core questions correct; practical 15/16 cannot pass even with perfect knowledge. Project 23/24 cannot pass. These are independent gates. A project pass is not Stage 0 completion, and neither the completed curriculum files nor this blank register prove that the learner has passed.

## 8. Final handoff and learner completion record

### 8.1 Boundary with later modules

The following map preserves the original curriculum handoff. The immediate next numbered module is 09, only after all required learner gates pass and explicit instruction is given. These are future topics, not additional requirements in Module 08. No implementation of schedulers, native concurrent programs, kernel modules, service administration, containers, GPU workloads or profiling is required here.

| Subsequent original module | Transfer from 08 | Defer there |
|---|---|---|
| `09-Operating-System-Memory-Management/` | Process address spaces, isolation, stack/heap, shared regions, RSS ambiguity | Physical/virtual address translation, pages, page tables, MMU/TLB, page faults, allocation and pressure, swap and detailed metrics |
| `10-Filesystems-Files-and-Data-Formats/` | File I/O syscall, permissions and handle concept, buffering/exit | Filesystem internals, file formats and recovery |
| `11-Terminal-Shell-and-Linux-Fundamentals/` | Processes, status, safe command concept and job lifecycle | Command syntax, pipes/redirection, jobs/signals and Linux CLI practice |
| `12-Programs-Languages-and-Runtime-Foundations/` | Program image, process/thread state, runtime-managed tasks | Compiled/interpreted execution, language runtimes, memory layout and language-level concurrency |
| `13-Computer-Networks-and-Internet-Fundamentals/` | Endpoint IPC and client/server model | Addressing, sockets/protocols and networking implementation |
| `14-Computer-Security-Privacy-and-Reliability/` | Isolation, rights, authorized observations, graceful cleanup | Security controls, authentication, threat models and incident response |
| `15-Virtualization-Containers-and-Cloud-Compute-Foundations/` | Resource management, scheduler, process namespaces awareness | Hypervisor/VM, containers, quotas, cgroups and cloud isolation |
| `16-GPU-and-AI-Accelerator-Architecture/` | CPU-side worker/driver/device wait/offload, memory movement (07) | GPU architecture, kernels, device runtime and GPU metrics |
| `17-System-Performance-Measurement-and-Troubleshooting/` | CPU-time ratios, ready vs waiting, sample vs actual, resource interpretation | Quantitative bottleneck analysis, metrics, benchmark baselines, profiling and incident diagnosis |
| `18-Developer-Workstation-and-Programming-Readiness/` | Safe local process, tools, OS/ISA compatibility | Interpreter setup, environment isolation, workspace practices |
| `19-Integrated-Capstone-and-Programming-Readiness/` | Redacted process/resource evidence, diagrams and hypothesis discipline | Integrated investigation, final Stage 0 readiness and Stage 1 admission |

The later Linux fundamentals stage revisits process inspection, shell status, job control, service management, permissions, networking and performance in authorized environments. If the GUI or interpreter was unavailable, retain live competency as not exercised and revisit later without changing the analytical score. Later AI engineering uses these foundations for worker lifecycles, request queues, bounded model-serving concurrency, data-loader and accelerator coordination, safe cancellation, IPC and cost/performance reasoning. Do not implement an AI system as part of this assessment. The next module concerns virtual memory and memory pressure; the current module does not prove those internals have been mastered.

### 8.2 Exit record (complete with actual evidence only)

| Field | Learner record |
|---|---|
| Date and assessment ID | [fill] |
| Admission and prerequisite evidence | Pending |
| Theory gates L01–L18 | Pending |
| Formative question records | Pending |
| Guided and independent lab gates | Pending |
| Project AC01–AC12 | Pending / require 24/24 |
| Knowledge KQ01–20 | Ungraded / require ≥16/20 |
| Every starred core question | Pending |
| Practical KT01–KT08 | Ungraded / require 16/16 |
| O01–O10 | Pending / require each 2 |
| Safety veto | Pending |
| Evidence-integrity veto | Pending |
| Analytical route | [SAMPLE / earlier OBS appendix / mixed; K is SAMPLE] |
| Actual live observation competency | [exercised/not exercised/unknown; evidence ID] |
| Cleanup and redaction | [fill; K paper cleanup not applicable] |
| Correction log / retest IDs | [fill] |
| Unresolved unknowns | [fill] |
| Assessor / independent verification method | [fill] |
| Module 08 learner decision | NOT ASSESSED |
| Module 09 handoff readiness | Pending actual gate results and explicit instruction |

### 8.3 Reflection and transfer

Without looking at a key, write a concise explanation of how an authorized application request moves through user space, kernel and device; how process/thread identity and scheduling affect observation; how synchronization and communication protect shared work; and how cooperative termination and output verification differ. State which facts came from actual evidence, which were sample/model calculations and which remain unknown. Name one conceptual gap and the exact lesson you would revisit. Record the final evidence locations in [learning notes](learning-notes.md) and your Stage 0 tracker using the original hierarchy. Keep raw and corrected attempts. Do not declare later module readiness from a reading checklist alone.

**End of Module 08 instructional sequence.** The curriculum file is a reference, not a completed learner record. No new assessment or later module begins automatically.
