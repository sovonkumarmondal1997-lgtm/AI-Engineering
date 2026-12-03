# 11 — Benchmark Baselines, Warmup, Repeatability and Variation

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C06-System Performance Engineering and Integrated Assessment/`  
**Module:** `17-System-Performance-Measurement-and-Troubleshooting/`  
**Lesson:** `11-benchmark-baselines-warmup-repeatability-and-variation.md`

## 1. Learning objectives and prerequisite readiness

Imagine two versions of a document-processing application. Version A finishes a task in 20 milliseconds and Version B finishes it in 17 milliseconds. Is B faster? Perhaps. But suppose A was measured immediately after starting, B had already loaded its data, or B processed fewer records. Suppose B returned an incorrect result. The numbers alone cannot establish a fair improvement.

A **benchmark** is a defined test used to characterize performance under specified conditions. Benchmarking is not simply running an application and reading a stopwatch: it requires a question, a workload, a measurement procedure, evidence of correctness and an honest interpretation of the results.

In Lessons 01–10 you learned what to measure and how to reason about potential constraints. This lesson teaches how to produce and compare performance evidence responsibly. The next lessons use that evidence to investigate symptoms, evaluate hypotheses and decide whether to escalate an issue.

By the end of this lesson, you should be able to:

- Explain benchmark purpose, scope, representative workloads, baselines and candidate configurations.
- Define the measurement boundary, input, unit of work, output correctness and metric population.
- Distinguish cold-start, warmup and warmed measurements without assuming one is universally preferable.
- Record five repeated trials, retain raw values and calculate minimum, maximum, mean, median, range and a simple nearest-rank percentile.
- Compare matched measurements using absolute differences, speedup and percentage time reduction.
- Explain repeatability, reproducibility, timing limitations, measurement variation and potential confounders.
- Design a small interleaved comparison and a predeclared invalid-sample rule.
- Interpret benchmark results without confusing descriptive evidence with statistical certainty or a verified bottleneck.
- Produce a complete, redacted benchmark record and identify the next safe verification step.

### 1.1 Prerequisite checkpoint

Revisit Modules 04–10 for processor execution, memory, storage, operating systems and filesystems; Module 12 for runtime behavior; Modules 14–16 for security, virtualization and accelerators. Use Lessons 01–10 for performance metrics, time units, workload constraints, resource accounting, achieved arithmetic rates, Roofline limits and speedup. Only simple arithmetic, ordering numbers and basic system concepts are needed.

| Checkpoint | Expected understanding |
|---|---|
| What is latency? | Elapsed duration of a defined operation. |
| What is throughput? | Work completed per unit of time, with the population identified. |
| Convert 0.025 s to milliseconds. | 25 ms. |
| What is a cache? | Storage of reusable information that can avoid or reduce more expensive work. |
| Why can CPU time differ from elapsed time? | Work may wait or execute concurrently across CPU contexts. |
| Why can GPU submission time differ from completion time? | Device work may proceed asynchronously after the host returns. |
| A task takes 100 ms before and 80 ms afterward. What is its speedup? | 100 ÷ 80 = 1.25×, assuming equivalent work. |
| Why is a theoretical peak not a benchmark result? | It describes a capability or model, not an observed test outcome. |

If you cannot answer a checkpoint, revisit that prerequisite before proceeding. There is no requirement to install Python, run GPU workloads, purchase hardware, or use paid services.

### 1.2 Learning route and evidence labels

Read the concepts in order, draw the timing boundaries, calculate the supplied benchmark summaries, compare the guided cases, complete independent exercises and explain your conclusions without consulting the answers. The required route is entirely offline: paper, a calculator or a private text editor is sufficient.

All times, machine profiles, workloads and prices in the teaching examples are fictional unless explicitly stated otherwise. Use the module evidence contract:

| Label | Meaning |
|---|---|
| SUPPLIED-SYNTHETIC | Fictional sample times, workload descriptions or telemetry supplied for practice. |
| CALCULATED | Arithmetic derived from identified inputs; inherits their limitations. |
| ESTIMATED | A prediction with explicit assumptions, not a measured outcome. |
| SPECIFICATION | Published capability for a specified hardware or software configuration, not a test result. |
| OBSERVED | Information actually collected in an authorized setting with method, scope, units and time recorded. |
| UNKNOWN | Missing or unsupported information; never replace it with zero. |

A summary calculated from the supplied arrays remains synthetic-based evidence. An optional local stopwatch or program result is separately labeled OBSERVED only if you actually obtain it. It does not prove comparative hardware performance.

## 2. Benchmark purpose, workload and scope

### 2.1 What a benchmark measures

A benchmark turns a performance question into a repeatable procedure. Its result is meaningful only in relation to the particular test.

```text
Performance question
    -> define input, work and expected output
    -> select system/configuration and conditions
    -> define timing boundaries and metrics
    -> execute a bounded test or analyze supplied evidence
    -> validate correctness and retain raw results
    -> summarize, compare and qualify the conclusion
```

Examples of distinct questions:

| Question | Unit of work | Suitable metric |
|---|---|---|
| How long until a local application is ready? | One startup under stated conditions | Startup elapsed time (ms or s) |
| How long does a transformation take? | One fixed input dataset | Completed-job elapsed time |
| How quickly can a service complete requests? | Correct completed requests in a defined interval | Goodput (requests/s), latency and errors |
| How fast is a small arithmetic routine? | Fixed operations or calls | Time per call, or operations/s with stated convention |
| Does a GPU inference configuration improve the user experience? | Matched requests and output-quality contract | End-to-end latency, goodput and errors |

A microbenchmark studies a small operation in isolation. A component benchmark studies a defined subsystem or stage. An end-to-end benchmark includes the user-relevant path from a stated beginning to a completed result. These categories describe scope rather than strict universal benchmark classifications.

Consider a fictional image pipeline: input read = 30 ms, transform = 20 ms, output write = 50 ms, with no overlap. The isolated transform takes 20 ms. The end-to-end job takes 100 ms. Reducing the transform to 10 ms yields 2× component speedup but only 100/90 ≈ 1.111× whole-job speedup. The numerical difference is explained by Lesson 10. A benchmark of one stage cannot stand in for a benchmark of the entire job.

### 2.2 Representative workloads

A workload is representative when the characteristics relevant to the question resemble those of the intended use case. A single input does not necessarily represent all input sizes, distributions, request patterns or device conditions.

For a file-processing task, record the file count, format, total bytes, size distribution, data content characteristics and expected output. For inference, relevant properties can include model version, precision, input length, output length or stopping rule, batch size, concurrency, and required answer quality. Do not require actual inference or real customer data in this lesson.

A test with ten small records may be useful for explaining the method. It is not evidence that a terabyte-scale job or a production service behaves the same way. Very small inputs may fit into cache, whereas larger ones require storage or DRAM access; larger batches may alter arithmetic intensity or queueing. Changing the question requires a new workload contract.

### 2.3 Standardized benchmark versus a custom test

A standardized benchmark suite specifies workloads, execution rules and reporting methodology. A custom benchmark can be more representative of a particular application but requires the engineer to define the procedure and document its limitations. SPEC CPU 2017 is an example of a CPU-intensive standardized suite: it has specific rules for running tests, validating outputs and disclosing configurations. Those rules apply to that suite, not to every experiment. Our paper exercises are not SPEC runs or estimates of SPEC scores.

When reading a published result, distinguish the published measured score from the hardware specification, review the workload and conditions, and check whether the reported metric addresses your own question. Never imply that a result from another machine is your own observation.

## 3. Baselines, candidates and correctness gates

### 3.1 What is a baseline?

A baseline is the reference against which subsequent measurements are compared. It can be an existing application version, an unchanged configuration or a documented previous measurement. It is not automatically the fastest available configuration or a permanent target.

A candidate is the alternative being evaluated. A control is a reference condition retained to help isolate the effect of a proposed change. A baseline can serve as a control in a comparison, but a historical baseline measured under different conditions may not be an adequate experimental control.

| Item | Baseline A | Candidate B |
|---|---|---|
| Purpose | Current behavior | Proposed change |
| Input and work | Same declared dataset | Same declared dataset |
| Output | Same correctness contract | Same correctness contract |
| Changed factor | Reference implementation | One specified implementation change |
| Measurement | Same timer and boundaries | Same timer and boundaries |
| Environment | Matched where possible | Matched where possible |

When comparing hardware, the hardware is deliberately different. When comparing software versions, the version is deliberately different. Record such differences rather than claiming that every condition is identical. Other relevant factors should remain controlled or their differences should be disclosed.

### 3.2 Correctness before speed

Suppose the baseline calculates a correct sum of 499,500 in 20 ms, while a candidate returns 450,000 in 10 ms. The candidate fails the required output. Although its elapsed time is half as long, it has not demonstrated a valid 2× speedup of the required calculation.

For deterministic tasks, a known answer, record count, content comparison or invariant may be appropriate. For floating-point results, a predeclared numerical tolerance may be required. For ML tasks, a defined quality or accuracy criterion may be necessary. A successful exit status or nonfailed response alone does not prove that the output is correct.

Define the gate before examining the timing results. Record failures and their durations separately if relevant; do not treat them as successful work. A test may intentionally study failure latency, but that is a different question. A candidate that changes the required output quality must be evaluated under an explicitly revised contract, not silently compared with the original.

### 3.3 Benchmark contract

A benchmark contract is a concise written specification of the experiment, not a guarantee of performance. Before testing, fill in:

```text
Question and intended use:
Workload ID, size, input characteristics and expected output:
Baseline A and candidate B (one intended difference):
Environment and scope (host/process/VM/container/device):
Measurement metric, unit, start and stop conditions:
What initialization, I/O and validation are included/excluded:
Cold or warmed state, and how it is defined:
Preparation / warmup count and separately retained values:
Measured repetitions and planned run order:
Correctness gate and handling of unsuccessful work:
Invalid measurement criteria and raw-data retention:
Summary statistics and comparison direction:
Safety limit, stop conditions and resource constraints:
Known unknowns and limitations:
```

Decide whether the desired result is lower elapsed time, higher correct throughput, a lower cost for equivalent work or another outcome. Record the criteria for a practically useful improvement before viewing results. A threshold such as a 10% median-time reduction is a teaching or application-specific decision, not a universal standard or statistical test.

## 4. Timing boundaries, measurement duration and sampling

### 4.1 Where does the timer begin and end?

The same application can produce different correct measurements if the timing boundaries differ. Consider a fictional job whose stages do not overlap:

```text
0 ms       12 ms        30 ms           75 ms        100 ms
| setup    | read input | transform     | write out  |
|<---------------- end-to-end: 100 ms -------------->|
                        |<- compute: 45 ms ->|
```

Setup takes 12 ms, read takes 18 ms, compute takes 45 ms, and output takes 25 ms. Timing just the transform gives 45 ms. Timing the full path gives 100 ms. Either is legitimate when answering the corresponding question; comparing the two as if they measured identical work is not.

Decide whether output writing means an application acknowledgement or durable persistence (Lesson 06). Define whether correctness verification is inside the timed path or performed afterward. If validation is outside, it must still run for every trial. If the application normally spends time on validation as part of useful service, excluding it may answer a narrower question.

### 4.2 Elapsed time versus CPU time

Elapsed time measures how long a defined task takes to finish. CPU time accumulates scheduled execution time in its specified scope. A process that spends 30 ms computing and 70 ms waiting has 100 ms elapsed time in this simple nonoverlapping scenario. Reducing CPU time alone does not guarantee a corresponding reduction in the elapsed time of a concurrent program.

Use an elapsed-time timer suitable for interval measurement, not subtraction of wall-clock timestamps that may be corrected by the system. A monotonic timer is designed not to move backward. Its resolution is the smallest timing increment it can distinguish; precision concerns the agreement among repeated results; accuracy concerns closeness to the intended quantity. More decimal digits do not guarantee any of these.

Example: a timer with an illustrative resolution of 1 ms reports a tiny task as 0 ms in one run and 1 ms in another. That does not prove the task took no time or varied by an exact millisecond. It is near the timer's resolution. Mark the limitation instead of dividing by zero or claiming infinite speedup. A longer aggregate measurement of repeated work can sometimes help, but it changes the contract and can change cache state; do not enlarge the optional exercise to force a result.

### 4.3 Asynchronous work and completion

Host code can submit accelerator or asynchronous I/O work and return before the work finishes. For example:

```text
Host submits operation   Host returns           Result ready
0 ms                     2 ms                   20 ms
|--- submission: 2 ms ---|
|------------- completed operation: 20 ms ------|
```

The 2 ms measures submission in this fictional trace, not completed computation. If 2 billion defined operations actually finish after 20 ms, the completed-work rate is 2e9/0.020 = 100 GFLOP/s. Dividing by 2 ms gives 1,000 GFLOP/s, an inappropriate rate for completed work. A real device timer or completion mechanism must be chosen to match the intended device and stream scope. Device-specific programming and synchronization are deferred; no GPU execution is needed here.

### 4.4 Test duration versus sampling interval

Test duration is the time over which the workload is measured. A sampling interval is the spacing between observations of a metric. A 10-second test with one CPU reading each second can miss short bursts. The CPU reading is not a request-latency sample. Likewise, ten request times need not correspond to ten equally spaced resource observations.

For cumulative counters, use matched start and end values, check for resets and divide by actual elapsed time (Lesson 02). Do not compare a one-minute load average directly to a single 10 ms operation. Match scopes and time windows. More frequent instrumentation can consume CPU or memory and distort the very test you are studying. No new monitoring agent, tracing facility or sampling loop is required in this lesson.

## 5. Cold state, warmup and warmed measurements

### 5.1 Why first execution can differ

On first use, a runtime may initialize libraries, allocate buffers, load model weights, populate caches or compile operations. Later calls may reuse prepared state. These mechanisms can change elapsed time, even with the same input and output. On other systems, later runs may slow down as buffers fill, temperature rises or background contention changes. Do not assume that warming up always makes performance faster.

```text
Cold/startup trial:    [ initialization ][ useful work ][ result ]
Warmup trial:          [ preparation + exercise ][ result ]  retained separately
Warmed trial 1:        [ useful work ][ result ]
Warmed trial 2:        [ useful work ][ result ]
...                    [ useful work ][ result ]
```

The boxes indicate logical phases, not universal time lengths. A warmup is an explicitly defined preparation trial or phase before the measured series. A warmed trial is a test conducted after that preparation. A truly steady state would require evidence that relevant behavior has stabilized; one warmup does not establish it. In the classroom fixture, "warmed" means after the stipulated single warmup only.

### 5.2 Two valid but different benchmarks

| Design | Cold-start question | Warmed question |
|---|---|---|
| Goal | Time to first usable result | Repeated work after defined preparation |
| State | Specified fresh application state | Specified initialized application state |
| Timing | Includes declared startup | Starts after declared preparation |
| Reporting | First-use durations and correctness | Warmup separately, measured durations and correctness |
| Limitation | Fresh process does not guarantee cold OS or hardware caches | Preparation does not guarantee stable temperature or steady behavior |

A cold-start benchmark might measure from application launch until a verified first result. A warmed benchmark might start after one controlled preparation call and measure five subsequent calls. If only application state is reset, say "fresh process" rather than claiming cold disk cache or cold hardware. Do not reboot, flush OS caches, clear memory, alter power settings or restart a real service for this lesson. Use supplied cold-start values if the question requires a fresh state.

Suppose three synthetic first-result times are 90, 94 and 92 ms, whereas three warmed times are 25, 26 and 24 ms. Their medians are 92 and 25 ms respectively. The difference (67 ms) describes these two conditions; it is not an isolated measurement of initialization duration, because other state effects may contribute. Do not combine the six values into a single warmed latency estimate.

### 5.3 Warmup rule and fairness

Use one explicitly identified warmup for each configuration in the supplied exercise. Preserve those values, even if they are unusually large. Exclude them from the warmed summary by the predeclared definition, not because they look inconvenient. If your production question concerns first use, retain and analyze startup measurements as the primary evidence instead.

If a warmed sequence trends downward or upward, report that pattern. A separate longer experiment may be needed in a later authorized environment to study stabilization. The present exercise does not require that experiment. Never continue running a benchmark simply until a desired value appears.

## 6. Repetitions, repeatability and reproducibility

### 6.1 Why repeat a test?

A single time is a single observation of a particular execution. Scheduling, interrupts, cache state, power state, input differences and timer effects can change later observations. Repeated measurements reveal the distribution of recorded values and whether a conclusion depends on one unusually fast or slow result.

In this lesson, a trial is one completed execution of the declared task. A repetition is another execution of the same contract. Record trial order, not just the sorted list. Five measured repetitions are a bounded teaching design, not a universally adequate sample count. A repeated batch benchmark is also possible, but each batch's elapsed time is not automatically a set of independent per-request latencies.

| Term | Meaning for this lesson |
|---|---|
| Repeatability | Agreement when measurements are repeated under specified closely matched conditions. |
| Reproducibility | Agreement when the procedure is repeated under stated changed conditions, such as a different operator or machine. |
| Variation | Differences among results, which may reflect random or systematic influences. |
| Confounder | A factor that changes alongside the intended comparison and provides an alternative explanation. |

Usage of repeatability and reproducibility can vary across technical disciplines; this lesson uses the measurement-oriented definitions above. Do not claim reproducibility merely because five trials on one device are similar. A written procedure makes independent repetition possible; it does not show that another person has actually reproduced the outcome.

### 6.2 Interleaving and order effects

Imagine measuring all five A trials before all five B trials. If the device gets warmer or another application starts midway, the configuration difference is entangled with time. Interleaving can reduce some order effects by distributing A and B across a shared interval.

A paper plan for one warmup per configuration and five measured trials per configuration:

```text
Preparation: warm A once; warm B once (record both)
Measured round 1: A1 B1
Measured round 2: B2 A2
Measured round 3: A3 B3
Measured round 4: B4 A4
Measured round 5: A5 B5
```

This is an alternating-order plan, not a claim that randomized design or formal statistical control has been achieved. It assumes the configurations retain their declared prepared states and switching does not alter the work. If they share caches or interfere with each other, document potential carryover; do not pretend that interleaving removes it. If switching requires restarting a service or changing system settings, use a synthetic plan instead. The supplied arrays below do not specify actual execution order or environmental observations; do not retroactively label them interleaved.

### 6.3 Raw records and invalid samples

Keep every raw value with its trial ID, timestamp or supplied order, state and correctness result. Maintain a separate calculation table. Predeclare how an invalid measurement is identified. Examples include a timer boundary that was not reached, a verified counter reset, the wrong input or an interrupted execution. A correctness failure is also a failed trial and must remain in the failure record. Do not silently replace it with a successful timing.

An unexpectedly slow sample is not automatically invalid. It may be a real symptom. If independent evidence establishes an invalid measurement, retain it in the raw record, explain why it is not included in the valid summary, and disclose the valid and excluded counts. Any permitted replacement trial must be predeclared and bounded; do not repeat indefinitely to obtain a favorable value. In the supplied five-trial fixtures there are no established measurement faults, so all five values are included.

## 7. Descriptive statistics and worked benchmark calculations

These summaries describe the recorded sample; they do not establish statistical significance or predict all future executions. Use a calculator or paper. All examples in this section are SUPPLIED-SYNTHETIC with CALCULATED summaries.

### 7.1 Mean, median, minimum, maximum and range

For a nonempty list of valid durations, denote each duration by `t_i` (in ms), and sample count by `n`.

$$\text{Mean}=\frac{\sum_{i=1}^{n}t_i}{n}$$

The sum is the total of the recorded durations, not necessarily the experiment's wall-clock duration if work overlaps or there are gaps. The mean has the same time unit as each observation.

To find the median, sort the values from smallest to largest. For odd `n`, select the middle value. For even `n`, average the two central values. The median is less sensitive to the magnitude of an extreme value than the mean, but it does not describe all slow observations.

$$\text{Range}=t_{\max}-t_{\min}$$

Minimum and maximum are the fastest and slowest recorded times, respectively, not guaranteed system limits. Range describes spread between those two observations. It is sensitive to extreme values and sample count.

Worked example: [8, 12, 10, 14] ms. Sorted [8, 10, 12, 14]. Sum = 44 ms, mean = 44/4 = 11 ms, median = (10+12)/2 = 11 ms, min = 8 ms, max = 14 ms, range = 6 ms. With an empty sample, these summaries are undefined; record UNKNOWN rather than zero.

### 7.2 Required baseline and candidate example

Both configurations are stipulated to produce the same expected result. Their fictional input and work are matched. Warmup is preserved but excluded from the warmed summary by the design. Actual environmental metadata are not supplied.

| Trial | Baseline A (ms) | Candidate B (ms) |
|---|---:|---:|
| Warmup (separate) | 40 | 36 |
| 1 | 20 | 17 |
| 2 | 21 | 18 |
| 3 | 19 | 16 |
| 4 | 22 | 19 |
| 5 | 28 | 25 |

For A:

1. Preserve the original order: [20, 21, 19, 22, 28].
2. Sort a copy: [19, 20, 21, 22, 28].
3. Sum: 20+21+19+22+28 = 110 ms.
4. Mean: 110/5 = 22 ms.
5. Median: the third value = 21 ms.
6. Range: 28−19 = 9 ms.

For B:

1. Preserve the original order: [17, 18, 16, 19, 25].
2. Sort a copy: [16, 17, 18, 19, 25].
3. Sum: 17+18+16+19+25 = 95 ms.
4. Mean: 95/5 = 19 ms.
5. Median: the third value = 18 ms.
6. Range: 25−16 = 9 ms.

| Summary | A | B |
|---|---:|---:|
| Valid measured repetitions | 5 | 5 |
| Mean (ms) | 22 | 19 |
| Median (ms) | 21 | 18 |
| Minimum (ms) | 19 | 16 |
| Maximum (ms) | 28 | 25 |
| Range (ms) | 9 | 9 |
| Warmup time (ms, separate) | 40 | 36 |

A simple raw-value plot follows. Each `#` represents exactly 1 ms of elapsed time; the numbers are synthetic and bars are not additional measurements.

```text
Trial   A (ms)                          B (ms)
1       #################### 20         ################# 17
2       ##################### 21        ################## 18
3       ################### 19          ################ 16
4       ###################### 22       ################### 19
5       ############################ 28 ######################### 25
```

Both series contain a slower fifth trial. The identical 9 ms range does not establish identical distributions in general, nor explain the slow trial. Here each supplied B value happens to be 3 ms below the corresponding A entry. Trial numbers alone do not establish experimental pairing. No independently documented error justifies deleting 28 or 25.

### 7.3 Speedup, time reduction and throughput

Using the medians as the predeclared descriptive summary:

$$S=\frac{T_A}{T_B}=\frac{21\ \text{ms}}{18\ \text{ms}}=\frac{7}{6}\approx1.167$$

`S` is a dimensionless ratio, interpreted as approximately 1.167× median-time speedup for this supplied comparison. The absolute median-time difference is 21−18 = 3 ms. The percentage reduction is:

$$R=\frac{T_A-T_B}{T_A}\times100\%=\frac{3}{21}\times100\%\approx14.3\%$$

Do not call the time reduction 16.7%. That is the percentage increase in the reciprocal rate under an ideal fixed-work, sequential, no-extra-overhead assumption. For example, if exactly one correct task is completed every 21 ms without other delay, the hypothetical rate is 1/0.021 ≈ 47.619 tasks/s. At 18 ms it would be 1/0.018 ≈ 55.556 tasks/s. These are reciprocal-median estimates for an idealized task stream, not measured throughput of the five trials or a concurrent service.

If five completed tasks truly occupy 110 ms of nonoverlapping measured time without gaps, their aggregate rate would instead be 5/0.110 ≈ 45.455 tasks/s. The same assumption gives 5/0.095 ≈ 52.632 tasks/s for B. The fixture does not provide a continuous experiment clock, so report these as conditional calculations only. For real throughput, count completed correct work over a defined shared elapsed window.

### 7.4 Percentiles and small samples

Revisit Lesson 01: for this course, nearest-rank percentile uses a sorted list and rank `ceil(p*n)` for a fraction `p` in (0,1], where `ceil` rounds upward to an integer. Other implementations may use different estimators. Specify the method.

For five observations, nearest-rank p95 uses rank ceil(0.95×5) = ceil(4.75) = 5, so the p95 is the maximum. A's p95 is 28 ms, B's is 25 ms. These numbers describe the small supplied samples; they do not reliably characterize production tail latency. The same issue applies to p99 with five samples. A conventional even-sample median averages central values, whereas nearest-rank p50 may select just one central observation; do not silently substitute one definition for the other.

To see why average latency can hide slow work, compare two fictional sets [10,10,10,10,60] ms and [20,20,20,20,20] ms. Each mean is 20 ms, but the maxima are 60 and 20 ms and medians 10 and 20 ms. Neither summary alone fully describes a user's experience. Report the raw values and relevant metrics, and avoid averaging percentiles across disjoint populations as if the result were the percentile of the combined requests.

### 7.5 Mandatory mastery example: slow observations matter

Raw values [9, 10, 11, 30, 10] ms. Sorted [9, 10, 10, 11, 30]. Sum = 70 ms, mean = 14 ms, median = 10 ms, range = 30−9 = 21 ms. Nearest-rank p95 = 30 ms for this sample.

If you unjustifiably remove 30 ms, the remaining sum is 40 ms, mean = 10 ms, median = 10 ms and range = 2 ms. The modified table conceals a real supplied observation and creates a misleading impression of consistency. The correct conclusion is that four values cluster around 10 ms and one is slower; the reason is not established.

## 8. Measurement variation, confounders and benchmark-specific methods

### 8.1 Where variation comes from

| Potential influence | Internal mechanism or reason | Safe way to reason about it |
|---|---|---|
| Different input | More records, longer sequences or different access patterns change work | Compare documented input ID, shape and count |
| Runtime initialization | Loading, allocation or compilation adds work | Compare separately defined cold and warmed states |
| CPU scheduling | Other tasks consume processor time or affect ready queues | Note ordinary existing monitoring if authorized; otherwise UNKNOWN |
| Cache state | Repeated accesses may avoid expensive memory/storage operations | Document preparation, input reuse and measurement boundaries |
| Memory pressure | Reclaim and paging can slow useful work | Check matched available-memory and pressure evidence, if supplied |
| Storage and network | Device queues or remote dependencies may change elapsed time | Compare aligned metrics; do not probe external endpoints |
| Power and temperature | Frequency and device performance may change with operating state | Record supplied/visible state without altering settings |
| Virtualization | Contention, quotas and shared host resources alter effective capacity | Identify execution scope and available entitlement information |
| Measurement tooling | Sampling, logging or timer overhead can perturb short operations | Keep instrumentation consistent and state its limits |
| Incorrect work | Fewer operations or invalid output create falsely attractive times | Apply correctness gate before comparing |

These are candidate explanations, not automatically confirmed mechanisms. A slower fifth trial may be due to an OS scheduling delay, but no cause can be selected from its time alone. If observed behavior is unstable, stop optional work rather than modifying the environment.

### 8.2 Descriptive comparison is not proof

A lower median can coexist with larger spread. Consider A = [20,20,20,20,20] and B = [10,10,10,10,90] ms. A's mean is 20 ms and B's mean is 26 ms. B's median is 10 ms, but its range is 80 ms and maximum is 90 ms. If the user requires every supplied trial to finish in at most 50 ms, A passes that illustrative rule and B fails. A median-only decision would miss the failure.

Do not claim a statistically significant difference from a five-trial exercise. The sample may be small, dependent, affected by ordering, unrepresentative, or collected under incomplete conditions. This lesson uses summaries and explicit limits only. Formal inference, confidence intervals, sample-size determination, distribution modeling and advanced experiment design belong later.

### 8.3 Microbenchmark-specific choices

For tiny code snippets, a tool may time many calls together to reduce relative timer overhead. Setup may be outside the timed section. The minimum of repeated timings can be a useful descriptive indication of relatively low-interference execution cost when other delays predominantly add time. It is not a guaranteed lower bound for all future executions, and is not typical user-facing latency.

Python's `timeit` is designed for timing small code snippets. Its default elapsed timer is `perf_counter`; its default handling of cyclic garbage collection differs from ordinary execution. Those choices can be suitable for an isolated question but may exclude behavior that matters to the full application. The appropriate reporting summary depends on the question and the benchmark's documented rules. Do not apply the microbenchmark minimum as a universal performance statistic.

For user-facing services, slower requests matter; report latency distributions, correctness, error fractions and useful throughput within the intended measurement scope. For standardized suites, use their own reporting rules. For instance, SPEC CPU 2017 prescribes repeat and selection rules for its tests, including either the median of three runs or the slower of two in its specified methodology. This is an illustration of predefined reporting rather than a rule for this classroom task.

### 8.4 A complete measurement record

Record at least:

```text
Case alias (no real identifiers):
Evidence label:
Date/time with timezone or synthetic trial order:
System scope and relevant CPU/RAM/storage/network/GPU configuration:
OS, runtime, application and tool versions (when known):
Power/thermal state, background activity, VM/container status:
Workload and result validation contract:
Preparation and timing boundaries:
Duration and sampling method/interval:
Run order, warmup and all raw measured values:
Correctness outcome per trial and invalid-trial reasons:
Summary, sample count, units and calculation trace:
Known differences, missing fields and limitations:
Interpretation and safe follow-up:
```

Avoid serial numbers, IP addresses, real paths, usernames, credentials, tokens, customer information and raw personal logs. Redact before saving or sharing evidence. Mark unavailable fields UNKNOWN. No need to acquire extra information by escalating privileges.

## 9. Engineering applications and trade-offs

Benchmarks help compare a proposed change against a known reference. Their value depends on whether the chosen test represents the desired engineering outcome. Use the following examples as conceptual applications, not instructions to run production experiments.

| Domain | Example fair comparison | Important guardrail |
|---|---|---|
| Software engineering | Two implementations of a fixed data transformation | Identical output, input and timing scope |
| Data engineering | Same dataset and transformation before and after a change | Read/write boundaries, correctness, partitioning and memory pressure |
| Backend engineering | Same request mix and result contract | Separate success and failure, matched demand and latency population |
| ML engineering | Two preprocessing variants on identical data | Equivalent features, model quality and downstream correctness |
| MLOps and AI serving | Same model task under two configurations | Match input/output lengths, quality, batch/concurrency and completed work |
| Infrastructure engineering | Two device configurations for the same task | Resource limits, end-to-end time, cost and reliability |

A faster individual stage can be an unimportant optimization if another stage dominates. A theoretical performance ceiling from Lesson 09 or a predicted speedup from Lesson 10 is useful for a hypothesis, not a substitute for benchmark evidence. A high GPU busy percentage does not establish higher application goodput. A service that becomes faster by returning fewer correct answers is not a valid improvement under an unchanged correctness contract.

### 9.1 Time, resource use and cost

Consider a fictional job with the same validated output and no startup overhead outside the declared billed duration. A uses one worker for 100 s; B uses two workers for 70 s. Each worker is allocated and billed for the entire interval at a hypothetical ₹0.02 per worker-second. These are scenario inputs, not actual cloud prices.

- Speedup = 100/70 ≈ 1.429×; time reduction = 30/100 × 100 = 30%.
- A allocated worker-seconds = 1×100 = 100; cost = ₹2.00.
- B allocated worker-seconds = 2×70 = 140; cost = ₹2.80.
- B saves 30 seconds but costs ₹0.80 more, a 40% increase in the stated scenario.

The fastest option is not automatically the best. Consider deadline, cost, correctness and reliability. Allocated worker-time is not necessarily actual busy CPU time. An actual billing model may include minimum billing intervals, other services and fixed fees; none are assumed here.

### 9.2 Trade-offs in measurement design

More repetitions can reveal variation but consume more time and energy. Longer tests can reveal changes in environmental behavior but cost resources. Warmup clarifies a prepared-state question while concealing startup cost if not reported separately. More detailed monitoring can improve attribution while introducing overhead and privacy risk. Synthetic evidence allows practice without stressing a system but cannot verify hardware behavior. Small experiments are safer and easier to understand but may not generalize to other sizes. Choose the least intrusive design that answers the stated question.

## 10. Evidence-based performance interpretation and troubleshooting

### 10.1 A safe reasoning workflow

```text
Define question and correctness contract
        |
        v
Check comparable workload, metric, state and time boundary
        |
        +-- mismatch / invalid result --> retain evidence; do not claim improvement
        |
        v
Inspect raw observations and summary variation
        |
        v
List alternative explanations + predictions
        |
        v
Select least intrusive authorized evidence request
        |
        +-- unsafe / unauthorized / unstable --> stop and escalate
        |
        v
State supported conclusion, limitations and next step
```

Example: a benchmark becomes slower in its last two trials. Hypothesis H1 is a change in power or thermal state; it predicts a corresponding change in relevant clock or power evidence at the same scope and time. Hypothesis H2 is background contention; it predicts increased competing work or waiting. Hypothesis H3 is an input change; it predicts a mismatch in input ID, size or expected output. A time series alone is compatible with these and other mechanisms. If the only available evidence is the time series, retain uncertainty. Do not force throttling, stop other people's processes, disable security or change hardware settings to test a guess.

### 10.2 Common misleading comparisons

| Claim | What is wrong? | Better conclusion or action |
|---|---|---|
| B is twice as fast because B returned a wrong result sooner | Correctness contract failed | Timing of unsuccessful work; no valid speedup established |
| B is faster because warm B beat cold A | State and possibly boundary differ | Compare matched states; report startup separately |
| The benchmark is 0 ms, so infinite throughput | Timer resolution or invalid duration | Rate undefined; state measurement limitation |
| The best of five B runs beats the mean of five A runs | Different summary rules | Use the same predeclared summary and preserve all values |
| All five samples agree, so the result is accurate | Repeatability does not establish accuracy | Check timer and boundary; document scope |
| CPU load increased, so CPU is the confirmed cause | Correlation and scope insufficient | Seek aligned per-resource and workload evidence |
| Published benchmark X is 2× higher, so my model will be 2× faster | Workload and measurement scope may differ | Treat as a hypothesis; test representative work later |

### 10.3 What to report

For the roadmap example a defensible statement is: "For five supplied warmed durations per configuration, with equal expected output stipulated, A's median was 21 ms and B's was 18 ms. The calculated median-time ratio is about 1.167× and reduction 14.3%. Both ranges were 9 ms. Warmup values were 40 and 36 ms and were excluded by the definition of the warmed comparison. Environment and execution order are unknown. This fictional sample illustrates a comparison method, not statistical significance, measured hardware improvement or verified causation."

Report if the benchmark is incomplete, fails correctness, or cannot be interpreted because the comparison boundary is unclear. A truthful inconclusive result is useful engineering evidence. If real data loss, overheating, persistent unexpected slowdown, service impact, privacy risk or unauthorized access is suspected, stop and notify the responsible owner. The core learning path needs no intervention or stress workload.

## 11. Guided practical activities — benchmark reasoning without system stress

### 11.1 Objectives, tools and safety contract

The following three exercises develop the ability to specify fair comparisons, preserve raw evidence, verify calculations and communicate uncertainty. They are lesson-level activities rather than the later guided incident lab or assessed module project.

**Required tools:** paper, an ordinary calculator or an existing plain-text editor in the approved private workspace. The supplied evidence is sufficient. No internet access, package installation, administrator privileges, paid cloud resources, GPU or additional equipment is needed for the learner.

**Safety boundaries:** do not run a load generator, storage benchmark, network probe, memory exhaustion exercise or stress test. Do not clear caches, change swap, restart real services, alter power settings or kill processes. Use only synthetic inputs. Optional live work must take place on a healthy owned or explicitly authorized device; if the device is managed, obtain owner permission first. Stop on instability, unusual heat, unexpected delay, resource pressure, security concerns or any need for privilege elevation. Use the paper route if in doubt. Ordinary optional monitoring, if any, is limited to three sessions of at most 30 seconds each. Do not measure real user traffic or publish screenshots with private information.

Record all supplied numbers as SUPPLIED-SYNTHETIC, derived arithmetic as CALCULATED, and unavailable metadata as UNKNOWN. Never describe an imagined experiment as executed. Use the supplied answers only after attempting the steps.

### 11.2 Guided case A — a matched workload and a slow observation

**Context:** a fictional local transformation converts the same 1,000 synthetic records into the same expected output under baseline A and candidate B. The transformation is stipulated to pass the same correctness gate for all listed trials. The intended difference is the transformation implementation. No actual system, environmental measurement or live execution is supplied. The time boundary is stipulated to cover the completed transformation; initialization and validation are outside the measured interval, with validation applied after each execution. The full raw arrays are exactly those from §7.2.

| Field | A | B |
|---|---:|---:|
| Warmup (ms) | 40 | 36 |
| Five measured times (ms, supplied order) | 20, 21, 19, 22, 28 | 17, 18, 16, 19, 25 |
| Correctness outcomes | All stipulated pass | All stipulated pass |
| Actual hardware, OS, thermal and power state | UNKNOWN | UNKNOWN |
| Actual interleaved execution order | UNKNOWN | UNKNOWN |

**Steps:**

1. Write a benchmark contract for a warmed transformation comparison. Identify input, output, metric, scope, warmup rule and measurement count. Mark absent metadata honestly.
2. Preserve both raw arrays. Sort separate copies and compute min, max, mean, median, range and nearest-rank p95.
3. Compute the median ratio and absolute/percentage reduction. Use A as the reference denominator.
4. Draw a bar plot for all five durations. Include the slower observations rather than just showing the medians.
5. Consider the alternative explanations of runtime state, background activity and genuine implementation improvement. Specify one piece of aligned evidence that would help evaluate each. Do not declare any one mechanism confirmed.
6. Write a paper-only plan for alternating A/B trials with one warmup each and five measured repetitions each. Identify potential carryover and the need to preserve prepared state. Do not claim that this plan generated the supplied arrays.
7. Write a two-sentence result and limitation, and a privacy-safe measurement record.

**Worked check:** A mean 22 ms, median 21 ms, min 19 ms, max 28 ms, range 9 ms, sample p95 28 ms. B mean 19 ms, median 18 ms, min 16 ms, max 25 ms, range 9 ms, sample p95 25 ms. Median difference 3 ms, ratio 21/18 ≈ 1.167×, reduction ≈14.3%. The fifth observations remain included. Missing environment and actual trial order prevent a causal conclusion. A safe follow-up would be a documented, matched comparison in a suitable authorized environment, not a system change. For this module, the paper plan suffices.

### 11.3 Guided case B — cold and warmed measurements are different questions

**Context:** a fictional local application has an initialization stage and a fixed transform. It is assessed for time to first correct output and time to complete the same transformation after preparation. The supplied cold trials represent fresh application state, not necessarily cold hardware or OS caches. Each warmed configuration has a separate stipulated warmup. All measured trials have correct outputs. Values are synthetic; environmental information is not supplied.

| Trial group | A (ms) | B (ms) |
|---|---|---|
| Fresh application, three first-result trials | 120, 110, 130 | 150, 140, 160 |
| Warmup (separate from both groups) | 45 | 50 |
| Warmed, five completed transforms | 30, 31, 29, 32, 33 | 20, 21, 19, 22, 23 |

**Steps:**

1. State two benchmark contracts: one for first-result latency including initialization, one for repeated transformation latency after preparation.
2. Calculate both medians for each configuration. Calculate B's warmed speedup and cold-start time change relative to A.
3. Decide which configuration satisfies a fictional cold median target of at most 135 ms, and which satisfies a warmed median target of at most 25 ms. These are teaching thresholds only.
4. Explain whether either configuration meets both requirements.
5. Explain why averaging all eight measured values for each configuration would not answer either question. Identify missing evidence for a representative workload and suggest a separate documented comparison if necessary.

**Worked check:** A cold median 120 ms; B cold median 150 ms. B's cold median is 30 ms larger, or 25% longer (30/120 × 100). A warmed median 31 ms; B warmed median 21 ms. Warmed ratio = 31/21 ≈ 1.476×; reduction = 10/31 ≈ 32.26%. A passes the cold target but fails the warmed target; B fails the cold target but passes the warmed target. Neither meets both. Cold versus warmed measurements address different states and boundaries. A deployment decision would need to consider first-use frequency, quality, operational constraints and representative evidence. The two conditions must not be pooled without an explicitly defined usage mix and question.

### 11.4 Guided case C — a faster time with a confounding factor

**Context:** a fictional document application must produce a validated output for 100 records. A developer reports a large improvement from changing the application. The supplied record shows that the second run used a different input. Both configurations were prepared under the same stated warmup policy, but detailed environmental conditions are unavailable.

| Field | Baseline A | Reported candidate B |
|---|---|---|
| Required input | 100 records | 100 records |
| Actual input | 100 records | 50 records |
| Output record count | 100 | 50 |
| Correctness for required input | Pass | Fail — incomplete workload |
| Five measured durations (ms) | 40, 42, 38, 41, 39 | 20, 21, 19, 22, 18 |
| Timing boundary | Completed actual task | Completed actual task |

A separate supplied replay of B processes all 100 records and passes the stipulated correctness contract: [39, 41, 40, 38, 42] ms. Its preparation policy is the same as A. No additional environmental facts are supplied.

**Steps:**

1. Identify why the original comparison fails the benchmark contract, even though both programs returned successfully for their actual inputs.
2. Calculate both original medians, then explain why their ratio is not a demonstrated speedup for the required workload.
3. Compute the replay median, mean and range. Compare with A using the same summary method.
4. Identify which conclusion is supported by the matched replay and which remains unproven.
5. Record the original B values as a mismatched-workload trial group, not as deleted inconvenient data. Keep the replay separate.

**Worked check:** A median 40 ms, B original median 20 ms; ratio 2× compares different amounts of work and fails the intended correctness contract. The replay median 40 ms, mean 40 ms, range 42−38 = 4 ms; A also has median and mean 40 ms and range 4 ms. The replay shows no median-time improvement in these fictional samples. This does not prove equality of all future timings, or that every aspect of the implementation is equivalent. Environmental and statistical limitations remain. No live rerun is required.

### 11.5 Optional bounded local observation — not required for completion

Only if an existing Python 3 interpreter is available, you understand how to run a local script, the device is healthy and authorized, and you can use a private scratch location, you may perform this tiny exercise. Otherwise analyze Case A and leave live evidence uncollected. This is the same kind of small deterministic task used in the later roadmap lab. Do not install Python or any dependency, open a cloud notebook, use real data, or expand the input or repetition count. Read the code first. The exercise has no network access, no external dependencies, no privileged operations and no file writes other than the learner's chosen script file. It runs one warmup and exactly five measured calls. If it behaves unusually or runs for more than a few seconds, stop; do not debug by changing system settings. Remove only the temporary file you created, if you no longer need it and are authorized to do so. Do not use recursive deletion or remove unrelated files.

```python
from time import perf_counter
from statistics import median

# Exactly 1,000 integers. No external input or network.
def work():
    return sum(range(1000))


def sample_ms():
    start = perf_counter()
    result = work()
    elapsed_ms = (perf_counter() - start) * 1000
    if result != 499500:
        raise ValueError("correctness check failed")
    return elapsed_ms


warmup = sample_ms()
samples = [sample_ms() for _ in range(5)]
print("warmup_ms", warmup)
print("samples_ms", samples)
print("median_ms", median(samples))
print("range_ms", max(samples) - min(samples))
```

**What it does:** `range(1000)` supplies integers 0 through 999; their sum is 999×1000/2 = 499,500. `work()` performs the same deterministic task for each call. `perf_counter()` measures an elapsed interval; multiplying seconds by 1,000 expresses it in milliseconds. Validation occurs after the timed interval but is performed for every returned duration. The list comprehension records five calls following one warmup. The output includes the separate warmup, raw list, median and range. This is a reading aid; Python syntax is not assessed at this learning stage.

Expected output **structure only**:

```text
warmup_ms <one nonnegative duration>
samples_ms <list of five nonnegative durations>
median_ms <median of the five durations>
range_ms <maximum minus minimum>
```

No actual timing value is supplied or promised. The script is intentionally tiny, and its durations may be dominated by timer overhead or scheduling variation. A zero displayed duration requires caution and must not become an infinite-rate claim. The warmup does not certify stable conditions. This is one configuration only, not a baseline/candidate comparison. It does not measure CPU peak FLOP/s, standardized benchmark scores, network capacity, storage throughput or GPU performance. A learner who performs it may record raw timings, correctness, method, Python/OS version if known, timing boundaries, timestamp with timezone, environment limitations and the OBSERVED label. Do not invent unavailable fields. If the script fails, record failure and use synthetic evidence instead of repeatedly attempting to force success.

### 11.6 Practical deliverable and completion check

Produce a private lesson-level note with one benchmark contract, the three supplied cases and all calculation traces, a plot or table of the raw observations, a paper interleaving plan and a conclusion explaining the limitations of each case. Optional local evidence, if actually collected, belongs in a separate clearly labeled record. Use a synthetic alias rather than system identifiers. Verify that raw arrays remain unchanged, correct/failed trials are distinguished, warmups are separate, all units and denominators are present, no unverified causal or statistical claim is made, and no unauthorized action is performed. If your note does not pass these checks, correct it before continuing.

## 12. Independent practice and common misconceptions

Work through these exercises without the answer guide. Use only the supplied scenarios and simple arithmetic. All values are fictional, not benchmark measurements from real systems. For each numerical task, include the formula or procedure, substitution, units, result and interpretation. For each design task, state what evidence would invalidate the comparison.

### 12.1 Exercises

1. **Benchmark scope.** A pipeline reads input for 25 ms, computes for 35 ms and writes output for 40 ms with no overlap. Define a component benchmark and an end-to-end benchmark, calculate both elapsed times, and explain why their values are not directly comparable.
2. **Correctness gate.** A completes 200 required records correctly in 80 ms. B returns 190 correct records in 60 ms. Is 80/60 a valid speedup for the required workload? Explain.
3. **Time conversion.** Convert 0.0045 s to ms and µs. If a timer displays durations to the nearest millisecond, explain why a sub-millisecond task is difficult to assess.
4. **Timing boundary.** A device operation is submitted in 3 ms and completes at 30 ms from the same start. If the defined work is 3 billion FLOPs, calculate the completed-work rate and the misleading submission-based rate. Which is appropriate for achieved performance?
5. **Warmup separation.** A warmup lasts 80 ms; measured warmed durations are [20, 18, 22, 19, 21] ms. Calculate the warmed mean and median. What would the mean be if warmup were improperly included?
6. **Mean and median.** For [14, 18, 10, 16] ms, calculate sum, mean, median, min, max and range.
7. **Same median, different spread.** Compare [15,15,15,15,15] ms with [10,12,15,18,35] ms. Calculate both means, medians and ranges. What does median conceal?
8. **Percentile.** Sort [19,12,10,14,15] ms and calculate nearest-rank p95. Why is a strong tail-latency claim unjustified?
9. **Median speedup.** A median is 48 ms and B median is 36 ms for equal work. Calculate speedup, absolute time saved and percentage reduction.
10. **Useful throughput.** In a common 10 s window A completes 200 correct and 10 failed requests; B completes 240 correct and 20 failed requests. Calculate goodput and completion-based error fractions. Explain why the throughput comparison is not sufficient by itself.
11. **Aggregate rate.** Five nonoverlapping tasks take [20,20,20,20,40] ms with no gaps. Compute their actual aggregate completed-task rate under these supplied assumptions. Compare with the reciprocal of the median and explain the difference.
12. **Cold versus warm.** A fresh-process median is 100 ms and a warmed median is 20 ms. Explain why subtracting them does not necessarily isolate initialization time. Design separate tests and identify state requirements.
13. **Order effects.** Propose an alternating-order plan with one warmup and five measured trials per configuration. Explain one possible carryover effect and how you would disclose it if switching could not safely be controlled.
14. **Outlier handling.** Raw durations are [8,9,9,10,50] ms. No timer or input fault is documented. Calculate mean, median and range. May 50 be discarded? What additional evidence would make exclusion justified?
15. **Repeatability and reproducibility.** Five similar results come from the same laptop on the same day. What has been observed? What changed-condition check would strengthen reproducibility evidence, and why does it not automatically establish accuracy?
16. **Confounding factors.** A version appears faster after an OS update and a change from battery to mains power. Identify two competing explanations and a safe paper-only comparison design. Do not instruct the learner to change system settings.
17. **Cost versus speed.** A uses one worker for 60 s. B uses three workers for 25 s. Assume equal correct outputs and an illustrative billing rate of ₹0.04 per allocated worker-second. Calculate speedup, time reduction, allocated worker-seconds and cost. Does elapsed-time improvement guarantee lower cost?
18. **Benchmark report.** A supplied case reports A median 25 ms and B median 23 ms but has no raw arrays, sample count, correctness result or timing boundaries. Write a conclusion and the minimum missing evidence you would request from the authorized owner. Distinguish calculated ratio from verified improvement.

### 12.2 Answer guide

1. Compute-only measures the 35 ms stage; end-to-end = 25+35+40 = 100 ms. They measure different scopes, so a comparison must not conflate them.
2. No. The required output is incomplete; the ratio 1.333× describes unmatched work. Retain B as a failed comparison for the intended objective.
3. 0.0045×1,000 = 4.5 ms = 4,500 µs. Quantization can mask small differences or produce zero displayed values. Report resolution limitations.
4. Completed rate = 3e9/0.030 = 100 GFLOP/s; submission-based division = 3e9/0.003 = 1,000 GFLOP/s. Only the first matches the stated completed-work boundary.
5. Sum = 100 ms, mean = 20 ms, sorted [18,19,20,21,22], median = 20 ms. Incorrectly pooling warmup yields (100+80)/6 = 30 ms, not the warmed mean.
6. Sum 58 ms; sorted [10,14,16,18]; mean 14.5 ms; median 15 ms; min 10 ms; max 18 ms; range 8 ms.
7. First mean 15, median 15, range 0 ms. Second sum 90, mean 18, median 15, range 25 ms. Equal medians conceal variation and slow observations; zero sample range is not a claim of zero future variability.
8. Sorted [10,12,14,15,19]; rank ceil(4.75) = 5; p95 19 ms. The tiny sample does not reliably characterize the distribution tail.
9. 48/36 = 1.333×; saved 12 ms; reduction 12/48×100 = 25%. Equal work and boundaries remain essential.
10. Goodput A 20/s, B 24/s. Completion-based error fractions A 10/210≈4.76%, B 20/260≈7.69%. Higher goodput coexists with higher error fraction; latency, quality, demand and constraints are needed for an overall decision.
11. Total 120 ms = 0.12 s; aggregate rate 5/0.12≈41.667 tasks/s. Median 20 ms, reciprocal 50 tasks/s; the slower task contributes to total duration even though it does not change the median.
12. The 80 ms difference combines state effects and possibly other differences. Define a fresh-process start-to-first-result test and a separately prepared repeated-work test with documented warmup, input and correctness. A fresh process does not establish cold OS caches.
13. Warm A and B separately; measured rounds AB, BA, AB, BA, AB. Shared caches or runtime state can carry effects between trials; document those limitations. Use paper if switching requires unsafe intervention.
14. Sum 86 ms, mean 17.2 ms, median 9 ms, range 42 ms. Keep 50. An independently documented invalid timer boundary or wrong input, under a predefined rule, could justify exclusion from the valid summary; retain original record and reason.
15. Similar samples suggest repeatability under those stated conditions only. A documented repetition by another operator or in a defined changed environment can assess reproducibility. Neither alone establishes timing accuracy or a correct measurement boundary.
16. OS behavior and power state are alternative explanations, in addition to the version change. A hypothetical matched comparison holds OS and power state fixed while changing the version, or varies one declared factor at a time. Use supplied evidence and document limits; do not alter a real system.
17. 60/25 = 2.4×; reduction 35/60 ≈ 58.33%; A 60 worker-s and ₹2.40; B 75 worker-s and ₹3.00. Faster is not cheaper under the assumed billing model.
18. Calculated ratio = 25/23≈1.087×; reduction 2/25=8%. These are arithmetic comparisons of reported medians only. Request raw trial records, counts, input/output validation, warmup policy, time boundary, environment and configuration differences, trial order and summary method. No actual improvement has been independently established.

### 12.3 Misconceptions checklist

| Misconception | Correct understanding |
|---|---|
| One benchmark score measures the entire system | It characterizes a specified workload and method. |
| Baseline means the fastest result | It is the declared reference, not a selected favorable result. |
| Faster output implies correct output | Verify the result contract separately. |
| Warmup should always be discarded | Keep it in the record; exclude it only from the predeclared warmed summary. |
| A warmup guarantees steady state | It defines preparation; stabilization needs evidence. |
| An outlier is always measurement error | Investigate; retain valid slow observations. |
| The mean and median are interchangeable | They emphasize different aspects of a sample. |
| Minimum time is representative user latency | It can describe a best observed trial, not the full experience. |
| Five repeated samples prove a real improvement | They are descriptive evidence with limitations. |
| A high-resolution timer guarantees accuracy | Resolution, repeatability and correctness of scope differ. |
| A fast GPU submission is fast completed computation | Device completion may happen later. |
| More workers always reduce cost | Compare allocated resources, billing, work and quality. |
| A successful command proves a valid benchmark | A correct output and declared measurement contract are also necessary. |
| Similar measurements prove root cause | Alternative mechanisms and independent evidence remain necessary. |

## 13. Learning outcomes, mastery verification and formula revision sheet

### 13.1 Required learning outcomes

Before proceeding, demonstrate the ability to define a benchmark question and representative workload, create a correctness gate and comparison contract, choose cold or warmed measurement, draw the timer boundary, preserve raw repetitions, compute descriptive statistics and compare equivalent work, identify confounders, distinguish repeatability from reproducibility, communicate limitations and propose a safe next evidence request. You should be able to teach these concepts back in your own words without relying on a memorized definition. No real hardware capability is claimed or required.

### 13.2 Closed-book mastery assessment

1. Define benchmark, baseline and candidate. Give an example of a workload that is not representative of a stated production use case.
2. Draw separate timing boundaries for a fresh application from launch to first correct result and a prepared-state repeated task. Explain why their results must not be pooled into a warmed summary.
3. A benchmark submits work in 1 ms, but the result is ready after 10 ms from the same start. Which duration measures completed-work latency? Why?
4. Required roadmap check: from [9,10,11,30,10] ms, calculate mean, median, min, max and range. Explain why 30 cannot be deleted without justification.
5. New transfer check: compare baseline [24,25,23,27,26] and candidate [21,20,22,24,23] ms, both stipulated correct and matched. Calculate medians, means, ranges, median ratio and percentage reduction.
6. For five valid durations, what rank does nearest-rank p95 select? Explain why this is inadequate for strong production-tail conclusions.
7. Explain repeatability versus reproducibility and identify two environmental influences that can affect repeated timings.
8. Write a bounded interleaving plan and a predeclared invalid-sample rule. Explain why you retain the excluded raw observation if an invalid sample is discovered.
9. A candidate has lower latency but fails the expected output contract. Write the correct conclusion; identify a safe next diagnostic step.
10. Explain why a microbenchmark minimum or standardized CPU benchmark score cannot automatically establish production AI-service performance. Identify three additional pieces of representative evidence needed for that application.

### 13.3 Mastery answer check

1. A benchmark is a specified performance test; baseline is the reference; candidate is the alternative. A tiny cached input is not necessarily representative of a large streaming dataset. State workload properties, output and scope.
2. Fresh state: launch → initialization → completed first correct result. Warmed: defined preparation outside the measured interval → start → completed task, with validation. They represent different states and may include different stages.
3. 10 ms measures completion in this trace. Submission returns before completion. A rate based on 1 ms would not measure completed work.
4. Sorted [9,10,10,11,30]; sum 70 ms; mean 14 ms; median 10 ms; min 9 ms; max 30 ms; range 21 ms. There is no documented invalid measurement, so retain the slow observation.
5. Baseline sorted [23,24,25,26,27]; sum 125; mean 25 ms; median 25 ms; range 4 ms. Candidate sorted [20,21,22,23,24]; sum 110; mean 22 ms; median 22 ms; range 4 ms. Ratio 25/22≈1.136×; reduction 3/25=12%. This is descriptive arithmetic for supplied evidence, not a statistical or causal conclusion.
6. ceil(0.95×5)=5, the maximum. There are too few observations to characterize rare slow requests reliably.
7. Repeatability concerns agreement under specified matched conditions; reproducibility concerns agreement under stated changed conditions. Examples include background contention, cache state, power state and runtime version. Neither proves accuracy alone.
8. One separate warmup each, five measured rounds alternating AB/BA; retain all raw values. A verified wrong input or invalid timer boundary under a predefined rule can exclude a trial from the valid summary; keep its reason and count to preserve the audit trail.
9. The candidate has not demonstrated improved performance for the required correct task. Preserve the failure and compare the documented input and validation results, rather than tuning or repeating until a favorable outcome occurs.
10. The minimum describes a best recorded timing under a narrow method; a standardized suite covers its specified tasks. AI-service assessment needs matched request shapes, output quality and completed end-to-end latencies/goodput with errors, for example. Hardware and operating conditions must also be stated.

### 13.4 Suggested mastery gate and remediation

This lesson-level self-check is a proposed learning aid, not an additional original module rule. Award one point per fully correct mastery answer, including reasoning, units and limitations. Aim for at least 8/10 on your first closed-book attempt, then correct and independently explain every missed answer. The guided activities and the 18 independent practice tasks must also be completed with corrected calculations and defensible reasoning. Any fabricated evidence, unjustified data exclusion, correctness violation or unsafe action invalidates the affected attempt regardless of score. Do not mark mastery solely because you read the answers.

| Gap | Revisit |
|---|---|
| Undefined scope or unequal work | §§2–3 |
| Timing boundaries or resolution | §4 and Lesson 02 |
| Cold/warm confusion | §5 |
| Selective samples or ordering | §6 |
| Arithmetic or percentiles | §7 and Lessons 01, 10 |
| Confounders and reporting | §§8–10 |
| Practical evidence and integrity | §§11–12 and the module safety contract |

After remediation, recompute with changed numbers and explain why the answer is meaningful. Record mistakes and corrections in your private learning notes. If optional device evidence is unavailable, leave it UNKNOWN; the paper route can still fulfill the lesson's intended assessment objectives.

### 13.5 Formula and interpretation revision sheet

| Concept | Calculation or rule | Conditions / interpretation |
|---|---|---|
| Elapsed interval | end − start | Same elapsed clock; completed-work boundary as defined |
| Milliseconds | seconds × 1,000 | Preserve units |
| Mean | sum of valid durations ÷ count | Nonempty valid sample; same metric population |
| Median (odd count) | Middle sorted value | Sort a copy, retain raw order |
| Median (even count) | Mean of two central sorted values | Not always identical to nearest-rank p50 |
| Range | maximum − minimum | Descriptive spread, not a universal bound |
| Nearest-rank percentile | sorted value at rank ceil(p×n) | p is a fraction in (0,1]; specify estimator and n |
| Absolute time saved | reference time − candidate time | Matched work, state, summary and boundary |
| Speedup | reference time ÷ candidate time | Positive valid times; dimensionless ratio |
| Percentage time reduction | (reference − candidate) ÷ reference × 100% | Negative value indicates longer time |
| Goodput | correct completed work ÷ elapsed window | Consistent workload and population |
| Completion-based error fraction | failed completions ÷ total completions × 100% | Not necessarily fraction of arrivals |
| Allocated worker-time | workers × allocated elapsed time | Constant worker count, all allocated for interval |
| Illustrative resource cost | allocated worker-time × assumed rate | No unmodeled fees assumed; not a price quote |

### 13.6 Continuity to the next lesson

The key conclusion is that reliable benchmarking requires a defined question, equivalent work, correctness, explicit timing boundaries, a declared preparation state, retained repetitions and appropriately limited interpretation. A faster number is not automatically an engineering improvement. The next theoretical lesson, `12-logs-symptoms-hypotheses-and-minimal-reproduction.md`, builds on this discipline to use logs, metrics and controlled contrasts to investigate unexpected behavior. Do not begin that lesson until you can explain why a benchmark comparison is valid or invalid and what evidence is still missing.
