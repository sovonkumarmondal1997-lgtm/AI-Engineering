# 10 — Memory Latency versus Bandwidth

**Module:** `05-Memory-Architecture-and-Hierarchy/`  
**Category:** `C02-Computer Hardware and Processor Architecture/`  
**Version:** 1.0 — instructional baseline  
**Depth:** Core transfer-time and average memory access time reasoning; introductory request overlap and workload analysis.

Use the [module README](README.md), [learning-notes workbook](learning-notes.md), [lesson 05 — capacity, channels and bandwidth](05-ram-capacity-memory-channels-and-bandwidth.md), [lesson 06 — lines and locality](06-cache-lines-and-spatial-temporal-locality.md), [lesson 07 — hit/miss rates](07-l1-l2-l3-cache-and-cache-hits-misses.md) and [lesson 08 — placement and replacement](08-cache-mapping-associativity-and-eviction-intuition.md). The CPU clock and cycle concepts come from module 04. No programming or hardware measurement is required here. All numerical performance examples are synthetic, not specifications or benchmark observations.

## 1. Introduction — two different ways to be fast

Imagine two roads. A short narrow road lets one car arrive quickly, but only a few cars can pass a point per second. A longer wide highway may take more time for any one car to traverse, yet carry many more cars per second. The first property is analogous to latency, the second to bandwidth. Neither determines the other by itself.

A CPU often needs a value before it can continue an instruction or determine the next address. In this situation the delay before a result matters. Other operations repeatedly move a large array or stream, and their rate of data movement matters more. Memory systems combine caches, controllers, channels and DRAM banks to address both needs. There are also limits unrelated to memory, such as arithmetic processing, network communication or software overhead. Your task is to identify a candidate bottleneck with a clearly defined model, not diagnose a real machine from one advertised number.

Lesson 05 introduced a theoretical transfer-rate bound. Lessons 06–09 explained what causes cache hits, fills and evictions. Now we attach hypothetical time costs to accesses and distinguish the delay per access from the rate of data movement. This prepares you for later performance reasoning without prematurely requiring a benchmark or a detailed CPU timing simulator.

## 2. Learning objectives and depth boundaries

After this lesson, independently:

- Define latency, bandwidth, throughput, payload size, elapsed time, startup delay, hit time and additional miss penalty.
- Convert decimal and binary capacities, bit/s versus byte/s, nanoseconds, microseconds, milliseconds, seconds, MHz and GHz without losing units.
- Compute ideal transfer duration, sustained throughput and startup-inclusive duration from a declared boundary.
- Derive single-level AMAT using both a weighted mean and an additional-penalty formula; distinguish an additional penalty from a total miss time.
- Calculate nested AMAT using conditional miss rates and verify it with disjoint path counts.
- Explain the difference between elapsed cycles for a duration and CPU stalls or cycles per instruction (CPI).
- Compare serial dependent reads and independent streaming, explain concurrency, locality and potential bottlenecks, and avoid inferring application speed from AMAT or peak bandwidth alone.
- Solve three fresh transfer/AMAT scenarios with stated assumptions and explain latency-sensitive versus bandwidth-sensitive workloads.

| Depth | Required treatment |
|---|---|
| Core | Units, rate/time equations, startup, single-level and nested AMAT, count weighting, clock-period conversion, workload reasoning |
| Introductory | Queues, memory-level parallelism, read/write direction, tail latency, cache and channel trade-offs |
| Deferred | Detailed DRAM timing, out-of-order scheduling, hardware prefetch algorithms, CPU stall attribution, performance counters, microbenchmarks, GPU kernels, distributed-system instrumentation |

## 3. Prerequisite diagnostic

Attempt before looking at the right column. If you cannot solve a numerical question, revisit the earlier lesson and solve a different example.

| Prompt | Expected answer |
|---|---|
| How many bytes in 1 MiB? | 1,048,576 B = 2^20 B; 1 MB is 1,000,000 B. |
| How many bits in one byte? | 8 bits. |
| How many seconds are 1 ns and 1 ms? | 10^-9 s and 10^-3 s. |
| What is the L1 miss fraction for 80 hits in 100 requests? | 20/100 = 0.2 = 20%. |
| If exactly 20 L2 requests give 5 misses, what is the local miss fraction? | 5/20 = 0.25, not 5/100. |
| Does a valid tag match guarantee disk persistence? | No; ordinary caching and durability have different contracts. |
| What does a fixed 2 GHz clock mean? | 2×10^9 cycles/s; period = 0.5 ns. |

The key idea is dimensional reasoning: a number without a unit or denominator may be correct arithmetic but incorrect engineering.

## 4. Definitions, endpoints and units

### 4.1 Latency and bandwidth

Latency is the elapsed duration from a specified starting event to a specified completion event. For a modeled CPU load, these could be request issue and data available to the requester. For a memory interface, they could be controller acceptance and return of the requested bytes. Those definitions need not yield the same number. Latency includes only what the selected boundary includes.

Bandwidth is a data rate. Specify the interface, payload counted, direction and interval. The theoretical peak uses the ideal physical transfer opportunities; achieved bandwidth is a rate actually obtained over a stated workload and measurement interval. Throughput is broader: it can count completed operations, records, requests or bytes per second. An operation rate becomes a payload data rate only when the payload per operation is known and counted consistently.

| Quantity | Typical units | Meaning |
|---|---|---|
| Latency | ns, µs, ms, s | Time for an operation between specified events |
| Payload | B, MB, MiB, GB, GiB | Bytes counted at the chosen boundary |
| Bandwidth | B/s, GB/s, GiB/s | Bytes moved per second |
| Request throughput | requests/s | Completed requests per second |
| Clock frequency | Hz, MHz, GHz | Clock cycles per second |
| Transfer rate | MT/s | Millions of transfers per second; not bytes/s until width is specified |
| AMAT | ns/access or cycles/access | Mean access duration in a declared timing model |

Do not equate memory access latency to user-visible response time. An application request may include many loads, computation, storage I/O, scheduling and communication. Similarly, the rate reported by a memory controller may count transferred cache lines, whereas an application may count only useful record bytes.

### 4.2 Unit register

| Unit | Exact definition |
|---|---|
| 1 B | 8 bits |
| 1 kB, 1 MB, 1 GB | 10^3, 10^6, 10^9 B respectively |
| 1 KiB, 1 MiB, 1 GiB | 2^10, 2^20, 2^30 B respectively |
| 1 ms | 10^-3 s = 1,000 µs |
| 1 µs | 10^-6 s = 1,000 ns |
| 1 ns | 10^-9 s |
| 1 MHz | 10^6 cycles/s |
| 1 GHz | 10^9 cycles/s |
| 1 MT/s | 10^6 transfers/s |

`B` denotes bytes and `b` in a rate such as Gb/s denotes bits. For example, 32 Gb/s = 4 GB/s if both count the same payload bits and use decimal prefixes. Protocol overhead can make the actual payload rate smaller than a physical signaling rate. In this lesson all rates explicitly marked payload already exclude overhead, unless otherwise specified.

## 5. Where latency comes from

A normal cacheable read can find its block in a near cache. A miss can require a lower-level lookup, an interconnect request, controller scheduling, DRAM access, data transfer and delivery to the core. Translation and other lookup steps may interact with the cache in ways that differ across implementations.

```text
Request issued
    |
    +-- address generation / translation as applicable
    |
    +-- cache lookup -- hit --> data available
           |
          miss
           v
       lower-level lookup / routing
           |
       memory-controller queue (if needed)
           |
       DRAM row/column operations (if needed)
           |
       data return / fill / delivery --> data available
```

This is a functional path, not a mandatory sequence of nonoverlapping hardware stages. A lower cache or another core's cache can supply the line without DRAM. A request might wait while other requests use a shared resource. A row already open may require less setup than a different row. Refresh, writes, channel utilization and contention can change delays. Do not add every possible cost to every access: include only those occurring on the path, and do not count overlapped or already included time twice.

A miss penalty is specifically a timing-model quantity, not the number of misses, the line size, or a fixed universal DRAM latency. For an actual machine it may vary among requests. The simple calculations later in this lesson assume a fixed or appropriately averaged penalty for the relevant class of misses.

## 6. Mathematical foundations — transfer rate and duration

### 6.1 Derive the equations

Let `D` be the payload size in bytes, `t` the elapsed transfer interval in seconds, and `B_rate` the payload rate in bytes/second. We use `B_rate` to avoid confusing the symbol for the rate with the unit B.

```text
B_rate = D / t           (B/s)
D      = B_rate × t       (B)
t      = D / B_rate       (s)
```

The first equation is a definition of average rate over the chosen interval; the third predicts duration at a known constant sustained rate. Check dimensions: B divided by (B/s) leaves seconds. To calculate a duration, the rate must be positive. For an empty transfer, payload time is zero, but an operation may still have startup overhead. A zero-time rate measurement is undefined, not infinite usable bandwidth. Negative size, negative rate and negative elapsed time are invalid for this model.

If there is a separate, nonoverlapping startup delay `L0` before a constant-rate payload phase, total elapsed time is:

```text
t_total = L0 + D / B_rate
```

If a rate was calculated as total payload divided by elapsed time including that startup, `D/B_rate` already includes the startup for that measurement. Do not add it again. If startup overlaps transfer, or rate changes with time, this simple sum does not directly apply. For a multistage operation, declare the actual model before composing times.

```text
Time -->
|---- startup L0 ----|======= payload transfer D/B_rate =======|
|------------------------ total elapsed time -----------------|
```

### 6.2 Original roadmap example 1 — decimal units and startup

Transfer 128 MB at a sustained synthetic rate of 16 GB/s. Assume constant payload rate and a separate 2 µs startup.

1. Convert data: `128 MB = 128 × 10^6 B = 128,000,000 B`.
2. Convert rate: `16 GB/s = 16 × 10^9 B/s = 16,000,000,000 B/s`.
3. Divide: `128,000,000 / 16,000,000,000 = 0.008 s`.
4. Convert: `0.008 s × 1000 ms/s = 8 ms`.
5. Convert startup: `2 µs = 0.002 ms`.
6. Add nonoverlapping times: `8 + 0.002 = 8.002 ms`.

Independent check: `16,000,000,000 × 0.008 = 128,000,000 B`. Including startup, the elapsed-average rate is `128,000,000 / 0.008002 ≈ 15.996 GB/s`; the payload phase itself remains 16 GB/s. This is a prediction, not an achieved physical rate.

### 6.3 Original practice example — binary units

Transfer 64 MiB at 8 GiB/s, with no extra startup assumed.

- 8 GiB/s = 8×1024 MiB/s = 8192 MiB/s.
- Time = 64/8192 s = 1/128 s = 0.0078125 s = **7.8125 ms**.
- Check by multiplication: `8192 MiB/s × (1/128 s) = 64 MiB`.

If instead the rate were 8 GB/s, the same 64 MiB is 67,108,864 B. Duration is `67,108,864 / 8,000,000,000 = 0.008388608 s = 8.388608 ms`. Equal numerical labels with different prefixes do not mean equal quantities.

### 6.4 Reverse reasoning and rate scope

A synthetic trace reports 96 MB delivered during 12 ms. Both values refer to useful payload at one interface. Rate = `96×10^6/(12×10^-3) = 8×10^9 B/s = 8 GB/s`. If 2 ms of this interval was startup, then the remaining 10 ms carried the payload at an average of `96 MB/0.010 s = 9.6 GB/s`. These numbers characterize different intervals and are not contradictory.

Lesson 05 used `Bpeak = r × 10^6 × (w/8) × c` for equal active paths, with `r` in MT/s, `w` payload bits per transfer per path, and `c` path count. For a two-channel DDR4-3200 teaching configuration, peak is 51.2 GB/s. If an achieved rate is hypothetically 38.4 GB/s for the same direction, payload and configuration, the ratio is `38.4/51.2 = 0.75 = 75%`. Do not interpret that as a guarantee of utilization for other workloads, or automatically as a latency reduction.

## 7. Average memory access time (AMAT)

### 7.1 Define the serial single-level model

Assumptions: one counted read per request; a lookup occurs for every request; all hits cost `h` ns; all misses cost `h+p` ns, where `p` is an **additional** penalty after lookup; requests are considered individually without overlap; no independent background traffic is counted. `H` and `M` are the hit and miss counts; `N=H+M>0`. `m=M/N` is the miss fraction, not the percentage as a whole number. Hit fraction is `1−m`. If no requests occur, an observed mean and observed miss fraction are undefined.

| Path | Fraction | Duration |
|---|---:|---:|
| Cache hit | 1−m | h |
| Cache miss | m | h+p |

An average is the sum of durations divided by the number of accesses. Multiply each possible duration by the fraction of accesses taking that path:

```text
AMAT = (1 − m)h + m(h + p)
     = h − mh + mh + mp
     = h + mp
```

The factor `m` has no units. Multiplying it by ns yields ns. This is the mean for the defined population, not a prediction that each request takes exactly AMAT. With fixed `h,p`, AMAT lies between `h` and `h+p`. If penalties vary, use a conditional mean penalty among misses for this expectation; do not use a mean from an unrelated workload. If `m=0`, mean is `h`; if `m=1`, mean is `h+p`. If an actual cache never misses, a hypothetical miss cost may remain unknown without blocking calculation of the observed hit-only mean.

### 7.2 Original roadmap example 2 — additional miss penalty

Hit time `h=2 ns`; miss fraction `m=25/100=0.25`; extra penalty `p=40 ns`.

```text
AMAT = 2 + 0.25 × 40
     = 2 + 10
     = 12 ns
```

Check with 100 requests: 75 hit at 2 ns; 25 miss at `2+40=42 ns`. Total of individual modeled durations = `75×2 + 25×42 = 150 + 1050 = 1200 ns`. Divide by 100: **12 ns/access**. For a fully serial run with no gaps, this sum would also be elapsed time; with overlapping requests, it is not generally wall-clock elapsed time.

```text
Hit  (75%): [lookup 2 ns]
Miss (25%): [lookup 2 ns][additional 40 ns]
            |------- total miss = 42 ns -------|
```

If the supplied 40 ns is instead **total** miss time `T_m`, do not add the hit time again. Here the additional penalty would be `40−2=38 ns` under this model.

```text
AMAT = (1 − m)h + mT_m
     = 0.75×2 + 0.25×40
     = 1.5 + 10 = 11.5 ns
```

Both answers are correct for their different timing contracts. If a problem merely says “miss latency 40 ns,” clarify the definition or report both interpretations instead of choosing silently. An incompatible total miss time below hit time contradicts this particular nonnegative-additional-penalty model, even if a different architecture might have different paths.

### 7.3 Original practice example and design trade-off

Hit fraction 90%; miss fraction 0.10; hit time 1 ns; additional penalty 70 ns. AMAT = `1+0.10×70=8 ns`. Verify with 10 accesses: nine × 1 plus one × 71 = 80 ns total; divide by 10.

Consider two synthetic cache designs for the same request population and same extra 50 ns penalty. A: `h=1 ns,m=0.10`; B: `h=2 ns,m=0.06`. A gives 6 ns; B gives 5 ns. Design B saves modeled average time despite its slower hit path. If B's hit time were 4 ns, its mean would be 7 ns, worse than A. Higher hit rate alone does not establish lower mean latency. More ways or larger arrays can affect lookup time, power, area and miss behavior; the actual values must be measured or specified.

For a target mean `A_target` under fixed `h,p>0`, solve `h+mp ≤ A_target`, hence `m ≤ (A_target−h)/p`. Example: target 5 ns, `h=2 ns`, `p=60 ns` gives `m≤3/60=0.05`, hence at least 95% hits. If target is below h, no allowed miss fraction can reach it in this model; if target is at or above h+p, every fraction satisfies it. If p=0, mean is h independent of miss fraction. This is a design worksheet, not a promise of hardware behavior.

## 8. Nested cache hierarchy timing

### 8.1 Conditional probability, not independent probability

Use lesson 07's serial demand model. Original requests all visit L1. Exactly its misses visit L2; exactly the L2 misses in that population reach the modeled lower service. `h1` is L1 lookup time, `m1` is L1 misses / original requests. `h2` is additional L2 lookup time, `m2` is conditional L2 misses / L2 lookups, `p2` is the further additional penalty after L2 lookup. All durations refer to the same units and nonoverlapping path components. Assume L3 absent or incorporated into a clearly specified lower-service penalty; for the original example it is absent.

```text
Original request
  |-- L1 hit (1−m1) ------------------------> h1
  `-- L1 miss (m1) -- L2 lookup
           |-- L2 hit (1−m2 conditional) -----> h1+h2
           `-- L2 miss (m2 conditional) ------> h1+h2+p2
```

The probability of reaching lower service is `m1×m2`, not because the events are independent, but because the second fraction is conditional on reaching L2. In terms of counts, `(M1/N)×(M2/M1)=M2/N` when `M1>0`. If L1 misses are zero, no L2 lookup time or further penalty contributes; an observed L2 miss rate remains undefined. If original requests are zero, no observed mean exists.

Derive by adding incurred costs: every request pays h1; fraction m1 pays h2; fraction m1×m2 pays p2.

```text
AMAT = h1 + m1×h2 + m1×m2×p2
     = h1 + m1×(h2 + m2×p2)
```

### 8.2 Original roadmap example 3 — two-level AMAT

L1 lookup 1 ns, L1 miss rate 0.2; L2 lookup 5 ns, L2 conditional miss rate 0.25; further DRAM penalty 60 ns.

1. Mean additional time on L1 miss = `5+0.25×60 = 20 ns`.
2. Average contribution of L1 misses = `0.2×20 = 4 ns`.
3. Overall AMAT = `1+4 = 5 ns`.

Check with a 100-request ledger, matching the original hierarchy counts from lesson 07.

| Serving path | Requests | Duration (ns) | Weighted total (ns) |
|---|---:|---:|---:|
| L1 | 80 | 1 | 80 |
| L2 | 15 | 1+5=6 | 90 |
| Lower memory | 5 | 1+5+60=66 | 330 |
| Total | 100 | — | 500 |

`500/100=5 ns/access`. Independent incremental check: `100×1+20×5+5×60=500 ns`. Do not multiply the global 5% miss fraction by 20% again; the conditional rate is 25%. An additional L3 can be modeled recursively if all boundaries, path probabilities and times are defined; real systems need not follow a strictly serial lookup.

## 9. Relating time to CPU cycles

Clock frequency `f` is cycles/second. For a fixed frequency, one cycle period `T_clk=1/f` seconds. A duration `t` seconds corresponds to `t×f` periods. Conveniently, for `f_GHz` expressed in GHz and `t_ns` in ns:

```text
T_clk (ns) = 1 / f_GHz
Equivalent periods = t_ns × f_GHz
```

Original roadmap example 4: at fixed 3 GHz, `T_clk=1/3 ns≈0.333 ns`; `60 ns×3=180` equivalent cycles. The exact model yields 180; rounding the period first may produce a slightly different decimal estimate. Use exact frequency until the final result.

A duration expressed in cycles is not automatically extra stall cycles for an instruction. A core may issue independent work, wait on dependencies, use prefetching or share resources; clocks may vary. CPI is cycles divided by retired instruction count over a specified run. It is not a count of cycles for every memory request. For a special teaching model where every request is fully serial, there is no other work and a fixed clock applies, summed durations can be converted into equivalent periods. Do not extrapolate that to actual CPU runtime.

## 10. Serial dependent reads versus independent streaming

The original roadmap diagram shows the contrast:

```text
Serial dependent reads: [wait][read][wait][read][wait][read]
Independent streaming:  [startup][transfer=================]
                           many requests may overlap
```

In a dependent chain the data returned by one access determines the next address. For instance, each record can hold an address of the next record. Until that value is available, the next actual address is unknown in this model. Even a wide interface may remain underused. A sequential scan over known addresses can provide spatial locality, support block reuse, and permit several independent requests to be in flight. A real streaming workload can still be limited by compute, dependency, translation, queue capacity or other resources. Independent does not mean simultaneous execution is guaranteed.

### 10.1 Synthetic overlap experiment

Assume six independent-or-dependent requests, each returning 64 B of useful payload and taking 60 ns from issue to completion. Ignore all overhead and shared-resource contention; suppose the independent system can sustain one request issue every 20 ns, including sufficient interface bandwidth for the completions. In the dependent model issue only after the previous completion. These numbers are chosen for explanation, not hardware timing claims.

| Request | Dependent issue (ns) | Dependent complete (ns) | Independent issue (ns) | Independent complete (ns) |
|---:|---:|---:|---:|---:|
| 1 | 0 | 60 | 0 | 60 |
| 2 | 60 | 120 | 20 | 80 |
| 3 | 120 | 180 | 40 | 100 |
| 4 | 180 | 240 | 60 | 120 |
| 5 | 240 | 300 | 80 | 140 |
| 6 | 300 | 360 | 100 | 160 |

```text
Independent schedule (intervals in ns; request latency = 60 ns)
R1:   0 ---------------- 60
R2:        20 --------------- 80
R3:             40 --------------- 100
R4:                  60 --------------- 120
R5:                       80 --------------- 140
R6:                           100 --------------- 160
```

The table, not character spacing, is the exact timing definition. Both cases move `6×64=384 B`; individual latency is always 60 ns. The dependent elapsed interval is 360 ns; the independent interval is 160 ns. Finite-run payload rates are `384/(360×10^-9)≈1.067 GB/s` and `384/(160×10^-9)=2.4 GB/s`. Request throughput is about 16.667 million/s and 37.5 million/s respectively. If the ideal independent schedule continued indefinitely, after startup one completion every 20 ns would imply 50 million requests/s or 3.2 GB/s; that is not the finite-run average.

This is latency hiding: overlap reduces elapsed time for the group without reducing the latency of a single request. It requires adequate concurrency, resources and bandwidth. Queueing under saturation can increase individual latency; no unbounded concurrency or throughput is assumed. These results are reference-model predictions. They are not benchmark outputs.

### 10.2 Candidate bottleneck diagnosis

| Scenario | Candidate limiting resource | What evidence is needed later? |
|---|---|---|
| Chain of dependent record lookups | Per-request latency | Dependency trace, access latency under representative conditions |
| Large scan of known contiguous addresses | Sustained payload bandwidth | Bytes moved, elapsed time, cache reuse, read direction |
| Small repeatedly reused array | Near-cache hit path or computation | Working-set size, hit behavior, arithmetic cost |
| Many cores reading a shared memory interface | Contention, aggregate bandwidth and queue delay | Per-core and total rates under defined concurrency |
| Writes with dirty evictions | Additional traffic and contention | Fill and writeback populations, actual transfer boundaries |

A workload may change bottlenecks over time. More channels may increase aggregate transfer capacity without shortening the critical dependency chain. More cache can lower misses but cost area and sometimes lookup delay. Batching may improve throughput while increasing a request's waiting time. A correct engineering conclusion specifies the workload, metric and boundary rather than declaring a technology always faster.

## 11. Downstream engineering relevance

- **Software engineering:** data layout and iteration order can change locality and the number of line fills. Reducing movement or dependencies may help more than increasing capacity. Implement and measure later in the programming stages.
- **Data engineering:** scanning large columns can be bandwidth-sensitive; random lookups may be latency-sensitive. Compression reduces bytes at some compute cost. Account for storage, memory and network stages separately.
- **Backend and distributed systems:** latency SLOs (service-level objectives) and request throughput require distinct units and measurement boundaries. Increasing concurrency can trade response latency for capacity. A mean memory access time cannot establish application p95 latency (the 95th percentile of a specified latency distribution).
- **DevOps and platform engineering:** compare configured and achieved rates only under the same workload and resource scope. Do not confuse installed memory size with memory throughput, or a hardware metric with an application objective.
- **ML engineering and AI infrastructure:** raw model-weight size and a known sustainable data rate give a transfer-only estimate. For example, one hypothetical read of 2 GB at 20 GB/s takes 0.1 s, with no startup or compute. This is not tokens/s: caching, repeated reads, actual precision and layout, acceleration, computation, batching and interconnect traffic matter. GPU memory and accelerator bandwidth are separate later topics.

## 12. Guided practical activity — paper timing ledger

**Goal:** turn the hit/miss and traffic analysis from earlier lessons into a transparent timing prediction, then independently verify it. Materials: paper, pencil, optional ordinary calculator; no software installation. Allow roughly 20–30 minutes as a study suggestion. Use the supplied data only. Do not run memory allocation, stress tests, direct memory inspection or privileged commands; do not change memory settings. If using a previously approved calculator, use it solely for arithmetic.

### Activity A — attach synthetic time to a cache trace

Model M, configuration D from lesson 08: 9-bit byte addresses, 512 B backing memory, 16 B data capacity, four direct-mapped sets, 4 B line size, cold state, one-byte reads, no prefetch or writes. For this activity attach `h=2 ns` to every request and `p=18 ns` to each miss, assume full serial processing and no gaps. These timing values are independent synthetic inputs, not simulator outputs.

Sequence: `8,9,24,8,10,11` (decimal).

1. Before checking, draw four invalid cache slots. Calculate each block number using floor(address/4), and set index as block mod 4. Record the resident before and after each request. Decide hit/miss based on block identity.
2. On a hit record 2 ns, on a miss record 20 ns (lookup plus extra penalty). Add individual durations. Divide by six.
3. Independently count H and M, calculate `m=M/6` and use `2+m×18`.
4. Calculate fill traffic (4 B per miss); compare with six requested bytes. Do not call the fill volume actual DRAM traffic.
5. Repeat with configuration A (two sets, two ways, exact LRU), cold reset. Compare results without changing synthetic timing inputs. Explain why equal hit times are a modeling choice, not a real architectural guarantee.

Blank ledger (expand to six rows per configuration):

| Step | Address | Block | Set | Resident state before | H/M | Victim | State after | Duration (ns) |
|---|---|---|---|---|---|---|---|---|
| ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ |

Expected results, only after the prediction:

| Step/address | D block/set | D outcome | D set 2 after | A block/set | A outcome | A set 0 MRU→LRU |
|---|---|---|---|---|---|---|
| 1 / 8 | 2/2 | M | 2 | 2/0 | M | 2 |
| 2 / 9 | 2/2 | H | 2 | 2/0 | H | 2 |
| 3 / 24 | 6/2 | M | 6 | 6/0 | M | 6,2 |
| 4 / 8 | 2/2 | M | 2 | 2/0 | H | 2,6 |
| 5 / 10 | 2/2 | H | 2 | 2/0 | H | 2,6 |
| 6 / 11 | 2/2 | H | 2 | 2/0 | H | 2,6 |

| Metric | D | A |
|---|---:|---:|
| Hits | 3 | 4 |
| Misses | 3 | 2 |
| Valid evictions | 2 | 0 |
| Fill payload | 12 B | 8 B |
| Sum of modeled durations | 66 ns | 48 ns |
| AMAT | 11 ns | 8 ns |

Check: D `3×2+3×20=66`; A `4×2+2×20=48`. Using the penalty method gives `2+(3/6)×18=11` and `2+(2/6)×18=8`. The fixed timing comparison isolates miss-count changes. It does not establish actual elapsed time, hit time or speedup on a physical CPU.

### Activity B — transfer and overlap worksheet

For an invented transfer of 48 MB at 12 GB/s with 5 µs separate startup, predict transfer-only and total duration. Then convert total duration into seconds and verify by subtracting startup and multiplying the remaining interval by 12 GB/s. Expected: 4 ms payload duration; 4.005 ms total; `0.004005 s`; multiplication recovers 48,000,000 B.

Next draw a schedule for four 32 B requests, each taking 80 ns. Compare serial issue at 0,80,160,240 ns with independent issue at 0,40,80,120 ns, under the same idealized resource assumptions as Section 10. Predict completion times, elapsed duration, and finite-run payload rate. Expected: serial ends at 320 ns; independent ends at 200 ns; both move 128 B; rates 0.4 and 0.64 GB/s. Individual latencies stay 80 ns. Explain why the independent schedule has better aggregate throughput.

### Activity C — record independent verification and discrepancies

Use the [learning-notes workbook](learning-notes.md), entry 8.10. Submit one fresh example of your own transfer and timing inputs (different from those above), predicted outputs, independently checked results, and a dependent-versus-streaming comparison. Keep original work before corrections.

| Evidence field | Your record |
|---|---|
| Date, model/configuration, exact inputs and scope | ___ |
| Predicted formula, substitution, units and result | ___ |
| Independent method / paper-card execution | ___ |
| Evidence location and route (paper or reference calculation) | ___ |
| First discrepancy / root cause / correction | ___ |
| Fresh retest result and explanation | ___ |
| Engineering trade-off and remaining unknowns | ___ |
| Mastery score (0/1/2) and evidence | Not assessed |

A calculation is a prediction or reference-model output, not a hardware observation. If you consult the expected answers before attempting, label the attempt guided and use fresh inputs for independent mastery. Never report synthetic values as measured. No physical cache timing is required or requested here.

## 13. Common mistakes and systematic troubleshooting

| Symptom | Likely conceptual error | Verification action |
|---|---|---|
| 25% misses entered as 25 | Percentage used as fraction | Divide by 100 before multiplying penalty |
| 40 ns total miss treated as extra 40 ns | Timing contract confused | Draw hit and miss timelines; use weighted paths |
| 5% global L2 misses multiplied by 20% | Wrong denominator | Rebuild request ledger and compute conditional fraction |
| 64 MiB treated as 64 MB | Prefix mismatch | Convert both operands to bytes and bytes/s |
| Rate converted from Gb/s without dividing by 8 | Bit/byte mismatch | Write units on each step |
| Startup added to a rate already covering startup | Double counting | Mark start/end events of the reported rate |
| Peak bandwidth presented as achieved rate | Unsupported measurement claim | Label theoretical, reported, predicted or measured |
| More channels claimed to halve every latency | Aggregate rate confused with individual delay | Draw a dependency chain and compare with a stream |
| AMAT multiplied by requests and called CPU runtime | Overlap and other work ignored | State serial/no-gap assumptions or leave runtime unknown |
| Cache model output called nanoseconds | Functional simulator mistaken for timing instrumentation | Attach explicitly synthetic timings; do not invent observations |
| Zero requests reported as 0% miss rate | Undefined denominator | Record not applicable/undefined, not zero |

Debug in this order: (1) define the population and endpoints; (2) write all input units; (3) check feasible counts and rate positivity; (4) draw the allowed paths; (5) substitute values; (6) verify by a different expression or count ledger; (7) check the magnitude and range; (8) document the first discrepancy, correction and fresh retest. If actual system details are unavailable, leave them unknown and continue with supplied models. Never escalate permissions to obtain a teaching measurement.

## 14. Independent practice questions

Attempt each without the key. For every numerical answer show units, intermediate steps and a second check where possible. For conceptual answers explain the mechanism rather than merely name a term.

1. Explain latency, bandwidth and request throughput. Can two systems have equal per-request latency but different throughput?
2. Convert 3 ms into µs and ns; convert 48 Gb/s into decimal GB/s of the same payload.
3. Compute the transfer-only duration for 150 MB at 25 GB/s.
4. Compute duration for 96 MiB at 12 GiB/s. Give exact seconds and ms.
5. Transfer 40 MB at sustained 10 GB/s with an additional nonoverlapping 7 µs startup. Compute total time.
6. A reported rate of 5 GB/s was calculated from all elapsed time for an operation transferring 20 MB. Compute elapsed time. Should a startup delay already included in the rate be added again?
7. 200 MB delivered in 20 ms. Compute average payload rate. With an assumed same-scope peak of 16 GB/s, give the achieved-to-peak ratio for this synthetic example.
8. h=3 ns, miss fraction 0.20, additional penalty 45 ns. Calculate AMAT two ways using 100 requests.
9. h=3 ns, 20% misses, total miss time 45 ns. Calculate AMAT and explain the difference from question 8.
10. A cache has 45 hits and 5 misses, each lookup 2 ns and extra miss penalty 30 ns. Calculate AMAT and serial no-gap total duration.
11. A run has no requests. Are the observed hit rate, miss rate and AMAT 0? Explain.
12. L1 h1=2 ns, m1=0.30; L2 h2=4 ns, conditional m2=0.20; extra p2=50 ns. Calculate nested AMAT and verify via 100-request path counts.
13. 250 original requests, 200 L1 hits, 40 L2 hits among the remaining requests. h1=1 ns, h2=6 ns, p2=75 ns additional. Find local L2 miss fraction, global miss fraction and AMAT.
14. A mean target is 4 ns. h=1 ns and p=60 ns extra. Derive the maximum miss fraction and minimum hit fraction.
15. At a fixed 2.5 GHz, convert 80 ns into equivalent cycles and determine clock period. Explain why this is not an automatic CPI increase.
16. Three 64 B requests each take 50 ns. Serial issue at 0,50,100 ns; independent issue at 0,25,50 ns. Under ideal overlap assumptions compute the two elapsed times and payload rates.
17. Compare cache A (h=1 ns, m=0.15) and B (h=3 ns, m=0.08), each with additional 50 ns penalty. Which has lower modeled AMAT? Is higher associativity automatically better?
18. A 32 B useful payload requires four modeled 64 B fills. Distinguish requested bytes from line-fill bytes and explain why neither establishes total memory-controller traffic on a real processor.
19. A pointer chain and a scan both traverse a data structure. Which can be more latency-sensitive and why? Give two conditions that can limit the scan.
20. A colleague uses an educational hit/miss simulator and reports 0.4 ns measured L1 latency without timing instrumentation. Explain how to correct the evidence claim and what to defer.

## 15. Worked answers and independent verification

Use only after recording your attempts. These are derived reference answers, not learner evidence.

**Q1.** Latency is elapsed time per operation; bandwidth is bytes/time; request throughput is completed operations/time. Equal 60 ns requests can produce different group rates when independent requests overlap. Define the endpoint and payload.

**Q2.** `3 ms = 3000 µs = 3,000,000 ns`. `48 Gb/s / 8=6 GB/s` for the same bits. Reverse by multiplying by 8 or dividing time by 1000 as appropriate.

**Q3.** `150×10^6/(25×10^9)=0.006 s=6 ms`. Check: 25 GB/s × 0.006 s = 0.15 GB = 150 MB.

**Q4.** `12 GiB/s=12×1024=12,288 MiB/s`. `96/12,288=1/128 s=7.8125 ms`. The exact seconds fraction is 1/128.

**Q5.** `40/10,000 s=0.004 s=4 ms`. `7 µs=0.007 ms`; total 4.007 ms. Subtract startup to recover the transfer interval.

**Q6.** `20×10^6/(5×10^9)=0.004 s=4 ms`. No extra startup: the provided elapsed-average rate already includes it.

**Q7.** `200×10^6/(20×10^-3)=10×10^9 B/s=10 GB/s`. `10/16=0.625=62.5%`. This is a synthetic ratio, not a benchmark.

**Q8.** `3+0.20×45=12 ns`. Hits: 80×3=240 ns; misses: 20×48=960 ns; `(240+960)/100=12 ns`.

**Q9.** `0.80×3+0.20×45=2.4+9=11.4 ns`. Extra penalty is 42 ns rather than 45 ns; `3+0.20×42=11.4 ns`.

**Q10.** `m=5/50=0.10`, AMAT `2+0.10×30=5 ns`. `45×2+5×32=90+160=250 ns` under serial, no-gap assumptions. Divide by 50 to verify.

**Q11.** All three observed means/rates are undefined: zero denominator. Counts can be zero; rates are not automatically zero. A separately assumed model parameter may still be defined, but it is not observed.

**Q12.** `2+0.30×(4+0.20×50)=2+0.30×14=6.2 ns`. Of 100 requests, 70 hit L1 at 2 ns, 24 hit L2 at 6 ns, 6 go lower at 56 ns. `(140+144+336)/100=6.2 ns`.

**Q13.** L1 misses=50, L2 misses=10; conditional `m2=10/50=0.2`, global miss=10/250=0.04. `m1=50/250=0.2`. `1+0.2×(6+0.2×75)=5.2 ns`. Check `(200×1+40×7+10×82)/250=(200+280+820)/250=5.2 ns`.

**Q14.** `m≤(4−1)/60=3/60=0.05`; at least 95% hits. Substitution: `1+0.05×60=4 ns` exactly.

**Q15.** `T_clk=1/2.5=0.4 ns`; `80×2.5=200` equivalent periods. CPI requires retired instruction counts and actual elapsed cycles. Overlap and unrelated work prevent automatic stall attribution.

**Q16.** Serial completes at 50,100,150 ns; independent at 50,75,100 ns. Total payload=192 B; serial `192/150 ns=1.28 GB/s`; independent `192/100 ns=1.92 GB/s` (1 B/ns = 1 GB/s). Every request still takes 50 ns.

**Q17.** A=`1+0.15×50=8.5 ns`; B=`3+0.08×50=7 ns`. B is lower in this model. Associativity can alter both hit time and miss fraction and is not guaranteed to improve all traces or real performance.

**Q18.** Requested useful payload 32 B; line fills `4×64=256 B`; 8 times the requested payload, at that boundary. Actual traffic may include writes, prefetched data, cache-to-cache service or other requests, so neither establishes DRAM traffic.

**Q19.** A dependent chain can have a critical sequence of waits because the next address is not yet known. A known-address scan can issue independent reads and exploit locality; memory channels, contention, compute, translation or available request concurrency may limit it. Measurement is needed to decide.

**Q20.** Hit/miss output is a functional observation only if an actual simulator run took place. A chosen synthetic latency is a model parameter; AMAT calculated from it is predicted/reference output, not measured hardware latency. Leave physical timing unknown and defer authorized instrumentation to the performance module.

## 16. Fresh mastery assessment and remediation

Attempt these three new scenarios and a workload comparison independently. All timing assumptions must be stated, not merely the answer. Cover the key until your original attempt is recorded. If you have already seen it, use a new set of numbers with the same conceptual requirements.

### M1 — transfer, units and startup

A transfer moves 72 MiB at a sustained payload rate of 9 GiB/s. Separate startup is 4 µs. Assume constant rate, no overlap between startup and transfer. Find byte count, transfer-only duration in seconds and ms, and total duration. Verify by multiplying the transfer-only duration by the rate. Explain why the number is not necessarily the time of a real application.

### M2 — single-level timing contract

There are 120 modeled accesses, 102 hits. Every lookup takes 2 ns, every miss has an additional 36 ns penalty. Find hit/miss fractions and AMAT; verify with path totals. Then reinterpret 36 ns as total miss time, with the same counts and hit time, and recompute. Explain why the result changes.

### M3 — nested timing and cycles

A serial two-cache hierarchy has 160 original reads, 120 L1 hits and 30 L2 hits among the forwarded requests. L1 lookup is 1 ns; L2 lookup is an additional 6 ns; further lower-memory penalty is 64 ns. Compute local rates and global miss fraction, nested AMAT and weighted path equivalent. At a fixed 2 GHz express the mean as equivalent clock periods per access; state why it is not the measured CPI.

### M4 — workload reasoning (required explanation)

Draw a serial chain of four dependent reads and a sequence of four independently addressable reads. Use the same hypothetical latency in both and state when overlapping independent accesses could increase throughput. Explain a locality or channel trade-off, identify one potential alternative bottleneck, and say what measurement would be needed later. Distinguish predicted timing from actual observations.

### Assessor key (only after independent work)

M1: `72×2^20=75,497,472 B`, rate `9×1024=9216 MiB/s`. `72/9216=1/128 s=7.8125 ms`, total `7.8165 ms`. Reverse multiplication gives 72 MiB. The model excludes actual device setup, computation, contention and varying rate except the specified startup.

M2: misses=18; hit fraction 102/120=0.85, miss fraction 0.15. Additional case `2+0.15×36=7.4 ns`; path check `(102×2+18×38)/120=(204+684)/120=7.4 ns`. Total-miss case `(102×2+18×36)/120=852/120=7.1 ns` (extra penalty 34 ns). The difference is avoiding counting lookup twice.

M3: L1 hits 75%, miss 25%; L2 lookups 40, hits 75%, misses 25% conditional; global miss=10/160=6.25%. Mean `1+0.25×(6+0.25×64)=6.5 ns`. Path check `(120×1+30×7+10×71)/160=(120+210+710)/160=1040/160=6.5 ns`. At 2 GHz mean is 13 equivalent clock periods per access, not CPI or measured stall count.

M4: dependent addresses await prior results; independent addresses can be known ahead and may overlap if hardware permits. A correct explanation names a latency-sensitive chain and bandwidth-sensitive stream as conditional tendencies; explains limits such as saturation, locality, queues or compute; specifies the proposed future measurement's scope, workload and metric. No actual measurement is needed for this assessment.

### Mastery gate

Use the established module 0/1/2 scale: 0 = cannot yet perform, 1 = correct only with guidance or incomplete explanation, 2 = independently correct with explanation and verification. Mastery for this topic requires all three fresh numerical scenarios, stated timing contracts and the workload reasoning explanation independently correct. The additional practice and guided activity prepare you; they do not compensate for a missed core outcome. Safety and evidence integrity are mandatory. For an incorrect response, retain the first attempt, identify the earliest error, correct it with a different method, and retest on fresh inputs. Do not report a score based on copying the key.

| Competency | Independent evidence | Score/status |
|---|---|---|
| Transfer/units/startup | M1 with reverse check | Not assessed |
| Single-level AMAT | M2 with both penalty meanings | Not assessed |
| Nested AMAT and cycles | M3 with conditional and path calculations | Not assessed |
| Latency versus bandwidth reasoning | M4 with diagram and trade-off | Not assessed |
| Safety/evidence integrity | Paper record and honest evidence class | Not assessed |

## 17. Summary and next-lesson handoff

- Latency is elapsed duration for a specified operation; bandwidth is payload per time. Request throughput uses operations/time.
- With positive sustained rate and a declared payload phase, transfer duration is D/B_rate; add only separate nonoverlapping startup time.
- Under the serial fixed-cost timing model AMAT = h+m×p, where p is additional after lookup. Total miss duration must instead be weighted directly. Nested AMAT uses conditional miss rates.
- A cache's hit probability, lookup delay and penalty together determine the modeled average. A model's mean is not an application tail latency or physical benchmark.
- Clock-period conversion expresses a duration in equivalent cycles; it does not determine CPU stalls or CPI.
- Overlap can improve aggregate rate without changing individual latency, but resources and dependencies matter. Keep predicted, reference and measured evidence distinct.

Record your independent example and evidence in the learning-notes workbook. Once the topic's core evidence reaches 2, the next scheduled topic is `11-alignment-padding-and-contiguous-memory.md`. It uses address and cache-line reasoning to introduce aligned addresses, padding, record layouts and contiguous data. Do not jump into advanced OS memory management or benchmark design yet.
