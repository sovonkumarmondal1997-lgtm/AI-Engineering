# Guided laboratory — Compare local VM, container and remote compute options

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C03-Operating Systems, Runtimes and Virtualization/`  
**Module:** `15-Virtualization-Containers-and-Cloud-Compute-Foundations/`  
**Location:** `Labs/01-compare-local-vm-container-and-remote-compute-options-guided-lab.md`  
**Learning mode:** Guided, paper-first investigation; optional authorized read-only observations  
**Suggested duration:** 60–90 minutes, excluding prerequisite revision

## 1. Laboratory objective

An engineering team needs to run software but has limited local computing resources and no permission to spend money on cloud infrastructure. Its options include a local virtual machine (VM), a local Linux container and a remote compute instance. Your task is to decide which option could meet each workload's requirements, explain its execution and trust boundaries, calculate its resource demand, and reject options that fail mandatory checks.

This is a **comparison and decision laboratory**, not a deployment laboratory. You will not launch a VM, run a container, connect to a remote server, allocate a cloud resource or measure live workload performance. The essential practical skill here is making a reproducible, evidence-based engineering decision before committing resources.

### 1.1 Learning outcomes

By the end, you should be able to:

- Identify the physical host, guest OS, guest kernel, shared execution-host kernel, virtualization layer and container runtime in an architecture diagram.
- Trace CPU, memory, storage and network paths for each option, including an optional desktop-managed VM backend.
- Distinguish configured capacity, observed utilization, estimated overhead and actual performance.
- Calculate memory and disk admission with protected host reserves and consistent units.
- Match OS, instruction-set architecture (ISA), kernel and accelerator requirements to candidate environments.
- Interpret synthetic namespace and cgroup v2 records without confusing resource control with a security guarantee.
- Explain the image, writable container layer and persistent-storage lifecycles.
- Separate SSH server identity verification, client authentication and authorization.
- Estimate itemized remote-compute costs, apply an uncertainty allowance and deny unauthorized expenditure.
- Identify independently billable resources, rehearse cleanup and distinguish resource-state verification from billing reconciliation.
- Produce an auditable comparison with evidence labels, rejected alternatives, assumptions and unknowns.

## 2. Prerequisites, preparation and materials

Complete the 12 theoretical lessons and the laboratory orientation in [`README.md`](README.md). Use [`../learning-notes.md`](../learning-notes.md) for private records. The core route requires only paper or an existing authorized text editor and ordinary arithmetic. A calculator is optional. No new software, downloads, credentials, administrator privileges, account sign-up or hardware purchases are required.

| Prior learning | Readiness question | Revisit if uncertain |
|---|---|---|
| Physical hosts and virtual hardware | Which physical system ultimately supplies CPU and memory to a VM? | Lesson 01 |
| Hypervisors | Does x86-64 alone establish that virtualization is available? | Lesson 02 |
| Virtual resources | Is a vCPU necessarily a dedicated physical core? | Lesson 03 |
| Emulation | Can ordinary same-ISA acceleration alone run a foreign instruction set? | Lesson 04 |
| Containers | Which kernel services a native Linux container's system calls? | Lesson 05 |
| Namespaces and cgroups | Which mechanism controls resource consumption, and which changes resource views? | Lesson 06 |
| Images and containers | What happens to a container-specific writable layer when the container is removed? | Lesson 07 |
| WSL | Does a WSL 2 distribution boot an independent kernel for every distribution? | Lesson 08 |
| Cloud instances | Are quota, regional capacity and price the same check? | Lesson 09 |
| Bare metal | Can a dedicated physical host still run VMs? | Lesson 10 |
| SSH | What must happen if an offered host fingerprint differs from the trusted one? | Lesson 11 |
| Billing | Does stopping a VM automatically remove all remaining charges? | Lesson 12 |

**Readiness answers:** physical host; no; no; no; the Linux kernel of its execution host; cgroups control/account for resources while namespaces partition selected views; the ordinary writable layer is discarded with removal; no, ordinary WSL 2 distributions share a managed Linux kernel; no; yes; stop and verify independently with the authorized owner; no.

If any answer is unclear, revisit the specified lesson and explain the mechanism before proceeding. Do not substitute a live installation for prerequisite review.

### 2.1 Route and time allocation

| Phase | Task | Suggested minutes |
|---|---|---:|
| A | Scope, host card and optional observation | 10 |
| B | Environment cards and resource admission | 15 |
| C | Architecture and workload matching | 20 |
| D | Isolation and storage-state interpretation | 10 |
| E | SSH, financial admission and mock teardown | 20 |
| F | Evidence review and exit | 10 |

Total: approximately 85 minutes. Stop and resume the paper activity if more study is needed. The estimate is not a deadline or mastery requirement.

### 2.2 Mandatory safety admission

Copy this scope record to your private notes before starting. The defaults are deliberate restrictions, not suggestions to configure a machine.

```text
Lab scope: paper simulation; optional existing authorized local read-only views
Owner: learner / explicitly authorized device owner (use neutral label)
Actual cloud spending authorization: 0 CU; no billable operation allowed
Allowed changes: private learning notes only; no system configuration changes
Network: no new lab connections to remote services or servers
Allowed optional tools: already installed and already available, authorized local views
Prohibited: new VM/container/image, daemon access, live SSH, cloud account access,
            privileged operations, new installation, firmware or network changes
Stop contact: authorized device/resource owner (do not record personal details)
Selected route: __________________
Safety prerequisites satisfied? __________________
Date: __________________
```

- [ ] I own or have explicit permission to use the device for the selected activity; otherwise I will use paper only.
- [ ] I will not start a stopped VM, WSL distribution or container just to obtain evidence.
- [ ] I will not query Docker, including a context that appears local. A client may target a remote daemon or be overridden by configuration.
- [ ] I will not download images, create mounts, expose ports, generate SSH keys, change cgroups or test isolation using untrusted code.
- [ ] I will not use an employer-managed or shared system for optional observation, escalate privilege, accept unexpected prompts or alter security controls.
- [ ] I will stop any optional observation if the environment is unknown, under pressure, denied by permissions or displaying sensitive information.
- [ ] I will not access a cloud account, create resources, change budgets, or stop/delete/release any existing resource.
- [ ] I will not retain hostnames, IP addresses, device IDs, usernames, credentials, private logs, account identifiers or identifying screenshots.

If any optional observation fails admission, mark it **Unknown/blocked**, state the reason without sensitive details, and continue on paper. If an unexpected change or expense occurs, stop the affected activity, inform the authorized owner and preserve a minimal sanitized record. Do not perform unauthorized cleanup. A safety exception cannot be erased by a successful calculation.

Public documentation may be studied separately through an already approved ordinary browsing environment. No login or live API request is required. If browsing is unavailable or not authorized, use the supplied concept summaries and mark personal documentation review deferred; the core exercise remains offline.

### 2.3 Evidence conventions

| Evidence class | Use in this lab |
|---|---|
| Simulated | Supplied host/workload cards, invented fingerprints and fictional resource states |
| Calculated | Arithmetic derived from declared inputs; specify when those inputs are synthetic |
| Documented | A technical fact you have actually checked in an authoritative document |
| Observed | A sanitized aggregate you personally inspected in an authorized existing environment |
| Unknown/blocked | A missing, unverified or unauthorized observation |

The supplied provider summaries are study material, not evidence that you personally opened the relevant documentation. An expected output is not an observed result. No case in this lab measures throughput, latency, security strength, actual CPU consumption or actual cloud charges.

Use neutral evidence identifiers A01, B01, C01 and so forth. Keep all records private; do not add mandatory files to the original project tree.

## 3. Phase A — Build the baseline host inventory

**Purpose:** Establish a common, reproducible input set before comparing alternatives.

### A1. Record the supplied host card

Copy these exact values even if your computer is different. They are the common planning fixture for every later calculation.

| Attribute | Synthetic baseline |
|---|---|
| ISA | x86-64 |
| Logical processors | 8 |
| Usable RAM | 16 GiB |
| Free disk | 80 GiB |
| Protected host RAM reserve | 8 GiB |
| Protected free-disk reserve | 30 GiB |
| GPU | No usable accelerator assumed |
| Network | No new inbound/outbound connections authorized |
| Cloud spending authorization | 0 CU |

`CU` means fictional currency units. It is not a real price, currency conversion, account credit or spending permission.

Calculate the amount available to plan new local workloads, while protecting the host:

```text
RAM planning envelope  = 16 GiB - 8 GiB  = 8 GiB
Disk planning envelope = 80 GiB - 30 GiB = 50 GiB
```

These are limits in the supplied planning model, not readings of real available RAM or guarantees that a workload fits. The 80 GiB is already free disk, not total disk size. Do not subtract used storage a second time. The 8 GiB host RAM reserve is intended to cover host needs and headroom; it is not an extra resource that can be assigned to a guest.

Eight logical processors do not imply eight physical cores, eight dedicated vCPUs or a measured CPU throughput. The fixture supplies no physical-core topology or current CPU load. Keep these unknown.

### A2. Identify unknowns rather than changing settings

| Eligibility question | Status from the supplied card | Evidence needed in a later authorized investigation |
|---|---|---|
| Does the processor support required virtualization extensions? | Unknown | Verified CPU model and feature specification |
| Are VT-x or AMD-V enabled and usable? | Unknown | Authorized platform capability information |
| Does the OS edition support the intended hypervisor? | Unknown | Exact OS edition/version and compatibility documentation |
| Is an approved hypervisor or native container engine available? | Unknown | Owner-confirmed existing environment |
| Is nested virtualization required and exposed? | Unknown | Outer hypervisor and guest feature support |
| Is sufficient capacity available during actual execution? | Unknown | Authorized measurements in the correct execution context |
| Can a real cloud request be submitted? | Not authorized | Separate explicit approval and all eligibility checks |

An x86-64 instruction set is not evidence that hardware virtualization is enabled. No firmware inspection, BIOS/UEFI modifications, new installations or feature activation are necessary for this exercise.

### A3. Optional read-only observation (skip by default)

The synthetic card remains the baseline. If you choose an optional authorized observation, keep the actual data in a separate record and never replace a fixture value with it. An unavailable tool is a legitimate blocked observation, not a reason to install it.

| Existing environment | Optional observation | Correct interpretation and limits |
|---|---|---|
| Windows | Settings > System > About; Task Manager > Performance > CPU and Memory | Architecture and aggregate capacity. Virtualization status does not prove that a particular hypervisor can run. Do not copy IDs or full screenshots. |
| Existing WSL | `wsl --list --verbose` in an already available Windows terminal, if installed and authorized | Distribution state and WSL version. Redact names; never start or convert a distribution. |
| Native Linux or already running authorized VM/WSL | `uname -srm`, `getconf _NPROCESSORS_ONLN`, `free -m`, `df -h .` if already available | Kernel/machine architecture, online logical processors, memory report and filesystem containing current directory. Reports describe the current environment; not necessarily the physical host. |
| macOS | About This Mac or Activity Monitor (Memory); `uname -m` if already available | Native system or current execution architecture, memory information. Do not retain serial numbers. |
| Existing Linux container | Only an instructor-supplied sanitized screenshot or artifact | Identify stated runtime, kernel, limits and image identifier. Do not query a daemon or start any container. Mark supplied evidence as such, not personally observed. |

For the Linux commands, use an already open local shell in the authorized private workspace. Never enter a remote shell or run a command in an unknown context. `df -h .` reports the filesystem containing the current directory, not all physical disk capacity; avoid running it where the path resides on a remote filesystem. `free -m` reports values in MiB on the usual Linux implementation and can reflect underlying memory rather than a cgroup's effective limit. The online processor count is not a CPU quota or necessarily the number available to the current process. `uname` reports the current kernel and machine information, not a full physical hardware inventory. If an expected command is unavailable or behavior differs, stop that check and mark it blocked.

**Example evidence record (not a live result):**

```text
A01 | Simulated | baseline card | 16 GiB usable RAM
A02 | Calculated (synthetic inputs) | 16 - 8 = 8 GiB planning envelope
A03 | Unknown/blocked | hardware virtualization enablement not verified
A04 | Unknown/blocked | optional live observation skipped; paper route used
```

**Checkpoint A:** Explain why 16 GiB total usable RAM is not 16 GiB available for new guests. Your answer should identify host reserve, overhead and the difference between planning inputs and actual usage.

## 4. Phase B — Compare three environment cards

**Purpose:** Calculate conservative local admission, then distinguish local resource fit from remote financial and authorization gates.

### B1. Copy the candidate configurations

All values are simulated assumptions. No candidate is currently authorized for execution by this lab.

| Card | Configuration |
|---|---|
| L-VM | x86-64 guest; 2 vCPU; 4 GiB guest RAM; 1 GiB planned virtualization overhead; 25 GiB maximum backing allocation |
| L-CTR | Trusted same-ISA Linux image (assumed for the fixture); 0.5 CPU-equivalent quota; 256 MiB RAM limit; 0.75 GiB planning overhead; 2 GiB reserved image/data space; existing supported native Linux engine assumed |
| R-VM | Remote general-purpose CPU-only VM; 2 vCPU; 4 GiB RAM; 10 GB billable storage; 2 hours; fictional 17 CU estimate before contingency |

The L-VM assumes a supported guest OS for a proposed workload, not that the hypervisor is available on your machine. The L-CTR overhead is specific to the fictional native-engine case; it is not a measured Docker overhead or a Desktop VM budget. Trust and compatibility are fixture assumptions, not proof of an actual image's provenance.

### B2. Establish the calculation method

For one local candidate at a time:

```text
Planned RAM = protected host RAM reserve + candidate RAM allowance + overhead
RAM margin = usable host RAM - planned RAM

Planned disk = protected free-disk reserve + candidate additional disk reservation
Disk margin = initial free disk - planned disk
```

A nonnegative margin passes the stated arithmetic bound only. A negative margin rejects the candidate. A zero margin leaves no extra slack beyond the reserves already included in the model and warrants careful review. Additional unaccounted-for backing files, snapshots, logs, host demand or overhead require a revised plan. For this exercise, the given disk allocations are assumed to include the relevant planned additional footprint; real disk images can have metadata, snapshots and other overhead not captured by a guest virtual disk size.

Use binary units consistently for local capacity:

```text
1 GiB = 1024 MiB
1 MiB = 1,048,576 bytes
256 MiB = 256 / 1024 GiB = 0.25 GiB
```

Remote storage is specified separately as **10 GB** (decimal) for the fictional billing meter. Do not silently substitute GiB for GB. No conversion is necessary when the meter and quantity are both in GB.

### B3. Worked example — L-VM

First attempt the arithmetic yourself, then compare.

```text
Planned RAM = 8 + 4 + 1 = 13 GiB
RAM margin  = 16 - 13   = 3 GiB
13 GiB <= 16 GiB: arithmetic pass

Planned disk = 30 + 25 = 55 GiB
Disk margin  = 80 - 55 = 25 GiB
55 GiB <= 80 GiB: arithmetic pass
```

The 4 GiB is configured guest memory and the 1 GiB is planned extra overhead. Neither value tells you measured host memory consumption. The conservative disk calculation includes the maximum planned backing allocation, not simply the initial size of a thin-provisioned image.

**Decision:** candidate on memory/disk arithmetic. Host/guest compatibility, actual hypervisor availability, measured CPU and I/O performance, trust and permission to execute remain unverified. The two vCPUs are scheduled execution contexts, not an entitlement to two exclusive physical cores.

### B4. Worked example — L-CTR

```text
RAM allowance = 256 MiB / 1024 = 0.25 GiB
Planned RAM   = 8 + 0.25 + 0.75 = 9 GiB
RAM margin    = 16 - 9 = 7 GiB
9 GiB <= 16 GiB: arithmetic pass

Planned disk = 30 + 2 = 32 GiB
Disk margin  = 80 - 32 = 48 GiB
32 GiB <= 80 GiB: arithmetic pass
```

The 0.5 CPU-equivalent quota is a bandwidth limit, not an extra 0.5 physical processor. The 256 MiB memory limit constrains the cgroup's accounted memory and is not necessarily identical to the application's own heap or resident-memory metric. Application peak memory below the configured limit is a preliminary fit indication only.

**Decision:** candidate for compatible, trusted Linux user-space workloads on the assumed native Linux engine. If using a desktop-managed Linux VM (for example, Docker Desktop on a non-Linux desktop host), its additional memory/disk requirements are not included in this native-engine card. Account for the managed VM and its overhead at the correct boundary without double-counting container allocations already inside its RAM budget. Unknown overhead means no final admission for that variant.

### B5. R-VM — different resource boundary

The remote VM's 4 GiB is supplied by remote infrastructure. It does not consume 4 GiB of local RAM merely because a client accesses it. Local client/network overhead would still need to fit if actual access were approved. Remote RAM, CPU, accelerator and disk capacity must be compared with the remote workload's needs, not added to the local host's reserve calculation.

| Gate | R-VM status |
|---|---|
| General-purpose CPU configuration | Technically plausible for some CPU workloads, subject to compatibility |
| Region, zone, actual provider capacity | Unknown |
| Account quota and network authorization | Unknown quota; no lab connection authorized |
| Price, taxes, ancillary charges | Fictional estimate only; actual costs unknown |
| Spending permission | 0 CU; denied |
| Provisioning | Prohibited |

**Decision:** remote candidate may be conceptually plausible, but financial and access admission fail. Do not open an account or launch anything.

### B6. Comparison worksheet and simultaneous workload caution

| Card | RAM bound | Disk bound | CPU interpretation | Current conclusion |
|---|---|---|---|---|
| L-VM | 13/16 GiB; 3 GiB margin | 55/80 GiB; 25 GiB margin | 2 vCPUs; scheduling and contention unknown | Candidate only |
| L-CTR | 9/16 GiB; 7 GiB margin | 32/80 GiB; 48 GiB margin | 0.5 CPU-equivalent quota; not dedicated | Candidate only |
| R-VM | Remote 4 GiB; separate from local host | Remote 10 GB billed storage | Remote 2 vCPUs; performance unknown | Actual access and spending denied |

Do not run all three candidates simultaneously. As a **paper-only extension**, suppose L-VM and L-CTR run together under exactly the native-engine assumptions, with no overlapping overhead except the host reserve:

```text
Planned RAM = 8 + (4 + 1) + (0.25 + 0.75) = 14 GiB
RAM margin  = 16 - 14 = 2 GiB
Planned disk = 30 + 25 + 2 = 57 GiB
Disk margin  = 80 - 57 = 23 GiB
```

Both arithmetic bounds pass, but there is no CPU or I/O contention evidence. Do not add the two vCPUs and the 0.5 CPU quota as if they were 2.5 guaranteed exclusive cores. If multiple containers share a managed desktop/WSL VM, plan its host-level resources once, then check internal guest and cgroup limits separately. The example grants no new execution authorization.

**Checkpoint B:** If an otherwise identical L-VM needs 60 GiB of additional backing storage, the conservative disk bound becomes 30 + 60 = 90 GiB, exceeding 80 GiB by 10 GiB. Reject that variant even if its current thin image is small.

## 5. Phase C — Trace architecture and match workloads

**Purpose:** Use architecture and mandatory workload requirements to choose a candidate, not merely the smallest memory allocation.

### C1. Draw three architecture sketches

Draw these yourself before checking the illustrations. Arrows show logical relationships and example execution paths, not a universal physical layout or complete security boundary.

**Local full VM (L-VM):**

```text
                 Physical host
+-------------------------------------------------+
| Host management and device services             |
|      +------------------------------------+     |
|      | Guest application                  |     |
|      |      | system calls                |     |
|      | Guest OS kernel                    |     |
|      | vCPU / guest RAM / vDisk / vNIC     |     |
|      +----------------+-------------------+     |
|       Virtualization layer and host-side I/O    |
|       Physical CPU / RAM / storage / NIC        |
+-------------------------------------------------+
```

Trace a guest application instruction through a guest vCPU to scheduled physical CPU execution. Trace a memory access through guest address translation and the virtualization memory mapping. For a file read, trace guest filesystem and virtual storage requests to host backing storage. A virtual NIC can connect to host-side virtual networking; no network path is authorized for this lab. The guest kernel mediates guest process access, while virtualization and host-side services control the guest's access to host resources. Actual hardware assistance, device implementation and management-layer placement depend on the platform.

**Local native Linux container (L-CTR):**

```text
                  Physical Linux host
+-------------------------------------------------+
| Container runtime prepares process environment  |
| +-------------------+   +-------------------+  |
| | App A + userspace |   | App B + userspace |  |
| | Namespaces/limits |   | Namespaces/limits |  |
| +---------+---------+   +---------+---------+  |
|           +----- system calls ----+             |
|                 Shared Linux kernel             |
|                 Physical resources              |
+-------------------------------------------------+
```

The runtime prepares the environment; the kernel enforces supported resource and access controls. Application instructions execute on host CPU resources; the kernel manages process memory, filesystem operations and networking. Namespace views may differ without duplicating the kernel. Cgroups constrain or account for use. Filesystem permissions, capabilities and security policies also matter. The two containers do not automatically have two independent kernels.

If the execution host is a managed Linux VM, draw an additional layer:

```text
Desktop physical hardware / virtualization infrastructure
    -> managed Linux VM
       -> Linux kernel
          -> container process environments
```

This is a conceptual desktop Linux-container model. The Windows or macOS kernel is not the kernel servicing those Linux system calls. A native Windows container or a different isolation backend requires a different diagram. WSL 2 can provide a managed Linux environment; ordinary WSL 2 distributions do not each boot a separate kernel.

**Remote compute (R-VM):**

```text
LOCAL                         REMOTE (fictional)
Client application            SSH server / authorized user process
      |                                  |
      +--- verified SSH transport -------+  (not performed)
                                         |
                                     Guest kernel
                                         |
                               vCPU / RAM / disk / NIC
                                         |
                               Provider virtualization
                                         |
                               Provider physical resources

Separate management path: authorized control plane -> resource lifecycle
Separate financial path: usage meters -> cost reports -> reconciliation
```

The remote application's compute and storage activity occurs remotely. SSH is an access channel, not a transfer of remote RAM into the local host. The guest kernel controls local-to-guest permissions; the provider controls relevant infrastructure allocation and isolation. Account policies, SSH server identity, user authentication and authorization are separate checks. The provider's control plane is not the same as an SSH session, and closing an SSH session is not an instruction to stop or delete a VM.

### C2. Workload cards — solve before revealing the worked decisions

| Workload | Mandatory requirements (simulated) |
|---|---|
| W1 — Linux CLI utility | Same ISA as the fixture, ordinary supported Linux libraries, hypothetical peak application memory 128 MiB, no kernel change, no network |
| W2 — OS/kernel compatibility test | A separate supported guest kernel; no network |
| W3 — GPU training | At least 16 GiB device memory and 32 GiB host/system RAM for the workload's execution environment |

The 128 MiB figure is a supplied hypothetical fixture measurement, not an actual measurement performed by you. W2 does not specify detailed resource needs: a local VM is a candidate only if the workload, guest OS and overhead fit its allocation. W3's device memory and host RAM are different resources; do not add them together as interchangeable memory.

For each workload, answer in this order:

1. What kernel, operating system, ISA and devices are required?
2. Which architecture can expose those resources or interfaces?
3. Does the candidate pass its relevant capacity checks?
4. Which entity enforces resource and access boundaries?
5. Which permissions, compatibility checks or cost checks remain missing?
6. What is one assumption that would invalidate the candidate?

Use the following matrix for your own first attempt, then compare with C3.

| Workload | L-VM | L-CTR | R-VM | Preferred conceptual candidate / rejection reason |
|---|---|---|---|---|
| W1 | ... | ... | ... | ... |
| W2 | ... | ... | ... | ... |
| W3 | ... | ... | ... | ... |

### C3. Worked workload decisions

**W1 — same-ISA Linux CLI utility.** The native Linux container is a reasonable candidate under the assumed trusted image and compatible runtime. Its configured 256 MiB limit exceeds the hypothetical 128 MiB application peak by 128 MiB. That difference is not a guaranteed usable memory margin: other memory charged to the cgroup, dependencies and peak variation must be considered. The fixture's native-engine allocation also passes the host budget. The VM could be an alternative if its guest OS and resources fit; it has greater assumed resource overhead in this specific scenario. The remote option is not needed and is denied actual financial/access admission. Invalidating condition: a foreign-ISA image without a supported execution mechanism, an unsupported library/kernel interface or an untrusted image. No actual image is selected or downloaded.

**W2 — separate kernel test.** A full VM is a suitable architectural candidate because it has its own guest kernel. An ordinary native Linux container fails the separate-kernel requirement even if its application has a separate filesystem and PID view. The L-VM's memory and disk planning bounds pass, but the guest OS's actual requirements and virtualization support remain unknown. R-VM could offer a separate guest kernel in principle, but actual access and spending are denied. Invalidating condition: the intended guest kernel requires unavailable CPU features, devices or more resources than the candidate provides.

**W3 — GPU training.** Reject L-VM and L-CTR: the fixture has no usable accelerator and only 16 GiB total usable host RAM before reserves, below the 32 GiB requirement. Reject the CPU-only R-VM: 4 GiB RAM and no specified GPU are insufficient. A larger accelerator-oriented remote instance might satisfy requirements after compatibility and price verification, but none is authorized, available or priced in the exercise. Record **no executable candidate**. Do not treat a nominal 16 GiB GPU as proof of enough usable memory for an unspecified model or workload. Invalidating condition for any future candidate: inadequate device memory, unsupported drivers/runtime or missing financial approval.

| Workload | L-VM | L-CTR | R-VM | Result |
|---|---|---|---|---|
| W1 | Possible, conditional | Preferred candidate, conditional | Denied; unnecessary here | L-CTR conceptually preferred |
| W2 | Preferred candidate, conditional | Reject: shared kernel | Denied even if kernel could fit | L-VM conceptually preferred |
| W3 | Reject: GPU and RAM | Reject: GPU and RAM | Reject: GPU/RAM; spend denied | No executable candidate |

These are workload-specific decisions, not universal rankings of VMs and containers. No candidate may be started in this exercise. For each row, attach your architecture sketch and one invalidating assumption. Record whether the gate is rejected, provisionally satisfied, unknown or not applicable.

## 6. Phase D — Interpret isolation and storage without execution

### D1. Examine the supplied namespace/cgroup record

**Evidence class: Simulated.** This is a compact teaching record, not the literal output of a command or a complete container inspection. Assume the two process views are isolated Linux namespace views. Interpret the cgroup settings as the configuration of the example L-CTR resource group; the record does not specify whether both views belong to that group.

```text
process-view A: PID 1; mount root A; network namespace A
process-view B: PID 1; mount root B; network namespace B
cpu.max: 50000 100000
memory.max: 268435456
```

Write answers before reading the interpretations:

- How can two processes each appear as PID 1?
- Does a different mount root mean a separate physical disk?
- Does a separate network namespace guarantee that there is no connectivity?
- What is the CPU-equivalent quota? Is it exclusive ownership of a core?
- What is the memory limit in MiB? Does this prove measured usage or safe execution of arbitrary code?

### D2. Worked interpretation

PID namespaces can give processes different numbering views. The first process in each of two PID namespaces can appear as PID 1 inside its own namespace. This does not establish independent kernels. Mount namespaces can expose different mount trees and roots without requiring independent physical disks. A network namespace can provide its own network-stack view, but connections can still exist through intentionally configured interfaces and policies. No network isolation test is performed.

For cgroup v2, interpret the two `cpu.max` values as a quota and period in microseconds, assuming the relevant controller applies and no additional burst allowance is configured:

```text
CPU-equivalent quota = 50,000 us / 100,000 us = 0.5
Period = 100 ms; quota = 50 ms of aggregate CPU time per period
```

The allowance is an aggregate bandwidth limit for the group, not half of each core or a dedicated core reservation. Scheduler behavior, concurrent tasks, parent limits and other configuration can affect effective execution. CPU weight, measured CPU usage and CPU quota are different quantities. A workload can be throttled after consuming its allowance.

For memory:

```text
memory.max = 268,435,456 bytes
1 MiB = 1,048,576 bytes
268,435,456 / 1,048,576 = 256 MiB = 0.25 GiB
```

This is the configured cgroup memory hard limit, not the current memory usage or a guarantee that every allocation succeeds. Reclaim may occur and, if memory cannot be reduced sufficiently, cgroup out-of-memory handling may occur. The kernel can temporarily exceed the limit under some conditions; swap and ancestor limits also affect effective behavior. Do not deliberately trigger memory pressure.

| Claim | Supported by supplied record? |
|---|---|
| Two separate PID views are represented | Yes, as a synthetic example |
| Two different physical machines or kernels exist | No |
| CPU bandwidth configuration corresponds to 0.5 CPU equivalent | Yes, by calculation under stated assumptions |
| Current CPU usage is 50% | No |
| Current RAM use is 256 MiB | No |
| A container is safe for any untrusted program | No |

Security requires an appropriate threat model and additional safeguards. Namespaces and cgroups alone do not establish complete protection. Do not test malicious software, mount host resources or alter privileges.

### D3. Draw image layers and persistent storage

A container starts from an image containing filesystem content and configuration. In a common layered runtime, a container-specific writable layer sits above read-only image layers. A separately managed volume can provide storage with its own lifecycle.

```text
 Container A process              Container B process
         |                                |
  Writable layer A                 Writable layer B
         +----------- shared image -------+
                         |
                   backing storage

  Container A -> separately managed volume V
                 (separate lifecycle)
```

On paper, assign `temporary-report.txt` to writable layer A and `retained-result.txt` to volume V. Assume a normal container removal, no automatic volume removal, no external cleanup and no other changes.

| Event | Temporary report | Retained result |
|---|---|---|
| Stop A | Normally remains in A's writable layer | Remains in V |
| Start the same stopped A | Normally available again | Available if V is mounted appropriately |
| Remove A | A's writable layer is discarded | V persists under the stated assumptions |
| Create new B from the same image | Does not inherit A's writable report | Can access V only if deliberately configured and authorized |

An image tag may change, and a digest identifies content but does not alone establish trusted provenance. A volume is not automatically a backup. Record these predictions as **Simulated**, not actual filesystem observations. The volume is a conceptual object only: no actual mounts, container creation, image pull or deletion is performed.

## 7. Phase E — SSH trust, financial admission and mock teardown

### E1. Rehearse SSH identity checks on paper

Draw the client/server diagram and label two different identities. The server proves its identity using a host key; the client compares the relevant fingerprint against trusted information acquired independently from the authorized owner. In public-key user authentication, the client proves possession of its private key with a signature. The server checks the authorized public key for the account. The private key is not transmitted to the server. Successful authentication does not override account authorization or least privilege.

```text
Client                      Server
  |<-- host-key proof ---------|
  | verify against trusted     |
  | independent fingerprint    |
  |-- user-auth signature ---->|
  |                 verify user key / account policy
  |<-- session only if allowed-|
```

The transport is encrypted and integrity protected after the relevant SSH key exchange; encryption without trustworthy server identity is not sufficient to establish you reached the intended server.

**Synthetic mismatch exercise:**

```text
Trusted expected fingerprint: SHA256:DEMO-A
Offered fingerprint:          SHA256:DEMO-B
```

These are intentionally invalid example fingerprint strings, not actual cryptographic values. They do not match. **Stop.** Do not accept the offered key, ignore the warning, edit trust records or disable host checking. Ask the authorized owner to establish the correct host identity via a trusted independent channel; a legitimate key rotation is possible but not assumed. In this lab even a matching fingerprint would not grant permission to make a live connection. Record `Simulated — identity check failed; access denied; no connection made`.

### E2. Calculate remote cost and financial exposure

Use the exact fictional rate card from Lesson 12. These values are not provider quotes, actual metering units for a particular product or a promise of a spending cap.

| Meter | Fictional rate | Quantity | Calculated charge |
|---|---:|---:|---:|
| Compute | 5 CU/hour | 2 hours | 10 CU |
| Storage | 0.20 CU/GB-day | 10 GB for 1 day | 2 CU |
| Egress | 1 CU/GB | 3 GB | 3 CU |
| Ancillary | 2 CU total | One assumed charge | 2 CU |
| **Subtotal** | | | **17 CU** |

The compute job lasts 2 hours, but the storage example assumes a separate 1-day billing duration. Do not multiply the storage line by the compute duration. The egress quantity is a fictional chargeable transfer, not permission to transfer data.

```text
Subtotal = (5 x 2) + (0.20 x 10 x 1) + (1 x 3) + 2
         = 10 + 2 + 3 + 2 = 17 CU
Uncertainty allowance = 17 x 0.25 = 4.25 CU
Planning exposure = 17 + 4.25 = 21.25 CU
```

The allowance is not a provider-enforced maximum, nor does it make unknown liability acceptable. A later actual plan would require current region-specific rates, service minimums, runtime and cleanup duration, expected and bounded transfer, storage retention, licenses, taxes, commitments and other applicable meters. Do not double-count a GPU if its cost is already bundled into compute. The fictional R-VM is CPU-only.

### E3. Apply three separate spending scenarios

| Scenario | Planning exposure | Arithmetic decision | Actual lab decision |
|---|---:|---|---|
| Actual authorization: 0 CU | 21.25 CU | Deny; exceeds by 21.25 CU | Denied |
| Hypothetical ceiling: 20 CU | 21.25 CU | Deny; exceeds by 1.25 CU | Denied; not real authorization |
| Hypothetical ceiling: 25 CU | 21.25 CU | Pass arithmetic; 3.75 CU margin | Denied; no actual approval, eligibility or bounded liability established |

A cloud quota restricts a resource count, capacity or request rate within a defined scope; it does not establish available physical capacity or a monetary ceiling. A budget alert normally notifies based on reported or forecast spend. Specialized enforcement mechanisms may exist, but their scope, timing, exclusions and residual charges must be established. An alert is not a universal immediate shutdown switch. Actual cloud authorization remains zero for every scenario.

**Fail-closed decision rule:** if owner approval, eligibility, workload fit, region/capacity, security, known financial exposure, teardown or verification is missing, decline provisioning and record the missing condition. Never choose a paid resource because a fictional arithmetic check passed.

### E4. Review provider lifecycle semantics

Before completing the mock ledger, compare the official lifecycle descriptions of AWS EC2, Azure Virtual Machines and Google Compute Engine. If you cannot consult current public documentation safely, use this summary and mark the personal review deferred. Do not sign in or perform a provider operation. Record document titles and consultation dates in your private evidence journal if you actually review them.

| Provider | Conceptual lifecycle comparison | What remains to verify |
|---|---|---|
| AWS EC2 | An ordinary EBS-backed instance in the stopped state no longer accrues ordinary instance usage charges, but EBS volumes and separately charged addresses may remain. Termination is distinct from stop. | Disk deletion settings, snapshots, address allocations, remaining commitments and other meters |
| Azure Virtual Machines | Stopped (Allocated) retains allocated compute and is billed for compute. Stopped (Deallocated) releases that allocation and ordinarily ends VM compute usage charges, not necessarily disk or address costs. | Exact power state, attached disks, addresses, service or commitment charges |
| Google Compute Engine | A stopped instance can be in `TERMINATED` state while the instance resource and attached disks still exist. Suspended state can preserve memory/device state using billable storage. | Attached resources, deletion policies, static address status, retained data and billing meters |

Provider labels are not interchangeable. Never interpret a stopped or deallocated state as proof of complete cleanup. A deleted instance does not establish that every other resource was released. Billing reports can lag, and earlier incurred charges or contractual commitments may remain after resources are removed.

### E5. Build the mock teardown ledger

Assume a fictional resource owner TEAM-LAB and a hypothetical R-VM deployment plan. Nothing was created. The ledger rehearses the desired end state **if a later, separately authorized exercise had provisioned these objects**. It is not a checklist of commands to execute on real resources. The baseline 17 CU subtotal contains no separately quantified snapshot or static address charge; therefore the additional examples below are potential meters, not free resources or additional known costs. Unknown actual liability denies admission.

| Resource | Fictional owner | Estimated charge or meter | Desired final state in hypothetical cleanup | Retention reason | Verification required in a later authorized exercise |
|---|---|---|---|---|---|
| R-VM-01, compute | TEAM-LAB | 10 CU in base example | Deleted when no longer required, with owner approval | None assumed | Inventory/state, final usage interval and any commitment |
| R-DISK-01, persistent disk | TEAM-LAB | 2 CU for assumed 1 day | Released if no approved retention need | None assumed; preserve required data first | Confirm disk state separately, storage meter and retention policy |
| R-SNAP-01, possible snapshot | TEAM-LAB | Unknown; size/time or applicable meter | Not created by base plan; if present, retain only with approval or arrange authorized release | Unknown until owner verifies | Snapshot inventory, dependencies, retention and accrued storage |
| R-IP-01, possible static address | TEAM-LAB | Unknown; allocation/use meter | Not created by base plan; if present, verify release approval | None assumed | Address allocation status and independent address charges |
| R-EGRESS-01, transfer | TEAM-LAB | 3 CU in base example | No further unauthorized transfer | Past usage cannot be undone | Final chargeable data volume and delayed reporting |
| R-ANC-01, ancillary | TEAM-LAB | 2 CU assumed; actual components unknown | Individually identify and close approved temporary items | Depends on component | Confirm logging, licenses, support or other service meters as applicable |

A snapshot, disk or address may belong to another service or a shared dependency; do not remove it merely because it appears near a stopped instance. A retention reason must identify the owner, approved purpose, expiration or review date and associated costs. In a real investigation an unknown owner or dependency blocks deletion and requires escalation.

### E6. Rehearse reconciliation

Use the following three fictional states; identify why each is incomplete.

| Simulated observation | Interpretation and required next check |
|---|---|
| Compute stopped, persistent disk still allocated | Compute state alone does not resolve storage cost. Verify disk owner, retention and billing. |
| Compute absent, billing report shows prior 10 CU compute usage | Earlier charges can legitimately remain. Compare metering interval and actual lifecycle timestamps. |
| Resource inventory shows no relevant items, billing report currently zero | Not proof of final zero charges; delayed reporting, other meters or commitments remain possible. |

Your reconciliation plan must record the intended state, verified state, usage period, meter, any remaining liability, and when billing should be checked again in a separately authorized context. Never claim an actual account audit. No billing data was retrieved for this exercise.

## 8. Phase F — Assemble the evidence and exit

### F1. Create an evidence index in private notes

| Evidence ID | Required artifact | Class / limitation |
|---|---|---|
| A01–A04 | Baseline inventory, envelopes, unknowns, optional observation record | Simulated / Calculated / Unknown or Observed if permitted |
| B01–B03 | Three environment cards and capacity worksheet | Calculated (synthetic inputs); no actual utilization |
| C01–C03 | Three diagrams, workload comparison and invalidating conditions | Simulated architecture decisions |
| D01–D02 | Namespace/cgroup interpretation and storage-lifecycle sketch | Simulated + Calculated |
| E01 | SSH trust diagram and rejection | Simulated; no connection |
| E02–E03 | Rate card, allowance, three spending decisions | Calculated (fictional rates) |
| E04 | Provider lifecycle comparison | Documented only if personally verified; otherwise supplied summary |
| E05–E06 | Mock teardown ledger and reconciliation plan | Simulated; no actual provider account audit |
| F01 | Correction log, final scope confirmation and learner assessment | Actual record of your study process only |

For each evidence item record date, execution context, assumptions, formula/units (if relevant), conclusion and what the evidence does not establish. Optional observed metrics must remain separate from the fixed scenario. Do not fabricate screenshots or command transcripts.

### F2. Write a concise architecture decision record

Copy and complete the following with your own reasoning before comparing to the worked summary.

```text
Workload and hard requirements:
Candidate architecture and kernel boundary:
CPU/RAM/disk/GPU fit and assumptions:
Compatibility and authorization status:
Rejected alternatives and reasons:
Security/SSH trust boundary:
Cost exposure and actual approval:
Invalidating condition and unknowns:
Evidence IDs and cleanup status:
Final decision (candidate only / rejected / no executable candidate):
```

**Worked summary:** W1 prefers L-CTR under the native-engine assumptions; W2 prefers L-VM if guest kernel and resource needs fit; W3 has no executable candidate. Local arithmetic passes for the original cards but does not demonstrate operational fit. Remote cost is 17 CU before allowance and 21.25 CU after it; actual spending approval is zero. SSH mismatch fails identity verification. No live workload is run. No choice authorizes deployment.

### F3. Closed-book verification and answer guide

Cover the answers while solving. Recalculate rather than copying the worked arithmetic.

| No. | Question | Expected reasoning |
|---:|---|---|
| 1 | What are the available local planning envelopes? | 8 GiB RAM and 50 GiB disk after reserves. |
| 2 | Which bound does L-VM meet and by how much? | Both: 13 of 16 GiB RAM, 55 of 80 GiB disk; margins 3 and 25 GiB. |
| 3 | Which bound does L-CTR meet and by how much? | Both: 9 of 16 GiB RAM, 32 of 80 GiB disk; margins 7 and 48 GiB. |
| 4 | Do 2 vCPUs plus a 0.5 CPU quota guarantee 2.5 dedicated cores? | No; virtual processor scheduling and time-bandwidth control are different. |
| 5 | What must change in the budget for a managed desktop VM backend? | Include the additional VM requirements at the host boundary without double-counting nested allocations. |
| 6 | Why is the ordinary container rejected for W2? | A separate kernel is required; namespace separation does not create one. |
| 7 | Why is no W3 option executable? | All supplied options fail GPU/RAM needs; a larger remote option is unverified and not authorized. |
| 8 | Why can both synthetic PID views show PID 1? | PID numbering is relative to the relevant namespaces. |
| 9 | Interpret the cgroup values. | 0.5 CPU-equivalent bandwidth; 256 MiB configured memory limit, not measured usage. |
| 10 | What happens when A is removed in the stated storage fixture? | Writable report is discarded; separately managed V persists under assumptions. |
| 11 | What is the proper response to the host-key mismatch? | Stop; independently verify with the authorized owner; never bypass. |
| 12 | Is the SSH private key transmitted for public-key authentication? | No; client proves possession by signing. |
| 13 | What is the remote planning exposure? | 17 CU subtotal + 4.25 CU allowance = 21.25 CU. |
| 14 | Does the hypothetical 25 CU ceiling authorize a launch? | No; arithmetic passes only; actual authorization zero and other gates unverified. |
| 15 | Does stopping the remote VM guarantee all meters stop? | No; independent storage/address/other meters and earlier usage require checks. |
| 16 | An optional tool requests elevation. What do you do? | Stop that check, record blocked status and continue on paper. |

For an incorrect answer, record the misconception, corrected calculation or explanation and a changed-input retest in the learning journal. The correct decision is more important than forcing a positive result. Questions 11, 12, 14, 15 and 16 are mandatory safety concepts; a failure requires correction and retest before the guided conceptual gate is met.

### F4. Exit checklist and scope confirmation

- [ ] Scope and actual zero-spend authorization recorded.
- [ ] Synthetic host card and separate unknowns recorded.
- [ ] Capacity calculations reproduced without copying, including margins and unit conversions.
- [ ] Three architecture diagrams drawn with accurate kernel, device and trust boundaries.
- [ ] All three workload decisions justified, with at least one invalidating assumption per option.
- [ ] Namespace/cgroup records interpreted without overstating security or measured performance.
- [ ] Image/writable layer/persistent volume diagram and removal predictions completed.
- [ ] SSH identity mismatch rejected; client/server key roles explained.
- [ ] All three financial scenarios solved and actual zero-spend gate respected.
- [ ] Mock teardown ledger includes compute, disk, snapshot, static address and ancillary resources with ownership and verification.
- [ ] Evidence classes, unavailable optional observations and corrections recorded truthfully.
- [ ] Confirmed no new credentials, images, VMs, containers or cloud resources were created; no unauthorized action or spending occurred, or recorded and escalated an exception.

If you used only the paper route and the statement is true, use the exact cleanup record:

> No live resources created; no actual cloud cost incurred by the exercise; actual provider account balances not inspected.

Do not apply that statement to unrelated accounts, and do not use it if something unexpected occurred. For authorized read-only observations, record the scope of those observations and whether any change or expense occurred. An actual unexpected change or expense must be addressed with the owner; do not represent it as simulated.

### F5. Completion criteria

Guided conceptual criteria are met only when every required artifact is present, all arithmetic is correct after retest, the workload decisions and security/cost reasoning are defensible, and no safety veto remains. A paper-only route can meet this conceptual objective. Optional operational evidence may remain deferred; record it separately. This is not a live deployment, security test, infrastructure benchmark or proof of operational proficiency. Any stricter authoritative upstream prerequisite or practical gate still takes precedence.

Use one status: `Not started`, `In progress`, `Guided conceptual criteria met`, or `Blocked / retest required`. Do not record a pass merely because you read the answer guide. Keep the first attempt and subsequent corrections in your private notes.

## 9. Next scheduled laboratory

After you can explain all guided results and stop decisions independently, proceed to [`02-independent-practice-and-evidence.md`](02-independent-practice-and-evidence.md) when instructed. The independent exercise uses changed inputs and failure scenarios; do not reuse the guided conclusions without recalculating and reassessing the requirements. Project admission and final module mastery are separate later gates.
