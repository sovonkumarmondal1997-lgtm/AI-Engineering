# Projects — Operating Systems and Process Management

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/` (Stage 0)  
**Category:** `C03-Operating Systems, Runtimes and Virtualization/`  
**Module:** `08-Operating-Systems-and-Process-Management/`  
**File:** `Projects/README.md`  
**Version:** 1.0 — instructional-design baseline  
**Purpose:** Navigation, admission, execution, evidence and acceptance contract for the assessed project.  
**Outcome:** O10, integrating O01–O09. **Learner status:** Unassessed.

## 1. Purpose and engineering context

The project is a small, reproducible process investigation titled **Inspect processes, threads and resource usage**. A fictional manager delegates work to an isolated worker; the resource counters change over time; a process identifier is eventually reused. Your responsibility is to reconstruct the architecture, validate the observations, calculate compatible metrics, reason about alternative scheduling and synchronization designs, and produce an engineering report that another learner could independently audit.

An engineer investigating an inference worker, a data-processing service or an agent execution system often sees a CPU percentage, a memory reading, a process list and a termination status. Those values are not a complete explanation of system behavior. You must establish identity, units, time boundaries, resource sharing, assumptions, and evidence quality before making a claim. Then separate a demonstrated fact from a plausible hypothesis and from an unknown quantity.

This project is not a system monitoring product, a kernel implementation, a scheduler modification, a performance benchmark, a production AI deployment or a concurrent programming exercise. No new code is required. The project assesses the ability to reason independently about operating systems at the module's introductory depth. Paper, a calculator and a plain Markdown report are sufficient. The optional live appendix is not the project itself.

### 1.1 Learning objectives

After completing the project, you should be able to:

1. Draw protected manager and worker address spaces and the relationship between application code, threads, system calls, kernel services and hardware.
2. Distinguish program images, process instances, PIDs, PPIDs, TIDs, lifecycle events, instantaneous states and per-thread execution resources.
3. Validate compatible sample intervals and calculate CPU time, fixed-capacity ratios and memory changes without confusing process-level and system-level metrics.
4. Reconstruct FCFS, Round Robin and both priority scheduling policies; calculate their per-job metrics and quantify the specified overhead variant.
5. Explain concurrency versus parallelism, dependency constraints, lost updates, critical sections, deadlock, and the purpose of each synchronization primitive.
6. Select IPC mechanisms and verify bounded-buffer conservation, closure semantics, application framing and synchronization.
7. Explain creation, image replacement, termination, status collection, service supervision and graceful cleanup without unauthorized control.
8. Compare operating system families and kernel organizations without treating an educational diagram as an exact implementation.
9. Deliver a verified, redacted, reproducible evidence packet and independently satisfy AC01–AC12.

Reading this README does not demonstrate any of these competencies. Its own admission gate establishes that you know how to undertake the project.

## 2. Navigation and dependency order

The three files have different responsibilities. Read them in learning order, even if your file manager sorts their names alphabetically.

```text
08-Operating-Systems-and-Process-Management/
├── Labs/
│   ├── README.md
│   ├── 01-inspect-processes-threads-and-resource-usage-guided-lab.md
│   └── 02-independent-practice-and-evidence.md
├── Projects/
│   ├── README.md                         ← you are here
│   ├── 01-inspect-processes-threads-and-resource-usage.md
│   └── project-acceptance-criteria.md
├── README.md
├── learning-notes.md
├── practice-questions.md
└── module-review-and-mastery-check.md
```

| Order | File | Purpose | Required result |
|---:|---|---|---|
| 1 | `Projects/README.md` (this file) | Navigation, scope, safety, route, evidence and readiness | Independent admission score 2 |
| 2 | [project-acceptance-criteria.md](project-acceptance-criteria.md) | Formal acceptance contract and remediation tests | Know all AC01–AC12, score meanings and two vetoes before work |
| 3 | [01-inspect-processes-threads-and-resource-usage.md](01-inspect-processes-threads-and-resource-usage.md) | Complete project brief, fixed P inputs, implementation steps and reference answers | Own evidence packet; 24/24 and both vetoes pass |

Relative links preserve the intended project tree. If a scheduled file is not yet present, stop at the appropriate dependency; do not substitute this navigation file for the assessment contract or full brief. No additional mandatory curriculum files are created by this README.

Complete the formative [practice questions](../practice-questions.md) alongside theoretical study and revisit weak topics as needed. After project acceptance, the separate [module review](../module-review-and-mastery-check.md) tests knowledge and fresh practical application. Do not inspect the final K practical fixture or its answers before readiness. A project acceptance score is not a final module completion score.

## 3. Entry requirements and scope boundaries

### 3.1 Admission prerequisites

| Prerequisite | Evidence you must have | If incomplete |
|---|---|---|
| Stage 0 and Modules 01–07 foundations | CPU execution, registers, memory hierarchy, addressability, storage and hardware I/O concepts at required depth | Revisit the relevant prerequisite; do not add kernel implementation depth |
| L01–L18 | All core theoretical mastery rows at 2; required corrections complete | Retest with fresh inputs |
| [Laboratory README](../Labs/README.md) | Readiness gate, route and safety rules understood | Repeat admission |
| [Guided laboratory](../Labs/01-inspect-processes-threads-and-resource-usage-guided-lab.md) | Guided gate passed with verified evidence | Complete missing activities |
| [Independent laboratory](../Labs/02-independent-practice-and-evidence.md) | Independent gate passed with honest provenance | Redo failed tasks independently |
| Safety and integrity | Both vetoes cleared for prior practical work; preflight repeated for new live run | Stop unsafe work; correct records; choose paper route if required |
| [Learning notes](../learning-notes.md) | Current topic notes and practical reflections | Complete missing records, do not invent prior observations |

The project is a fresh assessment. Do not simply submit the G or I laboratory worksheets as P. Those earlier cases establish your preparation; they do not replace the assessed work.

### 3.2 Competency map and lesson lookup

| Project area | Relevant lessons | Required evidence at project depth |
|---|---|---|
| OS and protection | L01–04 | OS/kernel/hardware map, syscall branches and three-family comparison |
| Process and thread identity | L05–08, L15–16 | Separate process tables, per-thread resources, lifecycle and identity rejection |
| Scheduling | L08–09 | Four schedules, per-job metrics, overhead variant and conservation checks |
| Concurrency and parallelism | L10 | One/two-context timelines and dependency caveat |
| Shared-state correctness | L11, L17 | Lost update, full critical section, wait cycle, permit ledger and predicate recheck |
| IPC | L12 | Socket/shared-memory/pipe diagrams, byte ledger, EOF reasoning |
| Shutdown and supervision | L06, L13–14, L16 | Exit and wait semantics, timeline and no-control decision |
| Resource accounting | [L15](../15-process-inspection-task-manager-and-system-monitor.md) | Compatible CPU ratios, RSS values and rejected interval |
| Kernel architecture | L18 | Monolithic/modular and microkernel comparison with trade-offs |
| Integrated engineering evidence | O10 | Scope, assumptions, calculations, checks, limitations, cleanup and self-score |

**Mastery (M):** all assessed distinctions, diagrams and calculations. **Intuition (I):** implementation and platform differences, locality, asynchronous operations, runtime restrictions and supervisor policy. **Deferred (D):** scheduler internals, page tables, production telemetry, service configuration, actual IPC programming, real contention and kernel development. Use the topic lessons to remediate; do not extend the project into deferred implementation.

## 4. Environment, routes and required tools

### 4.1 Tools

| Resource | Required? | Reason |
|---|---|---|
| Paper or text editor, calculator | Yes | Timelines, resource formulas, trace ledgers and report |
| Local disposable workspace | Yes, or paper equivalent | Keep learner evidence separate from the instructional source tree |
| Spreadsheet or drawing tool already available | Optional | Organize tables/diagrams; all calculations must remain explainable |
| Existing authorized desktop or VM | Optional | Live appendix only |
| Native process monitor | Optional | Read-only selected sample observations |
| Trusted, already installed Python interpreter | Optional | Only the reviewed helper route; no installation needed |
| Elevated access, external network, cloud/GPU, extra accounts | No | Neither required nor authorized as project dependencies |

Use the same route names as the labs. All routes must complete P. A live run cannot replace P or its independent calculations.

| Route | Choose when | Evidence |
|---|---|---|
| A — Paper/calculator | Preferred, or live prerequisites missing/uncertain | Required P `SAMPLE` inputs, `MODEL` diagrams and `CALC` results; live status not exercised |
| B — Native GUI read-only + P | Existing authorized monitor, new disposable owned sample, known normal close | All P evidence plus separate `OBS` appendix for selected sample only |
| C — Bounded foreground helper + P | All applicable B conditions and known trusted interpreter and approved procedure | All P evidence plus separate helper/monitor `OBS`; no native programming added |

For route B, an empty new app window may reuse an existing process. Do not assume it has its own process; choose A if identity or ownership is uncertain. For route C use the exact prewritten helper and approved selected-process recipes in the [guided lab](../Labs/01-inspect-processes-threads-and-resource-usage-guided-lab.md), without editing parameters. Select one native tool, not all operating systems. A GUI may show aggregate thread counts rather than native TIDs. Do not equate a runtime thread count with an OS thread count.

| Environment | Preferred existing observation tool | Interpret cautiously |
|---|---|---|
| Windows 10/11 family | Task Manager; approved selected-process PowerShell query if already understood | CPU time, working-set labels, PID, threads and start identity if accessible; no End task |
| Linux distribution | System Monitor/KDE System Monitor or approved selected-process procps-ng `ps` query | RSS KiB under procps conventions, cumulative CPU time and state labels; implementation varies |
| macOS | Activity Monitor | Actual CPU-time, memory and process labels; do not equate every field with Linux RSS; no Stop/Force Quit |
| Other/restricted or uncertain | P fixture | Do not install, elevate, trace or bypass restrictions |

Record OS version, native/guest/container context, actual tool version if available and field labels. An available logical-CPU count in a monitor may not represent the capacity assigned to a workload. Use the fixed capacity of P for P calculations. If a native field is absent, inaccessible or incompatible, mark `UNKNOWN` and perform the relevant analysis with P only. No invasive substitute is allowed.

## 5. Mandatory safety and preflight

Read the Stage 0 safe-lab guidance and Module 06 data protection rules before any practical observation. The [laboratory safety contract](../Labs/README.md) governs this project without exception.

| Boundary | Permitted / required | Prohibited |
|---|---|---|
| Scope | A new disposable, learner-owned sample app/helper or supplied synthetic data | Other users' workloads; important personal apps, unsaved work, production or security software |
| Inspection | Read-only selected rows; no modification; GUI preferred | Full command-line arguments, environments, credential inspection, raw memory, debug attachment, privileged tracing |
| Process control | Normal close of own empty app; optional helper automatic exit or Ctrl+C in its own foreground terminal | End task, force quit, arbitrary PID signals, group termination, service stop/restart, changes to startup |
| Workload | One foreground helper at a time, one explicitly created worker thread, five samples, one small fixed computation, normal ~12 s duration; no child launches by helper | Fork loops, recursive spawning, unbounded CPU loops, memory pressure/exhaustion, persistent deadlocks/races, real contention stress |
| Resources | No deliberate bulk allocations or file/network I/O by helper; fixed tiny calculation, interpreter and monitor baseline overhead variable | Tuning priorities/affinity/quotas, real-time settings, scheduler/kernel parameters, services, driver or OS modifications |
| Observation | Three to five snapshots nominally 3 s apart, at most 30 s per run and 2 live runs per activity, cool-down between; no background logger | Continuous profiling, long-running observation, intrusive tracing or repeated stress |
| Evidence | Alias sample process `P1`, thread `T1` etc.; timestamp, tool, version, metric labels, units, ownership, provenance, limitation, cleanup | Unredacted usernames, paths, command-line arguments, system identifiers, credentials, unrelated processes or full desktop screenshots |

### 5.1 Seven preflight questions

| ID | Question | Required live-route decision | Your evidence |
|---|---|---|---|
| PF01 | Am I authorized to use this environment and sample? | Yes; establish ownership | Fill |
| PF02 | Can I identify the OS/guest/container and existing tool? | Yes; record version/context | Fill |
| PF03 | Does my disposable sample contain no important unsaved data? | Yes | Fill |
| PF04 | Do I know the normal exit and cleanup route? | Yes; no force option | Fill |
| PF05 | Is each operation read-only or the exact approved helper? | Yes; review before execution | Fill |
| PF06 | Do I understand workload, sampling, time and run limits? | Yes | Fill |
| PF07 | Have I planned evidence redaction and safe local storage? | Yes | Fill |

For A, answer safety questions conceptually and record live-specific fields as not exercised. For B/C, every applicable preflight condition must pass before launch. If any fails or is uncertain, record why and select A. Even an authorized account does not permit control of unrelated processes. PID, PPID, process name and service label are not permission grants.

### 5.2 Resource budget for optional live appendix

| Limit | Contract |
|---|---|
| Active sample helper | One foreground instance at a time |
| Explicit worker creation | One worker thread, zero child processes |
| Fixed computation | One sum of integers from 0 through 19,999 |
| Helper output | Five samples, approximately at 0, 3, 6, 9, 12 s |
| Sampling | Three to five snapshots, nominal 3 s intervals |
| Fresh project run | One bounded run; at most two total including permitted optional interruption; cool-down between |
| Sampling duration | Stop by 30 s per run |
| Additional stress or tracing | None |
| Cleanup | Own empty app ordinary close, or helper auto-exit / permitted one Ctrl+C in its own foreground terminal |

These are procedural learning limits, not hard OS-enforced resource caps or guaranteed wall-clock deadlines. The helper's worker wait and cleanup join are bounded, but runtime startup, scheduling and platform behavior may vary. A small workload may not produce a visible change in CPU usage. Do not retry to force a larger number. If the machine is under load, memory pressure, overheating, policy restrictions or uncertainty, use A.

### 5.3 Stop and recovery contract

Stop sampling when any identity is changed or uncertain, a window or child/thread count changes unexpectedly, sustained unusual resource usage occurs, the environment becomes unresponsive, the sample fails to exit as expected, or 30 seconds elapse. Document the reason immediately. For an owned empty GUI sample use ordinary close; for the exact approved helper wait for auto-exit or use Ctrl+C once in its own foreground terminal when permitted. If it remains unresponsive, do not escalate: no repeated signals, forced termination, administrator access, service actions or reboot of a critical system. Close the monitor normally if possible, seek authorized support and continue with P. Mark cleanup/exit UNKNOWN if unconfirmed.

Do not run real race or deadlock tests, native fork/exec experiments, shared-memory object creation, socket listeners, live manager/worker orchestration, service restart tests, priority/affinity changes, kernel module loading or fault injection. All such project scenarios are paper models. Keep private information out of evidence; do not record unrelated processes, credentials, command arguments, raw memory, environment variables or full desktop screenshots. Retain only necessary redacted observations in the disposable workspace. Normal window disappearance is not a verified process exit or numeric status. Do not delete any file unless it is your own identified disposable copy and ordinary file-manager cleanup is appropriate.

## 6. Project workflow and milestone plan

Expected effort: **4–6 focused hours plus corrections**, not an assessment criterion or runtime estimate for the helper. The allocation below is an optional planning guide; take longer when needed. The actual project brief contains the fixed inputs and full instructions.

```text
Theory + guided G + independent I gates passed
                    |
                    v
Read this README and the AC01–AC12 contract
                    |
                    v
Choose route + preflight + preserve P inputs
                    |
        +-----------+-------------+
        |                         |
        v                         v
Required P analysis       Optional B/C live appendix
        |                  (separate OBS; never P)
        +-----------+-------------+
                    v
Independent checks -> reference comparison
                    |
                    v
Report + evidence + cleanup + self-score
                    |
                    v
Every AC = 2 AND both vetoes pass?
    no -> remediate with fresh values -> recheck
    yes -> separate final module assessment (K)
```

| Milestone | Activity | Suggested focused time | Exit artifact |
|---|---|---:|---|
| 1 | Admission, scope, route and original P preservation | 20–30 min | Safety and environment record |
| 2 | Architecture, process/thread/lifecycle and resource analysis | 60–90 min | Diagrams and compatible interval ledgers |
| 3 | Scheduling, overhead, parallelism and shared-state models | 70–100 min | Timelines, metric tables and invariants |
| 4 | IPC, creation/status, shutdown, supervision and kernel comparison | 40–65 min | Technical diagrams and protocol traces |
| 5 | Findings, independent audit, reference comparison and self-assessment | 50–75 min | Verified report and AC record |
| **Total** | **Excludes remediation** | **240–360 min** | Complete evidence packet |

### 6.1 Execution contract (read before opening the project brief)

The P case is supplied synthetic data about manager M, worker W and a replacement identity X. It uses a declared Linux-like model with eight fixed available logical CPU contexts for resource ratios. The scheduling P case is a **different** model, with one logical CPU, specified arrivals/bursts/priorities, RR quantum 2 ms, and stated tie/overhead assumptions. Do not merge these two models. The replacement row is a deliberate identity challenge, not permission to inspect a real PID. The manager has no supplied observation at the final replacement timestamp; do not extrapolate one.

1. **Scope and setup:** identify the evidence route, planned interval and boundaries; preserve P raw inputs unaltered. If a live appendix is planned, follow the approved observation path with a fresh disposable sample, not the fictional manager and worker. Record actual outputs and context separately. Do not reuse a prior lab observation as a new project run.
2. **Architecture:** draw separate protected manager and worker spaces with thread cards, shared process resources and logically per-thread stack/register/TLS state; add the supplied thread snapshot separately. Show OS interface, scheduler, I/O and hardware. Distinguish control arrows from data arrows. Include the cache/device branch, a five-sentence Windows/Linux/macOS comparison and two kernel service-placement diagrams.
3. **Resource investigation:** build M and W tables and lifecycle ledger; validate the same identity at both ends before calculating. Reject the worker interval that spans PID reuse. Compute both CPU ratios per valid interval and complete common window; combined M+W ratio applies only to those processes and the modeled capacity. Convert all seven RSS rows, preserve replacement separately and explain shared-page ambiguity. Form alternative hypotheses and limitations, not a diagnosis.
4. **Scheduling:** independently construct FCFS, RR, non-preemptive priority and preemptive priority traces from P scheduling input, including idle. Compute first start, completion, turnaround, ready wait, response, means, throughput and busy fraction. Apply the stated 0.1 ms inter-job switch cost to FCFS as a separate variant; preserve the original order and overhead assumptions. Explain a policy trade-off for a long and short job and why the native scheduler is not inferred from these traces.
5. **Concurrency and coordination:** show independent and dependent work on one/two contexts; reconstruct the counter race and full critical section, two-lock cycle and ordered acquisition; distinguish deadlock, starvation and livelock. Select mutex, counting semaphore, condition variable and atomic operation for their appropriate invariants. Show free/held permits and a predicate recheck; explain why separate atomic inventory checks and decrements can fail.
6. **Communication and lifecycle:** show local socket request/response and application framing, compare shared memory and synchronization, and trace the separate fictional bounded pipe with closure and EOF. Explain Unix fork/exec/wait versus spawn/CreateProcess, resource inheritance and status decoding; separate normal exit from verified result and durability. Distinguish service, manager, job and PID. No actual IPC or process-control experiment.
7. **Engineering findings:** write a short report with facts and provenance, calculations, alternatives, limitations and one future diagnostic question for Module 17 (not executed now). Compare CPU-time ratio and throughput as different quantities. Avoid unsupported claims about latency, correctness, memory leaks, deadlock, readiness or recovery. Note optional live mismatches honestly; do not modify the environment to match P.
8. **Audit and self-grade:** verify all inputs, diagrams, timelines, calculations, ledgers and evidence first; then consult the reference key. Log discrepancies and independently retest with fresh inputs after corrections. Submit only verified or explicitly unknown results. Score AC01–AC12 using the formal contract; both vetoes must pass. Do not advance based on time spent or confident wording.

### 6.2 Source-model discrepancies to carry forward

The original roadmap includes two different numerical descriptions of the P parallelism exercise: implementation step 5 mentions a 4 ms one-context and 2 ms two-context example, whereas the P reference calculations give a 6 ms one-context and 4 ms two-context case. These can be valid **different** educational workloads, but are not interchangeable answers for an unchanged workload. The roadmap is preserved. The project brief must state the task durations and assumptions explicitly, distinguish the two models if both are retained, and assess each against its own inputs. Do not select an answer merely because it appears in a reference key. No parallelism score may rely on an ambiguous input.

The earlier G lab also contains a cumulative CPU counter that exceeds the implied capacity since its stated launch. This is a documented G-source inconsistency, not an observed machine failure or a reason to alter P. The guided lab restricts its interval calculations conditionally. Carry forward the reasoning habit—verify both interval and lifetime assumptions where available—rather than substituting corrected-looking numbers or treating the inconsistent G counter as an actual observation.

## 7. Mathematical and logical verification toolkit

These reminders help prepare for the assessed work; they are not the P answer register. Revisit L08–L12, L15 and L17 if you cannot explain them.

### 7.1 Resource and scheduling calculation contract

| Quantity | Definition and condition |
|---|---|
| Elapsed interval | `Δt = t_end − t_start`, positive, same time basis |
| Process CPU-time delta | `Δc = c_end − c_start`, compatible counters and same process identity |
| One-context equivalent | `U1 = 100 × Δc / Δt` percent; may exceed 100% |
| Fixed-capacity ratio | `UN = 100 × Δc / (N × Δt)` percent, N fixed available contexts and compatible accounting |
| Capacity check | `0 ≤ Δc ≤ N × Δt` in exact ideal model; real measurement limitations must be stated |
| Memory conversion | `MiB = KiB / 1024`; if bytes, divide by 1,048,576; preserve label |
| Net memory change | `final − initial`, same identity and metric |
| Turnaround | `T = C − A` |
| Response | `R = S − A`, first dispatch delay, not application response |
| Ready wait | `W = T − B` in specified one-burst, no-blocking model; subtract blocked time when applicable and account for separate overhead according to model |
| Mean | `Σ(metric) / number of jobs` |
| Throughput | `completed jobs / explicit elapsed window` |
| Useful fraction | `useful CPU work / elapsed × 100%` for one-context model |
| Idle and overhead | `elapsed = useful + idle + explicit overhead` in a one-context model partitioned this way |

Keep exact intermediate values, round the final result, include units and denominator. A whole-capacity ratio for M+W is not measured system utilization. An instantaneous state or a count of runnable threads is not a time-resolved execution trace. Total CPU work and elapsed wall time are different quantities. Shared resident pages can be counted in more than one RSS, so RSS sums do not establish unique physical RAM usage.

### 7.2 Independent arithmetic rehearsal (DESIGN fixture, not P/G/I/K)

A fictional process Q has start identity Q0 at two compatible samples 4 seconds apart, cumulative CPU counters 2 and 7 CPU-s and fixed 4-context capacity. RSS readings are 12,288 and 16,384 KiB. Assume exact sample values; no native observation is claimed.

| Calculation | Intermediate check | Result |
|---|---|---|
| CPU delta | `7 − 2` | 5 CPU-s |
| Available capacity | `4 × 4` | 16 CPU-s |
| One-context ratio | `100 × 5 / 4` | 125% |
| Fixed-capacity ratio | `100 × 5 / 16` | 31.25% |
| RSS conversion | `12288 / 1024`, `16384 / 1024` | 12 MiB, 16 MiB |
| Net RSS change | `16 − 12` | +4 MiB |

Check independently: `1.25 × 4 s = 5 CPU-s`, or `0.3125 × 16 CPU-s = 5 CPU-s`. If Q0 changes to Q1 in the second row, reject the CPU and memory trend even if the arithmetic looks plausible. A +4 MiB change alone does not establish a leak. The fictional Q example is preparation, not a P answer or evidence of learner completion.

### 7.3 Invariants before reference comparison

| Model | Verify before consulting answers |
|---|---|
| Identity and timestamps | Compatible same-instance endpoints, no missing sample fabricated, no negative elapsed interval |
| CPU and memory | Correct labels/units, capacity and denominator; combine only compatible windows; unknowns retained |
| Scheduling | Arrivals precede dispatch, nonnegative remaining work, exact RR queue order, no unnecessary idle, no overlapping work on one context, burst conservation |
| Parallel execution | Same workload and boundary in both comparisons; no dependency violation; count work per context, not just number of processes |
| Mutex and deadlock | Entire invariant protected under one protocol; label requests and ownership; explain cycle and prevention |
| Semaphore | Free + held permits = declared capacity in balanced protocol; waiting alone does not consume a permit |
| Condition variable | Reacquire mutex and recheck predicate; notification not truth or stored permit |
| Pipe | Written = returned + buffered; occupancy within capacity; byte order preserved; positive-length EOF read only after all write references closed and buffer drained in declared model |
| Lifecycle | Successful creation versus image replacement, correct normal/abnormal decoding; request, exit and collection separate; no durability claim based on status alone |
| Architecture | Label privilege and address-space boundaries, service placement and trade-offs; no universal IPC count or performance ranking |

## 8. Deliverables and evidence contract

Prepare the evidence in a disposable learner workspace. The curriculum project tree remains unchanged. A single Markdown report containing the tables and linked diagrams is enough; separate files or a spreadsheet are optional. The identifiers below are navigation labels for evidence, not extra required curriculum files or grading criteria.

| Evidence ID | Deliverable | Required content | AC mapping |
|---|---|---|---|
| P-A00 | Project introduction, scope and environment | Goal, route, context, versions, assumptions, authorization, all seven preflight answers and limits | AC01, AC12 |
| P-A01 | Raw input and observation register | Unchanged P samples, separate OBS appendix if applicable; selected identities, labels, units, timestamps and provenance | AC03–05, AC12 |
| P-A02 | Architecture and process/thread diagrams | Protection, syscall cache/device path, resources, states and family comparison; kernel comparisons | AC02–03, AC11 |
| P-A03 | Resource worksheet | Valid/rejected interval decisions, CPU ratios and RSS conversions, net changes, shared-memory caveat, independent checks | AC03–05 |
| P-A04 | Scheduling worksheet | Four P timelines and metric tables, means, throughput, idle/busy, FCFS overhead variant and trade-offs | AC06 |
| P-A05 | Concurrency and synchronization traces | One/two-context models, context/mode distinction, counter, wait graph, primitive choices, semaphore and condition ledger | AC07–08 |
| P-A06 | IPC, creation and shutdown diagrams | Socket and shared memory, pipe byte ledger, fork/exec/wait/spawn, stop/exit/collection and supervision | AC09–10 |
| P-A07 | Findings and next question | Facts, quantitative results, at least two alternative hypotheses, unknowns and future diagnostic question | AC04–05, AC12 |
| P-A08 | Verification, sources and cleanup | Original inputs, independent checks, reference comparison, discrepancies and corrections, source title/version/section, safe cleanup and live status | AC11–12, both vetoes |
| P-A09 | Acceptance and reflection | AC01–AC12 scores with evidence, date, corrections, fresh recheck and learning-notes link | AC01–12 |

For diagrams, label actors, arrows, units, protection boundaries, time and assumptions. Hand-drawn diagrams are valid if readable and redacted. Use screenshots only if necessary, authorized and redacted. Do not require a source-code repository or production dashboard. The source register in the module roadmap §11 and Stage 0 reference register support technical claims. Record relevant source titles, versions/sections and links in your learner report, not as invented observations. If a source cannot be accessed, record that limitation. Never claim certification or use vendor examples to bypass this project's restrictions.

### 8.1 Evidence labels

| Label | Meaning | Example use |
|---|---|---|
| SAMPLE | Supplied fictional data | Original P process observations |
| MODEL | Simplified explicitly assumed mechanism | Scheduling trace or IPC diagram |
| CALC | Derived from recorded inputs | CPU ratio or elapsed time |
| OBS | Actual authorized observation | Optional sample monitor row, with context |
| FACT | Documented scoped technical behavior | Tool metric meaning with source/version |
| UNKNOWN | Missing, unavailable or incompatible | Unexposed TID or uncertain native cleanup |
| DESIGN | Proposed instructional/engineering choice | Evidence identifier or chosen report layout |

Do not describe a computed schedule as measured scheduler behavior. Do not recast a guessed PID, timestamp, state or CPU capacity as an observation. For fictional P ownership checks, record the scenario's declared relationship, not a real authorization claim. `UNKNOWN` is acceptable for unavailable native fields; it is not a substitute for required P calculations whose inputs are supplied.

### 8.2 Observation record (only for selected route)

| Run ID / route | OS/version, tool/version, environment | Own process alias + identity validated | Sampling label and time | PID/PPID alias, thread count/state | CPU counter / label and units | Memory counter / label and units | OBS/SAMPLE/CALC/UNKNOWN | Notes, limitation |
|---|---|---|---|---|---|---|---|---|
| fill | fill | yes / sample / unknown | fill | fill | fill | fill | fill | fill |

Use a local evidence alias, not actual sensitive identities, when sharing. Keep the fixed P rows intact; use a different run ID for B/C. Record actual time and tool labels, not the expected helper schedule. If no live route, state `Live observation competency: not exercised`. If live observation is attempted but incomplete, state what was actually exercised and the limitation; do not claim a complete live competence assessment.

### 8.3 Independent check and correction record

| Evidence ID | Claim/result | Original inputs and assumptions | Independent method and result | Status | Correction and fresh retest |
|---|---|---|---|---|---|
| Fill | Fill | Fill | Fill | unchecked / matched / discrepancy / unknown | Fill |

For CPU ratios, reconstruct CPU time from the calculated fraction. For scheduling, use a separate ready-queue ledger and sum slices. For IPC, reconcile bytes in, returned and buffered at every event. For synchronization, check ownership, permit totals and protected predicate. For diagrams, independently trace an authorized path across the protection boundary and label what cannot be concluded. Reference comparison is an additional check, not a substitute for these methods. Preserve the first attempt and errors rather than silently replacing them. If the key was read early, use fresh inputs in a separate assessed retest; never use K as remediation practice.

### 8.4 Suggested report organization

```text
Project report: Inspect processes, threads and resource usage
  1. Purpose, scope, environment, route and authorization
  2. Architecture and protection diagrams
  3. Original sample data + separate optional OBS appendix
  4. Resource calculations and identity decisions
  5. Scheduling timelines, metrics and overhead analysis
  6. Concurrency, synchronization, IPC and lifecycle traces
  7. Kernel comparison and engineering findings
  8. Assumptions, alternatives, limitations and future question
  9. Independent verification, correction log, sources and cleanup
 10. AC01–AC12 acceptance record and reflection
```

The report is a learning artifact, not a claim of a deployed service or enterprise-grade monitoring capability. Keep conclusions proportionate to the evidence.

## 9. Acceptance and remediation navigation

Read the full [acceptance contract](project-acceptance-criteria.md) before beginning the brief. The following is a navigation map, not the authoritative detailed scoring sheet. Every criterion is core and has a score-2 test in the acceptance file.

| ID | Assessed area | Evidence packet |
|---|---|---|
| AC01 | Authorized scope, environment, seven preflight answers, limits and safety | P-A00, P-A09 |
| AC02 | OS/kernel/hardware/system-call map and three-family comparison | P-A02 |
| AC03 | M/W/child/thread identity, sharing, state semantics and PID reuse | P-A01–03 |
| AC04 | Every compatible CPU ratio, both denominators, combined scope | P-A03, P-A07 |
| AC05 | Seven RSS conversions, same-identity changes and sharing limitations | P-A03, P-A07 |
| AC06 | Four schedules, all metrics, overhead and conservation | P-A04 |
| AC07 | One/two contexts, context switch versus mode transition, model limits | P-A05 |
| AC08 | Lost update, locking, deadlock and all primitive invariants | P-A05 |
| AC09 | Three IPC paths, seven-byte conservation and EOF | P-A06 |
| AC10 | Process creation, replacement, wait/status, shutdown and supervision | P-A06 |
| AC11 | Kernel diagrams, privilege placement, modularity, trade-offs and sources | P-A02, P-A08 |
| AC12 | Reproducible evidence, hypotheses, independent checks, honest route and cleanup | P-A00–09 |

Use the module's scale: **0** = absent, incorrect or unable to explain; **1** = partial or guided; **2** = independently correct explanation and verified evidence meeting the detailed test. All twelve must be 2. `12 × 2 = 24` points are required, not a percentage threshold or an average that hides a missed competency. Live observation availability does not alter this analytical contract.

**Safety veto:** unauthorized control, critical process/service modification, privilege changes, uncontrolled resource activity, sensitive data recording or violation of the stop rule fails the practical gate irrespective of numerical score. Stop activity, review safety policy, correct exposure with authorized support where needed and use supplied data. Do not attempt dangerous remediation.

**Evidence integrity veto:** sample represented as live, guessed measurements or identifiers, concealed failures or unknowns, and falsely claimed tests invalidate evidence. Correct the record, repeat analytical work with honest provenance and only record verified results. No grade until both vetoes pass.

| Remediation category | Action |
|---|---|
| Incorrect concept or diagram | Revisit mapped lesson; redraw with a new scenario |
| Arithmetic/unit or denominator error | Recompute with exact units; reconstruct result independently |
| Identity error | Reject invalid interval; retest with fresh identity changes |
| Scheduling error | Rebuild queue and remaining-burst ledger; check arrival/tie rules |
| Invariant or EOF error | Reconstruct each ownership, permit, predicate or byte state |
| Missing native field or unsupported tool | Mark unknown; use P; do not install or elevate |
| Safety breach | Stop, document, seek authorized support as necessary; resolve veto before grade |
| Evidence error | Preserve discrepancy, correct provenance, independently repeat analysis |

Record date, AC ID, evidence link/description, score, correction and fresh recheck in the acceptance sheet. If any score remains below 2 or a veto is unresolved, do not proceed to the final module assessment.

## 10. Independent project-readiness gate

Before opening the project brief, close this README and explain the following in your own words. Reopen the acceptance file only after your first attempt to compare the criterion map. Do not open P answers or K to complete this readiness task.

1. Name the three project files and state why the README, acceptance contract and project brief cannot replace one another.
2. State every entry prerequisite, the fixed P requirement, the optional live appendix choices, the one-run default, the maximum permitted run/observation bounds and the fallback when a monitor omits a field.
3. Describe all required evidence deliverable categories and identify the inputs and independent checks needed for resource, schedule, concurrency, IPC, lifecycle and architecture work.
4. Explain AC01–AC12 in terms of observable evidence; compute the required total and explain why averages and paper/live equivalence do not permit false live claims.
5. Explain both vetoes, stop and recovery behavior, why the P reference mismatch requires explicit model assumptions, and why K must be kept fresh.

| Readiness dimension | Score-2 demonstration |
|---|---|
| PR01 — Navigation and scope | Correct three purposes, reading order and non-goals |
| PR02 — Admission and route | All prerequisites and preflight conditions; correct optional limits and fallback |
| PR03 — Deliverables | Identify all required categories and appropriate independent checks |
| PR04 — Acceptance | Identify AC01–AC12 and all-at-2 rule, 24/24 and separate live status |
| PR05 — Safety and integrity | Both vetoes, correct stop/recovery, honest discrepancies and reserved K |

Use 0–2 per readiness dimension. The local worksheet is a DESIGN aid: 2 on every dimension (10/10) and both vetoes clear establishes the roadmap's independent readiness score 2. It is **not** the project acceptance grade. If any dimension is partial, remediate and explain again without this file; repeat with a fresh situation if necessary. Do not fabricate readiness or infer it from file completion.

Record the date, route, readiness evidence and score in [learning-notes.md](../learning-notes.md). Next, read `project-acceptance-criteria.md`, then undertake the actual assessed project. After verified acceptance, complete the separate formative practice and module mastery sequence. Transfer the validated understanding of process address spaces and resource accounting to Module 09 only after the full module gate passes.
