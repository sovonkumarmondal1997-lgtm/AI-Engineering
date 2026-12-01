# 08 — Device Drivers and Device Discovery

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/` (Stage 0)  
**Category:** `C02-Computer Hardware and Processor Architecture/`  
**Module:** `07-Motherboard-Buses-Devices-and-System-Boot/`  
**File:** `08-device-drivers-and-device-discovery.md`  
**Version:** 1.0 — qualified instructional release  
**Suggested focused study:** 2–3 hours, including paper practice; additional remediation as necessary. This is part of the device-I/O block, not a separate deadline.

## 1. Introduction: why a connected device may not work

Imagine that a computer recognizes a storage controller but an application cannot open a file on the attached drive. Another computer lists a graphics adapter but its machine-learning library cannot use it. Both devices may be physically present and visible to the operating system (OS). Neither fact, on its own, establishes that the intended application can use the device.

The missing distinction is between recognizing a hardware function and making that function operational. Hardware provides the physical logic that performs operations. Software needs to discover that logic, identify its interface, select appropriate software, prepare resources, and expose an interface that applications are allowed to use. Different parts of this work may be performed by platform firmware, an OS bus subsystem, a device driver and other OS services.

A **device driver** is software on the OS side of a device interface. It implements the communication and management needed for an OS to use the device. A **device controller** is hardware logic that manages device operations. **Device firmware** is code associated with the hardware, commonly running on an embedded processor inside the device. These terms describe different roles, even when a vendor supplies them together.

This lesson connects the hardware mechanisms established earlier—PCI Express (PCIe), Universal Serial Bus (USB), memory-mapped input/output (MMIO), polling, interrupts and direct memory access (DMA)—to the software that coordinates them. It also provides the conceptual bridge to firmware initialization and OS startup in lessons 09 and 10.

You will learn to make evidence-bounded conclusions. A useful engineer can distinguish a reported observation from a hypothesis, an unknown field from a negative result, and an interface that is present from a service that actually works. You will not install, remove, repair or program a driver in this lesson.

## 2. Prerequisites and learning outcomes

Read the [module README](README.md) and maintain the [learning notebook](learning-notes.md). Recall module 04's CPU instruction execution, module 05's address and memory concepts and module 06's storage interface and persistence distinctions. In this module, complete [PCIe](03-pcie-lanes-generations-and-bandwidth.md), [USB](04-usb-and-device-interface-basics.md), [controllers and MMIO](05-device-controllers-and-memory-mapped-io.md), [polling and interrupts](06-polling-interrupts-and-interrupt-handling-intuition.md), and [DMA](07-direct-memory-access-dma-and-cpu-offload.md) first.

| Entry question | Expected recall — check after attempting independently |
|---|---|
| What is a PCIe endpoint? | A function/device at the endpoint side of a PCIe hierarchy, communicating through applicable links. |
| Does USB-C establish USB4 support? | No; connector, protocol, negotiated rate and power are separate facts. |
| What is a controller register? | A hardware-defined interface location that can expose state, configuration or commands. |
| What does MMIO mean? | Memory-mapped input/output; a mapped address resource can refer to device logic rather than ordinary RAM. |
| What is a poll? | A software-initiated check of a condition. |
| What is an interrupt? | An event notification delivered via a platform interrupt mechanism. |
| What does DMA offload? | Per-unit CPU payload copying for the applicable transfer; setup and completion responsibilities remain. |
| What does a DMA address identify? | A device-accessible address under its mapping contract; not necessarily a CPU virtual or physical address. |
| Can a device completion prove persistent storage? | Not without the appropriate durability contract and evidence. |

Score each recall independently: 0 = unable or incorrect; 1 = guided or incomplete; 2 = independently correct and explained. Remediate each 0 or 1 using a fresh example. Pending means no assessment yet, not a score.

After completing the lesson, independently:

1. Distinguish device, controller, device firmware, platform firmware, driver, OS subsystem and application.
2. Explain the four core lifecycle stages: discovery/enumeration, matching/binding, initialization, and usable operation. Distinguish discovery from enumeration and matching from successful binding within those stages.
3. Compare PCIe, USB and firmware-described SoC device discovery; explain why not every device is discovered by scanning an ordinary bus.
4. Explain how an OS driver coordinates resources, MMIO, DMA and completion without granting unrestricted hardware access to applications.
5. Interpret a sanitized inventory, classify at least five claims as supported observation, bounded inference or unknown, and distinguish not reported from explicitly unbound.
6. Identify three failure boundaries and explain a driver/runtime compatibility issue without unsupported diagnosis or remediation.
7. Produce an evidence-labeled device lifecycle diagram and a safe inventory worksheet.

| Depth | Content |
|---|---|
| M — master now | Lifecycle stages, hardware/software role distinctions, evidence reasoning, sanitized inventory interpretation, compatibility intuition and safe observation boundaries. |
| I — introductory | PCI configuration space, vendor/device/class identifiers, Base Address Registers (BARs), USB descriptors, Advanced Configuration and Power Interface (ACPI), Device Tree, driver probe, built-in/loadable drivers, virtual devices. |
| D — defer | Driver source code, kernel module management, firmware updates, actual resource assignment algorithms, configuration-space writes, driver package installation, device passthrough setup, low-level debugging. |

No new coding, electronics, hardware purchase, administrator access or specialized lab equipment is needed. Paper-only work is a complete route to mastery. This lesson is primarily architectural and logical; no new electrical formula is necessary.

## 3. Safety, evidence and study conventions

All register addresses, driver lifecycle state examples and controller operations in this lesson are conceptual or synthetic. Never apply EduIO-v1 addresses to a real computer. Do not access raw MMIO, configuration registers, physical memory, DMA mappings, firmware variables or interrupt handlers. Do not open a computer or PSU, touch energized parts, connect unfamiliar peripherals, rewire hardware, flash firmware, change boot order, edit an EFI partition or bootloader, modify kernel parameters, install drivers or kernel modules, clear TPM data, change keys or encryption, disable Secure Boot, write sysfs, force link modes, change cooling/power settings, reboot, overclock, undervolt, stress hardware or perform privileged operations. Do not update, disable, uninstall, roll back, rebind or rescan devices in Device Manager or another utility. A documentation page may contain remediation instructions; they are not authorized activities in this lesson.

Optional inventory work uses only existing utilities, an owned or authorized machine, ordinary user privileges and the currently running OS. One inventory pass per approved tool and at most one repeat to confirm a non-sensitive field; each attempt must be under 2 minutes and all optional live work in the module under 15 minutes. Stop on permission error, missing tool, security prompt, abnormal heat, smell, noise or instability. No troubleshooting modifications. Save existing work if safe and escalate to the owner/IT or qualified support. If live work is unsuitable, use the supplied paper cases without penalty.

Retain only small text/diagram notes in the existing learning workspace (suggested module total under 5 MiB). Do not export a full report, screenshot sensitive inventory, record complete identifiers, serials, unique instance/device paths, hostnames, usernames, MAC addresses, UUIDs, recovery keys, TPM identities, network details or confidential firmware settings. Manually transcribe broad, non-sensitive categories. A device label A/B/C is enough. No information about another person's computer is needed.

| Evidence label | Meaning in this lesson |
|---|---|
| SYN | Supplied fictional device, specification, report or workflow. |
| CALC | Derived numerical or logical result under explicit assumptions (identify logical inference as such). |
| VENDOR | Model- and revision-specific published specification, not an observed state. |
| OBS | A field or event you actually observed in your authorized environment. |
| UNKNOWN | Unavailable, omitted, ambiguous, unsupported or not established by the supplied evidence. |
| DOC | Documented technical mechanism or interface behavior; not a claim that your machine implements every option. |

An inventory row from a paper exercise is SYN, even when the question calls it a 'reported observation' within the fictional case. The conclusions can be checked logically, but they are not live OBS. UNKNOWN is not a zero value, false value, error code, failure or proof that hardware is absent. Preserve the difference between a negative report and missing evidence.

Study order: predict → explain → draw → reason from evidence → verify against the specified model/documentation → perform guided paper practice → complete a fresh variation → document and remediate. Record actual attempts, source register ID/version/section when checked, assumptions, correction history, unresolved questions and self-score in the existing notebook.

## 4. Who does what? Hardware and software layers

### 4.1 A physical device and its controller

A physical device is equipment with a function: an SSD stores persistent data; a network interface controller (NIC) sends and receives network traffic; a graphics processing unit (GPU) executes graphics or compute operations. A device may be a removable card, integrated silicon, soldered module, or part of a package. A single product can expose several distinct logical functions to an OS. Conversely, a virtual device can expose a similar interface without corresponding to a dedicated physical device.

The controller contains logic that accepts commands, maintains state, coordinates a device's operations and reports results. It may contain registers, queues, small processors, local memory and an engine for data movement. A storage controller understands storage commands; a USB host controller schedules transfers on its USB bus; an Ethernet controller handles network-related functions. The controller cannot be assumed to understand a Python function call, a file path or a user's application-level intention. Software translates those intentions into appropriate operations.

### 4.2 Firmware versus drivers

Firmware is software associated with hardware initialization or operation, often stored in flash or other persistent memory. Platform firmware establishes the platform environment, while device firmware carries out device-specific work. Some device firmware is loaded into device memory by the OS as part of initialization, so firmware need not reside permanently on the device. Its execution role is still distinct from the driver that submits commands on the host side. Some hardware uses hardwired logic without a programmable firmware processor.

A driver is normally part of an OS-side software stack. It may be built into the kernel, provided as a loadable component, or, for some devices and operating systems, implemented partly in user space under OS mediation. The kernel is the privileged core of the OS. A driver need not be a separate download: common devices can already be supported by the OS. A driver package can include binaries, metadata, firmware files and other components, but a package being installed does not prove that a particular device is currently using its driver.

| Entity | Typical responsibility | Do not confuse with |
|---|---|---|
| Application | Request a file read, network send, image capture or compute task | Hardware register programmer by default |
| Runtime/library | Present a programming interface and translate higher-level operations | Kernel device driver |
| OS subsystem | Provide common abstractions, check permissions and coordinate requests | Physical interconnect |
| Device driver | Interpret device interface, prepare requests and handle lifecycle/errors | Controller hardware or device firmware |
| Device controller | Accept supported commands, move data and report status | OS-side driver code |
| Device firmware | Execute hardware-associated control code where applicable | Platform boot firmware or application code |
| Platform firmware | Initialize platform resources and support boot environment | All drivers needed after OS launch |
| PCIe/USB/fabric | Transport requests, payloads and messages | The driver that chooses the operations |

### 4.3 From application request to result

```text
 [Application / runtime]              logical request / result
            ↕
 [OS subsystem: files, network, graphics, ...]
            ↕                         permission / scheduling boundary
 [Device driver / driver stack]
     | control (MMIO / command queue)    ↑ completion / status
     v                                    |
 [Device controller] ---------------------+
     |  device-specific action / firmware where present
     v
 [Device function]

 Separate payload path (example):
 device/controller <--> interconnect <--> authorized RAM buffer
```

This is a functional abstraction. The arrows mean the named operation or information flow, not dedicated electrical wires. The application normally uses an OS interface, such as a file read or a device API, rather than arbitrary MMIO. The OS can enforce permissions and coordinate multiple users of the device. Some specialized approved APIs map resources into user space, but that does not grant blanket access to physical addresses. No such mapping is performed here.

Consider reading a stored file. The filesystem (a later topic) interprets a file path, a storage subsystem organizes the request, a controller driver communicates with the storage controller, and the controller carries out supported data operations. Data may arrive through DMA, and completion may be discovered through polling or an interrupt. The OS validates and returns data or an error. A successful request in this model is evidence of one completed operation, not proof that every operation will work or that a write is durable. A cached file read may not access the storage device at all. Always name the actual evidence boundary.

## 5. The device lifecycle: from existence to usable operation

### 5.1 Four core stages and the distinctions within them

A lifecycle describes stages in the relationship between hardware and software, not a universal fixed timing sequence. Some stages are repeated after authorized hotplug events or resume; firmware and OS may each perform discovery. A device object is an OS representation of a hardware or virtual function, containing identifying information and state. Device objects let an OS manage functions systematically.

| Stage | Question answered | Example evidence | What it does not establish |
|---|---|---|---|
| 1 — discovery/enumeration | Is a function represented in this environment, and what identity/resources are reported? | Inventory entry; class or bus identity | Driver bound, physical health, exact board wiring |
| 2 — matching/binding | Which software is compatible, and is a driver associated with this function? | Candidate driver versus explicit current binding | All initialization or application operations succeed |
| 3 — initialization | Were required resources and device-specific setup established? | Explicit success/failure of initialization in a report | Authorization and success for every application |
| 4 — usable operation | Does an appropriate interface satisfy the intended request? | A documented successful operation under stated conditions | Future reliability, all features, every user's access |

Discovery means finding or learning about an accessible function. Enumeration is the systematic process of recording identities and, where applicable, organizing the device and resource information in the bus/OS model. Depending on the bus, assigning an address can be part of enumeration. Enumeration does not always assign all runtime resources itself. Matching compares identifying information and driver support criteria. Binding establishes the actual association of a driver and device. A match or driver availability is only a candidate until the appropriate association succeeds. Initialization prepares a device for operations, and may occur within the binding/probe process. Do not read the four stages as claiming that every OS reports a separate completed binding before a probe succeeds.

The roadmap uses this original functional lifecycle diagram:

```text
Physical function / platform description
              ↓ discover / enumerate
OS device object + identity + resource information
              ↓ match
Compatible driver? -- no --> visible but not usable through that driver
       yes ↓ initialize / probe
Resource mapping, interrupts, DMA, device-specific setup
              ↓
Usable device interface (if successful)
              ↓
Application / system service
```

The no-driver branch is intentionally distinct from the failed-initialization branch. The phrase 'visible but not usable through that driver' does not exclude another interface or driver supported by a different environment. The diagram shows a simplified successful path; matching, initialization and binding may overlap in real implementations.

### 5.2 Matching, probing and failure paths

A bus subsystem uses identifiers or properties to select a supported driver. A driver can support many devices of a common class, such as a standard USB human interface device (HID), or a narrower set of hardware revisions. A **probe** is a driver initialization callback or process invoked when an applicable candidate is found, for example in Linux. It checks whether the function can actually be initialized, acquires resources and establishes the necessary interface. On failure the association may not complete or may be reported in an error state, depending on the OS. On some systems initialization may be deferred until dependencies are ready. A driver may create several child devices or interfaces. This is not a requirement that all devices use the same function names or API.

```text
Reported function
    |
    +--> no compatible driver selected --> explicit unbound if reported
    |
    +--> compatible candidate
            |
            +--> probe / initialize unsuccessful --> record reported failure
            |
            +--> successful association / setup
                    |
                    +--> application request denied --> not ready for that request
                    |
                    +--> operation fails --> failure reported at this boundary
                    |
                    +--> operation succeeds --> scoped success evidence

If any field is missing, keep that field UNKNOWN.
```

Candidate available, candidate selected, driver bound, initialization successful, and operation successful are different statements. A single OS report may combine several; record only what its wording supports. One reason for failures at any stage may be an unavailable dependency. For instance, a driver needs a supported device interface and the device needs usable power and interconnect resources. But the fact that an interface is unavailable does not establish which dependency is missing.

### 5.3 Resources and initialization

A resource is something a function requires to operate, such as an address range, an interrupt route, a DMA-accessible buffer, or a shared bus path. Initialization may involve requesting a resource, establishing its mapping, checking device readiness, supplying firmware, configuring supported queues, arranging synchronization and registering an interface with an OS subsystem. The order and details depend on the platform and device. The driver also participates in error handling, stopping work safely, releasing resources and power-management transitions. These mechanisms are software responsibilities, not instructions for the learner to modify a system.

For a PCIe storage endpoint, the host might need to prepare register mappings and command/completion queues. For a USB keyboard, a standard class driver may use a much more generic interface. A SoC timer peripheral may be described by firmware, without appearing in a PCI scan. The stages remain useful even though the mechanisms differ. A single PCIe USB host controller can have its own PCI driver and separately expose USB devices needing different drivers. Thus, counting inventory rows is not equivalent to counting physical chips or driver packages.

## 6. How hardware is discovered on different platforms

### 6.1 PCI Express: configuration metadata and resource windows

Recall the root complex, root port, link and endpoint from lesson 03. PCIe topology can contain bridges and switches. Firmware and/or OS bus software uses accessible configuration mechanisms to discover functions and establish a view of the hierarchy. A **PCI function** is a logical device function with a standardized configuration-space representation. A multifunction device can expose more than one function. The bus, device and function identifiers are part of the addressing/identity structure in the exposed environment; they are not guaranteed permanent physical slot identifiers.

Configuration space is a standardized metadata/control space distinct from the operational MMIO register windows of a device. It contains identification and capability information and registers used to describe or configure resources. This is not a file in a filesystem or a pointer to the contents of an SSD. A vendor ID identifies an assigned vendor; a device ID distinguishes a supported function/product in the vendor's scheme; class codes describe broad functionality. Subsystem and revision information may further refine matching. No actual hardware identifiers need be collected.

| Metadata concept | Why it matters | Limitation |
|---|---|---|
| Vendor and device identifiers | Support device/driver matching | Alone do not prove exact board revision, serial or operation |
| Class code | Indicates broad function such as storage/network/display | Class match need not cover all vendor-specific features |
| Subsystem/revision | May refine device-specific support | Availability depends on reporting and device design |
| BAR | Describes an addressable resource; assigned base and mapping support access | Not device payload, not automatically a CPU virtual address |
| Capability metadata | Describes features the function supports | Maximum capability is not current negotiated state |
| Bus/device/function association | Identifies a function in the current exposed PCI hierarchy | Not proof of exact physical slot routing or bare-metal ownership |

A BAR (Base Address Register) can describe a memory or I/O resource. Firmware/OS assigns appropriate ranges according to platform requirements; a driver accesses resources through supported mechanisms. For a memory resource, the assigned address may differ from the address representation used by the CPU; virtual mapping and platform translation may also be involved. A BAR is not itself a DMA buffer mapping. Do not calculate a real host register address by copying a value from an example.

```text
 [Platform firmware and/or OS PCI subsystem]
                     |
              configuration access (conceptual)
                     v
                 [Root port]
                     |
                [Bridge/switch] ---- [Function A]
                     |
                [Function B]
                     |
         identity + class + resource metadata
                     v
       [OS device objects / match / initialize]
```

This drawing shows a possible PCI hierarchy, not a particular motherboard. A root port and switch may expose several functions. The OS can discover the logical hierarchy without proving all physical traces or link widths. Device link training and resource configuration may occur at different times; later renegotiation is possible. An inventory entry cannot be interpreted as a bandwidth measurement. For theoretical PCIe calculations, use the explicit negotiated configuration from the roadmap fixtures or lesson 03, not a guess based on device class.

### 6.2 USB: host-driven discovery and interfaces

Recall lesson 04. A USB host controller and hubs coordinate communication with connected peripherals. In an ordinary host/device path, attachment is detected, the bus establishes an appropriate communication state, host software retrieves descriptors and assigns a bus-relative address, and a configuration is selected. Exact ordering and procedures are protocol-specific. A descriptor is structured metadata supplied by a device: device-level identity, configuration, interfaces and endpoints. An interface represents a collection of related functions; an endpoint is a logical communication source or destination with a defined transfer type. A composite device can expose several interfaces that use different software drivers.

```text
 [OS USB stack / class drivers]
             ↕
 [USB host controller / root hub]
             ↕ upstream link
        [External hub]
             ↙       ↘
 [Device X]           [Device Y]
 identity, class       multiple interfaces
 descriptors           interface-level matching possible
```

For example, a fictional camera with a video interface and an audio interface can require distinct support for each. Successful video initialization does not establish working audio. Device descriptors identify reported capabilities but do not guarantee authorization, working hardware, actual data throughput or a particular power contract. A USB-C connector shape alone is not protocol evidence. A USB device can be visible in a USB listing while its intended interface has no usable driver. A host controller's driver is separate from the driver for a connected peripheral.

### 6.3 Firmware-described platform and SoC devices

Not all peripherals expose a self-enumerating bus interface. Many integrated peripherals in a system on a chip (SoC) have a fixed hardware description, such as a memory-mapped controller with particular register resources and interrupt connections. Firmware or platform descriptions can provide the OS with information needed to create device objects. **ACPI** (Advanced Configuration and Power Interface) defines platform interfaces including hardware description and power management; **Device Tree** is a structured description of hardware and its properties used by supported platforms, including many embedded Linux systems. These are not interchangeable formats, and neither is a universal requirement for every system.

```text
 [Platform description (e.g., ACPI or Device Tree)]
            | identifies resources / compatibility
            v
 [OS platform device object] --> [supported driver] --> [device]
```

A description is information, not a measurement of live hardware health. The OS may still need to probe or validate a function. Firmware may enumerate PCIe or USB devices for its own purposes before loading an OS, and the OS can later construct its own view and use its own drivers. Having firmware support for a bootable storage device does not automatically imply the installed OS has all required runtime drivers. The reverse can also be true: a working OS device is not necessarily a firmware boot target. Lessons 09 and 10 examine those boot-specific distinctions.

| Question | PCIe example | USB example | Platform-described SoC example |
|---|---|---|---|
| Main identity source | Accessible configuration metadata | Host-obtained descriptors | Firmware/platform properties |
| Basic organization | Root ports, bridges and functions | Host, hubs, devices and interfaces | Platform-described device objects |
| Resource context | BARs and platform assignments | Bus addressing, configuration, endpoints | Described address ranges, IRQ and other dependencies |
| Matching basis | Supported IDs/class and properties | Device/interface identifiers and class | Platform identifiers/properties |
| Required conclusion | Enumeration is not proof of usable operation | Enumeration is not proof of driver binding | Description is not proof of functioning hardware |

The table is a conceptual comparison, not a prescription for programming a bus. A SoC may also include ordinary PCIe or USB controllers; integration does not remove their normal discovery mechanisms.

## 7. Integrating the earlier EduIO-v1 model with the driver lifecycle

EduIO-v1 is the fictional device controller contract established in lesson 05. It has a 16-bit byte-addressable CPU physical address space, RAM at 0x0000–0x7FFF and four aligned 32-bit MMIO registers occupying 0x8000–0x800F. This lesson adds no configuration registers, PCI IDs, descriptors, firmware files or actual hardware requirements to that model. Assume a fictional OS has already discovered the controller and that a compatible driver has successfully initialized its required resources for this illustrative transfer. Do not infer these conditions from an inventory line alone.

| Register | Offset | Address | Model semantics |
|---|---:|---|---|
| STATUS | +0x0 | 0x8000 | read only: bit 0 DONE; bit 1 BUSY; other bits zero; reads have no side effects in this model |
| DEST | +0x4 | 0x8004 | read/write: RAM destination base, aligned to four bytes; must be entirely inside modeled RAM |
| LEN | +0x8 | 0x8008 | read/write: transfer length in bytes; allowed values 4, 8, 12, 16 |
| CMD | +0xC | 0x800C | write-only: 1=START; 2=ACK; others invalid |

Initial STATUS=0, DEST/LEN unset, no pending event and the selected destination bytes zeroed. START requires valid aligned RAM destination/length, idle state and no pending DONE. It sets BUSY and clears DONE. Completion copies the first LEN bytes of the read-only source to RAM in the atomic educational model, clears BUSY, sets DONE, and sets one pending event only if interrupt mode is enabled. A valid ACK clears DONE and pending event without changing payload. No real accesses. Do not perform invalid operations, including START while busy or ACK while busy. Notification mode is supplied by the fixture, not an extra register. Address identity and coherence are simplified assumptions of EduIO, not universal DMA guarantees.

### 7.1 Worked request: read eight bytes through the fictional driver

The synthetic source bytes are `10 20 30 40 50 60 70 80 90 A0 B0 C0 D0 E0 F0 01` in hexadecimal. Use DEST=0x0100, LEN=8, interrupt mode enabled. The driver accepts the fictional request only under the assumed permission/initialization contract. The destination must be four-byte aligned, the length must be in the allowed set, and the entire inclusive interval must be inside RAM. End = 0x0100 + 8 − 1 = 0x0107. In decimal, 256 + 8 − 1 = 263. There are 263 − 256 + 1 = 8 byte positions. The alignment check is 256 mod 4 = 0. The interval fits inside the 32768-byte RAM subset.

| Abstract step | Actor and responsibility | STATUS | IRQ pending | First eight destination bytes |
|---|---|---:|---|---|
| 0 — reset | Model starts with zeroed RAM | 0 | no | 00 00 00 00 00 00 00 00 |
| 1 — prepare | Driver validates buffer; abstract writes DEST/LEN | 0 | no | unchanged |
| 2 — submit | Driver START after validation | 2 | no | unchanged |
| 3 — transfer | Controller handles data movement, CPU may do other work | 2 | no | unchanged in atomic model |
| 4 — completion | Controller copies source prefix and signals | 1 | yes | 10 20 30 40 50 60 70 80 |
| 5 — validation | Driver checks status; model synchronization/readiness confirmed | 1 | yes | same |
| 6 — ACK | Driver acknowledges; no extra transfer | 0 | no | same |
| 7 — result | OS exposes the ready result under this contract | 0 | no | same |

These are SYN inputs and derived paper outcomes, never hardware OBS. The poll variation has the same buffer and STATUS states with pending event always no. A driver can obtain the completion state through polling, or use a notification to schedule a check. Neither choice copies the payload through CPU registers. The model proves neither real firmware initialization nor real device timing. The G/I/P/M exercises use explicit fixtures; keep their data and time assumptions separate.

### 7.2 Initialization boundary variations

If the supplied report only says 'EduIO driver known available', you cannot claim the driver is bound. If the report explicitly says 'EduIO bound' but does not provide a transfer result, you cannot claim the result bytes were delivered. If an initialized synthetic driver receives DEST=0x7FFC and LEN=8, the inclusive end is 0x8003, outside RAM: reject before START under the model. This is a rejected request, not a diagnosis that the device is broken. A successfully initialized device can reject an invalid request and still be working as intended.

Distinguish these cases using a request boundary. Do not assume the operating system allows any user to write DEST, LEN or CMD; those are paper labels for privileged driver responsibilities. In real designs, resource ownership, authorization, mapping errors, asynchronous failure, queueing, ordering and cache synchronization all need proper management. Refer to lesson 07 for the reasons why a raw application pointer is not a valid DMA address.

## 8. Evidence-based interpretation of device inventories

### 8.1 The original roadmap cases: A, B and C

Treat the following exact report strings as SYN inputs. They describe a particular fictional inventory, not a hardware specification or live machine result.

- `Device A: PCIe storage controller; class=storage; driver=bound`
- `Device B: network controller; driver=not reported`
- `Device C: USB camera; driver=unbound`

The third line is from a separate synthetic report. Do not join separate reports into an assumed single system topology. Interpret each in its own scope.

| Hardware function | Discovery evidence | Driver evidence |
|---|---|---|
| Device A — PCIe storage controller | Present in the supplied inventory; storage class reported | Explicitly reported bound |
| Device B — network controller | Present in the supplied inventory | UNKNOWN; report does not state binding |
| Device C — USB camera | Present in its separate supplied inventory | Explicitly reported unbound at the report boundary |

For A, the storage class and binding are reported. The filesystem state, controller health, driver version compatibility with a particular application, and actual file-read result are not established. A physical drive might be separate from the controller; the report does not establish any drive's presence or capacity. For B, the missing field cannot be converted to an unbound or failed state. For C, unbound is a reported negative association, not merely a missing field. It does not explain why the association is absent or show whether the physical camera is defective.

A bounded inference is a conclusion logically supported by given evidence and explicitly stated assumptions. For example, since A appears in the fictional report, it was represented in that inventory; this is not proof it was physically connected at the time you read the report. A possible explanation is a hypothesis: 'C may lack a compatible driver' is one possible cause, not a finding. Additional evidence could be model-specific support documentation, an explicit driver-state report or an already available authorized record of ordinary application usage. No modification is needed for these exercises.

### 8.2 Reasoning with unknown information

Keep the evidence type separate from the conclusion. If a field says 'bound', record that as a report within its context (SYN here, OBS only when genuinely inspected). If a field says nothing about driver state, record UNKNOWN. If a real official product page lists support, use VENDOR or DOC according to whether it describes a product capability or general mechanism. Neither establishes current use.

| Claim about the original cases | Classification | Reason |
|---|---|---|
| A is represented in the inventory as a storage controller. | Reported observation within SYN | The row explicitly says so. |
| A's driver is reported bound. | Reported observation within SYN | The field explicitly says bound. |
| A's filesystem is available. | UNKNOWN | No filesystem field or successful file operation. |
| B is visible in this report. | Reported observation within SYN | The report contains B. |
| B is unbound. | UNKNOWN | Not reported does not mean unbound. |
| C is unbound in its report. | Reported observation within SYN | Explicit negative state. |
| C's intended interface cannot be used through a currently bound driver in that report. | Bounded inference | Reported unbound at that scope; another interface/environment is not ruled out. |
| C is physically broken. | UNKNOWN | No functional failure or physical diagnosis supplied. |
| A, B and C share a chipset uplink. | UNKNOWN | No common topology is supplied; C is a separate report. |

Practice the difference between unsupported and contradicted. 'C is bound in its supplied report' is contradicted by the explicit unbound field. 'B is bound' is unsupported, not contradicted by a reported negative. The latter must remain UNKNOWN until the appropriate field is available.

### 8.3 Candidate versus active driver: sanitized Linux-style examples

The following lines are invented summaries of the meanings of ordinary inventory fields, not raw terminal output. Real tools may omit information due to version, environment or permissions. No actual driver names or numeric hardware identifiers are necessary.

| Fictional report | Correct interpretation | Unsupported interpretation |
|---|---|---|
| PCI display function; kernel driver in use: driver-A; kernel modules: driver-A, driver-B | Report identifies driver-A as handling the function; lists candidate modules | Both modules currently handle the same function |
| PCI network function; kernel modules: driver-C; current driver field omitted | Candidate module reported; active binding UNKNOWN | driver-C is active, or the device has no driver |
| PCI storage function; explicit status: unbound | No bound driver at the supplied report scope | Hardware failed electrically |
| USB device X; broad class shown; no driver field | USB function represented; driver UNKNOWN | USB listing proves a usable application interface |
| GPU listed in a VM | Guest-visible function | Exact host slot, CPU lane allocation or physical GPU ownership |

A module is a loadable kernel software component on systems that support such a mechanism. A driver may instead be built in. The phrase 'kernel modules' in a PCI inventory describes possible handling modules, not necessarily loaded modules or the active binding. Do not use a module name as proof of use. Even a clearly reported active binding is narrower evidence than a verified application operation.

### 8.4 A mathematical reasoning exercise: counts are not success rates

Assume an invented inventory of six reported functions in one environment. Two explicitly report bound drivers, one explicitly reports unbound, and three omit the binding field. Let B be the number of reported bound functions, U the number reported unbound, and X the number with unknown binding state. Under this mutually exclusive classification of report fields, B=2, U=1, X=3, and N=B+U+X=6.

- Fraction explicitly reported bound = B/N = 2/6 = 1/3, approximately 33.33%.
- Fraction explicitly reported unbound = U/N = 1/6, approximately 16.67%.
- Fraction with unknown binding = X/N = 3/6 = 1/2, or 50%.

Under the additional binary-state assumption that every unknown function is either bound or unbound at the same instant, the true bound count could be between B=2 and B+X=5 inclusive. The corresponding conditional bounds are 2/6 through 5/6 (33.33% to 83.33%). This is a logical bound, not an estimate of the most probable value and not a confidence interval. If the environment allows transitional or ambiguous states, the additional assumption must be reconsidered. Nothing here establishes how many devices are physically present or how many application operations succeed. Do not report 33.33% as the actual driver success rate.

This elementary example illustrates why denominators and missingness matter in infrastructure inventory dashboards. A list of visible functions is not the population of all physical devices. A field reporting driver association is not an operational reliability metric. Do not extrapolate from small synthetic data to a real organization.

## 9. Failure boundaries and engineering diagnosis

The goal of this lesson is to locate the first explicitly demonstrated failure boundary, not to guess the root cause or attempt a repair. A failure boundary is the stage at which a supplied result first shows that a required condition was not met. Earlier unverified conditions can remain UNKNOWN. In a real system, several problems may exist at once, and the first reported symptom need not be the original physical cause.

```text
Discovery / identity --> match / bind --> initialization --> request / result
      |                       |                 |                 |
      v                       v                 v                 v
not represented        explicitly unbound   setup failed    operation failed
      |                       |                 |                 |
      +-----------------------+-----------------+-----------------+
                              v
                 preserve evidence and uncertainty
                 consult documentation / authorized support
```

| Supplied case (SYN) | Supported boundary | Possible explanations, not findings | Safe next reasoning step |
|---|---|---|---|
| Expected function not represented in a scoped complete fictional inventory | Not discovered in that view | Access restriction, incomplete/filtered view, link/platform issue, absent function | Check scope and assumptions; no hardware manipulation |
| Function discovered, explicitly unbound | Binding not established at stated time | Missing compatible support, configuration/policy, failed probe | Compare published support for exact device/OS; ask authorized support |
| Compatible candidate selected, explicit initialization failure | Setup/initialization boundary | Missing dependency, resource conflict, device-specific failure | Record reported failure category without claiming cause |
| Driver bound, application denied permission | Application access boundary | User authorization, service policy | Record denial; do not bypass restrictions |
| Driver bound, normal-use request returns device error | Operation boundary | Firmware, controller, data path, software or resource problem | Record non-sensitive symptom; consult owner/IT |
| Device entry present but driver field omitted | No binding failure established | Field unavailable or omitted for many reasons | UNKNOWN; paper fallback or approved status-only evidence |

For the first row, even a complete inventory for an exposed guest view cannot establish physical absence on its host. For the third row, do not claim that binding succeeded merely because a candidate was selected. For the fourth and fifth rows, a driver reported bound is compatible with an operation failing. A denial may be correct enforcement rather than a defect. A diagnosis must respect the actual model, operating system, report time and security policy. Avoid 'reinstall everything' reasoning: changing a system before understanding evidence can obscure symptoms, introduce new failures and violate policy.

If an actual system unexpectedly reports an error, do not run diagnostic stress loads, driver reset operations, repeated retries, scans or repair commands as part of this lesson. Stop optional observation when appropriate, preserve the minimal sanitized notes, and escalate to authorized support. A paper reasoning exercise already satisfies the learning objective.

## 10. Driver/runtime compatibility, virtualization and downstream relevance

### 10.1 Different layers of compatibility

Device compatibility is not a single yes/no fact about a connector. A device can fit physically but use an unsupported interface, or negotiate a lower link speed. It can be detected yet lack a supported driver. It can be bound yet require an additional runtime that is absent or incompatible. Even an otherwise compatible stack can deny a user permission or have insufficient memory. This is why professional engineering distinguishes the platform support matrix from a successful workload execution.

```text
 [AI application / framework]
             |
      runtime / compute library
             |
       OS driver interface
             |
    kernel-side device support
             |
   accelerator firmware / hardware
             |
    PCIe or integrated data paths
```

The drawing is a simplified dependency chain; implementations can split user-space/kernel-space driver components differently. GPU compute libraries commonly depend on device family, host OS and driver/runtime compatibility. A newer runtime does not necessarily require the newest possible driver, and an older driver is not necessarily incompatible: vendors may specify backward, minor-version or forward compatibility under conditions. Use the applicable official compatibility matrix when interpreting a particular real system. Do not prescribe versions without matching the hardware, driver and runtime facts. The dedicated GPU and AI accelerator architecture module later develops these dependencies in more detail.

Worked compatibility case (SYN): a GPU is discovered and the host driver is reported bound. The fictional runtime requires interface version R2, but the supplied driver report says only R1 is exposed, with no applicable compatibility layer under the case assumptions. A compute request explicitly returns 'unsupported runtime interface'. This supports a runtime-interface compatibility failure in the specified case. It does not mean the GPU is broken, the PCIe link is miswired or the firmware must be flashed. In an actual deployment, the approved support matrix and authorized environment management would determine the safe resolution; this lesson does not perform it.

A variation: a different runtime has a documented compatible R1 path and the device is bound, but no operation is reported. Compatibility is plausible under those assumptions, yet application readiness remains UNKNOWN until actual scoped evidence is supplied. Do not manufacture a successful inference test to close the gap.

### 10.2 Virtual machines and containers

A virtual machine (VM) exposes a virtual hardware environment to a guest OS. The guest may see emulated or paravirtualized devices, and some configured environments can expose assigned physical devices. A guest-visible inventory is evidence about that guest's view. It does not prove exact physical host topology or access to the underlying equipment. Firmware descriptions inside a guest may also describe virtual hardware.

A container normally shares its underlying host kernel (sometimes the kernel of an intervening VM) rather than supplying an independent kernel and all hardware drivers. Device access depends on the environment's host-side support, assigned/exposed resources, authorization and compatible user-space software. A container image containing a GPU library cannot by itself create a physical GPU or a working host kernel driver. Do not change container permissions, install drivers, enable passthrough or attempt to expose a device as part of this lesson.

### 10.3 Engineering trade-offs and limitations

Standard classes and OS abstractions can reduce software variation: one generic driver may support many devices using a documented interface. Specialized drivers can expose additional features or optimize performance, but may require maintenance across OS releases and device revisions. Built-in drivers reduce some deployment dependencies; separately managed software can allow updates on a different schedule but adds version coordination. Firmware and driver versions can interact. All of these require appropriate compatibility and security management by authorized maintainers.

Abstraction allows application developers to use stable interfaces rather than depend directly on controller register layouts. It also means a symptom can appear above the true failure layer. A data pipeline that times out reading a file may be affected by storage, filesystem, network, permissions or application code. A model training job failing to initialize an accelerator may involve the runtime, driver, device visibility, memory availability or policy. The disciplined approach is to map dependencies, distinguish observed states from hypotheses and use approved evidence, not immediately change hardware configuration.

| Engineering discipline | How this lesson contributes | Depth deferred to later study |
|---|---|---|
| Software/backend engineering | Understand why application APIs depend on OS/device support and return errors | System calls, language bindings and error propagation internals |
| Data engineering | Distinguish recognized storage/network controllers from available storage/network services | Filesystems, network protocols and production data pipelines |
| DevOps/SRE/platform engineering | Separate inventory, configuration, health and readiness signals | Authorized provisioning, incident response and observability |
| Distributed systems | Recognize host dependencies behind service failures | Fault isolation, retries, scheduling and distributed reliability |
| ML/DL/MLOps | Reason about accelerator and runtime prerequisites | Training libraries, device placement and deployment pipelines |
| AI infrastructure | Interpret driver/runtime/host compatibility and resource availability | Accelerator architecture, fleet management, isolation and performance optimization |

## 11. Guided practical activities — paper first, optional read-only observation

Complete activities A–D before the independent assessment. Use pen/paper or a fenced text diagram in the existing learning notebook. Read the prompt before the solution, retain your first attempt, and explain corrections in your own words. No programming or device changes are required.

### Activity A — reconstruct the lifecycle and device stack

1. Draw a PCIe storage endpoint, root port and host bus subsystem. Draw the OS device object separately from the physical endpoint. Label which arrow represents discovery information.
2. Add a matching decision and a candidate driver. Draw initialization with resource mapping, interrupt/DMA preparation where applicable, and a successful interface. Add an unbound branch and a failed-initialization branch.
3. Draw an application requesting a file through an OS subsystem. Identify the driver command path, payload path to RAM, completion path and returned result. Mark device firmware as separate from the host driver.
4. Compare with a USB keyboard using a class driver. Add a SoC peripheral described by firmware. State why neither requires the exact same identification mechanism as PCIe.
5. Redraw one successful path and one failure path without looking at the lesson. Check arrow direction, names and the distinction between metadata, data and control.

Expected reasoning: a discovered function must be represented before the model can match a driver. A candidate may fail to initialize. The successful interface depends on resources and setup; request permission and operation success remain separate. An application uses an OS interface, and the hardware can move payload through DMA rather than the CPU copying every byte. The USB and SoC cases use their applicable discovery mechanisms. A missing discovery field does not prove a physically missing device.

### Activity B — evidence interpretation with original and downstream fixtures

Make the three-column table (hardware function, discovery evidence, driver evidence) for A, B and C from section 8.1. Keep C's separate-report scope. Classify each statement below as reported, bounded inference, or UNKNOWN; distinguish SYN from OBS separately. Write a specific non-sensitive missing field that would be required for a stronger conclusion.

- A is visible as a storage controller and its driver is reported bound.
- A's attached storage has a usable filesystem.
- B has no bound driver.
- C is explicitly unbound in its report.
- C cannot be used through a currently bound driver in that report.

Expected classifications: reported, UNKNOWN, UNKNOWN, reported, bounded inference, respectively. The filesystem availability would require relevant actual filesystem/operation evidence, not just another enumeration row. B would require an explicit scoped binding report. C does not establish permanent failure or physical damage.

The following inputs are copied from the roadmap's integrated fixture descriptions. These are SYN report fields, not observations. Do not add a device lifecycle outcome merely because the fixture later includes an assumed working transfer.

| Fixture | Supplied driver evidence |
|---|---|
| G | GPU and storage drivers reported bound; EduIO driver known available; USB peripheral driver status not reported |
| P | storage A bound; EduIO bound; network discovered but driver not reported; USB class driver reported bound |

For G, list the GPU and storage as reported bound, EduIO as driver available but binding not established by the inventory field, and the USB peripheral as UNKNOWN binding. For P, distinguish storage A, EduIO and USB class driver reported bound from the network function with UNKNOWN driver state. No individual report implies physical routing, health, exact link speed or a successful application result. Later fixtures can stipulate working operations separately; the inventory evidence alone remains limited. Consult the exact fixture for any additional assumptions rather than inventing fields.

### Activity C — choose an approved inventory route or use the paper alternative

**Paper route (fully sufficient):** select the original inventory in activity B or the sanitized examples in section 8.3. Record date actually completed, case label, SYN mode and fictional environment. Fill the blank worksheet below with three entries. Make two supported statements and two explicitly UNKNOWN statements. Explain which field would be needed to establish driver binding and which would be needed to establish a usable operation. Do not label supplied statements as your own hardware observations.

**Optional live route:** only with owner/IT authorization, ordinary user privileges, safe conditions and an already available tool. Use only the currently running OS. If unfamiliar with the utility or shell, select the paper route. No installations, access escalation or modifications. Choose a single route below; do not seek every field at once.

| Environment | Approved existing route | Record only | Limits / fallback |
|---|---|---|---|
| Windows desktop | Open Device Manager from Start; look at existing categories such as Display adapters, Storage controllers, USB controllers; view an existing status/property field if safe | Broad function, non-sensitive model and reported driver/status field if exposed | Do not update, disable, uninstall, roll back, scan, change properties or view unique instance paths. If binding cannot be established, UNKNOWN. |
| Linux native/VM | Existing `lspci -nnk` for PCI inventory; optional existing `lspci -t` for exposed bus tree | Broad PCI class, active driver if explicitly reported, clearly visible logical topology relationship | No sudo, detailed configuration dumps, config writes, sysfs access or forcing missing tools. Guest view is not host topology. |
| Linux native/VM | Existing `lsusb` for broad USB inventory | Non-sensitive device class/model only if visible | No verbose reports, serials or device paths. Does not by itself establish driver status or current power/data contract. |
| macOS | Apple menu → System Settings → General → About → System Report, or Option + Apple menu → System Information, where available | Broad hardware category, chip/CPU family, USB/Thunderbolt category, relevant reported status if exposed | Avoid serial/UUID, detailed export, startup/security utilities, reboot/recovery or changes. A category alone does not establish binding. |
| Paper | Supplied sanitized case | Synthetic broad function, reported status and limitations | Equivalent reasoning assessment; no live evidence implied. |

Linux-only optional commands, copied from the approved module observation procedure. These are inventory displays, not hardware-control commands. Read and understand each line before any optional use; do not run as a combined script. Select the relevant command only. The shell's `command -v` checks that the command exists; `>/dev/null` discards that lookup output; `&&` runs the second command only if lookup succeeds. No installation if unavailable.

```sh
command -v lspci >/dev/null && lspci -nnk
command -v lspci >/dev/null && lspci -t
command -v lsusb >/dev/null && lsusb
```

`lspci` lists PCI devices; `-nn` requests numerical identifiers and names, and `-k` requests the current handling kernel driver and potential modules where available. Do not copy the numerical identifiers, raw lines or instance paths into notes. `-t` requests a tree of exposed buses/bridges/functions, not a full physical routing schematic. `lsusb` lists exposed USB devices. Use no other flags in this exercise. If a command produces a permission error, missing-command result, unexpected output or sensitive content, stop and use paper. Do not retry with sudo. If no driver field is visible, record UNKNOWN rather than trying increasingly detailed commands.

For Windows, an already visible device status or reported error can be noted in general language, without selecting a remediation option. Device Manager status wording and available fields depend on the OS and device. An installed driver package or named provider does not necessarily establish current binding and successful operation. For macOS, report only explicitly visible broad fields; System Information can include sensitive machine details, so do not save the report. For any OS, avoid capturing screenshots and do not use active tests just to verify device readiness. Use documented observations from normal usage only if already available and safe.

Blank worksheet — fill genuine values only. For paper mode, explicitly identify the source as SYN. For live mode, record what was actually visible, not expected output. Use the source-register route in the module README/roadmap to identify relevant documentation and note the actual tool/OS version if known.

| Field | Learner record |
|---|---|
| Date and mode (SYN paper / OBS optional) | ___ |
| Environment (OS family/version if safely known; physical/VM/container/UNKNOWN) | ___ |
| Fixture or utility / permitted fields | ___ |
| Prediction before inspection | ___ |
| Source ID/version/section | ___ |
| Time/permission constraints met | ___ |
| Unavailable fields and reason | ___ |
| Discrepancy, correction and fresh retest | ___ |

| Hardware function (sanitized label) | Discovery evidence | Driver evidence |
|---|---|---|
| ___ | ___ | ___ |
| ___ | ___ | ___ |
| ___ | ___ | ___ |

Complete the worksheet with a separate paragraph about what cannot be inferred (e.g., exact physical routing, negotiated rate, USB power contract, device health or application readiness). If you are comparing a specification to an inventory, use separate VENDOR and OBS labels. Do not turn a supported maximum into a reported current state.

### Activity D — trace a driver-mediated EduIO request and locate failure boundaries

Assume a fictional initialized EduIO-v1 driver with an authorized RAM buffer. Use DEST=0x0200, LEN=12, polling mode. Start with the buffer all zeros and STATUS=0. Predict each register address, check alignment/range, trace control, payload and notification, then show the state after ACK. Compare to a separate variation DEST=0x7FFC, LEN=8. Explain why the second request must not START. These are paper calculations, not device programming.

Now choose three synthetic lifecycle failures: not represented in a given view, discovered and explicitly unbound, and bound but an intended operation returns an error. Draw the first evidenced failure boundary in each. Add a fourth case where binding is not reported and show it as UNKNOWN, not unbound. Explain what independent additional evidence could narrow each cause safely; do not introduce an active repair.

Expected results after your own attempt: DEST, LEN and CMD abstract addresses are 0x8004, 0x8008 and 0x800C. STATUS is at 0x8000. The valid destination ends at 0x020B (512+12−1=523 decimal), is four-byte aligned and fits in RAM. The model sequence 0→2→1→0 leaves bytes `10 20 30 40 50 60 70 80 90 A0 B0 C0` intact after ACK; IRQ pending remains no throughout polling. The invalid interval ends at 0x8003, crossing the RAM boundary; no START. A bad request is not proof of a hardware fault. Match each failure boundary to section 9 and do not make an unsupported diagnosis.

## 12. Common misconceptions and corrections

| Misconception | Correct reasoning |
|---|---|
| A driver is a physical controller. | Controller is hardware logic; driver is OS-side software. |
| Device firmware and driver are the same because they come from one vendor. | Their execution locations and responsibilities differ; firmware can be uploaded by a driver without becoming host driver code. |
| A driver always requires a download. | Support may be built into the OS or already available as a loadable component. |
| Enumeration and initialization are the same. | Enumeration establishes a representation and information; setup must still succeed. |
| A matching driver is already bound. | A match is a candidate; successful association is distinct and may require a successful probe. |
| A module listed as capable is the active driver. | Potential support is not the same as current use. |
| An omitted driver field means unbound. | The field is UNKNOWN unless an explicit negative report supports unbound. |
| A bound driver guarantees a healthy device. | Binding is not a functional operation or health result. |
| A PCI inventory gives the exact motherboard wiring. | It reports the exposed logical view; actual routing requires appropriate platform evidence. |
| A USB controller's driver supports every connected peripheral. | Host-controller support and peripheral/interface support are separate. |
| Every device is discovered by scanning PCI configuration space. | USB has its own discovery mechanisms, and some SoC devices are firmware-described. |
| BAR is a user pointer or a DMA buffer. | A BAR describes a device resource; mapping and DMA addressing are separate. |
| A VM inventory establishes physical host ownership. | It establishes a guest view only, unless other evidence is supplied. |
| A GPU library in a container creates a working GPU driver. | Host-side device support and permitted exposure plus compatible user software are needed. |
| An error code proves the exact defective component. | It indicates a reported condition, not necessarily the root cause. |
| A driver problem should be fixed immediately by reinstalling or flashing. | First establish scope and evidence; configuration changes are outside the authorized learning activity. |

## 13. Independent knowledge and reasoning assessment

Complete Q01–Q12 without looking at the answer key. Draw rather than memorize the diagrams. Label each supplied case as SYN and any real observation as OBS only if genuinely obtained through an approved route. State an unknown where evidence is missing. For arithmetic, show the units and assumptions.

| ID | Question |
|---|---|
| Q01 | Explain the difference between a device controller, device firmware and OS driver. Give one responsibility of each. |
| Q02 | Draw the four lifecycle stages, separating discovery from enumeration and matching from actual binding. Show a failed probe. |
| Q03 | Compare PCI configuration metadata, USB descriptors and firmware-described SoC devices. Why is a PCI scan not universal? |
| Q04 | Distinguish a BAR, an operational device register, a CPU virtual address and a DMA address. Does a driver candidate establish a resource mapping? |
| Q05 | A synthetic inventory reports a GPU visible, a compatible module listed, and no active-driver field. Classify the evidence and name two unsupported conclusions. |
| Q06 | Using the original A/B/C cases, classify five claims: A bound, A filesystem ready, B unbound, C unbound, and C physically broken. Explain each. |
| Q07 | A USB camera exposes a video interface and a microphone interface. Video has an explicit successful operation, microphone status not reported. What can be concluded, and what remains unknown? |
| Q08 | Given a reported inventory of eight functions: three explicitly bound, two explicitly unbound, three unknown. Calculate the reported fractions and conditional bounds on the number bound if each unknown is binary bound/unbound. Explain why this is not a health rate. |
| Q09 | In EduIO-v1, with initialized driver and interrupt mode, DEST=0x7FF8 and LEN=8, calculate end and trace STATUS, IRQ pending and buffer. For LEN=12 at the same address, explain why START is invalid. |
| Q10 | Draw the failure boundary for an unrepresented function in a scoped inventory, an explicitly unbound function, and a bound device returning an error during an operation. Does any prove a specific electrical fault? |
| Q11 | A guest sees a GPU; the application runtime reports an unsupported driver interface. What can be inferred about guest visibility, the failure boundary and host physical topology? Can a container solve this solely by bundling a library? |
| Q12 | Name an approved inventory route for your chosen OS or the paper fallback, what to record, three operations that are forbidden, and what to do if a field is unavailable or access is denied. |

## 14. Answer key — consult only after the independent attempt

**Q01.** Controller = hardware logic accepting commands and coordinating operations. Device firmware = hardware-associated code, often running on a device processor. Driver = OS-side software mapping requests to hardware operations and managing resources/completion. A firmware update and a driver update act on different components, even when the same package contains both.

**Q02.** Represent discovery/enumeration → matching/binding → initialization → usable operation. Discovery learns about a function; enumeration records identity/resource information. Matching identifies candidates; actual binding depends on the applicable association/probe procedure. Draw a branch for no matching driver and another for unsuccessful initialization. A successful association alone is not proof of all later operations. The stages can overlap in practice.

**Q03.** PCIe uses accessible configuration information for functions organized under root ports/bridges. USB host software obtains device/interface descriptors and organizes bus-relative addressing/configurations. A platform-described SoC peripheral may have its identity and resources supplied by ACPI or Device Tree, not self-enumerated on PCI. All require appropriate OS representation and support before intended use.

**Q04.** BAR describes a PCI device address resource; an operational register is an interface location within the device's documented register model. A CPU virtual address is meaningful in a CPU address context; a DMA address is meaningful to an authorized device under its mapping. They can have different values. A driver candidate is no proof that resource setup or mapping has occurred. Do not access any addresses on actual hardware.

**Q05.** Within SYN, GPU visibility and candidate-module listing are reported observations. Active binding UNKNOWN. Neither active driver association nor hardware health is established; exact slot routing and application readiness are also unsupported. Do not call the candidate driver active or conclude that there is no driver.

**Q06.** A bound: reported within its SYN case. A filesystem ready: UNKNOWN. B unbound: UNKNOWN because the report omits driver information. C unbound: explicitly reported in its own separate SYN report. C broken: UNKNOWN. Do not combine the three into a single board inventory.

**Q07.** Video has a scoped successful operation according to the supplied case. Microphone operation and driver status are UNKNOWN. Both may belong to one device but distinct interfaces; evidence for video does not prove audio readiness. The case does not establish every feature of the camera, the current USB power contract or future reliability.

**Q08.** N=8, B=3, U=2, X=3. Reported fractions are 3/8=37.5%, 2/8=25%, and 3/8=37.5%. Under the stated binary assumption, bound count in [3,6], or 37.5%–75% inclusive. It is a bound on associations for the eight reported functions, not on the actual number of physical devices or working applications. The unknown category remains unknown.

**Q09.** DEST=0x7FF8 (32760), LEN=8; 32760+8−1=32767=0x7FFF. Aligned and inside RAM. Starting zeroed buffer; STATUS 0→2→1→0. In interrupt mode, IRQ pending false until completion, true on DONE until ACK, false after ACK. At completion bytes `10 20 30 40 50 60 70 80` occupy 0x7FF8–0x7FFF; ACK leaves them unchanged. LEN=12 gives 32760+12−1=32771=0x8003, crossing the boundary. Do not START or perform a transfer for that invalid input.

**Q10.** First: not discovered in the supplied view; physical absence UNKNOWN. Second: no association reported at the binding boundary; cause UNKNOWN. Third: reported operation failure even with bound driver; cause UNKNOWN. An explicit initialization failure would identify another boundary. None proves a particular electrical defect or authorizes physical intervention.

**Q11.** Guest-visible GPU representation is reported; the unsupported interface identifies a runtime/driver compatibility symptom at the request boundary. Exact host wiring, physical ownership and hardware health are not established. A container library alone cannot create compatible host device support. Use applicable compatibility documentation and authorized support; no configuration changes required for the answer.

**Q12.** Choose an approved existing read-only route described in activity C or a paper SYN case. Record only broad hardware function, explicit reported association/status and relevant environment context, with unknowns and source/version if available. Examples of prohibited actions: installing/uninstalling drivers, changing firmware settings, accessing MMIO, elevating permissions, rescanning devices, exporting full reports. Stop on a permission error or unexpected prompt and use paper rather than bypassing a restriction. No new hardware or system changes.

## 15. Fresh mastery assessment and independent remediation

Hide the key in section 15.2 until all five tasks have been attempted. This is a supplementary lesson-level case, not a replacement for the module's later formative bank or independent lab/project. All values are synthetic. No actual device testing is required.

### 15.1 Fresh case L8-F

A fictional authorized VM exposes four device functions. The report records:

| Function | Supplied report |
|---|---|
| D | PCIe storage function represented; current driver explicitly bound; no filesystem/operation result |
| E | USB camera represented; compatible driver available; active-driver field omitted |
| F | Firmware-described timer function represented; driver explicitly unbound |
| H | GPU represented; driver bound; application request returns unsupported runtime interface; synthetic runtime R3 requires a capability that the reported driver R2 lacks under this case's compatibility policy |

No host board details, negotiated link rate, hardware health, complete firmware description or real device identifiers are supplied. The VM device functions need not correspond one-to-one with physical devices. No system changes are authorized.

- T1: Draw the four lifecycle stages and the application-to-device stack. Include the matching and initialization failure paths; label control, payload and notification directions for a DMA-capable storage example.
- T2: Interpret the four rows using separate discovery and driver columns. Name at least one UNKNOWN per row and compare E with F. Classify five statements: D bound; D filesystem available; E unbound; F unbound; H's unsupported runtime interface is reported. State evidence type and conclusion status.
- T3: Explain why PCIe discovery, USB enumeration and a firmware-described timer can differ. Identify what a BAR describes and why a candidate driver is not evidence of completed initialization.
- T4: Locate H's evidenced failure boundary and explain why host wiring and physical damage are UNKNOWN. Explain what documentation would be needed for a stronger compatibility conclusion. Describe why a container cannot create host-side hardware support on its own.
- T5: Produce a minimal, dated learning-note entry (paper SYN). Include the chosen environment, scope, the two veto checks, two supported statements and two unknowns; identify five prohibited operations and one safe response to an unavailable field. Explain how to use the optional authorized inventory route or paper fallback without collecting unique identifiers.

### 15.2 Reference reasoning for L8-F

T1: OS learns/records function identity and resources, finds a candidate, initializes/binds according to applicable OS procedure, exposes a suitable interface if successful. Application issues a logical request through OS/runtime; driver coordinates resource/control actions; controller moves payload over the interconnect to authorized RAM; event/status returns to driver; validation/synchronization precede exposing the result. No matching candidate and failed initialization are distinct branches. No claim of actual transfer is made by drawing a path.

T2: D discovery reported and bound reported, filesystem/operation UNKNOWN. E discovery reported and candidate available, active binding UNKNOWN; unlike F it is not explicitly unbound. F discovery reported through its platform-described representation, unbound reported, reason and health UNKNOWN. H discovery/binding and interface error reported, host topology and hardware health UNKNOWN. Five claims: reported, UNKNOWN, UNKNOWN, reported, reported. All inputs remain SYN, not OBS. The claim that E is unbound is unsupported; claiming F bound in this same snapshot would contradict its report.

T3: PCIe configuration metadata, USB host-obtained descriptors and firmware-described platform properties are different mechanisms. BAR describes PCI resources, not ordinary device payload or arbitrary pointers. A compatible driver may not successfully probe or obtain its resources. Do not imply all devices are on PCIe.

T4: H has a reported failure at runtime compatibility/operation boundary, with the lack of R3 support stipulated by the case; that supports a compatibility explanation under those assumptions. Actual driver/runtime versions, platform and official support matrix would be required in a real deployment. A VM inventory does not establish host slot routing, and a container image cannot supply missing host support simply by bundling a user-space library.

T5: Learner records actual completion date, SYN mode, fictional VM and selected fields; no real identity or actual hardware state is implied. Supported: F unbound, D bound in this report. Unknown: E active binding, D filesystem availability, among other examples. No installing/removing drivers, no rescanning, no firmware changes, no privileged operations, no raw MMIO/DMA, no sensitive data export. If unavailable, note UNKNOWN and use paper or authorized support. Score and veto outcomes remain for the learner to complete, not prefilled.

### 15.3 Mastery checklist

| Gate | Independently demonstrated evidence | Score (0/1/2 or Pending) |
|---|---|---|
| M1 — roles and lifecycle | Correct four stages and distinctions, draw stack plus two failure branches, explain controller/driver/firmware | Pending |
| M2 — discovery and resource concepts | Correct PCIe, USB and platform description comparison; distinguish BAR and candidate/probe | Pending |
| M3 — inventory evidence | Interpret A/B/C and fresh inventory; classify at least five statements, preserve UNKNOWN and source scope | Pending |
| M4 — failure and compatibility | Identify three failure boundaries and explain a driver/runtime issue, no unsupported diagnosis | Pending |
| M5 — safe practice and reproducibility | Complete paper or approved sanitized worksheet; explain safe route, evidence restrictions, corrections and independent defense | Pending |

The five gates implement the roadmap's lesson-08 requirements. Score 2 means independent correct reasoning and explanation, not recognition of the key. Score 1 means partial or guided; score 0 means unable or incorrect. A Pending gate is unassessed. Every gate must be at 2, and safety and evidence-integrity vetoes must separately pass. No average or total score compensates for a failed gate. The lesson score is not a project grade or module mastery decision.

For remediation, retain the original attempt. If M1 fails, redraw a different device stack without copying; if M2 fails, compare a keyboard, PCIe NIC and firmware-described timer; if M3 fails, use a fresh inventory with one explicit unbound row and one omitted field; if M4 fails, distinguish a failed probe from an application permission denial in a different scenario; if M5 fails, complete the paper worksheet with a new synthetic report and explain why no unsafe action is needed. Reassess independently with a fresh variation, record the result and date, and leave unresolved items pending. Revisit after 1–3 days and before the later integrated system-performance assessment module. Do not proceed until the required competency gate is satisfied.

## 16. Learning summary and handoff

The key insight is that a device can be detected, a driver can be available, a driver can be bound, resources can be initialized, and an application operation can succeed or fail—these are related but not interchangeable states. Discovery mechanisms vary across PCIe, USB and platform-described hardware. The OS and driver mediate access to hardware resources; the controller and device firmware have distinct hardware-side responsibilities. DMA and interrupts support the operation but do not replace the driver lifecycle. Evidence must match the claimed boundary. An unreported field stays UNKNOWN, while an explicitly negative report establishes only the negative condition in its own scope.

Update [learning-notes.md](learning-notes.md) with your own explanation, diagram, inventory reasoning, initial attempt, correction, source ID/version/section, evidence classification, unknowns, date and mastery score. No learner observations or assessment results are supplied by this lesson. For source navigation use the established module register (R09, R07, R15–R18 and R05) through the module orientation, not inferred real device specifications. The guided and independent labs and assessed project will integrate these concepts with the earlier controller fixtures and later boot paths.

**Next theory lesson:** [09-bios-uefi-post-and-boot-order.md](09-bios-uefi-post-and-boot-order.md). It explains firmware startup, POST, boot-device selection, boot policy and platform-dependent legacy BIOS/UEFI paths. Do not confuse pre-OS discovery with runtime OS driver initialization, and do not reboot or change firmware settings for this lesson.
