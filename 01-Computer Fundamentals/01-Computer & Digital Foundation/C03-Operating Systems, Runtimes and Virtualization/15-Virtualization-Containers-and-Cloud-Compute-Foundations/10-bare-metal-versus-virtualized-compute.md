# Lesson 10 — Bare-metal versus virtualized compute

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C03-Operating Systems, Runtimes and Virtualization/`  
**Module:** `15-Virtualization-Containers-and-Cloud-Compute-Foundations/`  
**File:** `10-bare-metal-versus-virtualized-compute.md`

## 1. Introduction

In Lesson 09, you learned to choose a candidate compute instance from a workload's resource requirements. A second question now arises: does that instance execute as a virtual machine, or does its operating system execute directly on a physical server? A third question is whether other customers can use the same physical server. These are related, but they are not the same question.

Suppose an engineering team needs a Linux server to host a small Python API. A virtual machine may meet its requirements with spare capacity. Another team needs a processor feature that the available VMs cannot expose. A physical server may be justified for that team. A third team requires exclusive physical-server tenancy, but wants to operate several separately isolated guest operating systems. It may prefer a dedicated host that still runs virtual machines.

The engineering objective is not to find the universally fastest machine. It is to select an admissible execution environment that satisfies the workload, trust, compatibility, reliability and cost requirements, with evidence appropriate to the decision.

**Core idea:** bare metal describes an execution relationship with physical hardware; dedicated tenancy describes who may share that hardware. Neither alone proves performance, security, affordability or availability.

This lesson is a conceptual, paper-first study. No server rental, cloud account, installation, live benchmark, firmware modification, remote connection or hardware purchase is required. All numerical scenarios below are synthetic unless identified as a general mathematical relationship. They are not measurements or provider quotes.

## 2. Prerequisites and learning objectives

Review Lessons 01–04 and 09. Lesson 05 also helps distinguish an application container from a full virtual machine. Review the earlier modules 04–07 for CPU architecture, memory hierarchy, storage, devices and boot.

| Prerequisite | Readiness question |
|---|---|
| CPU and instruction sets | What is the difference between a core, a hardware thread and a vCPU? |
| Memory and storage | Why is RAM capacity not equivalent to memory bandwidth, or disk capacity to disk throughput? |
| Device and boot architecture | What responsibilities belong to firmware, device drivers and the OS kernel? |
| Full virtualization | Which kernel manages processes inside a guest, and who controls access to physical resources? |
| Cloud compute | Why are a published machine specification, account quota and actual available capacity separate checks? |

If you cannot answer, revisit the relevant lesson before proceeding. In your `learning-notes.md`, write a two-sentence initial explanation of bare metal and virtualized compute. Do not look up a definition first; you will correct your explanation at the end.

By the end you should be able to:

- Draw and explain native physical execution and full VM execution, tracing CPU, memory, disk and network operations.
- Distinguish a dedicated physical host, dedicated tenancy, a bare-metal instance and a VM on shared hardware.
- Explain provider-managed hardware, guest kernels, device access, hardware-assisted virtualization and potential overhead.
- Compare provisioning, maintenance, failure domains, compatibility, isolation, utilization and cost.
- Translate a workload requirement into an explicit eligibility check, rejecting unsafe or unsupported options.
- Define a fair benchmark with at least two metrics, controlled conditions, warm-up and repeated trials; interpret synthetic results without overclaiming causality.

The learning progression is architecture → resource paths → tenancy and provider contracts → trade-offs → calculations → guided comparison → independent practice → assessment. Deep NUMA tuning, RDMA configuration, GPU partitioning, cluster operation, hypervisor configuration and production profiling belong to later modules.

## 3. What is bare-metal computing?

### 3.1 Start with a physical server

A physical server is a computer designed to provide computing services. It contains processors, physical memory, storage interfaces, network interfaces, firmware, and supporting components such as power and cooling. The operating system uses drivers and kernel facilities to operate the resources exposed to it.

A bare-metal workload runs under an operating system that controls the physical processor execution environment without the ordinary guest-VM CPU virtualization layer between that OS and its assigned physical CPU and memory. This is an architectural description, not a guarantee that every physical component is directly accessible or configurable.

```text
Native physical execution (simplified)

   Application processes / libraries
                   |
             System calls
                   v
   Operating system kernel + device drivers
                   |
   CPU execution, memory access, device requests
                   v
   Physical CPU | RAM | storage interfaces | NIC
```

The diagram is a responsibility map, not a claim that every instruction crosses the kernel. Ordinary application instructions execute on the processor in user mode; system calls, interrupts and privileged work involve the kernel. Drivers mediate many device operations. Firmware initializes hardware and participates in boot. Process virtual memory, permissions and scheduling continue to exist on bare metal.

**Example:** A Linux application reads a dataset from disk. Its user-space library requests a read; the kernel checks access and may satisfy the read from its page cache or request storage I/O through a driver. Data becomes available to the process. Running on bare metal does not mean the application reads arbitrary physical disk sectors or memory addresses directly.

### 3.2 Local physical server versus rented bare metal

A physical workstation that you own can run a native operating system. A cloud provider can also allocate a physical machine for your operating system. In the second case the provider still owns or manages infrastructure. You usually interact through a service contract, not by walking into the data center and manipulating its hardware.

| Responsibility | Self-managed on-premises example | Provider-managed bare-metal IaaS example |
|---|---|---|
| Hardware installation and replacement | Organization operating the server | Provider under its service terms |
| OS installation, patches and application configuration | Organization | Customer, subject to supported images and service contract |
| Physical facility, power, cooling | Organization or colocation operator | Provider |
| Network and storage | Organization's equipment and services | Provider fabric and offered local/remote storage; customer configures permitted resources |
| Identity, data protection and backups | Organization | Shared responsibilities; customer retains applicable data and access obligations |

Actual contracts vary. Managed services may shift additional OS responsibilities to the provider. Physical access, firmware access, out-of-band management interfaces and custom device configuration must never be assumed.

### 3.3 A cloud bare-metal machine is not an unmanaged computer

```text
Authorized customer request --> Provider control plane
                                      |
                            allocation / boot / policy
                                      v
   Customer workload --> Native OS --> Assigned physical CPU/RAM
                              |
                          Device drivers
                              v
                    Provider I/O interfaces
                              |
               Provider network / storage services
```

A provider can remove the usual guest CPU virtualization layer yet retain network virtualization, remotely backed storage, offload processors, access-control enforcement, monitoring and billing. An offload processor is specialized hardware that handles selected work otherwise performed by the main CPU. It may process network traffic or storage requests.

You can therefore have bare-metal CPU execution with logically defined cloud networks and network-attached disks. Do not infer local disk persistence, unrestricted administrative access or the absence of shared infrastructure from the word “metal.”

## 4. What is virtualized compute?

A full virtual machine presents a machine-like interface to a guest OS. It exposes virtual processors, guest memory, storage interfaces and network interfaces. A virtualization layer manages the guest's access to physical computing resources. The guest OS runs its own kernel and manages its own processes, files and virtual address spaces.

```text
Virtualized execution (simplified)

        VM A                         VM B
   app + guest kernel          app + guest kernel
        vCPU/RAM/devices           vCPU/RAM/devices
              \                        /
           Virtualization layer + host-side I/O
                           |
             Physical CPU | RAM | devices
```

The guest kernel is not the physical host's kernel. Management and I/O may be implemented in a privileged partition, a host OS, a userspace device model or specialized hardware, depending on the hypervisor architecture. Review Lesson 02 for Hyper-V and KVM/QEMU examples.

Hardware-assisted virtualization lets appropriate guest instructions execute on the physical processor in a controlled guest context. Selected events transfer control to virtualization software. Thus, a VM is not necessarily a software CPU emulator. Some devices are emulated, some use virtualization-aware interfaces, and some can be assigned to a guest with suitable isolation support.

An ordinary container inside a VM uses the VM's guest kernel as its execution-host kernel. On a bare-metal Linux server, ordinary native Linux containers instead use the physical server's Linux kernel. The decision to use containers is a separate application packaging and isolation decision.

### 4.1 Trace four resource paths

| Resource | Bare-metal OS | Full VM guest |
|---|---|---|
| CPU | OS schedules tasks onto exposed physical logical processors | Guest schedules tasks onto vCPUs; virtualization software coordinates vCPU execution on physical processors |
| Memory | Process virtual addresses are mapped to physical memory by OS/hardware mechanisms | Guest virtual addresses map to guest physical addresses, then to host physical backing through virtualization mechanisms |
| Storage | OS issues I/O through supported drivers to local or provider-backed devices | Guest driver issues requests through virtual or assigned devices, with backing storage managed outside or alongside the guest |
| Network | OS sends packets through supported network interface and provider/physical fabric | Guest uses virtual or assigned network interface; switching, routing, policy and offload depend on platform |

For CPU and memory, the important extra abstraction is the machine boundary. For disks and network, a bare-metal provider may still present abstracted interfaces. Paths are not always strictly longer in a VM: device offload and direct assignment can shorten some paths. Hardware, drivers, queueing and workload patterns matter.

### 4.2 Address translation intuition

A native process has its own virtual address space. The OS and processor translate its virtual addresses to physical addresses; permissions constrain access. This is **virtual memory**, not proof of machine virtualization.

```text
Native: process virtual address --> physical address

Full VM: guest process virtual address
                    --> guest physical address
                    --> host physical address
```

Modern CPUs can assist the second translation. Cached translations reduce repeated lookup work. Not every memory access causes a VM exit, and a VM does not necessarily copy every byte from a guest buffer to a host buffer. The exact implementation is outside this lesson.

## 5. Tenancy: a separate architectural dimension

Tenancy describes how resources are allocated to customers or other organizational boundaries. The term tenant can refer to an account, subscription, organization or another policy-defined unit. Always check the service-specific meaning.

### 5.1 Shared physical host with VMs

```text
     Tenant A VM        Tenant B VM
        guest OS           guest OS
               \          /
                Hypervisor
                    |
          One physical server
```

The hypervisor is intended to enforce guest boundaries. Resource allocation may guarantee or limit specific resources under a service contract. Shared physical resources and external services can still experience contention. Shared hardware does not imply customers can read one another's memory or files; access boundaries are designed to prevent that. Nor is it a guarantee against vulnerabilities.

### 5.2 Dedicated physical host running VMs

```text
    Tenant A VM 1     Tenant A VM 2
        guest OS          guest OS
              \            /
               Hypervisor
                    |
         Physical host reserved for A
```

This is dedicated physical tenancy **and** virtualized execution. It may address physical placement or licensing needs while preserving VM management and separate guest kernels. The customer's own VMs can still contend for shared host resources. The provider's network and storage services may remain shared beyond the physical host boundary.

### 5.3 Dedicated bare-metal instance

```text
     Tenant A workloads (possibly containers)
                       |
                Native OS kernel
                       |
            Assigned physical server
```

Here the workload's primary OS runs directly on the server rather than as a normal provider guest VM. A customer may subsequently install or operate its own hypervisor if the service permits it. In that case the customer-created guests are virtualized even though the underlying provider allocation is bare metal.

| Question | Shared-host VM | Dedicated-host VM | Dedicated bare metal |
|---|---|---|---|
| Workload OS executes as a guest? | Yes | Yes | No, for the primary native OS |
| Other tenants allowed on the same physical server? | Under shared tenancy, potentially | Excluded within the contractual dedicated boundary | Excluded where the contract allocates the full host exclusively |
| Multiple guest OSs possible? | Yes, through VM service | Yes, subject to host capacity and placement rules | Only with an additional supported virtualization stack |
| All network and storage exclusively allocated? | Not implied | Not implied | Not implied |
| Guaranteed faster for every workload? | No | No | No |

**Do not confuse** a dedicated host service with any specific VM size, CPU pinning feature, isolated VM, private network, private cloud, dedicated GPU or resource reservation. They describe different properties. For example, a VM with an assigned GPU is still a VM. A physically exclusive VM may still use a hypervisor.

## 6. Cloud provider architecture awareness

The following describes service patterns, not equivalent SKUs or purchase recommendations. Product features, hardware support, region availability and terms change. For any actual deployment, verify the exact offering, date, location, account eligibility and contract before obtaining authorization.

| Provider | Native physical execution example or distinction | Virtualized dedicated tenancy example |
|---|---|---|
| Amazon Web Services | EC2 Nitro bare-metal offerings expose native host CPU execution and support selected hardware-sensitive or non-virtualized workloads. Nitro components still participate in platform I/O and management. | EC2 Dedicated Hosts reserve physical server capacity for your instances. Dedicated Instances and Dedicated Hosts differ in placement/control and billing characteristics. |
| Microsoft Azure | Physical server hardware underlies Azure infrastructure; do not infer a native bare-metal product from a VM or Dedicated Host label. Any specialized physical-server offering requires its own contract verification. | Azure Dedicated Host is a physical server allocation for one or more VMs within the applicable subscription boundary; infrastructure such as network and storage may still be shared. |
| Google Cloud | Compute Engine offers both VMs and bare-metal machine types. Bare-metal options use physical CPU and memory access without the usual guest hypervisor; supported storage, drivers and maintenance behavior differ. | VM tenancy and placement options must be checked separately from bare-metal machine types. |

For AWS Dedicated Hosts, host-based billing is an example of why the financial unit can differ from the execution unit. A host may remain billable even if you remove individual VMs. The exact lifecycle, purchasing arrangement and charges must be verified for the specific resource. Do not generalize a provider's pricing rules to other services.

A useful paper comparison uses these columns: provider; exact service; physical tenancy guarantee; guest or native kernel; supported ISA/OS; device feature required; storage and network restrictions; maintenance behavior; billing unit; documentation date; unresolved checks. Never use the word “dedicated” as the sole evidence for all of them.

## 7. Hardware access and compatibility

### 7.1 Identify the actual requirement

“Direct hardware access” is not precise enough to select a server. Ask which feature the application needs and how the software uses it. A kernel module, a CPU instruction extension, a performance counter, a GPU device, a physical socket identifier and a specific network interface are different requirements.

| Requirement | What to verify | Candidate if supported |
|---|---|---|
| Custom guest kernel | OS image support, boot policy and kernel compatibility | A VM may suffice |
| Specific CPU instruction | ISA, CPU model, exposed feature flags and software requirements | Native server or VM exposing the feature |
| Exact hardware performance counter | Counter availability and accuracy in the execution environment | Supported VM or bare metal |
| GPU computation | GPU model, usable VRAM, host RAM, drivers, runtime and device exposure | Accelerator VM or bare metal |
| Physical socket/core licensing | Written license terms and physical topology evidence | Dedicated host, bare metal or another permitted arrangement |
| Native physical execution required | Explicit application support or licensing requirement | Compatible bare-metal candidate |

A guest kernel can load supported guest kernel modules without controlling the physical host kernel. A VM does not automatically prohibit custom kernels. Conversely, running natively does not authorize you to load arbitrary drivers or modify firmware on a rented server.

### 7.2 Direct device assignment awareness

Some virtualization platforms can expose a physical device or a hardware-provided function of that device to a guest. Device assignment, often called passthrough, allows a guest driver to interact more directly with an assigned device, subject to platform support and policy. An IOMMU (input/output memory management unit) can translate and constrain device-originated memory accesses, including direct memory access (DMA). The isolation and assignment model depends on hardware, firmware, drivers and the virtualization implementation.

```text
Conventional virtual device path (illustrative)
   guest app -> guest kernel -> virtual device interface
                   -> host-side device handling -> physical device

Assigned device path (illustrative)
   guest app -> guest kernel / assigned-device driver
                   -> assigned hardware function
                   -> protected memory access (platform IOMMU)
```

The assigned-device guest remains a VM: its processor and memory execution still have a virtualization boundary. Device assignment may affect migration, sharing, reset behavior, monitoring and recovery. Do not infer that every GPU VM dedicates an entire GPU, that all passthrough devices expose every feature, or that passthrough eliminates all I/O overhead.

At this learning stage you need only recognize these mechanisms. Do not attempt device binding, firmware configuration, IOMMU reconfiguration, driver installation or privileged device inspection.

### 7.3 Compatibility checklist

Before comparing speed, confirm:

- Processor ISA (such as x86-64 or Arm64) and the exact instruction or accelerator capability needed.
- Supported operating system, version, boot method, required kernel and driver compatibility.
- Minimum CPU, RAM, device memory, disk capacity, storage persistence and network properties.
- Actual physical tenancy scope and permitted device access.
- Software support and licensing rules, including physical-core or socket requirements where relevant.
- Region, quota, allocatable capacity, authorization and total cost exposure.

A missing mandatory capability is not a small performance disadvantage. It is an eligibility failure. If a required fact is unknown, the correct status is **pending verification**, not “compatible.”

## 8. Performance, contention and resource efficiency

### 8.1 Where overhead can originate

Overhead is additional work, delay or resource consumption introduced by an implementation compared with a defined baseline. It is not a fixed percentage inherent to every VM. Examples include the virtualization software's execution, guest-to-host transitions, second-stage memory translation and virtual I/O handling. Hardware assists, efficient device interfaces and offloads may make some additional costs small. Native workloads still incur scheduling, memory translation, interrupts, device-driver work and network/storage delays.

| Area | Possible additional VM cost | Other relevant causes on both architectures |
|---|---|---|
| CPU | Scheduling delay, controlled exits and management work | Instruction mix, CPU generation, frequency, thermal limits, other processes |
| Memory | Additional translation, host allocation pressure | Cache behavior, memory bandwidth, locality and paging |
| Storage | Virtual I/O handling or queues | Disk type, caching, remote storage, filesystem and queue depth |
| Network | Virtual interfaces, switching or packet processing | Fabric congestion, network policy, physical link, remote service latency |
| Accelerators | Device virtualization or data-transfer overhead, if applicable | GPU model, memory bandwidth, software kernels and host-device transfers |

Not every VM has each cost, and many costs overlap in time. Do not add hypothetical percentages for all rows to predict real throughput. Establish a measurement baseline and observe the complete workload.

### 8.2 Shared-resource contention

Contention occurs when competing workloads demand a limited resource at the same time. A noisy neighbor is a workload whose resource consumption adversely affects another workload. It can exist between guests, within one guest, between containers, between applications on a physical server, or in shared external storage/network services.

Consider two workloads that each need 7 GiB of RAM on a machine with 16 GiB usable RAM. Suppose 3 GiB must remain available for OS and management demand. The total planned requirement is 7 + 7 + 3 = 17 GiB. This exceeds the stated usable capacity. Moving the processes to a physically dedicated host of the same capacity does not resolve that arithmetic conflict. Conversely, even when RAM capacity fits, the two workloads can compete for memory bandwidth, caches, CPU execution or I/O.

Dedicated physical tenancy may remove unrelated customers from the physical compute host under the stated contract. It does not remove contention among your own workloads or guarantee an uncontended external network. Provider resource guarantees and limits vary.

### 8.3 Provisioning time versus execution time

Provisioning is the process of acquiring and preparing an environment. A physical machine may require allocation, hardware initialization and boot. A VM may be created from an image using an existing host. Some physical offerings are automated, and some VM types have substantial initialization or availability delays. Measure rather than assume the ordering.

A job can execute faster after startup yet finish later overall if its environment takes longer to prepare. Include all relevant phases:

```text
Time to usable result = provisioning + setup + workload execution
                        + output validation + required transfer
```

This additive formula assumes the phases do not overlap. If they overlap, measure end-to-end elapsed time or calculate the relevant critical path. Teardown and billing duration may extend beyond the time to usable result; include them separately when evaluating cost exposure.

### 8.4 What to measure

| Metric | Meaning | Example unit |
|---|---|---|
| Latency | Time to complete one request or operation | ms |
| Throughput | Completed work per elapsed time | requests/s, records/s, tokens/s |
| Job completion time | End-to-end time for a specified job | s, min, h |
| Tail latency | Slow end of the request-latency distribution | p95 or p99 in ms |
| Error rate | Failed requests divided by attempted requests | % |
| Utilization | Consumption relative to a defined capacity and interval | % or resource units |
| Cost efficiency | Cost per validated completed task | fictional CU/job in this lesson |

Tail latency matters when most requests are fast but a minority are slow. The 95th percentile (p95) is a value at or below which approximately 95% of observations lie, depending on the chosen percentile method. Use a sufficiently large sample and the same calculation method. The median of repeated run times is not the same statistic as the p95 of individual request times.

For model inference, compare latency and throughput with model/version, output quality, batching, token distribution, precision and error rate held constant or explicitly accounted for. A faster answer that fails the task is not an equivalent completed workload. For training, compare a defined quality or convergence target, not only time per step.

## 9. Engineering trade-offs: security, reliability and cost

### 9.1 Compare operating responsibilities

| Consideration | VM candidate | Bare-metal candidate |
|---|---|---|
| Resource granularity | Can often choose smaller sizes suited to demand | May require allocation of a whole large machine |
| Hardware features | Limited to features exposed by the service; assigned devices may help | More native features may be available, subject to the contract |
| Setup and replication | Image-based provisioning and cloning are common, not universal | Physical initialization or specialized OS preparation may be necessary |
| Maintenance | Provider may support migration or restart, depending on type | Physical maintenance may require restart, replacement or application failover |
| Isolation | Guest boundary plus other security controls; tenancy varies | Can exclude other tenants from a host; process isolation and external services still matter |
| Management | Guest OS and application remain customer responsibilities in ordinary IaaS | Native OS, hardware-related drivers and supported configurations may require extra expertise |
| Resource efficiency | Small workloads can share hardware; capacity may scale in smaller increments | Can suit sustained large demand; unused allocated capacity can be costly |
| Pricing | Often per instance and duration, with other meters | May be per bare-metal instance or host; additional meters remain |

The table describes tendencies and trade-offs, not guarantees. In both cases confirm supported features, OS/driver lifecycle, backups, maintenance and recovery. For specialized licensing, consult the actual terms rather than extrapolating from billing units.

### 9.2 Security and failure domains

A failure domain is a set of components that can be affected together by a failure. A single physical server can fail even if it is exclusive to one tenant. Two VMs on that server have separate guest boundaries but share a physical host failure domain. Multiple applications on bare metal also share it. Separating workloads onto different hosts may reduce shared hardware-failure exposure; redundancy and recovery require further architecture design.

Bare metal can remove one provider guest virtualization layer, but it does not remove firmware, drivers, OS vulnerabilities, user-access risks, network threats or provider management components. Conversely, VMs add an isolation layer but do not guarantee perfect security. Threat-model requirements, platform assurance, patching, least privilege, approved data handling and recovery matter in both.

No security claim follows solely from a dedicated tenancy label. A provider guarantee about one physical server is not a guarantee about all data paths. Never weaken isolation or access controls to improve a benchmark.

### 9.3 Financial and utilization trade-offs

A server allocated in full can be expensive for a small or intermittent workload. A VM can be more economical when capacity is granular. For a large sustained workload, paying for an entire server can be competitive, but only after all relevant charges and operational costs are compared.

At this stage distinguish purchase or rental costs, compute duration, attached disks, data transfer, licensing, maintenance and staffing. Lesson 12 develops detailed billing and teardown awareness. The following synthetic worksheets do not authorize any expense or use actual prices.

## 10. Worked calculations and fair comparison

### 10.1 Physical capacity and dedicated-host packing

Assume a fictional dedicated VM host with 16 logical processors and 64 GiB usable RAM. The planning policy reserves 8 GiB for management and headroom. Each candidate VM needs 12 GiB guest RAM and 2 GiB additional per-VM planning overhead. Each VM has 4 vCPUs. Assume a conservative CPU admission rule allowing at most 12 configured vCPUs in total. This is an invented rule for the exercise, not a universal hypervisor limit.

```text
Memory remaining after reserve = 64 - 8 = 56 GiB
Memory per VM                 = 12 + 2 = 14 GiB
Maximum by memory             = floor(56 / 14) = 4 VMs
Maximum by CPU policy         = floor(12 / 4) = 3 VMs
Conservative admission count  = min(4, 3) = 3 VMs
```

Three VMs use a planned 8 + 3 × 14 = 50 GiB, leaving 14 GiB beyond the specified planning amounts. A fourth VM would fit the memory rule exactly but violate the CPU rule. Disk, networking, licensing and other gates could reduce the admitted count further. This worksheet does not prove a real hypervisor will allocate exactly this overhead or guarantee performance. A count of 4 vCPUs does not necessarily mean 4 exclusive physical cores.

### 10.2 Compare execution time with equivalent work

Synthetic repeated execution times for the same 120,000-record transformation, with identical inputs and validated outputs:

| Run | Native physical candidate (s) | VM candidate (s) |
|---:|---:|---:|
| 1 | 120 | 132 |
| 2 | 118 | 130 |
| 3 | 122 | 134 |
| Median | 120 | 132 |

Sort each set and select the middle value. Using each median as a representative execution time:

```text
Native throughput = 120000 / 120 = 1000 records/s
VM throughput     = 120000 / 132 ≈ 909.09 records/s

VM time increase relative to native = (132 - 120) / 120 × 100 = 10%
Native time reduction relative to VM = (132 - 120) / 132 × 100 ≈ 9.09%
Native throughput increase relative to VM = (1000 / (120000/132) - 1) × 100 = 10%
```

The percentages differ because their reference quantities differ. Use consistent denominators. These are illustrative end-to-end workload execution differences, not a measurement of isolated hypervisor overhead. Three simulated repetitions are enough for practicing median calculation, not for establishing statistical confidence or a production SLA. The fixture provides no proof about real architectures.

### 10.3 Include startup time and cost

For the same fictional workload, assume native provisioning/setup takes 180 s and VM provisioning/setup takes 30 s; other stages have zero additional duration in this deliberately simplified example.

```text
Native time to result = 180 + 120 = 300 s
VM time to result     = 30 + 132 = 162 s
```

The VM finishes sooner overall despite slower workload execution in the fixture. Now suppose the fictional compute rates are 36 CU/h for native and 18 CU/h for VM. Assume billing covers precisely the 300 s and 162 s, with no minimums or rounding; both have another 0.50 CU of hypothetical allocated charges. These assumptions are illustrative and not cloud pricing terms.

```text
Native compute = 36 × 300/3600 = 3.00 CU
Native total   = 3.00 + 0.50 = 3.50 CU
VM compute     = 18 × 162/3600 = 0.81 CU
VM total       = 0.81 + 0.50 = 1.31 CU
```

If the authorized budget for this module is zero, neither option is admitted for actual use. If a future, separately approved scenario had a 2 CU planning ceiling, the VM would pass this simplified arithmetic check and native would fail. Actual pricing, minimum billing periods, retention charges, cleanup duration, uncertainty and explicit approval still need verification. A fictional ceiling is not authorization.

### 10.4 Define a fair benchmark

A benchmark is a controlled measurement used to evaluate a workload against an objective. Design it on paper here; do not run it.

1. **Write the question.** Are you measuring the difference between execution architectures on closely matched hardware, or comparing two deployable service offerings? These are not the same experiment.
2. **Define success.** For example, at least 900 validated records/s and error rate below 1%, with a stated cost ceiling. Choose metrics before observing results.
3. **Control the workload.** Same input data, application version, dependencies, configuration, precision, batch sizes, concurrency, output-validation rules and test duration.
4. **Control resources where possible.** Same CPU model, ISA, number of available physical execution resources, RAM, device model, storage and network characteristics. Document unavoidable differences, including vCPU mapping uncertainty. If they differ materially, report an offering-level comparison, not an isolated hypervisor experiment.
5. **Control initial conditions.** Define cache state, warm-up and whether provisioning is included. Use the same measurement boundaries and timer method. Distinguish cold startup from warmed steady-state.
6. **Repeat and examine variability.** Use repeated comparable trials, alternate test order when feasible, record failures and compute appropriate summary statistics. Do not discard slow results just because they are inconvenient.
7. **Validate output and interpret.** A result must meet correctness/quality targets. Compare measured differences with the hypothesis; disclose confounding variables and uncertainty. A bottleneck hypothesis needs corroborating evidence.
8. **Enforce safety.** A future actual test requires an approved isolated environment, permitted data, explicit resource and time caps, cost admission, monitoring, stop conditions and cleanup. Never load-test public or employer systems without separate authorization.

For a simple paper record, draw columns for candidate, hardware, software version, dataset, warm-up, run ID, duration, valid work completed, errors, resource use, cost basis, evidence class and limitations. A real workload might require many more repetitions, statistical analysis or profiling; this lesson does not establish a production benchmarking methodology.

## 11. Industry applications and architectural decision methodology

### 11.1 Three requirements that lead to different decisions

| Workload | Mandatory requirement | Sensible candidate | Evidence still needed |
|---|---|---|---|
| Ordinary Python API | Supported Linux, adequate capacity, latency target, approved cost | General-purpose VM | Validated latency and error rate, compatibility, cost and authorized placement |
| Device-specific research | A named hardware feature unavailable in the supported VM configurations | Compatible bare-metal option | Actual exposure of the feature, supported drivers, authorization and a bounded test |
| Strict physical tenancy | No unrelated tenant workloads on the physical server; several separate guest OSs needed | Dedicated VM host | Written tenancy boundary, VM placement and capacity, license and external-service requirements |

For the API, a more powerful server is not automatically a better architecture if the VM meets all objectives. For research, a benchmark cannot compensate for a missing required device feature. For strict tenancy, the precise requirement matters: if it additionally prohibits guest virtualization, the dedicated-host VM fails. If the actual condition applies to the network or storage infrastructure as well as the compute host, physical-host dedication alone is insufficient.

### 11.2 Applications in AI and software engineering

- **Backend services and development environments:** VMs provide distinct OS environments and often convenient provisioning for API workloads, CI workers and integration testing. An approved container runtime can be used inside either a VM or a physical Linux server.
- **Model training:** a GPU VM with the required accelerator configuration may be suitable. A physical machine may be considered when a necessary hardware feature is not exposed or validated measurements justify the operational burden. Compare accelerator memory, compute capacity, communication and supported software; never infer faster training solely from native CPU execution.
- **Low-latency inference:** measure end-to-end latency, tail latency, throughput, errors and quality. CPU scheduling or I/O overhead may matter, but model execution, batching and queueing can dominate. A VM that meets the objective is a valid solution.
- **Specialized hardware research:** low-level counters, processor extensions and unusual device interfaces may motivate native execution. Verify capability and permitted access separately.
- **Enterprise licensing and governance:** a dedicated host may help satisfy a physical-core licensing model or placement policy. Only the applicable written license and compliance requirements establish eligibility.
- **Capacity and platform engineering:** compare useful work per allocated resource, provisioning latency, resilience, maintenance and cost. A single large server can leave unused capacity or concentrate failure risk. Multiple VMs are not automatically resilient if placed on one server.

Later modules will cover detailed accelerator architecture, measurement, orchestration, RDMA (remote direct memory access), NUMA (non-uniform memory access) and distributed clusters. Recognize these terms as possible future performance considerations, not as configuration tasks for this lesson.

### 11.3 Select an environment using gates, not marketing labels

```text
Define workload and acceptance target
                 |
     Identify OS/ISA/device requirements
                 |
     Identify tenancy and trust requirements
                 |
     Check compatibility + resource fit
                 |
     Check authorization + cost + lifecycle
                 |
        Any failed or unknown gate?
            /                  \
          Yes                   No
          |                     |
    Reject or hold       Compare trade-offs and
    pending evidence     define validation plan
                                |
                         Candidate decision
```

Do not allow a high score in convenience, price or speed to override a failed mandatory gate. Document what was rejected and why. When a particular option cannot be approved, return “no admissible option under current constraints.” A candidate decision is not permission to deploy.

## 12. Common misconceptions and evidence-based troubleshooting

| Misconception | Correct explanation |
|---|---|
| Bare metal means no virtualization of any kind. | It describes native execution of the primary OS. Process virtual memory, provider network/storage abstraction and customer-operated virtualization may still exist. |
| Dedicated host means a bare-metal guest. | A dedicated host can contain several virtual machines. |
| A VM cannot access physical devices. | Supported assignment can expose devices or functions while the guest remains virtualized. |
| A native server always outperforms a VM. | Results depend on workload, resources, implementation and measurement conditions. |
| No other tenant on the server means no contention. | Your processes and shared external services still compete for capacity. |
| A dedicated server is always secure. | OS, firmware, credentials, networks, application security and provider controls still matter. |
| Native execution eliminates process virtual memory. | OS address-space isolation still applies. |
| More vCPUs mean more dedicated physical cores. | Mapping, scheduling and resource guarantees depend on the platform. |
| A faster run proves lower hypervisor overhead. | Different CPUs, caches, software or storage can explain the difference. A controlled comparison is needed. |
| Removing VMs from a dedicated host always ends all charges. | Host, storage and other resources may remain allocated and billable. Verify lifecycle terms. |

### 12.1 Diagnostic reasoning without changing a system

Use the following method: record the symptom → identify the observation scope → propose multiple hypotheses → identify the evidence that could distinguish them → choose a safe next step → state what remains unknown. The following records are simulated; no diagnostic measurements were actually obtained.

| Observed symptom in a fictional record | Plausible hypotheses | Evidence to request from an authorized operator | Unsafe or unjustified conclusion to avoid |
|---|---|---|---|
| VM application latency increases at peak times | Application queueing, CPU scheduling, storage delays, external dependency | Time-aligned app, guest, host/provider and dependency metrics if available | “The hypervisor is definitely slow.” |
| Required hardware counter is unavailable in a guest | CPU feature not exposed, permission restriction, tool mismatch | Supported feature matrix, exact environment and approved counter policy | Bypass policy or immediately rent a server |
| Dedicated server still shows variable disk latency | Own workloads compete; remote storage path varies | Storage latency, queue and workload records, device contract | “Dedicated tenancy eliminates all contention.” |
| Native OS image fails during initialization | Unsupported image, network driver, boot method or hardware | Sanitized error message and official compatibility requirements | Modify firmware or install arbitrary drivers |
| Host invoice persists after guests are removed | Host allocation remains, storage/other charges, delayed posting | Owner-confirmed inventory and itemized billing records | Assume removal of guests ends all charges |

Guest-only data may be insufficient to isolate host contention. A utilization report needs its source, interval and denominator. If the necessary host information is not available, report the hypothesis as unverified instead of trying to access another tenant's system or changing controls.

## 13. Guided practical activity — compare bare metal and VM options on paper

**Purpose:** apply the architecture, tenancy, compatibility, performance and financial distinctions. This lesson-level exercise is not the later guided laboratory or final assessed project.

**Tools:** paper or an already available private text editor and calculator. Use only the supplied synthetic cards. Do not launch instances, contact a host, access an account, start a VM, install a driver, modify firmware or run a benchmark. No live evidence is required. If an authorized existing specification is already available, it may be considered separately and sanitized; do not collect identifying details or substitute it for the fixture without recording changes.

### 13.1 Define the options

All configurations and guarantees in the following cards are invented for the exercise, not real provider contracts. Every remote option has actual spending authorization of zero CU.

| Card | Architecture | Specification | Tenancy and feature assumptions |
|---|---|---|---|
| V | Ordinary provider VM | 4 vCPU, 8 GiB RAM, 40 GiB supported durable disk | Shared physical host; supported Linux kernel; feature F unavailable |
| D | Dedicated physical host running VMs | 16 logical processors, 64 GiB usable RAM; per-VM allocation subject to Section 10.1 rules | Exclusive compute-host tenancy under fictional contract; guest kernels; feature F unavailable to guests |
| M | Native bare-metal server | 16 physical logical processors, 64 GiB usable RAM, supported durable disk | Exclusive compute-host tenancy; Linux and feature F supported by assumption |

Feature F is a fictional low-level capability; it is not a real device model or instruction. The exercise deliberately separates compatibility from performance. No local machine is assumed to meet the workload requirements.

### 13.2 Trace the boundaries

Draw V, D and M using the diagrams above. For each card mark the application, OS kernel, physical CPU/RAM, device path, virtualization layer if present, and provider control plane. Mark whether the physical host can be shared with unrelated tenants. Do not draw external network and storage as exclusive unless the card expressly guarantees that.

**Expected result:** V and D execute as guest VMs; M executes natively. D and M have exclusive physical compute-host tenancy under the fictional contract. All remain subject to provider policy and other service boundaries.

### 13.3 Match workload requirements

| Workload | Requirements |
|---|---|
| API | 4 vCPU, 6 GiB application/OS planned demand, supported Linux, no feature F, no strict tenancy; target p95 latency at most 100 ms |
| Research | Feature F is mandatory; at least 24 GiB RAM; supported Linux and driver; no requirement for multiple guest kernels |
| Regulated test environment | Three separate guest OSs, each needing 4 vCPU and 12 GiB guest RAM; exclusive physical compute-host tenancy; external-service compliance still to be established |

Work through the compatibility and capacity gates. For D use the overhead, reserve and configured-vCPU policy from Section 10.1. For M do not assume an additional approved hypervisor exists. For V the synthetic RAM is sufficient for the stated 6 GiB planned demand, but actual workload performance is not yet known.

**Expected reasoning:** API → V is a reasonable technical candidate subject to storage/network, authorization, and measurement gates. Research → V and D fail feature F; M is a candidate on the stated fictional capabilities. Regulated test → D admits three guests under the synthetic rules, while V fails the tenancy condition and M alone lacks the required guest boundaries. D's external-service compliance remains unknown, so it cannot yet be approved.

### 13.4 Evaluate a simulated performance record

For the API, assume an offering-level comparison using the same request dataset, software version, load and output validation. The two candidate configurations are not hardware-matched. The synthetic values represent p95 request latency summaries from three fictional trials under the same calculation method, not p95 of pooled requests.

| Trial | V p95 (ms) | M p95 (ms) | V error rate | M error rate |
|---:|---:|---:|---:|---:|
| 1 | 91 | 83 | 0.1% | 0.1% |
| 2 | 95 | 81 | 0.2% | 0.2% |
| 3 | 93 | 85 | 0.1% | 0.1% |

For this exercise require p95 at most 100 ms and error rate below 1% in every trial. Assume equal output validation. Compute the median of each trial's p95 statistic; separately check each trial against both targets.

**Expected result:** V median of p95 summaries = 93 ms; M = 83 ms. Both pass the fictional latency and error targets in every trial. M's median summary is 10 ms lower, but that does not justify claiming that virtualization accounts for the difference or that either offering meets a production SLA. With other requirements equal, the lower-granularity V remains a candidate; a final cost/reliability comparison is missing.

### 13.5 Apply the financial and evidence gates

Use the fictional 3.50 CU native and 1.31 CU VM totals from Section 10.3 only as a separate illustrative job-cost comparison, not as API service pricing or D's host price. The actual module authorization is zero. Therefore V, D and M are not admitted for any live remote execution; D also has unresolved external-service compliance and cost information.

Create a decision record with these fields:

```text
Workload ID:
Required kernel / ISA / devices:
Physical tenancy and external-service requirements:
Candidate and rejected alternatives:
Resource calculation / units / assumptions:
Evidence of compatibility and performance:
Remaining uncertainty / required validation:
Cost and authorization decision:
Cleanup plan if a future approved exercise creates resources:
Evidence class:
```

Record synthetic specifications and measurements as **Simulated**, derived arithmetic as **Calculated from simulated inputs**, official service descriptions you actually read as **Documented**, any genuine authorized observations as **Observed**, and missing facts as **Unknown/blocked**. Do not use the label Observed for the example tables.

### 13.6 Verify the learning outcome

Redraw the architecture without notes. Explain one reason each option might be rejected. State at least two metrics and two benchmark controls, and explain why native execution and physical tenancy are separate. Verify that your financial decision is denial for all actual remote options. Record “No live resources created by this exercise” only if true; this statement is not an audit of unrelated cloud accounts. No teardown command is needed for a paper activity.

## 14. Independent practice

Complete these tasks without copying Section 13. Use your private learning journal, draw diagrams where requested, and compare with the answer guide only afterward. All input values and workloads are hypothetical.

### Exercise 1 — Classify architectures

Draw (a) a shared host with two customer VMs, (b) a dedicated host with two VMs belonging to one customer, (c) an exclusively allocated bare-metal server with two application containers and no customer hypervisor. Label kernel ownership and what physical tenancy does and does not establish. Does the second environment cease being virtualized? Do the containers in the third each have their own kernel?

### Exercise 2 — Changed capacity planning

A fictional host has 48 GiB usable RAM, with 8 GiB reserved. Each VM needs 9 GiB guest RAM and 1 GiB overhead; each has 3 vCPUs. A policy permits at most 10 configured vCPUs across all these guests. Calculate memory and CPU admission counts, the combined maximum, and remaining planned RAM at that maximum. State one unverified resource constraint.

### Exercise 3 — Compatibility before performance

An approved design investigation needs a particular hardware counter and a separate guest kernel. A supported VM exposes the required counter, and a physical server does too. A colleague insists native execution is mandatory. Explain whether that claim follows. Change the facts: the only VM offering does not expose the mandatory counter. Explain why an approved native candidate still needs an additional plan to satisfy the separate-guest-kernel requirement. No configuration is to be performed.

### Exercise 4 — Compare workload completion and cost

A synthetic workload processes 60,000 valid records. Native execution takes 60 s and VM execution 75 s. Provisioning/setup takes 90 s for native and 15 s for VM, with no overlap or other elapsed phases. Fictional compute rates are 48 CU/h and 24 CU/h respectively; assume exact continuous billing over the total durations. Add 0.40 CU to each for other charges. Calculate both execution throughputs, VM execution-time increase relative to native, total elapsed times and total costs. A hypothetical ceiling is 1.5 CU. Which passes the arithmetic? What actual action is permitted under the zero-spend rule?

### Exercise 5 — Design a controlled comparison

A team claims that a physical server is twice as fast as a VM after one run on different CPU models and different input datasets. Identify at least four confounders or missing controls. Design a paper benchmark with two performance metrics, a correctness criterion, consistent warm-up and repeated runs. Distinguish an architecture-level comparison from an offering-level comparison and write a qualified conclusion.

### Independent exercise answer guide

1. (a) and (b) have separate guest kernels and virtualization layers; the difference is tenancy. (c) has one native Linux kernel shared by ordinary Linux containers, subject to isolation mechanisms. Exclusive host allocation does not establish exclusive networks/storage, security or absence of internal contention.
2. Memory count = floor((48 − 8)/(9 + 1)) = 4; CPU count = floor(10/3) = 3; admit at most 3 under the two stated rules. Planned consumption = 8 + 30 = 38 GiB; remaining = 10 GiB. Disk, network, licensing, physical CPU mapping or actual provider capacity are examples of unverified conditions.
3. If the supported VM exposes the required counter and provides a guest kernel, it can be a candidate; native execution is not inherently required. If no available VM exposes the counter, the native machine may satisfy the hardware feature, but does not automatically supply an additional separate guest kernel. A supported customer-controlled virtualization design would need to expose the counter to the intended workload, satisfy both requirements and obtain approval. If those conditions cannot be met, record no admissible option.
4. Native throughput = 60,000/60 = 1,000 records/s; VM = 60,000/75 = 800 records/s. VM execution-time increase = 15/60 × 100 = 25%. Total durations = 150 s and 90 s. Native cost = 48 × 150/3600 + 0.40 = 2.40 CU; VM = 24 × 90/3600 + 0.40 = 1.00 CU. Only VM passes the hypothetical 1.5 CU arithmetic ceiling. Neither may be provisioned under actual zero-spend authorization.
5. CPU model, dataset, software/runtime configuration, concurrency, storage, cache state, warm-up, repeat count and output quality are possible confounders or missing controls. A valid plan states objectives, matches conditions where feasible, records differences and repeats trials. The existing evidence cannot establish a universal speed ratio or isolate virtualization overhead. A comparison of different deployable offerings can be useful if explicitly labeled, but is not a controlled architecture-only experiment.

## 15. Knowledge assessment

Answer the questions closed-book, giving both a conclusion and a reason. Use diagrams for Questions 1, 2 and 6. Show units and intermediate calculations for Questions 11–14. The answer guide follows the questions.

### 15.1 Questions

1. Define bare-metal execution and draw the native OS-to-hardware relationship.
2. Draw a VM's relationship to physical hardware and identify the guest kernel.
3. Why can a provider-managed bare-metal instance still use cloud network and storage services?
4. Does process virtual memory imply a hypervisor is present? Explain.
5. Distinguish physical tenancy from virtualization architecture.
6. Draw two VMs on a dedicated host. What failure domain do they share?
7. Does direct device assignment turn a VM into bare metal? Why?
8. A workload requires a custom supported guest kernel. Must it run natively?
9. What three independent facts should you verify when a workload requires a GPU?
10. Why does exclusive physical-server tenancy not eliminate resource contention?
11. A host has 32 GiB usable RAM, 8 GiB reserved, and each VM needs 5 GiB RAM plus 1 GiB overhead. What is the maximum by this memory rule?
12. The host in Question 11 also permits only 7 configured vCPUs and each VM needs 2. What is the combined admission count?
13. Native completes 24,000 records in 40 s and a VM completes them in 48 s. Calculate both throughputs and the VM's time increase relative to native.
14. Native setup takes 50 s; VM setup takes 10 s. Using Question 13, calculate the total times to result assuming sequential phases and no extra duration. Which finishes first?
15. Name two performance metrics and at least two controlled benchmark conditions.
16. Why is one benchmark run on different CPUs not proof of isolated hypervisor overhead?
17. A normal API meets its requirements on a VM. Is bare metal necessary solely for performance? Explain.
18. A policy requires physical exclusivity and several guest kernels. Which type of candidate should you investigate first? What remains to verify?
19. A dedicated host's VMs have been removed. Can you declare that all charges have stopped?
20. A native server passes every synthetic compatibility and performance test, but its price and spending authorization are unknown. What is the correct deployment decision?

### 15.2 Answer guide

1. The primary OS executes on assigned physical CPU/memory without the ordinary guest CPU virtualization layer. Drivers, system calls, permissions and firmware still exist. The sketch must show app/userspace → native OS → hardware as a responsibility map.
2. App and guest OS see virtual CPU, memory and devices; virtualization mechanisms coordinate access to hardware. A separate guest kernel manages guest processes.
3. Removing the guest CPU virtualization layer does not remove provider control planes, offload devices, logical networks or network-attached storage.
4. No. Process virtual memory is an OS/hardware address translation and isolation mechanism used on native machines and in VMs.
5. Tenancy defines who may share a resource; virtualization defines how a guest executes and accesses hardware. Dedicated VMs are possible.
6. Both guest kernels run above the virtualization layer on the same physical server. A server failure can affect both guests.
7. No. Device assignment can expose a device or function, while CPU and guest memory remain virtualized. Hardware and isolation support are required.
8. No. A VM can support a guest kernel, provided its OS, image, boot and platform requirements are satisfied.
9. For example: exact GPU model and usable device memory; driver/runtime compatibility; exposure/assignment or sharing arrangement. Host RAM, interconnect, authorization and capacity are further checks.
10. Your own workloads and common infrastructure can contend for CPU, memory, I/O or network capacity. Tenancy only addresses the defined physical placement boundary.
11. floor((32 − 8)/(5 + 1)) = floor(24/6) = 4 VMs by memory alone.
12. CPU policy permits floor(7/2) = 3; min(4, 3) = 3 VMs before other gates.
13. Native = 24,000/40 = 600 records/s; VM = 24,000/48 = 500 records/s. Relative time increase = (48 − 40)/40 × 100 = 20%.
14. Native = 50 + 40 = 90 s; VM = 10 + 48 = 58 s. VM finishes first in this fixture, even though its execution phase is longer.
15. Latency and throughput are valid metrics; use the same input data, workload version, resource conditions, warm-up and repeated trials. Any two suitable controls and two metrics meet the minimum, but the actual plan should address all major confounders.
16. CPU generation, workload, caching and other differences could explain the result. Without matching conditions and repeated observations, causal attribution is unjustified.
17. No. A VM that meets requirements is a valid candidate; assess cost, reliability, security and other mandatory gates before changing architecture.
18. A dedicated VM host may satisfy both conditions. Verify the precise tenancy contract, capacity and placement, supported guest types, cost and any additional data/network/storage compliance obligations.
19. No. The physical host or other resources may still be allocated and billable. Verify each resource lifecycle and actual reconciled charges through authorized processes.
20. Deny deployment or hold pending explicit approval and verified exposure. Synthetic technical success does not grant authorization or prove actual compatibility.

## 16. Mastery verification and transition

Use the following checklist in `learning-notes.md` before advancing:

- [ ] I can explain the distinction between native execution, a shared-host VM and a dedicated-host VM without referring to notes.
- [ ] I can draw CPU, memory, disk and network boundaries and distinguish provider-managed I/O from the guest CPU virtualization layer.
- [ ] I can explain why device assignment and native CPU execution are different properties.
- [ ] I can select a candidate for an ordinary API, device-specific research workload and strict-tenancy workload, giving a reason and identifying unresolved evidence for each.
- [ ] I can calculate memory and CPU policy admission, execution throughput, relative time differences, total time and fictional cost exposure.
- [ ] I can design a fair benchmark using at least two metrics, controlled hardware/software/workload conditions, consistent warm-up, repeated runs and output validation.
- [ ] I can distinguish simulated records, calculated estimates, documented facts, observed data and unknowns.
- [ ] I can explain why neither dedicated tenancy nor native execution guarantees security, performance, availability or affordability.
- [ ] I can deny an unauthorized deployment even when its simulated technical results pass.

A suggested lesson-level practice score is 34/40: one point for each correct conclusion and one for its explanation or calculation. Questions 5, 7, 18, 19 and 20 must be fully correct; these test architectural distinctions and admission decisions. This is a proposed self-study check, not a replacement for the module's actual assessment contract. Complete the guided activity and all independent exercises. If you make an error, correct it in your own words and retry with changed inputs. Do not claim mastery solely because you read the answer guide. Conceptual mastery does not demonstrate live server provisioning, benchmarking or operational competence.

Revisit your initial two-sentence definition from Section 2. A strong explanation should identify which OS owns the execution context, who may share the physical host and what further evidence determines workload suitability. If you can justify the three roadmap scenarios and define a valid comparison, you have established the intended foundational understanding.

**Next lesson:** `11-remote-computers-ssh-and-key-based-access-concepts.md`. You will study remote execution, encrypted SSH channels, server host identity and client authentication. Do not start a remote connection or create credentials as part of this lesson.
