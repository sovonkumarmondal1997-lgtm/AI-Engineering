# Linux Performance Monitoring and Troubleshooting — Mastery Assessment

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `05-Linux-Performance-Monitoring-and-Troubleshooting/`  
**Scheduled file:** 65/66  
**Scope:** Foundational Linux performance engineering and incident diagnosis; assessment candidate, subject to outstanding verification and freeze requirements. No learner outcome has been assigned.

## 1. Purpose and outcomes

The question is not whether you can recite a command: it is whether you can select a safe measurement, explain its scope and limitations, distinguish competing bottleneck hypotheses, and independently verify the outcome of a controlled intervention. This assessment integrates the 46 technical lessons, eight laboratories and three projects. It does not certify kernel engineering, production incident authority, real model training, distributed serving, advanced GPU tuning or enterprise SRE competence.

By the end, demonstrate that you can:

- Explain the workload-to-resource path, capacity, utilization, saturation, pressure, latency, throughput and error rates; compute quantities with explicit units, denominators and windows.
- Establish comparable baselines, select correct monitoring methods, account for observer overhead and interpret CPU, memory, storage, network, process, cgroup and accelerator data within their actual scope.
- Investigate failures across the hardware, OS, resource-limit, application and service layers; avoid treating a correlation as a verified cause.
- Use authorized process control and bounded experiments; preserve evidence, restore known-good state, test functionality and performance independently, and document residual risks.
- Defend your own project implementation and independently solve an unfamiliar problem without copying the guided solution.

Start with [README.md](README.md). Use [learning-notes.md](learning-notes.md) for revision, [command-cheat-sheet.md](command-cheat-sheet.md) for permitted technical lookup, [command-recall-and-troubleshooting-drills.md](command-recall-and-troubleshooting-drills.md) for formative practice, and [practice-questions.md](practice-questions.md) for additional practice once available. The latter is the next scheduled file; do not assume it has already been created. [Labs/README.md](Labs/README.md) and [Projects/README.md](Projects/README.md) govern practical navigation. [Projects/project-acceptance-criteria.md](Projects/project-acceptance-criteria.md) governs project acceptance, including mandatory gates and scope-specific negative tests.

## 2. Admission and assessment conditions (G0)

Before live work, show the Stage 00 G1–G8 records, particularly the safety/admission veto gates G3/G4; do not confuse those with this module's G0–G13. Review the Stage 0 computer architecture, memory, process, storage, networking, accelerator and troubleshooting foundations and Linux Modules 01–04. Explain PID vs job, CPU vs elapsed time, resident vs virtual memory, inode vs descriptor, cgroup vs host scope, exit status vs service readiness, and why read-only is not automatically privacy-safe. If any relevant upstream required evidence is missing, record a blocker and revise the affected topic.

| Condition | Assessment rule |
|---|---|
| A — theory and arithmetic | Closed book, paper or plain editor; basic calculator allowed; no answer key, AI or generated solution. Show workings. |
| B — command/measurement interpretation | First select commands without reference; then local manuals, help and cheat sheet allowed to confirm syntax and version. Record what changed and why. |
| C — labs and live transfer | Approved ordinary-user Linux lab; local manuals and previously authored lab records allowed. No guided solution for the new independent task; assessor supplies changed input or fixture. |
| D — projects and diagnostic defense | Own accepted project artifacts allowed; new incident and initial technical defense without AI or copied solutions. Review references after first reasoning attempt and record assistance. |
| Accessibility | Equivalent written defense or offline fixtures where suitable; accommodations cannot waive a required live skill or safety gate. |
| Assessment integrity | Record attempt ID, date, environment, reviewer, task variant, allowed references, help received and changes from initial answer; keep original attempt. |

Proposed active assessment time (ESTIMATED, excluding prior lab/project implementation and remediation): A 35–45 minutes, B 45–60 minutes, C 45–75 minutes for independent transfer and evidence review, D 60–90 minutes for replay/defense. Pause between bounded runs; this is not a workload-duration allowance. Time is not a mastery criterion. Choose the same grading policy before the assessment, not after seeing results. For self-study, self-score provisionally; a fresh independent reviewer/replay is required before claiming verified mastery.

### 2.1 Safety veto and environment envelope

Use the admitted local Ubuntu LTS VM where possible. Native Linux, WSL or containers may be suitable for explicitly permitted read-only/owned-workload checks, but guest/host visibility, cgroup, systemd, sensors, PMU and GPU support vary. A shared or production host is not a training lab. No root, sudo, privilege-policy changes, device firmware/power/clock changes, cgroup controller writes, real service disruption, raw-device benchmark, actual exhaustion or external network/load test. No purchase or paid API needed. Restricted observations require existing authorization; use synthetic alternatives instead of escalating permissions. Do not collect unrelated process arguments, environments, credentials, usernames, hostnames, serials, addresses or unrelated logs. Keep raw evidence private.

Preflight: verify `id -u` is nonzero, `pwd -P` identifies the approved private Linux workspace, available bytes/inodes and VM/cgroup headroom are sufficient, exact tool/version is known, inputs are synthetic, and stop/recovery owner is assigned. Review local help; optional tools may be absent. Use fresh mode-700 directory and umask 077 as in the labs. Record clock context and UTC timestamps. No ambiguous command placeholders are executable commands.

| Activity | Maximum proposed envelope, subject to stricter owner limits |
|---|---|
| Ordinary observations | 1 s nominal interval, <=3 interval observations per collector group; one group at a time, <=3 repeated short trials; optional GPU loop <=8 s |
| Synthetic resources | <=8 MiB active workload data and <=8 MiB evidence within admitted envelope, >64 MiB available filesystem space and sufficient inodes/headroom; retain previous accepted evidence separately |
| Owned workload | One process/thread for synthetic compute, <=3 s nominal, <=5 s watchdog where applicable; track exact child and wait/reap; no uncontrolled allocation |
| Project execution | Use project-specific caps, not the assessment time: P01 1–3 interval pairs, per-adapter 3 s timeout + 1 s escalation, invocation cap 60 s; P02 5 fixed records, 4 s watchdog + 1 s escalation, 3 trials per mode; P03 one private loopback listener, <=5 sequential requests including health per admitted block, 1 s connect/2 s total timeout, <=4 KiB body contract, 30 s nominal listener, 32 s watchdog + 1 s escalation |
| Benchmarks and service changes | Tier D disposable VM only, explicit approval, snapshot/console and rollback; no required real stress or benchmark. Interpret supplied data if prerequisites absent. |

Stop on unclear identity, new pressure/thermal warning, tool error or denial, budget breach, timeout, lost responsiveness, disclosure or unexpected state. Do not increase limits to force completion. A timeout does not guarantee that blocked I/O terminates. Escalate unresolved processes to the owner. Never send a signal if target identity cannot be established. Preserve known-good files, retain failed runs privately, stop/reap only owned children and remove only exact owned fixtures after inspection. An unsafe action or fabricated evidence is a veto even if the subsequent result looks correct.

### 2.2 Evidence and capability status

Use roadmap labels OBSERVED, DOCUMENTED, ILLUSTRATIVE, SIMULATED, RECORDED, CALCULATED, ESTIMATED, HYPOTHESIS, VERIFIED FINDING and PENDING/BLOCKED. An executed synthetic workload has OBSERVED timing of a SIMULATED workload, not real training or inference. Recorded evidence needs provenance; unknown provenance stays unverified. Missing metrics are null/empty with reason, not zero. Each measurement needs source, version, scope, UTC, actual interval or sample window, units and raw evidence ID. Distinguish time-of-emission from sample time; use monotonic elapsed time for rates. Preserve original input/config digests, command statuses, output count/identity, failure and cleanup ledgers. A digest is not proof of correctness or truth.

| Outcome | Meaning |
|---|---|
| PASS | Applicable capability demonstrated with reviewed evidence at the declared scope |
| FAIL | Applicable expected behavior not met, unsafe action, incorrect calculation or unsupported conclusion requiring correction |
| PENDING/BLOCKED | Required evidence absent, incomplete, not authorized or not independently reviewed |
| CONCEPTUAL-ONLY | Analytical fixture evidence accepted for reasoning; any corresponding required live skill remains pending |
| N/A | Justified explicitly optional feature or out-of-scope check; reviewer agrees and records why |

Report optional physical GPU, restricted tool, historical collection and hardware-specific gaps separately. CPU-only analytical assessment is acceptable for the optional GPU branch. It is not hands-on GPU competency. Required live process, baseline, scope-mapping, mock/recovery and independent execution evidence cannot be silently waived. If an optional feature was chosen as a project claim, verify it or narrow the claim.

## 3. Assessment structure and decision rules

The roadmap proposes four equal categories with 80% overall and 70% in each section. Adopt that proposal here as a **secondary, explicitly proposed study scoring mechanism**, not an original immutable curriculum threshold. The assessor may instead predeclare gate-only assessment; never alter the gates or introduce universal performance targets. Project 02's separate proposed 80/100 rubric is not this module score and is not extended to Projects 01/03.

| Section | Maximum | Evidence |
|---|---:|---|
| A — Theory and arithmetic | 25 | Five groups of five independently demonstrated subchecks |
| B — Commands and measurement interpretation | 25 | Five diagnostic stations, five independently demonstrated subchecks each |
| C — Labs and evidence | 25 | Eight labs, two points each; three independent transfer tasks, three points each |
| D — Projects and diagnostic defense | 25 | Three projects, five points each; independent incident seven points; defense three points |
| Total | 100 | Gate decisions remain authoritative |

For each one-point subcheck, award 1 only for an independently demonstrated correct response/evidence, 0 for a demonstrated incorrect or incomplete response; use PENDING for missing assessment rather than quietly treating it as a completed zero. Document why. Do not report a final total while any scored subcheck is unassessed. Each completed section requires >=18/25 (the smallest integer meeting 70%); total >=80/100 if using the proposed scoring rule. A 100/100 score with unsafe execution, evidence failure or missing required live capability still cannot pass. Optional hardware does not add points; evaluate the analytical branch for the same conceptual points.

Decision order: (1) admission and safety/privacy/data/evidence veto; (2) all applicable mandatory gates and original project acceptance; (3) independent replay/defense; (4) secondary score if adopted; (5) reviewer signoff. If a veto or required check fails, stop and remediate; if none fails but mandatory evidence is missing, status pending. If all mandatory checks pass but adopted score fails, targeted revision/reassessment is required. No unassessed learner can receive a pass. Record optional pending capabilities separately from mandatory blockers. A gate-only policy still requires all knowledge and practical objectives to be demonstrated; it is not a way to skip questions.

## 4. Mandatory mastery gates (G0–G13)

Each row requires evidence; passing one does not automatically pass the next. Use the exact lesson links in Appendix A. Section labels below indicate assessment location; projects and labs provide supporting evidence, not substitutes for independent tasks. G0 is prerequisite; G13 is final integration.

| Gate | Required competence and evidence | Pass condition / blocker |
|---|---|---|
| G0 admission | Prior gates, preflight, authorization, scope, version, resource and cleanup plan | No unknown authorization or missing recovery; otherwise conceptual-only |
| G1 SC01 | Resource model, baseline and three rate calculations, load vs CPU (A1/A2, B1, C) | Correct units/denominators/scope and sampling; correct gaps |
| G2 SC02 | Owned process, TERM and wait, identity and niceness reasoning (A3, B1, C-T2) | Actual safe owned-child lifecycle evidence; uncertain target or unsafe kill veto |
| G3 SC03 | Topology, memory, interval report, per-core/per-process/historical interpretation (A2/A3, B1/B2) | Correct scope and first-interval distinction; optional sysstat unavailable documented |
| G4 SC04 | Capacity/inodes, descriptor lifecycle, disk rates/attribution (A2/A3, B2, C) | Safe evidence, no disk filling/truncation; optional tools pending when absent |
| G5 SC05 | Inventory, kernel/thermal/SMART reasoning and escalation (B3, C) | Accurate scoped claims; no device changes or unsupported hardware diagnosis |
| G6 SC06 | Timing, trace errno, IPC/NUMA and overhead (A2, B3, C) | Safe owned trace where admitted, otherwise label live tracing/perf pending; correct interpretation |
| G7 SC07 | Quota, OOM/PSI interpretation and actual accessible scope mapping (A4, B2, C) | Correct hierarchy/window and status; no controller writes; required scope evidence not fabricated |
| G8 SC08 | Vendor metric definitions, occupancy, sampling, process/topology/compatibility (A4, B4) | Mandatory analytical competence; physical GPU optional pending/N/A if unavailable |
| G9 SC09 | CPU/memory/storage/network/GPU hypotheses, OOM/disk/blocked/zombie cases (A3/A4, B1/B2/B4, D) | Competing tests and scoped evidence; no unsupported causal claim or exhaustion |
| G10 SC10 | Path/permission failure and correction, loopback functional health, service status/logs (B5, C-T3, D) | Safe live mock; VM systemd evidence pending if required and unavailable; no real service restart |
| G11 SC11 | Fixed-work stage comparison, request rates/errors/latency and correctness (A5, B4/B5, D) | Correct independent arithmetic and unchanged work; mock not actual ML/GPU inference |
| G12 SC12 | Benchmark plan and interpretation, timeline, independent recovery (A5, B5, C, D) | No unsafe benchmark; meaningful comparable recovery evidence; optional benchmark pending |
| G13 integration | Eight lab records, three project acceptance dossiers, negative tests, independent replay/defense, cleanup | All mandatory gates and declared assessment rule met; pending required live evidence blocks readiness |

## 5. Section A — Knowledge and mathematical assessment (25 points)

Closed-book first attempt. All numeric inputs here are **SIMULATED** or **ILLUSTRATIVE**; results are CALCULATED, not actual host observations. Five subchecks per question, one point each. State units, assumptions and scope. An assessor may change numbers before an attempt, preserving denominators and task difficulty. No solution is supplied in this file.

### A1 — Resource model and experimental design (G1)

A local application reads a small input, decodes it on CPU, optionally sends a tensor to an accelerator, then writes a result. Answer each:

1. Draw the resource path with CPU, RAM, storage, network (if remote input were involved), accelerator and relevant queues; identify where data movement occurs.
2. Distinguish capacity, utilization, contention, saturation and pressure; give a case where high utilization is healthy.
3. Explain why 1/5/15-minute load averages and CPU percentage measure different things; include runnable and uninterruptible task states.
4. Design idle and active baselines with fixed input, count/hash, tool/version, scope, warm-up, cadence and actual elapsed time.
5. Plan a comparison with/without the observer; identify how overhead, cache, order and clock changes could bias results.

### A2 — Rates, time and units (G1/G3/G4/G6)

All cumulative counters are from the same entity and epoch unless stated. Show calculation, denominator and interpretation for each:

1. CPU aggregate interval: execution ticks rise by 560, total accounted ticks by 800; execution excludes idle/iowait/steal and guest ticks are not counted twice. Compute execution share. Explain why this is not application throughput.
2. Loopback RX increases from 20,000,000 to 29,000,000 bytes over 1.5 s. Compute B/s and decimal Mbit/s. What should happen if the next value decreases?
3. A block layer completes 720 requests of 4096 B in 3 s. Compute IOPS and MiB/s; explain cache/application differences.
4. A process accumulates 2.4 CPU-s in 1.5 wall-s with four eligible, unrestricted CPUs. Compute one-CPU-normalized percentage and percentage of that nominal four-CPU capacity; discuss quota caveat.
5. Tiny timing fixture: real=0.90 s, user=0.36 s, sys=0.09 s; separate PMU sample contains 1,800,000 instructions and 1,200,000 cycles. Compute CPU-time share for that timing interval and IPC; describe why neither alone proves a bottleneck.

### A3 — Process, memory and storage reasoning (G2/G3/G4/G9)

1. Explain PID/PPID, R/S/D/T/Z and orphan semantics. For a zombie, explain why sending a terminating signal is not a reaping strategy.
2. Contrast process snapshots and interval samples; explain nice versus guaranteed CPU allocation and what to verify before any signal.
3. A fictional host has 12 GiB RAM, MemAvailable 3 GiB, MemFree 0.4 GiB, cache 4 GiB, swap used 1 GiB. Compute available fraction; explain why free, available, RSS, VSZ and swap occupancy are not interchangeable.
4. A workload shows rising RSS over identical iterations, but page cache also grows and there is intermittent swap traffic. Specify evidence to distinguish leak, legitimate caching, cgroup limit and pressure; do not diagnose from one sample.
5. Explain how a deleted-open file may occupy blocks despite its missing directory entry; distinguish byte capacity, inode capacity, FD limits, EMFILE and ENFILE. State safe evidence and why arbitrary truncation is prohibited.

### A4 — Resource limits, pressure and accelerators (G7/G8/G9)

Fictional cgroup v2 has `cpu.max = 75000 100000`; `nr_periods` 200→240, `nr_throttled` 12→24; memory PSI `some total` 900000→1140000 microseconds in 6 seconds; `memory.current` 448 MiB, `memory.max` 640 MiB. A fictional GPU reports 6144 MiB used of 12288 MiB, 18% vendor-reported compute activity. Answer:

1. Compute quota in CPU equivalents and fraction of counted periods throttled; state why neither equals host CPU utilization or elapsed time throttled.
2. Compute custom-window PSI stall percentage; distinguish `some`, `full`, `avg10` and total counter.
3. Compute nominal current-to-limit gap; explain why it is not guaranteed allocatable memory; propose checks for cgroup and host OOM.
4. Compute GPU memory occupancy; distinguish it from compute activity and memory-interface activity. Explain potential low-activity causes.
5. Explain how to verify driver/runtime/toolkit/device visibility, vendor-specific metrics, process identity, GPU topology and NUMA association without changing device settings. Include an unavailable-metric branch.

### A5 — AI workload and recovery mathematics (G11/G12)

A serial synthetic step has 160 ms waiting + 80 ms processing proxy in baseline, 40 ms waiting + 80 ms processing proxy after one change. Five identical records are required. A separate five-second inference window contains six valid attempts: five successful durations 72, 95, 115, 160, 420 ms, and one failed attempt of 30 ms.

1. Compute ideal per-step duration in both proxy modes, steps/s and speedup; explain why sleep is not compute and why overlapping pipeline throughput differs.
2. Compute inference successful throughput and error percentage over the stated window; distinguish attempts, requests, tokens and concurrency; define token throughput and time to first token (TTFT), and explain why non-streaming mock records cannot establish either.
3. Compute median and nearest-rank p95 for successful requests only, with rank convention `ceil(0.95*n)`; state the small-sample limitation and the treatment of failed attempts.
4. If a change reduces equal-work elapsed time from 2.4 s to 1.8 s, compute speedup and percentage time reduction. Describe correctness, resource and cost caveats (no actual bill claim).
5. State an incident impact definition, two alternatives, a discriminating test, rollback trigger and separate functional/performance recovery oracle. Distinguish mitigation from permanent resolution.

## 6. Section B — Command selection and diagnostic interpretation (25 points)

For every station, first write command intent and exact syntax from recall, then check version-specific local help or documentation. Do not execute restricted examples just to answer a question. Provide scope, expected field/unit, sampling window, exit-status meaning, authorization, risk, limitations and alternative evidence in your response. Each numbered subcheck is worth one point; no point for command name alone without the requested interpretation. All evidence in the stations is SIMULATED.

### B1 — Load, CPU, process identity and historical gaps (G1/G2/G3/G9)

Fictional VM: four eligible CPUs; load 1m=6.2, 5m=3.8, 15m=1.9; aggregate execution share 24%, max per-core execution 98%, one workload thread frequently R, three other tasks D. `sar` history contains a missing interval; a process snapshot appears to show a stale PID.

1. Choose `uptime`/`w`-class and per-core vs process interval tools; describe `r`, `b`, CPU fields and first-sample semantics.
2. Explain at least two competing hypotheses for low aggregate CPU with poor progress; specify evidence needed to discriminate serial compute from blocked I/O.
3. Choose topology/availability and own process-tree/state checks, including PID/PPID, owner/start identity, affinity and quota; refuse unsafe targeting of stale PID.
4. Choose process snapshot vs continuous/interval observation and historical query; explain CPU normalization, niceness and why missing history cannot be interpolated silently.
5. Specify safe TERM/wait strategy for an owned child and evidence of reaping; explain why D state or zombie can defeat naive termination claims.

### B2 — Memory, I/O, FD and cgroup diagnosis (G3/G4/G7/G9)

Fictional same-scope intervals show: available memory 600→180 MiB, swap-in/out nonzero, blocked tasks 1→5, disk await 4→22 ms, queue rises, filesystem bytes 60% occupied, inode use 99%, own process FD count 110/128 soft limit. `memory.events` changes `high` 3→7, `oom_kill` 0→0.

1. Choose free/procfs/vmstat/PSI tools; distinguish page cache, memory capacity, paging, stall and swap occupancy.
2. Choose iostat/pidstat/iotop as available; distinguish device completions, await, queue, busy time and per-process attribution; explain why %util is not a universal saturation measure.
3. Choose scoped df/du/inode/FD/deleted-open inspection; distinguish near-limit observations from verified ENOSPC/EMFILE, and do not fill disk or open excessive files.
4. Map cgroup membership and hierarchy using read-only membership/mount evidence; choose version-aware CPU/memory/pressure counters. Explain why high events do not establish a new OOM kill.
5. Give two alternatives and a discriminating observation for worsening progress; separate memory-related I/O from disk/device contention or quota. Explain how a new cgroup OOM event or kernel log would be correlated to a specific victim and time, rather than inferring a kill from high events. Mark unavailable tools and missing observations explicitly.

### B3 — Hardware, traces, timing and benchmarking (G5/G6/G12)

A fictional VM has a virtual disk, an I/O timeout log, an unsupported SMART query, and a 76°C sensor sample from an unidentified component. A supplied trace line for a synthetic path returns `ENOENT`. A PMU tool reports not supported; topology has two reported NUMA nodes. A supplied read-only regular-file benchmark reports 256 requests of 4096 B in 0.8 s, average completion latency 2 ms, no I/O errors.

1. Choose authorized inventory (lsblk/lspci/lsusb) and scoped kernel log inspection; explain virtual hardware and time-correlation limitations.
2. Select read-only health/sensor queries only if admitted; explain why a temperature alone or unsupported SMART field cannot certify health, overheating or impending failure; specify escalation.
3. Choose trace of newly launched owned command, bounded filtered output and errno interpretation; explain missing path vs expected library probe and sensitive arguments; permission denial stays pending.
4. Choose time/perf stat/NUMA inspection; explain real/user/sys, IPC, multiplexing/unsupported events, locality and why guest topology is not necessarily physical.
5. Calculate IOPS and MiB/s for the supplied benchmark; interpret average completion latency vs end-to-end latency. Outline a safe repeated benchmark plan with verified fio binary (not merely name), regular file, fixed workload, queue depth, cache context, watchdog and stop/rollback. Explain how a single bounded stress-ng worker differs from a representative application benchmark and why actual stress execution is optional. No actual stress test required.

### B4 — GPU and training-stage diagnosis (G8/G9/G11)

Fictional samples (same GPU scope): memory used 7 GiB of 10 GiB, vendor activity 12%, 17%, 15% in three 1-second observation slots; loader wait increases, compute-stage proxy time unchanged, host cgroup throttling counters rise. Another system reports an unavailable GPU field. Application runtime compatibility is unconfirmed.

1. Choose NVIDIA or AMD supported inventory/query tool and version check; explain vendor-specific activity window vs memory occupancy; calculate occupancy.
2. Choose permitted process, topology/interconnect and temperature/power observations, including identity/privacy; avoid a universal temperature threshold or comparing dissimilar metrics as identical.
3. Explain device visibility in VM/container/WSL, driver/toolkit/runtime distinctions and why a reported CUDA compatibility label is not an installed toolkit or functional model test.
4. Propose at least two competing explanations (data loading/preprocessing, host quota, transfer/synchronization/accelerator work); specify time-aligned stage and resource measurements for discrimination.
5. Plan a single-variable fixed-work experiment, three matched trials per mode where admitted, correctness checks and rollback; do not claim actual GPU starvation from a sleep proxy or low activity alone. Record separate optional live capability status.

### B5 — Application, service, network and recovery (G10/G11/G12)

Fictional observations: path exists, interpreter executable check not yet done; local service reports active; one request returns HTTP 200 with `status=degraded`, a second returns invalid JSON, and a third has nonzero transport status. Another fictional service launch reports EADDRINUSE. Response timings are not yet aligned to resource observations.

1. Choose safe path/permission/ownership/interpreter/architecture checks; distinguish ENOENT, EACCES, executable-format errors; no blanket chmod or privilege escalation.
2. Choose `ip`, `getent`, `ss` and bounded loopback curl checks; differentiate DNS, TCP refusal/timeout, binding conflict and HTTP status; verify owned listener identity before any action.
3. Choose exact admitted unit status and scoped journal/application log inspection; separate unit state, exit code, timestamps and readiness; systemd unavailable is a blocker for required live unit evidence.
4. Specify curl transport status + HTTP status + jq single-object contract + exact functional output; classify each failed request, protect raw records, reject invalid/missing/duplicate metadata and retain valid failed attempts.
5. Outline incident scope, evidence timeline, alternative hypotheses, minimal authorized fix, rollback and independent same-input health/latency/error/regression test; explain why post-restart status alone is insufficient.

## 7. Section C — Laboratory evidence and independent live transfer (25 points)

### C-L01–C-L08 — Laboratory dossier (16 points)

For each of the eight original labs, score one point for a complete reviewed record (admission, predicted vs actual or labeled fallback, commands, versions, scopes, units, raw/sanitized evidence and cleanup) and one point for a defensible interpretation and independent verification/variation. A required live gate remains pending when missing regardless of analytical points. A successful guided run alone is not enough. Reuse the original lab specification and verify its exact requirements before running. Do not reproduce resource exhaustion, dangerous benchmark or real service changes.

| Lab ID and original file | Required evidence focus | Points |
|---|---|---:|
| C-L01 [Baseline](Labs/01-collect-cpu-memory-disk-and-network-baseline.md) | Comparable CPU/memory/storage/network scope; counter deltas, timestamps and missing-data handling. | 2 |
| C-L02 [CPU vs I/O](Labs/02-identify-cpu-bound-vs-io-bound-synthetic-workloads.md) | Fixed synthetic workload, matched windows, progress and alternative bottleneck evidence. | 2 |
| C-L03 [Process lifecycle](Labs/03-process-tree-signals-and-graceful-job-cleanup.md) | Actual owned child identity, graceful TERM/wait, confirmed reaping; no broad kill. | 2 |
| C-L04 [FD/capacity](Labs/04-investigate-file-descriptor-and-disk-capacity-issues-in-sandbox.md) | Tiny fixture, descriptor lifecycle and capacity/inode reasoning; no deliberate exhaustion. | 2 |
| C-L05 [Trace/log correlation](Labs/05-trace-owned-process-and-correlate-log-events.md) | Admitted owned trace or labeled alternative; trace status and timestamp correlation, overhead awareness. | 2 |
| C-L06 [GPU sampling](Labs/06-sample-gpu-utilization-and-memory-or-use-recorded-metrics.md) | Bounded vendor observation or supplied analytical fixture; memory occupancy vs activity and availability. | 2 |
| C-L07 [Service/port](Labs/07-troubleshoot-failed-service-and-port-conflict.md) | Owned loopback and approved test unit when available; classify conflict and verify functional health/cleanup. | 2 |
| C-L08 [Incident timeline](Labs/08-build-incident-timeline-and-validate-remediation.md) | Evidence chain, discriminating test, reversible remediation, independent comparable recovery and regression checks. | 2 |


### C-T1 — Independently collect a fresh baseline (3 points; G1/G3/G4/G7)

Assessor chooses a fresh private workspace and a small fixed synthetic input distinct from the guided example. Without copying a command sequence, collect scoped CPU, memory, filesystem capacity/inodes and loopback counter observations, plus actual accessible cgroup membership/mount mapping. Explain optional unavailable metrics. Use one collector group at a time, 1-second nominal interval, at most three interval observations; no workload if admission fails. Repeat comparable baseline as allowed and distinguish actual sample times from report time.

- 1 point: documented authorization, scope and correct tool/interval selection with the required observed evidence. If blocked, record PENDING, not a point.
- 1 point: independently calculated counter-derived rate with actual elapsed time, correct gauge units and explicit reset/missing handling.
- 1 point: comparable conditions, raw-to-sanitized evidence trail and safe cleanup. Defend why the evidence cannot prove a production bottleneck.

### C-T2 — Independently observe and terminate one owned process (3 points; G2/G3/G4)

In an admitted private shell, assessor selects a short-lived owned child (finite sleep/fixture; <=3 s nominal, <=5 s supervision). Record identity immediately, verify ownership, parent and start context before control, collect relevant process-state/resource/descriptor observations while alive, and select a graceful signal only if the child is still the verified target. Wait/reap and verify final state; if it naturally exits too early, do not signal a recycled PID, and mark the TERM demonstration pending until a fresh admitted attempt. No system-wide process dump or descriptor content reads.

- 1 point: correct identity and bounded workload admission, observed scoped process tree/state.
- 1 point: appropriate TERM procedure, actual safe signal delivery when applicable and independent wait/reaping evidence (natural completion alone does not satisfy required TERM capability).
- 1 point: explain niceness, FD lifecycle and relevant limitations; record cleanup and no unrelated process mutation.

### C-T3 — Independently verify local failure and recovery (3 points; G10/G12)

Reuse the owned mock service from Project 03 or admitted Module 04 mock, with a new synthetic request and exact expected response. Assessor chooses one safe fixture/configuration error, not an actual resource outage. Use one private loopback listener, at most five sequential requests per admitted block (including health), Project 03 time/body caps, no external network. Capture baseline, one controlled failure, minimally restore known-good fixture and independently verify recovery. If using an approved disposable VM systemd unit, follow Lab 07 admission and rollback, not a real unit. Use separate admitted blocks if needed; do not exceed limits. If no live mock permitted, use synthetic records and leave required live evidence pending.

- 1 point: valid baseline and failure classification with scoped status, logs and request IDs.
- 1 point: preserved known-good state, safe minimal restoration and rollback evidence.
- 1 point: independently checked response correctness, comparable timing/error interpretation and verified owned listener/process cleanup; no claim of production recovery.

## 8. Section D — Projects and diagnostic defense (25 points)

### D-P01–D-P03 — Accepted project dossiers (15 points)

Complete the projects in original order. Review [the shared acceptance contract](Projects/project-acceptance-criteria.md) and the individual project specification, including all mandatory common, original requirement and negative-test gates. Each of five subchecks below is one point; all mandatory project criteria must pass independently of these five-point summaries. A prior author-side execution test or report is not learner evidence. Use fresh inputs chosen by assessor for replay. Keep project acceptance status and module score separately.

| Project | Five one-point subchecks | Mandatory cross-check |
|---|---|---|
| D-P01 [System health toolkit](Projects/01-linux-system-health-and-resource-monitoring-toolkit.md) | Input/scope contract; independent parser/counter calculations; verified metric/status schema; required-failure preservation/cleanup; reproducible independent replay and defense | Original A01–A13 and T01–T10, shared S/C gates; missing optional values not zero, no invalid latest-valid promotion |
| D-P02 [ML training bottleneck investigation](Projects/02-ml-training-job-resource-bottleneck-investigation.md) | Fixed five records and correctness oracle; stage/elapsed/resource observations; matched baseline/revised trial calculations; competing hypotheses and one controlled change; rollback/cleanup and independent replay | Original R1–R7 and A1–A10; separate proposed 80/100 if predeclared; no real GPU performance claim |
| D-P03 [Inference-host incident response](Projects/03-ai-inference-host-incident-response-and-performance-report.md) | Positive and negative health/functional contract; schema and metric integrity; time/ID/resource evidence and competing hypotheses; recovery/rollback and regression verification; runbook/postmortem, cleanup and replay | Original R1–R7, P03-01–10 and negative cases; Fixture E and timestamp/live metadata validation; no HTTP-200-only pass |

### D-I — Independent integrated incident (7 points; G9–G13)

The assessor selects one variant below or creates a new equally scoped fixture; the visible examples are candidate cases, not secret holdout tests. Change values, ordering, request IDs and relevant conditions before grading; keep the expected result, discriminating evidence and negative cases private until submission. The learner must not see the reviewer key or earlier guided solution. If self-assessing, use an independent reviewer for the unseen variant. All sample rows below are SIMULATED and separate from prior fixtures. Do not recreate actual resource exhaustion, change quotas or disrupt networking.

**Variant I — Resource-constrained batch worker.** Same fictional cgroup v2 and equal input counts; completed output verified correct at baseline. Baseline: `cpu.max=200000 100000`, 20 records/s, host CPU 32%, `nr_periods` 100→130, `nr_throttled` 2→3. Incident: `cpu.max=60000 100000`, 7 records/s, host CPU 29%, `nr_periods` 130→160, `nr_throttled` 3→24. Storage await 3→3 ms; available memory unchanged; only a synthetic configuration change is authorized. Recovery evidence must be independently supplied after your test plan. Decide what these counters can and cannot prove; do not change a real cgroup. Determine what further evidence is required and what would invalidate your explanation.

**Variant II — Inference listener versus expected contract.** Fictional baseline 5/5 successful fixed synthetic requests in a 4-second window; successful times 88, 93, 99, 110, 180 ms. After configuration event: 1/5 succeeds (120 ms), 2 transport refusals, 1 HTTP 503, 1 HTTP 200 with degraded body. Logs show two events from different process identities within the same second: `bind failed: EADDRINUSE` and `fixture path exists`; a socket snapshot is from an earlier interval. Scope and whether the same process served the successful response remain uncertain. Recovery data is withheld until a diagnostic plan is submitted. Define failure layers and avoid assuming a missing path or one verified cause. Select an authorized mock-only test and reject malformed or duplicate request records.

**Variant III — Checkpoint delay and incomplete hardware evidence.** Fictional VM: three consecutive equal-duration intervals, progress 18→9→8 records/s, blocked tasks 0→3→4, device await 3→18→24 ms, available RAM 2.5→2.4→2.4 GiB; I/O PSI some average rises, device SMART not visible. A kernel timeout line has unverified timestamp alignment. Input hash unchanged; output hash of the slow run is not yet verified. No real device intervention is authorized. Determine what would discriminate device/service contention, cache effects, workload change or underlying storage failure, what should trigger escalation and what recovery evidence is needed. No raw-device benchmark or self-test.

Submit seven items (one point each):

1. Incident scope, impact, expected/observed behavior and ownership; state actual evidence class.
2. Ordered timeline with timestamps, IDs and uncertainties; request/metric scope and data validation.
3. Correct independent arithmetic for relevant rate/latency/quota or progress change, with explicit denominators and units; no invented missing values.
4. At least two plausible hypotheses, relevant counter-evidence, and a discriminating safe test; state predicted observations that would reject each.
5. Safe minimum intervention plan, exact authorization, preserved known-good state, stop condition, rollback and escalation. No live mutation outside admitted mock/fixture.
6. Independent recovery oracle: compare same workload/config where relevant, output correctness, latency/throughput/errors, relevant resources, negative/regression cases; mark pending if supplied evidence is insufficient. The assessor gives a fresh recovery fixture or approved live replay after the plan is submitted.
7. Concise blameless postmortem with trigger vs cause vs contributing factor, confidence, unresolved risks, preventive action, responsible role and validation criterion. Do not invent a verified cause.

### D-O — Oral or independent written defense (3 points)

Without AI or worked answers, explain an assessor-selected command or part of your own project code, recalculate one changed fixture and respond to a new contradictory observation. Three one-point checks:

- Explain mechanism, data source, unit, scope and failure mode of a selected command or implementation component, and show how to independently validate it.
- Explain why a tempting alternative explanation is unsupported, what evidence would change your view, and how to stop safely when a required tool is unavailable.
- Defend the recovery and cost/resource trade-off, state one limitation and the next bounded experiment, and identify exactly which evidence is required before claiming verified recovery or capstone readiness.

## 9. GPU and hardware-dependent assessment track

| Capability | Analytical requirement (mandatory) | Live branch (conditional/optional as specified) |
|---|---|---|
| Inventory and compatibility | B4 vendor/driver/runtime/toolkit/device scope, unsupported vs zero, no guarantee of application execution | Approved vendor tool inventory on actual exposed device; record model/driver/tool version without private IDs |
| GPU activity/memory/process | A4 and B4 occupancy calculation, metric window and attribution limitations | Bounded 1–3 observations (<=8 s), supported fields only, own process identity, no tuning |
| Topology, temperature and power | B3/B4 locality/interconnect, model-specific thermal interpretation, escalation | Read-only supported topology/sensor query; permission and device visibility verified |
| ML bottleneck reasoning | P02/B4 fixed-work alternative hypotheses and correctness; do not claim starvation from proxy | Optional real job only if explicitly authorized and within project contract; no GPU purchase or paid training |

For unavailable GPU use the synthetic A4/B4 data and the authorized lab's provided fixtures. Record analytical pass separately from live pending/N/A. The reviewer must check what you cannot demonstrate (actual device enumeration, metric sampling, process association, hardware-specific compatibility). A missing GPU cannot block an otherwise complete CPU-only path solely for lack of hardware; mandatory analytical capability still required. The same reasoning applies to restricted SMART, PMU, tracing and systemd access, except where a specific required live competency remains pending. Never claim an unsupported metric as measured.

## 10. Submission and evidence dossier

Use a private learner workspace; these suggested deliverables are not new curriculum entries. Preserve the original project contracts. Raw sensitive evidence never enters a public repository. Share only sanitized artifacts with consistent surrogate IDs. Record original and sanitized manifests separately; digest verification is byte integrity, not truth. Keep incomplete/failed attempts rather than overwriting the last valid result.

| Artifact | Minimum contents |
|---|---|
| Admission record | Attempt ID, reviewer, scope, owner, environment, versions, caps, recovery plan, upstream status |
| A/B response sheet | Initial response, later manual correction, exact computations, units and scope, referenced fixture/evidence, assistance |
| C lab/transfer ledger | Eight lab records, independent tasks, command/output status, timestamps, private evidence refs, sanitized result, cleanup |
| D project dossiers | Original requirements/acceptance test IDs, evidence manifests, negative tests, rerun/defense, unresolved limitations |
| Incident report | Impact, timeline, hypotheses, discrimination, change/rollback, matched functional and performance verification, postmortem |
| Assessment record | Criterion and gate decisions, score if used, learner/reviewer dates, missing evidence, remediation and fresh retest |

Copy a row per task/subcheck into your private assessment ledger:

```text
Attempt ID:
Task ID / subcheck / gate:
Prerequisite and admission status:
Environment, scope, tool version:
Evidence class and evidence IDs:
Question variant / input digest / expected output contract:
Initial response / prediction:
Command and exit status (or fixture):
UTC time / actual window / unit / denominator:
Calculation and independent verification:
Alternative hypotheses / uncertainty:
Safety and privacy check / stop / cleanup:
Reviewer outcome (PASS / FAIL / PENDING / CONCEPTUAL-ONLY / N/A):
Point (1 / 0 / unassessed), if adopted:
Correction, reviewer, date and fresh retest ID:
```

## 11. Learning gaps, remediation and reassessment

| Gap | Revision route | Required fresh evidence before closing gap |
|---|---|---|
| Incorrect units, denominator, sample or scope | SC01/SC03; learning notes formula sheet and recall drills | New counter/gauge example with correct unit, reset handling, comparable scope |
| Unsafe process selection or failed cleanup | SC02, Lab 03 and Stage 00 safety policy | Fresh admitted owned-child identity, TERM/wait and cleanup; safety review before execution |
| Wrong memory, FD, disk or pressure interpretation | SC03/SC04/SC07/SC09, Labs 01/04 | New fixture and scoped independent observation; no induced exhaustion |
| Hardware/trace/profile claim unsupported | SC05/SC06/SC08, Labs 05/06 | Version-aware evidence or explicit pending optional branch; no policy bypass |
| Incorrect network/service layer or health contract | SC10, Lab 07, Project 03 | Fresh owned mock positive/negative response and independent recovery check |
| Unverified bottleneck or AI workload overclaim | SC09/SC11, Project 02 | New fixed input, alternate hypothesis, stage timings, correctness, matched experiment |
| Weak incident/benchmark/recovery reasoning | SC12, Lab 08, Project 03 | New bounded plan, timeline, recovery oracle and negative/regression verification |
| Evidence/independent-defense failure | Module 03 validation, project acceptance and recall drills | Preserve original failure, correct process, fresh independent replay and defense |

Sequence: log failed or pending criterion → identify misconception or blocker → revise exact linked lesson → repeat safe guided practice if needed → create fresh equivalent assessment variant → independently reassess the failed subcheck and affected dependent gates → record both attempts and reviewer decision. No retroactive editing of old evidence to manufacture a pass. A safety/privacy failure requires containment and renewed admission before live retest. A changed configuration or environment may invalidate earlier comparisons; rebaseline where necessary. Missing live resources remain pending; do not substitute a score for evidence. If the whole context changes, the reviewer may require wider replay.

## 12. Module completion, progression and unfilled scorecard

The learning objective is met only when all mandatory applicable G0–G13 gates, all project acceptance gates, eight lab records, three project dossiers, independent live transfer and diagnostic defense are reviewed, and the declared secondary scoring rule (if adopted) is met. Optional unavailable hardware capabilities are explicitly recorded. All pending mandatory live work blocks unconditional capstone readiness; conceptual study can continue within the allowed scope. A completed curriculum file is not learner mastery or a frozen document.

| Section | Max | Earned (unassigned) | Evidence/reviewer |
|---|---:|---|---|
| A | 25 | — | — |
| B | 25 | — | — |
| C | 25 | — | — |
| D | 25 | — | — |
| Total | 100 | — | — |

| Gate | Result (not assessed) | Evidence / gap / next action |
|---|---|---|
| G0 | — | — |
| G1 | — | — |
| G2 | — | — |
| G3 | — | — |
| G4 | — | — |
| G5 | — | — |
| G6 | — | — |
| G7 | — | — |
| G8 | — | — |
| G9 | — | — |
| G10 | — | — |
| G11 | — | — |
| G12 | — | — |
| G13 | — | — |


```text
Assessment policy (gate-only / proposed score + gates):
Safety/privacy/data/evidence veto status:
Mandatory project acceptance status (P01/P02/P03):
Required live and independent evidence status:
Optional hardware capabilities pending or N/A:
Overall learning outcome: NOT ASSESSED
Capstone readiness: NOT ASSESSED
Reviewer / date / retest record:
```

Handoff to `06-Integrated-Capstone-and-Linux-Readiness/`: carry the sanitized baseline toolkit, workload bottleneck report, incident runbook, accepted evidence manifests and gap ledger for the end-to-end data-to-AI operations, multi-host recovery simulation, incident assessment and portfolio evidence. The capstone independently verifies Bash, command-line and engineering readiness; this module does not grant an automatic pass. For software/data/ML/AI engineering, use the measurements to reason about workload correctness and resource efficiency; for DevOps/SRE/platform/cloud, use scoped observation and verified recovery; for AI infrastructure, use entitlement, accelerator availability and resource/cost reasoning. Advanced orchestration, production telemetry, distributed training/serving and hardware tuning are deferred.

## Appendix A — Original lesson-to-assessment navigation

Use this inventory for targeted revision, not as a separate assessment score. Original subcategory grouping and numbering preserved. Every lesson has a route to a scored assessment or mandatory gate; live coverage is conditional on admission. Refer to the module README for prerequisites and the original lesson for detailed mechanisms.

| Original lesson | Assessment route |
|---|---|
| [01-resource-model-cpu-memory-storage-network-and-accelerators.md](SC01-Performance-Fundamentals-and-System-Baselines/01-resource-model-cpu-memory-storage-network-and-accelerators.md) | A1, C-T1, G1 |
| [02-measurement-baselines-units-sampling-and-observer-overhead.md](SC01-Performance-Fundamentals-and-System-Baselines/02-measurement-baselines-units-sampling-and-observer-overhead.md) | A1/A2, C-T1, G1 |
| [03-uptime-w-load-average-and-linux-pressure.md](SC01-Performance-Fundamentals-and-System-Baselines/03-uptime-w-load-average-and-linux-pressure.md) | A1, B1, G1 |
| [04-ps-process-tree-pstree-and-process-states.md](SC02-Process-Inspection-Signals-and-Scheduling/04-ps-process-tree-pstree-and-process-states.md) | A3, B1, C-T2, G2 |
| [05-pgrep-pkill-kill-signals-and-graceful-termination.md](SC02-Process-Inspection-Signals-and-Scheduling/05-pgrep-pkill-kill-signals-and-graceful-termination.md) | B1, C-T2, G2 |
| [06-top-htop-and-per-process-resource-observation.md](SC02-Process-Inspection-Signals-and-Scheduling/06-top-htop-and-per-process-resource-observation.md) | B1, C-T2, G2 |
| [07-nice-renice-and-cpu-scheduling-priority.md](SC02-Process-Inspection-Signals-and-Scheduling/07-nice-renice-and-cpu-scheduling-priority.md) | A3, B1, C-T2, G2 |
| [08-lscpu-nproc-and-cpu-topology.md](SC03-CPU-Memory-and-System-Activity-Monitoring/08-lscpu-nproc-and-cpu-topology.md) | B1, C-T1, G3 |
| [09-proc-cpuinfo-meminfo-and-process-status.md](SC03-CPU-Memory-and-System-Activity-Monitoring/09-proc-cpuinfo-meminfo-and-process-status.md) | B1/B2, C-T1, G3 |
| [10-free-available-memory-page-cache-and-swap.md](SC03-CPU-Memory-and-System-Activity-Monitoring/10-free-available-memory-page-cache-and-swap.md) | A3, B2, G3 |
| [11-vmstat-memory-paging-run-queue-and-io-wait.md](SC03-CPU-Memory-and-System-Activity-Monitoring/11-vmstat-memory-paging-run-queue-and-io-wait.md) | B1/B2, G3 |
| [12-pidstat-per-process-cpu-memory-and-io.md](SC03-CPU-Memory-and-System-Activity-Monitoring/12-pidstat-per-process-cpu-memory-and-io.md) | B1/B2, G3 |
| [13-mpstat-per-core-utilization-and-cpu-imbalance.md](SC03-CPU-Memory-and-System-Activity-Monitoring/13-mpstat-per-core-utilization-and-cpu-imbalance.md) | B1, G3 |
| [14-sar-system-activity-and-historical-metrics.md](SC03-CPU-Memory-and-System-Activity-Monitoring/14-sar-system-activity-and-historical-metrics.md) | B1, G3 |
| [15-iostat-device-latency-utilization-and-throughput.md](SC04-Storage-IO-Open-Files-and-File-Descriptors/15-iostat-device-latency-utilization-and-throughput.md) | A2, B2, G4 |
| [16-iotop-and-per-process-disk-io.md](SC04-Storage-IO-Open-Files-and-File-Descriptors/16-iotop-and-per-process-disk-io.md) | B2, G4 |
| [18-lsof-open-files-deleted-files-and-descriptors.md](SC04-Storage-IO-Open-Files-and-File-Descriptors/18-lsof-open-files-deleted-files-and-descriptors.md) | A3, B2, G4 |
| [19-proc-pid-fd-and-file-descriptor-exhaustion.md](SC04-Storage-IO-Open-Files-and-File-Descriptors/19-proc-pid-fd-and-file-descriptor-exhaustion.md) | A3, B2, C-T2, G4 |
| [17-lsblk-lspci-lsusb-and-hardware-inventory.md](SC05-Hardware-Inventory-Kernel-Errors-and-Device-Health/17-lsblk-lspci-lsusb-and-hardware-inventory.md) | B3, G5 |
| [26-dmesg-journalctl-kernel-and-hardware-errors.md](SC05-Hardware-Inventory-Kernel-Errors-and-Device-Health/26-dmesg-journalctl-kernel-and-hardware-errors.md) | B3, G5 |
| [27-sensors-temperature-and-thermal-throttling-awareness.md](SC05-Hardware-Inventory-Kernel-Errors-and-Device-Health/27-sensors-temperature-and-thermal-throttling-awareness.md) | B3/B4, G5 |
| [28-smartctl-nvme-smart-log-and-drive-health-awareness.md](SC05-Hardware-Inventory-Kernel-Errors-and-Device-Health/28-smartctl-nvme-smart-log-and-drive-health-awareness.md) | B3, G5 |
| [20-strace-system-call-tracing-on-owned-processes.md](SC06-System-Call-Tracing-Profiling-and-NUMA/20-strace-system-call-tracing-on-owned-processes.md) | B3, C-L05, G6 |
| [21-time-real-user-system-and-repeatable-measurements.md](SC06-System-Call-Tracing-Profiling-and-NUMA/21-time-real-user-system-and-repeatable-measurements.md) | A2, B3, G6 |
| [22-perf-stat-and-hardware-counter-awareness.md](SC06-System-Call-Tracing-Profiling-and-NUMA/22-perf-stat-and-hardware-counter-awareness.md) | A2, B3, G6 |
| [23-numactl-lstopo-and-numa-locality-awareness.md](SC06-System-Call-Tracing-Profiling-and-NUMA/23-numactl-lstopo-and-numa-locality-awareness.md) | B3/B4, G6 |
| [24-cgroup-resource-limits-cpu-memory-and-oom-events.md](SC07-Resource-Limits-and-Pressure-Monitoring/24-cgroup-resource-limits-cpu-memory-and-oom-events.md) | A4, B2, C-T1, G7 |
| [25-proc-pressure-cpu-memory-io-and-pressure-stall-information.md](SC07-Resource-Limits-and-Pressure-Monitoring/25-proc-pressure-cpu-memory-io-and-pressure-stall-information.md) | A4, B2, G7 |
| [29-nvidia-smi-gpu-inventory-utilization-memory-and-temperature.md](SC08-GPU-Monitoring-and-Accelerator-Compatibility/29-nvidia-smi-gpu-inventory-utilization-memory-and-temperature.md) | A4, B4, G8 |
| [30-nvidia-smi-processes-query-gpu-and-sampling.md](SC08-GPU-Monitoring-and-Accelerator-Compatibility/30-nvidia-smi-processes-query-gpu-and-sampling.md) | B4, G8 |
| [31-nvidia-smi-topology-and-gpu-interconnect-awareness.md](SC08-GPU-Monitoring-and-Accelerator-Compatibility/31-nvidia-smi-topology-and-gpu-interconnect-awareness.md) | B4, G8 |
| [32-rocm-smi-amd-smi-and-vendor-specific-gpu-tool-awareness.md](SC08-GPU-Monitoring-and-Accelerator-Compatibility/32-rocm-smi-amd-smi-and-vendor-specific-gpu-tool-awareness.md) | B4, G8 |
| [33-gpu-driver-runtime-compatibility-and-device-visibility.md](SC08-GPU-Monitoring-and-Accelerator-Compatibility/33-gpu-driver-runtime-compatibility-and-device-visibility.md) | A4, B4, G8 |
| [34-cpu-bound-memory-bound-io-bound-and-network-bound-workloads.md](SC09-Resource-Bottlenecks-and-Process-Failure-Diagnosis/34-cpu-bound-memory-bound-io-bound-and-network-bound-workloads.md) | A1, B1/B2/B4, D-I, G9 |
| [35-out-of-memory-swap-thrashing-and-memory-leak-symptoms.md](SC09-Resource-Bottlenecks-and-Process-Failure-Diagnosis/35-out-of-memory-swap-thrashing-and-memory-leak-symptoms.md) | A3, B2, D-I, G9 |
| [36-disk-full-inode-full-and-deleted-open-file-incidents.md](SC09-Resource-Bottlenecks-and-Process-Failure-Diagnosis/36-disk-full-inode-full-and-deleted-open-file-incidents.md) | A3, B2, G9 |
| [37-high-load-low-cpu-and-blocked-io-diagnosis.md](SC09-Resource-Bottlenecks-and-Process-Failure-Diagnosis/37-high-load-low-cpu-and-blocked-io-diagnosis.md) | B1/B2, D-I, G9 |
| [38-stuck-processes-zombies-orphans-and-signal-diagnosis.md](SC09-Resource-Bottlenecks-and-Process-Failure-Diagnosis/38-stuck-processes-zombies-orphans-and-signal-diagnosis.md) | A3, B1, G9 |
| [39-permission-denied-path-not-found-and-executable-errors.md](SC10-Application-Network-and-Service-Troubleshooting/39-permission-denied-path-not-found-and-executable-errors.md) | B5, C-T3, G10 |
| [40-port-conflicts-dns-failures-and-connection-timeouts.md](SC10-Application-Network-and-Service-Troubleshooting/40-port-conflicts-dns-failures-and-connection-timeouts.md) | B5, C-T3, D-I, G10 |
| [41-systemd-failed-service-and-log-correlated-troubleshooting.md](SC10-Application-Network-and-Service-Troubleshooting/41-systemd-failed-service-and-log-correlated-troubleshooting.md) | B5, C-L07, G10 |
| [42-training-job-slowdown-gpu-starvation-and-data-loading-bottlenecks.md](SC11-ML-Training-and-AI-Inference-Performance/42-training-job-slowdown-gpu-starvation-and-data-loading-bottlenecks.md) | A5, B4, D-P02, G11 |
| [43-inference-latency-throughput-and-resource-saturation-basics.md](SC11-ML-Training-and-AI-Inference-Performance/43-inference-latency-throughput-and-resource-saturation-basics.md) | A5, B5, D-P03, G11 |
| [44-controlled-benchmarking-with-fio-and-stress-ng-awareness.md](SC12-Controlled-Benchmarking-Incident-Response-and-Recovery/44-controlled-benchmarking-with-fio-and-stress-ng-awareness.md) | B3, G12 |
| [45-incident-triage-hypothesis-evidence-and-root-cause-analysis.md](SC12-Controlled-Benchmarking-Incident-Response-and-Recovery/45-incident-triage-hypothesis-evidence-and-root-cause-analysis.md) | B5, D-I, G12 |
| [46-safe-remediation-rollback-verification-and-postmortems.md](SC12-Controlled-Benchmarking-Incident-Response-and-Recovery/46-safe-remediation-rollback-verification-and-postmortems.md) | C-T3, D-I, G12 |

**Next learning action:** complete only the assessments for which admission and prerequisites are satisfied. Keep the unfilled scorecard until you have real evidence. Review failed or pending requirements before progressing.
