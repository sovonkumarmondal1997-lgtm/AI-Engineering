# Measurement Baselines, Units, Sampling, and Observer Overhead

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `05-Linux-Performance-Monitoring-and-Troubleshooting/`  
**Subcategory:** `SC01-Performance-Fundamentals-and-System-Baselines/`  
**Lesson:** 02 — Measurement methodology  
**Level:** Beginner to advanced foundational understanding

## 1. Purpose and learning outcomes

Suppose a data-processing command completed in 10 seconds yesterday but takes 15 seconds today. Before concluding that the CPU or disk has become slow, ask whether the command processed the same input, ran with the same resource limits, produced the same output, and was measured using the same method. A measurement without context is easy to collect and difficult to trust.

This lesson turns the resource model from [lesson 01](01-resource-model-cpu-memory-storage-network-and-accelerators.md) into a reproducible measurement method. You will learn to collect meaningful references, calculate rates, select sampling windows, interpret variability, recognize observer effects and make fair comparisons. You are not yet expected to diagnose complex kernel performance or deploy an observability platform.

After studying and practising, you should be able to:

- Define a measurement question, scope, workload, correctness contract and baseline.
- Convert decimal, binary, time and network units without losing meaning.
- Distinguish counts, cumulative counters, gauges, rates and interval statistics.
- Calculate utilization with a stated denominator and rate with actual elapsed time.
- Explain cadence, frequency, window, duration, aliasing, missing samples and counter discontinuities.
- Calculate and interpret minimum, maximum, mean, median, range and elementary percentiles.
- Design warm-up, steady-state and repeated-run comparisons; identify confounders.
- Observe Linux activity with bounded commands; distinguish boot-average from interval reports.
- Compare a matched workload with and without a collector, report limitations and protect diagnostic evidence.
- Demonstrate your understanding using a reset-aware fixture, baseline table and independent overhead comparison.

### 1.1 Prerequisites and entry check

Reuse Stage 0 arithmetic and number systems (bits, bytes, ratios, unit conversions), CPU organization, memory hierarchy, operating systems, virtualization and system performance measurement. Reuse Stage 1 module 00 admission and mastery gates; module 01 command execution, quoting, streams, status and job control; module 02 resource limits and private workspaces; module 03 structured records, validation, pipeline status, checksums and reproducibility; module 04 network counters and time correlation. Reuse lesson 01 definitions of capacity, demand, utilization, saturation, errors and latency.

Before live work, explain: (1) the difference between elapsed time and CPU time; (2) why a host and a container can have different available capacity; (3) what an exit status establishes and what it does not; (4) how to compute a difference and a percentage; (5) how to wait for an owned child process. If any answer is unclear, revise the corresponding upstream lesson. If a prior safety or practical gate is pending, perform the paper exercises only until admission is confirmed.

Study in order: measurement question → baseline → units → data types → sampling → summaries → experimental design → guided observations → independent mastery.

### 1.2 Evidence vocabulary

The module uses explicit evidence labels. **OBSERVED** means executed in an admitted environment with timestamp, scope, command, exit status and evidence. **DOCUMENTED** means specified behavior, not an execution claim. **ILLUSTRATIVE** means an invented explanatory example. **SIMULATED** means a synthetic workload or metric fixture; if you execute a synthetic workload, its actual observations are still not evidence about a production workload. **RECORDED** means supplied historical data with known provenance, otherwise unverified. **CALCULATED** means derived from stated inputs. **ESTIMATED** means a planning estimate. **HYPOTHESIS** means a testable proposed explanation. **VERIFIED FINDING** requires scoped corroborating evidence and a discriminating test. **PENDING / BLOCKED** means an unmet requirement with reason and next step. All numerical examples below are illustrative or simulated and their arithmetic calculated. Command examples describe intended behavior, not pre-existing measurements from your computer.

## 2. What performance measurement actually measures

Performance measurement is the collection and interpretation of observations about useful work and resources over a defined scope and time. A measurement answers a question, not simply fills a dashboard. For example, measure the elapsed time to transform 1,000 fixed records, check the transformed records, and then inspect CPU time, memory availability, storage activity and error counts for the same period.

```text
Question: How long does the same correct work take?
       |
       v
Workload + input + configuration + resource entitlement
       |
       +-----> Workload outcome (time, completed work, correctness, errors)
       |
       +-----> Linux / hardware accounting (CPU, memory, I/O, network, GPU)
                         |
                         v
                Collector / sampler / clock
                         |
                         v
             Raw observations + units + timestamps + scope
                         |
                         v
             Validated statistics and comparison with baseline
                         |
                         v
              Hypothesis -> bounded test -> verified finding or uncertainty
```

The workload and outcome are primary. Resource metrics help explain them. High CPU use may be appropriate for useful computing; low CPU use might mean waiting. A monitoring tool reads kernel or device accounting, which can itself be sampled, delayed, rounded or aggregated. Not all tools use the same measurement boundaries. Measurement is not intervention: correlation does not prove causation.

### 2.1 Define the measurement contract first

| Question | Example specification (illustrative) |
|---|---|
| What is the work? | Transform exactly 1,000 fixed records; no external requests. |
| What is correct? | Expected output schema, record count and digest; exit 0. |
| What is the performance measure? | Elapsed seconds and correct records/s; include errors. |
| Where? | One admitted VM, one user, one process, same filesystem and CPU entitlement. |
| When? | Start/end UTC, actual elapsed time, warm-up policy, sampling cadence. |
| What resources? | CPU time, available memory, selected device and interface metrics where supported. |
| What is controlled? | Input hash, version, concurrency, configuration, cache regime, collector setting. |
| What is unknown? | Hypervisor contention, physical disk path or other unavailable data. |

Write down the contract before running the command; do not select favourable metrics after seeing the result. If input size changes, distinguish a deliberate experiment from an accidental mismatch.

## 3. Baselines: the reference against which change is evaluated

A baseline is a reference observation or distribution of observations under documented conditions. It is neither a universal threshold nor a guarantee that the system is healthy. If your baseline was already slow, it is a reference for comparison, not proof that it was good.

### 3.1 Idle versus active baseline

| Baseline | Meaning | Example | Limitation |
|---|---|---|---|
| Idle-system baseline | Resource activity without the target workload running | CPU, memory, I/O observations in a quiet VM | Kernel activity, background services and the collector still consume resources; idle is not zero. |
| Active-workload baseline | Reference during a fixed representative workload | Correct records/s and elapsed time while processing fixed data | Applies to the documented inputs, software and resource entitlement. |
| Historical baseline | Prior reference with known collection method and context | Last comparable run or retained time series | Missing data, configuration or collection changes can invalidate comparison. |
| Candidate measurement | New run for comparison, not yet a baseline | Same workload after one authorized change | Must check correctness, conditions and variability first. |

For a training-like workload, an idle GPU baseline says little about its throughput during computation. An active baseline must define batch shape, data, worker count and the stage being timed. For a service, distinguish zero-request idle activity from latency under a specified arrival rate and concurrency. Use simulated examples here; actual training or LLM calls are not required.

### 3.2 Baseline collection workflow

1. State the question and expected correct output.
2. Record environment and versions, resource entitlement, isolation and background activity.
3. Decide whether the experiment is cold-start or warmed execution; keep the policy fixed. Never drop caches or change host configuration just to obtain a cold run.
4. Collect a short idle reference using the same collector configuration intended for comparable active measurements.
5. Warm up the fixed workload if studying warmed behavior; record warm-up separately.
6. Run three short measured trials under matched conditions; collect outcome and resource evidence. Three trials are a teaching minimum, not a statistical guarantee.
7. Check output correctness and exit statuses. Retain failed runs as evidence, label them and do not hide them. Compare successful durations separately from failures and report both populations.
8. Compute relevant summaries, report range and uncertainties, and compare only like-for-like measurements.
9. Change one intended factor at a time. Record deviations, verify correctness and repeat. If an important condition differs, stratify or recollect rather than silently combine.

A system with 8 visible CPUs but a 1-CPU cgroup quota is not equivalent to a system entitled to all 8. A network filesystem and a local cached file are not equivalent storage paths. A collector enabled only on one side of an ordinary comparison is a confounder; the overhead experiment deliberately varies exactly that setting.

## 4. Units and dimensional reasoning

A numerical value without a unit is incomplete. `100` might mean bytes, milliseconds, completed requests or CPU percent. Store the unit with the metric and retain original labels when converting.

### 4.1 Information and storage units

| Quantity | Decimal | Binary |
|---|---:|---:|
| Byte | 1 B = 8 bits | 1 B = 8 bits |
| Kilo/kibi | 1 kB = 1,000 B | 1 KiB = 1,024 B |
| Mega/mebi | 1 MB = 1,000,000 B | 1 MiB = 1,048,576 B |
| Giga/gibi | 1 GB = 1,000,000,000 B | 1 GiB = 1,073,741,824 B |
| Tera/tebi | 1 TB = 1,000,000,000,000 B | 1 TiB = 1,099,511,627,776 B |

`b` in a rate such as Mbit/s denotes bits; `B` denotes bytes. Linux interfaces may use historical labels. For example, many `/proc/meminfo` fields labelled `kB` use 1,024-byte units. `df -k` reports 1,024-byte blocks; check the utility's documentation instead of assuming every `kB` is decimal or binary. File logical length, allocated blocks and device capacity are distinct.

**Worked example A:** 8,192 KiB × 1,024 B/KiB = 8,388,608 B. Divide by 1,048,576 B/MiB = 8 MiB. In decimal MB, divide by 1,000,000 = 8.388608 MB. Both describe the same byte quantity.

**Worked example B:** 12,500,000 bytes transferred in 2 seconds = 6,250,000 B/s. Multiply by 8 bits/B = 50,000,000 bit/s = 50 Mbit/s. This is 6.25 MB/s, about 5.96 MiB/s. If those are interface counter bytes, they are not necessarily useful application payload. Do not equate a link's nominal rate with achieved application throughput.

### 4.2 Time units and clock properties

| Unit | In seconds | Example use |
|---|---:|---|
| second (s) | 1 | workload elapsed time |
| millisecond (ms) | 0.001 | request duration |
| microsecond (µs or us) | 0.000001 | fine timing, cumulative PSI stall time |
| nanosecond (ns) | 0.000000001 | clock representation, fine-grained timing |
| minute | 60 | longer observation window |

**Worked example C:** 250 ms ÷ 1,000 = 0.25 s; 0.25 s × 1,000,000 = 250,000 µs. For 40 ms and 0.06 s, convert both to ms (40 and 60) before summing to 100 ms.

UTC timestamps locate observations in a timeline. Linux wall-clock time can be adjusted, jump or be affected by clock synchronization. A monotonic elapsed-time clock does not move backward due to a wall-clock step, although its rate can be adjusted and different clock types differ in whether suspended time counts. Use a suitable monotonic source for precise interval calculations; do not subtract two rounded UTC timestamps to estimate a 0.1-second operation. `date -u` is for correlation, not a high-precision monotonic timer. A tool that reports elapsed time must be interpreted according to its own clock and implementation; do not assume a particular clock backend solely from the command name.

Resolution is the smallest time increment represented or distinguished by the instrument; precision concerns repeatability or reported granularity; accuracy concerns closeness to the intended true quantity. Printing nanosecond digits does not prove nanosecond accuracy. A reported zero at coarse resolution may mean below resolution, not no time or work.

### 4.3 Rates and percentages: choose the denominator

| Metric | Formula | Unit or denominator |
|---|---|---|
| Event rate | change in event count / elapsed time | events/s |
| Throughput | useful completions / elapsed time | records/s, requests/s or samples/s |
| Byte throughput | change in bytes / elapsed time | B/s or explicitly converted unit |
| IOPS | completed I/O requests / elapsed time | operations/s, at defined layer |
| Capacity occupancy | used quantity / total quantity × 100 | %, same scope and unit |
| Time utilization | busy time / eligible accounted time × 100 | %, defined time and capacity |
| Error fraction | failed attempts / all attempts × 100 | %, define failure and attempts |
| Mean latency | sum of durations / number of observations | time per operation |

**Worked example D:** During 2 s, a device completes 1,000 operations of 4,096 B each. IOPS = 1,000/2 = 500. Byte rate = 1,000 × 4,096 / 2 = 2,048,000 B/s = 1.953125 MiB/s. These results describe the same fictional block-layer observations, not necessarily application goodput.

**Worked example E:** A process accumulates 3 CPU-s over 2 elapsed seconds: 3/2 = 1.5 CPU equivalents on average, or 150% using one logical CPU as the denominator. If exactly four full equally eligible logical CPUs are available for the whole interval, that is 3/(4 × 2) × 100 = 37.5% of their time capacity. Quota, affinity, SMT, tool normalization and changing entitlement matter; this is not a measurement of instructions per second.

**Worked example F:** 3 GiB available out of 8 GiB total gives 37.5% available. That is estimated available memory, not CPU time utilization, unique application memory or cgroup headroom. For 2 failed attempts out of 100, error fraction = 2%. When the denominator is zero, report the ratio as undefined rather than zero.

## 5. Counts, counters, gauges and derived measurements

### 5.1 Measurement type determines how to interpret values

| Type | Meaning | Example | Correct operation |
|---|---|---|---|
| Count | Number of items; scope must be specified | 5 currently running tasks or 50 completed tasks in a window | Determine whether snapshot or interval total before aggregating. |
| Cumulative counter | Accumulated events or time from a defined origin, normally nondecreasing until reset or wrap | Network RX bytes, completed requests | Difference compatible samples; divide by elapsed time for rate. |
| Gauge | Current or estimated state, which may increase or decrease | Available memory, temperature, concurrent requests | Read value; compare changes; summarize comparable observations. |
| Derived rate | Change per unit time | RX B/s calculated from a counter | Keep interval and scope; weight by duration when merging. |
| Interval statistic | Statistic calculated from activity during a window | Mean CPU share, IOPS, average request latency | Retain exact interval and denominator; do not difference it as if cumulative. |
| Distribution | Population of observations or bucketed counts | Individual request durations or histogram buckets | Retain sample size, method, units and population. |

Not every Linux cumulative accounting field is guaranteed monotonic under every condition (e.g., some I/O wait accounting can decrease). Validate the particular interface. A decreasing gauge is normal. A decreasing cumulative counter needs investigation; it is not automatically a negative workload rate.

### 5.2 How to derive a counter rate

```text
counter C0 at monotonic time t0 ---- interval Δt ---- counter C1 at t1
                       ΔC = C1 - C0
                       rate = ΔC / Δt, only if comparable and Δt > 0
```

**Worked example G:** 1,000 events at t=0 and 1,600 at t=3 s. Difference = 1,600 − 1,000 = 600. Elapsed = 3 − 0 = 3 s. Rate = 600/3 = 200 events/s. It describes the average over that interval, not a guarantee that precisely 200 occurred each second.

**Worked example H:** A nominal two-second sample arrives at 2.5 s. The counter increases by 500 events. Correct observed interval rate = 500/2.5 = 200 events/s. Dividing by the requested 2 s would give 250 events/s, a 25% overestimate relative to the observed interval rate. Record actual elapsed time, not merely the requested sleep duration.

### 5.3 Reset-aware worked fixture

The following is **SIMULATED**, not a live Linux counter. The generation identifier represents the same counter source and lifecycle, not an actual boot ID.

| Monotonic time (s) | Generation | Completed events | Status for preceding interval |
|---:|---|---:|---|
| 0 | A | 1,000 | No previous sample |
| 2 | A | 1,300 | Valid: (1,300−1,000)/2 = 150/s |
| 5 | A | 1,900 | Valid: (1,900−1,300)/3 = 200/s |
| 6 | B | 20 | Reset / identity change; rate unknown |
| 8 | B | 120 | Valid: (120−20)/2 = 50/s |
| 10 | B | unavailable | Missing; rate unknown |
| 12 | B | 250 | Cannot derive adjacent interval rate |

For the first five seconds of generation A, total change = 900, total time = 5, rate = 180/s. The simple mean of 150/s and 200/s is 175/s, not the five-second rate. Correct time-weighted mean = (150×2 + 200×3)/(2+3) = 180/s.

If counter continuity from t=8 to t=12 can independently be established, a separately labelled four-second average is (250−120)/4 = 32.5/s. You cannot reconstruct individual rates for the missing windows. If continuity is uncertain, do not compute even that average.

Counter reset can occur on process restart, device reinitialization or system reboot; counter wrap can occur if a fixed-width counter reaches its maximum. With a documented 8-bit modulo counter, 250→10 could mean (256−250)+10 = 16 events across exactly one wrap. Without evidence of width, wrap count and no reset, reject the interval. Do not apply this correction automatically to kernel counters. CPU hotplug, changed PID or device identity, moved cgroup, namespace changes and counter definition changes also invalidate naïve deltas, even if the value increases. Record source identity privately; use anonymized generation labels in shared reports.

### 5.4 Linux CPU accounting example

Linux exposes CPU accounting in `/proc/stat`; many utilities derive interval percentages from these cumulative values. For a stable matched CPU scope, define an example busy metric as time accounted to user, nice, system, IRQ and softIRQ categories, with guest time already included in user/nice. Define total as those categories plus idle, iowait and steal; do not add guest and guest_nice again. This convention excludes iowait and steal from busy work, but includes them in total. Other conventions exist. Dedicated CPU lessons will explain each field.

**ILLUSTRATIVE deltas in compatible accounting ticks:**

| Category | Delta ticks |
|---|---:|
| user (including guest) | 450 |
| nice (including guest_nice) | 50 |
| system | 200 |
| irq + softirq | 50 |
| idle | 150 |
| iowait | 60 |
| steal | 40 |
| Total accounted (not double-counted) | 1,000 |

Busy ticks = 750. Busy share = 750/1,000 ×100 = 75%. Idle share = 15%; iowait = 6%; steal = 4%. The four shares sum to 100% in this example. `100 − idle%` would be 85%, which includes iowait and steal; it is a different definition. This is time accounting, not delivered compute throughput. Never combine unequal scopes, double-count guest fields, or use an invalid negative delta. `iowait` accounting has known limitations; it is not a device latency measurement.

## 6. Sampling, windows and temporal variability

### 6.1 Key terms

- **Sampling interval / cadence:** time between collection attempts, e.g. one second.
- **Sampling frequency:** reciprocal of cadence for regular sampling, f = 1/interval. A 0.5 s cadence is 2 Hz. A 2 s cadence is 0.5 Hz. Actual cadence may vary with scheduling and collector delay.
- **Measurement window:** time represented by a value (e.g., preceding one-second rate, a vendor's internal averaging period or an instantaneous state).
- **Reporting cadence:** how often a report is emitted, which may differ from internal sampling and aggregation.
- **Measurement duration:** total period of the study, including clearly separated warm-up and measured intervals.
- **Sample count:** number of recorded observations, not necessarily number of independent interval measurements.

```text
time (s)    0         1         2         3
            |---------|---------|---------|
raw reads   C0        C1        C2        C3
rates          W1        W2        W3
            [0,1]     [1,2]     [2,3]     (illustrative intervals)
```

Four counter observations provide three adjacent intervals if valid. A command that prints an initial boot-average row followed by two interval rows has only two interval rows. The first row is not an extra one-second measurement. Gauge values may be sampled at the row timestamp while rate values represent preceding intervals. Record that distinction for every field.

### 6.2 Why sampling can mislead

A 100 ms burst can occur between two one-second gauge readings and be missed completely. If a cumulative busy-time counter captures the burst, its average may still obscure its peak shape. For example, 0.1 s fully busy in a one-second window on one logical CPU, with 0.9 s idle, gives 10% interval busy share even though activity reached full capacity briefly. Sampling a periodically changing signal at a similar cadence may repeatedly capture the same phase (aliasing). Faster polling does not necessarily change a hardware metric's internal averaging window.

| Time | Instantaneous gauge (illustrative) |
|---|---:|
| 0.0 s | 10% |
| 0.4 s | 100% |
| 0.5 s | 10% |
| 1.0 s | 10% |

A sampler reading only at t=0 and t=1 would report a sampled maximum of 10%, not the true maximum of this illustration. Even the four shown values do not establish the exact time spent at each level. Never infer duration from a single observed peak.

### 6.3 Choose an appropriate cadence

| Question | Sensible starting approach | Trade-off |
|---|---|---|
| Basic host baseline | One-second cadence, three interval observations if safe | Short view; misses slow trends and short bursts. |
| Intermittent service delay | Align event/request timestamps with scoped resource windows | Request instrumentation can increase overhead and expose data. |
| Longer capacity trend | Longer retained collection with suitable aggregation | Can hide bursts; retention consumes storage. |
| Very short operation | Repeat comparable operations or use appropriate elapsed timing | Repetition may warm caches; instrumentation changes workload. |
| Device/vendor metric | Respect documented internal sampling window | Polling faster can repeat values or alias activity. |

These are design examples, not universal intervals or instructions to run long collectors. In this lesson, use at most three interval observations per collector group, a bounded short workload and no external load. One second is a starting point. If an experiment is too short for meaningful resource samples, report that limitation rather than increasing load unsafely.

### 6.4 Align measurements and handle missingness

Record UTC start/end, scope, actual elapsed time, data-source identity, collector/tool version, interval and units. Use a suitable monotonic clock for elapsed timing within a compatible time domain. Across hosts, UTC alignment has clock skew; note synchronization uncertainty. Across reboot or namespace changes, a monotonic timestamp from one source may not be comparable to another. Do not imply nanosecond alignment from second-resolution labels.

Mark permission errors, collector failure, missing sample and unsupported field explicitly. Never insert zero for missing values. Never carry a previous value forward as a new observation unless clearly labelled imputation; for this lesson, leave gaps. Compare only complete compatible intervals, disclose exclusions and retain raw evidence privately.

## 7. Summarizing measurements without hiding important variation

### 7.1 Minimum, maximum, mean, median and range

For three illustrative identical trials taking 0.9, 1.0 and 1.4 s:

- Minimum = 0.9 s; maximum observed = 1.4 s; range = 1.4−0.9 = 0.5 s.
- Mean = (0.9+1.0+1.4)/3 = 1.1 s.
- Median = middle sorted observation = 1.0 s.

For an even count, the conventional median averages the two middle sorted values. Range describes spread in these trials; it is not a confidence interval or a guarantee of future variability. A measured peak is only the maximum in the observed samples. Repeated runs can differ due to scheduling, cache, interrupts, other workloads, frequency changes or measurement error. Report the raw values as well as summaries.

For interval rates with different durations, use total count divided by total valid elapsed time for the combined rate when coverage and definitions permit; do not blindly average rates. For latency from different groups, weight means by number of observations, not duration or number of groups. For example, 2 requests averaging 100 ms and 8 averaging 25 ms give (2×100+8×25)/10 = 40 ms, not (100+25)/2 = 62.5 ms.

### 7.2 Foundational percentiles and tails

A percentile describes a position in an ordered distribution. p95 is intended to describe a high-latency tail: roughly 95% of observations are at or below that value, depending on the quantile method, ties and finite sample size. It is not 95% of the average, and does not mean 95% of requests take exactly that duration.

Use this explicit nearest-rank teaching method: sort n nonnegative durations from smallest to largest; for p in (0,100], choose rank ceil(p/100 × n), using one-based positions. Other tools use interpolation or histogram estimates, so record the method. For this method p50 can differ from the conventional median for even n; durations of zero may also occur at the timer’s resolution.

**SIMULATED latency observations (ms), sorted:**

```text
  10  11  12  13  14  15  16  17  18  19
  20  21  22  23  24  25  26  27  80  200
```

- n = 20. Nearest-rank p50: ceil(0.50×20)=10 -> 19 ms. Conventional median = (19+20)/2 = 19.5 ms.
- p95: ceil(0.95×20)=19 -> 80 ms.
- p99: ceil(0.99×20)=20 -> 200 ms.
- Mean = (sum of 10 through 27 + 80 + 200)/20 = (333+280)/20 = 30.65 ms.

This example illustrates why an average can hide slow requests. With only 20 observations, p99 here is the maximum and is not a reliable estimate of production p99. Three timing trials do not justify a production tail-latency claim. Define whether errors, timeouts, cancelled requests or incomplete work are included; report error/completion rate separately, and do not silently remove them. Do not average independently computed p95 values as a global p95; aggregate compatible underlying observations or distributions instead.

## 8. Experimental control, warm-up and measurement uncertainty

### 8.1 What can change even when the command is identical?

| Factor | Why results differ | Safe control |
|---|---|---|
| Input size/content | More or different work | Fix synthetic input, hash or count; verify output. |
| Cache and warm-up | Data, libraries and runtime may be reused | Separate cold-start and warmed regimes; do not drop host caches. |
| Resource entitlement | CPU quotas, affinity, memory limits | Record visible and eligible capacity separately. |
| Background activity | Shared CPU, memory, storage and network | Use private admitted VM; record uncertainty, avoid unauthorized changes. |
| Clock and sample timing | Steps, resolution, jitter, irregular cadence | UTC correlation plus suitable elapsed timing. |
| Tool and environment | Versions, architecture, VM/container accounting | Record versions, scope and documented field definitions. |
| Temperature/power | Hardware frequency and cooling can change | Do not induce heat; observe only if authorized and supported. |
| Measurement itself | Collector consumes resources | Keep collector fixed except in deliberate overhead test. |

Warm-up is preparatory work intended to reduce startup effects when the question concerns warmed execution. It may involve cache population, dynamic linking or runtime initialization. Steady state means sufficiently stable behavior for the chosen question; one warm-up does not guarantee it. Retain warm-up observations separately; if measured trials drift, report that no stable regime was established. Cold-start behavior is a legitimate separate question, not an error to hide.

### 8.2 Compare like with like

**ILLUSTRATIVE:** A baseline processes 1,000 correct records in 10 s; candidate processes the same records in 8 s with matching scope and input and validated output.

- Baseline throughput = 100 records/s; candidate = 125 records/s.
- Latency/time reduction = (10−8)/10 ×100 = 20%.
- Speedup = 10/8 = 1.25×.
- Throughput increase = (125−100)/100 ×100 = 25%.

A 20% time reduction is not the same as a 20% throughput increase for fixed work. Compare matched trial distributions, not just the best candidate against the worst baseline. If the candidate processed only 800 records, its 8 s is not proof of an improvement. Check output, errors and all relevant constraints. A difference smaller than normal run variation may not support a directional conclusion; even a larger difference requires controlling confounding variables.

### 8.3 Measurement uncertainty and engineering judgement

Noise is variation that obscures the signal of interest. Uncertainty includes known and unknown limitations of the measurement, e.g. resolution, variable scheduling, incomplete instrumentation, clock skew, unobserved workloads and different cache states. A repeatable biased tool can be precise but inaccurate. A small range alone does not prove accuracy.

Use the same measurement scope and method, several matched trials, raw records, a median and range, and disclose remaining limitations. Never discard a slow observation merely because it is inconvenient. If a run violates the predeclared contract, mark it invalid with reason and preserve it separately. Formal confidence intervals, hypothesis tests and advanced statistical design belong to later study; do not claim statistical significance from three runs.

## 9. Observer overhead: measuring changes the system

Monitoring code must execute instructions, read counters, allocate memory, format data, write logs or communicate. It may contend for CPU time, cache, I/O and scheduling. Tracing/profiling may add substantially different overhead; this lesson uses only basic monitoring, not privileged tracing. Reading metrics is not automatically free. Frequent polling can add overhead without improving actual measurement resolution.

```text
A: fixed workload + elapsed timer
B: fixed workload + same elapsed timer + bounded collector

Hold input, correctness, resources, environment and timing method constant.
Compare A vs B, not A on one host vs B on another.
```

**ILLUSTRATIVE comparison:** baseline A durations 1.00, 1.02, 1.04 s; monitored B durations 1.05, 1.08, 1.11 s. A median 1.02 s, range 0.04 s; B median 1.08 s, range 0.06 s. Difference = 0.06 s. Relative elapsed change = (1.08−1.02)/1.02 ×100 ≈ 5.88%. This is an observed difference only if those trials were actually executed; here it is a calculation from invented values. It is not proof of exactly 5.88% collector overhead on a real system. Interleaving, repetition and matching reduce confounding; they do not eliminate it. The baseline still includes the timing tool, so the comparison estimates incremental effect of the collector relative to that instrumentation. If measured change is negative or unresolved within variability, report it rather than clamping to zero or claiming overhead is absent.

Trade-offs: short cadence reveals more temporal detail but uses resources; coarse cadence can miss bursts; retaining raw data increases diagnostic value and storage/privacy cost; detailed monitoring of a shared service can affect users. Prefer the least intrusive observation that answers the question. Escalate to more detailed diagnostics only with authorization and evidence.

## 10. Guided Linux practice — admission and preparation

### 10.1 Environment and safety

Prefer an authorized disposable local Linux VM with a non-root Bash user, private local writable lab root, sufficient CPU/memory/storage/inode headroom and recovery console. Read-only observations on approved private native Linux, WSL 2 or container environments may be possible; the matched active experiment is intended for an admitted VM. Containers may expose host-like `/proc` data while workload capacity is cgroup-limited. WSL and VM metrics may not show physical hardware, hypervisor interference or all kernel features. Never treat login permission on a shared system as authorization.

Use the module 00 safe-command policy and the module-wide caps: ≤3 interval observations per collector group, one collector group at a time, at most three short measured repetitions of each experimental condition, single small foreground workload (plus owned bounded collector in B), ≤3 s nominal task duration, ≤5 s watchdog for the task when applicable, ≤8 MiB active data and ≤8 MiB private evidence, >64 MiB writable free space and sufficient inodes. Confirm owner limits and actual headroom before starting; these ceilings are not safety guarantees. Do not induce CPU stress, OOM, storage filling, device heating, raw-device access, remote traffic or configuration changes. If headroom or authorization is unknown, use the paper fixtures.

Do not run as root or install packages to force a result. Typical packages: `vmstat` from procps/procps-ng, `date`, `sleep`, `timeout`, `df`, `mktemp`, `sha256sum`, `cmp` (diffutils), GNU Bash. Package names and options vary; use installed documentation and the trusted package-review procedure from module 02 if something is absent. No paid API, cloud compute or GPU required. Check `command -v`, `type` and installed versions first. Stop on permission errors, unexpected delays, resource-limit breach, high pressure, loss of responsiveness or unknown scope. Do not bypass restrictions. Use approved console recovery if a command is stuck; `timeout` is not a guarantee for uninterruptible tasks.

### 10.2 Read-only preflight

Run only in the admitted lab. The non-root check in the later script is a second safeguard, not authorization by itself.

```bash
id -u
pwd -P
df -Pk .
df -Pi .
free -h
command -v bash date vmstat sleep timeout mktemp sha256sum cmp
type time
vmstat --version
bash --version
uname -sr
date -u +%FT%TZ
```

Inspect the status of each command immediately in the shell when needed (`printf 'status=%s\n' "$?"`); a subsequent command overwrites `$?`. `df` describes the filesystem containing the current directory; inode and memory numbers may be unsupported or scope-limited. Keep evidence private; redact paths, hostnames, identifiers and other users' data. Do not share full environment variables or process arguments. A missing tool means live activity PENDING / BLOCKED; use the fixture instead.

### 10.3 Commands and their interpretation

| Command | Purpose and syntax | Scope, status and limitation |
|---|---|---|
| `date -u +%FT%TZ` | `-u` UTC; format date, literal T, time, literal Z | Wall-clock label, seconds resolution, not precise elapsed timing. |
| `vmstat 1 3` | Delay 1 s, count 3 reports | Normal procps mode: first row rates/CPU since boot, process and memory snapshots; next two interval rows. No infinite loop. |
| `vmstat 1 4` | Delay 1 s, four reports | First boot-average row plus three interval rows. Use when three interval observations are required. |
| `time -p sleep 0.1` | Bash reserved word; portable-format timing; sleep 0.1 s | `real`, `user`, `sys` in seconds; timing goes to stderr; task exit status; elapsed may exceed requested sleep. |
| `timeout 5s bash -c '...'` | Limit duration of owned synthetic command | GNU timeout normally returns 124 on timeout, child status on normal completion; check version and exit. Not guaranteed termination of blocked I/O. |
| `sha256sum FILE` / `cmp -s FILE1 FILE2` | Output integrity/equality checks | Hash is a fingerprint; `cmp -s` 0 identical, 1 different, >1 trouble in usual GNU implementation. Neither establishes semantic correctness without expected output. |

All monitoring commands here are read-only observations, except the controlled creation of private evidence and synthetic child processes in the experiment. No elevated access. If your implementation differs, use documented equivalents and explicitly label them. Do not interpret command success as proof of system health.

## 11. Guided activity A — inspect sampling and timing

### 11.1 Collect a short idle baseline

Ensure the target workload is not running. Execute sequentially in the private VM, record UTC before and after, and record exit status after the collector. Use only the basic system activity fields; later lesson 11 explains each `vmstat` field in depth.

```bash
date -u +%FT%TZ
vmstat 1 3
printf 'vmstat_status=%s\n' "$?"
date -u +%FT%TZ
```

`vmstat 1 3` is the roadmap's initial demonstration. The first row is historical for CPU and activity-rate fields; later rows are interval observations. Memory and process columns are current snapshots per report, including the first row. Use `vmstat 1 4` **instead of** `1 3` for a separate idle baseline with three interval rows, not as an unbounded repeated collector. In a fresh admitted run, if local documentation supports `-y`, it omits the first since-boot report; confirm local count semantics before substituting it. Do not double-difference fields already shown as rates or percentages.

**SIMULATED selected columns (not literal full terminal output):**

| Report | r (runnable tasks) | b (blocked tasks) | us (%) | sy (%) | id (%) | wa (%) | st (%) |
|---|---:|---:|---:|---:|---:|---:|---:|
| Initial boot-average rates/CPU; current r,b | 1 | 0 | 10 | 5 | 84 | 1 | 0 |
| Interval 1 | 1 | 0 | 3 | 2 | 95 | 0 | 0 |
| Interval 2 | 2 | 0 | 8 | 2 | 90 | 0 | 0 |

Each fictional CPU row sums to 100%. Actual output may include other categories or rounding; check tool version. The rows do not establish a bottleneck. `r` and `b` are sampled counts, not percentages. The first CPU row covers a different period; never average it with the latter rows as if all represented equal windows. Record actual units and unknowns.

### 11.2 Time a short controlled command

```bash
time -p sleep 0.1
printf 'task_status=%s\n' "$?"
```

This uses Bash's `time` reserved word; `type time` distinguishes it from an external command. The `-p` option specifies a portable format with `real`, `user` and `sys` timing in seconds. `real` describes elapsed duration; `user` and `sys` are user-mode and kernel-mode CPU time for the timed scope. CPU time may exceed elapsed time for concurrent work; dedicated lesson 21 explains accounting boundaries. `sleep` is an intentionally waiting proxy, not a CPU or disk benchmark. Typical illustrative format: `real 0.10`, `user 0.00`, `sys 0.00`; exact values vary, rounded zero does not prove zero work. Capture timing from stderr, not just stdout.

## 12. Guided activity B — matched active baseline and observer experiment

### 12.1 Experimental specification

Use a tiny fixed waiting workload with a deterministic marker. The task runs `sleep 2.2` then prints `fixture-ok` only if sleep succeeds. This allows two collector intervals to overlap the intended wait without stressing resources. It is not a measurement of CPU-bound, disk-bound or actual AI workloads. The fixed marker checks functional completion, not whether the wait was exactly 2.2 s. A (unmonitored) means no added vmstat, not zero instrumentation; B (monitored) adds `vmstat 1 3`. Both use the same timing and timeout wrappers. The collector is launched immediately before the task and normally reports over about two seconds; scheduling may delay its actual start. Record trial boundary UTC labels and do not assume exact window alignment.

Warm up once; run three short repetitions of each condition, alternating order as AB, BA, AB to reduce systematic ordering bias (not a randomized or fully balanced design). One-second sampling produces two interval rows in each B trial. This is sufficient to demonstrate evidence collection, not to infer a general overhead percentage. A waiting workload may not expose overhead of a CPU-intensive workload. If safety/admission fails, skip execution and use the fixture in §12.4.

### 12.2 Bounded Bash procedure

Review the whole example before running. Use a dedicated ordinary-user Bash shell in a previously admitted writable private lab root. The script creates only a unique private directory and small files; no existing file is overwritten, no persistent service is modified and no process outside the script is signalled. `timeout` supervises only its launched synthetic child. The collector has a five-second watchdog, and the script waits for that owned collector before proceeding. A failure stops further trials and retains private evidence for inspection. Do not run this on production or shared infrastructure. No `sudo`, no package installation, no deliberate stress. Do not copy the procedure unless the preflight and resource checks are satisfied.

```bash
# Run in a dedicated Bash shell after manual lab admission and headroom checks.
# No errexit: we must capture failures and wait for the owned collector.
set +e
if [ "$(id -u)" -eq 0 ]; then
    printf 'Refusing root lab\n' >&2
    exit 1
fi
for tool in bash date vmstat sleep timeout mktemp sha256sum cmp; do
    if ! command -v "$tool" >/dev/null 2>&1; then
        printf 'BLOCKED: missing %s\n' "$tool" >&2
        exit 1
    fi
done
umask 077
LAB=$(mktemp -d "$PWD/linux05-02.XXXXXXXX") || exit 1
cd -- "$LAB" || exit 1
printf 'fixture-ok\n' > expected.txt || exit 1

# Fixed workload, also used for warm-up. timeout covers only its own command.
work() {
    timeout 5s bash -c 'sleep 2.2 && printf "fixture-ok\n"'
}

work > warmup.out 2> warmup.err
warm_rc=$?
printf 'warmup_status=%s\n' "$warm_rc"
if [ "$warm_rc" -ne 0 ] || ! cmp -s expected.txt warmup.out; then
    printf 'BLOCKED: warm-up failure, retain private evidence\n' >&2
    exit 1
fi

trial() {
    local mode=$1 label=$2 collector='' task_rc monitor_rc=0
    local correctness='PASS'
    # Unique labels assigned below; no untrusted input.
    date -u +%FT%TZ > "$label.start" || return 1
    if [ "$mode" = B ]; then
        # Start one bounded collector; $! identifies our own child for wait.
        timeout 5s vmstat 1 3 > "$label.vmstat" 2> "$label.monitor.err" &
        collector=$!
    fi
    # The group captures timing on stderr and marker on stdout.
    { time -p work; } > "$label.out" 2> "$label.time"
    task_rc=$?
    if [ -n "$collector" ]; then
        wait "$collector"
        monitor_rc=$?
    fi
    date -u +%FT%TZ > "$label.end" || return 1
    if ! cmp -s expected.txt "$label.out"; then
        correctness='FAIL'
    fi
    printf '%s mode=%s task_status=%s collector_status=%s output=%s\n' \
        "$label" "$mode" "$task_rc" \
        "$([ "$mode" = B ] && printf '%s' "$monitor_rc" || printf 'NOT_RUN')" \
        "$correctness" > "$label.status" || return 1
    cat "$label.status" "$label.time"
    if [ "$task_rc" -ne 0 ] || [ "$monitor_rc" -ne 0 ] || \
       [ "$correctness" != PASS ]; then
        return 1
    fi
    return 0
}

# Require an explicit continuation check before every measured trial.
run_rc=0
for label in A1 B1 B2 A2 A3 B3; do
    printf 'Check headroom and prior evidence. Run %s? Type yes: ' "$label"
    if ! IFS= read -r answer || [ "$answer" != yes ]; then
        run_rc=1
        break
    fi
    trial "${label:0:1}" "$label" || { run_rc=1; break; }
done
if [ "$run_rc" -eq 0 ]; then
    sha256sum expected.txt warmup.out A1.out B1.out B2.out A2.out A3.out B3.out || run_rc=1
fi
printf 'experiment_status=%s\n' "$run_rc"
printf 'Private evidence retained at %s\n' "$(pwd -P)"
exit "$run_rc"
```

Use only the six predetermined labels; the function is not a general-purpose untrusted argument runner. The six calls are short, serial tasks. Before typing `yes` for each trial, inspect headroom and prior evidence using the admitted VM controls; decline if any safety check fails. Do not automate affirmative responses in your own lab or rerun a label in the same directory. The collector may finish early or report an error; `wait` records its status, which is not proof of valid interval coverage. `date` files are UTC experiment boundary labels and the end label follows collector reaping; they do not separately time the collector and task with subsecond resolution. The elapsed timed command (including the timeout wrapper) is from Bash `time`; do not derive exact interval rates from these boundary files. In an unattended or uncertain environment, use only the simulated activity.

### 12.3 Validate and interpret your observations

1. Verify all six expected status files, task exits, collector exits for B, exact expected output using `cmp` and hashes, and each timing file. If a timeout returns 124, the trial is invalid; stop and keep the evidence rather than comparing it as successful latency. Check unexpected stderr. `sha256sum` can confirm equal output fingerprints, not performance equivalence.
2. In each B output, check headers, expected initial boot-average row and two interval rows. If fewer, more, or scope changes occur, mark the interval evidence invalid/pending. Do not infer exact collector overlap from rounded UTC bounds. Identify fields as snapshots or intervals.
3. Record versions, UTC, resource scope, workload configuration, warm-up, requested cadence, available actual interval information, correctness and limitations. Use the same timer and command for every trial; verify no materially changed environment.
4. Transcribe the `real` values. Do not compute a numerical overhead conclusion if any necessary trial is missing, invalid, or context changed. Report actual run variation, not a universal rule. If the difference is small or inconsistent, conclude unresolved effect at this resolution; do not assert zero overhead.
5. All child tasks should have exited and the collector has been waited for by the script. On interruption, use prior owned-job supervision rules and the authorized VM recovery procedure; never kill arbitrary PIDs. Do not remove the evidence while a child may still write. Review only known generated files in the private directory. Retain or remove them individually after your own verification; `rmdir` may remove the empty known directory. Do not use recursive deletion or change host settings. No backup of system configuration is required because none is modified; preserve existing files and approved recovery path.

### 12.4 Paper fallback and worked comparison

If no admitted VM or `vmstat` is unavailable, use this **SIMULATED** dataset for the same waiting proxy. It is not a historical capture or evidence of tool execution. `NOT_RUN` is expected for A; the actual B collector remains unverified.

| Trial | Mode | Real (s) | Task status | Collector status | Marker |
|---|---|---:|---:|---|---|
| A1 | A | 2.20 | 0 | NOT_RUN | correct |
| B1 | B | 2.21 | 0 | 0 | correct |
| B2 | B | 2.23 | 0 | 0 | correct |
| A2 | A | 2.22 | 0 | NOT_RUN | correct |
| A3 | A | 2.24 | 0 | NOT_RUN | correct |
| B3 | B | 2.25 | 0 | 0 | correct |

A median = 2.22 s, range = 2.24−2.20 = 0.04 s. B median = 2.23 s, range = 2.25−2.21 = 0.04 s. Difference = 0.01 s. Relative change = 0.01/2.22 ×100 ≈ 0.45%. The ranges overlap and the difference is small relative to variation. This fixture does not establish a reliable effect size or absence of overhead. A real experiment requires observations and a better design if more certainty is needed. Explain why a waiting proxy is not a representative compute benchmark. Record actual practice as PENDING / BLOCKED if you did not execute it.

## 13. Evidence and reporting template

Use a simple private record; adapt with the structured-data and validation skills from module 03. Maintain raw evidence separately from a sanitized report. For each metric identify the producer and metric definition, not just a name. Do not publish raw identifiers, sensitive paths, command arguments or private data. No need to upload any records to a cloud service.

```text
Experiment ID: (private, sanitized)
Question / intended comparison:
Evidence label: OBSERVED / SIMULATED / other applicable label
Workload / input fingerprint / expected output / correctness:
Environment (native / VM / WSL / container), kernel, utility versions:
CPU / memory entitlement and measurement scope; unknowns:
Warm-up / cache regime / background activity / concurrency:
UTC start-end and clock uncertainty:
Elapsed timing method; cadence, window, duration, sample count:
Collector configuration, units, available fields and gaps:
Command, exit status, artifact reference (private), output verification:
Raw trials, exclusions with reasons, median, min, max, range:
Calculated comparison with formula, denominator and units:
Observer impact / confounders / unresolved uncertainty:
Hypothesis and discriminating test (if appropriate):
Cleanup / resource release / next verification:
```

Baseline table example schema (fill with your data; not observations):

| Run ID | Condition | Metric | Value | Unit | Scope | Window / elapsed | Status / evidence label |
|---|---|---|---|---|---|---|---|
| ... | idle/active/A/B | ... | ... | ... | ... | ... | ... |

Record missing numeric values as unavailable with reason, not fabricated 0. Preserve source versions and provenance. Do not report a verified root cause from this experiment alone; it changes a collector setting and measures a waiting task, not a production incident.

## 14. Industry applications and trade-offs

| Discipline | Application of this lesson |
|---|---|
| Software / backend engineering | Reproducible latency and throughput comparisons for correct equivalent work. |
| Data engineering | Baselines for fixed data volume, format, cache state and output quality; separate bytes/s from records/s. |
| DevOps, SRE, platform engineering | Time-aligned service and resource observations, missing telemetry handling, bounded sampling and cost-aware retention. |
| ML engineering / MLOps | Compare training-like step time and samples/s with fixed input/batch/configuration and quality; avoid interpreting GPU activity as training throughput. |
| Generative AI / agentic engineering | Define request/token/task outcomes, latency boundaries, errors and instrumented workflow overhead; no paid APIs needed here. |
| Cloud / AI infrastructure | Compare equivalent entitlement and workload; avoid confusing instance size or allocation with delivered work. |
| Distributed systems / full-stack AI | Align client/server timing and acknowledge clock skew; avoid aggregating incompatible percentiles or scopes. |
| Solution engineering / architecture | Document acceptance baselines, assumptions and trade-offs instead of promising improvements from an isolated graph. |

**Illustrative cost reasoning:** Same correct workload takes 10 versus 8 minutes on an otherwise identical metered resource priced at an assumed constant 3 cost-units/minute: costs 30 versus 24 cost-units, a 20% reduction under that pricing assumption. Actual billing granularity, idle time, fixed charges, monitoring expense and other resources may differ. Lower elapsed time need not lower actual cost. Reduce waste by choosing a measurement cadence and retention appropriate to the decision; do not sacrifice security, correctness or reliability for a better graph.

## 15. Common mistakes and how to correct them

| Mistake | Correct approach |
|---|---|
| Comparing host utilization to a constrained container | Reconcile scope and entitlement first. |
| Treating an idle baseline as normal active workload performance | Keep separate baseline types. |
| Mixing MB, MiB and Mbit | Convert explicitly and preserve original unit. |
| Dividing by requested delay despite jitter | Use actual compatible elapsed time. |
| Treating a gauge decrease as a counter reset | Identify metric type first. |
| Treating a reset, hotplug or restart as negative traffic | Reject incompatible deltas; validate continuity. |
| Averaging a boot-average row with interval rows | Separate initial and interval semantics. |
| Averaging unequal rates or separate percentiles indiscriminately | Aggregate by correct denominator or underlying population. |
| Calling sampled maximum the true peak | Label sampling limitation. |
| Claiming meaningful production p99 from three trials | Disclose sample size and method; do not overgeneralize. |
| Treating timing resolution as accuracy | Record clock/tool and uncertainty. |
| Comparing only fastest runs | Predeclare inclusion rules, retain all valid runs and failures. |
| Clearing cache or increasing load to force visible differences | Use controlled safe scope or simulated examples. |
| Equating collector effect with exact causal overhead | Matched trials, variability and limitations; report unresolved effects. |
| Treating missing or denied fields as zero | Use explicit PENDING / BLOCKED or unavailable. |
| Declaring success from exit 0 alone | Verify expected output, measurement validity and functional outcome. |

## 16. Independent practice (attempt before requesting solutions)

The following tasks are independent of the worked solutions above. Record reasoning, units, conditions and evidence labels. Do not run additional uncontrolled experiments. Use paper alternatives when admission fails.

### Exercise 1 — Unit and denominator discipline

Convert 24 MiB to bytes and decimal MB. A counter increases by 9,000,000 bytes over 1.5 s. Compute B/s, Mbit/s and MiB/s. Explain why the values alone do not prove application payload throughput. A task consumes 4.5 CPU-s in 3 s; calculate one-CPU-normalized and four-eligible-CPU-normalized shares, and state their assumptions.

### Exercise 2 — Reset-aware rate worksheet

Use this **SIMULATED** series of events. Derive every valid adjacent interval rate, mark unknown intervals, explain why, and compute a combined time-weighted rate for the continuous valid A segment only.

| t (s) | Generation | Events |
|---:|---|---:|
| 0 | A | 400 |
| 1 | A | 460 |
| 4 | A | 730 |
| 5 | B | 10 |
| 7 | B | 90 |
| 9 | B | unavailable |
| 10 | B | 180 |

Describe what extra evidence is needed for a rate spanning a gap. Explain why monotonic timestamps from unrelated environments cannot be mixed.

### Exercise 3 — Sampling and distribution

A resource gauge is sampled once per second but a workload occasionally bursts for 50 ms. Explain two ways the burst might be hidden and how a cumulative counter or event measurement could help. For durations (ms) `11, 14, 16, 22, 90`, calculate conventional median, mean, range and nearest-rank p95. Explain the limited sample size and why a production p95 claim is unsupported.

### Exercise 4 — Baseline and comparison critique

A report claims a 2× performance improvement: old run used 2 GiB input on a remote filesystem in 20 s, new run used 1 GiB cached input in 10 s, with no output check. Identify the invalid comparisons, propose a matched baseline and an output-validation contract. State whether a resource bottleneck has been verified.

### Exercise 5 — Independent observation and overhead analysis

Without copying the worked calculations, design a small permitted variant of the fixed waiting proxy with duration ≤3 s, same marker and identical commands in both conditions. Select interval/count so the collector can meaningfully overlap the task, respecting the module caps and using at most three repetitions per condition. Obtain admission before live work. Use the prior bounded procedure as a pattern, not a license to run stress tools. Record idle baseline, three matched A/B trials, correctness, UTC, scope, version, collector status, median/range and incremental change; explain any invalid intervals. If live execution is blocked, construct a clearly SIMULATED fixture and retain the live gate as PENDING. Independently justify whether the evidence supports a measurable overhead effect, or remains inconclusive.

### Exercise 6 — Transfer to AI engineering

Design a paper measurement contract for a synthetic training-like data loader or a local mock inference service: workload, output correctness, active/idle baseline, resource scope, relevant outcome and resource metrics, sampling cadence, duration, overhead controls, costs and unknowns. Do not run a GPU workload, remote load test or paid API. State two competing explanations for lower throughput and a safe discriminating test to be developed in later lessons.

## 17. Mastery gate and next lesson

Before proceeding, demonstrate independently that you can:

| Gate | Required evidence |
|---|---|
| Fundamentals | Explain baseline types, scope, counter/gauge/rate, duration, cadence, window and reporting cadence in your own words. |
| Numerical reasoning | Correctly solve the unit, rate, utilization and summary exercises with denominators and units; reject invalid intervals. |
| Sampling | Distinguish initial historical and interval rows; explain snapshot/rate, aliasing, clock limitations and missingness. |
| Experiment design | Submit matched conditions, warm-up, three measured trials per condition or labelled simulated alternative, correctness checks and raw evidence references. |
| Observer effect | Submit baseline and overhead comparison, report median/range, explain confounding and why the proxy is limited. |
| Safety and evidence | Respect admission, resource caps, privacy, child ownership and cleanup; label all observed, simulated, calculated and pending evidence correctly. |
| Independent defence | Explain why a claim of improvement or cause may not be justified, and propose a next bounded test. |

These are formative mastery criteria, not a claim of completed learner assessment. Safety and live-lab admission are veto gates. Conceptual mastery can be demonstrated through fixtures if the environment is unavailable, but live practical competency remains pending until authorized verification. Retry gaps using the appropriate prerequisite; do not advance merely because the material was read.

**Key principle:** measure useful work under defined conditions, collect compatible observations, calculate with the correct units and denominators, preserve uncertainty and verify correctness. Monitoring is a tool for reasoning, not a substitute for reasoning.

Next: [03-uptime-w-load-average-and-linux-pressure.md](03-uptime-w-load-average-and-linux-pressure.md). That lesson applies these principles to load averages and pressure. Later lessons develop `vmstat` (11), execution timing (21), PSI (25), controlled benchmarking (44), incident triage (45) and recovery verification (46). Reuse your baseline worksheet in `Labs/01-collect-cpu-memory-disk-and-network-baseline.md` and the monitoring toolkit project. These names refer to the original scheduled curriculum, not a claim that all corresponding lesson bodies exist.
