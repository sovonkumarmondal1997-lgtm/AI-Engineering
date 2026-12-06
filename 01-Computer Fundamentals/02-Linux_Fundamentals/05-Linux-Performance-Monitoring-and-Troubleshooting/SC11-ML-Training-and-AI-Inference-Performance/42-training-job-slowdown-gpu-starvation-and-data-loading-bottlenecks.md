# 42 — Training job slowdown, GPU starvation and data-loading bottlenecks

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `05-Linux-Performance-Monitoring-and-Troubleshooting/`  
**Subcategory:** `SC11-ML-Training-and-AI-Inference-Performance/`  
**Scheduled file:** 42/66 · first of two SC11 lessons.  
**Estimated learning time:** 2–3 hours, excluding prerequisite remediation and optional hardware observation. This is a planning estimate, not a time-based mastery guarantee.

## 1. Purpose, prerequisites and learning outcomes

Until now you have learned to inspect resources, process states, accelerator visibility, limits and common Linux failures. Here you combine those observations around a particular engineering outcome: **correct training work completed per unit of time**. A GPU is expensive when it waits unnecessarily, but raising its utilization is not itself the objective. Your goal is to identify which dependency prevents useful progress, then demonstrate that an authorized change helps without changing the work or compromising correctness.

You do not need to know neural network mathematics, Python programming, CUDA programming or how to train a model. You will use a conceptual training pipeline, supplied data, arithmetic and a small supplied simulation. Do not install a training framework or buy GPU time for this lesson.

### 1.1 Prerequisite check

The roadmap requires lessons 01–35 in their original order, Module 03 data-pipeline knowledge, and the earlier computer foundations. Reuse the following lessons rather than memorizing their commands again:

| Reference | Reuse |
|---|---|
| [02 — Measurement baselines](../SC01-Performance-Fundamentals-and-System-Baselines/02-measurement-baselines-units-sampling-and-observer-overhead.md) | fixed work, interval, units, median/range and overhead |
| [12 — pidstat](../SC03-CPU-Memory-and-System-Activity-Monitoring/12-pidstat-per-process-cpu-memory-and-io.md) | task-level activity and faults |
| [15 — iostat](../SC04-Storage-IO-Open-Files-and-File-Descriptors/15-iostat-device-latency-utilization-and-throughput.md) | device queue/latency/throughput |
| [21 — time](../SC06-System-Call-Tracing-Profiling-and-NUMA/21-time-real-user-system-and-repeatable-measurements.md) | CPU time versus elapsed time |
| [24 — cgroups](../SC07-Resource-Limits-and-Pressure-Monitoring/24-cgroup-resource-limits-cpu-memory-and-oom-events.md) and [25 — PSI](../SC07-Resource-Limits-and-Pressure-Monitoring/25-proc-pressure-cpu-memory-io-and-pressure-stall-information.md) | effective resource entitlement and stalls |
| [29 — GPU inventory](../SC08-GPU-Monitoring-and-Accelerator-Compatibility/29-nvidia-smi-gpu-inventory-utilization-memory-and-temperature.md), [30 — GPU samples](../SC08-GPU-Monitoring-and-Accelerator-Compatibility/30-nvidia-smi-processes-query-gpu-and-sampling.md), [33 — compatibility](../SC08-GPU-Monitoring-and-Accelerator-Compatibility/33-gpu-driver-runtime-compatibility-and-device-visibility.md) | device scope, sampling semantics, missing fields and runtime boundaries |
| [34 — Bottleneck classification](../SC09-Resource-Bottlenecks-and-Process-Failure-Diagnosis/34-cpu-bound-memory-bound-io-bound-and-network-bound-workloads.md), [35 — Memory incidents](../SC09-Resource-Bottlenecks-and-Process-Failure-Diagnosis/35-out-of-memory-swap-thrashing-and-memory-leak-symptoms.md) | competing hypotheses, memory-capacity versus bandwidth, OOM |

Also reuse Stage 0 CPU, memory, storage, networking, accelerator architecture and virtualization concepts; Module 01 shell/exit status; Module 02 filesystem, limits and safe administration; Module 03 manifests, counts, hashes and pipeline reliability; Module 04 network diagnostics and remote authorization. Lesson 37 supplies blocked-I/O reasoning and lesson 41 supplies log-correlation context. These are prerequisites to demonstrate, not proof you already mastered them.

Before continuing, explain: (1) why an 8 GiB GPU with 4 GiB occupied is not necessarily 50% busy; (2) how a one-core CPU quota can constrain a worker on a 16-CPU host; (3) why reading a cached file may not cause physical disk I/O; (4) how CPU time differs from elapsed time; (5) how you would compare two runs processing exactly the same records. If any answer is unclear, revisit the indicated lesson before live practice. Conceptual study may continue when hardware is absent; mandatory practical gates remain pending.

### 1.2 What you must be able to do

- Trace a batch from storage through host memory, CPU preprocessing, optional host-to-device transfer and accelerator execution to a completed step.
- Define step time, samples/s, loader wait and queue starvation with explicit measurement boundaries.
- Distinguish data-loading constraints from CPU scheduling, memory capacity or bandwidth, storage, network, transfer, synchronization, insufficient parallel work, device compute and metric visibility.
- Correlate process, device, cgroup and application progress in the same observation interval; state competing explanations and a discriminating test.
- Compare the prescribed 200 ms and 50 ms serial loader simulations at fixed work and validate count, content and timing before interpreting results.
- Report a supported conclusion, uncertainty, safe experiment and rollback; never claim actual model throughput or GPU operation from synthetic data.

Use the module evidence labels throughout: DOCUMENTED behavior, ILLUSTRATIVE example, SIMULATED fixture, CALCULATED arithmetic, OBSERVED only for actually executed authorized commands, RECORDED only with known provenance, HYPOTHESIS pending a test, VERIFIED FINDING only with discriminating evidence, ESTIMATED and PENDING/BLOCKED. A run of the toy program can be OBSERVED **as a synthetic program**, not as training or GPU evidence. All numerical incident values in this document are invented teaching fixtures unless expressly labeled otherwise. No actual GPU recording accompanies the roadmap.

## 2. Begin with the training workload, not the GPU graph

### 2.1 What training means at this stage

A model is a program-like mathematical system with adjustable parameters. During training, it processes examples, produces predictions or intermediate representations, evaluates an objective, calculates how the parameters should change and applies an update. The exact learning algorithm is taught later. For Linux performance work, treat the model as a consumer of prepared data and a producer of step-completion events.

A dataset is the collection of examples. A sample is one example under a declared counting convention: an image, a record, a sequence, etc. A batch is a group of samples processed together. A training iteration commonly denotes processing a batch; an optimizer step is a parameter update. These are not interchangeable in every framework: gradient accumulation may consume several microbatches before an update, skipped updates may occur, and distributed replicas complicate global counts. In this lesson a toy step consumes one fixed batch and commits one mock result. When observing a real job, use its actual definition and avoid assuming steps = batches = updates.

An epoch is a pass through the intended training dataset under a declared sampling policy. Shuffling, repeated sampling, distributed partitioning, incomplete batches, filtering and resuming may alter which examples are encountered. Raw step counts cannot establish equivalence of work. The purpose of measuring samples/s is to normalize by actual useful samples processed, not merely by loops attempted.

### 2.2 Data path and resource dependencies

```text
 Local files or authorized remote dataset
                 |
        storage / network requests
                 v
      OS page cache and file reads
                 |
      host RAM: raw data buffers
                 v
      CPU decode / parse / transform
                 |
        batching and bounded queue
                 v
      host memory: prepared batch
                 |
       host-to-device data transfer
                 v
       device memory: batch + model
                 |
      accelerator compute / update
                 v
      completed step and progress log
                 |
         checkpoint / metric output
                 v
        storage / network (as needed)
```

This is a simplified causal path, not a requirement that every stage be separate. Some stages use CPU instead of GPU, some preprocessed inputs are already in memory, some pipelines overlap, and some devices share memory with the host. A CPU-only job has no GPU starvation metric. A job with an accelerator need not read from disk on every step. A cached dataset might shift the bottleneck from storage to CPU parsing. A checkpoint can temporarily interrupt computation although input loading is healthy. A data read may be remote, so local block metrics cannot measure the complete input path.

**Producer and consumer analogy:** A kitchen prepares ingredient trays and an oven consumes them. If the oven requires 100 ms of processing per tray but a tray arrives only every 200 ms, the oven may wait. The oven being idle does not explain *why* trays are late. The delivery truck, the preparation table, a scheduling rule or a full staging area could be responsible. If the oven is slow and all trays accumulate, the kitchen may wait because the consumer cannot accept more. Diagnose direction of waiting, not just inactivity.

### 2.3 Producer/consumer queues and backpressure

The producer retrieves and prepares batches; the consumer runs the next model work when dependencies are ready. A bounded queue stores a limited number of ready batches. When the consumer is ready but the queue is empty, the consumer is starved. When the producer is ready to put a batch but the queue is full, it is backpressured. Both can occur at different times. Queue size is not a health verdict: an empty queue during shutdown or at an epoch boundary may be normal; a consistently full queue during poor progress points toward a downstream consumer or dependency.

```text
Producer ---> [ready batch queue: 0..K] ---> Consumer
    ^                 full?                      |
    |-------------- backpressure ----------------|
                       empty? -----------------> consumer waits
```

A queue can hide brief variability by prefetching. It cannot indefinitely compensate for producer capacity below consumer demand. A faster producer can instead fill the queue and consume host memory. The true objective is stable correct progress with acceptable resource cost. Increasing queue length without evidence may simply delay the next symptom.

### 2.4 Serial versus overlapped execution

For a serial toy step with stage durations L (loader), X (transfer), C (compute), and O (other overhead), elapsed time is approximately L + X + C + O when the stages do not overlap and all durations have compatible boundaries. For a perfectly overlapped two-stage pipeline with sufficient buffers, independent resources, no dependency bubbles and stable durations, the long-run period is approximately max(L,C), not L+C. Startup and drain still cost time.

```text
Serial, two batches (milliseconds, illustrative):
0          200    300          500    600
| loader A | C A  | loader B   | C B  |

Overlap, two batches (idealized):
loader:  |------ A 200 ------|------ B 200 ------|
compute:                     | C A 100 |  wait   | C B 100 |
          0                 200       300       400       500
```

The second example assumes a ready batch can immediately be consumed and loader B can proceed independently of compute A. For N batches with stable serial-in-stage two-stage operation, ideal completion time is L + C + (N−1) × max(L,C). Real schedules may include host-to-device transfer, kernel-launch gaps, synchronization, resource sharing, worker startup and checkpoint pauses. Do not subtract two durations from unrelated clocks or add overlapping stage times to explain a whole step. A stage can be busy throughout a window without being on the critical path. A critical path is the chain of dependent activities whose completion determines the completion time of the work.

## 3. What GPU starvation is and is not

GPU starvation is a **hypothesis about unavailable runnable accelerator work**: the accelerator is ready for useful work, but the work or input it depends on is not ready. Data-loading starvation is a subset: prepared batches do not arrive on time. It can occur in bursts and coexist with other constraints. A device may also be idle for reasons that are not a loader bottleneck, such as expected evaluation, synchronization, too little work, checkpointing or application failure.

NVIDIA-style GPU activity reports the portion of the device's sampling window in which at least one kernel was executing. It does not specify the fraction of peak arithmetic throughput, how many execution units were fully occupied or the speed of those kernels. Memory activity is a measure of device-memory read/write activity over the vendor window; it is not allocated VRAM and not a percentage of peak bandwidth. VRAM used/total is an occupancy ratio in the reported device memory scope, which may include allocator reservations, contexts and other consumers. Use the actual tool definition for the device, driver and partition. AMD utilization fields are not necessarily comparable to NVIDIA fields. Do not equate GPU busy %, hardware execution-unit occupancy, FLOPS, memory traffic and useful samples/s.

### 3.1 Recognize common patterns

| Pattern | Plausible hypothesis | Why not proof? |
|---|---|---|
| Low GPU activity, rising batch-ready wait, queue often empty | input supply is slow | synchronization or worker failure may prevent enqueuing |
| Low GPU activity, ready batches available, transfer wait increases | device-transfer path or dependency | wall time may include prior queued device work |
| GPU active nearly continuously, batches ready, step time high | device computation or device-memory bandwidth | kernels may be inefficient or other workloads may be active |
| High VRAM occupancy, low GPU activity | resident data/model or allocator cache, possibly waiting | occupancy does not establish an OOM or leak |
| High GPU activity with zero committed progress | repeated work, retries, slow kernels, initialization or metric mismatch | need progress logs and correctness evidence |
| Low GPU activity during planned checkpoint | intentional pause for persistence | normal if budgeted; compare checkpoint duration and frequency |
| Missing utilization metric | unsupported/permission/visibility issue | unavailable is not zero activity |

A GPU inventory command succeeding does not prove that the model can execute; refer to lesson 33 for the hardware → driver → runtime → application chain. A low sampled utilization average from a short window may miss bursts; the polling interval is not the device's internal sample window. Correlate with process/device identity, actual sample times and per-step progress. Never infer that the GPU belongs to your workload solely from its device index or host total.

### 3.2 Synchronization and host-to-device transfer awareness

The host may submit work to the GPU asynchronously. A CPU function returning quickly may mean a request was enqueued, not that computation finished. A synchronization point waits until required operations complete. An apparent long CPU-side wait for a device result can actually include earlier queued computation. Use the application's supported timing semantics or a validated stage instrumentation facility. Do not add synchronization at random just to measure time: it changes overlap and may alter the workload.

On a discrete GPU, a prepared batch often travels from host memory through an interconnect into device memory. The path involves a copy mechanism, device memory, bandwidth, latency and dependencies. Small transfers can have high overhead per byte; large transfers may consume time and memory. Pinned host memory and asynchronous transfers are framework-specific techniques that may help overlap under suitable conditions. They also consume host memory and require compatible device/stream behavior. This lesson does not configure them. Integrated/unified-memory systems have different movement and accounting paths; do not assume every accelerator uses identical PCIe copies. Lesson 31 covers topology; reported interconnect class is not measured transfer throughput.

## 4. Identify which resource limits the training pipeline

### 4.1 CPU preprocessing and scheduling

Raw records often require decoding, decompression, tokenization, parsing, normalization or augmentation before they are ready. A CPU thread may consume one logical CPU continuously even if total host CPU use is low. A pool of workers can increase throughput only when parallel work is available and effective CPU entitlement, memory and other resources permit it. Too many workers increase memory, scheduling contention and context switches; nested libraries may spawn additional threads. Worker count is not the same as CPU count.

Compare per-process/per-thread activity, per-CPU busy time and runnable pressure. Read effective affinity and cgroup CPU quota, not just `lscpu`. If the loader's cgroup is throttled, idle host CPUs may be unavailable to it. In a verified cgroup v2 path, `cpu.max` defines its quota/period, and changes to `cpu.stat` counters over the interval can reveal bandwidth throttling. Check ancestors and actual kernel semantics; no local throttling counter increase does not exclude an ancestor limit. Do not write cgroup limits in this lesson. A low IPC can be memory stalls or branches, not proof of CPU underutilization. Detailed profiling is deferred.

### 4.2 Host memory capacity, bandwidth and latency

Host RAM holds cached input, decoding buffers, prefetched batches and process state. Under memory pressure, allocation and reclaim can slow down the producer; major page faults and swapping may compete with dataset I/O. `MemAvailable` is an estimate of host headroom and is not container entitlement. Worker RSS can overlap shared mappings; adding all RSS values may double count shared pages. Look at cgroup charged memory, limits, pressure, swap-in/out rates and task progress, and distinguish caching from leaks. A memory-bandwidth-bound or memory-latency-bound CPU transformation can be slow even with plenty of available RAM; no amount of extra capacity necessarily speeds that access pattern. Specialized counters and controlled profiling belong later.

### 4.3 Storage read throughput, IOPS and latency

Training may read many small files, large sequential shards or randomly accessed records. Small random operations can be dominated by request latency/metadata work, while large sequential reads may be limited by bytes per second. Compressed inputs reduce transferred bytes but add decompression work. Linux page cache changes the physical-device load; an application can read many bytes while `iostat` shows little device traffic. Conversely, storage may be busy because another process or checkpoint is writing. Map the dataset path to the actual filesystem and storage layer, compare owned process I/O with device queue and latency, and correlate with input wait and checkpoint logs. `await` covers block request wait plus service time; `%util` is busy-time accounting, not a universal capacity ceiling for parallel devices. Never perform destructive benchmarks or drop caches to manufacture a result.

### 4.4 Remote data and network constraints

If examples arrive from a file server, object store or another approved endpoint, transfer throughput, request latency, connection reuse, request count, server queueing, DNS/TLS startup, retransmissions or remote throttling can delay batches. Interface counters measure network traffic, not necessarily this loader's useful payload. A lightly used link can still be latency-bound by sequential small requests. Local `iostat` can be quiet while a remote filesystem or service stalls. Use existing application logs, authorized interface counters, connection/request timing and approved server-side evidence; no external load tests, packet capture or new requests are required here. See module 04 and lesson 40 for layer-specific diagnostics. Network wait, storage wait and CPU preprocessing can be successive constraints in the same job.

### 4.5 GPU capacity, computation and failure boundaries

Device memory holds model state and intermediate data as well as input batches. A larger batch can increase useful parallelism but may consume more VRAM and host staging memory; a model may fail allocation even when host RAM is plentiful. Driver-visible memory occupancy is not enough to determine allocation success: inspect the actual application error, device scope and allocation behavior. Do not deliberately trigger GPU OOM, change clocks/power, reset a GPU, or terminate another user's process. A compute-bound stage may have ready inputs and long kernel execution; a device memory-bandwidth bottleneck may also appear as busy GPU activity. The high-level Linux tools cannot reliably separate these two without appropriate profiling. Defer kernel optimization, model architecture changes, mixed precision, distributed training, framework tuning and GPU-specific performance counters to subsequent disciplines.

### 4.6 The constraint can move

Suppose an input-path improvement reduces loader time below compute time. Now the accelerator may become the limiting stage, or transfers become exposed. More loader workers would then add cost without improving useful progress. Re-measure the complete path after each change; avoid optimizing a component simply because its metric is easy to change. A faster result that drops samples, changes labels or alters the intended training semantics is not a valid speedup.

## 5. Measurement contract: progress, scope and synchronized evidence

### 5.1 Define the baseline before collecting metrics

Write down the question, e.g. "Why did the median time for a fixed batch rise relative to the approved baseline?" Record job ID (sanitized), workload version, dataset manifest/hash, data order/sampling policy, actual batch size, accumulation convention, number of completed batches/updates, precision/model/config identity, starting state and checkpoint, warm-up policy, evaluation/checkpoint schedule, machine/VM/container identity, effective CPU entitlement, memory limits, mapped storage, device and driver/runtime version where applicable, UTC interval and monotonic timing method. Compare only equivalent work and timing boundaries. No actual model changes are required for this lesson.

Use a fixed sequence, not just equal run duration, when testing a speedup at fixed work. Record failures and skipped samples explicitly. For a real application, equivalent sample count is necessary but insufficient: compare input semantics, order where meaningful, outputs or loss/accuracy/checkpoint validity under the agreed correctness contract. Training may be nondeterministic; do not demand byte-identical model weights as a universal rule. The toy program is deterministic, so exact output digest equality is appropriate. For real comparisons, account for warm-up (cache, worker startup, device initialization), background jobs, temperature and virtualization contention. Avoid discarding slow trials after seeing results; define exclusion conditions in advance and record any excluded trial. Distinguish cold-start and steady-state windows.

### 5.2 Metric dictionary (reuse detailed earlier lessons)

| Metric / data source | Unit and scope | Interpretation and limitation |
|---|---|---|
| Completed steps / job progress log | count of committed steps | define batch versus update, exclude failed attempts from successful work but retain their time |
| Completed samples / manifest + progress | count; workload | count actual accepted records, distinguish unique vs repeated processing |
| Step elapsed / application monotonic timer | ms or s; per step | stage boundaries and overlap matter; do not equate enqueue time with completion |
| Loader wait / consumer instrumentation | ms; time waiting for ready input | not all producer work is on critical path |
| Queue occupancy / application telemetry | ready batches, count at instant | need trend, sampling and context; no Linux generic queue counter for this application |
| CPU / pidstat and mpstat | % over interval; task or logical CPU | per-task CPU may exceed 100%; host averages can hide one saturated CPU |
| CPU quota / cpu.max; cpu.stat deltas | µs quota/period; counts or µs over interval | hierarchy matters; throttled periods fraction is not CPU time lost |
| RSS / pidstat or procfs | typically KiB; task | shared pages, not exclusive memory |
| MemAvailable / free or meminfo | bytes or tool-specific units; host | estimate; not cgroup headroom |
| memory.current, memory.max | bytes or max; verified cgroup | accounting includes more than RSS; ancestors may limit |
| Swap-in/out / vmstat | rate with local units | distinguish active paging from occupied swap |
| PSI some/full | recent average %, total µs; host or cgroup | scarcity-related stalls; not utilization; system CPU full not meaningful |
| Storage r/s, w/s; await, aqu-sz | operations/s, ms, average requests outstanding; mapped block device | cache, layering, concurrent consumers; initial since-boot report differs |
| Process I/O / pidstat | kB/s as tool defines; owned task | not equal to same-window physical device bytes |
| NIC byte delta / interface counters | B/s or bit/s; interface | aggregate overhead and other traffic; no direct attribution |
| GPU activity / vendor tool | %, native sampling window; device | any executing kernels, not FLOPS or model progress |
| GPU memory activity / vendor tool | %, native window | read/write activity, not occupancy or fraction of bandwidth |
| VRAM used/total | MiB; device scope | ratio of memory used, not compute utilization |
| Temperature / vendor tool | °C; sensor | compare vendor-specific operating limits; no universal threshold or throttling proof |

### 5.3 Tool selection and bounded observations

The following table is a **command reference**, not an instruction to run every command. Run one bounded collector group at a time in the approved private environment. Select only relevant fields, supported versions and owned PIDs. The learner must establish the actual PID from the approved job launcher, check identity/ownership/parent or start time and namespace before and after measurement. Never signal a guessed PID. `p` and `gpu` are variables that must be assigned to verified identifiers by the learner; commands containing them must not be pasted with undefined values. If an owned job has multiple workers, sample each approved PID or use a verified job cgroup rather than assuming a parent includes all work.

| Command or interface (documented syntax) | Why, options and constraints |
|---|---|
| `ps -p "$p" -o pid,ppid,stat,comm` | inspect selected task only; snapshot; no command arguments; disappearance may mean exit or namespace mismatch |
| `pidstat -u -r -d -p "$p" 1 3` | CPU, memory/faults, I/O for selected task, three 1-s reports; sysstat optional; short-lived processes may disappear before sample |
| `mpstat -P ALL 1 3` | per-logical-CPU view in private VM; compare busy categories to entitlement and task scope |
| `vmstat 1 4` | first rate/CPU row generally since boot, three interval rows; process and memory columns snapshots; inspect r/b, si/so, us/sy/id/wa/st where available |
| `free -b` | byte-scaled memory view; use available not merely free; distinguish host vs cgroup |
| `findmnt -T .` | map private lab path to mounted filesystem; for real dataset use known authorized existing path, not unknown remote mount |
| `iostat -xz 1 4` | extended active-device stats, initial cumulative row plus three intervals; identify correct device; -z can omit inactive devices; no output does not prove no bottleneck |
| `ip -s link show lo` | private loopback observation; actual remote dataset use verified authorized interface and comparable counter deltas; no generated traffic |
| `/proc/self/cgroup` and `findmnt -t cgroup2` | read process membership/mount mapping; use owned workload PID for real job; derive actual mount root + path per lesson 24; don't assume mount root is the job |
| `/proc/pressure/{cpu,memory,io}` | notation for three paths, read each individually if present; cgroup equivalents after mapping; no trigger writes |
| `timeout 8s nvidia-smi -i "$gpu" --query-gpu=timestamp,index,utilization.gpu,utilization.memory,memory.used,memory.total,temperature.gpu --format=csv -l 1` | optional existing authorized NVIDIA workload only; check query support and selector; bounded vendor polling, read-only; 124 typically watchdog expiry, not successful full query; inspect output and errors; no reset or configuration |

Use `command -v` and installed `--help`/`man` before optional commands. Nonzero status means inspect stderr and the specific utility semantics; don't silently treat a missing field or failed collector as zero. Record status immediately. If system scope exposes unrelated users, restrict collection to authorized isolated environment or use fixtures. Avoid broad process dumps, raw traces, `/proc/PID/environ`, serials, UUIDs, remote endpoint secrets and dataset content. The optional GPU query is intended for an already-running approved workload, not the synthetic program. For AMD use the approved version-specific read-only interface from lesson 32; no vendor mapping by guessed field names. WSL, containers, cloud VMs, GPU partitions and older kernels may restrict hardware or PSI fields. No elevated privileges or packages need to be installed for the conceptual path.

### 5.4 Correlate rather than juxtapose

Use UTC for human-readable event alignment and a monotonic elapsed clock for duration. Counter deltas must have the same resource identity, same counting scope and origin; reject resets/negative deltas. Application events may use a different clock or host; estimate alignment uncertainty and avoid exact ordering claims within that uncertainty. A 1-second poll can average many 150-ms steps or miss a brief busy burst entirely. Do not assign a sample to a specific step unless the boundaries support that attribution. Record collector start/end, cadence, tool version, actual interval, statuses and workload start/end. An idle baseline before a job is not a substitute for a healthy active-workload baseline.

On the toy workload, the timing intervals are intentionally much shorter than a three-sample collector. Collect a bounded surrounding baseline and before/after snapshots, not pretend that all 1-second device metrics coincide exactly with six steps. If you want to study monitoring overhead, choose one of the permitted trials as an authorized monitored run on a separate session within the same cap (do not combine it with unmonitored timing statistics), compare it to a no-collector run and record any changed conditions. The toy's own measurement is the main source of stage timing. Do not extend the workload to make a graph attractive. On an authorized real job, select a brief window containing enough existing work to interpret the progress; never launch or prolong a job to satisfy sampling requirements.

## 6. Worked arithmetic and the original roadmap fixture

### 6.1 Rate and latency from fixed work (CALCULATED)

For a serial toy step, baseline loader L=200 ms and compute proxy C=100 ms, ignoring overhead/transfer: total 300 ms = 0.300 s; rate = 1/0.300 = 3.333 steps/s. Revised loader L=50 ms, compute proxy unchanged: total 150 ms = 0.150 s; rate = 6.667 steps/s. Step latency falls by (300−150)/300 × 100 = 50%; throughput rises by (6.667/3.333−1) × 100 ≈ 100% using unrounded rates. Speedup is 300/150 = 2×, not "200% lower latency". For four samples per step, 4/0.300 = 13.333 samples/s and 4/0.150 = 26.667 samples/s. Six complete batches contain 24 samples; nominal total elapsed is 6×0.300=1.800 s and 6×0.150=0.900 s. The measured program will have extra overhead and scheduler delay.

With perfect steady-state overlap, the period becomes max(200,100)=200 ms, or 5 steps/s; the revised period becomes max(50,100)=100 ms, or 10 steps/s. Six batches would finish in 200+100+5×200=1,300 ms versus 50+100+5×100=650 ms. These are model calculations, not predictions for arbitrary real training. A hypothetical 200-ms loader reduced only to 150 ms with a 100-ms compute stage yields a 250-ms serial period (1.2× speedup). Reducing the original loader to zero cannot make serial steps faster than 100 ms given the assumed compute stage, so the ideal limit is 3× (300/100). Real dependencies and overhead reduce attainable gains.

### 6.2 Roadmap Fixture D — original supplied synthetic data

No actual GPU recording was supplied. Fictional NVIDIA-style samples below use equal 1-second polling intervals; utilization is a displayed activity sample, not exact one-second FLOPS. The memory activity field is read/write activity time, not occupancy. Step times are illustrative stage values for a nonoverlapped toy pipeline, not real model execution.

| sample | GPU activity % | memory activity % | used MiB | total MiB | temp °C | loader ms | compute proxy ms | note |
|---|---:|---:|---:|---:|---:|---:|---:|---|
| 1 | 10 | 5 | 4096 | 8192 | 55 | 200 | 100 | loader-wait case |
| 2 | 90 | 30 | 4096 | 8192 | 56 | 200 | 100 | burst; sampled activity varies |
| 3 | 20 | 8 | 4096 | 8192 | 56 | 200 | 100 | loader-wait case |
| 4 | 55 | 15 | 4096 | 8192 | 57 | 50 | 100 | revised case |
| 5 | 65 | N/A | 4096 | 8192 | 57 | 50 | 100 | memory activity unsupported in sample |

For samples 1–3 mean displayed GPU activity = 40%, occupancy = 50%. For samples 4–5 mean displayed GPU activity = 60%, occupancy unchanged. Exclude unavailable field rather than replacing with zero; report sample count. Serial model expected step time 300 → 150 ms, expected rate 3.33 → 6.67 steps/s; verify fixed work in a real task before claiming improvement. A fictional AMD busy reading of 40% must not be equated with NVIDIA's without matching definition/window. If GPU is available, collect an authorized separate recorded set with actual model, driver, tool version, time, scope, supported metrics and redaction; never relabel this fixture as recorded.

### 6.3 Interpret Fixture D step by step

- Baseline displayed GPU activity: (10+90+20)/3 = 40%. Revised: (55+65)/2 = 60%. Change = 20 percentage points, or relative increase 50% (60/40−1). This is an arithmetic mean of displayed samples only; three vs two samples and unknown native windows are not robust proof of a real improvement.
- Baseline displayed memory activity: (5+30+8)/3 = 14.333%. Revised valid values: 15/1 = 15% with 1 valid of 2 samples. Do not replace N/A with zero (that would give misleading 7.5%). Coverage differs; these means do not demonstrate changed bandwidth.
- Occupancy at each row: 4096/8192 × 100 = 50%. The fraction of occupied VRAM is unchanged even though displayed activity differs. 8192 MiB = 8 GiB, 4096 MiB = 4 GiB. A memory-activity reading of 30% cannot be converted into bytes/s without appropriate metrics.
- The temperature values span 55–57°C in this fictional dataset. We cannot infer throttling, thermal headroom or a vendor limit from these values alone. No device is actually present in this fixture.
- The serial timing model predicts the rate change above. Do not combine the fictional GPU readings with real CPU observations from the toy as if they were the same run. Keep simulated versus observed datasets separate. The mean activity of 40%/60% need not equal the ideal compute-time fractions of 100/300≈33.33% and 100/150≈66.67%; native sampling and overlap differ and the fixture is illustrative.

**Hypothesis:** delayed data loading reduces useful progress in the stipulated serial pipeline. **Evidence:** loader stage duration decreases while proxy time stays fixed. **Test:** fixed inputs, same output count/digest, measure before/after stage and total times. **Remaining uncertainty:** no real loader, GPU kernel, transfer or training execution was measured; actual starvation cause requires a real job's readiness/wait/compute evidence and an authorized discriminating test.

### 6.4 Resource calculations (ILLUSTRATIVE and CALCULATED)

1. A dataset supplies 32 MiB per batch; measured useful data rate is 160 MiB/s in a comparable steady window. Ideal data-transfer-only lower bound = 32/160 = 0.2 s/batch, before latency, CPU transformation, cache behavior and contention. A device reading 500 operations/s at average 64 KiB/request transfers 32,000 KiB/s = 31.25 MiB/s for that operation population. Do not substitute physical-device bytes for accepted data without checking scope.
2. For 64 MiB of host-to-device data copied in 8 ms, 64/0.008 = 8,000 MiB/s = 7.8125 GiB/s. This arithmetic requires a completed copy of those bytes and a timer isolating copy duration; an asynchronous enqueue timer is insufficient. It does not establish link maximum capacity.
3. Four workers each holding two prepared 32 MiB batches imply 4×2×32 = 256 MiB of batch payload alone if buffers are distinct. This excludes worker state, metadata, copies, raw data, device memory and allocator overhead. Increasing from two to four workers under this model increases payload from 128 to 256 MiB. Actual queue accounting depends on framework and sharing.
4. For cgroup `cpu.max` of `100000 100000`, sustained quota = 1 CPU equivalent, subject to ancestors and scheduler. If `nr_periods` grows by 30 and `nr_throttled` by 18, 18/30 = 60% of counted periods were throttled; not 60% of CPU time lost. If usage delta is 2.7 million µs in 3 s, CPU time / wall = 0.9 CPU equivalent. Scope and compatible intervals must match.
5. If a verified cgroup memory `some total` increases by 450,000 µs in 3 s, 0.450/3×100 = 15% of that observation interval with some memory stalls. Not 15% of memory occupied. If an interface counter grows by 12,500,000 bytes over 2 s, throughput = 6,250,000 B/s × 8 = 50 Mbit/s; not necessarily dataset goodput.

## 7. Guided incident investigations (all SIMULATED)

For each case, identify the symptom, candidate constraint, competing hypothesis, scoped observations, least-risk discriminating test, and conclusion allowed by the evidence. Numeric comparisons here assume compatible intervals unless stated; no incident was induced or observed on a real host.

### Case A — CPU loader saturates one thread

A fixed-batch training job slowed from 120 to 220 ms/step. On a four-logical-CPU allocation the mean busy CPU is 27%, one core is nearly continuously busy, and the owned decode worker consumes approximately one CPU equivalent. The ready-batch queue repeatedly empties, device activity falls, storage await is close to baseline and memory PSI remains low. This supports CPU preprocessing or scheduling as a candidate. A low aggregate busy percentage is not contradictory: one fully busy logical CPU contributes roughly 25% if equally weighted. Competing possibilities: a CPU quota, serial decode path, memory latency or periodic lock wait. Check `pidstat`, `mpstat`, affinity, quota/ancestor throttling and application decode vs ready-wait duration; compare equivalent input on an approved already-available preprocessed fixture rather than altering a production job. Even if preprocessed input is faster, ensure semantics are equivalent. A confirmed shorter decode path with equal outputs supports a CPU-side dependency, not necessarily which instruction or cache is responsible.

### Case B — Storage path is slow

At the same fixed batch size, median ready-wait grows from 40 to 170 ms and mapped device read await grows from 4 to 24 ms. Average queue size grows from 0.8 to 4.8; task read activity and loader waits coincide. Under a stable matched population, 200 requests/s × 0.024 s ≈ 4.8 outstanding requests. That consistency is a lead, not proof that the storage hardware is faulty. Competing possibilities: checkpoint writeback, remote backing device, page-cache warm-up, unrelated I/O or memory reclaim. Inspect mapped storage, application stage timestamps, authorized device errors and memory pressure. Compare existing provenance-verified equivalent cold/warm windows separately, or approved identical input already available in cache; don't flush caches, scan large datasets or start a benchmark. If input wait decreases with a verified equivalent local input path and other conditions match, storage path is supported as a contributor, but do not identify a failing disk without independent device evidence.

### Case C — Host memory pressure after increased buffering

The job's configuration changed from two to four workers. Batch payload is 32 MiB, two prefetched batches per worker in the stipulated toy model. Estimated staging payload grows 128 → 256 MiB. Cgroup memory approaches its limit, memory PSI increases, swap-in/out occurs in the same interval, and useful progress drops. GPU activity is lower. Hypothesis: memory capacity/reclaim pressure slows producers, with secondary storage traffic. Alternatives: decode contention, unrelated workloads, cache warm-up. Check mapped cgroup limits and events, memory PSI, swap rates, task RSS and stage timing. Use the already-approved previous configuration and same data only if owner authorizes rollback and correctness/checkpoint integrity is assured. Do not intentionally trigger OOM or increase limits. Improved progress with reduced stalls supports the memory-pressure hypothesis under matched conditions. If RSS growth plateaus, do not infer leak. Actual worker tuning belongs to later ML systems study.

### Case D — Remote input latency while local disk is quiet

The loader fetches an approved remote dataset; application logs report 12 sequential requests per batch, each taking approximately 15 ms including remote service time. Even ignoring all other work, serial request time is 12×15=180 ms. Interface throughput is low relative to its nominal bandwidth and local block I/O is quiet. A plausible bottleneck is per-request latency or remote service queueing, not necessarily link capacity. Check existing request/response timing, errors and retries, endpoint ownership, service telemetry and data manifest. Distinguish sequential latency from bandwidth and DNS startup. Use a recorded equivalent local fixture for analytical comparison if available; no external network requests needed. A local improvement may remove several layers at once, so it does not isolate which remote component failed. Escalate with timings to the authorized service owner.

### Case E — Ready input but device progress remains slow

Ready queue remains full; loader wait near zero; device activity is high and completed-step rate has fallen. Device transfer stage appears longer, but instrumentation records host enqueue duration and not device completion. Candidate hypotheses include device compute, memory bandwidth, transfer contention, synchronization, changed work per batch, thermal/power limitation, or another workload. First verify progress semantics and model/data identity. Check scoped GPU/VRAM/temperature and any existing completed-stage timing; use only approved framework timing facilities in the later specialization. Never decide that bigger input buffers or higher worker count will fix a full queue. If valid timing unavailable, diagnosis remains pending. A high-busy device can still be efficient or inefficient; the symptom is regression at fixed work, not the utilization level alone.

### Case F — Host seems idle but CPU entitlement is exhausted

A 16-logical-CPU VM reports low host average CPU. The verified training cgroup allows one CPU equivalent; its usage over 3 s is 2.7 CPU-s and 18 of 30 counted bandwidth periods are throttled. Loader waits grow and the queue empties. Calculated usage is 0.9 CPU equivalent on average, about 90% of the nominal one-CPU quota under the stated assumptions, and only 5.625% of 16 equally available logical CPUs. Throttle-period ratio is 60%, not time lost. Check parent cgroups, affinity and per-task activity. Competing explanations include worker blocking or another task sharing the cgroup. An owner-approved equivalent workload on an already-entitled environment can support a quota hypothesis, but changing multiple variables (host type, data path, quota) prevents isolating quota. Do not alter quotas in this module. Document an escalation request with evidence and resource budget.

### Case G — Checkpoint pauses and misleading utilization

A job normally processes 100 batches in 20 s, then takes 5 s to write an approved checkpoint. Excluding the pause gives 100/20=5 steps/s; including it gives 100/25=4 steps/s. Both metrics can be valid if named correctly. A dashboard that averages only compute-active windows overstates end-to-end progress. Observe checkpoint log times and write I/O, compare cadence and checkpoint correctness. If pauses are planned and within expected time budget, low GPU activity during them need not be an incident. If checkpoint duration regresses, investigate the checkpoint path without disabling it: persistence and recoverability are requirements, not optional overhead.

## 8. Guided practice — fixed-work serial producer/consumer simulation

### 8.1 Admission and resource envelope

**Purpose:** demonstrate that reducing one artificial stage delay can shorten fixed-work elapsed time without changing the result. This is a staged timing experiment, not a real training benchmark. Both the loader and compute delay use sleeping, so the test does not exercise high CPU load, storage throughput, actual transfer, GPU kernels, model optimization or concurrency. The tiny deterministic transform serves only as an independent correctness contract.

Preferred environment: disposable local Linux VM with console recovery, ordinary non-root account, previously admitted private writable Linux filesystem and explicit owner authorization. Use the Stage 1 overview admission and safe-command policy (G3 safety/G4 live lab vetoes). If any gate fails, use Fixture D and the paper exercises only. The following conservative parameters are proposed teaching limits; they do not guarantee safety on every machine. Apply stricter owner limits.

| Resource | Limit / check |
|---|---|
| Processes | one foreground Python worker per trial plus its supervising timeout and shell; no loader subprocesses, no threads created by the helper |
| Work | six batches of four integer IDs, 24 distinct samples; only two loader modes 200 or 50 ms; fixed 100 ms compute proxy |
| Duration | nominal sleep total 1.8 s or 0.9 s; target ≤3 s, external 5 s TERM watchdog; observe responsiveness; a watchdog is not a guarantee against uninterruptible I/O |
| Repetition | up to three trials per configuration, organized as separate matched pairs; do not run continuously or concurrently; stop after any failed or over-budget run and investigate |
| Memory | owner-approved modest process budget (proposed ≤64 MiB for Python and its libraries; verify headroom before use, not a guaranteed hard cap); in-memory payload tiny; no stress allocation; verify VM/cgroup available memory, no ongoing pressure or OOM warning |
| Disk | only script, expected output and small text evidence in unique directory; combined ≤8 MiB active data and ≤8 MiB evidence; verify >64 MiB available and sufficient inodes and owner budget before each session |
| Network / accelerator | none; no external requests, GPU libraries, device queries or model downloads in this experiment |
| Thermal / reliability | hardware limits and responsiveness known; stop on warnings, excessive temperature relative to vendor requirements, unexpected pressure, low headroom, errors, lost responsiveness or scope change; do not adjust protection mechanisms |

You must have an approved VM, Bash, trusted installed Python 3.8+ (standard library), GNU `timeout`, `sha256sum`, `cmp`, `awk`, `sort`, `wc`, `date`, `df`, `free`, `vmstat` and `mktemp`; inspect installed versions. No package installation is necessary. The exercise uses a supplied Python program so no Python knowledge is assumed. Read the entire program and commands before use. If tools are unavailable or the environment is restricted, do not bypass permissions or acquire a GPU. Follow the original roadmap's allowed conceptual alternative. A WSL 2 primary environment, shared server, privileged container or unknown cloud host does not automatically satisfy the synthetic workload admission. No deliberate load is required even on an approved VM.

### 8.2 Prepare a private workspace and baseline

Start a new dedicated Bash shell in an already admitted local writable lab root. Verify physical path, local filesystem, account, effective limits, free bytes and inodes, and the VM owner's resource envelope. If any is unknown, stop. Use an ordinary user; never use sudo. The following proposed setup creates a new directory and no existing files are overwritten; `exit` ends this dedicated lab shell on failure. Check all outputs and stop rather than continuing after a failed preflight.

```bash
# Only in the admitted dedicated Bash shell; review before running.
if [ "$(id -u)" -eq 0 ]; then printf 'Refusing root lab\n' >&2; exit 1; fi
for tool in python3 timeout sha256sum cmp awk sort wc date df free vmstat mktemp cat; do
    command -v "$tool" >/dev/null || { printf 'Missing: %s\n' "$tool" >&2; exit 1; }
done
python3 --version || exit 1
timeout --version || exit 1
pwd -P || exit 1
df -Pk . || exit 1
df -Pi . || exit 1
free -h || exit 1
# STOP here unless the manual headroom, filesystem, ownership and safety checks pass.
```

After manual approval, in the same admitted shell:

```bash
umask 077
LAB=$(mktemp -d "$PWD/linux05-42.XXXXXXXX") || exit 1
cd -- "$LAB" || exit 1
printf 'Private workspace: %s\n' "$(pwd -P)"
date -u +%FT%TZ > baseline-start.txt || exit 1
free -b > baseline-memory.txt || exit 1
vmstat 1 4 > baseline-vmstat.txt || exit 1
date -u +%FT%TZ > baseline-end.txt || exit 1
```

`vmstat 1 4` includes initial historical rate/CPU values and three interval rows. Do not conflate the initial average with the later sample period. These are idle/surrounding observations, not active model metrics. Review baseline for pressure, memory, responsiveness and authorized scope before continuing. Preserve these outputs privately. Optionally inspect readable PSI files separately in the admitted VM; if absent record PENDING. The workload comparison's baseline is the slow-mode run, not these idle values.

### 8.3 Supplied helper (not a Python programming assignment)

Save the following complete code as `toy_training.py` in the newly created private directory only, using your normal approved text editor. It accepts exactly `slow` or `fast`, creates no files itself, reads no external input, does not train, and emits 24 deterministic result lines on stdout and a small timing CSV on stderr. A successful run requires valid inputs and a final `SUMMARY` line. The script uses a monotonic elapsed clock and process CPU time to separate sleeping from CPU activity. It refuses root. The measured stage times include actual sleep and small bookkeeping; they are not guaranteed exactly 200/50/100 ms. The `compute_ms` name denotes **compute proxy elapsed time**, not actual computation time.

```python
import os
import sys
import time

if os.geteuid() == 0:
    sys.exit("Refusing root lab")
if len(sys.argv) != 2 or sys.argv[1] not in ("slow", "fast"):
    sys.exit("Usage: python3 toy_training.py slow|fast")
mode = sys.argv[1]
loader_delay = 0.200 if mode == "slow" else 0.050
compute_delay = 0.100
rows = []
results = []
start = time.monotonic()
cpu_start = time.process_time()
for step in range(1, 7):
    t0 = time.monotonic()
    time.sleep(loader_delay)  # loader-wait proxy, not disk I/O
    batch = list(range((step - 1) * 4, step * 4))
    t1 = time.monotonic()
    time.sleep(compute_delay)  # compute-delay proxy, not GPU work
    results.extend((x, 2 * x + 1) for x in batch)
    t2 = time.monotonic()
    rows.append((step, len(batch), 1000 * (t1 - t0),
                 1000 * (t2 - t1), 1000 * (t2 - t0)))
end = time.monotonic()
cpu_seconds = time.process_time() - cpu_start
elapsed = end - start
if len(rows) != 6 or len(results) != 24:
    sys.exit("Incomplete synthetic result")
if elapsed > 3.0:
    sys.exit("Timing budget exceeded; reject trial")
for x, value in results:
    print(f"{x},{value}")
print("step,samples,loader_ms,compute_proxy_ms,step_ms", file=sys.stderr)
for step, count, loader, compute, total in rows:
    print(f"{step},{count},{loader:.6f},{compute:.6f},{total:.6f}", file=sys.stderr)
print(f"SUMMARY,{mode},{len(rows)},{len(results)},{elapsed:.9f},{cpu_seconds:.9f}",
      file=sys.stderr)
```

Follow the data flow in the helper: step numbers 1–6; batch IDs 0–3, then 4–7, etc.; wait for the simulated loader; make a tiny deterministic transform `2*x+1`; simulate compute delay; collect stage and total elapsed; produce outputs after the measured region. `time.process_time()` measures process CPU time, not sleeping wall time. The timing excludes Python startup and final output formatting/writes. That boundary is deliberately identical in both modes. The overall watchdog covers the entire Python command, including startup/output. No GPU utilization is measured. Timing rows are buffered in a tiny in-memory list to reduce logging overhead during the timed region.

### 8.4 Predict and run one matched pair

Predict results before execution: both modes must output identical ordered lines `0,1`, `1,3`, ... `23,47` with a final newline. Expected step count = 6, sample count = 24. Nominal times and rates are in §6. Record both expected and actual results separately. Verify that your saved script matches the shown code and has not been modified. Generate the independent expected result using AWK, then hash the inputs. In a new directory these names do not exist; use noclobber for evidence writes. Before each pair recheck owner headroom and temperature if reliable; never continue after a failed trial. Run one matched pair per admitted session, not an unattended loop. For up to three pairs repeat in separately created directories and alternate order (slow/fast, fast/slow, slow/fast) if admitted; for each pair keep everything else constant. Do not rerun a failure just to obtain a favorable result.

```bash
# In the new private directory only, after checking the script and safety.
# No existing output names allowed; use a fresh directory for each pair.
set -o noclobber
awk 'BEGIN {for(i=0;i<24;i++) printf "%d,%d\n",i,2*i+1}' > expected.csv || exit 1
sha256sum toy_training.py expected.csv > inputs.sha256 || exit 1
for mode in slow fast; do
    # Check approved headroom and responsiveness before each invocation.
    printf 'Check resource headroom and approval for %s; type yes to continue: ' "$mode"
    IFS= read -r approved || exit 1
    [ "$approved" = yes ] || exit 1
    date -u +%FT%TZ > "$mode.start.txt" || exit 1
    timeout 5s python3 -I -B toy_training.py "$mode" > "$mode.csv" 2> "$mode.timing.csv"
    rc=$?
    printf '%s\n' "$rc" > "$mode.status.txt" || exit 1
    date -u +%FT%TZ > "$mode.end.txt" || exit 1
    [ "$rc" -eq 0 ] || { printf 'Reject %s: rc=%s\n' "$mode" "$rc" >&2; exit 1; }
    cmp -s expected.csv "$mode.csv" || { printf 'Output mismatch\n' >&2; exit 1; }
    [ "$(wc -l < "$mode.csv")" -eq 24 ] || exit 1
    sha256sum -c inputs.sha256 || exit 1
    sha256sum "$mode.csv" > "$mode.output.sha256" || exit 1
    free -b > "$mode.memory.txt" || exit 1
done
cmp -s slow.csv fast.csv || exit 1
printf 'Both result files match the independent expected result. Review timing next.\n'
```

If using the reversed pair order, change only `for mode in slow fast` to `for mode in fast slow` in the copied procedure, not the mode parameters or helper. Python `-I` isolates import/environment settings and `-B` suppresses bytecode writes; neither makes arbitrary code safe. GNU `timeout 5s` supervises the foreground child; 124 typically means the deadline was reached. No arbitrary signal command or escalation is included. Exit 0 confirms successful completion of the program, not a speedup or actual training. `cmp -s` returns 0 for identical files, 1 for difference and >1 for trouble in GNU cmp; treat any nonzero as rejection. If interrupted, ensure the owned child and supervisor have exited before any cleanup. Do not send signals to unrelated PIDs, restart the VM abruptly or repeat failed runs. Escalate an unresponsive owned fixture to the lab owner/console recovery procedure. No root, no manual kill, no service mutation. If `errexit` is set in the current shell, launch the prescribed dedicated normal Bash shell with errexit disabled before the procedure so intended nonzero status can be captured.

### 8.5 Validate measurement evidence before calculating speedup

Read `slow.timing.csv` and `fast.timing.csv` privately. Expected format (ILLUSTRATIVE, abbreviated; not actual output):

```text
step,samples,loader_ms,compute_proxy_ms,step_ms
1,4,200.100000,100.100000,300.200000
... five more rows ...
SUMMARY,slow,6,24,1.802000000,0.002000000
```

The file contains a header, exactly six step rows, and a summary. The last line is a different record type, so don't average it with step rows. Use the following AWK validator separately for each file. It checks schema, count, order, numeric values, stage consistency (rounding tolerance), and budget; it does not independently prove the validity of the timing mechanism or environment. It calculates rates only after the evidence passes. Save as `validate_timing.awk` in the private directory. It is supplied code; use Module 03 AWK knowledge to understand the field separator, row conditions and END validation.

```awk
BEGIN { FS=","; good=1; n=0; sum=0; sumL=0; sumC=0; got=0 }
function num(s) { return s ~ /^[0-9]+([.][0-9]+)?$/ }
function abs(x) { return x<0 ? -x : x }
NR==1 { if ($0!="step,samples,loader_ms,compute_proxy_ms,step_ms") good=0; next }
$1=="SUMMARY" {
    if (got || NF!=6 || $2!=mode || $3!="6" || $4!="24" || !num($5) || !num($6)) good=0
    got=1; elapsed=$5+0; cpu=$6+0; next
}
{
    if (got || NF!=5 || !num($1) || $1!=n+1 || $2!="4" ||
        !num($3) || !num($4) || !num($5) || $3<=0 || $4<=0 || $5<=0 ||
        abs(($3+$4)-$5)>0.00001) good=0
    n++; sum+=$5; sumL+=$3; sumC+=$4
}
END {
    if (!good || !got || n!=6 || elapsed<=0 || elapsed>3 || cpu<0 ||
        sum/1000>elapsed+0.00001) { print "REJECT"; exit 1 }
    printf "mode=%s steps=%d samples=24 elapsed_s=%.6f cpu_s=%.6f\n",mode,n,elapsed,cpu
    printf "steps_per_s=%.6f samples_per_s=%.6f mean_loader_ms=%.6f mean_compute_proxy_ms=%.6f\n",6/elapsed,24/elapsed,sumL/n,sumC/n
}
```

In the admitted workspace, after the two results have passed the byte comparison:

```bash
LC_ALL=C awk -v mode=slow -f validate_timing.awk slow.timing.csv > slow.summary.txt || exit 1
LC_ALL=C awk -v mode=fast -f validate_timing.awk fast.timing.csv > fast.summary.txt || exit 1
cat slow.summary.txt fast.summary.txt
```

The validator rejects missing summary, wrong row count, invalid numeric fields, inconsistent stage arithmetic, wrong mode, impossible negative values and excess duration. It checks that summed nonoverlapping per-step elapsed time does not materially exceed total elapsed. It intentionally does not insist on exact sleep durations or a fixed speedup. Inspect all raw rows, compare actual mode delays to intended parameters, reject unexpected values or changed inputs, and record stderr errors. A `REJECT` summary is not an accepted result. The helper's status, output digest, and validator status are separate evidence sources. Decimal output uses Python's decimal dot; the AWK invocations explicitly use `LC_ALL=C` for reproducible numeric parsing. Any failed validation stops the experiment, not a reason to loosen checks.

For each accepted run compute elapsed seconds, steps/s = 6/elapsed, samples/s = 24/elapsed, mean step and mean loader/proxy time, and process CPU seconds/elapsed (average CPU equivalents). For three comparable pairs, calculate the median elapsed time and range for each mode; rate = fixed completed work / elapsed, and speedup = median slow elapsed / median fast elapsed. Also report each run and paired speedup so variability is visible. Do not average speedup percentages blindly. If only one pair is safely possible, report it as one observation, insufficient for repeatability. Do not manufacture additional runs. If compute proxy time or workload output changes materially, record confounders and withhold the speedup claim until the cause is understood. The workload is short, scheduling noise matters; don't report tiny-sample tail percentiles as representative.

### 8.6 Independent correctness and cleanup

Compare the outputs against the expected CSV, not just against each other: both could share the same bug. Check the 24 lines, ordered identifiers 0–23, expected arithmetic and digest. Review no missing/duplicate sample IDs, no output corruption and identical helper/input hashes. A digest establishes equality to the compared artifact; it is not independent validation of an incorrect expected file. Verify expected arithmetic separately (first and last rows plus count). Inspect raw statuses and timing validator results. Compare the pre/post memory snapshots as limited surrounding observations; they do not give peak Python RSS or actual loader pressure. Re-check cgroup/PSI if appropriate using approved read-only mappings. Report metrics unavailable rather than zero. For actual host observations use `OBSERVED (synthetic job)` and for the theoretical GPU fixture use `SIMULATED` separately.

No configuration was changed; rollback consists of discarding the private toy workspace or restoring the original approved slow-mode argument, not altering a system. Keep sanitized evidence as required. Ensure all foreground commands returned and no owned process remains. If a timeout/interruption left an uncertain state, stop and ask the lab owner to verify process identity and recovery. Only after inspecting the private directory and confirming the exact file list may you remove the individually created files by their explicit names or retain the directory as evidence. Do not recursively delete an unknown path, delete logs outside this workspace, or remove any pre-existing data. If removing all files, return to the known parent and use `rmdir` on the verified empty private directory. If the directory is not empty, inspect it rather than forcing removal. No production changes, credentials or personal dataset are involved.

### 8.7 Alternative learning paths and optional real-job observation

**No admitted VM or GPU:** use Fixture D, work the six-batch equations, explain stage timing, and construct a mock report labeled SIMULATED/CALCULATED. Record practical synthetic execution PENDING. Do not pretend to have verified GPU monitoring or actual speedup. No GPU is required for a successful admitted CPU-only simulation.

**Admitted VM, no GPU:** run the bounded toy, preserve actual mock timings/status/counts and analyze Fixture D independently. This demonstrates fixed-work measurement and analytical competency, not accelerator operation. Optional actual GPU observation remains PENDING.

**Existing authorized real workload and compatible GPU:** only if the owner approves a brief read-only observation, reuse its existing approved stage/progress instrumentation. Record exact data/model/config identity, effective limits and selected device/partition/PID ownership. Collect bounded existing job metrics using §5.3, align to progress timestamps, protect identifiers/logs and stop immediately on errors or environmental change. Do not start a training job for this exercise; no hardware purchase or paid API. Never alter workers, batch, model, driver, quotas, runtime, power, affinity, thermal controls, device settings or dataset. If the actual stage measurement is unavailable, mark it unknown rather than inserting mock timings. Real framework-dependent timing and controlled optimization need later training and owner authorization. A verified historical capture can be analyzed as RECORDED only with provenance (source, device, time, tool versions and workload scope); none supplied here. Missing provenance means unverified, not observed. A report can present a hypothesis without an experiment, but then it cannot call it a verified cause.

## 9. From bottleneck hypothesis to safe improvement

### 9.1 Diagnostic decision sequence

```text
Progress regression for equivalent work?
    no / unknown -> verify definition, correctness and baseline first
    yes -> compare stage timing and readiness
          |
          +-- ready queue often empty and consumer waits
          |     -> producer: CPU entitlement / decode / memory /
          |                  storage / remote path / worker failure
          +-- ready queue full, progress low
          |     -> downstream: transfer / device compute /
          |                    synchronization / checkpoint
          +-- incomplete or contradictory metrics
                -> check scope, timestamps, native sample windows,
                   errors and actual application semantics
          -> form competing hypotheses
          -> choose one authorized discriminating test
          -> verify unchanged work and improvement, or retain uncertainty
          -> remeasure whole path; new bottleneck may emerge
```

For every proposed action, predict both a supporting and a disconfirming outcome. For example: hypothesis H1 = loader wait caused the regression. Prediction: with equivalent prepared data delivered earlier, ready-wait duration falls and completed work per time rises while compute duration and correctness remain comparable. Disconfirmation: the queue was already full or timing improvement leaves step throughput unchanged. H2 = device processing is dominant. Prediction: input ready before compute, long completed device stage, no speedup when loader wait falls. H3 = entitlement or memory pressure prevents loader from preparing data. Prediction: compatible CPU quota/pressure or memory-stall evidence aligns with loader delays; an owner-approved comparison in equivalent permitted conditions helps discriminate. These predictions must be tested on a suitable workload before causal claims. A high-utilization resource might be healthy; the resource that limits useful work is the target.

### 9.2 Design review of potential improvements (awareness only)

| Candidate change | When it may help | Trade-offs / independent verification |
|---|---|---|
| Reuse validated preprocessed data | expensive repeated decode or transform | storage, provenance, freshness, reproducibility and changed augmentation risk; compare exact semantic contract |
| Cache approved inputs | repeated reads, avoid redundant remote/storage traffic | RAM/disk headroom, invalidation, sensitive data retention; separate cold/warm baseline |
| Bounded worker parallelism | independent CPU preparation and available entitlement | CPU contention, worker memory, ordering, data duplication, failures and cost; fixed work and sample manifest |
| Bounded prefetch | transient loader jitter and overlap opportunity | more staging RAM/VRAM, queue depth, stale input, longer startup; measure ready wait and headroom |
| Efficient batch transfers | copy overhead/transfer critical path proven | host memory pressure and concurrency constraints; completed-copy timing, not just enqueue |
| More accelerator capacity | proven device constraint and suitable scaling | cost, thermal/power, allocation/communication; capacity is not necessarily throughput |
| Restore approved prior configuration | recent bounded change regressed progress | preserve checkpoint, data semantics and original configuration; recovery and regression verification |

These are future design options, not commands or recommendations to modify a real training job at this stage. If investigating an existing production-like job, capture evidence before any change, agree on an authorization/change window, backup configuration and compatible checkpoint, verify ability to restore, set success and stop criteria, and change only one variable at a time. Verify functional outputs/checkpoint integrity, accepted sample count, stage and total progress, errors, memory/cost and any regressions; rollback with the owner's procedure if correctness or stability fails. Do not disable checkpoints, lower security or skip data merely to boost metrics. If no authorized test is available, document uncertainty and escalate to the workload owner. Lesson 45/46 will teach the fuller incident process.

### 9.3 Resource economics and performance trade-offs (ILLUSTRATIVE)

Assume a hypothetical fixed training task processes 120,000 samples, with a verified constant useful rate of 100 samples/s, then 200 samples/s after an approved equivalent-work optimization. Runtime is 1200 s = 1/3 hour versus 600 s = 1/6 hour. At an illustrative fully allocated instance price of ₹300/hour, linear runtime cost would be ₹100 versus ₹50, saving ₹50 (50%). Cost per 1000 samples: ₹100/120 = ₹0.8333 versus ₹50/120 = ₹0.4167. This is arithmetic using invented assumptions, not actual cloud prices or savings. Actual billed duration may include provisioning, idle time, minimum charges, storage/network, checkpoint work, failed trials and engineering effort. A GPU reserved for a fixed period may incur unchanged charges despite improved throughput. The correct financial denominator is accepted equivalent work, not displayed utilization. Increasing worker memory or instance class can raise hourly cost enough to offset speedup. For example, if a revised rate doubles but price rises from ₹300/h to ₹700/h, the hypothetical 1/6-hour run costs ₹116.67, more than the ₹100 baseline. Optimize for useful progress, cost and reliability jointly; energy savings require actual energy/power data, not an assumption from GPU percentages.

## 10. Engineering applications and scope boundaries

| Discipline | Practical application of this lesson |
|---|---|
| Software engineering | Instrument stage boundaries, validate deterministic transforms, avoid uncontrolled workers and measure correctness-preserving changes. |
| Data engineering | Diagnose slow ingestion, serialization, compression, cache effects and remote reads; use manifests to prove equivalent input. |
| DevOps/SRE/platform | Correlate capacity, entitlement, job progress and errors; use safe read-only checks, evidence-led escalation and rollback. |
| ML/deep learning and MLOps | Understand training step progression, dataset preparation, resource provisioning and reproducible performance baselines before tuning frameworks. |
| Generative AI and agent engineering | Recognize that preparing inputs and waiting on dependencies can limit useful model/agent work even when expensive compute is underused; do not infer token generation performance from training proxies. |
| Backend/distributed systems | Reuse producer/consumer queues, backpressure, dependency latency and progress measurement, not distributed training architecture yet. |
| Cloud/AI infrastructure | Understand effective CPU and memory allocations, device visibility, I/O and transfer costs before requesting expensive hardware. |

This lesson does not implement an ML model, a production data loader, PyTorch/TensorFlow training, asynchronous CUDA kernels, multi-GPU collectives, framework profiler, distributed scheduler or inference server. Those topics require later programming, ML and infrastructure modules. The mechanisms are introduced only to reason about Linux resource paths and measurements. The next file covers inference latency and throughput; do not confuse training step rate with requests/s or tokens/s. [Project 02](../Projects/02-ml-training-job-resource-bottleneck-investigation.md) will reuse this fixed-work comparison and evidence method; [Lab 06](../Labs/06-sample-gpu-utilization-and-memory-or-use-recorded-metrics.md) will reuse optional vendor observations or recorded/simulated evidence. They remain separate scheduled deliverables and are not completed by this lesson.

## 11. Common mistakes and troubleshooting the experiment

| Mistake or symptom | Correct response |
|---|---|
| GPU 20%, so definitely data loading | examine queue readiness, stage time, synchronization, transfer, entitlement, errors and scope |
| VRAM 90%, so GPU 90% busy | occupancy, activity, bandwidth and compute throughput are different |
| Host CPU idle, so loader cannot be CPU-bound | check logical CPU/thread saturation and quota hierarchy |
| Disk utilization 100%, so hardware is broken | verify queue/latency, mapped device, parallelism, process and workload progress |
| Low disk bytes, so no data-path issue | check cache, remote files, small requests, CPU decode and metadata |
| More workers always faster | bound buffers, memory, contention and ordering; controlled comparison only |
| `N/A` means 0 | explicitly mark unsupported, permission denied or missing sample |
| `sleep` simulation is a CPU/GPU benchmark | sleep proxies waiting, not actual accelerator or storage work |
| Two outputs match, therefore correct | compare each independently to a known correct expected artifact and verify count/order |
| Faster run but samples differ | reject speedup at fixed work; investigate semantics and manifest |
| 5-second timeout proves cleanup | check own child/supervisor exit; no indiscriminate kill; escalate blocked cases |
| Missing Python, sysstat or GPU tools | use approved installed utilities or supplied fixtures; no untrusted install or elevated access |
| Missing summary, partial CSV or validator rejects | retain statuses/errors privately, stop; don't calculate rates from incomplete work |
| Stage delay noisy or worse than prediction | document scheduling noise, scope and failed/slow trial; do not fabricate an ideal result |
| Tool metrics sampled in different windows | compare only with documented time/scope; preserve uncertainty and avoid causal claims |
| Step rate rose so training quality improved | performance and model correctness are separate; real validation must use agreed model/data contract |

## 12. Evidence report and independent mastery

### 12.1 Report template (fill in after completing the guided work)

```text
Title: Fixed-work training-like bottleneck investigation
Evidence path: [SIMULATED-only / OBSERVED synthetic / authorized real job]
Environment/admission: [ordinary user, private VM, owner approval, caps]
Scope and limits: [host/VM/cgroup/PID/device, tool versions, missing fields]
Workload: [helper hash, input/expected digest, 6 batches × 4, mode and order]
Timing boundaries: [monotonic measured region, UTC outer window, overhead]
Baseline and observations: [raw paths, statuses, units, scope and timing]
Trial results: [elapsed, step count, sample count, rates, loader/proxy time, CPU time]
Correctness: [expected CSV equality, input hashes, counts and result digests]
Calculated comparison: [median/range if valid, speedup, latency/throughput change]
GPU evidence: [Fixture D SIMULATED or separate authorized capture/provenance]
Symptom and competing hypotheses: [at least two, predicted evidence]
Discriminating test: [one variable, results and negative evidence]
Conclusion: [supported result, what remains HYPOTHESIS, uncertainty]
Safety/rollback: [headroom, stop rules, child exit, private artifact cleanup]
Cost implications: [assumptions, useful work denominator, no unsupported savings]
Pending competencies: [live mock / GPU / real training / installed compatibility]
```

Use the following blank comparison table rather than prefill nominal values as observations:

| Mode / trial | Evidence label | UTC window | Steps / samples accepted | Elapsed s | Loader mean ms | Compute proxy mean ms | CPU s | Steps/s | Samples/s | Output and status validation |
|---|---|---|---|---|---|---|---|---|---|---|
| slow 1 | | | | | | | | | | |
| fast 1 | | | | | | | | | | |
| slow 2 (optional) | | | | | | | | | | |
| fast 2 (optional) | | | | | | | | | | |
| slow 3 (optional) | | | | | | | | | | |
| fast 3 (optional) | | | | | | | | | | |

For simulated-only work, fill the theoretical table under CALCULATED, not OBSERVED. For a real authorized training job, use the job's actual step/sample definitions and stage completion semantics; omit toy-specific columns rather than inventing equivalence. Keep raw evidence private and share only redacted fields/hashes necessary for the assessment.

### 12.2 Independent exercises — attempt before requesting feedback

Do not use AI or consult the guided solutions while attempting these tasks. Explain your reasoning in your own words; record units, assumptions, evidence labels and alternatives. No actual resource saturation is required.

1. Draw the data path for a CPU-only training-like workload receiving compressed records from an approved remote store. Identify which stages disappear, which remain and how remote latency and CPU decode can compete. Explain how you would distinguish them without network load testing.
2. For a stipulated two-stage serial workload with 160 ms loader and 80 ms compute proxy, then 40 ms loader and 80 ms compute proxy, derive step time, steps/s, samples/s for eight samples/step, percentage latency reduction and speedup. Derive the corresponding ideal overlapped long-run periods and six-batch makespan. State assumptions.
3. Analyze a fictional four-sample device sequence: GPU activity 25, 75, N/A, 50%; device memory used 2048 MiB of 8192 MiB at all samples. Compute valid sample mean and occupancy; state why neither identifies throughput and why an unavailable field remains unavailable.
4. A 12-logical-CPU host has 20% aggregate CPU busy, a job cgroup `cpu.max` of `50000 100000`, and 12 throttled periods in a delta of 20 counted periods. Compute quota and throttled-period fraction. List at least two competing explanations for a loader delay and the evidence you would need to distinguish them.
5. A slow job has a full ready queue, increased synchronization wait and high device activity. Another has an empty queue, low activity and rising memory PSI. Construct two competing hypotheses per case, choose one discriminating test, state the disconfirmation and why more workers might not help. Do not modify a real system.
6. Use an authorized small synthetic experiment or paper alternative: create a proposed third loader-delay scenario and predict its outcome at fixed work; do not run altered code without admission, review and the original duration/resource envelope. Explain how you would independently validate its sample IDs and output digest, and why a sleep proxy cannot prove storage or GPU performance.
7. Prepare a cost comparison for 180,000 accepted samples at 150 vs 225 samples/s and hypothetical instance rates of ₹360 vs ₹480/hour. Compute total time, cost and cost per 1000 accepted samples under proportional billing. State at least three missing real cost factors and whether speedup alone justifies the new instance.
8. Produce a short engineering report using Fixture D and (if admitted) the separate toy run. Explicitly classify all fields as simulated, calculated, observed synthetic, missing or hypothesis. Identify one unsupported claim in a hypothetical report that states "GPU utilization rose, therefore training became twice as fast." Rewrite that claim accurately, describe one additional real evidence requirement, and defend your conclusion without AI.

### 12.3 Proposed lesson-level mastery gate

| Capability | Minimum evidence for design-aligned mastery |
|---|---|
| Conceptual pipeline | independent diagram and explanation of loader, transfer, compute, queue and feedback dependencies |
| Metric interpretation | correct GPU activity versus occupancy distinction, valid count for missing values, correct units and CPU scope |
| Arithmetic | independently correct serial and overlap timing/rate calculations, and clearly defined useful-work denominator |
| Diagnostic reasoning | at least two plausible competing hypotheses with a supporting/disconfirming test, no single-metric causation |
| Measurement methodology | controlled same-work comparison; accepted output/count/hash evidence; stage boundary, timing and scope limitations |
| Safety | correct admission, caps, no prohibited stress/driver changes, stop rules and cleanup; any safety/evidence breach vetoes pass |
| Evidence integrity | distinction between actual synthetic execution, actual training, simulated GPU data, recorded data and missing metrics |
| Engineering communication | defensible report with result, uncertainty, cost trade-off, next test and rollback boundary |

These are proposed specific criteria aligned to roadmap G11, not a new grading policy. For the full lesson practical gate, actual admitted fixed-work comparison and independent evidence are needed. Conceptual mastery may be demonstrated via fixture analysis while live execution is pending; do not record live operation as passed. Actual GPU hardware is optional for this conceptual scope; report GPU operation as unverified if not observed. The complete G11 gate also includes inference latency/rate/error arithmetic in the next lesson. No automatic module or capstone pass is implied by finishing this file. If a required prerequisite, safety check or correctness/evidence check fails, revisit the relevant material and remediate before claiming mastery. Do not advance until you can independently explain the differences between a measured mock speedup and real model training performance.

**Next conceptual handoff:** `43-inference-latency-throughput-and-resource-saturation-basics.md` uses the same discipline of fixed workload, progress and resource correlation, but replaces training steps with inference requests and response-quality contracts. Wait for the next scheduled file before studying its full content.
