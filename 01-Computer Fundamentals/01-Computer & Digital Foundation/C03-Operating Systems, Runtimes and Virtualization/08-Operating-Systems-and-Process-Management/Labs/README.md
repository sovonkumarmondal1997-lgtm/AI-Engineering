# Laboratories — Operating Systems and Process Management

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/` (Stage 0)  
**Category:** `C03-Operating Systems, Runtimes and Virtualization/`  
**Module:** `08-Operating-Systems-and-Process-Management/`  
**File:** `Labs/README.md`  
**Version:** 1.0 — instructional-design baseline  
**Purpose:** Laboratory navigation, admission, safety, evidence and mastery contract.  
**Outcome:** O10, integrating O01–O09. **Learner status:** Unassessed.

## 1. Purpose and technical context

The theoretical lessons explained how an operating system mediates access to hardware, creates protected processes, schedules threads, supports communication and coordinates shared resources. The laboratory phase brings those explanations together into an evidence-backed investigation. You will learn to select an authorized execution environment, identify one sample process, distinguish its resources from its threads' execution state, interpret observations, calculate compatible CPU and memory metrics, reconstruct scheduling and communication models, verify results and report uncertainties.

This is **a bounded observation and reasoning laboratory, not a benchmark, stress test, systems-administration exercise or concurrent programming assignment**. The practical skill is not merely opening Task Manager or finding a number. It is establishing what that number measures, whether it belongs to the same process across samples, whether the calculation is legitimate, and what the evidence cannot establish. This is the basis of reliable diagnosis in backend systems, data pipelines, model-serving workers and AI-agent infrastructure.

You do not need to install Linux, create a VM, learn Python or advanced terminal usage, obtain administrator rights, connect to a remote service, or purchase hardware. Paper and a calculator are sufficient for every mandatory analytical outcome. Live tool competency is a separate record, not a requirement that justifies exceeding a safety boundary.

### 1.1 Objectives

By completing this README's admission gate, you should be able to:

1. Distinguish the guided laboratory, independent laboratory, project and final assessment, and select their correct order.
2. Choose one of the three authorized learning routes with a justified fallback.
3. Explain every required preflight condition, resource limit, prohibited operation and stop rule without guidance.
4. Distinguish measured observations, supplied data, models, computed results, documented facts, unknowns and design decisions.
5. Prepare a reproducible, redacted evidence record with compatible identities, units, timestamps and assumptions.
6. Explain when a field or interval must be marked unknown or rejected rather than repaired through unauthorized access.
7. Identify the practical deliverables, verification methods and independent gate requirements before beginning work.

Reading this file does not itself demonstrate any practical competency. Complete the readiness check in §11 before starting a lab.

## 2. Laboratory navigation and dependency order

```text
08-Operating-Systems-and-Process-Management/
├── README.md
├── learning-notes.md
├── Labs/
│   ├── README.md  ← you are here
│   ├── 01-inspect-processes-threads-and-resource-usage-guided-lab.md
│   └── 02-independent-practice-and-evidence.md
├── Projects/
│   ├── README.md
│   ├── project-acceptance-criteria.md
│   └── 01-inspect-processes-threads-and-resource-usage.md
├── practice-questions.md
└── module-review-and-mastery-check.md
```

| Step | File / learning activity | Entry requirement | Exit evidence |
|---|---|---|---|
| 1 | [Module README](../README.md) and all L01–L18 | Upstream entry and safety gates | All theoretical core gates independently passed |
| 2 | This laboratory README | Step 1 complete | Admission gate score 2 and route recorded |
| 3 | [Guided laboratory](01-inspect-processes-threads-and-resource-usage-guided-lab.md) | Admission gate passed | G packet, S0 calculations and guided gate passed |
| 4 | [Independent practice and evidence](02-independent-practice-and-evidence.md) | Guided gate passed | Independent I packet and score 2 |
| 5 | [Projects README](../Projects/README.md), then [project acceptance criteria](../Projects/project-acceptance-criteria.md) | Both practical gates passed | Scope and acceptance criteria understood |
| 6 | [Assessed project](../Projects/01-inspect-processes-threads-and-resource-usage.md) | Step 5 complete | P packet; AC01–AC12 all 2 (24/24), both vetoes clear |
| 7 | [Practice questions](../practice-questions.md) | Use throughout study; remediate before final check | Corrected formative evidence, not a substitute for final assessment |
| 8 | [Module review and mastery check](../module-review-and-mastery-check.md) | Theory, labs and project gates passed | Knowledge ≥16/20 and all starred core correct; fresh K tasks 16/16; both vetoes clear |

Maintain [learning-notes.md](../learning-notes.md) throughout. Its practical reflections refer to your evidence, not copied answer keys. Files listed for future curriculum development are intended navigation targets; use them when available. Do not proceed to Module 09 simply because all lesson files exist.

### 2.1 Fixture separation

| Identifier | Purpose | Rules |
|---|---|---|
| G | Guided observation case | Supplied fictional Linux-style process/thread snapshots and lifecycle; learn the method using the worked guidance |
| S0 | Guided scheduling example | Construct FCFS and RR schedules, then compare with reference results |
| S1 | L09 theory gate | Complete its fresh FCFS/RR trace before using the key; do not confuse with independent I |
| I | Independent observation and scheduling inputs | New process records, identity change and scheduling inputs; solve independently before looking at answers |
| P | Assessed project inputs | Demonstrate an integrated investigation with the project rubric |
| K | Fresh final practical and scheduling assessment | Reserve for the final mastery check; do not preview or use as routine practice |

`SAMPLE` inputs are not measurements of your machine or predictions of helper output. `CALC` is the result of solving a fixture. An optional live appendix never replaces the required fixed-input calculations or merges with them. Guided work may use guidance; independent and assessed work must be your own. If you see a key before a supposedly fresh attempt, declare it, preserve the record and use fresh inputs under the activity's remediation rules. Do not use K as an ordinary practice set.

## 3. Prerequisites and readiness

### 3.1 Upstream foundations

Review actual evidence from Stage 0 modules 00–07, particularly the safe-lab guidance in Module 00 and data-protection rules in Module 06 before opening any monitoring utility. Use an authorized environment only. Module 04 explains CPU execution contexts and registers, Module 05 explains address spaces and locality, Module 06 explains buffered I/O and persistence, and Module 07 explains the driver, interrupt and boot mechanisms. Module 02 supplies binary units and arithmetic. If these are uncertain, return to the relevant module rather than guessing or installing a diagnostic utility.

### 3.2 Theory-to-practice map

| Outcomes | Lesson prerequisites | Laboratory demonstration |
|---|---|---|
| O01 | L01–04 | Application → library / system call → protected kernel → hardware map |
| O02 | L05–07, L16 | Process/thread identity, parent relationship, lifecycle and image replacement trace |
| O03 | L08 | Ready/running/blocked transition ledger, mode transition vs context switch |
| O04 | L09 | FCFS, RR and priority timeline metrics with stated assumptions |
| O05 | L10–11 | Interleaving, parallelism, lost updates and deadlock graph on paper |
| O06 | L12–14 | IPC choice, pipe byte conservation, shutdown and supervised job reasoning |
| O07 | L15 | CPU-time counter deltas, RSS conversions, snapshot and identity limitations |
| O08 | L17 | Mutex coverage, permit conservation, predicate recheck, atomic workflow limits |
| O09 | L18 | Kernel architecture, placement and protection-boundary reasoning |
| O10 | All lessons | Safe scope, evidence, verification, interpretation, cleanup and remediation |

Complete the 18 lesson gates before admission. You should already be able to convert KiB to MiB; distinguish a cumulative CPU counter from elapsed time; recognize software threads vs logical processors; reject a reused PID interval; draw a simple scheduling trace; and reason about EOF, lock ordering and exit status. This file is an operating contract, not a replacement for theory or the detailed lab instructions.

## 4. Required equipment and route selection

### 4.1 Minimum equipment

| Equipment or environment | Required? | Purpose / limitation |
|---|---|---|
| Paper or local plain-text notes | Yes, either | Diagrams, tables, reasoning, evidence IDs |
| Calculator or existing spreadsheet | Yes, either | Arithmetic after writing the formula; no new app required |
| Supplied G, I, P and K fixtures | Yes, when scheduled | Comparable analytical inputs; reserve K for assessment |
| Authorized existing desktop or VM | Only for live route | Use what you already have; no VM setup or installation required |
| Existing native process monitor | Optional | Read-only selected rows; fields and permissions vary |
| Trusted existing Python 3.8+ interpreter | Optional helper route only | Run only the reviewed prewritten helper in the guided lab; no packages or virtual environment |
| Administrator account, GPU, cloud service, network listener | No | Not required or permitted as an added learning dependency |

### 4.2 Three permitted routes

| Route | Choose when | Evidence and scope |
|---|---|---|
| A — Paper / calculator (`SAMPLE`) | No compatible OS, uncertain identity, unfamiliar tools, safety failure, or preference for paper | Complete all required fixed fixtures, diagrams, calculations and independent checks; live competency not exercised |
| B — Native GUI read-only + sample data (`OBS` + `SAMPLE`) | Authorized existing OS, clearly identified disposable owned app, known ordinary close | Observe three to five selected snapshots if permitted; complete all required sample calculations independently; unknown native fields remain unknown |
| C — Approved foreground helper + read-only observation (`OBS` + `SAMPLE`) | All B safety conditions plus trusted existing interpreter and understood launch/cleanup procedure | Use only the exact prewritten helper from the guided lab; optional approved selected-process query; all fixed fixtures still required; separate actual observations |

For route B, use an empty new learner-owned app, not your primary editor with unsaved work. A new window may reuse an existing process. If you cannot establish which process belongs to your disposable sample, stop and use route A. Do not manufacture another process to force a desired result.

For route C, do not independently write a process-spawning experiment. Review the guided lab's exact helper behavior before executing anything. It explicitly creates one worker thread; a runtime can expose additional native threads, so the Python thread count is not a guaranteed OS thread count. It does one fixed small sum and prints observations before normal cleanup. Do not modify its parameters, add network calls, or turn it into a continuous profiler.

```text
Complete theory gates and read safety rules
              |
              v
All seven preflight conditions pass for a live route?
       no ----+---- yes
       |             |
       v             v
   Route A       Authorized disposable sample identifiable?
                     no --> Route A
                     yes
                      |
                      v
                 Existing compatible monitor?
                     no --> Route A
                     yes
                      |
                      v
       Trusted interpreter + understood bounded helper procedure?
            no --> Route B (or A)
            yes -> Route C (or B or A)
All routes --> fixed-fixture analytical evidence + separate route record
```

Never substitute a more intrusive tool to make a missing field visible. A live attempt that becomes unsafe or uncertain returns to the paper route; it is not a reason to escalate privileges. A route choice is not a score.

### 4.3 Platform compatibility and tool boundaries

Choose one existing native route, not every platform. The detailed approved recipes belong to the guided lab and L15. Review [L15 — process inspection](../15-process-inspection-task-manager-and-system-monitor.md) before a live activity. Use its exact approved queries only; this README does not add new commands.

| Platform | Existing read-only utility | Typical useful fields (if exposed) | Boundary / fallback |
|---|---|---|---|
| Windows 10/11 family | Task Manager; optional approved non-elevated PowerShell selection | PID, thread count, CPU time, displayed CPU/memory labels; selected process start time/working-set properties may be available | Do not use End task, priority, affinity or service actions; if inaccessible mark UNKNOWN |
| Linux distribution | Existing System Monitor or KDE System Monitor; optional approved procps-ng `ps` selections | PID, PPID, `stat`, `nlwp`, `TIME`, RSS and selected native thread rows where supported | Do not use whole-system argument listings or arbitrary process files; `ps` implementation and fields vary |
| macOS | Activity Monitor | Process name, PID, CPU time, percentage, threads and memory fields where available | No Stop/Force Quit or process sampling/diagnostics; record actual column labels; do not assume Linux-style RSS |
| Other OS, restricted environment, or no monitor | Paper and supplied fixtures | All required model inputs | No installation, remote access or security bypass |

Record OS/version, host/guest/container context, monitor/version (UNKNOWN if unavailable), allowed scope and actual field labels. Distinguish displayed system logical processors from CPU capacity genuinely available to the workload; quotas or environment restrictions may matter. A monitor showing a process does not authorize controlling it. The platform descriptions are scoped educational guidance, not promises that all fields appear in every version or language.

## 5. Mandatory safety rules — admission contract

Read each row of this table aloud before selecting any live activity. The same boundaries govern the project. These restrictions override any additional features in native tools or examples in general documentation.

| Boundary | Permitted / required | Prohibited |
|---|---|---|
| Scope | A new disposable, learner-owned sample app/helper or supplied synthetic data | Other users' workloads; important personal apps, unsaved work, production or security software |
| Inspection | Read-only selected rows; no modification; GUI preferred | Full command-line arguments, environments, credential inspection, raw memory, debug attachment, privileged tracing |
| Process control | Normal close of own empty app; optional helper automatic exit or Ctrl+C in its own foreground terminal | End task, force quit, arbitrary PID signals, group termination, service stop/restart, changes to startup |
| Workload | One foreground helper at a time, one explicitly created worker thread, five samples, one small fixed computation, normal ~12 s duration; no child launches by helper | Fork loops, recursive spawning, unbounded CPU loops, memory pressure/exhaustion, persistent deadlocks/races, real contention stress |
| Resources | No deliberate bulk allocations or file/network I/O by helper; fixed tiny calculation, interpreter and monitor baseline overhead variable | Tuning priorities/affinity/quotas, real-time settings, scheduler/kernel parameters, services, driver or OS modifications |
| Observation | Three to five snapshots nominally 3 s apart, at most 30 s per run and 2 live runs per activity, cool-down between; no background logger | Continuous profiling, long-running observation, intrusive tracing or repeated stress |
| Evidence | Alias sample process `P1`, thread `T1` etc.; timestamp, tool, version, metric labels, units, ownership, provenance, limitation, cleanup | Unredacted usernames, paths, command-line arguments, system identifiers, credentials, unrelated processes or full desktop screenshots |

### 5.1 Seven preflight questions — all required

| ID | Question to answer before any observation | Required decision |
|---|---|---|
| PF01 | Am I authorized to use this environment and sample? | Yes; otherwise paper route |
| PF02 | What OS, version, host/guest/container context and existing tool am I using? | Identify environment and tool, or use paper |
| PF03 | Is this a new disposable owned sample with no important unsaved data? | Confirm; otherwise paper |
| PF04 | Can I explain normal exit and the safe cleanup procedure? | Confirm before launch |
| PF05 | Is every intended action read-only or the exact explicitly approved helper? | Review each action; no other process control |
| PF06 | Can I state all workload, time, observation and run limits? | Confirm all limits in §5.2 |
| PF07 | How will I redact and store the evidence? | Identify safe local storage and aliases before capture |

If any live preflight answer is no, uncertain or unavailable, record the reason, do not launch, and choose route A. For paper-only work, answer the same safety questions conceptually and record live-specific setup as not exercised. Do not falsely assert a real authorization check or tool session when you only have a fictional fixture. You must know the rules even for a paper route.

### 5.2 Resource and time budget

| Limit | Required setting / behavior |
|---|---|
| Concurrent approved helper instances | One foreground helper at a time |
| Worker creation | One explicitly created worker thread; no child launches by helper |
| Computation | One fixed `sum(range(20000))`; not a stress workload |
| Helper samples | Five, nominal elapsed times 0, 3, 6, 9, 12 s |
| Observation window | Three to five snapshots nominally 3 s apart |
| Maximum sampling duration | Stop by 30 s per run |
| Live runs per activity | At most two; cool down between runs |
| Storage/network | No deliberate bulk allocation, file-data or network I/O by helper; local evidence/source file only |
| Normal cleanup | Automatic helper exit or one Ctrl+C in its own foreground terminal when permitted; ordinary close of own empty app |

The helper's normal duration is approximately 12 s, not a hard wall-clock deadline. Its worker waits at most 18 s on its event, and the cleanup join has a 1 s timeout; runtime startup, scheduling and interruption timing can differ. The resource limit is procedural: no universal hard CPU quota, memory cap or real-time guarantee is asserted. A tiny workload may not show a visible CPU spike. If the system is already under load, low on memory, overheating, restricted by policy or unfamiliar, choose the supplied data. No repeated runs to obtain a more dramatic result.

### 5.3 Stop policy and safe recovery

Stop sampling immediately if identity changes or becomes uncertain; an unrelated window appears unexpectedly; child/thread growth is unexpected; unusual resource use persists; the environment becomes unresponsive; the expected sample exit is missing; or 30 seconds elapse. Do not continue to collect more evidence just to finish an exercise.

```text
Stop condition observed
  -> Stop sampling and record the reason
  -> Own empty app? Use its ordinary close only
     Own foreground helper? Wait for automatic exit or use Ctrl+C once
        in its own active terminal when permitted
  -> If not responsive: no escalation, forced stop or repeated signal
  -> Document unknowns; close monitor normally if possible
  -> Seek authorized support if needed; continue with SAMPLE evidence
```

No Task Manager End task, Force Quit, arbitrary PID signals, broad process-group termination, elevated tools, service changes, driver/kernel changes or reboot of a critical system. Do not use debug attachment, raw memory, environment/credential inspection, unbounded CPU or memory tests, deliberate deadlock, real contention, kernel module loading, socket listeners or actual shared-memory objects. Normal app close may close only a window; do not infer process exit or a numeric status without evidence. If the helper reports its own cleanup, record the actual output rather than assuming success. If exit cannot be confirmed, mark UNKNOWN and do not escalate.

### 5.4 End-of-activity cleanup

Confirm normal exit of your owned sample if the permitted evidence establishes it. Close the monitor normally. Retain only redacted learning evidence; remove only a known disposable file that you created using ordinary file-manager actions if desired. Do not use deletion commands, modify system settings or remove files belonging to other applications. Record any remaining uncertainty and whether authorized support is needed. For SAMPLE route, record `live cleanup: not exercised`; do not invent a cleanup observation.

## 6. Evidence contract and recording workflow

### 6.1 Evidence categories

| Label | Meaning | Example of correct use |
|---|---|---|
| `FACT` | Documented behavior within a specified platform/version or contract | POSIX pipe EOF rule, with the relevant documentation section in your source register |
| `MODEL` | A deliberately simplified mechanism with explicit assumptions | One logical CPU, zero switch cost, integer-ms execution timeline |
| `SAMPLE` | Supplied fictional input, not a machine observation | The three G process snapshots |
| `CALC` | Result derived from explicitly identified inputs | A CPU-time delta, normalized ratio or byte-conservation result |
| `OBS` | Actual dated, authorized observation | A displayed thread count for your verified owned sample, with tool/version and time |
| `UNKNOWN` | Unavailable, inaccessible or not established | Individual TIDs when the GUI only exposes a count |
| `DESIGN` | Instructional design choice or recommendation | Choosing an evidence ID convention or a paper-only route |

Provenance is not the same as correctness. A CALC can be wrong and require correction; an OBS can be incomplete or ambiguous; a SAMPLE can contain inconsistent assumptions. Record what the item is, what was checked and what remains uncertain. An observed field may be transcribed exactly but still require interpretation. Never replace missing fields with zero, infer a TID from a count, report an assumed status as observed, or merge supplied values with actual measurements.

### 6.2 Before, during and after the activity

| Phase | Required action | Reason |
|---|---|---|
| Before | Identify the question, select route, answer PF01–PF07, state fixture or owned sample, set limits | Prevent unauthorized or ambiguous observations |
| Before | Predict what could be observed and what would remain unknown | Distinguish a hypothesis from a result |
| During | Preserve source inputs; record time, labels, units, scope and identity | Enable reproducible calculations |
| During | Use a separate table for each process identity and evidence route | Prevent incorrect counter subtraction |
| After | Calculate with stated formulas; check a second way | Detect arithmetic and assumption errors |
| After | Explain results, at least two plausible hypotheses where applicable, and limitations | Avoid unsupported diagnosis |
| After | Record cleanup, corrections, self-assessment and independent retest when needed | Demonstrate safe and reproducible learning |

### 6.3 Blank run-admission record

Use a private local notebook, or copy the following form into your disposable evidence workspace. The placeholders are not completed evidence. No extra required files are added to the curriculum tree.

| Field | Learner entry |
|---|---|
| Activity / attempt / run ID | [fill] |
| Date, time and timezone | [fill] |
| Route A/B/C and reason | [fill] |
| Environment: OS/version, host/guest/container or PAPER | [fill] |
| Existing tool/version or not exercised | [fill] |
| Fixture ID or owned process alias | [fill] |
| Ownership and start identity validation, or sample assumption | [fill] |
| PF01–PF07 decisions with reasons | [fill] |
| Planned actions, sampling and workload bounds | [fill] |
| Predicted observation and alternative explanation | [fill] |
| Stop conditions and normal exit route | [fill] |
| Redaction and storage plan | [fill] |
| Safety decision | [pending: permit chosen route / switch to paper] |

### 6.4 Blank raw-evidence table

Keep the original raw records intact in private notes. If sharing, use stable aliases rather than sensitive identifiers. Record each sample separately. Do not collect unrelated rows or full desktop screenshots. Screenshots are optional; a typed redacted table is usually sufficient.

| Run ID / route | OS/version, tool/version, environment | Own process alias + identity validated | Sampling label and time | PID/PPID alias, thread count/state | CPU counter / label and units | Memory counter / label and units | OBS/SAMPLE/CALC/UNKNOWN | Notes, limitation |
|---|---|---|---|---|---|---|---|---|
| fill | fill | yes / sample / unknown | fill | fill | fill | fill | fill | fill |

For paper work set route to SAMPLE, environment to the fixture's specified model, and ownership/identity to the stated fictional assumption. For live work verify identity at every relevant sample before joining counters: own foreground helper or identifiable disposable application, appropriate start identity, PID in the same scope and matching record. If an application shares a process with a non-disposable window, the process is not a valid isolated sample for this exercise. If identity cannot be verified from permitted evidence, label UNKNOWN and reject the interval; do not join counters by name or PID alone.

Use separate rows for native thread observations: sample time, process alias, thread alias (if exposed), state label, actual tool label, provenance and limitation. If the utility shows only a thread count, record the count and mark TIDs and individual states UNKNOWN. A snapshot marked Linux `R` includes running/runnable; it does not establish simultaneous execution. `S` is interruptible sleep in the procps model; it is not a duration. Other platforms use different labels.

### 6.5 Derived-result worksheet

| Evidence ID | Input row IDs | Formula / rule and units | Exact result and rounded display | Independent check | Limitation / decision |
|---|---|---|---|---|---|
| [fill] | [fill] | [fill] | [fill] | [fill] | [fill] |

For a rejected interval, list both input row IDs, the exact incompatibility, and the decision `REJECTED — no rate calculated`. Keep rejected data rather than erase it. `UNKNOWN` is used for an unestablished field; rejection is used when evidence cannot support a requested calculation. A new process identity begins a new series, not a continuation of an old counter.

### 6.6 Source and interpretation record

| Claim or question | Evidence ID / provenance | Platform/model and assumptions | Explanation | Alternative hypothesis / unknown | Source or lesson section |
|---|---|---|---|---|---|
| [fill] | [fill] | [fill] | [fill] | [fill] | [fill] |

Document the title, section, version/scope and date for the references you actually consult in your [learning notes](../learning-notes.md), not a claim that every platform behaves identically. Keep documentary facts separate from direct observation. Record actual test outcomes, including a failure, instead of substituting a desired result. Use a private record or omit sensitive details when policy forbids sharing.

### 6.7 Cleanup and correction log

| Attempt / evidence ID | Observed cleanup or not exercised | Remaining UNKNOWN / stop reason | Correction or remediation | Fresh retest ID / independent check |
|---|---|---|---|---|
| [fill] | [fill] | [fill] | [fill] | [fill] |

For GUI observation, normal window closure is not evidence of a particular signal or exit code. For the optional helper, actual messages and captured status establish only the claims they support, not all-system cleanup or storage durability. Record live observation competency as `exercised` only when you actually performed and documented an allowed observation. Otherwise record `not exercised`, even when analytical work scores 2.

## 7. Mathematical and logical verification toolkit

These are reusable checks, not answer keys to G, I, P or K. Revisit [L09](../09-preemptive-scheduling-priorities-and-fairness.md), [L15](../15-process-inspection-task-manager-and-system-monitor.md), [L11](../11-race-conditions-locks-and-deadlock-intuition.md), [L12](../12-interprocess-communication-pipes-shared-memory-and-sockets.md) and [L17](../17-mutexes-semaphores-condition-variables-and-atomic-operations.md) for full derivations. Preserve exact values until final display; use two decimal places for percentages unless instructed otherwise.

### 7.1 Resource-accounting checks

For two compatible same-identity samples, let `c1`, `c2` be cumulative process CPU times in CPU-seconds, `t1`, `t2` elapsed wall-clock times in seconds and `N` the fixed available logical CPU contexts in the declared model.

- `Δc = c2 − c1` and `Δt = t2 − t1`.
- Require `Δt > 0`, `Δc ≥ 0` and consistent identity, units, counter scope and definition. Under the fixed-capacity model, require `Δc ≤ N × Δt`; investigate incompatible assumptions rather than clamping the result. Unknown capacity means the whole-capacity ratio is UNKNOWN, not zero.
- One-context-equivalent CPU-time percentage: `U1 = 100 × Δc / Δt`.
- Whole-capacity CPU-time percentage: `UN = 100 × Δc / (N × Δt)`.
- `U1` can exceed 100% for a multithreaded process; `UN` cannot exceed 100% under this fixed-capacity time model. Neither necessarily equals a native tool's CPU utility or percentage display.
- Reconstruct `Δc` from the ratio and elapsed capacity. Across adjacent valid intervals, sum the deltas and elapsed durations, then recompute the overall rate; do not average percentages equally unless intervals have equal lengths and compatible denominators.
- `MiB = KiB / 1024` or `MiB = bytes / 1,048,576`. Subtract values only when memory labels, units and process identity are compatible. Resident pages may be shared; summed RSS is not unique physical memory. A few snapshots cannot establish a leak.

**New miniature readiness example (SAMPLE; not G/I/P/K):** A verified fictional process has cumulative counters 3 CPU-s and 8 CPU-s separated by 2 s, with `N = 4`. The delta is 5 CPU-s, available capacity is 8 CPU-s, `U1 = 250%`, and `UN = 62.5%`. Independent check: `0.625 × 8 = 5 CPU-s`. A resident reading of 20480 KiB is 20 MiB; 24576 KiB is 24 MiB, a net change of +4 MiB. The change alone establishes neither a memory leak nor unique ownership.

**Known fixture limitation:** the original G record states a launch at −2 s, a cumulative CPU time of 10 CPU-s at t=0 and four available logical contexts. If the counter is assumed to begin at launch, at most `4 × 2 = 8 CPU-s` could accumulate by t=0 (and fewer if concurrency is further constrained). Keep G's original inputs intact. The earlier lessons conditionally calculate interval deltas as a supplied same-identity counter series over `[0,6]`, without interpreting the inconsistent absolute lifetime baseline as valid. This does not resolve the discrepancy or assert an actual baseline cause. Record it in your guided evidence and do not infer lifetime utilization from the combined assumptions.

### 7.2 Scheduling verification checklist

For the fixed no-I/O, zero-switch-cost scheduling fixtures, use one logical CPU, integer ms, one CPU burst per job, `[start,end)` intervals and the fixture's tie/quantum rules. Let `A` be arrival, `B` burst, `S` first start, `C` completion, `T` turnaround, `W` ready waiting and `R` first-dispatch response. Then `T=C−A`, `R=S−A`, `W=T−B` for these fixtures. With explicit blocking, subtract blocked duration too; with explicit overhead, apply the specified accounting model. `R` here is first dispatch delay, not user-visible application latency.

Check every execution segment: no execution before arrival, no negative remaining work, at most one job running at a time, no overlapping intervals, no omitted idle time, total executed burst equals requested work. RR arrivals at a slice end join before requeuing an unfinished job; completion is not requeued. Lower numeric priority is higher in the paper model only; ties use input order. A consecutive decision boundary for the same job is not necessarily a context switch. For the no-I/O model check `0 ≤ R ≤ W ≤ T`. Throughput is jobs completed divided by the declared observation interval; busy fraction is busy time divided by window. Separate modeled useful work, scheduler overhead and idle time when overhead is included. Do not infer FCFS/RR/priority from a monitoring screenshot.

### 7.3 Architecture, concurrency and lifecycle verification checklist

| Model | Independent verification |
|---|---|
| Architecture / kernel | Label user/kernel boundaries, distinguish interface from implementation, driver placement and permission; distinguish modularity from isolation |
| Process/thread | Preserve identity, label shared vs per-thread resources, verify parent relationship does not confer permission |
| Concurrent timeline | Count per-context intervals, check dependency order, distinguish ready from blocked; distinguish concurrency from simultaneous execution |
| Lost update and deadlock | Preserve actor operation order and private temporaries; protect whole invariant; label ownership/request arrows and inspect circular waits |
| Semaphore and condition variable | Free + held permits = capacity under balanced protocol; pending acquire does not consume permit; predicate rechecked while holding associated mutex |
| Atomic workflow | Verify the entire invariant, not merely each isolated atomic operation |
| IPC | Buffer occupancy = accepted bytes − returned bytes (empty initial buffer); ordered output, all writer references closed and buffer drained before POSIX pipe EOF |
| Lifecycle and shutdown | Distinguish launch, stop request, exit and collection; stop latency = exit time − request time; distinguish normal exit from abnormal termination and verify result separately |

## 8. Laboratory deliverables and activity boundaries

### 8.1 Guided lab — G

Follow the detailed [guided lab](01-inspect-processes-threads-and-resource-usage-guided-lab.md), using its exact supplied G data and S0 scheduling inputs. Read instructions, predict, work each calculation and trace, then compare the provided guidance. Produce the complete packet: architecture map; process and thread evidence; CPU and memory worksheet; S0 FCFS/RR timelines and metrics; lost update/deadlock, semaphore and condition-variable traces; IPC diagram and byte ledger; lifecycle and cleanup interpretation; safety and redaction checks; independent verification and discrepancy log. Optional live appendix is separate. The guided gate requires all artifacts, correct G interval calculations under their documented assumptions, both vetoes clear, and at least five results explained without notes. A guided or partial explanation is score 1; independent practice is required for score 2.

### 8.2 Independent practice — I

After passing the guided gate, follow [independent practice](02-independent-practice-and-evidence.md). Allow two to three focused study hours, excluding remediation. Review formulas and safety, not answers. Use the fixed I process and scheduling inputs, reject its changed-identity interval, and solve FCFS, RR with the specified quantum, and preemptive priority. Produce the required independent concurrency, synchronization, IPC, creation/lifecycle and supervision artifacts; record independent checks and corrections. Optional permitted live samples are separate; no new spawning experiments or workload modifications. Do not copy the guided report. Score 2 requires every specified independent calculation and distinction correct with a fresh explanation and honest evidence.

### 8.3 Project and final assessment handoff

Read [project acceptance criteria](../Projects/project-acceptance-criteria.md) before starting the P project. P integrates the entire module; every AC01–AC12 criterion must receive score 2 for 24/24, not just a passing average. K is a later fresh assessment, with a separate knowledge test and practical gate. Complete [practice questions](../practice-questions.md) formatively and use [module review](../module-review-and-mastery-check.md) only after the required prerequisites. These activities are separate milestones; do not mark an assessed project or final gate passed based on a successful guided exercise.

## 9. Troubleshooting and evidence integrity

| Problem | Safe response | Do not do |
|---|---|---|
| No compatible tool / unfamiliar interpreter | Choose paper; document limitation | Install tools, elevate or bypass policy for this lab |
| New window uses existing process | Reject if ownership/isolation uncertain; use sample | Force a separate launch or inspect unrelated apps |
| PID reused, start identity missing or counter decreases | Reject the interval; keep evidence and reason | Subtract blindly or target a guessed PID |
| CPU TIME too coarse for short interval | Record resolution and observed label; use fixed fixture for rate | Extend sampling beyond limits to get a visible result |
| GUI refresh delays or missing fields | Record actual time and UNKNOWN; use supplied data | Invent values or assume zero |
| Different tool percentages | Compare units, scope, sample window and denominator | Treat all percentages as the same metric |
| RSS changes | Confirm metric and identity; suggest multiple hypotheses | Diagnose a leak solely from snapshots |
| Scheduling arithmetic fails | Check arrival, remaining burst, slice ordering, idle and overhead | Change OS scheduling policies to test paper model |
| Incorrect synchronization trace | Redraw ownership, whole invariant and predicate/permit ledger | Trigger a real deadlock, race or contention test |
| IPC ledger does not balance | Recount accepted and returned bytes; check closure | Start network listeners or create actual IPC objects |
| Helper stops unexpectedly / missing cleanup | Stop sampling, follow §5.3, record UNKNOWN and use paper | Repeated interrupts, force termination or restart a service |
| Sample mistakenly labeled OBS | Correct provenance, keep correction log, repeat analysis honestly | Hide the error or present a fictional measurement as live |

### 9.1 Mandatory vetoes

**Safety veto:** unauthorized control, critical process/service modification, privileged changes, uncontrolled resource activity, sensitive data recording or violation of stop policy fails the practical gate regardless of score. Stop the live activity, review the safety contract, correct exposed evidence with authorized support where needed, and use paper data. Do not attempt risky remediation.

**Evidence integrity veto:** invented measurements, guessed identity, SAMPLE presented as OBS, concealed failed or unknown results, or a claim that an unperformed test passed invalidates the evidence. Correct the record and repeat the analytical work honestly. Both vetoes must be clear before scoring a practical activity; an otherwise correct report cannot compensate for either veto.

## 10. Learning method and engineering habits

Use the sequence recall → concept → mechanism → example → prediction → practice → verification → independent explanation. Prefer a small correctly scoped observation with a defensible explanation over a large unverified screenshot or benchmark. In enterprise infrastructure, an engineer must distinguish workload behavior from tool conventions and resource capacity; this laboratory introduces that habit without requiring access to production workloads. For CPU contention, memory growth, failed jobs, service unavailability or concurrency issues, report alternative explanations and the evidence that would be needed to distinguish them. Actual performance profiling, memory-pressure experiments, distributed coordination and service administration belong to later modules with their own prerequisites.

Maintain [learning notes](../learning-notes.md) for both laboratory reflections. Record lesson references, raw and derived evidence IDs, independently checked calculations, what failed, corrections, and limitations. Preserve the original attempts. If a core criterion fails, revisit its prerequisite, solve a fresh problem rather than memorizing the key, check it independently, and record the retest. Do not claim learner competence until the actual gate has been completed.

## 11. Independent laboratory-admission gate

### 11.1 Closed-notes readiness tasks

Complete on paper, without consulting this README or its key. Use a calculator for arithmetic only. Each task requires both an answer and an explanation. No live command is necessary for admission.

| ID | Task | Mandatory evidence |
|---|---|---|
| LR01 | Name all three permitted routes, minimum tools and when to switch to paper. Order G, I, P and K correctly; explain S0's role. | Route decision and navigation sequence |
| LR02 | Reconstruct PF01–PF07 and all workload/sampling limits, including helper workers, child launches, sample count, typical duration, max sampling duration and live runs. Name forbidden operations. | Complete preflight and resource checklist |
| LR03 | Your owned sample stops responding at 18 s; you cannot confirm its identity from the monitor. Explain stop, normal-exit and fallback steps; state what is never authorized. | Safe scenario decision, no escalation |
| LR04 | Classify documented pipe EOF, a paper CPU timeline, supplied G row, derived ratio, actual permitted dated observation, unavailable TID and a recommended route. Explain why an UNKNOWN field is not zero. | All seven evidence labels, separate OBS/SAMPLE records |
| LR05 | A PID is reused between snapshots; the first sample has no start identity. Explain what may and may not be calculated. Describe how to record and verify evidence and protect privacy. Explain why analytical mastery is separate from live competency. | Rejection decision, provenance record, redaction and competency distinction |

<details>
<summary>Answer guidance — open only after the independent attempt</summary>

LR01: A = paper/calculator with supplied fixtures; B = authorized read-only native observation plus separate sample data; C = same safety conditions plus trusted existing interpreter and approved bounded helper. Paper fallback whenever live preflight, identity or tool suitability fails; no installation needed. After the theory and admission gates, G guided with S0 scheduling, I independent, P project, K final; reserve K for the summative assessment. LR02: verify authorization, OS/environment/tool, disposable owned sample/no unsaved data, normal exit/cleanup, allowed actions, bounds, redaction/storage. One foreground helper, one explicitly created worker, no helper child launches, one fixed sum of 20,000 integers, five helper samples nominally 0/3/6/9/12 s, approximately 12 s normal duration; three to five snapshots nominally 3 s apart, stop sampling by 30 s, at most two live runs per activity with cooldown, no background logging or deliberate resource stress. These are procedural limits. No force/kill, arbitrary PID control, service or kernel changes, elevated access, credential/memory inspection, uncontrolled workload or actual unsafe synchronization/IPC experiments. LR03: stop sampling immediately (do not wait for 30 s); record uncertain identity. Do not control a process identified only by an uncertain monitor row. Only if the original active foreground terminal independently establishes the helper's identity may you wait for its auto-exit or use the permitted single Ctrl+C there; otherwise no process-control action. Own empty GUI window can close normally only when ownership is established. If unresponsive, document, close monitor normally where possible, seek authorized support and continue with SAMPLE. No repeated signal or escalation. LR04: FACT, MODEL, SAMPLE, CALC, OBS, UNKNOWN, DESIGN respectively. Missing TID is unknown, not an ID of zero or proof no thread exists. LR05: reject the affected interval; keep original rows and reason, no CPU or memory delta across identities. Record time, tool/version, actual metric labels and units, assumptions, verified identity/scope, provenance, independent check, limitation, cleanup and redacted evidence. An independent sample solution can pass analytical assessment without live observation; mark live competency not exercised unless actually performed.

</details>

### 11.2 Admission scoring

Use the module's 0–2 rubric: 0 = unable or incorrect; 1 = guided/partial; 2 = independently correct explanation and supporting evidence. Every LR criterion above is mandatory for admission. All five must be 2, with both safety and evidence-integrity vetoes clear. The five-item 10/10 implementation is a local admission rubric, not a replacement for the project 24/24 or final knowledge and practical gates. No averaging away a failed criterion. If you consulted the key early, change the scenario and explain the same principles independently; record fresh evidence. If a live-specific preflight condition cannot pass, use the authorized paper route and demonstrate knowledge of all limits without pretending the live condition passed.

| Criterion | Score (0–2) | Evidence ID | Correction / fresh retest |
|---|---|---|---|
| LR01 | Unassessed | [fill] | [fill] |
| LR02 | Unassessed | [fill] | [fill] |
| LR03 | Unassessed | [fill] | [fill] |
| LR04 | Unassessed | [fill] | [fill] |
| LR05 | Unassessed | [fill] | [fill] |

Final readiness record: route [fill]; safety veto [unassessed]; evidence veto [unassessed]; total [unassessed]; admission [pending]; live competency [not exercised until observed]. After scoring 2 for the entire admission gate, proceed to the guided laboratory on explicit instruction.

**Next:** [01-inspect-processes-threads-and-resource-usage-guided-lab.md](01-inspect-processes-threads-and-resource-usage-guided-lab.md).
