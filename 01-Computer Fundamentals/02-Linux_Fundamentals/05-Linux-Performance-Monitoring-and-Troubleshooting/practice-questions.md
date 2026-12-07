# Linux Performance Monitoring and Troubleshooting — Practice Questions

**Parent discipline:** `01-Computer Fundamentals/`  
**Parent stage:** `02-Linux_Fundamentals/`  
**Module:** `05-Linux-Performance-Monitoring-and-Troubleshooting/`  
**Scheduled file:** 66/66 · Module root  
**Purpose:** Formative revision and independent diagnostic reasoning; not a substitute for the formal mastery assessment or live project acceptance.

## 1. How to use this question bank

You are learning to reason from workload progress and resource evidence, not to memorize a sequence of commands. Read the associated lesson, close it, answer the foundational question, then progress to interpretation and an engineering decision. Each of the 46 lessons has one question at each of three levels (138 guided questions). Four additional integrated cases require your own evidence plan and are intentionally not solved here. Every numerical scenario is **SIMULATED** or **ILLUSTRATIVE**; arithmetic performed on those inputs is **CALCULATED**, never a measured production result. No actual hardware traces are supplied.

| Pass | What to do | Outcome |
|---|---|---|
| Foundation (F) | Closed book; explain concept in your own words and sketch mechanism | Recognize definitions and relationships |
| Intermediate (M) | Show units/denominators, select command, interpret evidence; then confirm syntax with local help | Correct interpretation and arithmetic |
| Advanced (A) | State scope, alternatives, evidence, safety and falsifying test | Defensible diagnostic decision |
| Integration (I) | Attempt a new scenario without answer key or AI; submit evidence plan and defend it | Transfer across subcategories |
| Revision | Compare guided responses with Appendix A only after attempting; correct and retry with changed values | Close specific gaps; record unresolved items |

Use [README.md](README.md) for sequence, [learning-notes.md](learning-notes.md) for review, [command-cheat-sheet.md](command-cheat-sheet.md) for permitted lookup and [command-recall-and-troubleshooting-drills.md](command-recall-and-troubleshooting-drills.md) for practical recall. The formal [mastery-assessment.md](mastery-assessment.md) uses independent evidence and G0–G13; these formative questions do not award those gates. Study Stage 0 and Linux Modules 00–04 as prerequisites. Do not infer that your prior learning or labs are complete.

**Suggested practice cadence (not a curriculum pass threshold):** 5–10 minutes per foundational/intermediate pair, 5–15 minutes for an advanced question, and 20–30 minutes per integrated case; take breaks and use spaced revision. Time estimates are study time, not execution durations. Work within each subcategory in original order. Revisit failed questions after a day, then a week. In self-review, label each answer correct, incomplete, incorrect or pending; no percentage is a replacement for safety or live mastery.

## 2. Safety, evidence and answer contract

These questions are paper/offline exercises by default. Command examples are DOCUMENTED syntax or proposed observations; not a copy-and-run script. `PID`, `$p`, approved devices, unit names and ports require validation in the original authorized lab. Do not paste placeholders or dangerous examples. Do not use root/sudo, change kernel or controller settings, alter GPU/drive protections, disrupt real services, generate external load, intentionally exhaust CPU/RAM/storage/inodes/FDs, or run raw-device benchmarks. Restricted observations require existing approval. No paid service or GPU purchase is necessary. When a tool is absent or permission denied, record PENDING/BLOCKED and use the analytical alternative. A synthetic result cannot establish actual GPU or hardware proficiency.

For any optional live follow-up, follow Stage 00 admission (G3/G4) and this module's G0, exact lab instructions and owner-specific stricter limits. Prefer private ordinary-user Ubuntu LTS VM; WSL/container/native scope may differ. Establish workspace, owner/identity, permissions, resource headroom, recovery console for Tier D, and exact cleanup. Use one collector group at a time, 1 s nominal interval and at most three interval observations; optional GPU loop <=8 s; at most three repeated short trials. Small synthetic inputs <=8 MiB and evidence <=8 MiB in admitted envelope, >64 MiB writable free space with inode/headroom checks. One finite owned compute process/thread, <=3 s nominal and <=5 s supervision where applicable. For projects use their exact specific caps; no additional request load beyond their approved bounded blocks. No benchmark or mutation unless authorized disposable VM and recovery path. Stop on pressure/thermal warning, unexpected errors, lost responsiveness, identity mismatch, budget breach, privacy risk or unknown scope. Timeout is not proof that blocked work ended. Reap only verified owned children; preserve accepted evidence and clean only exact fixtures. Do not weaken controls to obtain data.

| Evidence label | Use |
|---|---|
| OBSERVED | Admitted actual command, version, UTC/time context, status and output evidence |
| DOCUMENTED | Supported behavior, not execution |
| SIMULATED / ILLUSTRATIVE | Synthetic scenario or explanatory values |
| RECORDED | Historical evidence with provenance; unknown provenance marked unverified |
| CALCULATED / ESTIMATED | Derivation from inputs / planning estimate |
| HYPOTHESIS / VERIFIED FINDING | Testable explanation / corroborated scoped finding, with residual uncertainty |
| PENDING / BLOCKED | No access, missing tool, missing evidence, or required work unverified |

For each question, write: question ID, own explanation, scope and time window, metric unit, calculation, command or selected fixture, expected evidence and status, alternative explanation, authorized test and stopping/cleanup conditions where applicable. Keep raw logs private, sanitize published output, reference evidence IDs instead of secrets, and never use zero for missing data. For comparisons keep fixed work, input identity/output correctness, tool/version, scope, concurrency, cache/warm-up, actual elapsed time and observer overhead. Use median and range for three matched trials, not tiny-sample production tail claims. Counter decreases require reset-aware rejection/inspection, not negative traffic. Use SI and IEC units explicitly. In answers, choose a safe alternative if a proposed command cannot be supported by the local version.

## 3. Guided questions by subcategory — attempt before opening Appendix A

The F → M → A progression occurs within each lesson; advance to the next lesson only after reviewing gaps. Question IDs follow original filename numbers even where the displayed order is nonconsecutive.

### SC01 — Performance Fundamentals and System Baselines

#### Lesson 01 — Resource model

[Original lesson](SC01-Performance-Fundamentals-and-System-Baselines/01-resource-model-cpu-memory-storage-network-and-accelerators.md)

**Q01-F.** Draw a path from a dataset on disk to a CPU or accelerator and back to a result file. Label capacity, utilization, saturation and errors.

**Q01-M.** A worker completes 240 records in 12 s; a revised worker completes 240 in 8 s. Compute both rates and speedup.

**Q01-A.** A CPU is 20% busy but progress stalls. Give three resource hypotheses and evidence that distinguishes each.

#### Lesson 02 — Measurement

[Original lesson](SC01-Performance-Fundamentals-and-System-Baselines/02-measurement-baselines-units-sampling-and-observer-overhead.md)

**Q02-F.** Explain an idle baseline, active baseline, gauge, cumulative counter and interval rate.

**Q02-M.** A network RX counter rises from 4,000,000 to 7,000,000 bytes over 1.5 s. Calculate B/s and decimal Mbit/s. Convert 3 MiB to bytes.

**Q02-A.** Three same-input trials take 1.1, 1.3, 1.2 s with monitoring; three without take 1.0, 1.1, 1.0 s. Compare median/range, estimate overhead and explain how to test bias. What if a counter decreases?

#### Lesson 03 — Load

[Original lesson](SC01-Performance-Fundamentals-and-System-Baselines/03-uptime-w-load-average-and-linux-pressure.md)

**Q03-F.** What do the three load averages in `uptime` represent? What extra context does `w` provide, and what privacy risk exists?

**Q03-M.** An eight-logical-CPU VM shows load 8.0, CPU execution 10%, and several D-state tasks. Is CPU utilization 100%? Select next observations.

**Q03-A.** Load falls from 10 to 3 after an incident but request latency rises. Is recovery verified? Explain alternative reasons and compare PSI with load.

### SC02 — Process Inspection Signals and Scheduling

#### Lesson 04 — Processes

[Original lesson](SC02-Process-Inspection-Signals-and-Scheduling/04-ps-process-tree-pstree-and-process-states.md)

**Q04-F.** Distinguish PID, PPID, process tree and thread; explain R, S, D, T and Z.

**Q04-M.** Choose a command to inspect the current shell without collecting other users' command lines, and a tree view if installed.

**Q04-A.** A child PID in yesterday's log now exists but has a different parent/start time. Can you use that PID to diagnose or control yesterday's process?

#### Lesson 05 — Signals

[Original lesson](SC02-Process-Inspection-Signals-and-Scheduling/05-pgrep-pkill-kill-signals-and-graceful-termination.md)

**Q05-F.** Compare TERM, INT, HUP, STOP, CONT and KILL. Why is TERM preferred for a cooperative shutdown?

**Q05-M.** For a finite owned child, describe how to capture its identity, preview selection using `pgrep`, send TERM and confirm cleanup. Do not execute from this sheet.

**Q05-A.** A broad `pkill -f python` is suggested on a shared host; another process is in D state. Explain both hazards and safe alternatives.

#### Lesson 06 — Interactive monitoring

[Original lesson](SC02-Process-Inspection-Signals-and-Scheduling/06-top-htop-and-per-process-resource-observation.md)

**Q06-F.** Compare `ps`, `top` and `htop`. What is RES versus VIRT?

**Q06-M.** A multithreaded process reports 180% CPU in a one-core-normalized display over a 2 s interval. Estimate CPU seconds consumed and fraction of four fully eligible equal CPUs.

**Q06-A.** How would you capture three short observations of one owned process while avoiding process-control side effects, misleading first samples and incompatible display modes?

#### Lesson 07 — Scheduling

[Original lesson](SC02-Process-Inspection-Signals-and-Scheduling/07-nice-renice-and-cpu-scheduling-priority.md)

**Q07-F.** What do nice values mean for ordinary Linux scheduling? Do they guarantee CPU share?

**Q07-M.** Two owned jobs compete, one nice 0 and one nice 10. Predict the general tendency; why can it disappear when CPU is idle?

**Q07-A.** Plan an approved finite child experiment using `nice`/`renice`. Why might restoring a lower numerical nice require privilege, and why is a child exit safer here?

### SC03 — CPU Memory and System Activity Monitoring

#### Lesson 08 — CPU topology

[Original lesson](SC03-CPU-Memory-and-System-Activity-Monitoring/08-lscpu-nproc-and-cpu-topology.md)

**Q08-F.** Distinguish socket, physical core, logical CPU, SMT and affinity.

**Q08-M.** A VM reports 2 sockets, 3 cores/socket, 2 threads/core; `nproc` returns 4. Compute visible logical CPUs; what is actually available?

**Q08-A.** How do `lscpu`, `nproc`, affinity and `cpu.max` help when a container is slower than the host? Which result is not proof of capacity?

#### Lesson 09 — Procfs

[Original lesson](SC03-CPU-Memory-and-System-Activity-Monitoring/09-proc-cpuinfo-meminfo-and-process-status.md)

**Q09-F.** What is procfs? What do `/proc/cpuinfo`, `/proc/meminfo`, `/proc/PID/status` expose?

**Q09-M.** A selected process status shows VmRSS 204800 kB, VmSize 1048576 kB, Threads 8. Convert both memory fields to MiB using procfs binary units.

**Q09-A.** Why can summing RSS across workers overestimate physical memory cost? What should you do when an expected procfs field is missing?

#### Lesson 10 — Memory

[Original lesson](SC03-CPU-Memory-and-System-Activity-Monitoring/10-free-available-memory-page-cache-and-swap.md)

**Q10-F.** Explain MemFree, MemAvailable, cache, RSS and swap occupancy.

**Q10-M.** 8 GiB total, 0.25 GiB free, 2 GiB available, 1 GiB swap used. Compute available fraction and decide if OOM is established.

**Q10-A.** Available memory falls during warm-up and stabilizes; RSS grows with an expanding cache. Design a fixed-work test to distinguish cache growth from a leak.

#### Lesson 11 — vmstat

[Original lesson](SC03-CPU-Memory-and-System-Activity-Monitoring/11-vmstat-memory-paging-run-queue-and-io-wait.md)

**Q11-F.** What are r, b, si, so, us, sy, id, wa and st? Why is the first report special?

**Q11-M.** A later interval has us 22, sy 8, id 55, wa 10, st 5 (%). What is execution share under us+sy convention? Is wa CPU execution?

**Q11-A.** Choose a bounded vmstat command for three interval observations. Explain what rising b, si/so and wa together suggest and how to disambiguate.

#### Lesson 12 — pidstat

[Original lesson](SC03-CPU-Memory-and-System-Activity-Monitoring/12-pidstat-per-process-cpu-memory-and-io.md)

**Q12-F.** What does per-process CPU, RSS, faults and I/O help attribute? Are all faults disk I/O?

**Q12-M.** An owned worker used 0.9 CPU-s in 1.5 s; its read counter rises 3 MiB. Compute one-core CPU% and average read rate.

**Q12-A.** Select a bounded pidstat invocation, and explain why process I/O and device completions may disagree.

#### Lesson 13 — mpstat

[Original lesson](SC03-CPU-Memory-and-System-Activity-Monitoring/13-mpstat-per-core-utilization-and-cpu-imbalance.md)

**Q13-F.** Why inspect per-core rather than aggregate CPU activity?

**Q13-M.** Four eligible CPUs have execution shares 95, 5, 10, 10%. Compute simple equal-capacity mean. What could limit a single-thread worker?

**Q13-A.** Choose mpstat and process evidence to test whether imbalance is affinity, serialized work, or another process. Why not change affinity immediately?

#### Lesson 14 — sar

[Original lesson](SC03-CPU-Memory-and-System-Activity-Monitoring/14-sar-system-activity-and-historical-metrics.md)

**Q14-F.** What is historical collection and how is it different from live sampling?

**Q14-M.** A `sar` history file is absent for the incident date. Can you reconstruct exact utilization from current uptime or invent zeros?

**Q14-A.** Compare a historical 10-minute average with a current 1-second peak. Propose a defensible incident comparison and retention/privacy policy.

### SC04 — Storage IO Open Files and File Descriptors

#### Lesson 15 — iostat

[Original lesson](SC04-Storage-IO-Open-Files-and-File-Descriptors/15-iostat-device-latency-utilization-and-throughput.md)

**Q15-F.** Define IOPS, throughput, await, queue depth and %util. Why is %util not universal saturation?

**Q15-M.** Over 4 s, a block device completes 1200 reads of 8 KiB each, sum read latency 3600 ms. Compute IOPS, MiB/s and mean completion latency.

**Q15-A.** A device shows high busy time but stable throughput and acceptable latency. What other evidence would justify a bottleneck claim? Select bounded syntax.

#### Lesson 16 — iotop

[Original lesson](SC04-Storage-IO-Open-Files-and-File-Descriptors/16-iotop-and-per-process-disk-io.md)

**Q16-F.** What can iotop add to iostat? What access limitations may occur?

**Q16-M.** Device writes rise but owned task's reported write rate is small. Give plausible reasons.

**Q16-A.** The tool is absent or taskstats access denied. Choose authorized alternatives and explain why bypassing permission invalidates the exercise.

#### Lesson 18 — Open files

[Original lesson](SC04-Storage-IO-Open-Files-and-File-Descriptors/18-lsof-open-files-deleted-files-and-descriptors.md)

**Q18-F.** How can a deleted file still consume disk space? Distinguish a pathname and an open file reference.

**Q18-M.** Filesystem usage rises but du of the private directory does not. Select a scoped lsof query for an owned PID if installed.

**Q18-A.** A deleted-open log is held by a real service. What is a safe diagnosis and remediation plan without truncating `/proc/PID/fd/N`?

#### Lesson 19 — Descriptors

[Original lesson](SC04-Storage-IO-Open-Files-and-File-Descriptors/19-proc-pid-fd-and-file-descriptor-exhaustion.md)

**Q19-F.** Distinguish file descriptor, open-file description, EMFILE and ENFILE.

**Q19-M.** An owned process has 62 descriptors, soft limit 64. Is it proven to have encountered EMFILE? How much nominal FD headroom remains?

**Q19-A.** Design a safe test of descriptor lifecycle using a tiny fixture and a few open FDs, without exhausting any limit.

### SC05 — Hardware Inventory Kernel Errors and Device Health

#### Lesson 17 — Inventory

[Original lesson](SC05-Hardware-Inventory-Kernel-Errors-and-Device-Health/17-lsblk-lspci-lsusb-and-hardware-inventory.md)

**Q17-F.** Which tool identifies block devices, PCI devices and USB devices? Why is guest inventory incomplete?

**Q17-M.** A virtual disk appears as vda and GPU is absent from PCI output. Can you infer host disk model or no host GPU?

**Q17-A.** Select a minimal privacy-safe inventory to relate private filesystem to device and accelerator; what information must not be published?

#### Lesson 26 — Kernel logs

[Original lesson](SC05-Hardware-Inventory-Kernel-Errors-and-Device-Health/26-dmesg-journalctl-kernel-and-hardware-errors.md)

**Q26-F.** Differentiate kernel ring buffer and systemd journal. Why are times and access important?

**Q26-M.** A device error appears in yesterday's kernel log, while current app latency is high. What cannot be concluded?

**Q26-A.** Plan safe kernel/application log correlation when dmesg returns permission denied; how handle missing evidence?

#### Lesson 27 — Temperature

[Original lesson](SC05-Hardware-Inventory-Kernel-Errors-and-Device-Health/27-sensors-temperature-and-thermal-throttling-awareness.md)

**Q27-F.** What are sensor reading, thermal limit and throttling? Why is no universal temperature threshold valid?

**Q27-M.** A fictional sensor reports 82°C with no identified component. Is it safe to continue a benchmark?

**Q27-A.** How would you distinguish thermal throttling from quota or power/clock behavior without changing cooling, power or firmware?

#### Lesson 28 — Drive health

[Original lesson](SC05-Hardware-Inventory-Kernel-Errors-and-Device-Health/28-smartctl-nvme-smart-log-and-drive-health-awareness.md)

**Q28-F.** What are SMART and NVMe health information? Does a passing status guarantee health?

**Q28-M.** SMART unsupported for virtual device; an NVMe health fixture shows rising media errors. What is justified?

**Q28-A.** Describe an escalation plan and safe query choice; why no self-test, raw-device write or firmware modification in this exercise?

### SC06 — System Call Tracing Profiling and NUMA

#### Lesson 20 — Tracing

[Original lesson](SC06-System-Call-Tracing-Profiling-and-NUMA/20-strace-system-call-tracing-on-owned-processes.md)

**Q20-F.** What does a syscall trace reveal and what are return value and errno?

**Q20-M.** A supplied `openat(..., "input.txt", O_RDONLY) = -1 ENOENT` precedes exit 1. What is suggested, and why is one failed call insufficient?

**Q20-A.** Design a bounded owned-command trace for a missing private fixture. What fields could expose secrets, and what if permission is denied?

#### Lesson 21 — Timing

[Original lesson](SC06-System-Call-Tracing-Profiling-and-NUMA/21-time-real-user-system-and-repeatable-measurements.md)

**Q21-F.** Explain real, user and sys time. Why can summed CPU time exceed elapsed?

**Q21-M.** Three correct trials take 2.4, 2.0, 2.2 s; revised 1.8, 1.7, 1.9 s. Calculate median/ranges, speedup and reduction.

**Q21-A.** A reported `real 1.0`, `user 2.4`, `sys 0.2` is possible for parallel work. What is CPU-equivalent consumption and why not claim exact core utilization?

#### Lesson 22 — Counters

[Original lesson](SC06-System-Call-Tracing-Profiling-and-NUMA/22-perf-stat-and-hardware-counter-awareness.md)

**Q22-F.** Explain cycles, instructions, IPC and hardware-event availability.

**Q22-M.** A supported count gives 9 million instructions and 6 million cycles. Compute IPC. Another event shows not supported; what numeric value do you enter?

**Q22-A.** Two IPC readings from different architectures and workloads are compared to declare the faster machine. Critique and propose a fair test.

#### Lesson 23 — NUMA

[Original lesson](SC06-System-Call-Tracing-Profiling-and-NUMA/23-numactl-lstopo-and-numa-locality-awareness.md)

**Q23-F.** Define NUMA node, locality, interconnect and affinity.

**Q23-M.** Two nodes are reported by a VM; task runs on node 0 while data may be on node 1. What hypothesis arises? What remains unknown?

**Q23-A.** How use `numactl --hardware` or `lstopo --of console` without altering placement? Explain why topology alone cannot prove a bottleneck.

### SC07 — Resource Limits and Pressure Monitoring

#### Lesson 24 — Cgroups

[Original lesson](SC07-Resource-Limits-and-Pressure-Monitoring/24-cgroup-resource-limits-cpu-memory-and-oom-events.md)

**Q24-F.** Distinguish cgroup v1/v2, CPU quota, memory limit and host totals.

**Q24-M.** `cpu.max` is `75000 100000` and 4 CPUs are eligible; `memory.events` high increases 4→8, oom_kill unchanged. Interpret.

**Q24-A.** Host idle but job slows and throttling rises. How map exact cgroup and ancestors, and distinguish quota from OOM or application waiting without writing controller files?

#### Lesson 25 — PSI

[Original lesson](SC07-Resource-Limits-and-Pressure-Monitoring/25-proc-pressure-cpu-memory-io-and-pressure-stall-information.md)

**Q25-F.** What do PSI some/full, avg10/60/300 and total mean?

**Q25-M.** I/O `some total` increases 420000 μs over 6 s. Compute interval stall share. Is that avg10 or disk busy time?

**Q25-A.** Memory PSI rises in one container while host PSI is modest; explain scope and why missing PSI must remain missing.

### SC08 — GPU Monitoring and Accelerator Compatibility

#### Lesson 29 — GPU inventory

[Original lesson](SC08-GPU-Monitoring-and-Accelerator-Compatibility/29-nvidia-smi-gpu-inventory-utilization-memory-and-temperature.md)

**Q29-F.** Differentiate GPU activity, memory capacity/occupancy, memory activity, temperature and power.

**Q29-M.** A fictional GPU has 3 GiB allocated of 12 GiB and 70% vendor-reported compute activity. Compute occupancy; is memory bandwidth utilization 25%?

**Q29-A.** Select bounded read-only NVIDIA inventory and explain why a single GPU activity sample is not throughput or FLOPS.

#### Lesson 30 — GPU sampling

[Original lesson](SC08-GPU-Monitoring-and-Accelerator-Compatibility/30-nvidia-smi-processes-query-gpu-and-sampling.md)

**Q30-F.** What do per-process GPU memory and device samples tell you? What is their limitation?

**Q30-M.** Three equally weighted reported activity samples are 10, 40 and 25%. Calculate their mean. Can you claim full-run activity?

**Q30-A.** Propose a three-sample GPU observation plan with UTC times, field units, optional PID and privacy controls. What about absent GPU or unsupported query?

#### Lesson 31 — GPU topology

[Original lesson](SC08-GPU-Monitoring-and-Accelerator-Compatibility/31-nvidia-smi-topology-and-gpu-interconnect-awareness.md)

**Q31-F.** What are PCIe, NVLink and GPU/CPU locality in the context of data transfer?

**Q31-M.** A topology report suggests two devices share a path; transfers appear slower. Does this establish link saturation?

**Q31-A.** How would `nvidia-smi topo -m` support a transfer hypothesis without topology tuning?

#### Lesson 32 — AMD tools

[Original lesson](SC08-GPU-Monitoring-and-Accelerator-Compatibility/32-rocm-smi-amd-smi-and-vendor-specific-gpu-tool-awareness.md)

**Q32-F.** Why distinguish amd-smi and rocm-smi from nvidia-smi?

**Q32-M.** AMD fixture reports GFX utilization 45% and VRAM used 6/16 GiB. Calculate occupancy. Can you directly compare GFX utilization with another vendor metric?

**Q32-A.** Plan vendor-tool discovery and a safe fallback when a metric is N/A or version mismatch occurs.

#### Lesson 33 — Compatibility

[Original lesson](SC08-GPU-Monitoring-and-Accelerator-Compatibility/33-gpu-driver-runtime-compatibility-and-device-visibility.md)

**Q33-F.** Distinguish GPU visibility, kernel driver, toolkit/compiler, user-space runtime and application support.

**Q33-M.** nvidia-smi reports a CUDA compatibility version; nvcc not found. Does that prove CUDA application cannot run? Does it prove toolkit installed?

**Q33-A.** A device is visible on host but not inside a container. List authorized checks and what to avoid.

### SC09 — Resource Bottlenecks and Process Failure Diagnosis

#### Lesson 34 — Bottleneck classification

[Original lesson](SC09-Resource-Bottlenecks-and-Process-Failure-Diagnosis/34-cpu-bound-memory-bound-io-bound-and-network-bound-workloads.md)

**Q34-F.** Describe CPU-, memory-, I/O-, network- and accelerator-bound work; distinguish demand from saturation.

**Q34-M.** A worker's CPU is 90% on one eligible core, storage latency unchanged, output slows when input complexity increases. Is CPU cause certain?

**Q34-A.** Design a discriminating fixed-work comparison for storage wait versus network wait versus CPU quota, with two plausible alternatives retained.

#### Lesson 35 — Memory incidents

[Original lesson](SC09-Resource-Bottlenecks-and-Process-Failure-Diagnosis/35-out-of-memory-swap-thrashing-and-memory-leak-symptoms.md)

**Q35-F.** Distinguish OOM, swap thrashing, allocator failure, memory leak and legitimate cache.

**Q35-M.** `memory.events oom_kill` rises 2→3; job exits 137. What is supported and what is still uncertain?

**Q35-A.** Memory pressure rises and job slows but OOM counters unchanged. Plan safe diagnosis and recovery without forcing OOM or dropping caches.

#### Lesson 36 — Capacity incidents

[Original lesson](SC09-Resource-Bottlenecks-and-Process-Failure-Diagnosis/36-disk-full-inode-full-and-deleted-open-file-incidents.md)

**Q36-F.** Distinguish disk bytes, inodes, quota and deleted-open files.

**Q36-M.** A private FS has 2 GiB of 10 GiB available but no free inodes. Can creating a new file fail? Compute available byte fraction.

**Q36-A.** df and du disagree on a real volume. Outline a safe investigation and why deletion or truncation is not first step.

#### Lesson 37 — Blocked I/O

[Original lesson](SC09-Resource-Bottlenecks-and-Process-Failure-Diagnosis/37-high-load-low-cpu-and-blocked-io-diagnosis.md)

**Q37-F.** Why can high load coexist with low CPU and blocked tasks?

**Q37-M.** Load 9 on 4 logical CPUs, execution 12%, b=5, await rises 3→35 ms, I/O PSI rises. Give a plausible explanation and one uncertainty.

**Q37-A.** How distinguish a slow remote filesystem from local disk contention, memory paging or stuck driver without force killing blocked tasks?

#### Lesson 38 — Process failures

[Original lesson](SC09-Resource-Bottlenecks-and-Process-Failure-Diagnosis/38-stuck-processes-zombies-orphans-and-signal-diagnosis.md)

**Q38-F.** What differentiates a stuck running task, zombie and orphan?

**Q38-M.** A zombie remains after TERM or KILL attempted. Why? What should a responsible owner investigate?

**Q38-A.** An orphan is adopted by a subreaper, and another child remains in D. Explain safe actions, stop rules and proof of cleanup.

### SC10 — Application Network and Service Troubleshooting

#### Lesson 39 — Execution errors

[Original lesson](SC10-Application-Network-and-Service-Troubleshooting/39-permission-denied-path-not-found-and-executable-errors.md)

**Q39-F.** Distinguish ENOENT, EACCES and executable format error.

**Q39-M.** A script exists and has execute permission but invocation reports no such file. What additional path could be missing?

**Q39-A.** Choose `stat`, `namei`, `file` and interpreter checks for owned fixture; explain why chmod 777 or sudo is inappropriate.

#### Lesson 40 — Network failures

[Original lesson](SC10-Application-Network-and-Service-Troubleshooting/40-port-conflicts-dns-failures-and-connection-timeouts.md)

**Q40-F.** Differentiate DNS failure, connection refusal, timeout, HTTP error and binding conflict.

**Q40-M.** A fictional server returns HTTP 503 with successful curl transport. Another client returns connection refused. Which layers are implicated?

**Q40-A.** Plan a bounded loopback health check using `ip`, `ss`, curl and jq. Why is HTTP 200 insufficient? What if another listener owns the port?

#### Lesson 41 — Services

[Original lesson](SC10-Application-Network-and-Service-Troubleshooting/41-systemd-failed-service-and-log-correlated-troubleshooting.md)

**Q41-F.** What do active, failed, exit status and readiness mean for systemd service?

**Q41-M.** A test unit shows active but `/health` responds degraded; another failed launch has EADDRINUSE. What checks next?

**Q41-A.** Plan owner-approved recovery of only an admitted private unit or mock, with journal correlation, rollback and regression verification. What if systemd absent?

### SC11 — ML Training and AI Inference Performance

#### Lesson 42 — Training

[Original lesson](SC11-ML-Training-and-AI-Inference-Performance/42-training-job-slowdown-gpu-starvation-and-data-loading-bottlenecks.md)

**Q42-F.** Draw loader/preprocessing → transfer → accelerator compute → progress; name two reasons for low GPU activity.

**Q42-M.** Serial synthetic stages take loader 120 ms, transfer 30 ms, compute 150 ms. Revised loader 60 ms; other stages unchanged. Compute step times, rates and speedup assuming no overlap.

**Q42-A.** How distinguish GPU starvation, host quota, transfer/sync or actual GPU compute bottleneck? Explain why sleep-proxy speedup does not establish model improvement.

#### Lesson 43 — Inference

[Original lesson](SC11-ML-Training-and-AI-Inference-Performance/43-inference-latency-throughput-and-resource-saturation-basics.md)

**Q43-F.** Define request latency, successful throughput, error rate, concurrency, TTFT and token throughput.

**Q43-M.** SIMULATED fixed 4 s window: 5 attempted requests, four correct successes with latencies 80, 100, 140, 280 ms, one timeout. Calculate success throughput, error rate, median and nearest-rank p95 of successful latencies.

**Q43-A.** Compare baseline (same 5 requests) with a revised service reporting lower median but 2 failures. How assess correctness, all-attempt failure, tail latency and cost without claiming SLO?

### SC12 — Controlled Benchmarking Incident Response and Recovery

#### Lesson 44 — Benchmarking

[Original lesson](SC12-Controlled-Benchmarking-Incident-Response-and-Recovery/44-controlled-benchmarking-with-fio-and-stress-ng-awareness.md)

**Q44-F.** Contrast fio and stress-ng; explain regular file, block size, queue depth, cache and watchdog.

**Q44-M.** A supplied read benchmark completes 128 requests of 4096 B in 0.5 s. Calculate IOPS and MiB/s; what happens if data comes from cache?

**Q44-A.** Design a safe VM-only benchmark plan and how to detect a wrong `fio` executable. What makes a CPU stressor unrepresentative?

#### Lesson 45 — Incident triage

[Original lesson](SC12-Controlled-Benchmarking-Incident-Response-and-Recovery/45-incident-triage-hypothesis-evidence-and-root-cause-analysis.md)

**Q45-F.** Distinguish symptom, trigger, contributing factor, hypothesis and verified cause.

**Q45-M.** After a config change, service error rate rises, but CPU also rises. Construct an evidence timeline and two competing hypotheses.

**Q45-A.** Propose an independent discriminating test with a result that would falsify each hypothesis; how handle incomplete evidence?

#### Lesson 46 — Recovery

[Original lesson](SC12-Controlled-Benchmarking-Incident-Response-and-Recovery/46-safe-remediation-rollback-verification-and-postmortems.md)

**Q46-F.** Distinguish mitigation, rollback, functional recovery, performance recovery and postmortem.

**Q46-M.** A mock restart exits 0 and returns 200 but JSON status degraded. What is the correct recovery verdict?

**Q46-A.** Design rollback and independent verification for a reversible synthetic change; include preventive action, owner and residual risk. How avoid regression?

## 4. Integrated formative challenges — no complete solutions supplied

All scenarios below are SIMULATED, not records of real incidents. Do not create the failure. Use the worksheet in §5; assess the quality of your reasoning against §6. These cases are practice, not the formal mastery assessment variants. If an independent assessment uses a similar case, require a fresh unseen fixture and a separately held answer oracle.

### I01 — Batch ingestion on a constrained VM

A fixed 36-record task produces identical correct output in every phase; each row is a hypothetical matched trial with the same observed CPU counter scope. Host CPU is mostly idle. A containerized task may have changed effective quota. The owner has not approved any controller changes.

| Phase | Wall s | Eligible logical CPUs | cgroup CPU usage delta (CPU-s) | nr_throttled delta | Device await ms | Correct output count |
|---|---:|---:|---:|---:|---:|---:|
| Baseline | 6 | 4 | 4.8 | 0 | 4 | 36 |
| Incident | 12 | 4 | 4.8 | 65 | 4 | 36 |
| Candidate recovery | 7 | 4 | 4.9 | 2 | 5 | 36 |

Tasks: calculate each successful record rate, CPU-equivalent use and baseline-relative elapsed change. Separate CPU consumption from entitlement. Specify exact cgroup hierarchy mapping and quota/throttling counter evidence needed; compare two competing hypotheses including a non-quota explanation. Propose only an authorized synthetic parameter restoration or escalation, with before/after correctness and independent repeats. State why one candidate recovery row is insufficient to claim final performance recovery.

### I02 — Storage and descriptor investigation

The following fictional reports are for a private test filesystem with no real customer data. No filesystem or process-control experiment is authorized yet.

| Observation | Baseline | Incident | Candidate recovery |
|---|---:|---:|---:|
| Free bytes (MiB) | 512 | 500 | 500 |
| Free inodes | 400 | 0 | 10 |
| Owned process FD count / soft limit | 14/128 | 118/128 | 15/128 |
| I/O some PSI total delta over 5 s (μs) | 25000 | 650000 | 50000 |
| Successful same-work output files | 10 | 0 | 10 |

Tasks: calculate three PSI interval stall shares and nominal FD headroom. State which capacity, descriptor and pressure findings are supported and which actual errno/device facts remain absent. Design a private-path inventory, scoped open-file inspection, I/O and workload test plan distinguishing inode exhaustion from quota, deleted-open file and blocking I/O. Identify an approved reversible remediation and prove output content/identity (count alone insufficient), no regression and cleanup. No disk filling, FD exhaustion or arbitrary deletion/truncation.

### I03 — Inference API contract regression

The synthetic service has no real model and returns deterministic record IDs. Each phase has five attempts in a comparable 5 s window; one request per ID, including failed attempts. A success requires transport status zero, HTTP 200, exactly one valid JSON object, `status=ok`, and correct response identity. A dash indicates no valid success latency, not zero. The illustrative records are already classified for the purposes of arithmetic; in a real investigation validate independently.

| Phase | Correct successes | Successful latencies (ms) | Failures |
|---|---:|---|---|
| Baseline | 5 | 40, 50, 55, 60, 90 | None |
| Incident | 2 | 30, 35 | 200/degraded; 503; transport timeout |
| Candidate recovery | 5 | 42, 51, 54, 61, 92 | None |

Tasks: compute error rate, success rate in requests/s, median and nearest-rank p95 for each phase; state why lower success median during incident does not indicate improvement. Write a schema/ID validation plan, retain failures and distinguish transport vs HTTP vs application health. Outline the event timeline, at least two hypotheses (including resource saturation and config failure), and a discriminating test in the owned mock only. Define rollback, regression check, evidence retention and a blameless postmortem. No production SLO or token-level claim; no unapproved request execution.

### I04 — Training pipeline with absent accelerator evidence

A synthetic comparison uses a fixed 20-record input with known output IDs. Recorded-in-fixture stage averages (serial assumption only) are 70 ms preprocessing, 40 ms transfer proxy, 90 ms compute proxy; a changed run reports 110/40/90 ms. Host memory available falls, cgroup memory high events rise, GPU utilization is unavailable and a historical vendor screenshot lacks provenance. There is no actual GPU and no permission to change any resource limit.

Tasks: compute ideal serial step time, rate and percentage slowdown; discuss overlap and why proxy timing is not actual transfer or compute. Distinguish memory pressure, data preprocessing, host quota and accelerator/synchronization hypotheses. Select aligned metrics and one safe synthetic change, design three matched repeat trials per mode subject to the original project caps (use Project 02's five-record implementation for any actual execution, not the 20-record paper fixture). Explain correctness checks, rollback, cost per correct step if billed at a stated hypothetical hourly rate, and unavailable GPU/historical evidence handling. Defend a next experiment without claiming actual GPU starvation.

## 5. Response worksheet (copy for each independent question)

```text
Question ID / attempt / date:
Source lesson(s) / prerequisite gap:
Evidence class (and provenance if recorded):
Workload, scope, identity, sample window, clock context:
Observation vs inference:
Metric name, numerator, denominator, unit and arithmetic:
Selected command/fixture and why; local tool/version, permissions, risks:
Expected result and alternative hypotheses:
Discriminating test, falsifying outcome and remaining uncertainty:
Admission, approved bounds, stopping criteria, recovery/cleanup:
Expected correctness oracle, negative case, independent validation:
Evidence ID / private raw path / sanitized summary:
Initial result (correct/incomplete/incorrect/pending):
Correction, fresh variation, next review date:
```

## 6. Formative self-review and revision

For guided questions, compare reasoning with Appendix A after writing your own answer. A different safe command or hypothesis can be valid when justified by the actual environment. For I01–I04, ask a reviewer to independently calculate the supplied values, verify your declared populations/windows, check your hypotheses are testable and confirm that the proposed tests respect authorization. Do not assign points for evidence you have not collected. Check: (1) explicit units, scopes and correct arithmetic; (2) correct causal uncertainty and competing hypotheses; (3) independent output/health and recovery checks; (4) safe bounds and privacy; (5) reproducibility and trade-offs. A safety/evidence problem is a stop condition, not a minor scoring deduction. No final mastery score is given here; apply the separate formal assessment and project acceptance contracts.

### Common revision triggers

| Error | Revisit |
|---|---|
| Treat load as CPU%, compare mismatched intervals or conflate counters/gauges | SC01/SC03 |
| Treat PID identity or signal delivery as proof of termination | SC02/SC09 |
| Treat low free RAM, high disk busy time, high GPU memory usage as proven bottlenecks | SC03/SC04/SC07/SC08 |
| Treat hardware absent, unsupported PMU, unknown SMART or thermal reading as definitive | SC05/SC06/SC08 |
| Ignore quota, blocked I/O, inode and FD limits | SC04/SC07/SC09 |
| Treat HTTP 200, restart exit or active unit as functional recovery | SC10/SC12 |
| Compare latency only over successes without accounting for failures; claim model speedup from a proxy | SC11/SC12 |
| Assume correlation proves cause; skip rollback, correctness or independent regression test | SC12 and project acceptance |

## 7. Practical and downstream navigation

These are follow-up references, not new labs. Execute only the original admitted instructions. Record all unresolved required live gates and optional hardware competencies separately.

- [Labs/01-collect-cpu-memory-disk-and-network-baseline.md](Labs/01-collect-cpu-memory-disk-and-network-baseline.md)
- [Labs/02-identify-cpu-bound-vs-io-bound-synthetic-workloads.md](Labs/02-identify-cpu-bound-vs-io-bound-synthetic-workloads.md)
- [Labs/03-process-tree-signals-and-graceful-job-cleanup.md](Labs/03-process-tree-signals-and-graceful-job-cleanup.md)
- [Labs/04-investigate-file-descriptor-and-disk-capacity-issues-in-sandbox.md](Labs/04-investigate-file-descriptor-and-disk-capacity-issues-in-sandbox.md)
- [Labs/05-trace-owned-process-and-correlate-log-events.md](Labs/05-trace-owned-process-and-correlate-log-events.md)
- [Labs/06-sample-gpu-utilization-and-memory-or-use-recorded-metrics.md](Labs/06-sample-gpu-utilization-and-memory-or-use-recorded-metrics.md)
- [Labs/07-troubleshoot-failed-service-and-port-conflict.md](Labs/07-troubleshoot-failed-service-and-port-conflict.md)
- [Labs/08-build-incident-timeline-and-validate-remediation.md](Labs/08-build-incident-timeline-and-validate-remediation.md)
- [Labs/README.md](Labs/README.md)
- [Projects/01-linux-system-health-and-resource-monitoring-toolkit.md](Projects/01-linux-system-health-and-resource-monitoring-toolkit.md)
- [Projects/02-ml-training-job-resource-bottleneck-investigation.md](Projects/02-ml-training-job-resource-bottleneck-investigation.md)
- [Projects/03-ai-inference-host-incident-response-and-performance-report.md](Projects/03-ai-inference-host-incident-response-and-performance-report.md)
- [Projects/README.md](Projects/README.md)
- [Projects/project-acceptance-criteria.md](Projects/project-acceptance-criteria.md)

After formative practice, return to [mastery-assessment.md](mastery-assessment.md) and [Projects/project-acceptance-criteria.md](Projects/project-acceptance-criteria.md). Export only reviewed sanitized evidence for Module `06-Integrated-Capstone-and-Linux-Readiness/`. Performance diagnosis skills transfer to backend request handling, data pipelines, DevOps/SRE, ML training and serving, cloud/AI infrastructure and operational cost analysis. This is still foundational Linux work; do not claim production incident authority, real model-level performance, or advanced kernel/GPU engineering.

---

## Appendix A — Guided reference answers (open only after independent attempts)

These are expected reasoning principles, not evidence of your own execution. Alternative accurate explanations are welcome. All derived numbers are CALCULATED from the supplied fictitious inputs. Recompute without looking and verify with a different input. The integrated cases in §4 deliberately have no complete answer key.

### SC01 — Answer key

#### Lesson 01 — Resource model

**Q01-F.** Storage → memory → CPU preprocessing → optional device transfer/accelerator → output memory/storage. Capacity is supply; utilization is occupied share of a defined resource/time; saturation is queued or unmet demand; errors are failures. Label NIC for remote data.

**Q01-M.** 20 and 30 records/s; 1.5× speedup for the same correct work; elapsed time falls by 33.33%.

**Q01-A.** Possible blocked storage (device await/queue and I/O PSI), remote wait (request timing and scoped NIC counters), quota/synchronization (cgroup throttling or stage timings). Low CPU alone proves none.

#### Lesson 02 — Measurement

**Q02-F.** Idle describes background conditions; active includes fixed workload. Gauge is level, counter accumulates, rate is delta divided by actual elapsed time.

**Q02-M.** 2,000,000 B/s; 16 Mbit/s; 3,145,728 B.

**Q02-A.** Median 1.2 vs 1.0 s, ranges 1.1–1.3 and 1.0–1.1 s; estimated 20% increase in elapsed time, not proven solely due to collector. Alternate trial order, match inputs, cache/warm-up, scope and correctness; reject negative delta and check reset/reboot/device identity/wrap before recomputing.

#### Lesson 03 — Load

**Q03-F.** Exponentially smoothed 1/5/15-minute load estimates include runnable and uninterruptible tasks; `w` shows session/activity context, potentially exposing users and commands. Do not capture unrelated sessions.

**Q03-M.** No. Load is not CPU percentage. Inspect run/blocked tasks via `vmstat`, scoped process states, per-core activity, I/O latency and PSI, eligible CPUs and quotas.

**Q03-A.** No. Demand may fall because requests fail, clients leave or tasks remain blocked. Verify correct completions/errors and matched latency/throughput. PSI measures time stalled due to resource contention, not task count.

### SC02 — Answer key

#### Lesson 04 — Processes

**Q04-F.** PID identifies a process in a PID namespace; PPID is parent; threads share process resources. R running/runnable, S interruptible sleep, D uninterruptible sleep, T stopped, Z exited but not reaped.

**Q04-M.** `ps -p "$$" -o pid,ppid,stat,ni,comm`; `pstree -p "$$"` where authorized; verify scope and local versions.

**Q04-A.** No; PIDs are reusable and namespace-dependent. Correlate current owner, parent, start/boot context and logs; do not signal uncertain identity.

#### Lesson 05 — Signals

**Q05-F.** TERM requests termination; INT commonly interrupt; HUP application-specific; STOP suspends and CONT resumes; KILL cannot be caught. TERM permits cleanup but is not guaranteed.

**Q05-M.** Follow Lab 03: capture `$!` immediately, verify exact parent/owner/start and still-live child; scoped `pgrep -P "$$" -x sleep` as preview for a sleep fixture, no broad match. Send `kill -TERM "$p"` only to that verified child, `wait "$p"` and record status; check completion/reaping, stop if identity changed.

**Q05-A.** Broad matching can kill unrelated jobs. Prefer exact owned child identity; do not escalate to privileged or forced kill to fix D state; investigate blocked resource and escalate to owner. Signal acceptance is not termination proof.

#### Lesson 06 — Interactive monitoring

**Q06-F.** ps is a snapshot; top/htop refresh. RES approximates resident memory, VIRT virtual address space, neither alone is unique memory cost.

**Q06-M.** 3.6 CPU-s, 45% of four-CPU capacity assuming full equal access; quota/affinity and display modes change interpretation.

**Q06-A.** With verified PID use bounded `top -b -d 1 -n 3 -p "$p"` (check installed mode), or pidstat interval data; note first-display semantics, timestamps and normalization; no interactive kill/renice. If not admitted use fixture.

#### Lesson 07 — Scheduling

**Q07-F.** Higher numerical nice generally lowers ordinary scheduling weight. It is not an absolute entitlement or deadline.

**Q07-M.** Nice 0 tends to get more CPU under contention with comparable policy/group; with spare CPU both may run; cgroups/affinity matter.

**Q07-A.** Launch one finite owned task with `nice -n 5` as in approved lab; `renice` only after verifying target and permission, increasing numerical value only. Do not rely on reversing a nice increase as ordinary user; stop/reap owned child; use supplied comparison rather than create contention outside admission.

### SC03 — Answer key

#### Lesson 08 — CPU topology

**Q08-F.** Socket/package, physical execution core, OS scheduling context, hardware threads sharing core resources, allowed CPU set respectively.

**Q08-M.** 12 reported logical CPUs. Four processing units reported by nproc for current context, not four dedicated physical cores or guaranteed throughput.

**Q08-A.** Use lscpu for reported topology; nproc for available processing-unit count per version; inspect allowed CPUs and mapped cgroup hierarchy/quota. Virtual topology and installed CPU count do not establish entitlement or speed.

#### Lesson 09 — Procfs

**Q09-F.** Kernel-generated dynamic interfaces for CPU information, memory accounting and process attributes. Scope/version/permissions vary.

**Q09-M.** 200 MiB resident and 1024 MiB virtual. Eight threads does not imply eight busy cores.

**Q09-A.** Shared pages may be counted repeatedly; use authorized proportional accounting if needed, plus cgroup totals and workload evidence. Missing field is unavailable with reason, not zero.

#### Lesson 10 — Memory

**Q10-F.** Free is unused RAM; available estimates usable headroom without swapping; page cache may be reclaimed; RSS is resident mappings; swap used is occupied swap, not current swap traffic.

**Q10-M.** 25% available; no OOM proof. Check limits, memory pressure, swap traffic, progress and OOM evidence.

**Q10-A.** Repeat same work/input and observation scope, control cache and warm-up, track resident/proportional or cgroup memory plus progress and release/reuse behavior; persistent unbounded growth under equivalent workload suggests investigation, not proof.

#### Lesson 11 — vmstat

**Q11-F.** Runnable, blocked, swap-in/out rates, user/system/idle/I/O-wait/steal CPU accounting. First report commonly has averages since boot for activity rates, other fields instantaneous; check version.

**Q11-M.** 30% execution under defined convention; wa accounts idle time with outstanding I/O and is not executing instructions or exact device saturation.

**Q11-A.** `vmstat 1 4` yields initial plus three later reports on common procps; verify local behavior. Possible paging-related I/O vs device contention; correlate memory PSI, available, cgroup, iostat/owned process I/O and progress.

#### Lesson 12 — pidstat

**Q12-F.** Per-task attribution of CPU, memory, faults and I/O, depending on options; minor faults do not require backing storage read, major faults require I/O to resolve.

**Q12-M.** 60%; 2 MiB/s for that counter's scope.

**Q12-A.** `pidstat -u -r -d -p "$p" 1 3` with verified owned PID and installed sysstat. Cache, writeback, merges, other workers and counter scope differ; correlate not equate.

#### Lesson 13 — mpstat

**Q13-F.** Aggregate masks hot cores and imbalance; per-core reveals activity distribution.

**Q13-M.** 30% mean; one busy core may limit serial work although overall capacity remains.

**Q13-A.** `mpstat -P ALL 1 3` if available; scoped pidstat, thread/affinity context, cgroup and progress. Avoid changing affinity or NUMA settings; compare fixed work, permission and scheduling context first.

#### Lesson 14 — sar

**Q14-F.** sar reports saved activity if collection was configured, or samples live; availability and retention vary.

**Q14-M.** No; record historical gap, use available scoped logs or recorded data, do not claim retrospective proof.

**Q14-A.** Use equivalent window/scope and workload, source/version and clock alignment; aggregate or compare like windows, retain relevant sanitized evidence privately, not unrelated logs.

### SC04 — Answer key

#### Lesson 15 — iostat

**Q15-F.** IOPS completions/time; throughput bytes/time; await includes queue and service time for completed requests; average outstanding queue vs busy-time share. Parallel devices can serve multiple requests.

**Q15-M.** 300 IOPS; 2.34375 MiB/s; 3 ms mean.

**Q15-A.** `iostat -xz 1 4` if available; identify first cumulative report and actual intervals. Examine queue/latency, I/O PSI, workload progress, per-process attribution, device/virtual layer and controlled change. High busy time alone insufficient.

#### Lesson 16 — iotop

**Q16-F.** Per-task I/O activity, implementation/version and kernel accounting permissions vary.

**Q16-M.** Other tasks, deferred writeback, cache, different windows/layers and device mapping; not necessarily wrong counters.

**Q16-A.** Use permitted pidstat or own `/proc/PID/io` and device-level iostat, aligned timestamps and limits; no sudo or policy weakening; mark missing tool and analytical alternative.

#### Lesson 18 — Open files

**Q18-F.** Unlink removes a directory entry, open references may keep inode/data alive until last reference closes; links/snapshots/FS semantics can matter.

**Q18-M.** `lsof -a -p "$p" +L1` for verified owned process if authorized; compare `df`/`du` same FS scope and mounts.

**Q18-A.** Preserve evidence, correlate file identity and service, escalate to owner for approved log rotation/reopen or controlled restart with rollback; verify bytes and functional recovery. Never truncate another FD.

#### Lesson 19 — Descriptors

**Q19-F.** FD is per-process handle; open-file description holds shared open state; EMFILE process FD limit, ENFILE system-wide open-file table limit.

**Q19-M.** Two nominal slots, assuming count/limit same scope, but no proof of error; inspect actual errno and changing counts.

**Q19-A.** Use Lab 04 and private fixture, count exact owned descriptors before/open/close; check `ulimit -Sn` for relevant shell and `/proc/PID/limits` for owned process, track lifecycle; close only own descriptors, no exhaustion or dereferencing unrelated paths.

### SC05 — Answer key

#### Lesson 17 — Inventory

**Q17-F.** lsblk, lspci, lsusb; guests may expose virtual devices or selected passthrough only.

**Q17-M.** No; report visibility scope and unknown underlying hardware.

**Q17-A.** Use `lsblk -o NAME,TYPE,SIZE`, `lspci -nn`, `lsusb` only when admitted, private and selected; correlate mount and namespace, vendor query if available; omit serials, UUIDs, hostnames and unrelated devices from public artifacts.

#### Lesson 26 — Kernel logs

**Q26-F.** dmesg reads kernel buffer; journal may retain kernel/unit logs depending on setup. Time basis, boot identity, retention, permissions and privacy matter.

**Q26-M.** Temporal mismatch does not establish present cause; match boot/time, device and workload context.

**Q26-A.** Use only admitted scoped `journalctl -k -b -p warning -n 20 --no-pager` in authorized VM or provided fixture, sanitize; do not weaken dmesg restrictions. Record blocked scope and alternate evidence, escalate suspected hardware faults.

#### Lesson 27 — Temperature

**Q27-F.** Temperature is a sensor observation; limits vary by model/component; throttling reduces performance to protect device or enforce policy.

**Q27-M.** Unknown sensor identity and device limit mean do not start/continue load without admitted known limits. Read-only evidence/escalation.

**Q27-A.** Check authorized sensor identity, vendor limit/context, clock/throttle indicators and aligned fixed-work progress, quota and power evidence; stop on warning; never disable protections.

#### Lesson 28 — Drive health

**Q28-F.** Device-specific health/error counters, not certainty of future failure.

**Q28-M.** Unsupported ≠ healthy or failed; rising media errors warrant review and correlation with device logs/backup risk; no unconditional diagnosis.

**Q28-A.** Only approved device read-only `smartctl -H -A` or `nvme smart-log` with reviewed exact device and existing authorization; do not run placeholders; preserve evidence, verify backups and contact owner. Self-test/write/firmware outside scope.

### SC06 — Answer key

#### Lesson 20 — Tracing

**Q20-F.** Boundary between user code and kernel, arguments, result/error; not full application logic or CPU profiling.

**Q20-M.** Missing path or component, possibly expected probe; correlate application error, working directory and later success/failure.

**Q20-A.** Admitted Lab 05: newly launched owned `strace -e trace=openat,close -o trace.txt -- cat ./absent-fixture.txt` in fresh private workspace with bounded watchdog; inspect only synthetic paths; record child exit and trace limitation. No attaching to unrelated process or bypassing ptrace policy.

#### Lesson 21 — Timing

**Q21-F.** Elapsed wall time, user CPU time, kernel CPU time; multiple threads/children can accumulate concurrently.

**Q21-M.** 2.2 vs 1.8 s; ranges 2.0–2.4 and 1.7–1.9; 1.222×; 18.18% reduction.

**Q21-A.** 2.6 CPU-s per second (2.6 CPU equivalents), depending on timed accounting scope; no entitlement/core-normalization or per-core distribution information. Use Bash `time -p` or reviewed external timing, same conditions.

#### Lesson 22 — Counters

**Q22-F.** Hardware counters record event counts for selected scope; IPC instructions/cycles, not time or universal quality.

**Q22-M.** 1.5 instructions/cycle. Unsupported is missing with reason, not zero.

**Q22-A.** Compare fixed correct work and elapsed/progress, event definitions, scaling/multiplexing, architecture, privilege and scope. Authorized `perf stat -e cycles,instructions --` with known finite owned command only; no permission bypass.

#### Lesson 23 — NUMA

**Q23-F.** Nodes group CPUs/memory with access costs; remote access may have higher latency; affinity limits placement.

**Q23-M.** Possible remote memory cost; guest physical mapping, actual allocation and access pattern unknown.

**Q23-A.** Read authorized reported topology, map task/allowed CPU/memory context, compare workload timing and evidence. No pinning or allocation policy changes here; defer advanced placement.

### SC07 — Answer key

#### Lesson 24 — Cgroups

**Q24-F.** Resource-accounting/control hierarchies differ by version; limits constrain tasks independent of host total.

**Q24-M.** 0.75 CPU equivalent nominal quota per period under applicable policy; four high events occurred, no new oom_kill indicated by that counter in same scope/window.

**Q24-A.** Read `/proc/self/cgroup` or owned PID membership and `findmnt -t cgroup2` (v1 mapping differs); actual mount root/namespace and ancestor constraints matter; check cpu.stat, memory.current/max/events, progress/logs; no writes.

#### Lesson 25 — PSI

**Q25-F.** some: at least one relevant task stalled; full: all non-idle tasks stalled for applicable resource/scope; CPU full at system level is not meaningful (reported zero for compatibility on relevant kernels). Averages are time windows, total cumulative μs.

**Q25-M.** 7% custom interval stall share, neither avg10 nor device utilization.

**Q25-A.** Container/cgroup pressure can differ from aggregate; inspect mapped cgroup, memory limits/events and progress. Access/unsupported/missing file is a gap, not zero; no controller or PSI trigger writes.

### SC08 — Answer key

#### Lesson 29 — GPU inventory

**Q29-F.** Compute activity describes vendor-defined sampled activity, capacity/occupancy describes used memory, memory activity concerns access, thermal/power readings distinct.

**Q29-M.** 25% memory occupancy; not bandwidth or memory activity.

**Q29-A.** `nvidia-smi -L` and selected supported `--query-gpu` fields after local help, authorized device only; activity windows vary, unsupported/MIG fields may be absent. Correlate work completion and stage time; do not infer FLOPS.

#### Lesson 30 — GPU sampling

**Q30-F.** Attribution and time-varying device context, subject to visibility/accounting/device mode; not exact kernel timeline.

**Q30-M.** 25% sample mean only; may miss bursts and sample windows differ from polling interval.

**Q30-A.** Check vendor help, bounded three observations no more than 8 s total for optional loop, authorized GPU/PID only; keep process identifiers private, record vendor and sample window, unavailable = blocked/optional analytical fixture.

#### Lesson 31 — GPU topology

**Q31-F.** Interconnects transport data; topology shows connectivity/path relationships and possible CPU/NUMA locality.

**Q31-M.** No; need transfer timing/bytes and matched workload, actual communication and concurrency; topology is not measured bandwidth.

**Q31-A.** Read supported authorized topology, correlate stage timestamps, transfer volume and progress; no clock, affinity, fabric or peer changes. Virtual/container topology may be partial.

#### Lesson 32 — AMD tools

**Q32-F.** Different driver/tool interfaces, metrics, options, hardware and sampling semantics.

**Q32-M.** 37.5% occupancy; vendor activity may not measure the same window or operation, compare definitions before any cross-vendor analysis.

**Q32-A.** Inspect `command -v`, approved version/help (`amd-smi list` or supported legacy query), select read-only fields; document N/A and use synthetic evidence; no arbitrary installer or hardware change.

#### Lesson 33 — Compatibility

**Q33-F.** Device enumeration, kernel interface, build toolkit, libraries used at runtime and application compatibility are separate layers.

**Q33-M.** Neither. Driver compatibility label not installed compiler or runtime; prebuilt applications may not need nvcc. Confirm exact app and driver/runtime support separately.

**Q33-A.** Check container allocation/device visibility, approved runtime and libraries, driver compatibility, permissions/namespace and owner configuration. Do not chmod device nodes or change runtime privileges; escalate if not admitted.

### SC09 — Answer key

#### Lesson 34 — Bottleneck classification

**Q34-F.** Progress limited by a resource/path or contention; high use need not limit progress; memory bandwidth vs capacity pressure distinct.

**Q34-M.** CPU limitation plausible, but quota, algorithmic complexity, synchronization and task mix need checks; input changed, so not matched.

**Q34-A.** Compare same input/output, stage durations, CPU/limit counters, I/O queue/PSI, scoped network bytes/request timings; change one approved synthetic variable; note no real workload benchmark claim.

#### Lesson 35 — Memory incidents

**Q35-F.** OOM is memory shortage/kill context; thrashing repeated paging harms progress; allocation failure can occur without kill; leak retained unwanted allocations; cache may be bounded/reclaimable.

**Q35-M.** One extra OOM-kill count in measured hierarchy/window; 137 may reflect SIGKILL, not proof that this job was victim. Correlate victim/time via authorized logs and job identity.

**Q35-A.** Inspect available/RSS/cgroup limits/events, swap traffic, PSI, progress and storage evidence. Reduce owned synthetic workload only when approved or restore known-good config; verify same correctness/progress, escalate real incidents.

#### Lesson 36 — Capacity incidents

**Q36-F.** Bytes track capacity, inodes track file metadata slots, quotas constrain user/group/project, open references may retain blocks.

**Q36-M.** Yes, inode exhaustion can cause ENOSPC despite 20% byte availability; check exact FS and quotas.

**Q36-A.** Use `df -Pk .`, `df -Pi .`, scoped `du -sk .`, mount and quota context, owned open-file evidence, snapshots/permissions; preserve logs, escalate before changes, never fill filesystem or delete unrelated data.

#### Lesson 37 — Blocked I/O

**Q37-F.** Runnable plus uninterruptible tasks contribute to load, blocked work does not execute CPU instructions.

**Q37-M.** I/O-related waits plausible; scope/device mapping, paging, remote wait, and workload timing not yet established.

**Q37-A.** Correlate mount/device path, authorized device stats, memory swap/pressure, network timing, owned process state and logs. Don't assume wa maps to specific disk. Escalate blocked I/O; no arbitrary signals or unmounts.

#### Lesson 38 — Process failures

**Q38-F.** Stuck is a symptom (may be R/S/D); zombie already exited awaiting reaping; orphan parent exited, may be reparented to subreaper/PID1.

**Q38-M.** Zombie cannot execute or respond; parent/subreaper needs to reap. Investigate owned parent lifecycle, don't kill unrelated parent.

**Q38-A.** Verify identities and owner scope, wait/reap owned child where possible, inspect D wait and escalate; cannot guarantee signal/timeout completion; confirm final status and resource release, not merely sent signal.

### SC10 — Answer key

#### Lesson 39 — Execution errors

**Q39-F.** Missing path/component, access denied, unsupported/invalid executable format; actual shell diagnostic depends on context.

**Q39-M.** Shebang interpreter or dynamic loader path may be missing; inspect exact error/path and encoding.

**Q39-A.** Check path components/search permissions, ownership, interpreter, format/architecture and mount noexec if relevant. Only approved minimal fixture correction, preserve original; no blanket permissions or escalation.

#### Lesson 40 — Network failures

**Q40-F.** Resolution, TCP connection rejection, elapsed deadline, HTTP response status, local bind address/port contention respectively.

**Q40-M.** 503 reached HTTP response (service unavailable); refusal indicates TCP connection failed, possible missing listener or rejection. Neither establishes root cause.

**Q40-A.** Use admitted loopback address/owner-assigned port, `ip -s link show lo`, scoped `ss` listener check, curl connect/total deadlines, capture exit and HTTP code, validate single JSON contract and exact result with jq; no broad scans or killing unknown listener.

#### Lesson 41 — Services

**Q41-F.** Unit manager state and process exit information are not application readiness or correctness.

**Q41-M.** Inspect exact authorized unit/process and socket, timestamps/own logs, health body and transport, verify port ownership.

**Q41-A.** Use `systemctl show`/status and scoped `journalctl -u` for admitted unit only, preserve config/log, approved minimal change with rollback and same-work functional/performance test; systemd absent = live gate pending or mock analytical path, not production restart.

### SC11 — Answer key

#### Lesson 42 — Training

**Q42-F.** Data input, CPU preprocessing, optional H2D, compute, result/checkpoint; starvation, synchronization, quota, small work, transfer or sampling artifacts.

**Q42-M.** 300→240 ms; 3.333→4.167 steps/s; 1.25×; 20% elapsed reduction under serial assumption. Overlap changes total.

**Q42-A.** Align stage timings, progress, CPU/limits, I/O and supported GPU evidence; fixed work/output, three matched trials and one controlled change. Sleep represents waiting, not measured model training; no claim of real GPU cause.

#### Lesson 43 — Inference

**Q43-F.** Elapsed per request, successful completions/time, failed attempts/all attempts, simultaneous in-flight, time from defined request start to first token, tokens per defined window (input/output scope explicit).

**Q43-M.** 1 success/s; 20%; median (100+140)/2=120 ms; ceil(.95×4)=4 →280 ms. Timeout excluded only from success latency, retained as failed attempt; tiny sample not production p95.

**Q43-A.** Retain failures, same input and contract, verify output and throughput; compare latency populations, including failure time separately, resource/cost per correct completion; fewer successes may bias median. No production SLO or token claim from mock.

### SC12 — Answer key

#### Lesson 44 — Benchmarking

**Q44-F.** fio controlled storage workloads; stress-ng synthetic stressors; regular-file target, request size, concurrency, cache path and bounded supervision must be defined.

**Q44-M.** 256 IOPS; 1 MiB/s; page cache may satisfy reads, not physical media throughput.

**Q44-A.** Check exact executable/version (Fiona name conflict possible), approved tiny regular file and read-only mode, no raw devices, owner limits and snapshot, one bounded stressor only if admitted, stop on warnings, repeat and compare correctness. Stress workload not app behavior; no actual benchmark required.

#### Lesson 45 — Incident triage

**Q45-F.** Symptom observed impact; trigger event precedes failure; contributing factor increases risk; hypothesis testable explanation; verified finding supported by scoped evidence/discriminating test.

**Q45-M.** Record UTC/time source, change identity, request IDs, health/errors/progress, resource context; misconfiguration vs concurrent resource constraint/other dependency; temporal association not proof.

**Q45-A.** Restore only approved synthetic config with matched input and check health/error/progress, compare resource evidence; if restoration doesn't resolve, config-only explanation weak; if no quota/pressure correlation under matched work, resource explanation weaker. Unknown if evidence incomplete, no fabricated cause.

#### Lesson 46 — Recovery

**Q46-F.** Mitigation reduces impact; rollback restores prior known-good state; functional recovery satisfies actual contract; performance recovery meets matched evidence; postmortem documents cause/uncertainty and prevention.

**Q46-M.** Not recovered; process exit and HTTP transport/status do not prove application contract.

**Q46-A.** Save original config/digest and logs; owner approves narrow change; stop/rollback conditions and exact owned cleanup; same input verify response/body, success/errors, timing and resources, negative tests; action owner and validation date, residual risks and blameless reasoning.

## Appendix B — Blank personal practice tracker

| Question IDs | First attempt | Evidence class | Gap and correction | Fresh attempt / reviewer | Status |
|---|---|---|---|---|---|

| Q01-F/M/A | — | — | — | — | Not assessed |
| Q02-F/M/A | — | — | — | — | Not assessed |
| Q03-F/M/A | — | — | — | — | Not assessed |
| Q04-F/M/A | — | — | — | — | Not assessed |
| Q05-F/M/A | — | — | — | — | Not assessed |
| Q06-F/M/A | — | — | — | — | Not assessed |
| Q07-F/M/A | — | — | — | — | Not assessed |
| Q08-F/M/A | — | — | — | — | Not assessed |
| Q09-F/M/A | — | — | — | — | Not assessed |
| Q10-F/M/A | — | — | — | — | Not assessed |
| Q11-F/M/A | — | — | — | — | Not assessed |
| Q12-F/M/A | — | — | — | — | Not assessed |
| Q13-F/M/A | — | — | — | — | Not assessed |
| Q14-F/M/A | — | — | — | — | Not assessed |
| Q15-F/M/A | — | — | — | — | Not assessed |
| Q16-F/M/A | — | — | — | — | Not assessed |
| Q18-F/M/A | — | — | — | — | Not assessed |
| Q19-F/M/A | — | — | — | — | Not assessed |
| Q17-F/M/A | — | — | — | — | Not assessed |
| Q26-F/M/A | — | — | — | — | Not assessed |
| Q27-F/M/A | — | — | — | — | Not assessed |
| Q28-F/M/A | — | — | — | — | Not assessed |
| Q20-F/M/A | — | — | — | — | Not assessed |
| Q21-F/M/A | — | — | — | — | Not assessed |
| Q22-F/M/A | — | — | — | — | Not assessed |
| Q23-F/M/A | — | — | — | — | Not assessed |
| Q24-F/M/A | — | — | — | — | Not assessed |
| Q25-F/M/A | — | — | — | — | Not assessed |
| Q29-F/M/A | — | — | — | — | Not assessed |
| Q30-F/M/A | — | — | — | — | Not assessed |
| Q31-F/M/A | — | — | — | — | Not assessed |
| Q32-F/M/A | — | — | — | — | Not assessed |
| Q33-F/M/A | — | — | — | — | Not assessed |
| Q34-F/M/A | — | — | — | — | Not assessed |
| Q35-F/M/A | — | — | — | — | Not assessed |
| Q36-F/M/A | — | — | — | — | Not assessed |
| Q37-F/M/A | — | — | — | — | Not assessed |
| Q38-F/M/A | — | — | — | — | Not assessed |
| Q39-F/M/A | — | — | — | — | Not assessed |
| Q40-F/M/A | — | — | — | — | Not assessed |
| Q41-F/M/A | — | — | — | — | Not assessed |
| Q42-F/M/A | — | — | — | — | Not assessed |
| Q43-F/M/A | — | — | — | — | Not assessed |
| Q44-F/M/A | — | — | — | — | Not assessed |
| Q45-F/M/A | — | — | — | — | Not assessed |
| Q46-F/M/A | — | — | — | — | Not assessed |
| I01 | — | — | — | — | Not assessed |
| I02 | — | — | — | — | Not assessed |
| I03 | — | — | — | — | Not assessed |
| I04 | — | — | — | — | Not assessed |

No learner status or gate completion is implied by the existence of this tracker.
