# 11 — Backups, Restore Points and Recovery Verification

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C04-Networking, Security and Reliability/`  
**Module:** `14-Computer-Security-Privacy-and-Reliability/`  
**Lesson:** 11 of 12 — Theoretical foundation with safe lesson-level practice

## 1. Introduction and learning objectives

Imagine that you have spent a week preparing a dataset for a machine learning experiment. You save the final file on your laptop and continue editing it. The next morning, the storage device fails. The file existed yesterday, your application worked correctly, and your laptop had disk encryption enabled. None of those facts establishes that you can recover your work today.

Now imagine that you copied yesterday's dataset into a second folder. If you accidentally overwrite the working file, the second copy may help. But if both folders are on the failed storage device, neither copy may be available. If both were accessible to a compromised account, both could have been changed. If the second copy is from the wrong version, successfully copying it back may restore the wrong data.

This lesson develops a central reliability principle: **the existence of a backup is not the same as demonstrated recoverability.** A recovery capability requires an appropriate version, accessible and protected backup data, the means to restore it, and evidence that the restored result is correct and usable.

### 1.1 Prerequisite knowledge and readiness

| Earlier learning | Knowledge to recall |
|---|---|
| Module 06 — Storage devices and data persistence | Persistent storage retains data across normal power cycles but can fail. Separate folders or partitions do not necessarily mean separate physical storage devices. |
| Module 10 — Filesystems | Files contain bytes and have associated metadata; copying contents and preserving metadata are different operations. |
| Lesson 01 — CIA and threat models | Availability concerns authorized access when needed; integrity and confidentiality also matter during recovery. |
| Lesson 06 — Hashing, checksums, encryption and digital signatures | A digest can help detect byte changes when compared to a trustworthy expected value. |
| Lesson 07 — Disk encryption and data at rest | Encryption has a defined protection boundary; recovery may depend on access to keys or other approved recovery mechanisms. |

These are the roadmap's core prerequisites. Lessons 03, 05, 08 and 09 provide useful supporting context about permissions, credentials, updates and destructive events. No knowledge of Python programming, RAID administration, enterprise storage, cloud infrastructure or database recovery is required.

Before continuing, answer without notes:

1. What is the difference between data stored in memory and data saved to persistent storage?
2. Can two folders on the same SSD both be lost when that SSD fails?
3. Why does a matching file digest need a trustworthy expected digest?
4. Can a correctly encrypted file still become unavailable?
5. Why might a copied file have identical content but different permissions or timestamps?

If you cannot explain an answer, revisit the corresponding prerequisite before performing the practical activity.

### 1.2 Learning objectives

By the end of this lesson, you should be able to:

- Explain backups, recoverable versions, restoration, recovery and the role of failure domains.
- Distinguish backups from synchronization, replication, RAID, snapshots and system restore points.
- Explain full, incremental and differential backup strategies at a conceptual level.
- Describe retention, independent copies, offline protection, immutability and encryption, including their limitations.
- Calculate and interpret recovery point objective (RPO), recovery time objective (RTO) and illustrative storage and recovery-time estimates.
- Explain how backup scope, version selection, dependencies and trust affect restoration.
- Demonstrate a versioned synthetic file restoration and reject an intentionally incorrect restored copy.
- Record expected results, actual evidence, restrictions and uncertainty without overstating recoverability.
- Relate these principles to software projects, datasets, model artifacts and AI engineering work.

### 1.3 Scope and safety

This is a foundational lesson, not authorization to administer a backup system, perform disaster recovery, test ransomware or repair a real device. Detailed enterprise replication, database transaction-log recovery, distributed snapshots, cloud backup policies and backup automation belong to later study.

Use only an explicitly authorized device and a private practice workspace, with ordinary user privileges. Every write operation in the lesson must affect newly created synthetic files only. Do not inspect real credentials, recovery keys, private documents, backup contents or raw diagnostic logs. Do not initiate an operating-system backup, change retention policies, attach unfamiliar media, configure a cloud service, create or apply a real restore point, format a disk, delete real files or change existing protection settings. If permission or safety is uncertain, stop and use the paper alternative. No purchases, installations, administrator access or network connectivity are required.

Suggested study duration: 120–180 minutes, divided between theory, practice and assessment. This is an estimate, not a mastery requirement.

## 2. Data loss, availability and recoverability

### 2.1 Why persistence is not a guarantee of preservation

Saving a file makes its content persistent under the normal behavior of the storage system. Persistence does not imply that the bytes will survive hardware faults, accidental modifications, software defects or unauthorized changes. A file can remain present but become corrupt, inaccessible or incorrect.

A useful starting distinction is between an *operational copy* (the data actively used by a program or person) and a *recovery copy* (data retained to recover a specified earlier state). These roles are about purpose, not simply file location.

| Failure scenario | Example | Potential recovery need |
|---|---|---|
| Physical storage failure | SSD controller stops responding | Obtain a copy from independent surviving storage. |
| Accidental modification | Dataset labels are overwritten | Recover an earlier correct version. |
| Accidental deletion | A project file is removed | Restore the required file and related information. |
| Logical corruption | Application writes invalid records | Recover a consistent, known-good version. |
| Credential or key loss | Encrypted backup cannot be unlocked | Use an approved, tested recovery mechanism. |
| Destructive compromise | Unauthorized changes reach multiple online copies | Select an independently protected, known-good version through the authorized incident process. |
| Environmental disaster | Device and nearby backup media are damaged together | Recover from a suitably separated location. |

A single failure may affect multiple security objectives. If a device is lost, unavailable data affects availability; exposed plaintext affects confidentiality; corrupted recovered files affect integrity. Recovering availability does not reverse an earlier unauthorized disclosure.

### 2.2 Prevention, resilience and recovery

Reliability engineering does not assume failures can always be prevented. It combines prevention, detection, tolerance of some failures, and recovery from disruptions that cannot be tolerated. A backup is one component of this approach.

```text
Normal operation
       |
       +--> Prevent foreseeable failures where practical
       +--> Detect and investigate abnormal conditions
       +--> Tolerate failures where the design permits
       |
       v
Disruption beyond normal protection
       |
       v
Assess scope and select a recoverable, trustworthy state
       |
       v
Restore to an authorized location --> Verify --> Return to use if approved
```

A backup generally helps after loss or corruption; it does not necessarily prevent the original failure or keep a service continuously available. Redundant infrastructure can reduce interruption in some failure scenarios, but redundancy does not remove the need to recover older versions. A system can be reliable during routine operation yet poorly recoverable after a rare event.

### 2.3 The meanings of backup, restore and recovery

| Term | Meaning in this lesson |
|---|---|
| Backup | A retained, recoverable representation of selected data or system state, intended to support restoration after loss or damage. |
| Recovery point | A particular state or time represented by recoverable data. |
| Restore | Reconstruct or retrieve data or state from a selected recovery source into a destination. |
| Recovery | The broader process of returning data, applications or services to an acceptable, verified state. |
| Recoverability | The capability to recover the required scope to a suitable state within applicable constraints. |
| Known-good version | A version supported by sufficient evidence of correctness and suitability for the intended recovery, not merely the newest available version. |

Restoring a file is narrower than recovering a working application. A restored file can have the correct bytes but still be unusable if a dependency, decryption key, permission, schema or application version is missing. Recovery acceptance must therefore reflect the intended use.

## 3. How backups work

### 3.1 The basic backup-and-restore mechanism

Consider a file named `dataset.txt`. At time T1, it contains version 1. A backup process captures that state in a separate recovery location. At time T2, the working file is changed to version 2. The earlier retained version is still available if the backup is not overwritten or lost.

```text
T1: Working file v1 ---- capture ----> Backup containing v1
                                             |
T2: Working file v2                          | retain v1
                                             |
T3: Request older version <---- select v1 ---+
                 |
                 v
           New restore location (v1)
                 |
                 v
            Verify against expected v1
```

The backup need not be a visible duplicate file. A backup system may package data into an archive, store chunks, compress or encrypt content, and maintain an index identifying file versions and where their bytes can be found. During restore, the system reads the necessary backup representation, reconstructs the requested state and writes it to the selected destination. The catalog, format, keys and software needed for reconstruction are part of the recovery dependency chain.

A typical conceptual lifecycle:

1. Identify the assets and define what must be recoverable.
2. Select a capture mechanism and a suitable recovery point.
3. Read the authorized data, accounting for changes during capture.
4. Transfer or encode the required data into backup storage.
5. Record the version, scope, capture result and relevant integrity information.
6. Protect and retain the recovery copy and its metadata.
7. Periodically restore to an approved separate location and validate the result.
8. Maintain the plan as assets, risks and recovery requirements change.

### 3.2 Backup scope: what exactly is captured?

A backup's scope is the explicit set of items it is intended to preserve. You cannot assume that a system includes everything just because a status screen says a backup completed.

| Scope | Typical contents | Possible exclusions or dependencies |
|---|---|---|
| Selected files | Documents, scripts, datasets, manifests | Other folders, permissions, installed software, application state |
| File tree | Selected directories and their files | Excluded or inaccessible paths, some metadata, linked external resources |
| Application data | Application records and associated configuration | External dependencies, service identities, incompatible software versions |
| System image | Captured disk or system state according to the tool | Other volumes, external services, required recovery media or keys |
| Reproducible artifact plan | Source inputs, configuration, version references and instructions sufficient for an authorized rebuild | Exact original artifacts if nondeterminism, missing dependencies or changed source data prevent recreation |

For a later AI project, a model-weight file alone may not be sufficient: preprocessing instructions, model configuration, tokenizer, dataset version and compatible runtime may be necessary. Some data may be recoverable from a governed upstream source instead of duplicated. That choice requires evidence that the source and version will remain available under appropriate authorization.

### 3.3 Capturing consistent data

A backup process must capture a suitable state, not just a collection of bytes. Suppose two files must agree: `data.txt` lists examples and `manifest.txt` records their count. If one file changes while a copy is in progress, the captured pair may be inconsistent even though both copied successfully.

```text
Time 10:00: data v1 + manifest v1 (consistent)
Time 10:01: backup copies data v1
Time 10:02: application updates both files to v2
Time 10:03: backup copies manifest v2
Result: backup contains data v1 + manifest v2 (possibly inconsistent)
```

For this lesson, use a tiny static synthetic file and do not modify it during copying. Production tools may use coordinated application capture, filesystem snapshots or other mechanisms to establish an appropriate point in time. A crash-consistent snapshot may capture a state comparable to abrupt interruption, whereas application-consistent capture coordinates with the application's requirements. Exact guarantees depend on the tool and workload. Deep implementation is deferred.

### 3.4 Full, incremental and differential backups

These are common conceptual strategies. Product-specific terminology and restoration mechanisms may differ; a managed system may reconstruct a full logical recovery point while storing only changes internally.

| Strategy | What is retained in the simplified model | Recovery inputs in the simplified model |
|---|---|---|
| Full | All selected data at the capture point | The selected complete backup |
| Incremental | Changes since the previous backup in the chain | Base full backup plus required subsequent increments |
| Differential | Changes since the latest full backup | Base full backup plus the selected differential |

```text
Day:          Monday       Tuesday       Wednesday       Thursday
Full:         F(M)         F(T)          F(W)            F(Th)
Incremental:  F(M)         I(T)          I(W)            I(Th)
Differential: F(M)         D(T)          D(W)            D(Th)

Simplified Thursday recovery:
Full         -> F(Th)
Incremental  -> F(M) + I(T) + I(W) + I(Th)
Differential -> F(M) + D(Th)
```

The plus signs mean applying the relevant backup data according to the backup format, not simple file concatenation. Deletions and replacements also need to be represented. Some systems use synthetic fulls, deduplication or internal dependency management; do not assume a visible chain exactly mirrors the physical implementation.

**Worked storage example:** Assume a 100 GB dataset remains 100 GB, with 5 GB of different, nonoverlapping blocks replaced each day after Monday. There are four recovery points. Ignore metadata, compression and deduplication.

- Four full backups: `4 × 100 GB = 400 GB`.
- One full plus three increments: `100 + 5 + 5 + 5 = 115 GB`.
- One full plus three differentials: `100 + 5 + 10 + 15 = 130 GB`.

These are estimates for the stipulated model, not a general storage calculator. Changed blocks that overlap, growing datasets, compression, retained versions and internal storage designs can change the outcome. Less storage consumption does not automatically mean faster or safer recovery. A missing required increment can prevent reconstruction of some later recovery points.

### 3.5 Version retention and last known good

Retention determines which versions remain available and for how long. Keeping only the latest copy may be insufficient if a corruption event is discovered after a later backup captured damaged data.

```text
09:00 backup A: known correct
10:00 accidental corruption starts
11:00 backup B: captures corrupted state
12:00 backup C: captures corrupted state
13:00 corruption discovered

Newest backup is C; latest known-good backup in this example is A.
```

The correct version is selected through evidence, not recency alone. A retention policy balances storage cost, recovery needs, confidentiality, data lifecycle requirements and the time needed to discover problems. Do not retain personal or confidential data indefinitely simply because storage is available. Any real retention or deletion decisions require authorized policy.

## 4. Backups versus related storage and recovery mechanisms

### 4.1 The comparison

| Mechanism | Principal purpose | Why it may be insufficient by itself |
|---|---|---|
| Simple file copy | Duplicate selected content | May be overwritten, share the original failure domain or omit metadata. |
| Backup | Retain recoverable versions according to a defined scope | Can fail, omit data, be inaccessible or preserve an incorrect state. |
| File synchronization | Keep locations aligned | Deletions and modifications may propagate; version history and retention vary. |
| Replication | Maintain another current or near-current representation | Logical errors may replicate; older versions and isolation depend on design. |
| RAID | Combine storage devices for performance and/or fault tolerance depending on RAID level | Some levels provide no redundancy; redundant levels do not inherently retain earlier file versions. |
| Snapshot | Represent selected state at a particular point in time | May depend on original storage or shared metadata; isolation and persistence vary. |
| System restore point | Restore selected system state using a platform mechanism | May omit personal files, other volumes or application data. |
| System image | Capture broader system or disk state | Restore may be disruptive and may need compatible hardware, software and recovery keys. |
| Archive | Retain data for future reference or policy needs | Recovery speed, version scope and tooling may not satisfy operational recovery objectives. |

A mechanism can serve more than one purpose. A versioned synchronization service with protected recovery history can contribute to a backup strategy, and snapshots copied to independent protected storage can provide backup recovery points. The engineering question is not the label: it is whether the design meets the required recovery scope, failure isolation, retention and validation criteria.

### 4.2 Why synchronization is different from a retained version

```text
Synchronization example (assume deletion propagation):
  Local file v1 <------ synchronized ------> Remote file v1
  Local file deleted ---- sync event ------> Remote file deleted

Versioned backup example:
  Working file v1 ---- capture ----> Protected recovery version v1
  Working file deleted             Recovery version v1 retained
```

The first scenario assumes propagation and no usable retained history. Some services offer recycle bins or previous versions; their behavior depends on settings and retention. Synchronization is useful for collaboration and access across devices, but do not infer that it provides independent recovery against every failure. Cloud storage also introduces account access, availability, privacy and retention constraints.

### 4.3 RAID and redundancy

RAID stands for Redundant Array of Independent Disks. The name describes a family of storage layouts; not all levels provide redundancy. For example, mirroring maintains equivalent current data on multiple devices and can tolerate some device failures under the appropriate design. Striping without redundancy can instead increase the scope of data loss when a member fails.

A mirrored volume normally records a legitimate write on its members. If an authorized program accidentally overwrites a file, the mirror may faithfully retain the wrong current data. Redundancy helps availability for certain physical failures, while an independently retained older recovery version helps with logical loss.

```text
Working volume:  record = v1 --> overwritten with v2
Mirrored member: record = v1 --> overwritten with v2
Backup version:  record = v1 --> retained as v1 (if protected)
```

Do not attempt to create or modify RAID in this lesson. RAID configuration and repair are later storage-administration activities with substantial data-loss risk.

### 4.4 Snapshots and system restore points

A snapshot is a point-in-time representation of a selected resource. A snapshot implementation may retain references to unchanged data blocks and record changed blocks elsewhere instead of immediately duplicating all bytes. This can be efficient, but it can also mean that deleting the underlying resource or losing its storage affects the snapshot. Other implementations store snapshots independently or support export. Ask which dependencies are shared rather than assuming all snapshots behave alike.

System Restore in Windows is a specific system recovery mechanism: it can roll back selected system files, registry settings and installed programs to an earlier state. It is not a general personal-file recovery system. Other similarly named recovery features, including broader point-in-time restore products, may have a different scope. Never assume that the words “restore point” alone establish which data will be restored or what will be overwritten.

**Lesson safety:** Do not create, apply or inspect the contents of a real restore point. Applying one may change installed software, drivers and configuration; broader recovery tools can overwrite personal data as well. Use a paper timeline to compare scopes.

## 5. Failure domains and protected backup copies

### 5.1 Independence is relative to a failure

A failure domain is a boundary within which a particular event can affect multiple resources together. It may be a storage device, workstation, room, electrical supply, account, administrator role, service or geographic location.

```text
One workstation / one SSD
+-----------------------------------+
| working/                         |
| backup/                          |  <- both lost if SSD fails
+-----------------------------------+

Separate storage devices (illustrative)
+-----------------+   +-----------------+
| Device A        |   | Device B        |
| working/        |   | backup/         |
+-----------------+   +-----------------+
   failure of A may not affect B
   shared site or account may still affect both
```

Two folders or partitions on one SSD are separate logical locations, not independent devices. A second internal drive may survive failure of the first but share the workstation's power, environment and operating privileges. An external disk continuously connected to the machine may be accessible to the same compromised account. Independence must be evaluated against the specific threat model.

| Placement | Example failure it may tolerate | Remaining shared risk |
|---|---|---|
| Second folder on same volume | Accidental edit of the working file only | Device loss, shared account, broad deletion |
| Separate physical drive | Failure of the original drive | Shared workstation/site, access authority |
| Independently administered storage | Some compromise of workstation credentials | Other shared administrators, site or service failures |
| Protected copy in a separate location | Some localized physical disasters | Key loss, provider or account compromise, retention limits |

These are conditional examples, not guarantees. A physical copy can be lost in transit; a geographically remote copy can share the same compromised credentials. Every claim requires an explicit failure model.

### 5.2 The 3-2-1 planning heuristic

A common starting heuristic is to keep three copies in total (the working copy plus two recovery copies), use two distinct storage media or suitably independent storage types, and maintain one copy off-site. This is a planning aid, not proof of compliance or resilience. The copies still need appropriate version retention, protection, keys, accessibility and restoration tests. No particular purchase or cloud service is required for this lesson; design the strategy on paper.

### 5.3 Offline and immutable copies

An offline backup is not accessible through ordinary online connections while offline, reducing exposure to some remote or account-based destructive events. An immutable backup is subject to controls that prevent alteration or deletion for a defined scope and period. These controls address different threats. Neither means the backup cannot be physically destroyed, expire, contain corrupted data, or be unavailable when needed. The exact immutability guarantee depends on implementation and administrative authority.

Offline media may need to be connected for capture or restore; during those periods its exposure changes. An immutable online copy may still be readable by an overprivileged account. Encryption protects confidentiality but is not a substitute for either isolation or version retention.

### 5.4 Confidentiality, authorization and recovery credentials

A backup frequently contains the same sensitive information as the source, sometimes including older information no longer present in the working copy. Protect it according to the authorized data classification. Use approved encryption where appropriate; restrict access to backups and restore operations to the minimum necessary authority. Do not make the decryption key or recovery credential accessible only through the same failed system that it is needed to recover.

From Lesson 07, distinguish the actual encryption key, a credential used to unlock it, and a recovery mechanism. They are not interchangeable. A backup can survive physical loss but be unrecoverable because its key is missing. Conversely, placing an unprotected key beside a stolen backup may undermine confidentiality. A sound design considers both secure custody and authorized availability.

| Control | Primary purpose | Limitation |
|---|---|---|
| Independent storage | Reduce shared physical or logical failure | Other failure domains can remain shared. |
| Version retention | Recover a prior suitable state | Incorrect versions can still be retained. |
| Offline or immutable protection | Reduce some unauthorized modification/deletion paths | Does not establish content correctness or eliminate all failure modes. |
| Encryption | Protect confidentiality under relevant key assumptions | Key loss can block authorized recovery. |
| Least privilege | Limit access and destructive authority | Correctly authorized operations can still be mistaken or compromised. |
| Restore testing | Demonstrate recovery under test conditions | Does not establish every future recovery scenario will succeed. |

The controls complement one another; none proves the entire recovery capability alone.

## 6. Recovery objectives and quantitative planning

### 6.1 Recovery point objective (RPO)

RPO describes the required point to which data must be recoverable after a disruption, commonly expressed as a maximum tolerable time interval of lost recent changes. It is a target set according to the importance of the workload. It is not the number of bytes lost, the duration of a backup job or the amount of time needed to restore data.

For example, a one-hour RPO means that under the defined failure scenario, the recovery capability should allow the workload to return to a state no more than one hour before the disruption. The appropriate target depends on what the owner can tolerate losing or reconstructing.

For a simple timeline with a known incident time and a known usable recovery point:

```text
Recovery-point gap = Incident time - Selected recoverable data time
```

**Worked example 1 — the roadmap scenario:**

```text
09:00                 10:00                 11:00    11:30
  |---------------------|---------------------|--------X
  last usable backup                              failure
                                              
RPO target: 1 hour
Recovery-point gap: 2 hours 30 minutes
```

- From 09:00 to 11:00: 2 hours.
- From 11:00 to 11:30: 30 minutes = 0.5 hour.
- Total gap = 2.5 hours = 150 minutes.
- RPO target = 60 minutes.
- Gap beyond target = 150 − 60 = 90 minutes.

The selected recovery point does not satisfy the one-hour objective in this example. It does not prove that exactly 150 minutes of work was lost: the amount of lost data depends on changes, whether other reliable records exist, and what can be reconstructed. If no data changed, the actual lost data could be zero even though the selected recovery point is older than the target.

### 6.2 Backup frequency is not the same as achieved RPO

Scheduling a backup every hour is one possible way to pursue a one-hour RPO. It does not guarantee it. Consider a job that begins capturing data at 10:00 but completes at 10:20. The 10:20 completion timestamp is not necessarily the time represented by its data. A failed 11:00 job may leave the 10:00 capture as the most recent usable state. A corrupted 10:00 capture may require an older version.

| Time | Fictional event |
|---|---|
| 09:00 | Last independently validated recovery point |
| 10:00 | Capture starts; this version is not validated |
| 10:20 | Capture job reports completion |
| 11:00 | Scheduled capture fails |
| 11:30 | Source becomes unavailable |

If only the 09:00 point can be established as usable, do not substitute the 10:20 job completion time in the calculation. Additional validation could establish another usable recovery point; until then, preserve that uncertainty. The date and time should use a consistent time zone and unambiguous clock reference.

### 6.3 Recovery time objective (RTO)

RTO is a target for how long recovery may take before the interruption has an unacceptable impact according to the applicable recovery plan. In a simple workload-level illustration, it expresses the desired maximum elapsed interruption until the required capability has been restored and accepted for use. The relevant measurement boundaries must be defined explicitly; some plans measure a narrower recovery phase, while others measure from disruption onset to verified service availability.

For the following example, we define the interval from disruption onset to the point at which the required service is verified usable:

```text
Recovery duration = Verified service recovery time - Disruption start time
```

| Event | Time | Duration since previous event |
|---|---|---:|
| Disruption starts | 11:30 | — |
| Scope assessed and recovery selected | 11:40 | 10 min |
| Required storage and access are ready | 11:55 | 15 min |
| Data restoration completes | 12:20 | 25 min |
| Dependency and functional checks complete | 12:35 | 15 min |

Total elapsed interruption = `10 + 15 + 25 + 15 = 65 minutes`. If RTO = 60 minutes, the objective is missed by 5 minutes. Counting only the 25-minute transfer would incorrectly conclude that the end-to-end recovery met this example's RTO.

```text
                   incident                          verified service
                      |-------------------------------------|
Data timeline:   backup point ---- gap ----> incident
                         RPO-related gap
                      |-- assess -- prepare -- restore -- verify --|
                                  RTO-related duration
```

The diagram illustrates two separate intervals. RPO looks backward to the recovered state; RTO looks forward to the restoration of capability. An excellent result for one does not imply an excellent result for the other.

### 6.4 Interpreting the four possible outcomes

Assume RPO = 60 minutes and RTO = 90 minutes, with the same defined timing boundaries in every case.

| Case | Recovery-point gap | Recovery duration | Interpretation |
|---|---:|---:|---|
| A | 30 min | 60 min | Both targets met in this case. |
| B | 120 min | 60 min | RPO missed; RTO met. |
| C | 30 min | 120 min | RPO met; RTO missed. |
| D | 120 min | 120 min | Both missed. |

For B, the system may return quickly but with older data than acceptable. For C, the recovered data may be recent enough but restoration takes too long. A passing synthetic exercise is not evidence that a real workload has met either target.

### 6.5 Estimating data transfer time

Suppose an illustrative dataset has a size of 24 GB (decimal units). Assume the actual sustained payload copying rate is 120 MB/s, and use `1 GB = 1,000 MB` consistently.

```text
Dataset size = 24 × 1,000 MB = 24,000 MB
Transfer time = 24,000 MB / 120 MB/s = 200 s
200 s = 3 min 20 s
```

If preparation requires 60 seconds and validation requires 100 seconds, and these phases occur sequentially with no overlap:

```text
Estimated duration = 60 + 200 + 100 = 360 s = 6 min
```

This is a simplified hypothetical estimate, not a measured benchmark. Real recovery may require requesting access, obtaining media, decrypting, decompressing, handling many small files, rebuilding software, retrying failures and validating data. Throughput can vary substantially. Network bit rates must not be confused with byte rates; advertised capacity is not actual sustained payload throughput.

### 6.6 Choosing objectives and balancing costs

Suppose a fictional model manifest changes once per day and training experiment metadata changes every 15 minutes. The owner might select different recovery targets based on the effort needed to recreate each kind of data and the impact of interruption. A smaller RPO can require more frequent capture or other recovery mechanisms. A smaller RTO can require more readily accessible backup media, prepared tools, greater bandwidth or additional engineering effort. Retaining more historical versions can increase storage and governance costs.

Do not choose targets solely because they are easy to measure. Choose them based on required recovery scope, tolerated disruption and data loss, then assess whether the proposed strategy can achieve them. Real targets are owner-approved decisions; the numbers in this lesson are illustrative.

## 7. Recovery verification and evidence integrity

### 7.1 Why copying successfully is not enough

A backup program may report success because it completed the requested operation. That is useful operational evidence, but it does not establish every necessary recovery condition. The wrong folder may have been selected. A newer version may be corrupt. Recovery permissions or keys may be unavailable. A backup can be readable but contain only a subset of the intended data.

A defensible verification process begins with criteria chosen before restoration. For a static synthetic file, these can be straightforward:

| Check | Question answered |
|---|---|
| Scope | Was the intended file selected? |
| Version | Is this the requested recovery point? |
| Availability | Can the required recovery representation be accessed? |
| Byte size | Is the restored file the expected length? |
| SHA-256 digest | Does its digest match a trusted reference for the selected version? |
| Content equality | Are the restored bytes identical to the known expected bytes? |
| Usability | Can the intended content be read and interpreted? |
| Isolation | Were the working copy and retained backup protected from unintended writes? |
| Timing | How long did the defined restoration and verification interval take? |

Equal lengths alone are weak evidence. Different contents can have the same length. Matching cryptographic digests provide strong byte-integrity evidence under appropriate assumptions about the hash and the expected value. In a tiny exercise where the original expected bytes are also known, compare them directly. Neither check alone proves that the source was free from harmful content, that all required files were captured or that the recovered application will operate correctly.

### 7.2 Establish a trusted reference before the change

```text
Original known-good v1
      |-- read bytes -----------> expected contents
      |-- compute SHA-256 ------> expected digest
      |-- copy -----------------> retained backup v1
                                      |
Later change working file             | restore selected v1
          |                           v
          v                     separate restored file
     working file v2                  |
                                      +--> compare expected digest
                                      +--> compare expected bytes
                                      +--> inspect intended content
```

In this lesson, retain the original expected content and digest separately from the restored file. For the optional Python fixture, they are kept in the current program's memory. This is appropriate for an isolated short-lived experiment, but it is not durable or independently protected production metadata. A real design must protect and retain the expected references, version catalog and any required trust anchors under an authorized policy.

If someone can replace both the backup and its expected digest, a matching digest may simply describe the wrong data. This is the same trust distinction introduced in Lesson 06. A known-good reference requires more than a self-consistent pair of files.

### 7.3 Positive tests and negative tests

A positive test checks that a valid input is accepted. A negative test checks that an invalid or unsuitable input is rejected or explicitly classified as a failure. Both improve confidence because a test that always reports success is not a meaningful validator.

| Test case | Expected decision |
|---|---|
| Correct version restored into a fresh destination | Accept if all defined checks pass. |
| Working file changed after backup | Detect difference from the recorded earlier version. |
| Restored file intentionally altered in a disposable copy | Reject because the content differs. |
| Wrong version with matching length | Reject if digest/content differs. |
| Backup unavailable or access restricted | Record unavailable or restricted; do not bypass controls. |

A negative test is successful when the intentionally invalid case is detected. The invalid restored file itself is still a failed recovery candidate. Never confuse a passing test of the validator with an accepted corrupted file.

### 7.4 Evidence levels and the limits of testing

Use separate descriptions for the nature of the system and the nature of the evidence. A synthetic system can have an actual executed test; an illustrative output is not proof that a test ran.

| Label | Meaning | Example |
|---|---|---|
| Illustrative | Explanation or example output supplied to show a concept | A diagram of a failed SSD |
| Expected | Prediction before the activity | Restored digest should equal the original digest. |
| Synthetic | Data or environment intentionally fabricated for learning | A text file created only for the exercise |
| Simulated | A real-world failure or control is represented by a model | Same-device folders representing backup and restore roles |
| Supplied | Evidence provided for analysis, not directly collected by the learner | A fictional backup job report |
| Observed / executed | Learner directly observed a status or ran an authorized procedure | Actual comparison of two synthetic byte sequences |
| Reproduced | An independent repeat yielded the documented result | Repeating the restore with a new synthetic version |
| Restricted / unknown / pending | Required evidence is unavailable, unpermitted or not yet collected | No authorized way to check real backup status |

The actual successful synthetic test demonstrates correct restoration of particular bytes under the tested conditions. It does not show that a physical disk failure can be survived, that an encrypted backup can be unlocked, that an entire workstation can recover or that a production recovery target is satisfied. Avoid replacing these unknowns with optimistic assumptions.

### 7.5 Recovery readiness beyond a file

A production recovery plan would also consider version compatibility, configuration and secrets delivery, identity permissions, application and data consistency, dependencies, security review, validation at the application level, and approved service return. This lesson introduces these as questions, not implementation tasks.

For a model artifact, a suitable file hash can demonstrate agreement with the recorded bytes. To establish that a model is operational, a later lesson or project would need appropriate trusted loading, compatible model configuration and runtime, and functional evaluation. Do not load unfamiliar serialized artifacts simply to check usability; for this lesson use plain text only.

## 8. Operating system backup and restore awareness

### 8.1 Windows, macOS and Linux are not interchangeable

The principles in this lesson apply across platforms. Exact menus, permissions, supported features, default settings and backup scopes depend on OS release, edition, installed tools and organization policy. Do not infer that a feature is enabled merely because it exists.

| Platform or feature | Conceptual purpose | Important limitation |
|---|---|---|
| Windows File History | Retain earlier copies of covered personal files at a configured backup location | Coverage, versions and availability depend on configuration and destination. |
| Windows System Restore | Revert selected system state using restore points | Not a substitute for personal-file backups. |
| Windows Backup | Preserve supported settings and selected folders through account-based services, depending on configuration | Folder synchronization and available history are service-dependent; not a universal disk image. |
| Windows Recovery Drive | Recovery media for system restoration | Does not itself back up personal files. |
| macOS Time Machine | Versioned backup and recovery of covered data using supported storage | Scope, exclusions, retention, encryption and available restore paths depend on configuration. |
| Linux desktop backup tools | Tool-dependent capture and retrieval of selected files | There is no universal Linux backup UI, default schedule or restore mechanism. |
| Linux filesystem or volume snapshots | Tool-dependent point-in-time states | May share underlying storage and require specific privileges or dependencies. |

You need not own all three platforms. The synthetic file experiment is intentionally platform-independent in principle; optional Python requires an already available compatible interpreter. Desktop status observations, if permitted, are supplemental rather than a required installation or system administration task.

### 8.2 Safe optional observation of existing status

Only if an already available, approved status view can be inspected without initiating backup, repair, configuration changes, sign-in or access to personal contents, record a minimal observation. For example, an existing File History, Time Machine or Linux desktop backup status view might show that a feature is configured. Do not enter an account identifier, connect a new storage device, inspect backup file listings, click a backup or restore action, or change any setting. If opening the interface could itself trigger an operation, skip it. Do not request elevation.

Use neutral labels such as `status visible / restricted / unavailable`, `last reported completion known / unknown`, and `coverage known / unknown`. Do not capture screenshots or actual paths, account names, device IDs or filenames. An enabled status or recent completion time is not a verified recovery. If authorization is unclear, a paper exercise is the correct alternative.

## 9. Worked example — a fictional AI engineer's recovery plan

### 9.1 Scenario, assets and boundaries

An imaginary engineer maintains a local text dataset, its label mapping, a model manifest and a small script. The script is not executed in this example. Each item is synthetic. No model weights or external data need to be downloaded. The owner wants to recover the dataset to a consistent earlier version if it is accidentally overwritten.

| Asset | Why it matters | Recovery dependency |
|---|---|---|
| Dataset | Inputs used for experiment | Correct version, data rights and format |
| Label mapping | Gives the meaning of each label | Must correspond to dataset version |
| Model manifest | Describes an artifact and its expected integrity | Trustworthy version and digest records |
| Source script | Describes how the experiment is prepared | Compatible runtime and dependencies |
| Approved recovery information | Permits authorized recovery of protected backups | Secure independent custody; no real keys in exercise |

The working and recovery states must be associated by version. Recovering dataset version 1 with label mapping version 2 might produce incorrect results. Recovery criteria should cover the logical consistency of the selected assets, not simply file count.

### 9.2 Threat model and proposed controls

```text
                    Fictional workstation
                 +--------------------------+
                 | dataset + label map v1   |
                 | manifest + source        |
                 +-------------+------------+
                               |
                  authorized capture of v1
                               v
                 +--------------------------+
                 | retained recovery point  |
                 | version + expected digest|
                 +--------------------------+
                    (protected in real design)
                               |
                        authorized restore
                               v
                  separate validation location
```

| Failure | Proposed real-world design control | Evidence needed before a claim |
|---|---|---|
| Accidental overwrite | Retain prior versions | Restore a known earlier version and verify its contents. |
| Original device failure | Independently stored copy | Demonstrate recovery when the original device is unavailable under authorized conditions. |
| Destructive account compromise | Separate access and protected retained copies | Test applicable access and retention policies with approved procedures. |
| Missing keys | Approved recovery mechanism with separate custody | Authorized recovery readiness assessment, never disclose secrets. |
| Dataset and label mismatch | Capture and restore a consistent version set | Validate matching version IDs and appropriate application checks. |

For this lesson, the independent storage and other real-world controls remain hypothetical. We will execute only the static, single-file content-level portion using same-device synthetic folders. That limited activity helps establish the mechanics without representing a real disaster recovery test.

### 9.3 Example recovery objectives and selection

The fictional owner sets RPO = 60 minutes and RTO = 45 minutes, measured from the disruption to verified data usability. The recovery catalog lists:

| Recovery point | Evidence | Decision |
|---|---|---|
| 09:00 | Known correct dataset v1 and matching label mapping | Suitable candidate, but old |
| 10:45 | Known correct version pair | Most recent known-good candidate |
| 11:15 | Dataset changed, mapping correspondence not established | Not yet suitable |

The incident begins at 11:30. Select 10:45 rather than 11:15 merely because it is newer. Gap = 45 minutes, within the 60-minute target. Assume in the fictional timeline that the required recovery checks finish at 12:10. Duration = 40 minutes, within the 45-minute target. These outcomes meet the stated targets for the hypothetical scenario, conditional on all assumptions. They are not observed results.

### 9.4 Example finding and evidence classification

Suppose the synthetic file restores correctly, but all practice copies are on one device. A defensible conclusion is: “The selected synthetic file was restored and its expected bytes and SHA-256 digest matched in the tested environment. Independent recovery after device loss has not been demonstrated.” It would be incorrect to conclude “The workstation has a fully tested disaster recovery capability.”

Use findings to identify the missing evidence, not to justify unauthorized remediation. An example of a proposed future action is to ask the authorized owner to assess independent backup placement and a safe restoration plan. No real action is part of this lesson.

## 10. Guided practical activity — restore and verify a synthetic file

**Purpose:** Demonstrate the difference between creating a recovery copy and successfully restoring a specific earlier version. This is a lesson-level demonstration, not the later guided laboratory or final project.

**Prerequisites:** Understand file contents, byte equality, version selection and SHA-256 from the preceding sections. No programming knowledge is required. Read the entire procedure before starting.

**Resources:** An approved private workspace; a plain-text editor and file manager, or an existing Python 3 interpreter. Use only newly created synthetic files. A timer is optional. Do not install tools or access the network for this activity.

### 10.1 Admission and safety contract

- Confirm that you are allowed to use the workspace and create disposable files there. If the device is managed, comply with its policy. Do not request elevated permissions.
- Do not use a folder containing real projects or data. Avoid shared or automatically synchronized workspaces for this activity. If a suitable workspace is unavailable, use the paper alternative.
- Never restore over a real or existing file. Use a fresh destination. Do not modify any existing backup, recovery point, security control or system setting.
- If a tool requests administrator access, sign-in, recovery information, permission changes or access to real backup data, stop. Record `restricted` or `not executed` instead.
- Use the provided dummy text only. Do not insert credentials, model weights, customer data or personal information. No screenshot, raw system log or real path is required as evidence.
- Clean up only the synthetic files created by this activity, and only after confirming their identity and scope. If cleanup is uncertain, leave them in place and seek approved help.

### 10.2 Predict the results first

Use these logical roles in a freshly created practice folder. In the optional Python route, a unique temporary directory provides the same separation automatically. All three subdirectories may reside on a single device. The word `backup` describes the role in the simulation, not independent storage.

```text
new-synthetic-workspace/
├── working/
│   └── sample.txt       (created as v1, later changed to v2)
├── backup/
│   └── sample.txt       (retained v1)
└── restore/
    └── sample.txt       (initially absent, later restored v1)
```

The demonstration uses these exact byte sequences (UTF-8/ASCII with a final LF in the Python route):

```text
v1: synthetic dataset v1\n
v2: synthetic dataset v2\n
v3: synthetic dataset v3\n
```

Here `\n` denotes one newline byte, not the two characters backslash and n. Every sequence has 21 bytes. The only differing byte between versions is the version number. Before running anything, predict the following outcomes:

| Test ID | Comparison | Predicted result |
|---|---|---|
| T01 | Backup v1 versus original v1 | Same bytes and digest. |
| T02 | Working v2 versus expected v1 | Same length, different bytes and digest. |
| T03 | Restored v1 versus expected v1 | Same bytes and digest. |
| T04 | Disposable restored v3 versus expected v1 | Same length, different bytes and digest; reject. |
| T05 | Second restore versus expected v1 | Same bytes and digest after a fresh restore. |
| T06 | Retained backup versus expected v1 after all tests | Same bytes and digest; working v2 still preserved. |

A same-length mismatch is particularly useful because it demonstrates why a size check cannot establish integrity.

### 10.3 Option A — file manager and text editor

Use this route if Python is unavailable or unfamiliar. You may omit literal hash computation if no approved tool is already available, but report the hash check as pending, not passed.

1. Create a new private folder with a unique name. Confirm it contains nothing from earlier work. Create the three subfolders shown above.
2. In `working/`, create a plain-text file `sample.txt` with the single line `synthetic dataset v1`. Save it. Record the intended content in private notes. Your editor may choose its own line-ending convention or encoding; do not assume its byte count matches the Python route.
3. If a permitted built-in SHA-256 tool is available and you know how to use it within the practice folder, record the original digest before modifying the file. Do not inspect unrelated files or install a hashing tool. Use the same tool and algorithm for all comparisons.
4. Copy the new file into the empty `backup/` folder. Confirm the copied file exists. Open it only to read, without saving changes. Compare content and, if available, the SHA-256 digest with the original. Close it without writing.
5. Modify only `working/sample.txt` to read `synthetic dataset v2`. Save it. Confirm the backup still contains v1. If hashing is available, compare the changed working file against the recorded v1 digest and confirm the mismatch.
6. Copy `backup/sample.txt` into the empty `restore/` folder. Do not choose a destination containing another file with the same name. Reopen the restored file in a text editor and compare its intended content to the original v1 record. Compare digests if the expected digest was recorded. Record your observations, including any differences in encoding or metadata.
7. For the negative test, modify only the disposable restored file to contain `synthetic dataset v3`. Save it and verify that the contents differ from v1. If hashing is available, compare its digest to the trusted recorded v1 digest. Equal lengths, if observed, do not make the modified file acceptable.
8. Create a new empty `restore-retry/` folder within the same synthetic workspace. Copy the retained v1 backup into it, then verify the restored contents and, if available, digest. Do not overwrite the first restored file.
9. Confirm that the retained backup still contains v1 and the working file still contains v2. Record expected versus actual results. Note that visually comparing text alone is weaker than verifying all file bytes; invisible encoding or line-ending differences can be missed.
10. Close the files. Keep only sanitized notes. Remove the synthetic workspace only if you are certain it contains solely this exercise's artifacts and are authorized to remove it.

This route tests content-level restoration under the conditions actually executed. It does not demonstrate recovery of a real backup system or full byte integrity if the byte comparisons were not performed. A hash mismatch must be investigated rather than automatically attributed to corruption: the wrong version, line endings, encoding or file selection can also cause differences.

### 10.4 Option B — optional self-contained Python experiment

This original teaching fixture uses only the Python standard library. It creates a unique temporary directory and four empty subdirectories, writes only fixed synthetic byte strings, and removes its own temporary workspace upon normal context exit. It performs no network calls, privileged actions, backup administration or cryptographic algorithm implementation. It is an actual file-copy and integrity exercise inside a simulated backup system.

If an existing Python 3 interpreter is already authorized, create a new disposable script in the approved private practice workspace and copy the complete code below. Read each step before running it with your existing interpreter. Depending on the platform, the interpreter may be named `python`, `python3`, or `py -3`; use only the command known to refer to your authorized Python 3 installation. Do not install anything solely for this lesson. If there is no suitable interpreter, use Option A or the paper alternative.

```python
from pathlib import Path
from tempfile import TemporaryDirectory
from shutil import copyfile
from hashlib import sha256
from time import perf_counter

# Known, fixed synthetic bytes. Never substitute real data or secrets.
V1 = b"synthetic dataset v1\n"
V2 = b"synthetic dataset v2\n"
V3 = b"synthetic dataset v3\n"


def digest(path):
    return sha256(path.read_bytes()).hexdigest()


def require(condition, message):
    # Explicit exception: unlike assert, this remains active under -O.
    if not condition:
        raise RuntimeError(message)


def verify(path, expected_bytes, expected_hash):
    actual_bytes = path.read_bytes()
    actual_hash = sha256(actual_bytes).hexdigest()
    return actual_bytes == expected_bytes and actual_hash == expected_hash


# Use only a newly allocated temporary directory.
with TemporaryDirectory(prefix="module14-lesson11-") as tmp:
    root = Path(tmp)
    for name in ("working", "backup", "restore", "restore-retry"):
        (root / name).mkdir()

    working = root / "working" / "sample.txt"
    backup = root / "backup" / "sample.txt"
    restored = root / "restore" / "sample.txt"
    retried = root / "restore-retry" / "sample.txt"

    # Establish the known-good reference BEFORE changing the source.
    working.write_bytes(V1)
    expected_bytes = working.read_bytes()
    expected_hash = sha256(expected_bytes).hexdigest()
    require(expected_bytes == V1, "initial bytes differ")
    require(len(V1) == len(V2) == len(V3) == 21, "fixture size error")
    print("Version 1 bytes:", len(expected_bytes))
    print("Version 1 SHA-256:", expected_hash)

    # T01: Create and validate the retained version.
    require(not backup.exists(), "backup destination already exists")
    copyfile(working, backup)
    require(verify(backup, expected_bytes, expected_hash), "backup mismatch")
    print("T01 PASS: retained version matches")

    # T02: Change only the disposable working file.
    working.write_bytes(V2)
    require(len(working.read_bytes()) == len(expected_bytes), "size differs")
    require(digest(working) != expected_hash, "working change not detected")
    require(not verify(working, expected_bytes, expected_hash), "wrong version accepted")
    print("T02 PASS: same-length working change detected")

    # T03: Restore to a fresh destination, not over the working file.
    require(not restored.exists(), "restore destination already exists")
    start = perf_counter()
    copyfile(backup, restored)
    require(verify(restored, expected_bytes, expected_hash), "restore mismatch")
    # Reading and decoding the synthetic file checks the intended text use.
    require(restored.read_bytes().decode("utf-8") == "synthetic dataset v1\n",
            "restored text is not as expected")
    duration = perf_counter() - start
    print("T03 PASS: restored bytes, digest and text match")

    # T04: Negative case: modify ONLY the disposable restored copy.
    restored.write_bytes(V3)
    require(len(restored.read_bytes()) == len(expected_bytes), "size differs")
    require(digest(restored) != expected_hash, "altered digest not detected")
    require(not verify(restored, expected_bytes, expected_hash), "invalid restore accepted")
    print("T04 PASS: same-length altered restore rejected")

    # T05: Retry into a second fresh destination.
    require(not retried.exists(), "retry destination already exists")
    copyfile(backup, retried)
    require(verify(retried, expected_bytes, expected_hash), "retry mismatch")
    print("T05 PASS: second restore matches")

    # T06: Verify isolation and preservation of the retained version.
    require(verify(backup, expected_bytes, expected_hash), "backup changed")
    require(working.read_bytes() == V2, "working copy changed unexpectedly")
    print("T06 PASS: retained backup and working version preserved")
    print(f"Copy-plus-validation interval: {duration:.6f} s")

# The context manager cleans up the temporary synthetic files on normal exit.
```

### 10.5 Understand the code and expected output

| Code concept | Purpose |
|---|---|
| `Path` and `/` | Build paths inside the new temporary workspace. |
| `TemporaryDirectory` | Allocate a unique disposable directory and manage its cleanup. |
| `write_bytes` and `read_bytes` | Write or read exact byte sequences without text-mode newline conversion. |
| `copyfile` | Copy file content; it does not preserve all source metadata. |
| `sha256(...).hexdigest()` | Calculate the 64-character hexadecimal representation of a SHA-256 digest. |
| `require` | Stop with a clear error if a mandatory condition fails. |
| `verify` | Compare actual bytes and their digest against the earlier reference. |
| `perf_counter` | Measure elapsed time over the selected code interval, not wall-clock timestamps. |
| `decode("utf-8")` | Interpret the known synthetic bytes as the expected plain text. |

The expected output pattern is shown below. This is a prediction, not the learner's execution result. The measured interval will vary; it is not an acceptance threshold. The hash is calculated from the exact V1 byte sequence, including its final LF.

```text
Version 1 bytes: 21
Version 1 SHA-256: 8601408dca42a6d783fc374d4d0b74c3ec6ee4e5d56cbf56e579a7cee287ac65
T01 PASS: retained version matches
T02 PASS: same-length working change detected
T03 PASS: restored bytes, digest and text match
T04 PASS: same-length altered restore rejected
T05 PASS: second restore matches
T06 PASS: retained backup and working version preserved
Copy-plus-validation interval: [measured seconds] s
```

A failed `require` raises an exception and stops the fixture. Do not remove the checks or force the run to continue. Record the failure and whether it occurred before or after creating the relevant synthetic file. Temporary directory cleanup normally occurs even when an exception leaves the context, but abrupt process or system termination may prevent cleanup. Do not use a broad deletion command to address leftover files. If remnants are present, identify only the unique exercise directory and seek assistance if unsure.

The digest match and exact byte equality check the data captured by this experiment. They do not establish file permissions, ownership, timestamps, durability across power failure, an independently accessible backup device, cryptographic authenticity or full application recovery. `copyfile` is not an enterprise backup utility. The reported interval measures only the immediate copy and checks of a tiny file (including possible OS caching); it excludes incident assessment, access preparation, independent media retrieval, system restart and application restoration. It is not an RTO measurement for a real workload.

### 10.6 Paper alternative and evidence recording

If neither execution route is possible, draw the directory states before and after each operation. Predict which versions and digests should match. Treat the hash values as supplied or hypothetical; do not invent a calculated value. You can demonstrate conceptual understanding through this alternative, but record actual byte-level restoration and digest verification as pending.

For any route, keep the evidence table in private notes using no real filenames or paths beyond the provided synthetic names. Fill in the actual results after performing the steps; the placeholders below intentionally do not claim success.

| ID | Expected decision | Actual result | Evidence class | Status / limitation |
|---|---|---|---|---|
| T01 | Backup matches v1 | Record after check | Pending | Pending |
| T02 | Working v2 differs | Record after check | Pending | Pending |
| T03 | Restored v1 matches | Record after check | Pending | Pending |
| T04 | Altered v3 rejected | Record after check | Pending | Pending |
| T05 | Retry matches v1 | Record after check | Pending | Pending |
| T06 | Backup v1 and working v2 unchanged | Record after check | Pending | Pending |
| Timing | Record measured copy and validation interval, if available | Record value and unit or unavailable | Pending | Not a workload RTO |

Add the OS family, date, route used, scope authorization, selected version, expected digest if actually computed or clearly supplied, observation limitations, and cleanup status. If you did not execute the task, state that fact. Do not paste real backup logs or screenshots into your learning journal or chat.

## 11. Independent practice

Attempt these exercises without copying the guided results. Use paper first and explain your assumptions. Only Exercise 4 involves optional synthetic execution.

### Exercise 1 — Design for independent failure domains

A fictional workstation has a working dataset on SSD A, a second folder on SSD A and a continuously connected SSD B in the same room. The same ordinary account can modify all copies.

1. For accidental overwrite of the working file, failure of SSD A, theft of the whole workstation, and destructive account compromise, identify which copy could remain available under stated assumptions.
2. Explain why separate folders are not separate physical failure domains.
3. Draw a proposed independent backup design, including version retention, access separation and protected recovery credentials. Do not buy, connect or configure any actual storage.
4. Identify at least two residual risks and the evidence needed to verify the design.

**Self-check:** SSD A failure can affect both folders on A. SSD B may survive that specific failure, but shared physical exposure and account authority can still affect it. A design must state the failure scenario, not merely count copies.

### Exercise 2 — Calculate RPO and RTO independently

A fictional experiment has a 45-minute RPO and a 75-minute RTO measured from disruption to verified availability. Its last known-good recovery point is 14:20, a newer 14:50 copy has an unresolved consistency issue, and the disruption begins at 15:05. Recovery assessment takes 12 minutes, preparation takes 18 minutes, restoration takes 35 minutes and verification takes 14 minutes, all sequentially.

1. Select the latest recovery point supported by the evidence.
2. Calculate the recovery-point gap in minutes and determine whether the RPO is met.
3. Calculate total recovery duration and determine whether the RTO is met.
4. Explain why the 14:50 copy cannot be assumed suitable.
5. Suggest a conceptual change that might improve each objective, distinguishing the proposal from verified improvement.

**Self-check:** The known-good 14:20 point has a 45-minute gap, exactly meeting the RPO. Total duration is `12 + 18 + 35 + 14 = 79 minutes`, four minutes beyond the RTO. The newer copy might eventually be validated, but the supplied evidence is insufficient at present.

### Exercise 3 — Choose the right mechanism

Classify each situation: restoring a previous personal document version; tolerating a supported single drive failure; undoing a recent driver change; maintaining files across two devices; recovering an earlier dataset after logical corruption. Identify one suitable mechanism or combination and one limitation for each.

**Self-check:** Versioned file backup supports personal document and dataset recovery; suitable redundant storage can tolerate specified drive failures; system restore may address selected system changes; synchronization aligns device data but requires separate recovery guarantees. Each answer must specify the scope and risk it addresses. Do not perform the real recovery operation.

### Exercise 4 — Independent restore experiment

Use a new synthetic scenario, such as a fictional model manifest containing `model-version=demo-one` followed by a newline. Establish a trustworthy expected content/digest record before capturing the backup. Then perform an authorized static copy, change only the synthetic working version, restore into a fresh empty location, verify the selected version and intentionally modify only the disposable restored copy. Reuse the safety rules from Section 10, not the original answers or workspace.

Choose a second version of the same byte length where possible, explain why size equality is insufficient, and perform a fresh retry using the retained backup. Use the file-manager route or adapt the fixed byte strings in the optional fixture with mentor support; update the fixed expected byte count and expected text checks consistently before running it. Do not change paths to real files or disable validation. If execution is unavailable, use the paper alternative and explicitly leave practical evidence pending.

**Deliverable:** A predicted-versus-actual test table, a version timeline, a statement of the tested recovery scope, and a proposed independent-storage plan with at least two residual risks. Explain the result without referring to the guided solution. This is preparation for the later integrated lab; it is not a substitute for that lab or project.

## 12. Engineering applications, misconceptions and mastery verification

### 12.1 Applications across the curriculum

| Discipline or application | Why recovery reasoning matters |
|---|---|
| Software engineering | Preserve source, configuration and release records; restore compatible artifacts, not just individual bytes. |
| Data engineering | Retain appropriate dataset versions and metadata; validate completeness and consistency after restoration. |
| DevOps and SRE | Define recovery objectives, failure isolation and tested recovery procedures as part of service reliability. |
| MLOps | Recover versioned models, training configuration, metrics and registry information under approved access. |
| Generative AI engineering | Recover authorized retrieval corpora, index metadata, evaluation datasets and application configuration while respecting data rights. |
| AI infrastructure | Protect essential workload state and determine what can be safely reconstructed instead of retained. |

These are future applications of today's principles. Do not configure cloud storage, repositories, database replication or AI infrastructure in this lesson. A later design must consider applicable data retention, privacy, intellectual property, reproducibility, security and cost requirements.

### 12.2 Common misconceptions and corrections

| Misconception | Correction |
|---|---|
| “I saved the file, so it is safe.” | Persistence does not protect against every physical or logical failure. |
| “A backup folder is on the same disk, but the files are separate.” | Logical separation can help recover an edit, but both copies share disk failure. |
| “My synchronized folder is always a backup.” | Synchronization may propagate changes; version retention, independence and tested recovery determine the actual capability. |
| “RAID is a backup.” | Redundant RAID can tolerate some hardware failures, but does not automatically retain previous states. |
| “A snapshot always survives loss of the original disk.” | Some snapshots depend on underlying storage; verify the implementation. |
| “System Restore recovers all personal files.” | System Restore has a specific system-state scope; other recovery products may differ. |
| “The newest backup is always best.” | A newer backup can contain damaged or inconsistent data. Select a supported known-good state. |
| “An encrypted backup cannot be destroyed.” | Encryption primarily protects confidentiality; independent storage, retention and access controls address other risks. |
| “The backup job passed, so recovery is verified.” | Restore and validate the intended scope before claiming recoverability. |
| “Same size means identical content.” | Distinct byte sequences can have equal lengths. |
| “A hash proves who produced a backup.” | A digest comparison requires a trusted reference; authenticity is a separate trust question. |
| “The script restored a file in a fraction of a second, so my RTO is excellent.” | The test measured a tiny same-device operation, not workload recovery. |

### 12.3 Safe evidence-based troubleshooting

When a synthetic restore does not match expectations, use a systematic process rather than guessing the cause.

1. Stop the current activity; do not overwrite any additional file or change permissions.
2. Confirm that the paths refer exclusively to the newly created synthetic workspace.
3. Check the selected version and reference recorded before the change.
4. Confirm the algorithm, expected encoding, file size and intended byte sequence.
5. Identify whether the observed issue is missing data, denied access, inconsistent version or a content mismatch.
6. State hypotheses separately from evidence. For example, a hash mismatch could reflect a wrong version rather than damage in storage.
7. If safe, repeat the comparison on the disposable synthetic copies without changing the expected reference. Use a fresh destination for any retry.
8. Record the actual result and unresolved limitations. If access is restricted or the scope is uncertain, stop and seek authorized support.

In a real incident, do not independently apply this lesson as a remediation runbook. Stop the exercise and follow the device or organization's incident and recovery process. Restoring blindly can destroy evidence, reintroduce corrupted data or overwrite needed files.

### 12.4 Knowledge assessment — 15 questions

Answer without looking at the explanations. Use complete reasoning, not memorized phrases.

1. Why is persistence not sufficient to establish recoverability?
2. Distinguish a backup, a restore and broader recovery.
3. Compare full, incremental and differential backups. What does an incremental restore depend on in the simplified chain?
4. How can a file synchronization service propagate accidental deletion? What additional evidence would support its recovery capability?
5. Why does a mirrored RAID volume not automatically provide an earlier file version?
6. What is a snapshot, and why does its storage dependency matter?
7. What is the usual scope of Windows System Restore, and why is it not a personal-file backup?
8. Explain why offline protection, immutability and encryption are not identical controls.
9. If a failure occurs at 11:30 and the last suitable recovery point is 09:00, calculate the gap. Does it satisfy a one-hour RPO?
10. A disruption begins at 11:30. Copying finishes at 12:20, but the recovered service is not verified until 12:35. Under a 60-minute disruption-to-verified-service RTO, what is the result?
11. Why can a newer backup be less suitable than an older one?
12. Why does the expected digest need to be established before the synthetic working file is changed?
13. What does a passing same-length negative test demonstrate? What does it not demonstrate?
14. Explain why an encrypted backup may be inaccessible to its authorized owner and describe the conceptual mitigation without disclosing a real key.
15. A learner cannot access a backup status screen without elevation. What should they do, and how should the limitation be documented?

#### Answer explanations

1. Persistent storage retains data under normal conditions, but hardware failure, deletion, corruption and access loss can prevent later retrieval. Recoverability depends on suitable preserved state and a usable, verified restoration path.
2. A backup is a retained recovery representation. Restore reconstructs a selected state from it. Recovery is broader and can require dependencies, validation and a return to acceptable use.
3. Full captures the selected whole state; incremental captures changes from the previous point in the simplified chain; differential captures changes from the latest full. A conventional incremental restoration needs the base and required subsequent increments. Product implementations can differ.
4. Synchronization can replicate changes, including deletions. Retained recoverable versions, known retention and access policies, sufficient failure isolation and successful restore tests are needed for an appropriate recovery claim.
5. The mirror normally reflects current writes, including erroneous ones. It provides redundancy against some device failures, not historical version retention by itself.
6. A snapshot represents a selected point-in-time state. Some rely on the original storage or shared metadata, so they may fail with that resource. Independently protected copies need separate evidence.
7. Windows System Restore generally addresses selected system files, settings, registry and installed programs. It is not intended to recover missing personal files; other named Windows recovery mechanisms may have a different scope.
8. Offline protection limits ordinary online access; immutability restricts alteration/deletion within a defined policy; encryption protects confidentiality. They complement one another, and none alone establishes correct, accessible recovery.
9. The gap is 150 minutes (2 hours 30 minutes), exceeding 60 minutes by 90 minutes. This misses the stated recovery-point target, but does not establish how many bytes or how much actual work were lost.
10. The interval is 65 minutes from 11:30 to 12:35, so the target is missed by five minutes. The copy-finish timestamp is not the end of verified recovery.
11. A newer capture may contain corrupted or inconsistent data. Evidence of the selected known-good version matters more than recency alone.
12. The reference identifies the desired earlier state. Recomputing the expected digest from the changed or restored file could make a wrong version appear acceptable. The reference must remain trustworthy.
13. It demonstrates that the particular validation process distinguishes the intentionally different synthetic bytes even when length is unchanged. It does not show universal detection, independent device recovery, full backup functionality or malware-free data.
14. The owner may lose the credential, key or authorized recovery mechanism. A real design needs secure, separately accessible, approved recovery arrangements and testing. Do not retrieve, share or expose actual keys in this activity.
15. Stop and mark the observation restricted or unknown. Use the paper/synthetic alternative. Do not elevate or bypass access restrictions. A restricted observation is not evidence that backups are enabled, disabled or effective.

### 12.5 Mastery checkpoints

You should be able to complete these independently:

- [ ] Explain the distinction between backup, restoration and recovery, including scope and dependencies.
- [ ] Correctly compare synchronization, RAID, snapshots, restore points and backups in at least five fictional cases.
- [ ] Draw a failure-domain diagram and explain why a same-device copy cannot establish resilience to device failure.
- [ ] Explain version retention, last-known-good selection, offline/immutable protection and encrypted backup recovery-key custody.
- [ ] Calculate recovery-point gaps, recovery duration and illustrative storage/transfer estimates with correct units and assumptions.
- [ ] Restore a fresh synthetic version into a new location and demonstrate content/digest agreement and intentional mismatch detection, or explicitly mark unexecuted practical criteria pending.
- [ ] Explain the trust requirements of a reference digest, limitations of same-length comparisons, and why synthetic copy time is not a production RTO.
- [ ] Preserve all authorization and safety constraints and accurately classify expected, simulated, observed, reproduced, restricted and pending evidence.

Suggested formative target: correctly explain at least 13 of the 15 answers, satisfy the applicable checkpoints, and correctly explain every safety-critical distinction. Questions 5, 6, 7, 8, 11, 12, 13, 14 and 15 require correct reasoning. This is a teaching threshold, not an industry certification or the later module project's rubric. Missing mandatory practical execution means practical mastery remains pending; a correct paper answer alone cannot establish that a restore was executed. If a checkpoint fails, revisit the relevant section and repeat with new synthetic inputs rather than memorizing outputs.

### 12.6 Learning notes

In your private `learning-notes.md`, record the lesson filename, date, recovery-point timeline, one failure-domain diagram, your independent RPO and RTO calculations, actual synthetic evidence if executed, one limitation and one remaining question. Add a concise statement of what you have demonstrated and what you have not demonstrated. Use synthetic identifiers only and keep real backup configuration, device identifiers, personal paths, credentials and diagnostic data out of the learning journal.

## 13. Summary and next lesson

A backup is a means to recover a selected state, not a guarantee that data survives every failure. Synchronization and redundancy can support availability but do not necessarily preserve prior versions. Snapshots and restore points have mechanism-specific scopes and dependencies. A useful backup design combines appropriate capture and version retention, suitable failure isolation, authorized access, protection of confidential data and a reliable means to restore it.

RPO concerns the required recoverable point in time; RTO concerns the acceptable recovery duration within a defined measurement boundary. Both require explicit objectives and evidence. A successful copy is not equivalent to verified restoration. Select a known-good version, restore to an approved separate destination, compare against a trustworthy reference, check intended usability and record the result and limitations.

The lesson's synthetic activity demonstrates a narrow content-level recovery workflow. Same-device folders do not establish survival of a real disk failure. No claim of workstation recovery, backup-system effectiveness or production recovery performance follows from this exercise alone.

The next lesson is `12-personal-data-redaction-and-safe-sharing-of-logs.md`. It extends the evidence-integrity and confidentiality principles used here by explaining how to retain useful diagnostic information without exposing credentials or personal data. Do not collect or share real logs in preparation.

Complete the applicable mastery checks before advancing, and begin the next file only on explicit instruction.
