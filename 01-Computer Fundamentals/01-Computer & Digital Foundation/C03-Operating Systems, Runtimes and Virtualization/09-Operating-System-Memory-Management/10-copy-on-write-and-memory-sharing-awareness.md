# 10 — Copy-on-Write and Memory-Sharing Awareness

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C03-Operating Systems, Runtimes and Virtualization/`  
**Module:** `09-Operating-System-Memory-Management/`  
**Lesson:** `10-copy-on-write-and-memory-sharing-awareness.md`

[Module overview](README.md) · [Learning notes](learning-notes.md) · [Previous lesson](09-resident-memory-virtual-memory-and-page-cache.md) · [Next lesson](11-out-of-memory-failures-and-safe-diagnosis.md)

## 1. Introduction — why copy data before anyone changes it?

Imagine two independent workers beginning with identical information. Each must be able to edit its own information without changing the other's view. One possible solution is to give them two physical copies immediately. But suppose both spend most of their time reading that information. Much of the copying would be unnecessary.

A more economical approach is to let the workers initially use the same underlying storage, while giving each the logical guarantee that its permitted private modifications do not become the other's modifications. When a worker changes a shared part, the system separates that part as necessary. The other worker continues to see its own original version. This is the intuition behind **copy-on-write (COW)**.

In operating system memory management, the unit of sharing and copying is typically a page or another implementation-specific memory granularity, not an entire application object or process. COW is a memory-management optimization, not a new memory technology. It combines private-write semantics, address translation, memory protection, and deferred physical copying.

The crucial distinction is that a mapping can be logically private while its currently resident physical backing is shared. Physical sharing does not imply permission to change another process's private data. Likewise, a private mapping does not imply that every byte already has a unique physical copy.

COW matters when engineers design processes that start from a common state, load large datasets, use shared executable code, or operate multiple inference workers. Its initial savings may diminish when workers modify many pages. Understanding the mechanism helps avoid misleading claims about memory consumption, particularly when Resident Set Size (RSS) does not change even as physical duplication increases.

### 1.1 Prerequisites and readiness

| Prior knowledge | Required recall |
|---|---|
| Module 02 — Number Systems and Digital Data Representation | Binary units, powers of two, addition, division and set membership. |
| Module 05 — Memory Architecture and Hierarchy | RAM, physical storage, memory locality and memory bandwidth. |
| Module 08 — Operating Systems and Process Management | Parent and child processes, fork/exec awareness, process identity and IPC. |
| Lesson 02 | Separate virtual address spaces, permissions and intentionally shared memory. |
| Lesson 03 | Pages, frames, page-table entries, MMU, TLB and translation consistency. |
| Lesson 04 | Page faults, residency, anonymous/file-backed and private/shared mappings. |
| Lessons 05–06 | Memory regions, allocations, allocator retention and object lifetime. |
| Lesson 07 | Shared libraries, shared writable IPC and physical sharing. |
| Lessons 08–09 | Memory pressure, resident memory, RSS, PSS, USS and accounting scope. |

Entry check (closed notes):

1. Can two different virtual addresses refer to the same physical frame?
2. Does a private file mapping necessarily have unique physical backing immediately?
3. What is the difference between a TLB miss and a page fault?
4. What does an R/X permission mean in model E?
5. Two processes each map the same resident 4 KiB page once. What is their combined RSS, their individual PSS, and unique physical memory in the simplified model?
6. Why is a parent and child process different from two threads inside one process?

Check: yes; no; missing cached translation versus access-related exception requiring appropriate handling; readable and executable, not writable in model E; 8 KiB combined RSS, 2 KiB PSS each, 4 KiB unique; processes have separate address spaces whereas threads normally share their process address space. Revisit the corresponding earlier lesson if any explanation is incomplete. Delivery of a lesson does not establish learner mastery.

### 1.2 Learning objectives and depth

By the end, independently:

- Explain logical private-write behavior and initial physical page sharing in plain language.
- Draw the before-and-after mapping of a COW write, including the original frame, private copy, unchanged offset, permission checks and translation update.
- Explain why a logically permitted private write can trigger an exception, and distinguish this from a truly prohibited access.
- Trace first writes, repeat writes and writes by the other process to pages that are still shared.
- Calculate unique resident bytes, RSS, Proportional Set Size (PSS), and Unique Set Size (USS) under stated assumptions.
- Compare COW with genuinely shared writable memory, shared read-only library pages and independent allocation.
- Explain when COW savings shrink and why actual systems differ from paper models.
- Use evidence-based reasoning when interpreting multiprocess memory observations; do not deliberately generate memory pressure or inspect protected memory.

| Depth | Content |
|---|---|
| M — independently master | Private semantics, physical sharing, first-write sequence, permission distinction, mapping updates, distinct-write accounting, RSS/PSS/USS, comparison with shared writable IPC. |
| A — awareness | Linux `fork`, private file mappings, process-start alternatives, possible exclusive-page reuse, page-size effects, metadata and first-write costs. |
| D — deferred | Kernel fault-handler implementation, hardware PTE bit encodings, TLB shootdown protocols, memory deduplication, COW filesystems, language-specific worker implementation, production memory tuning. |

This is an OS memory-management lesson. Hardware cache design belongs to Module 05; actual runtime programming and accelerator memory optimization belong to later modules. No programming language or process creation command is required.

## 2. Logical independence versus physical sharing

### 2.1 Four layers of reasoning

Use these four layers, carried forward from the previous lessons:

| Layer | Question |
|---|---|
| Application | What value does each worker believe it owns? |
| Logical mapping | Is reading/writing allowed, and should writes be private or shared? |
| Physical backing | Which resident frame holds the bytes now? |
| Accounting | Which mappings count the frame, and how should its cost be attributed? |

A worker can own a logically private buffer even when another worker maps the same physical bytes. The mapping and protection mechanism must preserve the private behavior. The system can change the backing without changing the virtual address used by the application.

For example, suppose A and B both start with a value of 10. If their data is logically private and A writes 11, B must not start reading 11 merely because their pages initially shared a frame. If instead they deliberately map a common writable IPC object, B can observe 11 through that mapping with the appropriate synchronization. The initial physical arrangement can look similar; the semantic contract is different.

### 2.2 Eager copying compared with COW

An eager strategy copies the relevant data before any later write. COW postpones copying until a change requires separation. If no relevant write occurs, no private data copy is required for those shared pages during the modeled interval. If almost all pages are modified independently, the final physical consumption can approach eager copying, while the timing of the work differs.

```text
MODEL — two processes, two pages, all pages resident

Eager copies from the beginning:
A page 0 -> F0          B page 0 -> F2
A page 1 -> F1          B page 1 -> F3
4 physical frames, 4 logical page mappings

COW before any write:
A page 0 --+--> F0 <--+-- B page 0
A page 1 --+--> F1 <--+-- B page 1
2 physical frames, 4 logical page mappings

COW after B changes page 1:
A page 0 ------> F0 <---- B page 0
A page 1 ------> F1      B page 1 ------> F2
3 physical frames, 4 logical page mappings
```

The diagram deliberately counts only the stated pages. It does not include executable images, page tables, kernel objects, stack growth, allocator metadata or any other application memory.

### 2.3 What COW does not mean

COW does not make a process a thread, merge separate address spaces, create a general interprocess communication channel, or guarantee that all application objects stay shared. It does not automatically detect identical arbitrary data from unrelated allocations; advanced deduplication is a separate mechanism. It does not mean that writing to an arbitrary read-only mapping is allowed. It also does not describe persistence or disk snapshot semantics in this lesson.

## 3. How copy-on-write works internally

### 3.1 Original conceptual workflow

```text
Before: A private logical page 0 ─┐
        B private logical page 0 ─┴─ shared frame F (initial content X)
A writes → exception / COW handling as needed → allocate/copy F' → update A mapping
After:  A page 0 ─→ F' (modified X')
        B page 0 ─→ F  (unchanged X)
```

Here `X` is the original page content and `X'` represents the page after A's modification. `F` and `F'` are symbolic physical frame identities. They are not actual hardware addresses. A frame copy preserves the bytes not changed by the write. B's mapping continues to select the original content.

### 3.2 The permission distinction that makes COW possible

A private mapping can be logically writable while the hardware's current page-table permissions temporarily prevent a direct write. The operating system arranges this protection so an attempted write invokes the relevant exception-handling path rather than silently changing the shared physical bytes. In this lesson, logical permission refers to the mapping's intended rights; effective permission refers to what an ordinary processor access can do with the current translation before any OS resolution.

| Situation | Logical permission | Current effective write | Outcome of a write attempt |
|---|---|---|---|
| Writable, private, still-shared COW page | R/W | Temporarily blocked for COW | OS can resolve by separating backing as needed and retrying. |
| Writable, private, already exclusive page with writable translation | R/W | Allowed | Direct write; no additional copy for this reason. |
| Truly read-only mapping | R only | Blocked | Denied; no COW permission is invented. |
| Read/execute code mapping in model E | R/X | Blocked | Denied in the model. |
| Authorized shared writable mapping | R/W | Allowed if resident and translation permits | Updates the shared object; coordinate visibility with other participants. |

A real OS may temporarily restrict a write for other reasons too. Not every protection fault is COW. The handler needs to consult the appropriate mapping and backing metadata. The table is a teaching classification, not a description of every hardware fault code.

### 3.3 First-write sequence

1. A user-mode instruction attempts a write using a virtual address.
2. The memory management unit (MMU) resolves the current translation and checks the effective permission. A still-shared COW page is temporarily not directly writable in the conceptual mechanism.
3. The processor reports an access-related exception. The OS inspects the mapping to determine whether a private write is logically authorized and whether COW resolution applies.
4. When a separate copy is required, the OS obtains suitable backing and copies the original page contents. The handler may need to obtain original contents if not resident; this lesson's main numerical models assume they are resident.
5. It changes the writing mapping to refer to the new private frame with appropriate permissions. It must ensure stale translations cannot be used inconsistently. The other mapping keeps its old contents.
6. The permitted instruction is retried after successful resolution. The write changes the selected bytes in the private page.
7. A later ordinary write to that already-exclusive writable page need not repeat the COW copy.

```text
Write request in A
        |
        v
Effective translation allows write? -- yes --> ordinary write
        |
        no / relevant access exception
        v
Kernel checks logical mapping and cause
        |-- genuinely forbidden / unmapped --> report failure as appropriate
        |-- permitted COW write --> need separate backing?
        |                          |-- yes --> obtain and copy backing
        |                          |-- no, eligible --> reuse exclusive backing
        |                          v
        |                   update mapping/permissions
        |                   ensure translation consistency
        |                   retry instruction if resolved
        `-- other legitimate fault --> applicable resolution or failure
```

The flow assumes a resolvable, ordinary memory operation. Allocation, backing-store or resource-limit failures can prevent completion. COW is not a guarantee that memory will be available when a later write needs additional backing. Lesson 11 develops failure classification and safe diagnosis.

### 3.4 MMU, page table and TLB responsibilities

Recall that the page table records translation and protection information, while the TLB caches translations and related attributes. The OS determines whether a logically writable private mapping currently needs COW protection. Hardware enforces effective permissions. The OS, not an ordinary user instruction, resolves the exception and establishes an authorized new mapping when appropriate.

After A's backing changes from F to F', the virtual page number can remain unchanged; only the physical mapping and relevant metadata change. The byte offset within the page remains the same. Cached translations that no longer represent the valid mapping or permission must be made consistent before they can be used. The architecture-specific mechanism is deferred.

A TLB hit cannot override a write restriction. A TLB miss can be resolved normally using an existing allowed translation and need not cause copying. A COW fault can be resolved without a storage read when the original page is resident and resources permit. It is not automatically a major fault or an indication of harmful memory pressure.

### 3.5 Copy granularity and repeat writes

The usual beginner misconception is that modifying one byte creates one extra byte of physical memory. In a simple base-page model, the relevant unit is the page. Copying a 4 KiB page may be necessary even when only one byte changes. A second change to a byte on the same now-private writable page does not require another private copy just because it is another write.

The other process can also write. If it still maps a page shared with the first process, a separation is required under our two-process model. If it already has the original page to itself, the OS may be able to make that page writable without copying it. Exclusive-page reuse depends on whether the original backing can safely be changed; for instance, an underlying file page for a private file mapping must not be treated as a freely modifiable private anonymous page simply because only one process currently maps it.

Do not infer a universal copying granularity from the examples. Real systems may use different base sizes, larger mappings, page splitting, shared zero pages, or other optimizations. Those choices affect the actual copied bytes and fault timing.

## 4. Relationship with process creation and memory mapping

### 4.1 Parent and child processes

Module 08 introduced `fork` as a process-creation mechanism on Unix-like systems. In Linux, the child receives a separate address space and initially inherits the relevant private contents using COW. The parent and child need not initially have separate physical copies of every resident private page. Where private pages remain shared, later modifications preserve independence. Inherited intentionally shared mappings remain shared according to their mapping semantics. Not every mapping is necessarily inherited, and page-table structures and process-management metadata still require resources.

```text
MODEL — conceptual process creation
Parent A before creation:  private pages [0][1][2]
                                |  |  |
                                F0 F1 F2

After creation:
Parent A mappings ------------> F0 F1 F2
Child  B mappings ------------> F0 F1 F2
Separate logical address spaces, common initial resident backing

After B writes page 1:
A ----------------------------> F0 F1 F2
B ----------------------------> F0 F3 F2
```

The child is not simply a second thread in A. It has its own process identity and address-space state. In contrast, threads within a process normally share its mappings and may see changes to the same heap objects subject to synchronization and language rules. COW is not a substitute for thread synchronization.

### 4.2 Not all workers use fork

Windows process creation differs from Linux `fork`. Runtimes can use fresh-process startup (often called spawn), fork, or other methods depending on platform, runtime version and configuration. A freshly started process may load its own objects. It may still share some read-only file-backed pages, but it does not automatically inherit an arbitrary parent's resident private data as COW pages.

Even within a fork-based architecture, later execution may change the address space (for example, loading a new program image). Worker initialization may allocate new objects or modify many inherited pages. For this reason, the phrase “workers use the same model” is insufficient evidence that the model's host pages are physically shared.

### 4.3 Private file mappings

A file-backed private mapping can initially refer to cached pages associated with a file. A logically permitted modification is private to the writing mapping rather than a shared update to the file. This may create private anonymous backing for the changed portion. The file's original bytes are not overwritten by that private mapped write.

```text
File-backed private mapping (MODEL)
File page X -> cached frame F
                    ^       ^
                    |       |
                  A VA     B VA

A modifies a byte through private writable mapping:
A VA -> private frame F' (modified X')
B VA -> cached frame F   (original X)
File -> original contents, as far as this private write is concerned
```

This example assumes the file is not independently modified during the activity. A private mapping is not a universal immutable snapshot of a changing file; visibility of external file changes can depend on the platform/interface. File consistency and persistence protocols belong to Module 10 of the stage (`10-Filesystems-Files-and-Data-Formats/`).

### 4.4 Compare four common mechanisms

| Mechanism | Initial physical backing | What a permitted write means | Typical reason to use |
|---|---|---|---|
| Shared read-only library code | May be common resident file pages | Ordinary write prohibited for genuinely R/X code | Reuse executable instructions. |
| Shared writable IPC mapping | Common backing for participants | Shared update, with synchronization | Communication or common state. |
| Private COW mapping | May be common until separation | Modification remains private to the writer | Avoid eager duplication. |
| Independent private allocation | Separate backing when independently materialized in the simple model | Modification belongs to that allocation | Independent writable state. |

Independent allocation does not necessarily become resident immediately, and real systems can use shared zero pages or other optimizations. The table describes semantics, not a claim that every allocation starts with a new physical frame. COW can coexist with shared libraries and explicit shared IPC in a single process. A process-wide label such as “shared” does not replace a per-mapping analysis.

## 5. Model E — small address-translation exercise

### 5.1 Common contract

The established educational model E remains unchanged: byte addresses; 16-bit virtual addresses from `0x0000` to `0xFFFF`; 15-bit physical addresses from `0x0000` to `0x7FFF`; 32 KiB modeled physical RAM; 256 B (`2^8`) base pages and frames; 256 VPNs and 128 PFNs. A virtual page number (VPN) identifies a virtual page; a physical frame number (PFN) identifies its physical backing. Offset is the byte position within a page. The MMU and TLB are abstracted. Unspecified VPNs are unmapped. No huge pages, ASLR, within-process aliases or kernel mappings are modeled.

For one-byte user-mode accesses, with `V` the virtual address and `P` the page size:

- `VPN = floor(V / P)` (integer quotient).
- `offset = V mod P` (remainder).
- `PA = PFN × P + offset`, only when the current access is permitted and resident.
- `0 ≤ offset < P`; reconstruct `V = VPN × P + offset`; require `0 ≤ PA ≤ 0x7FFF`.

Model E reports no usable physical address for a denied, nonresident or unmapped access at that step. For this lesson's COW extension, a logically permitted write that encounters temporary write protection has no completed PA for the store until resolution and retry. This is not a change to the E permission rule: a COW-specific teaching flag is explicitly supplied, and no hardware bit encoding is assumed. Read/write/execute permissions are denoted R/W/X. TLB entries are keyed by process identity plus VPN, and changed translations must be invalidated before reuse.

### 5.2 Initial mapping fixture (MODEL, independent of other exercises)

All specified pages are resident. Initially TLB is empty; assume no eviction of TLB entries. A and B each map one private writable COW page and one shared read/execute code page; B additionally maps a private writable page. No other mappings are counted. Frame `0x30` is free and available for the COW handler. Symbolic contents of shared private page: byte at offset `0x34` is 10 (decimal). All other bytes are irrelevant to the exercise.

| Process | VPN | PFN | Logical permission | Effective permission before first write | Mapping |
|---|---|---|---|---|---|
| A | 0x12 | 0x05 | R/W | R | Private COW |
| B | 0x12 | 0x05 | R/W | R | Private COW |
| A | 0x40 | 0x20 | R/X | R/X | Shared code |
| B | 0x50 | 0x20 | R/X | R/X | Shared code |
| B | 0x22 | 0x09 | R/W | R/W | Exclusive private |

Steps:

1. A reads `0x1234`. VPN `0x12`, offset `0x34`, PFN `0x05`. PA = `0x0534` = `5 × 256 + 52 = 1332`. Value is 10.
2. B reads `0x1234`. Its distinct process mapping also gives PFN `0x05`, so PA and value match A's at this instant. Both reads miss in the initially empty context-specific TLB and can install readable translations.
3. A writes decimal 11 at `0x1234`. Its cached translation is not effectively writable. The attempted store does not complete. The teaching handler recognizes the authorized private COW write, copies all 256 B from frame `0x05` into free frame `0x30`, changes A's VPN `0x12` to PFN `0x30` with R/W effective permission, and invalidates A's old translation. B's backing remains `0x05`; for this trace its cached R permission is left unchanged.
4. A retries. PA = `0x3034` = `48 × 256 + 52 = 12340`. The store of 11 completes. A has a new permitted translation; the unchanged offset is `0x34`.
5. B reads its `0x1234` again. Its PA remains `0x0534`, and value remains 10. A's private write has not changed B's logical value.
6. A writes 12 at the same VA again. The same private frame is writable; no new frame is added by this action.
7. A attempts to write `0x4001`. The code mapping is genuinely R/X, not logically writable COW. Reject this request. No completed PA for the store. No new frame.

| Stage | A's VPN 0x12 backing | B's VPN 0x12 backing | Byte in A | Byte in B |
|---|---|---|---:|---:|
| Initially | 0x05 | 0x05 | 10 | 10 |
| A's first write resolved | 0x30 | 0x05 | 11 | 10 |
| A's repeated write | 0x30 | 0x05 | 12 | 10 |

The relevant private COW page pair changes from one physical frame (256 B) to two (512 B). The original five mappings count three distinct frames initially (`0x05`, `0x20`, `0x09`) and four after separation. Their total RSS in the model stays `5 × 256 = 1280 B`. Initially unique residency = `3 × 256 = 768 B`; after = `4 × 256 = 1024 B`. A's RSS is 512 B, B's is 768 B throughout. PSS initially A = 256 B and B = 512 B; after A = 384 B and B = 640 B. USS initially A = 0 B and B = 256 B; after A = 256 B and B = 512 B. The still-shared code page remains shared, so the change is not equivalent to making all pages private.

Verify by drawing a separate row for every resident physical frame, listing its mapping owners and allocating its byte count proportionally. Do not inspect actual page tables or memory contents to reproduce this trace.

## 6. Mathematical foundations — resident page accounting

The remaining examples use a separate **4 KiB-page accounting model C**, not model E. A 4 KiB page has 4096 B. The models cannot be combined into a single physical memory pool. The choice of 4 KiB is an educational assumption, not a universal hardware specification.

### 6.1 Assumptions and variables

For the basic two-process model:

- A and B each map the same `N` logical pages once, with private COW semantics, and all are initially resident.
- `P` is the page size in bytes (or in KiB when explicitly calculating in KiB).
- `D` is the number of distinct original page indices whose sharing has been broken by a permitted write while still shared; `0 ≤ D ≤ N`.
- Both processes remain alive, all mappings remain resident and no extra allocations or aliases occur.
- Each separation creates exactly one additional frame, and the other process retains the original as its own backing. A later write to either already-separated backing creates no extra frame in this model, even if a permission transition is needed.
- Ignore page-table overhead, kernel metadata, shared zero pages, other processes, backing-file cache copies, page eviction, compression and alternate optimizations. This is a two-process anonymous private-page model, not a complete model of file-backed COW.

Use a set of indices, not a count of write instructions. If the write list is `[0, 0, 4, 5]`, the set is `{0, 4, 5}`, whose size is 3. Writes to the same already-separated page do not keep increasing this count.

### 6.2 Derive the formulas

Initially there are `N` shared frames. For each distinct separated page, one frame becomes two. Thus:

- Remaining shared frames = `N − D`.
- Private frames of A = `D`; private frames of B = `D`.
- Unique resident frames = `(N − D) + D + D = N + D`.
- Unique resident bytes = `(N + D) × P`.
- Additional physical bytes since initial sharing = `D × P`.
- RSS of each process = `N × P` (all N mapped pages remain resident).
- Summed RSS = `2 × N × P`.
- USS of each process = `D × P` (uniquely mapped resident bytes in this model).
- PSS of each process = `D × P + (N − D) × P / 2 = (N + D) × P / 2`.

PSS apportions each physical page's resident bytes among the counted mappings. Our examples have exactly one mapping per participating process; therefore the denominator is also the number of sharing processes. In real tools, aliasing and other accounting conventions matter. USS here is an ideal unique-resident measure, not a promise of exact recoverable RAM on process exit.

### 6.3 Independent verification identities

Check these identities in every two-process exercise:

1. `remaining shared + private A = N` and `remaining shared + private B = N`.
2. `unique frames = remaining shared + private A + private B`.
3. `PSS_A + PSS_B = unique resident bytes` (complete population and model assumptions only).
4. `summed RSS − unique bytes = (N − D) × P` (double-counted shared bytes).
5. `USS_A + USS_B = 2 × D × P`.
6. At `D = 0`, unique bytes = `N × P`; at `D = N`, unique bytes = `2 × N × P` and RSS = PSS = USS for each process.

The initial saving relative to two independently resident copies is `N × P`. Remaining saving after D separations is `(N − D) × P`. This saving applies to the counted region only, not the host's total physical memory or every aspect of process creation.

## 7. Worked examples

### 7.1 Roadmap example: twelve pages and three child writes

MODEL C: `N = 12`, `P = 4 KiB`, child B starts with all 12 pages shared with parent A. Both remain alive; no extra mappings, evictions or metadata. Use zero-based indices 0–11.

**Initial state:** `12 × 4 = 48 KiB` unique. A and B each count 48 KiB RSS, so summed RSS = 96 KiB. Each PSS = `48 / 2 = 24 KiB`; each USS = 0 KiB.

**B writes three distinct pages**, for example indices 1, 4 and 8. After separation, `D = 3`. Shared pages = `12 − 3 = 9`, or `9 × 4 = 36 KiB`. Each process now has `3 × 4 = 12 KiB` private resident bytes. Unique pages = `9 + 3 + 3 = 15`; unique bytes = `15 × 4 = 60 KiB`. A and B each still have RSS 48 KiB. Each PSS = `12 + 36/2 = 30 KiB`; each USS = 12 KiB.

**A writes a different still-shared page**, e.g. 6. `D = 4`. Shared = 8 pages = 32 KiB. Private each = 4 pages = 16 KiB. Unique = 16 pages = 64 KiB. PSS each = `16 + 32/2 = 32 KiB`. Repeat B's write to page 4: no new physical copy in this model.

| State | D | Shared frames | Private frames A/B (each) | Unique KiB | RSS A/B (each KiB) | PSS A/B (each KiB) | USS A/B (each KiB) |
|---|---:|---:|---:|---:|---:|---:|---:|
| Just before child creation (A only) | — | 0 | A: 12; B: absent | 48 | A: 48; B: — | A: 48; B: — | A: 48; B: — |
| Just after sharing | 0 | 12 | 0 | 48 | 48 | 24 | 0 |
| B writes 1, 4, 8 | 3 | 9 | 3 | 60 | 48 | 30 | 12 |
| A writes 6 | 4 | 8 | 4 | 64 | 48 | 32 | 16 |
| B writes 4 again | 4 | 8 | 4 | 64 | 48 | 32 | 16 |

Verify each PSS pair sums to unique memory. Notice that B's first three writes increase both processes' PSS even though A wrote nothing. Both have lost some sharing, so both account for a larger proportion of their original logical contents. Neither process's RSS changes in the fully resident model.

### 7.2 What if the child exits?

Continue the last row of the preceding example. If B exits, there are no external references to these anonymous pages, and A retains all 12 mapped pages resident, then the counted population now consists only of A. The four physical frames exclusively mapped by B are no longer needed for these mappings; the eight formerly shared frames still back A. Unique mapped resident bytes of the remaining population = `12 × 4 = 48 KiB`. A's RSS = PSS = USS = 48 KiB in the simplified model. The difference from 64 KiB is 16 KiB.

This is a statement about the model's remaining resident mapped frames. It does not imply that the real system's free-memory counter must rise by exactly 16 KiB at that instant. Other references, retained backing, kernel structures, allocator behavior and concurrent work can change the observed effect. Never terminate a real process to test this example.

### 7.3 Roadmap practice: repeated writes do not create repeated copies

Eight pages, 4 KiB per page. Two processes initially share all eight pages with private-write semantics. B writes indices `0, 0, 4, 5`. The set of distinct separated indices is `{0, 4, 5}` so D = 3, not 4. Unique pages = `8 + 3 = 11`; unique resident bytes = 44 KiB. Shared pages = 5 = 20 KiB. Each RSS = `8 × 4 = 32 KiB`; each USS = `3 × 4 = 12 KiB`; each PSS = `12 + 20/2 = 22 KiB`. Summed RSS = 64 KiB; summed PSS = 44 KiB.

If the region is instead explicitly shared writable IPC, the writes update shared backing in this model, with synchronization as needed. Unique remains `8 × 4 = 32 KiB`; each RSS = 32 KiB; each PSS = 16 KiB; each USS = 0 KiB. B's modified contents may become visible to A under the shared protocol. That is not equivalent behavior to COW.

### 7.4 Boundary case: zero, partial and complete separation

For two processes each mapping 16 pages of 4 KiB, total logical resident size per process is 64 KiB. Compare the eager two-copy baseline of 128 KiB unique with the COW model.

| D | Distinct fraction | Unique KiB | Saving against eager copying (KiB) | PSS each (KiB) | USS each (KiB) |
|---:|---:|---:|---:|---:|---:|
| 0 | 0% | 64 | 64 | 32 | 0 |
| 4 | 25% | 80 | 48 | 40 | 16 |
| 8 | 50% | 96 | 32 | 48 | 32 |
| 12 | 75% | 112 | 16 | 56 | 48 |
| 16 | 100% | 128 | 0 | 64 | 64 |

The RSS of each process remains 64 KiB at every stage. Initial savings do not guarantee permanent savings. A small number of scattered writes can affect many pages; a large number of repeated writes to one page can affect only one page in this model.

### 7.5 Three processes — account for actual frame owners

The two-process formula `N + D` must not be blindly generalized. Consider A, B and C, each mapping the same two anonymous pages (4 KiB each) initially. All mappings remain resident. B writes page 0, then C writes page 0, then A writes page 0. A is already the exclusive holder of the original page-0 frame after the first two separations, so the last write needs no extra frame under our assumed exclusive-backing rule. No changes to page 1.

| Frame at final state | Owners | Size (KiB) | Per-owner proportional share (KiB) |
|---|---|---:|---:|
| Original page 0 | A | 4 | 4 |
| B's private copy of page 0 | B | 4 | 4 |
| C's private copy of page 0 | C | 4 | 4 |
| Original page 1 | A, B, C | 4 | 4/3 |

Unique residency = `4 × 4 = 16 KiB`. Each RSS = 8 KiB, summed RSS = 24 KiB. Each USS = 4 KiB. Each PSS = `4 + 4/3 = 16/3 KiB`, approximately 5.333 KiB. Use exact fractions until the final display. Summing rounded numbers can produce a rounding discrepancy; sum exact PSS = 16 KiB.

If only B and C appear in a dashboard, their summed PSS is `32/3 KiB`, not the unique resident bytes represented by their mapped frames (three distinct frames, 12 KiB). A's contribution to page 1 is not represented in that subset. Always identify the population and backing before using a proportional ledger.

### 7.6 Page-size awareness: same write count, different granularity

Separate hypothetical configurations, not model E or a claim about a particular OS: both have a shared resident 64 KiB private region, and one byte at offset 0 is written by B. Configuration S uses 4 KiB pages; configuration L uses 16 KiB pages. Assume precisely one full base-page copy, no split or other optimization, and both processes remain resident.

- S: initial 16 shared pages; one separation adds 4 KiB. Unique becomes 68 KiB.
- L: initial 4 shared pages; one separation adds 16 KiB. Unique becomes 80 KiB.

The modified byte count is one in each case. The modeled copy size differs. Page-size choices have other benefits and costs, including translation coverage and possible fragmentation; this illustration is not a recommendation to change the system's page size.

## 8. Engineering applications and trade-offs

### 8.1 Why pre-fork workers may benefit

A server may initialize a substantial read-mostly state before creating workers by a compatible fork-based mechanism. If the relevant resident private pages remain shared, initial duplication is reduced. However, ordinary worker behavior can write to data or runtime metadata. New requests allocate buffers. Reference-management or other runtime housekeeping may alter pages even when the application describes a structure as logically read-only. This is a possible implementation effect, not a claim that every runtime or object causes such writes.

File-backed read-only model weights may be physically shareable through the OS page cache independently of fork. A worker using a fresh process may share some file pages while separately allocating tensors or other state. It is necessary to distinguish mapping method, residency, and runtime allocation behavior before estimating cost.

### 8.2 Illustrative worker budget (SAMPLE/MODEL)

Consider a hypothetical two-worker host-side region of 256 MiB, initially resident and COW-shared, using 4 KiB pages. Both workers map the entire region once. Each also has 64 MiB of separate resident private request buffers. Assume these buffers never overlap and the counted region excludes all other memory.

At startup: unique = `256 + 2 × 64 = 384 MiB`; RSS each = `256 + 64 = 320 MiB`; PSS each = `128 + 64 = 192 MiB`; USS each = 64 MiB.

If private writes separate 25% of the original common region, then `0.25 × 256 = 64 MiB` of extra backing is required. Unique becomes 448 MiB; the remaining shared region is 192 MiB; private portion per worker is `64 + 64 = 128 MiB`; RSS each stays 320 MiB; PSS each becomes `128 + 192/2 = 224 MiB`; USS each becomes 128 MiB. The eager two-independent-copy baseline, with the same request buffers, is `2 × 256 + 2 × 64 = 640 MiB`.

With no overhead modeled, remaining saving is `640 − 448 = 192 MiB`. This is not a production capacity recommendation. Actual deployment capacity must include process and OS metadata, file caches, application/runtime allocations, device memory as a separate domain when applicable, workload peaks, concurrency, memory limits and adequate headroom. A write that triggers COW can encounter memory pressure or failure. A budget based solely on startup residency can underestimate later demand.

### 8.3 Trade-offs and downstream relevance

| Dimension | Potential advantage | Limitation or cost |
|---|---|---|
| Startup | Avoid copying eligible data before needed | Process creation still needs metadata and other work. |
| Physical capacity | Share unchanged resident pages | Distinct writes gradually reduce savings. |
| Performance | Avoid unnecessary initial memory-copy work | First-write exceptions, copying and translation updates may add latency and bandwidth demand. |
| Isolation | Private writes preserve independent logical state | Only correct mapping/protection rules enforce this; not a universal security boundary. |
| Observability | RSS may remain stable during separation | PSS/USS and scope are needed to reason about duplication; real counters have limitations. |
| Reliability | Defer use of some physical capacity | Future writes may face resource limits, pressure or failure. |

- **Software engineering and backend:** understand worker startup and private mutable state; later study runtime-specific process and allocation APIs.
- **Data engineering:** understand why preloaded data may stay shared or become duplicated as transformations modify it; later study batching and multiprocessing implementation.
- **DevOps, SRE and platform engineering:** interpret worker memory trends with consistent identity and scope; later study authorized capacity instrumentation and resource controls.
- **Machine learning, deep learning and MLOps:** reason about CPU-side datasets, model weights, preprocessing workers and serving replicas; later learn framework-specific allocation and accelerator memory.
- **Generative AI and agentic AI:** understand host-side worker state, request buffers and service isolation; COW does not automatically share attention caches, GPU allocations, agent state or model tensors.
- **AI infrastructure and solution architecture:** include changing shared/private residency in capacity and cost estimates, and validate reliability against representative workloads in a future authorized environment.

### 8.4 Evidence-led diagnosis, not inference from one number

Suppose a supplied dashboard shows two workers with constant RSS but increasing PSS. This can be consistent with previously shared pages becoming privately accounted. It is not proof of COW: another process unmapping shared data, a changing sharing population, a different metric definition or sampling conditions can also change PSS. Record identity, scope, timing, workload and exact measurement definitions. Look for supporting mapping-level aggregate evidence only through authorized methods in later modules; do not inspect raw mappings or memory here.

If worker memory grows, distinguish additional allocations, changing residency, COW separation, cached data and retained objects. Lesson 06 explains why a high or rising RSS alone does not prove a memory leak. Lesson 08 explains why occupancy alone does not prove pressure. Lesson 11 will classify failure scope and safe mitigation.

## 9. Common mistakes and misconceptions

| Mistake | Correction |
|---|---|
| Fork immediately duplicates all physical RAM. | Linux commonly shares eligible private pages initially via COW; metadata and exceptions still cost resources. |
| Private mapping always has physically unique pages. | Logical private semantics and current backing ownership are different. |
| COW means every write copies the entire process. | Relevant backing granularity matters; only affected shared pages need separation under the model. |
| Four writes always require four copies. | Count distinct still-shared pages, not writes; repeat writes can use existing private backing. |
| A temporarily read-only COW PTE means the logical write is forbidden. | A logically permitted private write may be resolved by the OS; a genuinely forbidden write remains denied. |
| Every page fault is a disk read. | A resident COW page can be copied in RAM without reading storage. |
| A TLB hit bypasses COW protection. | Effective permissions still apply. |
| COW necessarily increases RSS. | Fully resident page mappings may remain the same size even while unique physical frames increase. |
| Summed RSS gives actual physical memory. | Shared pages are counted repeatedly; use a defined complete-population ledger. |
| Summed PSS of selected processes always equals their unique frames. | Other sharing participants, rounding and tool-specific accounting may invalidate this equality. |
| Shared writable IPC uses private writes. | Shared updates follow the shared mapping's semantics and synchronization protocol. |
| COW guarantees successful later allocation. | Resource constraints can prevent resolution. |
| All workers or all model weights are shared automatically. | Process start mode, backing, runtime allocations, page residency and workload determine actual behavior. |
| COW is the same as a filesystem snapshot or deduplication. | This lesson is about OS virtual-memory mapping semantics, not storage internals. |

## 10. Practical learning — safe paper-only activities

### 10.1 Safety and evidence requirements

Use paper, a calculator, or an existing notes editor only. No process creation, allocation workload, memory pressure experiment, memory dump, protected memory access, page-table inspection, pagemap inspection, cache dropping, swap changes, privilege escalation, system tuning, or termination of other processes is required or permitted for these activities. No installations, command-line programming or GPU access. Test payload allocation = 0 B; intentional swap activity = 0; test-file size = 0. Ordinary editor/OS overhead is not controlled by those numbers. If the device is unstable, discontinue activity and use paper.

Mark your drawings and fixtures `MODEL`, the supplied scenario `SAMPLE`, and your arithmetic `CALC`. Explanatory claims are `THEORY`; anything not established is `UNKNOWN`. Do not label the provided numbers as `LIVE`. Use only synthetic addresses and anonymous process labels A, B, C. No real PIDs, actual virtual addresses, command-line arguments, memory contents, private file paths or confidential data should appear in your evidence. Record model assumptions, units, result, independent check and limitation in `learning-notes.md`.

Work the following ten exercises without reading the solutions first. For every accounting task, draw the original shared frames and write a distinct-index set or frame-owner table. Show intermediate calculations, not merely the final number.

### 10.2 Exercises

**E1 — Private versus physical.** Draw A and B initially reading the same anonymous resident page containing value 7. A writes 9 through a logically writable COW mapping. Draw the mapping after the write and specify what B reads. Repeat the prediction for explicitly shared writable IPC after correct synchronization.

**E2 — Permission and exception classification.** Classify five one-byte writes: (a) authorized private still-shared COW page, effective R; (b) genuinely R/X code page; (c) already-exclusive writable private page; (d) authorized resident shared writable buffer; (e) unmapped address. For each, specify whether a copy is needed in the simple model, whether the write may complete, and what evidence would be needed for a real fault to be diagnosed.

**E3 — Model E address trace.** New fixture: both A and B map VPN `0x24` to PFN `0x0A`, logical R/W, effective R, private COW. All resident. TLB initially empty. Free PFN `0x17` available. Both read VA `0x24F0`; A writes to that address; the handler copies into `0x17` and updates A's mapping; B reads again. Give VPN, offset, initial PA for both, A's new PA after retry, B's unchanged PA, and unique bytes before/after. Explain why the initial attempted write has no completed store PA.

**E4 — Distinct write ledger.** In model C, `N = 10`, `P = 4 KiB`. B writes pages 1, 3, 3, 7; then A writes 5 and 1. Calculate the distinct separation set, remaining shared pages, private bytes each, unique bytes, RSS/PSS/USS each and summed RSS. Explain why A's write to 1 is not a new separation.

**E5 — Mandatory practice repeat.** Use 8 pages of 4 KiB, B writes `0, 0, 4, 5`. Compute all resident metrics for COW and contrast with ordinary shared writable IPC, including visibility semantics.

**E6 — Three participants.** A, B and C initially share four resident anonymous private COW pages, each 4 KiB. B writes page 0, C writes page 0, C writes page 2; no other writes. Draw owners of every final frame and calculate unique, RSS, PSS and USS of each process. Use exact fractions.

**E7 — Page granularity.** A 128 KiB region is initially shared by two processes. Compare base pages of 4 KiB and 16 KiB, each with one full-page copy after one distinct byte is changed. Calculate page counts, new unique bytes and additional bytes. Explain why this is not a page-size tuning recommendation.

**E8 — Exit and scope.** Two processes share 9 pages, 4 KiB each, and B has separated 2 pages. Both are fully resident. B exits normally in the hypothetical scenario; all B-only frames become unnecessary, no other references remain and A's pages remain resident. Calculate unique mapped residency before and after, plus A's PSS/USS before and after. Explain why the real available-memory change need not match.

**E9 — Capacity comparison.** Two workers share a fully resident 192 MiB private COW region and each owns another 32 MiB of unrelated private resident buffers. After 50% of the common region separates, compute unique resident memory, per-worker RSS/PSS/USS, and the remaining saving relative to eager duplication. State three omitted capacity factors.

**E10 — Evidence reasoning.** A supplied two-worker snapshot shows RSS constant at 120 MiB each, PSS increasing from 70 to 100 MiB each, and USS increasing from 20 to 80 MiB each. Assume initially and finally each maps exactly one common region once and the rest uniquely, all resident, no external sharers or other changes. (a) Infer common and unique amounts at each point. (b) Check accounting. (c) Explain why the arithmetic is consistent with COW-like separation but cannot establish the cause on a real system. (d) Provide a safe next-evidence request, not a system modification.

## 11. Worked solutions and verification methods

### E1 — Logical private state

Before A's write, both mappings select F, containing 7. The permitted private write separates A's mapping into F' containing 9; B's mapping still selects F containing 7. Draw arrows from each process before and after, label the logical rights and identify the two physical frames. With shared writable IPC, the mapping continues to select the common frame, and B can observe 9 after the appropriate synchronized handoff. Do not confuse the timing of visibility with disk persistence.

### E2 — Permissions and resolution

| Case | Result in stipulated model | Additional COW copy? |
|---|---|---|
| a | Initially blocked; OS may resolve permitted COW and retry successfully | Yes, one page if still shared and backing available. |
| b | Genuinely prohibited write | No. |
| c | Ordinary permitted write | No. |
| d | Ordinary shared write; use synchronization | No. |
| e | Unmapped access denied | No. |

In a real incident, identify the authorized mapping semantics, permission and residency state, fault category, applicable resource limits, and matching error information. A protection exception alone does not establish COW. Do not collect protected memory or perform a forbidden write to test the answer.

### E3 — Model E trace

`0x24F0 = 36 × 256 + 240 = 9456`. Therefore VPN = `0x24` (36), offset = `0xF0` (240). Initial PFN = `0x0A` (10); initial PA for both = `10 × 256 + 240 = 2800 = 0x0AF0`. After the handler updates A's mapping to PFN `0x17` (23), its retried store uses `23 × 256 + 240 = 6128 = 0x17F0`. B's subsequent read still uses `0x0AF0`.

The first store encounters effective write protection. The logical mapping permits COW resolution, but there is no completed physical store address until the handler establishes the permitted translation and the instruction retries. The affected cached translation must be made consistent with the new mapping. Initial unique = 256 B; after = 512 B. Each RSS remains 256 B. Verify that `0xF0` is unchanged and the physical addresses fit model E.

### E4 — Distinct writes

B's sequence breaks sharing for `{1, 3, 7}`; A's write to 5 adds another separated index. A already exclusively maps the original backing of page 1 in this model, so its write to 1 adds no copy. Final D = 4; shared frames = 6; private frames = 4 each. Unique = `(6 + 4 + 4) × 4 = 56 KiB`. Each RSS = `10 × 4 = 40 KiB`; USS = `4 × 4 = 16 KiB`; PSS = `16 + 6 × 4/2 = 28 KiB`. Sum RSS = 80 KiB, sum PSS = 56 KiB. Cross-check 80 − 56 = 24 KiB = shared resident bytes.

### E5 — Roadmap practice

`{0, 4, 5}` has three distinct elements. Each COW process has 8 pages = 32 KiB RSS, 3 private pages = 12 KiB USS, 5 remaining common pages = 20 KiB shared. Unique = 11 pages = 44 KiB; PSS each = `12 + 20/2 = 22 KiB`. For shared writable IPC: unique = 32 KiB, RSS each = 32 KiB, PSS each = 16 KiB, USS each = 0. COW preserves private modifications; IPC permits shared visibility according to synchronization and mapping rules.

### E6 — Three participants

| Logical page | Physical frame owners after writes | Number of frames |
|---|---|---:|
| 0 | A; B; C (each separate) | 3 |
| 1 | A/B/C (one common frame) | 1 |
| 2 | A/B (original); C (copy) | 2 |
| 3 | A/B/C (one common frame) | 1 |

Seven frames remain, so unique = 28 KiB. All three RSS values = 16 KiB (sum 48 KiB). A and B each have one exclusive page and one page shared with two owners plus two pages shared with three owners. Each USS = 4 KiB; each PSS = `4 + 4/2 + 2 × 4/3 = 26/3 KiB`. C has two private pages and two shared with three owners. USS = 8 KiB; PSS = `8 + 2 × 4/3 = 32/3 KiB`. Sum PSS = `(26 + 26 + 32)/3 = 28 KiB`. The write to page 0 by C is a new separation even though B previously wrote that logical index; two sharers of the original still existed. In general, count newly created frames and their owner sets, not just distinct indices across arbitrary populations.

### E7 — Page size

4 KiB configuration: `128/4 = 32` pages; one extra frame gives 132 KiB unique and 4 KiB added. 16 KiB configuration: `128/16 = 8` pages; one extra frame gives 144 KiB unique and 16 KiB added. Both change one byte in the scenario; the copy granularity differs. The figures assume full-page copying with no splitting or other optimization. They do not determine optimal page size or justify modifying any real configuration.

### E8 — Exit and scope

Before exit D = 2, shared pages = 7. Unique = `(9 + 2) × 4 = 44 KiB`; A's PSS = `2 × 4 + 7 × 4/2 = 22 KiB`; USS = 8 KiB. After exit, remaining A has nine resident exclusive pages, so unique mapped residency = 36 KiB; A PSS = USS = RSS = 36 KiB. The modeled difference is 8 KiB. System availability may change differently because of concurrent work, overhead, reclaim policies or retained references in an actual system. This is a hypothetical exit only.

### E9 — Worker budget

The separation adds `0.5 × 192 = 96 MiB` of physical backing. Remaining shared = 96 MiB; private per worker = `96 + 32 = 128 MiB`. Unique = `96 + 2 × 128 = 352 MiB`; each RSS = `192 + 32 = 224 MiB`; each PSS = `128 + 96/2 = 176 MiB`; USS = 128 MiB. Eager baseline = `2 × 192 + 2 × 32 = 448 MiB`; saving = 96 MiB. Omitted factors include OS/process metadata, other allocations and peak request concurrency, cache and reclaim behavior, runtime-dependent residency, resource limits and headroom, among others. The sample is not a host-sizing prescription.

### E10 — Evidence reasoning

Initial per-worker unique/private bytes = 20 MiB; shared common region = `120 − 20 = 100 MiB`; PSS = `20 + 100/2 = 70 MiB`. Unique total = `2 × 20 + 100 = 140 MiB`. Later per-worker private = 80 MiB; common region = `120 − 80 = 40 MiB`; PSS = `80 + 40/2 = 100 MiB`. Unique total = `2 × 80 + 40 = 200 MiB`. The 60 MiB increase is consistent with 60 MiB of initial common backing separating into two copies under the stipulated model. Summed RSS stays 240 MiB; summed PSS rises from 140 to 200 MiB. A real dashboard alone cannot prove the cause, because assumptions about mappings, residency, population and stable metric definitions may be false. Ask for anonymized time-aligned workload and authorized aggregate sharing/ownership evidence with same process identity and metric definition; compare alternatives such as additional allocations, an external sharer's exit, changing residency or counter semantics. Use supplied data if such evidence is unavailable.

## 12. Mastery verification and fresh retest

### 12.1 Independent lesson gate

Use closed notes; a calculator is permitted. A correct answer must include the relevant model and assumptions, intermediate calculations or a correctly labelled diagram, and a concise explanation. Do not use the worked solutions as your own evidence.

| ID | Required independent competency | Pass evidence |
|---|---|---|
| M1 | Logical permission versus effective permission | Explain why a logically permitted private COW write can fault and why a genuinely forbidden write remains denied. |
| M2 | First-write mechanism | Draw initial and final frame ownership, copy as needed, mapping update, translation consistency and permitted retry; identify unchanged offset. |
| M3 | Distinct-write calculation | Correctly count writes that break sharing, including repeated writes and writes to already-exclusive pages. |
| M4 | Accounting | Calculate remaining shared frames, unique bytes, RSS, PSS and USS under the model; independently verify via a frame ledger. |
| M5 | Semantic comparison | Distinguish COW, explicit shared writable IPC, read-only shared code and independently materialized allocations. |
| M6 | Engineering reasoning | Explain reduced startup duplication, later first-write costs and resource failure possibility; distinguish hypothetical model from real measurement. |
| M7 | Evidence and safety | Explain why an RSS or PSS trend alone cannot prove COW; complete evidence labels and safe constraints without accessing actual memory. |

Score each competency on the established 0–2 scale: 0 = cannot demonstrate or serious misconception; 1 = partial or requires hints; 2 = correct independently with reasoning and verification. Every M1–M7 must be 2, all core mathematical distinctions and permission classifications correct, and safety/evidence requirements satisfied. An average passing score does not replace a failed core competency. If a gap remains, revisit the corresponding section and use a fresh equivalent problem before advancing.

### 12.2 Fresh assessment fixture (not the practice questions)

**T1 — Permission workflow:** In model E, A and B both have VPN `0x31` mapped to PFN `0x12`, logically R/W, effectively R while private COW. A stores a byte at VA `0x31C8`. Free PFN `0x45` is available for A's new page. Both pages initially resident. TLB initially empty. (i) Explain the fault and required resolution; (ii) calculate the initial readable PA and retried store PA; (iii) identify B's readable PA after A's write. A separate VPN `0x32` is truly R/X; explain the outcome of a write to it. Draw before and after and label logical and effective permissions. Do not fabricate real PTE bits.

**T2 — Two-process ledger:** 14 pages of 4 KiB initially shared privately by A/B. B writes `2, 2, 6, 9`; A then writes `6, 10, 11`. Both remain alive and resident. Give the distinct separation set, unique, RSS, PSS, USS each, remaining saving against eager copies. Explain A's write to 6. Recompute from physical ownership rather than using only the final formula.

**T3 — Explicit sharing comparison:** Same initial 14-page region, but with an intentionally shared writable mapping rather than COW. Under the same no-eviction/no-additional-allocation model, calculate unique, PSS, USS and RSS each after the same writes. Describe shared visibility and necessary synchronization. Contrast both with a genuinely read-only shared code mapping.

**T4 — Three-owner ledger:** A, B and C each map three anonymous COW pages (4 KiB each), initially fully shared. A writes page 0, B writes page 0, C writes page 1. All still resident. C then writes page 0, of which it already holds the original exclusively; assume safe exclusive-backing reuse. List final owners, unique and each RSS/PSS/USS. Check exact fractional arithmetic.

**T5 — Diagnostic reasoning:** A model-serving team says memory has doubled because summed worker RSS doubled immediately after creating a second worker. Explain why this is insufficient evidence. Name at least three necessary conditions or metrics for a reliable physical memory estimate, distinguish a host RAM budget from accelerator memory, and explain why deliberately writing to all pages or creating more workers is not a suitable learner test. State a safe plan to compare supplied data under consistent scope and representative workload assumptions.

### 12.3 Fresh assessment answer key — inspect only after attempt

**T1:** `0x31C8 = 49 × 256 + 200`; VPN `0x31`, offset `0xC8`. Initial read PA `0x12C8 = 18 × 256 + 200 = 4808`. Attempted store cannot complete on the temporarily read-only translation; OS checks the private-write contract, copies into PFN `0x45`, updates A's mapping, ensures translation consistency and retries. New PA `0x45C8 = 69 × 256 + 200 = 17864`; B retains `0x12C8`. The genuinely R/X mapping denies the write without COW resolution. Both physical addresses fit the 15-bit range. The copied page is 256 B, not 4 KiB.

**T2:** Distinct separation set `{2, 6, 9, 10, 11}`, D = 5. A already holds the original page 6 exclusively after B's separation and does not need another copy in the model. Shared 9 frames; private 5 frames each; unique 19 frames = 76 KiB. RSS each = 56 KiB, summed RSS = 112 KiB. USS each = 20 KiB; PSS each = `20 + 9 × 4/2 = 38 KiB`; sum PSS = 76 KiB. Saving versus eager duplication = `112 − 76 = 36 KiB`.

**T3:** Unique = 56 KiB; RSS each 56 KiB, PSS each 28 KiB, USS each 0; no extra private copy follows from ordinary shared writes. Visibility requires suitable coordination, and visibility is not durability. A genuinely R/X code page does not authorize the store in the first place.

**T4:** Page 0: three exclusive frames A/B/C. Page 1: common A/B frame and C's exclusive copy. Page 2: common A/B/C frame. Total 6 frames = 24 KiB. Each RSS = 12 KiB. A and B each USS = 4 KiB and PSS = `4 + 2 + 4/3 = 22/3 KiB`. C USS = 8 KiB and PSS = `8 + 4/3 = 28/3 KiB`. Sum PSS = `(22 + 22 + 28)/3 = 24 KiB`. C's final write to page 0 does not require a new copy under the exclusive-backing assumption.

**T5:** Summed RSS counts common resident pages in each participating process and is not an exclusive physical-memory measurement. Need consistent process population and lifetime, known resident/private/shared or proportional accounting and definitions, actual workload and sampling interval, mapping/startup method, other OS memory or resource-scope constraints, and evidence of additional allocations if applicable. PSS may assist attribution but does not cover every byte of the host's RAM and may be approximate. Accelerator allocation is a distinct accounting domain; unified-memory configurations need later analysis. Use supplied anonymized before/after evidence, same scope and workloads, record limitations, compare alternative explanations, and propose later authorized representative validation rather than generating memory pressure or copying all pages on the learner's machine.

### 12.4 Remediation and learner record

In [learning notes](learning-notes.md), document this exact filename, date, focused study time, a plain-language explanation, diagram, one fully worked calculation, independent frame-owner verification, a repeat-write boundary case, downstream use, unresolved question, evidence labels and relevant source-register section. Record your actual M1–M7 scores, mistake and correction, and a fresh independent retest result. Use the roadmap's R05, R06 and R11 register entries for further reading where needed; record access status rather than assuming a source was read. Revisit the lesson the following day and again after one week; solve new-number problems rather than reciting the key. Study time is not mastery evidence.

If you confused shared writable semantics with COW, return to Sections 2–4 and redraw the same write under both contracts. If you counted repeated writes twice, rebuild a physical-frame-owner ledger and trace each step. If RSS, PSS and USS were mixed, revisit Lesson 09 and derive each metric from the same set of resident frames. If you inferred a real root cause from a synthetic dashboard, restate observations, alternatives and missing evidence. If any safety or privacy rule was violated, stop live activity, use the supplied paper route, and re-establish the safety contract before progressing.

## 13. Summary and downstream handoff

Copy-on-write is an optimization for preserving independent logical modifications while sharing eligible physical backing initially. The operating system and hardware cooperate through translation and protection so the first relevant write can trigger separation. Not every fault is a COW fault; not every COW resolution requires storage I/O; not every write creates another frame. In a fully resident two-process anonymous model, each new separated original page adds one physical page while RSS can remain unchanged. PSS and USS help explain the changing ownership attribution. In multi-process or real file-backed scenarios, examine actual frame ownership and tool accounting instead of assuming the simple formula remains valid.

Retain the independently checked mapping diagram, distinct-write ledger and the comparison with explicit shared writable IPC. These will support later interpretation of memory failures, worker capacity and workload constraints. No live experiment is required. Proceed to `11-out-of-memory-failures-and-safe-diagnosis.md` only after the lesson gate is independently satisfied and the next file is explicitly scheduled.
