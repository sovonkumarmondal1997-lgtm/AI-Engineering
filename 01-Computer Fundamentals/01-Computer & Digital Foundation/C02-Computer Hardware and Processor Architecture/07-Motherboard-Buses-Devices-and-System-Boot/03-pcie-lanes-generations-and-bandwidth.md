# 03 — PCIe Lanes, Generations and Bandwidth

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/` (Stage 0)  
**Category:** `C02-Computer Hardware and Processor Architecture/`  
**Module:** `07-Motherboard-Buses-Devices-and-System-Boot/`  
**Document:** `03-pcie-lanes-generations-and-bandwidth.md`  
**Version:** 1.0

## 1. Introduction: why high-speed devices need interconnects

A processor can execute billions of operations while a graphics processing unit (GPU) can process many data elements in parallel. Neither is useful in isolation. A GPU needs commands and data, an SSD needs requests for stored blocks, and a network adapter needs to exchange packets with system memory. These devices need a communication mechanism that provides sufficient capacity, predictable operation and a way to identify and deliver requests. Peripheral Component Interconnect Express (PCI Express or PCIe) is one such mechanism. It is widely used for discrete GPUs, NVMe (Non-Volatile Memory Express) SSDs and network interface cards (NICs).

PCIe is a **high-speed, serial, packet-based, point-to-point interconnect**. It is not the old shared parallel PCI bus. A point-to-point link connects two ports; a hierarchy of ports and switches can connect multiple devices. The link transmits information through lanes. A link's generation specifies a family of protocol and signaling capabilities; its width specifies how many lanes participate. Together with the encoding mechanism, those facts let us estimate a directional bandwidth ceiling. They do not determine the throughput of an entire application.

The engineering motivation is not to memorize a table of generations. It is to reason about a specific path: what is moving, from where to where, how much, through which links, and with what constraints? This method will later help distinguish a GPU compute bottleneck from a host-to-device transfer bottleneck, a storage device's own performance limit from its interface ceiling, and a shared switch uplink from a dedicated link.

In this lesson, every hypothetical rate, device and topology is a synthetic specification (SYN) and every derived value is CALC. No example is a benchmark or a claim about your computer. You will calculate PCIe Gen 1–5 conventional non-FLIT line ceilings, then learn why PCIe Gen 6/7 must be treated separately.

## 2. Prerequisites, outcomes and scope

| Prior learning | Recall before starting |
|---|---|
| Module 00 | Safe learning environment, evidence classes, 0/1/2 mastery scale. |
| Modules 01–02 | Devices, CPU/GPU, RAM, bits, bytes, fractions, decimal and binary prefixes. |
| Modules 03–04 | Signals, clock, registers, load/store requests; clock rate is not a data rate. |
| Module 05 | Memory hierarchy, latency, bandwidth, shared memory resources. |
| Module 06 | Storage controller, NVMe versus SATA, interface versus media performance. |
| Lesson 01 | Root complex, root port, chipset, direct connections and shared links. |
| Lesson 02 | Address/data/control information, parallel and serial links, request/response and arbitration. |

### 2.1 Readiness diagnostic

Attempt these without notes: (a) convert 32 Gbit/s to GB/s before overhead; (b) convert 1 GiB to bytes; (c) compute 80% of 10; (d) identify the shared link in a diagram of two devices connected through a chipset; (e) explain the difference between a connector and a protocol. Check: (a) 4 GB/s; (b) 1,073,741,824 B; (c) 8; (d) the common upstream connection, not necessarily the device-specific links; (e) the connector is physical, the protocol specifies communication rules. If you need assistance, revisit the corresponding lesson and solve another example before attempting the mathematical exercises.

### 2.2 Learning outcomes

By the end, independently:

1. Draw a root port, endpoint and one or more bidirectional lanes, explaining TX and RX.
2. Distinguish physical connector size, electrical lane availability, device maximum capability, port maximum capability and negotiated state.
3. Interpret the Gen 1–5 rate table and derive the encoding-adjusted directional ceiling using exact fractions and correct units.
4. Compare generations and link widths, compute ideal transfer-time lower bounds, and distinguish GB/s from GiB/s.
5. Explain link training, packet overhead, at least three additional limits on useful throughput, and shared path contention.
6. Explain qualitatively how Gen 6/7 differ; correctly interpret the advertised aggregate x16 figures without applying the earlier formula.
7. Safely interpret a supplied specification or existing redacted inventory, recording missing observations as UNKNOWN.

| Depth | Topic | Completion expectation |
|---|---|---|
| M — master now | Lanes, width, generation, direction, Gen 1–5 calculation, negotiated limits, shared bottlenecks | Explain, draw, calculate and verify independently. |
| I — introductory | Packet layers, switches, retimers, link training, lane sharing, Gen 6/7 | Explain purpose and limitation; no detailed protocol design. |
| D — defer | Link Training and Status State Machine (LTSSM), PHY electrical design, detailed FLIT payload efficiency, signal integrity analysis, configuration registers | Know these exist; not required for mastery. |

### 2.3 Safety and evidence boundary

All link calculations and diagrams are paper-only. You do not need to purchase or install a GPU, SSD, adapter, retimer or software. Do not open the computer, touch energized parts, insert/remove cards, connect unfamiliar peripherals, force a link speed or width, change lane bifurcation, edit firmware/UEFI settings, run a benchmark or stress test, reboot, change drivers, access arbitrary device registers or use privileged commands. No firmware, power, cooling or security changes. The complete safety rules are in [README.md](README.md). Optional observation may use existing authorized utilities only; no elevation or new installations. One inventory pass and at most one repeat per tool, under two minutes per attempt and under fifteen minutes in total for optional live work; stop on a permission error, warning, abnormal heat, smell, noise or instability. Keep small sanitized notes in your existing learning workspace (suggested total under 5 MiB). Do not export full reports or record serial numbers, unique device paths, credentials, identifiers, personal or network details. If information is absent, use the supplied paper case without penalty.

Use **SYN** for supplied fictional specifications, **CALC** for derivations, **VENDOR** for a published model-specific specification, **DOC** for reference-supported mechanisms, **OBS** for your actual permitted observation, and **UNKNOWN** for unverified facts. A VENDOR maximum does not become an OBS negotiated link. All answers in this file are SYN/CALC/DOC, not personal measurements.

## 3. PCIe architecture from first principles

### 3.1 Root complex, root port, endpoint and link

A root complex is host-side logic connecting the processor/memory subsystem to the PCIe hierarchy. A root port is a port through which that hierarchy is reached. An endpoint is a device function or set of functions that participates in transactions, for example a GPU or NVMe controller. A switch provides upstream and downstream ports so multiple endpoints can communicate with the hierarchy. This is a logical model, not a rule that all logic lives inside a single chip. In a modern system some ports may be processor-direct and others supplied by a chipset. The same roles may be integrated into an SoC (system on a chip).

A **link** is the connection between two compatible ports, not the entire path from an application to a device. If an SSD is connected downstream of a switch, its device-to-switch link and the switch-to-root link have their own negotiated parameters. A fast device link does not remove a slower upstream link. Some platforms support peer-to-peer device communication without staging data in host memory, but topology, platform support, isolation rules and software determine the actual route. Do not assume every device-to-device request traverses a CPU core, or that all devices can communicate directly.

```text
Illustrative hierarchy (SYN; not a board schematic)
[CPU / RAM subsystem]
        |
[root complex]
   | root port A                    | root port B
   | direct link                    | shared upstream link
[GPU endpoint]                     [PCIe switch]
                                  /              \
                       downstream link     downstream link
                         [NVMe SSD]             [NIC]
```

The lines represent separate logical links. The shared switch uplink may constrain aggregate traffic from the SSD and NIC to the host in a given direction. The GPU on port A does not use that uplink in this model, but it may share memory resources. The root complex is not the same as the root port, and a switch is not an application-level router or a USB hub. A retimer, introduced later in this lesson, serves a different purpose from a switch.

### 3.2 What travels across PCIe?

Lesson 02 distinguished address, data and control information. In PCIe, requests and responses carry metadata and sometimes data in packets, rather than sending a separate physical parallel address bus and data bus across the slot. For example, a driver can arrange a request to a device register. Host-side logic forms a suitable transaction. The address or routing information identifies where the request is destined; the operation identifies its kind; a write may carry the value to be written. A read may return data in a completion packet. A device may also initiate transactions, such as a DMA memory write (Direct Memory Access, covered in lesson 07). CPU instruction execution and link packet transmission are different levels of the system. A CPU load/store is not itself a PCIe packet.

PCIe separates transaction semantics, reliable link communication and physical transmission. At introductory depth, think of the transaction layer as expressing requests and completions; the data link layer as supporting communication reliability and link-related management; and the physical layer as converting information to signaling on the link. Exact framing, reliability and flow-control details depend on the operating mode. This model is sufficient to explain why a line-rate calculation alone does not give application throughput. A posted write may not have a transaction-layer completion, and an accepted request need not mean a device's operation has completed. The MMIO and DMA lessons will examine these distinctions using synthetic state traces.

```text
Software operation (driver / runtime)
                |
     transaction request / completion
                |
      link communication mechanisms
                |
      physical signaling on lanes
                |
     corresponding layers at peer port
                |
       endpoint controller / function
```

This is a conceptual stack, not an exact packet format. Packet headers and control information are useful protocol information but are not all bytes of the application payload.

## 4. Lanes, links, generation and direction

### 4.1 A lane has two directions

A PCIe lane has a transmit path (TX) and a receive path (RX), each implemented as a differential signal pair. A differential pair uses two conductors as a single signaling path; it does not provide two independent payload channels. In the ordinary lane abstraction there are therefore two differential pairs, one in each direction. A link combines lanes to move more information per unit time. PCIe is serial on each lane, even when multiple lanes work together. Lane count is not a count of parallel data bits per CPU clock, nor a count of connector pins.

The original roadmap lane diagram:

```text
Root port                         Endpoint (GPU / NVMe)
    TX lane 0 =====================> RX lane 0
    RX lane 0 <===================== TX lane 0
    TX lane 1 =====================> RX lane 1
    RX lane 1 <===================== TX lane 1
    ... xN lanes operate together ...
```

The arrow from root TX to endpoint RX denotes one transmission direction. The reverse arrow denotes the other. Each direction has its own signaling path; this supports full-duplex traffic. A four-lane link (x4) has four transmit paths and four receive paths, not eight lanes. An x16 link has sixteen lanes, not thirty-two, and the directional capacity is calculated using sixteen. A separate aggregate rate may be quoted for both directions combined. Full-duplex does not guarantee that application traffic achieves the two theoretical maxima simultaneously: controllers, memory and response traffic may constrain it.

### 4.2 Width versus generation

| Term | Meaning | Example |
|---|---|---|
| Link width | Number of lanes in a link | x4 means four lanes. |
| Generation | Signaling/protocol capability at a generation's rate | Gen 4 nominal rate is 16 GT/s per lane. |
| Connector | Physical interface or form factor | A full-length x16-style slot. |
| Electrical wiring | Number of usable lanes wired for a port or slot in a given configuration | An x16-sized slot may be wired for x8 or x4. |
| Maximum supported link | Capability of a port or device | Endpoint rated Gen 4 x16. |
| Negotiated link | Operating speed and width established on a particular link at a particular time | Report explicitly shows Gen 3 x8. |
| Application throughput | Useful bytes delivered per unit time at a specified boundary | A hypothetical 6 GB/s host-to-device data rate. |

Common desktop link widths include x1, x4, x8 and x16. x2 is also possible and other link widths exist in specifications; the calculation uses the actual width. A wider connector does not establish electrical wiring, and multiple connectors do not establish the total usable simultaneous lane allocation. A GPU with a physical x16 edge connector may be electrically narrower. An NVMe SSD may use four PCIe lanes, but not all M.2 sockets provide that wiring or even PCIe; M.2 describes a form factor and connector family, not a guarantee of NVMe. Likewise, U.2 or other form factors have platform-specific requirements. Use exact model documentation; compatibility involves electrical support, firmware, power, physical fit and software, not generation alone.

### 4.3 Negotiation and link training

When a compatible link is established, hardware identifies a partner, establishes usable lanes and configures a supported operating rate. Link training coordinates communication parameters so the link can function. Its detailed state machine is beyond this lesson. Width and speed may be affected by the endpoint, the root/downstream port, board wiring, intervening components, the firmware configuration and signal quality. Some hardware can change operating speed or width in supported circumstances. A status snapshot may not represent sustained operation under a workload. A link may fail to establish rather than merely select a slower speed; do not assume universal interoperability.

A cautious interpretation sequence is:

1. Identify both ports on the specific link and its route.
2. Record the advertised maximum generation and width of each side; separately record actual board wiring for the selected configuration if documented.
3. Establish an upper bound on compatible configurations from those constraints. This is a provisional capability bound, not a guarantee of negotiation.
4. If a reliable authorized report explicitly gives current speed and width, label it as a snapshot, record conditions and use it for the calculation. Otherwise write UNKNOWN and calculate a clearly labeled hypothetical bound only.
5. Check other links along the actual path and shared resources. Do not diagnose a fault just because a snapshot is below the advertised maximum.

Example: an endpoint maximum Gen 4 x16 and a host path supporting Gen 3 x8 cannot yield a Gen 4 x16 operating link on that path. If a synthetic report explicitly establishes Gen 3 x8, calculate using Gen 3 x8. If the report does not establish speed and width, say the actual state is UNKNOWN, even if Gen 3 x8 is a plausible upper configuration. Backward compatibility at the protocol level does not remove the need to check the exact slot, power and platform support.

### 4.4 Lane sharing, switches and retimers (introductory)

A host has a finite number of usable lanes and board routing resources. Some platforms can split one wider port into multiple narrower independent links (bifurcation) if their hardware and firmware support it. A board may share lane resources between slots and storage sockets, so populating one socket can affect availability elsewhere. A switch can expose more downstream connectivity than is present on its upstream link; this does not create additional upstream bandwidth. A retimer helps recover and retransmit high-speed signaling across a channel; it is not a switch that provides extra endpoint ports or makes a link's capacity unlimited. These are concepts for reading documentation, not instructions to alter configuration.

Consider a hypothetical x16 lane allocation split into x8+x8. For the same generation and encoding, two x8 links each have half the directional line ceiling of x16. If the paths and demand differ, actual performance need not be half. A board-specific manual must establish whether that split is supported, what other resources are shared and which device is attached to which port. A PCIe enumeration tree may describe logical parent-child relationships; it does not establish all hidden board wiring, configured lane counts or upstream capacity.

## 5. Mathematical foundations: rates, units and encoding

### 5.1 Units and the rate hierarchy

| Symbol or unit | Meaning |
|---|---|
| b, B | bit, byte; 1 B = 8 b |
| Gbit/s | decimal billions of bits per second |
| GT/s | billions of transfers per second, per lane here; use the PCIe generation's rate convention |
| GB/s | decimal billions of bytes per second; 1 GB = 10^9 B |
| MB/s | decimal millions of bytes per second; 1 GB/s = 1000 MB/s |
| GiB/s | binary gibibytes per second; 1 GiB = 2^30 B |
| n | number of active lanes in the negotiated link |
| e | encoding efficiency as a fraction, dimensionless |
| R | nominal PCIe rate per lane in GT/s |

A signaling rate refers to the physical data-transfer convention, not the CPU's clock frequency. For conventional Gen 1–5 binary signaling (NRZ, non-return-to-zero), a nominal GT/s corresponds to the raw bit-rate magnitude in Gbit/s per lane. This relationship must not be blindly extended to multilevel signaling. A byte is eight bits, but dividing a raw rate by eight still does not account for line encoding or protocol overhead. Distinguish these stages:

```text
Nominal transfer rate per lane
    -> raw line bit-rate convention (Gen 1–5 binary signaling)
    -> remove line encoding overhead
    -> multiply by lane count, convert bits to bytes
    -> directional encoding-adjusted line ceiling
    -> account for packet/framing/control/idle/retries and other resources
    -> useful payload rate at the chosen boundary (if actually measured)
```

The encoding-adjusted ceiling is a theoretical quantity, not a benchmark and not necessarily the same as a manufacturer's rounded raw aggregate figure. GB/s and GiB/s are not interchangeable. Convert decimal GB/s to GiB/s by multiplying by 1,000,000,000 / 1,073,741,824, approximately 0.931323. For the reverse, multiply GiB/s by 1.073741824. Always write the unit and whether the rate is directional or aggregate.

### 5.2 Why line encoding consumes capacity

A serial link must allow the receiver to interpret the transmitted stream reliably. Line encoding introduces structure in the stream to assist physical/protocol requirements, which can consume some of the transmitted bits. PCIe Gen 1 and Gen 2 use 8b/10b encoding: for the purposes of the ceiling, eight information bits correspond to ten transmitted bits. Efficiency is 8/10 = 0.8 (80%); the remaining 20% of the transmitted bits are encoding overhead in this ratio. This does not mean that every 8-bit application byte independently becomes a complete ten-bit application packet. Control symbols and higher layers have additional overhead.

PCIe Gen 3, Gen 4 and Gen 5 in conventional non-FLIT operation use 128b/130b encoding. The ratio is 128/130 = 64/65, approximately 0.984615 (98.4615%); two of 130 transmitted bits represent the additional encoding fraction, about 1.5385%. Again, the 128 information bits are not all necessarily application data. Scrambling, block handling and framing details are beyond the present calculation. Do not subtract 2/128 when describing the fraction of transmitted bits; the denominator is 130.

The improved ratio explains why Gen 3's 8 GT/s can nearly double Gen 2's effective line ceiling despite its nominal rate increasing by only 60%. The exact ratio for the same lane count is (8 × 128/130)/(5 × 8/10) = 128/65 ≈ 1.969231. The word "double" is a convenient approximate generational description; use exact fractions for calculations.

### 5.3 Derive the Gen 1–5 one-way ceiling

Assumptions: conventional non-FLIT mode, binary signaling at the stated nominal rate, n active lanes, all lanes at the same rate, direction fixed, no additional packet/framing/flow-control/idle/retry or system overhead included. Define B as the encoding-adjusted line ceiling in decimal GB/s. Multiplying R by e yields the effective information-bit rate in Gbit/s per lane in this model. Multiply by n to get total directional Gbit/s. Divide by 8 bits per byte to obtain GB/s:

$$
B=\frac{R\times e\times n}{8}\quad\text{GB/s}
$$

For example, 5 GT/s on one Gen 2 lane × 8/10 = 4 Gbit/s; 4/8 = 0.5 GB/s. For four lanes multiply by four = 2 GB/s. The formula uses **one direction**. If an identical ceiling applies in both directions, the sum of the two directional ceilings is 2B, but this is not the time-saving factor for transferring one payload in one direction. An application sending data in one direction must still respect that direction's capacity.

The original roadmap reference table (one-way decimal GB/s, rounding only at the end):

| Generation | R, GT/s/lane | Line encoding | One-way GB/s per lane (approx.) | x4 | x8 | x16 |
|---|---:|---|---:|---:|---:|---:|
| 1 | 2.5 | 8b/10b | 0.250 | 1.000 | 2.000 | 4.000 |
| 2 | 5 | 8b/10b | 0.500 | 2.000 | 4.000 | 8.000 |
| 3 | 8 | 128b/130b | 0.985 | 3.938 | 7.877 | 15.754 |
| 4 | 16 | 128b/130b | 1.969 | 7.877 | 15.754 | 31.508 |
| 5 | 32 | 128b/130b | 3.938 | 15.754 | 31.508 | 63.015 |

The table excludes higher-layer overhead; the values are computed, not empirical. Use R and e rather than multiplying the rounded x1 value. For example, multiplying rounded Gen 4 x1 (1.969) by sixteen gives 31.504, whereas the correctly rounded value from the exact fraction is 31.508. The difference is small but illustrates why intermediate rounding accumulates. Round to three decimal places at the end; the required assessment tolerance is 0.005 GB/s from the exact value for such rounded results. Unit/direction mistakes do not qualify for tolerance.

### 5.4 Lower bounds for transfer time and achieved fraction

If S is a decimal payload size in GB and all S must traverse one directional link whose ceiling is B GB/s, the transfer duration t is bounded by:

$$
t\ge\frac{S}{B}\quad\text{seconds},\qquad B>0
$$

The units cancel GB, leaving seconds. This is an ideal lower bound under the stated path, payload and interval assumptions. An actual transfer has additional costs. For a binary payload, express both S and B in compatible units: a 1 GiB payload is 1.073741824 GB, not 1 GB. If no link is active, do not divide by zero; the transfer cannot complete along that path under the model.

If a reported useful rate A is comparable to B (same direction, interval, units, actual bytes traversing the link, and accounting boundary), the achieved fraction relative to that ceiling is:

$$
u=\frac{A}{B}\times100\%.
$$

This fraction is not the encoding efficiency e, nor a hardware specification. If A exceeds B, inspect the measurement definition, actual negotiated state, caching/compression and route before concluding that an impossible rate was achieved. A file-copy tool can count logical bytes, an application can reuse cached data and a transfer can traverse multiple independent links. The simple ceiling is only applicable if the counted bytes truly cross the single modeled link in the stated interval.

## 6. Worked examples

### 6.1 Roadmap example A — PCIe Gen 4 x4

**SYN:** an active Gen 4 x4 link in conventional non-FLIT mode, one direction, no other path constraint for the ideal bound. Given R = 16 GT/s/lane, e = 128/130 and n = 4:

1. Encoded information rate per lane: 16 × 128/130 = 15.753846... Gbit/s.
2. Divide by eight: 15.753846.../8 = 1.969230769... GB/s per lane.
3. Multiply by four: 7.876923076... GB/s = 512/65 GB/s.
4. Round to three decimal places: 7.877 GB/s. This is the directional encoding-adjusted line ceiling.
5. For 1 GB (decimal), the time lower bound is 1/(512/65) = 65/512 s = 0.126953125 s = 126.953125 ms.
6. For 1 GiB, multiply the decimal payload by 1.073741824 before dividing. The time lower bound is 0.13631488 s = 136.31488 ms.
7. Gen 3 x4 is 256/65 ≈ 3.938 GB/s; the exact ratio Gen 4 x4 / Gen 3 x4 is 2.

A drive that delivers 5 GB/s does not contradict the 7.877 GB/s line ceiling. Its controller, media, temperature, workload, queueing and software can limit the delivered rate. The time bound is not a promise of file-copy completion time.

### 6.2 Roadmap example B — negotiated GPU link

**SYN:** a GPU endpoint is advertised as Gen 4 x16. A host connection in this fictional system is electrically x8 with a compatible maximum operating rate of Gen 3. A supplied report explicitly states that the link negotiates Gen 3 x8.

| Field | Given fact or derived value | Evidence |
|---|---|---|
| Endpoint maximum | Gen 4 x16 | SYN |
| Host compatible configuration | Gen 3 x8 | SYN |
| Negotiated speed and width | Gen 3 x8 | SYN |
| Nominal endpoint maximum ceiling | 16 × 128/130 × 16/8 = 31.507692... GB/s | CALC |
| Negotiated ceiling | 8 × 128/130 × 8/8 = 7.876923... GB/s | CALC |
| Hypothetical useful rate | 6 GB/s, same direction and compatible boundary | SYN |
| Achieved fraction relative to negotiated ceiling | 6/(512/65) × 100 = 76.171875% | CALC |

Compared with the endpoint's maximum, the negotiated ceiling is one quarter: speed is half, width is half and the encoding fraction is the same. This does not mean the GPU's arithmetic rate is one quarter. It only concerns the link's directional encoding-adjusted ceiling. The actual computation can take place in GPU memory without continuously traversing this link.

Add a hypothetical shared upstream link with a one-way modeled capacity of 5 GB/s on the same required path. The resulting single-path ceiling is no higher than min(7.876923..., 5) = 5 GB/s. If the reported 6 GB/s is still claimed to traverse both links in that direction during the same interval, the definitions are inconsistent under the assumptions. Investigate whether the report refers to another boundary, a different route, cached logical bytes, different units or incorrect assumptions. Do not invent a new negotiated value or assert a hardware fault.

### 6.3 Comparing generations and widths

For conventional Gen 1–5 links, if both use the same line encoding, the ceiling ratio is the product of the ratios of nominal speed and lane count. This permits trade-off reasoning without memorizing rounded tables.

| Comparison | Exact directional ceiling | Conclusion |
|---|---|---|
| Gen 5 x4 vs Gen 4 x8 | Both 1024/65 GB/s ≈ 15.754 GB/s | Equal line ceilings; other behavior can differ. |
| Gen 2 x4 | 2 GB/s | Four times Gen 2 x1. |
| Gen 3 x1 vs Gen 2 x2 | 64/65 vs 1 GB/s | Gen 3 x1 is slightly smaller. |
| Gen 4 x16 vs Gen 5 x8 | Both 2048/65 GB/s ≈ 31.508 GB/s | Equal line ceilings, not equivalent system designs. |
| Gen 2 x8 vs Gen 1 x16 | Both 4 GB/s | Twice per-lane rate offsets half width. |

For the Gen 3 x1 and Gen 2 x2 comparison, 1 − 64/65 = 1/65 GB/s ≈ 0.015385 GB/s ≈ 15.385 MB/s. A table rounding both to 1 GB/s hides that difference. Conversely, a slightly higher line ceiling does not guarantee higher application performance; overhead, workload and controller capabilities may dominate.

### 6.4 Direction, payload and units

**SYN:** Gen 3 x4 link; 2 GB must travel from host to endpoint. The one-way ceiling is 256/65 GB/s. The ideal duration is 2 × 65/256 = 0.5078125 s. The sum of both directional ceilings is 512/65 ≈ 7.877 GB/s, but using that number for the host-to-endpoint transfer would incorrectly halve the bound. If instead there is independent simultaneous traffic of 2 GB in each direction, each direction still has its own 0.5078125 s ideal bound, and the ideal combined interval is at least their maximum, not their sum, assuming no shared-resource interference and perfect simultaneous progress. Protocol dependencies and hardware scheduling can make it longer. If those transfers are sequential, the two lower bounds add to 1.015625 s.

**SYN:** Gen 4 x8 link, 4 GiB must cross in one direction. S = 4 × 1.073741824 = 4.294967296 GB; B = 1024/65 GB/s. Lower bound = 0.27262976 s. For 4 GB instead, it is 4 × 65/1024 = 0.25390625 s. The difference comes from the amount of data, not different link physics.

### 6.5 Shared-link example: return to lesson 01

Two chipset-connected devices (SYN) have individual ceilings of 3 GB/s and 2 GB/s. Both demand those respective rates toward the host at the same time. The uplink ceiling is 4 GB/s in that direction. For a transfer to traverse a path, every link on that path must carry its traffic. Let a and b be achieved rates of these two devices. They are nonnegative and satisfy a ≤ 3, b ≤ 2, a+b ≤ 4. The combined ceiling is at most 4 GB/s; the aggregate demand exceeds capacity by 1 GB/s. Candidate allocations (a,b) of (3,1) and (2,2) obey the constraints; (3,2) does not. These are feasible numerical allocations in the model, not predictions of the scheduler. Other overhead may reduce them further. If one device uses the opposite direction, the same-direction addition does not apply to that separate lane direction, although resources shared by both directions can still matter.

```text
SSD: demand 3 GB/s --\
                      [chipset / switch] -- 4 GB/s toward host --> CPU/RAM
NIC: demand 2 GB/s --/
                         same-direction demand 5 GB/s
```

A processor-direct SSD or GPU does not necessarily share that uplink, but can share memory bandwidth or a different path. Never derive an exact aggregate system throughput just by adding interface marketing rates. First draw the route and mark which requests use each edge.

## 7. PCIe Gen 6 and Gen 7: why the previous formula is not sufficient

Gen 1–5 used two-level binary signaling (NRZ). PCIe 6.0 and 7.0 at their new highest speeds use four-level pulse amplitude modulation (PAM4). Four possible levels can represent two bits per symbol because 2² = 4. This is a conceptual explanation of why more information can be conveyed per symbol, not a specification of a voltage, a particular mapping of bits to levels, or an instruction to measure electrical signals.

With four levels, the receiver must distinguish more closely spaced signal states; the signaling and error-management design changes. The later specifications use fixed-size FLIT (Flow Control Unit) framing and forward error correction (FEC), together with error detection and link-level reliability mechanisms. FEC introduces redundant information so the receiver can correct certain transmission errors. It does not eliminate every possible error or overhead. FLITs carry protocol information as well as transaction data; their raw byte rate is not a rate of useful application bytes. The new model is needed to account for those mechanisms. Exact net payload calculations are deferred.

```text
Conceptual signaling levels (not voltages or time waveforms)
NRZ:   two distinguishable states   -> 1 bit per symbol
PAM4:  four distinguishable states  -> 2 bits per symbol

Higher-rate link -> FLIT framing / reliability mechanisms -> transactions
                                                    -> useful application data
```

| Specification | Nominal rate per lane (PCI-SIG convention) | Signaling at new maximum | Advertised x16 aggregate capacity | Interpretation |
|---|---:|---|---:|---|
| PCIe 6.0 | 64 GT/s | PAM4, FLIT mode | Up to 256 GB/s | Both directions combined, not application throughput. |
| PCIe 7.0 | 128 GT/s | PAM4, FLIT mode | Up to 512 GB/s | Both directions combined, not application throughput. |

These are specification-level figures, not guarantees of device availability, support or negotiated speed. The nominal data-rate convention already accounts for the increase associated with PAM4. Do not multiply 64 or 128 GT/s by two again. If a symmetric x16 aggregate figure is split into equal directional raw figures, 256/2 = 128 GB/s for Gen 6 and 512/2 = 256 GB/s for Gen 7. These are interpretations of the advertised raw capacity, not FLIT-adjusted or application payload rates. Do not apply 128/130 to them. A later-generation capable device may operate at a lower speed; confirm the operating mode as well as the rate. FLIT mode can also be supported at lower link speeds, so the Gen 1–5 formula in this lesson explicitly assumes conventional non-FLIT operation rather than merely an advertised generation.

At this stage, your responsibility is to recognize the different encoding/framing model and report the published figure with its direction and scope. Leave detailed net FLIT payload efficiency UNKNOWN unless a later technical exercise supplies a sufficiently precise specification and traffic model.

## 8. Why theoretical bandwidth is not delivered throughput

Link bandwidth is an upper bound within a defined model. A complete data operation can incur other constraints at every layer. Imagine reading a block from NVMe storage and delivering it to a GPU. The data must become available from storage media, be handled by a controller, move through a route, arrive in suitable memory and be made available to a consumer. Real systems differ in whether host memory staging or supported direct device transfers are used. Do not draw a universal route from the names of the devices alone.

| Constraint | How it can limit useful throughput |
|---|---|
| Transaction headers and framing | Not all transmitted information bits are user payload. |
| Control traffic, flow control, reliability | Credits, management messages, retries or idle intervals occupy capacity or limit progress. |
| Request latency and concurrency | Small requests may wait for responses; insufficient outstanding work leaves capacity unused. |
| Shared upstream link | Simultaneous same-direction traffic can exceed aggregate upstream capacity. |
| Memory/controller/media | Producers and consumers may supply or absorb data slower than the link can transport it. |
| Software overhead | Scheduling, copies, synchronization and driver/runtime work can limit end-to-end progress. |
| Thermal or power constraints | A device may reduce performance under platform-specific conditions; temperature alone does not establish a cause. |

Flow control is not the same as line encoding. The receiver can have finite buffering, and the sender must obey protocol restrictions. In a simplified queue, once work arrives faster than it can be processed, waiting work may accumulate or the producer may be slowed. A single line ceiling does not tell the queue length, arbitration policy or response latency. Learn to separate the evidence needed for each question.

### 8.1 Hypothetical application comparison

Assume a Gen 4 x4 storage path, 7.876923 GB/s line ceiling, and a storage/controller output bound of 3 GB/s under the chosen workload. If there is a required shared host path of 2.5 GB/s in the same direction, the end-to-end throughput cannot exceed min(7.876923..., 3, 2.5) = 2.5 GB/s under comparable accounting assumptions. Upgrading just the device link to Gen 5 x4 would raise its line ceiling but would not change the 2.5 GB/s path constraint. If a 5 GB payload must traverse the complete path, its ideal lower bound is 5/2.5 = 2 seconds, not 5/15.754 seconds. Do not confuse this upper throughput bound with a measured rate of exactly 2.5 GB/s.

Latency and bandwidth are different: bandwidth measures how much can be moved per unit time, while latency is the time to initiate/complete a particular operation at a defined boundary. A wider link can increase the streaming ceiling without proportionally decreasing request latency. Small transfers may pay a setup cost that dominates their time. For a fictional model with setup latency 0.001 s and a streaming rate of 2 GB/s, transferring 0.002 GB takes 0.001 + 0.002/2 = 0.002 s; the resulting modeled payload rate is 1 GB/s. For 0.02 GB the same model gives 0.011 s and about 1.818 GB/s. This is a simple serial setup-plus-transfer model, not a PCIe timing specification. Real requests may overlap, and some workloads need smaller chunks for latency reasons.

## 9. Engineering trade-offs and downstream relevance

Wider links consume finite lane and routing resources. A narrower, faster link can match a wider, slower link in theoretical capacity, but may impose different compatibility, signal-quality, power and platform-cost constraints. Faster generations may require more demanding channel design. A switch provides flexible connectivity but can create oversubscription. Dedicated links can reduce contention on a particular shared uplink without removing memory or endpoint limitations. Neither the highest generation nor the most lanes is always the economically appropriate choice.

| Engineering situation | Question to ask before drawing conclusions |
|---|---|
| Data engineering pipeline | Is input storage or the shared path limiting data delivery, or is processing the bottleneck? |
| AI training and inference | Are model weights or batches moving over host-device links, or staying in accelerator memory? Is compute, memory or transfer the limiting stage? |
| ML platform / MLOps | Does an instance specification identify actual accelerator connectivity and supported runtime, or only an advertised maximum? |
| Distributed systems | Do network and storage adapters share an upstream path? Do simultaneous directions matter? |
| DevOps/SRE | What precise metric and measurement boundary support a bandwidth-related incident hypothesis? |
| Infrastructure procurement | Are lane allocation, generation, board routing, power, firmware and driver compatibility documented for the exact configuration? |

For example, a GPU may have much greater internal memory bandwidth than host-device PCIe bandwidth. Reusing already resident data can reduce transfers. Batching small transfers can reduce repeated overhead in suitable workloads, but may increase latency or memory demand; no universal optimization is implied. GPU internal memory bandwidth, PCIe bandwidth and model tokens per second are distinct metrics. A nominal link speed does not determine model throughput. The detailed accelerator and performance topics belong in later modules. Here the transferable skill is to establish a path, make a bound, compare evidence on matching terms and identify unknowns.

## 10. Guided paper activities and optional safe observation

### Activity A — construct and annotate a link diagram

Draw a root port and an endpoint linked by four lanes. On each lane draw a TX path and its counterpart RX path in the opposite direction. Label the two directions from the host perspective. State the lane count, the number of TX and RX paths, and why eight directional paths still represent x4. Add a switch with two endpoints and highlight a single upstream link. Distinguish the per-link capacity from aggregate traffic. Do not draw separate parallel bundles named address, data and control on a PCIe lane. Compare your diagram to section 4 only after the first attempt.

### Activity B — build an exact-fraction calculation sheet

Copy the table header below into your learning workspace. Calculate the four mandatory examples independently; include the formula and all units, and round only the final value. Then compare Gen 5 x4 and Gen 4 x8, Gen 3 x1 and Gen 2 x2, and a 1 GB transfer versus a 1 GiB transfer on the same Gen 4 x4 link. Verify by recomputing from the per-lane bit rate rather than copying a rounded table.

| Case | R (GT/s/lane) | e (exact) | n | Direction | Exact B (GB/s) | Rounded B | Check / correction |
|---|---:|---|---:|---|---|---|---|
| Gen 2 x8 | ___ | ___ | ___ | ___ | ___ | ___ | ___ |
| Gen 3 x4 | ___ | ___ | ___ | ___ | ___ | ___ | ___ |
| Gen 4 x8 | ___ | ___ | ___ | ___ | ___ | ___ | ___ |
| Gen 5 x4 | ___ | ___ | ___ | ___ | ___ | ___ | ___ |

All rows are hypothetical specifications and derived values. A correct calculation includes the direction and the operating-mode assumption. No physical transfer is needed.

### Activity C — interpret a supplied link report

Use the following **SYN** fixture (not a real product). A device has a full-length x16 connector, advertises Gen 4 x16, and is attached to a full-length slot electrically wired x8 in the supplied configuration. The upstream port supports Gen 3; a synthetic link status reports 8 GT/s, width x8, conventional mode. An application reports 6 GB/s one-way, and a separate route note claims a 5 GB/s required uplink. Record each fact independently before calculating. Reconcile the claimed path: 8 GT/s corresponds to Gen 3 in this model, Gen 3 x8 has 7.877 GB/s line ceiling, but the 5 GB/s required uplink makes 6 GB/s inconsistent if the boundary and interval match. Keep the conflict visible; do not rewrite the fictional status to make it fit.

Now remove the link-status row from the fixture. The maximum compatible configuration is still bounded by Gen 3 x8, but negotiated speed/width is UNKNOWN. Explain why the second conclusion is weaker. This exercise teaches the difference between what a report proves and what is merely plausible.

### Activity D — optional existing inventory or equivalent paper alternative

Use the same safety and tool-admission rules as the root README. Paper mode is the primary route. For a vendor specification, use a board or platform manual for the exact model and configuration; distinguish CPU-direct from chipset-provided resources and read any slot-sharing footnotes. Do not copy a block diagram without checking its scope. Manufacturer maximums are VENDOR, not OBS. If the manual is unavailable, use Activity C.

If you choose an approved existing utility on an authorized machine, inspect only already-exposed, non-sensitive fields. On Windows, Device Manager's existing display/storage/controller categories can establish broad device classes; they do not by themselves establish negotiated link speed or width. On Linux, the module's existing `lspci -nnk` inventory route and optional `lspci -t` may expose device classes and topology if installed and permitted. Do not use elevated privileges, detailed configuration dumps, writes or new tools. These inventory routes need not expose negotiated parameters. On a virtual machine or container, observed inventory is the exposed environment rather than proof of host motherboard topology. You may record speed or width only if an already-authorized interface explicitly identifies that current value and link. Otherwise record UNKNOWN. Do not force a link to change state or generate a load to obtain a different reading. Record a snapshot's context, not a claim about peak behavior.

| Field | Your record (blank) | Evidence type / source section |
|---|---|---|
| Environment and date (redacted) | ___ | ___ |
| Device class | ___ | ___ |
| Connector / electrical width | ___ | ___ |
| Device and port maximums | ___ | ___ |
| Current negotiated speed / width / mode | ___ | ___ |
| Path and shared resource | ___ | ___ |
| Directional calculated ceiling, if justified | ___ | ___ |
| Unknowns and next safe reasoning step | ___ | ___ |

Do not store a screenshot containing sensitive fields. A hand-transcribed non-sensitive observation is sufficient if permitted. Do not claim that paper values are actual observations. All four activities can be completed without live hardware access.

## 11. Common mistakes and corrections

| Misconception | Correction |
|---|---|
| GT/s means GB/s | Gen 1–5 requires encoding fraction, lane count and division by eight; later modes differ. |
| x16 means Gen 16 | Width and generation are independent attributes. |
| x16 slot implies x16 active lanes | Physical size, electrical wiring and negotiated width are separate. |
| Device maximum is always achieved | Both ports, wiring, configuration and training matter; actual status may be unknown. |
| TX and RX count as separate lanes | A lane already includes both directions. |
| Double the rate for a one-way copy | Aggregate bidirectional capacity does not increase the ceiling of one direction. |
| 128b/130b is 100% payload efficiency | Encoding-adjusted information still includes protocol overhead. |
| Gen 3 exactly doubles Gen 2 | With exact encoding ratios the same-width ratio is 128/65 ≈ 1.969. |
| PCIe Gen 6/7 is just a faster Gen 5 calculation | PAM4 and FLIT/FEC require a different model; no extra factor of two. |
| GB and GiB are interchangeable | Binary and decimal units differ. Convert payload and rate to consistent units. |
| All NVMe devices and M.2 connectors have the same wiring | Protocol, form factor, lane routing and capabilities are separate. |
| A switch makes its upstream bandwidth equal to the sum of downstream links | Shared uplink can be oversubscribed. |
| A reported rate above the modeled ceiling proves a faulty device | Check scope, units, routing, cache/compression and state first. |
| A fast PCIe link guarantees faster AI computation | Compute, device memory, workload and other paths may dominate. |

## 12. Independent knowledge and calculation assessment

Attempt without reading the answers. Draw, calculate and explain rather than give isolated numbers. Mark any use of notes. For Gen 1–5 assume conventional non-FLIT operation unless stated; all rates are one-way decimal unless explicitly described otherwise.

| ID | Question |
|---|---|
| Q1 | Draw one lane and an x4 link. How many TX/RX paths are there, and why is x4 not x8? |
| Q2 | Distinguish connector size, wiring, maximum capability and negotiated state in a full-length slot with missing status. |
| Q3 | Explain why PCIe is not the traditional parallel bus from lesson 02. What is a root port and an endpoint? |
| Q4 | Derive Gen 2 x8 and Gen 3 x4 ceilings from exact ratios. |
| Q5 | Derive Gen 4 x8 and Gen 5 x4. Are their line ceilings equal? Does that imply equal workload performance? |
| Q6 | Calculate Gen 3 x1 vs Gen 2 x2 and their difference in MB/s. |
| Q7 | For Gen 4 x4 calculate the 1 GB time lower bound; repeat with 1 GiB. |
| Q8 | A Gen 4 x16 device is actually negotiated Gen 3 x8. Calculate the actual directional ceiling and fraction of advertised maximum ceiling. |
| Q9 | In Q8 a comparable hypothetical useful rate is 6 GB/s. What fraction of the ceiling is this? What changes if a required 5 GB/s uplink is present? |
| Q10 | Compare Gen 6 and Gen 7 advertised x16 aggregate figures. Explain PAM4, FLIT and FEC briefly and why the earlier formula cannot be used. |
| Q11 | Two endpoints demand 3 and 2 GB/s in one direction on a shared 4 GB/s path. State combined limit and whether the individual allocations are uniquely known. |
| Q12 | Name at least three non-encoding limits on useful throughput. Explain why a device listing cannot automatically establish negotiated speed, and how this affects an AI host-device transfer estimate. |

### Reference solutions — consult after the attempt

| ID | Expected reasoning |
|---|---|
| Q1 | One lane has TX and RX differential paths. x4 has four TX and four RX paths; count lanes, not directions or conductors. |
| Q2 | Physical fit does not guarantee wiring; the device and port maximums constrain capability; training establishes actual operating speed and width. Without status, write UNKNOWN. |
| Q3 | A serial point-to-point packet link encodes transaction/control/address/data information. The root port provides a host-side link into the hierarchy and the endpoint is a participating device function. |
| Q4 | Gen 2 x8 = 5 × 8/10 × 8/8 = 4 GB/s; Gen 3 x4 = 8 × 128/130 × 4/8 = 256/65 ≈ 3.938 GB/s. |
| Q5 | Gen 4 x8 = 16 × 128/130 × 8/8 = 1024/65 ≈ 15.754 GB/s. Gen 5 x4 = 32 × 128/130 × 4/8 = the same. Other hardware and workload constraints differ. |
| Q6 | 64/65 ≈ 0.985 GB/s vs 1 GB/s; difference = 1/65 GB/s ≈ 15.385 MB/s. |
| Q7 | Gen 4 x4 = 512/65 GB/s. 1 GB: 65/512 = 0.126953125 s. 1 GiB: 1.073741824 × 65/512 = 0.13631488 s. |
| Q8 | Gen 3 x8 = 512/65 ≈ 7.877 GB/s. Gen 4 x16 = 2048/65 ≈ 31.508 GB/s. Ratio = 1/4 = 25%. |
| Q9 | 6/(512/65) × 100 = 76.171875%. Required 5 GB/s uplink limits comparable single-path throughput to at most 5 GB/s; investigate contradictory scope, not a fabricated measurement. |
| Q10 | Gen 6: 64 GT/s, up to 256 GB/s x16 aggregate. Gen 7: 128 GT/s, up to 512 GB/s aggregate. PAM4 has four levels, FLIT framing and FEC change capacity accounting; no reuse of 128/130 or extra ×2 for PAM4. |
| Q11 | Combined ≤ 4 GB/s, 1 GB/s excess demand; no unique split or guarantee of saturation. |
| Q12 | Examples: headers/framing, flow control, retries, shared links, request latency, controller/memory/media and software. Inventory is not negotiated status. Use a documented path and mode or state the estimate as conditional/UNKNOWN; PCIe does not determine model performance alone. |

## 13. Mastery, remediation and handoff

Use the following mandatory competencies. Score 0 if unable or incorrect, 1 if partial or assisted, 2 only when independently correct and explained. Pending means not assessed, not evidence of mastery. Safety and evidence integrity are separate vetoes. Do not average scores to compensate for a failed competency.

| Gate | Independent evidence required | My score / evidence |
|---|---|---|
| M1 | Draw and explain root port, endpoint, x4 lane paths and direction; distinguish packet link from parallel bus. | Pending / ___ |
| M2 | Correctly distinguish connector, wiring, capability and negotiated state; classify a mismatch without inventing status. | Pending / ___ |
| M3 | Compute Gen 2 x8, Gen 3 x4, Gen 4 x8 and Gen 5 x4 using exact fractions, correct units and direction. Rounded values must be within 0.005 GB/s of exact values. | Pending / ___ |
| M4 | Explain Gen 6/7 model difference and aggregate figures, without reusing the earlier encoding formula or doubling PAM4 rates. | Pending / ___ |
| M5 | Explain at least three useful-throughput constraints, analyze a shared path and compare a claimed rate to its valid ceiling. | Pending / ___ |

### Fresh remediation case (paper only)

If any gate remains below 2, revisit the relevant section and attempt a new case before viewing this key. A synthetic endpoint supports Gen 5 x8, the slot is physically x16 but electrically x4, and the supplied status is Gen 4 x4 in conventional mode. A required path is limited to 6 GB/s toward the host; another endpoint demands 2 GB/s over that same path while the first demands 5 GB/s. A transfer size of 3 GB must cross the first endpoint's link and that upstream path. Calculate maximum endpoint capability, negotiated ceiling, combined upstream bound, excess demand, and the lower transfer-time bound if the other endpoint is idle. Explain what can and cannot be concluded if the status is missing. State the difference between a Gen 7 advertised figure and your calculated ceiling.

Reference: maximum Gen 5 x8 = 2048/65 ≈ 31.508 GB/s; Gen 4 x4 = 512/65 ≈ 7.877 GB/s; aggregate demand = 7 GB/s, combined path throughput ≤ 6 GB/s and excess demand = 1 GB/s. If the other endpoint is idle and the entire 3 GB actually crosses the stated path, the ideal lower bound is 3/min(512/65,6) = 0.5 s (here the 5 GB/s demand is a concurrent-case offered rate, not an additional permanent device cap; if it remains a hard source limit the lower bound is 0.6 s). State assumptions explicitly. The individual allocation under contention is unknown. Without the status, Gen 4 x4 is not established and actual state remains UNKNOWN. Gen 7's x16 512 GB/s is an advertised aggregate raw figure using different signaling/framing, not directly comparable to a Gen 4 x4 one-way encoding-adjusted line ceiling. For further fresh retests change the synthetic generation, width, payload and shared-path demands; preserve independent attempts and correction history.

In [learning-notes.md](learning-notes.md), complete entry 03: your own diagram, four exact calculations, a source/version/section record, a misconception and correction, an uncertainty and a dated score. Revisit after 1–3 days and before module 19. Record the six evidence types honestly; do not prefill observations. When all five gates reach 2 and both vetoes clear, continue to [04-usb-and-device-interface-basics.md](04-usb-and-device-interface-basics.md). The next lesson extends the distinction between connector and protocol to USB data and power contracts; it does not use the PCIe Gen 1–5 formula for USB. Do not proceed until ready.

**Completion condition:** independent calculations, correct diagram and explanations, honest evidence and safety compliance. Paper-only completion is valid. No live hardware test is a prerequisite for this lesson.
