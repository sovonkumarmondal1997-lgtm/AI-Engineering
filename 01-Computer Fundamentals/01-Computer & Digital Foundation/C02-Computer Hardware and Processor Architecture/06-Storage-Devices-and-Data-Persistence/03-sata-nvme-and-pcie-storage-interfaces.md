# 03 — SATA, NVMe and PCIe Storage Interfaces

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C02-Computer Hardware and Processor Architecture/`  
**Module:** `06-Storage-Devices-and-Data-Persistence/`  
**Version:** 1.0 · Core lesson with explicitly marked awareness topics

## 1. Introduction: the road between a computer and its storage

Imagine that you have two SSDs. Both use NAND flash, both have an advertised capacity of 480 GB, and both store the same model file. One communicates over SATA and the other over PCI Express using NVMe. Their capacity describes how much data can be stored; it does not describe how quickly requests can reach the device or how quickly the controller can obtain data from the medium. The communication path has its own rules, limits and overhead.

A storage interface is the combination of communication arrangements that enables a host computer and a storage device to exchange requests, data and status. To reason about a particular device, identify its physical packaging, the link that carries information, the command architecture that expresses operations, and the medium that actually stores bytes. A faster link can remove a communication bottleneck without making the medium faster. A smaller connector is not automatically a faster one. A higher quoted transfer rate is not automatically a lower per-request latency.

This lesson builds on HDD mechanical access and NAND flash organization. You will learn to interpret SATA, AHCI, PCIe and NVMe accurately, calculate one-direction coded bandwidth ceilings, and compare real specifications without converting them into fabricated benchmarks. The goal is engineering reasoning, not selecting a product to purchase or changing your computer's configuration.

### 1.1 Learning objectives

After completing the lesson, independently:

- Draw and explain the host-to-storage command, data and completion path for a SATA device and a local PCIe/NVMe SSD.
- Classify SATA, AHCI, PCIe, NVMe, M.2 and 2.5-inch by their roles; explain how they cooperate rather than treating the names as six competing storage media.
- Explain signaling rates, transfer rates, line coding, lane count, link negotiation and directionality at the depth required for storage calculations.
- Derive the SATA 6 Gb/s ceiling and the PCIe Gen 3 and Gen 4 ceilings using correct decimal units and explicitly stated encoding assumptions.
- Compare the exact three manufacturer records from the module roadmap, distinguishing link ceilings, vendor-reported results and achieved workload results.
- Build a compatibility matrix that considers form, keying, physical length, electrical support, command architecture, lane count, generation, firmware, OS and thermal constraints; retain unknowns.
- Explain at least two bottleneck scenarios and why additional concurrency or a faster interface does not guarantee better application performance.

Core means explain and solve fresh examples without a provided solution. Awareness means explain purpose and limitations, not implement the protocol. Electrical signaling details, DMA, interrupts and bus topology belong to Module 07. Detailed storage drivers, OS I/O scheduling, networking, filesystems and performance instrumentation belong to later modules.

## 2. Prerequisite recall, notation and safety

Read the [module orientation](README.md), use [learning notes](learning-notes.md), and recall the [HDD](01-hdd-platters-seek-time-and-rotational-latency.md) and [SSD](02-ssd-nand-flash-pages-blocks-and-endurance.md) lessons. Module 02 supplied bit/byte and decimal/binary units; Module 04 supplied controller and instruction-execution intuition; Module 05 supplied latency, bandwidth and locality. No electronics laboratory or programming is required.

| Recall question (attempt before checking) | Your explanation |
|---|---|
| How many bits make one byte? | |
| How many bytes are in one MB and in one MiB? | |
| What does an HDD controller coordinate? | |
| Why can an SSD controller spend time finding, programming or relocating data? | |
| What is the difference between a per-request delay and bytes transferred per second? | |
| Is a cached file read necessarily a request that reached the storage device? | |

Check: 8; 1,000,000 B and 1,048,576 B; coordinates host commands and internal access, including mechanical positioning and error handling; NAND mapping, scheduling, program/erase asymmetry and other internal work matter; latency measures delay per request and throughput measures rate; no, RAM cache can satisfy a read. If you cannot explain a distinction, revisit the appropriate lesson first.

### 2.1 Notation

| Symbol or term | Meaning |
|---|---|
| b, B | bit, byte (8 bits) |
| Gb/s | decimal gigabits per second, 10^9 b/s |
| GB/s, MB/s | decimal gigabytes and megabytes per second, 10^9 and 10^6 B/s |
| GiB/s, MiB/s | binary gibibytes and mebibytes per second, 2^30 and 2^20 B/s |
| GT/s | decimal gigatransfers per second; not universally Gbit/s |
| r | raw SATA signaling rate in bit/s, or PCIe transfer rate in transfers/s per lane per direction as labeled |
| e | coding fraction, information bits divided by encoded bits, dimensionless |
| n | number of PCIe lanes (e.g., ×4 means four lanes) |
| B_link | modeled coded-link ceiling in B/s, before further overhead |
| D | transferred payload bytes at a stated boundary |
| T | elapsed time in seconds |
| R | completed operations per second, at a stated boundary |
| S | full request payload size in bytes, where constant |
| NRZ | non-return-to-zero binary signaling; in the Gen 3/4 model one bit per transfer |
| I/O | input/output, exchange of data or control with a device or subsystem |
| OS | operating system |

Decimal SI prefixes and binary prefixes are not interchangeable. A lowercase b is a bit, an uppercase B is a byte. A link rate is not a storage capacity. GT/s is a physical signaling quantity; for the Gen 3/4 NRZ example only, convert transfers to bits using one bit per transfer, then account for coding. Never extend this particular coding formula to all later generations.

### 2.2 Safety and evidence boundary

All work in this lesson is paper-only (track P) or reading authorized specifications. Do not open a computer, insert or remove an SSD, connect an adapter, change firmware or BIOS/UEFI settings, change controller modes, repartition, format, run raw device operations or install tools to obtain missing information. A motherboard manual is a specification, not permission to change the motherboard. If your platform has an already permitted read-only inventory, it may identify a reported bus type; it is not a required exercise and may not expose the negotiated speed. Follow [Labs/README.md](Labs/README.md) before any subsequent optional observation.

Use evidence labels M = manufacturer-reported, S = synthetic model input, D = derived expected result, O = actual permitted observation, U = unavailable/unverified. No O values are supplied here. Do not publish serial numbers, system identifiers, private paths or screenshots containing personal data. The paper route is sufficient for all topic mastery checks.

## 3. Fundamental architectural distinctions

A physical device such as an SSD contains a medium, electronics and packaging. The software wants to request operations, for example reading logical blocks. The request must be expressed in a format the device understands, and the information must be transmitted over a supported link. Packaging, communication and internal storage are distinct layers. Think of a letter: the envelope's shape, the delivery route and the language of the letter are different facts. That analogy helps classify names, but storage protocols are formal computer interfaces, not human language.

| Term | Primary role in this lesson | Not a synonym for |
|---|---|---|
| HDD | Magnetic recording device with mechanical positioning | SATA |
| SSD | Solid-state storage device; NAND flash in our examples | NVMe or M.2 |
| SATA | Serial storage interconnect with physical, link and protocol layers | A particular storage medium or form factor |
| AHCI | Standard software-facing host-controller interface for SATA | SATA cable, NAND or NVMe |
| PCIe | General-purpose serial interconnect with lanes | NVMe command architecture |
| NVMe | Storage command and controller architecture for nonvolatile storage, with defined transports | Physical connector or all PCIe devices |
| M.2 | Module form-factor and connector specification ecosystem | NVMe alone |
| 2.5-inch | Physical drive form-factor family | SATA alone |

A SATA HDD and SATA SSD can share a kind of host interface while having very different internal mechanisms. PCIe links carry traffic for many kinds of components, including GPUs and networking devices; a PCIe device need not be a storage device. A local NVMe SSD usually communicates across PCIe; NVMe also defines transports over fabrics, so NVMe does not mean a local slot in every deployment. M.2 can refer to storage or other kinds of modules; here we discuss only storage variants. A 2.5-inch storage device may implement SATA or a different interface, including certain PCIe/NVMe products. Physical measurements alone cannot establish compatibility.

### 3.1 Original roadmap diagram

The following diagram preserves the original roadmap representation. Interpret the SATA and PCIe branches as alternative conceptual host-to-device paths, not an exact electrical wiring plan. The SATA host adapter belongs between the driver and SATA device; the NVMe driver communicates with the NVMe controller through the PCIe path.

```text
Application -> OS storage stack -> driver
                      |                    |
                 SATA host adapter    PCIe link (lanes)
                      |                    |
                 SATA HDD/SSD          NVMe SSD controller
                      |                    |
                 media                 NAND media
```

### 3.2 A more explicit logical path

```text
                 HOST COMPUTER                            STORAGE DEVICE
Application -> OS storage stack -> SATA driver -> AHCI HBA -> SATA link -> SATA controller -> medium
                               \-> NVMe driver -> host PCIe path -> PCIe link -> NVMe controller -> NAND

Control:  host request / command -------------------------------> controller
Data:     read returns bytes; write supplies bytes, according to the operation
Status:   host receives completion / error <--------------------- controller
```

HBA means host bus adapter. The diagram abstracts system memory, PCIe root-complex details and other intermediate components; actual host designs vary. Logical arrows describe responsibility, not signal wire count. A cache above the device can satisfy a read without sending a new command along either link. Writes may be buffered. Completion at one boundary does not automatically mean power-loss durability; Topic 09 explains the persistence contract in detail.

### 3.3 Walk through a read request

1. A program asks the operating system to read part of a file. A filesystem and the OS storage stack determine what data is needed; the application does not choose a NAND page or a platter location.
2. If the bytes are already available in the OS cache, the request can finish without a device command. Otherwise the storage stack arranges one or more lower-level requests.
3. The storage driver and host controller path express a request using the appropriate command architecture. Its logical address and length describe the data sought, not a physical recording coordinate. The host prepares space for returned data.
4. The device-side controller accepts the command, interprets it, and coordinates the internal medium. An HDD may position a head; an SSD may translate logical addresses and schedule NAND operations. Either may use a device cache. Error detection and retries can add delay.
5. Data and completion status return through the supported transport. The driver and OS handle completion or error and make the requested result available to the program. The amount of work done at each boundary may differ; one file read need not equal one physical storage operation.

For a write, the data direction is predominantly host to device, but completion status still returns to the host. The same distinction between host request, controller execution and eventual persistence matters. There is no implication that the transport itself guarantees data survives a crash. Exact memory-transfer mechanisms and interrupts are deferred to Module 07; command queue details and measurement boundaries return in Topic 07 and the OS modules.

## 4. SATA and AHCI

### 4.1 SATA: serial communication for storage

Serial ATA (SATA) connects a host and a storage device using serial signaling and a defined protocol stack. The host uses storage commands and the link carries information in a structured way, including command exchanges, data, status and link management. A traditional cabled SATA drive has a data connection and a power connection; a compact module can receive both through its connector ecosystem. The data link is not the storage medium. HDD platters and SSD NAND can both be accessed behind a SATA interface.

In the conventional SATA 1.5, 3 and 6 Gb/s cases, the link uses 8b/10b coding. Eight information bits correspond to ten transmitted coded bits in the elementary coding model. The extra coding supports properties useful to reliable serial signaling. The lesson treats this as a mathematical factor, not as a circuit implementation. The coded information includes more than just an application's file bytes: link/protocol exchanges also consume time and bandwidth.

### 4.2 AHCI: how host software controls a SATA host adapter

AHCI stands for Advanced Host Controller Interface. It defines a software-facing interface for host controllers that communicate with SATA devices. It provides agreed control/status and command structures so host software can communicate with compatible controllers. The driver operates the controller; the controller communicates with the SATA device. AHCI is not the medium and does not replace the SATA physical link or the ATA storage commands. Other host-controller arrangements can exist; do not assume every SATA device is exposed through AHCI to every operating system.

Native Command Queuing (NCQ) is a SATA capability through which compatible devices and hosts can support multiple outstanding commands. A device may use scheduling to manage requests. On an HDD, ordering can help reduce mechanical movement in some cases. On an SSD, concurrency can help use internal parallelism. Neither NCQ nor AHCI guarantees low latency or a particular throughput. A queue limit in documentation is not the number of requests that a specific application currently has outstanding.

The path can be remembered as software -> host-controller interface -> host controller -> SATA link -> device controller -> medium. Do not switch SATA controller modes to demonstrate AHCI: a configuration change can prevent a working OS from booting. Only read about this distinction.

## 5. PCI Express, lanes and NVMe

### 5.1 PCIe is a general-purpose interconnect

PCI Express (PCIe) connects compatible devices to a host using serial point-to-point links. It provides standardized transport mechanisms used by many kinds of hardware. An NVMe SSD is one such endpoint, not the definition of PCIe. A link can be built from multiple lanes to increase its aggregate capacity. Each lane has transmit and receive paths, permitting traffic in opposite directions simultaneously (full duplex). Count one direction when estimating a read or write payload ceiling. Do not treat the sum of both directions as a one-way transfer rate.

```text
Conceptual PCIe x2 link (not a wiring or pinout diagram)
             lane 0 host TX ----------------------> device RX
 Host        lane 0 host RX <---------------------- device TX       Device
             lane 1 host TX ----------------------> device RX
             lane 1 host RX <---------------------- device TX

One-direction ceiling = 2 x single-lane one-direction ceiling
```

A generation specifies, among other properties, the nominal signaling rate and related signaling/coding rules. Gen 3 uses 8 GT/s per lane; Gen 4 uses 16 GT/s per lane; in these NRZ examples each transfer represents one coded bit and 128b/130b coding gives a factor of 128/130. ×1, ×2 and ×4 specify lane width, not the generation. A Gen 4 ×2 coded ceiling is the same as a Gen 3 ×4 ceiling in this simplified model because the doubled per-lane rate compensates for half the lanes. This says nothing about identical end-to-end workload behavior.

### 5.2 Link negotiation (awareness)

A PCIe device and host establish a working link using mutually supported capabilities and the available physical path. A device capable of Gen 4 ×4 may operate at Gen 3 ×4 or Gen 4 ×2 if the compatible host path limits it. Actual negotiation also depends on system layout, available lanes, firmware, signal quality and device compatibility. A stated slot maximum is not proof of a negotiated state. A slot can be disabled or share resources with another port. No assumption that the lesser advertised numbers always produce a working link: first establish protocol, physical and platform compatibility.

For paper examples we explicitly assume negotiation succeeds at the specified generation and width. In real troubleshooting, compare host and device documentation first; if negotiated state is not exposed by an authorized read-only route, record U. Do not change firmware settings or force a speed to test this lesson.

### 5.3 NVMe: storage-oriented command and controller architecture

Non-Volatile Memory Express (NVMe) defines standardized mechanisms for a host to communicate with controllers for nonvolatile storage. The NVM command set includes ordinary block read and write operations. The architecture also defines administrative operations and queues; transports define how the requests and responses travel. Local NVMe typically uses PCIe. NVMe over Fabrics (NVMe-oF) supports remote access through other transports, including TCP and RDMA (remote direct memory access, awareness only). A remote NVMe namespace is not evidence of a local PCIe Gen 4 ×4 link or local media latency.

In the local PCIe model, host software places commands into submission queues and the controller consumes them, transfers data as needed and writes entries into completion queues. The host observes completion entries and handles status. Submission means asking for work; completion means recording that an operation finished at that specified interface. Administration and I/O use designated queue mechanisms. Multiple I/O queues and outstanding operations can allow concurrent work across CPU cores and device resources, subject to actual supported configuration. For now, understand the roles, not memory layouts or register fields.

```text
Host memory / driver                          NVMe controller
+------------------+  commands over PCIe       +-------------------+
| Submission queue | ------------------------> | Consume / schedule|
+------------------+                           |   NAND channels   |
| Data buffers     | <-----------------------> | Transfer payload  |
+------------------+       data                |                   |
| Completion queue | <------------------------ | Completion status |
+------------------+                           +-------------------+
```

The arrows show information flow, not actual packet ordering. A driver may use notifications and a controller may access host memory directly; those mechanics are deferred. NVMe can be efficient at concurrent storage work, but actual latency and throughput depend on the entire system. A small single request may use only a fraction of a link's capacity. A queue can increase the amount of work being processed while also making some requests wait longer. A queued request count is not the same as bytes per second or a guarantee of parallel flash operations.

### 5.4 SATA/AHCI versus local PCIe/NVMe

| Dimension | Typical SATA/AHCI path | Typical local PCIe/NVMe path |
|---|---|---|
| Link | SATA | PCIe |
| Software-facing architecture | AHCI host-controller interface plus ATA commands | NVMe controller and command architecture |
| Medium | HDD or SSD | Typically SSD for our examples |
| Scaling example | SATA 6 Gb/s link | Gen 3 or Gen 4 ×n negotiated link |
| Concurrency | Compatible command queueing, such as NCQ | Submission and completion queues; can support multiple I/O queues |
| Form examples | 3.5-inch HDD, 2.5-inch SSD, M.2 SATA | M.2, U.2, add-in card and other PCIe/NVMe forms |
| Main caution | Faster media may approach link limit; HDD mechanics can dominate | Link, controller, flash, thermal, workload and host limits can all dominate |

The comparison is conceptual rather than an exhaustive command-set audit. Neither path implies a particular device capacity, reliability, write endurance, persistence contract or application latency. You will evaluate those independently in later topics.

## 6. Form factors and safe compatibility reasoning

A form factor describes dimensions, mechanical placement and associated connector arrangements. A 2.5-inch drive is not exactly 2.5 inches wide as a guarantee; the designation is a form-factor family and device thickness and mounting details matter. A 3.5-inch HDD likewise needs suitable space, mounting and power. M.2 storage modules use a compact edge connector and a retention arrangement. Common size codes include 2230 (22 mm wide, 30 mm long), 2242, 2260, 2280 (22 by 80 mm) and 22110 (22 by 110 mm). This is geometry, not speed.

M.2 SATA modules use SATA communication; M.2 PCIe/NVMe modules use PCIe and the NVMe architecture. Some host sockets support SATA only, others PCIe only, and some both. Connector keying refers to the placement of notches and corresponding socket structures. Common SSD key arrangements include B, M and B+M. Keying restricts physical mating and potential signal arrangements, but it is not sufficient to infer the actual protocol, negotiated generation or usable lanes. In particular, do not memorize a generation-independent MB/s value from a picture of an M-key or B-key connector. The actual device and host manuals establish electrical support, power and link width. Some compact systems have limited thickness, heatsink clearance or retention positions. A system that recognizes a drive as data storage may still not support booting from it.

```text
Schematic form comparison only (not to scale; no pinout)
  2.5-inch drive: [ enclosure with data/power connection ]
  M.2 2242:      [ module, 22 x 42 mm ]
  M.2 2280:      [ module, 22 x 80 mm ------------------ ]
  M.2 SATA 2280 and M.2 PCIe/NVMe 2280 can have the same length.
  Same length != guaranteed matching protocol or host support.
```

### 6.1 Compatibility investigation workflow

Start with the exact host model and revision, not a generic marketing family. Read the manufacturer's manual without exposing your machine identity. Locate the intended storage socket or bay, its supported device classes and lengths, its physical key and electrical options, the supported protocol(s), maximum generation and width, and any conditions involving shared ports. Then read the exact drive's model/capacity documentation for its supported interface, dimensions, keying where published, power and cooling requirements. Compare firmware/boot support and OS drivers as separate facts. Check restrictions and record unanswered questions. Do not assume a converter or adapter solves protocol mismatch; an adapter may only route signals or may contain a bridge with its own support and limitations. No adapter purchase or experiment is needed.

| Check | What a successful paper check means | What it does not prove |
|---|---|---|
| Size/retention/clearance | Device geometry fits supported bay or module position | Protocol compatibility |
| Key/connector | Correct physical interface arrangement | Electrically supported mode |
| Electrical/link support | Common SATA or PCIe transport documented | Correct software driver or boot support |
| PCIe generation and width | Shared supported rate and lanes identified | Negotiation actually succeeded at maximum |
| Firmware and OS | Device/boot mode and driver support documented | Real workload speed |
| Power/thermal | Power and cooling requirements addressed in documentation | Absence of throttling or failures |
| Shared resources | Manual conditions and conflicts identified | Current platform state if not inspected |

### 6.2 Synthetic compatibility matrix (S inputs, D conclusions)

Assume the following host descriptions and device claims are fictional and complete only for the specified rows. Where stated, assume key, size, power, OS and firmware match, and negotiation succeeds; do not generalize to actual systems.

| Case | Host documentation | Candidate device | Conclusion under stated facts |
|---|---|---|---|
| A | M.2 2280 SATA-only, key compatible | M.2 2280 PCIe/NVMe Gen 4 ×4 | No common storage link: incompatible in this model |
| B | M.2 2280 PCIe Gen 3 ×4, NVMe supported, all other checks pass | Gen 4 ×4 NVMe, supports Gen 3 | Can operate at Gen 3 ×4 by assumption; coded ceiling ≈3.938 GB/s |
| C | M.2 2280 PCIe Gen 4 ×2, NVMe supported, all checks pass | Gen 4 ×4 NVMe, supports ×2 | At Gen 4 ×2, ceiling ≈3.938 GB/s |
| D | M.2 2242-only placement | M.2 2280 SATA | Length mismatch even if link matches |
| E | M.2 socket present, no mode or length documented | M.2 2280 NVMe | U: insufficient evidence |
| F | 2.5-inch SATA 3 Gb/s host, compatible bay/power | SATA 6 Gb/s SSD supporting 3 Gb/s | If negotiated at 3 Gb/s, coded ceiling 300 MB/s |

Do not classify E as compatible or incompatible merely because of the connector. For B and C the arithmetic is conditional on successful negotiation; the exercise does not establish actual interoperability of products. In an actual procurement process, compatibility must be checked with manufacturer manuals before selecting hardware. The lesson stops at paper reasoning.

## 7. SATA coded-link bandwidth: derive it from first principles

Bandwidth is a rate; here it is the theoretical amount of coded information that can pass through a link in one second before further protocol overhead. Think of a road with a finite capacity for vehicles per second. Some vehicles represent control or framing rather than a user's payload, so the amount of useful cargo is smaller. A link can have spare capacity even if requests wait inside a device. We calculate a limit, not a speedometer reading.

For the SATA Revision 3.0 6 Gb/s signaling example:

1. Write the raw signaling rate in bits per second: `6 × 10^9 bit/s`.
2. Each group of 10 coded bits represents 8 information bits in the 8b/10b model. Multiply by `8/10 = 0.8`.
3. Information rate = `6 × 10^9 × 0.8 = 4.8 × 10^9 bit/s`.
4. Convert from bit/s to byte/s: divide by 8 bit/B.
5. `4.8 × 10^9 / 8 = 600,000,000 B/s = 600 MB/s = 0.6 GB/s`.
6. Binary conversion if required: `600,000,000 / 2^20 ≈ 572.205 MiB/s`.

The factor 8/10 accounts for coding, not all transport and command overhead. SATA commands, status, frames, link management and other communications consume part of that capacity. User data delivered through the link is not guaranteed to be 600 MB/s. The OS, controller and medium can reduce workload throughput further. A cache above the SATA boundary can produce a file-level rate greater than 600 MB/s without violating the link limit, because not all observed bytes crossed that link in the timed interval.

| SATA signaling case | Coding factor | Coded ceiling (decimal MB/s) |
|---|---|---:|
| 1.5 Gb/s | 8/10 | 150 |
| 3 Gb/s | 8/10 | 300 |
| 6 Gb/s | 8/10 | 600 |

To check your arithmetic, reverse the units: 600 MB/s × 8 = 4800 Mbit/s; divide by 0.8 = 6000 Mbit/s = 6 Gb/s. If you calculated 750 MB/s, you divided by 8 but forgot the encoding fraction. If you calculated 6 GB/s, you confused bits with bytes and skipped encoding. If you calculated 600 MiB/s, you changed unit systems without conversion.

## 8. PCIe Gen 3 and Gen 4 coded-link bandwidth

For these NRZ generations, use the following model. If `g` is the transfer rate in GT/s per lane per direction and `n` is the lane count, then

`B_link = g × 10^9 transfer/s/lane × 1 coded bit/transfer × (128/130) × n lanes / (8 bit/B)`.

The coding fraction `128/130 ≈ 0.984615` means 128 of every 130 bits in the simplified block-coding model represent information. This is not the fraction of the link always available for file payload; packets, headers, flow control, link management and other overhead remain. The result is one-direction coded byte capacity. A bit rate, transfer rate and byte rate must not be substituted for one another without the appropriate model.

### 8.1 Required worked example: PCIe Gen 4 ×4

- Generation: Gen 4, 16 GT/s per lane per direction, binary NRZ.
- Width: four lanes, all assumed negotiated at that rate.
- Raw aggregate in one direction: `16 × 10^9 × 4 = 64 × 10^9 coded bit/s`.
- Information bits before further overhead: `64 × 10^9 × 128/130 ≈ 63.015384615 × 10^9 bit/s`.
- Divide by 8: `7.8769230769 × 10^9 B/s`.
- Decimal result: approximately **7.877 GB/s = 7876.923 MB/s**.

Do not double this result to 15.754 GB/s and label it one-way read speed. Both directions at their coded ceilings would be an aggregate of twice the one-way amount, a different metric; real payload in either direction is smaller and interactions may limit simultaneous work.

### 8.2 Required worked example: PCIe Gen 3 ×4

Use the same coding fraction and four lanes, but `g = 8 GT/s`.

`8 × 10^9 × 128/130 × 4 / 8 = 3.9384615385 × 10^9 B/s ≈ 3.938 GB/s`.

The arithmetic uses exact intermediate values, then rounds only at the end. PCIe FAQ tables sometimes round a Gen 3 lane to 1 GB/s. That is acceptable as an approximate orientation figure, but the exercise requires the 128/130 factor. If you rounded to 1 before multiplying, 4 GB/s would be an approximation rather than the requested coded ceiling.

### 8.3 Lane-width variants

| Negotiated link | Per-lane GT/s | Coded GB/s per direction (rounded) |
|---|---:|---:|
| Gen 3 ×1 | 8 | 0.985 |
| Gen 3 ×2 | 8 | 1.969 |
| Gen 3 ×4 | 8 | 3.938 |
| Gen 4 ×1 | 16 | 1.969 |
| Gen 4 ×2 | 16 | 3.938 |
| Gen 4 ×4 | 16 | 7.877 |

Independent derivation of Gen 3 ×2: `8e9 × 128/130 × 2 / 8 = 1.969230769e9 B/s`. Halving lane count at the same generation halves the modeled ceiling. If a Gen 4 ×4-capable SSD runs at Gen 3 ×2, the coded ceiling is one quarter of its advertised maximum link configuration: `1.969230769/7.876923077 = 0.25`. The relative change in application throughput is unknown. It might be little if the link was not limiting. It might be large for a workload that was link-limited.

The mathematical assumptions in this section are explicitly Gen 3 and Gen 4. Newer PCIe generations may use different modulation, coding, error correction or packet formats. Do not automatically apply `128/130` and one bit per transfer to them. The detailed evolution of PCIe signaling and buses is deferred to Module 07.

## 9. Bandwidth ceilings, actual transfer and workload bottlenecks

The term throughput means completed data divided by elapsed time at a defined measurement boundary: `D/T`. A measured workload may be an application read, a filesystem operation or a device-level request. These are different boundaries. The link ceiling describes a rate bound on traffic through a particular link under our ideal coding model; it does not directly constrain every measurement made at a higher layer if data is served from cache or counted at a different interval.

For a long one-direction stream of bytes that really must traverse a device link and be delivered by the medium, a useful simplified model is:

`payload throughput <= min(link payload capability, device capability, host/workload supply rate)`.

This is a bottleneck upper-bound intuition, not a universal timing equation. Assumptions: consistent byte accounting, sustained interval, no compression or cached bytes counted at a different boundary, and no additional constraints omitted when making a specific prediction. A link's coded ceiling is itself only an upper bound on its payload capability. For write-heavy workloads, the available media rate may change as caches fill and garbage collection occurs. For small requests, command and per-request overhead and queueing may dominate rather than link rate. Thermal limits, shared resources, memory copies, CPU work and OS scheduling can influence throughput. No simple division by advertised bandwidth gives full request latency.

### 9.1 Synthetic transfer-only lower bounds

If 1 GB (1,000,000,000 B) must cross an otherwise ideal link at its coded ceiling, the transfer-only time `D/B_link` is at least `1/0.6 = 1.6667 s` for SATA 6 Gb/s and `1/7.8769230769 ≈ 0.126953125 s` for Gen 4 ×4. These are model lower bounds, not file-copy predictions. Real payload overhead makes the transfer slower, and the storage medium or host may add work. Conversely, a file read that does not traverse the link is not constrained by those bounds.

For a synthetic Gen 4 ×4 device with a same-direction workload rate of 3 GB/s, the ratio to the coded ceiling is `3/7.8769230769 × 100 ≈ 38.086%`. This does not prove malfunction or reveal physical utilization. A limited workload, controller, NAND, queue depth, OS, thermal behavior or other path constraints may explain the observed rate. In this exercise 3 GB/s is S, not an actual observation. Similarly an HDD rated for 220 MB/s outer-diameter sustained read is not expected to deliver 600 MB/s sustained media transfer merely because the SATA link supports that nominal ceiling.

### 9.2 IOPS is not a link rate

IOPS means completed input/output operations per second. Request size matters. At a fixed payload size `S` and consistent boundary, `byte rate = R × S` where R is completed operations/s. A purely hypothetical SATA ceiling divided by a 4 KiB request size gives `600,000,000 / 4096 = 146,484.375 requests/s` if there were no other overhead or limits. This is only an arithmetic upper bound for full requests whose bytes traverse the link in the specified direction; it is not an advertised or measured IOPS figure. For 64 KiB, the same division gives `9155.2734375 requests/s`. The bound changes with request size even though the link is the same. A drive may be limited by mechanical positioning, flash latency, queues or host overhead, and realistic protocol traffic is not included. Never divide a link rate by an unstated request size and call the result a device benchmark. Topic 07 develops proper measurement and queue-depth reasoning.

### 9.3 Bottleneck scenarios (all synthetic)

| Scenario | Stated assumptions | Correct interpretation |
|---|---|---|
| S1 | 6 Gb/s SATA; medium can supply 200 MB/s in the same sustained read stream | Medium may limit that stream to at most 200 MB/s; link upgrade alone does not make medium faster |
| S2 | Gen 4 ×4 SSD; assumed workload reads 3 GB/s at the device boundary | Below coded ceiling; cause unknown without evidence, not proof of defect |
| S3 | Gen 4 ×4 SSD compatible with and negotiated Gen 3 ×2 | Link ceiling becomes ≈1.969 GB/s; workload speedup/slowdown depends on all constraints |
| S4 | File reads returned from RAM at a rate above SATA ceiling | Application bytes need not cross SATA; boundary mismatch, not a physical contradiction |
| S5 | Fast storage supplies 4 GB/s, preprocessing consumes at most 1 GB/s sustained | With no overlap complications and same stream, preprocessing can be the bottleneck |

When a training job is slow, first ask whether it is waiting for data, performing CPU transformations, or computing on the accelerator. A higher link rate cannot fix a CPU-bound preprocessing pipeline. When checkpoint writes slow down, examine workload, size, burst versus sustained behavior and durability requirements before proposing a storage change. Such instrumentation is for later lessons; here formulate plausible hypotheses and state what evidence would be needed to distinguish them.

## 10. Capacity-specific manufacturer comparison (M)

The following values are the three comparison records prescribed by roadmap Section 6.2. They are published specifications, not measurements made in this lesson. The exact model/capacity and metric definition matter. A blank in a manufacturer's table or missing test condition must not be silently inferred from a similar model.

| Field | M-H: Seagate BarraCuda ST2000DMZ08 | M-S: Kingston DC600M 480 GB | M-N: Kingston DC2000B 480 GB |
|---|---|---|---|
| Advertised capacity (decimal) | 2 TB | 480 GB | 480 GB |
| Medium / form | HDD, 3.5-inch | TLC NAND, 2.5-inch | TLC NAND, M.2 2280 |
| Interface | SATA 6 Gb/s | SATA Rev. 3.0 6 Gb/s | PCIe Gen 4 ×4 NVMe |
| Reported sequential/maximum read | 220 MB/s maximum sustained outer-diameter read | 560 MB/s sequential read | 7000 MB/s sequential read |
| Reported sequential write | not listed here | 470 MB/s | 800 MB/s |
| Reported 4k steady-state read/write | not listed here | 94,000/41,000 IOPS (random) | 530,000/32,000 IOPS |
| Media-specific detail | 7200 RPM, 512e, SMR | 876 TBW; 1 DWPD/5 years | 350 TBW; 0.4 DWPD/5 years |
| PLP | not listed here | manufacturer reports hardware PLP | manufacturer reports hardware PLP |
| Source | [R02], DS17.1-2501US, p.3, 2 TB column | [R05], 480 GB row | [R06], 480 GB row |

Recall RPM (revolutions per minute), SMR (shingled magnetic recording), TLC (three bits per cell), TBW (terabytes written), DWPD (drive writes per day) and PLP (power-loss protection). The 512e label indicates 512 B logical sectors emulated over 4096 B physical sectors; Topic 04 formalizes that distinction. For this lesson focus on capacity, form factor, link and published read metric; the endurance fields reinforce Topic 02. The model and sources are retained for traceability, not a shopping recommendation. Source IDs refer to the roadmap reference register: R02, exact DS17.1-2501US p.3 2 TB model column; R05, DC600M 480 GB row; R06, DC2000B 480 GB row. When recording a source, include document revision or page title, exact variant, access date and the relevant measurement footnotes. The DC2000B row belongs to the 480 GB variant, not the 240 GB or 960 GB one. The DC600M row is not a DC600ME latency result. Do not combine its tail-latency figure with a different workload's IOPS. Preserve the manufacturer's `4k` label unless its exact byte definition is established. The SATA and PCIe maxima have different link conventions; the HDD maximum sustained outer-diameter read is not identical in test definition to SSD sequential read. Vendor test conditions, read/write mix, conditioning, request size, queue depth, hardware and other settings may differ. Actual device workload performance remains U until measured under approved conditions (not required in this lesson).

### 10.1 Derived read-ceiling ratios (D)

Use the coded-link ceiling matching the advertised maximum configuration, not an assumed negotiated link on your own computer.

| Record | Published read metric | Coded ceiling | Ratio of reported read to coded ceiling |
|---|---:|---:|---:|
| M-H | 220 MB/s | 600 MB/s | 220/600 ≈ 36.7% |
| M-S | 560 MB/s | 600 MB/s | 560/600 ≈ 93.3% |
| M-N | 7000 MB/s | 7876.923 MB/s | 7000/7876.923 ≈ 88.9% |

For M-N, multiply the Gen 4 ×4 result in GB/s by 1000 to express it in MB/s, so numerator and denominator have the same units. The ratios are dimensionless comparisons of figures, not utilization measurements. Do not subtract a ratio from 100% and call the remainder measured protocol overhead. The device medium and all test conditions are involved. Do not use 7000/560 = 12.5 to promise 12.5 times faster model loading; the advertised read metrics are from different products and the application may be constrained elsewhere. Do not assume a boot-oriented M.2 SSD is the correct active-write device just because the interface is fast. Topic 02 showed that the two equal-capacity SSDs have different rated-write budgets and workload conditions; those remain separate selection criteria.

### 10.2 Units and capacity check

The HDD's 2 TB advertised capacity means 2,000,000,000,000 B in decimal units, approximately 1862.645 GiB. Each 480 GB SSD means 480,000,000,000 B, approximately 447.035 GiB. Neither conversion gives filesystem free space, exact LBA count or physical NAND capacity. A link bandwidth tells you how fast information could flow, not how much information the device stores. Two devices of equal capacity can have different form factors, protocols, sustained performance, endurance and intended workloads.

## 11. Engineering relevance and trade-offs

An engineer evaluates the whole workload and storage path, not the fastest number on a product page. Sequential reads of a large dataset may benefit from a faster sustained path, provided CPU preprocessing, network and memory bandwidth are sufficient. Small reads for an index or a metadata service may instead be constrained by response time, caching and available request concurrency. A large checkpoint written to an SSD may need sustained write capability, free-space reserve, endurance and durability guarantees, not merely high advertised read bandwidth. Cold data archives may prioritize capacity, cost per byte, recoverable copies and acceptable retrieval time over the fastest local link. These are conditional design considerations, not universal cost or reliability rankings.

| Discipline | How the topic transfers | Deferred work |
|---|---|---|
| Software/backend engineering | Understand file operations and likely I/O bottlenecks | Async I/O, profiling, OS and runtime APIs |
| Data engineering | Distinguish scan throughput and small lookup latency | File formats, partitioned datasets, database engines |
| DevOps/SRE | Interpret device/interface constraints and avoid unsupported changes | Inventory automation, metrics and safe incident response |
| ML/MLOps | Reason about dataset staging, model load and checkpoint paths | Training pipeline measurement and artifact management |
| AI infrastructure | Account for shared host I/O paths, thermal and workload limits | PCIe topology, accelerator data movement, storage systems design |
| Cloud/distributed systems | Recognize logical disks and remote storage may hide physical transport | Networked storage, virtualization and distributed failure domains |

Cloud or virtual disks may expose a storage interface model that differs from the physical backing hardware. A cloud volume marketed with an NVMe interface does not necessarily reveal a particular physical NAND device, PCIe generation or latency. Network storage involves transport and remote server constraints. These deployment topics are revisited in Topic 11 and networking/cloud modules. For now distinguish observed interfaces from unverified backing details. No purchase, hardware modification or production provisioning belongs to this lesson.

## 12. Guided paper laboratory: trace, calculate, compare

Allow roughly one focused study session, adjusting to understanding. Tools: this lesson, pencil or local text editor, calculator/spreadsheet and optionally a browser for authorized manuals. All inputs are either supplied synthetic assumptions or published comparison records. You can complete the exercise without owning any of the devices. Read the safety contract in the Labs README; no optional observation script is required here.

1. Draw a host, OS, driver, interface, controller and medium. Annotate command, data and completion directions. Add a RAM cache before the device and draw a read that could end there. Explain which path is skipped on a hit.
2. Classify SATA, AHCI, PCIe, NVMe, M.2 and 2.5-inch. For each, write one thing it does not tell you about a device. Use your own language before referring to the table.
3. Calculate SATA 6 Gb/s, Gen 3 ×4 and Gen 4 ×4 ceilings using unit cancellation. Show intermediate information-bit rates and decimal byte rates. Independently check the last step by multiplying the result by eight and reversing the coding factor.
4. Calculate Gen 3 ×2 on paper. Explain why it equals Gen 4 ×1 in the model and why a device's ×4 capability alone does not establish a four-lane negotiated link.
5. Reconstruct the manufacturer comparison table from the supplied records or authorized source documentation. Keep exact capacities and metric labels, record source ID/model/version/access date, and retain U for unknowns. Compute the three read-ceiling ratios. Explain why each is not utilization.
6. Complete a compatibility worksheet for a fictional host with an M.2 2280 SATA-only socket and an NVMe SSD of the same length. Then change the host assumption to Gen 3 ×2 PCIe/NVMe and explicitly assume all remaining checks pass. Calculate the new conditional ceiling. Mark unknowns if using a real manual; never test by inserting hardware.
7. Explain two bottleneck hypotheses, one involving the HDD's published 220 MB/s read metric and one involving the synthetic 3 GB/s Gen 4 ×4 example. Identify missing evidence; a numerical ratio alone does not identify a cause.
8. Record your work in the learning journal. Preserve the original attempt and any correction. If a formula or unit is wrong, change the numbers and solve another paper example; no hardware test is needed to correct arithmetic.

### 12.1 Blank compatibility and calculation record

| Field | Learner entry |
|---|---|
| Date / attempt ID / evidence route | |
| Host manual alias, revision and relevant section (or S fixture) | |
| Device exact model/capacity or synthetic ID | |
| Form, key, length, thickness and retention evidence | |
| Electrical/link mode and protocol support | |
| Host and device generation / width, conditional negotiated link | |
| Firmware/boot, OS, power, thermal and shared-resource checks | |
| Unknowns, source IDs and evidence labels | |
| Raw rate, coding factor, information rate and bytes/s | |
| Independent arithmetic cross-check | |
| Compatibility decision and conditions | |
| Original error / correction / fresh retry | |

Expected guided reasoning: physical fit alone does not establish SATA versus PCIe compatibility; a documented SATA-only socket cannot communicate with a PCIe/NVMe-only module in the model. With compatible Gen 3 ×2 host/device and successful negotiation the ceiling is about 1.969 GB/s, not proof of actual speed. The three published read comparisons should give 36.7%, 93.3%, 88.9% respectively. All derived results are D; no observation fields have been filled. If you cannot reach the result independently, review Sections 6–10 before attempting the next assessment.

## 13. Independent practice (attempt before reading the solutions)

Use the stated assumptions and preserve intermediate units. All fresh numerical fixtures here are S, all answer calculations D. No real measurements are implied. Do not open hardware or run a benchmark to answer a paper exercise.

| ID | Question |
|---|---|
| P01 | Classify SATA, AHCI, PCIe, NVMe, M.2 and 2.5-inch. Give one valid combination of these terms for a device and its host path. |
| P02 | Explain why a SATA HDD and SATA SSD can have the same link yet different response times. |
| P03 | Compute the SATA 3 Gb/s coded ceiling in MB/s and MiB/s, with 8b/10b. |
| P04 | Compute Gen 3 ×2 one-direction coded GB/s and compare with Gen 4 ×1. Assume NRZ and 128b/130b. |
| P05 | Compute Gen 4 ×2 in MB/s; state why the value is equal to Gen 3 ×4 but not proof of equal workloads. |
| P06 | Compute the Gen 4 ×4 coded ceiling as GiB/s. Explain why a claimed one-direction ceiling of twice the GB/s figure is wrong. |
| P07 | A fictional Gen 4 ×4 SSD supporting Gen 3 ×2 negotiates that lower link. Compute the ratio of new to original coded capacity. Does this give its measured slowdown? |
| P08 | A 2 GB payload must traverse a Gen 3 ×4 link under the coded-ceiling model. Find the transfer-only lower bound in seconds. |
| P09 | A synthetic SATA device returns a sustained 450 MB/s stream at the same direction and boundary. Compute its rate-to-ceiling ratio and explain why it is not measured utilization. |
| P10 | A fictional host supports only SATA M.2 2280. A candidate is M.2 2280 NVMe PCIe. Explain the decision and how a separate U case differs. |
| P11 | Compute the ideal SATA 6 Gb/s request-rate upper bounds for 8 KiB and 32 KiB complete reads. State assumptions; explain why neither is device IOPS. |
| P12 | A long 1 GB/s data stream is consumed by CPU preprocessing at 0.4 GB/s. Upgrading the storage link increases its coded ceiling. Under a same-stream steady model, what can you conclude and what remains unknown? |

### 13.1 Worked solutions (check only after attempting)

**P01.** SATA is a storage interconnect; AHCI is a host-controller interface; PCIe is a general-purpose link; NVMe is a storage command/controller architecture; M.2 and 2.5-inch are physical form classifications (M.2 also defines connector arrangements). Example: M.2 PCIe/NVMe SSD. Another valid combination is a 2.5-inch SATA SSD accessed through an AHCI host controller. Neither combination alone identifies NAND type or actual throughput.

**P02.** SATA is the communication path, not the storage mechanism. HDD access can require head movement and platter rotation. SSD access involves controller and NAND processing without mechanical positioning. Caching, request order and workload can alter observed time. The common link limit does not establish equal service time or a universal ratio.

**P03.** `3e9 × 8/10 = 2.4e9 bit/s`; `/8 = 300,000,000 B/s = 300 MB/s`. Binary conversion `300,000,000/1,048,576 ≈286.102 MiB/s`. MB and MiB are not interchangeable.

**P04.** `8e9 ×128/130 ×2 /8 ≈1.969230769e9 B/s`, or about 1.969 GB/s. Gen 4 ×1: `16e9 ×128/130 ×1/8` gives the same number. Both are one direction before other overhead.

**P05.** `16e9 ×128/130 ×2/8 ≈3,938,461,538.46 B/s`; divide by 1e6 → about 3938.462 MB/s. Gen 3 ×4 has the same product of rate and width. Device processing, host topology and workload are independent.

**P06.** `7,876,923,076.923.../2^30 ≈7.336 GiB/s` (rounded). The independent reverse direction does not increase the one-direction ceiling. Summing both directions gives aggregate capacity, not read speed.

**P07.** New ceiling ≈1.969 GB/s; original ≈7.877 GB/s. Using unrounded values, ratio = `8×2/(16×4)=1/4`. The change in application performance is unknown: compare only same-boundary workloads and identify constraints.

**P08.** `D=2e9 B`. `T_min=2e9/(3.938461538...e9) =0.5078125 s`. This excludes all other overhead and applies only to bytes crossing that link.

**P09.** `450/600 =0.75 =75%`. A modeled or reported rate divided by a coding ceiling is not measured link occupancy. The link also handles nonpayload traffic; boundary, timing and device constraints matter.

**P10.** In the stated model the protocols/links do not match, even if both are M.2 2280. If the socket documentation merely said M.2 2280 and no electrical support, the result would be U, not a proven incompatibility. Consult exact documentation; do not insert a drive to find out.

**P11.** `8 KiB=8192 B`, `32 KiB=32768 B`. `600e6/8192=73,242.1875 requests/s`; `600e6/32768=18,310.546875 requests/s`. These assume all bytes cross the specified link, fixed full request size and ideal coded transfer with no additional overhead or constraints. They are link arithmetic, not actual completion rates.

**P12.** The simplified sustained same-stream rate is at most the slower of the stated capabilities, 0.4 GB/s if the preprocessing cap applies. A faster link alone cannot raise this cap. Actual overlap, buffering, cache, request ordering, CPU efficiency and other limits remain unknown. A valid answer identifies the boundary and does not predict an exact end-to-end speed from link capability.

## 14. Common misconceptions, correction and scope

| Misconception | Correction / verification habit |
|---|---|
| NVMe means M.2 | NVMe is command/controller architecture; M.2 is form/connector ecosystem. Classify the layers first. |
| SATA means HDD | SATA also supports SSDs; medium is separate from interconnect. |
| AHCI is a cable | It is a software-facing host-controller interface. |
| PCIe is only for SSDs | It is general-purpose I/O; GPUs and other devices also use it. |
| M-key guarantees a specific MB/s | Keying constrains physical/electrical arrangements; generation, lanes and support need documentation. |
| 6 Gb/s = 6 GB/s | Convert bit/s to B/s and account for 8b/10b: 600 MB/s before other overhead. |
| GT/s is always GB/s | Transfers and bytes are distinct; modulation and coding assumptions must be explicit. |
| ×4 and Gen 4 are the same | Width and generation are different parameters. |
| Add transmit and receive to estimate reading speed | Use the one-direction ceiling for a one-direction stream. |
| Quoted read rate equals measured utilization | Compare units and conditions; a ratio of advertised quantities is not a measurement. |
| More queues guarantees lower latency | Concurrency can increase rate or waiting; workload, resources and scheduling matter. |
| Faster link guarantees faster application | The medium, controller, cache, software or host may dominate. |
| Change BIOS to resolve a paper uncertainty | Do not change firmware or system settings in this module. Record U and seek authorized advice if needed. |
| Remote NVMe means local PCIe | NVMe supports other transports; remote path properties must be established separately. |

When a calculation seems too high, recheck raw signaling units, lane count, coding, division by eight and decimal versus binary conversion. Recompute the answer by reversing the calculation. When a compatibility conclusion seems unclear, isolate the missing layer rather than replacing it with an assumption. When comparing a file observation with a device specification, state the measurement boundary and whether the same bytes crossed the link. Never run a new benchmark to resolve a mathematical discrepancy in this lesson. Keep your original wrong attempt, corrected calculation and fresh retry in your notes.

## 15. Mastery assessment — fresh, independent reasoning

Close the answer section before starting. Score each of the three roadmap-required core categories separately. The 0–2 scoring standard is: 0 not demonstrated/incorrect, 1 guided or partial, 2 independent and correct with explanation. All three categories must reach 2; an aggregate cannot hide a gap. This check is not a production certification or hardware validation. The safety and evidence vetoes still apply.

### 15.1 Assessment tasks (no answer lookup until done)

**M1 — Classify six terms:** Write the primary role of SATA, AHCI, PCIe, NVMe, M.2 and 2.5-inch. Then describe a SATA and an NVMe host-to-device path and explain why an M.2 connector alone does not determine the supported link. A score of 2 requires all six correctly classified and the layer distinction independently explained.

**M2 — Two fresh ceilings:** (a) A compatible negotiated Gen 3 ×8 link at 8 GT/s per lane; (b) a compatible negotiated Gen 4 ×8 link at 16 GT/s per lane. Both use NRZ and 128b/130b. Compute one-direction B/s and GB/s for both. Show all conversions and verify the lane multiplication. A score of 2 requires both correct, including pre-overhead and one-direction assumptions.

**M3 — Two fresh bottleneck scenarios:** (a) A fictional 6 Gb/s SATA link and uncached medium supplying 180 MB/s sustained in the same read stream. Is the SATA coded ceiling the demonstrated limiting resource? State the modeled bound and unknowns. (b) A synthetic Gen 4 ×4-capable NVMe SSD operates at Gen 4 ×1 with all compatibility conditions satisfied. The hypothetical device workload requires 3 GB/s of full bytes crossing the link in one direction continuously; explain whether this fits the link ceiling and why that does not predict exact observed throughput. In both cases distinguish a model from a measurement. A score of 2 requires both explanations and no unqualified claim of actual behavior.

### 15.2 Reference expectations (after independent attempt)

M1: classification and layer reasoning as in Section 3. AHCI is not the ATA command set; PCIe is not NVMe; form and protocol are separate. M2a: `8e9 ×128/130 ×8/8≈7.876923077e9 B/s≈7.877 GB/s`. M2b: `16e9 ×128/130 ×8/8≈15.753846154e9 B/s≈15.754 GB/s`. Both are one direction; the second is twice the first because the negotiated lane counts match. M3a: at most 180 MB/s in the simple same-stream model; the medium cap is lower than the 600 MB/s coded ceiling, but further host or protocol limits and actual performance are unknown. M3b: Gen 4 ×1 ≈1.969 GB/s coded ceiling, below the 3 GB/s requirement. For a sustained same-direction stream actually traversing the link, the requirement cannot be met as stated. Actual payload capacity is lower; cache or different measurement boundaries would describe a different case.

| Mastery criterion | Score 0–2 | Evidence / correction / retry date |
|---|---|---|
| M1: Six terms and layer distinctions | | |
| M2: Two fresh ceilings with assumptions | | |
| M3: Two independent bottleneck explanations | | |
| Safety veto clear/pending/failed (separate) | | |
| Evidence veto clear/pending/failed (separate) | | |

Do not mark a score of 2 if you copied the reference expectation. If answers were viewed before the attempt, select new values from the defined SATA signaling cases and Gen 3/4 lane widths, derive ceilings independently and use a fresh workload cap and compatibility scenario. A mentor or calculator can verify your numeric work, but you must explain the layers and assumptions yourself. If a safety boundary is violated, stop practical activity and remediate on paper. False evidence invalidates mastery until corrected with a new honest report. Record the final decision only after demonstrated competency.

## 16. Summary and next topic

SATA, AHCI, PCIe, NVMe and physical form factors solve different parts of the host-to-storage communication problem. SATA 6 Gb/s has a modeled 600 MB/s coded ceiling, Gen 3 ×4 about 3.938 GB/s, and Gen 4 ×4 about 7.877 GB/s, all before further overhead and with direction and coding assumptions stated. Lane width and generation are distinct. A compatible physical shape is insufficient to prove protocol compatibility. Compare vendor read values as specifications, not measurements, and distinguish sustained workload constraints from link ceilings. The storage controller, medium, software, caching and concurrency affect real performance.

Update the Topic 03 learning-note row with your own explanation, diagram, calculation, source/fixture ID, correction and evidence type. Revisit after 1–3 days with a new calculation. The next topic is [04-storage-blocks-sectors-and-logical-block-addresses.md](04-storage-blocks-sectors-and-logical-block-addresses.md). It formalizes the logical address and block-size concepts used in the host request path. Continue only after the topic's core mastery criteria are independently satisfied.
