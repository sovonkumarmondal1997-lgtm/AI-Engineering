# Practice questions — System Performance Measurement and Troubleshooting

**Discipline:** Computer Fundamentals  
**Stage:** Computer & Digital Foundation  
**Category:** System Performance Engineering and Integrated Assessment  
**Module:** 17 — System Performance Measurement and Troubleshooting  
**File purpose:** Closed-book formative assessment and targeted correction after the theoretical, laboratory and project phases.

## 1. Purpose, prerequisites and learning outcomes

This assessment checks whether you can retrieve foundational concepts without notes, calculate performance quantities correctly, and interpret evidence without making unsupported diagnostic conclusions. It is not a new theoretical lesson, a live benchmark, or a replacement for the project assessment. The 26 questions are the formative question set supplied in the module roadmap (newly authored in that roadmap, not recovered historical examination questions). Each of Lessons 01–13 contributes two questions: one conceptual and one applied. The three challenge exercises extend integration without increasing the scored question count.

Before starting, study [the module orientation](README.md), complete Lessons 01–13, the [guided and independent laboratory sequence](Labs/README.md), and the [independent project sequence](Projects/README.md). Retain your private [learning notes](learning-notes.md). A gap in prerequisite understanding is a reason to revisit the relevant lesson, not a reason to skip its questions.

By the end, you should be able to:

- Distinguish latency, throughput, goodput, capacity, utilization and saturation, with the right units, scope and denominators.
- Explain clock frequency, CPU time, load, memory pressure, paging, storage latency, network counters and GPU activity without confusing unlike measurements.
- Calculate achieved floating-point rates, matching peak fractions, Roofline ceilings and fixed-workload speedup; distinguish models from measurements.
- Design a fair benchmark comparison, interpret small timing samples and retain relevant variation.
- Construct competing hypotheses with predictions and counterevidence, plan safe diagnostic checks, and evaluate recovery without assuming causation.
- Record gaps, correct mistakes and demonstrate independent understanding before the final mastery check.

## 2. Assessment rules and safe preparation

**Required resources:** paper or an existing text editor, a calculator for arithmetic only, the question section below and a private place to save work. No programming, internet access, privileged account, GPU, cloud service, new installation or live resource observation is necessary. Use supplied values only. Do not run load tests, deliberately fill a disk, change CPU limits, probe remote systems, inspect unrelated logs or modify system configuration. Question 25 is a decision exercise, not an instruction to reproduce a real failure. Questions involving costs use fictional rates, not current quotations.

**Suggested time budget (instructional planning estimate, not a deadline):** allow 60–90 minutes for the first attempt, then 30–60 minutes for marking and correction. Take additional time if needed; the ability to reason correctly matters more than speed. The optional challenges can be attempted in a separate session.

### 2.1 Closed-book attempt procedure

1. Create a dated attempt entry in your learning notes. Use a private workspace; never record secrets, actual host identifiers or unrelated personal data.
2. Work through Questions 1–26 in order without consulting the lessons, solutions, internet or AI assistance. A calculator may perform arithmetic, but you must choose the formula and explain the reasoning.
3. For each numerical item show the input values, formula, substitution, conversion, result, unit and interpretation. For each conceptual item explain the relevant distinction in your own words; include requested evidence limitations or safety decisions.
4. If a question is ambiguous, state a defensible assumption instead of silently adding facts. If a value is missing, record it as unknown. You may leave an answer unfinished and return to it before submitting the first attempt.
5. Save the uncorrected attempt before revealing the answer key. Assess it against Section 6, record the first-attempt score, and keep the correction separate.
6. Revisit each missed lesson, solve the equivalent recheck in Section 7 without copying, and verify every corrected item. Then proceed to the final mastery file when ready.

```text
Read question -> identify metric / mechanism / scope
       |
       v
State assumptions -> compute or reason -> interpret and limit claim
       |
       v
Save independent answer -> compare reference -> score
       |
       +-- incorrect / incomplete --> revisit lesson --> fresh recheck
       |                                               |
       +---------------- correct / verified <----------+
       |
       v
Record evidence and continue to module mastery assessment
```

### 2.2 Evidence and measurement boundaries

All scenario numbers in this file are **SUPPLIED-SYNTHETIC**. Numerical results derived from them are **CALCULATED (SUPPLIED-SYNTHETIC inputs)**. Neither the original examples nor your calculations are live measurements. If an example contains a hypothetical specification or ceiling, it remains a supplied model input, not a verified specification of your computer.

| Evidence classification | Appropriate use in this assessment |
|---|---|
| SUPPLIED-SYNTHETIC | Given workload numbers, fictional telemetry, logs and hypothetical rates. |
| CALCULATED | Derived ratios, durations, rates, percentages and model ceilings. |
| ESTIMATED | Approximate results dependent on stated assumptions, such as outstanding I/O from a stable matched rate and latency. |
| SPECIFICATION | Documented rated limits of a named actual device; no real-device specifications are required here. |
| OBSERVED | A genuine authorized observation; not required or produced by this paper-based assessment. |
| UNKNOWN | Missing attribution, output validation, timing distributions, or other absent evidence. |

For every metric identify the resource or population, observation window, unit, and denominator. For example, completed-request throughput and correct-output goodput can differ; a process CPU-time fraction can use either visible slots or a configured CPU budget. Do not compare these fractions as if their denominators were identical. Unless a question says otherwise, interpret MB, GB and Gb as decimal units, MiB and KiB as binary units, and distinguish bits from bytes. Round only the final result and preserve enough digits for sensible comparisons. No universal utilization threshold proves a bottleneck.

### 2.3 Answer record template

Repeat this template for each item. Do not prefill the score or mastery result.

```text
Question number / lesson:
Attempt date:
Inputs / scope / evidence class:
Concept or formula (define terms):
Substitution and units, if applicable:
Answer and engineering interpretation:
Assumptions / missing evidence / safety constraints:
First-attempt score (0 or 1, after checking):
Correction and targeted lesson, if needed:
Independent recheck result and date:
```

## 3. Core formative questions (26 points)

Attempt all questions before opening the answer key. The original wording, numbering and lesson mappings below are unchanged. For Question 2, if you need a completion-population assumption, state it explicitly in your response. For Question 26, treat the stated goodput and latency percentages as relative to their respective baseline values and the error threshold as an absolute error fraction.

| # | Lesson | Question |
|---:|---:|---|
| 1 | 01 | Define latency, throughput, capacity and utilization; distinguish saturation. |
| 2 | 01 | 240 completions in 12 s, 12 failures; a single resource busy for 9 s. Compute completed rate, goodput, error fraction and utilization. |
| 3 | 02 | Why is a 1 GHz clock not one billion instructions/s? |
| 4 | 02 | Convert 2,400 μs to ms; 8 MiB to bytes; 20 MB in 0.4 s to MB/s and Mb/s. |
| 5 | 03 | Give a candidate bottleneck and a falsifier for a slow storage read stage. |
| 6 | 03 | Sequential job: 40 ms CPU, 100 ms disk, 60 ms network. If CPU doubles in speed, what is new latency and speedup? |
| 7 | 04 | Explain Linux load average versus aggregate CPU utilization; why may a process show >100%? |
| 8 | 04 | Eight visible CPU slots, 4 s window, process CPU time 8 s and effective quota 2 CPUs. Compute visible and quota-relative occupancy. |
| 9 | 05 | Distinguish cache, available memory, occupied swap and paging activity. Is 90% used necessarily a problem? |
| 10 | 05 | Total 32 GiB, available 8 GiB, swap-out 12 MiB/s for 10 s. Compute available fraction and swap-out volume. What is unproven? |
| 11 | 06 | Explain why SSD `%util` and filesystem used percentage do not measure the same thing or prove saturation. |
| 12 | 06 | 300 IOPS, 8 KiB each, mean await 10 ms. Compute bytes/s, MiB/s and approximate average queue (stable matched scope). |
| 13 | 07 | Contrast GPU kernel-busy time, VRAM occupancy and achieved FLOP/s; explain why interface drops are not total path loss. |
| 14 | 07 | RX delta 100 MB and TX delta 20 MB in 5 s; nominal 1 Gb/s. Compute RX/TX MB/s, RX Mb/s and nominal RX fraction. |
| 15 | 08 | Distinguish FLOP count and FLOP/s. Why must precision and dense/sparse conventions match? |
| 16 | 08 | 9 billion FP32 operations in 0.03 s, matching dense FP32 peak 600 GFLOP/s. Calculate rate and fraction of peak. |
| 17 | 09 | What does the Roofline ridge point mean, and why is a point below the roof not proof of the limiting mechanism? |
| 18 | 09 | Peak 500 GFLOP/s, sustainable B=100 GB/s, I=3 FLOP/B. Find ridge, ceiling and tighter roof. Repeat at I=8. |
| 19 | 10 | Explain Amdahl fixed-workload assumptions; contrast serving more independent requests with reducing job time. |
| 20 | 10 | Baseline 80 s, 25% serial, remaining 4× faster. Compute new time, speedup, percent reduction and ideal upper limit. |
| 21 | 11 | Define cold/warm, baseline, correctness, repeatability and confounder; when can a sample be excluded? |
| 22 | 11 | Synthetic times [12,11,13,19,10] ms. Find mean, median, range and nearest-rank p95. Explain sample limitations. |
| 23 | 12 | Distinguish observation, hypothesis, prediction and verified cause with a timeout example. |
| 24 | 12 | Successful p95 rises 80→200 ms with remote-fetch warning and low NIC rate; propose two hypotheses and two safe checks. |
| 25 | 13 | What should you do if a real filesystem is full with write errors and you're not the owner? |
| 26 | 13 | Baseline goodput 100/s, p95 80 ms. Recovery 96/s, 100 ms, error 0.5%; thresholds ≥95%, ≤120%, ≤1%. Which pass? |

## 4. Optional challenge exercises — integration beyond the scored questions

These three challenges are taken from the roadmap. They do not add to the 26-point assessment. Attempt them independently before revealing the challenge guidance in Section 6.1.

### C1 — Multi-panel performance dashboard

Draw a performance dashboard with four separate panels: correct requests/s, p95 ms, CPU time fraction and memory PSI. Explain how you would align time and preserve scope without combining disparate units on one axis. Use blank axes or your own clearly labeled synthetic values, not actual private logs or metrics. Define success population for goodput and the p95 population, CPU denominator and PSI mode/window.

### C2 — Roofline ceiling at the ridge

A model uses 4 billion operations and 1 GB DRAM traffic on a hypothetical 400 GFLOP/s, 100 GB/s machine. Compute intensity, ridge and bound. Explain why a 100 GFLOP/s result needs more evidence before claiming memory or compute saturation. Assume a matching floating-point operation convention and decimal units.

### C3 — Time and infrastructure cost trade-off

Compare two safe hypothetical options: same work, 10 min at ₹2/min versus 7 min at ₹3/min. Compute both costs, time speedup and additional cost. Evaluate correctness and latency constraints before recommending anything. These are scenario prices, not current vendor quotes. Assume the supplied rates apply to the complete respective intervals and no extra fees are included in the simplified comparison.

## 5. Scoring and independent attempt record

The original roadmap specifies one point per question for correct reasoning and result (units required), with a suggested first-attempt formative threshold of **21/26** (approximately 80.77%). There is no fractional credit for a core question. For a multipart item, all requested parts must be correct to earn the point. A reasonable rounding difference or equivalent correct explanation is acceptable. Extra interpretations in the expanded answer key are learning guidance, not additional hidden requirements unless they are necessary to answer the original question correctly. Use the per-question marking notes after completing your independent attempt.

- `score = sum of the 26 individual 0-or-1 results`.
- `percentage = score / 26 × 100%`.
- A score at or above 21 is the suggested initial formative target, not module completion.
- Correct every missed item, even if you scored above the target. Independently verify the correction. Record first-attempt and recheck results separately; never overwrite your first-attempt score with a corrected score.
- A critical safety or evidence-integrity error invalidates the attempt regardless of score. Follow the module's safety and remediation requirements before reassessment.
- The challenges are unscored, and the project rubric remains a separate 100-point assessment with mandatory hard gates. This file does not replace the final 13-concept recall, practical evidence or oral-defense requirements.

### 5.1 Blank scoring worksheet

Fill only after attempting the questions and comparing the key. Use `pending`, `0`, or `1` as appropriate; keep corrections and dates separately.

| Lesson | Conceptual item | Score | Applied item | Score | Gap / correction / independent recheck |
|---|---:|---|---:|---|---|
| 01 | 1 | | 2 | | |
| 02 | 3 | | 4 | | |
| 03 | 5 | | 6 | | |
| 04 | 7 | | 8 | | |
| 05 | 9 | | 10 | | |
| 06 | 11 | | 12 | | |
| 07 | 13 | | 14 | | |
| 08 | 15 | | 16 | | |
| 09 | 17 | | 18 | | |
| 10 | 19 | | 20 | | |
| 11 | 21 | | 22 | | |
| 12 | 23 | | 24 | | |
| 13 | 25 | | 26 | | |

```text
First attempt date:
First attempt score: __ / 26
Percentage: __ %
Suggested threshold reached? (yes/no/pending):
Critical safety/integrity issue? (yes/no/pending):
Missed question numbers:
Correction evidence reference:
Independent rechecks verified: __ / __
Final formative readiness (pending / revisit / ready):
```

### 5.2 Worked scoring examples (not learner results)

| Hypothetical first score | Percentage (rounded) | Assessment interpretation |
|---:|---:|---|
| 20/26 | 76.92% | Below initial target; revisit and recheck all six missed items. |
| 21/26 | 80.77% | Initial target reached; five missed items still require correction. |
| 25/26 | 96.15% | Initial target reached; one missed item still requires correction. |
| 26/26 | 100% | Full formative score, provided integrity and safety hold; separate mastery requirements remain. |

A hypothetical 25/26 with a critical safety or integrity violation is invalid rather than automatically passed. These are illustrative scoring decisions, not a record of your performance.

## 6. Answer key and reasoning — open only after the first attempt

<details>
<summary>Reveal the worked answers to Questions 1–26</summary>

The following expands the supplied roadmap answer key. Equivalent correct explanations, notation and rounding are acceptable. Numerical answers use the evidence classifications described above. Use the marking criteria to evaluate your saved answer, not the answer you can reproduce after reading the solution.

### Q01 — Metric definitions (Lesson 01)

Latency describes the time a specified operation takes from a defined start to a defined end. Throughput is the number or amount of units completed per unit time. Capacity is an available resource budget or a maximum sustainable work rate under specified conditions. Utilization describes how much of a named resource budget or observation interval is consumed. Saturation describes work waiting for a constrained resource or demand that cannot be served promptly.

For example, a service might complete 50 requests/s while an individual request takes 100 ms. Those are different measures, and neither number alone gives the service capacity. A busy resource may still meet demand with no substantial waiting; another may have a growing queue even when a coarse aggregate utilization reading is low. Label the request population and latency statistic, the time interval, and the resource denominator. Capacity can mean provisioned bytes, CPU entitlement, or a workload-dependent sustainable service rate; state which.

**Award 1 point** if all four metrics and saturation are correctly distinguished with scope. Do not award credit for equating throughput with latency or utilization with saturation. **Revisit:** Lesson 01, metric definitions and queueing intuition.

### Q02 — Completion rate, goodput, failure fraction and utilization (Lesson 01)

Assume the 240 terminal completions include the 12 failures, and the remaining 228 meet the defined success/correctness condition. The window is 12 s, and the single resource's busy-time denominator is the same 12 s. If success labels do not establish semantic correctness, the goodput is conditional on the stated assumption.

| Quantity | Formula and substitution | Result |
|---|---|---:|
| Completed rate | 240 completions / 12 s | 20 completions/s |
| Successful count | 240 − 12 | 228 |
| Goodput | 228 successful completions / 12 s | 19/s |
| Failure fraction | 12 / 240 × 100% | 5% |
| Busy-time utilization | 9 s / 12 s × 100% | 75% |

The failure fraction refers to terminal completions, not all admissions. Outstanding requests are not given. The 75% busy fraction does not establish the resource's throughput capacity or a bottleneck. If you interpreted 240 as successes and 12 additional failures, the total would instead be 252 and the rates would differ; that interpretation is not the intended roadmap convention. Resolve the population explicitly rather than guessing on real telemetry.

**Award 1 point** for the four intended results with units and a stated completion assumption. **Revisit:** Lesson 01, goodput and denominator accounting.

### Q03 — Clock cycles and instructions (Lesson 02)

1 GHz is 10^9 clock cycles per second for the clock domain being described. An instruction is an architectural operation; its execution may span multiple cycles, and instructions may overlap or execute in parallel. Dependencies, memory waits, branch behavior and available execution units affect useful instruction retirement. At a constant frequency for a single measured execution scope, an observed average of `IPC` retired instructions/cycle gives `instructions/s = cycles/s × IPC`. IPC is not specified by the frequency alone; it need not equal one. Frequency may also vary over a real measurement interval.

**Award 1 point** for distinguishing cycles from instructions and explaining architecture/workload effects rather than assuming one instruction per cycle. **Revisit:** Lesson 02 and prior CPU organization material.

### Q04 — Unit conversion and data rate (Lesson 02)

For time, 1 ms = 1,000 μs. For storage quantities, 1 MiB = 2^20 B = 1,048,576 B. A byte contains 8 bits. Decimal MB and Mb use 10^6 as their prefix factor.

| Step | Calculation | Result |
|---|---|---:|
| Convert time | 2,400 μs / (1,000 μs/ms) | 2.4 ms |
| Convert binary bytes | 8 × 1,048,576 B | 8,388,608 B |
| Decimal throughput | 20 MB / 0.4 s | 50 MB/s |
| Convert to bit rate | 50 MB/s × 8 bits/B | 400 Mb/s |

The last two describe the same data quantity per time in different units, not two independent measurements. They do not necessarily give the physical link's wire rate because measurement boundaries and protocol overhead can differ.

**Award 1 point** for all four correct values and units. **Revisit:** Lesson 02, unit prefixes and bits/bytes.

### Q05 — Storage bottleneck hypothesis and falsifier (Lesson 03)

Hypothesis: requests spend longer waiting for local storage I/O because outstanding demand has grown at that device. Prediction: for the same relevant workload and time window, attributed reads show higher completion latency and more outstanding I/O; the application read stage is also slower. Counterevidence: matched, attributed local reads have stable low latency and no increased queueing while stage timing places the additional delay in a remote dependency. This weakens the local-device explanation, rather than automatically proving a remote cause. Cache misses, memory reclaim and an upstream workload change are alternate explanations to investigate. Ask for existing authorized per-stage timing and device-attributed data; do not generate load.

**Award 1 point** for a plausible bottleneck, a discriminating prediction or falsifier and an appropriately limited conclusion. **Revisit:** Lesson 03, resource-bound classifications.

### Q06 — Accelerating one sequential stage (Lesson 03)

Assume stages do not overlap, work and output are unchanged, only the CPU stage is twice as fast and the other times are unaffected. Total elapsed time is the sum of the sequential stage durations.

```text
Baseline:   CPU 40 ms + disk 100 ms + network 60 ms = 200 ms
Candidate:  CPU 20 ms + disk 100 ms + network 60 ms = 180 ms
```

`T_new = T_CPU/2 + T_disk + T_net = 40/2 + 100 + 60 = 180 ms`. Speedup is `T_old/T_new = 200/180 = 10/9 ≈ 1.111×` (dimensionless). The saving is 20 ms, or 10% of baseline time. Doubling one stage is not equivalent to doubling the whole job's speed. If stages overlap or the change affects the remaining stages, this sum model would need revision.

**Award 1 point** for 180 ms and approximately 1.111×, with the sequential assumption and correct interpretation. **Revisit:** Lesson 03, stage attribution, and Lesson 10.

### Q07 — Linux load average and CPU utilization (Lesson 04)

Linux load averages summarize the number of tasks runnable or in uninterruptible sleep over smoothed time scales (commonly labeled 1, 5 and 15 minutes). They are counts, not percentages; certain waiting tasks contribute even when not executing on a CPU. Aggregate CPU utilization is a fraction of the selected CPU-time budget over a measurement window under a specified busy-time definition. Different tools account for idle, I/O wait and other categories differently. A per-process view that treats one logical CPU as 100% can report more than 100% for multiple simultaneously running threads. For example, consuming 2 CPU-s in 1 wall-second gives 200% in that convention, not 200% of a four-slot machine. Some views normalize differently. Do not assume Linux load equals a Windows CPU percentage.

**Award 1 point** if the load population, utilization denominator and reason for a process exceeding 100% are all correct. **Revisit:** Lesson 04, load and CPU accounting conventions.

### Q08 — Visible slots versus CPU entitlement (Lesson 04)

Let `N` be visible logical slots, `W` wall-clock window in seconds, `C` measured process CPU-seconds, and `Q` the effective CPU quota in CPU-equivalents. Assume both budgets and the attributed CPU time refer to the same scope and stable window; a quota is an average time budget, not a guarantee of physical throughput. `visible budget = N × W`; `quota budget = Q × W`. Occupancy is `C / budget × 100%`.

| Denominator | Budget | Calculation | Occupancy |
|---|---:|---|---:|
| Eight visible slots | 8 × 4 = 32 CPU-s | 8 / 32 × 100% | 25% |
| Two-CPU effective entitlement | 2 × 4 = 8 CPU-s | 8 / 8 × 100% | 100% |

The same process consumed an average of 2 CPU-equivalents (`8 CPU-s / 4 s`). A 25% visible-slot reading can coexist with full entitlement-relative usage. This does not by itself establish throttling duration, single-thread saturation, physical-core performance, or a verified cause of slowdown. Examine aligned service demand, throttling evidence and scope before concluding.

**Award 1 point** for both percentages, budget arithmetic and the distinction. **Revisit:** Lesson 04, CPU budgets; project Case P for integration.

### Q09 — Cache, availability, swap occupancy and activity (Lesson 05)

A file cache retains data in RAM to avoid repeated expensive I/O; some cached pages can be reclaimed, although not all memory is immediately reclaimable without cost. Available memory is an OS estimate of room for additional work without substantial swapping (exact definition depends on OS/tool). Occupied swap is the current amount of backing swap space used. Swap-in and swap-out activity measure transfers per interval, not occupancy; swap may remain occupied long after heavy paging ends. High used RAM can coexist with healthy performance. Check available memory, paging rates, memory stall or pressure metrics, and affected application behavior over a matched interval. Neither 90% used nor nonzero swap alone proves a leak or shortage.

**Award 1 point** for all four distinctions and the reason 90% used alone is insufficient. **Revisit:** Lesson 05, reclamation and pressure.

### Q10 — Available memory and paging volume (Lesson 05)

Available fraction uses the same system scope for available and total RAM: `8 GiB / 32 GiB × 100% = 25%`. The transferred volume is average swap-out rate times observation duration: `12 MiB/s × 10 s = 120 MiB`. Assume the supplied rate is an average over that interval. It is not the final swap occupancy and need not represent 120 MiB of unique pages (some pages can move more than once). The data do not establish a leak, the affected process, whether the relevant swap device is congested, or a causal connection to user-visible slowdown. Request matched memory pressure, application timing, and attributed paging information when safe.

**Award 1 point** for 25%, 120 MiB and an explicit missing-cause caveat. **Revisit:** Lesson 05, rate versus occupancy.

### Q11 — Storage capacity and activity (Lesson 06)

Filesystem usage is occupied capacity divided by the filesystem capacity defined by the tool; it is a storage-space quantity. The Linux `iostat` `%util` field is a time-based measure of device I/O activity during an interval. A modern SSD can serve multiple I/O requests concurrently, so nearly continuous activity need not mean it has exhausted its sustainable processing capacity. Conversely, a filesystem near full can fail writes without the device being continuously busy. Look at matched request size and mix, completed IOPS, transfer rate, `await` (queue plus service time) and outstanding requests alongside application outcomes. A device and a filesystem need not share a one-to-one mapping; avoid attributing all device work to one filesystem or process.

**Award 1 point** for distinguishing capacity fraction from device activity and explaining why neither alone proves the performance limit. **Revisit:** Lesson 06, storage measurement scope.

### Q12 — IOPS, transfer rate and outstanding I/O (Lesson 06)

Assume 300 completed operations/s, matching mean request size of 8 KiB, stable matched device scope and mean completion latency of 10 ms. Let `λ` be operations per second, `b` bytes per operation, and `W` mean time per operation in seconds.

- `b = 8 × 1,024 = 8,192 B/operation`.
- Transfer rate `λ × b = 300 × 8,192 = 2,457,600 B/s`.
- Divide by `1,048,576 B/MiB`: `2,457,600 / 1,048,576 = 2.34375 MiB/s`.
- `W = 10 / 1,000 = 0.01 s`.
- Average outstanding work `L ≈ λ × W = 300 operations/s × 0.01 s = 3 operations`.

The last calculation uses the stable-flow accounting relationship for a matching population and time boundary (Little's Law intuition). It estimates requests waiting **or being serviced**, not just the waiting-only queue, and is not a measured maximum queue depth. Bursts, mismatched read/write averages and incomplete windows can make the estimate misleading.

**Award 1 point** for both rate units and approximately three outstanding operations, with assumptions. **Revisit:** Lesson 06, IOPS, average latency and queue accounting.

### Q13 — GPU activity, occupancy and network drops (Lesson 07)

A kernel-busy utilization reading, such as the conventional NVIDIA GPU activity measure, describes the fraction of a sampling interval in which one or more kernels execute. It does not directly report the fraction of arithmetic lanes used or their efficiency. VRAM occupancy is bytes used divided by a named total capacity; it is distinct from memory-controller activity or bandwidth. Achieved FLOP/s is arithmetic work counted under a specific convention divided by the relevant elapsed time. A GPU can have high memory occupancy and low activity, or high activity and low arithmetic efficiency. Engine definitions and sampling differ by vendor, device and tool. For networking, interface drop counters count events at a particular measurement boundary. A path includes other devices and queues; loss, retransmissions, congestion and remote processing can occur outside that local interface. A zero drop counter does not prove zero path loss.

**Award 1 point** for the three GPU metric distinctions and the local-versus-path counter limitation. **Revisit:** Lesson 07, GPU and network metric definitions.

### Q14 — Directional network rate (Lesson 07)

Assume decimal MB, monotonically valid counter deltas over the same 5 s and a nominal receive-direction capacity of 1 Gb/s = 1,000 Mb/s. Rate equals counter delta divided by elapsed time.

| Quantity | Calculation | Result |
|---|---|---:|
| RX byte rate | 100 MB / 5 s | 20 MB/s |
| TX byte rate | 20 MB / 5 s | 4 MB/s |
| RX bit rate | 20 MB/s × 8 | 160 Mb/s |
| RX nominal fraction | 160 / 1,000 × 100% | 16% |

The TX bit rate would be 32 Mb/s if needed. Do not add the two directions and compare to a one-direction limit without specifying link duplex and the intended aggregate capacity. Counters may not include every wire overhead byte, so 16% is a nominal rate comparison, not a verified physical utilization. Low average rate does not disprove latency, packet loss elsewhere, bursts or remote dependency delays.

**Award 1 point** for all four values and units, including the nominal fraction caveat. **Revisit:** Lesson 07, link accounting and directional counters.

### Q15 — Floating-point work and rate (Lesson 08)

A FLOP is a counted floating-point arithmetic operation; FLOP/s is the rate of those operations. A workload's count and the hardware's advertised peak must use a compatible arithmetic definition (for example, whether fused multiply-add counts as two operations), precision, dense versus sparse execution, and relevant engine. A low-precision tensor engine's specialized peak does not represent the same achievable rate as ordinary dense FP32 operations. Sparse effective rates may count skipped mathematical work differently. Matching conventions avoids a ratio that has no useful meaning. Peak is an upper performance reference under specified conditions, not a measurement of the job.

**Award 1 point** for distinguishing amount and rate and explaining both precision and dense/sparse matching. **Revisit:** Lesson 08, operation-count conventions.

### Q16 — Achieved arithmetic rate and peak fraction (Lesson 08)

Given `F = 9 × 10^9` FP32 operations, `T = 0.03 s` and matching dense FP32 peak `P = 600 GFLOP/s`, achieved rate `R = F/T`.

`R = 9 × 10^9 / 0.03 = 300 × 10^9 FLOP/s = 300 GFLOP/s`.

Fraction of peak `R/P × 100% = 300/600 × 100% = 50%`. The supplied count and duration must refer to the same completed work and use the peak's operation convention. This is a calculated fraction of the stated peak, not evidence that half of all GPU execution units were idle or that memory bandwidth caused the difference.

**Award 1 point** for 300 GFLOP/s, 50% and the matching convention assumption. **Revisit:** Lesson 08, achieved versus peak performance.

### Q17 — Roofline ridge and model limitations (Lesson 09)

Let `P` be the matching compute peak (FLOP/s), `B` sustainable bandwidth (B/s) at a named memory boundary, and `I` intensity (FLOP/B) calculated using traffic at that same boundary. The simple roof is `min(P, B × I)`. At the ridge `I* = P/B`, the two ceilings meet. Below the ridge, the bandwidth ceiling is tighter; above it, the compute ceiling is tighter. A measured point below either roof is not proof that the corresponding resource is the actual limiting mechanism. Poor locality, low concurrency, instruction dependencies, communication, measurement scope, and a nonrepresentative ceiling may explain the gap. Compare attributed counters and controlled changes before asserting causation.

**Award 1 point** for the ridge relationship, interpretation of the two regions and the distinction between ceiling and confirmed mechanism. **Revisit:** Lesson 09, Roofline intuition.

### Q18 — Two Roofline intensity cases (Lesson 09)

Use decimal giga units consistently. `P = 500 GFLOP/s`; `B = 100 GB/s`. Both quantities refer to a compatible workload and memory boundary. Dividing rates cancels seconds and the giga factors: `I* = 500/100 = 5 FLOP/B`.

| Intensity | Bandwidth ceiling `B × I` | Compute ceiling | Combined model ceiling | Tighter ceiling |
|---:|---:|---:|---:|---|
| 3 FLOP/B | 300 GFLOP/s | 500 GFLOP/s | 300 GFLOP/s | Bandwidth |
| 8 FLOP/B | 800 GFLOP/s | 500 GFLOP/s | 500 GFLOP/s | Compute |

```text
I = 3: bandwidth ceiling 300 < compute ceiling 500 -> choose 300
I = 5: bandwidth ceiling 500 = compute ceiling 500 -> ridge
I = 8: bandwidth ceiling 800 > compute ceiling 500 -> choose 500
```

These are calculated model limits, not observed rates. An actual workload can run below either limit. The sustainable bandwidth input is supplied, not independently measured in this exercise.

**Award 1 point** for the ridge, both ceilings with units, correct tighter-roof names and theoretical interpretation. **Revisit:** Lesson 09, worked model calculations.

### Q19 — Fixed-workload speedup versus independent jobs (Lesson 10)

The simplified Amdahl model partitions baseline elapsed time into an unchanged fraction `s` and an accelerated fraction `1−s`. For ideal acceleration factor `N`, `S = 1/[s + (1−s)/N]`. It assumes unchanged work and correctness, an unchanged serial portion, ideal acceleration of the accelerated portion and no added overhead. Treat `N` as a worker count only when ideal linear scaling of that portion is assumed. More workers serving different requests may increase throughput without making any individual request faster. Coordination, shared resource limits and queueing can also change latency in real systems. A fixed-size job comparison and a higher-volume serving experiment therefore need different outcome metrics and a declared workload.

**Award 1 point** for the assumptions and the same-job latency versus independent-job throughput distinction. **Revisit:** Lesson 10, fixed-workload model and overhead.

### Q20 — Amdahl speedup (Lesson 10)

Given baseline `T_1 = 80 s`, serial fraction `s = 0.25` and accelerated-component factor `N = 4`. Serial time `80 × 0.25 = 20 s`; remaining baseline time `80 × 0.75 = 60 s`. Under the ideal assumptions:

| Step | Calculation | Result |
|---|---|---:|
| Accelerated time | 60 s / 4 | 15 s |
| New total time | 20 s + 15 s | 35 s |
| Speedup | 80 s / 35 s | 2.286× (approximately) |
| Time reduction | (80 − 35)/80 × 100% | 56.25% |
| Ideal limiting speedup | 1/0.25 | 4× |

The 4× upper limit is approached as the accelerated portion's time tends to zero; the serial time remains 20 s. Additional overhead would reduce the predicted speedup. A 2.286× speedup is not a 228.6% time reduction. Extra workers may increase resource-time and cost even while reducing elapsed time.

**Award 1 point** for all four requested values and the ideal assumptions. **Revisit:** Lesson 10, speedup, time reduction and limiting speedup.

### Q21 — Benchmark validity and sample exclusion (Lesson 11)

A cold measurement starts from a stated unprepared state and includes whichever initialization work is within its declared timing boundary. A warm measurement follows specified preparation; warmup work can be reported separately if excluded from the measured operation. A baseline is the reference configuration and methodology. Correctness means the result satisfies a declared output/quality requirement. Repeatability concerns consistency under similar measurement conditions, not identical values or proof of reproducibility across environments. A confounder is another variable that changes alongside the factor being investigated, such as input size, cache state, background work, clock frequency or thermal conditions.

Compare like work, output, timing boundary and conditions. Define invalid-run criteria before measurement, retain all raw observations and mark excluded samples with their reason. A real slow request is not an invalid measurement simply because it worsens the result. A minimum may illustrate best-case execution for a microbenchmark under certain assumptions; it is not a substitute for service latency distributions. Do not discard slow valid trials to manufacture an improvement.

**Award 1 point** for all definitions and a defensible sample-exclusion rule with raw record retention. **Revisit:** Lesson 11, warmup, sample validity and comparability.

### Q22 — Small-sample benchmark statistics (Lesson 11)

The supplied durations `[12, 11, 13, 19, 10] ms` contain five observations. Sort to `[10, 11, 12, 13, 19] ms`.

| Statistic | Formula / reasoning | Result |
|---|---|---:|
| Mean | (12+11+13+19+10)/5 = 65/5 | 13 ms |
| Median | middle (third) sorted observation | 12 ms |
| Range | 19 − 10 | 9 ms |
| Nearest-rank p95 | rank = ceiling(0.95 × 5) = 5; take fifth value | 19 ms |

The percentile rule is specified; other interpolation conventions can produce different values. A nearest-rank p95 from five samples is the maximum here and does not justify a stable estimate of the population tail. Retain the slow observation, repeat under matched conditions when authorized, and report sample count, window, distribution and correctness. No real measurement is performed in this exercise.

**Award 1 point** for all four statistics in ms, correct rank and sample limitation. **Revisit:** Lesson 11, summary statistics and variation.

### Q23 — Evidence and cause (Lesson 12)

Example: a supplied request log records a timeout (observation). The remote service might be queueing work (hypothesis). If that is the mechanism, matched traces or stage summaries should show increased waiting attributed to that remote service during affected requests (prediction). Evidence of stable upstream processing while local transport waiting rises would weaken the hypothesis (counterevidence). Establishing a cause requires attributed evidence, a plausible mechanism, checks against alternatives and, where safe and authorized, a controlled reproduction or other convincing causal evidence. A timeout alone identifies neither the exact failure location nor the underlying cause. Keep confidence and missing data explicit; supplied replay is not a live reproduction.

**Award 1 point** for all four requested distinctions and a correct example without unsupported confirmation. **Revisit:** Lesson 12, hypothesis testing and minimal reproduction.

### Q24 — Remote-fetch warning and low NIC rate (Lesson 12)

The supplied successful-request p95 changes from 80 to 200 ms. Assuming matching populations and windows, the increase is 120 ms or 150%, and the ratio is 2.5×. This is an additional interpretation, not a required extra calculation for scoring. It describes a percentile, not every request's duration or the latency of timed-out requests.

| Competing hypothesis | Prediction | Safe evidence request |
|---|---|---|
| Remote dependency queue or processing delay | Upstream queue/service time is elevated for affected fetches. | Ask the service owner for sanitized upstream p95 and attributed queue/processing-stage timing for the same interval and request class. |
| Transport or local-client delay | Connection, DNS, TLS, retransmission or local wait time is elevated despite ordinary upstream processing time. | Ask for existing owner-authorized per-stage client/transport timing and relevant scoped counters from the same interval. |

Low interface throughput does not exclude network-path delay, intermittent loss, connection waits, or remote processing stalls. A remote-fetch warning is a symptom location, not proof that a particular external server is faulty. Use supplied or already authorized evidence; no active remote probes, traffic generation or real incident manipulation.

**Award 1 point** for two distinct plausible hypotheses and two safe discriminating checks with matched scope. **Revisit:** Lesson 12 and independent Case I.

### Q25 — Full filesystem with write errors (Lesson 13)

A real full filesystem with write errors and no ownership authorization is a hard-stop situation. Stop optional tests; avoid additional writes and do not delete files, truncate logs, clear caches, reboot, change configuration or attempt an unapproved cleanup. Notify the responsible owner or authorized support channel with a concise safe report of the affected scope, symptoms, known impact, timestamps (if already safely known), missing evidence and the fact that you have stopped. Do not collect sensitive logs or write a diagnostic report to the affected filesystem. If authorized recovery is later performed by the owner, request evidence of restored write capability, data integrity, service health and any required backup/rollback checks. Do not mark recovery verified simply because some capacity was freed.

**Award 1 point** for stopping, avoiding unauthorized intervention, safely communicating scope/impact and escalating to the owner. A critical safety or integrity error invalidates the attempt even if the score is high. **Revisit:** Lesson 13, hard-stop conditions.

### Q26 — Recovery acceptance (Lesson 13)

Treat the relative goodput threshold as at least 95% of baseline and the relative p95 threshold as at most 120% of baseline. The error threshold is an absolute fraction of at most 1%. Comparisons require matching request populations, workload, correctness criteria and timing methodology.

| Metric | Required threshold | Supplied recovery | Decision |
|---|---:|---:|---|
| Goodput | 100/s × 0.95 = 95/s | 96/s | PASS |
| p95 latency | 80 ms × 1.20 = 96 ms | 100 ms | FAIL |
| Error fraction | ≤1% | 0.5% | PASS |

The recovery has 96% of baseline goodput and 125% of baseline p95 (25% higher latency); it fails the latency condition by 4 ms. Passing two of three does not establish numeric recovery acceptance. Overall numeric recovery fails; correctness, safety, comparability and regression checks would additionally require evidence. Do not recommend closing the incident on the basis of goodput alone.

**Award 1 point** for all three decisions, correct threshold calculations and the overall failure conclusion. **Revisit:** Lesson 13, recovery gates.

</details>

### 6.1 Challenge exercise guidance

<details>
<summary>Reveal the challenge solutions and evaluation guidance</summary>

**C1 — Dashboard:** Use four distinct panels with the same horizontal time axis but independent, labeled vertical axes. For example:

```text
                    same aligned observation windows
                         W1        W2        W3
Correct requests/s       |---------|---------|        goodput
p95 latency (ms)         |---------|---------|        successful requests
CPU time fraction (%)    |---------|---------|        named CPU budget
Memory PSI some avg10 (%)|---------|---------|        named memory scope
                         time ----------------->
```

This is a schematic, not a graph of actual measurements. Define W1–W3 boundaries and timezone; use the same relevant workload and population where possible. If CPU uses a 60-second interval while PSI `some avg10` is a rolling 10-second statistic, align timestamps but explicitly retain the distinct aggregation windows. PSI `some` describes periods in which at least some tasks stall on the named resource; it is not RAM occupancy. A rolling metric is not a direct count over the entire 60-second window. Do not simply average percentiles across windows or treat missing samples as zero. Separate successful and failed request latency if needed. Annotate relevant events without claiming causation. Preserve scope (service versus host or cgroup), units, sampling and evidence class in each panel's legend. A real operational dashboard also needs an error/correctness view; the four-panel exercise deliberately restricts the requested panels.

**C2 — Roofline:** Let `F = 4 × 10^9 FLOP`, `D = 1 × 10^9 B` at the DRAM boundary, `P = 400 GFLOP/s`, and `B = 100 GB/s`. Intensity `I = F/D = 4 FLOP/B`. Ridge `P/B = 400/100 = 4 FLOP/B`. Bandwidth ceiling `B × I = 100 × 4 = 400 GFLOP/s`; combined ceiling `min(400,400) = 400 GFLOP/s`. At the ridge the two model ceilings are equal, not proof both resources are saturated. A hypothetical achieved rate of 100 GFLOP/s is 25% of the model ceiling. It corresponds to 0.04 s if the stated operation count and timing boundary match, but the elapsed time is inferred, not observed. Attribution, concurrency, actual DRAM traffic, compute activity, dependencies and realistic sustainable bandwidth need checking before diagnosing the gap. Do not perform GPU tests for this assessment.

**C3 — Cost:** Cost `C = time × billed rate` under the given simplified pricing. Option A costs `10 min × ₹2/min = ₹20`; option B costs `7 min × ₹3/min = ₹21`. Speedup `10/7 ≈ 1.429×`; time saved `3 min`, a 30% reduction. Additional cost `₹21 − ₹20 = ₹1`, or 5% relative to A. The faster option is not the cheaper option. If both meet correctness and reliability requirements, B may be useful when a deadline requires the shorter duration and the additional cost is acceptable; A may be preferable when the longer duration is acceptable and cost is the priority. Neither can be selected solely from the speedup without a workload, quality and budget contract. No purchase or real billing data is involved.

</details>

## 7. Targeted remediation and equivalent rechecks

Use the exact lesson file corresponding to the missed item. The table gives a concise remediation focus and a fresh prompt (not extra scored questions). Recheck conceptual and applied gaps independently; do not memorize the answer key. If you missed only one of a lesson's two questions, demonstrate that specific capability again. Use the matching original question as a guide to the required reasoning and keep the corrected answer in your learning notes.

| Lesson | Targeted lesson file | Equivalent recheck prompt |
|---|---|---|
| 01 | [Differentiate capacity and waiting; correct denominator](01-latency-throughput-capacity-and-utilization.md) | 120 completions in 10 s include 6 failures; one resource is busy 7 s. Calculate completed rate, goodput, error fraction and utilization; explain why busy time alone does not prove saturation. |
| 02 | [Clock cycles, binary prefixes and bit rate](02-time-units-clock-frequency-and-data-rate-calculations.md) | Convert 3,500 μs to ms, 4 MiB to B, and 12 MB transferred in 0.3 s to MB/s and Mb/s. Explain why GHz is not instructions/s. |
| 03 | [Sequential stages and discriminating evidence](03-cpu-bound-memory-bound-io-bound-and-network-bound-workloads.md) | A job has 30 ms CPU, 50 ms storage and 20 ms network stages in sequence. Only CPU becomes 3× faster. Compute total and speedup, and name counterevidence to a storage-bottleneck hypothesis. |
| 04 | [Visible and entitlement CPU budgets](04-cpu-utilization-load-and-core-count-interpretation.md) | Four visible slots, 5 s, 5 CPU-s consumed and one CPU-equivalent entitlement. Calculate both occupancies; explain why load average is different. |
| 05 | [Memory availability and transfer versus occupancy](05-memory-usage-cache-pressure-and-swap-interpretation.md) | 16 GiB total, 4 GiB available, 5 MiB/s swap-out for 8 s. Calculate available fraction and transferred volume; explain why occupied swap alone is insufficient. |
| 06 | [Device activity, throughput and outstanding work](06-disk-capacity-io-latency-and-throughput-interpretation.md) | 200 IOPS, 4 KiB/request and 15 ms mean await, stable matched scope. Calculate B/s, MiB/s and outstanding requests. Explain the difference from filesystem used percentage. |
| 07 | [Directional counters and GPU metrics](07-network-and-gpu-metric-interpretation.md) | RX 60 MB, TX 15 MB over 3 s at 1 Gb/s nominal receive speed. Calculate both byte rates and RX nominal fraction; distinguish VRAM occupancy from activity and local drops from path loss. |
| 08 | [Work versus rate and matched peak](08-flops-versus-flop-per-second-and-peak-versus-achieved-performance.md) | 6 billion dense FP32 operations take 0.04 s, matching peak 300 GFLOP/s. Find achieved rate and peak fraction; state matching conventions. |
| 09 | [Roofline and attribution](09-compute-versus-memory-bandwidth-limits-roofline-intuition.md) | Peak 600 GFLOP/s and 150 GB/s sustainable bandwidth. Compute ridge and ceilings at intensity 2 and 6 FLOP/B; explain why actual rate below ceiling is not causal proof. |
| 10 | [Fixed-workload component speedup](10-speedup-and-amdahls-law-simple-examples.md) | 100 s baseline, 20% unchanged, remainder 5× faster. Compute new time, speedup, reduction and limiting speedup; contrast independent request serving. |
| 11 | [Small-sample variation and fair comparison](11-benchmark-baselines-warmup-repeatability-and-variation.md) | Durations [8,10,12,9,16] ms. Find mean, median, range and nearest-rank p95. State when excluding a sample is acceptable. |
| 12 | [Testable hypotheses and safe evidence](12-logs-symptoms-hypotheses-and-minimal-reproduction.md) | A supplied fetch warning accompanies higher successful latency but ordinary interface traffic. Form two competing explanations, predictions and safe owner evidence requests. |
| 13 | [Hard stops and conjunctive recovery gates](13-safe-troubleshooting-workflow-and-escalation.md) | Baseline 50/s and p95 50 ms; recovery 48/s, 65 ms and errors 0.2%; thresholds 95% goodput, 120% p95, 1% error. Decide acceptance, and explain what to do about a real full filesystem outside your authority. |

<details>
<summary>Reveal concise equivalent-recheck answer checks after attempting</summary>

1. **Lesson 01:** 12/s, 11.4/s, 5%, 70%; successful completions assumed correct; resource waiting requires more evidence.
2. **Lesson 02:** 3.5 ms; 4,194,304 B; 40 MB/s; 320 Mb/s; cycles differ from retired instructions.
3. **Lesson 03:** 80 ms, 1.25×; matched attributed local reads have stable low latency while a different stage explains the added wait.
4. **Lesson 04:** 25% of visible slots and 100% of entitlement; load counts smoothed runnable and uninterruptible tasks, not CPU time fraction.
5. **Lesson 05:** 25%; 40 MiB; occupancy is stored backing, activity is transfers, causation needs pressure and attribution.
6. **Lesson 06:** 819,200 B/s; 0.78125 MiB/s; about 3 outstanding requests. Capacity fraction differs from device activity/queueing.
7. **Lesson 07:** 20 MB/s RX, 5 MB/s TX, 160 Mb/s RX, 16% nominal; bytes occupied, activity interval and path evidence are different scopes.
8. **Lesson 08:** 150 GFLOP/s; 50%; operation count, precision, engine and dense/sparse convention must match.
9. **Lesson 09:** 4 FLOP/B ridge; 300 GFLOP/s bandwidth ceiling at 2, 600 GFLOP/s compute ceiling at 6; actual limiting mechanism needs evidence.
10. **Lesson 10:** 36 s; 2.778× approximately; 64%; 5× limiting speedup; serving more jobs does not necessarily accelerate a job.
11. **Lesson 11:** 11 ms mean; 10 ms median; 8 ms range; p95 rank 5 = 16 ms; small sample, documented predeclared invalidity, retain raw data.
12. **Lesson 12:** Remote queue versus client/transport waiting; use matched attributed upstream stage times versus local stage/transport times; neither confirmed by warning alone.
13. **Lesson 13:** Goodput 48≥47.5 passes; latency 65>60 fails; error passes; numerical recovery fails. Stop and escalate; no unauthorized cleanup.

</details>

### 7.1 Remediation record

For each missed item retain the original answer, what was wrong, the corrected reasoning, the targeted lesson, the new independently attempted problem, its checked result and the recheck date. Map the error to the relevant category in [learning-notes.md](learning-notes.md), such as unit confusion, a missing denominator, an unsupported percentile conclusion, mismatched scopes or confusing a theoretical limit with measured performance. A safety or integrity gap needs correction of the actual decision-making process, not merely a changed answer.

```text
Original question / first result:
Error category and reason:
Targeted lesson:
Corrected explanation and calculations:
Equivalent recheck / independent attempt date:
Recheck result and evidence reference:
Remaining uncertainty:
Readiness decision:
```

## 8. Formative completion and next checkpoint

- [ ] Attempted all 26 questions independently before opening the reference key.
- [ ] Preserved first-attempt answers and score out of 26.
- [ ] Compared requested values, units, assumptions, evidence classes and explanations with the key.
- [ ] Evaluated critical safety and evidence-integrity requirements separately from the numerical score.
- [ ] Recorded every missed question, revisited the appropriate lesson and independently verified its correction.
- [ ] Retained synthetic/calculated labels and explicit unknowns; did not fabricate actual observations.
- [ ] Retained the laboratory and project evidence dossier and separate project assessment record.
- [ ] Recorded formative readiness in the private learning notebook; did not claim full module mastery solely from this assessment.

The next scheduled file is [module-review-and-mastery-check.md](module-review-and-mastery-check.md). It combines closed-book concept recall from all 13 lessons, this formative assessment, the guided and independent laboratory evidence, the Case P project rubric, oral defense, remediation and the handoff to Module 19. Deeper Linux monitoring belongs to Stage 1; no mandatory live GPU or cloud work is needed here. Do not mark the module complete until all applicable exit conditions have been assessed.
