# 02 — Process Address Spaces and Isolation

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C03-Operating Systems, Runtimes and Virtualization/`  
**Module:** `09-Operating-System-Memory-Management/`  
**Previous lesson:** [01 — Physical versus Virtual Addresses](01-physical-versus-virtual-addresses.md)  
**Next lesson:** [03 — Pages, Page Tables, MMU and TLB](03-pages-page-tables-mmu-and-tlb.md)  
**Learning depth:** M = independently master; A = awareness; D = deferred implementation.

## 1. Introduction: why one process must not overwrite another

Imagine a browser displaying a document while a text editor holds your unsaved notes. Both applications need memory. They may be executing simultaneously on separate CPU cores or taking turns on a single core. They use the same computer's physical RAM (random-access memory).

What prevents a browser instruction from accidentally overwriting the editor's notes? What prevents an application from modifying the operating system's critical data simply by choosing a different memory address?

On a conventional modern operating system (OS) with hardware-supported virtual memory, two important mechanisms cooperate:

- **Address-space separation:** each ordinary process has its own context in which virtual addresses are interpreted.
- **Memory protection:** the hardware and operating system restrict the operations that a process may perform on its mapped memory.

Together, these mechanisms form a fundamental isolation boundary. They do not guarantee complete security against every possible failure, vulnerability or authorized cross-process operation.

### 1.1 An everyday analogy

Consider apartment 12 in building A and apartment 12 in building B. Although the apartment numbers are identical, they refer to different physical apartments. You need both the building identity and apartment number to identify the destination. An access card may also restrict which rooms you can enter.

In computing, the building identity resembles an address-space context, the apartment number resembles a virtual address, the real room resembles the backing memory location, and the access card resembles permissions. This is an analogy: real memory uses numerical addresses, mapping metadata and hardware checks, not physical keys. Unlike the buildings, two virtual addresses may intentionally refer to the very same physical bytes.

### 1.2 Why this matters to an engineer

Isolation helps contain faulty applications, supports multiprocess workloads, and allows the OS to manage shared resources without giving every process unrestricted physical-memory access. Shared mappings can reduce redundant copies of data and enable interprocess communication. Understanding both mechanisms is necessary to reason correctly about memory usage, service boundaries, worker design and failures in larger computing systems.

### 1.3 Prerequisites and readiness

| Prior learning | What you must recall |
|---|---|
| Module 02 — Number Systems and Digital Data Representation | Hexadecimal notation, powers of two, bytes, quotient and remainder. |
| Module 04 — CPU Organization and Instruction Execution | Load, store, instruction fetch and CPU execution state. |
| Module 05 — Memory Architecture and Hierarchy | RAM, physical addressability, CPU cache versus memory. |
| Module 08 — Operating Systems and Process Management | Process, PID, thread, user/kernel privilege, system calls, IPC and synchronization. |
| Lesson 01 — Physical versus Virtual Addresses | VA versus PA, address versus stored value, noncontiguous mappings and model E. |

Before continuing, answer without notes:

1. What is the difference between the number `0x1234` as an address and a byte value at that address?
2. How many bytes are in a model E page? What is the decimal value of `0x34`?
3. What distinguishes a running process from an executable file?
4. Can two threads within a process share its address space?
5. What should you do if a monitoring tool asks for administrator or root privileges during this module?

**Readiness key:** 1. An address labels a location; the value is the contents. 2. 256 B; 52. 3. A process is a live execution/resource context; an executable is stored program material. 4. Yes, normally. 5. Cancel and use supplied sample/paper activities. If any answer is unclear, revisit the relevant prerequisite before continuing.

### 1.4 Learning objectives and boundaries

By the end, you should independently be able to:

- Define a process address space and explain why a virtual address needs its context.
- Draw two private mappings and one intentionally shared mapping.
- Explain how the OS establishes mappings and how the CPU's Memory Management Unit (MMU) enforces permitted access.
- Classify read, write and execute operations on writable, executable and unmapped regions.
- Calculate corresponding physical addresses in the supplied educational model.
- Distinguish a process's address space from individual thread execution state.
- Explain why intentionally shared writable memory needs synchronization and why isolation is not an absolute security guarantee.

**M:** mapping, process address-space identity, R/W/X protection, process versus thread sharing, shared physical pages, synchronization. **A:** address-space layout randomization (ASLR), user/kernel access, executable versus non-executable memory. **D:** real page-table manipulation, exploits, advanced system security hardening, architecture-specific permission encoding, detailed synchronization implementations, dynamic linking and copy-on-write accounting. Paging and translation internals belong to Lesson 03, page-fault resolution to Lesson 04, region organization to Lesson 05, shared-memory mechanisms to Lesson 07 and copy-on-write to Lesson 10.

## 2. Process address spaces

### 2.1 What an address space contains

An address space is the set of address labels interpreted in a particular context. A process's virtual address space is the abstraction through which its threads refer to instructions and data. Not every address in that range is necessarily usable or mapped. A legal mapped region may also lack current physical residency; residency means that its backing page is currently in physical memory.

A mapping associates a virtual range with a backing resource under specified rules. In this lesson we mainly use resident mappings to RAM. A **virtual page** is a block of virtual addresses; a **physical frame** is an equally sized block of physical memory in our fixed-size paging model. The page's virtual label need not equal its physical frame's label.

A process is not the same thing as an address space: it also includes execution and resource state. In ordinary process models, distinct processes have distinct user address-space contexts. There are specialized arrangements in which execution contexts share an address space; those are outside this lesson. Different user address spaces may still map some of the same physical pages.

### 2.2 The meaning of a virtual address

In our model, a virtual address is interpreted using the combination:

```text
(address-space context, virtual address, requested operation)
```

The context tells the translation mechanism which mappings are relevant. The operation determines which permissions are required. This expression is a conceptual description, not an actual CPU instruction format. A PID (process identifier) is an OS identifier, not a page-table index or an architectural address-space tag. The labels A and B identify contexts in our paper exercises. Real PIDs may be reused.

Two processes may both issue a load from `0x1234`. The OS and CPU do not infer that these loads refer to the same physical byte. Each is interpreted in the relevant address-space context.

### 2.3 The address space is not a private physical RAM chip

```text
Process A virtual space              Process B virtual space
┌──────────────────────┐             ┌──────────────────────┐
│ mapped instructions  │             │ mapped instructions  │
│ mapped private data  │             │ mapped private data  │
│ unmapped gaps        │             │ unmapped gaps        │
│ optional shared area │             │ optional shared area │
└──────────┬───────────┘             └──────────┬───────────┘
           │  OS-defined mappings               │
           └──────────────┬─────────────────────┘
                          ▼
                 Common physical memory pool
```

This conceptual diagram is not a real process layout or address ordering. The OS selects backing and rights. A process does not receive an entire separate set of RAM chips simply because its address space is separate. Physical capacity remains a system resource; virtual ranges can be sparse and some physical frames can be intentionally shared.

## 3. How isolation is enforced

### 3.1 OS policy and hardware mechanism

An OS kernel is the privileged core of the operating system. The kernel establishes the memory mappings and the permissions applicable to ordinary program execution. The MMU is hardware involved in translating addresses and enforcing access constraints. Page tables are translation structures managed by the OS; the next lesson explains their organization in detail.

The important distinction is **policy versus enforcement**: the OS determines which memory access should be permitted under its rules; hardware checks ordinary accesses against the configured translation and protection state. The OS does not need to run a system-call handler for every successful load or store.

```text
OS kernel: establish mappings and permissions for a context
                              │
                              ▼
CPU executes an instruction in that context
       │
       ▼
Virtual address + requested access (R, W or X)
       │
       ▼
Translation/protection logic (MMU and associated mechanisms)
       ├─ permitted + resident ──→ use physical address
       │                          └─→ cache/memory subsystem
       │
       └─ cannot satisfy access ──→ exception handled by OS
                                    ├─ potentially resolvable
                                    └─ invalid/prohibited: reject
```

The diagram groups translation and protection conceptually rather than prescribing a hardware pipeline. A translation exception is not always an application error. For example, a legitimate but not-yet-resident mapping may become resident before the instruction retries. The mechanisms and exception handling vary by architecture and OS. Lesson 04 covers this distinction.

### 3.2 Process switches

If a CPU switches from executing a thread of A to executing a thread of B, subsequent ordinary memory references must use B's relevant translation context. A translation cached for A must not be incorrectly used as a translation for B. The OS and hardware cooperate to maintain that property through context selection, translation tags and/or invalidation as appropriate. We do not assume that every switch empties a translation cache, nor do we study implementation details here.

```text
Time 1: executing A, load VA 0x1234 → mapping for A
Time 2: executing B, load VA 0x1234 → mapping for B
Time 3: executing A, load VA 0x1234 → mapping for A
```

Scheduling changes who executes. It does not require moving all of a process's memory contents to a new set of physical locations each time.

### 3.3 Privilege and system calls (A)

User mode restricts ordinary application operations. Kernel mode has more privileges and can configure protected resources. Terminology and the precise privilege levels depend on the CPU and OS. A user-mode process cannot simply select kernel privilege by writing an ordinary value into its memory.

A **system call** is a controlled interface for requesting kernel services. For example, a process can request an authorized file read into its own buffer. The kernel must enforce the applicable permissions and validate the relevant arguments and buffers. Entering the kernel does not mean the caller has gained unrestricted authority to read arbitrary physical memory or another process's private data.

The kernel itself may access memory under legitimate privileged mechanisms; it is not subject to exactly the same ordinary user-mode restrictions. Faulty or compromised privileged software can undermine the protections it is supposed to enforce.

## 4. Read, write and execute permissions

Permissions describe which operations may be performed through a mapping. In model E we use independent logical symbols:

| Symbol | Meaning | Example operation |
|---|---|---|
| R | Read | Load a byte of data. |
| W | Write | Store a new byte. |
| X | Execute | Fetch an instruction for execution. |
| — | No granted access | No ordinary read, write or instruction fetch is authorized. |

For this lesson all requests are one-byte user-mode accesses. Execute refers to permission for instruction fetch; an allowed fetch does not prove that the byte sequence encodes a valid instruction or that the subsequent program behavior is valid. Real processors and operating systems can constrain which combinations of access permissions are representable and may impose additional checks. E is not a specification of hardware permission bits.

### 4.1 Mandatory access matrix

| Region (E) | Read | Write | Execute |
|---|---|---|---|
| Mapped, resident R/W | Allowed | Allowed | Denied |
| Mapped, resident R/X | Allowed | Denied | Allowed |
| Unmapped | Denied | Denied | Denied |

The first two rows grant only the explicitly listed operations. The third row has no valid mapping at all. A mapped but inaccessible page and an unmapped page can both reject ordinary access, yet their metadata and OS handling may differ. The distinction matters when interpreting exceptions later.

### 4.2 Why these permissions are useful

Executable code is commonly mapped with read/execute permissions to permit instruction fetch without permitting ordinary modification. Writable application data is commonly mapped read/write without execute permissions. Exact permissions depend on the OS, architecture, executable and runtime; some systems support just-in-time (JIT) compilation with controlled permission changes. Details of executable formats and JIT runtimes are deferred.

An ordinary store into a truly R/X region in E is rejected. It does not change that region's contents. A read-only mapping is not the same as a globally immutable physical page: another authorized mapping or privileged mechanism may have different rights. In our shared-code fixture all participating user mappings are R/X.

### 4.3 Address-space layout randomization (A)

ASLR means Address Space Layout Randomization. Where supported and enabled, it varies locations of selected address-space regions to make them less predictable. It is complementary to permissions and address-space separation, not a replacement for either. Two processes using different virtual addresses can still share a physical page; two processes using the same address need not share anything. Do not inspect actual addresses, change security settings or attempt to defeat protections.

## 5. Common educational model E: private and shared mappings

### 5.1 Model assumptions and notation

| Property | Value |
|---|---|
| Addressable unit | One byte (B) |
| Virtual width and range | 16 bits; `0x0000–0xFFFF` (64 KiB) |
| Physical width and range | 15 bits; `0x0000–0x7FFF` (32 KiB modeled RAM) |
| Page/frame size P | 256 B = 2^8 B |
| Virtual page number (VPN) | `0x00–0xFF` (256 pages) |
| Physical frame number (PFN) | `0x00–0x7F` (128 frames) |
| Access | One byte, user mode, no cross-page accesses |
| Translation | Abstract single-level mappings; no real page-table encoding or timing |
| Other assumptions | No huge pages, ASLR, kernel mappings or within-process aliases; no reclaim or remapping in this fixture. All specified mappings are resident. Unspecified VPNs are unmapped. |

`0x` indicates hexadecimal. KiB = 1024 B. VA (also written V) = virtual address; PA = physical address. Offset is the byte displacement from the beginning of a page or frame. The two quantities use the same offset because the pages and frames have the same size.

Use the Lesson 01 method:

```text
VPN = floor(V / P)
offset = V mod P
PA = PFN × P + offset      (only for permitted resident accesses)
```

`floor` means round the quotient down to an integer; `mod` is the remainder of division; `×` is multiplication. Here P = 256. Verify `0 ≤ offset < P`, `V = VPN × P + offset` and `0 ≤ PA ≤ 0x7FFF`. Do not report a usable PA for a denied, unmapped or nonresident access at that step. Lesson 03 will extend this arithmetic to page-table and TLB (Translation Lookaside Buffer) exercises.

### 5.2 Original roadmap mapping diagram (MODEL)

```text
Process A VPN 0x12 ── R/W ──→ frame 0x05 (A private)
Process B VPN 0x12 ── R/W ──→ frame 0x09 (B private)
Process A VPN 0x40 ── R/X ──┐
Process B VPN 0x50 ── R/X ──┴→ frame 0x20 (shared code)
```

| Context | VPN | Inclusive virtual range | PFN | Inclusive physical range | Permission | Relationship |
|---|---|---|---|---|---|---|
| A | `0x12` | `0x1200–0x12FF` | `0x05` | `0x0500–0x05FF` | R/W | A private data |
| B | `0x12` | `0x1200–0x12FF` | `0x09` | `0x0900–0x09FF` | R/W | B private data |
| A | `0x40` | `0x4000–0x40FF` | `0x20` | `0x2000–0x20FF` | R/X | Shared code |
| B | `0x50` | `0x5000–0x50FF` | `0x20` | `0x2000–0x20FF` | R/X | Shared code |

All other virtual pages in each context are unmapped for this exercise. The table describes the entire fixture. It is separate from any differently specified exercise in Lesson 01. These are invented addresses, not the locations of real processes or physical RAM on your computer.

### 5.3 Worked example A: same virtual address, different physical bytes

Both A and B read virtual address `0x1234`.

**Step 1 — Convert and split the address.**

```text
0x1234 = 1×4096 + 2×256 + 3×16 + 4
       = 4096 + 512 + 48 + 4
       = 4660
4660 = 18 × 256 + 52
VPN = 18 = 0x12
offset = 52 = 0x34
```

**Step 2 — Use A's mapping.** A maps VPN `0x12` to PFN `0x05` with R/W rights. The read is permitted.

```text
PA(A) = 5 × 256 + 52
      = 1280 + 52
      = 1332 = 0x0534
```

**Step 3 — Use B's mapping.** B maps VPN `0x12` to PFN `0x09` with R/W rights. The read is permitted.

```text
PA(B) = 9 × 256 + 52
      = 2304 + 52
      = 2356 = 0x0934
```

**Step 4 — Independently check.** A's address lies inside `0x0500–0x05FF`; B's inside `0x0900–0x09FF`. Each low byte equals `0x34`. The two frame ranges do not overlap. Both results lie inside the modeled physical range. Therefore the reads refer to distinct physical bytes even though the virtual address is identical.

### 5.4 Worked example B: private store and resulting state

Suppose the initial byte values in the two private frames are as follows (SAMPLE). The values are deliberately arbitrary.

| Step | A's byte at PA `0x0534` | B's byte at PA `0x0934` |
|---|---|---|
| Initial state | `0x11` | `0x22` |
| A stores `0x77` to VA `0x1234` | `0x77` | `0x22` |
| B reads VA `0x1234` | `0x77` (unchanged) | `0x22` (read result) |

A's mapping permits writing, and its target is A's physical byte. Under the fixture's assumptions B is not affected by this store. A read of `0x1234` in B cannot target A's private frame merely because the addresses match. No shared mappings or other side effects are assumed for these private data bytes.

### 5.5 Worked example C: different virtual addresses, same shared physical byte

A reads `0x4001`; B reads `0x5001`.

```text
A: VPN = 0x40, offset = 0x01, PFN = 0x20
B: VPN = 0x50, offset = 0x01, PFN = 0x20
PFN 0x20 = 32 decimal
PA = 32 × 256 + 1 = 8193 = 0x2001
```

Both mappings allow reading and both refer to the same physical byte. Both also allow instruction fetch under E's X permission. A store to `0x4001` is denied because A's mapping has no W permission. A store by B through `0x5001` is denied for the same reason. A denied access yields no usable PA for that operation in E; it does not alter the shared page. The earlier computed `0x2001` is the target of permitted reads or fetches, not a successful write address.

### 5.6 Worked example D: unmapped and boundary cases

A attempts a read from `0x5001`. Only A's VPNs `0x12` and `0x40` are mapped in this fixture. A's VPN `0x50` is absent, even though B has that VPN. Deny the access; no PA is reported.

A reads `0x12FF`: offset 255, PA `0x05FF`, the final byte of A's private frame. A then reads `0x1300`: offset 0 in the next virtual page. VPN `0x13` is absent in this fixture, so deny. The fact that the addresses are adjacent does not grant permission to access the next page. Each request is a separate one-byte access.

## 6. Processes versus threads

A thread is an execution path within a process. Ordinary threads in the same process share the process's virtual address space and can normally access the same mapped data and code under the applicable protections. Each thread has its own execution state, including its register state and typically its own stack. A stack is memory used for execution state and temporary storage; its detailed organization belongs to Lesson 05 and later runtime modules.

```text
Process A: one virtual address-space context
┌──────────────────────────────────────────────┐
│ Thread T1: register state + stack region 1    │
│ Thread T2: register state + stack region 2    │
│                 │                 │           │
│                 └────────┬────────┘           │
│                   shared mapped data/code    │
└──────────────────────────────────────────────┘

Process B: separate virtual address-space context
```

The stack regions are part of the process's address space, not a guarantee of hardware isolation between threads. A thread can ordinarily reference another thread's mapped stack memory if it knows a valid address and the protection allows it. Thread-local storage is a programming/runtime convention for per-thread data, not a general replacement for process isolation.

**MODEL:** If T1 and T2 belong to A in §5 and both read `0x1234`, both refer to A's PA `0x0534`. If T1 writes that byte and T2 later reads it under appropriate synchronization, T2 can observe the changed value. If a thread of B reads its own `0x1234`, it uses B's mapping to `0x0934` instead.

## 7. Intentional sharing and synchronization

### 7.1 Private data versus shared code versus shared writable data

| Relationship | Physical backing | Intended behavior |
|---|---|---|
| Private data in the §5 fixture | Separate physical frames | A's ordinary writes do not change B's private bytes. |
| Shared R/X code in the §5 fixture | Same physical frame | Each can read/fetch through its mapping; neither can write through that mapping. |
| Intentionally shared writable data | Same physical frame under shared semantics | Authorized processes can exchange data, subject to synchronization. |

Private logical mappings do not always require separate physical frames at every moment in real systems. Copy-on-write (COW) can initially share physical backing while preserving private-write semantics. This is introduced in Lesson 10. Do not confuse COW with shared writable memory. Shared libraries and file-backed mappings are developed in Lesson 07; mapping and page-fault principles in Lesson 04.

### 7.2 Worked example E: authorized shared IPC frame (separate extension)

IPC means Interprocess Communication: processes exchanging information under defined rules. Extend the §5 model with the following two resident mappings. All original mappings remain unchanged. The new virtual pages were previously unmapped, and frame `0x30` is assumed available for intentional shared backing. This is a new paper fixture, not a claim that the original mapping has changed.

```text
Process A VPN 0x60 ── R/W ──┐
                            ├──→ frame 0x30 (shared IPC data)
Process B VPN 0x70 ── R/W ──┘
```

| Context | VPN | Virtual range | PFN | Physical range |
|---|---|---|---|---|
| A | `0x60` | `0x6000–0x60FF` | `0x30` | `0x3000–0x30FF` |
| B | `0x70` | `0x7000–0x70FF` | `0x30` | `0x3000–0x30FF` |

A writes virtual `0x6007`; B reads virtual `0x7007`. Both have offset 7. PFN `0x30` equals 48 decimal.

```text
PA = 48 × 256 + 7 = 12288 + 7 = 12295 = 0x3007
```

Both mappings authorize reading and writing. Assume the shared byte initially contains `0x00`. A writes `0x2A` (42 decimal). B performs its read after the write has been made visible through a suitable synchronization protocol. B reads `0x2A`. Either A or B may change the shared byte under the fixture's permissions and agreed protocol. The processes remain isolated for their private bytes.

### 7.3 Why shared memory needs coordination

Permissions answer: **May this operation access the memory?** Synchronization answers: **When and in what order may cooperating execution paths perform operations?** One does not replace the other.

Suppose the shared byte represents a counter initially 10 decimal. Both processes intend to increment it once. In a simplified sequentially consistent paper model, each increment consists of a separate read, local addition and write. No other changes occur.

| Event | A's local value | B's local value | Shared counter |
|---|---:|---:|---:|
| Initial | — | — | 10 |
| A reads | 10 | — | 10 |
| B reads | 10 | 10 | 10 |
| A adds 1 and writes | 11 | 10 | 11 |
| B adds 1 and writes | 11 | 11 | 11 |

The expected result is 12, but the recorded result is 11. This is a lost update, a simple race-condition illustration. Every operation can be permitted by the MMU and still produce a logically wrong result. Real memory ordering and language-level data-race rules may be more complicated; this table is a conceptual interleaving, not executable code or a promise about an unsynchronized language program.

If both processes use a suitable process-shared lock around each complete read–modify–write operation, and the synchronization mechanism provides the necessary ordering and visibility, one can complete before the other begins its protected update: 10 → 11 → 12. The lock is a shared coordination mechanism, not an ordinary private lock independently created by each process. Atomic operations and correct lock implementation are reserved for later learning.

## 8. Protection boundaries, engineering use and trade-offs

### 8.1 What isolation does and does not promise

Isolation restricts ordinary direct memory accesses to authorized mappings and reduces the chance that a faulty program corrupts another application's private memory. It does not make every application trustworthy. A process may still expose data through an authorized interface, share sensitive data by mistake, have a memory-safety bug, or suffer from vulnerabilities in privileged software or hardware. Permissions also do not automatically prevent denial of service, exhaustion of shared resources, or indirect information leakage. Those topics have separate security and reliability modules.

Never attempt to validate isolation by probing arbitrary addresses, reading another application's memory, disabling protection or modifying page tables. A permission error in a real application is a diagnostic observation, not a reason to bypass restrictions.

### 8.2 Industry applications and downstream relevance

| Discipline | Why this concept matters |
|---|---|
| Software Engineering | Choose processes for stronger ordinary memory boundaries and threads for shared in-process data, with appropriate error handling and synchronization. |
| Backend and Distributed Systems | Separate workers and services; use explicit IPC or service interfaces. Ordinary address-space separation is not a full tenant authorization policy. |
| Data Engineering | Reason about isolated processing workers, shared read-only datasets and safe data exchange without assuming every worker needs a full private copy. |
| DevOps, SRE and Platform Engineering | Interpret process boundaries when investigating worker failures and resource consumption; combine OS isolation with appropriate resource and access controls. |
| ML, Deep Learning and MLOps | Understand how training or data-loader workers can have private state and intentionally share data. Sharing depends on the runtime and workload. |
| Generative AI and Agentic AI | Design worker boundaries for inference and tool execution. Do not rely solely on process separation for untrusted inputs, credentials or tenant policy. |
| AI Infrastructure | Understand why virtual addresses, worker count and physical memory consumption are different quantities; later learn shared-page accounting and device memory. |

For example, a model-serving system might run several worker processes. Their mutable request state should not be unintentionally shared, while common read-only code or mapped model data may be shareable if supported and correctly configured. This is a design possibility, not a guarantee of memory savings or a measured production result. Host RAM and GPU VRAM (device video/random-access memory terminology) are distinct resource domains; GPU architecture is a later module.

### 8.3 Engineering trade-offs

| Design choice | Benefit | Cost or constraint |
|---|---|---|
| Separate process address spaces | Protection and fault containment between ordinary processes | Translation metadata, resource ownership, process communication and management overhead. |
| Threads sharing a process | Easy access to shared data and resources | Synchronization obligations; faulty threads may corrupt common process state. |
| Shared code pages | Potentially avoid redundant physical copies | Correct mapping rights, backing compatibility and accounting needed. |
| Shared writable pages | Efficient data exchange without necessarily copying payloads through an IPC transport | Synchronization, authorization, lifetime, consistency and confidentiality obligations. |
| Restricted executable regions | Limits which mappings may be used for instruction fetch | Runtime and architecture constraints; not a complete security solution. |

These are qualitative trade-offs. Actual overhead and physical sharing depend on architecture, OS, workload, runtime and configuration. Do not turn them into universal performance rankings. Detailed translation overhead belongs to Lesson 03; physical memory accounting to Lessons 07, 09 and 10.

## 9. Common mistakes and corrections

| Misconception | Correct reasoning |
|---|---|
| The same virtual address always refers to the same physical memory. | A mapping is interpreted in its address-space context. |
| Different virtual addresses cannot refer to the same physical byte. | Different mappings may intentionally refer to the same frame and offset. |
| A process owns a separate physical RAM chip. | It has a virtual address-space abstraction backed by system resources. |
| A valid-looking number must be a mapped address. | Being in the numerical range does not establish mapping, permission or residency. |
| Readable memory is automatically writable or executable. | Operations require their applicable permissions. |
| An execute-permitted byte is necessarily a valid instruction. | Permission and instruction validity are separate checks. |
| A denied access has a usable translated PA for that operation. | E reports no PA for a denied/unmapped/nonresident access at that step. |
| Every thread has a separate process address space. | Ordinary threads share their process's address space but have separate execution state. |
| Separate thread stacks mean threads cannot access each other's stack bytes. | Stacks are regions within the shared address space; stack ownership is not generally a separate hardware boundary. |
| A system call gives the caller kernel authority. | The kernel performs controlled services and enforces applicable access rules. |
| Shared writable memory eliminates race conditions. | Correct synchronization is required for coordinated shared access. |
| A private mapping is never physically shared. | Real systems may use COW while preserving private-write semantics. |
| ASLR is the same as memory protection. | Randomization and access checks are different mechanisms. |
| Process isolation guarantees complete security. | It is one protection layer, not proof against all vulnerabilities or shared-resource failures. |

## 10. Safe practical activity — paper only

### 10.1 Safety and evidence contract

Use paper, pencil and an ordinary calculator if needed. All example addresses and values are invented. There is no need for software installation, terminal commands, live monitoring, privilege escalation, actual allocation, memory dumps or hardware inspection. No test payload allocation, intentional swap activity or test-file creation is required. Do not trigger faults or inspect live page tables, restricted mappings, physical memory, another process's memory or `/proc/pagemap`. Do not modify swap, security settings, cache or kernel configuration. Do not terminate other applications. If any tool requests elevated privileges, cancel and use the paper route.

Label your work `MODEL` for an assumed architecture, `CALC` for your own arithmetic, `THEORY` for a mechanism, and `SAMPLE` for invented case values. `LIVE` is reserved for actual learner observations; no live data is required in this lesson. Use `UNKNOWN` for unverified information. Do not record real addresses, PID dumps, private memory contents, usernames, confidential paths or credentials. Keep process aliases A/B and document assumptions and units. Reading the solutions is not evidence that you independently solved them.

### 10.2 Exercises — attempt independently before consulting the key

Use the exact §5.2 fixture unless an exercise explicitly says otherwise. For every numerical answer, show the VPN, offset, permission decision and PA if permitted. Check that the offset and ranges are consistent. For a denied operation write the reason and `—` for PA.

| ID | Task |
|---|---|
| P01 | Redraw the original diagram using two virtual boxes per process and a pool of three distinct physical frames. Label all permissions. |
| P02 | A and B both read `0x1234`. Calculate both PAs from first principles and explain why the same VA does not prove sharing. |
| P03 | Independently fill the nine-cell access matrix for R/W, R/X and unmapped regions, with columns R, W and X. |
| P04 | A writes `0x12FF`; B executes from `0x1234`; A writes `0x4001`; B executes from `0x5001`. Classify each operation. |
| P05 | A reads `0x5001`; B reads `0x4001`; A reads `0x1300`. Explain each result. |
| P06 | A reads `0x40FF`; B reads `0x50FF`. Calculate both permitted PAs and explain why different VAs refer to one physical byte. |
| P07 | A has two threads T1 and T2. T1 writes to `0x1234`; T2 reads it after synchronized completion. Compare that with a read by B. Sketch the address-space and execution-state relationship. |
| P08 | Use the §7.2 extension. Draw the shared IPC frame, compute PAs for A's write to `0x60FE` and B's read of `0x70FE`, and state who may change the byte. Explain what is needed for a reliable observation of the new value. |
| P09 | Shared counter starts at 20. A and B each read before either writes, increment locally by one and write once. Give the final value. Contrast with correct serialized updates and explain why permissions alone are insufficient. |
| P10 | Explain why entering a system call does not permit arbitrary cross-process reads, why ASLR is not isolation, and why an actual unauthorized memory probe is prohibited. |

### 10.3 Answer key (CALC and MODEL, not LIVE)

**P01:** A's `0x12→0x05` and B's `0x12→0x09` each R/W. A's `0x40` and B's `0x50` each map to `0x20` with R/X. Draw three distinct physical frames, not four. All other pages absent.

**P02:** `0x1234 = 4660 = 18×256+52`. A: `5×256+52=1332=0x0534`. B: `9×256+52=2356=0x0934`. Same offset, different physical frames and distinct byte targets.

**P03:** R/W = allowed, allowed, denied. R/X = allowed, denied, allowed. Unmapped = denied, denied, denied. All nine entries must be correct.

**P04–P06:**

| ID | Context | VA | Op | VPN | Offset | Decision | PA |
|---|---|---|---|---|---|---|---|
| P04a | A | `0x12FF` | W | `0x12` | `0xFF` | Allowed | `0x05FF` |
| P04b | B | `0x1234` | X | `0x12` | `0x34` | Denied: no X | — |
| P04c | A | `0x4001` | W | `0x40` | `0x01` | Denied: no W | — |
| P04d | B | `0x5001` | X | `0x50` | `0x01` | Allowed fetch | `0x2001` |
| P05a | A | `0x5001` | R | `0x50` | `0x01` | Unmapped | — |
| P05b | B | `0x4001` | R | `0x40` | `0x01` | Unmapped | — |
| P05c | A | `0x1300` | R | `0x13` | `0x00` | Unmapped | — |
| P06a | A | `0x40FF` | R | `0x40` | `0xFF` | Allowed | `0x20FF` |
| P06b | B | `0x50FF` | R | `0x50` | `0xFF` | Allowed | `0x20FF` |

For P04a: `5×256+255=1535=0x05FF`. For P04d: `32×256+1=8193=0x2001`. For P06: `32×256+255=8447=0x20FF`. Check each low byte and permitted frame range. For denied accesses, a valid VPN and offset calculation does not grant a usable PA. P05 demonstrates that a page in the other process does not become mapped in the current one. P06 demonstrates deliberate sharing.

**P07:** Both A threads use A's `0x0534`; T2 may observe T1's new value with the stipulated synchronization. B uses `0x0934` and its private byte is not affected by T1's ordinary store in this fixture. The sketch should show one context for A, distinct register states and stack regions, and separate B context.

**P08:** A's VPN `0x60`, B's `0x70`; each offset `0xFE = 254`. PFN `0x30 = 48`, so `PA = 48×256+254 = 12542 = 0x30FE` for each permitted access. Both can change that physical byte under the stated R/W permissions and shared mapping contract. Coordinate accesses with appropriate synchronization and visibility guarantees.

**P09:** Both read 20, compute 21, and write 21. Final 21, not 22. Correct serialized increments yield 20 → 21 → 22. The MMU enforces the access permissions, not the application invariant that two increments must be reflected in the total.

**P10:** A system call requests a controlled service and the OS enforces the applicable authorization; it does not grant the user unrestricted kernel privileges. ASLR reduces address predictability rather than replacing mapping and permission checks. Live probing may violate privacy, access controls or operational safety and is outside the authorized paper-only activity.

## 11. Independent mastery and remediation

### 11.1 Core mastery assessment (closed notes)

Complete the following before opening the answer key or moving to Lesson 03. A calculator is allowed. Use §5.2 as the stated model; reproduce the mapping diagram from memory first, then compare it with §5.2. The goal is to demonstrate reasoning, not recall hexadecimal answers without context.

| Gate | Required independent evidence |
|---|---|
| G02-1 | Reproduce the complete original two-process diagram, with three distinct physical frames and correct rights. |
| G02-2 | Calculate both private PAs for VA `0x1234`, including quotient, remainder, multiplication and checks. Both must be correct. |
| G02-3 | Fill all nine access-matrix entries correctly. |
| G02-4 | Show both shared code addresses `0x4001` and `0x5001` map to the same byte for permitted reads; explain why both stores fail. |
| G02-5 | Explain valid read, prohibited write, unmapped access and authorized shared writable access. Distinguish fault resolution from invalid access at awareness depth. |
| G02-6 | Draw A's two threads sharing the process context, explain separate execution state and give a correct shared-counter synchronization explanation. |
| G02-7 | Distinguish OS mapping policy from MMU enforcement, system-call privilege boundaries and the limitations of isolation. |
| G02-8 | Explain why real address probing is prohibited and correctly label the paper work; no private information or unsafe operations. |

The labels G02-1 through G02-8 are local lesson checkpoints, not the module's guided lab G, nor additional project acceptance criteria.

### 11.2 Fresh retest fixture (MODEL)

Use the same E dimensions and one-byte user-mode assumptions, but replace the entire §5 fixture for this retest. All listed mappings are resident and all unspecified VPNs are unmapped. There is no within-process aliasing.

| Context | VPN | PFN | Rights |
|---|---|---|---|
| A | `0x22` | `0x11` | R/W |
| B | `0x22` | `0x03` | R/W |
| A | `0x44` | `0x2A` | R/X |
| B | `0x55` | `0x2A` | R/X |

Without hints:

1. Draw the two private mappings and shared code mapping.
2. Calculate A and B's read PA for `0x22AB`.
3. Calculate A's permitted instruction-fetch PA for `0x44FF` and B's read PA for `0x55FF`.
4. Decide whether A may write `0x44FF`, B may execute `0x2200`, and B may read `0x4400`.
5. Reconstruct all nine matrix entries, explain the role of context and MMU, and distinguish authorized sharing from a security violation.
6. State the synchronization requirement for a separate shared writable counter, and name three prohibited live actions.

**Retest key — read only after attempting:**

- A and B have different private frames `0x11` and `0x03`; shared frame `0x2A` has two R/X mappings.
- `0x22AB = 34×256+171`; VPN `0x22`, offset `0xAB`. A: `17×256+171=4523=0x11AB`. B: `3×256+171=939=0x03AB`.
- `0x44FF` and `0x55FF` each offset 255, PFN `0x2A=42`. `42×256+255=11007=0x2AFF`. Both specified accesses permitted.
- A's store denied (no W); B's instruction fetch denied (no X); B's `0x4400` read unmapped. No usable PA for any of the three denied operations.
- R/W permits R and W only; R/X permits R and X only; unmapped permits none. Context selects relevant mapping; hardware enforces access rights established under OS policy. Authorized shared mappings do not imply unrestricted access to private regions.
- Use a correct shared synchronization protocol; no arbitrary memory probes, privileged changes or deliberate faults/stress. Equivalent explicitly prohibited actions are acceptable.

### 11.3 Scoring and completion rule

| Score | Meaning |
|---|---|
| 0 | Not demonstrated, incorrect or unable to explain. |
| 1 | Partially demonstrated or completed using hints, corrections or answer copying. |
| 2 | Independently correct with reasoning, arithmetic, checks and applicable safety requirements. |

The lesson is mastered only when all core checkpoints are demonstrated at 2, including the roadmap's mandatory all-nine permission matrix, both private PAs, correct shared mapping and safe reasoning. A correct average cannot compensate for a missed core skill. If any checkpoint is 0 or 1, revisit its corresponding section, document the error and correct it, and complete a fresh independent variant with different valid VPNs, PFNs or offsets. Have the variant and answer checked without using the key during the attempt. A safety/evidence failure requires stopping the activity, correcting the issue and demonstrating safe paper-based understanding before proceeding.

### 11.4 Learning-notes entry and next lesson

In [learning-notes.md](learning-notes.md), complete the entry for this exact filename. Record the date and time spent, your own concise explanation, an annotated diagram or formula, one worked calculation with intermediate steps and assumptions/units, the applicable source IDs and relevant section from the module reference register, a boundary/error case, one downstream use and a question to resolve. Record evidence type, mistakes, correction, independent retest result and mastery score. Revisit your explanation the next day and one week later. Time spent and reading a solution are not mastery evidence.

- [ ] I can explain why two processes may use the same VA without referring to the same physical data.
- [ ] I can draw the private and shared mappings and verify both private PAs.
- [ ] I can correctly classify all nine permission combinations.
- [ ] I distinguish ordinary shared writable data from private semantics and shared R/X code.
- [ ] I can explain process/thread distinctions and synchronization.
- [ ] I understand the OS/MMU responsibilities and the limits of isolation.
- [ ] I completed independent work safely, labeled evidence honestly and corrected all core errors.

Return to [README.md](README.md) for module navigation. After meeting this lesson's gate, proceed to [03-pages-page-tables-mmu-and-tlb.md](03-pages-page-tables-mmu-and-tlb.md), where the translation structures and mechanisms will be developed systematically. Do not infer learner mastery from file delivery alone.
