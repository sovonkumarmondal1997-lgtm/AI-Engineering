# 05 — SSD Controller, Flash Translation Layer and TRIM

**Version:** 1.0 · **Depth:** Core, with awareness and deferred depth explicitly identified  
**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C02-Computer Hardware and Processor Architecture/`  
**Module:** `06-Storage-Devices-and-Data-Persistence/`

**Navigation:** [Module orientation](README.md) · [Learning journal](learning-notes.md) · [Previous topic](04-storage-blocks-sectors-and-logical-block-addresses.md) · [NAND foundations](02-ssd-nand-flash-pages-blocks-and-endurance.md) · [Lab safety](Labs/README.md) · [Project acceptance](Projects/project-acceptance-criteria.md) · [Next topic](06-sequential-versus-random-io.md)

## 1. Introduction, purpose and learning outcomes

A computer asks an SSD to replace the bytes at a logical block address. The host expects the same address to identify the new contents when it reads the block again. Yet NAND flash cannot generally replace arbitrary programmed bytes in the same way ordinary RAM can. How does the SSD present a convenient address space while obeying the restrictions of flash? It changes the relationship between the host's logical address and the physical place that holds its current contents. A controller implements this abstraction, manages finite physical space, distributes wear and coordinates access to the medium.

Think of a library catalogue that points to a shelf location. An updated edition may be placed on a different shelf, and the catalogue changes to point to that edition. The old edition does not vanish when the catalogue changes. Eventually the library must remove obsolete material and reorganize the shelves. The analogy explains changing location and current identity, but not electronic programming or durability. Flash erasure has group granularity: the controller cannot simply discard one programmed page and turn it immediately into an erased page.

The problem matters in software and AI engineering because writing 100 GB of application data does not establish how many bytes the NAND actually programs, how long the workload will take, or whether all data is durable when the application receives a completion. The same SSD interface can carry very different workloads; the internal supply of erased pages and maintenance activity can change the time required. A healthy device and a fast specification are not substitutes for a recoverable data copy.

By the end, independently:

- Explain the controller's command handling, scheduling, translation, error-management and persistence coordination roles.
- Draw the host LBA → FTL → physical page relationship, distinguishing logical identity from physical placement.
- Trace write, read, overwrite, deallocation and reclamation in a finite paper model without destroying live data.
- Distinguish erased (E), currently valid (V) and obsolete/invalid (I) pages; explain why I is not E.
- Count host updates, physical page programs and erase operations separately; derive the model's write amplification ratio.
- Explain garbage collection, wear leveling, overprovisioning, ECC and TRIM/deallocate at awareness depth and describe why these mechanisms are distinct.
- Explain how workload, spare space and maintenance affect sustained behavior without inferring device-specific performance or lifetime.
- Complete the four independent mastery requirements and record evidence and corrections in the journal.

Core depth means being able to reproduce a new mapping trace and explain the causal relationships. Awareness means explaining purpose and limitations, not designing a firmware algorithm. Actual FTL implementation, mapping granularity choices, NAND command sequencing, flash firmware, raw media access and sanitization procedures are deferred. This lesson is a paper exercise, not a storage administration tutorial.

## 2. Prerequisites, notation and safety

Recall Topic 02: NAND is commonly read/programmed in pages and erased in larger blocks; program/erase activity contributes to wear. Recall Topic 03: SATA and NVMe describe storage communication, not flash placement. Recall Topic 04: an LBA identifies one logical block in an exposed address space, not a NAND page. Recall Module 05: a cache may hold a copy of data, and volatile storage can lose state when power is removed. Topic 09 will explain durability in more detail.

### 2.1 Closed-notes readiness diagnostic

| Question | Your independent answer |
|---|---|
| Convert 4 KiB to bytes and bits. | |
| How many 512 B logical blocks fit in a 4 KiB request? | |
| What distinguishes a NAND page from an erase block? | |
| Does a logical block address identify a specific fixed flash cell? | |
| Why is a RAM buffer not proof of durable storage? | |
| What does a ratio of 150 GB to 100 GB equal? | |

After attempting: 4096 B and 32768 bits; eight logical blocks; a page is the simplified read/program unit while an erase block contains multiple pages; no, a controller may change physical placement; a volatile buffer can lose data and does not by itself meet the persistence contract; 1.5. Revisit the relevant earlier topic for every answer below 2 (independent and correct). Use new values on retry.

### 2.2 Notation and layer-specific units

| Symbol | Meaning in this lesson |
|---|---|
| L0, L1, L2 | Logical addresses in a synthetic address space |
| A, B, C | Names of physical erase blocks in a paper model |
| A0, A1, B0 | Physical page identifiers within those blocks, indexed from zero |
| E | Erased page, available for a new program in the model |
| V | Currently valid page referenced by the mapping |
| I | Invalid/obsolete programmed page, not directly reusable |
| M | Logical-to-physical mapping, when used as a mathematical symbol (not evidence label M) |
| p | Data bytes per modeled physical page |
| n | Pages per erase block |
| v, i, e | Counts of valid, invalid and erased pages in a particular victim block |
| h | Count of host page-sized writes in a specified interval |
| f | Count of physical page programs in the same interval |
| H, F | Host payload bytes and NAND data bytes programmed in the same interval |
| WAF | Write amplification factor F/H, dimensionless, when H > 0 |
| LBA | Logical block address, a host-visible index |
| FTL, GC, ECC, PLP | Flash Translation Layer, garbage collection, error-correcting code, power-loss protection |

A decimal GB is 10^9 bytes; a KiB is 1024 bytes. The page count and byte-based write ratios coincide only in the equal-size full-page model. Real devices have variable request sizes, metadata and possibly other accounting boundaries. M in the evidence register means manufacturer-reported specification; M in a mapping equation here is a function/table. Read the surrounding context rather than treating every use of a letter as the same quantity.

**Safety:** all practical work in this file is pencil/paper or calculator-based. Do not send the example addresses to a device. Do not execute TRIM/deallocate, format, secure erase, raw-device reads/writes, firmware updates, SMART self-tests, forced shutdowns, storage stress tests, cache changes or partition changes. Do not fill a disk to observe garbage collection, deliberately wear flash, or attempt to recover obsolete NAND data. No elevated permission or new software is needed. If you encounter a health warning, stop practical observation and seek authorized assistance. Preserve backups of important files. The optional observation procedure belongs to the later guided lab and is not required for this topic. Do not disclose private device identifiers, serial numbers or file paths. A paper route is a fully acceptable route to mastery.

## 3. The SSD controller: what it coordinates

The controller is the electronics and embedded computation that stand between the host interface and flash media. Its firmware (software internal to the device) implements management policies. The host submits storage requests; the SSD exposes logical addresses rather than a list of raw NAND pages. A read asks for contents; a write asks to replace contents at a logical address; a deallocation conveys that an address range is no longer needed under the applicable protocol. The interface carries requests, data and status. The controller determines what internal actions satisfy those requests.

```text
Application / filesystem
          |
OS storage stack + driver (host logical addresses)
          |
SATA or NVMe transport / command boundary
          |
+----------------------- SSD controller -----------------------+
| Command processing and scheduling                            |
| FTL: logical address -> current physical placement           |
| Working memory / metadata cache (implementation-dependent)   |
| Media management: ECC, bad blocks, GC, wear leveling         |
| Persistence coordination and completion handling             |
+---------------------------+----------------------------------+
                            |
                    NAND channels / dies
                            |
                    erase blocks / pages
```

This is a functional picture, not a chip floorplan. Real devices combine hardware engines, firmware and memory in different ways. The optional DRAM in some SSDs can hold metadata or data; other implementations use different memory arrangements. The existence of a cache does not establish its volatility, size, policy or persistence guarantees for a given model.

| Responsibility | Why it exists | Example of the abstraction |
|---|---|---|
| Interpret host commands | Host and media speak different interfaces | Identify requested logical range and operation |
| Schedule and coordinate | Flash dies/channels and other work share resources | Select when and where to dispatch work |
| Translate addresses | Logical addresses remain stable while locations change | Look up L0 and find B0 |
| Manage erase/program restrictions | Written pages cannot simply be reused as erased pages | Allocate a fresh page on update |
| Correct certain errors | NAND sensing may contain bit errors | ECC checks and corrects within its capability |
| Handle unusable blocks | Some locations are unsuitable for continued use | Retire a bad block and manage spare locations |
| Coordinate persistence | Data and mapping state must satisfy the device's contract | Complete operations under applicable cache/flush policy |

The FTL is one responsibility area, not the entire controller and not a separate filesystem. A filesystem understands names, file sizes and allocation; the SSD controller ordinarily handles device logical address ranges, not the application's filenames or meanings. A partition, volume or NVMe namespace may create additional logical boundaries above physical placement. None of these is a direct NAND coordinate.

### 3.1 Read path, conceptually

1. The host requests data for an LBA or range. The device identifies the addressed logical space and checks the request under its command contract.
2. The controller obtains the current mapping for the requested data. Mapping information may be cached or require internal lookup. If a relevant data cache can satisfy the request, the media read may be avoided.
3. Otherwise, the controller schedules the media operation, senses the flash states, checks and corrects certain errors, and returns the requested bytes or reports a failure as appropriate.
4. The host receives data and status. No step gives the host a general-purpose physical page address to manipulate.

An unallocated address is a separate case. The model treats its contents as unspecified/not part of the retained data set. Actual read-after-deallocation behavior depends on protocol and reported device capabilities; this lesson does not assign zero, old contents or a particular error to that condition.

## 4. Flash translation and out-of-place writes

### 4.1 Address identity versus placement

Imagine that logical address L0 contains the value `alpha`. It currently maps to A0. Later the host writes `beta` to L0. A controller could place beta at A2. The logical address remains L0 but its current physical location changes. The host reading L0 should see beta once the write takes effect under the applicable ordering and completion contract. It does not read the obsolete alpha page through the ordinary current mapping.

```text
Before update                        After update
L0 ----> A0 [V: alpha]               L0 ----> A2 [V: beta]
         A2 [E]                               A0 [I: alpha]
```

An invalid page may still contain programmed bits representing obsolete data. E means the paper model regards a page as erased and available for programming; it is not simply a marker for logical deletion. V means currently referenced by the model, not a guarantee that all data is correct, physically durable or recoverable after arbitrary failure.

The actual mapping may operate at page, block or hybrid granularity; mapping records can be cached, compressed or structured differently. Do not infer a one-LBA-to-one-page relationship from a real logical sector size. A host request can touch multiple physical units, and multiple logical units can share one internal unit. The simplified one-to-one mapping below is deliberate, to make address changes inspectable. Detailed translation schemes and firmware design are deferred.

### 4.2 Conceptual update transaction (crash-free model)

- Record the current mapping, if any, and identify an erased destination page.
- Program the destination with the new value; model success is assumed.
- Publish the new mapping and logically retire the previous location as one conceptual state transition.
- Retain the old page in state I until the erase block is reclaimed. The previous copy is no longer current.

The order matters. Do not mark the old current copy obsolete and erase its block before a valid replacement has been prepared. The model treats mapping publication and retirement as one atomic logical step for counting purposes; it does not promise that real NAND, metadata or host writes are atomic. Real devices must handle errors, power interruption, metadata recovery and data verification. How they do this is implementation-dependent. A volatile mapping table by itself would be insufficient for recovery after a power loss, so durable metadata or reconstructable state is also needed according to the device contract. Topic 09 returns to the distinction between completion and durability.

### 4.3 Paper-state invariants

An invariant is a condition that must continue to hold after every completed action. Here are the rules for this model:

1. Every page has exactly one of E, V or I at an action boundary.
2. Every retained logical address has exactly one current mapping to a V page containing its latest modeled value.
3. Every V page has exactly one corresponding mapping; no two current logical addresses share the same modeled page.
4. An E or I page is never a current mapping destination. Only E pages are available for new programs.
5. A block can be erased only after no retained mapping points into that block. Relocate its live pages first.
6. Host writes, physical programs and block erases are separate counters. Reads and deallocation do not themselves program a data page in this model. Initial programs are outside the accounting interval.

These rules apply only at completed model action boundaries. The conceptual sequence may involve transient copies while a relocation is being prepared. The final logical mapping is the authority on which copy is current, not a claim that there is only one physical copy of the bytes anywhere on a real SSD. Do not confuse this model with a formal specification of a storage protocol.

## 5. Original roadmap trace: one update, one deallocation, one reclamation

### 5.1 Assumptions

Use two physical erase blocks A and B, each with four pages numbered 0–3. One logical block equals one physical page; all pages have the same data size. Only an erased page can be programmed. The actions complete without errors, concurrency or a crash. The mapping is valid at each action boundary. The initial programmed values are not counted in the interval; metadata and spare bytes are excluded. Page selection follows the supplied order. There is no actual device access.

Initial mapping: L0 → A0 and L1 → A1. A2 and A3 are E; all B pages are E. Call the values `x0` and `y0`. The host changes L0 to `x1`, then deallocates L1. GC later moves the surviving L0 to B0 and erases A.

### 5.2 Original mapping table (unchanged)

| Action | Block A after action | Block B | Valid mapping |
|---|---|---|---|
| Initial | L0 V, L1 V, E, E | E E E E | L0→A0; L1→A1 |
| Update L0 to A2 | I, L1 V, L0 V, E | E E E E | L0→A2; L1→A1 |
| Deallocate L1 | I, I, L0 V, E | E E E E | L0→A2; L1 unallocated |
| Reclaim A: copy valid L0 to B0, then erase A | E E E E | L0 V, E, E, E | L0→B0; L1 unallocated |

### 5.3 Annotated trace

```text
              A0       A1       A2       A3        B0       B1 B2 B3
Initial       V:x0     V:y0     E        E         E        E  E  E
Update L0     I:x0     V:y0     V:x1     E         E        E  E  E
Dealloc L1    I:x0     I:y0     V:x1     E         E        E  E  E
Copy L0       I:x0     I:y0     I:x1     E         V:x1     E  E  E
Erase A       E        E        E        E         V:x1     E  E  E
```

The intermediate `Copy L0` row describes the state after programming B0 and publishing the relocation mapping, before erasing A. It adds explanatory detail without changing the original table. The notation `I:x0` means invalid page containing obsolete x0 in the model, not data made available to the host. E carries no modeled live content.

| Completed action | Mapping after action | V | I | E | Cumulative host writes h | Cumulative physical programs f | Cumulative block erases |
|---|---|---:|---:|---:|---:|---:|---:|
| Initial | L0→A0; L1→A1 | 2 | 0 | 6 | 0 | 0 | 0 |
| Update L0 | L0→A2; L1→A1 | 2 | 1 | 5 | 1 | 1 | 0 |
| Deallocate L1 | L0→A2 | 1 | 2 | 5 | 1 | 1 | 0 |
| Relocate L0 | L0→B0 | 1 | 3 | 4 | 1 | 2 | 0 |
| Erase A | L0→B0 | 1 | 0 | 7 | 1 | 2 | 1 |

Work through the rows slowly. Initially six pages are ready for programming. After the update there are still two live logical blocks, yet only five erased pages because the obsolete A0 does not become erased. Deallocation reduces live data from two pages to one without increasing E. The copy consumes another erased page; erasing A converts its three invalid pages to E, while A3 was already E. The entire system now has seven E and one V. The current L0 value remains x1 throughout the reclamation, and L1 remains unallocated. The total is eight pages at every row. These are checkable bookkeeping results (D), not measurements of an SSD.

### 5.4 Write amplification from the trace

The host issued one update in the interval. Let each page contain p bytes. Its host payload is H = 1 × p. The SSD programmed A2 and B0, so F = 2 × p. Deallocation and erasing A do not add page programs in this model. The earlier programs of A0 and A1 are not counted because they took place before the interval.

`WAF = F/H = (2 × p)/(1 × p) = 2`.

This is a ratio without units. If p = 4096 B (synthetic choice), H = 4096 B and F = 8192 B. The additional page program is 4096 B; it represents copying retained data, not a second host write. The one block erase is recorded separately. Do not count four erased pages as four page programs. Do not count the old initial writes in the numerator while excluding them in the denominator. If you count operations rather than bytes, show the equal-size assumption. If a measurement interval has no host writes, F/H is undefined even if internal maintenance writes occur.

## 6. Garbage collection and its resource constraints

GC is the process that creates reusable erased capacity from blocks holding obsolete data. It needs to retain live data, so it is not the same operation as deleting a file. The challenge is that erasing a block affects its entire group of pages. If a block contains a single live page and three obsolete ones, that live page must be protected before the group is erased. The controller must have sufficient eligible space elsewhere to perform the relocation in the chosen model.

```text
Identify victim block with obsolete pages
                  |
Count live pages and available destinations outside victim
                  |
        Enough eligible erased destinations?
            /                        \
           no                        yes
           |                          |
    Reject this choice       Copy each live page
    in paper model                     |
                            Publish current mappings
                                      |
                         Confirm no live mapping remains
                                      |
                              Erase entire victim
                                      |
                             Return erased capacity
```

This is an explanatory workflow, not the actual controller's implementation. A real SSD may use different scheduling policies, reserves, relocation granularity, verification and failure recovery mechanisms. No assumption is made about exact GC thresholds or how a device handles out-of-space conditions.

### 6.1 Reclamation arithmetic

Suppose a victim contains n pages: v live, i invalid and e already erased. The conservation rule is `n = v + i + e`. In the teaching model, copying v live pages to erased destinations outside the victim consumes v erased pages and programs v pages. Erasing the victim afterwards turns all n pages into E, including its e previously erased pages. Thus the **net gain in global erased pages** is:

`gain = (n − e) − v = i`.

This distinguishes the number of pages in the newly erased block (n) from the actual net increase in free erased space (i). The v relocations are internal writes; erasing a fully live block gives zero net gain in global erased pages under this model, even if moving the block has another maintenance purpose. If a victim has no live pages, no relocation is necessary. If insufficient erased destinations exist outside the victim, this particular reclamation cannot proceed under the model's rules; do not erase live pages to solve the shortage.

| Victim with 4 pages (V/I/E counts) | Relocations required | Net erased-page gain | Explanation |
|---|---:|---:|---|
| 0/4/0 | 0 | 4 | All obsolete; no live data to copy |
| 1/3/0 | 1 | 3 | Preserve one page before erasing |
| 1/2/1 | 1 | 2 | Already-erased page contributes no new capacity |
| 3/1/0 | 3 | 1 | More relocation work per reclaimed page |
| 4/0/0 | 4 | 0 | No obsolete data to reclaim |

Each row assumes enough erased destinations outside the victim, no other allocations during the action, equal page size and successful completion. For the original trace immediately before GC, A has v=1, i=2, e=1; net E rises from five to seven. That calculation independently checks the annotated trace. The controller may favor a victim with many invalid pages, but age, locality, wear, channels, thermal conditions and other priorities may change the choice. No universal victim policy is implied.

### 6.2 Why extra internal work affects performance

The host may submit a small write while the SSD is busy moving live pages and erasing blocks. Flash channels and controller resources are finite. Maintenance and host requests may contend for them. The time to complete a write depends on availability of usable destinations, queuing, media type, workload history, temperature, firmware and buffering. If a previously idle drive has sufficient erased space, the next update may require less immediate reclamation than a drive with a tight working-space budget. This is a causal possibility, not a fixed speed ratio. A faster PCIe link does not remove the erase/program constraint. Do not try to force this behavior through filling or stress-testing a device.

## 7. Wear leveling, reserve, ECC and controller trade-offs

### 7.1 Wear leveling versus GC

Wear leveling distributes erase/program activity across suitable physical blocks to reduce concentration of wear. For example, consider four hypothetical blocks with erase counts 12, 13, 80 and 81. Repeatedly choosing only the last two for new updates may increase an existing imbalance. A controller may instead use less-worn available blocks, subject to allocation constraints. Some policies also relocate long-lived data to make less-worn areas available for future writes. That movement itself can incur programs and erases. These numbers are synthetic counts, not an endurance limit or health reading.

GC aims to reclaim reusable space. Wear leveling aims to distribute wear. The two activities may share operations, but the goals differ. A block with many invalid pages might be attractive for GC; the same choice may not be optimal for wear distribution. ECC addresses errors in stored data within its correction capability; it does not reclaim space or eliminate wear. Bad-block management tracks unsuitable blocks and removes them from ordinary allocation as needed. Neither ECC nor wear leveling guarantees that failures never happen. An SSD has electronics, firmware and other failure modes in addition to wear in NAND.

### 7.2 Overprovisioning versus free space

Overprovisioning is capacity available internally beyond exposed host capacity, used for device management and working space. A simplified device has 120 equally sized data pages of physically usable capacity and exposes 100 logical pages (one-to-one sized). In this toy model 20 page-equivalents are not exposed. Relative to exposed capacity, reserve is `20/100 × 100% = 20%`. Relative to total modeled physical capacity, reserve is `20/120 × 100% ≈ 16.67%`. These are different denominators. Use the definition in a specification before comparing reported percentages. Real raw NAND capacity includes other overheads and reserved regions, so subtracting an advertised capacity from a guessed raw capacity does not establish an actual overprovisioning figure.

Suppose a filesystem has 30% free capacity. This is a host-level accounting result. It does not state that 30% of flash pages are erased, and it does not give the controller's internal reserve. The controller may learn about freed logical ranges through supported deallocation. Even then, previously programmed pages need reclamation before they are ready for new page programs. User free space, unallocated logical ranges, deallocated LBAs, erased pages, spare blocks and device-internal reserve all describe different accounting boundaries. There is no universal minimum free percentage that guarantees performance for every SSD. The later module lab has a conservative safety admission rule; it is not a vendor overprovisioning recommendation.

| Mechanism | Primary objective | Possible cost or limit |
|---|---|---|
| FTL | Stable logical address abstraction | Metadata lookup, memory and recovery overhead |
| GC | Recover erased capacity | Copy live pages, erase, compete with host operations |
| Wear leveling | Reduce uneven media wear | Extra data movement; policy-dependent |
| Overprovisioning | Management workspace/reserve | Capacity not exposed to host |
| ECC | Correct certain bit errors | Computation, redundancy, finite correction capability |
| Bad-block management | Avoid unsuitable locations | Consumes spare capacity; eventual failures still possible |
| TRIM/deallocate | Convey no-longer-needed logical ranges | Support and timing vary; not a wipe or performance guarantee |

## 8. TRIM and the meaning of deletion

When a file is deleted, the filesystem may change metadata and mark previously allocated logical regions free. This is not equivalent to writing over every byte of the file. The SSD ordinarily receives logical block commands rather than a file-deletion event with the file's semantic meaning. Supported deallocation operations communicate that specified logical ranges need no longer retain their former contents. ATA Data Set Management with TRIM and NVMe Dataset Management with deallocate are related mechanisms, not identical commands. The host stack, driver, filesystem, transport and device must support the relevant behavior. A bridge, virtual disk or other intermediate layer can change what is propagated or exposed.

```text
Host / filesystem: region no longer needed
            |
   Supported deallocation notification
            |
   Device identifies logical range as no longer retained
            |
   Old physical data may remain programmed
            |
   Later GC may skip obsolete pages and erase victim blocks
```

The diagram is a possible conceptual sequence, not an assertion that every device immediately drops a map entry, returns zeros, or erases a block after a command. In our paper trace, deallocation removes L1 from the map and marks A1 I immediately. That is a chosen model rule. Actual timing, subsequent reads and internal data retention are device/protocol-specific. Never read obsolete contents on real hardware as an experiment.

### 8.1 What deallocation does not establish

- It is not a secure sanitization procedure; the data may persist internally or elsewhere in copies, snapshots or backups.
- It does not guarantee immediate NAND erasure, a particular garbage-collection schedule or a faster next request.
- It does not guarantee data recovery, and it is not a backup mechanism.
- It does not prove that earlier host writes are durable or that a particular device's health is normal.

A legitimate filesystem may automatically issue deallocation during ordinary use. There is no need to disable, enable or manually invoke it for learning. Use the supplied paper operation only. A real security sanitization policy is a different activity requiring authorized procedures and verified device-specific semantics; that is beyond this topic. A health or deletion investigation belongs to an authorized specialist, not an experiment on a learner's primary storage.

## 9. Write amplification and endurance reasoning

### 9.1 General accounting method

Write amplification in this lesson is the ratio of NAND data bytes programmed to host payload bytes written at matching boundaries and over the same interval. A host application's requested bytes may itself differ from bytes issued to the storage device due to filesystem metadata, buffering and other layers. State where H is counted. The device may expose different kinds of counters or no usable physical-write counter. Do not infer NAND bytes from a host-only counter. Real accounting may include metadata, compression or other implementation details, so the simplified model's lower bound of one program per host full-page write is not a universal measured WAF bound.

In the equal-page model with h host programs and g internal relocation programs, `f = h + g`, and for h > 0, `WAF = (h+g)/h = 1+g/h`. With four host page writes and two relocation programs, f=6 and WAF=6/4=1.5. At p=16 KiB, the host bytes are 4×16384=65536 B; NAND data bytes are 6×16384=98304 B. Checking the ratio using bytes gives 98304/65536=1.5. The additional programs are 32768 B; erase count is still separate.

### 9.2 Worked workload budget example

Suppose a synthetic device receives 80 GB of host writes and programs 120 GB of NAND data in the same interval. WAF=120/80=1.5. Extra data bytes programmed in the stated accounting model are 40 GB. Now assume the workload sends 80 GB/day for 365 days, and that the ratio and workload remain constant solely for this planning exercise. Host writes = 80×365=29200 GB=29.2 TB. NAND data bytes programmed = 120×365=43800 GB=43.8 TB. If a vendor rating is 600 TBW of host writes, compare 29.2 TB with 600 TB, not 43.8 TB. Rated host budget fraction = 29.2/600×100% ≈4.87%. This is not a prediction of remaining life, actual wear or warranty eligibility. Real WAF may change with workloads, caching and maintenance; the example is synthetic.

### 9.3 Counting boundaries: background-only interval

A background interval may contain three relocation programs and zero host writes. A ratio of 3/0 is undefined. Report the counts and label WAF unavailable for that interval. Do not set it to zero or infinity as a measured value. A larger interval containing both host writes and their associated maintenance may give a meaningful ratio, but only with consistent accounting. If one interval includes maintenance triggered by earlier host activity, the ratio is still an interval statistic, not a causal attribution of each physical write to that interval's host writes.

## 10. Engineering relevance and decision-making

In a data pipeline, an append-heavy file, many small mutable index records and recurring temporary files can generate different logical write sequences. A large model checkpoint can cause a burst of writes; retaining old versions, deleting unneeded files and allocating new versions can alter the active working set. The SSD sees a transformed workload after buffering, allocation and scheduling. It may perform background maintenance at times unrelated to a specific application call. We cannot infer a particular WAF or physical access pattern merely from a file format or dataset size.

| Engineering context | Relevant question | Avoid this inference |
|---|---|---|
| Data engineering ingestion | How large is the active write working set and growth? | All sequential application writes are contiguous physical writes |
| Database/backend storage | Do small updates, indexes and metadata contribute to write work? | Application bytes always equal host device bytes |
| ML training | How large are checkpoints, how often created, how long retained? | Nominal link speed determines checkpoint completion |
| MLOps model artifacts | Which versions must be recoverable independently? | File deletion/trim is an assured wipe or backup |
| AI infrastructure | Is sustained workload, endurance and spare capacity appropriate? | Higher burst throughput guarantees lower latency or better endurance |
| SRE/DevOps | What evidence distinguishes capacity, device health and workload symptoms? | A slow write proves GC, or a normal health report guarantees safety |

Consider a hypothetical team with a small active dataset workspace, periodic checkpoints and a large archive. Reason first about logical bytes written, expected growth and retention, access patterns, measured boundaries, recovery requirements and device-rated workload. Distinguish what is known from what needs controlled investigation at a later stage. Leaving headroom, limiting unnecessary writes, staging data and choosing a suitable endurance class may help, but the correct choice depends on actual requirements and device specifications. Do not change storage configuration in this lesson. A future performance investigation would need a safe, authorized measurement plan and controlled workload; Topic 06 introduces access patterns and Topic 07 defines performance metrics. Topic 09 teaches durability, Topic 10 failure protection and Topic 12 capacity/health planning.

## 11. Guided and independent paper practice

### 11.1 Guided method: predict, trace, verify

Draw two four-box erase blocks A and B. Mark every page E, then place L0 at A0 and L1 at A1 as initial conditions. Record the map next to the boxes. Do not count initial conditions as writes in the exercise. Perform the original trace in Section 5 one action at a time. Before each step predict how V, I and E counts change. Write the current mapping, then check that every mapped page is V and all V pages are mapped. When moving a page, preserve its latest value and make sure the destination was E. At erase time check that no retained mapping points into the victim. Finally count H and F and recompute the ratio with assumed page bytes.

### 11.2 Roadmap independent variant (attempt before the key)

Same initial A and B as Section 5. Update L1 to A2. Deallocate L0. Reclaim A by moving the remaining current page to B0 and then erasing A. Draw each row, label the current values, count host writes, physical programs and erases. Explain why erasing A before moving its remaining live page is unsafe. Explain what changes if B0 is not E. Use evidence labels S for given inputs and D for your computed results; no actual observation has taken place.

| Action | A0–A3 | B0–B3 | Current map | h | f | Erases |
|---|---|---|---|---:|---:|---:|
| Initial | | | | | | |
| Update L1 | | | | | | |
| Deallocate L0 | | | | | | |
| Relocate L1 | | | | | | |
| Erase A | | | | | | |

**Key (after attempt):** update leaves A=[L0 V, I, L1 V, E], B all E, map L0→A0, L1→A2. Deallocation leaves A=[I,I,L1 V,E] and only L1→A2. Move L1 to B0, retire A2, then erase A. Final A all E, B=[L1 V,E,E,E], map L1→B0 only. h=1, f=2, erases=1, WAF=2. Erasing before moving destroys the only current modeled copy of L1. If B0 is not E, that destination is ineligible; select another eligible destination if available or reject the action. Do not overwrite I directly.

### 11.3 Journal transfer variant

The learning journal specifies: A has L0 at A0, L1 at A1 and erased A2/A3; B all E. Update L0 to A2, update L1 to A3, deallocate L0, move remaining L1 to B0 and erase A. Attempt it separately before using the key in Section 12. This requires two host updates rather than one. Record the original attempt and any corrections, including counting boundaries, in [learning-notes.md](learning-notes.md). The source identifiers for selective reading are R01, R03, R09 and R10 in the module roadmap; record exact locator/version only when you actually consult the source. Do not label an unverified device claim M.

## 12. Independent exercises and worked checks

Attempt without the answers first. For numeric exercises, identify units, show the steps, and verify using a different representation where possible. These are paper inputs (S), with derived checks (D). No hardware task is hidden in a question.

| ID | Exercise |
|---|---|
| Q01 | Explain in your own words what the SSD controller and the FTL do. Give three distinct controller functions. |
| Q02 | L0 maps to A0 and is updated to A2. A0 contains an old version and A2 contains the new one. Explain the difference between I and E, and why the LBA can stay unchanged. |
| Q03 | A victim has eight pages: three V, four I and one E. There are at least three eligible E pages outside it. Compute relocation programs and net global erased-page gain. |
| Q04 | Same victim as Q03, but only two eligible E pages outside. Can the prescribed reclaim complete? Explain. |
| Q05 | A block with six I pages and two E pages contains no V pages. What is the net gain in global E and how many data relocation programs are needed? |
| Q06 | Complete the journal transfer variant (Section 11.3) including map, counters, final E/V/I counts and WAF. |
| Q07 | Six host full-page updates and three internal relocation programs, p=8 KiB. Compute H, F and WAF. |
| Q08 | 90 GB host writes and 144 GB NAND data writes in the same synthetic interval. Compute WAF and additional programmed bytes. A separate interval has only maintenance writes: can the same ratio be calculated with zero host writes? |
| Q09 | A simplified system has 256 physical data-page equivalents and exposes 224 logical page equivalents. Calculate internal difference and its percentage relative to exposed and total capacity. Can filesystem free space supply the same figure? |
| Q10 | Explain how GC and wear leveling differ. Why might relocating long-lived data increase write amplification even if there is no net free-page gain? |
| Q11 | A filesystem frees logical space, and a supported deallocation reaches an SSD. Can you infer immediate erase, zero readback, recoverability or secure sanitization? Explain. |
| Q12 | A synthetic SSD receives 200 GB/day of host writes for 365 days, WAF=1.8 under constant assumptions. Compute host TB, NAND data TB, and fraction of a 400 TBW host rating. Explain why the numbers cannot establish remaining life. |

### 12.1 Worked checks (hide until attempted)

**Q01.** The controller manages device operations and internal resources; the FTL maintains logical-to-physical translation. Example functions: command interpretation/scheduling, address translation, error correction, bad-block management, space reclamation and persistence coordination. Choose three and explain their purpose, not just their abbreviations.

**Q02.** A0 is I because its contents are obsolete and its page remains programmed; A2 is V because the current map points to it. E is a page already erased and available for programming. The host's logical address stays constant while the map changes. This is not evidence that the old bytes are securely gone.

**Q03.** n=8, v=3, i=4, e=1. Copy three V pages elsewhere (three programs); erase victim after mappings change. Net E gain = (8−1)−3=4. Eight pages are E in the victim after erase, but one was already E and three external E pages were consumed. Cross-check: gain equals i.

**Q04.** No. Three live pages need three eligible outside destinations; two are insufficient. Under this model the choice must be rejected, or a safe alternative chosen that supplies the required capacity. Never discard one live page to make the count fit.

**Q05.** No current data requires relocation. Erasing the block gives eight E pages within it, six more than the original two. Net gain six; zero data relocation programs; one erase. The model does not infer the time or energy needed.

**Q06.** After L0 update: A=[I,L1 V,L0 V,E]. After L1 update: A=[I,I,L0 V,L1 V]. After deallocate L0: A=[I,I,I,L1 V]. After move: A=[I,I,I,I], B=[L1 V,E,E,E], L1→B0 only. Erase A → all E. Final V=1, I=0, E=7. h=2; f=3; erases=1; WAF=3/2=1.5. The new L1 contents remain current after relocation.

**Q07.** p=8192 B. H=6×8192=49152 B=48 KiB. F=(6+3)×8192=73728 B=72 KiB. WAF=73728/49152=1.5. Check using page counts: 9/6=1.5.

**Q08.** WAF=144/90=1.6. Additional programmed bytes under stated accounting =144−90=54 GB. With H=0 the ratio is undefined; record the physical count separately, not a fabricated WAF.

**Q09.** Difference=256−224=32. Exposed denominator: 32/224×100%=14.2857% (approximately). Total denominator: 32/256×100%=12.5%. Filesystem free space measures a different logical boundary and does not supply this internal difference.

**Q10.** GC recovers erased space; wear leveling distributes erase/program activity. Moving an entirely live block uses erased destinations and programs all its live contents before erase; net E gain can be zero while the physical programs increase. The activity may still serve a wear-distribution purpose.

**Q11.** None of those conclusions follows automatically. Deallocation tells the storage system which ranges are no longer required. Actual timing, read behavior and internal retention depend on device/stack contracts. It is not a guarantee of recoverability or sanitization.

**Q12.** Host writes=200×365=73000 GB=73 TB. NAND data writes=73×1.8=131.4 TB under the constant ratio assumption. Rating fraction=73/400×100%=18.25%. A host-based TBW rating must be compared to host writes, not NAND data writes. Conditions, workload, device health, calendar terms and other failure mechanisms prevent a remaining-life inference.

## 13. Common errors, correction and verification

| Misconception or error | Correction and independent verification |
|---|---|
| An LBA is a NAND page address | Draw two different maps for the same logical address before and after update |
| I pages are immediately reusable | Show an I page remaining programmed until an entire block is erased |
| FTL knows which filename was deleted | Separate filesystem allocation metadata from logical range commands |
| GC can erase the victim before copying live data | Trace the lost map target, then enforce copy-before-erase |
| Net erased gain equals block size | Subtract pre-existing E and consumed relocation destinations; check conservation |
| A block erase counts as n page writes | Separate erase count and page-program count |
| Divide by host bytes from a different interval | State accounting interval and boundaries for both quantities |
| Apply WAF to a host-based TBW rating | Compare host writes to host rating; track NAND bytes separately |
| TRIM always immediately erases or returns zero | Explain device-specific behavior and distinguish deallocation from sanitization |
| User free space equals internal reserve | Draw host filesystem and device space accounting separately |
| Wear leveling guarantees equal wear or unlimited life | Explain policy constraints and finite endurance |
| Acknowledged mapping/data is always durable | State the crash-free assumption and need for an applicable persistence contract |
| Slow write proves GC activity | Identify at least two alternative explanations; use evidence at the relevant boundary |

When a paper result disagrees with the key, preserve the original attempt, locate the first violated invariant and correct only that action and its downstream consequences. Recheck every later row. For numerical errors recompute using bytes and page counts, and compare denominators. Do not run a hardware operation to resolve an arithmetic error. Record the discrepancy, corrected reasoning and fresh retry in the learning journal. Use U for unavailable or unverified information; an unavailable field is not a zero counter. Never put a D value in an O (actual observation) field. No observations were required in this lesson.

## 14. Independent mastery check and completion gate

Use the following fresh assessment after the independent exercises. Do not copy the previous tables. Attempt first; if the answers were already read, choose new logical labels, starting counts and page size, and independently derive a fresh expected trace. A self-score is a record of demonstrated understanding, not a claim of certification.

### 14.1 Fresh trace

Three physical erase blocks A, B and C have four pages each. Initially A=[L2 V,L3 V,E,E], B and C all E, with map L2→A0 and L3→A1. All pages have p=8 KiB. Within the accounting interval:

1. Update L2 to A2.
2. Update L3 to A3.
3. Deallocate L3.
4. Relocate surviving L2 into B0 and erase A.

Produce every intermediate map and page state, check live-data preservation, count h, f, erases and final E/V/I. Derive H, F and WAF. Explain the failure if A is erased before relocating L2. Separately draw the controller and identify three roles. Explain what TRIM cannot guarantee and why a filesystem free-space count is not an erased-page count.

### 14.2 Reference check (after attempt)

After step 1 A=[I,L3 V,L2 V,E], map L2→A2, L3→A1. After step 2 A=[I,I,L2 V,L3 V], map L2→A2, L3→A3. After step 3 A=[I,I,L2 V,I], map L2→A2 only. Relocate L2 to B0 (map L2→B0; A2→I); erase A. A and C all E, B=[L2 V,E,E,E]. Final E=11, V=1, I=0. h=2, f=3, erases=1. H=16384 B, F=24576 B, WAF=1.5. Erasing A prematurely destroys current L2 contents. The destination must be E; no live mappings may point to A at erase. The independent explanation must distinguish command handling, translation and one other function (e.g. ECC, GC or wear leveling), not claim controller behavior universal. Deallocation is neither immediate erase nor sanitization or a recovery guarantee. Filesystem free space is a logical accounting result, not the physical E count.

| Core criterion | Required evidence at score 2 | Score 0–2 | Evidence location |
|---|---|---|---|
| C05-1: Reproduce a new mapping trace | Correct states, latest mapping and copy-before-erase rationale; reject unsafe destination | | |
| C05-2: Controller functions | Three distinct roles explained in own language with accurate layered drawing | | |
| C05-3: Deallocation limitation | Explain what is communicated, what is not guaranteed and why paper route is safe | | |
| C05-4: Write amplification | Correct numerator/denominator, consistent interval, units and separate erase count | | |

All four rows must independently reach 2. Score 0 for not demonstrated or incorrect; 1 for partial/guided; 2 only for independent correct explanation and evidence. No aggregate score compensates for a missing criterion. Safety and evidence integrity are mandatory separate vetoes; no destructive/privileged activity, invented data, false observation or unredacted sensitive data. If a criterion is below 2, revise the explanation and solve a fresh variant before proceeding. Actual learner scores and dates remain blank until assessed.

| Completion record | Learner entry |
|---|---|
| Attempt date and ID | |
| Paper route confirmed | |
| Corrections retained in journal | |
| Safety veto: clear / pending / fail | |
| Evidence integrity veto: clear / pending / fail | |
| Independent mastery decision and reviewer (self/mentor) | |
| Revisit in 1–3 days and before capstone | |

## 15. Summary and handoff

The FTL separates stable host logical addresses from changing physical NAND placement. The controller can place a new version into an erased page, change the current mapping and retire the old one. Invalidated data does not become erased merely because a mapping changed. GC copies needed data before erasing groups of pages; write amplification captures additional programming over a defined interval. Wear leveling, overprovisioning, ECC and bad-block handling help manage different constraints but do not make NAND infallible. TRIM/deallocation supplies logical-range information, not a promise of immediate erasure, data recovery or sanitization. Data and mapping durability are separate from the crash-free paper model. These distinctions let you interpret storage behavior without inventing a benchmark or firmware mechanism.

Record your own architecture diagram, corrected trace, independent WAF calculation and remaining question in [learning-notes.md](learning-notes.md). Next: [06-sequential-versus-random-io.md](06-sequential-versus-random-io.md), where you will compare logical offset order, request size, locality and their possible workload-dependent effects. Detailed metrics follow in Topic 07; write durability follows in Topic 09. Advance only after demonstrating all current core competencies and clearing both vetoes. Do not execute real storage commands from the paper models.
