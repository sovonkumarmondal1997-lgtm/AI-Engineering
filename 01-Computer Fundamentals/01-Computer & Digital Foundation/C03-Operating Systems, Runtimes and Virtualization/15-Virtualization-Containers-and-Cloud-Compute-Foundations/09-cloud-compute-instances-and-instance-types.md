# Lesson 09 — Cloud Compute Instances and Instance Types

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C03-Operating Systems, Runtimes and Virtualization/`  
**Module:** `15-Virtualization-Containers-and-Cloud-Compute-Foundations/`  
**File:** `09-cloud-compute-instances-and-instance-types.md`

**Learning mode:** Theory, architectural reasoning, paper-first practical work and closed-book assessment. No cloud account, payment method, live deployment, new installation or remote connection is required.

## 1. Introduction

Until now, you have studied computers that execute programs directly, through virtual machines, or within containers. In each case, an actual processor executes instructions, memory holds active data, storage retains files and network interfaces carry traffic. Cloud computing does not eliminate those physical components. It changes how computing resources are provided, selected, operated and paid for.

Imagine that your workstation can process a small dataset but cannot accommodate a much larger dataset. Purchasing another machine might take time, require maintenance and leave you with unused hardware after the task ends. A cloud compute service can provide access to suitable capacity for an authorized period, subject to compatibility, availability and financial constraints. You still need to determine what resources the workload requires and how the resulting environment will be controlled.

The central question of this lesson is not “Which cloud machine is the most powerful?” It is “Which execution environment satisfies a defined workload's requirements, and what evidence and approvals are necessary before using it?” A powerful but incompatible, unavailable, insecure or unaffordable machine is not a suitable choice.

### 1.1 From local execution to remote execution

```text
Local execution                         Cloud execution
----------------                        -----------------------
Your application                        Your application
       |                                       |
Local operating system                  Remote operating system
       |                                       |
Local physical or virtual hardware      Allocated virtual hardware
       |                                       |
Your physical computer                  Provider infrastructure
                                               ^
Your workstation ---- authorized network -----+
```

In the remote case, your workstation may submit a request, display a terminal or receive results. The remote application normally consumes the remote machine's resources. Your local computer still consumes resources for its own client, networking and local activities. A remote job does not automatically gain access to your local files or GPU.

A cloud VM can host a native guest process or a container. The cloud describes a way of providing infrastructure, not a new kind of application execution. Keep the distinction between location, isolation and packaging from Lessons 05–08.

## 2. Prerequisites and learning objectives

### 2.1 Readiness check

| Prior knowledge | Check before proceeding |
|---|---|
| Lessons 01–03: host, guest, hypervisor and virtual hardware | Can you draw the CPU, memory, disk and NIC paths of a VM? |
| Lesson 04: ISA and emulation | Can you explain why an x86-64 executable is not automatically compatible with an Arm64 guest? |
| Lessons 05–07: containers, isolation and images | Can you distinguish a container image from an OS boot image and a container from a VM? |
| Lesson 08: kernel ownership | Can you identify the kernel servicing Linux processes inside a remote Linux VM? |
| Earlier Modules 02, 04–06, 08–10 | Can you distinguish GiB and GB, capacity and utilization, RAM and disk, and process and OS? |
| Earlier Modules 13–14 | Can you explain IP addressing, routing, ports, authentication, authorization and least privilege? |

Write an initial two-sentence explanation of cloud compute in `learning-notes.md`. If you confuse cloud storage with RAM or cloud access with administrator privileges, revise the relevant prerequisite before continuing.

### 2.2 Learning objectives

By the end of this lesson you should be able to:

- Define cloud compute, infrastructure as a service (IaaS), compute instance, machine family, instance type and OS image.
- Draw the provider control plane, workload data plane, guest environment and physical infrastructure boundaries.
- Explain how region, zone, quota, capacity and compatibility affect instance selection.
- Interpret vCPU, RAM, accelerator, device-memory, storage and network specifications without treating them as measured performance.
- Compare general-purpose, compute-, memory-, storage- and accelerator-oriented configurations.
- Create a workload requirement card and a three-provider comparison using dated catalog information and consistent requirements.
- Calculate conservative resource requirements, identify an inadequate GPU configuration and explain uncertainty in estimates.
- Explain instance lifecycle, retained storage, shared responsibility and financial admission without launching any resources.
- Reject an environment when compatibility, authorization, cost, security or other mandatory evidence is missing.

### 2.3 Scope boundary

This lesson teaches the reasoning needed to select candidate compute resources. It does not teach console provisioning, cloud CLI commands, infrastructure as code, Kubernetes, detailed networking or IAM policy design, GPU scheduling, distributed training, high availability implementation, or advanced cloud cost optimization. Lesson 10 compares bare metal with virtualized compute. Lesson 11 covers remote identity and SSH concepts. Lesson 12 expands quotas, billing and spending controls. Keep deeper implementations for those lessons and later disciplines.

## 3. Cloud computing and infrastructure as a service

### 3.1 What the cloud provides

Cloud computing is a service model in which computing capabilities are made available through a network and managed as a pool of resources. Cloud systems commonly support on-demand requests, resource pooling, elasticity and metering. These properties help a customer obtain and release capacity without acquiring every physical server individually. They do not imply unlimited resources, guaranteed immediate availability, or zero cost.

A provider operates infrastructure such as data centers, servers, storage systems and networking. Software services maintain inventories of resources and coordinate authorized allocation and release. Customers interact with the service through interfaces such as a management console or API. A console is simply one interface; it is not the computer executing the workload.

Consider a data utility that runs once every month. The organization might own a server or rent a compatible VM during the job. Renting can reduce the need for dedicated equipment but adds dependency on network connectivity, service terms, quotas, price and access controls. Whether it is cheaper depends on the actual workload, retained resources and commercial arrangement.

### 3.2 IaaS, PaaS and SaaS at recognition level

| Service model | Customer typically controls | Provider typically operates | Example category |
|---|---|---|---|
| Infrastructure as a service (IaaS) | Guest OS, applications, workload data, applicable storage and network settings | Physical infrastructure and virtualization/service mechanisms | Cloud VM service |
| Platform as a service (PaaS) | Application, data and exposed configuration | Underlying infrastructure and much of the application runtime/platform | Managed application platform |
| Software as a service (SaaS) | Use of the application, data and permitted settings | The application service and underlying platform | Hosted productivity application |

The exact responsibilities depend on the product contract. The VM services discussed here are primarily IaaS examples. A managed model API, where a customer sends input and receives predictions, is not the same as renting a GPU VM. In the latter, the customer generally needs to manage the software stack and model execution. Both may run on similar underlying infrastructure, but the exposed interface and responsibilities differ.

### 3.3 Elasticity versus scalability

Scalability is the ability of a system to handle increased work through suitable resources or architecture. Elasticity refers to adjusting allocated resources in response to changing demand. A cloud platform can offer mechanisms for adding, resizing and releasing compute, but the application must be designed to use them. A single-threaded program may not accelerate on a larger machine, and a stateful application may require coordinated migration when resized. Neither cloud provisioning nor scaling is proof of improved performance.

A fixed allocation can still be sensible for a small predictable job. Automatic scaling is a later engineering topic, not a requirement for this module.

## 4. Compute instances and their architectural components

### 4.1 What is a compute instance?

A compute instance is a provisioned execution resource with a defined configuration and lifecycle. In the ordinary VM case, the provider makes a virtual machine available to the customer. The VM has guest-visible processors, memory, storage interfaces and network interfaces. Some services also offer bare-metal instances; therefore the term instance does not always mean a virtual machine. Lesson 10 develops that distinction.

The instance type (AWS terminology), VM size (Azure terminology), or machine type (Google Cloud terminology) specifies a resource configuration or set of capabilities. The operating system image supplies the software required to boot the environment. They are different selection dimensions. For example, a compatible Linux image can often be used with several machine sizes, and a machine size can support multiple compatible OS images.

| Component | Meaning and responsibility |
|---|---|
| Instance identity | A provider-assigned resource identity used to manage a particular instance. Not interchangeable with a hostname or IP address. |
| Instance type / size / machine type | Guest-visible compute configuration and supported features. |
| OS image | Bootable software template, including OS and possibly additional packages or boot configuration. |
| vCPU | Guest-visible processor execution context. |
| Guest RAM | Memory allocated to the VM; usable application memory is lower when system components consume memory. |
| Accelerator | Specialized execution device, if supported and allocated. |
| Boot disk | Storage containing the guest OS and boot-related files. |
| Data disk | Storage intended for application or dataset files. |
| NIC | Network interface through which the guest communicates according to configuration. |
| Region and zone | Placement scope relevant to service support, connectivity and failure domains. |
| Access controls | Rules governing management requests and workload access. |

An OS image is not a running instance. It is also not a guarantee that any program will run, and an OS image's version, publisher, security updates and license need attention. A container image from Lesson 07 ordinarily contains an application filesystem and metadata rather than an independent bootable guest OS/kernel. Cloud VM images and container images may be used together: an OS image boots the VM, then a compatible runtime inside that VM prepares a container from an application image.

### 4.2 Architecture of a typical cloud VM

```text
Customer application / container (optional)
                     |
               Guest user space
                     |
                Guest kernel
                     |
       +-------------+-------------+-------------+
       |             |             |             |
     vCPUs        Guest RAM     Virtual disk    Virtual NIC
       |             |             |             |
       +-------------+-------------+-------------+
                     |
     Virtualization, device and provider I/O mechanisms
                     |
       +-------------+-------------+-------------+
       |             |             |             |
  Physical CPU   Physical RAM   Storage system  Network fabric

Optional accelerator allocation: guest driver/runtime -> exposed device
```

The diagram is a generic teaching model, not a specification for every provider. A virtual disk might be backed by a remote block-storage service, local storage or another supported implementation. A virtual NIC can connect to a software-defined network and physical networking infrastructure. Devices can be exposed through emulation, virtualization-aware interfaces or other mechanisms from previous lessons. The guest does not necessarily own a dedicated physical CPU, storage device or NIC.

### 4.3 Physical capacity still matters

If a provider advertises a machine type with 4 vCPUs, this is a specification of the guest's execution resources, not a promise of four dedicated physical cores. Processor architecture, hardware threading, scheduling, machine generation and provider-specific definitions matter. Some machine types expose one hardware thread per vCPU; others have different mappings. Some allow shared or burstable CPU use. Always read the actual offering's specification.

The same principle applies to memory. A VM with 8 GiB configured RAM may have less than 8 GiB available to the application after guest OS overhead and other processes. A cloud platform cannot remove the finite physical limits from Lesson 03; it manages resource allocation across a larger infrastructure.

## 5. How cloud compute works internally

### 5.1 Control plane and data plane

The control plane is the management layer that coordinates resource requests and configuration. The data plane is the workload-serving path where the running application executes instructions and exchanges application data. These are logical responsibilities; provider implementations may distribute them across many services.

```text
MANAGEMENT / CONTROL PLANE
Authorized customer
    |
Console / API request (desired configuration)
    |
Identity, authorization and policy checks
    |
Request validation: image, size, placement, quotas and dependencies
    |
Capacity selection and resource provisioning
    |
Operation status / resource state
    |
    v
Provisioned VM and associated resources
    ^
    |
WORKLOAD / DATA PLANE
Authorized client -> network path -> guest app -> CPU/RAM/device/disk
```

These checks are conceptual, not a guaranteed internal provider sequence. A real request may be asynchronous, involve multiple control services or fail after partially creating dependent resources. The provider can reject invalid, unauthorized or unfulfillable requests. A successful management operation is not by itself proof that the application started correctly, that its dependencies are reachable or that its performance target is met.

### 5.2 From request to workload execution

1. The customer defines the desired machine characteristics, placement, image, storage and network requirements.
2. An authorized identity submits the request through an approved management interface.
3. Management services check applicable permissions, policies, parameters, quota and availability of required resources.
4. Eligible capacity is selected and the execution environment and dependencies are prepared. In a typical VM deployment, virtual devices and guest memory are presented to a guest that boots from the chosen OS image.
5. The guest initializes software and network settings. Guest startup can fail despite successful infrastructure allocation.
6. The application is started by an appropriate authorized mechanism. It executes on the guest CPU or supported accelerator, subject to its resource and OS boundaries.
7. Status and resource meters can be collected separately. Application health, observed performance, and billing state require their own evidence.

Compare a local VM manager with the cloud control plane: both coordinate desired VM configuration, but a cloud platform additionally manages remote capacity pools, networked storage, identity, service limits and metering. Do not infer details of a provider's scheduler from this simplified diagram.

### 5.3 Three different notions of success

| Notion | Question | Counterexample |
|---|---|---|
| Provisioning success | Was the requested infrastructure created? | VM exists but OS initialization failed. |
| Runtime health | Is the intended software running correctly? | Application starts but cannot access its required dataset. |
| Workload success | Did the job produce correct results within its constraints? | A job completes but returns incorrect predictions or misses its latency target. |

A fourth independent question is financial compliance: did the workload remain within authorized spending and were retained resources accounted for? Never infer it from a green health indicator.

### 5.4 Example: batch data processing

An approved team might plan a remote VM to process a synthetic CSV dataset. A management operation creates the intended VM and disk. The workload reads records, transforms them and writes output. The control plane's creation status does not prove the output exists. The guest must complete the program, validate the output and arrange authorized persistence. If the application stops, the VM may still be running and allocated. This is why application lifetime and resource lifetime are tracked separately.

## 6. Regions, zones and placement

### 6.1 Region

A region is a provider-defined geographical deployment area. Region choice can affect network latency, allowed data location, service catalog, price and access to specialized hardware. It is not enough to choose the region that appears geographically closest to the learner. Organizational policy, client location, data residency and dependencies may be more important.

### 6.2 Zone

A zone or availability zone is a provider-defined deployment and failure-isolation area within a region. The physical implementation varies. Zones are not necessarily single data centers. Some regions or service offerings may lack zone support. Multiple zones are useful building blocks for resilience, but merely selecting a zone does not make one VM highly available.

```text
Provider infrastructure (illustrative)
  Region A
    Zone A1: compute pool, compatible zonal storage
    Zone A2: compute pool, compatible zonal storage
  Region B
    Zone B1: compute pool, compatible zonal storage
    Zone B2: compute pool, compatible zonal storage
```

An instance can depend on resources with different placement scopes. A zonal disk often must be attached to a compatible instance in the same zone; other storage products can have regional or different placement behavior. Images, networks, disks and quotas may have different scoping rules. Never assume they all follow the same global namespace.

### 6.3 Catalog support is not capacity

Imagine a provider offers GPU type X in Region A, but only some zones support it. Your team wants Zone A1. It must check whether the exact machine is offered there. Even when it is supported, the account might lack quota or the provider might lack allocatable hardware at that moment. Conversely, a quota in a region does not prove a machine is offered there.

Do not automatically change zones or regions in response to a failure. Data residency, latency, disk attachment and policy requirements may prohibit that move. A different region might also have a different price. A permitted alternative must be evaluated again.

### 6.4 Failure-domain intuition

A single running VM remains a single execution environment and can fail. Spreading independent application instances across failure domains is a possible design technique, but it requires appropriate traffic management, data consistency and recovery design. Those mechanisms are outside this lesson. For now, identify the location of resources, the dependence on that location and the consequence if they become unavailable.

## 7. Read the resource specification before selecting a machine

### 7.1 CPU resources

The vCPU count is a useful sizing dimension when paired with a workload's parallelism, processor architecture and performance requirements. A CPU-bound program may benefit from additional CPU capacity, but if it uses only one execution thread or waits on disk, increasing vCPUs may have little effect.

A general-purpose or compute-oriented family may offer several sizes. Some general-purpose machines use CPU credit or shared-core models. They can be suitable for intermittent work but may have baseline limits, variable performance or additional charges depending on the offering and mode. Do not infer sustained CPU performance from a temporary burst figure.

### 7.2 Memory resources

RAM supports active code, data, kernel state, buffers and caches. A data-processing workload can require much more RAM than its input file size. A compressed file may expand in memory; a join or sort can create intermediate data structures; multiple workers can duplicate objects. The VM must have enough memory for the entire concurrent working set, not just the raw dataset.

Distinguish:

- **Configured RAM:** the machine's advertised allocation.
- **Guest-visible RAM:** memory reported by the guest under its OS and environment.
- **Application memory budget:** the portion intended for the application after system and other workload requirements.
- **Actual consumption:** measured usage, interpreted with the metric's definition and sampling window.
- **Container memory limit:** a separate control on a process group within the execution host; it is not extra RAM.

A high memory-to-vCPU ratio is useful for some in-memory databases, large joins or caches. It is not a universal recommendation for every data pipeline.

### 7.3 Accelerators and device memory

A GPU is a specialized processor that can perform many operations in parallel. Other accelerators, such as specialized ML devices, have their own supported software stacks and execution models. The existence of an accelerator does not mean arbitrary Python code automatically executes on it. The application needs compatible drivers, libraries, operations and software configuration.

**VRAM (device memory)** is memory available to a GPU workload. Many GPUs have their own device-local memory; some architectures have different memory arrangements. For this lesson, treat independently advertised GPU memory and guest system RAM as separate resource budgets unless the specific architecture documents another model.

```text
Guest system RAM                         GPU device memory
+-----------------------+                +-----------------------+
| Input data, OS        |                | Model weights         |
| Python runtime        |  data transfer | Active tensors        |
| preprocessing buffers | <------------> | Temporary workspace   |
+-----------------------+                +-----------------------+
        CPU                                    GPU operations
```

For a machine with two GPUs, each with 8 GiB device memory, do not assume a single 12 GiB allocation can fit. Device memory is usually allocated per device. A supported multi-device execution strategy may distribute workload state but is not guaranteed and has overhead. Later lessons teach GPU architecture and later disciplines teach distributed training.

### 7.4 Storage resources

Storage capacity, throughput, IOPS and latency are distinct. Capacity describes how many bytes can be retained. Throughput describes transferred bytes per unit time. IOPS measures I/O operations per second under defined conditions. Latency describes the time for an operation. A large disk can still be too slow for a workload's I/O pattern.

A VM often needs both boot storage and workload data storage. Some instance types include or support temporary local storage. Others use separately provisioned block storage. The storage service and machine type can each impose bandwidth or IOPS limits. A disk rated for high throughput does not guarantee the VM can deliver that throughput end to end.

| Storage category | Common use | Main caution |
|---|---|---|
| Boot disk | Guest OS and required startup files | Deletion/retention policy must be known. |
| Persistent block storage | Datasets, outputs, checkpoints | Can have independent billing and lifecycle; not automatically a backup. |
| Temporary local storage | Rebuildable cache, intermediate spill, scratch space | Data may disappear during lifecycle events. Never store the only valuable copy. |
| Object storage (recognition only) | Separately managed dataset/artifact objects | Not the same interface as an attached block disk. |

### 7.5 Networking resources

Virtual NICs connect an instance to configured networks. Actual reachability depends on address assignment, routes, firewall rules, network policy, guest software and the destination. A public IP is not required for every workload; some approved workloads can operate through private network paths. Do not open public ports or request external IP addresses merely to test a concept.

Network bandwidth is often given in Mbps or Gbps, whereas disk throughput may be in MB/s or MiB/s. Lowercase `b` denotes bits; uppercase `B` denotes bytes. The actual throughput is influenced by the source, destination, protocol overhead, congestion and VM limits. A listed maximum is not a guaranteed sustained rate.

### 7.6 Specification interpretation checklist

When reading a catalog, record architecture, CPU count and model or performance policy; system memory and units; accelerator model/count/memory per device; supported OS image/boot type; disk interfaces, capacity and performance ceilings; network limits; placement scope; and any lifecycle or feature restrictions. Mark unknown fields instead of deriving them from similar-looking names. A family name is not a complete specification.

## 8. Instance families and workload characteristics

### 8.1 Family, generation, series and size

Cloud providers organize machine configurations into groups to make selection easier. A family often emphasizes a workload characteristic; a generation or series can distinguish hardware platforms or feature sets; a size defines a particular allocation within an offering. Terminology and naming conventions are provider-specific. For example, AWS calls a grouping such as C7i an instance family, while Google Cloud uses machine family for a broad workload category and machine series for a group such as N2. Azure uses size families and series.

Increasing a size within a series often changes several resources together. It may increase RAM, vCPU count and applicable network or storage limits. A suffix may identify a feature, processor variation or storage option, but suffix meanings are not universal. Never decode a name by analogy with another provider.

### 8.2 Generic categories

| Workload-oriented category | Main design emphasis | Candidate workload | What to verify |
|---|---|---|---|
| General-purpose | Balance of CPU, RAM and network resources | Backend API, small data utility, development worker | Sustained CPU demand, memory headroom, burst behavior |
| Compute-optimized | CPU performance relative to other resources | Parallel encoding, CPU-intensive transformation, simulation | ISA, CPU features, parallelism, memory sufficiency |
| Memory-optimized | Higher memory capacity or ratio of RAM to CPU | Large in-memory joins, caches, database working sets | Peak working set, memory bandwidth, contention |
| Storage-optimized | Storage bandwidth, IOPS, latency or local capacity | I/O-intensive analytics, scratch-heavy workloads | Durability, local versus remote storage, VM-level I/O limits |
| Accelerator-oriented | Supported GPUs or other specialized devices | Compatible ML training/inference, graphics and parallel numerical work | Device model, count, memory per device, drivers, host RAM |

Some providers additionally classify machines for high-performance computing, network-intensive workloads, confidential computing or other requirements. These categories are not mutually exclusive performance properties. A GPU instance can also have high CPU and network capacity. A storage-oriented machine may have substantial RAM. Start with the workload's actual bottleneck rather than the category name.

### 8.3 When a family is appropriate

Consider three applications:

1. A small web API performs short bursts of ordinary CPU work. A general-purpose configuration may be a reasonable first candidate. If the service has sustained heavy demand, verify the baseline CPU performance and avoid relying on temporary bursts.
2. A batch utility transforms a dataset with many independent calculations. A compute-oriented configuration may be appropriate if the code actually parallelizes and RAM and I/O are sufficient.
3. An analytics job creates an intermediate hash table so large that the existing environment runs out of memory. More RAM may be useful. Increasing only CPU resources does not necessarily resolve the memory problem. An improved algorithm or chunked processing might reduce the requirement instead.

A candidate family is a starting hypothesis. Performance must be measured on the intended software stack with representative workloads under authorized conditions. Do not make a universal ranking of providers or families based on this lesson.

### 8.4 Recognition of three provider catalogs

| Concept | Amazon Web Services (AWS) | Microsoft Azure | Google Cloud |
|---|---|---|---|
| IaaS compute service | Amazon Elastic Compute Cloud (EC2) | Azure Virtual Machines | Compute Engine |
| Configuration terminology | Instance type | VM size | Machine type |
| Illustrative balanced grouping | M families | D family | General-purpose family (for example N2 series) |
| Illustrative compute grouping | C families | F family | Compute-optimized family (for example H-series offerings) |
| Illustrative memory grouping | R families | E family | Memory-optimized family |
| Illustrative storage grouping | I families | L family | Storage-optimized family |
| Illustrative accelerator grouping | G/P families, and other specialized accelerator families | NC/ND GPU-oriented families | Accelerator-optimized family |
| Boot software selection | Amazon Machine Image (AMI) | Compatible VM image | Compatible OS image |
| Persistent block storage examples | Amazon EBS | Azure managed disks | Persistent Disk or Hyperdisk, as supported |
| Temporary local storage examples | Instance store, where supported | Temporary disk, where supported | Local SSD, where supported |

These are representative labels for recognition, not a claim that any two groups are technically or commercially equivalent. Some series include different CPU architectures, storage features and hardware generations. Catalogs change. A documented machine type is not necessarily eligible in your location or account.

## 9. Instance lifecycle and shared responsibility

### 9.1 Resource lifecycle versus process lifecycle

A cloud instance has a provider-managed lifecycle separate from the processes inside the guest. The following diagram is an abstract model, not a list of exact state names shared by every provider.

```text
Plan and obtain approval
           |
           v
Request creation -> pending / provisioning -> available / running
                              |                         |
                              | failure                 | guest app exits
                              v                         v
                     inspect failed operation    VM may remain running
                                                        |
                                              authorized stop/release
                                                        |
                                                        v
                                            stopped or deallocated
                                                |             |
                                   authorized restart         |
                                                |             v
                                                +------> delete/terminate
                                                              |
                                                       retained resources?
                                                              |
                                               verify state and reconcile
```

Creating an instance can also create a boot disk, addresses or other associated resources. A failed or incomplete operation can leave resources that need review. An application crash does not automatically stop an instance. Rebooting a guest normally restarts the OS without being equivalent to releasing all underlying resources. Stop, suspend, deallocate, delete and terminate have service-specific semantics. Deleting the compute instance does not universally delete every related resource.

### 9.2 Provider-specific examples

| Service | Important lifecycle distinction | Retained-resource concern |
|---|---|---|
| Amazon EC2 | For an EBS-backed instance, stopping ordinarily ends instance compute charges; termination removes the instance. Not all root-storage configurations support the same stop behavior. | EBS volumes and other billable resources may remain; volume deletion depends on lifecycle settings. Instance store is temporary. |
| Azure Virtual Machines | Stopped (Allocated) is distinct from Stopped (Deallocated). The former still incurs VM instance usage charges; the latter releases the allocated compute and normally ends that usage charge. | Disks and applicable networking charges can continue. Temporary disks may lose data during lifecycle events. |
| Google Compute Engine | A stopped VM can have status `TERMINATED`; this is not the same operation as deleting the VM resource. Suspended instances may retain guest state under supported conditions. | Attached disks, retained addresses and other applicable resources may still incur charges. Local SSD is temporary; preservation options and restrictions depend on the configuration. |

Learn the meanings of states rather than translate state names word for word across services. The details above concern standard VM usage charges and do not imply that commitments, reserved resources, licenses or other services stop billing. Lesson 12 teaches the detailed financial model. No actual state changes are required here.

### 9.3 Persistence and the resource ownership ledger

A persistent disk can have a lifetime independent of the compute instance. A temporary disk is intended for data that can be reconstructed or discarded. Persistent storage is not an absolute guarantee against deletion, corruption or failure; valuable data needs an appropriate approved retention and recovery plan.

Example resource ledger for a fictional compute job:

| Resource | Purpose | Desired final state after work | Verification needed |
|---|---|---|---|
| VM | Executes a two-hour job | Released/deleted after permitted completion | Provider instance state and operation result |
| Boot disk | Guest OS | Delete if explicitly designated disposable | Disk existence and lifecycle setting |
| Data disk | Output and dataset | Retain only if required and approved | Data integrity, retention owner and ongoing meter |
| Temporary cache | Rebuildable data | Discard | Confirm no unique output stored there |
| Network address | Connectivity | Release only if owned by the exercise and not needed | Address association and retained allocation |
| Snapshot | Authorized recovery artifact | Keep or remove according to approved retention | Snapshot record, owner and applicable meter |

This is a planning document, not authorization to delete resources. In an actual environment, deletion could destroy data or disrupt unrelated workloads. Here no resources are created, accessed or deleted.

### 9.4 Shared responsibility

In a typical IaaS deployment, the provider is responsible for operating the underlying physical infrastructure and service components. The customer remains responsible for the guest OS and application where applicable, identities, workload data, appropriate guest updates and access policies, and configuration within the service contract. Shared responsibility is not a blanket statement that the provider handles every security issue.

```text
Customer responsibilities (typical IaaS)
  Application correctness, data handling, account identities
  Guest OS maintenance, approved network/access configuration
------------------ service responsibility boundary ------------------
Provider responsibilities (typical IaaS)
  Cloud service infrastructure, virtualization, physical hosts,
  physical networking, facility operation
```

Exact boundaries vary for managed services, provider features and contractual terms. If an application fails because a dependency in the guest is missing, the provider operating the physical host does not automatically correct that dependency. Similarly, a customer's authorization to manage a VM does not imply authorization to inspect other customers' resources or access all data in that VM.

### 9.5 Security and cost admission

A suitable plan must include approved identity and permissions, a trusted compatible image, appropriate handling of data and credentials, authorized network paths, explicit resource and spending limits, expected run duration, a clear owner and cleanup and reconciliation plans. Do not choose a public-facing configuration for convenience. Do not sign up, enter billing credentials, generate keys, request quota increases or create resources for this lesson. The entire lesson can be completed on paper.

## 10. Workload-driven selection methodology and worked calculations

### 10.1 Begin with a workload requirement card

Do not start by browsing the most expensive or newest instance. Define the job first.

| Dimension | Questions to answer |
|---|---|
| Functional purpose | What does the application need to do? What is a correct result? |
| OS and ISA | Which guest OS, processor architecture, dependencies and software versions are required? |
| CPU | How many execution contexts are needed? Sustained or bursty work? Which features are required? |
| System RAM | What are the peak concurrent application, OS and buffer demands? What headroom is justified? |
| Accelerator and VRAM | Is an accelerator actually needed? Which software stack, device model, memory and count? |
| Storage | How much persistent and temporary space is needed? What I/O pattern and performance? |
| Network | Which authorized source/destination, throughput and latency requirements? |
| Duration and resilience | How long should the job run? Can it resume? What happens on interruption? |
| Placement | Which region/zone and data restrictions apply? |
| Cost and authorization | What spending is approved? What are the applicable meters and unknowns? |
| Verification | Which claims are estimates, documented specifications, or observations? |
| Exit | What must be retained, released and verified? |

A workload card is a description of requirements, not a machine purchase request. The first version may contain unknowns. Resolve mandatory unknowns before admission; do not fill them with guesses.

### 10.2 Conservative guest-memory budget

Use a simple additive planning model when the components are separate, expressed in the same units and expected to coexist:

```text
Required configured RAM (planning estimate)
  = peak application working set
  + other concurrently required application memory
  + guest OS and service allowance
  + planned headroom
```

Avoid double counting a component if the measured or estimated peak already includes it. This model is a sizing aid, not a guarantee of OS-reported memory or a substitute for actual workload profiling.

**Roadmap example — CPU-only ETL task.** An ETL (extract, transform, load) utility is assumed to need a machine configuration of at least 4 vCPUs and 8 GiB RAM. The following breakdown is an additional illustrative hypothesis, not a measured profile:

| Concurrent component | Planned amount |
|---|---:|
| ETL process and worker data | 5 GiB |
| Additional distinct buffers | 1 GiB |
| Guest OS and supporting services | 1 GiB |
| Headroom | 1 GiB |
| Total | 8 GiB |

Calculation: `5 + 1 + 1 + 1 = 8 GiB`. A 4-vCPU, 8-GiB machine passes the numerical minimum exactly under these assumptions. A 2-vCPU, 16-GiB machine fails the assumed CPU requirement. A 4-vCPU, 4-GiB machine fails the RAM requirement. The result is a capacity screen, not a benchmark or approval. If actual workload data is unavailable, say so and revisit the sizing assumptions before deployment.

**Changed case — a memory-heavy join.** Suppose the application needs 10 GiB working set, another 2 GiB of distinct intermediates, 1 GiB for the guest OS and 3 GiB headroom. Total `10 + 2 + 1 + 3 = 16 GiB`. With 4 vCPUs retained, the original 8-GiB shape fails. A 4-vCPU, 16-GiB shape is a capacity candidate. A memory-oriented series may also merit investigation; a more memory-efficient join strategy could change the required capacity. The estimate alone does not prove the job is memory-bound in a real system.

### 10.3 CPU-time illustration

Suppose a synthetic CPU-only workload requires 12 CPU-hours of work, and assume perfectly parallelizable work, identical CPU execution rate per vCPU, no other bottlenecks and no overhead. With four equivalent fully usable vCPUs, the ideal elapsed time would be `12 CPU-hours / 4 = 3 hours`. With eight, it would be `12 / 8 = 1.5 hours`.

Real applications may have serial sections, memory contention, I/O waits, synchronization overhead, CPU credit restrictions and different processor performance. A vCPU-hour is not a hardware-independent measure of completed work. Do not apply these ideal times to a provider or actual job. Use them only to understand why resource count and parallelism matter.

### 10.4 GPU device-memory calculation

The roadmap's model contains 12 GiB of weights. Weight storage is not the entire device-memory requirement. For a fictional inference workload, assume the following non-overlapping allocations are simultaneously needed on one GPU:

| Device-memory component | Planned amount |
|---|---:|
| Model weights | 12 GiB |
| Activations and other live tensors | 2 GiB |
| Runtime and temporary workspace | 1 GiB |
| Headroom | 1 GiB |
| Total | 16 GiB |

Calculation: `12 + 2 + 1 + 1 = 16 GiB`.

A 12-GiB GPU cannot accommodate this assumed 16-GiB plan. A 16-GiB GPU is a numerical candidate only, and may still fail if usable device memory is less than assumed or actual memory demand is larger. A 24-GiB GPU passes the same simple capacity inequality but remains subject to runtime compatibility, device availability, host RAM and budget. Two 8-GiB GPUs are not equivalent to one 16-GiB GPU for a single-device execution plan.

Training can require additional memory for gradients, optimizer state and other training-related allocations, depending on the algorithm and precision. Do not reuse this inference budget as a training estimate. Later ML and accelerator modules cover detailed memory models.

Suppose this GPU job also needs 18 GiB guest-system RAM for preprocessing and runtime, 2 GiB for the guest OS and 4 GiB of headroom. The separate system RAM requirement is `18 + 2 + 4 = 24 GiB`. A GPU machine with 24 GiB device memory and 16 GiB host RAM fails the system RAM requirement. You cannot offset missing system RAM by adding device memory. Similarly, a CPU-only machine with 64 GiB RAM does not meet a mandatory compatible-GPU requirement.

### 10.5 Persistent and scratch storage budget

Assume a synthetic data job requires all of the following concurrently:

- Boot and software files: 12 GiB.
- Input dataset: 20 GiB.
- Output dataset: 8 GiB.
- Temporary intermediate data: 15 GiB.
- Planned free-space headroom: 5 GiB.

Total if stored on one filesystem: `12 + 20 + 8 + 15 + 5 = 60 GiB`. A 50-GiB usable planning budget is insufficient. A different design could use a persistent disk for the OS, input and output with 5 GiB headroom (`12 + 20 + 8 + 5 = 45 GiB`) and separate temporary storage with at least 15 GiB available for rebuildable intermediates. In a real plan, filesystem metadata, growth, scratch headroom and other concurrent use must also be considered. An advertised 60-GiB disk may not supply 60 GiB of free usable space after formatting and preexisting data.

The distinction between a requirement and a requested storage resource matters. The scratch requirement does not justify storing the only copy of output on temporary local storage. Persistent and temporary allocations must be planned independently and their I/O limits checked.

### 10.6 Network transfer lower-bound calculation

In an idealized example, a job transfers 2 GB of decimal data over a connection capable of sustaining 100 Mbps of payload throughput.

```text
2 GB = 2,000,000,000 bytes
     = 16,000,000,000 bits
100 Mbps = 100,000,000 bits per second
Ideal transfer time = 16,000,000,000 / 100,000,000
                    = 160 seconds = 2 minutes 40 seconds
```

This is a calculated ideal lower bound for the assumed payload rate. Actual transfer can take longer because of protocol overhead, endpoint limitations, latency and congestion. It is not a measured network test or a service guarantee. A 100 Mbps advertised interface maximum does not establish that the assumed payload rate can be sustained. Do not perform live transfers for this lesson.

### 10.7 Unit conversion before comparison

`1 GiB = 1,073,741,824 bytes` and `1 GB = 1,000,000,000 bytes` under standard binary and decimal definitions. Thus `8 GiB = 8,589,934,592 bytes`, whereas `8 GB = 8,000,000,000 bytes`, or about `7.45 GiB` if GB is decimal. A catalog may use a particular convention for its labels. Preserve the original label and verify its definition rather than silently treating GB and GiB as identical. A published 16 GB value exceeds an 8 GiB minimum even if interpreted as decimal; an exactly matching 8 GB label would require clarification.

## 11. Compare three providers using the same requirements

### 11.1 Worked catalog comparison

Use the same assumed CPU-only ETL card for all candidates: at least 4 vCPUs, at least 8 GiB configured system RAM (including the hypothetical budget in section 10.2), supported x86-64 Linux guest and compatible dependencies, no accelerator requirement, 60 GiB usable persistent storage plan for the exercise, a two-hour intended job window, and an authorized private network path if the job were ever approved. The two-hour window is an input assumption, not a benchmark result. The storage requirement is independent of the compute type. The workload contains only synthetic data. No live spend or network access is authorized.

The following is a catalog snapshot for educational comparison dated **2026-12-03**. The examples are existing documented configurations, not newly released or recommended purchases. They are neither a live regional offer nor an account-specific availability check.

| Dimension | AWS EC2 | Azure Virtual Machines | Google Compute Engine |
|---|---|---|---|
| Illustrative configuration | `c7i.xlarge` | `Standard_F4s_v2` | `n2-standard-4` |
| Catalog grouping | C7i, compute optimized | Fsv2, compute optimized | N2, general-purpose |
| Listed vCPUs | 4 | 4 | 4 |
| Listed system memory | 8 GiB | 8 GiB | 16 GB (catalog label) |
| CPU architecture | x86-64 | x86-64 | x86-64 |
| Accelerator required by workload | No | No | No |
| Storage candidate | EBS-backed persistent storage | Managed disk | Compatible Persistent Disk or Hyperdisk where supported |
| Numerical vCPU and RAM screen | Meets assumed minimum | Meets assumed minimum | Meets assumed minimum; additional listed RAM |
| Compatible exact Linux OS image/version | To verify | To verify | To verify |
| Approved region/zone and exact SKU support | Unknown | Unknown | Unknown |
| Account quota / allocatable capacity | Unknown / unknown | Unknown / unknown | Unknown / unknown |
| Actual performance and total cost | Unknown / unknown | Unknown / unknown | Unknown / unknown |
| Final admission | Denied: no authorization | Denied: no authorization | Denied: no authorization |

The examples demonstrate two principles. First, an alternative category can satisfy the same numerical workload requirements; the N2 example is general-purpose while the other two are compute-optimized. Second, equal vCPU counts and similar RAM do not establish equal performance or total costs. Processor model, scheduling policy, memory, disk and network capabilities, software compatibility and billing terms differ. If the workload needs a stricter CPU feature or sustained disk bandwidth, evaluate that requirement too.

The comparison does not rank these providers. A larger memory configuration could be useful headroom or unused cost; the data needed to decide is absent. The 60-GiB usable storage target is not supplied automatically by the compute type, and exact disk type, capacity, encryption policy, filesystem overhead and performance remain to be established.

### 11.2 Catalog investigation procedure (no sign-in)

The core route uses the supplied snapshot; no additional network access is required. Where ordinary public documentation browsing is separately permitted, repeat the comparison using the public, official instance specifications for each of the three services. Locate the same machine identifiers or documented alternatives without signing in, activating an account, requesting a quotation that requires registration, installing a tool or running a cloud API request. Do not use an unverified third-party comparison as the sole specification source. If documentation is not available, keep the supplied snapshot and explicitly mark any new verification as blocked.

Record the observation date, exact machine identifier, family/series, published resource values and units, documented processor architecture, relevant storage support and limitations. Separate the public catalog's published specifications from regional support and actual allocatable capacity. Price and account-specific quotas may be inaccessible in the public route. Mark them unknown, do not invent them, and do not attempt an account action to resolve them.

Use this decision worksheet with all three columns filled independently. The requirement column must remain identical across the provider comparison.

| Required characteristic | Workload minimum | AWS candidate | Azure candidate | Google candidate |
|---|---|---|---|---|
| vCPU and ISA | ... | ... | ... | ... |
| Configured system RAM (units) | ... | ... | ... | ... |
| Guest OS image and dependencies | ... | ... | ... | ... |
| Accelerator and device memory | ... | ... | ... | ... |
| Persistent and temporary storage | ... | ... | ... | ... |
| Disk and network performance | ... | ... | ... | ... |
| Location and policy | ... | ... | ... | ... |
| Catalog support and date | ... | ... | ... | ... |
| Quota, capacity and actual price | ... | ... | ... | ... |
| Evidence class and open questions | ... | ... | ... | ... |
| Admission decision | ... | ... | ... | ... |

### 11.3 What if the exact configuration is unavailable?

An alternative with a different size, series or region must be compared against the original requirements. Do not weaken a requirement simply to make a candidate fit. If the OS image cannot run on the chosen ISA, consider a separately verified compatible build or a different machine. If the needed memory or accelerator is unavailable, identify a different feasible configuration or redesign the workload. If all alternatives fail, the correct answer is no admissible candidate.

## 12. Quotas, availability, prices and engineering trade-offs

### 12.1 Five distinct admission checks

| Check | Question | Example failure |
|---|---|---|
| Technical fit | Does the candidate meet OS/ISA, memory, CPU, device, I/O and other requirements? | Required application is x86-64 only and candidate is Arm64. |
| Catalog/placement support | Is that configuration supported in the authorized location? | SKU exists globally but not in the permitted zone. |
| Account quota | Is enough applicable allowance unused for this request? | Account has only 2 vCPUs of relevant quota headroom; request needs 4. |
| Allocatable capacity | Can the provider fulfill the request at that moment? | Supported and within quota but no eligible free capacity. |
| Cost and authorization | Are price exposure, permissions, safety and resource lifecycle explicitly approved? | No approval or unknown retained-resource charges. |

Passing one check cannot compensate for failing another. A price listing is not a capacity guarantee. A quota is not an allocation, a reservation, a budget or authorization. An account with sufficient quota can still have insufficient capacity. A documented regional offering is not proof of present hardware availability.

A simplistic quota exercise: suppose a fictional account has a 16-vCPU quota in one applicable scope and 12 vCPUs already counted against it. Remaining headroom is `16 - 12 = 4 vCPUs`. A new 4-vCPU machine passes that single quota calculation; an 8-vCPU machine fails. Other applicable quotas may still fail. Providers can count different states and resources differently, so this arithmetic must not be interpreted as an actual cloud account policy.

### 12.2 Cost awareness without purchasing anything

Compute can be metered by duration under provider-specific terms. Storage, snapshots, network transfer, addresses, software licenses, accelerators or other resources may have their own meters. Some accelerator or other resources are bundled into machine prices; others may be billed separately. Do not double count bundled items. A short application runtime may not equal the billable resource duration. Retained resources may continue incurring charges.

For illustration only, use fictional currency units (CU): a machine charge of 3 CU per hour for 2 hours, a separate storage charge of 1 CU, network charge of 0.5 CU and ancillary charge of 0.5 CU give `3 x 2 + 1 + 0.5 + 0.5 = 8 CU`. If the fictional ceiling were 7 CU, this plan would fail the numerical cost check even before uncertainty allowances. Actual authorized new cloud spend in this module is zero. A positive allowance in a paper exercise never grants real authorization. A budget alert is not a universal instantaneous hard spending cap. Lesson 12 expands these concepts, including reconciliation.

### 12.3 Trade-offs in real engineering

| Decision | Potential benefit | Trade-off or risk |
|---|---|---|
| Smaller machine | Lower potential allocated-resource cost | Headroom may be inadequate; longer runtime may offset savings |
| Larger machine | More capacity or parallel resources | Idle resources and higher rates; code may not use them |
| Memory-oriented family | Larger working set can fit | More memory does not necessarily accelerate CPU-bound work |
| GPU machine | Faster supported parallel computation | Software/device compatibility, separate VRAM and cost requirements |
| Temporary local storage | Useful scratch I/O where supported | Data retention risks and capacity restrictions |
| Persistent storage | Independent resource lifecycle | Ongoing charges and explicit backup/cleanup needs |
| Nearby region | Potentially lower client round-trip latency | May lack the desired configuration or violate policy |
| Interruption-tolerant capacity offering | Potential rate savings under applicable terms | Work may be interrupted; checkpoint and recovery needs |

The aim is a balanced decision that satisfies functional correctness and resource constraints before optimizing cost or speed. Benchmarking, reserved capacity design, automatic scaling and FinOps automation are deferred to later modules.

### 12.4 Evidence-based diagnosis

| Observed symptom (hypothetical) | Plausible hypotheses | Evidence to request from an authorized owner |
|---|---|---|
| VM creation rejected | Missing permission, incompatible image, quota exceeded, unavailable capacity | Exact sanitized error, permitted scope, image/type support, quota and capacity status |
| VM appears running but application fails | Guest initialization, missing dependencies, OS/ISA mismatch, incorrect service config | Guest/application status and approved sanitized diagnostic record |
| Data-processing job slow | CPU saturation, memory pressure, I/O waits, network transfer, serial algorithm | Metrics over the same workload window, resource specifications, correctness checks |
| GPU not visible | No allocated GPU, unsupported configuration, driver/runtime problem | Documented allocation and compatible driver/runtime evidence |
| GPU memory error | Model and other allocations exceed usable per-device memory | Workload memory profile, device specification and allocation details |
| File unavailable after stop | Temporary storage lifecycle, retained disk not attached, path mismatch | Storage class, retention policy, disk state and approved data recovery evidence |
| VM stopped but cost continues | Allocated state, retained storage/address, licensing or other meter | Resource ledger, exact service state and authorized billing evidence |

A symptom does not prove its underlying cause. Do not attempt unapproved corrective actions, resize a real VM, bypass permissions, change regions, open ports, install drivers or delete resources to test a hypothesis. If evidence is unavailable, stop and document the limitation.

### 12.5 Applications in software, data and AI engineering

- A backend engineer selects a CPU/RAM configuration for a service and later measures latency, throughput and error rates.
- A data engineer estimates working sets and spill storage for a transformation job and compares memory and I/O constraints.
- An ML engineer distinguishes CPU preprocessing, training/inference GPU requirements, device memory and durable model artifacts.
- A platform engineer standardizes compatible execution environments and ensures identity, network, resource and lifecycle controls are recorded.
- A solution architect explains why a technically plausible candidate may fail business, security or cost constraints, and chooses an appropriate service model rather than defaulting to the largest instance.

Each role needs workload evidence and an explicit decision process. The advanced implementation mechanisms belong to later curriculum disciplines.

## 13. Guided practical activity — compare three cloud compute options without provisioning

**Purpose:** Apply the workload-card method, interpret a catalog, screen resource requirements and reach a safe architecture decision. This lesson activity prepares you for the later guided laboratory and project; it does not replace their evidence requirements.

**Materials:** Paper or an existing plain-text editor, calculator, the catalog snapshot in section 11 and the synthetic configuration cards below. If public documentation browsing is permitted, you may read official public catalogs without signing in. No account, remote access, cloud CLI, download, installation or billable resource is needed.

**Safety admission:** Use only synthetic information in a private workspace. Do not inspect any real cloud account, subscription, employer system, credentials or customer data. Do not create resources, activate trials, change quota, test network access, or perform live benchmarks. Stop if a page requests sign-in, payment details or permission to make changes. Continue with the supplied paper route. No cloud expenditure is authorized.

### 13.1 Step 1 — Write the workload card

Use workload E, the CPU-only ETL utility in section 10.2. Assume the team wants the following:

| Requirement | Synthetic input |
|---|---|
| Functional result | Transform a fictional table into a correctly validated output table |
| OS and ISA | x86-64 Linux, compatible application libraries |
| CPU | 4 vCPUs minimum for assumed workload |
| System RAM | 8 GiB configured minimum, including OS allowance and planned headroom |
| Accelerator | Not required |
| Storage | 60 GiB usable persistent space planning minimum, with retained output |
| Network | Approved private path if needed in future; no live access in this exercise |
| Placement | A location approved by the hypothetical data owner; exact location unspecified |
| Duration | 2 hours intended, not a measured runtime |
| Actual new spending authorization | 0 CU |
| Evidence | Synthetic requirements, documented catalog fields, calculated fit, unknown live state |

State what you know and what you do not know. For example, the workload card describes a minimum resource assumption, not a measured working set. The data owner has not actually approved a region, so location admission is unresolved.

### 13.2 Step 2 — Draw the resource paths

Draw the control plane from an authorized identity to a hypothetical provisioning decision. Then draw the guest workload path with vCPUs, RAM, persistent disk, NIC and underlying infrastructure. Mark the guest kernel. Label which parts are customer responsibilities and which are provider responsibilities for an ordinary IaaS offering.

Check your diagram against section 5. An application does not normally send every CPU instruction through a management API. An image is used to initialize a guest, not as a substitute for the executing guest process.

### 13.3 Step 3 — Perform the three-provider catalog comparison

Copy the requirement card and reconstruct the comparison in section 11 without copying its decisions. Read the resource values and units for `c7i.xlarge`, `Standard_F4s_v2` and `n2-standard-4`. If allowed, repeat the public catalog investigation on the same date or record your own later date. If you cannot do that, label the evidence as supplied documented specifications, not independently observed catalog retrieval.

For each candidate record:

- vCPU count, advertised system memory and architecture;
- family or series and why it might fit;
- the additional persistent disk requirement;
- exact OS image and placement details that must be verified;
- quota, present capacity, pricing and authorization status;
- numerical screening result and final admission decision.

**Expected result:** all three pass the supplied CPU and memory minima under the stated configuration assumptions. The Google example lists 16 GB rather than 8 GiB and still meets the minimum if the former is interpreted as decimal. None is approved to run. Exact OS image, disk and network compatibility, location, quota, capacity, price and spending authorization remain unresolved. Do not use a catalog page as evidence of available hardware in a specific zone.

### 13.4 Step 4 — Compare additional synthetic resource cards

The following cards are invented, not provider products or prices.

| Candidate | CPU and ISA | Guest system RAM | Device memory | Intended persistent usable capacity |
|---|---|---:|---|---:|
| S1 balanced | 4 vCPU, x86-64 | 8 GiB | None | 60 GiB |
| S2 compute | 8 vCPU, x86-64 | 8 GiB | None | 60 GiB |
| S3 memory | 4 vCPU, x86-64 | 32 GiB | None | 80 GiB |
| S4 GPU | 8 vCPU, x86-64 | 16 GiB | 1 × 24 GiB | 80 GiB |
| S5 GPU | 8 vCPU, x86-64 | 32 GiB | 2 × 8 GiB | 80 GiB |
| S6 GPU | 8 vCPU, x86-64 | 32 GiB | 1 × 24 GiB | 80 GiB |
| S7 foreign ISA | 4 vCPU, Arm64 | 16 GiB | None | 60 GiB |

For the paper screen, assume the listed storage budget is usable, and check the stated resources only. Specific CPU features, actual software versions, accelerator models, driver/runtime compatibility, I/O and network behavior are not established. The GPU workloads require a single supported device unless explicitly redesigned.

Apply three workload cards:

- **E:** CPU-only ETL from step 1. Minimum 4 vCPUs, 8 GiB system RAM, x86-64, 60 GiB usable persistent storage.
- **J:** Memory-heavy join. Minimum 4 vCPUs, 16 GiB system RAM, x86-64, 60 GiB usable persistent storage. GPU not required.
- **G:** Fictional GPU inference. Minimum 4 vCPUs, 24 GiB system RAM, 16 GiB usable memory on one compatible GPU, x86-64, 60 GiB usable persistent storage.

| Workload | Paper-screen result | Interpretation |
|---|---|---|
| E | S1–S6 meet listed minimum quantities and ISA; S7 fails ISA | S1 is a reasonable low-complexity candidate, not proven cheapest or fastest. Unneeded accelerator configurations are not excluded merely by a minimum threshold. |
| J | S3–S6 meet listed minima and ISA; S1/S2 fail RAM and S7 fails ISA | S3 is a candidate with more memory and no unneeded accelerator. S4 just meets 16 GiB RAM. |
| G | S6 alone meets listed system RAM and per-device memory minima and ISA | S4 fails system RAM; S5 fails per-device memory; S1–S3 and S7 lack the mandatory device. Exact accelerator and software support is still unknown. |

For E and J, more than one configuration can pass a numerical screen. Explain why a pass is not a recommendation to deploy. For G, show the independent inequalities: `32 >= 24 GiB` system RAM and `24 >= 16 GiB` per-device memory for S6. A 2 × 8 GiB offering fails a single-device 16-GiB requirement even though the sum is 16 GiB.

### 13.5 Step 5 — Check quota, capacity and fictional cost

Use an independent fictional scenario: E's proposed machine needs 4 vCPUs; the relevant quota is 16 and 12 are already in use. Compute remaining headroom (`16 - 12 = 4`). Suppose the simulated capacity result says no eligible host is currently available in the approved zone. Even though the quota arithmetic passes, reject the plan. Do not change the zone without revisiting policy and dependencies.

Next, suppose a different hypothetical zone had capacity, but the only known cost was a 3 CU/hour compute charge. With the intended two-hour duration, the compute subtotal is 6 CU. This is not a complete estimate because storage, transfer and applicable ancillary meters are unknown. Deny financial admission. Even if every other check passes, the actual zero-spend rule still prohibits deployment.

### 13.6 Step 6 — Rehearse lifecycle and retention

Draw the fictional lifecycle: request, provisioning, running, application exit, compute release, retained-resource inspection, reconciliation. Complete a mock ledger with boot disk, data disk, temporary scratch, network address and snapshot. Identify which retainable output needs approved protection and how retained resources would be reviewed by their owner. Do not issue any deletion commands or access accounts.

Explain why a team member reporting “the job completed” has not established that compute was released or that billing stopped. Explain why a temporary local disk is not suitable for the only copy of a model checkpoint.

### 13.7 Step 7 — Write the decision and evidence record

Use `learning-notes.md` privately. Label evidence as follows:

| Class | Example for this activity |
|---|---|
| Documented | Supplied catalog entry for a published configuration |
| Simulated | S1–S7 configurations, job requirements and capacity response |
| Calculated | RAM, VRAM, quota and fictional subtotal arithmetic |
| Observed | Only a directly and safely obtained observation, if separately authorized; no live instance observations are required |
| Unknown/blocked | Regional capacity, actual account quota, price or unavailable observations |

Record the workload, candidate, evidence, failed gates, alternative, cleanup considerations and unresolved questions. An acceptable decision is: “These candidates meet specified numerical requirements on paper, but none is admissible for execution because authorization and other required checks are missing.” State that no live resources were created by the exercise if that is true; do not claim to have audited any account balance or real invoice.

### 13.8 Activity success criteria

- You can reconstruct the management and workload paths with correct ownership.
- You compare identical requirements across three providers and preserve catalog units.
- You calculate both system RAM and GPU memory independently.
- You identify an ISA mismatch and explain why the quota pass does not guarantee availability.
- You do not claim operational validation, actual costs or an executable recommendation from the supplied evidence.
- You deny all live deployments under the module's no-spend and authorization contract.

If an optional public catalog check is blocked, record the limitation and continue with the supplied data. Do not describe it as an independently verified live offering. Rework any incorrect arithmetic before moving on.

## 14. Independent practice

Complete these exercises without referring to the answer guide. All configurations and performance inputs below are synthetic. No account, provisioning, execution or network testing is required.

### Exercise 1 — Memory and family selection

A Linux x86-64 data job needs four vCPUs, 9 GiB peak application working set, 2 GiB separately estimated intermediate buffers, 1 GiB guest OS allowance and 2 GiB headroom. Choose numerical candidates from A (8 vCPU, 8 GiB), B (4 vCPU, 16 GiB) and C (2 vCPU, 32 GiB). Which generic family would you investigate first, and why does a family label not establish the workload's performance?

### Exercise 2 — GPU memory and host memory

A single-device inference job requires 14 GiB weights, 3 GiB active tensors, 2 GiB additional workspace and 1 GiB headroom. It also requires 24 GiB configured guest RAM. Compare A (32 GiB RAM, one 16-GiB GPU), B (16 GiB RAM, one 24-GiB GPU), C (32 GiB RAM, two 12-GiB GPUs) and D (32 GiB RAM, one 24-GiB GPU). Assume CPU, ISA and other quantitative requirements match. State the missing compatibility evidence.

### Exercise 3 — Persistent storage and network transfer

A job needs 10 GiB boot files, 18 GiB input, 6 GiB durable output, 12 GiB scratch and 4 GiB persistent headroom. Calculate a planning budget if everything is on one filesystem. Then calculate a split persistent/scratch budget, ignoring additional scratch headroom only for this arithmetic. A separate fictional network path sustains 80 Mbps payload throughput while transferring 1 GB decimal. Calculate the ideal time. Explain why actual transfer time and disk capacity need separate validation.

### Exercise 4 — Quota and location

A hypothetical region has an applicable 32-vCPU quota, of which 26 are counted. The approved zone's catalog lists a compatible machine with 8 vCPUs. The provider has capacity for that shape. Compute headroom and decide whether the quota gate passes. A 4-vCPU alternative is offered in a different, unapproved region. Explain why it cannot simply replace the original request, and why an approved capacity reservation, if available in a real setting, would still not replace quota and cost checks.

### Exercise 5 — Compare, reject and account for lifecycle

Reconstruct the three-provider table in section 11 with a changed minimum of 4 vCPUs and 12 GiB system RAM. Retain the x86-64 Linux requirement and persistent storage requirements. Which listed compute shapes pass the RAM screen? Which do not? If a simulated account shows an Azure VM as Stopped (Allocated), explain the compute billing implication. If a retained data disk has not been assigned an owner, explain why the lifecycle plan is incomplete. A fictional cost sheet lists 4 CU/hour for 3 hours, plus 2 CU storage and 1 CU network, with no other meter assumed in this paper model. Compute the subtotal and compare with a hypothetical 14-CU ceiling. Actual spend authorization remains zero.

### Independent practice answer guide

1. Required RAM: `9 + 2 + 1 + 2 = 14 GiB`. B meets CPU and RAM requirements. A fails RAM; C fails vCPU count. A general-purpose shape with sufficient RAM or a memory-oriented shape may be investigated; the high memory requirement relative to the original candidates motivates considering memory-oriented options. No claim about the actual bottleneck or runtime is established without a representative profile.
2. Required per-device memory: `14 + 3 + 2 + 1 = 20 GiB`. A fails device memory, B fails guest RAM, C fails per-device memory, D meets both numeric minima. Device model, supported operations, software/runtime/driver compatibility, usable memory, location, quota, cost and authorization are still required. Do not assume two devices can transparently satisfy a single-device allocation.
3. One filesystem: `10 + 18 + 6 + 12 + 4 = 50 GiB`. Split: persistent `10 + 18 + 6 + 4 = 38 GiB`; scratch 12 GiB before extra scratch headroom. Network: `1,000,000,000 x 8 / 80,000,000 = 100 seconds`. Disk format, overhead and concurrent growth can change usable capacity; network constraints and protocol/endpoint behavior affect achieved throughput.
4. Headroom `32 - 26 = 6 vCPUs`; the eight-vCPU request fails the quota gate despite catalog support and capacity. The four-vCPU alternative must meet actual workload requirements, approved region and all placement, storage, network, quota and financial checks. Capacity arrangements do not by themselves establish account permissions, quota or cost authorization.
5. EC2 `c7i.xlarge` and Azure `Standard_F4s_v2` have 8 GiB and fail 12 GiB. Google `n2-standard-4` lists 16 GB, which exceeds 12 GiB even under decimal interpretation (`12 GiB = 12,884,901,888 bytes`); it passes this RAM screen, not all admission checks. Azure Stopped (Allocated) still incurs VM instance usage charges. The unassigned disk requires ownership, retention and financial review. Fictional subtotal `4 x 3 + 2 + 1 = 15 CU`, greater than 14 CU, so deny even on paper. No live resources are authorized.

For each incorrect result, record the original conclusion, the mistaken assumption, the corrected calculation or reasoning, and a changed-input retest. Do not treat reviewing an answer key as proof that you can solve the exercise independently.

## 15. Knowledge assessment

Answer these questions closed-book before reading the answer guide. Suggested scoring: one point for the correct conclusion and one for the correct reasoning, for a total of 40 points. Calculations must show inputs and units. Questions 14, 15, 16, 17, 18 and 20 test safety, cost and evidence boundaries; all must be correct. This lesson-level practice threshold does not replace the module's later project or mastery assessment.

### 15.1 Questions

1. What does cloud compute provide that differs from buying and operating a physical workstation? Does it eliminate physical hardware?
2. What is IaaS, and who typically manages the guest OS in a cloud VM?
3. Distinguish a compute instance, an instance type and an OS image.
4. Draw the management/control plane and the workload/data plane of a cloud VM. Identify the guest kernel.
5. Why does successful provisioning not prove the application is functioning correctly?
6. What is the relationship between a region and a zone? Does a single zonal VM automatically provide high availability?
7. Does 4 vCPUs prove 4 dedicated physical cores or identical performance across providers? Explain.
8. Compare general-purpose, compute-optimized and memory-optimized families. Give a suitable example for each.
9. Which category might fit an I/O-intensive data job? Which storage properties must be verified?
10. An x86-64-only application is proposed for an Arm64 machine. What compatibility conclusion is justified without further evidence?
11. Calculate system RAM for a workload with 6 GiB application demand, 2 GiB non-overlapping buffers, 1 GiB OS allowance and 1 GiB headroom. Does an 8-GiB machine fit?
12. A model has 12 GiB weights, 2 GiB active tensors, 1 GiB runtime/workspace and 1 GiB headroom. Calculate its illustrative per-device memory requirement. Why is a 12-GiB GPU insufficient?
13. Explain why two 8-GiB GPUs and one 16-GiB GPU cannot be treated as interchangeable for a single-device workload. Does VRAM replace system RAM?
14. An approved location lists an instance type and an account has sufficient quota. Can the provider still be unable to allocate it? Can you deploy if no spending authorization exists?
15. Distinguish temporary local storage and persistent block storage. Where should the only valuable model checkpoint not be stored?
16. An application exits normally. Can its VM and attached disks still incur charges? Explain.
17. What is the relevant distinction between Azure Stopped (Allocated) and Stopped (Deallocated)? Why must other resource meters still be checked?
18. A fictional compute charge is 5 CU/hour for 2 hours, storage 2 CU and network 1 CU. The hypothetical ceiling is 12 CU. Calculate the subtotal and determine the admission result. Actual authorization is zero.
19. Compare the three supplied provider configurations using the 4-vCPU/8-GiB workload. Does the same CPU count establish a price or speed ranking?
20. A machine's actual regional availability, exact OS image support and account quota are unknown. Explain how to record the evidence and what actions must be avoided in this lesson.

### 15.2 Answer guide

| Question | Expected conclusion and reasoning |
|---:|---|
| 1 | Access to remotely managed and metered computing capacity can reduce the need to own each machine; real physical infrastructure still executes and stores data. Access is conditional. |
| 2 | IaaS exposes infrastructure resources for customer workloads. In ordinary VM IaaS, the customer typically manages the guest OS and applications, subject to the service contract. |
| 3 | An instance is the provisioned execution resource; its type/size defines resource characteristics; the OS image is boot software used to initialize a compatible machine. |
| 4 | The control plane handles authorized management requests and resource lifecycle. The data plane handles workload execution and traffic through the guest kernel, virtual devices and underlying infrastructure. |
| 5 | Guest initialization, dependencies, application state, data access, correctness and performance can fail independently of resource creation. |
| 6 | A region is a geographical deployment area; a zone is a deployment/failure-isolation scope within a region. One VM is still a single execution environment and can fail. |
| 7 | No. vCPU-to-core mapping, architecture, processor performance, scheduling and applicable limits vary by offering. |
| 8 | General-purpose balances resources (ordinary API); compute-optimized emphasizes CPU resources (parallel transformation); memory-optimized offers greater memory resources (large in-memory join). All require workload checks. |
| 9 | Storage-optimized is a candidate category; verify capacity, usable space, IOPS, throughput, latency, persistence, and machine-level and storage-level limits. |
| 10 | Native compatibility is not established; an x86-64-only binary is not automatically executable on Arm64. Reject or verify a compatible build/explicitly supported alternative. |
| 11 | `6 + 2 + 1 + 1 = 10 GiB`; 8 GiB fails the hypothetical capacity requirement. |
| 12 | `12 + 2 + 1 + 1 = 16 GiB`. A 12-GiB device cannot accommodate all the assumed concurrent allocations; verify usable memory and software support. |
| 13 | Device memory is normally local to each accelerator, and distributing a workload requires compatible software and may add overhead. System RAM and GPU memory are separate budgets in the stated example. |
| 14 | Yes, present allocatable capacity is independent of catalog and quota. No live deployment without explicit approval, even if technical checks pass. |
| 15 | Temporary storage may lose data on lifecycle events; persistent block storage can retain data separately subject to settings. Do not keep the only valuable copy on temporary storage; persistent data also needs approved protection. |
| 16 | Yes. Process lifecycle is distinct from VM and independent resources; stopping the program does not release compute, disks or other chargeable resources. |
| 17 | Stopped (Allocated) still incurs VM instance usage charges; deallocated generally ends that charge but disks/networking or other meters can remain. |
| 18 | `5 x 2 + 2 + 1 = 13 CU`, exceeding 12 CU. Deny the simulated plan and deny any live spend under zero authorization. |
| 19 | All three meet the stated CPU and memory minima; the Google option lists more memory. Performance and total cost depend on hardware, configuration, workload, location and terms; no ranking is established. |
| 20 | Label documented specifications, synthetic inputs, calculated results and unknowns separately. Do not invent live results, create accounts or resources, connect remotely, bypass controls or spend money. |

Suggested practice pass: at least 34/40, all six safety/cost/evidence questions correct, and correct resource arithmetic. An error on a mandatory question prevents the suggested pass regardless of total score. Correct the explanation and repeat with altered inputs rather than memorizing these answers.

## 16. Mastery verification and transition

### 16.1 Verify your understanding

Before recording conceptual mastery, demonstrate the following without relying on this file:

- [ ] Define IaaS, compute instance, instance type, machine family, region, zone and OS image in your own words.
- [ ] Draw a remote VM with its guest kernel, vCPU, memory, virtual disk, NIC and optional device, and distinguish control from workload execution paths.
- [ ] Explain how a VM can host a container and which kernel the container ordinarily uses.
- [ ] Describe provisioning and lifecycle at a high level and distinguish an application exit from resource release.
- [ ] Create a workload card with OS/ISA, CPU, system RAM, GPU/VRAM, storage, network, duration, security, placement and cost requirements.
- [ ] Map general-purpose, compute-, memory-, storage- and accelerator-oriented families to plausible workloads without treating the family as a guarantee.
- [ ] Compare AWS, Azure and Google Cloud with consistent requirements, exact published units and a dated catalog snapshot.
- [ ] Calculate memory, device-memory, storage and network requirements with correct units; distinguish a capacity screen from observed performance.
- [ ] Explain why quota, supported location, available capacity, actual price and authorization are independent admission considerations.
- [ ] Identify temporary storage, retained persistent resources, the shared-responsibility boundary and an appropriate mock cleanup/reconciliation plan.
- [ ] Refuse unauthorized provisioning, access or spend and accurately label every result as observed, documented, simulated, calculated or unknown/blocked.

### 16.2 Closed-book transfer challenge

A fictional team wants to run an x86-64 Linux model-inference experiment. The model has 12 GiB weights, 3 GiB live tensors, 2 GiB runtime/workspace and 1 GiB headroom on a single supported GPU. Guest system memory must be at least 24 GiB. The workload has a 4-vCPU minimum and requires durable output. A colleague offers the following alternatives:

- A: 8 vCPU, 16 GiB system RAM, one 24-GiB GPU, x86-64.
- B: 8 vCPU, 32 GiB system RAM, two 12-GiB GPUs, x86-64.
- C: 8 vCPU, 32 GiB system RAM, one 24-GiB GPU, x86-64.
- D: 8 vCPU, 32 GiB system RAM, one 24-GiB GPU, Arm64.

The colleague says C is listed in a public catalog, the account has enough quota, and a budget alert exists. They intend to put the only output on temporary local storage and start the machine immediately. No real spending authorization, specific GPU model, supported OS image, region/zone evidence, present capacity or price has been established.

Write a short decision record with the resource calculations, rejected alternatives, remaining requirements, expected kernel and resource paths, ownership/security controls and a proposed mock retention ledger. Decide whether any alternative can be executed now.

A satisfactory response calculates `12 + 3 + 2 + 1 = 18 GiB` per-device memory and retains the separate 24-GiB system RAM requirement. A fails RAM; B fails single-device memory; D fails the required ISA unless separately resolved; C is a numerical candidate only. GPU and OS support, permitted placement, capacity, complete financial exposure, authorization and storage requirements remain unverified. A budget alert does not grant approval or guarantee a spending stop. The output must not exist only on temporary storage. The correct execution decision is denial, with no live action.

### 16.3 Record progress

Update `learning-notes.md` with your original and revised cloud-compute definitions, diagrams, three-provider comparison, calculations, corrected misconceptions, exercise results and remaining unknowns. Complete the assessment and changed-input retests before claiming conceptual mastery. The optional catalog investigation can remain blocked without preventing the paper-based conceptual route. Actual operational proficiency, regional availability, performance or cloud billing validation must not be claimed without applicable evidence.

The next theoretical lesson is `10-bare-metal-versus-virtualized-compute.md`. It will develop the physical execution, virtualized execution, hardware-access and tenancy trade-offs introduced here. Retain the central rule: select a resource from explicit workload requirements, verify its architecture and constraints, and separate technical suitability from authorization to use it.
