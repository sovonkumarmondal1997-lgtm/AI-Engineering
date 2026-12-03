# Module 17 — Independent practice and evidence

## 1. Purpose, prerequisites and learning objectives

| Curriculum level | Original designation |
|---|---|
| Discipline | `01-Computer Fundamentals/` |
| Stage | `01-Computer & Digital Foundation/` (Stage 0) |
| Category | `C06-System Performance Engineering and Integrated Assessment/` |
| Module | `17-System-Performance-Measurement-and-Troubleshooting/` |
| File | `Labs/02-independent-practice-and-evidence.md` |
| Exercise | Case I — independent diagnosis with incomplete evidence |
| Expected effort | Approximately 90–135 active minutes, within the 4–6 hour laboratory phase; allow additional time for remediation |
| Cost | No purchases or paid services required |

The guided laboratory taught you to calculate resource metrics and evaluate a working-set-growth hypothesis using supplied incident and recovery evidence. This laboratory tests whether you can transfer the method to a different incident without copying that explanation. It deliberately withholds some important metrics. Your objective is not to guess the hidden cause; it is to produce an accurate, reproducible investigation and identify what evidence would justify your next decision.

### 1.1 Admission

Complete Lessons 01–13, `Labs/README.md` and the guided laboratory before attempting this file. You should be able to:

- distinguish goodput from total completion rate, successful-request latency from failure latency, and a completion-based error fraction from an arrival-based metric;
- convert seconds, milliseconds, MB/s and Mb/s, and calculate aggregate CPU time fractions;
- interpret memory availability, paging activity, storage request latency and IOPS without equating utilization with saturation;
- distinguish interface traffic from request-level network performance, and GPU memory occupancy from GPU execution activity;
- use the simplified Roofline and fixed-workload acceleration models and compare small benchmark samples;
- write competing hypotheses, specify disconfirming evidence, protect diagnostic data and recognize escalation boundaries.

If a prerequisite is weak, review the matching lesson before starting. This is an independent exercise: attempt every task and save your initial reasoning before opening Section 9. Use a calculator for arithmetic; do not use the worked solution to populate the first attempt. Ask a mentor to check your reasoning only after you have attempted it. An incorrect first attempt is acceptable; unacknowledged errors in the final dossier are not.

### 1.2 Learning outcomes

By the end, you should independently be able to:

1. Preserve the original fixture, identify its scope and calculate impact and resource indicators using correct units and denominators.
2. Compare Case I with Case G without treating fictional systems as a matched experiment.
3. Explain how a remote stage can be slow even when the local interface is lightly loaded.
4. Develop at least two genuinely different, testable hypotheses and identify counterevidence or explicit evidence gaps.
5. Specify exactly two safe evidence requests, their owners, relevant populations, scope, time windows and decision value.
6. Design a paper-only minimal reproduction that separates remote processing delay from transport delay while preserving comparable work.
7. Calculate component speedup, a Roofline ceiling and descriptive benchmark summaries, and distinguish them from live measurements.
8. Deliver a sanitized evidence dossier and concise escalation handoff; explain why the cause remains unresolved.

## 2. Tools, authorization and evidence contract

### 2.1 Mandatory route — supplied evidence

Use the table and logs in Section 3, a calculator or paper, and optionally an existing private plain-text editor. No terminal, programming language, administrator access, GPU, network connection, new installation, cloud account or subscription is required. The data are fictional; no actual incident occurred. This independent route meets the intended practical-analysis objective, not live-system measurement competence.

Use a private, approved scratch location if saving your report. Keep a read-only copy of the fixture and a separate area for calculations. A report may be kept in your existing learning workspace; do not add new entries to the curriculum tree. Do not read actual customer records or export system logs.

### 2.2 Optional route — observation only

Optional observations are complementary, not substitutes for Case I. Follow `Labs/README.md`: use only already available tools on a healthy device that you own or have explicit authorization to inspect; no elevated permissions. The module-wide limit is three observation sessions of at most 30 seconds each, including any used in previous lessons or the guided lab. Do not reset that budget here. If no approved session remains, omit this route. No workload generation for system observations.

| Platform | Possible already-available observation | Boundary |
|---|---|---|
| Windows | Task Manager or Resource Monitor | Observe displayed metric names and scopes; no changes to processes, services or settings. |
| Linux | `uptime`, `free -h`, `vmstat 1 3`, `iostat -x 1 3` if installed, or `ip -s link` | Only existing read-only tools; first reports may summarize since boot rather than the requested interval. Do not install missing tools; redact identifying fields. |
| macOS | Activity Monitor CPU, Memory, Disk or Network; GPU History if supported | GUI labels depend on OS and hardware; do not assume equivalence to Linux counters. |
| GPU | Existing approved GPU monitoring tool or supported OS view | Device and engine scope must be recorded; no kernel launch, benchmark or model loading. |

Do not contact any endpoint, generate network traffic, capture packets, reproduce a real timeout, change CPU quotas, clear caches, disable swap or security, restart a service, delete files, fill storage, deliberately exhaust memory or induce hardware stress. If an optional observation is unavailable or unsafe, mark it UNKNOWN or not performed. Stop and notify the responsible owner for unexpected sustained slowdown, overheating, suspected data loss, exposed credentials, a real security issue, production impact or an authorization boundary. Optional local data must remain separate from the fictional fixture. Clean up only your own temporary scratch artifacts if needed and authorized; preserve your final sanitized learning report. Never delete system files or operational evidence.

### 2.3 Evidence labels

| Label | Use in this laboratory |
|---|---|
| OBSERVED | Optional, genuinely collected authorized local observation; separate from Case I. |
| SUPPLIED-SYNTHETIC | Original Case I table and logs, and explicitly fictional teaching fixtures. |
| CALCULATED | Arithmetic derived from identified inputs; state that Case I inputs are synthetic. |
| ESTIMATED | A prediction or approximation with assumptions, e.g. a model-based expectation; not an observed result. |
| SPECIFICATION | Documented hardware or standard value when applicable; the fictional nominal link rate is supplied, not a real manufacturer specification. |
| UNKNOWN | Missing, unsupported or uncollected value. Never substitute zero. |

A diagnostic hypothesis is an interpretation, not a new measurement. An expected result of a paper reproduction is a prediction, not an executed test. Record the evidence class, original inputs, calculation, scope, unit, time window, interpretation and limitation separately. Do not claim an independent real-world verification when the work uses supplied examples.

## 3. Case I — original independent incident fixture

The following fixture is the exercise input. Preserve it without edits. The reference and incident are comparable 10-second windows. The logs provide UTC event anchors, but exact metric-window endpoints and the calendar date are not specified. Do not invent them or assume that the first log in each group marks the start of its metrics window.

Work independently before checking the answer. Use this distinct synthetic case I. All windows are 10 s, matched scope, 4 logical CPUs, steady normal disk, 16 GiB RAM, 1 Gb/s nominal NIC; 500 attempted requests per window, all completed, counts include failures.

| Metric | Reference | Incident |
|---|---:|---:|
| Successful completions | 495 | 470 |
| p95 successful latency / ms | 70 | 330 |
| CPU busy resource-seconds | 12 | 13 |
| Maximum sampled per-CPU busy % | 55 | 65 |
| RAM available / GiB | 5 | 5 |
| Swap-out / MiB/s | 0 | 0 |
| Disk await / ms | 3 | 3 |
| Disk IOPS | 100 | 100 |
| NIC RX bytes delta / MB | 60 | 55 |
| NIC TX bytes delta / MB | 10 | 12 |
| Interface drop delta | 0 | 0 |
| Remote dependency p95 / ms | UNKNOWN | UNKNOWN |
| GPU busy / memory | UNKNOWN | UNKNOWN |

Synthetic log:
```text
11:00:00Z case=I stage=request outcome=ok
11:10:03Z case=I stage=remote_fetch outcome=slow
11:10:07Z case=I stage=remote_fetch outcome=timeout
```

### 3.1 Interpret the fixture contract before calculating

The 500 attempted requests in each window are all completed, including both successful and failed completions. The successful count is a proxy for useful work for this exercise; semantic correctness is not independently validated. The total completed population is 500 in each window. No end backlog is implied by the supplied arrival/completion accounting for these requests, but that does not rule out queueing *within* a window or other outstanding work outside the supplied population. Do not convert the supplied p95 summaries into individual latencies. The raw successful-request latency arrays are unavailable.

Four logical CPU slots define the nominal CPU-time denominator; no effective entitlement, throttling, thread-level progress, or frequency data are provided. `Maximum sampled per-CPU busy %` is a sampled maximum, not a proof that no core was ever saturated. The nominal 1 Gb/s NIC is a decimal rate; byte deltas are in decimal MB. The local interface counter is not an end-to-end path measurement. No disk operation size, queue depth, filesystem capacity or read/write breakdown is provided. A normal supplied disk summary is not proof that every operation was normal.

### 3.2 Conceptual investigation map

```text
                    observed request outcome / p95
                              |
                  local application / request stage
                    /          |            \
                 CPU          RAM         local disk
                    \          |            /
                       remote_fetch stage
                                |
                     local transport and NIC
                                |
                        network path / peer
                                |
                       remote service / queue

GPU role and activity: UNKNOWN (not assumed in this path)
Remote processing time and transport timing: UNKNOWN
```

This is a conceptual investigation boundary, not a verified deployment architecture. A remote-fetch duration may include local waits, connection establishment, transmission, remote queueing, processing, response transfer, and retry or timeout handling. Some of these may overlap. The logs do not tell us which part is slow. Your job is to separate plausible mechanisms with evidence, not assume the arrow diagram proves causality.

## 4. Independent investigation tasks

Complete this section before opening the answer guidance. Record your calculation traces, assumptions and uncertainty in your own dossier. You may use the formula reference in the laboratory README and the earlier lessons, but not the Case I answers until you finish your attempt.

### Task 1 — Define scope and symptom

1. Assign the case alias `I`, identify the two supplied windows and write the expected behavior using the reference metrics. State that the exact endpoints and date are UNKNOWN.
2. Describe the user-visible symptom using useful completions, failed completions and successful-request latency rather than assigning a resource fault.
3. Record the nominal host resources and identify which metrics refer to application outcomes, host resources, the local NIC or the missing remote dependency. Distinguish aggregate CPU time from a sampled individual-core maximum.
4. State the authorization boundary and evidence class. Draw or adapt the conceptual map in Section 3.2. Do not claim you inspected a real service.

### Task 2 — Normalize and calculate

For both windows, calculate:

- failed completions and total completion rate;
- successful throughput (goodput proxy) and completion-based error percentage;
- aggregate busy CPU percentage with the nominal four-slot denominator;
- available RAM fraction;
- RX and TX transfer rates in MB/s and Mb/s, separately;
- each direction's rate as a percentage of the nominal link rate, explicitly not measured wire utilization;
- p95 absolute difference, incident/reference ratio and percentage increase;
- goodput absolute and percentage change, and error-fraction difference in percentage points.

Use this unfilled worksheet. For each calculated result, show at least one full substitution for each metric family, then fill the second column. State the original source population and units.

| Derived quantity | Reference | Incident | Unit / denominator |
|---|---|---|---|
| Failed completions | ___ | ___ | requests |
| Total completion rate | ___ | ___ | requests/s |
| Goodput proxy | ___ | ___ | successful requests/s |
| Failed-completion fraction | ___ | ___ | % of completed requests |
| Nominal CPU-time budget | ___ | ___ | logical-CPU-seconds |
| Aggregate busy CPU fraction | ___ | ___ | % of nominal budget |
| Available RAM fraction | ___ | ___ | % of total RAM |
| RX rate | ___ | ___ | MB/s and Mb/s |
| TX rate | ___ | ___ | MB/s and Mb/s |
| RX nominal line-rate fraction | ___ | ___ | % |
| TX nominal line-rate fraction | ___ | ___ | % |
| Successful-request p95 | ___ | ___ | ms (supplied, not recalculated) |
| Remote dependency p95 | ___ | ___ | ms / UNKNOWN |
| GPU busy and memory | ___ | ___ | UNKNOWN if not supplied |

| Change metric | Your result | Interpretation |
|---|---|---|
| Goodput change, incident minus reference | ___ | ___ |
| Goodput percentage reduction | ___ | ___ |
| Error-fraction increase | ___ | percentage points |
| p95 absolute increase | ___ | ms |
| p95 incident/reference ratio | ___ | × |
| p95 percentage increase | ___ | % |

Helpful formulas, with all elapsed times in seconds unless stated otherwise:

- Failed completions = total completions − successful completions.
- Rate = completed quantity ÷ elapsed time.
- Failed fraction (%) = failed completions ÷ total completions × 100.
- CPU-time budget = logical CPU slots × elapsed seconds; nominal busy fraction (%) = busy CPU-seconds ÷ budget × 100.
- Available memory fraction (%) = available GiB ÷ total GiB × 100.
- Directional data rate (MB/s) = byte delta expressed in MB ÷ elapsed seconds; multiply by 8 for Mb/s.
- Nominal line-rate fraction (%) = directional Mb/s ÷ 1,000 Mb/s × 100.
- Change (%) = (incident − reference) ÷ reference × 100; a percentage reduction uses (reference − incident) instead.

Do not derive disk throughput from IOPS alone. Do not calculate queue depth from nonexistent direct observations, nor invent an operation size. An optional estimate using IOPS × mean await requires an approximately stable matched device scope and is not a measured queue; it is not required here. Do not calculate a remote p95 or GPU utilization from unrelated metrics.

### Task 3 — Build the timeline and compare with Case G

Arrange the original log entries chronologically and label them SUPPLIED-SYNTHETIC. Write what each says, what it does not say, and how the event group relates to the reference or incident summary. The two incident messages are four seconds apart; they are not necessarily events for the same request. A timestamp marks an event record, not a complete execution trace.

| Timestamp (UTC) | Stage | Direct observation | Possible implication | Limitation |
|---|---|---|---|---|
| 11:00:00Z | ___ | ___ | ___ | ___ |
| 11:10:03Z | ___ | ___ | ___ | ___ |
| 11:10:07Z | ___ | ___ | ___ | ___ |

Compare Case I with Case G using your completed guided dossier. Cover goodput, p95, CPU, memory, disk, NIC, GPU and missing evidence. Describe the *direction and context* of the changes. Do not compare raw rates as though the systems had identical workloads or durations. Case G used three 60-second windows; Case I uses two 10-second windows. Case G contains a supplied recovery replay; Case I does not.

Produce two small graphs or tables in your report: one for goodput and one for successful-request p95. Use labeled units and separate scales. Preserve the source values and clearly distinguish calculated results from supplied metrics. Optional additional charts must not silently map UNKNOWN values to zero.

### Task 4 — Develop competing hypotheses

Write at least two distinct hypotheses, including one involving remote processing or queueing and one involving local transport or network-path delay. You may include an application timing/retry or local resource explanation as an additional alternative. For each, state a mechanism rather than simply a resource name. Explain why it could cause slower completion and more failures under a matched request population. Then give one supporting observation, one existing contrary observation or limitation, one prediction and one specific disconfirming observation. If contrary evidence is absent, record UNKNOWN rather than inventing it. A plausible disconfirming observation is a prediction for a future check, not evidence already present.

| Hypothesis and mechanism | Supporting evidence | Counterevidence or gap | Prediction | Falsifier / confidence-reducing observation |
|---|---|---|---|---|
| H1: ___ | ___ | ___ | ___ | ___ |
| H2: ___ | ___ | ___ | ___ | ___ |
| Optional H3: ___ | ___ | ___ | ___ | ___ |

Explain why stable local disk and available-memory summaries reduce support for a Case-G-like mechanism but do not exclude all local problems. Explain why zero reported interface drops and low directional traffic do not establish a healthy remote path. A low sampled per-core maximum cannot rule out short bursts, scheduler delays or an unmeasured quota restriction. Missing GPU data must not be treated as evidence that GPU performance is good, bad or relevant to this workload.

### Task 5 — Request exactly two safe next pieces of evidence

Choose **exactly two** targeted evidence packages. For each, specify one responsible owner or authorized team, the population and measurement boundary, relevant units and time windows, the question it would answer, and how a positive or negative result would change your hypothesis ranking. Use the same reference and incident 10-second windows as the fixture once their exact endpoints are confirmed by the owner. Use the UTC log anchors to help identify them, not to invent endpoints. Request sanitized aggregate data or approved existing telemetry, not real request payloads, credentials, new packet captures or active tests.

| Evidence request | Owner | Scope, population and window | Requested measurement and units | Decision value and limitations |
|---|---|---|---|---|
| 1 | ___ | ___ | ___ | ___ |
| 2 | ___ | ___ | ___ | ___ |

Do not request access to real systems for this exercise; this is a hypothetical owner handoff. A high-value request should help distinguish two mechanisms rather than merely collect every available metric. The exact field names are less important than attribution, comparable windows and a clear discriminating prediction.

### Task 6 — Design a safe minimal reproduction on paper

Write a controlled synthetic timed-stage plan, not executable instructions for a network test. Make the baseline, remote-wait variant and transport-delay variant comparable in request shape, correct result contract, number of requests, timeout rule and all other assumed stages. Choose small nonnegative fictional stage durations. Assume sequential non-overlapping stages only for the teaching model. Keep local preparation and finalization fixed. Change one delay at a time. Predict end-to-end elapsed time and the stage-specific timing in each variant before describing your conclusion.

```text
Synthetic request -> local preparation -> transport wait -> remote wait
                  -> finalization -> synthetic outcome
```

In your plan, define whether `remote wait` represents upstream queue/processing and whether `transport wait` includes the outbound and return path; make the boundaries mutually exclusive. If you introduce a timeout, define its scope and whether the result arrives before the deadline. Do not manufacture actual traffic or sleep a process to simulate a fault. Use paper arithmetic. State what would distinguish the two variants if stage-specific measurements were available, and why an identical total duration can be consistent with different mechanisms. State why the synthetic demonstration cannot establish which mechanism caused Case I. No recovery replay is provided; do not create a measured recovery result.

### Task 7 — Decide escalation and prepare a handoff

Classify the incident as unresolved. Decide which owner should receive your initial handoff and why; note that the actual production severity, customer scope, persistence and organizational response policy are UNKNOWN. A real occurrence with continuing errors and timeouts warrants escalation to the responsible application/service owner, with the appropriate network or dependency owner engaged through authorized channels. Do not declare an emergency severity without an impact policy and evidence.

Write one paragraph containing case alias, reference/incident window descriptions, quantified impact, best-supported location of the symptom, competing mechanisms, the two evidence requests, remaining uncertainty, actions not taken and safe escalation decision. If this were an actual case, any recovery decision would require a comparable post-action measurement, correctness verification and authorized acceptance criteria. No recovery acceptance is assessable from Case I; mark it UNKNOWN or not evaluated. Do not copy the thresholds from Case G as if they were an agreed contract for Case I.

## 5. Independent mini-exercises

Attempt all five original exercises before checking answers. Show units, assumptions, substitutions and an interpretation. These are separate fictional calculations, not additional telemetry from Case I.

### A — Component acceleration (Lesson 10)

A 50 ms stage is reduced to 25 ms within a 200 ms sequential request. Calculate the new total time, end-to-end speedup and percentage reduction. Assume the same work, identical output contract, non-overlapping stages, unchanged remaining time and no extra overhead. Explain why accelerating the stage by 2× does not accelerate the full request by 2×.

### B — Roofline ceiling (Lessons 08–09)

A synthetic accelerator has peak arithmetic performance 400 GFLOP/s, sustainable memory bandwidth 100 GB/s and operational intensity 1.5 FLOP/B. Calculate the modeled roof, identify the tighter ceiling and explain why the actual achieved rate remains unknown. Match the precision, operation count and memory boundary; no hardware claim is being made. Calculate the ridge point as an additional check.

### C — Small-sample benchmark comparison (Lesson 11)

Supplied durations in milliseconds:

```text
Reference: [10,10,11,12,18]
Candidate: [9,9,10,11,17]
```

Compare the medians and raw variation (minimum, maximum and range); compute the median-time speedup ratio and percentage reduction. Keep all five values, including the slower observations. State at least one limitation. The input does not provide warmup, timer boundary, environment, trial order or independently verified output correctness; do not infer these. A descriptive improvement in the supplied numbers is not proof of a reproducible improvement in a real workload.

### D — Platform metric definitions (Lessons 04–07)

Record one plausible definition difference between two platforms. Name both metrics, units, population or time scope and the reason they should not be directly compared. For example, investigate the conceptual difference between a Linux load average and a Windows processor busy-time counter using the earlier lessons. No actual OS comparison needs to be executed. Explain why a matching label such as “CPU” is insufficient to establish comparability.

### E — Sanitized evidence record (Lessons 12–13)

Select one original Case I metric row. Fill in the evidence schema in Section 6.1. Include alias, window, scope, source, unit, raw value, interpretation and limitation. Use SUPPLIED-SYNTHETIC for the supplied row; any derived rate must be separately labeled CALCULATED from synthetic inputs. Never invent a system version, tool, calendar date or timestamp endpoint. A missing metric remains UNKNOWN even if the evidence record is otherwise complete.

## 6. Evidence dossier and deliverables

Deliver one sanitized report in your private learning workspace. Suggested internal organization (not additional curriculum files):

1. Scope, authorization, conceptual system map, prerequisites and evidence route.
2. Original fixture and log extracts, unchanged, with evidence labels.
3. Calculation worksheet, units, denominator, formula substitutions and impact charts or tables.
4. UTC event timeline, window limitations and comparison with Case G.
5. Competing hypotheses, predictions, counterevidence and confidence-reducing observations.
6. Exactly two owner-directed evidence requests and their decision value.
7. Synthetic minimal reproduction plan and predicted timing calculations.
8. Unresolved diagnosis, escalation handoff, recovery evidence status and remaining uncertainties.
9. Five mini-exercise answers, readiness/self-assessment and correction record.

Do not claim a live diagnostic measurement or incident resolution. Do not put real logs, usernames, access tokens, API keys, IP addresses, device identifiers, private file paths, request content or customer information into a shared dossier. A synthetic case alias is sufficient. When optional observations are available, store their sanitized records separately and do not use them as evidence for this case.

### 6.1 Evidence record template

```text
Record ID / case alias:
Evidence label:
Source (fixture row, log, tool, calculation inputs):
Timestamp with timezone / exact interval if known:
Window label and duration:
System scope / metric population:
OS, tool and version (if applicable and known):
Metric name, raw value and unit:
Workload definition and correctness status:
Calculation (if derived; keep raw evidence unchanged):
Interpretation:
Assumptions and limitations:
Privacy / authorization check:
```

For a supplied row, do not pretend that a monitoring tool generated the fixture. For an optional observed row, record the actual tool and sampling duration. For a calculated value, include a trace back to original evidence. For a hypothesis or prediction, clearly state its provisional status and the evidence required to evaluate it.

### 6.2 Independent attempt and correction log

Before checking the answer guide, record the date you performed the *learning exercise*, not an invented incident date. Keep your original attempt and record the following after reviewing it:

| Item | First attempt | Error or missing evidence | Corrected reasoning | Recheck outcome |
|---|---|---|---|---|
| ___ | ___ | ___ | ___ | ___ |

A good correction explains why the original reasoning was insufficient. For example, replacing a claim with UNKNOWN is appropriate when the required data were not supplied. Merely substituting the answer without being able to derive or explain it does not demonstrate mastery.

## 7. Completion and assessment gate

The gate follows the laboratory orientation: correct arithmetic and units, at least two competing hypotheses with counterevidence or explicitly identified gaps, explicit UNKNOWN where measurements are absent, no unauthorized actions, and an independent explanation of why Case I is unresolved. All required tasks and five mini-exercises must be addressed. The report is evaluated on reasoning and evidence integrity, not on agreement with a single favored hypothesis.

| Required capability | Evidence to check | Remediation if missing |
|---|---|---|
| Scope and safety | Synthetic route declared; no unsafe or unauthorized action; optional observations separate | Lesson 13 and laboratory README |
| Application metric calculation | Goodput, completion-based error fractions, p95 comparison and correct populations | Lessons 01–02 |
| Resource metric calculation | CPU denominator, RAM fraction, directional NIC rates; disk context not fabricated | Lessons 02, 04–07 |
| Interpretation and comparison | Case G versus I; no utilization-only cause claim; all missing data explicit | Lessons 03, 05–07 |
| Hypotheses | At least two mechanisms, supporting and contrary evidence, predictions and falsifiers | Lesson 12 |
| Evidence requests | Exactly two safe owner-directed requests with comparable scope, windows and decision value | Lessons 07, 12–13 |
| Reproduction plan | Paper-only controlled contrast of transport and upstream delay with comparable work | Lesson 12 |
| Mathematical transfer | All five mini-exercises, with model assumptions and reproducible reasoning | Lessons 02, 04, 08–11 |
| Handoff and uncertainty | Concise escalation report, unresolved cause, no recovery claim | Lesson 13 |
| Evidence integrity | Raw evidence unchanged; labels, units, time scope, source and limits preserved | Laboratory README and Lesson 12 |

Mark PASS only after all requirements are demonstrated. Mark REVISIT for correctable omissions and recalculate using changed inputs after targeted study. An unsafe action, fabricated measurement, secret exposure or claim of confirmed cause without adequate evidence invalidates the attempt until corrected and reassessed; stop any unsafe activity rather than continuing it. The authoring of this file does not establish that you personally passed the laboratory.

## 8. Before opening the answer guide

- [ ] I attempted all seven tasks and five mini-exercises independently.
- [ ] My original evidence and calculation trace are preserved.
- [ ] I have at least two different mechanisms, predictions and falsifiers.
- [ ] I requested exactly two pieces of additional evidence from appropriate owners.
- [ ] I distinguished the absence of measurements from measurements of zero.
- [ ] I have not executed a live reproduction or claimed an actual recovery.

If you cannot check an item, return to the corresponding task first. The following reference answers are for self-correction only.

## 9. Reference answer guidance — open after independent attempt

<details>
<summary>Open Case I worked checks and the five mini-exercise answers</summary>

### 9.1 Application and resource calculations

Each window contains 500 total completions over 10 s. Therefore the reference and incident both complete 50 requests/s including failures. Success alone falls, which is why total throughput can hide a user-facing problem.

| Derived quantity | Reference | Incident |
|---|---:|---:|
| Failed completions | 500 − 495 = 5 | 500 − 470 = 30 |
| Completion rate | 50/s | 50/s |
| Goodput proxy | 495/10 = 49.5/s | 470/10 = 47/s |
| Failed-completion fraction | 5/500 = 1% | 30/500 = 6% |
| Nominal CPU-time budget | 4 × 10 = 40 CPU-s | 40 CPU-s |
| Nominal CPU busy fraction | 12/40 = 30% | 13/40 = 32.5% |
| RAM available fraction | 5/16 = 31.25% | 31.25% |
| RX rate | 60/10 = 6 MB/s = 48 Mb/s | 55/10 = 5.5 MB/s = 44 Mb/s |
| TX rate | 10/10 = 1 MB/s = 8 Mb/s | 12/10 = 1.2 MB/s = 9.6 Mb/s |
| RX nominal line fraction | 48/1000 = 4.8% | 44/1000 = 4.4% |
| TX nominal line fraction | 8/1000 = 0.8% | 9.6/1000 = 0.96% |
| Remote p95 | UNKNOWN | UNKNOWN |
| GPU busy / memory | UNKNOWN | UNKNOWN |

Multiply decimal fractions by 100 to express percentages. The nominal link fractions compare directional interface-accounted rates with a stated line capacity; they do not directly measure wire utilization or application goodput. The CPU values are normalized to the nominal logical-slot budget, not a verified quota. The maximum sampled per-CPU busy readings remain 55% and 65% as supplied. Neither excludes unobserved spikes. The memory available fraction is an accounting indicator, not guaranteed allocation headroom. Disk `await` and IOPS are unchanged (3 ms and 100 IOPS); no disk throughput can be derived without operation size or byte counts. GPU activity and role are not established.

Impact calculations:

- Goodput difference = 47 − 49.5 = −2.5 successful requests/s; relative reduction = 2.5/49.5 × 100 ≈ 5.05%.
- Failed fraction increase = 6% − 1% = 5 percentage points (six times the reference fraction; a 500% relative increase).
- Successful p95 increase = 330 − 70 = 260 ms; ratio = 330/70 ≈ 4.714×; percentage increase = 260/70 × 100 ≈ 371.43%.
- No net outstanding requests from the supplied 500-request populations remain at the end under the given completion accounting. Internal waiting remains possible. The p95 is a supplied summary, not recalculated from raw observations. Neither semantic correctness nor the statistical reliability of the percentile estimate can be independently assessed.

Example graphs (rounded bar lengths, separate units; numbers authoritative):

```text
Goodput proxy (successful requests/s; about 5/s per #)
Reference 49.5 | ##########
Incident  47.0 | #########
```

```text
Successful-request p95 (ms; about 20 ms per #)
Reference   70 | ####
Incident   330 | #################
```

### 9.2 Timeline and Case G comparison

| Event anchor | Supplied observation | Interpretation boundary |
|---|---|---|
| 11:00:00Z | Request outcome ok | A logged successful outcome, not a proof that all reference requests succeeded. |
| 11:10:03Z | Remote-fetch outcome slow | Locates a reported slow stage, not the underlying network or upstream cause. |
| 11:10:07Z | Remote-fetch outcome timeout | Failure symptom; same request identity, configured deadline and exact mechanism are unknown. |

The last two event records are four seconds apart. This is not the duration of a request; their correlation identifiers are absent. Timezone is UTC, but the date, clock alignment and exact window endpoints are not provided.

Case G had a much larger relative goodput decline, increased memory pressure, active paging and increased storage latency/queueing, together with a working-set configuration change and a supplied recovery replay. Case I has stable available memory, zero supplied swap-out, steady disk summaries, and an explicit remote-fetch symptom. The CPU fraction rises modestly in I rather than falling as in G. G showed falling GPU activity; I has no GPU measurements. In both cases NIC throughput alone cannot rule out path delay. The supplied Case G working-set hypothesis is better supported by its own fixture; it must not be transferred to Case I as a conclusion. Recall the unresolved swap-backing/device-accounting limitation in the guided case: its host paging volume cannot automatically be attributed to the reported SSD. I lacks comparable mechanism-specific evidence and any recovery replay. The cases use different populations and window lengths, so compare patterns, not absolute system capacity.

### 9.3 Hypotheses and two evidence requests

| Hypothesis | Support and limits | Prediction | Confidence-reducing evidence |
|---|---|---|---|
| H1: remote service queue or processing delay | Slow/timeout logs at remote_fetch; local memory and disk summaries unchanged. Actual upstream durations are missing, so not confirmed. | Upstream queue or processing times rise for the affected requests during incident. | Comparable per-request upstream timings remain normal, while attributed transport or local waiting increases enough to explain the delay. |
| H2: local transport or network-path delay | Same logs; local drops zero and nominal RX fraction low, but neither captures the full path. Actual transport delay/retry data missing. | Connection, retransmission, path or transport waits increase for the affected requests. | Attributed transport timing and retry behavior remain comparable while upstream wait explains the increased stage duration. |
| H3 (optional): application-local wait or retry handling | Stage-level timeout may include local waits; aggregate CPU is not saturated by supplied averages. Thread queues, quotas, retry counts and stage boundaries are unknown. | Local scheduling, connection pool waiting or retry/backoff time rises. | Matched local timings remain stable and an independently attributed upstream or transport delay accounts for the symptom. |

Prioritize the remote-fetch *stage* for investigation, not a confirmed remote-server or network fault. H1 and H2 both remain plausible. A different ordering is acceptable if justified without invented evidence.

Exactly two example evidence packages:

| Request | Responsible owner | Scope and window | Decision value |
|---|---|---|---|
| 1. Sanitized per-stage duration and timeout distribution, including local wait/retry timing where already recorded | Authorized application/service owner | Case I request population, matched reference and incident 10 s windows located using UTC anchors and confirmed endpoints; ms and timeout counts, with success/failure populations separated | Tests whether delay is actually concentrated in remote_fetch versus another local stage; identifies retry or timeout contribution. |
| 2. Matched transport and upstream timing attribution for the affected dependency | Authorized network/dependency owner coordinating with its counterpart if needed | Same affected request population where correlation is possible, both confirmed windows; existing transport-wait/retransmission and upstream queue/processing summaries with defined units, no payloads | Distinguishes H1 from H2 if the timing boundaries and coverage are comparable; missing attribution keeps both unresolved. |

These are hypothetical requests for already collected, approved evidence. They do not authorize packet capture, active probes or accessing a service. If timing attribution is unavailable, retain UNKNOWN and escalate rather than claiming that no delay exists.

### 9.4 Minimal reproduction example — predictions only

Assume four non-overlapping synthetic stage durations in milliseconds, identical work and result contract, no retries, and a fictional full-request deadline of 250 ms. Only one delay changes per variant. Transport is the combined outgoing and return transport time, excluding upstream wait; upstream wait includes remote queue and processing. The variants are independent paper calculations, not telemetry and not a calibrated reconstruction of Case I's p95.

| Stage | Reference plan | Remote-wait variant | Transport-delay variant |
|---|---:|---:|---:|
| Local preparation | 10 | 10 | 10 |
| Transport | 20 | 20 | 280 |
| Upstream wait | 30 | 290 | 30 |
| Finalization | 10 | 10 | 10 |
| Predicted completion time without deadline | 70 | 330 | 330 |
| Predicted result by deadline | Yes | No | No |

Reference total = 10 + 20 + 30 + 10 = 70 ms. In each variant the changed stage adds 260 ms, yielding a hypothetical 330 ms completion without a deadline. A 250 ms deadline prevents a timely result in either variant. The observed duration of a timed-out request depends on cancellation and reporting semantics; do not assert it must be 330 ms. An instrumented timing breakdown would distinguish the two modeled mechanisms; end-to-end duration alone cannot. This demonstration makes no claim about actual Case I timeout policy or individual latency samples. No service, process, GPU or network is used.

### 9.5 Example escalation handoff

Case I is an unresolved supplied synthetic incident with two matched 10-second summaries anchored by UTC logs (exact endpoints and date unknown). Successful throughput fell from 49.5 to 47/s, failed-completion fraction rose from 1% to 6%, and successful p95 rose from 70 to 330 ms. Remote-fetch slowness and timeouts identify a stage requiring investigation, but remote queue/processing delay, transport delay and local application waits remain plausible; stable local disk/memory summaries and low NIC traffic do not establish causation. Escalate to the application/service owner and request the matched stage/timeout distribution and the authorized network/dependency owner's matched transport/upstream timing attribution. GPU and remote p95 are UNKNOWN; no actual intervention, probe, recovery replay or verified root cause exists. If this were a persistent live issue, the responsible owner should assess impact under their escalation policy and authorize any further investigation or recovery checks.

### 9.6 Mini-exercise solutions

**A.** Unaffected time = 200 − 50 = 150 ms. New total = 150 + 25 = 175 ms. Speedup = 200/175 ≈ 1.143×. Time reduction = 25/200 × 100 = 12.5%. The stage is twice as fast, but most of the request time remains unchanged. These results depend on sequential work and no added overhead.

**B.** Memory ceiling = 100 GB/s × 1.5 FLOP/B = 150 GFLOP/s. Roof = min(400,150) = 150 GFLOP/s. Ridge = 400/100 = 4 FLOP/B. At 1.5 FLOP/B the bandwidth ceiling is tighter, but the real achieved rate or actual bottleneck is UNKNOWN. The model assumes matched operation/byte conventions, precision and memory boundary.

**C.** Both arrays are sorted already. Medians are 11 and 10 ms. Reference min/max = 10/18 ms; candidate = 9/17 ms. Each range is 8 ms. Median ratio = 11/10 = 1.1×; median time reduction = 1/11 × 100 ≈ 9.09%. Optional means = 61/5 = 12.2 ms and 56/5 = 11.2 ms. Keep every sample. The sample count is five in each condition and the timing contract, output correctness and environmental context are not provided. The descriptive difference alone does not justify a significance or production-performance claim.

**D.** A Linux load average summarizes runnable and uninterruptible task demand over a smoothed time horizon (not a busy percentage); Windows `Processor(_Total)\% Processor Time` represents average processor busy time across processors for its measurement scope. A Linux load of 2 and a Windows busy fraction of 2% are not interchangeable. Record the specific tool/version when performing an actual measurement; none was run here.

**E.** Example sanitized evidence record:

```text
Record ID: I-NIC-RX-INC / case I
Evidence label: SUPPLIED-SYNTHETIC
Source: original fixture, NIC RX bytes delta row
Timestamp: UTC incident log anchors 11:10:03Z / 11:10:07Z;
           exact metric interval endpoints and calendar date UNKNOWN
Window: incident, 10 s
Scope: supplied local network interface (identity UNKNOWN)
OS/tool/version: UNKNOWN; fictional summary
Raw metric: RX byte delta = 55 MB (decimal)
Workload: 500 attempted/completed requests; 470 successful;
          semantic correctness independently unverified
Interpretation: received traffic recorded over incident window
Limitation: no upstream timing, wire-level coverage or application attribution
Privacy: synthetic alias only; no real logs or identifiers
```

A separate CALCULATED record may report RX = 55 MB / 10 s = 5.5 MB/s = 44 Mb/s, about 4.4% of the nominal 1 Gb/s link. The source remains synthetic. This rate does not diagnose path health.

</details>

## 10. Remediation and laboratory completion

If your initial attempt missed a core requirement, study the relevant lesson from Section 7, then attempt a changed-input exercise without copying the reference values. Example remediation-only data (separate from Case I): a 20 s interval has 800 total completions, 760 successes, four logical CPU slots, 24 busy CPU-seconds and 100 MB received. Calculate the successful rate, failed fraction, nominal CPU utilization and RX rate. Check only after attempting: 38/s, 5%, 30%, 5 MB/s (40 Mb/s). These calculations do not establish a bottleneck. Write two hypothetical explanations and a confidence-reducing observation for each using only the stated information; no resource diagnosis is provided. For a reasoning gap, redo the two-hypothesis and two-request exercises with different fictional stage delays, explaining why the outcomes remain inconclusive without attribution.

Before proceeding, verify that both Case G and Case I are complete, all required calculations and reasoning are correct, the original fixtures are preserved, and all safety and integrity gates are met. Keep the two dossiers separate. The optional monitoring path is not a prerequisite. You may now mark the laboratory phase complete only if you have actually satisfied these conditions; reading the answer key is not completion.

## 11. Next scheduled learning file

`../Projects/README.md` — project orientation and evidence requirements. Read it and the project acceptance criteria before attempting the independent project. Case I demonstrates how to report an unresolved diagnosis under incomplete evidence; the project will require independent application of the same method to its own supplied scenario. Do not start the next phase until the laboratory gate is satisfied and you are ready to proceed.
