# Controlled Benchmarking with fio and stress-ng Awareness

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `05-Linux-Performance-Monitoring-and-Troubleshooting/`  
**Subcategory:** `SC12-Controlled-Benchmarking-Incident-Response-and-Recovery/`  
**Scheduled file:** 44/66 (technical lesson 44/46)  
**Level:** Beginner to advanced foundational Linux performance engineering  
**Learning mode:** Mandatory conceptual and analytical work; optional admission-gated live benchmarking. No paid service, GPU or hardware purchase required.

## 1. Purpose, prerequisites and learning outcomes

You have learned to observe a running Linux workload and distinguish CPU, memory, I/O, network and accelerator constraints. Now you will learn to pose a controlled performance question, design a small experiment, measure what actually happened, and avoid making unsupported performance claims. Benchmarking is not the act of making a computer busy. It is a measurement procedure with a defined workload, outcome and comparison boundary. A useful result answers a specific engineering question and documents where that answer stops applying.

This lesson operationalizes Stage 0 system performance measurement, storage and memory architecture, virtual memory and hardware protection. It reuses Module 02 filesystem capacity, authorization, trusted packages, backups and recovery, Module 03 evidence manifests and validation, and Module 04 authorized diagnostics. Revise these lessons before any live activity:

| Prerequisite | Required knowledge |
|---|---|
| [02 — Measurement baselines](../SC01-Performance-Fundamentals-and-System-Baselines/02-measurement-baselines-units-sampling-and-observer-overhead.md) | Units, monotonic elapsed time, sampling, warm-up and overhead |
| [15 — iostat](../SC04-Storage-IO-Open-Files-and-File-Descriptors/15-iostat-device-latency-utilization-and-throughput.md) | IOPS, throughput, await, device busy time |
| [21 — time](../SC06-System-Call-Tracing-Profiling-and-NUMA/21-time-real-user-system-and-repeatable-measurements.md) | Wall and CPU time, repeated trials |
| [34 — Workload classification](../SC09-Resource-Bottlenecks-and-Process-Failure-Diagnosis/34-cpu-bound-memory-bound-io-bound-and-network-bound-workloads.md) | Bottleneck hypotheses and fixed-work tests |
| [24 — Cgroup limits](../SC07-Resource-Limits-and-Pressure-Monitoring/24-cgroup-resource-limits-cpu-memory-and-oom-events.md), [25 — PSI](../SC07-Resource-Limits-and-Pressure-Monitoring/25-proc-pressure-cpu-memory-io-and-pressure-stall-information.md) | Effective entitlement and scarcity-related stall time |
| [27 — Thermal awareness](../SC05-Hardware-Inventory-Kernel-Errors-and-Device-Health/27-sensors-temperature-and-thermal-throttling-awareness.md), [36 — Storage capacity](../SC09-Resource-Bottlenecks-and-Process-Failure-Diagnosis/36-disk-full-inode-full-and-deleted-open-file-incidents.md) | Model-specific thermal limits, storage/inode headroom and safe cleanup |
| [42 — Training performance](../SC11-ML-Training-and-AI-Inference-Performance/42-training-job-slowdown-gpu-starvation-and-data-loading-bottlenecks.md), [43 — Inference performance](../SC11-ML-Training-and-AI-Inference-Performance/43-inference-latency-throughput-and-resource-saturation-basics.md) | Application correctness, progress, and limits of synthetic proxies |

Entry diagnostic: explain why 4 KiB is 4096 bytes; calculate rates from 1000 operations in two seconds; distinguish a file from a block device, a cached read from a physical read, CPU time from wall time, and a safe command failure from a reason to elevate privileges. Identify an owned test directory and describe how to stop and clean up an owned child. If any answer is unclear, revise the corresponding prerequisite. The ability to read this lesson does not establish completion of upstream labs. The Stage 1 authorization and safety gates remain binding.

After study, you should independently define an experiment; distinguish synthetic from representative workloads; specify access pattern, transfer size, concurrency and completion semantics; calculate IOPS, bytes/s and latency; explain what fio and stress-ng measure; design an admitted, bounded read-only experiment and a CPU-load awareness exercise; assess interference and cache effects; reject incomparable or incomplete trials; and document evidence, limitations, safe stopping and recovery. Advanced depth here means disciplined foundational experimentation, not storage certification, hardware qualification, kernel tuning, distributed benchmarking or production load testing. Lessons 45 and 46 will reuse this method for incident investigation and recovery.

## 2. From measurement to benchmarking

### 2.1 What is a benchmark?

A benchmark defines a workload and measures a specified outcome under specified conditions. For example, ask: “How long does this VM take to read the same private 8 MiB file sequentially with 4 KiB synchronous reads when its cache state is described?” That is answerable. “How fast is Linux?” is not, because there is no defined work, system boundary or metric.

Distinguish four related activities:

| Activity | Question | Example | Limitation |
|---|---|---|---|
| Monitoring | What is happening? | Observe device queue and CPU activity during a normal task | Does not control causes |
| Benchmark | What performance is obtained under a stated workload? | Read a fixed quantity and time it | Applies to stated configuration and scope |
| Stress exercise | How does a resource behave under a controlled stimulus? | One CPU stress worker with limited duty cycle | May be unlike useful application work |
| Functional test | Is the expected work correct? | Validate input hash and expected results | A pass is not a performance claim |

A synthetic workload deliberately simplifies reality, e.g. fixed-size file reads. A representative workload approximates the relevant access patterns, dataset size, concurrency, cache behavior, dependency latency and correctness requirements of an actual system. It need not be actual customer traffic. A small teaching benchmark is synthetic, not representative of a large-scale training dataset. Real application validation must follow later, using a separately approved test environment and requirements.

### 2.2 Why measure before optimizing?

An engineer proposes that storage limits training throughput. A file-read benchmark may establish a narrow observation about the storage path, but cannot by itself prove the training pipeline is limited by storage rather than CPU decoding or GPU computation. Establish the actual application symptom, compare the relevant stage rate and progress, and test alternatives. Likewise, an inference API may be slow because requests wait in a queue even though individual disk reads are fast. Buying a faster drive without evidence could waste money.

A controlled experiment changes one factor while keeping other relevant conditions comparable. One independent variable could be access order, block size or an application configuration; dependent variables could be throughput, elapsed time and completion latency; controls include file, access count, engine, job count, cache policy, host/VM, time budget and observation tools. Write down the predicted effect and the evidence that could disprove it. A comparison with changed block size and queue depth cannot isolate either factor.

### 2.3 Experiment workflow

```text
Question and success contract
         |
         v
Authorization -> budget / recovery / environment checks --fail--> offline fixture
         |
         v
Baseline -> define workload and fixed controls -> predict result
         |
         v
Bounded run -> collect scoped evidence -> verify completed work
         |                                      |
         |                                      +--invalid--> reject / explain
         v
Compare comparable trials -> test alternative explanation
         |
         v
Verify cleanup, recovery, and publish qualified finding
```

Before running, decide what is a valid trial and what constitutes a stop. Do not discard unfavorable trials just because they contradict the prediction. Record invalid runs, e.g. a deadline stopped the job early, an unexpected background task appeared, a sensor became unavailable, or a tool returned an error. Stop if safety is compromised; never extend a run to force a complete result.

## 3. Storage workload mechanics

### 3.1 Data path and access patterns

```text
fio worker -> syscall / selected I/O engine -> filesystem
                   |                            |
                   |       buffered read ------> page cache -> cache hit -> RAM
                   |                            | cache miss / readahead
                   |       direct I/O ---------> block-layer requests (where supported)
                   |                            |
                   |                            v
                   |                     queue / driver / virtual disk
                   |                            |
                   +<------ completion -------- device/controller/cache/media
```

This simplified path is not universal: a cache hit can complete without submitting a block request; direct I/O is filesystem- and engine-dependent; network filesystems and layered virtual storage introduce additional paths. A logical I/O operation is the request issued by the benchmark; physical storage may see split, merged, prefetched or delayed operations. Do not assume a one-to-one relationship between fio and iostat counts.

Sequential access advances through adjacent offsets: 0, 4096, 8192, 12288, … . Random access selects offsets in another order. Sequential reads may benefit from readahead; random reads can reduce spatial locality. Rotating disks incur mechanical seek and rotational costs. SSD/NVMe devices remove mechanical motion but still have controller queues, flash management and locality effects. Random need not always be slower, especially when the entire working set is cached. Distinguish access pattern from data randomness; reading random offsets in a zero-filled file is random access, but the data itself may be compressible.

A read fetches bytes; a write changes bytes and can allocate storage, update metadata or cause delayed writeback. Buffered write completion may only mean the kernel accepted data into memory, not that it survived power loss. Persistence depends on filesystem, synchronization calls, device cache and guarantees across layers. File size, total bytes written, write amplification and physical flash wear differ. A benchmark that overwrites the same 8 MiB region repeatedly may issue vastly more than 8 MiB of writes. This lesson runs **no write benchmark**, trim/discard, raw device test, cache flush or persistence experiment. A one-time creation of a synthetic regular file is fixture preparation, not a throughput measurement. Any future write benchmark requires a separately approved disposable target, explicit total-write and time budget, recovery plan and verification of the durability contract.

### 3.2 Block size and queue depth

Block size (`bs`) in fio is the logical request size, not necessarily the filesystem block size or device sector size. A 4 KiB read requests 4096 bytes; a 64 KiB read requests 65536 bytes. At equal bytes transferred, larger requests generally reduce operation count and per-request software overhead, but may interact with cache, alignment, service time and access patterns. A small random lookup workload may need latency per request, while reading a dataset may care more about sustained bytes/s. Do not select sizes solely to maximize a score.

Queue depth is the number of outstanding I/O units at a defined interface. A synchronous worker generally submits one operation and waits for completion before continuing. An asynchronous engine can have multiple outstanding requests, subject to supported engine, kernel, filesystem, buffering, device and scheduling limits. `iodepth=1` with one synchronous worker is a deliberately serial test. Increasing configured `iodepth` with a synchronous engine does not create genuine asynchronous I/O. `numjobs` creates multiple job instances; it is not the same as one job's depth. Configured depth is not measured achieved depth. Multiple jobs might operate on distinct or overlapping regions; `size` is normally per job, so multiplying jobs can exceed the resource cap. This lesson holds one job and depth one throughout.

Consider an illustrative stable system at 500 requests/s with mean completion latency 4 ms. Average in-flight work at a matching boundary is approximately 500 × 0.004 = 2. This is Little's-law reasoning, not a proof of the configured queue depth, instantaneous queue length or physical saturation. It requires compatible workload and time/population averages. Increasing depth can hide waiting and improve throughput, but eventually queues and tail latency may increase. A high depth benchmark may be irrelevant to a synchronous application.

### 3.3 Buffered versus direct I/O

Buffered reads commonly access Linux page cache. A file recently written, hashed or read may be resident, allowing very fast subsequent reads while the physical device stays quiet. Buffered writes can be acknowledged before deferred writeback. Direct I/O typically seeks to avoid normal page-cache buffering for that file data; exact behavior, alignment requirements and fallback/error behavior depend on the filesystem and kernel. It does not bypass every storage/controller cache and does not imply durability. Do not set direct I/O to fix an unexplained benchmark, align arbitrary raw devices, or infer physical bandwidth merely from an option.

In this lesson choose `direct=0` explicitly. The small fixture is intentionally cache-prone; `invalidate=0` prevents fio's usual request to invalidate the test file's cache before I/O. It does not guarantee residency or remove background eviction. Hashing before a trial reads the data, so document that as part of the cache protocol; label the run buffered and pre-read, not verified warm or cold media performance. A truly cold-cache or direct-I/O device experiment is outside this teaching envelope. Never change system-wide cache settings or run a global cache drop to obtain a score. Record whether setup/verification I/O overlaps the measurement; delayed writeback may persist after file creation.

## 4. Metric definitions and worked arithmetic

| Metric | Unit and boundary | Interpretation and limitation |
|---|---|---|
| Completed logical operations | count, fio job and direction | Check partial/short or failed I/O; do not assume all requested work completed |
| IOPS | completions/s over the stated job time | May differ from block device operations/s |
| Bandwidth / throughput | B/s, KiB/s, MiB/s or decimal MB/s | Identify actual byte count and time; avoid mixing units |
| Submission latency (slat) | time to submit an operation, tool-defined | Depends on engine, may not be separately meaningful for sync I/O |
| Completion latency (clat) | time associated with submission through completion, engine-defined | Includes OS/path effects; not pure media latency |
| Total latency (lat) | fio I/O-unit lifetime, generally submission plus completion | Not whole application request latency |
| p95 completion latency | approximate 95th percentile of job I/O completion latencies | fio histogram/estimator and units matter; not application p95 |
| Device await | ms, iostat block request accounting | Includes device-path queue/service as defined, different scope than fio |
| Device busy time / `%util` | fraction of interval device is busy | Parallel SSD/RAID behavior prevents universal saturation interpretation |
| CPU time | CPU seconds, task/group as reported | Can exceed elapsed if multiple CPUs; resource usage not useful work |
| PSI | stall-time measures at system/cgroup scope | Corroboration, not CPU/space utilization |
| stress-ng bogo operations | stressor-specific artificial operation count | Not instructions, FLOPS, requests, or interchangeable units across methods/versions |

Read the output headers, including whether latencies are in ns, µs or ms, whether bandwidth is in KiB/s or kB/s, and whether time is job runtime or elapsed process duration. For conversion: 1 MiB = 1,048,576 bytes; 1 MB = 1,000,000 bytes; 1 ms = 1000 µs = 1,000,000 ns. Refer to lesson 02 for the full unit conventions.

### 4.1 Fixed work, different request sizes (CALCULATED)

An 8 MiB file contains 8 × 1,048,576 = 8,388,608 bytes. At 4 KiB per complete operation, 8,388,608 / 4096 = 2048 operations. At 64 KiB, 8,388,608 / 65,536 = 128 operations. The byte count is equal but the operation count differs by a factor of 16.

Suppose case A completes all 2048 4 KiB reads in 2 seconds: 2048 / 2 = 1024 IOPS, 8,388,608 / 2 = 4,194,304 B/s = 4 MiB/s = 4.194304 MB/s. Suppose case B completes 128 64 KiB reads in 1 second: 128 IOPS and 8 MiB/s. B has lower IOPS but twice the byte throughput. This does not make B better for all applications; the access sizes differ. It answers only the stated fixed-byte workload question.

### 4.2 Latency and tail behavior (ILLUSTRATIVE / CALCULATED)

Five toy latencies are 100, 120, 140, 200 and 540 µs. Sum = 1100 µs; mean = 220 µs = 0.22 ms; median = 140 µs. Using nearest-rank for this exercise, p95 rank = ceil(0.95 × 5) = 5, so p95 = 540 µs = 0.54 ms. The example is for learning percentile arithmetic, not a prediction or reconstruction of fio's histogram. Five observations cannot reliably describe a production tail. Averages can conceal long delays; do not average percentiles across trials as if that produced the pooled percentile. Keep individual distributions and compatible raw observations if pooled analysis is needed.

### 4.3 Complete versus truncated runs

Assume a three-second cap stops a 4 KiB trial after 1024 successful operations. Transferred bytes = 4,194,304 = 4 MiB; rate = 4/3 ≈ 1.333 MiB/s and 1024/3 ≈ 341.33 IOPS. Half the 8 MiB objective was completed. This may be a useful partial-window observation, but it is **not a valid fixed-work completion time**. A tool's zero exit status can still accompany completion of less work than planned if a runtime limit was reached. Validate error fields, operation/byte counts and runtime; do not pretend the full file completed.

### 4.4 CPU duty and sampling (CALCULATED)

A nominal 25% CPU-load target for one stress worker over 3 s corresponds to 0.75 CPU seconds in an idealized duty-cycle model. On four equally accessible logical CPUs that would be 0.75/(3 × 4) × 100 = 6.25% of aggregate time capacity. This ignores manager overhead, frequency changes, quota, scheduling, SMT and other tasks. The requested percentage is not a hard enforcement mechanism and does not guarantee measured usage. Actual CPU time must be measured within the correct process/group boundary. Do not confuse a 25% requested worker duty cycle with 25% of an entire machine.

### 4.5 Repeatability and noise

For three comparable synthetic fixed-work runs, elapsed 0.8, 1.0, 1.2 seconds: median 1.0 s, range 0.4 s. A separate matched series 0.7, 0.8, 0.9 s: median 0.8 s, range 0.2 s. Median time ratio = 1.0 / 0.8 = 1.25×; median time reduction = (1.0 − 0.8)/1.0 ×100 = 20%. Fixed-work rate increase would be 25%, not 20%. Overlapping ranges and three tiny trials require cautious interpretation; do not claim statistical significance. Check actual work, cache, temperature and background demand. A trend in wall-clock time can reflect CPU scheduling or initialization instead of storage performance.

## 5. fio: tool identity, job configuration and output

The Flexible I/O Tester is a configurable workload generator; jobs specify the target, access pattern, engine, block size, workload quantity and limits. A different tool with the same executable name exists (Fiona geospatial CLI). Verify both package provenance and binary identity, not just a name or a numeric version. In the roadmap's author environment the name resolved to Fiona, not a storage benchmark. In your environment it may differ. Treat missing/mismatched executables as BLOCKED; do not install from unknown sources or change PATH globally. Follow Module 02's approved package review if the optional tool is to be installed in a disposable VM. Use the exact installed release's `man fio`, `--help`, `--cmdhelp=option` and `--enghelp=sync` only after the executable is trusted. Never execute an arbitrary job file downloaded from the internet.

| Option in this lesson | Purpose and caveat |
|---|---|
| `--name=lab-read` | Descriptive job identifier; not target identity |
| `--filename=fixture.bin` | Explicit existing regular file, private working directory, not device |
| `--rw=read` | Sequential read only; random read is `randread`, discussed separately |
| `--bs=4k` | 4096-byte block under explicit binary convention `--kb_base=1024` |
| `--size=8m` | 8 MiB configured work for a single job; require exact completed byte count |
| `--ioengine=sync --iodepth=1 --numjobs=1` | Serial synchronous job; worker count not total tool helper process count |
| `--runtime=3` | Stops configured work at runtime cap if not already finished; not a wall-time guarantee |
| No `--time_based`, loops or repeat flags | Do not loop the file to fill the runtime |
| `--readonly --allow_file_create=0` | Additional safety guard and disallow creation of missing workload files |
| `--direct=0 --invalidate=0` | Buffered reads, no requested file-cache invalidation; not a cache-state guarantee |
| `--unlink=0` | Do not delete the test file after the job |
| `--eta=never --output-format=json` | Suppress interactive progress display; structured final summary (validate exact release's fields); output outside timed file data |

The total worker allocation, process start, setup, monitoring and exit may exceed job runtime. A shell watchdog is additional protection, not a guarantee against tasks in uninterruptible I/O. If the tool version does not support these options or the filesystem behavior is not understood, do not adapt by removing guards. Use the offline exercise. A `--readonly` switch is not permission to target arbitrary devices, use scheduler-changing options, or let job config expand into unknown paths.

For awareness, a minimal job file might contain a `[global]` section with the agreed safety and engine settings and a named `[lab-read]` section specifying pattern and file. A job file is executable workload configuration in the sense that it directs resource activity. Review includes, filenames, directory, job count, size, runtime, rate, offset, destructive operations, helper commands and all defaults. This lesson uses explicit command arguments rather than an imported file; there is no need to create an additional curriculum file. No write-mode command is provided. For random-read study, reason on paper about changing only the pattern, seed/random-map policy, actual completed bytes and pre-read procedure. Do not run extra tests beyond the agreed cap.

## 6. stress-ng: controlled resource-load awareness

stress-ng exercises selected subsystems with synthetic stressors. A CPU worker repeatedly executes selected computation methods; with a duty target it alternates computation and idle periods. Other stressors may allocate/touch memory, exercise storage, spawn processes or use specialized kernel interfaces. A test's name alone does not establish its resource bounds, safety or behavior; read the installed version's documentation and all defaults. Stress tests can expose thermal or stability issues, but can also disrupt workloads, trigger memory pressure, or take longer to stop than requested. This curriculum is not hardware fault induction. Never attempt stress-to-failure.

The only optional live stressor is the roadmap's `--cpu 1 --cpu-load 25 --timeout 3s` CPU demonstration in an explicitly admitted VM. `--cpu 1` requests one stress worker (the manager and helper processes still consume resources); `--cpu-load 25` requests approximately 25% duty for that CPU stressor, not a quota; `--timeout 3s` requests stopping after three seconds but cleanup can extend beyond it. `--metrics-brief`, if supported by the installed version, produces a compact metrics report. Require `--no-oom-adjust` in the installed release so the demonstration does not ask stress-ng to adjust its workers’ OOM scores; if unavailable, skip the live path. Bogo-operation counts and rates are artificial, method/version-dependent counters. A rate cannot be converted into model samples/s or API throughput, and one must not compare unrelated stressors or architectures without a justified comparable definition. A short run mostly measures startup and transients; never extend it here to obtain steady state.

Memory stressors can repeatedly touch allocated pages and force reclaim or swap. A virtual memory allocation parameter alone may not bound resident memory, ancillary allocations or system impact. Storage stressors can write repeatedly and generate wear; network stressors can consume sockets and traffic; fork stressors can exhaust PID space. For memory, storage, process and network stress concepts use the paper cases only. No `--all`, `--random`, zero workers (some selectors interpret zero as all CPUs), indefinite duration, memory percentage allocations, combined stressors, pathological modes, hardware controls or privileged stress operations. Do not disable OOM protection or raise limits to make a stress test run.

## 7. Laboratory contract — admission is a veto, not a suggestion

All live benchmarking is optional Tier D. Use an owner-authorized disposable **local Linux VM**, ordinary user, approved private Linux-side local filesystem, console access, snapshot/recovery procedure, known hardware/host thermal headroom, and explicit resource envelope. A shared server, container, WSL distribution or primary native OS is not an admitted benchmark target. The owner must approve host and guest impact; a VM can still heat or contend on its physical host. No benchmark if host sensor/limit visibility or trusted recovery path is missing. Work offline instead. The original Stage 1 admission, safety and mastery rules remain binding.

| Resource | Teaching envelope (maximum; stricter owner limit wins) |
|---|---|
| CPU | One active workload worker; one bounded collector group; no competing stressors; CPU demonstration target 25%, actual load may differ |
| Duration | Workload ≤3 s nominal, external 5 s TERM watchdog; separate supervised setup/cleanup checks; stop if not reaped, no automated forced escalation |
| Trials | At most three short measured trials per approved experiment, including any comparison arms; record warm-up as an additional operation, omit if cap would be exceeded. Do not chain repeated experiments without new approval |
| File and evidence | One existing private 8 MiB file; total active workload data ≤8 MiB; sanitized evidence ≤8 MiB separately; >64 MiB writable free space and sufficient free inodes/quota and VM backing headroom before setup; no additional test files of comparable size |
| RAM / PID | Owner sets explicit memory and process headroom for tool, cache, manager/helpers and collector; pre-check effective cgroup and parent restrictions, never intentionally approach limits; no memory stressor |
| Network / GPU | None required or generated by benchmark; no device queries outside authorized scope |
| Hardware | Owner-approved model-specific thermal limits and reliable host/guest monitoring; stop at warning, new pressure/errors, lost responsiveness, unexpected heat or unavailable essential telemetry; no clock/fan/thermal policy changes |

A three-second `runtime` and five-second `timeout` are **stop requests**, not guarantees. A watchdog sends TERM only to its controlled command group using normal supervision; uninterruptible tasks may remain. Do not start another trial until the exact workload/collector and any helpers have exited and been reaped; if in doubt stop the lab and contact the VM owner through the recovery console. Do not send broad signals, SIGKILL, or reboot as a default response. If the VM cannot be safely admitted, do not proceed, even if the commands are syntactically valid.

Before the live path, document: authorization and owner, VM image/OS/kernel, mount and backing storage type, permitted user and private root, trusted tool path/version and package, resource budgets including output/log limit and available memory/process slots, cgroup constraints, baseline, thermal policy and monitoring owner, planned stop and rollback, snapshot/console, and exactly which command(s) are authorized. A preflight command cannot validate all of these; manual admission and continuous supervision are required. Do not use `sudo`, edit service/system configuration, mount/unmount, change resource limits, remove files outside the fixture, or make hardware changes. Record only sanitized evidence; device serials, private mount paths, user names and process arguments must not be published.

## 8. Guided learning path A — offline analysis (mandatory, no load)

The following are SIMULATED teaching records invented for this lesson. They are not actual fio/stress-ng output, hardware readings, or a recording of a benchmark. The conceptual path satisfies analytical learning, not actual tool operation.

### 8.1 Read a synthetic fio-like report

```text
job=lab-read, pattern=read, bs=4096 B, engine=sync, depth=1, jobs=1
cache=buffered, pre-read protocol, no requested invalidation
requested=8388608 B, completed=8388608 B, read_ops=2048
job_runtime=2000 ms, errors=0, short_ios=0, writes=0 B
mean_clat=850 us, illustrative_p95_clat=1200 us
```

Compute 2048 / 2 = 1024 IOPS and 8 / 2 = 4 MiB/s. 850 µs = 0.85 ms; approximate clat-boundary average in-flight work, if stable and comparable, is 1024 × 0.00085 ≈ 0.8704. That fits a serial job's possible idle/submission time; it is not a measurement of physical queue depth. p95 1200 µs = 1.2 ms. All metrics shown are compatible with the defined synthetic job, but a hash and error/short-I/O check would still be required in a real trial. This summary alone cannot establish physical device latency or throughput.

### 8.2 Compare alternative explanations

| SIMULATED case | Evidence | Interpretation and discriminating test |
|---|---|---|
| A — Cache effect | Same 8 MiB file, buffered pre-read, fio 8 MiB/s, mapped device reports only 0.2 MiB/s in overlapping interval | Cache/readahead or scope/timing differences plausible. Verify path mapping and exact aligned windows; do not call 8 MiB/s disk throughput |
| B — Incomparable completion | Trial A finishes 8 MiB in 2 s; B stops after 4 MiB in 1 s | Equal measured rate 4 MiB/s but unequal completed work. Reject fixed-work elapsed-time comparison; keep partial rate evidence labeled |
| C — Queue growth | Paper-only workload: 1000 IOPS and mean 1 ms versus 1100 IOPS and mean 8 ms | Rate improves 10%, mean latency 8×; matched stable concurrency estimates 1 vs 8.8. Consider latency objective; don't increase live depth |
| D — Memory pressure | A hypothetical larger working set sees memory PSI rise, swap traffic and slower progress | Reclaim/paging or workload changes; examine cgroup limits, cache and process memory; never induce this |
| E — CPU load | Requested 25% worker duty; scheduler shows different measured share; VM steal and throttling appear | Target is not enforced quota. Correlate actual CPU seconds, effective capacity and workload window; don't raise load |
| F — Temperature warning | A simulated hardware warning and declining throughput after successive workloads | Stop, record and escalate. Frequency changes and temperature are clues, not verified throttling cause. Do not repeat to confirm |

In each case distinguish symptom, observation, hypothesis, competing explanation and next test. Use read-only evidence and one controlled variable if safe. For C, numerical change in rate does not establish device or application benefit. For F, safety vetoes the experiment even if a performance hypothesis remains untested.

### 8.3 Illustrative stress report

A SIMULATED worker report contains 60 artificial operations, 3 seconds elapsed, 0.72 user CPU seconds and 0.03 system CPU seconds. Bogo ops/s by elapsed = 60/3 = 20; combined CPU time = 0.75 s; effective worker CPU-time share = 0.75/3 ×100 = 25% of one CPU equivalent for the stated accounting scope. This is not 20 requests/s, 20 instructions/s or proof of matching the duty target in a real run. In an actual stress-ng summary inspect the precise field names, time base, method and process coverage. It is not appropriate to compare these artificial counts to fio IOPS or training steps/s.

## 9. Guided learning path B — optional admitted live exercise

**Do not execute any block until Section 7 is satisfied.** If a gate fails, use Section 8 and record `PENDING / BLOCKED` for practical skills. The following commands are proposed learner demonstrations, not author-side observations. Execute step by step, not as a single unattended script. Use a fresh dedicated Bash terminal; no root; stop on every unexpected result. Owner approves the exact executable resolved by the shell and its package/version; check `type -a` for wrappers, aliases, shell functions and competing installations. No installation is included. The VM supervisor must monitor temperature and responsiveness and be able to use the recovery console. No command below can replace that supervision.

### 9.1 Preflight and baseline

Read-only checks (except the later explicit directory creation). Inspect output privately. `fio --version` is meaningful only after package and executable path verification; typical Flexible I/O Tester versions look like `fio-X.Y`, unlike Fiona's usual CLI version/help. Identity requires multiple checks; the string alone is not enough. Optional sysstat, sensors and PSI are not prerequisites for offline study, but absence of required safety telemetry blocks live work. `timeout` here means GNU Coreutils semantics; verify implementation and help. These are bounded ordinary observations, not active stress.

```bash
# Dedicated ordinary-user Bash after manual admission, not on primary host.
if [ "$(id -u)" -eq 0 ]; then printf 'STOP: root not admitted\n' >&2; exit 1; fi
pwd -P
df -Pk .
df -Pi .
free -h
findmnt -T .
for tool in fio stress-ng timeout sha256sum stat dd mktemp; do
    command -v "$tool" || printf 'Unavailable: %s\n' "$tool"
done
# STOP and review package, real executable and version manually before proceeding.
```

`df -Pk .` reports capacity in 1024-byte blocks; `df -Pi .` reports inode availability. Verify the approved mount and >64 MiB writable headroom plus actual quota/backing-storage allowance. `free -h` is an approximate host/guest view, not effective cgroup memory; use lesson 24's namespace-aware inspection. Read authorized sensors and host owner limits. Record the no-work baseline, UTC start/end and actual monotonic interval. Choose one supported collector group: `vmstat 1 4` (discard first rate report) or `iostat -xz 1 4` (discard initial cumulative report) in a private single-user VM. Identify the mapped device rather than summing virtual and physical layers. If tool unsupported, document and use offline fixture for its analytical exercise. Keep output under evidence budget. Do not sample all processes or all devices in shared environments. A 1-second interval can miss a tiny fio job; record that limitation rather than aligning unrelated samples.

### 9.2 Create exactly one disposable regular fixture

This step writes one 8 MiB file (not a write benchmark). Do not do it if the filesystem is remote, shared, untrusted, has unknown thin provisioning/quota headroom, or cannot provide recovery. Use an approved writable local lab root as current directory; all path checks refer to this private newly created child. Do not run in an existing data directory. A `timeout` wrapper can stop setup before the complete file is written; if that happens do not benchmark. Delayed writeback and the pre-read from checksum must be recorded; the experiment is not a cold-device benchmark. Zeros are convenient and bounded but compressible; filesystem compression/dedup may affect physical allocation. The data is not a representative dataset. Verify owner, single link, regular type, exact size, no symlink and expected mount; file identity checks mitigate accidental path substitution but are not race-proof in an untrusted directory. Do not reuse an old path or let another process modify it. For review, use `stat -c '%d:%i %s %h %u'` (device:inode, size, links, owner). The file is read-only to ordinary writes after preparation; this is not a substitute for fio's guards.

```bash
# Run only after §7 and §9.1 are satisfied; all paths new/private.
if [ "$(id -u)" -eq 0 ]; then exit 1; fi
umask 077
LAB=$(mktemp -d "$PWD/bench44.XXXXXXXX") || exit 1
cd -- "$LAB" || exit 1
printf 'Private workspace: %s\n' "$(pwd -P)"
# Confirm mount, budget, owner, and absence of fixture.bin first.
[ ! -e fixture.bin ] && [ ! -L fixture.bin ] || exit 1
# 8 x 1 MiB = 8 MiB; exclusive creation, no arbitrary target.
timeout 5s dd if=/dev/zero of=fixture.bin bs=1048576 count=8 conv=excl status=none || exit 1
[ -f fixture.bin ] && [ ! -L fixture.bin ] && [ -O fixture.bin ] || exit 1
[ "$(stat -c %s -- fixture.bin)" = 8388608 ] || exit 1
[ "$(stat -c %h -- fixture.bin)" = 1 ] || exit 1
chmod u=r,go= -- fixture.bin || exit 1
stat -c '%d:%i %s %h %u' -- fixture.bin > identity.before || exit 1
timeout 5s sha256sum -- fixture.bin > input.sha256 || exit 1
printf 'Fixture prepared; review identity and headroom before any run.\n'
```

`dd` operands specify the zero-producing input, new regular output, fixed block size and count. `conv=excl` refuses an existing target; `status=none` suppresses normal transfer summary, not errors. Check local GNU version for support; don't remove the exclusive safeguard. `chmod u=r,go=` leaves owner read only and no group/other permissions; only this fixture is changed. No file is removed on failure automatically. If setup is interrupted, wait for the owned command to terminate; inspect the partial artifact and follow Section 9.6. Do not rerun the setup in the same directory. Use the manifest to detect unintended modification, not to prove every read was correct or durable.

### 9.3 Review and run the one bounded fio job

Before invoking the following block, inspect the trusted `fio` path, package ownership, `fio --version`, `fio --help`, `fio --enghelp=sync`, and relevant `--cmdhelp` options. Require confirmed Flexible I/O Tester and exact supported arguments. `command -v` alone is insufficient; if the identity is Fiona or uncertain stop. Verify workspace ownership, private mode, exact file identity and the active resource/thermal gates again. Ensure no old benchmark, no active setup operation, enough headroom, and an approved watcher. Read `identity.before` and `input.sha256` privately; pre-read check is part of the cache protocol. Run once for the baseline, no imported job files or command wrappers. Output JSON is created as a new file in the private directory with a 1 MiB file-size limit under GNU Bash's normal 1024-byte `ulimit -f` blocks (check local shell mode; if POSIX 512-byte units, the limit is stricter). It limits each file, not total storage or memory; this temporary child limit is not a host or shared-resource configuration change. If roadmap admission forbids even this child limit change, do not execute; use offline path. No host limit is raised. Standard error remains on the private terminal; stop on unexpected output and keep any manually captured logs inside the 8 MiB total evidence cap. Do not redirect arbitrary streams to persistent storage.

```bash
# In the exact newly created private workspace, with verified fio binary.
# Confirm pwd, identity and scope manually before this block.
if [ "$(id -u)" -eq 0 ]; then exit 1; fi
[ -f fixture.bin ] && [ ! -L fixture.bin ] && [ -O fixture.bin ] || exit 1
[ "$(stat -c '%d:%i %s %h %u' -- fixture.bin)" = "$(cat identity.before)" ] || exit 1
[ "$(stat -c %s -- fixture.bin)" = 8388608 ] || exit 1
timeout 5s sha256sum --check --status input.sha256 || exit 1
# Record start/end UTC separately and monitor with approved supervisor.
(
    set -o noclobber
    ulimit -f 1024 || exit 1
    timeout 5s fio --name=lab-read --filename=fixture.bin \
        --rw=read --bs=4k --size=8m --kb_base=1024 \
        --ioengine=sync --iodepth=1 --numjobs=1 --runtime=3 \
        --readonly --allow_file_create=0 --direct=0 --invalidate=0 \
        --unlink=0 --eta=never --output-format=json > fio-read.json
)
rc=$?
printf 'fio wrapper status=%s\n' "$rc"
[ "$rc" -eq 0 ] || exit 1
# A zero status still does not establish full work. Validate §9.4.
```

The external five-second watchdog and three-second job cap have different scopes. GNU timeout often returns 124 when its deadline is reached, 125 for its own failure, 126/127 for invocation/not-found failures, and otherwise the command's status (depending on options and signals). Consult exact local help/manual. A nonzero status means stop and diagnose, not retry with sudo. Ctrl-C or supervisor stop applies only to the controlled foreground job. If timeout cannot terminate a blocked task, do not leave it running or start a new job; use the approved VM escalation/recovery plan. Ensure the supervisor confirms termination of tool helpers before proceeding. A 1 MiB output limit is defensive and may truncate output/fail a job; truncated JSON is invalid evidence.

### 9.4 Independently verify the result

First confirm the job and all helpers have exited and the file identity/hash remain intact. A hash may perform file reads, so run after the timed measurement. Check `stat` and `sha256sum` using the same private manifest. In the verified private directory, after all activity is stopped, use these read-only checks:

```bash
[ -f fixture.bin ] && [ ! -L fixture.bin ] && [ -O fixture.bin ] || exit 1
[ "$(stat -c '%d:%i %s %h %u' -- fixture.bin)" = "$(cat identity.before)" ] || exit 1
timeout 5s sha256sum --check --status input.sha256 || exit 1
printf 'Fixture identity and digest checks passed\n'
```
 Inspect only the JSON generated in the admitted lab, not unrelated system output. Actual JSON schema depends on fio release; inspect the keys and units. For common fio JSON, `jobs` holds job objects with `error`, and directional `read`/`write`/`trim` summaries may include `io_bytes`, `total_ios`, `runtime`, `short_ios`, `drop_ios`, `iops`, `bw`, and `clat_ns`. Do not assume every key is present. If your version differs, inspect authoritative local docs or mark validation pending. A parser must reject missing critical fields, nonfinite/negative values, wrong job count, errors, short/dropped operations, incomplete work and unexpected writes/trim; do not coerce missing fields to zero. The following learner worksheet intentionally uses manual verification rather than version-specific automation:

| Check | Acceptance for this job |
|---|---|
| Command/wrapper status | zero; no timeout, errors or interrupted output |
| Job configuration | intended verified file, one read-only sync job, 4 KiB and depth one, explicit 8 MiB and no loops |
| Job output | one complete job, job error zero; check read operation count, short/dropped I/O and unexpected writes or trim; unknown required field blocks acceptance |
| Completed read bytes/ops | 8,388,608 bytes and 2048 complete 4 KiB I/O units, otherwise report incomplete trial |
| Timing | finite positive reported job runtime, distinguish ms from seconds and job from wrapper duration; zero rounded runtime means rate cannot be independently recomputed from it |
| Rate reconciliation | bytes / reported seconds and operations / seconds approximately agree with displayed summaries allowing reporting precision; explain deviations, never force agreement |
| File identity and data | same regular file, owner, link count, size, device:inode and digest; no unexpected files or changed inputs |
| Resource and safety | budget respected, no unexpected warnings, no residual tool/collector processes, evidence under limit |

`sha256sum --check --status input.sha256` returns zero on matching manifest and nonzero on failure; silence is intentional. For independent verification record the status, not just absent output. A hash does not prove the bytes returned to fio were all validated at application level; fio read test does not perform a full application integrity check. The original fixture and read count/short-I/O evidence are the defined functional contract for this limited exercise. Do not claim filesystem durability or actual model correctness.

If the tool finishes too quickly for collectors to capture, note that observation limit. Do not increase duration, file size or concurrency to create a visible graph. You may use up to three total identical short trials under separate explicit supervision, only if the original budget includes all setup/verification/monitoring effects and headroom remains safe. Each run needs a new evidence filename and same validated fixture; manually choose a fresh known path in the private directory, retain noclobber. No script loop is provided. If one run is invalid, record it; do not exceed the cap to replace it. If using only one trial, report one result and no repeatability claim. Compare against a fixed baseline and same measurement boundary. Compare with/without collector only if separately planned within three trials; otherwise overhead remains unmeasured. The tiny cache-prone workload is not a meaningful storage device performance ranking.

### 9.5 Optional one-worker CPU stress awareness

This is a **separate** explicitly admitted experiment, not simultaneous with fio or any other stressor. It may be skipped entirely. Use the disposable VM, ordinary user, trusted `stress-ng` version and compatible options, owner-approved host/guest memory/PID/CPU budget and reliable thermal supervision. Confirm no residual fio or setup activity, no critical work, baseline and recovery. Request one CPU worker at modest duty, three-second nominal duration and five-second external stop. Do not add options, memory workers or other methods merely to raise the score. If a CPU method isn't explicitly selected, the tool's default sequence depends on installed version; record it, do not compare across versions. It is acceptable to use only the paper example. Observe from one bounded collector group if safe, preferably an existing authorized CPU/thermal view; overhead is part of the result. The wrapper is not a hard CPU or memory quota. Stop immediately for resource-budget violation, heat warning or lost responsiveness.

```bash
# Only in a separately admitted ordinary-user disposable VM.
if [ "$(id -u)" -eq 0 ]; then exit 1; fi
# Verify stress-ng path, package, supported switches, and owner supervision first.
timeout 5s stress-ng --cpu 1 --cpu-load 25 --timeout 3s --no-oom-adjust --metrics-brief
rc=$?
printf 'stress-ng wrapper status=%s\n' "$rc"
[ "$rc" -eq 0 ] || exit 1
```

`--no-oom-adjust` preserves the inherited OOM-score policy rather than requesting stress-ng adjustments. `--metrics-brief` and `--no-oom-adjust` are for supported versions; if either is unsupported choose the offline path rather than making unreviewed changes. No `--verify` assumption: passing a stress command does not certify hardware health or full correctness. Record wall time, reported CPU times and method, error status and actual duty measurement if available. Confirm all manager/worker processes are reaped with the owner, verify post-run responsiveness, memory/PID/CPU pressure and temperature return toward baseline, and document unknowns. Do not compare the result to a useful application throughput metric. If the exercise cannot be safely stopped, follow the VM recovery procedure; do not attempt unrestricted signals or forced restart. If thermal telemetry or exact process ownership becomes uncertain, safety overrides evidence collection.

### 9.6 Cleanup and recovery (required even after failure)

The recovery plan is to stop the owned foreground command using its supervisor, wait for its exit and reaping, verify no residual workload and no changes beyond the fixture/evidence, compare pre/post headroom and responsiveness, and then remove only known owned files if authorized. No root, broad process search/signal, recursive delete, raw device action, service restart or global configuration change. If a task remains blocked, do not delete the file while it may still be used; record and escalate. Snapshot restore is an owner-approved last recovery path for the isolated VM, not a routine benchmark step. Restore only after preserving authorized evidence and confirming impact.

Retain necessary sanitized evidence privately. If deletion is approved and you have verified the original private directory, inode/file identity and ownership, remove only its individually created names (`fixture.bin`, `identity.before`, `input.sha256`, `fio-read.json`, any explicitly approved additional evidence filenames). Read-only owner mode does not prevent authorized directory-entry removal, but never remove a file with an unexpected identity. Check every result. If uncertain, leave the private directory and ask the lab owner. Remove the empty exact directory using `rmdir` after returning to its approved parent only when no remaining evidence is needed. Recheck `df -Pk` and `df -Pi` in the parent, `free -h`, relevant scoped PSI and temperature; cache/writeback can change naturally after completion, so exact equality is not required. Confirm functional responsiveness and absence of warnings, record remaining differences, and do not infer success merely from deletion exit status. Cleanup requires no global cache clearing.

## 10. Experimental interpretation, cost and industry context

The strongest finding from this small lab might be: “In this disposable VM, a one-job buffered read of a pre-read 8 MiB synthetic file completed X bytes in Y seconds under documented limits; cache state and observer resolution prevent a physical-device bandwidth claim.” That is preferable to a large speed number without conditions. If no live exercise was run, write “SIMULATED example, calculated X/Y” instead. Evidence at one layer is not evidence for all layers.

A reusable experiment report should contain the problem statement; scope and configuration; original baseline; testable hypothesis and alternative; input and output correctness contract; environment and cache protocol; exact tool and args/version; authorization/budget, timestamps and elapsed source; run order; raw results with status and missing fields; unit conversions and comparable trial table; median/range (when sufficient valid runs); relevant host/process/device observations; known measurement overhead; rejected/remaining hypotheses; conclusion limited to evidence; cleanup and recovery results; and a proposed follow-up with its own authorization. Use the Module 03 manifest/count/checksum conventions. Avoid invented values or universal utilization thresholds.

| Domain | Example of useful benchmark question | Why a synthetic score is insufficient |
|---|---|---|
| Software engineering | Does a parser complete the same input faster with fewer read calls? | Need unchanged output and end-to-end time, not only IOPS |
| Data engineering | Does a file-reader change improve ETL records/s? | Compression, parsing, remote data, memory and validation may dominate |
| DevOps / SRE / platform | Does a planned VM/storage change preserve the service's latency and error contract? | Host contention, cgroups, quotas and tail latency are relevant |
| ML engineering / MLOps | Is a training loader feeding batches at the required rate? | Step-time, correct data order, checkpoint and GPU execution matter |
| GenAI / agent engineering | Does retrieval or model-serving preparation reduce request delay? | Remote dependencies, model output and error/quality contracts differ |
| Backend / distributed systems | Does request progress improve at a fixed safe workload? | Queues, replicas, network and persistence semantics are distinct |
| Cloud / AI infrastructure | Can a less expensive configuration meet a workload contract? | Virtualization, billing, network and storage limits require measured representative performance |

Illustrative economics only: a compute allocation costs ₹120 per hour, a correct fixed-work job takes 10 minutes, and a validated configuration at the same hourly rate takes 8 minutes. Compute-time-only cost = ₹120 × 10/60 = ₹20 vs ₹16; saving ₹4 (20%) per job, ₹400 over 100 identical jobs, ignoring minimum billing, idle time, storage/network and measurement/engineering effort. A more expensive instance may eliminate the saving. Higher throughput on a toy fio run does not establish these cost reductions. Do not purchase hardware or cloud services for this lesson. Balance latency, throughput, accuracy, reliability, thermal safety, energy, observability overhead, cost, maintenance and scalability; never sacrifice protection to win a benchmark.

Compatibility: GNU/Linux utilities and option behavior vary by distribution and release. Device and filesystem support for direct I/O, timestamps, accounting, sensors and SMART vary. WSL and containers can expose different host/guest metrics; cloud virtual disks have provider-specific limits, burst credits and backing resources. These differences must be recorded, not normalized away. Do not run the live exercise in those environments under this roadmap. A VM lacking sensors or visible mapped device metrics is appropriate only for analytical study unless the owner can independently satisfy every mandatory admission requirement. No GPU is required. A missing tool or metric is unknown, not zero; do not weaken controls to obtain it.

## 11. Common mistakes and diagnostic responses

| Mistake | Corrective reasoning |
|---|---|
| Run any command named fio | Verify binary/package identity and installed manual; Fiona is unrelated |
| Use a raw disk or arbitrary filename | Only an existing, verified regular synthetic file in an admitted private VM; never a raw device |
| Treat file size as total I/O limit with looping or many jobs | Hold jobs=1, no loops/time-based mode, fixed work, validate actual bytes |
| Assume runtime guarantees termination | Internal cap and external watchdog are requests; verify cleanup and escalate stuck jobs |
| Ignore setup or cache | Pre-read and file preparation influence results; state cache and writeback context |
| Compare random to sequential while also changing depth | Isolate a single variable, record random-map/seed policy |
| Higher IOPS means faster | Compare byte size, throughput, latency and useful work |
| `%util=100` proves all modern devices maxed | Check parallelism, device mapping, queue and application progress |
| Use `--direct=1` to bypass every cache | Direct I/O is path-specific; controller caches and alignment remain |
| Use CPU duty target as hard limit | Actual scheduler/host/cgroup behavior differs; verify and stop if unsafe |
| Use stress-ng score as model throughput or health certification | Artificial counter, not useful work or proof of hardware health |
| Ignore timeout/partial output or missing metrics | Mark invalid or incomplete; don't fabricate full-work result |
| Run until a warning appears | Known safety limit and monitoring before execution; stop at unexpected warning |
| Increase size/runtime to reduce noise | Respect teaching cap; use fixtures, report uncertainty |
| Declare optimization without correctness | Verify identical work and functional outcome, comparable timing and no regressions |

## 12. Independent practice and mastery gate

Do not consult a complete solution until you attempt the tasks. Use small paper/synthetic examples; no extra stress or storage work is required. Write calculations with units and evidence labels. The practical path is optional only for environment-dependent live benchmarking; analytical mastery is mandatory.

1. Define an 8 MiB fixed-work test comparing 4 KiB and 16 KiB requests. Derive operation counts, propose the controls, and explain which conclusions would remain unsupported.
2. A report claims 1500 IOPS with 8 KiB requests and a 2 s window. Compute bytes and MiB/s; compare against the lesson's fixed 8 MiB cap and identify why the report cannot be accepted as the prescribed run.
3. Three synthetic matched trials complete in 1.2, 1.0 and 1.4 s; a proposed change yields 0.9, 1.1 and 1.0 s. Calculate median/range, time reduction and speedup; explain uncertainty and what additional correctness check is required.
4. A buffered job reports high bandwidth but iostat shows little traffic. List at least three hypotheses and a read-only discriminating check for each. Explain why a global cache drop is inappropriate.
5. Review a proposed job described as eight workers, 8 MiB per job, time-based repeated writes to an unspecified device. Identify every violation, propose a safe read-only alternative as a written plan, and explain why it must not be executed on the primary system.
6. A hypothetical stress worker requests 25% duty, reports 0.9 combined CPU seconds over three seconds on a two-CPU entitlement, and a new thermal warning appears. Calculate measured share, compare with target, choose immediate safe action, and explain why no further load should be generated.
7. An inference team claims a storage optimization cut latency from 250 to 200 ms, but response errors increased. Design a fixed-work comparison and evidence checklist covering correct output, latency population, throughput, error rate, and storage/CPU observations. Do not use real customers or a paid API.
8. Produce your own benchmark report from the simulated records or an admitted exercise. Include invalid-run handling, scope, explicit bounds, missing-data markers, hypothesis and alternate cause, verification and cleanup. Defend your interpretation without AI-generated answers.

Proposed lesson acceptance (not a new upstream curriculum score): pass analytical gate only if you can explain why synthetic scores cannot predict all real workloads, choose a meaningful workload and metric, correctly calculate units and distinguish job/physical scope, interpret partial work, distinguish duty from quota, state at least two alternatives for a reported speedup, and independently produce a bounded plan with recovery. Safety and evidence integrity are veto criteria; any destructive target, unauthorized environment, unsafe cap, or fabricated observation blocks acceptance regardless of other answers. Actual live benchmarking competence requires independently observed execution in an admitted VM, verified tool identity, valid completed workload, resource evidence and cleanup. If unavailable, report `Analytical path completed` only after independent assessment and `Live fio/stress-ng operation PENDING / BLOCKED`. No automatic learner pass, freeze or capstone readiness is granted by this file.

## 13. Handoff and learning sequence

Reuse the validated experiment worksheet and scoped baseline in [45 — Incident triage](45-incident-triage-hypothesis-evidence-and-root-cause-analysis.md) and [46 — Safe remediation and verification](46-safe-remediation-rollback-verification-and-postmortems.md). Lab 02 uses bounded workload classification, Lab 08 uses incident timelines and remediation checks, and Projects 01–03 reuse the same evidence contract. Do not execute later labs until instructed and admitted. The next lesson asks how to distinguish symptoms, triggers, contributing factors and supported causes; the purpose of a benchmark is to test a hypothesis safely, not to manufacture one.
