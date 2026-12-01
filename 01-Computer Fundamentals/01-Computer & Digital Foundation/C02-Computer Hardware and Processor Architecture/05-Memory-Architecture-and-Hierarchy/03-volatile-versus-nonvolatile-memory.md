# 03 — Volatile versus Nonvolatile Memory

**Module:** `05-Memory-Architecture-and-Hierarchy/`  
**Category:** `C02-Computer Hardware and Processor Architecture/`  
**Version:** 1.0 — instructional baseline  
**Depth:** Core conceptual mastery of power-dependent retention, durability and backup; introductory awareness of write buffering and storage technology.

Read [README.md](README.md), complete [lesson 02](02-registers-cache-ram-and-secondary-storage-hierarchy.md), and keep [learning-notes.md](learning-notes.md) available. All timelines, capacities, versions and failure scenarios used for calculation below are synthetic teaching examples. The exercises require only paper, a pencil and an ordinary calculator. No forced shutdown, power disconnection, real memory access, storage stress, firmware changes, commands or programming are required.

## 1. Introduction — why information must survive different events

Imagine writing a calculation on a whiteboard while keeping a completed report in a notebook. The board makes it easy to change numbers repeatedly. The notebook gives you a record you can revisit. If someone erases the board, you may recover the last recorded result from the notebook, but you cannot recover an unrecorded calculation simply because the notebook exists. If the notebook itself is destroyed, having written the calculation there is insufficient.

Computers face a similar problem. A processor needs quickly accessible state while it works. Applications also need some results to remain available after they stop running, after a restart, or after a failure. These needs are related but not identical. Engineers select memory technologies and design data-saving procedures to meet them.

- **Volatility** describes whether a storage technology needs sustaining power to retain information reliably.
- **Persistence** describes the ability of information to remain available beyond a specified event or lifetime.
- **Durability** describes whether an accepted update survives the failures covered by a defined contract.
- **Backup** provides a recoverable copy of information for a defined loss or damage scenario.

A computer can contain nonvolatile storage and still lose unsaved work. A file can be saved yet not protected against loss of its device. A backup can exist yet be too old to recover the most recent changes. To explain any of these outcomes, ask: *Which version exists where, what event occurred, and what guarantees were established before it?*

## 2. Learning objectives and boundaries

After studying this lesson, independently:

- Define volatile and nonvolatile memory in terms of sustaining power and reliable retention.
- Classify registers, SRAM cache, ordinary DRAM, NAND flash, magnetic storage, ROM and EEPROM.
- Explain at a conceptual level how powered state, stored charge or magnetic state can represent information.
- Distinguish technology-level retention from application-level crash durability and backup.
- Draw the path from an application update through volatile buffers and the storage stack to persistent media.
- Explain what a save acknowledgement establishes only when its contract is known; recognize unknown or incomplete persistence.
- Explain why a UPS does not change DRAM into a nonvolatile technology and why power-off is not a security-erasure guarantee.
- Analyze a small hypothetical failure timeline, quantify uncommitted work and identify the last recoverable version under stated assumptions.
- Explain trade-offs in capacity, access speed, density, endurance, power, cost and recovery without claiming universal hardware characteristics.
- Correctly classify five fresh examples and distinguish retention, durability and backup in an independent failure scenario.

| Depth | Treatment |
|---|---|
| Core | Volatility, retention, persistence, durability, classification, write path, buffer risk, UPS limitations, backup and conceptual failure reasoning. |
| Introductory | SRAM feedback, DRAM charge restoration, flash charge state, magnetic recording, firmware storage, flush and protected buffers, application acknowledgements. |
| Deferred | Detailed SRAM/DRAM cells and refresh timing (lesson 04), CPU cache write policies (09), latency and bandwidth calculations (10), ECC (13), storage internals and durability mechanisms (Module 06), filesystem and file-format semantics (Module 10), security erasure and recovery design (Module 14). |

The lesson does not prescribe production durability APIs, storage configuration, backup products or recovery guarantees for an actual system. Such decisions require platform-specific documentation and validated requirements.

## 3. Prerequisite assessment

Recall the distinctions from lessons 01–02 and earlier modules: bits and bytes, CPU register state, a cacheable memory access, ordinary RAM, storage, and the OS as software that manages resources.

Try these before reading the short answers:

| Check | Question |
|---|---|
| P1 | If a register holds 5, does an instruction adding 1 automatically create a file containing 6? |
| P2 | Does 16 GiB installed RAM mean an SSD also has capacity 16 GiB? |
| P3 | A byte at address `0x20` holds `7A`. Is its address the same as its value? |
| P4 | How many bytes are in 1 MiB? |
| P5 | If an L1 cache misses, must the CPU directly read a file from an SSD? |
| P6 | An exercise asks you to unplug the computer to observe memory loss. What should you do? |

**Expected prerequisite reasoning:** P1 no; register arithmetic alone creates no file. P2 no; separate resources. P3 no; the label and content have distinct meanings. P4 2^20 = 1,048,576 B. P5 no; another cache or main memory may supply the request. P6 decline the unsafe activity and use the paper model. If any answer was uncertain, revisit the corresponding lesson and explain it on a new example before continuing. Safety is mandatory before practical work.

## 4. Fundamental concepts: state, power and retention

### 4.1 What is stored state?

A bit is a logical value of 0 or 1. A physical device represents that value using a physical state. Examples include a circuit maintained in one of two stable conditions while powered, a capacitor's electrical charge, a charge-dependent threshold state inside a nonvolatile cell, or the magnetization of a region on a disk.

A read interprets the state to recover information. A write changes the state to represent new information. **Retention** is the ability to preserve that representation within specified operating or storage conditions for a period of time. Merely knowing that a device is capable of representing a bit does not tell you how long that bit can remain reliable.

### 4.2 Volatile memory

Volatile memory requires sustaining power to retain its logical contents reliably. Ordinary CPU registers, SRAM (static random-access memory) and DRAM (dynamic random-access memory) belong to this class. They are used for the live computational state because they can support the access patterns and timing needed by running computations.

If sustaining power disappears, the system cannot rely on those logical contents remaining valid. This is not the same as proving every physical trace disappears immediately. Residual information may remain temporarily under some conditions. Do not use power-off as a verified method of erasing confidential information.

Power is necessary but not sufficient for correct state. A reset, software overwrite, memory error, crash or other failure can make information unavailable even while some components are powered. A volatile device is not immune to these events just because electrical power is present.

### 4.3 Nonvolatile memory

Nonvolatile memory retains information without continuous sustaining power, within specified retention conditions. NAND flash in SSDs, magnetic disk media, read-only memory (ROM) and electrically erasable programmable read-only memory (EEPROM) are examples. They need suitable equipment and power for many read or write operations, but their storage mechanism does not require continuous sustaining power to retain the recorded information.

Nonvolatile does not mean permanent, infinitely rewritable, indestructible or automatically recoverable. Retention can depend on temperature, age, prior wear, manufacturing technology and the device's specified conditions. Media can fail. A controller can malfunction. An application can overwrite valid contents or leave inconsistent metadata. The physical retention property does not prevent any of those failures.

### 4.4 Three independent questions about a memory device

| Property | Question to ask | Example |
|---|---|---|
| Access method | How can the device or interface locate information? | Random access versus sequential/block-oriented operations. |
| Writability | Can stored contents be changed, and how? | Mask ROM is fixed during manufacture; EEPROM can be rewritten within limits. |
| Volatility | Must sustaining power be provided for reliable retention? | Ordinary SRAM is volatile; EEPROM is nonvolatile. |

The term RAM describes an access concept, not a universal definition of volatility. In this curriculum, ordinary system RAM generally means volatile DRAM; SRAM is also normally volatile. Other memory technologies can provide random access with nonvolatile retention. Similarly, ROM is not another name for every kind of nonvolatile storage.

## 5. How common technologies retain bits

These are original conceptual models, not electrical schematics or product specifications. Actual circuits and data encoding differ by device.

### 5.1 Registers and SRAM: powered state

A register is a group of state-storage elements that hold a value for the processor. Ordinary register-file circuits and SRAM bit cells retain state through powered circuitry. A stable feedback arrangement can maintain one logical state until a write changes it, as long as the conditions for operation hold.

```text
       sustaining power
              |
              v
      [ powered state circuit ] <--- write new value
              |
              +-------------------> read current value

Power unavailable: valid logical state no longer guaranteed.
```

A typical SRAM cell uses powered feedback with access devices. It does not need periodic DRAM-style refresh under normal powered operation. The word static does not mean permanent. More cell-level detail belongs to lesson 04.

### 5.2 DRAM: charge and periodic restoration

A common DRAM cell represents a bit using charge on a tiny capacitor. Charge leaks, so sensing and restoration circuitry must periodically restore the stored information while memory is operating. This recurring activity is called **refresh**. The charge level and actual bit interpretation depend on the design.

```text
     write / restore
           |
           v
      [ charge state ] ----> sensing circuit ----> logical value
           |
           +---- charge can leak over time

Sustaining power and refresh maintain reliable logical state.
```

DRAM refresh preserves information in volatile memory; it does not write it to a disk, create a backup or make the data nonvolatile. A UPS that maintains power can allow a working system to continue refreshing DRAM, but the underlying cells still depend on power and refresh. Detailed read/restore behavior is the next lesson.

### 5.3 Flash: nonvolatile electrical state

Flash memory is a semiconductor technology in which stored charge affects how a cell responds electrically. The encoded state can persist when external power is removed. Common flash designs use electrically isolated charge-storage structures or charge-trapping mechanisms. A controller manages the translation between logical data and physical cells in a storage device such as an SSD.

```text
Logical data -> storage controller -> programmed cell state
                                          |
                         retained within specified conditions
                                          |
                         read sensing when device is powered
```

Flash is electrically programmable and erasable; changing data involves constraints on program/erase operations. Repeated program/erase activity wears cells. Actual endurance, retention and usable capacity depend on the technology and controller. Do not assume a universal cycle count, retention duration or throughput. Flash is not just DRAM with a longer refresh interval. The programming mechanism is different.

### 5.4 Magnetic disk: nonvolatile magnetic state

A hard disk drive (HDD) records information in magnetic media. A powered mechanism positions a read/write head and accesses the encoded data. The stored magnetic state can remain after the drive is shut down, while the motor and access electronics require power to operate. Mechanical movement and the organization of recorded sectors affect access time. Device failure, physical damage and other risks remain possible.

### 5.5 ROM and EEPROM: firmware and retained settings

ROM stands for read-only memory. A traditional mask ROM has fixed contents. EEPROM stands for electrically erasable programmable read-only memory, a rewritable nonvolatile technology subject to device-specific limitations. Firmware, the software that helps hardware initialize and operate, may be stored in ROM or flash rather than in volatile RAM alone. Some devices use EEPROM for small retained configuration records. Actual firmware storage depends on the product; some firmware executes from a copied image in volatile memory.

Do not change firmware or EEPROM settings to demonstrate retention. Knowing where a stored program originates is sufficient here.

### 5.6 Technology comparison

| Resource or medium | Typical information held | Retention class | Main qualification |
|---|---|---|---|
| Ordinary CPU registers | Current operand and control state | Volatile | Named state is not an automatically saved file. |
| Ordinary SRAM CPU cache | Copies or modified blocks of memory | Volatile | Some modifications may exist in cache before a lower level receives them. |
| DDR4 DIMM using ordinary DRAM | Resident programs and working data | Volatile | Refresh and power needed; DIMM is a module form, not itself a retention mechanism. |
| DDR5 ordinary DRAM module | Resident working data | Volatile | Different interface generation does not imply nonvolatile storage. |
| NAND flash SSD media | Files and other logical blocks | Nonvolatile | Controller may use volatile buffers; not all acknowledged writes are necessarily persistent. |
| Magnetic HDD media | Files and blocks | Nonvolatile | Device still has electronics, potential buffers and failure modes. |
| Mask ROM | Fixed program or lookup data | Nonvolatile | Not an ordinary writable workspace. |
| EEPROM | Retained small data or settings | Nonvolatile | Device-dependent write and retention constraints. |
| Firmware flash | Program image and sometimes settings | Nonvolatile | Updates and integrity require a separate contract. |

The classification applies to the stated medium or state, not necessarily to every component in the same enclosure. An SSD can contain both nonvolatile flash and volatile controller DRAM. A DIMM with special retention or backup hardware must be assessed by its actual specification; do not assume such features exist on ordinary DDR modules.

## 6. Volatility, persistence, durability and backup

The four terms answer different questions. Establishing one is not sufficient to establish the others.

| Concept | Unit of reasoning | Typical question | What is not established |
|---|---|---|---|
| Volatility | Physical storage mechanism | Will sustaining power be required to retain logical state? | Application recovery or secure erasure. |
| Persistence | Information and lifetime | Will this version remain available beyond this event? | All-failure survival or existence of a backup. |
| Durability | Accepted operation and specified failure model | Will an acknowledged update be recoverable after the stated crash? | Protection against unlisted failures or arbitrary corruption. |
| Backup | Recovery copy and procedure | Can I recover a suitable version if the original is lost? | Recovery of changes never included in the backup. |

A **failure model** is an explicit description of the events for which a system promises a particular outcome. Examples: an application stops, the operating system crashes, electrical power disappears, one storage device is destroyed, a file is accidentally deleted. Each event can affect different resources. When asking whether data is durable, always specify which events are covered.

A useful introductory decision procedure is:

1. Name the required information and version.
2. Identify where each copy exists and whether the location is volatile.
3. Identify the completed operation and its actual guarantee.
4. Name the failure being considered.
5. Decide which complete and valid copies are available after that failure, or mark the answer unknown.

For example, version 3 in RAM and version 2 on an SSD are different states of the same logical document. Saying “the computer has an SSD” tells you nothing about whether version 3 was saved to that SSD.

### 6.1 Retained bytes versus recoverable information

Recovering a file requires more than the retention of a few bytes. The application may need a complete data structure, storage metadata, the correct version and an intact file. A write can be interrupted partway through, or an update can leave inconsistent related records. A filesystem or database may provide protections, but they must be verified for that specific system. A claim about stored physical bits is weaker than a claim about a recoverable application state.

This distinction is why we will use explicitly complete versions in the paper models. Real systems can also have partial, inconsistent or inaccessible versions. Never infer real crash behavior from the simplified model.

## 7. The write path: from a program update to persistent media

### 7.1 Why buffers exist

A buffer is a region that holds data temporarily while another operation is being prepared or carried out. Keeping data in a fast buffer can let a program group many small writes, avoid waiting for every individual I/O operation and make efficient use of a device. This efficiency introduces a distinction between receiving a request and completing it at a particular persistence boundary.

A simplified file-write path is:

```text
 APPLICATION                    STORAGE STACK                  DEVICE
 +--------------+       +--------------------------+     +-----------------+
 | Edited state | ----> | OS / filesystem buffers  | --> | Device buffer   |
 | (usually RAM)|       | and I/O request handling |     | (may be volatile)|
 +--------------+       +--------------------------+     +--------+--------+
                                                                  |
                                                                  v
                                                         +-----------------+
                                                         | Persistent media|
                                                         +-----------------+
```

The boxes describe functional stages, not a required physical wiring path. Some systems combine, bypass or replace buffers. CPU caches support execution of the software above, but a store instruction to ordinary cacheable RAM does not itself mean the filesystem or storage device received the update. The hardware cache policies of lesson 09 are a separate issue.

At different stages, data can be pending. It may exist as an application object, an OS buffer, an I/O request, an entry in a device's own buffer or a committed media representation. Copies can coexist. A version may be visible to another reader before it is guaranteed to survive power loss.

### 7.2 Save, acknowledgement and flush

An **acknowledgement** is a report that some operation has been accepted or completed according to its interface. It might mean the application accepted an edit, the OS accepted a write request, the device completed a command or a stronger persistence condition was met. The word successful alone does not define which of these was promised.

A **flush** is a request intended to push pending data through a specified buffering boundary, according to the interface's rules. For example, an OS can provide an operation that requests buffered file data be sent toward stable storage, and a storage protocol can provide a way to require data reach the device's documented nonvolatile domain. These operations must be used with the appropriate application, filesystem, driver and hardware guarantees. A flush of one layer is not necessarily a flush of all layers. Ordering, metadata, device compliance and error handling can matter.

This lesson teaches the concept, not API usage. Do not issue low-level flush commands or change write-cache settings as a learning activity.

### 7.3 Acknowledgement boundary diagram

```text
        update U        request accepted       durable completion
            |                  |                       |
            v                  v                       v
  [edit buffer] -------> [pending storage path] -------> [valid U on
       RAM                   RAM/device buffers          persistent media]
```

In this example only the final boundary carries the stated power-loss durability guarantee. A real system could acknowledge durably earlier if it provides a protected persistence domain that survives the specified failure; the guarantee must say so. Some devices include power-loss protection (PLP), using design-specific mechanisms to preserve or complete pending writes. Do not infer PLP merely from the fact that the device is an SSD. Even correctly functioning PLP has a documented scope and does not protect against arbitrary device destruction.

### 7.4 Contrast two save contracts

| Hypothetical contract | When acknowledgement occurs | What can be concluded |
|---|---|---|
| A — buffered acceptance | Request accepted in volatile storage path | Update accepted for processing; power-loss survival not established. |
| B — durable acceptance | Complete version and required metadata protected by stated power-loss contract | The acknowledged version is recoverable under that contract's assumed conditions. |

Contract B is not automatically faster or slower in every implementation, and it does not cover every kind of failure. Delaying acknowledgement until a stronger condition holds can add waiting time; grouping updates may amortize some waiting. A properly protected domain may change that trade-off. Actual performance is a measurement question deferred to later lessons.

## 8. Normal shutdown, unexpected power loss and UPS

During a normal shutdown, the operating system and applications may have opportunities to complete pending work and perform orderly cleanup. An application may prompt you to save a document. The OS may flush storage buffers. A successful orderly shutdown is different from an abrupt loss of power, but the existence of a shutdown procedure is not a proof that every application saved every edit or that every device completed every write.

During an unexpected power loss, ordinary volatile state can no longer be relied upon. If a pending update had not reached a durable boundary, it may be lost, partially written or inconsistent. A previously valid persistent version may remain recoverable, depending on the storage and failure model.

An **uninterruptible power supply (UPS)** is equipment that can provide temporary electrical power when the ordinary supply is interrupted. It can reduce the chance of abrupt loss of power and give time for safe shutdown or recovery. Its benefit depends on battery capacity, load, maintenance, connected equipment and the failure. It does not make ordinary DRAM nonvolatile. It does not prevent every application crash, storage fault or accidental deletion. The learner should not test a UPS by removing mains power, disabling a battery or modifying connections.

| Event | Example volatile consequence | Persistent data consequence |
|---|---|---|
| Application exits | Process state may be discarded; unsaved changes may be lost. | Previously completed persistent data may remain. |
| OS crash | Working state and pending operations may be inaccessible. | Recovery depends on the filesystem/device contract. |
| Unexpected power loss | Ordinary registers, SRAM and DRAM cannot reliably preserve state without sustaining power. | Completed persistent data may survive; pending or interrupted updates are uncertain. |
| One disk destroyed | Some live RAM copies may still exist temporarily. | Data on the destroyed disk cannot be relied upon; separate recoverable copies matter. |
| Accidental deletion | The running program may still have some copies in RAM. | Nonvolatile storage can record the deletion itself; retention does not undo it. |

These are possible consequences, not guaranteed outcomes. This course does not involve reproducing failures on real devices.

## 9. Worked examples — reasoning about versions and capacity

### 9.1 Unsaved text versus saved text

Assume a document's complete version V1 is stored persistently. You type a new sentence, producing V2 in the application's live state. Auto-save, recovery files and synchronization are excluded from this example. No other process modifies the file.

- Before save: V2 exists in ordinary RAM; V1 is the last confirmed recoverable version.
- When a save is requested and accepted in volatile buffers: V2 is pending; its durable status is not yet established.
- When a complete save satisfies the stated persistence contract: V2 becomes the new confirmed recoverable version.

If power fails before the last step, V2 is not guaranteed recoverable. In a real system even preservation of V1 during replacement depends on update semantics. For the following paper exercises we explicitly assume the old complete durable version remains intact until a new version completes. That assumption is not a universal filesystem guarantee.

### 9.2 Exact version timeline (synthetic model V)

Assumptions:

- Updates are complete numbered records, each representing a new version of one logical object; versions increase monotonically.
- One durable store contains the last complete committed version. Each commit replaces that version atomically in this paper model; old or new is complete, never partially committed. Real atomicity is not implied.
- A pending request resides in a volatile queue; this toy model commits in order. The queue contains only versions not yet committed.
- The application can acknowledge queue acceptance before a durable commit. A distinct durable acknowledgement is recorded only after commit.
- A modeled power loss discards pending records and live state; committed data remains intact, the device is not destroyed. Other failures need separate analysis.

Initial version is V0, durably committed. The following events all complete in the displayed order; no simultaneous events occur.

| Time (s) | Event | Latest accepted version | Queue after event | Last durable version |
|---:|---|---|---|---|
| 0 | Initial state | V0 | Empty | V0 |
| 2 | Accept V1 | V1 | V1 | V0 |
| 4 | Accept V2 | V2 | V1, V2 | V0 |
| 5 | Commit V1 | V2 | V2 | V1 |
| 6 | Accept V3 | V3 | V2, V3 | V1 |
| 8 | Commit V2 | V3 | V3 | V2 |
| 9 | Accept V4 | V4 | V3, V4 | V2 |

If the modeled failure occurs at t = 10 s (before any more events), the last recoverable version is V2. V3 and V4 were accepted but never committed. There are two pending version records. The difference in version numbers is `4 − 2 = 2` updates. This difference works because the assumptions require consecutive version numbers and in-order complete commits. It is not a general way to count lost writes.

If each pending record is 2 MiB of distinct full-version data stored in the queue, the raw pending payload is:

$$
2\text{ records}\times 2\text{ MiB/record}=4\text{ MiB}=4,194,304\text{ B}.
$$

This is not the same as the final file losing 4 MiB of unique contents: two versions may contain overlapping information. It is the modeled pending record payload. Additional queue overhead is excluded. In a real system an interrupted write may have reached media without a confirmation; do not equate absence of an acknowledgement with proof that the data is physically absent.

Independent check: enumerate accepted versions V1–V4; committed versions V1–V2; the set difference is V3 and V4. Use `2 × 2 × 2^20 B` to verify the byte total.

### 9.3 RAM usage is not file size

Suppose a 12 MiB dataset file is already saved persistently. A hypothetical application loads its entire payload as one 12 MiB copy in RAM, creates a second 12 MiB working copy, and uses 4 MiB for other temporary state. Assume these allocations do not overlap and ignore all other overhead, caches and sharing.

Raw live memory requirement in this model:

$$
12+12+4=28\text{ MiB}=29,360,128\text{ B}.
$$

The persistent input file is still 12 MiB = 12,582,912 B. The two values describe different resources. Editing the working copy has no automatic effect on the original file. If the program saves a new 12 MiB result as a separate file, total raw persistent payload of the two files is 24 MiB = 25,165,824 B, not 28 MiB.

Independent check: subtract the two working allocations and temporary state from the modeled total: 28 − 12 − 4 = 12 MiB, the remaining input copy. Compare with the file ledger separately. Real RAM consumption is workload-dependent and may involve compression, paging, shared mappings or extra copies; the model does not measure it. Do not allocate these quantities on your computer for the exercise.

### 9.4 Checkpoints and recoverable progress

A checkpoint is a recorded representation of enough state to resume work from a designated point under a defined recovery procedure. Suppose a fictional computation completes one step per second, with complete durable checkpoints at steps 0, 4, 8 and 12. It subsequently finishes steps 13, 14 and 15 only in volatile memory. The checkpoint at step 12 is valid, retained and sufficient for resume. There is no subsequent durable log or checkpoint.

After modeled power loss at step 15, the last confirmed recoverable progress is step 12. Work to repeat = 15 − 12 = 3 steps. Under the toy one-second-per-step assumption, recomputation takes 3 s, excluding loading the checkpoint, restarts and other recovery overhead. The checkpoint may save repeated work, but it does not promise the survival of the storage device itself.

A smaller checkpoint interval can reduce the potential amount of lost progress but can add storage traffic and waiting. No universal checkpoint frequency is recommended here. A training system may need model parameters, optimizer state and other context to resume correctly; details belong to later disciplines.

### 9.5 Same-disk copy and independent backup

Assume a 6 MiB document and a second complete 6 MiB copy on the same SSD. The model uses separate files with no compression, deduplication or metadata overhead.

Raw stored payload = 6 + 6 = 12 MiB = 12,582,912 B. There are two files but only one physical device failure domain in this example. A **failure domain** is a group of resources that can be affected together by one failure. If that SSD is destroyed, both files can be lost. A same-device copy can help with certain accidental edits to the original if the copy remains intact, but it is not protection against failure of that device.

Now assume there is one additional validated 6 MiB copy on an independent medium that is unaffected by the defined SSD failure and can be restored. Total raw payload across the three copies is 18 MiB = 18,874,368 B. The independent copy is a recovery option for that particular failure. It may still be affected by other events, such as a shared site disaster, compromised credentials or corruption replicated before detection. Independence, version age, access and a tested restore procedure matter more than simply counting files.

## 10. Engineering trade-offs and limitations

No single technology optimizes all of access latency, capacity, cost, energy, endurance and retention. The memory hierarchy is a combination of resources suited to different responsibilities.

| Dimension | Engineering reasoning | Limitation to remember |
|---|---|---|
| Latency | Nearby register and SRAM state can support frequent computation; ordinary storage access has different costs. | Timing varies by device, access pattern and workload. |
| Density and capacity | DRAM often provides more bits per area than typical SRAM; flash and disk are used for persistent capacity. | Do not generalize across all implementations or generations. |
| Power | Powered state and refresh need energy; nonvolatile media need not be continuously powered to retain data. | Retention power is different from total device power while operating. |
| Endurance | Flash and EEPROM have program/erase or write limits; wear-management mechanisms may extend useful service. | No universal number or lifetime can be inferred from the technology name. |
| Buffering | Delayed or grouped writes can reduce immediate I/O waiting. | Pending updates may be exposed to failures before the required boundary. |
| Stronger durability | A well-defined completion guarantee reduces uncertainty within its failure model. | Waiting, ordering, verification and storage overhead can increase costs. |
| Backup | Independent validated recovery copies can protect against specified losses. | Copies require capacity, maintenance and restore validation; independence is failure-specific. |
| UPS | Can maintain power temporarily and support orderly shutdown. | Finite coverage; no change in intrinsic memory volatility. |

### 10.1 Example engineering decision

A fictional analytics job has a transient intermediate aggregate and a final report. The intermediate aggregate can be recreated from the original input; the report is expensive to reproduce and is required for future use. Keep the actively updated aggregate in working memory while the computation runs. Save the final report using a suitable completion guarantee, and retain an independent recovery copy if loss of the original storage is unacceptable. If recomputing the aggregate becomes expensive, consider an appropriately designed checkpoint. This is a conditional design decision, not a rule that every intermediate result must be written to disk.

Evaluate the cost of losing information as well as the cost of retaining it. For a temporary cache of reproducible results, rebuilding may be acceptable. For irreplaceable records, accepting data without a suitable persistence and recovery plan can be unacceptable.

## 11. Real-world and downstream engineering relevance

| Discipline | Example of the distinction | Boundary at this stage |
|---|---|---|
| Software Engineering | Unsaved document state versus a durable application update. | Language-specific file APIs and error handling are deferred. |
| Data Engineering | Temporary transformation buffers versus committed input/output datasets and resumable checkpoints. | Storage formats, transactions and pipeline recovery protocols are later topics. |
| Backend Engineering | A service response saying “accepted” versus a contract promising a recoverable record. | Database transactions, messaging acknowledgements and idempotency are not implemented here. |
| Distributed Systems | Several copies might share a failure domain; acknowledgement rules determine promised survival. | Replication, consensus and cross-site failure models are deferred. |
| DevOps/SRE | Recovery requires known versions, backups, dependency awareness and tested restoration. | No live fault injection or infrastructure configuration. |
| Machine Learning / Deep Learning | Training calculations in volatile working memory versus saved model/checkpoint artifacts. | Numerical computation, optimizer state and framework-specific checkpoint semantics are studied later. |
| MLOps / ML platforms | Model version availability, recoverability of datasets and checkpoints, restart behavior. | Artifact registries, reproducible pipelines and operational recovery testing are later. |
| AI Infrastructure | Working memory and persistent storage support different needs; loss of transient state need not imply loss of the last durable artifact. | Accelerator memory, device transfers, cluster resilience and storage throughput later. |
| Generative AI / Agentic AI | Temporary request or agent execution state versus deliberately persisted state required for resume. | Agent persistence policies, privacy, storage costs and distributed coordination later. |

A model file remaining on disk does not mean a running inference service survives a power outage. A service can often reload its artifacts, but restart time, dependencies, correctness and availability are separate questions. A reproducible checkpoint can limit recomputation; a backup can support recovery if the primary checkpoint device fails. Neither assertion is established without evidence of the relevant contract.

## 12. Guided practical activity — safe paper-based save-path model

### 12.1 Purpose and preparation

Practice tracing a version from a volatile edit to a persistent version without creating or deleting any real data. Allocate 15–25 focused minutes as a planning estimate. Tools: paper, pencil and optional calculator. Use only the synthetic model below. No system access, power cycling, sleep/hibernation changes, disk commands, physical RAM removal, cache disabling, benchmarking or administrator access is needed.

Draw four labeled boxes: Application, OS pending buffer, Device pending buffer, Persistent media. Use small paper cards marked `V0`, `V1`, `V2`. A card represents a complete logical version, not a physical byte or a real cache line. The model keeps the newest committed version in the last box. The application retains the latest edited version in its first box. For this exercise only, there is a single pending save at a time, no automatic writes, no protected device buffer, and commit atomically replaces the old media version. Once a pending card is transferred, erase its old pending position; this models ownership of a request, not actual physical data erasure.

### 12.2 Predict before moving the cards

1. Put V0 in Application and Persistent media; both buffers are empty.
2. Edit the application card to V1. Predict the last recoverable version if the model loses power here.
3. Request a save: copy V1 into the OS pending buffer. Record that the application-level request was accepted, but do not mark it durable.
4. Transfer the pending V1 card to the Device pending buffer. Predict again.
5. Commit V1: replace the media card with V1, empty the device buffer and record a durable acknowledgement.
6. Edit the Application card to V2, leaving media unchanged.
7. For each step, simulate a hypothetical power loss on a *copy of the paper state*: mark the application and both volatile buffer entries unavailable; preserve the last durable media card according to the model. Restore your paper diagram for the next step. Do not switch off or reset a computer.

| Step | Application version | OS pending | Device pending | Media version | Durable acknowledgement of latest edit? | Recoverable version if modeled power loss now |
|---|---|---|---|---|---|---|
| 1 | ___ | ___ | ___ | ___ | ___ | ___ |
| 2 | ___ | ___ | ___ | ___ | ___ | ___ |
| 3 | ___ | ___ | ___ | ___ | ___ | ___ |
| 4 | ___ | ___ | ___ | ___ | ___ | ___ |
| 5 | ___ | ___ | ___ | ___ | ___ | ___ |
| 6 | ___ | ___ | ___ | ___ | ___ | ___ |

### 12.3 Expected paper-model ledger (read after attempt)

| Step | Application | OS pending | Device pending | Media | Latest edit durable? | Recovered |
|---|---|---|---|---|---|---|
| 1 | V0 | Empty | Empty | V0 | Yes | V0 |
| 2 | V1 | Empty | Empty | V0 | No | V0 |
| 3 | V1 | V1 | Empty | V0 | No | V0 |
| 4 | V1 | Empty | V1 | V0 | No | V0 |
| 5 | V1 | Empty | Empty | V1 | Yes | V1 |
| 6 | V2 | Empty | Empty | V1 | No | V1 |

Check your paper card movements against the invariant: only a modeled commit changes the media version. Confirm that a transferred pending request has not become durable merely by moving between buffers. Check that step 6 changes the application version but not the media version. A version that is durably available may still exist in volatile memory as a copy.

### 12.4 Independent variation and troubleshooting

Repeat using a fresh starting version V7 and two successive edits V8 and V9. Save and commit V8 before editing V9; accept but do not commit the save of V9. Before moving any cards, predict the last recoverable version. Independently verify by tracing which event changed media last. After attempting, the expected answer is V8. If you predict V9, identify the exact mistaken transition (acceptance versus commit); if V7, check whether you forgot the completed V8 commit.

Add a separate event on paper: the only storage device is destroyed. The previous power-loss model no longer applies. Without another valid recovery copy or a separately established recovery guarantee, the media card cannot be relied upon. Do not report a recovered version based on the original assumptions.

### 12.5 Evidence template

```text
Activity: lesson 03 paper save-path model
Date / environment:
Model assumptions (including failure and atomic commit):
Prediction before card movements:
Actual paper-model steps performed:
Paper-model result and last commit:
Expected reference result:
Independent verification (last commit / version ledger):
First discrepancy, cause and correction:
Fresh variation and result:
Limitations:
Safety status:
Evidence location / competency score (not assessed until demonstrated):
```

Label your result as an actual **paper-model execution** only if you really moved the cards or independently executed the state transitions on paper. The supplied ledger is expected output, not your observation. No simulator or hardware measurement is established by this activity. Use the learning-notes evidence categories and record your prediction separately from the executed model result.

## 13. Common misconceptions and how to resolve them

| Incorrect statement | Correct reasoning | Independent check |
|---|---|---|
| RAM always means volatile. | Ordinary SRAM/DRAM are volatile, but random access and volatility are different properties. | Classify EEPROM and ordinary DRAM by access, writability and retention separately. |
| SRAM is static, so it retains data forever. | Static powered feedback does not guarantee retention without power. | Draw the powered-state model. |
| DRAM refresh saves my file to disk. | Refresh restores DRAM cell information, not a persistent file. | Trace refresh and save as different processes. |
| An SSD cannot lose a pending write. | Its media may be nonvolatile while data remains in a volatile buffer. | Locate the pending version and required completion boundary. |
| Clicking Save always proves crash durability. | Actual completion depends on the software/hardware contract. | Name the event that protects the complete version and metadata. |
| All unacknowledged writes are definitely lost. | Lack of acknowledgement is not proof of physical absence. | State whether the model defines the media transition; otherwise report unknown. |
| A UPS makes DRAM nonvolatile. | UPS supplies temporary power; DRAM still depends on sustaining conditions. | Remove only the assumed power support on paper and classify the technology. |
| Shutdown guarantees secure erasure. | Volatility is not a verified sanitization method. | Distinguish normal logical retention from residual information and copies. |
| My file occupies the same RAM as its stored size. | Working copies, temporary structures and sharing change memory consumption. | Keep separate raw payload ledgers. |
| Two copies on the same SSD are a backup against SSD failure. | The copies share the same device failure domain. | Name an unaffected recovery copy and a restore procedure. |
| Nonvolatile data never changes or corrupts. | Retention, writability, wear, integrity and failure protection are distinct. | Explain how overwriting or device failure affects stored data. |
| Every disk or flash cell has the same lifetime. | Endurance and retention depend on technology, conditions and design. | Require a relevant specification rather than an invented value. |

When stuck, do not change a computer setting. First check which version the question refers to, then the memory technology, the completion boundary, the specified failure and the available recovery copies. Re-read the assumptions. If a conclusion cannot be supported, mark it unknown instead of inventing a stronger guarantee.

## 14. Independent practice questions

Attempt all questions before consulting the worked answers. Use your own diagrams and show calculations with units. Questions 1–8 establish concepts; 9–12 apply quantitative reasoning; 13–16 integrate engineering decisions. These are local lesson exercises, not additions to the module's scored formative question bank.

1. Define volatile and nonvolatile memory in your own words. Does volatile mean immediate forensic erasure?
2. Classify CPU cache implemented in ordinary SRAM, a DDR4 DRAM DIMM, a NAND SSD's storage medium and an HDD's magnetic medium. Give a reason for each.
3. Classify ordinary CPU registers, mask ROM and EEPROM. Does nonvolatile mean read-only?
4. Explain why DRAM needs refresh and SRAM normally does not need periodic DRAM-style refresh. Is SRAM nonvolatile?
5. Explain how flash and magnetic recording can retain information after power-off at a conceptual level. Do these devices have unlimited lifetime?
6. Draw the application-to-persistent-media path with at least two potentially volatile stages and a completion boundary.
7. An application says “write accepted” when its request is queued. Is the update necessarily crash-durable? What information is missing?
8. Compare an orderly shutdown with abrupt power loss. Does a UPS change DRAM's retention class?
9. A 5 MiB file is loaded into one full-size RAM copy. A separate 5 MiB working copy and 2 MiB temporary allocation are used. Compute raw RAM payload and persistent input-file payload in MiB and B. Ignore overhead.
10. In model V, version V0 is committed. V1, V2 and V3 are accepted, then V1 and V2 are committed in order. A modeled power loss occurs before another commit. What version is recoverable? If each pending full-version record is 3 MiB, what raw pending payload was lost from the queue?
11. A modeled computation saves complete durable checkpoints at steps 0, 6 and 12. It finishes step 17 before power loss. At 2 s per step, calculate repeated work and recomputation time, excluding recovery overhead.
12. Two separate full-sized 9 MiB copies reside on one SSD. Compute their raw payload. If a third complete copy is on a separate unaffected medium, what is the total raw payload across media? Does the original pair protect against SSD destruction?
13. A system preserves data on SSD media but an update changes two related files. Only one was saved durably before power loss. Can you conclude that the application state is complete and consistent? Explain.
14. An engineer observes that a file can be read immediately after saving. Is that proof it will survive abrupt power loss? Explain what read visibility and durability each establish.
15. An engineer claims their NAND SSD has a volatile write buffer, so the SSD's NAND cells must also be volatile. Identify the mistaken reasoning and give the missing qualification.
16. A service keeps reproducible temporary data in RAM and saves completed reports on one device. Identify one performance benefit, one power-loss limitation, one device-loss limitation and a suitable conceptual recovery improvement. Do not prescribe real commands or configuration changes.

## 15. Worked answers and independent verification

Read only after completing the independent attempt. Expected answers are reference reasoning, not observed learner results.

**1.** Volatile technologies require sustaining power for reliable state retention; nonvolatile technologies can retain recorded information without such power under specified conditions. Neither definition guarantees secure erasure. Check by contrasting a powered feedback circuit with a retained flash state.

**2.** Ordinary SRAM cache and ordinary DRAM DIMM are volatile; flash medium and magnetic medium are nonvolatile. SRAM requires powered circuitry, DRAM requires powered sensing/restoration, flash retains programmed electrical state and magnetic media retain recorded magnetic state. Check that a potentially volatile controller buffer does not change the classification of the storage medium.

**3.** Ordinary registers are volatile. Mask ROM and EEPROM are nonvolatile. EEPROM is electrically rewritable within limits; nonvolatile is not a synonym for read-only. Verify by asking about retention separately from writability.

**4.** DRAM's charge representation can decay and requires periodic restoration. Ordinary SRAM maintains state through powered feedback without periodic DRAM-style refresh. Both depend on power. Check by drawing separate state mechanisms, without using a disk in the refresh path.

**5.** Flash stores a programmed charge-dependent state; magnetic media record magnetic states. These may remain when power is absent within their retention conditions, but wear, age, damage or controller failure can make data unavailable. No universal lifetime is inferred.

**6.** One acceptable diagram: edited application state → OS/filesystem buffer → device buffer → persistent media. The first three can include volatile information. Mark the boundary at which the hypothetical complete version is protected by the stated durability contract. Some implementations use different paths; do not require every real system to contain all three buffers.

**7.** No. Queued acceptance is weaker than durable completion unless the queue itself has an applicable protected persistence contract. Ask about acknowledgement semantics, failure model, buffering, ordering, metadata, device guarantees and error handling. Without that information, durability is unknown.

**8.** Orderly shutdown may allow pending operations to complete and applications to save; abrupt power loss can interrupt them. A UPS can extend available power but does not alter ordinary DRAM's intrinsic volatility. Neither statement guarantees every edit is recoverable. Verification: identify a separate storage failure that a UPS would not repair.

**9.** RAM raw payload = 5 + 5 + 2 = 12 MiB = `12 × 1,048,576` = 12,582,912 B. Persistent input payload = 5 MiB = 5,242,880 B. Check: RAM total minus temporary 2 MiB is 10 MiB, exactly two 5 MiB copies. No new file has been specified.

**10.** Last committed version V2; only V3 remains pending. Raw pending payload = 1 × 3 MiB = 3,145,728 B. Check accepted set {V1,V2,V3} minus committed set {V1,V2} leaves {V3}. This is a result of the explicit toy contract, not a general promise about storage writes.

**11.** Last checkpoint step 12. Repeated steps 13 through 17 inclusive: `17 − 12 = 5` steps. Recompute time `5 × 2 s = 10 s`. Verify by enumeration, then convert to the stated time unit. Actual recovery also has restart/loading costs, excluded here.

**12.** Same-device raw payload: `2 × 9 = 18 MiB = 18,874,368 B`. Three copies: `3 × 9 = 27 MiB = 28,311,552 B`. The pair on the SSD shares its device failure domain; an intact separate copy may support recovery if the defined failure does not affect it. Verify by subtracting the extra 9 MiB from 27 MiB to obtain 18 MiB.

**13.** No. The two files can contain inconsistent versions. A coordinated update/recovery contract would be required to establish a complete logical state. Nonvolatile media retain states but do not automatically make multi-file changes atomic. Detailed transactional semantics are deferred.

**14.** No. A read may be served from a buffer or current device state, proving the value was accessible at that moment. Crash durability requires evidence of a completed contract for the specified failure. A read-back alone does not establish it. Do not force a power loss to test it.

**15.** The medium and device buffer are separate storage mechanisms. NAND is nonvolatile under specified retention conditions; the buffer may be volatile. Pending writes need an appropriate guarantee before their media retention is established. Device-specific PLP is possible but not inferred from SSD branding.

**16.** Keeping reproducible temporary results in RAM can reduce storage traffic or immediate I/O waiting. Power loss can remove intermediate state, so some work may need to be repeated. Device loss can remove the only report copy even after a durable save. A recoverable checkpoint where justified and an independent validated backup for the report address different risks. The exact persistence contract and restore procedure still matter.

## 16. Fresh mastery assessment and remediation

Complete these fresh tasks independently with the answer section hidden. Record the initial attempt, evidence and any correction in your learning notes. If you have already read the expected answers, use fresh equivalents chosen by a mentor or written before calculation; copying the answer does not establish mastery.

### M1 — Five technology classifications

Classify ordinary L2 SRAM cache, ordinary DDR5 DRAM main memory, a NAND flash storage cell, a magnetic disk platter and a rewritable EEPROM configuration cell. State the sustaining-power requirement and one retention or access limitation for each.

### M2 — Failure reasoning and diagram

A device stores V8 durably under a specified power-loss contract. A running application creates V9 and receives a buffered-write acceptance, but no durable acknowledgement. A separate unaffected backup contains V6. Draw the application, pending buffer, media and backup. Explain what is confirmed, what is unknown, and what the backup could recover if the primary device is destroyed. For the numerical paper model assume V8 stays intact until a new commit and V9 has not committed. Contrast the answer with a real system for which these assumptions are missing.

### M3 — Fresh capacity and checkpoint calculation

A fictional application has a 7 MiB input file, one 7 MiB resident input copy and a separate 3 MiB temporary workspace. No other allocations count. Calculate raw working payload in B and MiB and persistent input payload separately. The computation has a valid durable checkpoint at step 20 and reaches step 24 without further commits. Calculate the steps to repeat at 3 s per step, excluding recovery overhead.

### M4 — Engineering decision and safety

Explain why a UPS, a same-device duplicate and an independent backup solve different problems. Explain one performance/durability trade-off of buffered acceptance, and why testing actual abrupt power loss is not required or appropriate here. State one limitation of your paper-model evidence and one safe next step when real device guarantees are unknown.

### Expected mastery reference (consult only after attempting)

- M1: L2 SRAM and ordinary DDR5 DRAM volatile; NAND flash, magnetic media and EEPROM nonvolatile. Explain feedback/power, charge restoration, retained electrical state, retained magnetic state and device-specific rewrite/retention limits respectively. Access electronics may need power even for nonvolatile media.
- M2: In the specified model V8 is the last recoverable version after power loss; V9 is pending. In a real system without the stated old-version/commit guarantees, lack of durable acknowledgement establishes no guarantee for V9, not necessarily its physical absence; V8 recovery also depends on the update contract. If the primary is destroyed, the verified independent backup V6 may recover that version, not V8 or V9. Draw the backup on a separate failure domain; do not claim a guaranteed newer version.
- M3: Raw RAM = 7 + 3 = 10 MiB = 10,485,760 B; input file = 7 MiB = 7,340,032 B; 24 − 20 = 4 steps; `4 × 3 s = 12 s` recomputation. Verify by enumerating steps 21–24 and comparing separate ledgers.
- M4: UPS maintains power temporarily, same-device copy may help with some local file-level mistakes, independent recoverable copy can help after a defined device failure. Buffering can reduce immediate waiting while leaving pending data at risk. Paper-model evidence establishes reasoning only, not hardware guarantees. Consult approved device/OS documentation rather than forcing failure, changing settings or escalating privileges.

### Mastery decision

| Competency | Required independent evidence for score 2 | Status |
|---|---|---|
| Technology classification | All five fresh classifications and explanations correct. | Not assessed |
| Retention, durability and backup | Correct distinct definitions and failure-specific reasoning in M2 and M4. | Not assessed |
| Write path | Labeled version diagram, buffer boundary and last committed version; unknowns not invented. | Not assessed |
| Mathematical reasoning | M3 exact calculations with units and a separate verification. | Not assessed |
| Practical reasoning | Paper ledger and fresh variation independently executed, predicted and checked. | Not assessed |
| Safety and evidence integrity | Safe model only; actual work distinguished from supplied expectations. | Not assessed |

Use the inherited scoring scale: 0 = absent/incorrect, 1 = partial or assisted, 2 = independently correct and reproducibly explained. Every core row must reach 2; safety and evidence integrity are mandatory. Do not average away a failed classification, an incorrect durability guarantee or missing evidence. Keep the first attempt and record the mistake, correct rule and fresh retest. If you received help on a task, demonstrate it again independently on a changed example. This is lesson-level readiness, not final module mastery.

## 17. Summary and next-lesson handoff

Volatile memory is suited to live computation but its ordinary logical state depends on sustaining power. Nonvolatile media retain recorded information without continuous power under specified conditions. A persistence guarantee requires a stated boundary and failure model. An acknowledgement of a buffered operation is not automatically a durability guarantee. A saved persistent file is not automatically a recoverable backup. Independent recovery copies and validated restore procedures address additional loss scenarios.

Before progressing, explain aloud the difference between SRAM, DRAM, flash and magnetic storage; draw the save path and one version timeline; distinguish RAM refresh, storage flush and backup; and independently complete the five-classification and failure reasoning requirements. Record one example and a verified correction or explicit pending issue in the learning-notes record for topic 03. Never invent hardware observations or execute destructive experiments.

**Next scheduled lesson:** `04-sram-dram-and-memory-refresh.md`. It develops the actual introductory mechanisms behind powered SRAM feedback, DRAM charge storage, sensing/restoration and refresh. Detailed storage persistence and filesystem behavior remain assigned to their dedicated later modules. Proceed only after the relevant competencies and explicit learning instruction are satisfied.
