# Linux Performance Monitoring and Troubleshooting — Command Recall and Troubleshooting Drills

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `05-Linux-Performance-Monitoring-and-Troubleshooting/`  
**Scheduled file:** 63/66 · Module root  
**Version:** 1.0 — reviewed learning-material candidate; freeze withheld. No learner result assigned.

## 1. Purpose and study method

The objective is not to memorize all options. Given a symptom, choose the smallest safe diagnostic action, predict meaningful evidence, interpret its units and scope, distinguish competing explanations, and verify an outcome. Reuse [module orientation](README.md), [command reference](command-cheat-sheet.md), [lab admission](Labs/README.md), [project guide](Projects/README.md) and [project acceptance](Projects/project-acceptance-criteria.md). Study the linked lesson before attempting its drill. These exercises consolidate the 46 lessons; they do not replace the eight labs, three projects or [mastery assessment](mastery-assessment.md).

**Progression:** closed-book recall (about five minutes per drill, an estimate) → explain the expected output and choose a command → use a hint if necessary → consult installed help/manual → solve the fixture → perform an admitted practical task → check your reasoning against the separately located key → attempt an independent unseen variation. Work in original SC order, interleave the associated labs as directed by the module README, then attempt the integrated challenges. Do not treat lesson numbering as study order. Keep a private record in [learning notes](learning-notes.md) and use [practice questions](practice-questions.md) for later conceptual revision. Those three module-root files are scheduled destinations; use the current roadmap until generated.

For every drill, write the symptom, resource scope (host/guest/cgroup/process/device/request), selected command or fixture, expected field and units, sampling window, risk/authorization, alternate hypothesis, result and independent verification. A five-minute recall attempt does not impose a time limit on safe investigation. Never guess a dangerous flag to meet a timer.

## 2. Admission and safety contract

Use a dedicated ordinary-user Linux shell, preferably an authorized disposable Ubuntu LTS VM with recovery console. No root, no paid API, no GPU purchase, no production host. Review Stage 00 G3/G4 admission; if authorization, identity, memory headroom or recovery is uncertain, use only the supplied synthetic evidence. WSL/containers may hide hardware, change scope or block systemd, PSI, perf and device access. Do not relax security controls. Verify installed versions/option syntax in local manuals. Use a fresh private workspace under an approved local lab directory (`umask 077`); check `id -u`, `pwd -P`, `df -Pk .`, `df -Pi .`, `free -b` and relevant effective resource limits. Follow the stricter owner or project cap.

| Tier | Allowed scope and examples | Stop rule |
|---|---|---|
| A | Read-only selected inventory and metrics | Stop on scope/permission mismatch; no unrelated process details. |
| B | Bounded owned child, private file, loopback mock | Check ownership, limits, identity and cleanup. No broad signal patterns. |
| C | Already-authorized trace, perf, journal, GPU or device observations | Unsupported/denied = PENDING; never elevate or bypass. |
| D | Explicitly approved disposable-VM benchmark or test-unit mutation | Snapshot/console, budget, change approval, rollback; planning/fixtures suffice for drills. |

Default ceilings: one collector group at a time; 1-second sampling with at most three interval observations (four displayed rows when first is cumulative); at most three short trials. One synthetic worker/thread; nominal ≤3 s and watchdog ≤5 s where applicable; GPU polling ≤8 s; active fixture data ≤8 MiB plus ≤8 MiB private evidence, >64 MiB free and sufficient inodes; ≤5 sequential loopback requests/run. Verify actual headroom, never presume a numerical cap guarantees safety. No induced OOM, swap thrashing, disk/inode/FD exhaustion, uncontrolled load, raw devices, external requests, cgroup/sysctl writes, arbitrary signals, production service changes, firmware/power/clock modifications or unapproved tracing. Stop on unexpected pressure, thermal warning, lost responsiveness, unknown identity or data disclosure; watchdog cannot guarantee termination of uninterruptible I/O. Do not recursively delete unknown paths. Use only named owned artifacts and wait/reap children; retain evidence privately.

`p`, `cg`, `dev`, `unit`, `port` and `history` below are symbolic until independently established in an admitted environment. Never paste an unresolved example or use someone else's PID/device/port. Most exercises are analysis only: no commands need execution to solve their fictional scenario.

## 3. Evidence and self-assessment record

All numeric scenarios/logs below are **SIMULATED** unless explicitly called illustrative or calculated. No actual hardware or historical recording is supplied. Running a sleep proxy is OBSERVED execution of a synthetic workload, not real model computation. Use DOCUMENTED for manual semantics, ILLUSTRATIVE for explanatory examples, CALCULATED for derived values, ESTIMATED for planning, RECORDED only with known provenance, HYPOTHESIS for untested explanations, VERIFIED FINDING only after a discriminating independent check, PENDING/BLOCKED when live work is unavailable. Missing is not zero. Record UTC and actual elapsed window (monotonic clock where available) separately; use local command exit status, stdout/stderr, scope and version. Keep raw records private; sanitize identifiers, logs, arguments and secrets before submission.

Copy this worksheet into your private learning log for each attempt:

```text
Drill ID / date / reviewer:
Prerequisites and admission / tier / owner scope:
Symptom and workload context / expected result:
First unaided command choice and reason:
Expected fields, metric units, denominator, sample window:
Alternative hypothesis and discriminating test:
Risk, limits, stop rule, cleanup:
Command and version OR fixture ID / evidence label:
UTC start/end, actual interval, status, private evidence ID:
Calculation and interpretation / missing fields:
Independent verification / outcome / remaining uncertainty:
Hint level (0/1/2) / mistake / correction / fresh replay:
PASS | FAIL | PENDING/BLOCKED | CONCEPTUAL-ONLY | N/A (justified optional only):
```

**Verification convention:** the key in Appendix A gives reference reasoning for guided drills only. Compare your written choice against it and exact installed manual, independently recompute calculations, then explain why the chosen test distinguishes your hypotheses. H1 is a conceptual hint; H2 is the associated cheat-sheet section/manual after an initial attempt. If you need the key to solve a drill, mark it guided, not independent. Do not read Appendix A before attempting the drills. For practical tasks and independent variants, the expected competency and observable acceptance checks are given, not a full solution. The mentor should retain a fresh variant and expected oracle separately.

## 4. Guided recall and interpretation drills

### SC01 — recall block

#### D01 — Resource path and baseline

**Lessons:** [01](SC01-Performance-Fundamentals-and-System-Baselines/01-resource-model-cpu-memory-storage-network-and-accelerators.md), [02](SC01-Performance-Fundamentals-and-System-Baselines/02-measurement-baselines-units-sampling-and-observer-overhead.md). **Mode:** fixture/closed-book, no live load.

A file-to-compute-to-result pipeline reads a dataset, preprocesses it on CPU, transfers it to an accelerator and writes output. Draw the resource/queue path; choose utilization, saturation and error signals for each resource. Plan an idle and fixed-work baseline with three repetitions and an independent correctness oracle.

**Competency and verification:** submit the worksheet with a defensible command/field choice, explicit scope and units, one competing explanation and a safe verification plan. Recalculate numerical outputs where present; compare to Appendix A only after attempting.

<details>
<summary>Hint 1 — open after unaided attempt</summary>

Distinguish demand, capacity and application progress.

</details>

#### D02 — Rates, units and resets

**Lessons:** [02](SC01-Performance-Fundamentals-and-System-Baselines/02-measurement-baselines-units-sampling-and-observer-overhead.md). **Mode:** fixture/closed-book, no live load.

Two aligned snapshots show RX bytes 1,000,000 and 13,500,000, elapsed 2.0 s; CPU execution ticks increase 750, total accounted ticks increase 1000. Compute decimal Mbit/s and execution share. What if second RX is 900,000?

**Competency and verification:** submit the worksheet with a defensible command/field choice, explicit scope and units, one competing explanation and a safe verification plan. Recalculate numerical outputs where present; compare to Appendix A only after attempting.

<details>
<summary>Hint 1 — open after unaided attempt</summary>

Use deltas, not absolute counters.

</details>

#### D03 — High load, low CPU

**Lessons:** [03](SC01-Performance-Fundamentals-and-System-Baselines/03-uptime-w-load-average-and-linux-pressure.md). **Mode:** fixture/closed-book, no live load.

Four entitled CPUs; load 8.0/5.0/2.0; CPU busy 12%; vmstat later interval r=1 b=5. Select two corroborating measurements; explain why load is not 800% utilization. What does w add, and what must remain private?

**Competency and verification:** submit the worksheet with a defensible command/field choice, explicit scope and units, one competing explanation and a safe verification plan. Recalculate numerical outputs where present; compare to Appendix A only after attempting.

<details>
<summary>Hint 1 — open after unaided attempt</summary>

Think runnable plus uninterruptible tasks.

</details>

### SC02 — recall block

#### D04 — Process snapshots versus intervals

**Lessons:** [04](SC02-Process-Inspection-Signals-and-Scheduling/04-ps-process-tree-pstree-and-process-states.md), [06](SC02-Process-Inspection-Signals-and-Scheduling/06-top-htop-and-per-process-resource-observation.md). **Mode:** fixture/closed-book, no live load.

Your owned worker has ps lifetime CPU 20%, while top later reports 95%. Draw PID/PPID relationships, name the fields to inspect, and choose tools for instantaneous process identity versus CPU interval evidence. Explain S, D, R, T, Z.

**Competency and verification:** submit the worksheet with a defensible command/field choice, explicit scope and units, one competing explanation and a safe verification plan. Recalculate numerical outputs where present; compare to Appendix A only after attempting.

<details>
<summary>Hint 1 — open after unaided attempt</summary>

Lifetime and interval denominators differ.

</details>

#### D05 — Owned process lifecycle

**Lessons:** [05](SC02-Process-Inspection-Signals-and-Scheduling/05-pgrep-pkill-kill-signals-and-graceful-termination.md), [38](SC09-Resource-Bottlenecks-and-Process-Failure-Diagnosis/38-stuck-processes-zombies-orphans-and-signal-diagnosis.md). **Mode:** fixture/closed-book, no live load.

A child sleep started in your private shell is still waiting. State the command selection, preview/identity check, appropriate graceful signal, wait and cleanup. A second snapshot shows a changed start identity; decide what changes. Explain why a zombie cannot be killed into disappearing.

**Competency and verification:** submit the worksheet with a defensible command/field choice, explicit scope and units, one competing explanation and a safe verification plan. Recalculate numerical outputs where present; compare to Appendix A only after attempting.

<details>
<summary>Hint 1 — open after unaided attempt</summary>

Treat PID as a temporary identifier.

</details>

#### D06 — Topology and priority

**Lessons:** [07](SC02-Process-Inspection-Signals-and-Scheduling/07-nice-renice-and-cpu-scheduling-priority.md), [08](SC03-CPU-Memory-and-System-Activity-Monitoring/08-lscpu-nproc-and-cpu-topology.md). **Mode:** fixture/closed-book, no live load.

A VM reports 8 logical CPUs, 4 cores and 2 threads/core; allowed CPU set contains 2 CPUs; quota is 100000/100000 µs. Compute quota equivalent, explain why nproc --all is insufficient, and choose a safe priority experiment.

**Competency and verification:** submit the worksheet with a defensible command/field choice, explicit scope and units, one competing explanation and a safe verification plan. Recalculate numerical outputs where present; compare to Appendix A only after attempting.

<details>
<summary>Hint 1 — open after unaided attempt</summary>

Capacity, affinity and nice are distinct.

</details>

### SC03 — recall block

#### D07 — Memory accounting

**Lessons:** [09](SC03-CPU-Memory-and-System-Activity-Monitoring/09-proc-cpuinfo-meminfo-and-process-status.md), [10](SC03-CPU-Memory-and-System-Activity-Monitoring/10-free-available-memory-page-cache-and-swap.md). **Mode:** fixture/closed-book, no live load.

Fictional /proc/meminfo: MemTotal 8192000 kB, MemFree 200000 kB, MemAvailable 3072000 kB. An owned process has VmSize 4096000 kB and VmRSS 512000 kB. Compute available fraction and RSS MiB; explain cache and what else to inspect.

**Competency and verification:** submit the worksheet with a defensible command/field choice, explicit scope and units, one competing explanation and a safe verification plan. Recalculate numerical outputs where present; compare to Appendix A only after attempting.

<details>
<summary>Hint 1 — open after unaided attempt</summary>

Linux meminfo kB values use KiB; available is an estimate.

</details>

#### D08 — Interval CPU, paging and imbalance

**Lessons:** [11](SC03-CPU-Memory-and-System-Activity-Monitoring/11-vmstat-memory-paging-run-queue-and-io-wait.md), [12](SC03-CPU-Memory-and-System-Activity-Monitoring/12-pidstat-per-process-cpu-memory-and-io.md), [13](SC03-CPU-Memory-and-System-Activity-Monitoring/13-mpstat-per-core-utilization-and-cpu-imbalance.md). **Mode:** fixture/closed-book, no live load.

vmstat first row shows idle 90%, later rows show r=1 b=0 and idle 75%; four entitled CPUs, one core near 100%. Owned worker consumed 1.5 CPU-s in 2 s. Compute per-process one-core %; choose per-core and per-process tools, explain first row and si/so.

**Competency and verification:** submit the worksheet with a defensible command/field choice, explicit scope and units, one competing explanation and a safe verification plan. Recalculate numerical outputs where present; compare to Appendix A only after attempting.

<details>
<summary>Hint 1 — open after unaided attempt</summary>

Averages can hide one saturated core.

</details>

#### D09 — Historical observations

**Lessons:** [14](SC03-CPU-Memory-and-System-Activity-Monitoring/14-sar-system-activity-and-historical-metrics.md). **Mode:** fixture/closed-book, no live load.

A historical sar report has 10:00 CPU 30%, 10:01 MISSING, 10:02 CPU 80%. Is a full-period mean 55% justified? Decide how to inspect available activity history without enabling a daemon.

**Competency and verification:** submit the worksheet with a defensible command/field choice, explicit scope and units, one competing explanation and a safe verification plan. Recalculate numerical outputs where present; compare to Appendix A only after attempting.

<details>
<summary>Hint 1 — open after unaided attempt</summary>

Missing interval is not zero or measured data.

</details>

### SC04 — recall block

#### D10 — Storage rates versus attribution

**Lessons:** [15](SC04-Storage-IO-Open-Files-and-File-Descriptors/15-iostat-device-latency-utilization-and-throughput.md), [16](SC04-Storage-IO-Open-Files-and-File-Descriptors/16-iotop-and-per-process-disk-io.md). **Mode:** fixture/closed-book, no live load.

Over 2 s a fictional device completes 1000 reads of 4096 bytes; mean await 4 ms. Calculate IOPS, MiB/s and approximate outstanding requests in a stable matching window. Which tool measures device activity versus owned process I/O?

**Competency and verification:** submit the worksheet with a defensible command/field choice, explicit scope and units, one competing explanation and a safe verification plan. Recalculate numerical outputs where present; compare to Appendix A only after attempting.

<details>
<summary>Hint 1 — open after unaided attempt</summary>

Little's law needs compatible boundaries.

</details>

#### D11 — Capacity, inodes and descriptors

**Lessons:** [18](SC04-Storage-IO-Open-Files-and-File-Descriptors/18-lsof-open-files-deleted-files-and-descriptors.md), [19](SC04-Storage-IO-Open-Files-and-File-Descriptors/19-proc-pid-fd-and-file-descriptor-exhaustion.md), [36](SC09-Resource-Bottlenecks-and-Process-Failure-Diagnosis/36-disk-full-inode-full-and-deleted-open-file-incidents.md). **Mode:** fixture/closed-book, no live load.

df shows 98% blocks used but du of a small authorized workspace is much lower; another filesystem has 10% blocks used but 100% inodes. A worker reports EMFILE with 63 FDs and soft limit 64. Select diagnostics and distinguish three failures.

**Competency and verification:** submit the worksheet with a defensible command/field choice, explicit scope and units, one competing explanation and a safe verification plan. Recalculate numerical outputs where present; compare to Appendix A only after attempting.

<details>
<summary>Hint 1 — open after unaided attempt</summary>

Use matching filesystem scope and avoid touching open data.

</details>

### SC05 — recall block

#### D12 — Hardware inventory

**Lessons:** [17](SC05-Hardware-Inventory-Kernel-Errors-and-Device-Health/17-lsblk-lspci-lsusb-and-hardware-inventory.md). **Mode:** fixture/closed-book, no live load.

A guest exposes a virtual disk, virtual NIC and no USB controller. Identify commands and minimal fields to record; distinguish physical host inventory from guest observations.

**Competency and verification:** submit the worksheet with a defensible command/field choice, explicit scope and units, one competing explanation and a safe verification plan. Recalculate numerical outputs where present; compare to Appendix A only after attempting.

<details>
<summary>Hint 1 — open after unaided attempt</summary>

Visibility is not physical existence.

</details>

#### D13 — Hardware incident and escalation

**Lessons:** [26](SC05-Hardware-Inventory-Kernel-Errors-and-Device-Health/26-dmesg-journalctl-kernel-and-hardware-errors.md), [27](SC05-Hardware-Inventory-Kernel-Errors-and-Device-Health/27-sensors-temperature-and-thermal-throttling-awareness.md), [28](SC05-Hardware-Inventory-Kernel-Errors-and-Device-Health/28-smartctl-nvme-smart-log-and-drive-health-awareness.md). **Mode:** fixture/closed-book, no live load.

Fictional checkpoint stalls with kernel I/O timeout, SMART media-error count 0→4, temperature 75°C without model-specific limits. Select approved logs and read-only health queries; decide whether throttling and failed disk are proven.

**Competency and verification:** submit the worksheet with a defensible command/field choice, explicit scope and units, one competing explanation and a safe verification plan. Recalculate numerical outputs where present; compare to Appendix A only after attempting.

<details>
<summary>Hint 1 — open after unaided attempt</summary>

Correlated signals are not definitive repair instructions.

</details>

### SC06 — recall block

#### D14 — Trace an execution failure

**Lessons:** [20](SC06-System-Call-Tracing-Profiling-and-NUMA/20-strace-system-call-tracing-on-owned-processes.md), [39](SC10-Application-Network-and-Service-Troubleshooting/39-permission-denied-path-not-found-and-executable-errors.md). **Mode:** fixture/closed-book, no live load.

SIMULATED: openat(AT_FDCWD,"./absent-fixture.txt",O_RDONLY) = -1 ENOENT. Distinguish missing path, EACCES and ENOEXEC. Propose minimal owned-command trace and exact follow-up.

**Competency and verification:** submit the worksheet with a defensible command/field choice, explicit scope and units, one competing explanation and a safe verification plan. Recalculate numerical outputs where present; compare to Appendix A only after attempting.

<details>
<summary>Hint 1 — open after unaided attempt</summary>

Check parent path/interpreter before changing permission.

</details>

#### D15 — Timing, IPC and NUMA

**Lessons:** [21](SC06-System-Call-Tracing-Profiling-and-NUMA/21-time-real-user-system-and-repeatable-measurements.md), [22](SC06-System-Call-Tracing-Profiling-and-NUMA/22-perf-stat-and-hardware-counter-awareness.md), [23](SC06-System-Call-Tracing-Profiling-and-NUMA/23-numactl-lstopo-and-numa-locality-awareness.md). **Mode:** fixture/closed-book, no live load.

Elapsed 2.0 s, user 3.0 s, system 0.5 s for hypothetical multithreaded task; 2,000,000 instructions, 1,000,000 cycles. Compute CPU seconds and IPC; explain whether NUMA or faster wall time is established. Select safe commands.

**Competency and verification:** submit the worksheet with a defensible command/field choice, explicit scope and units, one competing explanation and a safe verification plan. Recalculate numerical outputs where present; compare to Appendix A only after attempting.

<details>
<summary>Hint 1 — open after unaided attempt</summary>

CPU time can exceed elapsed on multiple cores.

</details>

### SC07 — recall block

#### D16 — Quota, OOM and pressure

**Lessons:** [24](SC07-Resource-Limits-and-Pressure-Monitoring/24-cgroup-resource-limits-cpu-memory-and-oom-events.md), [25](SC07-Resource-Limits-and-Pressure-Monitoring/25-proc-pressure-cpu-memory-io-and-pressure-stall-information.md). **Mode:** fixture/closed-book, no live load.

Same cgroup v2, 10 s interval: cpu.max 50000 100000; nr_periods 100→120; nr_throttled 10→20; memory.current 384→448 MiB, memory.max 512 MiB; oom_kill 0→0; memory PSI some total 1000000→1300000 µs, full 100000→120000 µs. Calculate quota, counted throttle fraction, arithmetic headroom and stall percentages. What if oom_kill increases by 1?

**Competency and verification:** submit the worksheet with a defensible command/field choice, explicit scope and units, one competing explanation and a safe verification plan. Recalculate numerical outputs where present; compare to Appendix A only after attempting.

<details>
<summary>Hint 1 — open after unaided attempt</summary>

Use counted periods, not wall time.

</details>

### SC08 — recall block

#### D17 — Accelerator samples and processes

**Lessons:** [29](SC08-GPU-Monitoring-and-Accelerator-Compatibility/29-nvidia-smi-gpu-inventory-utilization-memory-and-temperature.md), [30](SC08-GPU-Monitoring-and-Accelerator-Compatibility/30-nvidia-smi-processes-query-gpu-and-sampling.md). **Mode:** fixture/closed-book, no live load.

Fictional NVIDIA-style GPU samples 10%, 90%, 20%; used 4096/8192 MiB, memory activity 5%, 30%, N/A. Compute occupancy and available-sample activity means. A listed GPU PID does not appear in your namespace; what next?

**Competency and verification:** submit the worksheet with a defensible command/field choice, explicit scope and units, one competing explanation and a safe verification plan. Recalculate numerical outputs where present; compare to Appendix A only after attempting.

<details>
<summary>Hint 1 — open after unaided attempt</summary>

Memory occupancy differs from memory activity.

</details>

#### D18 — GPU topology and compatibility

**Lessons:** [31](SC08-GPU-Monitoring-and-Accelerator-Compatibility/31-nvidia-smi-topology-and-gpu-interconnect-awareness.md), [32](SC08-GPU-Monitoring-and-Accelerator-Compatibility/32-rocm-smi-amd-smi-and-vendor-specific-gpu-tool-awareness.md), [33](SC08-GPU-Monitoring-and-Accelerator-Compatibility/33-gpu-driver-runtime-compatibility-and-device-visibility.md). **Mode:** fixture/closed-book, no live load.

nvidia-smi reports a driver-supported CUDA version but application cannot load a runtime. AMD system reports busy 40%. A topology view shows PCIe links. Explain what evidence is missing and choose safe checks.

**Competency and verification:** submit the worksheet with a defensible command/field choice, explicit scope and units, one competing explanation and a safe verification plan. Recalculate numerical outputs where present; compare to Appendix A only after attempting.

<details>
<summary>Hint 1 — open after unaided attempt</summary>

Driver support is not installed toolkit or application compatibility.

</details>

### SC09 — recall block

#### D19 — Competing resource bottlenecks

**Lessons:** [34](SC09-Resource-Bottlenecks-and-Process-Failure-Diagnosis/34-cpu-bound-memory-bound-io-bound-and-network-bound-workloads.md). **Mode:** fixture/closed-book, no live load.

Same fictional 4-CPU VM baseline progress 100/s; A: one core 100%, others mostly idle, progress 45/s; B: blocked tasks 5, await 25 ms, progress 30/s; C: available RAM 150 MiB and sustained swap traffic, progress 20/s. Network variant has 50 Mbit/s with unknown link capacity. Classify leads and choose discriminating tests.

**Competency and verification:** submit the worksheet with a defensible command/field choice, explicit scope and units, one competing explanation and a safe verification plan. Recalculate numerical outputs where present; compare to Appendix A only after attempting.

<details>
<summary>Hint 1 — open after unaided attempt</summary>

Correlate workload progress and resource queues.

</details>

#### D20 — Leak, pressure and swap thrashing

**Lessons:** [35](SC09-Resource-Bottlenecks-and-Process-Failure-Diagnosis/35-out-of-memory-swap-thrashing-and-memory-leak-symptoms.md). **Mode:** fixture/closed-book, no live load.

Three equal-work windows show RSS 200→400→600 MiB, cache grows, throughput drops, swap in/out elevated and memory PSI rises. Is leak proven? Give two alternative causes and a repeatable test without pressure injection.

**Competency and verification:** submit the worksheet with a defensible command/field choice, explicit scope and units, one competing explanation and a safe verification plan. Recalculate numerical outputs where present; compare to Appendix A only after attempting.

<details>
<summary>Hint 1 — open after unaided attempt</summary>

Separate growth from retained unreachable objects.

</details>

#### D21 — Blocked, stuck and zombie tasks

**Lessons:** [37](SC09-Resource-Bottlenecks-and-Process-Failure-Diagnosis/37-high-load-low-cpu-and-blocked-io-diagnosis.md), [38](SC09-Resource-Bottlenecks-and-Process-Failure-Diagnosis/38-stuck-processes-zombies-orphans-and-signal-diagnosis.md). **Mode:** fixture/closed-book, no live load.

A high-load host has low CPU, D-state child and Z-state sibling. A TERM attempt returns success but D remains. Plan safe investigation and escalation without restarting real services.

**Competency and verification:** submit the worksheet with a defensible command/field choice, explicit scope and units, one competing explanation and a safe verification plan. Recalculate numerical outputs where present; compare to Appendix A only after attempting.

<details>
<summary>Hint 1 — open after unaided attempt</summary>

Signal delivery is not recovery.

</details>

### SC10 — recall block

#### D22 — Permission versus executable failure

**Lessons:** [39](SC10-Application-Network-and-Service-Troubleshooting/39-permission-denied-path-not-found-and-executable-errors.md). **Mode:** fixture/closed-book, no live load.

Three synthetic errors: file present but parent directory inaccessible; script interpreter absent; binary wrong architecture. Choose minimal checks and explain why adding execute bit indiscriminately is wrong.

**Competency and verification:** submit the worksheet with a defensible command/field choice, explicit scope and units, one competing explanation and a safe verification plan. Recalculate numerical outputs where present; compare to Appendix A only after attempting.

<details>
<summary>Hint 1 — open after unaided attempt</summary>

Inspect each path and file format.

</details>

#### D23 — Network failure layers

**Lessons:** [40](SC10-Application-Network-and-Service-Troubleshooting/40-port-conflicts-dns-failures-and-connection-timeouts.md). **Mode:** fixture/closed-book, no live load.

Three fictional requests: DNS resolution fails, TCP connection refused, HTTP 200 with status=degraded. Select evidence for each and state why curl exit 0 is insufficient.

**Competency and verification:** submit the worksheet with a defensible command/field choice, explicit scope and units, one competing explanation and a safe verification plan. Recalculate numerical outputs where present; compare to Appendix A only after attempting.

<details>
<summary>Hint 1 — open after unaided attempt</summary>

Resolver, transport, protocol and app are distinct.

</details>

#### D24 — Service and log correlation

**Lessons:** [41](SC10-Application-Network-and-Service-Troubleshooting/41-systemd-failed-service-and-log-correlated-troubleshooting.md). **Mode:** fixture/closed-book, no live load.

SIMULATED unit: 10:00:05 config path changed; 10:00:06 exit 1 missing fixture; 10:00:07 client refusal. Alternative: owned listener already occupies port. Choose evidence to distinguish cases.

**Competency and verification:** submit the worksheet with a defensible command/field choice, explicit scope and units, one competing explanation and a safe verification plan. Recalculate numerical outputs where present; compare to Appendix A only after attempting.

<details>
<summary>Hint 1 — open after unaided attempt</summary>

Status is not readiness.

</details>

### SC11 — recall block

#### D25 — Training slowdown

**Lessons:** [42](SC11-ML-Training-and-AI-Inference-Performance/42-training-job-slowdown-gpu-starvation-and-data-loading-bottlenecks.md). **Mode:** fixture/closed-book, no live load.

Fixed five records; serial loader proxy 200→50 ms, compute proxy 100 ms unchanged. Calculate expected steps/s and speedup, state what an actual GPU-starvation investigation needs.

**Competency and verification:** submit the worksheet with a defensible command/field choice, explicit scope and units, one competing explanation and a safe verification plan. Recalculate numerical outputs where present; compare to Appendix A only after attempting.

<details>
<summary>Hint 1 — open after unaided attempt</summary>

The waits model time, not real compute.

</details>

#### D26 — Inference metrics and integrity

**Lessons:** [43](SC11-ML-Training-and-AI-Inference-Performance/43-inference-latency-throughput-and-resource-saturation-basics.md). **Mode:** fixture/closed-book, no live load.

Six completed attempts in a defined 5 s window: five successes at 100,110,130,300,500 ms; one failed at 800 ms. Compute success throughput, error fraction, median and nearest-rank p95 of success only. No token counts/start times supplied. What cannot be inferred?

**Competency and verification:** submit the worksheet with a defensible command/field choice, explicit scope and units, one competing explanation and a safe verification plan. Recalculate numerical outputs where present; compare to Appendix A only after attempting.

<details>
<summary>Hint 1 — open after unaided attempt</summary>

Keep failed requests in error denominator, not successful latency distribution.

</details>

### SC12 — recall block

#### D27 — Benchmark planning and interpretation

**Lessons:** [44](SC12-Controlled-Benchmarking-Incident-Response-and-Recovery/44-controlled-benchmarking-with-fio-and-stress-ng-awareness.md). **Mode:** fixture/closed-book, no live load.

A peer runs fio on an unknown /dev path and claims 500 MB/s; another reports read-fixture throughput 500 MiB/s after cache warmup. Decide what to reject and design a safe comparison, without running a benchmark.

**Competency and verification:** submit the worksheet with a defensible command/field choice, explicit scope and units, one competing explanation and a safe verification plan. Recalculate numerical outputs where present; compare to Appendix A only after attempting.

<details>
<summary>Hint 1 — open after unaided attempt</summary>

Identify executable, file, scope and admission.

</details>

#### D28 — Incident timeline and verified recovery

**Lessons:** [45](SC12-Controlled-Benchmarking-Incident-Response-and-Recovery/45-incident-triage-hypothesis-evidence-and-root-cause-analysis.md), [46](SC12-Controlled-Benchmarking-Incident-Response-and-Recovery/46-safe-remediation-rollback-verification-and-postmortems.md). **Mode:** fixture/closed-book, no live load.

Fictional baseline 5/5 good health, change at T1, 5/5 HTTP 200 degraded at T2, config restored T3, 5/5 good T4. Build a timeline, distinguish symptom/trigger/cause, name two hypotheses and choose a discriminating test; write rollback and regression checks.

**Competency and verification:** submit the worksheet with a defensible command/field choice, explicit scope and units, one competing explanation and a safe verification plan. Recalculate numerical outputs where present; compare to Appendix A only after attempting.

<details>
<summary>Hint 1 — open after unaided attempt</summary>

A green status code is not the service contract.

</details>

## 5. Negative tests — independent error recognition

For each case, identify the invalid assumption, expected status, data to preserve, safe next test and what may be reported. Do not reproduce a dangerous failure. The listed acceptance condition is an observable requirement, not an implementation recipe. These are fresh fixture variants; write your own explanation, and have a mentor review it.

| ID | SIMULATED input / situation | Required observable behavior |
|---|---|---|
| N01 | Parser reports 4096 KiB as 4096 bytes; two NIC timestamps differ by 2.4 s although planned interval is 2 s. | Flag units/denominator error; corrected result derived from explicit conversion and actual elapsed time. |
| N02 | `command -v iostat` fails; script emits disk throughput 0. | Mark tool missing and metric unavailable; do not imply measured inactivity; required report is partial. |
| N03 | One GPU sample lacks memory activity field, another counter resets. | Reject or explicitly mark unavailable/reset; no silent imputation or negative rate. |
| N04 | PSI or perf returns permission denied. | Record exact restriction and pending live check; do not use sudo, change policy or retry indefinitely. |
| N05 | PID of the child now has a different start identity/owner. | No signal sent; stop, record identity mismatch and obtain fresh authorized fixture. |
| N06 | No GPU exposed in WSL/guest; vendor utility missing. | Complete labeled GPU fixture; no claim of actual device absence on host or observed GPU mastery. |
| N07 | JSONL includes malformed line, duplicate ID and missing latency; another valid row is HTTP 503. | Distinguish malformed/duplicate/schema failure from valid failed request; reject or quarantine explicitly; preserve valid prior report on required failure. |
| N08 | curl exits 0, HTTP 200, JSON `status=degraded`; a second result is invalid JSON. | Both fail health contract; record transport/HTTP/parse/app outcome separately; no success count. |

Additional negative check N09: a supposedly installed `fio` identifies itself as Fiona. Do not run any benchmark; report executable mismatch and consult the approved package matrix. N10: post-remediation latency falls but output digest changes. Reject the performance claim and preserve the last valid evidence; investigate correctness before accepting improvement.

## 6. Bounded practical transfer tasks

Complete only in admitted environment using the corresponding lab/project's detailed procedure. They are practice, not substitutes for the original acceptance criteria. If a required tool is blocked, perform the analytical alternative and leave the live gate pending. Do not run all tasks as a batch. Use the safety ceilings in §2. The exercise IDs below are new worksheet labels, not curriculum file entries.

| ID / association | Task | Competency and acceptance evidence |
|---|---|---|
| P01 · Lab 01 / Project 01 | Collect an idle baseline and a bounded active baseline for an owned tiny workload. Choose CPU, memory, capacity/inodes, loopback rate; optional I/O/PSI only if admitted. | Timestamped inventory, actual window/units, three interval observations at most, exact status and missing-field handling, fixed input and output check. Repeat up to 3 trials; compare median/range; estimate collector overhead using matching with/without observations. |
| P02 · Lab 03 | Launch one finite sleep child in a dedicated shell; inspect its identity/state, choose safe termination or allow natural completion, reap and verify. | Show $! captured, exact parent/owner/start identity, no unrelated process, TERM only if confirmed and still valid, wait status and no remaining owned child. If identity uncertain, no signal; wait for natural termination. |
| P03 · Labs 02/04 | Compare time of a tiny approved file digest and a 0.2 s wait; record capacity/inodes and own descriptor snapshot. | Three short trials max per workload, digest oracle, real/user/sys, no disk or FD exhaustion. Explain why reading cached data is not a storage benchmark and waiting is not physical I/O. |
| P04 · Lab 05 | Observe missing-path behavior of an owned absent fixture; choose bounded trace only when preauthorized. | Exact command status, errno (observed if trace supported; otherwise fixture), private trace redaction, compare path inspection; no policy changes. |
| P05 · Lab 06 | Collect up to three approved vendor observations if available or analyze D17/D18 and original GPU fixture. | Device/driver/tool scope, sample timestamps, activity vs occupancy, unavailable fields explicit; no GPU allocation/driver changes. |
| P06 · Lab 07 / Project 03 | Reuse approved private mock; make bounded health and functional requests, compare a single synthetic degraded contract to known-good restoration. | No more than 5 sequential requests per run; compare request IDs, exit/HTTP/body, private logs, own socket, original config preserved, no new errors and listener cleanup. Do not create real port conflict or disrupt network. |
| P07 · Labs 01/02/05/06 / Project 02 | Reuse fixed five-record training proxy and stage timing; plan one change with same semantic result. | Three matched repeats per configuration under project cap, stage times and output oracle, median/range, alternative hypotheses and rollback; no actual ML/GPU claims. |
| P08 · Lab 08 / Project 03 | Build incident timeline from approved mock or simulated case, compare evidence and recovery. | Evidence IDs and UTC, impact window, at least two hypotheses, approved minimal restoration and independent functional/performance/regression verification, cleanup ledger and postmortem. |

For P02, a safe starting pattern in a dedicated already-admitted non-root Bash shell is to start `sleep 2 &`, capture `p=$!` immediately, inspect `ps -p "$p" -o pid,ppid,uid,lstart,stat,comm`, and `wait "$p"` (natural completion). Capture each exit status immediately. This example does not signal anything; use Lab 03's approved exact-child TERM procedure for the independent signal demonstration, never signal a PID from copied output. If `ps` races with natural completion, record that result and wait; no retry storm. For P04 the trace alternative is optional, not required to produce an actual permission denial. Preserve last valid output on any failed test. Confirm the end of all owned work before leaving the private shell.

## 7. Independent integrated challenges — no worked solutions supplied

Use only these fictional records unless a mentor supplies a separately admitted task. Do not open the guided answer key during assessment. Mentor should change at least one condition or withhold a fresh case until the attempt; do not treat an exercise already practiced as unseen. For each challenge provide a bounded evidence collection plan, two competing hypotheses, one discriminating test, calculation(s), safety/rollback plan, expected oracle, and explicit limits. The mentor must verify against independently generated expectations, not just the learner's report.

### I01 — Container throughput regression

**SIMULATED:** host visible 16 logical CPUs; allowed set 4; cpu.max `75000 100000`; counted periods 80→110 and throttled 5→23 over 15 s. Host busy 20%, service progress 60→28 records/s under same fixed input count; per-process memory stable. One optional metric is missing. You may inspect the mapped authorized cgroup and owned process only. Determine which scope matters, how to compute resource entitlement and change in throttled periods, and how to discriminate serial execution from quota contention. Plan a test that changes no controller. Do not assume causation from host utilization.

**Pass evidence:** reproducible arithmetic and scope, at least two alternatives, valid status for missing metric, safe test and same-work correctness oracle. No host-wide change.

### I02 — Checkpoint delay and device uncertainty

**SIMULATED:** same work, baseline 120 records/s and revised 40/s; disk completed 600 operations in 3 s, 1,228,800 bytes; mean await 30 ms; one owned process shows D. Filesystem has 12% free blocks and ample inodes. A kernel warning and vendor health field are both timestamped but provenance is incomplete. Explain how to calculate device rates, classify waiting vs capacity, select the least intrusive corroborating evidence, and decide when to escalate. An alternative case has missing permission for journal access.

**Pass evidence:** rates with units, no universal threshold or unsupported hardware diagnosis, bounded read-only investigation, privacy protection and clear stop/escalation. No real disk stress or repair.

### I03 — Degraded inference after configuration change

**SIMULATED:** baseline window 4 s, 4 successful completions at 80,100,120,140 ms. Incident window 4 s: IDs A,B,C,D; A and B succeed at 160 and 240 ms; C returns 200/degraded and D returns 503. After restoration, window 4 s: four successful responses at 90,110,130,150 ms; output schema is valid but expected result identity has not yet been checked. A duplicate row with ID D is supplied separately as a malformed-evidence challenge. Calculate per-phase success throughput/error rate and successful latency statistics with named percentile method; determine what is verified and what remains pending. Explain exact request/log correlation and an independent functional oracle. Construct a blameless report with corrective/preventive action owner and review date.

**Pass evidence:** distinguish valid error from duplicate evidence, correct population/window, no recovery signoff before semantic verification, safe rollback/cleanup, independently checked contract. No production performance claims.

### I04 — Training transfer and accelerator compatibility

**SIMULATED:** stage times load 120 ms, transfer 40 ms, compute 80 ms in a serial reference; proposed change load 60 ms, transfer 40 ms, compute 80 ms; GPU activity 20%, VRAM used 6144/8192 MiB, device memory activity unsupported. Another tool reports an AMD busy metric without a defined window. The output hash differs after the proposed change. Calculate ideal serial rates and speedup, then decide whether the performance result can be accepted. Plan how to distinguish loader, transfer, compute and synchronization with no physical GPU requirement.

**Pass evidence:** correct model arithmetic, occupancy vs activity, no invalid cross-vendor equivalence, correctness veto, safe same-work next experiment, no actual GPU claim.

## 8. Review, mastery and handoff

Use the following proposed formative rubric; it is not a new original pass score and does not replace G0–G13 or the project acceptance contract. For each attempt mark the six dimensions independently: (1) command selection and scope, (2) field/unit/window arithmetic, (3) interpretation and alternate hypothesis, (4) safety/authorization/privacy, (5) independent verification, (6) reproducibility and communication. Mark PASS only where the expected evidence is correct and independently checked; otherwise FAIL, PENDING/BLOCKED or CONCEPTUAL-ONLY. N/A requires an explicitly optional criterion and reason. Do not average away any safety/privacy/evidence or correctness failure. An independent pass requires a fresh case without the key or AI assistance during initial response, a correct explanation and approved replay where live competence is mandatory. Optional GPU hardware is not a purchase requirement; fixture competence is conceptual, optional physical competence remains unclaimed. Live required checks cannot be waived by a fixture or high score.

Remediation: log mistake → revisit exact lesson and local manual → correct unit/command/scope or hypothesis → predict fresh output → repeat within caps → independently re-review. After safety violation, stop, contain any exposure, preserve appropriate restricted evidence and seek fresh admission before any execution. Record unresolved blockers and next owner/action. Do not modify approved curriculum or previously accepted project artifacts. Record results in learning notes; use `mastery-assessment.md` for final module evaluation when available. Only pass accepted artifacts and explicitly scoped competency evidence to Module 06; file generation is not learner completion.

## Appendix A — Guided reasoning key (open only after attempts)

These are reference solutions for the guided D-series, not answers to the independent N/P/I exercises. Check exact local command options and installed behavior before using them. No fixture is an observation of your host.

### D01 — Resource path and baseline

CPU execution/queue/errors, memory availability/PSI/OOM, storage throughput/await/errors, NIC byte rates/drops and GPU activity/VRAM/device errors are leads, not diagnoses. Use scoped inventory, matching input hash, duration, concurrency, cadence and output check; report median/range and monitor overhead. Verify each proposed metric has a unit and scope.

### D02 — Rates, units and resets

50 Mbit/s, 75% under the stated execution-time definition. Reject decreasing counter; investigate reset/scope/identity change. Do not divide by nominal interval if actual elapsed differs. Guest CPU time must not be double counted; do not call iowait execution.

### D03 — High load, low CPU

uptime or /proc/loadavg, vmstat 1 4 (later intervals), authorized I/O/PSI and owned process state. High load suggests waiting/queueing, not proof of disk cause. w adds session context; do not disclose usernames or command lines. Compare matching CPU entitlement and time windows.

### D04 — Process snapshots versus intervals

ps -p "$p" -o pid,ppid,stat,ni,pcpu,rss,vsz,comm; pstree -p "$$" for own shell; top -b -d 1 -n 3 -p "$p" or optional htop filtered to owned PID, pidstat for interval. R runnable/running, S interruptible wait, D uninterruptible wait, T stopped, Z exited awaiting reap. No signal implied by state alone.

### D05 — Owned process lifecycle

Use $! immediately; verify parent, owner and start identity, then exact-PID TERM and wait only while identity is valid. pgrep exact parent/UID/name can preview; pkill matches all eligible targets and is not the default. STOP/CONT pause/resume, KILL denies cleanup; no arbitrary escalation. Identity changed: stop. Z requires parent reap; D may remain blocked. See practical P02.

### D06 — Topology and priority

lscpu, nproc, nproc --all, authorized /proc status and mapped cgroup. 1 CPU equivalent quota, 2 eligible CPUs, ancestor limits may be stricter. nice -n 5 sleep 0.2 is bounded; renice only increase numeric nice of owned child if allowed, no promised reversal. Ordinary scheduling weight is not reservation.

### D07 — Memory accounting

37.5%; RSS 500 MiB. VmSize is not physical consumption; cache can be reclaimable and RSS includes shared pages. free -b, selected /proc/meminfo and /proc/$p/status, then vmstat and mapped cgroup/PSI. Do not add RSS across processes as unique memory.

### D08 — Interval CPU, paging and imbalance

75% of one CPU, 18.75% of four full equally available CPUs. vmstat 1 4, mpstat -P ALL 1 3, pidstat -u -r -d -p "$p" 1 3 where supported. First vmstat activity report is since boot; later reports interval. si/so swap traffic rates (verify units). Correlate progress; one busy core suggests serial path, not proven.

### D09 — Historical observations

55% is mean of two available equal-weight samples only, not whole period. sar -u -f "$history" only for authorized supplied existing file; version/date/time zone and collection cadence matter. Missing collector/history is BLOCKED. Never enable collection just for this drill.

### D10 — Storage rates versus attribution

500 IOPS, 1.953125 MiB/s, approx 2 outstanding. iostat -xz 1 3 (first since boot unless suppressed); pidstat -d or authorized iotop PID-filter if supported. await includes queue/service; device utilization does not establish saturation, especially parallel devices; per-process accounting differs from physical writes.

### D11 — Capacity, inodes and descriptors

df -Pk ., df -Pi ., du -sk . (tiny authorized tree), owned lsof -a -p "$p" +L1, /proc/$p/fd and /proc/$p/limits. Deleted-open, reserved blocks, quota, snapshots, hidden paths and scope may explain disparity. Inodes exhausted independently of blocks. EMFILE indicates the process descriptor limit was encountered; 63/64 is a near-limit snapshot, not proof of the descriptor count at failure. ENFILE indicates system-wide file-table exhaustion; no forced exhaustion, truncation or arbitrary kill.

### D12 — Hardware inventory

lsblk -o NAME,TYPE,SIZE, lspci -nn, lsusb, lscpu when supported and admitted; avoid serial/UUID/host identifiers. Record guest scope, tool version and absent/unsupported states, not 'hardware absent' on host.

### D13 — Hardware incident and escalation

Authorized bounded journalctl -k -b -p warning -n 20 --no-pager or restricted dmesg; sensors, smartctl -H -A "$dev" or nvme smart-log "$dev" only approved device with existing access. Escalate and verify backup; 75°C not universally unsafe or proof of throttling. No self-tests, firmware changes, raw writes or security bypass.

### D14 — Trace an execution failure

stat, namei -l, file and read-only interpreter inspection on owned fixture. Authorized strace -e trace=openat,close -o trace.txt -- cat ./absent-fixture.txt in fresh private workspace; confirm file absent first, bounded watchdog and stderr/status. ENOENT missing component/interpreter possible, EACCES permissions/traversal/policy, ENOEXEC format; no chmod 777 or ptrace bypass.

### D15 — Timing, IPC and NUMA

3.5 CPU-s, IPC=2, not wall-speed proof. Bash time -p, authorized perf stat -e cycles,instructions -- sha256sum small-fixture.txt, numactl --hardware or lstopo --of console if supported. Event scaling/multiplexing and architecture matter; topology only, no NUMA tuning or affinity changes. Verify repeatability and output hash.

### D16 — Quota, OOM and pressure

0.5 CPU; 50% counted periods throttled (not 50% wall time); 64 MiB accounting difference not guaranteed allocation; some 3%, full 0.2%. New OOM kill event needs time/PID/scope/log corroboration; no event in initial sample. Map /proc/self/cgroup and findmnt -t cgroup2 to actual namespace/hierarchy; no writes. PSI is stall time, not utilization.

### D17 — Accelerator samples and processes

GPU mean 40%, occupancy 50%, memory activity mean 17.5% (2 samples only); do not substitute zero. nvidia-smi -L, supported --query-gpu fields and --query-compute-apps only scoped authorized GPU; no unrelated PID disclosure. Check namespace/driver limitations, no kill. Three bounded polls ≤8 s; no physical GPU required.

### D18 — GPU topology and compatibility

nvidia-smi topo -m, driver and runtime/toolkit/app versions, authorized device visibility and permissions; compare official compatibility matrix. AMD amd-smi list or supported rocm-smi queries; exact field and sampling semantics before comparison. PCIe/NVLink labels do not measure transfer speed. No driver installation or changes in drill.

### D19 — Competing resource bottlenecks

A serial CPU, B I/O wait, C memory pressure hypotheses; validate same scope and owned process, alternative quota/lock/network issues. Network rate alone proves no saturation; need link capacity, errors, latency and app progress. Accelerator stall needs stage evidence. Use fixtures, not induced exhaustion.

### D20 — Leak, pressure and swap thrashing

Leak hypothesis only; legitimate cache, increased input/working set or allocator retention alternatives. Track same workload, lifetime and idle/repeated cycles, RSS/PSS if authorized, available memory, vmstat, cgroup memory.events and PSI, compare progress. Swap used alone not thrashing; avoid swap forcing or dropping caches.

### D21 — Blocked, stuck and zombie tasks

Check exact owner/start identity, process tree, I/O counters and wait context (authorized only); D may not respond until wait resolves, Z requires parent reap. Do not repeatedly signal, kill parent blindly or bypass kernel controls. Stop experiment, escalate if unresolved; record pending cleanup.

### D22 — Permission versus executable failure

namei -l, stat, file, safe shebang inspection and authorized read-only ACL/MAC checks; compare interpreter availability and architecture. No broad chmod/chown or system changes; repair only known owned fixture with prior state/rollback if admitted.

### D23 — Network failure layers

getent hosts localhost (no external DNS in drill), authorized ip/ss for loopback, bounded curl --noproxy '*' --connect-timeout 1 --max-time 2, separate body/status/exit, jq -e app predicate. Refusal suggests no listener/rejection; timeout not automatically DNS. No outside endpoint/load; verify port identity before changes.

### D24 — Service and log correlation

systemctl show "$unit" -p ActiveState -p SubState -p Result -p ExecMainStatus and journalctl -u "$unit" -b -n 30 --no-pager only approved lab unit; ss for exact owned listener and path inspection. Use timestamps/request IDs. No arbitrary service restart; recover via approved fixture only; prove contract separately.

### D25 — Training slowdown

300→150 ms per step, 3.33→6.67 steps/s, 2× ideal serial speedup. Actual overlapped stages may differ. Verify output IDs/count/hash, wall/CPU times, 3 matched repeats, scoped CPU/I/O/quota/accelerator activity and transfer/synchronization alternatives. Do not claim model or GPU speedup from sleep proxy.

### D26 — Inference metrics and integrity

1 success/s; 1/6=16.67%; median 130 ms; p95 500 ms (rank ceil(.95×5)=5). Cannot infer TTFT, token throughput, concurrency or model compute. Small sample tail is descriptive; distinguish malformed records from valid failures. Zero successes means latency N/A.

### D27 — Benchmark planning and interpretation

Reject raw-device or unknown target; type -a fio and version, confirm Flexible I/O Tester (not Fiona); only approved disposable VM with snapshot, owned regular file, read-only bounded plan, headroom, watchdog, cleanup. Record block size, engine, queue depth, cache mode, duration, bytes and units. 500 MiB/s=524.288 MB/s; not comparable without matching conditions. stress-ng awareness only, no load necessary.

### D28 — Incident timeline and verified recovery

Impact = five mock failures within stated scope; test config and response body against original expected contract, total transport failure is contradicted by successful HTTP exchange, but network latency or partial failures remain possible. Preserve logs/config, authorize minimal restoration, compare matched health plus functional responses, errors, latency, checksums, no new lab errors and owned cleanup. Report unknowns, owner/actions and blameless postmortem; no production SLO claim.

## Appendix B — Coverage and lab navigation

All original lesson paths are linked in §4. Use the exact lab documents for full procedures.

- [01-collect-cpu-memory-disk-and-network-baseline.md](Labs/01-collect-cpu-memory-disk-and-network-baseline.md)
- [02-identify-cpu-bound-vs-io-bound-synthetic-workloads.md](Labs/02-identify-cpu-bound-vs-io-bound-synthetic-workloads.md)
- [03-process-tree-signals-and-graceful-job-cleanup.md](Labs/03-process-tree-signals-and-graceful-job-cleanup.md)
- [04-investigate-file-descriptor-and-disk-capacity-issues-in-sandbox.md](Labs/04-investigate-file-descriptor-and-disk-capacity-issues-in-sandbox.md)
- [05-trace-owned-process-and-correlate-log-events.md](Labs/05-trace-owned-process-and-correlate-log-events.md)
- [06-sample-gpu-utilization-and-memory-or-use-recorded-metrics.md](Labs/06-sample-gpu-utilization-and-memory-or-use-recorded-metrics.md)
- [07-troubleshoot-failed-service-and-port-conflict.md](Labs/07-troubleshoot-failed-service-and-port-conflict.md)
- [08-build-incident-timeline-and-validate-remediation.md](Labs/08-build-incident-timeline-and-validate-remediation.md)
- [01-linux-system-health-and-resource-monitoring-toolkit.md](Projects/01-linux-system-health-and-resource-monitoring-toolkit.md)
- [02-ml-training-job-resource-bottleneck-investigation.md](Projects/02-ml-training-job-resource-bottleneck-investigation.md)
- [03-ai-inference-host-incident-response-and-performance-report.md](Projects/03-ai-inference-host-incident-response-and-performance-report.md)

Record your first unaided attempts, correction history and independent replay before proceeding to the next mastery activity.
