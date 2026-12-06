# 43 — Inference latency, throughput and resource saturation basics

**Parent discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `05-Linux-Performance-Monitoring-and-Troubleshooting/`  
**Subcategory:** `SC11-ML-Training-and-AI-Inference-Performance/`  
**Scheduled file:** 43/66 — second SC11 lesson.

## 1. Purpose, prerequisites and outcomes

A model may produce correct answers but be too slow for a customer-facing application. A server may be busy yet deliver few useful answers. This lesson teaches how to tell the difference by measuring requests, time, errors, useful output and resource pressure together. The goal is foundational Linux diagnosis, not building a model or deploying a serving engine.

Reuse [lesson 02](../SC01-Performance-Fundamentals-and-System-Baselines/02-measurement-baselines-units-sampling-and-observer-overhead.md) for baseline and units; [lesson 34](../SC09-Resource-Bottlenecks-and-Process-Failure-Diagnosis/34-cpu-bound-memory-bound-io-bound-and-network-bound-workloads.md) for bottleneck classification; [lesson 40](../SC10-Application-Network-and-Service-Troubleshooting/40-port-conflicts-dns-failures-and-connection-timeouts.md) for the local HTTP contract; [lesson 41](../SC10-Application-Network-and-Service-Troubleshooting/41-systemd-failed-service-and-log-correlated-troubleshooting.md) for timelines; [lesson 42](42-training-job-slowdown-gpu-starvation-and-data-loading-bottlenecks.md) for fixed-work comparisons. Also reuse Module 04 API health checks, Module 03 JSONL validation and Stage 0 arithmetic. No Python programming mastery is expected: the helper is supplied, not an independent programming assignment.

Before proceeding, explain why a 200 HTTP status is not sufficient to establish correct output; convert 250 ms to seconds; explain the difference between GPU activity and memory occupancy; distinguish an interval counter from a gauge; and describe how to authorize a private loopback exercise. If any answer is unclear, revisit the preceding relevant lesson. Prior file completion does not certify learner mastery. Stage 00 G3 safety and G4 live lab gates remain vetoes; conceptual analysis can proceed when live work is pending.

By the end, you should be able to:

- Trace an inference request from arrival to client-visible completion; distinguish queue time, execution time and response latency.
- Calculate request throughput, successful throughput, error rate, mean, median, p50, p95, p99, input/output token rates and cost per useful completion with explicit denominators.
- Explain concurrency, batching, queue growth, saturation and resource trade-offs; formulate at least two hypotheses for slow requests.
- Validate a small request log, correlate it with scoped Linux metrics and preserve raw evidence; perform a safe bounded comparison with functional checks.
- State what cannot be established from a completion-only log, a single host snapshot, a mock service or missing GPU telemetry.

Study order: sections 2–4 (theory), 5–6 (worked calculations and evidence), 7 (guided diagnosis), 8–9 (practical work), 10–12 (independent exercise, report and mastery). Defer distributed inference, serving engines, continuous batching, quantization, kernel optimization and KV-cache management to later disciplines.

**Evidence vocabulary:** DOCUMENTED = behavior established by reference; ILLUSTRATIVE = teaching example; SIMULATED = constructed data/workload; RECORDED = historical measurements with provenance; OBSERVED = executed in an admitted environment with scope, UTC, status and output; CALCULATED = derived from inputs; ESTIMATED = planning assumption; HYPOTHESIS = explanation to test; VERIFIED FINDING = supported by a discriminating test and independent evidence; PENDING/BLOCKED = missing or denied. Every supplied number below is illustrative, simulated or calculated unless the learner replaces it with properly labeled evidence. No GPU observations or actual inference benchmark are supplied.

## 2. From input to inference response

### 2.1 Inference versus training

Training adjusts a model's parameters using examples and an optimization procedure. Inference uses an already prepared model to produce a result: a classification, embedding, prediction, image or generated text. A training job is usually judged by progress over iterations and eventual model quality. An interactive inference application must also respond within a user's deadline while maintaining correctness and useful service throughput. Batch inference may favor overall completion time instead. Neither requires that a GPU be used: some models run on CPUs or another accelerator. We treat the model as a component with an input/output contract, not as a topic in neural network design.

Consider a document classifier. The client sends a short document; the server accepts the request, validates it, preprocesses text, runs the model, interprets its result and returns a category. A model generating text may return many pieces over a streaming connection instead. In both cases there is useful work only if the response matches the contract; successfully moving bytes is insufficient.

```text
Client (send request, start monotonic timer)
  -> DNS / connection / TLS when applicable
  -> service admission (validate, authorize, possibly reject)
  -> request queue (wait for available worker or batch)
  -> CPU preprocessing / input preparation
  -> host RAM / device transfer (if applicable)
  -> CPU or accelerator model execution
  -> postprocessing / serialization
  -> response transmission / client reads and validates
Client (completion, deadline or error; stop timer)
```

These are logical stages, not a mandatory serial implementation. Connection reuse can remove setup; model initialization may happen before arrival; processing and transmission can overlap. A queue can exist at multiple layers (socket, application, accelerator, dependency). A request waiting in a queue consumes elapsed time without necessarily consuming CPU cycles. Resource contention can occur before the model is even invoked.

### 2.2 Arrival, completion, concurrency and correctness

- Arrival: an offered request enters the chosen observation boundary. A request rejected by admission may never reach the model.
- Attempt: one submitted transaction, including retries if counted at that boundary. One user operation may produce multiple attempts. Track both when retries exist.
- Completion: a terminal outcome at the boundary, successful, failed or timed out according to the chosen contract. A client timeout does not necessarily terminate server work.
- Concurrency: number of outstanding requests at an instant (waiting plus running within the defined system). It is not the number of CPU threads, TCP connections, model instances or requests per second.
- Batch: multiple input items processed together. One request can contain a batch; one batch may combine requests. Count request, item and token populations separately.
- Correctness: response schema, expected output and business semantics; for the mock use exact synthetic content. An HTTP 200 with incorrect prediction is not useful success. In real ML, quality checks require a suitable independent evaluation dataset, beyond this lesson.

ILLUSTRATIVE: A client sends request A at 0 ms and B at 50 ms. A completes at 100 ms and B at 170 ms. Outstanding requests are 1 on [0,50), 2 on [50,100), 1 on [100,170), 0 afterwards. Latencies: 100 and 120 ms. Peak concurrency is 2, not two requests per second. A client sending one request and waiting for its completion before sending another has concurrency at most one at the client boundary, but internal parallelism may be much greater.

## 3. Metric dictionary and worked calculations

Use a monotonic clock for elapsed durations, UTC for cross-source event correlation, and a named half-open window `[start,end)` for counts. Do not subtract timestamps from separate machines without accounting for clock offset; don't subtract cumulative counters across resets. Report whether timing includes connection setup, preprocessing, queueing, response reading and validation. Durations may overlap: only add non-overlapping serial stages. Keep failed and successful distributions separate, and specify timeout/cancellation rules.

| Metric | Definition and unit | Boundary and limitation |
|---|---|---|
| End-to-end latency | Client completion minus client submission, ms or s | Includes client-visible waits and transfer; measure successful and failed outcomes separately. |
| Service-processing latency | Server completion minus service entry, ms | Define whether queue is inside boundary; not equal to model compute time. |
| Queue delay | Service start minus enqueue, ms | Requires matching request identity and timestamps. |
| Model-stage duration | End minus start of execution stage, ms | Host timing of asynchronous device submission may not equal device completion; framework/device timing deferred. |
| Offered arrival rate | Arrivals/window seconds, req/s | Includes rejected arrivals if at offered boundary; requires arrival events. |
| Completion throughput | Terminal outcomes/window seconds, req/s | Distinguish successes from failures and count scope. |
| Successful throughput | Contract-valid completions/window seconds, req/s | A useful measure of delivered work; does not include pending requests. |
| Error fraction | Failed attempts / attempts in matched outcome cohort | Includes contract, transport, timeout or application failures as defined. If denominator zero, undefined. |
| Mean latency | Sum of included durations / sample count, ms | Sensitive to outliers; cannot derive from p95. |
| Median (conventional) | Middle sorted value, or mean of two central values, ms | State estimator; nearest-rank p50 may differ for even N. |
| Nearest-rank percentile | Sorted value at rank ceil(p*N), 1-based | p is proportion; empty population undefined; tail unstable in tiny samples. |
| Outstanding work | Instantaneous count of admitted unfinished requests | Average over time needs time-weighting; completion-only logs insufficient. |
| Input token throughput | Count of input tokens for specified requests/window seconds, tokens/s | Tokenizer/model and handling of cached/repeated inputs must be documented. |
| Output token throughput | Count of generated output tokens in specified population/window seconds | Service aggregate not per-client generation rate; include partial streams only if explicitly defined. |
| TTFT | First actual output token observed minus request start, ms | First HTTP byte, headers or empty stream event need not be a token. |
| Inter-token latency (ITL) | Gap between consecutive observed output tokens, ms/token interval | Chunking may obscure individual tokens; per-request average can be estimated from first/last token with stated assumptions. |
| Resource utilization | Busy fraction of defined capacity or time | Not a direct measure of useful requests/s, quality or saturation. |
| Saturation | Demand waiting or being constrained by capacity | Use queue/pressure/throttling/errors and progress, not one utilization value. |

### 3.1 Latency arithmetic

ILLUSTRATIVE serial request: network setup and request transmission 40 ms, queue 60 ms, preprocessing 25 ms, model execution 100 ms, serialization 15 ms, response transfer 20 ms. Total = 40+60+25+100+15+20 = 260 ms = 0.260 s. Server boundary includes queue through serialization: 60+25+100+15 = 200 ms. Compute stage is only 100/260 × 100 = 38.46% of end-to-end latency. If model execution halves and nothing else changes, total becomes 210 ms, speedup 260/210 ≈ 1.24×; reduction 50/260 ×100 ≈ 19.23%, not 50%. The savings assume serial non-overlapping stages and unchanged work. Model-stage improvements can expose another bottleneck.

### 3.2 Throughput, completion cohorts and errors

Roadmap CALCULATED examples: 120 successful completions in 4 s = 120/4 = 30 successful requests/s. Separately, 2 failures among 100 attempted requests = 2/100 ×100 = 2%. These are separate examples, not one consistent measurement window. If all 100 attempts completed, 98 succeeded. The completion rate needs a duration; do not assume 4 s from the other example.

ILLUSTRATIVE: over a 10-second window, 100 requests arrived, 80 completed successfully, 5 completed unsuccessfully, and 15 remain outstanding (assume no initial backlog, cancellation or loss). Arrival rate 10/s; terminal throughput 8.5/s; successful throughput 8/s; failure fraction among terminal outcomes = 5/85 ≈ 5.88%. The eventual attempt-cohort error rate cannot yet be computed. It is not 5% as a final outcome because the pending 15 are unknown. Preserve the separate count of pending requests. If the observation includes completions from before the window, the arrival cohort and completion cohort differ. Match identifiers or explicitly use window-based terminal statistics. A zero-duration window is invalid; no attempts means error fraction undefined, not zero. Zero completions over positive duration means zero completion throughput if collection is complete.

### 3.3 Mean and percentiles

Sort the successful durations in ascending order. For N positive, choose the nearest-rank estimator: rank = ceil(p*N), sorted index = rank-1 (zero-based). p95 means roughly the upper tail boundary; for this estimator at least 95% of the observed population lies at or below the returned value. It is not a prediction that exactly 95% of future requests satisfy a target. Other quantile algorithms interpolate; never compare mixed estimators without stating them. Conventional median is used separately (for even N mean of two middle values).

Roadmap values: 100,110,130,300,500 ms. N=5. Sum=1140 ms; mean=228 ms. Median=130 ms. p50 rank=ceil(0.5*5)=3 ->130 ms. p95 rank=ceil(0.95*5)=5 ->500 ms. p99 rank=ceil(0.99*5)=5 ->500 ms. A single added slow result can change the tail substantially. For even example [20,40,60,100], median=(40+60)/2=50 ms, nearest-rank p50=40 ms. Label each estimator. With 100 samples nearest-rank p95 is the 95th ordered value; it is not an average of the slowest five. Do not average per-worker p95 values to create a global p95: combine compatible raw observations or appropriate histogram counts and use the same estimator.

Averages can conceal long waits. Imagine 99 successful requests at 100 ms and one at 10,000 ms. Mean=(9900+10000)/100=199 ms; nearest-rank p95=100 ms, p99=100 ms, maximum=10,000 ms. Even p99 may hide the worst request. Report population, N, min/max, tail, error rate and timeout rules. If slow attempts time out and are excluded from success latency, p95 can fall while service quality deteriorates. Report failures and their durations separately.

### 3.4 Token metrics for language models (awareness only)

Tokens are model-specific units of text representation; they are not reliably words, bytes or characters. Use counts from the same tokenizer and explicit scope; count both input and output, and identify whether retries, partial responses, cached inputs or hidden reasoning tokens are included. Request throughput and token throughput are not interchangeable.

ILLUSTRATIVE: In a 10 s observation window, four fully completed valid requests each consume 200 input tokens and generate 100 output tokens; all their token work is within the window. Input=800 tokens, output=400 tokens. Input throughput=80 tokens/s, output throughput=40 tokens/s, request throughput=0.4 req/s. Combined processed count=1200 tokens, or 120 tokens/s if specifically defined as input+output accounting; it is not generation speed. If output lengths double, workload changes. Comparing request/s without length distributions can be misleading.

For one streamed request, client submission at 0 ms, first token at 200 ms, next at 240, 280 and 320 ms, last at 360 ms. TTFT=200 ms. N=5 tokens, four gaps of 40 ms; mean ITL=(360-200)/(5-1)=40 ms. Generation-phase rate excluding first token=4/0.160=25 tokens/s. End-to-end rate for all five tokens if completion at 380 ms=5/0.380≈13.16 tokens/s. These are different definitions. If only one token, mean gap undefined; no first token means TTFT unavailable. If a stream sends multiple tokens per chunk, record chunk arrival/size and label a chunk-based estimate, not an exact per-token timestamp. Curl `time_starttransfer` measures first response byte, often headers; it is not TTFT. Streaming support is awareness only; the local mock does not generate tokens.

## 4. Queueing, concurrency, batches and saturation

### 4.1 Capacity and backlog

A worker takes an illustrative 100 ms of service time per request. With no other overhead and serial fixed work, its theoretical rate is 1/0.1=10 requests/s. If offered rate is 8/s and service times vary, some queueing is still possible. If arrivals sustain 12/s while capacity remains 10/s, approximately 2 requests/s accumulate in an initially nonempty or fluid queue until load is rejected, abandoned or capacity changes. Over 5 s of such sustained rates, net increase is 10 requests. Queue limits may produce explicit 429/503 responses, deadlines or upstream retries; these are not useful throughput.

```text
ILLUSTRATIVE: demand rises, worker capacity fixed
low load:   [worker]    queue empty often
near cap:   [worker] <- [q][q]       waiting increases
beyond cap: [worker] <- [q][q][q]... backlog/rejection
```

A high busy fraction can be healthy if latency/errors meet requirements and demand is served. Saturation is workload-specific: a single CPU core, GPU, queue, lock, memory controller, network path or cgroup quota can be constrained while system averages are low. A short high latency event is not proof of saturation; measure demand, completions, backlog or pressure and scope. There is no universal CPU/GPU percent that establishes saturation.

### 4.2 Little's law at awareness level

For a stable system and matched population/boundary, long-run average outstanding work L = lambda × W (throughput in requests/s × mean time in system in seconds). Use mean, not median or p95; include queue and service if L includes both. Example: 20 terminal completions/s and mean residence 0.25 s -> L≈5 outstanding requests. A queue-only boundary needs queue waiting time and matching rate. Do not substitute offered rate if some requests are rejected outside the boundary. Do not infer exact instantaneous concurrency from L. A finite growing queue, startup/drain, mismatched cohorts or missing starts invalidate a naive estimate. Fixture E lacks start/queue events and proof of stability, so no concurrency claim is justified.

### 4.3 Batching trade-off

ILLUSTRATIVE one worker: single request service time 100 ms, capacity 10 req/s. Four items grouped in a batch take 240 ms together, theoretical processing capacity 4/0.24≈16.67 items/s, assuming each request contains one item, groups always full and no overhead. A member may now wait to form the batch and then 240 ms for output; mean latency can rise. Larger batches may increase temporary memory use or fail allocations. A request with multiple items requires different accounting. Measure request and item throughput and quality at identical input distributions, not just utilization. Real performance depends on model, hardware, implementation, arrival patterns and memory limits; no universal optimum batch size.

### 4.4 Concurrency comparison on paper only

SIMULATED table: all rows use identical input/output sizes and model configuration, 20 s steady observation windows, matched complete outcome cohorts; no real load is generated. Max client in-flight is a configured limit, not observed average.

| Limit | Successful | Failed | Successful/s | Success mean ms | Success p95 ms |
|---:|---:|---:|---:|---:|---:|
| 1 | 160 | 0 | 8 | 120 | 150 |
| 4 | 360 | 0 | 18 | 200 | 280 |
| 8 | 380 | 20 | 19 | 380 | 900 |
| 16 | 360 | 100 | 18 | 650 | 1800 |

At limit 8, failure fraction 20/400=5%; at 16, 100/460≈21.74%. From limit 4 to 8, successful throughput rises 1/18≈5.56% but tail latency rises 620/280≈221.43%. A hypothetical requirement p95≤300 ms, error≤1%, maximum useful throughput among these rows selects limit 4 (not a universal limit). The configured cap is not a measurement of average outstanding requests; failures and pending work must be included in any whole-system Little's-law comparison. This table does not demonstrate real hardware capacity. Do not recreate it by firing concurrent requests. For learner experiments concurrency is fixed at one.

## 5. Correlating inference and Linux resource evidence

Use a two-sided approach: first define client-visible impact, then investigate utilization, saturation and errors at each resource. This combines the baseline method from lesson 02 with lessons 34, 40 and 42; it is not a replacement for any utility lesson. Collect only in admitted private lab, one collector group at a time, timestamp start/end and exact scope. Where samples do not overlap requests, describe them as context, not simultaneous evidence.

| Candidate | Evidence that supports investigation | Discriminating check / limitation |
|---|---|---|
| CPU preprocessing, serialization or request handling | Busy owned worker/core, run queue or CPU PSI, stage time grows | `mpstat -P ALL 1 3`, `pidstat -u -p PID 1 3` (verified owned PID only); compare matching work; high utilization alone not cause. |
| CPU entitlement | Throttling counters rise in workload cgroup while host idle | Use lesson 24 mapping, read `cpu.max`, `cpu.stat`; compare interval deltas and stage progress, not host percent. |
| Host memory capacity | Available estimate low, reclaim/PSI and swap rates rise, latency grows | `free -b`, `vmstat 1 4`, mapped `memory.current/events` and PSI. RSS/cache distinction; missing OOM counter not zero. |
| Memory bandwidth/locality | Poor progress despite busy CPUs, relevant documented counters | Lesson 22/23 awareness; bandwidth-bound work can have adequate free RAM; no unauthorized profiling. |
| Storage | Slow model load or artifact access, growing relevant device latency/queue | `iostat -xz 1 4`, discard initial since-boot report; `findmnt -T .` for admitted local path only. Page-cache and device mapping matter. |
| Network | Increased client connect/transfer time, server stage unchanged, errors or remote dependency wait | Lesson 40 timing/approved path; `ip -s link show lo` for local test. NIC bytes include overhead; RTT not inferred from throughput alone. |
| GPU compute or transfers | Device activity and stage duration, fixed workload progress | Authorized supported `nvidia-smi --query-gpu=index,utilization.gpu,memory.used,memory.total --format=csv`; sample only, no device changes. Busy-window fraction not FLOPS. Low activity could reflect sparse requests, starvation or synchronization. |
| GPU memory | High occupancy plus actual allocation errors/pressure in runtime | 6 GiB/8 GiB=75% occupancy, not 75% bandwidth; allocations may be cached; host RAM separate. No deliberate OOM. |
| Service/dependency queue | Outstanding work and queue delays rise with arrival rate; local resources may be idle | Compare queue time and dependency logs by request ID; validate retry/deadline configuration; no public load tests. |

`PID` in the table is a placeholder, not copyable shell syntax: substitute only a known owned live PID and verify identity (lesson 04). `vmstat` first CPU/rate report is usually since boot; next three cover interval. `iostat` first report also generally cumulative. `mpstat` per logical CPU percentages depend on categories and availability. `pidstat` per-task CPU share can exceed 100% with multiple threads; record normalization. CPU PSI `some` measures periods with at least one task stalled on CPU resource; memory and I/O PSI have their own semantics. `full` is not meaningful for system CPU; see lesson 25. A cumulative total delta of 200,000 microseconds in 2 s yields 10% of the interval for that pressure category, not memory occupancy. cgroup scope must be mapped; VM/container host-like procfs data can differ from effective limits. NVIDIA and AMD definitions are not automatically interchangeable; see lessons 29–33. No tools need installation or privileges for fixture analysis. Record local tool version/help, permissions and exit status; unsupported fields remain unknown. Never increase privileges, change quota or disable policy just to collect metrics.

## 6. Guided fixture analysis — original roadmap Fixture E

The following six physical JSONL lines are the original **SIMULATED** roadmap fixture, not captured logs. Each `ts` is a completion timestamp, and each row is a terminal outcome of an attempt in the defined fixture. The half-open window is `[2026-01-01T10:01:00Z, 2026-01-01T10:01:05Z)`. Success contract is HTTP status 200 AND boolean `ok=true`. Do not generalize this to all APIs. Request input sizes/start times/queue times/model timings are not supplied; never invent them.

```jsonl
{"id":"req-01","phase":"incident","ts":"2026-01-01T10:01:00Z","latency_ms":100,"status":200,"ok":true}
{"id":"req-02","phase":"incident","ts":"2026-01-01T10:01:01Z","latency_ms":110,"status":200,"ok":true}
{"id":"req-03","phase":"incident","ts":"2026-01-01T10:01:02Z","latency_ms":130,"status":200,"ok":true}
{"id":"req-04","phase":"incident","ts":"2026-01-01T10:01:03Z","latency_ms":300,"status":200,"ok":true}
{"id":"req-05","phase":"incident","ts":"2026-01-01T10:01:04Z","latency_ms":500,"status":200,"ok":true}
{"id":"req-06","phase":"incident","ts":"2026-01-01T10:01:04Z","latency_ms":800,"status":503,"ok":false}
```

| Step | Calculation | Result |
|---|---|---|
| Attempts (terminal outcomes in fixture) | 6 unique valid IDs | 6 |
| Successful completions | 5 status=200 and ok=true | 5 |
| Failed completions | 6-5 | 1 |
| Window | 5 seconds (not last minus first completion, which is 4 s) | 5 s |
| Completion throughput | 6/5 | 1.2 req/s |
| Successful throughput | 5/5 | 1 req/s |
| Error rate | 1/6 ×100 | 16.67% |
| Mean success latency | 1140/5 | 228 ms |
| Median / p50 (nearest-rank) | sorted rank 3 | 130 ms |
| p95 / p99 (nearest-rank) | sorted rank 5 | 500 ms |
| Failure latency | one failed request | 800 ms (N=1) |

Interpretation: the failed request returned 503 according to this constructed log. The status does not establish overload, GPU saturation, OOM, network failure or any specific cause. The two completions at the same second do not establish two simultaneous active requests; timestamp resolution is coarse. A candidate is service pressure; alternatives include a dependency problem, model not ready or configured rejection. Collect scoped queue timing, arrival timestamps, cgroup counters, request IDs and server logs to distinguish. Tiny success sample makes p95 descriptive only. A response contract also needs content validation outside this fixture's boolean evidence.

### 6.1 Matching synthetic host samples (additional teaching fixture)

The following separate SIMULATED host context is a proposed illustration, not part of original Fixture E and not real measurement. Assume same workload cgroup and aligned 1-second samples, CPU percentage normalized to effective entitlement, no missing values within these synthetic rows.

| Interval UTC start | CPU busy % | CPU PSI some interval % | I/O PSI some interval % | GPU activity % | Queue depth at end |
|---|---:|---:|---:|---:|---:|
| 10:01:00 | 45 | 0 | 0 | 25 | 0 |
| 10:01:01 | 65 | 1 | 0 | 30 | 0 |
| 10:01:02 | 82 | 8 | 1 | 35 | 1 |
| 10:01:03 | 96 | 20 | 1 | 28 | 2 |
| 10:01:04 | 98 | 25 | 1 | 20 | 3 |

This pattern suggests CPU/queue contention with a possibly underfed GPU, not a verified cause. Request completion timestamps alone do not reveal which sample interval covered each request; some started earlier. Check per-stage timings and cgroup throttling deltas; verify that the queue metric counts the same population. The end-of-interval queue values are snapshots, not an exact time-weighted concurrency average. No memory/remote dependency data are supplied, so those alternatives remain unknown. A 503 may be a purposeful application response. Do not increase CPU quota or workers until evidence, authorization, rollback and budget exist.

### 6.2 Guided baseline/recovery comparator

Additional SIMULATED sets, not observed: same six attempted requests, matched synthetic request sizes and expected outputs by design assumption; identical 5 s windows and contract; no real workload. Baseline successes [90,95,100,105,110,115] ms; no failures. Recovery successes [95,100,105,110,115,120] ms; no failures. Use explicitly labeled assumptions because original fixture lacks input sizes.

Baseline: sum 615, mean 102.5 ms, median 102.5, p95=115 ms, successful throughput 6/5=1.2/s. Recovery: sum 645, mean/median 107.5 ms, p95=120 ms, throughput 1.2/s. Incident success throughput 1/s, error 16.67%, p95=500 ms. Recovery versus incident: throughput +20%; p95 reduction (500-120)/500=76%; errors reduced by 16.67 percentage points. Recovery p95 remains 5 ms above baseline, so don't claim perfect restoration or a production SLO pass. Because these are simulated sets with tiny N, conclusions are about arithmetic only; no root cause or measured remediation is established.

## 7. Guided incident reasoning

For each case, use the symptom -> hypothesis -> competing explanation -> safe discriminating test -> functional/metric verification pattern. Each case is SIMULATED.

**A — CPU preprocessing constraint.** An inference service on an eight-logical-CPU VM shows 15% aggregate busy time but one owned worker is near one CPU's full time, preprocessing latency rises from 30 to 180 ms, GPU activity falls, queue grows. Hypothesis: serial preprocessing limits feed. Alternative: quota throttles worker or a lock serializes work. Check per-core/task intervals and mapped cgroup statistics; align stage timestamps; compare equivalent fixture with a single approved preprocessing change. Do not increase worker count blindly: may add contention, memory pressure, and change outputs. Verify response schema/content, p95 and success rate at same demand.

**B — Resource memory constraint.** Larger synthetic batches increase host charged memory from 2 to 3.8 GiB in a 4 GiB limit; memory pressure rises and application errors appear. Hypothesis: allocation/reclaim constraint; alternate cache growth, unrelated cgroup use or GPU memory failure. Check `memory.events` deltas, process growth and logs; distinguish host and GPU allocation. Reuse lessons 24, 35; no intentional exhaustion or cache drop. In a simulation reduce only batch size, check fixed item count, outputs, throughput and memory headroom. Escalate real OOM with preserved evidence.

**C — Network or remote dependency.** End-to-end latency rises from 250 to 700 ms, server processing remains 180 ms in a matched instrumented boundary. Extra client-side/transport/dependency time is a candidate, not proven network latency; connection setup, proxy queues, client scheduling or response transfer can contribute. Reuse lesson 40 bounded timing and logs; test only authorized loopback or approved endpoint, not arbitrary network paths. Compare client and server durations using local clocks; request IDs align events without assuming exact cross-host timestamps. Never infer GPU slowdown from the extra 450 ms.

**D — GPU stage versus starvation.** VRAM occupancy=80%, sampled GPU activity=20%, per-request queue delay high. Hypothesis A: insufficient prepared input or sparse work; B: GPU operations are brief but separated by synchronization; C: queue waiting is in service/dependency logic. Compare stage durations, input readiness, progress and supported GPU samples; no model execution required here. If samples unsupported, mark unknown. High memory occupancy alone is neither compute saturation nor leak. Lesson 42 covers the analogous training data path.

**E — Model cold start/storage.** First request takes 2 s while subsequent requests take 150 ms; storage read and initialization logs align with first request. Hypothesis: initialization/model retrieval/cache warming; alternative connection/TLS setup or interpreter initialization. Separate cold-start and steady-state measurements. A fixed predeclared warm-up rule avoids cherry-picking. No drop-caches, model downloads or production restarts. Read-only context and simulated stage evidence suffice.

**F — Throughput rises while reliability falls.** Compare section 4.4 rows. Under limit 8, 19 useful/s versus 18/s at limit 4, but p95 and errors breach illustrative criteria. Hypothesis: demand exceeds an effective capacity; alternatives include changed request lengths or retry inflation. Check matched workload, attempt versus logical-operation IDs, queue and pressure. Select the safer simulated setting and validate no new errors or changed content. A lower timeout that discards slow requests is not an optimization by itself.

**G — Service appears healthy, responses wrong.** Health endpoint responds 200 with `status=ok` but functional inference endpoint returns a stale/incorrect class. A readiness check is insufficient. Confirm request schema and expected synthetic output independently; compare version/configuration in private logs; check whether application-specific validation flags failures. Reuse lesson 41 recovery workflow; do not restart simply to erase evidence. Report health and functional correctness as separate dimensions.

## 8. Guided practical A — bounded JSONL validation and statistics

This supplied helper teaches the Module 03 validation workflow without requiring Python programming knowledge. It analyzes only tiny synthetic JSONL, not private logs. **Safety:** pure offline local data analysis, no network, no resource changes; use a fresh private workspace under an admitted ordinary-user Linux directory (see §9.1 for shared setup), maximum file 16 KiB and 64 lines, no untrusted inputs. Do not point the script at a device, symlink or actual logs. If an upstream approved JSONL validator exists, reuse its verified equivalent rules; the actual upstream implementation is not assumed. For offline analysis, complete the private-directory setup in §9.1 first; the additional offline parser checks do not require a loopback connection. Save Fixture E exactly as `incident.jsonl` with a final newline; save the following as `request_stats.py`. The format deliberately requires the exact six fields, synthetic IDs, a single declared phase and strict UTC whole-second timestamps. Duplicate keys and IDs, malformed JSON, bool-as-number, nonfinite/negative latency, invalid status, inconsistent ok/status or out-of-window timestamps fail closed; no partial report on invalid input. Status 200 with false is intentionally rejected under this fixture schema (other API contracts may permit it).

```python
import json
import math
import re
import statistics
import sys
from datetime import datetime, timezone
from pathlib import Path

FIELDS = {"id", "phase", "ts", "latency_ms", "status", "ok"}
UTC = re.compile(r"\d{4}-\d{2}-\d{2}T\d{2}:\d{2}:\d{2}Z", re.ASCII)

def timestamp(value):
    if not isinstance(value, str) or UTC.fullmatch(value) is None:
        raise ValueError("expected UTC whole-second timestamp")
    return datetime.strptime(value, "%Y-%m-%dT%H:%M:%SZ").replace(tzinfo=timezone.utc)

def no_constant(value):
    raise ValueError("nonstandard numeric constant")

def unique_keys(pairs):
    result = {}
    for key, value in pairs:
        if key in result:
            raise ValueError("duplicate JSON key")
        result[key] = value
    return result

def summarize(path, phase, start, end):
    if phase not in {"baseline", "incident", "recovery"}:
        raise ValueError("unknown phase")
    duration = (timestamp(end) - timestamp(start)).total_seconds()
    if duration <= 0:
        raise ValueError("invalid window")
    lo, hi = timestamp(start), timestamp(end)
    if path.is_symlink() or not path.is_file():
        raise ValueError("expected owned regular file")
    with path.open("rb") as stream:
        raw = stream.read(16385)
    if not raw or len(raw) > 16384:
        raise ValueError("empty or oversized fixture")
    lines = raw.decode("utf-8").split("\n")
    if lines[-1] == "":
        lines.pop()
    if not 1 <= len(lines) <= 64:
        raise ValueError("invalid line count")
    seen, success, failure = set(), [], []
    for number, line in enumerate(lines, 1):
        try:
            row = json.loads(line, parse_constant=no_constant,
                             object_pairs_hook=unique_keys)
            if not isinstance(row, dict) or set(row) != FIELDS:
                raise ValueError("wrong fields")
            ident = row["id"]
            if not isinstance(ident, str) or not re.fullmatch(r"req-[0-9]{2}", ident):
                raise ValueError("invalid synthetic ID")
            if ident in seen:
                raise ValueError("duplicate ID")
            if row["phase"] != phase or not lo <= timestamp(row["ts"]) < hi:
                raise ValueError("phase or window mismatch")
            latency = row["latency_ms"]
            if type(latency) not in (int, float) or not 0 <= latency <= 1_000_000_000:
                raise ValueError("invalid or out-of-fixture-range latency")
            if not math.isfinite(latency):
                raise ValueError("nonfinite latency")
            status, ok = row["status"], row["ok"]
            if type(status) is not int or not 100 <= status <= 599:
                raise ValueError("invalid HTTP status")
            if type(ok) is not bool or ok != (status == 200):
                raise ValueError("status/ok mismatch")
            seen.add(ident)
            (success if ok else failure).append(latency)
        except (ValueError, TypeError, OverflowError) as exc:
            raise ValueError(f"invalid physical line {number}: {exc}") from exc
    def distribution(values):
        values = sorted(values)
        n = len(values)
        if not n:
            return {"n": 0, "mean_ms": None, "median_ms": None,
                    "p50_ms": None, "p95_ms": None, "p99_ms": None,
                    "min_ms": None, "max_ms": None}
        def rank(percent):
            return values[(percent*n + 99)//100 - 1]
        return {"n": n, "mean_ms": statistics.mean(values),
                "median_ms": statistics.median(values),
                "p50_ms": rank(50), "p95_ms": rank(95),
                "p99_ms": rank(99), "min_ms": values[0], "max_ms": values[-1]}
    n = len(seen)
    return {"evidence": "SIMULATED_INPUT_CALCULATED", "phase": phase,
            "window_start": start, "window_end": end, "window_s": duration,
            "terminal_attempts": n, "successful": len(success), "failed": len(failure),
            "completion_rps": n/duration, "successful_rps": len(success)/duration,
            "error_fraction": len(failure)/n, "success": distribution(success),
            "failure": distribution(failure)}

if __name__ == "__main__":
    try:
        if len(sys.argv) != 5:
            raise ValueError("usage: request_stats.py FILE PHASE START END")
        print(json.dumps(summarize(Path(sys.argv[1]), *sys.argv[2:]), allow_nan=False, indent=2))
    except (OSError, ValueError, TypeError, OverflowError, RecursionError) as exc:
        print(f"fixture rejected: {exc}", file=sys.stderr)
        sys.exit(2)
```

The 1e9 ms limit is a proposed fixture validation cap, not a real inference deadline. A truly empty collection is rejected because missing collection and zero events cannot be distinguished here; for verified empty windows use a separate explicit metadata contract. All rows are terminal outcomes, not arrival events. `rank` uses integer ceiling arithmetic, avoiding rounding errors. Python `json.loads` parses each physical line and rejects trailing objects; `parse_constant` disallows NaN/Infinity. The additional numeric check rejects overflow to infinity (e.g. `1e400`), and exact `type` prevents Python booleans being counted as integers. File checks assume a private directory without adversarial concurrent path replacement; they are not a hardened parser for untrusted production data.

```bash
# Run inside the new admitted private directory, after saving the two files.
sha256sum incident.jsonl request_stats.py > inputs.sha256 || exit 1
python3 request_stats.py incident.jsonl incident \
  2026-01-01T10:01:00Z 2026-01-01T10:01:05Z > incident-report.json
rc=$?
printf 'parser_status=%s\n' "$rc"
[ "$rc" -eq 0 ] || exit 1
sha256sum -c inputs.sha256 || exit 1
cat incident-report.json
```

Expected (CALCULATED, not execution evidence): terminal_attempts 6; successful 5; failed 1; completion_rps 1.2; successful_rps 1.0; error_fraction approximately 0.166667; success mean 228, median/p50 130, p95/p99 500; failure N=1 and latency 800. Compare manually to §6. For each negative test, make a separately named copy containing only synthetic records: remove `latency_ms` from one line; replace a line by malformed JSON; duplicate a request ID; put a timestamp at the exclusive window end. Predict a nonzero parser status (2) and no JSON report. Test one at a time, record command/status and check input hashes unchanged. Never publish an empty redirected output after failure as a successful report. Independently calculate results using sorted numbers on paper. A checksum proves byte stability, not data correctness. The helper is not an inference benchmark.

## 9. Guided practical B — bounded sequential loopback mock

### 9.1 Admission and safety

Prefer a disposable single-user local Linux VM with ordinary non-root account, recovery console, approved private writable Linux-side directory, loopback enabled and external network disconnected. Stage 00 admission and roadmap §4 remain binding. Native/WSL or container conceptual analysis may be possible, but live service creation is restricted to the admitted VM here. No GPU, paid API, ML framework, internet, external DNS, public binding, service mutation, privilege escalation, firewall/route changes, load generator, tracing or stress. Verify owner authorization, no unrelated listeners/workloads, sufficient CPU/cgroup RAM headroom and thermal safety for ordinary small work, >64 MiB writable free space and enough inodes. Active files and evidence each below 8 MiB; only one loopback listener, one client at a time, max five sequential requests/run (four identical successful requests and no active failure injection in this design), maximum three runs, one collector group at a time. Stricter owner limits override. Stop on unexpected status, pressure, thermal warning, lost isolation, time budget, unauthorized visibility or identity ambiguity. If denied, use Fixture E and the paper comparison only. Do not attempt to repair networking or services to admit the exercise.

```bash
# In an approved dedicated Bash shell; verify lab admission manually first.
[ "$(id -u)" -ne 0 ] || { printf 'Refusing root\n' >&2; exit 1; }
for tool in python3 curl timeout mktemp sha256sum; do
  command -v "$tool" >/dev/null || { printf 'Missing %s\n' "$tool" >&2; exit 1; }
done
umask 077
pwd -P; df -Pk .; df -Pi .; free -h
# Inspect and approve capacity before continuing in a separate step.
```

```bash
# Only after manual approval of the preflight above.
[ "$(id -u)" -ne 0 ] || exit 1
umask 077
LAB=$(mktemp -d "$PWD/linux43.XXXXXXXX") || exit 1
cd -- "$LAB" || exit 1
printf 'Private workspace: %s\n' "$(pwd -P)"
```

Record tool versions (`python3 --version`, `curl --version`, `timeout --version` where available), UTC, kernel/distribution, effective CPU/RAM entitlement and whether optional utilities are supported. Baseline context: `free -b`, `vmstat 1 4` (discard initial CPU/rate report), `ip -s link show lo` if installed. Save timestamp and return code for each separately; do not collect other users' processes or unrestricted logs. A baseline without your task is not proof of host idleness. Collectors before/after are context, not simultaneous request-level measurements. Reuse Lab 01 artifacts if available. Never use a missing metric as 0. If no trustworthy resource envelope, skip live work.

### 9.2 Supplied mock helper

Prefer the previously approved Module 04 mock if it can serve the same deterministic functional response, enforce these limits and safely clean up. Its implementation is not supplied here. Lesson 40's local mock demonstrates bind/HTTP diagnostics; the following alternative serves four fixed requests for timing with no external traffic. A small configured application delay of 20 ms or 60 ms is a waiting proxy, **not GPU compute, real model inference or evidence of saturation**. The exact fixed synthetic response `{"status":"ok","label":"demo","items":1}` is independently compared. Use `curl -q` first to ignore user curl configuration, `--noproxy '*'` to avoid proxy routing, numeric `127.0.0.1`, fixed path, no redirects, no credentials. The OS assigns an unused loopback port; no port scan. A server thread processes exactly four requests, socket read deadline 1 s, server handle timeout 1 s; four client calls with ≤1 s connect, ≤2 s total each, subprocess watchdog 3 s. External timeout 20 s is a final supervisory deadline for setup and cleanup, not a stress test. Thread is daemon only as last-resort process cleanup; success requires explicit join and closure. Do not use this helper for production.

Save as `mock43.py` in the new workspace. Read and understand the control flow; the code is supplied, not a programming prerequisite.

```python
import http.server
import json
import math
import os
import subprocess
import sys
import threading
import time
from datetime import datetime, timezone

BODY = b'{"status":"ok","label":"demo","items":1}'
COUNT = 4

def utc():
    return datetime.now(timezone.utc).isoformat()

def main():
    if os.geteuid() == 0:
        raise RuntimeError("refusing root")
    if len(sys.argv) != 2 or sys.argv[1] not in ("20", "60"):
        raise ValueError("delay must be 20 or 60 ms")
    delay = int(sys.argv[1])
    rows, served, errors = [], [], []
    class Handler(http.server.BaseHTTPRequestHandler):
        def setup(self):
            self.request.settimeout(1.0)
            super().setup()
        def do_GET(self):
            start = time.monotonic()
            if self.path != "/infer?item=demo":
                self.send_error(404)
                errors.append("unexpected path")
                return
            time.sleep(delay/1000)
            self.send_response(200)
            self.send_header("Content-Type", "application/json")
            self.send_header("Content-Length", str(len(BODY)))
            self.end_headers()
            self.wfile.write(BODY)
            served.append((time.monotonic()-start)*1000)
        def log_message(self, fmt, *args):
            pass  # no client-identifying request logs
    with http.server.HTTPServer(("127.0.0.1", 0), Handler) as server:
        server.timeout = 1.0
        def worker():
            try:
                for _ in range(COUNT):
                    server.handle_request()
            except Exception as exc:
                errors.append(type(exc).__name__)
        thread = threading.Thread(target=worker, daemon=True)
        thread.start()
        port = server.server_address[1]
        try:
            started_utc = utc()
            window_start = time.monotonic()
            for i in range(1, COUNT+1):
                name = f"response-{i}.json"
                # Exclusive creation in fresh private directory; curl writes only our file.
                with open(name, "xb"):
                    pass
                result = subprocess.run([
                    "curl", "-q", "--noproxy", "*", "--silent", "--show-error",
                    "--connect-timeout", "1", "--max-time", "2", "--max-filesize", "1024",
                    "--output", name, "--write-out", "%{http_code} %{time_total} %{time_starttransfer}",
                    f"http://127.0.0.1:{port}/infer?item=demo"
                ], capture_output=True, text=True, timeout=3, check=False)
                # Preserve terminal evidence even when contract fails.
                parts = result.stdout.split()
                with open(name, "rb") as response:
                    raw = response.read(1025)
                valid = (result.returncode == 0 and len(parts) == 3 and
                         parts[0] == "200" and raw == BODY)
                if not valid:
                    print(json.dumps({"id": i, "curl_rc": result.returncode,
                                      "timing_status": result.stdout, "ok": False}), file=sys.stderr)
                    raise RuntimeError("functional contract failed; stop")
                total, first = map(float, parts[1:])
                if not (math.isfinite(total) and math.isfinite(first) and 0 <= first <= total):
                    raise ValueError("invalid timing")
                rows.append({"id": i, "completion_utc": utc(), "http": 200,
                             "curl_rc": 0, "latency_ms": total*1000,
                             "first_byte_ms": first*1000, "ok": True})
            duration = time.monotonic()-window_start
            ended_utc = utc()
        finally:
            thread.join(timeout=2)
            if thread.is_alive():
                raise RuntimeError("worker did not finish; stop, use lab recovery")
        if errors or len(served) != COUNT or len(rows) != COUNT:
            raise RuntimeError("incomplete server/client evidence")
    # Listening socket closed by context manager; no external probe or further requests.
    print(json.dumps({"evidence": "SYNTHETIC_MOCK", "delay_ms": delay,
                      "window_start_utc": started_utc, "window_end_utc": ended_utc,
                      "window_s": duration, "successful": COUNT,
                      "successful_rps": COUNT/duration, "client": rows,
                      "server_handler_ms_in_order": served,
                      "owned_listener_closed": True}, allow_nan=False, indent=2))

if __name__ == "__main__":
    try:
        main()
    except (OSError, ValueError, RuntimeError, subprocess.SubprocessError) as exc:
        print(f"mock stopped: {exc}", file=sys.stderr)
        sys.exit(2)
```

The client checks exact body bytes, HTTP 200 and curl exit code 0. This fixed byte contract is stricter than a general JSON semantic comparison and is appropriate only for our deterministic mock. `time_total` is curl's transfer duration in seconds; `time_starttransfer` is time to first byte including setup, not model compute or TTFT. The server handler duration includes the synthetic delay and response writing, excludes admission/earlier queue and client transfer. `window_s` includes sequential curl process launch, local file handling, validation and inter-request work, deliberately distinct from sum of transfer times. Server and client are on same machine; even here do not subtract timings with different scopes and call residual pure network latency. A completed handler doesn't imply the client validated content. The code stops immediately on mismatch, so incomplete runs are not comparable. A socket timeout cannot guarantee immediate kernel recovery; if worker remains, stop and use VM console/owner recovery, no process-name kills. Use fixed trusted tools, not arbitrary curl configuration or scripts. `--max-filesize` is a supplementary cap; older curl versions may enforce it differently, but the only admitted endpoint is the fixed tiny response. Do not substitute arbitrary URLs.

### 9.3 Execute only after admission

Run each configuration in its own fresh private directory with the same helper bytes (compare SHA-256), environment and tool versions. The commands below are for the 20 ms configuration; for the 60 ms trial create a new directory first, copy only the verified helper and change the last argument and output filename. Maximum three runs total, no simultaneous runs, no additional requests. If a run fails, retain error evidence and stop rather than retrying repeatedly. `timeout` normally sends TERM to its owned command on expiration; it is not a guarantee for every kernel wait. No explicit forced signal requested.

```bash
[ "$(id -u)" -ne 0 ] || exit 1
sha256sum mock43.py > helper.sha256 || exit 1
LC_ALL=C timeout 20s python3 -u mock43.py 20 > mock-result.json 2> mock-error.log
rc=$?
printf 'mock_status=%s\n' "$rc"
[ "$rc" -eq 0 ] || exit 1
sha256sum -c helper.sha256 || exit 1
cat mock-result.json
```

Exit 0 means helper assertions passed, not model correctness or system capacity. Exit 2 indicates handled failure; 124 normally indicates GNU timeout expired. Other codes require investigation. No warm-up request is sent: all four requests, including the first, enter the declared measurement window. Record actual UTC, monotonic window, four transfer durations, response digests and exact bodies, handler durations, baseline context and collector overhead. Expected qualitative behavior: the 60 ms delay adds roughly 40 ms to an otherwise identical handler; actual differences vary with scheduling, curl startup, local overhead and sleep precision. No numeric output is promised. Compute mean, median, range and nearest-rank p95 descriptively; for four observations p95 equals maximum. Compare both runs with identical response bytes and count; throughput ratio = (4/T20)/(4/T60)=T60/T20, assuming both complete. Do not use a failed/incomplete run as a speedup result. With no warm-up exclusion this is a fresh-run comparison, not a steady-state estimate. With only one run per configuration no robust variance estimate exists; report this limitation. Optional third run repeats one predeclared configuration; do not claim three trials per configuration. This bounded exercise overrides any temptation to benchmark; section 4.4 uses fixtures for concurrency/saturation. If no admitted lab, analyze §6 and §7 only; actual socket, curl, timing and cleanup competencies remain pending.

### 9.4 Verification, cleanup and rollback

Independently compare all four response files with the exact expected ASCII string (no trailing newline), for example using `printf '%s' '{"status":"ok","label":"demo","items":1}' | sha256sum` and `sha256sum response-1.json response-2.json response-3.json response-4.json`; require all five digests to match; inspect the JSON report for four unique IDs, positive window, valid durations and success count. Inspect private error log and record exit status. Where available, reuse lesson 40's owned endpoint verification method during a separately approved fixture run, not additional requests; the helper closes its socket and exits, but a self-reported closure is not independent listener evidence. Do not scan unrelated ports or assume TIME_WAIT implies leaked listener. A normal process exit releases its sockets; if abnormal exit/ambiguous identity use console recovery and owner review. Keep private evidence until assessed. Remove only specifically verified files you created (`mock43.py`, `helper.sha256`, `mock-result.json`, `mock-error.log`, `response-1.json` through `response-4.json`, `incident.jsonl`, `request_stats.py`, `inputs.sha256`, `incident-report.json` and individually named negative fixtures if present), after checking paths and preserving evidence; use `rmdir` only for a known empty workspace. Never use recursive deletion. No persistent config changes were made; rollback is closing owned resources and removing known fixtures, not changing real services. Any failure leaves gate pending. Protect timestamps, machine identifiers, process details and customer data; never upload actual private logs, prompts, tokens or credentials.

## 10. Engineering trade-offs and common errors

A service team balances response quality, latency, throughput, reliability and allocated resources. The fastest response that is incorrect is not useful. A larger GPU may not help a network-bound or CPU-throttled host. Increasing concurrency or batching can improve aggregate throughput at the expense of tail latency and memory headroom; lowering concurrency can improve user experience while leaving resources idle. Scaling has provisioning, licensing, energy and operational costs; optimize only after defining acceptable quality and latency/error constraints.

ILLUSTRATIVE cost calculation (not market quote): an allocated VM costs ₹120/hour, fixed per-hour prorating; at sustained 20 valid completions/s, 72,000 valid completions/hour, cost=₹120/72,000≈₹0.001667/request or ₹1.67 per 1,000. At 10 valid/s with same cost, 36,000/hour, ₹3.33 per 1,000. If all completions fail, cost per useful completion undefined, not free. Include actual utilization over billing window, idle capacity, network/storage charges, retries and model/API pricing separately. Higher throughput doesn't automatically reduce the bill unless capacity/time can be released or more useful work served; do not infer cost savings from mock latency.

| Discipline | Transfer of this lesson |
|---|---|
| Software/backend | Define request lifecycle, deadline, output contract and per-stage timing. |
| Data engineering | Distinguish preprocessing, remote data retrieval and model-stage delays. |
| DevOps/SRE/platform | Correlate service traffic/errors/latency with CPU quotas, pressure and rollout evidence. |
| ML/MLOps | Measure prediction serving separately from training; retain quality checks. |
| GenAI/agent engineering | Distinguish TTFT, output token rate, request rate and tool/dependency delays; retries may amplify load. |
| Distributed/cloud/AI infrastructure | Understand queue boundaries, capacity entitlement and cost per useful completion before advanced scaling. |
| Full-stack/solution engineering | Report client-visible experience, functional acceptance and scope-specific evidence. |

Common errors: using request/s and token/s interchangeably; computing throughput as inverse mean latency in a concurrent system; confusing configured concurrency with measured outstanding work; comparing windows with different request lengths; calling HTTP 200 correct output; silently dropping timeouts or malformed rows; treating `time_starttransfer` as TTFT; computing p95 by averaging p95s; attributing every 503 to saturation; using low host CPU to rule out quota or single-core constraint; treating VRAM occupancy as GPU activity; presenting synthetic delay as real model latency. Correct each by defining population, units, boundary, controls, independent validation and unknowns. Avoid benchmark tuning before diagnosis and do not extrapolate tiny lab results to production.

## 11. Independent exercises (solutions withheld)

Perform these without copying guided calculations. Submit your calculations, assumptions, two competing hypotheses where applicable and one safe discriminating check. Use only simulated evidence unless admission permits the exact bounded lab.

1. In a 12 s complete outcome window, 96 attempts, 87 successes and 9 failures. Calculate completion/s, successful/s, and error fraction; explain how pending requests would change the interpretation.
2. For successful latencies [45,55,70,90,120,200] ms, calculate mean, conventional median, nearest-rank p50/p95/p99. Add one simulated failure at 900 ms and report separately; explain why it should not silently vanish.
3. Four completed requests have input counts [50,100,150,200] and output counts [20,40,60,80] in a 5 s matched window. Calculate input, output and request throughput. For five streamed token times of [180,210,245,280,315] ms from submission, calculate TTFT and mean ITL; explain chunk ambiguity.
4. Stable system with 25 matching terminal completions/s and mean residence 0.32 s. Estimate average outstanding work, then explain why the estimate is invalid for a growing backlog with different admitted/completed populations.
5. A synthetic service's p95 increases from 140 to 380 ms while CPU aggregate is 25%, a single core is busy and throttling counters rise. Rank two hypotheses, select independent evidence and identify what remains unknown. Do not change system limits.
6. Create a new six-line synthetic JSONL baseline and recovery fixture in separate files with known windows and matching synthetic work. Validate using helper; make one malformed and one duplicate-ID variation. Record rejection and independently compute valid results. Do not modify the original Fixture E.
7. Design a hypothetical concurrency comparison with four configurations, including successes, failures, pending work and comparable inputs. Select a configuration subject to a stated latency/error constraint. Do not run concurrent traffic.
8. If admitted, perform the two fixed-work loopback configurations in §9, record all statuses, calculate median/range and throughput, check outputs and cleanup. Otherwise analyze two newly constructed paper sets and clearly record live practical gate pending. Explain what additional evidence would be required for real model-level conclusions.

## 12. Evidence report and mastery gate

Prepare a private report using this template; it will later support Project 03. Do not invent missing fields.

| Field | Required evidence |
|---|---|
| Scope and authorization | Environment class, owner-approved target, workload/cgroup boundary, non-root admission, resource caps. |
| Workload | Synthetic/recorded/live label, request size/count, expected output, concurrency, configuration, input and helper hashes. |
| Measurement | UTC window and monotonic duration, timing boundaries, warm/cold state, tool versions, exit statuses and sample cadence; baseline/incident/recovery distinctions. |
| Counts and correctness | Arrival vs terminal cohort, successes, failures, pending/unknown, HTTP and functional validation, malformed input handling. |
| Latency | Population, N, min/max, mean/median, estimator, p50/p95/p99, failure latency separately, limitations. |
| Throughput and token rates | Denominator and scope; token metrics unavailable for mock; no fake zeros. |
| Resource evidence | CPU/per-core/cgroup, RAM/PSI, I/O, network and GPU where authorized; aligned vs context-only samples; missing reason. |
| Reasoning | Symptom, two hypotheses, evidence for/against, discriminating test, unresolved uncertainty. |
| Comparison | Same work/contract, configuration change, throughput and latency arithmetic, error rate, overhead, variability and cost assumption. |
| Recovery | Safe stop/rollback, independent functional check, no new failures, cleanup evidence, escalation if uncertain. |

Proposed lesson-level mastery check (not a new module grading policy): explain the inference pipeline and all metric denominators without notes; compute Fixture E plus a fresh unseen fixture correctly; reject malformed/duplicate records; distinguish saturation from high utilization and choose scoped checks; defend a trade-off with two competing hypotheses; complete admitted sequential mock and independent verification, or record live work pending. Safety and evidence integrity are vetoes. No mastery is granted merely for reading or obtaining exit 0. Conceptual/analytical and live operational competencies are separate; optional GPU observation remains unverified without compatible admitted hardware. Use G11 and G13 roadmap gates for integration; no unconditional module readiness while required practical gates remain pending.

Next: [lesson 44](../SC12-Controlled-Benchmarking-Incident-Response-and-Recovery/44-controlled-benchmarking-with-fio-and-stress-ng-awareness.md) develops controlled benchmarking awareness; [lesson 45](../SC12-Controlled-Benchmarking-Incident-Response-and-Recovery/45-incident-triage-hypothesis-evidence-and-root-cause-analysis.md) develops incident reasoning, and [lesson 46](../SC12-Controlled-Benchmarking-Incident-Response-and-Recovery/46-safe-remediation-rollback-verification-and-postmortems.md) develops verified recovery. Reuse this report in [Project 03](../Projects/03-ai-inference-host-incident-response-and-performance-report.md), [Lab 08](../Labs/08-build-incident-timeline-and-validate-remediation.md) and [mastery assessment](../mastery-assessment.md). Links designate scheduled curriculum files, not a claim that they already exist. Complete independent work before advancing.
