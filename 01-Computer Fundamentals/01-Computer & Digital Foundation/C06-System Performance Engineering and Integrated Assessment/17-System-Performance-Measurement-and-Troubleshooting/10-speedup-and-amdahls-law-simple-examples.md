# 10 — Speedup and Amdahl's Law: Simple Examples

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C06-System Performance Engineering and Integrated Assessment/`  
**Module:** `17-System-Performance-Measurement-and-Troubleshooting/`  
**Lesson:** `10-speedup-and-amdahls-law-simple-examples.md`

## 1. Learning objectives and prerequisite readiness

Suppose a document-processing application takes 100 seconds to complete a job. Its arithmetic processing occupies 80 seconds; reading instructions, preparing the input and publishing the final result occupy the other 20 seconds. If four equally capable workers could divide the arithmetic processing perfectly, would the entire job finish in 25 seconds?

No. The 80-second part could ideally shrink to 20 seconds, but the other 20 seconds remain. The total becomes 40 seconds. The processing stage is four times as fast, while the whole job is only 2.5 times as fast.

This difference between a **component improvement** and an **end-to-end improvement** is the central idea of Amdahl's Law. Engineers use it to decide which parts of a system deserve optimization, whether extra processing resources are useful and whether faster execution justifies additional cost.

By the end of this lesson, you will be able to:

- Define a fixed workload, a valid baseline and elapsed-time speedup.
- Calculate speedup, absolute time saved and percentage time reduction without confusing them.
- Explain serial dependencies, parallelizable work and the difference between concurrency and parallel execution.
- Identify the accelerated and unaffected fractions of baseline elapsed time.
- Derive and apply the simplified Amdahl equation for an ideal fixed-size job.
- Calculate the limiting speedup and explain diminishing returns without advanced mathematics.
- Distinguish worker count from actual component acceleration and include a supplied coordination overhead.
- Compare elapsed-time savings with allocated resource-seconds and a simple hypothetical cost model.
- Distinguish same-job latency from throughput across independent requests or a larger workload.
- Explain why measurements can differ from an ideal model, formulate competing hypotheses and choose safe discriminating evidence.

### 1.1 Prerequisite checkpoint

Review Module 04 (CPU organization and instruction execution), Module 08 (operating systems and process management) and Module 16 (GPU and AI accelerator architecture). Revisit Lessons 01–03 for latency, time units and workload constraints; Lessons 08–09 for arithmetic throughput and theoretical performance limits. Lesson 04 also clarifies the difference between visible CPU slots and effective processing capacity.

| Readiness question | Expected understanding |
|---|---|
| What is latency? | The elapsed duration of a defined operation. |
| What is throughput? | Completed work per unit of time, with the population stated. |
| What is a CPU core? | A physical processing core; a logical CPU is a scheduling execution context, not necessarily an independent physical core. |
| What does a process or thread do? | Executes instructions when scheduled and may wait for resources or dependencies. |
| What is 80% of 100 seconds? | 0.8 × 100 = 80 seconds. |
| What is 80 divided by 4? | 20. |
| What does a Roofline ceiling describe? | An upper arithmetic-rate envelope under specified compute and bandwidth assumptions; not an observed performance result. |
| Why should a GPU timing include completion? | Submission may return before asynchronous device work finishes. |

If a prerequisite is unclear, revisit only that concept and repeat the checkpoint. No calculus, programming, hardware profiler, GPU, paid cloud account or new software is required.

### 1.2 Study method and evidence integrity

Follow this progression: define the work and its timing boundaries → calculate ordinary speedup → draw dependencies → identify fractions → derive the model → calculate a scaling table → add overhead and cost → diagnose supplied cases → complete independent practice → verify mastery.

All hardware descriptions, times, rates, cost figures and incident summaries in the worked examples are fictional teaching inputs unless explicitly described otherwise. Use the following evidence labels from the module orientation:

| Label | Meaning in this lesson |
|---|---|
| SUPPLIED-SYNTHETIC | A provided fictional workload, measurement-like number or scenario. |
| CALCULATED | Arithmetic derived from identified inputs; inherits their limitations. |
| ESTIMATED | A prediction or planning approximation with stated assumptions. |
| SPECIFICATION | A published hardware or service capability for a particular configuration, not a measured result. |
| OBSERVED | A value actually collected in an authorized environment with scope, interval and method. |
| UNKNOWN | Information missing, unsupported or uncollected; never silently replace it with zero. |

An ideal Amdahl result is CALCULATED from a model, not OBSERVED. The guided activity is entirely paper-based and assesses mathematical and diagnostic reasoning, not live parallel-program execution.

## 2. Speedup, elapsed-time reduction and a fair baseline

### 2.1 Define the work before comparing time

A workload is a defined set of operations on particular inputs under an expected output contract. Examples include sorting a fixed dataset, converting 100 images to a specified format, processing a fixed batch of documents or generating a result under a specified model and quality requirement.

The baseline is the reference configuration and measured or supplied result against which you compare a candidate. In the basic parallel-worker model, the baseline is the same workload executed by one worker. In a general optimization study, it may instead be an existing multi-worker system. Always state which baseline you use.

The timing boundary determines which stages count. End-to-end time may include preparation, computation, transfers, queueing, result merging and validation. A kernel-only time may exclude much of this work. Both are meaningful if identified accurately; they cannot be exchanged without changing the question.

```text
End-to-end measurement
|------------------------------------------------------------|
 Input preparation -> Main calculation -> Output validation
                      |--------------|
                        Component-only timing
```

The comparison is fair only when the useful work, required correctness or acceptable quality, timing boundary and relevant environmental conditions are comparable. A fast incorrect result is not an engineering success. A run that quietly drops records has changed the workload. An improvement measured on 100 records does not by itself establish the improvement for 10 million records.

### 2.2 Speedup: a ratio, not a time unit

Let `T_old` be the baseline elapsed duration and `T_new` the candidate elapsed duration, both positive and expressed in the same unit.

\[
S=\frac{T_{old}}{T_{new}}
\]

The purpose is to quantify how much faster a matched job completes relative to its baseline. The time units cancel, so speedup is dimensionless. Write it as a multiplier, for example 2.5×.

| Speedup | Meaning |
|---|---|
| S > 1 | Candidate finishes sooner. |
| S = 1 | Equal elapsed duration. |
| 0 < S < 1 | Candidate takes longer. |

Worked example: baseline 100 s, candidate 40 s.

1. Identify the two durations: `T_old = 100 s`, `T_new = 40 s`.
2. Verify that the units and workload match.
3. Divide: `100 / 40 = 2.5`.
4. Interpret: the baseline took 2.5 times the candidate duration; the candidate has a calculated 2.5× speedup in this example.

A baseline of 80 ms and candidate of 0.02 s must first be normalized: 0.02 s = 20 ms. Speedup = 80/20 = 4×. Dividing 80 by 0.02 without unit conversion would give an invalid ratio.

### 2.3 Absolute and percentage time savings

Absolute time saved is the difference between durations:

\[
\Delta T=T_{old}-T_{new}
\]

Percentage elapsed-time reduction expresses the savings relative to the baseline:

\[
R=\frac{T_{old}-T_{new}}{T_{old}}\times100\%
\]

For the 100 s to 40 s example:

- Absolute savings = 100 − 40 = 60 s.
- Time reduction = 60/100 × 100% = 60%.
- Speedup = 2.5×.

The reciprocal of duration is the rate for repeating the same job without overlap or other constraints. In this narrowly defined situation, a 2.5× increase in rate is a 150% rate increase. It is **not** a 150% time reduction. Avoid ambiguous phrases such as “150% faster”; report the exact metric instead.

The mathematical relationship is:

\[
R=\left(1-\frac{1}{S}\right)\times100\%
\]

| Baseline | Candidate | Speedup | Time saved | Time reduction |
|---:|---:|---:|---:|---:|
| 100 s | 50 s | 2× | 50 s | 50% |
| 100 s | 25 s | 4× | 75 s | 75% |
| 100 s | 10 s | 10× | 90 s | 90% |
| 100 s | 100 s | 1× | 0 s | 0% |
| 100 s | 125 s | 0.8× | −25 s | −25% |

The negative reduction in the last row means a 25% increase in duration. It does not mean that the system completed work in negative time. A 100% reduction would imply zero elapsed duration; the ideal limit can approach this only in special mathematical cases, not in an ordinary measured physical execution.

### 2.4 Elapsed time versus cumulative processor time

If four threads execute simultaneously for 10 seconds each, their total CPU time could be 40 CPU-seconds while the wall-clock duration is 10 seconds. This is not a contradiction. Cumulative resource time sums usage across execution contexts; elapsed time describes the interval experienced by the caller.

Use elapsed time for same-job speedup. Use actual CPU time or other resource usage for a separately scoped efficiency question. Billing time can differ from both: a reserved worker may remain billable while waiting.

**Checkpoint:** A job takes 200 ms before and 80 ms after optimization. Calculate the speedup, time saved and time reduction. Answer: 2.5×, 120 ms and 60%.

## 3. Serial execution, parallel work and dependencies

### 3.1 What does serial mean?

Serial execution performs operations in sequence. Some operations must wait for previous results. Consider computing a running balance by updating the previous balance with each next transaction. In the straightforward sequential implementation, the next update depends on the previous result. The existence of four CPU cores does not itself remove that dependency. A different algorithm might expose parallel work, but that is a different implementation and must be validated.

A parallelizable portion can be divided into units that may execute simultaneously without violating the required result. For example, converting four independent synthetic images may allow one worker per image, provided the input and output boundaries and shared resources support it.

A worker is a general processing entity in our model. It might represent a process, thread, CPU core, accelerator or device, depending on the application. One worker is not necessarily one physical core. We assume identical independent worker performance only when explicitly using ideal worker scaling.

### 3.2 Draw the dependencies

Consider a job with four independent processing chunks, preceded by 10 s of preparation and followed by 10 s of merging and validation. Each chunk needs 20 s on one worker.

```text
                       +-- Chunk A (20 s) --+
                       |                   |
Preparation (10 s) ----+-- Chunk B (20 s) --+---- Merge/validate (10 s)
                       |                   |
                       +-- Chunk C (20 s) --+
                       |                   |
                       +-- Chunk D (20 s) --+
```

All four chunks require preparation to finish. The final stage requires the needed outputs from all four. With one worker, the chunks run one after another; with four identical workers and enough resources they can run at the same time. In this diagram we assume no extra scheduling, transfer or merging overhead beyond the declared 10 s final stage.

```text
One worker, elapsed time in seconds
0       10       30       50       70       90  100
| prep  |   A    |   B    |   C    |   D    |end|

Four workers, elapsed time in seconds
0       10       20       30       40
W1 | prep  |       A       | end  |
W2 | idle  |       B       | idle |
W3 | idle  |       C       | idle |
W4 | idle  |       D       | idle |
```

The diagrams are schematic; durations are shown by the labels and endpoints rather than exact character widths. Baseline = 10 + 4×20 + 10 = 100 s. Ideal four-worker elapsed time = 10 + 20 + 10 = 40 s. Notice that 20 seconds of preparation and finalization are still present.

### 3.3 Concurrency is not necessarily parallel execution

Concurrency means multiple tasks are in progress during overlapping intervals. One CPU can alternate among tasks, giving each a chance to proceed. Parallel execution means multiple operations execute simultaneously on separate execution resources, or on parallel lanes within a suitable execution unit.

An application can handle many waiting network requests concurrently on a small number of CPU cores. That does not mean that each request's computation is executing at the same instant. Conversely, a numerical operation may exploit parallel arithmetic lanes while exposed as one application task.

The simple Amdahl worker model assumes the selected portion is actually accelerated. Adding software threads without extra useful execution capacity may not meet that assumption. Visible logical CPUs may share resources, quotas may restrict available CPU time, and GPU execution depends on input, occupancy and data movement.

### 3.4 The longest required path

When work branches, total elapsed time is determined by required dependencies and waiting, not just the sum of all worker durations. If the four chunks take 10, 20, 20 and 30 s concurrently, the merge cannot begin until the last required output is ready at 30 s after preparation. This is a simple dependency-path observation, not a general scheduling algorithm.

In the same example, the ideal perfectly balanced calculation would assume 80/4 = 20 s. The unequal distribution actually takes 30 s; total becomes 10+30+10 = 50 s. Speedup is 100/50 = 2×. The slowest chunk matters even though the total amount of chunk work still adds to 80 worker-seconds.

Do not sum overlapping stage times when constructing a serial fraction. If preparation overlaps a previous job's computation, the per-job dependency graph and the batch completion boundary must be defined first.

**Checkpoint:** Why might four tasks fail to finish four times faster on four workers? Example answers: serial dependencies, uneven work, memory bandwidth, waiting, communication and insufficient effective capacity.

## 4. Baseline fractions and deriving Amdahl's Law

### 4.1 The historical idea and modern notation

Gene M. Amdahl discussed the limits imposed by sequential work and practical constraints in his 1967 paper on large-scale computing capabilities. The simplified fixed-workload equation taught here expresses that insight in modern normalized elapsed-time notation. It is not a claim that the original paper printed this exact expression or that its historical workload fractions are universal today.

For this lesson, `f` always means the **accelerated fraction of baseline elapsed time**, not the serial fraction. Other textbooks sometimes use the letter `f` for the serial fraction; check the definition before substituting values.

| Symbol | Definition | Unit or range |
|---|---|---|
| T₁ | Baseline elapsed time of fixed job | seconds (or another time unit) |
| f | Baseline fraction that benefits from the selected acceleration | 0 to 1 |
| s = 1 − f | Unaffected fraction | 0 to 1 |
| Tₐ = fT₁ | Baseline time of accelerated portion | same time unit as T₁ |
| Tᵤ = (1 − f)T₁ | Baseline time of unaffected portion | same time unit as T₁ |
| N | Actual acceleration factor of selected portion; equals ideal worker count only in the ideal model | dimensionless, N ≥ 1 |
| T_N | Modeled candidate elapsed duration | same time unit as T₁ |
| S_N | Candidate speedup relative to baseline | dimensionless |

For the ideal parallelization case, the unaffected fraction is the serial portion and the accelerated fraction is the perfectly parallelizable portion. For a general component upgrade, the unaffected fraction may include work that could theoretically be parallelized but is not changed by this particular intervention. It may also include nonoverlapping waiting time.

These are baseline **elapsed-time fractions**, not percentages of lines of code, instructions, CPU utilization, FLOP counts or memory occupancy. A two-line function that waits for storage for 80 seconds can represent 80% of a 100-second job. Counting source lines would not reveal that.

### 4.2 Derive from the original durations

Start with a nonoverlapping two-part baseline:

\[
T_1=T_u+T_a
\]

Divide by positive baseline duration:

\[
\frac{T_u}{T_1}+\frac{T_a}{T_1}=1
\]

Define `f = T_a/T₁`. The remaining fraction is `1 − f = T_u/T₁`.

If only the accelerated part becomes N times faster, its new duration is `T_a/N`. The unaffected part still takes `T_u`.

\[
T_N=T_u+\frac{T_a}{N}
\]

Substitute the baseline fractions:

\[
T_N=(1-f)T_1+\frac{fT_1}{N}
=T_1\left((1-f)+\frac{f}{N}\right)
\]

Speedup is baseline divided by candidate duration:

\[
S_N=\frac{T_1}{T_N}
=\boxed{\frac{1}{(1-f)+f/N}}
\]

Both terms in the denominator are dimensionless fractions of the original elapsed time. Their sum is the candidate duration as a fraction of the baseline. Taking the reciprocal converts that duration fraction to speedup.

This is a model of fixed work and nonoverlapping baseline portions. It assumes the unaffected duration remains constant, the selected portion obtains the stated acceleration, and no additional overhead changes elapsed time. The denominator must be positive. For the ideal worker interpretation, N is a positive integer and N workers deliver exactly N-fold acceleration of the parallel part. In the component interpretation, the acceleration factor can be fractional, such as 1.5×.

### 4.3 Worked example: 100-second job

Inputs (SUPPLIED-SYNTHETIC): `T₁ = 100 s`, `Tᵤ = 20 s`, `Tₐ = 80 s`, `N = 4` under ideal scaling.

Step 1: identify baseline fractions. `f = 80/100 = 0.8`, `s = 20/100 = 0.2`.

Step 2: accelerate only the affected portion. `80 s / 4 = 20 s`.

Step 3: retain the unaffected part. `T_N = 20 + 20 = 40 s`.

Step 4: divide old duration by new duration. `S_N = 100/40 = 2.5×`.

Step 5: confirm with the normalized equation: `1 / (0.2 + 0.8/4) = 1/0.4 = 2.5`.

Step 6: determine time reduction: `(100 − 40)/100 × 100% = 60%`.

The 4× local improvement affects only 80% of the original duration. It would be incorrect to divide the whole 100 s by four. It would also be incorrect to use the candidate's new accelerated fraction of 20/40 = 50% in the original model. The original `f` is 80%.

### 4.4 Edge cases and sanity checks

| Case | Model behavior | Interpretation |
|---|---|---|
| N = 1 | S = 1 | No improvement to the selected component. |
| f = 0 | S = 1 for any finite N ≥ 1 | No part benefits from the selected acceleration. |
| f = 1 | S = N for finite N | All work benefits ideally; no unchanged part. |
| 0 < f < 1, N > 1 | 1 < S < N | Unaffected time limits total improvement. |

If percentages are entered as 80 instead of 0.8, the model becomes invalid. If N is zero, division is undefined. If T₁ is zero or unknown, a meaningful baseline ratio cannot be calculated. A real slowdown is possible, but falls outside the ideal N ≥ 1 acceleration-only assumptions; section 6 introduces a simple overhead model.

## 5. Diminishing returns and the theoretical limit

### 5.1 Build the ideal scaling table

Use the same 100-second job: 20 seconds unaffected, 80 seconds ideally divisible. Change only the number of equally capable workers. This is a **fixed-size** or strong-scaling illustration: the original work remains unchanged.

| Workers N | Unaffected s | Parallel part s | Ideal total s | Ideal speedup | Time reduction |
|---:|---:|---:|---:|---:|---:|
| 1 | 20 | 80 | 100 | 1.00× | 0% |
| 2 | 20 | 40 | 60 | 1.67× | 40% |
| 4 | 20 | 20 | 40 | 2.50× | 60% |
| 8 | 20 | 10 | 30 | 3.33× | 70% |
| 16 | 20 | 5 | 25 | 4.00× | 75% |
| Infinite (mathematical limit) | 20 | tends to 0 | tends to 20 | tends to 5.00× | tends to 80% |

This table idealizes the parallel work as finely divisible for each worker count. The earlier four-chunk diagram only demonstrates N=1 and N=4 with those exact chunks; going beyond four requires more divisible work. No actual benchmark is represented here.

### 5.2 Plot the model

On paper, draw a linear horizontal axis labelled worker count N, and a linear vertical axis labelled speedup (×). Use coordinates (1, 1), (2, 1.67), (4, 2.5), (8, 3.33), (16, 4). Draw a horizontal dashed line at 5. The following schematic places points on approximately linear axes; use the table for exact values.

```text
Speedup (×)
5.0 |- - - - - - - - - - - - - - - - -  limiting value
4.5 |
4.0 |                                *
3.5 |                *
3.0 |
2.5 |        *
2.0 |
1.5 |    *
1.0 |  *
0.5 |
0.0 +-------+-------+-------+-------+
    0       4       8      12      16  workers
```

Markers are rounded to the nearest 0.5× vertical tick. The exact points in the table define the curve. An ideal fully parallel workload would have `S = N`; this would rise to 16× at 16 workers. The actual modeled curve bends toward 5× instead. There is no point at an infinite worker count on a finite axis.

### 5.3 Why doubling workers gives less and less additional benefit

Compare adjacent configurations by absolute time saved, not merely by their speedup values:

| Change | Old time | New time | Additional savings | Reduction relative to old configuration |
|---|---:|---:|---:|---:|
| 1 → 2 | 100 s | 60 s | 40 s | 40% |
| 2 → 4 | 60 s | 40 s | 20 s | 33.33% |
| 4 → 8 | 40 s | 30 s | 10 s | 25% |
| 8 → 16 | 30 s | 25 s | 5 s | 16.67% |

Each doubling halves the remaining ideal parallel time, but does nothing to the fixed 20 s. At 16 workers the unaffected stage occupies 20/25 = 80% of the new total. The same stage occupied only 20% of the baseline. This is why the next bottleneck can change after optimization.

### 5.4 Derive the maximum possible speedup within the assumptions

As N grows without bound, f/N tends toward zero. For a positive unaffected fraction (f < 1):

\[
S_{limit}=\frac{1}{1-f}=\frac{1}{s}
\]

No calculus is required: think of dividing 80 seconds by larger and larger numbers. The parallel time becomes very small, but cannot remove the other 20 seconds. The total approaches 20 seconds and the ratio approaches 100/20 = 5.

| Accelerated fraction f | Unaffected fraction s | Ideal limiting speedup |
|---:|---:|---:|
| 0% | 100% | 1× |
| 50% | 50% | 2× |
| 80% | 20% | 5× |
| 90% | 10% | 10× |
| 95% | 5% | 20× |
| 99% | 1% | 100× |
| 100% | 0% | No finite limit in the ideal mathematical model |

For `0 < f < 1`, a finite positive acceleration cannot attain the limiting value exactly. For f=0 the model remains exactly 1×. For f=1, use `S=N`; do not divide by zero to compute the limit. Infinite hardware and zero execution time are not physical engineering options.

### 5.5 Set a realistic improvement target

Suppose the original 100 s job must finish within 35 s and the same 20 s remains unaffected. This leaves at most 15 s for the parallel part. Under ideal worker assumptions, `80/N ≤ 15`, so `N ≥ 80/15 ≈ 5.333`. Six ideal workers would give `20 + 80/6 ≈ 33.33 s`. Five would give 36 s and fail. This is a lower-bound planning calculation under the model, not a procurement recommendation.

A 15 s target is impossible under this unchanged-part assumption, because the unaffected part already needs 20 s. Even a 20 s target cannot be met by finite N in the model when the parallel part is positive. To meet such a goal, change the unaffected stage or the design and establish a new model with verified assumptions.

**Checkpoint:** A job is 25% unaffected. What is the limiting speedup from accelerating only the rest? Answer: 1/0.25 = 4×, regardless of ideal worker count.

## 6. Real execution: coordination overhead and resource constraints

### 6.1 Why the ideal model is not a measured runtime

Actual execution may need thread or process setup, work distribution, synchronization, communication, host-device transfers, temporary storage, result collection or extra waiting. A worker may have less effective capacity than the reference worker. Different chunks may have different sizes. These are mechanisms to investigate, not costs that are necessarily present in every application.

| Possible mechanism | How it can limit speedup | Evidence to request safely |
|---|---|---|
| Scheduling and startup | Setup time offsets work saved. | Matched startup and stage durations. |
| Unequal work | Slowest required chunk delays the next stage. | Per-chunk completion timeline and input sizes. |
| Synchronization | Workers wait for a shared result or lock. | Attributed wait or queue timing supplied by owner. |
| Shared memory bandwidth | More workers compete for the same data path. | Matched achieved throughput and traffic evidence at the same boundary. |
| Storage or network waits | Workers may be idle despite unfinished work. | Stage timing, device/transport context, matched workload. |
| Effective CPU limits | Extra software workers do not create CPU entitlement. | CPU-time scope, quota and throttling summaries. |
| Thermal or power constraints | Sustained execution capacity changes. | Applicable temperature, clock and power evidence, if safely available. |

Recall Lesson 09: a modeled bandwidth roof can be unchanged even if more arithmetic units are added. This helps explain why the accelerated portion may not actually scale by worker count.

### 6.2 Add a simple overhead term

Let `H(N)` be incremental **nonoverlapping elapsed-time overhead** beyond the baseline and ideal accelerated duration, measured or estimated in the same time units. Assume H(1)=0 in this illustrative baseline and H(N)≥0. Do not add durations that are already counted in the unaffected portion or that overlap fully with other stages.

\[
T_{N,H}=T_1\left((1-f)+\frac{f}{N}\right)+H(N)
\]

\[
S_{N,H}=\frac{T_1}{T_{N,H}}
=\frac{1}{(1-f)+f/N+H(N)/T_1}
\]

H(N) is an elapsed duration, not the sum of simultaneous wait times across workers. If each of four workers waits at the same barrier for 5 s, the extra wall-clock delay is 5 s in a simple fully overlapping wait, not 20 s. The aggregate waiting resource-time may be different. If effects overlap or interact, establish the actual dependency path rather than adding every counter.

### 6.3 Worked overhead example from the roadmap

For the 100 s baseline with 80% accelerated, four ideal workers would take 40 s. Suppose the candidate adds 5 s of nonoverlapping coordination overhead. `T_4,H = 20 + 80/4 + 5 = 45 s`. Speedup = `100/45 ≈ 2.222×`. Elapsed-time reduction = `(100−45)/100 = 55%`.

Compared with the ideal estimate, the candidate takes 5 s longer. Relative to the ideal 40 s, that is 12.5% extra elapsed time. Relative to the original 100 s, it is 5% of baseline time. These are distinct denominators.

### 6.4 Example: more workers can make the job slower

The following is a supplied hypothetical overhead schedule, not a fitted model or a universal rule about hardware:

| N | Ideal time s | Added overhead s | Modeled elapsed s | Speedup |
|---:|---:|---:|---:|---:|
| 1 | 100 | 0 | 100 | 1.00× |
| 2 | 60 | 2 | 62 | 1.61× |
| 4 | 40 | 5 | 45 | 2.22× |
| 8 | 30 | 15 | 45 | 2.22× |
| 16 | 25 | 30 | 55 | 1.82× |

At 8 workers the parallel part saves 10 s compared with 4 workers, but added overhead increases by 10 s. The benefits cancel. At 16 workers, ideal parallel time saves another 5 s, but overhead grows by 15 s, so total duration increases by 10 s. In this supplied scenario, 4 and 8 have identical modeled elapsed time; 4 uses fewer allocated workers if all else is equal.

A useful comparison rule is: moving to another worker count improves elapsed time only when the useful time saved exceeds the added nonoverlapping overhead, under these model assumptions.

### 6.5 Worker count versus actual acceleration

If four workers deliver only 2× acceleration of an 80-second component, the candidate time without extra overhead is `20 + 80/2 = 60 s`, speedup 1.667×. The general equation must use the actual or assumed 2× acceleration, not the number four merely because four workers are present.

An alternative is to use the four-worker ideal estimate and treat the 20 s gap as a model residual. Do not simultaneously substitute the observed 2× component acceleration **and** add the same 20 s as overhead: that counts the same loss twice. Choose the decomposition that matches the available evidence. A residual alone cannot establish its cause.

### 6.6 When performance exceeds a simplified model

Imagine a fixed-job comparison in which the 20 s unaffected fraction and four workers imply an ideal 40 s. A supplied candidate summary reports 35 s. This is faster than the initial model's prediction, not proof of impossible physics. Check whether the unaffected part changed, the actual work changed, a larger aggregate cache reduced memory traffic, the baseline was inefficient, the timer excluded required completion, or worker performance changed.

For example, if preparation falls from 20 s to 10 s while the parallel portion takes 20 s, total becomes 30 s. The initial model no longer applies because its unaffected time changed. In real comparisons, only matched work and validated measurement boundaries justify a speedup claim. A superlinear observed speedup relative to worker count may occur under changed effective execution conditions; it does not follow from the ideal linear-worker model itself.

**Checkpoint:** Four ideal workers save 60 s relative to baseline but add 10 s of overhead. What is candidate duration and speedup? Answer: 50 s, 2×.

## 7. General component acceleration and optimization priorities

### 7.1 A faster component is not necessarily a faster system

Amdahl's reasoning is useful even when no additional workers are used. The factor N may describe a faster storage stage, more efficient arithmetic implementation, faster serialization routine or improved data transfer. The relevant question is how much **baseline elapsed time** the improvement can remove.

Suppose a sequential document-processing job has these supplied baseline stages:

| Stage | Baseline elapsed time | Fraction of total |
|---|---:|---:|
| Read and preprocess input | 40 s | 40% |
| Model computation | 50 s | 50% |
| Serialize and validate output | 10 s | 10% |
| Total | 100 s | 100% |

Assume the stages do not overlap, the work is fixed and only one stage changes at a time.

**Option A: model computation becomes 10× faster.**

- Accelerated fraction = 50/100 = 0.5.
- New compute time = 50/10 = 5 s.
- Total time = 40+5+10 = 55 s.
- Speedup = 100/55 ≈ 1.818×; time reduction = 45%.
- Even infinitely fast model computation would leave 50 s, so the ideal limit for that intervention is 2×.

**Option B: output serialization becomes 10× faster.**

- Accelerated fraction = 10/100 = 0.1.
- New output time = 10/10 = 1 s.
- Total = 40+50+1 = 91 s.
- Speedup ≈ 1.099×; time reduction = 9%.
- Ideal limit = 100/90 ≈ 1.111×.

Identical local improvement factors produce very different system benefits. This is why engineers estimate the affected time fraction before investing effort in an optimization.

### 7.2 Improve more than one stage without double counting

A separate hypothetical candidate halves preprocessing time and makes model computation five times faster. Output processing is unchanged. Under the same additive, nonoverlapping assumptions:

`T_new = 40/2 + 50/5 + 10 = 20+10+10 = 40 s`.

`S = 100/40 = 2.5×`, and the reduction is 60%.

The new time fractions are 50% preprocessing, 25% model computation and 25% output. The baseline fractions were 40%, 50% and 10%. Reassess priorities after the improvement rather than reusing the old percentages as if nothing changed.

A general extension for several nonoverlapping phases is to divide each phase's baseline duration by its own improvement factor and sum the new durations, adding distinct nonoverlapping overhead only once. No advanced model is necessary here. Do not multiply independent *end-to-end* speedup ratios derived from the same original baseline: they usually affect overlapping denominators. If a second improvement is instead measured relative to the first candidate, sequential ratios telescope algebraically, provided all comparisons are valid.

### 7.3 Improve the unaffected stage or add more workers?

Return to the 100 s job with 20 s serial and 80 s parallel. Four ideal workers finish in 40 s. Compare two options:

| Option | New time | Speedup from original 100 s | Additional savings from 40 s |
|---|---:|---:|---:|
| Add four workers (8 total) | 20+80/8 = 30 s | 3.33× | 10 s |
| Retain four workers; halve serial time | 20/2+80/4 = 30 s | 3.33× | 10 s |

Both have the same modeled outcome but different engineering requirements. Halving serial work may need software changes and tests; adding workers may need hardware capacity, scheduling and money. A decision should compare development cost, correctness, reliability, time constraints and operating cost. Neither approach is automatically preferable.

After halving the original 20 s serial portion, the new design has a 10 s fixed part. Relative to the original 100 s reference, the limiting speedup with that improved serial time and arbitrarily fast remaining parallel work is 10×. If instead the new one-worker baseline is 90 s, the corresponding limit relative to that baseline is 9×. Both are valid with the reference clearly stated; they answer different questions.

### 7.4 A practical priority worksheet

Before selecting an optimization candidate, record:

| Question | Example answer (synthetic) |
|---|---|
| What outcome matters? | Complete the same 100 documents correctly within 45 s. |
| What is the baseline? | 100 s end-to-end, original workload and output contract. |
| What stage consumes time? | 50 s computation; 40 s preparation; 10 s output. |
| What is the feasible local improvement? | Hypothetical 5× compute acceleration; not measured. |
| What does the model predict? | 40+10+10 = 60 s; target missed. |
| What should be investigated next? | Preparation time, combined improvements or a different workflow. |
| What remains unverified? | Actual achievable acceleration, overhead, correctness and resource cost. |

The model can reject an unrealistic target early. It cannot certify the performance of a proposed implementation.

## 8. Resource efficiency, cost and practical trade-offs

### 8.1 Resource-seconds versus elapsed seconds

If a worker is reserved throughout a job, allocated resource-time is the number of reserved workers multiplied by elapsed duration. For identical workers continuously reserved throughout the interval:

\[
A=N\times T_N
\]

A is in worker-seconds. It is a reservation measure, not necessarily active CPU time, GPU kernel time, energy use or completed arithmetic work.

For the ideal fixed-size example, `A = N(20+80/N) = 20N+80 worker-seconds`. The 80 worker-seconds of ideally divided work remain constant; the 20 s serial phase ties up more reserved capacity when N increases. In a different implementation workers might be allocated or released dynamically. Then sum the actual allocation intervals rather than assuming all N are reserved for the whole job.

### 8.2 Ideal parallel efficiency

For N comparable workers and the one-worker reference, parallel efficiency is the ratio of achieved or modeled speedup to the ideal N-fold speedup:

\[
E=\frac{S_N}{N},\qquad E_{\%}=100E\%
\]

Example: 4 ideal workers achieve 2.5× end-to-end speedup. `E = 2.5/4 = 0.625 = 62.5%`.

This ratio is not a CPU utilization measurement. It includes the effect of unchanged stages and other scaling losses relative to the reference. A value above 100% in a real comparison merits investigation of baseline and changed conditions; it is not an impossibility outside the simplified model. Do not use this definition uncritically for unlike accelerator types or a general component factor that is not a worker count.

| Workers | Ideal elapsed s | Speedup | Parallel efficiency | Allocated worker-s |
|---:|---:|---:|---:|---:|
| 1 | 100 | 1.00× | 100% | 100 |
| 2 | 60 | 1.67× | 83.33% | 120 |
| 4 | 40 | 2.50× | 62.5% | 160 |
| 8 | 30 | 3.33× | 41.67% | 240 |
| 16 | 25 | 4.00× | 25% | 400 |

The table uses unrounded speedup for efficiency calculations. A faster job may use more allocated capacity. If the job finishes sooner and there is a valid business deadline, this trade-off may still be acceptable.

### 8.3 Hypothetical cost calculation from the roadmap

Assume a fictional uniform rate of ₹0.01 per worker-second and continuous billing for all allocated workers throughout the job. Ignore rounding, provisioning, storage, network, taxes and other charges. These figures are teaching assumptions, not current provider prices.

\[
C=N\times T\times r
\]

where C is job cost in rupees, N is reserved worker count, T is elapsed seconds and r is rupees per worker-second. The units cancel to rupees.

- Baseline: `1 × 100 × ₹0.01 = ₹1.00`.
- Four workers, ideal 40 s: `4 × 40 × ₹0.01 = ₹1.60`.
- Four workers, with 5 s additional overhead: `4 × 45 × ₹0.01 = ₹1.80`.
- Overhead-aware speedup = `100/45 ≈ 2.22×`; time reduction = 55%.
- Additional cost compared with baseline = `₹1.80 − ₹1.00 = ₹0.80`, or 80% more.
- Parallel efficiency in the overhead case = `(100/45)/4 ≈ 55.56%`.

If all three cases produce exactly one valid job result, their respective costs per valid job are ₹1.00, ₹1.60 and ₹1.80. A faster configuration is not necessarily the cheaper configuration.

### 8.4 Compare options using a deadline

Use the overhead schedule from section 6.4 and the same fictional billing assumptions. Suppose completion must occur within 50 s inclusive and results must be correct; assume correctness only for this model comparison.

| Workers | Modeled elapsed s | Allocated worker-s | Modeled cost | Meets time target? |
|---:|---:|---:|---:|---|
| 1 | 100 | 100 | ₹1.00 | No |
| 2 | 62 | 124 | ₹1.24 | No |
| 4 | 45 | 180 | ₹1.80 | Yes |
| 8 | 45 | 360 | ₹3.60 | Yes |
| 16 | 55 | 880 | ₹8.80 | No |

Under these stated assumptions, four workers meet the deadline at lower modeled cost than eight. The one-worker configuration is cheaper but misses the deadline. The 16-worker configuration is both slower and more expensive than four. This is a small engineering comparison, not a vendor selection or actual infrastructure recommendation.

Actual prices may depend on instance type, billing granularity, reserved capacity, device sharing, utilization, storage and network usage. Actual costs must use the applicable billing contract. Allocated worker-seconds cannot directly establish power or energy: energy requires a power-versus-time accounting model or measurement. No spending is needed for this lesson.

## 9. Fixed-job latency versus throughput and larger workloads

### 9.1 Two different questions

Amdahl's basic worker model answers: how quickly can the **same job** finish when a selected portion is accelerated? Capacity planning may instead ask how many independent jobs can be completed per unit time. These questions are related, but they are not interchangeable.

Consider four independent jobs, each taking 100 s on its own worker. Assume no shared bottleneck, startup overhead, contention or errors. Each job is internally sequential.

```text
Single worker:   [ Job 1 ][ Job 2 ][ Job 3 ][ Job 4 ]  400 s total
Four workers:    [ Job 1 ]
                 [ Job 2 ]                             100 s total
                 [ Job 3 ]
                 [ Job 4 ]
```

The batch of four jobs takes 400 s on one worker and 100 s on four workers. That batch has a 4× ideal completion-time improvement. Each individual job still takes 100 s from the start of its own service to completion. If all four arrive at time zero, their response times on one worker are 100, 200, 300 and 400 s because of waiting; on four workers they are each 100 s. Thus service time and request latency including queueing must be distinguished.

Average completed-job throughput across the declared batch intervals is 4/400 = 0.01 jobs/s on one worker and 4/100 = 0.04 jobs/s on four. The increase does not establish a 4× improvement in one job's computation. Shared storage, CPU quotas, model memory and network dependencies could reduce achievable throughput in a real system.

### 9.2 Strong scaling awareness

Strong scaling compares elapsed performance with increasing processing resources for an unchanged problem size. The 100-second fixed job and Amdahl scaling table are introductory strong-scaling examples.

A system may also use additional resources to tackle larger problems or serve more traffic without reducing the duration of one fixed job. Comparing a 100-record baseline with a 400-record candidate does not yield fixed-workload speedup merely because their elapsed times are equal. Compare work rate, correctness, workload mix and the chosen measurement boundary separately.

The detailed mathematics of scaled-workload models, including Gustafson's law, is outside this lesson's scope. It will not be required in the mastery assessment.

### 9.3 Industry applications

| Engineering area | Example | What to establish before claiming improvement |
|---|---|---|
| Software engineering | Faster file parsing or serialization | Same inputs, outputs, timing boundary, affected fraction. |
| Data engineering | Parallel partitions in a fixed ETL batch | Partition sizes, shared source and sink capacity, merge time, record completeness. |
| Backend engineering | Concurrent service workers | Separate service time, queue delay, successful throughput and resource limits. |
| DevOps and SRE | Faster build or deployment stages | Identical artifact and validation contract; readiness and reliability preserved. |
| Machine learning | Accelerate a fixed training step or preprocessing batch | Equivalent batch, numerical quality, completed-work timing and data movement. |
| AI inference | Faster model execution within a request | Separate preprocessing, queueing, accelerator work and output generation; match token lengths and quality contract. |
| AI infrastructure | Compare one device with several devices | Actual component speedup, communication, memory headroom, allocation time and cost. |

For training, a faster step does not automatically mean faster time to a required model quality: changing batch size, precision, algorithm or convergence behavior may change the required number of steps. Keep this as a scope warning, not a new training topic. In distributed inference or training, device coordination may add overhead. No multi-device experiment is required.

### 9.4 Connection to the Roofline model

Lesson 09 models a possible arithmetic throughput ceiling from compute capacity and memory bandwidth. Amdahl's Law models the effect of accelerating a fraction of end-to-end elapsed time. These models answer different questions and can complement each other.

For example, a hypothetical model computation stage consumes 50 s out of a 100 s job. Doubling a device's theoretical compute peak may leave its bandwidth ceiling unchanged. We therefore cannot simply set the component speedup N to 2. If validated evidence instead establishes a 1.5× acceleration of that stage, the general model predicts `50+50/1.5 ≈ 83.33 s`, speedup 1.2×, under the unchanged other-stage assumptions. The 2× hardware specification, 1.5× component improvement and 1.2× end-to-end prediction must remain distinct.

## 10. Evidence-based performance interpretation and troubleshooting

### 10.1 Write a comparison contract before interpreting results

A performance report should name the workload and size, correctness requirement, baseline and candidate configurations, physical and logical resource scope, worker count, effective capacity, elapsed timing boundary and measurement state. It should identify warmup treatment, repeated samples, errors, versions and relevant environmental changes when available. Lesson 11 develops benchmarking methodology in depth; here the objective is simply to avoid unsupported ratios.

For asynchronous device work, include required completion, not merely launch time. For concurrent work, measure the complete declared job interval rather than summing overlapping timings. For comparisons between unlike hardware, distinguish actual timing from peak specifications. If the baseline or workload correctness is unknown, say which conclusion is blocked.

### 10.2 Diagnose a gap without treating the model as a measurement

Use this sequence:

```text
Define fixed work + correctness + timing boundary
                   |
                   v
           Establish baseline
                   |
                   v
  Identify nonoverlapping affected/unaffected times
                   |
                   v
     Calculate ideal model and stated assumptions
                   |
                   v
       Compare available candidate evidence
                   |
         +---------+---------+
         |                   |
   Consistent with       Gap or faster
      model              than prediction
         |                   |
  Check limitations      List hypotheses
         |                   |
         +---------> Request safe discriminating evidence
                             |
                    Revise interpretation or escalate
```

A model can be consistent with a result without being the true explanation. A difference between prediction and measurement can signal a flawed assumption, insufficient information or an actual overhead. It is not automatically a hardware fault.

### 10.3 Hypothesis reasoning example

Supplied synthetic case: same 100 s reference job, 20 s unaffected, 80 s accelerated. Four workers report 60 s total instead of the ideal 40 s. The apparent gap is 20 s. Stage timings are missing.

| Hypothesis | Predicted additional evidence | What would weaken it? |
|---|---|---|
| Parallel portion scales less than ideally because of a shared memory path. | Longer than expected processing time; evidence of traffic or resource contention at the relevant memory boundary. | Parallel computation takes the expected 20 s and a distinct coordination phase accounts for the gap. |
| Coordination overhead dominates. | Additional nonoverlapping startup, communication or merge time. | No extra coordination time, with the gap instead in computation. |
| Work is unevenly divided. | One chunk completes much later than others; merge waits for it. | Matched per-chunk completion times and no straggler wait. |
| Unaffected part changed or baseline is not comparable. | Input, timing boundaries, versions or preparation duration differ. | Validated matching contracts and unchanged unaffected duration. |

First request an attributed per-stage elapsed-time breakdown and a matched per-worker completion timeline from the authorized owner. These could distinguish several explanations without changing a running system. If evidence is missing, record UNKNOWN rather than claiming a specific bottleneck. Resource saturation, utilization and actual throughput are contextual measurements; none alone can explain the observed gap.

If the candidate were actually faster than predicted, request the same evidence. A reduced serial duration, different work, cache reuse or timing error could invalidate the original assumptions. Recalculate only after understanding what changed.

### 10.4 Common comparison mistakes and safe boundaries

| Mistake | Correction |
|---|---|
| Using CPU time as elapsed latency | Use the same elapsed-time boundary for baseline and candidate. |
| Comparing different input sizes or output quality | Match useful work or report a different metric explicitly. |
| Assuming four logical CPUs guarantee fourfold acceleration | Check effective capacity and actual component behavior. |
| Adding all simultaneous waits to elapsed overhead | Use nonoverlapping time on the required path. |
| Estimating serial fraction from CPU utilization | Obtain stage-duration evidence and state model assumptions. |
| Comparing one worker's kernel with candidate end-to-end time | Align measurement scope and require completion. |
| Treating a predicted ceiling as a measured result | Label calculated/model-based estimates separately. |
| Increasing workers on a distressed or shared machine | Stop and ask the owner; use the supplied exercise instead. |

Do not alter CPU affinity, quota, priority, power settings, GPU clocks, kernel parameters or security controls; do not launch stress tests or parallel benchmarks. Use only paper or a calculator in this lesson. Do not contact remote services, create cloud instances, allocate large arrays or collect private telemetry. If a real system is slow, hot, unstable, unauthorized or at risk, stop optional activity and escalate. Report evidence using redacted aliases rather than actual customer data, credentials or unrelated logs.

## 11. Guided practical activity — model and compare a fixed job

**Purpose:** calculate, graph and interpret Amdahl speedup under ideal and nonideal assumptions, then make an evidence-limited engineering decision. This is a lesson-level activity, not the later incident lab or assessed project.

**Requirements:** paper, pencil, an ordinary calculator if desired, and an authorized private learning workspace if saving a report. No programming, system changes, profiler, external network request, live benchmark or paid service. All case data are SUPPLIED-SYNTHETIC. The results you derive are CALCULATED. Do not record them as real execution times.

### 11.1 Case A — ideal scaling and diminishing returns

The supplied fixed job has a baseline of 100 s with 20 s unaffected and 80 s perfectly divisible work. Assume identical workers, no extra overhead, no resource constraints and correct output. Use N = 1, 2, 4, 8, 16.

1. Draw the two-part baseline and label its timing boundary.
2. Calculate f and s, ensuring they sum to one.
3. For each worker count, divide only the affected portion, then add the unaffected duration.
4. Compute speedup and percentage time reduction, keeping unrounded values until the final display.
5. Plot speedup against worker count using the coordinates from your own calculations. Mark the ideal limit separately as a horizontal line.
6. Calculate the elapsed seconds saved by each doubling. Explain the decreasing benefit.
7. Find the smallest ideal integer worker count meeting a 35 s target. Explain why a 15 s target cannot be met by worker count alone.
8. Record one assumption whose failure would invalidate the predicted duration.

**Worked check — compare only after attempting:**

| Workers | New parallel duration (s) | Total (s) | Speedup | Reduction |
|---:|---:|---:|---:|---:|
| 1 | 80 | 100 | 1.000× | 0% |
| 2 | 40 | 60 | 1.667× | 40% |
| 4 | 20 | 40 | 2.500× | 60% |
| 8 | 10 | 30 | 3.333× | 70% |
| 16 | 5 | 25 | 4.000× | 75% |

`f = 0.8`, `s = 0.2`; ideal limiting speedup is 5×. The added savings are 40, 20, 10 and 5 s. Six ideal workers give 33.333 s and meet the 35 s target; five give 36 s. The 20 s fixed portion already exceeds a 15 s target. Potentially invalid assumptions include unchanged serial time, perfect load balance, enough execution capacity and unchanged output quality.

### 11.2 Case B — resource allocation and a deadline

Use a new hypothetical batch conversion job. Its one-worker baseline is 120 s, with 30 s unchanged and 90 s ideally divisible. All workers are reserved continuously for the duration. The table supplies additional nonoverlapping overhead. Hypothetical cost is ₹0.02 per worker-second. Assume the same input and required output; actual correctness has not been independently demonstrated.

| Workers | Incremental overhead (s) |
|---:|---:|
| 1 | 0 |
| 2 | 3 |
| 4 | 7.5 |
| 8 | 20 |

**Tasks:** calculate ideal and overhead-aware durations, speedups, allocated worker-seconds, costs and parallel efficiencies. The timing requirement is at most 65 s and the modeled cost budget is ₹5 per job. Find any option meeting both. Compare the 4- and 8-worker options. State a separate correctness gate before approving an actual deployment.

**Worked check:** The unaffected fraction is `30/120 = 0.25`. The ideal limit is 4×. Candidate durations with no overhead are 120, 75, 52.5 and 41.25 s; with overhead they are 120, 78, 60 and 61.25 s.

| Workers | Elapsed with overhead (s) | Speedup | Efficiency | Allocated worker-s | Cost | Both numeric targets? |
|---:|---:|---:|---:|---:|---:|---|
| 1 | 120 | 1.000× | 100% | 120 | ₹2.40 | No: time |
| 2 | 78 | 1.538× | 76.92% | 156 | ₹3.12 | No: time |
| 4 | 60 | 2.000× | 50% | 240 | ₹4.80 | Yes |
| 8 | 61.25 | 1.959× | 24.49% | 490 | ₹9.80 | No: cost |

For N=4, ideal time = `30+90/4 = 52.5 s`, ideal speedup = `120/52.5 ≈ 2.286×`. With 7.5 s overhead, total = 60 s and speedup = 2×. The 8-worker option saves 11.25 s of ideal processing compared with 4 workers, but adds 12.5 s of extra overhead, making it 1.25 s slower. Four workers satisfy the two numeric requirements under the stated assumptions; no real release or purchase has been authorized. Correctness, actual billing, hardware capacity, reliability and repeatability remain to be verified.

### 11.3 Case C — interpret an incomplete performance report

The following fictional summaries describe an apparently fixed 1,000-document job. The original pipeline has 30 s of serial preparation/finalization and 70 s of processing. The candidate uses four workers. No real system is involved.

| Evidence | Reference | Candidate |
|---|---|---|
| Submitted input records | 1,000 | 1,000 |
| Verified valid output records | 1,000 | UNKNOWN |
| Timing boundary label | Full job completion | Full job completion (not independently checked) |
| Elapsed duration | 100 s | 65 s |
| Attributed preparation/finalization time | 30 s | UNKNOWN |
| Attributed processing duration | 70 s | UNKNOWN |
| Coordination duration | 0 s | UNKNOWN |
| Mean aggregate CPU utilization | 70% | 40% |
| CPU entitlement and per-worker progress | UNKNOWN | UNKNOWN |
| Warmup and cache state | UNKNOWN | UNKNOWN |

**Tasks:** calculate the ideal candidate duration, ideal speedup, ideal limit and apparent candidate duration ratio. Find the gap relative to the ideal model. Explain why a genuine same-job performance improvement is not yet verified. Propose at least two competing hypotheses, each with a predicted observation and a falsifier. Request two safe evidence packages from the appropriate owner. Do not infer an observed overhead from the residual alone.

**Worked check:** `f=0.7`, `s=0.3`. Ideal duration = `30+70/4 = 47.5 s`, ideal speedup = `100/47.5 ≈ 2.105×`, limiting speedup = `1/0.3 ≈ 3.333×`. Apparent duration ratio = `100/65 ≈ 1.538×`, and the candidate is 17.5 s slower than the ideal prediction. The arithmetic is valid for the supplied numbers, but candidate correctness, actual completion and comparability are not established. Report the 17.5 s as a model residual, not a measured overhead.

A plausible explanation is extra coordination, predicting a distinct communication/merge interval; it is weakened if matching nonoverlapping timelines show no additional coordination time. Another is less-than-ideal processing acceleration, predicting slower chunk progress or contention; it is weakened if all processing completes in the expected 17.5 s and the extra elapsed time lies elsewhere. A third explanation is changed scope or workload, predicting missing output or a different timing boundary; verified output equality and matching completed-work scope would weaken it. Low aggregate CPU utilization is not evidence sufficient to rank these causes conclusively.

Request (1) a workload/correctness and timing-boundary validation record from the application owner, including warmup and versions, and (2) aligned stage and worker progress/entitlement summaries from the responsible system owner. Do not access unrelated logs, change quotas, or run tests. Until adequate evidence arrives, mark the mechanism and validated same-job speedup as unresolved.

### 11.4 Required learning evidence

In your private notes, preserve the original case inputs, your calculation table, graph and reasoning. Use a record like this:

```text
Case alias:
Workload definition / correctness requirement:
Baseline and candidate timing boundaries:
Evidence label / input origin:
Baseline elapsed time and unaffected/accelerated durations:
Accelerated fraction and assumed improvement factor:
Ideal prediction / stated assumptions:
Additional nonoverlapping overhead (if supplied):
Calculated speedup / time reduction / allocated resource-time / cost:
Observed or supplied candidate evidence:
Model gap and evidence limitations:
Competing hypotheses / predicted evidence / falsifiers:
Safe next evidence request or escalation:
Independent correction and recheck:
```

Completion requires all three cases, a legible graph with units and a marked limiting value, correct calculations, clear evidence labels and at least two falsifiable hypotheses in Case C. A paper result demonstrates model use, not live system tuning. No machine observation is required.

## 12. Independent practice and common misconceptions

Attempt the exercises without reading the answers. State the baseline, time unit, assumptions, work definition and evidence label for every calculation. Assume fictional supplied values, matched work and correctness for calculation-only questions unless stated otherwise.

### 12.1 Independent exercises

1. A job takes 150 s before and 60 s after improvement. Calculate speedup, time saved and percentage reduction.
2. A baseline takes 600 ms and a candidate 0.15 s. Convert units and calculate speedup and reduction.
3. A 90 s baseline becomes 108 s. Calculate speedup and explain whether it improved.
4. A 200 s job spends 50 s in serial preparation and 150 s in perfectly divisible processing. Calculate f, s, ideal duration and speedup with 5 workers.
5. For Exercise 4, calculate the limiting speedup and the time reduction at that mathematical limit. Can finite N attain it under the assumptions?
6. A 160 s job has 40 s unaffected. Compute ideal durations and speedups for 2, 4 and 8 workers. How much additional time does each doubling save?
7. A 100 ms request has 10 ms of serialization and 90 ms unchanged. Serialization becomes 5× faster. Calculate the new duration and system speedup.
8. A 90 s job has three nonoverlapping stages: input 30 s, compute 45 s and output 15 s. Input improves 2× and compute 3×. Output is unchanged. Calculate new elapsed duration and speedup.
9. A 100 s job has 25 s unaffected and 75 s accelerated by a factor of 2.5, with no extra overhead. Compute the duration and speedup. Is the factor necessarily a worker count?
10. A 100 s baseline is 90% parallelizable; four ideal workers add 8 s of nonoverlapping overhead. Calculate ideal and overhead-aware durations, speedups and time reduction with overhead.
11. Two workers each wait simultaneously at a barrier for 6 s during an otherwise nonoverlapping interval. Calculate added elapsed delay and total allocated waiting worker-seconds. Why must they not be added interchangeably to job duration?
12. For a 100 s job with 20 s serial, find the smallest integer number of ideal workers to meet a 32 s target. What happens if each multi-worker candidate has 3 s of extra nonoverlapping overhead? Treat overhead as constant for all N≥2 in this model.
13. Eight reserved workers finish a fixed job in 30 s, compared with a one-worker baseline of 100 s. At a fictional rate of ₹0.015/worker-second, compute each cost, candidate speedup and parallel efficiency. Is the candidate cheaper?
14. Six independent internally sequential jobs each require 20 s of service. Compare one worker versus three identical workers with no overhead. Calculate total batch time, batch throughput and per-job service time in each case. Assume all jobs are initially ready.
15. A fixed job has 30 s serial and 70 s processing. Four ideal workers predict 47.5 s, but a supplied candidate completes in 42 s. Give at least three explanations to check before claiming a model violation or improvement.
16. A report says “GPU kernel latency decreased from 100 ms to 25 ms, so the application is 4× faster.” The full baseline request was 200 ms, including the 100 ms kernel, with other stages unchanged and nonoverlapping. Calculate the ideal end-to-end prediction. What evidence remains necessary?
17. A candidate uses four workers, finishes in 48 s versus 100 s baseline, and returns 90 valid records rather than the baseline's 100. Calculate the raw duration ratio. Explain why it is not a validated fixed-workload speedup. What additional output and timing information would you need?
18. A synthetic report claims a 20 s model gap proves memory bandwidth saturation because CPU utilization is only 35%. Write two alternative hypotheses, one falsifier for each and two safe evidence requests. Explain what remains UNKNOWN.

### 12.2 Answer key and reasoning

1. `150/60 = 2.5×`; `150−60 = 90 s`; `90/150 = 60%`.
2. `0.15 s = 150 ms`; `600/150 = 4×`; reduction `450/600 = 75%`.
3. `90/108 = 0.8333×`. Duration increased by 18 s or 20% relative to baseline; it slowed down.
4. `f = 150/200 = 0.75`; `s=0.25`; `T = 50+150/5 = 80 s`; `S=200/80=2.5×`.
5. `S_limit=1/0.25=4×`; duration tends to 50 s and time reduction tends to 75%. With positive parallel work and finite N, the limit is not attained exactly.
6. Times `40+120/2=100 s`, `40+120/4=70 s`, `40+120/8=55 s`; speedups `1.6×`, `2.2857×`, `2.9091×`. Additional savings from 1→2, 2→4 and 4→8 are 60, 30 and 15 s respectively.
7. New duration `90+10/5=92 ms`; speedup `100/92≈1.087×`; reduction 8%.
8. `30/2+45/3+15=45 s`; `90/45=2×`; reduction 50%.
9. `25+75/2.5=55 s`; `100/55≈1.818×`. A general component acceleration factor need not be an integer or represent a worker count.
10. Ideal `10+90/4=32.5 s`, `100/32.5≈3.077×`; with overhead `40.5 s`, `100/40.5≈2.469×`; reduction 59.5%.
11. Elapsed overhead = 6 s; total allocated waiting time = `2×6=12 worker-s`. Simultaneous waits occupy the same elapsed interval. The aggregate wait is a different resource accounting quantity.
12. No overhead: `20+80/N≤32`, so `N≥80/12≈6.667`; choose 7, giving ≈31.429 s. With 3 s overhead: `23+80/N≤32`, so `N≥80/9≈8.889`; choose 9, giving ≈31.889 s. Eight gives 33 s. These are model-only lower-bound worker choices under the supplied assumptions.
13. Baseline cost `100×0.015=₹1.50`; candidate `8×30×0.015=₹3.60`; speedup `100/30≈3.333×`; efficiency `(100/30)/8≈41.67%`. Candidate costs more by ₹2.10.
14. One worker completes 6 jobs in `6×20=120 s`, throughput `6/120=0.05 jobs/s`; three workers need two waves of 20 s, total 40 s, throughput `6/40=0.15 jobs/s`. Service time remains 20 s for each job. Queueing and response times can change.
15. Possible changes include a shorter unaffected phase, increased cache capacity or locality changing effective processing speed, a different algorithm/input or incorrect output, different clock conditions, or a timer that excludes completion. Request matched workload/output and stage timing evidence. The simple model's 47.5 s is conditional, not an unconditional physical lower bound.
16. `100 ms + 25 ms = 125 ms`; ideal end-to-end speedup `200/125=1.6×` and time reduction 37.5%. Need evidence that full request timing includes completed work, unchanged input and correctness, other stages actually remain 100 ms, and no new overhead is introduced.
17. Raw duration ratio `100/48≈2.083×`. The candidate has not demonstrated the same completed work. Require the same 100 valid records (or another explicitly matched contract), including the time needed to finish, and consistent timing and environment. Do not silently count missing records as successful work.
18. Example hypotheses: synchronization adds a distinct elapsed wait (weakened by a matching timeline with no additional wait); uneven work delays the last required chunk (weakened by matched completion times with the gap elsewhere). Request per-stage and per-worker timing with identical workload/quality and relevant scoped resource telemetry from authorized owners. Actual memory bandwidth use, cause of the model gap, and any validated bottleneck remain UNKNOWN. CPU utilization alone proves neither bandwidth saturation nor idle efficiency.

### 12.3 Misconception review

| Statement | Correct interpretation |
|---|---|
| A fourfold speedup saves 400% of time. | It leaves one quarter of baseline time and saves 75%. |
| Four workers guarantee fourfold end-to-end acceleration. | Only perfectly parallelizable fixed work with no overhead has that ideal behavior. |
| The serial fraction equals the proportion of sequential source lines. | Use the fraction of baseline elapsed time unaffected by the intervention. |
| The 5× theoretical limit means five workers deliver 5× speedup. | With a positive unchanged fraction, the limiting value is approached as acceleration grows. |
| Additional workers can never slow a job. | Coordination, contention or changing resource conditions can offset benefits. |
| Parallel efficiency is the same as CPU utilization. | It compares speedup with ideal worker scaling; CPU utilization is scoped activity. |
| Faster execution always costs less. | Continuous reservation and billing can increase total resource-seconds. |
| A model residual proves one resource is faulty. | It motivates investigation of competing explanations and model assumptions. |
| Higher throughput proves every request is faster. | Throughput measures work rate; individual service time and response latency are distinct. |

## 13. Learning outcomes, mastery verification and revision

### 13.1 Closed-book mastery assessment

Complete the following independently. The first question consolidates the roadmap's prescribed example; the remaining questions test transfer to new inputs and reasoning. Use a calculator for arithmetic only.

1. For a 120 s baseline with 25% unaffected and the rest 4× faster, compute unaffected and affected times, ideal duration, ideal speedup and limit. Then add 7.5 s of nonoverlapping overhead and compute the new duration and speedup. Explain why unlimited resources are not justified.
2. A job takes 240 ms before and 96 ms after. Calculate speedup, absolute time saved and percentage reduction. Explain the difference between speedup and time reduction.
3. For `T₁=160 s`, `f=0.875` and N=8 ideal workers, calculate new duration, speedup, limit and parallel efficiency.
4. Draw a two-part dependency timeline for an 80 s job with 20 s serial and 60 s equally divisible. Show the one-worker case and three ideal workers; calculate both times and speedup. Identify what must be true for the division to be valid.
5. A 200 s job has 50 s unaffected and 150 s parallelizable. Four workers add 12.5 s of overhead. Calculate ideal and overhead-aware times and the gap; explain why the overhead term must represent nonoverlapping elapsed time.
6. Using Question 5, assume a fictional rate of ₹0.01 per reserved worker-second. Compute baseline and candidate allocated worker-time, costs and candidate speedup. If the deadline is 110 s and budget ₹4.50, does the candidate satisfy both numerical gates?
7. A 400 ms request has a 100 ms component that improves 10×. Calculate ideal end-to-end time, speedup and limiting speedup for that component alone.
8. Four internally sequential independent jobs take 30 s each. Compare one versus two workers with no overhead. Calculate total batch time and throughput; explain whether individual service time changed.
9. A supplied 100 s reference has 20 s unaffected. A four-worker candidate appears to finish in 30 s, faster than the 40 s model prediction. State two possible changed assumptions and the evidence needed before reporting genuine improvement.
10. A shared managed system is already slow and hot; a mentor suggests running a large parallel stress test and changing CPU quotas to identify the serial fraction. Explain the safe alternative, and identify two kinds of evidence needed to justify a speedup claim.

### 13.2 Mastery answer guidance

1. Unaffected `0.25×120=30 s`; affected 90 s; ideal `30+90/4=52.5 s`; speedup `120/52.5≈2.286×`; limit `4×`. With overhead `52.5+7.5=60 s`, speedup `2×`. Extra workers cannot remove the unaffected time under the assumptions, and may increase overhead and cost.
2. `240/96=2.5×`; `144 ms`; `144/240=60%` reduction. The ratio is dimensionless while the reduction is relative time saved expressed as a percentage.
3. Unaffected `20 s`; parallelizable `140 s`; ideal duration `20+140/8=37.5 s`; speedup `160/37.5≈4.267×`; limit `8×`; efficiency `(160/37.5)/8≈53.33%`.
4. One worker: 20 s serial plus 60 s work = 80 s. Three ideal workers: 20 s serial plus 20 s concurrent work = 40 s; speedup 2×. The required processing must be divisible, independent enough to execute concurrently, balanced, with sufficient resources, unchanged output and no extra overhead in the ideal model.
5. Ideal `50+150/4=87.5 s`; with overhead `100 s`; gap `12.5 s`. Concurrent waiting or activity is not additive unless it increases the declared elapsed interval by that amount.
6. Baseline `200 worker-s`, cost ₹2.00. Candidate `4×100=400 worker-s`, cost ₹4.00, speedup `200/100=2×`. Both numeric gates pass, but real correctness and safety still require evidence.
7. Other stages 300 ms; component new time 10 ms; total 310 ms; speedup `400/310≈1.290×`; limit `400/300≈1.333×`.
8. One worker: `4×30=120 s`, `4/120≈0.03333 jobs/s`. Two workers: two waves, `60 s`, `4/60≈0.06667 jobs/s`. Service time remains 30 s; queue delay may change.
9. Examples: unaffected duration shrank, improved cache locality reduced the actual processing duration, baseline algorithm or scope differed, timer did not wait for completion. Request attributed nonoverlapping stage durations, matched input/output validation, complete timing boundary and relevant environment metadata. The supplied ratio alone does not establish a model violation.
10. Stop the optional activity and escalate to the authorized owner; do not change quotas or generate stress. Use the supplied fixed-job cases on paper. Require a verified comparable workload/output contract and aligned elapsed-time evidence with the actual worker configuration and stated timing boundary. A safe paper exercise does not demonstrate live hardware performance.

### 13.3 Mastery gate and remediation

A suggested lesson-level checkpoint is at least 8 of 10 questions correct on first attempt, followed by correction and independent re-verification of **all** incorrect answers. A question counts as correct only if its calculations, units and interpretation are all sound. Complete all three guided cases, explain the ideal scaling graph aloud, and demonstrate safe evidence handling. Do not mark mastery if the learner cannot distinguish a model from a measurement, changes the workload silently, fabricates evidence, or proposes unsafe interventions.

| Gap | Revisit and demonstrate |
|---|---|
| Ratio or percentage errors | Section 2; recompute Exercises 1–3 with different inputs. |
| Confusing serial and accelerated fractions | Sections 3–4; draw dependencies and derive the normalized formula. |
| Misreading theoretical limits | Section 5; calculate a new table and identify its asymptote. |
| Double-counting overhead | Section 6; distinguish elapsed delay and cumulative waits. |
| Wrong optimization priority | Section 7; compare two stage improvements with fixed work. |
| Cost or efficiency errors | Section 8; calculate allocated worker-time and separate it from utilization. |
| Confusing latency and throughput | Section 9; compare a fixed job with a batch of independent jobs. |
| Unsupported diagnosis or unsafe action | Sections 10–11; rewrite hypotheses, evidence and escalation boundary. |

Record the first attempt, corrections, final independent recheck and remaining uncertainty in `learning-notes.md`. No completion is asserted merely by reading this lesson.

### 13.4 Formula revision sheet

The following equations assume valid positive durations and matched work; declare the model and units before use.

| Quantity | Formula | Interpretation / restriction |
|---|---|---|
| Speedup | S = T_old / T_new | Ratio of matched elapsed durations; no time unit. |
| Time saved | ΔT = T_old − T_new | Absolute duration difference. |
| Time reduction | R = 100(1 − T_new/T_old)% | Relative to baseline; can be negative. |
| Accelerated fraction | f = T_a / T₁ | Baseline nonoverlapping elapsed-time fraction. |
| Unaffected fraction | s = 1 − f | Positive unchanged time determines finite ideal limit. |
| Ideal candidate duration | T_N = T₁[(1−f)+f/N] | Fixed workload; only affected duration divided by N. |
| Ideal Amdahl speedup | S_N = 1/[(1−f)+f/N] | N is effective acceleration; ideal worker count only under ideal scaling. |
| Limiting speedup | S_limit = 1/(1−f) | f < 1, no extra overhead; f=1 has no finite ideal limit. |
| Overhead-aware duration | T_N,H = T₁[(1−f)+f/N]+H(N) | Incremental nonoverlapping elapsed overhead. |
| Parallel efficiency | E = S_N/N | N comparable workers relative to one-worker baseline, not utilization. |
| Allocated worker-time | A = N×T | Constant N reserved throughout elapsed interval T. |
| Hypothetical job cost | C = A×r | Uniform fictional rate r per worker-time unit; actual billing may differ. |
| Throughput | Q = completed work/T | Population, interval and correctness must be stated. |

Final reasoning check: before purchasing hardware or optimizing a component, ask how much of the current end-to-end time it can affect, what acceleration is actually feasible, how much overhead it introduces, whether correctness is preserved, and what evidence supports the prediction. The answer should be a defensible engineering decision, not a claim based solely on the number of processors.

### 13.5 Next lesson boundary

The next theoretical lesson is `11-benchmark-baselines-warmup-repeatability-and-variation.md`. It will develop how to collect reliable, comparable timings and preserve variation. For now, use the supplied examples and clearly label modeled values. Advanced statistical inference, distributed performance models, Gustafson scaling, profiler-based optimization and production capacity planning are deferred.

**End of Lesson 10.**
