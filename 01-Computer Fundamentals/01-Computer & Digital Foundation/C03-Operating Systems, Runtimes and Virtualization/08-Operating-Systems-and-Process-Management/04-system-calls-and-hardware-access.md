# 04 — System Calls and Hardware Access

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/` (Stage 0)  
**Category:** `C03-Operating Systems, Runtimes and Virtualization/`  
**Module:** `08-Operating-Systems-and-Process-Management/`  
**File:** `04-system-calls-and-hardware-access.md`  
**Lesson:** L04 — Controlled requests for kernel services  
**Version:** 1.0 — reviewed instructional-design baseline  
**Module outcome:** O01 (contributes to mastery with L01–04)

## 1. Introduction: how an application asks the operating system for help

Suppose you open a text document in an editor. The editor needs the document's bytes, but it does not need to know how to configure an SSD controller, where the physical flash cells are located, or how to handle an interrupt from a device. The operating system provides a file abstraction and controlled interfaces for obtaining the bytes. The application requests the operation; the OS coordinates the resources required to carry it out.

Now suppose the editor adds the numbers 2 and 3. It can perform this calculation using ordinary CPU instructions in user mode. It does not need to ask the kernel to perform each addition. This distinction is central: applications execute directly when they are allowed to do so, and request kernel services when necessary.

A **system call** (often shortened to *syscall*) is a controlled request to the operating system kernel through its defined service interface and entry mechanism. It enables an application to request services without acquiring the kernel's unrestricted execution authority. The kernel validates the relevant inputs and access rights, performs or coordinates the requested work, and communicates a result or an error according to the interface's contract.

Not every application action is a system call, and not every system call accesses a physical device. A call may read cached data, create an execution resource, obtain information, or perform another kernel-managed operation. One higher-level application operation may involve several system calls or none during that particular operation.

### 1.1 Learning objectives

After studying this lesson, independently demonstrate that you can:

1. Explain what a system call is, why it exists and how it preserves the user/kernel protection boundary.
2. Distinguish an API, a library function, a system call and an ordinary CPU instruction.
3. Trace a simplified Linux-style file read from application code through kernel entry, validation, file handling and return.
4. Distinguish a cache hit from a cache miss that requires device I/O, and explain what can happen to a waiting thread.
5. Explain the separate responsibilities of the CPU, kernel, scheduler, driver, device controller and memory during a request.
6. Interpret a successful short read, end-of-file and an error under explicitly stated regular-file assumptions.
7. Explain why a successful write is not by itself a guarantee of durability.
8. Classify library-only and kernel-dependent operations, identify the rejection path for an unauthorized request, and explain the safety boundary without attempting prohibited access.

### 1.2 Depth contract

| Depth | Expected competency |
|---|---|
| M — Master now | Interface distinctions; controlled kernel entry and return; request validation; cache/device branches; blocking and readiness; short-result and error reasoning; write acknowledgment versus persistence |
| I — Introductory awareness | System-call ABI, architecture-dependent entry mechanisms, user-space optimizations, DMA/interrupt completion, asynchronous I/O, explicitly authorized device mappings and batching trade-offs |
| D — Defer | Actual system-call programming and tracing, assembly instruction encodings, page-table internals (Module 09), filesystem internals (Module 10), detailed scheduling (L08–09), networking implementation, driver and kernel development, production I/O optimization |

The required exercises use paper or a personal learning notebook. No programming, terminal proficiency, special software, elevated privileges or hardware modification is required. Optional observation is limited to opening a disposable learner-owned text file in an existing editor.

## 2. Prerequisites and foundational recall

Review the actual mastery evidence from these earlier modules and lessons. Completion of their filenames alone is not evidence of competency.

| Reference | Required recall |
|---|---|
| `01-Computer-Systems-and-Digital-Literacy/` | CPU, RAM, persistent storage, hardware/software abstractions |
| `02-Number-Systems-and-Digital-Data-Representation/` | Bits, bytes, byte counts, time units |
| `04-CPU-Organization-and-Instruction-Execution/` | Instructions, registers, control flow and execution context |
| `05-Memory-Architecture-and-Hierarchy/` | Memory addresses, volatile memory and cache concepts |
| `06-Storage-Devices-and-Data-Persistence/` | I/O, buffers, write acknowledgment and persistence |
| `07-Motherboard-Buses-Devices-and-System-Boot/` | Device drivers, controllers, MMIO, interrupts and DMA |
| [L01 — What an operating system does](01-what-an-operating-system-does.md) | OS responsibilities and abstractions |
| [L02 — Windows, Linux, macOS and Unix-like systems](02-windows-linux-macos-and-unix-like-systems.md) | API and platform-specific implementation differences |
| [L03 — Kernel, user space and privilege modes](03-kernel-user-space-and-privilege-modes.md) | Protected domains, account authorization, mode transitions versus context switches |

### 2.1 Entry check

Answer in your own words before reading further.

1. Which component executes an ordinary arithmetic instruction?
2. Why is a file an abstraction rather than a physical storage address?
3. Why should an application not freely write to device control registers or another application's private memory?
4. What is the difference between the CPU's privilege mode and a user's administrative rights?
5. What does an interrupt notify the CPU about? What can DMA offload?
6. Why can data acknowledged by a storage interface still be vulnerable to a power failure?
7. Does a user-to-kernel mode transition necessarily switch to another thread?

**Recall check:** The CPU executes arithmetic. A file is a named or referenced logical data object, with physical placement managed below the interface. Unrestricted writes would undermine isolation and safe resource coordination. Processor mode is a hardware execution authority; account rights concern software authorization. An interrupt is an event notification mechanism; DMA can move data without the CPU executing each individual transfer instruction, but setup and completion still require coordination. Volatile buffering can precede durable persistence. A mode change can occur while the same thread remains the current execution unit.

If a distinction is unclear, review the relevant prerequisite and explain it again using a different example. Do not advance with an unresolved protection or durability misconception.

## 3. Fundamental terminology

### 3.1 Four different concepts

| Concept | Meaning | Example | Does it necessarily enter the kernel? |
|---|---|---|---|
| API (Application Programming Interface) | A documented contract specifying how a caller requests functionality and interprets results | A file-reading interface or an arithmetic library interface | No; it depends on the implementation and operation. |
| Library function | Reusable callable code provided by a library | A function that computes the absolute value of an integer | No; it may compute locally or request services. |
| System call | A defined request to the kernel via a controlled entry mechanism | Linux `read` for reading bytes through an open file descriptor | A genuine system-call invocation enters the kernel; a wrapper with the same name may have implementation-specific behavior. |
| CPU instruction | A machine operation the processor can execute | An addition instruction, a load instruction, or an architecture-specific system-call entry instruction | Usually not for ordinary permitted instructions; certain instructions or events enter privileged handlers. |

The API is the *contract*. A library is one possible implementation or wrapper for that contract. A system call is one mechanism for obtaining a kernel service. CPU instructions are the actual operations that execute the software. These concepts are related but not interchangeable.

An API can be documented without exposing the internal mechanism by which the request is carried out. For example, a high-level file-loading function might allocate a buffer, make several reads, decode bytes and return text. Another function might simply transform data already in memory. Knowing the function's name alone does not tell you how many kernel entries it will cause.

A CPU instruction used for controlled kernel entry is not the whole system call. The CPU performs the architectural transition; the operating system determines which service is being requested, validates inputs and performs the work.

### 3.2 Additional terms used in this lesson

| Term | Meaning at this learning depth |
|---|---|
| Argument | Input supplied to a function or service, such as a requested byte count |
| Return value | Result reported to the caller, such as the number of bytes delivered |
| Buffer | Memory region used to hold data before, during or after a transfer |
| File descriptor (`fd`) | In Unix-like contexts, a process-local integer reference to an open file or other supported I/O object |
| File handle | A platform-defined reference to an object; Windows uses handles in many native interfaces, not the same descriptor convention as Unix-like systems |
| File offset | The position within a file from which an applicable sequential read or write proceeds |
| System-call ABI | Application Binary Interface conventions for requesting a kernel service at the machine-code level, including where arguments and results are placed |
| I/O | Input/output: communication or data transfer between computing components or with external resources |
| Page cache | OS-managed RAM used to retain file data for reuse; not the CPU's L1/L2/L3 hardware cache |
| Blocking | An execution unit cannot proceed with the current operation until a condition or result becomes available |
| Runnable | Eligible to execute when selected by the scheduler; not necessarily executing at this instant |
| Durability | Preservation of data across specified failures under the relevant persistence guarantees |
| DMA | Direct Memory Access; controlled data transfer involving devices and memory, without CPU instructions moving every byte individually |

The ABI is not a prerequisite for writing code here. Know what it specifies, and defer register-level conventions, system-call numbers and implementation details to later study.

## 4. Why the kernel service interface exists

### 4.1 Direct execution versus mediated execution

Ordinary code runs on the CPU within the rights provided by its execution environment. Reading and modifying permitted application memory, comparing integers and evaluating a calculation usually need no explicit kernel request for each operation. A hardware protection fault can nevertheless occur if an access cannot proceed under the current mappings or permissions; faults are not ordinary application-requested system calls.

When a program needs an OS-controlled resource, such as an open file or a network endpoint, it requests the corresponding service. The kernel can act on the caller's behalf without allowing the caller to execute arbitrary kernel code or choose arbitrary physical addresses.

```text
MODEL — two different execution paths

Path A: local computation
  application (user mode) → local instructions → result

Path B: kernel-dependent service
  application → API / library wrapper (user mode)
                          |
                   controlled entry
  ================= protection boundary =================
                          v
               kernel service (kernel mode)
               validate → perform / coordinate → result
                          |
                    controlled return
  ================= protection boundary =================
                          v
              application resumes in user mode
```

The two boundary lines depict the same logical protection boundary at entry and return, not two separate hardware barriers. The application never obtains permission to jump to arbitrary kernel code. The kernel selects the authorized entry point and controls return to application execution.

### 4.2 Three requirements for the service interface

- **Abstraction:** Express operations on logical resources instead of requiring each program to implement hardware-specific control.
- **Protection:** Restrict which requests and objects a caller is permitted to use. Validate untrusted input and reject invalid requests appropriately.
- **Coordination:** Schedule execution, manage I/O resources and record operation state when multiple users of those resources compete.

These requirements explain why a service may have overhead even when a hardware device is not involved. Protection, bookkeeping and resource coordination are valuable engineering work.

### 4.3 Privilege is not authorization

A program running for an administrator generally still executes ordinary code in user mode. A kernel entry does not automatically authorize the requested operation. Rights associated with an object, credentials and applicable policy constrain what the caller can do. A request may be rejected for invalid arguments, missing authority, invalid object reference, or another failure. The exact checks and error ordering depend on the interface and platform.

The kernel may also delegate certain operations to permitted user-space services or drivers. Explicitly authorized device mappings are possible in some systems; these remain subject to access control and do not imply unrestricted access to all hardware. No such mapping is required or attempted in this lesson.

## 5. Internal working mechanism: request, validation, execution and return

Use a simplified Linux-style regular-file read. Assume the application has a valid open descriptor, is using ordinary buffered I/O, has a writable destination buffer of sufficient size, and runs on a protected general-purpose OS. For the successful cases, assume relevant authorization, a stable file and no unrelated faults, signals or competing changes.

The following numbered sequence is a functional explanation, not an exact source-code trace or a mandatory implementation order for every check in every kernel.

| Step | Actor | What happens | Why it matters |
|---|---|---|---|
| 1 | Application | Chooses a logical operation, a file reference, destination buffer and requested byte count | Expresses intent at the API boundary. |
| 2 | Library wrapper | Prepares the service request according to the appropriate interface and machine-level convention | Bridges the application interface to kernel entry. |
| 3 | CPU and kernel entry code | Executes a defined entry mechanism and establishes the privileged execution context | Transfers control without granting arbitrary kernel authority to the application. |
| 4 | Kernel | Checks relevant arguments, descriptor validity, access mode, user-memory accessibility and other policy or resource constraints | Prevents invalid or unauthorized work; may return an error. |
| 5 | Kernel file-handling code | Resolves the logical file object and applicable position; determines whether requested data can be obtained from cache or needs further I/O | The application does not need to know physical placement. |
| 6 | Kernel and possibly driver/device | Obtains available bytes; if data is not ready, the operation may wait while I/O is coordinated | Separates CPU execution from device latency. |
| 7 | Kernel | Makes the permitted result available to the caller's buffer, updates applicable bookkeeping and prepares a return value or error | Reports the actual outcome, which may be shorter than requested. |
| 8 | CPU, kernel and library | Returns to user execution when the caller is scheduled; the wrapper exposes its documented result convention | The caller must interpret the result rather than assume success. |

For a common Linux C library interface, a successful `read` returns a nonnegative byte count; a failure is reported as `-1` with an error indicator called `errno` set. This describes the user-facing library convention, not a universal kernel ABI or all operating-system APIs. A library wrapper may convert a low-level result into a documented higher-level error form. `errno` is not the returned byte count, and it should be interpreted only when the documented result indicates an error.

The kernel does not necessarily repeat all file-opening permission checks identically on every read: some access rights are established at open time, and further relevant checks occur as required. A descriptor is an opaque logical reference from the application's perspective, not a permission to access arbitrary physical sectors.

### 5.1 Entry is architecture-dependent (I)

Different processor instruction sets provide different controlled entry and return mechanisms. For example, modern x86-64 and Arm systems have different architectural instructions and register conventions. Operating systems define their own interfaces on top of these mechanisms. Do not memorize system-call numbers, assume a particular register layout, or execute raw system-call instructions here.

In a simplified model, the wrapper supplies a service identifier and arguments according to the ABI. The CPU transfers control to an approved kernel entry. The kernel establishes the relevant execution state, identifies the service and handles the request. When ready, it restores the appropriate user execution context and reduces privilege as required. A normal library function call alone is not this privilege transition.

### 5.2 A service call need not switch threads

Recall L03: *mode* and *thread identity* are separate properties. The kernel can execute on behalf of thread A and return to thread A, without dispatching another thread. If A must wait, the scheduler may select thread B; when A becomes runnable, it can be selected again. Being runnable after completion does not mean A immediately receives a CPU.

Detailed thread state models, scheduling decisions and context-switch bookkeeping are studied in L07–09. For now, recognize the difference between changing authority and changing which execution unit runs.

## 6. File reads: cache hit, cache miss and device completion

### 6.1 Roadmap functional diagram

The following original roadmap diagram is a simplified Linux-style file-read model. Read the arrows with the explanatory sequence below; a cache-hit return still passes through the controlled return path.

```text
User app → API/library → kernel entry → validate request
                                     → file cache hit → return
                                     → cache miss → driver → device/controller
                                                       ↓ event/completion
                                     ← thread becomes runnable ←
                       ← return to user mode (when scheduled)
```

This model illustrates the major logical paths, not the exact source-code control flow of a particular kernel or filesystem. A cache miss does not always initiate a new physical I/O request (for example, another request may already be fetching the data); a cache hit can still wait on other conditions. In this lesson's hit example, the data is ready and no other wait occurs. In its miss example, data is unavailable and the caller waits for a local storage operation. Network files, direct I/O, memory-mapped files, readahead and special devices can follow different paths.

### 6.2 Case A: the requested bytes are already cached

Assume the file data is present in the OS page cache, the caller is authorized, the destination buffer is accessible and the required data is immediately available.

```text
MODEL — successful cached regular-file read

User A: request bytes
          |
          v
Kernel: validate → resolve open file → cache contains requested bytes
                                          |
                                          v
                               deliver bytes to user buffer
                                          |
                                          v
User A: receive byte count ← controlled return

Local storage device: no new read required for these data bytes
```

The CPU still executes library and kernel code, accesses memory and copies data in an ordinary buffered read as appropriate. The absence of a new device read does not mean the entire request was free, nor that the storage hardware is never involved in any related filesystem work. The same thread can continue after the system call. No context switch to a different thread is required by the model.

### 6.3 Case B: requested data is not cached and the thread waits

Assume the filesystem needs data from a local storage device, no already-completed I/O can supply it and the thread must wait. The kernel and driver prepare and submit an I/O request. The device controller performs the device-specific work. DMA may transfer bytes to memory; the precise mechanism depends on hardware and driver. Completion may be reported by an interrupt or another completion mechanism, such as polling. The kernel processes completion, updates relevant state and makes the waiting thread eligible to run when its wait condition is satisfied.

```text
MODEL — one logical CPU; local storage miss; A waits

Time progresses downward        CPU / kernel                 Storage device

A requests read                 A enters kernel
                                validation and I/O setup ---> receives request
                                A waits                      processes request
B runs if runnable              scheduler dispatches B      transfer in progress
                                                             completion
                                completion handling <------- event / status
                                A becomes runnable
                                scheduler may dispatch A
A receives result               finish service, return
```

The arrows pointing to and from the storage device represent submission and completion, not a second application calling into the kernel. B can execute during A's wait if B is ready and the scheduler selects B. The device may be making progress at the same time. This does not mean A is continuously using CPU while waiting or that the device itself runs A's application code.

A completion event is not the same thing as a context switch: the event can be handled and A marked runnable without immediately dispatching A. The kernel may also determine that a device operation failed or that fewer bytes are available. The return path must report the resulting status.

### 6.4 Actor responsibility map

| Actor | Role in this model | Not its role |
|---|---|---|
| CPU | Executes application, kernel and driver instructions; enforces configured processor protection | Does not decide application file permissions as a business policy. |
| Kernel | Validates requests, manages file and memory resources, coordinates I/O and returns status | Does not guarantee a requested operation will succeed. |
| Scheduler | Selects eligible execution units and dispatches them | Does not itself retrieve bytes from flash cells. |
| Driver | Translates OS-level device requests into permitted device-specific operations and handles relevant completion | Does not give ordinary applications unrestricted device authority. |
| Device/controller | Performs or coordinates actual device work, such as storage transfer | Does not decide which application thread should run next. |
| RAM | Holds buffers, cached bytes and execution data | Does not guarantee persistence across power loss. |

Recall Module 07: drivers can use authorized hardware mechanisms including MMIO (Memory-Mapped I/O), interrupts and DMA. Some drivers operate in user space under controlled designs. The functional table above does not require every driver to reside in kernel mode, and the lesson does not require interacting with any registers or devices directly.

## 7. Worked example: requesting eight bytes when five remain

### 7.1 Model and assumptions

A regular local file contains exactly 11 bytes. The current file offset is 6 bytes from the beginning (zero-based). The application has a readable open descriptor and an 8-byte writable buffer. It requests 8 bytes. Assume the file is unchanged during the operation, there is no error or interruption, and the read transfers all remaining available bytes up to the requested amount. The values are SAMPLE inputs; the calculated outcomes are CALC, not observations of an actual file or operating system.

A byte is a unit of data (8 bits). A file offset is a position in the byte sequence, not a physical disk sector. For this example, the file contains the ASCII text `ABCDEFGHIJK`, with each character represented by one byte. Do not assume every Unicode character is one byte.

```text
MODEL — 11-byte file, offsets 0 through 10

Offset:  0 1 2 3 4 5 |6 7 8 9 10| 11 (end)
Data:    A B C D E F |G H I J K |
                     ^ read starts here
Requested count = 8 bytes; only 5 file bytes remain.
```

### 7.2 Step-by-step calculation

Let:

- `L` = file length in bytes.
- `p` = current file offset in bytes, with `0 <= p <= L` for this fixture.
- `n` = requested count in bytes (nonnegative).
- `r` = remaining bytes in this stable file.
- `k` = bytes transferred in this explicitly idealized successful read.

Under the assumptions above:

```text
r = L − p
k = min(n, r)
new offset = p + k
```

`min` means choose the smaller value. This is a fixture-specific model, not the general contract that every real read must transfer the maximum available bytes. A real successful read can transfer fewer bytes for other reasons.

Substitute:

```text
L = 11 bytes
p = 6 bytes
n = 8 bytes
r = 11 − 6 = 5 bytes
k = min(8, 5) = 5 bytes
new offset = 6 + 5 = 11 bytes
```

The read returns 5. The first five positions of the destination buffer receive `G H I J K`. The other three positions are not part of the newly returned result. They are not guaranteed to contain zeroes, and the caller must not treat them as file data. The application processes only the reported five bytes.

If another read requests a positive number of bytes at offset 11 from the same unchanged regular file, with no error, it returns zero under the stated semantics because the file is at its end. EOF means end-of-file. This is distinct from a request with a zero-byte count, which may return zero even when more data exists. It is also distinct from a read error.

### 7.3 Decision table for Linux-style `read`

Assume the documented C library interface and a positive requested count unless otherwise noted.

| Result | Meaning under relevant assumptions | Caller reasoning |
|---|---|---|
| `8` for request of 8 | Eight bytes delivered | Consume eight reported bytes; no general proof that the whole logical document is complete. |
| `5` for request of 8 | Five bytes delivered; successful short read | Consume five bytes; determine whether the logical operation requires more. Shortness alone does not establish why it happened. |
| `0` | EOF in the unchanged regular-file example, assuming positive count and no error | Stop reading this modeled file; other object types require their own semantics. |
| `-1` | Error under the stated C interface | Inspect the documented error indicator; do not treat the value as a length. |

Do not extrapolate this table unchanged to Windows `ReadFile`, sockets, pipes, high-level language file APIs or asynchronous completion interfaces. Their contracts can differ. Some report counts separately from success or error status; later lessons cover communication semantics.

### 7.4 Independent verification method

Verify the worked example without copying the arithmetic: count the five labeled positions 6, 7, 8, 9 and 10, confirm that the next offset is 11, and confirm `0 <= 5 <= 8`. The byte ledger begins with 5 remaining and ends with 0 remaining. No new bytes are invented. The result is consistent with the diagram.

## 8. Mathematical reasoning: CPU work versus elapsed waiting

This section uses a deterministic teaching model to explain why cached I/O can be faster and why a waiting thread does not consume a CPU continuously. The times below are fictional, not measurements, benchmark results or claims about typical system-call cost.

### 8.1 Definitions and units

- `ms`: millisecond; 1 ms = 0.001 s.
- CPU execution time: time spent executing the modeled request's application/kernel instructions.
- Device wait time: time spent waiting for the required I/O in this model.
- Dispatch delay: time after becoming runnable before the caller receives the CPU.
- Elapsed time: wall-clock duration from start to finish of the modeled request.

For the following simple sequential phases, all durations are non-overlapping for A's request. Assume one logical CPU, fixed fictional phase durations, no additional work outside the listed phases and no context-switch cost. Real OS work may overlap, be accounted to other execution units, or have other overheads. Do not apply the equation indiscriminately to real traces.

### 8.2 Compare two paths

| Phase for caller A | Cache hit (ms) | Cache miss (ms) |
|---|---:|---:|
| Request setup, kernel entry, validation | 0.10 | 0.10 |
| Additional I/O submission work | 0 | 0.05 |
| Waiting for device data | 0 | 3.00 |
| Waiting for dispatch after ready | 0 | 0.40 |
| Finish transfer to caller, return | 0.10 | 0.10 |
| Total elapsed time | 0.20 | 3.65 |

```text
Hit:  T_CPU = 0.10 + 0.10 = 0.20 ms
      T_elapsed = 0.20 ms

Miss: T_CPU = 0.10 + 0.05 + 0.10 = 0.25 ms
      T_elapsed = 0.25 + 3.00 + 0.40 = 3.65 ms

Elapsed difference = 3.65 − 0.20 = 3.45 ms
```

The miss example spends only 0.25 ms executing the listed caller CPU phases, while its elapsed time is 3.65 ms. During the 3.00 ms device wait, A cannot advance this request; B may run if eligible. During the 0.40 ms dispatch delay, A is ready but not yet executing. Other system activity, including completion processing, is not accounted separately by this simplified model; do not interpret these values as measured process or system CPU utilization.

### 8.3 Independent interval check

```text
MODEL — A's cache-miss request, intervals in ms
[0.00, 0.10)  setup and validation
[0.10, 0.15)  submission
[0.15, 3.15)  waiting for device
[3.15, 3.55)  runnable, waiting for CPU
[3.55, 3.65)  finish and return
```

`[a,b)` includes the start time but excludes the end, so adjacent intervals do not overlap. Subtract consecutive endpoints to recover the phase durations. Their sum equals the final time minus the initial time, 3.65 ms. This is an illustrative timeline, not an actual scheduler trace. Detailed FCFS, Round Robin, priority and CPU utilization calculations are reserved for L09 and L15.

## 9. Write acknowledgment and durable persistence

A write request moves data in the opposite logical direction: the application asks the OS to accept bytes from its buffer and transfer them to a file or another I/O object. An ordinary buffered write can return before the modified bytes reach persistent storage. The application needs to distinguish the interface's acknowledgment from the required failure-survival guarantee.

```text
MODEL — ordinary buffered regular-file write

Application buffer (RAM)
        | authorized request
        v
Kernel / filesystem accepts some or all requested bytes
        |                         |
        |                         +--> return actual count or error
        v
OS-managed modified data in RAM / queues
        | later writeback, if needed
        v
Driver / controller / device caches
        | appropriate persistence mechanism and completion
        v
Persistent medium, under the specified durability contract
```

Not every write follows this exact buffering path or timing. Some interfaces have synchronous options or stronger completion semantics. Storage caches, filesystem metadata, device behavior and failure model all matter. Even a persistence operation must have its result checked; certain file creation or replacement workflows need additional metadata/directory guarantees. Full crash-consistency protocols are outside this lesson.

### 9.1 Paper example: partial write

Suppose a disposable file operation requests 12 bytes using the ordinary Linux-style `write` interface. A hypothetical successful call reports 7. The caller has evidence that 7 bytes were accepted according to that interface, not 12. Five requested bytes remain unaccounted for by this result.

```text
requested = 12 bytes
reported = 7 bytes
not yet accounted for = 12 − 7 = 5 bytes
```

Even if a later call accepts the remaining five bytes, 7 + 5 = 12 bytes accepted is not proof of durable persistence. Application correctness also depends on the operation's intended data, ordering and any required error handling. Retrying an operation blindly is not a universal safe solution; semantics differ, especially for side-effecting operations. Later programming and storage lessons cover appropriate handling.

Linux provides synchronization interfaces such as `fsync` to request persistence of file data and relevant metadata under defined conditions. Windows and other platforms provide their own interfaces. Knowing that such mechanisms exist is sufficient here; do not run commands or implement persistence protocols in this activity. Never simulate power loss, unplug a drive, change cache policies or damage existing files to demonstrate the distinction.

### 9.2 Engineering reasoning

A pipeline that reports a checkpoint as complete before its required persistence contract is fulfilled may lose the checkpoint during a failure. A backend that acknowledges a financial record without satisfying its storage guarantee may produce inconsistent records after restart. These are hypothetical failure patterns, not claims that all ordinary writes or databases are unsafe. The engineer must know what each success indication actually guarantees, not infer guarantees from its name.

## 10. API implementation variations and performance trade-offs

### 10.1 One API does not imply one system call

| Scenario | Possible implementation in the stated model |
|---|---|
| Compute absolute value of an already available integer | Local library code, no explicit syscall required for the calculation |
| Return bytes already held in a high-level library's own buffer | Copy or reference local data without making a new kernel request for those bytes |
| Request file data not held by the application/library | Kernel-dependent file interface; data could come from OS cache |
| Load a document, parse it and display it | Multiple API operations, potentially many kernel requests and local computations |
| Read certain clock information on a supported Linux system | A user-space optimization may expose information prepared by the kernel; fallback behavior depends on platform and implementation |

The last row is awareness of a technique often called vDSO (virtual Dynamic Shared Object) on Linux. Do not learn its internals now. The key insight is that OS-provided information is not always obtained through a new privilege transition at every API invocation.

The library's own buffer and the OS page cache are different layers. A library-buffer hit can avoid a new kernel request for the data; a page-cache hit in an ordinary file `read` may still require a kernel entry. Neither should be confused with the hardware CPU cache. Further details belong to later programming, memory and filesystem modules.

### 10.2 Synchronous and asynchronous service requests (I)

A synchronous read normally presents its result when the call returns, although error and nonblocking behavior depend on its interface. A caller can be blocked if the result is not available. An asynchronous interface separates submission from result completion, allowing other work while the request is outstanding. A submission acknowledgment is not the final I/O result. Completion may be represented by a callback, notification, result object or another mechanism depending on the platform.

```text
MODEL — conceptual asynchronous request
submit → request accepted (not yet completed)
                  |
                  v
         outstanding device / OS work
                  |
                  v
         completion result → validate count / status
```

Asynchrony does not necessarily make the device faster or eliminate errors, queues or CPU costs. It offers a way to organize work and waiting. Detailed async programming is deferred.

### 10.3 Performance and security trade-offs

| Design consideration | Benefit | Limitation / cost |
|---|---|---|
| Kernel mediation | Central resource coordination, controlled access and abstraction | Entry/return, validation and bookkeeping cost CPU time. |
| Caching | Reuse of data in faster memory; may avoid device activity | Uses memory; freshness, contention and writeback need management. |
| Batching related operations | May reduce the number of boundary crossings or per-request costs | Can increase latency for an individual item, memory use or failure-recovery complexity. |
| Asynchronous I/O | Can overlap waiting with other useful work | Requires tracking completion, errors, resource bounds and ordering. |
| Authorized specialized hardware paths | Can reduce certain data movement and mediation overheads | Need appropriate isolation, configuration, compatible devices and explicit authority. |

Do not infer that reducing system-call count alone guarantees faster end-to-end performance. A single call may do expensive work; many small operations may be acceptable for a given workload. Measure actual bottlenecks later using authorized tools and controlled workloads. Do not disable protections to obtain a speed improvement.

## 11. Guided practice: paper request cards

### 11.1 Admission and safety

Required tools: paper or a notebook, pencil, and optionally a calculator. The required route is paper-only and uses fictional resources. No system call needs to be executed, no terminal command is required and no program needs to be written.

For any optional observation in §12, use an existing authorized environment and one disposable learner-owned sample. Before starting, check all seven admission items from the module's safety policy: authorization, environment/tool identification, no important unsaved data, normal exit/cleanup route, allowed action, understood limits, and redaction plan. If any item is uncertain, use SAMPLE instead.

Do not trace other applications, attach debuggers, inspect private memory or credentials, use elevated tools, change permissions, attempt unauthorized file access, program device registers, bypass isolation, alter drivers/services or stress the system. Model rejections on paper; never attempt a forbidden operation to prove the model.

### 11.2 Card exercise A — allowed cached read

Create the following cards, shuffle them and arrange them yourself:

| Card | Event |
|---|---|
| A | Kernel finds immediately available file data in its cache. |
| B | Application receives count and consumes only the reported bytes. |
| C | Wrapper prepares the request and enters through the controlled service mechanism. |
| D | Kernel delivers the permitted result to the user buffer and prepares return status. |
| E | Application requests bytes through the interface. |
| F | Kernel validates relevant inputs and access. |
| G | Controlled return to the caller. |

Draw the protection boundary between C and the kernel work, and indicate the return at G. Mark which events execute on the CPU, which are kernel services and whether a new data read from the local device is required in the model.

**Check after your own attempt:** E → C → F → A → D → G → B. The kernel validates before providing permitted data. A new device read is not required by this cache-hit fixture. A context switch to another thread is not required. The actual implementation can interleave other internal checks; the exercise represents logical dependencies rather than an exact kernel call stack.

### 11.3 Card exercise B — unauthorized request

Use this fictional policy: an application requests to open a protected file for which it has no required authority. Assume the policy rejects the request. The protected file is a paper object only, not a real path.

Arrange the request, controlled entry, access check, denial status, controlled return and caller error handling. The denied request must not transfer the protected file contents to the caller or carry out its forbidden action. The kernel may still perform necessary internal checks, metadata access or logging to decide and report denial; do not assert denial means absolutely no internal I/O occurred.

```text
MODEL — rejected request
application request → controlled entry → policy check fails
                                           |
                                           v
                                   report denial status
                                           |
                                           v
                          controlled return → caller handles error
```

Compare with the allowed request. Both use the interface and protection boundary. Only the permitted path supplies the requested authorized data. An error is a normal part of the service contract, not proof of a system crash. Never reproduce the rejected action on a live system.

### 11.4 Card exercise C — waiting for completion

Start with your ordered cards from A. Replace the immediate cache event with I/O submission, caller waits, another runnable thread can execute, completion handled, caller becomes runnable, caller is selected again. Draw the complete path and include return. Use separate arrow labels for device submission, device completion and control flow. Explain why runnable does not mean running and why the privilege boundary does not alone require a thread switch.

## 12. Optional safe application observation

This activity is optional; it does not establish a system-call trace or a cache measurement. The paper route fully supports the analytical assessment. If you cannot identify a safe existing sample or are using a managed/restricted system, skip the observation. Do not install anything or seek elevated access.

1. Identify the existing authorized OS environment and editor (native/guest if known). Record version only if available, otherwise UNKNOWN.
2. Select one disposable learner-owned text file containing harmless sample text. If necessary and explicitly permitted, create one tiny sample in a dedicated personal learning folder using an existing editor; do not modify an existing important file. This optional creation changes only your disposable file. The activity needs no real private paths or credentials.
3. Open that file normally in the editor. Observe whether the expected sample text is displayed. Close only your own sample document normally. Do not terminate processes or change application/system settings.
4. Record the date, OS/tool context, the permitted action and visible outcome. For active observation, keep within 30 seconds per run, at most two live runs with cooldown. No repeated loading to generate stress or infer cache behavior. Stop if the sample identity becomes unclear, unexpected windows appear or the system behaves abnormally. Use normal closure only; if unresponsive, seek authorized support rather than escalating process control.
5. Retain only redacted notes. If you created a disposable file and wish to remove it, use ordinary file-manager action only after verifying ownership and identity; no deletion command is required.

| Evidence field | Your entry |
|---|---|
| Date / route | ___ (OBS for actual observation, SAMPLE for fictional route) |
| OS, native/guest context, editor/version | ___ |
| Authorization and sample identity alias | ___ |
| Visible action and outcome | ___ |
| Kernel/device behavior inferred or modeled | ___ (MODEL, not OBS) |
| Unknowns | Actual syscalls, cache state, I/O count and persistence unless independently evidenced by a later authorized method |
| Cleanup and limitations | ___ |

For instance, seeing the word `HELLO` in your editor would establish only the observed visible result if genuinely performed. It would not establish which API the editor used, whether a physical device was accessed, how many system calls occurred or how durable the file is. Do not record a hypothetical example as an actual observation. Use `UNKNOWN` for inaccessible information, never zero as a substitute.

## 13. Independent practice (attempt before checking solutions)

### Exercise 1 — interface classification

Classify these four operations as library-only in the stated model or kernel-dependent. Give a reason for each.

1. A local arithmetic function adds 2 and 3 using already accessible registers and memory; no faults or external operations occur.
2. A local function copies six bytes between already accessible private memory buffers; no faults or external operations occur.
3. An application obtains an open file descriptor through the OS file-opening service.
4. An application requests an ordinary `read` from that descriptor, even though all requested bytes are in the OS page cache.

Explain why the classification of the fourth operation differs from reading bytes already present in the application's own buffer. Do not execute a syscall.

### Exercise 2 — fresh short-read ledger

A stable regular file contains 17 bytes. The initial offset is 13. Request 6 bytes, assuming the same successful maximal-transfer fixture as §7. Calculate remaining bytes, return count, new offset and unused destination capacity. A second call requests 2 bytes with the same file unchanged. What does it return? State why the formula is a simplified model, not a universal guarantee.

### Exercise 3 — model two timelines

Assume one logical CPU, no additional delays, and non-overlapping caller phases. For the hit path, setup costs 0.08 ms and finishing costs 0.12 ms. For the miss path, the same costs apply, with 0.04 ms I/O submission, 2.50 ms device wait and 0.30 ms dispatch delay. Calculate the modeled CPU work and elapsed time for each path; draw consecutive intervals for the miss. Explain which interval can permit another runnable execution unit to run. Do not infer real performance measurements.

### Exercise 4 — write and persistence

A buffered file write requests 20 bytes. The successful reported count is 14. Calculate the not-yet-accounted-for count. Imagine the remaining six are later accepted. Can the caller now conclude durability solely from these acknowledgments? Draw an acknowledgment path and a separate persistence path. Give a future verification question about the failure-survival contract, without performing any experiment.

### Exercise 5 — diagnose unsupported reasoning

An engineer says, “The file opened quickly, so there were no system calls. Since the data is cached, it must be safely stored forever, and any kernel entry must switch processes.” Identify three independent misconceptions and explain how to correct each. State what the visible observation actually supports.

### Solutions — consult only after your attempt

1. Operations 1 and 2 are library/local computation only under the stated no-fault, no-external-work assumptions. Operations 3 and 4 use kernel-dependent services. An OS-cache hit can still require kernel entry; a library-local buffer can supply bytes without a new request to the kernel. The term API alone does not establish an implementation.
2. Remaining = 17 − 13 = 4 bytes. Return = min(6,4) = 4 bytes. New offset = 13 + 4 = 17. Unused requested capacity = 6 − 4 = 2 bytes. The positive-count second read returns 0 in the unchanged regular-file model. Other real circumstances can cause short results or errors.
3. Hit CPU and elapsed time = 0.08 + 0.12 = 0.20 ms. Miss CPU work = 0.08 + 0.04 + 0.12 = 0.24 ms. Elapsed = 0.24 + 2.50 + 0.30 = 3.04 ms. Intervals: [0,0.08) setup; [0.08,0.12) submission; [0.12,2.62) device wait; [2.62,2.92) dispatch delay; [2.92,3.04) finish. Another eligible execution unit may execute while A is blocked; another may also execute while A waits for dispatch. This is a single-CPU paper model, not a measured trace.
4. 20 − 14 = 6 bytes. Total accepted after both calls = 20; not proof of durability. Distinguish buffer acknowledgment from the persistence completion contract, including required data/metadata and applicable failure model. Ask which documented interface, result and storage guarantees establish recovery after the specified failure. No live failure test is allowed.
5. Fast display does not prove absence of kernel entry. A cache may be volatile and does not establish durable persistence. A kernel entry can run on behalf of the same thread. The visible observation supports that the application displayed data, not the actual kernel/device sequence or durability.

If you consulted answers too soon, change the byte counts or times and repeat independently. Keep the initial result and correction in your notebook.

## 14. Real-world applications and downstream engineering relevance

| Discipline | Why this lesson matters | Later depth |
|---|---|---|
| Software Engineering | Correctly interpreting API results and failures; separating abstraction from implementation | Error handling, file APIs, safe resource lifecycle |
| Data Engineering | Reading input data, handling partial transfers, and persisting pipeline checkpoints | Streaming, storage engines, batch I/O and data integrity |
| Backend Engineering | Distinguishing request handling from I/O waiting; managing service boundaries | Async servers, connection pools and request deadlines |
| Distributed Systems | Understanding that local OS service success is distinct from remote completion or durable distributed state | Messaging, acknowledgments, retries and failure semantics |
| DevOps / SRE / Platform Engineering | Reasoning about CPU versus I/O delays and protection boundaries | Authorized profiling, tracing, isolation and observability |
| ML / Deep Learning / MLOps | Understanding dataset and checkpoint reads/writes and data supply to compute workers | Data loaders, artifact stores, training orchestration |
| GenAI / Agentic AI | Distinguishing tool/API results from actual side effects and completed persistence | Reliable tool integrations, state tracking and bounded autonomy |
| AI Infrastructure Engineering | Relating host I/O, buffer management, accelerator transfers and compute waiting | Accelerator runtime, DMA pathways, batching and measured bottlenecks |
| AI Solution Architecture | Designing explicit interface contracts, resource limits and failure-handling boundaries | End-to-end reliability, security and cost-performance engineering |

For example, an inference service may spend time waiting for model data from storage, or executing preprocessing in user space. It may benefit from caching or overlapping work, but these changes require workload-specific measurements and security controls. This lesson gives the vocabulary to formulate those hypotheses. It does not certify a production performance technique or teach GPU driver internals.

## 15. Common mistakes and misconceptions

| Mistake | Correct reasoning |
|---|---|
| Every API call is a system call. | An API describes an interface; the implementation may use local code, one or more kernel requests, or other services. |
| Every instruction accesses the OS. | Ordinary permitted instructions execute directly; a fault or a controlled entry may require kernel handling. |
| A syscall is the same thing as an entry instruction. | The instruction enables controlled entry; the system call is the requested service and its defined contract. |
| Entering kernel mode gives the application kernel privileges. | Kernel code executes under controlled authority on behalf of the caller; the application remains constrained. |
| An administrator is already in kernel mode. | Account authorization and processor privilege mode are distinct. |
| Reading a file always reads the physical drive. | Cached file data or application-buffered data can satisfy some requests without a new data read. |
| Cache hit means zero CPU work or zero latency. | Memory access, copying, checks and contention can still cost time. |
| An I/O wait keeps the waiting thread continuously on the CPU. | A blocked execution unit is not eligible to run until its condition is satisfied. |
| Completion means the waiting thread immediately runs. | It may become runnable and must be selected by the scheduler. |
| A short read is always an error or EOF. | A positive short count is successful transfer of that count; its cause depends on context. |
| A zero count universally means EOF. | It has that interpretation in the stated positive-count regular-file example; other requests and object types differ. |
| Successful `write` means all bytes are durable. | The actual count and persistence guarantee are separate concerns. |
| All drivers run in kernel mode. | Some designs provide controlled user-space drivers or services. |
| Opening a file in an editor proves the exact syscall sequence. | An application-level observation is not a system-call trace. |

## 16. Knowledge assessment and independent mastery gate

### 16.1 Closed-notes assessment

Answer each question in your own words. Draw diagrams and show the units of calculations. Do not use the earlier worked solutions as your answer evidence. The minimum independent assessment must include the four operation classifications, a complete request/response diagram with cache and rejection possibilities, the blocking distinction and the durability distinction.

1. Define API, library function, system call and CPU instruction. Provide one example of each.
2. Explain why ordinary arithmetic need not enter the kernel, and why opening a file generally needs an OS service.
3. Draw a request from a user application to the kernel through a wrapper, with validation, cache hit, device miss, completion and return. Show where a denial can return.
4. Explain the role of CPU, kernel, scheduler, driver and device in your diagram.
5. For a cache-miss scenario with A waiting and B runnable on one CPU, explain when A can become runnable again and why that does not mean it runs immediately.
6. Classify these four new operations: pure subtraction on already accessible operands; transforming a string in existing memory without external work or faults; obtaining an OS-managed file reference; reading through the file service from already cached OS data. Justify each classification.
7. A stable file of 23 bytes has current offset 18. An 8-byte read under the maximal-success fixture occurs. Find the reported count, new offset, and the result of a subsequent positive-count read with no changes or errors.
8. Under the Linux C `read` contract, distinguish a positive short count, zero under the stated regular-file assumptions, and `-1`.
9. An ordinary buffered write requests 9 bytes and reports 9. Explain the acknowledgment and why it is not by itself proof of durability.
10. Explain one real-world trade-off of kernel mediation or batching, and why observing a visible file opening cannot prove cache state or syscall count.

**Answer guide — only after independent completion:**

1. An API is an interface contract; library function is callable code; syscall is a controlled kernel-service request; CPU instruction is a machine operation. Example: file-read API, pure arithmetic function, Linux `read`, machine addition. Explain overlaps rather than treating them as four unrelated layers.
2. Ordinary permitted calculations execute directly. Obtaining OS-managed file access needs the OS service and authorization. Not every memory access or function call is a syscall.
3. Application → interface/wrapper → controlled entry → relevant validation → permitted cache/device branches or rejection → status → controlled return. For the waiting branch include readiness and dispatch. Clearly identify the protection boundary and the simplified assumptions.
4. CPU executes instructions and enforces protections; kernel coordinates/checks; scheduler selects runnable execution units; driver mediates device-specific work; device/controller carries out device work. RAM holds buffers.
5. A waits if the needed condition is unavailable. B may execute. Completion handling satisfies A's wait condition and A becomes runnable; selection is still required. Kernel entry itself need not switch execution units.
6. First two are library/local-only under the assumptions; latter two kernel-dependent. OS page cache is not the application buffer.
7. 23 − 18 = 5 remaining; min(8,5) = 5 delivered; new offset = 23; next positive-count read returns 0 in this model.
8. Positive count is transferred bytes; zero in the specified positive-count stable regular-file case indicates EOF; `-1` is error and `errno` is interpreted under the C interface contract. Never assume a short positive count itself proves EOF.
9. Nine bytes accepted under that interface; no automatic failure-survival guarantee for ordinary buffered writes. Persistence depends on the specified storage contract and successful completion of required operations.
10. Mediation adds checks/bookkeeping while providing control; batching can amortize overhead at a cost in latency or resource use. The visible application outcome provides no direct evidence about syscall counts or device/cache path.

### 16.2 Mandatory mastery gate

Use the Stage 0 scale: 0 = incorrect or unable; 1 = partially correct or guided; 2 = independently correct with evidence. The following local gate IDs operationalize the roadmap's L04 assessment; they are not new module outcomes.

| Gate | Required evidence for score 2 | Remediation if unmet |
|---|---|---|
| G1 — Service boundary and interfaces | Independent definitions and request/response diagram, correctly labeling protection, validation, success, denial, cache/device path and return | Review L03 and §3–5; redraw without notes for a new hypothetical request. |
| G2 — Four-operation classification | All four new cases correctly classified with reasons; explain OS cache versus library buffer | Review §3 and §10; repeat with a fresh set of operations. |
| G3 — Completion and waiting | Correctly distinguish immediately completed cached read from blocked device-read model, including actor roles and runnable versus running | Review Module 07 and §6–8; redraw timeline and check interval arithmetic. |
| G4 — Result and durability | Correct fresh byte ledger and short/zero/error interpretation; distinguish acknowledged write from persistence | Review Module 06 and §7/9; solve fresh byte-count and write scenarios. |
| G5 — Evidence and safe reasoning | Completed notebook entry, source/section actually consulted, independent check, explicit assumptions/limitations and no unsafe proposed action or fabricated observations | Review module safety policy and §11–12; use paper route and repeat evidence audit. |

All core boundary and durability distinctions are mandatory. Score 2 only if every applicable gate is independently satisfied. Do not average away a failed gate. Guided practice, reading completion and copying an answer do not establish independent mastery.

**Safety veto:** Any proposed unauthorized access, privileged tracing, debugger attachment to other applications, direct register programming, service/driver modification or unsafe persistence experiment must be corrected independently on paper. Never perform it to meet the gate. **Evidence veto:** Fictional input, predictions and derived values must not be reported as OBS. If live observation is skipped, record live tool competency as not exercised, not failed analytical competency.

If you fail a conceptual or mathematical item, classify the error, study the relevant section and create a fresh independent retest. For protection and hardware misunderstandings revisit L03 and Module 07; for buffering and durability revisit Module 06. Retain earlier evidence rather than overwriting it. Consult the module roadmap's existing R08 syscall/read documentation and R04 boundary-crossings material at overview depth as prescribed; record the actual source and section studied in the notebook. Do not follow any advanced implementation or privileged instructions encountered in those references.

## 17. Learning record and handoff

Update [learning-notes.md](learning-notes.md) under L04. Record the date, lesson path, prerequisite recall, your own definition, one annotated diagram, one verified byte calculation, one misconception, one trade-off and one limitation or deferred topic. Use an evidence ID such as `L04-E01`, following the existing notebook convention, and a fresh attempt number for each retest.

Use the established evidence labels: FACT for documented behavior with source/context, MODEL for declared assumptions, SAMPLE for fictional inputs, CALC for derived values, OBS for actual dated observations only, UNKNOWN when inaccessible and DESIGN for learning decisions. Keep predictions and observations separate. Record the source/section actually read in your personal notebook, and record gate scores only after independent assessment. Redact sample identity details and private file information; there is no need to record real paths, device identifiers or screenshots.

This lesson completes the planned instructional coverage of L01–04 for O01, but O01 mastery requires the learner's actual evidence across those lessons. Refer to the [module README](README.md) for the remaining sequence and completion contract.

### Next lesson

[05-programs-executables-processes-and-process-identifiers.md](05-programs-executables-processes-and-process-identifiers.md)

The next lesson distinguishes a stored program from a running process and introduces process identity and execution resources. The current lesson establishes how such a running execution environment requests OS-controlled services. Advance only after meeting this lesson's independent gate.
