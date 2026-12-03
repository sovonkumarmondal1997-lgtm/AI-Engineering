# Final practical project — Diagnose a supplied CPU, memory, disk and network incident

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C06-System Performance Engineering and Integrated Assessment/`  
**Module:** `17-System-Performance-Measurement-and-Troubleshooting/`  
**File:** `Projects/01-diagnose-a-supplied-cpu-memory-disk-and-network-incident.md`

**Expected active effort:** 3–5 hours, excluding prerequisite remediation.  
**Evidence route:** Mandatory supplied synthetic Case P; no live system intervention.  
**Project status at entry:** PLANNED — not executed or assessed.  
**Deliverable:** One independent, privacy-safe investigation dossier in Markdown or plain text.

## 1. Project purpose and learning objectives

You are investigating a fictional service that processes requests. Its user-visible performance changes despite the same declared workload. Your responsibility is to determine which explanations the evidence supports, quantify the impact, evaluate a supplied recovery replay and communicate the next safe engineering decision. You are not implementing a service, running a load test, changing resource limits or fixing a real incident.

This project combines the measurement skills from Lessons 01–13 with the investigation method practiced in the guided and independent laboratories. Unlike those laboratories, you must decide how to organize the evidence and defend your own conclusion. An audit-ready report at this level means a reader can trace the data, reproduce the arithmetic and challenge the reasoning; it is not a certified audit.

After completion, you should be able to:

- Define the workload, scope, time interval, expected outcome and user-visible symptoms.
- Calculate goodput, failure fraction, latency changes and CPU occupancy with both required denominators.
- Interpret throttling frequency without confusing it with duration or lost processing capacity.
- Evaluate host memory, disk and network context without attributing all host activity to the service; preserve missing GPU telemetry.
- Construct a chronological timeline and at least three competing hypotheses with falsifiable predictions.
- Design a minimal controlled comparison on paper and separate causal inference from correlation.
- Apply the predeclared recovery contract, including correctness, security and regression limitations.
- Produce a reproducible report, communicate an authorized next evidence request and apply the assessment rubric independently.

## 2. Admission, tools and practical safety

### 2.1 Readiness gate

Read `README.md` and `project-acceptance-criteria.md` in this directory before attempting the case. Complete the thirteen theoretical lessons and both laboratory investigations. If you have not yet completed the labs, do so before assessing the project. Reading an answer key does not satisfy the gate.

Explain the following aloud or in private notes before beginning. Use the relevant lesson for remediation if needed.

| Readiness question | Revisit |
|---|---|
| What is the difference between a successful completion and a verified correct result? | 01, 11 |
| How do MB, MiB, Mb/s and MB/s differ? How do you convert milliseconds to seconds? | 02 |
| Why is low aggregate CPU utilization not proof of spare capacity for a particular service? | 03, 04 |
| What is a CPU-second? How does a quota change the relevant denominator? | 04 |
| Why do available host memory and zero swap-out not establish service memory health? | 05 |
| What assumptions are needed to estimate outstanding I/O from IOPS and mean latency? | 06 |
| Why are interface drops not a measurement of all end-to-end packet losses? | 07 |
| What separates a hypothesis, a prediction, counterevidence and a confirmed mechanism? | 12 |
| Why can recovery be conditional even when numeric performance thresholds pass? | 13 |

Lessons 08–10 contribute the distinction between theoretical capacity and achieved work, as well as fixed-workload comparison. No new FLOP count, Roofline analysis or Amdahl speedup calculation is required in Case P because its data do not support those models directly.

### 2.2 Resources

Use paper and a calculator, or an existing local plain-text/Markdown editor in your private approved learning workspace. No new software, coding, administrator rights, special hardware, GPU, remote access, internet service or paid computing capacity is required to perform the investigation. The supplied dataset is sufficient for the assessed route. Windows, Linux and macOS users complete the same project.

| Resource | Requirement |
|---|---|
| Input data | Only the Case P table and logs below for case-specific analysis |
| Computation | Basic arithmetic, percentages and unit conversions |
| Diagram and graph | Hand-drawn or text/table representations are sufficient |
| Storage | One small text report in a private workspace, or paper if local saving is unavailable |
| Cost | No additional infrastructure spend required |

### 2.3 Authorization and stop conditions

The service, host and incident described below are fictional. No permission to inspect, modify or access a real service is conferred by this exercise. Every comparison, configuration profile and action proposal in this project is paper-only. Do not create a cgroup, change an existing quota, allocate resources to induce contention, run a benchmark, restart a process, delete files, change security controls or contact a network endpoint to reproduce Case P. Do not collect private logs, credentials, identifiers or customer data. No live monitoring is needed.

Any previously authorized optional read-only observations under the module-wide safety contract remain separate from this project; they cannot replace Case P, extend the module's observation budget or become part of its original dataset. Stop if a real safety, privacy, authorization, data integrity or operational concern arises. Contact the responsible owner instead of experimenting. Save only your own private learning report, and do not modify the original curriculum or unrelated files. No cleanup of real system resources is required; if you made personal scratch notes, retain or remove only those notes as appropriate to your authorized workspace.

### 2.4 Evidence contract

Use these classifications throughout the dossier.

| Label | Meaning in this project |
|---|---|
| SUPPLIED-SYNTHETIC | Original fictional data, event extracts and replay summaries. |
| CALCULATED | Arithmetic using named inputs; not an independent observation. |
| ESTIMATED | Approximation or prediction with explicit assumptions, including the device outstanding-I/O estimate. |
| UNKNOWN | Not provided, not attributable, ambiguous or unverified. Never substitute zero. |
| OBSERVED | Actual authorized observation; none is supplied or required by this project. |
| SPECIFICATION | A real manufacturer or standard value with provenance. The nominal fictional NIC rate here is instead supplied synthetic context. |

A hypothesis is a proposed explanation, not an evidence classification. Separate the supporting evidence from the inferred mechanism. Preserve raw values and logs exactly. A supplied replay is not an experiment you performed.

## 3. Original incident fixture

Read the complete fixture, but do not open the reference check until you have submitted your own attempt to your private notes and applied the rubric. The title describes the teaching focus; it does not remove the requirement to independently compare explanations.

### 3.1 Supplied evidence and original project tasks

#### Case P — CPU entitlement and misleading disk/network activity

All values are **SUPPLIED-SYNTHETIC**. Four equal logical CPU slots are visible inside an authorized fictional service environment. The host/guest scope is not interchangeable; CPU time data below are the service cgroup's usage, and disk/network data are host-level context, not per-process attribution. Each 20-second window has 1,200 arriving requests, 1,200 completed (including failures); no backlog remains at end. Input, model version and expected result contract are identical. The service's CPU entitlement (ideal aggregate CPU time per second from its configured quota and period) is 4 CPU-equivalents in baseline, 1 in incident, 4 in replay; actual delivered compute may differ. The supplied throttled-period count is from 200 periods of 100 ms each, not time spent throttled. The host-level disk is an SSD. The NIC is 1 Gb/s.

| Metric | Baseline 12:00:00–12:00:20Z | Incident 12:05:00–12:05:20Z | Supplied recovery 12:10:00–12:10:20Z |
|---|---:|---:|---:|
| Completed requests | 1200 | 1200 | 1200 |
| Failed completions | 6 | 90 | 8 |
| p95 successful latency / ms | 90 | 440 | 105 |
| Service CPU time / CPU-seconds | 50 | 20 | 52 |
| CPU entitlement / equivalent CPUs | 4 | 1 | 4 |
| Periods with throttling / 200 | 0 | 180 | 0 |
| Service typical runnable tasks | 2 | 5 | 2 |
| Host available RAM / GiB of 16 | 5 | 5 | 5 |
| Host swap-out / MiB/s | 0 | 0 | 0 |
| Host disk IOPS | 250 | 300 | 260 |
| Host disk mean op size / KiB | 16 | 16 | 16 |
| Host disk await / ms | 2 | 3 | 2 |
| Host disk used / GB of 500 GB | 300 | 300 | 300 |
| Host NIC RX delta / MB | 200 | 210 | 205 |
| Host NIC TX delta / MB | 100 | 105 | 100 |
| Host NIC drops | 0 | 0 | 0 |
| GPU telemetry | UNKNOWN | UNKNOWN | UNKNOWN |

Synthetic logs:

```text
12:00:02Z case=P component=worker event=progress status=ok
12:04:50Z case=P component=fixture event=quota_profile profile=limited
12:05:03Z case=P component=worker event=queue_delay status=high
12:05:07Z case=P component=service event=request_timeout
12:09:50Z case=P component=fixture event=quota_profile profile=reference
12:10:04Z case=P component=worker event=progress status=ok
```

**Tasks (complete independently):**

1. Describe the system with a resource map and declare supplied evidence and allowed actions (none on a real system).
2. Calculate baseline/incident/recovery goodput and errors, normalized CPU percentages using both visible CPU slots and entitlement, throttled-period fraction, available memory fraction, disk capacity and rates, approximate disk mean queue using matched host device rate and latency, NIC per-direction throughput and nominal RX rate fraction, p95 changes. Note every denominator and population.
3. Make a performance table or graph comparing goodput, latency, throttled-period fraction. Keep unlike units on separate axes.
4. Construct at least three hypotheses. Use entitlement and throttled periods to reason about possible CPU scheduling constraint; compare memory, disk, network and unknown GPU. Explain host metrics cannot establish service-specific I/O attribution.
5. Propose the smallest controlled comparison of two supplied quota profiles with equal workload. Explain what counterevidence would lower confidence in the CPU hypothesis. No cgroup changes or commands to alter quotas; this is a paper replay.
6. Predeclared recovery criteria: at least 95% baseline goodput, p95 at most 120% baseline, error fraction at most 1%, no throttled periods observed in the supplied replay, no new correctness/security/regression concern. State which can be checked and what is UNKNOWN.
7. State the conclusion with confidence and limitations. Propose next check via authorized owner (e.g., per-service queue wait and time series of entitlement/throttling). Document escalation decision. No real quota adjustment or restart.
8. Apply rubric, verify calculations and revise. Only then read the worked check.


## 4. Independent investigation instructions

Complete the eight original tasks above. The following scaffolding specifies what your report must contain without giving you Case P's answers. It is not an alternative set of tasks or a separate project. Keep the original fixture as a distinct evidence section, followed by your own derived results.

### 4.1 Task 1 — System context, scope and resource map

Draw a simple application boundary enclosing request admission, the service workers and successful/failed completions. Show where the service's CPU time is accounted. Place the host memory, disk and NIC outside that service-specific measurement boundary. If you include GPU or a remote dependency, mark their actual role and telemetry as unknown where the fixture does not establish them.

Use a diagram legend: solid labels for supplied context; dashed connections for possible dependencies or your assumptions. A diagram is a conceptual representation, not proof that a particular deployment topology exists.

Record:

- The case alias and evidence route; identify all three window labels, durations and UTC timestamps.
- The expected output contract and declared matched workload; distinguish declared conditions from independently checked results.
- Visible logical CPU slots, service entitlement, and the scope of each resource family.
- Actions permitted (paper analysis only), actions prohibited, and stop/escalation rules.

The fixture supplies time-of-day with `Z` (UTC) but no calendar date, hardware model, OS version or complete deployment topology. Do not invent these attributes. Describe the CPU slots as logical execution contexts, not necessarily distinct physical cores or dedicated processors.

### 4.2 Task 2 — Calculate and normalize the evidence

Prepare a calculation trace for every required result. The following notation and formula sheet may be used during the independent attempt. For each formula, show at least one explicit substitution for each applicable window and retain sufficient precision for subsequent comparisons. Label all derived results CALCULATED, except approximations which should be ESTIMATED from SUPPLIED-SYNTHETIC inputs.

| Symbol | Meaning | Unit |
|---|---|---|
| $t$ | Elapsed measurement interval | s |
| $C$, $F$ | Total completed requests, failed completions | requests |
| $U$ | Service CPU time accumulated in the interval | CPU-s |
| $V$ | Visible logical CPU slots | slots |
| $E$ | Configured CPU entitlement | CPU-equivalents |
| $N$, $N_t$ | Total quota periods, supplied periods with throttling | periods |
| $M_a$, $M$ | Available and total host RAM | GiB |
| $D_u$, $D_c$ | Used and total host disk capacity | GB (decimal) |
| $q$, $a$ | Device I/O completion rate and mean operation size | operations/s, KiB/operation |
| $L_d$ | Mean time in the disk I/O boundary (`await`) | ms |
| $R_x$, $T_x$ | Received and transmitted byte deltas | MB (decimal) |
| $B$ | Nominal link bit rate | Mb/s |
| $L$ | Supplied p95 successful-request latency | ms |

#### Application outcome calculations

- Successful completions = $C-F$.
- All-completion rate = $C/t$ requests/s.
- Goodput proxy = $(C-F)/t$ requests/s. The fixture does not provide output content; nonfailed completions are a proxy for successful work, not independently verified semantic correctness.
- Completion-based failure fraction = $100F/C$ percent. Name the population and do not confuse it with a latency percentile.
- End backlog = arrivals minus total completions under the fixture's accounting contract. This is not a count of timeouts; failures are included in completions. A zero end backlog does not establish zero intermediate queueing.

For any positive baseline quantity $x_b$ and comparison value $x_c$, compute absolute change $x_c-x_b$, ratio $x_c/x_b$ and percentage change $100(x_c-x_b)/x_b$. A decrease in latency is desirable, while a decrease in goodput may indicate degraded useful work. Do not calculate a relative increase from a zero denominator; use a percentage-point difference for percentages when appropriate.

The p95 values describe successful requests only. They are supplied summaries, not individual measurements. You cannot recompute the distribution, assess failed-request latency or combine these percentiles into a new global percentile.

#### CPU and scheduling calculations

A CPU-second is one second of execution time on one logical CPU. More than one worker can accrue CPU time concurrently. The two budget calculations use different reference quantities:

$$
B_{visible}=Vt,\qquad B_{quota}=Et
$$

Both budgets are in CPU-seconds. The service's visible-slot occupancy and quota-relative occupancy are:

$$
O_{visible}=\frac{U}{Vt}\times100\%,\qquad O_{quota}=\frac{U}{Et}\times100\%.
$$

These are the service's CPU time ratios, not whole-host busy percentages, fractions of peak FLOP/s or guaranteed effective computation. Entitlement is an ideal aggregate CPU-time allowance, not a dedicated physical processor. Actual scheduling, contention and hardware performance may differ. Do not infer physical CPU frequency, instruction throughput or cost from a CPU-time percentage.

The supplied throttling-period fraction is:

$$
F_t=\frac{N_t}{N}\times100\%.
$$

Count periods, not seconds. A period with throttling can contain both execution and waiting. In a real kernel, counter names, scope, hierarchy, scheduling class and semantics must be verified; this fixture specifically defines distinct periods with throttling. It is not a complete raw kernel counter dump. Do not multiply the period count by period duration and call that measured time lost.

#### Host memory and disk calculations

Available memory fraction = $100M_a/M$ percent. It is an estimate of host headroom, not a reservation for the service. State the supplied swap-out rate and whether swap-in, pressure, service memory limit or per-service paging are known.

Nominal storage used fraction = $100D_u/D_c$ percent; nominal remaining capacity = $D_c-D_u$ GB. Actual allocatable space may differ due to reservations, quotas and metadata. IOPS measures operations per second, not bytes per second.

$$
T_{disk}=qa\quad\text{KiB/s};\qquad T_{disk,MiB/s}=\frac{qa}{1024}.
$$

For decimal MB/s multiply KiB/s by 1024 bytes/KiB then divide by 1,000,000 bytes/MB. Retain the device scope and treat rate × mean size as a derived estimate of traffic at that boundary, not service-attributed application I/O.

For stable, matched scope, Little's Law intuition gives an approximate mean outstanding count:

$$
Q_{disk}\approx q\times\frac{L_d}{1000}.
$$

The second factor is seconds per operation. The product is an average number of outstanding operations, including service and waiting if `await` uses that boundary. It is not the number of application requests waiting. The fixture supplies no proof of stationarity or directly measured outstanding count; mark this estimate accordingly. The average may be fractional.

#### Host NIC and GPU evidence

$$
V_{RX}=\frac{R_x}{t}\quad\text{MB/s},\qquad V_{TX}=\frac{T_x}{t}\quad\text{MB/s}.
$$

Convert each directional rate to Mb/s by multiplying by 8. Nominal RX fraction = $100(8V_{RX})/B$ percent. Use $1\ \text{Gb/s}=1000\ \text{Mb/s}$ for the supplied link. Do not add RX and TX to infer utilization; direction, link mode and accounting matter. A local drop count is not an end-to-end loss estimate. GPU utilization, memory occupancy, arithmetic performance and device identity require actual telemetry; carry UNKNOWN wherever unsupported.

#### Blank calculation worksheet

Copy this worksheet into your report. Add detailed substitutions below it, rather than only filling in final results. The blank cells are intentionally not answers.

| Derived quantity | Unit | Baseline | Incident | Recovery |
|---|---|---|---|---|
| Successful completions | requests | | | |
| All-completion rate | requests/s | | | |
| Goodput proxy | requests/s | | | |
| Failure fraction | % | | | |
| End backlog | requests | | | |
| Visible CPU budget | CPU-s | | | |
| Entitlement CPU budget | CPU-s | | | |
| Visible-slot occupancy | % | | | |
| Entitlement-relative occupancy | % | | | |
| Throttled-period fraction | % | | | |
| Host available RAM fraction | % | | | |
| Host swap-out rate | MiB/s | | | |
| Nominal disk used fraction | % | | | |
| Nominal disk remaining | GB | | | |
| Host device throughput | KiB/s and MiB/s | | | |
| Approx. outstanding disk I/O | operations (mean) | | | |
| NIC RX rate | MB/s and Mb/s | | | |
| NIC TX rate | MB/s and Mb/s | | | |
| Nominal RX fraction | % | | | |
| Successful p95 | ms | | | |
| GPU evidence status | status | | | |

Include incident-versus-baseline and recovery-versus-baseline comparisons for p95 and goodput. Include absolute changes in failure and throttling fractions expressed in percentage points. Optional additional calculations must have a legitimate purpose and supported inputs.

### 4.3 Task 3 — Visualization and chronology

Build a table or three separate small charts for goodput (requests/s), successful p95 (ms) and throttled-period fraction (%). Use consistent scales within a panel. Label all three windows and the synthetic origin. Do not combine unlike units on an unlabeled vertical axis. A table with exact values is acceptable; if using bars, retain the exact numbers beside rounded bar lengths.

Make a chronological timeline using all six original log entries. For each, include timestamp, component, supplied event, associated window or transition, and a concise interpretation. A configuration event preceding a slowdown suggests a relationship worth investigating, but does not alone prove a cause. The logs are selective, not an exhaustive request trace. The window summary does not identify the exact second when an aggregate rate changed.

### 4.4 Task 4 — Competing hypotheses

Develop at least three plausible hypotheses. Begin with the observed service behavior, then use all four required resource families and explicit GPU evidence status. Ask whether the relevant CPU denominator is the visible count, configured entitlement or some other capacity measure. Consider independent or concurrent constraints in memory, disk, network and application behavior. Do not equate a host metric with a service-specific metric.

For each hypothesis, record a possible mechanism, supporting observation, evidence that weakens it, a testable prediction and a disconfirming result. Missing evidence is not counterevidence. Hypotheses need not be equally likely; explain why the ordering follows from the fixture. Some mechanisms can coexist.

| ID / proposed mechanism | Evidence supporting | Contrary evidence or limits | Prediction | What would weaken it? | Authorized owner / next check | Confidence |
|---|---|---|---|---|---|---|
| H1 | | | | | | |
| H2 | | | | | | |
| H3 | | | | | | |
| Additional if justified | | | | | | |

Explain why neither storage capacity nor a zero reported NIC drop count is sufficient to exclude a bottleneck. Address the difference between an observed timeout and a verified reason for the timeout.

### 4.5 Task 5 — Minimal controlled comparison

Design a comparison of the two supplied quota profiles without applying either to a real machine. The smallest comparison uses the given baseline/recovery reference profile and limited incident profile. State the explanatory factor, what the fixture declares constant, the predicted observations before interpreting the recovery, possible contrary evidence and the unmeasured factors. Describe the recovery window as supplied replay, not an actual test you conducted.

Your plan should answer:

1. What is the single intended difference between the two profiles?
2. Which workload characteristics, output contract, units and observation boundaries are held equal in the fixture?
3. What change in service waiting, CPU accounting and application outcome would support your explanation?
4. What matched observation would weaken it?
5. Which environmental or per-service details are unverified and would matter in a real investigation?

No commands to change quota or scheduler parameters, artificial load or physical reproduction are permitted. A future real experiment would require a responsible owner's separate approval, scope, safeguards and independent evidence; it is outside this project.

### 4.6 Task 6 — Predeclared recovery contract

Apply these criteria before deciding whether recovery is accepted. They are teaching thresholds specific to this project, not universal service objectives. Use unrounded values for the comparisons.

| Criterion | Required evidence | Your threshold calculation | Supplied recovery result | PASS / FAIL / UNKNOWN |
|---|---|---|---|---|
| Goodput | At least 95% of baseline | | | |
| Successful p95 | At most 120% of baseline | | | |
| Failure fraction | At most 1% of completions | | | |
| Throttling | No throttled periods in supplied recovery window | | | |
| Correctness | No new correctness concern; sufficient output validation | | | |
| Security and regression | No new security or regression concern; sufficient verification | | | |

Goodput floor = baseline goodput × 0.95. Latency ceiling = baseline p95 × 1.20. PASS means a criterion is supported by the supplied evidence; FAIL means a known violation; UNKNOWN means it cannot be verified. Do not treat missing correctness evidence as either success or an observed failure. Numeric recovery is met only if all four numerical/observable criteria pass. Overall recovery is conditional if those pass but mandatory correctness or safety checks are unknown. Any known failed criterion prevents acceptance. Never change a threshold after seeing results.

### 4.7 Task 7 — Decision, limitations and escalation

Write a concise technical handoff that states the impact, window, scope, strongest mechanism, confidence and alternative explanations. Request specific missing information from the relevant owner; describe how it would discriminate between hypotheses. Explain which recovery evidence is satisfied and what remains pending. Document that no real change or restart was performed.

Suggested handoff format (fill in your own reasoning):

```text
Case and scope:
Evidence route / UTC windows:
Observed impact (supplied metrics and calculated changes):
Strongest hypothesis and why:
Competing explanations / what remains UNKNOWN:
Safe next evidence request / responsible owner / interval:
Recovery criteria: passed / failed / unknown:
Decision and escalation boundary:
Actions actually taken (paper analysis only):
```

### 4.8 Task 8 — Independent assessment

Save your initial attempt before consulting the worked check. Apply `project-acceptance-criteria.md`, recompute each required quantity, check all eight hard gates and complete the correction log. Do not claim a score or mastery until the report has been assessed against the rubric. When reviewing a reference answer, keep your original attempt and note what changed. If reasoning was copied rather than independently derived, redo the relevant tasks without looking.

## 5. Evidence dossier and project acceptance

### 5.1 Required report structure

Deliver one report in your private workspace, not additional curriculum entries. A paper report is suitable if saving a file is unavailable. The following headings operationalize the orientation guide:

| Section | Minimum content |
|---|---|
| Scope and safety | Fictional case, authorization, restrictions and exact measurement boundaries |
| System context | Workload, expected output and a labeled resource diagram |
| Metric definitions | Units, populations, denominators and provenance |
| Evidence and calculations | Original table/logs, derived worksheet, formulas, substitutions and labeled graph/table |
| Timeline | All six events, UTC time and relationship to observation windows |
| Hypotheses | At least three mechanisms, support, counterevidence, falsifiers and confidence |
| Replay comparison | Matched conditions, proposed contrast and limitations |
| Decision and limitations | Best-supported explanation, alternative causes and unknowns |
| Escalation and recovery | Criteria with pass/fail/unknown, owner, next check and safety boundary |
| Self-review | Initial attempt, assessment scores, hard gates, corrections and re-evaluation |

For definitions, record the actual lesson filename or other source you personally consulted in your learner report; never claim to have read a source you did not inspect. Do not invent citations or external evidence. The source definition is separate from the origin of the synthetic data.

### 5.2 Reproducible evidence record

Use one record per key result or group of related calculations. Identify the row and column precisely so the reviewer can reproduce it.

```text
Evidence ID / location in report:
Case / source row or event:
Evidence class / input provenance:
Scope / interval / UTC date if known:
Original metric and value / unit:
Formula and substitution:
Unrounded result / displayed rounded result:
Interpretation:
Limitation / missing evidence:
```

For example, an original fixture log line is SUPPLIED-SYNTHETIC; a derived completion rate is CALCULATED from that fixture; an outstanding-I/O estimate uses a stability assumption and is ESTIMATED. A proposed future check is a plan, not an OBSERVED result. Preserve the reported p95 population and the distinction between host and service measurements.

### 5.3 Suggested time allocation

| Phase | Minutes |
|---|---:|
| Readiness, scope and fixture reading | 25–40 |
| Calculations, diagram and timeline | 55–85 |
| Hypotheses and paper replay | 40–65 |
| Recovery assessment and handoff | 30–50 |
| Independent rubric review, reference check and corrections | 30–60 |
| Total | 180–300 (3–5 hours) |

This is a suggested allocation, not a time limit or a scored criterion. Take additional time for remediation if necessary.

### 5.4 Acceptance and hard gates

Use the seven-category, 100-point rubric in `project-acceptance-criteria.md`. The suggested passing threshold is 80/100, together with all eight mandatory hard gates, correct core resource analysis and completion of the project-specific tasks. Full credit, half credit rounded down, or zero are the only scoring levels for each category. Do not award extra points for optional live observations or a polished graph.

A learner can pass the project by correctly identifying a conditional or failed recovery. The assessment judges reasoning and evidence, not whether the fictional service was restored. Do not confuse learner project acceptance with overall incident recovery or module mastery.

Before reading the answer guidance, confirm:

- [ ] Original fixture and logs are preserved, and all eight tasks have been attempted.
- [ ] Each derived value has its scope, units and denominator.
- [ ] CPU, memory, disk and network are correctly addressed; GPU evidence status is explicit.
- [ ] At least three hypotheses have supporting evidence, limits and falsifiers.
- [ ] The timeline, paper replay and recovery checks are complete.
- [ ] No real intervention, privacy violation or fabricated measurement occurred.
- [ ] The initial independent report and self-review are recorded.

## 6. Reference check — only after your independent attempt

<details>
<summary>Open the worked reference check after completing and self-reviewing your report</summary>


### 6.1 Scope and conceptual system map

This is a reference investigation, not evidence of your own completed work. A different justified organization is acceptable. All case-specific input values are SUPPLIED-SYNTHETIC. Derived rates and ratios inherit that provenance. The case has three 20-second UTC windows, with an unspecified calendar date and no actual machine identifiers.

```text
                           Fictional host context
       +----------------------------------------------------+
       | Host RAM: 16 GiB       Host SSD       Host NIC      |
       |        :                   :              :        |
       |        : possible resource dependencies   :        |
       |        :                   :              :        |
       |  +----------------------------------------------+  |
       |  | Service accounting boundary                  |  |
       |  |                                              |  |
       |  | Arrival -> queue -> workers -> completion    |  |
       |  |             (service CPU time and quota)     |  |
       |  | Four visible logical CPU slots               |  |
       |  +----------------------------------------------+  |
       +----------------------------------------------------+
                    : possible external dependencies
                    : GPU role and telemetry UNKNOWN

 Application outcomes: arrivals, completions, failures, successful p95
```

The diagram is conceptual, not a verified deployment topology. Host metrics supply context, whereas CPU time and entitlement are service-scoped. Host-level I/O cannot be assigned to the service without additional attribution. The service's exact hardware, process count, scheduler configuration, dependency graph and GPU role are UNKNOWN. The supplied workload and expected result contract match; actual output validation does not follow automatically. No real system action is allowed.

### 6.2 Application outcomes — calculated results

| Quantity | Baseline | Incident | Supplied recovery |
|---|---:|---:|---:|
| Arrivals / window | 1,200 | 1,200 | 1,200 |
| Total completions / window | 1,200 | 1,200 | 1,200 |
| Failed completions / window | 6 | 90 | 8 |
| Nonfailed completions / window | 1,194 | 1,110 | 1,192 |
| All-completion rate / requests/s | 60 | 60 | 60 |
| Goodput proxy / requests/s | 59.7 | 55.5 | 59.6 |
| Failure fraction / % | 0.5 | 7.5 | 0.666666… |
| End backlog / requests | 0 | 0 | 0 |
| Successful-request p95 / ms (supplied) | 90 | 440 | 105 |

**Substitutions and interpretation:**

- Nonfailed completions: baseline $1200-6=1194$; incident $1200-90=1110$; recovery $1200-8=1192$.
- Divide each nonfailed count by 20 s: $1194/20=59.7$, $1110/20=55.5$, $1192/20=59.6$ requests/s. The all-completion rate is $1200/20=60$ requests/s in every window.
- Failure fraction: $100(6/1200)=0.5\%$, $100(90/1200)=7.5\%$, $100(8/1200)=0.666666\ldots\%$. These are percentages of completed requests, which also account for all arrivals in this fixture. They are not necessarily percentages of timeout events; the supplied failure counts may include different failure classes.
- End backlog in all windows is $1200-1200=0$, as declared. Requests can wait and still finish (successfully or unsuccessfully) before the window ends. No contradiction exists between zero end backlog and the supplied queue-delay log.

**Incident versus baseline:** goodput declines by $55.5-59.7=-4.2$ requests/s, or $100(-4.2/59.7)\approx-7.0352\%$. Its ratio is $55.5/59.7\approx0.929648$. There are 84 fewer nonfailed completions. Failure fraction rises by 7.0 percentage points (not merely 7% relative). Successful p95 increases by $440-90=350$ ms; ratio $440/90\approx4.8889$; percentage increase $100(350/90)\approx388.8889\%$.

**Recovery versus baseline:** goodput differs by $59.6-59.7=-0.1$ requests/s, or about $-0.1675\%$; ratio $59.6/59.7\approx0.998325$. Failure fraction is approximately 0.1667 percentage points above baseline. Successful p95 remains 15 ms higher, ratio $105/90\approx1.1667$, an increase of about 16.6667%. A recovery criterion need not demand exact restoration to baseline; apply the predeclared thresholds instead.

These calculations describe a user-visible performance change despite identical total completion rates. No raw latency samples or independently checked output contents were provided. The successful-request p95 alone does not characterize failed requests. Do not claim that individual requests became exactly 4.889 times slower.

### 6.3 CPU utilization, entitlement and throttling

| Quantity | Baseline | Incident | Supplied recovery |
|---|---:|---:|---:|
| Visible CPU slots (supplied) | 4 | 4 | 4 |
| Entitlement / CPU-equivalents (supplied) | 4 | 1 | 4 |
| Service CPU time / CPU-s (supplied) | 50 | 20 | 52 |
| Visible-slot CPU budget / CPU-s | 80 | 80 | 80 |
| Entitlement CPU budget / CPU-s | 80 | 20 | 80 |
| Mean CPU-equivalent consumption | 2.5 | 1 | 2.6 |
| Visible-slot occupancy / % | 62.5 | 25 | 65 |
| Entitlement-relative occupancy / % | 62.5 | 100 | 65 |
| Throttled-period fraction / % | 0 | 90 | 0 |
| Typical runnable tasks (supplied) | 2 | 5 | 2 |

Visible budget in each window: $4\times20=80$ CPU-s. The service entitlement budget is $4\times20=80$, $1\times20=20$, $4\times20=80$ CPU-s, respectively. Visible-slot occupancy is $100(50/80)=62.5\%$, $100(20/80)=25\%$, $100(52/80)=65\%$. Relative to entitlement: $100(50/80)=62.5\%$, $100(20/20)=100\%$, $100(52/80)=65\%$. Mean CPU-equivalent consumption follows by dividing CPU time by 20 seconds: 2.5, 1 and 2.6.

With 100 ms periods, $20/0.1=200$ supplied enforcement periods. The throttled-period fraction is $100(0/200)=0\%$, $100(180/200)=90\%$ and $100(0/200)=0\%$. The incident increase is 90 percentage points; a relative percentage increase from zero is undefined. Neither the number of periods nor the 100% budget ratio reveals the duration or distribution of individual stalls. In particular, $180\times0.1=18$ seconds describes the aggregate length of those period intervals, **not** measured throttled time. Execution may occur during those same periods.

The incident consumes a smaller CPU-time budget, and visible-slot occupancy therefore looks low despite full use of the ideal quota-relative budget. More runnable tasks and frequent throttled periods are consistent with a CPU scheduling constraint. Typical runnable count is not a measured mean queue length, and these data cannot identify which threads wait or how much request latency is attributable to scheduling. The quota-relative result is not a guarantee of delivered instructions, CPU frequency or arithmetic throughput. Other hierarchy constraints or resource contention may coexist.

### 6.4 Host memory and storage context

| Quantity | Baseline | Incident | Supplied recovery |
|---|---:|---:|---:|
| Host available RAM / GiB (supplied) | 5 | 5 | 5 |
| Available fraction / % | 31.25 | 31.25 | 31.25 |
| Host swap-out / MiB/s (supplied) | 0 | 0 | 0 |
| Nominal disk used fraction / % | 60 | 60 | 60 |
| Nominal disk remaining / GB | 200 | 200 | 200 |
| Disk IOPS (supplied) | 250 | 300 | 260 |
| Mean operation size / KiB (supplied) | 16 | 16 | 16 |
| Estimated device throughput / KiB/s | 4,000 | 4,800 | 4,160 |
| Estimated device throughput / MiB/s | 3.90625 | 4.6875 | 4.0625 |
| Estimated device throughput / MB/s | 4.096 | 4.9152 | 4.25984 |
| Mean `await` / ms (supplied) | 2 | 3 | 2 |
| Estimated mean outstanding I/O / operations | 0.5 | 0.9 | 0.52 |

Memory available fraction in all windows is $100(5/16)=31.25\%$. The fixture reports zero host swap-out, not a complete memory-pressure or per-service fault profile. It does not provide swap-in, service memory limit, resident memory, reclaim rate, memory pressure or memory bandwidth. Host availability does not exclude service-local pressure.

Disk capacity accounting in each window: $100(300/500)=60\%$ used; $500-300=200$ GB nominal remaining. Capacity is decimal GB; this is not 200 GiB or guaranteed filesystem allocatable space.

Disk traffic estimate uses matched mean size and rate: $250\times16=4000$, $300\times16=4800$, $260\times16=4160$ KiB/s. Divide by 1024 for MiB/s: 3.90625, 4.6875 and 4.0625. Multiply the KiB/s figures by 1024 and divide by 1,000,000 for decimal MB/s: 4.096, 4.9152 and 4.25984. These are host device traffic estimates, not application throughput. The incident's IOPS is 20% above baseline, while mean await is 50% higher. Neither change determines the initiating cause.

Mean outstanding operations under the stable matched-scope approximation: $250\times(2/1000)=0.5$; $300\times(3/1000)=0.9$; $260\times(2/1000)=0.52$. This is estimated queue plus service concurrency at the device, not solely waiting operations, not application request backlog, and not a direct observation of an `aqu-sz` field. Low fractional mean counts do not guarantee absence of brief queues or tail latency.

There is no evidence of a full disk under the nominal capacity calculation. There is modestly increased host disk activity and mean latency during the incident. Without per-service I/O attribution, latency distribution, device errors and workload mix, neither a disk bottleneck nor disk health can be established definitively.

### 6.5 Host network and GPU evidence

| Quantity | Baseline | Incident | Supplied recovery |
|---|---:|---:|---:|
| NIC RX / MB/s | 10 | 10.5 | 10.25 |
| NIC TX / MB/s | 5 | 5.25 | 5 |
| NIC RX / Mb/s | 80 | 84 | 82 |
| NIC TX / Mb/s | 40 | 42 | 40 |
| Nominal RX rate fraction / % | 8 | 8.4 | 8.2 |
| NIC drops (supplied) | 0 | 0 | 0 |
| GPU telemetry (supplied) | UNKNOWN | UNKNOWN | UNKNOWN |

RX calculations: $200/20=10$, $210/20=10.5$, $205/20=10.25$ MB/s. TX calculations: $100/20=5$, $105/20=5.25$, $100/20=5$ MB/s. Multiplication by 8 gives 80, 84, 82 Mb/s RX and 40, 42, 40 Mb/s TX. The stated nominal link is 1000 Mb/s, giving RX fractions of $100(80/1000)=8\%$, $100(84/1000)=8.4\%$ and $100(82/1000)=8.2\%$. These are nominal directional fractions, not exact wire utilization or service-attributed traffic. A reported zero drop count is not proof of zero end-to-end loss, retransmissions or remote waiting. The fixture supplies no RTT, transport or upstream timing.

Do not infer GPU presence, absence, idleness, memory occupancy, computational efficiency or accelerator causation. All GPU interpretations requiring missing evidence remain UNKNOWN. A complete report can explicitly state that unknown; purchasing a GPU or inspecting one is not required.

### 6.6 Performance visualization and timeline

The following separate panels use independent units and scales. The exact labels are the quantitative evidence; rounded bar lengths are an illustration only.

```text
Goodput proxy (requests/s; about 3 requests/s per #)
Baseline   59.7 | ####################
Incident   55.5 | ###################
Recovery   59.6 | ####################

Successful-request p95 (ms; about 20 ms per #)
Baseline     90 | #####
Incident    440 | ######################
Recovery    105 | #####

Throttled-period fraction (%; 5 percentage points per #)
Baseline      0 |
Incident     90 | ##################
Recovery      0 |
```

The application table in §6.2 and CPU table in §6.3 supply exact values. These panels compare different quantities rather than imply a shared numerical scale. A small goodput decline can coexist with a large latency increase, even when completion counts do not change.

| UTC event | Window relationship | Supplied observation | Interpretation / limit |
|---|---|---|---|
| 12:00:02Z | Baseline | Worker progress OK | Positive sample, not a full baseline trace |
| 12:04:50Z | 10 s before incident window | Limited quota profile recorded | Possible explanatory configuration transition |
| 12:05:03Z | Incident, 3 s from start | Queue delay high | Evidence of waiting, no duration or specific cause |
| 12:05:07Z | Incident, 7 s from start | Request timeout | Observed symptom; timeout location/cause unverified |
| 12:09:50Z | 10 s before recovery window | Reference quota profile recorded | Supplied transition back to reference |
| 12:10:04Z | Recovery, 4 s from start | Worker progress OK | Positive sample; not semantic validation or permanent resolution |

The event order is consistent with the limited profile preceding queue delay and timeout, then a reference-profile replay with improved outcomes. There is no full trace, raw event distribution or exact date. Averages over the 20-second windows do not identify precise onset or recovery timestamps.

### 6.7 Hypothesis evaluation

A defensible investigation could organize the following five hypotheses. At least three well-developed alternatives are required; the exact number beyond three is not scored separately.

| ID and mechanism | Support | Evidence weakening it / limit | Prediction and falsifier | Authorized next evidence |
|---|---|---|---|---|
| H1: configured CPU entitlement limits worker execution, raising runnable waiting and request latency | Limited profile precedes incident; quota-relative budget fully used; throttled periods and runnable count rise; reference replay improves | No per-request CPU wait, throttling-duration or thread attribution; replay is not an independent experiment | At matched work, limited profile should increase service CPU-budget pressure and scheduler wait. If aligned per-service timing shows no scheduler wait and requests wait predominantly elsewhere, reduce confidence | Platform owner: effective quota hierarchy, aligned usage, throttling frequency/duration and per-service scheduling/queue timing |
| H2: independent storage path latency or contention | Host IOPS and await rise during incident | Modest aggregate changes; nominal capacity not exhausted; no per-service I/O attribution | Storage-stage latency and service-attributed I/O waits should increase even with equivalent CPU entitlement. Normal attributed read/write timing during the slow requests weakens H2 | Storage/service owner: aligned service I/O attribution, latency distributions, device error evidence |
| H3: network path or remote dependency delay | Timeout occurs; aggregate NIC traffic changes | Zero reported local drops and modest nominal rates do not support a large local link overload; remote dependency timing absent | Service-stage transport/remote timing or retries should worsen during incident. Matched normal remote and transport timings while local queue delay rises weaken H3 | Application/network owner: per-stage timing and matched upstream/transport summaries |
| H4: service-local memory pressure | Possible independently of host available RAM | Stable host available RAM and zero host swap-out provide no clear supporting host-level change; service-level memory absent | Local memory limits, faults or pressure should coincide with waiting. Normal scoped memory behavior during incident weakens H4 | Service/platform owner: service memory limits, usage, faults and pressure |
| H5: worker contention or application scheduling behavior unrelated to entitlement | Queue-delay event and more runnable tasks are compatible | Declared matched workload/model and profile reversal favor H1; no lock or worker trace | Thread contention persists with adequate quota, or stage wait occurs in software coordination rather than CPU scheduling. Normal attributed lock/worker timing weakens H5 | Application owner: per-thread progress, queue and dependency timing with matched versions |

**Ranked conclusion:** H1 is the best-supported mechanism within the supplied synthetic case, not an independently established physical root cause. It explains the divergence between the two CPU occupancy ratios and the increase in throttled periods alongside queueing and timeouts. H2–H5 remain alternatives or coexisting contributors. GPU involvement cannot be evaluated from missing telemetry. Neither the host I/O changes nor the local drop count provides complete service attribution. Avoid claiming that all other hypotheses have been disproved.

### 6.8 Minimal paper replay comparison

Use two conceptual profiles:

| Factor | Reference profile (baseline/recovery) | Limited profile (incident) |
|---|---|---|
| Configured entitlement | 4 CPU-equivalents | 1 CPU-equivalent |
| Visible CPU slots | 4 | 4 |
| Observation duration | 20 s | 20 s |
| Arrivals | 1,200 | 1,200 |
| Model version, input and expected output contract | Declared identical | Declared identical |

The explanatory factor is the configured CPU-time allowance. Predict, before comparing the replay, that limiting entitlement may increase runnable waiting, frequency of throttled periods, latency and failures even though visible occupancy falls. Conversely, the reference profile may reduce those symptoms. State what would weaken this hypothesis: for example, persistent request delay at the restored entitlement with no throttling and evidence that most waiting occurs in an independent storage or remote stage. The comparison does not imply that quota is the only possible changed environmental condition; hardware frequency, thread behavior, competing workloads, cache state, local memory constraints and external dependency timing are unverified. The replay is a supplied contrast, not a separately executed controlled trial. There is no live quota change, restart or benchmark.

### 6.9 Recovery verification

| Criterion | Threshold calculation | Recovery evidence | Evaluation |
|---|---|---|---|
| Goodput | $59.7\times0.95=56.715$ requests/s minimum | 59.6 requests/s | PASS |
| Successful p95 | $90\times1.20=108$ ms maximum | 105 ms | PASS |
| Failure fraction | At most 1% | $100(8/1200)=0.666666\ldots\%$ | PASS |
| Throttled periods | No periods with throttling observed | 0 of 200 | PASS (supplied replay) |
| Correctness | No new concern; sufficient output validation | Nonfailed count is only a proxy; semantic results unavailable | UNKNOWN |
| Security and regression | No new concern; sufficient verification | No independent checks provided | UNKNOWN |

The four numerical/observable requirements pass. Using unrounded thresholds, the goodput headroom above the minimum is $59.6-56.715=2.885$ requests/s. Successful p95 is 3 ms below the ceiling. Failure fraction is about 0.3333 percentage points below the maximum. No throttled period is reported during the supplied replay, which does not establish future absence of throttling.

Overall recovery remains **conditional** because correctness, security and regression evidence is missing. Do not call this a verified production service restoration. The performance improvement in the supplied replay does not establish permanent elimination of the cause. If actual output or safety checks failed, recovery acceptance would be denied despite these numerical passes.

### 6.10 Example handoff and evidence record

Example handoff (SUPPLIED-SYNTHETIC case, CALCULATED metrics): Case P shows a goodput reduction from 59.7 to 55.5 requests/s, a successful p95 increase from 90 to 440 ms and a completion failure fraction rising from 0.5% to 7.5% during the 12:05:00–12:05:20Z window. A service CPU entitlement constraint is strongly supported by the quota-relative occupancy, 180 of 200 throttled periods and runnable observations. Host memory, storage and network summaries cannot exclude service-level or remote constraints; GPU telemetry is UNKNOWN. The supplied reference-profile recovery satisfies all four numeric criteria, but correctness/security/regression verification remains pending. Request the authorized service/platform owner to review aligned effective entitlement and throttle-duration statistics, service scheduling/queue wait and output validation across comparable windows. If this were a real affected service, escalate the user impact to the responsible operator rather than change quotas or restart it. No real actions or observations were performed for this paper case.

Example reproducible evidence record:

```text
Evidence ID: P-CPU-I-01
Class: CALCULATED from SUPPLIED-SYNTHETIC inputs
Source: Case P table, Incident column; CPU time and entitlement rows
Scope: fictional service cgroup; 12:05:00–12:05:20Z (date UNKNOWN)
Inputs: 20 CPU-s, 1 CPU-equivalent entitlement, 20 s elapsed
Formula: service CPU time / (entitlement * elapsed time) * 100%
Calculation: 20 / (1 * 20) * 100% = 100%
Interpretation: full use of configured ideal aggregate CPU-time budget
Limit: not host utilization, delivered instructions or exact stall duration
```

### 6.11 Self-review and learning transfer

Compare your own report with this reference, not just the final arithmetic. Check that all required scope distinctions, unknowns, hypotheses, timeline events and recovery criteria are documented. A different hypothesis ordering may be defensible only with a clear evidence-based explanation. If you missed the distinction between CPU occupancy denominators, revisit Lesson 04, redo all three ratios independently and explain how they affect the diagnosis. For disk or network scope mistakes, revisit Lessons 06–07. For unsupported certainty, revisit Lessons 12–13 and rewrite the conclusion using explicit falsifiers and limits.

Do not award a score to the reference solution or assume your report passed simply because the reference values are available. Score your own independent dossier against the assessment contract. Retain your initial attempt and document corrections. The reference does not demonstrate that you performed the investigation independently.

</details>

## 7. Correction, reassessment and mastery verification

Use the assessment contract as written. Record full, half-rounded-down or zero scores for all seven categories; check all eight hard gates separately. If a required calculation or reasoning step is wrong, identify the cause of the error, revisit the relevant lesson and recalculate. If an actual safety or integrity violation occurred, stop, document and escalate where appropriate; a silent edit cannot erase the violation. Reassessment must follow the contract. Do not claim an acceptance decision while evidence is missing.

| Gap | Targeted remediation | Recheck |
|---|---|---|
| Wrong goodput or failure denominator | Lesson 01 and accounting worksheet | Explain completions, success proxy and population; recalculate all three windows |
| Incorrect visible/quota ratio or throttling interpretation | Lesson 04 | Explain CPU budgets and period count versus duration without notes |
| Confused memory or disk units/scope | Lessons 02, 05–06 | Recalculate headroom, device rates and outstanding count; name assumptions |
| Unsupported network or GPU conclusion | Lessons 03, 07 | Identify exact missing telemetry and a safe next request |
| Causal overstatement or incomplete hypothesis comparison | Lessons 12–13 | Develop a falsifier and rewrite the conclusion with limitations |
| Misclassified recovery outcome | Lessons 11, 13 | Reapply predeclared criteria without rounding or inventing output evidence |

Suggested private correction record:

```text
Attempt / date:
Affected task or rubric criterion:
Issue and underlying reason:
Original reasoning or calculation:
Corrected reasoning or calculation:
Evidence supporting the correction:
Recheck result / remaining limitation:
Updated score and hard-gate decision:
```

For a short oral defense, explain (1) why a service can have low visible-slot occupancy while using its full entitlement, (2) why throttled-period fraction is not lost CPU time, (3) how to interpret one competing I/O or network hypothesis, and (4) why numeric recovery is not unconditional recovery. Recalculate one of the derived values without consulting the answer. These are suggested preparation prompts for the module mastery check, not an additional scored rubric.

## 8. Completion and capstone handoff

Complete the project only when the independent report has been assessed at the suggested 80/100 threshold or higher, all hard gates pass, the four required resources are correctly addressed, GPU evidence status is explicit and all project tasks are fulfilled. Corrections must be documented and reassessed. The project can pass while incident recovery remains conditional. Mark your actual status accurately (PLANNED, IN PROGRESS, PENDING ASSESSMENT, REMEDIATION REQUIRED or PASSED). Do not label the project shipped or independently verified production work.

Retain the assessed dossier in your private workspace. In `19-Integrated-Capstone-and-Programming-Readiness/`, it may support the resource bottleneck analysis and incident diagnosis/recovery report as labeled synthetic evidence. Preserve its architecture diagram, source inputs, calculations, safety boundaries, recovery criteria and residual uncertainty. This project does not confer production operating authority or certify independent mastery of live system administration.

The next supporting file is `../learning-notes.md` in the module root. Proceed to it only when instructed; subsequently complete the formative questions and module review. Actual module mastery is determined by the module-level assessment, not by receiving this file.
