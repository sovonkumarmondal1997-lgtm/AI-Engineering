# 01 — Motherboard, Chipset, SoC and Component Connectivity

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/` (Stage 0)  
**Category:** `C02-Computer Hardware and Processor Architecture/`  
**Module:** `07-Motherboard-Buses-Devices-and-System-Boot/`  
**Document:** `01-motherboard-chipset-soc-and-component-connectivity.md`  
**Version:** 1.0

## 1. Introduction: why a computer needs a connectivity architecture

Imagine a computer with a processor, memory, an SSD and a network adapter. Each can perform a useful function, but none can deliver a complete application by itself. A processor needs instructions and working data; memory needs a controller; a storage device needs requests and a way to return data; a network adapter needs a path to the operating system. All need appropriate electrical power. The system works only when these functions can cooperate through suitable connections.

A **motherboard**, also called a mainboard or system board, is the physical circuit board that provides mounting, electrical connectivity and power distribution for the system's components. A **chipset** is platform logic that connects and manages resources. A **System on a Chip (SoC)** integrates major system functions into one integrated circuit; product terminology can also refer to a highly integrated package containing multiple dies. These three concepts answer different questions: where components connect physically, which logic coordinates resources, and how much functionality is integrated into silicon.

The lesson develops a functional topology, meaning a map of components and the paths connecting them. It does not teach board assembly, printed circuit board design or hardware repair. The key skill is to explain which resources a transaction traverses and which other transactions may compete for them.

## 2. Prerequisites, objectives and depth

| Prior module | Retrieve from memory before proceeding |
|---|---|
| 00 — Stage 0 overview | Safe learning, evidence labels, independent explanation and correction. |
| 01 — Computer systems and digital literacy | Identify CPU, GPU, RAM, storage, motherboard, peripherals and OS. |
| 02 — Number systems and digital data representation | Distinguish bits from bytes; convert Gbit/s to GB/s; use basic arithmetic. |
| 03 — Digital logic and building blocks | Explain a signal, a register, a clock and a controller conceptually. |
| 04 — CPU organization | Explain a load instruction, its address and returned value. |
| 05 — Memory architecture | Distinguish cache from RAM and latency from bandwidth. |
| 06 — Storage and persistence | Distinguish an NVMe or SATA interface from a storage form factor and RAM from persistent storage. |

**Readiness check (closed notes):** Draw a five-component computer. Explain why a CPU load of a RAM address is not a request to read a file. Convert 16 Gbit/s to decimal GB/s before overhead. Identify the safety boundary. Check only after attempting: a reasonable drawing includes CPU, RAM, persistent storage, I/O and the board; a load addresses working memory rather than naming a file; 16/8 = 2 GB/s; the activity is a paper diagram or authorized, nonprivileged inventory only. If any answer is missing or incorrect, review the relevant prerequisite and solve a fresh equivalent example.

At the end of this lesson, you should be able to:

1. Distinguish a motherboard, chipset, processor package and SoC by their functions and physical scope.
2. Identify CPU, RAM, memory controller, GPU, storage controller, PCIe root complex, chipset, USB host controller, firmware storage and power delivery.
3. Explain a direct memory path, processor-direct PCIe path and chipset-connected device path.
4. Draw and compare conventional PC and integrated SoC topologies, including separate data and power paths.
5. Distinguish physical connector, electrical wiring, logical protocol and software dependency.
6. Calculate the upper bound of combined traffic across a shared link and identify what cannot be inferred.
7. Interpret a vendor's documented platform connections without inventing board-specific routes.
8. Record assumptions, unknowns, source context and corrections in your engineering notebook.

| Depth | Scope |
|---|---|
| M — Master now | Identify component roles; trace paths; draw two topologies; reason about shared resources; separate data from power; preserve evidence integrity. |
| I — Introductory | PCIe root complex, host/chipset uplink, integrated memory controller and voltage regulator module (VRM). |
| D — Deferred | PCB routing, signal integrity, electrical link design, detailed clock distribution and chipset protocols, board repair, firmware implementation. |

## 3. Safety and evidence contract

Follow [README.md](README.md) before any activity. All hardware connection, power, firmware and device-register examples are paper-only. Do not open a computer or power supply, touch energized components, add or remove hardware, plug in unfamiliar peripherals, rewire anything, test power rails, enter firmware setup to change values, change boot settings, flash firmware, alter platform security, install drivers, access physical memory or arbitrary device registers, write to sysfs, reboot for this lesson, change fan or power limits, stress-test, overclock or undervolt. No administrative privilege is required.

Use paper and pencil, a Markdown diagram, or an already available offline drawing tool. Optional inspection is limited to the authorized computer's existing read-only utilities in normal user mode: at most one inventory pass per tool and one repeat for a non-sensitive field, under two minutes per attempt and under fifteen minutes overall optional live work for this module. Stop on permission or security prompts, unexpected heat, noise, smell or instability. Follow the device owner's support process rather than attempting a repair. Keep only small, sanitized notes (suggested module total under 5 MiB); omit usernames, unique device paths, serial numbers, MAC addresses, security keys, service tags and proprietary settings. Do not export an entire inventory report. Paper-only work fully satisfies this lesson's practical gate.

Use these labels from the module contract:

| Label | Meaning in this lesson |
|---|---|
| SYN | Invented topology, capacity or input specification supplied for learning. |
| CALC | Derived result with assumptions and units. |
| VENDOR | Published specification for an identified product and revision. |
| OBS | Actual observation with date, method and scope. |
| UNKNOWN | Detail not established by available information. |
| DOC | Documented general mechanism, not a claim about the learner's hardware. |

Every supplied topology and numerical workload here is SYN unless explicitly labeled otherwise. None is a measurement. A calculated value is CALC even when the arithmetic uses VENDOR values. Record the provenance of each input separately. A device list is OBS only if you actually obtained it; it does not prove how the manufacturer's board is wired.

## 4. The motherboard as the physical integration layer

### 4.1 What a circuit board does

A printed circuit board (PCB) is a manufactured substrate with conductive paths, commonly copper traces and planes, and insulating material separating conductive layers. It supports components, connectors and electrical connections. A motherboard is a specialized PCB that brings together the system's major components. The paths can carry digital signaling or supply power; their electrical construction depends on the design. A functional diagram suppresses the physical complexity of the actual multilayer board.

A motherboard can provide sockets for replaceable components, soldered components, memory module connectors, expansion slots and external ports. Some computers instead use soldered memory and processors, daughterboards or ribbon cables. A board does not need to have every connector found on a desktop PC. The absence of a removable socket does not imply absence of the corresponding logical function.

Its major responsibilities are to provide:

- Mechanical support and connection points.
- Electrical communication paths between chips, modules and devices.
- Power distribution and local regulation appropriate to the component.
- Platform support circuits, including clocking, reset and firmware storage where applicable.
- A route for external peripherals and expansion devices.

The board itself does not execute all applications or store all data. Active chips on the board do specific work. A board may carry a chipset, but the board and chipset are not synonyms. A CPU is a computing component attached to or integrated with the board, not the board itself.

### 4.2 Components and their functions

| Component or functional block | Responsibility | Connectivity or boundary |
|---|---|---|
| Central processing unit (CPU) | Executes instructions; coordinates software work. | Caches, memory controller and I/O interfaces according to platform. |
| Random-access memory (RAM) | Holds active instructions and data; ordinary DRAM is volatile. | Memory channels controlled by memory controller. |
| Memory controller | Coordinates requests to memory and controls the memory interface. | Frequently integrated into modern CPUs or SoCs. |
| Graphics processing unit (GPU) | Performs graphics and suitable parallel computation. | Discrete device via PCIe in many PCs; integrated GPU via internal fabric in many SoCs. |
| SSD (solid-state drive) | Retains persistent data. | NVMe over PCIe or SATA are examples of different storage interfaces. |
| Storage controller | Interprets storage commands and coordinates transfers. | An NVMe SSD contains controller logic; SATA has a host controller and drive-side logic. |
| PCIe root complex | Host-side logic connecting the processor/memory system to the PCIe hierarchy. | Root ports provide entry to links, endpoints or switches. |
| Chipset / Platform Controller Hub (PCH) | Provides additional platform I/O and connectivity. | May attach to processor via shared host link; functions vary. |
| USB host controller | Manages host-side USB (Universal Serial Bus) transactions. | May be CPU-, chipset- or SoC-integrated or a separate controller. |
| Network interface controller (NIC) | Sends and receives network data. | Can be discrete PCIe, integrated, or attached through another supported interface. |
| Firmware storage | Retains platform initialization code or data in nonvolatile memory. | Common PC example uses flash via a platform interface; exact connection varies. |
| Power supply unit (PSU) and VRM | Convert and distribute electrical energy at appropriate voltages. | Power paths are separate from logical data paths, even if a connector carries both. |

A controller is hardware logic that manages a specific interface or resource. A driver is software that uses a controller's exposed interface according to operating-system and device rules. Device firmware is code running within or managing a device. Do not use these terms interchangeably. Lessons 05–08 develop those relationships in greater detail.

### 4.3 Connectors, interfaces and dependencies

A connector is a physical mating arrangement. An interconnect is a communication path with electrical and protocol properties. A protocol is a set of rules for exchanging information. A driver dependency is a software requirement. They are related but not equivalent.

| Example | What you can infer | What still needs evidence |
|---|---|---|
| Long PCIe expansion connector | Its physical form may accommodate a suitable card. | Electrical lane count, generation, negotiated state and shared-resource rules. |
| M.2 storage connector | A particular connector/form-factor family. | Supported keying, SATA or PCIe signaling, NVMe support and board routing. |
| USB Type-C connector | Connector shape. | Supported data protocols, speed, alternate modes and power contract. |
| GPU listed by OS | A GPU function is exposed in the observed environment. | Direct CPU attachment, physical slot, negotiated bandwidth, driver usability and cooling headroom. |
| Firmware flash chip | Nonvolatile platform storage if identified by documentation. | Exact attachment, code layout, security policy and runtime behavior. |

For example, knowing that an SSD is NVMe does not identify the exact motherboard slot it occupies. Knowing that a slot is mechanically x16 does not prove sixteen electrical lanes are connected. A compatible physical connection does not alone guarantee protocol, firmware, OS, driver, power or mechanical clearance compatibility. Actual installation and selection are outside the practical activities of this lesson.

## 5. Chipsets: how platform I/O is organized

### 5.1 Why a chipset exists

A processor cannot dedicate unlimited interfaces and pins to every possible peripheral. Platform logic expands and coordinates access to additional controllers and devices. Historically, some PC chipsets separated a northbridge (often memory and graphics connectivity) and a southbridge (other platform I/O). This is a historical PC model, not the required structure of a modern computer.

In a common modern desktop architecture, the processor integrates the memory controller and some PCIe root-port logic. A separate platform controller hub provides additional I/O. In Intel desktop examples the processor-to-PCH interconnect is called Direct Media Interface (DMI). Other processor families and platforms can use different links, and some integrate the hub functions into the same package or SoC. Do not label all links DMI or assume a separate northbridge exists.

```text
Historical PC abstraction             Modern PC abstraction
[CPU]                                [CPU + memory controller + some PCIe]
  |                                      |          |           |
[northbridge] --- RAM                  RAM        GPU       host link
  |         \--- graphics                                      |
[southbridge] --- other I/O                                  [PCH]
                                                               |-- additional I/O
```

The important change in this illustrative comparison is that the RAM connection has moved to the processor's integrated memory controller. The PCH is not automatically on a CPU-to-RAM path. A modern CPU can still contain many internal logic blocks and controllers in addition to cores. This lesson models functional ownership; the physical implementation may use multiple dies.

### 5.2 Conventional PC teaching topology

The following roadmap diagram is an illustrative model, not a specification for a commercial board. The authoritative interpretation of its functional connections is the edge table immediately below. Unlabeled alignment strokes do not introduce additional links.

```text
Conventional PC, illustrative (not a specific board)
                      +---- RAM channels ---- [RAM]
                      |
[CPU: cores, cache, memory controller, PCIe root complex]
     |                |                    |
     |                +-- PCIe x16 -- [discrete GPU]
     |                +-- PCIe x4  -- [NVMe SSD A]
     |
  shared host/chipset link
     |
   [PCH / chipset] --- SATA controller --- [SATA SSD B]
        |             USB host controller -- [USB device]
        +------------ additional PCIe port -- [NIC]
        +------------ platform interface --- [firmware flash]*

[PSU] --> [board power conversion / VRM] --> CPU, RAM, chipset
      --> appropriate device power connections (separate from data)
* Firmware connectivity is platform-specific; this is one PC-style example.
```

| From | To | Link or relationship in this SYN topology |
|---|---|---|
| CPU memory controller | RAM | Memory channels; direct functional memory path. |
| CPU PCIe root port | Discrete GPU | PCIe x16, generation and negotiated state UNKNOWN. |
| CPU PCIe root port | NVMe SSD A | PCIe x4, generation and negotiated state UNKNOWN. |
| CPU host interface | PCH | Shared host/chipset link; rate not inherent in diagram. |
| PCH SATA host controller | SATA SSD B | SATA connection. |
| PCH USB host controller | USB device | USB connection; speed and contract UNKNOWN. |
| PCH additional PCIe port | NIC | PCIe; width and speed UNKNOWN. |
| PCH platform interface | Firmware flash | Platform-dependent example only. |
| PSU / board regulators | CPU, RAM, chipset and suitable devices | Power delivery, not a logical request path. |

In this specific illustration, each direct CPU path bypasses the PCH. PCH-connected devices can share the CPU–PCH link when their traffic traverses it. The direct paths can still share resources such as memory bandwidth, CPU time and internal interconnects. A topology is a graph of nodes and edges, not a promise of independent performance for every edge.

### 5.3 How to read this graph

A node is a component or functional block. An edge is an identified connection. A path is an ordered sequence of edges used to move a request, data or an event. A shared resource belongs to multiple paths. An arrow shows the direction of the named item, not necessarily a dedicated wire. When drawing a bidirectional link, use a double arrow for communication both ways without assuming equal capacity in both directions.

Draw the direct RAM path first. Then draw the two root-port attachments, then the PCH and the peripherals. Mark a separate power graph. Do not draw an edge merely because two devices appear together in a device list. An omitted edge can mean the diagram excludes detail; it does not prove that a real system has no such relationship.

## 6. PCI Express root complex, endpoints and routing

PCI Express (PCIe) is a high-speed serial packet-based interconnect. It connects a host-side PCIe hierarchy to devices, which are often called endpoints. A root complex connects that hierarchy to the processor and memory system; a root port is an entry point into a PCIe link. A PCIe switch can provide multiple downstream paths that share an upstream link. Root complex functions may be distributed across processor and chipset logic; do not equate the entire root complex with one expansion slot.

```text
[CPU / memory system]
         |
 [root complex]
     |       |
 root port  root port
     |       |
 [GPU]    [PCIe switch]
               |   |
            [SSD] [NIC]
```

This is a second synthetic topology. The SSD and NIC may contend on the switch upstream link when both transfer in the same direction through it. The GPU has a separate root-port link in this example but can still contend for host memory. The SSD and NIC might also communicate through another supported path in a real system; do not infer peer-to-peer capability from this drawing.

A lane is a basic PCIe communication unit with transmit and receive signaling paths. A link can combine lanes; x4 means four lanes, and x16 means sixteen lanes when the actual link width is that value. The notation does not identify the generation or application throughput. Mechanical connector length, electrical wiring and negotiated width are separate properties. Lesson 03 derives generation-dependent encoding-adjusted ceilings; do not calculate a PCIe ceiling from lane count alone here.

## 7. How requests travel through the system

### 7.1 A CPU load that reaches RAM

Recall module 04: a load instruction reads a value from an address. Recall module 05: caches can hold copies of data, so not every load causes a DRAM transaction. For this model assume a valid ordinary RAM address, a cache miss requiring DRAM access, and an integrated memory controller. Ignore page translation details and concurrent cache coherence activity for now.

```text
Request: [CPU core] -> [cache / memory subsystem] -> [memory controller] -> [RAM]
Return:  [CPU core] <- [cache / memory subsystem] <- [memory controller] <- [RAM]
```

1. A CPU instruction requires a value at an address. The memory subsystem determines that the requested data needs to be obtained from RAM in this example.
2. The memory controller coordinates the corresponding memory request through a memory channel.
3. RAM returns the requested data, typically as part of a larger transfer unit governed by the memory system.
4. The CPU can use the returned value, and the cache hierarchy may retain data according to its policy.

Neither an SSD nor the PCH is needed on this illustrated RAM access path. If the relevant data were already cached, no DRAM transfer would necessarily occur. If a page were unavailable, the OS could need a separate storage operation, but that is a different mechanism studied later. Do not confuse a load instruction with a file read.

### 7.2 Submitting work to a discrete GPU

A program typically uses an OS-supported graphics or compute runtime and driver rather than manipulating arbitrary hardware addresses itself. In this conventional PC example, the driver arranges work and data, and communication destined for the GPU can travel through a CPU root port. A device controller interprets the request. Depending on the hardware and software, transfers and completion signaling can involve device-initiated memory access and interrupts. These are introduced in lessons 05–08; the diagram does not assert that the CPU copies each byte.

```text
Software: [application] -> [runtime / OS-supported driver]
                                  |
Hardware:                    [CPU / root complex] <--> [GPU controller / GPU]
                                  |
                             [memory controller] <--> [RAM]
```

This drawing separates software dependency from hardware connectivity. The driver is not a physical cable or a chip. A device can be present and electrically connected yet unavailable to software because compatible driver or initialization requirements are not satisfied. The GPU may have local memory of its own; this is not the host's ordinary RAM in the discrete-GPU example. Integrated GPUs frequently access shared system memory through internal paths instead, subject to the implementation.

### 7.3 A chipset-connected storage or network device

Suppose software requests data from SATA SSD B. The OS storage stack and host controller coordinate the request. For the declared topology, the request path traverses the host/chipset link to the PCH SATA controller, then reaches the drive. Data returned toward system RAM traverses the relevant interface and host link. The device or controller may move data to host memory using DMA (Direct Memory Access), so the path through the host interconnect does not mean payload bytes must pass through CPU general-purpose registers.

| Logical operation | Relevant path in the SYN topology |
|---|---|
| Request work from SSD B | CPU/driver → host link → PCH SATA host controller → SSD B. |
| Return payload to RAM (abstracted) | SSD B → SATA host controller/PCH → host link → host memory subsystem → RAM. |
| Receive network payload into RAM | NIC → PCH PCIe port → PCH → host link → memory subsystem → RAM. |
| Request data from SSD A | CPU/root port ↔ NVMe SSD A; data may move to host memory through the host-side PCIe logic. |

A request and its payload can have different directions. If the NIC is sending data from RAM while SSD B is returning data to RAM, their dominant payload directions may differ; a same-direction capacity bound cannot be blindly applied to their sum. Other constraints may still exist. This distinction is essential for later PCIe and DMA reasoning.

## 8. Systems on a Chip: integration rather than disappearance of roles

```text
Integrated SoC example, functional abstraction
[ SoC: CPU | GPU | memory controller | I/O controllers | internal fabric ]
                      |                      |
                 external RAM           external storage / USB
                   (may be packaged close to SoC)
Board still provides power, traces, connectors and other components.
```

An integrated circuit contains circuitry that implements one or more functions. An SoC combines a processor and substantial system logic within integrated silicon. In a product description, integration can also involve multiple dies within a package. An internal fabric is an interconnect between functional blocks inside the integrated system. It is not automatically the same protocol as an external PCIe link. The CPU, GPU, memory controller, USB controller and optional accelerators remain conceptually distinct even when integrated in the same package.

For example, a mobile or embedded SoC may have CPU cores, a GPU, memory controllers, display and peripheral controllers. Some SoCs contain substantial on-chip memory; others depend on separate DRAM, sometimes packaged close to the SoC. Persistent storage can still be a separate flash component. Some SoC-based platforms have expansion interfaces or companion controller chips. The term SoC does not imply a specific operating system, ISA, memory technology, device list, or absence of an external chipset.

| Dimension | Conventional PC example | Integrated SoC example |
|---|---|---|
| CPU and GPU | Separate discrete GPU, CPU package. | CPU and GPU functional blocks inside SoC. |
| RAM | External modules connected to memory controller. | External or nearby packaged memory in the example; other designs vary. |
| I/O organization | Processor-direct paths plus separate PCH. | Integrated I/O controllers and internal fabric; external companion chips possible. |
| Power | PSU and board regulation, device-specific supplies. | Board-level power conversion/management appropriate to source and integrated system. |
| Physical serviceability | Some socketed or replaceable parts may be available. | Higher integration often limits individual replacement; design-specific. |
| Resource contention | Shared host links, memory channels and controller limits. | Internal fabric and shared memory can become contested resources. |
| Cost and latency | More separate components can provide flexibility. | Integration may reduce board area, chip-to-chip latency and energy; not universally superior. |

Do not compare "motherboard versus SoC" as mutually exclusive device types. A board can contain an SoC. Likewise, a modern desktop CPU can integrate many system functions while the platform still uses a separate PCH. The degree of integration is a continuum. A conventional PC diagram and an SoC diagram are useful contrasting models, not an exhaustive taxonomy.

## 9. Power distribution: separate the energy graph from the communication graph

Every active electronic component requires appropriate voltage and current. A power supply unit converts source power into suitable outputs; a voltage regulator module converts or regulates electrical supply to levels needed by a component. A laptop or mobile platform can use a battery and power-management circuits instead of a desktop PSU arrangement. The board provides paths for distributing power to its components; some discrete devices use additional dedicated power connectors.

```text
Energy path (conceptual only)
[source: PSU output or battery system]
                 |
        [board power distribution]
          |         |          |
      [regulator] [regulator] [appropriate device supply]
          |         |          |
         CPU       RAM       chipset / device
```

The blocks are functional abstractions, not a wiring guide. Different components may require multiple rails, and a GPU or SSD may have its own conversion circuitry. A connector can carry both energy and signals, but the presence of power does not establish a working protocol or a successful driver binding. Power distribution and data movement must be represented separately on your diagram. A running system also needs cooling and reliable power; detailed watts, watt-hours, efficiency and thermal management are lesson 12. Do not infer PSU suitability or attempt electrical testing from this diagram.

## 10. Mathematical foundation: shared bandwidth and contention

### 10.1 Units and assumptions

Bandwidth is a rate capacity; throughput is the rate of useful work or data actually completed under a stated measurement definition. Latency is the time required for a particular operation. One byte (B) equals eight bits (b). Decimal 1 GB/s = 1,000,000,000 B/s; 1 Gbit/s = 1,000,000,000 bit/s. Divide a raw bit rate by eight to express a raw byte-rate equivalent, not to remove encoding or protocol overhead. GiB/s uses 2^30 B/s and is a different unit. Do not compare rates without normalizing units, direction, interval and data boundary.

Assume a shared path with a modeled directional capacity C, and two simultaneously requested rates d1 and d2 in that direction. All values are nonnegative and expressed in the same units. If the achieved rates are r1 and r2 and there is no bypass, compression or change of measurement boundary, then:

\[
D=d_1+d_2,\qquad r_1+r_2\le C
\]

Here D is combined demand. The maximum combined achievable rate under these simplified constraints is bounded by min(D, C). This is not an assertion that the bound is always attainable. If D exceeds C, excess requested rate is D − C. More generally, excess demand is max(0, D − C). A shared link can constrain traffic even if each device alone appears capable of its requested rate. Arbitration and other bottlenecks determine individual outcomes. No assumption of equal allocation is justified unless the model supplies one.

### 10.2 Required worked case: two chipset devices competing

**SYN inputs:** SSD A is CPU-connected. The NIC and SSD B are chipset-connected, and their traffic towards the CPU/memory system passes over a modeled shared directional link with capacity 4 GB/s. The NIC demands 2 GB/s and SSD B demands 3 GB/s during the same interval, in the same direction. Assume the rates are comparable at this model's shared-link boundary, no bypass and no additional traffic.

Step 1 — total demand:

\[
D=2+3=5\;\text{GB/s}
\]

Step 2 — excess demand:

\[
D-C=5-4=1\;\text{GB/s}
\]

Step 3 — combined upper bound:

\[
r_{NIC}+r_{SSD\ B}\le\min(5,4)=4\;\text{GB/s}
\]

The combined requested rate is 125% of the capacity: (5/4) × 100 = 125%. The overload relative to capacity is 25%; the unmet fraction of total demand is at least 1/5 = 20% during the specified interval. These percentages use different denominators. If combined throughput is less than 4 GB/s, more demand remains unmet. No actual throughput, queue size or latency is established.

| Hypothetical allocation (GB/s) | Sum | Consistent with the stated demand and capacity constraints? |
|---|---:|---|
| NIC 2, SSD B 3 | 5 | No: exceeds capacity. |
| NIC 2, SSD B 2 | 4 | Yes, possible, not guaranteed. |
| NIC 1, SSD B 3 | 4 | Yes, possible, not guaranteed. |
| NIC 1.5, SSD B 2.5 | 4 | Yes, possible, not guaranteed. |
| NIC 1, SSD B 1 | 2 | Yes, other constraints may reduce throughput. |
| NIC 3, SSD B 1 | 4 | No under fixed demand: exceeds the NIC's requested rate. |

These examples demonstrate underdetermination: even with a known upper bound, the exact per-device outcome cannot be inferred. Do not state that both devices get 2 GB/s. SSD A does not automatically share this PCH link; it may share host memory and other resources. If SSD A requests 3 GB/s, that is not a reason to add its traffic to the PCH link's 5 GB/s demand in this model.

### 10.3 A second worked case: rate conversion and path limit

**SYN:** a new endpoint offers an abstract link capacity of 24 Gbit/s before unspecified overhead. A second link on its route has a comparable modeled one-way ceiling of 2 GB/s. Normalize the first rate: 24/8 = 3 GB/s raw. Because overhead is unspecified, the first link's useful throughput may be less. For an uncompressed payload traversing both links in series, the end-to-end ceiling is at most min(3,2) = 2 GB/s. This is an upper bound, not a predicted or observed rate.

If 6 GB must cross the slower link, the ideal lower bound on elapsed transfer time is 6 GB / (2 GB/s) = 3 s, assuming no initial latency and identical byte-count definitions. Actual elapsed time can be longer. If a reported copy finishes faster, examine the measurement boundary, caching, compression or other assumptions rather than concluding the link exceeded its physical limit.

### 10.4 A third worked case: below the shared limit

**SYN:** device X requests 1.25 GB/s and Y requests 0.75 GB/s across a shared 3 GB/s link in the same direction. Total demand = 2 GB/s. Excess = max(0, 2 − 3) = 0 GB/s. Available capacity relative to requested demand = 1 GB/s. The bound on combined useful rate is 2 GB/s under these demands. There is no necessary bottleneck from this link alone in the model, but it does not prove either device will achieve its target. Additional memory, controller, scheduling or software limits may remain.

## 11. Documented platform comparison and interpretation

A common Intel desktop pattern places memory access and some PCIe links under processor-side control and supplies other interfaces through a PCH connected by DMI. The specific Intel 600 Series PCH family is an example of platform logic with PCIe, USB, SATA and host interconnect capabilities. This is a DOC mechanism; it does not establish the wiring of your machine or guarantee a particular chipset configuration.

AMD's Socket AM5 platform descriptions distinguish direct processor PCIe resources for graphics and NVMe/general-purpose connectivity from chipset-provided USB and SATA capabilities. Treat that distinction as a platform-level VENDOR description, not an observed negotiated configuration. Exact CPU model, chipset, board revision, slot routing and manufacturer footnotes govern the actual connections. Some chipsets or boards may employ multiple chips, switches or shared lanes. A CPU-side or chipset-side port is not identified by connector shape alone.

For an Arm-based SoC design, integrated processing blocks and peripheral interfaces can be combined using an internal fabric. Arm is an architecture and technology provider; an individual SoC's actual design is specified by its implementer. Neither the Arm ISA nor a general SoC description identifies every component of a particular laptop, phone or embedded board. This distinction also prevents confusing ISA (instruction-set architecture) with platform topology.

| Question to ask of official documentation | Record | If no answer appears |
|---|---|---|
| What exact CPU, board, chipset or SoC model is described? | Model/revision and applicability, if non-sensitive. | UNKNOWN. |
| Which RAM interface is documented, and who controls it? | Explicit functional connection. | UNKNOWN; do not copy a generic diagram as board facts. |
| Which PCIe slots or M.2 connections attach to the CPU? | Explicit slot mapping and footnote. | UNKNOWN. |
| Which attach to chipset or switch? | Upstream path and sharing rule. | UNKNOWN. |
| Are speed, width or shared lanes conditional? | Documented capability and condition. | UNKNOWN; actual negotiated rate is separately unknown. |
| Does the documentation describe USB, SATA and firmware attachment? | Only explicit edges. | UNKNOWN. |

Use the module roadmap's source register and the manufacturer's exact board documentation. Read the relevant block diagram, specifications and footnotes. If a board manual conflicts with a generic platform description, treat the manual's applicable, explicit routing details as more specific, checking CPU/revision conditions and errata. If uncertainty remains, record it rather than resolve it by guesswork.

### Optional observation — no installation or hardware access

If you have an approved computer and an already available utility, you may identify a broad system/board model and a device category using the module's read-only observation rules. Windows: view System Information's System Summary, only a non-sensitive BaseBoard Product if shown, and existing Device Manager categories without changing anything. Linux: use an existing `lspci -t` topology view if familiar and authorized; do not use sudo, configuration flags or copy unique identifiers. macOS: use About or System Information to view broad chip/hardware class, avoiding serial/UUID. In virtual machines or containers, the exposed device tree may differ from the physical system. Stop if a utility is missing or restricted. No need to execute a command if the shell is unfamiliar. Do not export a report. These steps are optional, not prerequisites to mastery.

| Field | Reported or documented value | Evidence label and source/context | Limitation |
|---|---|---|---|
| System or board model | ___ | ___ | ___ |
| CPU/chip family | ___ | ___ | ___ |
| Broad GPU/storage/device class | ___ | ___ | ___ |
| CPU-direct slot routing | ___ | ___ | ___ |
| Negotiated link width and speed | ___ | ___ | ___ |

Paper fallback: use the SYN edge table in section 5.2 and label unreported link generation and speed UNKNOWN. Do not populate the OBS column with an invented value. If the optional observation yields only device presence, say exactly that. No conclusions about negotiated throughput or physical wiring follow automatically.

## 12. Engineering trade-offs and downstream relevance

A direct high-speed attachment can reduce reliance on a shared host link, but consumes finite lanes, package pins or board-routing resources. Shared attachment enables many devices through a compact design but can introduce contention. Integration may lower area, inter-chip communication cost and energy; it can also restrict replaceability, available expansion or independent upgrades. None of these trade-offs is universal: actual performance and costs depend on the product, workload and design.

| Engineering domain | Why topology matters | What this lesson does not establish |
|---|---|---|
| AI infrastructure / GPU training | Host-to-device data movement can compete with SSD and network transfers. | Measured GPU utilization, actual PCIe bandwidth or peer-to-peer support. |
| Data engineering | Storage-to-memory and network-to-memory traffic may share paths. | Database throughput from a port count. |
| Backend and distributed systems | NIC and storage placement may affect an I/O-heavy service. | End-to-end latency from a diagram alone. |
| DevOps, SRE and platform engineering | Inventory, documented connectivity and explicit unknowns support diagnosis. | Automatic proof of root cause or a permission to change settings. |
| MLOps and ML platforms | Host memory, disk, network and GPU all contribute to batch delivery. | A universal bottleneck or recommended device purchase. |
| Edge AI | Integrated SoCs can combine compute and device I/O compactly. | Uniform power, memory capacity or performance across SoCs. |

Consider an AI data pipeline in which a storage device reads training examples, CPU software prepares them and an accelerator consumes them. If the storage path crosses a shared chipset uplink, contention may limit data arrival. If the GPU is processor-direct, it need not traverse that particular uplink. The GPU may instead be limited by its own link, memory system or computation. The correct engineering process is: map the paths, define the traffic direction and rate boundary, identify shared resources, calculate defensible ceilings and list the missing evidence. Later modules teach measurement and diagnosis under controlled conditions. No claim that this fictional system demonstrates actual acceleration or cost savings is warranted.

## 13. Guided paper exercise: draw and verify two architectures

Allow approximately 30–45 minutes; this is a planning suggestion, not a timed test. Use paper or text diagrams. No system changes.

**Task A — conventional PC.** Hide the example in section 5.2. Draw a CPU containing cores, cache, memory controller and root-port logic. Attach RAM via memory channels. Draw processor-direct GPU and NVMe SSD A. Attach the PCH via a shared host link, then SATA SSD B, USB device, NIC and a platform-dependent firmware flash. Draw a separate power path to CPU, memory and devices. Label every path. If you choose to draw a box representing the motherboard, both CPU and chipset belong within its physical scope in this desktop model. Circle the shared host link.

**Task B — integrated SoC.** Draw CPU, GPU, memory controller, I/O controllers and internal fabric within a single SoC boundary. Draw external RAM and storage/USB connections. Add board power conversion. Mark external storage protocol UNKNOWN unless explicitly supplied. Explain which functions have been integrated rather than eliminated.

**Task C — trace and calculate.** Trace a RAM read and a chipset-attached device request/return. State the cache-miss assumption and distinguish software from hardware. Reconstruct the 2 + 3 versus 4 GB/s contention calculation without looking at the worked example. Explain why SSD A does not automatically contribute to the same shared-link demand. Give two possible allocations and say why neither is guaranteed.

**Verification procedure:** compare each drawn edge to the SYN input and the edge table. Check data/control and power arrows separately. Mark unknown width, generation or route explicitly. Check that no PCH is inserted on the RAM path in this model. Check that your SoC does not claim all RAM or persistent storage must be on-chip. Recompute the arithmetic using the same rate units and direction. Record the initial attempt, correction and independent redraw in [learning-notes.md](learning-notes.md).

## 14. Common mistakes and correction strategies

| Mistake | Why incorrect | How to correct it |
|---|---|---|
| Motherboard means chipset. | Physical substrate and active system logic have different roles. | Draw a board boundary around multiple components. |
| Every modern PC has a separate northbridge. | Many processors integrate memory and high-speed I/O functions. | Compare historical and modern functional diagrams. |
| RAM traffic always crosses the PCH. | In the declared model the memory controller is processor-integrated. | Trace the direct path from core to controller to RAM. |
| SoC means all RAM and SSD are inside the chip. | Integration scope varies; external resources may still be required. | Draw external RAM and storage in the given example. |
| Every GPU is processor-direct. | GPU connection depends on integration and platform routing. | Require documented topology. |
| Every slot has dedicated CPU lanes. | Slots can use chipset links, switches, shared or multiplexed resources. | Mark upstream paths and explicit sharing constraints. |
| Connector shape proves protocol or speed. | Physical, electrical and logical capabilities differ. | Record shape, supported protocol and negotiation separately. |
| All devices receive equal bandwidth. | Arbitration and workload constraints are not given. | Derive only the combined upper bound. |
| Add opposite-direction demand without checking. | A directional ceiling only bounds traffic in its defined direction. | Group rates by direction and shared path. |
| More ports guarantee higher application throughput. | Controller, upstream link, device and software limits can dominate. | List resources and unknowns before comparing. |
| Driver is part of the motherboard wiring. | Driver is software. | Use separate software and hardware layers. |
| Powered off means safe to touch internal components. | Some circuits can remain energized; this module permits no disassembly. | Stay with paper or nonprivileged inventory. |

## 15. Independent checkpoint questions (attempt before opening the key)

1. In your own words distinguish motherboard, chipset and SoC. Explain how one computer can contain all three concepts.
2. Identify at least eight component roles from section 4, without copying their definitions. Describe the memory controller, root complex and VRM in one sentence each.
3. Draw a PC with direct CPU–RAM and CPU–GPU paths, two storage attachment styles and a PCH-connected NIC. Label the shared link and a separate power path.
4. Draw an integrated SoC with integrated graphics, external RAM, storage and USB. Name two things that cannot be inferred from the word SoC.
5. Trace a load that reaches ordinary RAM, then trace a chipset-attached storage read. Why is it incorrect to assume both travel through the PCH?
6. A NIC and SSD share a 6 GB/s directional link and request 4 and 5 GB/s simultaneously in that direction. Calculate total demand, excess and combined rate upper bound. Provide two distinct feasible allocations, not guaranteed outcomes.
7. A device reports a 32 Gbit/s raw link rate. Convert to decimal GB/s. A series path includes a modeled 3 GB/s comparable ceiling. State the end-to-end upper bound and the ideal minimum time for 9 GB under the stated assumptions.
8. A motherboard has two long PCIe slots. Can you infer each is wired x16, directly CPU-connected and negotiated to its maximum generation? Explain what evidence would be needed.
9. A device list reports a GPU and a storage controller. What is supported by the list, and which connectivity and performance details remain unknown?
10. A learner wants to open their desktop to confirm PCH wiring, or change firmware link settings for this exercise. State the correct action and a sufficient alternative.
11. Two devices request 3 GB/s each on a shared link that has separately modeled 4 GB/s capacity in each direction. One request travels in each direction. Does the same-direction 6 > 4 argument apply? What else can be unknown?
12. Explain how a shared interconnect can matter for AI training throughput and why a fast GPU alone does not guarantee fast training.

### Reference answers — consult after the first attempt

1. Motherboard: physical integration board. Chipset: active platform logic. SoC: integrated system functions in silicon or a highly integrated package. A board can contain an SoC and companion chipset logic, but not every SoC design has a separate chipset.
2. Suitable roles include CPU computation; RAM working storage; memory controller memory transactions; GPU parallel/graphics work; SSD persistence; storage controller command handling; root complex host-side PCIe connection; chipset additional I/O; USB host controller host USB transactions; NIC network I/O; firmware storage nonvolatile initialization content; VRM local electrical regulation. Eight independently correct roles are required, plus the three named distinctions.
3. The graph must match the declared functions: CPU to RAM via memory controller, GPU and NVMe SSD A via processor root ports, CPU to PCH via host link, PCH SATA controller to SSD B and PCH PCIe port to NIC. Power is a separate graph; unknown capabilities remain UNKNOWN.
4. CPU/GPU/controller functions inside the SoC, external RAM via memory controller, external storage/USB via I/O, board power conversion. Cannot infer all RAM is integrated, storage protocol, exact ISA, operating system or external chipset absence without additional information.
5. Load reaching RAM: CPU/cache subsystem → memory controller → RAM and data back. Chipset storage: driver/controller request → PCH host link → SATA controller → drive; payload return through PCH/host path to memory. Under the specified topology RAM bypasses PCH.
6. Demand = 4 + 5 = 9 GB/s. Excess = 9 − 6 = 3 GB/s. Combined rate ≤ 6 GB/s. Possible allocations (4,2) and (1,5) GB/s satisfy the capacity and demand constraints. Do not infer either will occur.
7. 32/8 = 4 GB/s raw. Upper bound min(4,3) = 3 GB/s; 9/3 = 3 s ideal lower bound. Overhead and other constraints may further reduce throughput.
8. No. Need exact board/CPU and applicable manual or block diagram for electrical wiring, slot routing and conditional sharing; trustworthy actual negotiated link state separately. Physical slot shape is not enough.
9. The exposed device classes/presence are supported if genuinely observed. Physical wiring, negotiated rate, actual throughput, driver usability and shared resources are not established by presence alone.
10. Stop; no disassembly or firmware change is permitted. Use an official board diagram if safely identifiable, or the supplied paper topology and mark unknowns.
11. No, each demand is 3 GB/s against its own modeled 4 GB/s directional ceiling. Do not add opposite-direction traffic to a one-way bound. Shared memory, controller limits, other traffic and actual simultaneous capabilities may still matter.
12. Storage and network data can compete on shared paths before reaching host memory or GPU. Compute capacity does not establish I/O supply, software preprocessing, memory throughput or end-to-end performance. Map and verify each boundary before assigning a bottleneck.

## 16. Mastery gate and remediation

All M competencies must reach score 2 (independent, correct and explained). Score 0 if absent/incorrect, 1 if partial or guided, and 2 only with independent reasoning. Pending means not assessed. Never average away missing competence, unsafe actions or false evidence.

| Gate | Required independent evidence | Score |
|---|---|---|
| M1 — Roles | Correctly identify eight component roles, including distinction among board, chipset and SoC, plus controller, root complex and VRM explanations. | Pending |
| M2 — Two topologies | Draw PC and SoC diagrams; identify all required functional edges, shared path and separate power routes. | Pending |
| M3 — Two transaction paths | Trace direct RAM and chipset-connected device requests and return data; distinguish software dependency from physical link. | Pending |
| M4 — Shared path calculation | Reconstruct the 5 versus 4 GB/s worked case, explain upper bound and unknown allocation; solve a fresh case with correct units and direction. | Pending |
| M5 — Evidence and compatibility | Distinguish connector, wiring, protocol, capability and observed state; document at least two unknowns without invented hardware details. | Pending |
| Safety veto | Paper or authorized read-only observation; no prohibited actions. | Pending |
| Evidence-integrity veto | No synthetic example or published capability labeled as actual observation; corrections retained. | Pending |

If M1 or M2 is incomplete, redraw from a blank page using only a list of roles. If M3 is incomplete, mark request and data-return directions separately and identify the controller responsible at each edge. If M4 is incomplete, normalize units and solve the independent problem with a fresh shared path: a network device requests 2.5 GB/s, a storage device requests 1.75 GB/s, both traverse a modeled 3.5 GB/s one-way link. Correct independently before checking: 4.25 GB/s demand, 0.75 GB/s excess and at most 3.5 GB/s combined; individual outcomes unknown. If M5 is incomplete, replace unsupported statements with explicit UNKNOWN entries and explain how to establish the missing detail safely. If a veto fails, stop and remediate the relevant safety or evidence issue with paper-only work before reassessment.

Record your own explanation, both diagrams, formulas, inputs, assumptions, units, source IDs/version/section from the module source register, evidence labels, error corrections, score and revisit date in [learning-notes.md](learning-notes.md). Revisit in 1–3 days and before module 19. Do not mark the gate passed merely because you read this file.

## 17. Handoff to lesson 02

You now have a model of which components communicate and which connections can be shared. The next question is what information crosses a connection: an address, data, an operation, readiness or completion. Lesson 02 introduces the abstract address/data/control bus and explains how these logical categories differ from literal parallel wiring and modern packet-based links.

**Next file:** [02-address-data-and-control-buses.md](02-address-data-and-control-buses.md). Continue only after the required lesson 01 competencies are independently demonstrated. If that file has not yet been delivered, preserve the planned path without assuming the content exists.
