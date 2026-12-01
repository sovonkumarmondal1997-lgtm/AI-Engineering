# 10 — RAID, Redundancy versus Backups Awareness

**Module:** `06-Storage-Devices-and-Data-Persistence/`  
**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C02-Computer Hardware and Processor Architecture/`  
**Version:** 1.0 · foundational instructional baseline  
**Depth:** Core — striping, mirroring, single/double parity capacity, failure domains, independent backups and recovery reasoning. Awareness — degraded mode, rebuild, RPO/RTO and recovery verification.  
**Previous:** [09 — Storage caches, write buffers and durability](09-storage-caches-write-buffers-and-durability.md)  
**Next:** [11 — Local, external and network storage overview](11-local-external-and-network-storage-overview.md)

## 1. Introduction and learning objectives

Imagine an AI team has spent several days preparing a dataset and generating model checkpoints. A single storage device fails. Can training continue? Can the latest checkpoint be recovered? Can an earlier, correct checkpoint be recovered if the latest one was accidentally overwritten? These are three different engineering questions. Combining devices into a redundant array can help with a particular hardware failure. Keeping independent historical copies helps with recovery. Neither replaces a well-defined write-persistence contract from Topic 09.

RAID stands for redundant array of independent disks (historically also inexpensive disks). It organizes multiple storage members into a logical storage arrangement. Depending on the layout, the array can aggregate capacity, distribute requests and retain redundant information. A backup is a recoverable copy of data or system state maintained to restore an earlier valid state. Redundancy and backup solve overlapping but different problems: the former can help keep a current logical state accessible despite member loss, while the latter provides a recovery point when that state is unavailable or no longer correct.

After completing this lesson independently, you should be able to:

- Explain member, chunk, stripe, mirror, parity, logical array, degraded mode and rebuild.
- Draw RAID 0, 1, 5, 6 and conventional two-way-pair RAID 10; distinguish data from redundancy.
- Calculate raw and ideal usable capacity, redundancy overhead and capacity efficiency using stated units and assumptions.
- Use binary XOR to reconstruct one known missing chunk and explain the ambiguity of multiple missing chunks.
- Determine tolerated member-loss patterns under a stated model, especially the location-dependent behavior of RAID 10.
- Explain capacity versus performance versus availability trade-offs and the limits of rebuild calculations.
- Distinguish RAID, replication, snapshots and independent versioned backups; identify shared failure domains.
- Identify a recoverable version, calculate recovery-point age and compare recovery duration to stated objectives.
- Describe a safe restore verification and complete the mastery gate using paper only.

## 2. Prerequisites, notation and safety

### 2.1 Readiness check

Attempt before reading the right column. If you cannot explain a concept, revisit the earlier lesson rather than memorizing a formula.

| Required knowledge | Question | Expected reasoning |
|---|---|---|
| Digital logic: XOR | What is 1 XOR 1? | Zero; XOR indicates whether two bits differ. |
| Topic 03: interfaces | Does four drives imply four times the application throughput? | No; interface, controller and workload constraints remain. |
| Topic 04: logical addresses | Is an exposed logical block necessarily on a single fixed physical medium location? | No; mapping layers intervene. |
| Topic 07: metrics | Are operation count and byte throughput the same metric? | No; request size and measurement boundary matter. |
| Topic 08: organization | Does another partition of the same drive survive total device loss? | No, it shares the device. |
| Topic 09: durability | Does a successful write prove recovery after any failure? | No, acknowledgement and failure contract must be specified. |

### 2.2 Mathematical and evidence conventions

| Symbol | Meaning | Unit / domain |
|---|---|---|
| n | Number of active array members, excluding separate spares | Positive integer |
| C | Equal capacity of one active member | TB, GB or bytes, consistently |
| R | Raw active-member capacity | Same capacity unit as C |
| U | Ideal usable array capacity before filesystem overhead | Same capacity unit |
| H | Capacity not exposed as user data in the ideal layout | Same capacity unit |
| eta | Ideal capacity efficiency | Dimensionless or percent |
| D_i | Data chunk at index i | Equal-length bit strings in XOR model |
| P, Q | First and second redundancy symbols, where applicable | Equal-length chunks in the conceptual diagram |
| F | Set of failed member identities | Set, not a byte value |
| t_f, t_b, t_r | Failure, recoverable-state and restoration timestamps | Same clock and time units |

Decimal 1 TB = 10^12 B; 1 GB = 10^9 B. Binary 1 TiB = 2^40 B; 1 GiB = 2^30 B. A decimal 2 TB member is about 1.819 TiB, not 2 TiB. Do not mix bytes, bits, GB, GiB, TB and TiB in one equation without conversion. XOR is written `XOR` or `⊕`; it is not arithmetic addition.

Evidence labels follow the module: M = manufacturer-reported, S = synthetic input, D = derived expected result, O = actual permitted observation, U = unavailable/unverified. All worked examples here are S inputs and D results, not measured performance or recovered data. The letter U in capacity formulas is a mathematical symbol; evidence label `U` in a record has the separate meaning unavailable/unverified.

### 2.3 Mandatory safety boundary

Read [README.md](README.md) and [Labs/README.md](Labs/README.md). This lesson is paper-only. No physical opening, cable removal, unplugging, deliberate disk failure, device removal, initialization, array creation, conversion, repair, rebuild initiation, formatting, partitioning, privileged commands, SMART self-tests, power interruption, cache changes or recovery overwrites. Do not connect an additional drive or install software merely to complete these tasks. Do not use production systems, network shares or important files as experiments. Cross out a drawn column to model a lost disk; never remove a real member. An actual storage warning means stop practical activity and seek authorized assistance, not reproduce a fault. Restore verification is discussed conceptually only. No hardware performance or recovery result is required to pass.

## 3. Storage architecture: what an array does

A storage member is an independently identified device or eligible backing unit participating in a layout. In the lesson each member represents a separate whole drive. Two partitions on one drive may appear as different logical units, but do not constitute two independent physical failure domains. A chunk is a contiguous amount of logical data assigned to a member before distributing the next chunk. A stripe groups chunks across members at a corresponding logical position. A data stripe's usable payload excludes parity chunks. A mirrored pair stores two copies of each protected logical chunk in the teaching model.

```text
Application / filesystem / volume
               |
        logical block address
               v
    RAID mapping and coordination layer
       |        |         |        |
    member A member B  member C member D
       |        |         |        |
      media    media     media    media

    Independent backup boundary (outside live array)
    versioned copies + access controls + restore plan
```

The array layer maps logical requests to one or more member requests. It might be implemented in a dedicated controller, in OS software or within a storage system. An ordinary application may see only a logical block device, not the redundancy layout. Controller memory and caches can still be volatile; the completion and durability issues of Topic 09 remain. A hardware controller can itself be a shared failure point, and software layouts still depend on the host, kernel and physical interfaces. No implementation type alone proves recovery.

### 3.1 State and fault model

Throughout the capacity and failure exercises assume healthy equal-capacity active drives initially, an intact and correctly implemented array, known fail-stop whole-member losses, correct surviving data and metadata, no other concurrent fault, no spares and no overhead. A failed member is identified, and its contents are inaccessible. This is not a probability model: no failure rates, independence probabilities or mean time to failure are assumed.

| State | What it means in this lesson | What cannot be inferred |
|---|---|---|
| Healthy | Required members and redundancy are present | Future failures impossible |
| Degraded | A tolerated member loss has reduced redundancy | All remaining workloads meet latency targets |
| Rebuilding | A replacement's required contents are being reconstructed | Historical data are being restored |
| Beyond tolerance | Required information is missing in the stipulated model | Every byte is irretrievable in every actual implementation |
| Unknown | Status or integrity cannot be established | Healthy or safe to experiment |

A rebuild reconstructs the current layout, not a previous application version. During rebuild, read load, writes and controller work compete with normal requests. Surviving devices can have latent unreadable sectors. Shared power, cooling, controller, credentials, firmware defects and environmental hazards can affect many members. Consequently, ideal tolerances are conditional capabilities, not guarantees of availability, reliability, or durability.

## 4. Five RAID layouts

The original roadmap capacity table follows. Its assumptions are the equal-member, no-spare, no-overhead model above. RAID 1 specifically means a two-way mirror; RAID 10 specifically means striping across disjoint two-way mirrored pairs, with an even member count of at least four.

| Model | Ideal usable capacity | Illustrative failure tolerance |
|---|---:|---|
| RAID 0, n≥2 | nC | none |
| RAID 1, two-way mirror | C | either one drive |
| RAID 5, n≥3 | (n−1)C | any single member failure |
| RAID 6, n≥4 | (n−2)C | any two member failures |
| RAID 10, even n≥4, two-way pairs | nC/2 | one per pair; two in same pair can lose array |

The original roadmap diagram follows (preserved as text). Each row of the RAID 5 display represents one member; each vertical column represents a stripe. D represents a data chunk, P a parity chunk.

```text
RAID 0:    disk A [D0][D2]    disk B [D1][D3]
RAID 1:    disk A [D0][D1]    disk B [D0][D1]
RAID 5:    disk A [D0][D2][P2]
           disk B [D1][P1][D4]
           disk C [P0][D3][D5]
           P0 relates D0,D1; P1 relates D2,D3; P2 relates D4,D5
```

### 4.1 RAID 0 — striping without redundancy

With two members, place D0 on A, D1 on B, D2 on A and D3 on B. A logical sequence can use more than one device. A separate request may access only one member, and parallel throughput still depends on request sizes, queue depth, media and controller constraints. If B fails, D1 and D3 are unavailable. Knowing D0 and D2 gives no general equation that reconstructs those missing chunks. The full array cannot satisfy arbitrary reads. RAID 0 exposes all active capacity in the ideal model but provides no member-loss tolerance.

### 4.2 RAID 1 — two-way mirror

Two members retain equivalent current logical contents. Reads may be served from a surviving member if the other fails; normal writes must maintain both copies according to the implementation's policy. Two equal 2 TB members give 2 TB ideal usable capacity because each user byte has a redundant copy. An overwrite or deletion performed through the logical volume changes the logical state and normally affects both mirrors. Mirroring is not version history. If one member fails, the remaining current copy is the only surviving copy within the pair until redundancy is restored. Another loss in that pair defeats the model.

### 4.3 RAID 5 — distributed single parity

A stripe of n equal-size chunks contains n−1 data chunks and one parity chunk. Parity rotates between members in this illustrative layout rather than occupying the same dedicated member in every stripe. For three members, a stripe can store D0, D1 and P0; the next stores D2, P1 and D3. Parity derives from the data, allowing reconstruction of a single known missing chunk per stripe. A member loss removes one chunk from each stripe. Under the assumptions, reads can be reconstructed from the survivors. Two lost members remove two chunks per stripe; one XOR relation is generally insufficient to recover two unknown data chunks. If one missing chunk is parity and another is data, no surviving parity is available to reconstruct that data.

### 4.4 RAID 6 — distributed dual parity

A stripe has n−2 data chunks and two redundancy chunks. The second must provide additional independent coding information sufficient to recover the modeled two erasures; simply storing the same XOR parity twice does not make two unknown data values uniquely solvable. The code details, often involving finite-field operations, are deferred. The paper diagram illustrates positions, not a specific vendor's exact layout or parity algorithm.

```text
              Member A  Member B  Member C  Member D
Stripe 0        D0        D1        P0        Q0
Stripe 1        D2        P1        Q1        D3
Stripe 2        P2        Q2        D4        D5
Stripe 3        Q3        D6        D7        P3
```

A proper dual-parity scheme with valid surviving information tolerates any two member losses in the model. Four 2 TB members give two data chunks' worth of capacity per stripe, or 4 TB usable. This does not prove that a real array can handle a third failure, arbitrary corruption, or failure of the system containing all four members.

### 4.5 RAID 10 — striping across mirrored pairs

```text
             Logical stripe stream
                /             \
           Pair 0             Pair 1
       A [D0][D2]          C [D1][D3]
       B [D0][D2]          D [D1][D3]
```

Every pair contains a complete copy of its own assigned chunks, not the whole array. One lost member in each pair is tolerated; two losses within the same pair remove that pair's required data. With four members A,B,C,D, A and C may fail and the array's information survives on B and D. A and B failing together loses pair 0; C and D cannot reconstruct D0 and D2. A four-drive RAID 10 therefore tolerates any single member failure and some, but not all, two-member failures. RAID 0+1 (mirroring striped groups) is a different layout; do not silently use its failure rule here. Real RAID 10 implementations can use other copy/placement arrangements: this lesson explicitly uses disjoint two-way pairs only.

## 5. Capacity mathematics

### 5.1 Derive the formulas

Raw active capacity R = n × C. Ideal usable capacity U is the portion reserved for distinct data, not duplicated copies or parity. Define H = R − U and eta = U/R. Multiplying eta by 100 yields percent efficiency. If spares are present, distinguish total installed capacity from active-member capacity; do not count a spare as a data member. Real array metadata and filesystem reservations further reduce user-available capacity. These are array-level calculations, not filesystem free-space measurements.

RAID 0: all n chunks are data, so U = nC. RAID 1 with two members: one distinct copy per pair, so U = C. RAID 5: n−1 data chunks per stripe, so U = (n−1)C. RAID 6: n−2 data chunks per stripe, so U = (n−2)C. RAID 10: n/2 pairs, each contributing C distinct data, so U = nC/2. Do not evaluate a formula before verifying the layout's minimum count and parity requirements; e.g., RAID 6 with three members is outside this conventional model even if the expression gives a positive number.

### 5.2 Original roadmap worked capacity example

Inputs S: four equal 2 TB active drives, no spares/overhead. Raw capacity = 4 × 2 = 8 TB. Compute each valid four-member layout, plus a **separate** two-member mirror as prescribed.

| Layout | Raw TB | Calculation | Ideal usable TB | Overhead TB | Efficiency |
|---|---:|---|---:|---:|---:|
| RAID 0 | 8 | 4 × 2 | 8 | 0 | 100% |
| RAID 5 | 8 | (4−1) × 2 | 6 | 2 | 75% |
| RAID 6 | 8 | (4−2) × 2 | 4 | 4 | 50% |
| RAID 10 | 8 | 4 × 2 / 2 | 4 | 4 | 50% |
| RAID 1 (two drives) | 4 | 1 × 2 | 2 | 2 | 50% |

Check: raw = usable + overhead in each row. RAID 6 and RAID 10 yield the same capacity here, but only RAID 6 has the modeled guarantee for every two-member loss. Two mirrored 2 TB drives supply 2 TB, not 4 TB. For the project Case J, the corresponding four-member RAID 5 and RAID 6 results are 6 TB and 4 TB respectively; those are synthetic values, not measurements.

### 5.3 Unequal members and spare capacity (awareness)

Suppose a conventional equal-slice RAID 5 uses four 4, 4, 6 and 6 TB drives. If only 4 TB from each is used, active slices sum to 16 TB, with 4 TB parity-equivalent overhead, giving 12 TB ideal usable. Installed raw is 20 TB; 4 TB outside the modeled slices is not automatically usable by this array. Some systems support different arrangements, so the smallest-member model is an explicit simplification, not a universal rule.

If five 2 TB drives are installed but four are active RAID 5 members and one is a spare, installed raw is 10 TB, active raw is 8 TB and ideal usable is 6 TB. A spare provides replacement capacity, not another independent parity chunk. The arithmetic does not say that a spare has already rebuilt missing data. Verify the actual array model before a real capacity estimate; no array changes are allowed here.

## 6. XOR and reconstruction

### 6.1 Binary foundations

XOR compares corresponding bits: identical bits produce 0, different bits produce 1. It is associative and commutative, and x XOR x = 0, x XOR 0 = x. Equal-length strings are processed bit by bit without carry. Use the fixed four-bit width in exercises; a leading zero is part of the representation.

| a | b | a XOR b |
|---:|---:|---:|
| 0 | 0 | 0 |
| 0 | 1 | 1 |
| 1 | 0 | 1 |
| 1 | 1 | 0 |

For a two-data-chunk stripe, P = D0 XOR D1. If D0 is known missing, take P XOR D1 = D0 XOR D1 XOR D1 = D0. The same principle reconstructs any one missing chunk when all other chunks of the stripe are valid. If P itself is missing, compute it again from the data.

### 6.2 Original roadmap XOR example

Inputs S: D0=1010, D1=0110. Compute P=1100. The bitwise steps are:

```text
   1 0 1 0   D0
XOR 0 1 1 0   D1
------------
   1 1 0 0   P

   1 1 0 0   P
XOR 0 1 1 0   D1
------------
   1 0 1 0   reconstructed D0
```

Cross out D0 on paper, reconstruct it, then check the recovered value XOR D1 gives 1100 again. If D1 was missing, 1100 XOR 1010 = 0110. If D0 and D1 are both unknown but P=1100 remains, (0000,1100) and (1010,0110) are both possible pairs. There are sixteen possible ordered pairs of four-bit values for this parity, not a unique solution. This illustrates why RAID 6 needs an additional independent relation, not a duplicate parity chunk. Even a consistent parity check cannot prove all data are correct: changing both data values with the same nonzero XOR mask leaves parity unchanged. A mismatching XOR sum can flag an inconsistency, but does not tell which member is wrong without other evidence.

### 6.3 Parity updates and write cost (awareness)

When one data chunk changes from old D to new D, the new single parity can be calculated as P_new = P_old XOR D_old XOR D_new. The reason is that the old data contribution is canceled and replaced by the new contribution. Example: P_old=1100, D_old=1010, D_new=0011. The other data chunk remains 0110. First 1100 XOR 1010=0110; then 0110 XOR 0011=0101, the new parity. Check directly: 0011 XOR 0110=0101.

One simplified small-write read-modify-write strategy reads old data and old parity, then writes new data and new parity: two reads and two writes at member boundary for a single logical write. A whole stripe write can compute parity from the supplied new data without those old-data reads in an ideal implementation. For a four-member RAID 5 stripe with 4 KiB chunks, the logical new data are 12 KiB, and four chunk writes total 16 KiB. These are modeled member operations, not physical disk IOPS, NAND write amplification, or measured elapsed time. Caching, stripe coalescing, concurrency, degraded state, metadata and flush policies affect real work. A crash between related data and parity updates can create inconsistency (write-hole awareness); recovery mechanisms are implementation-specific and deferred. Neither parity nor mirroring by itself guarantees atomic writes.

## 7. Failure tolerance and rebuild reasoning

### 7.1 Explicit member-loss cases

Use four members A, B, C, D for RAID 0, 5, 6 and 10; RAID 10 pairs are AB and CD. Treat each loss as known and complete. For RAID 1 use two members A,B separately.

| Failed members | RAID 0 | RAID 5 | RAID 6 | RAID 10 |
|---|---|---|---|---|
| None | Survives | Survives | Survives | Survives |
| A | Fails | Survives | Survives | Survives |
| A,B | Fails | Fails | Survives | Fails |
| A,C | Fails | Fails | Survives | Survives |
| A,B,C | Fails | Fails | Fails | Fails |

Of the six distinct two-member-loss sets on four drives, RAID 10 survives AC, AD, BC and BD, but not AB or CD. RAID 6 survives all six. This is a count of possible sets, not a probability; real failures are not necessarily equally likely or independent. With six members in pairs AB, CD and EF, losing A,C,E is a tolerated three-loss pattern, but A,B is not a tolerated two-loss pattern. RAID 10 is guaranteed to tolerate any one failure in this model, not every set of two or three.

### 7.2 Degraded operation and time estimates

A rebuild often reads surviving chunks and reconstructs/writes required replacement data. A failed mirror member can be reconstructed from its surviving partner; a failed parity member or data member requires information from surviving stripes. Rebuild activity consumes I/O, CPU/controller work and possibly foreground latency headroom. A fault occurring before redundancy is restored can exceed the layout's remaining tolerance. A hot spare does not eliminate this exposure interval.

For intuition only, assume a stipulated replacement payload B=2 TB and a sustained effective replacement progress rate r=100 MB/s, constant and with no pauses. Time T=B/r = 2,000,000,000,000 / 100,000,000 = 20,000 s = 5 h 33 min 20 s (about 5.56 h). At 50 MB/s the model gives 40,000 s = 11 h 6 min 40 s. This is not a measured rebuild, not a universal estimate, not a reason to initiate one, and not the total surviving-drive read volume. The actual progress rate may vary, and further faults can prevent completion. Workload interference, controller limits, media errors, array geometry and verification are omitted. An authorized operator needs a platform-specific recovery process and verified backups before changing a live array. A learner must not perform such work.

## 8. Redundancy versus independent backup

### 8.1 Understand the failure domain

A failure domain is a set of resources affected by the same event or dependency. A separate partition on the same drive shares that drive's failure domain. Two disks in a single chassis may share its controller, power, cooling and physical location. Two servers may share a rack, site, administrative account or automated deletion policy. Copies need separation appropriate to the risks they are meant to survive. There is no single binary property of independence that covers every threat.

```text
LIVE DOMAIN                     RECOVERY DOMAIN
+----------------------+        +-------------------------+
| application / volume |        | versioned backup copies |
| RAID member A and B  | -----> | retained valid states   |
| shared chassis/admin | copy   | separate access policy  |
+----------------------+        | recovery catalog        |
                                +-------------------------+
                                  protected/off-site copy
```

The arrow represents an authorized backup process, not live mirror replication. Separate location, access credentials, protected retention, offline or appropriately immutable copies, and recovery testing can reduce correlated risks. Encryption can protect confidentiality but keys must also be recoverable. A backup destination accessible to every compromised production credential may be destroyed with the source. A second drive alone does not ensure historical recovery. A backup must contain the required data and metadata at a usable recovery point; a copy that is corrupt, expired, incomplete or inaccessible is not adequate evidence of recoverability.

### 8.2 Failure matrix

| Failure scenario | Redundant live array alone | Independent versioned recovery copy |
|---|---|---|
| One known whole-member failure | Redundant layouts can retain required data under model | Can restore if required and valid; not automatic continuity |
| Accidental deletion | Normally reflects deletion across current state | Earlier retained version can be recovered |
| Mistaken overwrite | Current redundant state may contain wrong version | Can restore a known-good prior version |
| Application-level corruption | Can retain/replicate corrupted bytes | May recover earlier clean state if retained |
| Malware or compromised credentials | May alter current data and accessible copies | Protected independent copies can reduce shared risk |
| Controller/chassis failure | Array availability can be lost; no universal recovery guarantee | Separate compatible recovery environment may help |
| Site disaster | Co-located devices may all be lost | Separate site/domain copy can address this risk |
| Power interruption | RAID alone does not define persistence/atomicity | Recoverable copy helps if new state invalid; sync contract still needed |

Every recovery claim is conditional on a suitable, independently accessible and verified copy. No single mechanism handles all rows. A backup is usually about restoring data and state, not keeping a service continuously online. A redundant array can remain accessible while serving incorrect data, and a protected backup can be temporarily unavailable while recovery resources are prepared.

### 8.3 Replication, snapshots and version history

Synchronous or asynchronous replication copies state to another target under a defined contract. A live mirror generally tracks the current state, so a deletion can propagate. A snapshot can preserve a point-in-time view using copy-on-write or other mechanisms; a snapshot stored solely on a failed pool can be lost with it. A versioned backup preserves selected earlier states according to retention policy. A snapshot replicated to an independently protected domain may form part of a backup design if it is actually recoverable. Do not assume every snapshot is independent or every replication is a backup. A common planning heuristic is three copies including the primary, on two storage media or suitably distinct storage arrangements, with one off-site copy; protected offline or immutable recovery and testing are additional considerations, not automatic guarantees or a rigid universal prescription.

## 9. Recovery objectives and restore verification

Recovery point objective (RPO) expresses the target maximum acceptable loss of recoverable state in time relative to an outage. Recovery time objective (RTO) expresses a target duration to recover the required service after disruption. Both are objectives, not observed performance or guarantees. RPO is not the same as backup frequency: jobs can fail, a completed backup can represent an earlier snapshot time, and corruption can require choosing an older known-good copy. RTO is not just copy time: detection, authorization, setup, transfer, validation and service recovery may all matter; define the measurement boundary.

### 9.1 Worked timeline (S/D)

A checkpoint backup captures valid state at 08:00 and becomes available at 08:15. A newer valid state captured at 10:00 becomes available at 10:15. At 11:30 an accidental overwrite occurs. A later scheduled backup is not yet completed. Under this paper scenario the 10:00 recovery point is known clean and accessible. Its age at failure = 11:30−10:00 = 90 minutes. If RPO target is 2 h, this recovery point is within the target; with RPO 1 h it misses. Do not subtract from backup completion time 10:15, because the stored state is from 10:00. Work performed between 10:00 and 11:30 may need reconstruction. If no changes occurred, actual lost work may be less than this time interval. If the 10:00 copy contains the bad state, choose the most recent earlier verified clean state, not merely the newest backup. If only 08:00 is valid, age = 3 h 30 min and the 2 h target fails.

Suppose the service is usable again at 14:00 following an 11:30 disruption. Measured recovery duration in a real incident would be 2 h 30 min; here it is only a derived hypothetical duration. RTO 3 h is met in the scenario, RTO 2 h is missed. Backup restoration and service validation must be included if the goal is service availability.

### 9.2 A conceptual restore verification checklist

For authorized real engineering, a restore plan should identify which version and dependencies are required, select a separate authorized destination, validate that the copy and recovery credentials are available, compare a trusted known-good checksum and inspect expected content, and verify the application can consume that restored version. Checkpoints may require the model architecture, tokenizer/configuration, optimizer state (for resuming training), dataset references and compatible software versions. A checksum compares byte identity against a trusted expected digest; it does not prove semantic correctness or that the original was clean. Validate the manifest and content as well. A successful backup job is not equivalent to a successful restore. Record recovered version, elapsed time and validation errors honestly. In this lesson sketch the procedure, do not execute a restore or overwrite actual files. No real digest, timing or recovery proof is assumed.

## 10. Engineering applications and trade-offs

| Workload | Question to ask before proposing a design |
|---|---|
| AI training scratch files | Are intermediate results reproducible? How much interruption is acceptable? |
| Model checkpoints | Which checkpoint versions and compatible metadata must survive? |
| Dataset archive | What is required retention, integrity checking and recovery capacity? |
| Database data and logs | Which commit/durability and recovery-point contracts apply? |
| Inference service artifacts | Can a known-good model version be restored and validated after a bad deployment? |

An illustrative team uses active storage for current dataset staging and checkpoints, a larger archive for historical assets, and a separately protected recovery copy for important checkpoints. RAID selection depends on active capacity, workload and tolerated faults; it is not a shopping recommendation. For example, a required ideal usable 5 TB and tolerance for every two whole-member losses cannot be met by four 2 TB drives in conventional RAID 6 (4 TB). RAID 5 gives 6 TB but fails the two-loss requirement. RAID 10 gives 4 TB and only conditional two-loss tolerance. Do not trade away a hard requirement by averaging scores. Reconsider member capacity/count or scope and reserve; also plan separately for backup and restore. A five-drive 2 TB RAID 6 model gives 6 TB before overhead, but that does not prove the actual filesystem, reserve and recovery requirements are met. No provisioning is part of this exercise.

Capacity efficiency can favor parity layouts, while write workload and latency constraints may favor mirroring. Striping offers capacity and potential parallelism but no redundancy by itself. Rebuild risks and the shared controller matter. Backup frequency and retention affect recovery point, storage consumption and operational overhead. Access control and separated failure domains affect whether copies survive a common event. There is no single universally optimal RAID level; decisions must be tied to workload, explicit failure contracts and tested recovery. Do not infer production readiness from this introductory paper lesson.

## 11. Guided practical investigation (paper only)

1. Record route P, date and safety checks. No hardware touched. Draw the original three layouts and the supplemental RAID 6 and RAID 10 layouts. Label chunks, stripes, member and backup boundaries.
2. Solve the original four-drive 2 TB example before comparing Section 5.2. State why the two-way mirror has a different raw total. Show raw = usable + overhead for every row.
3. On paper cross out A from the three-member parity diagram. For the first stripe, compute D0 from P0=1100 and D1=0110; reconstruct the lost parity in a stripe where A held parity using its two surviving data chunks (choose synthetic bits and record them). Cross out two columns instead: explain why RAID 5 cannot generally recover.
4. Sketch AB and CD pairs. Cross out A,C, then independently A,B. Mark available data and distinguish those scenarios from the RAID 6 fault model.
5. Draw an independent versioned copy and label the shared and separate failure domains. Use the failure matrix to explain accidental deletion, application corruption, compromised credentials and site failure. Explain a backup restore validation step.
6. Draw the 08:00/10:00/11:30 timeline, compute the newest valid recovery point's age, and compare RPO/RTO targets. Label S inputs and D results; actual observations O not attempted. Record one limitation and one corrected misconception.

The guided deliverable is a diagram set, capacity worksheet, XOR worksheet, failure matrix and recovery timeline. Check each calculation with a separate arithmetic method. Guided success alone is not independent mastery.

### 11.1 Original independent variant and learning-journal variant

Attempt both without copying the guided calculations. Roadmap inputs: six equal 4 TB drives; calculate RAID 5, RAID 6 and RAID 10; explain two failed drives in the same mirrored pair. Derived check: 24 TB raw; 20 TB, 16 TB, 12 TB ideal usable respectively; same-pair two-member loss is not tolerated. For an accidental deletion before the next backup, choose a stipulated most recent known-good retained version and compute its age; a mirror alone has no earlier version guarantee.

Learning-notes variant: six equal 3 TB drives, no overhead/spares. RAID 0 = 18 TB, RAID 5 = 15 TB, RAID 6 = 12 TB, RAID 10 = 9 TB. A separate two-way 3 TB mirror = 3 TB usable from 6 TB raw. Reconstruct missing D0 with D1=0011 and P=1010: D0=1001; check 1001 XOR 0011=1010. Explain same-pair loss and accidental deletion independently. Record results in [learning-notes.md](learning-notes.md), not as observed hardware output.

## 12. Independent practice — attempt all before solutions

| ID | Exercise (synthetic inputs) |
|---|---|
| Q01 | Four 3 TB drives: calculate raw, RAID 0, 5, 6 and 10 capacity/efficiency; also separate two-way mirror. |
| Q02 | Five installed 4 TB drives, four active in RAID 5 and one spare: installed, active, usable and active redundancy overhead? |
| Q03 | Four 2, 3, 3, 4 TB devices use only 2 TB each in RAID 6. Calculate installed raw, modeled raw, unused outside slices and ideal usable. |
| Q04 | RAID 6 with three members and RAID 10 with five in the stated model: should you calculate a usable capacity? Why? |
| Q05 | D0=1110, D1=0101. Compute P, recover D1, verify both. |
| Q06 | If P=0011 and both data chunks are unknown, give two valid ordered pairs and explain ambiguity. |
| Q07 | P_old=1010, D_old=1100, D_new=0001. Find new parity and independently cross-check from unchanged data. |
| Q08 | With AB, CD, EF mirror pairs, test F={B,D,F}, F={A,B}, F={C,E}. Explain why number of failures alone is insufficient. |
| Q09 | For a four-member RAID 5 full stripe with 8 KiB chunks, calculate logical payload and member-write payload in the stated ideal model. |
| Q10 | Replacement progress model: 4 TB at constant 200 MB/s. Calculate seconds and hours; name two omitted factors. |
| Q11 | Latest backup captured 09:00, finished 09:20; older clean backup captured 07:00. Failure 10:30; current backup corrupt. Which recovery point and age? RPO 3 h? Service restored 13:00; RTO 3 h? |
| Q12 | Team keeps a mirror and a snapshot on the same array; both use the same credentials. Identify four unaddressed failures and propose a separate restore verification (paper). |

### Worked solutions — read after attempting

**Q01.** Raw = 4×3=12 TB. RAID 0=12 TB (100%); RAID 5=9 TB (75%); RAID 6=6 TB (50%); RAID 10=6 TB (50%). Separate RAID 1=3 TB from 6 TB (50%). Overhead respectively 0, 3, 6, 6 and 3 TB. Compare with raw totals; do not include mirror members in the four-drive calculation.

**Q02.** Installed = 5×4=20 TB; active = 4×4=16 TB; usable = 3×4=12 TB; active overhead=4 TB. Another 4 TB is the spare's capacity. It is not already a second parity contribution.

**Q03.** Installed = 2+3+3+4=12 TB; active slices = 4×2=8 TB; outside slices=4 TB. Ideal RAID 6 usable = (4−2)×2=4 TB; parity-equivalent overhead within slices=4 TB. Real heterogeneous layouts may differ.

**Q04.** Reject both inputs for this model: RAID 6 requires at least four; RAID 10 needs even n≥4. Formulas have domains, not merely positive outputs. Other implementations are outside this exercise.

**Q05.** 1110 XOR 0101=1011. 1011 XOR 1110=0101; XOR recovered D1 with D0 returns 1011. A single missing chunk can be reconstructed when survivors are valid.

**Q06.** (0000,0011) and (0001,0010) both yield 0011. With one parity relation, choosing either four-bit unknown freely determines the other. This leaves 16 possible pairs, not one; duplicate parity would provide no additional independent relation.

**Q07.** Unchanged data contribution = 1010 XOR 1100 = 0110. P_new = 0110 XOR 0001 = 0111. Verify direct XOR of D_new and unchanged contribution. Do not interpret these as real physical writes.

**Q08.** {B,D,F} survives, one loss per pair; {A,B} fails, all members of pair AB lost; {C,E} survives. Exact member identities matter, unlike the ideal RAID 6 any-two-loss rule. No probability follows from these three examples.

**Q09.** Three data chunks ×8 KiB=24 KiB=24,576 B. Four member chunks ×8 KiB=32 KiB=32,768 B; the difference is one 8 KiB parity chunk. This is the ideal whole-stripe write payload before extra work, not a NAND programming metric.

**Q10.** 4×10^12/(200×10^6)=20,000 s≈5.556 h (5 h 33 min 20 s). Competing I/O and latent media errors are two omitted factors; additional verification and variable speed may also matter. No actual rebuild occurred.

**Q11.** Use 07:00 known-clean version because 09:00 is stipulated corrupt. Age=10:30−07:00=3.5 h, exceeding 3 h RPO by 0.5 h. Recovery duration=13:00−10:30=2.5 h, within 3 h RTO. The outcomes are separate: meeting RTO does not imply meeting RPO.

**Q12.** Example risks: whole-array loss, compromised credentials that can delete snapshots, site disaster and corruption predating the last retained correct version. A snapshot may help with a particular recent overwrite if it remains valid, but shares backing and authorization. Design a protected independent versioned copy in another suitable domain; on paper specify known-good version, manifest, trusted checksum comparison, expected content and application-level verification at a separate authorized destination. No restore is executed.

## 13. Common misconceptions and remediation

| Misconception | Correct reasoning | Remediation task |
|---|---|---|
| RAID 0 protects data because RAID means redundant | RAID 0 has no redundant information | Cross out one stripe column |
| Four 2 TB drives always expose 8 TB | Layout overhead changes usable capacity | Recompute all five capacity cases |
| Two RAID 10 losses are always safe | Pair membership matters | Compare AB and AC loss patterns |
| Double XOR parity means two independent equations | A duplicate relation adds no information | Construct two valid missing-data pairs |
| Parity identifies every bad chunk | XOR consistency does not locate arbitrary corruption | Apply same nonzero XOR mask to both inputs |
| Rebuild is backup restoration | Rebuild reconstructs current member contents | Draw separate historical copy |
| Another partition is independent backup | It shares physical device loss | Label device boundary |
| A mirror protects deleted files forever | Current state changes on both sides | Draw a deletion timeline |
| A completed backup meets RPO automatically | Recovery point age and validity matter | Distinguish capture and completion times |
| Copy success means restore success | Content, dependencies and service recovery need verification | Design paper restore checklist |
| A calculated rebuild time is guaranteed | Progress is a stipulated rate | Change rate; identify omitted factors |
| RAID guarantees crash consistency | Acknowledgement and ordering still matter | Revisit Topic 09 failure timeline |

## 14. Independent mastery gate

Use the 0–2 convention: 0 = absent/incorrect; 1 = partial/guided; 2 = independently demonstrated with correct reasoning and evidence. Do not use an average to compensate for a missing core requirement. Both module safety and evidence vetoes must be clear. Mark mastery pending until actually assessed. Attempt without answer keys; if previously seen, substitute fresh capacities, bits, failure identities and timestamps, independently verify with a calculator or mentor, and document corrections. This gate is not a claim of industry certification.

| Mandatory competency | Independent evidence at score 2 | Score |
|---|---|---|
| Correctly calculate all five ideal RAID cases | Fresh capacity worksheet; separate two-way mirror; domains and raw/usable check | Pending |
| Explain at least four failures not generally protected by RAID | Failure matrix, pair-location reasoning and independent copy rationale | Pending |
| Explain at least one restore verification | Version, separate authorized destination, trusted checksum or expected content validation | Pending |

Fresh assessment (S): eight equal 5 TB drives, no overhead/spares; calculate RAID 0/5/6/10 and a separate two-member mirror. With pairs AB, CD, EF, GH, compare {A,C,E,G} and {A,B}. Reconstruct missing D1 from D0=1001, P=0111. Identify four non-RAID-protected failures, and explain why a separate independent versioned backup helps. Backup captured 16:00, verified clean, disruption 19:15, service recovery 21:00; targets RPO 4 h and RTO 2 h. State restore validation method and failure model. Include a diagram and safety declaration.

<details>
<summary>Derived checks — reveal only after independent attempt</summary>

Raw 40 TB. RAID 0 40 TB, RAID 5 35 TB, RAID 6 30 TB, RAID 10 20 TB. Separate two-way mirror 5 TB from 10 TB. Pattern {A,C,E,G} leaves one survivor per pair; {A,B} loses pair AB. D1=0111 XOR 1001=1110; check 1110 XOR 1001=0111. Recovery point age 3 h 15 min, within 4 h; duration 1 h 45 min, within 2 h. Four suitable failures include accidental deletion, bad overwrite, malware/compromised credentials and site loss. Restore verification must check known-good identity and content, not overwrite the live source, and remain a paper plan. All these results are D, not O.

</details>

If wrong: identify whether the error was capacity domain, unit conversion, parity algebra, failure identity, version validity, timing boundary or safety scope. Correct it in a new journal entry; use a fresh variation, not repetition of memorized answers. No hardware activity is needed to fix an arithmetic or reasoning error.

## 15. Summary and handoff

RAID combines members into one logical storage arrangement; RAID 0 stripes with no redundancy, RAID 1 mirrors, RAID 5 uses single distributed parity, RAID 6 adds a second independent parity relation, and conventional RAID 10 stripes across mirrored pairs. Capacity is not availability; known member-loss tolerance is not protection against every failure. RAID parity is not a historical copy. A valid backup plan preserves earlier states in a suitable independent failure domain and establishes recoverability through verification. RPO and RTO define separate recovery objectives. Keep all numbers tied to explicit assumptions and evidence labels. Use [learning-notes.md](learning-notes.md) for independent reasoning and corrections, [Labs/README.md](Labs/README.md) for practical boundaries and [Projects/project-acceptance-criteria.md](Projects/project-acceptance-criteria.md) for the later AC11 health, redundancy and recovery criterion. The next lesson is [11 — Local, external and network storage overview](11-local-external-and-network-storage-overview.md); it adds placement, access model and additional failure/latency boundaries. Do not advance before the independent mastery gate is demonstrated.
