# Laboratory navigation and usage guide — Linux Performance Monitoring and Troubleshooting

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `05-Linux-Performance-Monitoring-and-Troubleshooting/`  
**Directory:** `Labs/`  
**Scheduled file:** 55/66 — `README.md`

## 1. Purpose, learning outcomes and scope

Use this guide before, during and after every laboratory. It is the navigation, admission and evidence index for eight progressive exercises, not a ninth lab, a new tool installation procedure, a production runbook, or proof of learner mastery. The eight individual laboratory files are authoritative for their detailed procedures and additional limits. This index never expands an authorization granted elsewhere. If requirements conflict or an exact fixture is missing, stop the affected live activity, ask the lab owner to resolve the discrepancy, and use the corresponding analytical alternative. Do not modify the source curriculum to store learner evidence.

You will progress from reading system baselines to explaining measured bottlenecks, inspecting owned process and file lifecycles, correlating diagnostic traces, interpreting accelerator metrics, investigating a private service, and defending an incident remediation with independent evidence. The central skill is to link useful workload progress to resource observations, distinguish evidence from explanations, and verify correction without causing harm. For AI engineering, these skills transfer to dataset preprocessing, training stalls, model-server readiness, inference latency and infrastructure efficiency. This module does not require model training, GPU programming, production incident authority, a paid API or a GPU purchase.

By the end, independently demonstrate that you can:

- Select the appropriate scope, denominator, units, observation interval and workload contract, and build a repeatable baseline.
- Compare fixed work against resource activity, state competing bottleneck hypotheses and select discriminating tests.
- Inspect a process tree, select only an owned fresh child, collect completion status, verify resource release and preserve data.
- Distinguish filesystem capacity, inode count, open file references and descriptor limits without exhausting resources.
- Correlate selected system-call failures with application/log evidence and recognize observer overhead.
- Distinguish GPU activity, memory activity, occupancy and progress; identify driver/runtime/tool visibility gaps and unsupported metrics.
- Diagnose service and socket failures by layer, restore an approved synthetic fixture and independently validate both positive and negative responses.
- Build an incident timeline, evaluate competing causes, compare equivalent before/after work, verify rollback/restoration and produce a blameless postmortem with accountable actions.

**Entry gate:** reuse Stage 0 computer architecture, operating systems, storage, networking, security, virtualization and measurement foundations. Complete applicable Stage 1 Module 00 authorization/workspace requirements and Modules 01–04 prerequisites: Bash quoting, expansions, foreground/background jobs, exit statuses, safe paths, permissions, package provenance, filesystem limits, services and backup/restore, text/TSV/JSONL processing, checksums, networking and loopback health checks. Do not assume completing a lesson document proves these skills. Check the exact lesson prerequisite table of each lab; if unable to explain its concepts or perform its safe prerequisites independently, return to those lessons before the live activity. No Python programming or ML framework course is introduced here; supplied small helpers are treated as inspectable tools, with manual alternatives where stated.

## 2. Complete inventory and recommended sequence

The original `Labs/` directory contains exactly eight exercises and this README. Read the module roadmap §4 laboratory contract and §7 laboratory learning roadmap before each lab. The execution order is 01 → 02 → 03 → 04 → 05 → 06 → 07 → 08; each stage reuses earlier evidence. Complete guided tasks first; independently replay with a changed synthetic input only after review. Do not advance live simply because an earlier file was generated or an offline exercise was completed. A blocked live prerequisite may allow later offline study, but cannot be silently waived for a later live gate. Do not start projects automatically.

```text
Labs/
├── 01-collect-cpu-memory-disk-and-network-baseline.md
├── 02-identify-cpu-bound-vs-io-bound-synthetic-workloads.md
├── 03-process-tree-signals-and-graceful-job-cleanup.md
├── 04-investigate-file-descriptor-and-disk-capacity-issues-in-sandbox.md
├── 05-trace-owned-process-and-correlate-log-events.md
├── 06-sample-gpu-utilization-and-memory-or-use-recorded-metrics.md
├── 07-troubleshoot-failed-service-and-port-conflict.md
├── 08-build-incident-timeline-and-validate-remediation.md
└── README.md
```

| Order | Laboratory | Primary skill |
|---:|---|---|
| 01 | [Collect CPU, Memory, Disk, and Network Baseline](01-collect-cpu-memory-disk-and-network-baseline.md) | Baseline |
| 02 | [Identify CPU-Bound vs. I/O-Bound Synthetic Workloads](02-identify-cpu-bound-vs-io-bound-synthetic-workloads.md) | Workload signatures |
| 03 | [Process Tree, Signals, and Graceful Job Cleanup](03-process-tree-signals-and-graceful-job-cleanup.md) | Process lifecycle |
| 04 | [Investigate File Descriptor and Disk Capacity Issues in Sandbox](04-investigate-file-descriptor-and-disk-capacity-issues-in-sandbox.md) | File/FD lifecycle |
| 05 | [Trace Owned Process and Correlate Log Events](05-trace-owned-process-and-correlate-log-events.md) | Trace and logs |
| 06 | [Sample GPU Utilization and Memory or Use Recorded Metrics](06-sample-gpu-utilization-and-memory-or-use-recorded-metrics.md) | GPU sampling |
| 07 | [Troubleshoot Failed Service and Port Conflict](07-troubleshoot-failed-service-and-port-conflict.md) | Service and ports |
| 08 | [Build Incident Timeline and Validate Remediation](08-build-incident-timeline-and-validate-remediation.md) | Incident integration |

### 2.1 How the labs build on each other

```text
01 Baseline and evidence contract
  -> 02 Fixed-work comparison and bottleneck hypotheses
  -> 03 Owned process identity, TERM and reaping
  -> 04 File/descriptor lifecycle and capacity
  -> 05 Scoped trace/log correlation and overhead
  -> 06 Accelerator or offline metric analysis
  -> 07 Private socket/service investigation and recovery
  -> 08 Integrated incident report, rollback and postmortem
      -> project work only after applicable lab gates and approval
```

Lab 01 provides the scope and comparison contract; 02 adds controlled workload reasoning; 03 and 04 establish safe resource ownership and cleanup; 05 adds causal evidence at syscall level; 06 adds hardware-dependent visibility and the distinction between analysis and operation; 07 combines the execution and network layers; 08 integrates the evidence rather than rerunning every load experiment. A valid alternate route is retained as a distinct competency, not substituted for missing live evidence.

## 3. Per-lab navigation, prerequisites, tools and acceptance

The numbered lesson links below include the roadmap's prerequisite ranges plus relevant additional references in the lab files. Where a linked lesson has not been placed locally yet, obtain the original file and satisfy its prerequisite before proceeding; a planned path is not evidence of access or mastery. Review each lab's own prerequisite table for the full set of upstream dependencies. Tool lists are navigation summaries, not commands to install or execute in bulk. Read the lab's exact commands, limits and stop conditions.

### 3.1 [Lab 01 — Collect CPU, Memory, Disk, and Network Baseline](01-collect-cpu-memory-disk-and-network-baseline.md)

**Theory navigation:** [01 — resource model cpu memory storage network and accelerators](../SC01-Performance-Fundamentals-and-System-Baselines/01-resource-model-cpu-memory-storage-network-and-accelerators.md), [02 — measurement baselines units sampling and observer overhead](../SC01-Performance-Fundamentals-and-System-Baselines/02-measurement-baselines-units-sampling-and-observer-overhead.md), [03 — uptime w load average and linux pressure](../SC01-Performance-Fundamentals-and-System-Baselines/03-uptime-w-load-average-and-linux-pressure.md), [04 — ps process tree pstree and process states](../SC02-Process-Inspection-Signals-and-Scheduling/04-ps-process-tree-pstree-and-process-states.md), [05 — pgrep pkill kill signals and graceful termination](../SC02-Process-Inspection-Signals-and-Scheduling/05-pgrep-pkill-kill-signals-and-graceful-termination.md), [06 — top htop and per process resource observation](../SC02-Process-Inspection-Signals-and-Scheduling/06-top-htop-and-per-process-resource-observation.md), [07 — nice renice and cpu scheduling priority](../SC02-Process-Inspection-Signals-and-Scheduling/07-nice-renice-and-cpu-scheduling-priority.md), [08 — lscpu nproc and cpu topology](../SC03-CPU-Memory-and-System-Activity-Monitoring/08-lscpu-nproc-and-cpu-topology.md), [09 — proc cpuinfo meminfo and process status](../SC03-CPU-Memory-and-System-Activity-Monitoring/09-proc-cpuinfo-meminfo-and-process-status.md), [10 — free available memory page cache and swap](../SC03-CPU-Memory-and-System-Activity-Monitoring/10-free-available-memory-page-cache-and-swap.md), [11 — vmstat memory paging run queue and io wait](../SC03-CPU-Memory-and-System-Activity-Monitoring/11-vmstat-memory-paging-run-queue-and-io-wait.md), [12 — pidstat per process cpu memory and io](../SC03-CPU-Memory-and-System-Activity-Monitoring/12-pidstat-per-process-cpu-memory-and-io.md), [13 — mpstat per core utilization and cpu imbalance](../SC03-CPU-Memory-and-System-Activity-Monitoring/13-mpstat-per-core-utilization-and-cpu-imbalance.md), [14 — sar system activity and historical metrics](../SC03-CPU-Memory-and-System-Activity-Monitoring/14-sar-system-activity-and-historical-metrics.md), [15 — iostat device latency utilization and throughput](../SC04-Storage-IO-Open-Files-and-File-Descriptors/15-iostat-device-latency-utilization-and-throughput.md), [17 — lsblk lspci lsusb and hardware inventory](../SC05-Hardware-Inventory-Kernel-Errors-and-Device-Health/17-lsblk-lspci-lsusb-and-hardware-inventory.md), [21 — time real user system and repeatable measurements](../SC06-System-Call-Tracing-Profiling-and-NUMA/21-time-real-user-system-and-repeatable-measurements.md), [24 — cgroup resource limits cpu memory and oom events](../SC07-Resource-Limits-and-Pressure-Monitoring/24-cgroup-resource-limits-cpu-memory-and-oom-events.md), [25 — proc pressure cpu memory io and pressure stall information](../SC07-Resource-Limits-and-Pressure-Monitoring/25-proc-pressure-cpu-memory-io-and-pressure-stall-information.md).

**Admission:** A; private read-only observation, plus approved tiny checksum overhead test. **Tools:** Bash, date, lscpu, nproc, free, vmstat, df, lsblk, findmnt, ip, ps, uptime, awk, sha256sum; optional iostat, mpstat, PSI.

**Guided workflow and workload:** Three bounded baseline trials; actual elapsed counter pair; matched observer-overhead task; Fixture A when needed.

**Evidence package:** Baseline manifest, raw command/status records, sanitized baseline.tsv, rate calculation, overhead note, replay and cleanup.

**Independent acceptance focus:** Recompute a counter rate; compare three trials and validate schema. Optional live metrics stay pending.

### 3.2 [Lab 02 — Identify CPU-Bound vs. I/O-Bound Synthetic Workloads](02-identify-cpu-bound-vs-io-bound-synthetic-workloads.md)

**Theory navigation:** [01 — resource model cpu memory storage network and accelerators](../SC01-Performance-Fundamentals-and-System-Baselines/01-resource-model-cpu-memory-storage-network-and-accelerators.md), [02 — measurement baselines units sampling and observer overhead](../SC01-Performance-Fundamentals-and-System-Baselines/02-measurement-baselines-units-sampling-and-observer-overhead.md), [03 — uptime w load average and linux pressure](../SC01-Performance-Fundamentals-and-System-Baselines/03-uptime-w-load-average-and-linux-pressure.md), [04 — ps process tree pstree and process states](../SC02-Process-Inspection-Signals-and-Scheduling/04-ps-process-tree-pstree-and-process-states.md), [05 — pgrep pkill kill signals and graceful termination](../SC02-Process-Inspection-Signals-and-Scheduling/05-pgrep-pkill-kill-signals-and-graceful-termination.md), [06 — top htop and per process resource observation](../SC02-Process-Inspection-Signals-and-Scheduling/06-top-htop-and-per-process-resource-observation.md), [07 — nice renice and cpu scheduling priority](../SC02-Process-Inspection-Signals-and-Scheduling/07-nice-renice-and-cpu-scheduling-priority.md), [08 — lscpu nproc and cpu topology](../SC03-CPU-Memory-and-System-Activity-Monitoring/08-lscpu-nproc-and-cpu-topology.md), [09 — proc cpuinfo meminfo and process status](../SC03-CPU-Memory-and-System-Activity-Monitoring/09-proc-cpuinfo-meminfo-and-process-status.md), [10 — free available memory page cache and swap](../SC03-CPU-Memory-and-System-Activity-Monitoring/10-free-available-memory-page-cache-and-swap.md), [11 — vmstat memory paging run queue and io wait](../SC03-CPU-Memory-and-System-Activity-Monitoring/11-vmstat-memory-paging-run-queue-and-io-wait.md), [12 — pidstat per process cpu memory and io](../SC03-CPU-Memory-and-System-Activity-Monitoring/12-pidstat-per-process-cpu-memory-and-io.md), [13 — mpstat per core utilization and cpu imbalance](../SC03-CPU-Memory-and-System-Activity-Monitoring/13-mpstat-per-core-utilization-and-cpu-imbalance.md), [14 — sar system activity and historical metrics](../SC03-CPU-Memory-and-System-Activity-Monitoring/14-sar-system-activity-and-historical-metrics.md), [15 — iostat device latency utilization and throughput](../SC04-Storage-IO-Open-Files-and-File-Descriptors/15-iostat-device-latency-utilization-and-throughput.md), [16 — iotop and per process disk io](../SC04-Storage-IO-Open-Files-and-File-Descriptors/16-iotop-and-per-process-disk-io.md), [21 — time real user system and repeatable measurements](../SC06-System-Call-Tracing-Profiling-and-NUMA/21-time-real-user-system-and-repeatable-measurements.md), [24 — cgroup resource limits cpu memory and oom events](../SC07-Resource-Limits-and-Pressure-Monitoring/24-cgroup-resource-limits-cpu-memory-and-oom-events.md), [25 — proc pressure cpu memory io and pressure stall information](../SC07-Resource-Limits-and-Pressure-Monitoring/25-proc-pressure-cpu-memory-io-and-pressure-stall-information.md), [34 — cpu bound memory bound io bound and network bound workloads](../SC09-Resource-Bottlenecks-and-Process-Failure-Diagnosis/34-cpu-bound-memory-bound-io-bound-and-network-bound-workloads.md), [42 — training job slowdown gpu starvation and data loading bottlenecks](../SC11-ML-Training-and-AI-Inference-Performance/42-training-job-slowdown-gpu-starvation-and-data-loading-bottlenecks.md), [44 — controlled benchmarking with fio and stress ng awareness](../SC12-Controlled-Benchmarking-Incident-Response-and-Recovery/44-controlled-benchmarking-with-fio-and-stress-ng-awareness.md).

**Admission:** B; admitted disposable VM. **Tools:** Bash time, sha256sum, cmp, vmstat, awk; optional pidstat/iostat.

**Guided workflow and workload:** Eight fixed checksum records; 250 ms versus 100 ms pacing; optional 1 MiB buffered file, no cache drop; Fixture A.

**Evidence package:** Workload manifest, timing and resource comparison, hashes, two hypotheses, replay and cleanup.

**Independent acceptance focus:** Same output and record count, independently calculated progress and CPU-time ratio; actual disk bottleneck may remain pending.

### 3.3 [Lab 03 — Process Tree, Signals, and Graceful Job Cleanup](03-process-tree-signals-and-graceful-job-cleanup.md)

**Theory navigation:** [04 — ps process tree pstree and process states](../SC02-Process-Inspection-Signals-and-Scheduling/04-ps-process-tree-pstree-and-process-states.md), [05 — pgrep pkill kill signals and graceful termination](../SC02-Process-Inspection-Signals-and-Scheduling/05-pgrep-pkill-kill-signals-and-graceful-termination.md), [06 — top htop and per process resource observation](../SC02-Process-Inspection-Signals-and-Scheduling/06-top-htop-and-per-process-resource-observation.md), [07 — nice renice and cpu scheduling priority](../SC02-Process-Inspection-Signals-and-Scheduling/07-nice-renice-and-cpu-scheduling-priority.md), [09 — proc cpuinfo meminfo and process status](../SC03-CPU-Memory-and-System-Activity-Monitoring/09-proc-cpuinfo-meminfo-and-process-status.md), [19 — proc pid fd and file descriptor exhaustion](../SC04-Storage-IO-Open-Files-and-File-Descriptors/19-proc-pid-fd-and-file-descriptor-exhaustion.md), [24 — cgroup resource limits cpu memory and oom events](../SC07-Resource-Limits-and-Pressure-Monitoring/24-cgroup-resource-limits-cpu-memory-and-oom-events.md), [37 — high load low cpu and blocked io diagnosis](../SC09-Resource-Bottlenecks-and-Process-Failure-Diagnosis/37-high-load-low-cpu-and-blocked-io-diagnosis.md), [38 — stuck processes zombies orphans and signal diagnosis](../SC09-Resource-Bottlenecks-and-Process-Failure-Diagnosis/38-stuck-processes-zombies-orphans-and-signal-diagnosis.md), [45 — incident triage hypothesis evidence and root cause analysis](../SC12-Controlled-Benchmarking-Incident-Response-and-Recovery/45-incident-triage-hypothesis-evidence-and-root-cause-analysis.md), [46 — safe remediation rollback verification and postmortems](../SC12-Controlled-Benchmarking-Incident-Response-and-Recovery/46-safe-remediation-rollback-verification-and-postmortems.md).

**Admission:** B; dedicated ordinary-user Bash shell in disposable VM. **Tools:** sleep, ps, pstree, pgrep, jobs, kill, wait, stat/procfs; optional nice/renice, trap.

**Guided workflow and workload:** One sleep 8 child, precise identity; one TERM; fresh natural completion; optional handler and niceness.

**Evidence package:** Sanitized process tree, identity/selection and wait transcript, job ledger, cleanup record.

**Independent acceptance focus:** New child replay; prove delivery, termination, reaping separately. Simulated Z/S/D rows do not prove live process control.

### 3.4 [Lab 04 — Investigate File Descriptor and Disk Capacity Issues in Sandbox](04-investigate-file-descriptor-and-disk-capacity-issues-in-sandbox.md)

**Theory navigation:** [15 — iostat device latency utilization and throughput](../SC04-Storage-IO-Open-Files-and-File-Descriptors/15-iostat-device-latency-utilization-and-throughput.md), [18 — lsof open files deleted files and descriptors](../SC04-Storage-IO-Open-Files-and-File-Descriptors/18-lsof-open-files-deleted-files-and-descriptors.md), [19 — proc pid fd and file descriptor exhaustion](../SC04-Storage-IO-Open-Files-and-File-Descriptors/19-proc-pid-fd-and-file-descriptor-exhaustion.md), [36 — disk full inode full and deleted open file incidents](../SC09-Resource-Bottlenecks-and-Process-Failure-Diagnosis/36-disk-full-inode-full-and-deleted-open-file-incidents.md), [45 — incident triage hypothesis evidence and root cause analysis](../SC12-Controlled-Benchmarking-Incident-Response-and-Recovery/45-incident-triage-hypothesis-evidence-and-root-cause-analysis.md), [46 — safe remediation rollback verification and postmortems](../SC12-Controlled-Benchmarking-Incident-Response-and-Recovery/46-safe-remediation-rollback-verification-and-postmortems.md).

**Admission:** B; approved local ext4/XFS disposable VM. **Tools:** df, du, findmnt, stat, readlink, Bash ulimit, cmp, sha256sum, awk; optional lsof.

**Guided workflow and workload:** Eight-byte file, FD 9, unlink and close; child-only soft limit 32 if permitted; no actual exhaustion.

**Evidence package:** Capacity snapshot, lifecycle evidence, input hash, limits, simulated error branches, cleanup.

**Independent acceptance focus:** Same device/inode, retained bytes, closed descriptor, unchanged parent limit; no guaranteed measurable df change.

### 3.5 [Lab 05 — Trace Owned Process and Correlate Log Events](05-trace-owned-process-and-correlate-log-events.md)

**Theory navigation:** [20 — strace system call tracing on owned processes](../SC06-System-Call-Tracing-Profiling-and-NUMA/20-strace-system-call-tracing-on-owned-processes.md), [21 — time real user system and repeatable measurements](../SC06-System-Call-Tracing-Profiling-and-NUMA/21-time-real-user-system-and-repeatable-measurements.md), [22 — perf stat and hardware counter awareness](../SC06-System-Call-Tracing-Profiling-and-NUMA/22-perf-stat-and-hardware-counter-awareness.md), [26 — dmesg journalctl kernel and hardware errors](../SC05-Hardware-Inventory-Kernel-Errors-and-Device-Health/26-dmesg-journalctl-kernel-and-hardware-errors.md), [39 — permission denied path not found and executable errors](../SC10-Application-Network-and-Service-Troubleshooting/39-permission-denied-path-not-found-and-executable-errors.md), [41 — systemd failed service and log correlated troubleshooting](../SC10-Application-Network-and-Service-Troubleshooting/41-systemd-failed-service-and-log-correlated-troubleshooting.md), [45 — incident triage hypothesis evidence and root cause analysis](../SC12-Controlled-Benchmarking-Incident-Response-and-Recovery/45-incident-triage-hypothesis-evidence-and-root-cause-analysis.md), [46 — safe remediation rollback verification and postmortems](../SC12-Controlled-Benchmarking-Incident-Response-and-Recovery/46-safe-remediation-rollback-verification-and-postmortems.md).

**Admission:** C; launch-only owned target, permission already granted. **Tools:** strace, timeout, cat, time, date, grep, awk, cmp, sha256sum; bounded authorized log export.

**Guided workflow and workload:** Absent versus existing synthetic path, 30-byte input, three matched trace/untrace pairs; Fixture C fallback.

**Evidence package:** Selected private trace, run/status logs, timeline, overhead note, positive and negative checks, manifest.

**Independent acceptance focus:** Confirm syscall/error and exact file bytes independently; no attachment or policy workaround.

### 3.6 [Lab 06 — Sample GPU Utilization and Memory or Use Recorded Metrics](06-sample-gpu-utilization-and-memory-or-use-recorded-metrics.md)

**Theory navigation:** [17 — lsblk lspci lsusb and hardware inventory](../SC05-Hardware-Inventory-Kernel-Errors-and-Device-Health/17-lsblk-lspci-lsusb-and-hardware-inventory.md), [24 — cgroup resource limits cpu memory and oom events](../SC07-Resource-Limits-and-Pressure-Monitoring/24-cgroup-resource-limits-cpu-memory-and-oom-events.md), [25 — proc pressure cpu memory io and pressure stall information](../SC07-Resource-Limits-and-Pressure-Monitoring/25-proc-pressure-cpu-memory-io-and-pressure-stall-information.md), [26 — dmesg journalctl kernel and hardware errors](../SC05-Hardware-Inventory-Kernel-Errors-and-Device-Health/26-dmesg-journalctl-kernel-and-hardware-errors.md), [27 — sensors temperature and thermal throttling awareness](../SC05-Hardware-Inventory-Kernel-Errors-and-Device-Health/27-sensors-temperature-and-thermal-throttling-awareness.md), [28 — smartctl nvme smart log and drive health awareness](../SC05-Hardware-Inventory-Kernel-Errors-and-Device-Health/28-smartctl-nvme-smart-log-and-drive-health-awareness.md), [29 — nvidia smi gpu inventory utilization memory and temperature](../SC08-GPU-Monitoring-and-Accelerator-Compatibility/29-nvidia-smi-gpu-inventory-utilization-memory-and-temperature.md), [30 — nvidia smi processes query gpu and sampling](../SC08-GPU-Monitoring-and-Accelerator-Compatibility/30-nvidia-smi-processes-query-gpu-and-sampling.md), [31 — nvidia smi topology and gpu interconnect awareness](../SC08-GPU-Monitoring-and-Accelerator-Compatibility/31-nvidia-smi-topology-and-gpu-interconnect-awareness.md), [32 — rocm smi amd smi and vendor specific gpu tool awareness](../SC08-GPU-Monitoring-and-Accelerator-Compatibility/32-rocm-smi-amd-smi-and-vendor-specific-gpu-tool-awareness.md), [33 — gpu driver runtime compatibility and device visibility](../SC08-GPU-Monitoring-and-Accelerator-Compatibility/33-gpu-driver-runtime-compatibility-and-device-visibility.md), [42 — training job slowdown gpu starvation and data loading bottlenecks](../SC11-ML-Training-and-AI-Inference-Performance/42-training-job-slowdown-gpu-starvation-and-data-loading-bottlenecks.md), [43 — inference latency throughput and resource saturation basics](../SC11-ML-Training-and-AI-Inference-Performance/43-inference-latency-throughput-and-resource-saturation-basics.md), [45 — incident triage hypothesis evidence and root cause analysis](../SC12-Controlled-Benchmarking-Incident-Response-and-Recovery/45-incident-triage-hypothesis-evidence-and-root-cause-analysis.md).

**Admission:** C; one authorized GPU or offline path. **Tools:** nvidia-smi OR amd-smi/rocm-smi; host free/vmstat, awk and SHA-256; paper alternative.

**Guided workflow and workload:** Three bounded one-shot samples (up to five only if explicitly approved); no GPU workload; verified recorded data or simulated Fixture D.

**Evidence package:** Sample table, host context, topology sketch, compatibility record, valid-count math, limitations.

**Independent acceptance focus:** Recalculate occupancy and means; distinguish activity from progress; live NVIDIA/AMD competency separate.

### 3.7 [Lab 07 — Troubleshoot Failed Service and Port Conflict](07-troubleshoot-failed-service-and-port-conflict.md)

**Theory navigation:** [39 — permission denied path not found and executable errors](../SC10-Application-Network-and-Service-Troubleshooting/39-permission-denied-path-not-found-and-executable-errors.md), [40 — port conflicts dns failures and connection timeouts](../SC10-Application-Network-and-Service-Troubleshooting/40-port-conflicts-dns-failures-and-connection-timeouts.md), [41 — systemd failed service and log correlated troubleshooting](../SC10-Application-Network-and-Service-Troubleshooting/41-systemd-failed-service-and-log-correlated-troubleshooting.md), [45 — incident triage hypothesis evidence and root cause analysis](../SC12-Controlled-Benchmarking-Incident-Response-and-Recovery/45-incident-triage-hypothesis-evidence-and-root-cause-analysis.md), [46 — safe remediation rollback verification and postmortems](../SC12-Controlled-Benchmarking-Incident-Response-and-Recovery/46-safe-remediation-rollback-verification-and-postmortems.md).

**Admission:** B loopback or D approved systemd VM; O offline. **Tools:** ss, curl, jq, Python 3 supplied helper; D: systemctl, journalctl, systemd-analyze under owner procedure.

**Guided workflow and workload:** OS-assigned loopback port; owned second bind; at most five requests/run. D requires precreated lab-perf.service; Fixture C.

**Evidence package:** Socket/status/journal/client records, decision tree, timeline, change/rollback, exact JSON tests, restoration.

**Independent acceptance focus:** Verify original and replacement contracts, negatives and ownership; B and D live gates are separate.

### 3.8 [Lab 08 — Build Incident Timeline and Validate Remediation](08-build-incident-timeline-and-validate-remediation.md)

**Theory navigation:** [34 — cpu bound memory bound io bound and network bound workloads](../SC09-Resource-Bottlenecks-and-Process-Failure-Diagnosis/34-cpu-bound-memory-bound-io-bound-and-network-bound-workloads.md), [35 — out of memory swap thrashing and memory leak symptoms](../SC09-Resource-Bottlenecks-and-Process-Failure-Diagnosis/35-out-of-memory-swap-thrashing-and-memory-leak-symptoms.md), [36 — disk full inode full and deleted open file incidents](../SC09-Resource-Bottlenecks-and-Process-Failure-Diagnosis/36-disk-full-inode-full-and-deleted-open-file-incidents.md), [37 — high load low cpu and blocked io diagnosis](../SC09-Resource-Bottlenecks-and-Process-Failure-Diagnosis/37-high-load-low-cpu-and-blocked-io-diagnosis.md), [38 — stuck processes zombies orphans and signal diagnosis](../SC09-Resource-Bottlenecks-and-Process-Failure-Diagnosis/38-stuck-processes-zombies-orphans-and-signal-diagnosis.md), [39 — permission denied path not found and executable errors](../SC10-Application-Network-and-Service-Troubleshooting/39-permission-denied-path-not-found-and-executable-errors.md), [40 — port conflicts dns failures and connection timeouts](../SC10-Application-Network-and-Service-Troubleshooting/40-port-conflicts-dns-failures-and-connection-timeouts.md), [41 — systemd failed service and log correlated troubleshooting](../SC10-Application-Network-and-Service-Troubleshooting/41-systemd-failed-service-and-log-correlated-troubleshooting.md), [42 — training job slowdown gpu starvation and data loading bottlenecks](../SC11-ML-Training-and-AI-Inference-Performance/42-training-job-slowdown-gpu-starvation-and-data-loading-bottlenecks.md), [43 — inference latency throughput and resource saturation basics](../SC11-ML-Training-and-AI-Inference-Performance/43-inference-latency-throughput-and-resource-saturation-basics.md), [44 — controlled benchmarking with fio and stress ng awareness](../SC12-Controlled-Benchmarking-Incident-Response-and-Recovery/44-controlled-benchmarking-with-fio-and-stress-ng-awareness.md), [45 — incident triage hypothesis evidence and root cause analysis](../SC12-Controlled-Benchmarking-Incident-Response-and-Recovery/45-incident-triage-hypothesis-evidence-and-root-cause-analysis.md), [46 — safe remediation rollback verification and postmortems](../SC12-Controlled-Benchmarking-Incident-Response-and-Recovery/46-safe-remediation-rollback-verification-and-postmortems.md).

**Admission:** O offline, B or D via Lab 07 admission. **Tools:** date, Bash, awk/jq, optional Python 3 JSONL helper, SHA-256; same tools as admitted Lab 07 route.

**Guided workflow and workload:** Original separate C/E incidents, supplemental simulated datasets; no additional load; reuse admitted procedure.

**Evidence package:** Incident report, timeline, hypothesis matrix, change record, comparison, verification, postmortem, replay, manifest and cleanup.

**Independent acceptance focus:** Fresh changed-symptom replay, two independently recalculated metrics, negative control; live rollback and recovery separate from analytical pass.

## 4. Computing environments, tool inventory and route selection

### 4.1 Admission decision

Prefer an owner-authorized disposable local Ubuntu LTS VM, ordinary non-root user, private Linux-side workspace, adequate resources and an independent recovery console. A fresh directory alone is not a security boundary. A VM with shared folders, passed-through devices or connected production credentials may still be unsafe. Verify the actual environment and owner-defined limits before touching files, processes, sockets or devices.

| Environment | Permitted scope for this guide | Limitations and alternative |
|---|---|---|
| Disposable local VM | Tier A/B observations and synthetic tasks if admitted; C if existing access is authorized; D only with snapshot/console and change plan | Check installed versions, available resources, exact fixtures, namespace and ownership |
| Native Linux / WSL 2 | Approved read-only Tier A observations in private Linux-side workspace if the individual lab permits | Do not run intentional load, service mutation or hardware control on the primary machine; missing physical hardware or systemd is not a reason to weaken isolation |
| Container | Only explicitly approved scoped observations where a lab permits; otherwise offline | Host `/proc`, partial sysfs, masked PSI, restricted cgroups and missing systemd/device/PMU visibility; never equate container scope with host scope |
| Shared/remote system | No implicit authorization; only specifically admitted scope under Module 04 and individual lab | Do not run synthetic failures, trace other workloads, scan ports or collect other users' data |
| GPU-equipped private lab | Lab 06 read-only vendor observations only with one selected device and permission | No driver install, power/clock/fan/reset or actual training; fallback B1/B2 |
| No suitable Linux lab | Manual offline analysis and paper worksheet; optional approved local analysis shell | Live command/tool/cleanup gates remain PENDING/BLOCKED; no fabricated results |

Decision order: identify owner and exact target → confirm scope and environment → verify prerequisites, utility identity/version and permissions → verify headroom and safety caps → choose admitted live path or named offline route → record predicted outcomes and stop conditions → execute only the relevant lab. Do not use `sudo` to obtain missing observations. The owner-supervised Tier D procedure in Lab 07 is a separate authorization, not routine learner root access. Lab 08 reuses it rather than inventing new authority.

### 4.2 Utility and package families

| Family | Typical tools | Where needed / restrictions |
|---|---|---|
| Bash builtins and coreutils | `time`, `jobs`, `wait`, `trap`, `ulimit`, `date`, `id`, `mktemp`, `df`, `du`, `stat`, `readlink`, `cmp`, `sha256sum`, `timeout`, `nice`, `nproc`, `sleep`, `cat` | All; exact installed semantics, no inherited limit increase |
| procps / procps-ng and psmisc | `ps`, `pgrep`, `free`, `vmstat`, `uptime`, `pstree` (psmisc) | 01–03, 06–08; selected scope; no broad termination |
| util-linux | `lscpu`, `lsblk`, `findmnt`, `renice` | 01, 03, 04; approved filesystems and owned child only |
| iproute2 | `ip`, `ss` | 01, 07, 08; loopback and known socket, not a network scan |
| sysstat | `iostat`, `pidstat`, `mpstat` | 01–02 optional; don't enable a historical collector just for a lab |
| Text/data tools | `awk`, `grep`, `jq`, Python 3 standard library | Schema, negative tests, request contracts; supplied helpers only; no untrusted packages |
| lsof | `lsof` | 04 optional; restrict to correct owned PID; procfs alternative |
| strace | `strace` | 05 only, launch an owned synthetic command; no attachment or policy change |
| Vendor tools | `nvidia-smi`, `amd-smi`, `rocm-smi` | 06 optional, vendor/version/device support checked individually |
| curl and systemd | `curl`, `systemctl`, `journalctl`, `systemd-analyze` | 07–08; known loopback only, approved test unit and bounded logs |
| Benchmark tools (theory 44) | Flexible I/O Tester `fio`, `stress-ng` | Not needed for these eight labs; distinct admitted optional Tier D lesson only; no substitute benchmark here |

Inventory each tool separately: command name, resolved executable or shell builtin, vendor/package identity, exact version and relevant supported flags, scope of output, required permission, available/denied/missing status, and fallback. `command -v` identifies resolution, not authenticity or authorization. Use local `man`/help and exact release documentation; avoid assuming GNU flags on other implementations. Some tools do not accept `--version`; consult the local manual rather than executing unknown flags on devices. Check that `fio` means Flexible I/O Tester, not a similarly named program. Optional tools need not be installed to proceed with permitted conceptual alternatives; follow Module 02 package provenance and installation review separately if owner-approved. No automatic installation, third-party installer, driver change or permission workaround.

### 4.3 Admission worksheet (complete before each run)

| Field | Learner entry (blank until verified) |
|---|---|
| Lab ID, run ID, date/UTC, route (actual lab route label), evidence class | |
| Owner/approval reference, target, scope, prohibited boundary | |
| Environment, kernel/VM/namespace/boot context, ordinary user | |
| Prerequisite skills independently checked; earlier relevant gates | |
| Tool paths, versions, supported flags and missing capabilities | |
| Physical/logical CPU visibility and actual entitlement; memory/cgroup headroom | |
| Filesystem type, verified path, available bytes/inodes, quota, symlink checks | |
| Workload identity, data size, worker count, lifetime, expected exact output | |
| Collector count, duration, sample interval, repetitions and evidence budget | |
| GPU/device identity, permission and thermal monitoring if applicable | |
| Predicted positive/negative result; stop thresholds and escalation owner | |
| Backup, known-good state, rollback trigger, console/snapshot (if change) | |
| Independent verification plan, retention and cleanup plan | |

A missing permission, unknown identity, unknown capacity or unverified prerequisite prevents the relevant live work. Record BLOCKED and the specific alternative and next gate; don't fill in a fictitious owner or approval. In a purely manual route, mark live fields PENDING/N/A with justification, not observed. Before the actual lab, follow its admission and setup steps; this worksheet does not authorize a command.

## 5. Safety, workload and resource budget

### 5.1 Tier contract

| Tier | What it means | Applicable examples |
|---|---|---|
| A | Bounded ordinary-user observation | Lab 01 resource snapshots; pre/post observations in other labs |
| B | Owned synthetic process/file/socket changes | 02 tiny checksum and wait, 03 child lifecycle, 04 small regular file, 07 private mock |
| C | Restricted observation with existing authorization | 05 launch-only trace, 06 selected GPU queries, approved journal export |
| D | Approved disposable VM change or benchmark | 07/08 precreated synthetic systemd unit with owner procedure; lesson 44 separately |

Prohibited: deliberate OOM/swap thrashing/byte or inode exhaustion, descriptor exhaustion, fork bombs, uncontrolled stress, arbitrary or broad kill, forced signal demonstration, profiling other processes, raw device access, sysctl/cgroup or ptrace policy writes, hardware clock/power/fan/firmware changes, production service modification, public listeners and external load tests. No attempt to bypass restricted sensors or device access. Never collect unrelated arguments, descriptors, credentials or logs. If permission is denied, retain the failure status privately and switch to the specified alternative; do not escalate for the sake of completion.

### 5.2 Shared caps and lab-specific exceptions

These are conservative teaching caps, not guarantees of safety or performance targets. Apply the stricter of the individual lab and the owner's approved limits. Never expand a lab's cap to match this table.

| Shared limit | Application |
|---|---|
| One owned worker, one collector group at a time | Only explicitly bounded producer/consumer or loopback cases may have their required helper/observer relationship; no concurrent load |
| One-second ordinary sampling, three interval observations, at most three repeated short trials | Record actual gaps and sample count; cumulative first report is not an interval; follow exact lab sequence |
| Active synthetic workload data ≤8 MiB, evidence ≤8 MiB | Confirm >64 MiB writable free space and lab-specific free-inode threshold (e.g. 32 in 04, 64 in several later labs), quotas, memory and cgroup headroom; stricter file caps apply |
| Fixed small compute ≤3 seconds nominal, ≤5-second watchdog where applicable | Lab 03 uses explicit finite `sleep 8` lifecycle, not CPU stress; Lab 07 helper has separate 30-second supervisory TERM request, not permission for sustained load |
| At most five sequential bounded mock requests per run | Lab 07/08 exact approved sequence, loopback only; 1 s connection and 3 s total curl deadline; no retries outside cap |
| GPU three one-shot samples, up to five only if explicitly approved | Lab 06 only, one device, nominal one-second pause, actual gaps recorded; no new workload |
| Hardware and headroom | Check applicable device/owner thermal limits and reliable sensors before any load that may raise thermal stress; skip such load if unknown; no universal temperature threshold |

A TERM watchdog is a termination request, not a guarantee that a stuck process is gone. Stop on an unexpected error, unfamiliar file/device, unknown or changed PID identity, denied permission, lost responsiveness, pressure/thermal warning, low headroom, output budget breach, unexpected listener, disclosure or scope change. Preserve evidence; avoid blind retry. If a process remains blocked, don't keep signaling it or assume it is reaped. Escalate to the lab owner and use the approved recovery console/snapshot where appropriate.

### 5.3 Setup checklist

Use the actual lab's setup block, not a copied command from an earlier run. Begin in a verified private Linux-side directory with no symlinks to personal/host files, ordinary non-root identity (`id -u` must not be zero for ordinary-user paths), restrictive `umask 077`, approved local filesystem, verified `pwd -P`, `df -Pk .`, `df -Pi .`, `free -h` and resource entitlement. Review each status and value; do not interpret unknown as zero or continue after a failed check. Create a fresh private directory only using the individual lab's approved setup (e.g. `mktemp -d` with validated parent), verify its path and ownership, then create only the named synthetic artifacts. Never reuse an old PID, port, output filename or placeholder. Keep original input, raw evidence and sanitized derivative separate. No shell block in this README automatically performs setup or runs a workload.

Before a Tier D change verify exact original unit/configuration identity, access/metadata, backup and hash, test target, known-good state, minimal change, expected negative/positive results, rollback target and owner procedure; verify independent console and recovery path. No live change without all gates. An active original service is restored to that state; an originally inactive service must not be left running. Do not equate a backup checksum with successful rollback.

## 6. Measurement and evidence policy

### 6.1 Evidence labels

| Label | Meaning |
|---|---|
| OBSERVED | Actual admitted execution, exact command, UTC timestamp, status, scope and retained evidence |
| DOCUMENTED | Tool/manual behavior, not an execution claim |
| ILLUSTRATIVE | Invented explanation example |
| SIMULATED | Supplied fictional logs/metrics or synthetic teaching scenario; not genuine application/hardware data |
| RECORDED | Genuine prior capture with source, time, model/environment and scope known; otherwise unverified |
| CALCULATED | Derived from identified input values, units and assumptions; preserve input evidence class |
| ESTIMATED | Planning estimate, not observed performance |
| HYPOTHESIS | Plausible explanation awaiting discriminating evidence |
| VERIFIED FINDING | Independent scoped evidence and a discriminating test support the conclusion; remaining uncertainty stated |
| PENDING / BLOCKED | Not performed or unsupported; reason, alternative and next verification step recorded |

A live executed synthetic checksum is an observed synthetic workload, not evidence of production training performance. Recorded GPU evidence is not current live device evidence. Do not assume NVIDIA and AMD activity percentages or memory fields have interchangeable definitions, units or internal sampling windows; verify the selected vendor and exact release. Fixture D is simulated; no real GPU recording was supplied with the roadmap. A successful command or zero exit status is not by itself a verified finding. Missing metrics are not zero. Distinguish status from evidence class and from competency verdict. Record permission failures rather than hiding them. Do not join independent incidents solely by similar timestamps.

### 6.2 Measurement worksheet and interpretation

For every experiment record the question, expected correct output, environment and workload scope, baseline, changed variable, exact tool/version, units, counter type, start/end timestamps and actual elapsed interval, warm-up and cache state, successful/failed/missing counts, result, independent calculation and uncertainty. Preserve the difference between process CPU and host CPU, filesystem capacity and storage activity, device activity and application progress. Specify boot/namespace/device identity when comparing counters and note resets or changes. Avoid declaring the host idle merely because your own target task is absent. Compare fixed input, work count, concurrency, resources and correctness; if these differ, explain the limitation rather than reporting a causal speedup. Report observer overhead, median/range of comparable short trials, and raw individual values; do not generalize tiny-sample percentiles to production. For timed intervals use appropriate monotonic elapsed measurement where available; UTC establishes event context, not a guaranteed elapsed clock.

| Metric | Formula and worked calculation (ILLUSTRATIVE inputs; CALCULATED result) | Scope caution |
|---|---|---|
| CPU busy fraction | 750 busy ticks / 1000 accounted ticks ×100 = 75% | State idle/iowait/steal handling and exclude double-counted guest fields |
| CPU-equivalent time | 0.6 CPU-s / 2 elapsed s ×100 = 30% | One-core-equivalent convention, not host capacity share |
| Available memory | 3 GiB / 8 GiB ×100 = 37.5% | Not process RSS or cgroup available memory |
| Storage IOPS | 1000 completions / 2 s = 500 IOPS | Block completions are not application records |
| Storage throughput | 1000 ×4096 B / 2 s = 2,048,000 B/s = 1.953125 MiB/s | Specify layer and cache scope |
| Network rate | 12,500,000 B ×8 / 2 s = 50 Mbit/s | Direction, interface and actual interval; not app goodput |
| GPU occupancy | 4096 MiB / 8192 MiB ×100 = 50% | Not compute or memory activity |
| Fixed-work speedup | 2 s / 1 s = 2× | Same correct work; not a generalized throughput prediction |
| Failed-attempt rate | 1 / 6 ×100 ≈ 16.67% | Denominator completed valid attempts, not malformed rows |
| Successful throughput | 5 successes / 5 s = 1 success/s | Defined window and cohort; not arrival rate |

These values are separate teaching examples, not a single measured machine or incident. Recompute from original observations in each lab. For latency, choose the correct population (success-only or all completed attempts), define the percentile method, and keep units. A sleep proxy is waiting, not storage I/O; a buffered read may be served by cache; high GPU occupancy is not necessarily starvation; a listening socket/HTTP 200 is not a full health contract. Read the corresponding lesson and lab before interpreting.

## 7. Evidence workspace, execution ledger and independent practice

### 7.1 Evidence location and retention

Store learner-created evidence outside the source curriculum in a fresh private workspace. The following is an illustrative organization, not a new curriculum tree. Use actual lab-specific artifact names and limits; if an individual lab requires different names, its deliverable list prevails.

```text
private-lab-evidence/                 (separate from the curriculum)
  lab-XX/run-unique-id/
    admission.txt                    (actual scope, owner and limits)
    raw/                             (private originals, stdout, stderr, status)
    derived/                         (normalized data, calculations, hypotheses)
    sanitized/                       (shareable reviewed subset, manifest)
    replay.md                        (independent instructions and evidence)
    cleanup.txt                      (retention, release, restoration, pending)
  lab-index.tsv                      (one row per command or evidence item)
  competency-register.md             (per-gate status and reviewer)
```

Raw and sanitized artifacts have different access boundaries; do not copy raw process arguments, tokens, IP/host/user identifiers, GPU UUIDs, internal paths or unrelated logs into the shareable report. Review each selected file, use a private approved transformation, retain original and record derivation, hash separately. A SHA-256 match verifies bytes against the retained trusted reference, not provenance, truth or completeness. Preserve unsuccessful runs, error output and rejected records; do not regenerate hashes to conceal a mismatch. Respect retention/budget and authorized access. If no command executed, write the analytical entry without a fake status or output path.

### 7.2 Central evidence index (copy and complete one row per run item)

| Lab ID / run ID | Environment / scope / owner | Evidence class | Exact command or fixture ID / version | UTC start/end / status | Private output path / sanitized derivative | Validation outcome | Cleanup/restoration | Blockers / next gate | Independent replay / reviewer |
|---|---|---|---|---|---|---|---|---|---|
| 01 / [actual ID] | [actual scope] | [actual label] | [command and flags or fixture] | [actual time/status or N/A] | [private reference] | PENDING | PENDING | [reason] | PENDING |

Template only: no run has been recorded. In a TSV version use a tab-separated header, escape or reject fields containing tabs/newlines according to Module 03 rules, preserve raw evidence separately and validate row counts and required fields. Commands can produce multiple evidence rows; link them by run ID, not by guessed timestamp. `status` refers to actual exit code or not-executed reason, not whether an explanation is correct. If an exact command itself contains sensitive values, keep it private and use an approved redacted derivative. Record the transformation and what is unavailable to the reviewer. Do not publish the original ledger without privacy review.

### 7.3 Guided-to-independent progression

For each laboratory: read its prerequisites; predict result and define the output contract; execute one admitted guided step at a time; compare actual evidence to expected state; pause on mismatches; finish its acceptance checks and cleanup; then solve the independent exercises with a fresh tiny fixture or changed symptom. Do not copy guided answers or old PIDs/ports/hashes. Change only one synthetic variable when testing a causal claim, hold the remaining conditions constant, and record the actual change. Where an alternative is offline, independently recompute and defend the reasoning, and retain the live skill as pending. A reviewer should reproduce at least one calculation and one applicable negative/control check from the original evidence, inspect safety and scope, and record what was and was not independently repeated. A generated script or parser's own successful result is not independent verification; manually inspect original rows and recalculate against known inputs. Do not ask a helper to silently change the test or remove an adverse result.

### 7.4 Independent practice prompts (navigation-level, no solutions)

- Lab 01: choose a fresh counter pair, state scope and units, explain whether its comparison is admissible.
- Lab 02: change only an approved pacing value within the lab cap; defend output equivalence and distinguish waiting from device I/O.
- Lab 03: explain how you will reject an old PID and prove a fresh child was reaped; execute only if admitted.
- Lab 04: compare different tiny owned inputs and explain why name removal and storage release may differ.
- Lab 05: choose a new simulated syscall error; select independent evidence that distinguishes harmless fallback from fatal failure.
- Lab 06: handle a missing memory-activity sample without imputing zero; explain what extra evidence is necessary for a starvation claim.
- Lab 07: compare an active listener with a failed JSON contract; identify the correct layer and safe recovery checks.
- Lab 08: construct a timeline with a different symptom, competing explanations and an approved rollback decision; defend the evidence without the guided solution.

These are review prompts; complete the full independent exercises in each individual laboratory. No additional live workloads are required by this README. An independent replay counts toward a live skill only when the lab's approved procedure, fresh identity and actual evidence are present.

## 8. Alternative learning paths and mastery gates

### 8.1 Route selection and tool failures

| Blocker | Use the original permitted alternative | Live skill that remains pending |
|---|---|---|
| No admitted environment | Manual offline study of applicable fixtures, no shell mutation | All applicable live collection, control, recovery and cleanup |
| No sysstat / partial `/proc` | Lab 01 scoped supported counters or Fixture A; Lab 02 simulated cases | Unsupported optional metrics and real disk bottleneck verification |
| Uncertain child identity or denied signal | Lab 03 supplied process-state rows and lifecycle reasoning | Actual selection, TERM, wait/reaping, independent live replay |
| No lsof / incompatible filesystem or limits | Lab 04 permitted procfs method where admitted, otherwise simulated lifecycle/error branches | Tool-specific lsof operation or unexecuted lifecycle/limit checks |
| Missing strace or denied ptrace | Lab 05 simulated trace/log evidence and Fixture C | Actual syscall tracing, trace overhead and cleanup |
| No GPU or vendor utility | Lab 06 B1 verified recorded source if supplied; otherwise B2 Fixture D | Actual NVIDIA/AMD monitoring, visibility and hardware compatibility |
| Missing approved unit or PID1/systemd | Lab 07 B if independently admitted, otherwise O Fixture C; Lab 08 corresponding offline route | Live systemd failure/recovery/restore; B does not prove D |
| No jq/Python/helper capability | Approved manual validation or alternate explicitly documented by lab | Unexecuted parser/tool-specific skill; not permission to replace live checks ad hoc |

Do not work around authorization, hardware restrictions or absent prerequisite artifacts. Record the exact issue and which individual gate is blocked. An offline pass demonstrates analytical work, not a whole-lab live pass. Genuine recorded evidence needs provenance; no real GPU recording is provided by the source roadmap. Do not invent one. Systemd and loopback competency gates are independent; no production service authority follows from either.

### 8.2 Completion register (initial blank template)

Use explicit states `NOT STARTED`, `PENDING`, `BLOCKED`, `PARTIAL`, `ANALYTICAL PASS`, `LIVE PASS (scope named)`, `FAIL / REWORK`; record reviewer, date and evidence locator for any pass. A safety or evidence-integrity failure vetoes approval; a numeric score cannot override it. Record individual required and optional gates separately, using the actual lab rubric, not an average across labs.

| Lab | Analytical competency | Live competency | Independent replay | Cleanup / evidence integrity | Reviewer / evidence locator |
|---|---|---|---|---|---|
| 01 — Baseline | NOT STARTED | PENDING | PENDING | PENDING | |
| 02 — Workload signatures | NOT STARTED | PENDING | PENDING | PENDING | |
| 03 — Process lifecycle | NOT STARTED | PENDING | PENDING | PENDING | |
| 04 — File/FD lifecycle | NOT STARTED | PENDING | PENDING | PENDING | |
| 05 — Trace and logs | NOT STARTED | PENDING | PENDING | PENDING | |
| 06 — GPU sampling | NOT STARTED | PENDING | PENDING | PENDING | |
| 07 — Service and ports | NOT STARTED | PENDING | PENDING | PENDING | |
| 08 — Incident integration | NOT STARTED | PENDING | PENDING | PENDING | |

For Lab 01 distinguish baseline collection from optional collector operation; 02 distinguish CPU/wait observation from physical disk bottleneck; 03 distinguish default TERM/reaping, natural exit and optional handler/priority skills; 04 distinguish lifecycle, child-limit and optional lsof; 05 distinguish tracing, timing and log analysis; 06 distinguish B1/B2 analytical paths, A1 NVIDIA and A2 AMD operations; 07 separate B loopback and D systemd; 08 distinguish A1–A8 analytical criteria and L1–L3 live criteria for each admitted route. If a manual route omits tool-assisted schema or hash verification, mark that skill pending. Record the actual lab's applicable gates by name in a separate per-lab ledger.

| Gate category | Minimum review evidence |
|---|---|
| Admission/safety | Owner and actual scope; required permissions/prerequisites, explicit caps, no prohibited action; live absent = pending |
| Measurement and correctness | Valid original records, scope/units/status, comparable workload, independently verified expected output |
| Reasoning | Clear hypotheses, discriminating tests, contrary evidence and uncertainty; no false root-cause claim |
| Reproducibility | Exact commands/versions or fixture provenance, raw and derived evidence, negative/positive controls, reviewed manifest where executed |
| Independent practice | Fresh bounded replay or new offline scenario, independent calculation and oral/written defense |
| Cleanup and recovery | Actual reaping, descriptor/socket closure, input integrity and original state as applicable; unresolved cleanup blocks live pass |

Mastery means you can perform the applicable authorized procedures independently, explain why each observation is selected, defend every denominator and scope, recognize a false conclusion, and recover safely. If a mandatory gate is unmet, revisit the theory, repair the evidence or use an alternate route with the pending skill documented. Passing the index review does not pass any lab; passing an analytical route does not certify hardware, service operation or production readiness.

## 9. Stopping, rollback, cleanup and original-state verification

1. Stop launching new work at the first safety/identity/permission/budget failure. Preserve the actual statuses and stop reason. Do not make repeated signals or retry an uncertain bind/trace.
2. Verify only owned child identities and end conditions; use the lab's approved wait/cleanup procedure. Check the job ledger, selected PID/start identity, known descriptors and listeners. Signal delivery is not reaping; an absent path is not descriptor closure. If a process is stuck or identity uncertain, escalate instead of forcing termination.
3. For a sanctioned change, follow the owner-approved rollback/restore plan; confirm exact configuration and backup identity, metadata, effective state, independent functional/negative checks, performance regression evidence and unaffected boundary. Restore the original active/inactive state. No intentional rollback to a failed production configuration.
4. Recheck resource headroom and input hash, verify no owned collector, file handle or socket remains; note any missing evidence or residual risk. The absence of a single owned socket does not establish global host state. GPU observation does not justify stopping other jobs. A manual analysis created no live target; record N/A rather than claiming system restoration.
5. Retain private evidence under the approved limit and retention decision. Only remove individually identified owned synthetic files after inspection and retention review. Use `rmdir` only on verified empty owned directories. No recursive or wildcard deletion, no deletion through an unverified path variable, no cleanup of unrelated files. Record actual state and escalation owner if uncertain. Cleanup evidence is an acceptance gate, not an assumed consequence of successful output.

## 10. Handoff to projects and module assessment

Only after the relevant laboratory and upstream safety gates have been demonstrated, review the project specifications in their scheduled order. The following are navigation links to planned curriculum paths; they do not assert these later files have already been generated.

| Next deliverable | Reuse from laboratory work |
|---|---|
| [Projects README](../Projects/README.md) | Read project admission, evidence and sequence rules before building |
| [Project 01 — Linux system health and resource monitoring toolkit](../Projects/01-linux-system-health-and-resource-monitoring-toolkit.md) | Labs 01, 03, 04, 06: collector, safe scope, file/process evidence, optional accelerator data |
| [Project 02 — ML training job resource bottleneck investigation](../Projects/02-ml-training-job-resource-bottleneck-investigation.md) | Baseline, controlled workload comparisons and GPU/loader evidence; consult exact project prerequisites |
| [Project 03 — AI inference host incident response and performance report](../Projects/03-ai-inference-host-incident-response-and-performance-report.md) | Labs 07–08: private endpoint, incident timeline, contract verification, rollback and postmortem |
| [Project acceptance criteria](../Projects/project-acceptance-criteria.md) | Review exact rubric; no automatic pass |
| [Module README](../README.md), [command cheat sheet](../command-cheat-sheet.md), [recall drills](../command-recall-and-troubleshooting-drills.md), [learning notes](../learning-notes.md), [mastery assessment](../mastery-assessment.md), [practice questions](../practice-questions.md) | Review, independent recall and integrated mastery after applicable prerequisites |

Use only sanitized, independently verified artifacts; distinguish analytical from live competencies and list missing upstream evidence. Do not rerun every load experiment just to populate a project. The lab register, actual individual rubrics and project acceptance criteria together determine readiness; the module's freeze/approval and learner mastery are separate decisions. No subsequent file or project is automatically started.
