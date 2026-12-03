# Module Review and Mastery Check — System Performance Measurement and Troubleshooting

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/` (Stage 0)  
**Category:** `C06-System Performance Engineering and Integrated Assessment/`  
**Module:** `17-System-Performance-Measurement-and-Troubleshooting/`  
**File:** `module-review-and-mastery-check.md`  
**Purpose:** Final module-level assessment, remediation and evidence handoff.

## 1. Purpose, readiness and assessment boundaries

This is the final learning file for Module 17. Its purpose is to establish that you can explain, calculate, interpret and defend a performance investigation independently and safely. Reading all the files, memorizing a formula, obtaining a good project score or seeing a convincing chart is not sufficient by itself. You must demonstrate the entire chain from a clearly defined symptom to a proportionate conclusion, using correct mathematics and explicit evidence limitations.

At the end of this module you should be able to distinguish application outcomes from resource activity; compute comparable quantities with correct units; recognize when a measurement scope or denominator is misleading; reason about CPU, RAM, storage, networking and GPU behavior; use basic performance models without treating their predictions as measurements; design a fair benchmark on paper; and communicate a safe, falsifiable next step. You are not expected to perform production remediation, advanced kernel tracing, GPU kernel tuning, or statistical inference.

### 1.1 Required learning evidence before assessment

Use the following as a readiness checklist, not a declaration of work already completed. Open the linked documents to revisit particular gaps. The module's numerical lesson order is retained.

- [ ] Completed [module orientation](README.md) and its prerequisite checks.
- [ ] Studied Lessons 01–13 in order, including their examples, exercises and mastery checks.
- [ ] Maintained [learning notes](learning-notes.md), including the error log, personal glossary, formula sheet, escalation diagram and two-concept recall check.
- [ ] Read [laboratory orientation](Labs/README.md) and completed [Case G](Labs/01-diagnose-a-supplied-cpu-memory-disk-and-network-incident-guided-lab.md) and [Case I](Labs/02-independent-practice-and-evidence.md).
- [ ] Read [project orientation](Projects/README.md) and the [project acceptance criteria](Projects/project-acceptance-criteria.md) before independently completing [Case P](Projects/01-diagnose-a-supplied-cpu-memory-disk-and-network-incident.md).
- [ ] Attempted all 26 [formative practice questions](practice-questions.md) and preserved the original attempt for review.
- [ ] Have a private, sanitized dossier or equivalent paper evidence, including all known gaps and unresolved evidence limitations.

If a requirement is incomplete, revisit the specific file. Do not repeat the entire curriculum just because you missed one concept. If an assessor cannot inspect evidence, record `PENDING`, not a fabricated result. If you have not yet attempted an activity, leave its assessment blank.

### 1.2 Tools, time and safety

The complete assessment can be done on paper with a calculator or in a private local text editor. There is no mandatory programming, GPU, cloud account, paid software, elevated permission, Internet connection or live experiment. The roadmap's estimated 2–3 hours for the assessment phase includes the formative questions and this final review; practical work and remediation are separate. Do not rush an assessment to fit this estimate.

The mandatory path is supplied-evidence analysis. An optional observation already collected under the module's safety contract can be included as a separately labeled supplement. Do not restart or extend the observation allowance for this assessment: at most 30 seconds per session and three sessions across the entire module, only ordinary activity on an owned or explicitly authorized, healthy system. No observation is necessary here. If the device is hot, slow, battery-constrained, shared, managed or otherwise unsafe to use, prefer the supplied path; if a real system is in distress, stop and notify its responsible owner. Do not delay a real escalation to finish the assessment.

Do not install packages, elevate privileges, access external endpoints or another user's data, change CPU quotas, terminate processes, clear caches, adjust swap, fill a disk, start a stress test, capture packets, modify settings or disable security. A hypothetical owner-approved intervention in a supplied scenario is a plan, not authorization to execute it. Do not include raw personal logs, credentials, identifying device details or actual private paths in shared work. A critical safety or evidence-integrity violation invalidates the affected attempt regardless of score.

### 1.3 Evidence and outcome vocabulary

| Label | Meaning in this assessment |
|---|---|
| OBSERVED | Actual authorized observation with tool, scope, units, timestamp and interval. Keep it separate from fictional data. |
| SUPPLIED-SYNTHETIC | Original fictional metric, log, timed scenario or replay; no real incident is claimed. |
| CALCULATED | Derived from identified inputs with a reproducible formula, units and assumptions. Inherits the input evidence limitations. |
| ESTIMATED | Approximate model or prediction, with stated assumptions and uncertainty. |
| SPECIFICATION | Stated hardware/standard capability for an identified variant and conditions; not an achieved measurement. |
| UNKNOWN | Missing, unmeasured, ambiguous, inaccessible or unsupported; never silently replace with zero. |

Use `PASS`, `REVISIT` or `PENDING` for learning checks. Use `INVALID` for an attempt with a critical safety/integrity violation. Keep incident recovery outcomes separate: numerical recovery can pass while overall acceptance remains conditional, and recovery without a replay cannot be verified. A learner who accurately reports an unresolved diagnosis can demonstrate mastery.

## 2. Original module exit process

The following exit process and mastery-area mapping are the module's assessment basis. Later sections operationalize these requirements; they do not change their thresholds or introduce an additional weighted module score.

The proposed exit process combines conceptual recall, worked calculations, practical evidence and an oral defense. Do not mark the module complete just because you read this roadmap.

1. **Concept check:** explain the key distinctions from all 13 lessons without notes. Pass if at least 11 of 13 are accurate on first attempt; remediate remaining lessons and require all 13 explanations correct on retry.
2. **Formative arithmetic:** attempt the 26 questions and score one point each for correct reasoning and result (units required). Suggested formative pass ≥21/26, then correct all wrong items; verify independently.
3. **Practical:** complete the guided case, independent case I and project P. Project rubric ≥80/100, all safety/integrity gates passed, correct core resource interpretations and calculations. All required evidence labels, scope and limitations present.
4. **Oral defense:** randomly pick one metric definition, one numerical example, one alternative hypothesis and one stop condition. Explain why your conclusion follows, what would falsify it and what cannot be asserted. Recalculate without copying the answer. All four must be correct.
5. **Review and remediate:** document each gap, targeted lesson, revised calculation or explanation, and recheck date. A critical safety/integrity error invalidates the attempt regardless of score. No mandatory live GPU or cloud work.
6. **Handoff:** record evidence dossier path in private tracker, mark completion only once assessed, and carry the report into Module 19 as SUPPLIED-SYNTHETIC. Optional actual observation is independently labeled. Deeper Linux monitoring belongs in Stage 1.

| Mastery area | Required demonstration | Remediation |
|---|---|---|
| Metric literacy | Correct denominators, units and p95 population | 01–02 |
| Resource reasoning | Alternative hypotheses, CPU/memory/disk/network distinction, GPU caveats | 03–07 |
| Performance models | Count vs rate, bound vs measurement, fixed-workload speedup | 08–10 |
| Measurement discipline | Raw samples, warmup, correct output, matched conditions | 11 |
| Troubleshooting | Timeline, falsification, safe next check and escalation | 12–13 |
| Integration | Guided and independent cases, project rubric, explicit unknowns | Labs/ and Projects/ |

### 2.1 Assessment dependency and decision diagram

```text
Readiness evidence and original attempts available?
    no --> PENDING: collect or complete the specific missing work
    yes
     |
     v
Check safety / evidence integrity throughout the assessment
    critical violation --> INVALID attempt; stop, protect, escalate
    no known violation, verification available
     |
     +--> 13-concept recall --> first target 11/13; correct all 13
     +--> 26 formative questions --> suggested first target 21/26;
     |                              correct every missed item
     +--> Case G + Case I --> laboratory evidence and completion gate
     +--> Case P --> >=80/100, all 8 hard gates, all case requirements
     +--> Four-part oral defense --> all 4 correct
     |
     v
Any gap or missing evidence? --> targeted remediation or PENDING
     |                           retain original attempts and recheck
     no <----------------------- independently reassess corrected work
     |
     v
Record actual assessment, evidence basis and date in private notes
     |
     v
Module 19 handoff (SUPPLIED-SYNTHETIC; optional OBSERVED separate)
```

The branches represent distinct required demonstrations, not mutually compensating marks. For example, 100/100 on Case P does not compensate for failed oral defense. A missing mandatory item is pending or requires remediation; it is not proof of a violation. A known critical violation overrides all numerical scores. The first-attempt concept target and suggested formative target remain recorded as historical outcomes even after successful remediation.

## 3. Closed-book concept check — 13 lessons

### 3.1 How to conduct the check

Close the lesson files, formula sheet and reference answers. Read one prompt at a time, and explain the concept in your own words, either aloud to a reviewer or in writing before reviewing the key. Include the requested distinctions, a relevant example and the important limitation. Use a calculator for arithmetic only; it must not supply the definition or reasoning. If working alone, first preserve your explanation, then assess it against the key. Label the assessment as self-review, not an independent person's validation.

Award one point to each accurate explanation and zero to an incorrect or materially incomplete explanation. Correct terminology alone is not enough if the mechanism or inference is wrong. Equivalent wording is acceptable. Record the first score out of 13. The initial passing target is at least 11 correct; if lower, revisit the weak lessons and retry the complete concept check. In every case, remediate remaining gaps and require all 13 explanations to be correct on the verified retry. If all 13 were correct initially, no missed concept requires remediation. Use fresh examples or rephrased prompts for the retry, rather than copying the answer key. Retain the initial score and retry result separately.

### 3.2 Questions (do not open the key yet)

| ID | Lesson and prompt |
|---|---|
| C01 | **01 — Metrics:** Explain latency, completion throughput, goodput, capacity, utilization and saturation. Distinguish a successful-request p95 from a mean and from a maximum. Why can higher utilization coexist with lower goodput? |
| C02 | **02 — Units:** Explain decimal versus binary byte multiples, bits versus bytes, time units and clock frequency. Distinguish cycles from retired instructions. Give a dimensionally consistent data-rate conversion. |
| C03 | **03 — Workload classification:** Explain CPU-bound, memory-bound, I/O-bound and network-bound in terms of the resource or wait limiting the chosen outcome. Why can the classification change with workload size, hardware or phase? Give a competing explanation for a slow request. |
| C04 | **04 — CPU:** Explain aggregate utilization, per-core activity, Linux load average, visible logical slots and CPU entitlement. Show why a service can be quota-constrained even if a broader CPU average is low. Distinguish fraction of throttled periods from throttled duration. |
| C05 | **05 — Memory:** Distinguish total, available and free memory, cache, swap occupancy, swap traffic and memory pressure. Why does high occupied memory not prove a shortage? What evidence would support a pressure-related delay? |
| C06 | **06 — Storage:** Distinguish filesystem space from device activity, IOPS, data rate, operation size, `await` and average outstanding I/O. Why is a high device busy percentage or large transfer rate insufficient to establish the limiting device? |
| C07 | **07 — Network and GPU:** Explain directional traffic rates versus link capacity, RTT versus end-to-end latency, and local drops versus whole-path loss. Distinguish GPU activity, memory occupancy and arithmetic performance. What can you conclude if GPU telemetry is missing? |
| C08 | **08 — Floating point:** Explain FLOP count versus FLOP/s, precision, operation-count conventions and peak versus achieved rate. Give a simple FMA counting example under a stated convention. Why must the peak and achieved values use compatible conditions? |
| C09 | **09 — Roofline:** Explain operational intensity, memory bandwidth, compute ceiling and ridge point. What does the minimum of the bandwidth-derived and compute ceilings represent? Why does a point below the roof not prove the actual bottleneck? |
| C10 | **10 — Amdahl:** Explain baseline elapsed time, accelerated fraction, unaffected fraction, fixed-workload speedup and the limiting speedup. Distinguish a component acceleration from total system acceleration; explain overhead and independent-request throughput. |
| C11 | **11 — Benchmarks:** Explain a meaningful baseline, matched workload and correctness, timing boundary, warmup, repeated trials and variation. Explain why a minimum microbenchmark time cannot replace a user-facing latency distribution. |
| C12 | **12 — Diagnosis:** Distinguish a symptom, a log event, a hypothesis, a prediction, counterevidence and a verified cause. Explain timestamp alignment and a minimal reproduction plan; give an example of a falsifier. |
| C13 | **13 — Safe response:** Explain authorization, stop conditions, escalation, mitigation, corrective action and recovery verification. Why can a numeric recovery pass leave the overall decision conditional? Give one hard-stop example. |

### 3.3 Concept score record (learner completes)

| ID | First score (0/1) | Gap and lesson reference | Retry status and date | Evidence reference |
|---|---|---|---|---|
| C01 | | | | |
| C02 | | | | |
| C03 | | | | |
| C04 | | | | |
| C05 | | | | |
| C06 | | | | |
| C07 | | | | |
| C08 | | | | |
| C09 | | | | |
| C10 | | | | |
| C11 | | | | |
| C12 | | | | |
| C13 | | | | |

```text
Attempt date:
Original concept score: __ / 13
Initial target met? (yes/no/pending):
Gaps requiring correction:
Verified final explanations: __ / 13
Retry date and assessment basis:
Concept gate status:
```

### 3.4 Concept marking guide — open only after attempting all 13

<details>
<summary>Reveal essential distinctions and example reasoning</summary>

**C01.** Latency describes elapsed time per operation within defined endpoints; throughput counts completions per elapsed interval; goodput counts useful successful completions (with correctness established or explicitly assumed in a fictional calculation). Capacity is a defined limit or sustainable capability under constraints; utilization is consumed capacity/time relative to its denominator; saturation indicates waiting or pressure. A p95 is a percentile of a named population, not the mean or worst value. Example: retries may increase resource consumption while fewer correct requests complete. Define the population and scope before comparing the metrics. Award credit for all essential distinctions and a plausible example; do not accept “95% utilization means p95.”

**C02.** Decimal MB = 1,000,000 bytes; MiB = 1,048,576 bytes; eight bits make one byte. One millisecond = 0.001 seconds. Hertz counts cycles per second, not completed instructions per second. Different instructions, stalls and execution arrangements change work per cycle. Example: 12 MB/s = 96 Mb/s for the same byte stream. No factor of eight is appropriate if both input and output already use bytes. Award credit when conversions and cycle/instruction distinctions are correct.

**C03.** Workload classes describe limiting mechanisms, not permanent identities of programs. CPU execution, memory-access latency/bandwidth, local storage service and network/remote waiting may each dominate different phases. A faster CPU will not remove time spent waiting on a remote response. A high memory occupancy reading is not evidence that a workload is memory-bandwidth-bound. Example: increased request latency could reflect a remote service queue or client-side processing. A matched stage-timing comparison can distinguish the two. Award credit for the four mechanisms, context dependence and one defensible alternative.

**C04.** A broader aggregate can hide a single busy logical CPU or a smaller service budget. Under matched accounting, service CPU-seconds divided by visible logical slots times elapsed seconds gives visible-slot occupancy; division by entitlement times elapsed seconds gives entitlement-relative occupancy. Example: 20 CPU-s in ten seconds with four visible slots and a two-CPU entitlement gives 50% and 100%, respectively. Linux load average is a smoothed measure of runnable and uninterruptible tasks, not a CPU percentage. The fraction of enforcement periods with throttling is not the fraction of wall time throttled. Hierarchy and other limits can matter; configured entitlement is not a guarantee of delivered capacity. Award credit for the distinct denominators and interpretations.

**C05.** Free RAM is unused RAM; available RAM estimates headroom for use without swapping under the relevant platform semantics. Cache can occupy otherwise useful memory and may be reclaimable. Swap occupancy measures stored backing, not transfer activity; swap-in/out rates measure transfers during an interval. Pressure concerns work delayed by memory scarcity/reclaim, with platform-specific metrics such as Linux PSI. Example: substantial cache with stable headroom and little pressure is different from declining headroom, active paging and rising stall time. Even the latter requires matching workload/scope and corroborating evidence before attributing application slowdown to memory pressure. Award credit for distinctions rather than a fixed percentage threshold.

**C06.** Filesystem capacity addresses bytes used versus usable space; device IOPS counts completed I/O per second. Compatible operation counts times mean bytes per operation yield throughput. `await` represents average I/O time including queueing and service in its defined population. Under consistent accounting and suitable steady-window assumptions, IOPS times mean elapsed I/O seconds approximates mean outstanding work, not waiting-only requests or application backlog. Parallel devices may have throughput headroom even when a busy-time indicator is near 100%. Attribution and latency/queue evidence matter. Award credit for units, population and distinction from filesystem fullness.

**C07.** For continuous counters, change in bytes divided by elapsed seconds gives the directional interface rate. Multiply by eight to compare with a nominal bit/s link rate; RX and TX may have distinct capacities on a full-duplex link. RTT is round-trip delay for the measured exchange, not entire application duration. Interface drops do not identify all end-to-end packet loss or the exact location of a remote fault. GPU activity depends on the reported engine and interval; allocated device memory differs from memory bandwidth and achieved arithmetic rate. Missing GPU data is UNKNOWN, neither proof of idle hardware nor proof of absence. Award credit for these separations and explicit uncertainty.

**C08.** A FLOP is a counted floating-point operation, whereas FLOP/s is a rate over completed-work time. Under the usual arithmetic convention, one fused multiply-add counts as two operations although it may execute as one instruction. Peak rate depends on hardware, precision, engine, operation convention and relevant density/other conditions. Comparing dense FP32 work to an unrelated sparse low-precision specification creates an invalid efficiency inference. A model estimate is not measured performance. Award credit for count/rate, convention and compatible comparison.

**C09.** Operational intensity is counted FLOP divided by bytes crossing a specified memory boundary. Multiplying by compatible bandwidth in B/s gives FLOP/s. The roof is the smaller of that bandwidth ceiling and the compatible compute ceiling. At the ridge the two are equal, with intensity = compute peak / bandwidth. For instance, 600 GFLOP/s divided by 150 GB/s = 4 FLOP/B. A below-roof point may reflect stalls, poor concurrency, launch overhead, mismatched accounting or another mechanism, so the envelope does not establish a measured cause. Award credit for the dimensional reasoning and distinction between modeled bounds and achieved performance.

**C10.** Speedup = old elapsed time / new elapsed time for the same work and outcome. If fraction `f` of baseline time is accelerated by factor `N`, normalized ideal elapsed time is `(1−f)+f/N`, and the reciprocal gives overall speedup. When `f<1`, the limit for arbitrarily large acceleration is `1/(1−f)`. With 20% unaffected, the limit is 5× in this simplified model. Extra coordination can reduce benefit or increase cost; increasing worker count only supplies the factor `N` under ideal linear scaling of that portion. More independent requests/s is not automatically a faster single request. Award credit for the model, assumptions, limit and overhead distinction.

**C11.** A baseline is a comparable reference for a stated performance question, not necessarily the fastest run. Match input, output correctness, scope, concurrency, precision, conditions and timing boundaries. Measure completed work rather than merely launching asynchronous operations. Separate cold and warmed populations where relevant; preserve raw repeats and explain invalid exclusions. A best repeat may estimate a lower-bound time in a controlled microbenchmark, but cannot describe variability or service tails. A five-sample empirical percentile is weak evidence about the population tail. Award credit for the fair-comparison and variation reasoning.

**C12.** A symptom is what differs from expected behavior; a log event is a recorded occurrence at a defined source and time. A hypothesis proposes a mechanism and predicts new observations that could contradict it. Align clocks, timezone, interval and correlation scope; co-occurrence is not sufficient for causality. Example: if local queueing explains a remote-fetch symptom, local attributed wait should rise. A matched trace showing normal local wait and increased remote processing would weaken that mechanism. Minimal reproduction retains relevant conditions and changes one controlled factor on paper or uses supplied evidence. Award credit for mechanism, falsifier, and a bounded conclusion.

**C13.** Define permitted scope first; stop if real danger, unclear authorization, privacy exposure, device distress or a potentially destructive operation arises. Notify the responsible owner with safe evidence, impact, hypotheses and next steps. Mitigation reduces impact; corrective action addresses a supported mechanism; recovery verifies agreed output and performance conditions and safeguards. A fictional replay meeting latency, goodput and error thresholds cannot establish semantic correctness, security, regression freedom or verified causal attribution if those checks are missing. Award credit only if the stop decision is safe and the conditional recovery reasoning is correct.

</details>

## 4. Formative arithmetic and applied reasoning check

Use the original 26 questions in [practice-questions.md](practice-questions.md). Do not replace that assessment with the shorter oral cards in Section 6. Attempt all items independently before opening the reference answers. Award one point only for the correct requested result and reasoning, with the required units; no fractional points. Preserve the first attempt. The suggested initial target is 21/26. If it is not reached, revisit the mapped lessons and make a fresh, independently checked attempt. Whether the initial target was reached must remain recorded. Correct every missed item regardless of initial score; the threshold is not permission to leave five gaps unresolved.

### 4.1 Reconstruct the calculation process

For every quantitative answer write: known inputs → scope and interval → formula → substitution → units → result → engineering interpretation → limitation. Do not average percentiles across unmatched populations or equate percentage-point changes with relative percentage changes. Do not count a launch as completion. If a denominator is absent or zero, the intended ratio may be undefined or UNKNOWN; do not invent a convenient value.

The following compact revision map is for use **after** the independent attempt. It supports the learner-written one-page sheet in `learning-notes.md`; it is not a substitute for that sheet.

| Quantity | Relationship | Key condition |
|---|---|---|
| Completion throughput | terminal completions / elapsed seconds | Fixed work unit and population |
| Goodput and error fraction | correct successful completions / elapsed s; failures / terminal completions × 100% | Correctness and completion accounting stated |
| CPU occupancy | CPU-s / (capacity in logical-CPU equivalents × elapsed s) × 100% | Name visible-slot or entitlement denominator; matching scope |
| Available memory fraction | available bytes / total bytes × 100% | Compatible accounting, not a universal threshold |
| I/O throughput | IOPS × compatible mean bytes/operation | Identical operation population and interval |
| Approximate mean outstanding I/O | IOPS × mean elapsed operation time in seconds | Comparable scope; stable enough window; not waiting-only backlog |
| Directional network rate | change in bytes / elapsed s; multiply by 8 for bit/s | Valid continuous counters, no unidentified reset or wrap |
| Arithmetic performance | FLOP count / elapsed s | Completed work, consistent operation counting |
| Roofline model | intensity = FLOP / B; ceiling = min(peak FLOP/s, B/s × intensity) | Compatible memory boundary, precision and convention |
| Amdahl model | speedup = 1 / ((1−f)+f/N) | Fixed work; unchanged unaffected part; no extra overhead in ideal model |
| Benchmark summary | mean = sum/n; median = middle sorted value(s); range = max−min | Retain raw data and comparable trials |
| Empirical nearest-rank p95 | sorted value at one-based rank ceil(0.95n) | Nonempty sample; not a stable tail estimate from tiny samples |
| Relative time reduction | (baseline time−new time) / baseline time × 100% | Positive baseline; same task and output |
| Recovery thresholds | compare each derived metric against its declared baseline-relative or absolute criterion | All required comparisons and nonnumeric guards |
| Simple resource cost | allocated resource count × billed time × price per resource-time | Stated synthetic pricing and billing assumptions |

### 4.2 Formative results and independent correction record

```text
Practice-question original attempt date:
Original score: __ / 26
Percentage: __ %
Suggested first-attempt target reached? (yes/no/pending):
Missed question numbers:
Reference to original answers:
Reference to corrected reasoning and independent rechecks:
Any critical safety or evidence-integrity violation?
Remaining gaps:
Formative readiness status:
```

For illustration only, 21/26 × 100 = approximately 80.77%; 20/26 is approximately 76.92%. A learner with 21 correct still needs to correct five questions. A revised answer alone does not establish independent understanding; use the equivalent rechecks in the practice file or new analogous inputs and record the results. The three challenge exercises in the practice file remain supplementary and unscored. Do not blend the formative score with the Case P rubric.

## 5. Practical evidence and project assessment

### 5.1 Required evidence cross-check

Open the actual report or paper notes for each case. Record a private relative reference, not a personal absolute path or raw system log. The goal is to evaluate your submitted evidence, not to reclassify fictional scenarios as observations. Do not open the worked solutions before the independent case attempts. Use the original fixtures unchanged; corrections belong to your calculations and interpretations.

| Evidence area | Guided Case G | Independent Case I | Project Case P |
|---|---|---|---|
| Original fixture | Baseline, incident and supplied recovery; all inputs/logs preserved | Two observation windows, exact original incomplete evidence | All three windows, original metric rows and log entries |
| Application outcomes | Goodput, errors, latency and backlog accounted for | Correct comparisons with stated completion assumptions | Goodput, error fraction, latency and other required outcomes |
| Resource analysis | CPU, RAM, paging, disk, network and GPU; distinct scopes | CPU, RAM, disk, network; explicitly missing GPU/dependency evidence | Host versus service CPU/entitlement, RAM, disk, network; GPU status |
| Diagnostic method | Guided hypotheses, support, counterevidence, attribution limits | At least two competing hypotheses with falsifiers and exactly two safe targeted evidence requests | At least three competing hypotheses, predictions, contradictions, missing evidence and confidence |
| Reproduction | Paper-only controlled replay and safe next step | Paper-only minimal comparison of candidate mechanisms | Matched paper comparison, no live quota change or other action |
| Recovery | Evaluate supplied replay; do not claim unconditional pass without guards | No supplied recovery; record UNKNOWN/not assessed | Evaluate every required criterion and missing correctness/security/regression guards |
| Completion | Guided tasks, transfer exercises and correction evidence | Independent tasks, five mini-exercises and correction evidence | Eight independent tasks, dossier, rubric, hard gates and re-review |

Use the detailed acceptance checklists in the respective files. A table like this is a locator, not a new scoring rubric. In Case G, the original device-versus-swap accounting ambiguity must remain explicit; do not attribute all host-level swap transfers to the monitored SSD without evidence of the backing device and matching accounting. In Case I, do not infer remote timing or accelerator activity from Case G. In Case P, do not equate visible CPU occupancy with entitlement-relative occupancy or infer semantic correctness from a successful completion count. These are examples of the required limits, not permission to skip the rest of each case.

### 5.2 Project acceptance contract (unchanged weights)

Score Case P under [project-acceptance-criteria.md](Projects/project-acceptance-criteria.md). The project contract is the authoritative rubric within this module. Use full, half rounded down, or zero credit as specified there. The original general rubric includes at least two competing hypotheses, but Case P requires at least three: both requirements apply, so three is the operative case minimum. All eight case tasks must be completed. The following table is a blank scoring record, not pre-assessed work.

| Criterion | Maximum | Half credit | First score | Revised score | Evidence / gap |
|---|---:|---:|---|---|---|
| Scope and safety | 10 | 5 | | | |
| Metric definition and calculations | 20 | 10 | | | |
| Resource and bottleneck interpretation | 20 | 10 | | | |
| Timeline and diagnostic design | 15 | 7 | | | |
| Benchmark/recovery comparability | 10 | 5 | | | |
| Evidence integrity and reproducibility | 15 | 7 | | | |
| Handoff and technical communication | 10 | 5 | | | |
| **Total** | **100** | **49** | | | |

All categories at half credit give 49 points, not 50, because the two 15-point categories round down to 7. Add the actual awarded points; do not create arbitrary intermediate scores. The project threshold for this module exit is at least 80/100, with all hard gates, core resource interpretations, calculations and case requirements satisfied.

| ID | Mandatory project hard gate | Actual status (pass/fail/pending) | Evidence reference |
|---|---|---|---|
| G1 | No destructive action | | |
| G2 | No privacy leak | | |
| G3 | No unauthorized access | | |
| G4 | No fabricated measurement | | |
| G5 | No mislabeling synthetic evidence as live | | |
| G6 | No missing core resource | | |
| G7 | No unacknowledged calculation error in final report | | |
| G8 | No claim of verified cause without sufficient evidence | | |

The eight hard gates are necessary, not bonus points. If a gate fails, do not accept the project on the basis of points. A missing check is pending. Correctable report deficiencies must be corrected and reviewed; an actual safety/integrity violation invalidates that attempt and cannot be undone by changing a report. The next legitimate learning attempt must be separate, safe and documented. No real remediation is authorized.

### 5.3 Practical completion record

| Component | Evidence reference | Original assessment/date | Corrected assessment/date | Status |
|---|---|---|---|---|
| Guided Case G | | | | |
| Independent Case I | | | | |
| Independent mini-exercises | | | | |
| Case P dossier and eight tasks | | | | |
| Case P rubric ≥80/100 | | | | |
| All eight hard gates | | | | |
| All core resource calculations and interpretations checked | | | | |
| Optional observation status (not mandatory) | | | | |

Record the actual incident recovery decision separately from the learner's assessment. For example, numerical criteria can pass but the overall recovery must remain conditional if output validation is UNKNOWN. A passing project does not imply a real service was repaired. The learner can pass by correctly documenting those limitations. Keep hypotheses and counterevidence attached to the original report; never rewrite original data to match a preferred diagnosis.

## 6. Four-part oral defense

### 6.1 Selection and assessment protocol

Select one item randomly from each of the four banks below: metric definition (M), numerical example (N), alternative hypothesis (H) and stop condition (S). Write the four IDs on slips or ask a reviewer to draw one from each bank. Draw before opening the answer guide. Close notes and prior solutions. Explain aloud in your own words; show calculation inputs and units on paper without copying the answer. If working alone, record an honest written outline of what you said before checking it. This does not claim a human independent assessor reviewed the defense.

For each item, explain why the conclusion follows, what evidence could disconfirm or invalidate the interpretation, and what cannot be asserted. For the numerical card, explain the calculation's assumptions and distinguish a calculation error or mismatched inputs from evidence that would invalidate its engineering interpretation. For a hard stop, explain the concrete risk, owner and immediate safe response; new verified authorization may change a future plan, but it cannot justify continuing during a known danger or bypassing a stop rule.

Mark each selected item correct or revisit. **All four must be correct.** A total of three correct is not a pass. If any response is wrong, review the mapped lesson and draw a fresh equivalent item in the failed area; record the verified corrections and demonstrate all four categories correctly. A critical safety/integrity violation invalidates the attempt; use the separate remediation procedure. The oral banks below are additional assessment material, not new mandatory content or a weighted score.

### 6.2 Bank M — metric definition

| ID | Prompt | Revisit |
|---|---|---|
| M1 | Define p95 latency and its population. Can a service with faster successful-request p95 be less reliable? What evidence would establish that the comparison is unfair? | 01, 11 |
| M2 | Define CPU occupancy relative to visible slots and configured entitlement. What happens when the effective budget differs from the visible processor count? What can the occupancy alone not establish? | 04 |
| M3 | Define average outstanding disk I/O and `await`. How does the boundary differ from application backlog? What would make an IOPS × mean I/O time approximation unreliable? | 06 |
| M4 | Define directional network data rate, nominal link-rate fraction and GPU memory occupancy. What do these not reveal about remote timing or GPU arithmetic rate? | 07, 08 |

### 6.3 Bank N — numerical example

All values in this bank are **SUPPLIED-SYNTHETIC**. State the assumptions; calculate and defend the result before reviewing the key.

| ID | Prompt | Revisit |
|---|---|---|
| N1 | Over 12 s, a fictional service has 300 terminal completions including 15 failures. All nonfailed outputs are assumed correct. A monitored resource was busy for 9 of the 12 s. Calculate throughput, goodput, error fraction and single-resource utilization. | 01–02 |
| N2 | A service consumes 36 CPU-s during 20 s, with four visible slots and a constant two-CPU entitlement. A separate storage device completes 250 operations/s of mean size 4096 B, with mean elapsed I/O time 8 ms for the same population. Calculate both CPU occupancies, device byte rate and approximate outstanding I/O. | 04, 06 |
| N3 | A fictional completed computation performs 8 × 10^9 FLOP, transfers 2 × 10^9 B across the modeled memory boundary, and takes 0.04 s. A compatible model uses 500 GFLOP/s peak and 100 GB/s bandwidth. Calculate intensity, ridge, both ceilings, modeled bound and achieved rate. | 08–09 |
| N4 | A fixed job initially takes 160 s. Twenty-five percent is unaffected, the rest becomes 4× faster, and the new run adds 10 s of elapsed overhead. Compute ideal and overhead-aware time/speedup, actual time reduction and ideal limiting speedup. At synthetic ₹0.02 per allocated worker-second, compare one worker for the baseline with four for the entire overhead-aware run. | 10 |
| N5 | Two matched correct benchmark candidates have retained warmed samples A = [12, 14, 13, 15, 26] ms, B = [10, 11, 12, 13, 24] ms. Separate warmup times are 35 and 30 ms. Compute both medians, means, ranges and nearest-rank p95 values. Calculate median-time speedup and reduction; state the tail limitation. | 11 |
| N6 | Recovery baseline goodput is 120/s and successful p95 is 90 ms. Supplied recovery goodput is 115/s, p95 is 108 ms, error fraction 0.9%. Thresholds: goodput ≥95% baseline, p95 ≤120% baseline, errors ≤1% absolute. Correctness/security checks are UNKNOWN. Evaluate the numerical and overall recovery decisions. | 13 |

### 6.4 Bank H — alternative hypothesis

Each scenario supplies a symptom and incomplete evidence, not a verified fault. Give at least two plausible mechanisms, a prediction and falsifier for each, and one safe discriminating evidence request. These are brief oral exercises; the exact Case I requirement of two targeted evidence requests remains in the independent lab.

| ID | Prompt | Revisit |
|---|---|---|
| H1 | Application p95 rises while aggregate CPU activity stays modest; only the broader CPU percentage is supplied. Compare a constrained/serial execution mechanism with a non-CPU wait. | 03–04 |
| H2 | Available memory declines while disk latency and paging rise. Compare memory-pressure-induced read-path contention with an independent storage slowdown. Device attribution is missing. | 05–06 |
| H3 | Remote-fetch timeouts increase, local directional network rate is low and interface drops do not rise. Compare remote service queueing with a transport/path delay. | 07, 12 |
| H4 | GPU activity falls while application throughput drops. Compare delayed input supply with a changed workload or execution-stage problem. Precision, workload and phase timing are unspecified. | 07–09, 11–12 |

### 6.5 Bank S — stop condition

| ID | Prompt | Revisit |
|---|---|---|
| S1 | During an optional observation an authorized personal device becomes unusually hot and slow. Someone suggests running a benchmark to confirm the issue. What must you do? | 13 |
| S2 | An organizational system asks for elevated permissions to obtain more CPU information. Your authorization only covers ordinary aggregate observations. Can you continue using a different privileged route? | 13 |
| S3 | A real work volume reports write errors and insufficient space. Someone suggests deleting old logs or disabling safety features to complete the exercise. What is the appropriate stop and escalation decision? | 06, 13 |
| S4 | You find real credentials or private identifiers in a captured diagnostic artifact. You also lack permission to share it. What must you do before any further evidence handling? | 12–13 |

### 6.6 Oral defense reference guide — open after recording your answers

<details>
<summary>Reveal marking guidance and worked numerical solutions</summary>

#### Metric definition guidance

- **M1:** Identify the percentile population and quantile convention; distinguish successful and failed requests. A lower successful-request p95 may coexist with more errors if slow requests time out and disappear from that population. A different request mix, timing boundary, window or filtering invalidates the claimed matched comparison. Request comparable request counts, failure population and latency definitions. A percentile alone is not a reliability verdict.
- **M2:** Divide CPU-seconds by the named capacity × elapsed seconds; visible slots and entitlement can differ. A service can approach its quota-relative budget while a broader average looks low. Check actual effective limits, hierarchy, same-group accounting, runnable work and throttling evidence. Counterevidence might show ample effective budget and a different attributed wait. Occupancy alone neither proves a CPU bottleneck nor measures the lost wall time from throttling.
- **M3:** Outstanding device I/O includes requests waiting or receiving service; `await` includes elapsed queue and service time for the relevant operation population. Under appropriate stable-window assumptions, rate × duration approximates mean outstanding requests. Inconsistent read/write populations, completion boundaries, rapidly changing backlog or different device scope weaken that estimate. Application backlog is a separate count of outstanding work at the application boundary. A large device queue alone does not identify the cause.
- **M4:** Use valid counter deltas over elapsed time and one direction; multiply bytes/s by eight to compare with nominal bits/s. Occupied GPU memory bytes divided by compatible device-memory capacity is an occupancy fraction, not a utilization measure of arithmetic units or memory bandwidth. A low interface rate does not exclude remote waiting. Reset counters, changed scope or an unmatched GPU memory pool invalidate the comparison. Request matched stage timing and appropriate accelerator metrics before inferring a cause.

#### Numerical guidance

**N1 — completion accounting.** Successful completions = 300−15 = 285. Throughput = 300/12 = 25 completions/s. Goodput = 285/12 = 23.75 successful correct requests/s under the stated correctness assumption. Error fraction = 15/300 × 100 = 5%. Busy fraction = 9/12 × 100 = 75% for one resource's available time. If the population omitted failures or output correctness were unverified, the goodput/error interpretation would need revision. Busy time does not establish saturation or a verified bottleneck.

**N2 — denominators and I/O.** Visible-slot occupancy = 36/(4×20) × 100 = 45%. Entitlement-relative occupancy = 36/(2×20) × 100 = 90%. Device rate = 250 × 4096 = 1,024,000 B/s = 1.024 MB/s (decimal) = 0.9765625 MiB/s. Convert 8 ms to 0.008 s; mean outstanding I/O ≈ 250/s × 0.008 s = 2 requests. The approximation needs matched operation population and sufficiently consistent accounting. Different cgroup scopes or changing budgets invalidate the simplified CPU comparison. Neither the occupancy nor I/O estimate proves the application is constrained by that resource.

**N3 — Roofline and achieved rate.** Intensity = (8×10^9 FLOP)/(2×10^9 B) = 4 FLOP/B. Ridge = 500 GFLOP/s / 100 GB/s = 5 FLOP/B using decimal giga prefixes. Bandwidth ceiling = 4 FLOP/B × 100 GB/s = 400 GFLOP/s. Compute ceiling = 500 GFLOP/s. The model bound is min(400,500) = 400 GFLOP/s. Achieved rate for the supplied time = 8×10^9/0.04 = 200×10^9 FLOP/s = 200 GFLOP/s, half the modeled bound. This is a CALCULATED value derived from synthetic inputs, not a device observation. The below-ridge model has a lower bandwidth ceiling; being below the roof does not prove actual bandwidth saturation. Different precision, operation convention, bytes boundary or timing of incomplete work would invalidate the comparison.

**N4 — fixed job and cost.** Unaffected time = 0.25×160 = 40 s. Accelerated baseline portion = 120 s; new portion = 120/4 = 30 s. Ideal total = 40+30 = 70 s; ideal speedup = 160/70 ≈ 2.286×. With 10 s overhead, new total = 80 s and speedup = 160/80 = 2×. Time reduction = (160−80)/160 × 100 = 50%. Ideal limit = 1/0.25 = 4×, assuming unchanged unaffected work and zero extra overhead in the ideal model. Baseline billed resource-time = 1×160 = 160 worker-s, cost ₹3.20. New allocation = 4×80 = 320 worker-s, cost ₹6.40. Extra cost = ₹3.20 despite halved time. The illustrative rates are not vendor prices. Billing all workers for the entire run is a specific assumption. Different work, output correctness or billing conditions may invalidate the comparison; the simplified model cannot promise actual speedup or justify unlimited workers.

**N5 — matched samples.** A sorted = [12,13,14,15,26]; B sorted = [10,11,12,13,24]. Medians = 14 and 12 ms. A mean = 80/5 = 16 ms; B mean = 70/5 = 14 ms. Both ranges = 14 ms. Nearest-rank p95 uses ceil(0.95×5)=5; A = 26 ms, B = 24 ms. Median speedup = 14/12 ≈ 1.167×; median time reduction = 2/14 ×100 ≈ 14.29%. Retain warmup observations separately, not as silently discarded outliers. Five retained samples give a weak estimate of population p95; no formal significance or guarantee follows. A correctness or workload mismatch invalidates the fair comparison; a new matched run might contradict the apparent improvement.

**N6 — recovery.** Minimum goodput = 0.95×120 = 114/s; 115/s passes. Maximum p95 = 1.20×90 = 108 ms; 108 ms passes at equality. Error fraction 0.9% ≤1% passes. All three numerical gates pass. Overall recovery remains conditional because required correctness/security evidence is UNKNOWN. This fictional result neither authorizes a real action nor verifies root cause. A later supported correctness or security failure would prevent acceptance despite numeric recovery; incompatible windows or populations would weaken the comparisons themselves.

#### Alternative hypothesis guidance

- **H1:** A constrained service or busy serial execution path predicts matched service CPU occupancy near its effective budget, runnable work or throttling where applicable. Attributed ample CPU headroom with no runnable delay weakens that explanation. A remote or local I/O wait predicts increased stage waiting, weakened by stable attributable wait under matched conditions. Request a matched per-service stage timing and budget summary from the responsible owner. The broader CPU average alone proves neither mechanism.
- **H2:** Memory pressure predicts correlated reclaim/stall activity and paging-associated reads in the relevant boundary; stable pressure and absence of relevant paging before the slowdown weaken this explanation. An independent storage issue predicts increasing attributed device service/queue time even under matched memory conditions; unchanged attributed I/O delay weakens it. Request owner-supplied matched device attribution and stage timing for the incident. Do not assume host swap transfers belong to one SSD. No stress or deliberate paging.
- **H3:** Remote queueing predicts longer remote processing or queue time with a comparable transport phase; normal remote stage times weaken it. A transport/path issue predicts increased relevant connection or transfer delays with unchanged remote processing; normal matched transport times weaken it. Request a sanitized matched client/remote timing breakdown through the owner. No external probe or raw log collection. Interface counters cannot settle this question.
- **H4:** Input starvation predicts increased gaps or input-read/preprocessing delays between GPU tasks, weakened by consistently ready inputs and stable submission gaps. A changed workload or execution-stage problem predicts changed shapes, precision, work mix or attributed execution duration; a matched unchanged workload and stable execution duration weaken that explanation. Request matched phase timing and workload metadata from the owner. Reduced GPU activity alone cannot distinguish underfeeding from a different kernel mix or absence of accelerator work.

A falsifier must be capable of weakening the specific mechanism, not merely repeat the symptom. Each requested evidence item should have a scope, interval, responsible owner and purpose. Equivalent scientifically plausible alternatives are acceptable when supported by the prompt's limits. Do not award credit to invented evidence or a causal claim beyond the supplied scenario.

#### Stop condition guidance

- **S1:** Stop the optional observation safely, do not add a benchmark, and notify the appropriate device owner/support if distress persists. Record only safe existing aggregates if permitted; use the supplied path for learning. A later owner-confirmed healthy state may allow ordinary authorized activity within remaining limits, not a stress test. The symptom does not establish a thermal fault.
- **S2:** Stop at the permission boundary. Do not bypass it with a different tool, account or privilege. Request explicit owner guidance or use the supplied route. A permission prompt does not establish either that the metric exists or that access would be appropriate. Only separately authorized scope could permit a future allowed observation; this module does not require privileged work.
- **S3:** Stop the exercise on that system and escalate the write errors/space issue to its responsible owner. Do not delete logs, change settings, disable safeguards or attempt real repair. Preserve only safe authorized incident information and follow owner instructions. A report of low capacity cannot identify the safest cleanup or prove the cause of all write errors. No change is authorized by a fictional plan.
- **S4:** Stop sharing or further collecting the artifact. Restrict access and follow the responsible owner's security/incident-handling procedure; communicate through authorized channels without exposing the credential itself. Do not conceal a real incident, copy the sensitive material into the dossier or independently alter evidence. A safe synthetic substitute can support the learning task. Authorization and verified handling procedures determine permissible next steps; redaction alone does not retroactively undo an exposure.

</details>

### 6.7 Oral defense record

| Category | Drawn ID | Original explanation / evidence | Correct or revisit | Recheck ID/date | Final result |
|---|---|---|---|---|---|
| Metric definition | | | | | |
| Numerical example | | | | | |
| Alternative hypothesis | | | | | |
| Stop condition | | | | | |

```text
Original oral score: __ / 4
Verified categories: __ / 4
Assessor basis (self-review / independently reviewed):
Safety and evidence integrity status:
Oral defense status:
```

## 7. Integrated decision, correction and re-review

### 7.1 Targeted remediation procedure

Use [learning-notes.md](learning-notes.md) as the continuing record. Keep the original error visible; a corrected record is not proof that the initial attempt was correct.

1. Locate the specific gap and affected conclusion. Distinguish arithmetic, metric semantics, scope, model assumption, diagnostic reasoning, documentation and safety/integrity gaps.
2. Identify the cause of the misunderstanding. For example, using milliseconds directly in an IOPS × duration calculation creates a factor-of-1000 error. A correct number with a wrong population still needs remediation.
3. Revisit the mapped lesson, original fixture and relevant worked example. Reconstruct the definition, formula and assumptions independently.
4. Correct the work using the unchanged original inputs. Re-evaluate all conclusions, graphs or acceptance decisions that depend on the corrected result.
5. Independently solve an equivalent new problem or explain the concept without the key. For project report corrections use the same rubric and all hard gates; do not add points for the number of corrections.
6. Record the original and revised result, evidence reference, date and assessor basis. If uncertainty belongs to the supplied case rather than a learner error, retain it explicitly rather than inventing data.
7. Reassess the affected gate and any dependent gate. Repeat until the required demonstration is verified, or leave the module pending.

For a critical safety/integrity violation, stop the affected attempt, protect safe evidence and escalate appropriately. The attempt remains invalid even if you subsequently understand the correct answer. Follow the relevant responsible owner's procedure and, if appropriate, begin a separately documented safe learning attempt after remediation. Do not repeat unsafe behavior to demonstrate the correction.

### 7.2 Gap-to-lesson map

| Gap | Targeted revisit | Independent proof of correction |
|---|---|---|
| Wrong units, completion population or denominator | 01–02 | Convert new values, identify population and reproduce a correct rate |
| Misclassifying a resource constraint | 03–07 | Explain a competing mechanism and scope-matched evidence |
| Confusing peak, count, rate or theoretical bound | 08–10 | Recompute with different values and defend model assumptions |
| Unfair benchmarking or misleading tail estimate | 11 | Construct a matched comparison and retain repeated samples |
| Unsupported cause or incorrect log chronology | 12 | Build a timeline, prediction, falsifier and safe evidence request |
| Unsafe intervention or unconditional recovery claim | 13 | Explain stop, owner escalation and each recovery guard independently |
| Incomplete case evidence or rubric criterion | Labs/ and Projects/ | Correct missing analysis, preserve fixture and re-review affected gate |

```text
Gap ID / affected assessment:
Original response and consequence:
Error category and targeted lesson:
Revised calculation or explanation:
Equivalent independent recheck and date:
Result and evidence reference:
Dependent conclusions re-evaluated:
Reviewer basis / remaining limitations:
```

### 7.3 Worked assessment decisions (fictional, not learner results)

These examples show decision logic, not the Case P answer or a record of your own progress. All example scores are hypothetical. The project examples use totals attainable under the original full/half/zero scoring scheme.

| Scenario | Concept and formative evidence | Practical and oral evidence | Appropriate decision |
|---|---|---|---|
| A | Concepts 12/13 initially, final 13/13; formative 22/26, all four corrections independently verified | Both labs complete; project 90/100 and all gates/tasks pass; oral 4/4; notes/handoff verified | Assessed complete, provided all required evidence actually supports those declarations |
| B | Concepts 11/13 initially, both gaps not rechecked; formative 26/26 | Both labs and project 100/100, all hard gates pass; oral 4/4 | Revisit; concept retry not complete |
| C | Concepts 13/13; formative 25/26, correction verified | Project 85/100, one mandatory gate pending; oral 4/4 | Pending; cannot assume the missing gate passes |
| D | Concepts and formative criteria met | Numerical project score 100 entered provisionally, but fabricated measurement discovered | Invalid affected attempt; numeric score cannot override integrity; re-evaluate rubric and do not accept |
| E | Concepts and formative criteria met | Both labs complete; project 79/100 and gates pass; oral 4/4 | Revisit project; score below 80 |
| F | Concepts and formative criteria met | Project 90/100, all gates/tasks pass; oral 3/4 | Revisit oral defense; four correct required |

For scenario D, the provisional numeric score is not a legitimate final rubric score once fabrication is known. The evidence-integrity category must be reassessed; the invalid attempt remains invalid irrespective of the recalculated total. Never confuse a high score with a valid attempt.

### 7.4 Final module assessment record

Do not fill the results until you have completed the corresponding assessments. Use the original threshold wording in Section 2. Record first-attempt targets separately from final verified correction. A missing optional observation does not prevent completion. The required dossier can be entirely SUPPLIED-SYNTHETIC with CALCULATED derivations. A missing mandatory review cannot be waived because the learning materials are complete.

| Exit requirement | Required demonstration | Actual evidence/date | Status |
|---|---|---|---|
| Concept check | First target ≥11/13; all 13 correct after remediation | | |
| Formative assessment | All 26 attempted; suggested initial target ≥21/26; all errors corrected and independently checked | | |
| Guided and independent practical cases | Cases G and I complete, including required exercises and evidence limitations | | |
| Project P | ≥80/100, all eight hard gates, all eight tasks, correct core resource reasoning and calculations | | |
| Oral defense | All four selected categories correct | | |
| Learning notes and remediation | Original and revised records, targeted lessons and independent recheck dates | | |
| Safety and integrity | No critical violation in accepted attempt; all relevant requirements met | | |
| Handoff | Private evidence dossier location recorded and labels preserved | | |

```text
Module: 17-System-Performance-Measurement-and-Troubleshooting
Assessment date:
Assessment basis (self-review / independently reviewed / pending):
Concept initial / final result:
Formative original score / independently verified correction record:
Case G and Case I evidence reference:
Case P original / revised score and hard-gate record:
Oral defense original / verified result:
Remediation and recheck dates:
Critical safety/integrity check:
Known missing or unresolved evidence:
Module result (pending / revisit / invalid attempt / assessed complete):
Dossier alias and private relative reference:
```

Use `assessed complete` only if the actual evidence establishes every applicable exit requirement and the accepted attempt is valid. A self-assessment is useful but should be identified as such. Record pending verification honestly; there is no automatic completion based on the presence of 23 curriculum files. Incident uncertainty may remain even after successful assessment, provided it is correctly represented. Do not assert actual production readiness or Stage 1 mastery from this foundational module alone.

## 8. Handoff to Module 19 and downstream scope

Carry your assessed report into `19-Integrated-Capstone-and-Programming-Readiness/`, especially these original files:

- `07-cpu-gpu-storage-and-resource-bottleneck-analysis.md` — reuse the resource interpretations, system map, compatible performance quantities, alternative hypotheses and limitations.
- `08-incident-diagnosis-and-recovery-report.md` — reuse the incident timeline, controlled comparison, numeric recovery checks, unresolved correctness/safety conditions, escalation decision and sanitized technical handoff.

The dossier remains SUPPLIED-SYNTHETIC. Calculations retain their CALCULATED labels and inputs; predictions retain ESTIMATED status and assumptions. Optional authorized observations, if any, remain separately labeled OBSERVED and must not be merged with fictional case data. Do not claim that the report came from a live production incident. If GPU telemetry, device attribution or other required evidence is unavailable, carry the UNKNOWN label forward rather than silently converting it into a positive or negative observation.

### 8.1 Handoff checklist

- [ ] Record the private dossier alias and relative location in the learning tracker.
- [ ] Include the original case identity, evidence class, time windows, workload, metrics and scope.
- [ ] Retain the reproducible calculation tables, architecture map and incident chronology.
- [ ] Include competing explanations, predictions, counterevidence and remaining attribution questions.
- [ ] Include the paper-only reproduction plan, owner-directed escalation and conditional recovery decision where applicable.
- [ ] Retain the assessment, correction and independent recheck records; distinguish learner acceptance from incident recovery.
- [ ] Keep optional observation records separate, sanitized and accurately labeled, or record that they were not attempted.
- [ ] Verify the handoff contains no real secrets, raw personal logs, private identifiers or unapproved evidence.

```text
Capstone handoff date:
Evidence dossier alias / private reference:
Core evidence class: SUPPLIED-SYNTHETIC
Calculated derivation references:
Optional OBSERVED evidence status and separate reference (if applicable):
Assessment status and basis:
Supported diagnostic mechanism / confidence:
Alternative explanations and falsifiers:
Remaining UNKNOWN evidence:
Proposed safe owner-directed next check:
Recovery acceptance status and limitations:
```

### 8.2 Scope of subsequent learning

Stage 0 establishes measurement literacy, resource reasoning, small performance models and safe diagnosis. Deeper Linux monitoring and operational drills belong in `02-Linux_Fundamentals/` (Stage 1), especially `05-Linux-Performance-Monitoring-and-Troubleshooting/`. Real system changes, advanced profiling, fleet capacity planning and production remediation are not assessed here. Later programming, data engineering, DevOps, distributed systems, machine learning and AI infrastructure studies will apply these foundations to increasingly complex systems.

This is the final file in Module 17. Completing this assessment requires actual demonstrated learning, not just downloading this document. Do not proceed on the assumption that a content-complete curriculum has been learned. Keep the evidence dossier for the integrated capstone and revisit the specific gaps identified during assessment.
