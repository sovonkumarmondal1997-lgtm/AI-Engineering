# 05 — Stack, Heap, Code and Data Segments (Conceptual)

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C03-Operating Systems, Runtimes and Virtualization/`  
**Module:** `09-Operating-System-Memory-Management/`  
**Lesson:** `05-stack-heap-code-and-data-segments-conceptual.md`

[Module overview](README.md) · [Learning notes](learning-notes.md) · [Previous lesson](04-page-faults-demand-paging-and-memory-mapping.md) · [Next lesson](06-allocation-deallocation-and-object-lifetime-intuition.md)

## 1. Introduction: why a running program needs different kinds of memory

Imagine an application that reads a small document and counts the number of words. To execute, it needs instructions telling the processor what to do. It also needs somewhere to keep a counter, temporary information about the current operation, dynamically created records, and possibly a mapping of the document itself. These have different purposes even though they are ultimately represented by bytes.

A running process has a **virtual address space**: its own context for interpreting virtual memory addresses. Within that space, different ranges of addresses can serve different purposes. A **memory region** is a range of addresses considered together, for example because it contains executable instructions, has a particular access permission, or is managed by an allocator. A region is not a separate kind of RAM chip. The operating system and processor support these arrangements through mappings and protection mechanisms studied in Lessons 01–04.

A program's instructions might be placed in a region that allows instruction execution but forbids ordinary writes. A changing counter requires writable storage. A temporary function call may use a thread's stack. Data whose size is not known until the program runs may be placed in dynamically allocated memory. A large file can be mapped into virtual memory without immediately loading every byte into RAM.

Understanding these relationships is essential before learning programming-language memory management, diagnosing failures, or estimating memory requirements for backend and AI workloads. The aim is to reason from a model, not memorize a picture of a particular computer.

### 1.1 Prerequisites and readiness

| Prerequisite | Recall before beginning |
|---|---|
| Module 02 — Number Systems and Digital Data Representation | Hexadecimal, byte units, subtraction and powers of two |
| Module 04 — CPU Organization and Instruction Execution | Instruction fetch, load, store, registers and program counter |
| Module 05 — Memory Architecture and Hierarchy | RAM, CPU caches, storage and locality are distinct |
| Module 06 — Storage Devices and Data Persistence | Persistent file bytes differ from resident memory bytes |
| Module 08 — Operating Systems and Process Management | Process identity, thread context, shared resources and synchronization |
| Lessons 01–02 | Virtual addresses, process isolation and R/W/X permissions |
| Lesson 03 | Pages, frames, page alignment and MMU/TLB |
| Lesson 04 | Mapped extent, legal nonresident access and demand paging |

Before proceeding, answer without notes: (1) How many bytes are in 1 KiB? (2) What is the decimal value of `0x100`? (3) Can a mapped page be nonresident? (4) Do ordinary threads in one process share its address space? (5) Can an R/X page be written in model E? Answers: 1024; 256; yes; yes; no. If any answer is unclear, revisit the corresponding prerequisite. A previous file being delivered is not proof of learner mastery.

### 1.2 Learning objectives and depth boundaries

By the end, you should independently be able to:

- Identify instruction bytes, read-only data, initialized writable data, initially zero data, dynamically allocated storage, thread stacks, mapped files and protected gaps.
- Explain how loaders, runtime systems, the OS and CPU cooperate to establish and use these regions.
- Distinguish the purpose of a region from its mapping, permissions, ownership and residency.
- Explain the role of a stack in execution and of dynamic allocations in application storage without assuming a universal language implementation.
- Draw two thread stacks in one process and show both threads using the same heap.
- Compute byte sizes and page counts for explicitly specified half-open intervals, reject overlaps or invalid boundaries, and distinguish virtual mapped extent from resident usage.
- Explain why stack overflow and allocation failure are distinct symptoms, and why neither proves that physical RAM is exhausted.

**M (master):** region purposes, mapping versus residency, permissions, conceptual ownership and interval arithmetic. **A (awareness):** executable formats (ELF, PE, Mach-O), loader, guard pages, ASLR, read-only data, multiple stacks and shared libraries. **D (deferred):** assembly, ABI-specific stack frame layout, executable parser implementation, linker/loader internals, real memory maps, allocator internals, language-specific object placement and profiling. Lesson 06 develops allocation and lifetime; Lesson 07 develops sharing; Module 12 develops programs, languages and runtimes. Module 05's hardware memory hierarchy is not retaught here.

## 2. A process memory map: the big picture

### 2.1 The original conceptual diagram

```text
Process address space (schematic, not actual addresses or ordering)
┌───────────────────┐
│ code / text (R/X) │   executable instructions
│ read-only data (R)│   constants
│ initialized data  │   writable globals with initial values
│ zero-init data    │   globals initially zero (BSS intuition)
│ heap/alloc arenas │   dynamic allocation regions (may be multiple)
│ mapped files/libs │   file-backed or anonymous, private or shared
│ thread 1 stack    │   execution state / local storage (language dependent)
│ thread 2 stack    │   separate stack within same process
│ gaps/guard pages  │   unmapped or protected
└───────────────────┘
```

This schematic groups uses; it does not show a physical ordering, relative sizes, actual addresses, a compulsory growth direction or a complete process map. The categories can overlap conceptually: a code region may itself be a file-backed mapping; a stack or heap region may be anonymously mapped. The labels do not imply separate physical chips or that all listed memory is resident.

### 2.2 Read a region in five dimensions

| Dimension | Question | Example |
|---|---|---|
| Purpose | What is stored or represented here? | Machine instructions or a dynamically created record |
| Extent | Which virtual addresses belong to the range? | `[0x3000, 0x3800)` in a toy model |
| Mapping | What is its backing relationship and sharing policy? | Anonymous private or file-backed shared |
| Protection | Which operations are allowed in the current context? | R/W, R/X or no access |
| Residency | Which pages currently have resident backing for the process? | Three pages of a larger mapping |

Ownership is another useful question: who is responsible for the contents or lifecycle? A loader may establish executable mappings, an allocator manages allocation blocks, and a thread conventionally uses its own stack. The OS manages the address-space mappings and physical memory. Ownership in this sense does not automatically mean exclusive access by one thread or physical ownership of every frame.

**Region versus mapping:** a region describes a virtual interval and its role or attributes. A mapping establishes the relationship between a virtual range and backing, together with applicable rights. A single conceptual region may involve multiple mappings. A single file-format segment can encompass different sections. An executable file section, an OS mapping and a physical page are not interchangeable units.

### 2.3 How the process acquires its memory layout

```text
Executable and required libraries on storage
                 |
                 v
OS loading mechanism + user-space loader/runtime as applicable
                 |
                 +--> instruction and data mappings, permissions
                 +--> zero-initialized storage and execution environment
                 +--> initial user stack and thread context
                 |
                 v
Application begins execution
                 |
                 +--> runtime/allocator obtains and reuses storage
                 +--> further threads may receive their own stacks
                 +--> application may establish additional file mappings
                 |
                 v
OS mapping metadata + MMU enforce translations and access rights
                 |
                 v
Resident pages supplied or reclaimed as needed (Lesson 04)
```

A **loader** is a component or collection of mechanisms that prepares program execution. A **runtime** provides services needed while a program executes. Different systems divide responsibilities differently. Some executable bytes are mapped from files; some data starts as zero; additional regions are created later. The CPU executes instructions using the address space established for the process. Valid memory accesses may still need a recoverable page fault before completion. Nothing in this diagram requires every file byte or every reserved stack page to be present in RAM at launch.

## 3. Code, read-only data and writable data

### 3.1 Code or text region (M)

In a native program, the code region contains machine instructions. The processor fetches instruction bytes, decodes them, and executes the operations they represent. The program counter identifies the next instruction under the processor's execution rules. Code pages are commonly readable and executable, but not writable during ordinary execution. In model E, R/X means exactly read and execute, not write.

Consider a simple hypothetical instruction that increases a counter. The **instruction bytes** belong to code; the changing **counter value** belongs to writable storage. Executing the instruction changes the counter, not the instruction bytes themselves.

```text
Code region (R/X)                   Writable data (R/W)
+-----------------------+           +------------------+
| instruction: increase | --store-> | counter value: 8 |
| counter               |           | becomes 9        |
+-----------------------+           +------------------+
```

This is conceptual pseudocode, not a CPU instruction encoding. If a store targets a code page whose mapping has no W permission, that operation is prohibited. Real systems can have special code-generation arrangements and architecture-specific rights, but those mechanisms do not turn ordinary read-only code into freely writable memory. Do not modify permissions or executable memory in this module.

### 3.2 Read-only data (A)

Read-only data can include constants, fixed strings and lookup tables that do not need to change. It may be kept in a nonwritable region. Depending on compilation and executable format, some data may be grouped with other regions, embedded in instructions or eliminated entirely. A language-level constant is not automatically proof that the OS has made its physical page read-only.

Example: a native program uses a fixed label `Total` and a mutable counter. The label may be represented by bytes in read-only data; the counter may be represented in writable data. Their source-language meaning and OS-level permissions are related through implementation decisions, not a universal one-to-one rule.

### 3.3 Initialized writable data (M)

Some values exist for the lifetime of a program or module and have defined starting values. For example, a hypothetical native application has a global counter initially set to 7. It can be represented in initialized writable data. The initial value may be stored in the executable image and established by the loading mechanism. The counter can later be changed by permitted stores.

The term **global** here means program-wide or module-level storage in a conceptual native example. It does not mean the memory is globally accessible to all processes. Other processes have their own mappings and cannot ordinarily change this private data directly.

### 3.4 Initially zero data and BSS intuition (M)

A program can need storage that starts with zero values. A conceptual example is a static array of counters, all initially zero. Storing an explicit zero byte for each byte of the array in a file is often unnecessary. The executable can describe the required extent and the loader/OS can supply zero-initialized memory. Demand paging may delay the physical backing.

**BSS** is a conventional name for a region or section associated with zero-initialized static storage in common native executable formats. For example, the ELF `.bss` section normally has a declared memory size but no corresponding payload bytes occupying that section in the file. This does not mean it requires no memory at runtime, nor that every dynamically created zero-valued object belongs to BSS. It describes a conventional representation of static storage, not a general property of all zeroes.

**MODEL/CALC:** A native image describes a separate zero-initialized range of 8 KiB. Assume the representation stores only metadata describing this range, no explicit 8 KiB zero payload, and the OS uses 4 KiB pages in this separate example. The virtual range spans `8192 / 4096 = 2` pages. If both pages become privately resident, their payload occupies 8 KiB under the stated assumptions. Initially they need not both be resident. The executable's complete file size still includes other content, headers and any applicable padding; the range size alone does not tell us total file size.

| Kind | Common purpose | Common model permissions | Important qualification |
|---|---|---|---|
| Code/text | Native instructions | R/X | Not all real executable mappings have identical rights |
| Read-only data | Constants and fixed tables | R | Placement depends on implementation |
| Initialized data | Mutable long-lived state with initial values | R/W | Global within a program is not global across processes |
| Zero-init data | Mutable static storage initially zero | R/W | File payload and runtime extent can differ |

## 4. Stack: keeping track of execution

### 4.1 What the stack does

A **stack** is a conceptual last-in, first-out structure: the most recently added item is the first removed. Imagine placing plates on a pile. In an ordinary native call sequence, each active function may need temporary execution information while it waits for a called function to finish. A thread's user stack commonly supports some of that information.

A **function** is a named or otherwise callable unit of computation. When one function calls another, control transfers to the called function and later normally returns to the caller. A **stack frame** is a conceptual grouping of information associated with an active function call. It may contain saved register values, some arguments, temporary storage, or return-related information. The actual representation is determined by the language, compiler, processor and calling convention. Some of these values may instead be kept in registers. Inlining can eliminate a separate call entirely. A stack frame is not guaranteed to have a particular layout or even to exist as a separate memory allocation for every source-level call.

### 4.2 Illustrative call sequence

Suppose a function `main` calls `count_words`, which calls `read_token`. The following diagram models only a logical call stack; it does not indicate ascending or descending addresses.

```text
Time t0: main begins       Time t1: main calls count_words
+------------------+      +------------------+  newest
| main             |      | count_words      |
+------------------+      +------------------+
                          | main             |
                          +------------------+

Time t2: read_token active    Time t3: read_token returns
+------------------+ newest   +------------------+ newest
| read_token       |          | count_words      |
+------------------+          +------------------+
| count_words      |          | main             |
+------------------+          +------------------+
| main             |
+------------------+
```

Returning from `count_words` leaves the logical `main` frame. Space previously used by a frame can be reused; return does not necessarily erase bytes, remove a mapping, or reduce resident memory. This is one example of the difference between logical lifetime and OS residency. Exceptions, coroutines, asynchronous runtimes and compiler optimizations can change the execution representation; detailed treatment is deferred.

**MODEL/CALC:** Assume three active frames require 64 B, 96 B and 32 B of modeled stack storage, with no padding, metadata or other state. At t2 their total is `64 + 96 + 32 = 192 B`. After the innermost frame returns, the active total is `192 − 32 = 160 B`. This calculation concerns active modeled frame storage, not the size of the mapped stack and not an RSS measurement. Real stack frame sizes cannot be inferred from function names.

### 4.3 Multiple threads and separate stacks

A process can contain several threads. Each ordinary native thread has its own execution context, including registers and typically a separate user stack. Within the process, all those stacks belong to the same virtual address space. Two threads normally have access to the same permitted heap and data mappings. The fact that a stack is conventionally used by one thread does not imply that hardware provides a separate address space for each stack. A valid reference to another thread's stack can be accessible subject to permissions and lifetime; this is not permission to probe it.

```text
One process P — one virtual address space
+------------------------------------------------+
| Code/data and allocator-managed regions        |
|                 shared heap H                  |
|                 ^            ^                 |
|                 |            |                 |
|   Thread A uses H            Thread B uses H    |
|   +-------------+            +-------------+   |
|   | A user stack|            | B user stack|   |
|   +-------------+            +-------------+   |
+------------------------------------------------+
Separate thread registers and execution contexts (not drawn as RAM)
```

The arrows mean logically authorized access, not physical frame mapping. Shared mutable data needs coordination as covered in Module 08. Even if two stacks are distinct, simultaneous updates to the same heap object can conflict. Conversely, different processes are isolated by their address-space context, unless authorized sharing is established.

### 4.4 Guard pages, stack size and stack overflow (A)

A stack uses a finite virtual range or grows within limits. A **guard page** or protected boundary can help detect access beyond a permitted range or support controlled growth, depending on the OS. Some systems use a guard fault as part of normal stack expansion; an access beyond permitted growth may instead fail. Guard pages are not a universal stack overflow prevention guarantee.

Windows, for example, distinguishes the reserved stack range from pages committed for use; physical residency is a further distinction. Other systems and runtimes use different policies. No fixed stack size, address order or growth direction is assumed here.

A **stack overflow** refers to exceeding an applicable stack limit or failing to extend the stack. A deeply nested call sequence is one possible cause. **Heap allocation failure** is a different condition: a dynamic storage request cannot be satisfied under relevant limits or resource conditions. Both may occur even when some physical RAM remains. Neither error alone establishes a system-wide out-of-memory (OOM) event. Do not attempt deep recursion or stack exhaustion as an experiment.

## 5. Heap and dynamically allocated storage

### 5.1 Why dynamic allocation is needed

Some data must be created while a program is running: a record for a new request, a buffer whose size depends on an input, a list of results, or a data structure whose lifetime extends beyond a particular function call. Dynamic allocation is a way to obtain storage according to runtime needs. **Heap** is the informal name for such allocation storage; it is not the heap data structure studied later in DSA.

An **allocator** is a component that manages blocks of storage for an application or runtime. It may acquire regions from the OS and subdivide them into blocks. An **arena** is a region or collection of storage managed by an allocator; multiple arenas or separately mapped allocations are possible. In some native implementations a traditional heap region exists, but other mappings may hold dynamic storage too. A heap is therefore not necessarily one uninterrupted range growing toward a stack.

```text
Application needs a record
          |
          v
Runtime / allocator finds or obtains a block
          |
          v
Allocator-managed virtual region(s)
          |
          v
OS mappings + physical pages as needed
```

The arrows do not imply that each request invokes the kernel or immediately allocates fresh physical RAM. The allocator may reuse a block it already manages. Physical residency can change independently of the allocation's existence.

### 5.2 Stack and heap: compare responsibilities, not slogans

| Question | Stack (ordinary native thread model) | Heap / dynamic allocation storage |
|---|---|---|
| Main purpose | Support active execution state | Provide storage for runtime-created data |
| Management | Commonly call/return and thread conventions | Allocator/runtime policy and object lifetime |
| Layout | Often a distinct region per thread | One or more allocator regions or separate mappings |
| Lifetime | Some storage becomes reusable on return | Can outlive a particular call, or be short-lived |
| Access | Thread convention, within process permissions | Accessible to authorized code in same process |
| Resource limits | Stack extent and growth limits | Allocation, address-space, commit and resource limits |
| Performance | Often simple management and good locality | Can be efficient, but may involve bookkeeping or contention |

Neither storage type guarantees a faster memory access by itself. Cache residency, address translation, access patterns, allocation overhead, synchronization and platform details matter. A heap object does not have to outlive its creator. A source-language local variable is not guaranteed to live on the native stack; an object may be referenced by local execution state while its storage is elsewhere.

### 5.3 A small object example (conceptual, not executable code)

Imagine `process_request` obtains storage for a record, fills it in, and passes a reference to a queue. The function returns. The queue can still need the record after that function's active execution state ends. Conversely, a temporary record may no longer be needed before the function returns. The language and runtime determine actual ownership and storage placement. A reference stored in one region is not the same as the object it identifies.

```text
Thread's temporary execution state       Dynamic record
+----------------------------+           +------------------+
| reference to record        | --------> | request fields   |
+----------------------------+           +------------------+
                                              ^
                                              |
                                      queue reference
```

A reference in a stack frame can disappear while another valid reference remains. This does not establish when a language releases the object or returns pages to the OS. Lesson 06 will distinguish object lifetime, allocator blocks, mappings and residency in detail. Do not attempt manual pointer operations, allocator experiments or resource exhaustion.

## 6. Mapped files, libraries, gaps and executable formats

### 6.1 Memory-mapped regions

A file-backed region associates virtual addresses with file contents. For example, a program might map read-only model weights or a dataset. The mapping may cover much more data than its current resident subset. A mapping can be private or shared subject to the applicable interface, independent of whether its backing is anonymous or file-backed. Shared mappings can support interprocess communication (IPC), but mutable shared state needs coordination. File mapping visibility does not by itself prove durable writes to storage.

A shared library contains code and possibly data needed by programs. Compatible, unmodified file-backed code pages can be physically shared, while writable per-process data remains logically private unless deliberately shared. Multiple processes can use different virtual addresses to refer to the same physical code page. Library loading and exact accounting are studied in Lesson 07 and Module 12.

### 6.2 Gaps, reserved ranges and guard boundaries

Not all possible addresses in an address space correspond to accessible mappings. A gap can be unmapped; a range may be reserved but not committed under a particular platform's rules; a protected region can have a mapping but forbid access. These are different states. Large gaps in virtual addresses do not automatically consume an equal number of physical bytes. The system can still incur metadata or reservation costs. In model E, unspecified virtual pages are unmapped unless a fixture explicitly says otherwise.

**ASLR** stands for address-space layout randomization. It varies certain placements of executable regions, libraries, stacks or other mappings under system policy. It makes some address predictions harder, not a guarantee that every region is random or that all vulnerabilities are prevented. Do not inspect or disable it here.

### 6.3 Format and naming awareness

| Name | Meaning / example context | Why it matters here |
|---|---|---|
| ELF | Executable and Linking Format, used by Linux and other systems | Can describe loadable segments and sections such as `.text`, `.data`, `.bss` |
| PE | Portable Executable format, used for Windows executable images | Describes executable image organization and section attributes |
| Mach-O | Executable format used by Apple's platforms | Common segment/section names include `__TEXT` and `__DATA` |
| ABI | Application binary interface | Conventions for binary-level interaction, including calls and register use |

These are not three different kinds of physical memory. Executable formats describe how binary contents and metadata are organized; an OS loader interprets relevant information to prepare execution. Sections, segments and virtual mappings need not correspond one-to-one. Native formats do not imply that all interpreted or managed-language programs have the same region representation. ASLR, architecture, runtime, compiler settings, libraries, executable format and OS policy can alter the layout. Detailed format fields, calling conventions and loader implementation remain deferred.

## 7. Mathematical foundations: describing memory regions precisely

All numerical activities below are invented educational examples, not actual memory maps. Use model E unless another model is explicitly specified. You do not need to run a program to obtain any result.

### 7.1 Model E contract (recall)

| Property | Model E |
|---|---|
| Addressability | One byte per address |
| Virtual address width | 16 bits; `0x0000`–`0xFFFF` |
| Virtual address-space capacity | 65,536 B = 64 KiB |
| Physical address width | 15 bits; `0x0000`–`0x7FFF` |
| Modeled physical RAM | 32,768 B = 32 KiB |
| Page/frame size P | 256 B = `0x100` = 2^8 B |
| Virtual pages / physical frames | 256 / 128 |
| Permissions | R = read, W = write, X = execute; absent permission means not allowed |
| Mapping constraints | No aliases within a process, no huge pages, no ASLR, no kernel mappings; unspecified pages unmapped unless explicitly stated |

All access examples are single-byte user-mode operations. The virtual interval tables in this lesson describe legal regions, not necessarily resident PTEs. Unless a fixture specifies resident backing or successful fault resolution, report whether an access is logically permitted, not whether it immediately completes or which physical address it uses. The model does not specify real OS virtual addresses, hardware page sizes, or actual loader policies.

Notation: B = byte; KiB = 1024 B; MiB = 1024 KiB. `0x` indicates hexadecimal. `VPN` = virtual page number, `PFN` = physical frame number, `VA` = virtual address, `PA` = physical address. `floor(x)` is the greatest integer not exceeding x; `mod` gives the remainder after integer division. For a permitted resident page, Lesson 03 established `VPN = floor(VA/P)`, `offset = VA mod P`, and `PA = PFN × P + offset`. No PFN is assumed for a region solely because it is mapped.

### 7.2 Half-open intervals

A half-open interval `[s,e)` includes its start s and excludes its end e. For instance `[0x2000,0x2200)` contains the byte addresses `0x2000` through `0x21FF`. The number of included byte addresses equals the difference between the exclusive end and the start.

```text
Start inclusive                  End exclusive
       |                                  |
       v                                  v
       0x2000 ... 0x20FF 0x2100 ... 0x21FF 0x2200
       [--------- included ----------------) outside
```

For a byte-addressed region with `0 ≤ s < e ≤ 2^n`, where n is the virtual address width:

- Size in bytes: `L = e − s`.
- Last included address: `e − 1`.
- Membership: `s ≤ a < e`, where a is the address being tested.
- If s and e are both multiples of P: page count `N = L / P`, first VPN `s / P`, last VPN `e / P − 1`.
- Two sorted intervals `[s1,e1)` and `[s2,e2)` with `s1 ≤ s2` do not overlap if `e1 ≤ s2`. They are adjacent if `e1 = s2`. The gap size, if disjoint, is `s2 − e1`.

An exclusive end may be `0x10000` in E: it denotes the boundary one past the largest valid VA, not a valid address that can be accessed. Empty intervals have zero extent; the examples in this lesson use nonempty regions. Hexadecimal subtraction and decimal subtraction produce the same result when converted consistently. Do not add 1 to the size of a half-open interval.

**Worked example (CALC):** `s = 0x2000 = 8192`, `e = 0x2200 = 8704`.

1. `L = 8704 − 8192 = 512 B = 0.5 KiB`.
2. Both boundaries are aligned because the low byte is zero and P is 256 B.
3. `N = 512 / 256 = 2` pages.
4. `first VPN = 8192 / 256 = 32 = 0x20`; `last VPN = 8704 / 256 − 1 = 33 = 0x21`.
5. The last address is `0x21FF`, not `0x2200`.

Verify using page reconstruction: `2 × 256 = 512 B`; `0x20` and `0x21` are exactly two page numbers. Neighboring region `[0x2200,0x2300)` starts where the first ends; the ranges do not overlap.

### 7.3 Page alignment and logical subranges

A logical object or section does not have to start on a page boundary, even when the underlying mapped region is page-aligned. For a nonempty byte interval not aligned to page boundaries, the number of distinct pages it intersects is:

`floor((e − 1)/P) − floor(s/P) + 1`.

Example: a 64 B logical data subrange `[0x20E0,0x2120)` inside the two-page mapping above crosses a page boundary. `0x2120 − 0x20E0 = 0x40 = 64 B`. Its last included address is `0x211F`. It intersects VPNs `0x20` and `0x21`, so two pages contain parts of the data. The logical data size is still 64 B, not 512 B. If counting the complete touched pages, their extent is 512 B. This is not proof of physical residency, nor may you add the page counts of overlapping logical subranges as if each occupied separate pages.

## 8. Worked process-layout example — the original model E fixture

### 8.1 Region definitions (MODEL)

For this independent paper fixture, process P has the following seven legal mapped ranges. They are the roadmap's original addresses and sizes; stack permissions are explicitly R/W in this example. All other virtual addresses are unmapped in the fixture. There is no separate read-only constants mapping, protected guard mapping, or library mapping specified in this numerical example; that does not contradict the more general conceptual diagram in Section 2. All ranges are page-aligned and private by assumption except that the read-only file mapping's sharing policy is unspecified because it is not needed for the calculations. No physical frame numbers or resident states are initially specified. The stack ranges are defined as usable mapped regions, not a Windows reserve/commit example.

| Region | Half-open virtual interval | Permissions | First–last VPN | Size (B) | Pages |
|---|---|---|---|---:|---:|
| Code | `[0x1000,0x1400)` | R/X | 0x10–0x13 | 1024 | 4 |
| Initialized data | `[0x2000,0x2200)` | R/W | 0x20–0x21 | 512 | 2 |
| Zero-init data | `[0x2200,0x2300)` | R/W | 0x22–0x22 | 256 | 1 |
| Allocation region | `[0x3000,0x3800)` | R/W | 0x30–0x37 | 2048 | 8 |
| Mapped file | `[0x4000,0x4600)` | R | 0x40–0x45 | 1536 | 6 |
| Thread A stack | `[0x6000,0x6400)` | R/W | 0x60–0x63 | 1024 | 4 |
| Thread B stack | `[0x6800,0x6C00)` | R/W | 0x68–0x6B | 1024 | 4 |

```text
Virtual addresses in ascending order (schematic, not to scale)
0x0000 .. 0x0FFF   unmapped
0x1000 .. 0x13FF   code (R/X)
0x1400 .. 0x1FFF   unmapped
0x2000 .. 0x21FF   initialized data (R/W)
0x2200 .. 0x22FF   zero-init data (R/W)
0x2300 .. 0x2FFF   unmapped
0x3000 .. 0x37FF   allocation region (R/W)
0x3800 .. 0x3FFF   unmapped
0x4000 .. 0x45FF   file mapping (R)
0x4600 .. 0x5FFF   unmapped
0x6000 .. 0x63FF   thread A stack (R/W)
0x6400 .. 0x67FF   unmapped
0x6800 .. 0x6BFF   thread B stack (R/W)
0x6C00 .. 0xFFFF   unmapped
```

The table is the contract; the diagram displays inclusive last addresses for readability. It shows one hypothetical layout, not a statement about where real stacks grow. The unmapped gap between the stacks is not claimed to be an OS guard-page implementation. The two stacks and the heap are in one process, not separate address spaces.

### 8.2 Calculate the mapped total (CALC)

Subtract endpoints before converting units:

```text
code:             0x1400 - 0x1000 = 0x0400 = 1024 B
initialized data: 0x2200 - 0x2000 = 0x0200 =  512 B
zero-init data:    0x2300 - 0x2200 = 0x0100 =  256 B
allocation region:0x3800 - 0x3000 = 0x0800 = 2048 B
mapped file:      0x4600 - 0x4000 = 0x0600 = 1536 B
stack A:          0x6400 - 0x6000 = 0x0400 = 1024 B
stack B:          0x6C00 - 0x6800 = 0x0400 = 1024 B
```

Add the lengths: `1024 + 512 + 256 + 2048 + 1536 + 1024 + 1024 = 7424 B`.

Convert to KiB: `7424 / 1024 = 7.25 KiB`.

Independently count pages: `4 + 2 + 1 + 8 + 6 + 4 + 4 = 29 pages`; `29 × 256 = 7424 B`. Every endpoint is a multiple of 256. Sorted consecutive intervals are disjoint; the initialized and zero-init data regions touch but do not overlap. The total is valid because no page is double-counted.

The complete model E VA capacity is 65,536 B. Since all unspecified pages are unmapped in this fixture, `65,536 − 7424 = 58,112 B = 56.75 KiB`, or `256 − 29 = 227` pages, lie outside these mapped regions. The mapped fraction of the theoretical space is `29 / 256 × 100 = 11.328125%` (about 11.33%). This is a virtual-space fraction, **not physical RAM utilization**. The numerical example does not include a real kernel, additional library mappings, page tables, allocator metadata or other real process structures.

The heap allocation region is 2048 B, not 7424 B. Its size is an extent available to allocator management in this example, not necessarily the total size of live objects. Neither the heap's extent nor the stack extents describe how many resident physical frames are present.

### 8.3 Permission and boundary checks

| Request | Region or boundary | Logical result |
|---|---|---|
| X `0x1000` | First byte of code | Allowed |
| W `0x1000` | Code R/X | Denied: no W |
| R `0x13FF` | Last byte of code | Allowed |
| R `0x1400` | First byte after code | Denied: unmapped |
| W `0x21FF` | Last byte of initialized data | Allowed |
| W `0x2200` | First byte of zero-init data | Allowed |
| R `0x37FF` | Last byte of allocation region | Allowed |
| R `0x3800` | First byte after allocation region | Denied: unmapped |
| R `0x4000` | Read-only mapped file | Allowed |
| W `0x4000` | Read-only mapped file | Denied: no W |
| X `0x6000` | Thread A stack R/W | Denied: no X |
| R `0x6800` by A | Thread B stack R/W in same process | Logically allowed in model if a valid reference exists; not a permitted practical activity |

Allowed does not imply resident. A legal access may need demand paging; denied and unmapped accesses do not receive a valid physical address. No PA can be calculated for an allowed access here without additional mapping/residency information. An actual program may have language-level bounds and lifetime restrictions beyond page permissions.

### 8.4 Add a separate residency ledger (MODEL/CALC)

Now extend only this paper fixture: assume exactly the following pages are resident, with distinct physical frames inside P, no aliases, no reclaim during the snapshot, and no extra mappings. The OS-wide population, sharing with other processes and overhead are not specified. This is a synthetic snapshot, not a measurement.

| Region | Mapped pages | Resident pages | Resident mapped bytes |
|---|---:|---:|---:|
| Code | 4 | 2 | 512 |
| Initialized data | 2 | 1 | 256 |
| Zero-init data | 1 | 0 | 0 |
| Allocation region | 8 | 3 | 768 |
| Mapped file | 6 | 1 | 256 |
| Stack A | 4 | 2 | 512 |
| Stack B | 4 | 1 | 256 |
| Total | 29 | 10 | 2560 |

The resident mapped payload in this model is `10 × 256 = 2560 B = 2.5 KiB`. Nonresident mapped extent is `(29 − 10) × 256 = 4864 B = 4.75 KiB`. The resident fraction of these mapped pages is `10 / 29 × 100 ≈ 34.48%`. Check: `2560 + 4864 = 7424`. Because no physical frame is aliased within the process, these ten mapped resident pages refer to ten distinct frames in the model, but we cannot infer how many are exclusively owned or whether other processes share them. The remainder of system RAM is not necessarily free. No platform-specific RSS, PSS or USS value is asserted; Lesson 09 develops metric semantics and Lesson 07 develops sharing.

### 8.5 File offset versus virtual address

Separately assume the read-only file mapping begins at file offset `0x0800` (aligned to the model page size), covers the full 1536 B extent in Section 8.1 and maps contiguous file bytes. Assume no truncation or backing errors. What file byte corresponds to VA `0x4123`?

`displacement = 0x4123 − 0x4000 = 0x123 = 291 B`.

`file offset = 0x0800 + 0x0123 = 0x0923 = 2339 B`.

The address lies in the mapped interval because `0 ≤ 291 < 1536`. The offset into the page is `0x23 = 35 B`. The physical frame and residency are not specified. At VA `0x4600`, the mapping is no longer applicable. File offset, virtual address and physical address are three distinct quantities.

## 9. Engineering trade-offs, applications and limitations

### 9.1 Design reasoning

- Distinct protection attributes help prevent unintended writes to code and unintended execution from data regions. They do not establish absolute program security.
- Separate thread stacks support concurrent execution while sharing one process's address space. Threads can be cheaper than separate processes for some workloads, but shared state requires synchronization and per-thread stacks have capacity costs.
- Allocator-managed regions can improve reuse and amortize OS requests. They can also retain memory, create fragmentation (unused holes or partially useful storage), and introduce bookkeeping or contention. This lesson does not prescribe an allocator.
- Sparse mappings and virtual gaps allow flexible layouts; unused addresses are not automatically resident. Address-space capacity, reservation, committed memory and residency are separate constraints.
- Demand-loaded code and mapped files can lower initial resident footprint; later access may incur fault latency. A large virtual extent is not automatically a memory leak or a promise of fast I/O.

### 9.2 Applications across the curriculum

| Discipline | Why this lesson matters |
|---|---|
| Software engineering / Python & DSA | Distinguish object storage, references, execution state and runtime allocation; study language semantics later |
| Data engineering | Understand mapped dataset extent, dynamically sized buffers and working-memory footprint |
| Backend / distributed systems | Reason about per-thread execution state, per-process isolation, request buffers and worker memory budgets |
| DevOps / SRE / platform engineering | Interpret process resource symptoms and avoid diagnosing host exhaustion from a single stack or allocation error |
| ML and deep learning | Understand host-side data preprocessing, dynamic objects and native library dependencies |
| MLOps / ML platform | Plan serving workers, startup residency and model loading; use measured workload evidence later |
| Generative AI / LLM engineering | Distinguish file-backed model weights, application buffers and device allocations; GPU VRAM is not implied by host mappings |
| AI agent engineering | Understand concurrent worker execution and shared state without assuming one stack per logical task |
| AI infrastructure | Separate virtual mapping capacity from physical RAM budget, and eventually host RAM from accelerator memory |
| Full-stack AI engineering | Understand application runtime memory and backend/frontend process boundaries |
| AI solution architecture | Explain resource estimates, performance trade-offs and evidence limits in design reviews |

A model-serving process may have executable instructions, imported native libraries, dynamic request objects and mappings of weight files. The size of a model file is not a measurement of all host RAM or GPU VRAM used. Actual runtime behavior, concurrency and deployment configuration require later study and measurement. No benchmarks or capacity claims for real workloads are made here.

## 10. Common mistakes and how to correct them

| Misconception | Correct reasoning |
|---|---|
| Stack and heap are the only process regions | Include code, data, mappings, protected ranges and possibly many other regions |
| Every local variable is on the stack | Actual storage depends on language, compiler, optimization and runtime |
| Every object is on the heap | Object placement and representation are implementation-dependent |
| Stack is always faster than heap | Distinguish allocation overhead from memory-access latency; locality and caches matter |
| A heap is one contiguous range | Allocators can use several arenas or mappings |
| Stack always grows downward | Growth direction and layout depend on implementation |
| The address-space size is the heap size | The heap is only one conceptual component |
| All code is writable because it is in RAM | Permissions constrain accesses irrespective of RAM residency |
| BSS consumes no memory | It describes initially zero storage; file payload and runtime extent differ |
| Separate stacks isolate threads like processes | Ordinary threads share the process address space |
| A mapped file is fully resident | Mapping and residency differ |
| A guard page is always unmapped | A protected mapping or growth mechanism may also be used |
| End address belongs to `[start,end)` | The end is excluded; subtract without adding one |
| Summing logical region labels always gives memory usage | First check for overlap, page boundaries, scope, and residency |
| Stack overflow proves system OOM | It may reflect a local stack limit rather than global pressure |

## 11. Practical exercises — paper route only

**Safety and evidence contract:** Use paper or the learning-notes template; a calculator is permitted. Do not run memory allocation, recursion, stack overflow, process memory inspection, real address dumps, debugger attachment, permission modifications, swap changes or stress tests. Do not access physical memory, real page tables or `/proc/pagemap`. Do not record actual process identifiers, memory addresses, private paths, contents, credentials or sensitive screenshots. Test payload allocation = 0 B, intentional swap activity = 0, test-file size = 0. No programming, additional workload, privileged command, network activity or installation is required. These limits concern the exercise, not ordinary device overhead or saving your own authorized notes. Mark all example fixtures MODEL or SAMPLE, arithmetic CALC, explanation THEORY, and unavailable information UNKNOWN. Do not call these results LIVE. Stop and use the paper route if an unrelated tool asks for privilege or device stability is affected.

Complete the questions without reading the solutions first. Write intermediate arithmetic, identify assumptions, annotate diagrams and independently verify your result. Use `learning-notes.md` to record mistakes and corrections.

### 11.1 Questions

**E01 — Identify seven regions (M).** Classify (a) native instruction bytes, (b) an initialized mutable global counter, (c) a static array initially zero, (d) a dynamic request record, (e) return-related state of a native thread, (f) a mapped read-only model file, and (g) an inaccessible gap. Add read-only constants as an awareness item. Explain why the names do not determine all real storage locations.

**E02 — Permission matrix (M).** In E, mark R/W/X as permitted or denied for three separate regions: R/X code, R/W data, and unmapped gap. Add a read-only file region. Is a permitted operation guaranteed to complete immediately?

**E03 — Two threads (M).** Draw one process containing one heap region and two separate stacks. Draw each thread's access to the heap. Explain whether separate stacks imply separate address spaces and why simultaneous updates to the same record may require synchronization.

**E04 — Interval arithmetic (M).** Without copying Section 8's solutions, calculate byte sizes and page counts for all seven original intervals. Confirm the total and check adjacency between initialized and zero-init data. Calculate the gap `[0x3800,0x4000)` and determine whether `0x3800` belongs to the allocation region.

**E05 — Residency (M).** In the original fixture, independently assume only 3 code pages, 1 initialized-data page, 1 zero-init page, 2 allocation-region pages, 0 file pages, 1 A-stack page and 2 B-stack pages resident. No aliases and no extra mappings. Compute resident and nonresident mapped bytes and resident fraction. Can you infer system free RAM or exclusively owned physical memory?

**E06 — Logical data versus pages (M).** In E, consider `[0x30F0,0x3120)` inside the allocation region. Compute the logical byte count and the distinct virtual pages intersected. What is the full extent of those pages? Is that extent the same as live object size or current residency?

**E07 — Function execution (M/A).** In a separate conceptual native call model, assume three active frames of 80 B, 48 B and 64 B, with no overhead. Compute the active modeled storage before and after the innermost call returns. Explain why the mapping need not shrink and why some local values may live outside stack memory.

**E08 — File offsets (M).** With the same mapping and offset assumptions as Section 8.5, calculate the file offset corresponding to VA `0x45FF`. Is VA `0x4600` part of that mapping? Can the frame number be inferred?

**E09 — Validate a proposed layout (M).** A student proposes two legal regions `[0x2000,0x2400)` and `[0x2300,0x2500)` with incompatible rights, claiming they are disjoint. Find the overlap in bytes and pages. Explain why adding the two lengths is not a valid distinct mapped-extent total. Compute their union extent as arithmetic only; do not assume the ambiguous permissions are resolved.

**E10 — Failure reasoning (M).** A report says, “A worker has a stack overflow, therefore the host has no free RAM. Its heap must be faster if moved onto the stack.” Identify the unsupported claims, state a plausible alternative cause, identify evidence you would request from an authorized operator, and explain why no unsafe reproduction is required.

### 11.2 Worked solutions (read after attempting)

**E01.** (a) Code/text; (b) initialized writable data; (c) zero-init static data (BSS intuition); (d) dynamic allocation region; (e) conceptual thread stack or register-held state depending on ABI; (f) file-backed mapping; (g) unmapped or protected gap, depending on definition. Read-only constants may be in read-only data. The exercise is a conceptual native model, not a universal storage rule. Compiler optimization, runtime placement and mapping permissions can differ.

**E02.**

| Region | Read | Write | Execute |
|---|---|---|---|
| Code R/X | Allowed | Denied | Allowed |
| Data R/W | Allowed | Allowed | Denied |
| Unmapped gap | Denied | Denied | Denied |
| File R | Allowed | Denied | Denied |

All entries apply only to E. A logically permitted nonresident access can require fault resolution and may still fail if backing cannot be supplied. A prohibited operation must not receive a valid PA.

**E03.** Compare your own drawing with Section 4.3 only after finishing. It must show one process boundary, two disjoint conventional stack regions, a common heap, and both threads accessing that heap. Separate execution contexts do not imply separate address spaces. Coordinate mutable shared records to avoid races; don't probe other stacks.

**E04.** The seven sizes are 1024, 512, 256, 2048, 1536, 1024 and 1024 B; the page counts are 4, 2, 1, 8, 6, 4, 4. Summing gives 7424 B = 7.25 KiB and 29 pages. `29 × 256 = 7424 B`. Data intervals meet at `0x2200` without overlap. Gap size `0x4000 − 0x3800 = 0x0800 = 2048 B = 8 pages`. `0x3800` is excluded by the heap's exclusive end and unmapped here. These numbers do not tell us physical usage.

**E05.** Resident count `3 + 1 + 1 + 2 + 0 + 1 + 2 = 10` pages, so `10 × 256 = 2560 B = 2.5 KiB`. Nonresident `29 − 10 = 19` pages, so `19 × 256 = 4864 B = 4.75 KiB`. Fraction `10/29 × 100 ≈ 34.48%`. Same totals as Section 8.4 but a different distribution. The system's free memory, sharing with other processes, and overhead remain UNKNOWN.

**E06.** `0x3120 − 0x30F0 = 0x30 = 48 B`. Last byte `0x311F`; first VPN `0x30`, last `0x31`; two pages intersect the data. Their full extent is `2 × 256 = 512 B`. The subrange is 48 B, and neither number proves which pages are resident.

**E07.** Active storage `80 + 48 + 64 = 192 B`. After the innermost returns, `192 − 64 = 128 B`. Frame storage can be reused while the stack mapping remains. Values can be held in registers, optimized away or represented by runtime objects elsewhere. No actual frame layout or RAM change is inferred.

**E08.** `0x45FF − 0x4000 = 0x05FF = 1535 B`. Add `0x0800`: `0x0DFF = 3583 B`. This is the final included file byte. The next VA `0x4600` is excluded. No physical frame information is given.

**E09.** Overlap `[0x2300,0x2400)` = `0x100` = 256 B, one page. Lengths are `0x400 = 1024 B` and `0x200 = 512 B`. Union length `1024 + 512 − 256 = 1280 B = 5 pages`; equivalently `[0x2000,0x2500)`. The contradictory rights at the overlap cannot be assigned by adding extents; ask for a corrected mapping specification. This is arithmetic, not a valid model E mapping configuration.

**E10.** Stack overflow can result from a local stack-size limit, call depth or failed stack growth. System free RAM and actual cause are UNKNOWN. Memory access speed is not determined solely by stack/heap placement. Request an authorized error record with time/scope, stack-related limits and workload context, and relevant resource observations; use a supplied case rather than probing or reproducing the crash. Do not propose blindly increasing stack size, exhausting memory or changing OS settings.

## 12. Independent mastery assessment and remediation

### 12.1 Mandatory mastery gate

Score each criterion separately: 0 = not demonstrated or materially incorrect; 1 = partial or requires a hint; 2 = correct independently with reasoning. All core criteria must reach 2; no average compensates for a failed core requirement. A safety or evidence-integrity failure prevents mastery until corrected. Merely reading an answer key is not successful independent evidence.

| ID | Core competency | Evidence required for 2 |
|---|---|---|
| M01 | Seven region classifications | All seven required E01 classifications correct with reasonable qualifications |
| M02 | Permissions | At minimum correctly deny a code store and a read of `0x3800`; correctly explain logical permission vs immediate completion |
| M03 | Interval arithmetic | All seven original sizes and page counts, total 7424 B / 7.25 KiB / 29 pages, alignment and nonoverlap correctly justified |
| M04 | Virtual extent vs physical usage | Explain why the total is not RSS; calculate resident mapped payload under stated assumptions and avoid unsupported RAM conclusions |
| M05 | Stack and heap distinction | Draw separate thread stacks with common heap; explain scope and ownership without universal placement or performance claims |
| M06 | Safety and reasoning | Correctly distinguish stack overflow from heap allocation failure, use SAMPLE/MODEL/CALC labels, no unsafe inspection or invented evidence |

### 12.2 Fresh independent retest (SAMPLE/MODEL)

Use model E, single process Q, no other mapped ranges, no aliases within the process, no actual addresses. The table gives logically permitted mappings, all page-aligned. Assume the resident counts refer to distinct mapped pages at a single instant. Do not consult Section 8 until you finish.

| Region | Half-open interval | Rights | Resident pages |
|---|---|---|---:|
| Code | `[0x0800,0x0B00)` | R/X | 2 |
| Initialized data | `[0x1000,0x1100)` | R/W | 1 |
| Zero-init data | `[0x1100,0x1300)` | R/W | 0 |
| Heap region | `[0x2000,0x2500)` | R/W | 2 |
| File mapping | `[0x3000,0x3400)` | R | 1 |
| Stack C | `[0x5000,0x5300)` | R/W | 1 |
| Stack D | `[0x5800,0x5A00)` | R/W | 1 |

Tasks:

1. Label the seven regions and describe what each may contain. Add a separate conceptual protected gap in a diagram, distinguishing it from the fixture's actual unmapped gaps.
2. Compute lengths, page counts and first/last VPN for every interval; verify disjointness, alignment and the total mapped extent. Compute the unmapped extent and resident mapped bytes. Explain why the total mapped extent cannot be substituted for RSS or system RAM usage.
3. Classify W `0x0800`, X `0x0AFF`, R `0x0B00`, W `0x1100`, R `0x24FF`, R `0x2500`, W `0x3000`, X `0x5800` as logically permitted, prohibited or unmapped. Do not assign physical addresses.
4. Draw both stack regions and the common heap. Explain why thread-private execution state is not necessarily hardware-isolated memory. Explain why a local variable is not guaranteed to be on the stack.
5. In a separate file-offset calculation for Q, assume VA `0x3000` corresponds to file offset `0x1000`, with all mapped bytes inside a regular file. Calculate the corresponding file offset of VA `0x32A0`. State whether the PA is known.
6. Explain stack overflow versus allocation failure, name one missing observation required for diagnosing a reported failure, and state the no-stress rule.
7. Recompute the original Section 8 interval total and classify the two mandatory original permissions without consulting the worked solution. Record a fresh result in learning notes.

### 12.3 Retest answer key (CALC; not live)

| Region | Size (B) | Pages | First–last VPN |
|---|---:|---:|---|
| Code | 768 | 3 | 0x08–0x0A |
| Initialized data | 256 | 1 | 0x10–0x10 |
| Zero-init data | 512 | 2 | 0x11–0x12 |
| Heap region | 1280 | 5 | 0x20–0x24 |
| File mapping | 1024 | 4 | 0x30–0x33 |
| Stack C | 768 | 3 | 0x50–0x52 |
| Stack D | 512 | 2 | 0x58–0x59 |
| Total | 5120 | 20 | — |

`20 × 256 = 5120 B = 5 KiB`; unmapped extent `65,536 − 5120 = 60,416 B = 59 KiB = 236 pages`. All endpoint low bytes are zero. The sorted ranges do not overlap. Initialized and zero-init data meet at `0x1100`. Resident count `2 + 1 + 0 + 2 + 1 + 1 + 1 = 8 pages`, or 2048 B = 2 KiB. Nonresident extent `12 × 256 = 3072 B = 3 KiB`; resident fraction `8/20 = 40%`. These are modeled mapped and resident payloads, not a full platform-specific process metric.

| Access | Result |
|---|---|
| W `0x0800` | Prohibited: code R/X |
| X `0x0AFF` | Logically permitted |
| R `0x0B00` | Unmapped: exclusive end of code |
| W `0x1100` | Logically permitted: zero-init data |
| R `0x24FF` | Logically permitted: heap |
| R `0x2500` | Unmapped: exclusive end of heap |
| W `0x3000` | Prohibited: file region R |
| X `0x5800` | Prohibited: stack R/W |

File-offset answer: displacement `0x32A0 − 0x3000 = 0x2A0 = 672 B`, file offset `0x1000 + 0x2A0 = 0x12A0 = 4768 B`. VA is inside the mapped file. PA is UNKNOWN. The conceptual diagram must show two stacks in one process and a common accessible heap. Registers, compiler and runtime behavior explain why language-level local variables are not necessarily stack bytes. A stack-limit failure is distinct from dynamic allocation failure; use an authorized error report, resource-limit context and workload evidence before concluding a cause. No stress or real memory probing. The original mapped total is 7424 B (7.25 KiB, 29 pages); a code store is denied and a read at `0x3800` is unmapped in the original fixture.

### 12.4 Remediation and spaced recall

If M01 fails, redraw Section 2 and classify new examples by purpose, then by permissions and mapping. If M02 or M03 fails, revisit Lessons 02–03, recalculate half-open endpoints in decimal and hexadecimal, and verify page counts independently. If M04 fails, revisit Lesson 04 and construct a fresh mapped/resident ledger with a different distribution. If M05 fails, draw one process boundary, two stacks and the heap again without notes. If M06 fails, stop any observation, remove sensitive material from your learning record and repeat with synthetic cases only. Retest failed competencies on new examples without the key. Record date, evidence type, assumptions, units, original mistake, corrected reasoning, score and independent retest result in the learning notes. Review the next day and one week later. Time spent does not substitute for mastery.

## 13. Summary and handoff

A process address space is a collection of potential virtual addresses, with particular regions used for executable instructions, data, execution state, dynamic storage, file views and other purposes. Their placements, protections, mapping policies and residency depend on implementation. A thread's stack supports execution but does not create a separate address space; heap allocation is a runtime responsibility, not a synonym for all memory. Half-open interval arithmetic accurately measures specified virtual extents, provided overlaps are handled. It cannot alone determine physical memory consumption.

Before advancing, independently complete the seven-region classification, permission checks, original interval calculations, fresh retest and safety/evidence requirements. Write your own explanation, annotated drawing, hand-worked example, boundary case, downstream application and unresolved question in [learning-notes.md](learning-notes.md). Mark the appropriate mastery score only after independent demonstration.

The next lesson, [06-allocation-deallocation-and-object-lifetime-intuition.md](06-allocation-deallocation-and-object-lifetime-intuition.md), builds on the difference between a logical object, allocator-managed block, mapped region and resident page. Do not advance until instructed and the current learning gate is met.
