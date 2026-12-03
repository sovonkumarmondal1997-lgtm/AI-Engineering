# Guided laboratory — Diagnose a supplied CPU, memory, disk and network incident

| Curriculum level | Original name |
|---|---|
| Discipline | `01-Computer Fundamentals/` |
| Stage | `01-Computer & Digital Foundation/` (Stage 0) |
| Category | `C06-System Performance Engineering and Integrated Assessment/` |
| Module | `17-System-Performance-Measurement-and-Troubleshooting/` |
| Current file | `Labs/01-diagnose-a-supplied-cpu-memory-disk-and-network-incident-guided-lab.md` |
| Required route | Case G — supplied synthetic evidence |
| Suggested effort | 90–135 minutes; take additional time for correction if needed |
| Required expenditure | None |

## 1. Laboratory objectives and prerequisites

A document-processing pipeline has slowed down. Your task is to determine what the supplied evidence supports, what it does not support, and which safe follow-up checks would distinguish competing explanations. You will not repair a real computer or recreate the slowdown on your own device.

By the end, you should be able to:

- Describe application impact using successful throughput, failed-completion fraction, latency and unfinished work.
- Normalize CPU, memory, disk, network and GPU metrics using the correct units and accounting boundaries.
- Explain why CPU load may rise when CPU utilization falls, why active paging matters more than occupied swap alone, and why high disk throughput can coexist with worse latency.
- Identify and rank four plausible diagnostic hypotheses, including evidence that would weaken each hypothesis.
- Design a paper-only minimal reproduction and evaluate the supplied recovery replay using predeclared thresholds.
- Produce a redacted, reproducible technical evidence dossier and an owner-directed escalation summary.

Complete Lessons 01–13 and `Labs/README.md` first. You need arithmetic, percentages, unit conversion, an understanding of process states, virtual memory, I/O queues, interface counters, GPU activity and the distinction between observations and hypotheses. Revisit the relevant lesson if any of these are unfamiliar. No programming, paid cloud account or dedicated GPU is required for the core route.

### 1.1 Readiness checkpoint

Answer before proceeding:

1. If 100 requests complete and five fail, how many are nonfailed? What is the failed-completion fraction?
2. Four logical CPUs are visible for 10 seconds. What is the aggregate CPU-time denominator?
3. Convert 40 ms to seconds, 16 KiB to bytes, and 1 Gb/s to decimal Mb/s.
4. Can Linux load average above four prove that four CPUs are fully busy? Can a zero interface-drop counter prove that no packet was lost anywhere?
5. If a replay passes three performance thresholds but output correctness is unknown, can you approve full recovery?

**Readiness answers:** 95 and 5%; 40 CPU-seconds; 0.040 s, 16,384 B and 1,000 Mb/s; no to both claims; no, acceptance remains conditional. If you cannot explain why, revisit Lessons 01, 02, 04, 07 and 13 before starting.

## 2. Environment, practical safety and evidence integrity

Use paper, a calculator or an existing private text editor. Copy the supplied fixture into your notes unchanged and keep derived quantities separate. Use the case alias `lab-G`, not a real hostname. The original dataset in this file is the source of all required calculations.

**Route A (mandatory):** the entire incident investigation is performed on the supplied table and logs. All timestamps are fictional UTC times. No actual incident, live diagnosis or real remediation is implied.

**Route B (optional):** if you still have an observation allowance under `Labs/README.md`, observe ordinary activity on a healthy owned or explicitly authorized system. Use only existing tools; observe for at most 30 seconds per session and at most three sessions across the entire module, including prior lesson observations. Stop early if the device is slow, hot, unstable, battery-constrained, managed without permission or already under distress. Optional observations are separate from Case G and never substitute for it. The tiny optional benchmark in Section 10 is a separate bounded teaching activity, not a workload to run during monitoring.

| Platform | Examples of existing optional read-only tools | Important boundary |
|---|---|---|
| Linux | `uptime`, `top` (quit with `q`), `free -h`, `vmstat 1 3`, `df -h`, `iostat -x 1 3`, `ip -s link`, `cat /proc/pressure/memory` | Use only installed tools and supported metrics; first reports of interval tools may represent since-boot values. |
| Windows | Task Manager, Resource Monitor, existing File Explorer capacity view | Record the exact counter/engine and scope; hard faults are not necessarily swap-file reads. |
| macOS | Activity Monitor CPU, Memory, Disk, Network and GPU History if supported; Finder storage view | Memory Pressure is not Linux PSI; record the actual displayed metric. |
| Supported GPU | Existing `nvidia-smi`, `amd-smi metric` or existing OS GPU view | Tool definitions, sampling and device support differ; do not infer FLOP/s from busy time. |

No need to run every tool. If an existing tool is unavailable, record UNKNOWN and continue with the supplied dataset. No administrator/root access, software installation, network probes, packet capture, remote login, cloud provisioning, process termination, cache clearing, swap changes, disk filling, security changes, stress tests, system configuration changes, or deliberately induced memory exhaustion. Never allocate the fictional 19 GiB working set. Do not make changes even if you believe you have identified the cause. Do not copy real customer logs or personal information. If a real incident or possible data loss arises, stop and notify the responsible owner rather than attempting this exercise on the affected system.

Evidence labels used throughout:

| Label | Meaning |
|---|---|
| SUPPLIED-SYNTHETIC | Fictional fixture data or log supplied for the lab. |
| CALCULATED | Arithmetic derived from named inputs; inherits their limitations. |
| ESTIMATED | Approximation with explicit assumptions. |
| SPECIFICATION | Published or stated resource specification; not measured throughput. In this case the hardware description is itself fictional. |
| OBSERVED | Actual result from an authorized optional activity, with provenance. |
| UNKNOWN | Missing, unavailable or insufficiently supported. Never silently replace with zero. |

Use a private scratch workspace. Save only sanitized evidence. Remove account names, IP addresses, tokens, credentials, customer identifiers, sensitive paths and request contents before sharing anything. If you create a local note or optional script, remove only your own known temporary file when appropriate; no deletion of existing work or logs is part of this lab.

## 3. System context and supplied fixture

### 3.1 Conceptual pipeline architecture

The drawing represents possible dependencies, not an actual instrumented topology. Stages may overlap across requests. The optional remote call and GPU path need not occur for every item; their per-request frequency and exact ordering are not supplied.

```text
Synthetic arrivals (100 requests/s on average)
           |
           v
    Application admission / queue
           |
           v
     Local working-set read <----> RAM / file cache
           |                           |
           |                     reclaim / paging
           |                           |
           |                     backing UNKNOWN
           |                           |
           +---- monitored SSD <------+  possible relationship only
           v
     CPU preprocessing ---> optional GPU work
           |
           +---- optional remote dependency (via NIC)
           v
     Application completion / failure / timeout
           |
           v
     Goodput, failed-completion fraction, p95 latency
```

The monitored SSD may serve file reads and other I/O. The supplied data do not establish which device backs swap, or how much I/O belongs to this pipeline. Do not treat the diagram's possible paging-to-SSD path as observed fact.

### 3.2 Original supplied incident data (unchanged)

#### Scenario G — document-processing pipeline slowdown

Fictional workstation/service alias `lab-G`; no real customers, real logs or actual service. A small pipeline receives synthetic input, reads a local working set, preprocesses it, and optionally sends an item to a remote dependency. Workload and data size are fixed across windows. The following are designed as **SUPPLIED-SYNTHETIC** summaries of three separate 60-second observation windows; there is no claim that a real tool produced them. All timestamps are UTC, within an imaginary exercise day. CPU capacity is 4 logical CPU slots without quota in the fixture. Storage is a fictional parallel SSD. NIC is 1 Gb/s full-duplex. Memory and disk values refer to the same host. Successful throughput is counted at the application boundary. In these fixtures, nonfailed completions are used as a proxy for correct completions; semantic correctness beyond the supplied failure counts is not verified. p95 is supplied as a summary; raw individual request latencies are unavailable and p95 cannot be recomputed. Error counts are included in completions; arrivals are 6,000 per window. Each window begins with no outstanding work, no dropped/canceled arrivals outside completions, and backlog equals arrivals minus total completions at the end. The windows are independent replay snapshots, not an uninterrupted queue timeline.

| Metric / scope | Baseline 10:00–10:01 | Incident 10:05–10:06 | Recovery replay 10:10–10:11 |
|---|---:|---:|---:|
| Total completions / application | 5,940 | 3,660 | 5,880 |
| Failed completions / application | 30 | 180 | 30 |
| p95 successful request latency / ms | 100 | 550 | 115 |
| CPU busy resource-seconds / 60 s | 132 | 108 | 135 |
| Per-logical-CPU busy % | 60,55,50,55 | 50,45,40,45 | 60,60,55,50 |
| Linux-style 1-min load (end of window) | 1.4 | 6.2 | 1.6 |
| Runnable tasks (typical sample) | 1 | 1 | 1 |
| Uninterruptible tasks (typical sample) | 0 | 5 | 0 |
| RAM total / GiB | 16 | 16 | 16 |
| RAM available / GiB | 6 | 0.4 | 5.5 |
| Swap occupied / GiB | 0.5 | 2.5 | 1.1 |
| Swap-out / MiB/s (window mean) | 0 | 30 | 0 |
| Swap-in / MiB/s (window mean) | 0 | 18 | 0 |
| Memory PSI some avg10 (end) / % | 0.1 | 28 | 0.3 |
| Disk used / decimal GB (500 GB volume) | 250 | 252 | 252 |
| Disk IOPS / all I/O | 100 | 600 | 110 |
| Disk mean operation size / KiB | 16 | 16 | 16 |
| Disk await / ms | 2 | 40 | 3 |
| Disk queue avg / requests (same scope) | 0.2 | 24 | 0.33 |
| NIC RX bytes delta / MB | 240 | 180 | 235 |
| NIC TX bytes delta / MB | 60 | 45 | 59 |
| NIC reported drop delta | 0 | 0 | 0 |
| Remote dependency median response / ms | 20 | 21 | 20 |
| GPU busy / % | 20 | 8 | 20 |
| GPU memory / GiB | 4 of 8 | 4 of 8 | 4 of 8 |

The PSI and load columns are end-of-window summaries with their own averaging semantics. They are aligned to the overall case but not identical 60-second averages. The average device queue approximates IOPS × await under an assumed locally stable device accounting window; the application backlog can grow separately. The remote dependency metric is median only; it does not rule out a remote tail issue.

Supplied synthetic event extracts:

```text
10:00:12Z case=G stage=read outcome=ok
10:04:50Z case=G event=fixture_config variant=B working_set_gib=19
10:05:08Z case=G stage=read outcome=slow
10:05:14Z case=G event=memory_reclaim warning=active
10:05:25Z case=G stage=preprocess outcome=waiting_for_input
10:05:38Z case=G stage=request outcome=timeout
10:09:50Z case=G event=fixture_config variant=A working_set_gib=9
10:10:15Z case=G stage=read outcome=ok
```

These are fictional sanitized labels. A working set request is not necessarily equal to resident physical bytes; the log records the intended fixture working-set size. No service has been changed.


### 3.3 Read the fixture before calculating

Use B0 for baseline, B1 for incident and R for recovery replay in your worksheet. Do not confuse B1 (the window alias) with variant B (the supplied configuration). The baseline log does not explicitly state its variant; its metrics are the reference. The supplied replay explicitly returns to variant A. Do not invent a missing baseline configuration log.

| Quantity | Scope and interpretation |
|---|---|
| Arrivals, completions and errors | Application boundary; independent 60-second windows. Failed completions are part of total completions. |
| p95 | Successful requests only; supplied summary, raw latencies UNKNOWN. |
| CPU busy time | Four equal logical CPU slots in the fictional host; no quota. CPU-seconds, not seconds of a particular request. |
| Load and task samples | Linux-style smoothed load at end of window and typical task-state snapshots; not identical window means. |
| RAM available, occupied swap | Host-level capacity-related values; do not infer a specific process's memory. |
| Swap transfer rates | Host-level mean in MiB/s; physical backing and per-device attribution UNKNOWN. |
| PSI some avg10 | Recent percentage of time with at least one task stalled for memory; not percentage of RAM occupied and not a 60-second mean. |
| Disk | Monitored device I/O rates/latency/queue and volume capacity; do not conflate these with application queues. |
| NIC | Per-interface directional byte deltas; drop delta is not end-to-end loss. |
| Remote response | Median only; population, tail and individual request timings not supplied. |
| GPU | Busy-time-like activity and memory occupancy; exact sampling and achieved computation not supplied. |

A central skill in this laboratory is respecting these boundaries. A matching time window does not automatically give you matching measurement scope.

## 4. Guided investigation — steps 1–3: impact, normalization and timeline

Do the tasks in this section yourself before opening the worked solution in Section 8. Work one metric group at a time. If the arithmetic is new, use the method, not the final answers, and record your substitutions.

### 4.1 Step 1 — Describe the application impact

Define expected behavior using the baseline, not a universal performance threshold. Separate these four questions:

- How many requests complete successfully per second?
- How often does a completion indicate failure?
- How long do successful requests take near the slow end of the distribution?
- How much work is still outstanding at the end of the window?

Let A be arrivals, C total completions, F failed completions, T duration in seconds, and S nonfailed completions. Under the supplied accounting contract:

$$S=C-F$$
$$Q_{good}=S/T$$
$$e_{completion}=100F/C$$
$$L_{end}=A-C$$

Goodput is a proxy for correct work here, not an independently validated output-quality metric. The completion-based error fraction excludes unfinished arrivals from its denominator. The end backlog formula is valid because each supplied window starts empty and no arrivals disappear outside completions. It cannot be used unchanged in an arbitrary real system with cancellations, dropped admissions or prior outstanding work.

**Small training example (not Case G):** 120 arrivals, 110 completions, 10 failures, 10 s. Nonfailed completions = 110−10 = 100. Goodput = 100/10 = 10/s. Failed-completion fraction = 10/110 × 100 ≈ 9.09%. End backlog = 120−110 = 10 requests. Dividing failures by arrivals answers a different question.

For Case G, calculate the arrival rate, completed rate, successful count, goodput, error fraction and end backlog for all three windows. Then compare incident and baseline goodput and p95:

$$\text{Goodput decline}=100(Q_0-Q_1)/Q_0$$
$$\text{Latency ratio}=p95_1/p95_0$$
$$\text{Latency increase}=100(p95_1-p95_0)/p95_0$$

The p95 comparison concerns the same named metric but not necessarily the same successful-request population: failures and unfinished work change the population. You cannot recompute a percentile or infer maximum latency from the supplied p95.

Write a two-sentence problem statement with units and time window. Do not use a proposed cause as the problem statement. For example, "Goodput fell and successful-request tail latency rose" is a symptom; "the CPU failed" is an unverified cause claim.

### 4.2 Step 2a — Normalize CPU evidence

The four logical CPUs provide 4 × 60 = 240 available logical CPU-seconds per window under the simplified capacity assumption. Use:

$$U=100\times\frac{\text{busy CPU-seconds}}{4\times60}$$

A resource-second means one logical CPU available for one second. It is not a fixed amount of useful arithmetic and does not imply four independent physical cores. Cross-check the result against the arithmetic mean of the four per-logical-CPU busy percentages; the windows and denominators match in this fixture.

Record load and typical runnable/uninterruptible task samples beside utilization. Linux-style load tracks runnable and uninterruptible tasks as a smoothed count, not as a percentage. An uninterruptible task may be waiting on I/O or another kernel condition; its presence does not identify a particular disk. A typical sample is not a complete time series. Ask whether there is evidence of a serial CPU constraint, CPU entitlement loss or blocked work. The fixture declares no quota, but does not supply per-thread timings or detailed CPU scheduling histories.

### 4.3 Step 2b — Normalize memory and paging evidence

Calculate available fraction as available RAM / total RAM × 100. This is a capacity/headroom indicator, not the percentage of memory bandwidth available. Available RAM is an estimate of memory that can be used under the OS's accounting rules, not a guaranteed allocation budget.

For each interval, multiply swap-in/out rate (MiB/s) by 60 seconds to estimate transferred volume (MiB). The rate is a window mean, so the product represents the volume under the supplied rate definition, subject to rounding. Do not add the transferred bytes to occupied swap as if they were all unique allocations. A page may be moved more than once; slots can be reused, and the snapshots have independent starting states.

Read memory PSI `some avg10` separately from RAM occupancy. In a Linux-style PSI interpretation, `some` reflects time with at least one task stalled for the resource; `avg10` is a recent trend over the nominal ten-second time scale. It is not valid to multiply an end-of-window avg10 by the full 60 seconds to obtain total stall time. Cumulative stall-counter deltas would be needed for that calculation.

Compare available memory, active paging, the reclaim log and application impact. A large working-set request may raise demand for resident memory, but is not itself a measurement of resident bytes. A working-set increase is not evidence of a memory leak without matched workload and allocation histories.

### 4.4 Step 2c — Normalize storage evidence

Calculate these separate quantities:

$$\text{Capacity occupancy}=100\times\frac{\text{used GB}}{500\text{ GB}}$$
$$\text{Device throughput (MiB/s)}=\frac{\text{IOPS}\times\text{mean KiB/op}}{1024}$$
$$\text{Mean outstanding I/O}\approx\text{IOPS}\times\frac{\text{await ms}}{1000}$$

The final relationship is a Little's Law approximation for a locally stable queue-plus-service system with consistent operation counts, latency and scope. It includes requests being served as well as queued, not merely waiting requests. It is not a formula for application backlog. `await` includes wait and service duration in the Linux-style metric used by the fixture.

For each window calculate capacity occupancy, nominal unused GB, throughput and mean outstanding requests. Compare your last result to the supplied queue average. Explain why increased IOPS and throughput do not necessarily mean the application is faster. The disk may be doing more work on behalf of the operating system, and individual requests may wait longer.

**Scope integrity checkpoint:** also calculate total incident device traffic in MiB over the window. Compare it with the incident total swap-in plus swap-out volume. Do not assume that host swap traffic equals measured SSD traffic. If the totals cannot fit a one-device explanation, preserve the fixture and request clarification rather than silently changing the input.

### 4.5 Step 2d — Normalize network and GPU evidence

For each window calculate directional RX and TX rates in decimal MB/s, convert to Mb/s by multiplying by eight, and calculate the RX nominal line-rate fraction as RX Mb/s / 1,000 Mb/s × 100. The stated full-duplex link can carry traffic in both directions; do not add them and compare with one direction's nominal line rate. Interface bytes may not include all wire overhead, so a rate fraction is not an exact wire-utilization measurement.

The zero reported drop deltas indicate only that the supplied interface counter did not increase. They do not exclude retransmissions, loss elsewhere, remote waiting, congestion bursts or application timeouts. A remote median of 20 or 21 ms does not establish its p95 or p99.

Calculate GPU memory occupancy as 4/8 × 100. Compare GPU busy percentage across windows. GPU busy time describes activity, not how many arithmetic operations completed per second. Occupied GPU memory does not establish GPU memory bandwidth saturation. Ask whether a fall in GPU activity could be a consequence of insufficient input rather than an accelerator fault.

### 4.6 Step 3 — Establish chronological evidence

Copy the original eight log lines unchanged. Create a chronology with time, component/event, interpretation, evidence class and limitation. Include the beginning and end of each measurement window. Use the supplied UTC time convention; no real calendar date is available.

```text
10:00--10:01 baseline
        ... interval gap ...
10:04:50 variant B declared (working_set_gib=19)
10:05--10:06 incident
   + read slow
   + reclaim warning
   + preprocessing waiting for input
   + request timeout
        ... interval gap ...
10:09:50 variant A declared (working_set_gib=9)
10:10--10:11 recovery replay
```

Notice that the logged slow read occurs before the reclaim warning. A warning may be emitted after an underlying condition begins. This ordering neither proves nor disproves a causal chain from pressure to I/O delay. Do not invent a reclaim start time or reconstruct a per-request trace from aggregate data.

## 5. Guided investigation — steps 4–5: competing hypotheses and evidence

A hypothesis is a proposed mechanism that could explain the observed symptom. A prediction states what evidence should be present if the mechanism is important. A falsifier is an observation that would weaken or contradict the explanation. Neither a high percentage nor a log line is enough on its own.

Before reading Section 8, complete the following table. Use the named hypotheses rather than changing the problem into a single-resource diagnosis.

| ID | Hypothesis | Your supporting evidence | Your contrary or missing evidence | Prediction | Observation that would weaken it |
|---|---|---|---|---|---|
| H1 | Working-set growth → memory pressure → paging/reclaim-related contention → slow read path → input starvation | | | | |
| H2 | Independent disk queue or device problem | | | | |
| H3 | Serial CPU execution bottleneck | | | | |
| H4 | Network or remote-dependency delay | | | | |

Explain these distinctions in your own words:

- **CPU:** the aggregate busy fraction falls, but the load increases. Is the increased load necessarily runnable work?
- **Memory:** available memory, swap transfer rates and PSI provide different evidence. Which signal measures stall time? Which measures occupancy?
- **Storage:** capacity is not close to full under the stated accounting, yet `await` and outstanding I/O rise. Can both statements be true?
- **Network:** low interface traffic and unchanged median remote latency do not rule out tail delays.
- **GPU:** unchanged memory occupancy with lower busy time may follow a stalled upstream stage.

Use a causal sketch with question marks on unverified links:

```text
Variant B working-set request
       ? -> higher memory demand / reclaim / paging
                   ? -> I/O or read-path contention
                                ? -> delayed CPU input
                                          ? -> lower GPU activity
                                                     ? -> timeouts / slow service
```

Each question mark requires evidence of attribution or controlled comparison. The CPU, memory, disk, NIC and GPU metrics are context for the application outcome, not five independently verified failures. You may rank two plausible constraints as interacting without asserting which one initiated the incident.

## 6. Guided investigation — steps 6–7: minimal reproduction and decision

### 6.1 Paper-only controlled comparison

Do not execute a real workload. The smallest comparison specified by the roadmap is a pair of supplied variants under matched request arrivals and data shape. Variant B requests a 19 GiB working set; variant A requests 9 GiB. The change concerns the requested working set, not the document input size or the number of arrivals. It may affect caching or behavior, so actual output correctness still needs verification.

| Comparison item | Keep fixed or vary? |
|---|---|
| Arrival count and measurement length | Fixed: 6,000 per 60-second window |
| Input data shape and expected result contract | Fixed by exercise intent; actual semantic correctness UNKNOWN |
| Hardware and scope | Fixed fictional host and device context |
| Working-set request | Varied: B = 19 GiB, A = 9 GiB |
| Other software, background work, cache history | Would be controlled in a real experiment; full metadata not supplied |
| Output measures | Goodput, failed-completion fraction, p95, memory stall/paging, disk queue/latency, CPU and GPU activity |

Write your predicted direction of change for each measure under H1 before examining the replay column in detail. Since the source table contains the recovery values, treat this as a learning exercise in predeclaring predictions, not a blinded experimental design. The fixture is a single supplied replay comparison, not a replicated causal experiment.

For a hypothetical future authorized real investigation, describe what would be kept equal, how correctness and resource headroom would be assessed, how a stop condition would be triggered and who owns the system. No execution, live configuration adjustment or stress testing is authorized here.

### 6.2 Safe next evidence requests

Select the smallest set of evidence that could change your conclusion. Ask the responsible owner to provide sanitized, already-available, aligned data rather than collecting them yourself on production systems.

| Owner | Evidence request | What it would distinguish |
|---|---|---|
| Application/host owner | Per-process resident-memory trends, fault rates, stage timing and queue/wait data in baseline/incident/replay | Whether working-set demand and input waits belong to the affected process rather than unrelated work. |
| Storage/platform owner | Device identities, swap backing and attributed I/O (read/write operation sizes, latency and queue) over matched intervals | Whether swap traffic is on the measured SSD and whether disk contention is independent or mediated by memory. |
| Dependency/network owner | Aligned remote response distribution, timeout population and transport counters | Whether remote tail or transport behavior explains part of the symptom despite a stable median. |

Do not prescribe a real remediation. A paper recommendation may ask an owner to evaluate a bounded, approved return to an appropriate configuration after assessing correctness, side effects and rollback criteria. The actual operation is outside the learner's scope.

## 7. Guided investigation — steps 8–9: recovery verification and reporting

### 7.1 Predeclared classroom recovery contract

These criteria are fixed by the roadmap for Case G. They are not universal service-level objectives and must not be adjusted after seeing the result.

| Criterion | Requirement | How to check |
|---|---|---|
| Successful throughput | At least 95% of baseline | Multiply baseline goodput by 0.95, compare replay goodput. |
| Successful-request p95 | At most 120% of baseline | Multiply baseline p95 by 1.20, compare replay p95. |
| Failed-completion fraction | At most 1% | Divide failed completions by total completions and multiply by 100. |
| Correctness and safety | No new safety or correctness issue | Need output validation and appropriate safety/regression evidence; incomplete in fixture. |

Use PASS, FAIL or UNKNOWN separately for each criterion. A numeric PASS means only that the numeric threshold is met. Full recovery acceptance requires all required checks to be supported. The number of unfinished requests and resource-health signals are additional context; do not invent new mandatory numeric thresholds after reading the data.

If one required criterion fails, numeric recovery fails. If all numeric criteria pass but a required correctness or safety check is UNKNOWN, the overall acceptance remains conditional/pending. This is different from claiming that recovery failed, or that a root cause was verified.

### 7.2 Dossier structure

Write a single private report using the following headings. There is no requirement to add another file to the module's curriculum tree.

```text
Case: lab-G
Evidence route: SUPPLIED-SYNTHETIC
Analyst date: [your actual date; distinct from fictional UTC logs]
Scope / authorization / no real intervention:
System context and conceptual resource map:
Expected behavior / symptom / impact:
Original fixture (unchanged) or precise location within this lab:
Derived metric table and calculation trace:
Chronology and clock / sampling limitations:
H1-H4 predictions, supporting and contradictory evidence:
Ranked hypothesis and confidence boundaries:
Paper minimal reproduction plan / predicted directions:
Device and swap accounting limitation:
Recovery criteria, results and overall acceptance:
Missing evidence, requested owners and next checks:
Escalation boundary / actions not taken:
Self-review, corrected errors and remaining uncertainty:
```

For an individual metric, record its alias, evidence label, metric name, units, input values, formula, window, scope, result, rounding and limitation. For example, a calculated value must identify its supplied input, not be described as output of a tool. Store optional real observations in a separate clearly labeled section. Do not mix them with the fictional baseline or use them to claim recovery.

---

## 8. Worked solution — read only after your attempt

<details>
<summary>Open the worked Case G analysis and answer guidance</summary>

### 8.1 Application outcomes

Arrival rate in each window is 6,000/60 = 100 requests/s. Applying the same formulas gives:

| Metric | Baseline | Incident | Recovery replay |
|---|---:|---:|---:|
| Nonfailed completions | 5,910 | 3,480 | 5,850 |
| Total completion rate / s | 99 | 61 | 98 |
| Goodput proxy / s | 98.5 | 58 | 97.5 |
| Failed-completion fraction / % | 0.5051 | 4.9180 | 0.5102 |
| End backlog / requests | 60 | 2,340 | 120 |
| Successful-request p95 / ms (supplied) | 100 | 550 | 115 |

Incident arithmetic trace: 3,660−180 = 3,480 nonfailed completions. Goodput = 3,480/60 = 58/s. Failed fraction = 180/3,660 × 100 ≈ 4.9180%. Backlog = 6,000−3,660 = 2,340. Do not use 180/6,000 as the completion-based error fraction; that is a different denominator.

Incident goodput decline = (98.5−58)/98.5 × 100 ≈ 41.12%. Incident p95 ratio = 550/100 = 5.5×; increase = (550−100)/100 × 100 = 450%. Failure fraction rises by approximately 4.413 percentage points, not 4.413% relative. Replay goodput = 97.5/98.5 × 100 ≈ 98.98% of baseline. The replay still ends with 120 outstanding requests, compared with 60 in baseline. Full recovery should not be inferred from goodput alone.

```text
Goodput proxy (nonfailed requests/s; ~5/s per #)
Baseline   98.5 | ####################
Incident   58.0 | ############
Replay     97.5 | ####################

Successful-request p95 (ms; ~25 ms per #)
Baseline  100   | ####
Incident  550   | ######################
Replay    115   | #####
```

The bars are rounded illustrations; use the exact labels for calculations. Different quantities have separate scales. No raw latency samples or verified correct document outputs are provided.

A suitable impact statement: During the fictional 10:05–10:06 UTC window, successful throughput fell from 98.5 to 58 requests/s, the successful-request p95 increased from 100 to 550 ms, and the end backlog grew from 60 to 2,340 relative to the independent baseline. Failed completions rose to approximately 4.918% of completed requests, under identical supplied arrival counts; the cause remains a hypothesis.

### 8.2 CPU evidence

Available CPU-time denominator = 240 CPU-seconds. Baseline 132/240 × 100 = 55%; incident 108/240 × 100 = 45%; replay 135/240 × 100 = 56.25%.

| Check | Baseline | Incident | Replay |
|---|---:|---:|---:|
| Aggregate busy fraction / % | 55 | 45 | 56.25 |
| Mean of per-logical-CPU busy percentages | 55 | 45 | 56.25 |
| Load (supplied end value) | 1.4 | 6.2 | 1.6 |
| Runnable tasks (typical) | 1 | 1 | 1 |
| Uninterruptible tasks (typical) | 0 | 5 | 0 |

The CPU percentages are internally consistent. The incident's load above four accompanies more uninterruptible tasks and lower aggregate CPU activity. This pattern is compatible with blocking, not a proof of insufficient CPU capacity. It does not exclude short CPU bursts, per-thread limits or contention not captured by the supplied averages. No per-thread series or CPU wait attribution is supplied.

### 8.3 Memory evidence

| Derived quantity | Baseline | Incident | Replay |
|---|---:|---:|---:|
| Available RAM fraction / % | 37.5 | 2.5 | 34.375 |
| Swap-out volume / MiB | 0 | 1,800 | 0 |
| Swap-in volume / MiB | 0 | 1,080 | 0 |
| Combined swap transfer volume / MiB | 0 | 2,880 | 0 |

Incident available fraction = 0.4/16 × 100 = 2.5%. Incident swap-out = 30 MiB/s × 60 s = 1,800 MiB; swap-in = 18 × 60 = 1,080 MiB. Their combined volume is not a measurement of uniquely swapped memory. The reported occupied swap goes from 0.5 to 2.5 GiB in independent windows, which must not be treated as a continuous balance equation. During the replay there is still 1.1 GiB occupied swap but zero supplied swap-in/out rate. This shows why occupied swap alone cannot establish active thrashing.

The incident memory PSI `some avg10` rises to 28%, consistent with substantial recent memory-related stalls. It is not a measure of 28% of RAM, 28% of requests, or 16.8 seconds of stall in the full 60-second window. The working-set request of 19 GiB exceeds the fictional physical RAM capacity of 16 GiB, but the request is not actual resident memory. These signals jointly support investigating memory pressure and reclaim.

### 8.4 Storage evidence and accounting boundary

| Derived quantity | Baseline | Incident | Replay |
|---|---:|---:|---:|
| Nominal volume occupancy / % | 50 | 50.4 | 50.4 |
| Nominal unused capacity / GB | 250 | 248 | 248 |
| Throughput / KiB/s | 1,600 | 9,600 | 1,760 |
| Throughput / MiB/s | 1.5625 | 9.375 | 1.71875 |
| Transferred volume in 60 s / MiB | 93.75 | 562.5 | 103.125 |
| Approx. mean outstanding I/O / requests | 0.2 | 24 | 0.33 |

Incident throughput = 600 I/O/s × 16 KiB/I/O = 9,600 KiB/s = 9.375 MiB/s. Device throughput rises sixfold relative to baseline; mean `await` rises from 2 to 40 ms (20×). Under the fixture's locally stable device accounting assumption, outstanding I/O ≈ 600 × 0.040 = 24 requests. This matches the supplied queue average; the application end backlog of 2,340 is a separate quantity and cannot be equated with this average. The nominal free volume calculation does not account for filesystem reservations or metadata.

**Important accounting limitation:** the incident host swap rates imply 2,880 MiB of combined transfer in 60 seconds, whereas the monitored SSD's total I/O estimate is only 562.5 MiB. A direct same-device, same-byte, uncompressed accounting explanation in which all swap transfers pass through this measured device would be inconsistent with these totals (2,880 > 562.5). The source specifies a common host but not the swap backing device or transformation/accounting boundary. Other backing devices, compression or a scope difference are possibilities, not established facts. The fixture is retained unchanged. Request device identity, swap backing and aligned I/O attribution from the owner. The memory-pressure hypothesis remains supported by the stall, paging and replay pattern, but it is not valid to claim the monitored SSD's extra I/O is entirely or conclusively caused by swap. If an instructor intended the device to include all swap I/O under identical accounting, this part of the fixture would need clarification or authorized correction.

Capacity near 50% does not establish healthy I/O performance. No vendor specification or measured maximum SSD throughput is supplied; do not calculate saturation relative to a fabricated peak. Higher queueing and read-path delays are the meaningful symptoms.

### 8.5 Network and GPU evidence

| Derived quantity | Baseline | Incident | Replay |
|---|---:|---:|---:|
| RX / MB/s | 4 | 3 | 3.9167 |
| TX / MB/s | 1 | 0.75 | 0.9833 |
| RX / Mb/s | 32 | 24 | 31.3333 |
| TX / Mb/s | 8 | 6 | 7.8667 |
| RX nominal link fraction / % | 3.2 | 2.4 | 3.1333 |
| GPU memory occupancy / % | 50 | 50 | 50 |

Incident RX = 180 MB / 60 s = 3 MB/s = 24 Mb/s; nominal RX fraction = 24/1,000 × 100 = 2.4%. TX = 45/60 = 0.75 MB/s = 6 Mb/s. The remote median changes only from 20 to 21 ms, while the reported interface drops remain zero. This weakens a simple sustained link-bandwidth saturation explanation but does not rule out remote tail latency, local transport issues or retries. GPU memory occupancy = 4/8 × 100 = 50%; GPU busy falls from 20% to 8% (12 percentage points). It is plausible that upstream waits starve the GPU, but there is no device execution trace or per-request stage association to establish this.

### 8.6 Timeline with provenance

| Fictional UTC time | Supplied observation | Safe interpretation / limitation |
|---|---|---|
| 10:00:12 | Read outcome ok | A normal read is reported in baseline, not proof all reads succeed. |
| 10:04:50 | Variant B, working_set_gib=19 | Configuration label precedes incident; requested size not resident size. |
| 10:05:08 | Read outcome slow | Read-path symptom; exact device and duration absent. |
| 10:05:14 | Memory reclaim warning | Reclaim reported active; actual onset not supplied. |
| 10:05:25 | Preprocessing waiting for input | Supports input delay hypothesis; dependency identity not traced. |
| 10:05:38 | Request timeout | Failure symptom; timeout threshold and cause not given. |
| 10:09:50 | Variant A, working_set_gib=9 | Replay configuration label; no real action executed. |
| 10:10:15 | Read outcome ok | Consistent with improved replay; not a comprehensive correctness test. |

All rows are SUPPLIED-SYNTHETIC. The exact gaps between windows are not measured. Do not interpolate telemetry across them or assume all logs describe one request.

### 8.7 Hypothesis evaluation

| Hypothesis | Supporting pattern | Contrary or missing evidence | Prediction | Possible disconfirming observation |
|---|---|---|---|---|
| H1: memory pressure upstream | Working-set request change, available RAM 0.4 GiB, paging active, PSI some 28%, reclaim warning, improved replay | Swap backing and per-process attribution missing; read log precedes reclaim warning; correctness unknown | With matched work and reduced working-set demand, pressure/paging and read delays should diminish and goodput improve | Attributed memory pressure remains low in repeated slow windows, or reducing demand eliminates pressure without changing the read delay. |
| H2: independent storage problem | `await` 40 ms, queue 24, slow read and blocked tasks | Coincident reclaim/paging and improvement in replay; no device health or per-process I/O evidence | Elevated device latency persists independently of memory pressure under matched demand | Device-specific delays consistently disappear when memory pressure is removed and attributed I/O explains the change. |
| H3: serial CPU bottleneck | Application slows; CPU is required for preprocessing | Lower CPU busy, typical runnable count unchanged, no core average near 100%, no per-thread progression data | A critical thread is CPU-busy with limited progress, or runnable wait dominates matched slow windows | Critical thread traces show blocking on input while CPU execution and scheduling delay remain normal. |
| H4: network or remote delay | Timeout; optional remote dependency exists | No rise in reported drops, modest average traffic, stable remote median; remote tail and transport data absent | Remote or transport tail delay aligns with the affected request stage | Matched request tracing establishes normal remote/path timing during affected requests, with delay attributed elsewhere. |

H1 is the best-supported upstream mechanism within the supplied exercise, with storage/read-path contention a plausible mediator. H2 may coexist and deserves attribution checks. H3 has less support in these aggregate snapshots; H4 remains possible due to absent tail evidence. Do not assign invented probabilities or call any cause conclusively verified. The observations, plausible mechanisms and disconfirming tests are different types of statements.

### 8.8 Paper replay and recovery calculation

The supplied replay returns the requested working set from variant B's 19 GiB to variant A's 9 GiB. Compared with incident, RAM available increases, paging rates fall to zero, PSI some falls, disk await and queueing decline, GPU activity recovers and application outcomes improve. The combination is consistent with H1 under the fictional comparison assumptions. It is not a real repeated controlled experiment and does not certify causation or implementation safety.

| Required criterion | Threshold calculation | Replay value | Result |
|---|---|---:|---|
| Goodput ≥ 95% of baseline | 98.5 × 0.95 = 93.575/s | 97.5/s | PASS |
| p95 ≤ 120% of baseline | 100 × 1.20 = 120 ms | 115 ms | PASS |
| Failed-completion fraction ≤ 1% | 30/5,880 × 100 | 0.5102% | PASS |
| No new correctness issue | Semantic output validation required | UNKNOWN | UNKNOWN |
| No new safety issue | Safety and side-effect evidence required | UNKNOWN | UNKNOWN |

All three numeric criteria pass. No new safety issue is shown, but absence of supplied evidence is not independent safety confirmation. Correctness beyond failure counts is UNKNOWN. **Overall result: numeric recovery criteria met in the supplied replay; full service acceptance remains conditional.** The replay is not evidence that a real fix was deployed or a root cause removed.

### 8.9 Example evidence record and escalation handoff

```text
Alias: lab-G
Metric: disk await
Window: fictional 10:05--10:06 UTC
Scope: monitored SSD; exact device and process attribution UNKNOWN
Evidence class: SUPPLIED-SYNTHETIC
Raw value: 40 ms (window summary)
Derived comparison: CALCULATED 40/2 = 20 times baseline
Interpretation: substantially longer queue-plus-service duration
Limitation: mean, not tail; cause and per-process attribution unknown
```

Example escalation report:

> Case G is a supplied synthetic document-processing incident. In the incident window, goodput fell by 41.12%, successful-request p95 rose 5.5× and the end backlog reached 2,340. The working-set change, low available RAM, active paging, memory stalls and improved supplied replay support memory pressure as the leading hypothesis; disk contention may be involved, but swap backing and device attribution are missing. Remote tail and per-thread evidence are also unavailable. The replay meets the three classroom numeric thresholds, while correctness and safety remain unverified. Request application/host and storage owners to review matched memory, I/O attribution and working-set evidence; request dependency tail data if necessary. No real actions were taken. A real sustained paging or timeout incident requires escalation to the responsible owner rather than learner intervention.

</details>

## 9. Independent transfer checks within the guided lab

These questions test whether you can explain the investigation instead of copying the worked solution. They are new teaching examples, separate from the original Case G fixture. Answer before opening the checks.

1. A new fictional window has 300 arrivals, 270 completions and 15 failures in 15 s, starts empty and has no other departures. Compute goodput, failed-completion fraction and end backlog.
2. A system has four logical CPUs and 12 CPU-seconds busy over 10 s. Calculate utilization. One core is busy for all 10 seconds. Why can the aggregate conceal a serial constraint?
3. Available RAM is 2 GiB of 16 GiB and swap-out averages 8 MiB/s over 20 s. Calculate the available fraction and transferred volume. Does that prove a leak?
4. A monitored SSD completes 200 IOPS of mean size 8 KiB with await 15 ms. Calculate throughput in MiB/s and approximate mean outstanding I/O under the usual assumptions.
5. The NIC receives 50 MB in 5 s over a fictional 1 Gb/s link. Calculate MB/s, Mb/s and nominal RX fraction. Does zero reported interface drops establish zero end-to-end loss?
6. A recovery comparison has baseline goodput 40/s and p95 100 ms. The replay has 39/s, p95 130 ms and 0.5% failed completions. Use Case G's numeric thresholds. Which pass?
7. The Case G incident host swap-in/out total exceeds monitored device traffic. Give one plausible accounting explanation and one evidence request. Why should you preserve the original data?
8. A real managed workstation becomes unusually hot while you open a monitoring tool. What is the appropriate next action?

<details>
<summary>Answer guidance</summary>

1. 255/15 = 17/s; 15/270 × 100 ≈ 5.5556%; 300−270 = 30 requests.
2. 12/(4×10) × 100 = 30%. A single fully busy core can limit a critical serial thread even when other cores are idle; need thread attribution and progress evidence.
3. 2/16 × 100 = 12.5%; 8×20 = 160 MiB. Pressure or a leak requires further evidence; the rate alone does not identify the allocation mechanism.
4. 200×8/1,024 = 1.5625 MiB/s; 200×0.015 = 3 outstanding requests, approximately, for a matched stable queue-plus-service scope.
5. 10 MB/s; 80 Mb/s; 8%. No, interface drops do not cover the entire path or every protocol behavior.
6. Goodput floor 38/s: PASS. Latency ceiling 120 ms: FAIL. Error fraction 0.5% ≤ 1%: PASS. Overall numeric recovery fails; correctness and safety require separate evidence.
7. Swap backing could be elsewhere or use a different accounting layer; ask the storage/platform owner for backing identity and matched byte counters. Do not invent a fix or rewrite data without authorization. Distinguish possibility from observation.
8. Stop the optional activity immediately, do not create more load or change settings, notify the responsible owner if appropriate, and continue only with synthetic evidence away from the affected system.

</details>

## 10. Optional bounded benchmark mini-lab — bridge to Lesson 11

This is not the incident reproduction and is not required for Case G or lab completion. If no existing Python 3 interpreter is available or you have not learned to run a script safely, use the paper alternative below. No installation, external dependencies, network, privilege elevation, large allocation, or real application data is required. Only use a private approved scratch workspace on a healthy authorized device. Do not run if the device is managed without permission or already unstable. Never enlarge the workload to generate measurable stress. Stop on unusual behavior or if it takes more than a few seconds. If you cannot reliably stop an authorized local execution, use the paper alternative.

### 10.1 Original bounded script

Read and explain the code before attempting it. Use an existing interpreter only if you already know how to run it safely. The script performs exactly one warmup and five measured calls to a tiny deterministic operation.

```python
from time import perf_counter
from statistics import median

# Small deterministic work; exactly 1,000 integers per call.
def work():
    return sum(range(1000))

def sample_ms():
    start = perf_counter()
    result = work()
    elapsed = (perf_counter() - start) * 1000
    if result != 499500:
        raise ValueError("correctness check failed")
    return elapsed

warmup = sample_ms()
samples = [sample_ms() for _ in range(5)]
print("warmup_ms", warmup)
print("samples_ms", samples)
print("median_ms", median(samples))
print("range_ms", max(samples) - min(samples))
```


### 10.2 Understand the code and measurement contract

| Code element | Purpose |
|---|---|
| `range(1000)` | Integers 0 through 999; does not construct a large data structure. |
| `sum(...)` | Adds the integers; known result 999×1000/2 = 499500. |
| `perf_counter()` | Elapsed timer suitable for short-duration differences; its absolute reference is not meaningful here. |
| Multiplication by 1000 | Converts seconds to milliseconds. |
| Correctness check | Checks exact expected arithmetic result outside the timed region. A wrong result invalidates the sample. |
| `warmup` | One preparation call, reported separately; does not establish steady state. |
| `samples` | Five measured durations retained in order. |
| `median` and `range` | Descriptive summaries; not statistical significance or certification. |

Expected output structure (illustrative only; not actual times):

```text
warmup_ms <nonnegative duration>
samples_ms [<duration>, <duration>, <duration>, <duration>, <duration>]
median_ms <median of the five values>
range_ms <maximum minus minimum>
```

The workload is extremely small, so timer overhead, scheduling noise and caching may dominate. Actual times differ across systems and runs. Record interpreter/OS version if known, scope (host/VM), power state, exact timing boundary, the warmup, all five samples, correctness and limitations. Label actual durations OBSERVED only if you actually collected them. Never claim that these results measure CPU peak FLOP/s, GPU throughput, model serving performance, SPEC compliance or Case G behavior. There is no candidate run in this code; do not invent a measured speedup. A completed interpreter execution verifies only the narrow arithmetic task and reported timing structure, not comparative system performance.

### 10.3 Paper alternative — original Lesson 11 supplied arrays

Use the supplied benchmark durations in milliseconds: baseline warmup 40, samples [20,21,19,22,28]; candidate warmup 36, samples [17,18,16,19,25]. The fictional outputs are declared equivalent. Keep warmups separate and retain all samples. Compute mean, median and range for each; calculate median-time speedup and reduction.

Answer after attempting: baseline mean 22 ms, median 21 ms, range 9 ms; candidate mean 19 ms, median 18 ms, range 9 ms. Median ratio 21/18 ≈ 1.167×; median-time reduction ≈ 14.29%. These are CALCULATED from SUPPLIED-SYNTHETIC evidence, not actual measurements or proof of statistical significance.

## 11. Guided laboratory completion and mastery gate

Check your own report against the following requirements. This is a formative gate, not the later independent project rubric.

- [ ] I used the supplied Case G inputs unchanged and separated arithmetic from raw evidence.
- [ ] I defined the workload and all metric scopes, units, populations and windows.
- [ ] I calculated successful throughput, error fractions, end backlog, CPU utilization, available RAM, swap volumes, disk capacity/throughput/queue, directional NIC rates and GPU memory occupancy for all relevant windows.
- [ ] I checked the CPU busy percentages and the device queue approximation, and documented the swap/device traffic boundary limitation without inventing a cause.
- [ ] I preserved the eight log events and explained the distinction between observed order and causal mechanism.
- [ ] I evaluated H1–H4 with predictions, disconfirming evidence and a ranked conclusion.
- [ ] I prepared a paper-only reproduction comparison with stated controls and no actual allocation or system changes.
- [ ] I calculated the three original numeric recovery criteria and kept correctness/safety UNKNOWN when unsupported.
- [ ] I produced a privacy-safe report and escalation summary with owner-specific evidence requests and remaining uncertainty.
- [ ] I independently answered the transfer checks, corrected any errors and explained why the corrected answers follow.
- [ ] I complied with authorization and safety boundaries. Optional observation or benchmark work, if any, is separately labeled and is not required.

**Completion rule:** complete all applicable core checklist items and correct every wrong core calculation or unsupported conclusion. A safety violation, fabricated evidence, altered fixture, unacknowledged accounting error or asserted real-world root cause invalidates the attempt. Revisit the corresponding lesson and repeat the affected task before marking the guided lab complete. If you used the optional route, describe only what actually occurred; if you did not, record not attempted rather than failed. The guided lab does not prove live operational capability or complete the whole module.

| Gap | Targeted remediation |
|---|---|
| Wrong denominators, unit conversion or percentile interpretation | Lessons 01–02 |
| Utilization confused with bottleneck or load | Lessons 03–04 |
| Swap occupancy confused with transfers or stall time | Lesson 05 |
| Device capacity confused with queue or throughput | Lesson 06 |
| Interface counters or GPU busy misinterpreted | Lesson 07 |
| Unfair timing comparison | Lesson 11 |
| Correlation treated as causation; unsafe proposed action | Lessons 12–13 |

Explain the leading hypothesis, its strongest alternative, the accounting limitation and the conditional recovery decision aloud without reading the answer. If you cannot, revisit Sections 5–8. Keep your correction history in the private evidence dossier. No claim of mastery should be made merely by reading the solution.

## 12. Next learning activity

After the guided investigation and self-review, continue with `02-independent-practice-and-evidence.md` only when instructed. It uses a different fictional case, and its conclusion must be derived from its own evidence. Do not carry the memory-pressure diagnosis from Case G into Case I. Complete both laboratory activities before proceeding to the project phase.
