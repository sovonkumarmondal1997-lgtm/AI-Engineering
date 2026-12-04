# lscpu, nproc, and CPU Topology

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `05-Linux-Performance-Monitoring-and-Troubleshooting/`  
**Subcategory:** `SC03-CPU-Memory-and-System-Activity-Monitoring/`  
**Lesson:** 08 — CPU topology and effective processing capacity  
**Level:** Beginner to advanced foundational Linux operations

## 1. Purpose, prerequisites and learning outcomes

A data preprocessing job runs inside a container on a server described as having 16 CPUs. You launch 16 workers, but throughput barely improves and latency increases. Are 16 physical cores available to the job? Are all of them eligible to execute its threads? Is the job allowed to consume 16 CPU-seconds each second? These are different questions. This lesson teaches how to inventory CPU topology and distinguish exposed hardware from effective execution entitlement before choosing workload parallelism.

### 1.1 Prerequisite check

Reuse Stage 0 `04-CPU-Organization-and-Instruction-Execution/` (instructions, cores, pipelines), `05-Memory-Architecture-and-Hierarchy/` (cache and locality), `08-Operating-Systems-and-Process-Management/` (threads and scheduling), `15-Virtualization-Containers-and-Cloud-Compute-Foundations/` (host and guest boundaries), and `17-System-Performance-Measurement-and-Troubleshooting/`. Reuse Module 01 command execution and exit-status handling, Module 02 resource limits, and Module 03 parsing and evidence conventions. No programming language or ML framework is required.

| Previously designed lesson | Knowledge to reuse |
|---|---|
| [01 — Resource model](../SC01-Performance-Fundamentals-and-System-Baselines/01-resource-model-cpu-memory-storage-network-and-accelerators.md) | Capacity, utilization, saturation and bottlenecks |
| [02 — Measurement baselines](../SC01-Performance-Fundamentals-and-System-Baselines/02-measurement-baselines-units-sampling-and-observer-overhead.md) | Units, scope and valid comparisons |
| [03 — Load average](../SC01-Performance-Fundamentals-and-System-Baselines/03-uptime-w-load-average-and-linux-pressure.md) | Demand versus utilization |
| [04 — Process inspection](../SC02-Process-Inspection-Signals-and-Scheduling/04-ps-process-tree-pstree-and-process-states.md) | Process versus thread identity |
| [06 — top and htop](../SC02-Process-Inspection-Signals-and-Scheduling/06-top-htop-and-per-process-resource-observation.md) | Per-task and aggregate CPU percentages |
| [07 — Niceness](../SC02-Process-Inspection-Signals-and-Scheduling/07-nice-renice-and-cpu-scheduling-priority.md) | Relative scheduling weight versus capacity |

Before proceeding, explain the difference between a program, process and thread; calculate 3 CPU-seconds / 2 elapsed seconds; explain why a VM may not reveal the physical host; and identify a read-only command. Revisit the corresponding prerequisite if you cannot explain any answer. Reading a prior file is not evidence of completing its practical gate.

### 1.2 Learning outcomes

By the end, you should independently be able to:

- Draw a socket/core/hardware-thread/logical-CPU hierarchy and explain exceptions to the simple symmetric model.
- Explain CPU architecture, instruction-set compatibility, cache sharing and NUMA locality at awareness level.
- Use `lscpu` and GNU `nproc` with appropriate options, read their fields and recognize version differences.
- Reconcile installed, present, possible, online, visible, affinity-eligible and quota-limited resources.
- Read your own allowed CPU list and interpret ranges; distinguish thread affinity, cpusets, scheduling weights and quotas.
- Calculate logical CPUs and a conditional CPU-time upper bound, without equating either to physical throughput.
- Report unknown topology or restrictions explicitly, and select appropriate subsequent measurements for ETL, training and serving workloads.

Scope: read-only inventory and foundational capacity reasoning. No CPU hotplug, affinity modification, cgroup writes, CPU-frequency tuning, benchmark load, privileged access, NUMA binding or production configuration changes. Detailed NUMA inspection is Lesson 23; cgroup mapping, hierarchical controllers and throttling diagnosis are Lesson 24. Per-core activity is Lesson 13.

## 2. CPU topology: from hardware to Linux scheduler

### 2.1 Basic terms

A CPU package is a physical processor package. A socket is the motherboard position or connection for a processor package; in typical server inventory one populated socket corresponds to one package. Modern packages may contain multiple dies or chiplets. Linux or a hypervisor may expose a topology that does not correspond directly to physical connectors.

A physical core contains execution resources that perform instructions. A hardware thread is a hardware execution context with its own architectural state. Simultaneous multithreading (SMT) allows multiple hardware threads of a core to make progress by sharing some core resources. Intel Hyper-Threading is one implementation; not every processor implements SMT, and SMT can be disabled. A logical CPU is an execution target represented to the Linux scheduler. On bare metal a logical CPU normally corresponds to an exposed hardware execution context; a guest vCPU is a virtual execution target instead.

A software thread is a schedulable execution flow belonging to a process. It is not a hardware thread: many software threads may take turns on the same logical CPU. A single ordinary software thread executes on at most one logical CPU at an instant, but may migrate between eligible CPUs over time.

```text
ILLUSTRATIVE — symmetric physical topology (not observed)
Socket/package 0
  Core 0     Core 1
  CPU 0/1    CPU 2/3       two hardware contexts per core
Socket/package 1
  Core 0     Core 1
  CPU 4/5    CPU 6/7
             |
             v
Linux scheduler sees eight logical CPU identifiers.
Runnable software threads compete for execution time on eligible CPUs.
```

The drawing uses simple numbering for teaching. Linux IDs need not be contiguous, ordered by socket or paired consecutively. Core IDs can repeat across packages. Use the reported topology relationship rather than guessing from CPU number. Die and cluster boundaries can matter on actual hardware.

### 2.2 Why SMT is not a multiplier of guaranteed performance

Two hardware threads on one core may share pipelines, caches and bandwidth. SMT can improve utilization of otherwise idle execution resources, but the improvement depends on instruction mix, memory accesses and contention. Two logical CPUs on one core are not two independent physical cores. A single thread may even run more slowly when it shares a core with another demanding thread. Logical CPU count is therefore useful for scheduler accounting, not a direct prediction of FLOPS, instructions per second, requests per second or training throughput.

Heterogeneous processors can contain performance and efficiency cores of different capabilities, with different SMT widths. Virtual topologies may present uniform cores even when underlying physical resources are different. Do not multiply socket count by a single core/thread count unless the reported topology supports that symmetric assumption. Prefer enumerated CPU rows, verified sibling relationships and documented package/core identities.

### 2.3 Worked example — symmetric inventory

ILLUSTRATIVE: two populated sockets, four physical cores per socket, two hardware threads per core, all online.

1. Physical cores = 2 sockets × 4 cores/socket = 8 cores.
2. Logical CPUs = 8 cores × 2 threads/core = 16 logical CPUs.
3. A single fully running software thread may use one CPU-second per wall-clock second, which is 1/16 = 6.25% of a hypothetical aggregate of 16 fully available logical CPUs. This is an accounting fraction, not 6.25% of guaranteed hardware work.
4. If four logical CPUs are offline, 12 remain online. Whether eight physical cores still have at least one online thread depends on which four logical CPUs went offline. Do not subtract four physical cores automatically.

### 2.4 Worked example — irregular topology

ILLUSTRATIVE: package A has four cores with two exposed hardware threads each; package B has four cores with one each. Exposed logical CPUs = (4 × 2) + (4 × 1) = 12. Physical cores represented = 8. A single global value of threads per core cannot describe every core. If package/core labels are missing, the number of physical cores is unknown rather than equal to the logical count.

## 3. CPU architecture, cache and NUMA awareness

### 3.1 Instruction-set architecture (ISA)

An ISA specifies the machine instructions and architectural behavior that software targets. For example, x86-64 and AArch64 are different instruction-set architectures. A native executable built for one normally requires a matching execution environment or a compatible emulation/translation layer. Even within one ISA, optional features vary by CPU, OS and virtual-machine configuration. A vectorized numerical library might select an optimized implementation only when suitable features are available and enabled by its execution environment.

`lscpu` can expose architecture, byte order, CPU operating modes, model and feature flags where supported. An advertised flag is evidence of exposed capability, not a measurement of speed or proof that a particular executable and its libraries can use it. A guest may mask CPU features; a 64-bit architecture label alone does not establish the ABI of every process. Check the actual application/runtime compatibility requirements later when deploying numerical libraries. Do not infer vendor or support from a familiar model string alone.

### 3.2 Cache hierarchy and sharing

Caches store frequently accessed data or instructions closer to execution resources. L1 tends to be small and fast; L2 and L3 tend to be larger, but exact sizes, latency, inclusivity and sharing vary. Some CPUs have separate L1 instruction and data caches; higher levels may be unified. SMT siblings frequently share core-level caches; last-level caches may be shared by many cores, by a cluster or by a die. Never assume a universal per-socket L3 organization.

```text
ILLUSTRATIVE — one possible cache hierarchy
Core 0: thread 0 + thread 1 -> shared core caches (L1/L2)
Core 1: thread 2 + thread 3 -> shared core caches (L1/L2)
                 \         /
                   shared L3
                       |
                   main memory
```

A cache inventory is not a cache-hit measurement. For example, if eight distinct L1 data cache instances are 32 KiB each, the reported total is 8 × 32 KiB = 256 KiB. This does not mean a single core has a 256 KiB L1 cache. If an L3 cache instance of 16 MiB is shared by four cores, summing 16 MiB for each core would incorrectly produce 64 MiB. Distinguish one cache's size, total across distinct instances, and which CPUs share it. Modern `lscpu` summaries aggregate cache sizes differently from older releases; inspect cache-specific output and version before comparing values.

A memory-intensive ETL workload may not scale with CPU count if many threads compete for shared cache or memory bandwidth. Performance counters and controlled measurements come later; do not conclude this bottleneck from inventory alone.

### 3.3 NUMA (Non-Uniform Memory Access)

Some systems organize CPUs and memory into nodes. A CPU's access to memory attached nearer to it can have different latency or bandwidth from access to memory associated with a remote node. A socket is not necessarily a NUMA node: some packages contain multiple nodes, and virtual NUMA topology may be presented separately from hardware.

```text
ILLUSTRATIVE — possible two-node memory path
Node 0: CPUs A ---> local RAM A
             \----> interconnect ----> RAM B
Node 1: CPUs B ---> local RAM B
```

`lscpu` can show node count and CPU membership by node where exposed. This does not measure actual access latency, memory placement, bandwidth or application locality. A system reporting one NUMA node might genuinely have uniform exposed topology or might be a VM hiding underlying topology. Lesson 23 covers `numactl` and `lstopo`; no memory policy changes are required here.

## 4. Seven layers of CPU availability

Keep these concepts separate even when all reported numbers happen to agree.

| Layer | Meaning | Evidence and limitation |
|---|---|---|
| Physical hardware | Actual packages, cores and hardware contexts | Hardware inventory or owner specification; may be inaccessible inside guest |
| Possible CPUs | CPU IDs for which kernel resources permit potential online use | `/sys/devices/system/cpu/possible`; not necessarily all present |
| Present CPUs | CPU IDs identified as present by this kernel | `/sys/devices/system/cpu/present`; not all necessarily online |
| Online CPUs | CPUs available for scheduling at the system level | `/sys/devices/system/cpu/online`, `lscpu`; may include CPUs unavailable to a given thread |
| Visible CPUs | CPUs described by exposed OS interfaces | `lscpu`, `/proc/cpuinfo`; visibility may be filtered or virtualized |
| Eligible CPUs | CPU IDs on which a particular thread can execute | Own `Cpus_allowed_list` / read-only affinity query; can change |
| Effective CPU-time entitlement | Time budget and competition within the applicable scheduling hierarchy | cgroup quotas/weights and observations; not a static integer core count |

Installed is the term used by GNU `nproc --all` for the installed processing-unit count. In a VM/container this is an OS/tool view, not an independent count of host silicon. Possible, present, online and visible are not universally interchangeable with that number. Sysfs may be absent, filtered or expose host-like data. Offline IDs may include IDs unavailable because of kernel configuration as well as CPUs taken offline; do not calculate them blindly from the installed count.

### 4.1 CPU list notation

`0-3,8,10-11` denotes `{0,1,2,3,8,10,11}`. A range includes both endpoints. Count = (3 − 0 + 1) + 1 + (11 − 10 + 1) = 7. CPU 11 is an identifier, not a count of 12 CPUs. The list `2,4,6` has three members. Treat malformed, absent or overlapping lists carefully; if parsing general lists, validate and deduplicate before counting. Do not count comma-separated tokens as CPUs. An empty offline list can mean no CPUs in that reported set; an unreadable file is unknown, not an empty set.

### 4.2 How affinity and cpusets constrain a thread

Affinity is the set of CPU IDs on which a thread is allowed to execute. Linux checks scheduling eligibility against restrictions such as online availability and cpuset cgroups. In a simple stable model:

```text
requested affinity ∩ online CPUs ∩ effective cpuset -> eligible CPUs
```

For example, online `0-7`, cpuset `2-5`, requested affinity `0,2,3,6` yields `{2,3}`. A real read of the effective affinity is preferable to reconstructing a requested mask: the kernel may already enforce restrictions; task migration and hotplug can change the answer. `Cpus_allowed_list` describes the selected task, not automatically every thread in the process or all workers. In this lesson query only your dedicated shell and the command itself. Do not change affinity to demonstrate it.

Cpusets govern which CPU IDs tasks in a group may use; the v2 `cpuset.cpus.effective` file gives the effective active set where supported. An empty configured `cpuset.cpus` can inherit a parent set; it is not evidence of zero permitted CPUs. Cgroup membership, parent restrictions and namespace visibility matter. A mask of four eligible CPUs does not reserve them exclusively. Other tasks can execute there, and threads can migrate within their permitted mask. A group's tasks can have different masks, so a single thread's list is not necessarily the union of all its workers' lists.

### 4.3 CPU quotas, weights and capacity

Affinity answers **where**; a quota answers **how much aggregate CPU time**; a weight influences the relative allocation when eligible tasks compete. In ordinary fair-class workloads, cgroup v2 `cpu.max` contains a quota and period in microseconds, or `max` plus a period. A quota of `100000 100000` represents 100,000 µs of aggregate CPU time per 100,000 µs period: about one CPU equivalent over sustained periods. It does not restrict execution to a particular logical CPU.

Suppose four workers can run on four eligible CPUs. With a 100 ms budget in a 100 ms period, all four running simultaneously can consume that budget in about 25 ms of wall time in the simplified model (4 × 25 ms = 100 CPU-ms). They may then be throttled until replenishment. Real timing depends on hierarchy, scheduling and accounting, workload arrivals and burst settings. This is a theoretical illustration, not a measured throttling trace.

| `cpu.max` (ILLUSTRATIVE) | Calculation | Nominal long-run quota in CPU equivalents |
|---|---|---:|
| `50000 100000` | 50,000 / 100,000 | 0.5 |
| `150000 100000` | 150,000 / 100,000 | 1.5 |
| `400000 100000` | 400,000 / 100,000 | 4 |
| `max 100000` | no finite quota at this level | unknown effective limit until hierarchy inspected |

For a workload whose workers share the same eligible set and are subject to the same fair-class limits, a simple long-window upper bound on CPU-time rate is:

`min(eligible CPU count, all applicable finite ancestor and local quota/period ratios)`.

If four CPUs are eligible and a parent quota is 1.5 while the local quota is 2, the upper bound is min(4, 1.5, 2) = 1.5 CPU-seconds per second, subject to sharing with other workloads. Over ten seconds that is approximately 15 CPU-seconds in a sustained-rate model, ignoring boundary/burst effects. If an ancestor is hidden, report the limit as a **visible** upper bound only. This model assumes common affinity and compatible accounting; do not apply it to a mixed set of threads with different constraints without further analysis. Even the upper bound does not guarantee delivered compute or latency. CPU weight (Lesson 07), competing workloads, interrupts, SMT, virtualization scheduling and hardware performance can reduce useful work. Cgroup v1 has different interfaces and semantics; detailed inspection is deferred to Lesson 24.

## 5. Using `lscpu`: inventory and topology

### 5.1 Purpose and internal mechanism

`lscpu` is supplied by util-linux on many Linux distributions. It assembles CPU information from kernel interfaces such as sysfs and `/proc/cpuinfo`, sometimes using architecture-specific mechanisms. It is not a load generator, profiler, CPU benchmark or permission probe. A successful command establishes that the available interface was read; it does not certify the physical host or workload entitlement.

Typical syntax (check the local manual and help):

```text
lscpu [OPTIONS]
```

| Command | Purpose and output | Important limitations |
|---|---|---|
| `lscpu` | Human-readable architecture/topology summary | Default labels, grouping and fields vary |
| `lscpu --version` | Report util-linux version | Version does not prove all architecture fields are supported |
| `lscpu --help` | List available options/columns | Inspect installed implementation before selecting columns |
| `lscpu -e=CPU,CORE,SOCKET,ONLINE` | Explicit extended columns, one CPU row per exposed entry | IDs and missing fields depend on OS visibility; extended mode normally includes offline rows |
| `lscpu -b -e=CPU,CORE,SOCKET,ONLINE` | Online-only extended table | `-b` means online CPUs in this context, not bytes |
| `lscpu -p=CPU,CORE,SOCKET` | Parsable table, generally with comment/header lines and online CPUs | Do not treat comments as data; explicit columns preferred |
| `lscpu -C` | Cache table on supported releases | Column names and cache reporting vary |
| `lscpu -J` | JSON summary on supported releases | JSON schema and fields are not permanently stable |

`-a` with `-e` or `-p` requests online and offline entries. `-B` (uppercase) requests bytes for sizes; it is different from `-b`. `-e` and `-p` take optional column lists; attach with `=` to avoid ambiguity. A blank or unsupported column is not zero. Normal successful execution returns status 0; capture nonzero status and the error before interpreting results. No elevated permissions are needed for usual accessible inventory; do not change permissions when a field is absent.

### 5.2 Reading a summary

ILLUSTRATIVE output excerpt, not observed:

```text
Architecture:           x86_64
CPU(s):                 16
On-line CPU(s) list:    0-15
Thread(s) per core:     2
Core(s) per socket:     4
Socket(s):              2
NUMA node(s):           2
NUMA node0 CPU(s):      0-7
NUMA node1 CPU(s):      8-15
```

Interpret in this order: environment/architecture, total exposed CPU count and online set, topology grouping, cache sharing and NUMA membership. The symmetric calculation agrees with 16 logical CPUs, but the numbers still do not tell you the workload's affinity or CPU quota. CPU model, MHz, BogoMIPS or advertised frequency are not a reliable standalone performance benchmark. Clock rate is not achieved instructions per second; modern CPUs change frequency, and virtualization may hide or approximate it.

### 5.3 Reading a per-CPU table

ILLUSTRATIVE subset of a separate small system:

```text
CPU CORE SOCKET ONLINE
  0    0      0    yes
  4    0      0    yes
  1    1      0    yes
  5    1      0     no
  2    0      1    yes
  6    0      1    yes
  3    1      1    yes
  7    1      1    yes
```

Eight CPU rows, seven online rows, four represented core groups when the `(SOCKET, CORE)` pair identifies cores in this simplified fixture. CPU 0 and 4 share one core in the presented table. CPU 0 and 2 have the same core label but belong to different sockets. Real labels can be globally normalized by the tool or require additional die/cluster/sibling information. Do not infer physical relationships from missing or artificial topology. Count explicit rows and verify the appropriate core identity semantics for that system. `lscpu` is a snapshot; online state can change during collection.

## 6. Using `nproc`: a context-dependent integer

GNU coreutils `nproc` reports a count intended for the current execution context. It is convenient for selecting candidate parallelism, but not an oracle for resource allocation. It may return fewer units than the system online count. Affinity, implementation, environment variables and release-specific quota support affect the result. Inspect `nproc --version` and local documentation. GNU upstream coreutils 9.8 introduced cgroup v2 CPU-quota awareness; older builds can report an affinity-based value even when the CPU budget is smaller. Distribution patches and later bug fixes may alter behavior; do not infer support solely from version or expect a universal rounding algorithm for fractional quotas.

| Command | Interpretation |
|---|---|
| `nproc` | Count of available processing units according to installed implementation and calling context |
| `nproc --all` | GNU installed-unit count, ignoring the normal available-count restrictions (not proof of host hardware) |
| `nproc --ignore=1` | Request one fewer unit where possible; GNU result is at least one |
| `nproc --version` | Identify implementation/version; BusyBox or other variants can differ |
| `nproc --help` | Check supported flags |

In newer GNU releases, `OMP_NUM_THREADS` can influence the minimum reported count and `OMP_THREAD_LIMIT` can influence the maximum. Older releases may interpret these variables differently (for example, returning the requested thread count directly). `--all` disregards those OpenMP settings. These variables also have application/runtime-specific meanings; do not confuse the command's returned integer with actual number of application threads. A temporary `env` invocation changes only that child command's environment, not the shell or kernel resource configuration. Do not globally export settings to manipulate observed capacity.

ILLUSTRATIVE: `nproc --all` returns 16, `nproc` returns 4, and the effective affinity contains four IDs. This is consistent with an affinity-restricted execution context but does not prove the cause of the difference without checking version, environment and limits. With quota 0.5 CPU equivalent, `nproc` still returns a positive integer; no integer count precisely expresses a fractional budget.

## 7. Read-only affinity and OS interfaces

`/proc` and `/sys` are kernel-generated interfaces. Do not edit them. Query selected fields only; avoid full process status, environment dumps, unrelated PIDs and sensitive inventory in shared reports.

| Command | Meaning |
|---|---|
| `grep '^Cpus_allowed_list:' /proc/self/status` | Effective allowed CPU list of the reading process (`grep` in this example), not necessarily the shell |
| `grep '^Cpus_allowed_list:' /proc/$$/status` | Selected field for the current dedicated shell's PID |
| `taskset -pc "$$"` | Read-only list query for the shell; no mask operand supplied |
| `cat /sys/devices/system/cpu/online` | Kernel's reported online set |
| `cat /sys/devices/system/cpu/present` | Present set |
| `cat /sys/devices/system/cpu/possible` | Possible set |

`taskset` also has state-changing forms. They are out of scope and must not be used here. The query is optional if the utility is unavailable. `grep` status 0 means match found, 1 means no matching field, and 2 indicates an error for typical GNU grep; do not conflate 1 or 2 with an empty CPU set. The shell and its ordinary child typically inherit affinity, but conditions can change. Cross-check close in time. A shell subshell using `$$` can refer to the original shell; the scripts below use a fresh Bash invocation and query its main thread.

## 8. Practical contract and laboratory admission

All commands are read-only with respect to system configuration; the environment-comparison commands modify only an individual child command's environment. Use an authorized ordinary-user private Linux lab, preferably a disposable local VM. You need Bash, util-linux (`lscpu`, optional `taskset` and `findmnt`), GNU coreutils (`nproc`, `env`, `date`, `cat`, `timeout`, `id`) and grep. Local command help determines actual availability. Do not install software for this exercise without the upstream package review; an absent tool can use the supplied fixtures instead. No root/sudo, paid cloud or GPU required.

Use a modest lab with known CPU count and resource headroom; do not inventory a huge shared host or collect other tenants' data. Prefer at most 64 visible CPUs for the full human-readable table. Keep evidence private, omit hostnames, raw feature/vulnerability listings, model/serial details if sensitive, and internal paths from shared reports. No persistent output is created by the scripts. Each command has a five-second watchdog; this is not a guarantee for uninterruptible kernel operations. Stop on unexpected pressure, permission denial or unexpected output scope; never retry with elevated privileges. If the tool is missing, unsupported or blocked, mark the observation PENDING/BLOCKED. The stage G3 safety and G4 lab gates remain binding; do not treat success here as a waiver of upstream admission.

Evidence categories: OBSERVED means actual execution with timestamp, scope, command and status; DOCUMENTED means tool behavior from documentation; ILLUSTRATIVE and SIMULATED are teaching fixtures; CALCULATED means arithmetic on stated inputs; HYPOTHESIS needs a test; VERIFIED FINDING requires corroboration and remaining uncertainty; PENDING/BLOCKED means missing verification. The sample tables are illustrative, not your computer's measurements.

## 9. Guided practical A — reconcile CPU inventory and affinity

Save the following in a private newly created lab directory as `cpu-inventory.sh` if using a script. Review before executing. Invoke as `bash cpu-inventory.sh` in a dedicated admitted ordinary-user shell. Do not pipe remote scripts into Bash. The prompt is an additional check, not evidence of authorization on its own. The function prints each command and status; a failed optional observation remains unknown. The script uses no traps, background tasks or mutations that require rollback.

```bash
#!/usr/bin/env bash
# Read-only inventory. Run only in an admitted private ordinary-user lab.
if [[ $(id -u) -eq 0 ]]; then
    printf 'REFUSED: ordinary user required\n' >&2; exit 1
fi
read -r -p 'Admitted private lab, authorized inventory, <=64 visible CPUs? Type YES: ' answer
[[ $answer == YES ]] || { printf 'REFUSED: admission not confirmed\n' >&2; exit 1; }
for tool in timeout date lscpu nproc grep cat; do
    command -v "$tool" >/dev/null || { printf 'BLOCKED: %s missing\n' "$tool" >&2; exit 2; }
done
export LC_ALL=C
failed=0
observe() {
    local rc
    printf '\nUTC=%s command:' "$(date -u +%FT%TZ)"
    printf ' %q' "$@"; printf '\n'
    timeout 5s "$@"; rc=$?
    printf 'status=%s\n' "$rc"
    if (( rc != 0 )); then failed=1; fi
    return 0
}
observe lscpu --version
observe nproc --version
observe lscpu
observe lscpu -e=CPU,CORE,SOCKET,ONLINE
observe nproc
observe nproc --all
observe grep '^Cpus_allowed_list:' "/proc/$$/status"
observe grep '^Cpus_allowed_list:' /proc/self/status
for field in possible present online offline; do
    path="/sys/devices/system/cpu/$field"
    if [[ -r $path ]]; then observe cat "$path"; else printf 'PENDING: %s unavailable\n' "$field"; failed=1; fi
done
if command -v taskset >/dev/null; then observe taskset -pc "$$"; else printf 'PENDING: taskset unavailable\n'; fi
printf '\nRequired/attempted observation failures: %s (0 none, 1 at least one)\n' "$failed"
exit "$failed"
```

Explain `local rc`, `timeout`, `printf %q`, quoting, `LC_ALL=C`, `command -v` and captured `$?` using the Module 01 shell foundations. The script emits a status for each attempted command; exit 0 does not certify hardware topology. A missing optional `taskset` is explicitly marked pending without failing the other observations. GNU timeout normally returns 124 on timeout; treat timeout as missing evidence rather than force access. If the lab is inaccessible, do not execute the script: use the worksheet in Section 12 with fixture A.

### 9.1 Interpret and verify

1. Record the `lscpu` and `nproc` versions and whether the system is bare metal, VM, WSL, container or unknown (owner evidence plus exposed hints, not a guessed classification).
2. Read the total CPU rows and online subset, count the reported allowed list and compare to the read-only `taskset` result if available. In an ordinary stable shell the two queries should agree; if not, preserve timestamps and investigate scope or changes.
3. Compare `nproc` and `nproc --all`. A difference is a clue, not evidence of a particular restriction. If they agree, that does not rule out quota limitations.
4. Use optional read-only inventory `lscpu -C` and `lscpu -J` only if the local help supports them. `-C` can help identify size per instance versus aggregate; `-J` is useful for later structured reports, but this lesson does not prescribe a JSON schema. Capture status and avoid publishing raw model identifiers.
5. Record whether topology is reported or hidden. Do not claim actual host sockets from guest topology. Compare online IDs and effective allowed IDs, noting when separate time samples disagree.

Expected outcome: a defensible inventory, not a benchmark. The allowed list should be nonempty for an executing task. Successful queries can report different counts without contradiction. If output is incomplete, explain which layer remains unknown.

## 10. Guided practical B — observe environment-sensitive counting

This activity runs only short `nproc` invocations. It does not execute OpenMP workloads, start worker threads intentionally, alter the current shell environment, modify affinity or change quotas. In the same admitted private lab, save as `cpu-count-context.sh` and invoke via Bash after review.

```bash
#!/usr/bin/env bash
if [[ $(id -u) -eq 0 ]]; then printf 'REFUSED: ordinary user required\n' >&2; exit 1; fi
read -r -p 'Admitted private lab? Type YES: ' answer
[[ $answer == YES ]] || { printf 'REFUSED: admission not confirmed\n' >&2; exit 1; }
for tool in timeout date env nproc; do
    command -v "$tool" >/dev/null || { printf 'BLOCKED: %s missing\n' "$tool" >&2; exit 2; }
done
failed=0
observe() {
    local rc
    printf '\nUTC=%s command:' "$(date -u +%FT%TZ)"
    printf ' %q' "$@"; printf '\n'
    timeout 5s "$@"; rc=$?; printf 'status=%s\n' "$rc"
    if (( rc != 0 )); then failed=1; fi
    return 0
}
observe nproc --version
observe nproc
observe env -u OMP_NUM_THREADS -u OMP_THREAD_LIMIT nproc
observe env -u OMP_NUM_THREADS OMP_THREAD_LIMIT=1 nproc
observe env -u OMP_THREAD_LIMIT OMP_NUM_THREADS=2 nproc
observe env -u OMP_NUM_THREADS OMP_THREAD_LIMIT=1 nproc --all
observe env -u OMP_NUM_THREADS -u OMP_THREAD_LIMIT nproc --ignore=1
exit "$failed"
```

`env -u NAME` removes a variable from the child environment. `NAME=value` sets it for the following command. Neither changes CPU entitlement. Do not print your complete environment. GNU versions generally honor the named variables according to their documented rules; alternate tools may differ, and other restrictions may apply. Compare results against local documentation rather than expecting a fixed number. The `OMP_NUM_THREADS=2` example is only a count query; do not start two actual workers on a restricted system. `--all` is included to contrast the normal count, not to size a worker pool. `--ignore=1` does not reserve one CPU for the OS or isolate other workloads.

ILLUSTRATIVE results in a hypothetical four-CPU context without quota limitations: ordinary count 4, clean environment 4, thread limit 1, `OMP_NUM_THREADS=2` count may be 2 on older releases or remain 4 when treated as a minimum, `--all` 4, ignore-one 3. Exact behavior depends on implementation. Explain why a larger returned count is not a promise of capacity and a smaller returned count is not a kernel configuration change. No cleanup beyond optional removal of your two private scripts after evidence is saved. Do not remove shared or unfamiliar files.

## 11. Guided practical C — cgroup awareness (conditional read-only path)

Lesson 24 owns full cgroup resolution. Here we inspect only what can be confidently mapped. First read the dedicated shell's membership and cgroup2 mount information with:

```text
cat /proc/$$/cgroup
findmnt -t cgroup2 -o TARGET,FSROOT,FSTYPE
```

Run one at a time only if available, in the admitted lab, with `timeout 5s` preceding the command if needed. The `0::` line denotes the v2 membership path. Mount target is where the filesystem appears; mount root indicates which part of the hierarchy is mounted. In simple environments where membership is exactly `0::/` and a single cgroup2 mount is at `/sys/fs/cgroup` with filesystem root `/`, the visible root is the current membership view. Even then, namespace boundaries may hide ancestors. If mapping is not clearly established, do not guess by concatenating paths; mark quota/cpuset as unknown and defer mapping to Lesson 24.

For that simple case only, this optional script implements the condition conservatively. The learner must already have confirmed the environment and mapping are appropriate. Multiple mounts, other membership paths and unavailable fields are not errors to fix by changing the system. Output is private evidence.

```bash
#!/usr/bin/env bash
if [[ $(id -u) -eq 0 ]]; then printf 'REFUSED: ordinary user required\n' >&2; exit 1; fi
read -r -p 'Admitted lab; visible cgroup scope reviewed? Type YES: ' answer
[[ $answer == YES ]] || { printf 'REFUSED: admission not confirmed\n' >&2; exit 1; }
for tool in timeout findmnt cat date grep; do
    command -v "$tool" >/dev/null || { printf 'BLOCKED: %s missing\n' "$tool" >&2; exit 2; }
done
printf 'UTC=%s\n' "$(date -u +%FT%TZ)"
# Obtain the mount view and membership separately; stop on errors.
mount_view=$(timeout 5s findmnt -rn -t cgroup2 -o TARGET,FSROOT,FSTYPE)
rc=$?; printf 'findmnt status=%s\n' "$rc"
(( rc == 0 )) || exit 2
membership=$(timeout 5s cat "/proc/$$/cgroup")
rc=$?; printf 'membership read status=%s\n' "$rc"
(( rc == 0 )) || exit 2
if [[ $mount_view != '/sys/fs/cgroup / cgroup2' || $membership != '0::/' ]]; then
    printf 'PENDING: non-simple or unsupported mapping; defer to Lesson 24\n'; exit 2
fi
printf 'Visible root mapping: /sys/fs/cgroup; hidden ancestors not excluded\n'
failed=0
for field in cpu.max cpuset.cpus.effective; do
    path="/sys/fs/cgroup/$field"
    if [[ -r $path ]]; then
        printf 'UTC=%s field=%s\n' "$(date -u +%FT%TZ)" "$field"
        timeout 5s cat "$path"; rc=$?; printf 'status=%s\n' "$rc"
        if (( rc != 0 )); then failed=1; fi
    else
        printf 'PENDING: %s not readable or absent\n' "$field"; failed=1
    fi
done
exit "$failed"
```

The strict string check intentionally rejects alternative valid layouts rather than attempting general namespace resolution. If the visible root has no `cpu.max`, report absent, not unlimited. Interpret `max` only as no finite quota at that exposed level. Read the cpuset as an eligible group set, not a CPU reservation. Compare to shell affinity from Activity A without asserting the whole host is visible. If limits change between samples, preserve both and flag the comparison. No settings are written; no recovery action is required.

## 12. Worked diagnostic cases and independent evidence method

Each case below is SIMULATED. The numbers demonstrate reasoning, not observed hardware or measured production performance.

### Case A — CPU count mismatch

`lscpu` displays 16 online, `nproc --all` 16, shell affinity `4-7`, clean `nproc` 4, visible `cpu.max` = `100000 100000`. Affinity has four IDs; nominal budget = 1 CPU equivalent. Four CPU-bound workers may consume the same aggregate budget rather than four full CPU equivalents. A single-worker versus multiworker performance comparison would need matched work, outputs, cgroup evidence and timing in an admitted future lab. A hidden parent limit remains possible. Do not claim a proven bottleneck from inventory.

### Case B — many logical CPUs, little parallelism

An eight-logical-CPU context reports 12.5% aggregate busy CPU and one serial worker consistently close to 100% of one logical CPU under the one-CPU normalization convention. These metrics can agree (100/8 = 12.5%). Serial compute is a hypothesis; corroborate with per-core activity (Lesson 13), task progress and repeated sampling. More workers may help only if the algorithm can parallelize, and resource constraints allow it. Do not change affinity or priority based on the snapshot.

### Case C — version-dependent `nproc`

Two identical VM configurations expose eight online CPUs and an eight-CPU allowed list. The quota is `200000 100000` (2 CPU equivalents). A quota-unaware utility reports 8; a quota-aware utility may report 2. This is a tool-semantics difference consistent with the same CPU budget, not necessarily an infrastructure change. Record exact versions, local documentation and OpenMP context; verify cgroup mapping. Do not manually override worker count with the larger installed count.

### Case D — fractional quota

Affinity `0-3`, quota `50000 100000`, one worker with sustained compute. A single runnable thread can consume 50 CPU-ms in a 100 ms period in the simplified quota model, about 50% of one CPU over the interval. Four eligible CPUs do not supply four CPU equivalents. A displayed integer `nproc` value cannot fully represent the fractional budget. Consider throttling counters and observed progress later; do not create contention to test this now.

### Case E — same vCPU count, different throughput

VM A and VM B both expose four vCPUs. The same correct preprocessing job reports 200 records/s and 120 records/s respectively in a hypothetical controlled measurement. A has 200/120 ≈ 1.67× throughput, but that does not establish a physical-core difference. CPU model/frequency, SMT, host scheduling, quotas, caches, memory bandwidth, I/O, compiler flags and measurement conditions may differ. Request compatible observations before attributing cause; virtualization may hide the physical topology.

### Case F — cache and NUMA awareness

A dual-node training host exposes 16 CPUs. Eight data-loader workers concentrated on one node may compete for cache/memory resources or wait for remote data. Node membership alone is not evidence of remote accesses. Record placement and progress with authorized methods later. Do not use arbitrary binding or treat topology distance as measured nanoseconds. The bottleneck could instead be dataset storage, decompression, quota or synchronization. Preserve correctness and test one change at a time in a later admitted lab.

### Evidence worksheet

| Field | Record |
|---|---|
| Observation date/time | UTC start/end; note changes between commands |
| Lab authorization and environment | Ordinary-user, VM/WSL/container/native or unknown; no sensitive identifiers |
| Kernel and utility versions | `uname -r` if authorized; `lscpu --version`; `nproc --version` |
| Architecture and topology | Exposed sockets, core grouping, hardware-thread count, architecture; unknown if unavailable |
| Cache and NUMA | Exposed sizes and sharing scope; node membership; unknown if unsupported |
| Possible/present/online sets | Exact sanitized lists or counts; label source |
| Own affinity | Shell allowed list/count; `taskset` corroboration or PENDING |
| Installed/available count | `nproc --all`, `nproc`, clean environment and temporary environment results |
| Visible group restrictions | Verified scope, quota/period, effective cpuset or PENDING; hidden ancestors possible |
| Derived capacity | Calculation with denominator, assumptions, units and bounds |
| Interpretation | What agrees, what differs, and why; alternative hypotheses |
| Evidence and status | Exact command, exit status, sanitized excerpt, OBSERVED/DOCUMENTED/etc. |
| Next verification | What would distinguish hypotheses; no mutation authorized by this lesson |

For independent verification, count list members by hand, reconcile online rows with the sysfs list, corroborate the shell's list via `taskset -pc` if installed, and repeat one short inventory if readings disagree. Cross-check cgroup arithmetic without pretending to know hidden ancestry. Do not combine different time periods or host/guest namespaces. Success statuses prove execution, not correctness of your interpretation.

## 13. Engineering applications and environment compatibility

| Environment | What can be seen | What must remain conditional |
|---|---|---|
| Native Linux | Often real CPU topology, sysfs, cache data | BIOS/firmware, hotplug, affinity, limits, hardware heterogeneity |
| VM/cloud VM | Guest vCPUs and presented topology | Physical host placement, overcommit, host CPU sharing, exposed features |
| Container | Shared kernel, possibly host-like CPU inventory and restricted task affinity | Cgroup hierarchy, mount/namespace mapping, quota and hidden ancestors |
| WSL 2 | Linux kernel in a managed virtualized environment | Presented vCPUs, host scheduling, actual hardware, configured limits |
| WSL 1/minimal or non-GNU systems | May emulate or omit Linux interfaces, or use alternate utility implementations | Feature availability and semantics; use fixtures rather than force compatibility |

### Selecting candidate worker counts

A data engineering pipeline may use multiple workers for parsing or decompressing files; a training process may use CPU workers to prepare accelerator input; an inference host may have separate request workers and numerical-library thread pools. More concurrency can hide waiting in I/O-bound jobs, but oversubscription in CPU-bound work increases competition and sometimes tail latency. An outer pool of four workers each creating four computational threads can produce up to 16 such threads (assuming all four pools actually create four and all are active). This is a demand estimate, not a measurement of runnable tasks. Compare it to eligible CPUs and budgets. A CPU entitlement of two equivalents cannot support 16 continuously running CPU equivalents over time.

For future performance experiments, start with a conservative candidate concurrency appropriate to the known budget, reserve operational headroom as required by the environment owner, and measure fixed work, output correctness, latency, throughput, memory and throttling. There is no universal `workers = nproc` rule. A small CPU budget may coexist with more I/O concurrency; a memory-bound workload may prefer fewer workers. In this lesson you are planning tests, not implementing worker pools or conducting benchmarks. CPU topology helps right-size workloads and control infrastructure cost, but utilization alone does not establish cost per successful task. Compare equivalent workloads and actual billed resource scope later.

## 14. Common mistakes and corrective approaches

| Mistake | Correction |
|---|---|
| CPU(s) equals physical cores | Inspect topology and SMT; guest CPU count is not physical host count |
| Socket count equals NUMA node count | Read actual node relationships |
| Highest CPU ID + 1 equals available count | Expand and count unique IDs |
| Every online CPU belongs to my job | Read effective affinity and resource limits |
| `nproc` always handles quota | Check implementation/version and group scope |
| `nproc --all` gives optimal workers | Treat as installed-unit inventory only |
| `--ignore=1` reserves CPU | It only changes the reported count |
| Four eligible CPUs means four reserved CPUs | Affinity limits location, not exclusivity or entitlement |
| `cpu.max` is a count of cores | Divide quota by period; distinguish time budget from place |
| `max` means no effective parent limit | Inspect applicable hierarchy or report unknown |
| Two SMT siblings double performance | Measure real workload; shared resources matter |
| Sum shared caches for every CPU | Count distinct instances and inspect sharing |
| Missing topology means zero cores/nodes | Mark unavailable and investigate visibility |
| Inventory alone proves a bottleneck | Correlate task activity, pressure, progress and controlled tests |
| Change affinity to fix low throughput | No mutation here; verify cause and obtain authorization first |

## 15. Independent exercises (attempt before requesting solutions)

Do not use AI-generated answers as evidence of your understanding. Work independently, retain your reasoning, then ask for review. No exercise requires changing system state or purchasing hardware.

1. **Topology drawing.** A symmetric system exposes three packages, four cores/package and two hardware contexts/core. Draw the hierarchy and compute represented core and logical CPU counts. Explain how your reasoning changes if six logical CPUs go offline without a sibling map.
2. **Irregular topology.** A package has two SMT-2 cores and four SMT-1 cores. Find the logical count and physical core count. Explain why multiplying every core by two is wrong.
3. **CPU list and intersection.** Online `0-15`, cpuset `2-7,12-13`, requested mask `1,3-5,8,12,14`. Determine the eligible set and count. State which of these restrictions the observed task affinity already reflects.
4. **Quota calculation.** Eight eligible CPUs, local `250000 100000`, parent `175000 100000`. Calculate the visible sustained CPU-time bound, and an approximate ten-second upper bound ignoring period-boundary effects. Explain why neither proves delivered throughput.
5. **Inventory interpretation.** A guest reports 2 sockets, 4 cores/socket and 1 thread/core; the `nproc` result is 3 and allowed list `0,2,4`. Explain what you can establish, what you cannot establish about physical hardware, and what other restrictions to check.
6. **Cache/NUMA.** Four cores share one 8 MiB L3; each core has a private 64 KiB L1 data cache. Compute totals without double-counting. Explain why inventory does not establish hit rate or remote-memory latency.
7. **Live reconciliation.** In an admitted lab run Activities A and B; if Activity C's mapping is not established mark the cgroup portion pending. Fill the worksheet, including actual versions, status and scope; compute all applicable bounds. If the lab is unavailable, use Case A and an additional invented fixture labeled SIMULATED. This does not satisfy the live gate.
8. **Engineering diagnosis.** A CPU-bound model preprocessing job launches six workers on four eligible CPUs with a nominal quota of 1.5. Explain why this does not automatically increase throughput, identify at least two alternative bottlenecks and design a future controlled comparison (do not execute it now). Specify success metrics, correctness checks, resource and safety boundaries.

## 16. Mastery verification and next dependencies

Proposed formative assessment: independently explain the topology hierarchy, identify SMT sharing and guest boundaries, calculate counts from explicit rows and lists, reconcile `lscpu` and `nproc`, identify thread-affinity scope, calculate a quota in CPU equivalents, and defend why counts and budgets differ from measured performance. The learner must produce sanitized evidence for Activities A/B when admitted and supported. Activity C is conditional; missing scope must be marked pending, not fabricated. A simulated analysis can demonstrate conceptual competence but does not certify live Linux operation. Do not pass G3 safety or G4 live practical gates by averaging conceptual scores with unsafe or missing evidence. Revisit prerequisite lessons and retry only when authorized.

Completion criteria: every applicable arithmetic answer correct or corrected with explanation; accurate unit and scope statements; successful read-only inventory and independent cross-check (or explicitly pending live gate); no unauthorized changes; evidence classified and limitations documented; a reasoned workload-parallelism decision that does not promise performance. No numerical pass threshold is imposed beyond this proposed qualitative contract and the authoritative stage gates.

Next scheduled lesson: `09-proc-cpuinfo-meminfo-and-process-status.md` expands kernel-generated CPU, memory and process-status inspection. Lessons 11–13 reuse this topology when interpreting run queues and per-logical-CPU activity; Lesson 23 expands NUMA locality; Lesson 24 expands cgroups and throttling; Lessons 34 and 42 apply capacity reasoning to workload bottlenecks. The health-monitoring toolkit and later integrated capstone reuse your inventory worksheet. Do not declare those capabilities mastered yet.

**Key principle:** Hardware topology describes the execution targets Linux can see. Affinity describes where a thread can run. A quota describes the time it may consume. Useful workload throughput must still be measured under defined conditions.
