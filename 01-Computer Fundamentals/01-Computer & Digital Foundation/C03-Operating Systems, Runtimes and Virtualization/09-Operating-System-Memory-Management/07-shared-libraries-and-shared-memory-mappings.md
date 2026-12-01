# 07 — Shared Libraries and Shared Memory Mappings

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C03-Operating Systems, Runtimes and Virtualization/`  
**Module:** `09-Operating-System-Memory-Management/`  
**Lesson:** `07-shared-libraries-and-shared-memory-mappings.md`

[Module overview](README.md) · [Learning notes](learning-notes.md) · [Previous lesson](06-allocation-deallocation-and-object-lifetime-intuition.md) · [Next lesson](08-swap-pagefile-and-memory-pressure.md)

## 1. Introduction: separate processes, common resources

Imagine three document-processing workers on a server. Each worker needs the same machine instructions for a library that decodes documents, but each worker has its own current document, temporary variables and execution state. Keeping three independent physical copies of identical immutable instructions may waste RAM. On the other hand, forcing all three workers to use the same writable variables could corrupt their work or expose information that should remain private.

An operating system (OS) can address these two concerns separately. It can maintain separate virtual address spaces while allowing selected virtual pages to refer to the same physical backing. It can also deliberately provide a region through which authorized processes exchange data. Sharing is a controlled relationship between mappings, not a removal of process isolation.

A **shared library** is a reusable compiled software component that an application can load and use rather than necessarily embedding all its implementation in the application's own executable. A **shared memory mapping** is an authorized mapping of a region whose relevant changes are intended to be visible to other participants under the mapping's semantics. Read-only physical page sharing for library instructions is not the same as shared writable application state. A library may have shared code and private writable data at the same time.

The central engineering question is not simply, "Is this memory shared?" Ask what is shared, by whom, with which permissions, through which backing object, for how long, and according to which synchronization and accounting rules.

### 1.1 Prerequisites and readiness

| Required knowledge | Recall before studying |
|---|---|
| Module 08 — Operating Systems and Process Management | Process versus thread, interprocess communication (IPC), race conditions, mutex intuition. |
| Lesson 01 — Physical versus Virtual Addresses | Address label versus stored value; virtual and physical address spaces. |
| Lesson 02 — Process Address Spaces and Isolation | Per-process mappings, R/W/X permissions, intentionally shared pages. |
| Lesson 03 — Pages, Page Tables, MMU and TLB | Virtual page, physical frame, VPN, PFN, offset and translation. |
| Lesson 04 — Page Faults, Demand Paging and Memory Mapping | Anonymous/file-backed and private/shared axes; mapping versus residency. |
| Lesson 05 — Stack, Heap, Code and Data Segments | Code, writable data, per-thread stacks, mapped dependencies. |
| Lesson 06 — Allocation, Deallocation and Object Lifetime | Logical ownership, allocator reuse, mapping and residency are different. |

Entry self-check (closed notes): (1) Can A and B use identical virtual addresses but refer to different bytes? (2) Can different virtual addresses refer to one physical byte? (3) Does a mapped file have to be completely resident? (4) Can a genuinely R/X mapping be written through in model E? (5) Is a read-modify-write increment necessarily indivisible? (6) Convert 3 MiB into KiB.

Answers: yes; yes, if mappings permit; no; no; no, unless appropriate atomicity is established; 3072 KiB. Remediate any incorrect prerequisite before continuing. Delivery of a previous file is not evidence of mastery.

### 1.2 Learning objectives and depth boundaries

After this lesson, independently:

- Explain why reusable libraries exist and why separate processes can use the same library without sharing ordinary application variables.
- Draw the relationship between a backing object, process-specific virtual mappings, permissions, and resident physical frames.
- Calculate translations for permitted private and shared mappings in model E, identifying when distinct virtual addresses target the same physical byte.
- Distinguish read-only shared code, private writable data, private file mappings and explicitly shared writable memory.
- Explain how shared memory supports IPC and demonstrate why synchronization and an agreed data layout are required.
- Calculate individual resident set size (RSS), summed RSS, unique modeled resident bytes and memory savings relative to a fully duplicated baseline.
- Explain the distinction between visibility, synchronization, backing lifetime and persistence.
- Compare ordinary file reads, shared mapping and socket-based communication at conceptual depth; discuss security and performance trade-offs.

**M (master):** backing object, separate virtual mapping, read-only versus writable sharing, synchronization and unique resident accounting. **A (awareness):** dynamic linking, shared-file mapping, private copy-on-write preview, platform-specific shared-object lifetime. **D (defer):** linker and relocation implementation, shared-memory API programming, detailed synchronization primitives and memory-ordering implementation, security implementation, detailed PSS/USS accounting (Lesson 09), and copy-on-write ledgers (Lesson 10). No programming or privileged operations are required.

## 2. Four identities: object, mapping, frame and value

A **backing object** supplies or represents the contents associated with a mapping: for example, a library file, an ordinary data file, or an operating-system shared memory object. A **mapping** associates a process's virtual range with backing and access rules. A **frame** is a unit of physical RAM. A **value** is the content stored at a location.

These identities answer different questions. The file can exist even when nobody maps it; the mapping can exist even while its pages are nonresident; the physical frames may change over time as the OS reclaims or reloads pages. Two mappings can refer to the same object but different file offsets. They may also refer to the same object and offset without currently sharing a physical page, depending on mapping semantics, modifications and residency.

```text
THEORY: same backing page, two independent virtual mappings

Process A: VA range A ── mapping (object L, offset K, R/X) ──┐
                                                            ├── resident frame F
Process B: VA range B ── mapping (object L, offset K, R/X) ──┘         │
                                                                     └── byte contents

Object L: logical backing; F: current resident physical backing.
A and B need not use the same virtual addresses.
```

The OS establishes mappings and the CPU's Memory Management Unit (MMU) translates and enforces applicable rights. The Translation Lookaside Buffer (TLB) can cache translations for the respective address spaces; it does not create the sharing relationship. If a legal mapping is nonresident, a page fault may be resolved by attaching an existing cached page or fetching/creating backing as appropriate (Lesson 04). The page tables identify currently usable translations; higher-level OS metadata describes regions and backing relationships.

A shared frame is still one frame even if several page-table entries point to it. Sharing is meaningful at a specified time and scope. It is not a guarantee that identical files or identical byte values will automatically be deduplicated. Two unrelated copies of the same bytes can occupy distinct frames. Identifying backing objects and resident page identities matters more than comparing content or addresses.

### 2.1 Mapping permissions and isolation

Permissions are attached to mappings and enforced in their context, not inferred from the word "shared." One mapping may be read-only while another authorized mapping of the same shared object is writable. A read-only mapping prevents stores through that mapping; it does not, by itself, guarantee that no authorized writer elsewhere can modify the backing. In the shared-library code example below all participating code mappings are R/X.

| Question | Correct reasoning |
|---|---|
| Same virtual address in two processes? | Consult each process's mapping separately. |
| Different virtual addresses? | They may target one frame if intentionally mapped to common backing. |
| Same backing file? | Compare relevant offsets, residency and mapping semantics. |
| R-only mapping? | Ordinary reads may be allowed, writes are denied through that mapping in E. |
| Shared writable mapping? | Only authorized participants may write, and they must coordinate. |
| Shared code? | Does not authorize access to unrelated private data or grant kernel privilege. |

The existence of authorized sharing is not a contradiction of isolation. Isolation limits which memory is accessible, and sharing is an explicit exception for selected regions. Neither mechanism alone provides absolute security against software bugs, misconfiguration or vulnerabilities.

## 3. Shared libraries: reuse instructions, preserve process state

### 3.1 What a library provides

A library supplies reusable functions and often supporting data. A math library might provide numerical operations; an image library might provide decoding functions. Applications can use the same library implementation rather than each author writing it from scratch. At a conceptual level, a library may be linked into an executable at build time (static linking) or loaded as a separate component at load time or during execution (dynamic linking). A dynamically loaded library can have its own mapped code and data regions. Common names include shared objects (`.so`) on Linux and dynamic-link libraries (`.dll`) on Windows; macOS also supports dynamic libraries (`.dylib`). These are platform examples, not interchangeable file formats.

The loader and runtime arrange the mappings and make the relevant functions available. This lesson does not teach build commands, symbol resolution, relocation algorithms, or ABI (application binary interface) internals. These belong to later runtime and programming topics.

### 3.2 Why code may be physically shared

Library instruction pages that have the same backing and do not need per-process modifications can often be mapped into many processes. A single clean resident backing page can support instruction fetches by different processes. Each process still has its own program counter, registers, address-space metadata, private data and thread stacks. The same machine instruction can operate on different private operands in different processes. For instance, a decoding function can read worker A's document when called by A, and worker B's document when called by B, without their temporary data being implicitly shared.

Original conceptual diagram:

```text
A virtual code 0x4000 ─┐          ┌─ library text frame L0 (R/X)
B virtual code 0x5000 ─┴──────────┘
A private writable data ─────────── frame A0
B private writable data ─────────── frame B0
A shared IPC mapping ─┐
B shared IPC mapping ─┴──────────── frame S0 (R/W, coordination needed)
```

The diagram has four distinct physical frame identities: L0, A0, B0 and S0. L0 is shared read/execute code; A0 and B0 are different private frames; S0 is an intentionally shared writable frame. This is a schematic, not a complete address space or an actual hardware configuration.

### 3.3 Writable library data is a separate issue

A library may also contain constants, writable globals, initialized data and zero-initialized data. Some mappings may be shareable while others must preserve per-process state. Writable library data can use private mappings, including initial physical sharing with private copy-on-write semantics where supported. A loader may need to modify some pages for process-specific reasons; those pages need not remain physically shared. Not every page of a loaded library is resident, and not every resident page is shared. The exact result depends on the platform, library format, loader, modifications and OS memory management.

Example: a compression library has instructions for processing a block and a mutable variable representing the current work state. A and B can execute shared instructions without sharing their mutable variable. Ordinary private writes by A must not change B's private variable. If the library explicitly establishes an authorized shared object, that particular object follows its shared mapping contract, not the ordinary private-data assumption.

### 3.4 Practical distinction from static linking (awareness)

Dynamic linking may reduce duplicated code backing and simplify reuse across applications. It also creates dependency and version-compatibility requirements. Static linking can make an executable more self-contained with respect to the linked code, but multiple distinct executable files may contain duplicated library instructions. Neither approach guarantees a particular RSS or performance result: even a statically linked executable can have its own file-backed code pages shared by multiple instances of that executable. Compare actual resident pages and deployment constraints, not just library file sizes or linking labels.

## 4. Shared memory mappings and the two mapping axes

### 4.1 Revisit anonymous/file-backed and private/shared

The backing category and the modification semantics are separate dimensions. Anonymous ordinarily means not initially backed by a regular mapped file, not that the OS cannot use paging storage or a special shared memory object. File-backed means the region corresponds to contents of a file or applicable backing object. Private/shared determines how modifications are treated under the mapping interface. Permissions independently determine which operations are permitted.

| Backing and semantics | Conceptual example | Effect of a permitted write |
|---|---|---|
| Anonymous private | Ordinary private working buffer | Change belongs to the process's private view. |
| Anonymous shared / suitable shared object | Explicit shared IPC buffer | Can become visible to authorized participants using the shared region. |
| File-backed private | Private view of file contents for temporary processing | Private modification does not automatically write the modified byte to the underlying file. |
| File-backed shared | Explicitly shared mapped data file | Changes may be visible through corresponding shared views; persistence requires separate reasoning. |

The table describes common semantics; actual interfaces and constraints vary. A private mapping can temporarily share physical backing without sharing the effect of private writes. A shared mapping need not be writable by every participant. A private file mapping is not necessarily a permanent snapshot immune to external changes to the backing file; consult the actual interface when such behavior matters. The detailed copy-on-write mechanism will be studied in Lesson 10.

### 4.2 How IPC uses shared memory

**IPC** means interprocess communication: exchanging information between processes. Shared memory provides a region through which participants can access common data without requiring a separate message payload copy for every exchange once the mapping and protocol are established. This does not mean zero total cost or automatic zero-copy in every application. There may still be setup, page faults, data preparation, memory traffic, copying elsewhere, synchronization and cleanup.

Conceptual lifecycle:

```text
Authorized creator establishes shared backing object
       ↓
Defines size, data layout, access rules and ownership protocol
       ↓
A maps the object in A's own VA space
B maps the object in B's own VA space
       ↓
OS establishes/resolves permitted mappings as needed
       ↓
Producer publishes data under synchronization contract
Consumer reads data under corresponding contract
       ↓
Participants stop access, release views/references as appropriate
       ↓
Object is removed/reclaimed according to OS lifetime rules
```

Each process must be authorized to obtain the object and map it. Opening a named object or obtaining a handle is not the same as having unrestricted access to all of physical memory. Object permissions, mapping permissions and application protocol all matter. Different systems expose different interfaces: Linux supports POSIX shared memory objects and shared mappings; Windows supports named or otherwise shared file-mapping objects, including objects not associated with an ordinary data file. These are awareness examples only; no API calls, shell commands or object creation are needed for this lesson.

### 4.3 A data format that works across address spaces

Suppose a shared buffer represents a header with a length followed by a payload. Both producer and consumer must agree on field meanings, valid bounds and when a message is ready. The same relative offset can identify the same shared byte even though the virtual base addresses differ. An absolute process-local address stored in the buffer is generally not a portable cross-process reference. A relative offset within the shared object is a more appropriate conceptual representation, subject to validating bounds and format.

MODEL: suppose A maps a 256-byte object at virtual base `0x6000` and B maps it at `0x7000`. The header starts at offset 0, and the payload begins at offset 16 (`0x10`). The payload starts at A's `0x6010` and B's `0x7010`. The shared-object offset is the same, 16 bytes. Both must interpret the header consistently; a declared length of 300 bytes would exceed the object even before accounting for the header, so a participant must not trust it blindly. In this simple layout at most 240 bytes remain after the 16-byte header. This is paper-only; no real shared object is created.

### 4.4 Visibility does not mean durability

**Visibility** concerns whether another authorized reader can observe the write under the applicable shared mapping and synchronization rules. **Durability** concerns whether data survives a failure or power loss according to a persistence contract. A write to shared file-backed memory may modify a cached page before storage has been updated. Even if another process sees the new value, that observation does not establish persistence. A shared IPC object may be temporary and not represent any persistent application file at all. Do not equate a shared object surviving one participant's exit with survival across shutdown. Backing-object lifetime and file durability are platform- and interface-specific. Filesystem synchronization and persistence are developed in Module 10.

## 5. Synchronization: sharing bytes is not coordinating work

### 5.1 Why a race occurs

A **race condition** is a correctness problem where an outcome depends on the ordering of concurrent operations. A shared writable mapping creates the possibility that multiple processes act on the same data. The OS can permit both processes to access the page, but access permission does not serialize their application-level operations.

MODEL: a shared counter initially contains 10. A and B each intend to increment it by one. Assume each increment consists of a read, a local addition, and a write, and that those steps can interleave. Individual reads and writes behave as stipulated in this toy schedule; no hardware atomicity claim is made.

| Step | Process A | Process B | Shared counter |
|---:|---|---|---:|
| 0 | — | — | 10 |
| 1 | Read 10 | — | 10 |
| 2 | — | Read 10 | 10 |
| 3 | Calculate 11 | — | 10 |
| 4 | — | Calculate 11 | 10 |
| 5 | Write 11 | — | 11 |
| 6 | — | Write 11 | 11 |

Both increments were intended, but the final value is 11 rather than 12. This is a lost update. The issue is not an incorrect physical mapping. Both processes accessed the intended shared bytes; the algorithm failed to coordinate its operations.

### 5.2 A mutex at conceptual depth

A **mutex** (mutual exclusion mechanism) permits only one participating execution flow to enter a protected critical section at a time. For this example, assume an appropriate interprocess mutex and a correct common protocol. A regular process-local lock is not automatically an interprocess mutex; all participants must coordinate through the appropriate shared synchronization mechanism.

```text
A acquires shared mutex  ──→ read counter, add 1, write 11 ──→ release
B waits for same mutex   ───────────────────────────────────→ acquires
B reads 11, adds 1, writes 12 ──→ releases
```

If B goes first instead, the final result is still 12 under these assumptions. The critical section includes the entire read-modify-write sequence. Locking only each individual write while reading outside the lock does not necessarily prevent lost updates. Synchronization must provide the applicable ordering and visibility guarantees, not just a convention printed in documentation. Real memory models, atomic instructions and process-shared locking implementations are deferred. Hardware cache coherence (Module 05) is not a substitute for an application synchronization protocol.

### 5.3 Producer–consumer example

A producer prepares a record and a consumer reads it. If the producer publishes a ready indicator before completing the record, the consumer might read incomplete data. If the producer overwrites the record before the consumer finishes, the consumer might mix two records. The protocol must define who may write, when a record is complete, how readiness is communicated, and when reuse is allowed.

One conservative conceptual protocol is: producer obtains exclusive permission, confirms that the buffer is free, writes a complete validated record, publishes readiness under the synchronization mechanism, and relinquishes ownership; consumer obtains appropriate synchronized access, checks readiness and length, consumes the record, marks it free and releases access. An actual implementation needs to handle error, timeout and participant failure. A mutex alone cannot define record format, bounds or recovery policy. No code is required here.

## 6. Mathematical foundations: shared addresses in model E

All examples in this section use **MODEL E**, the same intentionally tiny educational model as previous lessons. It is not an actual ISA, OS configuration or page size recommendation.

| Parameter | Value |
|---|---|
| Addressable unit | 1 byte (B) |
| Virtual address width and range | 16 bits; `0x0000`–`0xFFFF`; 64 KiB |
| Physical address width and range | 15 bits; `0x0000`–`0x7FFF`; 32 KiB modeled RAM |
| Page/frame size P | 256 B = 2^8 B |
| Virtual page numbers (VPNs) | 0–255 |
| Physical frame numbers (PFNs) | 0–127 |
| Access | One-byte user-mode R (read), W (write), X (execute); no cross-page access |

`0x` indicates hexadecimal. The offset is the position within a page. For virtual address `V`, divide by page size `P`:

- `VPN = floor(V/P)` (whole-number quotient).
- `offset = V mod P` (remainder, 0 through 255).
- `PA = PFN × P + offset` (permitted resident access only).

A PTE (page-table entry) is the abstract mapping record in this model. An unspecified VPN is unmapped. Check permissions and residency before giving a usable physical address. A nonresident legal access can require resolution and retry; until then no usable PA is returned in E. No aliases within a process, huge pages, ASLR, kernel mappings or dirty/accessed-bit accounting are modeled unless stated. No TLB timings or replacement policy are needed here. When TLB behavior is explicitly requested, entries are keyed by process and VPN; affected translations must be invalidated on mapping changes.

### 6.1 Worked example — private and shared page identities

This fixture extends the Lesson 02 private/shared code example with the same IPC frame pattern. All listed entries are resident, only listed mappings exist for the exercise, and all PFNs are within range. The sample is independent of the later MiB-sized accounting models.

| Process | VPN | PFN | Permissions | Purpose |
|---|---|---|---|---|
| A | `0x12` | `0x05` | R/W | A-private data |
| B | `0x12` | `0x09` | R/W | B-private data |
| A | `0x40` | `0x20` | R/X | Shared library code |
| B | `0x50` | `0x20` | R/X | Shared library code |
| A | `0x60` | `0x30` | R/W | Shared IPC object |
| B | `0x70` | `0x30` | R/W | Shared IPC object |

**Private data:** A reads `0x1234`. `0x1234` = 4660, `4660 = 18 × 256 + 52`. VPN = `0x12`; offset = `0x34` (52). PFN = `0x05` (5). PA = `5 × 256 + 52 = 1332 = 0x0534`. B reads the same VA with the same VPN and offset, but PFN = 9. PA = `9 × 256 + 52 = 2356 = 0x0934`. Two physical bytes, separate private data.

**Shared code:** A executes a byte at `0x4001`; B executes a byte at `0x5001` in this abstract model. Their VPNs are `0x40` and `0x50`, offset 1, PFN `0x20` (32). Both permitted accesses have PA = `32 × 256 + 1 = 8193 = 0x2001`. A write at `0x4001` is denied even though a permitted instruction fetch has a physical target. B cannot use A's code VA unless B has a corresponding authorized mapping; `0x4001` is unmapped in B in this fixture.

**Shared IPC:** A writes at `0x6010`; B later reads at `0x7010` following the assumed correct synchronization protocol. VPNs `0x60`, `0x70`; offset `0x10` = 16; PFN `0x30` = 48. PA = `48 × 256 + 16 = 12304 = 0x3010` for both. B can see the published byte; no new private frame is implied by the shared write. An execution attempt at A's `0x6010` is denied because the mapping lacks X.

| Access | VPN | Offset | Result | PA |
|---|---|---|---|---|
| A R `0x1234` | `0x12` | `0x34` | OK | `0x0534` |
| B R `0x1234` | `0x12` | `0x34` | OK | `0x0934` |
| A X `0x4001` | `0x40` | `0x01` | OK | `0x2001` |
| B X `0x5001` | `0x50` | `0x01` | OK | `0x2001` |
| A W `0x4001` | `0x40` | `0x01` | Permission denied | — |
| B R `0x4001` | `0x40` | `0x01` | Unmapped | — |
| A W `0x6010` | `0x60` | `0x10` | OK | `0x3010` |
| B R `0x7010` | `0x70` | `0x10` | OK | `0x3010` |
| A X `0x6010` | `0x60` | `0x10` | Permission denied | — |

Independent checks: reconstruct each VA from VPN and offset; confirm every successful PA has the same low byte as its VA and is at most `0x7FFF`; list the PFN and permission from the correct process's table. A denied result must not contain a successful PA. Notice that A and B's pages at different virtual addresses can have identical PFNs. No within-process aliases are used.

### 6.2 Page accounting for the same fixture

Assume these are all the mappings included in the measurement; every listed page is resident; metadata, kernel memory and all other frames are excluded. Each process references three distinct frames, so each modeled RSS is `3 × 256 = 768 B`. Summed RSS = `1536 B`. The set of unique PFNs is `{0x05, 0x09, 0x20, 0x30}`: four frames, `4 × 256 = 1024 B`. The difference `1536 − 1024 = 512 B` is the repeated counting of the two shared frames. It is not additional physical RAM. This small fixture fits inside E's 32 KiB modeled RAM; the following larger examples deliberately do not use E.

## 7. Mathematical foundations: accounting for shared resident memory

The MiB-sized examples below are independent MODEL accounting exercises, not extensions of the 16-bit address space E. Use binary units: 1 KiB = 1024 B, 1 MiB = 1024 KiB = 1,048,576 B. Each modeled page is 4 KiB. All specified groups are page-aligned and resident; no within-process aliases, other mappings or residency changes are included. Metadata, allocator overhead, kernel memory, other processes and device memory are excluded. Independent private groups consist of distinct frames.

### 7.1 Three quantities and a baseline

**Resident set size (RSS)** is the size of a process's resident mapped memory under the applicable accounting definition. Here it includes private and shared resident pages counted once in each process (aliases excluded). Real OS/tool definitions and sampling differ. Do not assume Windows private memory is equivalent to Linux RSS; Lesson 09 addresses such distinctions.

Let N be the number of processes, P_i the private resident bytes of process i (not model E's page size P), S the bytes of a region shared by all N, and U the unique resident bytes in the union of their modeled frame sets.

```text
RSS_i = P_i + S
sum of RSS = P_1 + P_2 + ... + P_N + N × S
U = P_1 + P_2 + ... + P_N + S
repeated counting = sum of RSS − U = (N − 1) × S
```

If an alternative baseline instead contained independent resident copies of S for every process, with all other assumptions unchanged, its unique resident total would equal the shared case's summed RSS. The physical saving is `(N − 1) × S`. This baseline is hypothetical, not measured. The formulas require every participant to reference every page of S. If overlap is partial, separate disjoint physical groups by membership.

Independent method: draw a card for each unique frame or disjoint group of frames, with arrows from each process referencing it. Sum outgoing references for each RSS; sum all cards exactly once for U.

### 7.2 Worked example A — two workers sharing a library (roadmap example)

Each process has 6 MiB private resident data and maps the same 4 MiB of resident read-only library pages. No other mappings are included.

```text
A ──→ private A (6 MiB)
  └─→ library (4 MiB) ←─┐
B ──→ private B (6 MiB) │
  └────────────────────┘
```

1. A RSS = `6 + 4 = 10 MiB`; B RSS = 10 MiB.
2. Sum of RSS = `10 + 10 = 20 MiB`.
3. Unique resident bytes = `6 + 6 + 4 = 16 MiB`.
4. Fully duplicated baseline = `6 + 4 + 6 + 4 = 20 MiB`. Saving = `20 − 16 = 4 MiB`, or 20% of this baseline (not installed RAM).

| Frame group | Size (MiB) | Pages at 4 KiB | Participants | Summed RSS contribution (MiB) | U contribution (MiB) |
|---|---:|---:|---|---:|---:|
| A-private | 6 | 1536 | A | 6 | 6 |
| B-private | 6 | 1536 | B | 6 | 6 |
| Library | 4 | 1024 | A, B | 8 | 4 |
| Total | 16 unique | 4096 unique | — | 20 | 16 |

Check in pages: 1 MiB contains `1024/4 = 256` pages. Each RSS = 1536 + 1024 = 2560 pages = 10 MiB. Sum = 5120 page references. Union = 4096 frames = 16 MiB. Difference = 1024 frames = 4 MiB.

### 7.3 Worked example B — add a shared IPC buffer (roadmap example)

Retain both private groups and the library. Both processes now map the same additional 2 MiB resident IPC buffer, distinct from all previous frames. Both have R/W permission. No other change occurs.

| Quantity | Before IPC | With IPC |
|---|---:|---:|
| A RSS | 10 MiB | 12 MiB |
| B RSS | 10 MiB | 12 MiB |
| Summed RSS | 20 MiB | 24 MiB |
| Unique resident bytes | 16 MiB | 18 MiB |
| Repeated counting | 4 MiB | 6 MiB |

Each RSS = `6 + 4 + 2 = 12 MiB`. The sum rises by 4 MiB, but U rises by only 2 MiB: `6 + 6 + 4 + 2 = 18 MiB`. The repeated counting is 4 MiB from the library and 2 MiB from IPC. A hypothetical fully duplicated baseline for all groups is 24 MiB; difference = 6 MiB = 25% of that baseline. Duplicating an IPC buffer would not itself implement the same communication semantics, so this is an accounting comparison only.

An allowed synchronized write to an already resident IPC page does not in this fixture create a private copy. B can read the published data through its own mapping. This differs from a private COW mapping (Lesson 10).

### 7.4 Worked example C — three processes (roadmap practice)

Three processes each have 2 MiB distinct private resident data and share 3 MiB library pages. Solve before reading:

- Each RSS = `2 + 3 = 5 MiB`.
- Summed RSS = `3 × 5 = 15 MiB`.
- U = `3 × 2 + 3 = 9 MiB`.
- Repeated counting = `(3 − 1) × 3 = 6 MiB`.
- Saving against fully duplicated baseline = 6 MiB = 40% of 15 MiB.

Page verification: private groups 512 pages each, shared group 768 pages. `3 × 512 + 768 = 2304` unique frames, or 9216 KiB = 9 MiB. The summed RSS counts the library three times; 1536 additional page references = 6 MiB. Draw one library box with three arrows and three private boxes. Add a hypothetical separate shared counter with a mutex protecting its complete increment; the counter is excluded from the numerical fixture unless its size and residency are specified.

### 7.5 Generalization — different sharing groups

Let s_g be the size of disjoint frame group g, and n_g the number of processes referencing it. Private groups have n_g=1. Then summed RSS is the sum over groups of `n_g × s_g`; U is the sum over groups of `s_g`; repeated counting is the sum of `(n_g − 1) × s_g`. Count only the groups in the chosen union at the same instant. If all you know is RSS per process, overlap and therefore U are generally unknown.

MODEL: A, B and C share a 4 MiB library; A and B share a 2 MiB dataset subset; B and C share a 1 MiB IPC buffer. Their private data are respectively 3, 5 and 2 MiB. All groups are distinct and resident.

| Group | Size (MiB) | Participants | Summed RSS contribution (MiB) |
|---|---:|---|---:|
| A private | 3 | A | 3 |
| B private | 5 | B | 5 |
| C private | 2 | C | 2 |
| Library | 4 | A, B, C | 12 |
| Dataset subset | 2 | A, B | 4 |
| IPC | 1 | B, C | 2 |
| Total | 17 | — | 28 |

A RSS = `3+4+2=9 MiB`; B = `5+4+2+1=12 MiB`; C = `2+4+1=7 MiB`. Sum = 28 MiB, U = 17 MiB, repeated counting = 11 MiB. Independent check: `2×4 + 1×2 + 1×1 = 11 MiB`. At 4 KiB per frame, U = 4352 frames and summed RSS = 7168 page references. Compare only these processes; U is not total machine memory. Proportional set size (PSS) is a different metric that distributes shared resident pages among their sharers under the applicable accounting definition. Unique set size (USS) concerns unshared resident memory attributed to a process. Detailed definitions and calculations are deferred to Lesson 09.

### 7.6 Mapping extent is not resident extent

MODEL: two processes each map all 16 MiB of a library file, but A references 3 MiB of resident file pages and B references 5 MiB. Their resident sets overlap by 2 MiB of the same physical frames. No private or other resident pages are included. Sum of mapped extents = 32 MiB, summed RSS of those mappings = 8 MiB, unique resident bytes = `3+5−2=6 MiB`. Repeated counting = 2 MiB. It is incorrect to substitute the file length for resident bytes, or assume all mappings overlap. This is a set-union calculation, not a measurement of page-cache totals.

## 8. Choosing a communication mechanism and recognizing trade-offs

A file, a shared mapping and a socket can all be involved in transferring information. They are not equivalent abstractions. Here a **socket** means an OS communication endpoint through which data can be sent and received; networking protocols are reserved for later modules.

| Mechanism | Basic interaction | Advantages | Limitations and use |
|---|---|---|---|
| Ordinary file read | Process asks the OS for bytes from a file and receives data in an application buffer | Simple data exchange; suitable for durable records when persistence is properly handled | Reading can involve copies and file I/O; not automatically a live synchronized view of another process's buffers. |
| Shared mapping | Authorized processes map common backing and access it through memory instructions | Can avoid redundant resident copies and some repeated payload transfers | Requires compatible data layout, synchronization, permissions and lifetime management; access may fault; generally within the same OS memory domain. |
| Socket | Participants send and receive messages or a byte stream under the interface's semantics | Explicit communication boundaries; can support separate hosts | Transport, buffering and serialization overhead can arise; delivery, framing and failure behavior depend on the protocol. |

There is no universal fastest option. A read-only memory-mapped dataset may help several local readers; a socket may be appropriate between independently deployed services; files may be more appropriate for durable exchange. A system may combine all three. Select based on correctness and failure isolation before optimization. Page sharing across unrelated machines is not implied by mapping the same file on those machines.

### 8.1 Security, lifetime and reliability

| Concern | Engineering principle |
|---|---|
| Authorization | Grant access only to appropriate participants; mapping one object is not permission to read all process memory. |
| Writable access | Prefer read-only where mutation is not required; enforce actual permissions. |
| Data integrity | Validate message lengths, format, offsets and state transitions; an authorized writer can still write invalid data. |
| Race and deadlock | Use an agreed synchronization protocol; incorrect locking can cause lost updates, stalls or deadlock. |
| Lifetime | Coordinate initialization, attachment, detachment and cleanup; one participant's exit does not necessarily remove common backing. |
| Participant failure | Define what happens if a process exits or stops halfway through publishing a record. |
| Privacy | Shared data may be visible to other authorized participants; avoid putting sensitive information in broadly accessible regions. |
| Accounting | Count unique resident frames for physical usage within the modeled scope; compare measurements using compatible definitions and times. |

### 8.2 Industry and downstream relevance

| Discipline | Example and boundary |
|---|---|
| Software engineering | Reuse libraries and preserve private object ownership; build and dependency mechanisms come later. |
| Data engineering | Map common read-only datasets for local processing workers; evaluate page residency and batch sizes. |
| Backend and distributed systems | Distinguish local IPC from network service calls; coordinate shared buffers rather than assume thread/process state is interchangeable. |
| DevOps, SRE and platform engineering | Interpret multiprocess memory dashboards; verify accounting scope before capacity planning or diagnosing pressure. |
| ML and deep learning | Reason about preprocessing workers, common library pages and read-only model/data mappings. No assumption that every tensor or weight is shared. |
| MLOps and ML platform | Estimate private and shared host memory for serving replicas and test workload-specific assumptions before sizing. |
| Generative AI and LLM engineering | Distinguish model file backing, resident host pages and per-request buffers. GPU model placement and KV-cache accounting are later topics. |
| Agentic AI | Reason about separate workflow processes and bounded shared state; shared RAM does not provide durable workflow state. |
| AI infrastructure | Avoid overestimating RAM from duplicated RSS totals, while reserving capacity for other processes, metadata, dynamic allocations and device memory. |
| Full-stack AI and solution architecture | Choose communication and deployment boundaries that preserve correctness, isolation, maintainability and credible cost estimates. |

Sharing can reduce redundant physical copies, but introduces dependency, synchronization, protection and ownership complexity. Contention may offset performance gains. A read-only mapped file can still experience page faults and storage reads. Resource savings in a toy model do not establish savings on a production server. Actual host RAM, GPU VRAM, OS cache and per-process limits must be treated separately; the detailed device-memory discussion belongs to Module 16.

## 9. Common mistakes and misconceptions

| Misconception | Correction |
|---|---|
| Same virtual address means same physical memory. | Process identity and mapping determine the target. |
| Different virtual addresses cannot share a byte. | Different mappings can target one physical frame and offset. |
| Shared library means all its variables are shared. | Code sharing is distinct from mutable-data ownership. |
| Every mapped library byte occupies RAM and is shared. | Mapped extent, residency and sharing are separate. |
| Shared physical pages must be mapped writable. | Code and read-only data may be shared without writable access. |
| Read-only mapping makes the backing immutable everywhere. | Other authorized mappings can have different rights. |
| Private mapping means a physical copy exists immediately. | Private writes can be isolated via COW; initial backing may be shared. |
| A shared write creates a private page. | Ordinary shared writable semantics differ from private COW. |
| Shared memory makes synchronization unnecessary. | Concurrent operations still require coordination and correct data layout. |
| A mutex automatically works across every process. | Participants need the same appropriate interprocess mechanism and protocol. |
| Visible data is durable data. | Persistence requires a separate storage contract. |
| Summed RSS equals physical usage. | Shared resident pages may be counted repeatedly; use disjoint groups. |
| Identical bytes must be physically deduplicated. | Byte equality alone does not establish a common physical frame. |
| Shared memory is always faster or free. | Setup, faults, copying elsewhere, contention and coordination can matter. |

## 10. Practical learning activities — paper route only

Use pencil and paper or a local calculator, no code or live memory inspection. Label each fixture MODEL or SAMPLE, each calculation CALC, and mechanism explanations THEORY. These activities require zero deliberate payload allocation, zero intentional swap activity and zero test-file writes. Do not launch processes or tools to create shared objects, induce races, allocate large buffers, modify protection or inspect real addresses, page tables, private memory, restricted mappings or memory dumps. Do not elevate privileges or change system settings. Do not capture identifiers, credentials or private information. Mark unavailable evidence UNKNOWN. A worked solution is not a LIVE observation.

For each exercise, state the assumptions, show intermediate arithmetic, verify the result by another method (frame union, units, reverse translation or a second schedule), and record the result in [learning-notes.md](learning-notes.md). Read the solutions only after attempting the questions independently.

### 10.1 Exercises

1. **Identity diagram.** Redraw the original library/private-data/IPC diagram from memory. Label each process, physical frame identity and permissions. Count unique frames and mapping references. Explain why code can be shared without making private variables shared.
2. **Address translation.** Use the table in §6.1. Translate A R `0x12FF`, B W `0x1200`, A X `0x40FF`, B R `0x50FF`, A W `0x60FF`, B R `0x70FF`. Classify B W `0x5000` and A R `0x7000`. For each permitted access show VPN, offset and PA.
3. **Different permissions.** Independent E fixture: A VPN `0x22` and B VPN `0x32` map the same resident frame `0x11`. A has R/W; B has R only. What happens when A writes `0x2203`, B reads `0x3203` after synchronization, B attempts W `0x3203` and A attempts X `0x2203`? Can B's read-only view observe a change made by A?
4. **Required two-worker ledger.** Recompute both §7.2 and §7.3, including every process's RSS, summed RSS, U, repeated counting and hypothetical duplicated baseline. Verify in 4 KiB pages. Explain why a shared IPC write does not add a private copy in the fixture.
5. **Required three-worker ledger.** Three processes each have 2 MiB private and share 3 MiB resident library pages. Calculate the individual and combined accounting and savings. Draw the physical groups, plus a separate shared counter and mutex not included in those numbers.
6. **Different sharing groups.** Four processes A/B/C/D each have 2 MiB private. A/B/C share 3 MiB read-only data and C/D share 2 MiB writable IPC. Assume disjoint resident groups and the §7 accounting contract. Compute each RSS, total RSS, U and repeated counting. State whether D can be assumed to have the shared data mapping.
7. **Partial residency.** Two processes each map a 12 MiB file; their resident subsets are 4 MiB and 6 MiB with 3 MiB overlapping physical pages. Calculate mapped extent sum, summed RSS for the file and unique resident bytes. Can the total RAM of the system be inferred?
8. **Lost update.** Shared counter starts at 20. A adds 2 and B adds 3 through separate read/add/write steps. Show a schedule producing a lost update, then show a synchronized schedule yielding the correct result. Explain why locking only the final store is insufficient.
9. **Mapping semantics.** Classify a private temporary buffer, a private writable mapped input file, a read-only common library and an explicitly shared writable mapping of a file. Explain which writes can propagate to shared views, which are private, which are prohibited, and why visibility does not prove durability.
10. **Engineering reasoning.** A local service needs a common read-only dataset and two independent mutable worker states; it also exchanges work requests with a service on another host. Explain how a file mapping, separate private storage and a socket might fit. The only metric supplied is two RSS readings of 500 MiB each. What remains unknown? Name two safety/privacy requirements and a validation question for a future authorized measurement.

### 10.2 Worked solutions

1. Four unique frames (L0, A0, B0, S0), six mapping references (three per process). Code R/X for A and B; private A0/B0 separate; S0 R/W with coordination. The instruction backing is shared but the execution context and private operands differ.
2. A R: VPN `0x12`, offset `0xFF`, PA `0x05FF`; B W: `0x12`, `0x00`, PA `0x0900`; A X: `0x40`, `0xFF`, PA `0x20FF`; B R: `0x50`, `0xFF`, PA `0x20FF`; A W: `0x60`, `0xFF`, PA `0x30FF`; B R: `0x70`, `0xFF`, PA `0x30FF`. B W at `0x5000` has VPN `0x50` and offset `0x00` but lacks W, so permission denied, no usable PA. A R at `0x7000` has VPN `0x70` and offset `0x00` but is unmapped. Recombine VPN and offset and check PFN and rights from §6.1; low byte remains unchanged.
3. Both allowed accesses target `0x1103` (`17×256+3 = 4355`). A can write; B can read the published byte after synchronization. B's write and A's instruction fetch are denied. A read-only view does not prohibit a different authorized mapping from changing shared backing.
4. Before IPC: RSS 10 each, sum 20, U 16, repeated 4, duplicate baseline 20 MiB. In pages: 2560 each, 5120 references, 4096 unique, 1024 repeated. After IPC: RSS 12 each, sum 24, U 18, repeated 6, duplicate baseline 24 MiB. Pages: 3072 each, 6144 references, 4608 unique, 1536 repeated. A shared write follows shared semantics; it does not require a private copy under these assumptions.
5. RSS 5 each, sum 15, U 9, repeated 6 MiB. The duplicated baseline is 15 MiB, saving 6 MiB or 40%. Draw three 2 MiB boxes and one 3 MiB box. For the extra counter, show all participating increments enclosed in the same appropriate mutex's critical section; no extra bytes added to the given model.
6. A = 2+3 = 5 MiB; B = 5; C = 2+3+2 = 7; D = 2+2 = 4. Sum 21; U = 4×2+3+2 = 13; repeated = 8 MiB. Multiplicity check: `(3−1)×3 + (2−1)×2 = 8`. No dataset mapping for D is stated. All IPC/data groups are distinct in this fixture.
7. Mapped extent sum = 24 MiB; summed RSS = 10 MiB; U = 4+6−3 = 7 MiB. Repeated = 3 MiB. Other processes, other mappings, cache, kernel and hardware resources are not specified.
8. A and B both read 20, A calculates/writes 22, B calculates/writes 23 from its earlier read. Final 23 rather than 25 (or 22 if A writes last). Under mutual exclusion A reads 20/writes 22 then B reads 22/writes 25; reverse ordering also gives 25. Locking only writes does not prevent both reads from using a stale common starting value.
9. Temporary buffer anonymous/private; private mapped input is file-backed/private; library is commonly file-backed read-only or R/X, with physical sharing conditional on backing and residency; explicitly shared file is file-backed/shared. Private writes are isolated, library code stores are denied in the specified read-only fixture, and authorized shared writes may propagate under the interface and synchronization contract. No persistence conclusion follows from observing a write through a shared mapping.
10. Common mapped read-only data can reduce physical duplication locally; private mutable buffers preserve each worker's state; sockets can support communication across hosts. Sum of RSS is 1000 MiB; unique modeled memory cannot be determined without shared/private overlap, residency, scope and matching times. Authorize only intended mappings and minimize sensitive content/identifiers. Future measurement question: how much resident backing actually overlaps at equivalent workloads, and what private memory and other system overhead must capacity planning include? No real measurement is implied.

## 11. Mastery and independent retest

### 11.1 Required completion gate

Apply the module's 0–2 scale: 0 = not demonstrated, 1 = partial/with assistance, 2 = correct independent demonstration. All checkpoints must reach 2; a high average cannot compensate for a failed core requirement. No time-spent or file-delivery proxy for mastery.

| ID | Required independent evidence |
|---|---|
| M01 | Redraw the original shared code/private/IPC diagram with process identities, permissions and four distinct frame identities. Explain why shared code does not share mutable variables. |
| M02 | Correctly translate the permitted accesses in §6 and distinguish denied/unmapped accesses without inventing a usable PA. Explain different rights on a shared backing object. |
| M03 | Independently calculate both required two-worker scenarios and the three-worker practice, including summed RSS, unique resident bytes and baseline saving. Show units and an independent check. |
| M04 | Correctly classify private and shared mappings, file-backed versus anonymous, and resident versus mapped extent. Explain why visibility is not durability. |
| M05 | Explain a shared writable race with a schedule, draw the mutex protecting the entire increment, and explain producer–consumer coordination. |
| M06 | Compare file reads, shared mapping and socket communication; identify security, lifetime, accounting and performance trade-offs. |
| M07 | Follow the paper-only safety/evidence contract, record an independently written note, correct mistakes, and pass a fresh retest without using the answer key. |

### 11.2 Fresh retest (closed notes)

Use new fixtures below. A calculator is allowed. Complete your derivations before opening §11.3.

1. E: process C has private R/W VPN `0x08`→PFN `0x01`, R/X library VPN `0x40`→PFN `0x2A`, and R/W IPC VPN `0x60`→PFN `0x31`. D has private R/W VPN `0x08`→PFN `0x02`, R/X library VPN `0x51`→PFN `0x2A`, and R-only IPC VPN `0x72`→PFN `0x31`. All are resident; only these mappings exist. Draw identities and permissions. Translate C R `0x0807`, D R `0x0807`, C X `0x40F0`, D X `0x51F0`, C W `0x600A`, D R `0x720A`. Classify D W `0x720A` and C R `0x720A`. Compute each RSS, summed RSS and U in bytes under the fixture.
2. A and B each have 7 MiB private and share 5 MiB resident code. Both then map another common 3 MiB resident IPC buffer. Compute before/after per-RSS, aggregate RSS, U and repeated counting. Separately, three workers each have 4 MiB private and share 2 MiB resident library pages; compute the same accounting and fully duplicated baseline. Use the §7 4 KiB model and check one result in pages.
3. Explain how a private writable file view can start with shared physical backing, why a private modification does not automatically modify the file, and how that differs from an explicitly shared writable view. Explain why seeing new data in another process is not durability proof.
4. A shared counter starts at 7. A and B each add 1. Show a lost-update schedule and a synchronized schedule. Explain the use of agreed relative offsets in a shared record rather than process-local absolute addresses.
5. A single 10 MiB file is mapped in two processes; 2 MiB and 4 MiB are resident in those mappings, with 1 MiB of physical overlap. Compute U and sum RSS of those mappings. Explain whether the file length or either RSS proves system-wide usage. Compare the three communication options in §8, giving one appropriate use and one limitation for each.
6. Name four prohibited actions in this lesson. Explain how to label an invented fixture, your arithmetic and inaccessible information. State what independent evidence to record and what remains unknown about real-world memory consumption.

### 11.3 Fresh retest answer key

1. Four unique frames `0x01`, `0x02`, `0x2A`, `0x31`; C/D private, shared library R/X, shared IPC C R/W and D R. Permitted addresses: `0x0107`, `0x0207`, `0x2AF0`, `0x2AF0`, `0x310A`, `0x310A`. VPN/offset are high/low bytes respectively; PA high byte equals PFN and low byte equals original offset. D W denied; C R `0x720A` unmapped, no usable PA. Each RSS 768 B; sum 1536 B; U 1024 B; repeated 512 B.
2. Before: each 12 MiB, sum 24, U 19, repeated 5. After: each 15 MiB, sum 30, U 22, repeated 8. Three-worker fixture: each 6, sum 18, U 14, repeated 4, baseline 18 MiB. After two-worker U: `22×256 = 5632` frames. Distinguish accounting baseline from functional semantics.
3. Private mapping may initially reference common backing and isolate modifications through COW; private writes do not automatically propagate to underlying file through that mapping. Shared writes follow the shared object's visibility rules and require coordination. Storage persistence needs additional interface-specific guarantees.
4. Both read 7, each computes 8 and writes 8: final 8 rather than 9. With correctly coordinated complete increments, first writes 8 and second reads 8 then writes 9. Relative offsets refer to positions within the common object despite differing process bases; validate lengths and bounds.
5. U = 2+4−1 = 5 MiB, summed RSS = 6 MiB, repeated = 1 MiB. Mapped file length is not resident extent and these mappings exclude other memory. File reads suit ordinary data input but may involve copies/I/O; shared mappings suit common local data but require synchronization/authorization; sockets suit communication across service boundaries but require protocol and buffering considerations.
6. Any four explicit prohibitions from §10, e.g. inspecting actual page tables, deliberately allocating large shared buffers, inducing races or modifying protections. MODEL/SAMPLE for supplied data, CALC for arithmetic, UNKNOWN for unavailable information. Record your own explanation, diagram, independently checked calculation and limitations; actual workload residency, overlap, platform metrics and overall memory overhead remain unmeasured.

### 11.4 Remediation and review

For a failed M01/M02 redraw with new virtual addresses but explicitly shared frame identities; check permissions before physical address use. For M03 compute union from a frame-group list rather than adding RSS alone. For M04 split backing, semantics, permissions, residency and durability into five questions. For M05 write both execution schedules before comparing final counter values. For M06 name the required isolation and lifetime constraints before selecting a communication mechanism. For M07 stop unsafe activity, remove sensitive material from records, and repeat the paper route. Retest failed competencies with new values and no key.

Use [learning-notes.md](learning-notes.md) to record date/time, own-word explanation, annotated diagram or formula, calculation with assumptions and units, independent verification, a boundary/error case, downstream application, source IDs and section from the roadmap register, a question to resolve, mistakes and corrections, mastery score and retest result. Mark inaccessible source information and absent live observations honestly. Revisit the lesson the next day and one week later. All mandatory gates must be satisfied before advancing.

## 12. Summary and downstream handoff

Processes can have independent virtual address spaces while referencing the same physical pages through controlled mappings. Shared libraries commonly allow code reuse without merging private writable state. Explicit shared memory can support IPC, but does not eliminate synchronization, bounds checking, access control or backing-lifetime obligations. A shared mapping does not necessarily imply residency or durability. Summed RSS can double-count resident frames; reason from the union of unique physical frame identities within a stated model and scope.

Complete all mandatory accounting examples, mastery checkpoints and fresh retest before proceeding. The next lesson, [08-swap-pagefile-and-memory-pressure.md](08-swap-pagefile-and-memory-pressure.md), investigates how operating systems respond when demand competes for limited physical memory, including reclamation, swap activity and evidence of harmful memory pressure. Lesson 09 returns to metric accounting, and Lesson 10 develops private copy-on-write. Do not advance without the learner's explicit instruction.
