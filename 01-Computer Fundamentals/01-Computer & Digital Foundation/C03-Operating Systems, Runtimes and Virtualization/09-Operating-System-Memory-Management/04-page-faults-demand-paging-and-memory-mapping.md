# 04 — Page Faults, Demand Paging and Memory Mapping

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C03-Operating Systems, Runtimes and Virtualization/`  
**Module:** `09-Operating-System-Memory-Management/`  
**Lesson:** `04-page-faults-demand-paging-and-memory-mapping.md`

[Module overview](README.md) · [Learning notes](learning-notes.md) · [Previous lesson](03-pages-page-tables-mmu-and-tlb.md) · [Next lesson](05-stack-heap-code-and-data-segments-conceptual.md)

## 1. Introduction: why a valid memory access may need help

Imagine a library that gives you permission to read an entire book, but brings only the requested pages to your desk. Permission to read the book is not the same as having every page in front of you. If you request a page that is not on your desk, the librarian may retrieve it. If you request a book you are not allowed to read, the librarian must refuse. This is an analogy, not a model of actual CPU instructions.

In Lesson 03, you learned how the CPU's Memory Management Unit (MMU) uses translation structures, including a Translation Lookaside Buffer (TLB), to find and check a physical address. A translation may be absent, a page may be nonresident, or an operation may be prohibited. This lesson explains what can happen **after a translation or protection exception reaches the operating system (OS)**.

A **page fault** is a processor exception associated with a memory access whose translation or protection requirements cannot currently be satisfied. Exact exception names and conditions depend on the processor. The OS may resolve a legal access and permit execution to continue, or report a failure. A fault is not necessarily a bug, a crash, a storage read, or an out-of-memory condition.

**Demand paging** is the practice of deferring residency of some pages until they are needed. **Memory mapping** establishes a relationship between a virtual address range and its backing and access rules. A mapping can exist before all of its pages are resident in RAM.

These mechanisms let operating systems support sparse address spaces, avoid unnecessary initial copying, share data where permitted, and manage limited physical memory. Understanding them helps an engineer reason about application startup, data access latency, worker memory usage and apparent memory-related failures.

### 1.1 Prerequisites and entry check

| Prerequisite | What to recall |
|---|---|
| Module 02 — digital representation | Binary units, hexadecimal, quotient and remainder |
| Module 04 — CPU organization | Load/store, instruction fetch, exceptions and privilege awareness |
| Module 05 — hardware memory | RAM, CPU caches, locality and latency |
| Module 06 — storage | Persistent file data, read/write costs and buffering |
| Module 08 — OS and process management | Process identity, user/kernel boundary, system calls, IPC and synchronization |
| Lessons 01–02 | Virtual versus physical addresses, mappings, isolation, R/W/X permissions |
| Lesson 03 | Pages, frames, PTEs, MMU, TLB, legal nonresident versus unmapped/prohibited access |

Before proceeding, answer independently (calculator allowed):

1. How many bytes are in 4 KiB?
2. In model E, split `0x1234` into its VPN and offset.
3. If that VPN maps to frame `0x05`, what is the permitted physical address?
4. Can a TLB miss be resolved without a page fault?
5. Can a process legally read a page that is currently nonresident, after the OS supplies its backing?
6. Does a genuinely read-only region permit a store?
7. Is reading a file from storage the same as accessing a byte already resident in RAM?

Check after attempting: 4096 B; `0x12` and `0x34`; `0x0534`; yes, a permitted resident page-table lookup can supply the translation; yes, if the fault can be resolved; no; no. Remediate incorrect answers using the preceding lessons. Previous mastery gates must be satisfied; receiving a lesson is not evidence of understanding it.

### 1.2 Learning objectives and depth boundaries

By the end, independently:

- Describe the cooperation between CPU translation/protection mechanisms and the kernel's page-fault handler.
- Distinguish valid resident, legal nonresident, genuinely prohibited and unmapped accesses.
- Trace a demand-paging sequence and compute the virtual extent and resident bytes of a specified region.
- Explain anonymous/file-backed and private/shared mappings as two different classification axes.
- Classify normal faults resolved without backing-store reads versus cases that require I/O, using platform-specific terminology cautiously.
- Explain why mapping size, residency, commitment and storage activity are distinct, and why a fault count alone is not a memory-pressure diagnosis.

| Depth | Required coverage |
|---|---|
| M — independently master and demonstrate | Page-fault handler intuition; resident/nonresident; demand paging; anonymous/file-backed and private/shared mappings; specified arithmetic and reasoning |
| A — awareness | Linux minor/major and Windows soft/hard fault terms; dirty pages, readahead, zero page, commitment and eviction |
| D — deferred implementation | Kernel trap handlers, page-replacement algorithms, actual `mmap` programming, detailed filesystem integration, platform tuning and performance profiling |

Copy-on-write (COW) is introduced only to distinguish a logically allowed write from a genuinely forbidden one. Lesson 10 develops COW accounting. Lesson 07 covers shared libraries and shared memory in greater depth; Lessons 08–09 cover pressure and metrics; Lesson 11 covers OOM diagnosis. Module 10 covers filesystems and durability. No programming, administrator access or real memory probing is required.

## 2. Four different questions about memory

It is useful to ask four questions separately whenever a process tries to use a virtual address:

1. **Mapping:** Does the address lie inside a region the process is allowed to use?
2. **Permission:** Is the requested operation (read, write, or execute) allowed by the region's logical policy?
3. **Residency:** Is there currently a usable resident backing and translation for that process's page?
4. **Resolution:** If not, can the OS safely establish the required backing and translation under its resource and protection policies?

A **resident** page, in our educational model, has a usable physical frame for the process. A **nonresident** legal page lacks such a current translation. An underlying file page may already be cached in RAM even though it is not resident in this process's mapping. Thus the question "is this page in memory?" needs a scope: a particular process, a file cache, or the system overall.

| Mapping state in the lesson | Requested operation | Initial outcome | Possible subsequent outcome |
|---|---|---|---|
| Legal, resident | Permitted | Access succeeds after translation | No fault handling necessary in E |
| Legal, nonresident | Permitted | Nonresident fault | OS may supply backing and retry |
| Legal region, genuine permission restriction | Prohibited | Permission fault | Report an error; no authorized access |
| No mapping | Any | Unmapped fault | Report an error under the stated fixture |
| Logical write allowed, temporarily protected COW page | Write | Protection exception may occur | OS may establish a private writable page |

The final row is different from a genuinely forbidden write. In an ordinary COW setup, a mapping can be logically writable even while the current hardware entry disallows writing until the kernel resolves the COW condition. This lesson does not modify the permission model used for ordinary R-only pages.

An invalid address does not become valid merely because there is unused RAM. Similarly, an allowed address is not a guarantee that the OS can complete its access if the backing or resources are unavailable.

### 2.1 Relationship to the TLB and CPU data caches

Recall that the TLB remembers translation information, not the contents of ordinary application memory. A TLB miss can find a present, permitted mapping in the page table. There need be no page fault. A data-cache miss after a successful translation can be serviced by the memory hierarchy without a storage read. Conversely, a cached translation can still fail its permission check.

```text
CPU memory reference (VA, operation, process context)
  |
  +-- TLB hit / page-table lookup
       |
       +-- usable, permitted resident translation --> PA --> data/instruction access
       |
       +-- translation/protection condition not satisfied
              --> architecture-specific exception --> OS handling when applicable
```

`VA` means virtual address; `PA` means physical address. The diagram is a logical dependency, not a claim about precise hardware lookup order or timing. Some processors involve software in TLB refill; a refill event is not automatically a nonresident-page fault. A faulting instruction is not assumed to have completed its requested memory operation.

## 3. Page-fault handling: cooperation between hardware and OS

The CPU performs ordinary memory accesses in the current execution context. Hardware enforces translation and protection rules; the OS maintains mappings, backing metadata and resource policy. When an access cannot proceed under the current translation/protection state, the processor can transfer control to privileged exception-handling code. The kernel's memory-management code determines what the access means and whether it can be resolved.

The module's conceptual workflow is:

```text
CPU access → translation exception → kernel consults mapping metadata
               ├─ no legal region/permission → error or signal/exception
               ├─ legal demand-zero → obtain/initialize page
               ├─ legal file-backed → existing cached page OR fetch backing data
               └─ legal COW write → private copy as needed
                     ↓ update mapping + ensure translation consistency
                     ↓ retry permitted instruction
```

Read the final two lines as the successful completion path for the legal branches only. The error branch does not join the retry path. Resource or backing failures may also prevent successful resolution of a legal access. Other legal backing cases exist, such as recovering previously paged-out anonymous data; the diagram is introductory, not exhaustive.

### 3.1 Step-by-step explanation

**Step 1 — Attempt.** The application requests a read, write, or instruction fetch. The processor attempts translation and checks permissions. A missing usable translation alone is not sufficient to conclude that the program has done something invalid.

**Step 2 — Exception.** If the architecture signals a relevant exception, execution transfers to the appropriate handler. Hardware supplies architecture-specific information that allows the kernel to identify the faulting access and its circumstances. This is not the same as the application explicitly making a system call. Both may transfer control to the kernel, but they originate differently.

**Step 3 — Validate.** The kernel determines whether the address and operation are consistent with the process's logical mappings. A true restriction cannot be overridden just because the application requests access. The OS may have metadata beyond the current page-table entry (PTE), for example information identifying a file backing or a demand-zero region.

**Step 4 — Resolve if permitted.** Depending on the mapping and current state, the kernel might associate an existing resident page with the process, obtain an initialized frame, retrieve contents from storage, or perform COW. It may need to wait for I/O, reclaim resources, or handle an error. The faulting thread can wait while other work executes, depending on the OS and situation.

**Step 5 — Publish and maintain consistency.** If resolution succeeds, the OS establishes an appropriate mapping and makes sure obsolete translations cannot authorize an incorrect access. This includes any necessary architecture-specific translation-cache consistency operations. Details of locking, ordering and multicore invalidation are deferred.

**Step 6 — Resume or fail.** On successful resolution of the modeled ordinary access, execution retries the instruction and accesses the byte under the updated protection state. If resolution is impossible or the access is invalid, the OS instead reports an appropriate error, signal or exception. User-level handling and termination behavior vary. For example, an invalid user access may result in a signal such as SIGSEGV on Linux, or an access violation exception on Windows. Some mapped-file access failures can instead produce SIGBUS on Linux. None of these outcomes should be induced on your computer for this lesson.

```text
Exception reaches kernel
  |
  v
Is access logically legal?
  | no --> report failure; no successful access
  | yes
  v
Can required backing and protection be established?
  | no --> resource/backing/policy failure; no successful access
  | yes
  v
Prepare backing --> publish mapping --> ensure translation consistency
  |
  v
Retry ordinary instruction --> permitted access completes
```

### 3.2 What the handler does not guarantee

- A legal request may fail because of an address-space or resource limit, unavailable backing, or an I/O error.
- The handler is not a mechanism for giving ordinary processes arbitrary access to another process's memory.
- A fault does not imply a new physical frame is allocated: an existing file-cache page may suffice.
- A fault does not imply that storage is read; it may be a normal first access or a protection event.
- Kernel implementation and hardware fault priorities vary. The simplified branches are a reasoning tool, not a universal exception decoder.

## 4. Demand paging and residency

### 4.1 Establishing a region versus populating it

A process may need a large address range but initially use only a small portion of it. Eager population would establish backing immediately for the entire region. Demand paging defers some backing or process residency work until the region is accessed. Real systems can mix these approaches using prefetching, page locking and other policies; not every mapping is necessarily lazy.

```text
MODEL: four legal virtual pages, before first touch
Virtual page:       A       B       C       D
Logical mapping:   yes     yes     yes     yes
Resident frame:     -       -       -       -

After permitted first write to A:
Virtual page:       A       B       C       D
Resident frame:    F1       -       -       -

After permitted first write to C (no reclaim):
Virtual page:       A       B       C       D
Resident frame:    F1       -      F2       -
```

Here `-` means no resident translation in the modeled region; F1 and F2 are distinct physical frames. The four-page virtual extent remains unchanged. Only two pages currently have physical backing assigned in this fixture. A later access to B may fault even though the virtual region was already mapped. The page size, permissions and backing policy must be specified before making numerical claims.

### 4.2 Demand-zero pages

An anonymous allocation can be defined to contain zeros initially without reading an ordinary file. On a first permitted write, the OS can provide a zero-initialized frame and allow the instruction to store its byte. Initializing the page prevents disclosure of previous contents and provides the expected initial value for anonymous demand-zero memory. The requested write can then change a byte within the page.

For some real read-only first touches, an OS can use a common read-only zero page until a write requires private backing. This is implementation-dependent. Our write-only worked example excludes the shared-zero optimization. There is no universal rule that every application allocation returns zero-filled objects; allocator reuse and language/runtime semantics are different matters (Lesson 06).

### 4.3 Readahead, eviction and locality (awareness)

- **Readahead/prefetching:** the OS may fetch nearby file data before it is explicitly accessed. A later access might already find the file data cached, although installing a process mapping may still be necessary.
- **Eviction/reclaim:** the OS may remove a page from a process's resident set or repurpose its physical frame under policy. A clean file-backed page can often be discarded and obtained again from the file; a modified page may require appropriate writeback or other backing before reclaim.
- **Dirty page:** a page with modified contents relevant to backing/writeback or accounting. It is not a defective memory page. Exactly how dirty state is recorded varies.
- **Locality:** repeated accesses to already resident pages may avoid repeated residency work, whereas a large changing working set can increase it. The relationship is workload-dependent and does not replace measurements.

These mechanisms make the set of resident pages dynamic. Residency is not the same as the total number of distinct pages ever touched. In exercises that equate the two, no reclaim or prefetching is explicitly assumed. Do not attempt to force eviction or modify OS settings.

## 5. Educational model E and mathematical foundations

Use the same model as Lessons 01–03. All examples are MODEL, SAMPLE and CALC; they are not observations from a real machine.

| Property | Model E |
|---|---|
| Addressable unit | 1 byte (B) |
| Virtual width and range | 16 bits; `0x0000`–`0xFFFF` |
| Physical width and range | 15 bits; `0x0000`–`0x7FFF` |
| Modeled physical RAM | 32 KiB = 32,768 B |
| Page/frame size P | 256 B = 2^8 B |
| Virtual pages | 256 (VPN `0x00`–`0xFF`) |
| Physical frames | 128 (PFN `0x00`–`0x7F`) |
| Translation structures | Abstract single-level table; logical permission and residency |
| Accesses | One byte, user mode; R = read, W = write, X = execute |

Unspecified VPNs are unmapped. No huge pages, ASLR, kernel mappings, aliases inside a process or hardware accessed/dirty-bit accounting are modeled. A legal nonresident access has no usable PA at the initial fault. On successful resolution, a newly specified frame is installed; only then may we compute a PA for the retried access. Any affected cached translation is made consistent before reuse. The activities here abstract away TLB lookup timing; a permitted resident page may require a TLB refill without a page fault. No particular actual hardware is represented.

### 5.1 Notation and formulas

- `V`: virtual byte address, expressed in decimal or hexadecimal (`0x` prefix).
- `P`: page size in bytes.
- `VPN`: virtual page number.
- `PFN`: physical frame number.
- `offset`: byte position within a page.
- `N`: number of pages in an aligned mapped region.
- `r`: number of resident pages of that region at the observation point.

```text
VPN    = floor(V / P)       integer quotient
 offset = V mod P           nonnegative remainder
 PA     = PFN × P + offset  only for a permitted resident access

 Virtual extent (B) = N × P
 Resident mapped bytes (B) = r × P
 Nonresident mapped bytes (B) = (N − r) × P
 Resident fraction = r / N                 if N > 0
 Resident percentage = (r / N) × 100%
```

The resident mapped bytes formula counts pages in the specified process/region, not necessarily unique physical memory across processes. In the exercises with no aliasing or sharing, it also equals the physical payload frames assigned to that region. It excludes PTEs, allocator overhead, unrelated process pages and the rest of the OS. A file-cache page can exist without being counted as resident in a particular region.

The formula for extent assumes complete, page-aligned pages. For a positive byte length L starting at a page boundary, the number of pages needed to cover it is `ceil(L/P)`, meaning round up to the nearest integer. This coverage is not an assertion that the application can access bytes outside its logical length or a file's valid contents. Zero length is not used in these examples.

Binary units: 1 KiB = 1024 B; 1 MiB = 1024 KiB; 1 GiB = 1024 MiB. Decimal MB = 1,000,000 B and GB = 1,000,000,000 B. Do not substitute MB for MiB in calculations.

### 5.2 Worked example A — roadmap demand-zero trace

**MODEL:** The legal anonymous private R/W region contains VPNs `0x30`–`0x33` inclusive. All four are initially nonresident. A first write to a new page obtains a distinct zero-initialized frame. No reclaim, readahead, aliases or shared-zero optimization for these writes. No other mappings are specified. Assume required resources are available for permitted accesses. The TLB is initially empty; successful lookups/refills are abstracted and no eviction is modeled. This is a self-contained fixture, not a continuation of Lesson 03's tables.

Virtual extent:

```text
N = 0x33 − 0x30 + 1 = 3 + 1 = 4 pages
P = 256 B
N × P = 4 × 256 = 1024 B = 1 KiB
Region: [0x3000, 0x3400)  (start included, end excluded)
```

Initial resident mapped bytes = 0. For each event, compute the quotient and remainder and classify the operation before adding a frame.

**Event 1: W `0x3001`.** VPN `0x30`, offset `0x01` (1 B). The page is legal but nonresident. The OS obtains a zero-initialized frame, installs the mapping, and retries the store. Resident count becomes 1, hence 256 B. The store changes the byte at offset 1 after initialization.

**Event 2: W `0x30FF`.** VPN `0x30`, offset `0xFF` (255 B). This is the last byte of the same page, now resident. No new residency work is required; count remains 1.

**Event 3: W `0x3100`.** VPN `0x31`, offset 0. This is a different legal nonresident page. After successful resolution and retry, count becomes 2, hence 512 B.

**Event 4: R `0x3400`.** VPN `0x34`, offset 0. This address is outside the specified region, and the fixture contains no other mapping. Deny the access; no PA or new legitimate residency for this event. The ledger is the state immediately after the modeled classification, before any possible OS process teardown. It does not imply an actual application would remain alive after an unhandled exception.

| Event | VPN | Offset | Initial classification | Result in fixture | Resident pages in region | Resident bytes |
|---|---|---|---|---|---:|---:|
| W `0x3001` | `0x30` | `0x01` | NR | Resolve, retry | 1 | 256 B |
| W `0x30FF` | `0x30` | `0xFF` | OK | Complete | 1 | 256 B |
| W `0x3100` | `0x31` | `0x00` | NR | Resolve, retry | 2 | 512 B |
| R `0x3400` | `0x34` | `0x00` | UNMAPPED | Deny | 2 | 512 B |

```text
Initial:  [30:-] [31:-] [32:-] [33:-]
After 1:  [30:F1][31:-] [32:-] [33:-]
After 2:  [30:F1][31:-] [32:-] [33:-]
After 3:  [30:F1][31:F2][32:-] [33:-]
Event 4:  34 outside region; ledger unchanged at classification
```

No concrete PFNs were supplied in the original residency trace, so do not invent them as observed data. For a **separate explicit extension** of the model, suppose F1 is `0x09` and F2 is `0x14`. After successful resolution, event 1's PA is `9×256+1 = 2305 = 0x0901`; event 2's PA is `9×256+255 = 2559 = 0x09FF`; event 3's PA is `20×256 = 5120 = 0x1400`. Both NR accesses had no usable PA before resolution. Event 4 has none at any step in this fixture.

Final calculations: resident bytes = `2×256 = 512 B`; nonresident mapped bytes = `(4−2)×256 = 512 B`; resident percentage = `2/4×100 = 50%`. Two resolved demand-zero faults and one unmapped-access failure appear in the educational event trace; this is not a platform counter prediction. Verify the decomposition using `V = VPN × P + offset`, the PA range and unchanged offset, and the distinct set `{0x30, 0x31}`.

### 5.3 Worked example B — 16 MiB mapped file

Use a separate model, not E: a 32-bit byte-addressable VA, 4 KiB pages, aligned 16 MiB regular-file extent, and a process mapping with only two distinct pages resident. Assume no aliases, no additional resident pages from prefetch within this mapping, and ignore metadata. The file is large compared with the touched portion, but the virtual extent fits the model.

```text
16 MiB = 16 × 1024 × 1024 B = 16,777,216 B
P = 4 × 1024 B = 4096 B
N = 16,777,216 / 4096 = 4096 pages
r = 2
Resident mapped bytes = 2 × 4096 = 8192 B = 8 KiB
Nonresident mapped bytes = 4094 × 4096 = 16,769,024 B
Resident percentage = 2 / 4096 × 100 = 0.048828125%
```

Independent verification: 16 MiB = 16,384 KiB, and 16,384 KiB / 4 KiB = 4096 pages. The 8 KiB is resident within the specified process's mapped region, not a measurement of the entire machine, the total file-cache population or the full application. This fixture does not tell us whether either initial read required storage.

## 6. Memory mapping: backing and sharing are separate decisions

A memory mapping associates a virtual address range with its backing and protection semantics. It does not necessarily imply that the data is currently resident, nor that the entire region has been copied into RAM. The OS can associate physical frames with parts of the region as access and policy require.

For a regular file mapping, an offset in the file corresponds to a position in the virtual mapped range. File offsets and virtual addresses are separate address-like quantities. Executables, libraries and datasets may use this mechanism. Anonymous memory can also be mapped without an ordinary file serving as its initial contents.

### 6.1 Axis one — initial backing

| Type | Meaning | Example |
|---|---|---|
| Anonymous | Not initially backed by a regular mapped file | Demand-zero working buffer |
| File-backed | Region corresponds to data in a file | Executable instructions or mapped dataset |

Anonymous does not mean permanently in RAM. Anonymous pages may later have swap or other backing under OS policy. File-backed does not mean every access reads storage. The OS may already have the file contents resident and share the relevant physical page under applicable rules.

### 6.2 Axis two — modification and sharing semantics

| Type | Meaning | Example |
|---|---|---|
| Private | Mapping modifications do not propagate as shared writes through the backing mapping | Private file mapping with COW on write |
| Shared | Mapping provides intended sharing under interface rules | Shared IPC buffer or shared file region |

Private is a semantic property, not a guarantee that every physical frame is currently unique. Two private mappings can share unmodified backing pages. Shared is not synonymous with writable: permission checks still apply. Even a shared writable mapping does not make simultaneous unsynchronized modifications safe.

### 6.3 Combine the two axes

| Initial backing | Private semantics | Shared semantics |
|---|---|---|
| Anonymous | Process working buffer, logically private modifications | Authorized shared anonymous IPC area (e.g., suitable Linux mappings) |
| File-backed | Private view of dataset with private modifications if writable | Authorized shared file view under interface rules |

These are two independent axes, not four mutually exclusive standalone categories. A read-only file mapping can have private or shared semantics. The OS interface, access rights and workload determine the permitted combination. Linux's `mmap` interface provides `MAP_ANONYMOUS`, `MAP_PRIVATE` and `MAP_SHARED` as relevant examples; these are terminology examples only, not commands or programming exercises. Other platforms use different interfaces.

```text
                   virtual mapping
                          |
             +------------+------------+
             |                         |
     initial backing              modification semantics
     anonymous / file             private / shared
             |                         |
             +------------+------------+
                          |
             permissions and residency
             (separate properties again)
```

### 6.4 File-backed memory: a page can be cached before process residency

```text
Process A virtual page (legal, not currently mapped to resident frame)
                       |
                       | fault; consult backing file and offset
                       v
                OS file-data cache
                /                 \
       required data present       required data absent
       use existing frame          read backing data if needed
                \                 /
                 establish permitted process mapping
                               |
                               v
                        retry ordinary access
```

The file-data cache is the OS page cache, not the CPU data cache or TLB. If the contents are already available, installing the mapping may resolve a fault without reading the storage device. If the page is missing from RAM and backing data must be fetched, the fault may require I/O. The simplified diagram assumes a normal regular-file mapping and a successful resolution. Real filesystems, direct access mechanisms, mapping types, compression and backing policies can differ.

A mapped file is not an automatically durable transaction mechanism. Shared writes may become visible through shared mappings subject to access rules and synchronization; persistence to storage has separate guarantees and requirements. Module 10 studies this distinction. A private writable file view may change its private copy without updating the file. No file mapping, file mutation or synchronization APIs are executed here.

### 6.5 Worked example C — file offsets and virtual addresses

Use a separate 32-bit byte-addressed educational model with 4 KiB pages. A read-only 12 KiB view starts at VA `0x4000`, corresponding to file offset `0x8000`. Both starts are page-aligned; the file is large enough. This mapping covers three full pages. Initially no page has a resident translation in the process, but the middle file page is in the system's file cache.

| View page index | Virtual range (end excluded) | File offset range (end excluded) |
|---:|---|---|
| 0 | `[0x4000, 0x5000)` | `[0x8000, 0x9000)` |
| 1 | `[0x5000, 0x6000)` | `[0x9000, 0xA000)` |
| 2 | `[0x6000, 0x7000)` | `[0xA000, 0xB000)` |

For read at VA `0x5123`, displacement from virtual start is `0x1123`; file offset = `0x8000 + 0x1123 = 0x9123`. This is the cached middle file page with offset `0x123` within that page. With permitted access and successful mapping installation, the modeled fault needs no backing-store read. The process's resident mapped extent becomes 4 KiB. It is not a claim of 4 KiB newly allocated physical RAM, because the required page was already cached. No concrete PA is computable without a frame assignment.

A write to this genuinely read-only view is forbidden regardless of whether the data is cached. If a later read touches the uncached third page and its backing read succeeds, the region's resident mapped extent becomes 8 KiB (no reclaim or extra prefetched residency assumed). Its virtual extent remains 12 KiB. This example illustrates why a cache hit at the backing-data layer and a TLB hit are different concepts.

### 6.6 Copy-on-write awareness

A private writable mapping may initially refer to shared physical data. The hardware translation can be temporarily write-protected. When the application attempts a logically permitted write, the kernel may establish a private copy if sharing requires it and then permit the write. The other mapping need not see the modification.

```text
Before: two private views refer to frame F (same initial contents)
After a permitted COW write by A:
  A --> private writable backing F2 (modified contents)
  B --> original backing F (original contents)
```

This is a conceptual possible outcome when copying is needed. If the page is already exclusive, some implementations can avoid copying. A true R-only mapping is not made writable through this mechanism. Detailed page accounting and COW scenarios belong to Lesson 10.

## 7. Fault classifications and platform terminology

### 7.1 Five required access events

The following five independent cases use ordinary pageable memory, a valid process context, no additional prefetch/reclaim during each event, and adequate resources for allowed access. Where a file page must be fetched, assume a successful storage read. The invalid case is a genuinely prohibited or unmapped access in the fixture; no automatic growth or permission change is modeled. "Fault" refers to the modeled page-fault/protection event, not a TLB refill alone.

| Event | Initial page state | Fault? | Required backing-store read? | Outcome |
|---|---|---|---|---|
| 1. Permitted resident read | Valid resident translation available through TLB or page table | No | No | Access succeeds |
| 2. Anonymous first write | Legal demand-zero, nonresident | Yes | No | Obtain/init frame, retry |
| 3. First cached-file read | Legal file mapping; page in RAM but process translation absent | Yes | No | Install mapping to existing page, retry |
| 4. First uncached-file read | Legal nonresident file page; data must be fetched | Yes | Yes | Retrieve data, establish mapping, retry |
| 5. Invalid access | Unmapped address or genuinely denied operation | Yes in the fixture | No backing read to authorize it | Report failure; no successful access |

A real fault can occur for additional reasons; some real implementations prepopulate pages so a particular first read may not fault. Case 5 is not a successfully serviced minor/soft or major/hard fault classification. Do not infer what a platform counter reports for an unsuccessful access solely from this table.

### 7.2 Linux and Windows terms (awareness)

Linux's `getrusage` interface exposes `ru_minflt` and `ru_majflt`. The documented distinction is serviced page faults without I/O versus those requiring I/O, respectively. These are counts, not bytes or durations. A minor fault need not mean an anonymous allocation; a major fault need not mean a swap-in. They are defined in the context of that interface, not every tool's displayed metric.

Windows distinguishes soft faults that can be handled without reading the backing store from hard faults that need to obtain page contents from backing storage. Existing resident pages and demand-zero memory can account for soft faults. A hard fault can involve a regular mapped file as well as the pagefile. Windows working-set reporting concerns pageable resident memory under its own accounting rules. Do not equate working-set size, private committed memory and Linux virtual size.

| Concept | Linux example | Windows example | Interpretation |
|---|---|---|---|
| Successful fault serviced without required backing I/O | `ru_minflt` category | Soft fault | Not inherently a crash or swap-in |
| Fault requiring backing I/O | `ru_majflt` category | Hard fault | May involve file data or paging storage |
| Unsupported/invalid access | May cause SIGSEGV or SIGBUS depending on case | May cause access violation or another exception | Failure path, not a direct equivalent of a successful fault category |

The comparison is conceptual. Accounting conventions, concurrency, prefetched data, scope and tool versions can complicate measured results. Fault counters are not direct measurements of bytes read from disk: one fault can be associated with different I/O sizes, additional readahead, shared work or waiting. Do not add unlike counters, equate major faults with pagefile traffic or use a single fault count as an OOM indicator.

### 7.3 Worked example D — count versus rate versus evidence

SAMPLE: the same Linux process identity and `getrusage` scope are observed at two points separated by 10 s; no reset or restart, counters cumulative. These values are invented, not captured on a system.

| Time | `ru_minflt` | `ru_majflt` |
|---|---:|---:|
| 0 s | 1200 | 10 |
| 10 s | 1380 | 15 |

```text
Minor delta = 1380 − 1200 = 180 faults
Major delta = 15 − 10 = 5 faults
Minor average rate = 180 / 10 = 18 faults/s
Major average rate = 5 / 10 = 0.5 faults/s
```

These deltas describe faults accounted for in the interval. They do not reveal the required I/O byte count, exact fault latency, storage object, reason for each fault, or current pressure. If the process identity changes or counters reset, the interval comparison is invalid. To diagnose possible pressure later, correlate suitable availability, paging activity, workload and responsiveness evidence in the same scope. Lessons 08–09 develop this further. Do not collect any real counters for this exercise.

## 8. Virtual extent, commitment and residency are not interchangeable

A virtual region may be reserved, mapped, backed, resident or some combination depending on the OS interface. The terms must be interpreted within the relevant platform.

In the context of ordinary Windows private virtual allocation, reservation sets aside a range for later use; it does not itself grant access to initialized backing. Commitment records a resource charge against the system's commit capacity, supporting access under the applicable permissions. This does not require that every committed page have an immediately assigned resident frame. The pages can be materialized as needed. A reserved but uncommitted region is not the same as a legal committed demand-zero page awaiting its first access.

Linux has different mapping and commitment/overcommit policies; `VmSize` is not the Windows system commit charge. The amount of virtual space mapped does not itself establish successful future allocations or physical residency.

**SAMPLE:** a hypothetical ordinary private allocation on Windows reserves 64 MiB, commits 16 MiB of that range and has 4 MiB resident in that committed portion at a specified instant (no other data included). These are distinct quantities: 64 MiB reserved extent; 16 MiB committed portion; 4 MiB resident portion. The remaining 48 MiB of the reserved range is not committed. The committed portion's nonresident extent is 12 MiB. This arithmetic is a region-specific illustration, not a statement about the complete working set, commit limits, pagefile bytes, or total OS memory.

## 9. Performance, engineering trade-offs and applications

Demand paging can avoid reading or allocating data that will never be accessed, lowering initial resource demand. The cost is that a later first touch may need kernel work and sometimes I/O. Even when no storage read is required, handling a fault can take more work than an ordinary permitted resident access. Actual latency depends on platform, backing, contention, locality and workload. Avoid interpreting illustrative timings as measurements.

| Design consideration | Potential benefit | Cost or limitation |
|---|---|---|
| Lazy residency | Lower initial resident footprint and deferred startup work | First-touch delays; resource failures may occur later |
| File-backed mappings | Access selected file portions; possible sharing of unchanged data | File access failures, workload-dependent fault cost, synchronization/durability obligations |
| Readahead | May reduce waiting for expected future access | Can fetch unused data and consume cache resources |
| Private mappings/COW | May reduce initial duplication | A subsequent write can require copying and additional memory |
| Reclaim | Makes limited RAM available for other workloads | Reaccess can require residency work or backing I/O |

### 9.1 Real-world applications and downstream handoff

| Engineering domain | Relevance of this lesson |
|---|---|
| Software engineering / Python and DSA | Separate virtual regions and physical residency from object lifetime; later learn allocation and runtime-specific behavior. |
| Backend and distributed systems | Worker startup and file-backed data may have first-touch costs; shared data still requires authorization and coordination. |
| Data engineering | Large datasets may be accessed through mapped files; processing order and locality influence the useful resident subset. |
| DevOps, SRE and platform engineering | Interpret fault counters with workload context rather than treating all faults as incidents; later correlate pressure and limits. |
| ML and deep learning | Host-side dataset access and model loading can show deferred residency or file-cache reuse. |
| MLOps and ML platform | Model-serving startup and worker capacity require measured residency and latency, not just mapped file sizes. |
| Generative AI and LLM engineering | Some runtimes use file-backed mappings for model weights; loading strategies and host/device transfer are runtime-specific. A mapped weight file does not prove that all weights occupy GPU memory. |
| Agentic AI engineering | Multiple workers and concurrent tasks can create changing memory demand; later lessons address resource bounds and failure diagnosis. |
| AI infrastructure, full-stack AI and solution architecture | Capacity decisions require scope-specific measurements, workload assumptions and explicit resource constraints rather than virtual-size estimates alone. |

Host RAM and GPU device memory are separate resource domains for many systems. GPU details are deferred to Module 16; no GPU hardware is required here. Module 10 expands file caching, persistence and I/O. Module 12 expands executable loading and language runtimes. Module 15 expands virtualization and resource boundaries. Module 17 expands performance measurement. Do not prematurely tune page replacement, swap, or model-serving infrastructure.

## 10. Common mistakes and how to correct them

| Misconception | Correct reasoning |
|---|---|
| Every page fault is a crash | A legal fault may be resolved and execution can continue. |
| A TLB miss is a page fault | A permitted resident lookup can resolve the miss without a residency fault. |
| Every first access reads storage | Demand-zero or cached backing may require no storage read. |
| Major/hard faults always mean swap | File-backed reads may also require I/O. |
| A large mapped file immediately uses its entire size in RAM | Its resident subset can be much smaller. |
| Nonresident in this process means the data cannot be anywhere in RAM | The underlying file data may be cached or mapped elsewhere. |
| Anonymous and private mean the same thing | They describe initial backing and modification semantics, respectively. |
| Private implies physically unique pages at all times | Unmodified private views may share backing under policy. |
| A genuinely forbidden write should cause COW | Only a logically permitted write under COW policy can be resolved that way. |
| Shared writes are always safe and durable | Synchronization, permission and persistence are separate obligations. |
| Touched pages are always resident forever | Reclaim and policy can change residency. |
| Faults/s tells us bytes/s of storage reads | Fault counts and actual I/O quantities are separate metrics. |
| Committed means immediately resident | Commitment and residency are different, with platform-specific definitions. |
| An invalid access proves there is not enough RAM | Legality and available backing must be evaluated separately. |

## 11. Practical exercises (paper only)

Use a notebook and optionally a calculator. Do not run programs that allocate or map memory, access real PTEs, deliberately fault, exhaust memory, drop caches, change paging settings or terminate processes. No commands, installations, privilege elevation, device access or live observations are needed. The lesson's experimental payload allocation, intentional swap activity and test-file size are all 0 B. The act of reading or writing learning notes is not a controlled allocation experiment.

Label each fixture MODEL/SAMPLE and your calculations CALC. Explain the assumptions, intermediate arithmetic, units, boundary conditions and one independent check. Use only fictional addresses and process aliases. Do not record private memory contents or actual addresses. An answer key is not proof of execution; use UNKNOWN for unavailable evidence. The module safety contract in [README.md](README.md) applies.

### 11.1 Exercises — attempt before reading the answers

**E01 — Access classifications (M).** Draw the five event paths from section 7.1 without consulting the table. For each, state the initial condition, whether a modeled fault occurs, whether a backing read is required, whether retry is authorized, and why. Include a genuine permission violation as the invalid example.

**E02 — Required demand-zero trace (M).** Reproduce the roadmap's four events in section 5.2. Calculate VPN, offset, initial status, resident page count and resident bytes after each step. Compute virtual extent, nonresident mapped bytes and resident fraction. Explain why no new page is needed at `0x30FF`, and why `0x3400` is outside the region.

**E03 — Different page touches (M).** In independent model E, a legal anonymous private R/W mapping covers VPNs `0x44`–`0x48` inclusive, initially nonresident. No reclaim, prefetch, sharing or additional mappings; each first permitted write gets an initialized frame. Assume sufficient resources. Trace W `0x4402`, W `0x44FE`, W `0x4600`, W `0x48FF`, R `0x4900`. For each event record VPN, offset, status and resident mapped bytes. The final event is an independently classified invalid access before potential teardown. Compute virtual extent and final percentage.

**E04 — Mapped file size (M).** In a separate 32-bit VA, aligned 4 KiB page model, a 16 MiB mapped regular file has two pages resident in the process. Calculate virtual pages, resident bytes in KiB, nonresident extent and resident percentage. What can you infer about how much backing data was read from storage? Now consider a separate aligned 6 MiB mapping with three resident pages; compute page counts and resident bytes.

**E05 — Two axes and permissions (M).** Classify: (a) private anonymous working buffer, (b) authorized shared anonymous IPC region, (c) private file view with allowed private writes, (d) shared file view with allowed shared writes. Explain whether "anonymous" determines sharing and whether "shared" establishes durability or makes concurrent writes safe. Explain why a true read-only mapping cannot be made writable merely by requesting a write.

**E06 — File offset (M).** In a separate 32-bit VA, 4 KiB model, an aligned read-only file view starts at VA `0x8000`, file offset `0x2000`, length 8 KiB. The second file page is already cached; neither page is mapped to a resident frame in this process. Read `0x9234`. Find the displacement, file offset and offset within the page. Under successful resolution, does the access require a backing read? How many bytes are newly resident in this mapping, and can we infer new system RAM allocation? Consider an attempted write at the same address separately.

**E07 — Fault counters (A; arithmetic M).** SAMPLE: minor and major counts of one unchanged process/scope are 250 and 20 at t=0, 370 and 26 at t=12 s. Compute deltas and rates. Explain what cannot be inferred from these values. If the second row came from a restarted process, what should you do?

**E08 — Commitment versus residency (A; arithmetic M).** In a fictional ordinary Windows private region, 32 MiB is reserved, 20 MiB within it is committed and 5 MiB within the committed part is resident. Calculate uncommitted reserved extent and committed nonresident extent. Explain why these numbers do not tell you the pagefile usage, and why the same interpretation cannot be applied directly to Linux `VmSize`.

**E09 — Handler workflow and failure boundaries (M).** Draw the original fault-handling workflow and add an explicit resource/backing failure branch for otherwise legal accesses. Distinguish a genuine permission error, a COW write that is logically allowed, and a legal file read with unavailable backing. Explain the difference between an exception and an application-requested system call at this conceptual level.

**E10 — Independent diagnostic reasoning (M).** SAMPLE: a service maps a dataset, has many accounted faults on startup, then stabilizes in response time. No memory-availability or paging-activity information is supplied. Does this prove a leak, swap thrashing or OOM? List the observations, two plausible explanations, the missing evidence and a safe next reasoning step. Do not invent a metric or suggest stressing the system.

### 11.2 Worked solutions

**E01.** A permitted resident read succeeds without a modeled fault; demand-zero first write faults but needs no backing read; cached-file first read with absent process mapping faults but needs no backing read; uncached-file first read requiring storage faults and reads backing; genuine permission violation faults and fails. Only the successful permitted branches authorize the requested access. Actual counter classifications are platform-dependent. Draw the arrows before reviewing section 3.

**E02.** The legal VPN set is `{0x30, 0x31, 0x32, 0x33}`. VPN/offset sequence: `30/01`, `30/FF`, `31/00`, `34/00` (all hexadecimal). Initial outcomes: NR, OK, NR, UNMAPPED. Resident bytes: 256, 256, 512, 512 at the final classification. Extent = `4×256=1024 B`; nonresident extent = `2×256=512 B`; fraction = `2/4=0.5=50%`. The last offset of a page is 255 and the next byte starts a new page. The `0x3400` endpoint is excluded. Refer to section 5.2 for full intermediate steps.

**E03.** `N = 0x48 − 0x44 + 1 = 5`, so extent is `5×256=1280 B=1.25 KiB`.

| Event | VPN | Offset | Initial outcome | Resident pages after classification/resolution | Resident bytes |
|---|---|---|---|---:|---:|
| W `0x4402` | `0x44` | `0x02` | NR | 1 | 256 |
| W `0x44FE` | `0x44` | `0xFE` | OK | 1 | 256 |
| W `0x4600` | `0x46` | `0x00` | NR | 2 | 512 |
| W `0x48FF` | `0x48` | `0xFF` | NR | 3 | 768 |
| R `0x4900` | `0x49` | `0x00` | UNMAPPED | 3 | 768 |

Final nonresident mapped bytes = `(5−3)×256=512 B`; resident percentage = `3/5×100=60%`. Check the distinct set `{0x44,0x46,0x48}` and excluded end `0x4900`. No PFNs are given, so there is no numerical PA to report.

**E04.** `16×1024/4=4096` pages; `2×4=8 KiB` resident; `4094×4096=16,769,024 B` nonresident; `2/4096×100=0.048828125%`. No conclusion about storage bytes read follows. For 6 MiB: `6×1024/4=1536` pages; `3×4=12 KiB` resident; `1533` pages nonresident. Check by multiplying the total pages by 4 KiB to reconstruct each extent.

**E05.** (a) anonymous/private; (b) anonymous/shared; (c) file-backed/private; (d) file-backed/shared. The axes are independent; synchronization and durability are separate from sharing, and permission applies even to a shared mapping. A logically private writable file view may use COW, unlike a true R-only view.

**E06.** `0x9234−0x8000=0x1234`; `0x2000+0x1234=0x3234`. Offset is `0x234` = 564 B in the second 4096 B page. Cached backing means no required storage read in the stated successful resolution. The process gains 4096 B of resident mapped extent; the underlying page was already cached, so this does not demonstrate a new payload frame allocation. The separate write is denied; a cached translation does not bypass permission.

**E07.** Minor delta `370−250=120`; major delta `26−20=6`. Rates `120/12=10 faults/s` and `6/12=0.5 faults/s`. Cannot infer bytes, file versus swap source, stall time, leak or pressure solely from these counts. Reject cross-identity subtraction and start a valid new interval with the same scope and identity.

**E08.** `32−20=12 MiB` reserved but uncommitted; `20−5=15 MiB` committed nonresident in the stated region. Commitment is a resource charge, not a measurement of pagefile contents. Linux virtual size measures a different property under different accounting policies.

**E09.** The kernel first evaluates logical legality; a true permission denial goes to failure. A logically legal COW write may be resolved with private backing, translation consistency and retry. A legal file access with unavailable backing may still fail; retry is authorized only after successful resolution. An exception is triggered by the relevant instruction/processor condition; a system call is an explicit request for a kernel service. Neither implies arbitrary privilege for the application.

**E10.** Observations: startup fault activity and later stable response, no supplied pressure evidence. Plausible explanations include demand loading of file-backed data and first-touch initialization of working buffers. Neither is established. Need comparable scope/time, fault categories, backing activity, available memory, workload, response times and resource limits. A safe next step is to request suitable supplied or authorized observations and compare them consistently, without inducing pressure. Do not assert a leak, OOM or thrashing.

## 12. Mastery and completion gate

The roadmap gate requires all five access classifications, the resident-size calculation, the two mapping axes and an explanation of why fault rate alone cannot diagnose pressure. Additionally demonstrate the complete workflow and safe evidence handling. Do not pass by averaging a correct arithmetic answer against an incorrect permission or safety decision.

Use the module's 0–2 mastery scale: 0 = cannot demonstrate or materially incorrect; 1 = incomplete, requires hints or cannot independently verify; 2 = independently correct with reasoning, assumptions and verification. The following checkpoints are required for lesson mastery.

| ID | Required independent evidence for score 2 |
|---|---|
| M01 | All five required event classifications correct, including required backing-store read, permitted retry and failure path |
| M02 | Roadmap E trace correct, including all VPNs/offsets, 256 B then 256 B then 512 B, excluded endpoint and 1024 B extent |
| M03 | Correct 16 MiB/4 KiB calculation and 8 KiB resident result; explains mapped extent versus process residency versus system cache |
| M04 | Both mapping axes and all four combinations explained; correct private/shared, synchronization, permission and durability distinctions |
| M05 | Draw handler path; distinguish legal COW, genuine permission denial, TLB miss and unresolved legal backing/resource failure |
| M06 | Explain why faults/s is not a pressure diagnosis, and distinguish Linux and Windows terminology at awareness depth |
| M07 | Complete paper exercises with assumptions, intermediate work, independent checks and no fabricated live or confidential evidence |

Pass only when every checkpoint scores 2 independently. Safety and evidence violations require remediation, not partial credit. Record date, result, explanation, annotated diagram, a hand-worked example, assumptions, units, boundary case, downstream use and an unresolved question in [learning-notes.md](learning-notes.md). Use the module's reference-ID convention in the notes register where appropriate (not a substitute for your explanation). Keep learner records honest and separate from this answer key.

### 12.1 Fresh closed-notes retest

Do not reuse the numerical answer from E02 as your test. Calculator allowed. In independent model E, legal anonymous private R/W pages `0x62`–`0x67` are initially nonresident. No aliases, reclaim, prefetch, other mappings or shared-zero optimization for writes. Resources are sufficient. Treat the final invalid event as a classification before teardown. TLB timing is not modeled.

Trace W `0x6200`, W `0x62FF`, W `0x6401`, W `0x6500`, W `0x6703`, R `0x6800`. Give VPN, offset, initial result and resident bytes. Compute mapped extent, final nonresident extent and resident percentage. Then independently classify these five separate events: permitted resident read, demand-zero first write, cached-file page with missing process mapping, uncached-file read requiring storage, prohibited store. Draw the fault-handler workflow including its failure branch. Explain the two mapping axes and why six observed major faults would not prove that the system has six swap-ins or is under memory pressure. Recompute the original 16 MiB example without notes as part of M03.

**Retest key — consult only after completing your work:**

| Access | VPN | Offset | Initial result | Resident bytes after classification/resolution |
|---|---|---|---|---:|
| W `0x6200` | `0x62` | `0x00` | NR | 256 |
| W `0x62FF` | `0x62` | `0xFF` | OK | 256 |
| W `0x6401` | `0x64` | `0x01` | NR | 512 |
| W `0x6500` | `0x65` | `0x00` | NR | 768 |
| W `0x6703` | `0x67` | `0x03` | NR | 1024 |
| R `0x6800` | `0x68` | `0x00` | UNMAPPED | 1024 |

`N=6`; extent `6×256=1536 B=1.5 KiB`; resident `4×256=1024 B=1 KiB`; nonresident `2×256=512 B`; resident fraction `4/6=2/3`, approximately 66.67%. The legal address range ends at `0x6800` exclusive. Fault classification: no/no; yes/no; yes/no; yes/yes; yes/no authorized backing read and no retry, respectively (fault/required backing-store read). The two axes, resource failure and genuine permission branches must be correct as in sections 3 and 6; major faults can involve file-backed I/O and do not alone prove pressure. The 16 MiB mapping has 4096 pages, two resident = 8 KiB. If any answer was memorized, construct another fixture with fresh VPNs and access order; independently verify against the stated rules.

### 12.2 Remediation and spaced recall

| Gap | Revisit | Demonstration before advancing |
|---|---|---|
| Confuses TLB miss with nonresident fault | Lesson 03 and §2 | Explain two permitted resident lookup paths and one legal NR path |
| Incorrect page counting/offset | §5 | Use new aligned region and quotient/remainder trace; verify distinct touched set |
| Fault means storage or crash | §3 and §7 | Classify five new scenarios with success/error and backing-read columns |
| Confuses anonymous/private or sharing/durability | §6 | Rebuild 2×2 matrix, give examples and explain synchronization |
| Assumes all legal faults succeed | §3 | Draw separate resource/backing error path and true permission denial |
| Fault rate interpreted as pressure | §7 | Analyze new supplied interval, specify missing evidence without claiming a cause |
| Unsafe or fabricated evidence | §11 and module README | Stop activity, redact/remove unsafe evidence, redo on paper, demonstrate correct safety rules |

Repeat failed competencies with fresh examples, without hints. Review from memory the next day and one week later. Time spent is not a mastery substitute. Do not run fault-producing code to demonstrate understanding.

## 13. Summary and next learning step

A page fault is a translation/protection-related exception, not automatically a failure. The OS determines whether the access is logically permitted and whether the required backing can be provided. Successful resolution may require a newly initialized frame, an existing cached page, retrieval from storage or a private copy; invalid or unresolvable accesses take an error path. Demand paging explains why a legal virtual extent need not be fully resident. Anonymous/file-backed and private/shared describe different properties, independently of permission and residency. Fault counts must be interpreted with platform, scope, workload and interval context.

After passing this lesson's independent mastery gate, proceed only when instructed to [05-stack-heap-code-and-data-segments-conceptual.md](05-stack-heap-code-and-data-segments-conceptual.md). That lesson applies the mapping and residency distinctions to process regions without assuming a universal stack/heap layout or programming language implementation.
