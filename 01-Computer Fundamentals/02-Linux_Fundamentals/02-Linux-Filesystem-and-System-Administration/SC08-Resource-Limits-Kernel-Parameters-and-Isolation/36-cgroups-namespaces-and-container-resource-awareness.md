# 36 — Cgroups, namespaces and container resource awareness

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `02-Linux-Filesystem-and-System-Administration/`  
**Subcategory:** `SC08-Resource-Limits-Kernel-Parameters-and-Isolation/`  
**Scheduled file:** 38/70 · Lesson identifier: 36

## 1. Purpose, prerequisites and learning outcomes

Suppose two data workers share one Linux machine. One downloads and prepares a dataset; another serves predictions. Both need CPU time, memory and disk access. If the first worker consumes every available resource, the second may become slow or fail. Giving each worker a different directory and user account helps control access but does not by itself assign CPU time or memory. Giving each worker a resource budget also does not automatically prevent it from accessing another worker's files.

Linux provides different mechanisms for these different problems. **Control groups (cgroups) organize and manage resources for groups of processes. Namespaces provide separate views of selected system resources.** Together with additional protection mechanisms, they form much of the foundation of Linux containers. This lesson teaches you to recognize, inspect and interpret these mechanisms. It does not teach you to build a container runtime or reconfigure a running host.

| Prerequisite | Knowledge to reuse |
|---|---|
| [Virtual filesystems](../SC01-Filesystem-Architecture-and-File-Search/02-proc-sys-dev-and-virtual-filesystems.md) | `/proc` and `/sys` expose kernel state through file interfaces. |
| [Process identities](../SC02-Users-Groups-Permissions-and-Privilege-Management/04-users-groups-uids-gids-and-id-groups-getent.md) | UID, GID, process credentials. |
| [Least privilege](../SC02-Users-Groups-Permissions-and-Privilege-Management/10-sudo-su-least-privilege-and-safe-visudo-concepts.md) | Authorization and boundaries. |
| [Mount inventory](../SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/14-lsblk-blkid-findmnt-and-storage-device-inventory.md) | Distinguish filesystem type, mount point and underlying resource. |
| [Custom services](../SC06-Systemd-Services-and-Logging/47-custom-systemd-service-unit-configuration.md) | A service manager launches processes under policy. |
| [Resource limits](35-ulimit-prlimit-and-resource-limits.md) | Process rlimits, soft/hard limits and inheritance. |
| Stage 0 and Module 01 | Processes and threads, CPU scheduling, virtual memory, devices, VMs and containers, shell variables, quoting, exit status. |

**Entry diagnostic:** Explain why a process can have a 64-descriptor limit even on a powerful host; distinguish PID from UID; explain the difference between a mount point and a device; convert 512 MiB to bytes; explain why a VM's kernel differs from a container's shared kernel. Revisit the upstream topic if you cannot explain each answer. Do not assume completion of a lesson proves mastery.

After this lesson you should be able to:

- Explain cgroup membership, hierarchy, controllers, accounting and enforcement.
- Recognize v1, v2 and hybrid or incomplete views using evidence, not distribution guesses.
- Interpret common CPU, memory, task-count and block-I/O interfaces, their units and limits.
- Identify the eight main namespace types and their purposes, including what they do not isolate.
- Distinguish a container's view from host capacity and from its effective resource entitlement.
- Inspect only the current authorized process and cgroup view, record evidence and recognize uncertainty.
- Diagnose supplied resource and isolation scenarios without changing kernel state.

**Proposed study plan:** 2–3 hours plus remediation. Study the diagrams, predict the calculations, perform the read-only observations, attempt simulated incidents, then complete the independent checks. No new packages, cloud instance, GPU, container engine or paid software is required. A disposable Linux VM is preferred; an authorized restricted container or Linux shell can satisfy the observational subset.

**Evidence convention:** D = documented behavior; I = illustrative numbers or output; S = simulated incident; E = actual observation in an identified environment; P = pending. Every displayed sample in this lesson is I/S unless you collect your own E. An observation is a snapshot, not proof of enforcement. Never record an unperformed experiment as E.

## 2. Foundations: from one process to a workload group

### 2.1 Three questions, three different controls

A resource is a finite facility consumed by work: CPU time, RAM, storage bandwidth, task slots or file descriptors. A workload is a collection of cooperating processes and threads that perform a job. A data pipeline can include a parent process, several worker processes and temporary children. A single per-process limit does not necessarily constrain the sum of their usage.

| Question | Mechanism | Example |
|---|---|---|
| How much can this process use? | rlimits (lesson 35) | A process cannot normally open a new descriptor numbered at or above its soft `RLIMIT_NOFILE`. |
| How much can this workload use? | cgroups | Several workers share a group CPU or memory budget. |
| What resources can this process see as its own? | namespaces | A process sees a separate mount table or PID number space. |
| What operations is it authorized to perform? | Credentials, DAC/ACL, capabilities, MAC, seccomp and related policy | A service is denied access to an unauthorized file or kernel operation. |

These mechanisms coexist. An application may be subject to all of them simultaneously. A namespace is not a numeric quota; a cgroup is not a replacement for file authorization; a service manager's configuration is not itself proof of a kernel-enforced policy.

### 2.2 Internal operating-system model

```text
User space
  workload launcher / service manager / container runtime
                  |
                  | launches processes in configured context
                  v
  process A       process B       process C
       |               |               |
       +------ system calls, CPU execution, I/O ------+
                                                       v
Linux kernel (shared by ordinary Linux containers)
  process credentials + rlimits + namespace associations
                         |
  cgroup core: membership and hierarchy
                         |
  controllers: CPU scheduling | memory charging | task creation | block I/O
                         |
  access checks, scheduling, accounting and enforcement
                         v
                 underlying hardware / virtual devices
```

This is a conceptual relationship diagram, not a mandatory sequence of kernel calls. CPU scheduling and memory accounting can happen asynchronously, not only on a system call. Different controllers and security checks participate at different points. A file such as `/sys/fs/cgroup/memory.current` is an interface to kernel state; it is not an ordinary persistent text configuration file. Reading it queries state; writing to a writable control interface can change behavior immediately.

### 2.3 Accounting versus enforcement

- **Accounting:** measure resource consumption associated with a group. Example: accumulated CPU time or charged memory bytes.
- **Enforcement:** constrain or influence resource use. Example: temporarily stop scheduling a group after its CPU budget is consumed, or reject new tasks at a task-count limit.
- **Protection:** give a workload preferential treatment under some forms of contention (for example, relative CPU weights or memory protection). This is neither an unconditional reservation nor necessarily a hard ceiling.
- **Visibility:** the portion of state accessible through the caller's current namespace and permissions.

If a counter exists, that does not prove a finite limit exists. If a limit exists, it does not prove the workload has reached it. A missing or unreadable file means the evidence is incomplete; it does not mean the value is zero or unlimited. If a limit is not visible, an ancestor or host policy may still constrain the process.

## 3. Cgroup architecture and hierarchy

### 3.1 What a cgroup is

A cgroup is a kernel-managed grouping of tasks. The cgroup core organizes membership; controllers apply resource-specific rules. A group can have child groups, producing a tree. A workload launcher can arrange processes into appropriate groups and the kernel accounts for or limits the resulting work. In a typical v2 domain configuration, each process belongs to one cgroup in the unified hierarchy; its threads normally share that membership. Threaded subtrees have special semantics and are beyond this lesson. New children normally start in the parent's group at creation; moving a process later does not automatically migrate its existing descendants.

```text
Visible or host hierarchy (illustrative only)
/
└── engineering
    ├── dataset-worker
    │   ├── worker process A
    │   └── worker process B
    └── prediction-worker
        └── service process C
```

These names are conceptual. A systemd machine may organize services into slices, scopes and service groups with other names. A container may see only a subtree. Do not infer that these directories exist, and do not create them.

### 3.2 Hierarchy and ancestor constraints

Consider this synthetic policy (I):

| Group | Memory ceiling | Current charged memory |
|---|---:|---:|
| engineering | 768 MiB | 650 MiB |
| dataset-worker | 512 MiB | 300 MiB |
| prediction-worker | 512 MiB | 350 MiB |

Assume the parent has no other charges in this simplified model. Dataset worker's local arithmetic difference is 512 − 300 = 212 MiB. Parent's difference is 768 − 650 = 118 MiB. Even before accounting for changing usage, reclaim and other conditions, the local difference cannot be treated as a guaranteed 212 MiB of allocation. Both siblings compete under the parent. Child limits can sum to more than the parent limit; configuration need not reserve that much physical RAM. A child's `max` setting does not cancel any ancestor limit. An ancestor can also restrict CPU allocation, cpuset placement, tasks and I/O.

A manager may delegate a subtree to an authorized component. Delegation gives defined control over some resources inside that boundary, not permission to reconfigure ancestors or all kernel interfaces. A read-only cgroup mount is a valid observation in a restricted environment. Do not attempt to make it writable.

### 3.3 Cgroup versions

| Characteristic | v1 | v2 |
|---|---|---|
| Layout | One or more hierarchies with controllers attached; controllers can share a hierarchy | Unified hierarchy for v2 controllers |
| Membership display | e.g. `5:memory:/worker` | `0::/worker` |
| Filesystem type | `cgroup` | `cgroup2` |
| CPU examples | `cpu.cfs_quota_us`, `cpu.cfs_period_us`, `cpu.shares`, `cpuacct.usage` | `cpu.max`, `cpu.weight`, `cpu.stat` |
| Memory examples | `memory.usage_in_bytes`, `memory.limit_in_bytes` | `memory.current`, `memory.max`, `memory.high`, `memory.events` |
| Task-count examples | `pids.current`, `pids.max` where available | `pids.current`, `pids.max` where available |
| Block-I/O examples | `blkio.*` family | `io.stat`, `io.max`, `io.weight` where available |

In v1, process memberships can differ between controller hierarchies. In v2, controllers share the tree. The two versions can coexist (hybrid) when supported and configured, but an individual controller cannot simultaneously be bound to both versions. v1 uses different units and unlimited representations for different files; do not translate v2's `max` blindly. Some current kernels or distributions disable v1 controllers. Check the actual environment rather than assuming a version based on its name or age.

`/proc/cgroups` gives information about supported/registered controllers and hierarchy state, but it is not sufficient on its own to establish the mounted version or active controls at your workload. Use mount and membership evidence together.

### 3.4 How to read a membership record

`/proc/PID/cgroup` contains colon-delimited entries. Example (I):

```text
0::/engineering/dataset-worker
```

The first field identifies a hierarchy (`0` for v2), the second is the controller list (empty for v2) and the third is the path as visible from the reading process's cgroup namespace. A v1 record may contain a list such as `cpu,cpuacct` in the middle field. A path of `/` can mean the root of the visible subtree, not necessarily the physical host's full root. A cgroup namespace changes the representation of membership; it does not change the actual resource budget merely by hiding ancestors.

### 3.5 Controller discovery

In v2, `cgroup.controllers` lists controllers available for enabling for child cgroups; `cgroup.subtree_control` shows those enabled for distribution to immediate children. They are not interchangeable. A nonempty list does not prove that every controller has finite limits at the current group. An empty list can be valid. Interfaces depend on kernel features, enabled controllers, location in the tree, and delegation. Many controls are defined for non-root groups and need not exist at the actual hierarchy root. A container-visible root may nevertheless show resource files because it corresponds to a non-root host group.

Do not write these files. Controller enabling has structural constraints and can affect other workloads. For now you need only understand the model, inspect your own view and report limitations.

## 4. Resource controllers: interpretation and engineering reasoning

The file names below refer to **v2**, unless explicitly marked v1. Values are illustrative, not tuning recommendations. No command in this section writes a controller.

### 4.1 CPU — budget, weight, placement and usage

CPU time is time a processor spends executing work. A group can have multiple runnable threads across processors. A CPU budget limits aggregate execution over an interval; it is not necessarily a dedicated physical core. A CPU weight affects relative distribution among eligible competing groups. A cpuset restricts placement to allowed logical CPUs and memory nodes. These controls serve distinct purposes.

| Interface | Meaning |
|---|---|
| `cpu.max` | Quota and period in microseconds; `max` quota means no finite quota at that level. |
| `cpu.weight` | Relative scheduling weight (normally 1–10000, default 100); not a percent. |
| `cpu.stat` | Accumulated CPU time and, where exposed, throttling counters. `usage_usec` is microseconds. |
| `cpuset.cpus.effective` | Logical CPUs actually available through cpuset placement. |

A quota/period example (I): `50000 100000`.

1. Period = 100,000 microseconds = 100 ms.
2. Quota = 50,000 microseconds = 50 ms of aggregate CPU time per period.
3. Nominal CPU-time equivalent = 50,000 / 100,000 = 0.5 logical CPU.
4. With adequate parallelism and allowed CPU placement, two threads might use 25 ms each and consume the 50 ms budget. The kernel can throttle eligible work until bandwidth becomes available again.

Another example: `200000 100000` means a nominal two-CPU time equivalent, not two exclusively reserved cores. If only one logical CPU is allowed by placement, the workload cannot continuously execute on two CPUs at once. A restrictive parent, contention, burst allowance or scheduler class can change observed results. Ordinary fair-scheduled workloads are the focus here; not all scheduler classes obey the same bandwidth controls.

CPU weight example (I): two sibling groups with weights 100 and 300, continuously demanding the same contended CPU, under ideal fair scheduling without quota or other constraints. Sum = 400. Approximate relative shares: 100/400 = 25%, 300/400 = 75%. If one group is idle, the other may use available capacity. These are conditional proportions, not reserved CPU shares or guaranteed benchmark results.

**Average usage calculation (I):** `usage_usec` increases from 1,000,000 to 1,750,000 over 1.5 seconds. Difference = 750,000 µs = 0.75 CPU-seconds. Average logical-CPU equivalents = 0.75 / 1.5 = 0.5. Relative to one logical CPU this is 50%; relative to four CPUs it is 12.5% if four is the explicitly chosen denominator. Do not divide a cumulative counter by an unrelated interval. An increase in `nr_throttled` suggests throttling occurred in the sampled group over the interval; it does not identify a particular process's latency or prove CPU is the only bottleneck. Counters can reset when a group is recreated.

### 4.2 Memory — charged usage, pressure and maximum

Memory accounting is broader than the sum of application heap sizes. Depending on the kernel and charges, a group can include anonymous memory, file cache and kernel memory. The group may contain several processes and descendants. Do not equate `memory.current` with one process's RSS or GPU VRAM.

| Interface | Interpretation |
|---|---|
| `memory.current` | Current charged memory in bytes for the group and descendants. |
| `memory.max` | Main hard memory ceiling at this level; `max` means no finite local ceiling. |
| `memory.high` | Pressure/throttling boundary; reclaim is applied when crossed; not an absolute ceiling. |
| `memory.low`, `memory.min` | Best-effort and stronger reclaim protection respectively, subject to effective ancestor protection and policy. |
| `memory.stat` | Breakdown of charges and memory-related statistics, with file-specific units. |
| `memory.events` | Counters for events such as high, max, oom, oom_kill; generally hierarchical. |
| `memory.events.local` | Local counters when supported. |
| `memory.swap.current`, `memory.swap.max` | Swap usage and local swap ceiling, if supported. Separate from the main memory setting. |

When a workload needs memory, the kernel charges usage to memory cgroups according to memory-accounting rules. Under pressure, reclaim can recover pages; reclaim can also increase latency. Crossing `memory.high` can cause throttling and reclaim; crossing it does not itself trigger an OOM kill. If `memory.max` is reached and reclaim cannot satisfy a charge, a cgroup OOM condition can result, potentially killing a task; not every allocation follows the same failure path. The hard boundary can be exceeded temporarily under certain conditions. An OOM kill counter is not a promise that the entire workload died, nor does an exit status of 137 alone prove OOM. Swap availability, ancestor limits and global pressure matter.

Worked calculation (I):

```text
memory.max      536870912
memory.current  314572800
```

- 1 MiB = 1,048,576 bytes.
- Ceiling = 536,870,912 / 1,048,576 = 512 MiB.
- Usage = 314,572,800 / 1,048,576 = 300 MiB.
- Local usage/ceiling = 300 / 512 × 100 = 58.59375%.
- Arithmetic gap = 212 MiB = 222,298,112 bytes.

**Interpretation:** the observed charge was about 58.6% of the visible local finite ceiling. This is not a guarantee of available allocation. Accounting changes while you read, ancestor limits may be hidden, and reclaim, swap, kernel policy and workload behavior affect the result. If a limit is `max`, do not convert it to zero, calculate a percentage against it, or call physical RAM unlimited. If current exceeds the visible maximum, preserve the observation rather than forcing a negative percentage or assuming corruption.

Illustrative event comparison (S):

| Counter | Before | After | Difference |
|---|---:|---:|---:|
| high | 20 | 37 | 17 |
| max | 2 | 4 | 2 |
| oom | 0 | 1 | 1 |
| oom_kill | 0 | 1 | 1 |

Assume both samples are from the same group instance. Pressure and at least one recorded OOM-kill event occurred in the reported scope. Identify timestamps, exact group and local-versus-hierarchical counters, application failure evidence and manager logs before attributing a specific failure. No live OOM test is required.

### 4.3 Task count — not just a count of programs

Linux represents schedulable threads as tasks. The pids controller counts tasks in its group scope, including descendants. `pids.current` is current usage and `pids.max` is the configured task limit (or `max`). `pids.events` records limit events; newer interfaces may expose local counters or peaks. Availability and event scope depend on kernel version and mount options.

When creation of a new process or thread would violate the group limit, fork/clone can fail with `EAGAIN`. This is different from the per-real-user `RLIMIT_NPROC` rule in lesson 35 and from the PID namespace, which changes the ID view. Administrative migration or lowering a ceiling can produce `pids.current` greater than `pids.max`; the controller restricts new creation, not necessarily existing task count. It does not terminate extra tasks simply because the number is above the limit.

Worked example (I): `pids.current = 48`, `pids.max = 64`. Difference = 16 task slots in the local arithmetic model. A worker needs one main thread plus three additional threads = 4 tasks. At most 4 such workers fit in that simple model. Real execution may require helper processes, launcher threads, temporary children and ancestor capacity. Plan conservative margins; never start workers to see how many are needed to reach the ceiling.

### 4.4 Block I/O — bytes versus operations

Block I/O controllers manage storage I/O at supported device and kernel layers. `io.stat` exposes per-device statistics such as `rbytes`, `wbytes`, `rios`, `wios`. `io.max` exposes per-device read/write bandwidth and operation-rate limits. `io.weight` expresses relative weighting where supported. Entries use major:minor device identifiers, not paths. The mapping to a physical disk, virtual disk or layered device can be nontrivial; use earlier mount/device inventory lessons when authorized.

Example of an illustrative readout, **not a configuration to apply**:

```text
8:0 rbps=20971520 wbps=max riops=200 wiops=max
```

Read bandwidth ceiling = 20,971,520 bytes/s = 20 MiB/s. Read-operation ceiling = 200 operations/s. If a synthetic sequential workload makes exactly 64 KiB read operations, operation-rate ceiling corresponds to 200 × 65,536 = 13,107,200 bytes/s = 12.5 MiB/s. In this idealized model the operation-rate constraint is tighter than the bandwidth constraint. Real block I/O can merge, split, cache, prefetch and write back requests asynchronously. The application's observed throughput need not equal these calculations. I/O controls are not filesystem space quotas, not network bandwidth controls and not guarantees about end-to-end latency.

If a dataset is cached, many application reads may not cause corresponding device I/O. If an application writes into the page cache, its write calls may finish before device writeback. These distinctions connect to [buffered writes and durability](../SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/18-sync-buffered-writes-and-data-durability.md). An I/O limit does not guarantee durable writes. Do not benchmark disks, drop caches or fill a filesystem to test this lesson.

### 4.5 Recap: scope, dimensions and symptoms

| Mechanism | Unit or scope | Possible symptom |
|---|---|---|
| `RLIMIT_NOFILE` | Descriptor-number boundary per process | EMFILE / too many open files |
| CPU quota | Aggregate CPU time per period | Throttling, increased latency |
| CPU weight | Relative weight among siblings | Reduced share under contention |
| Memory maximum | Charged bytes in group hierarchy | Reclaim, allocation failure or OOM kill |
| pids maximum | Tasks in group hierarchy | New process/thread creation fails |
| I/O maximum | Per-device bytes or operations per second | Delayed device I/O |
| Namespace | View of selected resources | Different visible IDs, mounts or network interfaces |

These are hypotheses, not one-to-one diagnoses. For example, slow training could be caused by CPU throttling, I/O, input processing, memory pressure, application bugs or accelerator stalls. Detailed performance measurement belongs to Module 05.

## 5. Namespaces: how Linux gives processes different views

### 5.1 An analogy, then the mechanism

Think of separate workspaces in the same office building: each sees its own directory of occupants and assigned facilities. Both still depend on the building's structure and services. Similarly, a namespace provides a distinct view or instance of a category of kernel resource; it is not necessarily a separate kernel, VM or hardware device. Linux associates processes with namespaces. A runtime may create or join selected namespaces at launch, subject to kernel rules and permissions. Ordinary processes usually inherit namespace associations from their parents. Some types have special child-creation semantics.

| Namespace type | Resource view | Does not by itself provide |
|---|---|---|
| Mount (`mnt`) | Mount table / filesystem attachment view | Private physical storage or file permissions |
| PID (`pid`) | Process ID number space | A task-count ceiling or protection from all host processes |
| Network (`net`) | Network interfaces, routing, ports and related stack state | Network access policy or throughput guarantee |
| UTS (`uts`) | Hostname and NIS domain name | DNS registration or separate kernel |
| IPC (`ipc`) | System V IPC objects and POSIX message queues | Isolation of every communication channel |
| User (`user`) | User/group ID mappings and scoped privilege context | Unrestricted host-root privilege or complete security |
| Cgroup (`cgroup`) | Cgroup root/path view | A new resource quota |
| Time (`time`) | Offsets for supported monotonic/boottime clocks | Independent wall-clock UTC or a separate NTP service by itself |

Availability depends on kernel configuration and version. Extra entries such as `pid_for_children` and `time_for_children` represent namespaces used by subsequently created children, not ninth and tenth independent namespace categories. Some environments do not expose all links.

### 5.2 PID namespaces and process identity

Illustrative diagram:

```text
Outer PID namespace                Inner PID namespace
PID 4100 (container init)  <---->  PID 1
PID 4120 (worker)          <---->  PID 20
PID 9900 (other workload)         not visible in this inner PID view
```

The pairs refer to the same respective tasks as viewed from different namespaces. Numeric PID equality across different namespaces does not prove it is the same task. An ancestor PID namespace can generally address processes in descendant PID namespaces, subject to permissions; the reverse is not generally possible for ancestor-only processes. PID 1 has special signal and orphan-reaping responsibilities. Seeing PID 1 inside a container is not proof that the host uses that same process as its init. Procfs must be mounted with the appropriate PID namespace view; a mismatched mount can expose an unexpected process list. Do not inspect unrelated processes to demonstrate this.

### 5.3 Mount, user and network examples

Two workers may each see a directory `/data`; their mount tables may attach different backing volumes at that path. Conversely, two different mount namespaces may share the same underlying file via a shared volume or bind mount. Different namespace identifiers do not prove the bytes are isolated or that mount propagation cannot occur. File access still depends on credentials, filesystem rules and other policy.

A user namespace can map an inner numeric UID to another UID outside it. UID 0 inside a user namespace does not automatically carry full privileges in the initial user namespace. Conversely, not every container uses a separate user namespace; a root process in such a container may have substantial host-relevant privileges depending on configuration. Never use root to assume a container is safely isolated. Use the ordinary non-root role for this lesson.

A network namespace may have its own interface and routing view. Two independent network namespaces may use the same local port number; runtime networking, routing and firewalls determine reachability. A namespace does not make all traffic private or secure. Do not inspect addresses of unrelated workloads or attempt connectivity experiments. Full remote/network configuration is owned by the later networking module.

### 5.4 Reading namespace links

`/proc/PID/ns/` provides special links representing namespace associations. A read-only listing can show, for example (I):

```text
mnt -> mnt:[4026539001]
pid -> pid:[4026539002]
net -> net:[4026539003]
```

The bracketed values identify namespace objects in the running kernel's context. They are not resource limits, PIDs, IP addresses or user IDs. For authorized simultaneous processes in the same kernel, matching namespace device/inode identity for the same namespace type indicates shared membership. Comparing printed link targets is a convenient observation within that context, not a persistent global identifier across systems or reboots. Access may fail because of procfs access rules or security policy; absence of access does not prove the namespace is absent. Do not publish raw identifiers or compare unrelated processes.

## 6. Containers and layered isolation

### 6.1 Container versus VM

```text
Virtual machine approach                  Linux container approach
Hardware / hypervisor                     Hardware or VM
  ├─ guest kernel A                         └─ shared Linux kernel
  │   └─ workload A                             ├─ workload A context
  └─ guest kernel B                             └─ workload B context
      └─ workload B
```

A VM runs its own guest kernel on virtualized hardware; ordinary Linux containers use a common kernel within their Linux execution environment. A container may itself run inside a VM, as with some desktop/container platforms. Neither drawing implies absolute security. A container image provides a packaged filesystem and software; a runtime sets up a process execution context. The image alone does not specify the actual resource policy or prove isolation. Cgroups control group resources; namespaces separate views. The runtime and OS also apply other policy.

### 6.2 Security is layered

| Layer | Purpose |
|---|---|
| User/group identity and DAC/ACL | File access and identity-based permissions |
| Capabilities | Divide privileged operations into specific kernel privileges |
| Seccomp | Restrict permitted system calls under policy |
| MAC (SELinux/AppArmor) | Additional system-enforced access rules |
| Mount policy and filesystem permissions | Restrict access to writable or sensitive data |
| Cgroups | Account for or bound supported workload resources |
| Namespaces | Separate selected resource views |
| Runtime, patching and trusted images | Maintain and enforce the intended deployment boundary |

Cgroups help reduce resource contention but do not guarantee confidentiality, integrity or availability. Namespaces are important isolation primitives, not a complete security architecture. Shared kernels, permitted system calls, exposed devices, shared volumes, privileged processes and runtime interfaces can change the security boundary. Never assume container root is harmless. Never run a privileged container, grant capabilities, mount a host socket, mount host directories or expose devices for these exercises. Do not change MAC, seccomp or namespace settings to make a read succeed. Detailed security and secrets topics follow in SC09.

### 6.3 Host capacity versus container entitlement

A host might have 32 GiB RAM and 16 logical CPUs, while a group has a visible 512 MiB memory ceiling and a half-CPU quota. Applications and utilities can report physical or namespace-visible capacity differently. `/proc/meminfo`, `free`, CPU enumeration and language runtime detection may reflect broader system information or runtime-adjusted values. Do not treat these alone as the effective allocation. Use membership, controller settings, ancestor policy where authorized, placement and measured consumption together.

The same distinction matters for AI: a CPU memory cgroup is not automatically a GPU memory limit. Device access and vendor/runtime controls are separate; exposing an accelerator is not an exclusive VRAM reservation. Do not install drivers, attach a GPU or invoke workloads for this lesson. Dedicated GPU monitoring, resource management and orchestration belong to later modules and disciplines.

### 6.4 Service manager context (awareness)

A service manager such as systemd can organize services into groups. In a supported v2 environment, directives such as `CPUQuota=`, `CPUWeight=`, `MemoryHigh=`, `MemoryMax=` and `TasksMax=` can express resource policies. These are manager-level configuration concepts; effective controls depend on hierarchy, kernel and manager version. `LimitNOFILE=` is instead a process resource limit applied at launch. Configuration is not an observation of actual enforcement.

Paper-only mapping: a proposed `CPUQuota=50%` corresponds to a half-CPU time budget; `MemoryMax=512M` in systemd size notation corresponds to 512 MiB; `TasksMax=64` bounds tasks. A service owner must validate the exact installed manager documentation and ancestor policy, review workload needs, measure functional health and plan rollback before applying anything. This lesson does not create a unit, call a manager mutation command or configure a runtime. Delegation and controller activation may affect siblings; never improvise a host change to expose a missing controller.

## 7. Guided practical work — observation only

### 7.1 Admission, safety and tools

Use a normal non-root account in an authorized Linux-native environment, preferably a disposable VM, or a restricted lab container. Follow the admission requirements in `00-Stage-1-Overview/` and the module roadmap. Do not use production systems, customer environments, real data or a host-mounted work area. If the environment cannot be safely identified, stop at the simulations. No privileged access, network access, package installation, controller writes, mount operations, namespace creation or process migration is needed.

| Class | Activities | Guard and recovery |
|---|---|---|
| R — observation | Inspect own process, cgroup mount and selected small known interface files | Non-root, authorized scope, stop on unexpected output/access restriction; no writes to kernel interfaces. |
| F — fixture only | Save a short script in a new private Linux-home directory if you choose to run it | Verify physical location, own files, no host share; remove only the known script and empty directory. |
| V/H — excluded | Manager policy change, cgroup creation/delegation, mount or namespace modifications | Do not perform in this lesson; requires separate authorized design and recovery plan. |

Required tools: Bash, `id`, `cat`, `ls`, `readlink`, `head`, util-linux `findmnt` and procfs. `uname` and `findmnt --version` help record versions. Check availability using `command -v` and the local manuals (`man 7 cgroups`, `man 7 namespaces`, `man 8 findmnt`). The utilities and output columns can vary. If tools or interfaces are unavailable, do not install them on the host merely for this lesson. Record P and use the supplied examples. Do not use `sudo`, launch privileged containers, mount cgroup filesystems, or write any `/proc` or `/sys` attribute. Do not run stress tests, create many tasks, allocate large buffers, start a GPU workload or deliberately cause OOM or throttling.

Before the lab, record environment type, authorization, tool versions, expected readings and the planned stop condition. Keep raw identifiers local; report only generalized paths and comparisons. No global process inventories, environment dumps or broad recursive scans. Keep command output small. The script reads only a fixed set of small interfaces and bounds each displayed file to 512 bytes. It does not enumerate process membership lists or read arbitrary user-supplied paths. An empty or partial sample is not conclusive evidence. The inspection itself may consume a tiny amount of CPU and memory, so snapshots need not be identical.

### 7.2 First observation: mount inventory and membership

In your admitted non-root Bash session, record the following commands and their statuses separately. Stop if identity is root, the lab is not authorized or an unexpected failure occurs.

```bash
id -u
uname -r
findmnt --version
findmnt -t cgroup,cgroup2 -o TARGET,FSROOT,FSTYPE,OPTIONS
```

`-t` filters filesystem types; `-o` selects explicit columns. TARGET is the mount point in this mount namespace. FSROOT is the mounted root within the filesystem as reported by this view; it need not be the physical host's root. FSTYPE distinguishes cgroup from cgroup2. OPTIONS describe the reported mount options. An `ro` mount does not justify attempting remount. `findmnt` returns zero on success and nonzero on failure/no matching filesystem according to its local implementation; a failed command is not evidence that no controller exists. If FSROOT is unsupported, inspect help or local manual; use `findmnt -t cgroup,cgroup2` as a human-readable fallback and do not attempt automatic path mapping.

Next, inspect the current process context:

```bash
cat /proc/self/cgroup
ls -l /proc/self/ns
```

`/proc/self` resolves to the accessing process, here the `cat` or `ls` command, not literally your interactive Bash process. Normally these children inherit the shell's context. To inspect the shell precisely, save its PID outside command substitution and use that path:

```bash
shell_pid=$BASHPID
cat "/proc/$shell_pid/cgroup"
ls -l "/proc/$shell_pid/ns"
```

Compare outputs locally; process identity can change with command execution. Do not report exact PID, namespace inode numbers, group names, host names, device identifiers or service paths outside the lab. A redacted summary like “v2 membership visible, path at visible root” is sufficient.

Representative output (I):

```text
TARGET          FSROOT FSTYPE  OPTIONS
/sys/fs/cgroup  /      cgroup2 ro,nosuid,nodev,noexec

0::/
```

This supports a visible v2 mount and a v2 membership at the visible root. It does not establish the host's complete layout, prove there are no v1 hierarchies elsewhere, reveal invisible ancestor policies or show that the cgroup is writable. If both v1 and v2 entries appear, report mixed visible evidence. If procfs or mount data are missing/inconsistent, report unknown and do not guess a control path.

### 7.3 Second observation: safe mapping and bounded controller reads

Do not blindly append the membership path to `/sys/fs/cgroup`. Mount roots, bind mounts, different mount points and cgroup namespaces can change the relationship between the displayed membership and the accessible filesystem. For example, if a mounted subtree has FSROOT `/engineering` and the membership in the same coordinate system is `/engineering/worker`, its relative path within that mount is `worker`, not `engineering/worker`. But a namespace can change both reported roots and paths, so this is only a conceptual example, not a general resolver. A hidden ancestor or multiple mounts may make a reliable mapping impossible from the learner's context.

For this exercise the optional scripted reads are restricted to a simple visible layout: one visible v2 mount at `/sys/fs/cgroup`, its reported FSROOT `/`, and a sole `0::/` membership. This establishes a plausible visible-root candidate, not a verified mapping to the complete host tree. The authorized lab owner must confirm this is the intended local view. If your group is deeper, hybrid, differently mounted or uncertain, stop after inventory; use the synthetic worksheet or have the lab owner identify the correct authorized location. Do not recursively search cgroups for your process or read another workload's group.

**Script preparation (F):** In an admitted non-root Bash shell, use a private Linux-native home, not a host share. Visually verify the physical path and that it is authorized before creating a fresh directory. If any operation fails, stop. The temporary path is a filesystem convention, not a security sandbox.

```bash
id -u
cd -- "$HOME" || exit 1
pwd -P
# Confirm this is the approved Linux-native home before continuing.
umask 077
LAB=$(mktemp -d -- "$HOME/cgroup-observe.XXXXXXXX") || exit 1
cd -- "$LAB" || exit 1
```

Save the next block as `inspect-cgroup.sh` inside that new directory using your familiar editor. Do not make it executable or install it globally; invoke with Bash. The script has no arguments; it deliberately fails closed on layouts it cannot interpret. It does not infer limits from absence, does not use `eval`, does not follow a membership path and does not create processes other than a bounded number of ordinary short-lived utility calls.

```bash
#!/usr/bin/env bash
# Read-only visible-root observation; no controller writes.
# Run only in an admitted, non-root, authorized lab.
uid=$(id -u) || exit 1
case "$uid" in
  ''|*[!0-9]*|0) printf 'STOP: non-root identity required\n' >&2; exit 1 ;;
esac
if (( $# != 0 )); then
  printf 'STOP: this script takes no arguments\n' >&2
  exit 1
fi
for tool in findmnt cat head; do
  command -v "$tool" >/dev/null 2>&1 || {
    printf 'STOP: missing required tool: %s\n' "$tool" >&2
    exit 1
  }
done
pid=$BASHPID
membership=$(cat "/proc/$pid/cgroup") || {
  printf 'PENDING: membership unreadable\n' >&2; exit 2
}
mount_types=$(findmnt -rn -t cgroup,cgroup2 -o FSTYPE) || {
  printf 'PENDING: mount inventory unavailable\n' >&2; exit 2
}
mount_pair=$(findmnt -rn --mountpoint /sys/fs/cgroup -o FSTYPE,FSROOT) || {
  printf 'PENDING: expected mount unavailable\n' >&2; exit 2
}
if [[ $membership != '0::/' || $mount_types != cgroup2 ||
      $mount_pair != 'cgroup2 /' ]]; then
  printf 'PENDING: outside the simple visible-root layout\n' >&2
  exit 2
fi
printf 'Scope: visible v2 root candidate only; not full host\n'
base=/sys/fs/cgroup
partial=0
for name in cgroup.controllers cgroup.subtree_control \
            cpu.max cpu.weight cpu.stat cpuset.cpus.effective \
            memory.current memory.max memory.high memory.events \
            pids.current pids.max pids.events io.max io.stat; do
  printf '\n[%s]\n' "$name"
  if [[ ! -r "$base/$name" ]]; then
    printf 'UNAVAILABLE (not zero or unlimited)\n'
    partial=1
  elif ! head -c 512 -- "$base/$name"; then
    printf '\nREAD FAILED\n' >&2
    partial=1
  fi
  printf '\n'
done
if (( partial )); then
  printf 'PARTIAL: at least one interface unavailable or unreadable\n'
  exit 3
fi
printf 'READS COMPLETED: displayed prefixes only; interpret locally\n'
```

Syntax check and execute separately:

```bash
bash -n ./inspect-cgroup.sh
# Continue only if syntax check succeeded and scope has been confirmed.
bash ./inspect-cgroup.sh
result=$?
printf 'inspection exit status: %s\n' "$result"
```

Script status 0 means all selected reads returned success, not that all values are complete, stable, accurate for the host or proof of enforcement. Status 1 means a precondition failed. Status 2 means the supported layout could not be established. Status 3 means a partial snapshot. An unavailable interface is expected in many valid environments; it is not a reason to elevate privileges. A 512-byte prefix can end mid-line. Treat clipped output as partial; use the first complete known lines or explicitly note uncertainty. Empty output can be valid (for example an empty `cgroup.subtree_control` or `io.max`); an empty sample is not proof of a zero limit. Do not interpret a partial scalar or incomplete line as a complete value.

The code uses explicit `findmnt` output columns, exact string comparisons, quoted fixed paths and immediate status handling. It checks the script process's membership rather than assuming the interactive process ID is identical. It captures mount inventory as a string; multiple mount rows cause rejection rather than choosing one arbitrarily. It reads only interfaces from its fixed list. It cannot prove kernel state stayed constant during the reads; note that limitation. `head -c` is a bounded output read, not a cgroup control or a benchmark. On an unexpected read error, do not retry repeatedly or change permissions. Stop and record the result.

### 7.4 Interpret a sample and independently verify

Example output fragments (I), not promises of actual values:

```text
[cgroup.controllers]
cpu io memory pids
[cgroup.subtree_control]

[cpu.max]
50000 100000
[memory.max]
536870912
[memory.current]
314572800
[pids.max]
64
[pids.current]
48
```

Predict the CPU equivalent, memory ratio and local task arithmetic before checking section 4. Identify one counter that measures use, one setting that expresses a ceiling, and one list that describes controller availability. Explain why the empty subtree list does not prove the current group is unrestricted. Record the exact status and scope of the observed run, and label the sample I if you did not actually obtain it.

Where the same simple layout and read authorization remain valid, independently read two stable policy files using a different utility:

```bash
cat /sys/fs/cgroup/cpu.max
cat /sys/fs/cgroup/memory.max
```

Only issue these if each known file is readable and you have confirmed the intended view. Compare complete lines to the earlier samples; if policy changed or the output is missing, record the discrepancy and do not alter it. These particular scalar files are small kernel interfaces. A matching read supports interpretation of the visible configured values, not a demonstration of actual throttling or memory enforcement. For dynamic counters, use timestamps and accept differences instead of demanding equality. A zero event counter is not proof an application has always been healthy.

### 7.5 Third observation: namespace inheritance (no namespace creation)

In the same authorized shell, compare a single namespace type between the shell and an ordinary short-lived child. Use your known trusted installed Bash path and environment; the example assumes `/bin/bash` exists. The `env -u` options remove Bash startup environment hooks from the child; `--noprofile --norc` avoids usual profile/rc files. Do not use untrusted shell startup code. Check both command statuses; stop on failure.

```bash
parent_pid=$BASHPID
parent_view=$(readlink "/proc/$parent_pid/ns/mnt") || exit 1
child_view=$(env -u BASH_ENV -u ENV /bin/bash --noprofile --norc -c '
  child_pid=$BASHPID
  readlink "/proc/$child_pid/ns/mnt"
') || exit 1
if [[ -n $parent_view && $parent_view == "$child_view" ]]; then
  printf 'Mount namespace identity matches in this observation\n'
else
  printf 'Different or incomplete namespace evidence; investigate scope\n'
fi
```

Use this block in a dedicated lab shell (the `exit` guards end that shell on failure). No namespace is created or joined by these commands. The child is just a normal Bash launch. The matching link targets indicate matching mount namespace identity in this running kernel context. They do not prove all namespace types match, prove the current root filesystem bytes are safe, or reveal a host namespace. A different result may reflect a launcher policy, unexpected scope or access limitation. Do not attempt to enter another namespace to investigate. The comparison is local and intentionally does not print raw IDs.

As an optional observational variation, compare your shell and child for `pid` or `uts` with the same safe pattern, replacing both `/ns/mnt` paths with the chosen type and updating the printed label accordingly. Do not change namespace membership, hostname or network state. If access is denied, record P. No new containers or root accounts are needed.

### 7.6 Cleanup and recovery

The inspection does not persistently change cgroups, namespaces, resource limits or service policy. No kernel rollback command is needed. The only optional changes are the private script and shell-local variables. Close the dedicated shell to discard variables and its temporary execution context. Before cleanup, preserve a redacted evidence summary outside the fixture if desired. If you created the exact fixture above, inspect the physical directory and confirm it contains only your new script. From that directory:

```bash
pwd -P
ls -la
# Verify the exact approved fixture and its single owned script first.
rm -- ./inspect-cgroup.sh
cd -- "$HOME" || exit 1
# Only after verifying LAB still names the original private fixture:
rmdir -- "$LAB"
```

`rm` changes the fixture and `rmdir` removes an empty directory only. Do not run if path or ownership is uncertain. If an unexpected file exists, `rmdir` will fail; stop rather than using recursive deletion. Do not remove anything from `/proc`, `/sys`, system config or host mounts. Do not stop unrelated tasks. An unexpected policy change or security warning requires escalation to the environment owner, not a guessed repair. No live policy-change recovery is demonstrated by this lesson.

## 8. Compatibility and alternative learning environments

| Environment | Expected opportunity | Limits and fallback |
|---|---|---|
| Authorized native Linux | Inspect current non-root process and mount view | No host mutations; actual hierarchy may be nested, v1, v2 or hybrid. Use manual inventory and simulated mapping. |
| Disposable Linux VM | Inspect a real guest kernel, potentially systemd-managed hierarchy | Guest is not host; no test of actual resource enforcement required. Do not reconfigure guest or hypervisor. |
| Restricted container | Inspect exposed membership, namespaces, selected counters | Read-only mount, missing controllers or hidden ancestor common possibilities; no privileged runtime/socket access. |
| WSL 2 / desktop Linux VM | Inspect Linux environment where exposed | Kernel and manager availability vary; Windows host totals and Linux guest budgets differ. Do not change WSL or Windows settings. |
| Non-Linux, no procfs or missing tools | Paper/diagram and sample interpretation | No live cgroup/namespace observation demonstrated; mark P. |

A kernel-version string alone cannot determine which controllers are built, mounted, delegated or active. Some systems omit a namespace type or deny readlink access. Local installed manual pages and distribution documentation are useful functional references. `findmnt` columns and `head` options assume compatible implementations (util-linux and GNU-style utilities); do not apply syntax blindly on BusyBox or other implementations. `lsns` may offer additional inventory, but is not needed and can reveal other workloads; do not use broad inventory in a shared environment. Likewise, runtime statistics may have different denominators, cache treatment and units. Do not install a runtime to reproduce this lesson.

## 9. Troubleshooting — evidence before changes

Use this sequence whenever a workload appears constrained:

```text
Identify authorized workload, scope and time interval
  -> distinguish process rlimit, cgroup policy, visible capacity and namespace view
  -> record configured values and independent consumption / event observations
  -> check parent limits and manager policy with owner (if authorized)
  -> correlate application symptom and relevant logs
  -> propose minimum change or workload adjustment for later approved testing
  -> verify functional outcome, not just a setting; document uncertainty
```

| Symptom | Evidence to seek | Common incorrect conclusion |
|---|---|---|
| `findmnt` shows no matching mounts | Status, procfs availability, namespace and tool support | Linux has no cgroups. |
| `0::/` but memory limit is finite | Visible mount/root, owner context | A container is root of the host and must be unrestricted. |
| `memory.current` changes between reads | Timestamp, workload, scope | The kernel counter is broken. |
| `memory.max` reads `max` | Parent and manager policy, actual capacity | Unlimited physical memory is available. |
| Worker exited 137 | Runtime/manager termination reason, OOM counters in same interval, owner-authorized logs | Every SIGKILL-like exit is an OOM kill. |
| CPU slow despite many visible CPUs | CPU quota, placement, throttling changes, workload profile | CPU count is a guaranteed allocation. |
| `fork` or thread creation fails | `pids.current/max/events`, process UID limit and memory | Only PID number space is exhausted. |
| Controller list present but file missing | Tree location, delegation, version, permissions | Need to enable all controllers. |
| `Permission denied` on namespace link | Access policy and caller scope | Disable security or use root. |
| Disk slow despite free capacity | I/O controller, cache, actual device path and queue evidence | Free space implies unlimited bandwidth. |

### 9.1 Simulated incident: data preparation is starved

Given two observations (S) of the same group, 2 s apart: `cpu.max = 50000 100000`, `usage_usec` changes from 9,000,000 to 9,980,000, `nr_throttled` from 100 to 116. CPU placement allows four logical CPUs. The service's median duration increased. Compute average CPU equivalents = 980,000 µs / 2,000,000 µs = 0.49. The throttling count increased by 16. A half-CPU local budget and recent throttle activity make CPU bandwidth a plausible contributor. They do not prove all latency is due to the quota. Check whether workload concurrency changed, whether I/O is limiting, and whether the parent group is constrained. Propose measuring functional latency after an owner-approved reduction in worker concurrency or a separately authorized capacity review. No live changes in this lesson.

### 9.2 Simulated incident: inference service stops

A service had local `memory.max = 512 MiB`, observed `memory.current = 480 MiB` before failure and later 220 MiB. `oom_kill` increased from 2 to 3 in the same hierarchical group over the relevant interval. The application disappeared and the manager reported a killed process. The later lower usage may follow process termination and reclamation; it does not disprove earlier pressure. Determine whether the killed task belongs to the service or a descendant/sibling in the observed scope, and whether the event is from this interval. Confirm authorized logs and manager termination reason. Reduce batch size or concurrency in a proposed plan, check host/ancestor capacity and policy, and verify application correctness before accepting a later approved configuration change. Do not cause an OOM kill or increase a limit simply to see whether it works.

### 9.3 Simulated incident: shared files and identity

Two containers show different PID namespace identities but both can read the same dataset path. This is not a contradiction. The mount namespaces may attach the same backing data, or the containers may share a mount namespace; file permissions and additional policy decide access. Determine intended sharing and identity mapping with the owner. Do not assume different PID namespaces prevent access to shared storage. No real permissions, mount or security-policy changes are required to solve the reasoning task.

## 10. Engineering applications and trade-offs

| Discipline | Why this foundation matters |
|---|---|
| Software/backend engineering | Worker pools may hit task, memory or descriptor boundaries before hardware is exhausted. |
| Data engineering | Parallel ingestion and transformation must share CPU, memory and I/O capacity without overwhelming other workloads. |
| DevOps/SRE/platform | Unit and workload policy must match kernel constraints; policy changes require validation and rollback. |
| ML/MLOps | Training data loaders and inference workers use CPU/RAM independently of accelerator memory; concurrency changes can alter both. |
| Generative AI / agentic systems | Batch requests, tool workers and background tasks can contend for resources; group limits complement application timeouts and queues. |
| Cloud / AI infrastructure | VM sizing, workload entitlements, container visibility and actual utilization are distinct cost and reliability concerns. |

A tight CPU quota can improve fairness and cost control but increase tail latency. A high memory ceiling may reduce local OOM risk but starve other tenants if the parent is overcommitted. Memory protection can favor critical workloads while increasing pressure elsewhere. Smaller task limits reduce runaway concurrency risk but may block legitimate workers. I/O limits can reduce noisy-neighbor effects but slow checkpoints and backups. More namespace separation reduces accidental visibility but can complicate diagnostics; sharing storage or runtime interfaces can erode the boundary. The right trade-off depends on measured workload behavior and approved service requirements, not an arbitrary default or copying values from this lesson. Advanced runtime engineering, orchestration and cluster scheduling are intentionally deferred.

## 11. Independent exercises — attempt before asking for solutions

These are independent tasks, not instructions to mutate kernel settings. Use paper data or the read-only guided method. Keep a short explanation of why your answer is correct and identify the evidence you would need to validate it. Do not treat the earlier worked examples as your own evidence.

### Foundation

1. Draw a diagram with two processes in one cgroup, two groups under a parent, and separate mount namespaces. Label accounting, enforcement and visibility.
2. Explain why a process's 64-descriptor soft limit does not imply a group-wide descriptor limit, and why a group pids limit does not change PID number visibility.
3. Interpret `4:cpu,cpuacct:/worker` and `0::/worker` separately. What additional evidence would show v1, v2 or a hybrid visible configuration?
4. Explain why `cgroup.controllers` being nonempty is not evidence of a finite CPU or memory budget.
5. Match all eight namespace types to a resource view. For each, give an example of a protection it does not supply by itself.

### Intermediate calculations

6. A group has `cpu.max = 150000 100000`; cpuset allows one logical CPU. Calculate the quota equivalent and reason about actual parallelism.
7. Two fully contending sibling groups have weights 200 and 600. Calculate their ideal relative shares and explain why these are conditional.
8. `memory.current` is 402,653,184 bytes and `memory.max` is 805,306,368 bytes. Convert to MiB and calculate local ratio and gap. An ancestor has only 100 MiB arithmetic headroom; explain the implication.
9. `pids.current = 57`, `pids.max = 80`; each new worker needs five tasks. Compute an ideal upper bound and propose a margin without launching workers.
10. A hypothetical device read cap is 16 MiB/s and 100 operations/s with 128 KiB each. Identify the tighter ideal constraint. Explain why application throughput can differ.
11. `usage_usec` increases by 2,400,000 over 3 seconds. Calculate average CPU equivalents and state the denominator for any percentage you report.

### Advanced within foundational scope

12. Given only `0::/` and a read-only cgroup2 mount, explain what is known, what is unknown and which two additional observations you would request from the authorized owner.
13. A visible local memory maximum is `max` but an application is killed during peak activity. Develop three competing explanations and the evidence needed to distinguish them.
14. Given rising `pids.events` and a thread-creation failure, explain how to distinguish group policy from `RLIMIT_NPROC` and other errors without spawning tasks.
15. A process sees a different hostname but shares a network namespace with another process. Explain why UTS isolation does not prove network isolation.
16. Run the authorized read-only inventory in a compatible environment. State whether the optional script is admissible and why; if not, label the simulated controller worksheet S. Report at least two independently cross-checked policy observations if available and one dynamic value with a timestamp. Do not fabricate missing data.
17. Perform the ordinary child namespace comparison. Explain the scope of the result and two things it cannot prove. Use a different namespace type as an optional variation if authorized.
18. Write a one-page incident note for a data worker with CPU throttling, increasing memory pressure and slow I/O. Define a baseline, hypotheses, measurements, safe non-configuration recommendations, owner approvals, rollback plan for any future authorized change, and functional verification. Do not perform changes.

Hints: separate local from ancestor policy, distinguish counters from limits, convert to common units before comparing, and never equate an unavailable value with zero. No full independent solutions are provided; obtain review only after attempting the tasks.

## 12. Evidence, acceptance and mastery

Use the following proposed lesson-level gate; the module's final mastery assessment is separate. It is not a source-defined numerical pass threshold. Record evidence truthfully even when the environment is limited.

| Required evidence | Acceptance condition |
|---|---|
| Mechanism diagram | Correctly distinguishes rlimit, cgroup hierarchy, namespace view and access policy. |
| Version classification | Uses mount and membership evidence, distinguishes visible scope from host; reports unknown if insufficient. |
| Controller interpretation | Correctly explains at least CPU, memory, pids and I/O fields and limitations. |
| Calculations | Units and arithmetic correct; distinguishes local differences from guarantees. |
| Read-only observation | Records actual authorized scope, versions, command/status and observations; no writes to kernel state. If unavailable, mark P. |
| Independent cross-check | Verifies two accessible policy values through another read where permitted, reports discrepancies/absence. |
| Namespace observation | Compares authorized shell/child only and explains same-kernel, same-type comparison; pending if unavailable. |
| Incident reasoning | Gives competing hypotheses and independent evidence, does not infer a single cause from one counter. |
| Safety and cleanup | No elevated commands, stress, mounts, policy changes or disclosure; optional fixture removed safely. |
| Independence | Solves exercises and explains mechanism without copying the guided example. |

Evidence template (copy locally; redact before sharing):

```text
Lesson: 36 / scheduled 38
Environment, kernel and tool versions:
Authorization and scope (redacted):
Safety class and stop condition:
Prediction:
Command and exit status:
Observed result (E) or sample (I/S) or unavailable (P):
Independent comparison and time interval:
Interpretation and alternate explanations:
Unobservable ancestors / missing interfaces:
Cleanup status:
Remaining gap and revision plan:
```

If a live observation is blocked, complete theory and simulation, record the exact blocker and repeat in an appropriate authorized environment later. Do not buy hardware/cloud or weaken isolation to obtain a result. No live resource-enforcement demonstration is assigned here; do not claim it from reading a configured setting or a successful exit. The lesson is complete for the learner only after the applicable mastery checks and evidence are accepted. Reading this file and completing guided commands alone are not sufficient.

## 13. Consolidation and next learning step

Recall the four distinctions: per-process rlimit versus group policy; accounting versus enforcement; namespace view versus security; configured local limit versus effective resource entitlement. Explain how the kernel exposes live state through procfs and cgroupfs, why `0::/` is namespace-relative, and how a hierarchy can constrain a child with a seemingly permissive local policy. Be able to calculate CPU equivalents, bytes/MiB, task margins and ideal I/O rates, and explain why actual measurements may differ.

The next scheduled file is [kernel parameters and sysctl awareness](48-kernel-parameters-and-sysctl-awareness.md). It builds on read-only kernel interfaces and adds runtime/persistent parameter awareness without arbitrary tuning. Later [local secrets](../SC09-System-Security-Secrets-and-Mandatory-Access-Control/37-ssh-key-file-permissions-and-local-secrets-hygiene.md) and [mandatory access control](../SC09-System-Security-Secrets-and-Mandatory-Access-Control/42-selinux-apparmor-and-mandatory-access-control-awareness.md) address other security layers. [Module-level mastery](../mastery-assessment.md) integrates the evidence when that supporting file is available. Advanced container management, detailed process/CPU/memory/I/O performance diagnosis, GPU allocation and cluster orchestration remain with their respective later modules. These relative links refer to the declared curriculum inventory, not a promise that every linked file has already been generated.
