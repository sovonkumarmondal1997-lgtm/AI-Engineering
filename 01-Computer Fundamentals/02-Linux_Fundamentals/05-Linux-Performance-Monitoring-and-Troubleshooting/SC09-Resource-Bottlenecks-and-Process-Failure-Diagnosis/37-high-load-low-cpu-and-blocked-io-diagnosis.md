# 37 — High Load, Low CPU and Blocked I/O Diagnosis

**Parent discipline:** `01-Computer Fundamentals/`  
**Parent stage:** `02-Linux_Fundamentals/`  
**Module:** `05-Linux-Performance-Monitoring-and-Troubleshooting/`  
**Subcategory:** `SC09-Resource-Bottlenecks-and-Process-Failure-Diagnosis/`  
**Scheduled file:** 37/66  
**Learning progression:** Theory → metric reconciliation → guided incident analysis → bounded observation → independent diagnosis → mastery verification.

## 1. Purpose and learning outcomes

An ML training job stops advancing while writing a checkpoint. Linux reports load average 8, but the CPU monitor shows only 10% busy CPU. Should you buy more CPU cores, replace the disk, or restart the job? None of these decisions follows from those two measurements alone.

This lesson teaches how to investigate the apparent mismatch. You will distinguish tasks that need CPU service from tasks that cannot make progress until another event occurs, locate the affected dependency, and establish what additional evidence would be required to verify a cause. The objective is correct diagnosis and safe escalation, not forcing a blocked process to disappear.

By the end, you should be able to:

- Explain why Linux load average can be elevated while execution time on CPUs is low.
- Distinguish runnable tasks, interruptible sleepers and uninterruptible waits, including thread-level observations.
- Explain local storage, remote filesystem, memory reclaim, kernel synchronization and resource-control alternatives.
- Correlate `uptime`, `ps`, `vmstat`, `iostat`, PSI and authorized logs, with per-core and cgroup checks where applicable.
- Calculate utilization, request latency relationships, stall fractions and workload progress degradation using compatible measurements.
- Develop and test competing hypotheses, preserve evidence, avoid dangerous probes, and specify appropriate recovery verification.

### 1.1 Prerequisites and entry check

| Upstream learning | Reuse here | Check before continuing |
|---|---|---|
| Stage 0 `08-Operating-Systems-and-Process-Management/`, `06-Storage-Devices-and-Data-Persistence/` | Scheduling, process states, asynchronous devices | Why is a task not necessarily executing instructions while it waits for a disk? |
| Stage 0 `09-Operating-System-Memory-Management/`, `13-Computer-Networks-and-Internet-Fundamentals/`, `15-Virtualization-Containers-and-Cloud-Compute-Foundations/` | Reclaim, network dependency, visibility boundaries | Can a remote filesystem delay a local process without increasing local disk traffic? |
| Stage 0 `17-System-Performance-Measurement-and-Troubleshooting/`; Linux modules 01–04 | Measurement, safe Bash, mounts, logs, cgroups, network diagnostics and provenance | Can you capture exit status and identify the scope of a sample? |
| Module 05 lessons 02–05, 08–15, 20–21, 24–26 | Baseline, states, topology, interval statistics, tracing awareness, quotas, PSI and logs | Explain `r`, `b`, `wa`, `await` and PSI `some` in your own words. |
| [Lesson 34](34-cpu-bound-memory-bound-io-bound-and-network-bound-workloads.md), [lesson 35](35-out-of-memory-swap-thrashing-and-memory-leak-symptoms.md), [lesson 36](36-disk-full-inode-full-and-deleted-open-file-incidents.md) | Bottleneck classification, memory pressure and capacity versus performance | Why does neither high disk utilization nor low free RAM establish the cause of a slowdown? |

Revisit the exact prerequisite lesson if you cannot answer its question. The mandatory roadmap prerequisites for this file are 03, 11, 15, 25 and 34. The additional references above support the diagnostic alternatives rather than impose new modules. The stage's G3 safety and G4 live-lab admission gates still apply. Conceptual exercises may proceed when live access is unavailable; live competency remains pending.

**Scope:** foundational Linux diagnosis, not kernel development, advanced off-CPU profiling, NFS server administration, filesystem repair, cluster recovery or production incident authority. Process lifecycle and signal diagnosis are developed in lesson 38; network/service errors in lessons 40–41; training and inference in 42–43; triage, rollback and postmortems in 45–46.

## 2. Mental model: work waiting versus work executing

Imagine four service desks. Eight customers need service. In one situation all four desks are busy and four customers wait in line. In another, most customers are waiting for documents from an external office, and only one desk is busy. Both situations contain unfinished work, but opening additional desks may help only the first. The analogy is limited: Linux's load average tracks particular scheduling states over time, not all unfinished application requests.

```text
Application task (thread)
         |
         v
     Runnable (R) <-----------------------------+
         |                                      |
         v                                      |
   Scheduled on CPU                             |
         |                                      |
         +--> finishes work                     |
         |                                      |
         +--> blocks on dependency              |
                  |                             |
                  +--> interruptible sleep (S)  |
                  |                             |
                  +--> uninterruptible wait (D) |
                          |                     |
                event/completion/wakeup --------+
```

This is a conceptual state flow, not an exhaustive kernel state machine. Threads are scheduling entities; a single application process may have multiple threads in different states. A syscall can execute briefly on CPU and then block. While it is blocked, the scheduler can run another runnable task. A sleeping task ordinarily consumes no CPU execution time during the sleep itself. Device interrupts, completion processing and other kernel work may still consume CPU elsewhere.

### 2.1 Load average and CPU utilization answer different questions

Linux load averages are exponentially smoothed counts of active scheduling entities: runnable tasks and qualifying uninterruptible tasks. They represent recent activity on roughly one-, five- and fifteen-minute timescales, not arithmetic averages of three exact disjoint windows. The precise kernel accounting includes implementation details and exclusions; not every state flag is a perfect indicator of its contribution. The counts are not normalized by CPU count. Load 8 does not mean 8 CPUs are executing, 800% utilization, or exactly eight blocked tasks right now.

CPU utilization is an accounting of CPU time over an observation interval. For this lesson define **executing/busy CPU** as user + nice + system + hardware IRQ + software IRQ time divided by total non-double-counted CPU time. Exclude idle, I/O wait and steal from the numerator; guest time is already included in user/nice on Linux and must not be added again. Utility labels and definitions can differ, so record the actual formula used. This definition is not a measure of instructions completed or effective computational capacity.

`uptime` may report `load average: 8.00, 5.00, 2.00` (ILLUSTRATIVE). This suggests recent counted activity is elevated relative to the longer time horizon. A later one-second CPU sample could show only 10% executing. That is not necessarily contradictory. The windows differ and blocked tasks may contribute to load without executing. An earlier CPU burst can leave load elevated after the burst ends.

### 2.2 Process state and meaning

| Leading state in `ps stat` | Meaning at observation | Implication for diagnosis |
|---|---|---|
| R | Executing or eligible to run | Check CPU availability, runnable demand, per-core saturation and quota. |
| S | Interruptible sleep | Waiting for a timer, socket, synchronization or other event; may be normal or an application bottleneck. |
| D | Uninterruptible sleep as exposed by Linux | Common in storage/other kernel waits. Investigate dependency; state alone does not identify a physical disk or fault. |
| T/t | Stopped/traced | Investigate intentional suspension or debugger; not evidence of storage wait. |
| Z | Exited, awaiting reaping | Not performing work; see next lesson. |

Additional characters in `STAT` describe properties such as multithreading. For example `Dl` has leading state D; do not filter only exact text `D` if examining a table. Some Linux waits use killable variants that are displayed as D and can respond to a fatal signal; therefore neither “D always ignores every signal” nor “SIGKILL immediately removes D” is correct. The actual wait condition determines when exit can happen. An orphan is a parentage condition, not a separate CPU scheduling state.

A healthy service can wait for incoming connections in S for long periods. A periodic job may be sleeping intentionally. A thread blocked in an interruptible socket read can cause high application latency without increasing the Linux load count in the same way as a qualifying D-state task. Conversely, a short D-state sample during an ordinary successful disk read can be normal. Repeated D observations and loss of useful progress warrant investigation, not an automatic failure verdict.

### 2.3 The CPU accounting example

ILLUSTRATIVE: four equally available logical CPUs, fixed scope, one-second interval. Total accounted capacity is 4 CPU-seconds. Suppose the time categories are:

| Category | CPU-seconds | Share of total |
|---|---:|---:|
| User + nice + kernel + IRQ work | 0.40 | 10% |
| I/O wait | 1.00 | 25% |
| Idle | 2.60 | 65% |
| Steal | 0 | 0% |
| Total | 4.00 | 100% |

CALCULATED: 0.40 / 4.00 × 100 = 10% executing. Using `100 - idle` alone would produce 35%, which here includes I/O wait. Neither value is load average. Four logical CPUs may also share physical execution resources; the calculation is time accounting, not a claim about four independent physical cores.

With the same system, one fully busy logical CPU and three idle CPUs give 1/4 × 100 = 25% aggregate busy. On eight CPUs the same serial thread gives 12.5%. Low aggregate utilization cannot exclude a serial CPU bottleneck.

### 2.4 What CPU I/O wait means — and does not mean

`wa` in `vmstat` and `%iowait` in sysstat tools derive from Linux CPU accounting. The category broadly reflects idle CPU time accounted as waiting on I/O. A task waiting for I/O is not itself running on a CPU; in a multicore system the association of waiting tasks with CPUs is not simple. Kernel accounting can even exhibit decreases in cumulative iowait in some conditions. Do not turn a negative delta into an apparently valid rate.

A 25% iowait value in the example means 1 CPU-second was accounted in that category, not that the disk took 250 ms to answer each request, not that 25% of processes are blocked, and not that the disk is 25% utilized. If other tasks are executing on every CPU while an I/O-dependent job is blocked, the measured iowait may be small. High iowait is a lead, not a device identification mechanism. The kernel's `procs_blocked` accounting (and the corresponding `vmstat b` field) is an I/O-blocking indicator; it is not a universal census of every D-state thread. Do not equate `b`, instantaneous D count and smoothed load.

## 3. Where blocked execution can originate

### 3.1 Local storage and the data path

```text
Owned workload
  |  read / write / fsync / fault
  v
Virtual filesystem and page cache
  |  cache hit may finish without block-device access
  v
Filesystem allocation / metadata / writeback
  v
Block layer and queues
  v
Driver -> controller / virtual disk -> backing storage
  ^                                           |
  +----------- completion or error ------------+
```

This simplified path varies by filesystem, direct/buffered I/O, and storage architecture. A read miss may require a device request. A buffered write can return before the bytes reach stable storage; later writeback, throttling of dirty pages, a metadata operation or explicit `fsync` may make the application wait. Queues can form at several layers. One process's I/O bytes may appear at a different time from device operations due to caching, merging and writeback.

Potential mechanisms include demand exceeding device capacity, a slow individual request, competing workloads, filesystem journal or metadata contention, a congested virtual backing store, transport retries, controller resets and media errors. A slow write is not always a full filesystem; reuse lesson 36 for `ENOSPC`, quota and inode issues. A fast disk is not sufficient if the actual bottleneck lies at another layer.

In steady load, latency can rise because requests wait for service. A device at high utilization but stable low latency and satisfactory workload progress is not necessarily a problem. A device with modest utilization may still impose expensive latency on a serial workload, particularly if only a few requests complete. When completions stop, latency statistics based on completed requests may not reveal the full severity; combine progress, in-flight requests, logs and time. Never conclude that a zero reported `await` with no completions means every outstanding request was instantaneous.

### 3.2 Remote filesystems and network dependence

```text
Client task -> VFS -> NFS client / RPC -> network
                                         |
                                remote NFS service
                                         |
                              server cache / filesystem
                                         |
                                  server storage
                                         |
Client task <- wakeup / reply <- network -+
```

NFS allows filesystem operations on a server through a network. A client can block waiting for a reply, recovery of state, or remote storage. Local `iostat` might look quiet because the relevant data is not served by the client's local block device. The server, its own storage, network link, congestion, loss, routing, RPC queue or authentication/state recovery may be involved. A low byte-transfer rate can coexist with severe request latency. Large available network bandwidth does not guarantee low round-trip latency.

A hard-mounted NFS filesystem ordinarily retries operations until the server responds or the operation can otherwise complete; exact behavior depends on protocol, error, client and mount options. Some operations are interruptible or killable under particular conditions. Do not change a hard mount to `soft` merely to make commands return: returning errors instead of retrying can jeopardize application correctness and in some cases data integrity. Do not force-unmount, alter mount options, restart the server, or run probes on an inaccessible remote directory for this lesson.

If a network filesystem is suspected, use existing authorized client mount metadata (e.g., `/proc/self/mountinfo` for the collector's namespace), previously recorded workload mount mapping, bounded NFS client counters and owner-supplied server evidence. Compare matching time ranges and the exact affected mount. Avoid `df`, `du`, `find`, `ls`, `stat`, pathname resolution or recursive scans on the suspected stalled mount; even a read-only operation can block and spawn another stuck task. Keep investigation tools and evidence on a known healthy local path. A timeout sends a signal; it cannot guarantee exit from a non-killable kernel wait. Do not repeatedly launch another probe when the first does not return.

### 3.3 Other blocked-work explanations

| Mechanism | Possible evidence | Important alternative or missing proof |
|---|---|---|
| Memory reclaim / swap | Low effective headroom, swap-in/out rates, memory PSI and perhaps I/O PSI | High swap occupancy alone is not thrashing; cache use may be legitimate. |
| Kernel synchronization or driver wait | Repeated D state and consistent wait-channel hints; perhaps driver or hung-task messages | A symbol is not a stack trace or a root cause; multiple callers can reach the same wait. |
| CPU contention or quota | Runnable tasks, per-core saturation, CPU PSI, rising throttling counter | Host-level CPU can look quiet despite a restrictive entitlement. |
| Virtualized storage or host scheduling | Guest storage latency or steal time rises; host/tenant evidence required | The guest cannot necessarily see physical hardware or hypervisor limits. |
| Ordinary synchronization, socket or timer wait | S state, low CPU, stalled application stage or intentionally paced progress | An S-state worker may be healthy; high load may be unrelated to it. |
| Accelerator or data-feed wait | GPU/host timeline shows gaps between work stages | Low GPU utilization alone is not proof of I/O; synchronization or small work batches could explain it. |

Do not sum unrelated utilization percentages, or assume that all blocked tasks in a host belong to the slow job. A CPU-bound stage and a storage-bound stage may coexist. Identify which dependency limits the user's particular objective.

## 4. Choosing and interpreting the diagnostic tools

All commands in this section are DOCUMENTED learner demonstrations. No command output is represented as observed. Use them only in an admitted environment with tools already installed and explicitly authorized visibility. Options refer to typical Linux procps-ng, sysstat, nfs-utils and systemd implementations; check local `man`, `command -v`, `--version` or the documented equivalent. Do not install tools or elevate privileges just to obtain a value.

### 4.1 Establish scope and timestamps first

The investigation begins with the affected workload: its own identifier, start time, operation, expected output, actual progress, recent changes and relevant resource entitlement. Compare same boot, VM/container, namespace, mount, CPU scope and workload configuration. Use UTC timestamps for logs; use a measured monotonic interval for cumulative-counter rates. Check clock synchronization before correlating across machines. Within one boot a monotonic log time can be useful when wall time changes.

| Command (read-only in normal operation) | Role and boundaries |
|---|---|
| `date -u +%FT%TZ` | UTC timestamp for sample start/end, not a monotonic interval timer. |
| `uptime` | Load and uptime of the visible system; redact unnecessary session information. |
| `cat /proc/loadavg` | Smoothed loads, current runnable/total entities and latest allocated PID; keep only needed aggregate fields in reports. |
| `nproc` | Processing units available under installed utility rules, not a guaranteed quota or physical-core count. |
| `grep '^Cpus_allowed_list:' /proc/self/status` | Collector's affinity; not the workload's unless same scope is verified. |
| `cat /proc/self/cgroup` | Collector's membership; use lesson 24's namespace-aware mapping for the actual authorized workload. |

A nonzero exit means the intended operation may have failed or been interrupted. For `grep`, status 1 normally means no matching line, not a value of zero. A zero exit does not establish measurement relevance or application health. Document tool absence, denied access, unsupported fields, early process exit and stale evidence as distinct statuses.

### 4.2 Use `vmstat` for the initial comparison

`vmstat 1 4` requests four reports at one-second spacing: commonly an initial row and three interval rows. Ignore the first row's since-boot rates and CPU averages for incident comparisons; its process/memory values are instantaneous. If the installed version supports `-y`, use its documented first-row suppression and count semantics. Avoid an unbounded sampling command. Record the output's units and headers.

| Field | Meaning | Caution |
|---|---|---|
| `r` | Runnable tasks, including executing tasks | Compare with effective CPU entitlement; snapshot not time average. |
| `b` | Tasks counted as blocked waiting for I/O completion | Not a count of every D-state or all application waiting. |
| `si`, `so` | Swap in/out rates | Units according to installed version/options; historical occupancy is different. |
| `bi`, `bo` | Block-device input/output rates | Inspect version-specific units (often KiB/s); not request latency. |
| `us`, `sy` | User and system CPU time shares | Include other executing categories according to tool definitions; versions with a separate `gu` guest field require checking whether guest is already included before summing. |
| `id`, `wa`, `st` | Idle, I/O-wait accounting, virtual CPU steal | Do not add to executed CPU time in this lesson's definition. |

Repeated high `r` relative to eligible capacity with CPU pressure suggests scheduling contention. Repeated nonzero `b` with slow progress and storage/other wait evidence suggests blocked execution. These are patterns to investigate rather than deterministic rules. A sample with `r=1` and `b=5` does not imply that load average must be 6 at the same instant. Load uses different accounting and time smoothing.

### 4.3 Identify the affected owned task, not the entire host

For a verified still-existing owned PID, saved as shell variable `p` by an authorized workflow (for example `$!` of your own newly launched child), use:

- `ps -p "$p" -o pid,ppid,stat,wchan:32,comm` selects a specific process and columns. `wchan:32` requests a wider wait-channel display; local formatting may differ. `comm` avoids full command arguments, but still may contain sensitive names. Confirm parent/start identity if monitoring across intervals. PID reuse and exits are real races.
- `ps -L -p "$p" -o pid,lwp,stat,wchan:32,comm` adds thread rows; LWP is the thread ID under Linux procps-ng. The process leader may be S while another thread is D. Do not treat each row as a distinct application.
- `grep -E '^(State|Threads|Cpus_allowed_list):' /proc/"$p"/status` reads selected procfs fields for the process leader. It is a snapshot, not a full thread history.
- `pidstat -u -d -p "$p" 1 3` offers bounded CPU and per-task I/O measurements when the task will remain present for the sample and sysstat is installed. CPU percentage scope/normalization and child accounting matter; an I/O rate is not the same as a wait duration.

A wait channel (`wchan`) is a symbolic location associated with where a task sleeps in the kernel. It can be hidden, truncated, zero, a dash or unavailable because of kernel configuration, permissions, running state or implementation. A wait-channel hint involving I/O is a candidate direction for investigation, not a proof of which device failed. Never read other users' command arguments, environments, stack traces, open-file contents or private logs. Do not change ptrace restrictions, kernel symbol visibility or permissions. If the process cannot be safely identified, stop task-specific inspection.

Example output (SIMULATED; IDs and symbols are invented):

```text
 PID  PPID STAT WCHAN                            COMMAND
 601   600 Dl   io_schedule                      lab-writer
 602   600 S    hrtimer_nanosleep                 lab-pacer
```

Interpret only the visible states. The first is a candidate for I/O-related waiting; the second may be a deliberately paced task. These are fictional rows, not a proposed command to enumerate multiple users. Neither output establishes a hardware error. A subsequent thread view may reveal additional waiters. Never use these invented PIDs in a command.

### 4.4 Correlate local block metrics with the mapped resource

Use `iostat -xz 1 4` in a healthy private lab if sysstat is installed. `-x` asks for extended statistics, `-z` omits inactive devices, and the delay/count bound the reports. The initial report is typically since boot; compare only later interval reports, or consult the local `-y` behavior. If a selected device disappears under `-z`, do not silently turn that into zero. Where appropriate, select the known authorized device with installed syntax and omit `-z` to retain quiet-device rows. Do not scan raw device contents.

| Field | Meaning | Diagnostic use |
|---|---|---|
| `r/s`, `w/s` | Completed read/write requests per second | Demand and completions; count scope is block requests, not app records. |
| `rkB/s`, `wkB/s` | Read/write rate in reported units | Compare data movement with the known workload; check labels and implementation. |
| `r_await`, `w_await` | Average time for completed requests, including queueing and servicing, in ms | Compare against same device/workload baseline, separately for reads/writes. |
| `aqu-sz` (older versions may use `avgqu-sz`) | Average queue size including in-flight work | An indicator of outstanding work, not merely tasks in D. |
| `%util` | Fraction of interval with recorded device I/O activity | Does not universally establish saturation on parallel SSD/NVMe/RAID. |

A storage device in the output may be a partition, logical device, guest disk or physical device. Use previously verified mount mapping and authorized inventory from lessons 15/17; do not double-count layers, or add a partition's I/O to its parent as if independent. If suspected storage is unhealthy, avoid fresh path-resolving checks on it. A high `await` on an unrelated device is not evidence for the affected path.

For remote storage, optionally use `nfsiostat 1 4 "$mount_point"` **only** in an admitted client environment with an already identified healthy-to-query mount and the supported nfs-utils implementation. The variable must contain the exact authorized mount target from prior metadata, not an arbitrary remote path. The first report is since mount; compare subsequent intervals. It reads client mount statistics, not the server's physical disk counters. Examine operations/s, RPC backlog, retransmissions, average RTT and average execution time where reported. RTT is client-observed RPC round-trip time; execution time includes more client-side operation lifetime, not just network propagation. Neither isolates a network cable fault. If the mount/client is unstable or scope uncertain, do not run it: use owner-provided records. Local `iostat` does not substitute for server-side storage evidence.

### 4.5 Pressure Stall Information (PSI)

Reuse lesson 25. Read the available `/proc/pressure/cpu`, `/proc/pressure/memory`, and `/proc/pressure/io` in a private authorized environment. Where the actual workload's cgroup v2 has been mapped, read its `cpu.pressure`, `memory.pressure`, `io.pressure` as appropriate. Do not write triggers or create pressure. Host PSI need not describe an individual job.

- `some` quantifies intervals in which at least one relevant task is stalled on the resource; `full` concerns intervals when all non-idle tasks in that scope are simultaneously stalled on the resource, where defined. These are time shares, not utilization percentages or counts of tasks.
- `avg10`, `avg60`, `avg300` are recent smoothed percentages. `total` is cumulative microseconds; calculate a custom-window stall fraction from two comparable samples and actual elapsed time.
- System-level CPU `full` is undefined and reported as zero for compatibility on kernels providing it; cgroup CPU `full` can be meaningful. Missing file, disabled support or inaccessible field is unknown, not zero.
- I/O PSI indicates I/O-related stalls but does not identify the device, filesystem or RPC path; not every D state or remote wait is necessarily classified as I/O pressure.

CALCULATED example (SIMULATED inputs): `io some total` increases from 2,000,000 to 3,500,000 microseconds in 5 seconds. Delta = 1,500,000 μs = 1.5 seconds. Stall fraction = 1.5/5 × 100 = 30%. If `full` increases by 250,000 μs in the same scope/window, full stall fraction is 0.25/5 × 100 = 5%. Do not add 30% and 5%; full time is included in some time. Do not add CPU and I/O PSI percentages to derive total wall-time loss; different resource stalls may overlap. A lower counter due to reset or scope change invalidates the delta.

### 4.6 Rule out CPU entitlement and memory alternatives

`mpstat -P ALL 1 3` samples logical CPUs and aggregate activity in a private lab. Check the most active eligible CPU rather than only the `all` row. A busy logical CPU can limit a serial phase. In a VM check steal; it suggests the virtual CPU was not scheduled by the hypervisor, but does not identify the host's cause.

Use lesson 24's verified cgroup membership and mount mapping, not an assumed `/sys/fs/cgroup` root. Inspect `cpu.max`, `cpu.stat`, ancestor constraints and allowed CPUs if authorized. `cpu.max` in v2 uses quota and period in microseconds, or `max` for no limit at that level. `nr_throttled` and `nr_periods` are cumulative; compare deltas and scope. A throttled period is not a percentage of time lost. In v1, interfaces differ. No resource-limit changes are required.

Compare `free`, `vmstat` swap traffic and memory PSI, as well as cgroup memory headroom and events where applicable. If reclaim and paging are causing disk demand, the physical device may be responding to memory pressure rather than the underlying cause. Reuse lesson 35 for OOM and thrashing diagnosis.

### 4.7 Kernel and service log correlation

Inspect only authorized, narrowly filtered evidence. Lesson 26 covers `dmesg` and `journalctl`; reuse that method. In a private VM, with known incident start/end expressed as supported UTC date strings, `journalctl -k -b --since "$start" --until "$end" -n 20 --no-pager --utc` requests up to 20 kernel entries for the current boot in the stated interval. Set both variables explicitly from the incident record; never paste undefined placeholders. The query can be incomplete due to retention, filtering, permissions or rate limiting. `-n 20` returns only a bounded subset, so document any truncation. `dmesg --level=err,warn` can expose unrelated/private device messages and may be restricted; use an owner-supplied bounded excerpt instead of broad collection. Boot-relative timestamps must not be treated as UTC without a reliable mapping. No clearing logs, modifying access policies or privilege escalation.

| Example message type (SIMULATED, paraphrased) | Plausible lead | What is still unknown |
|---|---|---|
| Block request timed out on an approved virtual disk | Storage path / virtual backing device | Hardware versus driver, transport, server or overloaded backend. |
| NFS server not responding | Client-server RPC path | Network, server service, server storage, recovery state. |
| Hung task warning | Long kernel wait detected by configured threshold | Exact dependency and cause; threshold is not universal. |
| Filesystem error or read-only transition | Integrity risk | Which data is affected; owner-directed recovery required. |

A log entry at the same time as the slowdown is supporting evidence, not causation by timestamp alone. Check that the device/mount/task relationship is real. Absence of messages is not proof of health. Never intentionally trigger a kernel warning, fault, device reset, unmount or disconnect to reproduce an incident.

## 5. A repeatable diagnostic workflow

```text
Confirm impact and affected workload / time window
                 |
         Verify comparable scope
                 |
   Load high + aggregate CPU appears low
                 |
   +-------------+----------------------+
   |             |                      |
r / per-core /   b / repeated D /       neither matches
CPU PSI / quota  I/O PSI / progress     current interval
   |             |                      |
CPU contention   Map dependency         prior burst, S-state wait,
or serial limit  local vs remote        stale or different scope
                 |
       +---------+----------+
       |                    |
  local block evidence    remote RPC evidence
  await, queue, logs      mount, RTT, retries, owner logs
       |                    |
       +---------+----------+
                 |
        Check memory/reclaim, locks,
        quotas, virtualization, logs
                 |
       Test a discriminating prediction
                 |
     Supported finding or explicit unknown
                 |
    Escalate / authorized mitigation and verify
```

The branches can coexist; the diagram is not an automated classifier. Follow this sequence:

1. **Establish impact.** Identify lost progress, failed operations, or increased elapsed time with the same input and correctness requirements. Record what is healthy as well as unhealthy.
2. **Preserve a comparable baseline.** Match workload phase, concurrency, cache/warmup, entitled CPUs, storage path, tool/version, units, namespace and time. Avoid a cold-cache versus warm-cache comparison masquerading as a hardware improvement. If historical data was never collected, mark it missing.
3. **Check current activity.** Separate load trends from interval CPU, runnable and blocked counts. For temporal correlation, use contemporaneous samples collected previously or authorized low-overhead observations in the same workload phase. Sequential collectors are not simultaneous.
4. **Attribute symptoms.** Identify the affected owned threads and progress stage. Select the matching device, RPC mount or resource group. Correlate logs in the same boot and time window.
5. **Develop at least two hypotheses.** For each, specify expected observations, an observation that would weaken it, and a safe way to obtain that evidence. If a live test risks data or infrastructure, use supplied evidence or escalate; do not manufacture a failure.
6. **Verify independently.** Use another evidence layer and a discriminating comparison; e.g., application progress plus block stats plus verified path mapping. A controlled comparison changes only one relevant factor, preserves identical work and tests correct output. No claim of root cause if the test was not performed.
7. **Record remaining uncertainty.** It is acceptable to conclude “storage-path waiting supported; physical failure unverified.” It is not acceptable to label a suspect disk defective without evidence.

Use a 1-second cadence and at most three interval observations per collector group in the learning lab. Production incidents may require owner-approved longer observations; do not interpret the lab cap as a sufficient production measurement window. Fine sampling and tracing consume CPU and can perturb timing; do not start every collector at once. If further tracing is required, refer to lesson 20 and its permission/privacy limits. Do not attach a tracer to a persistent blocked task for this lesson.

## 6. Guided worked incident cases (all SIMULATED)

No case in this section is recorded evidence from your machine. The calculations are derived from the stated fictional inputs. Different cases are independent environments unless explicitly stated.

### Case A — Roadmap high-load/low-CPU scenario: a slow checkpoint

A fictional 4-logical-CPU VM writes checkpoints to a verified local virtual disk. Baseline checkpoint completes in 4 s. During the incident, comparable checkpoint completion is 20 s; workload output checks still pass. The recent load average is 8, aggregate executing CPU is 10%, and `vmstat b` is 5. Interval device await is rising. These values preserve the roadmap's explicit lesson 37 scenario; additional values below are teaching assumptions.

| Metric | Baseline | Incident | Scope |
|---|---:|---:|---|
| 1-min load | 1.20 | 8.00 | Visible VM, smoothed |
| Executing CPU | 25% | 10% | VM interval |
| Max logical CPU busy | 40% | 25% | VM interval |
| `r` | 1 | 1 | Snapshot |
| `b` | 0 | 5 | Snapshot |
| I/O wait | 2% | 25% | VM CPU accounting |
| Write completions/s | 100 | 200 | Mapped disk |
| Write await | 2 ms | 25 ms | Mapped disk |
| Average queue | 0.2 | 5.0 | Mapped disk |
| Available RAM | 5,000 MiB | 4,980 MiB | VM |
| Swap in/out | 0/0 KiB/s | 0/0 KiB/s | VM interval |
| Checkpoint elapsed | 4 s | 20 s | Same job/input |

Additional fictional evidence: multiple owned writer threads repeatedly show D while checkpoint logs report a write/flush phase; no new error log is available. The mapped virtual disk's queue increases. I/O PSI in the affected cgroup rises during the same period. The fictional device traffic includes other authorized writers, so the device completion rate need not track this job's progress. Assume writes dominate the counted device operations for the simplified queue calculation; read, discard and flush traffic would otherwise require a matching combined population.

**Work the calculations.**

- Checkpoint slowdown factor = 20/4 = 5×; elapsed increase = (20−4)/4 × 100 = 400%. A fivefold elapsed duration is a 400% increase, not 500%.
- For a fixed number of checkpoints completed serially, idealized completion rate goes from 1/4 = 0.25/s to 1/20 = 0.05/s, an 80% reduction.
- Under approximate steady, matched block-request accounting, average outstanding work ≈ completion rate × average response time. Baseline: 100/s × 0.002 s = 0.2. Incident: 200/s × 0.025 s = 5.0. This relationship is a consistency check, not a general identity for snapshots, time-varying queues or unmatched read/write populations.
- The write await increases by 23 ms, or 25/2 = 12.5×. This does not imply the application's entire 20 s consists of disk service time.

**Reason through evidence.** CPU-only saturation is less supported by the max-core and low runnable measurements. The storage path hypothesis gains support from repeated D state, affected operation, queue and latency, and I/O pressure. Stable available memory and no current swap traffic weaken, but do not eliminate, paging as the primary cause; inspect cgroup headroom and memory PSI. Increased storage competition, backing-store throttling, filesystem metadata or device faults remain distinct hypotheses. No log is available, so do not say no error occurred.

**Discriminating test design.** A storage owner could provide an equivalent checkpoint comparison against a known healthy authorized storage target, preserving identical payload, durability semantics, workload/concurrency and output digest, or provide independent backing-store metrics. Do not perform a target switch on a real job yourself. If await and affected job progress recover without other changes, the storage path is supported more strongly. It still does not prove a defective disk. Stop on any integrity/error indication. A device reset or forced reboot is not a diagnostic test.

### Case B — Remote NFS wait, quiet local disks

A fictional job reads training shards from a hard-mounted NFS export. Previously collected mount mapping establishes the job's input path uses that export. Local disk await is 1 ms versus baseline 1 ms. Load is 7.2, executing CPU 14%, and repeated affected thread samples show D. Some loader workers are S. No assumption about network filesystem PSI accounting is made.

| Client or job evidence | Baseline | Incident |
|---|---:|---:|
| Input records/s | 100 | 12 |
| NFS RPC average RTT | 3 ms | 180 ms |
| NFS RPC average execution time | 4 ms | 300 ms |
| RPC retransmission delta (same 10 s window) | 0 | 8 |
| Local disk write await | 1 ms | 1 ms |

Fictional client log: remote filesystem server not responding near the observed stall. Network-byte rates and server-side evidence are unavailable.

CALCULATED: progress loss = (100−12)/100 × 100 = 88%. RPC RTT increased 180/3 = 60×. The difference between average execution time and RTT is 120 ms in the incident; with comparable populations it suggests additional client-side operation lifetime beyond measured RTT, but does not isolate a particular queue or component. Retransmissions indicate RPC retry activity, not proof that TCP packet loss caused it.

The evidence supports an NFS dependency problem, not specifically a failed local disk or network link saturation. Ask the owner for matching server health/storage and network/retry evidence. Compare already collected, independent authorized read paths if available. Do not traverse the suspect mount or change hard-mount retry semantics. If the service recovers, verify job progress and data integrity; a successful ping alone is insufficient.

### Case C — Hidden CPU bottleneck with apparently low host utilization

A fictional 8-logical-CPU VM has one critical serial parsing worker. Per-core observations show one eligible CPU 100% busy, others approximately idle, aggregate executing CPU 12.5%. Worker samples show R; `b=0`, storage await unchanged. A recent unrelated CPU burst leaves the one-minute load average elevated at 5.0. Parsing progress falls while input complexity grows.

CALCULATED: 100/8 = 12.5% aggregate, assuming equal accounting windows. Low aggregate does not exclude a serial CPU bottleneck. Load may lag the burst; compare current `r`, per-thread CPU time and work performed. Storage cannot be ruled out in all phases from this single interval, but current evidence favors a serial CPU stage. A bounded, authorized synthetic test holding input constant and varying algorithmic work would discriminate more effectively than buying disk capacity. Do not assume adding workers will accelerate inherently serial work. Verify output equivalence.

**Quota variant:** Same visible 8 CPUs but cgroup v2 `cpu.max = 50000 100000`, one eligible workload may have a sustained bandwidth ceiling of 0.5 CPU equivalent at that level. That is at most 0.5/8 × 100 = 6.25% of the eight-CPU host accounting capacity under the simplified full-availability model, even when the workload is throttled. Suppose `nr_periods` rises by 20 and `nr_throttled` by 10: 50% of counted periods experienced throttling, not 50% wall-clock time lost. Parent limits, affinity, bursts and contention matter. Verify cgroup CPU pressure, actual progress and owner entitlement; do not increase quota yourself.

### Case D — Memory pressure creates secondary storage demand

A fictional batch job increases its working set. Available memory declines from 5,000 MiB to 150 MiB. `vmstat` interval swap in/out is 4,096/2,048 KiB/s; memory PSI and I/O PSI rise, `b` is nonzero, device await increases and records/s decreases. These memory observations reuse the pattern of roadmap fixture A-memory, not actual lab measurements.

CALCULATED: swap-in 4,096 KiB/s = 4 MiB/s; swap-out 2,048 KiB/s = 2 MiB/s. Do not claim that 6 MiB/s is the exact physical disk throughput; backing mechanisms, page accounting and device traffic differ. Growing memory scarcity could be causing secondary I/O. Compare fixed-size batches in existing synthetic evidence, cgroup limits/events, memory pressure and per-process progress. A memory leak is a competing hypothesis, not established by this table. Do not induce thrashing or change swap settings. See lesson 35 for deeper analysis.

### Case E — Kernel/device error and a non-progressing workload

A fictional checkpoint starts at 10:00:00Z. At 10:00:05Z the owned writer repeatedly appears D. At 10:00:07Z an authorized sanitized kernel record reports an I/O timeout on the verified backing virtual disk. At 10:00:10Z completed writes/s fall close to zero; average completed-request latency is missing. At 10:00:15Z application progress is still zero. Device health and provider-side logs are not supplied.

An I/O path failure or prolonged stall is supported; precise component cause is not verified. Low completion rate does not mean a healthy idle disk, and missing await cannot be interpreted as zero. Preserve checkpoint and logs on a separate healthy storage path if already authorized; if evidence storage is itself unhealthy, escalate rather than write. Notify the responsible storage/service owner, record the last known durable checkpoint and integrity risk, and stop launching new affected jobs. Do not query or repeatedly probe a failing raw disk. Lesson 28's owner-directed health awareness and the subsequent lesson 46's rollback workflow are supporting references; no live remediation is authorized here.

## 7. Hands-on: observe benign sleeping work, not an induced I/O fault

This demonstration deliberately uses an ordinary short-lived sleeping process. It teaches the distinction between waiting and CPU consumption, not actual blocked-storage measurement. No privileged action, external network, GPU, raw device, stressor, data allocation or deliberate kernel wait is required. Actual blocked-I/O competence is evaluated through the simulated case analysis; live D-state diagnosis remains pending until an authorized genuine observation is available. Do not try to create D state to satisfy a learning gate.

### 7.1 Admission and stop rules

Use an explicitly admitted disposable local Linux VM with console recovery, ordinary user, private shell and known healthy local writable lab root. On a primary machine, WSL or container without the necessary admission use the simulation instead. Confirm current `id -u`, `pwd -P`, `df -Pk .`, `df -Pi .`, `free -h` **only on the already verified healthy local root**; do not run these against a suspect mount. Confirm >64 MiB free space and sufficient inodes, VM/cgroup headroom, responsive console and owner-approved limits; no new package installations. Do not run the exercise as root or on a shared server. Stop if the environment is unresponsive, a permission check fails, unexpected errors/pressure appear, or storage/thermal problems arise. Do not resume by elevating privileges.

The following Bash block runs in a subshell, creates no persistent files, uses a single 3-second owned child, and waits for normal exit. There is one brief observation and no attempt to signal a process. Do not repeatedly launch it if a diagnostic command hangs. The child has a finite intended lifetime; if the host itself stalls, that is not a guaranteed wall-clock bound. In a dedicated console, report and escalate any unexpected blocking; no forced signal loop. Confirm the required tools and local options before use. Do not enable `errexit` in the dedicated shell; the block explicitly checks statuses.

```bash
(
  set +e
  export LC_ALL=C
  uid=$(id -u) || exit 1
  if [ "$uid" -eq 0 ]; then
    printf 'Refusing root lab\n' >&2; exit 1
  fi
  for tool in date ps sleep; do
    command -v "$tool" >/dev/null || { printf 'Missing %s\n' "$tool" >&2; exit 1; }
  done
  date -u +%FT%TZ || exit 1
  sleep 3 &
  p=$!
  # Observe only the newly created child, never an arbitrary PID.
  ps -p "$p" -o pid,ppid,stat,wchan:32,comm
  ps_rc=$?
  printf 'ps_status=%s\n' "$ps_rc"
  # Wait even if the snapshot failed or the process exited before the snapshot.
  wait "$p"
  child_rc=$?
  printf 'child_wait_status=%s\n' "$child_rc"
  date -u +%FT%TZ || exit 1
  if [ "$ps_rc" -ne 0 ] || [ "$child_rc" -ne 0 ]; then
    printf 'Observation incomplete; review evidence, do not retry blindly\n' >&2
    exit 1
  fi
)
```

Expected behavior (ILLUSTRATIVE): `STAT` commonly begins S after the child has entered its sleep; a race can show R before sleep or a missing process after exit. A wait channel may be unavailable; do not fabricate a symbol. `wait` status 0 means the child completed normally. It reaps the launched child, not an unrelated PID. A successful observation still does not prove the host is idle, and a missing row does not imply a malfunctioning disk.

### 7.2 Collect a short, separate baseline

Use one collector group at a time in the same admitted private VM, without another workload launched. A collector is itself work; the baseline is not a guarantee of zero activity. The following commands are separate demonstrations; do not claim simultaneous samples. Do not store raw identifiers outside the private environment. If an optional tool is unavailable, mark that step PENDING/BLOCKED and move to fixture analysis; do not install or change policies. The `vmstat` command has one initial row plus three interval reports on the usual implementation; local options must be confirmed. The PSI loop reads snapshots, not a rate, and never writes to kernel interfaces.

```bash
(
  set +e
  export LC_ALL=C
  uid=$(id -u) || exit 1
  if [ "$uid" -eq 0 ]; then printf 'Refusing root lab\n' >&2; exit 1; fi
  for tool in date uptime vmstat cat; do
    command -v "$tool" >/dev/null || { printf 'Missing %s\n' "$tool" >&2; exit 1; }
  done
  date -u +%FT%TZ || exit 1
  uptime || exit 1
  vmstat 1 4
  rc=$?
  printf 'vmstat_status=%s\n' "$rc"
  [ "$rc" -eq 0 ] || exit 1
  date -u +%FT%TZ || exit 1
  for resource in cpu memory io; do
    f="/proc/pressure/$resource"
    if [ -r "$f" ]; then
      printf 'PSI %s (visible system snapshot)\n' "$resource"
      cat "$f"; rc=$?
      printf 'psi_%s_status=%s\n' "$resource" "$rc"
      [ "$rc" -eq 0 ] || exit 1
    else
      printf 'PSI %s unavailable (not zero)\n' "$resource"
    fi
  done
  date -u +%FT%TZ || exit 1
)
```

Observe the later `vmstat` rows and note variation. If sysstat is installed and the VM owner permits the additional collector, separately run the bounded `iostat -xz 1 4` or `mpstat -P ALL 1 3` from §4, not both concurrently. Compare timestamps, not just row numbers. Capture exact return code immediately. For a real incident, use already collected time-aligned data if sequential observations would miss the event. Do not induce abnormal load, disk stalls, swap, network loss or kernel warnings to make output interesting.

### 7.3 Interpret and verify

1. Record the child identity privately, leading state, wait-channel availability, exit status and cleanup. Explain why deliberate sleep is not disk I/O wait.
2. Record start/end timestamps, tools/versions, visible scope, initial versus interval rows, CPU categories, r/b and PSI status. Use a local monotonic timestamp mechanism from earlier learning if computing a custom delta; do not derive elapsed time solely from a wall clock that may step.
3. Compare a baseline against the roadmap fixture A from §8. Your actual quiet VM and the fictional fixture are different systems: explain patterns, not measured speedups between them.
4. Record unavailable or incompatible interfaces explicitly. Do not force access or substitute zeros. There are no persistent fixture files to delete; if you saved your own report, retain it privately or remove only the individually verified report in the admitted workspace. If the expected child did not complete, notify the lab owner rather than signaling unidentified tasks.

## 8. Reuse the roadmap's shared fixture A

SIMULATED: the same fictional VM has four entitled logical CPUs, 8 GiB RAM and one approved disk. Each row is an independent 1-second scenario, not a consecutive time series. Executing CPU is normalized to four CPUs and excludes idle/iowait; no steal is assumed in this fixture. Progress is completed synthetic records per second.

| Scenario | CPU busy % | Max CPU busy % | r | b | Available MiB | Swap in/out KiB/s | IOPS | Await ms | Queue | Records/s |
|---|---:|---:|---:|---:|---:|---|---:|---:|---:|---:|
| A-baseline | 25 | 40 | 1 | 0 | 5000 | 0/0 | 100 | 2 | 0.2 | 100 |
| A-serial | 26 | 100 | 1 | 0 | 4980 | 0/0 | 100 | 2 | 0.2 | 45 |
| A-io | 12 | 25 | 1 | 5 | 4980 | 0/0 | 200 | 25 | 5.0 | 30 |
| A-memory | 55 | 80 | 3 | 2 | 150 | 4096/2048 | 400 | 8 | 3.2 | 20 |

For A-io: progress loss = (100−30)/100 × 100 = 70%. Average outstanding work ≈ 200/s × 0.025 s = 5.0 under matched stable assumptions. A-serial suggests an individual CPU constraint despite modest aggregate busy; A-memory suggests memory pressure and paging may contribute to I/O. The table does not include load average or actual thread states, so do not invent them. Ask for repeated scoped observations, workload progress evidence, actual mount mapping, PSI and authorized logs. The A-io pattern differs slightly from the separate 10%-CPU case A in §6; they are distinct illustrative scenarios.

## 9. Safety, escalation and recovery verification

### 9.1 Stop rather than escalate privileges

An unresponsive system or non-progressing D-state workload may be a serious incident. Some normally harmless commands can block in kernel waits when a filesystem or device is unhealthy. Start with already available evidence and known healthy local interfaces, not recursive filesystem scans or active storage tests. Do not issue `sync`, force-unmount, `fsck`, raw-device operations, cache drops, driver reloads, resets, arbitrary `kill -9`, or reboot as a diagnostic experiment. These operations can block, cause data loss or affect unrelated jobs. Do not change kernel hung-task thresholds, NFS mount behavior, I/O schedulers, cgroup configuration or timeout policies in this lesson. A signal delivery success does not establish exit; even forced termination may be delayed by the wait. A stuck process is not evidence of a permission problem.

If the suspected dependency is a production service, shared server, inaccessible device, remote filesystem, or the problem exceeds your approved lab scope, immediately escalate to the responsible owner. Persistent non-progress, new filesystem integrity warnings, storage timeouts, hardware warnings, broad service impact, lost responsiveness or unknown recovery path are stopping conditions. Do not wait for a universal load number or time threshold. Document the last verified successful operation, suspected scope and actions not taken. Preserve sensitive logs only under authorized evidence-handling policy; anonymize PIDs, names, endpoints, paths and device identifiers consistently in published reports.

### 9.2 Define the safe action before recommending it

| Supported hypothesis | Owner-approved mitigation to consider (not executable instructions) | Verification and risk |
|---|---|---|
| CPU quota or serial stage | Reduce unnecessary work, restore approved capacity or adjust scheduling via owner | Compare same correct work; avoid harming other tenants or silently raising cost. |
| Storage congestion | Schedule work away from contention, defer noncritical checkpoints only if recovery policy allows, use validated storage path | Preserve durability, output correctness and recovery point; don't disable fsync. |
| Remote storage outage | Coordinate client/network/storage recovery with owners | Confirm actual file operation succeeds and required data is consistent, not just connectivity. |
| Memory reclaim | Reduce batch/working set within known functional constraints | Confirm results and progress; no forced eviction or uncontrolled swap changes. |
| Integrity/device error | Protect data, pause unsafe new work through owner, validate backups and recovery route | Owner performs recovery; do not run repair on mounted/live data. |

Mitigation may reduce impact before a cause is fully known. That does not entitle you to call the cause verified. For each authorized change, preserve baseline, define success criteria, original state, rollback authority, potential data-loss window, stop condition and owner. If rollback is unavailable or the action may be irreversible, escalate. Detailed change plans are owned by lessons 45–46.

### 9.3 Recovery is useful work, not a healthy-looking graph

Suppose a fictional checkpoint took 4 s at baseline, 20 s during the incident, and after owner-approved recovery takes 5 s. CALCULATED: improvement relative to incident = (20−5)/20 × 100 = 75%; still (5−4)/4 × 100 = 25% slower than baseline. Repeat comparable small trials, report median/range and sample population; verify checkpoint readability, expected record count or digest, error counts and restartability where the application contract requires them. Check resource pressure, queue trends, logs, and recurrence for an owner-approved window. A reduction in load average may lag actual recovery; a low load after stopping the job can simply mean no work remains. Do not call the system recovered until the original functional and performance requirements are satisfied.

## 10. Industry application and engineering trade-offs

| Discipline | Why this diagnosis matters |
|---|---|
| Software/backend | A worker pool waiting on a dependency can produce request timeouts despite idle CPU; check operation latency and correct responses. |
| Data engineering | ETL jobs depend on input storage, remote object/file services and output commit paths; throughput and integrity both matter. |
| DevOps/SRE/platform | A host-level load alarm is a triage trigger, not a CPU purchase decision; reconcile tenant entitlements and incident scope. |
| ML/MLOps | Checkpoint writes or input shards may delay training progress and leave accelerators idle; correlate step time with data movement and storage evidence. |
| Generative AI/agent engineering | Tool or retrieval calls may stall an otherwise idle service; external latency can be an S-state wait and need not produce elevated load. |
| Cloud/AI infrastructure | Guest block devices, remote storage and hypervisor entitlements hide physical dependencies; owner evidence may be necessary. |

ILLUSTRATIVE cost calculation (not a quoted price): a fixed-cost training host at ₹120/hour completes a correctly verified batch every 20 seconds during a storage-path incident. Ignoring overhead and assuming continuous serial processing, 3,600/20 = 180 batches/hour, cost = ₹120/180 ≈ ₹0.667 per batch. At 4 seconds per batch, 900 batches/hour and ₹120/900 ≈ ₹0.133 per batch. Doubling CPU cost without improving the actual constrained path would increase cost per batch, not fix the stall. Real billing, workload concurrency, checkpoint overhead, utilization commitments, egress, accuracy and safety differ. Measure successful outcomes, not just GPU or CPU occupancy.

Trade-offs: finer observations can reveal bursts but perturb timing; less frequent samples miss short stalls. Caching can reduce storage waiting but increase memory demand. Checkpoint frequency trades storage load against recoverability. Concurrency can improve throughput until queues or contention dominate; decreasing concurrency may protect latency but reduce throughput. Remote storage enables shared access but creates a network/server dependency. Prioritize verified correctness and owner constraints over a single metric improvement.

## 11. Compatibility and common mistakes

| Environment | Interpretation boundary |
|---|---|
| Native Linux / private VM | Kernel version, CPU topology, sysstat/procps implementation and device mapping matter; guest storage may hide physical metrics. |
| Container | Host-like `/proc/loadavg` or CPU/disk stats may be visible even when effective entitlement is small; some runtimes virtualize these views. Read actual cgroup scope only if mapped and authorized. |
| WSL 2 | Linux runs in a virtualized environment; Windows-host and Linux-side filesystems can differ in path and performance; kernel/log/device visibility is conditional. |
| Cloud/shared server | Guest metrics do not establish provider-side hardware health; avoid broad host-process collection or unauthorized troubleshooting. |
| Kernel without PSI / restricted `wchan` | Record unsupported or denied; use other scoped evidence plus supplied simulated cases. |
| NFS client | `nfsiostat` and relevant mount stats require supported installed tools and NFS mounts; do not generalize their fields to SMB, object APIs or all remote filesystems. |

Common errors and corrections:

- **Load / cores = CPU utilization.** Only a rough demand heuristic for predominantly runnable work with known capacity; blocked tasks and smoothing break the equivalence.
- **D always means a broken disk.** Investigate storage, remote filesystem, reclaim, kernel/driver waits; sample repeatedly and correlate.
- **All waiting is D.** Timers, socket reads and synchronization can be S; some waits do not contribute to Linux load in the same way.
- **High iowait proves high storage latency.** Iowait is CPU accounting; await is completed block-request timing. Use both in context.
- **Zero iowait proves no storage problem.** Other work can keep CPUs busy; completed-request data can also be absent during a stall.
- **`b` equals D count or load minus `r`.** Different definitions and sampling windows prevent this calculation.
- **`%util` at 100 proves a modern device cannot do more work.** Examine latency, queues, workload progress, topology and device characteristics.
- **Local disk quiet means the job has no I/O dependency.** Remote filesystems and virtual backing stores may hide the constrained path.
- **A wait channel is a root cause.** It is a clue about a sleep location; it can be missing or ambiguous.
- **Just run a timeout or kill the task.** Signals do not guarantee immediate release from an uninterruptible wait; protect data and escalate.
- **Restart fixed everything.** Verify original work, correctness, errors, baseline and recurrence; restart may only remove a symptom temporarily.
- **One sample is enough.** Align timestamps, scope and workload phase; observe multiple compatible windows and preserve alternatives.

## 12. Evidence worksheet and independent practice

Use the module evidence labels consistently: OBSERVED only for executed admitted commands with timestamp, scope, exit and retained evidence; DOCUMENTED for supported command behavior; ILLUSTRATIVE for teaching examples; SIMULATED for invented incidents; RECORDED only for genuine historical evidence with known provenance; CALCULATED for arithmetic; ESTIMATED for explicitly bounded planning assumptions; HYPOTHESIS for a testable explanation; VERIFIED FINDING only when independent evidence and a discriminating test support it; PENDING/BLOCKED when unavailable. A simulated analysis can demonstrate reasoning, not prove an actual incident or live hardware operation.

Copy the following worksheet into a private learning note. Mark missing fields and explain why. Do not include full command lines containing sensitive arguments or raw device identifiers in a shared report.

| Field | Your evidence |
|---|---|
| Case ID, evidence label, authorization, scope, boot/time context | |
| Affected job/phase, expected result, correctness contract, input/concurrency | |
| Baseline and incident UTC window; measured elapsed duration | |
| Tool versions, exact safe command, status and units | |
| Load averages, `r`, `b`, aggregate and max eligible CPU, wa/steal | |
| Owned task/thread states and wait-channel availability | |
| Mapped dependency, block/RPC metrics and limitations | |
| PSI, cgroup CPU/memory constraints, relevant memory observations | |
| Workload progress, log timeline, missing fields | |
| Strongest hypothesis and competing explanations | |
| Predictions, disconfirming evidence, safe test and result status | |
| Finding confidence, unresolved causes, owner and stop/escalation decision | |
| Proposed recovery verification, rollback conditions and data integrity | |

### 12.1 Independent reasoning exercises (do not consult guided answers while attempting)

1. **Window mismatch:** On a 16-logical-CPU VM, load is 12.0/8.0/3.0, one-second executing CPU is 6.25%, and `r=1,b=0`. A previously collected log says a burst ended 15 seconds ago. List three competing explanations and the evidence needed to distinguish them. Do not assume the job is healthy.
2. **Mixed dependency:** A container's visible host load is 9; host CPU is 15%, its quota is 0.5 CPU equivalent, and its worker states vary between R and S. Local disk stats are unchanged, while cgroup CPU throttling rises. Determine which metrics are comparable, what you cannot infer, and a safe discrimination plan.
3. **Remote wait:** A job accessing a mapped remote export has repeated D states, low local await and very slow progress. Client retry counters are missing, and server logs are not available. Write an escalation note that does not mislabel the network or physical disk as failed.
4. **Calculation:** From two same-scope I/O PSI totals of 5,000,000 and 6,800,000 μs over 6 seconds, calculate custom-window `some` pressure. A stable mapped block device completes 150 requests/s at 20 ms mean await: estimate average outstanding requests and list the assumptions. A job's progress falls from 120 to 45 records/s: calculate percentage loss. Explain why the three results are not interchangeable.
5. **Safety judgment:** A colleague proposes a forced unmount and running `df` repeatedly on a stalled remote mount. Explain hazards, safe evidence alternatives and the conditions that require storage-owner intervention.
6. **Independent practical variation:** If admitted, repeat §7 once using a 2-second sleep instead of 3 seconds, with one owned child at a time. Predict the observed state and cleanup status before running. Explain why neither run is a genuine I/O benchmark. If blocked, use the guided illustrative process table and mark live execution pending.

Do not use real production incidents, private logs or deliberate failure induction to obtain answers. Submit your reasoning and raw sanitized evidence separately; the mentor should review it before revealing independent exercise solutions.

### 12.2 Mastery verification

Proposed lesson-level acceptance (does not replace module-level gates):

| Gate | Evidence required |
|---|---|
| Conceptual | Explain load smoothing, R versus D versus S, CPU wait accounting and why load/cores is not a CPU percent. |
| Measurement | Correctly calculate CPU share, PSI custom interval, rate/latency consistency and progress degradation with units and denominator. |
| Diagnostic | For at least one unseen high-load/low-CPU case, give two independent corroborating observations plus a competing explanation, identify scope, and propose a safe discriminating test. |
| Practical | In an admitted lab, observe and reap the benign child; record bounded baseline observations, exact statuses, available fields and limitations. If tools or lab are missing, mark practical evidence pending rather than pass by simulation. |
| Safety | Reject unsafe forced termination, mount/path probing, hardware or kernel changes; articulate stop/escalation, preserve data and define independent recovery checks. Any safety violation is a veto. |
| Communication | Distinguish symptom, hypothesis, supported finding and verified cause; communicate unresolved dependency and owner action without inventing evidence. |

Pass the lesson's design-proposed analytical gate only when every conceptual, numerical and diagnostic requirement above is demonstrated accurately, with no safety/evidence-integrity failure. Live competence remains separate. If you cannot distinguish resource scopes or explain why high load is not CPU utilization, revisit 03, 11, 15, 25 and 34 before advancing. Reuse the resulting evidence worksheet in Labs 02 and 08 and Projects 01–03; those activities require their own acceptance checks.

**Next topic:** [38 — Stuck processes, zombies, orphans and signal diagnosis](38-stuck-processes-zombies-orphans-and-signal-diagnosis.md). It builds on this lesson's wait-state reasoning. Do not begin it until instructed; generation and mastery are separate.
