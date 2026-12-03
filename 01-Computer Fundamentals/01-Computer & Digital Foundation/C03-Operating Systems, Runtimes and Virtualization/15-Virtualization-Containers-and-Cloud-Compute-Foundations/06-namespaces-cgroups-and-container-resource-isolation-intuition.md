# Lesson 06 — Namespaces, cgroups and Container Resource Isolation Intuition

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C03-Operating Systems, Runtimes and Virtualization/`  
**Module:** `15-Virtualization-Containers-and-Cloud-Compute-Foundations/`  
**File:** `06-namespaces-cgroups-and-container-resource-isolation-intuition.md`

## 1. Introduction

In Lesson 05, you learned that ordinary Linux application containers are process environments that share the Linux kernel of their execution host. A container does not normally boot a separate kernel for each application. Yet two containers can each appear to have their own processes, hostname, network interfaces and filesystem layout.

How can that happen if they share a kernel? And what prevents one application from consuming all available processor time or memory?

This lesson develops two complementary Linux mechanisms:

- **Namespaces:** determine the context in which selected operating system resources are named and seen.
- **Control groups (cgroups):** organize tasks for resource accounting and control.

These mechanisms operate alongside access controls. None alone is a complete sandbox for arbitrary untrusted programs. A resource limit is not permission to access information; an isolated view does not reserve physical resources.

Consider a workstation running a small inference API and a background data-processing job. The applications may have different process views and use different libraries, yet both request CPU time, RAM and storage from one kernel. If the data job consumes excessive resources, API requests may become slow. To reason about the problem, you must identify the actual resource boundary, distinguish configured limits from usage, and collect evidence before diagnosing the cause.

The objective is foundational architectural reasoning, not configuring containers, creating namespaces, administering cgroups or tuning a production system.

## 2. Prerequisites and learning objectives

### 2.1 Prerequisite diagnostic

| Earlier topic | Knowledge to recall | Check yourself |
|---|---|---|
| Module 08 — Operating Systems and Process Management | Processes, threads, scheduler, kernel and system calls | Can two applications execute on one kernel? Who schedules their threads? |
| Module 09 — Operating System Memory Management | Address spaces, RAM, paging and memory pressure | Does a process's virtual address space equal the RAM it currently consumes? |
| Module 13 — Computer Networks and Internet Fundamentals | Interfaces, IP addresses, ports and routing | Why is a port not a physical network adapter? |
| Module 14 — Computer Security, Privacy and Reliability | Authentication, authorization and least privilege | Why does knowing a filename not authorize reading it? |
| Lesson 05 — Containers versus virtual machines | Native process, shared kernel and guest kernel | Which kernel services an ordinary Linux container's system calls? |
| Lesson 03 — Virtual resources | Allocation, capacity, utilization and contention | Does assigning a vCPU guarantee exclusive ownership of a core? |

Expected recall: the OS schedules runnable tasks; virtual addresses do not directly state physical consumption; different network contexts can use identical port numbers; access depends on permissions; ordinary Linux containers use their execution host's kernel; resource allocation is not proof of dedicated hardware.

If any of these explanations is unclear, revisit the corresponding lesson before proceeding. You do not need a running container, cloud account or administrator permissions.

### 2.2 Learning outcomes

By the end of this lesson, you should be able to:

1. Explain namespaces and cgroups using your own words and a shared-kernel diagram.
2. Recognize PID, mount, network, IPC, UTS, user and cgroup namespaces, and identify the resource each concerns.
3. Explain why two different processes may both have PID 1 in different namespaces.
4. Explain the cgroup hierarchy and why an ancestor constraint can affect a child group.
5. Interpret a supplied cgroup v2 CPU quota, CPU weight, memory boundary, I/O limit and task limit.
6. Convert bytes into MiB and calculate CPU-equivalent time from quota and period.
7. Distinguish a memory limit from memory protection and from a measurement of current use.
8. Explain why separate views do not prevent contention and why limits do not provide complete security.
9. Interpret synthetic diagnostic evidence without confusing a symptom with its cause.
10. Select appropriate conceptual resource and security controls for a small engineering workload.

### 2.3 Learning method and safety boundary

First write a two-sentence initial definition of namespace and cgroup in `learning-notes.md`. Read the mechanisms, draw the diagrams, reproduce the calculations, complete the guided activity and solve the independent exercises before consulting the answers. Revisit any incorrect explanation with a changed example.

Use paper, an existing approved editor and a calculator. All records and numerical examples in this lesson are synthetic unless otherwise identified. No installation, Docker daemon access, cloud account, network connection, privilege escalation or new process workload is needed. Do not create or join namespaces, write to cgroup files, change limits, mount filesystems, disable security policies or deliberately exhaust resources. Do not inspect other users' processes, containers or credentials. If your own environment is not an already authorized learning environment, use the paper-only route.

## 3. The three separate questions of isolation

### 3.1 An intuitive example

Imagine two departments in a building. Each has its own room numbering scheme. Both may have a room numbered 1, but the rooms are different. The departments share the same electrical supply. They may be assigned different energy budgets, and the building has locks to restrict entry.

| Analogy | Computing concept | What it does not prove |
|---|---|---|
| Separate room numbering | Namespace | Separate physical building or power supply |
| Electricity budget | cgroup resource control | Permission to enter a locked room |
| Electricity meter | Resource accounting | A maximum budget exists |
| Door lock and access rules | Security policy | An unlimited power supply |

The analogy stops at this point. Real Linux resources have different enforcement mechanisms and not every resource can be isolated, reserved or metered in the same way.

### 3.2 A shared-kernel mental model

```text
Container A                           Container B
+-------------------------+           +-------------------------+
| API process and workers |           | Data-processing workers |
| A's selected views      |           | B's selected views      |
| A's resource group      |           | B's resource group      |
+------------+------------+           +------------+------------+
             | system calls                        | system calls
             +------------------+------------------+
                                v
               +-----------------------------------+
               | One Linux execution-host kernel   |
               | Namespace-aware resource lookup   |
               | CPU scheduler and memory manager  |
               | cgroup accounting and controls    |
               | Permission and security checks    |
               +-----------------+-----------------+
                                 v
                    CPU / RAM / storage / NIC
```

The boxes represent logical contexts and policy responsibilities, not extra copies of the kernel. The execution host might be a physical Linux machine or a Linux guest inside a VM. In the latter case, all container demand is also subject to the guest's resource allocation and the underlying host's capacity.

Whenever you encounter the word isolation, ask three questions:

1. **Visibility:** What objects, identifiers or resource views can this task see?
2. **Consumption:** How much CPU time, memory or another measurable resource can this group consume, and how is it accounted for?
3. **Authorization:** Which operations and data accesses are permitted by the applicable security policies?

For example, a process can see a private mount layout and still have unlimited CPU use within its effective parent constraints. A CPU-limited process can still access sensitive files if its permissions and mounts allow that access. An application with a separate network namespace can still communicate with other environments if deliberately connected and permitted.

### 3.3 Relationship with process virtual memory

A regular Linux process already has a virtual address space protected by the kernel. That address-space mechanism does not depend on placing the process inside a container. Namespaces add selected views; cgroups add group resource policies. A memory cgroup is not a second MMU or a new guest RAM device. It governs accounted memory demand by tasks in its group, while the usual process address translation and page-management mechanisms still apply.

## 4. Linux namespaces: selected views of kernel resources

### 4.1 Definition and mechanism

A Linux namespace gives tasks a particular context for a kind of operating system resource. For example, the PID namespace determines how process identifiers are interpreted, and a network namespace supplies a distinct networking context.

The kernel tracks namespace membership. When an application requests an operation involving a namespaced resource, the kernel uses the relevant context rather than assuming that the caller sees the entire machine in one global view. Actual access also depends on permissions and other policy checks.

Conceptually:

```text
Application request: identify a process or open a resource
                       |
                       v
             Shared Linux kernel
                       |
           Find relevant namespace context
                       |
           Resolve the requested identifier/object
                       |
           Check applicable access rules
                       |
                Return result or error
```

This is a teaching model, not a literal sequence followed by every system call. Some operations are not namespaced; some combine several contexts and checks. The container runtime establishes the intended environment using kernel interfaces; the kernel implements the underlying behavior. It is not necessary for a separate container program to intercept every application instruction.

Two tasks can share one namespace type but differ in another. Namespace membership is not a single all-or-nothing container identity. A runtime may intentionally share some contexts. Do not assume that every container has a unique instance of every namespace.

### 4.2 Recognition table

| Namespace | Main concern | Example | Important boundary |
|---|---|---|---|
| PID | Process identifiers and process visibility | Two environments each have a process numbered 1 | Does not limit task creation or CPU time |
| Mount | Filesystem mount topology | Same path resolves through different mounted filesystems | Does not necessarily separate underlying data |
| Network | Interfaces, routing, sockets and related network state | Separate environments each listen on the same port | Does not automatically prohibit communication |
| IPC | Selected interprocess communication objects | Separate System V shared-memory objects and POSIX message queues | Does not prevent every form of information exchange |
| UTS | Hostname and NIS domain name | Distinct names for two workloads | Does not establish identity, DNS reachability or authorization |
| User | User/group identifiers and scoped privileges | Container UID 0 mapped to a nonzero outer UID | Does not make all workloads safe or all privileges harmless |
| Cgroup | View of the cgroup hierarchy | Group path appears relative to a namespace root | Does not itself set resource limits |

Modern Linux also supports a **time namespace** for offsets to certain clocks, including monotonic and boot-time clocks. It is recognition-only here; it does not create an independent physical clock or generally virtualize calendar time. Namespace availability depends on the Linux kernel, configuration and environment policy. Learn the seven core types in the table before exploring other types in later modules.

## 5. How the individual namespace types work

### 5.1 PID namespaces — which process is that?

PID means process identifier. A PID is interpreted in a PID namespace. Two sibling PID namespaces can use the same numeric identifiers for different tasks, much as two departments can reuse a room number.

```text
Illustrative kernel task identities (not real process output)

Outer PID namespace
  PID 4100 -> API main process
  PID 4101 -> API worker
  PID 5200 -> Batch main process
  PID 5201 -> Batch worker
      |                         |
      v                         v
Child PID namespace A       Child PID namespace B
  PID 1 -> API main           PID 1 -> Batch main
  PID 2 -> API worker         PID 2 -> Batch worker
```

In this simplified example the API main process is one task with an outer and inner identifier. It is not duplicated just because it is named differently. The two main processes are different tasks. In a nested PID hierarchy, an ancestor can identify tasks in descendant namespaces, subject to relevant access permissions. A child cannot address unrelated tasks in an ancestor merely by guessing their outer PIDs. The process listing also depends on the `/proc` filesystem view: the display must be associated with the intended PID namespace.

The first process in a new PID namespace is significant because it takes PID 1 and has special responsibilities, including collecting the exit status of applicable orphaned descendants. The lifetime of that namespace's remaining tasks is tied to its namespace init process. This does not mean every container uses a full OS init system. Runtime designs differ.

**Engineering application:** a developer reading a process list from inside an inference container should not assume that the entire machine contains only those processes. Conversely, an authorized host-side supervisor may need to correlate outer identifiers with the container's local identifiers.

**Misconception:** PID isolation does not cap the number of workers. A separate task-count policy is needed if excessive task creation is a resource risk.

### 5.2 Mount namespaces — which filesystem view?

A filesystem mount associates a filesystem or mounted subtree with a location in the visible directory hierarchy. A mount namespace controls the arrangement of mounts visible to its member tasks. In a typical container environment, the runtime also prepares a root filesystem and associated access policies.

```text
Container A                              Container B
/app/config.txt                          /app/config.txt
        |                                        |
Mount layout A                           Mount layout B
        |                                        |
Backing data A                           Backing data B
        +------------------+---------------------+
                           v
                    Shared storage stack
```

The identical string `/app/config.txt` need not refer to the same data. Conversely, two different mount views can refer to the same underlying file or filesystem. A shared mount can enable intentional data sharing. Mount propagation settings can also influence whether certain mount changes are visible elsewhere. These are reasons to distinguish view isolation from physical storage separation and from permissions.

**Example:** an authorized training-data directory might be exposed to a read-only preprocessing workload in a later lab. Whether the process can write depends on the mount options and access controls, not merely the namespace. Never expose actual host directories, secrets or runtime sockets for this lesson.

A directory path is a name, not a resource budget. The mount namespace does not impose a maximum disk space allocation. Storage capacity controls and I/O rate controls are separate.

### 5.3 Network namespaces — which network stack context?

Network namespaces separate networking state such as interfaces, routes and socket port spaces. With separate network contexts, two ordinary services can each bind the same TCP port number without competing for the exact same socket endpoint in one namespace. That does not guarantee that both can publish that port on the same host address simultaneously.

```text
Network namespace A                 Network namespace B
  API listens on TCP 8080             API listens on TCP 8080
  Loopback A                          Loopback B
  Route table A                       Route table B
           |                                   |
           +--- optional permitted links ------+
                           |
                    Host networking
                           |
                     Physical network
```

`localhost` refers to the loopback context in which the application executes. A request to the local loopback address in A does not automatically reach B. A runtime or administrator can deliberately connect namespaces using virtual networking and routing; firewall and application policies then determine permitted communication. Different network modes can deliberately share a namespace.

**Engineering application:** a backend application that reports a service as unreachable may be referring to the wrong execution environment's loopback interface. The correct first step is to identify the intended endpoint and network context using approved evidence, not expose a port or disable a firewall.

### 5.4 IPC namespaces — selected communication objects

IPC stands for interprocess communication. Linux offers several mechanisms for processes to exchange information. IPC namespaces distinguish the identifiers and objects used by System V IPC (shared memory, semaphores and message queues) and POSIX message queues.

Suppose two application environments each create a shared-memory object using the same fictional identifier. When they use separate IPC namespaces, the objects can be distinct even though the names look alike. The exact object identity depends on the mechanism and context.

This is not a blanket ban on communication. Processes may still exchange information through allowed network connections, shared files or other intentionally shared channels. Do not confuse namespace isolation of particular IPC mechanisms with an assurance that information cannot flow between workloads.

### 5.5 UTS namespaces — which hostname?

A UTS namespace separates the hostname and NIS domain name context. A container may identify itself as `api-demo` while another identifies itself as `batch-demo`. Both can use the same physical machine.

These labels are illustrative. A hostname is a name, not a certificate of identity. It does not prove that a workload owns a specific physical computer, DNS record, private network or trust boundary. A UTS namespace also does not reserve resources.

### 5.6 User namespaces — which identity and privilege context?

Linux uses numeric user IDs (UIDs) and group IDs (GIDs), together with capabilities and other security policies, when checking operations. User namespaces allow different identifier contexts with mappings to the outer namespace.

A synthetic mapping illustrates the principle:

| Inner UID | Corresponding outer UID |
|---:|---:|
| 0 | 100000 |
| 1 | 100001 |
| 2 | 100002 |

In this example, UID 0 inside the namespace corresponds to UID 100000 in the outer namespace. Operations requiring privilege in the initial user namespace are not automatically permitted by being UID 0 in a child namespace. Privileges can be scoped to resources associated with the user namespace. File-access checks also account for mappings and permissions.

This is not a universal Docker default or an instruction for configuring mappings. Actual identities, capability sets and user namespace availability depend on the runtime and host policy. User namespaces and running an application as a non-root user are complementary concepts; neither eliminates kernel vulnerabilities or makes access to sensitive mounts harmless.

**Engineering application:** least-privilege workloads should have only the access they require. Never solve a permission problem by automatically running a container as privileged or disabling isolation.

### 5.7 Cgroup namespaces — which hierarchy view?

A cgroup namespace changes how the cgroup hierarchy is presented to a task. For example, a path that is deep in an outer resource hierarchy may appear as a root-relative path inside a container. This reduces exposure of unrelated hierarchy details in the relevant interfaces.

```text
Outer resource hierarchy (illustrative)
  /
  +-- learning-workloads/
      +-- api/

From the API's cgroup namespace, its reference root may appear as /
```

The real resource group and its applicable ancestors still exist. A relative root shown inside a container does not mean the task has no ancestor restrictions. A cgroup namespace is a visibility mechanism; cgroups and their controllers are the mechanisms that enforce resource policies. This distinction is especially important when examining resource limits inside VM-backed desktop environments.

## 6. Control groups (cgroups): grouping, accounting and policy

### 6.1 Definition

A control group is a kernel-managed grouping of tasks that can be associated with resource accounting and control. A controller implements a policy for a resource or related category, such as CPU, memory, block I/O or task count.

Think of namespaces as answering which context a task sees and cgroups as answering which group its consumption belongs to and what restrictions apply. This simplification is useful, but both mechanisms are implemented by the kernel and can interact with other controls.

A cgroup can contain multiple workers. One container can have more than one cgroup, and cgroups can organize tasks that are not containers at all. Services and batch jobs may be grouped independently of their namespace arrangement.

### 6.2 Why hierarchy matters

In cgroup v2, resource groups are arranged in a unified tree. A controller available to a parent can be enabled for distribution to its children. Groups are not independent budgets that can override a restriction higher in the hierarchy.

```text
Root resource context
+-- learning-workloads  (shared CPU ceiling: 2 CPU equivalents)
    +-- api             (individual ceiling: 1.5)
    +-- batch           (individual ceiling: 1.5)
```

These are hypothetical cgroup constraints, not values read from a computer. If both child workloads demand 1.5 CPU equivalents continuously, their combined demand is 3, but the parent ceiling is 2. They cannot both sustain 1.5 simultaneously under that parent limit. How the available time is shared depends on scheduling, weights, other constraints and demand.

Likewise, if a child memory group has a 1 GiB limit but a parent has a 1.5 GiB limit shared by two children, both children cannot assume 1 GiB is simultaneously available. The ancestor may exert memory pressure even when a particular child remains below its own configured limit.

### 6.3 cgroup v1 versus v2 awareness

Linux has historical cgroup v1 interfaces and the newer unified cgroup v2 interface. Older systems may expose v1, or different controller arrangements. The file names, units and semantics are not interchangeable. This lesson uses **cgroup v2** throughout. Do not interpret a v1 value by assuming it has v2 semantics.

Common cgroup v2 inspection concepts include the following. These are names of kernel interfaces, not commands to execute or edit:

| Interface | Recognition-level purpose |
|---|---|
| `cgroup.controllers` | Controllers available for distribution to children |
| `cgroup.subtree_control` | Controllers enabled for immediate child groups |
| `cgroup.procs` | Process membership information |
| `cpu.max`, `cpu.weight` | CPU ceiling and relative scheduling weight |
| `cpu.stat` | CPU usage and, where exposed, bandwidth-control statistics |
| `memory.current`, `memory.max` | Accounted memory demand and upper boundary |
| `memory.events` | Memory pressure and limit-related event counters |
| `io.max` | Block-device rate/operation limits |
| `pids.current`, `pids.max` | Current task count and task-creation boundary |

Not all interfaces will exist in every group or every environment. Availability depends on controller support, hierarchy configuration, kernel version and permissions. The common filesystem location `/sys/fs/cgroup` is not proof that every controller is enabled or that the directory represents the correct workload. The filesystem exposes kernel interfaces rather than ordinary editable study notes.

### 6.4 Runtime and kernel responsibilities

```text
Authorized resource policy (conceptual input)
                    |
                    v
        Container runtime / service manager
        establishes membership and policies
                    |
                    v
              Linux kernel
  +-------------------------------------------+
  | CPU controller -> scheduler               |
  | Memory controller -> accounting/reclaim   |
  | I/O controller -> block I/O controls       |
  | PID controller -> task creation checks    |
  +-------------------------------------------+
                    |
                    v
      Workload executes subject to policies
```

A runtime's setting expresses intended configuration. The kernel enforces the applicable policy. To prove a policy is effective in a real system, you would need evidence about the actual group, controller, ancestors and behavior. This lesson stops at interpreting supplied records; live configuration and enforcement testing are deferred.

## 7. CPU resource isolation and worked calculations

### 7.1 CPU time, capacity and utilization

CPU time measures how long tasks are executing on processors. Wall-clock time measures elapsed time. If two threads each run for 50 milliseconds on separate logical processors during the same 50-millisecond interval, they together consume 100 milliseconds of CPU time.

A CPU-equivalent of 1 represents the CPU time of one continuously executing logical processor over the interval in this planning model. It does not mean a particular physical core, fixed clock speed or guaranteed quantity of completed instructions. Hardware threads, architecture, scheduling, VM capacity and workload characteristics influence performance.

### 7.2 CPU quota and period — `cpu.max`

A finite cgroup v2 CPU bandwidth setting is represented by a quota and a period, both in microseconds. The quota is group-wide CPU execution time for each period under the relevant scheduler control. For this lesson assume ordinary fair-scheduled tasks, no configured burst allowance and a stable policy.

**Formula:**

```text
CPU-equivalent ceiling = quota (microseconds) / period (microseconds)
```

Roadmap example (synthetic interface value):

```text
cpu.max: 50000 100000
```

- Period: 100,000 microseconds = 100 milliseconds.
- Quota: 50,000 microseconds = 50 milliseconds of CPU time.
- CPU-equivalent ceiling: 50,000 / 100,000 = 0.5.

Interpretation: the group has a nominal bandwidth ceiling equivalent to half of one continuously busy logical processor over the period. It does not own half of every CPU, does not necessarily execute evenly throughout the period and is not promised that much time if other constraints or contention prevent it.

```text
One 100 ms period — idealized, one runnable thread

0 ms                         50 ms                        100 ms
|------ 50 ms CPU use ---------|---- no more group quota ----|

Next period: quota becomes available again under the model.
```

With two runnable threads on two available logical processors, they could collectively use that 50 ms in roughly 25 ms of elapsed time and then be throttled. Actual scheduling and enforcement are more complex; the timeline is illustrative, not a measured trace.

Throttling means the scheduler delays eligible work after the group's bandwidth budget is used. It can increase request latency even if unrelated CPUs appear idle. A configured quota is not a dedicated core assignment.

### 7.3 Additional quota examples

| Synthetic `cpu.max` | Calculation | Interpretation |
|---|---:|---|
| `20000 100000` | 20,000 / 100,000 = 0.2 | One-fifth CPU equivalent |
| `100000 100000` | 1.0 | One CPU-equivalent ceiling |
| `150000 100000` | 1.5 | Combined time of 1.5 CPUs if execution can use sufficient parallelism |
| `max 100000` | Not a finite ratio | No finite ceiling at that interface; other policies may still constrain execution |

A group with a 1.5 CPU-equivalent ceiling and only one runnable single-threaded program cannot automatically consume 1.5 CPUs at the same instant. A quota is a maximum, not a performance multiplier.

### 7.4 Relative CPU weight — `cpu.weight`

CPU weight influences proportional scheduling among competing groups at the applicable hierarchy level. A weight is not measured in cores, CPU time or percent. Higher weight generally means a larger relative share of contended CPU time in a comparable situation.

Use this deliberately simplified case:

- Two sibling groups, A and B, compete for a single logical processor.
- A has weight 100; B has weight 300.
- Both have runnable demand, equal relevant scheduling conditions, and no tighter bandwidth constraint.

```text
A's illustrative share = 100 / (100 + 300) = 25%
B's illustrative share = 300 / (100 + 300) = 75%
```

Across a hypothetical 400 ms interval of available CPU time, the proportional model suggests 100 ms for A and 300 ms for B. This is an explanatory model, not an exact scheduling guarantee. With multiple processors, other groups, restricted placement, parent ceilings, finite quotas or intermittent demand, the result can differ. If B becomes idle, A can potentially use more than its earlier share, up to applicable limits.

| Control | What to ask | What not to infer |
|---|---|---|
| Quota | How much execution time may be consumed per period? | Reserved or exclusive CPUs |
| Weight | How should competing groups share available time? | Permanent minimum or fixed percentage |
| CPU placement (`cpuset`, recognition only) | Which processors may tasks use? | Automatic exclusive ownership of those processors |
| Usage statistics | How much CPU time was accounted? | A policy limit or root cause from a single value |

Detailed affinity, scheduler tuning and NUMA are later topics.

### 7.5 Interpret usage over an interval

Synthetic readings of the same group's `cpu.stat`:

| Counter | Start | End | Difference |
|---|---:|---:|---:|
| `usage_usec` | 1,200,000 | 1,600,000 | 400,000 |
| `nr_periods` | 50 | 60 | 10 |
| `nr_throttled` | 5 | 9 | 4 |

Assume exactly one second of elapsed time, no counter resets and a stable group with `cpu.max: 50000 100000`.

```text
Average CPU use = 400,000 / 1,000,000 = 0.4 CPU equivalents
Throttled-period fraction = 4 / 10 = 0.4 = 40%
```

The usage is below the nominal 0.5 average ceiling, yet throttling occurred in some periods. Demand can be bursty. The 40% fraction describes increments in the period counters for this fixture; it is not the percentage of requests delayed or wall time spent waiting. A single cumulative counter without an interval cannot give the current rate. The evidence supports investigating quota-related delay, not automatically attributing all slow requests to it.

On a host with eight online logical processors, 0.4 CPU equivalents would correspond to 5% of the theoretical aggregate CPU time over the interval if normalized against all eight. Monitoring tools use different denominators. Always state which denominator you use, especially inside a VM or container.

## 8. Memory resource isolation and worked calculations

### 8.1 What a memory cgroup accounts for

Recall that a process accesses virtual addresses; the kernel manages mappings, physical pages and memory reclamation. A memory cgroup adds a group-level accounting and control context. It can account for application allocations, file-backed cache and certain kernel allocations associated with the group. Its total is not simply the sum of application heap sizes or of each process's reported resident memory; shared pages and accounting rules matter.

A container's memory ceiling is not a separate RAM chip, a private virtual machine RAM device or a guaranteed reservation. Physical RAM remains finite. If a container runs inside a Linux VM, the guest's available memory and other guests' or host workloads' demands are additional boundaries.

### 8.2 Convert bytes to binary memory units

The memory values in the supplied cgroup v2 records are expressed in bytes. Recall:

```text
1 KiB = 1,024 bytes
1 MiB = 1,024 KiB = 1,048,576 bytes
1 GiB = 1,024 MiB = 1,073,741,824 bytes
```

Roadmap example:

```text
memory.max: 268435456
268,435,456 / 1,048,576 = 256 MiB
```

Reverse check: 256 × 1,048,576 = 268,435,456 bytes. This is a binary quantity; 256 MB in decimal notation would be 256,000,000 bytes. Use the correct units when making comparisons.

### 8.3 Protection, pressure boundaries and maximum limits

| Interface | Concept | Interpretation |
|---|---|---|
| `memory.current` | Accounting | Current accounted memory of the group and descendants |
| `memory.min` | Strong protection | Effective protected usage is shielded from ordinary reclaim; overcommitted protections and ancestor policies affect the effective boundary |
| `memory.low` | Best-effort protection | Favors reclaiming unprotected memory first when possible |
| `memory.high` | Reclaim and throttling boundary | Above the boundary, allocation can encounter substantial reclaim pressure; this is not a strict maximum or an automatic OOM trigger |
| `memory.max` | Upper boundary | Kernel attempts to contain memory demand; unresolved pressure at the limit can lead to cgroup OOM handling |
| `memory.events` | Counters | Helps identify limit encounters and memory-related events |
| `memory.swap.max` | Separate swap boundary | Governs group swap usage where applicable; not extra RAM or an availability guarantee |

A protection setting is not an allocation of physical pages in advance. A maximum is not a promise that the system can supply that amount. These controls operate with hierarchy and actual memory availability. Even an effectively protected group can encounter allocation failure; overly aggressive protections can contribute to system pressure. Production configuration of protections and swap is deferred.

### 8.4 How memory pressure can become a failure

```text
Task requests memory
        |
        v
Kernel accounts applicable demand to the memory cgroup
        |
        +-- Demand accommodated -> allocation may proceed
        |
        +-- Pressure / applicable boundary encountered
                |
                v
            Reclaim where possible
                |
                +-- Enough memory recovered -> work may continue
                |
                +-- Unable to satisfy demand at hard boundary
                        -> allocation failure or cgroup OOM handling
```

This is a conceptual flow, not a complete kernel decision tree. Reclaim may free cached data or involve other memory-management mechanisms. It costs time and can increase latency. At a hard limit, the kernel can invoke out-of-memory (OOM) handling in the relevant cgroup if usage cannot be reduced sufficiently. Some allocations can fail without an OOM kill; usage can also exceed the configured hard boundary temporarily in particular circumstances. Do not assume every memory failure immediately kills the whole container. Process selection and workload restart are separate questions, dependent on policies and supervisors.

A process can also fail because of an application allocation limit, virtual address-space constraints, a device allocation failure or global memory pressure. A GPU out-of-memory error is not automatically evidence that the Linux memory cgroup limit was reached. GPU VRAM is distinct from ordinary host RAM; GPU-specific controls require separate evidence and belong to later modules.

### 8.5 Worked memory planning example

Consider an imaginary API group with the following values:

```text
memory.low:     134217728
memory.high:    201326592
memory.max:     268435456
memory.current: 188743680
```

| Value | Conversion |
|---|---:|
| Best-effort protection | 128 MiB |
| Pressure boundary | 192 MiB |
| Hard boundary | 256 MiB |
| Current accounted memory | 180 MiB |

The numerical differences are 192 - 180 = 12 MiB to the high boundary and 256 - 180 = 76 MiB to the hard boundary. These are arithmetic gaps at one instant, not guarantees of future allocation success. Other workers, ancestor constraints, reclaim, caches and host pressure may change the result.

Suppose a hypothetical new request adds 90 MiB of chargeable demand, with no memory freed in the simple planning model. The projected total is 180 + 90 = 270 MiB, exceeding the hard boundary by 14 MiB and the high boundary by 78 MiB. This signals a risk: the application may encounter reclaim, delay or failure. Do not predict an exact OOM victim or claim that 14 MiB will definitely be reclaimed. An engineer would investigate peak group demand, actual limits and event counters before making an authorized configuration decision.

### 8.6 Reading memory events rather than guessing

Synthetic readings of one group, with stable membership and no counter reset:

| Counter | Before | After | Change |
|---|---:|---:|---:|
| `high` | 10 | 18 | +8 |
| `max` | 2 | 5 | +3 |
| `oom` | 0 | 1 | +1 |
| `oom_kill` | 0 | 1 | +1 |

The changes support memory pressure, encounters with the hard boundary, an OOM condition and an OOM kill accounted to the group or its descendants. They do not prove that the same process produced every event or identify a particular request, victim or software bug. `memory.events` is generally hierarchical; local-event interfaces can help distinguish scope where available. A group supervisor or sanitized application record would be needed to correlate the event with an observed failure. `memory.current` may be lower after reclaim or a kill; that does not disprove a previous peak.

**Safety:** do not reproduce this fixture by allocating memory until an application fails. The supplied record is enough to practice interpretation.

## 9. Block I/O and task-count isolation

### 9.1 Block I/O — rate versus storage capacity

The I/O controller can regulate block-device I/O rates and relative sharing. A storage device can be a bottleneck even when CPU usage is low. Distinguish:

- **Capacity:** amount of data that can be stored, measured in bytes.
- **Throughput:** amount transferred per time unit, such as MiB/s.
- **IOPS:** input/output operations per second, not bytes per second.
- **Latency:** time required for a request to complete.

A synthetic `io.max` record for a fictional device identifier:

```text
8:0 rbps=2097152 wbps=max riops=max wiops=120
```

`8:0` is a device identifier in this example, not a device you should locate. The read-rate ceiling is 2,097,152 bytes/s = 2 MiB/s; the write operation ceiling is 120 operations/s. The other two fields express no finite limit at that particular interface. Other constraints still apply. The kernel can delay I/O when the configured rate is reached, and temporary bursts may occur.

Under a simplified sustained-transfer model, reading 20 MiB at 2 MiB/s takes 20 / 2 = 10 seconds, excluding overhead. Actual elapsed time depends on device capacity, caches, I/O pattern, concurrent demand, limits and other factors. A cached read may not generate corresponding block-device traffic. The formula is a planning example, not a measured benchmark or strict timing guarantee.

A disk I/O rate ceiling does not restrict the total number of bytes eventually stored. Nor does it automatically limit network throughput. Separate storage capacity management and network policies are needed. `io.weight` provides relative sharing where the relevant I/O mechanisms support it; do not assume its behavior is an exact throughput percentage.

### 9.2 PID controller — limiting task creation

A process may create child processes and threads. Excessive task creation can put pressure on scheduler and kernel resources even when an application uses modest memory. The PID controller accounts for tasks (including threads), not merely the distinct process names or process IDs shown by a particular listing tool.

Synthetic record:

```text
pids.current: 18
pids.max:     24
```

The arithmetic difference is 24 - 18 = 6 tasks. If an application wants to create eight additional tasks simultaneously and no current tasks exit, the projected count is 26. Under the simplified unchanged policy, at most six additional creations fit the numerical gap, subject also to ancestors and other restrictions. A new creation that would violate the policy can fail. This is not an instruction to test the limit by spawning workers.

The limit is not a promise of six successful creations; conditions can change. Lowering a limit or moving tasks administratively can also produce a current count above a configured boundary without new task creation being allowed. Task limits are not CPU quotas and do not govern how much memory each task uses. A group can have very few tasks consuming substantial memory or CPU.

### 9.3 Combine the controls

| Risk | Relevant control or evidence | Remaining concern |
|---|---|---|
| Batch job monopolizes CPU time | Quota, relative weight, usage and throttling counters | Actual latency, parent constraints and task demand |
| Workers allocate excessive RAM | Memory boundary, accounting and events | Cache, swap, host pressure, other memory types |
| Storage-heavy process slows neighbors | I/O controls and device metrics | Shared device latency and storage capacity |
| Excessive workers | PID controller and task counts | Per-task resource demand |
| Sensitive data becomes visible | Mount and access configuration, permissions | Trust, provenance and residual security risk |

No one limit controls all five risks. A sensible architecture identifies the risk first, selects an appropriate mechanism, then verifies that the mechanism applies to the correct execution boundary.

## 10. Security boundaries, resource contention and engineering trade-offs

### 10.1 Defense in depth

Containers depend on a collection of controls. Namespaces constrain selected views and can participate in isolation; resource controllers can reduce particular resource-exhaustion risks. Separate protections constrain operations and data access.

| Mechanism | Foundational role |
|---|---|
| UID/GID and file permissions | Limit filesystem access according to identity and permissions |
| Linux capabilities | Split many privileged operations into separately controlled privileges |
| Seccomp | Restrict system calls using a configured filter policy |
| Linux security modules, such as SELinux or AppArmor where supported | Apply additional access-control policy |
| Read-only and carefully scoped mounts | Reduce unnecessary exposure and writes |
| Image provenance and software updates | Reduce supply-chain and known vulnerability risk |
| VM or other stronger sandbox boundary where justified | Change the trust boundary for higher-risk workloads |

These are recognition-level concepts, not configuration recipes. Available controls and defaults vary. A container running with broad privileges or an exposed runtime socket can undermine the intended boundary. Do not mount the host's sensitive directories or devices, disable filters, bypass permissions or run untrusted software for this lesson. Shared-kernel vulnerabilities remain a concern even when resource limits are correct. A VM is also not an unconditional safety guarantee.

### 10.2 Noisy neighbors

A noisy neighbor is a workload whose resource use interferes with another workload sharing infrastructure. For instance, a background ETL process could consume CPU, allocate memory or saturate storage while an API is serving inference requests.

```text
API latency increases
       |
       +-- CPU quota or scheduling contention?
       +-- Memory reclaim or application allocation pressure?
       +-- Storage I/O queueing?
       +-- Network delay?
       +-- Application bottleneck?
```

This is a set of hypotheses. More than one can be true. A resource cap can improve predictability for neighbors but may slow the capped workload. Oversized limits can allow pressure to spread; undersized limits can create throttling, errors or excessive reclaim. Stronger isolation may cost additional resources and operational complexity. Right-sizing depends on workload requirements and evidence, not maximizing or minimizing every limit.

### 10.3 Capacity planning at container and host levels

A synthetic Linux execution host has 8 GiB usable RAM. Protect 3 GiB for the host and other authorized system needs. Plan an API boundary of 1 GiB, a batch boundary of 2 GiB and 0.5 GiB of additional overhead not already accounted in those group estimates.

```text
Total planned exposure = 3 + 1 + 2 + 0.5 = 6.5 GiB
Remaining planning margin = 8 - 6.5 = 1.5 GiB
```

If an additional workload needs 2 GiB, the total becomes 8.5 GiB, exceeding capacity by 0.5 GiB. Deny that combined plan under these assumptions. Do not double-count overhead already included in the group estimates. If the Linux execution host is inside a VM, verify its capacity separately from the physical desktop's reserve. The arithmetic is only a conservative planning screen, not evidence of live resource fit, an allocation guarantee or permission to start workloads. CPU, storage, networking and security constraints must also be assessed.

### 10.4 Industry applications

| Engineering context | How the concepts help |
|---|---|
| Backend APIs | Separate service views and interpret resource-related latency |
| Data engineering | Bound batch-worker demand and reason about storage contention |
| ML inference | Distinguish CPU throttling, memory pressure and accelerator-specific allocation failures |
| CI and build systems | Compare job resource budgets and prevent one job from consuming the entire runner |
| Platform engineering | Establish resource accounting, workload isolation requirements and evidence-based policies |
| AI infrastructure | Reason about shared capacity and cost while preserving latency and reliability objectives |

Orchestration policies, deployment automation, live profiling, GPU partitioning, production scheduling and security-hardening procedures belong to later lessons and disciplines.

## 11. Misconceptions and safe diagnostic reasoning

### 11.1 Common misconceptions

| Incorrect claim | Correct reasoning |
|---|---|
| Two PID 1 values mean two kernels. | Identifiers are interpreted within namespace contexts. |
| A private filesystem view means an independent disk. | Mount views may share backing data and storage hardware. |
| A separate network namespace means no communication. | Communication depends on actual connections and policy. |
| UID 0 inside always means host root. | Mapping, capabilities and namespace ownership determine privileges. |
| A cgroup namespace sets limits. | It changes a hierarchy view; controllers enforce limits. |
| `cpu.max` of 0.5 equivalents owns half a core. | It describes a time-based ceiling, not exclusive placement. |
| `cpu.weight` of 300 guarantees 300% CPU. | Weight is relative to competitors. |
| `memory.low` reserves RAM in advance. | It provides effective reclaim protection, not preallocated physical pages. |
| `memory.max` guarantees enough memory for the application. | It is a boundary, not a capacity or performance guarantee. |
| No finite local quota means infinite resources. | Ancestors, scheduler and physical or VM capacity still apply. |
| A PID limit is a process-visibility mechanism. | It constrains task creation; namespaces determine PID context. |
| A resource-limited container is safe for arbitrary code. | Permissions, trust and kernel attack surface remain separate concerns. |

### 11.2 Diagnose with the correct scope

Use this paper-first diagnostic process:

1. Identify the symptom and affected workload, without assuming its cause.
2. Determine whether the record concerns a process, cgroup, Linux VM or physical host. Note its time interval and units.
3. Identify the applicable namespace context and group constraints, including ancestors if supplied. If the hierarchy is missing, mark the effective limit unknown.
4. Compare configured policies with measurements or synthetic counters. Look for changes over the same observation interval.
5. State plausible hypotheses and what authorized evidence would support or weaken each. Do not treat a single metric as a root-cause proof.
6. Document the conclusion and remaining uncertainties. Changes to resource configuration are outside this lesson.

| Supplied symptom | Plausible hypothesis | Evidence needed before concluding |
|---|---|---|
| API requests slow, host CPU appears low | Group quota is binding | Group CPU counter deltas, quota, hierarchy and request timing |
| Worker unexpectedly exits | Group OOM handling or application failure | Memory events and sanitized exit evidence for matching interval |
| Cannot launch additional worker | Task-count restriction or another creation failure | Task count, applicable limit, event changes and error evidence |
| Port number appears duplicated | Distinct network namespaces | Supplied namespace and socket context |
| Cannot see a host file | Mount view or permission restriction | Approved mount and permission evidence; no bypass |

In the actual system, collecting such evidence needs authorization and correct scope. Never explore employer systems, query shared Docker daemons, inspect unrelated processes, start WSL or install monitoring tools solely for this lesson. If a supplied record is incomplete, an explicit unknown is a valid engineering result.

## 12. Guided practical activity — interpret two isolated process environments

**Purpose:** separate namespace views, resource accounting, resource restrictions and security decisions using a supplied fixture. This is a lesson activity, not the later module laboratory or assessed project.

**Estimated duration:** 25–40 minutes. **Materials:** paper or an approved existing text editor, calculator and your private `learning-notes.md`. No installed container tooling, terminal access, additional hardware or cloud account is required. All values below are invented for learning. Do not execute workloads to reproduce them.

### 12.1 Part A — identify the namespace contexts

Assume an ordinary Linux container architecture with a single Linux execution-host kernel. The two hypothetical containers use separate PID, mount, network and IPC contexts. The runtime's user and cgroup namespace configuration is not supplied.

```text
A: PID 1, mount view A, network context A, IPC context A
B: PID 1, mount view B, network context B, IPC context B
```

Draw the two environments above one shared kernel. Answer these questions before reading the solution:

- Are the two PID 1 identifiers evidence of one process, two processes or two kernels?
- Can both environments use a socket listening on TCP port 8080 in their respective network namespaces?
- Can the same file path refer to different data? Could the underlying data nevertheless be shared?
- Can you infer a user-ID mapping or resource boundary from these four namespace facts?

**Expected reasoning:** there are two distinct main processes with namespace-relative identifiers; one kernel is explicitly assumed. Separate network namespaces can have distinct endpoints using the same port. A mount layout does not establish backing-data separation. The user/cgroup namespace arrangements and actual resource policies are unknown until supplied.

### 12.2 Part B — read the supplied resource card

The following is a synthetic transcription of selected cgroup v2 interface values, not literal output of a command. Assume both groups are ordinary sibling resource groups; the CPU burst allowance is zero, and the only known parent limits are 2 CPU equivalents and 1 GiB of memory. Other host constraints remain unspecified.

| Field | API group A | Batch group B |
|---|---|---|
| `cpu.max` | `50000 100000` | `150000 100000` |
| `cpu.weight` | 300 | 100 |
| `memory.high` | 201326592 | 402653184 |
| `memory.max` | 268435456 | 536870912 |
| `memory.current` | 188743680 | 314572800 |
| `pids.current` | 12 | 18 |
| `pids.max` | 16 | 24 |

For each group calculate its CPU-equivalent ceiling, memory high and maximum boundaries in MiB, current memory in MiB, arithmetic gap to the hard boundary and arithmetic task-count gap. Record the results in your notes before comparing them below.

| Calculated property | Group A | Group B |
|---|---:|---:|
| CPU ceiling | 0.5 | 1.5 |
| Memory high | 192 MiB | 384 MiB |
| Memory max | 256 MiB | 512 MiB |
| Memory current | 180 MiB | 300 MiB |
| Gap to hard boundary | 76 MiB | 212 MiB |
| Task-count gap | 4 | 6 |

The child CPU ceilings sum to 2 CPU equivalents, which matches the supplied parent ceiling. The child memory maxima sum to 768 MiB; 1 GiB = 1,024 MiB, so the arithmetic difference from the parent limit is 256 MiB. Other demand and constraints could reduce effective availability. These calculations do not prove the physical host has sufficient capacity or that either group receives its full ceiling.

Explain why A's weight of 300 cannot override its own 0.5 CPU-equivalent maximum or the ancestor ceiling. Higher weight influences relative sharing when applicable; it does not remove bandwidth limits.

### 12.3 Part C — evaluate an imagined workload change

Assume A receives a new request that adds 90 MiB of accounted demand without freeing anything. Its planning total becomes 270 MiB, exceeding its own hard boundary by 14 MiB. A separate PID namespace does not help with this constraint. The kernel could reclaim memory, delay the allocation or invoke applicable failure/OOM handling if pressure cannot be resolved. The actual result is unknown.

Assume B requests eight additional tasks, with no tasks exiting and unchanged policy. Its planning count becomes 26, beyond 24. The request would require more capacity than the current policy permits. Do not actually start eight threads or processes to test it.

Now suppose A's user reports that a sensitive file is inaccessible. Explain why raising a CPU or memory limit is not the appropriate default response. The symptom concerns a possible path, mount or authorization issue; an authorized owner must verify the intended access. Do not bypass it.

### 12.4 Part D — interpret synthetic time-window evidence

Assume the following values refer to the API group over exactly one second of elapsed time, with no counter reset. These are additional fictional records, not live measurements.

| Evidence | Start | End |
|---|---:|---:|
| `cpu.stat` → `usage_usec` | 2,000,000 | 2,450,000 |
| `cpu.stat` → `nr_periods` | 100 | 110 |
| `cpu.stat` → `nr_throttled` | 20 | 26 |
| `memory.events` → `high` | 5 | 12 |
| `memory.events` → `oom_kill` | 0 | 0 |

Calculations:

```text
CPU usage = (2,450,000 - 2,000,000) / 1,000,000 = 0.45 CPU equivalents
Throttled-period fraction = (26 - 20) / (110 - 100) = 6 / 10 = 60%
High-boundary event change = 12 - 5 = 7
OOM-kill counter change = 0 - 0 = 0
```

A reasonable conclusion is that CPU bandwidth throttling and memory-high-related pressure are indicated by the supplied interval. Neither proves that a specific API request was delayed by those mechanisms. There is no increase in the supplied OOM-kill counter. That is not proof that no allocation failure occurred, that there were no historical failures, or that another group did not experience OOM handling. For an actual investigation, request timing, hierarchy, memory observations and appropriate application diagnostics would be useful, subject to authorization.

### 12.5 Part E — learning evidence and exit

Complete a private note with the following fields:

```text
Lesson 06 / date:
Evidence class: Simulated (input fixture); Calculated (derived quantities)
Namespace diagram and one-sentence explanation:
Resource table with units and arithmetic:
Security or authorization limitation:
Symptom and plausible hypotheses:
Evidence supporting / not supporting each hypothesis:
Unknown or blocked checks:
Incorrect initial claim and corrected explanation:
Next changed-input verification:
```

Review all calculations, identify one reason a namespace view does not establish physical isolation, and explain why the parent constraints remain important. No live resources should be created by the paper-only route; no cleanup of cloud or container resources is required. Record the paper-only scope, not an invented execution result.

## 13. Independent practice

Solve the following without consulting the worked solutions. Draw diagrams rather than memorize wording. Label all fictional fixtures as simulated and derived arithmetic as calculated.

### Exercise 1 — three dimensions of isolation

A container has a separate PID namespace and mount namespace. It has no explicit finite local CPU or memory limits in the supplied record. The permissions and network context are unknown.

1. Draw its shared-kernel relationship to a second container.
2. State what the namespace configuration establishes and what it does not establish.
3. Identify why the container may interfere with neighboring applications.
4. Explain whether this is sufficient to approve running arbitrary untrusted code.

### Exercise 2 — quota versus weight

Two sibling groups share one logical processor in an idealized model. Both are continuously runnable. Their weights are 100 and 300, and initially neither has a finite bandwidth ceiling. Ignore all other demand and constraints for the weight-only calculation.

1. Calculate the illustrative CPU shares.
2. Group A is then assigned `cpu.max: 20000 100000`. Calculate its ceiling.
3. Explain why its previous relative share is not an entitlement to exceed the new ceiling.
4. Group B becomes idle. Does A's finite quota disappear?

### Exercise 3 — memory pressure and hierarchy

A hypothetical group has `memory.low: 134217728`, `memory.high: 268435456`, `memory.max: 402653184`, and `memory.current: 335544320`.

1. Convert every value to MiB.
2. Is the current value above the high boundary? By how much?
3. If an additional 80 MiB of demand is accounted and nothing is freed, calculate the projected total and excess above the maximum.
4. If its parent is limited to 512 MiB and a sibling is already consuming 160 MiB, what is the simple arithmetic parent gap before the new allocation? Assume only these two children's demand is counted for the exercise.
5. Does any answer identify the exact process that will be killed, if any?

### Exercise 4 — storage and task limits

Given a fictional block-I/O read rate of 4,194,304 bytes/s, `pids.current: 29`, and `pids.max: 32`:

1. Convert the read rate to MiB/s.
2. Estimate the sustained-transfer time for 40 MiB in the idealized model, ignoring overhead and bursts.
3. Calculate the arithmetic task-count gap.
4. Explain why this I/O rate is not a storage capacity limit and why the task count does not establish memory consumption.

### Exercise 5 — interpret evidence without overclaiming

A sanitized synthetic record for a single cgroup covers two seconds. `usage_usec` increases by 1,200,000; `nr_periods` increases by 20; `nr_throttled` increases by 5; `memory.events` → `oom_kill` increases by 1. The CPU quota is `75000 100000`. A service's response time increased during the interval. The task that was killed is not identified.

1. Calculate the CPU-equivalent ceiling and interval-average CPU usage.
2. Calculate the throttled-period fraction.
3. Identify what the OOM counter indicates and what it cannot prove.
4. Write a two-sentence evidence-based diagnostic conclusion and state two further evidence requirements.

### 13.1 Independent practice — answer guide

**Exercise 1:** separate PID and mount views are established in the scenario. They do not establish dedicated processors or disks, finite resource limits, separate kernels, identity mappings or access permissions. Other workloads share physical or virtual resources, so contention remains possible. Arbitrary untrusted code is not authorized or made safe by the named controls.

**Exercise 2:** the idealized shares are 25% and 75%. A's new ceiling is 20,000 / 100,000 = 0.2 CPU equivalents. The weight model cannot override that ceiling, even when B becomes idle. Actual scheduling depends on the effective hierarchy and demand.

**Exercise 3:** low = 128 MiB, high = 256 MiB, max = 384 MiB, current = 320 MiB. Current is 64 MiB above high. Projected total = 400 MiB, 16 MiB over max. The parent gap before the new allocation is 512 - (320 + 160) = 32 MiB, smaller than the child's own 64 MiB gap to max. Neither gap guarantees available memory; reclaim and ancestor policies affect actual behavior. The additional 80 MiB does not fit either simplified boundary without reducing demand. No exact victim or failure outcome can be established from these numbers.

**Exercise 4:** 4,194,304 / 1,048,576 = 4 MiB/s. 40 / 4 = 10 seconds in the idealized model. Task-count gap = 32 - 29 = 3. I/O speed is not storage capacity; each task may have a different resource demand.

**Exercise 5:** quota = 0.75 CPU equivalents; average use = 1,200,000 / 2,000,000 = 0.6 CPU equivalents. The throttled-period fraction is 5 / 20 = 25%. An OOM kill was accounted in the group or relevant descendants during the interval, but the victim, initiating cause and connection to response-time increase are not established. The supplied record supports investigating quota-related latency and OOM-related failure. Obtain matching sanitized application timing/exit evidence and the effective memory policy/hierarchy and related events before attributing the symptom to one cause.

## 14. Knowledge assessment

Answer closed-book. Award one point for a correct conclusion and one for a correct reason on each of the 20 questions (40 points total). This is a suggested lesson self-assessment, not the module's final assessment contract.

| No. | Question |
|---:|---|
| 1 | What is the main difference between a Linux namespace and a cgroup? |
| 2 | Can two tasks both report PID 1 while using the same kernel? Explain. |
| 3 | Can an ancestor PID namespace identify tasks in a descendant namespace? What else governs access? |
| 4 | Why can the same pathname refer to different data in two containers? Can their data still be shared? |
| 5 | Why can separate network namespaces each contain a service listening on port 8080? Does this prove they cannot communicate? |
| 6 | Which IPC resources are examples of namespace-isolated objects? |
| 7 | What does a UTS namespace distinguish, and what does a hostname not prove? |
| 8 | Does UID 0 in a child user namespace always mean unrestricted host-root privilege? |
| 9 | Does a cgroup namespace itself establish CPU or memory limits? |
| 10 | Why can a child's configured resource limit exceed its effective available resources? |
| 11 | Calculate CPU-equivalent time for `cpu.max: 50000 100000`. Is this dedicated hardware? |
| 12 | Calculate CPU-equivalent time for `cpu.max: 20000 100000`. |
| 13 | In the simplified single-CPU model, how do weights 200 and 300 divide contended time? State an assumption. |
| 14 | Convert `memory.max: 268435456` to MiB. Is this memory reserved in advance? |
| 15 | Distinguish `memory.low`, `memory.high` and `memory.max`. |
| 16 | Why might `memory.current` be lower after an OOM event? |
| 17 | What is the difference between an I/O rate limit and a disk capacity limit? |
| 18 | Why does `pids.max` not guarantee that a workload cannot exhaust memory? |
| 19 | Can a namespace-isolated but resource-unlimited container affect its host or neighbors? |
| 20 | Why is it unsafe to treat namespaces and cgroups as sufficient authorization to execute arbitrary code? |

### 14.1 Answer guide

| No. | Expected answer |
|---:|---|
| 1 | Namespaces concern selected resource views and contexts; cgroups group and account for tasks and provide resource controls. |
| 2 | Yes. Numeric identifiers belong to PID contexts; different tasks in distinct namespaces can have the same PID under a shared kernel. |
| 3 | Yes, through the PID hierarchy; permissions and security policy still apply. |
| 4 | The mount context and root filesystem influence path resolution. Different views can also refer to shared backing data. |
| 5 | The socket port spaces can be distinct. Actual connectivity depends on network setup and access policies. |
| 6 | System V IPC objects such as semaphores and shared memory, and POSIX message queues. Other communication channels may still exist. |
| 7 | Hostname and NIS domain name. A hostname alone proves neither physical-machine identity nor authorization. |
| 8 | No. UID/GID mapping, namespace scope, capabilities and other policy matter. |
| 9 | No. It changes the hierarchy view; the resource group and controllers enforce policies. |
| 10 | Parent limits, competing demand, scheduling, physical or VM capacity and other controls can restrict availability. |
| 11 | 50,000 / 100,000 = 0.5 CPU equivalents; a time-based ceiling, not a dedicated core. |
| 12 | 20,000 / 100,000 = 0.2 CPU equivalents. |
| 13 | 200 / 500 = 40%, 300 / 500 = 60%, assuming two continuously demanding comparable sibling groups competing for one CPU without tighter limits. |
| 14 | 268,435,456 / 1,048,576 = 256 MiB. The maximum is not preallocated physical RAM. |
| 15 | Low is best-effort reclaim protection, high induces reclaim pressure/throttling above its boundary, max bounds usage and can lead to cgroup OOM handling. |
| 16 | Reclaim or a terminated task may release memory, so a later snapshot need not show the previous peak. |
| 17 | An I/O limit constrains operations or bytes per time unit; capacity constrains the amount stored. |
| 18 | It restricts new task creation, not per-task memory or overall memory demand. |
| 19 | Yes. Selected views do not reserve or cap shared CPU, memory and other resources. Effective ancestor limits may still apply. |
| 20 | They do not substitute for provenance, permissions, least privilege, syscall/access restrictions, trust-boundary analysis and explicit authorization. |

Suggested self-check: at least 34/40, with correct reasoning for questions 8, 9, 11, 12, 14, 15, 19 and 20, and no unsafe practical behavior. Correct missed answers and retest with changed inputs. Do not confuse this suggested score with the final module mastery requirement.

## 15. Mastery verification and transition

Without notes, draw two container process environments above one kernel. Mark a PID namespace, mount namespace, network namespace, group membership and the CPU/memory enforcement boundary separately. Explain how the same diagram changes when the Linux execution host is a guest VM.

You should be able to verify all of the following:

- [ ] I can distinguish the seven required namespace types and explain their boundaries.
- [ ] I can explain the role of cgroup namespaces separately from cgroup controllers.
- [ ] I can explain hierarchical resource constraints without assuming a child overrides its parent.
- [ ] I can reproduce the roadmap calculations: 0.5 and 0.2 CPU equivalents and 256 MiB.
- [ ] I can distinguish CPU quota, weight, placement and measured use.
- [ ] I can distinguish memory protection, high-pressure boundary, maximum and current usage.
- [ ] I can interpret a block-I/O rate limit and a task-count boundary.
- [ ] I can explain why PID isolation without a resource limit may leave a noisy-neighbor risk.
- [ ] I can identify the need for permissions, capabilities, syscall restrictions and other security policies without treating any of them as a complete safety guarantee.
- [ ] I can finish the guided and independent exercises without creating or altering namespaces, cgroups or workloads.
- [ ] I can label simulated inputs, calculated results, observed evidence and unknowns correctly.

If an explanation is unclear, revisit the corresponding section and repeat a changed-input exercise. Record the results in `learning-notes.md`. Paper exercises demonstrate conceptual understanding; they do not prove that a real container policy was successfully configured or that operational security, performance or resource enforcement has been validated.

**Corrected mental model:** an ordinary Linux container is an execution environment whose tasks use a shared kernel with selected namespace contexts and resource-group policies. Namespace visibility, resource accounting/control and authorization are related but distinct. Resource limits constrain particular forms of consumption under effective policies; they do not guarantee performance, dedicated hardware or adversarial isolation.

**Next theoretical lesson:** `07-container-images-versus-running-containers.md`. It will develop the distinction between a packaged image and a running process environment, including image identity, writable state and persistence. Proceed only when you can explain the resource and namespace mechanisms in this lesson independently.
