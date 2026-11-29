# 05 — Motherboard, Chipset and System-on-Chip

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C01-Computing and Digital Foundations/`  
**Module:** `01-Computer-Systems-and-Digital-Literacy/`  
**File:** `05-motherboard-chipset-and-system-on-chip.md`  
**Version:** 1.0 | Beginner | Session B | Core mastery (M)

## 1. Introduction, prerequisites and learning objectives

Imagine that you have a processor, memory, a storage device, a keyboard and a display. Simply placing those components beside one another does not create a working computer. They need suitable electrical connections, power, communication interfaces and a design that allows them to cooperate. They also need appropriate software and, where applicable, firmware. Different computers solve the physical integration problem differently.

The motherboard is the main board that supports and connects components. A chipset supplies supporting controller functions, while a system-on-chip (SoC) integrates multiple computing and support functions into a chip. These are related concepts, but they are not interchangeable names for the same object. Understanding their boundaries is the first step toward reading hardware architecture diagrams, interpreting device specifications and explaining why compatible components cannot be chosen by appearance alone.

In lesson 04 you compared system categories by workload. Here you learn how those systems can be organized internally at a functional level. A desktop and a mobile device may both process information, yet their physical arrangement and degree of integration can differ substantially.

### 1.1 Entry readiness

Complete the overview gate and lessons 01–04. Before starting, explain these ideas in your own words.

| Prior knowledge | Readiness question |
|---|---|
| Lesson 01: computation | Why does a program require a computing system to execute its instructions? |
| Lesson 02: IPOS | What is the difference between working memory and saved information? |
| Lesson 03: categories | Why is a physical chip hardware but the firmware stored inside it software? |
| Lesson 04: system types | Why might a compact mobile device and an expandable workstation have different designs? |
| Overview: safety and evidence | How do you distinguish a diagram supplied for learning from a fact about your actual machine? |

If you cannot answer, revisit the relevant lesson and try a new example. The only tools required here are paper or a text editor, the authorized workspace established earlier, and optionally an official device manual. No programming, purchases, electrical tools, physical access to internal components, internet connection, administrator rights or new software are required. If a manual cannot be accessed, use the supplied conceptual examples in this lesson.

### 1.2 Observable learning objectives

After studying this file, you should be able to independently:

1. Define board, chip, controller, interface, motherboard, chipset, CPU and SoC in functional terms.
2. Distinguish the motherboard from a processing chip and explain the board's mechanical and interconnection roles.
3. Describe a representative PC layout with processor-direct memory and expansion connections and additional chipset-managed connectivity.
4. Describe a representative SoC layout with integrated computing and support functions and external resources.
5. Draw and explain two conceptual maps, labeling their boundaries and at least one architecture-dependent caveat.
6. Construct a safe, evidence-classified board map using a model-specific manual or a supplied example, leaving unverified topology unknown.
7. Explain the conditional trade-offs of integration and modularity and identify the detailed mechanisms that must be revisited in later modules.

**Depth contract:** Master functional relationships now. Recognize controllers and expansion interfaces without learning signaling, bus timing, circuit design, power regulation, interrupt delivery, PCIe topology or boot internals. Those are not prerequisites for this lesson's mastery.

## 2. Vocabulary and the system integration problem

### 2.1 From physical parts to a connected system

A printed circuit board (PCB) is a physical structure that supports electronic parts and contains conductive paths connecting them. A motherboard is a PCB serving as the principal system board of a computer. Other PCBs can be present as expansion cards, storage modules, memory modules or daughterboards. Not every PCB is a motherboard.

A chip is an integrated circuit: electronic functions fabricated in semiconductor material. In ordinary conversation people also use chip to refer to the packaged component containing that circuit. A die is the piece of semiconductor on which circuits are fabricated; a package protects and connects one or more dies to the rest of the system. You do not need to know how these circuits are manufactured. Remember only that a board, a package and a die are different physical boundaries.

A processor is a component that carries out computation. The CPU, or central processing unit, executes general-purpose instructions. It may contain several CPU cores, each providing instruction-execution capability. A CPU can be part of a chip containing more functions than CPU cores alone.

A controller is hardware or a functional block that manages a particular class of interactions. A memory controller coordinates access to supported main memory; an I/O controller manages particular input/output connections. A controller may be a block within a larger chip or a separate component. It is not necessarily a distinct physical chip. Device drivers and firmware may cooperate with controllers, but they are software, not the controller's physical circuitry.

An interface is a defined boundary and set of requirements through which components interact. At this level, think of it as an agreed way for components to exchange information or control signals. Its detailed specification may include electrical characteristics, communication rules and supported operations. The word interface does not necessarily mean a visible socket or port.

### 2.2 Essential vocabulary table

| Term | Meaning at this stage | Illustrative example | Do not confuse it with |
|---|---|---|---|
| PCB | Board with conductive connections and physical support | Circuit board in an adapter | Every computer's main board |
| Motherboard / system board | Principal board for system integration | Main board in a desktop | CPU or chipset alone |
| Chip / IC | Integrated electronic circuit; colloquially its packaged part | Processor or controller chip | Entire board |
| Die | Semiconductor piece containing circuits | Logic die in a package | PCB or package |
| Package | Physical assembly connecting chip circuitry to the system | Processor package | Entire computer |
| CPU | General-purpose instruction-execution resource | CPU cores executing an editor | All resources of a computer |
| Controller | Functional block managing an interaction | Memory controller | Device driver software |
| Interface | Defined interaction boundary | Processor-to-memory interface | Connector shape alone |
| Interconnect | Communication path linking functional blocks | Link between processor and companion chip | An application API in this hardware context |
| Chipset | Supporting controller functions for a platform | Companion I/O hub | CPU or motherboard as a whole |
| SoC | Chip integrating multiple processing and system functions | CPU, GPU and controllers in one IC | A complete computer with every external device inside |
| Expansion | Provision for adding or extending system capabilities | Supported adapter connection | Guaranteed compatibility or upgradeability |

The word system can describe different scopes: a complete laptop, a processor package, or a chip containing several internal subsystems. Always state the boundary before explaining the relationship. This is the same habit you used when classifying local information flow in lesson 02.

### 2.3 Board versus chip versus complete device

```text
Complete computer / device
  |
  +-- Main board (PCB)
  |     +-- Processor package
  |     |     +-- CPU cores and possibly other functional blocks
  |     +-- Other packages / connectors / conductive paths
  |     +-- Memory and other resources as implemented
  |
  +-- Other components (as applicable)
        +-- Display, enclosure, power source, storage, peripherals
```

This is a conceptual containment hierarchy, not a bill of materials. A particular computer may have several boards. Some memory may be mounted on the board, some may be within a package, and some may be on a removable module. A display or storage device can be physically separate. Do not infer exact construction from this hierarchy.

**Check your understanding:** If a motherboard contains a chip storing startup firmware, which parts are hardware and which part is software? The board and chip are physical hardware; the stored startup instructions are firmware, a type of software. The hardware containing the instructions is not the instructions themselves.

## 3. Motherboard — the physical integration layer

### 3.1 What it does and why it matters

A motherboard supports the system's component arrangement and establishes the intended electrical interconnections. It provides the means by which different components can communicate, receive appropriate power through the system design, and connect to internal or external devices. It does not itself replace the processors, memory or storage that carry out their respective functions.

A conventional desktop board may expose a processor socket, memory module slots, expansion slots, internal storage connections, external connector assemblies and power connections. In another design the CPU or RAM may be soldered onto the board, and connections may be routed to smaller boards. Some computers have a highly integrated main board with few user-replaceable parts. These are implementation choices, not conditions for being a motherboard.

| Feature you might find | Functional reason | Important qualification |
|---|---|---|
| Processor socket or soldered processor | Mount and connect the processing package | Not every CPU is socketed |
| Memory slots or soldered memory | Connect supported working memory | Not every system accepts removable memory |
| Expansion interfaces | Allow supported additional devices to communicate | A physical slot does not prove feature support |
| Storage connections | Provide routes for compatible persistent storage | Some storage is soldered or on a separate board |
| External I/O connectors | Connect compatible peripherals and communication equipment | Port capabilities are model-dependent |
| Power connections and regulation circuitry | Provide appropriate electrical supply to components | Detailed power design is deferred |
| Firmware storage or associated device-control circuitry | Support platform/device functions | Its presence does not establish a particular boot sequence |

### 3.2 Mechanical support is not computation

Suppose an editor opens a saved note. The application and operating system request relevant operations. The processing hardware executes instructions, storage provides saved information, working memory supports active state and display hardware presents output. The board's connections and controllers enable cooperation between those resources. It is misleading to say the board itself performs all the editing or that every byte passes through a single motherboard chip.

```text
Conceptual relationship (not physical routing)

Application and OS request operations
                 |
                 v
    Processing resources <--> working memory
                 |
       supported interconnections
           /               \
   storage devices       I/O devices

Board and system design support the physical connections.
```

The arrows say that components must be able to interact. They are not claims about exact signal routes, software calls, timing or measured transfers. An actual transfer can involve dedicated controllers, buffering and other mechanisms. Those mechanisms will be studied later.

### 3.3 Compatibility is a property of a combination

A component must be compatible with the system, not simply similar in shape to one that fits. Examples include a processor supported by the board/platform, a memory technology supported by the processor and board, and an expansion device supported by the actual interface and software. Power delivery, cooling, physical clearance and platform firmware support can matter as well.

A motherboard's advertised maximum support does not tell you which parts are installed in your machine. A board with four memory slots does not necessarily contain four memory modules. A manufacturer can offer variants with different features; an exact model and sometimes a revision or configuration is needed to establish a claim. Even a compatible set of parts does not guarantee a particular workload will run at a particular speed.

The appropriate action today is to read and classify documentation, not change components. Compatibility investigation will be revisited in lesson 11 and the workstation-readiness module.

## 4. Chipsets and controller functions

### 4.1 What a chipset contributes

Computing resources need supporting mechanisms for memory access, communication and attached devices. Historically, some computers used several separate controller chips to provide these functions. In many modern PC architectures, significant controller functionality is integrated into the processor, while one or more companion chips supply additional connectivity. Chipset terminology is platform-dependent: it may describe a set of capabilities or supporting chips rather than a literal pair of separate chips.

A chipset is not the CPU that executes ordinary application instructions. It is not the motherboard that physically interconnects components either. It supplies specific supporting functions. For a representative PC, these can include extra connections for storage and peripherals. Specific devices and ports may be handled by other controllers on the board or within the processor package.

| Function | Possible location | What you should conclude |
|---|---|---|
| Main memory control | Integrated into the CPU package on many current PCs | Main memory need not be reached through a separate chipset |
| Graphics or expansion connection | Processor-direct or chipset-provided, depending on design | The route is a documented topology property |
| Additional storage connectivity | Processor, companion chipset or other controller | Storage is not necessarily attached through one central hub |
| External I/O connectivity | Companion chipset, SoC or dedicated controller | Port appearance alone does not identify its controller |
| Device control | Integrated or discrete controllers plus relevant software | Controller, driver and firmware are distinct concepts |

### 4.2 Original representative PC topology

Study the following functional map. It preserves the roadmap's illustrative PC example.

```text
Illustrative PC topology (not universal)
            CPU package -------- RAM
              |   |
              |   +------------- optional graphics/expansion
              |
       supporting chipset ------ additional I/O/storage/ports
```

Read it one relationship at a time:

1. The CPU package contains processing functions and, in this example, the controller for main memory. RAM is a separate resource connected to it.
2. The optional graphics or expansion connection is processor-direct in this example. A compatible expansion device may be connected, or the provision may be unused.
3. The supporting chipset communicates with the processor through a platform-defined connection.
4. Additional I/O, storage or ports are supported by the chipset in this example; the map does not say that every device takes this route.
5. The board provides the physical means to implement these relationships, even though it is not drawn as a separate node.

### 4.3 Why not every transfer goes through a chipset

Consider a program reading a value from main memory. In the example above, memory control belongs to the processor package. A separate companion chipset is therefore not the required path between the processor's integrated memory controller and RAM. Now consider an attached peripheral whose connection is provided by the chipset. Its communication may involve that companion chip. The two cases illustrate different paths through one system.

These are possible architecture relationships, not assertions about the precise route of a particular software request. An observed application action does not expose every low-level step. Nor does a motherboard's layout prove a measured transfer rate. Future modules explain the detailed memory hierarchy, bus behavior, direct device access and performance measurements.

### 4.4 A brief historical contrast (awareness only)

Some older PC architectures divided supporting controller functions into two broad hubs commonly called northbridge and southbridge. On representative older systems, the northbridge provided memory-related connectivity and the southbridge provided additional I/O. Many newer systems have moved important memory and expansion functions into the processor and use a companion hub for other connections. This is a useful reason not to memorize an old two-chip diagram as a universal modern design.

Do not infer the architecture of an unfamiliar computer from this history. The exact locations and names vary; some systems have no separately identifiable PC-style chipset. Detailed evolution of buses and controllers is deferred.

**Quick check:** Does the statement "this computer has a chipset" prove that all of its RAM accesses traverse a separate chipset chip? No. Establish the actual memory-controller placement and connection using architecture documentation; do not infer the route from terminology alone.

## 5. System-on-chip (SoC) — functional integration

### 5.1 What it means

A system-on-chip integrates multiple computing and support functions in an integrated circuit. In a representative application processor, these might include CPU cores, graphics processing, memory control and interfaces for other devices. Specialized blocks, such as image processing or AI acceleration, may be included when the design calls for them.

The word system in SoC describes the integration of system functions, not a promise that every physical component of the finished device is within the chip. An SoC can use external RAM, persistent storage, external controllers, sensors and other resources. Different SoCs integrate different sets of functions. Modern products also use a variety of die and package arrangements; the functional map alone does not establish exact semiconductor construction.

### 5.2 Original representative integrated topology

```text
Illustrative integrated system
     +----------------------------------+
     | SoC: CPU | GPU | memory/I/O ctrl |
     +----------------------------------+
           |        |        |
        memory    storage   external devices
```

The box marks an illustrative SoC boundary. Inside it are multiple functional blocks, not multiple complete computers. The external items are connected resources, not necessarily separate removable parts. The vertical lines do not specify the actual internal block-to-device routing. For example, the storage connection is not necessarily driven by the GPU merely because it appears below that label.

| Block | Role in this example | What is not established by its presence |
|---|---|---|
| CPU | Executes general-purpose instructions | Clock rate or workload speed |
| GPU | Provides graphics and suitable parallel computation | Support for every AI framework |
| Memory controller | Manages supported memory interactions | All working memory is on the same die |
| I/O controller functions | Support communication with attached resources | All peripherals are integrated |
| External memory | Supplies additional working capacity as designed | Whether it is removable or replaceable |
| External storage | Retains information as implemented | Exact device type, capacity or performance |
| External devices | Supply task-specific input/output | Support for any particular connector or protocol |

### 5.3 Internal working intuition

Think about a mobile camera application. The camera supplies information. The computing system may use general-purpose processing and specialized image-related hardware to transform it, working memory for active data and a display subsystem for output. Saved pictures can be retained using persistent storage. Integrating some of these control and processing blocks can reduce the need for separate components and some external communications, but the camera, display, battery and saved-data resources remain part of the wider system.

Do not assert which block processes a particular image unless that implementation is documented or measured appropriately. A photo appearing on screen is an observation of output, not evidence of which internal accelerator performed each operation. You are learning the functional model, not reverse-engineering a camera pipeline.

### 5.4 SoC, CPU and board are not competing labels

A device can have a motherboard carrying an SoC that contains CPU cores. It can also have a separate I/O controller on that board. Integration and a companion controller can coexist. The terms describe different scopes: the board connects hardware, the SoC integrates functions, the CPU executes instructions and a controller manages defined interactions.

A useful documented example is the Raspberry Pi 5: its BCM2712 application processor integrates CPU and GPU functions and has a memory interface; a separate RP1 controller supports much of the board's external I/O. This illustrates coexistence of integration and companion I/O. It is a model-specific example, not a statement about every Raspberry Pi or every SoC. You do not need to own or purchase one. The diagram below is a simplified interpretation of those selected architectural relationships, not a reproduction of a schematic.

```text
Raspberry Pi 5 — selected functional relationships only

   +---------------------------------+
   | BCM2712 application processor   |
   | CPU, GPU, memory interface      | <--> [External RAM]
   +---------------------------------+
                      |
                   [RP1]
                      |
         selected external I/O functions

  All shown within the wider board/system context.
  Other resources and paths are intentionally omitted.
```

This example does not identify the actual RAM capacity, board revision, exact storage routing or performance of any individual machine. If you use a named device in your own notebook, verify the model and the specific claims in official documentation, record that source there, and mark anything else unknown.

## 6. Reading and comparing hardware architecture maps

### 6.1 The three levels of a map

A component map describes physical and logical relationships at a chosen depth. A functional diagram shows the responsibilities and possible interaction paths; a physical layout shows the placement of components on a board; a schematic describes actual circuit connectivity at greater detail. This lesson requires only the first type, with documented facts when available.

| Map type | Question it answers | Limitation at this stage |
|---|---|---|
| Functional block diagram | What functions exist and how are they related? | Does not necessarily show every physical connection |
| Board layout illustration | Where are selected physical parts placed? | Does not by itself establish all signal routes |
| Circuit schematic | How are specified circuit elements electrically connected? | Outside this lesson's required depth |

Topology means the arrangement and connection relationships among components. For our purposes it is enough to tell whether a link is shown as processor-direct, through a supporting controller, or unknown. Do not interpret the length of a drawn line as distance, speed or electrical quality. Do not interpret a missing block in a simplified diagram as proof that the block does not exist.

### 6.2 Comparison of the two original models

| Question | Illustrative PC | Illustrative SoC system |
|---|---|---|
| Where are CPU functions? | Processor package | Within the SoC |
| Is memory control integrated? | Yes, in this illustration | Yes, in this illustration |
| Is a companion controller shown? | Yes, supporting chipset | Not explicitly shown in the original illustration |
| Can external RAM exist? | Yes | Yes |
| Can additional devices be connected? | Through supported expansion or I/O | Through supported interfaces and/or companion controllers |
| Does the diagram prove actual capacity or speed? | No | No |
| Does it prove replaceability? | No | No |

The two models are not mutually exclusive families. A PC processor can integrate many functions; a compact integrated system may have additional separate chips. A modular computer and an integrated computer can both have external memory. Integration can happen at different physical boundaries and does not by itself determine software compatibility.

### 6.3 A diagram-reading checklist

When reading a map, start by finding the boundary: whole computer, board, package or internal functional block. Identify the processor, memory, storage or other external resources only if shown. Follow labeled connections and determine whether they are documented for the model or merely illustrative. Write one sentence explaining each relationship. Finally record omissions and uncertainty.

For example, if the manufacturer shows a processor with a connection labeled memory interface, you can say the specified processor exposes that interface. You cannot automatically say it has a particular installed memory capacity, that the memory is removable, or that the interface is currently operating at its maximum supported rate. Those are separate facts requiring separate evidence.

### 6.4 Evidence labels used in diagrams

| Label | Interpretation in this lesson |
|---|---|
| O | Directly observed using an authorized, read-only method; e.g., a displayed system model |
| D | Supported by official documentation for the identified product or platform |
| I | Interpretation based on evidence, not directly seen or measured |
| S | Supplied example, hypothetical layout or simulated information |
| U | Unknown or not established by available evidence |

Use labels at the claim level. An O system-model string plus a D manual may support a carefully scoped inference about your machine. The manual's diagram itself does not become O just because the document was opened on your device. A generic topology is S even when it is realistic. You may label a relationship I when interpreting an observed action, but do not convert I into O without direct verification.

Example of a sanitized teaching record: `System = Lab-X (S); processor-direct RAM connection = S; actual machine topology = U.` It records the exercise without pretending to identify your computer.

## 7. Engineering trade-offs and downstream relevance

### 7.1 Integration versus modularity

Integration means bringing functions together within a physical or logical boundary. Modularity means organizing a system into components with defined interfaces that can, in some designs, be selected or replaced independently. They are not opposites in every respect: a modular system can contain an integrated processor, and an SoC itself consists of functional blocks.

| Consideration | Highly integrated design may offer | Modular design may offer | What must be checked |
|---|---|---|---|
| Physical space | Smaller component footprint and fewer separate packages | Flexible arrangements | Actual board, enclosure and required devices |
| Communication | Fewer external links for integrated functions | Separate interfaces for expansion | Which transfers occur and supported interface characteristics |
| Energy | Reduced communication overhead in suitable implementations | Ability to select parts for the workload | Actual power and thermal behavior |
| Serviceability | Fewer separately replaceable parts in some products | Replacement or expansion of supported modules | Documentation, warranty and repair constraints |
| Flexibility | Fixed set of built-in capabilities suited to the design | More choices of compatible additional components | Platform support, power and cooling |
| Cost | Fewer separate components in some designs | Reuse or staged replacement of parts | Total design, acquisition and operating costs |

None of these tendencies is a universal guarantee. Integration can add design complexity, concentrate heat or limit replacement options. Modular designs can increase physical size, interconnection requirements and compatibility work. The best choice depends on the workload and constraints. Do not infer that an SoC is always more energy-efficient than any modular system or that every desktop is upgradeable.

### 7.2 Worked engineering decisions

**Scenario A — portable inspection device.** A hypothetical application processes occasional sensor readings and must fit a small enclosure with limited energy. An integrated design may be a plausible starting point because it can combine the necessary processing and control functions. However, the engineer still needs to verify supported sensors, available memory, required storage, software compatibility and the power budget. The word SoC does not prove suitability.

**Scenario B — expandable workstation.** A hypothetical workstation may later need a supported accelerator and additional storage. A modular board with appropriate expansion provisions is a plausible candidate. The actual processor and board interfaces, power supply, cooling, enclosure and software support must be verified together. A large number of slots is not proof that all desired devices can operate simultaneously as required.

**Scenario C — compact service appliance.** A small computer could provide a network service without needing replaceable expansion cards. It may use an SoC and a companion network or I/O controller. Whether it meets the service requirements depends on resources, software, connectivity and operational evidence, not its enclosure or the number of separate chips.

These are supplied cases. They are reasoning exercises, not measured results, purchasing recommendations or product endorsements.

### 7.3 Why this matters in engineering disciplines

| Discipline | Foundational application |
|---|---|
| Software Engineering | Separate software behavior from hardware capabilities and dependencies. |
| Data Engineering | Recognize that memory, storage and device connections can affect data-movement constraints. |
| DevOps / SRE | Record platform inventory and scope before comparing environments or investigating faults. |
| Machine Learning Engineering | Distinguish CPU, integrated processing blocks and optional accelerators without assuming support or speed. |
| AI Infrastructure Engineering | Reason about accelerator connectivity, memory placement, platform support and expansion constraints. |
| Backend / Distributed Systems | Understand that service hosts have physical resource arrangements beneath software abstractions. |
| Cloud AI Engineering | Recognize that a virtual environment's reported resources need not reveal host-board topology. |
| AI Solution Architecture | Match workload needs to documented capabilities rather than marketing terms. |

In a later AI infrastructure investigation, you might ask whether a model's execution is constrained by resource capacity, device support or data movement. This lesson gives you vocabulary to ask those questions. It does not enable you to diagnose a particular bottleneck, choose a GPU, design a server or calculate bandwidth. Those require additional knowledge and evidence.

## 8. Guided learning — label, trace and explain

### 8.1 Activity 1: define the boundaries

**Objective:** Independently explain the distinction between a board, chip, controller, interface and SoC before drawing more complex diagrams.

**Tools:** Paper or a disposable text note in your private workspace.

1. Write each term in your own words without copying the vocabulary table.
2. Draw a large rectangle labeled board. Place a smaller processor-package rectangle inside it and a CPU block within the processor-package boundary.
3. Add a controller block in the processor package and a separate controller on the board. Explain why a controller can appear at either location.
4. Connect a memory block to the first controller and a hypothetical peripheral connection to the second.
5. Label the connections as conceptual interfaces; explain why a drawn interface is not necessarily a physical socket.
6. Write a sentence explaining why a chip containing firmware is not itself software.

**Expected result:** A correctly nested conceptual diagram and separate definitions. No hardware observation is required. Mark the diagram S; record your own independently produced explanation as your learning evidence. Do not claim the diagram represents your personal machine.

### 8.2 Activity 2: label the two original maps

Return to the original PC and integrated-system maps in sections 4.2 and 5.2. Copy them into your note only for the guided attempt. Label the following concepts in your own words.

| Map | Required label or relationship | Expected interpretation |
|---|---|---|
| PC | CPU package | Processing and integrated support functions in this example |
| PC | RAM | Working memory connected to the processor package |
| PC | Optional graphics/expansion | A processor-direct connection as illustrated |
| PC | Supporting chipset | Additional controller functions |
| PC | Additional I/O/storage/ports | Selected connections supplied by the chipset |
| SoC | SoC boundary | Multiple integrated system functions |
| SoC | CPU and GPU | Different processing functions |
| SoC | Memory/I/O controllers | Support interactions with resources |
| SoC | Memory, storage, external devices | Resources beyond the illustrated chip boundary |

Next answer aloud: Which map demonstrates that a memory path need not pass through a separate chipset? Which demonstrates that memory can exist outside an SoC? Why do the vertical lines in the SoC illustration not prove which internal block is directly wired to which device?

**Expected reasoning:** The PC example explicitly connects RAM to the processor. The integrated-system example places memory outside the chip. A functional drawing groups relationships without showing exact internal wiring. Other designs may place these functions differently.

### 8.3 Activity 3: compare architecture-dependent paths

Use the PC map to identify the conceptual route for processor access to working memory and for communication with a chipset-supported peripheral. Then use the SoC map to locate its memory controller and external memory relationship. For each route, describe what the map establishes and what remains outside its scope.

A useful answer is: "In this supplied PC model, the processor package directly connects to RAM. That supports a conceptual memory relationship; the exact timing, physical signaling, data movement and performance remain unknown." A poor answer is: "Every CPU in every computer communicates with RAM using this exact path."

Record a second architecture-dependent caveat in your own words. This helps prevent the common error of treating a diagram as a universal rule.

## 9. Practical investigation — build a documented or supplied board map

### 9.1 Objective, tools and operational boundaries

Create a functional board map based on either an official model-specific manufacturer diagram or a supplied example. This is a documentation and reasoning exercise. It does not require access to internal components. It is not the guided system-inventory lab, which takes place after lesson 11.

Use one authorized computer, an ordinary note-taking tool and optionally a public manual. A pen and paper plus the supplied case below suffice. Do not install a hardware-identification tool. If an existing system-information tool prompts for elevated privileges, cancel and use documentation or mark unknown.

Before beginning, confirm these boundaries:

- [ ] I will work with an authorized device or a supplied example.
- [ ] I will not open a laptop or disassemble any computer.
- [ ] I will not remove, replace, reseat or touch internal components.
- [ ] I will not probe electrical contacts or connect unfamiliar devices.
- [ ] I will not enter BIOS/UEFI or firmware setup, update firmware, or change settings.
- [ ] I will not install tools, change drivers or elevate privileges for this task.
- [ ] I will share only sanitized model-level information, not identifiers or complete system reports.

If you cannot work within these limits, stop and use the supplied route. No purchase, electrical experiment, fault injection or hardware modification is part of the lesson.

### 9.2 Step 1 — choose the evidence route

**Route A: documentation-based.** Choose an exact publicly documented model or your authorized device if its non-sensitive model designation is readily available. You do not need a serial number. Read a relevant official manual, specification or block diagram. Note the precise model/configuration or revision if relevant, document version if available, access date and the specific section containing the claim. Use the module's root resource register to locate introductory material; it is not a substitute for the exact device manual. Record actual sources in `learning-notes.md`, not a fabricated citation.

**Route B: supplied example.** Use the following fictional documentation excerpt. Treat every stated fact as S, not as a fact verified for a marketed product or for your device. This route satisfies the lesson's conceptual-map exercise; it does not replace later live inventory assessment.

> Teaching fixture — Board Lab-A: the processing package contains general-purpose CPU cores and a main-memory controller. The package connects to external RAM and one optional expansion interface. A companion controller connects to the processor package and supports a set of additional peripheral connections. A persistent-storage connection exists, but its controller and routing are not identified. The document does not state the installed memory, physical slot count, chipset model, accelerator configuration or board revision.

### 9.3 Step 2 — extract only supported facts

Use this filled example for the supplied route. Make your own record if using Route A.

| Claim | Evidence class | Interpretation or limitation |
|---|---|---|
| CPU cores in processing package | S | Instruction-execution function is inside the package |
| Memory controller in package | S | External RAM connects to processor package |
| Processor-direct expansion provision | S | No installed expansion card established |
| Companion controller | S | Supports additional peripheral connections |
| Persistent-storage connection exists | S | Actual controller and connection route unknown |
| Storage routing | U | Do not invent a path |
| Chipset model | U | No identifier supplied |
| Installed memory and graphics device | U | Cannot infer actual configuration |

This table distinguishes supported statements from claims the excerpt does not establish. An unknown model name does not invalidate a correct conceptual relationship. It does prevent an exact model-specific claim.

### 9.4 Step 3 — construct a map

Draw a boundary for the main board/system. Place the processing package and controller blocks. Attach memory and external connections only where the excerpt or documentation supports a relationship. If a storage device is present but its route is unknown, place it as a separate block labeled U for routing instead of drawing an unsupported line. Label the diagram as conceptual even when individual links are documented.

```text
Board Lab-A — supplied example (S)
+------------------------------------------------------+
| [Processor package: CPU + memory ctrl] <--> [RAM]    |
|       |       |                                      |
|       |       +---------> [Expansion provision]      |
|       |                                              |
| [Companion controller] <--> [Peripheral connections] |
|                                                      |
| [Storage connection]  routing = U                    |
+------------------------------------------------------+
```

This is one permissible solution. Redraw it in your own format rather than memorizing its shape. The optional expansion interface is a provision, not evidence of an installed card.

### 9.5 Step 4 — explain and verify the diagram

Compare each drawn connection to the supplied description or source material. Explain the board's function, the package's function, the controller's role, the memory relationship and one unknown. State an architecture-dependent caveat. Check that your labels do not imply that the companion controller is the only route to all resources.

If using model documentation, record what is confirmed for that exact model and what remains a conceptual interpretation. Do not extrapolate from a platform-wide maximum to an installed configuration. If a product-family diagram differs from the identified device revision, preserve the discrepancy and leave the affected claim unknown until resolved.

### 9.6 Step 5 — record evidence and limitations

Use the following template in the existing learning notes. The fields are intentionally blank.

| Record field | Your entry |
|---|---|
| Neutral device/fixture label | |
| Date and environment scope | |
| Route A or Route B | |
| Exact public model/document or supplied fixture | |
| Confirmed relationships and evidence classes | |
| Conceptual relationships and omissions | |
| Chipset or companion-controller identity / unknown | |
| Board map location in notes | |
| One architecture-dependent caveat | |
| Unresolved question and safe next action | |
| Safety and evidence-integrity result | |

**Expected outcome:** A readable functional map, traceable claims and explicit unknowns. Expected outcomes are not observations. Record only what you actually produced. An accessible manual does not prove direct inspection of the machine's internal parts.

### 9.7 Troubleshooting and recovery

| Situation | Safe action | Correct record |
|---|---|---|
| Model cannot be identified | Use supplied case rather than seeking identifiers or opening the device | Actual model/topology U |
| Manual has no block diagram | Extract only explicit documented facts, or switch to supplied case | Unspecified paths U |
| Chipset name is absent | Do not guess from processor branding | Chipset identity U |
| Two documents disagree | Check scope, revision and configuration | Preserve discrepancy until resolved |
| System view shows a virtual device | Record guest scope; do not infer host motherboard | Guest observation O; host topology U |
| A tool requests administrator access | Cancel; use public documentation or supplied case | Inspection limitation |
| Document includes sensitive details | Record only necessary sanitized model-level facts | Omit sensitive data from shared notes |

### 9.8 Guided practical deliverables

Produce the two labeled original maps, the new documentation-based or supplied board map, a short relationship explanation and an evidence/uncertainty record. Review the maps against the source descriptions. Guided completion is not independent mastery; repeat the next activity without copying this worked solution.

## 10. Independent practice and fresh reasoning tasks

Attempt these before reading the answer guidance. Use paper or your private notes. You may refer to official documentation to establish facts, but do not copy the guided diagram or answer key. All cases below are supplied fixtures (S), not actual hardware inventories.

### 10.1 Fresh map A — modular platform

A fictional desktop board uses a processor package with CPU cores and a memory controller. RAM is connected to that package. A supported storage interface is processor-direct. A companion chipset connects to the processor package and provides two groups of peripheral connections. An optional graphics interface exists, but the description does not state whether it is processor-direct or chipset-provided.

Draw a new map. Label the board boundary, CPU, memory controller, RAM, processor-direct storage and supporting chipset. Mark the optional graphics interface route U. Explain four relationships and one limitation. Describe why this case contradicts the claim that every storage connection uses the chipset.

### 10.2 Fresh map B — integrated platform

A fictional compact system has one SoC incorporating CPU cores, a GPU and memory/I/O controller functions. A separate RAM package connects to the SoC through its memory interface, and a persistent-storage device is present. A separate companion controller connects to the SoC and handles selected sensor and peripheral interactions. The available description does not establish how the storage connects internally.

Draw a fresh conceptual map with the SoC and external resource boundaries. Mark storage routing U. Explain why the SoC is not the entire computer, why a companion controller can coexist with it and why memory is not necessarily on the same die. Give one caveat about applying this map to another system.

### 10.3 Independent comparison

For each case, identify a plausible engineering trade-off and an additional fact required before selecting the design for a workload.

| Case | Question |
|---|---|
| Compact battery-powered sensor | What might integration help with, and what still needs verification? |
| Workstation with future accelerator needs | What advantage might modularity offer, and what still needs verification? |
| Two machines with the same CPU name | Why might their board connectivity and installed resources differ? |
| Virtual server with a reported network device | Why does the device name not prove the physical host's controller topology? |

### 10.4 Answer guidance — consult after attempting

Map A should show the CPU and memory controller within the processor-package boundary; RAM and storage linked to that package; the chipset linked to the package with peripheral connections branching from it. The graphics route must remain unknown. A line from the graphics block to the chipset or processor would be an unsupported claim unless marked purely hypothetical and excluded from the verified map.

Map B should show CPU, GPU and controller functions inside the SoC; external RAM and the companion controller outside it; sensors/peripherals associated with the companion controller; and storage separately shown with unknown routing. The exact internal connection details need not be drawn. The design integrates functions without placing every resource inside the chip.

The sensor case may favor compactness or lower interconnection overhead, but actual power budget and supported sensor interfaces must be checked. The workstation may benefit from supported expansion, but interface compatibility, power and cooling remain necessary. Identical CPU names do not establish the same board or configuration. A guest-visible network device may be virtualized and does not reveal actual host routing.

If your answer differs but remains consistent with the provided facts and caveats, explain the alternative. If your answer introduces an unsupported route, correct it and create a new case with different known and unknown links. Do not simply copy the corrected diagram and award yourself score 2.

## 11. Knowledge assessment and common misconceptions

### 11.1 Knowledge check — answer without notes first

1. What is a PCB, and why is not every PCB a motherboard?
2. How does a motherboard differ from a CPU?
3. Distinguish a die, a package and a board at introductory depth.
4. What is a controller? Give one integrated and one separate example.
5. What is an interface? Why is it not always a visible connector?
6. What function does a chipset serve in a representative modern PC?
7. Why is a separate chipset not necessarily involved in every RAM access?
8. Define an SoC and name three functions it may integrate.
9. Does an SoC guarantee all RAM and persistent storage are on the same die? Explain.
10. Can a device have a board, an SoC and a separate companion controller simultaneously?
11. What is the difference between a functional map and a physical layout?
12. Does a documented expansion provision prove a compatible accelerator is installed?
13. Give one potential benefit and one limitation of integration, with appropriate qualifications.
14. A manual does not identify the chipset or storage routing. What should you record, and what should you avoid doing?
15. Why is a diagram from documentation not direct observation of internal data transfers? Which later module owns bus and boot mechanisms?

### 11.2 Answer guidance

| No. | Essential answer elements |
|---:|---|
| 1 | PCB supports electronic components and conductive connections; a motherboard is the principal system board, whereas other PCBs can serve different roles. |
| 2 | Board provides physical support and interconnections; CPU executes general-purpose instructions. |
| 3 | Die contains semiconductor circuits; package connects/protects die(s); board supports and interconnects packages and components. |
| 4 | Functional block managing interactions; integrated memory controller and separate I/O controller are valid examples. |
| 5 | Defined interaction boundary with requirements; it may exist internally without a user-accessible connector. |
| 6 | Supporting controller functions, such as additional I/O or storage connections; specific scope depends on platform. |
| 7 | The memory controller may be integrated into the processor and connect directly to RAM. |
| 8 | Multiple system functions integrated into a chip; examples include CPU, GPU and memory/I/O controller functions. |
| 9 | No; external memory and storage can remain separate. |
| 10 | Yes; they describe different scopes and functions. |
| 11 | Functional map depicts roles and connections at a chosen level; layout depicts physical placement. Neither automatically proves measured performance. |
| 12 | No; support, installation and compatibility are separate claims. |
| 13 | Compactness or reduced external communication overhead may help; replaceability or design flexibility may be limited. Actual results depend on implementation. |
| 14 | Mark the relevant details U, document the gap or switch to a supplied example; no disassembly, settings changes or privilege escalation. |
| 15 | Documentation supports model-level claims, not directly observed transfers. Module 07 covers motherboard, bus, device and boot mechanisms. |

These questions are formative. Correct answers help identify understanding gaps; no new numerical pass threshold is imposed. Use fresh examples and explanations to remediate errors before independent mastery verification.

### 11.3 Misconception correction matrix

| Misconception | Correction |
|---|---|
| The motherboard is the CPU. | The board provides integration; the CPU executes instructions. |
| The chipset means the entire motherboard. | It describes supporting controller functions or components. |
| All RAM traffic passes through the chipset. | Many modern platforms use an integrated processor memory controller. |
| A controller is always a separate chip. | It can be a functional block integrated within another chip. |
| A device driver and a hardware controller are the same. | A driver is software; a hardware controller implements control functions. |
| Every SoC contains all the device's RAM and storage. | External resources are possible and common in many designs. |
| SoCs never use companion chips. | Integrated functions can coexist with external controllers. |
| An expansion slot guarantees compatibility. | Physical, interface, platform, power and software support matter. |
| A functional block diagram proves exact wiring and speed. | It describes selected relationships; exact implementation and measured performance require more evidence. |
| An integrated design is always better. | Trade-offs depend on workload, implementation and constraints. |
| Missing documentation means the part is absent. | Missing evidence means the claim remains unknown unless absence is established. |
| Hardware identification requires opening the computer. | Public documentation and read-only inspection may suffice; this lesson prohibits disassembly. |

## 12. Mastery verification, learning notes and handoff

### 12.1 Original depth and ownership policy

| Depth | Requirement for this lesson |
|---|---|
| M — core mastery | Distinguish motherboard, chipset, SoC and CPU; draw and explain two conceptual maps with one correct architecture-dependent caveat. |
| A — awareness | Recognize controller and expansion terms. |
| D — deferred | Actual bus signaling, power regulation and boot mechanisms. |

The original study process also requires defining board, chip, controller, interface and SoC; labeling both illustrative diagrams; explaining why topology varies; and drawing a generic board map from a public manufacturer block diagram or supplied example. Complete those activities as evidence for the core mastery decision. The independent maps in section 10 are fresh variations of the original models, not additional curriculum files.

### 12.2 Independent mastery checklist

- [ ] I can distinguish motherboard, chipset, SoC and CPU using my own words and examples.
- [ ] I can define board, chip, controller and interface and identify their boundaries.
- [ ] I can draw and explain the representative PC map independently.
- [ ] I can draw and explain the representative SoC map independently.
- [ ] I can state at least one correct architecture-dependent caveat without prompting.
- [ ] I completed the safe documentation-based or supplied map activity and labeled confirmed, conceptual and unknown details correctly.
- [ ] I understand the conditional trade-offs between integration and modularity.
- [ ] I can recognize controller and expansion terms without claiming detailed bus mastery.
- [ ] I have recorded actual evidence, source details where used, uncertainties and deferred-depth triggers.
- [ ] I met the safety and evidence-integrity requirements.

Use the established 0/1/2 convention: 0 = cannot explain or do, 1 = can follow guided steps, 2 = can independently perform and explain. Verify the core requirements at score 2. Safety and evidence integrity remain mandatory separate gates. The checklist is unfilled because your learning outcomes have not yet been assessed.

| Competency | Score (0/1/2) | Evidence location | Gap / retest date |
|---|---|---|---|
| Four core distinctions | | | |
| PC conceptual map and explanation | | | |
| SoC conceptual map and explanation | | | |
| Architecture-dependent caveat | | | |
| Safe map and evidence classification | | | |
| Safety and integrity (pass/fail, not averaged) | | | |

If you are blocked, record the failed task, what you expected, what you actually produced, why the difference matters and the smallest safe remediation step. Revisit the relevant section and independently draw a different valid example. Do not progress solely because you read every paragraph. If live hardware topology cannot be established, use the supplied case for this lesson and keep the actual-device claims unknown; do not report live inspection as completed.

### 12.3 Record in `learning-notes.md`

Use the existing lesson 05 entry and the canonical 13-field template. Record your definitions, two maps, safe investigation, source/version details for externally checkable claims, a misconception or fresh check, independent result and self-score. If a detail remains unknown, keep it visible. Reuse the map later when appropriate, but verify any device-specific fact before applying it to a different system or configuration.

### 12.4 Deferred-depth and revisit map

| Later owner | Reuse from this lesson | Depth reserved for later |
|---|---|---|
| Lesson 06 in this module | CPU/GPU/RAM/storage and controller relationships | Resource roles and safe inventory interpretation |
| Lesson 07 in this module | Physical interface and expansion vocabulary | Peripheral roles, ports and connector capabilities |
| Module 04 — CPU Organization and Instruction Execution | Processing-package boundary | Instruction execution and processor organization |
| Module 05 — Memory Architecture and Hierarchy | Integrated memory-control intuition | Memory hierarchy, locality and cache mechanisms |
| Module 06 — Storage Devices and Data Persistence | Persistent resource connectivity | Storage mechanisms and I/O |
| Module 07 — Motherboard, Buses, Devices and System Boot | Board/SoC maps and controller placement | Detailed bus behavior, PCIe topology, interrupts, device interaction and boot mechanisms |
| Module 16 — GPU and AI Accelerator Architecture | Integrated or separate processing blocks | Accelerator architecture and memory relationships |
| Module 17 — System Performance Measurement and Troubleshooting | Conceptual resource paths and uncertainty | Measured bottlenecks, baselines and safe troubleshooting |

### 12.5 Learning summary and next action

The motherboard is the system's principal physical integration board. A CPU provides instruction execution. A chipset supplies supporting controller functions; these functions can be distributed differently depending on architecture. An SoC integrates multiple system functions but can still rely on external memory, storage and companion controllers. A conceptual map is useful only when its boundary, assumptions and evidence are clear. Modularity and integration are design choices with conditional trade-offs, not a ranking of computers.

After independently meeting this lesson's mastery criteria, continue to `06-cpu-gpu-ram-storage-and-network-adapters-overview.md`. That lesson explains the resources that perform computation, hold active information, retain saved information and support communication. Do not advance to hardware modification or detailed bus/boot study now.
