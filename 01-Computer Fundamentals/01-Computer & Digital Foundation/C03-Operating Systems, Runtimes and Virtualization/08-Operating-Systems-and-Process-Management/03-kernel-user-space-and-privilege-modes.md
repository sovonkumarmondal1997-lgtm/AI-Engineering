# 03 — Kernel, User Space, and Privilege Modes

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/` (Stage 0)  
**Category:** `C03-Operating Systems, Runtimes and Virtualization/`  
**Module:** `08-Operating-Systems-and-Process-Management/`  
**File:** `03-kernel-user-space-and-privilege-modes.md`  
**Lesson:** L03 — Protection boundaries and controlled execution  
**Version:** 1.0 — reviewed instructional-design baseline  
**Module outcome:** O01 (contributes to mastery with L01–04)

## 1. Introduction: why applications cannot control everything

Imagine that an editor, a web browser and a data-processing application are running on the same computer. They use the same physical CPU, RAM and devices. The editor may hold an unsaved document in memory. The browser may hold a different document. If either application could freely overwrite all physical memory or reconfigure the processor's protection settings, an ordinary programming mistake could damage the other application or the operating system itself.

Modern general-purpose operating systems (OSs) use a combination of hardware-supported protection and software authorization to limit such interference. The kernel configures and manages important protections. The processor enforces relevant instruction and memory-access restrictions. Applications execute ordinary instructions directly, while requesting OS services when they need operations outside their permitted authority.

The goal is not to prevent applications from using hardware. The goal is to make their use of shared resources controlled, predictable and subject to appropriate permissions. The same CPU can execute application code at one moment and kernel code at another. There is no requirement for a separate physical CPU or RAM chip for each protection domain.

### 1.1 Learning objectives

By the end of this lesson, independently demonstrate that you can:

1. Distinguish the kernel, user space and kernel space in a protected general-purpose OS.
2. Distinguish a CPU privilege mode from an account's administrative privileges and an application's authorization to access an object.
3. Explain how the kernel configures memory protection and how the CPU checks permitted accesses.
4. Draw two process address spaces, their protected relationship to the kernel and their use of common physical hardware.
5. Explain why the same virtual address in different processes need not identify the same physical memory.
6. Distinguish private memory from deliberately shared memory and explain why sharing does not remove access controls.
7. Trace a permitted file-access request, an access violation in a paper model and a return to application execution.
8. Distinguish ordinary function calls, privilege-mode transitions and switches between execution units.
9. Classify six events according to their execution domain and authority requirements, without proposing unsafe experiments.

### 1.2 Depth contract

| Depth | Expected knowledge |
|---|---|
| M — Master now | User/kernel boundary, processor mode versus account authority, process isolation, private versus authorized shared memory, controlled service request, six-event classification, mode transition versus context switch |
| I — Introductory awareness | Architecture-dependent privilege levels, exceptions, explicitly authorized device mappings, drivers in different protection domains, limitations and overhead |
| D — Defer | Page-table implementation and detailed virtual memory (Module 09), system-call mechanics (L04), scheduling and context-switch details (L08–09), IPC mechanisms (L12), kernel architecture taxonomy (L18), device-driver development, kernel programming, exploit engineering and production hardening |

All required exercises are analytical and paper-based. No programming, debugging, administrative access, new software, hardware changes or inspection of another application's memory is required.

## 2. Prerequisites and foundational recall

Review the following concepts before beginning. The earlier curriculum establishes the intended prerequisites, not proof that you have already mastered them.

| Source | Recall required | Connection to this lesson |
|---|---|---|
| `04-CPU-Organization-and-Instruction-Execution/` | CPU instruction, register, program counter, execution context, ISA | The CPU executes instructions and can restrict particular operations based on its execution state. |
| `05-Memory-Architecture-and-Hierarchy/` | Address, address space, RAM, memory hierarchy | A program-visible address is not necessarily a direct physical RAM address. |
| `07-Motherboard-Buses-Devices-and-System-Boot/` | Device controller, driver, memory-mapped I/O (MMIO), boot handoff, interrupts | Hardware access and protection configuration are coordinated by system software. |
| [L01](01-what-an-operating-system-does.md) | OS responsibilities, abstractions, kernel, resource coordination | The protection boundary supports isolation and controlled sharing. |
| [L02](02-windows-linux-macos-and-unix-like-systems.md) | OS family, ISA, API, platform differences | Different processors and OSs express the same broad protection goals using different mechanisms. |

### 2.1 Readiness check

Answer without notes; then check the explanations.

1. What does a CPU register hold? — A small piece of processor execution state or data, according to the register's purpose.
2. What does a program counter represent? — An instruction execution location according to the processor architecture.
3. What is a memory address? — An identifier for an addressable location in a specified address space.
4. What is a device driver? — Software that mediates operations with a device or device class through the OS's supported interfaces.
5. Is the complete OS identical to its kernel? — No. The complete environment also includes user-space components and tools.
6. What is an instruction set architecture (ISA)? — The programmer-visible machine interface, including instructions and relevant architectural state.

If any answer is unclear, revisit the corresponding prerequisite and explain it with a different example. In particular, do not proceed while confusing an address with a physical memory chip or confusing an OS with its graphical desktop.

## 3. Fundamental terminology: three different questions

A common beginner mistake is to mix up where software executes, what the CPU permits and what an application is allowed to request. Treat these as separate questions.

| Term | Meaning | Question answered |
|---|---|---|
| Kernel | Core OS software responsible for essential protected operations and resource management | Which software manages the system's protected mechanisms? |
| User space | The memory/execution domain available to ordinary application code and user-space components | Where does ordinary application code operate? |
| Kernel space | The protected memory/execution domain containing kernel code and data in this conceptual model | Which OS state is protected from ordinary user-mode access? |
| CPU privilege mode | A processor-defined execution state that constrains instructions and resource access | What may the currently executing instruction do? |
| Account privilege | An OS-level right assigned to a user or security identity | What operations may this identity request under OS policy? |
| Authorization | A decision about whether an actor may perform a specified action on a specified object | Is this particular request allowed? |
| Process isolation | Mechanisms that restrict direct access to another process's private resources | May this process directly reach another process's private memory? |

A process is an OS-managed running-program environment. A thread is an execution unit within it. The terms are introduced here only to describe protection and execution; L05–07 teach them in detail. A process is not itself a CPU privilege mode. A thread may enter the kernel through an approved interface and later return to user execution.

### 3.1 A simple analogy and its limits

Consider a shared office. Each employee has a workspace, shared facilities are available under rules, and a facilities manager can access restricted equipment. An employee may submit a request to the manager, who checks whether the request is allowed. Giving an employee permission to book a room does not give that employee unrestricted access to the building's electrical controls.

In the computer, the workspaces loosely represent process address spaces, the restricted equipment represents protected resources and the manager represents kernel services. Unlike an office rule enforced only by people, processor privilege and memory protections are enforced by hardware configured by system software. The analogy does not mean that the kernel performs every ordinary application instruction, nor that the kernel is a separate physical computer.

## 4. User space and kernel space

### 4.1 User space

Typical desktop applications, language runtimes, user-space libraries and many OS services execute in user mode. They can perform arithmetic, manipulate their permitted memory and invoke other user-space code without asking the kernel to perform every instruction.

User space is not one giant unrestricted shared memory area. Each process generally has its own virtual address space with permitted mappings. Different processes may have private memory, controlled shared memory or shared read-only code. Each mapping can have different access restrictions. A service running in user space may still possess significant OS-level rights; user-space placement alone does not mean that the service is untrusted or powerless.

### 4.2 Kernel space

The kernel maintains protected state used to implement resource management, memory protection, scheduling and other fundamental services. In the model used here, ordinary application code cannot directly read or overwrite kernel-private memory. Kernel code executes with the authority required for its protected responsibilities.

Kernel code must still validate requests, respect the OS's security policy and handle failures correctly. Privileged execution is not a guarantee of correctness, security or unlimited authority. Hypervisors, firmware, hardware security features and other mechanisms may impose further constraints, depending on the platform.

### 4.3 Original module architecture model

```text
Process A user virtual addresses      Process B user virtual addresses
  [A code/data/stack]                   [B code/data/stack]
            \ permitted call/exception / 
             [kernel mode handler, protected state]
                   | configured protection / drivers
                  CPU + physical memory + devices
```

**Legend and assumptions:** this is a functional model of a protected general-purpose OS, not a physical wiring diagram or a literal memory layout. A and B are distinct processes. Code is executable instructions; data includes application values; a stack contains execution-related information. The diagonal lines denote controlled entry paths, not permission for application code to execute arbitrary kernel instructions. A handler is OS code responsible for responding to a particular entry event. The vertical line denotes OS-controlled hardware interaction and protection configuration. Ordinary permitted instructions and memory accesses can execute directly on the CPU; they do not all travel through the drawn handler. Some kernel mappings may be present in an address space but inaccessible to user mode, or may be separated differently on a particular implementation.

The kernel's protection rules and the CPU's current execution mode work together. Memory protection is not established by drawing a line in RAM. It is established through configured address translation, access attributes and processor enforcement. The detailed implementation is reserved for Module 09.

## 5. Processor privilege modes and account authority

### 5.1 Why hardware privilege exists

Consider the difference between adding two integers and configuring the mechanism that protects memory. Both are ultimately machine operations, but allowing every application to perform the second operation would undermine the system's ability to enforce isolation.

A processor can restrict operations according to its current privilege state. Ordinary instructions may execute at a less privileged level. Certain system-control operations are restricted to an appropriately privileged level. A prohibited operation can cause an architecture-defined exception or other defined handling rather than succeeding as an ordinary access. The precise response depends on the instruction, configuration and architecture.

The kernel uses privileged capabilities to establish and maintain protection. The processor enforces those restrictions during execution. Neither is a substitute for the other: poorly configured protections can fail to isolate resources, and a software permission check alone cannot prevent arbitrary hardware operations if ordinary applications are permitted to bypass it.

### 5.2 Architecture-specific vocabulary (awareness only)

| Architecture context | Example ordinary execution level | Example privileged OS level | Important qualification |
|---|---|---|---|
| Typical x86-64 general-purpose OS | Ring 3 | Ring 0 | x86 defines four architectural privilege levels (0–3); many OSs mainly use 0 and 3. Other facilities and protection rules also exist. |
| Common AArch64 OS configuration | EL0 | EL1 | EL means Exception Level. EL2 and EL3 relate to additional execution environments, including virtualization and firmware/security contexts where implemented. Actual configurations differ. |
| Windows user/kernel conceptual model | User mode | Kernel mode | Most ordinary applications execute in user mode; drivers can be designed for user-mode or kernel-mode execution. |

The third row is an OS-level description, not a third CPU ISA. Do not memorize a single ring number as the universal definition of kernel mode. The Arm and x86 schemes are not interchangeable specifications. The numbered levels are not a numerical measure of trust, performance or how many privileges an account owns.

No instructions for changing processor privilege levels or system-control registers are required in this lesson.

### 5.3 Administrative rights do not make ordinary application instructions kernel-mode instructions

Suppose an editor is started under an administrator account. That account or the application's security identity may be authorized to request more system operations than a standard account. The editor's ordinary application instructions still typically execute in user mode. If it requests a protected service, the OS evaluates the request using its security policy and the applicable identity and rights.

Windows, for example, uses access tokens to represent security identities and rights. Elevation changes the relevant OS-level authorization context; it does not convert every editor instruction into kernel-mode code. Unix-like systems have their own account and privilege models, including privileged identities and more granular mechanisms. The details belong to later security and system-administration lessons.

| Situation | CPU execution mode in the stated example | OS-level authorization |
|---|---|---|
| Standard user's editor adds two numbers | User | No special object access is needed. |
| Administrator's editor adds two numbers | User | Administrative rights are unrelated to this arithmetic. |
| Kernel handles an authorized file request from the standard user's editor | Kernel during protected handler execution | The request may be permitted for the standard user. |
| Kernel handles a denied file request from an elevated application | Kernel during protected handler execution | Specific policy may still deny the request. |

The kernel executes its own trusted handler, not arbitrary application-supplied instructions. A user-mode application can request a kernel service, but it does not thereby acquire unrestricted CPU privilege. A kernel-mode handler also does not automatically grant every requested operation.

## 6. Process isolation and address spaces

### 6.1 Address translation intuition

A virtual address is an address interpreted in a process's execution environment. A physical address identifies a location in the physical address space; for the following examples we assume the mapped locations are in RAM. A mapping describes how a virtual region corresponds to its underlying storage and what accesses are permitted. The memory management unit (MMU) is the processor hardware involved in translating memory addresses and applying relevant access checks in this model.

The OS manages mappings and protection attributes. The processor uses the current translation context and access attributes to translate and check accesses. A program may read or write an already mapped, permitted location without a system call for every byte. If a mapping or permission does not allow an operation, hardware can raise a fault for OS handling. Faults can have legitimate recoverable causes; an exception is not automatically a security attack or a permanent application failure.

### 6.2 Private memory: same address, different backing

The following numbers are fictional labels for an educational byte-addressed model. They are not real addresses from any running application. Assume the listed locations are mapped into RAM, and each process has read/write access only to its own private mapping.

| Process | Virtual address (decimal) | Physical RAM address (decimal) | Initial byte value | Permission |
|---|---:|---:|---:|---|
| A | 1000 | 8000 | 12 | Read/write by A through this mapping |
| B | 1000 | 9000 | 35 | Read/write by B through this mapping |

```text
A: virtual 1000 -- A's permitted mapping --> physical 8000 [12]
B: virtual 1000 -- B's permitted mapping --> physical 9000 [35]

                       same RAM system
                   different mapped locations
```

A writes the value 20 to virtual address 1000. Under the declared model, its mapping selects physical address 8000. B's mapping still selects physical address 9000, whose value remains 35.

| Step | A's byte | B's byte |
|---|---:|---:|
| Initial | 12 | 35 |
| A writes 20 to its own address 1000 | 20 | 35 |
| B reads its own address 1000 | 20 | 35 |

B reads 35, not 20. The equality of the virtual address numbers does not imply equality of the physical locations. Nor does it imply that A can target B's private memory by changing the number in its own memory-access instruction.

If A supplies an address that is not accessible through its mappings, the processor checks the attempted operation under the configured rules. In the stipulated prohibited-access case, the operation cannot modify B's private byte. A fault may be delivered to OS handling. Depending on the situation, the OS may report an error or terminate the offending application, among other possible outcomes. No actual prohibited access should be attempted.

### 6.3 Deliberately shared memory: different addresses, same backing

Now change the assumptions. The OS has authorized both processes to map the same shared region with read/write permission, and the examples execute sequentially with no concurrent modification. A and B retain their separate private mappings. Only the extra shared region is deliberately common.

```text
A: virtual 2000 -- authorized shared mapping --+
                                                +--> physical 9500 [7]
B: virtual 3000 -- authorized shared mapping --+
```

Initially the shared byte is 7. A writes 9 through its permitted shared mapping. B subsequently reads the corresponding shared byte, obtaining 9 under the simplified sequential model. Their virtual addresses are different, but both designate the same shared backing.

| Question | Private example | Shared example |
|---|---|---|
| Are the process address spaces distinct? | Yes | Yes |
| Must the virtual addresses match? | No | No |
| Is the particular backing location shared? | No | Yes, intentionally |
| Can a permitted write become visible to B? | Not through A's private mapping | Yes, under the stated sharing and execution assumptions |

Sharing is not permission to read all of another process's memory. A shared region requires appropriate access rights and mappings. A mapping may be read-only. A shared region also does not automatically make concurrent updates safe; coordination will be studied in L11, L12 and L17. Detailed page mappings, residency, copy-on-write and address-space implementation belong to Module 09.

### 6.4 Access decisions: distinct layers of enforcement

| Layer | Example responsibility |
|---|---|
| OS policy | Decide whether a process may open a file or establish a shared mapping. |
| OS memory manager | Establish a mapping and its access attributes when permitted. |
| Processor/MMU | Enforce applicable access attributes and instruction privilege during execution. |
| Application | Use returned data correctly, handle errors and coordinate any authorized sharing. |

This is a division of responsibilities, not a universal fixed ordering for every operation. A service request can be rejected by an OS permission check even though the CPU permitted the instruction used to enter the kernel. Conversely, a CPU memory-access fault can occur without an explicit application request for an OS service. A correct kernel also needs to validate caller-provided addresses, lengths and other data when servicing requests.

## 7. Controlled entry and return

### 7.1 The ordinary execution path

A local function that adds 4 and 6 can run entirely in user mode if its code and data are already accessible and no incidental OS event intervenes. The processor fetches instructions, performs arithmetic and writes permitted results. The OS need not perform the arithmetic on the application's behalf.

A system call is a controlled request for an OS service. The mechanism for entering a protected handler is defined by the architecture and implemented by the OS. An application cannot use the normal entry interface to choose arbitrary kernel instructions to execute. A synchronous exception arises in relation to instruction execution; a hardware interrupt can notify the processor of an external event. Exact entry, routing and return mechanisms differ by platform. Not every function call is a system call and not every kernel entry results from a system call.

### 7.2 Worked case: authorized test-file access

**MODEL:** A single thread of Process A is executing in user mode on one logical CPU. A has a valid authorization to read a disposable regular file through the OS. Assume a valid reference to the opened file and a permitted destination buffer (a memory region for the returned bytes). A cache hit is possible, but not guaranteed. The model intentionally omits exact APIs, device driver details, and scheduler implementation.

```text
A: user-mode application
          |
          v  permitted file-service request
========== protection boundary ==========
          v
    kernel handler
          |
          v
    validate file reference, rights and request
          |
          +--> invalid/denied --> error result
          |
          +--> permitted --> obtain data (cached or device path)
                              |
                              +--> deliver bytes to permitted buffer
                                   or return an authorized result/error
========== protection boundary ==========
          v  controlled return when A runs
A: user-mode continuation, handles result or error
```

1. A requests bytes through a supported application interface. A user-space library may help construct the request.
2. For the kernel-service path shown, the processor enters a designated handler with the appropriate privilege. The kernel can determine which execution context and security identity made the request.
3. The OS validates the file reference, relevant access rights and arguments. In a read operation, an existing file reference may carry access rights established at opening; this does not mean every OS repeats every access check in precisely the same place.
4. If the request cannot be honored, return a defined error or other appropriate failure outcome. The application must handle that outcome; successful entry to the kernel is not proof of successful authorization.
5. If the request is allowed, the OS obtains the data. It may use a cache or coordinate device work; the request may need to wait. The OS can transfer data to the permitted buffer or use an appropriately authorized mapping where the interface supports it.
6. If the request can complete immediately and no scheduling change is required, execution returns to A's user-mode continuation. If A needs to wait, another runnable execution unit may use the CPU, and A resumes later when selected.

The file's contents become available through a defined interface, not because A received unrestricted access to physical storage or kernel memory. L04 develops the application/library/system-call/device path in greater depth.

### 7.3 Worked case: prohibited private-memory access (paper only)

Assume B's private byte is not mapped into A's permitted memory and no special debugging or interprocess access rights have been granted. A cannot directly write that byte under the configured isolation model. It is not a valid solution to grant A arbitrary physical-memory access or to elevate a tool until the attempted operation succeeds.

The hardware checks the relevant access attributes. If an actual attempted instruction accesses a forbidden mapping, an exception may invoke OS handling. The OS decides the appropriate response. This lesson uses a hypothetical prohibited action only to reason about the boundary. Do not reproduce it on any system, even on a personal computer.

## 8. Privilege transitions are not context switches

A context switch changes which execution unit the processor is running, with the associated preservation/restoration of execution state. A privilege-mode transition changes the processor's execution privilege. They answer different questions: **who is executing?** and **with which processor privilege?**

Assume a single logical CPU and one thread per process for these traces. A1 belongs to A, B1 belongs to B. All traces are MODELS, not measured OS activity. K(A1) means kernel work in A1's execution context, not an independent thread simply because the code belongs to the kernel.

```text
Case 1: ordinary local function
A1/user --> A1/user (function) --> A1/user

Case 2: immediate system service
A1/user --> K(A1)/kernel --> A1/user

Case 3: kernel entry, then scheduler selects B1
A1/user --> K(A1)/kernel --> K(B1)/kernel --> B1/user
                              ^
                        context switch
```

| Trace | Execution-unit change? | User/kernel transition? |
|---|---|---|
| Case 1 | No | No, under the stated assumptions |
| Case 2 | No | Yes, entry and return |
| Case 3 | Yes, A1 to B1 | Yes, user entry and subsequent return to user execution |

Case 2 has two privilege transitions and zero execution-unit switches. Case 3 includes a switch in kernel execution, between the two thread contexts; that step need not itself change CPU privilege. The complete trace includes other privilege transitions. A real OS may use different kernel execution arrangements, and unrelated asynchronous events can change what occurs. L08 teaches execution states and context-switch mechanics. Do not infer the number of context switches from the number of system calls.

## 9. Hardware access and device drivers

Recall MMIO (memory-mapped input/output) from Module 07: some device-control registers are represented in a physical address range through which permitted software can communicate with a device. Such accesses are not ordinary application memory operations by default.

A driver can manage requests to a device using the appropriate OS interface and permitted hardware resources. Some designs place relevant driver code in kernel space; others use user-space driver components with mediated access. The OS may explicitly authorize a process to access a mapped device region, with permissions and boundaries appropriate to the design. That is a deliberately configured access path, not permission to address arbitrary device registers.

```text
Ordinary app --> permitted device service --> OS/driver coordination --> device
                       ^
                 policy and validation

Specialized design (awareness only):
Authorized process --> explicitly permitted mapping/interface --> designated device region
```

The arrows indicate logical request or permitted access paths. They are not instructions for mapping devices, modifying drivers or bypassing protections. Details of driver models, DMA (direct memory access), interrupts and protected device mappings are outside this lesson's practical scope.

## 10. Guided practice: classify six actions

### 10.1 Safety and setup

Use paper or a local Markdown note. No live process inspection is necessary. Use fictional processes A and B, assume protected private address spaces, and assume an ordinary application starts in user mode. A has permission for the test file and may request authorized sharing, but has no right to access B's private memory.

Do not run privileged commands, change account rights, disable security, attach a debugger, read raw memory, inspect other applications' private data, map device registers or attempt any prohibited action. If unsure about a classification, leave it unknown until you can explain it from the model. Do not seek a live test to resolve uncertainty.

### 10.2 Six-event decision table (complete before checking)

For each action, state the execution path or authority needed, whether it is allowed under the stated assumptions, and why. Distinguish an OS service request from a successful outcome. For an ordinary local function, assume the function performs only arithmetic and uses permitted memory.

| Event | Action | Execution domain / authority needed | Permitted? | Reason |
|---|---|---|---|---|
| E1 | A adds 2 and 3. | ___ | ___ | ___ |
| E2 | A calls an ordinary local arithmetic library function. | ___ | ___ | ___ |
| E3 | A requests opening an allowed test file. | ___ | ___ | ___ |
| E4 | A driver programs a device register. | ___ | ___ | ___ |
| E5 | A requests a shared-memory region with B. | ___ | ___ | ___ |
| E6 | A directly reads B's private memory without authorization. | ___ | ___ | ___ |

### 10.3 Reference reasoning (read only after first attempt)

| Event | Execution domain / authority | Decision and reasoning |
|---|---|---|
| E1 | User mode | Allowed for permitted operands and result storage; ordinary arithmetic does not require a kernel service. |
| E2 | User mode in the declared model | Allowed; this function need not cross the boundary. A different library routine may request OS services. |
| E3 | User-mode request with protected OS handling | Permitted in the stated case when the request is valid and checks succeed; the kernel determines whether to grant access. |
| E4 | Appropriate driver authority; privileged execution or explicitly authorized device access, depending on design | Conditionally permitted for the designated driver and device resource. Not permission for an ordinary app to write arbitrary MMIO. |
| E5 | OS-mediated request for an authorized mapping | Conditionally permitted if all sharing and protection requirements are satisfied. Requesting a mapping is not proof that it was granted. |
| E6 | Outside A's permitted private-memory access | Not permitted. Under the stipulated isolation model, do not perform this operation or try to circumvent the denial. |

Count an event correct only if the domain/authority, permission and reason are all correct. Let `c` be the number of correct classifications out of six. The initial threshold is `c >= 5`; all six must ultimately be explained correctly without help. For example, five correct classifications gives `5/6 × 100 = 83.33%` rounded to two decimal places. This example is a CALC for the learning gate, not an assessment of you. A perfect tally does not override a safety or identity/privilege misconception.

### 10.4 Construct your own protection diagram

1. Draw the CPU, RAM and devices at the bottom.
2. Draw the kernel and protected state above hardware. Label the authority to configure protections.
3. Draw separate user address spaces A and B above the kernel boundary; each has code, data and stack.
4. Draw a permitted request and return for A, and label the OS checks.
5. Draw A and B's private memory mappings to different backing. Add an explicitly authorized shared region as a separate overlay or diagram, not as a replacement for the private regions.
6. Label the CPU's role in enforcing access restrictions, and mark the unauthorized access as prohibited (no operational test).
7. Explain one example in which kernel entry returns to the same thread and thus is not a context switch.

Verify your first diagram against §4.3, then your mappings against §6. Remove any arrow suggesting unrestricted application access to protected memory. Independently redraw on a blank page after correction.

## 11. Independent practice and worked-check register

Attempt these without using the solutions. Use the stated assumptions rather than inventing a platform's exact internal behavior.

### P1 — Private versus shared memory

**MODEL:** X maps virtual address 400 to physical address 6000, value 4. Y maps virtual address 400 to physical address 7000, value 8. Both private mappings permit their respective process to read/write. X writes 11. Additionally, X maps virtual 500 and Y maps virtual 800 to the same explicitly shared location 7100, initially 2. X writes 6 to that location before Y reads it. All operations are sequential and valid.

1. What value does Y read at virtual address 400 after X's private write?
2. What value does Y read at virtual address 800 after X's shared write?
3. Which backing locations are shared? Does X acquire access to Y's entire private memory?

### P2 — Account versus mode

A standard user launches a local calculation. An administrator launches the same calculation. Both use ordinary application instructions. The administrator then requests a protected operation which is denied by the OS's applicable policy. Explain why the first two calculations can run in the same CPU mode, why the request may enter a kernel handler, and why denial is possible.

### P3 — Trace and count

For the model trace `A1/user → K(A1)/kernel → A1/user → K(A1)/kernel → K(B1)/kernel → B1/user`, count the changes in execution-unit identity and changes between user and kernel modes. Each arrow represents exactly the transition shown, with no other events. Identify the switching step. These are conceptual transition counts, not CPU-time estimates.

### P4 — Correct an unsafe claim

A learner says: “The browser should be able to read the editor's private memory if I start it as administrator. If it fails, I should try a debugger or change system settings.” Correct the privilege misconception and propose a safe way to learn the same concept without modifying or accessing either process.

### P5 — Driver placement

Explain why the phrase “a driver always runs in kernel mode” is too strong. Describe the difference between a permitted user-space device interface and arbitrary physical/device access, without giving configuration or programming instructions.

### Reference answers

- **P1:** Y reads 8 at virtual 400 because its private backing is 7000, not 6000. Y reads 6 at virtual 800 because that mapping refers to the shared backing at 7100. Only the declared shared location is common; X has no new blanket authority over Y's private memory.
- **P2:** Ordinary instructions in either application's execution context can run in user mode. Account rights concern OS authorization. The OS handler executes with appropriate CPU privilege while evaluating a protected request. Its policy can reject the operation even when the caller has administrative rights.
- **P3:** One execution-unit switch (K(A1) to K(B1)) and four user/kernel mode transitions (user→kernel, kernel→user, user→kernel, kernel→user). The kernel-to-kernel step changes the execution-unit identity without changing privilege mode in the stated model.
- **P4:** Administrative authority does not itself make ordinary instructions execute in kernel mode or directly grant arbitrary memory access. Do not elevate, attach or change protections. Use a paper address-mapping and access-permission exercise with fictional processes.
- **P5:** Drivers can have user-space or kernel-space components depending on the OS and design. An authorized interface or device mapping grants only defined operations or ranges under the applicable protection rules, not unrestricted access to all hardware.

If a reference answer exposed the solution before your own attempt, change the numeric labels or scenario and solve again. Keep the assumptions fixed unless you explicitly declare and reason through a changed model.

## 12. Engineering trade-offs and downstream relevance

### 12.1 Benefits and costs

| Engineering concern | Benefit of controlled execution and isolation | Cost or limitation |
|---|---|---|
| Reliability | A private-memory fault is less likely to corrupt unrelated applications directly. | Shared services and data dependencies can still propagate failures. |
| Security | Ordinary applications cannot directly access protected regions under correct rules. | Bugs, misconfiguration, authorized over-sharing and side channels can undermine confidentiality or integrity. |
| Performance | Permitted ordinary instructions execute directly; resource interfaces organize shared access. | Boundary transitions, validation, data copying or mapping work can introduce latency and CPU overhead. |
| Maintainability | Stable OS interfaces hide hardware-specific details from ordinary applications. | Kernel and driver compatibility, testing and error handling remain necessary. |
| Fault isolation | Components can be separated into restricted domains. | Privileged component failures can have system-wide consequences; user-space components can still be critical dependencies. |

There is no universal fixed cost for a privilege-mode transition or memory access. Actual overhead depends on the architecture, OS version, operation, configuration and workload. More direct access may be appropriate for certain performance-sensitive designs, but it still needs authorized mappings and a carefully defined security boundary. Reducing protection without evaluating the resulting risks is not an engineering solution.

Least privilege means granting an actor only the authority necessary for its intended responsibility. At this stage, understand why it matters; do not attempt to configure production security policies. Isolation is a foundation for safer systems, not proof that an application cannot be compromised or that its output is correct.

### 12.2 Applications across the curriculum

| Discipline | Foundational application of L03 |
|---|---|
| Software Engineering | Correctly handle permission errors and avoid unnecessary elevated execution. |
| Backend Engineering and Distributed Systems | Separate request workers and understand why service identities need limited access to resources. |
| Data Engineering | Protect data-pipeline process memory and use authorized file or communication interfaces. |
| DevOps, SRE and Platform Engineering | Reason about fault domains, privileged components and operational authorization. |
| ML and Deep Learning Engineering | Understand that training workers and their runtime libraries operate under OS protection and access restrictions. |
| MLOps and ML Platform Engineering | Separate model-serving workloads and restrict the authority of service identities. |
| Generative AI and Agentic AI Engineering | Distinguish an AI application's own authority from the authority of approved tools and services. A generated instruction does not grant OS permission. |
| AI Infrastructure Engineering | Understand why authorized accelerator/device access and isolation matter when resources are shared. Detailed GPU architecture remains in Module 16. |
| AI Solution Architecture | Evaluate trust boundaries, workload isolation and permission requirements before designing enterprise deployments. |

These examples establish relevance, not a production deployment guide. Container and VM isolation, network authorization, GPU drivers, secrets management and distributed security have additional mechanisms and will be studied in their dedicated modules. Do not infer that process isolation alone satisfies a tenant-isolation or compliance requirement.

## 13. Common mistakes and misconceptions

| Misconception | Correction |
|---|---|
| Kernel space is a separate RAM chip. | It is a protected execution/data domain; physical memory can be shared by the system. |
| User space means no access rights. | A user-space process can hold substantial OS-level authority. |
| Administrator equals kernel mode. | Account rights and processor execution privilege are different. |
| A user-mode program never accesses hardware. | Ordinary CPU execution and permitted memory access occur directly; other resources are accessed through approved interfaces. |
| All application instructions require system calls. | Many instructions execute in user mode without OS entry. |
| The same numeric virtual address always points to the same physical memory. | Mappings depend on the execution context and may differ. |
| Private address spaces prohibit all sharing. | Authorized shared mappings can expose specific common regions. |
| Every fault means an attack or a crash. | Faults have varied causes and OS handling; some are recoverable. |
| Entering the kernel grants the caller kernel authority. | The kernel executes a controlled handler and checks the request. |
| Every kernel entry switches processes. | The same thread may resume; privilege change and scheduling change are distinct. |
| All drivers are kernel-mode components. | Driver placement and authorized access models vary. |
| Kernel privilege guarantees absolute security. | Hardware, OS policy and trusted software must all be correct; vulnerabilities and dependencies remain. |

## 14. Independent assessment and mastery gate

Complete the following closed-notes assessment. Use a fresh page and label all diagrams as models. For source-supported claims, record the relevant source identifier, actual reference link/section and your explanation in the [learning notebook](learning-notes.md); use the authoritative references assigned to L03 in the module roadmap's source register. Do not invent a source or claim that a document was read when it was not accessible.

1. Define user space, kernel space and CPU privilege mode without using one definition as a synonym for the others.
2. Explain the difference between a standard account and an administrator account, and why ordinary application instructions can execute in user mode for both.
3. Draw A and B's separate address spaces and the protected kernel boundary. Identify the CPU and OS roles in access enforcement. Draw a permitted service request and return.
4. In a paper model, A and B both use virtual address 1200. A's mapping points to physical 5000, containing 1; B's points to physical 8000, containing 2. A writes 3. What does B read at its own virtual 1200? What assumption would make a write visible to B through a shared mapping?
5. Explain why a prohibited direct write to another process's private memory should not succeed in the configured protection model. Give a possible OS handling outcome without suggesting an actual experiment.
6. Explain why a valid request for a file does not automatically receive arbitrary disk or memory access. Describe success and denial paths.
7. Explain whether a user-to-kernel transition followed by a return to the same thread establishes a context switch. Give a contrasting example where a switch takes place.
8. State one architecture-specific privilege vocabulary example and explain why it is not universal.
9. Classify the six actions in §10 independently, including all permissions and limitations. Record the first-attempt correct count and your corrected fresh-attempt count separately.
10. Explain two benefits of isolation, one cost, and one limitation. State the safety restriction on testing these mechanisms.

### 14.1 Reference answer guide (after independent attempt)

1. User space is an application-accessible memory/execution domain; kernel space is the OS's protected domain in the model; privilege mode is the CPU's current execution authority level.
2. Account rights influence OS authorization. Normal application arithmetic need not use kernel privilege even with administrative rights.
3. Both user address spaces are distinct, the kernel state is protected, and the OS configures protections that the processor enforces. The entry and return are controlled. Compare §4.3 and the added mapping annotations.
4. B reads 2. For B to observe a permitted write through a shared region, both mappings must designate the same relevant shared backing and the applicable access and visibility conditions must hold.
5. The unauthorized access is outside the model's permitted mappings; a hardware fault can invoke OS handling. Do not attempt it or use unauthorized tools.
6. The OS checks references, access rights and arguments, performs allowed operations and returns results/errors through the interface.
7. Returning to the same thread is not evidence of a context switch. Selecting B1 instead of A1 is a switch; §8 shows the distinction.
8. Ring 3/Ring 0 in common x86-64 configurations, or EL0/EL1 in a common AArch64 configuration. These labels are architecture-dependent examples, not universal rules.
9. Compare §10.3 only after the independent attempt. The first attempt requires at least five fully correct events; subsequent independent correction requires all six correct.
10. Examples: protection of private memory and reduced fault propagation, at the cost of some mediation overhead, without eliminating vulnerabilities. No unauthorized memory access, privilege escalation or debugging is permitted.

### 14.2 Mandatory gate

Use the Stage 0 scale: **0** = incorrect/unable; **1** = partial or guided; **2** = independently correct with evidence. The following rows make L03's prescribed gate explicit; they are not additional module outcome IDs.

| Gate | Evidence required for score 2 | If not met |
|---|---|---|
| G1 — Protected domains | Independently annotated A/B address-space diagram with the protected kernel, CPU enforcement, and OS configuration roles | Revisit §4 and §6; redraw without notes. |
| G2 — Authority | Explain account rights versus CPU modes, and correctly contrast private and authorized shared access | Revisit §5–6; solve a fresh address-mapping case. |
| G3 — Service entry | Trace a permitted request and rejection path; explain why a mode transition need not switch threads | Revisit §7–8; create a fresh three-trace comparison. |
| G4 — Action classification | Six decisions with authority, permission and reason; at least 5/6 on first scored attempt and 6/6 independently after corrections | Revisit §10; record failure, correct independently and retest on fresh equivalent scenarios. |
| G5 — Evidence and safety | Complete notebook entry with actual source reference, annotated diagram, decision table and verification; all safety/integrity conditions clear | Use paper route, record limitations, correct and repeat evidence audit. |

The initial threshold is a readiness signal, not a permanent bar after a failed first attempt. If the first attempt is below five, remediate and begin a fresh scored attempt before recording mastery; do not overwrite the earlier result. Do not average gates to compensate for a missing core distinction. Score 2 for this lesson only once all five gates are independently satisfied. An unassessed or guided response is not mastery.

**Mandatory safety and conceptual vetoes:** no unauthorized read/write, no debugger attachment to other applications, no privileged testing or proposed bypass, and no conflation of account administration with CPU kernel mode. If any occurs in your answer, the lesson does not pass until the misconception or unsafe proposal is independently corrected. Never perform the unsafe action to prove a concept.

## 15. Learning record and handoff

Update [learning-notes.md](learning-notes.md) under L03 using your own words. Suggested evidence identifier: `L03-E01` for the first evidence item; assign a separate attempt number and unique IDs for subsequent evidence, following the notebook convention. Record:

- Date, topic path, prerequisite recall and one own-word explanation of why the protection boundary exists.
- Annotated protection diagram, private/shared mapping example and one mode-transition comparison. Label them MODEL.
- The six-event table, first score and independently corrected score; derived counts are CALC.
- Any observation only if genuinely performed and authorized. This lesson requires no live activity; do not record hypothetical examples as OBS.
- One misconception, one trade-off, one limitation, the actual source/section consulted and a verification check.
- Gate scores, remediation and a fresh retest if needed. Do not store real addresses, credentials, application memory or private system information.

Retain prior attempts to preserve evidence integrity. The module's overall O01 outcome is completed only after the relevant L01–04 requirements are satisfied; finishing L03 does not certify O01 by itself. Return to the [module README](README.md) to review scope and learning order as needed.

### Next lesson

[04-system-calls-and-hardware-access.md](04-system-calls-and-hardware-access.md)

L04 develops the controlled service path more explicitly, including application interfaces, library functions, system-call entry and possible cached or device-mediated access. The current lesson establishes why that boundary exists and why authorization matters. Proceed only after the L03 mastery gate is met.
