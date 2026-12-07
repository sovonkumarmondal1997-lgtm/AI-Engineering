# Linux Performance Monitoring and Troubleshooting — Module README

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `05-Linux-Performance-Monitoring-and-Troubleshooting/`  
**Directory:** Module root  
**Scheduled file:** 61/66  
**Version:** 1.0 — reviewed candidate; unconditional freeze withheld.

## 1. Purpose, learning outcomes and boundaries

This is the central navigation and learning guide for the last specialist module of Linux Fundamentals. A command collection is not a performance engineering method. The goal is to explain what is slow or failing, identify the resource and scope involved, test competing explanations, and demonstrate recovery without harming the system. Read this guide before SC01 and return to it at each checkpoint. The schedule for authoring files is different from your learning order: the README is authored as file 61 but read first.

By the end you should independently be able to:

- Map application demand to CPU, memory, storage, network and accelerators; distinguish capacity, utilization, saturation, contention, errors and pressure.
- Collect comparable timestamped baselines and select metrics, units, windows and tools with known limitations.
- Inspect owned processes and interpret CPU scheduling, memory accounting, paging, I/O, descriptors, kernel logs, hardware and GPU visibility.
- Explain effective cgroup resource limits, pressure and how VM/container scope differs from host capacity.
- Investigate slow training and inference proxies using stage/request progress and competing resource hypotheses, not utilization alone.
- Plan bounded experiments, preserve evidence, select safe remediation and rollback, and independently verify functional and performance recovery.
- Produce a reproducible toolkit, investigation report and incident runbook suitable for the integrated Linux capstone.

The advanced depth is foundational Linux performance and incident diagnosis. This module does not confer production incident authority or teach kernel development, eBPF, advanced PMU tuning, NUMA placement, distributed training/serving, CUDA/ROCm programming, inference-engine optimization, enterprise observability platforms or Kubernetes. Those are downstream disciplines. A simulated workload executed on Linux is real execution of a simulation, not evidence of model performance.

## 2. Original project tree and inventory

The original displayed order is authoritative; do not renumber lessons when their filenames are not ascending. The counts below describe curriculum entries, not verified instructional bodies or completed learning.

| Component | Count |
|---|---:|
| Technical subcategories | 12 |
| Technical lesson files | 46 |
| Guided and independent labs | 8 |
| Lab navigation file | 1 |
| Practical project files | 3 |
| Project supporting files | 2 |
| Module-root supporting/assessment files | 6 |
| **Total Markdown files** | **66** |

```text
05-Linux-Performance-Monitoring-and-Troubleshooting/
├── SC01-Performance-Fundamentals-and-System-Baselines/
│   ├── 01-resource-model-cpu-memory-storage-network-and-accelerators.md
│   ├── 02-measurement-baselines-units-sampling-and-observer-overhead.md
│   └── 03-uptime-w-load-average-and-linux-pressure.md
├── SC02-Process-Inspection-Signals-and-Scheduling/
│   ├── 04-ps-process-tree-pstree-and-process-states.md
│   ├── 05-pgrep-pkill-kill-signals-and-graceful-termination.md
│   ├── 06-top-htop-and-per-process-resource-observation.md
│   └── 07-nice-renice-and-cpu-scheduling-priority.md
├── SC03-CPU-Memory-and-System-Activity-Monitoring/
│   ├── 08-lscpu-nproc-and-cpu-topology.md
│   ├── 09-proc-cpuinfo-meminfo-and-process-status.md
│   ├── 10-free-available-memory-page-cache-and-swap.md
│   ├── 11-vmstat-memory-paging-run-queue-and-io-wait.md
│   ├── 12-pidstat-per-process-cpu-memory-and-io.md
│   ├── 13-mpstat-per-core-utilization-and-cpu-imbalance.md
│   └── 14-sar-system-activity-and-historical-metrics.md
├── SC04-Storage-IO-Open-Files-and-File-Descriptors/
│   ├── 15-iostat-device-latency-utilization-and-throughput.md
│   ├── 16-iotop-and-per-process-disk-io.md
│   ├── 18-lsof-open-files-deleted-files-and-descriptors.md
│   └── 19-proc-pid-fd-and-file-descriptor-exhaustion.md
├── SC05-Hardware-Inventory-Kernel-Errors-and-Device-Health/
│   ├── 17-lsblk-lspci-lsusb-and-hardware-inventory.md
│   ├── 26-dmesg-journalctl-kernel-and-hardware-errors.md
│   ├── 27-sensors-temperature-and-thermal-throttling-awareness.md
│   └── 28-smartctl-nvme-smart-log-and-drive-health-awareness.md
├── SC06-System-Call-Tracing-Profiling-and-NUMA/
│   ├── 20-strace-system-call-tracing-on-owned-processes.md
│   ├── 21-time-real-user-system-and-repeatable-measurements.md
│   ├── 22-perf-stat-and-hardware-counter-awareness.md
│   └── 23-numactl-lstopo-and-numa-locality-awareness.md
├── SC07-Resource-Limits-and-Pressure-Monitoring/
│   ├── 24-cgroup-resource-limits-cpu-memory-and-oom-events.md
│   └── 25-proc-pressure-cpu-memory-io-and-pressure-stall-information.md
├── SC08-GPU-Monitoring-and-Accelerator-Compatibility/
│   ├── 29-nvidia-smi-gpu-inventory-utilization-memory-and-temperature.md
│   ├── 30-nvidia-smi-processes-query-gpu-and-sampling.md
│   ├── 31-nvidia-smi-topology-and-gpu-interconnect-awareness.md
│   ├── 32-rocm-smi-amd-smi-and-vendor-specific-gpu-tool-awareness.md
│   └── 33-gpu-driver-runtime-compatibility-and-device-visibility.md
├── SC09-Resource-Bottlenecks-and-Process-Failure-Diagnosis/
│   ├── 34-cpu-bound-memory-bound-io-bound-and-network-bound-workloads.md
│   ├── 35-out-of-memory-swap-thrashing-and-memory-leak-symptoms.md
│   ├── 36-disk-full-inode-full-and-deleted-open-file-incidents.md
│   ├── 37-high-load-low-cpu-and-blocked-io-diagnosis.md
│   └── 38-stuck-processes-zombies-orphans-and-signal-diagnosis.md
├── SC10-Application-Network-and-Service-Troubleshooting/
│   ├── 39-permission-denied-path-not-found-and-executable-errors.md
│   ├── 40-port-conflicts-dns-failures-and-connection-timeouts.md
│   └── 41-systemd-failed-service-and-log-correlated-troubleshooting.md
├── SC11-ML-Training-and-AI-Inference-Performance/
│   ├── 42-training-job-slowdown-gpu-starvation-and-data-loading-bottlenecks.md
│   └── 43-inference-latency-throughput-and-resource-saturation-basics.md
├── SC12-Controlled-Benchmarking-Incident-Response-and-Recovery/
│   ├── 44-controlled-benchmarking-with-fio-and-stress-ng-awareness.md
│   ├── 45-incident-triage-hypothesis-evidence-and-root-cause-analysis.md
│   └── 46-safe-remediation-rollback-verification-and-postmortems.md
├── Labs/
│   ├── 01-collect-cpu-memory-disk-and-network-baseline.md
│   ├── 02-identify-cpu-bound-vs-io-bound-synthetic-workloads.md
│   ├── 03-process-tree-signals-and-graceful-job-cleanup.md
│   ├── 04-investigate-file-descriptor-and-disk-capacity-issues-in-sandbox.md
│   ├── 05-trace-owned-process-and-correlate-log-events.md
│   ├── 06-sample-gpu-utilization-and-memory-or-use-recorded-metrics.md
│   ├── 07-troubleshoot-failed-service-and-port-conflict.md
│   ├── 08-build-incident-timeline-and-validate-remediation.md
│   └── README.md
├── Projects/
│   ├── 01-linux-system-health-and-resource-monitoring-toolkit.md
│   ├── 02-ml-training-job-resource-bottleneck-investigation.md
│   ├── 03-ai-inference-host-incident-response-and-performance-report.md
│   ├── README.md
│   └── project-acceptance-criteria.md
├── README.md
├── command-cheat-sheet.md
├── command-recall-and-troubleshooting-drills.md
├── learning-notes.md
├── mastery-assessment.md
└── practice-questions.md
```

## 3. Curriculum context and admission prerequisites

The parent discipline has two stages: `01-Computer & Digital Foundation/` and `02-Linux_Fundamentals/`. The latter runs from Module 00 through Module 06. Reuse Stage 0 knowledge of bits/bytes and arithmetic; CPU execution and cores; memory hierarchy, virtual memory, paging and swap; storage and filesystems; OS processes and signals; runtimes and system calls; networking; virtualization; GPU architecture; security; terminal operation; and system-performance measurement. In particular, `17-System-Performance-Measurement-and-Troubleshooting/` supplies the measurement concepts that this module applies to Linux. Revisit the relevant original Stage 0 lesson rather than repeat the entire stage.

| Stage 1 module (original name) | Reuse and independent entry check |
|---|---|
| `00-Stage-1-Overview/` | Show your lab admission, progress record, safe-command policy and installation/reference matrix. Existing G1–G8 apply; Stage 00 G3 safety and G4 live-lab admission are veto gates. |
| `01-Linux-Fundamentals-and-Command-Line/` | Explain a failed pipeline, quoted argument, PID versus job, exit status, trap and cleanup of an owned child. |
| `02-Linux-Filesystem-and-System-Administration/` | Distinguish files, inodes and descriptors; explain permissions, storage, systemd/journal, limits and recovery. |
| `03-Linux-Text-and-Data-Processing/` | Validate a small AWK/JSONL fixture, preserve exit statuses, stage an output, check its count and digest. |
| `04-Linux-Networking-and-Remote-Server-Management/` | Explain DNS versus TCP versus HTTP/application health; read scoped interface counters; verify authorized local/remote scope. |
| `05-Linux-Performance-Monitoring-and-Troubleshooting/` | Integrate the above into safe evidence collection and diagnosis. |
| `06-Integrated-Capstone-and-Linux-Readiness/` | Reuse accepted evidence and independently defend skills; no automatic pass. |

Before live work, explain CPU time versus wall time, RSS versus virtual memory, page cache, inode versus FD, signal delivery versus exit, read-only versus state-changing commands, status propagation, UTC timestamps, application readiness and why a container's resource capacity may differ from the host's. Demonstrate a tiny admitted command and its status/cleanup. Record prerequisite gaps in your existing stage tracker and remediate before the affected live activity. Conceptual study may proceed where appropriate, but an unresolved mandatory upstream practical gate blocks unconditional live mastery.

## 4. Study sequence and time plan

Follow SC01–SC12 and each directory's displayed order. In particular 18/19 precede 17, 26–28 precede 20; the group structure, not integer sorting, is the learning sequence. Refer ahead to awareness topics only as needed and revisit them later. Start each lesson by predicting a result, consult the installed tool documentation, explain its mechanism, practice on admitted scope or a labeled fixture, verify the result independently, then record gaps and mastery evidence. Read the lab and project navigation guides before practical work, even though their authored positions are later.

| Block | Intended capability | Proposed checkpoint | Estimated hours |
|---|---|---|---:|
| SC01 (3 lessons) | Build the shared resource and measurement vocabulary. | G1 | 4–6 |
| SC02 (4 lessons) | Inspect and safely control owned processes. | G2 | 5–8 |
| SC03 (7 lessons) | Interpret CPU, RAM and system activity at the right scope. | G3 | 8–12 |
| SC04 (4 lessons) | Distinguish storage performance, capacity and descriptor constraints. | G4 | 5–8 |
| SC05 (4 lessons) | Recognize hardware visibility, health and escalation boundaries. | G5 | 4–6 |
| SC06 (4 lessons) | Learn timing, authorized tracing, profiling and locality awareness. | G6 | 5–8 |
| SC07 (2 lessons) | Separate effective resource entitlement from system-wide availability. | G7 | 3–5 |
| SC08 (5 lessons) | Read supported accelerator observations and compatibility boundaries. | G8 | 5–8 |
| SC09 (5 lessons) | Build and test competing resource and process hypotheses. | G9 | 6–9 |
| SC10 (3 lessons) | Diagnose execution, transport and service failures in layers. | G10 | 4–6 |
| SC11 (2 lessons) | Apply measurement reasoning to training and inference proxies. | G11 | 4–6 |
| SC12 (3 lessons) | Plan safe experiments, triage and evidence-backed recovery. | G12 | 5–8 |
| Eight labs | Guided work and independent replay | Lab evidence | 12–18 |
| Three projects and assessment | Integrated implementation, review and defense | G13 | 13–20 |
| **Total** | **46 lessons, 8 labs, 3 projects and assessment** | | **83–128** |

These are roadmap estimates, not deadlines or measured study times; setup and prerequisite remediation are additional. Do not advance because a time estimate elapsed. Use the readiness gate, not the calendar.

## 5. Technical lesson navigation — all 46 files

Each link identifies the exact original file and its intended role. A topic title is not proof of its instructional content. Study the referenced lesson for detailed mechanisms, commands, options, examples, and independent exercises; this index deliberately avoids reteaching them.


### SC01-Performance-Fundamentals-and-System-Baselines

Build the shared resource and measurement vocabulary. Checkpoint: **G1**.

| Original lesson | Purpose |
|---|---|
| [01-resource-model-cpu-memory-storage-network-and-accelerators.md](SC01-Performance-Fundamentals-and-System-Baselines/01-resource-model-cpu-memory-storage-network-and-accelerators.md) | Describe CPU, memory, storage, network and accelerator demand, contention and bottlenecks. |
| [02-measurement-baselines-units-sampling-and-observer-overhead.md](SC01-Performance-Fundamentals-and-System-Baselines/02-measurement-baselines-units-sampling-and-observer-overhead.md) | Establish repeatable baselines, correct units, sample windows and observer-overhead checks. |
| [03-uptime-w-load-average-and-linux-pressure.md](SC01-Performance-Fundamentals-and-System-Baselines/03-uptime-w-load-average-and-linux-pressure.md) | Read uptime, sessions and load averages; distinguish runnable/blocked demand from CPU use. |


### SC02-Process-Inspection-Signals-and-Scheduling

Inspect and safely control owned processes. Checkpoint: **G2**.

| Original lesson | Purpose |
|---|---|
| [04-ps-process-tree-pstree-and-process-states.md](SC02-Process-Inspection-Signals-and-Scheduling/04-ps-process-tree-pstree-and-process-states.md) | Inspect owned PIDs, process trees and process states without confusing snapshots with samples. |
| [05-pgrep-pkill-kill-signals-and-graceful-termination.md](SC02-Process-Inspection-Signals-and-Scheduling/05-pgrep-pkill-kill-signals-and-graceful-termination.md) | Select exact owned targets and demonstrate graceful signal delivery, exit verification and cleanup. |
| [06-top-htop-and-per-process-resource-observation.md](SC02-Process-Inspection-Signals-and-Scheduling/06-top-htop-and-per-process-resource-observation.md) | Observe per-process CPU and memory, sorting, refresh intervals and multicore normalization. |
| [07-nice-renice-and-cpu-scheduling-priority.md](SC02-Process-Inspection-Signals-and-Scheduling/07-nice-renice-and-cpu-scheduling-priority.md) | Explain scheduling niceness, permissions and why priority is not a CPU guarantee. |


### SC03-CPU-Memory-and-System-Activity-Monitoring

Interpret CPU, RAM and system activity at the right scope. Checkpoint: **G3**.

| Original lesson | Purpose |
|---|---|
| [08-lscpu-nproc-and-cpu-topology.md](SC03-CPU-Memory-and-System-Activity-Monitoring/08-lscpu-nproc-and-cpu-topology.md) | Distinguish sockets, cores, logical CPUs, affinity, topology and available capacity. |
| [09-proc-cpuinfo-meminfo-and-process-status.md](SC03-CPU-Memory-and-System-Activity-Monitoring/09-proc-cpuinfo-meminfo-and-process-status.md) | Read selected procfs fields with scope, units, visibility and version limitations. |
| [10-free-available-memory-page-cache-and-swap.md](SC03-CPU-Memory-and-System-Activity-Monitoring/10-free-available-memory-page-cache-and-swap.md) | Interpret available memory, reclaimable cache and swap without diagnosing OOM from low free memory. |
| [11-vmstat-memory-paging-run-queue-and-io-wait.md](SC03-CPU-Memory-and-System-Activity-Monitoring/11-vmstat-memory-paging-run-queue-and-io-wait.md) | Read run queues, blocked tasks, paging and CPU fields using the correct interval. |
| [12-pidstat-per-process-cpu-memory-and-io.md](SC03-CPU-Memory-and-System-Activity-Monitoring/12-pidstat-per-process-cpu-memory-and-io.md) | Correlate per-process CPU, memory and I/O activity with workload progress. |
| [13-mpstat-per-core-utilization-and-cpu-imbalance.md](SC03-CPU-Memory-and-System-Activity-Monitoring/13-mpstat-per-core-utilization-and-cpu-imbalance.md) | Recognize per-core imbalance, aggregate utilization and activity categories. |
| [14-sar-system-activity-and-historical-metrics.md](SC03-CPU-Memory-and-System-Activity-Monitoring/14-sar-system-activity-and-historical-metrics.md) | Use historical activity records when collection exists; identify retention and missing intervals. |


### SC04-Storage-IO-Open-Files-and-File-Descriptors

Distinguish storage performance, capacity and descriptor constraints. Checkpoint: **G4**.

| Original lesson | Purpose |
|---|---|
| [15-iostat-device-latency-utilization-and-throughput.md](SC04-Storage-IO-Open-Files-and-File-Descriptors/15-iostat-device-latency-utilization-and-throughput.md) | Interpret device throughput, IOPS, await, queueing and utilization without equating busy with saturation. |
| [16-iotop-and-per-process-disk-io.md](SC04-Storage-IO-Open-Files-and-File-Descriptors/16-iotop-and-per-process-disk-io.md) | Attribute permitted process I/O while accounting for privileges, buffering and writeback. |
| [18-lsof-open-files-deleted-files-and-descriptors.md](SC04-Storage-IO-Open-Files-and-File-Descriptors/18-lsof-open-files-deleted-files-and-descriptors.md) | Relate open files, deleted-open files and descriptor references to capacity discrepancies. |
| [19-proc-pid-fd-and-file-descriptor-exhaustion.md](SC04-Storage-IO-Open-Files-and-File-Descriptors/19-proc-pid-fd-and-file-descriptor-exhaustion.md) | Inspect owned descriptors and limits; distinguish process and system-wide exhaustion. |


### SC05-Hardware-Inventory-Kernel-Errors-and-Device-Health

Recognize hardware visibility, health and escalation boundaries. Checkpoint: **G5**.

| Original lesson | Purpose |
|---|---|
| [17-lsblk-lspci-lsusb-and-hardware-inventory.md](SC05-Hardware-Inventory-Kernel-Errors-and-Device-Health/17-lsblk-lspci-lsusb-and-hardware-inventory.md) | Inventory visible block, PCI and USB devices without assuming physical host visibility. |
| [26-dmesg-journalctl-kernel-and-hardware-errors.md](SC05-Hardware-Inventory-Kernel-Errors-and-Device-Health/26-dmesg-journalctl-kernel-and-hardware-errors.md) | Correlate authorized kernel messages and journal records with a scoped timeline. |
| [27-sensors-temperature-and-thermal-throttling-awareness.md](SC05-Hardware-Inventory-Kernel-Errors-and-Device-Health/27-sensors-temperature-and-thermal-throttling-awareness.md) | Interpret available sensors and thermal warnings; avoid universal thresholds and hardware changes. |
| [28-smartctl-nvme-smart-log-and-drive-health-awareness.md](SC05-Hardware-Inventory-Kernel-Errors-and-Device-Health/28-smartctl-nvme-smart-log-and-drive-health-awareness.md) | Read permitted SMART/NVMe health information and recognize predictive limitations. |


### SC06-System-Call-Tracing-Profiling-and-NUMA

Learn timing, authorized tracing, profiling and locality awareness. Checkpoint: **G6**.

| Original lesson | Purpose |
|---|---|
| [20-strace-system-call-tracing-on-owned-processes.md](SC06-System-Call-Tracing-Profiling-and-NUMA/20-strace-system-call-tracing-on-owned-processes.md) | Trace a newly launched owned command, interpret errno and protect trace data. |
| [21-time-real-user-system-and-repeatable-measurements.md](SC06-System-Call-Tracing-Profiling-and-NUMA/21-time-real-user-system-and-repeatable-measurements.md) | Distinguish wall, user and system time; compare repeatable runs with explicit boundaries. |
| [22-perf-stat-and-hardware-counter-awareness.md](SC06-System-Call-Tracing-Profiling-and-NUMA/22-perf-stat-and-hardware-counter-awareness.md) | Interpret permitted hardware-counter observations and IPC; identify unsupported events and overhead. |
| [23-numactl-lstopo-and-numa-locality-awareness.md](SC06-System-Call-Tracing-Profiling-and-NUMA/23-numactl-lstopo-and-numa-locality-awareness.md) | Read topology and explain memory locality without changing NUMA policy. |


### SC07-Resource-Limits-and-Pressure-Monitoring

Separate effective resource entitlement from system-wide availability. Checkpoint: **G7**.

| Original lesson | Purpose |
|---|---|
| [24-cgroup-resource-limits-cpu-memory-and-oom-events.md](SC07-Resource-Limits-and-Pressure-Monitoring/24-cgroup-resource-limits-cpu-memory-and-oom-events.md) | Map workload cgroups, CPU quota, memory limits and OOM events; distinguish host capacity. |
| [25-proc-pressure-cpu-memory-io-and-pressure-stall-information.md](SC07-Resource-Limits-and-Pressure-Monitoring/25-proc-pressure-cpu-memory-io-and-pressure-stall-information.md) | Interpret pressure stall information, time windows and stall-time deltas; distinguish pressure from use. |


### SC08-GPU-Monitoring-and-Accelerator-Compatibility

Read supported accelerator observations and compatibility boundaries. Checkpoint: **G8**.

| Original lesson | Purpose |
|---|---|
| [29-nvidia-smi-gpu-inventory-utilization-memory-and-temperature.md](SC08-GPU-Monitoring-and-Accelerator-Compatibility/29-nvidia-smi-gpu-inventory-utilization-memory-and-temperature.md) | Inventory supported NVIDIA devices, memory, activity and temperature; protect identifiers. |
| [30-nvidia-smi-processes-query-gpu-and-sampling.md](SC08-GPU-Monitoring-and-Accelerator-Compatibility/30-nvidia-smi-processes-query-gpu-and-sampling.md) | Collect bounded vendor GPU samples and relate device/process observations to time. |
| [31-nvidia-smi-topology-and-gpu-interconnect-awareness.md](SC08-GPU-Monitoring-and-Accelerator-Compatibility/31-nvidia-smi-topology-and-gpu-interconnect-awareness.md) | Recognize GPU interconnects, PCIe/NVLink and locality without assuming throughput. |
| [32-rocm-smi-amd-smi-and-vendor-specific-gpu-tool-awareness.md](SC08-GPU-Monitoring-and-Accelerator-Compatibility/32-rocm-smi-amd-smi-and-vendor-specific-gpu-tool-awareness.md) | Distinguish supported AMD monitoring interfaces, vendor semantics and compatibility. |
| [33-gpu-driver-runtime-compatibility-and-device-visibility.md](SC08-GPU-Monitoring-and-Accelerator-Compatibility/33-gpu-driver-runtime-compatibility-and-device-visibility.md) | Separate driver, runtime, toolkit, permissions, device exposure and application functionality. |


### SC09-Resource-Bottlenecks-and-Process-Failure-Diagnosis

Build and test competing resource and process hypotheses. Checkpoint: **G9**.

| Original lesson | Purpose |
|---|---|
| [34-cpu-bound-memory-bound-io-bound-and-network-bound-workloads.md](SC09-Resource-Bottlenecks-and-Process-Failure-Diagnosis/34-cpu-bound-memory-bound-io-bound-and-network-bound-workloads.md) | Compare plausible CPU, memory, I/O, network and accelerator constraints with progress evidence. |
| [35-out-of-memory-swap-thrashing-and-memory-leak-symptoms.md](SC09-Resource-Bottlenecks-and-Process-Failure-Diagnosis/35-out-of-memory-swap-thrashing-and-memory-leak-symptoms.md) | Distinguish OOM, active swap pressure, legitimate cache growth and suspected leaks. |
| [36-disk-full-inode-full-and-deleted-open-file-incidents.md](SC09-Resource-Bottlenecks-and-Process-Failure-Diagnosis/36-disk-full-inode-full-and-deleted-open-file-incidents.md) | Differentiate byte, inode and deleted-open-file capacity incidents with safe evidence. |
| [37-high-load-low-cpu-and-blocked-io-diagnosis.md](SC09-Resource-Bottlenecks-and-Process-Failure-Diagnosis/37-high-load-low-cpu-and-blocked-io-diagnosis.md) | Explain high load with low CPU and discriminate blocked I/O from other causes. |
| [38-stuck-processes-zombies-orphans-and-signal-diagnosis.md](SC09-Resource-Bottlenecks-and-Process-Failure-Diagnosis/38-stuck-processes-zombies-orphans-and-signal-diagnosis.md) | Diagnose stuck, zombie and orphan processes; use safe ownership-aware recovery. |


### SC10-Application-Network-and-Service-Troubleshooting

Diagnose execution, transport and service failures in layers. Checkpoint: **G10**.

| Original lesson | Purpose |
|---|---|
| [39-permission-denied-path-not-found-and-executable-errors.md](SC10-Application-Network-and-Service-Troubleshooting/39-permission-denied-path-not-found-and-executable-errors.md) | Distinguish permission, path, interpreter and executable failures before correcting a fixture. |
| [40-port-conflicts-dns-failures-and-connection-timeouts.md](SC10-Application-Network-and-Service-Troubleshooting/40-port-conflicts-dns-failures-and-connection-timeouts.md) | Isolate DNS, listener, transport and application failures in authorized local tests. |
| [41-systemd-failed-service-and-log-correlated-troubleshooting.md](SC10-Application-Network-and-Service-Troubleshooting/41-systemd-failed-service-and-log-correlated-troubleshooting.md) | Correlate owned service status, exit reasons and logs; verify readiness separately. |


### SC11-ML-Training-and-AI-Inference-Performance

Apply measurement reasoning to training and inference proxies. Checkpoint: **G11**.

| Original lesson | Purpose |
|---|---|
| [42-training-job-slowdown-gpu-starvation-and-data-loading-bottlenecks.md](SC11-ML-Training-and-AI-Inference-Performance/42-training-job-slowdown-gpu-starvation-and-data-loading-bottlenecks.md) | Investigate training stages, data supply, quota and potential GPU starvation without training a model. |
| [43-inference-latency-throughput-and-resource-saturation-basics.md](SC11-ML-Training-and-AI-Inference-Performance/43-inference-latency-throughput-and-resource-saturation-basics.md) | Define request latency, throughput, errors and saturation for bounded inference proxies. |


### SC12-Controlled-Benchmarking-Incident-Response-and-Recovery

Plan safe experiments, triage and evidence-backed recovery. Checkpoint: **G12**.

| Original lesson | Purpose |
|---|---|
| [44-controlled-benchmarking-with-fio-and-stress-ng-awareness.md](SC12-Controlled-Benchmarking-Incident-Response-and-Recovery/44-controlled-benchmarking-with-fio-and-stress-ng-awareness.md) | Plan safe reproducible fio/stress-ng awareness exercises; never require resource exhaustion. |
| [45-incident-triage-hypothesis-evidence-and-root-cause-analysis.md](SC12-Controlled-Benchmarking-Incident-Response-and-Recovery/45-incident-triage-hypothesis-evidence-and-root-cause-analysis.md) | Define impact, timeline, testable hypotheses, discriminating evidence and confidence. |
| [46-safe-remediation-rollback-verification-and-postmortems.md](SC12-Controlled-Benchmarking-Incident-Response-and-Recovery/46-safe-remediation-rollback-verification-and-postmortems.md) | Plan minimal authorized remediation, rollback, independent verification and a blameless postmortem. |


## 6. Laboratory and project navigation

### 6.1 Laboratories — guided practice followed by independent replay

Use [Labs/README.md](Labs/README.md) for admission, tools, prerequisites and evidence tracking. For each lab: review the prerequisites, state the intended scope and caps, predict an outcome, run the permitted guided exercise, repeat with a changed synthetic input independently, validate results, stop and clean up owned resources, and document unresolved limitations. Preserve private evidence outside the curriculum source tree. The suggested checkpoints below follow the roadmap; exact lab instructions remain authoritative. All eight lab records are required for integrated mastery, even if individual tools are optional.

| Original lab | When to attempt / relevant prerequisite | Expected evidence |
|---|---|---|
| [01-collect-cpu-memory-disk-and-network-baseline.md](Labs/01-collect-cpu-memory-disk-and-network-baseline.md) | SC01–03; lesson 15 awareness; Module 04 network counters | Timestamped CPU/RAM/capacity/interface baseline and repeated comparison; explicit scope and rate. |
| [02-identify-cpu-bound-vs-io-bound-synthetic-workloads.md](Labs/02-identify-cpu-bound-vs-io-bound-synthetic-workloads.md) | Lessons 01–16, 21 and 34; complete required concepts first | Matched bounded compute/waiting or tiny I/O proxy, timing, alternative hypotheses and independent interpretation. |
| [03-process-tree-signals-and-graceful-job-cleanup.md](Labs/03-process-tree-signals-and-graceful-job-cleanup.md) | SC02 | Owned process tree, verified identity, TERM/exit/wait evidence and cleanup. |
| [04-investigate-file-descriptor-and-disk-capacity-issues-in-sandbox.md](Labs/04-investigate-file-descriptor-and-disk-capacity-issues-in-sandbox.md) | Lessons 15, 18, 19 and 36; Module 02 storage/limits | Descriptor lifecycle and capacity/inode diagnosis without filling storage; fixture cleanup. |
| [05-trace-owned-process-and-correlate-log-events.md](Labs/05-trace-owned-process-and-correlate-log-events.md) | Lessons 20–22, 26 and 39; Module 03 log processing | Authorized launched-command trace or labeled alternative, errno and correlated timeline. |
| [06-sample-gpu-utilization-and-memory-or-use-recorded-metrics.md](Labs/06-sample-gpu-utilization-and-memory-or-use-recorded-metrics.md) | SC05, SC07 and SC08 | Supported vendor samples or simulated/recorded metrics with explicit availability; occupancy versus activity. |
| [07-troubleshoot-failed-service-and-port-conflict.md](Labs/07-troubleshoot-failed-service-and-port-conflict.md) | SC10; Modules 02 service/rollback, 03 jq and 04 loopback/health | Owned listener/service diagnosis; transport versus application contract; recovery/cleanup. |
| [08-build-incident-timeline-and-validate-remediation.md](Labs/08-build-incident-timeline-and-validate-remediation.md) | SC09–12; Labs 01–07; Module 03 evidence | Incident timeline, competing hypotheses, minimal fix, rollback and independent recovery evidence. |
| [Labs/README.md](Labs/README.md) | Before first lab; revisit every lab | Lab navigation, admission and evidence index. |

Lab 01 should precede baseline-dependent projects. Lab 02 waits until lesson 34, Lab 04 until lesson 36 and Lab 05 until lesson 39; do not treat earlier awareness as completion of those prerequisites. Lab 03 can follow SC02 even though its directory number is later than Lab 02. Do not run a practical exercise that depends on material or approval you have not yet obtained.

### 6.2 Projects — integration and engineering defense

Read [Projects/README.md](Projects/README.md) and [Projects/project-acceptance-criteria.md](Projects/project-acceptance-criteria.md) before implementation. Complete Projects 01–03 in order after the required labs and mastery checks. Reuse the artifacts rather than construct competing collectors or new frameworks. The following links are the actual project contracts; do not replace their acceptance tests with this summary.

| Original file | Purpose and prerequisites | Submission / verification |
|---|---|---|
| [01-linux-system-health-and-resource-monitoring-toolkit.md](Projects/01-linux-system-health-and-resource-monitoring-toolkit.md) | SC01–08; Labs 01/03/04/06, Module 01 shell, Module 03 validation and Module 04 counters; use SC09–12 for interpretation | Bash toolkit, valid metric schema, bounded baseline, fixtures, explicit optional status, counter reset rejection, report staging/preservation, evidence manifest, A01–A13 and T01–T10. |
| [02-ml-training-job-resource-bottleneck-investigation.md](Projects/02-ml-training-job-resource-bottleneck-investigation.md) | SC01–09, lesson 42, lessons 45–46, Labs 01/02/05/06, accepted Project 01 | Five deterministic records, matched baseline/revised trials, stage times, correctness count/hash, competing hypotheses, before/after report, rollback, R1–R7 and A1–A10. |
| [03-ai-inference-host-incident-response-and-performance-report.md](Projects/03-ai-inference-host-incident-response-and-performance-report.md) | SC09–12 plus earlier measurement topics, Labs 07/08, Module 04 API/log skills, Projects 01/02 | Bounded mock API, health and inference contracts, request evidence, timeline, negative cases, remediation/rollback, recovery report, postmortem and independent replay. |
| [Projects/README.md](Projects/README.md) | Read before project admission | Detailed sequence, scope, tool matrix, deliverables and cross-project reuse. |
| [Projects/project-acceptance-criteria.md](Projects/project-acceptance-criteria.md) | Read before implementation and again at acceptance | Common veto gates, measurable mandatory criteria, project-specific tests, independent replay, assessment decision and remediation templates. |

Project 01 produces trusted observations; Project 02 adds controlled experimentation; Project 03 adds incident response and recovery. Project 02 uses sleep-based waiting proxies rather than real compute or model training. Project 03 supplies a small Python standard-library mock; no Python design or ML framework prerequisite is added. A successful HTTP status alone is not successful inference. Preserve original inputs, expected outputs and previous valid reports. Required negative tests must actually reject invalid evidence. No paid service, actual model or GPU is required for the core projects.

## 7. Environment, tooling and hardware

### 7.1 Choose the environment before running anything

| Environment | Permitted use / limitation |
|---|---|
| Disposable local Ubuntu LTS VM (preferred) | Ordinary-user baseline, owned fixtures and approved bounded changes; snapshot and recovery console for admitted change/benchmark work. |
| Native Linux | Read-only or tiny authorized owned fixtures; no deliberate high load, privileged mutation or service disruption on the primary workstation. |
| WSL 2 | Private Linux-side workspace; report guest/host visibility; systemd, sensors and GPU access depend on installed configuration. |
| Container | Only explicit owner permission and scope; visible procfs/sysfs may be host or namespaced; cgroup hierarchy, PID1, counters and devices can be restricted. |
| Remote/cloud/shared | Not required. Do not treat login as consent. Reuse Module 04 verified identity, scope and authorization; no paid resources or unauthorized load. Prefer fixtures. |
| No admitted live environment | Perform documented conceptual exercises and labeled fixtures; required live capabilities remain pending. |

No universal CPU/RAM specification is imposed: choose a lab with documented effective CPU entitlement, memory/cgroup headroom, private writable space and recovery capability. Confirm >64 MiB free and adequate inodes before tiny file exercises (Project 01 requires >100 inodes); these are admission floors, not a promise of safety. Do not purchase a GPU, SSD or cloud instance merely to complete a conceptual exercise. If available, use only authorized already-supported NVIDIA/AMD hardware and vendor read-only queries. Do not install drivers, adjust power or bypass visibility restrictions for this module.

### 7.2 Tool inventory and capability checks

Check actual binary identity, version and help/man page before use; installation guidance belongs to the upstream command-reference and package-management lessons. Missing commands are not automatic installation requests. Use the stricter owner and project-specific constraints. Ordinary examples are GNU/Linux-oriented; BusyBox, BSD-like, distribution and vendor differences require local verification.

| Tool group | Examples | Role / admission |
|---|---|---|
| Shell and evidence | Bash, date, awk, sha256sum, mktemp, timeout, df, jq | Core scripting, validation, time/status and bounded execution; check exact version. |
| Process/system | procps: uptime, w, ps, top, free, vmstat, pgrep/pkill; psmisc: pstree; htop | Read scoped observations; signals only to verified owned child; interactive tools not mandatory. |
| Capacity and topology | util-linux: lscpu, lsblk, renice; coreutils: nproc, nice, df; procfs/sysfs | Read only selected fields; priority changes only allowed owned fixtures. |
| Interval monitoring | sysstat: pidstat, mpstat, sar, iostat | Optional live utility availability; history requires configured collection; label missing results. |
| I/O and descriptors | iotop/iotop-c, lsof, `/proc/PID/fd` | Restricted capability/permission; no unrelated file/process scanning. |
| Hardware | pciutils, usbutils, lm-sensors, smartmontools, nvme-cli | Authorized read-only observations; no self-test or device mutation. |
| Logs/service | journalctl, dmesg, systemctl | Scoped authorized records or private mock; never change a real service. |
| Profiling/topology | strace, perf, numactl, hwloc/lstopo, Bash time | Optional restricted observations; owned command only; no policy workaround. |
| Limits/pressure | procfs, cgroup v1/v2 mapping, PSI | Inspect only visible workload scope; no writes. |
| Accelerator | nvidia-smi, amd-smi, rocm-smi | Conditional on vendor/hardware/driver support; N/A is not zero. |
| Network/API/mock | ip, ss, curl, jq, Python 3 standard library for supplied mock | Authorized loopback or admitted host; distinguish transport and app contract. |
| Benchmark awareness | fio, stress-ng | VM-only admission if actually used; never raw devices or deliberate exhaustion; verify executable identity. |

### 7.3 Hardware-independent alternatives

Use the module's labeled fixtures A (resource and progress), B (cgroup/PSI), C (service/hardware), D (GPU/training), E (request log) where permitted. They are available in the module roadmap and relevant exercises. No genuine GPU recording is supplied by the roadmap; if you obtain authorized historical data, preserve provenance and mark RECORDED only when source/time/environment are known. A correct fixture explanation can satisfy a conceptual check. It cannot satisfy a required live task or establish physical hardware competency. Optional physical GPU work can be N/A with reason; record required fixture reasoning. Restricted tracing, perf, logs, SMART or systemd must remain pending where the corresponding live gate is required. Do not evade permissions or manufacture data.

## 8. Shared measurement and evidence standard

Use the resource model from SC01 and project evidence contract. An isolated host counter is not automatically a workload counter. A baseline without the learner's task is not proof the whole host is idle. Record workload, expected correctness, configuration, version, effective limits, cache/warm-up, UTC and actual elapsed time; match the scope and workload for comparisons. For counter rates use comparable samples and actual monotonic interval; a reset or invalid delta is an invalid measurement. Separate cumulative first reports from interval reports where applicable. Compare three small matched trials with median and range; record noise and observer overhead. Never make a production SLO claim from three or five mock requests.

| Measurement | What to record / common trap |
|---|---|
| CPU | Accounted-time delta, denominator, categories and scope. Load average is not CPU%; process percentages may exceed 100% with one-core normalization. |
| Memory and pressure | Bytes/KiB/MiB, available estimate, process RSS, swap activity, quota/events and PSI scope. Used swap is not proof of thrashing; low free is not proof of OOM. |
| Storage | Capacity/inodes separately from IOPS, throughput, queue and latency; compare device and application scopes. Busy time alone does not prove saturation. |
| Network | Interface and direction, byte deltas and seconds, resets; distinguish link traffic from application goodput. |
| GPU | Device and sampling window, compute activity versus memory occupancy, supported field; record N/A without substituting 0. |
| Workload | Fixed work, validated successful outputs, elapsed time, request/step population, error count; distinguish all attempts from successful latency population. |
| Incident | Timestamp/request identity, status, symptoms, supporting and conflicting evidence, independent confirmation and residual uncertainty. |

Quick arithmetic checkpoint (ILLUSTRATIVE / CALCULATED): 750 execution ticks out of 1,000 total accounted ticks = 75% under the stated execution-time convention (not double-counting guest fields; record iowait/steal treatment); 12,500,000 bytes received in two seconds × 8 = 50 Mbit/s; 1,000 completed 4 KiB requests in two seconds = 500 IOPS and 1.953125 MiB/s; 3 valid completions out of 5 attempts = 60% success, 40% error if the other two are failures. Recompute independently; see SC01, SC03–04 and SC11 for detailed definitions. If a numerator, denominator or scope is absent, do not compute a misleading metric.

### Evidence labels (mandatory)

| Label | Meaning |
|---|---|
| OBSERVED | Actual admitted execution with command, timestamp, status, scope and evidence. |
| DOCUMENTED | Versioned manual behavior, not an execution result. |
| ILLUSTRATIVE | Teaching example, not measured. |
| SIMULATED | Synthetic workload or fixture; actual execution can also be OBSERVED at proxy scope. |
| RECORDED | Historical evidence with known source/environment/time; otherwise unverified. |
| CALCULATED | Derived from stated inputs and assumptions. |
| ESTIMATED | Planning estimate, not measured performance. |
| HYPOTHESIS | Testable explanation, not confirmed cause. |
| VERIFIED FINDING | Independent scoped evidence and discriminating test, with uncertainty. |
| PENDING / BLOCKED | Missing, unsafe or unsupported evidence; record alternative and next verification step. |

Use the original Stage 00 documentation register and exact tool versions for functional reference. Keep a private evidence index with stable ID, evidence class, UTC, scope, command/parameters, tool version, stdout/stderr or private pointer, exit status, unit/window, validation result and sanitized report pointer. Never publish raw process args, environment variables, identifiers, personal paths, credentials or real logs. Hashes verify integrity against a known digest, not authenticity, authorization or correctness by themselves.

## 9. Safety, resource and cost policy

### 9.1 Authorization tiers

| Tier | Scope and stop boundary |
|---|---|
| A | Ordinary-user bounded read-only observations; no unrelated processes or secrets. |
| B | Tiny owned synthetic files, children and loopback fixtures; private workspace, identity, lifecycle and cleanup. |
| C | Restricted observation (trace, perf, kernel logs, iotop, hardware/GPU) only with existing authorization; fallback fixtures if denied. |
| D | Explicitly admitted disposable VM change/benchmark; snapshot, console, resource envelope, exact test target, rollback and watchdog. |
| Prohibited | Deliberate OOM, swap thrash, disk/inode/FD exhaustion, fork bombs, arbitrary kill, production mutation, raw device writes, policy bypass, cgroup/sysctl writes, firmware/power/clock changes, external load tests. |

Do not run basic exercises as root or use sudo just to get metrics. Before execution: verify owner and scope, ordinary-user identity, known local workspace, available capacity, effective resource restrictions, bounded commands, stopping conditions, data-handling plan and recovery. Create a unique private working directory following Stage 00/Module 02 procedures (umask 077). Never reuse an arbitrary environment variable as a deletion target. Only stop/reap the verified owned child; PID reuse is possible. Use approved tools rather than executing arbitrary strings. Inspect before removing individually owned files; no recursive deletion of unknown paths.

### 9.2 Limits and project-specific envelope

These are conservative teaching ceilings, not universal safe values. Apply stricter owner rules. If admission cannot be demonstrated, use a fixture. Project-specific limits below mirror the shared acceptance guide; refer there and to the exact project instructions for execution details.

| Scope | Limit |
|---|---|
| Shared ordinary sampling | 1 s nominal, up to 3 interval observations per collector group, optional vendor loop ≤8 s; one group at a time, at most three short repeated trials. |
| Synthetic data and evidence | ≤8 MiB active synthetic files plus ≤8 MiB evidence; confirm >64 MiB free and adequate inodes; no filling. |
| Shared owned compute | One small worker/thread, ≤3 s nominal and ≤5 s watchdog where applicable; only admitted VM; no memory stress or forced swap. |
| Project 01 | 1–3 interval pairs, 3 s per-adapter timeout + 1 s escalation, 60 s manual invocation cap, optional owned worker within shared envelope. |
| Project 02 | 1 serial worker, 5 records; baseline nominal stage wait ≤1.5 s plus overhead; 4 s watchdog + 1 s escalation, 3 trials per mode; fresh admission for negative/rollback tests. |
| Project 03 | 1 private loopback listener, ≤5 sequential requests per admitted block including health, no concurrency, 1 s connect/2 s total request timeout, ≤4 KiB body contract; 30 s nominal listener, 32 s watchdog + 1 s escalation; separate admitted blocks. |
| Budget | No required cloud spend, paid API, GPU purchase or unapproved quota increase. |

A watchdog does not guarantee termination of uninterruptible I/O. Stop on unexpected pressure, lost responsiveness, permission or identity failure, thermal warning, unknown target, resource breach, unexpected timeout, or evidence disclosure. Do not extend a cap to force completion. Escalate unresolved process/device problems to the owner. No universal health threshold or temperature number applies across workloads and hardware. If safe thermal limits or headroom are unknown, skip load experiments. For approved Tier D work record original state, snapshot/console, change plan, owner, rollback and independent validation. If an action cannot be safely reversed, do not perform it for training.

### 9.3 Resource efficiency and trade-offs

Evaluate useful completed work, errors and latency alongside resource demand. Higher utilization can be useful or harmful; higher throughput can increase queueing, memory use or tail latency. Finer monitoring improves temporal detail but may perturb the workload. More training workers may increase memory and disk contention. A lower elapsed time does not prove reduced cost unless the billing/entitlement boundary and correctness are comparable. Prefer local fixtures and existing equipment; document optional costs as estimates, never fabricate provider charges or savings.

## 10. Supporting documents and revision workflow

| Original module-root file | How and when to use |
|---|---|
| [README.md](README.md) | This central orientation, directory inventory, study path and progress/handoff guide; revisit each gate. |
| [command-cheat-sheet.md](command-cheat-sheet.md) | Recall command purpose, syntax, scope, units, privileges and safety; consult exact installed version before use. |
| [command-recall-and-troubleshooting-drills.md](command-recall-and-troubleshooting-drills.md) | Practice selecting tools and interpreting evidence without copying answers; repeat changed synthetic scenarios independently. |
| [learning-notes.md](learning-notes.md) | Maintain concept explanations, predictions, actual/labeled alternative evidence, mistakes, revisions and remediation. |
| [mastery-assessment.md](mastery-assessment.md) | Complete conceptual, practical and independent diagnostic gates; verify authorization and acceptance before final defense. |
| [practice-questions.md](practice-questions.md) | Closed-book formative questions across all topics, calculations, diagnostics and safety; check after attempting. |

Do not confuse file generation with learner completion. For a linked file not yet present in your working copy, consult the curriculum roadmap for intended scope and obtain the actual lesson/lab/assessment before claiming its content or completion. The original file paths are not placeholders to rename. This guide does not supply answers to future independent assessments. Use your existing stage tracker rather than creating a competing curriculum record.

## 11. Module-level mastery and progression

The following G0–G13 are the roadmap's proposed module checkpoints; they do not replace Stage 00 G1–G8. The final `mastery-assessment.md` defines the detailed assessment when available. Safety, privacy, evidence integrity and critical project acceptance are vetoes regardless of any score. An optional physical GPU gap is not a requirement to buy hardware. Required live or independent evidence missing means pending, not pass.

| Gate | Required evidence and blocking condition |
|---|---|
| G0 admission | Stage 00 gates, upstream diagnostic, ordinary-user scope, versions, limits, recovery; unknown permission/recovery → no live work. |
| G1 SC01 | Explain resource model/load vs CPU, baseline and three rate calculations; incorrect scope/units → remediate. |
| G2 SC02 | Owned PID/tree, TERM and wait, scheduling reasoning; unsafe target or signal → veto. |
| G3 SC03 | Topology, memory and interval report, per-core/process interpretation; optional sysstat missing explicitly marked. |
| G4 SC04 | Capacity, descriptor lifecycle and I/O interpretation; disk filling or arbitrary truncation → veto. |
| G5 SC05 | Hardware visibility, kernel/thermal/SMART reasoning and escalation; unsupported diagnosis or mutation → stop. |
| G6 SC06 | Real/user/sys, trace errno, IPC/NUMA and overhead; restricted live trace/perf pending where required. |
| G7 SC07 | Quota/PSI fixture and accessible scope mapping; missing fields explicit; no controller changes. |
| G8 SC08 | Vendor definitions, memory occupancy, sampling and compatibility; physical GPU optional, conceptual interpretation mandatory. |
| G9 SC09 | Resource hypotheses, OOM/disk/load/zombie cases; single-metric causal claim or unsafe exhaustion → remediate/veto. |
| G10 SC10 | Owned path/permission correction, loopback health and service evidence; no production restart. |
| G11 SC11 | Fixed-work comparison and latency/rate/error arithmetic; proxy not model benchmark; validate output. |
| G12 SC12 | Bounded benchmark plan, incident timeline and independent recovery check; no execution if VM/owner/budget absent. |
| G13 integration | Eight lab records, all three projects, mandatory acceptance tests, cleanup, independent rerun and defense; required pending evidence blocks unconditional mastery. |

The roadmap proposes 25% each for theory/arithmetic, command and metric interpretation, labs/evidence, and projects/diagnostic defense, with ≥80% overall and ≥70% per section. These are proposed study thresholds, not an original immutable scoring contract. The final assessment document must explicitly resolve their use. Neither they nor Project 02's separate proposed 80/100 rubric override mandatory gates. See [Projects/project-acceptance-criteria.md](Projects/project-acceptance-criteria.md) for the project decision procedure. No scoring rule is imposed on Projects 01/03 here.

### 11.1 Independent assessment method

1. Attempt theory and calculations without looking at worked answers; explain each denominator and scope.
2. Demonstrate a permitted task independently, select tools from local help, predict outputs, and justify why they are safe.
3. Diagnose an unseen synthetic case with at least two plausible explanations. Collect scoped evidence, select a discriminating test, distinguish confirmed cause from uncertainty, and plan minimal correction/rollback.
4. Independently verify correctness, health, performance and cleanup; retain both failure and success evidence. Use fresh fixtures and assessor-controlled checks rather than rehearsing a supplied answer. Start technical defense without AI assistance; later review any AI-generated claims against execution evidence.
5. Review against required gates, correct identified weaknesses and repeat a fresh test. If a live capability cannot be safely assessed, record conceptual-only and pending required live work separately.

### 11.2 Progress worksheet (copy to private stage tracker)

| Block / gate | Prerequisites | Conceptual outcome | Live outcome / scope | Evidence IDs | Blocker, remediation and next check | Reviewer/date |
|---|---|---|---|---|---|---|
| G0 | | | | | | |
| SC / Lab / Project ID | | | | | | |
| G13 | | | | | | |

Permitted outcome labels: PASS, FAIL, PENDING/BLOCKED, CONCEPTUAL-ONLY, N/A for explicitly optional requirements with justification. Unknown admission is not PASS. Track file-design/freeze state separately from learning, practical verification, project acceptance and capstone readiness. A generated or reviewed file is not an observed learner result.

## 12. Capstone and downstream engineering handoff

The next module is `06-Integrated-Capstone-and-Linux-Readiness/`. Export sanitized accepted artifacts, evidence manifests, limitations, runbooks and remediation records. Preserve exact origin, versions, scope and acceptance state. The following paths are relative to this module and point to the original curriculum destinations; obtain the actual files before assessment.

| Capstone file | Reuse or verification |
|---|---|
| [01-end-to-end-linux-data-to-ai-workload-operations.md](../06-Integrated-Capstone-and-Linux-Readiness/SC01-Integrated-Capstone-Projects-and-Evidence/01-end-to-end-linux-data-to-ai-workload-operations.md) | Monitoring toolkit, workload timings, validated outputs. |
| [02-multi-host-troubleshooting-and-recovery-simulation.md](../06-Integrated-Capstone-and-Linux-Readiness/SC01-Integrated-Capstone-Projects-and-Evidence/02-multi-host-troubleshooting-and-recovery-simulation.md) | Incident timeline and recovery ledger; no real remote authority implied. |
| [07-capstone-acceptance-rubric.md](../06-Integrated-Capstone-and-Linux-Readiness/SC01-Integrated-Capstone-Projects-and-Evidence/07-capstone-acceptance-rubric.md) | Independent integrated acceptance. |
| [08-portfolio-evidence-and-runbook-template.md](../06-Integrated-Capstone-and-Linux-Readiness/SC01-Integrated-Capstone-Projects-and-Evidence/08-portfolio-evidence-and-runbook-template.md) | Evidence classification, reproducibility, sanitized runbooks. |
| [03-command-line-practical-examination.md](../06-Integrated-Capstone-and-Linux-Readiness/SC02-Practical-Examinations-and-Incident-Assessment/03-command-line-practical-examination.md) | Independent command selection and safe use. |
| [04-bash-scripting-practical-examination.md](../06-Integrated-Capstone-and-Linux-Readiness/SC02-Practical-Examinations-and-Incident-Assessment/04-bash-scripting-practical-examination.md) | Independent shell implementation and error handling. |
| [05-incident-diagnosis-and-evidence-review.md](../06-Integrated-Capstone-and-Linux-Readiness/SC02-Practical-Examinations-and-Incident-Assessment/05-incident-diagnosis-and-evidence-review.md) | Competing hypotheses and independent diagnosis. |
| [06-engineering-role-readiness-checklist.md](../06-Integrated-Capstone-and-Linux-Readiness/SC03-Engineering-Readiness-and-Stage-Transition/06-engineering-role-readiness-checklist.md) | Role-specific gaps and evidence of capability. |
| [09-next-stage-transition-and-revision-plan.md](../06-Integrated-Capstone-and-Linux-Readiness/SC03-Engineering-Readiness-and-Stage-Transition/09-next-stage-transition-and-revision-plan.md) | Remediation and readiness decisions. |
| [Module 06 README](../06-Integrated-Capstone-and-Linux-Readiness/README.md) | Integrated capstone navigation. |
| Subsequent original discipline | What to reuse; depth deferred |
|---|---|
| `02-Python Programming & DSA/` | Timing, correctness, errors, bounded execution; advanced coding and algorithms belong there. |
| `03-Data Engineering & Architecture/` | Data movement, I/O, pipeline progress and validation; distributed pipelines belong there. |
| `04-DevOps/` | Host monitoring, incident evidence and rollback; SRE, platform, CI/CD and fleet-level operations belong there. |
| `05-Machine Learning Foundation/` | Training/inference resource context and reproducibility; actual ML/DL and MLOps belong there. |
| `06-Machine Learning Specialization/` | Bottleneck methodology and accelerator awareness; deep optimization and specialized ML systems belong there. |
| `07-Backend & Distributed Systems/` | Service latency, throughput, socket/health and failure-layer reasoning; distributed architecture belongs there. |
| `08-Full Stack AI Engineering/` | Application health and user-facing performance evidence; full-stack product construction belongs there. |
| `09-Cloud AI Services for Enterprise/` | Resource entitlement, visibility, costs and recovery; managed cloud services and governance belong there. |
| `10-Solution Engineering and Customer Delivery/` | Scoped evidence and technical acceptance; customer delivery and production signoff belong there. |
| `11-AI Product & Business Strategy/` | Useful-work/cost comparisons and uncertainty; commercial economics and product validation belong there. |
| `12-Shipped Projects Portfolio/` | Reproducible, truthful artifacts; independently verified release maturity belongs there. |
| `13-Agentic Workflow Integration Supplement/` | Bounded workflow operation, safe changes and incident evidence; enterprise agentic integration belongs there. |
| `14-AI-Assisted Software Engineering & Coding Agent Workflows/` | Independent verification, safe command execution and review of generated claims; professional coding-agent workflows belong there. |

The later disciplines need different depths of Linux skill; this module is a foundation, not a universal mandatory sequence through every specialization. Before claiming capstone readiness, check all required upstream, module and project gates, obtain independent review, and preserve outstanding blockers. Do not infer that generated learning documents or synthetic tests establish production competence.
