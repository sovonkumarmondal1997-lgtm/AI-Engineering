# 13 — Buffered I/O, OS Page Cache, and Flush/fsync Intuition

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C03-Operating Systems, Runtimes and Virtualization/`  
**Module:** `10-Filesystems-Files-and-Data-Formats/`  
**Lesson:** 13 — Buffered I/O, OS Page Cache, and Flush/fsync Intuition

## 1. Introduction and purpose

Imagine a training application saves a model checkpoint. The application reports that writing has finished, and a second application can read the checkpoint. Does this prove the checkpoint will be recoverable after a sudden power interruption? Not necessarily. The bytes may still be in memory, and the directory entry that names the checkpoint may have a different persistence status from its contents.

**Input/output (I/O) buffering** means temporarily retaining data to coordinate transfers between components. **Caching** retains data to make later access more efficient. These mechanisms overlap in practice: an operating system's file page cache can both serve reads and temporarily retain modifications. They improve performance, but they also separate the moment that software accepts data from the moment that storage provides the requested persistence guarantee.

In this lesson you will follow the bytes from an application through its library, the operating system, the filesystem and the storage device. You will learn what a successful write, flush, synchronization request and close can establish, what each cannot establish, and why an engineer must specify a failure model rather than just saying data is saved.

This is a foundational operating-system lesson. It does not require writing filesystem APIs, measuring a real disk, changing cache settings, deliberately crashing a system or developing a database storage engine.

## 2. Prerequisites, learning objectives and study method

### 2.1 Prerequisites

| Earlier material | Recall before continuing |
|---|---|
| Module 02 — Number Systems and Digital Data Representation | Bytes, bits, KiB, arithmetic and unit conversion. |
| Module 05 — Memory Architecture and Hierarchy | RAM, CPU caches, latency, bandwidth and volatile versus nonvolatile storage. |
| Module 06 — Storage Devices and Data Persistence | Device controllers, write caches, storage media, persistence and device failure. |
| Module 08 — Operating Systems | Processes, user and kernel modes, system calls and resource ownership. |
| Module 09 — Operating System Memory Management | Page cache, RAM pressure, virtual memory and the difference between mapped memory and physical storage. |
| [Lesson 01](01-files-directories-and-directory-trees.md) | Filesystem objects, logical payloads and directory entries. |
| [Lesson 04](04-filesystem-metadata-timestamps-and-file-identifiers.md) | File size, timestamps and identity are not proof of byte equality. |
| [Lesson 07](07-file-descriptors-handles-and-open-read-write-close.md) | Descriptors, handles, library objects, offsets, partial operations and resource cleanup. |
| [Lesson 08](08-file-permissions-ownership-and-access-control.md) | Access rights, least privilege and safe inspection. |
| [Lesson 09](09-text-versus-binary-files-and-line-endings.md) | Encoded bytes, text conversion and byte-level integrity. |

**Entry diagnostic (closed notes):** (1) Convert 4 KiB to bytes. (2) Is ordinary RAM volatile under complete loss of power? (3) Is an FD the same as a filesystem inode number? (4) If a regular-file read returns requested bytes, must a storage device have been accessed during that read? (5) Do matching file sizes prove matching bytes? (6) Does closing a file establish that its bytes are durable?

**Key:** (1) 4096 B; (2) generally yes; (3) no; (4) no, the data may have been cached; (5) no; (6) no universal guarantee. Correct any gaps before proceeding. This is lesson readiness, not an additional module-level gate.

### 2.2 Learning outcomes

By the end of the lesson, independently:

- Explain why applications and operating systems buffer I/O, and distinguish the library buffer, application cache, CPU cache, OS page cache and controller/device cache.
- Draw a simplified read and write path, identify a cache hit and miss, and distinguish clean and dirty cached file data from persistent media.
- Explain deferred writeback and why a successful write may precede persistence.
- Distinguish visibility, successful acceptance, flushing, synchronization, closing and durability, with the scope of each guarantee.
- Explain file metadata and containing-directory persistence, including why the latter matters when a file is created or renamed.
- Describe Linux `fsync` and `fdatasync`, Windows `FlushFileBuffers`, and macOS platform-specific synchronization awareness without performing low-level operations.
- Trace the four supplied durability scenarios, state the failure-model assumptions and explain why an unsuccessful sync prevents a durability assertion.
- Calculate payload size, sync count, serial waiting time and batching trade-offs, with units and explicit simplifying assumptions.
- Explain the relevance of these mechanisms to databases, data pipelines, logging and model checkpoint publication; distinguish local recoverability from an independent backup.
- Document a safe ordinary file-access observation or supplied paper example without claiming that a readback verifies survival of a crash.

### 2.3 Study sequence and evidence labels

Study the model first; redraw its arrows from memory; trace a read, write and failure timeline; calculate the batching example; complete the paper laboratory and, if a safe case is already available, its optional observation; then solve the independent exercises without the key.

Use **S** for a supplied scenario, **C** for calculated results, **D** for documented behavior, **O** for an actual learner observation, **I** for an inference, **U** for unavailable or unknown evidence, and **V** for author verification. V is not O. Depth **M** means independent mastery; **A** means awareness; **D (depth)** means defer implementation. The conceptual mechanisms, four-state reasoning and arithmetic are M. Specific API details are A; low-level API programming and advanced I/O optimization are deferred.

Use [README.md](README.md) for module-wide workspace rules and [learning-notes.md](learning-notes.md) for notes, errors and mastery evidence. Never invent a measurement or label a documented behavior as a local observation.

## 3. What is being buffered, and why?

### 3.1 The costs of transferring data

A process often produces data in small pieces. A logger may generate one short line at a time; a CSV writer may format one record at a time. Each transfer across a software interface can require bookkeeping, checks, scheduling or other work. Storage requests may also have fixed overhead and latency. These costs vary by workload and implementation.

Instead of requesting one downstream operation for each small piece, a library can retain several pieces and transfer a larger collection when its policy permits. An operating system can also combine or schedule dirty-data writeback. This can reduce the number of transfers and improve throughput. It does not mean that every workload will be faster, that transfers are always combined, or that the data has been safely persisted.

A buffer can also decouple a producer from a consumer temporarily: the application need not wait for every downstream step to finish before proceeding. That advantage is limited by buffer capacity and downstream speed. If data arrives faster than it can be consumed, buffers eventually fill; the application may have to wait, reduce its rate, or handle an error. Buffers are not unlimited storage.

### 3.2 Buffer versus cache

A **buffer** primarily supports data movement, such as collecting output before forwarding it. A **cache** primarily supports reuse, such as retaining recently read file data. The terms describe purposes rather than mutually exclusive hardware structures. A memory region can serve both roles.

| Layer or concept | Primary role in this lesson | Typical location and limitation |
|---|---|---|
| Application-specific cache | Reuse parsed records, model data or derived results | Process-managed memory or other application-managed storage; not necessarily a byte copy of a file. |
| Library read/write buffer | Collect or prefetch stream bytes | Usually process memory; data may not yet have reached the OS. |
| CPU cache | Accelerate processor access to memory | Hardware cache hierarchy; distinct from file page cache and not a file-durability API. |
| OS page cache | Retain file contents for buffered access; track modified cached data | Kernel-managed memory, commonly RAM; dirty data may not have reached backing storage. |
| Filesystem and block layer | Map file offsets and metadata to storage operations, schedule or submit I/O | Software layers may keep additional state; exact implementations differ. |
| Device/controller cache | Coordinate or accelerate device requests | May be volatile or protected; persistence depends on hardware, firmware and protocol. |
| Persistent media | Retain data under a declared failure model | Nonvolatile media is not immune to failure, corruption or loss. |

A cache is not automatically a second independent copy. A private buffer is not the same thing as an OS-managed cached file page. A device cache with power-loss protection has different properties from one without it; do not infer protection from the device being an SSD, a server drive or a high-capacity device.

### 3.3 Bytes and control information

In the following models the **payload** is the sequence of file bytes. The filesystem may also modify associated metadata such as file length, allocation information or directory entries. Metadata need not travel through exactly the same structures or at exactly the same time as the payload. The diagrams intentionally group internal layers instead of describing a universal implementation.

## 4. Read path, page-cache hits and misses (M)

### 4.1 The conceptual read workflow

Assume an existing local regular file, ordinary buffered I/O, a successful access check, no concurrent modification and a correct storage stack. The application requests bytes through its library and OS file-access interface. The library might already hold prefetched bytes. If it needs more data, it may ask the kernel. The kernel may satisfy the request from the page cache or obtain data through the filesystem and device.

```text
Application requests file bytes
    |
    v
Library read buffer has requested bytes?
    | yes -> return available bytes (subject to stream semantics)
    | no
    v
OS file-access interface -> filesystem/page cache lookup
    | hit -> copy or expose requested cached data as applicable
    | miss
    v
Filesystem mapping -> block/I/O layer -> device/controller -> backing media
    |
    v
Data returns through storage stack, can populate page cache -> application
```

A **cache hit** occurs when the relevant data is already present in the chosen cache. A **cache miss** means the data must be obtained from another layer. A page-cache miss does not necessarily imply a physical flash or disk-media read: a lower-level cache might satisfy the request. Likewise, a library-buffer hit does not prove the kernel page cache was consulted for this particular operation.

A page is a memory-management unit, not a universal file-block size. A single file operation can overlap multiple cached regions. The simplified examples below use 4 KiB units purely for arithmetic; actual page sizes, filesystem allocation units and device sector sizes are not necessarily equal.

### 4.2 Worked cache example

**S:** Assume four logical cached file regions numbered 0–3, each 4 KiB. Regions 0 and 2 are initially cached. Five equal requests access regions 0, 1, 2, 1, 3 in that order. Ignore library caching, read-ahead, eviction, errors and concurrent changes; a miss loads exactly that region and retains it.

| Request | Region | Outcome | Regions cached afterwards |
|---|---:|---|---|
| 1 | 0 | Hit | 0, 2 |
| 2 | 1 | Miss | 0, 1, 2 |
| 3 | 2 | Hit | 0, 1, 2 |
| 4 | 1 | Hit | 0, 1, 2 |
| 5 | 3 | Miss | 0, 1, 2, 3 |

**C:** Three hits and two misses. The hit fraction is `3/5 = 0.60 = 60%`. Under the supplied model, missing regions require fetching `2 × 4096 = 8192 B = 8 KiB` from the next layer. This is not a prediction of actual device bytes or time. Real read-ahead, compression, storage caches, shared data, application behavior and memory pressure change those quantities.

For an alternate scenario with only region 0 initially cached, no evictions and the same request sequence, predict the outcomes before checking: hit, miss, miss, hit, miss; two hits, three misses, 12 KiB fetched under the model.

### 4.3 RAM pressure and cache state

Clean file-backed cache data that can be retrieved again may be discarded to free memory. Dirty cached data cannot simply be discarded as if an unchanged backing copy were sufficient; the operating system must preserve the required changes or handle a failure. Exact reclaim and writeback behavior is an operating-system policy matter, covered conceptually in Module 09. Do not change memory or cache settings to demonstrate it.

A process may exit while kernel-managed cached file pages remain. The lifetime of the kernel cache is not identical to the lifetime of the application's private memory. Conversely, the presence of a cached page is not proof that its most recent bytes have become durable.

## 5. Write path, dirty pages and deferred writeback (M)

### 5.1 Original roadmap architecture diagram

```text
Application -> library buffer --flush--> OS cached file pages (dirty)
                                         | writeback / file sync request
                                         v
                                     filesystem/block layer
                                         v
                                     controller/device cache
                                         | device honors durability protocol
                                         v
                                     persistent media (declared failure model)
Read path: application <- OS page cache hit; on miss, read through storage stack.
```

Interpret this as a typical buffered local-file model, not a claim that all calls take precisely this route. Some APIs or configurations bypass some caching. Filesystem metadata may follow additional paths, device operations may be asynchronous, and a protected cache can be part of the durable boundary when its guarantees cover the stated failure. Advanced variants are deferred.

### 5.2 Step-by-step write example

**S:** An existing ordinary file contains `ABCDE`. The application wants to replace the third byte with `X`, producing `ABXDE`. Assume binary access, no competing writers, no new directory entry, and that the old bytes were initially durable. This is a paper example; do not overwrite an actual dataset file.

1. The application prepares one byte, `X`, and the intended offset, 2 (zero-based). Its private memory holds the intended change. At this stage the file need not have changed.
2. A buffered library may accept the byte into its private buffer. Acceptance by that library is not necessarily a completed kernel write.
3. A library flush, or an automatic transfer according to library policy, forwards the relevant buffered output to the OS. Check the reported outcome; incomplete or failed transfer must be handled.
4. The kernel may update the relevant cached file data and record it as dirty. A successful ordinary buffered write can return at this stage. A properly ordered subsequent reader of the same file object can see the new bytes under coherent local access assumptions, even if the old bytes remain on persistent media.
5. The OS may write the dirty data back through filesystem and storage layers, according to policy or a synchronization request. Submission to the device is not identical to durable completion.
6. When the applicable synchronization succeeds and the full stack honors its guarantees, the synchronized file state is expected to be recoverable within the specified failure model. A write error, sync error or other unmet assumption prevents that assertion.

The operation does not change the file's length in this example, but metadata such as modification time may be updated. In a different example, writing beyond the old end can change size and allocation metadata. The metadata required to retrieve the updated contents is part of the persistence problem, not an unrelated detail.

### 5.3 Clean, dirty, writeback and failure

- **Clean cached data:** The cache does not currently have an outstanding modification that needs writeback to its backing storage under the cache's tracking semantics.
- **Dirty cached data:** The cache contains a modification not yet fully written back according to the relevant bookkeeping.
- **Writeback:** Moving modified cached data towards backing storage. Requests can be queued, merged or in progress; completion and errors depend on the stack.

A page becoming clean in an OS bookkeeping sense is not, by itself, proof that the device's volatile cache has been flushed for the particular failure model. A clean cache entry, an I/O request completion, and a successfully established durability guarantee are different kinds of state. Some filesystem or storage configurations require additional ordering and synchronization work.

```text
Conceptual cached data state:
not cached -> read/load -> clean cached data
                            | modification
                            v
                       dirty cached data
                            | writeback requested
                            v
                       writeback in progress
                            | success at relevant layer
                            v
                       clean (subject to later modification)
                            
writeback error -> report/handle uncertainty; do not assume persistence
```

Real kernels may have overlapping dirty and writeback states and concurrent modifications, rather than this simple exclusive-state machine. The model is intended to help you reason about the direction and scope of transfers.

### 5.4 Application success is not storage success

A user-facing message such as “saved” has only the meaning assigned by the application. It might mean that an editor has accepted text, that a library flushed, that all requested bytes were written to the OS, or that an explicitly defined persistence protocol succeeded. The word alone does not identify which stage was completed.

Reading back the new bytes can help check visibility and content integrity at that moment. It cannot prove the reads came from durable media. Reopening the file through an ordinary buffered interface may still read cached data. The file's timestamp or size is similarly insufficient to establish crash recovery.

## 6. Visibility, durability and a declared failure model (M)

### 6.1 Three distinct questions

| Question | Concept | What it does not imply |
|---|---|---|
| Did this API accept the requested bytes or return a partial count/error? | Operation completion at that API boundary | Successful persistence or completion of other operations. |
| Can a properly ordered reader access the new contents now? | Visibility | Survival after loss of volatile state. |
| Can the specified state be recovered after the specified failure? | Durability | Recovery from every failure, authentication, or atomicity of unrelated files. |

Visibility depends on coordination, what the reader has open, library read buffers and the actual filesystem. In this lesson, a subsequent reader is an ordinary coherent local file reader that accesses the intended file object after the writer's successful kernel write, not an application serving an old private cache or a reader of a different inode.

### 6.2 Failure models

A failure model states which components may stop functioning or lose state, and which remain correct. For example:

| S failure model | State that may be lost | Important limitation |
|---|---|---|
| Application terminates unexpectedly, OS and device keep operating | Private in-process unsent data | Kernel-managed accepted data may survive and be written later, but no automatic durable transaction follows. |
| OS crash or abrupt power interruption, volatile buffers lost | Private buffers, dirty RAM and unprotected volatile device state | Unsynchronized changes may or may not have persisted; cannot predict exact recovered bytes from acceptance alone. |
| Storage device fails permanently | Data on that device, including previously synchronized data | Need independent recoverable copies or suitable redundancy/recovery design; a file sync is not backup. |
| Application produces incorrect content | Correct intended logical state may never have been written | Even durable bytes can contain bad data; validation matters. |

For the required scenario table, use a local buffered regular file, successful operations where stated, no concurrent writers, compatible filesystem semantics, an otherwise functioning storage stack, and a failure that loses volatile buffers but does not destroy persistent media. Stronger guarantees require stronger assumptions and evidence. No real failure is induced here.

### 6.3 Original mandatory roadmap scenario table

| S teaching scenario (local buffered write, no concurrent writers, crash model loses volatile buffers) | Visibility to a subsequent reader | Durability claim permitted |
|---|---|---|
| Data only in private user buffer | Not necessarily visible to other reader | No |
| Successful write into kernel page cache | Normally visible via coherent local file access under stated model | No, dirty RAM may be lost |
| Successful file fsync with device honoring guarantees | File's synchronized state expected persistent for specified failure model | File scope; not automatically new directory entry |
| File and necessary directory synchronization succeed with supported semantics | Expected relevant namespace and bytes persistent under declared assumptions | Still not backup, not protection against all failures |

Read the table as four separate conditional guarantees. “No” means no durability guarantee can be asserted from that observation; it does not mean the bytes will certainly be lost. The final row's expected persistence applies to the synchronized relevant bytes and namespace under the stated model, not later writes or an unrelated file. The third and fourth rows assume that the intended data has already left the library, that operations are checked and ordered as needed, and that no unhandled errors undermine the result.

### 6.4 A paper failure timeline

**S:** A new artifact has intended contents `NEW` and is assigned a filename. The previous stable application state is kept separately. The operation succeeds at each specified stage. The declared failure model is loss of volatile state, no destruction of working persistent media. The arrows describe the necessary conceptual steps, not an implementation recipe.

```text
t0: prepare NEW in private buffer
    -> t1: transfer to OS; ordinary buffered write succeeds
    -> t2: synchronize the file successfully
    -> t3: synchronize necessary directory state successfully
    -> t4: release resources; no further modifications
```

Reason about a hypothetical failure just after each of t0, t1, t2 and t3 independently. At t0 another reader need not see the new payload. At t1 the new data may be visible, but its recovery is not guaranteed. At t2 the file's synchronized state is expected persistent under the declared semantics, but the new name's recovery is not established by the file sync alone. At t3 the requested relevant file and namespace persistence is expected if all necessary semantics and assumptions hold. At t4 close releases references; the prior synchronization is the basis for the scoped persistence claim. This does not establish that a group of files has been published atomically.

Do not draw an exact “old versus new bytes” outcome at unsynchronized points unless a more detailed filesystem and write-ordering model is supplied. Data might have been written back earlier, partially updated, or subject to implementation-specific recovery. Unknown is a legitimate answer.

## 7. Flush, file synchronization and close (M/A)

### 7.1 Library flush

A buffered output stream can hold bytes that have not been submitted to the operating system. A **library-level flush** requests that the library forward pending output to its underlying stream. For a conventional buffered local file this can result in OS writes. Successful flush does not itself establish that the OS has requested or completed stable-storage synchronization. If a library has further layers, the meaning must be checked at each boundary.

A library that is not buffering output at that moment may have little to forward. Disabling a library buffer would not necessarily disable the OS page cache. An application can call an OS-level sync on the underlying descriptor while some intended data still sits in a private buffer; the sync cannot make bytes durable that have not reached the relevant OS-managed file state. Hence distinguish the order of the logical operations.

The word “flush” is overloaded. Library flush, kernel writeback and device cache flush are not interchangeable simply because all three use the same verb.

### 7.2 Linux file synchronization (`fsync` and `fdatasync`) — awareness of APIs

On Linux, a successful `fsync(fd)` requests synchronization of the modified file data and its associated metadata to the storage device, including a necessary device-cache flush under the applicable contract. It waits for reported completion and has an error result that applications must check. Here `fd` denotes an already valid file descriptor referring to the intended object, not an inode number or pathname. This is API awareness; no executable sync command is required in this lesson.

`fdatasync` is related but has a narrower metadata requirement: metadata needed for correct retrieval of the synchronized data must be included, while metadata such as certain timestamp changes need not be. For instance, if new bytes extend the file, the file length is necessary to retrieve those bytes. This does not mean `fdatasync` ignores all metadata.

A successful file sync does not automatically synchronize the directory entry pointing to the file. On Linux and compatible supported filesystems, synchronizing the relevant directory may be required when creating or renaming a file. Exact directory and ordering requirements depend on the operation and implementation; a rename between directories can involve more than one directory. Lesson 14 develops the conceptual publication and recovery sequence. No directory-sync programming is required here.

### 7.3 Windows and macOS awareness

Windows provides `FlushFileBuffers` for applicable file handles, with required access rights, including the documented write-access requirement for regular file usage. Its effects depend on the handle type, file-access flags, filesystem and storage stack. It is analogous in intent to requesting persistence of file data but must not be assumed to implement every POSIX file/directory pattern identically. A handle to another resource, such as a pipe, has different semantics. This module discusses only normal file handles conceptually.

macOS provides file synchronization interfaces and may provide additional platform-specific mechanisms for requesting stronger device-cache synchronization. Their availability and guarantees are not established merely by the name of a Unix-style API; consult the applicable platform and storage documentation in later systems-programming study. No platform-specific strong-flush API is used in this lesson.

| Mechanism | Conceptual scope | Do not infer |
|---|---|---|
| Library stream flush | Pending library output handed to underlying stream | Device durability. |
| Linux `fsync` | Synchronized file data and associated metadata; storage completion under contract | Automatically persistent containing-directory entry or unrelated files. |
| Linux `fdatasync` | File data and metadata needed for correct data retrieval | All file metadata or a directory sync. |
| Windows `FlushFileBuffers` | Applicable file handle and OS/device buffering semantics | Identical behavior for every handle type or POSIX directory recipe. |
| Close | Resource release; library may flush pending output | A universal durable commit. |

### 7.4 Why closing is necessary but insufficient

Closing a library stream normally releases its resources and may flush pending output. A low-level descriptor close releases the descriptor reference; it is not automatically a command to persist every dirty file page. It can also report a delayed I/O error. The application must handle relevant write, flush, sync and close outcomes, not assume that a later success cancels an earlier error.

Close files correctly because leaked resources can exhaust process limits. Do not attempt to solve persistence by intentionally leaking an open file; the lifetime of an open reference is a different property (Lesson 07). Do not blindly repeat a failed close using the same descriptor number; platform-specific close behavior and reuse matter and are deferred to programming study.

### 7.5 Failure and error reasoning

Common categories are partial acceptance, invalid or unavailable handles, access denial, insufficient space or quota, and I/O or synchronization errors. Errors may be reported by a later operation rather than by the original write. A successful API return at one layer is only evidence of the documented guarantee at that layer.

If a hypothetical synchronization request fails, the engineering state is **persistence not confirmed**. Some data might already have reached storage, but the program cannot claim successful durable publication. It must preserve the previous trusted state if available, report the failure accurately, and use an appropriate recovery or retry policy after understanding the error. Do not blindly continue, overwrite a baseline, or interpret failure as certainty that no bytes were written.

No `fsync` implementation, volume flush, device-cache manipulation, administrative operation or failure injection belongs in this beginner lesson.

## 8. Metadata, namespace and filesystem consistency (M/A)

### 8.1 Two separate questions when a file is new

A directory entry makes an object reachable under a name. File metadata describes properties and storage relationships of the file object. A reader who knows only the path depends on both the namespace and the contents being recoverable. Use the conceptual structure from Lessons 01, 04 and 06:

```text
Parent directory (namespace state)
  name: checkpoint -> file object (identity)
                        | associated metadata (size, mapping, etc.)
                        v
                      file data
```

If the data and relevant file metadata have been synchronized, the file state may be persistent for the declared failure model. The containing directory change may still be a separate unsynchronized modification. Conversely, knowing a name exists does not prove that every intended byte was written or that the content meets the application contract. File and directory synchronization may both be required, with correct ordering and supported filesystem semantics.

### 8.2 Consistency is not the same as durability

Filesystem consistency concerns invariants of the filesystem's own structures. Recovery may leave a structurally consistent filesystem even if the most recent unsynchronized application output is absent or incomplete. Application consistency concerns rules such as “these two files describe the same generation of a dataset.” A bytewise persistent file can still violate that rule.

Atomicity concerns whether a defined operation appears indivisible at a specified observation boundary. Durability concerns survival after a specified failure. Neither should be inferred from the other. Lesson 14 covers journaling and atomic rename intuition; database logging and transactions are downstream topics. This lesson establishes the vocabulary needed to interpret those mechanisms without teaching their implementation.

### 8.3 End-to-end persistence limitations

The application must request the appropriate scope of persistence and check the result; the operating system and filesystem must implement the relevant contract; storage controllers, devices and any remote protocol must honor completion and ordering guarantees; the underlying failure must fall within the contract. Virtualized or remote storage adds layers whose guarantees cannot be inferred from local API names alone. A mount or filesystem option may also affect the behavior.

No local sync proves protection against destruction of the device, a lost remote service, a faulty controller falsely acknowledging completion, malicious modification, or a flawed application writing the wrong contents. Checkpoints, manifests and backups must be designed and validated separately. This qualification is important when a training workload claims it can restart from its newest checkpoint.

## 9. Mathematical foundations and engineering trade-offs (M)

### 9.1 Units and model

Let `N` be the number of equal-size writes, `b` be the logical payload bytes per write, `k` be the number of writes in a synchronization batch (positive integer), and `s` be the additional serial waiting time per explicit synchronization in milliseconds. Assume N is positive, all writes transfer their full requested payload, the final possibly partial batch is synchronized, and all explicit sync calls succeed. Count only the extra serial sync wait. Omit ordinary write costs, contention, overlap, caching variation, queueing and computation.

```text
P = N × b                         logical payload (B)
q = ceil(N / k)                   number of explicit sync operations
T = q × s                         modeled extra serial wait (ms)
```

`ceil(x)` rounds upward to the smallest integer at least x. Convert 1 KiB = 1024 B and 1000 ms = 1 s. The modeled wait is not elapsed time for the entire workload; `P` is not a measurement of physical device writes. The number of calls is not necessarily the number of media operations.

### 9.2 Mandatory worked performance example

**S:** 100 writes, each 4 KiB, and each explicit sync adds 2 ms of serial waiting. All other costs are omitted.

Step 1 — size per write: `4 × 1024 = 4096 B`.

Step 2 — total payload: `100 × 4096 = 409,600 B = 400 KiB`.

Step 3 — sync after each write (`k=1`): `ceil(100/1) = 100` syncs. Extra wait is `100 × 2 = 200 ms = 0.200 s`.

Step 4 — sync after each ten writes (`k=10`): `ceil(100/10) = 10` syncs. Extra wait is `10 × 2 = 20 ms = 0.020 s`.

Step 5 — compare: modeled sync wait falls by `200 − 20 = 180 ms`, or `180/200 × 100 = 90%`. The number of sync calls falls tenfold. This is a reduction in the assumed sync-wait component only, not a measured 10× workload speedup.

| Policy | Payload | Explicit syncs | Assumed extra wait | Maximum payload in one batch |
|---|---:|---:|---:|---:|
| Every write | 409,600 B | 100 | 200 ms | 4 KiB |
| Every 10 writes | 409,600 B | 10 | 20 ms | 40 KiB |
| One batch of 100 | 409,600 B | 1 | 2 ms | 400 KiB |

The third policy is an additional paper comparison, not a recommendation. Larger batches increase how much recently submitted logical payload may still lack an explicit successful synchronization guarantee before the batch completes. In the ten-write example, after nine full writes since the previous successful sync, 36 KiB has been newly submitted; after the tenth and before its sync finishes, 40 KiB may lack that explicit guarantee. Background writeback might already have persisted some bytes. This is not a precise bound on loss under arbitrary storage failure, overlapping writes, or application inconsistency.

A shorter time between successful syncs may improve the frequency of scoped durability guarantees. However, batch size alone does not establish a time window: the writing rate, pauses, failures, flush behavior and whether a sync is actually completed all matter.

### 9.3 Partial last batch and unit checks

**S:** 23 writes of 2 KiB, groups of 5, with 3 ms additional serial sync wait.

**C:** `b=2048 B`; `P=23×2048=47,104 B=46 KiB`. There are four full batches and one final three-write batch, so `ceil(23/5)=5`. Modeled wait is `5×3=15 ms`. Per-write sync would require `23×3=69 ms`; the difference is 54 ms. Leaving the last three writes unsynchronized is not the stated batching policy.

**S:** 60 writes of 8 KiB; compare batches of 4 and 15 at 1.5 ms per sync.

**C:** Payload `60×8192=491,520 B=480 KiB`. Batch of 4: 15 syncs, 22.5 ms. Batch of 15: 4 syncs, 6 ms. Difference 16.5 ms. Maximum batch payloads are 32 KiB and 120 KiB respectively. The faster modeled policy does not automatically satisfy a required recovery objective.

### 9.4 Throughput versus latency

**Latency** is elapsed time for an operation or for a specified result. **Throughput** is completed work per time interval. A storage system may achieve high throughput by batching requests or overlapping work while individual requests wait longer for their persistence acknowledgement. Conversely, synchronizing every write can increase waiting even when the logical bytes transferred are the same. Real systems may combine syncs, use protected caches, have variable writeback costs, or overlap operations; the assumed constant serial waiting in section 9.2 does not model these behaviors.

A database may need a reliable acknowledgment boundary for critical records; a checkpoint pipeline may choose a different boundary for large independent artifacts. The decision must follow requirements for acceptable recovery point, cost, latency, error handling and validation. Do not choose a policy from the arithmetic alone, and do not benchmark the actual device in this lesson.

## 10. Practical activity — paper-first, optional ordinary observation

### 10.1 Safety and prerequisites

Read the full workspace contract in the module README before any live activity. Use a normal account, a private local non-synced sandbox that you own, stable storage, known regular files, no links/reparse destinations, and at least 128 MiB free. Use only the nine permitted synthetic fixture paths for the dataset, each at most 1 MiB and total at most 4 MiB. Keep the complete case at most 32 MiB logical contents and at most 100 created files. Run one small foreground operation at a time and stop if it exceeds 30 seconds or any safety condition fails.

No cache clearing, device tests, benchmarking, deliberate memory pressure, power interruption, forced process termination, filesystem repair, mount changes, permission changes, elevated access or low-level sync execution. Never overwrite an original or protected baseline. Do not create an extra dataset file for this lesson. If the organized safe dataset has not yet been generated during the guided lab, do the supplied paper activity only. No missing tools need to be installed. Do not inspect system logs or unrelated processes. Never expose usernames, full home paths, device IDs or private data in evidence.

### 10.2 Required paper laboratory

1. Draw the original write diagram from memory and add a read-hit and read-miss path. Label process RAM, kernel RAM, device cache (possibly volatile/protected) and persistent media. Explain why CPU caches are separate.
2. On paper, trace the one-byte `ABCDE` → `ABXDE` change at each boundary. Mark which layer might contain the only new copy, and when a new reader can see it under the stated assumptions.
3. Cover the result columns of the original scenario table. Fill all four rows, state the assumptions and explain why unsynchronized does not mean certain loss.
4. Trace the new-artifact timeline t0–t3 and separately describe an error at t2. Distinguish file contents, directory entry and application multi-file consistency.
5. Calculate the 100 × 4 KiB batching example and the partial-final-batch problem using the formulas. Clearly mark S inputs and C outputs.
6. Explain one relevant industry example and one trade-off between the frequency of synchronization and a recovery requirement.

### 10.3 Optional read-only observation and ordinary mutation workflow

If Case G is already safely organized, verify the working folder visually and confirm `dataset/docs/notes.txt` is a known trusted regular file with no link traversal. Open the file in a trusted plain-text viewer, not in an unknown application. The supplied canonical contents are `G: café` followed by one LF (9 UTF-8 bytes). Compare the displayed text and exact logical size in the file properties panel to the supplied values; if exact line ending or bytes are not exposed, record U. Close the viewer normally. Reopening the known file and seeing the same text provides an observation of current readability, not proof of a page-cache hit, storage-media access or durability.

If you are already at the authorized mutation step in the guided sample workflow, observe that workflow rather than creating another mutation for this lesson. The prescribed separate mutation copy is `mutation/notes.txt`; the baseline remains `dataset/docs/notes.txt`. The intended edit appends ASCII `!` before the final LF, giving 10 UTF-8 bytes if encoding/newline behavior stays unchanged. Editors may transform bytes; report actual results, not an assumed length. Follow the lab's safe new-destination and baseline comparison procedure and close the editor. Do not repeat or perform this write early just for Lesson 13.

A successful save message and subsequent readable copy are ordinary user-level observations. Do not claim a library flush occurred, identify which cache served the read, or claim a successful file/directory synchronization without appropriate evidence. No power-loss test or direct I/O is needed or permitted. If any optional observation is unavailable, record U and use the supplied paper record below. Later core live hash and directory-copy restore requirements are unaffected.

### 10.4 Evidence worksheet (fill actual values or U)

| Evidence item | Learner entry | Label and interpretation |
|---|---|---|
| Platform/tool, sanitized case alias | | O if observed; omit personal paths. |
| Workspace checked and safe? | | O if inspected; otherwise paper route. |
| Known file path and expected size | `dataset/docs/notes.txt`, 9 B for G | S; not a live measurement. |
| Exact size reported by tool | | O or U if unavailable. |
| Readable content matched expected visible text? | | O or U; does not establish byte equality. |
| Editor save/readback of permitted mutation copy, if already applicable | | O or U; no claim of crash survival. |
| Actual cache-hit/miss status | U unless directly established | Ordinary viewing does not prove a cache hit. |
| File and directory sync completed? | U unless established separately | No sync required here. |
| Durability after crash established by this activity? | No | C reasoning; no crash tests performed. |
| Four-state scenario and batching calculation | | S/C; attach paper reasoning. |
| Errors, limitations, safe decision | | O/I/U as appropriate; stop on uncertainty. |

**Supplied fallback:** S — Case G note 9 B, a hypothetical permitted viewer displays `G: café`, and a hypothetical editor reports success for a separate mutation copy. Its text is readable on reopening. Nothing is provided about sync completion, storage-cache behavior or an actual failure. Correct conclusion: visibility/readability in the supplied scenario is compatible with either cached or persisted bytes; durability remains unestablished. Do not label this as O. The author-verified reference for this lesson consists of model arithmetic and source/structure review, not a real crash-recovery test.

## 11. Industry applications and engineering reasoning

| Engineering context | Why the concepts matter | Appropriate foundational conclusion |
|---|---|---|
| Backend file upload | An upload can be accepted before the intended recoverable storage state exists. | Define what the acknowledgement means; handle partial I/O and failures. |
| Data engineering export | A parser can open a newly written CSV while its last records or namespace are not yet durable. | Validate content, define publication boundary and retain prior good state as required. |
| ML training checkpoint | Losing recently acknowledged checkpoint bytes or names can waste compute and prevent restart. | Choose persistence and recovery requirements, check file and directory scope, verify loadability later. |
| Logging and monitoring | Frequent small log writes are costly if each is synchronized; batching changes recovery exposure. | Classify critical versus best-effort records by contract, not by an assumption that all logs are durable. |
| Database and storage systems | They must coordinate acknowledgement, ordered persistence and consistency across updates. | Understand the distinction; transaction protocols and WAL design are deferred. |
| Containers and remote storage | A process path may map to layered, mounted, virtualized or remote storage. | Obtain the actual storage contract; host or container API names alone are insufficient. |

An engineer should ask: What bytes and metadata must survive? Which failures must be tolerated? What previous valid state is retained? At what point may a client or another pipeline consume the output? How are errors surfaced? What performance budget applies? What independent recovery verification is required? These questions precede API and performance tuning.

### 11.1 Worked design discussion (no implementation)

A training job publishes a model file and a separate metrics JSON. Suppose the model and metrics are independently flushed and readable, but a failure occurs while the metrics file is still being updated. A filesystem may recover consistent structures, yet the application may have a model from one generation and metrics from another. Synchronizing each file at different points is not a transaction across both. A later design must define a consistent publication protocol, versioning or commit representation as appropriate. Do not infer this protocol from a successful `close` call. Lesson 14 and later distributed/database topics develop the necessary concepts.

A dataset loader reads a file twice and the second operation seems faster. This is compatible with cache reuse, but many other effects can alter latency. Because this lesson prohibits benchmarking and cache manipulation, record no timing or cache-hit conclusion from that experience. A production engineer would use a controlled methodology later, not a casual stopwatch comparison.

## 12. Common misconceptions and diagnostic reasoning

| Misconception | Correct reasoning |
|---|---|
| A successful write means every byte has reached persistent media. | Ordinary buffered writes may be accepted by the OS before writeback and sync. Check actual byte count and relevant persistence contract. |
| A library flush is equivalent to `fsync`. | The former forwards library output; the latter requests file-state synchronization at the OS/storage boundary. |
| Sync can persist bytes still in a private buffer. | Those bytes must reach the appropriate underlying file state first. |
| A cache hit means the file is durable. | A cache can contain modified bytes that are not yet persistent. |
| A page-cache miss proves a physical disk read. | The lower layer may have cached data or another way to satisfy the request. |
| A clean page proves every device cache has been persisted. | Clean page bookkeeping and device persistence are not identical. |
| File sync necessarily persists a new filename. | Relevant directory changes may need separate synchronization with supported semantics. |
| Close always synchronizes all data. | Close releases resources; library flushing and OS/device persistence differ. |
| Failed sync means definitely no bytes were written. | Some bytes may have persisted; the requested guarantee is not established. |
| Nonvolatile SSD media makes every SSD write immediately durable. | Controller caches, firmware, ordering and failure models matter. |
| A 90% sync-wait reduction is a 90% reduction in total runtime. | Other costs were omitted; no workload runtime was measured. |
| A durable file is a backup and proves the data is correct. | Persistence, redundancy, independent recovery, byte integrity and semantic correctness are separate. |

For diagnosis, start with the expected operation and the observed return value. Establish whether the observation concerns a library, kernel, filesystem, device or application-level contract. Check the intended file identity and path only through safe known context, state what the current observation does and does not prove, and stop on an unsafe or unconfirmed condition. Later engineering modules cover production instrumentation and safe error handling.

## 13. Independent exercises

Attempt without the answer key. All numerical cases are supplied models, not real measurements. No executable low-level command or modification is required.

1. Define buffer, cache and page cache in your own words. Distinguish application cache, library buffer, CPU cache and controller cache.
2. Reproduce the original layer diagram and label the typical volatility of each memory location. Explain why a protected device cache may alter the durability boundary.
3. Explain a library-buffer hit, a page-cache hit and a page-cache miss. Does any single one prove a particular physical storage operation occurred?
4. With four 4 KiB regions, region 1 initially cached, and requests 1, 0, 0, 2, 1, assume no read-ahead or eviction. Compute hits, misses, hit percentage and next-layer fetched bytes.
5. Trace `ABCDE` → `ABXDE` from private buffer to successful buffered write and then successful scoped file sync. When is the new byte visible under the stated local assumptions? When can you make the scoped persistence assertion?
6. Distinguish dirty cached data, clean cached data, and writeback. Explain why a clean page by itself is not a device durability guarantee.
7. Reproduce all four original scenario-table results and the assumptions needed for each. What does “no durability claim” mean?
8. Explain what a library flush does and why the intended order of handing bytes to the OS before requesting synchronization matters.
9. Describe Linux `fsync` and `fdatasync` at awareness depth. Why is file length a possible metadata requirement? Why does synchronizing a file not automatically synchronize its parent directory?
10. Contrast Windows `FlushFileBuffers`, Linux `fsync` and macOS synchronization awareness. Why is a universal cross-platform recipe inappropriate?
11. For a newly created artifact, trace the t0–t3 timeline from section 6.4. Explain what is not guaranteed if a hypothetical failure follows t2. No exact recovery outcome may be asserted beyond the model.
12. An ordinary write succeeds, sync reports an I/O error, and close returns success. Can the application report durable publication? Explain why neither definitely all nor definitely none of the bytes being durable follows.
13. Calculate the required 100 × 4 KiB example: total bytes and KiB, counts and extra waits for batches of 1 and 10, and percentage reduction of modeled sync wait. Explain the changed exposure window.
14. Solve 23 writes of 2 KiB, five per batch, 3 ms per sync, including final partial batch. Compare per-write and batched waiting.
15. For 72 writes of 1 KiB, compare batches of 6 and 8 at 4 ms per sync. Calculate payload, counts, waits and maximum batch payload. Why is the faster modeled option not necessarily acceptable?
16. A file reopens with exactly the expected text after a save. State what is observed, what remains unknown and what must not be inferred. Would a correct hash calculated through ordinary file access alone prove power-loss recovery?
17. Complete the safe observation worksheet or the supplied fallback. State the correct label for a supplied file size, a calculated count, a real viewer result, and unknown storage-cache state. Explain why no crash or cache manipulation is permitted.
18. A data export has a CSV and JSON summary that must describe the same generation. Explain why successfully synchronizing the files separately does not automatically establish application consistency, why a filesystem journal is not a backup, and what engineering requirements should precede choosing a persistence strategy.

## 14. Answer key and remediation

1. A buffer temporarily holds data to coordinate transfers; a cache retains reusable data; the OS page cache holds file data and may retain modifications. A private stream buffer need not be visible to other processes, an application cache may store derived values, CPU cache is hardware memory acceleration, and device cache is downstream storage-controller state. Their lifetimes and persistence contracts differ.
2. Reproduce section 5.1. Private/library and kernel buffers in ordinary RAM are volatile under the declared power-loss model. Device caches may be volatile or protected. Media is persistent under the specified failure model, not indestructible. A protected cache can participate in the durability boundary if its protection and protocol guarantees cover that failure.
3. Library hit serves data already in the stream buffer; OS cache hit serves relevant file data already cached; miss obtains data from another layer. None alone identifies every downstream device operation; a lower cache may serve a miss.
4. Hit, miss, hit, miss, hit. Three hits, two misses, `3/5=60%`. Next-layer fetched data `2×4096=8192 B=8 KiB` only under the model.
5. Private preparation does not establish visibility. After the full ordinary OS write succeeds, a properly ordered coherent local reader of the same object can normally read `ABXDE`. After applicable successful file synchronization with a compliant storage stack and no other undermining changes or errors, the synchronized file state is expected persistent for the declared model. This is an existing-file example, not a claim about a new directory entry.
6. Dirty means modified cached data awaits the required writeback; clean means no tracked outstanding modification to the backing representation; writeback transfers changes toward storage. Device state and final persistence require their own contract. Real state transitions may overlap.
7. See section 6.3: private output not necessarily visible/no guarantee; successful buffered OS write normally visible/no guarantee; successful file sync expected persistent in file scope, not necessarily new name; necessary file and directory syncs expected relevant bytes and namespace persistent under supported semantics. All assume the stated local coherent access, operation results and failure model. No guarantee is not proof of definite loss.
8. The library requests forwarding of pending data to its underlying stream; a file sync operates on the relevant OS-managed state. Intended bytes still in private memory cannot be synchronized by the file descriptor alone.
9. Linux `fsync` synchronizes file data and associated metadata; `fdatasync` also synchronizes metadata needed for data retrieval, such as a changed length, but can omit metadata not required for retrieval. A directory entry is a separate namespace update. Supported directory synchronization may be necessary, with operation-dependent ordering.
10. Windows uses a handle-based file-buffer flush with applicable rights and semantics; Linux uses a descriptor-based file synchronization contract. macOS may have additional platform-specific synchronization requests. Neither names nor superficial API similarities establish equivalent directory, device and failure guarantees across all systems.
11. t0 private only; t1 accepted and visible in the assumed local model but unsynchronized; t2 file-scope persistence expected but the new name may not be recoverable; t3 relevant namespace and bytes expected persistent under supported semantics and successful operations. No universal exact post-crash contents can be inferred at unsynchronized stages.
12. No. Failed sync means durability not confirmed. Close may release a descriptor despite prior failures, and some state might have already reached media. Report the error and protect the prior valid state; do not claim success or blindly retry a stale descriptor.
13. `409,600 B = 400 KiB`; 100 syncs, 200 ms versus 10 syncs, 20 ms; 180 ms saved, 90% modeled reduction. Ten-write batches can leave up to 40 KiB of newly submitted logical payload per batch without the next explicit successful sync guarantee. This is not a universal data-loss bound.
14. `47,104 B = 46 KiB`; `ceil(23/5)=5` syncs, 15 ms; per-write 23 syncs, 69 ms. Difference 54 ms. Last batch contains three writes.
15. `72×1024=73,728 B=72 KiB`. Batch 6: 12 syncs, 48 ms, 6 KiB maximum batch. Batch 8: 9 syncs, 36 ms, 8 KiB maximum batch. Difference 12 ms. Recovery objectives, elapsed time between successful syncs, actual workload and storage behavior determine acceptability.
16. Readability and observed rendered text match are observations; exact bytes may need separate verification. Even a matching hash at the time of reading does not prove volatile data was persisted. Cache state, sync state and failure recovery remain unestablished without appropriate evidence.
17. Supplied size S; calculated count C; real viewer result O; unavailable cache state U. Paper result is not a practical observation. Use only the safe permitted route; real crash and cache experiments risk unrelated data and are outside scope.
18. Separate file sync operations do not make a multi-file transaction; the filesystem's internal consistency guarantee does not ensure matching application generations or independent recovery copies. Define the artifact contract, publication boundary, allowable failure and recovery window, handling of errors, storage guarantees, integrity checks and independent backups before choosing a strategy. Advanced protocols are deferred.

If an answer conflates visibility with durability, redraw the diagram and identify the precise evidence supporting each assertion. If arithmetic is incorrect, restate all units, apply the ceiling only to sync count, and include the last partial batch. For an API-scope error, compare the table in section 7 and explain why directory persistence is separate. For an unsafe answer, return to section 10, solve a fresh paper variant, and do not attempt live operations until the rule is understood.

## 15. Mastery and completion criteria

Score 0 = unable, 1 = partial or assisted, 2 = independently correct. All required competencies below need 2 at their stated depth before lesson progression. Optional live observation may use the supplied paper equivalent; the module's later core live hashing and directory-copy restore gates are not waived.

| Required competency | Evidence required |
|---|---|
| Layer model (M) | Reproduce the original diagram, add hit/miss path, distinguish five cache/buffer roles and volatility boundaries. |
| Dirty data/writeback (M) | Explain dirty state, deferred writeback, device-cache limitations and why success at one layer does not prove persistence. |
| Visibility/durability (M) | Correct all four original table rows and t0–t3 failure reasoning with assumptions. |
| API scope (M concepts/A APIs) | Distinguish library flush, file sync, metadata and directory persistence, close, Windows and macOS caveats. |
| Error handling (M) | Explain why failed sync prevents durability claims; no certainty of total loss or success. |
| Mathematical reasoning (M) | Correct 100-write example, counts, waits, units and a partial-last-batch variant; state the latency/throughput trade-off. |
| Safe evidence (M) | Complete worksheet with S/C/D/O/I/U/V used correctly; no prohibited operations or unsupported durability claims. |
| Engineering transfer (M) | Explain one workload's persistence requirements, why durable file state is not application-level consistency or backup. |

Record one diagram, the four completed state decisions, the calculations, the worksheet, and a teach-back in [learning-notes.md](learning-notes.md). Remediate any score below 2 and retest with a fresh example. Revisit after 24 hours and one week. Complete the relevant buffered-I/O formative questions in [practice-questions.md](practice-questions.md) and the final gates in [module-review-and-mastery-check.md](module-review-and-mastery-check.md) when available. No learning completion is established merely by reading the answer key. The guided case workflow is in [Labs/01-organize-inspect-and-verify-a-sample-dataset-guided-lab.md](Labs/01-organize-inspect-and-verify-a-sample-dataset-guided-lab.md).

## 16. Learning summary and next lesson

Buffered I/O allows data to be retained temporarily for efficient movement. Cached file data can satisfy reads and can hold unsynchronized modifications. Successful library output, OS write, file synchronization, directory synchronization and resource release are different events with different scopes. A claim about durability must name the state, the guarantee and the applicable failure model, and it depends on checked outcomes and a compliant storage stack. A local readable file or verified hash is not alone evidence of power-loss recovery. Batching can reduce modeled synchronization waiting, but changes the interval and payload for which persistence has not been explicitly confirmed.

**Next lesson:** [14-journaling-atomic-renames-and-crash-recovery-intuition.md](14-journaling-atomic-renames-and-crash-recovery-intuition.md). It explains how filesystem recovery mechanisms and namespace publication relate to these persistence boundaries. Advance only after meeting the lesson criteria and explicitly choosing to continue.
