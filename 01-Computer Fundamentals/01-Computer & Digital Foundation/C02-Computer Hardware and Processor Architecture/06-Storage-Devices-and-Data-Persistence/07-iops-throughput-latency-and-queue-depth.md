# 07 — IOPS, Throughput, Latency and Queue Depth

**Module:** `06-Storage-Devices-and-Data-Persistence/`  
**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C02-Computer Hardware and Processor Architecture/`  
**Version:** 1.0 · foundational instructional baseline  
**Depth:** Core — completion counts, transferred bytes, time, response latency, elementary queue reasoning and sample percentiles. Awareness — Little's Law and saturation; no formal queueing-theory derivation.  
**Previous:** [06 — Sequential versus random I/O](06-sequential-versus-random-io.md)  
**Next:** [08 — Partitions, volumes and formatting concepts](08-partitions-volumes-and-formatting-concepts.md)

## 1. Introduction, purpose and learning outcomes

Suppose a program needs to read a large training dataset. It may read many small chunks, or fewer large chunks. Both approaches might deliver the same number of bytes, but the number of requests, time spent waiting and amount of work outstanding can differ. A system that completes many requests per second is not necessarily the system that transfers the most bytes per second. A system that moves a great deal of data per second can still make a single interactive request wait a long time. We need separate metrics to describe these different properties.

Input/output operations per second (IOPS) describes the rate of completed I/O operations. Byte throughput describes how much data crosses a specified measurement boundary per unit time. Latency describes the time taken by an individual request. Queue depth describes the number of outstanding requests at a specified boundary. These four metrics are related, but they answer different engineering questions. An engineering report must identify the work, the observation interval, the system layer and the assumptions before interpreting any number.

For instance, a model-serving system may need a small metadata lookup before it can respond. A long storage wait may delay that request even when overall byte throughput is modest. A batch dataset ingestion job may instead benefit from reading many bytes continuously. An AI infrastructure engineer needs to recognize whether storage is a bottleneck at all before increasing concurrency, changing a device or recommending another interface. CPU parsing, decompression, network transfers and GPU computation can also limit the job.

After this lesson, independently:

- Define IOPS, byte throughput, request size, elapsed response time, service time and outstanding queue occupancy with units and boundaries.
- Compute completion rate and byte rate from counts, sizes and elapsed time for fixed and mixed request sizes; verify by another calculation.
- Explain why submissions, completions, successful full-payload transfers and physical commands are distinct observations.
- Calculate elapsed response time per request, an operation-weighted mean and nearest-rank sample percentiles; explain why a mean can hide tails.
- Distinguish configured maximum QD, instantaneous outstanding work and time-average occupancy; include queued and in-service requests when the boundary includes both.
- Apply Little's Law to a stipulated stable, consistent workload, convert time units correctly and reject unjustified combinations of metrics.
- Interpret concurrency, saturation, caches and workload-specific bottlenecks without treating the formula as a performance tuning prescription.
- Complete three fresh metric cases and a queue-inference justification independently at competency score 2, as required by the roadmap.

The aim is reasoning from evidence, not achieving a high benchmark number. No physical storage experiment is required here.

## 2. Prerequisites, notation and evidence

Recall Module 02 for bytes, decimal and binary prefixes, integer arithmetic and averages; Module 05 for latency, bandwidth and memory caches; Topic 01 for modeled seek/rotation/transfer; Topic 02 for NAND delays and controller behavior; Topic 03 for coded interface ceilings; Topic 04 for LBA and request sizes; Topic 05 for FTL and garbage collection; Topic 06 for contiguous, scattered and hot access patterns. A 4 KiB request is not automatically one physical media operation. A cache hit may avoid a device command entirely.

Before reading the solutions, answer these short prerequisites:

1. How many bytes are in 4 KiB? How many bytes in 1 MB and 1 MiB?
2. Convert 2 ms to seconds and 500 µs to milliseconds.
3. Four equal 8 KiB requests are issued. How many bytes are requested in total?
4. If all data are in RAM, does each file read necessarily imply a disk read?
5. If a SATA coded link supports 600 MB/s, must every device on it attain 600 MB/s?

Check: 4096 B; 1,000,000 B; 1,048,576 B. 2 ms = 0.002 s; 500 µs = 0.5 ms. Four requests ×8192 B =32,768 B. No for both conceptual questions: a cache can satisfy the first, and media, protocol, workload and other constraints can limit the second. Record corrections before advancing; do not simply memorize the key.

| Symbol | Meaning | Units or domain |
|---|---|---|
| `N` | Number of counted completions in the stated interval | operations, nonnegative integer |
| `T` | Duration of observation | seconds, positive |
| `D` | Completed payload bytes counted at the boundary | B |
| `s` | Common full request size, when fixed | B per operation |
| `s_j` | Actual counted bytes for completed operation j | B per operation |
| `R` | Completion rate, often called IOPS | operations/s |
| `B_rate` | Byte throughput | B/s |
| `a_j`, `c_j` | Submission and completion timestamps at the same boundary | s or ms, consistent clock |
| `w_j` | Response time of request j, `c_j - a_j` | seconds or milliseconds, explicitly labeled |
| `W` | Arithmetic mean response time | seconds for Little's Law |
| `q(t)` | Instantaneous outstanding count | requests |
| `Q` | Time-average outstanding count at the chosen boundary | requests, may be fractional |
| `p` | Desired percentile as a fraction | 0 < p ≤ 1 |
| `k` | One-based nearest-rank position | integer |

`b` is a bit, `B` is a byte. 1 B = 8 bits. Decimal kB/MB/GB use powers of 1000; binary KiB/MiB/GiB use powers of 1024. 1 second =1000 ms =1,000,000 µs. Divide a value in milliseconds by 1000 to obtain seconds; divide a value in microseconds by 1,000,000. Do not round intermediate results unnecessarily. The exact numeric value of a B/s rate is divided by 1,000,000 for MB/s and by 1,048,576 for MiB/s.

Evidence classification throughout this module:

| Code | Meaning | Example |
|---|---|---|
| M | Manufacturer-reported specification | A vendor's capacity-specific read IOPS figure and conditions |
| S | Synthetic input or teaching fixture | 20,000 complete reads in 2 s, stipulated for arithmetic |
| D | Derived expected result | 10,000 IOPS calculated from that fixture |
| O | Actual permitted observation | An honestly recorded result at an explicitly named boundary |
| U | Unavailable or unverified | Unknown physical queue depth from a file-level observation |

All numerical scenarios in this lesson are S inputs and D answers, unless explicitly identified otherwise. No O values have been collected. A mathematical check does not make S data into measurements. Read the [module orientation](README.md) and [laboratory safety guide](Labs/README.md). Use pencil/paper or a calculator. Do not execute benchmarks, change caches, alter device settings or access raw devices. The optional bounded observation belongs to the later laboratory; it is not necessary to learn this topic.

## 3. Measurement boundaries and the life of a request

A measurement boundary is a precise place at which a request enters and leaves a system being studied. A request may pass through several layers. The application submits a file read. An OS cache may satisfy it. If not, the filesystem may translate it into one or more block requests. A driver and controller may schedule or merge commands. The controller transfers data and returns completion status. The application later sees a return from its read call. These events need not be one-to-one.

```text
Application workload: submit file read ----------------------> return to caller
                     |                                        ^
                     v                                        |
               OS / filesystem / page cache ------ hit -------+
                     | miss or other needed work
                     v
               Block-device requests -> driver / interface -> device controller
                                                             |       ^
                                                             v       |
                                                         HDD or NAND media
```

A logical application operation may split into multiple device requests, or adjacent application operations may merge into fewer device commands. Background filesystem work, metadata I/O, prefetch, flushes and internal flash relocation can contribute to other counts. A device counter does not necessarily include application processing, remote network waits or every internal media operation. You cannot use an application count and a device latency in the same formula unless you establish that they describe the same population and boundary.

A request can be submitted, queued, dispatched, serviced and completed. A completion can signal success, short transfer, cancellation or error depending on the API. In the introductory calculations assume successful complete transfers unless stated otherwise. In a real record define exactly what is counted. If counting all terminal completions, separately label successful and failed counts. If computing successful byte throughput, count actual successful payload bytes, not intended bytes. Do not silently replace short reads with full requested sizes.

| Layer or quantity | What might be counted | What cannot automatically be inferred |
|---|---|---|
| Application file-read calls | Completed calls, returned bytes, caller elapsed time | Physical device commands or NAND page reads |
| Block-device interface | Completed logical block requests and bytes | Exact physical head movement or flash programs |
| Device controller | Commands at the documented controller boundary | End-to-end application response time |
| Media internals | Implementation-specific physical work, if exposed | File semantics or application workload without mapping evidence |
| Full application job | End-to-end completed tasks and elapsed time | Time attributable to storage alone |

For every metric ask: Which entity? Which operations? Which time interval? Which units? Which success definition? Which evidence label? The answer is a number plus its context, not merely a number.

## 4. IOPS and byte throughput

### 4.1 Completion rate

A rate is a quantity divided by a duration. If 600 complete I/Os occur in 3 seconds, the mean completion rate over that interval is `600/3 = 200 operations/s`. This is the rate for the whole interval, not necessarily the rate in every individual second. A burst of 600 operations in the first second followed by two idle seconds has the same interval average, even though its instantaneous behavior differs.

Formula: `R = N/T`. The units cancel as operations divided by seconds. `T` must be positive. `N=0` with a positive interval produces zero IOPS. A zero-duration interval is invalid; do not divide by zero. A completed-operation rate is not the submission rate when a backlog is growing or shrinking.

Example: 1200 read requests are submitted over a 2 s interval but only 900 successful reads complete within it. With this defined success-only population, completed IOPS = `900/2 = 450`; submission rate = `1200/2 = 600 requests/s`. If there were no initial outstanding requests, cancellations or other departures, 300 remain outstanding at the end. This does not mean average Q=300. It is an endpoint count, not a time average.

### 4.2 Fixed-size byte throughput

For equal-size successful completions, `D=N×s`. Byte throughput is `B_rate=D/T`. Substituting `D` gives `B_rate=(N/T)×s=R×s`. The dimensions are `(operations/s)×(B/operation)=B/s`. The formula counts bytes, not bits. A label such as “4k” in a specification must not be converted to 4096 B without confirming the source convention. In our exercises `4 KiB` explicitly means 4096 B.

Example: 500 complete 8 KiB reads in 2 s.

1. `s=8×1024=8192 B`.
2. `D=500×8192=4,096,000 B`.
3. `R=500/2=250 ops/s`.
4. `B_rate=4,096,000/2=2,048,000 B/s`.
5. Decimal: `2,048,000/1,000,000=2.048 MB/s`.
6. Binary: `2,048,000/1,048,576=1.953125 MiB/s`.
7. Independent cross-check: `250×8192=2,048,000 B/s`.

| Same request rate | Request size | Byte throughput |
|---|---:|---:|
| 1000 ops/s | 4 KiB | 4,096,000 B/s = 3.90625 MiB/s |
| 1000 ops/s | 16 KiB | 16,384,000 B/s = 15.625 MiB/s |
| 1000 ops/s | 64 KiB | 65,536,000 B/s = 62.5 MiB/s |

The table stipulates an identical rate in each synthetic case. Changing request size in a real system may change the achieved rate, service time and concurrency. It is not a claim that enlarging requests automatically increases throughput by the same factor.

### 4.3 Mixed-size byte throughput

Different completions can carry different byte counts. Sum each actual successful payload: `D=s_1+s_2+...+s_N`. For repeated sizes, multiply each size by its count and add groups. The mean size is `D/N` for `N>0`. Then `R×(D/N)=(N/T)×(D/N)=D/T`. Weight each size by how many operations carried it; do not simply average the distinct request-size categories.

A small example: 3 requests of 4 KiB and 1 request of 16 KiB complete in 0.02 s. Total `D=3×4096+1×16384=28,672 B`. Mean size `28,672/4=7168 B=7 KiB`; the unweighted average of 4 and 16 is 10 KiB, which would be wrong. `R=4/0.02=200 ops/s`. `B_rate=28,672/0.02=1,433,600 B/s=1.4336 MB/s=1.3671875 MiB/s`. Cross-check `200×7168=1,433,600 B/s`.

Reads and writes may be reported separately. If they are disjoint completion populations measured at the same boundary and interval, add their counts and byte totals to obtain a combined rate. Keep read and write rates separate for workload analysis because they may encounter different bottlenecks. Do not add rates from overlapping layers or from incompatible time intervals.

### 4.4 Averaging rates across intervals

Suppose one interval lasts 1 s and contains 200 completions, and the next lasts 3 s and contains 300 completions. Interval rates are 200 and 100 IOPS. The combined rate is `(200+300)/(1+3)=125 IOPS`, not `(200+100)/2=150 IOPS`. Averaging rates requires duration weighting if intervals have different lengths. Mean latency uses request-count weighting instead. A combined byte rate is obtained from total bytes divided by total time, not by averaging unrelated throughput maxima.

## 5. Latency, service and waiting

### 5.1 A single request

Latency is elapsed time from the defined submission to the corresponding completion. If a request is submitted at 10 ms and completes at 17 ms on the same clock, its response time is 7 ms. Within a simplified request model, it waits for a resource, is processed, and finishes. If the queue wait is 3 ms and processing is 4 ms, the response is 7 ms. At an application boundary the response may also include software overhead; real processing can overlap, so do not sum overlapping categories twice.

The original roadmap diagram:

```text
request submitted -> queue wait -> device/system processing -> complete
       |<------------------- response time ------------------->|
mean in-flight requests Q: includes requests waiting or in service
```

An HDD service-time estimate from Topic 01 comprises seek, rotational delay and transfer under stated assumptions. An SSD has no mechanical positioning but may wait for controller resources, flash operations and internal maintenance. Both can show queueing delay. An application read call can also return rapidly from RAM. Service time is the time the designated resource takes to serve work, while response time is the elapsed request lifetime at the chosen boundary. The distinction depends on instrumentation and the system model. Never claim every measured latency is pure media time.

### 5.2 Mean response time

For a set of `N>0` complete request lifetimes, `W=(w_1+w_2+...+w_N)/N`. If the times are in ms, the mean is in ms. If three complete requests take 2, 4 and 9 ms, the mean is `(2+4+9)/3=5 ms`. The maximum is 9 ms; the mean is not a guaranteed per-request time. When N is zero, mean latency is unavailable (U), not zero ms.

When combining groups with known means, weight by request count. Suppose 900 reads have mean 1 ms and 100 writes have mean 9 ms, all at the same boundary. Combined mean = `(900×1+100×9)/1000=1.8 ms`, not `(1+9)/2=5 ms`. The combined mean does not expose the write group or tail behavior. Record each distribution if it matters.

If requests overlap, the sum of response times can exceed wall-clock interval duration. That is expected: two requests submitted simultaneously and completed after 4 ms contribute a total of 8 request-ms while the clock advances 4 ms. You cannot infer mean latency from `T/N` unless you explicitly have the strictly serial, no-idle, complete-lifetime case described below. Conversely, a high completion rate and a high mean latency can coexist when many requests are outstanding.

### 5.3 Tail latency and sample percentiles

The mean describes the arithmetic center of a population of observed response times. It is sensitive to unusually large values. A percentile describes an ordered location in a distribution. A high percentile such as p95 or p99 helps describe slower requests, but it is still an estimate from the sampled workload, not a guarantee about future behavior.

For this lesson, use the **nearest-rank** sample estimator. Given N latency samples (N > 0), each nonnegative, sort from smallest to largest, choose percentile fraction `p` with `0<p≤1`, compute `k=ceil(p×N)`, and select the value at one-based rank k. `ceil` means round upward to the smallest integer not less than the argument. At least the desired fraction of the sample is at or below that selected value. Ties can make more than the desired fraction fall at or below it. Some statistical tools instead interpolate between sorted values. State the method explicitly; do not confuse the usual even-sample median (average of the two central values) with nearest-rank p50 when they differ. Do not average p99s from unrelated groups to estimate a combined p99; use the combined appropriately scoped observations or a compatible aggregate distribution.

Original roadmap tail example (S), already sorted: `[1,1,1,1,2,2,2,3,3,100]` ms.

| Statistic | Calculation | Derived value (D) |
|---|---|---:|
| Count | 10 | 10 requests |
| Sum | `4×1+3×2+2×3+100` | 116 ms |
| Mean | `116/10` | 11.6 ms |
| Nearest-rank p50 | `ceil(0.50×10)=5` | 2 ms |
| Nearest-rank p90 | `ceil(0.90×10)=9` | 3 ms |
| Nearest-rank p95 | `ceil(0.95×10)=10` | 100 ms |
| Nearest-rank p99 | `ceil(0.99×10)=10` | 100 ms |
| Maximum | Rank 10 | 100 ms |

```text
Observed latency value (ms)    Count (synthetic sample)
  1                             ####
  2                             ###
  3                             ##
100                             #
```

Nine of ten requests take at most 3 ms, but one takes 100 ms. A mean of 11.6 ms hides this distinction. p90 is 3 ms and p99 equals the sample maximum under the chosen estimator. With only ten values, one observation is 10% of the sample, so there is no reliable estimate of the true slowest one percent of a larger workload. Do not report a credible p99 from four requests or infer an SLA (service-level agreement) from this example. Sample size, observation duration, workload representativeness, errors, timeouts and measurement method all matter. Avoid discarding slow requests simply because they are inconvenient; record why any observation was excluded.

Compare a different S sample of ten requests, each 11.6 ms. It has the same mean (11.6 ms) but nearest-rank p90 and p99 both 11.6 ms. The first sample has a slower high tail and more fast responses. Neither sample alone describes a production service; they demonstrate why the mean is insufficient.

## 6. Queue depth and Little's Law

### 6.1 Outstanding work versus configured limits

Queue depth (QD) commonly describes outstanding I/O at a chosen boundary. In this lesson the outstanding population includes requests waiting and requests in service. Other tools may report waiting-only queue size or a configured per-worker submission limit, so check the definition before comparing. A request leaves the outstanding population when it reaches the specified terminal completion boundary. It is not counted again after completion unless a new request is submitted. The same I/O can be outstanding at multiple nested layers; do not add their counts as though they were independent.

Instantaneous depth `q(t)` is a count at a particular moment. Maximum configured QD might be 8, but q(t) can vary between zero and eight if the application cannot keep the window full. With multiple workers, a per-worker maximum does not automatically describe the total device queue depth. `Q` denotes the time-average actual outstanding count, not the configured maximum, not necessarily the maximum observed count, and not the number completed in an interval. A fractional mean such as 1.024 is normal: no instant has a fractional request, but the average across instants can.

A conceptual request system:

```text
                 outstanding at this boundary
            +---------------------------------------+
 submissions -> [waiting: r3, r4] -> [in service: r1, r2] -> completions
            +---------------------------------------+
                 instantaneous q = 2 + 2 = 4
```

The depicted two service slots are illustrative; no device parallelism is assumed from an interface or SSD specification alone.

### 6.2 Little's Law at the required introductory depth

Under stable observation, consistent arrival/completion definitions, representative interval and finite long-run means, average outstanding work equals the rate through that system multiplied by mean time spent in it: `Q=R×W`, with W in seconds. Stable means work does not accumulate without bound and the long-run arrival and departure rates agree for the defined population. If using a completion-only rate, include the same population in the residence-time mean; account for errors/cancellations if they change the population. The formula does not require all requests to be the same size or the device to have one service slot. It is an accounting relationship for the defined boundary, not a universal model of the time distribution or a guarantee of how hardware reacts when concurrency changes.

Dimensions: `(requests/s)×(s/request)=requests`. Here the average elapsed time per request has units of seconds (seconds per request in dimensional bookkeeping). Convert milliseconds before multiplying. For example 2000 IOPS and 1.5 ms mean response in the same stable model give `2000×0.0015=3` mean outstanding requests. Multiplying 2000 by 1.5 directly gives 3000 with inconsistent units; the missing factor is 1000.

The rearrangements `W=Q/R` for `R>0`, and `R=Q/W` for `W>0`, are useful when the other measured or stipulated quantities are known for the same population. They do not tell you what happens if you raise configured QD. Both actual Q and mean W can change as a result. At zero rate, do not solve for W by division; a queue can have outstanding stalled work with no completions during a short interval.

For a strictly serial stream with immediate next submission, no idle interval and all request lifetimes included, the outstanding count stays at one except at instantaneous handovers. In this special case `R=1/W` with W in seconds. If W=0.8 ms, `R=1/0.0008=1250 ops/s`. A serial caller that waits between calls has mean Q below one across its full observation interval and can have a smaller rate even if response time is unchanged. A concurrent system can have `R>1/W` because requests overlap.

### 6.3 Paper timeline: exact occupancy and a window trap

A finite observation can be analyzed directly by counting the time each request spends inside the window. For an interval from start A to end B (duration T=B−A), count only the portion of each request lifetime that intersects the interval, and sum those portions. Divide by T to obtain time-average occupancy. Equivalently, split time at every submission or completion, multiply each segment duration by its outstanding count, then sum and divide. This is a counting intuition, not a formal queueing theory derivation.

Synthetic request lifetimes, all in ms:

| Request | Submission | Completion | Full response |
|---|---:|---:|---:|
| A | 0 | 4 | 4 ms |
| B | 1 | 5 | 4 ms |
| C | 4 | 8 | 4 ms |

```text
Clock (ms)   0   1   2   3   4   5   6   7   8
A            [---------------)
B                [---------------)
C                            [---------------)
q per ms     1   2   2   2   2   1   1   1
```

For the complete batch from 0 to 8 ms (include completion at 8 as the terminal boundary event), occupancy-time total is `1×1+2×4+1×3=12 request-ms`. Mean Q=`12/8=1.5`. Three requests complete over 0.008 s so R=375 IOPS. W=4 ms=0.004 s; `375×0.004=1.5`. This exact accounting works because all lifetimes are included, not because eight milliseconds establishes a stable long-run system.

Now choose window `(2,6]` ms, counting completions strictly after 2 up to and including 6. A overlaps for 2 ms, B for 3 ms, C for 2 ms: total 7 request-ms, Q=7/4=1.75. Two completions (A and B) occur during the window, R=500 ops/s; their full mean response is 4 ms. Naively using `R×W=500×0.004=2` disagrees with actual mean occupancy 1.75. Why? A and B entered before the window, C leaves after it. Full response times from just the completed subset do not equal the sum of all clipped residence times. Use the direct occupancy trace or explicitly stipulate an appropriate stable long-run model. A count of unfinished work at the end is also not Q.

### 6.4 Concurrency, saturation and engineering trade-offs

Concurrency enables multiple outstanding requests. It can keep different device resources busy and hide waiting, especially on hardware with parallel service resources. It can also cause requests to compete for controller capacity, interface bandwidth or memory. Saturation is the condition where an additional offered load produces little extra completed work because some resource is near its limit; queueing and tail response may grow. A higher throughput with higher latency is possible, and a lower observed rate may reflect low offered work rather than hardware incapability.

This synthetic stable workload illustrates a possible curve, not a device prediction. Each row stipulates a rate and mean response at the same boundary for 4 KiB reads. Configured limits are chosen so the modeled mean occupancy is feasible.

| Configured maximum outstanding | Completed IOPS (S) | Mean response ms (S) | Mean Q (D) | Byte throughput MiB/s (D) |
|---:|---:|---:|---:|---:|
| 1 | 1000 | 1 | 1 | 3.90625 |
| 4 | 3000 | 1.2 | 3.6 | 11.71875 |
| 8 | 4000 | 1.8 | 7.2 | 15.625 |
| 16 | 4200 | 3.5 | 14.7 | 16.40625 |

Increasing the stipulated limit from 8 to 16 produces only 200 extra IOPS while response increases from 1.8 to 3.5 ms. This could motivate further investigation, not a prescription to choose QD 8 for every workload. An interactive service might prefer latency consistency; batch ingestion may tolerate extra outstanding work. A physical test would need separately authorized methodology; none is assigned here. Do not confuse interface capacity, device occupancy, application worker count, or storage utilization (busy-time fraction) with each other.

## 7. Original roadmap worked calculations

### 7.1 Fixed-size stable read model

The prescribed synthetic steady rate is 20,000 completed 4 KiB reads in 2 s. Assume full reads at one boundary, and for queue reasoning explicitly assume the stated long-run rate and representative mean response describe the same stable population.

1. `R=20,000/2=10,000 IOPS`.
2. `s=4×1024=4096 B`.
3. `D=20,000×4096=81,920,000 B`.
4. `D/T=81,920,000/2=40,960,000 B/s`.
5. Decimal `40.96 MB/s`; binary `40,960,000/1,048,576=39.0625 MiB/s`.
6. If mean response is `0.8 ms=0.0008 s`, `Q=10000×0.0008=8`.
7. Under a separate strictly serial QD1 no-idle model with the same assumed response, `1/0.0008=1250 IOPS`. This does not guarantee latency stays 0.8 ms when the workload's concurrency changes.

### 7.2 Higher IOPS does not necessarily mean more bytes

| Workload (S) | Rate | Request size | Derived throughput |
|---|---:|---:|---:|
| A | 400 IOPS | 1 MiB | 400 MiB/s |
| B | 100,000 IOPS | 4 KiB | 390.625 MiB/s |

A completes `400×1,048,576=419,430,400 B/s`. B completes `100,000×4096=409,600,000 B/s`. A has the higher byte throughput even though B has many more completions. The workload purpose determines which metric is more relevant. There is no mean response provided, so no justified Q comparison. These are distinct model scenarios, not equivalent device tests.

### 7.3 Original mixed-size model

1000 ×4096 B and 200 ×65536 B complete in 4 s. `N=1200`, `R=300 IOPS`. `D=4,096,000+13,107,200=17,203,200 B`. Divide by 4 to obtain `4,300,800 B/s=4.3008 MB/s` (about 4.1015625 MiB/s). Mean request size = `17,203,200/1200=14,336 B=14 KiB`. Cross-check `300×14,336=4,300,800 B/s`. The simple average of the two size classes is 34 KiB, not 14 KiB; the smaller size occurs five times more often. Neither result by itself says how long a single read takes.

### 7.4 Fresh roadmap practice case

Try before reading: 800 complete reads of 8 KiB in 0.4 s. Calculate R, D, B/s, MB/s and MiB/s. Suppose the corresponding stable population has mean response 1.5 ms. Calculate Q and state why the finite count alone does not prove stability.

Check: `800/0.4=2000 IOPS`; `800×8192=6,553,600 B`; `6,553,600/0.4=16,384,000 B/s=16.384 MB/s=15.625 MiB/s`; `2000×0.0015=3`. The queue result uses the additional stable model assumption. A single finite record cannot establish long-run flow balance. Record your first attempt and corrections in [learning-notes.md](learning-notes.md).

## 8. Performance interpretation across the storage stack

A workload is not adequately described by IOPS alone. Specify read/write mix, request-size distribution, access pattern, concurrency, duration, cache regime, working-set size, system boundary and successful completion definition. For a comparison intended to isolate one factor, keep other relevant factors constant or report what changed. In practice, firmware, thermal behavior, garbage collection, CPU, filesystem, network and background activity may differ. A higher theoretical interface ceiling from Topic 03 is an upper bound under assumptions; it is not a achieved byte rate. A high advertised sequential read figure cannot predict small random write latency. A vendor's read IOPS and an unrelated mean latency statistic must not be multiplied to infer queue depth.

| Metric | Useful question | Common misuse |
|---|---|---|
| Completed IOPS | How many operations finish per second? | Ranking unlike request sizes or layers |
| Byte throughput | How much payload arrives per second? | Treating link speed as achieved workload throughput |
| Mean response | What is the average elapsed request lifetime? | Claiming all requests have this latency |
| p95/p99 | How slow is the sampled high-latency tail? | Reporting a robust population estimate from a tiny sample |
| Configured QD | How much outstanding work may the generator admit? | Treating it as measured mean occupancy |
| Actual mean Q | How much work is in flight on average? | Combining incompatible completion and timing populations |

### 8.1 Model engineering decisions, not benchmark conclusions

- Bulk dataset ingestion: sustained byte rate may be important. Estimate transfer time by payload divided by a justified sustained rate at the appropriate boundary, then account for preprocessing and other stages. If the disk is idle while CPU decoding is saturated, raising device QD may not help.
- Indexed lookup: small request completion rate and high-percentile response may matter more than headline sequential bandwidth. Cache hits change the I/O population and physical workload.
- Model checkpointing: write size, burst behavior, endurance and persistence matter. A fast acknowledgement does not prove durability. Topic 09 will cover durability; do not infer it from IOPS or latency.
- Serving model artifacts: a cold artifact load may read storage; a subsequent load might use page cache. A file read's throughput is not guaranteed physical media throughput.
- Network-backed datasets: network and remote storage may contribute queueing and latency; device-local counters exclude parts of the path. Record the boundary before attempting a bottleneck diagnosis.

### 8.2 Evidence capture and fair comparison

Use a record with the following fields: date or fixture ID, workload description, boundary, read/write mix, request sizes, count definition, duration, bytes, elapsed response sample count, latency estimator, configured limit, actual occupancy or U, caching/conditions, evidence type, and limitations. Do not fill unavailable metrics by guessing. If two workloads have different conditions, write a conditional comparison rather than a causal ranking.

The later optional observation uses 16 MiB of disposable file data, 4096 reads of 4 KiB per complete traversal, three forward and three permuted traversals at most, and a cooperative 20-second budget. It measures traversal elapsed time separately from mean read-call time. Traversal includes seeks/checks/loop overhead; read-call timing does not. Therefore `traversal completed ops/s × mean read-call seconds` is NOT an estimate of device queue depth. At most, if the scope is established, it describes the fraction of that traversal spent inside timed read calls in this serial script, up to rounding; it does not describe OS or device queue occupancy. Recently created data may be served from RAM. Do not execute the script here, manipulate caches or run repeated observations for favorable results. Track P fully satisfies learning. See [Labs/README.md](Labs/README.md) for the exact safety contract and upcoming procedure. This distinction is critical for later project acceptance.

## 9. Guided paper-based practice

Use paper or a calculator only. Label inputs S and calculated results D. Make a prediction before calculating, show units, and use a second arithmetic route. The following previews use supplied cases G and J; they do not replace the later lab or project report. Their answers are educational and should not be copied into future independent evidence.

### 9.1 Guided case G — serial no-idle reading

Given 1024 complete 4096 B reads in 2 s, assume strictly serial, no idle and complete lifetimes for the response-time inference. Predict the effect of doubling request size if the count and interval are held fixed as hypothetical inputs. Compute the original count rate, bytes, throughput and mean response.

`D=1024×4096=4,194,304 B`. `R=1024/2=512 ops/s`. `B_rate=4,194,304/2=2,097,152 B/s=2.097152 MB/s=2 MiB/s`. The inferred serial response is `2/1024=0.001953125 s=1.953125 ms`. `512×0.001953125=1`, consistent with the complete serial model. If the same N and T were stipulated with 8192 B full requests, byte rate would double to 4 MiB/s; this is not a claim that actual device rate remains constant with size. Without the no-idle and complete-lifetime assumptions, the mean response cannot be inferred just from N and T.

### 9.2 Case J — compare scan and lookup without overclaiming

| Synthetic workload | Completions | Request size | Time |
|---|---:|---:|---:|
| Scan | 512 | 64 KiB | 0.8 s |
| Lookup | 4096 | 4 KiB | 2 s |

Compute both. Scan: `512/0.8=640 IOPS`, bytes `512×65536=33,554,432`, byte rate `41,943,040 B/s=40 MiB/s`. Lookup: `4096/2=2048 IOPS`, bytes `16,777,216`, rate `8,388,608 B/s=8 MiB/s`. Lookup has a greater completed request rate but the scan has higher byte throughput. No response-time data were supplied. We cannot say which has smaller per-request device latency or higher Q. If a separate stable scenario stipulates 4000 IOPS and 2 ms mean response, Q=8 for that scenario only. Do not attach it to either J row.

### 9.3 Evidence worksheet

| Field | Your entry |
|---|---|
| Scenario / date | |
| Boundary and operation definition | |
| Request size(s), read/write mix and cache assumptions | |
| Original predictions | |
| Completion count and interval | |
| Actual counted payload in model | |
| Rate by counts/time | |
| Byte throughput by bytes/time | |
| Independent check using rate × mean size | |
| Latency source, sample count and estimator | |
| Queue inference valid? Why? | |
| Evidence type and limitations | |
| Correction and fresh retry | |

Never enter a supplied fixture as O. If no actual hardware observation is performed, mark O unavailable/not attempted. That is expected in this lesson.

## 10. Independent practice — attempt before consulting the key

Write each original solution in your journal. Show count, byte and time units before simplifying. The inputs are synthetic. No real device action is required.

| ID | Task |
|---|---|
| P01 | 750 complete 4 KiB reads in 1.5 s. Find total bytes, IOPS, B/s, MB/s and MiB/s. |
| P02 | 300 × 32 KiB plus 100 × 8 KiB in 2 s. Find weighted mean size and both completion and byte rates. |
| P03 | Compare 1600 IOPS × 64 KiB with 20,000 IOPS × 4 KiB. Which has greater byte rate? Is latency known? |
| P04 | 240 completions in 2 s, then 480 in 6 s. Find combined rate and explain why the simple mean of interval rates is wrong. |
| P05 | Four response times: 1, 3, 4, 12 ms. Compute mean, nearest-rank p50 and p95. State why p95 is not a reliable production estimate. |
| P06 | 180 reads have mean 2 ms; 20 writes have mean 12 ms at the same boundary. Compute overall mean. |
| P07 | Stable same-boundary system completes 6000 IOPS with mean response 1.25 ms. Compute mean Q, and explain why it is not necessarily the configured maximum. |
| P08 | A strictly serial no-idle system has mean response 4 ms. Compare its rate with a serial system adding a 1 ms idle gap after each request under otherwise identical stipulated times. |
| P09 | Requests X=[0,3) ms, Y=[2,6) ms and Z=[4,7) ms. Find exact mean occupancy over 0–7 ms, count all three terminal completions, and verify using complete response lifetimes. |
| P10 | During 2 s, 1000 reads of 4 KiB were submitted; 800 finished successfully and 200 are outstanding at end. Compute successful IOPS and byte rate. Can mean Q or response be inferred from this alone? |
| P11 | An optional file traversal reports 4096 complete reads of 4 KiB in 0.05 s and mean read-call time 5 µs. Calculate file-level rates. Can the product of the two reported metrics establish physical device Q? |
| P12 | Learning journal variant: 1500 completed 8 KiB reads in 3 s; mean response 4 ms in a stipulated consistent stable model. Find IOPS, B/s, MB/s, MiB/s and Q. Explain what would invalidate the Q inference. |

### 10.1 Worked solutions — open only after attempting

**P01.** `D=750×4096=3,072,000 B`; `R=750/1.5=500`; byte rate `3,072,000/1.5=2,048,000 B/s=2.048 MB/s=1.953125 MiB/s`. Check `500×4096`.

**P02.** `D=300×32768+100×8192=10,649,600 B`; count 400, mean size `26,624 B=26 KiB`. `R=200 IOPS`, byte rate `5,324,800 B/s=5.3248 MB/s=5.078125 MiB/s`. Verify `200×26624`. Equal weighting of size classes would give 20 KiB, incorrectly ignoring three times as many large requests.

**P03.** First `1600×65536=104,857,600 B/s=100 MiB/s`; second `20,000×4096=81,920,000 B/s=78.125 MiB/s`. First has higher byte rate. Neither response time nor actual occupancy is supplied; cannot rank latency.

**P04.** Interval rates 120 and 80 IOPS. Combined `(240+480)/(2+6)=720/8=90 IOPS`. Unweighted mean 100 is wrong because durations differ.

**P05.** Mean `20/4=5 ms`. Nearest-rank p50 `ceil(0.5×4)=2`, value 3 ms; ordinary even-sample median `(3+4)/2=3.5 ms`. p95 rank 4 =12 ms. The sample has only four requests; each represents one quarter of the sample, so the tail estimator is just the maximum and cannot support a robust production claim.

**P06.** `(180×2+20×12)/200=(360+240)/200=3 ms`. A simple average 7 ms is not valid. A combined mean hides the slower write population.

**P07.** `W=1.25/1000=0.00125 s`. `Q=6000×0.00125=7.5`. Fractional occupancy is an average; actual instantaneous counts are integral. Configured maximum is a separate quantity.

**P08.** No idle: `1/0.004=250 IOPS`. With 1 ms idle gap per cycle: `1/0.005=200 IOPS`. The stipulated mean response remains 4 ms; mean occupancy over complete cycles falls to `200×0.004=0.8`. Serial does not always mean Q exactly 1.

**P09.** Sum lifetimes `3+4+3=10 request-ms`; `Q=10/7≈1.428571`. Independently, q by successive 1 ms intervals is `[1,1,2,1,2,2,1]` and sums to 10. R=`3/0.007≈428.571 IOPS`; W=`(10/3) ms`; exact product is `10/7`. Complete batch accounting is not proof of stable long-run behavior.

**P10.** R=`800/2=400 IOPS`; completed bytes `800×4096=3,276,800 B`; rate `1,638,400 B/s=1.6384 MB/s=1.5625 MiB/s`. Do not use 1000 submitted reads for successful throughput. End depth 200 is not time-average Q; no mean response supplied.

**P11.** Count rate `4096/0.05=81,920 file read calls/s`; bytes `4096×4096=16,777,216 B`; throughput `335,544,320 B/s=335.54432 MB/s=320 MiB/s`. Numerically `81,920×0.000005=0.4096`. That is not a physical device Q estimate. The two numbers describe different timing scopes; at most the product describes the timed-read-call share of traversal duration under the serial model. No device command count or residence time supplied; cache may serve the data. S and D only; no actual run took place here.

**P12.** `D=1500×8192=12,288,000 B`; `R=500 IOPS`; `B_rate=4,096,000 B/s=4.096 MB/s=3.90625 MiB/s`; `Q=500×0.004=2`. A device latency instead of application response, different read/write population, unstable backlog or unmatched windows would invalidate a simple inference. The stability is stipulated, not proven from the three-second count.

## 11. Common mistakes, diagnosis and remediation

| Symptom or misconception | Diagnosis | Corrective action |
|---|---|---|
| Rate is off by a factor of 1000 | ms treated as seconds or decimal prefix error | Write dimensions and convert T/W before calculation |
| IOPS matches but throughput does not | Different request-size weighting or byte-count basis | Sum successful payload first, then divide by T |
| Rate counts requests not yet finished | Submission/completion confusion | Define terminal completion and track backlog separately |
| Mean latency equals T/N despite overlap | Serial no-idle assumption missing | Use paired timestamps; if unavailable label U |
| p99 equals an outlier from four requests | Tiny sample and high-rank estimator | Report count, estimator and limitations; no strong tail claim |
| Q reported as maximum configured QD | Configuration confused with observation | Use actual time-average depth or justified stable Q model |
| Q computed from vendor max IOPS and unrelated latency | Incompatible populations and regimes | Reject inference; document needed matched metrics |
| File reads called NAND operations | Measurement boundary error | Draw application/cache/device layers; keep rates separate |
| Higher QD claimed to always improve performance | Little's Law treated as causal prediction | Recognize changing W, saturation and resource constraints |
| Fast write acknowledgement called durable | Latency confused with persistence | Defer durability to Topic 09; no durability experiment |

A correction should identify the cause rather than merely replace the number. Keep the original dated attempt, write the corrected method and solve another problem with new inputs. Do not rerun physical I/O to fix arithmetic. In an actual approved lab, an error or warning means stop, preserve an honest record and use paper fallback; do not escalate privileges or manipulate the system. If unsure what a metric means, retain U rather than assuming zero.

## 12. Independent mastery gate

The roadmap requires three independently correct metric cases and identification of whether a queue-depth inference is justified. These are separate from the guided examples and P exercises. Attempt them without the key, show intermediate calculations, label S/D and state the measurement boundary. Allow a calculator only after deriving formulas. No hardware is necessary.

### Task M1 — fixed-size rate

A synthetic application workload completes 2500 reads of 8 KiB over 5 s. Calculate IOPS, total bytes, B/s, decimal MB/s and binary MiB/s. Cross-check by `R×s`. Explain why neither the rate nor bytes imply physical device IOPS.

### Task M2 — mixed-size rate

At the same boundary, 600 full 4 KiB reads and 300 full 32 KiB reads complete over 3 s. Find count, total payload, weighted mean size, IOPS and throughput in both MB/s and MiB/s. Compare your weighted mean with the simple mean of the two size classes and explain the difference.

### Task M3 — latency and stable occupancy

In a separate stipulated stable population, 3200 complete reads/s have mean elapsed response 2.5 ms. Each read is 16 KiB. Compute throughput and Q. Then analyze the independent tiny sample `[2,2,3,3,4,4,6,8,20,48]` ms: calculate its mean, nearest-rank p90 and p99. Explain why the sample is not evidence that the stipulated stable population has this response distribution or a reliable p99.

### Task M4 — boundary and inference defense

For each situation decide whether Q can be inferred, and explain the necessary assumptions:

- A: a same-boundary stable workload has mean W=1 ms and R=3000 successful operations/s for a matched population.
- B: a vendor publishes maximum read IOPS in a test and a separate mean latency figure from a write workload.
- C: a script provides complete traversal rate including seek/check overhead and a mean read-call duration but not device command lifetimes.
- D: a short interval has many new submissions and few completions, with outstanding requests at both boundaries. No direct occupancy trace exists.
- E: a configured maximum of 32 is reported, but no actual depth or matched timing/rate data exist.

### 12.1 Mastery reference check — after independent attempt

M1: `R=500`, `D=20,480,000 B`, rate `4,096,000 B/s=4.096 MB/s=3.90625 MiB/s`. File/application operations may hit caches or map to different device operations.

M2: `N=900`, `D=600×4096+300×32768=12,288,000 B`, mean `12,288,000/900=13,653⅓ B` (13⅓ KiB), `R=300`, byte rate `4,096,000 B/s=4.096 MB/s=3.90625 MiB/s`. The unweighted size-class mean is 18 KiB; there are twice as many small operations. Verify using the exact mean before rounding.

M3: `B_rate=3200×16384=52,428,800 B/s=52.4288 MB/s=50 MiB/s`; `Q=3200×0.0025=8`. Independent sample sum `100 ms`, mean 10 ms; p90 rank 9 =20 ms; p99 rank 10 =48 ms. The tiny sample is unrelated to the stable population; tail reliability and population scope are not established.

M4: A justified under the stated assumptions, Q=3. B not justified (different measurement populations). C no device Q inference; file-level measurement scope is not the device. D no simple matched stable inference; actual occupancy requires residence trace or other valid measurement. E configured cap is not observed occupancy. In all rejected cases, record U for the unsupported metric rather than inventing a result.

### 12.2 Competency rubric and record

Score independently: 0 = incorrect/not demonstrated; 1 = partially correct or guided; 2 = independently correct with explanation and evidence. Pending = not attempted. The roadmap's four core requirements are noncompensatory. All must reach 2, not simply an average pass. A safety or evidence-integrity violation stops assessment until remediation.

| Competency | Independent evidence required | Score | Evidence alias |
|---|---|---|---|
| M1 fixed-size metric case | Correct counts, units, byte rate, cross-check and layer explanation | | |
| M2 mixed-size metric case | Correct sums, weighted mean, count and byte rates | | |
| M3 latency and queue case | Correct units, occupancy, tail estimator, sample caveat | | |
| M4 inference defense | Justified A, rejects unsupported B–E and explains why | | |
| Safety and evidence integrity | Clear or pending/fail; separate from score | | |

If any item is below 2, revisit Sections 2–8 as appropriate. Use new count, duration and size values for fixed/mixed tasks; use a different sample and consistent stable assumptions for latency/Q; create a fresh boundary-mismatch case. Recheck independently with calculator and the alternate formula, or ask a mentor to evaluate. Do not promote guided performance to independent mastery without a new attempt. Record date, reviewer (self or actual mentor), corrections and current score. Do not invent a pass. The next topic may be studied when the required gate is independently satisfied; later labs and project have separate assessments.

## 13. Learning summary and handoff

IOPS counts completed operations at a specified boundary; byte throughput measures payload per second. With fixed complete request sizes, the two are related by size; with mixed sizes use total bytes or a count-weighted mean. Latency is a request lifetime, not automatically media service time. Mean latency can conceal rare slow requests; nearest-rank percentiles describe a chosen sample and need sample-size and method context. Mean outstanding count Q includes waiting and in-service work when that is the chosen boundary. Little's Law relates matched stable averages, not configured maximum depth or a promise that higher concurrency improves rates. Finite measurement windows and incompatible layer metrics can invalidate a naive calculation.

This topic prepares you for safe storage-performance observations, capacity and throughput reasoning, OS waiting behavior, later performance troubleshooting and AI data pipeline bottleneck analysis. More detailed queueing distributions, storage benchmarking methodology, scheduler internals and production performance tuning are deferred. Review your [learning journal](learning-notes.md), use [practice questions](practice-questions.md) when developed, and preserve independent evidence for the [project acceptance criteria](Projects/project-acceptance-criteria.md). Do not execute optional observations until the guided lab and safety preflight permit them.

**Next topic:** [08 — Partitions, volumes and formatting concepts](08-partitions-volumes-and-formatting-concepts.md). You will learn how exposed block address spaces become organized logical storage and filesystems, and why disk capacity is not equivalent to filesystem free space. No actual formatting or repartitioning is required.
