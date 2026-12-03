# 01 — Latency, Throughput, Capacity and Utilization

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C06-System Performance Engineering and Integrated Assessment/`  
**Module:** `17-System-Performance-Measurement-and-Troubleshooting/`  
**Lesson:** `01-latency-throughput-capacity-and-utilization.md`

## 1. Learning objectives and prerequisite readiness

Imagine two computers processing customer documents. The first returns each document quickly, but handles only a few documents at once. The second processes many documents simultaneously, but individual customers sometimes wait longer. Which computer performs better? The answer depends on what the workload requires. Performance is not a single number.

This lesson introduces the language used to describe system performance. You will learn to distinguish the time taken by an operation, the amount of work completed per unit of time, the sustainable amount of work a system can handle, and the fraction of a resource being used.

By the end, you should be able to:

- Define latency, throughput, capacity and utilization, with appropriate units and denominators.
- Explain how requests enter a system, wait, receive service and finish.
- Distinguish waiting time, service time and response time; arrival rate, completed throughput and successful throughput.
- Calculate utilization for one resource and a simple group of equivalent resources.
- Explain concurrency, queue length, backlog, saturation and errors.
- Calculate a mean and a nearest-rank percentile, and recognize the limitations of small samples.
- Interpret a supplied overload scenario without prematurely asserting which hardware resource is responsible.
- Connect the metrics to software, data processing, ML inference and training workloads.

### 1.1 Prerequisite check

Review Modules 01, 04, 05, 08 and 13 as necessary: a computer system, CPU execution, memory, processes and network communication. You only need addition, subtraction, multiplication, division, percentages and simple time units. No programming or advanced statistics is required.

Before beginning, answer these questions:

1. What is a process? Name two resources a process may need.
2. How does RAM differ from persistent storage?
3. What does it mean when a computer sends a request to another computer?
4. How many milliseconds are in one second?
5. What percentage is 3 out of 5?

**Readiness answers:** A process is an executing instance of a program, with execution state and resources; it may use CPU time and memory. RAM holds working data, whereas persistent storage retains data beyond ordinary power loss when properly written. A network request asks another system to perform an operation or return information. One second is 1,000 ms; 3/5 × 100 = 60%. Revisit only the relevant prerequisites if these are unclear.

### 1.2 Learning method and safety

Read each explanation, reproduce the diagrams and calculations, complete the guided paper activity, then attempt the independent exercises and mastery check without looking at the answers. Use paper, a calculator or an existing private text editor. All numerical datasets in this lesson are **SUPPLIED-SYNTHETIC** (fictional teaching inputs); arithmetic derived from them is **CALCULATED**. The ideal service models are theoretical illustrations, not measured hardware behavior. No live benchmark, network request, installation, system change, administrator privilege or paid service is required. Do not deliberately overload a device. Follow the module README's safety and evidence contract.

## 2. What system performance means

A **workload** is the work presented to a computing system under specified conditions: for example, converting 1,000 documents of a defined size, answering requests for a fixed model, or reading a particular dataset. A **resource** is something the system uses to do that work, such as CPU time, memory, storage or network capacity.

Performance describes how effectively the system completes the workload. Correctness is a separate requirement: returning an incorrect answer quickly is not a useful improvement.

| Metric | Question it answers | Typical units |
|---|---|---|
| Latency | How long does one operation take? | ms/operation (elapsed duration in ms), s |
| Throughput | How much work finishes in an interval? | requests/s, records/s, MB/s |
| Capacity | How much can be stored or sustainably handled under specified conditions? | GB, GiB, requests/s, concurrent jobs (as defined) |
| Utilization | What fraction of a defined resource is busy or occupied? | % or dimensionless fraction |
| Concurrency | How many operations are in progress at an instant? | requests, jobs |
| Queue length | How many operations are waiting at an instant? | requests, jobs |
| Saturation | Is there work that cannot immediately obtain a required resource? | waiting jobs, queue delay, stalled-time fraction, depending on resource |
| Errors | How many operations fail, or what fraction fail? | count, errors/s, % |

Do not compare quantities just because their numerical values are similar. A latency of 100 ms and a throughput of 100 requests/s measure entirely different things. A utilization of 80% is incomplete information until the resource and denominator are known.

## 3. Latency — how long one operation takes

### 3.1 Definition and everyday analogy

Latency is the elapsed duration between two defined events for one operation. For a customer ordering food, it might mean the time between submitting an order and receiving the meal. For an application request, it might mean the time between a client sending the request and receiving the complete response. The start and end points define what is included.

A server-side request duration need not equal client-observed latency. Network transfer, intermediate components, client-side work and retries may be included in one boundary but excluded from another.

### 3.2 Internal working mechanism

```text
Client                  Service boundary
  |                         |
  |---- request ----------->| arrival
  |                         v
  |                     [ Waiting queue ]
  |                         |
  |                         v start
  |                     [ Worker ]
  |                     CPU / RAM / I/O / dependencies
  |                         |
  |<--- response -----------| finish
  v
Client receives result
```

A worker is an execution slot in this conceptual model. Real applications may use threads, processes, asynchronous tasks or multiple services. An operation can wait for a worker, execute CPU instructions, access memory, perform I/O or wait for a dependency. A worker's elapsed service duration can include internal waiting; it is not necessarily CPU execution time.

For a simplified single-queue service with one service stage:

- **Waiting time:** time from arrival to the start of service.
- **Service time:** elapsed time from service start to finish, under the stated model.
- **Response time:** time from arrival to finish, within the service boundary.

Real systems can have several queues, overlapping stages and different definitions of service time. Always name the measurement boundary.

### 3.3 Mathematical relationships

Let `a` = arrival timestamp, `b` = start timestamp and `c` = finish timestamp. All three use a common clock and the same time unit. Assume `a ≤ b ≤ c`, with no cancellation and no unaccounted interval.

$$
W=b-a,\qquad S=c-b,\qquad L=c-a=W+S
$$

`W` is waiting time, `S` is service duration and `L` is response latency. Subtracting timestamps produces an elapsed duration, not an absolute time of day.

**Worked example 1:** A request arrives at 0 ms, starts at 20 ms and finishes at 80 ms.

```text
Time (ms)  0           20                                   80
           |-- waiting --|---------- service ----------------|
           |---------------- response latency ---------------|
           arrival       start                              finish
```

1. Waiting: 20 − 0 = **20 ms**.
2. Service: 80 − 20 = **60 ms**.
3. Response latency: 80 − 0 = **80 ms**.
4. Cross-check: 20 + 60 = 80 ms.

The request spent one-quarter of its response duration in the initial queue. Improving only that queue cannot remove the remaining service duration. Whether the 60 ms is CPU work, storage wait or another mechanism is unknown.

### 3.4 Three requests and one worker

Assume first-come-first-served execution, one worker, no interruption, and exactly 60 ms of service per request.

| Request | Arrival (ms) | Start (ms) | Finish (ms) | Waiting (ms) | Service (ms) | Response (ms) |
|---|---:|---:|---:|---:|---:|---:|
| A | 0 | 0 | 60 | 0 | 60 | 60 |
| B | 20 | 60 | 120 | 40 | 60 | 100 |
| C | 40 | 120 | 180 | 80 | 60 | 140 |

```text
Time (ms)     0       20      40      60      80     100     120     140     160     180
Worker        |--------- A -----------|--------- B -----------|--------- C -----------|
Arrivals      A       B       C
```

The worker is equally fast at serving every request. B and C take longer because they wait for earlier work. Their average response latency is `(60 + 100 + 140) / 3 = 100 ms`.

If a dashboard showed only 60 ms of service duration, it would hide the waiting experienced by B and C. Conversely, a large total latency alone does not reveal the exact resource that caused it.

## 4. Throughput — completed work per unit of time

### 4.1 Meaning and units

Throughput measures a rate of work at a specified boundary. It answers how many requests, records, bytes, tokens or other defined units are completed in a time interval. In this lesson, unqualified completed throughput includes successful and failed completions. Other contexts may count arrivals or use a different definition: state the numerator explicitly.

A count is not a rate. Completing 100 requests means little without knowing whether it took five seconds or five hours.

$$
Q=\frac{N}{T}
$$

- `Q`: completed throughput, e.g. requests/s.
- `N`: completed units of the specified work.
- `T`: positive elapsed measurement interval, in seconds when reporting per-second rates.

The numerator and denominator must describe the same scope and window. If the duration is zero or unknown, the rate is undefined or unknown, not zero.

### 4.2 Arrival rate, completed throughput and useful work

Distinguish the following:

- **Offered or arrival rate:** new attempts presented to the measured boundary per second.
- **Admitted rate:** attempts accepted into the measured system per second.
- **Completed throughput:** terminal completions per second, including failures when the metric contract specifies that.
- **Successful throughput:** successful completions per second.
- **Goodput:** useful completed work per second. For the basic fixtures here, success means a correct result and there is no separate deadline constraint, unless stated. In real systems, useful work may additionally need to meet deadlines, quality requirements or deduplication rules. A success status alone may not verify semantic correctness.

A retry may be a separate attempt but not a separate useful user outcome. Count consistently at the chosen boundary. Arrival and completion counts can differ within one window because operations remain outstanding, are rejected or canceled, or were already in progress when the window started.

### 4.3 Worked example 2 — 90 successful requests

A fictional service completes 100 attempts over 5 seconds: 90 correct results and 10 failed completions. Assume these are all the arrivals in the same window, no outstanding work at either boundary, no duplicates and all correct results are useful.

$$
Q_{completed}=\frac{100}{5}=20\ \text{requests/s}
$$

$$
Q_{successful}=\frac{90}{5}=18\ \text{requests/s}
$$

The failure count is 10. The completion-based failure fraction is:

$$
E=\frac{N_{failed}}{N_{completed}}\times100\%=\frac{10}{100}\times100\%=10\%
$$

Here `E` is a percentage of completed attempts. Errors per second would instead be `10 / 5 = 2 errors/s`. An arrival-based failure fraction requires outcomes for the arrival population; do not use the completion denominator for that metric without justification.

**Interpretation:** 20 completed requests/s is not the same as 20 useful requests/s. Goodput is 18 requests/s under the fixture contract. If 15 of the 90 correct responses also missed a required deadline, deadline-qualified goodput would instead be `(90 − 15) / 5 = 15 requests/s`.

### 4.4 Why latency and throughput are different

Return to the three-request example. Now provide two independent workers, each taking 60 ms per request. Assume no extra coordination, shared-resource contention or change to service duration.

| Request | Worker | Arrival (ms) | Start (ms) | Finish (ms) | Waiting (ms) | Response (ms) |
|---|---|---:|---:|---:|---:|---:|
| A | 1 | 0 | 0 | 60 | 0 | 60 |
| B | 2 | 20 | 20 | 80 | 0 | 60 |
| C | 1 | 40 | 60 | 120 | 20 | 80 |

Over the same 180 ms window both systems complete all three requests, so both report `3 / 0.18 ≈ 16.67 requests/s` for this finite workload. The two-worker system finishes earlier, but a fixed-window comparison cannot show its maximum capacity because there are only three requests available. Average latency falls from 100 ms to `(60 + 60 + 80)/3 ≈ 66.67 ms`, while the 60 ms service duration is unchanged.

Under ideal continuously available independent work, one worker with a fixed service time of 0.06 s can complete about `1 / 0.06 ≈ 16.67 requests/s` in the long run. Two such workers can ideally sustain about 33.33 requests/s. These are model ceilings, not measurements or promises about real machines.

## 5. Capacity — how much work or data a system can handle

Capacity is always specific to a quantity, configuration and condition.

### 5.1 Two different meanings of capacity

| Type | Example | Interpretation |
|---|---|---|
| Storage or memory capacity | 16 GiB RAM; 500 GB volume | Amount that can be held, subject to accounting and overhead |
| Sustainable service capacity | 25 correct requests/s for a defined request mix and response requirement | Rate that can be maintained while meeting stated conditions |
| Concurrent-operation capacity | At most 8 admitted jobs at once | A limit on simultaneous work, not automatically a throughput rate |

A 500 GB storage device does not tell you how many MB/s it can read. Similarly, the number of CPU cores does not directly tell you how many application requests per second the system can complete.

### 5.2 Reference capacity and workload conditions

Suppose a fictional reference test established sustainable capacity of 25 correct requests/s for one fixed workload, configuration, acceptable latency and error fraction. Current useful throughput is 18 requests/s for the same work and constraints.

$$
R=\frac{Q_{useful}}{C_{reference}}\times100\%
=\frac{18}{25}\times100\%=72\%
$$

`R` is use of the reference **service rate**, not CPU busy time. `C_reference` is the stated sustainable capacity in requests/s, not a universal hardware maximum. The arithmetic difference is `25 − 18 = 7 requests/s` of nominal reference-rate headroom. It does not guarantee that bursts, larger requests, changed software or different latency requirements can be handled.

Sustainable capacity must be evaluated over a meaningful duration, with a stable backlog and acceptable quality, latency and errors. A momentary peak is not enough. If work characteristics change, re-evaluate the reference; do not label an old capacity figure as a current verified result.

## 6. Utilization — how much of a resource is used

### 6.1 Busy-time utilization

For one simple resource that is either busy or idle, busy-time utilization is the fraction of the observation window for which it is busy.

$$
U=\frac{B}{T}\times100\%
$$

`B` is busy time, `T` is positive elapsed time, both in the same units. A resource may be busy doing useful work, overhead or work that eventually fails. Busy does not mean efficient.

**Worked example 3:** A fictional resource is busy for six of ten seconds.

```text
Each cell represents 1 second.
Time slot:  1 2 3 4 5 6 7 8 9 10
State:      B B I B I B B I B I
B = busy, I = idle
```

Count six busy cells. `6 s / 10 s × 100% = 60%`. Idle time is four seconds, or 40%. These sum to 100% because this simple model has exactly two mutually exclusive states.

### 6.2 Aggregate utilization for several equivalent resources

For `m` equivalent resource slots available for the entire interval, the available resource-time is `m × T`. Sum busy time over all slots.

$$
U_{aggregate}=\frac{\sum_{i=1}^{m} B_i}{mT}\times100\%
$$

Assume four fictional CPU-like slots, observed for ten seconds each:

| Slot | Busy time (s) | Available time (s) | Individual busy fraction |
|---|---:|---:|---:|
| 1 | 10 | 10 | 100% |
| 2 | 2 | 10 | 20% |
| 3 | 0 | 10 | 0% |
| 4 | 0 | 10 | 0% |
| Total | 12 | 40 | 30% |

The total resource-time is 40 slot-seconds, not ten seconds. Aggregate utilization is `12/40 × 100 = 30%`. Slot 1 is nevertheless busy throughout the window. Aggregate averages can hide a serial constraint. Real CPU accounting, logical processors, quotas and tool normalization require separate interpretation in Lesson 04.

### 6.3 Occupancy and rate-based utilization

Not all resource percentages measure busy time. Some represent occupied capacity (such as storage space used), and others compare a measured rate with a relevant reference rate. For a fictional 100 GB volume with 70 GB occupied, simple occupancy is `70/100 × 100 = 70%`. The volume could be doing no I/O at that moment. This percentage does not tell you how fast it reads or writes.

| Metric reported | Numerator | Denominator |
|---|---|---|
| Simple worker busy fraction | Busy seconds | Available worker-seconds |
| Storage occupancy | Occupied bytes | Defined storage capacity in bytes |
| Rate relative to reference | Achieved work/s | Reference work/s for matched work |

These percentages are not interchangeable. Never interpret every OS or hardware metric labeled utilization as the same quantity. The later resource lessons cover platform-specific definitions.

## 7. Concurrency, queueing and saturation

### 7.1 Concurrency is not necessarily parallel execution

Concurrency is the number of operations in progress at a specified boundary at one instant, which may include waiting and executing work. Here we count admitted but unfinished requests. Parallel execution means operations are actually executing simultaneously. Three outstanding requests on a one-worker system can be concurrent even though only one receives service at a time.

Queue length is the number waiting for a defined resource, excluding requests in service under our simple queue definition. Backlog may mean total outstanding work; define it explicitly rather than using it interchangeably with queue length.

At 50 ms in the three-request, one-worker example, A is in service, B and C are waiting. There are three outstanding requests and two queued requests.

### 7.2 How a backlog grows

For an interval with no rejection after admission, cancellation or other uncounted departure, and the same work boundary for all counts:

$$
B_{end}=B_{start}+A-D
$$

`B_start` and `B_end` are outstanding requests at the boundaries, `A` is newly admitted work and `D` is all terminal completions. Each quantity is a count, not a rate. Include any other departure separately if the assumptions do not hold.

In the following theoretical replay, an ideal worker can complete 4 requests per 10-second window. Six new requests are admitted at the beginning of each window; every completion is correct, there is no cancellation, and the worker is never starved. Start with zero outstanding requests.

| Window | Starting backlog | Admitted | Completed | Ending backlog |
|---|---:|---:|---:|---:|
| 1 | 0 | 6 | 4 | 2 |
| 2 | 2 | 6 | 4 | 4 |
| 3 | 4 | 6 | 4 | 6 |

```text
Ending outstanding requests (each # = 1 request)
Window 1 | ##       2
Window 2 | ####     4
Window 3 | ######   6
```

Admission rate is 0.6 requests/s; completion rate is 0.4 requests/s. The difference of 0.2 requests/s accumulates to two additional outstanding requests per ten seconds. With an unbounded queue and the stated conditions, the backlog continues growing. Real systems may have finite queues, timeouts, rejected requests or changing service rates, so growth is not guaranteed indefinitely.

### 7.3 Utilization versus saturation

Saturation concerns excess demand that a resource cannot immediately serve, commonly seen as waiting, a growing queue or stalls. It is not simply a high busy percentage. A resource may remain busy servicing useful work without a persistent queue; a resource may also have bursts of waiting even when its long-window average utilization is moderate.

For example, a busy worker with no waiting jobs at a sampled instant is not proof of persistent saturation. A 50% average over an interval can hide a short burst during which all slots are busy and several requests wait. A low host-level CPU average can coexist with a fully busy individual thread, blocked work, or constrained entitlement.

These are reasons to inspect resource-specific evidence rather than assign a universal threshold such as 80% to every system.

## 8. Average latency and tail percentiles

### 8.1 Arithmetic mean

For `n` completed operations with comparable measured latency values `L_i`:

$$
\bar L=\frac{L_1+L_2+\cdots+L_n}{n}
$$

All latencies must use the same unit, measurement boundary and defined population. If there are no observations, the mean is undefined. Successful and failed request latencies should be examined separately when their meanings differ.

**Worked example 4:** Five successful requests have synthetic latencies `[10, 12, 13, 14, 80] ms`.

1. Sum = 10 + 12 + 13 + 14 + 80 = 129 ms.
2. Count = 5.
3. Mean = 129/5 = **25.8 ms**.

Four requests finish in 14 ms or less. One takes 80 ms. The mean is useful but hides the shape of the distribution.

### 8.2 Percentiles using nearest rank

A percentile describes a position in an ordered distribution. We use the **nearest-rank** method for classroom calculations. For `0 < p ≤ 100` and `n ≥ 1`, sort the data from smallest to largest, then find rank:

$$
k=\left\lceil\frac{p}{100}\,n\right\rceil
$$

The ceiling symbol means round upward to the smallest integer at least as large as the number. Ranks start at 1. The percentile is the value at position `k`. For this method, at least `p%` of the sample lies at or below that value; ties and discrete ranks can cause more than `p%` to do so. Other percentile methods can produce different results.

For the five values above:

| Rank | 1 | 2 | 3 | 4 | 5 |
|---|---:|---:|---:|---:|---:|
| Latency (ms) | 10 | 12 | 13 | 14 | 80 |

- p50: ceiling(0.50 × 5) = 3 → 13 ms.
- p95: ceiling(0.95 × 5) = ceiling(4.75) = 5 → 80 ms.
- p99: ceiling(0.99 × 5) = 5 → 80 ms.

The usual midpoint median for an even sample may differ from nearest-rank p50; state which method you use. With five observations the p95 equals the maximum by this convention. It is not a reliable estimate of long-run tail performance.

### 8.3 Why the tail matters

Consider two fictional sets, each with 20 correct responses. System A has twenty responses of 20 ms. System B has eighteen responses of 10 ms and two responses of 110 ms.

| Metric | A | B |
|---|---:|---:|
| Count | 20 | 20 |
| Mean | 20 ms | (18 × 10 + 2 × 110)/20 = 20 ms |
| Nearest-rank p50 | 20 ms | 10 ms |
| Nearest-rank p95 (rank 19) | 20 ms | 110 ms |
| Maximum | 20 ms | 110 ms |

```text
Mean latency (ms; each # = 10 ms)
A | ##           20
B | ##           20

p95 latency (ms; each # = 10 ms)
A | ##           20
B | ########### 110
```

Both means are identical, yet B has slower tail responses. A real latency objective may care about the fraction of users experiencing slow responses. A percentile is not the average of the slowest requests. Do not average p95 values from separate windows or servers to calculate the combined p95; obtain the underlying compatible observations or an appropriately aggregatable distribution representation. Do not treat a small supplied sample as a population guarantee.

## 9. Why engineers measure these quantities together

A user cares about correct results and how quickly they arrive. An operator also needs to understand the resources producing those results. These are related but different perspectives.

```text
Work offered --> admitted work --> queue --> processing --> completed results
                       |             |           |                  |
                   demand rate     waiting   resource use       useful rate/errors
                                     \_________ elapsed latency __________/
```

The latency arrow here represents the conceptual request duration from queue arrival to completion within this boundary; client-side latency may include earlier and later stages.

Google SRE's golden-signal categories offer a service-level lens: latency, traffic, errors and saturation. Map them to request durations, arrival or completion rates (with definition), failed outcomes and inability to serve additional demand. A complementary resource-oriented lens asks about utilization, excess waiting and resource errors. Neither lens alone establishes causation. You will use CPU, memory, disk, network and GPU evidence in later lessons.

### 9.1 Guided interpretation of a fictional service

All three independent ten-second windows have the same workload type and result contract, no outstanding work initially, all offered requests admitted, no cancellations, and failure counts included in completions. The resource is one fictional worker; the p95 summaries refer only to successful completions and the raw observations are unavailable. They cannot be independently recomputed.

| Metric | Baseline | High demand | Degraded |
|---|---:|---:|---:|
| Arrivals | 80 | 120 | 120 |
| Completed | 80 | 100 | 90 |
| Failed completions | 0 | 5 | 20 |
| Worker busy (s) | 6 | 10 | 10 |
| Successful p95 (ms) | 100 | 240 | 450 |

Calculate before looking at the interpretation:

| Derived metric | Baseline | High demand | Degraded |
|---|---:|---:|---:|
| Arrival rate (requests/s) | 8 | 12 | 12 |
| Completed throughput (requests/s) | 8 | 10 | 9 |
| Goodput (requests/s) | 8 | 9.5 | 7 |
| Completion-based error fraction | 0% | 5% | 22.22% |
| Worker utilization | 60% | 100% | 100% |
| Ending outstanding requests | 0 | 20 | 30 |

For the degraded window, for example, `90 − 20 = 70` correct completions; `70/10 = 7 requests/s`; `20/90 × 100 ≈ 22.22%`; `120 − 90 = 30` outstanding requests. This represents a service degradation in the fixture despite a fully busy worker. The later windows have higher demand than baseline; do not describe them as a controlled like-for-like optimization experiment. The backlog and latency support a waiting/overload hypothesis at the service level, but do not identify a CPU, memory, storage, network or GPU mechanism.

### 9.2 Evidence-based troubleshooting approach

| Observation | Candidate interpretation | What would help distinguish alternatives? |
|---|---|---|
| Latency rises, throughput plateaus, backlog grows | Demand may exceed available service rate | Arrival rate, queue wait, per-stage durations and errors |
| High busy fraction, correct throughput and latency acceptable | Resource may be doing useful work | Workload requirements, variation, waiting and headroom |
| Low busy fraction, slow requests | Work may be blocked, constrained or unevenly distributed | Per-worker activity, dependency timing and resource-specific wait evidence |
| Fast failures, falling mean latency | Mixed populations may hide degraded service | Success/failure latency separately, goodput and errors |

Begin with a clear symptom and measurement contract. Form a hypothesis, describe what it predicts, identify alternative explanations, and select a safe read-only evidence request. An observation such as 100% worker utilization is not a license to change the system. Real incidents, unauthorized systems and missing permissions must be escalated rather than investigated through disruptive experiments.

## 10. Engineering applications and trade-offs

| Workload | Latency example | Throughput example | Important comparison condition |
|---|---|---|---|
| Backend HTTP service | Client request-to-response ms | Correct responses/s | Same endpoint, request mix, response semantics and deadlines |
| Data engineering / ETL | Time for a record or batch to finish | Valid records/s | Same schema, transformations, input sizes and correctness |
| ML inference | End-to-end response ms | Correct requests/s; generated tokens/s | Same model, input/output lengths, quality and measurement boundaries |
| ML training | Duration of one step | Examples/s | Same model, data shape, precision and learning configuration |
| Storage or network transfer | Operation or transfer completion time | Bytes/s | Same unit convention, payload and boundary |

In ML inference, batching can group independent requests to improve device use and throughput, but may introduce waiting and additional memory consumption. In a backend system, adding workers may improve throughput while shared resources become a constraint. Spare capacity can accommodate demand variation, but unused provisioned capacity may incur cost. In a data pipeline, high throughput is not beneficial if transformed records are incorrect.

Example: assume two fictional inference configurations handle the same 100 requests in ten seconds. A returns 98 correct results with successful p95 of 180 ms; B returns 90 correct results with successful p95 of 120 ms. A has 9.8 correct requests/s and B has 9 correct requests/s. If the requirement is at least 9.5 correct requests/s and p95 at most 200 ms, A meets both numeric criteria, B fails goodput. If the requirement changes to p95 at most 150 ms with the same goodput floor, neither meets both. These are classroom requirements, not universal service standards. Output quality, costs and other acceptance requirements must still be verified.

## 11. Guided practical activity — paper service model

**Purpose:** connect latency, completion rate, resource busy time, concurrency and queue growth in a single model. This is a lesson exercise, not the later formal guided lab or project.

**Tools:** paper or a private text editor; calculator optional. No access to an actual service is needed. All input values are supplied synthetic evidence. Use the module's evidence labels and keep original data unchanged.

### Step 1 — Reconstruct a timeline

A single worker serves requests in arrival order. Four requests arrive at 0, 1, 2 and 5 seconds. Each takes exactly two seconds of service. Assume no interruption, every result is correct, and a ten-second observation window starts at time zero. Count all completions by the end of the window; no request arrives exactly at its end.

Write each arrival, start and finish; calculate waiting and response time. Draw a horizontal worker timeline. At time 3.5 s, count outstanding and queued requests.

### Step 2 — Derive metrics

Calculate successful throughput, worker utilization, mean latency, nearest-rank p95, ending backlog and completion-based failure fraction. State units, interval and assumptions.

### Step 3 — Compare two workers

Repeat the timeline with two independent workers; assign each arriving request to an idle worker, using worker 1 when both are idle. Assume no sharing or coordination overhead. Keep the same arrivals, service duration, results and ten-second window. Calculate both workers' busy times, aggregate utilization, mean latency and throughput. Explain why two workers do not double completed throughput in this particular finite window.

### Step 4 — Record and interpret evidence

Use this record in your private notes (do not create a new required curriculum file):

```text
Case alias: lesson-01-paper-service
Evidence label: SUPPLIED-SYNTHETIC / CALCULATED
Scope: fictional service and worker slots
Time window: model time 0–10 s, not a wall-clock observation
Work unit and correctness contract:
Raw arrival times and service assumptions:
Timeline and derived measurements (with units):
Hypothesis and supporting evidence:
Alternative or limitation:
Actual machine performance: UNKNOWN
```

### Worked check — consult after completing the activity

| Request | Arrival (s) | Single worker start/finish (s) | Waiting (s) | Response (s) | Two workers start/finish (s) | Response (s) |
|---|---:|---|---:|---:|---|---:|
| A | 0 | 0 / 2 | 0 | 2 | 0 / 2 (1) | 2 |
| B | 1 | 2 / 4 | 1 | 3 | 1 / 3 (2) | 2 |
| C | 2 | 4 / 6 | 2 | 4 | 2 / 4 (1) | 2 |
| D | 5 | 6 / 8 | 1 | 3 | 5 / 7 (1) | 2 |

At 3.5 s in the single-worker model, B is in service, C is waiting, and A is complete; two are outstanding and one is queued. D has not arrived.

Single worker: busy 8 s; utilization 80%; goodput 4/10 = 0.4 requests/s; mean `(2+3+4+3)/4 = 3 s`; p95 rank 4 = 4 s; ending backlog 0; error fraction 0%. Two workers: worker 1 busy 6 s and worker 2 busy 2 s; aggregate `8/(2×10) = 40%`; mean 2 s; p95 2 s; goodput remains 0.4 requests/s. No request waits in the two-worker model. All four finish before the end in both models, so no extra work is available to reveal greater sustained capacity. Lower latency is the demonstrated theoretical benefit here. The calculations do not show real hardware speed or the cost of adding workers.

## 12. Independent practice and common mistakes

Attempt these independently. Label all inputs synthetic and all answers calculated. Use units, scope and a sentence of interpretation.

1. A request arrives at 100 ms, starts at 145 ms and finishes at 205 ms. Calculate waiting, service and response duration.
2. A service completes 240 attempts in 12 s, 12 fail, and all others are correct and useful. One resource is busy for 9 s. Find completed rate, goodput, completion-based failure fraction and utilization.
3. A stable reference capacity is 50 useful requests/s under specified constraints. Current goodput is 35/s with matching conditions. Find reference-rate fraction and nominal rate headroom. Can you infer CPU utilization?
4. Two windows each last 5 s. Start with 3 outstanding requests. In window 1, 20 are admitted and 18 complete. In window 2, 22 are admitted and 19 complete. Assume no other departures. Find the ending outstanding count for each window and explain whether it is the same as queue length.
5. Sort `[31, 12, 19, 15, 13] ms`. Compute mean, nearest-rank p50 and p95. Explain one limitation.
6. A service's overall mean response duration decreases, but correct throughput falls and the failed fraction rises. Give two possible reasons and explain what evidence you would request before recommending a hardware upgrade.

### Answer guidance

1. Waiting 45 ms; service 60 ms; response 105 ms. Verify 45 + 60 = 105 ms.
2. 240/12 = 20 completions/s; (240−12)/12 = 19 useful requests/s; 12/240 × 100 = 5%; 9/12 × 100 = 75% busy time.
3. 35/50 × 100 = 70%; nominal rate headroom 15 requests/s under the stated reference. CPU utilization is unknown.
4. End window 1: 3 + 20 − 18 = 5. End window 2: 5 + 22 − 19 = 8. This counts all admitted unfinished work, not necessarily only waiting requests.
5. Sorted `[12, 13, 15, 19, 31]`; sum 90 ms, mean 18 ms; p50 rank 3 = 15 ms; p95 rank 5 = 31 ms. Five observations give weak tail evidence.
6. One possibility is rapid failure/rejection reducing the overall mean; another is a changed workload mix, or slow operations still pending and omitted from completion-based latency. Obtain outcome-specific latency, arrival and completion populations, work size, backlog and stage durations; resource-specific evidence is still required. No verified hardware bottleneck follows.

| Common misconception | Correct interpretation |
|---|---|
| High throughput always means low latency. | Parallelism or batching may raise throughput while individual waiting grows. |
| All completions are useful. | Failed, incorrect, late or duplicate work may not satisfy the user contract. |
| Utilization and saturation are identical. | Busy fraction and demand that cannot immediately receive service describe different aspects. |
| 100% utilization proves a hardware fault. | It describes a resource metric; compare useful results, waiting and errors. |
| 30% aggregate utilization means every core is idle most of the time. | Aggregates may hide individual resource constraints. |
| Capacity is a fixed number independent of workload. | Sustainable service capacity depends on workload, environment and acceptance conditions. |
| A p95 is the average of the slowest 5%. | It is a percentile threshold under a specified estimator. |
| A short synthetic exercise proves actual performance. | It demonstrates reasoning and arithmetic, not a real measurement. |

## 13. Learning outcomes and mastery verification

Close the explanations and answer aloud: what does each of the four main metrics measure, what are its units and denominator, and what can it not establish? Draw a request timeline, showing waiting and service. Explain concurrency versus parallel execution, backlog versus queue length, and why both useful throughput and latency matter. Explain why an overloaded queue does not identify its underlying resource mechanism.

### Mandatory roadmap mastery calculation

A fictional service has 120 terminal completions in six seconds; six are failures. All remaining completions satisfy the fixture's correctness and usefulness contract. One resource is busy for four seconds in that same interval.

Calculate all-completion throughput, successful throughput, completion-based failure fraction and busy-time utilization. Then explain whether the supplied numbers establish a bottleneck.

**Answer check (after attempting):**

- All-completion throughput = 120/6 = 20 requests/s.
- Successful throughput = (120−6)/6 = 19 requests/s.
- Failure fraction = 6/120 × 100 = 5%.
- Busy-time utilization = 4/6 × 100 ≈ 66.7%.
- Actual resource bottleneck = UNKNOWN. Arrival rates, backlog, stage timings, matched baseline, resource-specific behavior and workload conditions are missing. One percentage and one completion rate are not causal evidence.

### Self-assessment gate

| Capability | Evidence required |
|---|---|
| Metric literacy | Correctly explain latency, throughput, capacity and utilization with units and measurement boundaries. |
| Mathematical reasoning | Correctly complete the guided timeline, six independent questions and mandatory calculation, including denominators. |
| Distribution interpretation | Calculate nearest-rank p95 and explain why tiny samples and averaged percentiles are inadequate. |
| Systems reasoning | Explain waiting, concurrency, saturation and why increasing workers may not improve throughput. |
| Troubleshooting | State at least two plausible explanations for an ambiguous symptom and identify a safe distinguishing check. |
| Evidence integrity | Label supplied and calculated values correctly; leave unknowns unknown. |

Record each result as pass or revisit in `learning-notes.md` or your private notes. For any mistake, write the incorrect reasoning, corrected reasoning and a fresh example. Retry until each required capability is demonstrated; completing a reading alone is not mastery. Do not claim actual system measurements from this paper activity.

### Formula revision sheet

| Quantity | Formula | Units / scope |
|---|---|---|
| Waiting | start − arrival | elapsed time |
| Service duration | finish − start | elapsed time |
| Response latency | finish − arrival | elapsed time |
| Completed throughput | completed count / positive elapsed seconds | work units/s |
| Successful throughput | correct useful completions / positive elapsed seconds (fixture contract) | work units/s |
| Completion-based failure fraction | failed completions / all completions × 100% | percent, nonzero denominator |
| Simple busy-time utilization | busy resource-time / available resource-time × 100% | percent |
| Reference-rate fraction | achieved useful rate / matched reference rate × 100% | percent, nonzero reference |
| Ending backlog | starting backlog + admitted − completed | work count; no other departures |
| Mean latency | sum of comparable durations / nonzero sample count | time |
| Nearest-rank percentile | sorted value at ceiling(p × n / 100) | time, stated estimator |

**Next lesson:** `02-time-units-clock-frequency-and-data-rate-calculations.md`. It extends the unit discipline used here into frequency, elapsed time and data-rate calculations. Proceed only after completing this lesson's mastery check and receiving the next learning instruction.
