# 04 — USB and Device Interface Basics

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/` (Stage 0)  
**Category:** `C02-Computer Hardware and Processor Architecture/`  
**Module:** `07-Motherboard-Buses-Devices-and-System-Boot/`  
**Document:** `04-usb-and-device-interface-basics.md`  
**Version:** 1.0

## 1. Introduction: one connector does not imply one capability

Universal Serial Bus (USB) is a family of communication specifications for connecting computers and other hosts to devices such as keyboards, cameras, storage drives and hubs. USB also defines ways to deliver electrical power. A single cable may carry data and supply power at the same time, but neither the available data rate nor the available power can be inferred merely from the shape of the cable connector.

Consider a laptop with two USB-C ports. One may support only a basic USB data mode and charging; another may support high-speed USB4, display transport and charging. Both connectors can look identical. A cable can physically fit either port yet support only a subset of those capabilities. The attached device, the controller and the software must also be compatible with the desired operation. A mechanical fit is not a complete system compatibility test.

This lesson introduces the USB path from application software through an operating system (OS), USB host controller, cable and optional hub to a peripheral. You will distinguish the physical connector, the data protocol, rated speeds, the actual negotiated mode and the power contract. You will learn why these are separate engineering facts, how they interact, how to calculate a raw rate ceiling and how to reason about a shared connection. You will also recognize why a USB device may be detected yet not usable by an application.

USB is an important example of the principles from lessons 01–03: controllers communicate through interconnects, protocols govern information exchange, and finite shared resources constrain throughput. It is not PCIe simply because a USB host controller or an internal device behind an enclosure may use PCIe. Different interfaces have different protocols, topology, rate conventions, scheduling and overhead.

## 2. Prerequisites, outcomes and boundaries

| Prior learning | Recall before starting |
|---|---|
| Module 00 | Safe practice, independent explanation, evidence discipline and mastery scoring. |
| Modules 01–02 | Peripherals, input/output (I/O), binary and decimal units, bits versus bytes. |
| Modules 03–04 | Digital signals, state, CPU requests and memory operations. |
| Modules 05–06 | Latency, bandwidth, storage devices, storage interface versus media performance. |
| Lesson 01 | Motherboard, SoC, controllers, shared upstream links and separate power paths. |
| Lesson 02 | Serial links, protocol fields, address/data/control information and request/response. |
| Lesson 03 | Line rate, protocol overhead, negotiated configuration and bottleneck reasoning. |

### 2.1 Readiness diagnostic

Attempt without a calculator or answer key first. (a) Convert 8 Gbit/s to decimal GB/s before overhead. (b) Convert 480 Mbit/s to decimal MB/s. (c) Explain why a cable's physical connector is not its protocol. (d) Explain the difference between a shared and a dedicated link. (e) Multiply 20 by 3 and state the result if the operands represent volts and amperes.

Check after attempting: (a) 1 GB/s; (b) 60 MB/s; (c) the connector is a physical mating interface, whereas the protocol specifies how information is exchanged; (d) multiple flows contend for the common resource on a shared link, whereas a dedicated link is allocated to one path, though other system resources may remain shared; (e) 60 W (watts) in the stated DC model. Review the relevant previous topic and solve a fresh example if any answer requires guidance. No actual electrical experiment is involved.

### 2.2 Learning objectives and depth

By the end, independently identify the roles of the host, host controller, hub, cable and device; distinguish Type-A, Type-B and Type-C from protocol generations; classify rated and negotiated data capabilities, supported power and actual power contract; calculate raw byte-rate and transfer-time bounds; calculate DC power from supplied voltage and current; identify a shared hub bottleneck; draw the host-to-device path; explain enumeration versus driver binding at introductory depth; and record what is known or unknown without inventing hardware facts.

**M — master now:** connector/protocol/power distinctions, component roles, rate and time mathematics, DC power arithmetic, shared-link reasoning, evidence and safety. **I — introductory:** descriptors, endpoints, enumeration, role negotiation, alternate modes, USB Power Delivery (PD), controller interrupt and DMA interaction. **D — defer:** packet formats, signal integrity, USB4 tunneling implementation, PD message encoding and state machines, compliance testing, firmware and device-driver programming. The introductory material enables reasoning, not low-level implementation.

## 3. Evidence, terminology and safety

All examples labeled SYN are invented specifications or situations; CALC denotes derived values under stated assumptions. DOC refers to documented mechanisms; VENDOR denotes a published model-specific specification; OBS is a learner's actual observation made in an authorized setting; UNKNOWN is an unavailable or unverified fact. A printed speed marking, even if genuine, does not constitute a measurement of the current link. A documented PD limit is not an actual observed contract. No hardware measurements or learner results are supplied here.

Use the root [README.md](README.md) safety rules and [learning-notes.md](learning-notes.md) evidence template. All data rates and power examples can be completed on paper, with no device attached. Do not open equipment, attach unfamiliar devices or cables, test charging combinations, measure current or voltage, access live electrical contacts, install software or drivers, modify firmware, boot settings, security settings, kernel configuration or power limits. Do not initiate USB reset, re-enumeration, device removal, forced speed changes or data transfers to test performance. Never try an unknown USB device merely to identify its capabilities. Do not circumvent permissions or inspect raw device registers.

Optional observation is limited to approved existing read-only views of already present devices or their documentation. One pass per tool and at most one repeat of a non-sensitive field; under two minutes per inspection attempt and under fifteen minutes overall optional work. Keep notes small (suggested total under 5 MiB), not complete machine reports. Do not capture serial numbers, unique device paths, usernames, recovery keys, network information or proprietary settings. Stop on a permission prompt, instability, security warning, unexpected heat, smell or noise. Do not attempt repair; follow owner/IT instructions. An absent field is UNKNOWN; a paper exercise is equally valid and is not OBS. No purchase, reboot, driver installation, electrical testing or privileged access is required.

## 4. The USB system and its responsibilities

A host is the computer or host-side system that manages communication. A USB device (peripheral) provides a function, for example accepting storage commands or reporting input. The physical host controller is hardware that manages bus transactions according to requests from the host software. It can be integrated into a system on a chip (SoC) or chipset, or implemented as a separate controller. A root hub provides the first level of USB port connectivity controlled by the host controller. An external hub extends the topology by making multiple downstream ports available through its upstream connection. A cable provides the electrical interconnection between ports; an enclosure may contain additional controller and bridge logic. A driver is software that makes a hardware interface usable within the OS. These are different roles even when several reside inside one physical product.

```text
[Application] -> [OS USB/class driver] -> [host controller]
                                           |
                                    USB upstream link
                                           |
                                         [hub]
                                        /     \\
                               [keyboard]     [external SSD]
  Power and data capability depend on port + cable + device + policy.
```

The original teaching figure is a functional path rather than a pinout or a physical wiring diagram. Each logical edge represents the relevant information exchange. The downstream branches both lead to the host through the hub. Actual designs may incorporate a root hub, separate USB 2 and higher-speed paths, internal hubs, a USB4 router or more intermediate components. The two devices in this picture need not have the same data rate. Nor do they necessarily share every physical signal path. The shared-link calculation later explicitly assumes that both traffic flows require the same upstream directional resource.

| Component | Responsibility | What it does not establish |
|---|---|---|
| Application | Requests a file operation, receives input or uses an OS device interface. | Exact bus transaction format or negotiated link speed. |
| OS USB stack | Manages USB communication and coordinates enumeration, requests and drivers. | That every attached device is authorized or functional. |
| Class/function driver | Implements the software interface for a kind of device or its function. | The physical capabilities of the cable. |
| Host controller | Executes and schedules host-side transfers in the applicable USB model. | That CPU software is removed from the entire operation. |
| Root hub | Represents the host controller's root-level ports and port management. | That each physical external port has its own controller. |
| External hub | Extends the port tree and forwards/manages applicable traffic. | Independent full upstream bandwidth for every downstream device. |
| Cable | Carries supported signals and power within specified capabilities. | That both attached products support every cable mode. |
| Device controller | Implements the device's USB interface and coordinates its local functions. | That the device has a suitable driver, valid data or sufficient power. |

### 4.1 Read a request from application to peripheral

Suppose a file manager asks to read an existing file on an external USB SSD. This is an explanation, not an instruction to start a transfer. The application calls the OS file interface; filesystem and storage layers determine which data they need. A storage driver and USB stack construct requests appropriate for the supported storage transport. The host controller carries the USB transactions through the cable and hub if present. The enclosure's USB-facing controller receives the requests. An enclosure might bridge them to a SATA SSD or an NVMe SSD; a native USB storage implementation is also possible. The device retrieves data and the host controller receives it through the USB path. The OS eventually provides data to the application or reports a failure.

Some reads are satisfied by OS caches, so a particular application read need not cause a corresponding USB transfer. A completed read is not a guarantee that a write to an unrelated device has become persistent. These distinctions were introduced in module 06. A simplified communication path is useful for identifying boundaries, not for claiming every request takes the same route.

```text
Application file read
        |
OS filesystem / storage layer
        |
USB storage driver + USB stack
        |
Host controller / root hub
        |
USB cable -- optional external hub -- device-side USB controller
                                      |
                             bridge or storage logic
                                      |
                                  SSD media

Read data and completion information return through applicable layers.
Power distribution is separate from the above logical data path.
```

A keyboard follows a different path: a Human Interface Device (HID) driver can consume input reports rather than storage commands. A camera has another function and traffic pattern. A composite device may provide several interfaces at once, such as audio and control. It is possible for one interface to be usable while another lacks driver support. USB specifies transport mechanisms; device classes define common ways to express particular functions.

## 5. Connector, port, cable and protocol are different layers

A connector specifies physical mating and associated electrical interface requirements. A port is the actual connection point on a host, hub or device and has the implementation's supported features. A cable contains conductors and possibly electronics suited to particular data and power capabilities. A protocol is a defined communication mechanism; it specifies how compatible systems exchange information. The physical connection can be correct while the desired mode is not available.

| Connector family | Typical role or appearance (not a complete specification) | Inference boundary |
|---|---|---|
| USB Standard-A (Type-A) | Familiar rectangular connector, commonly on older and current hosts and hubs. | Shape and plastic color alone do not prove USB 3.2 or a speed. |
| USB Standard-B (Type-B) | Common on some printers and peripheral equipment; variants exist. | Does not establish the supported protocol rate. |
| Mini/Micro variants | Smaller legacy connector families used by particular peripherals. | Do not equate size with performance. |
| USB Type-C (USB-C) | Compact reversible connector system with defined data and power possibilities. | Does not promise USB4, Thunderbolt, display capability, 240 W or any particular actual speed. |

The exact pin assignments, cable electronics, electrical tolerances and connector compliance rules are beyond this lesson. Do not attempt to identify contacts or measure any pins. Type-C is a connector standard, not a synonym for USB4. USB4 uses Type-C, but the implication does not reverse: Type-C does not imply USB4. Similarly, a port supporting display output does not necessarily support every display protocol or monitor configuration.

### 5.1 A capability matrix, not a single product label

For an intended connection, ask four distinct questions. First: do the connectors mate using an appropriate documented cable or adapter? Second: which data protocols and modes do all required components actually support? Third: what mode did the connection establish, if there is trustworthy evidence? Fourth: what power capability and negotiated contract are supported for the source, sink and cable? A display mode or a particular software function introduces further checks.

| Claim | Classification | Evidence needed |
|---|---|---|
| The port is USB-C. | Physical connector | Product specification or authorized visual observation. |
| The host port supports USB 10 Gbit/s. | Rated data capability | Exact model/port specification. |
| The active connection is 5 Gbit/s. | Actual negotiated mode | Trustworthy active-state report for the correct link and context. |
| The charger is rated at up to 100 W. | Rated source power | Exact power supply specification and supported profiles. |
| A 20 V, 3 A contract is active. | Negotiated power contract | Actual contract evidence for the particular connection. |
| The device currently draws 1.5 A. | Instantaneous current | An appropriate genuine measurement or supported report; not measured in this module. |

A device may enumerate through a slower mode even if a faster one is advertised. A cable rated only for USB 2.0 may provide high charging power if appropriately rated, while limiting USB data to the USB 2.0 mode supported by the other participants. Conversely, a high data-rate cable does not automatically support the maximum USB PD power. Verify both data and power capabilities separately. The safe conclusion from insufficient evidence is UNKNOWN, not a guessed maximum or guessed failure.

## 6. USB generations and nominal data rates

USB specifications have evolved over time. A version number, a branded performance label and a connector name are not interchangeable. In particular, USB 3.2 incorporates earlier USB 3.x specifications; older product labels such as USB 3.0 or USB 3.1 may describe modes that are now covered by USB 3.2 terminology. Record the explicit supported data rate and mode instead of relying only on historical names. The examples below use common external USB data modes, not specialized embedded USB variants.

| Specification or mode | Nominal rate | Raw decimal byte-rate conversion | Important distinction |
|---|---:|---:|---|
| USB Low-Speed | 1.5 Mbit/s | 0.1875 MB/s | Useful for limited low-rate functions; not a high-speed storage mode. |
| USB Full-Speed | 12 Mbit/s | 1.5 MB/s | The historical term Full-Speed is not the maximum modern USB rate. |
| USB 2.0 High-Speed | 480 Mbit/s | 60 MB/s | Not 480 MB/s. USB 2.0 also supports slower operation. |
| USB 3.2 Gen 1 (5 Gbit/s class) | 5 Gbit/s | 625 MB/s | Rated mode, not application speed. |
| USB 3.2 Gen 2 (10 Gbit/s class) | 10 Gbit/s | 1,250 MB/s | Requires a compatible path. |
| USB 3.2 Gen 2x2 (20 Gbit/s class) | 20 Gbit/s | 2,500 MB/s | Two 10 Gbit/s lanes in the specified mode. |
| USB4 20 Gbit/s class | 20 Gbit/s | 2,500 MB/s | Different architecture from USB 3.2 Gen 2x2. |
| USB4 40 Gbit/s class | 40 Gbit/s | 5,000 MB/s | Data and display can share capacity. |
| USB4 80 Gbit/s class | 80 Gbit/s | 10,000 MB/s | USB4 Version 2.0 capability with suitable equipment. |

These are raw bit-to-byte conversions of the named rates, not payload figures or bidirectional sums. For USB4 entries, the conversion describes the nominal rate in a modeled direction, not the capacity guaranteed to an individual tunneled protocol or application. USB4 also defines asymmetric operation in applicable configurations; detailed directional allocations and its signaling model are deferred. USB 2.0 High-Speed and the higher-speed USB modes have different physical and protocol mechanisms. Do not transfer PCIe's Gen 1–5 encoding formula to USB. The common operation here is simply dividing a nominal bit rate by eight, which deliberately omits protocol and coding constraints.

### 6.1 Why higher generations do not guarantee higher performance

A USB 10 Gbit/s host and USB 10 Gbit/s device connected through a cable or hub with a lower supported data mode may communicate at a lower common mode. This depends on actual mode support, not merely numerical labels: the intersection of supported modes must be nonempty, the connection must establish successfully and the system must allow operation. Not every high number implies support for every intermediate protocol or optional feature. For a simple model where both ends and all intermediate elements support the same set of lower modes, the lowest capability bounds the negotiated nominal rate. It does not prove the exact active mode. If the report explicitly establishes the active rate, use it, not the fastest product label.

A USB-C port supporting USB4 may carry USB data, display traffic or other supported tunneled protocols under its capabilities and policy. Some products also support Thunderbolt; this is a distinct specification family with its own feature and certification requirements. USB4 compatibility with earlier USB and supported Thunderbolt modes does not make all USB-C, USB4 and Thunderbolt products interchangeable. Consult the actual port specification and cable/adapter support for the intended task. Do not infer a display refresh rate or number of monitors from connector appearance.

## 7. Host-managed transfers and enumeration (introductory)

### 7.1 Enumeration is discovery, not a guarantee of service

Enumeration is the process by which host software learns about attached USB devices, assigns bus-relative addressing and prepares the device for use. A USB bus address is not a CPU memory address, a network IP address or a permanent hardware identity. In an ordinary USB host/device path, the host and hub detect the attachment and establish the relevant signaling mode. Host software queries device metadata using standard control requests through the host controller. A simplified sequence follows; exact timing and ordering can vary by protocol, hub, controller and OS. Do not reproduce it as a live reset or device configuration experiment.

```text
Existing authorized attachment detected
        |
Establish appropriate link / initialize the port as required
        |
USB host stack communicates with default control endpoint
        |
Read descriptors and assign device address (ordering may vary)
        |
Identify supported configurations and interfaces
        |
Select configuration, associate suitable drivers and policies
        |
Function usable by OS/app only if remaining requirements pass
```

Descriptors are structured information supplied by the device. A device descriptor describes the device-level identity and capabilities; a configuration descriptor describes a possible configuration and its interfaces; interface descriptors identify functions and alternate settings; endpoint descriptors specify communication properties such as direction and type. String descriptors can contain identifying information. Never copy sensitive identifier strings into learning evidence. Control transfers provide the mechanism for standard queries and configuration operations. These are performed by the host system in ordinary operation, not by the learner for this exercise.

Enumeration and driver binding are distinct, related processes: the OS may recognize a device or function, yet not have an appropriate class or vendor driver, or policy may block usage. OS implementations can interleave configuration and binding; do not treat the conceptual stages as a universal trace of every system. A device that appears in an inventory is not proof that its application works, its speed is high, its firmware is trustworthy or its data is accessible. Later lesson 08 addresses discovery and binding in more detail.

### 7.2 Endpoints and communication direction

An endpoint is a logical source or destination of USB transfers within a device. It is not an external connector, a cable or a network socket. Endpoint direction is named relative to the host: IN moves data toward the host; OUT moves data toward the device. The default control endpoint supports control exchanges in both directions. The other endpoint types have defined directions. Software uses the OS's representation of a communication path (often called a pipe) to submit requests to the host stack.

| Transfer category | Introductory purpose | Illustrative use |
|---|---|---|
| Control | Request information or manage device configuration. | Obtain descriptors. |
| Bulk | Deliver data with integrity using available bandwidth; no fixed latency guarantee. | Storage data. |
| Interrupt | Provide scheduled opportunities to transfer small or periodic data with applicable interval constraints. | Keyboard or mouse reports. |
| Isochronous | Provide timely periodic transfer opportunities, with timing prioritized rather than retrying every lost unit. | Audio/video streaming where supported. |

The host schedules transactions according to protocol and system resources. A USB interrupt IN transfer does not mean the keyboard directly interrupts the CPU via a separate interrupt wire. It is a USB transfer category; the host controller may, separately, notify the CPU of a completed operation through the platform's interrupt mechanism. Exact scheduling and notification depend on controller and protocol. Similarly, modern host controllers may use direct memory access (DMA) to move buffers between the controller and system memory, with the CPU and driver setting up requests and processing completions. The controller does not become the application, and DMA does not eliminate CPU involvement. Lessons 06–07 expand these mechanisms; no driver code or register access is required here.

## 8. Hubs, docks and shared resources

A hub connects several downstream ports to an upstream port. The upstream link is a shared resource for flows that traverse it. Downstream ports can have separate link negotiations and traffic classes. USB 2 and SuperSpeed paths may be distinct even within a physical hub; the single-link bottleneck model applies only when the relevant flows really use the same resource. A dock can combine a hub, display interfaces, network or storage functions, power delivery and other technologies. It is not automatically a dedicated high-speed link for every downstream port.

```text
Host/controller
      |
      | upstream capacity C in one modeled direction
      |
    [hub]
     /  \
    /    \
Device A  Device B
 demand a  demand b

For traffic sharing that same upstream direction:
combined demand = a + b; combined achieved rate <= min(a + b, C).
```

A hub can make connections more convenient but can also concentrate traffic. Two external drives may share one upstream link while other peripherals use a separate path; the motherboard's host controller and system memory can impose further shared limits. The topology must be established before adding rates. Separate ports do not necessarily imply independent controllers or independent host interconnects. The shared-link ceiling does not say how bandwidth is divided; scheduling, transfer categories, errors and host policy may affect achieved rates. Power budgeting is a different problem: a bus-powered hub draws power upstream and distributes it within its allowed budget, whereas a self-powered hub has an external source. The upstream data rate alone says nothing about the available downstream power. A self-powered hub still has finite data capacity and may have finite charging allocations.

## 9. USB Power Delivery and electrical reasoning

### 9.1 Roles and a negotiated contract

Power is the rate at which energy is transferred. A USB connection may deliver power from a source to a sink. Source means the power provider; sink means the recipient. Data roles (host/device or supported dual-role operation) and power roles are separate concepts. For example, a dock may act as a data peripheral while supplying power to a laptop that is the data host. Role support and any role change depend on the products and applicable USB specifications; do not assume every port can source and sink power or switch data roles.

USB Power Delivery (USB PD) defines communication for establishing supported power arrangements. In the USB-C context, configuration-channel signaling assists connection and role detection, and PD messages can negotiate compatible power profiles. A source offers capabilities; the sink requests a supported arrangement; the source and sink establish a contract if the required conditions and policy permit. A cable's allowed current, voltage and any required electronic identification limit the available options. The exact protocol, electrical sequences and handling of exceptional conditions are deferred. This is a conceptual model, not a guide for making or changing a live electrical connection.

```text
[Source power capability] ---> [supported profile / agreement] <--- [Sink demand and capability]
                                       |
                             cable rating and policy
                                       |
                            negotiated power contract
                                       |
                        actual current varies with demand

Separately: host data stack <---- compatible data protocol ----> peripheral data function
```

Standard Power Range (SPR) and Extended Power Range (EPR) refer to USB PD power capability ranges. The USB PD 3.1 revision introduced support for up to 240 W with suitable EPR source, sink and cable; it was an expansion beyond the earlier 100 W capability at 20 V and 5 A. This historical specification milestone is not a statement that revision 3.1 is the latest revision or that every current USB product implements EPR. Examples of fixed-voltage EPR levels include 28 V, 36 V and 48 V with up to 5 A where supported, corresponding to 140 W, 180 W and 240 W respectively. The supported profile and cable rating matter; a 240 W cable is not itself a 240 W power source. No high-voltage profile is assumed to be active. Do not try to reproduce any of these values physically.

### 9.2 Power formula and units

For a constant-voltage DC model, the instantaneous power at the considered boundary is

\[
P=V I
\]

where P is power in watts (W), V is potential difference in volts (V), and I is current in amperes (A). One watt is one joule of energy transferred per second. Multiplying the stated contract voltage by the maximum allowed current gives a modeled contract power ceiling, not the instantaneous consumption. At a particular current, use that current rather than the maximum. For variable quantities, the instantaneous relation applies at each point in time; the average requires additional information. Conversion losses and cable voltage drop are not modeled here. The later power lesson addresses power, energy and PSU efficiency in more depth.

| Synthetic condition | Calculation | Interpretation |
|---|---|---|
| Contract 5 V, up to 2 A | 5 × 2 = 10 W | DC contract ceiling in the model. |
| Contract 20 V, up to 3 A | 20 × 3 = 60 W | Does not assert a 60 W draw. |
| Actual modeled draw 20 V, 1.5 A | 20 × 1.5 = 30 W | Instantaneous modeled load. |
| EPR example 28 V, 5 A | 28 × 5 = 140 W | Requires supported EPR operation. |
| EPR example 36 V, 5 A | 36 × 5 = 180 W | Requires supported EPR operation. |
| EPR example 48 V, 5 A | 48 × 5 = 240 W | Maximum example, not universal. |

A charger labeled 100 W may provide a lower supported profile to a device, share capacity among ports, or be limited by cable, device or policy. You cannot determine the actual contract or actual instantaneous power from the label alone. A 60 W contract and a 30 W draw can coexist without contradiction. Even if the port supplies 30 W, that is not necessarily 30 W into a battery; system usage and conversion losses may consume part of it. The examples are paper calculations; do not measure current, change chargers or connect cables to test them.

## 10. Mathematical foundations: data rates and transfer-time bounds

### 10.1 Units and formula

A bit (b) is a binary digit; a byte (B) contains eight bits. Gbit/s is billions of bits per second, while GB/s is billions of bytes per second. Decimal prefixes are used for the nominal USB rate calculations: 1 Gbit/s = 1,000 Mbit/s and 1 GB/s = 1,000 MB/s. Binary sizes use GiB and MiB: 1 GiB = 1,073,741,824 B; 1 MiB = 1,048,576 B. The units must be made consistent before dividing a size by a rate. Let R be the nominal line-rate number in Gbit/s. The raw decimal byte-rate bound B_raw in GB/s is

\[
B_{raw}=\frac{R}{8}
\]

For R in Mbit/s, the same numerical division gives MB/s. This conversion does not account for encoding, framing, scheduling, retries, bus management, transfer commands or device overhead. It is a deliberately optimistic ceiling for the modeled single path. At the application layer, a file copy may be constrained by the source storage, target storage, software, caching, protocol overhead, shared links or thermal conditions. If a reported logical file-data rate exceeds a physical raw bound, compare what is measured: logical uncompressed size, actual bytes sent across the link, cache behavior, units, interval and direction may differ. It is not evidence that a physical link violated its rate limit.

If S is the amount of data in decimal GB that must actually cross the modeled link in one direction, a lower time bound in seconds is

\[
t_{min}=\frac{S}{B_{raw}}
\]

Assume an uninterrupted transfer, that all specified bytes must cross the link, that rate definitions and direction match, that there is no caching/compression changing the byte count at the boundary, and that no other path imposes a tighter limit. The formula is not a prediction of file-copy time; actual elapsed time at that same boundary cannot be lower under these assumptions. Convert S to GB first if it is in GiB, or convert the bandwidth to GiB/s.

### 10.2 Roadmap worked example: the 5 Gbit/s connection

SYN: Host supports USB 10 Gbit/s, cable is rated 5 Gbit/s, device supports 10 Gbit/s. The supplied report explicitly says the actual link is operating at 5 Gbit/s. This last statement is synthetic, not an observation of your computer. The path has a separate power contract of 20 V at up to 3 A, and modeled actual draw of 1.5 A at 20 V.

| Fact | Given | Classification |
|---|---|---|
| Host data capability | 10 Gbit/s | SYN rated capability |
| Cable data capability | 5 Gbit/s | SYN rated capability |
| Device data capability | 10 Gbit/s | SYN rated capability |
| Negotiated data mode | 5 Gbit/s | SYN active-mode report |
| Bytes to traverse link | 2 GB | SYN payload size |
| Power contract | 20 V, up to 3 A | SYN contract |
| Instantaneous modeled current | 1.5 A | SYN current |

Step 1: select the negotiated 5 Gbit/s rate, not the 10 Gbit/s host maximum. Step 2: convert to bits per second: 5 × 10^9 b/s. Step 3: divide by 8: 625,000,000 B/s = 0.625 GB/s = 625 MB/s. Step 4: convert the payload to the same decimal unit, 2 GB = 2,000,000,000 B. Step 5: divide by the raw ceiling: 2/0.625 = 3.2 s. Thus the raw ceiling is 625 MB/s and the ideal lower time bound is 3.2 s under the stated assumptions. Both are CALC, not measured results.

Step 6: use the separate contract to compute DC maximum: 20 × 3 = 60 W. Step 7: actual modeled load: 20 × 1.5 = 30 W. Step 8: compare the load with the modeled contract maximum: 30/60 = 0.5 or 50%. This percentage describes the chosen power model, not data utilization. No relationship between the 625 MB/s and 60 W values is inferred. Neither measurement nor electrical experimentation is permitted.

### 10.3 Second roadmap example: USB 2.0 High-Speed peripheral

SYN: a high-rate USB-C host supports 10 Gbit/s, but an attached peripheral supports USB 2.0 High-Speed and the supplied active-state report explicitly identifies 480 Mbit/s. Under the simple modeled path, the relevant rate is 480 Mbit/s, not 10 Gbit/s. Convert 480/8 = 60 MB/s. A synthetic 120 MB payload requires at least 120/60 = 2 s. If the actual mode is not reported, the rated device capability bounds the maximum under compatible operation; the actual mode remains UNKNOWN. A Type-C port shape alone establishes neither rate.

### 10.4 Decimal and binary sizes

SYN: a 1 GiB data block must pass through the same 5 Gbit/s link. CALC: 1 GiB = 1.073741824 GB, so 1.073741824/0.625 = 1.7179869184 s. A decimal 1 GB payload has a lower bound of 1/0.625 = 1.6 s. The difference is due to the amount of data, not the physical link changing speed. The conversion of 625 MB/s to binary units is 625,000,000/1,048,576 ≈ 596.046 MiB/s. Do not call decimal MB/s and binary MiB/s equivalent.

### 10.5 Utilization and shared-link example

SYN: a comparable application throughput on the 5 Gbit/s path is supplied as 400 MB/s, with the same byte count definition, measurement boundary and direction. CALC: achieved fraction of the raw ceiling = 400/625 × 100 = 64%. This is not a universal USB efficiency. In another case, a 10 Gbit/s hub uplink serves two devices demanding 8 Gbit/s each in the same modeled direction. Combined demand = 8 + 8 = 16 Gbit/s. Excess demand = 16 − 10 = 6 Gbit/s. The combined achieved rate is at most 10 Gbit/s before overhead, which converts to 1.25 GB/s. Both devices cannot receive 8 Gbit/s simultaneously through that link; an equal split is not guaranteed. A rate of 8 Gbit/s and a rate of 2 Gbit/s satisfy the raw aggregate inequality, but no claim is made that this allocation is physically achieved. If the two devices use genuinely separate upstream paths or different noncontending resources, the particular shared-link equation must be revised.

For an additional constraint example, assume a USB storage path negotiates 10 Gbit/s (raw 1,250 MB/s), the media/controller can supply at most 850 MB/s under the same conditions, and another required same-direction shared path has 700 MB/s available. The end-to-end comparable rate is at most min(1,250, 850, 700) = 700 MB/s; a 2,100 MB transfer requires at least 3 s on that modeled path. The formula is a bound, not a guarantee, and additional overhead can reduce throughput. The actual limit may vary with workload and time.

## 11. Safe practical activities

Complete all required work on paper or in the existing learning notebook. Optional real observations never replace the reasoning, and paper-only completion is valid.

### Activity A — Reconstruct a device communication diagram

Without looking at the original diagram, draw an application, OS driver/USB stack, host controller, hub, keyboard and external SSD. Label upstream/downstream, the read-data return direction and the shared link. Mark power paths separately, with no claim about wiring or voltage. Explain two sentences on why a keyboard and a storage device can use different transfer categories. Then compare with sections 4 and 7. Correct missing or misdirected arrows without erasing the first attempt. No connection or file copy is required.

### Activity B — Complete a capability record

Use the given synthetic record first; it is sufficient for mastery. The learner may separately consult official specifications for equipment already owned and authorized, or a pre-existing permitted OS inventory view. Do not attach devices or search for utilities to install. The synthetic mode report is not a screenshot or OBS.

| Item | Connector | Rated data support | Negotiated data mode | Power capability / contract | Evidence |
|---|---|---|---|---|---|
| Host port H | Type-C | 10 Gbit/s | path report: 5 Gbit/s | source supports stated contract | SYN |
| Cable K | Type-C to Type-C | 5 Gbit/s | not independently reported | compatible with 20 V, 3 A in fixture | SYN |
| Device D | Type-C | 10 Gbit/s | path report: 5 Gbit/s | sink accepts stated contract | SYN |
| Path H–K–D | Type-C | upper bound 5 Gbit/s | explicitly 5 Gbit/s | 20 V, up to 3 A | SYN |
| Another Type-C port U | Type-C | UNKNOWN | UNKNOWN | UNKNOWN | SYN / UNKNOWN |

Calculate the raw byte rate, ideal lower time for 2 GB and contract maximum. Distinguish facts from deductions. For port U, explicitly state the missing data. If asked to select a mode for port U, do not assume one. For an optional observation, record only non-sensitive generic device type, reported port capabilities if genuinely shown, date and environment; label unsupported negotiated values UNKNOWN. On Windows, ordinary Device Manager can show USB controllers and device categories when exposed, but those entries alone do not prove negotiation or power. On macOS, already available System Information may provide USB-related fields depending on the machine; do not export reports. On Linux, use only the approved existing nonprivileged inventory route in the module's safe tool matrix, or choose paper. Do not attempt to obtain more data via debug, administrative, raw device or register interfaces. Stop if any field cannot be read safely.

### Activity C — Rate and power worksheet

Work through these synthetic cases with the key closed. For each, record the given value, conversion, arithmetic, result, units, assumptions and evidence type.

| Case | Supplied facts | Task |
|---|---|---|
| C1 | Active 480 Mbit/s, payload 300 MB | Raw rate and time lower bound. |
| C2 | Active 20 Gbit/s, payload 5 GB | Raw rate and time lower bound. |
| C3 | Host supports 20 Gbit/s; device supports 10 Gbit/s; cable supports 10 Gbit/s; active report absent | Identify rated upper bound and actual unknown. |
| C4 | Fictional 15 V contract up to 3 A; modeled actual draw 2 A | Contract ceiling and current load. |
| C5 | Shared 10 Gbit/s upstream; requests 8 and 8 Gbit/s in same direction | Demand, excess and combined ceiling. |

Check: C1 = 60 MB/s and 5 s; C2 = 2.5 GB/s and 2 s; C3 at most 10 Gbit/s in the modeled compatible path, actual UNKNOWN; C4 = 45 W and 30 W; C5 = 16 Gbit/s demand, 6 Gbit/s excess, combined ceiling 10 Gbit/s or 1.25 GB/s. Rate and time answers exclude protocol/device overhead. Neither C4 nor any other question is a live electrical procedure.

### Activity D — Explain discovery and binding with a fresh scenario

A synthetic external device is present in an OS inventory, and its standard descriptors were read successfully. Its intended application cannot use one of its functions. Explain what the successful evidence establishes and what it does not establish. Draw a path through host controller, USB stack, device/function discovery, suitable driver and application. Identify at least two plausible missing prerequisites (for instance compatible function driver or permission/policy). Do not diagnose a real device from the synthetic case. Do not reinstall a driver, remove/reconnect a device or alter permissions. Correct response: enumeration evidence alone establishes only the reported discovery/descriptor steps; function-level driver support, configuration, authorization and service health remain separate. You may need additional evidence to identify the cause; do not assume the cable is faulty merely because the application fails.

## 12. Engineering trade-offs and downstream relevance

USB is valuable for developer workstations because it enables detachable, standardized external interfaces for storage, input, displays, network adapters and docks. The benefits depend on compatible hardware/software. A USB-connected storage device may contain a fast NVMe drive, yet be limited by the USB interface, enclosure bridge, controller, shared uplink, thermal behavior or storage itself. A directly attached NVMe SSD may avoid the USB bridge and use a different path. That is a topological and protocol difference, not proof of a universal performance ratio. To compare two actual products later, specify the workload, direction, units, measured boundary, link configuration, device limits and environment.

| Engineering choice | Potential benefit | Constraint or trade-off |
|---|---|---|
| Direct host port | Fewer intermediate elements in some paths. | May still share a controller or upstream interconnect. |
| Hub or dock | More ports and possible consolidated charging/display. | Shared data and power capacity, additional compatibility requirements. |
| Higher supported data mode | Higher nominal transfer-rate ceiling. | Needs compatible hardware and cable; no guaranteed application speed. |
| External storage | Convenient access and portability. | Bridge/USB/thermal limitations and availability of the connection. |
| Separate supported power source | Can reduce dependence on one upstream power budget. | Policy, profile compatibility, finite source capacity; not a data-rate upgrade. |
| Integration into chipset/SoC | Compact design and coordinated system interfaces. | Platform-specific internal resource sharing and limited replaceability. |

For Software Engineering and Backend Engineering, distinguish a file API request from transport and controller activity. For Data Engineering and ML Engineering, reason about dataset ingress from an external drive or camera: the raw link is one constraint, and decoding, preprocessing and the destination storage may be others. For AI infrastructure, know where data enters system memory before reaching a GPU; do not confuse USB link speed with GPU memory bandwidth or CPU-to-GPU PCIe speed. For DevOps, SRE and Platform Engineering, hardware inventory and capability provenance help troubleshoot workstation and device connectivity without equating detection with readiness. For MLOps and production ML, explicit evidence and comparable measurement boundaries prevent incorrect performance diagnoses. Later modules cover device drivers, OS memory, GPU architecture and performance measurement; no benchmark or code implementation is required in this foundational lesson.

## 13. Common mistakes and correction rules

| Mistake | Correct reasoning |
|---|---|
| USB-C means USB4. | Type-C is a connector system; check actual protocol support. |
| USB 2.0 always runs at 480 Mbit/s. | High-Speed is one supported mode; slower modes may operate. |
| 480 Mbit/s means 480 MB/s. | Divide bits per second by eight to obtain raw bytes per second. |
| 10 Gbit/s host plus 10 Gbit/s device gives 20 Gbit/s. | The path is constrained by common modes, not a sum of labels. |
| Cable maximum proves actual rate. | A rated capability is a bound, not a negotiated-state report. |
| Raw line conversion equals file-copy speed. | Additional coding, protocol, scheduling, storage and software constraints apply. |
| USB 3.2 Gen 2x2 and USB4 20 are identical. | Same nominal rate does not establish identical protocol/feature support. |
| Every downstream port has its full rate through a hub simultaneously. | Shared upstream direction constrains concurrent comparable flows. |
| USB interrupt transfer directly asserts a CPU interrupt wire. | Scheduled USB transfers and host-controller CPU notification are distinct. |
| Device appears in inventory, so application must work. | Enumeration, driver binding, authorization and function health differ. |
| A 100 W charger always supplies 100 W. | Offered profile and contract differ from actual current draw. |
| 240 W cable guarantees 240 W charging. | Compatible source, sink, EPR cable, contract and policy are required. |
| High data rate guarantees high power. | Data and power capabilities must be checked separately. |
| Test a port by plugging in unknown equipment. | Use synthetic cases or authorized existing read-only evidence only. |

## 14. Independent assessment — attempt before opening the key

Record your answers in the notebook. Use diagrams and steps rather than a memorized conclusion. Q1–Q12 are local lesson practice and do not replace the module's original formative or summative question bank. Answers follow in section 15.

1. Draw the USB host-to-keyboard and host-to-external-SSD path through a hub. Label application, OS stack, host controller, hub, cable and device controller. Indicate which link is shared and separate data from power.
2. Classify these four statements: (a) connector is Type-C, (b) port rated 10 Gbit/s, (c) supplied report shows active 5 Gbit/s, (d) supplied report shows 20 V, up to 3 A. State which establish actual data mode and which establish a power contract.
3. Explain why a 240 W-rated Type-C cable does not guarantee USB4 or 240 W delivered to the device. State three additional conditions for a high-power contract.
4. A USB High-Speed peripheral explicitly operates at 480 Mbit/s. Calculate raw MB/s and lower time bound for 180 MB crossing the link.
5. A host and peripheral both support 10 Gbit/s; cable supports 5 Gbit/s and the active-state fixture says 5 Gbit/s. Calculate raw GB/s, MB/s and lower time bound for 2 GB.
6. A compatible path explicitly operates at 10 Gbit/s. Find the raw rate and lower bound for a 1 GiB payload. Explain why this is not a file-copy measurement.
7. A 10 Gbit/s hub uplink serves simultaneous same-direction demands of 8 and 8 Gbit/s. Compute the sum, excess and combined upper bound. Can you infer the individual achieved rates?
8. A synthetic USB PD contract is 20 V at up to 3 A, while the modeled current is 1.5 A. Find maximum contract power and modeled actual power. Does it imply a data rate?
9. Explain what enumeration obtains and how it differs from driver binding. Give a reason why an enumerated device might not be usable by an application.
10. Explain why a USB interrupt transfer is not identical to the CPU's interrupt mechanism. State a host controller responsibility and a CPU/driver responsibility even when DMA is used.
11. An external SSD enclosure supports USB 20 Gbit/s, host supports a compatible 20 Gbit/s mode and the active mode is UNKNOWN. The SSD itself is capable of 1,000 MB/s under a hypothetical workload. Is 2,500 MB/s guaranteed? State a raw upper bound and a comparable end-to-end upper bound under these assumptions, and what additional information is needed.
12. Given only two Type-C port descriptions and no detailed documentation, one claims video and the other charging. Can you infer supported USB4 rate, alternate mode, charging direction or power contract? Describe a safe way to record the unknowns without performing a hardware test.

## 15. Answer key and reasoning

1. Application → OS USB/class driver → host controller/root hub → USB cable and shared upstream connection → hub → appropriate downstream cable/device controller. The keyboard reports input; the SSD returns storage data through the relevant stack. The common upstream link is shared for flows that traverse it. Power paths are separate functional arrows; do not invent port power wiring.
2. (a) connector shape; (b) rated capability; (c) reported negotiated data mode in this supplied fixture; (d) reported power contract. Only (c) states the active data mode; only (d) states the contract. All are SYN in this question, not actual observations.
3. Data and power ratings are separate. For high-power PD operation, the source must offer the required profile, the sink must support and request an appropriate profile, the cable must have the necessary voltage/current capability and identification where required, and system policy must permit the agreement. Cable wattage alone proves neither active power nor high-speed data support.
4. 480/8 = 60 MB/s. Time = 180/60 = 3 s. Both are ideal bounds at the stated physical boundary, not measurements.
5. 5/8 = 0.625 GB/s = 625 MB/s; 2/0.625 = 3.2 s. Use the active 5 Gbit/s value, not the 10 Gbit/s product maximum. Encoding and other overhead remain excluded.
6. 10/8 = 1.25 GB/s. 1 GiB = 1.073741824 GB. Time = 1.073741824/1.25 = 0.8589934592 s (approximately 0.859 s). Same direction and physical byte definition assumed; software, protocol and device constraints can increase elapsed time.
7. 8+8 = 16 Gbit/s, excess 16−10 = 6 Gbit/s, combined ceiling min(16,10) = 10 Gbit/s (1.25 GB/s raw). Individual achieved rates are UNKNOWN; equal sharing is not implied. Same shared direction and comparable rate definitions are essential assumptions.
8. P_max = 20×3 = 60 W. P_actual = 20×1.5 = 30 W in the DC model. It does not imply a data rate. Contract capability does not require maximum draw.
9. Enumeration discovers and identifies devices, obtains descriptors and establishes bus-relative addressing and configuration as applicable. Binding associates suitable software drivers with a device or function; details and ordering vary. Missing class/vendor driver, security policy, configuration or application support can prevent use even when a device is detected.
10. USB interrupt transfers are scheduled USB transactions; the controller may independently signal the CPU when work completes. The controller manages bus transfers; the CPU/driver still prepares requests/buffers and handles completions, error paths and synchronization. DMA offload does not remove all CPU participation.
11. 20/8 = 2.5 GB/s = 2,500 MB/s is only a rated raw upper bound; the comparable rate cannot exceed min(2,500,1,000) = 1,000 MB/s if the supplied media limit applies at that boundary. Negotiated mode, cable/bridge, protocol overhead, shared paths and workload must be verified. Neither upper bound is a promised throughput.
12. No: shape and vague feature claims do not establish exact protocol, display mode, power role or contract. Use the exact model and port's official documentation for supported modes if available, classify absent active evidence as UNKNOWN, and use a paper fixture for calculations. Do not attach or manipulate devices to force a result.

## 16. Mastery gate and remediation

Score 0 = unable/incorrect, 1 = guided or incomplete, 2 = independent and correct with explanation. Pending means no assessment has been performed. Safety and evidence integrity are separate vetoes: both must pass, and no average score compensates for an unresolved competency. The following table is a blank learner record. All rate calculations must show units, direction and the raw nature of the bound. Exact fractions or appropriately rounded values with the stated assumptions are acceptable; retain unrounded values for intermediate calculations.

| Core competency | Required demonstration | Score / evidence reference |
|---|---|---|
| M1 — Roles and topology | Independently draw and explain host, device, controller, hub and cable; mark data versus power paths. | Pending / ___ |
| M2 — Capability distinctions | Correctly classify connector shape, rated data, negotiated mode and contract; state missing facts as UNKNOWN. | Pending / ___ |
| M3 — Raw data mathematics | Solve two fresh rate/time cases with correct units and bound interpretation. | Pending / ___ |
| M4 — Power mathematics | Solve one fresh contract/instantaneous DC power case; distinguish power rating from draw. | Pending / ___ |
| M5 — Shared paths and interpretation | Explain hub bottleneck, no guaranteed allocation, enumeration vs binding and safe evidence limits. | Pending / ___ |

Fresh case (use after completing the lesson and hide the key while attempting): host H is a Type-C port rated 10 Gbit/s; cable supports 5 Gbit/s; external device supports 10 Gbit/s; active mode is not available. A separate provided case explicitly negotiates 10 Gbit/s with a compatible path and 750 MB must pass through it. A third case explicitly negotiates 480 Mbit/s and sends 240 MB. A fictional 9 V contract allows up to 2 A while modeled draw is 1 A. Two devices request 6 and 7 Gbit/s through a shared 10 Gbit/s uplink in the same direction. Explain why a USB function can be detected yet not usable. Reconstruct the diagram and classify all facts.

Fresh-case key: H path has a 5 Gbit/s rated ceiling under the simple compatible model and actual mode UNKNOWN. The 10 Gbit/s case has a raw 1,250 MB/s ceiling and time lower bound 750/1,250 = 0.6 s; the 480 Mbit/s case has a raw 60 MB/s ceiling and time lower bound 240/60 = 4 s. The contract ceiling is 9×2 = 18 W and modeled load 9×1 = 9 W. Demand 6+7 = 13 Gbit/s exceeds the 10 Gbit/s ceiling by 3 Gbit/s; individual achieved rates are not inferred. Enumeration does not guarantee binding, policy or function readiness. All supplied facts are SYN; derived values are CALC.

If a score is 0 or 1, retain the original attempt, identify whether the problem is direction, units, connector/protocol distinction, actual versus rated state, shared resource, power, enumeration or evidence, revisit the relevant section, then solve a different equivalent case independently. If you read the fresh key before answering, select another unseen variation with the same reasoning requirements; do not record independent score 2 merely for repeating the revealed answer. No device manipulation is needed for remediation. Paper work suffices; optional live observation does not increase a score by itself.

Notebook completion: record your own explanation, original diagram, calculation steps and assumptions, date, source/version/section in your notebook's established source register, evidence labels, unknowns, misconception correction, self-score and revisit date. Revisit after 1–3 days and before module 19. Never record learner completion until the evidence exists.

## 17. Lesson summary and handoff

USB combines a defined data communication architecture with compatible physical connections and, where supported, electrical power. The connector, data protocol, rated capability, negotiated mode, power contract and actual draw describe different facts. A host controller coordinates USB transfers; hubs extend the topology but can share a finite upstream resource; enumeration is not the same as driver binding. Raw bit-to-byte conversion provides an optimistic bound rather than a measured application rate. DC power arithmetic describes a stated power model, not an invitation to test equipment.

The next lesson, [05-device-controllers-and-memory-mapped-io.md](05-device-controllers-and-memory-mapped-io.md), moves from the external interface to the controller abstraction and how processors access documented device resources. Recall the roles of host controller and device controller, the difference between logical USB addresses and CPU addresses, and the distinction between a protocol operation and an OS request. All upcoming MMIO examples are paper-only. Proceed only after demonstrating the mastery gate, following the root README and receiving the next instructional file.
