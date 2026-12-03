# Lesson 03 — Virtual CPUs, Memory, Disks and Network Adapters

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C03-Operating Systems, Runtimes and Virtualization/`  
**Module:** `15-Virtualization-Containers-and-Cloud-Compute-Foundations/`  
**File:** `03-virtual-cpus-memory-disks-and-network-adapters.md`

## 1. Introduction

In Lesson 01, you learned that a virtual machine (VM) presents a computer-like environment to a guest operating system. In Lesson 02, you learned how a hypervisor and supporting software control guest execution. Now we will examine the resources that make this environment useful.

Imagine a workstation with eight logical processors, 16 GiB of usable RAM and 80 GiB of free storage. A proposed virtual machine has two virtual CPUs, 4 GiB of RAM, a virtual disk and a virtual network adapter. Where do these resources come from? Does the VM own two physical cores? Does a 60 GiB virtual disk immediately consume 60 GiB of storage? Can the guest have free memory while the physical host is under memory pressure?

The central engineering principle is that **a virtual resource is a guest-visible abstraction backed by real resources and controlled by a virtualization platform**. Its configured capacity, current consumption and delivered performance are different quantities.

This lesson teaches architectural reasoning and resource planning. You will not configure virtual switches, install virtualization software, create virtual disks, stress the host, change resource limits or provision cloud infrastructure.

## 2. Prerequisites and learning objectives

### 2.1 Recall prior knowledge

| Earlier lesson or module | Required foundation |
|---|---|
| Lesson 01 — Physical Hosts, Guests and Virtual Hardware | Physical host, guest OS, virtual machine, virtual device and backing resource |
| Lesson 02 — Hypervisors, Type 1, Type 2 and Hardware Assistance | Controlled execution, guest privilege, hypervisor responsibilities and hardware assistance |
| `04-CPU-Organization-and-Instruction-Execution` | Physical cores, hardware threads, instruction execution |
| `05-Memory-Architecture-and-Hierarchy` | RAM, addresses, capacity, latency and bandwidth |
| `06-Storage-Devices-and-Data-Persistence` | Blocks, storage capacity, random/sequential I/O, IOPS and durability |
| `07-Motherboard-Buses-Devices-and-System-Boot` | Device interfaces, drivers and boot |
| `08-Operating-Systems-and-Process-Management` | Processes, software threads and scheduling |
| `09-Operating-System-Memory-Management` | Virtual addresses, pages, address translation and paging |
| `10-Filesystems-Files-and-Data-Formats` | Filesystems, paths, files and available space |
| `13-Computer-Networks-and-Internet-Fundamentals` | MAC, IP, routing, switching, ports and NAT |

Before studying, explain in your own words what a logical processor is, why an application uses virtual memory, how a file relates to storage blocks, and why an IP address alone does not guarantee connectivity. Revisit any missing prerequisite.

### 2.2 Learning outcomes

After this lesson, you should be able to:

- Distinguish a physical core, hardware thread, vCPU and software thread.
- Explain guest scheduling and host-side scheduling without assuming a permanent one-to-one mapping.
- Trace guest virtual addresses through guest physical addresses to host physical memory.
- Distinguish configured guest RAM, actual host backing, utilization and memory pressure.
- Explain virtual disks, backing storage, thin provisioning, and the two separate filesystem capacity boundaries.
- Trace network packets from a virtual NIC through a virtual switch or other backend to their destination.
- Compare NAT, bridged and isolated networking at a conceptual level.
- Explain emulated and virtualization-aware devices without requiring implementation knowledge.
- Calculate conservative memory and disk budgets and identify why these cannot guarantee performance.
- Investigate a performance symptom using evidence and reject unsafe or unsupported conclusions.

## 3. A mental model of the four resource paths

A guest OS uses familiar abstractions: CPUs run threads, RAM stores working data, disks persist information, and a network adapter sends and receives data. The virtualization platform presents these resources and coordinates their underlying execution or I/O.

```text
                    Guest virtual machine
        +----------------------------------------+
        | Application and guest operating system |
        +----------------------------------------+
         | vCPU       | RAM       | Disk    | vNIC
         v            v           v         v
        +----------------------------------------+
        | Virtualization execution / I/O services|
        | and relevant host-side software        |
        +----------------------------------------+
         |            |           |         |
         v            v           v         v
      Processor   Physical RAM   Storage   Network path
```

The diagram is a logical model, not a universal product stack. Hardware-assisted CPU instructions can execute directly on a physical processor; data paths may use kernel services, userspace device models or hardware-assisted mechanisms. A physical network interface is not needed for every packet: communication between two guests on an isolated virtual network can remain within the host.

| Resource | Guest sees | Backing resource or mechanism | Typical configuration unit |
|---|---|---|---|
| Processor | vCPUs | Scheduled execution on host processors | Count |
| Memory | Guest RAM | Host RAM mappings and memory management | MiB, GiB |
| Storage | Virtual block device | Image file, host block device or storage service | GB, GiB |
| Network | Virtual NIC | Software network backend, switch, routing and possibly physical NIC | bit/s, packets/s, latency |

**Think of the interface and backing separately.** A guest-visible device is not proof that the guest has an exclusive physical device. A VM configuration describes what is presented or requested; actual guarantees depend on platform policy and resource availability.

## 4. Virtual CPUs (vCPUs)

### 4.1 Physical cores, logical processors and guest-visible processors

A physical core contains processor execution hardware. A hardware thread is a hardware-supported execution context. On a processor with simultaneous multithreading (SMT), a core may expose multiple logical processors that share some internal resources. An operating system generally schedules software work onto its available logical processors.

A **vCPU** is an execution context presented as a processor to a guest OS. It has guest-visible architectural state, such as registers and an instruction pointer. The guest OS schedules its software threads onto these vCPUs. The virtualization platform arranges for vCPU execution on the host's processors. Where hardware-assisted execution is supported, eligible guest instructions execute on the physical CPU under controlled conditions.

| Term | Example | Important distinction |
|---|---|---|
| Physical core | Core 0 | Physical execution hardware |
| Logical processor | LP 0 | Host-visible hardware scheduling context |
| vCPU | Guest A vCPU 0 | Guest-visible processor context |
| Software thread | Python worker thread | A schedulable stream of software work, not a physical processor |

A hypothetical four-core host with two hardware threads per core exposes eight logical processors. An eight-vCPU VM does not thereby acquire eight physical cores. SMT contexts are not equivalent to independent cores in throughput, and some hosts do not expose SMT at all. A guest may also see a virtual socket/core/thread topology that differs from the host's physical topology.

### 4.2 Two levels of scheduling

```text
Guest A application threads:  T1   T2   T3
                               |    |    |
                         guest scheduler
                               |         |
                            vCPU A0   vCPU A1
                               |         |
Guest B vCPU B0 --------------+---------+---- Host work
                                         |
                            host-side scheduling
                                         |
                          available logical processors
```

1. A guest process has a runnable thread.
2. The guest scheduler selects a vCPU for that thread.
3. The host virtualization scheduler, or host OS scheduler in an architecture that uses it, selects an eligible physical logical processor on which the vCPU can execute.
4. The processor performs the guest's eligible instructions. An intercepted event may transfer control to virtualization software, as learned in Lesson 02.
5. The vCPU may be descheduled, resumed or moved to another eligible logical processor depending on implementation and policy.

A vCPU can be idle when no guest work is runnable. A runnable vCPU can also wait because host processing resources are busy. These are different states. CPU affinity, reservations and dedicated allocation policies can change the mapping, but this lesson makes no assumption that such policies are present.

In a common KVM/QEMU implementation, userspace vCPU threads participate in Linux scheduling and use KVM execution interfaces. Hyper-V has its own scheduler models and guest processor scheduling arrangements. These examples illustrate why the general resource model should not be confused with a single vendor implementation.

### 4.3 Allocation versus CPU time and throughput

Suppose a VM has two vCPUs. During a 10-second observation window, its vCPUs receive 6 and 4 seconds of execution time respectively. In this simplified accounting example:

```text
Total delivered vCPU execution time = 6 + 4 = 10 CPU-seconds
Nominal two-vCPU time capacity      = 2 × 10 = 20 CPU-seconds
Normalized execution-time fraction = 10 / 20 × 100 = 50%
```

One CPU-second is one second of execution on a processor scheduling context. The calculated fraction is defined only for this example. Real utilization tools use differing denominators and accounting conventions. A guest-reported 50% CPU utilization does not automatically reveal how long the vCPUs waited for host scheduling. Neither CPU-seconds nor vCPU count alone specifies instructions per second or application throughput.

**Overcommitment:** a platform may permit more configured vCPUs than host logical processors. For example, three VMs each configured with four vCPUs on an eight-logical-processor host yield a simple configured ratio of 12/8 = 1.5. This ratio excludes host work and says nothing about concurrent demand. Idle guests may coexist, while simultaneously busy guests may experience scheduling delays. It is not an admission recommendation or a safe universal ratio.

### 4.4 Engineering interpretation

A VM with low observed CPU activity might be waiting on storage, memory or a network response. A busy guest might be computing efficiently, or might be repeatedly doing unnecessary work. Host-side contention can cause poor response time even when the guest's CPU count appears adequate. Investigate work demand, scheduling delay and performance together; do not immediately add vCPUs.

## 5. Virtual machine memory

### 5.1 What guest RAM represents

When a VM is configured with 4 GiB of guest RAM, the guest is presented with a memory capacity defined by the platform and configuration. It manages its own application memory, kernel allocations and caches within that environment. Some platforms support changing the visible or backed memory during operation, so configured maximum, startup allocation and currently available guest RAM can differ.

Guest RAM ultimately requires appropriate host backing. A VM also consumes resources beyond its guest memory, including virtualization bookkeeping, device buffers and management processes. The exact overhead is workload- and platform-dependent. Some memory may be allocated on demand; some may be reserved or committed in advance. Do not infer actual physical occupancy from a settings screen alone.

### 5.2 Three address spaces

Recall that an application typically uses virtual addresses rather than raw physical addresses. In a VM there is another level of address abstraction:

```text
Guest application virtual address (GVA)
                  |
      guest OS page-table mapping
                  v
Guest physical address (GPA)
                  |
      second-stage virtualization mapping
                  v
Host physical address (HPA)
                  |
                  v
          Actual physical memory
```

- GVA: the address used by guest software in its virtual address space.
- GPA: the address the guest treats as physical memory or another machine address range.
- HPA: the corresponding real host physical address when the access is mapped to RAM.

This is a simplified model of ordinary paged memory access. The guest OS establishes its page tables; the virtualization platform establishes and manages the backing mappings. CPU memory-management hardware can perform the combined translation, for example with Intel EPT or AMD NPT on supported x86 systems. Cached translations can avoid repeated page-table walks. A hypervisor does not need to intercept every ordinary memory load or store. Some guest physical address ranges represent devices or are unmapped, not ordinary RAM.

In implementations such as KVM, userspace virtual addresses may also be involved in managing the backing memory. That bookkeeping is not an additional mandatory application-visible stage of every CPU memory access.

### 5.3 Worked address example

Assume synthetic mappings with 4 KiB pages (4,096 bytes):

```text
Guest virtual page starts at  0x4000
Guest physical page starts at 0x9000
Host physical page starts at  0x21000
Application reads             0x4120
Offset = 0x120 = 288 bytes
Guest physical address = 0x9120
Host physical address  = 0x21120
```

The offset is retained within the equal-sized mapped pages. These invented addresses are a calculation exercise, not a memory dump. Two guests may each use the same numeric GPA while mapping it to different host memory. Access permissions remain enforced; matching address numbers do not grant access to another guest.

### 5.4 Guest virtual memory is not VM RAM allocation

| Concept | Meaning |
|---|---|
| Guest RAM configuration | The memory capacity presented or planned for a guest |
| Process virtual address space | Addresses available to a process, potentially sparse or larger than RAM |
| Guest paging or swap | Guest OS mechanism for managing memory, potentially using guest storage |
| Host memory backing | Physical memory and permitted platform-specific backing arrangements |
| Host memory pressure | Demand on physical memory that can affect host and guests |

A 4 GiB guest can run processes with virtual address spaces larger than 4 GiB, because not every address must correspond to a resident physical page. This does not mean the VM has unlimited usable RAM. Guest paging may itself generate virtual disk I/O; host pressure may introduce further delays or allocation failures. Memory overcommit, ballooning and host swapping are implementation-dependent mechanisms, not guaranteed features or substitutes for capacity planning.

## 6. Virtual disks and backing storage

### 6.1 A guest disk is a block-device abstraction

A guest can see a disk as a sequence of addressable blocks. It may partition the disk and create filesystems. The virtual disk is backed by host-managed storage, for example a disk image file (such as qcow2 or VHDX on supported platforms), a block device or a remote storage backend. A guest filesystem is not necessarily a directory that the host can browse directly.

```text
Guest application reads a file
              |
Guest filesystem locates file blocks
              |
Guest storage driver submits block request
              |
Virtual disk controller / I/O backend
              |
Image file or other backing storage
              |
Host storage stack / underlying device or service
              |
Data returned to guest; completion delivered to driver
```

The exact path can include caches, buffers, device queues and remote storage. A successful cached read does not necessarily require physical disk I/O. A write acknowledged at one layer is not automatically durable through power loss; durability depends on the filesystem, caching and flush semantics across the complete stack.

### 6.2 Three different storage measurements

| Measurement | Example (synthetic) | Interpretation |
|---|---:|---|
| Virtual disk capacity | 60 GiB | Guest-visible logical block-device size |
| Guest filesystem available space | 35 GiB | Space remaining in a particular guest filesystem |
| Host space currently occupied by image | 12 GiB | Physical filesystem allocation attributed to the image in this example |

These numbers need not match. Partitions and filesystem metadata affect what the guest filesystem reports. Sparse allocation, compression, backing files, snapshots and metadata can affect host occupancy. Host file logical length and physical blocks allocated to that file can differ as well.

### 6.3 Thick versus thin provisioning

A thick or preallocated approach reserves backing space up front to the extent supported by the implementation. A thin or dynamically growing approach initially allocates less physical storage than the guest-visible disk size and acquires additional backing space when needed. Both methods have metadata and operational considerations. The terms describe provisioning strategies, not guarantees about durability or performance.

```text
Virtual disk capacity: 60 GiB (guest-visible)

Initial host allocation: 12 GiB     [used...........]
Potential later growth:  40 GiB     [used..............................]
Maximum data capacity:   60 GiB     [........................................]
```

Suppose a host has only 20 GiB of free space while an existing thin image may need another 48 GiB to reach 60 GiB. The guest can still report substantial free space. If backing allocation fails, guest writes may fail or the VM may be paused or otherwise affected, depending on platform behavior. Do not wait for the guest filesystem to fill before considering the host backing store.

Deleting files within a guest does not necessarily reduce the host image's allocated size immediately. Space reclamation depends on discard support and configuration throughout the storage stack. Snapshots and backing chains may retain data. Snapshot growth, image metadata and separate VM state files can exceed the simple data-capacity allowance; snapshots are not a substitute for independently managed backups.

### 6.4 Disk performance is separate from capacity

- Capacity: how much data the storage can address or hold (GB or GiB).
- IOPS: completed input/output operations per second.
- Throughput: bytes transferred per second (MB/s or MiB/s).
- Latency: elapsed time for a defined I/O operation (ms or µs).
- Queue depth: outstanding I/O requests at a given boundary.

Example: a hypothetical test completes 2,000 operations per second, each transferring 4 KiB. Its payload throughput is:

```text
2,000 × 4 KiB = 8,000 KiB/s
8,000 / 1,024 = 7.8125 MiB/s
```

This is a calculation from assumed inputs, not a benchmark. Changing the I/O size, read/write mix, caching or concurrency changes the result. A large virtual disk does not guarantee high IOPS, low latency or high throughput. Two VM disks backed by one storage device may compete for that device's capacity and service time.

## 7. Virtual network adapters and networking

### 7.1 What a virtual NIC does

A virtual network interface card (vNIC) presents a network interface to the guest OS. It can expose a MAC address, link state and configurable network capabilities. The guest network stack uses the corresponding driver, builds packets and passes frames or other supported network data through the device interface. The platform's backend connects this interface to a virtual or external network according to configuration.

```text
Guest app -> guest socket / TCP-IP stack -> guest vNIC driver
                                              |
                                        virtual NIC backend
                                              |
                                   virtual switch / network service
                                    /                        \
                            Another local VM           uplink or routing/NAT
                                                             |
                                                   physical NIC if required
```

A virtual switch provides software-based forwarding between interfaces. It can connect multiple guests on the same virtual network. A router forwards traffic between IP networks. NAT translates addresses, often also transport ports. These mechanisms are related but not synonymous. A virtual switch need not connect to an external network, and not all network backends are implemented as a conventional virtual switch.

### 7.2 Three common connectivity models

**Bridged:** a virtual network connects to an external Layer 2 network through an appropriate bridge or switch/uplink implementation. The guest can appear as another participant on that network, subject to host capabilities, wireless restrictions, address allocation, firewall rules and network policy. Bridging does not guarantee internet connectivity or external reachability.

**NAT:** a guest commonly uses a private address on a virtual network, and a backend translates outgoing traffic at a network boundary. Inbound connections usually require an explicitly permitted mapping or other routing arrangement in typical NAT setups. NAT is not a replacement for authentication or a security policy.

**Isolated:** a virtual network is intentionally not forwarded to external networks by its defined backend. It may allow guest-to-guest and sometimes host-to-guest communication. Verify actual rules and interfaces; the label alone is not proof of security isolation.

```text
Bridged:  VM vNIC -- virtual bridge -- external LAN
NAT:      VM vNIC -- private network -- NAT/router -- external network
Isolated: VM A vNIC -- private virtual switch -- VM B vNIC
                                      (no external forwarding in this model)
```

| Requirement | Candidate concept | Caveat |
|---|---|---|
| Two test VMs communicate without external network access | Isolated network | Confirm host access and all other routes are appropriately controlled |
| Guest initiates approved external connections | NAT or permitted routed network | Still requires routing, DNS, firewall and authorization checks |
| Guest participates on an approved LAN | Bridged network | Requires explicit permission and compatible infrastructure |

These are paper design choices, not instructions to connect a VM. Do not change adapters, expose services, add forwarding rules or send test traffic in this lesson.

### 7.3 Network metrics and resource contention

Network bandwidth is the rate capacity of a link or path. Throughput is the achieved transfer rate; latency is delay. Packet loss, retransmissions, queues and protocol overhead can affect application performance. A virtual NIC can report a nominal link speed that differs from real end-to-end throughput.

If a synthetic shared external path has an effective aggregate payload capacity of 100 Mbit/s and two guests simultaneously request 80 and 60 Mbit/s, their combined demand is 140 Mbit/s. Both cannot receive their requested rates simultaneously on that constrained path. The split need not be equal: scheduling, congestion, traffic directions and policy matter. A 100 Mbit/s rate corresponds to 12.5 MB/s in decimal units before any further overhead when interpreting a raw bit rate. Do not confuse Mbit/s with MB/s.

## 8. Emulated and virtualization-aware devices

An emulated device presents an interface resembling a physical hardware device. A guest may use an existing compatible driver. Device operations are serviced by the virtualization backend rather than by an identical physical device. This can improve compatibility with legacy guests but may add processing overhead.

A virtualization-aware (often called paravirtualized or synthetic) device uses an interface designed for communication between guest drivers and virtualization backends. Virtio block/network devices are common examples; Hyper-V offers synthetic devices communicating with root-side services via VMBus. The guest must have appropriate support. Requests can be exchanged through queues and notifications instead of reproducing every detail of a conventional device interface.

```text
Emulated:       guest conventional driver -> emulated device model -> backend
Virt-aware:     guest compatible driver -> virtual I/O interface -> backend
Both:           backend -> permitted underlying service/resource as needed
```

Neither is automatically faster for every workload, nor does a virtualization-aware device imply dedicated hardware ownership. Hardware passthrough and advanced device acceleration exist but are deferred. A hardware-assisted VM may still use emulated devices. This distinction prepares you for Lesson 04.

## 9. Resource admission and conservative capacity planning

### 9.1 Separate specification, demand, consumption and performance

| Quantity | Example | What it establishes |
|---|---|---|
| Configured capacity | 4 GiB guest RAM | Intended guest memory configuration, not host memory usage |
| Workload requirement | Application needs 2 GiB working memory | A requirement or estimate, not whole-guest capacity |
| Measured consumption | Host-side VM memory metric over a time window | Only what the metric actually accounts for |
| Delivered performance | Completed requests per second at specified latency | Workload outcome under the measured conditions |

Before running a workload, establish eligibility (OS, ISA, driver and hypervisor support), authorization, capacity and resource reserves. Passing a capacity calculation does not establish any of the other conditions. No live workload is authorized by this lesson.

### 9.2 Guided example — the roadmap's baseline

Use these synthetic inputs; do not substitute your computer's actual resources unless you already have authorized aggregate observations.

| Host or VM attribute | Value |
|---|---:|
| Host logical processors | 8 |
| Host usable RAM | 16 GiB |
| Host currently free backing-storage space | 80 GiB |
| Protected host memory reserve | 8 GiB |
| Protected free disk reserve | 30 GiB |
| Proposed guest RAM | 4 GiB |
| Illustrative additional memory overhead | 1 GiB |
| Proposed new virtual disk maximum data capacity | 60 GiB |

Assume a new disk, so no previously allocated image space is included in the budget. For memory, assume the reserve includes other host demand and that the overhead is additional to the guest allocation and reserve. The figures are hypotheses, not measured or guaranteed overheads.

**Memory calculation**

```text
Total planned memory = host reserve + guest RAM + additional overhead
                     = 8 + 4 + 1
                     = 13 GiB
Uncommitted planning headroom = 16 - 13 = 3 GiB
```

The memory arithmetic passes under these assumptions. It is not a measurement of current host consumption, nor proof that the host can safely run the VM.

**Storage calculation**

```text
Maximum new data allocation allowed by simplified plan = 80 - 30 = 50 GiB
Planned space = host reserve + new disk maximum
              = 30 + 60 = 90 GiB
Deficit = 90 - 80 = 10 GiB
```

The storage check fails even before accounting for additional metadata, snapshots and VM state. An initially small thin image does not resolve the worst-case planning deficit. **Reject the proposed configuration.** Do not create the disk, shrink protected reserves or delete existing data to make the arithmetic pass.

**CPU and networking:** eight logical processors do not establish how many physical cores or how much processing time is available to guests. The workload's CPU demand, host load, network requirements and authorized network configuration are unknown. Record them as separate unresolved checks.

### 9.3 General worksheet for simultaneous VM plans

For a deliberately conservative memory model with all quantities expressed in GiB:

```text
Planned RAM = host reserve + sum of guest RAM allocations
              + sum of additional VM-specific overhead estimates
Admission arithmetic passes only if Planned RAM <= usable host RAM.
```

Avoid double-counting: the host reserve must be defined so that it does not include overhead already counted separately. Treat unknown overhead as an unresolved input rather than zero. For storage, compare additional future backing demand plus a protected free-space reserve against current host free space. If an existing image already occupies storage, avoid counting that allocation again as new demand; account for possible further growth and additional overhead. Budget each relevant backing volume separately, not a sum of unrelated free space. These are simplified planning checks, not universal admission algorithms.

**Required mastery retest:** a host has 12 GiB of usable RAM, a 6 GiB protected host reserve, and two guests each configured with 3 GiB RAM plus 0.5 GiB additional overhead.

```text
Per-guest planned demand = 3 + 0.5 = 3.5 GiB
Combined guest demand   = 2 × 3.5 = 7 GiB
Total planned memory    = 6 + 7 = 13 GiB
Shortfall               = 13 - 12 = 1 GiB
```

Reject simultaneous admission. Each VM alone fits this simplified budget (6 + 3.5 = 9.5 GiB), but that is not an instruction to launch either VM. Compatibility, authorization, storage and other checks are still required.

### 9.4 Units and interpretation

Use consistent units. One GiB equals 1,024 MiB or 1,073,741,824 bytes. One decimal GB equals 1,000,000,000 bytes. A 4 GiB guest configuration is 4,096 MiB or 4,294,967,296 bytes. Convert quantities before adding them; never silently interpret a provider's GB as GiB.

## 10. Engineering applications and trade-offs

| Application | Main question | Relevant evidence |
|---|---|---|
| Backend API test VM | Is response latency affected by processor contention or I/O? | Request latency distribution, guest CPU activity, host scheduling and I/O observations |
| CI build runner | Can concurrent builds run within protected host capacity? | Peak memory, build time, CPU demand, temporary storage growth |
| Data pipeline | Is the job limited by storage service rate or CPU processing? | Input size, I/O latency and throughput, CPU activity, elapsed time |
| GPU preprocessing worker | Can CPU, RAM and I/O deliver data to a later accelerator workload? | Host memory headroom, preprocessing rate, storage/network capacity; GPU eligibility remains separate |
| Cloud VM selection | Are virtual resource specifications appropriate to the task? | Resource requirements, actual measured workload performance and applicable platform constraints |

A resource-rich specification is not necessarily the best engineering choice. Extra vCPUs can go unused, more memory may not improve a network-bound workload, and more disk capacity may not resolve storage latency. Conversely, an undersized VM may suffer avoidable paging, queueing or failure. Prefer workload evidence and explicitly justified reserves over arbitrary sizing rules. In later cloud modules, actual cost and pricing become separate decision inputs; no price or billable resource is assumed here.

## 11. Common misconceptions and diagnostic reasoning

| Misconception | Correct explanation |
|---|---|
| Two vCPUs mean two dedicated physical cores. | The vCPUs are scheduled execution contexts; exclusivity and topology depend on platform policy. |
| Guest free RAM proves host RAM is sufficient. | Guest and host memory accounting have separate boundaries. |
| A VM's RAM is the same as an application's virtual address space. | Guest capacity and per-process address spaces are different abstractions. |
| A 60 GiB virtual disk always uses exactly 60 GiB of host storage. | Backing allocation depends on provisioning, metadata and retained state. |
| Guest disk free space proves storage writes can succeed. | Host backing capacity and storage service health matter independently. |
| A virtual NIC always has its own physical network adapter. | Network backends may share a physical link or communicate entirely inside a host. |
| NAT or an isolated network label proves security. | Effective routes, firewall rules, other interfaces and access policies determine actual reachability. |
| Hardware-assisted CPU execution eliminates all virtualization overhead. | Scheduling, memory translation and I/O still have costs and limits. |

### 11.1 Diagnose symptoms without jumping to causes

The following are synthetic situations. The listed observations describe evidence that an authorized operator might collect; you are not asked to access another machine, run a stress test or change any setting.

| Symptom | Plausible hypotheses | Distinguishing evidence |
|---|---|---|
| Guest application is slow despite low guest CPU utilization | I/O wait, blocked application thread, scheduling delay, dependency latency | Correlated guest workload timings, disk/network latency, authorized host scheduling metrics |
| Guest has available RAM but VM responds slowly | Host memory pressure, storage delay, CPU contention | Host memory availability and paging indicators, guest memory and I/O metrics |
| Guest has 20 GiB free but writes fail | Backing store full, permission issue, storage service failure, guest quota | Host backing-volume free space, guest error messages, authorized storage health evidence |
| Two VMs become slow when both run builds | Shared CPU, memory, disk or network contention | Compare workload demand and resource metrics over the same time window |
| Guest network shows a connected link but cannot reach its service | Missing route, name-resolution issue, firewall policy, unreachable service | Existing authorized network configuration and previously supplied diagnostic evidence |

Diagnostic method: state the observed symptom, record its environment and time window, propose multiple plausible causes, identify discriminating evidence, then conclude only what the evidence supports. Do not infer a physical fault from a single guest counter. If the relevant host data is unavailable, report the cause as unknown.

## 12. Guided practical activity — trace and plan a two-guest environment

**Purpose:** practise architectural reasoning and safe admission decisions, not VM operation. Allow approximately 45–60 minutes. Use paper or an existing private text editor, an ordinary calculator if available, and `learning-notes.md`. No installations, administrator access, cloud accounts, VM startup, network requests or stress tests are needed. All inputs are synthetic.

### Step 1 — Establish the resource card

Use an x86-64 host with eight logical processors (physical core count unknown), 16 GiB usable RAM and 80 GiB free storage. Protect 8 GiB RAM and 30 GiB free disk. Host/guest compatibility and actual performance are unknown. Two proposed new VMs have these fictional requirements:

| Field | VM A: test API | VM B: data utility |
|---|---:|---:|
| Configured vCPUs | 2 | 2 |
| Guest RAM | 3 GiB | 2 GiB |
| Additional RAM overhead | 0.5 GiB | 0.5 GiB |
| Maximum new disk data | 20 GiB | 20 GiB |
| Additional backing allowance | 2 GiB | 2 GiB |
| Networking | Local test communication only | Local test communication only |

### Step 2 — Draw the four paths

Draw both guest kernels and a host virtualization layer. Trace one thread from VM A through the guest scheduler and host-side scheduler to a logical processor. Trace one virtual address through GPA to host RAM. Trace a file read through the guest filesystem and virtual disk to backing storage. Trace a packet between the two virtual NICs via an isolated virtual network; label the no-external-forwarding assumption. Explain why these paths need not imply a dedicated core, disk or physical network link.

### Step 3 — Calculate the budget

```text
RAM = 8 + 3 + 2 + 0.5 + 0.5 = 14 GiB
RAM planning headroom = 16 - 14 = 2 GiB
Disk = 30 + 20 + 20 + 2 + 2 = 74 GiB
Disk planning headroom = 80 - 74 = 6 GiB
```

The arithmetic passes for this synthetic plan. Four configured vCPUs do not establish actual processing-time availability. All networking and eligibility decisions remain conceptual. No live execution follows.

### Step 4 — Evaluate a changed case

Assume VM B requires 10 GiB more maximum disk data than originally planned. The revised requirement is 74 + 10 = 84 GiB, exceeding the 80 GiB backing-space budget by 4 GiB. Reject the simultaneous plan. An image's current small allocation would not resolve the worst-case shortage.

### Step 5 — Interpret supplied diagnostic evidence

Fictional report: VM A records rising response latency; both guests are active; host backing-storage latency increases during the same interval. A shared storage bottleneck is a reasonable hypothesis, not an established cause. Additional evidence about CPU scheduling, workload changes and I/O timing is needed. Record which evidence would disconfirm the storage hypothesis.

### Step 6 — Record and verify

In `learning-notes.md`, record the date, synthetic inputs, four diagrams, calculations, candidate/rejection decision, missing observations and a corrected explanation of one misconception. Label the architecture as conceptual, the calculations as calculated from synthetic inputs, and the diagnosis as a hypothesis. Confirm that no live resources were created, no configuration was changed and no actual performance was measured.

If a calculator or editor is unavailable, use pencil and paper. No live observation is required. Do not claim operational VM administration proficiency from this activity.

## 13. Independent practice

Solve without looking at the answers. Show units and assumptions, not just final numbers.

1. **CPU topology and scheduling:** a host has six physical cores with two exposed hardware threads each. Three VMs each have five vCPUs. Compute the configured vCPU-to-logical-processor ratio. Explain why this does not establish either physical-core ownership or actual CPU demand. Draw two scheduling layers.
2. **Memory translation:** assume 4 KiB pages. GVA page `0x6000` maps to GPA page `0xB000`, backed by HPA page `0x35000`. Find the GPA and HPA of GVA `0x61F0`. Explain why this does not imply physical memory access outside authorized mappings.
3. **RAM and disk admission:** host usable RAM 24 GiB, reserve 10 GiB, two guests with 6 GiB RAM and 1 GiB additional overhead each. Host free disk 100 GiB, reserve 35 GiB, proposed new disks 30 GiB each with 3 GiB extra backing allowance each. Calculate both budgets. Explain the difference between an exact-fit RAM plan and demonstrated safety.
4. **Existing thin disk:** a 40 GiB virtual disk currently occupies 12 GiB of host backing space, with 25 GiB host free space and a 10 GiB protected reserve. Under a simplified uncompressed growth model, what further allocation might be needed to reach the data capacity? Ignore extra metadata for the arithmetic only. Decide whether the storage plan passes.
5. **Network and diagnostics:** two guests need to exchange synthetic test messages without external access. Draw an appropriate conceptual network and identify what must be verified before relying on it. If guest CPU usage is low but the host storage path has rising latency, explain why the symptom is not yet a proven storage diagnosis.

### Independent practice answer guide

1. 6 × 2 = 12 logical processors. Configured ratio = 15/12 = 1.25. This excludes host work and does not measure concurrent demand or physical-core ownership. Guest threads are scheduled on vCPUs; host-side scheduling maps execution to eligible logical processors.
2. Offset `0x1F0` = 496 bytes. GPA `0xB1F0`; HPA `0x351F0`. Translation and access permissions apply; the numbers are invented.
3. RAM = 10 + 2 × (6 + 1) = 24 GiB, exactly at the assumed limit with zero additional planning margin. Disk = 35 + 2 × (30 + 3) = 101 GiB, failing by 1 GiB. Reject the overall plan; the RAM arithmetic does not establish actual resource safety.
4. Further simplified growth = 40 − 12 = 28 GiB. Available additional allocation after reserve = 25 − 10 = 15 GiB. Shortfall = 13 GiB, even before extra overhead. Reject. Real image formats may require a different growth estimate; current footprint alone is insufficient.
5. An isolated virtual network with no external forwarding is a candidate; verify other interfaces, host access, routes, firewall and authorization. Rising storage latency is evidence supporting a hypothesis, not proof; correlate workload timing and competing explanations.

## 14. Knowledge assessment

Answer closed-book, then compare with the guide. For each question, award one point for the correct conclusion and one for an adequate explanation or calculation. Safety-related errors must be corrected regardless of score. The suggested score is a learning target, not a replacement for the module's actual acceptance gate.

| # | Question |
|---:|---|
| 1 | Distinguish a physical core from a logical processor. |
| 2 | What is a vCPU, and why does it not imply an exclusive physical core? |
| 3 | Describe the two levels of scheduling in a VM. |
| 4 | How does hardware-assisted execution relate to a vCPU? |
| 5 | Why is configured CPU overcommitment not a utilization metric? |
| 6 | Two vCPUs receive 3 and 5 seconds of execution in a 10-second window. Compute the normalized delivered time fraction. |
| 7 | Distinguish guest RAM configuration from process virtual address space. |
| 8 | Trace GVA, GPA and HPA for an ordinary memory access. |
| 9 | Why can the same GPA in two guests refer to different host memory? |
| 10 | Can a VM have free guest RAM while the host is under memory pressure? |
| 11 | Trace a guest file read to backing storage. |
| 12 | Distinguish virtual disk size, guest filesystem free space and host image occupancy. |
| 13 | Why can thin provisioning lead to a backing-space shortage? |
| 14 | At 1,024 IOPS and 8 KiB per operation, calculate payload throughput in MiB/s. |
| 15 | What is a vNIC, and must local inter-VM traffic use a physical NIC? |
| 16 | Contrast NAT, bridged and isolated networking concepts. |
| 17 | Distinguish emulated and virtualization-aware devices. |
| 18 | Calculate admission for 12 GiB usable RAM, 6 GiB reserve and two 3 GiB guests with 0.5 GiB overhead each. |
| 19 | Is a thin image currently occupying 5 GiB sufficient evidence to approve a new 60 GiB disk when only 50 GiB of backing growth is budgeted? |
| 20 | A guest is slow with apparent free resources. Explain the safe next diagnostic step. |

### Answer guide

| # | Expected reasoning |
|---:|---|
| 1 | A core is physical execution hardware; a logical processor is a hardware scheduling context that may share a core's resources. |
| 2 | A guest-visible processor context scheduled onto host resources; dedication is a separate platform policy. |
| 3 | Guest OS schedules software threads onto vCPUs; host-side scheduling arranges vCPU execution on host processors. |
| 4 | Eligible guest instructions run on a physical CPU under virtualization controls; selected events may require handling. |
| 5 | Configured counts do not measure runnable demand, host work, scheduling delays or execution time. |
| 6 | (3 + 5)/(2 × 10) × 100 = 40% under the defined accounting model. |
| 7 | RAM is a guest capacity; virtual addresses are process-level abstractions not necessarily backed by resident pages. |
| 8 | Guest paging maps GVA to GPA; virtualization backing maps GPA to HPA for ordinary RAM accesses. |
| 9 | Each guest has its own controlled mappings and permissions. |
| 10 | Yes. Host backing pressure and guest accounting are separate; obtain host evidence before diagnosing. |
| 11 | Guest filesystem, storage driver, virtual device/backend, backing storage and completion; cached reads may avoid physical I/O. |
| 12 | Guest-visible block capacity, available space in a guest filesystem, and host allocated backing space are different. |
| 13 | Backing storage grows as blocks are allocated; guest-visible space may exceed remaining host backing capacity. |
| 14 | 1,024 × 8 = 8,192 KiB/s = 8 MiB/s. |
| 15 | Guest-visible network interface; local virtual switching can keep traffic within the host. |
| 16 | NAT translates at a boundary; bridging connects at Layer 2; isolated networking omits external forwarding in the defined configuration. |
| 17 | Emulation models a conventional device interface; virtualization-aware drivers use an interface designed for guest/backend communication. |
| 18 | 6 + 2 × (3 + 0.5) = 13 GiB > 12 GiB. Reject by 1 GiB. |
| 19 | No. The future backing requirement must be assessed, including maximum growth and overhead; small current allocation is not sufficient evidence. |
| 20 | Record symptoms and scope; compare authorized host/guest CPU, memory, disk and network evidence; with missing evidence, retain multiple hypotheses. |

Suggested practice target: at least 34/40, with correct answers to 2, 10, 13, 16, 18, 19 and 20 before progressing. Retest incorrect items using changed inputs. This target is an instructional suggestion, not an assertion of an existing formal acceptance rule.

## 15. Mastery verification and transition

You have achieved the intended conceptual outcomes when you can independently draw all four resource paths and correctly explain how each guest-visible abstraction relates to the physical backing resource. You must distinguish the guest scheduler from host-side scheduling, the guest's process virtual address space from configured RAM, guest free storage from backing-store capacity, and a vNIC from a physical NIC. You must interpret CPU count, memory capacity, IOPS, throughput and latency using the appropriate units and measurement boundaries.

Repeat the 12 GiB two-guest RAM rejection calculation without notes and explain the assumptions. Then create a changed synthetic scenario and calculate both memory and storage admission. Correct any unsafe proposal that relies on thin provisioning, unverified network isolation or guest metrics alone. Record the evidence and your remediation in `learning-notes.md`. Do not promote a paper exercise into a claim of real resource consumption, operational competence or tested performance.

The key lesson is that the virtualization layer provides controlled abstractions; physical capacity, workload behavior, compatibility and policy still determine what the environment can deliver. The safe engineering approach is to reason from requirements, budget resources conservatively and verify actual behavior using authorized evidence.

### Next lesson

`04-virtual-machines-versus-emulation.md`

You will distinguish hardware-assisted virtualization from software-based emulation, relate instruction-set compatibility to execution, and learn why virtual device emulation can coexist with accelerated CPU execution. Complete the current lesson's independent practice before moving forward.
