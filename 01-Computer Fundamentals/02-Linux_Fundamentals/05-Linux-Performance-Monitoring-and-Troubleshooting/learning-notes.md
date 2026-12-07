# Linux Performance Monitoring and Troubleshooting — Learning Notes

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `05-Linux-Performance-Monitoring-and-Troubleshooting/`  
**Scheduled file:** 64/66 · Module root  
**Version:** 1.0 — reviewed learning-material candidate; freeze withheld. No learner result assigned.

## 1. Purpose and revision workflow

Use these notes to consolidate understanding after each lesson, not to substitute for it. They combine a compact conceptual reference with a blank personal learning record. Read [module orientation](README.md), use [command cheat sheet](command-cheat-sheet.md) for exact command/options and [troubleshooting drills](command-recall-and-troubleshooting-drills.md) for unaided practice. Review [lab navigation](Labs/README.md), [project navigation](Projects/README.md) and [project acceptance](Projects/project-acceptance-criteria.md). [Mastery assessment](mastery-assessment.md) and [practice questions](practice-questions.md) are scheduled destinations; until generated, use the roadmap's provisional gates. The notes do not replace those assessments.

**Cycle:** read → close the reference and explain the mechanism → predict evidence → perform admitted observation or fixture analysis → record result and uncertainty → independently verify → correct and replay. Review mistakes before entering the next subcategory. Keep the original displayed order (18/19 before 17; 26–28 before 20–23). The tables and examples below are revision aids, not proof of command execution, prior approval or personal mastery. All learner record fields start blank/not assessed. Record actual environment and status yourself.

### 1.1 Prerequisite bridges

| Upstream module / skill | Reuse in performance work | If weak |
|---|---|---|
| Computer & Digital Foundation | CPU/cache, RAM/VM, disk, networks, GPU, OS/processes, virtualized resource scope | Explain the resource path and units before interpreting Linux counters. |
| 00-Stage-1-Overview | G1–G8 admission, tool matrix, official reference register, progress/evidence rules | Stage 00 G3 safety and G4 live-lab veto must be cleared; otherwise conceptual-only. |
| 01-Linux-Fundamentals-and-Command-Line | Bash quoting, statuses, pipelines, process identity, trap and wait | Explain nonzero status and exact child cleanup; practice only owned tasks. |
| 02-Linux-Filesystem-and-System-Administration | Files/inodes/FDs, permissions, logs, systemd, cgroups, backups | Explain scope, path/mount, rollback before a state change. |
| 03-Linux-Text-and-Data-Processing | AWK, JSONL/jq, validation, staging, digests, sanitization | Verify count/schema and preserve previous valid outputs. |
| 04-Linux-Networking-and-Remote-Server-Management | IP, DNS, TCP, sockets, curl, approved local endpoints | Distinguish transport and application health; no external load. |

## 2. One mental model for all 12 subcategories

```text
workload inputs / concurrency / correctness contract
          |
          v
process and threads -> scheduler -> CPU + cache
          |                      -> RAM / paging / reclaim
          |                      -> filesystem / block device queue
          |                      -> network socket / NIC queue
          +-----------------------> GPU / accelerator queue + VRAM
          |
          v
completed work / latency / throughput / errors
          ^
          |--- timestamped, scoped metrics and logs ---|
                      cgroup + VM + permission boundaries
```

Capacity is what a resource can deliver under stated conditions; utilization is a share of defined capacity/time; contention is competition; saturation is demand beyond immediately available service; pressure reflects lost progress/time. A bottleneck is a constraint on a defined workload, not the highest percentage. Examine both utilization and queued/stalled demand, error indicators and application progress. These can conflict because they describe different scopes or windows.

| Resource | Utilization / level | Saturation or error clues | Cross-resource relationship |
|---|---|---|---|
| CPU | busy time, per-core, per-process CPU time | runnable queue, CPU PSI, throttling, steal | I/O waits or data loader delay may leave CPU idle; one thread can saturate one core. |
| RAM | available bytes, RSS, cgroup memory.current | reclaim, memory PSI, paging, OOM event deltas | cache can reduce disk reads; swapping adds storage work. |
| Storage | bytes/s, IOPS, occupied blocks/inodes | await, queue, I/O PSI, errors | checkpoint/writeback or swap may raise latency for other workloads. |
| Network | interface rate, packet counts | drops, retransmission, connect latency, errors | remote data loading can block CPU/GPU; NIC bytes ≠ app payload. |
| Accelerator | activity sample, used/total VRAM | waiting for inputs, allocation failures, supported throttle reasons | host preprocessing, PCIe transfers, sync and memory bandwidth affect compute progress. |

**Revision checkpoint:** explain why a 25% aggregate CPU value on four eligible CPUs can still hide one fully busy core. Identify two different ways a GPU can be idle even when the job is slow.

## 3. Measurement and safety contract (read before practice)

- A baseline includes workload, environment and clock scope, not just a single number. Keep input, version, concurrency, config and output oracle fixed; record idle and active contexts, warm-up/cache, actual elapsed window and sample count. Prefer three matched short trials, median and range. Compare monitored/unmonitored runs when safe to estimate observer overhead. Do not normalize away material differences.
- Gauges (RSS, available memory, queue snapshot) are levels. Counters (bytes, events, CPU ticks) accumulate. Rates need two comparable samples and actual elapsed time. Reject resets, reboot, changed interface/cgroup or negative deltas; record missing instead of inventing zero. Use UTC for correlation and a monotonic clock for elapsed time when available. Clock changes can invalidate duration comparisons.
- Distinguish host, guest, process, thread, namespace, cgroup, device, interface and request scope. Report units, denominator and measurement window. A visible CPU count is not entitlement; a device visible to a VM is not automatically physical. Use version-specific local manuals, no automatic installation or privilege escalation.
- A/B: ordinary-user authorized private lab, bounded observation/owned fixture only; C: already-authorized restricted read, trace or profile; D: explicitly admitted disposable VM, change approval, snapshot/console and rollback. No root for routine labs. Use a fresh private workspace (`umask 077`) and check `id -u`, `pwd -P`, `df -Pk .`, `df -Pi .`, `free -b` and effective limits. Never copy a placeholder PID/device/unit/port. `p`, `cg`, `dev`, `unit` in the notes are verified owned/authorized identifiers only.
- Default caps: one collector group; 1-second sampling and at most three interval observations (four displayed rows when first is cumulative); at most three short repeated trials; one worker, nominal ≤3 s and watchdog ≤5 s where applicable; GPU queries ≤8 s total; ≤8 MiB active fixture data plus ≤8 MiB private logs; >64 MiB free, enough inodes and approved memory headroom; ≤5 sequential loopback requests per run. Apply stricter project/owner cap; these values are not guarantees of safety. For Project 02 respect its 4 s watchdog plus 1 s escalation. Project 03 uses its own finite listener/request contract.
- Stop on unexpected pressure, thermal warning, lost responsiveness, identity or scope uncertainty, permission failure or disclosure risk. No actual exhaustion, raw-device writes, unapproved signal/tracing, controller writes, production restarts, external load or hardware setting changes. A watchdog cannot guarantee termination of D-state tasks. Preserve evidence, close/reap verified owned resources, remove only known individual fixtures and verify cleanup; no arbitrary recursive deletion.
- Optional tools/hardware: use a disposable Ubuntu LTS VM where possible. WSL/containers may mask procfs, PSI, devices, PMU and systemd. Missing GPU, SMART, perf, sysstat or permission is a limitation, not a reason to bypass controls. Use SIMULATED/RECORDED (with provenance) evidence and preserve pending live gates. No paid cloud, GPU purchase or model training is required.

| Evidence label | Use |
|---|---|
| OBSERVED | Actual authorized execution with command, timestamp, scope, status and evidence. An executed synthetic task remains synthetic work. |
| DOCUMENTED | Manual-described behavior; no execution claim. |
| ILLUSTRATIVE | Invented explanatory value. |
| SIMULATED | Invented workload/log/metric fixture, not physical observation. |
| RECORDED | Historical evidence with known provenance/time/environment; if absent mark unverified. |
| CALCULATED | Derived from stated input, units and assumptions. |
| ESTIMATED | Planning estimate, not measured. |
| HYPOTHESIS | Testable explanation awaiting discrimination. |
| VERIFIED FINDING | Scoped independent evidence plus discriminating test; uncertainty stated. |
| PENDING / BLOCKED | Unavailable/unexecuted with reason and next safe verification step. |

Store private raw stdout/stderr, commands, status, tool/version and time; link to sanitized summaries via evidence IDs. Redact usernames, hostnames, credentials, process arguments, real request data, UUIDs, serials and unrelated logs. Hashes verify byte consistency, not truth. Exit 0 proves neither interpretation nor health. Use independent correctness and recovery checks.

## 4. Essential notes by lesson (original sequence)

Each entry gives the mechanism, a command recall anchor, and a revision question or caveat. The command anchors are DOCUMENTED syntax awareness unless you perform and record an admitted execution. Consult the full linked lesson and cheat sheet; these anchors are not a runnable script. Optional tools must already be installed and supported. Restricted examples are not authorization to run.

### SC01 — Performance Fundamentals and System Baselines

#### [01-resource-model-cpu-memory-storage-network-and-accelerators.md](SC01-Performance-Fundamentals-and-System-Baselines/01-resource-model-cpu-memory-storage-network-and-accelerators.md)

- **Remember:** Model finite capacity, demand, utilization, saturation, errors and progress as separate variables. CPU performs work, RAM holds data, storage and NIC move it, accelerators execute specialized work.
- **Recall anchor:** Draw a dataset-to-result path; place a queue before each resource; inspect lscpu, free -b, df -Pk . and ip -s link show lo only in admitted scope.
- **Check yourself:** High utilization can be useful; low utilization can hide starvation. Which observation would link the suspected queue to lower completed work?

#### [02-measurement-baselines-units-sampling-and-observer-overhead.md](SC01-Performance-Fundamentals-and-System-Baselines/02-measurement-baselines-units-sampling-and-observer-overhead.md)

- **Remember:** A baseline is a contextual reference, not a universal threshold. Counters accumulate, gauges represent a level, rates derive from differences over elapsed time.
- **Recall anchor:** Record idle and fixed-work baseline, actual monotonic elapsed interval, UTC, version and input hash; repeat three comparable small runs.
- **Check yourself:** Never divide a cumulative total by just the last interval. What would invalidate a comparison across boots, quotas or workloads?

#### [03-uptime-w-load-average-and-linux-pressure.md](SC01-Performance-Fundamentals-and-System-Baselines/03-uptime-w-load-average-and-linux-pressure.md)

- **Remember:** Linux load averages smooth runnable and uninterruptible tasks over 1/5/15-minute horizons. Pressure is time lost waiting for scarce resources.
- **Recall anchor:** uptime; w only in private VM; compare eligible CPUs, vmstat run/blocked tasks and available PSI.
- **Check yourself:** Load 8 is not 800% CPU. Explain high load with mostly idle CPU and distinguish waiting from execution.

### SC02 — Process Inspection Signals and Scheduling

#### [04-ps-process-tree-pstree-and-process-states.md](SC02-Process-Inspection-Signals-and-Scheduling/04-ps-process-tree-pstree-and-process-states.md)

- **Remember:** PID identifies a process within its namespace; PPID connects a child to parent. Threads share process resources; snapshots can race with exit/reuse.
- **Recall anchor:** ps -p "$p" -o pid,ppid,stat,ni,comm; pstree -p "$$"; p must be an independently verified owned child.
- **Check yourself:** R runnable/running, S interruptible sleep, D uninterruptible sleep, T stopped, Z exited/unreaped. Why is an orphan not necessarily a zombie?

#### [05-pgrep-pkill-kill-signals-and-graceful-termination.md](SC02-Process-Inspection-Signals-and-Scheduling/05-pgrep-pkill-kill-signals-and-graceful-termination.md)

- **Remember:** Signals are asynchronous notifications; default actions and handlers differ. TERM permits cooperation; KILL cannot be caught, blocked or ignored.
- **Recall anchor:** pgrep -P "$$" -x sleep is a discovery example, not authorization; verify identity; kill -TERM "$p" and wait only for verified owned child.
- **Check yourself:** Never broad-match or default to KILL. Success of signal delivery does not prove cleanup. Why might a D-state task not exit promptly?

#### [06-top-htop-and-per-process-resource-observation.md](SC02-Process-Inspection-Signals-and-Scheduling/06-top-htop-and-per-process-resource-observation.md)

- **Remember:** top and htop refresh process/system views; ps is a snapshot whose CPU percentage generally averages lifetime. RSS is resident memory, VIRT address space.
- **Recall anchor:** top -b -d 1 -n 3 -p "$p"; htop -p "$p" if installed, exit without mutation.
- **Check yourself:** Check first refresh, thread view and CPU normalization. Why may a multithreaded process exceed 100% CPU?

#### [07-nice-renice-and-cpu-scheduling-priority.md](SC02-Process-Inspection-Signals-and-Scheduling/07-nice-renice-and-cpu-scheduling-priority.md)

- **Remember:** Niceness influences ordinary fair scheduling weights under contention; it is not guaranteed CPU share or all-policy priority.
- **Recall anchor:** nice -n 5 sleep 0.2 in an admitted shell; renice 10 -p "$p" only on verified approved owned child.
- **Check yourself:** Raising numeric nice lowers ordinary priority; restoring a lower nice can require privilege. Why might nice not improve an I/O-bound task?

### SC03 — CPU Memory and System Activity Monitoring

#### [08-lscpu-nproc-and-cpu-topology.md](SC03-CPU-Memory-and-System-Activity-Monitoring/08-lscpu-nproc-and-cpu-topology.md)

- **Remember:** Sockets contain physical cores; SMT exposes logical CPUs. Online and process-eligible CPUs can differ; cgroup quota is separate.
- **Recall anchor:** lscpu; nproc; nproc --all; compare affinity and effective limits, record guest topology.
- **Check yourself:** Do not infer dedicated cores or performance from vCPU count. Explain 8 visible CPUs and a 0.5 CPU quota.

#### [09-proc-cpuinfo-meminfo-and-process-status.md](SC03-CPU-Memory-and-System-Activity-Monitoring/09-proc-cpuinfo-meminfo-and-process-status.md)

- **Remember:** procfs exposes dynamic kernel state, not ordinary stored files. meminfo and status fields have version-dependent units and scope.
- **Recall anchor:** Read selected /proc/cpuinfo, /proc/meminfo and /proc/$p/status fields in admitted scope; no full process arguments.
- **Check yourself:** Avoid comparing a host gauge to cgroup consumption. Why can sequential reads fail to represent one atomic snapshot?

#### [10-free-available-memory-page-cache-and-swap.md](SC03-CPU-Memory-and-System-Activity-Monitoring/10-free-available-memory-page-cache-and-swap.md)

- **Remember:** MemAvailable estimates memory usable without swapping; page cache can be reclaimed. RSS may double-count shared pages across processes.
- **Recall anchor:** free -b; selected MemAvailable, SwapTotal and SwapFree; pair with target RSS and pressure.
- **Check yourself:** Low MemFree is not proof of OOM; allocated swap is not active thrashing. What trend distinguishes cache growth from a suspected leak?

#### [11-vmstat-memory-paging-run-queue-and-io-wait.md](SC03-CPU-Memory-and-System-Activity-Monitoring/11-vmstat-memory-paging-run-queue-and-io-wait.md)

- **Remember:** vmstat combines run queue r, blocked b, paging si/so, block I/O and CPU time categories.
- **Recall anchor:** vmstat 1 4; first rate/CPU report may be since boot; use later three interval reports, verify units with installed manual.
- **Check yourself:** wa is CPU accounting, not disk latency. Explain why persistent swap traffic plus falling progress is stronger evidence than swap occupancy alone.

#### [12-pidstat-per-process-cpu-memory-and-io.md](SC03-CPU-Memory-and-System-Activity-Monitoring/12-pidstat-per-process-cpu-memory-and-io.md)

- **Remember:** pidstat reports selected task CPU, fault, memory and I/O observations; context-switch information requires appropriate options.
- **Recall anchor:** pidstat -u -r -d -p "$p" 1 3; pidstat -w -p "$p" 1 3 separately if supported.
- **Check yourself:** Per-task I/O accounting can differ from physical-device activity; not all faults imply disk reads. Compare process and device scopes.

#### [13-mpstat-per-core-utilization-and-cpu-imbalance.md](SC03-CPU-Memory-and-System-Activity-Monitoring/13-mpstat-per-core-utilization-and-cpu-imbalance.md)

- **Remember:** Aggregate CPU activity can hide a saturated individual logical CPU; steal time can indicate guest scheduling loss.
- **Recall anchor:** mpstat -P ALL 1 3; inspect per-core utilization, idle, iowait and steal separately; compare affinity and quota.
- **Check yourself:** One core busy on four eligible CPUs may give about 25% aggregate. What evidence distinguishes serial work from quota restriction?

#### [14-sar-system-activity-and-historical-metrics.md](SC03-CPU-Memory-and-System-Activity-Monitoring/14-sar-system-activity-and-historical-metrics.md)

- **Remember:** sar can report historical activity only when matching collection and retained archives exist.
- **Recall anchor:** sar -u 1 3 for live samples if installed; historical sar -f only for an approved identified archive and matching version.
- **Check yourself:** Missing interval is not zero activity. Align UTC/timezone, boot and collection windows before comparing days.

### SC04 — Storage IO Open Files and File Descriptors

#### [15-iostat-device-latency-utilization-and-throughput.md](SC04-Storage-IO-Open-Files-and-File-Descriptors/15-iostat-device-latency-utilization-and-throughput.md)

- **Remember:** IOPS counts completed block requests per second; throughput counts bytes per second; await includes queue and service time; aqu-sz is average queue length.
- **Recall anchor:** iostat -xz 1 4; use interval rows after boot-average report; choose approved device mapping.
- **Check yourself:** %util measures busy time, not universal saturation of parallel SSDs. Correlate queue, await and progress; distinguish cache from device I/O.

#### [16-iotop-and-per-process-disk-io.md](SC04-Storage-IO-Open-Files-and-File-Descriptors/16-iotop-and-per-process-disk-io.md)

- **Remember:** iotop attributes I/O to tasks where kernel accounting/permissions permit; buffered writes can be charged differently from device writeback.
- **Recall anchor:** Consult installed iotop/iotop-c help for PID filter; restrict to owned process and bounded observations; no elevation.
- **Check yourself:** Unavailable taskstats is not zero I/O. Reconcile process counters with device intervals and logs.

#### [18-lsof-open-files-deleted-files-and-descriptors.md](SC04-Storage-IO-Open-Files-and-File-Descriptors/18-lsof-open-files-deleted-files-and-descriptors.md)

- **Remember:** An open file description may keep an unlinked inode alive until last reference closes. A descriptor is a per-process handle, not an inode.
- **Recall anchor:** lsof -a -p "$p" +L1 if permitted; df -Pk . and du -sk . only for private workspace.
- **Check yourself:** Deleted-open files are one possible df/du discrepancy, not the only cause. Never truncate an unknown fd; close only your fixture via normal lifecycle.

#### [19-proc-pid-fd-and-file-descriptor-exhaustion.md](SC04-Storage-IO-Open-Files-and-File-Descriptors/19-proc-pid-fd-and-file-descriptor-exhaustion.md)

- **Remember:** Descriptors reference files, sockets, pipes and other objects; soft per-process limit and system-wide capacity differ.
- **Recall anchor:** ls /proc/$$/fd; ulimit -Sn; ulimit -Hn; inspect only permitted target status/limits.
- **Check yourself:** EMFILE means process-level open-file limit, ENFILE system-level open-file table exhaustion. Near-limit counts alone do not prove failure; use errno and trend.

### SC05 — Hardware Inventory Kernel Errors and Device Health

#### [17-lsblk-lspci-lsusb-and-hardware-inventory.md](SC05-Hardware-Inventory-Kernel-Errors-and-Device-Health/17-lsblk-lspci-lsusb-and-hardware-inventory.md)

- **Remember:** Block devices, PCI devices and USB peripherals expose inventory but visibility does not imply authorization or direct physical hardware.
- **Recall anchor:** lsblk -o NAME,TYPE,SIZE; lspci -nn; lsusb when installed and scope permits.
- **Check yourself:** Do not confuse physical disk with mounted filesystem or VM virtual device. Redact identifiers; no raw device access.

#### [26-dmesg-journalctl-kernel-and-hardware-errors.md](SC05-Hardware-Inventory-Kernel-Errors-and-Device-Health/26-dmesg-journalctl-kernel-and-hardware-errors.md)

- **Remember:** Kernel and service logs record events with boot/wall-time context; access and retention can hide evidence.
- **Recall anchor:** journalctl -k -b -p warning -n 20 --no-pager in authorized lab; dmesg restricted syntax awareness.
- **Check yourself:** A missing log is not a healthy device. Do not clear logs or change restrictions; timestamps may use different clocks.

#### [27-sensors-temperature-and-thermal-throttling-awareness.md](SC05-Hardware-Inventory-Kernel-Errors-and-Device-Health/27-sensors-temperature-and-thermal-throttling-awareness.md)

- **Remember:** Temperature, clock reduction and throttling are related but not interchangeable; thresholds are device-specific.
- **Recall anchor:** sensors if already supported; compare approved temperature/clock warning and progress data.
- **Check yourself:** A single 75°C illustrative reading cannot prove throttling. Stop on warning; never alter power/fan/clock protection.

#### [28-smartctl-nvme-smart-log-and-drive-health-awareness.md](SC05-Hardware-Inventory-Kernel-Errors-and-Device-Health/28-smartctl-nvme-smart-log-and-drive-health-awareness.md)

- **Remember:** SMART and NVMe log health fields are device-specific indicators, not a guarantee or prediction of failure.
- **Recall anchor:** smartctl -H -A "$dev"; nvme smart-log "$dev" are restricted read syntax only until exact device/admission verified.
- **Check yourself:** SMART exit code is a bitmask; queries can wake devices. Escalate new media errors/timeouts and verify backups, no self-test or firmware action.

### SC06 — System Call Tracing Profiling and NUMA

#### [20-strace-system-call-tracing-on-owned-processes.md](SC06-System-Call-Tracing-Profiling-and-NUMA/20-strace-system-call-tracing-on-owned-processes.md)

- **Remember:** System calls cross the user/kernel interface; strace can reveal syscall return values and errno but adds overhead.
- **Recall anchor:** Authorized owned launched command only: timeout -k 1s 4s strace -e trace=openat,close -o trace.txt -- cat ./absent-fixture.txt in fresh workspace.
- **Check yourself:** ENOENT is evidence of failed path lookup, not automatically root cause. Never attach to unrelated tasks or relax ptrace policy.

#### [21-time-real-user-system-and-repeatable-measurements.md](SC06-System-Call-Tracing-Profiling-and-NUMA/21-time-real-user-system-and-repeatable-measurements.md)

- **Remember:** Real is elapsed time; user and sys are CPU times in user/kernel mode, not the same denominator.
- **Recall anchor:** Bash time -p sleep 0.2; record three matched repeats; compare median/range and correctness.
- **Check yourself:** Sleep models waiting, not CPU load. Parallel CPU time can exceed elapsed. Why is timing with tracing not a neutral comparison?

#### [22-perf-stat-and-hardware-counter-awareness.md](SC06-System-Call-Tracing-Profiling-and-NUMA/22-perf-stat-and-hardware-counter-awareness.md)

- **Remember:** PMU counters count specified hardware events; IPC = instructions/cycles within matched scopes. Multiplexing/scaling and event support affect meaning.
- **Recall anchor:** perf stat -e cycles,instructions -- sha256sum small-fixture.txt only with existing permission, bounded by watchdog.
- **Check yourself:** Unsupported/not counted is not zero; IPC is not a universal performance score. Compare fixed work and elapsed time; no policy change.

#### [23-numactl-lstopo-and-numa-locality-awareness.md](SC06-System-Call-Tracing-Profiling-and-NUMA/23-numactl-lstopo-and-numa-locality-awareness.md)

- **Remember:** NUMA means memory access cost varies with CPU/node placement. Distances are topology indicators, not measured nanoseconds.
- **Recall anchor:** numactl --hardware; lstopo --of console if installed; read only.
- **Check yourself:** A guest may expose virtual topology. Reason about remote access and locality without changing placement; later tuning belongs downstream.

### SC07 — Resource Limits and Pressure Monitoring

#### [24-cgroup-resource-limits-cpu-memory-and-oom-events.md](SC07-Resource-Limits-and-Pressure-Monitoring/24-cgroup-resource-limits-cpu-memory-and-oom-events.md)

- **Remember:** Cgroup v2 accounts and restricts groups hierarchically. CPU quota/period expresses CPU-equivalent bandwidth; memory limits and events have group scope.
- **Recall anchor:** cat /proc/self/cgroup; findmnt -t cgroup2; after verified mapping read cpu.max, cpu.stat, memory.current, memory.max, memory.events.
- **Check yourself:** max may still face ancestor limits. Compare event deltas, not cumulative counts; no cgroup writes. Distinguish host and group OOM.

#### [25-proc-pressure-cpu-memory-io-and-pressure-stall-information.md](SC07-Resource-Limits-and-Pressure-Monitoring/25-proc-pressure-cpu-memory-io-and-pressure-stall-information.md)

- **Remember:** PSI some measures time with at least one task stalled; full measures simultaneous stall of all non-idle tasks; total is microseconds.
- **Recall anchor:** Read /proc/pressure/cpu, memory, io if accessible; compare same scope and interval; avg10/60/300 are smoothed percentages.
- **Check yourself:** System CPU full is undefined (may be zero for compatibility); cgroup CPU full differs. PSI is not utilization. Missing access stays pending.

### SC08 — GPU Monitoring and Accelerator Compatibility

#### [29-nvidia-smi-gpu-inventory-utilization-memory-and-temperature.md](SC08-GPU-Monitoring-and-Accelerator-Compatibility/29-nvidia-smi-gpu-inventory-utilization-memory-and-temperature.md)

- **Remember:** GPU capacity, activity, memory occupancy and temperature answer different questions. Device index/name/driver describe visibility, not runtime success.
- **Recall anchor:** nvidia-smi -L; nvidia-smi --help-query-gpu; read supported query fields only on dedicated authorized GPU.
- **Check yourself:** Memory.used / total measures occupancy, not memory traffic; no universal thermal threshold. No actual GPU needed for analytical exercise.

#### [30-nvidia-smi-processes-query-gpu-and-sampling.md](SC08-GPU-Monitoring-and-Accelerator-Compatibility/30-nvidia-smi-processes-query-gpu-and-sampling.md)

- **Remember:** Process attribution and bounded time sampling help connect GPU activity to job progress; sample windows are vendor-defined.
- **Recall anchor:** nvidia-smi --query-gpu=index,utilization.gpu,memory.used --format=csv if supported; max three bounded samples; compute-process query only if authorized.
- **Check yourself:** N/A is unavailable, not zero. Sampling at 1 s is not proof the device integrates exactly 1 s; avoid endless polling.

#### [31-nvidia-smi-topology-and-gpu-interconnect-awareness.md](SC08-GPU-Monitoring-and-Accelerator-Compatibility/31-nvidia-smi-topology-and-gpu-interconnect-awareness.md)

- **Remember:** PCIe/NVLink and CPU/NUMA affinity describe transfer paths; physical topology and effective bandwidth differ.
- **Recall anchor:** nvidia-smi topo -m if supported; compare with lscpu/NUMA inventory under same environment scope.
- **Check yourself:** A link type is not a measured transfer rate. Do not infer multi-GPU scaling or change placement here.

#### [32-rocm-smi-amd-smi-and-vendor-specific-gpu-tool-awareness.md](SC08-GPU-Monitoring-and-Accelerator-Compatibility/32-rocm-smi-amd-smi-and-vendor-specific-gpu-tool-awareness.md)

- **Remember:** AMD SMI and legacy ROCm SMI are version/vendor-specific monitoring interfaces; metric names need definition and units.
- **Recall anchor:** amd-smi list; amd-smi metric --help; rocm-smi --help only for installed supported tools.
- **Check yourself:** Do not equate AMD busy% to NVIDIA activity% without definitions/windows; no settings changes. Mark missing hardware as pending.

#### [33-gpu-driver-runtime-compatibility-and-device-visibility.md](SC08-GPU-Monitoring-and-Accelerator-Compatibility/33-gpu-driver-runtime-compatibility-and-device-visibility.md)

- **Remember:** Driver, supported CUDA/ROCm interface, installed toolkit, device visibility and application runtime compatibility are separate layers.
- **Recall anchor:** command -v nvcc; nvcc --version or hipcc --version if installed; compare approved driver and runtime/device scope.
- **Check yourself:** Driver-reported CUDA compatibility is not installed toolkit or application readiness. No driver installation just for this module.

### SC09 — Resource Bottlenecks and Process Failure Diagnosis

#### [34-cpu-bound-memory-bound-io-bound-and-network-bound-workloads.md](SC09-Resource-Bottlenecks-and-Process-Failure-Diagnosis/34-cpu-bound-memory-bound-io-bound-and-network-bound-workloads.md)

- **Remember:** Bottleneck means constrained progress under a defined workload, not simply a large metric. Competing CPU, memory, disk, network and GPU limits may coexist.
- **Recall anchor:** Pick utilization/saturation/error and workload-progress evidence per resource; compare same work before/after one authorized change.
- **Check yourself:** A single hot core may constrain a job despite low host CPU. Propose a test that could disprove each lead.

#### [35-out-of-memory-swap-thrashing-and-memory-leak-symptoms.md](SC09-Resource-Bottlenecks-and-Process-Failure-Diagnosis/35-out-of-memory-swap-thrashing-and-memory-leak-symptoms.md)

- **Remember:** OOM may occur at host, cgroup or application/accelerator allocation scope. Leak suspicion requires repeatable retained growth, not one high RSS.
- **Recall anchor:** free -b; vmstat 1 4; target RSS; mapped memory.events and memory PSI; relevant authorized logs.
- **Check yourself:** Distinguish cache, growing work, allocation failure and thrashing; never induce OOM or swap exhaustion.

#### [36-disk-full-inode-full-and-deleted-open-file-incidents.md](SC09-Resource-Bottlenecks-and-Process-Failure-Diagnosis/36-disk-full-inode-full-and-deleted-open-file-incidents.md)

- **Remember:** Capacity can fail via blocks, inodes, quota or hidden open references; compare the actual target filesystem.
- **Recall anchor:** df -Pk .; df -Pi .; du -sk .; scoped lsof if allowed.
- **Check yourself:** No arbitrary deletion, truncation or disk filling. Verify fixture path/mount and safe cleanup; free capacity is not throughput.

#### [37-high-load-low-cpu-and-blocked-io-diagnosis.md](SC09-Resource-Bottlenecks-and-Process-Failure-Diagnosis/37-high-load-low-cpu-and-blocked-io-diagnosis.md)

- **Remember:** High load with low execution activity can reflect blocked tasks or scope mismatch. Uninterruptible sleep is a state, not the device diagnosis.
- **Recall anchor:** uptime, vmstat, target ps, interval iostat and io PSI; link with progress and relevant error logs.
- **Check yourself:** wa alone cannot prove disk bottleneck. Compare queue/latency/device identity; consider cgroup throttling and other waits.

#### [38-stuck-processes-zombies-orphans-and-signal-diagnosis.md](SC09-Resource-Bottlenecks-and-Process-Failure-Diagnosis/38-stuck-processes-zombies-orphans-and-signal-diagnosis.md)

- **Remember:** A stuck task may wait for I/O or synchronization; an exited zombie needs parent reaping; orphan adoption is distinct.
- **Recall anchor:** ps -p "$p" -o pid,ppid,stat,comm; pstree -p "$$" for owned scope; confirm child identity before any signal.
- **Check yourself:** Do not kill zombies or unrelated parents. TERM delivery is not exit verification; stop on unresolved D state and escalate.

### SC10 — Application Network and Service Troubleshooting

#### [39-permission-denied-path-not-found-and-executable-errors.md](SC10-Application-Network-and-Service-Troubleshooting/39-permission-denied-path-not-found-and-executable-errors.md)

- **Remember:** Path traversal, permissions/ACL/MAC, interpreter, executable format and mount restrictions can independently prevent execution.
- **Recall anchor:** stat, namei -l and file on known private synthetic paths; record exact stderr/status; compare expected file/interpreter.
- **Check yourself:** Do not chmod 777 or disable security. Fix only approved synthetic state; verify same intended command and unchanged contents.

#### [40-port-conflicts-dns-failures-and-connection-timeouts.md](SC10-Application-Network-and-Service-Troubleshooting/40-port-conflicts-dns-failures-and-connection-timeouts.md)

- **Remember:** Separate name resolution, routing, TCP connect, HTTP status and application body; port ownership matters.
- **Recall anchor:** getent hosts localhost; ip -s link show lo; ss -ltn filtered to owned port; bounded curl to verified loopback only.
- **Check yourself:** Connection refused differs from timeout; HTTP 200 does not prove health. No external traffic or arbitrary listener termination.

#### [41-systemd-failed-service-and-log-correlated-troubleshooting.md](SC10-Application-Network-and-Service-Troubleshooting/41-systemd-failed-service-and-log-correlated-troubleshooting.md)

- **Remember:** systemd unit state, exit code and dependency errors can differ from client-visible readiness. Correlate logs with change and request time.
- **Recall anchor:** systemctl show "$unit" for approved test unit; journalctl -u "$unit" -b -n 30 --no-pager; independent health/body check.
- **Check yourself:** No restart of real services. Save original state and rollback plan before approved synthetic fix; running is not ready.

### SC11 — ML Training and AI Inference Performance

#### [42-training-job-slowdown-gpu-starvation-and-data-loading-bottlenecks.md](SC11-ML-Training-and-AI-Inference-Performance/42-training-job-slowdown-gpu-starvation-and-data-loading-bottlenecks.md)

- **Remember:** Training pipeline includes loading/preprocessing, transfer, compute, synchronization and checkpoints; slowest stage can limit overlapped throughput.
- **Recall anchor:** Reuse Project 02 five-unit wait proxy; fixed records, stage timings, correct count/hash and matched three trials.
- **Check yourself:** Low GPU activity can mean data wait, quota, synchronization or sampling. Sleep proxies do not train a model; compare correctness as well as time.

#### [43-inference-latency-throughput-and-resource-saturation-basics.md](SC11-ML-Training-and-AI-Inference-Performance/43-inference-latency-throughput-and-resource-saturation-basics.md)

- **Remember:** Inference latency includes queueing and processing from specified client boundary; throughput counts completions per window; concurrency counts in-flight work.
- **Recall anchor:** Reuse Project 03 curl/jq health contract and request records; success-only latency, errors across all attempts; TTFT only if streaming measured.
- **Check yourself:** Do not mix request/s and token/s or infer concurrency from completion timestamps. Small p95 is descriptive, not a production SLO.

### SC12 — Controlled Benchmarking Incident Response and Recovery

#### [44-controlled-benchmarking-with-fio-and-stress-ng-awareness.md](SC12-Controlled-Benchmarking-Incident-Response-and-Recovery/44-controlled-benchmarking-with-fio-and-stress-ng-awareness.md)

- **Remember:** A benchmark isolates defined work and measures comparable outcomes; tool identity, file target, block size, queue depth, cache and repetitions matter.
- **Recall anchor:** fio/stress-ng planning only until Tier D admission. Verify executable and exact regular-file target; review lesson and caps.
- **Check yourself:** No raw devices, destructive load or deliberate exhaustion; cap by owner and stop on warnings. Higher IOPS is not proof of improved application progress.

#### [45-incident-triage-hypothesis-evidence-and-root-cause-analysis.md](SC12-Controlled-Benchmarking-Incident-Response-and-Recovery/45-incident-triage-hypothesis-evidence-and-root-cause-analysis.md)

- **Remember:** Triage establishes impact, scope, timeline, hypotheses and discriminating tests. Correlation, trigger, contributing factor and verified cause differ.
- **Recall anchor:** Use the smallest safe evidence collection; timestamp/ID, scope, log, metric, predicted counterevidence and test result.
- **Check yourself:** Root cause can remain unknown even if impact mitigated. Preserve evidence; no guess disguised as verified finding.

#### [46-safe-remediation-rollback-verification-and-postmortems.md](SC12-Controlled-Benchmarking-Incident-Response-and-Recovery/46-safe-remediation-rollback-verification-and-postmortems.md)

- **Remember:** Remediation reduces impact or removes cause; rollback restores a known state where possible; functional and performance recovery are separate tests.
- **Recall anchor:** Save synthetic configuration and evidence, define rollback/stop rule, make one approved change and independently repeat baseline workload.
- **Check yourself:** Restart success is not recovery; check correctness, latency/errors, resources, regressions and cleanup; blameless postmortem with action owners.

## 5. Formula and unit revision sheet

All numbers here are ILLUSTRATIVE inputs and CALCULATED outputs (or stated SIMULATED fixture calculations), not observations. Match numerator and denominator; do not apply the formulas to missing data or incomparable scopes.

| Metric | Formula and example | Interpretation guard |
|---|---|---|
| Decimal/binary bytes | 1 MB = 1,000,000 B; 1 MiB = 1,048,576 B; 8 GiB = 8192 MiB | Read actual command unit; bits ≠ bytes. |
| CPU busy share | Δbusy ticks / Δtotal accounted ticks × 100; 750/1000 = 75% | State idle/iowait/steal policy; no double-count guest fields; reject counter resets. |
| Task CPU | ΔCPU seconds / Δelapsed s × 100; 3/2 = 150% of one CPU | Not 150% of host; four full eligible CPUs imply 37.5% nominal capacity, subject to quotas. |
| Available RAM | 3 GiB/8 GiB ×100 = 37.5% | Estimate, not guaranteed allocatable cgroup memory. |
| Storage busy time | 600 ms/1000 ms ×100 = 60% | Not universal saturation of parallel devices. |
| IOPS | 1000 completions/2 s = 500/s | Block requests, not application records. |
| Storage throughput | 1000 × 4096 B /2 s = 2,048,000 B/s = 1.953125 MiB/s | Actual counted bytes; cache and layer matter. |
| Mean latency | (2 + 4 + 6) ms/3 = 4 ms | Match population; tail may be more important. |
| Approximate queue/concurrency | λ × W = 500/s × 0.004 s = 2 | Little's law for stable matched average system boundary; not a snapshot identity. |
| Network throughput | 12,500,000 B × 8 /2 s = 50 Mbit/s | One interface/direction; not application goodput. |
| GPU memory occupancy | 4096/8192 MiB ×100 = 50% | Not GPU activity or bandwidth utilization. |
| CPU quota | 50,000 µs/100,000 µs = 0.5 CPU equivalent | Not dedicated core; hierarchy, affinity and policy affect capacity. |
| Throttled periods | Δnr_throttled/Δnr_periods = 10/20 = 50% | Counted bandwidth periods, not percent wall time stalled. |
| PSI custom interval | Δtotal µs /(elapsed s × 1,000,000) ×100; 300,000/10,000,000 = 3% | Not avg10 and not utilization. |
| IPC | 2,000,000 instructions/1,000,000 cycles = 2 | Same event domain, supported counted/scaled events. |
| Successful throughput | 120/4 s = 30 successes/s | Use actual window, report attempted and failed counts separately. |
| Error fraction | 2/100 ×100 = 2% | All attempts; include transport/parse/contract failures; malformed evidence separately. |
| Speedup/time reduction | 300/150 ms = 2×; (300−150)/300 = 50% | Fixed correct work; no claim about real ML from proxy. |
| Cost per success | illustrative ₹12 / 60 successes = ₹0.20/success | Explicit time/cost boundary, no real price claim; undefined if zero success. |

### 5.1 Three calculation checkpoints

**Fixture B (SIMULATED):** 10 s scoped cgroup v2 window; quota 50000/100000 µs = 0.5 CPU equivalent. Periods 100→120 and throttled periods 10→20: 50% counted periods throttled. Memory current 384→448 MiB, limit 512 MiB: arithmetic difference 64 MiB, not guaranteed headroom. `oom_kill` unchanged 0→0: no new event in this counter, not proof no application allocation failure. Memory PSI some total 1000000→1300000 µs gives 3%; full 100000→120000 gives 0.2%. Separate quota and memory leads; do not alter limits.

**Fixture D (SIMULATED):** displayed GPU activities 10,90,20 → arithmetic mean 40%; revised 55,65 → 60%. Used 4096/8192 MiB both phases → 50% occupancy. Revised memory activity has one N/A: exclude it, report valid count 1, not a zero. Serial proxy step 200+100=300 ms vs 50+100=150 ms; 3.33 vs 6.67 steps/s expected under nonoverlap. Real pipelines can overlap; require actual timing and equal outputs.

```text
Illustrative serial step time (each = roughly 50 ms)
baseline |LLLL|CC| 300 ms
revised  |L|CC|   150 ms
L = loader wait proxy; C = compute wait proxy (not GPU computation)
```

**Fixture E (SIMULATED):** success latencies [100,110,130,300,500] ms; one failed 503 at 800 ms; five-second completion window. Success-only median third value = 130 ms; nearest-rank p95 index ceil(0.95×5)=5 → 500 ms. Success throughput = 5/5 = 1/s; errors = 1/6 ≈ 16.67%. Report the failed attempt's latency separately and validate unique IDs/fields. Zero successes → success latency unavailable, not 0 ms. Completion timestamps alone cannot recover queue time, arrival rate or concurrency. Tiny p95 is descriptive only.

```text
Success-only sorted latency, SIMULATED (one # = 50 ms)
100 | ##
110 | ##   (rounded for display)
130 | ###  (rounded for display)
300 | ######
500 | ##########
      median = 130 ms; nearest-rank p95 = 500 ms
```

Recompute the examples without looking, then alter one numerator and explain how the denominator/scope changes. Use actual elapsed time for live measurements, not scheduled sleep duration.

## 6. Diagnostic reasoning synthesis

```text
symptom -> scope + impact + expected output
   -> inventory + baseline -> aligned resource and progress evidence
   -> two or more testable explanations -> discriminating safe test
   -> verified finding OR unknown + next test
   -> approved minimal correction + rollback -> functional check
   -> matched performance + error/regression check -> cleanup + postmortem
```

| Symptom | Evidence that increases suspicion | Competing explanation and next discriminating check |
|---|---|---|
| Low aggregate CPU, slow job | One core busy and progress slow (Fixture A-serial) | Quota or synchronization; compare eligible CPUs, per-task activity, cgroup deltas and stage time. |
| High load, low busy CPU | Blocked tasks, rising await/queue, lower progress (A-io) | Other uninterruptible waits or mismatched scope; correlate target state, exact device and io PSI. |
| Low available memory, swap traffic | Repeated paging, stalls and slower progress (A-memory) | Cache growth, growing workload, cgroup cap; compare matched phases and event deltas, not declare leak. |
| Filesystem space low | Blocks vs inodes vs quota vs deleted-open handle | Compare same mount; inspect own FDs only; restore only authorized fixture. |
| GPU underactive | Loader-stage wait exceeds compute proxy time | CPU quota, host-device transfer, synchronization or metric sampling; control one stage and verify output. |
| HTTP 200, invalid/degraded body | Application contract failed | Transport success only; inspect scoped request logs and known-good fixture, then check both health and inference response. |
| Driver/device unavailable | Missing or unsupported vendor query/runtime | Permission, guest passthrough, toolkit mismatch; stop rather than changing drivers. |
| Kernel/thermal warning | New time-aligned warning and progress loss | Hardware-specific limits and other workload effects; stop, preserve evidence, escalate. |

### 6.1 What to remember about AI workload stages

Training: input → loader/preprocess → host-to-device transfer → compute → synchronization → checkpoint/progress. In a strictly serial proxy, stage times add; in an overlapped pipeline the critical stage and dependencies matter. CPU, disk and network can starve the GPU. More workers may increase memory and storage pressure; batch size changes can change semantic workload and memory needs. Compare identical inputs, result oracle and measured progress. A higher GPU activity reading is not sufficient proof of faster correct training.

Inference: client → connect → queue → request preprocessing → execution → response/serialization → client completion. End-to-end latency differs from server execution time; TTFT (first token minus request start, defined streaming boundary) and token throughput need token-event measurements, not mock JSON completion. Count successes under the documented body contract and include all attempts in errors. Batching can trade throughput against waiting/tail latency; headroom has cost but reduces saturation risk. The module deliberately stops before real model serving, KV-cache optimization, distributed training, CUDA coding or production SRE authority.

### 6.2 Incident and recovery revision

Record UTC start/detection, scope/impact, last known good state, first error, change, evidence IDs, decision, mitigation and independently verified recovery. Distinguish trigger (event), symptom (observed failure), contributing factor (increased likelihood/impact) and verified cause (supported by discriminating test). An unknown root cause is legitimate. Before a safe change, preserve evidence/config, define exact target, owner approval, expected result, rollback and stop criteria. Verify same input, expected output/body, error fraction, latency/range and resource context; check no new failures and cleanup. Do not equate successful restart with permanent resolution. Postmortem: impact, timeline, evidence, causes/uncertainty, corrective/preventive actions, owner, due date and verification. Focus on systems and evidence, not blame.

### 6.3 Engineering trade-offs

| Decision | Benefit | Cost / limitation |
|---|---|---|
| Finer sampling | More temporal detail | More overhead, storage and false precision; cannot recover events below underlying resolution. |
| Trace/profile | Direct mechanism clues | Permission, privacy and observer effects; use only owned bounded tasks. |
| Extra CPU/data workers | May increase progress | More memory, scheduling, I/O and cost; bottleneck can move. |
| Caching | Lower repeated I/O | RAM use, warm/cold differences and correctness constraints. |
| Higher batch/concurrency | Potential throughput | Queue/tail latency, resource pressure and errors. |
| VM/container portability | Reproducible setup | Masked topology/counters and scope differences. |
| Immediate mitigation | Shorter impact | Can erase causal evidence; capture minimal safe evidence first. |
| More capacity | Headroom and reliability | Expense and possible unused capacity; measure cost per correct completed work. |

## 7. Personal learning-record system

Create a private learner notebook or copy the following template into your own working notes. This is a record of learning, not an author-side QA checklist. Maintain **one record per lesson**, linked by exact filename and unique note ID. Preserve previous attempts; append correction/retest rather than silently overwriting raw evidence. Use the lesson index below to track which records exist. An empty row is not completed. No learner evidence has been prefilled.

```text
Note ID / exact lesson path / date / attempt:
Prerequisite knowledge and admission check (G0 / relevant gate):
Concept in my own words / why it matters:
Mechanism diagram or resource-flow sketch:
Command choice, tool version, manual/version checked:
Predicted fields, behavior and exit status:
Actual command or fixture ID / evidence label:
UTC / actual sample window / scope / metric unit / denominator:
Observed result or labeled alternative / raw private evidence ID:
Independent calculation / expected oracle / test outcome:
Hypothesis and alternative / discriminating evidence / uncertainty:
Safety tier / authorization / caps / stop rule / cleanup result:
Mistake / correction / fresh replay result:
Engineering relevance / trade-off / next revision action:
Sanitized evidence ID / reviewer or independent verification:
Mastery status: NOT ASSESSED | PASS | FAIL | PENDING/BLOCKED | CONCEPTUAL-ONLY
Optional unsupported item (if applicable) / reason / next safe step:
```

### 7.1 Lesson record index (46 entries)

| Lesson (original order) | Note ID | Date | Evidence ID | Gate / status | Next revision |
|---|---|---|---|---|---|
| [01 — resource model cpu memory storage network and accelerators](SC01-Performance-Fundamentals-and-System-Baselines/01-resource-model-cpu-memory-storage-network-and-accelerators.md) | LN-01 | — | — | G1 / Not assessed | — |
| [02 — measurement baselines units sampling and observer overhead](SC01-Performance-Fundamentals-and-System-Baselines/02-measurement-baselines-units-sampling-and-observer-overhead.md) | LN-02 | — | — | G1 / Not assessed | — |
| [03 — uptime w load average and linux pressure](SC01-Performance-Fundamentals-and-System-Baselines/03-uptime-w-load-average-and-linux-pressure.md) | LN-03 | — | — | G1 / Not assessed | — |
| [04 — ps process tree pstree and process states](SC02-Process-Inspection-Signals-and-Scheduling/04-ps-process-tree-pstree-and-process-states.md) | LN-04 | — | — | G2 / Not assessed | — |
| [05 — pgrep pkill kill signals and graceful termination](SC02-Process-Inspection-Signals-and-Scheduling/05-pgrep-pkill-kill-signals-and-graceful-termination.md) | LN-05 | — | — | G2 / Not assessed | — |
| [06 — top htop and per process resource observation](SC02-Process-Inspection-Signals-and-Scheduling/06-top-htop-and-per-process-resource-observation.md) | LN-06 | — | — | G2 / Not assessed | — |
| [07 — nice renice and cpu scheduling priority](SC02-Process-Inspection-Signals-and-Scheduling/07-nice-renice-and-cpu-scheduling-priority.md) | LN-07 | — | — | G2 / Not assessed | — |
| [08 — lscpu nproc and cpu topology](SC03-CPU-Memory-and-System-Activity-Monitoring/08-lscpu-nproc-and-cpu-topology.md) | LN-08 | — | — | G3 / Not assessed | — |
| [09 — proc cpuinfo meminfo and process status](SC03-CPU-Memory-and-System-Activity-Monitoring/09-proc-cpuinfo-meminfo-and-process-status.md) | LN-09 | — | — | G3 / Not assessed | — |
| [10 — free available memory page cache and swap](SC03-CPU-Memory-and-System-Activity-Monitoring/10-free-available-memory-page-cache-and-swap.md) | LN-10 | — | — | G3 / Not assessed | — |
| [11 — vmstat memory paging run queue and io wait](SC03-CPU-Memory-and-System-Activity-Monitoring/11-vmstat-memory-paging-run-queue-and-io-wait.md) | LN-11 | — | — | G3 / Not assessed | — |
| [12 — pidstat per process cpu memory and io](SC03-CPU-Memory-and-System-Activity-Monitoring/12-pidstat-per-process-cpu-memory-and-io.md) | LN-12 | — | — | G3 / Not assessed | — |
| [13 — mpstat per core utilization and cpu imbalance](SC03-CPU-Memory-and-System-Activity-Monitoring/13-mpstat-per-core-utilization-and-cpu-imbalance.md) | LN-13 | — | — | G3 / Not assessed | — |
| [14 — sar system activity and historical metrics](SC03-CPU-Memory-and-System-Activity-Monitoring/14-sar-system-activity-and-historical-metrics.md) | LN-14 | — | — | G3 / Not assessed | — |
| [15 — iostat device latency utilization and throughput](SC04-Storage-IO-Open-Files-and-File-Descriptors/15-iostat-device-latency-utilization-and-throughput.md) | LN-15 | — | — | G4 / Not assessed | — |
| [16 — iotop and per process disk io](SC04-Storage-IO-Open-Files-and-File-Descriptors/16-iotop-and-per-process-disk-io.md) | LN-16 | — | — | G4 / Not assessed | — |
| [18 — lsof open files deleted files and descriptors](SC04-Storage-IO-Open-Files-and-File-Descriptors/18-lsof-open-files-deleted-files-and-descriptors.md) | LN-18 | — | — | G4 / Not assessed | — |
| [19 — proc pid fd and file descriptor exhaustion](SC04-Storage-IO-Open-Files-and-File-Descriptors/19-proc-pid-fd-and-file-descriptor-exhaustion.md) | LN-19 | — | — | G4 / Not assessed | — |
| [17 — lsblk lspci lsusb and hardware inventory](SC05-Hardware-Inventory-Kernel-Errors-and-Device-Health/17-lsblk-lspci-lsusb-and-hardware-inventory.md) | LN-17 | — | — | G5 / Not assessed | — |
| [26 — dmesg journalctl kernel and hardware errors](SC05-Hardware-Inventory-Kernel-Errors-and-Device-Health/26-dmesg-journalctl-kernel-and-hardware-errors.md) | LN-26 | — | — | G5 / Not assessed | — |
| [27 — sensors temperature and thermal throttling awareness](SC05-Hardware-Inventory-Kernel-Errors-and-Device-Health/27-sensors-temperature-and-thermal-throttling-awareness.md) | LN-27 | — | — | G5 / Not assessed | — |
| [28 — smartctl nvme smart log and drive health awareness](SC05-Hardware-Inventory-Kernel-Errors-and-Device-Health/28-smartctl-nvme-smart-log-and-drive-health-awareness.md) | LN-28 | — | — | G5 / Not assessed | — |
| [20 — strace system call tracing on owned processes](SC06-System-Call-Tracing-Profiling-and-NUMA/20-strace-system-call-tracing-on-owned-processes.md) | LN-20 | — | — | G6 / Not assessed | — |
| [21 — time real user system and repeatable measurements](SC06-System-Call-Tracing-Profiling-and-NUMA/21-time-real-user-system-and-repeatable-measurements.md) | LN-21 | — | — | G6 / Not assessed | — |
| [22 — perf stat and hardware counter awareness](SC06-System-Call-Tracing-Profiling-and-NUMA/22-perf-stat-and-hardware-counter-awareness.md) | LN-22 | — | — | G6 / Not assessed | — |
| [23 — numactl lstopo and numa locality awareness](SC06-System-Call-Tracing-Profiling-and-NUMA/23-numactl-lstopo-and-numa-locality-awareness.md) | LN-23 | — | — | G6 / Not assessed | — |
| [24 — cgroup resource limits cpu memory and oom events](SC07-Resource-Limits-and-Pressure-Monitoring/24-cgroup-resource-limits-cpu-memory-and-oom-events.md) | LN-24 | — | — | G7 / Not assessed | — |
| [25 — proc pressure cpu memory io and pressure stall information](SC07-Resource-Limits-and-Pressure-Monitoring/25-proc-pressure-cpu-memory-io-and-pressure-stall-information.md) | LN-25 | — | — | G7 / Not assessed | — |
| [29 — nvidia smi gpu inventory utilization memory and temperature](SC08-GPU-Monitoring-and-Accelerator-Compatibility/29-nvidia-smi-gpu-inventory-utilization-memory-and-temperature.md) | LN-29 | — | — | G8 / Not assessed | — |
| [30 — nvidia smi processes query gpu and sampling](SC08-GPU-Monitoring-and-Accelerator-Compatibility/30-nvidia-smi-processes-query-gpu-and-sampling.md) | LN-30 | — | — | G8 / Not assessed | — |
| [31 — nvidia smi topology and gpu interconnect awareness](SC08-GPU-Monitoring-and-Accelerator-Compatibility/31-nvidia-smi-topology-and-gpu-interconnect-awareness.md) | LN-31 | — | — | G8 / Not assessed | — |
| [32 — rocm smi amd smi and vendor specific gpu tool awareness](SC08-GPU-Monitoring-and-Accelerator-Compatibility/32-rocm-smi-amd-smi-and-vendor-specific-gpu-tool-awareness.md) | LN-32 | — | — | G8 / Not assessed | — |
| [33 — gpu driver runtime compatibility and device visibility](SC08-GPU-Monitoring-and-Accelerator-Compatibility/33-gpu-driver-runtime-compatibility-and-device-visibility.md) | LN-33 | — | — | G8 / Not assessed | — |
| [34 — cpu bound memory bound io bound and network bound workloads](SC09-Resource-Bottlenecks-and-Process-Failure-Diagnosis/34-cpu-bound-memory-bound-io-bound-and-network-bound-workloads.md) | LN-34 | — | — | G9 / Not assessed | — |
| [35 — out of memory swap thrashing and memory leak symptoms](SC09-Resource-Bottlenecks-and-Process-Failure-Diagnosis/35-out-of-memory-swap-thrashing-and-memory-leak-symptoms.md) | LN-35 | — | — | G9 / Not assessed | — |
| [36 — disk full inode full and deleted open file incidents](SC09-Resource-Bottlenecks-and-Process-Failure-Diagnosis/36-disk-full-inode-full-and-deleted-open-file-incidents.md) | LN-36 | — | — | G9 / Not assessed | — |
| [37 — high load low cpu and blocked io diagnosis](SC09-Resource-Bottlenecks-and-Process-Failure-Diagnosis/37-high-load-low-cpu-and-blocked-io-diagnosis.md) | LN-37 | — | — | G9 / Not assessed | — |
| [38 — stuck processes zombies orphans and signal diagnosis](SC09-Resource-Bottlenecks-and-Process-Failure-Diagnosis/38-stuck-processes-zombies-orphans-and-signal-diagnosis.md) | LN-38 | — | — | G9 / Not assessed | — |
| [39 — permission denied path not found and executable errors](SC10-Application-Network-and-Service-Troubleshooting/39-permission-denied-path-not-found-and-executable-errors.md) | LN-39 | — | — | G10 / Not assessed | — |
| [40 — port conflicts dns failures and connection timeouts](SC10-Application-Network-and-Service-Troubleshooting/40-port-conflicts-dns-failures-and-connection-timeouts.md) | LN-40 | — | — | G10 / Not assessed | — |
| [41 — systemd failed service and log correlated troubleshooting](SC10-Application-Network-and-Service-Troubleshooting/41-systemd-failed-service-and-log-correlated-troubleshooting.md) | LN-41 | — | — | G10 / Not assessed | — |
| [42 — training job slowdown gpu starvation and data loading bottlenecks](SC11-ML-Training-and-AI-Inference-Performance/42-training-job-slowdown-gpu-starvation-and-data-loading-bottlenecks.md) | LN-42 | — | — | G11 / Not assessed | — |
| [43 — inference latency throughput and resource saturation basics](SC11-ML-Training-and-AI-Inference-Performance/43-inference-latency-throughput-and-resource-saturation-basics.md) | LN-43 | — | — | G11 / Not assessed | — |
| [44 — controlled benchmarking with fio and stress ng awareness](SC12-Controlled-Benchmarking-Incident-Response-and-Recovery/44-controlled-benchmarking-with-fio-and-stress-ng-awareness.md) | LN-44 | — | — | G12 / Not assessed | — |
| [45 — incident triage hypothesis evidence and root cause analysis](SC12-Controlled-Benchmarking-Incident-Response-and-Recovery/45-incident-triage-hypothesis-evidence-and-root-cause-analysis.md) | LN-45 | — | — | G12 / Not assessed | — |
| [46 — safe remediation rollback verification and postmortems](SC12-Controlled-Benchmarking-Incident-Response-and-Recovery/46-safe-remediation-rollback-verification-and-postmortems.md) | LN-46 | — | — | G12 / Not assessed | — |

### 7.2 Laboratory and project learning record

Use the associated lab/project document as the task and acceptance authority. For each, retain actual admission, inputs, commands/status, raw and sanitized evidence, calculations, independent result, failed cases, cleanup and unresolved gaps. One successful guided trial does not establish independent skill.

| Activity | Focus of learning record | Evidence / status |
|---|---|---|
| [01-collect-cpu-memory-disk-and-network-baseline.md](Labs/01-collect-cpu-memory-disk-and-network-baseline.md) | Scoped baseline, actual intervals and comparable workload | — / Not assessed |
| [02-identify-cpu-bound-vs-io-bound-synthetic-workloads.md](Labs/02-identify-cpu-bound-vs-io-bound-synthetic-workloads.md) | Progress vs CPU and I/O, competing hypothesis | — / Not assessed |
| [03-process-tree-signals-and-graceful-job-cleanup.md](Labs/03-process-tree-signals-and-graceful-job-cleanup.md) | Owned process tree, signal and wait/reap | — / Not assessed |
| [04-investigate-file-descriptor-and-disk-capacity-issues-in-sandbox.md](Labs/04-investigate-file-descriptor-and-disk-capacity-issues-in-sandbox.md) | Capacity vs descriptors, safe fixture only | — / Not assessed |
| [05-trace-owned-process-and-correlate-log-events.md](Labs/05-trace-owned-process-and-correlate-log-events.md) | Trace errno and log correlation, restricted access | — / Not assessed |
| [06-sample-gpu-utilization-and-memory-or-use-recorded-metrics.md](Labs/06-sample-gpu-utilization-and-memory-or-use-recorded-metrics.md) | GPU metric scope or labeled synthetic alternative | — / Not assessed |
| [07-troubleshoot-failed-service-and-port-conflict.md](Labs/07-troubleshoot-failed-service-and-port-conflict.md) | Service/port diagnosis, application contract | — / Not assessed |
| [08-build-incident-timeline-and-validate-remediation.md](Labs/08-build-incident-timeline-and-validate-remediation.md) | Timeline, corrective action, independent recovery | — / Not assessed |
| [01-linux-system-health-and-resource-monitoring-toolkit.md](Projects/01-linux-system-health-and-resource-monitoring-toolkit.md) | Toolkit: core rows, parser tests, missing status, prior report, manifest | — / Not assessed |
| [02-ml-training-job-resource-bottleneck-investigation.md](Projects/02-ml-training-job-resource-bottleneck-investigation.md) | Training: five records, matched trials, stage timings, two alternatives, rollback | — / Not assessed |
| [03-ai-inference-host-incident-response-and-performance-report.md](Projects/03-ai-inference-host-incident-response-and-performance-report.md) | Inference: baseline/incident/recovery, contract errors, metrics, postmortem | — / Not assessed |

### 7.3 Evidence index and mistake ledger

| Evidence ID | Note/run ID | Label | UTC / window | Scope and metric/unit | Status | Private artifact pointer | Sanitized summary ID |
|---|---|---|---|---|---|---|---|
| — | — | — | — | — | — | — | — |

| Attempt ID | Wrong assumption/command | Why it was wrong | Corrected principle | Fresh independent check | Remaining uncertainty |
|---|---|---|---|---|---|
| — | — | — | — | — | — |

Project 01 normalized resource rows use `timestamp, scope, metric, value, unit, window, source, status, evidence_id`. Project 02 adds stage/timing records and independent output identity; Project 03 uses request JSONL, phase/exit ledger and resource rows. Use existing schemas rather than invent a competing report format. Note emission timestamp is not necessarily measurement time. Record scope/window alignment and exact config/input hashes; retain failures and preserve previous valid output where required. Do not copy private evidence into a public repository.

### 7.4 Tool availability and uncertain-claim ledger

| Tool/claim | Expected version/scope | Local version and status | Reason missing or uncertain | Labeled alternative | Next safe verification |
|---|---|---|---|---|---|
| — | — | — | — | — | — |

If a tool is absent, not permitted, or its definition is uncertain, record it instead of guessing or installing. Use Stage 00 official documentation register and exact local manual, with any relevant vendor compatibility documentation. Record your own verification date; do not assume all versions behave identically. Do not turn unresolved claims into observed results.

## 8. Glossary for spaced revision

| Term | Definition / distinction |
|---|---|
| Capacity / utilization | Available service under stated conditions / fraction used over a specified window. |
| Contention / saturation | Competition / demand not immediately served. |
| Pressure | Stall time due to resource scarcity, quantified by PSI where supported. |
| Bottleneck | Constraint limiting correct workload progress. |
| Baseline / gauge / counter / rate | Contextual comparison / level / accumulated count / difference per elapsed time. |
| Observer overhead | Measurement changes the workload or its environment. |
| Load average | Smoothed runnable and uninterruptible task demand, not CPU%. |
| PID / PPID / thread | Process identity / parent identity / schedulable execution context. |
| Zombie / orphan | Exited, unreaped child / child whose original parent exited. |
| Niceness | Ordinary scheduling weight influence, not a guarantee. |
| Affinity / entitlement | Eligible CPU set / actual available resource capacity under restrictions. |
| RSS / VIRT | Resident pages counted for a task / virtual address-space extent; shared pages complicate sums. |
| Page cache / MemAvailable | Cached file data that may be reclaimed / estimate of usable memory without swap. |
| Swap / thrashing | Backing of evicted memory pages / repeated costly paging with little useful progress. |
| OOM | Allocation/exhaustion event whose scope must be identified. |
| Inode / FD | Filesystem object metadata identity / process-local reference handle. |
| IOPS / await / aqu-sz | Completed I/O per second / mean completion time including queue / average queue length. |
| Iowait | CPU accounting category with limitations, not storage request latency. |
| Syscall / errno | User-to-kernel operation / error identifier. |
| PMU / IPC | Performance monitoring unit / instructions per cycle for counted events. |
| NUMA | Non-uniform memory access topology/locality. |
| Cgroup / quota | Hierarchical resource accounting/control group / bandwidth or capacity limit. |
| PSI some/full | At least one stalled task / simultaneous stall of all non-idle tasks; system CPU full special case. |
| GPU activity / occupancy | Vendor-defined execution activity sample / used memory capacity fraction. |
| Runtime compatibility | Driver, runtime, toolkit, hardware and application support are separate requirements. |
| Latency / throughput / concurrency | Time per operation / completed work per time / simultaneous in-flight operations. |
| TTFT / token throughput | Time to first streamed token / tokens per specified window, not request rate. |
| Health vs readiness | Observed response contract / ability to serve expected work; process running is insufficient. |
| Incident / mitigation / rollback | Service/workload impact / reduce impact / restore known state where possible. |
| Verified finding | Conclusion supported by discriminating independent evidence with limitations. |
| Regression / postmortem | New degradation after change / blameless impact, timeline, factors and action record. |

## 9. Common misconceptions to correct before moving on

| Misconception | Correction |
|---|---|
| Load average equals CPU percentage. | Check eligible CPUs, task state, pressure and CPU activity separately. |
| Low free RAM proves a memory problem. | Available memory, reclaim, paging, progress and cgroup constraints matter. |
| All tool output rows are interval measurements. | First vmstat/iostat rates may be boot averages; read version-specific definitions. |
| 100% disk utilization always means device saturation. | Parallel devices can serve concurrent work; queue, latency and progress matter. |
| A successful kill command proves graceful exit. | Verify identity, exit/reap and data correctness. |
| A zombie can be fixed by killing it. | Parent must reap exited child; no arbitrary parent kill. |
| High VRAM occupancy means high GPU compute efficiency. | Capacity, memory activity and kernel execution are distinct. |
| Driver CUDA display proves installed toolkit and functioning framework. | Verify version and actual supported runtime/device path independently. |
| HTTP 200 means successful inference. | Validate JSON/body and expected output under contract. |
| Lower median proves all recovery. | Compare correctness, tails, errors, pressure, range, regression and scope. |
| A missing tool or metric equals zero. | Preserve explicit unavailable/blocked status. |
| A hash or successful command proves truth. | Use independent oracle, scoped evidence and interpretation. |
| Correlation proves root cause. | Use discriminating test; state unknown where evidence insufficient. |
| Synthetic workload proves production capacity. | Synthetic results apply only to their stated proxy/fixture and measurement window. |

## 10. Revision checkpoints and mastery handoff

Use the roadmap's proposed G0–G13 framework. A gate label is a learning checkpoint, not automatic certification. Optional unavailable hardware work may be conceptual-only; required live capability stays pending. Never advance live readiness on a safety, privacy or evidence-integrity failure. No aggregate score can override required project gates. Review [project acceptance](Projects/project-acceptance-criteria.md) and the scheduled [mastery assessment](mastery-assessment.md) for final gate procedure.

| Gate | Unaided explanation or demonstration | Evidence / status |
|---|---|---|
| G0 | Authorization, prerequisites, ordinary-user scope, resource budget and cleanup | — / Not assessed |
| G1 | Baseline, three rate/unit calculations, load vs CPU | — / Not assessed |
| G2 | Owned process identity, state, signal selection and wait/reap | — / Not assessed |
| G3 | Topology, memory accounting and interval/per-core interpretation | — / Not assessed |
| G4 | Capacity, descriptors, I/O units and safe lifecycle | — / Not assessed |
| G5 | Inventory, log/device warnings and escalation | — / Not assessed |
| G6 | Timing, trace errno, IPC/NUMA and observer overhead | — / Not assessed |
| G7 | Cgroup mapping, quota/event deltas and PSI meaning | — / Not assessed |
| G8 | GPU activity vs occupancy, compatibility and fallback labels | — / Not assessed |
| G9 | At least two hypotheses for resource/process incidents | — / Not assessed |
| G10 | Path, permission, socket and application contract diagnosis | — / Not assessed |
| G11 | Fixed-work training stages and request rate/error/latency | — / Not assessed |
| G12 | Bounded benchmark plan, timeline, rollback and independent recovery | — / Not assessed |
| G13 | Eight lab records, three project acceptance dossiers, independent replay and cleanup | — / Not assessed |

For each weak checkpoint, identify the exact lesson, rewrite the concept in your own words, calculate a new example and attempt a fresh safe task without looking at a complete solution. Record the new evidence separately. Use a peer/mentor for independent replay and unseen variation; do not look at answers before initial defense. Suggested revision cadence (ESTIMATED and adjustable): same day, next study session, one week later, then prior to integrated assessment. The original mastery thresholds and mandatory gates are not changed.

### 10.1 Capstone and downstream engineering handoff

Transfer sanitized toolkit/report/evidence manifests, workload stage timings and correctness records, hypothesis matrices, incident runbook, rollback ledger and blameless postmortem to Module 06. Use them in the end-to-end Linux data-to-AI workload operations, multi-host troubleshooting simulation, incident diagnosis and evidence review, capstone rubric, and portfolio evidence/runbook work. Capstone assessment must independently verify readiness.

For software/backend systems, apply scoped latency, errors, process and socket reasoning; for data engineering, apply I/O, memory, and progress metrics; for DevOps/SRE/platform, apply resource headroom, service contract and safe recovery; for ML/MLOps/GenAI/agentic AI and infrastructure, correlate data/compute/accelerator stages and cost per correct outcome. Advanced distributed systems, observability platforms, real model optimization and production change authority belong to later disciplines.

**Exit question:** given an unfamiliar slowdown, can you explain the system path, select the minimum safe evidence, calculate the right metric, reject an alternative hypothesis, preserve correctness and independently verify recovery without claiming unsupported certainty? If not, revisit the recorded gap; do not mark the module mastered.
