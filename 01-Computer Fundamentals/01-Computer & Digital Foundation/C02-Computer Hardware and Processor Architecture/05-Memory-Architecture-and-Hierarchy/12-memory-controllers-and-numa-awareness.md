# 12 — Memory Controllers and NUMA Awareness

**Module:** `05-Memory-Architecture-and-Hierarchy/`  
**Category:** `C02-Computer Hardware and Processor Architecture/`  
**Version:** 1.0 — instructional baseline  
**Depth:** Core memory-controller responsibilities, local/remote topology and weighted latency; introductory scheduling, interleaving and evidence-aware topology interpretation.

Use the [module README](README.md), [learning-notes workbook](learning-notes.md), [lesson 04 — SRAM and DRAM](04-sram-dram-and-memory-refresh.md), [lesson 05 — capacity and bandwidth](05-ram-capacity-memory-channels-and-bandwidth.md) and [lesson 10 — latency and bandwidth](10-memory-latency-versus-bandwidth.md). Lesson 11's virtual/physical distinction also applies. No programming, specialized server, privileged access, or real memory-placement experiment is required.

## 1. Introduction — why does memory location matter?

Imagine two groups of engineers working in adjoining rooms, each with its own bookshelf. Both groups may retrieve books from either shelf. A book on the nearby shelf can be easier to retrieve; a book in the other room requires an additional journey through a shared passage. Adding shelves can increase total storage and allow more people to retrieve books concurrently. However, crowding the passage or making everyone use the same shelf can limit that benefit. The analogy is about topology and access costs, not literal movement of processors or instructions.

A processor uses a memory controller to communicate with main memory. A controller turns requests into operations that memory devices understand. In a system containing several groups of processors and memory resources, the cost of reaching memory may vary according to which processor requests which memory region. **Non-uniform memory access (NUMA)** describes that relationship. NUMA is not a new type of DRAM, a cache replacement policy, a network service, or an operating system. It is an architectural property of memory access.

This matters when sizing servers, interpreting performance counters, and reasoning about database buffers, data-processing workers, and model-serving processes. Before trying to optimize a system, an engineer must establish what topology is visible, whether memory locality is relevant to the workload, and what the measured bottleneck is. In this lesson we learn to reason about such systems without changing their configuration.

## 2. Learning objectives and depth boundaries

After studying this lesson, independently:

- Explain the roles of a controller, channel, DIMM, rank, bank and interconnect and how they cooperate on a DRAM request.
- Distinguish hardware request scheduling from OS task scheduling and memory allocation.
- Draw a one-node illustrative system and a two-node NUMA system; trace local and remote main-memory requests and their return paths.
- Explain uniform versus non-uniform access without equating a node to a socket, DIMM, core or machine.
- Calculate a weighted average from a declared access population, local/remote latencies and fractions; check the result against its endpoints.
- Explain why independent balanced node traffic can scale ideal bandwidth and why a shared bottleneck can prevent the ideal sum.
- Interpret OS-visible topology evidence, including one-node, zero-node, unavailable and virtualized reports, without inventing physical topology or measured performance.
- Solve two fresh weighted-average problems, draw both access paths, and identify at least two reasons actual access time may differ from the synthetic model.

| Depth | Treatment |
|---|---|
| Core | Controller responsibilities, NUMA paths, node versus socket, weighted-average latency, conditional bandwidth aggregation and evidence interpretation |
| Introductory | Address routing, request queues, DRAM scheduling, interleaving, memory allocation locality, cache coherence and contention |
| Deferred | Address-decoder implementation, JEDEC timing schedules, memory-controller RTL, interconnect coherence protocols, page placement algorithms, affinity configuration, NUMA tuning and benchmarking, heterogeneous accelerator topology and distributed memory programming |

## 3. Prerequisite diagnostic

Cover the answers and attempt each question first. If a response is incorrect, return to the indicated lesson, then solve a new variation before progressing.

| Prompt | Expected response | Revisit |
|---|---|---|
| Does a memory address identify a value or a location? | A location in a specified address space. | 01 |
| Must every cache miss reach DRAM? | No; another cache may satisfy it. | 02, 07 |
| Why does ordinary DRAM need refresh? | Capacitor charge leaks; stored state must be periodically restored. | 04 |
| Is a memory channel the same as a DIMM? | No; a channel is a controller interface, a DIMM is a physical module. | 05 |
| What is the peak payload rate of one 64-bit path at 3200 MT/s? | 25.6 GB/s under the ideal-transfer assumption. | 05 |
| Convert 25% and 75% into fractions of one. | 0.25 and 0.75. Their sum is 1. | 10 |
| What is the difference between ns and GB/s? | Time versus data per unit time. | 10 |
| Does a continuous virtual array imply physically adjacent RAM? | No. Translation may place its pages in distinct physical regions. | 11 |

Before continuing, explain the ordinary cacheable read path and why a read that hits L1 does not require a new DRAM request in the simplified hierarchy. Draw the distinction between the request that reaches the controller and the original instruction. We will deliberately restrict our numerical examples to requests already requiring main-memory service.

## 4. The memory controller

### 4.1 What it is and why it exists

A memory controller is hardware that manages communication with attached memory devices. In a typical contemporary CPU platform, the integrated memory controller (IMC) is part of the processor package or an associated die. Other architectures can place controller logic elsewhere. The exact number of controllers, their connections and memory types depend on the platform. It would be incorrect to draw a controller between every pair of caches or assume that a controller is always a separate motherboard chip.

Execution units deal with operations on registers and instructions. Caches retain selected memory blocks. DRAM exposes device-level commands and timing requirements. The controller bridges requests for memory data and the command/data interface to memory devices, coordinating competing requests and required device maintenance. It does not, in general, translate a process's virtual addresses into physical addresses: that is the memory-management unit (MMU) and OS-managed translation machinery's role, introduced in lesson 01. The controller may decode or receive already routed system physical addresses into device-level selections.

```text
   CPU cores / execution units
               |
      Cache hierarchy / fabric
               |  main-memory request, if needed
               v
   +----------------------------------+
   | Memory controller                |
   |  Address routing / decode        |
   |  Pending requests / scheduling   |
   |  Timing and maintenance control  |
   |  Read / write data interface     |
   +----------------------------------+
          |                    |
    channel A            channel B
          |                    |
    DRAM population A    DRAM population B
```

The diagram represents logical functions. A real system may route addresses in fabric logic before they reach a controller, and individual functions may be split across several units. Read responses travel back toward the requester. Write data flows toward the memory devices, subject to the cache write policies and ordering rules already introduced. A controller is not a persistent storage device and is not another data-capacity tier to add to RAM.

### 4.2 Responsibilities and boundaries

| Function | What the controller or related hardware does | What it does not establish |
|---|---|---|
| Address selection | Select target memory resources, using the implemented address map and device organization | Virtual address mapping or authorization to access arbitrary memory |
| Request buffering | Track pending reads and writes and relevant data | A promise that every store immediately reaches DRAM |
| Scheduling | Select permissible operations subject to timing and resource constraints | A guarantee that every request is served first-come, first-served |
| Channel coordination | Send commands and exchange data over configured interfaces | That every DIMM adds a new independent channel |
| Maintenance | Arrange required refresh and other device maintenance | Permanent retention without sustaining power |
| Data return | Associate completed data with the appropriate requester | A guarantee that all reads have identical latency |
| Reliability support | Where implemented, help generate/check error information or report errors | Proof that ECC is present or enabled on an unknown host |

Scheduling is a hardware problem because the controller may face several simultaneous demands: a CPU read waiting for data, a dirty cache-line write-back, another core's request, and refresh work. It must respect legal memory commands and timing. Depending on the architecture, it may prioritize ready operations, manage queues, coordinate channels, or provide fairness between request sources. Such policies can change waiting time and resource utilization. There is no universal scheduling algorithm for every controller.

OS task scheduling is different: the operating system decides which runnable software task executes on which available processor and when. OS memory allocation determines which physical pages can back software allocations, subject to the configured policy. These software decisions influence the hardware request pattern; they do not directly choose each DRAM command. Conversely, hardware scheduling does not decide which user process gets a virtual address mapping.

### 4.3 Device organization and channel interleaving

Recall lesson 05: a channel carries commands and data between controller resources and memory devices. A DIMM contains DRAM devices organized into ranks; banks subdivide device storage. These are different levels of organization, and exact mappings vary. DDR5 subchannels further divide a typical aggregate DIMM data path. Count active payload width once, not once per physical module, rank and subchannel multiplied together.

**Interleaving** distributes address ranges or units among memory resources according to an address mapping. The controller or platform routing logic can distribute adjacent blocks among channels or banks, enabling independent work where the resources permit it. The following illustrative mapping is not a real vendor address decoder. It uses 4 B blocks, two equal channels and alternating block assignment. It is separate from cache model M; no cache placement, set mapping or LRU behavior is implied.

```text
Block number:      0         1         2         3
Byte range:       0–3       4–7       8–11     12–15
Channel:           A         B         A         B

Channel A: blocks 0, 2, ...
Channel B: blocks 1, 3, ...
```

Here, for byte address `a`, `b = floor(a/4)` and `channel = b mod 2`, where 0 denotes A, 1 denotes B. Address 10 belongs to block 2 and goes to A; address 13 belongs to block 3 and goes to B. Real hardware may use other granularities, address-bit combinations and routing functions. Do not apply this toy formula to your computer. Channel interleaving within one node is also not the same as OS policy distributing pages across NUMA nodes. One describes routing within a hardware address map; the other concerns where physical memory allocations are made.

## 5. Main-memory request mechanism

### 5.1 From a miss to a memory response

Consider a simplified read of a resident main-memory region, not a file read or page fault. Assume the relevant cache hierarchy cannot satisfy the request and DRAM is the required source. A conceptual sequence is:

1. The core generates the load address. Translation and protection checks are performed as required by the architecture; cache lookup may overlap translation in actual implementations.
2. A request for the needed memory block reaches the fabric or memory subsystem after the relevant cache checks.
3. Routing selects the appropriate target controller. The request enters its pending work.
4. The controller identifies device resources and schedules legal operations. It accounts for open rows, refresh, busy resources and other pending work.
5. Data is read from DRAM over the selected channel and returned through the memory subsystem. A cache may install the fetched block and provide the requested bytes to the core.

For a write-back eviction (lesson 09), a modified block may instead produce an outgoing memory write, although real hierarchies may absorb it in a lower cache rather than send it directly to DRAM. The controller may buffer writes, so completion semantics at any particular boundary must be stated. This path is not a claim of disk durability (lesson 03), nor does it specify the actual order of speculative execution or coherence messages.

### 5.2 Row state and scheduling intuition

Recall the DRAM operations from lesson 04. In a simplified open-row bank:

- If the required row is already active, an eligible column read/write may use the existing row-buffer state.
- If no row is active, the required row must be activated and sensed/restored before data transfer is permitted.
- If a different row is active, the previous row must be closed as required, followed by activation of the new row.

Refresh may make some resources temporarily unavailable. Operations on distinct banks or channels can sometimes overlap, but constraints elsewhere may limit such overlap. A row hit is not a CPU cache hit; both concepts involve reuse, but they refer to different structures and different accounting boundaries. Actual DRAM operations and timing are generation- and controller-dependent.

**Worked scheduling intuition (synthetic):** suppose a single bank initially has row 2 open and three independent reads are pending in order: row 3, row 2, row 3. Assume no intervening refresh, no closing policy other than row changes, and one request processed at a time. Count only whether each request needs a row change; do not assign nanoseconds. In arrival order, the bank changes 2 → 3 → 2 → 3: three changes. If the independent request to row 2 is served first, then both row 3 requests, the bank changes only 2 → 3: one change. This can reduce activation/precharge work in the toy example. But delaying older requests may hurt their waiting time. A real scheduler balances readiness, latency, fairness, dependencies, resource constraints and correctness; we are not specifying a production controller algorithm.

| Order of row requests | Starting open row | Open rows after each request | Row changes |
|---|---:|---|---:|
| 3, 2, 3 | 2 | 3, 2, 3 | 3 |
| 2, 3, 3 | 2 | 2, 3, 3 | 1 |

Independently check each transition by drawing one card for the currently open row. The example does not show that all request reordering is legal, that fewer row changes always reduce runtime, or that queue delays can be calculated without timing information.

## 6. UMA and NUMA — architectural topology

### 6.1 Uniform memory access

Uniform memory access (UMA) describes an architectural model where processors have comparable access costs to shared main memory, without distinct processor-dependent memory locality domains in that model. This is not a claim that every individual read takes exactly the same time. Cache states, DRAM row states, scheduling and contention still affect access latency. A simple one-node teaching diagram is:

```text
      +-----------+    +-----------+
      |  Core 0   |    |  Core 1   |
      +-----+-----+    +-----+-----+
            |                |
            +-------+--------+
                    |
          Shared memory subsystem
                    |
             Controller(s)
              /          \
        Channel A      Channel B
            |              |
        RAM population A  RAM population B
        (both part of shared main memory)
```

This is an illustrative one-node arrangement, not a test for UMA. Multiple channels and controllers may exist within one visible node; one visible node does not prove uniform physical access costs. NUMA is concerned with access relationships across resources, not simply their count.

### 6.2 Non-uniform memory access

NUMA describes systems where memory access characteristics vary with the relationship between the requester and the target memory location. A commonly encountered example is a cache-coherent NUMA (ccNUMA) system: multiple groups of cores share an addressable memory system and can access memory attached to other groups, while hardware coordinates coherence. Such an organization allows more memory interfaces and capacity to scale with compute resources, but accessing a distant memory resource may involve a longer or more contended path.

The following preserves the roadmap's representative two-node architecture, with the fabric attachment made explicit. Each node contains cores, a fabric endpoint, a controller and RAM reachable through a channel. The bidirectional inter-node fabric connects endpoints, not the DIMMs directly.

```text
  Node 0                                   Node 1
+--------------------------+             +--------------------------+
| Cores / caches 0         |             | Cores / caches 1         |
|         |                |             |         |                |
| Fabric endpoint 0        |<===========>| Fabric endpoint 1        |
|         |                | inter-node  |         |                |
| Controller 0             |    fabric   | Controller 1             |
|         | channel 0      |             |         | channel 1      |
| RAM 0                    |             | RAM 1                    |
+--------------------------+             +--------------------------+
```

The illustrated organization contains one controller and one labeled channel per node solely for clarity. It is a functional path diagram; real memory fabrics may be more complex and may provide multiple routes, channels and controllers.

| Requester | Target memory | Classification in this model | Simplified request path |
|---|---|---|---|
| Node 0 core | RAM 0 | Local | Endpoint 0 → controller 0 → channel 0 → RAM 0 |
| Node 0 core | RAM 1 | Remote | Endpoint 0 → inter-node fabric → endpoint 1 → controller 1 → channel 1 → RAM 1 |
| Node 1 core | RAM 1 | Local | Endpoint 1 → controller 1 → channel 1 → RAM 1 |
| Node 1 core | RAM 0 | Remote | Endpoint 1 → inter-node fabric → endpoint 0 → controller 0 → channel 0 → RAM 0 |

Responses return to the requesting subsystem over the appropriate routes. For the simplified DRAM examples, assume no cache supplies the request. A remote cache may actually supply current data in a coherent system; remote memory placement does not force every load to traverse the interconnect. A cache hit can avoid a DRAM access entirely. Likewise, the coherence mechanism can cause fabric traffic independently of the data's RAM placement. Do not count all inter-node messages as remote DRAM reads.

### 6.3 Local and remote are relative descriptions

RAM 0 is local to the node 0 cores in this model and remote to node 1. It is not intrinsically local or remote. A thread migrating between cores may change the locality of accesses to an existing allocation even when the data remains at the same physical location. A remote access here is still an access to main memory in the same shared-memory system; it is not a request to a server across a LAN, an SSD lookup or a file-system read. Later distributed-system lessons study remote processes and network requests separately.

In more complex NUMA systems, more than one distance or memory performance class may be available. Some domains can have memory but no CPUs, or CPUs without directly attached RAM. A node is a locality domain or a software representation of one, not necessarily a socket. A socket can expose more than one node, and an OS or hypervisor can abstract or emulate topology. Consequently, node count alone cannot reveal physical layout, actual latency, controller count or bandwidth. Node identifiers are labels, not distances or timing measurements.

## 7. Mathematical foundations — weighted-average access latency

### 7.1 Declare the request population and assumptions

In the following examples, latency is measured conceptually from the issue of a request requiring main-memory service to the return of its data at the same requester boundary. Each latency is a stipulated complete request duration in nanoseconds. The remote latency already includes whatever additional path costs are assumed in the model; do not add local latency to the remote latency. We are not using measured data or a JEDEC timing specification.

Assume a fixed number of independent serial requests, served one at a time without overlap, each classified as local or remote. Assume a constant time per class, no variation within each class, and no other uncounted overhead. This permits simple arithmetic for mean and summed elapsed time. Weighted averages of compatible individual durations remain valid even if requests overlap, but multiplying their mean by the count would then give the sum of durations, not elapsed wall-clock time. Our numerical examples use the serial model explicitly.

| Symbol | Meaning | Unit or allowed value |
|---|---|---|
| `N` | Number of modeled requests | Nonnegative integer |
| `N_l` | Local requests | Count |
| `N_r` | Remote requests | Count |
| `f` | Remote fraction, `N_r/N` | Dimensionless, 0 through 1 when N > 0 |
| `L_local` | Stipulated complete local request latency | ns |
| `L_remote` | Stipulated complete remote request latency | ns |
| `L_avg` | Arithmetic mean request latency | ns |
| `T_sum` | Sum of all request durations | ns |

### 7.2 Derive the equation from counts

Each request belongs to exactly one class. Therefore `N = N_l + N_r`. Add all local durations and all remote durations:

$$T_{sum}=N_l L_{local}+N_r L_{remote}$$

When `N > 0`, divide by the total count:

$$L_{avg}=\frac{N_l L_{local}+N_r L_{remote}}{N}$$

Since `f = N_r/N` and `N_l/N = 1-f`:

$$L_{avg}=(1-f)L_{local}+fL_{remote}$$

The units are nanoseconds: multiplying a dimensionless fraction by ns gives ns. Expanding the expression provides a useful independent check:

$$L_{avg}=L_{local}+f(L_{remote}-L_{local})$$

The result lies between the two endpoint latencies because the two nonnegative weights sum to one. If `f=0`, the average is local latency; if `f=1`, it is remote latency. When both endpoints are equal, the mean is the same for all fractions. When `N=0`, the fractions and average are undefined, not zero. Do not silently replace missing or unknown counts with zero.

If the supplied remote fraction is a percentage, divide it by 100 before using the formula. For example, 20% = 0.20, not 20. The relevant percentage is a fraction of requests at the declared boundary, not fraction of bytes, installed RAM, allocated pages, all instructions, or time spent waiting. A workload accessing a few remote pages repeatedly can have many remote requests.

### 7.3 Original roadmap example A

Suppose 80% of main-memory requests are local at 70 ns and 20% are remote at 120 ns. The remote fraction is `f=0.20`.

1. Local fraction: `1 − 0.20 = 0.80`.
2. Weighted local contribution: `0.80 × 70 ns = 56 ns`.
3. Weighted remote contribution: `0.20 × 120 ns = 24 ns`.
4. Average: `56 + 24 = 80 ns`.
5. Check by the alternative form: `70 + 0.20 × (120 − 70) = 70 + 10 = 80 ns`.

For exactly 100 requests, 80 are local and 20 remote. Their duration sum is `80 × 70 + 20 × 120 = 5,600 + 2,400 = 8,000 ns = 8 µs`. Dividing by 100 gives 80 ns. Under the stipulated serial, no-overhead model only, 8 µs is also the elapsed service time for those requests.

If the remote fraction increases to 50%, with the same endpoint times:

$$L_{avg}=0.50\times70+0.50\times120=35+60=95\ \text{ns}$$

The increase is `95 − 80 = 15 ns`. Relative to the initial 80 ns mean this is `15/80 × 100 = 18.75%`. It is not a prediction of an 18.75% application slowdown. The number describes only the modeled request population under unchanged endpoint costs.

| Remote fraction | Local contribution (ns) | Remote contribution (ns) | Mean (ns) |
|---:|---:|---:|---:|
| 0% | 70 | 0 | 70 |
| 20% | 56 | 24 | 80 |
| 50% | 35 | 60 | 95 |
| 100% | 0 | 120 | 120 |

### 7.4 Original roadmap practice example

Given local latency 80 ns, remote latency 160 ns and 25% remote requests:

$$L_{avg}=0.75\times80+0.25\times160=60+40=100\ \text{ns}$$

Verify with four requests: three local and one remote. `3 × 80 + 1 × 160 = 400 ns`; divide by four to obtain 100 ns. The result is 20 ns above the all-local endpoint. It is within the interval 80–160 ns. This is a synthetic calculation, not an observation that every remote access is twice as slow as local memory.

### 7.5 A separate worked example with counts and direction

Take the two-node diagram from section 6. Let the four requester/target paths have the following made-up latencies and request counts. The counts are for the complete chosen observation population; no other requests are included. This example deliberately permits different directional costs.

| Requester | Target | Requests | Latency (ns) | Duration sum (ns) |
|---|---|---:|---:|---:|
| Node 0 | RAM 0 | 30 | 60 | 1800 |
| Node 0 | RAM 1 | 10 | 110 | 1100 |
| Node 1 | RAM 0 | 20 | 130 | 2600 |
| Node 1 | RAM 1 | 40 | 70 | 2800 |
| Total | | 100 | | 8300 |

Overall mean: `8300/100 = 83 ns`. Remote count = `10 + 20 = 30`; remote fraction = 30%. But two different remote latency values exist, so it is wrong to pick one arbitrarily as `L_remote`. The class means are `L_local = (1800+2800)/70 = 4600/70 ns` and `L_remote = (1100+2600)/30 = 3700/30 ns`. Using these exact fractions gives `0.7 × (4600/70) + 0.3 × (3700/30) = 46 + 37 = 83 ns`. Round only after final computation.

Generalize by summing each class's count times duration, then dividing by total count. The labels are arbitrary; a system may have more than two types of access. A mean does not describe tail latency or each individual request. If latency values come from measurements, ensure the measurements share units, direction, population and endpoints. Do not average unrelated benchmark numbers simply because both report ns.

### 7.6 Relationship to AMAT — do not double-count

Lesson 10 treats a cache's miss penalty as the additional time after a lookup. If a serial model has an L1 lookup cost of 2 ns, a 10% miss rate, and *all* misses go directly to memory whose additional service time averages 80 ns at the cache-miss boundary, then `AMAT = 2 + 0.10 × 80 = 10 ns`. The NUMA fraction in the 80 ns calculation applies to those memory requests, not all L1 lookups. In a count ledger of 100 original requests, 10 miss L1, of which eight can be local and two remote at 70/120 ns respectively. Total lookup time is `100 × 2 = 200 ns`; additional memory time is `8 × 70 + 2 × 120 = 800 ns`; total `1000 ns / 100 = 10 ns`.

This example joins two compatible teaching models by explicitly redefining the memory time as additional after L1. If a reported 80 ns already includes the 2 ns lookup, the preceding equation would double-count it. If lower caches can hit, first account for that conditional path as in lesson 07. If timing overlaps, a serial AMAT is not a runtime model. We are not extending canonical model M into a timing-aware or NUMA cache simulator.

## 8. Aggregate bandwidth, capacity and resource contention

### 8.1 Why multiple memory nodes can help

Memory controllers and channels provide paths for data movement. Adding independently serviceable memory resources may increase the total available capacity and the rate at which different requesters can access memory. This is one reason NUMA is useful in larger shared-memory computers. But a node count is not a bandwidth multiplier. To sum rates, the resources must actually support concurrent independent traffic without a smaller common limit. Consider bandwidth at the same payload direction and accounting boundary (lesson 05).

**Original roadmap example B:** two independently accessible nodes each have a stipulated ideal payload bandwidth of 32 GB/s. With balanced independent traffic and no other bottleneck, the ideal aggregate rate is `32 + 32 = 64 GB/s`. For a workload requiring 32 GB/s from each node, neither resource exceeds its own stipulated limit. This is not a benchmark. It is an upper bound for the specified independent-path model, not a prediction that a single stream reaches 64 GB/s, not a simultaneous full-duplex read/write sum, and not a statement about any actual product.

```text
Independent balanced demands (illustrative):

  Requesters 0  --> controller 0 --> RAM 0   up to 32 GB/s
  Requesters 1  --> controller 1 --> RAM 1   up to 32 GB/s
  --------------------------------------------------------
  Ideal aggregate payload movement:          up to 64 GB/s

Unbalanced demands (illustrative):

  Requesters 0  --> controller 0 --> RAM 0   up to 32 GB/s
  Requesters 1  -----^
                   controller 1 --> RAM 1   no work in this case
  --------------------------------------------------------
  Both streams target RAM 0:                 up to 32 GB/s
```

In the unbalanced case, two requesters compete for a single node's memory resources. The other node's unused bandwidth is not automatically available for the requested addresses. If requesters on different nodes use the same controller, one may also require fabric traffic. More hardware capacity does not help a workload unless the workload can use it.

### 8.2 Supplementary bottleneck examples

If all bytes of a remote stream must cross a fabric path with a synthetic available payload rate of 20 GB/s and must then pass a memory controller with an independent 32 GB/s bound, the stream cannot exceed `min(20,32) = 20 GB/s` in the chosen direction and boundary. This is an upper bound, not a complete performance model: protocol overhead, other traffic, buffering and directionality may reduce it. With 24 GB/s requested by local users and 16 GB/s requested by remote users at the same 32 GB/s target controller, the combined demand is 40 GB/s, exceeding the target bound by 8 GB/s. No fair-share allocation or waiting time can be calculated from those rates alone.

If two nodes have 64 GiB and 96 GiB of installed data capacity in a hypothetical system, the installed total is 160 GiB (171,798,691,840 B). A worker needing 80 GiB cannot keep that entire allocation in the first node's 64 GiB alone, even if all its installed capacity were usable and free. Whether the allocation succeeds across nodes depends on actual usable/free capacity, policy, addressability and other constraints. The node capacity sum does not reveal the fraction of accesses that will be remote.

### 8.3 A fixed-share bandwidth model (optional reasoning)

For a workload with a fixed byte fraction `g` directed to node 1, aggregate payload rate `B` implies node demands `B(1−g)` and `Bg`. If the two independent nodes have ideal payload bounds `B0` and `B1`, then the necessary constraints are:

$$B(1-g)\leq B_0,\qquad Bg\leq B_1$$

For `0 < g < 1`, the ideal aggregate upper bound is the smaller of `B0/(1−g)` and `B1/g`. At `g=0`, only node 0 constrains the rate; at `g=1`, only node 1 constrains it. Do not divide by zero at those endpoints. This is a bound under stated fixed demand shares, not a guaranteed achieved rate. `g` is a payload byte fraction, distinct from the request fraction `f` in section 7 unless every request transfers equal counted payload.

With equal 32 GB/s bounds, if `g=0.25`, the bound is `min(32/0.75, 32/0.25) = min(42⅔,128) = 42⅔ GB/s`. At the bound, node 0 handles 32 GB/s and node 1 handles 10⅔ GB/s. With `g=0.5`, both can ideally handle 32 GB/s, for 64 GB/s total. This illustrates why placement and distribution of actual traffic matter. Do not use this optional equation to infer application throughput, fabric utilization or controller scheduling from a fraction of allocated pages.

## 9. How software and hardware locality interact

### 9.1 Allocation and execution are separate

A process sees virtual addresses. Physical pages backing those addresses can belong to different memory domains. Operating systems choose memory resources for allocations according to their policy, current placement, available resources and platform constraints. On Linux, ordinary allocations often prefer memory near the CPU that performs the allocation, with policy-dependent fallback. Some mappings can obtain backing pages when first accessed; this is the intuition behind first-touch placement, not a universal rule for every allocation. Shared mappings, existing pages, policy, memory pressure and other conditions can change outcomes. Actual page allocation and placement configuration are deferred to the operating-system lessons.

```text
        Software task                      Software allocation
    Which CPU runs the task?          Which memory backs the pages?
              |                                   |
        Node of execution                   Target memory node
              +----------------+------------------+
                               |
               Local / remote relationship for a request
                  (only if it needs that memory)
```

Consider a worker initially running on node 0, with a buffer backed by RAM 0. Under the illustrative topology, its DRAM requests to that buffer are local. If the worker later runs on node 1 and the allocation stays in RAM 0, its DRAM requests to the same buffer are now remote. The virtual pointer need not change. If the allocation were relocated instead, the relationship could change again. Neither migration nor allocation is performed in this lesson; the example is only an architectural explanation. CPU cache effects are a separate consideration: repeatedly accessing the buffer need not generate a DRAM request for every read.

The number of memory nodes, total capacity and allocation statistics cannot by themselves tell us the fraction of remote requests. Access frequency matters. For example, a buffer uses 9 local pages and 1 remote page, but a loop may spend nearly all its time reading a particular remote-backed element. Conversely, cold remote pages can be allocated yet almost never accessed. Also, repeated accesses may hit caches. Counts of pages, allocation outcomes and DRAM requests refer to different populations. Record them separately.

### 9.2 Engineering trade-offs

| Design consideration | Potential benefit | Constraint or trade-off |
|---|---|---|
| More node-local resources | Scale installed capacity and memory interfaces | More fabric and topology complexity; workloads may not distribute |
| Locality-oriented execution and allocation | Reduce modeled remote service when access patterns suit it | May conflict with compute balancing, free capacity or shared-data needs |
| Shared read-only data | Avoid duplicating data across workers | Some workers may access remote memory; cache reuse affects actual traffic |
| Replication when appropriate | May make immutable data locally available | Consumes additional memory and initialization time; mutable state needs coordination |
| Interleaved allocation | Can distribute memory demand across resources | Can increase remote accesses from one requester; not automatically faster |
| Request scheduling | Can improve row reuse and channel utilization | May increase waiting time for some requests; fairness and legal timing matter |

These are architectural trade-offs, not instructions to change a running system. A locality strategy that improves one application can harm another. A smaller request count or higher cache hit rate may matter more than NUMA placement. Optimizing only locality without considering capacity, load balancing, shared-resource interference and correctness can reduce overall performance.

### 9.3 What to establish before diagnosing a NUMA problem

Use a disciplined hypothesis chain: identify workload and boundary → identify visible topology → determine whether actual main-memory traffic matters → separate capacity pressure, locality, queueing and bandwidth → define a controlled comparison → evaluate results. At this learning stage only the first architectural reasoning steps and synthetic calculations are required. Future modules will teach real measurements, permissions, isolation, configuration changes and rollback. Do not infer a problem solely because a server has more than one node, or dismiss a problem solely because a tool reports one node.

## 10. Read-only topology interpretation and evidence integrity

### 10.1 What an inventory can and cannot show

A system tool can report topology as understood by the OS. It cannot automatically expose every physical connection or prove a given application's local/remote latency. A VM may present virtual NUMA domains (vNUMA) and virtual CPUs that are not identical to host sockets and cores. WSL or containers can also expose environment-dependent views. Memory-only nodes or memoryless domains may be represented differently by different systems. The following inputs are independent synthetic reports, not results from the learner's machine.

| Case | Stipulated report and environment | Safe conclusion | Not established |
|---|---|---|---|
| U | Physical Linux environment, one OS-visible node | One visible NUMA node in this report | Physical uniformity, exact latency or controller count |
| V | Linux guest, two visible NUMA nodes, one visible socket | Guest exposes two nodes and one socket | Host socket/node count and real memory distance |
| Z | Tool prints zero NUMA nodes | The tool reported zero in this environment | That the host has no NUMA architecture |
| X | NUMA field absent or tool unavailable | Topology unknown by this route | Node count, uniformity or lack of NUMA support |

Never combine a synthetic report with an actual device inventory and describe the result as an observed machine. If a user has only a laptop or a platform that does not expose this detail, the supplied paper topology is sufficient. No specialized server purchase or cloud rental is needed.

### 10.2 Optional Linux observation route

Only if a normal, authorized Linux environment already provides `lscpu`, and you are comfortable using the terminal, the following read-only commands can report OS-visible topology. You may skip them entirely and use the paper route in section 12. The commands do not change affinity, memory policy or hardware settings. Run them once; no elevated permissions, downloads, installations or repeated benchmarking are required.

```bash
lscpu --version
lscpu
```

Read only the relevant fields, such as `Socket(s)`, `NUMA node(s)` and NUMA-node CPU mappings if present. Output labels and fields vary. Record tool/version, environment (physical, VM, WSL, container or unknown), date/time and the actual displayed node count or `unknown`. Do not copy full device inventory, serial numbers, identifying hostnames or unrelated system information. If a command is missing, errors or does not expose the field, stop and use the supplied synthetic cases. On Windows or macOS, use the synthetic route rather than inventing a NUMA topology from RAM or processor inventory. Do not translate a Windows memory-module count into a NUMA node count.

This inspection is not a latency benchmark. Even if node count is known, the local/remote fractions and latencies in section 7 remain synthetic, unless separately measured under a valid method in a later module. Distinguish reported topology from rated performance information; some platforms provide performance attributes with their own units and scope, which are not necessarily measurements of the current workload.

| Evidence field | Learner entry |
|---|---|
| Route and tool/version | ___ |
| Timestamp and environment | ___ |
| OS-visible node count and relevant scope | ___ |
| Evidence class (hardware observation of OS report or synthetic input) | ___ |
| Unknown physical details | ___ |
| Actual latency or bandwidth measurement | Not performed in this lesson |
| Evidence location | ___ |

## 11. Engineering applications and downstream relevance

A production engineer uses NUMA awareness as one component of resource reasoning, not as a generic performance fix.

| Discipline | Example of where locality may matter | Appropriate reasoning at this stage |
|---|---|---|
| Software / backend engineering | Multi-threaded service accessing large shared in-memory state | Distinguish thread location, buffer placement and cache reuse |
| Databases | Buffer pools and concurrent query workers | Determine whether traffic concentrates at one controller or is distributed |
| Data engineering | Parallel scans, aggregations and joins on high-memory hosts | Consider input placement, partition distribution, memory capacity and contention |
| DevOps / SRE | A service is slow after migrating to a larger server class | Verify OS-visible topology; compare workload and resource assumptions rather than blaming NUMA immediately |
| Cloud / distributed systems | Multi-vCPU virtual machines and high-memory instances | Distinguish guest topology from host topology and local main memory from network calls |
| Machine learning / MLOps | CPU preprocessing workers and host-side model or feature buffers | Identify capacity, locality and transfer bottlenecks before choosing optimization |
| AI infrastructure | CPU model serving or host staging feeding accelerators | Distinguish host RAM channels from accelerator memory and host/device transfer paths |

**Illustrative design case:** A CPU model-serving service maintains a 20 GiB immutable model payload in main memory on a two-node host. If two complete local copies were possible, the raw payload capacity would be 40 GiB rather than 20 GiB. This excludes temporary data, runtime state, allocations and OS overhead. Local copies might reduce some remote traffic when workers use the corresponding copy; they also consume capacity and take time to create. Caching, model access pattern, worker scheduling and concurrency affect real results. This is not advice to replicate a model or allocate memory during this lesson. For GPU-resident models, host NUMA is a separate concern from VRAM bandwidth and GPU execution; those topics are scheduled later.

A database example illustrates a different trade-off: two groups of workers reading disjoint partitions may be able to use independent node bandwidth more effectively than all workers reading one hot partition. But balancing the number of workers does not necessarily balance byte traffic, and the partition can be too large for one node's usable capacity. These are hypotheses to test later under a controlled workload, not claims about actual speedup. The weighted-average model predicts only the mean time of the stipulated requests, not end-to-end request latency, training time, tokens per second or cloud cost savings.

## 12. Guided practical activity — draw and execute a paper NUMA ledger

### 12.1 Goal and safety contract

Demonstrate controller and node roles, trace local/remote request paths, calculate mean latency and verify the result independently. Required tools: paper and pencil (or text editor) and a calculator. Limit the activity to the eight synthetic request rows and the small follow-up variant. No real process affinity, memory policy, BIOS, refresh, cache or hardware setting changes. No memory allocation stress, benchmarks, privileged commands or arbitrary-address access. If you cannot inspect topology, use the paper model only; the activity remains complete.

### 12.2 Declare the model and predict

Construct a new drawing of two nodes P and Q. Each has one requester, one fabric endpoint, one controller, one labeled channel and one attached memory region. Connect fabric endpoints bidirectionally. Assume both requesters see both memory regions in a shared memory system, all requests require DRAM service, and a local request takes 75 ns while a remote request takes 135 ns in either direction. Requests are independent and are executed serially without overlap, contention or additional overhead. All values are synthetic; no timing or data transfer is measured.

The input requests are listed below. First, predict local/remote classifications, local and remote counts, remote fraction, mean and summed time. Write the prediction with date and model assumptions in your learning notes. Do not read the answer key until completing the paper execution.

| Request | Requester | Memory target | Local/remote | Latency (ns) | Running sum (ns) |
|---:|---|---|---|---:|---:|
| 1 | P | P | ___ | ___ | ___ |
| 2 | P | Q | ___ | ___ | ___ |
| 3 | Q | Q | ___ | ___ | ___ |
| 4 | Q | P | ___ | ___ | ___ |
| 5 | Q | Q | ___ | ___ | ___ |
| 6 | P | P | ___ | ___ | ___ |
| 7 | P | Q | ___ | ___ | ___ |
| 8 | Q | Q | ___ | ___ | ___ |

### 12.3 Independently execute the paper model

Make eight request cards, one per row. Mark a token at its requester, trace the local route or the fabric path to the target controller and RAM, then move the token back to the requester. Record the request classification and stipulated duration; add that duration to the running sum. Work in the stated order. This is an actual executed paper simulation only when you personally perform the steps and record the result; the written answer key is a reference-model output, not learner observation or a hardware timing result.

Next, count the classifications and compute the mean via weights. Check the same mean independently by dividing the final running duration sum by the number of cards. Verify that `N_l + N_r = N`, the weights sum to one, the final value lies within the endpoint latencies, and the sum is compatible with your serial assumptions. If a path is unclear, redraw the endpoints before advancing.

### 12.4 Reference key — consult only after execution

| Request | Classification | Latency (ns) | Running sum (ns) |
|---:|---|---:|---:|
| 1 | Local | 75 | 75 |
| 2 | Remote | 135 | 210 |
| 3 | Local | 75 | 285 |
| 4 | Remote | 135 | 420 |
| 5 | Local | 75 | 495 |
| 6 | Local | 75 | 570 |
| 7 | Remote | 135 | 705 |
| 8 | Local | 75 | 780 |

There are five local and three remote requests, so `f = 3/8 = 0.375 = 37.5%`. Weighted average = `(5/8) × 75 + (3/8) × 135 = 46.875 + 50.625 = 97.5 ns`. Independent check: `780/8 = 97.5 ns`. The sum 780 ns is the elapsed time only in the stipulated serial model. The mean lies between 75 and 135 ns. Do not call the result measured latency.

**Independent variation:** On a new sheet, replace request 2 with a local request (P → P) and request 5 with a remote request (Q → P); use new stipulated endpoint latencies of 65 ns and 125 ns. Predict what happens to the remote count and mean, execute all eight cards again and verify by counts and duration sum. Then create a third variant by changing one additional requester-target pair, preserving the stated endpoint durations; derive the new mean independently. The first variation's answer is 3 remote and 5 local, total `5×65+3×125=700 ns`, mean 87.5 ns. Your own third variant has no provided key; verify by both methods and explain the difference.

### 12.5 Evidence and remediation

Use the learning-notes workbook, including its architecture inventory and lesson 12 record (section 8.12). Record the exact lesson filename, diagram, assumptions, separate prediction and operational paper evidence, date, intermediate values and independent check. Use only the observed evidence label appropriate to what you actually did. If the reference differs, find the first divergent row, check requester versus target and weights, correct the path or arithmetic, then rerun a fresh variation. Record the cause and correction rather than erasing the original attempt. Link the evidence location in your notes and record relevant source IDs and exact consulted sections using the workbook's source register. If optional OS inspection fails, record unknown; do not troubleshoot by changing system configuration.

## 13. Common mistakes and systematic troubleshooting

| Mistake or symptom | Why it is wrong | Correction or independent check |
|---|---|---|
| Equating controller, channel, DIMM and NUMA node | They refer to different functional and physical scopes | Draw controller interfaces and memory modules separately from locality domains |
| Treating every load as a DRAM request | Cache hits can serve loads | State the request boundary before classifying locality |
| Treating a row hit as an L1 hit | Different structures and lookup populations | Label row buffer versus CPU cache |
| Assuming remote RAM is an SSD or network server | Here it is main memory of the same shared-memory system | Trace the inter-node fabric and remote controller |
| Assuming node count equals socket count | Nodes can be abstracted, partitioned or virtualized | Keep node and socket evidence separate |
| Assuming one visible node proves UMA | OS view can hide physical differences | State only what the inventory reports |
| Assuming missing or zero node field proves absence | Tool or environment may not expose topology | Mark unknown physical topology |
| Using `20` for a 20% fraction | Weights no longer sum to one | Convert to 0.20; check endpoint bounds |
| Calculating the unweighted mean of 70 and 120 ns for an 80/20 mix | This assumes equal request counts | Use the counts or supplied fractions |
| Adding local latency to a complete remote latency | The stated remote duration already covers the request | Declare endpoints; distinguish additional from total time |
| Using fraction of allocated remote pages as request fraction | Page accesses may be unequal and cache hits may intervene | Require compatible request counts |
| Averaging means from two worker groups equally | Groups may have different request counts | Weight each group's duration by its actual count |
| Adding node bandwidth regardless of where traffic goes | Shared controller/fabric limits may dominate | Identify each traffic destination and common bottleneck |
| Inferring application slowdown from mean memory time | Compute, caches, overlap and other delays also matter | Describe the modeled metric only |
| Attempting affinity changes, memory placement or refresh experiments | Unnecessary and potentially disruptive | Stop and use the synthetic worksheet |

For every numerical problem, use the following reasoning sequence: identify boundary → classify counts → convert fractions and units → compute contributions → independently check with a duration sum or endpoint form → state what the result cannot establish. For an actual performance incident, do not declare a root cause without evidence. If the environment does not provide the relevant measurements, the proper result is an untested hypothesis, not a made-up latency or remote-access rate.

## 14. Independent practice questions

Attempt all questions before reading section 15. Write intermediate calculations and units, not only the final value. For concept questions, use your own words and an architectural drawing where appropriate.

1. Define a memory controller and name four responsibilities. Distinguish it from the MMU and OS task scheduler.
2. Explain the relationship between channel, DIMM, rank and bank. Can two DIMMs alone establish two active channels?
3. In the toy interleaving model of section 4, identify the block and channel for byte addresses 7 and 18. Does the answer describe actual hardware?
4. A bank initially has row 1 open. For independent reads to rows `2,1,2,2`, count row changes in arrival order and in order `1,2,2,2`. Explain a trade-off.
5. Draw one-node and two-node diagrams. Trace a node 1 request to RAM 0 and a node 0 request to RAM 0. Label both return paths.
6. Explain why a system with one visible NUMA node is not necessarily physically uniform, and why a node is not always a socket.
7. A worker moves from node 0 to node 1 while the target pages remain in RAM 0. How can its DRAM locality change? Does the virtual address need to change?
8. A report from a VM shows two NUMA nodes and one socket. What can you conclude? What if the NUMA field is missing?
9. Local latency is 60 ns, remote latency 110 ns and 30% of requests are remote. Find the mean.
10. There are 90 local requests at 80 ns and 30 remote requests at 140 ns. Find the fraction, summed request time and mean. Under what assumption is the sum elapsed time?
11. With endpoint latencies 85 and 145 ns, compare means at remote fractions 10% and 40%. State the increase.
12. With zero requests, what are the remote fraction and average latency? What if both endpoint latencies equal 90 ns and there are nonzero requests?
13. Group A performs 20 requests averaging 70 ns and group B performs 80 requests averaging 95 ns. Find the combined mean. Why is a simple mean of the two group means wrong?
14. In a separate serial L1-only model, L1 lookup costs 1 ns, 20% of lookups miss, and every miss reaches DRAM. Its additional local/remote service times are 60 and 100 ns, with 25% of DRAM requests remote. Calculate the memory-service mean and AMAT.
15. Two independent nodes each have a 40 GB/s ideal payload bound. What is the ideal aggregate if independent traffic is balanced? If both streams exclusively target one node? If all traffic of one remote stream crosses an 18 GB/s fabric and that node's controller?
16. Using the optional fixed-share model, two nodes have equal 30 GB/s bounds and 25% of the bytes target node 1. Find the ideal aggregate upper bound; check both resulting node demands.
17. A hypothetical system has 32 GiB and 64 GiB installed on two nodes. Calculate total installed capacity in GiB and B. Explain why this total does not determine a 40 GiB allocation's placement or request locality.
18. Explain at least two reasons real latency can differ from the synthetic local/remote values. Explain why neither allocation counts nor a topology report is a workload benchmark.
19. In a two-node database or model-serving system, propose a *hypothesis* about a locality issue and describe two trade-offs or confounders to examine before any optimization. Do not propose executing a configuration change in this lesson.
20. Draw a cache hit path and a remote-DRAM miss path for a requester on node 0. Explain why cache coherence and NUMA locality are separate concerns.

## 15. Worked answers and independent verification

1. A controller manages memory-device communication. Any four of address routing/selection, request buffering, scheduling, timing/refresh, data transfer and supported reliability functions are acceptable. The MMU supports address translation; the OS scheduler assigns execution to CPUs. The controller handles device operations rather than process scheduling.
2. A channel is an interface; a DIMM is a module; a rank is a selectable group of cooperating devices; banks are internal storage subdivisions. Two DIMMs need not use two independent channels: platform routing and configured population matter.
3. `7 = 1×4+3`, block 1, odd, channel B. `18 = 4×4+2`, block 4, even, channel A. This is the stipulated interleaving rule only, not an actual address decoder.
4. Arrival: 1→2→1→2→2, three changes. Reordered: 1→1→2→2→2, one change. Reduced row-switch work can come at the expense of older-request waiting time or fairness; only independent and otherwise legal operations are considered.
5. Compare with section 6, using your own drawing. Node 1 to RAM 0 crosses the fabric and uses controller 0/channel 0; node 0 to RAM 0 uses controller 0/channel 0 locally. Responses return to their respective requesters. The request target, not simply its originating core, determines which controller services it in the model.
6. OS-visible domains abstract hardware, and virtual or emulated topology may differ from physical topology. A socket may expose several nodes. Counts alone cannot establish exact latency or memory placement.
7. Originally local, subsequently remote for requests requiring RAM 0 in this model. The virtual address can stay unchanged. A cache may satisfy some loads, so not all loads become remote DRAM traffic.
8. The guest exposes two nodes and one socket. Host topology remains unknown from this alone. Missing field means unknown by this route, not absence.
9. `0.7×60 + 0.3×110 = 42+33 = 75 ns`. Alternative: `60+0.3×50=75 ns`.
10. `N=120`, `f=30/120=0.25`. Sum `90×80+30×140=7200+4200=11400 ns` (11.4 µs). Mean `11400/120=95 ns`. Sum equals elapsed time if serial without overlap or other overhead.
11. At 10% remote, `85+0.1×60=91 ns`. At 40%, `85+0.4×60=109 ns`. Increase 18 ns, under unchanged endpoints and population definition.
12. With no requests both are undefined. With nonzero requests and both endpoints 90 ns, the mean is 90 ns regardless of the fraction.
13. `(20×70+80×95)/100=(1400+7600)/100=90 ns`. The unweighted mean would incorrectly treat the groups as equal populations.
14. Main-memory mean `0.75×60+0.25×100=45+25=70 ns`. AMAT `1+0.20×70=15 ns`. Check 100 requests: 100 ns lookup time and 20×70=1400 ns additional memory time; sum 1500 ns, mean 15 ns. The DRAM times were additional, not total CPU request durations.
15. Balanced independent traffic: upper bound 80 GB/s. One target controller: upper bound 40 GB/s. Remote stream through both specified resources: upper bound `min(18,40)=18 GB/s` assuming compatible accounting and no smaller limit.
16. `min(30/0.75,30/0.25)=min(40,120)=40 GB/s`. Demands 30 GB/s and 10 GB/s, within both node bounds. This is not an achieved rate.
17. `32+64=96 GiB=96×1,073,741,824=103,079,215,104 B`. The first node's installed capacity is less than 40 GiB. Allocation success, placement and request fractions depend on available capacity, policy and workload, not just installed total.
18. Valid reasons include queue contention, row state, refresh, transfer size, cache/coherence effects, differing fabric paths, scheduling and allocation placement. A topology report describes an environment's resources, and allocation counts describe allocation outcomes, not timed memory requests.
19. Example: workers may frequently access a buffer on another node. Compare the actual request population and capacity distribution in a later authorized experiment; consider worker balance, shared-data replication capacity, cache reuse and other traffic. No performance conclusion follows until the hypothesis is tested.
20. A hit can return directly from a nearby cache; for the stipulated miss path, follow endpoint 0 → fabric → endpoint 1 → controller 1 → channel 1 → RAM 1, then return to the core. Coherence determines whether cached copies can correctly satisfy accesses; locality concerns relative costs of reaching memory resources. A remote cached owner can supply current data, so not every remote transfer is a DRAM read.

## 16. Fresh mastery assessment and remediation

Attempt these tasks independently without copying the worked examples or keys. Preserve your own diagrams and calculation evidence, then compare with the reference criteria. The roadmap requires a correct drawing and explanation of local and remote paths, two correct fresh weighted-average scenarios, and at least two reasons actual latency may differ. All of those elements must be demonstrated. The supplemental bandwidth/evidence task reinforces the same scope and is not a replacement for either weighted calculation.

**Task A — topology:** Construct a new two-node diagram with node labels 4 and 7. Give each node its own cores, controller and two independent labeled channels, and connect the nodes through a fabric. Trace a node 7 read to its own RAM and a node 7 read to node 4 RAM. Explain why an L1 hit changes the path; distinguish the meaning of local/remote here from networked storage. Explain why the visible nodes do not establish socket count.

**Task B — fraction-based latency:** The local latency is 72 ns and remote latency 132 ns. 35% of the stipulated serial main-memory requests are remote. Compute the mean using both weighted contributions and the endpoint-difference formula. Compare with the all-local endpoint, with units.

**Task C — count-based latency:** A fresh serial request population contains 45 local requests at 88 ns and 15 remote at 152 ns. Determine both fractions, contributions to the total duration sum, mean latency and conditional elapsed time. Check by the weighted-average formula. State when that elapsed time interpretation would fail.

**Task D — evidence and trade-offs:** Two independent memory nodes have a 28 GB/s bound each. Compare ideal aggregate balanced traffic with traffic targeting only one node. A guest shows one visible NUMA node. State the valid observation and two conclusions you cannot make. Explain at least two reasons real latency may differ from the stipulated values in tasks B and C, and why neither synthetic result gives application runtime. Describe a locality versus capacity or load-balancing trade-off.

### 16.1 Reference criteria and keys (after your attempt)

| Task | Required evidence | Reference result |
|---|---|---|
| A | Labeled two-node architecture and both complete paths, locality and cache explanation | Node 7 → own controller/channel is local; node 7 → fabric → node 4 controller/channel is remote; responses return; L1 hit need not reach either RAM; no host socket inference |
| B | Fractions, both methods, comparison | `0.65×72=46.8 ns`, `0.35×132=46.2 ns`, mean 93 ns; `72+0.35×60=93 ns`; increase over all-local 21 ns |
| C | Counts, weighted and summed methods, unit check | N=60; fractions 0.75/0.25; `45×88=3960 ns`, `15×152=2280 ns`, sum 6240 ns = 6.24 µs; mean 104 ns; `0.75×88+0.25×152=66+38=104 ns`; no overlap/other overhead for elapsed-time equivalence |
| D | Bounds, evidence limits and reasoning | 56 GB/s balanced ideal; 28 GB/s one target; one OS-visible guest node only; host uniformity and topology/actual latency unknown; at least two real variation reasons and a valid trade-off |

Use the workbook's established 0/1/2 competency scale: 0 for an incorrect or unsupported assessed attempt, 1 if partial or dependent on help, 2 when independently correct, explained and reproducibly verified. Not assessed is a separate status. Do not award score 2 solely because you recognized the answer after reading it. Mastery is demonstrated by completing both numerical cases correctly, drawing and explaining both paths, and explaining limitations; the activity and independent evidence support that judgment. No new module-level pass threshold is introduced. If you miss a calculation, use new counts or weights and compute from a duration ledger. If you miss a path, redraw the controller/fabric connections using different node labels, then trace both paths again. If an evidence interpretation is incorrect, use a different synthetic report and explicitly separate what is observed from what is unknown. Revisit and record corrected evidence before the phase and module-wide assessment.

## 17. Summary and mastery checklist

A memory controller coordinates device access, scheduling, channel resources and DRAM maintenance. A NUMA architecture can increase aggregate resources while introducing requester-to-memory performance differences. Local and remote are relative, not intrinsic labels for memory; a node is not always a physical socket. Use a declared request population, weights summing to one and compatible time endpoints to calculate the mean. Sum independent bandwidth bounds only when traffic distribution and shared-resource assumptions allow it. An OS topology report is scoped to the environment, not a benchmark or a guarantee of physical layout. Real performance analysis and tuning belong to later modules.

- [ ] I can explain the controller's responsibilities and distinguish hardware scheduling from OS allocation and execution decisions.
- [ ] I can draw a one-node system and the two-node local/remote architecture and trace return paths.
- [ ] I can distinguish NUMA nodes, sockets, channels, DIMMs and virtualized views.
- [ ] I can calculate a weighted mean from fractions or counts and check both methods, including undefined zero-count cases.
- [ ] I can explain the original 80 ns, 95 ns and 100 ns examples independently.
- [ ] I can explain why 64 GB/s is only an ideal independent-node aggregate in the original scenario.
- [ ] I have independently executed the guided paper model and a fresh variation, with evidence and correction/retest if needed.
- [ ] I can correctly solve both fresh weighted-average scenarios, draw both paths and explain at least two causes of actual latency variation.
- [ ] I can interpret one-node, zero-node and unknown reports without unsupported hardware conclusions.
- [ ] I have recorded my own lesson 12 mastery evidence and identified deferred configuration topics.

Record your result in the learning-notes workbook. After the next lesson, review phase 4 (lessons 10–13) before the module's guided lab. The next scheduled lesson is `13-ecc-memory-and-memory-reliability.md`, which introduces parity, error detection, error correction, SECDED and the distinction between internal DRAM protection and system-level ECC. Do not inject errors, change memory policy or modify hardware as part of this lesson.
