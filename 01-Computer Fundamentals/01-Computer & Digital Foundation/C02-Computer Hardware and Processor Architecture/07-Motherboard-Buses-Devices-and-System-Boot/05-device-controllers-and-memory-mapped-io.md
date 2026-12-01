# 05 — Device Controllers and Memory-Mapped I/O

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/` (Stage 0)  
**Category:** `C02-Computer Hardware and Processor Architecture/`  
**Module:** `07-Motherboard-Buses-Devices-and-System-Boot/`  
**Instructional version:** 1.0  
**Learning mode:** theory, paper-based modeling, independent practice and mastery verification.

[Module orientation](README.md) · [Learning notebook](learning-notes.md) · [Previous lesson: USB and device interface basics](04-usb-and-device-interface-basics.md)

## 1. Introduction: why a device needs a controller

Imagine an application requesting eight bytes from a storage device. The CPU (central processing unit) executes the application's instructions, but it does not directly manipulate the electrical signals inside the storage medium. A device needs a mechanism that accepts requests, manages the operation and reports its outcome. That mechanism is a **device controller**: hardware logic that translates a defined interface into device-specific behavior.

For example, a storage controller may interpret a request to retrieve data, organize work internally and notify software when a result is available. A network controller manages transmission and reception; a USB (Universal Serial Bus) host controller coordinates transfers on USB links. The exact division of work depends on the device and platform. Some controllers include their own processors and firmware; others consist largely of dedicated logic. Several controller functions may reside in one integrated chip. None of these facts means that a controller is an operating system or a device driver.

**Memory-mapped input/output (MMIO)** is a way to give software access to hardware resources through selected addresses in a CPU-accessible address space. A processor load or store directed to a mapped device resource can communicate with a controller rather than reading or writing ordinary working memory. The key is not the numerical appearance of an address: the system's map, permissions, access type and device contract determine its meaning.

This lesson brings together the CPU load/store model, memory hierarchy, buses, PCI Express (PCIe) and USB. It introduces one precise fictional controller, `EduIO-v1`, reused in later lessons and practical work. You will reason about its registers, calculate addresses and trace state transitions on paper, not program a real device.

## 2. Prerequisites and readiness

| Prerequisite | Required recall | Independent entry question |
|---|---|---|
| Module 00 | Safety, evidence and mastery conventions | Why is a fabricated observation unacceptable? |
| Module 02 | Hexadecimal, bits, bytes and bit fields | Convert 0x20 to decimal; how many bytes in 32 bits? |
| Module 03 | Register state and control signals | What makes a register different from a transient signal? |
| Module 04 | CPU load/store and effective address | Distinguish address from data for a store. |
| Module 05 | Byte addressability, alignment, cache and RAM | What addresses comprise four bytes starting at 0x0100? |
| Module 06 | Storage controller, interface versus persistence | Does a command being accepted prove a persistent write completed? |
| Lessons 01–04 | Connectivity, address routing, PCIe and USB | Explain why a device can be connected but require software initialization. |

Attempt these before checking: fabricated observations conceal what is unknown; 0x20 = 32, 32 bits = 4 bytes; a register holds state, a signal communicates a value or event; a store specifies both a destination and a value; the four byte positions are 0x0100–0x0103; acceptance and durable completion are different; connection alone does not ensure resource configuration, driver binding or operational readiness.

Use the 0/1/2 scale: 0 unable or incorrect, 1 partial or guided, 2 independently correct with explanation. If any prerequisite is below 2, revisit the corresponding material, then answer a different example without the key. Do not prefill your scores.

## 3. Learning objectives and scope

On completion, independently explain the role of a device controller; distinguish driver, device firmware, controller registers, CPU registers and RAM; trace ordinary memory and MMIO operations; calculate all EduIO-v1 register addresses and validate inclusive destination intervals; interpret access permissions and status bits; trace the controller from idle to busy to done to acknowledged; distinguish completion from command acceptance; and explain why actual register access is outside this module.

| Depth | Required content |
|---|---|
| M — master now | Controller and device roles; RAM versus MMIO; address arithmetic, permissions, alignment, buffer range, state transitions and side effects; safety and evidence |
| I — introductory | PCI Base Address Registers (BARs), CPU physical/virtual mappings, device-visible addresses, ordering, posted writes and memory attributes |
| D — defer | Device-register programming, memory barriers, kernel driver development, real mappings, IOMMU configuration, device-specific protocol implementation and exception handling |

You do not need programming, administrator access, a hardware purchase, BIOS access or a debugger. This lesson establishes a functional contract, not a circuit implementation, PCIe specification implementation or driver-writing tutorial.

## 4. Safety and evidence integrity

**All register accesses, addresses, commands, interrupts and data transfers in this lesson are paper-only.** The hexadecimal values are invented. Do not attempt to translate them into actual host addresses, execute them as commands, write scripts against devices or access real physical memory. Even a real register read can change device state. Never use a debugger, raw memory device, privileged utility, kernel module or arbitrary mapping to perform these exercises.

Do not open or disassemble the computer or power supply, touch energized parts, install drivers, change device or firmware settings, alter boot order, change platform security, reboot, force link speeds, modify power/cooling limits or perform stress tests. No privileged operations. Stop on unexpected warnings, permission prompts, abnormal heat, noise, smell or instability; do not attempt repair. No live register observations are necessary. Paper practice satisfies this lesson's practical requirements without penalty.

Use only ordinary notes in the existing learning workspace. For any optional inventory activity in the module, follow the root README: existing authorized utilities in normal user mode only, one pass plus one repeat for a non-sensitive field, less than two minutes per attempt and less than fifteen minutes overall. Do not expose serial numbers, unique paths, usernames, MAC addresses, keys, firmware secrets or personal data. Keep total notes small (suggested under 5 MiB). Do not invent observations if something is unavailable.

| Label | Meaning in this lesson |
|---|---|
| SYN | Supplied or authored synthetic model, data or specification |
| CALC | Result derived from explicitly stated assumptions, including a paper trace |
| VENDOR | Actual published manufacturer specification with model and source |
| OBS | Genuine learner observation, with scope, date and evidence |
| UNKNOWN | Missing, unreported or unverifiable information |
| DOC | Mechanism supported by authoritative documentation |

No supplied EduIO result is an OBS. A verified calculation is still CALC. Record your own reasoning and errors in `learning-notes.md`.

## 5. Device, controller, driver and firmware

A **device** supplies a capability: retaining information, receiving data, capturing an image, displaying pixels or performing computations. The **controller** exposes operations to the host and coordinates the hardware activity that implements those operations. A **driver** is software that knows how to use the documented interface under the operating system's rules. **Device firmware** is software that runs within a device or controller environment, where present. It is not the host operating system's driver. A **buffer** is a region holding data temporarily; a **queue** organizes outstanding requests or results.

Consider a generic data retrieval request. Application software asks the OS (operating system) for a service. The operating system's storage or I/O stack arranges the request; a driver configures the controller or places a command into a queue. The controller then coordinates activity with the underlying device and reports a result. The OS and driver verify the outcome and make the result available according to their interfaces. The CPU executes software instructions; a controller can independently move information or operate hardware after being instructed to do so. This flow abstracts details such as caching, scheduling, error handling and access control.

```text
Logical responsibilities, not a physical wiring diagram

 Application
     | service request / result
 Operating system I/O stack
     | driver API and resource ownership
 Device driver (software executing on CPU)
     | control / status / notifications
 Controller (hardware, possibly with firmware)
     | device-specific operations
 Device function

 Data buffers may reside in system RAM or device memory.
 A payload path need not pass through every software layer as copied bytes.
```

| Component | Example role | Not equivalent to |
|---|---|---|
| CPU | Executes operating system and driver code | Entire controller subsystem |
| Device controller | Schedules device operations, maintains state | Host software driver |
| Device firmware | Local device initialization and control logic, if present | Host operating system |
| Device driver | Mediates access, submits work and interprets results | Physical connector |
| RAM | Holds working data and buffers | Controller command interface |
| Interconnect | Routes transactions between components | Device-specific policy |
| Application | Requests a supported service | Owner of arbitrary device registers |

A USB controller on the host side can manage several ports. A USB peripheral also has its own device-side logic; a storage bridge can translate between interfaces. Likewise, PCIe is a communication mechanism rather than a promise that all connected devices implement the same operations. A GPU, a network adapter and a storage controller use different contracts even if all are PCIe endpoints. A single device may expose multiple logical functions or resources.

## 6. Registers, state and the controller interface

A register in this context is a hardware-defined interface location that exposes or influences controller state. CPU architectural registers hold values for CPU instruction execution; device registers belong to another component. Reading one does not mean reading the CPU's general-purpose register file. Real device registers may hold a value, expose a live status, accept a command, return an element from a queue or trigger a state change. They are not necessarily implemented by an ordinary array of independently stored bytes.

A status register can tell software whether work is ready, active or completed. A control register can select a supported mode. A command register or doorbell can notify hardware that work is available. A data register may provide a small value or access to a data stream. More complex devices use command descriptors and queues in RAM, with relatively small mapped regions used for notification and configuration. A single store to a command register is not automatically a transfer of the entire payload.

| Interface role | Conceptual purpose | Important caution |
|---|---|---|
| Status | Observe condition or result | Some real reads consume or clear information |
| Configuration | Describe parameters of an operation | Valid fields, ranges and write order are device-specific |
| Command / doorbell | Notify device of requested work | Acceptance is not completion |
| Data / queue | Carry a value or reference work items | Width, ownership and synchronization depend on the contract |

Access permissions describe what actions are supported. Read-only (RO) means software may read but cannot use a write to set the defined value; write-only (WO) means no defined software read result in this contract; read/write (RW) means both are defined, subject to constraints. An actual device may ignore an unsupported access, signal an error, have undefined behavior or perform an unexpected action. Do not assume the response from a different device's documentation. Reserved bits also require device-specific treatment. In this lesson only, the defined STATUS reserved bits read as zero.

## 7. How memory-mapped I/O works

The CPU issues a memory-access request with an address and operation, and with data for a write. The system maps/routes the transaction to a target. If it targets ordinary RAM, the memory subsystem provides or updates data. If it targets a mapped device register, the controller interprets that request according to the device's interface definition. The CPU's ordinary load/store abstraction can therefore be used to communicate with a controller, but the semantics differ.

The original functional diagram is reproduced below. It shows CPU/driver involvement and address-based routing, not literal bus wires or unrestricted access by all software.

```text
 [CPU / privileged driver]
    load/store + address
            |
  [interconnect/address routing]
      /                    \\
 [RAM: ordinary data]     [controller: MMIO register bank]
                            | command/status/data
                           [device]
```

A CPU memory access may be translated from a virtual address to a physical address before routing. In a modern operating system, device resources normally require appropriate mapping, permissions and device-aware access operations. The system may apply memory attributes controlling caching, speculation and ordering. Do not assume an ordinary pointer can access a device merely because a number resembles its physical address. Neither the presence of a resource nor knowing an address grants authority to access it.

### 7.1 Ordinary RAM versus MMIO

| Property | Ordinary working RAM (simplified) | Device MMIO (general) |
|---|---|---|
| Address meaning | Location in mapped working memory | Device resource selected by address mapping |
| Read | Returns data, normally without a device-specific read action | May return state or consume information |
| Write | Updates data, subject to memory model and permissions | May configure hardware, notify it or initiate a command |
| Caching | Ordinary RAM commonly cacheable | Device-specific memory attributes; control registers commonly mapped as device/uncached memory |
| Access sizes | Architecture and memory-region rules apply | Device may require particular access width and alignment |
| Ordering | CPU and language memory models apply | Additional device and interconnect ordering requirements |
| Completion | Memory operation semantics, not persistence guarantee | Transaction delivery and device operation completion can differ |

Some device memory regions, such as suitable graphics buffers, may use different mapping attributes from control registers; it is not true that every possible MMIO region is universally uncached or identical. The OS and driver use the platform-appropriate access mechanisms rather than treating arbitrary I/O as a normal array.

### 7.2 Memory and I/O address spaces

A physical address space is a set of addresses interpreted by the system, not necessarily a continuous region of installed RAM. Some ranges select RAM, others select devices, and others may be reserved or unmapped. A separate I/O port address space exists on some architectures (for example x86); such accesses use architecture-specific mechanisms. MMIO places device resources in the memory-addressing system instead. This distinction is introductory; no port or memory access instructions are to be executed.

```text
Application virtual address ---- CPU translation ---- CPU physical address
                                                        |
                                         address map / host bridge
                                           /                   \
                                       RAM                  device resource

Device-visible bus/DMA address ---- platform mapping ---- RAM buffer
```

These are different address domains. A CPU virtual address is not a device-visible direct memory access (DMA) address; a bus address need not numerically equal a CPU physical address. A host bridge or an IOMMU (input/output memory management unit) can translate or constrain device transactions. Lesson 07 develops the conceptual DMA path. In EduIO only, the buffer destination uses a deliberately simplified identity mapping; the address in DEST directly refers to modeled RAM. Do not generalize that assumption to actual platforms.

### 7.3 PCI Base Address Registers (BARs): introductory awareness

During discovery, platform software identifies PCI device functions and their address resources. PCI configuration space contains resource descriptors, including BARs that identify memory or I/O resource windows and related properties. Firmware and/or the OS allocates or manages suitable address ranges, and the driver uses the OS-provided resource information and approved mapping/access interfaces. A mapped memory BAR may expose device registers or other device memory, depending on that device.

A BAR is **not** the entire register bank, not a buffer of payload bytes and not itself a guarantee of application readiness. The address visible to the PCI device can differ from the CPU physical address of the resource. Drivers must use the proper resource and access semantics for their platform. For example, if a *fictional* controller's resource base were 0x9000 and a defined register offset were 0x08, the modeled address would be 0x9008. The offset alone (0x08) is not the mapped address. That example does not describe a real PCI BAR or instruct you to find or configure one. EduIO's fixed resource at 0x8000 is stipulated, not discovered or allocated by real PCI software.

### 7.4 Ordering, access widths and posted writes

Think of three distinct moments: software issues a request; the target receives/accepts the request; the hardware operation completes. On some interconnects, including PCIe memory writes, a posted write allows CPU execution to continue before the transaction has reached its target. Even if delivery is confirmed, the device may still be performing the operation. A driver must follow the documented ordering and completion protocol; a documented safe read may be used in particular real systems to establish delivery of earlier writes, but not every read is safe and no generic read proves work is complete.

```text
Software issues command --> transaction delivered --> device accepts work
                                                         |
                                                     device busy
                                                         |
                                                   operation complete
                                                         |
                                             completion indication / result
```

On actual devices a write may be queued, a read may block or have a side effect, and access widths and byte ordering can be important. Memory barriers and mapping APIs are advanced topics for later study; do not implement them here. EduIO uses ordered, full-word, atomic abstract transactions and a separately stipulated completion event, with no posted-write delay in the teaching model. Atomic here describes the simplified visibility of one modeled transition, not a guarantee of real transfer atomicity.

## 8. The common synthetic controller: EduIO-v1

The following contract is the authoritative teaching model for lessons 05–08 and subsequent paper laboratories. It is deliberately not a real device register map, a hardware standard, source code or a set of runnable commands. All addresses and values are SYN; derived answers are CALC.

**Shared synthetic controller contract used in lessons 05–08 and guided lab.** Named `EduIO-v1`, not actual hardware or runnable instructions. 16-bit byte-addressable CPU physical space (0x0000–0xFFFF). RAM subset 0x0000–0x7FFF; controller resource 0x8000–0x800F. Each defined register is one aligned 32-bit word (four bytes); model values and effects are below. Unlisted addresses and partial/unaligned accesses are invalid in this model. Assume little endian only for hypothetical byte layout; transactions in the exercise use full 32-bit values. All actions are abstract trace labels. The device has a fictional read-only source of 16 bytes.

| Register | Offset | Address | Model semantics |
|---|---:|---|---|
| STATUS | +0x0 | 0x8000 | read only: bit 0 DONE; bit 1 BUSY; other bits zero; reads have no side effects in this model |
| DEST | +0x4 | 0x8004 | read/write: RAM destination base, aligned to four bytes; must be entirely inside modeled RAM |
| LEN | +0x8 | 0x8008 | read/write: transfer length in bytes; allowed values 4, 8, 12, 16 |
| CMD | +0xC | 0x800C | write-only: 1=START; 2=ACK; others invalid |

Initial: STATUS=0, DEST/LEN=unset, no pending completion event, RAM destination bytes initialized to zero in fixture. START is allowed only in idle state with valid destination/length and no pending DONE. It sets BUSY=1 and DONE=0. Model finishes later: copies LEN bytes from device source to RAM destination, sets BUSY=0, DONE=1, raises one pending interrupt if interrupt mode enabled. ACK when DONE=1 clears DONE and pending event; no new data movement. ACK while busy and starting while busy are invalid; avoid all invalid actions. Interrupt mode is a fixture-level configuration, not a real register. These rules are deliberately smaller than real device protocols. The 32-bit address field is constrained to the model's 16-bit RAM range. No real address semantics follow from 0x8000.

### 8.1 Address-space layout and register spans

The address space has 16 address bits. Every address denotes one byte position, so the number of possible positions is:

$$
2^{16}=65,536\ \text{B}=64\ \text{KiB}.
$$

The highest address is 2^16 − 1 = 65,535 = 0xFFFF. RAM has 0x8000 = 32,768 byte positions (32 KiB). The 16-byte device resource occupies 0x8000–0x800F. Other locations are unassigned in this model; they are not assumed RAM. Register accesses are defined only as aligned full 32-bit operations at the four listed start addresses. The bytes within a register's span illustrate address coverage; an independent one-byte register access is invalid in EduIO. The RAM byte map can be reasoned about independently.

```text
0xFFFF  +------------------------------------+
        | Unassigned / invalid in this model |
0x8010  +------------------------------------+
0x800F  | CMD    (32-bit, start 0x800C)        |
0x800B  | LEN    (32-bit, start 0x8008)        |
0x8007  | DEST   (32-bit, start 0x8004)        |
0x8003  | STATUS (32-bit, start 0x8000)        |
0x8000  +------------------------------------+
0x7FFF  |                                    |
        | RAM (32 KiB; includes buffers)      |
0x0000  +------------------------------------+
```

The address written beside each register row at the upper edge is its last byte; the parenthetical start is the only valid register-access address. The diagram is not to scale.

Let A denote register start address, B denote resource base address, o denote register offset in bytes. The formula is:

$$
A=B+o,\qquad A_{last}=A+4-1.
$$

Here B = 0x8000. Since 32 bits divided by 8 bits per byte equals four bytes, the last address is three bytes after the start. Four nonoverlapping 32-bit registers occupy 4 × 4 = 16 bytes.

| Register | Start (hex) | Start (decimal) | Last byte (hex) | Width | Permission |
|---|---|---:|---|---:|---|
| STATUS | 0x8000 | 32768 | 0x8003 | 32 bits | RO |
| DEST | 0x8004 | 32772 | 0x8007 | 32 bits | RW |
| LEN | 0x8008 | 32776 | 0x800B | 32 bits | RW |
| CMD | 0x800C | 32780 | 0x800F | 32 bits | WO |

Check the alignment of each start by dividing the decimal value by 4 and looking for remainder zero. For LEN, 32776 = 4 × 8194. The resource length is 0x800F − 0x8000 + 1 = 16. A register offset describes relative placement; its value does not represent the contents. A 32-bit field can contain a number larger than this model's 16-bit address space, so field width is not permission to use that number as a destination.

### 8.2 Status-bit interpretation

Bit numbering starts at 0 (least significant). Bit 0 has weight 1; bit 1 has weight 2. DONE and BUSY are logical values 0 or 1. For this model:

$$
\text{STATUS}=1\times\text{DONE}+2\times\text{BUSY}.
$$

| Logical state | BUSY bit 1 | DONE bit 0 | Low two bits | Full 32-bit hexadecimal value |
|---|---:|---:|---|---|
| Idle / acknowledged | 0 | 0 | 00 | 0x00000000 |
| Busy | 1 | 0 | 10 | 0x00000002 |
| Done, not acknowledged | 0 | 1 | 01 | 0x00000001 |
| Invalid/unreachable under the supplied transitions | 1 | 1 | 11 | 0x00000003 |

All other bits are zero. In these valid states DONE and BUSY are mutually exclusive by construction, not a universal hardware law. STATUS=0 does not establish that RAM is empty: it describes current controller state. After ACK, prior payload remains in RAM. DEST and LEN begin unset, not necessarily zero; their values are only known after defined initialization. The contract does not define arbitrary reconfiguration during active or unacknowledged work; do not add such operations to a trace. Use the prescribed setup, wait for completion and acknowledge before initiating another operation.

### 8.3 Buffer bounds and alignment

DEST identifies the first byte of a RAM destination buffer. LEN gives the number of bytes. A valid buffer must satisfy all three conditions:

1. DEST is nonnegative, is within the modeled RAM and is divisible by four.
2. LEN belongs to the allowed set {4, 8, 12, 16} bytes.
3. The last byte DEST + LEN − 1 is no higher than 0x7FFF; compute using ordinary mathematical integers, not wrapped 16-bit arithmetic.

For an allowed positive length L and starting address D, the inclusive interval is [D, D+L−1]. There are exactly L byte positions because the interval includes its first position. The exclusive end is D+L; it can equal 0x8000 for a buffer ending at the last RAM byte. That does **not** make 0x8000 part of the buffer. In contrast, an inclusive end of 0x8000 is invalid.

| DEST | LEN (bytes) | Inclusive end (hex) | Alignment | Length allowed? | Entirely in RAM? | Decision |
|---|---:|---|---|---|---|---|
| 0x0100 | 8 | 0x0107 | Yes | Yes | Yes | Valid |
| 0x7FF8 | 8 | 0x7FFF | Yes | Yes | Yes | Valid |
| 0x7FF8 | 12 | 0x8003 | Yes | Yes | No | Invalid |
| 0x0101 | 4 | 0x0104 | No | Yes | Yes | Invalid |
| 0x7FF0 | 16 | 0x7FFF | Yes | Yes | Yes | Valid |
| 0x7FF4 | 16 | 0x8003 | Yes | Yes | No | Invalid |
| 0x0100 | 6 | 0x0105 | Yes | No | Yes | Invalid |
| 0x8000 | 4 | 0x8003 | Yes | Yes | No | Invalid |

Notice the difference between an aligned address and a valid buffer. 0x7FF8 is aligned, but alignment alone cannot justify a twelve-byte transfer. Converting to decimal confirms this: 0x7FF8 = 32760; 32760 + 12 − 1 = 32771 = 0x8003, which is outside RAM. For an eight-byte transfer, 32760 + 8 − 1 = 32767 = 0x7FFF, exactly the final RAM byte. For an address 0x0101 = 257, dividing by four gives remainder one: the alignment condition fails even though all four bytes would be inside RAM.

A useful equivalent range condition, after verifying positive allowed length, is D ≤ 32768 − L. For L=16 the largest aligned valid start is 32752 = 0x7FF0. This checks the whole interval, not only the first byte.

### 8.4 State machine and transaction rules

```text
                setup DEST and LEN (idle)
                    +-----------------+
                    |                 |
                    v                 |
                 [IDLE: 0] -----------+
                    | START if parameters valid, no DONE pending
                    v
                 [BUSY: 2]
                    | stipulated device completion; payload delivered
                    v
                 [DONE: 1]
                    | ACK after confirmed DONE
                    +--------------------> [IDLE: 0]

STATUS reads do not change these states. Pending IRQ is set only at
completion in interrupt mode and cleared on ACK. It is not another register.
```

This is a state diagram: arrows denote model events, not instructions a learner can issue. The initial controller is idle. START accepts a valid operation, changing BUSY to one. At the stipulated completion event, the model copies LEN bytes from its fixed read-only source to RAM and changes status to DONE. In interrupt mode it also sets one pending interrupt event. ACK is valid in DONE, clears the indication and pending event, and does not copy or erase data. A second START while busy or while DONE remains pending is invalid. ACK while BUSY or before DONE is invalid. Never perform invalid operations even as a real experiment. In paper reasoning, reject them instead of inventing a fault code or further behavior.

The notification mode is selected by the supplied fixture. There is no extra interrupt-enable register in the model. Polling and interrupt mode both use the same STATUS semantics. In polling mode, software notices DONE by checking; in interrupt mode, a completion event is also pending. Detailed timing comes in lesson 06.

## 9. Worked example: the original eight-byte transaction

Use the supplied base 0x8000, DEST = 0x0100 and LEN = 8. The data source is the fixed fictional sixteen-byte sequence used in the later DMA lesson: `10 20 30 40 50 60 70 80 90 A0 B0 C0 D0 E0 F0 01` (hexadecimal bytes). The first eight bytes are copied at completion. No real device access is involved. Model initialization: all eight destination bytes are zero, STATUS=0, DEST/LEN unset, no pending event. Choose polling mode first; repeat the same paper scenario with interrupt mode. No timing is inferred from this sequence.

1. Compute LEN's address: 0x8000 + 0x0008 = 0x8008. Its last byte is 0x800B.
2. Convert destination 0x0100 to 256 decimal. Since 256 mod 4 = 0, alignment is satisfied.
3. Length 8 is allowed. Last byte = 256 + 8 − 1 = 263 = 0x0107. All bytes are inside RAM.
4. Write DEST, write LEN and abstractly submit START using CMD=1. These three logical writes configure and start the transfer, not eight individual CPU data copies.
5. STATUS becomes 2. In the model the buffer is still zero and not considered ready. A STATUS read returns 2 and leaves state unchanged.
6. The device completes later. The first eight source bytes are copied to the destination; STATUS becomes 1. The interrupt event is pending only in interrupt mode.
7. Check DONE, inspect the ready buffer in the model and acknowledge using CMD=2. STATUS becomes zero; buffer remains unchanged by ACK.

| Event (paper trace only) | Target / value | STATUS before → after | DEST | LEN | Buffer state | Pending IRQ (poll / interrupt) |
|---|---|---|---|---|---|---|
| Initial fixture | — | 0 → 0 | Unset | Unset | Eight zeros | No / No |
| Parameter write | 0x8004 ← 0x0100 | 0 → 0 | 0x0100 | Unset | Eight zeros | No / No |
| Parameter write | 0x8008 ← 8 | 0 → 0 | 0x0100 | 8 | Eight zeros | No / No |
| START | 0x800C ← 1 | 0 → 2 | 0x0100 | 8 | Eight zeros, not ready | No / No |
| STATUS read | 0x8000 → 2 | 2 → 2 | 0x0100 | 8 | Eight zeros, not ready | No / No |
| Stipulated completion | Controller copies payload | 2 → 1 | 0x0100 | 8 | 10 20 30 40 50 60 70 80 | No / Yes |
| STATUS read | 0x8000 → 1 | 1 → 1 | 0x0100 | 8 | Payload ready in model | No / Yes |
| ACK | 0x800C ← 2 | 1 → 0 | 0x0100 | 8 | Payload retained | No / No |

The notation `address ← value` denotes a fictional full-word write, and `address → value` denotes a fictional full-word read result. These are not shell commands, CPU assembly or calls to a driver. STATUS is the logical 32-bit value even where shown as a small decimal number. The controller's defined states make the above trace deterministic. An implementation's real scheduling, partial transfer visibility and cache coherence are not simulated. The model makes the final payload available at completion; lesson 07 explains why real devices require synchronization rules.

### 9.1 Byte layout and endianness

Endianness means the ordering of the bytes of a multi-byte value at consecutive byte positions. EduIO assumes little endian only for the hypothetical byte representation of full words. For DEST value 0x00000100, the four bytes in increasing hypothetical register-address order are `00 01 00 00`; for LEN=8 they are `08 00 00 00`. STATUS busy is `02 00 00 00`; DONE is `01 00 00 00`. The following table illustrates representation, not four separate legal reads or writes.

| Full-word value | Byte at start | Byte at start+1 | Byte at start+2 | Byte at start+3 |
|---|---|---|---|---|
| 0x00000100 | 00 | 01 | 00 | 00 |
| 0x00000008 | 08 | 00 | 00 | 00 |
| 0x00000002 | 02 | 00 | 00 | 00 |
| 0x00000001 | 01 | 00 | 00 | 00 |

The payload is a sequence of bytes copied in order, not a numerical 64-bit register. After completion, the address 0x0100 contains 0x10 and 0x0107 contains 0x80. If the first four bytes are interpreted as a little-endian word, the resulting value is 0x40302010; the next four form 0x80706050. The byte order did not change during the transfer. Interpreting the same bytes as a word is a separate operation. Reading the RAM byte at 0x0100 differs from accessing the STATUS word at 0x8000. Address width, access width and stored value are separate facts.

## 10. Engineering relevance and trade-offs

MMIO provides a convenient integration point for processor software and device resources. It can avoid a distinct I/O instruction mechanism in many architectures, while allowing a controller to expose a structured interface. Its convenience also brings constraints: addresses must be allocated and mapped correctly; accesses must respect width, alignment, permissions, ordering and resource ownership; software must understand completion semantics; device failures or invalid configuration can cause errors. A fast PCIe link does not eliminate command setup and synchronization overhead.

In a high-throughput storage or network system, control traffic can be small compared with the payload. A driver may prepare descriptors in RAM and notify hardware once for multiple requests. This can reduce notification overhead, but batching can delay a request and complicate error handling. Repeated status checks may consume CPU time; interrupt-driven completion may reduce idle checks while adding notification cost. Actual design depends on device specification and workload. The next two lessons analyze these choices without implementing a driver.

| Engineering context | Why these concepts matter | Boundary of this lesson |
|---|---|---|
| AI infrastructure / GPU runtimes | Accelerator control, resource maps, queues and completion affect data movement | No GPU register programming or kernel setup |
| Data engineering / storage | Separate request submission, transfer and durability guarantees | No storage command implementation |
| Networking / backend services | Device queues and completion support throughput and latency reasoning | No network driver development |
| DevOps / SRE / platform engineering | Separate detected hardware from correctly initialized and usable services | No privileged diagnosis |
| Security and reliability | Access restrictions, DMA isolation and state validation matter | No arbitrary mapping or protection bypass |

A safe engineering investigation starts with a precise question, such as whether an operation was submitted, accepted, completed or verified. It uses documented interfaces and the evidence those interfaces provide. Do not treat an unavailable low-level register value as a reason to bypass an access restriction. Record UNKNOWN and use an approved alternative. This discipline transfers directly to debugging distributed pipelines, asynchronous APIs and model serving: acknowledgement often indicates receipt or acceptance, not the final outcome.

## 11. Guided paper practice

### Activity A — draw and classify a register map

Draw CPU/driver, address routing, RAM and a controller containing four registers. Use separate arrows for control/status and payload. Copy only the names and base address from the model, derive all offsets, start/end positions, access permissions and widths. Mark unassigned space. Reconstruct the map without looking at the example. Verify that the four register spans cover exactly 16 byte positions, do not overlap and remain outside RAM. Compare your own map with section 8.

### Activity B — validate candidate buffers

Before opening the key, use the three roadmap cases (0x7FF8/8, 0x7FF8/12, 0x0101/4). Compute inclusive end in hex and decimal, test alignment, test length membership, and test whole-range containment. Record a reason for each rejection. Then derive the maximum valid starting address for each allowed length. Do not submit an invalid request, even on a real test machine.

| Length (B) | Maximum valid start (answer after attempt) | Final byte |
|---:|---|---|
| 4 | 0x7FFC | 0x7FFF |
| 8 | 0x7FF8 | 0x7FFF |
| 12 | 0x7FF4 | 0x7FFF |
| 16 | 0x7FF0 | 0x7FFF |

### Activity C — compare the two completion modes

Reconstruct the eight-byte scenario with the answer key hidden. Make separate traces for polling and interrupt mode. At each event write STATUS, BUSY, DONE, pending-event state, destination interval and whether data may be used. Compare the final buffer, acknowledgement and source integrity. Neither mode changes the copied payload for this case. In interrupt mode the pending flag becomes true only at completion; it is false before START and after ACK. In polling mode it remains false. Do not infer handler execution or timing from the mere presence of a pending event.

### Activity D — classify access and ordering statements

Evaluate these on paper: read STATUS twice; write STATUS; read CMD; use a 16-bit access to LEN; START with unset parameters; ACK while BUSY; START with pending DONE; interpret a write being accepted as proof of result readiness. Only the repeated defined STATUS read is an allowed register action among these examples when the trace uses the documented state; it causes no state change. The next six requests are invalid in the model, and the final statement is a reasoning error. Real registers have their own specifications. Explain why no real test is required or permitted.

Use this blank worksheet for independent work; a blank is not evidence of success.

| Event / case ID | Given assumptions (SYN) | Address / range calculation (CALC) | Predicted state or validity | Reason | Correction / retest |
|---|---|---|---|---|---|
| ___ | ___ | ___ | ___ | ___ | ___ |

## 12. Common misconceptions and corrections

| Misconception | Correct reasoning |
|---|---|
| Controller and driver are identical | One is hardware logic; the other is host software. |
| A CPU register is an MMIO register | These belong to different components and interfaces. |
| Address space equals installed RAM | Address ranges can select devices or be unmapped. |
| A number such as 0x8000 has a universal meaning | Address interpretation requires map and context. |
| A 32-bit DEST field permits any 32-bit address | Valid destination is constrained by the model's RAM, alignment and length. |
| A register offset is an absolute address | Add the offset to its applicable mapped base. |
| Any byte within a register may be read independently | EduIO permits only aligned full-word register accesses. Real contracts differ. |
| All status reads are harmless | EduIO defines harmless STATUS reads; actual hardware may have read side effects. |
| All MMIO is identical to normal cacheable RAM | Attributes and access semantics depend on resource and platform. |
| A BAR contains the entire device's data | A BAR describes a resource mapping; it is not its contents. |
| Aligned start guarantees valid buffer | Check entire inclusive interval and allowed length too. |
| Accepted START means finished | BUSY and later DONE are separate events. |
| ACK clears the RAM buffer | In EduIO ACK clears DONE/pending only. |
| Polling versus IRQ changes payload bytes | Under the same EduIO fixture, notification differs, not the transfer contents. |
| A real register can be safely tested using this lesson | The model is fictional and all register activity is paper-only. |

## 13. Independent knowledge assessment

Close the solution section until you have recorded your first attempt. Explain rather than merely name the result.

| ID | Question |
|---|---|
| Q01 | Distinguish device, controller, driver and firmware, using a storage example. |
| Q02 | Draw a CPU access route to RAM and a distinct route to MMIO. Explain the role of the address map. |
| Q03 | Why can two numerically equal addresses in different address domains identify different resources? |
| Q04 | Calculate all four EduIO start and last-byte addresses using base and offsets. Give permissions and widths. |
| Q05 | Compute total byte positions in the 16-bit space, the RAM capacity and the controller resource size. |
| Q06 | Decode STATUS=2, STATUS=1 and STATUS=0. Is STATUS=3 reachable in the supplied model? |
| Q07 | Evaluate 0x7FF8/8, 0x7FF8/12 and 0x0101/4. Give inclusive ends and validity reasons. |
| Q08 | Find the largest valid start for LEN=12 and explain why the next aligned address fails. |
| Q09 | Given DEST=0x0100 and LEN=8, trace idle, busy, done and ACK in both modes, including pending event and buffer retention. |
| Q10 | Show the hypothetical little-endian byte representation of LEN=12 and explain why it does not authorize four byte writes. |
| Q11 | Why does a posted-write acknowledgement not prove a device operation has completed? What is the purpose of a documented completion indication? |
| Q12 | Explain BAR versus mapped register, harmless fictional STATUS read versus arbitrary real register read, and why all activities are paper-only. |

### Answer key — open only after independent prediction

Q01. A storage device supplies persistent storage, its controller coordinates hardware operations, the driver is host software that requests and interprets operations, and firmware (if present) runs in the device environment. Acceptance of a command is not necessarily durable completion.

Q02. CPU/driver → address routing → RAM for normal data, or → mapped controller register → device logic. The mapped range determines target and interpretation, with permissions and attributes. An address itself does not encode the device action.

Q03. CPU virtual, CPU physical and device-visible bus/DMA addresses are distinct domains with mappings. Numerical equality is possible but not evidence of identity. The applicable translation and resource map are needed. EduIO's identity-mapped buffer is a teaching assumption.

Q04. STATUS 0x8000–0x8003 RO; DEST 0x8004–0x8007 RW; LEN 0x8008–0x800B RW; CMD 0x800C–0x800F WO. All start addresses are multiples of four; all registers are 32 bits; partial access is invalid.

Q05. 2^16=65,536 B=64 KiB total; RAM 0x0000–0x7FFF has 32,768 B=32 KiB. Resource 0x8000–0x800F has 16 B. The remaining 32,752 B are unassigned, not RAM.

Q06. 2=BUSY one/DONE zero; 1=BUSY zero/DONE one; 0=both zero (idle or acknowledged). 3 implies both flags set, unreachable under the valid transitions. No additional bits set.

Q07. 0x7FF8+7=0x7FFF valid; 0x7FF8+11=0x8003 invalid because range crosses RAM boundary; 0x0101+3=0x0104 but misaligned, invalid. Lengths are permitted in all three cases; alignment is not the only condition.

Q08. 0x7FF4 (32756) plus 11 equals 32767=0x7FFF. Next aligned start 0x7FF8 plus 11=0x8003, outside RAM. Verify by subtracting 12 from 32768.

Q09. After setup, START causes STATUS 0→2, no pending event, buffer not ready. At completion STATUS 2→1, first eight source bytes copied; pending event false for polling and true for interrupt mode. Confirm DONE then ACK, STATUS 1→0, pending false and data retained. Repeated status reads do not change the state.

Q10. 12=0x0000000C → `0C 00 00 00` at increasing hypothetical byte addresses. The model requires one aligned 32-bit transaction. Byte representation and legal access granularity are separate.

Q11. A posted write can be reported to software before reaching the target. Even after it reaches the device, execution may take time. A device-defined completion indication is required to establish the operation's result under its contract. There is no general guarantee from a write returning.

Q12. A BAR describes a PCI resource; the mapped register is a location within an applicable resource under platform mapping. EduIO STATUS reads have no effects by definition; real reads can consume state or acknowledge events. Addresses and register behavior here are invented and only safe for paper modeling. No real commands or mappings.

## 14. Mastery verification and independent remediation

Use the score scale from section 2. All five competencies must independently reach 2; do not average scores. Safety and evidence integrity are separate vetoes. Completion does not require a live hardware observation.

| Gate | Required evidence | Score (learner fills) |
|---|---|---|
| M1 | Explain device/controller/driver and draw RAM/MMIO routes, including address-domain distinction | Pending |
| M2 | Decode four addresses, full widths, byte spans, permissions and STATUS bits without the key | Pending |
| M3 | Independently solve all three required buffer cases with alignment, length and inclusive-range justification | Pending |
| M4 | Trace idle→busy→done→acknowledged in both modes with correct pending and retained buffer; distinguish acceptance and completion | Pending |
| M5 | Explain side effects, why actual access is prohibited, and apply the reasoning to a fresh case with evidence labels | Pending |

Fresh retest (hide the answer): DEST=0x0304, LEN=12, zeroed destination buffer, interrupt mode. Derive the inclusive interval; calculate the register address and hypothetical bytes of DEST; trace valid setup, START, completion, status confirmation and ACK. Evaluate alternative DEST=0x0306 with the same length. Explain why there is no permission to access real devices.

Reference reasoning: 0x0304=772, divisible by 4, end 772+11=783=0x030F. LEN=12 allowed; buffer fully in RAM. DEST register at 0x8004, word value 0x00000304, hypothetical little-endian bytes `04 03 00 00`. STATUS sequence 0→2→1→0; pending false→false→true→false, payload at completion `10 20 30 40 50 60 70 80 90 A0 B0 C0`, retained after ACK. Alternative 0x0306 has remainder 2 modulo 4 and is invalid, even though its computed range is within RAM. Do not assign invalid-state effects beyond the contract. This is CALC for the synthetic fixture, not OBS.

If M1 fails, return to sections 5–7 and redraw. If M2 fails, derive addresses in decimal before converting back to hex. If M3 fails, draw an interval and verify both endpoints and alignment. If M4 fails, separate state, buffer and pending-event columns. If M5 fails, revisit safety and evidence classifications and use a new mentor-approved paper variation. Retain previous attempts and explain corrections; do not rewrite a failed attempt as if it were originally correct. Revisit after 1–3 days as required by the notebook.

## 15. Learning record and handoff

In [learning-notes.md](learning-notes.md), enter your own explanation, diagram, formula, units, assumptions, initial attempt, corrections, relevant source ID/section from the module roadmap's source register, evidence classifications, unknowns, independent score and revisit condition. Preserve the distinction between controller state, command fields, buffer data and notification. Use R06/R07/R02 through the established register, not undocumented addresses or experiments. Complete only after M1–M5 and both vetoes have been satisfied independently.

The next lesson, [06-polling-interrupts-and-interrupt-handling-intuition.md](06-polling-interrupts-and-interrupt-handling-intuition.md), uses the same EduIO-v1 contract to compare the cost and latency of discovering completion by checking versus receiving a notification. Lesson 07 develops the payload path and DMA responsibilities; lesson 08 integrates device discovery and driver binding. Do not invent an extra register, a real hardware access method or timing guarantee to bridge these lessons.
