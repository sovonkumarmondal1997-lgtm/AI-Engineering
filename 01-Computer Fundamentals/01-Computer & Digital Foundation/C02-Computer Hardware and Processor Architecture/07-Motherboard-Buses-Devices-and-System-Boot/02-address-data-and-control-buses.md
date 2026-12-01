# 02 — Address, Data and Control Buses

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/` (Stage 0)  
**Category:** `C02-Computer Hardware and Processor Architecture/`  
**Module:** `07-Motherboard-Buses-Devices-and-System-Boot/`  
**Document:** `02-address-data-and-control-buses.md`  
**Version:** 1.0

## 1. Introduction: how components exchange information

The previous lesson established that a motherboard provides physical connections, that a processor may have a direct memory path, and that several devices may share a chipset uplink. A connection alone does not explain how a component tells another component what it wants. Suppose a processor needs a byte stored in RAM. The processor must communicate which byte it wants, indicate that it is reading rather than writing, receive the byte, and know when the result is available. These are different pieces of information even when they travel through the same physical connection.

A **bus** is a communication mechanism linking hardware components. In a traditional shared parallel bus, multiple participants use common signal paths. An **interconnect** is a broader term that also includes point-to-point links, switches and networks connecting many functional blocks. Modern computers use several kinds of interconnects at once; there is not necessarily one universal system bus connecting every component. A computer's internal memory channels, on-chip fabric and PCI Express (PCIe) links have different electrical and protocol designs.

The foundational idea is to distinguish **address**, **data** and **control** information. Address information identifies a location or destination. Data information represents the value being moved. Control information expresses operations, timing, validity and responses. Learn these roles first in a small fictional parallel bus, then apply the roles to modern systems without assuming that they correspond to three separate physical bundles of wires.

## 2. Prerequisites, learning objectives and depth boundaries

| Prior learning | Required recall |
|---|---|
| Module 00 — overview | Safety limits, evidence classification, independent learning and correction. |
| Module 01 — computer systems | CPU, RAM, motherboard, I/O and controller roles. |
| Module 02 — number systems | Binary and hexadecimal representation, bits, bytes and powers of two. |
| Module 03 — digital logic | Signal levels, clock, combinational decoding and stored state. |
| Module 04 — CPU organization | Load/store instructions, addresses, register values, instruction execution. |
| Module 05 — memory architecture | Byte addressability, caches, memory latency and bandwidth. |
| Module 06 — storage | Logical data versus physical location, completion versus persistence. |
| Lesson 01 | Physical topology, direct paths and shared resources. |

Before continuing, attempt these without notes: convert `0x2A` to decimal; calculate how many distinct patterns four bits represent; explain whether a memory address is the value stored there; convert 24 Gbit/s to GB/s before overhead; sketch a CPU and RAM connection. Reference responses: 42; 16; an address identifies a location and does not itself specify its contents; 3 GB/s; a functional diagram should show CPU/memory-controller connectivity to RAM. Review the relevant prerequisite and attempt another example if any response is unclear.

At the end of the lesson, you should be able to:

1. Distinguish address, data and control information and identify their direction during a read and write.
2. Explain a transaction, address decoding, target selection, valid data and completion within a stated abstract model.
3. Calculate the theoretical address-space capacity and valid address range for two different widths, and distinguish address space from implemented RAM.
4. Calculate bytes per data beat and ideal transfer ceilings from explicit beat-rate or clock assumptions.
5. Draw a shared parallel bus and a switched point-to-point packet interconnect and explain how the same logical information can be conveyed differently.
6. Explain arbitration, resource contention, multiplexing and backpressure at an introductory level.
7. Record assumptions, unknowns, calculations, mistakes and independent retests without inventing hardware observations.

| Depth | Required scope |
|---|---|
| M — Master now | Three logical categories; read/write direction; address-space arithmetic; data-width and beat-rate arithmetic; shared versus point-to-point diagrams; safe paper practice. |
| I — Introductory | Arbitration, request/response, serial versus parallel, multiplexing, flow control, address mapping, timing and cache boundaries. |
| D — Defer | Electrical bus design, setup/hold calculations, timing closure, signal integrity, detailed protocol state machines, cache-coherence protocols, interconnect implementation and driver development. |

The model is not an electrical schematic, a particular ISA bus, a real PCIe packet format, a DDR timing diagram or a description of every processor. No physical measurement or privileged operation is needed.

## 3. Safety, evidence and notation

All bus transactions, data values, register addresses and timing cases here are paper-only. Do not read or write actual device registers, physical memory, firmware settings or arbitrary addresses on a host computer. Do not connect or remove peripherals, open a computer or PSU, touch energized components, alter wiring, change boot/security configuration, install drivers or modules, write to sysfs, force link speeds, modify power settings, reboot or run load tests. No administrator access, downloads, programming or hardware purchases are required.

Use only paper or your existing small text/diagram workspace. Optional approved read-only inventory belongs to the common lab guidance; it is not required for this lesson. If undertaking such inventory later, use normal user permissions, at most one pass per tool plus one confirmation, less than two minutes per attempt and less than fifteen minutes overall. Stop on an unexpected prompt, error, abnormal heat, smell, noise, instability or security warning. Never collect serial numbers, unique paths, usernames, MAC addresses, recovery keys or other sensitive details. An unavailable field stays unknown. Paper practice is a fully valid alternative; never label a paper calculation as a real measurement. Keep the module's learning evidence small (suggested total under 5 MiB).

| Evidence label | Meaning in this lesson |
|---|---|
| SYN | Supplied fictional bus, memory map, traffic assumption or exercise. |
| CALC | Result derived mathematically from stated assumptions. |
| VENDOR | Genuine published specification with model, version and source. |
| OBS | An actual, authorized observation with context and date, not provided by this file. |
| UNKNOWN | Unavailable, unsupported or unverified fact, with reason. |
| DOC | Reference-supported mechanism, without claiming that a particular machine implements it. |

Notation: `b` = bit, `B` = byte, `1 B = 8 b`; `0x` prefixes hexadecimal; `GB/s` and `MB/s` are decimal (10^9 and 10^6 B/s); `GiB` and `MiB` are binary (2^30 and 2^20 B). `Hz` is cycles/s, `MHz` is 10^6 cycles/s. An arrow shows the direction of the named information, not necessarily a separate wire. A double arrow means communication can occur in both directions, not that the same shared wires can carry independent values in both directions simultaneously. All width and capacity formulas below have explicit assumptions.

## 4. From digital signals to transactions

A **signal** conveys information through a physical representation such as an electrical level or changing waveform. Digital logic interprets states as bits according to the interface's defined electrical rules. A single bit can distinguish two states; a group of bits can encode many possible values. A conductor is a physical path; a logical signal is a meaning assigned by a design. A signal group may be carried by parallel wires, different time intervals, serial encoding, differential pairs or another mechanism. Do not infer a wire count from the width of a software value.

A **protocol** defines the rules by which participants interpret information. It specifies what a request means, when data is valid, what a response indicates and how participants coordinate access. Without a common protocol, an electrical connection may transmit signals but cannot reliably deliver the intended operation. A clock can coordinate events in a synchronous interface; other interfaces establish timing differently. A clock is not the value being transferred and a control indication is not itself a CPU machine instruction.

A **transaction** is a logically related request and any required data/response phases. A **transfer beat** is one unit of movement on a modeled data interface. A transaction may require several beats or have overhead before the data beats. A request does not necessarily occupy a data path for its entire lifetime. Some real protocols permit multiple outstanding requests; this lesson's first model deliberately allows only one at a time.

The initiator (traditionally called the bus master) starts a transaction. A target (responder) accepts or responds to it according to the protocol. In the fictional first model, the CPU is the only initiator. Real systems also allow controllers and devices to initiate transactions, a topic developed in lesson 07 on Direct Memory Access (DMA). A component may be an initiator in one transaction and a target in another.

## 5. Three logical categories of communication

| Information | Question answered | Read in the simple model | Write in the simple model |
|---|---|---|---|
| Address | Where? | CPU identifies source location. | CPU identifies destination location. |
| Data | What value? | Selected target sends value to CPU. | CPU sends value to selected target. |
| Control | What operation, when, and with what response? | CPU requests read; target signals completion. | CPU requests write; target signals completion. |

### 5.1 Address information

An address is an identifier in an address space. For a byte-addressed memory model, address `0x2A` selects one byte. The data stored at that location could be `0x15`, `0xC3`, zero, or any other representable byte; the address alone does not tell you which. An address decoder interprets address bits and selects the allocated target. In a system with several targets, a mapping rule may divide the space into RAM, device regions and unavailable ranges. A request to an unimplemented region need not return useful data or be accepted. Never assume that a numerically representable address is safe or valid on real hardware.

Modern systems may translate an address as it travels through an address space. A program's virtual address, a CPU physical address and a device-visible address need not match. The fictional model has no such translation; its addresses are already target-selection addresses in one flat space. The detailed virtual-memory and DMA mapping mechanisms are deferred.

### 5.2 Data information

Data bits encode the payload being transported. A data-path width describes how many bits can be represented in a modeled beat, not how many addresses exist. An eight-bit data path can move one byte in a full beat. A 16-bit path can move two bytes in a full beat. A particular transfer may use only some of those bytes if the protocol supports it. An address path of width 12 and data path of width 16 are perfectly consistent.

In the traditional single shared data-path abstraction, the CPU drives data for writes and the target drives data for reads. The protocol controls when each participant may drive the data signals so they do not conflict. Some actual interfaces have separate read-data and write-data channels and can support independent operations; the logical direction still matters.

### 5.3 Control information

Control conveys operation type, readiness, acceptance, completion or other coordination. A read request means retrieve a value. A write request means supply a value for the selected operation. A validity indication tells the receiver that the corresponding information is meaningful. A readiness or response indication communicates the target's defined state of acceptance or completion. Error and byte-enable information can also be part of real protocols.

Control polarity is protocol-specific: do not assume that logic 1 universally means read or that 0 means write. A signal called `ready` may mean the receiver can accept a channel beat, not that an entire operation has completed. In the fictional model below, ready/completion is intentionally defined to mean the single operation has finished. Real systems may separate request acceptance, write response, device-operation completion and durable storage; do not generalize the teaching convention.

## 6. The fictional eight-bit shared parallel bus

This is the reference topology for the lesson. It uses eight logical address bits, eight logical data bits, a single CPU initiator, an address decoder and a selected target. Assume byte addressability, one-byte operations, at most one outstanding transaction, ordinary RAM semantics for the implemented RAM range, no caching, no competing initiators, no errors during valid RAM transactions, and a defined response after a finite number of abstract steps. No particular electrical standard or actual processor is implied.

```text
             address A[7:0] --->
[CPU/master] data    D[7:0] <--> [address decoder + selected target]
             control R/W, valid --->
                     ready/completion <---
```

`A[7:0]` denotes bits seven through zero inclusive: eight positions. `D[7:0]` similarly represents eight data bits. `R/W` is an abstract indication of read versus write and `valid` identifies a meaningful request. For this model only, completion means a read value is available or the ordinary RAM write has taken effect at the selected location. The target may require wait steps before completion. We do not assign a universal active-high/active-low convention or a number of real clock edges to the arrows.

### 6.1 Address decoding and memory map

The decoder routes an operation using the address range. In the model, the most significant address bit is zero for addresses `0x00` through `0x7F`. That selects ordinary RAM. Other addresses are deliberately unspecified here; some will be assigned to fictional device registers in lesson 05.

| Address range (inclusive) | Number of byte positions | Meaning |
|---|---:|---|
| `0x00–0x7F` | 128 | Implemented ordinary RAM in this model. |
| `0x80–0xFF` | 128 | Remaining address positions; no RAM or device behavior assumed. |
| `0x00–0xFF` | 256 | Total representable byte-address space. |

```text
A[7:0] -> address decoder
             |
             +-- A[7] = 0 -> select RAM region
             |
             +-- A[7] = 1 -> region unspecified in this lesson
```

This is a simplified functional rule, not a circuit design. Only the selected RAM responds to the valid requests in the worked trace. No response is specified for the other half of the space. Even though a byte-address field has 256 possible values, only 128 bytes of ordinary RAM are specified. A real system may also have aliasing, reserved areas, mappings and address translations; those do not belong to this first model.

### 6.2 What happens internally during a read?

The initiator presents the selected address and read indication with a valid request. The decoder selects the allocated target. The target uses the address to retrieve its stored data and returns the byte. The completion indication tells the initiator that the result is available under this model. The CPU accepts that result; if this transaction was part of a load instruction, the result is used by the instruction according to its ISA semantics. Do not equate an instruction's entire lifetime with a single bus beat.

```text
Request:       CPU -- address + READ + valid --> target
Data:          CPU <-- selected byte ---------- target
Completion:    CPU <-- read complete ---------- target
```

A read of ordinary RAM does not change the stored byte in this model. A real read of a device register may have side effects; this is why the ordinary RAM assumption is essential.

### 6.3 What happens internally during a write?

The initiator presents the address, write indication, valid request and the byte to be stored. The decoder selects the RAM target. The target accepts the supplied byte, changes the addressed location, and returns the completion indication. The CPU may then initiate another transaction in this simple model. Other RAM locations are unchanged. In actual hardware, an acknowledged write might have reached an intermediate buffer rather than persistent media or a device's final state; the term completion must be tied to its defined boundary.

```text
Request:       CPU -- address + WRITE + valid --> target
Data:          CPU -- new byte -----------------> target
Completion:    CPU <-- write complete ----------- target
```

### 6.4 Conceptual sequencing and waiting

The following symbolic steps describe one transaction. They are not a timing waveform from any real device. A target may need to wait for internal access or for an interface to become available. During waiting, the initiator must follow the protocol's rule about holding or reissuing information; in our model it holds the outstanding request and any write data stable until completion. Only one completion is counted per transaction.

| Symbolic step | Initiator | Target | Meaning |
|---|---|---|---|
| T0 | Issue valid request and address; write data if needed. | Decode address. | Request begins. |
| T1 | Keep request stable; wait. | Access RAM, not yet complete. | No completed operation yet. |
| T2 | Accept response; read data if appropriate. | Present completion and read byte or acknowledge completed write. | One operation completes. |
| T3 | End request; may prepare next one. | Return to idle. | No additional transfer is counted. |

The symbolic steps do not imply a fixed three-cycle latency. Separate channels, pipelining, buffering and clock-domain crossings can change how a real protocol performs these events. A shared bus can have a clock without completing a beat every cycle. A clocked system may even support multiple beats per cycle at a particular interface; the effective rate must be specified.

## 7. Worked read/write/read trace (SYN and CALC)

Assume initial state `M[0x2A] = 0x15`, where `M[a]` denotes the ordinary RAM byte stored at address `a` in this fictional system. Hexadecimal digit positions are powers of sixteen: `0x2A = 2 × 16 + 10 = 42`; `0x15 = 1 × 16 + 5 = 21`; `0xC3 = 12 × 16 + 3 = 195`. Each fits in eight bits. The address selects a byte; the value moves along the data path.

| Quantity | Hexadecimal | Binary (eight bits) | Decimal |
|---|---|---|---:|
| Address | `0x2A` | `00101010` | 42 |
| Initial data | `0x15` | `00010101` | 21 |
| Replacement data | `0xC3` | `11000011` | 195 |

First predict the three operations with the table covered. Then use the reference trace below to check the value, direction, control and changed state. Each row represents a completed operation, not a clock cycle or actual observation.

| Transaction | Address direction/value | Operation and request | Data direction/value | Completion direction | RAM before → after |
|---|---|---|---|---|---|
| 1 | CPU → RAM, `0x2A` | CPU → target, READ valid | RAM → CPU, `0x15` | Target → CPU | `0x15 → 0x15` |
| 2 | CPU → RAM, `0x2A` | CPU → target, WRITE valid | CPU → RAM, `0xC3` | Target → CPU | `0x15 → 0xC3` |
| 3 | CPU → RAM, `0x2A` | CPU → target, READ valid | RAM → CPU, `0xC3` | Target → CPU | `0xC3 → 0xC3` |

The first read returns 21 decimal. The write replaces it with 195 decimal. The final read returns 195, verifying the ordinary RAM state within the synthetic assumptions. No other byte is changed. No change to the address itself occurs during these three requests; all operations select the same location. A repeated read is a useful consistency check only because no other initiator or side-effect mechanism is present. A real shared memory system can have intervening writes, caching, synchronization issues or device-specific semantics; those cases need their own contract.

An incorrect trace would make the CPU drive `0x15` during the read, assert WRITE while expecting the old data to return, or claim that the address becomes `0xC3`. Another error is to count the request and acknowledgment as two payload data beats. Control information may consume resources but does not represent an additional payload byte in this model.

## 8. Mathematical foundations: address width and capacity

### 8.1 Counting possible addresses

Let `n` be the number of independent binary bits in the fictional address field, with `n` a positive integer. Each bit has two possible values. One bit gives two patterns; two bits give four; three bits give eight. With `n` bits the total is the product of `n` factors of two.

$$
N=2^n
$$

If all patterns are used and address numbering begins at zero, the lowest numeric address is 0 and the highest is `2^n − 1`. The subtraction is necessary because zero itself is one of the patterns. If a contiguous range has endpoints `L` and `H` inclusive, it contains `H − L + 1` addresses, not `H − L`. The formula applies only when the endpoint ordering is valid and no gaps are being counted as implemented locations.

For a byte-addressable space, every distinct address identifies one byte position. Its theoretical capacity is:

$$
C_{\text{address space}}=2^n\times1\ \text{B}
$$

This is a count of byte positions. It is not the amount of installed RAM, the capacity of an SSD, or the number of bits delivered per data beat. For a hypothetical word-addressed system where each address identifies a nonoverlapping word of `k` bytes, the analogous full capacity would be `2^n × k B`; do not multiply by `k` when addresses already identify bytes. In this module the supplied bus models are byte-addressed.

### 8.2 Eight-bit worked example

For `n = 8`:

1. `2^8 = 256` distinct patterns.
2. Lowest address: `0x00` (0).
3. Highest address: `2^8 − 1 = 255 = 0xFF`.
4. Total theoretical byte-address capacity: `256 B`.
5. Implemented RAM range: `0x00–0x7F`, inclusive count `127 − 0 + 1 = 128 B`.
6. Other address positions: `256 − 128 = 128 B` of address-space capacity, not a statement that memory exists there.

In this simple model, the numerical highest address within ordinary RAM is 127, not 128. If the decoder selected `0x80`, it would not select this RAM. No attempt to access that region is part of the exercise.

### 8.3 Twelve-bit worked example

For `n = 12`, `2^12 = 4096`. This is 4096 B = 4 KiB because 1 KiB = 1024 B. The range is `0x000–0xFFF` (0 through 4095). An independent 16-bit data path in this example transfers two bytes per full beat. The address field remains 12 bits; its size does not become 16 simply because the payload field is 16 bits wide.

| Address width | Theoretical byte positions | Maximum hexadecimal address | Equivalent binary capacity where useful |
|---:|---:|---|---|
| 4 | 16 B | `0xF` | — |
| 8 | 256 B | `0xFF` | — |
| 12 | 4096 B | `0xFFF` | 4 KiB |
| 16 | 65,536 B | `0xFFFF` | 64 KiB |
| 20 | 1,048,576 B | `0xFFFFF` | 1 MiB |
| 32 | 4,294,967,296 B | `0xFFFFFFFF` | 4 GiB |

The 32-bit row assumes all address bits are available and the space is byte-addressed; no claim about any real processor's implemented virtual or physical addresses follows. A 64-bit CPU does not imply 64 bits on a physical address bus. See the preceding CPU module's treatment of architectural width and ABI distinctions.

## 9. Mathematical foundations: data width, beat rate and bandwidth

### 9.1 Width versus rate

The width of a data path tells us how much data a full modeled beat carries. The beat rate tells us how many such beats can occur each second. Neither alone specifies bandwidth. Let `w` be the data-path width in bits, divisible by eight in these examples, and let `r` be the maximum full data beats per second, under an explicitly specified direction and interface model.

$$
q=\frac{w}{8}\quad\text{B per full beat}
$$

$$
B_{\text{ideal}}=q\times r=\frac{w}{8}\times r\quad\text{B/s}
$$

When the interface is assumed to perform one full data beat per clock cycle at frequency `f`, `r = f`. If it performs `m` full beats per cycle under the stated ideal model, `r = m × f`. Clock frequency itself is not a universal data-transfer rate. Command phases, idle time, waits, partial beats and resource contention can lower the payload rate. Do not use the CPU core clock as a memory or PCIe data rate unless the actual interface relationship is explicitly established.

### 9.2 Required 32-bit data path at 100 MHz

Assume a fictional parallel 32-bit path, 100 MHz interface clock, one full beat per cycle, no wait cycles or overhead, and all beats used in one direction. It is not a PCIe interface. Calculate:

- Bytes per beat: `32 b / 8 = 4 B`.
- Cycles per second: `100 MHz = 100,000,000 cycles/s`.
- Full beats per second: `1 × 100,000,000 = 100,000,000 beats/s`.
- Ideal byte rate: `4 B/beat × 100,000,000 beats/s = 400,000,000 B/s`.
- Decimal rate: `400,000,000 / 1,000,000 = 400 MB/s = 0.4 GB/s`.

For comparison, 400,000,000 B/s is approximately 381.470 MiB/s because 1 MiB = 1,048,576 B. Both numbers describe the same ideal rate in different units. The model does not establish any particular throughput on your computer.

### 9.3 Required 12-bit address and 16-bit data path example

Assume a byte-addressed 12-bit address field and a 16-bit data path supporting 50 million full beats/s. The address space is 4096 B, and each full beat carries 16/8 = 2 B. Ideal directional ceiling = `2 × 50,000,000 = 100,000,000 B/s = 100 MB/s`. No clock frequency has been supplied or inferred. Address-space capacity and beat rate are separate facts.

| Synthetic case | Address width | Data width | Full beats/s | Byte-address capacity | Ideal data rate |
|---|---:|---:|---:|---:|---:|
| A | 8 bits | 8 bits | 10,000,000 | 256 B | 10 MB/s |
| B | 12 bits | 16 bits | 50,000,000 | 4096 B | 100 MB/s |
| C | 12 bits | 32 bits | 100,000,000 | 4096 B | 400 MB/s |
| D | 16 bits | 32 bits | 100,000,000 | 64 KiB | 400 MB/s |

Cases C and D have the same ideal beat throughput but different theoretical address capacities. Cases B and C have the same address capacity but different data rates. A wider data path can be useful without expanding the address space.

### 9.4 Utilization, wait time and transfer duration

Bandwidth describes a rate; latency describes how long a particular operation takes. Suppose the 32-bit, 100 MHz interface can deliver one full beat per cycle, but in a synthetic measurement interval of 100 cycles it transfers only 75 full data beats. The 25 other cycles are idle or used for non-payload phases. The interval is `100 / 100,000,000 = 1 µs`. Payload moved = `75 × 4 = 300 B`. Effective modeled payload rate = `300 B / 0.000001 s = 300 MB/s`, or 75% of the 400 MB/s ideal ceiling. This is a CALC example, not a measurement. The protocol overhead is not necessarily the same in any real system.

If the ideal 400 MB/s model needs to carry 200 MB of payload along that same path, the lower bound on transfer time is `200 / 400 = 0.5 s`, excluding all other overhead. At the synthetic 300 MB/s rate the data-transfer interval would be `200 / 300 = 2/3 s`. Actual application time may also include setup, waiting, copying, processing, caching or other traffic. A transfer duration cannot be inferred from address width alone, and a single access latency cannot be calculated as though the link were always delivering its streaming ceiling.

## 10. Shared bus, arbitration and multiplexing

### 10.1 Shared resource model

The next abstraction extends the first bus to two potential initiators. Only the granted initiator may issue a transaction over the single shared request/data resource in this fictional design. A target supplies the read response during the permitted response interval. The arbiter is logic that determines which requesting initiator may use the resource according to a defined policy.

```text
[CPU initiator] <--- request / grant ---> [Arbiter]
       |                                      ^
       |                                      | request / grant
       |                               [DMA-capable device]
       |                                      |
       +--------- shared bus -----------------+---- [decoder] ---- [RAM]
          (CPU or device initiates, not both at once)        \---- [target B]
```

The arbiter diagram is functional: request/grant indications coordinate access and do not imply that every real bus has an external arbiter or the same signal arrangement. In the simple bus only one transaction is outstanding. When two participants want the same resource, arbitration determines whose request proceeds; the other waits. Example policies include fixed priority and round-robin among eligible requesters. Fixed priority is simple but can delay lower-priority participants if high-priority demand persists. Round-robin can offer fairer opportunities but does not guarantee equal byte throughput if transaction lengths differ. Real arbiters may account for priority, latency goals, request length and several queues. No such algorithm needs implementation here.

Assume a fictional shared bus supplies at most one full data beat per cycle. Over ten eligible cycles a CPU requests six beats and a device requests six beats. Demand is twelve; no more than ten can be supplied in those ten cycles. At least two requested beats cannot be served within that interval even if all ten cycles carry payload. The exact split is unknown without a scheduling contract. This is the same aggregate-bound reasoning as the preceding lesson's 5 GB/s demand on a 4 GB/s shared link. Do not assume equal allocation.

### 10.2 Multiplexing and the role of timing

**Multiplexing** uses the same communication resource for different information at different times or under a defined selection rule. A historical design might carry address bits during one phase and data bits during another on the same physical signals, with controls specifying the phase. The target must interpret the bits according to context. Multiplexing can reduce the number of physical paths but may introduce extra phases or timing constraints. The exact relationship between physical wires and logical signals depends on the interface, not merely on whether information represents an address or data.

As a paper example, a fictional 8-bit shared signal group transmits address `00101010` in phase A and write data `11000011` in phase D. The meaning comes from the phase label, so using the same physical group does not make the address equal to the data. Do not infer a specific historical bus protocol or universal address-latch implementation. The original eight-bit bus used distinct logical groups for teaching clarity.

## 11. Modern point-to-point and packet-based interconnects

Modern systems often replace a common parallel bus with multiple links and switching or routing structures. A point-to-point link joins two ports; a switch can connect more than two endpoints through a collection of such links. PCIe is one example of a serial, packet-based, point-to-point interconnect that uses lanes and may connect through switches. The next lesson covers lane widths and generations. Within an SoC there may instead be a fabric that communicates among cores, memory controllers and I/O controllers. Do not assume the same protocol applies to every interconnect.

```text
[Host / root port] <==== serial link ====> [switch]
                                         /       \
                               serial link       serial link
                                     /               \
                               [GPU endpoint]   [SSD endpoint]
```

In this functional drawing, each line is a communication link. It is not a group of parallel address/data/control buses. An independent logical path can traverse several links; different endpoints may share the link to the host. Multiple links can be active at once, but routing and resource contention can still restrict achieved throughput.

### 11.1 How packet fields carry the same logical information

A **packet** is a structured unit of communication with fields whose meaning is defined by a protocol. Some packets contain requests with address information; some carry payload; others carry responses or control metadata. Not every packet contains all three categories. A fictional packet representation could contain an operation type, target address and optional payload:

```text
Abstract logical message (NOT an actual PCIe packet layout)
+------------------+------------------+---------------------+
| operation / type | target / address | optional data bytes |
+------------------+------------------+---------------------+
     control           address               data

Serial physical link: encoded sequence of symbols/bits over time
```

On a read, a request may carry an address and operation type without data payload; a later response carries the value and information relating it to the request. On a write, a request may carry both the destination and the data. Some real protocols use posted writes, which do not return an individual transaction-layer completion; lower-layer acknowledgment, protocol acceptance and final device action are distinct concepts. In real PCIe terminology, Transaction Layer Packets (TLPs) carry transactions, including applicable request and completion types. The example above is deliberately not an actual TLP format, does not specify field widths and must not be used to generate packets.

The earlier bus's abstract READ, WRITE and completion roles remain useful for reasoning about a system, but the physical implementation has changed. Information is encoded and communicated according to the link and transaction protocol. A CPU load may be served by a cache with no external memory request, or may traverse a memory fabric after address translation. A device request may traverse host bridge logic or an interconnect switch. Software cannot assume it directly controls physical link signals.

### 11.2 Request/response channels and flow control

An interconnect may define separate logical channels, for example, read addresses, read data, write addresses, write data and write responses. Some channel protocols use a valid/ready handshake to transfer information on a defined event. A valid/ready beat handshake says the channel transfer has occurred, not necessarily that the whole application operation is finished. This is an example of why real control semantics must be read from the relevant protocol instead of applying one fictional `ready` definition to everything.

Flow control is a mechanism that limits sending when downstream resources cannot accept more traffic. Backpressure describes the resulting pressure to pause or reduce upstream traffic. A receiver with a full buffer may withhold availability until space is freed, using whatever mechanism its protocol defines. Arbitration decides who may use a shared resource; flow control constrains when a receiver/path can accept traffic. They can work together. A switched network may have several independent transfers while a shared egress port or uplink is saturated. A fast endpoint alone cannot eliminate an upstream bottleneck.

| Dimension | Shared parallel teaching bus | Point-to-point packet example |
|---|---|---|
| Physical organization | Common signal resource shared by participants. | Dedicated link between two ports, possibly routed through switches. |
| Address/data/control | Separate logical groups in our simple model. | Encoded fields and protocol messages; not necessarily separate wires. |
| Timing | Abstract clocked steps and shared data direction. | Protocol-defined signaling, framing, timing and flow control. |
| Concurrency | One outstanding operation in the supplied model. | May allow several outstanding operations and multiple active links. |
| Resource conflict | Arbitration on shared bus. | Arbitration/routing and flow control on shared links, queues and targets. |
| Bandwidth | Width × effective full beat rate under assumptions. | Depends on lane rate, width, encoding, framing and protocol; studied next. |

## 12. Engineering applications, limitations and trade-offs

Memory controllers serve processor requests using an interface to RAM. A storage controller or NIC exchanges commands and data through a system interconnect. A GPU may be integrated in an SoC or connected by PCIe. All involve selecting destinations, conveying data and coordinating operations. The precise electrical signals and transaction formats differ. For example, a normal CPU load uses a memory address, while a file read is a software operation involving the operating system and storage stack. Do not assign a disk block number directly to CPU address wires.

Wider parallel paths can carry more data per beat but may require more routing resources, pin budget and careful synchronization. Faster signaling can impose electrical, thermal and design challenges. Serial links can achieve high aggregate rates with relatively few pairs and scale by using multiple lanes, but require encoding, framing and protocol logic. Dedicated links can improve concurrent access; sharing resources can reduce cost or complexity but introduce contention. More integration can reduce some board-level communication and still leave internal fabrics and memory channels as bottlenecks. No design is always faster merely because it is serial, parallel, wider or newer.

| Later engineering work | Why this lesson matters |
|---|---|
| Software / backend engineering | Reason about data location, copying, buffer access and the distinction between an operation and its completion. |
| Data engineering | Recognize transport ceilings and distinguish data availability from transfer demand. |
| DevOps / SRE / platform engineering | Distinguish CPU utilization, I/O waiting and shared-path bottlenecks; document unknowns before tuning. |
| Distributed systems | Transfer the intuition of request/response, shared resources, queueing and backpressure without equating network protocols with hardware buses. |
| ML and deep learning | Explain why a fast accelerator may wait for inputs and why memory bandwidth can constrain data movement. |
| MLOps / AI infrastructure | Compare system topologies, host-to-device paths and actual negotiated interface capabilities before selecting equipment. |

A hardware performance diagnosis begins with a defined path and comparable measurements, not a theoretical rate alone. For example, a data-loading pipeline may read storage, move data through RAM and transfer batches to an accelerator. Each segment can have a different data rate, setup overhead, concurrency and memory boundary. A future engineer must identify the actual limiting resource; this beginner lesson does not prescribe real benchmark tools, device tuning, or procurement recommendations.

## 13. Guided paper practice

Use a notebook page or a small local text file in the existing learning workspace. Start with the supplied fictional bus. Do not use any memory viewer or real device address. The goal is to produce your own diagrams and predict state before consulting the solutions.

### Activity A — reproduce the read/write trace

1. Draw the CPU, decoder and selected RAM with the three logical information categories. Label the arrows for a read and again for a write. Explain which participant supplies the data in each case.
2. Write `M[0x2A] = 0x15`. Convert all three values in the supplied example (address, initial value, replacement value) into binary and decimal.
3. Construct three transaction rows in the following order: read, write `0xC3`, read. In each row include address, operation, valid/completion, data value, data direction and before/after RAM state. Compare with section 7 only after predicting.
4. Confirm the final state and explain why no other RAM byte changes under the model's assumptions. Label the supplied input SYN and your calculations CALC.

### Activity B — two independent calculations

Draw two separate boxes, an address field and a data field. For `n = 12` and `w = 16`, calculate address capacity, maximum address, bytes per beat and ideal throughput at 50 million full beats/s. Then calculate the different `w = 32` at 100 MHz case with exactly one full beat per cycle. Write the assumptions and units in every step. Explain why the second result does not require a particular address width. Repeat with 10 address bits and a 24-bit data path at 20 million full beats/s. Reference for that new case: `2^10 = 1024 B = 1 KiB`; max `0x3FF`; 24/8 = 3 B/beat; 60 MB/s. This 24-bit width is a synthetic arithmetic example, not a claim about a commercial interface.

### Activity C — compare topologies and a contested resource

Draw a shared bus with a CPU and second possible initiator. Include the arbitration role, a memory target and a device target. Then draw a root port, a switch and two endpoints. Mark an upstream link that both endpoints may share. Draw a conceptual read request and response on the packet path. Label operation/address/data fields logically, not as physical PCIe wire bundles. Explain why two endpoints may still contend for a common uplink. Write at least one assumption and one UNKNOWN (for example, actual hardware arbitration policy unknown). Do not run any live transaction.

### Activity D — learning-notes entry and evidence

Use [learning-notes.md](learning-notes.md), topic 02, to record your own explanation, original diagrams and three transaction rows; the eight- and twelve-bit address calculations and 32-bit beat-rate example; source register navigation for this topic; uncertainty and correction history; self-score and a fresh review date. All supplied scenarios are SYN; your predicted results are CALC. DOC applies to verified mechanisms, not to claims about an uninspected device. Leave all actual-observation fields blank or UNKNOWN where appropriate. Revisit after 1–3 days and before module 19 as required by the notebook. No fabricated learner result is included in this lesson.

| Worksheet field | Your entry |
|---|---|
| Case ID / date / evidence class | ___ |
| Address field width / byte-addressability assumption | ___ |
| Data field width / transfer-rate assumption | ___ |
| Request address / operation / valid | ___ |
| Data direction / payload | ___ |
| Completion meaning and direction | ___ |
| State before / after / changed locations | ___ |
| Calculation with units / comparison | ___ |
| Unknowns / discrepancy / correction | ___ |
| Retest result / self-score | Pending |

## 14. Common mistakes and how to correct them

| Misconception | Correction and diagnostic question |
|---|---|
| The address is the data value. | The address selects a location. Can the same address return different values after a write? |
| Eight address bits mean eight bytes of RAM. | Eight bits encode 256 positions in a full byte-addressed space. Which positions are actually mapped? |
| Highest address is `2^n`. | Zero is included, so the highest is `2^n − 1`. Count a two-bit range explicitly. |
| Address width equals data width. | A 12-bit address and 16-bit data path are independent. Calculate capacity and bytes per beat separately. |
| A read sends data from CPU to memory. | The request goes to memory, the returned payload goes back to CPU. Name each direction. |
| Ready always means a device operation has finished. | Meaning is defined by the protocol; our simple model stipulates completion. Identify the actual boundary. |
| 100 MHz means 100 MB/s. | Convert clock to beat rate using a stated relationship and multiply by bytes per beat. |
| An eight-bit path transfers eight bytes per beat. | Divide bits by eight; it carries one full byte in this model. |
| All possible addresses contain RAM. | Address-space capacity is not installed/usable memory. Consult the mapping. |
| PCIe has separate physical address, data and control buses. | Logical information is carried in encoded protocol fields on serial links. |
| Switching eliminates contention. | A shared egress, uplink, target or memory controller can be oversubscribed. |
| Completion of a RAM write proves storage durability. | Different memory/storage operations have different completion contracts. |
| A synthetic rate is a measured throughput. | Label model inputs SYN and results CALC; actual measurements require valid OBS evidence. |

## 15. Independent assessment (answer before opening the key)

Use the conventions of this lesson. Unless stated otherwise, all scenarios are fictional, byte-addressed and refer to ordinary RAM. Explain reasoning and units, not just the result. Keep the first attempt even if it is wrong.

1. Explain address, data and control information in your own words. Give the direction of each category for one read and one write, including completion.
2. A 6-bit address field selects byte positions. Compute the number of patterns, capacity and highest hexadecimal address. If RAM occupies `0x00–0x1F`, how many bytes are ordinary RAM?
3. A 14-bit byte-address space is fully representable. Compute its capacity in bytes and KiB and the maximum hexadecimal address. Does this prove the same installed RAM capacity?
4. In the eight-bit model, `M[0x35] = 0xA6`. Predict a read, write of `0x19`, then read. Convert the address and both data values to decimal and binary. Show the data directions and final RAM state.
5. Compute the ideal one-way payload ceiling of a fictional 32-bit data path supporting exactly one full beat per clock at 80 MHz. Give B/s and MB/s.
6. A 16-bit path supports 60 million full beats/s; what is its ideal byte rate? Can you infer its address width or clock frequency?
7. A 64-bit path has 25 million full beats/s. In a given modeled interval only 80% of opportunities carry full data beats. Calculate ideal and effective modeled MB/s. Identify the assumption about utilization.
8. Explain why 64 KiB of address-space capacity and a 16-bit data path are independent. Contrast a byte-addressed model with a hypothetical word-addressed model.
9. Draw a shared bus with two potential initiators and a switch with two endpoints. Name the shared resource in each and explain why neither diagram proves fair allocation.
10. Explain what multiplexing means. Compare an address phase and a data phase using the same eight-bit signal group with a packet link conveying address and payload fields.
11. A real interface's ready indication says a request beat was accepted. Does it prove a device operation or durable storage write completed? Explain why our toy convention cannot be generalized.
12. Two devices request 3.5 and 2.5 GB/s in the same direction across a shared 5 GB/s uplink. Find total demand, excess demand and maximum combined rate under the assumptions; can individual achieved rates be inferred? Label the evidence types.

### 15.1 Reference answer key and reasoning

1. Address identifies location or endpoint, data conveys the value, control conveys the operation and coordination. CPU → target address/read request; target → CPU data/response for read. CPU → target address/write request and data; target → CPU completion for write. Distinguish logical categories from wire count.
2. `2^6 = 64` byte positions = 64 B. Max `63 = 0x3F`. `0x00–0x1F` inclusive contains 32 B. The remaining 32 positions need not be RAM.
3. `2^14 = 16,384 B = 16 KiB`; max `16,383 = 0x3FFF`. This is an address-space count, not installed memory.
4. `0x35 = 53 = 00110101`; `0xA6 = 166 = 10100110`; `0x19 = 25 = 00011001`. First read: RAM → CPU `0xA6`, no state change. Write: CPU → RAM `0x19`, location changes to `0x19`. Final read: RAM → CPU `0x19`; final state `M[0x35] = 0x19`. Request and completion directions stay CPU → target and target → CPU respectively. No other bytes change.
5. `32/8 = 4 B/beat`, `80 × 10^6 beats/s`; `320,000,000 B/s = 320 MB/s`.
6. `16/8 = 2 B/beat`; `2 × 60 × 10^6 = 120 MB/s`. Neither address width nor interface clock frequency can be inferred without additional assumptions.
7. `64/8 = 8 B/beat`; ideal `8 × 25 × 10^6 = 200 MB/s`; effective `200 × 0.8 = 160 MB/s`. Assumes the given fraction refers to full payload beat opportunities in the same interval and direction, with other opportunities carrying no payload.
8. In the byte-addressed model a 16-bit address field has `2^16 = 65,536` byte positions; a 16-bit data path provides two B per full beat. Neither implies the other. In a hypothetical word-addressed model with each address selecting a distinct two-byte word, 16 address bits could instead identify 65,536 words (131,072 B = 128 KiB). This is not the byte-address convention of the required examples.
9. The shared bus may grant only one initiator access at a time under the specified model. The switch has point-to-point links, but both devices may share the upstream link. A topology alone does not specify arbitration or queue policy, transaction lengths or actual traffic.
10. Multiplexing gives different meanings to a common resource in different phases or selection contexts. The same eight bits may be interpreted as address or data in two phases. Packet protocols carry logical metadata and payload on encoded links; do not call these physical bundles of address/data/control wires.
11. No. Acceptance of a request beat is a channel event, not a universal final-completion guarantee. A real protocol may return a separate response, use posted transactions, or require a different completion or durability check. The fictional single-master RAM model explicitly defines completion as its RAM operation finishing.
12. Demand = 6 GB/s; excess = 1 GB/s; maximum combined rate at most 5 GB/s under same-direction and comparable-rate assumptions. Specific per-device rates unknown without scheduling and other constraints. Inputs SYN, results CALC, actual rates UNKNOWN unless independently observed.

## 16. Mastery and independent retest gate

All core competencies must reach score 2 independently: 0 = unable or incorrect, 1 = incomplete or guided, 2 = correct independent explanation, calculation or diagram. Pending means not yet assessed. Safety and evidence integrity are separate vetoes; never average away a gap or substitute a theoretical example for actual observations. This topic's practical assessment is paper-only, consistent with the module's approved fallback. No live hardware evidence is required.

| Competency | Independent acceptance condition | Remediation if not met |
|---|---|---|
| C1 — Communication roles | Correctly identify three categories, directions and completion meaning. | Redraw read and write as three separate rows; retest with a new address/value. |
| C2 — Read/write state trace | Predict a fresh read/write/read including the before/after byte and preserved state. | Review address decoding and state; redo using another RAM address. |
| C3 — Address-space calculation | Correctly calculate two new byte-address capacities, maxima and a mapped-range count. | Enumerate two-bit patterns; retest with fresh widths and range. |
| C4 — Data-path rate | Correctly derive a fresh beat-rate example with explicit units, clock/beat assumption and limitations. | Convert bits to bytes before rate multiplication; solve a fresh width and rate. |
| C5 — Topology and contention | Draw both shared and point-to-point paths and explain arbitration, packet fields and unknown allocations. | Return to lesson 01, redraw edges, identify shared resources and try another topology. |

**Fresh mastery case — keep the solution hidden until you finish:** In a fictional byte-addressed system with ten address bits, ordinary RAM is `0x000–0x17F` and the remaining region is unspecified. At `0x12C` an ordinary RAM byte initially contains `0x5A`. Read it, write `0xB1`, and read again. Draw address/data/control direction and label the completion semantics. Calculate the ten-bit space and maximum address, RAM range count, and a second fresh full address space of 18 bits. A separate 16-bit data path can transfer one full beat per cycle at 40 MHz; calculate the ideal MB/s. Draw a shared bus and point-to-point switched version. Explain which details are UNKNOWN for any actual computer.

Reference checks after independent attempt: ten bits give 1024 B (1 KiB), highest `0x3FF`; ordinary RAM `0x000–0x17F` includes 384 bytes; `0x12C` is inside the range (300 decimal). First read returns `0x5A` (90), write changes it to `0xB1` (177), final read returns `0xB1`; ordinary RAM write completion and other locations unchanged under the model. Eighteen bits give 262,144 B = 256 KiB, max `0x3FFFF`. Sixteen bits give 2 B/beat and 40 million beats/s, so 80 MB/s. The diagrams must show logical direction, a shared resource and serial packet links rather than three physical PCIe bundles. Unknowns include actual link parameters, physical routing, address mapping and arbitration policy. Inputs SYN and derived answers CALC.

If any answer is guided, score 1 and perform another fresh case with different addresses, widths and rates. If incorrect or absent, score 0, revisit the relevant section, preserve the initial error and correct it independently. A self-review can use hidden answers and a fresh variation; do not claim independent expert review if none occurred. Record each competency, date, evidence reference, unknowns and revisit condition in the notebook. Continue only after all five topic competencies reach score 2 and both vetoes are clear; this is a topic gate, not a module completion award.

## 17. Summary and handoff

Address identifies where, data identifies what value, and control coordinates the operation. These are logical information roles. The fictional eight-bit parallel bus demonstrates a complete ordinary RAM read, write and readback. Address width determines representable positions under the addressability assumption; data width determines bytes per full beat. Ideal directional bandwidth is width in bytes multiplied by an explicitly defined full beat rate. Real throughput depends on additional constraints. Shared buses require coordinated access, and switched links can still share resources. Modern serial packet interconnects encode the same kinds of information according to specific protocols rather than requiring three physical signal bundles.

Return to [README.md](README.md) for module navigation, prerequisite and safety rules. Record this lesson's evidence in [learning-notes.md](learning-notes.md) and revisit mistakes after 1–3 days. The prior lesson [01-motherboard-chipset-soc-and-component-connectivity.md](01-motherboard-chipset-soc-and-component-connectivity.md) supplies the physical topology. The next lesson [03-pcie-lanes-generations-and-bandwidth.md](03-pcie-lanes-generations-and-bandwidth.md) specializes the rate and shared-resource reasoning to PCIe lanes, generations, encoding and negotiated link capabilities. It is scheduled for separate development. Do not apply the fictional parallel-beat formula directly to a PCIe generation. Later lessons address controller registers, interrupts, DMA and driver binding; do not attempt actual register access or protocol implementation here.
