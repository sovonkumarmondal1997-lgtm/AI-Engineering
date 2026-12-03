# 09 — Compute versus Memory Bandwidth Limits: Roofline Intuition

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C06-System Performance Engineering and Integrated Assessment/`  
**Module:** `17-System-Performance-Measurement-and-Troubleshooting/`  
**Lesson:** `09-compute-versus-memory-bandwidth-limits-roofline-intuition.md`

## 1. Learning objectives and prerequisite readiness

Imagine two fictional processors. One can perform twice as much floating-point arithmetic per second as the other. Both can move data from main memory at the same maximum sustainable rate. Will the faster arithmetic processor necessarily complete every calculation twice as quickly?

No. A processor needs operands before it can calculate results. If the memory system cannot supply the required data quickly enough, extra arithmetic capacity may have little benefit. Conversely, if the processor already has sufficient access to its operands but cannot execute arithmetic any faster, greater memory bandwidth may not help.

The **Roofline performance model** provides a simple mathematical and visual framework for reasoning about these two constraints together. It describes an upper performance envelope, not a guarantee of measured performance. The model is particularly useful for understanding numerical computing, machine learning and AI accelerators, where processing and moving data both consume resources.

In this lesson, you will learn to:

- Distinguish compute throughput, memory bandwidth, memory capacity and memory access latency.
- Identify a specific memory-traffic boundary before calculating operational intensity.
- Calculate the number of floating-point operations per byte moved across that boundary.
- Derive compute and bandwidth ceilings using matching units and arithmetic conventions.
- Calculate the ridge point and construct a simple linear Roofline graph.
- Interpret the sloped and horizontal regions and distinguish a modeled constraint from a confirmed bottleneck.
- Explain the effect of reuse, locality, memory traffic and precision on operational intensity.
- Compare modeled hardware and workload changes without equating upper bounds with actual speedup.
- Interpret supplied achieved-performance figures, identify missing evidence and propose safe diagnostic checks.
- Apply these concepts to data processing, numerical workloads and AI inference at an introductory level.

### 1.1 Prerequisite checkpoint

Review Modules 04 (CPU organization and instruction execution), 05 (memory architecture and hierarchy) and 16 (GPU and AI accelerator architecture). Lessons 02, 03 and 08 are particularly important here. Lesson 05 provides additional context for capacity pressure, and Lesson 07 introduces accelerator activity and bandwidth.

| Check | Expected understanding |
|---|---|
| What is a FLOP? | One floating-point arithmetic operation under a declared counting convention. |
| What is GFLOP/s? | One billion floating-point operations per second. |
| What is a byte? | Eight bits. |
| How many bytes are in 1 GB and 1 GiB? | 1,000,000,000 and 1,073,741,824 respectively. |
| What does bandwidth measure? | The quantity of data transferred per unit time at a named boundary. |
| Why is cache useful? | It can satisfy accesses closer to the execution units, reducing traffic to more distant memory. |
| How do capacity and bandwidth differ? | Capacity describes how much data can be held; bandwidth describes how quickly it can move. |
| What is the rate for 6 billion operations completed in 0.03 s? | 200 GFLOP/s, assuming a consistent count and completed-work timing. |

If any answer is unfamiliar, revisit the corresponding prerequisite before continuing. No advanced mathematics, coding, GPU access, profiler, cloud account or new software is required. Multiplication, division, comparison and basic graph reading are sufficient.

### 1.2 Study progression and evidence convention

First understand the hardware constraints, then count work and traffic, derive the model, draw the graph and interpret worked cases. Finally perform the guided paper exercise, independent practice and mastery assessment.

All fictional machine profiles and supplied workload observations in this lesson are **SUPPLIED-SYNTHETIC**. Arithmetic derived from them is **CALCULATED**, and inherits their fictional status. Estimates based on assumed byte traffic or execution conditions are **ESTIMATED**. A manufacturer-published value is a **SPECIFICATION**, not an observed result. Actual authorized measurements would be **OBSERVED**; missing quantities are **UNKNOWN**, never silently zero.

A fictional machine with a stated sustainable bandwidth is not a claim that a benchmark was run. All arithmetic uses decimal GB, GFLOP/s and TFLOP/s unless explicitly identified otherwise. The main examples assume matched dense floating-point work, with one multiply and one add counted separately (an FMA counts as two operations where applicable). Different conventions must be explicitly reconciled before comparison.

## 2. Compute throughput and memory bandwidth fundamentals

### 2.1 Two necessary activities

Consider an application that calculates a new value from two input values. It must obtain the values, execute the arithmetic and make the result available to its consumer. On real machines the operations can overlap and data can stay in registers or caches; it is not necessary for every arithmetic instruction to access main memory.

```text
                      CPU or GPU execution units
                    +---------------------------+
                    | registers -> arithmetic   |
                    |      ^          |          |
                    |      +-- result-+          |
                    +-----------^---------------+
                                |
                         nearby cache(s)
                                ^
                                | reads / writes
                ================|================
                  selected memory-traffic boundary
                ================|================
                                v
                     main memory (DRAM)
```

Conceptual diagram only. Real memory systems include controllers, multiple cache levels, parallel channels and other pathways. A discrete GPU has its own device-memory hierarchy; a transfer between CPU and GPU is a different boundary from a transfer between device memory and GPU caches. Unified-memory architectures may arrange physical resources differently. The principle is to name the path being analyzed rather than assume every system has the diagram's exact layout.

**Compute throughput** measures arithmetic work per time, for example 200 GFLOP/s. It depends on the arithmetic hardware, execution path, frequency, precision and instruction mix. **Memory bandwidth** measures bytes transferred per time, for example 50 GB/s, at a particular boundary. It depends on the memory technology, controllers, access patterns, concurrency, data direction and operating conditions.

An analogy: a kitchen has cooks and a supply counter. More cooks can increase the rate of preparing meals, but only when ingredients and work are available. A faster supply counter helps only if ingredient delivery is constraining the preparation rate. Reusing ingredients already at a workstation reduces trips to the counter. The analogy stops there: computers have parallel transfers, caches and dependencies that do not map exactly to human work.

### 2.2 Memory capacity is not bandwidth or latency

| Property | Question answered | Example unit | Possible symptom when constrained |
|---|---|---|---|
| Capacity | How much data can be stored? | GiB | Working set cannot fit, reclaim or allocation failure. |
| Bandwidth | How many bytes can move per second? | GB/s | Many transfers compete for a limited sustained transfer rate. |
| Latency | How long does one access take? | ns | Dependent operations wait for a response even with little aggregate traffic. |
| Compute throughput | How many arithmetic operations can execute per second? | GFLOP/s | Arithmetic pipelines cannot supply additional execution throughput. |

An accelerator may have sufficient free device memory yet have a bandwidth-limited kernel. Another application may have low memory bandwidth utilization but spend much of its time waiting for dependent reads. A third may fail allocation because of capacity without ever reaching either throughput ceiling.

The simple Roofline model addresses the arithmetic and bandwidth throughput constraints, not all possible memory problems. It does not directly model allocation failure, memory access latency, storage waits, remote service delays, or end-to-end application queueing.

### 2.3 What is sustainable memory bandwidth?

A hardware specification may describe a nominal transfer capability. In practice, protocol and controller behavior, read/write mix, access pattern, concurrency, shared users and operating conditions can affect the transfer rate achieved. A carefully characterized sustained bandwidth is a more relevant reference for a Roofline of a particular configuration than an unrelated maximum advertised rate.

For this lesson assume a fictional platform **Machine A** with:

| Quantity | Supplied value |
|---|---:|
| Dense arithmetic peak, relevant precision | 200 GFLOP/s |
| Sustainable aggregate read-plus-write bandwidth at the selected DRAM boundary | 50 GB/s |
| RAM capacity | Not needed for the basic model |
| Actual workload throughput | UNKNOWN unless supplied |

The two rates are model inputs. The 50 GB/s reference is assumed applicable to the workload class and direction accounting in the exercises. In real engineering, a bandwidth measured under one workload need not be a rigorous universal upper bound for every other workload. A point above a reference roof may indicate that the reference was too restrictive, not necessarily a hardware impossibility.

### 2.4 Bandwidth and latency can behave differently

Consider two hypothetical memory streams. In an idealized sequential dependent-access stream, one 64-byte transfer takes 100 ns and the next cannot start until it finishes. Its simplified data rate is:

\[
\frac{64\ \text{B}}{100\times10^{-9}\ \text{s}}=640,000,000\ \text{B/s}=0.64\ \text{GB/s}
\]

Even on a machine with 50 GB/s sustainable bandwidth for independent streaming accesses, this dependent stream cannot reach that rate under the stated assumptions. With multiple independent transfers in flight, latency can be overlapped and aggregate bandwidth can rise. This is why a low achieved rate can arise from dependency or access latency rather than saturation of the memory bus. The simplified example is not a real DRAM latency specification or a model of cache-line fetch implementation.

## 3. Operational intensity and memory-traffic accounting

### 3.1 Definition

Operational intensity describes the amount of arithmetic work performed per amount of data moved across a selected memory boundary. For the original DRAM-focused formulation, count traffic between the cache hierarchy and main memory. Modern usage often calls a corresponding quantity arithmetic intensity; always state which bytes are counted rather than relying on the name alone.

Let:

- $W$ = floating-point operation count for a defined workload (FLOP).
- $D$ = total data traffic across the named memory boundary (B), including relevant reads and writes during the same workload scope.
- $I$ = operational intensity (FLOP/B).

\[
I=\frac{W}{D},\qquad D>0
\]

Operational intensity is a ratio of work to traffic, not a rate per second, and not a percentage. It is not the number of floating-point values stored per byte. It can vary between different implementations of the same mathematical algorithm, machines, dataset sizes and cache states.

### 3.2 Worked example — four billion operations

Suppose the supplied traffic for a fictional computation is 2 billion bytes at the selected DRAM boundary, and its matching arithmetic count is 4 billion FLOPs.

**Purpose:** determine how much arithmetic work is performed per byte moved.

\[
I=\frac{4\times10^9\ \text{FLOP}}{2\times10^9\ \text{B}}=2\ \text{FLOP/B}
\]

Interpretation: on average, the workload performs two arithmetic operations per byte of the traffic counted. This does not mean each individual byte causes exactly two arithmetic instructions. The numerator and denominator are aggregate totals.

**Assumptions:** operation count, read/write traffic, device, computation region and time window refer to the same work. If the byte figure were only file size, this result would be an estimate requiring further justification rather than an established DRAM intensity.

### 3.3 Count reads and writes consistently

The following are idealized traffic exercises using 32-bit floating-point elements (4 B each). Assume all input and output arrays are distinct; each specified input is read exactly once from the selected memory and each output is written exactly once to it. Ignore cache-line padding, write allocation, metadata, extra passes and other traffic unless explicitly supplied. These are logical estimates under a simplifying traffic assumption, not observed memory-counter results.

**Example A — scale a vector.** For 1,000 elements, compute `y[i] = 2.0 × x[i]`. Count one multiplication per element. Assume the scalar multiplier is already available and no extra traffic is charged for it.

- Work = 1,000 FLOP.
- Input traffic = 1,000 × 4 B = 4,000 B.
- Output traffic = 4,000 B.
- Total traffic = 8,000 B.
- Intensity = 1,000/8,000 = 0.125 FLOP/B.

**Example B — add two vectors.** For 1,000 elements, compute `z[i] = x[i] + y[i]`.

- Work = 1,000 FLOP.
- Read traffic = 2 × 1,000 × 4 B = 8,000 B.
- Write traffic = 1,000 × 4 B = 4,000 B.
- Total traffic = 12,000 B.
- Intensity = 1,000/12,000 ≈ 0.08333 FLOP/B.

The second workload reads two input arrays per output and performs only one arithmetic operation. Its estimated intensity is lower. More bytes must be moved per arithmetic operation. If actual traffic differs because of caching, store behavior, overfetch or temporary arrays, recalculate using that traffic.

### 3.4 Dataset size versus traffic

Suppose a 100 MB input is processed three times, and a separate 100 MB result is written once.

| Assumed boundary behavior | Read traffic | Write traffic | Total |
|---|---:|---:|---:|
| Every pass rereads input from DRAM | 300 MB | 100 MB | 400 MB |
| Input retained after first read | 100 MB | 100 MB | 200 MB |

With the same supplied 800 million FLOPs in each case, the first intensity is 0.8 GFLOP / 0.4 GB = 2 FLOP/B. The second is 0.8 GFLOP / 0.2 GB = 4 FLOP/B. The logical input size is 100 MB in both cases. The assumptions about traffic are different. Retaining the full input near execution units is a hypothetical condition, not a claim that a particular cache can hold 100 MB.

```text
Without reuse:   DRAM -> input -> compute pass 1
                 DRAM -> input -> compute pass 2
                 DRAM -> input -> compute pass 3
                                  -> DRAM result

With reuse:      DRAM -> input retained near compute
                         |-> pass 1
                         |-> pass 2
                         +-> pass 3 -> DRAM result
```

The actual processor may combine, split or overlap transfers. A real traffic count can exceed the logical payload because of data granularity, eviction and write behavior; it may also be smaller than repeated logical accesses when data is reused. Do not assume the input file size is the total traffic, or add resident memory occupancy to transferred bytes. An application with 8 GiB allocated does not necessarily transfer 8 GiB in each execution.

### 3.5 Unknown or zero traffic

If $D$ is unknown, $I$ is unknown. A zero reported counter may reflect a truly cache-resident phase, an unsupported event, an incomplete window or a measurement error. If $D=0$, the finite ratio $W/D$ is undefined; do not enter zero intensity or divide by zero. Choose a relevant memory boundary, investigate the evidence or state that the selected intensity cannot be computed. If $W=0$ and $D>0$, floating-point intensity is zero. Copying data or performing integer work can still take time even though a floating-point throughput metric says little about useful work. Such a workload needs an appropriate alternative performance metric; that is outside the assessed model here.

## 4. Deriving the two performance ceilings

### 4.1 The compute ceiling

Let $P_{peak}$ be the relevant peak arithmetic throughput, in FLOP/s. For fixed arithmetic work $W$ and completed-work duration $t>0$, the achieved rate is:

\[
P_{achieved}=\frac{W}{t}
\]

If the stated compute reference is a valid upper limit for this execution path and convention:

\[
P_{achieved}\leq P_{peak}
\]

For Machine A the relevant peak is 200 GFLOP/s. No point should exceed that limit if the assumed bound, counting convention and measurement are valid. A peak for sparse FP16 matrix operations is not automatically available to dense FP32 vector work. Refer to Lesson 08 for precision and FMA counting.

### 4.2 The memory-bandwidth ceiling

Let $B$ denote the reference sustainable bandwidth in bytes/s at the same boundary used to count $D$. (The symbol $B$ denotes bandwidth in formulas; the unit B denotes bytes.) The achieved average traffic rate is $D/t$.

The arithmetic rate can be written as:

\[
\frac{W}{t}=\frac{W}{D}\times\frac{D}{t}=I\times\frac{D}{t}
\]

If $D/t\leq B$ for the modeled conditions, then:

\[
P_{achieved}\leq B\times I
\]

The unit cancellation makes the reason clear:

\[
\frac{\text{bytes}}{\text{s}}\times\frac{\text{FLOP}}{\text{byte}}=\frac{\text{FLOP}}{\text{s}}
\]

For Machine A and a workload with $I=2$ FLOP/B:

\[
B I=50\times10^9\ \text{B/s}\times2\ \text{FLOP/B}=100\times10^9\ \text{FLOP/s}=100\ \text{GFLOP/s}
\]

This is not a direct measurement of arithmetic execution. It says that at the modeled transfer ceiling, supplying this workload's required traffic can support at most 100 GFLOP/s. It is below the arithmetic hardware's 200 GFLOP/s peak.

### 4.3 The combined Roofline bound

Both constraints must hold, so take the smaller one:

\[
\boxed{P_{roof}=\min(P_{peak},\ B I)}
\]

Here $P_{roof}$ is the modeled ceiling, not necessarily the rate attainable in a specific execution. For Machine A at $I=2$:

\[
P_{roof}=\min(200,100)=100\ \text{GFLOP/s}
\]

The bandwidth ceiling is tighter. The actual workload could achieve 100, 60, 30 or a much lower rate while remaining consistent with this upper envelope. Merely knowing the bound does not provide the achieved rate.

| Operational intensity (FLOP/B) | Memory-feed ceiling (GFLOP/s) | Compute ceiling (GFLOP/s) | Combined roof (GFLOP/s) | Tighter modeled roof |
|---:|---:|---:|---:|---|
| 0.5 | 25 | 200 | 25 | Bandwidth |
| 1 | 50 | 200 | 50 | Bandwidth |
| 2 | 100 | 200 | 100 | Bandwidth |
| 3 | 150 | 200 | 150 | Bandwidth |
| 4 | 200 | 200 | 200 | Equal |
| 6 | 300 | 200 | 200 | Compute |
| 8 | 400 | 200 | 200 | Compute |

The 400 GFLOP/s memory-feed ceiling at intensity 8 does not mean the machine can actually execute 400 GFLOP/s. The compute ceiling still applies. Conversely, at intensity 0.5, the compute capacity may be much greater than the bandwidth-supported rate. Increasing the wrong ceiling need not improve the combined bound.

### 4.4 Time-based intuition (optional foundation)

For positive work and traffic, the compute time cannot be less than $W/P_{peak}$ under the model, and the memory time cannot be less than $D/B$. Because activities may overlap, a lower bound on the total time is the larger of those two minima:

\[
t\geq \max\left(\frac{W}{P_{peak}},\frac{D}{B}\right)
\]

For $W=4$ billion FLOPs, $D=2$ billion B, $P_{peak}=200$ GFLOP/s and $B=50$ GB/s:

- Compute time lower bound = 4/200 s = 0.02 s = 20 ms.
- Transfer time lower bound = 2/50 s = 0.04 s = 40 ms.
- Combined time lower bound = max(20,40) ms = 40 ms.
- Rate upper bound = 4 GFLOP / 0.04 s = 100 GFLOP/s.

If the two idealized phases are strictly sequential and each reaches its reference rate, their sum is 60 ms, yielding about 66.67 GFLOP/s. That is a separate hypothetical execution schedule, not a universal prediction. Overlap may be partial and additional overhead can extend duration. Never assume either perfect overlap or complete serialization without evidence.

## 5. The ridge point and the Roofline graph

### 5.1 Calculate the ridge point

At the ridge point the two ceilings are equal. The minimum intensity necessary for memory traffic to support the modeled compute peak is:

\[
B I_{ridge}=P_{peak}
\]

\[
\boxed{I_{ridge}=\frac{P_{peak}}{B}}
\]

The ridge point is measured in FLOP/B, not GFLOP/s or GB/s. Substituting Machine A's rates:

\[
I_{ridge}=\frac{200\ \text{GFLOP/s}}{50\ \text{GB/s}}=4\ \text{FLOP/B}
\]

Interpretation: below four FLOPs per byte, the bandwidth roof is lower; above four, the compute roof is lower. At four, they intersect. The ridge is a property of the chosen compute and memory reference rates, not a separate measurement of the application. A different precision, device configuration or memory level may change it.

### 5.2 Draw the graph on paper

- Horizontal axis: operational intensity in FLOP/B.
- Vertical axis: arithmetic throughput in GFLOP/s.
- Draw a line from (0,0) through (1,50), (2,100), (3,150) to (4,200).
- Extend a horizontal line from (4,200) to (8,200).
- Label the ridge at (4,200). Mark the supplied workload with intensity 2 and achieved rate 30 at (2,30).

```text
Arithmetic throughput (GFLOP/s)
200 |                R---------------*
175 |              /
150 |            *
125 |          /
100 |        *
 75 |      /
 50 |    *
 25 |  /     x
  0 +*---+---+---+---+---+---+---+---+--> intensity (FLOP/B)
     0   1   2   3   4   5   6   7   8
     bandwidth roof   |    compute roof
```

Original schematic teaching graph, not a measured benchmark. R marks the ridge (4,200); x marks the supplied achieved point (2,30), rounded to the nearest 25 GFLOP/s row solely for this fixed-width illustration. Use the coordinates and table for exact values. On paper use equal physical spacing for equal additive steps on each axis and place the achieved point at 30, not 25. The graph is linear, with a vertical axis range of 0–200 and a horizontal axis range of 0–8. The slope of the rising part is 50 (GFLOP/s)/(FLOP/B), which equals 50 GB/s. It does not depend on the screen's visual angle.

### 5.3 Linear and log-log charts

Professional Roofline charts often use logarithmic axes so that values spanning large ratios are readable. On a log axis, equal spacing denotes equal multiplicative factors (for example 0.5, 1, 2, 4, 8), not equal additive steps. Zero cannot be plotted on a conventional log axis. In this lesson the linear graph is deliberately used so that the arithmetic remains accessible. The underlying equations and intersection do not change. You are not expected to calculate logarithms or construct a hierarchical Roofline chart.

### 5.4 Reading an achieved point

The x-coordinate is the intensity of the actual or supplied workload under the stated counting convention. The y-coordinate is its achieved arithmetic rate. The vertical distance to the roof expresses a gap in arithmetic throughput, not directly time saved, money saved or proof of a specific optimization opportunity.

For the fictional achieved point (2,30): the roof is 100 GFLOP/s. The arithmetic gap is 70 GFLOP/s. The point is on the bandwidth side of the ridge but well below the sloping boundary. We have not established that the memory system is saturated. The graph is a guide to what to investigate next.

## 6. Achieved performance, roof-relative ratios and diagnostic evidence

### 6.1 Two different denominators

A supplied achieved rate of 30 GFLOP/s at $I=2$ on Machine A gives:

\[
\text{Fraction of applicable roof}=\frac{30}{100}=0.30=30\%
\]

\[
\text{Fraction of compute peak}=\frac{30}{200}=0.15=15\%
\]

These percentages answer different questions. The first compares the workload's rate with the tighter modeled bound for its intensity. The second compares it with the maximum reference arithmetic rate, regardless of its required traffic. Neither is GPU engine busy percentage, energy efficiency or service correctness.

A rate of 100 GFLOP/s at the same intensity would be 100% of the modeled roof but only 50% of compute peak. This could be entirely consistent with the memory-feed ceiling. Calling such a workload '50% inefficient' merely because its peak-relative rate is 50% would be misleading.

### 6.2 Infer a matching traffic rate only when quantities match

For positive intensity derived from the same $W,D,t$, the identity $P_{achieved}=I(D/t)$ implies:

\[
B_{achieved}=\frac{P_{achieved}}{I}
\]

At intensity 2 and achieved rate 30 GFLOP/s:

\[
B_{achieved}=\frac{30}{2}=15\ \text{GB/s}
\]

That is 15/50 = 30% of the reference bandwidth. If the workload count and byte count are exact for the same interval, this is the average traffic rate for that interval. If intensity is an estimate based on assumed traffic, the inferred bandwidth is also an estimate. It is not an independent memory-counter observation. It cannot show instantaneous bursts, stalls or the traffic of competing processes.

### 6.3 Three contrasting supplied cases

The following table uses Machine A with matching scope and precision. The supplied achieved rates are fictional; the other columns are calculated.

| Case | Intensity (FLOP/B) | Achieved (GFLOP/s) | Applicable roof (GFLOP/s) | Achieved / roof | Inferred traffic (GB/s) |
|---|---:|---:|---:|---:|---:|
| L: low intensity, near roof | 2 | 95 | 100 | 95% | 47.5 |
| M: low intensity, far below roof | 2 | 30 | 100 | 30% | 15 |
| H: high intensity, near roof | 8 | 180 | 200 | 90% | 22.5 |

Case L is consistent with a bandwidth-throughput constraint under the assumed reference rates. Case H is consistent with an arithmetic-throughput constraint. Both require corroborating evidence before asserting a real causal mechanism. Case M has the same intensity as L but a much smaller achieved rate. It may have dependent accesses, insufficient concurrency, poor use of vector or arithmetic units, contention, overhead, or measurement errors. The graph does not select among those explanations. It is possible for the memory system to be the source of delays without the workload using most of its sustainable bandwidth.

### 6.4 When a point appears above the roof

Suppose a report lists 130 GFLOP/s at intensity 2 on Machine A. Its modeled roof is 100 GFLOP/s, and its implied traffic rate is 65 GB/s. Do not cap the reported rate to 100 or conclude that hardware has broken a physical law. Check:

- Whether the 50 GB/s reference really bounds this traffic mix and scope.
- Whether actual traffic was counted at the stated DRAM boundary, or a different cache level was used.
- Whether decimal versus binary prefixes were mixed.
- Whether the operation count uses the same FMA, precision and sparse/dense convention as the peak.
- Whether the elapsed time includes completion of the corresponding work, rather than only an asynchronous launch.
- Whether the reported work and byte counts refer to the same device, run, interval and computation region.

If the discrepancy remains unresolved, label the comparison invalid or uncertain. The reported observation, if actually collected, should be preserved separately from any interpretation. In this lesson the example is supplied, not observed.

## 7. Data reuse, locality and the effect of changing operational intensity

### 7.1 Why the same work can require less traffic

Data reuse occurs when a value that has already been brought close to the arithmetic units is used again without another transfer across the selected boundary. Temporal locality describes repeated access to the same data within a relatively short period. Spatial locality describes access to nearby locations. Both can help a memory system deliver operands efficiently, although the actual effect depends on the hardware, algorithm and access pattern.

Remember that a cache hit can avoid a DRAM access without avoiding every memory access. If a workload performs the same arithmetic but its data is fetched from DRAM fewer times, its DRAM operational intensity can increase. At a cache-level boundary, the traffic may change by a different amount. Do not interchange these intensities.

Imagine a small private worksheet holding four values. If you need to multiply each value three times, you can consult the worksheet once, retain the values locally and perform all the arithmetic, rather than fetching the worksheet from another room three times. Computers implement a variety of automatic and software-managed reuse mechanisms. This analogy only demonstrates why data movement and arithmetic work need not grow together.

```text
Unreused data (conceptual)          Reused data (conceptual)
DRAM -> A -> operation 1           DRAM -> A retained in cache/registers
DRAM -> A -> operation 2                       |-> operation 1
DRAM -> A -> operation 3                       |-> operation 2
                                               +-> operation 3
```

The output writes and other data are deliberately omitted from this diagram; a quantitative intensity calculation must account for them within its chosen scope. Reuse is not guaranteed just because an algorithm accesses the same element twice. Data can be evicted, invalidated or moved, and a working set can exceed the relevant cache capacity. A larger cache helps only if it actually reduces the traffic or delay relevant to the work.

### 7.2 Worked example — reduce traffic while preserving work

Suppose two implementations produce the same correct output and perform the same 4 billion FLOPs. Implementation X has supplied DRAM traffic of 2 GB. Implementation Y has supplied DRAM traffic of 1 GB because repeated accesses are satisfied closer to execution units. Both run on Machine A (200 GFLOP/s compute peak, 50 GB/s sustainable DRAM bandwidth).

**Purpose:** calculate how the modeled performance ceiling changes as traffic changes.

| Quantity | X | Y |
|---|---:|---:|
| Work (GFLOP) | 4 | 4 |
| DRAM traffic (GB) | 2 | 1 |
| Intensity (FLOP/B) | 2 | 4 |
| Memory-feed ceiling (GFLOP/s) | 100 | 200 |
| Compute ceiling (GFLOP/s) | 200 | 200 |
| Combined roof (GFLOP/s) | 100 | 200 |
| Ideal lower bound on duration (ms) | 40 | 20 |

Calculation for X: $I_X=4/2=2$; $P_{roof,X}=\min(200,50\times2)=100$ GFLOP/s. Duration cannot be less than $4/100=0.04$ s under the model. For Y: $I_Y=4/1=4$; $P_{roof,Y}=\min(200,50\times4)=200$ GFLOP/s. Duration cannot be less than $4/200=0.02$ s.

The combined ceiling doubles. However, the ratio 200/100 = 2 is a **ratio of ceilings**, not a measured speedup. Two lower bounds on elapsed times cannot establish the ratio of actual elapsed times. A slower implementation may have better intensity but worse scheduling, additional synchronization, more overhead or a less effective instruction mix. Validate the output and obtain comparable elapsed times before claiming improvement.

If Y further halves traffic to 0.5 GB while work remains 4 GFLOP, intensity rises to 8 FLOP/B. The memory-feed ceiling is then 400 GFLOP/s, but the combined roof remains 200 GFLOP/s. This illustrates diminishing benefit from additional DRAM traffic reduction once the compute roof is tighter. Real latency or energy benefits may still exist below the roof; they are not determined by this calculation.

### 7.3 Low-reuse streaming versus matrix computation

A streaming vector addition often does little arithmetic for each value moved. Recall Section 3.3: the estimated intensity of the supplied FP32 vector addition is 1/12 FLOP/B. With Machine A's reference bandwidth, its modeled rate is $50/12\approx4.167$ GFLOP/s, assuming the same idealized traffic and reference conditions. This low number does not establish inefficient programming. It reflects the small arithmetic count relative to assumed traffic. Useful results per second or bytes per second may be more meaningful for this task.

Matrix multiplication can reuse the same input elements across multiple output elements. At an introductory level, a square matrix product of two $n\times n$ matrices has approximately $2n^3$ floating-point operations when multiply-add accumulations from zero are counted as two operations (see Lesson 08). If each FP32 input matrix is read from DRAM exactly once and the result matrix is written once, with no extra transfers, the idealized traffic is $3n^2\times4=12n^2$ bytes. Under those explicit assumptions:

\[
I_{ideal}\approx\frac{2n^3}{12n^2}=\frac{n}{6}\ \text{FLOP/B}
\]

For $n=12$, the convention gives $2\times12^3=3,456$ FLOPs. Three matrices contain $3\times12^2\times4=1,728$ B. Intensity is 2 FLOP/B. For $n=24$, the count is 27,648 FLOPs and idealized traffic is 6,912 B, giving 4 FLOP/B.

These are **ESTIMATED** intensities under deliberately simplified traffic assumptions. They do not imply that a real small matrix multiplication crosses DRAM at all on a warm run, or that large matrices can always be held close to compute and read only once. A real implementation may reread matrix blocks, incur write allocation, or transfer temporary buffers. The exact arithmetic count may also differ under a different accumulation convention. To compare a measured kernel with a DRAM roof, use its actual matching traffic rather than this idealized formula.

Matrix blocking (also called tiling in some contexts) means processing manageable groups of elements so that reused values can stay close to the execution units for longer. It is a useful conceptual technique, but writing optimized kernels, choosing tile sizes, and profiling register or cache pressure are outside this lesson's scope. The beginner objective is to recognize why reuse matters.

### 7.4 Precision and traffic changes

In a hypothetical operation, one million FP32 values occupy 4 MB and one million FP16 values occupy 2 MB, before overhead. Smaller representations can reduce transferred bytes when the data is actually represented and moved at that width. If a fixed arithmetic count of 8 million FLOPs is supported by a supplied total traffic of 8 MB in one implementation and 4 MB in another, the estimated intensities are 1 and 2 FLOP/B. These totals already include all counted reads and writes; they are not simply one input array size.

It is not valid to conclude that the second implementation is twice as fast. Precision changes may also change the relevant peak, arithmetic path, conversion costs, data traffic and numerical results. If the required output quality cannot be preserved, the comparison does not demonstrate an acceptable optimization. Always select the appropriate compute reference for each path and evaluate comparable application outcomes.

## 8. Comparing hardware and model assumptions

### 8.1 Three fictional machines

Consider the following supplied model profiles. For this exercise, assume the arithmetic precision, operation-count convention, device scope and traffic boundaries match. Also assume the same operational intensity across machines, solely to isolate the modeled effects of different hardware rates.

| Profile | Compute peak (GFLOP/s) | Sustainable bandwidth (GB/s) | Ridge (FLOP/B) |
|---|---:|---:|---:|
| A — reference | 200 | 50 | 4 |
| C — more compute | 400 | 50 | 8 |
| M — more bandwidth | 200 | 100 | 2 |

These names do not refer to commercial products. No prices or benchmarks are claimed. Calculate the roof for each profile and workload intensity.

| Intensity (FLOP/B) | A roof (GFLOP/s) | C roof (GFLOP/s) | M roof (GFLOP/s) |
|---:|---:|---:|---:|
| 0.5 | 25 | 25 | 50 |
| 1 | 50 | 50 | 100 |
| 2 | 100 | 100 | 200 |
| 4 | 200 | 200 | 200 |
| 6 | 200 | 300 | 200 |
| 8 | 200 | 400 | 200 |
| 12 | 200 | 400 | 200 |

At intensity 2, profile C has twice the arithmetic peak but the same 100 GFLOP/s combined roof as A. Profile M has twice the bandwidth and a 200 GFLOP/s roof. At intensity 8, C can theoretically support 400 GFLOP/s while M's compute peak caps its roof at 200 GFLOP/s. At intensity 4, all three roofs equal 200 GFLOP/s, even though their ridge points differ.

**Engineering conclusion:** the relevance of each resource upgrade depends on the workload. A greater compute peak shifts the ridge right if bandwidth is unchanged; greater bandwidth shifts the ridge left if compute peak is unchanged. Neither upgrade guarantees a speedup. The assumption of equal intensity can be unrealistic: different caches and execution strategies can change actual traffic, and actual throughput also depends on other bottlenecks.

### 8.2 Reading hardware comparisons without overclaiming

Suppose the same correct workload has supplied measured-like durations of 80 ms on A and 65 ms on M. The supplied data are fictional. For equal work, the duration ratio is $80/65\approx1.231\times$ and the time reduction is $(80-65)/80\times100=18.75\%$. This is a calculated comparison of the supplied durations, not a measured real-world result. It is not a 2× speedup merely because the ceiling doubled.

If C and M are considered for an AI workload, first check whether the model fits into the available device memory, the supported precision is acceptable, the complete execution path is compatible, and the actual workload meets latency and correctness requirements. Then gather evidence of operational intensity and achieved performance. The cheaper option per hour may be more expensive per successful job; the faster device on one kernel may not reduce end-to-end latency. A procurement decision requires measured or otherwise validated outcomes, not only a theoretical graph.

### 8.3 Multiple memory boundaries — awareness only

In a modern CPU or GPU, there are multiple levels where data can be transferred. One could construct separate roofs for DRAM and a cache level, using the traffic and bandwidth at each level. For example, a fictional 4 GFLOP workload moves 2 GB at the DRAM boundary and 8 GB at a nearer cache boundary. With DRAM bandwidth 50 GB/s and a supplied cache bandwidth 400 GB/s, its intensity at DRAM is 2 FLOP/B, while at the cache boundary it is 0.5 FLOP/B. The memory-feed ceilings are 100 and 200 GFLOP/s, respectively. With a 200 GFLOP/s compute reference, the smallest modeled constraint is 100 GFLOP/s. The example assumes each reference is valid for its own boundary and the work is consistently scoped.

Do not multiply the DRAM intensity by cache bandwidth. Doing so would give 800 GFLOP/s, but that combines unrelated quantities. A hierarchy-aware analysis requires corresponding data at every level; a beginner need not collect such counters. This lesson assesses only the simple, single-boundary Roofline. Treat this illustration as awareness of why naming the boundary is essential.

## 9. Industry applications and engineering trade-offs

### 9.1 Examples across the engineering curriculum

| Application | Potential constraint to investigate | Evidence that would help |
|---|---|---|
| Streaming numerical transforms | Low arithmetic work per byte | Defined operations, read/write traffic, transfer rate and completed records/s. |
| Dense matrix operations | Arithmetic rate or reuse effectiveness | Matching precision and operation count, traffic boundary, time and output correctness. |
| Data engineering pipelines | Storage, serialization, network or CPU processing, not necessarily DRAM bandwidth | End-to-end stage times, resource metrics and successful records/s. |
| ML training | Arithmetic stages, input preparation, communication, optimizer-state traffic | Separate stage times, examples/s, memory and accelerator evidence. |
| AI model inference | Model data movement, computation, batching, remote wait or queueing | Fixed model and precision, token counts, latency distribution, correctness and resource rates. |
| Cloud and infrastructure engineering | Cost of resources versus delivered work | Successful requests/job duration, cost boundaries, resource entitlement and quality constraints. |

The original Roofline focuses on numerical work at a defined memory boundary. It cannot by itself diagnose a slow network service, explain an out-of-memory failure, or predict the response latency of a distributed application. Use Lessons 01–07 to examine other resources and end-to-end behavior.

### 9.2 Introductory AI inference example

Imagine a language-model service with a preparation phase, an accelerator arithmetic phase, and an output-delivery phase. For a fixed model, prompt, generation policy and required correctness/quality, the arithmetic phase may reuse data differently depending on batch size and execution implementation. Larger batches can sometimes reuse model data across requests and increase arithmetic intensity or achieved throughput. They can also consume more memory, cause queueing or delay the first response. The effect depends on the model, hardware and scheduling.

```text
Requests -> wait / batch -> CPU preparation -> accelerator phase -> response
                                               |              |
                                               |  compute     |
                                               |  + memory    |
                                               +--------------+
                                              Roofline scope
<----------------- end-to-end service scope ------------------>
```

Suppose the accelerator phase has a supplied duration of 40 ms, while preparation and output together take 60 ms with no overlap. The baseline request takes 100 ms. Even if a valid optimization actually halves the accelerator phase to 20 ms, total request duration is 80 ms and speedup is 100/80 = 1.25×. The time reduction is 20%. This is a simple serial model based on supplied times, not an LLM benchmark. Lesson 10 develops this style of reasoning systematically with Amdahl's Law. Do not infer actual phase speedup merely from the Roofline ceiling.

No rule says that token generation is always memory-bandwidth-bound or that prompt processing is always compute-bound. Workload shape, batch size, precision, model architecture, hardware, memory traffic and other overhead determine which constraints matter. Model-level FLOP estimation, kernel profiling, quantization implementation and distributed inference are reserved for later stages.

### 9.3 Trade-offs to remember

- **Reuse versus complexity:** reducing main-memory traffic can require more complicated scheduling and consume cache, registers or temporary buffers. Improvements may be workload-specific.
- **Bandwidth versus capacity:** a wider or faster memory system is not the same as greater storage space. A large device-memory capacity does not guarantee high bandwidth or low latency.
- **More compute versus power:** additional arithmetic capacity can increase energy consumption and cooling requirements; a low-intensity workload may not exploit it.
- **Precision versus quality:** smaller representations may reduce traffic or enable a different execution path, but correctness and accuracy must remain acceptable.
- **Batching versus responsiveness:** more shared work can improve throughput but may increase queue delay and working-set size.
- **Optimization versus maintainability:** changes should be reproducible, correct and supported by evidence. Extra arithmetic performed solely to inflate FLOP/s or intensity is not a useful improvement.

### 9.4 Cost example — model versus outcome

A fictional service uses an instance priced at ₹2 per minute and finishes a defined correct job in 10 minutes. A second instance is ₹3 per minute and finishes the same job in 7 minutes. Assume per-minute billing without rounding or other charges. Costs are ₹20 and ₹21 respectively, and the duration speedup is 10/7 ≈ 1.429×. The faster instance has a 30% shorter duration but a 5% higher job cost. If a deadline requires completion within 8 minutes, only the second meets that condition in this fictional comparison. If both are acceptable, cost and other constraints matter. These are illustrative prices and supplied durations, not vendor quotes or actual benchmarks. A Roofline graph alone cannot provide the 7-minute result or establish the best commercial choice.

## 10. Evidence-based performance interpretation and troubleshooting

### 10.1 A structured workflow

The Roofline model is useful as a first hypothesis generator. Follow the workflow below rather than assigning a definitive bottleneck from the graph's region.

```text
Define useful work, expected output and affected region
                        |
                        v
Choose matched operation convention, precision, scope
and memory boundary; collect or identify W, D, t, Ppeak, B
                        |
                        v
Check values, units, applicability and evidence labels
                        |
                        v
Compute I, roof, achieved rate and ridge
                        |
             +----------+-----------+
             |                      |
     near modeled roof         far below roof / invalid
             |                      |
     investigate the          inspect assumptions, other
     tighter ceiling          constraints and missing data
             +----------+-----------+
                        |
                        v
List alternative hypotheses and safe distinguishing evidence
                        |
                        v
Compare an authorized, matched change if available;
verify useful output, performance and side effects
                        |
                        v
Report findings, limitations and confidence; escalate if needed
```

A near-roof point supports the plausibility of the corresponding modeled throughput constraint, provided the reference is relevant. A low achieved point may be due to other limitations. An above-roof point requires checking the inputs, reference and accounting. The appropriate conclusion may be UNKNOWN. Do not confuse a modeled gap with a confirmed opportunity to realize that entire gap in practice.

### 10.2 Hypotheses and what would distinguish them

| Hypothesis | Supporting pattern in aligned evidence | Counterevidence or next safe question |
|---|---|---|
| DRAM bandwidth throughput constrains the work | Low intensity, achieved rate near relevant roof, high sustained matching traffic rate | Does a safe matched reduction in traffic improve correct work rate? Does independently measured traffic remain far below attainable bandwidth? |
| Memory-access latency or dependencies dominate | Achieved rate well below roof, low traffic, evidence of waiting for dependent accesses | Does work progress when more independent operands are available? Are waits actually outside the selected memory system? |
| Arithmetic throughput constrains the work | High intensity, achieved rate near matching compute peak | Are the arithmetic units and precision really the ones represented by the peak? Is there substantial time outside arithmetic? |
| Arithmetic execution is inefficient relative to its reference | Far below roof, insufficient parallel work or incompatible instruction mix suspected | Ask authorized owners about execution-path evidence and completed-work timing; check whether another resource causes idle time. |
| Input, storage, host-device or remote dependency dominates | Kernel appears starved or end-to-end time exceeds the kernel region greatly | Compare stage durations and queues rather than substituting whole-service latency into kernel intensity. |
| Measurement or reference mismatch | Above-roof point, inconsistent counts or unknown boundary | Verify units, traffic direction, precision, timer completion, device count and peak assumptions. |

These patterns are illustrative; no one row is a universal diagnostic threshold. A real diagnosis would require credible independent evidence, matching time windows and controlled comparisons. If the available evidence cannot distinguish explanations, retain alternatives and communicate what is missing.

### 10.3 Safe observation and practical boundaries

No live performance counters, stress tests, large arrays, GPU kernels, cloud instances, new profiler installations, administrator access, cache flushes, firmware or power-setting changes are required. Use the supplied examples, paper, an existing calculator and a private notes location. All workload variants in this lesson are mathematical descriptions; do not execute them at the specified sizes.

If you already have authorization to inspect an existing healthy system, you may optionally view its ordinary CPU/GPU and memory activity using the existing OS monitoring interface under the module's safety contract: no generated workload, at most 30 seconds per observation, at most three sessions. The view may show utilization or memory occupancy rather than operation count, DRAM traffic or applicable sustainable bandwidth. In that case, those quantities remain UNKNOWN. Do not convert a GPU-busy percentage or VRAM occupancy into FLOP/s or Roofline intensity. Windows, Linux and macOS have different tool availability and semantics. Without a suitable, verified counter and scope, the synthetic path is the appropriate alternative. Do not install a tool simply to obtain a value.

Stop optional observations if the system is unstable, unusually hot, unexpectedly slow, shared without permission, or exposing private information. Do not inspect production logs, credentials or customer data. Seek the responsible owner if the problem exceeds your authorization. Record only privacy-safe evidence, and clean up only your own authorized scratch notes if desired. No configuration changes, hardware purchases or cloud expenses are necessary.

## 11. Guided practical activity — build and interpret a Roofline on paper

**Purpose:** demonstrate correct computation of intensity, roof and ridge, compare hardware and workload changes, and distinguish a modeled constraint from a verified cause. This is a lesson-level practical activity, not the later assessed incident project.

**Tools:** paper and calculator, or an existing local text editor. No hardware profiling is needed. Use the supplied fictional data only. Expected effort: approximately 45–75 minutes, depending on prior arithmetic fluency. This is a suggested learning estimate, not an official timetable.

### 11.1 Case A — reference machine and three workloads

All numeric inputs are SUPPLIED-SYNTHETIC. Each row represents an independent fictional completed computation. The operation convention is dense floating-point arithmetic with FMA counted as two operations. All traffic figures include the matching total read and write traffic at DRAM, and duration includes completion of the counted work. Assume the same precision and a valid 200 GFLOP/s compute ceiling and 50 GB/s sustainable bandwidth for the supplied conditions.

| Workload | Work (GFLOP) | Traffic (GB) | Duration (ms) |
|---|---:|---:|---:|
| A1 | 4 | 2 | 40 |
| A2 | 3 | 1.5 | 100 |
| A3 | 9 | 1.125 | 50 |

Tasks:

1. Copy the source table unchanged, identifying the evidence label.
2. Calculate the ridge and each row's intensity, memory-feed ceiling and combined roof.
3. Convert duration to seconds and calculate achieved FLOP/s in GFLOP/s, inferred average DRAM traffic in GB/s, percentage of compute peak and percentage of applicable roof.
4. Plot each achieved point on the Machine A graph. If two points share an intensity, place them at different vertical positions.
5. State the tighter modeled constraint and one possible interpretation for each row. Name an alternative hypothesis and what evidence could distinguish it.

**Worked check — attempt first:**

| Workload | Intensity (FLOP/B) | Bandwidth ceiling (GFLOP/s) | Roof (GFLOP/s) | Achieved (GFLOP/s) | Inferred traffic (GB/s) | Compute peak fraction | Roof fraction |
|---|---:|---:|---:|---:|---:|---:|---:|
| A1 | 2 | 100 | 100 | 100 | 50 | 50% | 100% |
| A2 | 2 | 100 | 100 | 30 | 15 | 15% | 30% |
| A3 | 8 | 400 | 200 | 180 | 22.5 | 90% | 90% |

For A2, $I=3/1.5=2$, $t=100/1000=0.1$ s, achieved $3/0.1=30$ GFLOP/s, and traffic $1.5/0.1=15$ GB/s. Thus the bandwidth roof is tighter, but the achieved rate is well below it. A1 is consistent with a bandwidth ceiling being reached in the fictional model. A2 needs evidence of dependency stalls, poor concurrency, other resource waits or other limiting mechanisms. A3 is close to the compute roof, but its observed-like rate does not establish that actual arithmetic hardware is fully saturated. All interpretations are conditional on the supplied scope and model assumptions.

### 11.2 Case B — same work, alternative hardware

Suppose the workload has 6 GFLOP and 3 GB of traffic on each fictional profile. Use profiles A, C and M from Section 8. Calculate the intensity and the ceiling for each; then calculate the theoretical minimum duration for each. Next repeat with a workload having 6 GFLOP and 0.75 GB of traffic. No measured time is supplied.

| Workload | Intensity (FLOP/B) | A roof | C roof | M roof | A minimum time | C minimum time | M minimum time |
|---|---:|---:|---:|---:|---:|---:|---:|
| B1 | 2 | 100 | 100 | 200 | 60 ms | 60 ms | 30 ms |
| B2 | 8 | 200 | 400 | 200 | 30 ms | 15 ms | 30 ms |

All rates are in GFLOP/s. For B1, 6 GFLOP / 100 GFLOP/s = 0.06 s; for B2 on C, 6/400 = 0.015 s. The model favors different resources for the two intensities. You cannot assert that either hardware option finishes in the stated time: these times are theoretical lower bounds. Actual data reuse could also differ between the profiles. The evidence label for the calculated values is CALCULATED from SUPPLIED-SYNTHETIC inputs.

### 11.3 Case C — inconsistent or incomplete evidence

A fictional report claims 4 GFLOP of completed work, 2 GB of DRAM traffic and duration 25 ms on Machine A. Another report gives 4 GFLOP of work, no traffic measurement and duration 50 ms.

For the first report, compute intensity 2, roof 100 GFLOP/s, achieved rate 160 GFLOP/s and inferred traffic 80 GB/s. Because this exceeds the reference bandwidth and roof, it is inconsistent with the assumed upper limit. The report does not establish a hardware violation. List at least three potential explanations: a reference that does not bound this workload; traffic from the wrong boundary or unit; and an elapsed timer that excludes required completion. Preserve the supplied figures. Request matching evidence rather than editing them to fit the graph.

For the second report, achieved rate is 4/0.05 = 80 GFLOP/s. Intensity, memory-feed ceiling and applicable roof are UNKNOWN because traffic is unknown. The achieved rate is 40% of the supplied 200 GFLOP/s arithmetic reference, if that reference and count match. It does not reveal which roof is tighter. You can calculate some quantities while honestly leaving others unknown.

### 11.4 Evidence worksheet and completion gate

Use the following template for one case. Do not copy it into a new curriculum file; record it in your existing private learning notes as appropriate.

```text
Case / workload alias:
Evidence label and source: SUPPLIED-SYNTHETIC / lesson case
Scope, precision and operation-count convention:
Memory boundary and read/write accounting:
Original W, D, t, peak and bandwidth (units):
Computed intensity and ridge:
Compute ceiling / memory-feed ceiling / combined roof:
Achieved rate and roof-relative ratio (or UNKNOWN):
One supporting observation:
One competing explanation and distinguishing evidence:
What the data do not establish:
Safe next step or reason to stop/escalate:
```

Completion requires all case arithmetic and graph coordinates correct, the two roof regions correctly identified, incomplete evidence preserved as UNKNOWN, and at least one credible competing explanation in each diagnostic case. No live system performance capability is claimed from this exercise. If a calculation or interpretation fails, revisit Sections 3–6 and repeat with changed numbers before attempting the assessment.

## 12. Independent practice and common misconceptions

Attempt the following without reading the answer guidance first. Use a calculator only for arithmetic. Write the units, formula, substitution and interpretation for each numerical answer. All machines and workloads are hypothetical unless the question explicitly states otherwise.

### 12.1 Practice questions

1. Explain the difference between compute throughput, memory bandwidth, memory capacity and memory access latency. Give one reason a workload can be slow without saturating DRAM bandwidth.
2. A workload performs 6 billion FLOPs and transfers 3 billion bytes across DRAM. Compute intensity. Why is it not an arithmetic rate?
3. A 200 GFLOP/s machine has a sustainable DRAM bandwidth of 50 GB/s. Calculate the roof at intensities 0.5, 2, 4 and 8 FLOP/B and label each region.
4. A machine has 300 GFLOP/s peak and 75 GB/s bandwidth. Find its ridge point, roof at intensity 2 and roof at intensity 6.
5. For Question 4, an intensity-2 workload achieves 20 GFLOP/s. Compute percentage of its roof, percentage of compute peak and inferred traffic rate if the intensity and achieved rate are matched. Name two plausible reasons for the gap.
6. An operation transfers 1 GiB and performs 2,147,483,648 FLOPs. Find the intensity using exact bytes. Explain why treating GiB as GB would be wrong.
7. A vector addition has 2,000 distinct FP32 input pairs and produces 2,000 FP32 outputs. Under the one-read-per-input, one-write-per-output traffic model, calculate operation count, total bytes and intensity.
8. The same 8 GFLOP computation has traffic of 4 GB before a reuse change and 2 GB afterwards. Find both intensities and both roofs on Machine A. Is the roof ratio a measured speedup?
9. At intensity 2, compare a 200 GFLOP/s, 50 GB/s reference with a 400 GFLOP/s, 50 GB/s machine. Then compare the reference with a 200 GFLOP/s, 100 GB/s machine. Find all ridges and ceilings.
10. A computation needs 5 GFLOP and 2 GB of traffic on a machine with 250 GFLOP/s and 50 GB/s. Calculate compute and transfer lower bounds on time and the Roofline rate. If both phases instead run sequentially at their ideal rates, what rate would that hypothetical schedule deliver?
11. A workload has 10 GFLOP of work, 2 GB DRAM traffic and 5 GB cache-level traffic. Compute both intensities. Why should the DRAM bandwidth not be multiplied by the cache-level intensity?
12. A report gives 30 GFLOP/s achieved and 75% roof-relative performance. Find the implied roof. If intensity is 1 FLOP/B and the compute peak is 200 GFLOP/s, what bandwidth reference would yield that roof? State the assumptions.
13. A workload is reported as achieving 240 GFLOP/s on a machine with a matching claimed compute peak of 200 GFLOP/s. Give three checks to perform before drawing a conclusion.
14. An accelerator is 90% busy with 80% of memory occupied. Its operation count and transferred bytes are unknown. Can you calculate its achieved FLOP/s, operational intensity or bandwidth saturation? Explain.
15. An input of 100 MB is read four times from DRAM and a 100 MB output is written once. A second implementation reads the input once and writes the output once. Both perform 1 GFLOP. Compute both idealized intensities. State why the byte assumptions matter.
16. A synthetic computation has 4 GFLOP of work and 0 B reported DRAM traffic. How should the finite intensity calculation be handled? What if the operation count is zero but traffic is positive?
17. A service performs an accelerator phase of 60 ms and other nonoverlapping work of 40 ms. A verified hypothetical change reduces the accelerator phase to 30 ms at equal quality. Find total new time, speedup and percentage time saved. Explain why a kernel Roofline cannot alone establish this result.
18. A team proposes adding more GPU compute units because a low-intensity workload achieves only 15% of arithmetic peak. Write a short evidence-based response, including at least two checks, one counterexample and one safety constraint.

### 12.2 Answer guidance

1. Compute is work/s, bandwidth bytes/s, capacity bytes held, latency duration/access. A chain of dependent accesses may be latency-limited without using all available bandwidth; other waits can also be involved.
2. $6/3=2$ FLOP/B; time does not appear in the ratio.
3. Memory-feed ceilings 25, 100, 200 and 400 GFLOP/s. Combined roofs 25, 100, 200 and 200. Bandwidth, bandwidth, equal and compute respectively. Ridge 4.
4. Ridge $300/75=4$ FLOP/B. At 2, roof 150 GFLOP/s; at 6, roof 300 GFLOP/s.
5. $20/150\times100\approx13.33\%$ of roof, $20/300\times100\approx6.67\%$ of peak; inferred traffic $20/2=10$ GB/s. Possible dependencies, latency, poor concurrency, instruction mix or mismatched evidence. This is not a confirmed bandwidth saturation case.
6. $1\text{ GiB}=1,073,741,824$ B; $2,147,483,648/1,073,741,824=2$ FLOP/B. Decimal GB is 1,000,000,000 B and would give a different ratio.
7. Work 2,000 FLOP; input 16,000 B, output 8,000 B, total 24,000 B. Intensity $2,000/24,000=1/12\approx0.08333$ FLOP/B. Assumes each input read and each output write crosses the boundary once, with no other traffic.
8. Intensities 2 and 4 FLOP/B, roofs 100 and 200 GFLOP/s. Ratio 2 is a ceiling ratio, not observed speedup.
9. Ridges 4, 8 and 2 FLOP/B. At intensity 2, roofs 100, 100 and 200 GFLOP/s respectively. More compute does not raise this modeled roof; more bandwidth does. Actual results require evidence.
10. Compute $5/250=0.02$ s; memory $2/50=0.04$ s; lower bound 40 ms. $I=2.5$ FLOP/B and roof 125 GFLOP/s. Sequential ideal time 60 ms, rate $5/0.06\approx83.33$ GFLOP/s. No general overlap guarantee.
11. DRAM intensity 5 FLOP/B, cache intensity 2 FLOP/B. The bandwidth and the traffic in the ratio must refer to the same boundary.
12. Roof $30/0.75=40$ GFLOP/s. Since 40 is below 200, the bandwidth branch would be tighter; $B=40/1=40$ GB/s. This is an implied reference under the stated model, not an independently measured bandwidth.
13. Check precision/path and FMA/sparse operation-count convention, completed-work timing, and device scope/number or peak configuration. Preserve the original report until discrepancy is resolved.
14. No. Busy time and memory occupied are not operation counts, transferred bytes or matched throughput references. Label required missing quantities UNKNOWN.
15. First traffic 500 MB, intensity $1/0.5=2$ FLOP/B. Second traffic 200 MB, intensity $1/0.2=5$ FLOP/B. Reads, writes, caching and extra traffic affect actual ratios.
16. With zero reported bytes, finite intensity is undefined, not zero. Investigate whether the phase stays in cache, the counter is unsupported or the window is incomplete; choose a suitable boundary or mark the ratio UNKNOWN. With zero FLOPs and positive traffic, intensity is zero, but a non-floating-point metric may be needed for useful work.
17. New time 70 ms; speedup $100/70\approx1.429\times$; reduction 30%. The phase durations and actual improvement were supplied; the Roofline only provides conditional ceilings and cannot establish actual end-to-end improvement.
18. Check the matched compute peak, precision, operation-count convention, DRAM intensity, actual traffic and completed-work duration. For example, at intensity 2 on Machine A, doubling compute peak leaves the roof at 100 GFLOP/s. Investigate dependencies and application timing before recommending a change. Do not stress a real system or alter configurations to manufacture a bottleneck; request authorized evidence or use synthetic data.

### 12.3 Common misconceptions and corrections

| Misconception | Correct interpretation |
|---|---|
| More FLOP/s peak means every workload runs faster. | Bandwidth and other constraints can dominate; actual performance needs evidence. |
| High memory occupancy proves high bandwidth utilization. | Occupancy is a storage quantity; bandwidth is traffic per second. |
| A point left of the ridge proves a saturated memory bus. | The bandwidth branch is the tighter modeled ceiling; actual limitation may differ. |
| A point right of the ridge proves the workload is fully compute-bound. | It identifies the compute branch of the model; actual throughput may be far below it. |
| The input file size always equals DRAM traffic. | Reads, writes, reuse, cache-line behavior and execution scope matter. |
| All operational intensity definitions are interchangeable. | Match the memory boundary and operation-count convention. |
| The ridge is a performance rate. | It is an intensity, FLOP/B. |
| 30% of roof equals 30% of compute peak. | Only if the applicable roof equals compute peak. |
| Theoretical minimum time is expected runtime. | It is a conditional lower bound, not a guarantee. |
| A point above the reference roof is impossible under all circumstances. | Check whether assumptions, accounting and reference limits match. |
| Higher intensity always means better software. | Extra unnecessary work can increase the ratio without improving useful output. |
| A fictional graph is actual hardware evidence. | It is a teaching model; evidence provenance must remain explicit. |

## 13. Learning outcomes, mastery verification and revision

### 13.1 What you should now be able to demonstrate

You should be able to explain both Roofline ceilings from first principles, normalize measurement units, calculate work-to-traffic ratios and a ridge point, draw a linear Roofline, compare changed resources, and interpret a supplied achieved point without unsupported causal claims. You should distinguish the DRAM boundary from other levels, bandwidth from capacity and latency, modeled bounds from achieved rates, and arithmetic throughput from correct application outcomes. You should also know when the required evidence is missing and what a safe next question would be.

### 13.2 Closed-book mastery check

Use paper and a calculator. The following tasks include the roadmap’s core examples and additional transfer questions. All values are fictional. Attempt independently before consulting answers; explain the reasoning rather than memorizing earlier results.

1. Define operational intensity with a formula, unit and named traffic boundary. Explain why a dataset's logical size is insufficient on its own.
2. Compute intensity for 4 billion FLOPs and 2 billion B of DRAM traffic. Find the roof for a 200 GFLOP/s machine with 50 GB/s bandwidth.
3. For the same machine, compute ridge, roof at intensity 0.5, and roof at intensity 8. Sketch the graph with correct axes and intersection.
4. With 300 GFLOP/s peak, 75 GB/s sustainable bandwidth and intensity 2, calculate the ridge and applicable roof. Repeat the ceiling calculation at intensity 6.
5. In Question 4 at intensity 2, achieved rate is 20 GFLOP/s. Compute the two percentages relative to roof and compute peak, and give at least two possible explanations for the gap plus evidence that could distinguish them.
6. Compare doubling only compute peak versus doubling only bandwidth at intensity 2 on Machine A. Calculate both new ceilings and explain why neither ceiling establishes speedup.
7. For 8 GFLOP work and 2 GB traffic on a 400 GFLOP/s, 100 GB/s machine, calculate intensity, ridge, roof and theoretical minimum time. What if actual duration is 80 ms?
8. Explain why GPU busy percentage, memory occupancy, and an achieved arithmetic rate are different quantities. If DRAM traffic is missing, identify which Roofline inputs or outputs cannot be determined.
9. A 5 GFLOP computation moves 5 GB of DRAM traffic, then an equivalent implementation moves 1 GB with the same arithmetic count. On Machine A, compute both intensities and roofs. State two additional correctness or engineering checks before accepting a change.
10. A fictional report states 2 FLOP/B intensity, 130 GFLOP/s achieved, 200 GFLOP/s peak and 50 GB/s bandwidth. Identify the discrepancy, give three checks and describe a safe response without inventing a corrected measurement.

### 13.3 Mastery answer check

1. $I=W/D$ FLOP/B, where $D$ is matching total traffic at a named boundary such as cache-to-DRAM; data can be read repeatedly, reused or accompanied by writes and other transfers.
2. 2 FLOP/B, $\min(200,50\times2)=100$ GFLOP/s.
3. Ridge 4 FLOP/B; 25 GFLOP/s at 0.5 and 200 GFLOP/s at 8. Plot (0,0), (1,50), (2,100), (3,150), (4,200), then horizontal to (8,200). A linear graph is acceptable.
4. Ridge $300/75=4$. At 2 roof 150 GFLOP/s; at 6 roof 300 GFLOP/s.
5. $20/150\approx13.33\%$ of roof and $20/300\approx6.67\%$ of peak. Dependency latency, insufficient concurrency or incorrect execution-path reference are plausible. Seek matched traffic and stage-duration evidence, or authorized owner-provided execution evidence that separates these possibilities. The model does not confirm a memory bandwidth bottleneck.
6. Compute-only 400 GFLOP/s and 50 GB/s gives roof 100 GFLOP/s; bandwidth-only 200 GFLOP/s and 100 GB/s gives 200 GFLOP/s. Actual speedup requires matched completed work, output correctness and elapsed times.
7. Intensity 4, ridge 4, roof 400 GFLOP/s; minimum time $8/400=0.02$ s = 20 ms. With 80 ms actual-like duration, achieved rate $8/0.08=100$ GFLOP/s, 25% of roof. Here actual-like time is supplied fictional evidence, not observed.
8. GPU activity is tool-specific engine busy time, memory occupancy is resident/allocated storage as defined by the tool, and arithmetic rate is counted operations divided by completed-work time. Missing traffic leaves intensity, memory-feed ceiling, applicable roof and roof-relative fraction UNKNOWN; ridge can still be calculated if valid machine references are supplied. Achieved rate can be calculated if work and time are supplied.
9. Intensities 1 and 5 FLOP/B. Roofs 50 and 200 GFLOP/s, respectively. Check output equivalence, timing, actual traffic and any additional resource requirements or side effects before accepting.
10. Roof 100 GFLOP/s; implied traffic 65 GB/s exceeds the reference 50. Check traffic boundary and units, timing completion and arithmetic reference/convention. Do not alter a real system; preserve the evidence, ask the owner for aligned definitions and measurements, and mark the conclusion unresolved.

**Proposed lesson-level mastery gate:** answer at least 8 of 10 questions correctly on the initial attempt. Then remediate all missed items and independently demonstrate all 10 before recording mastery. Any fabricated evidence, unsafe action or confusion of a model ceiling with an observed result requires correction regardless of score. This is a learning checkpoint, not the module project rubric or a certification of production profiling skill. Actual learner mastery is not established until you complete the work.

### 13.4 Formula revision sheet

| Quantity | Formula | Unit / condition |
|---|---|---|
| Operational intensity | $I=W/D$ | FLOP/B; positive known traffic, matching boundary. |
| Achieved arithmetic rate | $P_{achieved}=W/t$ | FLOP/s; positive completed-work duration. |
| Achieved mean traffic rate | $D/t$ | B/s; matching scope. |
| Memory-feed ceiling | $P_{memory}=BI$ | FLOP/s; applicable bandwidth reference. |
| Combined Roofline | $P_{roof}=\min(P_{peak},BI)$ | FLOP/s; conditional on both bounds. |
| Ridge intensity | $I_{ridge}=P_{peak}/B$ | FLOP/B; positive matching reference rates. |
| Time lower bound | $t\geq\max(W/P_{peak},D/B)$ | s; positive matched work and rate references. |
| Peak-relative percentage | $100P_{achieved}/P_{peak}$ | %; positive matching peak. |
| Roof-relative percentage | $100P_{achieved}/P_{roof}$ | %; positive valid applicable roof. |
| Inferred traffic rate | $P_{achieved}/I$ | B/s; positive intensity, same work and scope. |
| Matched-job speedup | $t_{old}/t_{new}$ | Dimensionless; same useful work, actual or supplied durations correctly labeled. |

With decimal units, GFLOP divided by GB is numerically FLOP/B, GB/s multiplied by FLOP/B gives GFLOP/s, and GFLOP divided by GFLOP/s gives seconds. Convert binary quantities to bytes first. Do not divide by missing or zero denominators. At a fixed intensity below the ridge, the bandwidth branch is lower; above the ridge, the compute branch is lower. At the ridge, the branches meet. Achieved rates below either branch require further investigation rather than a definitive bottleneck label.

### 13.5 Learning handoff

Record your corrected examples, graph, evidence labels, and any remaining misunderstanding in the existing `learning-notes.md` or authorized private learning workspace. The next lesson, `10-speedup-and-amdahls-law-simple-examples.md`, explains why accelerating a portion of a fixed workload does not necessarily accelerate the entire workload proportionally. Do not begin advanced kernel profiling, memory counter collection or large-scale infrastructure optimization in this lesson. The practical module labs and project will later assess integrated interpretation of supplied CPU, memory, storage and network incidents.

**End of Lesson 09.**
