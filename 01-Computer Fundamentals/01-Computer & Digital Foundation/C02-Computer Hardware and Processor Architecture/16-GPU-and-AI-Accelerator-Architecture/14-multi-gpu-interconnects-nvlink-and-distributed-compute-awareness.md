# 14 — Multi-GPU Interconnects, NVLink and Distributed Compute Awareness

**Module:** `16-GPU-and-AI-Accelerator-Architecture/`  
**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C02-Computer Hardware and Processor Architecture/`  
**Learning level:** Foundational computer architecture; distributed-compute awareness  
**Suggested study time:** 2–3 hours including independent practice and review; use additional time for remediation as needed.

---

## 1. Purpose, prerequisites and learning outcomes

So far you have studied what happens inside one GPU: logical threads execute on physical resources, registers and local memories feed arithmetic, device DRAM stores larger allocations, and the host submits work through the software stack. A larger problem may need more memory, more computation or a higher rate of completed requests than one device can conveniently provide. Adding a second GPU introduces a new problem: how do the two devices exchange the right information at the right time?

This lesson teaches the architectural foundations of that question. You will draw device and network boundaries, calculate transfer times, trace simple collective operations and compare replication with partitioning. You will learn to recognize a distributed system without yet building one. The goal is to reason from requirements and evidence, not to memorize accelerator product rankings or configure a cluster.

### 1.1 Prerequisite recall

| Prior knowledge | What you need here |
|---|---|
| Module 02 — units and representation of quantities | Convert bits to bytes, GB to MB, GiB to MiB and milliseconds to seconds; calculate ratios |
| Module 07 — motherboard, buses and devices | Identify a host, PCIe link, endpoint and switch |
| Lesson 01 — CPU versus GPU | Explain latency, throughput, parallel work and speedup |
| Lessons 02 and 05 — physical memory and memory hierarchy | Distinguish independent device allocations from shared memory and local cache |
| Lessons 06–07 — memory and data transfers | Distinguish local memory bandwidth from link bandwidth; understand DMA and transfer overhead |
| Lesson 08 — matrix arithmetic | Compute a dot product or sum two corresponding entries |
| Lessons 10–11 — precision and software stack | Know bytes per element, driver, runtime and library roles |
| Lessons 12–13 — execution and accelerator types | Distinguish logical workers, actual devices and specialized hardware |
| Modules 13 and 15 — networking and virtualization, if already studied | Recall network interfaces, hosts and restricted device visibility |

If networking or virtualization has not yet been studied, the definitions below are sufficient. No distributed programming, calculus, formal linear algebra or machine learning framework experience is required. A gradient is introduced only as an array of numerical sensitivity values used to inform parameter updates; detailed mathematical meaning and optimizer behavior belong to later study.

### 1.2 Learning outcomes

After the lesson you should be able to:

1. Draw two GPUs in one host and two GPUs in separate hosts, showing their memory pools and communication paths.
2. Explain PCIe, NVIDIA NVLink/NVSwitch, AMD Infinity Fabric links, and host-network interconnects without assuming universal support.
3. Interpret link, directional, bidirectional and aggregate bandwidth and calculate a simple transfer-time estimate with the correct units.
4. Trace a sum and an average across two ranks and distinguish all-reduce from all-gather.
5. Explain data parallelism, independent inference replicas, model partitioning, tensor parallelism and pipeline parallelism at a conceptual level.
6. Build a per-device memory ledger and explain why two 8 GiB devices do not automatically accept a single 12 GiB allocation.
7. Calculate fixed-workload speedup, scaling efficiency and the effect of communication overhead and cost.
8. Identify topology, compatibility, resource, correctness and operational evidence required for a multi-GPU design.

### 1.3 Scope, practical safety and evidence

Use paper, an existing calculator or an existing plain-text editor in your authorized private workspace. Path B (hardware-free) is complete and is the default. Do not install or update any software, change GPU settings, firmware, PCIe or security configuration, enable peer access, start GPU jobs, run communication benchmarks, deliberately exhaust memory, open remote sessions, contact other hosts or use cloud services. No administrator access, purchase or expense is needed. Path A is optional: read only already-authorized, minimal inventory information using existing tools, if available. Do not collect identifiers, hostnames, UUIDs, serial numbers, addresses, credentials, other tenants' information or unrelated processes. Stop rather than expand permissions or query unauthorized equipment.

Evidence labels used throughout the module:

| Label | Meaning |
|---|---|
| SPEC | A documented device specification or capability, scoped to the exact configuration |
| EST | A derived estimate based on explicitly stated inputs and assumptions, not a measurement |
| SIM | An invented configuration, trace, data set or arithmetic entirely based on invented inputs |
| OBS | An actual authorized observation with its context and limitations |
| UNKNOWN | Required information not established; not synonymous with zero or unsupported |

Unless marked SPEC, all numerical system and workload examples are SIM. A calculation from published specifications is EST, not OBS. Published benchmarks, if encountered later, must be identified as someone else's measurements, not your own. Successful paper exercises demonstrate reasoning, not real communication or execution capability.

---

## 2. Multiple GPUs and independent memory pools

### 2.1 What is a multi-GPU system?

A multi-GPU system contains more than one GPU available to perform work. The devices may be inside one workstation, one server, or several connected machines. A *host* is the computer and operating environment that manages an accelerator. A *node* is a participating computer or system in a distributed job; a physical node can contain several GPUs. A *worker* is a logical participant that executes a portion of the job. A *rank* is a participant's numerical identity inside a specific communication group. It is not inherently a GPU number, CPU core, machine address or hardware serial number.

A common beginner model assigns one worker process to each GPU. Real runtimes can use different mappings. The same GPU index may appear on different hosts, and a communication group can assign ranks independently of physical order. A virtualized environment may expose only part of the physical hardware. Always record the scope of the identifier before interpreting it.

Why use multiple GPUs? Three distinct objectives are common:

- **Capacity:** place different parts of a model or workload on different devices when one device cannot hold all required state.
- **Latency:** divide a fixed task so its result is ready sooner, provided dependencies and communication permit it.
- **Throughput:** handle more independent tasks in a given interval, even if each individual task takes the same time.

These goals can conflict. Running two replicas may raise aggregate throughput but not help one model fit. Splitting a single request may allow a larger model to run but add communication latency. Select the objective before comparing architectures.

### 2.2 Two GPUs inside one host

```text
                 ONE HOST / OS
   +--------------------------------------------+
   | CPU, host RAM, driver, runtime             |
   |          |               |                 |
   |     PCIe path       PCIe path              |
   |          |               |                 |
   |    +-----v------+  +-----v------+          |
   |    | GPU A      |  | GPU B      |          |
   |    | compute    |  | compute    |          |
   |    | local VRAM |  | local VRAM |          |
   |    | 8 GiB      |  | 8 GiB      |          |
   |    +-----+------+  +-----+------+          |
   |          +<------------->+                 |
   |       optional supported peer path         |
   +--------------------------------------------+
```

Conceptual, SIM. The PCIe paths can include switches or root complexes. The optional peer path might use PCIe itself or a separate supported high-speed link. It is not guaranteed by the presence of two devices. Each local VRAM pool belongs to its device; there is no extra 16 GiB GPU drawn here.

### 2.3 Why memory does not automatically add

Each conventional discrete GPU has its own memory controllers, local memory and address-management facilities. When an application asks its runtime to allocate ordinary device-local memory, that request is for a particular device. The software cannot assume that another GPU's spare memory is automatically usable as the remainder of one allocation.

**Roadmap example (SIM):** GPU A has 8 GiB and GPU B has 8 GiB. Total installed local capacity is 16 GiB. The workload requests a single ordinary 12 GiB device-local allocation on A. Even before considering runtime overhead, A has only 8 GiB, so that allocation cannot fit there. The same conclusion applies to B. The numerical sum is valid as inventory, but not as a single-device allocation limit.

The situation changes if an appropriate software design divides the data, maps remote memory explicitly or uses a supported managed/distributed memory mechanism. Such mechanisms have different semantics and possible page migration, remote access, allocation or synchronization costs. They do not convert separate physical memories into universally interchangeable local VRAM. A unified virtual address space (lesson 02) is a naming and access abstraction, not proof that all pages reside in one local physical pool. An interconnect provides communication, not an automatic allocation policy.

### 2.4 Memory ledger: feasibility before performance

Suppose the 12 GiB represents model weights that can actually be partitioned into two 6 GiB shards (a **shard** is a portion of a larger logical object). Assume each GPU has an 8 GiB usable planning budget for this synthetic exercise. Both devices need extra simultaneous allocations and a safety reserve.

| Component | GPU A | GPU B |
|---|---:|---:|
| Weight shard | 6 GiB | 6 GiB |
| Other live tensors and workspace | 1 GiB | 0.75 GiB |
| Communication buffers | 0.25 GiB | 0.5 GiB |
| Planning reserve | 0.5 GiB | 0.5 GiB |
| Total planning demand | 7.75 GiB | 7.75 GiB |
| Remaining headroom | 0.25 GiB | 0.25 GiB |

The plan passes this simplified budget on both devices. If GPU B instead requires 1.25 GiB of workspace, its total becomes 8.25 GiB and it fails by 0.25 GiB. Spare memory on A cannot compensate for the excess on B without a new supported design. A budget fit is a necessary planning check, not an allocation guarantee: real allocations have alignment, reserved regions, fragmentation, transient peaks and framework constraints.

Before accepting a sharding proposal, require a supported model partition method, per-device peak live-memory estimates, evidence of operator/backend support, communication and intermediate buffer requirements, and numerical-quality verification. Later lessons will expand the memory ledger for training and inference. Do not attempt allocations now.

---

## 3. Interconnects, topology and communication routes

### 3.1 Physical link versus logical communication

An **interconnect** carries data between components. A **link** is a connection between endpoints. A **switch** forwards data among several ports; it can connect multiple devices without requiring every pair to have a direct wire. A **topology** describes how the endpoints, links and switches are connected. A **fabric** is an interconnected system of communication resources and paths. A **route** is the path a particular transfer takes. A logical send from A to B does not by itself tell you which physical route was used.

The earlier GPU memory hierarchy described data movement within a device. Now consider the different boundary: an input is already in GPU A's local memory and the next computation needs it on GPU B. The source memory controller, copy engine or execution units, interconnect, destination memory controller and receiving software must cooperate. The data can be sent as packets or transactions; receiving operations must not consume it prematurely.

| Boundary | Typical resource | What the bandwidth describes |
|---|---|---|
| GPU compute to local device DRAM | GDDR/HBM interface | Local memory traffic |
| CPU host to discrete GPU | PCIe or supported coherent link | Host-device traffic |
| GPU to GPU in a node | PCIe, NVLink, Infinity Fabric links where supported | Peer communication |
| GPU on node A to GPU on node B | NICs and network fabric, or supported multi-node accelerator fabric | Inter-node communication |

A high HBM rate does not mean a GPU can send data to another GPU at that rate. Each resource has a separate bandwidth, latency, access scope and contention profile.

### 3.2 PCI Express and peer-to-peer access

PCIe is a general-purpose serial interconnect that carries transactions between the host system and devices. A PCIe path may include the CPU root complex, switches and bridges. A slot's physical connector does not establish its negotiated generation and electrical link width. Even if two devices have the same maximum capability, the actual path can differ due to slot wiring, switch layout, firmware and platform policy.

**Peer-to-peer (P2P)** communication refers here to communication between devices, rather than an application explicitly copying data through a host buffer. Direct peer memory access may allow one GPU to read or write another GPU's mapped memory. Peer transfers and direct remote memory accesses are related but distinct: a copy creates or updates a destination buffer, while a remote load reads data residing elsewhere. Both depend on support and authorization. A PCIe link alone does not establish P2P support.

```text
Route A: host-staged transfer (conceptual)
GPU A VRAM --> PCIe --> host RAM buffer --> PCIe --> GPU B VRAM
                          ^
                      CPU coordinates

Route B: supported peer transfer (conceptual)
GPU A VRAM --> peer-capable interconnect/switch --> GPU B VRAM
                    ^
          driver/runtime coordinates
```

In route A, host memory provides temporary storage; the legs have distinct bandwidth and possible overhead. In route B, a supported path can avoid staging the payload in host RAM. The CPU may still submit commands and coordinate completion. Neither route implies that every byte transfer is handled by a CPU arithmetic instruction. Both require correct buffer ownership and synchronization. Do not infer a route from a device name or a successful allocation.

### 3.3 PCIe root complexes and shared bottlenecks

```text
       CPU/socket A                  CPU/socket B
       root complex                  root complex
            |                             |
        PCIe switch                  PCIe switch
         /      \                     /      \
      GPU 0    GPU 1               GPU 2    NIC 0

      <-------- possible host inter-socket path -------->
```

This is a possible multi-socket topology, not a specific server. GPUs 0 and 1 share one switch; a path between GPU 0 and GPU 2 may require additional hardware and may not support direct peer access. The NIC is a network interface controller. A GPU that is topologically close to a suitable NIC may have a different communication route from another GPU in the same host. In non-uniform memory access (NUMA) systems, locality to CPU and memory resources can also matter.

Multiple devices sharing an upstream link can compete. If two equal transfers each need 1 GB across the same shared resource with a 50 GB/s aggregate directional payload capacity, the combined 2 GB requires at least 40 ms of service on that resource in the ideal model. Dividing the capacity into 50 GB/s for each transfer would double-count it. How the switch actually schedules traffic is beyond this lesson.

### 3.4 NVIDIA NVLink and NVSwitch

NVLink is NVIDIA's high-bandwidth accelerator interconnect technology. Its generation, supported endpoints, link count and bandwidth vary by product and platform. Some systems use direct links between GPUs; others use NVSwitch devices to form a larger switched topology. NVSwitch is the switch technology, not a synonym for the link. Some supported generations provide additional collective communication acceleration inside the fabric; it is not a universal property of every switch.

```text
       Direct pair                    Switched fabric
    +------+  +------+           +------+       +------+
    | GPU A|<>| GPU B|           | GPU A|       | GPU B|
    +------+  +------+           +--+---+       +---+--+
          NVLink                    |               |
                                 +--v---------------v--+
                                 | NVSwitch fabric    |
                                 +--+---------------+--+
                                    |               |
                                 +--v---+       +---v--+
                                 | GPU C|       | GPU D|
                                 +------+       +------+
```

The arrows symbolize possible bidirectional paths. Each device still has its own local memory (omitted here for readability). Switch port capacity, path selection and contention matter; the total fabric specification is not a guarantee of a single pair's transfer rate. PCIe host paths may still exist even when NVLink is present. Multi-node NVLink fabrics also exist on selected platforms, so NVLink must not be defined as exclusively inside one server.

### 3.5 AMD Infinity Fabric links

AMD Infinity Fabric is a broader interconnect technology family. Supported AMD Instinct platforms use high-speed GPU interconnects; ROCm communication documentation refers to xGMI for applicable peer paths. These names are vendor-specific, not alternative spellings of NVLink. The device, platform design, driver and software support determine how communication works. Some platforms use a fully connected arrangement rather than a central switch.

```text
          A -------- B
          | \      / |
          |   \  /   |
          |    \/    |
          |    /\    |
          |  /    \  |
          C -------- D
```

This SIM four-device full mesh has six distinct undirected connections. The crossing lines are independent links, not a switch. A full mesh of eight devices needs 28 distinct pair connections if there is exactly one connection per pair: `8×7/2 = 28`. Each endpoint has seven peers. This calculation describes a simple topology, not the count of every physical signaling component on a product.

### 3.6 Topology comparison and bottleneck reasoning

| Topology | Potential benefit | Potential limitation |
|---|---|---|
| Direct pair | Simple path for a selected pair | Does not connect arbitrary numbers of peers |
| Full mesh | Direct path for every pair | More connections as device count grows |
| Switched | Can offer broad connectivity using switches | Port, uplink and internal capacity constraints matter |
| Shared PCIe path | Uses common host I/O infrastructure | Shared links and root-complex constraints |
| Multi-node network | Connects physically separate systems | NIC capacity, network latency and congestion |

For a simple path with multiple serial stages, the slowest sustained-capacity resource sets an upper bound on ideal steady-state throughput for one flow, provided the same payload crosses every stage. That bound does not imply that a whole message completes in `size ÷ slowest rate`; buffering, pipelining, per-stage delays and completion rules determine actual time.

The main engineering question is not which link has the most impressive name. It is which communication path the workload needs, whether that path is supported and available, and whether its capacity and latency satisfy the workload's requirements.

---

## 4. Multiple hosts and distributed communication

### 4.1 Network architecture

When workers live on different computers, they may communicate through a network instead of only through the host's device interconnect. A network consists of interfaces, links, switching/routing equipment and a protocol that allows messages to travel between systems. An Ethernet network can carry TCP/IP traffic; specialized high-performance networking can also support InfiniBand or RDMA over Converged Ethernet (RoCE), depending on configuration. A link's advertised signaling rate is not the delivered payload rate of a distributed application.

```text
 NODE A                                          NODE B
 +-------------------------+                 +-------------------------+
 | GPU A compute + VRAM    |                 | GPU B compute + VRAM    |
 |          |              |                 |          |              |
 | device/host I/O path    |                 | device/host I/O path    |
 |          |              |                 |          |              |
 | CPU, RAM, NIC A         |                 | CPU, RAM, NIC B         |
 +--------------+----------+                 +----------+--------------+
                |                                       |
                +<------ network switch/fabric ------->+
```

The diagram intentionally does not imply every message passes through CPU arithmetic or host RAM. A conventional staged path may copy GPU data to host memory before network transmission and copy received data to destination GPU memory. Some supported configurations permit direct DMA between a network adapter and GPU memory. RDMA (remote direct memory access) describes mechanisms for moving data between registered memory regions using capable network hardware, with reduced CPU data-copy work. NVIDIA GPUDirect RDMA is a specific technology that can make GPU memory accessible to a supported network device for such transfers. Drivers, memory registration, topology, network hardware, permissions and communication software must support it. Neither RDMA nor GPUDirect RDMA makes all GPUs share one ordinary local allocation.

### 4.2 Scale up versus scale out

*Scale up* often means expanding capability inside a system or tightly coupled accelerator domain. *Scale out* generally means adding participating systems. These are useful architectural descriptions, not universal boundaries: a large scale-up fabric can span multiple physical enclosures. Here we use single-host versus multi-host diagrams for clarity. More participants introduce additional coordination, network traffic, fault domains and operational dependencies.

Consider a team of four workers, two per node. If most exchanges are between the two workers on each node, fast local communication may reduce cross-network demand. If every operation requires results from all four workers, the cross-node path can become critical. Moving ranks to different devices changes the physical path, even when the mathematical computation is unchanged. A good placement plan starts with a communication graph: which participants exchange how much data, how frequently, and in which dependency order?

### 4.3 Software layers

```text
Model/application: define work and numerical dependencies
                 |
Framework: assign workers, shards, tensors and ordering
                 |
Communication library: collective or point-to-point operations
                 |
Compute runtime / driver / network stack: supported transports
                 |
GPU memory and engines -- PCIe / accelerator fabric / NICs
```

NVIDIA NCCL (NVIDIA Collective Communication Library) and AMD RCCL (ROCm Communication Collectives Library) are examples of GPU communication libraries. They support collective and point-to-point primitives and use available supported transports. PyTorch distributed features are an example of a higher software layer that can coordinate model placement and operations. MPI (Message Passing Interface) is another communication abstraction used in distributed computing. The framework's model partitioning strategy is not the same thing as the interconnect protocol. The library does not make arbitrary model layers parallelizable or allocate unlimited device memory.

At this stage, treat these names as architectural roles. Actual APIs, process launch, networking setup, communication-algorithm selection and distributed training code are deferred. Do not install these tools or start a distributed job for this lesson.

---

## 5. Interpreting bandwidth and transfer time

### 5.1 Units and direction

Use decimal units for bandwidth unless otherwise specified: `1 GB = 10^9 bytes`, `1 MB = 10^6 bytes`, `1 Gb = 10^9 bits`. A byte is eight bits. For capacity expressed in binary units, `1 GiB = 2^30 bytes = 1024 MiB`. Do not silently substitute GB for GiB.

A link can be full duplex, meaning it can transfer in opposite directions concurrently subject to its implementation and resource limits. If a symmetric link can carry 50 GB/s in each direction at the same time, the summed bidirectional rate is 100 GB/s. A one-way payload cannot use 100 GB/s just because both directions are counted. If directional rates are asymmetric, use the rate in the relevant direction; the sum does not establish either value. For an aggregate over several ports, identify which ports and directions are counted and whether the intended route can use them.

```text
           A --> B : 50 GB/s (one direction)
      [ A ] ================================ [ B ]
           A <-- B : 50 GB/s (other direction)
           sum of simultaneous directions: 100 GB/s
```

SIM, symmetric independent directions assumed. Full-duplex capability is not proof of simultaneous achieved payload throughput. Protocol traffic, memory service, shared resources and software may reduce it.

### 5.2 Calculation formulas

For a simple one-way transfer with a stated effective payload rate, ignoring fixed overhead:

\[
T_{\mathrm{ideal}}=\frac{D}{B}
\]

`D` is the payload quantity in bytes, `B` is bytes per second, and time is seconds. If decimal GB and GB/s are used consistently, the division gives seconds directly. Multiply by 1,000 for milliseconds. For a simple illustrative fixed overhead `L`, add it to the time: `T = L + D/B`. This model assumes the rate is sustained and overhead is not already included in it. If an observed effective rate was calculated over the entire elapsed interval, adding the same overhead again double-counts it.

**Roadmap example (SIM):** Transfer 1 GB from GPU A to GPU B at an assumed one-way 50 GB/s. `1/50 = 0.02 s = 20 ms`. With an additional 3 ms setup cost and 2 ms completion cost (not included in the rate), the modeled total is 25 ms. An all-reduce over 1 GB per rank is not the same operation as this one transfer; it needs a collective-specific schedule, actual communication volume, reduction work and completion boundary.

**Binary example (SIM):** Move 1 GiB at 50 decimal GB/s. `1,073,741,824 ÷ 50,000,000,000 = 0.02147483648 s ≈ 21.475 ms`. The 1 GiB message is larger than 1 GB, so it takes longer at the same rate.

**Network example (SIM):** A link is advertised at 200 Gb/s in one direction. Its raw bit-to-byte rate is `200/8 = 25 GB/s`; an ideal 0.5 GB transfer at that rate takes `0.5/25 = 20 ms`. If a synthetic effective payload rate is 20 GB/s instead, the transfer takes 25 ms before any separately counted fixed costs. Raw signaling, protocol-adjusted throughput and achieved payload throughput are different quantities.

### 5.3 Sequential and concurrent communication

Suppose A sends 1 GB to B and B sends 0.5 GB to A. The two independent one-way payload rates are 50 GB/s each. Ignore all setup, processing and contention in this SIM.

- A to B: 20 ms. B to A: 10 ms.
- If fully sequential, total = 30 ms.
- If simultaneous from the same starting instant with independent directional capacities and no other dependencies, total = `max(20,10) = 20 ms`.

The maximum applies only to the stated concurrent model, not to any arbitrary two GPU operations. For two serial transfer legs, each with its own rate, sum the times when no overlap is assumed. Example: stage 1 GB through host RAM at 25 GB/s on each leg: `40 + 40 = 80 ms`. A supported direct peer copy at 50 GB/s would model 20 ms, giving a communication-phase ratio of 4×, not necessarily 4× application speedup.

### 5.4 Message size and fixed cost

A 1 MB message at 50 GB/s takes `1/50 = 0.02 ms` (decimal units). With fixed 0.1 ms per message, total = 0.12 ms. Sending ten such messages serially takes 1.2 ms. Sending one combined 10 MB message at the same rate and one fixed cost takes `0.2 + 0.1 = 0.3 ms`. The simplified ratio is 4×. Grouping can reduce fixed overhead, but may delay early results, increase buffer size and change dependencies. Never combine messages in a way that breaks the model's correctness or synchronization order.

### 5.5 Selected published hardware specifications (SPEC)

These are documented examples to practice reading scope, not purchasing recommendations or a claim that they are the latest devices. The rates are theoretical specifications, not benchmarks.

| Configuration | Published interconnect value | Interpretation |
|---|---|---|
| PCIe Gen5 x16 link | 128 GB/s raw, sum of both directions | 64 GB/s raw per direction; line encoding and protocol overhead reduce payload capacity |
| NVIDIA H100 SXM / supported HGX H100 8-GPU platform | 900 GB/s bidirectional NVLink bandwidth per GPU; 7.2 TB/s total aggregate platform figure | Per-GPU aggregate across available NVLink connections is not a measured pairwise payload rate; platform total counts endpoint bandwidth |
| AMD Instinct MI300X 8-GPU platform | 896 GB/s published aggregate bidirectional peer-to-peer I/O bandwidth | Platform uses seven peer links per GPU in its fully connected eight-device arrangement; the published aggregate is not one peer link's payload rate |
| AMD Instinct MI300X OAM module | 128 GB/s peak Infinity Fabric link bandwidth, eight Infinity Fabric links listed in board specifications | The module's total listed links differ from the seven peer connections used per GPU in the illustrated eight-GPU platform |

For PCIe Gen5, the 128b/130b line code gives approximately `64×128/130 = 63.0154 GB/s` in one direction before further overhead (EST). Do not extrapolate this coding factor to all later PCIe generations. For the HGX figure, `8×900 = 7200 GB/s = 7.2 TB/s` (EST arithmetic matching the endpoint aggregate); the sum includes both send and receive capacity at endpoints, not a unique one-way flow count. For MI300X, `7×128 = 896 GB/s` (EST arithmetic explaining the scope of the peer-link aggregate). Eight module links do not establish eight peer connections to eight distinct other GPUs in an eight-GPU node. The selected AMD platform's seven peer links account for the stated P2P figure. Do not mix local HBM bandwidth with these interconnect values.

Do not divide a bidirectional aggregate by two unless symmetry and its scope are established; even when an arithmetic split is appropriate, the result is a theoretical directional aggregate, not the rate to a particular peer. The numbers above do not rank devices for an actual workload.

---

## 6. Collective operations and synchronization

### 6.1 What is a collective?

A point-to-point operation has a source and destination. A collective operation defines a coordinated transformation involving a group of ranks. Each rank contributes or receives data according to the operation. A group (often called a communicator or process group) identifies the participants and their logical order. In the toy examples, rank 0 runs on GPU A and rank 1 on GPU B. This mapping is a teaching assumption.

| Operation | Inputs | Output meaning |
|---|---|---|
| Point-to-point send/receive | A sender's buffer | Intended receiver obtains it |
| Broadcast | One designated rank's buffer | All participating ranks obtain a copy |
| Reduce (sum example) | Same-shaped arrays from all ranks | Designated rank obtains elementwise sum |
| All-reduce (sum example) | Same-shaped arrays from all ranks | Every rank obtains the elementwise sum |
| All-gather | Each rank contributes a same-sized chunk in this model | Every rank obtains concatenated chunks in rank order |
| Reduce-scatter | Each rank contributes a full compatible array | Elementwise reduction is divided into output chunks, one for each rank |

These descriptions specify the outcome, not the actual packet route, algorithm, device instruction count or synchronization time. A sum is one reduction operation; other supported operators may include minimum or maximum. The precise data types, counts, buffer layouts and allowed operations depend on the API.

### 6.2 All-reduce and a toy gradient average

A machine learning model stores numerical parameters. During training, a worker evaluates data and computes quantities called gradients that indicate how a change in the parameters affects an error objective. A later optimizer uses these quantities to update the parameters. For this lesson, a gradient is simply a vector of numbers; you do not need differentiation.

**Roadmap example (SIM):** Two workers have model replicas in their respective memory. GPU A calculates a toy gradient `[2,4]`, GPU B calculates `[6,8]`. These correspond entry by entry to the same two parameters.

```text
 GPU A / rank 0                    GPU B / rank 1
 input [2,4]                       input [6,8]
         \                              /
          +---- elementwise sum -------+
                   [8,12]
          +----------------------------+
          v                            v
 output [8,12]                    output [8,12]
 divide by 2                      divide by 2
 result [4,6]                     result [4,6]
```

The sum is `[2+6, 4+8] = [8,12]`. Dividing each entry by the number of equal-weight workers gives the average `[4,6]`. Both workers can now use the same combined gradient in the illustrative synchronized update. The diagram is a logical semantic model. It does not imply there is a central physical reduction device or that the sum is first calculated in host memory. Actual collective implementations may use various algorithms and hardware assistance, which are deliberately deferred.

An all-reduce configured for sum does not automatically average. An average operation where supported, or an explicit division, is needed. Do not add the vectors by concatenation, divide each rank's local gradient alone, or apply the division twice. The framework may already perform averaging. Real training also requires compatible parameter ordering, precision, synchronization and optimizer state.

### 6.3 Equal weighting versus unequal local sample counts

Averaging worker averages is valid for equal sample counts under the ordinary mean-of-sample-gradients assumption. If worker A has a local mean of 2 calculated from two equally weighted samples, and worker B has a mean of 8 from six, a simple rank average gives 5. The sample-weighted mean is `(2×2 + 8×6)/(2+6) = 52/8 = 6.5`. The denominators differ. A correct design uses the appropriate weighting for its objective and distributed framework behavior. This example does not prescribe a training algorithm; it shows why the numerical meaning of a collective matters as much as its communication rate.

### 6.4 All-gather and output size

**SIM:** Rank 0 holds `[2,4]`, rank 1 holds `[6,8]`. All-gather places `[2,4,6,8]` on both ranks, assuming rank order 0 then 1. The entries are not summed. A rank that has a two-element chunk receives a four-element result in this example.

If four ranks each contribute 256 MiB of disjoint chunks, each rank's gathered output contains `4×256 = 1024 MiB = 1 GiB`. Across four ranks, the logical output buffers contain 4 GiB. This is an output-capacity calculation, not total network bytes or incremental memory usage. If the original chunk remains separately allocated, each rank may need at least 256 MiB + 1024 MiB = 1280 MiB for these two buffers alone, plus workspace and other live allocations. In-place or reused-buffer designs differ; never double-count or omit storage without knowing lifetimes.

### 6.5 Reduce-scatter awareness

Rank 0 contributes `[1,2,3,4]` and rank 1 contributes `[5,6,7,8]`. The elementwise sum is `[6,8,10,12]`. With equal two-element output chunks ordered by rank, rank 0 obtains `[6,8]` and rank 1 obtains `[10,12]`. Unlike all-reduce, each rank receives only its designated portion. This can be useful when the following operation needs partitioned results rather than replicated ones. Again, these are result semantics, not an algorithm or transfer-volume formula.

### 6.6 Ordering, completion and failure

Collectives require agreement about participants and the corresponding operation sequence. The appropriate calls must match the communication group's contract, including counts and data types where required. If one rank expects an all-gather but another expects an all-reduce at that point, a correct result is not assured; errors, hangs or corruption may occur. A rank that exits early may leave other participants waiting. A submitted collective is not necessarily complete: the runtime's defined completion and dependency mechanisms must be respected before consuming output or overwriting buffers.

A collective is not inherently a barrier for all unrelated work on every device. Its completion has a defined scope. Do not assume that the host has waited merely because a call returned, or that every device finished at the exact same instant. Compare the complete relevant workload boundary when calculating latency.

---
## 7. Data parallelism and replicated execution

### 7.1 Model replicas and independent work

A model is a numerical computation with parameters (weights). A replica is a copy of the model's required state on another worker. Data parallelism divides the input data while replicating the computation structure and, in the simplest design, its parameters. Each device processes its own portion of the inputs.

```text
             Input batch: four examples
                   /             \
         examples 0,1           examples 2,3
                |                       |
        GPU A: model W          GPU B: model W
                |                       |
         local outputs           local outputs
```

For inference (using a model to generate outputs rather than updating it), independent requests can often be routed to replicas and returned independently. No gradient exchange is required for ordinary read-only independent inference. Some applications still need shared scheduling, state management, request aggregation or other communication. Two replicas can improve aggregate request throughput without halving the latency of an individual request.

For synchronized data-parallel training, the replicas start with matching model parameters. The workers compute local gradients using different training examples. They exchange and combine corresponding gradient entries before updating the replicas, according to the framework's defined synchronization semantics. Under the ordinary equal-weight synchronized example, each uses the same averaged gradient and compatible optimizer state. They must apply compatible updates; merely exchanging gradients does not independently establish identical model state.

```text
        GPU A                             GPU B
    replica W at step t               replica W at step t
          |                                 |
     local examples                    local examples
          |                                 |
      gradient A                        gradient B
          +-------- gradient collective ------+
          |                                 |
       common g                          common g
          |                                 |
     update replica                    update replica
```

The simplified diagram places communication after local gradient computation. Real frameworks may begin exchanging gradients while other gradients are still being calculated, subject to dependencies. Detailed scheduling and backward computation are deferred. This lesson does not require a model or training code.

### 7.2 Capacity trade-off of replication

Suppose a complete inference replica requires 5 GiB of weights, 1 GiB of other live state and 0.5 GiB of reserve (SIM). Each of two 8 GiB devices can hold its own 6.5 GiB planning demand. Across the system the model weights alone occupy 10 GiB because there are two copies. Each device has 1.5 GiB of headroom. If the weight payload grows to 9 GiB, neither device can hold a complete ordinary replica even before other memory costs. Replication is not a memory-partitioning strategy.

Training may duplicate more than weights, for example gradient and optimizer state, and some training frameworks shard selected state while preserving a data-parallel computation pattern. Therefore do not assume that every kind of data parallelism replicates every byte of state. The simple replicated design here deliberately separates this concept from more advanced sharded training systems.

### 7.3 Throughput versus individual latency

Two independent GPUs each complete one request every 40 ms, assuming no contention, no extra request scheduling delay, equal quality and a steady supply of independent requests (SIM). One device completes `1000/40 = 25 requests/s`; two achieve 50 requests/s in the ideal steady state. Each request still takes 40 ms in the stated model. A queue can add further latency. This is a throughput gain, not a 2× improvement in individual request latency.

If the arrival rate is 30 requests/s, one device cannot sustainably complete all arrivals under these assumptions; two have sufficient nominal service capacity. This alone does not establish real tail latency or reliability under bursty arrivals. Measure request arrival, queue wait, service and completion boundaries separately in a later authorized deployment study.

---

## 8. Model partitioning, tensor parallelism and pipeline parallelism

### 8.1 What model partitioning changes

Model parallelism is a broad family of techniques that divide parts of the model's computation or state across devices. Rather than each device holding a full ordinary replica, selected parts of the state or operations are distributed explicitly. Some parts may still be duplicated. The application or framework defines which device owns each part, when inputs become available, and how to combine intermediate results.

There are two useful introductory patterns:

- **Tensor parallelism:** divide a large numerical operation or its tensors across devices. Workers may produce disjoint output portions or partial contributions to the same output. Communication depends on the partition dimension and what the next operation needs.
- **Pipeline parallelism:** divide the model's sequential computation into stages, each assigned to a device or group of devices. Intermediate activations (computed numerical outputs) cross stage boundaries. Multiple independent input portions can occupy different stages concurrently when the schedule permits.

The patterns are not mutually exclusive. Large systems can combine them with data parallelism and state sharding, but designing such systems is not an objective of this foundational lesson.

### 8.2 Tensor partition by output columns

Recall lesson 08. Multiply input row `x = [2,3]` by the weight matrix `W = [[1,4],[2,5]]`.

```text
              x = [2,3] (available to both devices)
                        /                   \
          GPU A: first column           GPU B: second column
               [1,2]                         [4,5]
                  |                             |
          2×1 + 3×2 = 8                2×4 + 3×5 = 23
                  +-------------+---------------+
                    logical output [8,23]
```

The input is replicated, but the weight columns and output positions are partitioned. If the next operation requires a full output on both workers, an all-gather could assemble the two partial outputs in rank order, provided the partition layout and API match. If the next operation can consume its local shard, gathering immediately may be unnecessary. Communication can be determined only by considering the next consumer, not by the mathematical operation name alone.

### 8.3 Tensor partition along the reduction dimension

Now divide the same multiplication along the inner dimension. GPU A owns the first input entry and the first row of W; GPU B owns the second input entry and the second row of W.

```text
GPU A contribution: 2 × [1,4] = [2,8]
GPU B contribution: 3 × [2,5] = [6,15]
Elementwise sum:                [8,23]
```

The correct result is the same as before, but the communication semantics differ. Concatenating `[2,8]` and `[6,15]` would produce an incorrect four-element result. An all-reduce sum can reconstruct the full two-element result on both participants when that layout is required. Another design might reduce only to one consumer or keep a partitioned reduction result. Both examples are exact arithmetic with small integers; real floating-point reduction order may change rounding. Equivalent mathematical outputs must still be checked for acceptable numerical quality in a real implementation.

### 8.4 Pipeline partitioning

```text
Input -> GPU A: model stage 1 -> activation buffer -> GPU B: stage 2 -> result
             owns stage 1 weights                 owns stage 2 weights
```

One request cannot enter stage 2 before the required stage 1 result is available. If the model has distinct groups of layers, moving a stage to another device can distribute the weights. It also introduces data transfer and synchronization at the boundary. Some operations may require additional shared state or non-adjacent dependencies, so the diagram is deliberately simple.

**SIM timing example:** Stage 1 takes 8 ms, transfer takes 2 ms and stage 2 takes 10 ms. Assume three independent resources (stage 1, link, stage 2), sufficient buffers, one request per resource at a time, exact durations, no contention or other overhead. A single request takes `8+2+10 = 20 ms`. For three independent requests, one feasible schedule is:

| Request | Stage 1 interval (ms) | Transfer interval (ms) | Stage 2 interval (ms) | Completion (ms) |
|---|---|---|---|---:|
| 0 | 0–8 | 8–10 | 10–20 | 20 |
| 1 | 8–16 | 16–18 | 20–30 | 30 |
| 2 | 16–24 | 24–26 | 30–40 | 40 |

The total elapsed time for all three is 40 ms, not 60 ms as it would be if the full phases of each request were performed sequentially before admitting the next. Some stages wait for data or another resource; fill and drain costs remain. The steady interval is 10 ms between completions in this idealized schedule, limited by the slowest stage. Requests 1 and 2 have different completion times relative to their stage-1 start; the pipeline throughput is not the reciprocal of every request's end-to-end latency. No actual runtime schedule is asserted.

### 8.5 Compare the patterns

| Pattern | What is replicated or divided? | Example communication need | Main planning question |
|---|---|---|---|
| Independent inference replicas | Whole model copied; requests divided | Request routing and result delivery | Can each replica fit and meet latency targets? |
| Simple synchronized data parallel training | Model replicas; different samples | Combine gradients | Are updates correct and scaling costs acceptable? |
| Tensor parallelism | Selected tensors and arithmetic partitioned | Partial-result combination or gather | Is each operation partitionable, and are link costs acceptable? |
| Pipeline parallelism | Stages or layers partitioned | Activations at stage boundaries | Is the schedule balanced with enough buffer capacity? |
| State sharding (awareness) | Selected training/model state distributed | Collect state or redistribute results as needed | Are temporary materialization peaks and communication accounted for? |

Do not choose a method just because it reduces stored weights. A method must support the model graph, requested numerical format, runtime, device placement, and total simultaneous allocation requirements. Different strategies can produce very different communication patterns for the same nominal model size.

---

## 9. Scaling mathematics and communication overhead

### 9.1 Fixed-workload comparison

For a fixed workload with the same input, required output quality and timing boundary, define `T1` as single-device elapsed time and `Tp` as elapsed time using `p` devices.

\[
S_p=\frac{T_1}{T_p},\qquad E_p=\frac{S_p}{p}\times100\%
\]

Speedup is dimensionless. The efficiency here is a **fixed-workload scaling efficiency**, not GPU utilization, occupancy, lane efficiency, energy efficiency or a measured fraction of peak FLOP/s. Ideal linear scaling in this simple model gives `Sp = p`, `Ep = 100%`. Real outcomes can differ because the amount of work, cache behavior, memory layout and software paths may change. When comparing different total workload sizes, report throughput and the chosen scaling scenario rather than applying this fixed-workload ratio without qualification.

### 9.2 Roadmap worked example (SIM)

A task takes 100 ms on one GPU. Two GPUs divide the computation perfectly, so the computation phase takes 50 ms. Communication and coordination add 30 ms. No overlap is assumed, and no other time is omitted from the stated boundary.

```text
Single device: [---------------- computation 100 ms ----------------]
Two devices:   [------- compute 50 ms -------][-- comm 30 ms --]
```

- Two-device elapsed time = `50+30 = 80 ms`.
- End-to-end speedup = `100/80 = 1.25×`.
- Scaling efficiency = `1.25/2×100 = 62.5%`.
- Elapsed time reduction = `(100−80)/100×100 = 20%`.
- Aggregate allocated device-time = `2×80 = 160 GPU-ms`, versus `1×100 = 100 GPU-ms` for the baseline.

The two GPUs finish sooner, but consume 60% more allocated GPU-time under this simplified reservation model. Allocated device-time is not the same as active compute time or energy. A device may be reserved while waiting for communication. A cost model must include how resources are billed.

### 9.3 Scaling break-even

If all baseline work is ideally divisible, no additional serial computation exists, and extra non-overlapped overhead is `H`, the toy model is `Tp = T1/p + H`.

To improve latency, require `Tp < T1`, equivalently `H < T1(1−1/p)`. For `T1 = 100 ms` and two GPUs, the extra overhead must be less than 50 ms. At exactly 50 ms, elapsed time equals the baseline; above 50 ms, the alternative is slower. This is not a formula for actual communication time. It shows the allowable overhead budget under the assumptions.

If some baseline work remains serial, use a more explicit phase model: `Tp = Ts + Tparallel/p + H`. Example: baseline 20 ms serial plus 80 ms divisible work. Two-device ideal computation is `20+40 = 60 ms`. With 15 ms of extra communication, the total is 75 ms, speedup is approximately 1.333×, and scaling efficiency is 66.67%. The permitted overhead for any latency improvement is less than 40 ms, not 50 ms. A serial portion limits the benefit of additional devices even before communication is counted.

### 9.4 Compare two and four GPUs

SIM, all work perfectly divisible, all listed additional overhead sequential and same quality/inputs. Each row is a separate assumption, not a forecast from the number of devices.

| GPUs | Ideal compute | Additional overhead | Total time | Speedup | Scaling efficiency | Allocated GPU-ms |
|---:|---:|---:|---:|---:|---:|---:|
| 1 | 120 ms | 0 ms | 120 ms | 1× | 100% | 120 |
| 2 | 60 ms | 20 ms | 80 ms | 1.5× | 75% | 160 |
| 4 | 30 ms | 45 ms | 75 ms | 1.6× | 40% | 300 |
| 8 | 15 ms | 110 ms | 125 ms | 0.96× | 12% | 1000 |

From two to four GPUs, total time decreases by only `80−75 = 5 ms`, or 6.25% of the two-device time, while reserved GPU-time increases from 160 to 300 GPU-ms (87.5%). Eight GPUs are slower than one in this hypothetical example. The correct conclusion is about the stated assumptions, not a universal limit for real eight-GPU systems.

### 9.5 Overlap and exposed overhead

Suppose a computation phase has 60 ms of work and a communication phase requires 20 ms. If none overlaps, total is 80 ms. If 12 ms of the communication can be overlapped with eligible independent computation, and there are no other changes, total is `60+20−12 = 68 ms`. If the entire 20 ms can be overlapped without slowing computation, the minimum under this two-phase model is 60 ms. In practice, overlap can contend for memory bandwidth or other resources, lengthen both phases, or be prevented by dependencies. No automatic overlap is promised by asynchronous submission.

When reading a performance trace later, distinguish total collective duration from communication on the critical path (the dependency chain determining completion). Reducing a phase that is already fully hidden may not reduce the elapsed time of the whole step. Similarly, an idle GPU waiting for a slow worker may be functioning correctly; increasing its local compute rate may not resolve the waiting.

### 9.6 Stragglers and synchronization

A straggler is a participant that finishes its required contribution later than others. Imagine worker A produces its input after 40 ms and worker B after 55 ms. A collective begins only when both inputs are ready, takes 15 ms, and an additional common update takes 5 ms (SIM). End-to-end step time is `max(40,55)+15+5 = 75 ms`. A waits 15 ms for B's input readiness. Averaging 40 and 55 would not give the readiness time. If A alone becomes 2× faster, it finishes at 20 ms and the critical-path total stays 75 ms under these assumptions.

In real systems, data preparation, unequal partitions, resource contention, network congestion, memory pressure or software issues can cause variable readiness. Before calling the network slow, separate worker readiness time from communication and completion time.

---

## 10. Engineering trade-offs, cost and real-world applications

### 10.1 Cost per equivalent accepted result

Use matched workload boundaries and equivalent accepted numerical quality. If devices are reserved for a time `t` and have identical hourly price `c`, the device-only cost is `p×t_hours×c`. Different prices require summing each device's own time and rate. Actual billing may include a minimum duration, entire-node charges, host/network/storage costs, idle capacity or other fees. Do not treat the synthetic calculation as a provider quotation.

**SIM example:** One GPU completes a job in 120 seconds; two GPUs finish the same job in 80 seconds. Hypothetical price is ₹100 per reserved GPU-hour, continuous proportional billing and no other costs. One GPU costs `120/3600×100 = ₹3.333...`. Two cost `2×80/3600×100 = ₹4.444...`. The two-device job is 1.5× faster but costs about 33.33% more in device-only charges. If the job has a strict 90 s deadline, the single GPU is ineligible and the two-GPU plan satisfies the synthetic deadline. If the deadline is 150 s and both meet all other requirements, the single-device plan has the lower modeled cost. Real decisions also include reliability, throughput and other expenses.

For identical hourly prices and the same fixed job, two devices cost less than one only if their combined allocated device-time is lower (equivalently `2×T2 < T1` under the simple model). A model that needs multiple devices merely to fit may not have a feasible single-device baseline, in which case do not invent a speedup or cost ratio. Compare with another feasible solution.

### 10.2 Power and energy awareness

Energy is power integrated over time; for a constant or interval-average power value, `E = Pavg×t`. A shorter runtime need not mean lower energy. SIM: single-device route uses 250 W average full-system power for 4 s, so energy is 1,000 J. A two-device route uses 400 W full-system average for 3 s, so energy is 1,200 J. The second is faster but uses 20% more energy per completed job. Do not multiply a whole-system power figure by device count, substitute thermal design power for measured average power, or combine device-only power on one route with full-system power on another.

### 10.3 Applications and architectural questions

| Industry application | Why multiple devices may help | What can defeat the benefit? |
|---|---|---|
| Large-model training | Divide data, computation or state | Gradient exchange, stragglers, memory peaks, incompatible runtime |
| LLM inference for a model larger than one device | Distribute supported model state | Per-token communication, duplicated state, tight per-device budgets |
| High-volume inference service | Replicate a model and route requests | Shared CPU/network bottleneck, uneven arrivals, additional operational cost |
| Scientific simulations / HPC | Divide a spatial or numerical problem | Boundary exchanges, synchronization, load imbalance |
| AI infrastructure selection | Match network and accelerator topology to job patterns | Mistaking aggregate interconnect numbers for sustained workload performance |

Here a *token* is a small unit of model input/output text representation; detailed LLM execution is deferred. In a sharded language model, repeated intermediate exchanges may affect individual generation latency even when model fit is achieved. In an independent-replica service, each complete replica may process separate requests, improving capacity without the same cross-device computation pattern.

### 10.4 Hard constraints before preferences

A defensible multi-GPU architecture review considers these in order:

1. Workload purpose: fit, latency, throughput or a combination; establish required quality and boundary.
2. Exact GPU and software support: vendor, device variants, runtime and framework compatibility, model partition features and group setup.
3. Physical layout: identify local memories, interconnect links, switches, NICs and nodes; distinguish reported capability from confirmed transfer path.
4. Memory feasibility: each device's usable budget and simultaneous peak demand, including duplicated and temporary state.
5. Numerical correctness and synchronization: correct output layouts, reduction operators, sample weighting, ordering and failure policy.
6. Operational constraints: authorized device allocation, tenant isolation, network access, reliability and privacy.
7. Performance and economics: compare only feasible candidates, using matched end-to-end latency, throughput, cost and energy evidence.

If a necessary condition is known unsupported, reject that route rather than averaging its status with other successful checks. If an essential condition is UNKNOWN, keep the proposal pending; do not call it supported or failed simply because information is absent. A candidate satisfying all documented constraints still requires later validation under authorized representative conditions.

---

## 11. Troubleshooting and safe topology interpretation

### 11.1 Symptoms are not causes

| Symptom or claim | Plausible explanations | Evidence needed before a conclusion |
|---|---|---|
| Two GPUs detected but workload uses one | Single-device application, visibility restriction, unsupported backend, scheduler assignment | Authorized device visibility, application placement and supported runtime behavior |
| Peer path reported unavailable | Hardware topology, OS/driver capability, virtualization or policy | Exact configuration and official support scope; approved inventory |
| A 12 GiB allocation fails on two 8 GiB GPUs | Per-device capacity, runtime reserve, allocation layout | Per-device memory ledger and explicit partition design |
| Multi-GPU job is slower | Serial work, communication overhead, imbalance, resource contention | Matched phase timings and workload scope from a later authorized measurement |
| Collective does not complete | Missing participant, mismatched operation/order/type/count, connection or device failure | Sanitized application status, rank participation and approved operator investigation |
| Gather triggers memory pressure | Larger output per rank, simultaneously live inputs, workspace | Buffer sizes, lifetimes and per-device peak demand |
| High bandwidth specification but low application rate | Different direction/endpoint scope, bottleneck, overhead or dependencies | Link path, units, message sizes, relevant payload and timing boundaries |
| Lower local utilization on one device | Waiting, data starvation, skew, intentional small workload | Worker readiness and timeline evidence, not one utilization snapshot |

Do not fix a hypothetical problem by guessing which driver to reinstall or by disabling security controls. A missing link label is not proof of physical hardware failure. An inaccessible GPU is not proof that the machine has no GPU. A compatibility investigation must respect the OS, virtualization and authorization boundary from lesson 11. A hang must not be deliberately induced for this lesson; report an existing issue through the authorized support process if relevant.

### 11.2 Read topology without running a workload

The default Path B requires only the synthetic diagrams and tables supplied here. Read the conceptual matrix below as an abstract topology description, not literal tool output.

| Pair | Hypothetical inventory label | Interpretation |
|---|---|---|
| A–B | Direct accelerator link | A candidate high-speed peer route; capability and actual use not established |
| A–C | Shared PCIe path | Candidate path through platform I/O; actual P2P support UNKNOWN |
| B–C | Shared PCIe path | May share bandwidth with A–C; no independent capacity guarantee |
| A–D | Separate hosts, network path | Requires supported inter-node transport; network speed UNKNOWN |

Path A is strictly optional and only for a locally authorized, already available environment. If an existing NVIDIA SMI utility is accessible without elevated rights and inventory collection is permitted, its read-only `nvidia-smi topo -m` topology display can be consulted on a supported platform. This is an inventory query, not a GPU workload or bandwidth test. Interpret the matrix using the legend from the same utility version; for example, NVLink-related labels describe reported connectivity, while PCIe-related labels distinguish types of paths. A display is not a proof of functional peer access or available throughput. Some utility/platform combinations have limited reporting. Do not run peer tests or modify settings.

For AMD, other accelerators, macOS, Windows, virtual or restricted systems, use only pre-existing authorized inventory information already available through approved tools or documentation; do not install a tool for parity. A single-GPU machine cannot establish a multi-device transfer path by observation. If no suitable inventory is present, use Path B without penalty. Do not substitute another machine's output for yours.

Record only anonymous logical labels (A, B, C), device model if allowed, coarse link type, and the evidence class. Omit raw command output containing hostnames, NIC names, addresses, UUIDs, serials, device identifiers and unrelated data. Do not publish a topology diagram of a private infrastructure without permission. An existing authorized local observation is OBS for the recorded inventory fields only. Specification facts remain SPEC. The data rates and timings of your paper exercises remain SIM. Any unestablished field is UNKNOWN.

### 11.3 Safe escalation and failure awareness

In a distributed job, one device or network failure can affect the entire group. A collective may need every participating rank; continuing with a missing contribution can produce a wrong mathematical result. A production application needs an explicit policy for detecting incomplete work, reporting failures, preserving consistent state and safely recovering or retrying. Independent serving replicas can sometimes isolate failures more readily than a tightly coupled model partition, but failover depends on routing and state management. These are architecture awareness points, not recovery instructions. Do not start, stop, reset or reconfigure any job or device for this activity.

---

## 12. Guided practical activity — Draw, reduce and budget a multi-GPU system

**Purpose:** Demonstrate multi-device architectural reasoning, numerical reduction and performance budgeting without access to accelerators. This lesson-level guided activity is not the later module lab or assessed project.

**Materials:** Paper, existing calculator or plain-text editor. Use synthetic data only. No GPU workload, remote connection, software installation, configuration changes, privilege escalation or cost. Path B is sufficient.

### 12.1 Draw memory and topology boundaries

Draw system X with two 8 GiB GPUs on one host. Include CPU, host RAM, each GPU's VRAM, PCIe path(s) and an optional peer link. Then draw system Y with one 8 GiB GPU on each of two hosts, adding one NIC per host and a network fabric. Label the two memory pools separately in each diagram. Explain why the inventory total of 16 GiB is not the maximum ordinary allocation per device. Mark unsupported or unverified peer paths UNKNOWN, rather than assuming them to be available.

### 12.2 Simulate a collective with index cards

Write `[4,2]` on the A card and `[8,10]` on the B card. Give each a rank label (0 and 1). First calculate a sum all-reduce, place its result on both cards, and then calculate the equal-weight average. Next reset to the original vectors and perform an all-gather. Compare result length and ordering. Do not concatenate when a sum is requested.

Expected check: sum `[12,12]` on both; average `[6,6]` on both; gathered `[4,2,8,10]` on both. These numbers are SIM. No network operations occurred.

### 12.3 Simulate a memory ledger

A 12 GiB weight payload is divisible into two 6 GiB shards according to a hypothetical supported partition. Each device has an 8 GiB usable budget. On A and B, respectively, additional workspace is 0.75 and 1.25 GiB, communication buffers 0.25 GiB each and reserve 0.5 GiB each. Calculate demand and headroom. Decide whether the plan passes the simplified budget. Then increase B's workspace by 0.25 GiB and repeat.

Expected check: A = 7.5 GiB demand, 0.5 GiB headroom; B = 8 GiB demand, zero headroom after included reserve. The initial plan is a conditional planning fit; B has no further margin beyond the declared reserve. After the increase B = 8.25 GiB and fails by 0.25 GiB. Do not execute the allocation. Record the needed partition support, memory lifetime and quality evidence separately.

### 12.4 Calculate communication and scaling

In system X, an assumed peer route sustains 40 GB/s of one-way payload bandwidth; in system Y, the assumed network route sustains 10 GB/s end to end. Send 400 MB of synthetic payload once, no fixed costs. Compute both transfer times. A fixed job takes 90 ms on one GPU; two GPUs need 45 ms of computation plus 15 ms of communication on X or 50 ms on Y. Treat these communication times as separately stipulated complete additional phase times, not as the single-transfer values just calculated. Compute speedups and efficiencies with no overlap.

Expected check: transfer times 10 ms and 40 ms. X completes the job in 60 ms, speedup 1.5×, efficiency 75%. Y completes in 95 ms, speedup `90/95 ≈ 0.947×`, efficiency about 47.37%. X's modeled job meets a 70 ms deadline; Y does not. These comparisons assume equivalent quality and compatibility. The result does not establish actual performance of any PCIe, NVLink or network implementation.

### 12.5 Evidence and reflection

Create a small record in your own journal (do not edit this lesson):

| Field | What to record |
|---|---|
| Session and route | Date, Path B or optional authorized Path A |
| Evidence identifier | `L14-E01` or another unique lesson-local ID |
| Class | SIM for each paper trace; SPEC, EST, OBS or UNKNOWN separately as applicable |
| Inputs and assumptions | Exact synthetic capacities, rates, participant mapping and phase times |
| Own diagrams and calculations | Preserve your first attempt and corrections |
| Decision | Fit, latency and throughput conclusions with explicit limitations |
| Missing evidence | Partition support, real per-device budgets, actual path and quality/performance validation |
| Privacy | Anonymous labels; no raw topology inventory or sensitive identifiers |

Answer in your own words: what would you need to verify before recommending a multi-GPU design? Which problem are you solving: capacity, latency or throughput? Which link or memory boundary is most important? What result would cause you to reject the proposal?

The independent learning-notes exercise is separate: average `[3,5]` and `[7,9]`, then compare a 120 ms single-device job with 60 ms computation plus 20 ms communication on two devices. Do it independently and consult the journal's answer reference after your attempt. Do not mark a lesson mastered merely because the file is developed.

---
## 13. Independent practice, solutions and formula reference

Complete all questions on a new sheet before consulting the solutions. Unless identified as a specification-reading task, all values are SIM. Write units, timing boundaries, and assumptions explicitly. Use no device workloads or network connections.

### 13.1 Independent questions

**Q01 — Device count and memory:** A workstation has two 10 GiB discrete GPUs. Can one accept an ordinary 14 GiB device-local allocation? What does 20 GiB mean, and what extra evidence would support a partitioned design?

**Q02 — Topology:** Draw two GPUs under the same PCIe switch, then draw two GPUs in separate nodes. Mark CPU, RAM, VRAM, switch and NIC boundaries. Explain one possible staged path and one supported direct path. Explain whether the drawing establishes P2P support.

**Q03 — Mesh and switch:** Five devices are connected with exactly one undirected link per pair. How many links are required? How many peers per device? In a conceptual alternative each device connects to a central switch with one link. How many endpoint links are needed, and why is this not a proof that the switched design has equal throughput?

**Q04 — Terminology:** Distinguish PCIe, NVLink, NVSwitch, Infinity Fabric and a network NIC. Is NVLink guaranteed on every NVIDIA GPU? Must all multi-node traffic use Ethernet or InfiniBand?

**Q05 — Direction and units:** An invented symmetric full-duplex link is rated at 160 GB/s combined across both directions. Assume each direction has equal capacity. What is the one-way rate? What is the ideal time for a 2 GB one-way payload? Explain why the advertised combined rate cannot be used directly.

**Q06 — PCIe interpretation:** For a PCIe Gen5 x8 link using 32 GT/s per lane and 128b/130b encoding, calculate raw bandwidth per direction, raw summed bidirectional rate and encoding-adjusted rate per direction. Explain the limitation of these estimates.

**Q07 — Network units:** An invented link has 100 Gb/s raw signaling in one direction. Convert it to GB/s. At a stipulated sustained 10 GB/s payload rate, calculate time for 250 MB and for 256 MiB, excluding fixed overhead.

**Q08 — Transfer sequencing:** A sends 0.8 GB to B at 40 GB/s. B sends 0.6 GB to A at 30 GB/s. With no fixed overhead, calculate total time for sequential transfers and then for ideal simultaneous independent directions. Name the assumptions.

**Q09 — Message overhead:** Six serial transfers each move 2 MB at 20 GB/s, with 0.15 ms fixed overhead per message. Compare total time with one combined 12 MB transfer at the same rate and one fixed cost. Calculate the ratio and identify one risk of batching.

**Q10 — Sum and average:** Three workers hold `[1,4]`, `[5,2]`, `[3,9]`. Calculate the sum all-reduce and equal-weight average. What is present on rank 1 after the sum operation? What changes for a reduce-to-rank-0 operation?

**Q11 — Weighted reduction:** Worker A's local sample mean is 4 from three equally weighted samples; B's is 10 from nine. Calculate the unweighted rank average and sample-weighted mean. Explain why they differ.

**Q12 — All-gather and memory:** Three ranks have `[2,8]`, `[1,3]`, `[9,4]`. Show the rank-ordered all-gather result on rank 2. Then consider a separate case in which each rank supplies a 128 MiB chunk. Compute output payload per rank, aggregate output payload and the local input-plus-output payload assuming separate live buffers.

**Q13 — Reduce-scatter:** Two ranks hold `[2,4,6,8]` and `[1,3,5,7]`. Compute a sum reduce-scatter with equal rank-ordered chunks. Compare the outputs with all-reduce and all-gather.

**Q14 — Tensor partition:** Multiply `[3,2]` by `[[2,1],[4,3]]`. First partition by output column, then by inner dimension. Show local results and the operation needed to reconstruct the full output. Explain why gathering the inner-dimension partial contributions is not equivalent to summing them.

**Q15 — Pipeline:** Two compute stages take 6 and 9 ms, with a 3 ms transfer between them. Three requests can use independent resources with sufficient buffers, no contention or extra overhead, and one request per resource at a time. Draw a valid earliest-start schedule, determine all completion times, and compare elapsed time with fully sequential requests.

**Q16 — Memory sharding:** Two 10 GiB devices have usable planning budgets equal to 10 GiB each in this SIM. A divisible 15 GiB weight payload is split into 7 GiB on A and 8 GiB on B. A needs 1.5 GiB additional live state, B needs 1 GiB, and both need 0.5 GiB communication buffer plus 0.5 GiB reserve. Calculate each demand and headroom. If B needs a further 0.75 GiB transient buffer, what is the decision? Can A's spare capacity fix B automatically?

**Q17 — Scaling:** A fixed workload takes 160 ms on one GPU. Four GPUs take 40 ms ideal computation plus 60 ms communication, sequentially. Calculate elapsed time, speedup, scaling efficiency, percentage latency reduction and reserved GPU-ms ratio. What overhead would make the four-GPU route exactly break even in latency?

**Q18 — Straggler and overlap:** Rank readiness times are 30, 45 and 35 ms. After all are ready, a collective takes 12 ms, followed by 3 ms common update. Calculate total time and rank 0's readiness wait. Separately, a two-phase model has 50 ms computation and 18 ms communication with 8 ms overlap. Calculate elapsed time. Explain why the two scenarios cannot be added together as one measured trace.

**Q19 — Cost and energy:** One route uses one GPU for 180 s at an assumed ₹120 per GPU-hour; another uses three for 80 s at the same rate. Compute both device-only costs and their ratio. A separate synthetic full-system power assumption is 200 W for the first and 500 W for the second throughout their execution. Calculate energy and compare both routes if the deadline is 100 s. What other requirements are missing?

**Q20 — Engineering decision and safety:** A fictional server has two detected GPUs and a report of an accelerator link. A 14 GiB model is proposed for devices with 8 GiB each, no supported partition documented, and no usable-memory budgets. A teammate suggests assuming 16 GiB unified VRAM, forcing peer access and running a bandwidth stress test. Explain the correct decision, the missing evidence, safe next action, and the difference between SPEC, EST, SIM, OBS and UNKNOWN in this case.

### 13.2 Solutions and reasoning

**A01.** Neither 10 GiB device can hold a single ordinary 14 GiB local allocation. The inventory total is 20 GiB across two physical pools, not one local budget. Require a supported partition, per-device peak live requirements including temporary/replicated state, mapping and communication support, and output-quality evidence.

**A02.** Your first drawing should show distinct GPUs with separate VRAM, a shared PCIe switch connected to host I/O, CPU and host RAM. A possible host-staged route is A VRAM to host RAM to B VRAM; a supported direct route can use the PCIe fabric without that staging. Your second drawing should have two separate host boundaries, one GPU and NIC per host, and a network fabric connecting the NICs. Direct access via network hardware requires specifically supported paths. A sketch is SIM and proves no actual P2P access.

**A03.** Mesh links `5×4/2 = 10`; four peers per device. A conceptual five-port-or-more central switch uses five endpoint links. Port rates, internal switching capacity, routing and contention determine performance; connection count alone is insufficient.

**A04.** PCIe is a general-purpose I/O link technology. NVLink is a vendor-specific NVIDIA interconnect; NVSwitch connects supported NVLink endpoints into a switched fabric. AMD Infinity Fabric is an interconnect family with supported GPU peer links on selected platforms. A NIC connects a system to a network. Not all NVIDIA devices or platforms support NVLink; selected multi-node accelerator fabrics can span host boundaries without using Ethernet or InfiniBand for every exchange.

**A05.** Symmetric one-way capacity = `160/2 = 80 GB/s`. Ideal time `2/80 s = 0.025 s = 25 ms`. The combined bidirectional number counts two independent directions. It does not permit a single directional transfer to consume both capacities.

**A06.** Raw one-way = `32×8/8 = 32 GB/s`; raw bidirectional aggregate = 64 GB/s; encoding-adjusted one-way = `32×128/130 ≈ 31.508 GB/s`. These are EST calculations from the stated signaling and lane assumptions, before protocol, routing and memory-system overhead, not measured copy throughput. A nominal link width must match the negotiated link to apply this result.

**A07.** `100/8 = 12.5 GB/s` raw. At 10 GB/s, 250 MB takes `250/10 = 25 ms`. 256 MiB is `256×1,048,576 = 268,435,456 bytes`, so time is `268,435,456/10^10 s = 26.8435456 ms`. The binary message is larger than 256 decimal MB; retain the unit conversion.

**A08.** Each direction takes `0.8/40 = 0.02 s` and `0.6/30 = 0.02 s` = 20 ms. Serial total 40 ms; ideal simultaneous total 20 ms. Both independent payload rates must be achievable at once with no contention, dependencies or separately counted overhead. A full-duplex label does not guarantee these assumptions.

**A09.** One 2 MB copy takes `2/20 + 0.15 = 0.25 ms`. Six take 1.5 ms. One 12 MB copy takes `12/20 + 0.15 = 0.75 ms`. Ratio `1.5/0.75 = 2×` for communication in the model. Larger messages can delay early consumers or require larger simultaneous buffers.

**A10.** Sum = `[1+5+3,4+2+9] = [9,15]`; average `[3,5]`. After sum all-reduce rank 1 has `[9,15]` just like the other ranks. Reduce-to-rank-0 guarantees the reduced result on the designated rank, not on every rank. Other ranks' receive buffers are not assumed to hold the result.

**A11.** Unweighted `(4+10)/2 = 7`. Sample-weighted `(3×4+9×10)/12 = 102/12 = 8.5`. The workers contributed different numbers of equally weighted samples. The correct numerical reduction depends on the intended objective and framework normalization.

**A12.** All-gather returns `[2,8,1,3,9,4]` on rank 2 and each other rank. Per-rank output is `3×128 = 384 MiB`; aggregate output `3×384 = 1152 MiB` (1.125 GiB). With separate live input and output buffers, local payload is `128+384 = 512 MiB`, excluding other allocations. These are logical payload sizes, not wire traffic or measured allocator usage.

**A13.** Sum is `[3,7,11,15]`. Rank 0 gets `[3,7]`, rank 1 gets `[11,15]` for reduce-scatter. All-reduce places `[3,7,11,15]` on both. All-gather places `[2,4,6,8,1,3,5,7]` on both for the original inputs. The operations have different output sizes and meanings.

**A14.** Output-column split: GPU A computes `3×2+2×4 = 14`; B computes `3×1+2×3 = 9`. Gather disjoint positions as `[14,9]` if both need the full vector. Inner-dimension split: A produces `3×[2,1] = [6,3]`; B produces `2×[4,3] = [8,6]`. Elementwise sum yields `[14,9]`, e.g. sum all-reduce when both need the output. Gathering yields `[6,3,8,6]`, not the required result.

**A15.** One earliest-start schedule:

| Request | Stage 1 | Transfer | Stage 2 | Complete |
|---|---|---|---|---:|
| 0 | 0–6 | 6–9 | 9–18 | 18 ms |
| 1 | 6–12 | 12–15 | 18–27 | 27 ms |
| 2 | 12–18 | 18–21 | 27–36 | 36 ms |

The entire batch takes 36 ms versus `3×(6+3+9) = 54 ms` if complete requests run serially. Ratio 1.5× for the batch in this model. Stage 2 determines the ideal steady interval of 9 ms. It does not mean each request has 9 ms latency. Actual runtime scheduling and buffer capacities remain unverified.

**A16.** A = `7+1.5+0.5+0.5 = 9.5 GiB`, leaving 0.5 GiB. B = `8+1+0.5+0.5 = 10 GiB`, leaving zero after reserve. Adding the transient buffer gives 10.75 GiB on B, exceeding its budget by 0.75 GiB. Reject the altered plan; A's capacity cannot automatically extend B's local memory. Even a new feasible partition would require software and quality validation.

**A17.** `T4 = 40+60 = 100 ms`; speedup `160/100 = 1.6×`; scaling efficiency `1.6/4×100 = 40%`; reduction `(160−100)/160 = 37.5%`. Reserved GPU-ms = `4×100 = 400` versus 160, ratio 2.5×. Break-even overhead = `160−40 = 120 ms`. At that point latency is unchanged; equal prices would not imply equal cost.

**A18.** Total `max(30,45,35)+12+3 = 60 ms`; rank 0 waits `45−30 = 15 ms` before collective starts. The independent overlap example totals `50+18−8 = 60 ms`. They are two separate synthetic timing models with different events and assumptions, not parts of one observed trace.

**A19.** One GPU: `180/3600×120 = ₹6`; three: `3×80/3600×120 = ₹8`; ratio `8/6 ≈ 1.333×`. Energies = `200×180 = 36,000 J` and `500×80 = 40,000 J`. Both calculations use stipulated boundaries. The three-GPU route costs more and consumes about 11.11% more energy, but is the only modeled route meeting 100 s. Required compatibility, model fit, numerical quality, operational feasibility and actual representative performance/price evidence remain essential.

**A20.** Do not accept the assumed unified allocation or perform the proposed configuration changes/stress test. Ordinary 14 GiB local allocation cannot fit on an 8 GiB GPU. The sharded route is pending documented support and per-device demand/budget evidence, with a confirmed unsupported condition requiring rejection. If the hypothetical record says only that a link is reported, actual direct access, capacity and throughput remain UNKNOWN. A manufacturer document for an exact model would be SPEC; arithmetic from documented inputs and assumptions would be EST; the fictional exercise is SIM; an actual authorized minimal inventory observation would be OBS only for what was observed. Keep sensitive topology details private. Use paper-based analysis, request approved support information, and defer live tests to a later authorized environment.

### 13.3 Formula reference

| Quantity | Formula / interpretation | Assumptions and units |
|---|---|---|
| Decimal rate conversion | GB/s = Gb/s ÷ 8 | Same scope and direction; before additional protocol costs if raw |
| Symmetric directional rate | B_oneway = B_bidir ÷ 2 | Equal opposite-direction capacities; aggregate scope known |
| Ideal one-way transfer | T = D/B | Consistent bytes and bytes/s; result seconds |
| Sequential phase time | Sum of phase durations | No overlap and non-duplicated overhead |
| Independent simultaneous transfers | T = max(T_A,T_B) | Same start; no contention or other dependencies |
| Two-phase overlap | T = T_compute + T_comm − overlap | Overlap measured or stipulated; phase durations unchanged |
| Full mesh links | n(n−1)/2 | One undirected link per unordered pair |
| Sum all-reduce | Output entry = sum of corresponding input entries | Same logical shape and operation contract |
| Equal-rank mean | Sum ÷ number of ranks | Equal weighting; do not divide again if already averaged |
| Sample-weighted mean | Sum(count × local mean) ÷ total count | Local means use equally weighted samples |
| All-gather output | p × local chunk size per rank | Equal-size rank-ordered chunks |
| Planning headroom | Usable budget − simultaneous demand including reserve | Compute separately for each device; not guaranteed allocatable memory |
| Fixed-workload speedup | T1/Tp | Matched task, accepted quality, timing boundary |
| Scaling efficiency | (T1/Tp)/p × 100% | Same fixed-workload comparison |
| Latency reduction | (T1−Tp)/T1 × 100% | Negative result means slowdown |
| Ideal computation plus overhead | Tp = T1/p + H | All work divisible, H additional sequential overhead |
| Break-even H | T1(1−1/p) | Equal elapsed time in the simple model |
| Allocated GPU-time | p × elapsed time | All devices reserved throughout; not active GPU compute time |
| Device-only cost | sum of allocated GPU-hours × applicable hourly rate per device | Stated billing assumptions |
| Energy | E = average power × seconds | Watts × seconds = joules; matched power boundary |

### 13.4 Misconception correction

| Misconception | Correct mental model |
|---|---|
| Two GPUs automatically double available VRAM for one allocation | Each device retains its own local allocation boundary |
| NVLink means memory pooling | It is a supported communication technology; memory mapping and partitioning are separate software/architecture issues |
| Any two NVIDIA GPUs can communicate over NVLink | Device variants, physical configuration and runtime support must be checked |
| NVSwitch and NVLink are the same thing | One is switch technology; the other is an interconnect technology |
| Infinity Fabric is another name for CUDA or NVLink | It is an AMD interconnect family, distinct from compute APIs and other vendor fabrics |
| Local HBM bandwidth is GPU-to-GPU bandwidth | Local memory, peer paths and networks have different limits |
| Bidirectional bandwidth is the one-way copy rate | It counts both directions; scope and symmetry must be established |
| All-reduce always calculates an average | Sum, average and other operations have different semantics |
| All-gather adds corresponding values | It assembles chunks in the defined rank order |
| All-reduce time equals one-copy transfer time | Collective schedule, volume, topology and dependencies determine time |
| Data parallelism splits one ordinary replica's weight memory | Simple data parallelism replicates weights; advanced state-sharding is a separate technique |
| All tensor partitions need the same collective | Output layout and the reduction dimension determine combination semantics |
| A pipeline halves every request's latency | It may increase aggregate throughput while stage dependencies remain |
| Two GPUs must be twice as fast | Communication, serial work and imbalance can limit or reverse scaling |
| Faster means cheaper and lower energy | Reserved device-time, rates, power and workload quality also matter |
| A reported connection proves P2P works | Inventory reports a capability or route; actual access and operation need separate evidence |
| A missing rank can be ignored | Correct collectives depend on the participants and operation contract |

---

## 14. Lesson summary, mastery verification and curriculum progression

### 14.1 Core mental model

A multi-GPU system is a coordinated collection of computing and memory resources. Each device has local storage and executes assigned operations; interconnects and network paths move information. The logical work arrangement determines which messages are needed, while physical topology determines which paths and resources can carry them. Collective semantics determine the mathematical result on each rank. Data parallelism divides inputs, while model partitioning distributes selected computation or state; neither is a magic memory pool. Adding devices is worthwhile only when necessary constraints are satisfied and matched workload evidence demonstrates an appropriate capacity, latency, throughput or economic benefit.

### 14.2 Closed-book mastery exercise

Complete on fresh paper without copying the worked examples. This assessment is a lesson-level practice aid and does not replace the module's formative assessment, project rubric or final mastery requirements. All workload inputs are synthetic.

| Task | Points |
|---|---:|
| A — Draw topology and explain distinct memory/link boundaries | 4 |
| B — Compute the roadmap's reduction and distinguish all-gather | 4 |
| C — Calculate communication and scaling limits | 4 |
| D — Evaluate memory partitioning feasibility | 5 |
| E — Make a safe, evidence-based architecture decision | 3 |
| Total | 20 |

**A:** Draw two GPUs in one host with local memory and a supported peer-link candidate, then two GPUs on separate hosts with NICs and a fabric. Explain PCIe versus NVLink/NVSwitch versus AMD Infinity Fabric and why a reported link does not guarantee actual direct access or throughput.

**B:** Calculate the sum and equal-weight average of `[1,3]` and `[5,7]`. Show the result on both ranks after sum all-reduce, and the rank-ordered all-gather output on both. Explain why collective operation choice is required for correctness.

**C:** Send 600 MB over a stipulated 30 GB/s one-way payload path, ignoring fixed overhead. A separate fixed workload takes 80 ms on one GPU; two GPUs need 40 ms of compute and 40 ms communication with no overlap. Compute speedup and efficiency. Explain the meaning of an ideal 2× compared with the actual synthetic outcome.

**D:** Two 8 GiB devices have usable budgets of 8 GiB each in this SIM. A 12 GiB weight payload is hypothetically split into 5.5 GiB and 6.5 GiB. Each needs 1 GiB other live data, 0.25 GiB communication buffers and 0.5 GiB reserve. Compute both demands and headrooms; reject or conditionally accept the plan. Explain why a single 12 GiB local allocation is not possible and name the additional evidence necessary for a sharded model. Propose a revised balance if permitted by the model's real partition constraints.

**E:** A proposal states that two GPUs always save money and that the published aggregate link figure establishes application throughput. Explain why both claims are unsafe, choose appropriate evidence and describe a safe next step without running a real workload.

### 14.3 Answer and scoring guide (read after the attempt)

A: Award one point for the correct single-host drawing, one for the two-host drawing including network boundaries, one for distinguishing link and switch technologies with vendor-specific support, and one for explaining that topology reporting is not proof of functional access or payload throughput.

B: Sum `[6,10]` (one point); average `[3,5]` (one point); both receive `[6,10]` after sum all-reduce (one point); both receive `[1,3,5,7]` after all-gather with the correct explanation of combination semantics (one point).

C: `600/30 = 20 ms` (one point). Two-device elapsed time `40+40 = 80 ms` and speedup `80/80 = 1×` (one point); scaling efficiency 50% (one point); ideal computation without overhead would be 40 ms or 2×, but additional overhead consumes the entire improvement (one point). Neither timing is a measured collective.

D: A = `5.5+1+0.25+0.5 = 7.25 GiB` with 0.75 GiB headroom (one point); B = `6.5+1+0.25+0.5 = 8.25 GiB` with −0.25 GiB headroom (one point); reject this allocation plan and explain independent memory (one point); require model/backend partition support, simultaneous peak budgets, communication and correctness evidence (one point); a balanced 6 GiB and 6 GiB partition would require 7.75 GiB on each and leave 0.25 GiB on each if all stated extra allocations remain unchanged and the partition is supported (one point). The revised plan is a conditional fit, not a guarantee.

E: One point for distinguishing latency and cost using allocated device-time, one for distinguishing bandwidth scope and measured application performance, and one for a safe evidence-based next step with UNKNOWN labels and no unauthorized configuration changes or GPU tests.

**Suggested lesson-level gate:** At least 16/20, with correct reduction semantics, memory decision and no unresolved critical misconception about memory pooling, bandwidth direction, collective correctness, measurement boundaries or safety. This is a local practice threshold, not a new mandatory module gate. Revisit any gap, use fresh synthetic values and record a new independent attempt. A numerical score alone does not demonstrate mastery if a core conceptual error persists.

### 14.4 Remediation and journal checklist

- Memory mistake: revisit lessons 02 and 05 and section 2; make separate per-device ledgers, including reserve exactly once.
- Topology or units mistake: revisit lessons 06 and 07 and sections 3–5; label endpoints, directions, units and scope before any calculation.
- Collective mistake: revisit section 6; write the input and expected output for every rank, then choose the operator.
- Partition mistake: revisit lesson 08 and sections 7–8; compute the same small matrix product using both partition dimensions.
- Scaling mistake: revisit lesson 01 and section 9; identify non-overlapped phases, timing boundaries and the critical path.
- Cost or evidence mistake: revisit sections 10–12; distinguish hard constraints from preferences and label estimates explicitly.

Record your independent result, first attempt, correction, evidence class, status and next revisit under lesson 14 in `learning-notes.md`. Use the existing module journal terminology and mastery rules. Leave missing evidence UNKNOWN and do not mark actual GPU operations as observed merely because you completed a paper simulation.

### 14.5 Next lesson

`15-training-versus-inference-resource-profiles-intuition.md`

The next lesson expands model weights, forward computation, gradients, optimizer state, activations, workspace and inference caches into resource profiles. This lesson establishes the memory, communication and placement boundaries that will support that reasoning. Actual distributed training implementation, collective algorithms, communication tuning, multi-node orchestration and advanced scaling models remain deferred to later stages. Do not advance until you can explain the present lesson's core mechanisms and complete its practice.
