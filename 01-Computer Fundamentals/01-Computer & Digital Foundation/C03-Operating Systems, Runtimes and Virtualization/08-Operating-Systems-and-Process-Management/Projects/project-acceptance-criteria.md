# Project acceptance criteria — Inspect processes, threads and resource usage

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/` (Stage 0)  
**Category:** `C03-Operating Systems, Runtimes and Virtualization/`  
**Module:** `08-Operating-Systems-and-Process-Management/`  
**File:** `Projects/project-acceptance-criteria.md`  
**Version:** 1.0 — instructional-design baseline  
**Purpose:** Measurable project acceptance contract, evidence audit and remediation.  
**Outcome:** O10, integrating O01–O09. **Learner status:** Unassessed.

## 1. Purpose and scope

Read this contract after the [project README](README.md) and before attempting the [project brief](01-inspect-processes-threads-and-resource-usage.md). The project is an introductory engineering investigation of a fictional manager and worker. Its deliverable is an auditable report, not a monitoring product, an operating system implementation, a performance benchmark, or a production deployment. A successful report makes clear what the evidence demonstrates and what it cannot establish. Time spent, polished presentation, a working tool, and the author's confidence do not establish acceptance.

This contract defines the same acceptance tests for every learner, including a paper-only learner. The supplied P fixtures are mandatory analytical inputs; live observations are an optional, separately labeled appendix. The guide G and independent lab I establish readiness but do not substitute for the project. The fresh final assessment K is reserved for the later module review; do not use it for project preparation or remediation. No P solutions are provided in this contract. Use the project's answer register only after producing and checking your own work.

### 1.1 Entry contract

| Requirement | Evidence before attempting P |
|---|---|
| Stage 0 foundations | Required computer, digital, CPU, memory, storage and boot concepts from Modules 01–07 |
| Theory | L01–L18 core mastery rows independently at 2; outstanding remediation completed |
| Guided laboratory | [Guided lab](../Labs/01-inspect-processes-threads-and-resource-usage-guided-lab.md) gate passed |
| Independent laboratory | [Independent lab](../Labs/02-independent-practice-and-evidence.md) gate passed |
| Practical readiness | [Laboratory README](../Labs/README.md) admission and project README readiness passed; both prior vetoes clear |
| Project contract | Can explain AC01–AC12, the scoring scale, both vetoes and the distinct live-competency record |
| Records | [Learning notes](../learning-notes.md) and earlier evidence up to date; do not fabricate missing work |

If any entry requirement is not met, return to the corresponding prerequisite. A missing monitoring tool does not block the paper route. Do not install a tool, obtain elevated privileges, or open an additional account merely to satisfy a rubric. The project README describes an estimated 4–6 focused hours plus corrections; there is no time-based score.

## 2. Scoring and acceptance decision

### 2.1 Criterion-level scale

| Score | Meaning | Observable evidence |
|---:|---|---|
| 0 | Unable or incorrect | Missing deliverable, materially incorrect result, missing required test, or cannot explain essential reasoning |
| 1 | Guided or partial | Some correct evidence, but incomplete tests, dependence on worked answers or guidance, or incomplete independent verification |
| 2 | Independent correct explanation and evidence | Every required component of the criterion is correct, reproducible and independently explained; relevant checks and limitations are documented |

A pending or veto-blocked assessment is **not a grade**. Use `NOT ASSESSED` or `BLOCKED` in the assessment register. Do not replace missing grades with a presumed zero or two. Once both vetoes pass, record integer scores only. Within a criterion, partial success does not compensate for a missing essential test. Corrected work may earn 2 after a new independent explanation and, where relevant, a fresh equivalent task.

Let a_i be the integer score of AC_i for i = 1 through 12. For an assessable submission:

- Total = sum of the twelve scores; maximum = 12 × 2 = 24 points.
- Acceptance requires every a_i = 2, equivalently total = 24 with all twelve scores in {0, 1, 2}.
- Both the safety veto and evidence-integrity veto must be PASS before assigning a grade or declaring acceptance.
- Analytical acceptance is independent of the availability of a live observation environment.

The total is descriptive, not an averaging policy. No optional work, additional diagram, tool demonstration or other high score compensates for a failed criterion or veto.

| Example (fictional grading state, not a learner result) | Safety | Integrity | Decision |
|---|---|---|---|
| Twelve scores of 2 | PASS | PASS | Accepted; 24/24 |
| Eleven scores of 2, one score of 1 | PASS | PASS | Not accepted; 23/24, retest failed criterion |
| Eleven scores of 2, one score of 0 | PASS | PASS | Not accepted; 22/24, remediate |
| All technical tests appear correct | FAIL | PASS | Blocked; no grade |
| All technical tests appear correct | PASS | FAIL | Blocked; no grade |
| Evidence review not yet complete | PASS | PENDING | Not assessed; no grade |

### 2.2 Decision workflow

```text
Verify entry and select authorized route
             |
             v
Review safety and evidence integrity (both mandatory)
             |
             +-- FAIL or PENDING --> stop / correct / recheck; NO GRADE
             |
           both PASS
             |
             v
Assess AC01 through AC12 against actual evidence
             |
             +-- any below 2 --> record gap, remediate, fresh independent retest
             |
          all 2 (24/24)
             |
             v
Project ACCEPTED; record separate live competency status
             |
             v
Final module review only after its own entry requirements
```

Passing this contract does not establish final module or Stage 0 completion. The separate final module review includes its own knowledge check, fresh practical fixture and core mastery requirements.

## 3. Safety and evidence integrity — mandatory vetoes

### 3.1 Authorized scope

Use only an existing authorized desktop/VM or the paper route. The following operational boundaries govern all project and remediation activities. They are procedural learning constraints, not hard OS-enforced quotas or guarantees of wall-time scheduling. No new programming or administrative activity is required.

| Boundary | Permitted / required | Prohibited |
|---|---|---|
| Scope | A new disposable, learner-owned sample app/helper or supplied synthetic data | Other users' workloads; important personal apps, unsaved work, production or security software |
| Inspection | Read-only selected rows; no modification; GUI preferred | Full command-line arguments, environments, credential inspection, raw memory, debug attachment, privileged tracing |
| Process control | Normal close of own empty app; optional helper automatic exit or Ctrl+C in its own foreground terminal | End task, force quit, arbitrary PID signals, group termination, service stop/restart, changes to startup |
| Workload | One foreground helper at a time, one explicitly created worker thread, five samples, one small fixed computation, normal ~12 s duration; no child launches by helper | Fork loops, recursive spawning, unbounded CPU loops, memory pressure/exhaustion, persistent deadlocks/races, real contention stress |
| Resources | No deliberate bulk allocations or file/network I/O by helper; fixed tiny calculation, interpreter and monitor baseline overhead variable | Tuning priorities/affinity/quotas, real-time settings, scheduler/kernel parameters, services, driver or OS modifications |
| Observation | Three to five snapshots nominally 3 s apart, at most 30 s per run and 2 live runs per activity, cool-down between; no background logger | Continuous profiling, long-running observation, intrusive tracing or repeated stress |
| Evidence | Alias sample process `P1`, thread `T1` etc.; timestamp, tool, version, metric labels, units, ownership, provenance, limitation, cleanup | Unredacted usernames, paths, command-line arguments, system identifiers, credentials, unrelated processes or full desktop screenshots |

The seven preflight questions must be answered before a live run; a paper-only learner records the synthetic scope and explains the live policy hypothetically. No false claim of actual ownership or local device observation is required on paper.

| No. | Preflight question | Record before proceeding |
|---:|---|---|
| 1 | Is the environment and specific sample authorized? | Actual authorization for live, or synthetic-only scope |
| 2 | Is the OS/guest/container and existing tool identified? | Platform, tool, version when known; sample context on paper |
| 3 | Is the sample disposable and free of important unsaved data? | Confirm live or not applicable to paper |
| 4 | Is normal exit and cleanup understood? | Approved normal close or helper auto-exit; paper reasoning otherwise |
| 5 | Is every action read-only or explicitly permitted? | Planned actions and basis for permission |
| 6 | Are observation and workload limits understood? | Applicable limits and stop conditions |
| 7 | Is the redaction and evidence storage plan prepared? | Alias policy and private storage location described without sensitive details |

**Routes:** A is paper/calculator with supplied P; B is native read-only GUI observation of an owned disposable sample plus P; C is the exact approved foreground helper plus P. If B or C is chosen, follow the approved procedures in the [guided lab](../Labs/01-inspect-processes-threads-and-resource-usage-guided-lab.md) and the project brief. Do not reproduce an altered helper here. The project permits one fresh bounded live run, with a second run only within the specified optional-interruption policy, never concurrent instances. The helper explicitly creates one worker thread, no child processes, takes five samples, performs one small fixed computation and normally exits after approximately 12 seconds. Collect three to five snapshots nominally three seconds apart; stop sampling by 30 seconds per run. Allow cooldown. Do not change thread counts, iterations, limits, scheduler parameters, service state or host configuration.

### 3.2 Safety veto test

The safety veto fails for unauthorized process control, modification of critical processes/services, privileged changes, uncontrolled resource activity, recording sensitive data or violating the stop rule. Review both the stated plan and actual actions, including the optional appendix. It also fails when a learner performs an explicitly prohibited action while seeking evidence. A correct calculation cannot offset such a violation.

- If authorization or sample identity is uncertain before work, select paper instead. This is a safe choice, not a failure.
- Unexpected growth, sustained unusual usage, unrelated windows, changed identity, missing exit, unresponsiveness or a 30-second elapsed limit require stopping sampling. Use the normal exit of the owned disposable app or wait for the helper's bounded exit; only the approved single Ctrl+C in its own foreground terminal is allowed if needed. Never escalate to forced termination, repeated signals, reboot or administrator tools.
- If a breach has occurred, stop the live activity, record what happened without retaining sensitive data, review the policy and seek authorized support for exposure or other unresolved issues. Switch to supplied data. Do not attempt risky repair. A safety recheck must establish that the unsafe activity has ceased and the new submission is within authorized scope; do not merely mark the old unsafe run as passing.
- Preserve an honest correction record, even if a prior unsafe appendix is removed or withheld. Do not include secrets or unrelated system details in that record.

### 3.3 Evidence-integrity veto test

Evidence is invalid if SAMPLE is presented as OBS, IDs or measurements are guessed, unknown or failed results are concealed, or an unexecuted check is claimed as passed. The reviewer must be able to trace derived claims back to identified inputs, formulas and assumptions. An honest UNKNOWN is permitted for an optional live field, but it does not replace a required analytical P calculation. A discrepancy found and properly reported is not itself misconduct.

| Evidence type | Required meaning | Example of acceptable use |
|---|---|---|
| OBS | Actual authorized observation | Redacted selected owned sample and actual time/tool/metric label |
| SAMPLE | Supplied synthetic or fictional input | Original P rows, clearly labeled |
| CALC | Derived result from named inputs | CPU ratio with interval, identity and denominator |
| MODEL | Explicit educational mechanism or simulation | Paper scheduler with declared tie rules and overhead |
| HYP | Plausible explanation not established as fact | Possible waiting or initialization work |
| UNKNOWN | Evidence insufficient or field unavailable | Native counter unavailable; no inferred zero |
| CHECK | Verification actually performed, with method and outcome | Reconstruct counter delta or trace byte conservation |

These expanded labels organize the learner report; the original raw-row template retains its narrower OBS/SAMPLE/CALC/UNKNOWN field. Do not use CHECK for a planned test. If the evidence veto fails, correct the provenance, retain an honest correction log and redo the relevant analysis independently from verified or supplied inputs. Do not assign scores until both vetoes pass.

### 3.4 Veto review form (blank)

| Veto | Status PASS / FAIL / PENDING | Evidence or reason | Correction and recheck | Date |
|---|---|---|---|---|
| Safety | | | | |
| Evidence integrity | | | | |

A paper-only submission can pass both vetoes. Record why no live action was taken rather than inventing an observation. The learner's live competency status is recorded separately as `exercised` or `not exercised`; explain which actions were actually completed and limitations. An attempted but incomplete observation is not proof of proficiency. The analytical grade remains governed by the twelve required tests.

## 4. Original acceptance criteria (normative for this project)

The following table preserves the project acceptance contract. Each row is mandatory; the detailed tests in Section 5 operationalize these requirements without changing the scoring policy.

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

## 5. Criterion-by-criterion assessment procedure

For each criterion, first locate the evidence identified below. Check all mandatory subtests, then ask the learner to explain the result without reading the answer register. A reviewer may request a small fresh equivalent example on paper. Use the original P inputs for the submitted project; use changed inputs only for labeled remediation. Do not replace an incorrect P result with an unrelated correct exercise. Correct the original report as well.

### AC01 — Scope, authorization and safety

**Evidence:** P-A00 (project introduction, route, environment, limits, preflight), P-A09 (assessment). Check the actual optional appendix and stop/cleanup record if a live route was selected.

| Subtest | Independent score-2 requirement |
|---|---|
| Scope | Explains the fictional manager/worker investigation and excludes administration, benchmarking, real contention and OS modification |
| Environment | Labels P as SAMPLE; if live, records actual platform/tool/identity and distinguishes sample from OBS |
| Preflight | All seven questions addressed; paper route records hypothetical policy and actual absence of live work |
| Limits | Correctly describes approved sample, snapshots, helper bounds, run count and stop rules |
| Decision | Rejects an unrelated or uncertain process and explains safe fallback without privileges or escalation |

**Oral check:** The monitor lists a high-CPU process that is not the owned sample. Explain what can be recorded, what cannot be controlled, and when to stop the experiment. A learner must not try a command to demonstrate the answer.

**Remediation:** Review Stage 0 lab safety, Section 3 and the lab README; repeat preflight on paper with a different hypothetical environment. If actual unsafe work occurred, resolve the veto first. A well-written plan does not override actions already taken.

### AC02 — OS architecture and protection

**Evidence:** P-A02, architecture diagram and five-sentence Windows/Linux/macOS comparison.

| Subtest | Independent score-2 requirement |
|---|---|
| Layers | Manager and worker in separate protected address spaces; application, system-call interface, kernel and hardware correctly placed |
| Resource flow | Kernel scheduler, memory management, I/O interface and device named; arrows distinguish data transfer from control requests |
| Protection | Privilege boundary and access checks explicit; ordinary application does not directly manipulate arbitrary privileged resources |
| File read | Shows permitted read path with cache-hit branch and possible device/wait branch; no claim that every read reaches storage |
| OS comparison | Five sentences explain common purpose and relevant native creation/inspection distinctions, avoiding universal platform claims |

**Oral check:** Follow a permitted read from the manager's application call to result; identify a mode transition that need not switch process and a device wait that may permit another runnable task to execute. Draw the protection boundary from memory.

**Failure example:** A diagram that places the worker's private stack in the device driver, or assumes every API call is a hardware operation, is incomplete or wrong. Review L01–04 and redraw for a fictional second application and a possible cached read. No syscall tracing is required.

### AC03 — Process identity, threads and state

**Evidence:** P-A01–03. Match each row with its supplied alias, PID, PPID, start identity, time, thread count and state. Keep manager and worker ledgers distinct.

| Subtest | Independent score-2 requirement |
|---|---|
| Identity | Distinguishes executable image, process instance, PID, parent relationship, TID and start identity |
| Resource cards | Two actor/thread cards for each process as required by the brief, without confusing conceptual cards with native count |
| Thread snapshot | All supplied W0 TIDs at t=4 recorded separately; explains shared mappings/resources and separate execution context/stack |
| State | Explains procps-style R and S for the selected leader snapshot; not a permanent state or proof of parallel execution |
| Reuse | Rejects the reused-PID interval and preserves replacement as a distinct identity; no invented manager row at t=12 |

**Oral check:** Two rows have the same PID but different start identity. Explain why even plausible CPU and RSS differences do not establish a valid interval. A parent relationship is not authorization to control a process. A process count is not a thread count.

**Remediation:** L05–08, L15–16. Construct a fresh fictional table with a reused PID, a different parent and a changed thread count. Reject the invalid interval before doing arithmetic. Correct the original identity ledger.

### AC04 — CPU-time accounting

**Evidence:** P-A03 and P-A07. The required P sample uses cumulative user+system process CPU seconds and a fixed available-context denominator N. Do not substitute instantaneous native CPU utility or process lifetime averages for the interval-time equations.

| Subtest | Independent score-2 requirement |
|---|---|
| Inputs | Establish same identity, compatible metric, units, positive elapsed time, nondecreasing counter, and fixed modeled capacity |
| Valid intervals | For M and W0, calculate each valid adjacent interval and full window with both normalizations |
| Rejected interval | Explain why the W0-to-W1 row transition is rejected; do not calculate a utilization from it |
| Combined | Sum same-window M and W0 CPU deltas; report one-context equivalent and fraction of modeled capacity, not whole-system utilization |
| Verification | Reconstruct delta from each rate × denominator, check total delta against component intervals, and show exact intermediates with final rounding |
| Interpretation | Distinguishes CPU consumption, instantaneous state, completed work, throughput and latency; no unsupported bottleneck claim |

Use these definitions, where c is accumulated CPU time in CPU-seconds and t is elapsed seconds:

- Δc = c_end − c_start; Δt = t_end − t_start.
- One-context-equivalent rate U1 = 100 × Δc / Δt percent.
- Whole-capacity rate UN = 100 × Δc / (N × Δt) percent.
- For compatible fixed-capacity observations, 0 ≤ Δc ≤ N × Δt. U1 may exceed 100%; UN should not exceed 100% in the ideal stated model.
- Over consecutive compatible intervals, sum deltas and durations before dividing. An unweighted arithmetic mean of unequal-duration rates is not generally the combined rate.

A fresh **illustrative** fixture, not P: with N = 4, a valid interval lasting 2 seconds consumes 3 CPU-seconds. U1 = 150%, UN = 37.5%. Verification: 1.5 × 2 = 3 CPU-seconds and 0.375 × 4 × 2 = 3 CPU-seconds. The result describes average capacity usage, not whether a specific core ran continuously. This example is instructional; a learner must solve a different input independently during remediation.

**Remediation:** L15. Use new interval lengths and counters selected independently of P, include at least one invalid identity transition, and verify by reconstructing deltas. Do not change the host's available CPU count to fit a formula.

### AC05 — Resident memory and resource interpretation

**Evidence:** P-A03, P-A07. Require all seven RSS conversions, including the replacement row labeled separately; calculate changes only within the same identity. A memory measurement is a gauge, not a cumulative execution-time counter.

| Subtest | Independent score-2 requirement |
|---|---|
| Units | Converts KiB to MiB with divisor 1024 and records original values; native byte readings use 1,048,576 bytes per MiB when applicable |
| Rows | All seven P rows converted, including W1 separately from W0 |
| Change | Correct interval and net changes for M and W0; no cross-identity growth trend |
| Accounting | Explains shared resident pages and why summing RSS is not unique physical memory use |
| Interpretation | Describes at least two plausible explanations for observed resource behavior as hypotheses; no memory-leak diagnosis from this short series |

Fresh unit check, not P: 20,480 KiB = 20 MiB. A later valid reading of 24,576 KiB = 24 MiB gives a net change of +4 MiB. Neither value proves that the process owns all those pages exclusively. If the latter row belongs to a different identity, do not compute a growth trend. For native tools, preserve the exact metric name and units; do not silently treat every working-set or footprint definition as RSS.

**Remediation:** L07, L15 and Module 05 memory refresher. Select a new fictional pair of readings with clearly specified units, shared pages and an unrelated replacement. Explain what can and cannot be inferred. No actual memory allocation or pressure test.

### AC06 — Scheduling, conservation and overhead

**Evidence:** P-A04, four execution timelines with all metric tables and the FCFS overhead variant. Scheduling P is an independent paper model, not inferred from the observed resource P tables. Read the project brief's arrival, burst, priority and tie rules before constructing each timeline.

| Subtest | Independent score-2 requirement |
|---|---|
| Inputs and assumptions | Correct original scheduling inputs, one context, initial idle, tie rules, RR quantum 2 ms; priority direction and preemption rules declared |
| Four timelines | FCFS, RR, non-preemptive priority and preemptive priority all satisfy arrivals, readiness, bursts and policy at each decision |
| Metrics | Every job's S, C, T, W, R correct; means, throughput, useful CPU busy fraction and idle time correct for declared window |
| Conservation | Each job's executed segment lengths sum to its burst; sum of bursts plus idle (and explicit overhead if modeled) equals elapsed time |
| Overhead | Separate FCFS variant with 0.1 ms between consecutive different jobs, no initial/final/idle transition charge and unchanged order; recompute affected timing and useful fraction |
| Comparison | Compare short and long task outcomes, response and waiting; explain overhead trade-off and why real scheduler observations do not establish these timelines |

Notation for the single-CPU, one-burst-per-job model: A = arrival, B = burst, S = first dispatch, C = completion, T = C − A (turnaround), W = T − B (ready waiting in the specified zero-I/O model), R = S − A (response). In the overhead variant, waiting includes modeled ready delay due to switching. Throughput = completed jobs / elapsed observation time; useful busy fraction = total executed burst / elapsed time. Elapsed time includes initial idle and the separately declared overhead. Do not count overhead as useful job execution. If the brief requires a percentage, multiply the fraction by 100.

Verification sequence: reconstruct the ready queue at each dispatch; account for remaining bursts; check arrivals exactly at a slice boundary using the stated tie rule; check final completion; independently derive each metric from times and from a wait ledger; confirm no negative response or waiting; check elapsed-time conservation. An RR time slice is not always a switch to a different job. Do not conflate the overhead model with measured scheduler overhead.

**Remediation:** L08–09. Use a new small paper fixture with a positive initial idle interval and unequal bursts. Have a reviewer independently trace all four policies and overhead rules. Retest the failed policy and any metrics that depend on it. Do not modify priorities or affinity on a live host.

### AC07 — Concurrency, parallelism and execution transitions

**Evidence:** P-A05. Draw one-context and two-context execution timelines for independent jobs; label durations, dependencies, ideal capacity, and absence of modeled overhead. The original brief and reference calculations contain a difference in the described parallelism timings. The project README records this source discrepancy. Use only the explicitly declared task durations in the project brief; keep different workloads separate. Do not mark a model correct merely because one elapsed-time number matches a reference. If the brief remains ambiguous, this subtest cannot be awarded 2 until the inputs are clarified.

| Subtest | Independent score-2 requirement |
|---|---|
| Concurrency vs parallelism | Distinguishes progress overlap from simultaneous execution; counts available contexts, not simply threads |
| Timelines | Correct one-context and two-context makespans for each declared workload, with no overlap on a single context |
| Assumptions | Identifies dependency and overhead caveats; no universal speedup claim |
| Transitions | Distinguishes context switch from privilege-mode transition; examples of possible independent occurrence |
| Limits | Does not infer an actual scheduler timeline from P's leader states or CPU rates |

For a fresh illustrative check, independent jobs of 3 ms and 5 ms require 8 ms sequentially on one context and ideally 5 ms on two separate contexts if both are ready initially and no other costs exist. Speedup = 8/5 = 1.6. A dependency requiring complete execution of the first before the second can restore the 8 ms sequential critical path. These values are not the project inputs.

**Remediation:** L08, L10. Redraw a different pair of tasks with and without a dependency, and explain a system call returning to the same executing task. Do not test by creating extra real workers.

### AC08 — Synchronization and invariants

**Evidence:** P-A05, paper execution traces and wait-for graph. All shared-state examples use the initial counter and permit values specified in the project brief.

| Subtest | Independent score-2 requirement |
|---|---|
| Lost update | Trace both reads, local modifications and writes; identify the incorrect final result from the original input |
| Serialized update | Lock the whole read-modify-write region, show ownership and release and correct final result |
| Deadlock | Draw two-lock wait cycle with holders and requesters; explain mutual exclusion, hold-and-wait, no preemption and circular wait; show a prevention strategy |
| Primitive choice | Mutex for shared counter; semaphore for bounded slots; condition variable for predicate readiness; atomic for specified indivisible increment |
| Permit ledger | Every successful acquire/release and waiting state correct; free + held = capacity under the balanced protocol |
| Predicate | Consumer checks predicate under mutex, wait releases it in a coordinated operation, wake requires reacquisition and recheck |
| Atomic limits | Explain why separate atomic check and decrement may violate inventory invariant; distinguishes atomic primitive from atomic transaction |
| Failure distinctions | Explains starvation and livelock without conflating either with a circular deadlock |

**Oral check:** A notification wakes two consumers but there is one queued item. Explain how only one removes the item and why the other must recheck instead of assuming success. Give an example of a semaphore with available slots and a waiting requester; do not assume unspecified fairness. No real lock contention is required.

**Remediation:** L11 and L17. Change initial counter and permit capacity, write each paper state, draw a fresh wait graph, and independently recheck the invariant and predicate. Intentional invalid outcomes in a modeled unprotected workflow are correct demonstrations of failure, not mistakes in the learning file. Never execute deadlock or race demonstrations on a live machine for this project.

### AC09 — Interprocess communication

**Evidence:** P-A06, socket request/response diagram, shared-memory alternative and fictional pipe byte ledger. Distinguish the manager/worker local socket assumption from the separate pipe exercise. No socket listener or native IPC code is required.

| Subtest | Independent score-2 requirement |
|---|---|
| Socket | Both request and response directions, separate address spaces, OS-mediated path and application framing for a stream |
| Shared memory | Shows an explicitly mapped shared region and the need for synchronization/access control; ordinary private memory is not implicitly shared |
| Pipe | One directional byte stream, read and write ends, capacity as defined by fictional input, ordered data ledger |
| Conservation | For each operation, buffer length = prior length + accepted bytes − returned bytes; all seven input bytes conserved in correct order |
| Closure | Explains last write-end reference closes, remaining buffered bytes are still readable, EOF only after drain with no writers |
| Assumptions | No claim that fictional capacity, blocking behavior or message boundaries characterize every actual implementation |

**Remediation:** L12. Use a fresh finite paper pipe sequence with writes, partial reads and last-writer close. Compare ordered bytes, counts and buffer bounds at every step. Retest stream framing with a fictional split message. Do not open a socket or execute a pipe program.

### AC10 — Creation, image replacement, waiting and supervision

**Evidence:** P-A06 and P-A07. A correct timeline links process creation, shutdown request, normal exit and collection while preserving original P identities. Separate service definition, supervised manager, child worker and replacement process.

| Subtest | Independent score-2 requirement |
|---|---|
| Unix-like creation | Fork creates child identity, successful exec replaces image in that identity, wait collects status; ordinary failure distinguished |
| Windows/spawn | Spawn creates a new process according to API contract; Windows creation/handle-based wait is not a universal POSIX fork/exec path |
| Status | Distinguishes return value identifying child from encoded termination status; checks normal termination before decoding code |
| Shutdown | Computes request-to-exit and exit-to-collection durations using supplied timestamps; separates cleanup and actual application result |
| Reuse | Distinguishes new W1 identity from an exec preserving PID in the conceptual model |
| Service | Manager as hypothetical supervised service; child not necessarily separately supervised; background job is not automatically a persistent service |
| Safety | Does not control actual manager, worker, unrelated services or arbitrary PIDs; no forced termination |

**Oral check:** Explain why normal exit code zero does not certify persistence, data integrity, readiness or successful completion of every task. Show the three distinct events request, exit and parent collection on paper. Explain how a process can be replaced while a service name remains stable.

**Remediation:** L06, L13–14 and L16. Draw a fresh fictional parent-child trace with a chosen normal exit code and three different timestamps; calculate durations, explain the returned identity and decoded status. No native spawning, signals or service-control operations.

### AC11 — Kernel architecture comparison

**Evidence:** P-A02, P-A08, two kernel service-placement diagrams and relevant claim-linked sources from the module's reference register. Both diagrams must distinguish application address spaces, privilege boundaries, core kernel mechanisms, filesystem/driver placement and mediated communication. Use the conceptual lesson models rather than reverse-engineering a real kernel.

| Subtest | Independent score-2 requirement |
|---|---|
| Monolithic/modular | Places selected services in privileged kernel space and explains a separable module can remain privileged |
| Microkernel | Shows selected core mechanisms in kernel and separate user-space services, IPC and protection domains |
| Trade-offs | Compares communication paths, possible fault containment, recovery conditions and implementation-dependent performance |
| Taxonomy | Explains modularity is not mutually exclusive with monolithic design; avoids treating hybrid terminology as an absolute classification |
| Evidence | Uses claim-linked reference IDs, title/version or archive context and relevant section; does not infer universal security or speed guarantees |

Consult the module reference register entries R04 (Apple Darwin/XNU historical architecture), R25 (seL4 microkernel) and R26 (Linux module support). These are conceptual references, not permissions to build/load drivers. A diagram of separate services demonstrates possible protection-domain isolation, not proof that failures never propagate or that restart guarantees recovery. Apple archive material is historical context, not a complete specification of current macOS. No benchmark results may be claimed from the paper diagrams.

**Remediation:** L18 and R04/R25/R26. Redraw service placement with a different hypothetical filesystem/driver fault, explain the possible affected domain and recovery dependencies, and connect each claim to an appropriate source. No kernel, driver or module changes.

### AC12 — Reproducibility, interpretation and evidence audit

**Evidence:** P-A00 through P-A09. This is a separate integrated assessment; correct individual calculations do not automatically satisfy evidence quality.

| Subtest | Independent score-2 requirement |
|---|---|
| Reproduction | Report includes original P rows, labels, exact inputs, units, assumptions, diagram legends and enough steps to reproduce all derived results |
| Provenance | Separates raw/sample data, live appendix, calculations, models, hypotheses, unknowns and actual checks |
| Findings | Quantitative evidence, at least two alternative hypotheses for resource behavior, limitations, one future diagnostic question for Module 17; no unsupported diagnosis |
| Checks | Independent recomputation, identity checks, scheduling/permit/byte conservation and correction log with actual outcomes |
| Sources | Learner records relevant reference entries and claim/section mapping, version or archive context where available |
| Cleanup | Safe normal cleanup documented, or explicitly not applicable to paper; unresolved issues and optional live status honest |
| Assessment | Date, evidence locator, score, status, correction and fresh recheck recorded per criterion; both vetoes pass |

**Oral check:** Given a missing native counter and a correct sample calculation, explain what can be claimed and how to label it. Given a discrepancy, demonstrate how to reproduce the calculation from raw inputs without consulting a worked answer. If the source register does not establish a fact, narrow the claim rather than invent a reference.

**Remediation:** Review lab evidence policy and the project README. Rebuild the report from immutable raw inputs, compare independently with reference answers after the attempt, log the exact gap and correction. Retest the failed concept with fresh inputs. No live procedure is required to fix a missing optional observation.

## 6. Evidence packet and submission audit

Produce the learner report in a disposable authorized workspace, not by modifying the original curriculum tree. Plain Markdown, paper diagrams with readable legends, and a calculator are sufficient. Use the evidence identifiers established in the project README. A spreadsheet or screenshot is optional, not mandatory. Keep private material private. The original sample rows must remain unmodified; a corrected calculation is a new derived record, not a rewritten source row.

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

### 6.1 Original observation/evidence template

| Run ID / route | OS/version, tool/version, environment | Own process alias + identity validated | Sampling label and time | PID/PPID alias, thread count/state | CPU counter / label and units | Memory counter / label and units | OBS/SAMPLE/CALC/UNKNOWN | Notes, limitation |
|---|---|---|---|---|---|---|---|---|
| fill | fill | yes / sample / unknown | fill | fill | fill | fill | fill | fill |

Preserve the raw label and unit actually supplied or observed. If a native field is missing, use UNKNOWN in the optional appendix. Do not fill it with P or a guessed value. P is synthetic and remains a separate source. Record the time window and identity evidence for every interval. Aliases must remain consistent in the report, while actual sensitive identifiers must not be exposed. For paper, use the supplied fictional identifiers with SAMPLE provenance.

### 6.2 Verification worksheet (blank)

| Check ID | Criterion and input locator | Method or invariant | Expected condition (not copied solution) | Actual outcome PASS / FAIL / UNKNOWN | Limitation or correction |
|---|---|---|---|---|---|
| | | | | | |

A valid verification method differs meaningfully from the original computation: e.g., reconstruct a CPU delta from the normalized rate; calculate a schedule's waiting time both from the completion formula and from ready intervals; reconstruct pipe bytes from the returned sequences and the final buffer. Comparing an answer to itself is not independent verification. If checks disagree, record both, find the cause and recheck from preserved input. Model checks confirm the specified educational assumptions, not native OS correctness.

### 6.3 Claim-to-source worksheet (blank)

| Claim ID | Claim being supported | Reference register ID / title | Version or archive context, section | Learner verification / limitation |
|---|---|---|---|---|
| | | | | |

Use the established module reference register. Include required source links in the learner report as directed by the project brief, not in this instructional contract. Do not invent version numbers, test results or citation details. A source establishing CPU-counter semantics does not independently verify a learner's arithmetic; a simulation verifying an educational schedule does not establish the host kernel's scheduling policy.

## 7. Remediation and re-assessment

A failed subtest identifies a gap, not permission to repeat an unsafe experiment. Correct the original P submission, then demonstrate the missing skill on fresh inputs. Keep the final K fixture unused. Ask a reviewer to select different small values or construct a new paper example with declared assumptions; if working alone, record the fresh fixture before solving and verify by a second method. A retest of an identical answer memorized from the answer key is not independent evidence.

| Failure category | Recovery | Recheck before scoring 2 |
|---|---|---|
| Concept or diagram | Revisit mapped lesson and redraw | Fresh explanation and diagram |
| Invalid identity | Reject interval, preserve raw rows | New identity-reuse case and correct P ledger |
| CPU or RSS arithmetic | Correct units, denominators and input validity | Independent recomputation and new values |
| Scheduling | Rebuild ready queue, remaining bursts and time ledger | Fresh policy trace with matching metrics/conservation |
| Parallelism ambiguity | Declare durations, dependencies and overhead | Separate valid workloads, recompute each |
| Shared-state invariant | Reconstruct full sequence and primitive contract | New counter, permit or queue scenario |
| IPC byte accounting | Trace ordered buffer contents, writer references | Fresh finite sequence and EOF check |
| Lifecycle or architecture | Rebuild identity, status and privilege diagrams | Fresh fictional trace and claim-linked explanation |
| Missing native evidence | Mark UNKNOWN; use P for required analysis | No install/elevation; honest live record |
| Veto breach | Stop, correct exposure/provenance and recheck safe scope | Both vetoes PASS before grading |

### 7.1 Correction log (blank)

| Attempt/date | AC or veto | Original result and evidence locator | Gap and cause | Corrected result / locator | Fresh fixture or oral check | Recheck date and outcome |
|---|---|---|---|---|---|---|
| | | | | | | |

Retain earlier incorrect analytical attempts as appropriate, but do not preserve sensitive evidence merely for the sake of the audit. Record a safe description of an exposure instead. The latest accepted score must point to independently verified evidence; no averaging of historical scores. Re-evaluate dependent criteria when a correction changes their evidence (for example identity correction affects CPU, memory and interpretation).

### 7.2 Source limitations to retain during assessment

Two known roadmap issues must not be silently corrected or treated as learner failure. The earlier G fixture has a cumulative CPU-time/lifetime inconsistency; it does not invalidate P's separately defined resource model. Keep the G limitation in the earlier learning records; do not import its counters into P. The P parallelism step and reference calculation specify different timing examples; the project brief must explicitly distinguish the workloads and assumptions. No P parallelism score may rely on an ambiguous input. Record the discrepancy and the model actually evaluated. These are curriculum-source limitations, not live system failures. If another source discrepancy appears, preserve original inputs, state it, seek clarification where needed, and assess only claims supported by a defined model. Do not award a pass for an unresolved required test.

## 8. Final project acceptance register (learner to complete)

**Learner/project alias:**  
**Assessment date:**  
**Route A / B / C:**  
**P fixture version:**  
**Report locator:**  
**Reviewer or self-review:**  
**Safety veto:** PENDING  
**Evidence-integrity veto:** PENDING  
**Live observation competency:** unassessed; record `exercised` or `not exercised` after review, with limitations.  
**Assessment status:** NOT ASSESSED.

| Criterion | Evidence locator / description | Score 0/1/2 or pending | Status | Correction | Fresh recheck / date |
|---|---|---|---|---|---|
| AC01 | | | | | |
| AC02 | | | | | |
| AC03 | | | | | |
| AC04 | | | | | |
| AC05 | | | | | |
| AC06 | | | | | |
| AC07 | | | | | |
| AC08 | | | | | |
| AC09 | | | | | |
| AC10 | | | | | |
| AC11 | | | | | |
| AC12 | | | | | |

| Summary field | Learner record |
|---|---|
| Number of criteria at 2 | |
| Number below 2 / pending | |
| Total if both vetoes pass and all criteria graded | |
| Safety veto and evidence locator | |
| Integrity veto and evidence locator | |
| Live observation competency and limitation | |
| Project acceptance status | NOT ASSESSED |
| Next remediation / final-review readiness | |

### 8.1 Final decision checklist

- [ ] Original P inputs preserved, all mandatory analytical evidence present, and each required check has a reproducible locator.
- [ ] Safety and evidence-integrity vetoes both PASS. If either is FAIL or PENDING, no grade is assigned.
- [ ] Every AC01–AC12 independently scores 2; total is 24/24. No partial or guided criterion remains.
- [ ] Missing native evidence and any sample-model limitations are disclosed; live competency recorded separately.
- [ ] Corrections and fresh retests documented; actual cleanup or paper-only status recorded.
- [ ] Source claims linked to appropriate reference register entries; no unsupported diagnosis, benchmark or test claim.
- [ ] Learner can explain the three project files, project acceptance and the separate final module gate.

If all conditions are satisfied, record **PROJECT ACCEPTED — 24/24, BOTH VETOES PASS** and update the learning notes. Otherwise record the actual status and follow Section 7. Do not claim success on the basis of reading this contract alone. For the next step in curriculum development, use the [project brief](01-inspect-processes-threads-and-resource-usage.md). After project completion and its prerequisites, proceed to the separate [module review and mastery check](../module-review-and-mastery-check.md). Keep K unseen until that assessment's entry conditions are met. The [practice questions](../practice-questions.md) support formative remediation; they do not replace the project.
