# 07 — Peripherals, Ports, Connectors and Device Types

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C01-Computing and Digital Foundations/`  
**Module:** `01-Computer-Systems-and-Digital-Literacy/`  
**Version:** 1.0 | Beginner | Local-first | Functional depth

## 1. Introduction, prerequisites and learning objectives

Imagine that you connect a keyboard to a computer, view a photograph on an external monitor or read a saved document from an external drive. The computer needs more than a processor and memory to support these tasks: it needs ways to receive information, send information and communicate with additional devices. These ways include physical connections and wireless communication.

Now imagine two laptops with visually identical USB-C sockets. A monitor might work with one laptop but not the other. That does not necessarily mean that either laptop is defective. The socket shape tells you something about the physical connection; it does not tell you every function that the laptop, cable and monitor support. This difference is the central engineering idea of the lesson.

You will learn to recognize devices by their functions, describe their connections accurately, and investigate compatibility without modifying your system. The goal is functional computer literacy and evidence-based reasoning, not electrical engineering, hardware repair, a hardware purchasing guide or professional interface testing.

### 1.1 Prerequisite check

The principal prerequisites are lesson 02 (input, processing, output and storage), lesson 05 (motherboard, chipset and system-on-chip) and lesson 06 (core computing resources). Recall lesson 03's distinction between physical hardware, device-control firmware, device drivers and data. The overview's safe workspace and evidence rules remain in effect.

Before starting, answer these questions without notes:

1. Can a single device receive information and provide information? Give an example.
2. Why does a motherboard provide interconnections among resources rather than replace the processor?
3. What is a network adapter's primary role?
4. Why is a device driver software rather than a physical connector?
5. Why does a documented capability differ from an observed result?

Answer guidance: a touchscreen can display and receive touch; a board supports and interconnects components while a processor executes instructions; a network adapter exchanges information with a network; a driver provides software support for hardware interaction; documentation states what a product is designed or specified to do, whereas observation records what actually happened in a particular environment. Revisit the relevant earlier lesson for any gap.

### 1.2 Observable learning objectives

After completing this lesson, independently:

- Define peripheral, physical port, connector, interface and protocol and explain their relationships.
- Classify six peripherals using their input, output, storage or bidirectional roles and distinguish device function from connection type.
- Recognize common connection families, including USB-A, USB-C, HDMI, DisplayPort, wired Ethernet, Bluetooth and Wi-Fi, at functional depth.
- Explain why physical fit alone cannot establish data, video, power or software compatibility; give at least two concrete failure reasons.
- Explain the difference between a physical port and a numbered transport-layer network port.
- Produce a sanitized inventory of accessible external ports, verify at least one port's intended function from an exact-device manual and draw a three-peripheral connection map.
- Use evidence and uncertainty labels, explain trade-offs and identify a safe next step when a connection's capability is unknown.

**Learning route:** Understand roles and connections → compare familiar interfaces → trace a supported interaction → reason about compatibility → observe and document safely → complete independent classification and assessment. You do not need to acquire any device, install drivers or test a new physical connection.

## 2. Fundamental vocabulary: what connects to what?

### 2.1 Peripheral and host

A **peripheral** is a device that extends or supports the operation of a computing system. A keyboard supplies input, a monitor presents output, and an external drive stores and retrieves information. A host is the computing system in the context of the interaction. For example, a laptop is the host when you consider its connected mouse.

The term peripheral is context-dependent. Many textbooks use it mainly for external devices; similar functions may also be integrated into a system, such as a laptop's built-in camera. In this module, classify the function and explicitly record whether the device is built-in, external or virtual when relevant. Do not assume that a built-in camera must have a user-accessible external socket. A network adapter may be integrated, attached as a card, external or virtual; lesson 06 introduced its role.

A peripheral may itself contain processing hardware, memory or firmware. A printer, for instance, may interpret print jobs and control its own mechanisms. That does not stop it from being an output peripheral from the host's point of view.

### 2.2 Physical port, connector, cable, interface and protocol

| Term | Beginner-friendly meaning | Concrete example | Not the same as |
|---|---|---|---|
| Physical port | A physical connection point exposed by a device | A laptop's USB-C receptacle | A transport-layer port number |
| Connector | A physical mating component or connector design; includes plugs and receptacles | USB-C plug and matching receptacle | A guaranteed set of features |
| Cable | An assembly carrying signals and sometimes power between endpoints | A USB cable or HDMI cable | A guarantee of compatibility |
| Interface | The defined means or boundary through which components interact | USB data interface, display interface | Merely the shape of a plug |
| Protocol | Rules for exchanging and interpreting information | USB data communication rules | A physical opening |
| Adapter | A device or assembly enabling a specified connection or conversion | A supported USB-C-to-HDMI adapter | A universal capability upgrade |
| Driver | Software enabling or supporting device interaction | OS-provided keyboard support | A cable, socket or firmware chip |

In everyday speech, people often call a receptacle a connector or a port, and use interface for a complete connection technology. Those uses can be reasonable. For engineering documentation, identify whether you mean the physical part, the supported communication function or the communication rules. You do not need to memorize standards terminology beyond this distinction.

```text
                PHYSICAL CONNECTION
 Host receptacle       Cable / plugs      Device receptacle
       [Port] <====== compatible ======> [Peripheral]

                FUNCTIONAL INTERACTION
 Host software <---- supported communication ----> Device logic
                         rules / protocol

 Power may also flow if that particular connection supports it.
```

A plug fitting into a socket is a mechanical fact. Successful operation is a system-level result that also depends on the interface implementation, cable, power, device function and software. A wireless device has no cable between its communicating endpoints, but both endpoints still need appropriate hardware and shared communication rules.

### 2.3 Why engineers care about the terminology

Suppose someone reports, "The USB is broken." This statement is incomplete. Do they mean a damaged connector, a nonworking cable, a device that is not detected, an application that lacks access, or a missing display feature? The correct next step differs in each case. A useful engineering report describes the exact endpoint and expected function first, then the observation and the evidence needed to investigate. It does not name a root cause prematurely.

For example, "The monitor has not displayed the expected image; the host's USB-C video capability has not been verified" is more useful than "The USB-C port is defective." The second statement would require evidence not provided by the symptom alone.

## 3. Peripheral device types and functional roles

### 3.1 Classify from the task boundary

Input brings information into the system or task. Output presents or transmits a result. Read/write storage retains information and can supply it again. Bidirectional communication involves sending and receiving. As lesson 02 explained, these categories describe roles rather than mutually exclusive device families.

When deciding whether a device is input or output, state the viewpoint. For a host, a keyboard's key events are input. The host might also send status information to keyboard indicators, but the keyboard's primary user-facing function is input. In a network conversation, the same adapter exchanges information in both directions. In an external drive, reading is input to the host while writing is output from the host; storage is the device's principal purpose.

### 3.2 Core device comparison table

| Device | Role | Typical interface examples |
|---|---|---|
| Keyboard/mouse | Input | USB, Bluetooth |
| Display | Output; touchscreen also input | HDMI, DisplayPort, compatible USB-C |
| External drive | Read/write storage | USB, other supported storage interfaces |
| Webcam/microphone | Input | USB, built-in connection, audio interface |
| Network adapter | Bidirectional communication | Wired Ethernet, Wi-Fi |
| Printer | Output; multifunction scanner adds input | USB or network |

The table gives typical interface examples, not guarantees that any particular device supports all listed methods. Some rows name the host connection (USB), while others name a network-facing technology (Ethernet or Wi-Fi). For example, an external Wi-Fi adapter may connect to the host using USB while communicating wirelessly with an access point. Record both sides when they matter.

### 3.3 Input peripherals

A keyboard represents a user's key actions as information that software can interpret. A mouse supplies movement and button information. A camera converts light into image data using a sensor and processing electronics; a microphone turns sound into a signal that can be represented and processed digitally. These mechanisms are introduced only at functional depth.

Consider a user entering the letters `AI` into a text editor:

```text
User's key actions -> keyboard -> supported interface
                                   |
                                   v
                          host input facilities
                                   |
                                   v
                          editor interprets input
                                   |
                                   v
                           visible text on screen
```

The observed characters do not prove which internal event format or physical signal was used. Keyboard layout, application behavior and accessibility settings can affect the result. Do not alter them to demonstrate this lesson.

### 3.4 Output peripherals

A monitor receives display information and presents a visual result. Speakers present audio, and a printer produces a physical copy. A display may be integrated or external; a printer may receive a job directly through USB or through a network. The application does not need to control each individual pixel or printing mechanism directly: the OS, graphics subsystem, driver and device cooperate.

Do not assume that a conventional video cable also supplies touchscreen input. A touchscreen display may require a separate or combined supported data connection for touch events, depending on its design. A displayed image and touch interaction are two different functions to verify.

### 3.5 Storage and bidirectional communication

An external drive provides persistent storage. Its host interface carries commands and data; the drive's storage technology is a separate property. For example, a USB external enclosure may contain a storage device using a different internal interface. The outer connector alone does not establish whether the drive contains an HDD or SSD.

A network adapter sends and receives information over a compatible network. A wired adapter may connect through Ethernet cabling; a wireless adapter uses radio communication. Neither the presence of a physical network connector nor a wireless association proves that a particular website is accessible. The remaining network path and remote service also matter.

```text
Host application <-> OS/device support <-> external storage
                      reads and writes          saved files

Host application <-> OS/network support <-> network adapter <-> network
                                            send/receive
```

These are functional paths, not actual physical wiring. Detailed filesystems, storage controllers and network protocols have dedicated later modules.

### 3.6 Multiple-role devices and built-in functions

| Device or function | Primary role | Additional role or boundary |
|---|---|---|
| Touchscreen | Display output | Touch input |
| Multifunction printer | Print output | Scan input if supported |
| Headset with microphone | Audio output | Audio input |
| External drive | Persistent storage | Bidirectional host data exchange |
| Network adapter | Communication | Sending and receiving |
| Camera integrated in laptop | Image input | No externally accessible camera port necessarily exists |

The right way to classify these is to describe the selected function, not force the entire object into one label. For a scanner function, information comes into the host. For a print function, information leaves the host. These roles may coexist in the same enclosure.

## 4. Common physical interfaces and connection families

### 4.1 Visual recognition is a starting point, not verification

The following silhouettes and descriptions are conceptual memory aids, not engineering dimensions, identification templates or instructions for connecting cables. Small connectors can look similar, and manufacturers may use different labels or proprietary designs. If unsure, keep the identification unknown until you consult the exact-device manual. Do not probe a socket, insert a cable to test a guess, or move an attached machine to access hidden ports.

| Family | Typical visible clue | Common purpose | Important limitation |
|---|---|---|---|
| USB Type-A (USB-A) | Broad rectangular opening | Connecting compatible USB peripherals | Shape and color do not establish speed |
| USB Type-C (USB-C) | Small, rounded, symmetric opening | Supported data, display and/or power functions | Each function must be checked |
| HDMI | Typical full-size connector has a wide tapered outline | Audio/video connection to display equipment | Smaller variants and different supported modes exist |
| DisplayPort | Typical full-size outline has one angled corner | Display audio/video | Other connector forms and USB-C modes exist |
| Wired Ethernet on many PCs | Modular socket with latch opening | Wired network connection | Connector does not prove link rate or internet access |
| Analog audio | Small round socket on many devices | Headphones, microphones or combined headset | Supported input/output and wiring differ |

These are common forms, not an exhaustive catalog. For analog audio, even similar-looking plugs may serve different roles. HDMI and DisplayPort can carry digital audio as well as video in supported configurations. No pinout, electrical measurement or version-specific performance claim is required.

### 4.2 USB: Universal Serial Bus

USB is a family of specifications for connecting and communicating with supported devices. At beginner depth, you can think of the host using a USB connection to exchange information with a peripheral, with power supplied in supported situations. A USB keyboard and an external USB drive use the same broad connection technology for different purposes. The applicable device functions and software support still differ.

USB-A and USB-C are connector families, not data-rate names. An older USB data implementation and a newer USB data implementation may use similar connector shapes. USB-C is designed with reversible plug orientation, but that convenience does not imply a fixed data rate or universal charging and display capability.

A USB-C cable assembly also has its own supported features. The same-looking cable may be adequate for one use but not another. A product label or specification may state power and data capabilities separately. Treat a marking as supporting evidence, not proof of what the connected endpoints can do. A capable cable cannot add unsupported functionality to the host.

### 4.3 USB-C: three capability questions

Separate the desired functions into three questions:

| Function | What you want | Evidence to seek |
|---|---|---|
| Data | Transfer information to/from a peripheral | Host data support, device support, cable data rating and OS support |
| Video | Display an image on an external monitor | Host video output support, compatible display input and cable/adapter path |
| Power | Supply or receive charging power | Supported power role, compatible charger/device and cable capability |

```text
Same connector family: USB-C
              |
              +-- Data?  Verify the supported implementation.
              +-- Video? Verify the supported display path.
              +-- Power? Verify source/sink roles and compatible equipment.

A "yes" to one function does not establish a "yes" to the others.
```

In a supported configuration, a USB-C connection can carry DisplayPort signals using DisplayPort Alternate Mode. An Alternate Mode is a defined use of a compatible USB-C connection for an additional function. Some systems provide display output by other supported paths, for example through compatible Thunderbolt or USB4 implementations; do not treat Alternate Mode as the only possible mechanism. You only need to understand that the host, device and cable/adapter path must support the same intended function.

USB Power Delivery is a specification enabling supported power-source and power-receiving devices to agree on power arrangements. It is not another name for the USB-C connector. Not every USB-C socket accepts charging power, supplies the same amount of power, or supports the same Power Delivery features. The manufacturer may designate a particular port for charging. Read the applicable manual before any use; this lesson requires no charging experiment.

**Worked example:** A laptop's manual describes its USB-C port as supporting USB data but does not establish external display support. The monitor accepts video over a compatible USB-C connection. A cable is advertised as suitable for data and display use. Can you establish that the monitor will work? No. The host video capability remains unknown. If the exact manual explicitly excludes video on that socket, the specified direct video path does not meet the requirement. Buying or inserting a different cable does not create a missing host capability.

### 4.4 HDMI and DisplayPort

HDMI (High-Definition Multimedia Interface) and DisplayPort are common digital display interface technologies. A compatible source provides information to a display. Depending on the equipment and supported features, the connection can carry both image and sound.

The physical connector family, source capability, display capability and cable/adapter support are separate checks. A display may accept several input types, but a source need not provide every type. A display may also require the appropriate input selection. For this lesson, record its documented input options or observe its existing authorized setup; do not change settings to provoke a failure.

An adapter may change the connector form, route a supported signal or actively convert a signal between different interface technologies. Some adapters are direction-specific. A cable intended to carry a signal from a particular source to a display is not necessarily usable in reverse. Confirm the documented source and destination before considering a connection. Do not assume every USB-C-to-HDMI adapter supports every USB-C host.

### 4.5 Wired Ethernet and audio interfaces

Ethernet is a family of networking technologies; it is not the name of one universal physical connector. Many desktop and laptop wired Ethernet connections use the modular connector commonly called RJ45 (an 8-position modular connector in typical PC networking). Other Ethernet media and interfaces also exist. Here, recognize a common PC wired connection and record its intended purpose, without learning pin assignments, cable categories or link negotiation details.

The local physical connection, its negotiated link rate if available, network reachability and actual end-to-end throughput are distinct facts. A locally connected adapter may not have internet access; a working network printer may not be directly attached to the computer. Lesson 06 established the resource role, and Module 13 will teach the network mechanisms.

Analog audio sockets are another example of why appearance is insufficient. A headset with a microphone may need a compatible combined input/output socket or a supported adapter, while a headphone-only connection may provide output alone. USB audio devices and wireless headsets use other connection mechanisms. Check the device documentation; do not experiment with unfamiliar plugs or power connectors.

### 4.6 Hubs, docks and adapters

A hub can extend the number of supported downstream connections within a particular interface family. A dock can provide multiple types of connections, for example supported display, USB data and networking functions. Its upstream connection to the host still constrains which features are available and may constrain the aggregate resources shared among connected devices.

```text
                         +-- keyboard
 Host <-> supported dock +-- display (if supported)
                         +-- storage device
                         +-- network connection (if supported)
```

The map is conceptual. It does not promise every dock supports these four functions, that every function is available simultaneously, or that any host USB-C socket is sufficient. A dock's power source, firmware, supported host interface and software can also matter. Docks are not required for this lesson; use a drawing or a supplied example if you do not own one.

## 5. Wireless device interfaces

### 5.1 Bluetooth

Bluetooth is a family of short-range wireless communication technologies used for many peripheral and data exchange tasks. A supported wireless keyboard can send key events without a physical cable to the computer; a headset can exchange supported audio information. The host and peripheral require compatible hardware and software features. Some devices require pairing, which establishes an association between devices; certain features may additionally require authorization or configuration.

```text
Keyboard's device logic <~~~ radio communication ~~~> Host radio/interface
                                                           |
                                                           v
                                                   host input support
```

Mobility is a useful advantage. Depending on the device, battery availability, range, interference, supported profiles and connection state can affect operation. A generic label saying Bluetooth is not proof of support for every possible function. Some wireless peripherals use a proprietary USB receiver rather than Bluetooth. Record the interface as unknown if the device label and documentation do not establish it. No pairing, unpairing, scanning for unfamiliar devices or settings changes are required.

### 5.2 Wi-Fi

Wi-Fi provides wireless networking for compatible systems. A host and a network printer, for example, may communicate through a local network without a cable directly joining the host and printer. The computer still needs a suitable network adapter, access to the relevant network and an authorized communication path. Wi-Fi does not mean internet access, nor does it mean that all nearby devices can or should communicate.

```text
Host -> wireless network interface ~~~> access point / network
                                                |
                                                v
                                     authorized network printer
```

This is one possible topology. Other modes exist, and the actual network layout may be unknown. Do not inspect or attempt to connect to networks you are not authorized to use. Do not record or share network names, addresses, credentials or nearby device identifiers.

### 5.3 Choosing a connection method conceptually

| Consideration | Wired example | Wireless example |
|---|---|---|
| Mobility | Cable may restrict placement | No connecting data cable between endpoints |
| Energy | Some connections supply power | Peripheral may need charging or batteries |
| Physical setup | Needs compatible ports and cable path | Needs compatible radios and authorized connection |
| Reliability | Cable and connector condition matter | Range, environment and interference can matter |
| Security | Physical access and connected media matter | Pairing, authorized network and access policy matter |
| Performance | Depends on supported interface and workload | Depends on supported interface and environment |

There is no universal winner. Do not equate wired with secure or wireless with insecure, and do not claim numerical speed or latency without evidence. The appropriate choice depends on the workload, environment and constraints. You are not being asked to select or purchase equipment.

## 6. How a peripheral works with the computer

### 6.1 Conceptual mechanism: from connection to application function

From lessons 03, 05 and 06, recall that a peripheral contains or uses physical components, and an application executes with support from the operating system and hardware resources. Consider an existing, supported USB mouse. For a normal connection, the host can recognize the device, appropriate device support can make its functions available to the OS, and an application can receive input through OS facilities. A user action may lead to a visible response. Some devices are recognized automatically using system-provided drivers; other devices require different support or access permissions.

```text
   Peripheral hardware / optional device firmware
                  ^          |
                  |          v
        supported physical or wireless link
                  ^          |
                  |          v
          host controller / adapter functions
                  ^          |
                  |          v
        OS and device-support software (drivers)
                  ^          |
                  |          v
              application / task
```

The arrows denote conceptual requests and information exchanges, not a mandatory physical path or implementation sequence. Host hardware may integrate controllers into a processor or SoC or use other controller arrangements. The operating system may offer input, display, storage or networking abstractions that hide hardware-specific details. Lesson 08 studies OS roles; lesson 09 studies abstraction.

**Awareness:** Device enumeration is the process by which a system discovers and identifies devices on a supported interface; it may involve determining device properties and making functions available. The exact steps vary by technology and operating system. You are not expected to inspect device descriptors, write drivers, read bus registers, troubleshoot enumeration or configure access. Those details belong to the dedicated Stage 0 Module 07, not this lesson 07.

### 6.2 Device availability versus task success

A device being listed by the OS does not mean every application can use every function. For example, a built-in microphone may be available to the system but an application may not have permission to capture audio. A printer may be configured but not able to complete a job. A display may be detected but a desired display mode may not be supported. These are different layers of evidence.

| Observation | What it supports | What it does not establish |
|---|---|---|
| Plug and port appear to match | A candidate mechanical connection | Shared feature support or safety |
| Exact manual documents display output | Intended host video capability | Correct cable, actual result or full mode support |
| OS lists a device | Device visibility in that environment | All functions available to every application |
| Existing authorized mouse moves pointer | Observed basic input behavior | Supported data rate or all buttons working |
| Existing monitor displays image | Observed display result at that moment | Maximum supported resolution or refresh rate |
| Cable documentation specifies a rating | Intended cable capability | Actual end-to-end performance |

This evidence hierarchy helps prevent unjustified diagnoses. If a device is not visible, do not infer damage immediately. If something works, do not infer every feature is verified. Record scope, conditions and what was actually tested.

## 7. Physical ports versus numbered network ports

The word port has two common technical meanings. A physical port is a connection point on hardware. A transport-layer network port is a numerical field used by supported network transport protocols, such as TCP or UDP, to distinguish communication endpoints within a host's networking facilities. It is not a physical socket, a cable or a count of device connectors.

For introductory intuition, an IP address helps identify a network destination, while a transport protocol and its port numbers help distinguish communication associated with applications or services. More information is needed to identify a particular connection; a port number alone is not a complete address or proof of the service running. Detailed addressing, TCP/UDP behavior and service reachability are deferred to Module 13.

```text
 Physical view:  computer [Ethernet socket] === cable === network

 Logical view:   networking software -> TCP or UDP -> numbered endpoint
                                            (not a hole in the computer)
```

A computer can have one physical network connection and support many logical communications. Wireless network traffic can use numbered transport ports even when no Ethernet cable is attached. Conversely, a USB-A receptacle is a physical port but is not itself a TCP or UDP port. A reference to a conventional service port in documentation is not permission to scan or connect to it; no network operation is necessary in this lesson.

**Quick check:** If someone says a server uses a particular TCP port, should you look for a socket with that number on the enclosure? No. The statement concerns a logical networking endpoint. If someone says the laptop has two USB-C ports, does that tell you how many network services it can run? No. The two meanings apply to different system layers.

## 8. Compatibility and engineering trade-offs

### 8.1 A capability chain

A desired peripheral function is supported only when the relevant requirements of the complete path are met. Start with the specific task, such as displaying video or receiving key events, not a general claim that two products are compatible. The same pair of devices may support one function and not another.

```text
Desired function
      |
      v
Host support -> connection medium -> device support
      |                 |                  |
      +-------- compatible features -------+
                         |
                  OS / software support
                         |
                   authorized operation
                         |
                 verify actual outcome
```

This is a reasoning checklist, not a proof that passing documentation checks guarantees actual operation. An actual fault, configuration issue or environment restriction may still prevent success. If no test is authorized, the conclusion must be limited to documentation-based suitability.

| Compatibility dimension | Example requirement | If not verified |
|---|---|---|
| Physical form | Matching connector or supported adapter | Do not insert; mark unknown |
| Communication function | Common data or video support | No functional claim |
| Cable or wireless path | Supported signal, capability and direction | Do not assume rating |
| Power | Compatible source, sink and supported power path | Do not connect an unknown charger |
| OS and software | Supported device function and appropriate driver | Do not install or change software |
| Permissions and configuration | Authorized task and approved access | Stop; do not bypass restrictions |

Use four verdicts consistently: **meets** (supported for the stated requirement by evidence), **does not meet** (evidence shows a required condition is absent), **unknown** (insufficient evidence), and **not applicable** (the requirement is irrelevant to the chosen function). A documentation match is not a verified live result. A failed mandatory condition cannot be offset by a strong result elsewhere. This approach prepares you for lesson 11's requirements matrix.

### 8.2 Worked case A — display over USB-C (supplied)

A hypothetical host A explicitly supports USB data through its USB-C port but not video through that port. A monitor accepts DisplayPort over USB-C. The cable is documented to support the intended display path. The task is direct display output over that USB-C connection.

| Check | Supplied evidence | Verdict |
|---|---|---|
| Connector form | Both endpoints USB-C | Meets stated physical form |
| Host display function | Explicitly not supported | Does not meet |
| Display input | Documented supported mode | Meets |
| Cable | Documented for intended path | Meets |
| Overall direct video requirement | Host feature missing | Does not meet |

No experiment is needed to reason about the hypothetical case. If host A's manual were silent rather than explicitly negative, host video support would instead be unknown. Do not confuse a lack of evidence with an explicit statement of non-support. A different supported output path could exist, but it must be verified separately.

### 8.3 Worked case B — data transfer through a dock (supplied)

A hypothetical host B supports the data function required by an external drive and a compatible dock. The cable between the host and dock has no available specification. The drive documentation states its interface support. The learner is asked whether a particular advertised data rate will be achieved.

The answer is unknown. The cable's capability is missing, and a successful data connection would still not establish application throughput. Storage read/write behavior, other traffic through the dock and software overhead may affect the result. A supported interface can enable a task without promising an observed rate. No benchmark or large file transfer is needed or allowed for this lesson. A safe next step is to locate the precise cable and dock specifications without disconnecting or modifying the setup.

### 8.4 Worked case C — wireless headset (supplied)

A hypothetical Bluetooth headset is documented to support audio playback and microphone input. A host's documentation confirms playback support but does not establish microphone support for the same connection. The task needs both functions for a meeting.

Playback may be documentation-supported, but the microphone path remains unknown. There might also be an application access setting relevant to recording. You should not declare the meeting setup fully compatible, and you should not enable microphone access to test this lesson. Record the missing evidence and consult the applicable host and software documentation. This illustrates how two functions of one peripheral can have different compatibility results.

### 8.5 Trade-offs and common performance reasoning errors

A multipurpose connection may reduce cable clutter and improve mobility, but shared interfaces can impose aggregate constraints. A dedicated interface may be easier to reason about for a narrow task, yet require another connection or compatible hardware. A wireless device may improve placement but require energy management and a suitable radio environment. An adapter can extend interoperability, but adds another component with its own support and limitations.

Engineers distinguish a specified maximum rate from actual throughput. A data rate relates to information transfer over a particular interface; a workload's observed throughput depends on the complete path and work performed. For a file transfer, the source drive, destination drive, protocol, connection and software can all matter. This is a conceptual link to lesson 06, not a requirement to perform throughput calculations or tests. Do not identify a bottleneck without measurements; Module 17 owns performance investigation.

## 9. Guided practice — External port and peripheral investigation

### 9.1 Objective, tools and boundaries

The purpose of this activity is to create a reviewable connection inventory without modifying the computer. You will recognize accessible external connections, verify one intended function from the manufacturer's manual, and draw three peripheral relationships. You are not testing the maximum capability of any port.

Use one authorized Windows, macOS or Linux computer (a laptop or desktop is sufficient), a text editor and your private local practice workspace from Module 00. A public manufacturer manual for the exact model is needed for the documentation check; use an already available offline manual if you are offline. If the exact manual is inaccessible, use a clearly identified supplied or documented example for learning and record your own-device check as pending. Existing peripherals are sufficient; examples may supplement missing categories. No additional software or hardware is needed.

Before beginning, confirm:

- The machine and workspace are authorized for inspection, and you are using normal, non-elevated access.
- Existing cables, chargers, attached drives, peripherals and network connections remain undisturbed.
- You will examine only externally accessible ports and existing approved device information. Do not open the enclosure or probe contacts.
- No unknown removable media, USB devices or chargers will be connected; no port will be tested by forcing a plug.
- No drivers, firmware, BIOS/UEFI, power settings, wireless pairing, permissions, network settings or service configurations will be changed.
- No full system inventory export, benchmark, network scan, deliberate error creation or collection of personal data is involved.

If inspection would require moving equipment, disconnecting a cable, requesting administrator privileges or touching damaged equipment, stop and record the limitation. Do not try to recover a blocked observation by changing system state. On a managed device, follow the owner's or administrator's policy. Only an authorized person should handle maintenance outside this learning activity.

### 9.2 Step 1 — establish an evidence context

Create a fresh private note or use the existing lesson record in `learning-notes.md`. Choose a neutral label, such as `Lab-A`. Record the date, OS family, system type, whether your inspection concerns a physical host or a guest environment, and the exact model designation if it is known and safe to record. A generic model name may be public; a serial number, asset tag or other unique identifier is not needed.

A virtual guest may list virtual devices that do not correspond to directly accessible host connectors. WSL likewise is not a complete physical inventory of the Windows host. Do not infer host hardware from guest device names. If you have access only to a virtual system, separate the guest's observed software devices from supplied physical-port examples and record the inaccessible physical fields as unknown.

| Context field | Learner record |
|---|---|
| Neutral system label | |
| Date/time | |
| OS family/version if relevant | |
| System type and model designation, if verified | |
| Physical host, guest, WSL or unknown scope | |
| Authorized private workspace | |
| Observation limitations | |
| Safety preflight | |

### 9.3 Step 2 — observe externally visible ports

From your ordinary working position, inspect the accessible front, side or rear connections that can be viewed without handling equipment or disturbing cables. Record a neutral local label such as `P1`, a position, visible shape or label and whether it is occupied, if that is apparent. A visual observation can support the statement that a particular shape or marking exists. It does not automatically establish the supported interface revision, actual rate, charging support or video support.

For an occupied port, do not remove the connector to obtain a clearer view. Describe only what is visible. If you cannot distinguish two similar forms, record `U — unknown`. No photograph is necessary; a sanitized text description is preferable. Never include private workspace details or a photo of asset labels.

| Port ID and position | Visible shape / label (O) | Candidate family (I or D) | Occupied / unknown | Verified functions and evidence class | Limitation / next step |
|---|---|---|---|---|---|
| P1 | | | | | |
| P2 | | | | | |
| P3 | | | | | |
| Additional accessible ports | | | | | |

The number of rows is illustrative, not a hardware requirement. Add or remove worksheet rows according to the actual system. It is acceptable for a system to have few visible ports, and inaccessible ports must not be guessed. Do not mistake a vent, status light, security-lock slot or microphone opening for a data port.

### 9.4 Step 3 — verify one port using documentation

Use the precise manufacturer model designation and obtain the official product manual or technical specifications for that model/configuration. Use the port-location diagram and accompanying text. Match the visible location and labeling to the documentation. Record the exact document title, version or publication date where available, section, access date, and relevant claim in your learner notes. The module root README provides the resource-register navigation, but a standards overview does not substitute for the exact product manual.

For example, if a manual identifies a left-side USB-C socket and lists supported USB data but does not mention display output or charging input, record data as documented and the other capabilities as unknown unless separately established. Do not fill the missing capabilities from the general USB-C specification. If the manual explicitly states that video is unsupported, record that explicit negative instead.

Use the following worksheet for the chosen port. The blank entries are your investigation, not a prefilled result.

| Verification field | Learner record |
|---|---|
| Port ID and model/context | |
| Manufacturer document, version and section | |
| Actual access date and reference location | |
| Observed label and documented location match | |
| Documented intended function(s) | |
| Features explicitly excluded, if any | |
| Capabilities not established | |
| Interpretation, evidence class and safe next step | |

When you cannot find the exact manual, do not use a similarly named product as if it were the same device. You can practice with a publicly documented example or the supplied fixture in Section 10. Record the alternative source and distinguish it from your own system. An unresolved own-device verification remains a pending task, not a successful live check. There is no need to purchase equipment or access a restricted site.

### 9.5 Step 4 — identify peripheral roles

Observe devices that are already in use or externally visible. Where available, read the ordinary built-in settings view for an existing device without changing settings. You may also use declared examples to cover categories unavailable on your system.

| OS family | Optional read-only view of existing configuration | Limitations |
|---|---|---|
| Windows | Settings pages for display, sound, connected devices or network status; Device Manager list only if authorized | Menus vary; do not use uninstall, update, disable or properties that require elevation |
| macOS | System Settings pages for displays, sound, Bluetooth or network; selected System Report fields if available | Do not pair, disconnect or change settings; report only non-sensitive fields |
| Linux desktop | Existing settings pages for displays, sound, devices or network | Desktop/distribution differs; do not install tools, use sudo or run hardware discovery commands |

These views are optional and platform-dependent. Opening a settings page does not authorize changing anything. If a screen contains personal identifiers, use a minimal sanitized transcription instead of a screenshot. A device list can support visibility within the chosen environment but does not prove its physical connector type or all functions. No platform needs to be installed merely to complete the exercise.

Complete a worksheet of six peripheral categories using observations or clearly declared examples. You may combine live observations with documented or supplied cases, but keep their evidence classes distinct.

| Device / function | Input, output, storage or communication | Built-in/external/virtual/unknown | Host interface and network-facing interface if relevant | Evidence class and source | Uncertainty |
|---|---|---|---|---|---|
| Keyboard or mouse | | | | | |
| Display | | | | | |
| External drive or declared example | | | | | |
| Webcam or microphone | | | | | |
| Network adapter | | | | | |
| Printer or declared example | | | | | |

### 9.6 Step 5 — build a three-peripheral connection map

Choose three peripherals from the worksheet. The map must identify the host, devices, connection method if established, information-flow direction and functional roles. Use an arrow into the host for input, an arrow out for output, and a double arrow for bidirectional interaction when appropriate. If a connection method is unknown, label it unknown rather than inventing an interface.

A supplied example, not a claim about your own hardware:

```text
                       Host computer (conceptual)
                       +-----------------------+
 Keyboard (input) ---> | USB input support     |
                       |                       | ---> Monitor (output)
 External drive <----> | storage support       |      supported HDMI path
 (read/write storage)  | OS and applications   |
   supported USB path  +-----------------------+
```

The arrows are information flows for the primary task, not complete communication directions at the protocol level. For example, a host may send control information to an input device. A USB link is not inherently input-only just because a keyboard's primary role is input. A monitor's display link may also carry control information in supported implementations.

If your system lacks a particular device, you can use a declared example for that branch. Keep observed branches separate from supplied branches. Add an evidence legend for each connection, and explain the three roles aloud without reading the table. You do not need to reproduce a manufacturer's proprietary schematic.

### 9.7 Step 6 — observe a familiar input/output interaction safely

If authorized, use the existing keyboard, pointing device and display to type a short line in a fresh practice note, for example `Peripheral roles: input and output`. Predict the visible result before typing. Observe what appears on the screen. If you save the note, use only the authorized workspace and normal save/reopen method from lesson 02. No external drive, printer, camera or microphone needs to be activated.

Record the actual observed result independently of the predicted result. The visible text is evidence that the selected interaction worked at that moment. It is not proof of which USB revision, physical signaling mode or internal controller executed the operation. If the input method or OS is unfamiliar, use existing normal behavior only; if you cannot safely do the activity, record it as pending.

| Item | Record |
|---|---|
| Predicted result | |
| Actual observed result (O, if performed) | |
| Explanation of input/output roles | |
| Inferred mechanism (I) | |
| Interface capability not established (U) | |
| Evidence location and date | |

### 9.8 Step 7 — review the record and sanitize evidence

Use the established module evidence classes: `O` directly observed; `D` documented; `I` inferred; `S` supplied or simulated; `U` unknown. A single worksheet may contain several classes. Distinguish observed port shape (O) from a documented port capability (D), a suspected connection type (I), a hypothetical teaching case (S) and an unverified feature (U). Document provenance rather than labeling everything as observation.

Before sharing, remove names, account information, unique system identifiers, device serials, asset tags, hardware addresses, IP addresses, wireless network names, nearby device identifiers, credentials, private file paths and unrelated information. Do not export complete system reports. Keep local sensitive evidence private and share only what is needed to support a learning claim. Use neutral identifiers for devices and ports.

**Expected outputs:** a context record, accessible-port inventory, one model-specific manual check or documented limitation, six role classifications, three-device connection map, and a short observation/interpretation record. The expected outputs are not precompleted. Verify the actual fields, source scope, evidence labels and uncertainty before recording a result.

## 10. Independent practice and competency transfer

Complete these exercises after guided work. Close the worked answers while attempting them. You may consult actual product documentation to verify a claim, but the explanation and map must be your own. Repeating the guided worksheet word for word is not independent mastery. Record a score of 0 (cannot explain or perform), 1 (guided) or 2 (independently demonstrated) only after attempting the relevant task.

### 10.1 Independent classification — six fresh peripheral examples

The following descriptions are supplied examples, not observations of your device. For each, identify the primary role from the host's viewpoint, any additional role, the interface as stated or unknown, and what you cannot infer from the description.

| Case | Supplied description | Your classification and reasoning |
|---|---|---|
| A | A Bluetooth trackpad supplies gesture and pointer events to a laptop | |
| B | An external monitor receives an image through DisplayPort | |
| C | An external SSD stores and retrieves files through USB | |
| D | A built-in microphone supplies audio to an authorized application | |
| E | A USB Wi-Fi adapter exchanges information with a network | |
| F | A multifunction printer prints and scans over a supported network connection | |

After attempting, review: A input, wireless Bluetooth host interaction; B output, DisplayPort; C read/write storage, USB, internal storage interface unspecified; D input, built-in interface unknown unless documented; E bidirectional communication with USB on host side and Wi-Fi on network side; F output for printing and input for scanning, network method unspecified beyond the description. A primary role does not exhaust every protocol-level exchange. None of these descriptions proves maximum speed, supported revisions or actual behavior on your computer.

Repeat with six available or declared examples from your own worksheet. Give each a defensible role and evidence class; do not invent capabilities for missing hardware. The original mastery requirement is six correct classifications with evidence or declared examples.

### 10.2 Independent manual check and port-map variation

Choose a different visible port from the guided activity if accessible. If there is only one, choose a different intended function for the same port or use another documented example. Record the visible evidence, exact documentation match, capability status and uncertainty. Draw a fresh three-device map from memory, including at least one input, one output and one storage or bidirectional role. You may combine declared examples with actual evidence. Label the boundary and connection type (or unknown).

Explain the difference between your drawing and actual physical topology. State which information relationships are verified and which are conceptual. If the port's exact function cannot be confirmed, state unknown and give the smallest safe next step. Do not connect anything to test an identification.

### 10.3 Independent compatibility cases

For each supplied case, decide the result for the stated function, identify evidence gaps and suggest one safe next step. These cases are independent reasoning exercises, not troubleshooting instructions for a real device.

| Case | Desired function and supplied facts | Your verdict and reason |
|---|---|---|
| 1 | A USB-C display requires compatible video; the host's port explicitly supports data only | |
| 2 | Host and display support a specified video mode; the cable's support for that mode is unknown | |
| 3 | A charger plug fits a laptop, but voltage/power compatibility and manufacturer approval are not established | |
| 4 | A headset supports audio and microphone; the host supports audio only for the stated path | |
| 5 | An existing USB peripheral is visible in the OS but an application reports it cannot access the function | |
| 6 | A cable is rated for a data rate, but the host's interface capability is unspecified | |

Answer guidance:

1. Direct display function does not meet the requirement; the host lacks the stated video feature. Check documented alternative display outputs without changing the setup.
2. Unknown; a missing cable capability prevents a complete compatibility judgment. Read the exact cable specification.
3. Unknown and unsafe to assume; mechanical fit is not electrical/power compatibility. Do not connect it; consult the official compatibility information.
4. Playback may meet the documented requirement, but the microphone function does not meet the supplied host constraint. The task requiring both cannot be accepted.
5. Device visibility is not application access. The symptom is insufficient for a root-cause claim. Record the exact error in sanitized form and consult authorized documentation; do not change permissions or drivers.
6. End-to-end data capability and actual throughput are unknown. Verify host and device features first; no benchmark is required.

Independently explain at least two different reasons that a mechanically compatible connection may not work. One reason must not merely repeat a different wording of the other. For example, missing host video capability and a cable incapable of carrying the required signal are distinct constraints; another valid reason is missing software support for the required function. Your explanation should identify the failing layer and the evidence required to verify it.

### 10.4 Physical versus network-port challenge

A supplied workstation has two USB-C sockets, one wired Ethernet socket and wireless networking. A server application is described as using a TCP port. Draw two separate diagrams: a physical connection map and a logical transport endpoint map. Explain why the number of physical sockets does not determine the number of possible network services. Include the distinction between physical hardware and a numeric field associated with network communication. Do not start a server, change firewall rules or scan any ports.

Self-check: A physical socket is a hardware connection; a transport port number is part of communication addressing for TCP/UDP. A single physical network interface may carry multiple logical communications; wireless connections also carry transport traffic. A particular service's availability cannot be established from a number alone.

## 11. Troubleshooting, misconceptions and engineering applications

### 11.1 Safe fault reasoning

Engineers investigate faults by separating symptoms, expected behavior, known facts, possible explanations and tests. At this stage, a test is a read-only documentation or observation check. Do not intentionally cause a hardware or software fault.

| Symptom or uncertainty | Plausible explanation, not a diagnosis | Safe next step |
|---|---|---|
| Unidentified small port | Similar connector shapes or proprietary interface | Record visible label; match exact manual; leave U if unresolved |
| Existing display has no image | Host feature, cable/adapter path, monitor input or other issue | Record existing configuration and documentation; seek authorized help if needed |
| Wireless peripheral not visible | Unsupported feature, power state, connection state or access policy | Consult exact model and existing read-only status; do not pair/reset |
| Existing storage device not listed | Device support, power, policy, guest scope or fault | Record scope and symptom; do not reconnect, initialize, format or elevate |
| A device asks for a driver installation | Missing or different software support | Stop; record request; defer installation to authorized later work |
| Two sources disagree about capabilities | Different configurations, revisions or terminology | Check exact model and document version; retain disagreement as uncertainty |

A useful problem report states the intended function, what is observed, environment, evidence class, plausible hypotheses and a safe next action. It does not assume the root cause from the first symptom. If an unexpected warning appears, do not dismiss it just to finish the exercise. Stop and ask the owner or a qualified person to handle the issue.

### 11.2 Common mistakes and corrections

| Misconception | Correct reasoning |
|---|---|
| A peripheral must always be detachable | Similar peripheral functions can be integrated; record the context and implementation |
| An input device can only receive or send in one physical direction | Primary task role differs from protocol/control exchanges |
| USB-C means a particular speed | Connector family is not a transfer-rate guarantee |
| Every USB-C port supports external displays | Host video feature, display and cable/adapter support must be established |
| A matching plug means a charger is safe | Verify documented electrical and power compatibility; never guess |
| A hub adds every possible USB-C feature | A hub/dock cannot supply a missing host capability simply by exposing a connector |
| A connector color or logo proves performance | Treat it as a clue; verify model and applicable documentation |
| Bluetooth and Wi-Fi are the same interface | They are distinct wireless technologies serving overlapping but different roles |
| Ethernet is identical to a socket shape | Ethernet is a networking technology with multiple implementations |
| A network port is a numbered physical socket | Transport-layer ports are logical numeric fields |
| An OS device list proves all device functions work | Visibility and task success are separate evidence |
| A working peripheral proves the advertised maximum speed | A successful basic interaction does not measure throughput |

### 11.3 Real-world applications and downstream relevance

| Discipline | Use of this lesson | Example of later investigation, not a task now |
|---|---|---|
| Software Engineering | Distinguish device input/output and software support | An application receives keyboard events through OS facilities |
| Data Engineering | Understand acquisition and storage interfaces | A sensor dataset arrives through a supported device/network path |
| DevOps and SRE | Describe device dependencies and environment scope | An inventory records visible resources without confusing physical and virtual devices |
| Backend and Distributed Systems | Separate physical interfaces from logical communication | A service receives requests through networking software |
| Machine Learning Engineering | Understand data collection and resource paths | Image input and storage feed a later model pipeline |
| Full-Stack AI Engineering | Separate user interaction from remote computation | A user interface captures input and receives an AI result |
| AI Infrastructure Engineering | Understand supported interfaces and constraints | Documented device connectivity precedes accelerator/storage compatibility analysis |
| Cloud AI Engineering | Recognize virtual versus physical interface evidence | A guest network device does not establish physical host topology |
| AI Solution Architecture | Translate functional requirements into supported connection paths | Each required device feature is verified independently |

An AI system may receive camera or sensor data, perform computations, save information and send a result to a display or remote service. Those operations have different interface and permission requirements. A working USB-C connection on a development laptop says nothing about a remote training server's accelerators. Detailed accelerator interfaces, distributed training and deployment are outside this lesson. The purpose is to establish a vocabulary and habit of verifying boundaries before claiming interoperability.

## 12. Knowledge assessment and answer guidance

Attempt the following fifteen questions without referring to the explanations. The questions are formative learning checks, not a replacement for the roadmap's independent mastery demonstrations. Give reasons and examples rather than memorized labels. Correct mistakes using a different example and record the fresh result.

| No. | Question |
|---:|---|
| 1 | What is a peripheral? Give an input and an output example. |
| 2 | Distinguish a physical port, connector and protocol using one example. |
| 3 | Why can a touchscreen have two roles? |
| 4 | Classify an external drive and explain why it exchanges information in both directions. |
| 5 | Why does a USB-A or USB-C shape not establish a data rate? |
| 6 | A USB-C cable physically fits a monitor and host. What must be established for display operation? |
| 7 | What distinguishes USB-C from USB Power Delivery? |
| 8 | What are HDMI and DisplayPort used for, and what else must be checked? |
| 9 | Why might a USB Wi-Fi adapter have two interface descriptions? |
| 10 | Give two meaningful trade-offs when choosing a wired versus wireless peripheral. |
| 11 | Why does a transport-layer port number differ from an Ethernet socket? |
| 12 | Why does an OS device list not establish all application capabilities? |
| 13 | A charger fits the socket but compatibility is unknown. What is the safe next step? |
| 14 | Distinguish O, D, I, S and U in an external-port inventory. |
| 15 | Which later modules own detailed device enumeration and transport ports? |

### Answer guidance (read only after attempting)

1. A device that extends or supports computer operation; keyboard input and monitor output are examples. A function may be integrated rather than external.
2. The physical port is a connection point, the connector is the mating component or connector form, and the protocol defines communication rules. A USB-C receptacle and plug provide a physical connection; supported USB communication is a separate functional capability.
3. The display presents output while the touch sensor receives input. They may require different supported communication functions.
4. It retains files; reading supplies information to the host and writing transfers information from the host to the storage device.
5. The connector shape does not uniquely identify the implemented data specification, cable capabilities or device support. It does not measure actual throughput.
6. Host video output support, compatible display input and a suitable supported cable/adapter path; applicable configuration and software support also matter. Physical fit is insufficient.
7. USB-C is a connector family; USB Power Delivery specifies supported power arrangements. Not every USB-C connection provides all charging features.
8. They are common display interface technologies supporting video and, where supported, audio. Confirm source, display, cable and specific feature/mode support.
9. USB connects the external adapter to the host; Wi-Fi describes the network-facing wireless communication. Both roles must be distinguished.
10. Examples: cable restrictions versus mobility; battery/charging versus available wired power; physical setup versus radio conditions; access policy and environment affect both.
11. The Ethernet socket is physical hardware. A TCP/UDP port number is a logical numerical part of network communication, not a hardware opening.
12. Visibility is only evidence that the OS reports a device. Permissions, supported functions, configuration, software and actual device condition may affect the application task.
13. Do not connect it. Verify exact manufacturer documentation and approved compatible power equipment; seek authorized help if unclear.
14. O: directly visible shape/label; D: exact manual's intended function; I: inferred likely family; S: supplied example; U: unverified feature. Use each for the specific claim it supports.
15. Stage 0 Module 07, `07-Motherboard-Buses-Devices-and-System-Boot/`, owns detailed bus/device-enumeration study; Module 13, `13-Computer-Networks-and-Internet-Fundamentals/`, owns detailed numbered network ports and networking concepts.

## 13. Mastery verification, notes and next learning action

### 13.1 Required depth and deferred concepts

| Depth | Learning requirement | Owner / revisit trigger |
|---|---|---|
| M — Master now | Peripheral roles, port/connector/protocol distinctions, compatibility reasoning, physical/network-port contrast and evidence-backed mapping | This lesson; use when reading specifications and labs |
| A — Awareness | Specific protocol revisions, connector variants, adapters, alternate display modes and basic device-recognition concepts | Recognize terminology now; deepen only as needed later |
| D — Deferred | Bus signaling, controller architecture, device enumeration, interrupts, electrical details | Stage 0 Module 07; revisit when studying board and device internals |
| D — Deferred | Transport-layer addressing, TCP/UDP, network troubleshooting and port security | Module 13; revisit when studying network communication |
| D — Deferred | Driver internals, permissions administration and device security | Modules 08 and 14, then Stage 1 as appropriate |
| D — Deferred | Performance measurement, bandwidth/throughput testing and hardware sizing | Module 17 and later engineering disciplines |

The lesson number 07 inside Module 01 is not the same as the separate Stage 0 Module 07. This distinction is important for navigating the curriculum. You do not need to memorize specific protocol revisions or electrical details to pass this lesson.

### 13.2 Mandatory learning evidence

Use the original 0/1/2 competency convention. A score of 0 means you cannot explain or perform the task; 1 means you can follow guided steps; 2 means you can perform independently and explain the result. Safety and evidence integrity are separate mandatory pass/fail gates. No average score can compensate for a missing required competency.

| Core learning requirement | Independent evidence needed | Actual score / date / evidence |
|---|---|---|
| Six peripheral classifications | Six correct role explanations with evidence or declared examples | Not assessed |
| Terminology | Distinguish physical port, connector and protocol in own words | Not assessed |
| Compatibility | Explain two distinct reasons a physically compatible connection may fail, with defensible examples | Not assessed |
| Physical versus network port | State one correct difference, independently | Not assessed |
| Practical investigation | Accessible port inventory, one manual-based intended-function verification and three-peripheral map with honest evidence | Not assessed |
| Safety and evidence integrity | Authorized read-only behavior and sanitized truthful records | Not assessed |

The first four rows preserve the roadmap's exact lesson mastery requirements. The practical row records the study-and-practice deliverables already required by the roadmap. The knowledge questions and worked cases are supplementary formative exercises, not an additional numerical pass threshold. When actual physical inspection or documentation is unavailable, supplied examples can demonstrate conceptual understanding; the affected live or model-specific requirement remains pending. Do not declare full practical mastery without the necessary evidence.

### 13.3 Completion checklist

- [ ] I can classify six peripherals using their actual task roles and distinguish observed from declared examples.
- [ ] I can explain port, connector and protocol and give a concrete example of each.
- [ ] I have inspected accessible external ports without disconnecting or changing anything, and documented inaccessible details honestly.
- [ ] I have verified at least one port's intended function using the exact device manual (or recorded the limitation and a pending live verification).
- [ ] I have constructed and explained a three-peripheral connection map.
- [ ] I can explain two distinct reasons why a mechanically compatible connection may not work.
- [ ] I can state the difference between a physical port and a numbered transport-layer network port.
- [ ] I can distinguish intended capability from observed operation and from performance claims.
- [ ] I have recorded independent outcomes, corrected misunderstandings, and respected safety and privacy boundaries.
- [ ] I have demonstrated required core competencies at score 2 and satisfied the mandatory safety/evidence gates before declaring mastery.

### 13.4 Remediation and learning notes

If you confuse device roles, return to Section 3 and redraw the flow from the host's viewpoint. If you confuse connector form with capability, revisit Section 4 and solve a new display or charging case without copying the answer. If you confuse physical and logical ports, redraw Section 7's two views with a fresh example. For an unidentified socket, do not guess: look up the exact manual or leave the field unknown. Repeat the relevant independent exercise and preserve both the original gap and the new outcome. Never alter a score without new evidence.

Update the existing Lesson 07 entry in `learning-notes.md` using the module's repeated template. Include your own definitions, three key terms and examples, one conceptual map, expected and actual observations, evidence classes, source/version information for checkable claims, corrected misconception, fresh variation, self-score and next action. Keep sensitive evidence private. Record the applicable source identifiers from the module root README in your own note; use the exact model's official manual for device-specific claims. Update the stage progress tracker with actual dates only. Do not treat this instructional document as a record of completed learner work.

### 13.5 Next learning action

After the required independent demonstrations and review, the next theoretical lesson is `08-operating-systems-applications-and-background-services.md`. It explains how the operating system manages resources and provides facilities for application execution and device interaction. Carry forward the peripheral map, the distinction between device hardware and driver software, and the distinction between a visible device and an available application function. Preserve unknowns for future investigation rather than filling them with assumptions.

This lesson is one part of Module 01. It does not complete the module's guided lab, independent lab, assessed project or final mastery check. Those remain in the prescribed sequence. Advance only when ready and instructed.
