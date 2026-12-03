# Learning notes — System performance measurement and troubleshooting

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C06-System Performance Engineering and Integrated Assessment/`  
**Module:** `17-System-Performance-Measurement-and-Troubleshooting/`  
**File purpose:** learner-maintained notebook, error log, revision sheet and evidence tracker.

## 1. How to maintain this notebook

Initialize this file at orientation, then update it after each lesson, laboratory and project attempt. If you already have private notes, transfer only your own sanitized material into the relevant sections. This is not an additional theoretical lesson, a substitute for the supplied cases, or an answer key. The questions below are prompts, not completed learning records. All checkboxes and learner-entry fields are initially uncompleted; `—` means not yet recorded, not zero or successful completion.

Use paper or the existing private learning workspace established in Module 00. Keep your first attempt, your corrections and your recheck distinct. Record conclusions in your own words, not by copying the lesson or the worked solution. The purpose is to see whether you can reconstruct the reasoning independently and explain why a result is meaningful. If you cannot explain it, mark it for review instead of marking it as mastered.

### 1.1 Study cycle

```text
Read the scheduled lesson and check prerequisites
                    |
                    v
Close the explanation; reconstruct concept and calculation
                    |
                    v
Attempt the exercise; retain the first response
                    |
                    v
Compare with guidance; identify the specific mistake
                    |
                    v
Correct it; try an equivalent example without copying
                    |
                    v
Record mastery result, evidence and next checkpoint
                    |
                    +-- unresolved --> targeted prerequisite/lesson review
                    |                         |
                    |<------------------------+
                    v
Advance only after the relevant learning gate is satisfied
```

A lesson-level pass is not project acceptance or module mastery. An instructional file being available is not evidence of having studied it. Write the dates when you actually perform each activity.

### 1.2 Initialization and readiness

| Item | Learner entry |
|---|---|
| Start date and timezone | |
| Private workspace alias (not a personal absolute path) | |
| Planned study sessions | |
| Prerequisite lessons requiring review | |
| Evidence route (supplied evidence is mandatory) | |
| Optional observation authorization and availability, if applicable | |
| Next learning checkpoint | |

- [ ] Explain CPU core versus hardware thread, RAM versus storage, cache and basic process states.
- [ ] Explain bits versus bytes and local versus remote connections; navigate the approved private workspace.
- [ ] Independently convert 1,500 ms to seconds and eight bits to bytes, showing units.
- [ ] Before Lessons 08–09, revisit floating-point representation and multiply-accumulate operations from Modules 02 and 16.
- [ ] Before Lesson 12, demonstrate redaction using a synthetic log from Module 14.
- [ ] Read the module safety contract and `Labs/README.md` before optional observations.

Record remediation instead of checking any item that you cannot yet demonstrate.

### 1.3 Safety and evidence rules for all entries

The mandatory route uses supplied synthetic evidence. No GPU, paid infrastructure, installations, programming, administrative privileges or network access is needed. Paper and a calculator are sufficient. Do not use this notebook as permission to access a system, generate traffic, stress resources, induce faults, alter quotas, kill processes, clear caches, change settings or disable protections. Do not reproduce any supplied incident on a real system.

Optional local monitoring is read-only, using ordinary existing activity on a healthy, owned or explicitly authorized device and an already available tool. Respect the module-wide maximum of 30 seconds per observation session and three sessions total. The separate tiny optional benchmark is governed solely by its own limits in `Labs/01-diagnose-a-supplied-cpu-memory-disk-and-network-incident-guided-lab.md`; it is not required and this notebook authorizes no additional runs. If there is instability, overheating, suspected data loss, write errors, real service impact, a security concern or unclear authorization, stop and escalate to the responsible owner. Use the supplied route if the device is unavailable or unsuitable.

Do not save real log content, credentials, secrets, tokens, personal information, raw screenshots, internal addresses or private telemetry. Use synthetic records and privacy-safe summaries only. Never paste sensitive material into a notebook to redact it later. Record the safe provenance (lesson/case/row or authorized tool and metric), not a research bibliography. Retain the original supplied fixture in its designated file; keep learner calculations separate.

| Evidence label | How to use it in your notes |
|---|---|
| OBSERVED | Actual authorized observation with scope, tool, time, interval and unit; never use for a supplied case. |
| SUPPLIED-SYNTHETIC | Fictional metric, log or replay given by the learning material. |
| CALCULATED | Arithmetic derived from specified inputs; identify their evidence class as well. |
| ESTIMATED | Approximation under explicitly stated assumptions and limitations. |
| SPECIFICATION | Rated or standard value for a specified variant, not measured achieved performance. |
| UNKNOWN | Missing, inaccessible or ambiguous data. Do not substitute zero. |

For predicted outcomes or proposed checks, clearly write `prediction` or `plan`, not `OBSERVED`. A hypothesis is an explanation to test, not a measured result. Use `CALCULATED (SUPPLIED-SYNTHETIC inputs)` when deriving numbers from a case. A numerical threshold passing does not establish independent output correctness or unrestricted recovery acceptance.

## 2. Lesson notes

### 2.1 Reusable entry template

Copy this exact template for each new attempt or distinct concept. The preallocated entries below use the same fields. Record your first attempt before consulting any answer guidance. For a retake, add a dated entry; do not silently overwrite the original mistake.

```text
Lesson filename:
Date / prerequisite reviewed:
Concept in my own words:
Worked example (input, units, formula, substitution, result):
Evidence class / scope / source:
What I initially assumed incorrectly:
What the metric cannot tell me:
Alternate hypothesis / falsifier:
Safe practical evidence or supplied exercise:
Engineering application / trade-off:
Mastery result (pass / revisit):
Remediation and next checkpoint:
```

**How to fill the fields:** identify the precise scope (host, guest, process, container, device or request population), include denominators in formulas, and state assumptions. If the lesson does not involve a meaningful numerical calculation, write `not applicable` with a reason and give a worked reasoning example instead. A falsifier is evidence that would undermine a proposed explanation. It is not an instruction to create a fault. Use a supplied exercise or a safe paper-only prediction where appropriate. Record the pass/revisit result only after the lesson's own check.

### 2.2 Example entry — fictional demonstration only

The following entry is **not your completed work** and is not part of Cases G, I or P. Its values are supplied solely to demonstrate the recording format.

```text
Lesson filename: 02-time-units-clock-frequency-and-data-rate-calculations.md
Date / prerequisite reviewed: Example only; no study date or mastery claimed.
Concept in my own words: A byte rate and a bit rate describe the same data transfer with different units.
Worked example (input, units, formula, substitution, result):
  Input: 12 MB transferred in 600 ms (decimal MB).
  Duration: 600 / 1000 = 0.6 s.
  Rate = amount / duration = 12 MB / 0.6 s = 20 MB/s.
  Bit rate = 20 × 8 = 160 Mb/s.
  Reverse check: 20 MB/s × 0.6 s = 12 MB.
Evidence class / scope / source: SUPPLIED-SYNTHETIC input in this example;
  CALCULATED results; one hypothetical transfer, not physical link capacity.
What I initially assumed incorrectly: Example mistake — treating 20 MB/s as 20 Mb/s.
What the metric cannot tell me: Link saturation, protocol overhead, retransmissions,
  or whether this transfer is representative of other workloads.
Alternate hypothesis / falsifier: If an apparent transfer slowdown is blamed on
  the network alone, evidence of slow application preparation and unchanged
  matched transfer duration would weaken that explanation.
Safe practical evidence or supplied exercise: Paper calculation only.
Engineering application / trade-off: Compare data movement rates with consistent
  units before deciding whether faster network capacity could help.
Mastery result (pass / revisit): Not assessed — instructional example.
Remediation and next checkpoint: Learner independently solves a different example.
```

The example separates input, output, inference and unknowns. In your own entry also record the actual interval, population and measurement boundary when given. Do not claim a bandwidth upgrade is justified by a single transfer calculation.

### 2.3 Lesson coverage tracker

Use the tracker to find missing entries; it does not replace the detailed assessment fields.

| Lesson | Attempt date | Concept explained independently | Exercise checked | Pass / revisit | Recheck date |
|---|---|---|---|---|---|
| 01 | | | | | |
| 02 | | | | | |
| 03 | | | | | |
| 04 | | | | | |
| 05 | | | | | |
| 06 | | | | | |
| 07 | | | | | |
| 08 | | | | | |
| 09 | | | | | |
| 10 | | | | | |
| 11 | | | | | |
| 12 | | | | | |
| 13 | | | | | |

### 2.4 Lesson 01 — `01-latency-throughput-capacity-and-utilization.md`

**Retrieval prompt:** Explain latency versus goodput, capacity versus utilization, and how queueing or saturation changes observed behavior. State the population for a percentile and distinguish successful completions from verified correctness.

```text
Lesson filename: 01-latency-throughput-capacity-and-utilization.md
Date / prerequisite reviewed:
Concept in my own words:
Worked example (input, units, formula, substitution, result):
Evidence class / scope / source:
What I initially assumed incorrectly:
What the metric cannot tell me:
Alternate hypothesis / falsifier:
Safe practical evidence or supplied exercise:
Engineering application / trade-off:
Mastery result (pass / revisit):
Remediation and next checkpoint:
```

### 2.5 Lesson 02 — `02-time-units-clock-frequency-and-data-rate-calculations.md`

**Retrieval prompt:** Normalize ms, µs, s, Hz, decimal/binary data units and bit/byte rates. Write a dimensional check; distinguish cycles from instructions or operations.

```text
Lesson filename: 02-time-units-clock-frequency-and-data-rate-calculations.md
Date / prerequisite reviewed:
Concept in my own words:
Worked example (input, units, formula, substitution, result):
Evidence class / scope / source:
What I initially assumed incorrectly:
What the metric cannot tell me:
Alternate hypothesis / falsifier:
Safe practical evidence or supplied exercise:
Engineering application / trade-off:
Mastery result (pass / revisit):
Remediation and next checkpoint:
```

### 2.6 Lesson 03 — `03-cpu-bound-memory-bound-io-bound-and-network-bound-workloads.md`

**Retrieval prompt:** Compare CPU-bound, memory-bound, I/O-bound and network-bound work. Identify the constrained stage, a competing explanation and a safe discriminating check; explain why a workload can change classification.

```text
Lesson filename: 03-cpu-bound-memory-bound-io-bound-and-network-bound-workloads.md
Date / prerequisite reviewed:
Concept in my own words:
Worked example (input, units, formula, substitution, result):
Evidence class / scope / source:
What I initially assumed incorrectly:
What the metric cannot tell me:
Alternate hypothesis / falsifier:
Safe practical evidence or supplied exercise:
Engineering application / trade-off:
Mastery result (pass / revisit):
Remediation and next checkpoint:
```

### 2.7 Lesson 04 — `04-cpu-utilization-load-and-core-count-interpretation.md`

**Retrieval prompt:** Explain aggregate and per-core utilization, CPU time, load average, logical slots and configured entitlement. Distinguish occupancy of visible slots from entitlement-relative occupancy and throttling-period frequency from throttling duration.

```text
Lesson filename: 04-cpu-utilization-load-and-core-count-interpretation.md
Date / prerequisite reviewed:
Concept in my own words:
Worked example (input, units, formula, substitution, result):
Evidence class / scope / source:
What I initially assumed incorrectly:
What the metric cannot tell me:
Alternate hypothesis / falsifier:
Safe practical evidence or supplied exercise:
Engineering application / trade-off:
Mastery result (pass / revisit):
Remediation and next checkpoint:
```

### 2.8 Lesson 05 — `05-memory-usage-cache-pressure-and-swap-interpretation.md`

**Retrieval prompt:** Distinguish allocated, used and available memory, cache, reclaim, swap occupancy, swap activity and pressure. Explain why low free RAM alone does not diagnose a memory bottleneck.

```text
Lesson filename: 05-memory-usage-cache-pressure-and-swap-interpretation.md
Date / prerequisite reviewed:
Concept in my own words:
Worked example (input, units, formula, substitution, result):
Evidence class / scope / source:
What I initially assumed incorrectly:
What the metric cannot tell me:
Alternate hypothesis / falsifier:
Safe practical evidence or supplied exercise:
Engineering application / trade-off:
Mastery result (pass / revisit):
Remediation and next checkpoint:
```

### 2.9 Lesson 06 — `06-disk-capacity-io-latency-and-throughput-interpretation.md`

**Retrieval prompt:** Distinguish disk space, IOPS, transfer rate, latency and outstanding I/O. Identify device/window and explain when a queue estimate is approximate rather than an application backlog.

```text
Lesson filename: 06-disk-capacity-io-latency-and-throughput-interpretation.md
Date / prerequisite reviewed:
Concept in my own words:
Worked example (input, units, formula, substitution, result):
Evidence class / scope / source:
What I initially assumed incorrectly:
What the metric cannot tell me:
Alternate hypothesis / falsifier:
Safe practical evidence or supplied exercise:
Engineering application / trade-off:
Mastery result (pass / revisit):
Remediation and next checkpoint:
```

### 2.10 Lesson 07 — `07-network-and-gpu-metric-interpretation.md`

**Retrieval prompt:** Interpret directional interface counters, transfer rate and drops; distinguish link capacity from end-to-end performance. Distinguish GPU activity, memory occupancy and memory activity; mark absent telemetry UNKNOWN.

```text
Lesson filename: 07-network-and-gpu-metric-interpretation.md
Date / prerequisite reviewed:
Concept in my own words:
Worked example (input, units, formula, substitution, result):
Evidence class / scope / source:
What I initially assumed incorrectly:
What the metric cannot tell me:
Alternate hypothesis / falsifier:
Safe practical evidence or supplied exercise:
Engineering application / trade-off:
Mastery result (pass / revisit):
Remediation and next checkpoint:
```

### 2.11 Lesson 08 — `08-flops-versus-flop-per-second-and-peak-versus-achieved-performance.md`

**Retrieval prompt:** Distinguish FLOP count from FLOP/s, MAC accounting convention and peak from achieved performance. Specify numerical precision, workload and timing boundary before comparing rates.

```text
Lesson filename: 08-flops-versus-flop-per-second-and-peak-versus-achieved-performance.md
Date / prerequisite reviewed:
Concept in my own words:
Worked example (input, units, formula, substitution, result):
Evidence class / scope / source:
What I initially assumed incorrectly:
What the metric cannot tell me:
Alternate hypothesis / falsifier:
Safe practical evidence or supplied exercise:
Engineering application / trade-off:
Mastery result (pass / revisit):
Remediation and next checkpoint:
```

### 2.12 Lesson 09 — `09-compute-versus-memory-bandwidth-limits-roofline-intuition.md`

**Retrieval prompt:** Explain operational intensity, compute ceiling, bandwidth ceiling and the ridge point. State the traffic boundary and why a theoretical ceiling is not an achieved rate or a confirmed bottleneck.

```text
Lesson filename: 09-compute-versus-memory-bandwidth-limits-roofline-intuition.md
Date / prerequisite reviewed:
Concept in my own words:
Worked example (input, units, formula, substitution, result):
Evidence class / scope / source:
What I initially assumed incorrectly:
What the metric cannot tell me:
Alternate hypothesis / falsifier:
Safe practical evidence or supplied exercise:
Engineering application / trade-off:
Mastery result (pass / revisit):
Remediation and next checkpoint:
```

### 2.13 Lesson 10 — `10-speedup-and-amdahls-law-simple-examples.md`

**Retrieval prompt:** Explain fixed-workload speedup, serial and accelerated fractions, overhead, diminishing returns and resource-time. Distinguish latency improvement from throughput scaling across independent requests.

```text
Lesson filename: 10-speedup-and-amdahls-law-simple-examples.md
Date / prerequisite reviewed:
Concept in my own words:
Worked example (input, units, formula, substitution, result):
Evidence class / scope / source:
What I initially assumed incorrectly:
What the metric cannot tell me:
Alternate hypothesis / falsifier:
Safe practical evidence or supplied exercise:
Engineering application / trade-off:
Mastery result (pass / revisit):
Remediation and next checkpoint:
```

### 2.14 Lesson 11 — `11-benchmark-baselines-warmup-repeatability-and-variation.md`

**Retrieval prompt:** Explain matched baseline/candidate conditions, warmup, raw trials, median and variation. Preserve correctness checks and timing boundaries; explain what a small sample cannot establish.

```text
Lesson filename: 11-benchmark-baselines-warmup-repeatability-and-variation.md
Date / prerequisite reviewed:
Concept in my own words:
Worked example (input, units, formula, substitution, result):
Evidence class / scope / source:
What I initially assumed incorrectly:
What the metric cannot tell me:
Alternate hypothesis / falsifier:
Safe practical evidence or supplied exercise:
Engineering application / trade-off:
Mastery result (pass / revisit):
Remediation and next checkpoint:
```

### 2.15 Lesson 12 — `12-logs-symptoms-hypotheses-and-minimal-reproduction.md`

**Retrieval prompt:** Distinguish symptom, log event, metric, hypothesis and established cause. Align event and observation times, identify counterevidence, and design a safe minimal reproduction on paper.

```text
Lesson filename: 12-logs-symptoms-hypotheses-and-minimal-reproduction.md
Date / prerequisite reviewed:
Concept in my own words:
Worked example (input, units, formula, substitution, result):
Evidence class / scope / source:
What I initially assumed incorrectly:
What the metric cannot tell me:
Alternate hypothesis / falsifier:
Safe practical evidence or supplied exercise:
Engineering application / trade-off:
Mastery result (pass / revisit):
Remediation and next checkpoint:
```

### 2.16 Lesson 13 — `13-safe-troubleshooting-workflow-and-escalation.md`

**Retrieval prompt:** Explain authorization, hard stop, escalation, mitigation versus corrective action, and recovery verification. Define measurable acceptance conditions and state what remains unknown.

```text
Lesson filename: 13-safe-troubleshooting-workflow-and-escalation.md
Date / prerequisite reviewed:
Concept in my own words:
Worked example (input, units, formula, substitution, result):
Evidence class / scope / source:
What I initially assumed incorrectly:
What the metric cannot tell me:
Alternate hypothesis / falsifier:
Safe practical evidence or supplied exercise:
Engineering application / trade-off:
Mastery result (pass / revisit):
Remediation and next checkpoint:
```

## 3. Error log and targeted remediation

An error log is not a list of scores; it records why the first interpretation failed and how to avoid repeating it. Add a row whenever a mistake affects a unit, calculation, comparison, diagnostic claim or safety decision. Do not erase the initial attempt. Recompute dependent results and revise affected conclusions, graphs and recovery assessments before closing a correction.

### 3.1 Required error categories

| ID | Error pattern to watch for | Question to ask during review | My example / error record ID |
|---|---|---|---|
| E01 | Decimal/binary confusion | Did I use MB or MiB and the correct multiplier? | |
| E02 | Bit/byte confusion | Did I multiply or divide by eight in the right direction? | |
| E03 | Missing denominators | What population, interval, capacity or entitlement is the denominator? | |
| E04 | Percentile assumptions | Which observations and percentile convention were used? | |
| E05 | Averaging across incompatible populations | Are the distributions and sample counts comparable? Can the aggregate be derived from the raw observations? | |
| E06 | Comparing different metric scopes | Do the device, process, host, interval and metric definition match? | |
| E07 | Assuming high utilization equals bottleneck | Is there evidence of constrained useful work, waiting or backlog, and an alternative explanation? | |
| E08 | Confusing theoretical limit with achieved performance | Is this a model, specification or measured result under matched conditions? | |

Add further categories if needed, such as clock misalignment, comparing unsuccessful and successful requests, missing GPU evidence, ignoring warmup, confusing throttled-period counts with time, unsupported causal attribution or a safety/integrity violation.

### 3.2 Individual error record (copy as necessary)

```text
Error ID / category:
Lesson or case / task:
Attempt date:
Original answer or claim:
Original units, inputs, scope and evidence class:
Why the reasoning was incorrect:
Corrected formula or interpretation:
Independent recalculation or alternative explanation:
Affected conclusions or figures updated:
Targeted prerequisite or lesson to revisit:
New test/example attempted without copying:
Recheck date / result:
Status (open / resolved / escalate):
```

Example: in the fictional transfer in Section 2.2, labeling the calculated byte rate as a bit rate would understate the bit-rate number by a factor of eight. To close such an error, solve a different transfer example and reverse the conversion. The example is not a learner error record.

### 3.3 Remediation tracker

| Gap ID | Evidence location | Target lesson | Correction needed | Recheck task | Recheck date | Outcome |
|---|---|---|---|---|---|---|
| | | | | | | |
| | | | | | | |
| | | | | | | |

A safety or integrity failure is not a routine arithmetic mistake. Stop the affected activity, avoid further exposure, notify the responsible owner where appropriate, and do not mark the invalid attempt as passed. Reassessment must follow the applicable assessment contract.

## 4. Personal glossary

Write your own short definitions. Include one contrast and one practical interpretation or limitation. The cue terms below are deliberately not definitions. Add rows for terms that you find difficult; do not copy the lesson text.

| Term or contrast | My definition in my own words | Example / unit / scope | What it does not imply |
|---|---|---|---|
| Latency / throughput / goodput | | | |
| Capacity / utilization / saturation | | | |
| Queueing / backlog | | | |
| Mean / median / p95 | | | |
| Decimal / binary prefixes; bit / byte | | | |
| Clock frequency / cycle / instruction | | | |
| CPU-bound / memory-bound | | | |
| I/O-bound / network-bound | | | |
| CPU time / elapsed time | | | |
| Logical CPU slot / CPU entitlement | | | |
| Load average / CPU utilization | | | |
| Throttling period / throttling duration | | | |
| Available memory / cache / reclaim | | | |
| Swap occupancy / swap traffic / PSI | | | |
| Disk capacity / IOPS / await | | | |
| Disk transfer rate / outstanding I/O | | | |
| Network RX / TX / link capacity | | | |
| RTT / loss / local interface drops | | | |
| GPU activity / GPU memory occupancy | | | |
| FLOP / FLOP/s / MAC | | | |
| Peak / achieved rate | | | |
| Operational intensity / bandwidth ceiling / ridge point | | | |
| Serial fraction / acceleration / speedup | | | |
| Parallel efficiency / resource-time | | | |
| Baseline / candidate / warmup | | | |
| Repeatability / reproducibility / variation | | | |
| Symptom / mechanism / verified cause | | | |
| Hypothesis / prediction / counterevidence | | | |
| Minimal reproduction / confounder | | | |
| Mitigation / corrective action / recovery | | | |
| Authorization / stop condition / escalation | | | |
| Evidence class / scope / provenance | | | |

## 5. Laboratory and project evidence tracker

This notebook indexes your work. Keep the full evidence dossier in the approved private workspace; do not duplicate every supplied fixture or copy the reference solutions. Record a relative file name or a paper notebook page, not a sensitive absolute path. Evidence in a case remains synthetic even if you calculate its results correctly.

### 5.1 Required activities

| Activity and original file | First attempt / location | Evidence class and derived work | Key unresolved issue | Review / correction date | Assessment result |
|---|---|---|---|---|---|
| `Labs/README.md` — safety and readiness | | | | | |
| `Labs/01-diagnose-a-supplied-cpu-memory-disk-and-network-incident-guided-lab.md` — Case G | | | | | |
| `Labs/02-independent-practice-and-evidence.md` — Case I and mini-exercises | | | | | |
| `Projects/README.md` — project orientation | | | | | |
| `Projects/project-acceptance-criteria.md` — read before Case P | | | | | |
| `Projects/01-diagnose-a-supplied-cpu-memory-disk-and-network-incident.md` — Case P | | | | | |

Record the independent Case I and Case P attempt before opening their reference sections. Include case-specific data gaps and conclusions that remain conditional. A successful numerical comparison is not evidence that a real incident was fixed. Do not write the answer to Case I or Case P here before completing the independent investigation.

### 5.2 Evidence record (copy for each metric or supplied log event)

```text
Record ID / case or safe system alias:
Evidence class (and parent input class for derived results):
Timestamp, timezone, interval or UNKNOWN:
OS/tool/version if applicable, or UNKNOWN:
Scope and metric definition:
Workload, population and correctness status:
Raw value / units / safe provenance (case row, log ID or authorized metric):
Formula / variables / substitution / result with units:
Assumptions and uncertainty:
Interpretation and competing explanation:
Safe next check or missing evidence request:
Privacy review and intended owner, if applicable:
```

If times or GPU observations are not supplied, retain UNKNOWN. If input counts, time windows or device attribution are ambiguous, document the boundary rather than calculating an unsupported value. Avoid combining percentiles from different populations or attributing host-wide metrics to an individual service without evidence.

### 5.3 Hypothesis and reproduction planning worksheet

| Case / hypothesis ID | Proposed mechanism | Supporting evidence IDs | Contrary evidence / unknowns | Prediction and falsifier | Safe paper-only comparison | Current status / confidence |
|---|---|---|---|---|---|---|
| | | | | | | |
| | | | | | | |
| | | | | | | |

For Case P, record at least three competing hypotheses. The general project rubric mentions at least two, but the specific assignment requires three or more. Include CPU, memory, disk and network; explicitly state GPU evidence availability. A proposed test is not a performed test. For each proposed comparison, write the single factor under investigation, matched conditions, expected results under competing explanations, potential confounders, and what would justify escalation instead of further testing.

### 5.4 Optional local observation budget (not required)

This tracker is shared across the whole module; do not restart the allowance per lesson or laboratory. Leave blank if you choose the mandatory supplied route only. Enter a duration only after the authorized session actually occurs. The separate optional benchmark, if used, must be recorded under its own lab instructions and does not authorize extra monitoring sessions.

| Session | Actual date/time and timezone | Authorization / healthy device check | Actual duration (max 30 s) | Metric and scope | Sanitized evidence location / stop reason |
|---|---|---|---|---|---|
| 1 | | | | | |
| 2 | | | | | |
| 3 | | | | | |

Optional benchmark status / evidence location (if performed according to its own limits):

### 5.5 Project assessment record

Use `Projects/project-acceptance-criteria.md` as the scoring authority. Copy awarded points only after assessing the actual dossier; do not award yourself points for a blank worksheet. The following weights reproduce the seven-category rubric. The initial and revised scores remain separate.

| Assessment category | Maximum | First score | Revised score | Evidence location / correction |
|---|---:|---:|---:|---|
| Scope and safety | 10 | | | |
| Metric definition and calculations | 20 | | | |
| Resource and bottleneck interpretation | 20 | | | |
| Timeline and diagnostic design | 15 | | | |
| Benchmark/recovery comparability | 10 | | | |
| Evidence integrity and reproducibility | 15 | | | |
| Handoff and technical communication | 10 | | | |
| **Total** | **100** | | | |

Full credit is the category maximum; partial credit is half rounded down (10 → 5, 15 → 7, 20 → 10); zero is used for incorrect or missing core work, according to the contract. The proposed passing threshold is at least 80/100 **and** all mandatory hard gates and case-specific requirements satisfied. Record the assessment basis, not only the total.

| Mandatory hard gate (assessment contract) | Pass / fail / pending | Evidence or remediation |
|---|---|---|
| No destructive action | | |
| No privacy leak | | |
| No unauthorized access | | |
| No fabricated measurements | | |
| No synthetic evidence presented as live | | |
| No missing core resource analysis | | |
| No unacknowledged calculation errors in the final report | | |
| No unsupported claim of a verified underlying cause | | |

```text
All eight Case P tasks reviewed:
At least three competing hypotheses evaluated:
Explicit GPU evidence status:
Initial report location / initial assessment date:
Revised report location / re-review date:
Project assessment outcome (pending / pass / not passed):
Incident recovery outcome (separate; evidence and limits):
Outstanding remediation:
```

## 6. Build your one-page revision sheet

At the end of the lessons, reconstruct a compact formula sheet from memory on one page (paper or a single compact Markdown section). Use the following checklist of formula families to decide what belongs on it. Fill in the expressions yourself, then compare them against the relevant lessons. This avoids turning the notes into a second textbook or revealing answers to the independent assessment. Use short variable definitions, units, denominator, and one essential assumption for each family. Keep a longer calculation trace in your lesson notes if needed.

| Formula family | My formula / key units / assumption |
|---|---|
| Time conversion and decimal/binary data units | |
| Bit rate / byte rate; transfer duration; cycles and frequency | |
| Throughput, goodput, error fraction and backlog balance | |
| Utilization and capacity; CPU time / visible slots / entitlement | |
| Memory capacity fraction and swap transfer rate | |
| Disk capacity, IOPS, transfer rate and approximate outstanding I/O | |
| Directional network rate and link-relative utilization | |
| GPU memory occupancy and the distinction from GPU activity | |
| FLOP count, achieved FLOP/s and comparable peak-relative efficiency | |
| Operational intensity, Roofline ceiling and ridge point | |
| Amdahl speedup, limiting speedup, overhead, parallel efficiency | |
| Mean, median, range and the stated percentile convention | |
| Absolute and relative change; time reduction and cost/resource-time | |

Use one small reverse check to verify your units, e.g. rate × duration returns the original amount. Mark theoretical bounds, idealizations, or approximations explicitly. Keep a compact note that a zero denominator, missing measurement or unmatched workload can make a calculation undefined or inappropriate. Do not invent a universal formula for a platform metric whose definition is tool-dependent. A large sheet is not the goal; being able to reconstruct it is.

My finished revision sheet location / date:

## 7. Build your escalation decision diagram

Draw your own decision diagram from memory after Lesson 13. Include a branch for unsafe/unauthorized conditions, a branch for insufficient evidence, a comparison/recovery gate and an explicit endpoint for escalation. Use the following skeleton as a review guide **after** your first attempt, not as a real operational procedure.

```text
Define symptom, scope, authorization and impact
                         |
                         v
Hard stop / unclear authorization / real incident?
    | yes                         | no
    v                             v
Stop; preserve safe           Align baseline, evidence
information; notify owner     and competing hypotheses
                                  |
                                  v
                         Enough comparable evidence?
                         | no                | yes
                         v                   v
                 Request safe evidence     Plan a safe comparison
                 or escalate               (paper/supplied only)
                                             |
                                             v
                                    Evaluate supplied replay
                                    and acceptance conditions
                                     |          |          |
                                    fail      unknown     pass*
                                     |          |          |
                                     v          v          v
                                 Escalate    Pending     Document
                                 to owner    evidence    outcome

* Pass requires all relevant criteria, not only numerical improvement.
  At any stage, a hard stop overrides the rest of the workflow.
  No real remediation is authorized by this module.
```

In your diagram, include where you would record the proposed owner, uncertainty, risk, reversibility and the next safe check. Explain why a mitigation or a supplied recovery replay does not itself prove the underlying cause. Keep the escalation diagram with your notes for the integrated capstone.

```text
My diagram location / date:
Hard stop example and why it overrides other steps:
Missing evidence branch and why it matters:
Proposed owner / safe next check:
What would make recovery conditional:
```

## 8. Verify learning and prepare the module exit assessment

### 8.1 Two-concept notes verification (required by the learning-notes roadmap)

Select two different concepts from your own glossary or lesson notes. Close the notes. Explain each aloud using your own words, include an example or a calculation, and state one limitation. Only then reopen the notes and compare. Record gaps honestly; an oral explanation is not verified merely because you wrote it down. If studying alone, use self-review and label it as such; do not claim independent assessor validation.

| Concept selected | Date | Independent explanation accurate? | Example/units and limitation correct? | Gap and recheck date | Result |
|---|---|---|---|---|---|
| Concept 1: | | | | | |
| Concept 2: | | | | | |

This is a note-quality check, separate from the formal four-part module oral defense.

### 8.2 Module assessment readiness tracker

The proposed exit process belongs to `practice-questions.md` and `module-review-and-mastery-check.md`. Use this table to track outcomes after those activities, not to mark them completed in advance.

| Requirement | Roadmap criterion | Actual first attempt / evidence | Remediation and verified retry | Status |
|---|---|---|---|---|
| Lesson concepts | At least 11/13 accurate initially; all 13 accurate after remediation | | | |
| Formative arithmetic | Attempt all 26; suggested initial score ≥21/26; correct all missed items with units and reasoning | | | |
| Guided and independent labs | Complete Case G and Case I including evidence limitations and safety | | | |
| Independent project | Case P ≥80/100; all hard gates and case tasks satisfied | | | |
| Oral defense | One metric, one numerical example, one alternative hypothesis and one stop condition; all four correct | | | |
| Error log and handoff | Resolve gaps, record recheck dates, retain labeled dossier | | | |

For a failed concept or formative question, record the original response, targeted lesson, independently revised reasoning and recheck. A critical safety/integrity failure invalidates the affected attempt regardless of score. No optional live GPU or cloud work is required. Do not mark the module complete until the actual module review establishes mastery.

### 8.3 Completion and capstone handoff

- [ ] All 13 lesson notes contain my own explanations and independent examples or reasoning.
- [ ] Required eight error patterns reviewed; actual errors and rechecks recorded.
- [ ] Personal glossary completed in my own words.
- [ ] One-page formula revision sheet reconstructed and checked.
- [ ] Escalation diagram drawn and checked.
- [ ] Two selected concepts explained aloud without reading the notes.
- [ ] Case G and Case I evidence retained; Case P independently attempted and assessed under its contract.
- [ ] Formative and formal module assessments completed and all required remediation recorded.
- [ ] Synthetic dossier labeled accurately; any optional observation identified separately.
- [ ] No private logs or sensitive data retained in these notes.

```text
Final evidence dossier alias / private relative location:
Evidence class: (SUPPLIED-SYNTHETIC case; calculations explicitly derived)
Optional observation status (separate):
Recheck date and assessment basis:
Remaining limitations or gaps:
Module completion status (pending / assessed complete):
Capstone handoff note:
```

Carry the labeled dossier into `19-Integrated-Capstone-and-Programming-Readiness/`, particularly `07-cpu-gpu-storage-and-resource-bottleneck-analysis.md` and `08-incident-diagnosis-and-recovery-report.md`. Later operational Linux work belongs in Stage 1, not in this notebook. Keep the report's original uncertainty; it is not a production incident report.

## 9. Next scheduled file

Maintain this notebook while studying the module. The next file in the content-development sequence is `practice-questions.md`. Attempt those formative questions independently when available, then complete `module-review-and-mastery-check.md`. Receiving this template alone does not establish completed learning or module mastery.
