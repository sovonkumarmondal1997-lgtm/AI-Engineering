# Learning Notes — Module 08: Operating Systems and Process Management

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/` (Stage 0)  
**Category:** `C03-Operating Systems, Runtimes and Virtualization/`  
**Module:** `08-Operating-Systems-and-Process-Management/`  
**File:** `learning-notes.md`  
**Version:** 1.0 — reusable learning-record template  
**Learner completion status:** Not assessed. The blank records and illustrative examples below are not evidence of completed study.

## 1. Purpose and use

This is your personal engineering notebook, not a second operating-systems textbook. Begin it after the module [README](README.md), before L01. Maintain it after each lesson, laboratory exercise and project. Use your own words, diagrams, calculations and evidence rather than copying lesson text or answer keys. A correct definition is only a starting point: you should be able to explain a mechanism, predict a result, check it independently and correct mistakes.

Work in the prescribed order L01–L18; revisit L06 after L16 and L11 after L17. Attempt the corresponding [practice questions](practice-questions.md) during study. Complete the guided lab, independent lab and assessed project only after the required prerequisites and safety gates. Finish with the separate [module review and mastery check](module-review-and-mastery-check.md). Do not fill the final tracker merely because you have read every page.

Cross-link the Stage 0 [progress tracker and mastery checklist](../../C01-Computing%20and%20Digital%20Foundations/00-Stage-0-Overview/progress-tracker-and-mastery-checklist.md) using evidence IDs from this notebook; preserve that tracker’s original baseline and record actual progress only in your learner records. Relative curriculum links assume the original directory hierarchy; the linked lesson files may not yet have been developed.

### 1.1 Study cycle

1. Recall prerequisites without notes and identify gaps.
2. Explain the topic in your own words: what, why and how.
3. Draw one labeled model; specify assumptions and platform context.
4. Predict an outcome, work one example and show intermediate steps.
5. Verify independently using a different derivation, a ledger, a fresh trace or a relevant documented source.
6. Record actual observations separately, or state why live observation was not required or not exercised.
7. Identify a misconception, trade-off, uncertainty and deferred topic.
8. Attempt the lesson's independent gate, record a provisional score and remediate before advancing if required.

**M / I / D:** M = independently master with explanation and reproducible evidence; I = introductory awareness with limitations; D = defer implementation. Use the depth specified by the lesson. Do not treat an awareness topic as a requirement to implement a kernel, scheduler or concurrent program.

### 1.2 Entry record (complete before L01)

| Field | Learner record |
|---|---|
| Date / study session | [fill] |
| Prior module evidence (00–07) | [link actual records] |
| Stage 0 tracker reference | [entry ID / path] |
| README navigation gate | Not assessed; [evidence ID] |
| Entry diagnostic (12 questions) | Not assessed; [correct count / evidence] |
| Mandatory diagnostic questions 3, 4, 8, 10, 12 | Not assessed; [each result] |
| Prerequisite gaps and remediation | [fill] |
| Planned route | [paper/SAMPLE, permitted live, or hybrid] |
| Environment (if applicable) | [native OS / guest / container; version; tool] |
| Safety preflight | Not assessed; [record ID] |
| Entry decision | [proceed only after required gates; otherwise remediate] |

Entry diagnostic threshold: at least 10/12, including all five mandatory questions listed above. Verify earlier mandatory gates separately. Module 16 GPU architecture is later in the numbered sequence and is not an entry requirement. Missing access or an unfamiliar tool is not a reason to install software or escalate privileges.

## 2. Evidence and safety contract

| Label | Meaning | How to record it |
|---|---|---|
| FACT | Documented behavior | Source, relevant section, platform/version and access date |
| MODEL | Explicit educational assumptions | Model name, assumptions and limitations |
| CALC | Derived value | Input evidence IDs, formula, units, steps, independent check |
| SAMPLE | Fictional supplied input | Fixture ID, original values and source location |
| OBS | Actual dated observation | Authorized environment, identity, tool, label, units and interval |
| UNKNOWN | Inaccessible or uncertain information | Reason, effect on interpretation, safe alternative |
| DESIGN | Instructional design decision | Scope and rationale; not measured behavior |

A prediction is an expectation, not an observation. Label it with its basis (MODEL, FACT or DESIGN) and write it before checking the outcome. A calculation from SAMPLE remains CALC derived from SAMPLE. Never reclassify it as OBS. Use UNKNOWN for inaccessible fields; do not substitute zero, assume absence or guess a process identity. A source describes behavior, not proof that you personally observed it.

Use evidence IDs such as `L09-E01`, `G-E01`, `I-E01`, `P-E01`, `K-E01` and `ERR-01`. These are suggested naming conventions for your own records, not new curriculum files. Assign IDs uniquely, retain original evidence and link corrections rather than overwriting failed attempts. Keep evidence in an authorized private learning workspace; typed and redacted records are preferred to screenshots.

### 2.1 Seven-condition preflight (required before practical observation)

| Check | Learner confirmation / evidence |
|---|---|
| 1. Authorization for the environment and selected sample | [ ] |
| 2. Native/guest/container context and existing tool identified | [ ] |
| 3. Sample is disposable and contains no important unsaved data | [ ] |
| 4. Normal exit and cleanup route known | [ ] |
| 5. Intended action is read-only or the explicitly permitted helper | [ ] |
| 6. Workload, time, observation and stopping limits understood | [ ] |
| 7. Redaction and evidence-storage plan established | [ ] |

If any required condition fails, do not perform the live activity; record the reason and use the supplied SAMPLE route. Paper-only analytical work is valid; it does not establish live tool competency.

Use one foreground helper at a time, only if the roadmap permits it and an existing trusted interpreter is available. The unchanged optional helper explicitly creates one worker thread and no children; it performs one fixed small calculation and prints five samples over approximately 12 seconds. Observe three to five snapshots nominally 3 seconds apart, at most 30 seconds per run and at most two live runs per activity, with cool-down. These are procedural limits, not OS-enforced CPU or memory quotas. No stress workloads, unbounded spawning, persistent deadlocks, forced termination, priority/affinity changes, service changes, elevated commands, unrelated process inspection or sensitive memory/environment access.

Stop sampling on changed/uncertain identity, unexpected resource or thread growth, unrelated window, unresponsiveness, missing sample exit, or elapsed 30 seconds. For your own foreground helper only, allow auto-exit or use Ctrl+C once in its active terminal if necessary; for an owned empty GUI sample, close it normally. If recovery fails, seek authorized support and use sample data. Never repeatedly signal, kill or escalate privileges. Redact usernames, paths, credentials, command arguments, identifiers and unrelated rows. Do not delete or alter anything outside your disposable workspace.

## 3. Reusable lesson-entry template

Complete this template for every L01–L18 entry. Each indexed record in §4 is a starting prompt; expand its learner-record field using this template in place, or link a private record. Include one diagram, one calculation and one misconception per topic. Where a numerical calculation is not naturally applicable, use a clearly labeled elementary count, state/trace consistency check or unit conversion relevant to the topic; do not invent performance measurements or force advanced mathematics. A calculation or consistency check must show the reasoning and an independent verification, not just a result.

```text
Lesson ID / exact topic path:
Date / attempt number / prior evidence IDs:
Prerequisites recalled (closed notes) / gaps / remediation:
Learning objective and M/I/D depth:
My definition (own words):
Why it matters:
How it works (ordered steps and responsible components):
Assumptions / OS / version / processor or model context:
Prediction (before checking; label and reasoning):
My diagram (labels, arrows, units, legend, model or platform):
Worked example (evidence ID, formula/rule, inputs, units, steps, result):
Independent check (method, expected/actual, discrepancy, correction):
Actual observation (OBS ID and context, or not exercised/UNKNOWN with reason):
Common misconception and corrected explanation:
Trade-off and limitation:
Uncertainty / deferred depth / downstream handoff:
Source link or exact local section / version / access date:
Relevant practice question IDs and results:
Independent lesson gate (attempt / evidence ID / result):
Mastery score (unassessed, 0, 1, or 2) / reason:
Remediation / fresh retest / new evidence ID / updated score:
```

### 3.1 Raw-to-derived observation ledger

Use separate rows for SAMPLE and OBS. Record actual timestamps, metric labels and units exactly as reported. Only compare counters from the same validated identity, semantics and context. For live counter intervals validate ownership, active sample identity and start time; reject an interval when identity is uncertain or reused. A process name or PID alone is insufficient.

| Evidence ID / label / route | Date, OS and tool version | Alias / start identity / ownership | Time and interval | PID/PPID/TID aliases, state, thread count | CPU label/value/unit | Memory label/value/unit | Limitation |
|---|---|---|---|---|---|---|---|
| [fill] | [fill] | [fill] | [fill] | [fill] | [fill] | [fill] | [fill] |

| CALC ID | Input IDs | Formula / assumptions | Intermediate values and units | Result | Independent check / discrepancy |
|---|---|---|---|---|---|
| [fill] | [fill] | [fill] | [fill] | [fill] | [fill] |

Interpretation: [two plausible hypotheses if analyzing resource changes; what the data does not establish]. Verification: [independent method, comparison and corrections]. Cleanup: [normal exit/close, captured status if available, remaining unknowns].

### 3.2 Formula recall card (models, not monitoring-tool guarantees)

Use the relevant lesson for definitions and applicable assumptions. In the single-logical-CPU, one-burst, no-I/O, zero-switch-cost scheduling model, let A be arrival time, B CPU burst, S first dispatch, C completion, T turnaround, W ready waiting, R response; all in ms. In a model with blocked time, subtract that duration as well when calculating ready waiting. Do not use the simple no-I/O equation for a workload with unknown blocking.

| Quantity | Rule / units |
|---|---|
| Turnaround | T = C − A (ms) |
| Response | R = S − A (ms) |
| Ready waiting (no I/O, one burst) | W = T − B (ms) |
| Mean wait or response | Sum of corresponding values / number of jobs (ms) |
| Throughput | Completed jobs / stated elapsed observation window (jobs/ms or jobs/s) |
| Useful busy fraction | Useful CPU work / elapsed single-CPU window × 100%; separate idle and switch overhead |
| Elapsed wall time | Δt = t₂ − t₁ (s) |
| Accumulated process CPU time change | Δc = c₂ − c₁ (CPU-s) |
| One-context CPU-equivalent percentage | 100 × Δc / Δt, for a positive interval; may exceed 100% across threads |
| Normalized capacity percentage | 100 × Δc / (N × Δt), if N is known, fixed, available logical CPU contexts for this model |
| Memory conversion | MiB = KiB / 1024, or bytes / 1,048,576; record original metric label |

Do not assume a displayed CPU utility percentage equals either time-based ratio. Do not sum RSS (resident set size) across processes to infer unique physical RAM; shared pages may be counted more than once. CPU utilization does not establish throughput, correctness or latency. Round percentages only at the final step to two decimals, retain exact intermediate values for verification.

### 3.3 Worked notebook example — supplied S0 (not learner completion)

**Provenance:** `L09-E-SAMPLE`; S0 RR, roadmap §6.4, one logical CPU, no I/O, zero context-switch cost, quantum q=2 ms; arrivals at the slice boundary enter before the unfinished running job is requeued. The values below are fictional input and derived results, not a live scheduler observation. B here is the job name; the symbol B in the formula card denotes a CPU burst.

| Job | Arrival (ms) | Burst (ms) |
|---|---:|---:|
| A | 0 | 5 |
| B | 1 | 3 |
| C | 2 | 1 |

```text
MODEL — RR scheduling (half-open time intervals, in ms)
0     2     4   5     7   8   9
|  A  |  B  | C |  A  | B | A |
```

For job B: first start S=2 ms, arrival A=1 ms; response R=2−1=1 ms (CALC). Completion C=8 ms, burst=3 ms, turnaround=8−1=7 ms and wait=7−3=4 ms. Verify the wait using the ready intervals [1,2) and [4,7): 1+3=4 ms. Check its execution intervals [2,4) and [7,8): 2+1=3 ms, matching its burst. All jobs execute 5+3+1=9 ms; no idle interval. At t=2 the queue is B, C, A under the stated tie rule; therefore job B starts at 2. This queue check corroborates its response time independently of the response formula.

Misconception: assuming that this paper RR trace predicts actual Linux scheduling. Correction: real implementations have different policies, costs and state changes. Trade-off: smaller slices can improve responsiveness while increasing switching overhead; this model deliberately assigns zero overhead. Actual observation: not exercised (SAMPLE/CALC only). Source record: module roadmap §4.9 and §6.4 S0; relevant conceptual reference R01 (OSTEP CPU Scheduling chapter, use the source register). Mastery: unassessed. Fresh retest: use a different arrival/burst set after studying L09; do not copy this example as your own evidence.

## 4. Lesson records (18 required)

Complete each record with §3. The prompts are recall/verification tasks, not solutions or substitutes for the full lesson gates. Record actual scores only after an independent attempt. Revisit a previous entry by adding a dated correction rather than erasing the first attempt.

### L01 — [01-what-an-operating-system-does.md](01-what-an-operating-system-does.md)

**Outcome:** O01. **Notebook task:** Draw app–kernel–hardware boundaries and trace two competing resource requests. Count six OS responsibilities and check the cache-hit/miss branches.  
**Misconception / boundary to address:** OS vs kernel; policy vs mechanism; abstraction does not erase cost.

Learner record (expand with §3): [date / attempt / prerequisite recall / own explanation / diagram / calculation / prediction / observation / source / evidence ID / check / trade-off / uncertainty / gate / remediation]. **Score:** Unassessed.

### L02 — [02-windows-linux-macos-and-unix-like-systems.md](02-windows-linux-macos-and-unix-like-systems.md)

**Outcome:** O01. **Notebook task:** Build four-family OS/kernel/user-space/API/tool comparison. Count two distinct compatibility failure reasons in a same-ISA example.  
**Misconception / boundary to address:** Kernel vs distribution; ISA alone does not establish binary compatibility.

Learner record (expand with §3): [date / attempt / prerequisite recall / own explanation / diagram / calculation / prediction / observation / source / evidence ID / check / trade-off / uncertainty / gate / remediation]. **Score:** Unassessed.

### L03 — [03-kernel-user-space-and-privilege-modes.md](03-kernel-user-space-and-privilege-modes.md)

**Outcome:** O01. **Notebook task:** Draw two protected process address spaces and a controlled kernel entry. Classify six events and tally correct classifications.  
**Misconception / boundary to address:** Account privileges vs CPU mode; a mode transition need not switch threads.

Learner record (expand with §3): [date / attempt / prerequisite recall / own explanation / diagram / calculation / prediction / observation / source / evidence ID / check / trade-off / uncertainty / gate / remediation]. **Score:** Unassessed.

### L04 — [04-system-calls-and-hardware-access.md](04-system-calls-and-hardware-access.md)

**Outcome:** O01. **Notebook task:** Trace a permitted file read through API, library, syscall, checks and cache/device. Model 8 requested bytes with 5 remaining; verify returned count under the regular-file assumption.  
**Misconception / boundary to address:** Library call vs syscall; write acknowledgment vs durability.

Learner record (expand with §3): [date / attempt / prerequisite recall / own explanation / diagram / calculation / prediction / observation / source / evidence ID / check / trade-off / uncertainty / gate / remediation]. **Score:** Unassessed.

### L05 — [05-programs-executables-processes-and-process-identifiers.md](05-programs-executables-processes-and-process-identifiers.md)

**Outcome:** O02. **Notebook task:** Draw one executable launched twice with three threads overall. Count process identities and distinguish a reused PID using start identity.  
**Misconception / boundary to address:** PID scope/reuse; one window is not necessarily one process.

Learner record (expand with §3): [date / attempt / prerequisite recall / own explanation / diagram / calculation / prediction / observation / source / evidence ID / check / trade-off / uncertainty / gate / remediation]. **Score:** Unassessed.

### L06 — [06-process-creation-lifecycle-and-exit-status.md](06-process-creation-lifecycle-and-exit-status.md)

**Outcome:** O02. **Notebook task:** Draw create–ready–run–wait–exit/status collection. Compute elapsed duration from a declared trace; revisit after L16.  
**Misconception / boundary to address:** Exit status vs correctness; Unix zombie vs Windows object retention.

Learner record (expand with §3): [date / attempt / prerequisite recall / own explanation / diagram / calculation / prediction / observation / source / evidence ID / check / trade-off / uncertainty / gate / remediation]. **Score:** Unassessed.

### L07 — [07-threads-and-process-resource-sharing.md](07-threads-and-process-resource-sharing.md)

**Outcome:** O02. **Notebook task:** Draw shared process resources and separate execution contexts. Count runnable software threads versus available hardware contexts in a model.  
**Misconception / boundary to address:** Shared address space vs private execution state; stack is not a separate protection domain.

Learner record (expand with §3): [date / attempt / prerequisite recall / own explanation / diagram / calculation / prediction / observation / source / evidence ID / check / trade-off / uncertainty / gate / remediation]. **Score:** Unassessed.

### L08 — [08-process-states-scheduling-and-context-switches.md](08-process-states-scheduling-and-context-switches.md)

**Outcome:** O03. **Notebook task:** Draw ready/running/blocked transitions and one kernel entry without switching. Account for ready wait, blocked duration and execution in an elapsed-time trace.  
**Misconception / boundary to address:** Scheduling vs context switch vs mode transition; model states vs platform labels.

Learner record (expand with §3): [date / attempt / prerequisite recall / own explanation / diagram / calculation / prediction / observation / source / evidence ID / check / trade-off / uncertainty / gate / remediation]. **Score:** Unassessed.

### L09 — [09-preemptive-scheduling-priorities-and-fairness.md](09-preemptive-scheduling-priorities-and-fairness.md)

**Outcome:** O04. **Notebook task:** Construct FCFS, RR and both priority policies where required by L09; calculate S/C/T/W/R with queue ledger and burst conservation.  
**Misconception / boundary to address:** Priority convention, arrival ordering, overhead, fairness and starvation.

Learner record (expand with §3): [date / attempt / prerequisite recall / own explanation / diagram / calculation / prediction / observation / source / evidence ID / check / trade-off / uncertainty / gate / remediation]. **Score:** Unassessed.

### L10 — [10-concurrency-versus-parallelism.md](10-concurrency-versus-parallelism.md)

**Outcome:** O05. **Notebook task:** Draw one-context interleaving and two-context parallel execution; compute ideal elapsed times and speedup for independent jobs under assumptions.  
**Misconception / boundary to address:** Overlap of lifetimes does not prove simultaneous execution.

Learner record (expand with §3): [date / attempt / prerequisite recall / own explanation / diagram / calculation / prediction / observation / source / evidence ID / check / trade-off / uncertainty / gate / remediation]. **Score:** Unassessed.

### L11 — [11-race-conditions-locks-and-deadlock-intuition.md](11-race-conditions-locks-and-deadlock-intuition.md)

**Outcome:** O05. **Notebook task:** Trace two increments, a lost update and a serialized correction. Check final count; draw a wait cycle and identify how to break it; revisit after L17.  
**Misconception / boundary to address:** Race vs data race, deadlock vs starvation/livelock; no live unsafe races.

Learner record (expand with §3): [date / attempt / prerequisite recall / own explanation / diagram / calculation / prediction / observation / source / evidence ID / check / trade-off / uncertainty / gate / remediation]. **Score:** Unassessed.

### L12 — [12-interprocess-communication-pipes-shared-memory-and-sockets.md](12-interprocess-communication-pipes-shared-memory-and-sockets.md)

**Outcome:** O06. **Notebook task:** Draw pipe, shared memory and socket workflows. Trace a bounded paper pipe and reconcile bytes written, read and buffered.  
**Misconception / boundary to address:** Empty pipe vs EOF; shared memory still needs coordination.

Learner record (expand with §3): [date / attempt / prerequisite recall / own explanation / diagram / calculation / prediction / observation / source / evidence ID / check / trade-off / uncertainty / gate / remediation]. **Score:** Unassessed.

### L13 — [13-signals-and-graceful-termination.md](13-signals-and-graceful-termination.md)

**Outcome:** O06. **Notebook task:** Draw shutdown request, cleanup and exit on a declared platform. Compute request-to-exit and status-collection intervals from a sample.  
**Misconception / boundary to address:** Cooperative request vs forced stop; do not send arbitrary PID signals.

Learner record (expand with §3): [date / attempt / prerequisite recall / own explanation / diagram / calculation / prediction / observation / source / evidence ID / check / trade-off / uncertainty / gate / remediation]. **Score:** Unassessed.

### L14 — [14-services-daemons-and-background-jobs.md](14-services-daemons-and-background-jobs.md)

**Outcome:** O06. **Notebook task:** Draw service supervisor, worker and readiness state; compute elapsed startup/retry delay from a stated paper model.  
**Misconception / boundary to address:** Background job vs supervised service; running does not prove readiness.

Learner record (expand with §3): [date / attempt / prerequisite recall / own explanation / diagram / calculation / prediction / observation / source / evidence ID / check / trade-off / uncertainty / gate / remediation]. **Score:** Unassessed.

### L15 — [15-process-inspection-task-manager-and-system-monitor.md](15-process-inspection-task-manager-and-system-monitor.md)

**Outcome:** O07. **Notebook task:** Record safe process/thread rows or SAMPLE; verify identity, calculate Δc/Δt and fixed-N ratio plus RSS conversion.  
**Misconception / boundary to address:** CPU counter vs displayed utilization; UNKNOWN vs zero; snapshot vs trend.

Learner record (expand with §3): [date / attempt / prerequisite recall / own explanation / diagram / calculation / prediction / observation / source / evidence ID / check / trade-off / uncertainty / gate / remediation]. **Score:** Unassessed.

### L16 — [16-process-creation-fork-exec-wait-and-spawn.md](16-process-creation-fork-exec-wait-and-spawn.md)

**Outcome:** O02. **Notebook task:** Draw Unix fork/exec/wait and Windows create/spawn alternative; count process identities before and after image replacement.  
**Misconception / boundary to address:** Creation vs image replacement; status collection is platform-specific.

Learner record (expand with §3): [date / attempt / prerequisite recall / own explanation / diagram / calculation / prediction / observation / source / evidence ID / check / trade-off / uncertainty / gate / remediation]. **Score:** Unassessed.

### L17 — [17-mutexes-semaphores-condition-variables-and-atomic-operations.md](17-mutexes-semaphores-condition-variables-and-atomic-operations.md)

**Outcome:** O08. **Notebook task:** Trace mutex ownership, a bounded semaphore ledger, condition predicate recheck and atomic increment. Check permit conservation and counter result.  
**Misconception / boundary to address:** Atomic operation vs whole-workflow safety; notification vs predicate.

Learner record (expand with §3): [date / attempt / prerequisite recall / own explanation / diagram / calculation / prediction / observation / source / evidence ID / check / trade-off / uncertainty / gate / remediation]. **Score:** Unassessed.

### L18 — [18-monolithic-microkernel-and-modular-kernel-architecture.md](18-monolithic-microkernel-and-modular-kernel-architecture.md)

**Outcome:** O09. **Notebook task:** Draw two kernel layouts with explicit privilege boundaries and service placement. Count boundary crossings only in a specified simplified request path.  
**Misconception / boundary to address:** Modular and monolithic are not mutually exclusive; no universal performance ranking.

Learner record (expand with §3): [date / attempt / prerequisite recall / own explanation / diagram / calculation / prediction / observation / source / evidence ID / check / trade-off / uncertainty / gate / remediation]. **Score:** Unassessed.

## 5. Three required practical reflections

Begin only after the applicable prerequisites, lesson gates and [Labs README](Labs/README.md). Use the activity's exact instructions and evidence contract; this notebook records your reflections and references the resulting deliverables, not a replacement lab manual. For SAMPLE-only work, mark live competency not exercised. If a hybrid route is chosen, preserve separate live and synthetic tables. Never borrow counters across different identities or routes.

### 5.1 Guided lab — G

[01-inspect-processes-threads-and-resource-usage-guided-lab.md](Labs/01-inspect-processes-threads-and-resource-usage-guided-lab.md)

| Field | Learner record |
|---|---|
| Date, attempt, prerequisites and preflight ID | [fill] |
| Route / environment / tool / permissions | [fill] |
| Goal and prediction (before checking) | [fill] |
| Original G fixture and/or separate OBS evidence IDs | [fill] |
| Layer map, identity/thread/state table | [fill] |
| CPU-time ratios, RSS conversion, valid interval checks | [fill] |
| S0 FCFS/RR timeline and metrics; mode/switch distinction | [fill] |
| Concurrency, IPC and lifecycle reasoning | [fill] |
| Independent verification / discrepancy / corrections | [fill] |
| Two alternative hypotheses and limitations | [fill] |
| Cleanup / exit status (UNKNOWN if unavailable) | [fill] |
| What I learned / what I would change | [fill] |
| Source links / sections and evidence IDs | [fill] |
| Analytical gate / score / fresh retest | Not assessed |
| Live observation competency | Not exercised until actual evidence is recorded |

### 5.2 Independent lab — I

[02-independent-practice-and-evidence.md](Labs/02-independent-practice-and-evidence.md)

| Field | Learner record |
|---|---|
| Date, attempt, guided gate evidence, preflight ID | [fill] |
| Route / environment / tool / permissions | [fill] |
| Fresh I fixture ID / separate OBS records if permitted | [fill] |
| Prediction and independent work before reference answers | [fill] |
| Architecture, process/thread identity and rejected intervals | [fill] |
| Resource calculations, scheduling and trace evidence | [fill] |
| Synchronization, IPC and lifecycle reasoning | [fill] |
| Independent verification method / discrepancies | [fill] |
| Hypotheses, limitations, unknowns and corrections | [fill] |
| Cleanup / privacy audit / source references | [fill] |
| Lesson to revisit and fresh retest | [fill] |
| Analytical gate / score | Not assessed |
| Live observation competency | Not exercised until actual evidence is recorded |

### 5.3 Assessed project — P

Read [Projects README](Projects/README.md), then [project acceptance criteria](Projects/project-acceptance-criteria.md), then complete [01-inspect-processes-threads-and-resource-usage.md](Projects/01-inspect-processes-threads-and-resource-usage.md).

| Field | Learner record |
|---|---|
| Date / attempt / prior lab gates / safety ID | [fill] |
| Scope, route, permissions and environment | [fill] |
| Original P sample / independent OBS appendix if applicable | [fill] |
| Manager/worker architecture, identity, thread and state ledger | [fill] |
| CPU and RSS calculations, rejected intervals and limitations | [fill] |
| Four P schedules and FCFS overhead variant | [fill] |
| Context-switch/mode and one/two-context comparison | [fill] |
| Lost update, wait graph, permit ledger and predicate | [fill] |
| Socket/shared memory/pipe byte conservation and EOF | [fill] |
| Process creation, image replacement, shutdown and status | [fill] |
| Kernel diagrams / platform comparison / trade-offs | [fill] |
| Findings, two hypotheses, future diagnostic question | [fill] |
| Independent checks, discrepancies, corrections, source IDs | [fill] |
| Cleanup, privacy and evidence-integrity audit | [fill] |
| Project report / artifacts / acceptance record links | [fill] |
| What I learned and what remains deferred | [fill] |
| Analytical acceptance | Not assessed |
| Live observation competency | Not exercised until actual evidence is recorded |

Use the official project acceptance criteria for scoring; this reflection does not reduce them to a single average. Record each criterion separately below. All twelve must be 2 (24/24), with safety and evidence integrity vetoes clear.

| Criterion | Evidence ID | Score (0–2) | Correction / retest ID |
|---|---|---|---|
| AC01 | [fill] | Unassessed | [fill] |
| AC02 | [fill] | Unassessed | [fill] |
| AC03 | [fill] | Unassessed | [fill] |
| AC04 | [fill] | Unassessed | [fill] |
| AC05 | [fill] | Unassessed | [fill] |
| AC06 | [fill] | Unassessed | [fill] |
| AC07 | [fill] | Unassessed | [fill] |
| AC08 | [fill] | Unassessed | [fill] |
| AC09 | [fill] | Unassessed | [fill] |
| AC10 | [fill] | Unassessed | [fill] |
| AC11 | [fill] | Unassessed | [fill] |
| AC12 | [fill] | Unassessed | [fill] |

## 6. Personal glossary

Write a concise definition in your own words, give an example and add a source/lesson reference. Use the prompts to distinguish related concepts; avoid memorizing a definition without being able to explain its scope. The glossary is a learner record, not an additional lesson.

| Term | Recall prompt | My definition / example / source |
|---|---|---|
| Kernel | Privileged core vs complete OS | [fill] |
| PID (process identifier) | Scope and reuse; why not permanent identity? | [fill] |
| TID (thread identifier) | Execution unit vs process identity | [fill] |
| CPU time | Accumulated time executing, not elapsed time | [fill] |
| Wall time | Elapsed duration, including waits | [fill] |
| FCFS (First-Come, First-Served) | Arrival ordering in the model | [fill] |
| RR (Round Robin) | Quantum and ready-queue order | [fill] |
| IPC (interprocess communication) | Communication across process boundaries | [fill] |
| Mutex | Ownership and mutual exclusion | [fill] |
| Semaphore | Permit count and limited capacity | [fill] |
| Predicate | Shared condition to recheck after waking | [fill] |
| Atomic operation | Indivisibility within the stated model | [fill] |
| Daemon | Background service context; not any runtime daemon flag | [fill] |
| Exit status | Termination convention vs outcome correctness | [fill] |
| Context switch | Saved/restored execution state vs mode transition | [fill] |
| RSS | Resident memory metric; not unique physical ownership | [fill] |

## 7. Source and verification register (learner-maintained)

Record the exact document/section actually consulted, not a guessed citation or an unvisited link. Use the roadmap §11 source register and the relevant lesson for authoritative sources. For platform-specific behavior, verify the installed tool or relevant documentation version before any optional use. Record inaccessible sources as UNKNOWN and use permitted alternatives. References for the illustrative S0 calculation are in §3.3; they are not proof of a learner's independent research.

| Source ID | Exact link/path and section | Version/platform | Date consulted | Claim/lesson/evidence ID | What I actually checked / remaining limits |
|---|---|---|---|---|---|
| [fill] | [fill] | [fill] | [fill] | [fill] | [fill] |

## 8. Error, correction and remediation log

A mistake is evidence for what to study next. Keep the original attempt and record a corrected independent retest with new values or a new explanation. Classify errors as conceptual, arithmetic, unit, identity, assumption, safety, evidence or tool mismatch. If safety or integrity fails, stop the activity, correct the record and use the permitted alternative; never remedy lack of access with privilege escalation.

| Error ID / date | Lesson/outcome/criterion | Type | Original evidence and mistake | Cause / targeted review | Fresh retest (new input and ID) | Independent check / new score |
|---|---|---|---|---|---|---|
| [fill] | [fill] | [fill] | [fill] | [fill] | [fill] | [fill] |

Illustrative correction only (DESIGN): if an interval calculation mixes a reused PID with a previous identity, reject the interval rather than recomputing it. Review L05 and L15, choose a fresh fictional counter pair with a single stated identity, compute both ratios with units, and check the result independently. Record the first invalid attempt and its replacement. Do not claim a new live measurement from an identity that cannot be verified.

## 9. Mastery tracker and final handoff

Use the Stage 0 0–2 scale: 0 = unable or incorrect; 1 = guided or partial; 2 = independently correct explanation and reproducible supporting evidence. **Unassessed is not a score.** Never average away a core criterion below 2. Copy only actual results into your learner tracker; the existence of this template does not establish mastery.

| Outcome | Required competency | Evidence locations | Score / date / retest |
|---|---|---|---|
| O01 | OS abstraction, protection, resource ownership and OS/kernel | L01–04, AC02 | Unassessed |
| O02 | Programs, lifecycle, identity and threads | L05–07,16, AC03/10 | Unassessed |
| O03 | States, mode transitions and context switching | L08, P/K | Unassessed |
| O04 | Scheduling policies and metrics | L09, P/K | Unassessed |
| O05 | Concurrency, parallelism and failure reasoning | L10–11, P/K | Unassessed |
| O06 | IPC, shutdown and supervision | L12–14,16, P/K | Unassessed |
| O07 | Process/thread/resource interpretation | L15, G/I/P/K | Unassessed |
| O08 | Synchronization primitive selection and reasoning | L17, P/K | Unassessed |
| O09 | Kernel architectural comparisons | L18, AC11 | Unassessed |
| O10 | Integrated investigation, evidence and safe cleanup | AC01–12, K | Unassessed |

### 9.1 Notebook completion audit

- [ ] Entry diagnostic and earlier mandatory gates verified separately.
- [ ] All 18 lesson entries include an independent explanation tied to a core outcome, a diagram, a calculation/check, a misconception, provenance, evidence ID, independent check and mastery decision.
- [ ] L06 and L11 revisit records completed after L16 and L17 respectively.
- [ ] All three practical reflections (G, I, P) recorded with evidence links, safety, verification and cleanup.
- [ ] Glossary completed in my own words with source/lesson references.
- [ ] Errors and fresh retests documented; failed and unknown evidence not concealed.
- [ ] No SAMPLE/CALC relabeled as OBS; sensitive information redacted.
- [ ] Stage 0 progress record cross-linked without changing curriculum baseline.

### 9.2 Final module gate (record actual results from the separate assessment)

| Criterion | Required | Actual result / evidence |
|---|---|---|
| O01–O10 | 2 each | Not assessed |
| Guided and independent practical gates | Both pass | Not assessed |
| AC01–AC12 | All 2 (24/24) | Not assessed |
| Summative knowledge KQ01–20 | At least 16/20 and all starred core questions correct | Not assessed |
| Fresh practical K | Eight tasks at 2 (16/16) | Not assessed |
| Safety veto | Pass | Not assessed |
| Evidence integrity veto | Pass | Not assessed |
| Live tool competency | Separately record exercised/not exercised; SAMPLE route valid for analytical assessment | Not exercised |

If the K answers were seen prematurely, use a fresh fixture with independent verification and retain a new assessment record. Do not proceed on a failed core gate. If live observation is unavailable, keep that limitation explicit and revisit in module 11 or Stage 1 under its applicable safety rules.

### 9.3 Handoff record

Transfer understanding of protected process address spaces, shared process resources, per-thread stacks, process states and memory-metric limitations to `09-Operating-System-Memory-Management/`. Leave detailed virtual address translation, page tables, paging, MMU, TLB, memory pressure and implementation to that module. Record unresolved questions and evidence links below.

| Handoff item | Learner record |
|---|---|
| Strongest demonstrated competencies | [fill] |
| Remaining gaps / remediation | [fill] |
| Concepts to carry forward / deferred questions | [fill] |
| Final assessment record / date | [fill] |
| Stage 0 tracker evidence ID | [fill] |
| Progression decision | Not assessed; requires mastery and explicit instruction |

**Notebook readiness check:** Before starting L01, explain how to make a lesson entry, distinguish a model calculation from a live observation, identify the preflight and stopping rules, locate the Stage 0 tracker, and explain how to record a failed gate and fresh retest. This establishes readiness to use the notebook, not mastery of the module. Keep the notebook active through final assessment.

**Next scheduled instructional file:** `01-what-an-operating-system-does.md`.
