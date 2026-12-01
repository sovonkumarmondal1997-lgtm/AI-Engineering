# 06 — Allocation, Deallocation and Object Lifetime Intuition

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C03-Operating Systems, Runtimes and Virtualization/`  
**Module:** `09-Operating-System-Memory-Management/`  
**Lesson:** `06-allocation-deallocation-and-object-lifetime-intuition.md`

[Module overview](README.md) · [Learning notes](learning-notes.md) · [Previous lesson](05-stack-heap-code-and-data-segments-conceptual.md) · [Next lesson](07-shared-libraries-and-shared-memory-mappings.md)

## 1. Introduction: why applications need memory management

Imagine a service that receives a document, temporarily stores its contents, extracts information and returns a result. When a second document arrives, the service needs another working area. It would be wasteful to keep allocating new space forever while never reusing storage that is no longer needed. But releasing the first document must not accidentally destroy information another part of the service still needs.

**Allocation** makes storage available for a particular use. **Deallocation** releases an allocation according to the applicable ownership rules. An **object** is a logical entity in a program, such as a document record, a number or a collection. Its **lifetime** is the period during which that particular object exists according to the program's language or runtime rules. The period during which it is actually useful to the application can end earlier than its lifetime.

The central problem is to manage these lifetimes correctly while using finite memory efficiently. An application does not ordinarily choose the physical RAM frames that hold its dynamically allocated data. A runtime or allocator manages storage within the process's virtual address space, while the operating system (OS) and processor manage mappings, protection and residency.

A common observation is that an application releases a large object, yet its reported memory usage stays approximately the same. This can be normal: the allocator may retain a reusable block. Conversely, an allocation request can succeed before all of its pages have become resident. Neither event alone tells you whether an application is leaking memory or whether its future workload will fit.

### 1.1 Prerequisites and readiness

| Prerequisite | Required recall |
|---|---|
| Module 02 — Number Systems and Digital Data Representation | Bytes, KiB, MiB, powers of two, addition, subtraction and percentages |
| Module 05 — Memory Architecture and Hierarchy | RAM versus CPU caches and storage |
| Module 08 — Operating Systems and Process Management | Processes, threads, resource ownership and shared process resources |
| Lesson 02 | Process isolation and read/write/execute permissions |
| Lesson 03 | Pages, frames and page-size arithmetic |
| Lesson 04 | Mapped extent, demand paging, legal nonresident access and commitment awareness |
| Lesson 05 | Heap/allocator arenas, thread stacks, mapped regions and conceptual process layout |

Entry check (closed notes): (1) How many bytes are in 1 MiB? (2) Can a legal mapped page be nonresident? (3) Do threads ordinarily share their process's heap? (4) Does a 12 MiB virtual region prove 12 MiB of RAM use? (5) In a 4 KiB page, how many bytes are present as addressable positions?

Answers: (1) 1,048,576; (2) yes; (3) yes, subject to synchronization and object access rules; (4) no; (5) 4096. Review the relevant earlier material if any answer is unclear. Delivery of preceding files does not establish your mastery.

### 1.2 Learning objectives

By the end of this lesson, independently:

- Explain allocation, use, deallocation, reuse and ownership in plain language.
- Distinguish an object, the allocator block storing it, the enclosing virtual mapping and resident physical pages.
- Draw the allocation and release lifecycle and explain why not every allocation invokes the OS.
- Balance a simplified allocator ledger at every step and distinguish logical live bytes, reusable capacity, mapped extent and resident bytes.
- Explain manual and automatic memory management at awareness depth, including CPython reference counting and cycle collection.
- Recognize leaks, intentional retention, dangling references, use-after-free and allocation failure without claiming a cause from insufficient evidence.
- Identify a safe, evidence-based next diagnostic step for a supplied scenario.

### 1.3 Scope and depth

| Depth | Content |
|---|---|
| M — Independently master | Allocation, use, release, reuse, object/allocator/residency distinctions, retention, leaks, dangling-reference and use-after-free intuition, allocation failure, ledger calculations |
| A — Awareness | Manual allocation/free, automatic management, reference counting, cycle collection, CPython example, fragmentation, reservation and commitment |
| D — Defer implementation | Pointer operations, allocator APIs and implementation, garbage-collector algorithms, heap profiling, leak detection tools, operating-system tuning, production incident remediation |

This is not a C or Python programming lesson. No API calls, program execution or deliberate memory allocation are required. Lesson 07 will develop shared mappings, Lesson 09 will develop memory metrics, Lesson 10 will explain copy-on-write, and Lesson 11 will develop safe OOM (out-of-memory) diagnosis. Do not substitute those later topics for the current learning objectives.

## 2. Four layers that must not be confused

Imagine four different records describing the same document in memory. The first describes its meaning to the application, the second describes a storage block, the third describes virtual addresses, and the fourth describes physical residency. Each answers a different question.

| Layer | Meaning | Question it answers |
|---|---|---|
| Application object | Logical identity, value and useful purpose | Is this document still needed? |
| Allocator block | Storage unit assigned by an allocator | Is this block in use or reusable? |
| Virtual memory mapping | Address-space region with backing and access rules | Is this virtual range mapped and accessible? |
| Resident physical frame | Physical memory holding a page at a given time | Is the page currently in RAM? |

```text
APPLICATION:       object A (document)     object B (index)
                         |                       |
ALLOCATOR:          [in-use block A]       [in-use block B] [free block]
                    \_______________________ arena __________________/
                                      |
OS:                     virtual mapping containing the arena
                                      |
                           page-by-page translation
                                      |
PHYSICAL:           resident frame(s) where required; other pages may
                    be nonresident, depending on the stated conditions
```

This is conceptual, not a one-to-one mapping from objects to frames. Objects can share a page, span multiple pages or be represented by several allocations. One object may reference another object's data. Allocator metadata, alignment and unused block space add overhead. Some language-level values may never require a separately allocated heap block. A runtime may also move an object's representation while preserving its language-level identity. These details are implementation-dependent.

An **allocator** is a component that tracks storage and assigns suitable blocks when requested. An **arena** here means a region of storage managed by an allocator; actual allocator terminology and arena structure vary. A **pool** is a collection of reusable resources or blocks intended to reduce repeated acquisition work. Neither an arena nor a pool necessarily corresponds to one contiguous physical region.

Ownership is the responsibility or authority to use, retain, transfer and release a resource according to the program's rules. A **reference** is a way of referring to an object; it need not be a raw hardware address. A reference alone does not always imply ownership: some references merely borrow access, while others keep an object alive under runtime rules. Threads sharing an address space still need a correct ownership and synchronization protocol. Memory isolation between processes is not an object-lifetime mechanism within a process.

## 3. How allocation, use and release work

### 3.1 The lifecycle

The following roadmap diagram shows the typical conceptual sequence. The steps describe possible outcomes, not a guarantee of one OS call or one page fault for every object.

```text
Application asks for object → runtime/allocator chooses block
          → obtains OS mapping if needed → access makes pages resident as needed
          → object no longer needed / ownership released
          → block becomes reusable inside allocator
          → optional mapping release or page reclamation later
```

The release-to-reuse transition assumes the object has actually been destroyed or its block released under the relevant rules. Simply deciding that an object is no longer useful does not automatically destroy it. Automatic collection can be deferred. The allocator may already possess suitable mapped storage, and the necessary pages may already be resident. In those cases neither creating a mapping nor a page fault is required for that allocation.

### 3.2 Allocation decision flow

1. The application needs storage for a value or buffer. A runtime may translate that need into a request for one or more blocks.
2. The allocator determines the required size, possibly including alignment and internal bookkeeping.
3. If suitable reusable storage exists, it can assign a block from that storage without asking the kernel for more address space.
4. Otherwise, it may acquire or extend a virtual memory region under OS policies, or report failure. Existing gaps, resource limits and allocation policies can constrain the request.
5. When the application accesses a legally mapped nonresident page, the fault-handling mechanisms studied in Lesson 04 may supply backing and allow execution to continue. Access to an already resident, permitted page can proceed normally.
6. The application or runtime initializes and uses the object. Raw storage obtained from a general allocator should not be assumed initialized, even when newly supplied anonymous pages are zero-filled by the OS.

```text
Request for storage
       |
Suitable reusable block? ---- yes ---> assign block
       | no                                 |
Can acquire suitable mapping?               |
       | yes                    permitted access / initialize
       +-------------------------------> use storage
       | no
       +---> report failure under applicable API/runtime rules
```

The allocator's choices are not CPU translation decisions. When an application later reads or writes a byte, the MMU translates the virtual address and checks page permissions as in Lesson 03. Allocation also does not make every byte of an enclosing page belong to the object. Several allocations can coexist on a writable page.

### 3.3 Deallocation and reuse

Suppose A's owner finishes processing a document and correctly releases its allocation. The allocator may mark A's block free, perhaps combine it with neighboring free blocks, and reuse it for C. A's former bytes may still be in memory before reuse. This does not permit the old owner to access them. Correct programs respect allocation boundaries and lifetime, not merely the presence of a readable or writable page.

A runtime may later return a whole mapping to the OS, or discard eligible physical backing while retaining a virtual mapping. The OS may also reclaim eligible resident pages according to its own policies. These paths differ: one can reduce the mapped extent, another can leave the virtual extent unchanged while reducing residency. An allocator cannot discard a physical page merely because one object on it is released if other live data or required metadata still occupies it.

```text
Before release:  | A in use | B in use | free |
After release:   |   free   | B in use | free |
After reuse:     | C in use | B in use | free |  (illustrative layout only)

At each step: virtual mapping may stay in place.
Resident frames may stay in RAM until separately reclaimed or released.
```

The drawing is qualitative: the positions and sizes of the blocks are not prescribed by it. The numerical ledgers later in this lesson state their own placement assumptions.

### 3.4 Three distinct lifetimes, four separate quantities

- **Object lifetime:** when a particular logical object exists. Its useful lifetime can be shorter; for example, a completed request may be unintentionally kept in a collection.
- **Allocator ownership interval:** when a block is assigned to a client versus available to the allocator for reuse. A block can outlive an individual object.
- **Physical residency interval:** when a mapped page has physical backing in RAM. A page can become resident, be reclaimed and later become resident again while the logical object remains valid.

The virtual mapping has its own lifetime too: establishing, retaining or releasing that range is an OS-level operation or policy outcome. These events need not coincide. Keep separate records for object lifetime, allocator status, mapping status and residency.

## 4. Manual and automatic memory management (awareness)

### 4.1 Manual management

In a manual-management environment, the program is responsible for releasing dynamically allocated storage at the proper time, using the matching rules of the allocation interface. A C-style allocate/free interface is a familiar example. We will not use pointer syntax or execute these interfaces in this module.

The application must know who owns the storage and whether anyone is still using it. A conceptual successful sequence is:

```text
allocate storage for A -> owner uses A -> last authorized use ends
                        -> owner releases storage -> no further access to A
```

If ownership is transferred, the original owner must respect the transfer contract. A temporary borrower must finish before the underlying storage is released, unless a different safe lifetime guarantee exists. Manual management enables deliberate lifetime control, but errors such as missing releases, double releases and premature releases can be serious.

Manual allocation and object construction are distinct concepts in languages that separate them. Freeing raw storage does not inherently run arbitrary application cleanup; the language and API determine how object destruction and storage release must occur.

### 4.2 Automatic management and garbage collection

A managed runtime can decide when storage is eligible for recovery. **Garbage collection (GC)** refers to automatic recovery of memory associated with objects the runtime determines are no longer needed under its collection rules, typically involving reachability. A **reachable** object is one that can still be reached through relevant live references from the runtime's roots (for example, active execution state or long-lived application state). An object can be reachable but no longer useful to the business task. The collector does not generally know the application's business intent.

One mechanism is **reference counting**: the runtime tracks references relevant to object lifetime and can identify many objects whose reference count becomes zero. Another is discovering unreachable groups of objects. Some runtimes use tracing collectors, some use reference counting with cycle detection, and others use different combinations. Timing, movement, pause behavior and storage reuse vary.

### 4.3 CPython example — conceptual only

CPython is an implementation of Python. It uses reference counting combined with a mechanism for collecting reference cycles. Other Python implementations can differ; do not infer a universal timing guarantee from CPython. The following is a simplified teaching graph, not actual reference-count output.

```text
Initial: name A -----> document O <----- name B
Remove A:              document O <----- name B
Remove B:              document O       (no remaining modeled roots)
```

Under the assumptions that A and B are the only strong references, the first removal leaves O reachable through B. Removing the second makes O unreachable in this graph. This is not proof that exactly those two references exist in a real program. Runtime internals, caches, debuggers, active calls and other containers can affect reachability or finalization. Do not assume immediate destruction or immediate RAM release.

A **cycle** occurs when references form a loop:

```text
External root ---> X ---> Y
                   ^     |
                   +-----+
```

If the external root disappears and no other root reaches X or Y, the group can be unreachable even though the objects still reference each other. Simple reference counting alone may not recover the group. A cycle-collection mechanism can identify eligible unreachable cycles subject to its rules. A reachable cycle is not garbage merely because it contains a loop. Collection timing and finalization are not guaranteed by this diagram.

### 4.4 External resources need explicit lifecycle control

Objects may represent open files, network connections or other resources. Their memory is not the only thing that matters. A runtime might defer collection; therefore, design the application's resource lifecycle so external resources are explicitly released according to the relevant API or language construct. Later programming modules will teach those constructs. No file or connection is opened in this lesson.

| Aspect | Manual management | Automatic management |
|---|---|---|
| Release responsibility | Program follows explicit lifetime and allocation rules | Runtime reclaims eligible objects; program still manages meaningful references |
| Timing | Can be deliberately controlled, subject to implementation and contract | Depends on collection and finalization policies |
| Common risk | Premature free or missed free | Unwanted reachable objects and delayed collection |
| Allocator retention | Possible | Possible |
| External resource cleanup | Must follow explicit contract | Still must follow explicit contract |

Neither approach guarantees leak-free software or a decrease in process RSS when an object is destroyed.

## 5. Mathematical models and notation

### 5.1 Units and evidence

`B` means byte; `1 KiB = 1024 B`; `1 MiB = 1024 KiB = 1,048,576 B`; `1 GiB = 1024 MiB`. MiB is binary, not decimal MB. Do all arithmetic in consistent units. A percentage is a ratio multiplied by 100, not an absolute memory amount.

Use the module's labels: THEORY for mechanisms; MODEL for assumed architecture or allocator rules; CALC for your arithmetic; SAMPLE for invented cases; LIVE only for actual authorized observations; UNKNOWN for unavailable or unverified fields. All data and diagrams below are MODEL/SAMPLE, and their derived values are CALC. There are no LIVE measurements in this lesson.

### 5.2 Model E and the distinct MiB arena model

The shared module model E uses 16-bit byte-addressed virtual addresses, 15-bit physical addresses, 256 B pages/frames, 64 KiB theoretical virtual coverage and 32 KiB modeled RAM. It cannot contain an 8 MiB arena. Retain E for tiny page-level reasoning only.

The roadmap's 8 MiB and 12 MiB examples use a **separate educational allocator model**, not E. In that model an arena is a fixed-size mapped region; initially every byte of the arena belongs to a resident page. Ignore allocator metadata, padding, sharing, all other process memory and automatic reclamation. Assume each request can be satisfied by a suitably sized free block unless otherwise stated. All example placements are hypothetical. Actual OSs and allocators need not satisfy these assumptions.

Let:

| Symbol | Meaning |
|---|---|
| A | Total current allocator-managed arena extent, in bytes or MiB |
| L | Sum of assigned live payload sizes in the idealized model |
| F | Reusable capacity within the arena |
| V | Current mapped virtual extent for this arena |
| R | Currently resident bytes of this arena (not the whole process) |
| q | Size of one requested or released block |

In the overhead-free fixed-arena model:

```text
A = L + F
F = A - L

successful allocation from existing free space:
L_new = L_old + q
F_new = F_old - q

successful release to the allocator:
L_new = L_old - q
F_new = F_old + q
```

These equations assume an allocation or release has actually succeeded and ownership is correct. A negative free capacity is not a valid ledger state. `q <= F` is necessary for a request that must fit inside existing capacity but not sufficient if free space is fragmented. In this simplified model, `A = V`; `R = A` only under full-residency assumptions. Never add `R` to `L` or `F` as if they were disjoint physical resources: they describe different layers of the same arena.

In a more general bookkeeping exercise, the disjoint arena categories might be live payload, assigned padding, allocator metadata and reusable block bytes. If those categories exhaust the arena and do not overlap, their sum equals A. Real allocators can use different classifications; do not blindly apply this formula to a monitoring tool's fields.

### 5.3 Worked example 1 — the roadmap's 8 MiB arena

Assumptions: all 8 MiB are resident, no other memory, no reclaim during the initial sequence, no metadata, no aliases or shared pages; requests fit a usable contiguous free block. A, B and C are object names, distinct from the arena variable A in Section 5.2. Use the following illustrative placement to make reuse feasible (each letter represents 1 MiB):

```text
After object A = 3 MiB and B = 2 MiB are assigned:
| A A A | F F F | B B |
After release of A:
| F F F F F F | B B |
After allocating C = 4 MiB from the free run:
| C C C C | F F | B B |
```

Step 1: Live = 3 + 2 = 5 MiB. Reusable = 8 - 5 = 3 MiB.

Step 2: Release object A. Live = 5 - 3 = 2 MiB. Reusable = 3 + 3 = 6 MiB. Mapped and resident arena remain 8 MiB under the assumptions.

Step 3: Allocate C of 4 MiB from that free capacity. Live = 2 + 4 = 6 MiB. Reusable = 6 - 4 = 2 MiB. Mapped and resident arena remain 8 MiB.

| State | Live (MiB) | Reusable (MiB) | Arena mapped (MiB) | Arena resident (MiB) |
|---|---:|---:|---:|---:|
| Empty arena, fully resident | 0 | 8 | 8 | 8 |
| Objects A and B assigned | 5 | 3 | 8 | 8 |
| A released | 2 | 6 | 8 | 8 |
| C assigned | 6 | 2 | 8 | 8 |

Independent check: 0+8, 5+3, 2+6 and 6+2 each equal 8. In bytes, the final live amount is 6 × 1,048,576 = 6,291,456 B; reusable capacity is 2,097,152 B; the sum is 8,388,608 B. The final live fraction is 6/8 × 100 = 75%. It is **not** the fraction of system RAM in use.

Notice that releasing A decreased live payload by 3 MiB but did not change residency. This is the central engineering distinction of the lesson.

### 5.4 What if the runtime releases or discards the 2 MiB free pages?

Extend the preceding fixture with page-aligned 4 KiB pages, independent private backing and the additional assumption that the final two free MiB comprise wholly free pages with no required metadata. For this step only, assume the relevant operation succeeds and no intervening accesses or additional reclamation occur. 2 MiB / 4 KiB = 512 pages. Six MiB of live data remain in the model, all resident.

| Case | Managed arena (MiB) | Live (MiB) | Reusable inside arena (MiB) | Virtual mapped (MiB) | Resident (MiB) |
|---|---:|---:|---:|---:|---:|
| Retain everything | 8 | 6 | 2 | 8 | 8 |
| Discard backing of free pages, keep mapping and capacity | 8 | 6 | 2 | 8 | 6 |
| Successfully unmap and relinquish the free 2 MiB | 6 | 6 | 0 | 6 | 6 |

For the roadmap's optional release of 2 MiB of wholly free pages, modeled residency is at most 6 MiB immediately after the successful release if no new residency is introduced. The exact rows above additionally keep all six live MiB resident, so residency equals six. A future allocation can cause discarded pages to become resident again. Real RSS may include unrelated memory, shared pages and measurement/accounting differences. This example is not a guarantee of actual memory savings and is not an instruction to invoke any release or trimming API.

## 6. Page-level intuition and fragmentation

### 6.1 Small page exercise using model E

To see why freeing a small object need not free a page, return to model E. Assume one process has a private 512 B arena mapped at `[0x3000,0x3200)` with both 256 B pages resident. For this fixture ignore allocator metadata; blocks are disjoint, and there is no reclamation. Intervals include the start and exclude the end. A and B are 128 B each in the first page; C is 128 B in the second page. The remaining half of the second page is free.

```text
VPN 0x30: [ A: 128 B | B: 128 B ]
VPN 0x31: [ C: 128 B | F: 128 B ]
```

| State | Live B | Reusable B | Resident B | Fully free page count |
|---|---:|---:|---:|---:|
| Initial | 384 | 128 | 512 | 0 |
| Release A | 256 | 256 | 512 | 0 |
| Release B | 128 | 384 | 512 | 1 |

After releasing A, B still occupies the first page. After releasing B, the entire first page is free in this model. If its backing were then successfully discarded while retaining the mapping, only the second page would remain resident: 256 B. The arena would still have 512 B mapped, with 128 B assigned and 384 B reusable. Whether an actual allocator can discard a whole page depends on its layout, bookkeeping and OS interfaces. This fixture does not supply physical frame numbers; real physical addresses are UNKNOWN and must not be inspected.

### 6.2 Fragmentation (awareness)

**External fragmentation** occurs when usable free storage is split into separated runs and a request needs a single contiguous block that none can satisfy. Imagine a fixed 12 MiB pool with placement as follows, no compaction or growth:

```text
| free 3 MiB | occupied 4 MiB | free 2 MiB | occupied 3 MiB |
```

Total reusable capacity = 3 + 2 = 5 MiB. Largest free run = 3 MiB. A request for a single contiguous 4 MiB block fails within this pool even though 5 MiB is free. This is a virtual allocator-block requirement in the example, not a requirement that the corresponding physical RAM frames be contiguous. Paging can map a contiguous virtual interval to noncontiguous physical frames.

**Internal fragmentation** means unused space within an assigned unit. For example, if a particular toy allocator rounds a 300 B payload request to a 512 B block, the unused difference is 512 - 300 = 212 B. The payload occupies 300/512 × 100 = 58.59375% of that block. The 212 B is not automatically available as a separate free block. Actual rounding and overhead depend on implementation. Do not confuse these values with CPU cache lines or the OS page size.

Fragmentation can make total free bytes a misleading predictor of whether a single request fits or whether whole pages can be released. The detailed strategies that allocators use to handle fragmentation belong to later software and systems engineering study.

## 7. Allocation failures and resource constraints

Allocation can fail for multiple reasons. In particular, it is incorrect to reason that any nonzero amount of free RAM guarantees success.

| Possible constraint | Meaning | Evidence needed before conclusion |
|---|---|---|
| Pool capacity or fragmentation | Allocator cannot satisfy a request from allowed reusable storage | Requested size, free runs, growth policy |
| Virtual address-space range or limit | No suitable range or insufficient permitted virtual extent | Process-specific limit, existing mappings, request requirements |
| Commitment or backing policy | OS cannot admit the required commitment under its policy | Platform-specific commitment metrics, error and policy context |
| Size/alignment/implementation limit | Request is invalid or too large for the supported allocation interface | Request size, alignment requirement and reported error |
| Physical memory or local resource shortage | Resident working set cannot be accommodated or reclaimed under applicable limits | Resource scope, pressure trend and actual failure evidence |

In Windows, reservation marks a virtual range for future use; commitment establishes the relevant system backing charge for private committed pages. Residency is a separate question. Linux allocation behavior can be affected by overcommit policy and resource limits. A successful allocation is not universally a promise that every page can be touched without later failure. These are platform-specific awareness concepts, not identical measures across OSs.

### Worked example — process-limit hypothesis

SAMPLE: A process has a 512 MiB virtual extent limit in a simplified policy model; current charged virtual extent is 480 MiB. A new request requires 64 MiB of additional charged extent. Remaining headroom = 512 - 480 = 32 MiB. Since 64 > 32, the request violates the stated policy if it needs the additional extent and there is no compatible internal reuse. This is sufficient to conclude a policy rejection in the model, not a diagnosis of a real system. A host reporting 4 GiB available RAM would not override this modeled local limit. In a real incident, verify actual scope, metric semantics, request and error before attributing failure. Do not raise limits or intentionally cause failures here.

## 8. Memory leaks, retention and lifetime errors

### 8.1 Recognize the different failure modes

| Term | Meaning | Conceptual example |
|---|---|---|
| Memory leak or unwanted retention | Storage remains allocated or objects remain retained unintentionally beyond useful lifetime | Finished job records accumulate without a reason or release path |
| Intentional retention | Resources deliberately kept for future reuse, subject to an appropriate policy | Bounded model cache or allocator pool |
| Dangling reference | Reference to storage or an entity whose lifetime has ended | Borrower retains a handle after owner releases the underlying block |
| Use-after-free | Attempt to access an allocation after it has been released | Borrower reads or writes a former block |
| Double release | Release of the same allocation more than once contrary to its interface rules | Two owners both try to release a singly owned block |
| Allocation failure | Requested storage cannot be supplied under current constraints | Request exceeds a fixed pool or resource limit |

Manual-management systems can lose all means of releasing an allocated block. Managed systems can retain unneeded objects through live references. Both can exhibit unwanted retention. Intentional retention is not necessarily appropriate just because it was designed: a cache that exceeds its intended bound can be a bug or operational problem. Distinguish application intent and policy from symptoms.

### 8.2 Why page permissions are not enough

An allocator may assign A and B to different blocks on the same R/W page. After A is released, the page may remain mapped and writable because B is live. An access through an old reference to A is still invalid at the application or language level. The MMU generally enforces page-level mapping and permissions, not all individual object lifetime rules.

```text
t0: owner A ---> block 1 (valid)
t1: owner releases block 1; stale reference remains
t2: allocator reuses block 1 for C
    stale reference to A --X--> C's storage (invalid use)
```

This is a failure illustration, not an activity to execute. In a language such as C, using freed storage is undefined behavior: a particular result, exception or crash is not guaranteed. Do not attempt it. In managed code, ordinary strong references generally keep the referenced object alive under the runtime's rules; low-level/native resources may have different lifetime contracts. Do not equate every stale logical reference with raw memory use-after-free.

### 8.3 High RSS is a symptom, not a root cause

RSS (Resident Set Size) is a process residency metric on systems exposing that term. Its precise accounting, including sharing, is revisited in Lesson 09. For the present lesson, use only consistent metric definitions and scope. RSS can stay high because blocks remain available for reuse, live objects remain necessary, allocator fragmentation prevents release, caches retain data, or a bug holds unwanted objects. A rising RSS by itself cannot establish which cause applies.

Consider the following independent invented scenarios. Each compares the same process scope and measurement method after a warmup period, at the end of equivalent completed requests. Values are not live measurements. The object counters are supplied application-level evidence, not inferred from RSS.

| Completed equal workload cycles | 1 | 2 | 3 | 4 | 5 |
|---|---:|---:|---:|---:|---:|
| Scenario A RSS (MiB) | 140 | 165 | 180 | 180 | 180 |
| Scenario A retained result objects | 0 | 0 | 0 | 0 | 0 |
| Scenario B RSS (MiB) | 140 | 160 | 180 | 200 | 220 |
| Scenario B retained finished result objects | 10 | 20 | 30 | 40 | 50 |

Scenario A is consistent with allocator warmup or a bounded cache; zero retained results is evidence against that particular result-object leak, not proof that all allocations are healthy. Scenario B shows growth of both RSS and retained completed results. A leak or unwanted retention is a stronger hypothesis **if** those results should have been released and ownership evidence confirms unnecessary references. A finite five-point trend cannot establish unbounded future growth. Check whether the cache policy intentionally retains results and has a bound; confirm comparable workload sizes, concurrency, and actual lifetime rules.

The additional RSS change from cycle 1 to cycle 5 is 80 MiB in B, or 20 MiB per interval on average across four equal-workload intervals. This is growth per interval, not per second (no elapsed time provided), nor proof that the 40 additional objects account for all 80 MiB. Their actual sizes and other allocations are not specified.

### 8.4 Evidence-led troubleshooting procedure

For a supplied incident report:

1. Record the exact observed symptom (error or metric) and its source, units and scope. Label SAMPLE or LIVE appropriately; this lesson uses SAMPLE only.
2. Establish the intended ownership/lifetime and cache or pool bounds. What should remain after each completed task?
3. Compare like-for-like workload phases and consistent measurement methods. Avoid comparing startup with steady state, different input sizes or different process instances without qualification.
4. Form at least two hypotheses where plausible, such as allocator retention versus unwanted live references. Identify evidence that distinguishes them.
5. Request or use already authorized application-level counts, lifetime traces or reports. Do not inspect real memory addresses, heap dumps or confidential object contents in this module.
6. State the likely cause only to the degree evidence supports it. Specify a safe conceptual mitigation and how a future authorized review would test it, such as the same bounded workload with fewer retained completed objects and correct output.

The aim is reliable reasoning, not experimentation on the learner's machine. Advanced profiling, automated leak checking, resource tuning and production incident intervention are deferred.

## 9. Engineering trade-offs and downstream applications

Keeping reusable blocks can reduce repeated allocation overhead and improve throughput. The trade-off is a potentially larger resident footprint and memory capacity demand. Returning unused pages can free resources for other work, but reacquisition and later page faults can incur latency. Allocation strategies can balance these goals differently. Garbage collection reduces some manual ownership work but adds runtime bookkeeping or collection costs; it does not replace resource bounds or explicit cleanup of external resources.

| Engineering context | Why this lesson matters |
|---|---|
| Python and software engineering | Understand references, lifetime, bounded data structures and cleanup before studying language-specific memory behavior. |
| Data engineering | Reason about temporary batches, buffered records and how releasing one batch does not necessarily lower process residency. |
| Backend and distributed systems | Distinguish live request state, worker pools, caches and unintended retained requests; each process has its own accounting scope. |
| DevOps, SRE and platform engineering | Avoid treating high RSS alone as proof of a leak; later combine scoped metrics, limits and application evidence. |
| Machine learning and deep learning | Separate dataset objects, runtime buffers and host RAM residency. Accelerator memory is a distinct domain addressed later. |
| MLOps, LLM and GenAI engineering | Understand model-serving worker lifetime, retained buffers and the need for bounded concurrency and cache policies. |
| Agentic AI engineering | Define lifetime of task state, tool results and queues; completed workflow state should be retained only under an explicit policy. |
| AI infrastructure and solution architecture | Size resources and communicate memory-cost trade-offs using measured workloads rather than assuming logical payload equals physical usage. |
| Full-stack AI engineering | Separate request/session lifetime from backend process residency and avoid unlimited retention of application state. |

These are downstream orientations, not production tuning recipes. Later modules provide runtime tools, OS metric semantics, profiling methods and cloud resource controls.

## 10. Common misconceptions

| Misconception | Correct reasoning |
|---|---|
| Every allocation makes an OS call | Suitable reusable allocator storage may already exist. |
| Allocating N bytes immediately consumes N bytes of RAM | Mapping, backing policy, actual accesses, page residency and overhead are separate. |
| Freeing an object immediately lowers RSS by its payload size | The allocator may retain blocks or share pages with other live blocks; RSS describes residency. |
| Deleting a name always destroys the object | Other references or implementation-dependent lifetime rules may keep it alive. |
| Automatic memory management prevents all leaks | Unwanted reachable data can still be retained. |
| Every memory increase is a leak | Warmup, caches, pools and changing workload are alternatives. |
| A dangling reference is safe while its page remains R/W | Page permissions do not enforce every object lifetime. |
| Enough total free pool bytes guarantees success | A suitable contiguous block or growth may be required. |
| High host free RAM guarantees allocation success | Local limits, virtual ranges and backing policies may constrain it. |
| Zero-filled anonymous pages guarantee every new block is zeroed | Reused allocator blocks and raw storage may not be initialized. |
| Live objects, mapped bytes and RSS can be added together | They describe different layers and may refer to the same underlying storage. |

## 11. Practical exercises — paper route only

### 11.1 Rules and evidence

Use paper, a calculator if needed, and the existing learning-notes template. No code, shell, memory-monitor session, deliberate allocation, pointer operation, fault injection, allocator API, stress workload, swap changes, heap dump, memory probing, privilege escalation or system modification. Test payload allocation = 0 B; intentional swap activity = 0; test-file size = 0. The numerical sizes are hypothetical, not memory to allocate. Use object aliases A/B/C and fictional addresses only. Do not capture actual identifiers or memory contents. Record assumptions, units, intermediate steps, independent checks and limitations. If an actual observation is unavailable, mark UNKNOWN rather than inventing data. This lesson requires no live route.

Attempt all exercises before reading the solutions. Work from the stated model, not a presumed implementation. Each exercise is a distinct fixture unless explicitly linked to another.

### 11.2 Exercises

**E01 — Lifecycle and layers.** A finished request releases its object; its allocator block becomes reusable; the virtual mapping and physical backing remain unchanged. Draw and label the four layers, and explain which of the three lifetimes ended and which did not necessarily end. Explain why a valid R/W mapping does not make an old reference valid.

**E02 — Mandatory roadmap ledger.** A separate fully resident 12 MiB arena has objects A = 4 MiB and B = 5 MiB. Ignore metadata, sharing and reclamation. Assume suitable placement: `[A 4 | free 3 | B 5]`. Release A and allocate C = 2 MiB from the resulting free run. Calculate live, reusable, mapped and resident MiB at each stage. Compute final live fraction and independently verify balance.

**E03 — Ownership graph.** Under a simple reachability model, two live roots refer to object O. Remove one root, then remove the other. State whether O is reachable at each step, assuming no other references. Explain why eligibility for collection is not proof of immediate release of physical memory.

**E04 — Cycle awareness.** Root T reaches object X, and X and Y refer to one another. Remove T; no other root can reach either. Draw before/after graphs, explain why simple reference counting can miss the cycle, and why a reachable cycle is different.

**E05 — Whole-page release.** In E, a 768 B private arena consists of three resident 256 B pages. Page 0 has A = 128 B and B = 128 B; page 1 has C = 256 B; page 2 is entirely free. Ignore metadata. Release A, then B, and assume no automatic reclamation. Track live, reusable and resident bytes and wholly free pages. Finally, suppose backing for both wholly free pages is successfully discarded, but the mapping and allocator capacity remain. What changes?

**E06 — Fragmentation.** A fixed 16 MiB pool consists of free runs of 2 MiB and 5 MiB separated by occupied storage; total occupied is 9 MiB. It cannot grow or move allocated blocks. Can a request for one contiguous 6 MiB block succeed from existing capacity? What is the largest possible single request under these assumptions? In a separate rounding example, a 700 B payload is assigned a 1024 B block. Calculate unused bytes within that block.

**E07 — Resource limit.** A simplified process policy allows at most 256 MiB of charged extent; 224 MiB is already charged. A request needs 48 MiB of new charged extent and cannot be satisfied by reuse. Determine headroom, deficit and the model outcome. Explain why host free RAM does not decide this outcome.

**E08 — Retention versus leak.** SAMPLE: after five equal completed workloads, RSS values are 100, 120, 130, 130, 130 MiB. A bounded cache holds 20 items at its stated limit. A separate supplied case shows 100, 120, 140, 160, 180 MiB with completed-job references increasing 5, 10, 15, 20, 25. Give observations, competing hypotheses, missing evidence and a safe next step for each. Do not infer infinite growth or precise per-object size.

**E09 — Lifetime errors.** Classify: (a) a singly owned block is released twice; (b) a borrower uses the storage after release; (c) completed jobs remain indefinitely in an unintended list; (d) a deliberately bounded pool retains unused blocks; (e) a pointer-like reference remains after its allocation ends but is never used. Explain which of these descriptions alone establishes a memory leak and which do not.

**E10 — Generalized accounting.** A MODEL 16 MiB arena contains 10 MiB live payload, 1 MiB assigned padding, 1 MiB allocator metadata, and the rest reusable. All four categories are disjoint, the entire arena is mapped, and only 12 MiB are resident. Find reusable capacity, total mapped extent, resident fraction of the mapped arena and live-payload fraction of the arena. Explain why the 12 MiB resident figure is not a fifth category to add to the other four.

### 11.3 Worked solutions (CALC/MODEL/SAMPLE, not LIVE)

**E01:** Object ends under the applicable lifetime rules, the block becomes reusable, and the mapped region and resident pages remain unchanged by assumption. The object's former access right is invalid even if a page-level access could succeed. Allocator block and physical residency may outlive the object; the mapping has its own lifetime as well.

**E02:** Initial objects occupy 4+5=9 MiB, leaving 12-9=3 MiB. Releasing A gives 9-4=5 live and 3+4=7 free. Allocating C gives 5+2=7 live and 7-2=5 free. The suitable free run is 7 MiB before C. No new mapping or reclamation occurs.

| State | Live MiB | Reusable MiB | Mapped MiB | Resident MiB |
|---|---:|---:|---:|---:|
| A, B | 9 | 3 | 12 | 12 |
| A released | 5 | 7 | 12 | 12 |
| C allocated | 7 | 5 | 12 | 12 |

All three live+free balances equal 12. Final live fraction = 7/12 × 100 ≈ 58.33%. RSS need not change in the assumed model; actual process RSS is not provided.

**E03:** With two roots and then one root, O remains reachable. After removal of the last root it is unreachable under the fixture. The runtime may reclaim it according to its policy; the allocator may retain the freed block, and pages may remain resident. Do not equate unreachable with already collected.

**E04:** Initially T → X → Y → X, so both are reachable. Removing T leaves X ↔ Y unreachable by assumption; each can still have a reference from the other. A pure reference count may not reach zero. A suitable cycle collector may recover the eligible group. If any root still reaches X or Y, that group is not unreachable.

**E05:** Initial live = 128+128+256=512 B, free = 768-512=256 B. After releasing A, live = 384 B and free = 384 B; page 0 is still occupied by B. After releasing B, live = 256 B and free = 512 B; pages 0 and 2 are wholly free. Resident bytes are 768 until the stipulated discard. The final residency = 768-2×256=256 B.

| State | Live B | Reusable B | Mapped B | Resident B | Wholly free pages |
|---|---:|---:|---:|---:|---:|
| Initial | 512 | 256 | 768 | 768 | 1 |
| A released | 384 | 384 | 768 | 768 | 1 |
| B released | 256 | 512 | 768 | 768 | 2 |
| Backing discarded | 256 | 512 | 768 | 256 | 2 |

**E06:** Total free = 2+5=7 MiB, but the largest free run is 5 MiB. A single contiguous 6 MiB block cannot fit under the no-growth/no-movement rules. Largest request = 5 MiB, ignoring overhead/alignment. Assigned internal unused bytes = 1024-700=324 B.

**E07:** Headroom = 256-224=32 MiB. Deficit = 48-32=16 MiB. New extent would be 272 MiB, above the 256 MiB modeled limit. It is rejected by this policy even if the host has free memory. No claim about a real failure follows.

**E08:** First case plateaus at 130 MiB and the supplied cache count is bounded. This supports a bounded-retention hypothesis for that cache but does not eliminate other leaks. Second case rises 80 MiB over four intervals and retains 20 additional completed-job references. Unwanted retention is plausible if those jobs should no longer be reachable; a deliberate retained-history policy is an alternative. Compare ownership rules, bounds, equivalent workload, other live allocations and already authorized lifetime evidence. Do not create a real reproduction or run a profiler here.

**E09:** (a) double release; (b) use-after-free; (c) unwanted retention/leak given the stated unintended indefinite retention; (d) intentional retention (not inherently a leak); (e) dangling reference. The description of (e) alone is not use-after-free because it was not used. No particular crash or memory change can be predicted for unsafe operations. A double release or dangling reference is not itself proof of a leak.

**E10:** F = 16-10-1-1=4 MiB. V=16 MiB. Resident fraction = 12/16 × 100 = 75%. Live-payload fraction = 10/16 × 100 = 62.5%. Check 10+1+1+4=16. Residency is a separate accounting dimension and overlaps these categories; we cannot infer which live or free bytes are resident from the aggregate alone.

## 12. Independent mastery check and remediation

### 12.1 Gate criteria

Use the module's 0–2 scale: 0 = not demonstrated or incorrect; 1 = partly correct or requires assistance; 2 = correct independently, with reasoning and verified calculations. Do not count reading solutions as a score of 2. Each applicable checkpoint must reach 2; an average is not sufficient. The mandatory roadmap gate is a balanced ledger, explanation of three lifetimes, leak-versus-cache reasoning and a safe next evidence step.

| ID | Competency | Required independent evidence |
|---|---|---|
| M01 | Explain lifecycle | Draw allocation, use, release, reuse and optional release of backing; identify allocator and OS roles |
| M02 | Distinguish lifetimes and layers | Explain object, block, mapping and frame; explain the three distinct lifetime intervals without equating release with RSS reduction |
| M03 | Calculate ledger | Correct original 8 MiB and 12 MiB traces and a fresh fixture with every intermediate balance and unit |
| M04 | Reason about page release and failures | Correct fresh whole-page ledger and a constrained request; distinguish fragmentation and limit from RAM exhaustion |
| M05 | Classify memory-management behaviors | Explain manual/automatic management, reference graph and lifetime errors at required depth |
| M06 | Diagnose from evidence safely | Distinguish retention and leak hypotheses; specify missing ownership evidence and a safe validation method |
| M07 | Safety and evidence integrity | Use only supplied/paper cases, label evidence accurately, no private data or unsafe experiments |

Safety or evidence-integrity failure vetoes completion. Remediate before proceeding.

### 12.2 Fresh closed-notes assessment (new fixtures)

Do not read the answer key until you have recorded the full reasoning. Calculator allowed. No runtime experiments.

1. Draw the four layers for a completed request whose object is destroyed, block reusable, mapping retained and physical pages still resident. Explain the three lifetime distinctions and why a reference cannot be used after the object's lifetime ends.
2. A fully resident 10 MiB ideal arena has objects U = 2 MiB, V = 5 MiB and reusable capacity 3 MiB. The placement is `[U 2 | free 3 | V 5]`. Release U, then allocate W = 4 MiB from the now-contiguous free run. No overhead or reclaim. Calculate all stages, balance checks, and final live fraction. Suppose later the remaining free 1 MiB is wholly free, aligned and its backing is discarded while retaining the mapping. What is the new modeled residency?
3. A separate E fixture has 512 B mapped and resident, two 256 B pages. First page: P = 64 B, Q = 192 B. Second page: R = 128 B, rest free. Release P, then Q, with no reclaim. Calculate live, reusable and wholly free pages at each step; suppose the first page is then successfully discarded and no other state changes.
4. A fixed pool has two free runs of 3 MiB and 4 MiB separated by live storage. No growth, movement or extra overhead. Can it allocate a single 5 MiB block? A separate 384 MiB process extent limit has 360 MiB charged; a request needs 32 MiB additional extent. What is the deficit? Distinguish both constraints from global RAM exhaustion.
5. A root references X; X and Y reference each other. Remove the root and assume no other roots. Explain eligibility for cycle collection, why release timing is not guaranteed, and the difference between a dangling reference and use-after-free. Give one example of an external resource that requires explicit cleanup.
6. After warmup, three equal workloads show RSS 200, 220, 240 MiB. A report shows 8, 16, 24 retained completed task objects; no retention policy or object-size information is supplied. State what is observed, at least two hypotheses, missing evidence, one safe next evidence request and a conceptual success criterion for an authorized future correction. Do not claim a confirmed leak from the trend alone.
7. State four prohibited actions, the evidence labels for supplied data and your arithmetic, and why the absence of a live observation does not invalidate paper mastery.

### 12.3 Fresh assessment answer key

1. Object lifetime ended; allocator block assignment ended but storage retained; virtual mapping and physical residency did not end by assumption. The object's lifetime contract prohibits stale access independently of MMU permissions. Diagram must show the four layers and their non-one-to-one relationships.
2. Initial live/free = 7/3 MiB; after U release = 5/5; after W allocation = 9/1. Mapped/resident = 10/10 MiB throughout these steps. All balances equal 10. Final live fraction 9/10 = 90%. After stipulated backing discard, mapped 10 MiB, resident 9 MiB, live 9 MiB, free 1 MiB; discarded backing does not remove allocator capacity. These are model values, not process measurements.
3. Initial live 64+192+128=384 B, free 128 B, zero wholly free pages. After P release: live 320 B, free 192 B, zero wholly free pages. After Q release: live 128 B, free 384 B, one wholly free page. Resident remains 512 B until successful discard, then 256 B. Mapping remains 512 B. Check 384+128=320+192=128+384=512.
4. Free total 7 MiB, largest run 4 MiB: 5 MiB cannot fit. Local headroom 384-360=24 MiB, deficit 32-24=8 MiB. These are pool-layout and process-policy constraints; no global physical exhaustion conclusion follows.
5. Unreachable cycle may be eligible for collection even though internal references remain; collection/finalization depends on implementation. A dangling reference remains after lifetime ends; using released storage is use-after-free. An open file or network connection should be explicitly closed under its contract.
6. Observed 40 MiB RSS growth across two equal workload intervals, and 16 additional completed task objects. Unwanted retention and deliberate retained-history/cache behavior are plausible; allocator retention or other allocations may contribute to RSS independently. Need policy, ownership/reference evidence, sizes and metric scope. Request already authorized aggregate counts and task-lifetime/retention rules. A future approved validation should demonstrate correct outputs, bounded completed-task retention as intended and stable or improved relevant resource behavior at comparable load; do not demand immediate RSS reduction if blocks remain reusable.
7. Any four explicit prohibited actions in Section 11.1, e.g. deliberately allocating a large payload, inducing OOM, inspecting memory contents, privilege escalation, or changing swap. Supplied case is SAMPLE/MODEL; computed result CALC; inaccessible data UNKNOWN. Paper evidence satisfies this lesson's objectives without claiming LIVE measurements.

### 12.4 Remediation and spaced recall

If M01/M02 fails, redraw the four-layer diagram and explain each layer in your own words. If M03 fails, write A=L+F before each transition and verify by recomputing live objects from their sizes. If M04 fails, separate the page ledger from the allocator ledger and distinguish total free from largest free run. If M05 fails, redraw new reference and ownership graphs. If M06 fails, write an observation/hypothesis/evidence table before proposing a conclusion. For M07 failure, stop any unsafe activity, remove private material from records and use only the paper route. Use fresh numbers for a closed-notes retest of failed competencies; do not memorize the key.

In [learning-notes.md](learning-notes.md), record the date, time spent, one concise explanation, an annotated diagram or formula, one hand-worked example with assumptions/units and independent check, one boundary case, downstream use, source IDs and relevant section from the roadmap's reference register, any unavailable evidence, one unresolved question, mistake/correction, mastery score and fresh retest result. Review the next day and one week later. Time spent is not a mastery substitute.

## 13. Summary and handoff

Allocation assigns usable storage; deallocation releases it according to a lifetime and ownership contract. Logical object lifetime, allocator block assignment, virtual mapping and physical residency are distinct. Reuse can improve performance without reducing RSS; retaining unnecessary live objects can produce a leak even in an automatically managed environment. Fragmentation and resource limits can prevent allocation despite available memory elsewhere. Correct diagnosis depends on comparable workload evidence and the intended ownership policy, not a single memory statistic.

Complete the mandatory ledgers, all mastery checkpoints and the fresh retest before advancing. The next lesson, [07-shared-libraries-and-shared-memory-mappings.md](07-shared-libraries-and-shared-memory-mappings.md), builds on this distinction by examining how different processes can map shared physical backing while retaining distinct address spaces and object ownership. Do not advance until instructed and the current gate is satisfied.
