# 04 — Desktop, Laptop, Server, Mobile and Embedded Systems

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C01-Computing and Digital Foundations/`  
**Module:** `01-Computer-Systems-and-Digital-Literacy/`  
**File:** `04-desktop-laptop-server-mobile-and-embedded-systems.md`  
**Version:** 1.0 | Beginner | Session B | Core mastery (M)

## 1. Introduction, prerequisites and learning objectives

A student edits a document on a laptop. A company receives website requests on a server. A phone processes camera images. A temperature logger collects measurements inside a battery-powered device. They look different, but each is a computing system: represented information enters, instructions operate on it, and the system produces an outcome. Information may also be retained for later use.

Why do these machines have different designs? The answer is not simply that one is faster than another. Engineers build and select systems for particular jobs, operating environments and constraints. A computer that works well for an office worker may be inconvenient inside a portable sensor. A computer capable of answering a request may still be unsuitable for a service that must remain accessible around the clock.

This lesson teaches you how to reason about system categories rather than memorize a ranking of machines. It prepares you to investigate a device in the module's labs, understand the component and board arrangements introduced next, and eventually make evidence-based infrastructure decisions.

### 1.1 Entry readiness

Complete the Stage 0 overview gate and lessons 01–03 first.

| Prerequisite | Check your understanding |
|---|---|
| Lesson 01: computation | Explain a problem, input, procedure, program and output using a familiar task. |
| Lesson 02: information flow | Distinguish input, processing, output, working memory and persistent storage. |
| Lesson 03: classifications | Distinguish hardware, software, firmware and data; explain why firmware is software. |
| Overview: safety and evidence | Describe an authorized workspace and distinguish observed results from inferred or supplied information. |

Try answering without notes. If you cannot explain a concept, review the corresponding earlier lesson and repeat the check. You need only ordinary arithmetic, a note-taking tool and the ability to draw a simple diagram. No programming, hardware purchase, GPU, installation, server account, electrical tools or administrator access is required.

### 1.2 Observable learning objectives

After this lesson, independently:

1. Identify desktop, laptop, server, mobile and embedded systems, giving one example of each.
2. Explain the shared computing principles and typical design priorities of the five categories.
3. Describe a workload and compare systems using at least two meaningful criteria per category, rather than brand or appearance.
4. Draw a likely input/output path for each example and distinguish verified facts from conceptual assumptions.
5. Explain why a server describes a service-providing role as well as a commercial hardware category, including a laptop serving a website and a virtual server.
6. Complete the original five-scenario comparison matrix, selecting a plausible category with two reasons and one alternative for each workload.
7. Explain introductory AI system placement trade-offs and document uncertainty without claiming measured performance, reliability or compatibility.

**Depth contract:** M means independent explanation and comparison at the functional level. You will not size production servers, configure networks, benchmark hardware, implement embedded firmware, purchase a computer, or train a model. Detailed resource architecture and measurements belong to later modules.

## 2. A framework for understanding computing systems

### 2.1 One computing principle, different implementations

The system categories in this lesson are useful labels, not separate laws of computation. Return to the IPOS model:

```text
Information source --> input --> processing --> output --> recipient
                                      ^  |
                                      |  v
                                  active state
                                      ^  |
                                      |  v
                            retained information (if needed)
```

The blocks are functional roles. They need not be separate physical components, and the arrows do not describe wiring. Some systems have no user-facing screen. Some use limited internal memory rather than a general-purpose disk. Some exchange information with many remote systems. A device may combine input and output in one interface.

For example, an office desktop accepts typed text, processes it with an editor and displays a document. An embedded logger accepts a sensor reading, processes it using a control program and records the value. Both are computations, although their inputs, outputs, power sources and interfaces differ.

At this stage, use the following resource vocabulary:

| Resource | Functional role | Why its arrangement may differ |
|---|---|---|
| CPU (central processing unit) | Carries out general-purpose program instructions | A large workstation and a tiny controller have different processing requirements. |
| GPU (graphics processing unit) | Performs graphics and suitable parallel computations | Some machines use integrated graphics, some dedicated accelerators, and some need neither for their tasks. |
| RAM (random-access memory) | Holds working information, typically temporarily | More simultaneous tasks or larger active data can require more memory. |
| Persistent storage | Retains saved programs or information | A logger may store small readings; a data service may store large collections. |
| Network interface | Communicates with other systems | An offline editor need not communicate; a remote service normally needs a communication path. |
| Power and cooling | Supply usable electrical energy and manage heat | Portable systems balance size, energy and heat; fixed systems may have more space for cooling. |

Not every example exposes every resource separately. Do not infer its arrangement merely from the device category. Lessons 05–07 introduce components and interfaces more explicitly.

### 2.2 Three different questions: form, workload and role

**Form factor** describes physical design, such as a laptop enclosure, a desktop tower, a small board or equipment fitted into a rack. A rack is a frame used to mount compatible equipment. These descriptions help with physical fit, transport, power and maintenance. They do not determine what programs can run.

A **workload** is the work a computing system is expected to perform: editing a file, responding to requests, processing photographs, collecting measurements or running numerical experiments. Include the amount of work, who needs the result, the operating conditions and how often it is required.

A **role** describes what the system does in a particular relationship. A client requests a service; a server provides a service. A machine may act in both roles, depending on the task. A phone requesting a webpage acts as a client, even if its processor is powerful. A laptop providing a development website can take the server role, even if its enclosure is not sold as a server.

Consider a laptop used by an engineer:

| Dimension | Example description |
|---|---|
| Form | Portable computer with integrated display and keyboard |
| Workload | Edit files, run a local demonstration and view its output |
| Role during editing | Personal interactive computing system |
| Role during the demonstration | May provide a service to a client program on the same machine |
| Physical resources | Depend on its exact configuration, not the role name |

The machine does not physically become different when a program changes its role.

### 2.3 Constraints and engineering criteria

A **constraint** is a limit that a solution must respect. A requirement can describe a mandatory capability or a desirable preference. A trade-off occurs when improving one characteristic may worsen another or require extra resources. A preference cannot cancel a failed mandatory requirement.

| Criterion | Beginner meaning | Question to ask before selecting a category |
|---|---|---|
| Workload and compatibility | Work required and whether supported software can run | Does this system support the task and the needed input/output interfaces? |
| Portability | Ease of moving and using a device away from a fixed desk | Must a person carry and operate it throughout the day? |
| Compute and memory | Processing capability and space for active information | Is there evidence that the resources are sufficient for the actual task? |
| Persistent storage | Space and facilities for saved information | What must survive closing an application or normal shutdown? |
| Power and energy | Rate of energy use and energy consumed over time | Is external power available, or must operation fit a battery budget? |
| Thermal constraints | Limits on heat and acceptable operating conditions | Can the system sustain the workload under its intended conditions? |
| Connectivity | Ability to communicate with other devices or services | Must it work offline, or is a network required? |
| Concurrency | Ability to make progress on multiple ongoing tasks | Will one person use it, or will many requests need handling? |
| Availability | Ability of a service to be accessible when required | What happens during maintenance, power loss or a connection failure? |
| Serviceability and expansion | Ability to maintain, repair or extend supported resources | Are parts accessible and replaceable, and what does documentation confirm? |
| Cost and isolation | Resources spent and boundaries between workloads | Does the operating arrangement fit the budget and prevent unwanted interference? |

Power is commonly expressed in watts; energy can be expressed in watt-hours. A device using electrical power produces heat that must be managed. Battery duration depends on usable energy and actual consumption, which varies with workload and configuration. These distinctions are sufficient here; electrical measurements, thermal design and system profiling are deferred.

**Important:** These criteria are questions for investigation, not measured properties of any category. A desktop is not automatically faster than a laptop; a server is not automatically available at all times; a small device is not necessarily energy-efficient for every workload. Real evidence depends on exact hardware, software, workload and environment.

## 3. The five system categories — at a glance

The following comparison preserves the module roadmap's original design priorities. Interpret each row as a typical tendency, not a guarantee.

| System | Typical design priorities | Example task | Trade-off to investigate |
|---|---|---|---|
| Desktop | Local interactive use, cooling, expansion (varies by model) | Development or editing | Portability versus upgrade options |
| Laptop | Integrated screen/battery, portability | Mobile development | Power/thermal limits, repairability |
| Server | Providing services; some prioritize concurrency, uptime and management | Hosting an API or database | Cost, availability, resource isolation |
| Mobile | Battery life, compact integration, sensors | Mobile app, on-device inference | Energy and memory constraints |
| Embedded | Part of a device, focused task or control function | Sensor/controller | Fixed resources, specialized interfaces |

A desktop and laptop are usually described by physical usage and design. Mobile devices emphasize portability in a handheld or similarly compact context. Embedded describes integration into a larger device and its focused function. Server is distinctive because it describes a service role and also a hardware market category. The five descriptions can overlap. For this lesson, treat phones and tablets as the mobile category even though laptops are portable computers in the broader sense.

## 4. Desktop computers

### 4.1 Definition and purpose

A desktop computer is designed primarily for use in a relatively fixed location, typically at a desk. A tower connected to a monitor, an all-in-one computer with a built-in display and a compact desktop box are examples. The monitor is an output device, not necessarily the entire computer. An all-in-one may incorporate the computer inside the display enclosure.

A **workstation** is often a personal computing system intended for technical or professional tasks. Workstations can be desktop or portable systems. The word may also describe a user's computer in a networked environment. A workstation label by itself does not prove a particular CPU, memory capacity or GPU.

### 4.2 How a desktop performs a workload

Consider local document editing. The user types characters and the editor processes them. The operating system provides facilities for using memory, display and storage. The document is shown on a screen. On saving, the application requests retention of the document in persistent storage. When network features are used, information may also be exchanged with external systems.

```text
Keyboard / mouse --> editor and computing resources --> monitor
                              ^   |
                              |   v
                         working memory
                              ^   |
                              |   v
                        saved document

                 optional communication with a network
```

This is a task model, not the physical motherboard topology. A desktop may have a discrete GPU, integrated graphics or a configuration without a local display. Do not assume a particular layout from the picture of a case.

### 4.3 Design priorities and constraints

A fixed location can accommodate a separate display, keyboard, power supply and larger enclosure. Some desktops offer more room for cooling and supported replacement or expansion components than smaller portable designs. Other desktops are compact or tightly integrated, with little expansion. Replaceability must be verified against the model manual and applicable service restrictions.

A desktop generally relies on an external power supply. A fixed installation might have suitable backup power, but the enclosure does not establish that capability. Portability is usually less convenient than for an integrated laptop.

| Design consideration | Example benefit | Limitation or evidence needed |
|---|---|---|
| Fixed desk | Comfortable arrangement of input and display devices | Needs desk space and an appropriate power source. |
| Cooling space | May support sustained workloads | Actual cooling design, ambient conditions and measured results matter. |
| Expansion | Some designs support additional memory, storage or cards | Verify model support and physical compatibility; never assume. |
| Local execution | Work may continue without a remote service | Some applications require network access or remote resources. |

### 4.4 Engineering applications

A desktop may support software development, data exploration, test automation, graphics work or small ML experiments. The appropriate workload depends on the installed resources and software. A simple document editor does not require a specialized AI accelerator. A desktop might outperform a particular server on a specific task, especially if the machines differ in resources and software. No universal comparison follows from the labels.

**Check yourself:** Give two reasons a fixed-location office might choose a desktop and one condition that would instead favor a laptop. Explain why a tiny desktop may have fewer upgrade possibilities than a larger workstation.

## 5. Laptop computers

### 5.1 Definition and purpose

A laptop (or notebook computer) is a portable personal computer that typically integrates the display, keyboard, pointing device, rechargeable battery and computing hardware into one transportable unit. Its design lets a person work across locations. A laptop can still be used at a fixed desk, with external peripherals where supported.

Like a desktop, a laptop executes software, holds active information and retains files. It is not a fundamentally different computation model. The engineering difference is how resources are arranged and constrained by portability, energy, cooling and size.

### 5.2 How a laptop performs a workload

For a learner editing an assignment on battery power, the inputs include keystrokes and pointing actions. The editor processes the inputs using the laptop's computing resources, the display shows text and the application saves the note when requested. The battery supplies energy through the device's power system; a charger may supply external power when connected.

```text
Built-in keyboard / pointing device --> application --> built-in display
                                           ^   |
                                           |   v
                                         RAM / files

        Battery or supported external power --> computing system
        Optional external peripherals and network connection
```

Power arrows and information arrows represent different relationships. A battery is not a source of application data. The physical display and storage may be integrated, but their functional roles remain distinct.

### 5.3 Portability, energy and sustained work

A portable design must balance battery capacity, device mass, heat, computing resources and available physical space. Workloads differ: editing a note, rendering video and executing numerical computations can impose different demands. Battery life cannot be inferred from the word laptop. Power management may alter how resources operate, but details are model- and software-dependent.

A system that handles short bursts of computation may behave differently during prolonged work. Compact cooling arrangements can restrict sustained performance, although a specific high-performance laptop may sustain more work than a particular desktop. Do not test this by deliberately stressing your machine. System performance investigation belongs to module 17.

Repairability is also model-dependent. Some laptops allow memory or storage replacement; others use highly integrated components. The absence of a visible external slot does not prove which internal arrangement is present. Consult documentation rather than opening the machine.

### 5.4 Engineering applications and trade-offs

Laptops are useful for portable development, learning, meetings, demonstrations and remote access to approved engineering environments. Local computations use local resources. When a laptop accesses an approved remote execution environment, some computation may occur elsewhere. The laptop still handles its own user interface and communication. This concept is expanded in lesson 10.

| Criterion | Why a laptop may be suitable | What to verify |
|---|---|---|
| Mobility | Integrated display and input support work across locations | Weight, battery condition and required accessories for the actual use case. |
| Offline work | Local editing can continue when connectivity is unavailable | Software and files must actually be available offline. |
| Sustained compute | Some models support demanding development tasks | Supported resources, workload and measured behavior; do not infer speed. |
| Maintenance | Compact integration reduces separate equipment | Repair and expansion options vary by model. |

**Check yourself:** A student edits documents during travel and occasionally uses a remote compute service. Which operations must run locally? Which might run remotely? Why does remote execution not eliminate the need for a working local system?

## 6. Server computers and service roles

### 6.1 Start with the service, not the enclosure

A server provides a service to a client. A service is a capability offered through an interface, such as retrieving a document, accepting a request or providing access to a database. An application programming interface (API) is an interface through which software requests operations. You do not need to implement an API in this lesson.

The word server has related uses:

- **Server software:** A program that provides a service, such as software that accepts requests for webpages.
- **Server hardware:** A physical machine intended to host service workloads, often designed with sustained operation, management and shared resource needs in mind.
- **Virtual server:** A service-providing computing environment represented in software and using underlying physical resources. One example is a virtual machine running server software.

The term is used in context. When someone says a server is slow, ask whether they mean the application, virtual environment, physical host or complete service. You cannot identify the bottleneck without more evidence.

### 6.2 How a service request is processed

A client application submits a request. The server application receives it, performs the relevant work and returns a response. A request may require access to stored information. An error response is also a possible result. This is a simplified request/response interaction, not a guarantee about network protocols or delivery.

```text
CLIENT SYSTEM                                  SERVER SYSTEM

User --> client application -- request -----> server application
            ^                                      |      ^
            |                                      v      |
            +-------------- response --------- processing / data
                                                       |
                                              retained state (if needed)
```

The requesting application might run on a phone, laptop, desktop or another server. The serving application might run on a physical server, a desktop, a laptop or a virtual machine. Neither participant must have a dedicated local display for this interaction.

If a browser requests a page, the server may return existing content or generate a response. The browser then performs its own local processing to present it. Do not conclude that everything runs remotely just because the page uses a server.

### 6.3 The same computer can be client and server

Imagine a laptop running a small development service and a browser that requests its output on the same machine. The laptop is still a laptop by physical form. The service program acts as a server and the browser acts as a client. This is a conceptual example only; no service deployment or network configuration is needed.

```text
One physical laptop
+------------------------------------------------+
| Browser (client) <-- response -- Service app   |
|                 -- request  --> (server)       |
|       Both use underlying CPU, RAM, storage    |
+------------------------------------------------+
```

The two software roles do not require two separate physical machines. Likewise, multiple server software instances can share a physical machine, and an application service may depend on more than one machine. Detailed communication rules belong to lesson 10 and module 13.

### 6.4 Physical and virtual server examples

A rack-mounted machine in an organization's equipment room may be a dedicated hardware server. Some servers use tower or other enclosures. A virtual machine (VM) is a software-defined computing environment that uses resources made available by a physical host. A guest VM can run server software; the physical host supplies underlying resources. Virtual resources are not automatically equal to the host's entire capacity.

```text
Physical host (hardware)
+----------------------------------------------------+
| Shared underlying compute, memory, storage, network |
|                                                    |
|  Virtual environment A     Virtual environment B   |
|  +-------------------+     +--------------------+  |
|  | Server software   |     | Other workload     |  |
|  +-------------------+     +--------------------+  |
+----------------------------------------------------+
```

This drawing introduces only the host/guest boundary. It does not assert perfect isolation or a specific method of allocating resources. Virtualization, containers and cloud infrastructure are studied in module 15.

### 6.5 Why continuous services have different design priorities

Consider a shared application that must be accessible during the day and night. The service has requirements beyond merely being able to run the program:

- **Concurrency:** Requests may overlap. Resource needs depend on the number and nature of requests, not just the existence of multiple users.
- **Availability:** The service needs to be accessible when intended. Power, network, software, maintenance and recovery arrangements all matter.
- **Manageability:** Operators need authorized ways to inspect and maintain the service. Some commercial servers provide additional management features; these are not universal.
- **Resource isolation:** Workloads should have appropriate boundaries so that one does not improperly access or disrupt another. Sharing physical resources can introduce contention (competition for a resource).
- **Cost:** Equipment or rented compute, electricity, cooling, connectivity and operating effort matter. The correct cost comparison depends on the actual deployment.

Some enterprise hardware supports redundant components or special reliability features. Redundancy means having additional resources intended to maintain a function if one component is unavailable. Such features can help address some failure scenarios but cannot guarantee that the entire application remains accessible. Do not infer reliability, uptime or security from a product name.

A 24-hour requirement expresses a desired operating window, not a measured service result. A successful request now does not establish availability tomorrow. A machine can be capable of running server software yet fail the complete service requirements because of an unsuitable operating environment.

### 6.6 Server misconceptions and engineering relevance

| Incorrect assumption | Better engineering reasoning |
|---|---|
| Every server is a large rack computer. | Server describes a service role; hardware comes in multiple forms. |
| Servers always have GPUs. | Accelerator needs depend on workload and supported software; many services do not need one. |
| A server is always faster than a desktop. | Compare specific configurations and tasks using actual evidence. |
| Server hardware guarantees continuous availability. | Service behavior depends on the wider operating system, software, power, network and recovery arrangements. |
| A virtual server has all host resources. | Guest-visible or allocated resources can differ from the physical host. |

Servers provide important foundations for backend applications, shared data pipelines, DevOps, ML serving and distributed systems. At this stage, understand the role and constraints; do not expose a development service to a network or install server software.

**Check yourself:** Explain why a laptop providing a webpage is acting as a server, and why a physical machine sold as a server is not necessarily providing a working service at every moment.

## 7. Mobile computing systems

### 7.1 Definition and purpose

In this roadmap, mobile refers primarily to handheld computing devices such as smartphones and tablets. They are programmable systems that integrate computing resources, display and input interfaces, and generally a rechargeable battery. Many include sensors, wireless communication and compact processing hardware.

A **sensor** measures or responds to a physical condition, such as light, motion or temperature, and supplies a signal or represented measurement. A camera captures visual information; a touch-sensitive display receives input and presents output. A mobile device may also support microphone input and speaker output. Specific capabilities depend on the model and application permissions.

### 7.2 Worked mechanism: mobile camera application

```text
Light / scene --> camera sensor --> image processing --> preview display
                                          |
                                          v
                                saved image (if requested)
                                          |
                              optional sharing via network
```

The user may touch a control to request a photograph. The device captures a representation of the scene and applies processing to produce a visible image. A saved image can be retrieved later. The camera pipeline may involve specialized hardware and software; the diagram is a functional explanation, not a verified description of a specific phone.

A mobile app may process images locally, send them to an authorized service, or combine both approaches. The existence of a camera or a network connection does not prove where the processing occurred. Avoid sharing personal photographs or enabling new permissions for this exercise.

### 7.3 Design priorities and trade-offs

Compact integration helps mobile devices remain portable, but their battery, cooling, physical interfaces and memory capacity must serve the device's intended workloads. Operating systems and applications may manage resources or limit background work to support the user experience. Exact behavior depends on the platform. Mobile sensors can support context-aware applications without separate peripherals, but sensor access and correctness need appropriate authorization and validation.

| Criterion | Potential benefit | Constraint to investigate |
|---|---|---|
| Handheld interaction | Touch input and compact output interface | Screen size, accessibility and available controls. |
| Battery operation | Work without a continuous external power connection | Energy demand, battery condition and charging availability. |
| Integrated sensors | Camera and motion-related inputs where present | Permissions, supported features and measurement limitations. |
| Connectivity | Wireless access to services where available | Network coverage, delays and data-handling boundaries. |
| Local processing | Some tasks can run near the user's input | Available memory, software support and model complexity. |

A mobile device is not inherently slow or fast. A recent phone might outperform an older computer for a specific supported operation, while another task may exceed its memory or software capabilities. A supported mobile camera workflow cannot establish fitness for an unrelated workload.

### 7.4 AI applications at introductory depth

An AI model is a computational representation used to produce predictions or other outputs from inputs. **Training** is the process of adjusting a model using data and a learning procedure. **Inference** is the use of a trained model to produce an output for a new input. Some mobile systems can perform inference on-device, such as identifying a category of object in a camera frame, using available processing resources and compatible software.

On-device processing can reduce the need to send that particular input across a network. It does not guarantee privacy: other application features may send data, or data may remain accessible on the device. Nor does it guarantee faster response, lower cost or equivalent output quality. These depend on the complete implementation and workload.

**Check yourself:** Explain why a phone may be appropriate for a camera application rather than a desktop. Identify two factors that must be verified before asserting it can perform a particular AI task locally.

## 8. Embedded computing systems

### 8.1 Definition and purpose

An embedded computing system is integrated into a larger device or product to perform a focused function or set of functions. Examples include an appliance controller, a temperature logger, a machine-control module or a monitoring sensor. The computer may not have a general-purpose user interface. It exists primarily to support the product's intended behavior.

Embedded does not mean incapable of running complex software. Some embedded systems use small controllers running specialized firmware; others use more capable processors and a general-purpose operating system. A **microcontroller** is a type of integrated circuit that typically combines a processing unit with memory and device interfaces for control-oriented tasks. You do not need to study its electronics or program one now.

### 8.2 Worked mechanism: battery-powered temperature logger

Imagine a supplied design in which a logger periodically reads a temperature sensor and retains the result for later inspection. It has a power source, processing hardware and a suitable way to save readings. It might have a display, but one is not required.

```text
Physical temperature --> sensor --> controller / program
                                           |
                                           v
                                  stored reading + time
                                           |
                           optional display / authorized transfer

                 battery --> supplies power to the system
```

In this illustrative model, the program obtains a measurement, applies the required interpretation and records it. It may wait between measurements to conserve energy, depending on the implementation. If timestamps are needed, an appropriate time source must be available. No actual sensor has been measured in this lesson.

The input is the measurement, not the battery. The retained record is an output of processing and later becomes an input when a user or another system reads it. This is the same IPOS reasoning used in lessons 01–02, now in a system with a narrow workload.

### 8.3 Logging versus controlling

A logger observes and records. A controller may also issue a command to an **actuator**, a device that produces a physical action, such as moving a valve or operating a motor. The physical action can affect future sensor measurements. This creates a feedback relationship.

```text
Environment --> sensor --> controller --> actuator --> environment
```

This is awareness only, not an instruction to modify any real equipment. Do not interact with vehicle, medical, industrial or household control mechanisms for practice. Embedded systems can have safety and timing requirements that require specialist engineering.

### 8.4 Constraints and engineering decisions

A focused system may be designed to use relatively limited resources, occupy a small space and operate within a particular power budget. Its interfaces might be selected for specific sensors or control equipment rather than a standard desktop monitor and keyboard. If the design requires a response by a particular deadline, the engineer must consider timing behavior; the term real-time concerns meeting required timing constraints, not simply being fast. Not every embedded system is real-time or battery-powered.

| Criterion | Why it matters for a logger | Evidence needed for a real design |
|---|---|---|
| Energy | A battery-powered unit must remain functional between charging or replacement | Expected operating time, measured consumption and usable energy. |
| Storage | Measurements need retention until retrieval | Reading size, logging frequency and retention requirement. |
| Interface | The controller must receive valid sensor information | Compatible hardware and documented communication behavior. |
| Timing | Readings may need to occur at specified intervals | Required timing tolerance and verified behavior. |
| Serviceability | The device may be difficult to reach after installation | Supported maintenance procedures and recovery arrangements. |

A general-purpose computer could perform a logging task, but it may not fit the enclosure, power or interface requirements. Conversely, a small embedded controller might not support a large data analysis task. Workload fit, rather than size alone, drives selection.

### 8.5 Engineering applications

Embedded systems support measurement, automation, device monitoring and some edge AI applications. **Edge computing** broadly places computation near the source of data or action rather than requiring all work to occur in a distant data center. An edge device may use embedded hardware, a phone or a more general-purpose machine. These categories are not synonyms. An embedded system does not require AI, network connectivity or a cloud account.

**Check yourself:** Draw an input/output path for a temperature logger. Explain why its focused job and battery constraint may favor embedded design over a laptop, and why it does not necessarily require a general-purpose display.

## 9. Compare systems by workload, not by appearance

### 9.1 A repeatable selection method

When asked which type of computer is best, first ask what it must do. The following method is an introductory engineering reasoning tool, not a procurement process.

1. Define the task and required output. Do not begin with a product name.
2. Describe the environment: fixed desk, travel, equipment room, handheld use or integration into another device.
3. Identify mandatory constraints and preferences. For example, a logger may have to operate on battery power, while a student may prefer a lightweight device.
4. Identify a plausible category and the reasons it fits the constraints.
5. Identify a feasible alternative and the condition under which it would become preferable.
6. Record what is known, assumed and unknown. Ask what evidence would verify the choice.

A category can be a plausible starting point even if no specific machine has yet been verified. Never turn a plausible category into a claim that a particular system meets real software, safety or performance requirements.

### 9.2 Three prescribed worked comparisons

The following scenarios are supplied teaching cases (S). Their requirements are assumptions for reasoning, not observations of a real installation.

**Case A — Laptop for editing documents.** A student needs to edit an assignment in multiple locations and work with local files when connectivity is unavailable. A laptop is plausible because it integrates a display and input devices for portable interaction and can operate on battery power. A desktop is an alternative if work occurs exclusively at a fixed desk. A tablet may also be plausible if it supports the required editor, keyboard interaction and document format. Verify application compatibility and actual battery needs; do not infer these from category.

**Case B — Server for 24-hour application service.** A small organization needs a shared application that can respond to authorized requests throughout the day and night. A service-oriented deployment on a physical or virtual server is plausible because it can be arranged around shared access, management and the intended operating window. A laptop can provide the same software service during development, but its sleep settings, connection and maintenance environment may be unsuitable for continuous availability. Another alternative is a managed application service, where the provider operates some infrastructure. No arrangement is automatically available for 24 hours. Verify the service requirements, actual operating environment, recovery plan and supported workload.

**Case C — Low-power temperature logger.** A sensor must collect readings periodically and retain them in a compact battery-powered device. An embedded system is plausible because a focused design can support the required sensor interface and operate within a targeted power and size budget. A general-purpose laptop could process received measurements in a controlled environment with external power, but it may be unsuitable inside the logger's enclosure. Verify the interface, actual energy budget, sampling and retention requirements; do not equate low power with a guaranteed battery duration.

| Comparison criterion | Laptop document editor | Shared application service | Embedded logger |
|---|---|---|---|
| Primary input | User text and commands | Client requests | Sensor measurements |
| Primary output | Visible and saved document | Responses to clients | Retained measurements, optional transfer |
| Operating environment | Mobile or desk use | Shared service environment | Integrated, possibly unattended device |
| Key constraint 1 | Portability | Intended service availability | Energy budget |
| Key constraint 2 | Editor and file compatibility | Concurrent access and management | Sensor interface and size |
| Alternative | Desktop or supported tablet | Managed service or differently hosted server software | General-purpose computer in a less constrained environment |
| Missing evidence | Actual supported editor and battery condition | Real workload, service design and operational verification | Verified sensor compatibility, energy and storage needs |

These examples show why categories are neither a speed hierarchy nor mutually exclusive. A laptop can run an editor and serve an application. A desktop can receive logger readings. A server can process data from phones. A phone may perform local inference. The same hardware can satisfy multiple roles if its resources, interfaces and operating conditions support them.

### 9.3 A useful distinction: capability, suitability and verified acceptance

| Level | Meaning | Example |
|---|---|---|
| Capability | Can perform an operation in some circumstances | A laptop can run software that serves a webpage. |
| Suitability | Plausibly fits stated requirements and constraints | An appropriately operated server environment is a plausible candidate for an always-needed shared service. |
| Verified acceptance | Actual evidence meets the stated requirements | The service has been checked against defined workload, availability and recovery criteria. |

This lesson assesses the first two levels conceptually. It does not establish verified acceptance of a real production environment. Later modules teach specification checks, measurements, reliability and deployment.

## 10. Guided practice — Observe, classify, compare

### 10.1 Preparation and safety

Use your authorized private workspace, a text editor or paper and familiar devices. No additional devices are required. If you have only a laptop, observe it and use supplied examples for other categories. Internet access is optional. You do not need to connect to an unfamiliar server, change device settings or install anything.

Do not disassemble devices, connect unknown accessories, open firmware configuration, run stress tests, alter system or service settings, interact with control equipment, or access systems you lack permission to use. Stop if a tool requests elevation or if the next step is unclear. Do not include serial numbers, account names, private network addresses, credentials or unrelated personal information in shared notes.

Use the module's evidence labels consistently:

| Label | Meaning | Example in this lesson |
|---|---|---|
| O | Observed directly on an authorized system | You observed an integrated keyboard and screen. |
| D | Documented by a relevant official source | A manual for the exact device configuration lists a supported feature. |
| I | Inferred from evidence | A diagram predicts the likely role of a resource based on the task. |
| S | Supplied or simulated | The invented logger in Section 9.2 has a battery constraint. |
| U | Unknown | You cannot verify the actual storage or battery capability. |

The worked examples in this lesson are S, not measurements of your device. If your own diagram describes internal processing that you did not directly inspect, label it I or D as appropriate. Merely seeing an external enclosure cannot confirm its internal component arrangement.

### 10.2 Activity A — Five examples and their information paths

**Goal:** List one example of each category, draw its likely input/output paths, describe the workload and operating constraints, and distinguish direct observation from documentation or a supplied case.

1. Choose one authorized device you can safely observe, if available. Give it a neutral label such as `Device-A`.
2. Record a description of its form, one task and the input/output interfaces relevant to that task. External observation is enough; detailed inventory belongs to the guided lab later.
3. Choose examples for the remaining four categories. Use public documentation or the generic supplied examples in Sections 4–8. No need to acquire or access a real server or embedded device.
4. Draw five simple diagrams, one per category. Include the input, processing and output, and indicate whether storage or a network is relevant. Mark assumed paths conceptual, not verified wiring.
5. Describe at least two constraints for each example and one unknown that could matter.
6. For a documented specification, record the manufacturer, exact model/configuration, document title or version, source location and actual access date in `learning-notes.md`. If there is no precise model evidence, do not invent one. Use the existing resource register in the module README for general concepts.
7. Review all rows for category assumptions, then explain them aloud without copying the worked diagrams.

| Category | Example / neutral label | Workload | Input and output | Two constraints | Evidence class / source | Unknown |
|---|---|---|---|---|---|---|
| Desktop | | | | | | |
| Laptop | | | | | | |
| Server | | | | | | |
| Mobile | | | | | | |
| Embedded | | | | | | |

**Expected outcome:** Five defensible examples and conceptual flow sketches. Actual device information depends on your environment. If you cannot observe any system, complete the conceptual exercise using S and D; do not claim O. Live inspection requirements for the module remain pending until the practical assessments are performed on an authorized system.

### 10.3 Activity B — Observe a familiar local task

1. Open an ordinary editor that is already available on your authorized device. If no editor is available, use the supplied paper scenario instead.
2. In a new disposable note, type `System categories — practice`. Observe how the input is displayed and save the note if using an editor. Close only the practice note, reopen and check its contents.
3. Describe the device's form, the current workload, the role it played and the evidence for each. Do not infer an exact CPU or RAM specification from the successful edit.
4. Explain what would change in the workload if the same device also provided a service to another program. This is a thought exercise; do not start any service.
5. Record actual versus expected results, uncertainties and a verification step in the notebook.

Expected behavior is a successfully saved and reopened note, but the learner's actual result is unfilled. Successful retrieval supports the file-task observation, not a guarantee of power-loss durability, performance or service availability. If saving fails, check the authorized folder and filename using familiar tools; do not change permissions or elevate access.

| Field | Learner record |
|---|---|
| Date and environment | |
| Expected result | |
| Actual result and evidence class | |
| Form and current workload | |
| Possible additional service role (conceptual) | |
| Uncertainty and next safe step | |

### 10.4 Activity C — Original five-scenario decision matrix

For each of the following original scenarios, choose a plausible system category, give two distinct reasons and identify an alternative. First complete the worksheet without reading the worked guidance. All cases are illustrative; if a requirement is missing, state a reasonable assumption explicitly rather than treat it as fact.

| Scenario | Chosen category | Reason 1 | Reason 2 | Alternative and condition | Missing evidence |
|---|---|---|---|---|---|
| Student workstation | | | | | |
| Shared web application | | | | | |
| Mobile camera application | | | | | |
| Battery-powered sensor | | | | | |
| Office desktop | | | | | |

#### Worked guidance (read after attempting)

| Scenario and assumption | Plausible category | Two distinct reasons | Alternative and condition | What remains to verify |
|---|---|---|---|---|
| Student workstation; learner travels between locations | Laptop | Portable integrated interaction; battery operation for untethered work | Desktop if work occurs at one desk | Required software, resources and real battery needs |
| Shared web application; authorized clients need remote access | Server | Service-providing role; operating arrangement can be planned for shared requests and availability | Managed application service if appropriate support and boundaries are provided | Expected request volume, uptime requirement, actual operating design |
| Mobile camera application; user captures photos while moving | Mobile | Integrated camera and portable interaction; battery-powered field use | Laptop with compatible camera if the task is fixed at a desk | Camera/app support, permissions and processing location |
| Battery-powered sensor; compact periodic measurement | Embedded | Focused sensor interface; design can target limited space and energy | General-purpose computer if external power and space are available | Sensor compatibility, timing and actual energy budget |
| Office desktop; work at a fixed desk | Desktop | Fixed workstation arrangement; no need to carry the device between locations | Docked laptop if portability is also required | Application compatibility, workspace and supported peripherals |

Other choices can be correct when assumptions differ. A student workstation might be a desktop for fixed-location study; a shared application could be hosted on a laptop for a local demonstration. Do not mark an answer wrong solely because it differs from the worked example. Check whether it satisfies the declared constraints and whether the reasoning and alternative are defensible.

**Guided completion:** All five rows have a choice, two reasons and one alternative; all five category examples and flow paths are recorded; evidence is honestly classified. Guided work supports score 1 until independent performance is demonstrated.

## 11. Independent practice and knowledge assessment

### 11.1 Fresh five-scenario transfer exercise

Close the worked examples. Use the same method on the following fresh supplied cases. Match the workload, not the word used in the scenario. State two relevant criteria and an alternative for every row.

| Fresh scenario | Choice | Two reasons | Alternative and condition | Evidence still required |
|---|---|---|---|---|
| A developer works from a fixed desk with a large external display and may need supported component expansion. | | | | |
| A field engineer writes reports at several sites with intermittent internet. | | | | |
| A team needs a shared document retrieval application accessible outside office hours. | | | | |
| A visitor uses a handheld device to capture a picture and receive a local preview. | | | | |
| An appliance records the state of a sensor in a constrained enclosure. | | | | |

A defensible starting set is desktop, laptop, server, mobile and embedded, respectively. Alternatives might include a supported docked laptop for the first, a supported tablet for the second, an appropriately managed service for the third, a portable camera-equipped computer for the fourth, and a general-purpose controller where the last case's constraints permit. Explain why each alternative fits only under stated conditions. More than one choice may satisfy a workload; the evidence determines acceptance.

### 11.2 Independent role and architecture challenge

Without tracing the guided diagrams:

- Draw the flow of a request between a browser and service program on the same laptop. Label both roles, the physical machine boundary and a possible saved-data path.
- Draw a separate conceptual flow in which a phone sends a request to a remote service running in a virtual environment. Label host and guest separately. Explain why you cannot infer the physical host's resources from guest-visible specifications.
- Draw a focused sensor logger's input, processing and storage path. Label power separately from information. Explain whether a display and network are required by the stated workload.

All three are paper exercises. No server installation, connection testing or network inspection is required. The diagrams must be original, internally consistent and explained independently. Where the scenario does not specify storage, networking or hardware, indicate optional or unknown instead of inventing it.

### 11.3 Knowledge check

Answer in your own words before consulting the guidance. The check supports remediation; it does not introduce a separate numerical passing score or replace the original mastery gate.

| No. | Question |
|---:|---|
| 1 | Identify the five system categories and give one example of each. |
| 2 | Distinguish form factor, workload and service role using a laptop. |
| 3 | Why might a desktop be preferable for a fixed engineering desk? Give two conditional reasons. |
| 4 | Why is laptop battery duration not established by its category? |
| 5 | Explain why a laptop providing a webpage is a server by role. |
| 6 | Is a server necessarily a dedicated physical computer with a local monitor? Explain. |
| 7 | Name two constraints relevant to a shared service operating around the clock. |
| 8 | Why does a server hardware label not establish measured reliability or GPU availability? |
| 9 | What is the distinction between a VM and its physical host? |
| 10 | Explain two design priorities for a mobile camera application. |
| 11 | Why might an embedded logger not require a screen or a general-purpose operating system? |
| 12 | Explain the difference between a sensor and an actuator. |
| 13 | Can a desktop be faster than a server for a specific task? What evidence is needed? |
| 14 | Give one advantage and one limitation of local AI inference compared with remote inference. |
| 15 | You see an appliance with a digital display. Can you assert its internal CPU, storage and OS details? How do you record the uncertainty? |

#### Answer guidance

1. Desktop (fixed personal computer), laptop (portable notebook), server (service host or serving program), mobile (phone or tablet), embedded (focused device controller/logger).
2. Form describes its enclosure and portability, workload describes what it does, role describes its function in an interaction; the laptop can serve a client without changing form.
3. Fixed desk arrangements and potentially better expansion or cooling options, provided the particular design supports them. No universal performance claim.
4. Battery condition, available energy, workload and resource management vary.
5. Server software provides a service to a client; the physical device can still be a laptop.
6. No. It can be a program in a virtual or physical environment and need not have a dedicated display.
7. Any two defensible constraints, such as availability, shared workload demand, maintenance, power, connectivity and isolation. Explain why they matter.
8. Features and service behavior depend on configuration, implementation and measured evidence. GPUs are workload-specific, not mandatory for servers.
9. The guest is a software-defined computing environment using resources from the physical host; its reported capacity need not equal total host capacity.
10. Examples include integrated camera input, portable interaction, battery operation, memory limits and suitable application support. Explain two.
11. A focused function may use specialized software and retain readings or signal another system without local display; some embedded devices do use general-purpose OSs.
12. A sensor provides information about a condition; an actuator performs a physical action.
13. Yes. Compare the exact workload, configurations, software and verified measurements; enclosure alone cannot determine performance.
14. Local inference can reduce the need for a network round trip or transfer of input to a remote service; local compute, memory and energy can constrain supported models and quality. Other aspects vary by application.
15. No. Record the visible display as O if observed, and the unverified internals as U; consult exact-model documentation if authorized and label documented claims D.

### 11.4 Common misconceptions and correction practice

| Misconception | Correction |
|---|---|
| All five categories are mutually exclusive. | They describe partly different dimensions; a laptop may be a service host. |
| The largest computer is always the most suitable. | Fit depends on workload and constraints. |
| All desktops can be upgraded. | Expansion varies by design, model and supported parts. |
| Every laptop can handle any desktop workload. | Compatibility, power, memory and cooling differ. |
| All servers are remote. | A client and server can run on the same device. |
| All servers have accelerators and high availability. | Neither is guaranteed by the server role or hardware label. |
| Mobile devices are not real computers. | They execute programs on represented information and have computing resources. |
| Embedded devices never have an OS or network. | Embedded designs vary, including OS and network support. |
| On-device processing means complete privacy. | Data handling by the entire application still matters. |
| A single successful operation establishes workload suitability for all conditions. | One observation is limited to the actual task and conditions. |

For each error you made, record the original assumption, corrected concept, a fresh example, what evidence you used and a retest outcome. If your first attempt is correct, record a new test example rather than inventing a misconception.

## 12. Real-world engineering relevance and depth boundaries

### 12.1 A conceptual AI system across device types

The same AI application may involve different computing systems, each selected for a different workload. Imagine a learning example where a phone captures a photo, an authorized service can produce a prediction, and a workstation is used to prepare experiments. This does not describe any specific product or claim that a model is installed.

```text
Development / experimentation          Training environment
Desktop or laptop                     Suitable compute resources
          |                                      |
          +--- prepare and evaluate ------------>|
                                                 |
                                         trained model artifact
                                                 |
                       +-------------------------+-------------------+
                       |                                             |
              Local inference path                         Remote inference path
              Supported phone / edge device                 Server environment
              Input --> model --> result             client --> model --> result
```

Training can occur on different platforms depending on model, data and software; not all training requires a server or GPU. Inference can occur locally or remotely. A deployed model is an artifact used by supported software; moving it to another system does not guarantee compatibility. Choose placement by the required quality, timing, resource capacity, data boundaries, connectivity and cost, and later verify these with evidence. No quantitative sizing or implementation is required here.

### 12.2 Connections to later disciplines

| Discipline | Why these concepts matter |
|---|---|
| Software Engineering | Choose supported development and execution environments for specific applications. |
| Data Engineering & Architecture | Understand where measurements originate, where data is processed and where shared pipelines run. |
| DevOps / SRE / Platform Engineering | Distinguish local development from operated service environments and define availability needs. |
| Machine Learning Foundation and Specialization | Distinguish experimentation, training and inference workloads before investigating compute requirements. |
| Backend & Distributed Systems | Separate software service roles from physical machines and reason about clients, servers and shared resources. |
| Full-Stack AI Engineering | Understand the relationship between mobile/desktop interfaces and service-side processing. |
| Cloud AI Services for Enterprise | Recognize virtual and physical compute boundaries before learning cloud selection and isolation. |
| Solution Engineering and Customer Delivery | Translate customer workload constraints into verifiable requirements rather than hardware marketing claims. |
| AI Product & Business Strategy | Recognize resource, cost and experience trade-offs before business or sizing analysis. |
| Shipped Projects Portfolio | Document system categories and limitations with traceable evidence. |
| Agentic Workflow Integration | Identify execution environments and service boundaries before implementing automated workflows. |

These connections explain future relevance; none imply that this lesson establishes competency in those disciplines.

### 12.3 Deferred topics and revisit owners

| Depth | Topic | Owner / revisit trigger |
|---|---|---|
| M | Five categories, meaningful comparisons, server role and workload matrix | Current lesson; demonstrate independently before moving on. |
| A | CPU/GPU, controller, energy, heat, host/guest, service, edge and timing terminology | Recognize the terms and explain their relevance; do not implement them. |
| D | Exact board topology, integrated chips and interfaces | Lessons 05–07 and module 07; revisit when interpreting component relationships. |
| D | OS processes, memory and persistence | Modules 05, 06, 08–10; revisit when explaining detailed execution or stored state. |
| D | Client/server protocol mechanics and network metrics | Lesson 10 and module 13; revisit when tracing communication. |
| D | Virtualization, isolation, cloud and capacity boundaries | Module 15; revisit when comparing allocated and physical resources. |
| D | GPU and AI accelerators | Module 16; revisit when analyzing compatible numerical workloads. |
| D | Performance measurement, bottlenecks, power-related investigation | Module 17; revisit when evidence is needed for a performance comparison. |
| D | Exact software/hardware requirement matching | Lesson 11 and module 18; revisit when checking version and environment compatibility. |
| D | Embedded firmware development, electronics and real-time implementation | Specialized study if needed after relevant foundations; not a new mandatory module. |

M/A/D describes instructional depth, not the quality of a device or the status of an assessment.

## 13. Mastery verification, learning notes and next action

### 13.1 Original mastery gate

You must identify all five types and compare each using at least two meaningful criteria. You must correctly explain why server is a service role as well as a commercial hardware category. Complete the original five-scenario matrix with defensible reasoning, including two reasons and one alternative for each scenario. Demonstrate these capabilities independently, using fresh examples when retesting. Safety and evidence integrity remain mandatory.

Use the overview's scoring convention: 0 = cannot explain or do; 1 = can follow guidance; 2 = independently perform and explain the outcome at the required depth. Do not mark a pass simply because you read the chapter or copied the guidance. No extra percentage threshold is imposed by this lesson.

| Required competency | Acceptance evidence | Score (0/1/2) | Evidence location / date |
|---|---|---|---|
| Identify all five system types | Five accurate examples with form or role explained | | |
| Compare each type | At least two meaningful workload-related criteria for each of the five types | | |
| Explain server terminology | Service role, physical hardware category and an accurate same-machine or virtual-server example | | |
| Complete original scenario matrix | All five rows; plausible choice, two reasons, alternative and defensible explanation | | |
| Verify independent understanding | Fresh variation explained without copying the worked answer | | |

Safety status (pass/fail): ______

Evidence integrity status (pass/fail): ______

Lesson result (not assessed / needs remediation / passed): ______

Date of assessment: ______

The score fields are deliberately blank. If the category comparison fails, revisit Sections 2–9 and compare a fresh pair. If the service-role distinction fails, redraw the same-machine diagram. If a claim lacks evidence, reclassify it as I, S or U as appropriate and retest. Do not alter the host system to obtain a passing result.

### 13.2 Record your learning

Use the Lesson 04 section of `learning-notes.md` and the existing reusable note template. Include your five examples and likely input/output paths, scenario matrix, at least one independent example, correction or fresh-test result, reference for externally checkable claims, actual date, evidence location and self-assessment. Record any optional depth and a specific revisit trigger. Consult the module README's internal resource register (R3–R4, R7 and R15 for this lesson); if you use an exact-model manual, record its precise identity and access details in your notes. Do not present a supplied or researched case as a direct observation.

### 13.3 Final completion checklist

- [ ] All five system types identified and explained independently.
- [ ] Five likely information-flow diagrams completed and labeled as conceptual where appropriate.
- [ ] At least two meaningful comparison criteria for each type.
- [ ] Laptop document editing, 24-hour service and battery-powered logger compared.
- [ ] Original five-row scenario matrix completed with two reasons and one alternative per row.
- [ ] Server service role and commercial hardware meaning explained correctly.
- [ ] Fresh independent variation completed and recorded.
- [ ] Observations, documents, inferences, supplied cases and unknowns correctly distinguished.
- [ ] No unresolved safety or evidence-integrity issues.
- [ ] Required core competencies independently demonstrated at score 2; remediation and retest recorded where needed.
- [ ] Notebook entry completed with actual evidence and source information.

**Next lesson:** `05-motherboard-chipset-and-system-on-chip.md`. It explains how computing resources are interconnected in representative systems, without assuming that all desktop, mobile or embedded designs have the same topology. Proceed only after the current lesson's required mastery has been demonstrated and the next learning step is authorized. This is one lesson, not the module, Stage 0 or professional readiness gate.
