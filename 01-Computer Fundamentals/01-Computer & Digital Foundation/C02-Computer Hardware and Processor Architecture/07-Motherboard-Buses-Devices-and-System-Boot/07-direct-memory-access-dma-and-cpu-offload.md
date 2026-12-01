# 07 — Direct Memory Access (DMA) and CPU Offload

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/` (Stage 0)  
**Category:** `C02-Computer Hardware and Processor Architecture/`  
**Module:** `07-Motherboard-Buses-Devices-and-System-Boot/`  
**File:** `07-direct-memory-access-dma-and-cpu-offload.md`  
**Version:** 1.0 — qualified instructional release  
**Suggested focused study:** 2–3 hours plus independent practice and remediation (a suggested portion of the device-I/O block, not an additional deadline).

## 1. Introduction: why move data without a CPU copy loop?

Imagine an application reading a file from a storage device. The CPU must execute the application's instructions and the operating system (OS) must arrange the request. But the contents of the file may be millions of bytes. Should the CPU execute a separate load and store for every small group of bytes from the device? If hardware can perform the data movement under software's direction, the processor can devote more of its instruction-execution capacity to other useful work. That is the motivation for direct memory access (DMA).

**DMA** is a mechanism in which a device, its controller or a DMA engine moves data between a device and authorized memory, or in some implementations between memory regions, without requiring CPU instructions to carry each payload unit. The CPU still coordinates the work through the OS and device driver. The DMA engine is hardware that issues the transfers; it does not decide which application deserves access to an arbitrary memory location. CPU offload means transferring a particular responsibility from CPU-executed code to another mechanism, not removing the CPU from the computer system.

This lesson connects the controller commands in lesson 05 with the completion mechanisms in lesson 06. There are three different questions to keep separate: who requests the operation, who moves the payload, and who learns that the operation finished? These may be answered by different hardware and software components. Understanding that division is essential for explaining how a modern network adapter, NVMe storage controller or GPU can handle high data rates without requiring the CPU to execute a copy loop for each byte.

DMA is not a special type of RAM, a CPU cache, an interrupt, a specific external connector, or a protocol unique to PCIe. A platform can support DMA through multiple types of interconnect. A successful transfer is not automatically durable storage, authenticated data, a completed application computation, or an improvement in elapsed time. These are separate guarantees that must be established at their respective system boundaries.

## 2. Prerequisites, learning objectives and depth

Read the [module orientation](README.md), complete the prior lessons and keep the [learning notebook](learning-notes.md) available. Recall module 02's base conversions and units, module 04's CPU load/store cycle, module 05's RAM and cache hierarchy, and module 06's distinction between storage completion and durability. Within this module, lessons 01–04 established component paths and bandwidth; [lesson 05](05-device-controllers-and-memory-mapped-io.md) established EduIO-v1; [lesson 06](06-polling-interrupts-and-interrupt-handling-intuition.md) separated notification from completion.

| Entry check | Expected recall (check only after attempting) |
|---|---|
| What is a buffer? | A reserved memory region used to hold data for processing or transfer. |
| What does a CPU load or store do? | Read or write a specified location according to the applicable address map and access rules. |
| Convert 0x0100 and 0x0107 to decimal. | 256 and 263. Inclusive interval length: 8 B. |
| What is 1 MiB? | 2^20 = 1,048,576 bytes, not one million bytes. |
| Why can a cache contain an old copy? | A cache retains data; visibility of updates depends on coherence and synchronization rules. |
| What does MMIO mean? | Memory-mapped input/output; CPU-accessible device resources appear in an address space. |
| What are STATUS=2 and STATUS=1 in EduIO-v1? | BUSY and DONE respectively; not universal device encodings. |
| What distinguishes a poll from an IRQ? | A check initiated by software versus a notification delivered by an interrupt mechanism. |
| Why is a link ceiling not throughput? | Encoding, protocol and other shared resources can limit achieved data rate. |

Score each entry 0 (incorrect/unable), 1 (guided/incomplete), or 2 (independent correct explanation). Remediate any 0 or 1 with a different example before starting. Pending is not a score.

By the end, you should be able to independently explain DMA and CPU offload, draw control/data/event paths, distinguish a device's DMA address from a CPU pointer, identify at least four remaining CPU responsibilities, validate destination intervals and trace the original EduIO examples, compute two transfer-time lower bounds, and identify at least three limitations including security.

| Depth | Content |
|---|---|
| M — master now | Payload versus control and event paths; CPU versus hardware copy; EduIO buffer validation and state traces; units, time bounds, contention; safety and evidence integrity. |
| I — introductory | Central DMA engine versus bus-master device, descriptors and queues, virtual/physical/device-visible addresses, IOMMU, mapping, coherent/noncoherent DMA, ownership and synchronization. |
| D — defer | Register programming, DMA engine APIs, actual physical addresses, memory barrier implementation, IOMMU page tables, kernel modules, interrupt programming, driver development and electrical implementation. |

## 3. Mandatory safety and evidence boundary

All DMA exercises, register addresses, buffer mappings, descriptors, state changes and interrupt events in this lesson are **paper-only**. A paper trace is a valid practical exercise and requires no machine inspection. All hex addresses and byte values are invented, not usable system addresses. Do not access raw MMIO or physical memory, program an engine, create actual mappings, install drivers or kernel modules, write to sysfs, change IOMMU settings, alter firmware or security keys, disable protections, change boot or storage configuration, reboot, stress-test, force link speed, overclock, undervolt or alter cooling. Do not open a computer or PSU, rewire it, attach unfamiliar devices or touch energized components. Do not attempt privileged access or bypass permissions. No commands or runnable hardware instructions are required.

If an optional inspection permitted by the root README is undertaken in another module activity, use only approved existing normal-user utilities. One pass per tool and one repeat of a nonsensitive field, under two minutes per attempt and under fifteen minutes total optional live work; no downloads, elevated permissions or generated workload. Stop on permission denial, unexpected prompt, abnormal heat, smell, noise, instability or security warning. Follow owner/IT guidance; use qualified support rather than repair attempts. Use synthetic cases instead of forcing access. Do not store full reports, serials, device paths, usernames, MAC addresses, network details, recovery keys or TPM identities. Keep learning records small (suggested total below 5 MiB).

| Label | Meaning |
|---|---|
| SYN | Supplied synthetic specification, example or model assumption. |
| CALC | Derived result, with assumptions and units. |
| VENDOR | Published specification for an identified actual product; not a measurement. |
| OBS | Actual learner observation, not a synthetic output. |
| UNKNOWN | Unsupported, unavailable or unverified field. |
| DOC | Mechanism supported by authoritative technical documentation. |

Use SYN for all model inputs and CALC for the expected paper results. Record your actual independent reasoning in the notebook; do not relabel the output of a fictional trace as a hardware observation. All safety rules are M. Evidence integrity and safety are separate vetoes even when numerical answers are correct.

## 4. Fundamentals: CPU copying versus hardware transfer

### 4.1 Data movement and control

Data is the payload (the contents to be transferred). A control operation specifies what should happen, such as which buffer to use and when to begin. A notification conveys an event, for example that the device reports completion. A control write can be small even when the associated payload is large. A network receive operation might have a metadata record describing a buffer, followed by thousands of data bytes arriving at the memory subsystem, then a short completion indication. Do not count every metadata byte as user payload or assume a notification contains the data.

A CPU-mediated copying routine can conceptually read a data unit into a CPU register and write it elsewhere, then repeat. In some devices, programmed I/O (PIO) means software directly performs I/O accesses to exchange data; a CPU memory-to-memory copy is related by its CPU involvement but is not necessarily device PIO. Real CPU copies may use vector instructions, optimized libraries, wider chunks, caches and multiple outstanding transactions. The tiny copy loop below is an accounting model, not a description of all real processors.

```text
CPU-mediated conceptual data copy
[source] -- read payload unit --> [CPU register / execution]
                                    |
                                    +-- write payload unit --> [destination]
repeat for all units (CPU controls each modeled iteration)

DMA-assisted conceptual transfer
[CPU / driver] -- prepare and authorize --> [DMA-capable controller]
[source] -- payload --> [DMA engine] -- payload --> [destination]
[controller] -- completion indication --> [CPU / driver]
```

In the second diagram the payload bypasses the CPU's per-unit copy instructions. The CPU still may process the data afterward, and a platform may route the hardware transactions through a processor package, host bridge, cache-coherence fabric or integrated memory controller. Thus "bypasses the CPU" is only shorthand for bypassing the CPU's instruction-by-instruction payload copy, not a claim about physical routing or complete independence from CPU resources.

### 4.2 Roles of hardware and software

| Component | Responsibility in a typical device-to-RAM operation | What it does not prove |
|---|---|---|
| Application | Requests input/output through an appropriate OS or runtime interface; consumes result after readiness | Owns a physical memory address simply by holding a pointer |
| CPU | Executes application, OS and driver code; coordinates setup and completion | Executes a copy instruction for every DMA byte |
| OS and driver | Validate request, manage buffer, establish mapping/permissions, publish command, check success and manage lifetime | All devices have the same register or mapping interface |
| Device/controller | Understands device operation and starts/services data transfer | A device is usable or healthy solely because it is detected |
| DMA engine | Issues data transactions according to authorized operation metadata | Owns unrestricted access to every memory location |
| Interconnect | Carries memory transactions, control and events along appropriate paths | Delivers advertised peak rate under contention |
| Memory controller / RAM subsystem | Handles requests to the destination memory | Makes application-level data ready without synchronization |
| Interrupt mechanism | Delivers a notification to CPU context if configured | Copies the payload or proves storage durability |
| IOMMU (where implemented and configured) | Translates and restricts device-originated memory accesses | Provides absolute security or replaces driver validation |

An engine can be a dedicated hardware block with a relatively small instruction set or fixed-function control, a part of a device controller, or a central shared DMA controller. The term *bus master* describes an initiator capable of issuing transactions instead of only responding to them. On a PCIe platform a bus-master endpoint can issue requests toward memory through appropriate root and translation mechanisms. It must still be enabled and permitted by the system and comply with platform restrictions. In an embedded SoC, a peripheral may instead request service from a shared system DMA engine. Both arrangements offload transfer work. The location of an engine is not determined merely by the physical connector.

### 4.3 Typical data directions

| Direction | Example | Main data destination |
|---|---|---|
| Device to memory | Storage read or network packet receive | Host RAM buffer |
| Memory to device | Sending a network packet or submitting a storage write | Device/controller, with device-specific subsequent work |
| Memory to memory | Supported accelerator or system copy engine | Another authorized memory region |
| Device to device | Supported peer transfer in a compatible topology | Other device memory/resource |

Direction is named relative to the payload, not relative to a command or completion message. A storage read request flows to the controller, but the requested data flows toward host memory. Device-to-device paths are introductory only: not all devices, interconnects, drivers or platforms support them. Do not assume all DMA avoids host RAM or that all external peripherals can directly initiate host-memory accesses. In a conventional USB system, the host controller may DMA to/from RAM while the peripheral communicates through USB protocol transfers, rather than directly issuing host-memory transactions itself.

## 5. The DMA operation lifecycle

The original roadmap workflow is reproduced here as a functional abstraction; it is not an executable driver procedure. The arrows show meaningful information movement, not necessarily separate physical wires.

```text
Control: CPU/driver -- prepare/mapping + START --> controller
Data:    device source --> DMA engine --> interconnect --> RAM buffer
Completion: controller -- event/IRQ or status --> CPU/driver
CPU/driver -- check completion + sync/ownership + ACK --> controller
CPU/app -- read ready buffer --> result
```

### 5.1 Step by step

1. **Define request and direction.** The application or another subsystem requests a transfer. The OS and driver check that the request, device state, direction and size are acceptable. A rejected request does not lead to START.
2. **Prepare buffer and lifetime.** Allocate or obtain suitable memory. Check boundaries, access permissions, size, alignment and device constraints. Ensure the backing memory remains suitable for the device throughout the operation. A buffer returned to an allocator too soon can be reused by unrelated code while a device is still accessing it.
3. **Establish device access.** Platform/OS DMA abstractions produce an address the device can use and arrange required translation, direction and access constraints. If mapping fails, no valid descriptor is available. Do not assume ordinary virtual memory or an arbitrary pointer is sufficient.
4. **Publish operation metadata.** Describe the buffer(s), byte count, direction and any required device fields. An operation may be represented in a descriptor in memory, or by a small register-based interface. Ensure metadata is visible in the required order before notifying the controller. EduIO uses registers rather than a real descriptor queue.
5. **Submit.** A driver may notify the controller by a small MMIO command or doorbell (a notification that work is available). Submission is not completion. The controller may queue the operation or wait for the device to be ready.
6. **Transfer.** The device or engine issues data transactions, follows applicable flow-control rules, and moves the permitted payload. The CPU may work on other tasks, wait or sleep. Memory and interconnect resources are still used; DMA cannot manufacture extra bandwidth.
7. **Observe and validate completion.** The controller can expose completion through a status register, completion record, polling or an interrupt. A successful notification must be interpreted using the device's contract: identify the request, check success and handle errors or partial results. Not all real completions mean success.
8. **Synchronize and return ownership.** Ensure the buffer is safe for CPU access under the applicable coherency, ordering and mapping rules; unmap if the mapping's lifetime ends. Process the data and acknowledge the event in the device-defined order. A long-lived mapping may remain instead. Do not generalize EduIO's ACK ordering to all devices.
9. **Expose result and release/reuse resources.** Only when the transfer and required checks have completed can the relevant software consume the buffer or release it. A new operation may then be prepared. A timeout alone does not prove that the engine stopped touching memory; safe cancellation/recovery is a driver-specific responsibility.

The lifecycle is not a universal one-command-per-transfer sequence. Some hardware performs multiple operations from a queue; software can batch submissions and completions. A descriptor can be fetched via DMA before the payload transfer begins. Completion records themselves can be written by hardware to memory. Control and event arrows can therefore share the same interconnect as payload arrows. The distinction is functional, not necessarily a physical separation.

### 5.2 Descriptor and buffer intuition

A descriptor is metadata describing a transfer, not the data itself. For a fictional device-to-memory request it might identify a device-visible destination, length and direction. Device-specific metadata might include a queue identifier or ownership indicator. The exact representation, endian rules, sizes, permissions and order are specified by the actual hardware/driver interface. No real descriptor layout is taught here.

| Fictional metadata field | Example meaning |
|---|---|
| Destination token | Address returned by a hypothetical approved mapping service |
| Length | 8 bytes in a tiny model |
| Direction | Device to memory |
| Completion association | Which outstanding request this result belongs to (concept only) |

EduIO-v1 instead fixes direction and source, with DEST and LEN registers and START/ACK commands. Do not add a descriptor ring, direction bit, error register or IRQ-enable register to its contract. A real engine might handle a series of segments in a scatter/gather list: several memory pieces can describe one logical transfer. At this stage, understand why a contiguous application range need not be physically contiguous. A mapped logical range or a list of segments can be supplied to a capable device; the device's limits and mapping result determine what is permissible. This is not an implementation exercise.

## 6. Addresses and I/O memory protection

### 6.1 Three address meanings

A numerical address needs a context. The same buffer can have different addresses depending on who refers to it. A virtual address is an address in the CPU's virtual address space. The CPU memory management unit (MMU) and OS mappings relate it to physical memory resources. A CPU physical address identifies the location in a processor's physical address map. A device-visible DMA address is the address the device uses for a permitted transfer. Depending on hardware and OS, it may be an I/O virtual address (IOVA), a bus address or another address representation; it may happen to equal a CPU physical address, but that equality cannot be assumed. The term *DMA bus address* is used here for the address a DMA-capable device presents under the system's mapping rules.

```text
Illustrative distinct address domains (symbolic names only)
 CPU accesses V -- CPU MMU / OS mapping --> physical buffer P
                                                ^
 Device uses D -- I/O address translation ------+
                 (IOMMU where applicable)

 V: CPU virtual address; P: CPU physical address; D: device-visible DMA address
 Both valid mappings can refer to the same authorized memory bytes.
```

| Address kind | Used by | Question answered |
|---|---|---|
| CPU virtual | CPU instruction in a particular address-space context | Which mapped object does this pointer refer to for this CPU context? |
| CPU physical | Platform memory system | Which physical address-space resource is selected? |
| Device-visible DMA | Device issuing authorized transactions | Where can this device read or write under its DMA mapping? |
| MMIO register address (previous lesson) | CPU through appropriate device access mechanism | Which device control/status resource is accessed? |

An MMIO address identifies a device resource from the CPU side; a device-visible DMA address identifies memory for the device side. A PCI Base Address Register (BAR) describes a device resource for host access, not the destination buffer of every DMA operation. Avoid mixing these two directions. The driver/OS may use both address classes during one request: control through mapped MMIO, and payload via device-accessible memory. Some systems support shared virtual addressing for selected devices and processes, but this is a supported mapping feature, not justification to hand arbitrary application pointers to arbitrary controllers.

### 6.2 IOMMU intuition and limits

An input/output memory management unit (IOMMU) is an address translation and protection mechanism for device-originated memory accesses. An appropriately configured system can give a device a limited set of mappings and enforce access permissions. The CPU MMU instead manages CPU address translations. The two have analogous jobs for different initiators; they are not interchangeable. Depending on platform topology, hardware support, firmware, OS policy and device identity, DMA might use identity mappings, remapped addresses or software-managed staging buffers. If a device cannot reach a particular address, an OS may need an alternative buffer accessible to the device, adding a copy. Mapping failure must be handled rather than ignored.

For example, imagine a purely symbolic buffer P holding application data. The driver receives D for the allowed range. The engine uses D, and the I/O translation path directs the request toward P only under the permitted rules. If a second range Q is outside the authorized mapping, the intended protection is that the device cannot access Q via this mapping. This example does not establish how a particular IOMMU faults or how any actual policy is configured. Protection can be incomplete or misconfigured; a device given overly broad access can still cause harm within that access. An IOMMU does not validate the application's business logic, encrypt all data, authenticate every peripheral, or prevent every attack. It is not a substitute for correct driver behavior, device trust and security policy. Do not attempt to verify protection by accessing prohibited memory or modifying settings.

A process pointer alone is inadequate because it is context-dependent, its backing pages may change or be freed, it does not express device access permissions, and the device may have different address-width or segment constraints. The CPU/driver must manage the entire lifetime of the operation. The fictional EduIO model uses a 16-bit identity mapping between its device-visible destination and CPU physical RAM, with coherence assumed and no actual IOMMU configuration. Never use its numerical addresses outside the exercise.

## 7. Cache coherence, ordering and buffer ownership

### 7.1 Why synchronization matters

A CPU can retain recently read or written data in caches. For a device-to-memory transfer, imagine RAM contains old bytes, the CPU cached them earlier, and a device writes new bytes. If the system does not maintain coherence for that access and the required synchronization is missing, a subsequent CPU load could see an old copy. Conversely, for a memory-to-device transfer, CPU writes may not yet be visible to the device at the time it reads. These examples are conceptual risks, not predictions of every real cache implementation. Cache maintenance and the applicable OS/runtime abstractions depend on the hardware and mapping type. The lesson does not instruct learners to flush caches or execute memory barriers.

| Concept | Meaning | Important limitation |
|---|---|---|
| Coherence | Participants see updates according to the relevant coherence rules | Does not make multi-step updates atomic, enforce all ordering, or imply completion |
| Noncoherent DMA | Device and CPU cache views may need explicit coordination | Correct maintenance depends on platform and API; do not guess |
| Ordering | Required relationships among accesses, such as metadata visible before submission | Not equivalent to coherence; barriers/appropriate accessors may still be needed |
| Synchronization | Establishes the required readiness/visibility and coordination before another participant uses data | A notification alone is insufficient unless its contract establishes the required properties |
| Ownership | Who is permitted by the software/device protocol to use or modify a buffer during a phase | A logical responsibility; not necessarily an exclusive physical lock |
| Lifetime | Duration for which backing memory and mapping must remain suitable | Cannot free/reuse the buffer simply because a wait timed out |

Linux, for example, distinguishes coherent and streaming DMA mappings; streaming mappings may require synchronization when CPU and device access alternate. Coherent mappings still need appropriate ordering and correct coordination. These API categories are not universal synonyms for permanent hardware coherence or noncoherence; the implementation supplies the contract. Hardware can support cache-coherent transactions, but software must still ensure the device has completed and the result is valid. Mapping, cache synchronization, memory ordering, notification and application ownership are five separate engineering concerns.

### 7.2 Ownership timeline (simplified)

```text
 CPU / driver owns buffer for preparation
          | validate + map + publish
          v
 Device is authorized to use buffer (operation outstanding)
          | device moves data; CPU must respect access contract
          v
 Device reports completion
          | validate success + required sync / ordering / unmap
          v
 CPU / application can consume completed result
          | release or prepare next request when safe
          v
 Reusable buffer
```

In a more advanced design, parts of a shared region can have different ownership or concurrent permitted access. This teaching diagram models one exclusive transfer buffer. Do not read it as a hardware permission toggle at each arrow; the mapping may span multiple operations. A completion can mark the boundary at which the driver starts validating a result, not the point at which any application may freely consume it. A failed or short transfer may require separate error handling. In EduIO, coherence and identity mapping simplify that reasoning: the successful completion event copies the entire requested region in one abstract step, DONE indicates that the model transfer completed, and ACK clears the notification without erasing data. This atomic-at-completion assumption is not a property of real DMA hardware.

## 8. EduIO-v1: the shared synthetic controller

The following contract is the same model introduced in lesson 05 and used in lesson 06. All state traces are on paper. The source is a read-only sixteen-byte array; the model always transfers its first LEN bytes to RAM. No real device, pointer, privilege, physical timing, cache simulation or driver code is represented.

**Shared synthetic controller contract used in lessons 05–08 and guided lab.** Named `EduIO-v1`, not actual hardware or runnable instructions. 16-bit byte-addressable CPU physical space (0x0000–0xFFFF). RAM subset 0x0000–0x7FFF; controller resource 0x8000–0x800F. Each defined register is one aligned 32-bit word (four bytes); model values and effects are below. Unlisted addresses and partial/unaligned accesses are invalid in this model. Assume little endian only for hypothetical byte layout; transactions in the exercise use full 32-bit values. All actions are abstract trace labels. The device has a fictional read-only source of 16 bytes.

| Register | Offset | Address | Model semantics |
|---|---:|---|---|
| STATUS | +0x0 | 0x8000 | read only: bit 0 DONE; bit 1 BUSY; other bits zero; reads have no side effects in this model |
| DEST | +0x4 | 0x8004 | read/write: RAM destination base, aligned to four bytes; must be entirely inside modeled RAM |
| LEN | +0x8 | 0x8008 | read/write: transfer length in bytes; allowed values 4, 8, 12, 16 |
| CMD | +0xC | 0x800C | write-only: 1=START; 2=ACK; others invalid |

Initial: STATUS=0, DEST/LEN=unset, no pending completion event, RAM destination bytes initialized to zero in fixture. START is allowed only in idle state with valid destination/length and no pending DONE. It sets BUSY=1 and DONE=0. Model finishes later: copies LEN bytes from device source to RAM destination, sets BUSY=0, DONE=1, raises one pending interrupt if interrupt mode enabled. ACK when DONE=1 clears DONE and pending event; no new data movement. ACK while busy and starting while busy are invalid; avoid all invalid actions. Interrupt mode is a fixture-level configuration, not a real register. These rules are deliberately smaller than real device protocols. The 32-bit address field is constrained to the model's 16-bit RAM range. No real address semantics follow from 0x8000.

Source bytes in order, in hexadecimal:

`10 20 30 40 50 60 70 80 90 A0 B0 C0 D0 E0 F0 01`

These are individual byte values, not decimal numbers, not a single 128-bit instruction, and not values that need byte reversal during a byte-for-byte copy. In little endian, the first four bytes would be interpreted as the 32-bit word 0x40302010 *if* read as a word. The byte sequence remains 10 20 30 40 at increasing addresses. The next word would be 0x80706050. An endian interpretation of a multibyte quantity is different from payload copying. Endianness does not reverse every DMA buffer.

### 8.1 Validate the buffer before any START label

Let A be DEST as a nonnegative integer, L be LEN in bytes, and E be the inclusive last byte address. Then

$$
E=A+L-1.
$$

The last address is one less than the first address beyond the interval. For instance, four bytes starting at 0x0100 occupy 0x0100, 0x0101, 0x0102 and 0x0103, not 0x0104. The number of byte positions between A and E inclusive is E−A+1.

EduIO requires A divisible by four, L in {4,8,12,16}, and 0 ≤ A ≤ E ≤ 0x7FFF. In addition to these numeric conditions, the model assumes a correctly reserved buffer; a real system would need actual memory ownership, permissions, mapping and hardware constraints. Use mathematical integers for checking the end, not truncated 16-bit addition that might hide an overflow. An equivalent check for the upper bound is A ≤ 0x8000−L. 0x8000 is the first byte after modeled RAM. This check cannot by itself make a real DMA request safe.

| SYN destination | SYN length | CALC end | Decision under EduIO-v1 |
|---|---:|---|---|
| 0x0100 | 8 B | 0x0107 | Valid: aligned, allowed and contained |
| 0x0200 | 12 B | 0x020B | Valid |
| 0x7FFC | 4 B | 0x7FFF | Valid: exact upper boundary |
| 0x7FFC | 8 B | 0x8003 | Invalid: crosses into controller region |
| 0x0101 | 4 B | 0x0104 | Invalid: misaligned |
| 0x7FF8 | 12 B | 0x8003 | Invalid: crosses RAM boundary (fixture I alternative) |
| 0x0100 | 6 B | 0x0105 | Invalid: length not in allowed set |
| 0xFFFC | 8 B | 0x10003 | Invalid: outside RAM; do not wrap the result |

Check the two boundary cases in decimal: 0x7FFC = 32764; 32764+4−1=32767=0x7FFF. For length 8, 32764+8−1=32771=0x8003. The difference between valid and invalid is containment of the *whole interval*, not merely the first address. An invalid case is an analysis-only rejection, never a START attempt. Do not infer any actual device error flag or fault behavior from these predictions; none is defined in EduIO-v1.

### 8.2 Register and state recap

The driver abstractly writes DEST at 0x8004, LEN at 0x8008 and CMD=1 at 0x800C. These are three full-word model writes; they control the operation rather than carrying payload bytes. A STATUS check at 0x8000 reports whether the operation is busy or done. STATUS=2 means BUSY=1/DONE=0, STATUS=1 means BUSY=0/DONE=1, and STATUS=0 means neither bit is set. No fourth combined busy/done state is used by this contract. CMD=2 is ACK after DONE. ACK is not a reset of all registers, a new transfer or a buffer clear. A reset between independent cases initializes DEST/LEN to unset and the destination bytes to zero. During normal ACK, the payload is retained. No model timing is inferred from register addresses or data length.

## 9. Worked case G: eight-byte device-to-RAM DMA

**SYN inputs.** DEST=0x0100, LEN=8; zeroed destination, initial STATUS=0, DEST and LEN unset, pending IRQ=false; source as listed above; reset each run. Transfer starts at t=0 ms after setup, model completion occurs at t=3.4 ms. Use two runs: polling disabled-IRQ route and interrupt-enabled route. These are notification alternatives for the *same* data transfer; they are not two writes into the same buffer in one run.

### 9.1 Predict the data and addresses

0x0100 is 256 and divisible by 4. Length 8 is allowed. E=256+8−1=263=0x0107, below or equal to 32767. In the synthetic identity-mapping model the device destination and CPU physical addresses are the same. The source index starts at 0; at index i the destination is A+i. The payload for eight bytes stops at index 7. The ninth source byte 90 is not copied. In the atomic completion model, all eight destination bytes are zero before completion; real devices can update parts of a buffer earlier, so software must not rely on this zero-until-DONE behavior outside the model.

| Source index | Source byte (hex) | Destination | Before completion | At completion | After ACK |
|---:|---|---|---|---|---|
| 0 | 10 | 0x0100 | 00 | 10 | 10 |
| 1 | 20 | 0x0101 | 00 | 20 | 20 |
| 2 | 30 | 0x0102 | 00 | 30 | 30 |
| 3 | 40 | 0x0103 | 00 | 40 | 40 |
| 4 | 50 | 0x0104 | 00 | 50 | 50 |
| 5 | 60 | 0x0105 | 00 | 60 | 60 |
| 6 | 70 | 0x0106 | 00 | 70 | 70 |
| 7 | 80 | 0x0107 | 00 | 80 | 80 |

The source remains unchanged and bytes outside the destination interval remain unchanged. The CPU's three setup writes are distinct from the eight payload bytes. The number three is not a cycle count or a claim about how many actual bus transactions would be issued by a driver. Preparing a buffer, observing completion and consuming results require further work.

### 9.2 Polling route

The following original trace from the roadmap uses grouped repeated checks; the actual check count is five. IRQ is disabled in this route. A poll at t=0 occurs after START. STATUS reads have no side effects in this model.

| Step | Abstract event | STATUS | IRQ pending | buffer (first 8 B) |
|---|---|---|---|---|
| 0 | Reset, idle | 0 | no | 00 00 00 00 00 00 00 00 |
| 1 | CPU config DEST/LEN | 0 | no | unchanged |
| 2 | CPU START | 2 | no | unchanged |
| 3 | CPU polls at 0,1,2,3 ms | 2 | no | unchanged |
| 4 | Device completes at 3.4 ms | 1 | no | 10 20 30 40 50 60 70 80 |
| 5 | CPU polls at 4 ms | 1 | no | same, now ready for use under model |
| 6 | CPU ACK at 4.1 ms | 0 | no | same |

At t=4 ms, the driver sees DONE, verifies the buffer and ACKs at t=4.1 ms (supplied timestamp, not computed from check cost). Polling checks at 0, 1, 2, 3, 4 ms cost 20 µs each: 5×20=100 µs of modeled CPU checking. Detection delay is 4−3.4=0.6 ms=600 µs. These are notification costs only, not DMA setup or payload processing costs. The transfer completed at the earlier 3.4 ms timestamp even though the CPU detected it later.

### 9.3 Interrupt route (fresh initial state)

| Step | Abstract event | STATUS | Pending IRQ | Buffer (8 B) |
|---|---|---:|---|---|
| 0 | Reset, idle | 0 | no | 00 00 00 00 00 00 00 00 |
| 1 | CPU configures DEST and LEN | 0 | no | unchanged |
| 2 | CPU START at 0 ms | 2 | no | unchanged, not ready |
| 3 | Device completes at 3.4 ms | 1 | yes | 10 20 30 40 50 60 70 80 |
| 4 | Handler begins notification work at 3.45 ms; confirms completion | 1 | yes until ACK | same, ready under model after check |
| 5 | ACK by 3.48 ms | 0 | no | same |

The detection delay is 3.45−3.4=0.05 ms=50 µs. Handler CPU work is 30 µs. The simplified fixture stipulates check and ACK by 3.48 ms. There is one completion event in this mode, pending until ACK. Real IRQ routing, controller acknowledgements and handler cost may behave differently. The model does not mean that interrupts themselves carried any of the eight bytes. Both routes have identical payload and successful final state. Choice of notification method changes the detection/notification work and timing under the assumed schedule, not the transfer engine's stipulated completion.

### 9.4 Invariants to verify

| Invariant | Why it matters |
|---|---|
| STATUS goes 0 → 2 → 1 → 0 | Commands and completion obey the declared lifecycle. Repeated checks may repeat a state. |
| Source stays constant | Device source is read-only in the model. |
| Payload equals the first LEN source bytes | DMA must not include an extra byte or reverse the order. |
| Outside-buffer RAM remains unchanged | Transfer is bounded to the authorized destination. |
| Pending IRQ only on completion when enabled | Polling does not imply an IRQ; no premature event. |
| ACK clears DONE and pending event, retaining bytes | Event handling is not payload destruction. |
| No consumption before successful completion and required checks | Bus activity or a submitted START is not a readiness guarantee. |

## 10. Worked variation I: twelve bytes and a boundary rejection

Use the same model with DEST=0x0200 and LEN=12. Reset first. Decimal start is 512, last is 512+12−1=523=0x020B. The twelve-byte result is `10 20 30 40 50 60 70 80 90 A0 B0 C0`. The next byte D0 is outside the request. At completion STATUS becomes 1; after ACK it returns to 0. For polling, the pending event never sets. For the interrupt route it sets on completion and clears on ACK. No change to source or neighboring memory.

| Address interval | Before completion | Completed and acknowledged (same bytes) |
|---|---|---|
| 0x0200–0x0203 | 00 00 00 00 | 10 20 30 40 |
| 0x0204–0x0207 | 00 00 00 00 | 50 60 70 80 |
| 0x0208–0x020B | 00 00 00 00 | 90 A0 B0 C0 |

For the official fixture I timing, completion at 6.1 ms, checks at 0,2,4,6,8 ms each costing 15 µs, first DONE at 8 ms: five checks, 75 µs CPU cost, 1.9 ms detection delay. The interrupt notification begins at 6.2 ms with 40 µs handling cost, so delay is 0.1 ms. ACK follows confirmation; **exact ACK time is not specified**. This is the same fixture I in lesson 06; no invented time is needed. The variation DEST=0x7FF8/LEN=12 is invalid because the end is 0x8003. Reject the request on paper before START. No busy state, payload copy or completion is simulated for the rejected request, and no actual device behavior is inferred. For the lesson-specific 0x7FFC/4 boundary example, the successful payload is `10 20 30 40`; for 0x7FFC/8, reject on the same containment rule. Do not confuse these independent variants.

## 11. Mathematics: transfer time and CPU-work bounds

### 11.1 Units and the basic equation

Time depends on how much data must move and how quickly it can traverse the relevant path. Let S be the payload size in bytes, B_max a positive upper bound on the payload byte rate in bytes per second, and t_min the ideal lower bound for the transfer component (seconds). To move S bytes, even at the ceiling, requires at least

$$
t_{min}=\frac{S}{B_{max}}.
$$

The units are B divided by B/s, leaving seconds. If B_max is a raw or encoding-adjusted line ceiling instead of a payload ceiling, it can still provide a lower bound under the assumption that these S bytes must traverse that link without a smaller representation and no preexisting copy changes the accounting boundary. Additional overhead makes actual payload transfer no faster than the ceiling under these assumptions. Do not substitute a cache-hit rate for a physical transfer rate, or compare compressed output with uncompressed link bytes. If no usable positive capacity is known, a numerical lower bound using this formula cannot be computed from the given information; report UNKNOWN rather than divide by zero.

| Unit | Meaning |
|---|---|
| B, b | byte, bit; 1 B=8 b |
| MB, GB | 10^6 and 10^9 bytes |
| MiB, GiB | 2^20 and 2^30 bytes |
| MB/s, GB/s | decimal bytes per second in millions or billions |
| ms, µs, ns | 10^-3, 10^-6, 10^-9 seconds |

The rate must correspond to direction and path. If the problem gives Gbit/s, divide by 8 for a decimal GB/s raw byte-rate bound; if it gives GB/s already, do not divide by 8 again. If Gen 1–5 PCIe encoding needs to be accounted for, use lesson 03's model once, not twice. Do not use that model for later FLIT operation. Round only the final result, and record whether a size is decimal or binary.

### 11.2 Original tiny example: 8 bytes at 2 GB/s

S=8 B. B_max=2×10^9 B/s. Divide:

$$
\frac{8}{2\times10^9}=4\times10^{-9}\ \mathrm{s}=4\ \mathrm{ns}.
$$

This is the ideal transfer component if the tiny payload were moved at the modeled ceiling. In fixture G, the operation from START to stipulated completion is 3.4 ms=3,400,000 ns. It is **not** inferred from the 2 GB/s engine ceiling. The fixture's device behavior, setup/waiting and other costs are unspecified, so the two figures are compatible. In particular, do not claim the difference is measured setup overhead or that a device can attain the peak rate with a single eight-byte transaction. The small transfer demonstrates dimensional reasoning, not a useful real performance benchmark. Detection time and ACK are later boundaries still.

### 11.3 Original bulk example: 32 MiB at 4 GB/s

S=32×2^20=33,554,432 B. B_max=4×10^9 B/s. The ideal bound is

$$
\frac{33,554,432}{4,000,000,000}=0.008388608\ \mathrm{s}=8.388608\ \mathrm{ms}\approx8.389\ \mathrm{ms}.
$$

If the relevant memory path instead imposes a 2 GB/s ceiling, while the link still supports 4 GB/s, the stricter bound is 33,554,432/(2×10^9)=0.016777216 s=16.777216 ms≈16.777 ms. Halving the ceiling doubles the ideal lower bound for the same payload. Neither example uses the 16-byte EduIO address-space contract; they are separate bulk-transfer models. Do not attempt to configure a 32 MiB length in EduIO.

### 11.4 Path bottlenecks and traffic definitions

When every payload byte must pass multiple stages in the same path, and each stage imposes a ceiling on that payload rate, the path ceiling cannot exceed the smallest relevant ceiling. This is a bound, not a promise of perfect pipelining or achieved throughput. For instance, a device ceiling of 6 GB/s, link ceiling of 4 GB/s, and relevant memory-path ceiling of 3 GB/s imply a rate at most 3 GB/s in that direction. A synthetic 24 MiB transfer contains 25,165,824 bytes, yielding a lower bound of 8.388608 ms at 3 GB/s. Additional competing traffic can reduce available capacity. If stages cannot overlap, timing may include the sum of individual stage times; if they can overlap, the slowest stage often constrains steady-state throughput. Do not sum all stage bandwidths to obtain a single transfer rate. A memory-to-memory copy reads and writes memory; if a shared memory budget accounts for both read and write bytes, the maximum useful copy payload rate may be less than the budget. Always specify traffic accounting and direction.

```text
Separate hypothetical bulk path (not EduIO)
[device: 6 GB/s] --> [link: 4 GB/s] --> [memory path: 3 GB/s]
                     every payload byte crosses all three
                      upper bound <= 3 GB/s (one way)
```

A DMA engine can free CPU instructions yet contend with other CPU or accelerator workloads for memory bandwidth, cache capacity or shared links. If a processor's computation slows down while I/O is active, contention is a possible hypothesis, not proof. Evidence would require actual controlled performance analysis later in the curriculum. No stress test is needed here.

### 11.5 CPU copying iteration count (original roadmap)

Assume a fictional CPU routine moves four bytes per load/store iteration for a 4096-byte buffer. The payload is divisible by four, so iterations=4096/4=1024. Each iteration includes one conceptual load and one store, hence 1024 loads and 1024 stores in that particular model, plus whatever loop/address/control work is required. A DMA request for the same size might use one submitted operation with hardware moving the bytes; it still needs validation, mapping, setup, completion and synchronization. The count of 1024 iterations versus one command does not imply a 1024-fold speedup. Neither the CPU cycle count nor real elapsed time is given. The DMA transfer could itself be divided into many hardware requests. A real optimized CPU copy might use wider operations and differ substantially from this example.

### 11.6 A short-transfer trade-off (supplemental SYN model)

To isolate one intuition, assume an otherwise comparable memory-copy task, no overlap, a CPU copy rate of 1 GB/s, hardware DMA payload rate 2 GB/s, a fixed DMA setup/completion *elapsed* cost of 5 µs and a simplified zero fixed CPU-copy cost. These are intentionally invented numbers, with the same payload and rate definitions. Neither rate is a guarantee for actual equipment. For a 1024 B payload, CPU path time=1.024 µs; DMA path time=5+0.512=5.512 µs. Here DMA takes longer even though its data-moving stage is faster. For 65,536 B (64 KiB), CPU path time=65.536 µs; DMA time=5+32.768=37.768 µs, so DMA is faster in this model. This is an elapsed-time comparison, not a measurement of CPU busy time.

The equality point satisfies S/(10^9)=5×10^-6+S/(2×10^9). Move the transfer terms together: S/(2×10^9)=5×10^-6, so S=10,000 B. Below this size the idealized CPU path wins, above it DMA wins, and exactly at it times match (10 µs each). The break-even point changes if setup cost, copying rates, contention or overlap change. A system may choose DMA even when latency is not lower if it improves CPU availability for other work; conversely, the additional setup and mapping resources can dominate for tiny requests. This derivation is optional reinforcement of the roadmap's short-transfer question, not a real system threshold or a gate to driver programming.

| Model payload | CPU copy elapsed time | DMA setup + transfer elapsed time |
|---:|---:|---:|
| 1,024 B | 1.024 µs | 5.512 µs |
| 10,000 B | 10 µs | 10 µs |
| 65,536 B | 65.536 µs | 37.768 µs |

To quantify offloaded CPU work, a separate model is needed: for example, if a CPU routine occupies 100 µs of CPU execution while DMA setup and completion occupy 20 µs, the modeled reduction is (100−20)/100=80%. It does not say the DMA operation completes 80% sooner. In a real comparison CPU work, device service time, queueing, end-to-end elapsed time, energy and throughput are different metrics. The previous lesson compares notification work only; do not treat those check/handler costs as the total CPU work of DMA.

## 12. Trade-offs, limitations and engineering relevance

### 12.1 Engineering decisions

| Benefit or challenge | Why it matters | Question to ask in system design |
|---|---|---|
| CPU offload | CPU can spend fewer instructions on payload copying | Which work moves off CPU, and which setup/cleanup remains? |
| Transfer throughput | Hardware may issue efficient transfers and support multiple outstanding requests | Which end-to-end path limits data rate? |
| Setup and completion overhead | Per-operation costs can dominate for small requests | Would batching reduce fixed costs, and what is the latency trade-off? |
| Shared resources | DMA traffic can contend with CPU and accelerator workloads | Are the paths actually shared, and are rate definitions comparable? |
| Buffer constraints | Alignment, mapping, addressability and segment limits affect eligibility | Is the complete buffer valid and accessible for its entire lifetime? |
| Correctness | Cache synchronization and ordering matter even on coherent platforms | When is the data safe to consume? |
| Security | Device-originated accesses must be restricted and authorized | Which mappings and device permissions exist, and how are they managed? |
| Failure handling | A timeout or completion event may not imply success or quiescence | What evidence establishes completion and safe reuse? |

Batching can amortize fixed setup costs, but increases memory use and may delay individual results. Double buffering can, in supported systems, allow a CPU to process one completed buffer while a device fills another. This requires separately maintained ownership for each buffer. Overlap is an opportunity, not a guaranteed speedup; it depends on engine concurrency, dependencies, mapping and shared resource capacity. Do not implement concurrent DMA or change buffer settings on a real machine in this stage.

### 12.2 Storage, networking and GPUs

A storage read may involve a driver submitting a request, the storage controller arranging device operations, DMA into a host buffer, and a completion indication. Data from a storage read is available only after the relevant success and synchronization requirements are met. A storage write can involve DMA from host memory to the controller, but receipt by the controller or a transfer completion does not by itself prove the data is on persistent media. The persistence and flush/ordering contracts in module 06 are separate. Similarly, DMA into a network transmit device is not proof that the destination application received or processed the packet.

A network interface controller (NIC) can transfer received packet data into memory buffers and notify the CPU as appropriate. Batching, interrupts and polling can trade off CPU work and latency. The OS must still manage networking, buffering and application data processing. A device may use multiple queues; this course does not program them. Detection, DMA, CPU processing and delivery to an application are distinguishable stages, so an apparent network bottleneck may have several plausible causes.

GPU workloads often transfer input tensors from host RAM to device memory and output results back. Accelerator transfer engines may support overlap with computation under suitable runtime, hardware and memory conditions. Page-locked (pinned) host memory is memory whose backing pages are kept resident for the intended operation; some runtime transfer paths use it to avoid staging or support asynchronous transfers. Pinning consumes a finite resource and must not be indiscriminate. Some APIs stage through intermediate buffers, and integrated or coherent accelerator systems can use different memory models. DMA is not necessarily zero-copy at the application boundary, and a device's local memory bandwidth is not its host-link bandwidth. When data movement dominates, improved input pipelines, appropriate batching or avoiding unnecessary transfers may matter more than peak arithmetic rate. Actual tuning, GPU programming and profiling belong to later modules.

| Downstream area | Relevance of this foundation |
|---|---|
| Software and backend engineering | Understand why asynchronous completion and buffer lifetime differ from request submission. |
| Data engineering | Explain I/O throughput constraints and why storage-to-memory transfer is not the entire pipeline. |
| Distributed systems | Distinguish NIC DMA completion from network delivery and application acknowledgement. |
| DevOps, SRE and platform engineering | Reason about shared-resource contention, driver dependencies and evidence before diagnosing problems. |
| Machine learning / deep learning | Understand host-device data movement as part of training and inference. |
| MLOps / AI infrastructure | Recognize topology, data loading, transfer overhead and memory availability when evaluating systems. |
| AI engineering | Evaluate where optimization belongs rather than assuming faster hardware solves every latency or cost issue. |

## 13. Guided paper-based practical activities

Required tools: paper or existing text editor, optional basic calculator, the supplied fictional source and register contract. No code, OS commands, downloads, real devices, system settings or privileged operations. Study with answer tables covered, then compare. Record assumptions and evidence types rather than claiming a live result.

**Activity A — draw the three paths.** On paper, place an application, CPU/driver, controller containing a DMA engine, interconnect, memory controller and RAM buffer. Draw the control path for setup and START, payload from device source through engine and interconnect to RAM, and completion notification back to CPU/driver. Add the CPU's post-completion buffer access and ACK as separate arrows. Mark source and destination, direction and conceptual ownership. Compare with section 5. Each payload byte travels to RAM without a per-unit CPU copy instruction; an arrow crossing the host package does not imply passage through CPU registers. Verification: trace every labeled arrow and ensure no payload is delivered by IRQ.

**Activity B — reproduce case G.** Reset on paper; check A, L and E; list the three writes and expected status. Predict buffer bytes and pending event before and after completion and ACK. Use both polling and interrupt modes independently, keeping source fixed. Calculate notification delays and CPU work using the supplied schedule, and record the ACK boundary as supplied. Compare all eight bytes and the unchanged neighbors against section 9. Evidence: two trace tables, one address worksheet and a note explaining why the 4 ns ideal component is not the 3.4 ms operation duration.

**Activity C — vary length and boundary.** Use the twelve-byte example with destination 0x0200, then examine 0x7FFC with lengths 4 and 8. Write start and end in hex and decimal; independently enumerate addresses to cross-check the range. For valid cases, list the expected first LEN bytes. For invalid cases, record the rejection reason without simulating a command or fault. Repeat with a different aligned destination and allowed length. Verify no bytes outside the interval change, and explain why the same length need not fit at different starts.

**Activity D — compare time and offload.** Derive the 32 MiB transfer bound at 4 GB/s and 2 GB/s before checking section 11. Then calculate the number of iterations in the 4096 B conceptual CPU copy. Describe the fixed costs a DMA path still has. Redraw the address-domain diagram using symbolic V, P and D, and explain why application pointer validity does not imply device permission. Include at least one security and one synchronization constraint. Check units independently by converting all quantities to bytes and seconds first; compare the final millisecond values only after rounding.

### 13.1 Reusable notebook worksheets

| Field | Learner entry |
|---|---|
| Date / exercise / independent attempt ID | |
| Model and evidence type (SYN/CALC) | |
| Destination and length; alignment and containment | |
| Source and destination interval; expected bytes | |
| Control, payload and event paths | |
| Notification mode and stated timing assumptions | |
| Unknowns or unsupported conclusions | |
| First prediction and discrepancy | |
| Corrected reasoning and fresh retest | |
| Source ID/version/section consulted | |
| Self-score and revisit condition | |

For each valid case, construct a trace using these columns. A status-read entry is optional when the exact poll schedule is not part of the case. Mark exact timestamps UNKNOWN if not supplied. Keep the initial attempt even if it is wrong.

| Step / time or order | Actor and abstract event | STATUS | Pending IRQ | Buffer bytes / readiness | Explanation |
|---|---|---|---|---|---|
| Reset | | | | | |
| Configure | | | | | |
| START | | | | | |
| Completion | | | | | |
| Check / synchronize | | | | | |
| ACK | | | | | |

For rate examples record S, units, B_max, direction, shared resources and equation before calculating. Verify with a second unit conversion or manual ratio. If an error is found, preserve the wrong result in your learning notes, diagnose the cause and rerun on paper using a different size. Do not turn missing evidence into an estimated hardware result.

## 14. Common misconceptions and corrections

| Misconception | Correction |
|---|---|
| DMA means the CPU has no responsibilities. | CPU/driver still coordinates the request, buffer, mapping, synchronization and completion. |
| DMA is an interrupt mechanism. | DMA moves payload; interrupts are one way to notify software of an event. |
| Every DMA engine is a separate chip. | It may be central, integrated in a controller or part of a bus-master endpoint. |
| DMA traffic never goes through the processor package. | It may traverse CPU-integrated host, coherence or memory logic without per-unit CPU instructions. |
| Every USB peripheral directly accesses host RAM. | USB host controllers can DMA; USB peripherals operate through the USB protocol. |
| Device DMA address equals the CPU virtual pointer. | Distinct address contexts and mappings apply; equality is platform-specific. |
| A BAR contains the DMA buffer. | A BAR describes a device resource; DMA uses device-accessible memory mappings. |
| Valid start address guarantees a valid buffer. | Alignment, permitted length and every addressed byte must be valid. |
| IOMMU means every device operation is safe. | Protection requires appropriate configuration and does not replace correct permissions and validation. |
| Coherent memory needs no synchronization. | Coherence, ordering, ownership and completion are separate. |
| START or an acknowledged MMIO write means completion. | Submission can precede actual device work. |
| A timeout means it is safe to free the buffer. | Timeout alone does not establish that hardware has stopped accessing it. |
| ACK clears the transferred data. | In EduIO ACK clears DONE and pending event; bytes remain. |
| Peak link rate gives actual operation time. | It provides a lower bound under stated conditions; setup, device and shared paths matter. |
| DMA must be faster than CPU copying. | A short operation can be dominated by fixed setup; CPU work and elapsed time differ. |
| Completed storage DMA guarantees persistence. | The storage persistence contract is separate from transfer completion. |

## 15. Independent assessment (attempt before reading answers)

Use paper only. For traces, start fresh, assume the declared EduIO contract and no other device actions. Do not read the key before attempting every question. Explain your reasoning, not merely the result.

| ID | Question |
|---|---|
| Q01 | Define DMA in your own words. Explain at least four CPU/driver responsibilities remaining after payload-copy offload. |
| Q02 | Draw a device-to-RAM operation with distinct control, data and completion arrows. Explain central DMA versus a bus-master endpoint. |
| Q03 | Explain CPU virtual, CPU physical and device-visible addresses and distinguish a PCI BAR from a DMA buffer address. Why is an arbitrary user pointer insufficient? |
| Q04 | Explain the IOMMU versus CPU MMU and why an IOMMU is not an absolute security guarantee. Name a safety boundary. |
| Q05 | A CPU cached old data before a device writes new bytes. Explain coherence, synchronization, ownership and ordering. When can the CPU consume the completed buffer? |
| Q06 | Under EduIO, validate DEST=0x0304, LEN=12. List inclusive end, exact byte sequence, STATUS and pending IRQ in an interrupt-enabled run through ACK. |
| Q07 | Under EduIO, classify DEST=0x7FF4/LEN=12, DEST=0x7FFC/LEN=8, DEST=0x0302/LEN=4 and DEST=0x0300/LEN=10. Explain every rejection. |
| Q08 | Compute the lower transfer-time bound for 12 B at 3 GB/s, and explain why this cannot determine a device's completion timestamp. |
| Q09 | A separate 48 MiB buffer crosses a 6 GB/s link and a 4 GB/s memory path. Calculate the limiting rate and time lower bound; give a condition that would invalidate the comparison. |
| Q10 | A hypothetical routine copies 8192 bytes using 8 B per iteration. Calculate iterations and explain why this is not a DMA speedup estimate. |
| Q11 | Assume CPU copy at 1 GB/s, DMA at 2 GB/s and 5 µs fixed elapsed DMA cost, no overlap and zero fixed CPU cost. Compare 4000 B and 20,000 B. Does a faster elapsed time necessarily imply less CPU work by the same fraction? |
| Q12 | A DMA-completion event occurs during a storage write, and an application claims data is durable and the I/O is finished. Identify the missing evidence, and discuss three DMA limitations including security. |

### 15.1 Answer key — uncover after first attempt

**Q01.** DMA is hardware-directed data movement for an authorized transfer without the CPU executing a copy instruction for every payload unit. CPU/driver work includes validating the request, preparing buffers/lifetime, establishing mapping and permissions, publishing command metadata, checking completion, synchronization, ACK/error handling and exposing/releasing results. At least four distinct correct duties are required; "CPU starts it" alone is insufficient.

**Q02.** Control: CPU/driver → controller (prepare/map and submit). Data: device source → engine → interconnect → memory subsystem → RAM buffer. Event: controller → CPU/driver by status/completion or IRQ mechanism; CPU checks and acknowledges appropriately. CPU reads the ready buffer only after required checks. Central engines can serve peripherals; a capable PCIe endpoint can initiate memory transactions. Neither arrangement establishes unrestricted access, and an IRQ does not carry the payload.

**Q03.** A CPU virtual address belongs to a CPU address-space mapping; a CPU physical address describes a resource in the CPU physical map; a device-visible address is what a device uses under its DMA mapping. A BAR describes host-accessible device resources, while a DMA buffer address refers to memory for device access. A user pointer can have different translation, lifetime, contiguity and permissions from a device mapping. No numerical equality is guaranteed. Supported shared-address features still require an applicable mapping/permission contract.

**Q04.** CPU MMU translates CPU accesses; IOMMU handles appropriate device-originated access translation and isolation where supported/configured. Incorrect permissions, misconfiguration, platform gaps and device or software errors can remain. No real unauthorized access, DMA mapping or security settings changes are permitted. Do not use a simulated rejection as evidence that your computer has an enabled IOMMU.

**Q05.** Noncoherent memory may need explicit platform-provided synchronization for visibility. Coherence does not replace required ordering or ownership coordination. Wait for successful completion, check relevant result and use the required synchronization/ordering and mapping lifecycle before exposing the buffer. A timed-out operation need not have stopped. EduIO assumes coherence and whole-buffer completion for pedagogy, not general real hardware atomicity.

**Q06.** 0x0304=772, divisible by four; 772+12−1=783=0x030F, within RAM. Twelve bytes: `10 20 30 40 50 60 70 80 90 A0 B0 C0`. Sequence STATUS 0→2→1→0. Pending false until completion, true on DONE, false after ACK; no data consumed while busy; data retained after ACK; source and neighboring bytes unchanged. No actual timestamp given.

**Q07.** 0x7FF4+11=0x7FFF, valid. 0x7FFC+7=0x8003, invalid because interval crosses RAM end. 0x0302+3=0x0305, invalid due to alignment. 0x0300+9=0x0309, invalid because 10 is not an allowed length. Do not START invalid cases. Classifying the last one as valid merely because the range fits is a mistake.

**Q08.** 12/(3×10^9)=4×10^-9 s=4 ns, ideal transfer component only. Operation completion includes unspecified device/setup/wait/queue costs. No actual benchmark or exact completion follows from a ceiling.

**Q09.** 48×2^20=50,331,648 bytes. The relevant ceiling is min(6,4)=4 GB/s; lower bound=50,331,648/(4×10^9)=0.012582912 s=12.582912 ms≈12.583 ms. Assumes all given payload bytes traverse both paths in the same direction and rate definitions are comparable. A cache hit, compression or different path could invalidate that accounting; other limits can only constrain the modeled path further.

**Q10.** 8192/8=1024 modeled iterations, with one conceptual load/store pair each if specified. Real instructions, vectorization, CPU rate, mapping, setup and transfer throughput are not given. Iteration count does not quantify elapsed time or CPU speedup.

**Q11.** 4000 B: CPU 4 µs, DMA 5+2=7 µs. 20,000 B: CPU 20 µs, DMA 5+10=15 µs. Equality at 10,000 B with the stated assumptions. Elapsed time includes waiting or engine activity and is not necessarily CPU busy time. A different setup or overlapping schedule changes the comparison.

**Q12.** Check successful completion of the correct request, actual amount transferred, required synchronization and storage-specific persistence guarantees before making the claim. A transfer to a controller does not prove the data is durable or delivered to its final consumer. Limits include shared bandwidth, mapping/lifetime constraints, setup overhead, cache ordering and isolation permissions. Any three distinct limits including security are acceptable if explained. Do not infer health or failure from this single event.

## 16. Mastery gate and fresh transfer case

All five gates require independent correct reasoning (score 2); scores 0 and 1 require remediation and fresh evidence. Pending means not evaluated. Clear safety and evidence-integrity vetoes separately. No average can compensate for unsafe behavior, missing requirements or misrepresented results.

| Gate | Independent evidence required | Status |
|---|---|---|
| M1 | Draw and explain the three paths; compare central DMA and device-initiated DMA; state at least four CPU/driver responsibilities. | Pending |
| M2 | Validate a new valid and invalid buffer, calculate inclusive end and trace both notification modes with exact payload and unchanged source/neighbors. | Pending |
| M3 | Calculate two fresh transfer-time lower bounds with explicit units/direction, compare a shared-path constraint and distinguish notification/operation time. | Pending |
| M4 | Explain at least three DMA limitations including security; distinguish CPU/device address contexts, IOMMU, coherence, ordering and buffer ownership; justify why CPU offload is not no CPU work. | Pending |
| M5 | Maintain first attempt, correction, independent retest and accurate evidence labels; obey all paper-only safety requirements. | Pending |

### Fresh assessment — solve without the key

Supplemental case V (not official project P or final mastery M): EduIO DEST=0x0508, LEN=16. Source and initial-state contract unchanged. Run both modes separately. A device-to-memory completion occurs later, exact timing UNKNOWN; ACK after completion validation; no check schedule specified. Alternate DEST=0x7FF8, LEN=16. Determine alignment, end, validity, data and complete ordered state trace. For both routes explain why no numerical detection delay can be supplied from the given data. Draw separate arrows for control, data and event and mark readiness. Name four CPU/driver responsibilities and three constraints including security. Explain why the valid model address cannot be reused on real hardware.

Separate bulk cases (not EduIO): (a) 20 MiB through a 2 GB/s path; (b) 12 MiB through a 6 GB/s device and a required 3 GB/s path, no competing traffic assumed. Calculate ideal lower bounds, with decimal byte rates and binary payload sizes, and explicitly distinguish them from whole-operation latency. Then independently check the values using a second unit representation.

### Fresh assessment key — cover until finished

V: 0x0508=1288; divisible by 4; end=1288+15=1303=0x0517. Valid, LEN=16. Exact sequence `10 20 30 40 50 60 70 80 90 A0 B0 C0 D0 E0 F0 01`. The first destination address contains 10 and the final contains 01. In both modes initial STATUS 0, after configuration 0, after START 2, at completion 1, after ACK 0. Polling pending always false; interrupt mode pending false until DONE, then true until ACK. Source unchanged; no writes to other addresses; data unavailable for consumption before completion and confirmation; buffer retained after ACK. No timing calculation for notification delay is possible without event/check times. Alternate 0x7FF8+15=0x8007 invalid; do not START. CPU duties and limitations as in Q01/Q12; include access mapping, ownership/ordering and appropriate security. The real hardware address map and permission context are not provided.

Bulk (a): 20×1,048,576=20,971,520 B. /2,000,000,000=0.01048576 s=10.48576 ms≈10.486 ms. Bulk (b): min(6,3)=3 GB/s. 12×1,048,576=12,582,912 B. /3,000,000,000=0.004194304 s=4.194304 ms≈4.194 ms. Both are transfer-component lower bounds; no actual completion latency follows. For the independent check, 20 MiB=20.97152 decimal MB, 2 GB/s=2000 MB/s=2 MB/ms, so 10.48576 ms. Similarly, 12.582912 MB/3 MB/ms=4.194304 ms. Accept rounding within 0.001 ms for these supplemental results when unrounded reasoning is correct.

If M1 is weak, return to sections 4–5 and redraw without the example. For M2, return to sections 8–10 and use a different aligned address and length plus a boundary-crossing alternative. For M3, return to section 11 and vary size, ceiling and direction. For M4, return to sections 6–7 and 12, and explain a new hypothetical lifetime/visibility problem. For M5, correct evidence and safety reasoning before any further task. Revisit after 1–3 days and before module 19, keeping an independent explanation of the earlier mistake in the notebook. No learner result is assumed.

## 17. Summary and downstream handoff

DMA separates the CPU's coordination from hardware's payload movement. It does not eliminate CPU responsibility or memory/interconnect cost. The driver must use valid authorized buffers, appropriate device addresses, mappings and synchronization; completion and notification must be correctly interpreted. For EduIO, DEST/LEN/START control the operation, completion copies exactly LEN source bytes into validated RAM, polling or interrupt can reveal DONE, and ACK clears the event while retaining data. The model deliberately assumes identity mapping, coherence and atomic completion for teaching; real hardware need not share those properties. Bandwidth provides an ideal transfer-time bound, not total operation duration or a speedup estimate.

In the [next lesson, device drivers and device discovery](08-device-drivers-and-device-discovery.md), connect the controller, MMIO, notification and DMA mechanisms to the OS device lifecycle. The subsequent boot lessons show how firmware and OS establish a functioning platform; later GPU, OS, networking and performance modules deepen the concepts. The roadmap source register identifies R03 (PCIe), R06 (MMIO) and R07 (DMA/PCI driver) for mechanism study and notebook source tracking; implementation remains deferred. Record the lesson's own-language explanation, diagram, calculations, assumptions, unknowns, correction history and mastery evidence in the [learning notebook](learning-notes.md). Advance only when every mastery gate is independently demonstrated and safety/evidence integrity are satisfied.
