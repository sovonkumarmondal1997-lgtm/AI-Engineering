# 09 — Storage Caches, Write Buffers and Durability

**Module:** `06-Storage-Devices-and-Data-Persistence/`  
**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C02-Computer Hardware and Processor Architecture/`  
**Version:** 1.0 · foundational instructional baseline  
**Depth:** Core — layered buffering, acknowledgement, persistence and failure reasoning. Awareness — synchronization, flush, Force Unit Access (FUA), power-loss protection (PLP), ordering and crash consistency.  
**Previous:** [08 — Partitions, volumes and formatting concepts](08-partitions-volumes-and-formatting-concepts.md)  
**Next:** [10 — RAID, redundancy versus backups awareness](10-raid-redundancy-versus-backups-awareness.md)

## 1. Introduction and learning outcomes

Suppose you save an important file. The application displays “saved,” and the file can be opened immediately. Has every changed byte actually reached a medium that retains it if electricity disappears? Not necessarily. The file may be visible because the operating system remembers the newest bytes in RAM. A storage controller might also report a completed operation while temporarily retaining the data in its own memory. At each boundary, “completed” must be understood in relation to the guarantee that boundary provides.

This lesson connects three earlier ideas. RAM and some caches are volatile; HDD magnetic recording and NAND flash are nonvolatile under ordinary power removal. A file is a logical object managed by a filesystem, not a direct physical address. Finally, performance measurements refer to a defined boundary, not every stage of a request. The same boundary discipline is essential for durability. Fast acknowledgement can be valuable, but it is not evidence of persistence.

Imagine an AI training application that spends hours computing parameters, then writes a checkpoint. If the software reports success too early, a system crash could leave a newer checkpoint missing or inconsistent, even if its filename appeared during execution. A well-designed checkpoint workflow makes the intended durability and recovery conditions explicit. You do not need to implement one now; your task is to understand why those conditions matter.

After studying, independently:

- Explain the different purposes of buffers and caches, including overlap between their roles.
- Trace bytes from application/library memory through OS page cache, filesystem, driver/controller and persistent media.
- Mark at least three acknowledgement boundaries and identify volatile state at each.
- Compare write-back and write-through at a particular layer without making an end-to-end guarantee.
- Explain application/library flush, file synchronization, device flush, FUA and device PLP at awareness depth.
- Distinguish persistent file content from persistent metadata and directory entries.
- Predict outcomes in the original A/B failure timeline and the independent A/B/C case under their stated assumptions.
- Distinguish persistence, durability, availability, integrity, crash consistency and recoverability.
- Explain why close, successful read-back and a reported write throughput are not proof of crash survival.
- Reason about latency versus exposure, report assumptions and errors, and complete the mandatory mastery gate without performing real crash or synchronization experiments.

## 2. Prerequisites, notation and safety

### 2.1 Readiness check (attempt before reading answers)

| Earlier knowledge | Recall question | Expected prerequisite reasoning |
|---|---|---|
| Module 04 CPU organization | Where does data reside during a store into ordinary RAM? | In the processor/memory hierarchy, not necessarily secondary storage. |
| Module 05 memory hierarchy | Why is a dirty write-back cache line different from a clean one? | Its newer data have not yet been propagated to its backing layer. |
| Topic 02 NAND | Does NAND retain data without ordinary continuous power? | Yes, within device and retention limitations; this is not a guarantee against every failure. |
| Topic 05 FTL | Why does a controller need current mapping metadata? | To find current logical data at its physical location. |
| Topic 07 metrics | What does a completion rate measure? | Completions per second at a named boundary, under a defined workload. |
| Topic 08 organization | Why is a filename not an LBA? | A filesystem maps file identity and offsets through logical storage abstractions. |

If any answer needs guidance, revisit the corresponding earlier lesson and attempt a new question before advancing. Score 0 for not demonstrated/incorrect, 1 for partial or guided, 2 for independent and correct. Do not promote a guided response directly to mastery.

### 2.2 Notation and evidence

| Symbol or label | Meaning |
|---|---|
| A, B, C | Distinct illustrative versions of a file's data, not physical addresses |
| t0, t1, t2, ... | Ordered events, not necessarily equally spaced instants |
| B, KiB, MiB | Byte; 1024 bytes; 1,048,576 bytes (when B is a unit rather than version label) |
| s, ms, µs | Seconds, milliseconds, microseconds |
| N | Number of records or requests, as defined locally |
| w | Assumed bytes or records per second, with explicit units |
| T | Elapsed interval in seconds, unless otherwise stated |
| L | Stipulated synchronization cost in seconds or milliseconds as labeled |
| M / S / D / O / U | Manufacturer-reported / synthetic input / derived expected result / actual permitted observation / unavailable or unverified |

All timelines and numerical fixtures in this file are **S**; their calculated outcomes are **D**. They are not actual observations, simulator results or device guarantees. An unknown layer or state remains U. The symbols A/B/C refer to versions except where a byte unit is explicitly attached to a quantity.

### 2.3 Mandatory safety boundary

Read [the module orientation](README.md) and [laboratory safety guide](Labs/README.md). This particular lesson uses paper reasoning only, even if you later elect the module's optional observation track O. Do not run filesystem synchronization, cache flush commands, forced write-through or direct-I/O tests, change cache policies, interrupt power, disconnect devices during activity, open hardware, modify firmware, change partitions or test recovery by overwriting files. Do not create a new storage workload to obtain evidence for this topic. API names are conceptual vocabulary, not runnable instructions. Ordinary safe OS eject is appropriate during normal authorized removable-device use, not an experiment here.

No additional software, privileges, purchases or external drive is needed. Stop if existing hardware reports a problem; do not diagnose a failing drive through repeated reads or writes. Keep sensitive device identifiers and paths out of the journal. A paper-only trace earns full credit; it cannot be labeled an actual crash observation.

## 3. Fundamental concepts: buffer, cache and acknowledgement

A buffer is temporary holding space that allows a producer and consumer to progress at different rates or in different-sized units. For example, an application may collect small log messages and hand a batch to the operating system. This can reduce the number of handoffs. The bytes may exist only in process memory while they wait.

A cache retains information so later accesses can be served faster, or so writes can be combined or scheduled efficiently. A filesystem page cache can contain a recently read portion of a file, a newly modified portion waiting to be written, or both. The same region may act as a buffer and a cache. The terms emphasize purpose, not necessarily different physical memory chips.

A clean cache entry agrees with the corresponding backing representation at that layer. A dirty entry contains a modification that still has to be propagated at that layer. A clean OS page is not automatically evidence of persistent media content: a device could have acknowledged the corresponding write in a volatile internal cache. Dirty status is always relative to the particular backing layer.

Acknowledgement is a report that an operation met the completion contract at the reporting boundary. The report may be implicit in a return value or explicit as a completion notification. It is not a generic claim that every downstream operation is complete. Always ask: who acknowledged what, to whom, under which contract, and what errors were checked?

| Property | Buffer emphasis | Cache emphasis |
|---|---|---|
| Primary purpose | Temporarily stage or batch work | Avoid repeated work or improve access efficiency |
| Typical contents | Pending output, input awaiting consumption | Recent data or modified copies |
| Can be volatile? | Yes | Yes |
| Can be nonvolatile? | Yes, depending on design | Yes, e.g. NAND-based cache |
| Completion implication | Defined by handoff contract | Defined by policy and backing layer |

A volatile buffer is not wrong by design. It improves performance and allows independent subsystems to operate efficiently. The engineering challenge is to align performance with the required failure guarantees. A temporary progress display can tolerate losing its latest update; a financial transaction or published model checkpoint may require a stronger promise.

### 3.1 Write-back versus write-through

In a write-back policy, a modified value can be accepted into a cache and propagated later. Multiple modifications to the same location may be combined. Acknowledgement can be fast, but a volatile dirty entry creates a window during which the newer state may disappear. In a write-through policy, updates are propagated to the backing layer as part of the write policy; the exact completion condition depends on the interface. This reduces delayed propagation at that layer, but does not eliminate all other buffers.

```text
Write-back, illustrative one layer:
producer -> cache [new dirty data] -> later propagation -> backing layer
        <- early acknowledgement

Write-through, illustrative one layer:
producer -> cache -> backing layer
        <- acknowledgement under that layer's write contract
```

The backing layer in this drawing might itself be volatile. Consider an OS cache that immediately submits a write to a device; the device accepts it into DRAM and reports completion. That OS-level behavior alone cannot prove that data are now on persistent media. Conversely a protected device cache may provide an appropriate persistence contract for a specific power-failure scenario without forcing every acknowledged byte to already be in its final NAND location. The guarantee, not a universal assumption about the exact physical location, is what matters.

| Policy consideration | Write-back | Write-through |
|---|---|---|
| Responsiveness | May acknowledge earlier | May wait for backing-layer handoff |
| Coalescing | Can combine multiple dirty updates | Less opportunity at this particular layer |
| Volatile exposure | May retain dirty data | Limits deferred propagation at this layer |
| End-to-end durability | Not implied | Not implied by policy name alone |
| Use choice | Performance with an explicit persistence contract | When more immediate propagation is useful |

These are qualitative trade-offs, not guaranteed latency rankings. Real systems may combine policies and schedule writes concurrently. Do not change caching settings to verify the comparison.

## 4. The layered write path

The original module architecture is reproduced below. Study the arrows as changes of responsibility rather than an exact physical wiring diagram.

```text
application (buffer, if any)
       | write/flush at application boundary
       v
OS page cache / filesystem metadata
       | filesystem synchronization / ordering requests
       v
block layer -> device queue/controller (possible volatile cache)
       | device flush / FUA where supported
       v
persistent media + necessary metadata
```

### 4.1 What happens at each layer?

1. **Application/library buffer.** A program creates bytes in its own memory. A language library may stage them before asking the OS to write them. A successful library-level operation may mean the bytes are accepted by the library rather than submitted to the kernel. Some interfaces do not have such a buffer.
2. **Operating system page cache and filesystem.** The kernel may accept the bytes in RAM and mark relevant cached regions dirty. The filesystem tracks where file contents belong and may also change metadata such as size, allocation and directory information. It can arrange background writeback. A normal successful write can precede persistence.
3. **Block layer and driver.** The filesystem's work becomes requests against logical storage addresses. The driver and lower layers communicate those requests, possibly batching, splitting or reordering eligible work. Hardware and software queueing mean submitted work need not have reached media. Exact path depends on storage topology; remote and virtual storage add layers.
4. **Device controller.** A drive accepts commands and coordinates internal data movement. A controller may use volatile DRAM or other caches. The SSD FTL may update data placement and metadata; an HDD controller may schedule writes to recording regions. Completion can reflect device-specific caching policies and command semantics.
5. **Persistent media and necessary metadata.** Information must be retained in a form that the relevant recovery mechanism can locate and use after the specified failure. Merely retaining some bytes without their mapping or file metadata may not satisfy the application's requirement. Persistent storage is not invulnerable: devices can fail, media may become unreadable, and logical errors can still destroy useful information.

A read follows a related path in the reverse data direction, but cache hits can terminate the physical access early. Reading back bytes after writing can confirm visibility or some content correctness at the current interface. It cannot establish that power removal would preserve those bytes. Even reading after closing and reopening can still use cached pages.

### 4.2 Three acknowledgement points and one stronger boundary

```text
process / library  --accept-->   acknowledgement A1
       | library handoff
       v
OS / filesystem    --accept-->   acknowledgement A2
       | block request
       v
controller         --complete--> acknowledgement A3
       | persistence contract fulfilled (data + required metadata)
       v
recoverable persistent state    acknowledgement A4, if required and checked
```

| Boundary | What the illustrative completion means | What is not established by it alone |
|---|---|---|
| A1 library acceptance | Data accepted in program's buffer | OS receipt, device receipt, durable state |
| A2 OS write acceptance | Data accepted at OS write interface | Device completion or persistence |
| A3 device ordinary completion | Device reports request complete | Persistence if its contract permits volatile cached completion |
| A4 successful required sync | Stated persistence contract satisfied under assumptions | Universal atomicity, survival of unrelated failure domains or backup availability |

These are logical milestones; a real API may combine or omit them. A3 can already be durable if the command and device contract require it. A4 is meaningful only if the correct data reached the sync scope, required metadata and ordering were covered, errors were checked, and every relevant layer honored the contract. The table is not a protocol specification.

### 4.3 SSD pseudo-SLC and volatile controller memory

Recall Topic 02. Some SSDs program part of their NAND in a mode resembling one-bit-per-cell storage, commonly called pseudo-SLC. This can improve burst write performance before data are moved or folded into denser NAND representation. Such a NAND-based cache is not the same as volatile DRAM. Controller DRAM may hold mapping information and, depending on the design, temporary user data. A drive may be DRAM-less and still have temporary internal state; do not infer cache behavior merely from product categories. NAND-backed caching does not by itself establish correct recovery of every mapping update, host-buffered byte, directory entry or multi-file operation. Performance behavior during and after a cache fills is implementation- and workload-dependent.

## 5. Persistence-related mechanisms (awareness)

The word flush is used in multiple contexts. It is not one universal operation. Distinguish the scope of each mechanism, the errors it can return, and the conditions under which a claim is valid.

| Mechanism | Scope or intent | What it does not establish alone |
|---|---|---|
| Library flush | Push library-buffered data to underlying stream/layer | Completion of OS and device persistence work |
| Normal OS writeback | Propagate dirty OS state according to OS policy | Application's required commit point at a particular time |
| File synchronization | Request persistence of file content and applicable metadata under API contract | Every directory entry, unrelated file or external backup |
| Device cache flush | Request persistence of relevant prior cached writes according to device/stack contract | Data still held solely in the application or OS |
| FUA | Request persistence before completion of the particular write | Persistence of unrelated previous writes or multi-file atomicity |
| PLP | Protect a defined subset of device-internal state across power loss | Host RAM, independent backup or all device/site failures |
| Safe removal workflow | Coordinate ordinary OS shutdown of access to removable storage | Permission to unplug during active work or a crash experiment |

### 5.1 Library flush and OS synchronization

A library may have buffered output even after a program has asked it to write. A library flush normally hands pending output to the underlying stream; for ordinary buffered file I/O, this can mean the OS receives it. It does not mean that the OS has completed storage synchronization. A close operation may flush library state, but close alone is not a generic end-to-end durability contract. Errors can occur during write, flush, synchronization or close. A caller must interpret each API's documented return and error behavior; “requested” and “succeeded” are different facts.

On Linux, `fsync` is the name of a file synchronization interface. Conceptually, it asks the OS to persist changed data and associated metadata for the file and waits for the storage completion contract, reporting failures. The name is presented here only so you can recognize it in later engineering lessons. A file sync does not necessarily make its directory entry durable. A newly created file may have retained contents but no surviving pathname after a crash if the necessary directory metadata is not durable. Renaming can also require attention to directory state; exact requirements depend on the filesystem, operating system and operation. No actual synchronization procedure is needed here.

On Windows, `FlushFileBuffers` is an interface for flushing buffered data associated with a file handle. It has its own return values and scope. Windows file caching and Linux page caching are examples of different operating-system implementations, not proof that every API offers identical failure guarantees. Files on network, virtual or cloud-backed storage can add further acknowledgement boundaries. Consult the relevant contract in later modules rather than transplanting assumptions.

### 5.2 Device flush and Force Unit Access

Device-level flush and FUA are lower-layer mechanisms. A cache flush can force relevant previously accepted device writes into a nonvolatile state according to the stack and device contract. Force Unit Access asks that completion of a particular write occur only after its data meet the specified nonvolatile-storage condition. It is useful to distinguish “previous completed writes” from “this particular write.” Lower layers may implement or emulate such requests through different mechanisms. These semantics do not magically include data the host has never sent. Nor does a request-specific FUA operation automatically make other writes durable, or establish the ordering of an entire higher-level transaction.

For a conceptual example, suppose payload P must become durable before a later marker M says P is complete. If M is persistent but P is not, recovery might incorrectly trust the marker. An appropriate ordering and synchronization contract is needed for both. A device flush and a request-specific persistence requirement may participate in that contract, but designing a complete crash-safe filesystem or transaction protocol is deferred to later modules. Do not attempt to issue these commands to a real device.

### 5.3 Device power-loss protection (PLP)

Power-loss protection refers to device features intended to preserve defined internal state when input power disappears. Some enterprise SSD implementations use capacitors to supply limited energy to the controller after an unexpected power event. This may allow firmware to finish certain pending programs or preserve necessary mapping information. Coverage varies by model and implementation; some designs protect data already at rest or metadata without providing equivalent protection for every pending user write. The actual specification and operating envelope matter.

PLP is not an uninterruptible power supply for the host. If an application buffer or dirty OS page contains the only copy of a newer value, a drive cannot independently reconstruct data it never received. PLP does not make the device immune to wear, controller failure, accidental deletion, corruption or site loss. It cannot replace independent recoverable copies. A vendor-reported PLP feature is M, not an O observation of recovery.

## 6. Original roadmap failure timeline

Before reading the explanatory table below, draw a file with existing version A, then add a newer version B only in volatile host memory. Mark exactly which state is persistent. Predict the effect of losing host power and repeat with a successful synchronization branch. Keep the assumptions attached to the prediction.

**Worked failure timeline (synthetic).** `t0`: persistent file contains A. `t1`: program writes B and receives success, but B exists only in volatile host cache. `t2`: sudden power loss before any synchronization. Under this stated model A is still durable and B may be lost; real systems can have partial writes or metadata effects. Alternate `t2`: file synchronization succeeds and the assumed honest stack commits data and required metadata; `t3`: power loss; B expected durable for the stipulated failure model. If creating a new filename, directory durability is a separate requirement. If sync reports failure, do not declare success; investigate and follow recovery design. No claim of universal atomic overwrite.

### 6.1 Branch-by-branch reasoning

| Event | Newest visible version at host | Persistent version in stipulated model | Explanation |
|---|---|---|---|
| t0 | A | A | A and required metadata already durable. |
| t1 | B | A | Write accepted, but B remains only in volatile host cache. |
| t2, unsynchronized power loss | Not accessible while powered off | A | B disappears with volatile state in this model. |
| After recovery of first branch | A | A | Assumed previous state intact and reachable. |
| Alternate t2, successful sync | B | B | Assumed honest stack and relevant metadata committed. |
| Alternate t3, power loss and recovery | B after recovery | B | Expected under the stipulated power-loss model. |

The first branch does not say that every unsynchronized write is lost in real systems. Some may have reached persistent storage before the failure. Others may be partially retained or have affected metadata. The model deliberately says B exists solely in host cache and A has not been overwritten on media. Under these assumptions the prediction is definite. The alternate branch assumes that the successful sync contract covers the data and all metadata needed for the modeled recovery. Neither branch implies atomic replacement for arbitrary real writes.

### 6.2 Original independent A/B/C case

Assume an existing recoverable file contains A on persistent storage. A newer version B is in OS RAM and has not reached the device. The application has since prepared C only in its own volatile library buffer. The hypothetical sudden loss of power removes both volatile layers; A and its metadata remain intact. What remains? A. B and C are not recoverable from these volatile copies. If C were flushed from the library into the OS but remained there, it would still be lost in the stipulated model. If only B were successfully synchronized while C remained in the application buffer, B would be recoverable, not C. A synchronization cannot include a version the file interface has never received.

```text
Before modeled failure                  After modeled recovery
Application buffer: C  (volatile)      C: absent
OS cache:           B  (volatile)      B: absent
Persistent file:    A  (intact)         A: recoverable
```

This trace describes complete versions abstractly, not a guarantee of atomic updates on real media. If a model changes the persistent version or permits partial writes, recalculate its outcome using the new assumptions. Never make a real power cut to confirm it.

### 6.3 New-name and error branches

Suppose the bytes of a newly created file are retained, but the directory entry that associates those bytes with the intended name is not durable. The model does not guarantee that the file can be reopened at that name after recovery. That is a different question from whether bits remain on the medium. For a rename, both the visibility of the intended name and recoverability of the contents matter. A correct durability contract covers required namespace metadata as well as data.

If the synchronization API reports an error, the safe engineering conclusion is “required durability not established.” The error does not prove that no bytes were saved; some operations may already have succeeded. It also does not prove that all bytes were saved. Mark the state unknown unless the failure model explicitly provides more information. Escalate according to an approved recovery design rather than declaring a checkpoint valid or repeating unsafe tests.

## 7. Persistence, durability, availability, integrity and recoverability

| Concept | Question it answers | Illustrative counterexample |
|---|---|---|
| Persistence | Is the state retained across ordinary power removal? | RAM-only bytes disappear. |
| Durability | Does the intended state survive the specified failure model for the relevant period? | A persistent local copy can be lost in a device failure. |
| Availability | Can authorized users/services access data when needed? | An offline backup may be sound but not immediately accessible. |
| Integrity | Does the content and structure agree with intended information? | A live mirrored file can contain a copied corruption. |
| Crash consistency | Is the recovered state structurally or logically consistent with the defined recovery contract? | A completion marker survives but its required payload does not. |
| Recoverability | Can a needed valid state actually be restored through an authorized process? | A backup exists but cannot be read or lacks necessary metadata. |

Persistence is a property of a retained representation; durability is a promise with a failure scope and a time horizon. A single copy might survive loss of power while failing to survive loss of the entire drive. A redundant online copy can improve availability yet replicate a mistaken deletion. An older independent backup may be correct and durable but unavailable until restored. Integrity checking (for example, comparing against a trusted known-good checksum) helps detect changes; it does not recreate missing bytes or by itself prove durability. A checksum must itself be trustworthy, and the restored content must meet the required semantics.

### 7.1 Failure domains and ordering

A failure domain is the scope of components that may fail together. Host power loss can remove application and OS RAM at once. Device electronics failure may make local persistent contents inaccessible even if NAND cells retain charge. A shared enclosure, power supply or site can affect several devices simultaneously. Logical partitions on one disk share physical failure exposure. The exact domain determines the appropriate mitigation. The next topic introduces RAID and independent backups; do not assume either solves every domain.

Ordering concerns the relative persistence of related operations, not just the order in which an application issues them. Consider a payload record and a separate “ready” marker. The system should not declare the object valid merely because a marker was issued later. If recovery expects both, it must have a contract covering both. Actual journaling, atomic rename, transaction logging and distributed consensus are deferred. The goal is to recognize the risk, not implement these protocols now.

## 8. Quantitative intuition: performance and exposure

No numerical latency, cache size or write endurance is universally guaranteed. The following invented models supplement the conceptual roadmap; each states exactly which effects are included. Use exact units and check the boundary before interpreting the result.

### 8.1 Buffered throughput is not media throughput

Assume a program hands 64 KiB to a volatile buffer in 2 ms, and all 65,536 bytes are accepted. The rate at that acceptance boundary is `65536 / 0.002 = 32,768,000 B/s = 32.768 MB/s = 31.25 MiB/s`. No media completion time is supplied. No physical-drive throughput or durability can be inferred. If a later modeled synchronization takes another 8 ms and guarantees those exact bytes and necessary metadata, then end-to-end elapsed time from initial submission is `2 + 8 = 10 ms`. The committed-payload rate for this isolated non-overlapping operation is `65536 / 0.010 = 6,553,600 B/s = 6.5536 MB/s = 6.25 MiB/s`. The two numbers answer different questions; neither is a measured hardware result.

### 8.2 Periodic commit and potential exposure

Assume an ideal stream of 200 records/s, 1 KiB per record, no overwrites, no pauses, and successful instantaneous persistence checkpoints exactly 5 seconds apart. Every record since the last successful checkpoint remains only in volatile buffers. Let elapsed time since that checkpoint be `T` seconds. The nominal unsynchronized record count is `w × T` (integer count under the stated discrete fixture). Bytes exposed in this model equal `N × 1024`. Immediately before a scheduled checkpoint, up to 1000 records or 1,024,000 B (1000 KiB, 0.9765625 MiB) may be exposed. At a stipulated instant 3 seconds after a checkpoint, 600 records or 614,400 B are exposed. These quantities model missing updates, not a probability of data loss. Actual writeback may occur earlier; sync may take longer or fail; a record may be partially written. Real crash exposure cannot be computed from a configured interval alone.

### 8.3 Synchronization frequency versus latency

Assume 100 records, each accepted serially in 0.1 ms. Each explicit durability boundary adds a fixed 4 ms; no overlap, idle, errors or other costs. Strategy X waits for a successful commit after every record; Strategy Y accepts groups of 10 then commits each group. X elapsed time `100 × (0.1 + 4) = 410 ms`; Y elapsed time `100 × 0.1 + 10 × 4 = 50 ms`. Their complete-job committed-record rates are respectively `100 / 0.410 ≈ 243.90 records/s` and `100 / 0.050 = 2000 records/s`. These are not application IOPS unless one record maps exactly to one measured operation at the chosen boundary. In the simplified Y case, up to ten accepted records can be awaiting the current group's durability acknowledgement. The delay from a record's acceptance to its group commitment is different from the average job throughput. Batching may improve throughput but delay the user's durability acknowledgement; real synchronization costs and overlap are workload-dependent. If a user was promised durability per record immediately, reporting success before group commit would violate that contract.

| Model | Main relationship | Key assumption |
|---|---|---|
| Acceptance throughput | D / T | T measured at acceptance boundary |
| Commit throughput | D / T_commit | Completion includes required persistence |
| Potential uncommitted count | w × T | Constant rate, no earlier persistence, specified interval |
| Serial batch elapsed time | N × t_accept + groups × L | No overlap, fixed costs, all commits succeed |

## 9. Real-world engineering relevance and trade-offs

In databases, the application may report a commit only when the required log or replicated state meets a specific contract. Not every database setting provides the same durability semantics. In logging, performance and loss tolerance may differ between diagnostic logs and audit records. In machine learning, a checkpoint may contain weights, optimizer state and metadata; the existence of one file or a completion message does not establish that the entire checkpoint is usable. A model registry or artifact publisher may need an explicit ready-state contract before consumers can use an artifact. Distributed services introduce remote acknowledgements: the server receiving a request is not equivalent to every replica retaining it. These are examples of the same general boundary principle, not instructions for advanced implementations.

| Scenario | Engineering question | Appropriate reasoning at this stage |
|---|---|---|
| Training checkpoint | Can the last reported checkpoint be loaded after the stated failure? | Identify all required contents, metadata, acknowledgement and separate recovery copy. |
| Dataset staging | Is a copied dataset usable and complete? | Separate copy completion, content validation and durability requirements. |
| Model artifact publication | Can a consumer safely trust a ready marker? | Identify required persistence ordering and validation. |
| Database transaction | What does the commit response promise? | Name the specific failure model and persistence boundary. |
| Application logging | How much recent logging can be lost? | Decide acceptable exposure before optimizing buffering. |
| Removable storage | Can the device be safely removed? | Follow normal OS safe removal; do not conduct unplug tests. |

Trade-offs include more synchronization cost versus narrower exposure; batching versus acknowledgement delay; cache capacity versus sustained performance; recovery complexity versus failure protection; independent copies versus capacity, operational and access-control costs. A faster device does not remove the need for a correct acknowledgement contract. The right choice follows business requirements and failure analysis, not merely peak IOPS.

## 10. Guided paper exercise: mark the boundary

Use a blank page or the [learning journal](learning-notes.md). Write S at the top. No file operations are required.

1. Draw the original layered path from Section 4. Mark library acceptance, OS acceptance and ordinary device completion. Add a fourth marker for a successful required persistence contract. Draw a failure boundary around volatile host memory and a separate device boundary.
2. Fill the following table without reading the check. Assume no background writeback; each step occurs atomically within this educational model; A is initially retained and recoverable; B moves between layers without modifying persistent media until step 4. At step 3 the device cache is volatile and not protected. At step 4 the correct sync succeeds and covers necessary metadata. At step 5 C remains solely in the application buffer.

| Step | Event | App/OS/device latest pending state | Recoverable version after stipulated power loss |
|---|---|---|---|
| 0 | Initial durable A | ___ | ___ |
| 1 | B accepted by library | ___ | ___ |
| 2 | Library flush hands B to OS | ___ | ___ |
| 3 | Device acknowledges B into volatile cache | ___ | ___ |
| 4 | Required persistence succeeds for B | ___ | ___ |
| 5 | Application prepares C only in buffer | ___ | ___ |

3. For each step explain why a successful read-back, if possible, would not change the modeled failure outcome. Write one condition that would alter the model (e.g. prior completed persistence of B).
4. Mark the point where a file's new name would also need persistence for successful recovery at that name. State why a failed sync is not evidence of successful durability.
5. Compare the answer key. Preserve the first attempt and append a dated correction. Independently redraw the path without looking at the diagram.

**Expected check (D):** steps 0–5 yield A, A, A, A, B, B respectively. The location of the sole newer pending version is none, library, OS, device cache, none, library. In this fixture the device is unprotected, all volatile state is lost, and no later version reaches media until step 4. A read-back merely provides visibility while powered. If a different model has persistent device completion, step 3 can differ. Mark these predictions, not actual observations. If you need guidance, score 1 or 0 and retry on a fresh case.

## 11. Independent practice (attempt before opening solutions)

Answer in your own words, label S/D and name boundaries. Show intermediate units where appropriate. Use only paper or an ordinary calculator. Do not run any device operations.

| ID | Exercise |
|---|---|
| Q01 | Define buffer and cache, then explain how one OS memory region could perform both roles. |
| Q02 | Compare write-back and write-through at the OS layer when the device has a volatile cache. Can either policy name prove end-to-end durability? |
| Q03 | Draw application → OS → device → media. Mark three acknowledgement points and explain which may be volatile. |
| Q04 | A is persistent; B acknowledged only in host RAM; power fails before any propagation. Predict the outcome, then repeat if B and its needed metadata have been successfully committed. |
| Q05 | A is persistent; B is in a volatile device cache; C is only in an application buffer. Device PLP is assumed to preserve B and required metadata. Which version survives the stated whole-system power failure? What if PLP is absent? |
| Q06 | A new file's bytes are durable but its directory entry is not guaranteed durable. Is recovery at the intended filename established? Why? |
| Q07 | Distinguish library flush, file sync, device flush and FUA. Explain why FUA for B does not prove durability of unrelated A. |
| Q08 | A file sync reports failure after a write was acknowledged. What should the application report? Does the error prove no bytes were stored? |
| Q09 | A buffer accepts 128 KiB in 4 ms; a subsequent non-overlapping durability step takes 16 ms. Calculate acceptance and committed payload rates in MB/s and MiB/s. |
| Q10 | Assume 80 records/s, 2 KiB each, all uncommitted for 3 seconds. Calculate record count and exposed bytes; state one condition that makes this model unsuitable. |
| Q11 | Compare 60 records, 0.2 ms acceptance each and 3 ms per successful commit. Calculate total time for individual commits and batches of 6, no overlap. Explain the trade-off. |
| Q12 | Give separate counterexamples showing that persistence is not availability, availability is not integrity, and PLP is not an independent backup. |

### 11.1 Worked solutions (read only after independent attempt)

**Q01.** A buffer stages data for a later handoff, while a cache keeps data to speed access or reduce work. OS cached dirty pages may hold recent data for reads and stage writes for later propagation. Volatility and actual policy matter more than the name.

**Q02.** Write-back can defer OS propagation, while write-through propagates under the OS layer's policy. Both can ultimately hand data to a volatile device cache. The next boundary's contract and the required synchronization determine persistence. The policy names alone are insufficient.

**Q03.** An acceptable drawing marks library acceptance before OS receipt, OS acceptance before media commitment, and ordinary device completion before or after persistence depending on its contract. Label potential volatile buffers and a stronger successful persistence boundary. A drawing showing only media acknowledgement without upstream buffers misses the requested reasoning.

**Q04.** A remains in the first model because B is solely in volatile RAM. In the alternative, B is recoverable under the stated successful sync, honest stack, metadata and failure assumptions. Do not extrapolate to arbitrary partially completed writes.

**Q05.** B remains in the PLP branch because the fixture expressly guarantees its preservation and recoverability. C is lost in either branch because the device never received it. Without protection and with no prior persistence of B, A remains under the stated assumption that A was not altered. Actual PLP models require exact documentation, not this fixture.

**Q06.** No. The file's contents and the directory's name-to-object association are separate pieces of state. The stated conditions do not establish that the pathname remains valid. Exact recovery behavior depends on filesystem and operation.

**Q07.** Library flush hands data to the next layer; file sync requests required file persistence; device flush covers relevant device-cached writes; FUA attaches a persistence requirement to a particular write. FUA for B does not alone establish the persistence of unrelated A or a multi-file commit. All depend on documented contracts and errors.

**Q08.** Report that required durability was not established, and preserve the error for authorized handling. Some bytes might already have persisted; do not conclude that none did, or that all did. Do not publish the object as verified based on the original acknowledgement.

**Q09.** 128 KiB = 131,072 B. Acceptance interval = 0.004 s, rate = 32,768,000 B/s = 32.768 MB/s = 31.25 MiB/s. Commit interval = 0.004 + 0.016 = 0.020 s, rate = 6,553,600 B/s = 6.5536 MB/s = 6.25 MiB/s. The denominators include different work; the second is a stipulated end-to-end model.

**Q10.** 80 × 3 = 240 records. Each 2 KiB = 2048 B. Exposure = 240 × 2048 = 491,520 B = 480 KiB = 0.46875 MiB. Prior persistence, variable arrival, overlapping updates or failed commits would invalidate the simplified inference.

**Q11.** Acceptance cost = 60 × 0.2 = 12 ms. Individual commit cost = 60 × 3 = 180 ms, total 192 ms. Batches = 60/6 = 10; commit cost = 30 ms, total 42 ms. Batch throughput is higher under the assumptions; individual records can wait longer for their durability acknowledgement in a batch. Do not acknowledge durability before its contract is met.

**Q12.** An offline intact copy retains data but is not immediately accessible. A live corrupted file is accessible but lacks integrity. PLP might protect internal pending writes against power loss, yet cannot restore a version deleted from the device or survive loss of the entire drive. Independent recoverable copies are needed for those protection goals.

## 12. Misconceptions, diagnostic reasoning and remediation

| Misconception or symptom | Correct reasoning | Safe response |
|---|---|---|
| “Save succeeded, therefore power loss cannot hurt it.” | Identify what the success means at that boundary. | Draw the path and specify the failure contract. |
| “Close means everything is physically stored.” | Close is not a universal sync guarantee. | Examine API semantics conceptually. |
| “Read-back proves durability.” | It can read from cache. | Distinguish visibility from survival. |
| “All SSD caches are DRAM.” | Pseudo-SLC can be NAND-backed. | Record cache type as unknown if not documented. |
| “Write-through guarantees all layers.” | Policy applies to its layer. | Identify lower-layer buffers. |
| “FUA makes all prior writes safe.” | Scope is the specific write; ordering is separate. | Identify which data the contract covers. |
| “PLP protects dirty host pages.” | Device cannot preserve data it never received. | Identify host and device failure boundaries. |
| “A file sync always saves the directory entry.” | Directory metadata can need separate synchronization. | Distinguish contents from name. |
| “Sync error means nothing reached disk.” | Actual retained state may be uncertain. | Mark required durability unestablished. |
| “Persistence means backup.” | Retention is not independent recovery. | Specify failure domains and recovery copies. |
| “Test by pulling power or disconnecting.” | Unsafe and outside scope. | Use paper timelines only. |

When diagnosing a claim, ask in order: what data/version, which layer, which completion, which state is volatile, which metadata, which failure, and what evidence? If you cannot answer a question, report uncertainty instead of choosing an optimistic interpretation. If a real machine reports an I/O error or warning, stop any optional practical activity, preserve existing important data through authorized processes and seek qualified help. Do not alter settings or repeat experiments.

## 13. Mastery assessment — independent fresh attempt

Complete all three original mandatory competency groups. These are not an industry certification; they establish readiness for the next lesson. Keep the first attempt and write corrections separately. No physical tests are required or permitted here.

### M1 — Classify six statements

Classify true or false **and explain why**, naming the relevant boundary or failure assumption.

1. An application-level buffered write can succeed before the operating system receives the bytes.
2. A successful ordinary write and subsequent read-back necessarily demonstrate survival of sudden power loss.
3. Write-through at one layer does not automatically eliminate volatile caching in downstream layers.
4. A file's successful synchronization necessarily makes every newly created directory entry durable.
5. Device PLP necessarily preserves data held solely in host RAM.
6. A persistent online copy can be available while containing unintended corruption.

### M2 — Correct both failure traces

Trace X (fresh version names): existing durable file X0, newer X1 accepted solely in volatile host cache; assume no propagation and previous media state intact. A whole-host power loss occurs. Draw the recovered state. Then change only the final event: required file and necessary metadata sync succeeds before the failure, with honest layers. Identify the recovered state and one limit of the claim.

Trace Y: existing durable Y0; Y1 is in OS cache, Y2 only in a library buffer. No newer version has reached media. Predict recovery after the stipulated power loss. Next suppose Y1 is committed successfully while Y2 remains solely in the library; predict recovery. Explain why device PLP alone cannot preserve Y2. State how an error or missing directory durability would affect your confidence.

### M3 — Draw and defend the layered path

On a blank page draw application/library buffer → OS page cache/filesystem → block layer/driver → controller/cache → persistent media + necessary metadata. Mark at least three acknowledgement points, one successful required persistence boundary and host versus device power-loss exposure. Explain library flush, file sync, device flush, FUA and PLP at the prescribed awareness depth. Add a note for a new filename, a reported synchronization error and the difference between persistent storage and a recoverable backup. Do not add executable commands.

### 13.1 Answer and assessment key (after attempt)

M1: true, false, true, false, false, true. An acceptable explanation identifies library buffering; cache visibility versus power survival; layer-specific policy; separate directory state; device protection scope; and access versus correctness, respectively. Correct guessing alone is not score 2.

M2: X0 then X1 under the revised successful-sync branch; no general atomic-overwrite or other-failure guarantee. Y0 then Y1 under the revised branch; Y2 was never delivered to the device. An error leaves required persistence unestablished. A new pathname requires the corresponding metadata guarantee. The prior durable versions are stipulated intact, not inferred for real failures.

M3: compare with the original diagram and Section 4.2; the drawing must make every layer and boundary explicit, distinguish potential versus guaranteed volatile loss, and explain all five named mechanisms without claiming universal protection. Check the required metadata and error notes. An attractive drawing without a correct explanation is partial.

| Competency | Score 0 condition | Score 1 condition | Score 2 condition | My score / evidence |
|---|---|---|---|---|
| M1 six statements | Incorrect or missing | Some correct or guided | All six independently correct with explanations | ___ |
| M2 both traces | Incorrect or missing | Partial trace or prompted correction | Both traces and alternative outcomes independently correct with caveats | ___ |
| M3 layered diagram | Missing or unsafe reasoning | Partial labels or guided explanation | Complete independent diagram, acknowledgements, failure boundaries and mechanism distinctions | ___ |

All three groups must reach 2 (6/6 as an administrative sum only; no compensation). Safety and evidence-integrity vetoes must be clear. A paper prediction mislabeled as observed recovery violates evidence integrity. Performing or proposing a destructive test as required activity violates the learning safety contract. Stop and remediate on paper; do not erase the original attempt. A fresh retry can change version names, which layer retains the newest value, which sync is in scope and the assumed failure. Check new answers against the state assumptions, not memory of the previous answer.

## 14. Study close and next-topic handoff

Record date, goal, explanation, layered sketch, assumptions, units, first attempt, correction, source identifier if consulted, evidence label, remaining question, revisit trigger, score and safe relative evidence alias in [learning-notes.md](learning-notes.md). Revisit after 1–3 days and before the integrated capstone. In the project, AC09 requires correct storage organization and durability reasoning; AC11 requires health, redundancy and recovery distinctions, and AC12 requires evidence-backed recommendations. See [project acceptance criteria](Projects/project-acceptance-criteria.md). Your paper timeline is a legitimate D result, not a measured recovery test.

Remember: data location, completion boundary and failure guarantee are distinct. A buffer may improve throughput without adding persistence. A sync request and a successful sync are not equivalent. Durable content may still need metadata to be recoverable by name. PLP has a device-specific scope; it cannot rescue host-only data. Persistence is not an independent backup. This reasoning is a foundation for filesystems, databases, data pipelines, model checkpointing, artifact publishing and reliable distributed services, whose implementations are deferred.

Proceed to [10 — RAID, redundancy versus backups awareness](10-raid-redundancy-versus-backups-awareness.md) only when all three core groups are independently at 2 and both vetoes clear. The next lesson extends the failure-domain model from one storage path to multiple devices and separate recoverable copies.
