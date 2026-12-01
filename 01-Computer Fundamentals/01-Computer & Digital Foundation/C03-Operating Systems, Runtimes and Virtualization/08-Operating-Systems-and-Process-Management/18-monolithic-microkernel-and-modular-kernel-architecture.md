# 18 — Monolithic, Microkernel and Modular Kernel Architecture

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/` (Stage 0)  
**Category:** `C03-Operating Systems, Runtimes and Virtualization/`  
**Module:** `08-Operating-Systems-and-Process-Management/`  
**File:** `18-monolithic-microkernel-and-modular-kernel-architecture.md`  
**Lesson:** L18 — Kernel architecture and protection-domain placement  
**Version:** 1.0 — instructional-design baseline  
**Module outcome:** O09; supports O01, O06 and O10.

## 1. Introduction and purpose

Imagine an application loading a trained model from a local file. The application needs permission to read the file, a way to find its data, memory in which to receive it and a way to communicate with a storage device when the data is not already cached. The operating system supplies these services. But where does each piece of operating system code execute? Does the filesystem execute with the same processor privilege as the scheduler? Is the storage driver inside the kernel or in a separate process? How do those pieces exchange requests and results? Different kernel architectures answer these questions differently.

In L01–04 you learned that a kernel mediates protected access to hardware and that ordinary applications normally execute in user mode. In L07–17 you learned how independently scheduled execution units share resources, exchange messages, coordinate changes, and terminate. Here you combine those foundations to understand how an operating system itself can be organized. A kernel architecture is a design of responsibilities, interfaces and protection boundaries; it is not the appearance of the desktop, the shell, the instruction set or a particular scheduling policy.

The central distinction is between **where services execute** and **how their implementation is divided into components**. A kernel can be monolithic and modular at the same time. A module does not become an isolated process just because it is supplied as a separate file. A microkernel moves selected responsibilities outside the privileged kernel, but it does not remove the need for those responsibilities. It also does not automatically solve every security, performance or reliability problem.

All practice in this lesson is paper-based. You will draw architectures, follow a file request, classify failures and count explicitly defined transitions. You will not install an operating system, compile a kernel, load or unload a module, attach a debugger, alter drivers, trigger a crash or change system configuration.

### 1.1 Learning objectives

By the end of this lesson, independently:

1. Explain why kernel organization affects the authority, communication and potential failure impact of OS services.
2. Draw a monolithic-style kernel containing scheduling, memory, filesystem and driver responsibilities inside a privileged boundary.
3. Draw a conceptual microkernel arrangement containing core mechanisms in kernel space and separated services in user space; label kernel-mediated IPC.
4. Distinguish modular implementation from privilege separation, and explain why a loadable kernel driver is still privileged kernel code.
5. Trace a file-read request through both teaching designs and count crossings only for an explicitly defined path.
6. Compare fault containment, recovery requirements, security, communication overhead, maintainability and compatibility without making universal guarantees.
7. Classify Linux as a modular monolithic kernel and seL4 as a microkernel; explain the qualified hybrid descriptions of XNU and Windows NT-family kernels.
8. Select an architecture for a stated hypothetical requirement, justify trade-offs, identify missing evidence and distinguish the kernel from the complete OS.

### 1.2 Depth contract

| Depth | Expected competency |
|---|---|
| M — Master independently | Service placement; privilege and protection domains; in-kernel interfaces vs kernel-mediated IPC; monolithic/modular compatibility; fault-domain and recovery reasoning; two diagrams and comparison |
| I — Introductory awareness | Hybrid labels, user-mode drivers, capabilities as restricted authority, configurable kernel components, crossing counts, direct and indirect overhead |
| D — Deferred | Kernel source and build systems, module loading and signing procedures, driver implementation, kernel ABI internals, microkernel construction, formal proofs, OS architecture design and performance benchmarking |

Evidence vocabulary: FACT denotes documented behavior in the named scope; MODEL denotes a simplified architecture or execution; SAMPLE denotes fictional inputs; CALC denotes a derived result; OBS denotes an authorized observation; UNKNOWN denotes information not established; DESIGN denotes a proposed choice. Every numerical path and failure scenario below is MODEL/SAMPLE/CALC, not a measured property of Linux, Windows, macOS or seL4.

## 2. Prerequisites and foundational recall

| Prior lesson or module | Required recall |
|---|---|
| Modules 04 and 05 | CPU instruction execution, registers, privilege-related hardware enforcement, address spaces and memory hierarchy |
| Modules 06 and 07 | Files, cached and persistent storage, controller/device access, interrupts, DMA and drivers |
| L01–02 | Kernel versus complete OS; distribution, OS family and runtime differences |
| L03–04 | User/kernel space, processor modes, account permission, controlled kernel entry, API versus system call |
| L07–08 | Separate process resources, thread state, scheduling, mode change versus context switch |
| L11–12 | Shared state, synchronization, pipes, shared memory, local IPC and communication failure |
| L13–17 | Graceful termination, supervision, identity, status collection and coordination |

Entry diagnostic (attempt before reading further):

- What prevents an ordinary user process from directly changing a protected kernel data structure?
- Does a process running under an administrator account execute every instruction in kernel mode?
- If two threads have separate stacks but share an address space, are they automatically isolated from each other?
- Does every system call cause the OS to schedule another thread?
- Can two separate processes intentionally share memory? Does that guarantee synchronized access?
- Is a process restart sufficient evidence that a service recovered all accepted work?

Recall answers: hardware enforces the configured access rules; account authority differs from CPU privilege; distinct stacks do not establish separate process protection; kernel entry need not change the running thread; authorized shared mappings require coordination; restart alone is not evidence of readiness or work recovery. If any distinction is unclear, return to the listed prerequisite rather than memorize kernel categories.

## 3. Foundations: organization, privilege and responsibility

### 3.1 Kernel versus operating system

The kernel is the privileged foundation responsible for core resource control. The complete OS also includes libraries, runtime facilities, management programs and other services, and may include desktop software. Describing the Linux kernel as monolithic does not mean every program in a Linux distribution executes with kernel privilege. A desktop service, application or database can remain an ordinary user-space process. Similarly, a microkernel is not automatically a complete desktop operating system: useful systems built around one must supply the other components needed by their workloads.

A responsibility is a job that must be performed, such as deciding which thread runs next, controlling memory mappings, resolving a filename, processing a network packet or issuing an authorized device request. A component is code organized to perform a responsibility or set of responsibilities. An interface defines the permitted interactions with a component. Implementation organization tells us which parts are built, linked, or maintained separately. Execution placement tells us whether the code runs with kernel privilege or under user-space restrictions.

### 3.2 Protection domain and fault domain

A protection domain is a scope within which an execution unit has a particular set of permitted accesses. The CPU and OS enforce this using mechanisms such as processor privilege and virtual memory mappings. Separate user processes can occupy distinct protected domains even though their threads use the same physical CPU and RAM. A domain is a logical authority boundary, not a separate physical machine.

A fault domain is the scope that a failure can affect. The failure of a component in one protection domain may still disrupt clients in another: for example, a crashed file service may leave a healthy client unable to access data. Memory corruption containment and service availability are distinct outcomes. Separation narrows some kinds of fault propagation; dependencies can still transmit failures through legitimate interfaces. A boundary is meaningful only if permissions and shared resources actually enforce it.

| Concept | Question to ask | Example |
|---|---|---|
| Responsibility | What job is being done? | Resolve a file location |
| Component | Which code performs it? | Filesystem implementation |
| Privilege | With what CPU authority does it execute? | Kernel mode or user mode |
| Protection domain | Which memory and resources may it access? | Separate file-server process |
| Interface | How can other code request its services? | In-kernel call or IPC endpoint |
| Fault domain | What might stop working if it fails? | Clients of a file server; possibly broader system |
| Lifecycle | How is it started, updated or recovered? | Built-in kernel component or supervised service |

### 3.3 Mechanism versus policy

A mechanism is an operation made available by the system. A policy specifies how decisions are made using such operations. For example, a protected IPC endpoint can supply message transfer; a file service can decide whether a client request is authorized according to its policy. A scheduler provides the mechanism of dispatching execution, while scheduling policy defines which ready unit should be selected. A microkernel can retain core scheduling and IPC mechanisms without placing all higher-level policies and services inside the privileged kernel. Exact divisions depend on the design; the distinction is not a rule that every policy must be in user space.

## 4. Monolithic-style kernel architecture

### 4.1 Service placement

A monolithic-style kernel places many OS facilities inside the privileged kernel domain. A typical teaching example contains the scheduler, memory manager, filesystem, network processing and device drivers. These can be distinct subsystems, source directories and interfaces. They need not be a single function or a badly structured program. The label mainly concerns the presence of substantial OS services inside the kernel privilege boundary.

When an application requests a file through an operating system interface, the processor can enter the kernel using a controlled entry mechanism. The kernel validates the request, resolves the resource, and calls the appropriate internal service. That service may call another privileged subsystem, and a driver may coordinate with a controller. The result or failure is returned to the application. The CPU can schedule other threads if the caller must block. None of those steps requires every subsystem to have its own user-space process.

```text
application process A          application process B
       | authorized request          |
======= user/kernel privilege boundary ===============
       |                             |
   system-call handling and resource authorization
       |
   filesystem <--> memory/cache manager
       |
   device driver <--> scheduler / completion handling
       |
   hardware controller and storage device
```

MODEL: The arrow between filesystem and memory/cache manager is an internal interface. It is not a user-to-user IPC message in this model. The driver may request hardware operations via allowed mappings and interrupts; those hardware details are not modeled here. The diagram does not represent every system-call path or all Linux internals.

### 4.2 Advantages and limitations

An in-kernel interface can avoid the need to transfer every intermediate request to a separately scheduled user server. That may simplify or reduce some communication costs, depending on the implementation. Shared privileged state also creates responsibilities: interfaces must maintain invariants, callers must handle errors, concurrent access requires synchronization, and a defective privileged component may damage other protected state. A kernel driver may cause system-wide instability if it fails in a way that corrupts kernel memory. This is a possible effect, not a claim that every driver error crashes the whole machine.

Monolithic placement does not prohibit isolation mechanisms elsewhere. The kernel still protects ordinary processes from each other, can enforce access permissions, and may use additional internal hardening and constraints. Nor does a monolithic kernel imply every OS service is privileged. File access through a particular user-space filesystem or another service may follow a different path. Classify the overall placement and the specific component separately.

## 5. Modular kernel organization

### 5.1 What modularity changes

Modularity means dividing an implementation into components with identifiable responsibilities and interfaces. Some components are built into a kernel image; some kernel designs also support components that can be built separately and loaded according to configuration and policy. A loadable kernel module is not an ordinary application. Once admitted as a kernel component, its code can execute in kernel mode. Its separate build artifact does not automatically give it an independent user-process address space.

Linux supports built-in and loadable kernel components when the relevant options are enabled. A hypothetical storage-controller driver may be built into the kernel for one system and delivered as a loadable module for another. Both versions can operate within the privileged kernel domain. Modularity supports configurable functionality and maintenance, but the interface and version compatibility between components must be managed. Module availability and loading depend on kernel configuration, support and security policy; live replacement is not guaranteed. No module loading procedure is part of this lesson.

```text
                 USER SPACE
                  application
                      |
================ privilege boundary ================
                 KERNEL SPACE
    +----------------+       +------------------+
    | built-in core  |<----->| loaded driver    |
    | scheduler etc. |       | module (example) |
    +----------------+       +------------------+
                     common privileged domain
================ hardware interface ===============
                     controller
```

The two boxes show component separation, not automatically separate protection domains. Internal API contracts can reduce maintenance complexity, but a bug in a privileged module may still affect the kernel. A component may be small yet have substantial authority. Conversely, a large user-space service may have restricted direct access to the rest of the system.

### 5.2 Two independent architectural dimensions

| Design example | Placement of selected services | Organization |
|---|---|---|
| Monolithic teaching design | Many services inside kernel | Could be built together but logically separated |
| Modular monolithic design | Many services inside kernel | Built-in and/or supported separately loadable components |
| Microkernel teaching design | Minimal core mechanisms privileged; selected services outside | Services can be independently organized and maintained |
| Hybrid/implementation-specific design | Mix of placement choices | Can be modular or otherwise structured |

This table is not a set of four mutually exclusive categories. Ask first about placement, then about component organization. The phrase modular monolithic is consistent: one label identifies a privilege-placement strategy and the other identifies an implementation strategy. A microkernel-based system can also be highly modular. Never infer privilege or process isolation merely from a file extension, source directory or module name.

## 6. Microkernel architecture

### 6.1 Core mechanisms and separated services

A microkernel approach aims to retain a relatively small core of mechanisms in kernel space and move selected higher-level responsibilities into separately protected services. Typical core mechanisms include scheduling, address-space control and IPC. Depending on design, a filesystem or driver service may execute in user space. Exact assignments vary; there is no universal count of facilities permitted in a microkernel.

A user-space file server can receive requests at an IPC endpoint, perform permission checks and return responses. A driver server can have specifically authorized access to a device, rather than the unrestricted authority of a typical kernel-mode driver. The core kernel enforces access to memory and endpoints and coordinates execution. A server can request the kernel's services when needed. Some microkernel systems grant authority through capabilities: conceptually, an unforgeable reference or token mediated by the system that confers specified rights to an object. Capability implementation and security proofs are beyond this lesson.

If a file server and driver server are separated into distinct address spaces, memory protection can prevent a mistaken ordinary store in one server from directly modifying private memory in the other, under the assumed mappings. Authorized shared buffers, device access and protocol effects still require careful design. In particular, DMA access has its own protection considerations (Module 07); the fact that driver code is in user space is not alone proof that all device-originated memory accesses are restricted.

### 6.2 Original comparative architecture diagram (MODEL)

```text
MONOLITHIC / MODULAR EXAMPLE          MICROKERNEL EXAMPLE (conceptual)
 user apps                            user apps   file server   driver server
    |                                       \        |          /
---- boundary ----                    ------------ boundary ------------
 scheduler | memory | filesystem       core scheduling / memory / IPC
 drivers (possibly loadable modules)                     |
    |                                                 hardware
 hardware
```

Read the left side first: requests enter a kernel containing the filesystem and drivers. Read the right side: the core is privileged while the application, filesystem service and driver service are in user space. The three user-space actors are not intended to share a single protection domain. The arrows represent permitted interfaces to the core. Hardware access still needs appropriate authorization; a user-space driver may interact through an explicitly granted mapping or other permitted interface. The diagram is conceptual, not an exact description of seL4, Linux, macOS or Windows.

### 6.3 Advantages and limitations

Separating services can reduce the amount of code with broad privileged authority and can contain some memory failures in a user-space process. Independent restart of a failed service may be possible when its dependencies and persistent state can be recovered. The design must still handle IPC authorization, failure notification, timeouts, shared-memory synchronization, service initialization and hardware ownership. A failed file server can block the work of healthy clients until recovery. Restarting the server may not recover already accepted operations or establish correct filesystem state.

More service interactions can involve additional controlled entries, message transfer, scheduling, and locality effects. This may introduce latency or resource overhead, but efficient IPC, shared buffers, batching and careful service design can mitigate it. Actual results depend on implementation and workload; a microkernel design is neither inherently too slow nor inherently faster. Smaller privileged code can simplify some assurance work, but it is not proof of whole-system security or correctness.

## 7. File-read workflows and crossing-count models

### 7.1 Define the model before counting

We will count a **conceptual directed user/kernel boundary crossing** each time the execution location in a specified path changes between user mode (U) and kernel mode (K). We will separately count a **logical request or reply leg** between two user-space actors. A leg in this example is mediated by the kernel. An in-kernel call is a transfer between kernel components and does not itself add a U/K crossing. A hardware event is not a user-space server. A change from one user process to another is a change of execution context, not an additional crossing beyond the explicitly listed path.

Assumptions (MODEL): one logical CPU for simplicity, authorized read, no additional setup calls, no interrupts, page faults or retries counted, no overlap, all required IPC recipients ready at delivery, and the illustrated path contains the complete conceptual entry/return sequence being counted. The count describes this chosen sequence, not the number of actual CPU mode changes or native system calls in a real implementation. A real device miss could require asynchronous completion and scheduler activity; we deliberately omit those from this path ledger.

For a path containing $m+1$ nodes with mode labels $p_0, p_1, ..., p_m$, count one crossing at edge $i$ if $p_{i-1}$ and $p_i$ differ; otherwise count zero. Sum over all $m$ edges. A round trip that starts and ends in user mode has an even number of such crossings. That is a useful consistency check for this two-mode representation, not a proof that the path itself is complete or physically accurate.

### 7.2 Monolithic teaching path

An application calls an API which enters the kernel. The kernel authorizes the request. Its filesystem code locates data; in this teaching example the driver component supplies a result. The filesystem completes the request and the kernel returns to the application. The device/controller interaction itself is abstracted inside the driver operation (not counted as a user/kernel transition).

```text
A(U) -> entry(K) -> filesystem(K) -> driver(K)
     -> filesystem(K) -> return handler(K) -> A(U)
```

| Edge | From mode | To mode | Crossings |
|---|---|---|---:|
| A to entry | U | K | 1 |
| Entry to filesystem | K | K | 0 |
| Filesystem to driver | K | K | 0 |
| Driver to filesystem | K | K | 0 |
| Filesystem to return handler | K | K | 0 |
| Return handler to A | K | U | 1 |
| Total | — | — | 2 |

CALC: six directed edges, two mode changes, zero user-space IPC legs in this chosen path. A different in-kernel path can perform more internal calls without adding another U/K crossing. If the kernel returns to user space and the application later makes another request, count the new entries and returns in that new trace. Do not assert that every real monolithic read takes exactly two mode changes.

### 7.3 Microkernel teaching path

Let A be the application, F a file server, D a driver server, and K the core kernel. Each of A, F and D has a separate user protection domain. F validates the file-service request; D has the authorized device access needed for its role. Assume the kernel mediates every IPC leg, and each leg is represented as sender U → K → recipient U. No extra work, device interrupt or scheduler detail is shown. D's actual hardware operation is abstracted as local work.

```text
A(U) -> K -> F(U) -> K -> D(U)
                         |
                  result available
                         |
A(U) <- K <- F(U) <- K <- D(U)
```

| Leg | Logical direction | Expanded mode sequence | Crossings |
|---|---|---|---:|
| 1 | A requests file from F | U → K → U | 2 |
| 2 | F requests data from D | U → K → U | 2 |
| 3 | D replies to F | U → K → U | 2 |
| 4 | F replies to A | U → K → U | 2 |
| Total | 4 logical IPC legs | — | 8 |

CALC: 4 × 2 = 8 conceptual U/K crossings. The number of logical IPC legs is 4, not 8. Each leg goes between different actors in this simplified design, but the real scheduling path and number of context switches depend on implementation and runnable state. A synchronous request can block the sender; a reply may be followed by scheduling later, not immediate execution. IPC can fail, so actual systems need error and lifetime rules. This is an architecture trace, not a complete transport protocol.

### 7.4 Cache-hit variant

Suppose F can respond directly from a valid cached result without contacting D. In the same teaching microkernel path, A → K → F → K → A. There are two logical legs and four conceptual crossings. Reducing cross-domain requests changes the count, even though the service placement has not changed. In the monolithic example, a cache hit can omit the driver call while leaving the illustrated two crossings unchanged. Caching can save device latency as well as some service interactions, but only if the cached result is valid under the design's data-consistency rules.

| Teaching path | Logical IPC legs | U/K crossings |
|---|---:|---:|
| Monolithic driver path | 0 | 2 |
| Monolithic cache path | 0 | 2 |
| Microkernel driver-server path | 4 | 8 |
| Microkernel file-server cache path | 2 | 4 |

### 7.5 Optional elementary cost calculation (MODEL, not benchmark)

To understand why extra edges might matter, use a deliberately artificial serial cost ledger. Assume every conceptual crossing contributes an identical modeled 1 microsecond, and all non-crossing work totals 20 microseconds for either design. No overlaps, no other IPC costs, no device waits. These are fictional numbers selected for arithmetic, not performance evidence. Under this assumption the monolithic path costs 20 + 2 × 1 = 22 microseconds, and the microkernel driver path costs 20 + 8 × 1 = 28 microseconds. The difference is 6 microseconds. In the cache-path variant under the same artificial non-crossing cost, the microkernel path totals 24 microseconds.

If the non-crossing work for the microkernel driver path instead totals 10 microseconds (for example, due to some unspecified implementation difference), its artificial total is 18 microseconds, less than 22. This is a mathematical demonstration that crossing counts alone cannot rank total elapsed performance, not a claim about any actual implementation. Do not interpret the hypothetical values as CPU measurements, an IPC benchmark or latency specifications. Advanced modeling and measurement are deferred.

## 8. Failure containment and recovery

### 8.1 Two hypothetical failures

Scenario A: a kernel-mode driver accidentally corrupts a shared privileged data structure. In the monolithic/modular teaching design, this can affect the filesystem, scheduler or other kernel services because they share a privileged domain. Outcomes may include an error, an unusable device, inconsistent state, or a system-wide crash depending on the fault and protections. A module being separately built does not prove it can be isolated or replaced safely after corruption. Recovery may require a system-level recovery procedure. Do not simulate this failure on a real machine.

Scenario B: a user-space file server crashes in a microkernel teaching system. Assume the kernel and driver are healthy, the server is in a separate address space, and memory rights are correctly enforced. The application may remain alive, but a pending read can fail or wait according to the IPC protocol. An independent service manager could restart the server if the system has such a manager and recovery support. It must reestablish IPC endpoints, restore or validate state, recover device ownership if necessary, and ensure requests are not lost or incorrectly repeated. A new PID or a responding endpoint is not enough to establish that the service has recovered all work.

```text
file server F fails (separate domain)
        |
        +--> kernel remains healthy?  assumed yes in this MODEL
        +--> client memory intact?    assumed protected private mappings
        +--> read succeeds?           UNKNOWN; protocol may report failure
        +--> service restarted?       only if suitable supervision exists
        +--> state correct?           requires validation and recovery
```

The phrase blast radius means the set of components, requests or users affected by a failure. A smaller directly corruptible memory domain can still have a large operational blast radius if a critical service is unavailable to many clients. Distinguish direct memory access, dependent-service availability, security and persisted-state correctness.

### 8.2 Recovery comparison

| Question | Privileged driver failure model | Isolated user server failure model |
|---|---|---|
| Can unrelated memory be directly corrupted by the assumed failing code? | Potentially within privileged domain | Restricted by mappings and authorized accesses |
| Is continued operation guaranteed? | No | No; kernel survival assumed only in this scenario |
| Can the component be restarted independently? | Depends on safe lifecycle and state; not inferred from modularity | Possible with suitable supervisor and recovery protocol |
| Can a pending read be lost or incomplete? | Yes, depending on fault | Yes, depending on IPC and recovery |
| Does successful restart guarantee persistent state correctness? | No | No |

The principles from L06, L12, L13 and L14 still apply: observe actual result, check identity, separate acceptance from completion, and establish cleanup and persistence independently. Recovery is a system design responsibility rather than a property that automatically follows from an architectural label.

### 8.3 Security and trusted components (I)

A trusted computing base is the hardware and software on which a stated security property depends. For an isolation property it may include CPU protection, kernel enforcement and components with authority to change the relevant policy. For confidentiality of data deliberately sent to a file server, that server may also be trusted. The base depends on the property being evaluated; a smaller kernel is not necessarily the entire trusted base. Reducing unnecessary privilege can be beneficial, but service permissions, dependencies, configuration, hardware, updates and application behavior also matter. Even a proof about a particular kernel property under defined assumptions does not certify every service or the complete deployment.

## 9. Real kernel examples and terminology

| Kernel / environment | Appropriate introductory description | Important qualification |
|---|---|---|
| Linux kernel | Monolithic-style with modular component support | Many OS services are privileged; ordinary Linux distribution services and apps still run in user space |
| seL4 | Microkernel providing core protected mechanisms | A full useful system requires additional components; verification claims have a defined scope and assumptions |
| XNU (macOS/Darwin) | Commonly described as hybrid; integrates Mach-related, BSD and I/O Kit responsibilities | Significant services execute within the kernel; not a pure diagram of separated user servers; archived architectural descriptions do not specify every current implementation |
| Windows NT-family kernel architecture | Often described as hybrid or implementation-specific | Core components and many drivers execute in kernel mode; some drivers and services run in user mode; placement matters more than taxonomy |

Linux is not made a microkernel merely by supporting loadable drivers. seL4 is a microkernel, not by itself a complete general-purpose desktop OS or a certificate for all systems built on it. The XNU name refers to the kernel, not the entire macOS user-space environment. Windows has a user/kernel protection model, and many kernel services reside in privileged space; saying hybrid is not a substitute for identifying actual driver placement and relevant interfaces. The hybrid term is descriptive and not a formal classification with one universally accepted test. Avoid claiming all macOS or Windows components fit a pure category.

Compare this table with L02. A kernel's organization is independent of whether application APIs are POSIX-like or native Windows APIs, whether binaries match the instruction-set architecture, or whether the OS has a graphical desktop. The interface and deployment support must be investigated separately.

## 10. Engineering trade-offs and selection

| Dimension | Monolithic/modular teaching arrangement | Microkernel teaching arrangement |
|---|---|---|
| Privileged code | Many service responsibilities in kernel | Selected services outside smaller core |
| Communication | Internal function interfaces can avoid some IPC | Explicit kernel-mediated IPC between separated services |
| Fault containment | Privileged-component corruption may affect other kernel state | Separate domains can contain some direct memory corruption |
| Extensibility | Modules and interfaces may ease configuration and maintenance | Separately organized services may ease targeted changes |
| Maintainability | Requires disciplined internal interfaces and synchronization | Requires disciplined message contracts and lifecycle coordination |
| Performance | Potentially fewer intermediate crossings; still workload-dependent | IPC and scheduling overhead possible; optimization can change results |
| Security | Kernel access checks and hardening needed; privileged modules add authority | Reduced broad authority possible; service permissions and dependencies matter |
| Compatibility | Depends on actual drivers, APIs, vendor support and versions | Depends on service ecosystem, hardware support and integration |
| Recovery | Depends on component fault, supervision and system state | Independent service restart may help if protocol and state recovery exist |

No single choice is optimal for every workload. For a supported enterprise ML server, available GPU drivers, supported libraries, operational tooling, vendor updates, observability, security policy and reliability requirements can outweigh a preference for a particular taxonomy. For an embedded control product with a strict isolation requirement, separated services may be attractive, but evidence of hardware support, correct authority assignments, timing behavior and recovery is necessary. Do not recommend an OS change for a real system solely on these examples.

A backend service that waits on storage may be limited by device and application behavior rather than the crossing count. Data loading uses OS file interfaces, cached I/O and device support. MLOps and inference serving require process isolation, supervision, compatibility and graceful shutdown. Platform engineers and SREs need to understand the fault domain before choosing incident recovery steps. Agent and model-serving systems also use service boundaries and IPC, but application-level microservices are not microkernels: the analogy concerns separation and communication, not processor privilege or kernel architecture.

## 11. Guided paper-based activity

### 11.1 Setup and safety

Use paper, a pencil and optionally a calculator. No live monitoring is required, and no hardware or software modifications are permitted. Read the module's safety guide in [README](README.md). Use fictional service labels A, F, D and K. Mark all results MODEL/CALC. Do not inspect kernel memory, build/load/unload modules, stop services or deliberately cause a fault. If you encounter a real system issue, stop the activity and seek authorized support; use the supplied fictional case instead.

### 11.2 Activity A — Place services

1. Draw a horizontal user/kernel boundary on each of two pages.
2. On the monolithic page place A above and scheduling, memory management, filesystem and driver below the boundary. Put a dashed component box around the driver and label it loadable module (hypothetical). Label the whole lower region privileged domain.
3. On the microkernel page place A, F and D in three separate boxes above the boundary. Label core scheduling, address-space control and IPC below it. Mark hardware below the kernel and draw permitted hardware-access interfaces. Do not draw unapproved arrows between private user address spaces.
4. In both diagrams label the path for an authorized file read and the return path. Mark where permission is checked. In the second diagram label each IPC leg. The core can enforce endpoint rights; the file server can also enforce file-level policy.
5. Independently recount each edge that changes U/K mode using the rule in §7. Compare the full driver-server and cache variants.

Expected check: A, F and D are separate user domains in the second model; the hypothetical loadable module in the first remains kernel-privileged. Counts are 2 and 8 in the specified full paths, 2 and 4 in the cache variants. Explain why counts cannot be generalized.

### 11.3 Activity B — Failure cards

Create two cards: privileged driver writes invalid protected state; isolated F terminates while a request is pending. For each, identify the failing domain, affected direct memory accesses, dependent clients, possible failure reporting, restart requirements and one unknown. Then change the second scenario so A and F share an authorized writable buffer. Explain what new coordination or corruption risk exists without treating all memory as shared. Do not claim kernel survival if the scenario has not stipulated it.

Expected check: distinguish direct protection from service dependency. Shared buffers expand permitted access to that region and require synchronization and validation. A supervisor needs a safe recovery protocol and actual result verification. A crash never proves successful persistence.

### 11.4 Activity C — Architecture decision record

Choose a fictional workload: a desktop with broad peripheral support, or a controller with strong separation requirements. Write the required capabilities, candidate architecture, two benefits, two risks, evidence required before selecting the actual platform, and a condition that would reverse the decision. A valid choice is conditional on assumptions, not a statement of universal superiority.

Read the parent module's authoritative learning-resource register for the introductory microkernel, kernel-module and Darwin architecture entries at overview depth. Record the titles/sections you consulted in your private learning notes. Do not follow build, installation, debugging or module-management procedures. If the reference cannot be accessed, record that limitation rather than inventing a reading record.

## 12. Independent practice

Attempt all five exercises before consulting the answer guidance. Write the assumptions, your trace, a consistency check and one uncertainty for each applicable exercise.

### Exercise 1 — Two-dimensional classification

A system places scheduling, file handling and drivers within a single privileged kernel. Some drivers are independently built components admitted by kernel policy. A desktop utility executes in a private user address space. Classify the kernel placement and organization separately. Does independently built mean independently protected? Draw and label each domain.

### Exercise 2 — Recount the path

A microkernel-style MODEL uses A, F and a metadata service M, each in a separate user domain. A sends F a request; F asks M; M replies; F replies to A. Each logical leg follows U → K → U. Count IPC legs and U/K crossings. If F later responds using its own valid metadata cache, recount. Using a hypothetical crossing cost of 2 microseconds and fixed non-crossing work of 30 microseconds, calculate the serial modeled totals. State two omissions.

### Exercise 3 — Authority and failure

A hypothetical kernel driver is replaced by a user-space server with restricted device authority. It shares a writable region only with a client and crashes halfway through a request. Explain what is protected, what is potentially affected, why the pending result is uncertain and which recovery steps are needed. Is service-level failure evidence of kernel corruption?

### Exercise 4 — Platform labels

Evaluate four statements: (a) Linux supports modules, therefore Linux is a microkernel. (b) seL4 is itself a complete desktop OS. (c) XNU contains significant Mach/BSD/I/O Kit kernel responsibilities, so not every service is an isolated user process. (d) Windows can have both user-mode and kernel-mode drivers. Correct false claims and qualify the true ones. Explain why the desktop API does not determine kernel placement.

### Exercise 5 — Compare a decision

A fictional model-inference appliance requires a particular accelerator driver, short request latency and a reliable update process. A candidate microkernel system has promising separation features but unverified device support. A candidate modular monolithic OS has supported drivers but a larger privileged fault domain. Write a conditional recommendation and a test/evidence plan without actually changing any system. Include two trade-offs for each design and one limitation per design.

### Answer guidance (open only after completing the exercises)

1. Monolithic-style placement plus modular organization. The user utility is separate; independently built kernel drivers are not automatically separate user protection domains.
2. Four logical IPC legs, eight conceptual crossings; cached case two legs and four crossings. Full modeled cost = 30 + 8 × 2 = 46 microseconds; cached cost = 30 + 4 × 2 = 38 microseconds. Difference = 8 microseconds under stated assumptions. Real cache work, transport cost, context switches, contention, interrupts and external waits may change; at least two omissions must be explained.
3. Correctly enforced private mappings restrict direct access beyond the authorized region. The shared region may be inconsistent, dependent clients may wait or fail, and device authority can have further effects. Need failure detection, endpoint recovery, state and resource validation, safe retry/cancellation and confirmation of application result. The crash alone is not proof of kernel corruption.
4. (a) false: Linux is modular monolithic; (b) false: seL4 is a microkernel on which systems can be built; (c) and (d) true at introductory scope, not exhaustive descriptions of all releases or driver types. Application API and architecture classification concern different layers.
5. A supported monolithic system may be a reasonable initial candidate if the required accelerator stack is validated and risks managed; a separated-service design may become preferable if hardware and timing support, safety properties and lifecycle support are demonstrated. Evidence could include supported configuration and driver versions, architecture/permission documentation, controlled performance tests in later authorized environments and recovery/upgrade validation. No actual performance or security ranking is established by the prompt.

## 13. Common mistakes and diagnostic reasoning

| Mistake | Correction |
|---|---|
| Monolithic means all OS code and all apps execute in the kernel. | The term describes substantial kernel service placement; user-space applications and services remain. |
| Monolithic means one source file and no internal APIs. | Internal modular components and interfaces can coexist with common privileged placement. |
| Modular means microkernel. | Modularity is distinct from protection-domain placement. |
| A separately loaded kernel module runs as an ordinary user process. | A loaded kernel component remains privileged in the conventional Linux model. |
| A microkernel contains no scheduler or memory mechanisms. | Core mechanisms are commonly privileged; exact design varies. |
| User-space driver means unrestricted hardware access is impossible in every case. | Authorized mappings and devices can have significant authority; check actual protections. |
| Every IPC call causes a fixed number of context switches. | Scheduling, IPC implementation and readiness determine actual behavior. |
| Eight crossings means eight native system calls. | Counted edges are a specific conceptual path, not syscall events. |
| A smaller kernel guarantees complete system security. | The property, trusted components and assumptions matter; user services also need security. |
| A server restart proves data is correct. | Verify readiness, result, resource state and recovery independently. |
| Microkernels are always slower or faster. | Measure comparable workloads on supported implementations; overhead alone does not determine total time. |
| All Windows and macOS subsystems are classified by one simple label. | Qualify hybrid descriptions and examine placement and authority. |

## 14. Independent assessment and mastery gate

### 14.1 Knowledge questions

Without notes, answer the following in your own words. Draw rather than merely describe where requested.

1. Define kernel, complete OS and kernel architecture. Explain why the terms differ.
2. Distinguish privilege, protection domain and fault domain.
3. Draw the monolithic/modular architecture and label filesystem, driver, core, user applications and the privilege boundary.
4. Draw a conceptual microkernel architecture with separate file and driver servers, a core and explicit IPC arrows.
5. Explain why loading a module does not automatically create user-process isolation.
6. Compare one authorized file request path in each design. Distinguish internal interfaces, logical IPC legs, mode crossings and context switching.
7. Give two trade-offs and one limitation for each arrangement. Explain why separate protection domains do not guarantee client availability.
8. Classify Linux and seL4 correctly, and qualify XNU and Windows NT-family descriptions.
9. Describe the recovery policy needed after a file server crashes. State what remains unknown after restart.
10. Explain why a hypothetical timing result or smaller trusted kernel does not establish universal performance or security.

### 14.2 Fresh calculation and architecture assessment

Use this separate MODEL, not the worked examples: application U requests an authorized resource from service S in its own user protection domain. S contacts separate service T and also separate service V in series. Each request is followed by its reply before the next request; S then replies to U. Every logical leg crosses user → kernel → user exactly as modeled. In an alternative monolithic arrangement, all three service responsibilities execute inside a single privileged kernel, and the path enters once and returns once. Assume no extra entries, interruptions or retries, and no overlapping work. Draw both paths with directions and all mode labels. Count the legs and conceptual crossings; if V can be skipped after a validated cache hit, recompute the counts. Explain whether this changes architecture classification. Finally assume T fails before sending its reply. Identify at least one recovery requirement and one UNKNOWN outcome. No performance measurement is required.

Keep your independent answer before comparing: full microkernel path has six logical legs (U→S, S→T, T→S, S→V, V→S, S→U) and twelve conceptual crossings. Skipping V leaves four legs and eight crossings. The alternate monolithic path has two crossings and no logical IPC legs between separate user-space actors in this model. Cache use does not change the privilege placement. A failure requires defined error handling or timeout, identity/endpoint recovery and state/result validation; pending operation outcome is UNKNOWN without more evidence.

### 14.3 Mandatory mastery criteria (0–2 scale)

| Criterion | Score 2 — independent demonstration |
|---|---|
| C1 — Architecture diagrams | Two accurate diagrams with distinct placement, boundaries, IPC and an explicitly privileged loadable module |
| C2 — Architectural classifications | Correct Linux and seL4 descriptions; qualified XNU and NT descriptions; independent explanation of modularity versus isolation |
| C3 — Request-path reasoning | Fresh path and cache counts correct; distinguishes logical IPC legs, mode transitions and scheduling; explicitly states assumptions |
| C4 — Trade-offs and limitations | Two trade-offs and one limitation per arrangement; correct conditional failure/recovery analysis, no universal security/performance claim |
| C5 — Evidence and safety | All fixtures labeled MODEL/CALC; unknowns explicit; no unsafe real module/driver changes or invented observations; complete learning record |

Score 0 for absent or incorrect demonstration, score 1 for partial or assisted demonstration, score 2 only for a correct independent explanation and calculation. Require all five at 2 before considering the lesson mastered. A correct copied diagram is insufficient. Incorrect boundaries, conflation of modular and microkernel, incorrect crossing counts, universal security guarantees, or proposed unsafe experiments must be remediated regardless of other scores.

If you have read the assessment key first, replace V with two distinct additional services, each with a request and a reply, derive new counts and have the trace checked independently. If a classification was wrong, revisit §4–6 and redraw both models without labels before adding the labels from memory. If fault and protection domains were confused, revisit L03, L12 and L14, and write one memory-protection claim and one availability claim separately. Reattempt the relevant criterion on a fresh example. Do not claim mastery until the evidence is assessed.

## 15. Learning records and downstream handoff

Complete the L18 entry in [learning-notes.md](learning-notes.md): date and attempt; prerequisite recall; your explanation and two diagrams; your crossing-count ledger; one predicted fault outcome, one explicit uncertainty and one trade-off; evidence label and private record of reading; independent check; five scores; remediation if needed. Mark native kernel observation not exercised. Retain only your redacted or fictional records. The exercises do not establish system benchmarking, hardware compatibility, formal verification or live administration competency.

O09 and project AC11 require the two diagrams with explicit privilege boundaries, architectural trade-offs and the modularity distinction. Review your earlier [kernel privilege lesson](03-kernel-user-space-and-privilege-modes.md), [system-call lesson](04-system-calls-and-hardware-access.md), [IPC lesson](12-interprocess-communication-pipes-shared-memory-and-sockets.md) and [service lifecycle lesson](14-services-daemons-and-background-jobs.md) where needed. Revisit [platform distinctions](02-windows-linux-macos-and-unix-like-systems.md) before interpreting implementation labels.

This is the final theoretical lesson of Module 08. Completing it does not complete the module. Complete or remediate the prior theoretical gates before laboratory work. The next scheduled file is [Labs/README.md](Labs/README.md), followed by the guided laboratory, independent practice, assessed project and module-level review in the prescribed sequence. The lab README and later project/review files may not yet be present in a sequentially developed copy of the curriculum. Wait for the appropriate study instructions; do not start new experiments independently. Kernel source, system programming, memory-management implementation, device-driver development, microkernel design and formal verification remain deferred.
