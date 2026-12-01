# 01 — What an Operating System Does

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/` (Stage 0)  
**Category:** `C03-Operating Systems, Runtimes and Virtualization/`  
**Module:** `08-Operating-Systems-and-Process-Management/`  
**File:** `01-what-an-operating-system-does.md`  
**Lesson:** L01 — Operating system responsibilities and abstractions  
**Version:** 1.0 — reviewed instructional reference  
**Module outcome:** O01 (contributes to mastery with L02–04)

## 1. Introduction: why a computer needs an operating system

Imagine opening a text editor, listening to music and loading a document in a browser. All three applications need computing resources. The editor must preserve the text you are typing; the music player must obtain audio data; the browser must receive data and display a page. They use the same physical computer, yet each application should be able to do its work without arbitrarily overwriting another application's private data.

The hardware provides capabilities, but those capabilities alone do not provide a convenient, protected, shared environment for applications. A processor executes instructions, RAM holds information, a storage device retains data and controllers communicate with devices. Multiple programs need a way to access these resources, coordinate competing requests and recover from failures.

An **operating system (OS)** is system software that manages computing resources, provides abstractions and services for executing programs, and coordinates access according to protection and resource-management rules. It works with hardware to make a computer usable by applications and people.

A CPU can execute instructions without a general-purpose OS. Some embedded systems run a dedicated program directly on hardware (often called bare-metal execution), and others use a specialized or real-time OS. A general-purpose OS is particularly valuable when many independent applications must share resources dynamically.

The central idea of this lesson is that an OS is not merely the screen you interact with. It is a resource manager, a provider of usable interfaces, and an enforcement point for many protection rules.

### 1.1 Learning objectives

By the end of this lesson, independently demonstrate that you can:

- Explain why an OS exists and describe at least six of its responsibilities.
- Distinguish a complete OS from its kernel, user-space components and ordinary applications.
- Draw the five-layer functional model and its protection boundary.
- Explain resource abstraction, allocation, contention and isolation using a concrete example.
- Trace a file-read request through an authorized OS interface, including cache-hit and cache-miss possibilities.
- Explain how another runnable execution unit can use the CPU when a requesting thread must wait.
- Describe a trade-off, identify a limitation and distinguish policy from mechanism at introductory depth.
- Record a safe observation or a correctly labeled paper example in the learning notebook.

### 1.2 Depth and boundaries

| Depth | What you should achieve |
|---|---|
| M — Master now | Responsibility map; OS versus kernel; resources, abstractions and isolation; conceptual request path; cache versus physical I/O; contention reasoning |
| I — Introductory awareness | Policy versus mechanism; specialized operating systems; protected execution modes; controlled device access; error and overhead considerations |
| D — Defer | Kernel development, system-call programming, driver implementation, scheduling algorithms, page tables, filesystem implementation, network protocols, administrative changes |

This is a foundational lesson. No programming language, terminal command, administrative privilege, GPU, additional software or network connection is required. Do not confuse understanding the system's responsibilities with being ready to implement a production OS.

## 2. Prerequisite recall

Complete the module entry gate in [README.md](README.md) and open [learning-notes.md](learning-notes.md). Use actual evidence of prerequisite mastery, not simply the presence of an earlier lesson filename.

| Earlier module | Knowledge used here |
|---|---|
| 01 — Computer Systems and Digital Literacy | Input, processing, output, storage; hardware versus software; CPU, RAM and devices |
| 02 — Number Systems and Digital Data Representation | Bytes, addresses and basic units |
| 04 — CPU Organization and Instruction Execution | Registers, instruction execution and execution state |
| 05 — Memory Architecture and Hierarchy | Address space, RAM, locality and cache concepts |
| 06 — Storage Devices and Data Persistence | Persistent storage, I/O wait, buffered writes and durability |
| 07 — Motherboard, Buses, Devices, and System Boot | Firmware, kernel initialization, controllers, drivers and hardware abstraction |

### Recall before reading further

1. Which component executes machine instructions?
2. Where does a typical application keep its working data while it runs?
3. Why might reading from a storage device take longer than reading data already in RAM?
4. What is the difference between a controller and a device driver?
5. Why does a successful buffered write not necessarily mean the data will survive a power failure?

Check your explanations against the preceding modules. If uncertain, recall: the CPU executes instructions; RAM typically holds active working data; storage access can require additional device and queue operations; a controller is hardware that manages a device/interface, while a driver is software that participates in controlling it; a write may be acknowledged before the data reaches durable storage. Revisit the relevant module and repeat the recall with a different example before proceeding if a prerequisite is missing.

## 3. The physical resources that applications need

A **resource** is a capability or capacity that software uses to accomplish work. The following resources are finite; they can also be unavailable, busy or subject to access restrictions.

| Resource | What the hardware provides | Example application need |
|---|---|---|
| CPU (central processing unit) | Executes instructions on available execution contexts | Calculate a spreadsheet total |
| RAM (random access memory) | Holds working instructions and data | Keep a document being edited |
| Persistent storage | Retains data beyond ordinary process execution and, under suitable conditions, power loss | Save a document |
| Input/output (I/O) devices | Exchange data with the environment or other components | Receive keyboard input, display output, read a disk |
| Network interface | Supports communication over a network | Receive data from a remote server |

The OS is software, not an additional physical CPU or memory chip. The CPU executes both application instructions and OS instructions. Hardware protection features help the OS enforce the access restrictions it configures.

A **process**, for now, is an OS-managed execution environment for a running program, with resources such as an address space. A **thread** is a software execution unit within a process. Detailed definitions and resource sharing are covered in L05–07. A program file sitting on storage is not the same as a process executing its instructions.

### 3.1 Why direct, unrestricted sharing is problematic

Consider two applications on a shared computer. Application A has unsaved notes in its working memory. Application B needs memory for an image. If B could write arbitrary physical memory, it might overwrite the notes, corrupt the OS or expose information it should not access. Similarly, uncontrolled use of a device or all available CPU time can interfere with another application's progress.

```text
MODEL — hypothetical unrestricted system (not an experiment)

Application A ---- writes ----> [A's working data]
                                      ^
Application B ---- arbitrary write ---+

Possible result: corruption of A's data.
```

The remedy is not simply to run every program on separate hardware. Modern general-purpose OSs allow shared resources while controlling access and coordinating work. Isolation is not absolute: authorized sharing exists, and software flaws, hardware behavior or configuration mistakes can weaken guarantees.

## 4. Three central roles of an operating system

### 4.1 Abstraction: provide usable interfaces

An **abstraction** presents a useful model of a resource while hiding implementation details that a caller does not normally need. A file is a named logical object containing data; an editor can request that it be opened, read or written without knowing where individual bytes are physically stored on a device. The OS and its supporting components implement the mapping from the logical request to the underlying resources.

```text
Application's view:   Open file -> Read bytes -> Close file
                              | authorized operations
OS resource view:     File abstraction -> cache or storage path
                              | supported device interface, if needed
Hardware view:        RAM / storage controller / storage medium
```

This model does not imply that every operation requires physical I/O, that all files are on disks, or that all filesystems implement requests identically. A socket is another abstraction: it represents a communication endpoint without requiring an application to program network-controller registers. Its communication details are deferred to L12 and the networking module.

Abstraction improves portability and reduces complexity, but it does not eliminate latency, limited capacity, permission errors or device failure. A file read can fail even when the interface is easy to use.

### 4.2 Resource management: allocate and coordinate limited capacity

**Allocation** assigns a resource or permission to use it. **Contention** occurs when multiple requests compete for a limited resource. **Scheduling** is the selection of eligible work to execute or be serviced according to applicable policies. A CPU scheduler selects runnable execution units for available CPU execution contexts; it does not normally execute the application instructions itself.

Consider a simplified machine with one available logical CPU context. If two threads are runnable, at most one can execute on that context at an instant. The OS can arrange for each to make progress over time, subject to scheduling rules. If one must wait for an event, another runnable thread may use the context. Actual machines may have several cores and hardware threads, and their scheduling policies are more complex.

A resource request can be granted, delayed or denied. For instance, memory may be allocated when sufficient permitted capacity exists, or a request may fail. The OS cannot create unlimited physical RAM or guarantee that every request will be fulfilled instantly.

### 4.3 Protection and isolation: enforce permitted access

**Protection** is the enforcement of rules that determine which operations are permitted. **Isolation** separates execution or resources to limit unintended or unauthorized interference. An address space is the set of memory addresses a process can use under its mappings and protection rules; it is not necessarily a physically separate RAM device.

```text
MODEL — two process address spaces on shared hardware

   Process A                         Process B
   [private notes]                   [private image data]
         | permitted request             | permitted request
         v                               v
==================== protection boundary ====================
   OS/kernel protection rules + hardware enforcement
          |                         |
          v                         v
   permitted backing memory      permitted backing memory
                   shared physical RAM hardware
```

B cannot simply use an arbitrary address to access A's private data in this model. The same numeric virtual address in two processes can refer to different backing memory. Deliberately authorized shared-memory arrangements are possible. File permissions provide another kind of protection: an application may request access to a file, but the request can be denied according to its access rights.

The OS establishes and manages many of the protection rules; the processor and its memory-protection mechanisms help enforce them. Do not attempt to access another process's memory to test this. L03 and module 09 develop the distinction between protected address spaces, execution privileges and virtual-memory management.

## 5. The OS, kernel and user-space environment

The **kernel** is the central privileged component of an OS. It manages essential execution, protection and resource coordination mechanisms, with responsibilities organized differently across operating-system architectures.

A complete OS generally includes more than its kernel: supporting system libraries, runtimes, system services, administrative or user tools, and often graphical or command-line interfaces. Ordinary applications use this environment but are not necessarily components of the OS itself. A graphical desktop is an optional user-facing environment, not the kernel.

A **library** is reusable software that provides callable functionality. A **runtime** supplies support for program execution. A **service** provides ongoing or on-demand functionality to other programs or the system. **User space** is the ordinary application execution and memory domain in this model; **kernel space** is the protected domain associated with privileged OS operations. Detailed CPU privilege modes and system calls are L03–04 topics.

### 5.1 Five-layer functional model

Draw this model before reading the worked example. Labels on connectors describe relationships, not five mandatory calls for every operation.

```text
User tasks     [editor] [browser] [worker]
                      | permitted interfaces
User space     libraries / runtime / OS services
====================== protection boundary ======================
Kernel         scheduler | memory manager | filesystem | drivers
                      | controlled hardware interaction
Hardware       CPU(s) | RAM | persistent storage | controllers
```

The diagram has five conceptual elements to identify: user tasks, user-space support, protection boundary, kernel and hardware. The boundary is not an executing software layer. User tasks themselves normally execute in user space; they are separated in the drawing to distinguish applications from support components.

Read top to bottom as a functional dependency. An application can request a service through a documented interface; a request that needs privileged OS work follows a controlled entry path. Kernel components coordinate the operation and use authorized hardware interfaces when needed. Results or errors return to the requesting program. The actual implementation may contain multiple components, and some drivers and OS services run in user space. Calls between user-space components or ordinary computations may remain entirely in user mode. The OS may also arrange explicitly authorized device mappings. No single drawing precisely describes every Windows, Linux or macOS implementation.

| Conceptual element | Responsibility in the model | Not the same as |
|---|---|---|
| User tasks | Perform application-specific work | Kernel or all OS components |
| User-space support | Offers reusable interfaces and service functionality | A mandatory kernel entry for every function call |
| Protection boundary | Represents controlled entry and restricted access | A separate processing device |
| Kernel | Coordinates essential OS mechanisms and protection | The whole OS or graphical desktop |
| Hardware | Executes instructions, stores information and communicates with devices | Software policy decisions |

### 5.2 Where the OS fits in startup

Recall Module 07. Firmware starts platform initialization; a boot process prepares and starts the OS kernel; the OS initializes required resources and starts appropriate user-space services and interfaces. Once initialized, a user or another program can launch applications. This is a conceptual sequence; firmware, bootloader and kernel responsibilities vary by platform.

```text
Power-on -> firmware / boot process -> kernel initialization
          -> required system services -> usable application environment
```

A desktop may appear late in this sequence, or not at all on a headless server. The OS still exists and manages resources even if there is no graphical desktop.

## 6. Major operating system responsibilities

Use the table as an engineering responsibility map. These are common general-purpose OS functions, not a claim that every operating system implements them all in kernel space or with identical mechanisms.

| Responsibility | What it does | Example |
|---|---|---|
| Application execution and process lifecycle | Prepares and tracks execution environments and handles creation and exit | Launching and closing a text editor |
| CPU scheduling | Coordinates eligible threads or tasks on available execution contexts | Letting a worker run while a browser thread waits |
| Memory management | Manages memory mappings, allocation and permitted sharing | Supplying working memory for an editor |
| Memory protection | Restricts unauthorized memory access | Preventing one ordinary process from directly overwriting another's private data |
| Files and storage management | Provides file abstractions, coordinates access and storage operations | Opening a saved document |
| Device and I/O management | Coordinates requests to input/output devices through suitable interfaces and drivers | Receiving keyboard input or accessing storage |
| Network interfaces | Provides controlled communication facilities and interfaces | Obtaining a page from a remote server |
| Access control and security | Applies authorization and protection policies to requests | Denying unauthorized access to a private file |
| Timekeeping and timers | Supplies time-related interfaces and supports time-based events | A program waiting for a timer event |
| Error reporting and recovery support | Communicates failures and provides mechanisms to handle some failures | Reporting an unavailable file or failed read |

A driver is software that participates in communication with a device or another OS component. A controller is hardware involved in device operations. Not every driver directly controls hardware, and some drivers are in user space. The OS, its libraries and applications share responsibility for correct error handling: an OS error result does not automatically fix the application that receives it.

### 6.1 Policy versus mechanism (I)

A **policy** determines what decision to make under specified circumstances. A **mechanism** provides a way to carry out that decision.

| Context | Example policy | Example mechanism |
|---|---|---|
| CPU sharing | Decide which runnable thread should execute next | Preserve and restore execution state when switching threads |
| File access | Decide whether a request is authorized under access rules | Perform checks and permit or deny the request |
| Caching | Decide which reusable data to retain or evict | Maintain cached data and look up requested content |

Policies can differ without changing every underlying mechanism. No assumption is made that the OS always knows which task is most valuable to the user. Scheduling policy details, fairness and priority are reserved for L09; switching is L08. The examples illustrate the distinction, not a universal implementation contract.

## 7. Worked example: editor, browser and worker

**MODEL assumptions:** general-purpose OS; one logical CPU context available to the modeled work; editor A, browser B and computation worker W are separate processes, each with one relevant software thread for this example. The browser requests a permitted regular file on local persistent storage. The model ignores unrelated work, advanced caching and asynchronous interfaces. No timings or resource counters are measured.

### 7.1 Follow the work step by step

1. The editor keeps unsaved text in its protected working address space. The browser cannot directly overwrite that text merely because it runs on the same hardware.
2. The browser requests file bytes through a permitted application/OS interface. A user-space library may prepare the request; privileged file operations are mediated by the OS.
3. The relevant OS components check applicable access and validity rules (including access established when a file is opened). For an authorized buffered read, requested data may already reside in a file cache in RAM.
4. If the cache contains the required data, the read may return without reading the physical storage device. If it does not, the OS may coordinate a device read via the filesystem and driver/controller path. A requesting thread that cannot proceed until data is ready may block.
5. While the browser thread is blocked, the scheduler may select the runnable worker, subject to the actual scheduling policy and CPU availability. When the file data is ready, the browser thread may become runnable and can resume when scheduled.
6. If the editor subsequently writes its text, the OS may accept the write into a buffer before durable storage completion. The editor must handle errors and the applicable persistence requirements. A successful write acknowledgment is not automatically proof of durability.

### 7.2 Cache hit and cache miss

```text
Browser -> file interface -> OS authorization / request handling
                                  |
                                  +-- denied / invalid -> return error
                                  |
                                  +-- permitted buffered read
                                             |
                                      requested data cached?
                                       /                 \
                                    yes                  no
                                     |                    |
                             retrieve cached data    filesystem / driver
                                     |                    |
                                     |              storage controller
                                     |                    |
                                     |              device data returned
                                     |                    |
                                     +---- bytes/status <-+
                                               |
                                       browser can proceed
```

On the miss branch, a read may wait for device completion; the thread need not execute while waiting. Cached data can also be unavailable temporarily or an operation can fail. A cache hit does not mean zero latency; a cache miss does not imply a specific physical transfer size or exact wait duration. The diagram depicts a successful ordinary local buffered-read model with an authorization error branch; it does not model all filesystem behaviors, direct I/O, network filesystems or every possible failure. It distinguishes the OS's file cache from the CPU's hardware cache. Detailed system-call mechanics belong to L04; cache accounting and filesystems belong to later modules.

### 7.3 Classify each operation

| Operation | Primary resource or rule | OS responsibility illustrated |
|---|---|---|
| A keeps unsaved text | Memory | Allocation and isolation |
| B asks for permitted bytes | Storage abstraction and access | File handling and protection |
| Cached bytes supplied | Memory/cache | Resource abstraction and cache coordination |
| Device work on cache miss | Storage and device I/O | Driver/controller coordination |
| W runs while B waits | CPU | Scheduling and resource sharing |
| A attempts to save | Storage | Buffered write handling and error reporting |
| An unauthorized request is denied | Protection | Access control |

One operation may involve several resources. The primary categories help you reason about the request; they are not exclusive classifications.

## 8. Elementary computational reasoning

No scheduling-algorithm calculations are required in L01. The examples below use the arithmetic and CPU concepts from earlier modules to demonstrate finite resources, not to predict real system performance.

### 8.1 Capacity of an execution context (MODEL/CALC)

Suppose one logical CPU context is available and three software threads are runnable at a particular instant. Under this simple model, one context can execute at most one software thread at that instant. The number of runnable threads not executing is therefore at least `3 - 1 = 2`.

If two logical CPU contexts are available and all three threads are eligible to run on either, at most two can execute at the instant, leaving at least `3 - 2 = 1` not executing. This is a count, not a latency, a CPU percentage or a guarantee that the scheduler fills every context. Logical contexts sharing a physical core need not deliver the same performance as independent cores.

**Independent check:** Draw one box per context and one card per runnable thread. Assign at most one card to each box. Count remaining cards. A blocked thread is not included in this runnable-thread count.

### 8.2 Illustrative memory capacity (MODEL/CALC)

Assume a fictional resource pool has 1024 MiB (mebibytes) of usable RAM and its existing allocations total 768 MiB. Assume these amounts represent disjoint allocations, no shared pages, no extra overhead and no other memory-management mechanisms. A hypothetical new request needs 128 MiB.

```text
Available before request = 1024 MiB - 768 MiB = 256 MiB
Available after request  = 256 MiB - 128 MiB = 128 MiB
Check: 768 MiB + 128 MiB + 128 MiB = 1024 MiB
```

Under these assumptions the requested capacity fits. Real OS memory accounting is more complex: memory can be shared, cached, reserved or managed through virtual memory. An actual displayed available-memory value is not necessarily this subtraction, and fitting a simple arithmetic budget does not guarantee allocation success. Do not deliberately allocate RAM to test this. Module 09 covers memory management; L15 introduces resource observation.

## 9. Practice: build the model yourself

### 9.1 Drawing exercise — from hardware to two applications

Use paper or a local notebook. No programming required.

1. Draw the CPU, RAM, persistent storage and device controller. Label what each does.
2. Draw an editor above them, then insert kernel and user-space support between the editor and hardware.
3. Label the protection boundary and draw a permitted request arrow and a result arrow.
4. Add a second application that requests a file. Give each process its own conceptual private address space.
5. Draw a cache-hit branch and a cache-miss branch for the file request. Mark where the requesting thread might need to wait.
6. Mark another runnable thread executing while the first waits, under the one-context model. Explain why both do not have to execute simultaneously.
7. Explain why arbitrary writes to another process's private memory would be unsafe. Draw a denied unauthorized access path on paper only.

Check your diagram for correct placement of applications, supporting software, protection, kernel and hardware. Verify that storage access is optional on the cached-read branch. Record one independently drawn diagram and its assumptions in [learning-notes.md](learning-notes.md).

### 9.2 Safe introductory observation — existing OS and resource summary

**Goal:** recognize the OS environment and distinguish a visible resource summary from the internal mechanisms described in this lesson. This is not a process investigation, benchmark or administrative exercise.

**Required:** paper and calculator; optionally one existing authorized native OS or approved guest environment. Use only an installed graphical utility if you can safely identify it. Choose one route, not all platforms. No command, installation or privileged access is required.

Before a live observation, apply the seven-condition preflight in [README.md](README.md) and [learning-notes.md](learning-notes.md): authorization, known environment/tool, no important unsaved sample data at risk, known normal cleanup, read-only operation, known time/stop limits, and redaction plan. If any condition fails or the tool is unfamiliar, use the paper alternative. No workload or helper needs to be started in this lesson.

| Existing environment | Read-only route (availability depends on installed version) |
|---|---|
| Windows 10/11 | View the OS name/version in Settings > System > About. Open Task Manager using Start search; view Performance and read one resource label, for example CPU or Memory. Do not use process-control actions. |
| macOS | View About This Mac or the corresponding About screen. Open the existing Activity Monitor through Spotlight or Applications/Utilities; read a CPU or Memory summary label only. |
| Linux desktop | View the desktop's About or system-information screen if present. Open an existing graphical system monitor, if installed, and read a resource-summary label only. If unavailable, do not install one; use paper. |

**Procedure:**

1. Record the date and whether the environment is native, guest or unknown. Record the visible OS name/version and tool name; write UNKNOWN if unavailable.
2. Predict which physical resource a selected summary label refers to. For example, `Memory` relates to the management and accounting of working memory, but its exact metric depends on the tool.
3. Look at one existing aggregate resource-summary view; record the displayed resource label only. Do not collect process IDs, paths, usernames, full screen captures, unrelated process information or raw performance counters in this introductory lesson.
4. Close the monitor normally. Complete the viewing step within the module's maximum 30-second observation window once the summary is open. If access fails, the system becomes unresponsive or an unexpected operation occurs, stop. Do not force termination or alter settings; seek authorized support if necessary.
5. Explain what the label supports (the tool exposes a resource category) and what it does not prove (the exact OS mechanism, a specific scheduler policy or a particular file being cached). Mark your observation OBS only if actually performed.

The module's other safety restrictions remain in force: no privilege escalation, process termination, scheduler/priority changes, services or driver changes, stress tests, unbounded workloads or access to another process's private information. This exercise uses no sample process, performs no performance sampling, and does not substitute for L15 or the guided lab.

**Paper alternative (SAMPLE):** In a fictional desktop, a system-information view displays `Example OS` and a monitor displays the label `Memory`. These are invented labels for an exercise, not actual OS output. Explain the underlying resource and the OS's role. Record `route=SAMPLE`, live competency `not exercised` and any unavailable fields as UNKNOWN, not zero. The analytical gate can be passed without live access.

| Evidence field | Learner record (complete yourself) |
|---|---|
| Date / route / evidence ID | [fill] |
| OS name/version; native or guest | [OBS, SAMPLE or UNKNOWN] |
| Existing tool and displayed label | [fill] |
| Prediction and resource classification | [fill] |
| What the observation does and does not establish | [fill] |
| Normal close / limitation / safety result | [fill] |

## 10. Engineering trade-offs and downstream relevance

| Design choice | Benefit | Cost or limitation |
|---|---|---|
| Protected execution and resource mediation | Reduces unauthorized interference; supplies controlled interfaces | Checks, transitions and communication may consume CPU time or memory |
| Separate process address spaces | Limits ordinary access to other processes' private resources | Deliberate sharing requires coordination; isolation is not an absolute security guarantee |
| Scheduling shared CPU capacity | Allows competing work to make progress under policy | Waiting, switching and competition for shared hardware may add latency |
| File and device abstraction | Hides device-specific details from application developers | Failures, data-transfer costs and device-specific constraints remain |
| Caching and buffering | Can avoid repeated device access and improve responsiveness | Consumes memory; write-back and durability semantics must be understood |
| Controlled direct or specialized interfaces | Can reduce some overhead for suitable workloads | Requires appropriate permission, isolation and implementation-specific support |

There is no universal guarantee of fairness, responsiveness, security or correctness merely because an OS is present. The OS provides mechanisms; applications and infrastructure must use them correctly. For example, a worker may be scheduled appropriately and still produce incorrect results because of an application bug.

### 10.1 How this foundation transfers to AI engineering

| Discipline | Practical engineering relevance (awareness) |
|---|---|
| Software Engineering | Correct use of files, memory, execution and error results |
| Backend and Distributed Systems | Understanding why request handlers may wait for I/O and why workers compete for CPU time |
| Data Engineering | Recognizing storage, buffer and processor bottlenecks when pipelines load and transform data |
| DevOps, SRE and Platform Engineering | Understanding resource ownership, supervision and isolation before diagnosing infrastructure |
| ML, Deep Learning and MLOps | Understanding how CPU-side workers prepare inputs and read training data; recognizing memory and I/O constraints |
| Generative AI, Agentic AI and AI Infrastructure | Understanding that inference and tool-execution workloads depend on OS-mediated resources, process isolation and bounded resource allocation |

GPU means graphics processing unit; its detailed architecture is Module 16, not a prerequisite here. A GPU may execute suitable computations while CPU-side software and drivers coordinate data preparation and device work. This connection is introductory; do not infer accelerator throughput or model-serving cost from an OS resource summary alone.

## 11. Common misconceptions and corrections

| Misconception | Correct reasoning |
|---|---|
| The OS is the desktop interface. | The desktop is a possible user interface; the OS also contains resource-management and system components. |
| The kernel is the entire OS. | The kernel is the privileged core; a complete OS ordinarily includes supporting user-space components. |
| Every computer must use a general-purpose OS. | Bare-metal and specialized environments exist. |
| The OS executes all application logic instead of the CPU. | The CPU executes instructions from applications and OS components; the OS coordinates and manages execution. |
| Every application operation is a system call. | Pure computation or some library operations can execute in user space. |
| A file read always accesses the physical disk. | Cached bytes may satisfy a permitted read without physical storage I/O. |
| If an app waits for I/O, the whole CPU must wait. | Another eligible runnable thread may execute while the requesting thread waits. |
| Shared RAM means all processes can read each other's data. | Protected address spaces restrict arbitrary access; authorized sharing is different. |
| An administrator's applications always run in kernel mode. | Account permissions and hardware execution privileges are different; ordinary programs usually run in user mode. L03 explains the distinction. |
| A completed write guarantees persistence. | Acknowledgment may precede durable storage; applicable buffering and durability semantics matter. |
| A high resource number proves a malfunction. | Workload, metric definition and context are required before diagnosing behavior. |
| The OS knows which task is most important and guarantees fairness. | Scheduling follows policies and resource constraints; no universal guarantee follows from the OS's existence. |

## 12. Independent assessment and verification

Attempt these without notes first. The answer key is for checking and remediation, not material to copy into your evidence notebook. Your own diagrams and reasoning are required.

1. Define an OS in your own words, explaining why it is more than a user interface. Name six distinct responsibilities and give a concrete example of each.
2. Draw the five conceptual elements from user tasks through hardware, with the protection boundary labeled. Explain which components are not necessarily in the kernel.
3. Describe a permitted local buffered-file read and show both a cache-hit and a cache-miss path. Identify where an unauthorized request may be rejected and explain why a miss can involve a wait.
4. Use a text editor and another application to illustrate process memory isolation. Explain why intentionally shared memory would not contradict protection.
5. Give one example of resource contention. For two runnable threads and one logical context, identify the maximum number executing at once in the simple model. Describe what can happen if one thread blocks.
6. Distinguish an abstraction from the hardware that supports it. Explain why a file abstraction cannot guarantee an instant, successful read.
7. Name one CPU-scheduling policy decision and one mechanism that could carry it out. Explain one trade-off of resource mediation.
8. Explain why a successful buffered write does not establish durability.
9. A fictional disjoint resource pool has 512 MiB capacity and 320 MiB allocated. A new request needs 64 MiB. Compute remaining capacity before and after the request and check conservation. State why this is not actual OS memory accounting.
10. Complete the drawing and observation or paper alternative in §9. Explain one limitation of your evidence and provide one relevant source reference in your private learning notebook.

<details>
<summary>Reference explanations — open only after your independent attempt</summary>

1. A complete answer describes resource management, abstraction and protection, rather than just the desktop. Suitable distinct functions include execution/lifecycle, CPU scheduling, memory allocation/protection, file/storage handling, device I/O, networking, access control and timekeeping. Give a correct example for each of six selected functions.
2. User tasks and user-space supporting components sit above the protection boundary; kernel and hardware are shown below. Ordinary applications normally run in user space; some services and drivers do also. The CPU executes both user and kernel code. The boundary is not an executing component.
3. Application/interface -> authorized OS handling -> cache lookup -> cached bytes on hit, or filesystem/driver/device path on miss -> bytes/status. A denied request returns an error. Device work can require a wait; another runnable thread may execute. The device path is not required on a successful cache hit.
4. A process's private mappings restrict arbitrary access from another process. Authorized sharing is explicitly established under access rules and therefore does not invalidate the isolation concept.
5. Two runnable threads compete for one execution context. At most one executes at the instant in the stated model. If one blocks and the other is runnable, the scheduler may dispatch the other.
6. A file exposes logical data operations instead of requiring knowledge of physical storage placement. Cache/device latency, permissions, capacity and failures still apply.
7. Choosing the next runnable thread is policy; preserving/restoring execution state when switching is a mechanism. Mediation and protection can add overhead but enable controlled sharing.
8. Data may still be buffered. Durability depends on the relevant completion and persistence semantics, not just a successful write return.
9. Before: 512 - 320 = 192 MiB. After: 192 - 64 = 128 MiB. Check: 320 + 64 + 128 = 512 MiB. The simple model assumes disjoint allocations and no other accounting effects; real OSs manage sharing, caching and virtual memory.
10. The required evidence must reflect your own work, with actual observations identified as OBS or an explicit SAMPLE/UNKNOWN route. A summary label is not proof of the underlying kernel mechanism. A source reference must be tied to the claim you checked.

</details>

### 12.1 Mandatory mastery gate

| Criterion | Independent evidence required for score 2 |
|---|---|
| L01-G1: responsibilities | Correct own-word explanation of the OS and at least six distinct responsibilities, each with an example |
| L01-G2: layer and boundary model | One original labeled diagram showing the five conceptual elements and the controlled boundary; kernel versus whole OS distinction |
| L01-G3: request path | Correct cache-hit and cache-miss branches, possible error and wait; no claim that all reads reach a device |
| L01-G4: isolation and contention | Correct example of each and clear explanation of why a runnable thread may execute while another is waiting |
| L01-G5: evidence and practice | §9 drawing and safe observation or SAMPLE alternative, one elementary calculation/check, one misconception, limitations and one relevant source reference in the notebook |

Use the Stage 0 scale: **0** = unable or incorrect, **1** = guided or partial, **2** = independent correct explanation and reproducible evidence. Record each criterion; do not average away a failed core gate. Score this lesson 2 only when every criterion is 2, with safety and evidence integrity clear. Optional live observation can be marked `not exercised`; it does not prevent analytical mastery. Reading alone does not establish mastery of L01 or O01.

If you describe the OS as merely an interface, redraw the kernel/resource map using a different example such as an audio player and a document editor. If you confuse a cache hit and physical I/O, reconstruct the request branches with a permitted cached document and a not-yet-cached document. If you confuse isolation with physically separate RAM, redraw two protected address spaces sharing the same hardware. If your numerical check fails, use fresh capacities and verify that the parts sum to the total. For an evidence or safety failure, stop the live route, correct the record and complete an independent paper attempt before proceeding. Keep the original mistake, correction and fresh retest in your notebook.

## 13. Learning record and handoff

Complete the L01 record in [learning-notes.md](learning-notes.md): date, topic path, recalled prerequisites, explanation in your own words, importance, platform/model assumptions, diagram, calculation and independent check, actual observation or SAMPLE/UNKNOWN, trade-off, misconception, source and evidence ID, mastery score and remediation. Use the module roadmap's authoritative-source register to locate the introductory OS/process reading and user/kernel comparison, and record the relevant section and source yourself in the notebook. Do not label the lesson's illustrative models as actual observations.

Complete the L01 questions in [practice-questions.md](practice-questions.md) when that file is available. These curriculum links describe intended destinations; their existence does not establish that their content is complete.

After mastering this lesson, the next scheduled topic is [02-windows-linux-macos-and-unix-like-systems.md](02-windows-linux-macos-and-unix-like-systems.md). It compares OS families, kernels, user-space environments and platform compatibility. Detailed protection and privilege modes are L03, and system-call mechanics are L04. Do not advance before the L01 gate is satisfied.
