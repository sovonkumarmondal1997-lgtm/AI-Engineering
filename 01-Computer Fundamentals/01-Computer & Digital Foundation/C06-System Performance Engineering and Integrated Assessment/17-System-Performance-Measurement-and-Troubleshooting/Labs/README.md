# Module 17 — Laboratory orientation, safety and evidence guide

## 1. Laboratory purpose and learning objectives

| Curriculum level | Original name |
|---|---|
| Discipline | `01-Computer Fundamentals/` |
| Stage | `01-Computer & Digital Foundation/` (Stage 0) |
| Category | `C06-System Performance Engineering and Integrated Assessment/` |
| Module | `17-System-Performance-Measurement-and-Troubleshooting/` |
| Current file | `Labs/README.md` |
| Expected effort | 4–6 active hours for the complete laboratory phase, including independent practice; remediation may take longer |
| Required expenditure | None |
| Mandatory environment | Supplied synthetic incident evidence; paper, calculator or an existing private plain-text workspace |

The theoretical lessons taught you how to interpret performance measurements and reason about possible resource constraints. The laboratory phase teaches you how to combine those skills into a structured investigation.

You are not being asked to make a computer slow, repair a production service or demonstrate a hardware benchmark. You are learning to interpret supplied evidence, make reproducible calculations, distinguish competing explanations, recognize missing information and decide when an investigation must stop or be escalated.

By the end of the laboratory phase, you should be able to:

- Describe an affected workload, expected behavior and observed symptoms using appropriate latency, throughput and error metrics.
- Calculate comparable CPU, memory, storage and network metrics with correct units, time intervals and denominators.
- Interpret GPU information when supplied, or explicitly record that it is unavailable.
- Align synthetic logs and measurement windows without assuming that nearby timestamps establish causation.
- Distinguish resource capacity, utilization, saturation, pressure and bottlenecks.
- Develop alternative diagnostic hypotheses, predictions and disconfirming evidence.
- Design a safe minimal comparison using supplied replay evidence, without deliberately inducing a fault.
- Evaluate supplied recovery data against predefined criteria and distinguish numeric recovery from verified correctness and safety.
- Produce a privacy-safe, reproducible evidence dossier and an actionable escalation summary.

The core laboratory path demonstrates **analysis of supplied synthetic evidence**. It does not certify live system measurement, real incident remediation, operational ownership or mastery of a monitoring tool.

## 2. Laboratory files and study sequence

The original directory is preserved:

```text
Labs/
├── 01-diagnose-a-supplied-cpu-memory-disk-and-network-incident-guided-lab.md
├── 02-independent-practice-and-evidence.md
└── README.md
```

Follow this learning sequence rather than alphabetical directory order:

| Order | File | Responsibility |
|---:|---|---|
| 1 | `README.md` | Readiness, authorization, tool selection, safety boundaries, evidence requirements and completion rules. |
| 2 | `01-diagnose-a-supplied-cpu-memory-disk-and-network-incident-guided-lab.md` | Guided Case G: document-processing pipeline slowdown, integrated resource analysis, minimal supplied replay and recovery checks. An optional tiny benchmark provides a bridge to Lesson 11. |
| 3 | `02-independent-practice-and-evidence.md` | Independent Case I: investigation under incomplete evidence, two targeted evidence requests, safe reproduction planning, calculations and handoff. |

The guided and independent files contain their own complete supplied fixtures and instructions. Keep the original case data unchanged. Do not look at their worked solutions until you have made your own attempt. This orientation document deliberately does not reproduce those solutions.

After the laboratory phase, read `../Projects/README.md` and `../Projects/project-acceptance-criteria.md` before attempting the independent project. Laboratory completion is a prerequisite for the project, not a substitute for it. Do not claim that the project or module is complete merely because the laboratory guide has been read.

Suggested time allocation within the 4–6 hour laboratory estimate: orientation and readiness 30–45 minutes; guided case 90–135 minutes; independent case and mini-exercises 90–135 minutes; evidence review and corrections 30–45 minutes. Optional observations may be omitted. These are planning estimates, not time limits on learning or mandatory benchmark durations.

## 3. Admission requirements and readiness checkpoint

Complete theoretical Lessons 01–13 before starting the guided investigation. Review the module README and the relevant prerequisite concepts if you have a gap.

| Lesson | Required laboratory capability |
|---|---|
| 01 — Latency, throughput, capacity and utilization | Define successful throughput, error population, latency, queueing and utilization. |
| 02 — Time units, clock frequency and data rates | Convert milliseconds, seconds, bits, bytes, MB and MiB correctly. |
| 03 — Workload classification | Distinguish plausible CPU, memory, storage and network constraints from proven bottlenecks. |
| 04 — CPU metrics | Explain CPU time, logical CPUs, aggregate utilization, load and effective entitlement. |
| 05 — Memory metrics | Distinguish available memory, cache, occupied swap, paging activity and pressure. |
| 06 — Storage metrics | Explain filesystem capacity, IOPS, throughput, await and outstanding I/O. |
| 07 — Network and GPU metrics | Interpret RX/TX rates, interface counters, remote timing, GPU activity and memory occupancy. |
| 08 — Computational performance | Distinguish operation count, arithmetic rate and matching theoretical peak. |
| 09 — Roofline | Compute an operational intensity and modeled ceiling with a declared boundary. |
| 10 — Amdahl's Law | Calculate fixed-workload speedup without treating it as throughput scaling. |
| 11 — Benchmarking | Preserve raw samples and distinguish cold, warm, matched and confounded comparisons. |
| 12 — Diagnostic reasoning | Construct timelines, testable hypotheses and minimal safe comparisons. |
| 13 — Safe troubleshooting | Explain authorization, hard stops, recovery verification and escalation. |

### 3.1 Short readiness exercise

Answer before reading the check below. These small values are new **SUPPLIED-SYNTHETIC** practice examples; they are not Case G or Case I.

1. Convert 1,500 ms to seconds, 8 MiB to bytes, and 32 MB in 0.5 s to MB/s and Mb/s.
2. A service completes 200 requests in 10 s, including 10 failed completions. Calculate successful throughput and completion-based error fraction.
3. Four logical CPU slots are available for 5 s. A workload consumes 8 CPU-seconds. Calculate the fraction of the specified aggregate CPU-time budget used.
4. A device completes 250 operations/s of 8 KiB each. Calculate throughput in MiB/s. If mean response time for those same operations is 8 ms, estimate mean outstanding requests under a stable matched-scope assumption.
5. A system has little free memory but substantial available memory and no evidence of active paging. Can you conclude it is memory-starved? Explain.
6. What is the difference between a hypothesis and a verified cause? Give an example of a finding that would weaken a proposed storage bottleneck.
7. A monitoring tool is missing, a GPU is absent, or a tool asks for administrator access. What is the correct laboratory decision?
8. A real system develops write errors and unexpected slowdown while you are observing it. What should you do before continuing the worksheet?

<details>
<summary>Readiness check — open only after your attempt</summary>

1. 1.5 s; 8 × 1,048,576 = 8,388,608 B; 32/0.5 = 64 MB/s, or 64 × 8 = 512 Mb/s.
2. (200 − 10)/10 = 19 successful requests/s; 10/200 × 100 = 5%. Nonfailed completions are a proxy for correct outputs here.
3. Available resource-time = 4 × 5 = 20 CPU-seconds; 8/20 × 100 = 40%. This is a resource-time fraction, not proof of effective computational capacity or host-wide utilization by all tasks.
4. 250 × 8 = 2,000 KiB/s = 1.953125 MiB/s; mean outstanding requests ≈ 250 × 0.008 = 2. This is queue-plus-service concurrency, not necessarily waiting-only queue length.
5. No. Check available memory, pressure, active paging and workload progress; cache may be reclaimable.
6. A hypothesis is a testable candidate explanation. A verified cause requires sufficient evidence of the mechanism and consideration of alternatives. Normal, correctly attributed device response times while the application waits on a remote stage would weaken a device-latency hypothesis.
7. Record the relevant optional evidence as UNKNOWN or not collected and continue with the supplied route. Do not install tools, elevate privileges or procure hardware for this exercise.
8. Stop the optional observation, avoid unauthorized changes and further risky collection, and escalate promptly to the responsible owner. Retain only already authorized privacy-safe evidence. Do not delay escalation to complete a worksheet.

</details>

Before proceeding, correct all arithmetic or conceptual errors and reattempt the affected items. Safety and evidence integrity must be understood without prompting. If a gap remains, revisit the corresponding lesson and repeat with different numbers. This is an admission checkpoint, not the final module assessment.

## 4. Tools, environment and resource requirements

### 4.1 Mandatory core — no hardware purchase or installation

| Item | Requirement |
|---|---|
| Supplied case tables and logs | Read the relevant guided or independent laboratory file. |
| Paper or existing plain-text editor | Record a worksheet, hypotheses, calculations and handoff. |
| Ordinary calculator | Optional aid for arithmetic; manual calculation is sufficient. |
| Workspace | Use paper or the private scratch workspace established in Module 00; never use a production repository or unrelated work directory. |
| Network / cloud | No connection, API, external target, subscription or cloud provisioning is necessary for the exercises. |
| Hardware | No minimum CPU, RAM, disk or GPU specification beyond safely reading the learning material; a paper route is sufficient. |
| Permissions | No administrator, root, remote login or special diagnostic privileges required. |

Once the learning files are available, the core route can be completed offline. No programming knowledge or installed Python is required for the assessed incident analysis.

### 4.2 Optional complementary route

Only if an existing, healthy, owned or explicitly authorized device is available may you observe ordinary idle or existing normal activity using a built-in monitoring display or an already installed permitted command. This is supplemental practice in reading metric labels, not an experiment to recreate the synthetic incident.

Do not purchase a GPU, increase RAM, create a VM, enable WSL, install Linux, change drivers or deploy a service to satisfy this guide. If your current environment differs from a table entry, use the supplied data instead. Even a perfectly normal idle snapshot is a valid optional observation; there is no requirement to find an interesting symptom.

## 5. Evidence routes and safety contract

### 5.1 Route selection

```text
Read lessons and complete readiness check
                  |
                  v
        Route A: supplied evidence
          (mandatory for everyone)
                  |
        Guided G -> Independent I
                  |
                  +---- Optional Route B only if safe,
                  |     available and explicitly authorized
                  |     -> separate read-only record
                  v
       Review the core evidence dossier
                  |
           Laboratory completion
```

**Route A — mandatory, hardware-free:** read supplied synthetic tables and logs, preserve original inputs, compute derived metrics, build a timeline, form hypotheses, evaluate a paper replay, write limitations and produce an escalation decision. All learners complete this route.

**Route B — optional, complementary:** use the platform guide in Section 6 for brief observations. Live data belongs in a separate record with its own scope and time. Do not substitute live data for any supplied case row or compare it as though the machines and workloads were identical. Mark optional work not attempted when skipped. Missing optional evidence does not block Route A.

### 5.2 Before any optional observation

- Confirm the device is yours to inspect or that the responsible owner has explicitly authorized the exact observation. A managed or shared device requires owner permission even for local observation; use the synthetic route instead if there is any uncertainty.
- Confirm ordinary operation is stable: no unusual slowdown, thermal warning, low-battery concern, suspected security issue, disk write failure or current service incident. Do not deliberately test available headroom by consuming resources.
- Use standard user privileges and an existing tool whose basic behavior you understand. If a command, display, driver or permission is missing, skip it.
- Check that the selected metric belongs to the intended device, process, guest, container or interface. Do not inspect unrelated users, systems or logs.
- Prepare a private note with a synthetic device alias and a plan for which aggregate fields you will record. Do not record raw identifiers or screenshots.
- Plan at most 30 seconds for one observation session, and at most three such sessions across the **entire module**, including earlier lesson observations. Do not restart the allowance for each lab or resource. If no observation allowance remains, use Route A only.

Observe only already-existing ordinary activity; do not launch an artificial workload for monitoring. A single reading may be enough for learning a metric definition. Stop at the time limit, sooner if anything is abnormal. A display can report a historical average longer than 30 seconds; record that metric window separately from your short viewing time. This contract limits collection activity, not the duration of the supplied fictional windows.

The later guided file includes a separately bounded, optional tiny timing demonstration using an already available Python 3 interpreter. It is not part of Route B's ordinary-activity observation procedure, not an incident reproduction, and not required. Follow its own prerequisites and stop limits only when you reach it; do not increase the workload or run extra trials here. The synthetic timing arrays from Lesson 11 are the fallback.

### 5.3 Prohibited actions

Do not perform any of the following for this module:

- Elevate to administrator/root, install software, drivers or packages, or enable new monitoring infrastructure.
- Provision cloud resources, use paid services, deploy applications, log into remote machines, contact external endpoints, generate network traffic for testing, or capture packets.
- Deliberately saturate CPU, memory, storage, GPU or network resources; run stress tests; induce OOM; fill disks; flush caches or change swap.
- Modify quotas, affinity, firmware, clock speeds, power settings, network settings, system configuration or security controls.
- Kill unrelated processes, restart services, delete files, change permissions, or attempt live remediation, rollback or recovery.
- Open unrelated work files, collect real personal logs, copy credentials or disclose sensitive monitoring output.

Do not treat a command's availability, a high utilization reading or a plausible hypothesis as authorization to intervene. In this module, interventions and recovery checks are paper plans or supplied replays only.

### 5.4 Hard stops and escalation

| Condition | Required decision |
|---|---|
| Authorization unclear, access denied or elevated privileges requested | Stop the optional activity; use Route A. Seek owner guidance if appropriate, never bypass restrictions. |
| Required tool absent, unsupported metric or benign command error | Mark the field UNKNOWN; stop that optional check. Do not install or repair tools for this lab. |
| Unexpected persistent slowdown, abnormal heat, instability or battery constraint | End the optional session; prioritize device and personal safety, and contact appropriate support if a real problem remains. |
| Suspected data loss, corruption, disk write error or genuine service impact | Stop the learning investigation; notify the responsible system/data owner promptly. Do not attempt a repair. |
| Suspected security incident or exposed credentials/personal data | Stop collection; do not copy or share the material. Notify the appropriate authorized security or privacy owner. |
| Scope cannot be identified or collection becomes expensive/risky | End observation and report its limitations. Use supplied evidence. |

If an observation tool stalls, close or interrupt only the learning tool itself if safe; do not terminate unrelated processes. Do not continue collecting merely to fill a table. Never delay a real escalation to complete the exercise. Preserve only already authorized, safe information; handling sensitive incident evidence is the responsible owner's decision.

## 6. Optional cross-platform monitoring reference

This is a selection guide, not a mandatory command sequence. Choose only one or two necessary readings within the remaining module observation allowance. Each listed tool is conditional on availability, compatibility and authorization; its actual metric names and behavior depend on the installed version.

| Resource | Windows — existing GUI | Linux — already available | macOS — existing GUI |
|---|---|---|---|
| CPU | Task Manager → Performance → CPU; Resource Monitor CPU. Record metric name and displayed logical processor count if available. | `uptime`, `top` (quit with `q`), `vmstat 1 3`. | Activity Monitor → CPU; Window → CPU History if available. |
| Memory | Task Manager → Performance → Memory (Available, Committed); Resource Monitor memory/fault fields. | `free -h`, `vmstat 1 3`, `cat /proc/pressure/memory` if supported. | Activity Monitor → Memory; Memory Pressure, swap used, compressed memory as displayed. |
| Storage | Task Manager → Performance → Disk; Resource Monitor Disk; existing File Explorer capacity view for authorized local storage. | `df -h` only if all queried filesystems are safe, authorized and local; otherwise a scoped `df -h .` in a known local scratch directory, or skip. `iostat -x 1 3` only if installed. | Activity Monitor → Disk; Finder's existing local storage capacity view. |
| Network | Task Manager network adapter view or Resource Monitor Network; record aggregate counters only. | `ip -s link` only on a permitted system; prefer `ip -s link show dev <interface>` with the authorized interface substituted. | Activity Monitor → Network; aggregate sent/received information. |
| GPU | Task Manager → Performance → GPU, if supported; record the engine label and memory field. | `nvidia-smi` or `amd-smi metric` only for already available, supported and approved devices/drivers; skip if initialization or access could affect the system. | Activity Monitor → Window → GPU History, if supported. |

For Windows and macOS, open only the existing GUI you need, inspect the relevant aggregate view and close the observation when finished. Do not change update frequency, enable extra counters or inspect process details belonging to others. On Linux, the listed commands are examples for ordinary user-level reading only. Do not use `sudo`, background loops, output redirection to log files, interactive process-management actions or alternative flags that change settings. `top` can modify or signal processes through other controls; use it only to view and quit. `ip` and GPU utilities also have management functions; do not use those functions.

### 6.1 What the metrics do and do not mean

| Reading | What to record | Important limitation |
|---|---|---|
| CPU activity | Aggregate or per-logical-CPU percentage; scope and interval | A host-wide average may hide a busy serial thread or a constrained guest. Tool normalization can differ. |
| Linux load average | 1-, 5-, 15-minute load values from `uptime` or `top` | Smoothed runnable and uninterruptible task demand, not CPU percentage. Do not divide by core count and treat it as measured utilization. |
| `vmstat 1 3` | Selected CPU or paging fields and exact reported units | The initial rate report usually covers time since boot; later reports use the requested interval. Process and memory state fields have their own sampling semantics. Do not average all rows as three equivalent interval samples. |
| `free -h` | Total, free, available and swap fields as reported | Available memory is an estimate, not a guaranteed allocation. Swap occupied is not swap activity. Human-readable units may be rounded. |
| Memory PSI | `some`/`full`, avg10/60/300 or cumulative time, with units and scope | Stalled time is not RAM occupancy; historical averages are not necessarily the current viewing interval. The file may be absent. |
| Windows Memory / macOS Memory | Exact available, commit, pressure, compression or swap labels as shown | Windows committed virtual memory is not physical residency; macOS memory pressure is not the Linux PSI metric. Hard faults need not be page-file reads. |
| Filesystem capacity | Total, used and available for the intended local filesystem | Filesystem allocation and reserved space differ from disk I/O speed. Do not assume available equals total minus used in every filesystem. |
| `iostat -x 1 3` | Device scope, IOPS, throughput, await, `aqu-sz`, `%util` where supported | First report usually covers since boot; subsequent reports describe intervals. Await includes queueing and service; device busy fraction is not the fraction of peak throughput used on a parallel SSD. |
| Network counters | RX/TX bytes or rates, interval, direction, errors/drops if shown | Cumulative counters need matched snapshots and elapsed time. Interface drops do not measure complete path loss; no external probes are needed. |
| GPU activity / memory | Device or engine scope, busy percentage and used/total memory | NVIDIA's device-memory access activity is different from VRAM occupancy; AMD, Windows and macOS have their own definitions. Busy time does not measure FLOP/s. |

For example, WSL and VM readings describe the environment exposed to their tools, which may differ from the host and from actual resource entitlement. Some container-visible metrics can reflect host-level accounting; do not assume every reading is isolated to the container. Record the known scope or UNKNOWN.

### 6.2 Bounded observation procedure

1. Select one authorized metric that you can explain using the preceding lessons. Write down its units, expected scope and the question you want to answer.
2. Confirm the pre-observation checklist and remaining time allowance. If any condition fails, record the reason and skip.
3. Open the existing display or run one listed command once. For `top`, exit with `q` within the allowed window. For `vmstat 1 3` or `iostat -x 1 3`, the count bounds the reports; stop sooner if anything is abnormal. If a command takes unexpectedly long, stop safely and use supplied data.
4. Note exact tool and version when known, OS version, alias, scope, displayed units, sample time with timezone and actual measurement interval or averaging window. No version discovery requiring installation, elevated privileges or system changes is needed.
5. Record only the authorized aggregate value. If you only have one instantaneous reading, label it a point observation; if it is a historical average, name that averaging window. Do not call a single value a trend. For two cumulative counter snapshots, use the actual elapsed interval; if continuity is uncertain or the counter decreases unexpectedly, the derived rate is UNKNOWN until semantics are resolved.
6. Close the observation tool. Add a limitation and interpretation. Do not extrapolate an idle observation to a real application workload or claim a system is healthy in every respect.

There is no expected numeric output for a real device. If a monitor shows an unavailable metric, a missing sensor, `N/A`, a permissions error, or a blank field, do not guess the number or record zero. You can complete the entire assessed route without any local measurements.

## 7. Evidence integrity and recording standards

An engineering report must allow another reader to distinguish what was measured, what was supplied, what was calculated, and what remains uncertain.

| Evidence label | Meaning and use |
|---|---|
| OBSERVED | A value actually collected in an authorized environment. Record tool, scope, units, time and measurement interval. An observed value alone is not a verified explanation. |
| SUPPLIED-SYNTHETIC | Fictional metrics, log entries or replay data provided by the learning material. These are not outputs of a real experiment. |
| CALCULATED | A derived result computed from named inputs using a stated formula. Its validity depends on the inputs and assumptions. |
| ESTIMATED | An approximate prediction, resource requirement or modeled result with stated assumptions and uncertainty. |
| SPECIFICATION | Manufacturer-published or standardized value with the exact relevant variant and provenance. It is not a measurement of achieved workload performance. |
| UNKNOWN | Information not collected, inaccessible, unsupported, ambiguous or insufficiently defined. It must not be replaced with zero. |

A calculation from synthetic inputs should be labeled `CALCULATED from SUPPLIED-SYNTHETIC`, not OBSERVED. If you use a published benchmark during later learning, identify it explicitly as a published result with its workload and methodology, not your own measurement. A theoretical ceiling, an expected program output, an illustrative command output, a proposed hypothesis and a verified real result must also remain distinct; use the applicable label and explanatory qualifier. An expected result is not evidence of successful execution.

Use a separate record for each metric or derived result; grouping metrics is acceptable only if the scope, time window, units and provenance remain explicit.

### 7.1 Reusable evidence worksheet

Copy this template into your private learning notes or use paper. It is a worksheet, not an additional file in the original module tree.

```text
Record ID:
Case / device alias:
Evidence label:
Input provenance (fixture section/row or actual permitted tool):
Timestamp and timezone:
Measurement start/end, duration or averaging window:
Observation time if different from measurement time:
OS / tool / version (if applicable and known):
Scope (application / process / host / guest / container / device / interface):
Workload and expected output:
Metric name and definition:
Raw value and unit:
Denominator / population / counter direction:
Calculation and derived unit (if applicable):
Result correctness status and supporting evidence:
Interpretation:
Alternative explanation or counterevidence:
Limitations / UNKNOWN fields:
Safe next check and responsible owner (if needed):
Privacy check:
```

Use the case's stated fictional UTC time and window for supplied records; if an actual calendar date is not supplied, write `fictional exercise day; calendar date UNKNOWN`. Do not add today's date as if the supplied incident happened today. Separately record the date on which you did the exercise if helpful.

### 7.2 Worked evidence-recording example

All inputs below are **SUPPLIED-SYNTHETIC**, created solely to demonstrate how to record a metric. This is not one of the assessed incident fixtures.

A fictional service completes 120 requests, including 6 failed completions, in a ten-second window. Input and output semantic validation details are not supplied. A nonfailed completion is used as a proxy for successful work in this example.

1. Total completion rate = 120 / 10 s = 12 requests/s.
2. Successful completions = 120 − 6 = 114.
3. Successful throughput = 114 / 10 s = 11.4 successful requests/s.
4. Completion-based error fraction = 6 / 120 × 100 = 5%.

The same inputs support both a count and a rate; neither establishes the limiting resource. The number of arriving requests is not supplied, so an arrival-based error fraction or end backlog cannot be computed from these values alone.

Example worksheet entry:

| Field | Entry |
|---|---|
| Record ID | EX-01 |
| Alias | orientation-example |
| Label | CALCULATED from SUPPLIED-SYNTHETIC |
| Provenance | Section 7.2 example, completion and failure counts |
| Window | Fictional 09:00:00–09:00:10 UTC; date UNKNOWN; duration 10 s |
| Scope | Application completion boundary |
| OS / tool / version | Not applicable — fictional numbers, calculator arithmetic |
| Metric | Successful throughput (nonfailed completions per second) |
| Raw inputs | 120 total completions, 6 failed completions, 10 s |
| Calculation | (120 − 6) / 10 s = 11.4 successful requests/s |
| Correctness | Nonfailed completion proxy; semantic correctness UNKNOWN |
| Interpretation | 11.4 nonfailed completions per second in the declared window |
| Limitation | No baseline, arrivals, resource metrics or verified output quality; no bottleneck conclusion |
| Next evidence | Matched baseline and resource data from the fictional application owner, if provided |
| Privacy | Synthetic alias and aggregates only |

### 7.3 Preserve inputs and protect sensitive data

- Keep the supplied fixture values and log snippets unchanged. Make derived calculations and interpretations in separate columns or notes. If you identify an inconsistency in the fixture, preserve it, flag it and do not silently repair it.
- Save only privacy-safe, authorized aggregates from optional real observations. Do not retain or share raw screenshots, process lists, device serial numbers, UUIDs, MAC/IP addresses, usernames, hostnames, local paths, customer/project names, request bodies, credentials or tokens.
- Do not copy secrets even temporarily into learning notes. If unexpected sensitive data appears, stop collection and follow the applicable escalation rule. Use harmless aliases for permitted records; do not alter original operational logs.
- Keep paper or notes private. Do not publish telemetry to a repository, paste service or messaging platform merely to prove completion. Do not submit files from real work environments.
- Write only in the approved private learning space. At the end close observation tools and retain only the minimal intended evidence. No live system cleanup or deletion is required for this module. If an accidental change or write has occurred, report it to the responsible owner instead of attempting to conceal or undo it without permission.

## 8. Shared calculation and metric interpretation reference

Use the following concise reference during the guided case, then attempt the independent exercises without it. These are formulas from the earlier lessons, not a replacement for their explanations. Assume denominators are positive, inputs have compatible scopes, and the same work and population are being compared. A missing or invalid denominator produces UNKNOWN, not zero or an invented ratio.

| Quantity | Formula | Important condition |
|---|---|---|
| Successful throughput | (total completions − failed completions) / elapsed s | Failures included in total; success proxy only where declared. |
| Completion error fraction (%) | failed completions / total completions × 100 | Not the same as a fraction of arrivals. |
| End backlog | initial outstanding + arrivals − completions − other exits | All exits accounted for once; do not assume initial backlog or cancellations are zero unless supplied. |
| Aggregate CPU time fraction (%) | busy CPU-seconds / (logical CPU slots × elapsed s) × 100 | Same scope and available-time denominator; quota-relative calculations may use a different budget. |
| Available memory fraction (%) | available RAM / total RAM × 100 | Same memory scope and units; not guaranteed allocation headroom. |
| Swap transfer volume | mean swap rate × elapsed s | Rate applies to the window; do not equate transfer volume with occupied swap. |
| Storage throughput | completed IOPS × mean operation bytes | Same operation population, interval and byte accounting. |
| Mean outstanding I/O (approx.) | IOPS × mean response time in s | Stable, matched queue-plus-service scope; not a general instantaneous queue prediction. |
| Nominal filesystem used fraction (%) | used / total × 100 | Simple supplied accounting; real filesystem tools may use other denominators/reservations. |
| Interface rate | (new cumulative bytes − old cumulative bytes) / elapsed s | Same counter and scope, valid continuity; convert to bits/s by ×8. |
| Nominal directional link-rate fraction (%) | directional rate in bits/s / nominal link rate in bits/s × 100 | Not an exact wire-utilization measurement; overhead and accounting differ. |
| GPU memory occupancy (%) | used / total GPU memory × 100 | Same device/partition and memory type; not kernel activity or arithmetic efficiency. |
| Relative latency change (%) | (incident latency − baseline latency) / baseline latency × 100 | Compare the same latency statistic, population and workload. |
| Latency ratio | incident latency / baseline latency | A larger value indicates a longer duration. |
| Fixed-workload speedup | baseline time / candidate time | Equivalent correct work and timing boundaries. |
| Time reduction (%) | (baseline time − candidate time) / baseline time × 100 | Negative means slowdown, not improvement. |
| Arithmetic rate | floating-point operation count / elapsed s | State operation convention, precision and completed-work timing. |
| Roofline ceiling | min(compute peak, sustainable bandwidth × operational intensity) | Matched precision and traffic boundary; modeled upper bound, not measured performance. |
| Amdahl ideal speedup | 1 / [(1 − f) + f/N] | Fixed work; f is baseline accelerated fraction, N is ideal acceleration factor, no added overhead. |
| Benchmark mean / median / range | sum / count; middle sorted value (average middle pair if even); max − min | Preserve all valid raw samples and separate warmup; small samples do not establish significance. |

Useful unit relationships: 1 s = 1,000 ms; 1 B = 8 bits; 1 MB = 1,000,000 B; 1 MiB = 1,048,576 B; 1 GiB = 1,024 MiB; 1 Gb/s = 1,000 Mb/s. Match decimal and binary units before dividing or comparing. Preserve unrounded intermediate values and report an appropriate number of significant digits. Percentiles describe a stated population using a defined estimator; a supplied p95 summary cannot generally be recomputed from a count or a mean. Do not average p95s from separate populations to produce a combined percentile.

## 9. Investigation workflow for the two laboratory files

Use the same evidence-driven workflow for both cases, but do not carry Case G's conclusion into Case I. The cases are distinct fictional systems with their own scopes, intervals and data.

```text
Declare scope and safety
          |
Define expected behavior and symptoms
          |
Preserve supplied inputs -> normalize units and compute metrics
          |
Build chronology and resource map
          |
Propose competing hypotheses -> state predictions and falsifiers
          |
Evaluate matched evidence and counterevidence
          |
Plan a minimal safe comparison or request missing evidence
          |
Evaluate supplied recovery only if evidence is available
          |
Document supported conclusion, limitations and escalation
```

### 9.1 Guided investigation — Case G

The guided file supplies a fictional document-processing slowdown, with a baseline, incident and recovery replay. It will provide the system context, exact metrics, logs and acceptance thresholds. Use the following process when you reach it:

1. Declare that the case is synthetic, and map its application, CPU, memory, storage, network and optional GPU stages.
2. Describe impact using nonfailed completions, errors, p95 latency and backlog under the case's accounting assumptions.
3. Compute all required metrics and show the source row, formula, denominator, units and result. Distinguish the application boundary from device and host boundaries.
4. Align the supplied configuration and diagnostic events with their corresponding measurement windows. Distinguish end-of-window averaged readings from window-wide rates.
5. Write competing CPU, memory, storage and network hypotheses with predictions and disconfirming evidence. Assess GPU signals as appropriate. Look for upstream mechanisms and downstream effects rather than simply naming the busiest component.
6. Before reading the recovery answer, predict what the supplied matched replay would show under your favored explanation. Do not try to induce the incident on real hardware.
7. Compare recovery data against the stated thresholds. A numeric pass does not prove semantic correctness or absence of hidden safety problems. Report the remaining limitations.
8. Read the worked guidance after your attempt; correct mistakes explicitly and explain why each changed conclusion is better supported.

### 9.2 Independent investigation — Case I

The independent file supplies a different case with incomplete evidence. Perform the calculations and diagnostic reasoning yourself before consulting its answer guidance. Your dossier must include at least two competing hypotheses and a falsifier or disconfirming observation for each; request exactly two safe next pieces of evidence, specifying the responsible owner, scope, relevant window and the question each would answer. Build a paper-only minimal reproduction plan using synthetic timed stages; do not contact an external endpoint.

Also complete the independent mini-exercises involving stage acceleration, Roofline, benchmark variation, cross-platform metric distinctions and evidence recording. An appropriately unresolved diagnosis is an acceptable and expected outcome when evidence is insufficient. Do not invent missing remote timing or GPU values or infer them from Case G.

### 9.3 Hypothesis and handoff worksheet

For each candidate explanation, write a row in the following table. Predictions must be specific enough that contrary evidence could weaken the explanation. Evidence may support a mediator without proving the initiating cause.

| Hypothesis and proposed mechanism | Evidence supporting | Evidence against / missing | Predicted observation | Safe discriminating check and owner | Confidence / limitations |
|---|---|---|---|---|---|
| Your candidate 1 | | | | | |
| Your candidate 2 | | | | | |
| Additional candidate if relevant | | | | | |

A handoff should be brief, precise and privacy-safe. Use this structure in one paragraph or a compact report:

```text
Case alias and time window:
Expected behavior and measured impact (with evidence labels):
Best-supported mechanism and alternative hypotheses:
Key supporting and conflicting evidence:
What cannot yet be established:
Actions not taken / authorization boundaries:
Requested next evidence and responsible owner:
Recovery verification status and criteria (where supplied):
Escalation decision and remaining risk:
```

When the case provides recovery data, state the result of each individual criterion and the overall outcome. If an essential correctness or safety condition is UNKNOWN, do not mark full recovery accepted solely because all numerical thresholds pass. If any mandatory numeric criterion fails, state that the numeric recovery contract is not met. If the case has no recovery data, record recovery as UNKNOWN or not assessed. All real actions remain outside this module.

## 10. Completion criteria and mastery gate

Keep a single private evidence dossier or equivalent paper notes covering both cases. There is no requirement to add files to the original curriculum tree or share real telemetry.

### 10.1 Required completion evidence

- [ ] All theoretical Lessons 01–13 studied and admission checkpoint corrected and passed.
- [ ] Route A declared; relevant safety and authorization rules understood.
- [ ] Original Case G and Case I fixture inputs preserved and annotated without changes.
- [ ] All required guided calculations and interpretations completed, including timeline, competing hypotheses, supplied replay and conditional recovery assessment.
- [ ] Independent Case I calculations, competing hypotheses and falsifiers, exactly two targeted evidence requests, paper-only reproduction plan and one-paragraph handoff completed before consulting the answer guidance.
- [ ] Independent mini-exercises completed with correct units and reasoning.
- [ ] Every conclusion linked to supporting evidence and stated limitations; missing or unsupported data labeled UNKNOWN.
- [ ] Diagnostic and mathematical errors corrected; revised answers and reasoning independently checked.
- [ ] All safety, privacy, authorization and evidence-integrity requirements satisfied.
- [ ] Optional route status explicitly recorded as not attempted, completed within limits, or stopped with reason; any optional evidence kept separate and sanitized.

### 10.2 Self-review and remediation

| If you have difficulty with... | Revisit |
|---|---|
| Units, denominators or goodput | Lessons 01–02 |
| Classification or overconfident bottleneck conclusions | Lessons 03–07 |
| Arithmetic throughput, modeled ceilings and speedup | Lessons 08–10 |
| Matched comparisons or timing variation | Lesson 11 |
| Timelines, hypotheses and counterevidence | Lesson 12 |
| Authorization, stop decisions, conditional recovery or handoff | Lesson 13 |

For each incorrect calculation, preserve the original attempt, identify the error, recompute from the original inputs and verify the units. For a reasoning error, explain which evidence was missing or contradictory and revise the claim. For a safety or integrity violation, do not mark the attempt complete; stop any unsafe activity, report it to the appropriate owner when necessary, revisit the relevant rule and repeat the paper-based task safely. Do not award completion to an unsafe or fabricated result even if the arithmetic is correct.

A learner who has used only supplied evidence can pass the laboratory phase. A learner who observed a real device but did not complete both supplied cases cannot pass the core phase. Completion depends on the evidence and reasoning you produce, not the number of tools you use or the amount of time you spend. No optional live tool, GPU, benchmark or paid resource is a gate.

### 10.3 Exit explanation

Before declaring the laboratory phase complete, explain aloud or in writing, without copying the worked solutions:

- Why a high CPU load or disk busy fraction alone cannot establish the initiating bottleneck.
- Why low network throughput does not rule out a remote dependency problem.
- Why paging activity differs from swap occupancy and why GPU memory occupancy differs from compute activity.
- Why a supplied replay can support a mechanism without verifying a real production cause.
- Why passing numeric recovery thresholds is insufficient when correctness or safety remains unverified.
- When and to whom you would escalate instead of attempting remediation.

If you cannot answer any of these, revisit the relevant lesson or case and repeat the explanation. Record your result honestly in your private learning notes. The final module mastery check and project acceptance rubric remain separate subsequent requirements.

## 11. Handoff to the next laboratory file

After completing the orientation and readiness checkpoint, begin:

`01-diagnose-a-supplied-cpu-memory-disk-and-network-incident-guided-lab.md`

Bring your private worksheet, calculator if desired, understanding of the metric definitions, and the safety contract. Do not start optional system monitoring until you satisfy every applicable precondition. The supplied incident is sufficient for completing the mandatory learning objectives.
