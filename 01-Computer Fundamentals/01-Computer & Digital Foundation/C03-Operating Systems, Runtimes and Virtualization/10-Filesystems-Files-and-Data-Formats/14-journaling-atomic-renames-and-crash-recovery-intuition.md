# 14 — Journaling, Atomic Renames, and Crash Recovery Intuition

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C03-Operating Systems, Runtimes and Virtualization/`  
**Module:** `10-Filesystems-Files-and-Data-Formats/`  
**Lesson:** 14 — Journaling, Atomic Renames, and Crash Recovery Intuition

## 1. Introduction and purpose

Imagine a machine learning service has a working configuration file. A new version is ready, but while the application writes it, the system unexpectedly stops. Can the service restart with the old configuration? Will the new configuration be available? Could the filesystem be structurally consistent while the configuration is unusable? These are different questions.

A filesystem organizes bytes, names and metadata. A seemingly simple change, such as creating a file, may require several internal updates. If an interruption occurs between those updates, the filesystem needs a way to recover a coherent state. **Journaling** is one approach: it records sufficient information about changes and their transaction status to support recovery. **Atomic rename** is a distinct namespace mechanism that can help publish a complete file version in place of another version. Neither mechanism alone proves that all application information is durable, correct or recoverable.

This lesson connects the filesystem object model from Lessons 04–07 with the buffered-I/O and persistence model from Lesson 13. It builds the reasoning needed later for reliable configuration changes, data manifests, model checkpoint publication and service recovery. It is conceptual, not an instruction to perform low-level filesystem administration or simulate a real crash.

## 2. Prerequisites, learning objectives and study method

### 2.1 Prerequisites

| Earlier material | Recall before continuing |
|---|---|
| Module 06 — Storage Devices and Data Persistence | Volatile caches, persistence, storage failures, backups and device boundaries. |
| Module 08 — Operating Systems | Processes, concurrent operations and atomicity intuition. |
| [Lesson 04](04-filesystem-metadata-timestamps-and-file-identifiers.md) | Metadata, directory entries, file identity and logical size. |
| [Lesson 05](05-mount-points-drive-letters-and-filesystem-types.md) | Filesystem boundaries, ext4, XFS, Btrfs and APFS. |
| [Lesson 06](06-inodes-hard-links-and-symbolic-links-intuition.md) | Names versus objects; object lifetime and open references. |
| [Lesson 07](07-file-descriptors-handles-and-open-read-write-close.md) | File access modes, short writes, close and open file descriptions. |
| [Lesson 08](08-file-permissions-ownership-and-access-control.md) | Directory permissions and least privilege. |
| [Lesson 10](10-csv-json-yaml-and-plain-text-format-awareness.md) | Syntax, structural checks and application-level invariants. |
| [Lesson 13](13-buffered-io-os-page-cache-and-flush-fsync-intuition.md) | Buffered writes, dirty pages, visibility, file synchronization and directory persistence. |

**Entry diagnostic (closed notes):** (1) Are a filename and an inode number the same thing? (2) Can two names refer to one object? (3) Can a successful write leave data in volatile memory? (4) Does file synchronization always establish the durability of a newly created directory entry? (5) Can two individually valid JSON files disagree about an application version? (6) Does a second copy on the same device protect against loss of that device?

**Key:** (1) No. (2) Yes, through hard links under supported conditions. (3) Yes. (4) No. (5) Yes. (6) No. Revisit the relevant earlier lesson if any answer or explanation is uncertain.

### 2.2 Learning outcomes

By the end of this lesson, independently:

- Explain why incomplete internal updates can violate filesystem invariants, and draw a simplified metadata transaction and its recovery path.
- Distinguish metadata journaling, data journaling and copy-on-write approaches at the appropriate conceptual depth.
- Explain the limits of ext4 journal modes and the relevance of device ordering, configuration and the failure model.
- Distinguish atomicity, consistency, visibility, durability, integrity and recoverability.
- Trace a supported same-filesystem atomic replacement using object identities, namespace entries and existing open references.
- Explain cross-filesystem rename failure and why copy/delete is not equivalent to atomic replacement.
- Draw the ordered temporary-file, checked-write, flush, file-sync, close, rename and directory-sync pattern, explaining its assumptions and error boundaries.
- Interpret all five required interruption points without asserting unsupported post-crash outcomes.
- Explain why filesystem recovery cannot guarantee application-level consistency, and identify a multi-file invariant.
- Complete a paper recovery worksheet and demonstrate appropriate safety and evidence classification.

### 2.3 Depth and evidence

Use **M** for independent mastery, **A** for awareness and **D (depth)** for deferred implementation. Core reasoning about journal phases, names and identities, failure assumptions, and the interruption table is M. Journal mode details, platform-specific replacement interfaces and copy-on-write internals are A. Filesystem implementation and recovery tooling are deferred.

Use **S** for supplied scenarios, **C** for calculations, **D** for documented behavior, **O** for actual learner observations, **I** for inference, **U** for unavailable or unknown evidence, and **V** for author verification. V is never a learner observation. A paper prediction is not evidence of an observed recovery after a crash.

Study the definitions, trace the diagrams, solve the original five-stage scenario, complete the paper lab and independent exercises, and review mistakes. Use [README.md](README.md) for the module-wide safety contract and [learning-notes.md](learning-notes.md) to record your reasoning and mastery evidence.

## 3. Filesystem consistency and interrupted operations

### 3.1 What must remain consistent?

An invariant is a condition that must hold for a representation to be considered valid within its defined model. For a simplified local filesystem, possible invariants include:

- A live directory entry refers to a valid allocated filesystem object.
- Allocation bookkeeping agrees with the ownership of the storage regions being tracked.
- An object's metadata correctly describes its logical structure under the filesystem's rules.

Actual filesystems allow more complicated states: shared extents, delayed allocation, orphaned open files, snapshots and internal recovery records. Do not apply the simplified invariants as universal on-disk rules. The implementation defines which intermediate and final states are legitimate.

A directory entry is metadata, not a copy of the file payload. Creating a new file might require allocation bookkeeping, initializing its object metadata and linking a directory name to it. Even on an SSD, those changes need not constitute one physically indivisible write. Ordering and recoverability therefore matter.

### 3.2 A simple inconsistent-state model (S)

Assume a tiny teaching filesystem with one initially unused object slot (ID 42) and no live name `a`. The model tracks two facts: whether object 42 is allocated and whether directory entry `a` points to it. Assume no other names, references or recovery records.

```text
Before:                      Intended after-state:
allocation: 42 = free        allocation: 42 = allocated and initialized
namespace:  a = absent       namespace:  a -> 42
```

Suppose an implementation writes the namespace change before the allocation/initialization change and stops before the second update. The name could point to an invalid object. If allocation is written first but the name is not, a simple implementation without suitable recovery bookkeeping could leave an unreachable allocated object. These are hypothetical on-disk states, not predictions of a real ext4 or XFS operation.

| Allocation state | Name `a` | Interpretation in this simplified model |
|---|---|---|
| Free | Absent | Valid original state. |
| Initialized and allocated | Points to 42 | Valid intended final state. |
| Free | Points to 42 | Invalid reference. |
| Allocated | Absent | Potential unreachable allocation; recovery bookkeeping would be required to interpret it. |

A filesystem consistency mechanism aims to prevent or recover from inappropriate partial states. This does not require every underlying storage write to be physically atomic, provided the implementation's transaction and ordering guarantees hold within its failure model.

### 3.3 Failure models and boundaries

A **failure model** describes the kinds of interruption or damage considered. This lesson's main paper examples assume a local filesystem, previously durable old version, a storage stack honoring requested ordering and persistence guarantees, and sudden loss of volatile state. They do not assume malicious modification, permanent loss of a storage device, arbitrary physical corruption or a faulty device pretending to complete writes.

| Failure | Important distinction |
|---|---|
| Application process terminates | Private process buffers may disappear; kernel state may remain. |
| OS/system crash or power interruption | Volatile kernel or device state may be lost; recovery depends on what persisted. |
| Storage device permanently fails | Journal and file data may be lost together; independent recovery copies matter. |
| Application logic error | Filesystem structures may be valid while the stored values are incorrect. |

A process stopping is not equivalent to a whole-system crash. A clean restart is not an experiment demonstrating power-loss durability. Never deliberately trigger any of these failures as part of this module.

## 4. Journaling and recovery mechanisms

### 4.1 What a journal does

A filesystem journal is a designated recording mechanism for changes needed to support recoverable filesystem updates. A transaction groups related changes under implementation-defined rules. A journal may describe new metadata blocks, operations or other recovery information rather than recording a human-readable narrative.

In a simplified write-ahead model, recovery information is made durable before applying the corresponding updates to their normal storage locations. A valid commit indicates that the relevant transaction is complete according to the journal protocol. Later, the implementation can write those changes to their normal locations and eventually reclaim journal space. This process has ordering, completeness and device-persistence requirements; simply writing the word `commit` into a file does not implement it.

**Required conceptual diagram (S):**

```text
Simplified metadata journal transaction
prepare change record -> make journal transaction complete/committed
                              | if interrupted before valid commit: not committed
                              v
                   write home-location metadata later
                              | if interrupted after commit: recovery may replay
                              v
                      consistent committed metadata state
```

Read the vertical arrows as phases, not as a program to run. Here, home-location metadata means the normal storage locations for metadata, rather than a user's home directory.

### 4.2 Trace the phases

1. **Prepare:** gather the recovery information needed for the related changes. For the model in Section 3, record enough information to establish the intended allocated object and name.
2. **Establish valid commitment:** persist the necessary journal records and commitment information using the implementation's required ordering and validation protocol.
3. **Apply:** write committed changes to their normal locations. This may happen after the operation's journal commitment.
4. **Reclaim:** when the transaction is no longer needed for recovery, its journal resources can be reused according to implementation rules.

Recovery after interruption consults valid journal information. In this simplified redo-style model, an incomplete transaction is not replayed as committed. A valid committed transaction whose home-location changes are incomplete may be replayed to finish restoring the intended metadata state. Real systems differ in transaction formats, checkpointing, validation and recovery algorithms. The model does not say that all partial writes outside the journal are automatically undone.

### 4.3 Worked journal-state ledger (S/C)

Suppose transaction T1 creates the name `a` and initializes object 42. T2 is a later transaction changing unrelated metadata. The paper model assumes durable transaction records, valid commit markers and replay of committed transactions in order; no subsequent conflicting writes occur.

| Transaction | Complete valid journal record | Valid durable commit | Home changes complete | Paper recovery decision |
|---|---|---|---|---|
| T1 | Yes | Yes | No | T1 is eligible for replay. |
| T2 | Partial | No | No | Do not treat T2 as committed. |

Reasoning: T1's normal-location updates are incomplete, but the valid durable journal contains the information for recovery. T2 does not have a valid durable commit. The intended committed outcome includes T1, not an assertion that every byte involved in T2 is absent from storage. The model establishes what recovery may treat as committed, not which individual physical bytes happened to persist.

If neither transaction has a valid commit, the model provides no committed transaction to replay. If both have valid commits and their home changes are incomplete, both are eligible for replay in the stated order. The actual filesystem determines which records must be replayed and which are already checkpointed.

### 4.4 Metadata journaling versus data journaling

| Approach | Foundational meaning | Limitation |
|---|---|---|
| Metadata journaling | Records filesystem metadata changes in a journal. | User file payload is not necessarily journaled. |
| Data journaling | Includes applicable file data as well as metadata in journal transactions. | Extra I/O and ordering costs; not every application write is immediately committed or durable. |
| Ordered metadata journaling | Orders relevant data writeout before related metadata commit under its documented mode. | Ordering is not a promise that every unsynchronized application change survived. |

For ext4, `data=ordered` is a common/default configuration, with metadata journaled and relevant data written before the associated metadata transaction commits. In `data=journal`, file data also passes through the journal. The mode called `data=writeback` provides weaker ordering between data and metadata. These are awareness-level names, not settings to change. The particular filesystem configuration, writeback policies, synchronization requests and storage behavior affect recovery guarantees.

Even data journaling cannot know that an application expects two separate files to contain the same version number. It cannot protect against every device failure, nor can it replace independent backups.

### 4.5 Alternative approaches (A)

XFS uses metadata logging to support recoverable filesystem updates. Its log mechanisms are not identical to ext4's journal format. Btrfs uses copy-on-write structures and has additional recovery/logging mechanisms. APFS uses copy-on-write metadata techniques. Each filesystem defines its own update and recovery protocol.

**Copy-on-write intuition:** rather than immediately overwriting a live structure in place, construct a modified structure elsewhere and publish a new reference when the required changes are ready. In a simplified model:

```text
Previously published root -> old metadata structure
                                  |
Prepare separate replacement      |     new metadata structure
                                  |              ^
                                  |              |
Publish new root only at the appropriate commit boundary
```

Real copy-on-write filesystems still need correct publication, write ordering and storage durability. They can have implementation-specific logs, checksums, exceptions and recovery paths. A snapshot can retain a prior logical state where supported, but a snapshot on the same failing storage is not necessarily an independent backup. Do not infer that copy-on-write guarantees arbitrary multi-file application transactions or prevents all loss.

### 4.6 What crash recovery does and does not establish

Filesystem recovery can help restore internally valid structures so that normal file operations are possible again. It may replay committed journal records or select a valid committed representation using other mechanisms. It cannot generally infer which unsynchronized application writes the user intended to keep, determine whether a configuration is semantically correct, or restore a destroyed storage device from its own inaccessible journal.

A readable file after recovery is not automatically a correct file. Verify expected names, bytes, format, version and relevant application invariants. The next lesson develops integrity and backup verification explicitly.

## 5. Separate the guarantees

| Concept | Question it answers | Example | Does not independently prove |
|---|---|---|---|
| Atomicity | Is a specified operation indivisible to observers within its documented scope? | Replacement of an existing destination name under supported Linux rename semantics. | Post-crash persistence or multi-file atomicity. |
| Consistency | Does a state satisfy the relevant invariants? | A valid directory entry points to a valid object. | Correct application values or freshness. |
| Visibility | Can a subsequent access observe a change? | A new reader opens the newly published file. | Data survived loss of volatile memory. |
| Durability | Does a completed change survive the specified failure model? | Checked required synchronization on a compliant local storage stack. | Survival of all failures, authenticity or independent backup. |
| Integrity | Do data match an expected representation or property? | Byte comparison with a trusted reference; later, SHA-256 verification. | Freshness, business correctness or availability of a recovery copy. |
| Recoverability | Can an acceptable state be obtained following a failure? | Verified restore from a separate recovery copy. | That no data were lost or that recovery is instantaneous. |

The same operation can satisfy one property and fail another. For example, a new name can become visible atomically even though the namespace change has not been synchronized for crash durability. A previously durable file can contain an incorrect total. A correctly restored older version can be recoverable but not current.

When an engineer says an update is safe, ask: safe against which failure, for which object or name, and according to which observable property? Avoid treating the word atomic as a general synonym for safe or durable.

## 6. Atomic rename and namespace publication

### 6.1 Rename versus rewriting bytes

Recall that directory entries associate names with filesystem objects. In a supported local Linux filesystem, renaming a regular file to replace an existing regular-file destination can change that association atomically with respect to lookups of the destination. Another observer looking up the destination is not required to pass through a missing-destination state solely due to this replacement. This does not mean the two pathnames change as a globally observable multi-object transaction; implementation and interface details can allow a window in which both names refer to the moved object.

In contrast, opening an existing file with a truncating mode and then writing new content can expose empty or partially rewritten content to another reader. It also destroys the old version as a readily accessible file state. A separate completed replacement file avoids that particular in-place editing problem.

### 6.2 Name-to-object trace (S)

Consider ordinary regular files in the same directory of a supported local filesystem. Assume no concurrent writers, no links other than those shown, authorized operations, and a successful replacement. Object IDs are illustrative, scoped to this filesystem and lifetime.

```text
Before replacement
  current.txt  -> object 42 -> old bytes
  temp-version -> object 77 -> new bytes
  Reader A's existing open reference -> object 42

After successful namespace replacement
  current.txt  -> object 77 -> new bytes
  temp-version -> absent
  Reader A's existing open reference -> object 42
  Reader B's later successful open of current.txt -> object 77
```

The old object's name has been replaced, not its entire contents rewritten into the new object. Under the Unix-like lifetime model from Lesson 06, Reader A's existing open reference can retain access to object 42 until the relevant final reference is closed. If the object has other hard links, those links also keep their existing association. If no link or open reference remains, the old object can become eligible for reclamation under the filesystem's rules. Keeping a reader open is not an archival strategy.

An observer opening `current.txt` before the replacement can obtain the old object. A successful open after the replacement obtains the new object under these assumptions. No claim is made about concurrent in-place modifications, stale application caches or network filesystem client caches.

### 6.3 Cross-filesystem boundaries

A rename that stays within one supported filesystem may be a namespace operation. On Linux, the rename system call fails with `EXDEV` when the source and destination are on different mounted filesystems; this can also apply to separate mount points even where the underlying filesystem is the same. A high-level file manager or move utility may instead copy the bytes to the destination and then remove the source. That sequence can expose a partial destination, duplicate copies or other intermediate states if interrupted. The tool may implement its own staging strategy, but a generic move must not be assumed atomic.

| Operation | Possible behavior | Appropriate inference |
|---|---|---|
| Supported same-filesystem rename replacement | Change namespace mapping | Destination lookup atomicity within documented scope. |
| Cross-filesystem rename on Linux | Error such as `EXDEV` | No successful replacement guarantee. |
| Higher-level move across filesystems | May copy then remove source | Not inherently an atomic rename. |
| Windows replacement | Platform-specific interface, access/share and volume requirements | Verify that platform's contract; do not transfer the Linux guarantee by analogy. |

Permissions still matter. Rename can fail due to access rights, invalid object types, existing destination conditions, unavailable storage or other errors. An error must be handled according to the applicable interface and environment. On some remote filesystems, even an error may not establish that a server did nothing. This lesson does not implement retries or recovery for remote storage.

### 6.4 Platform qualification (A)

Windows exposes file replacement and move interfaces with their own sharing, access, metadata preservation and error semantics. A handle held by another process can affect whether a replacement is allowed. macOS has its own filesystem and platform interfaces. Network filesystems may add server persistence and client caching considerations. The paper examples intentionally use the local POSIX-style model with explicitly supported semantics; a successful API call on a different platform requires interpretation according to that platform's guarantees.

## 7. A reliable single-file publication pattern — paper only

### 7.1 Assumptions

The following is an architecture reasoning exercise, not executable instructions. Assume:

- One already durable old version and a single new version of a regular file.
- A trusted, stable target directory on a supported local POSIX-style filesystem, with appropriate rename and directory-sync semantics.
- A unique exclusively created temporary file in that same directory; no concurrent writers, hostile path changes or unexpected links.
- Correct permissions, sufficient resources, no short-write or synchronization error ignored, and a compliant storage stack honoring the requested guarantees.
- A failure model of interruption with possible loss of volatile state, not permanent media destruction or arbitrary corruption.

### 7.2 Ordered stages

```text
Old version remains at final name
           |
Create unique temporary file exclusively in same directory
           |
Write complete new bytes; check write results
           |
Flush user-space buffer; check result
           |
Synchronize temporary file; check result
           |
Close stream/reference; handle relevant errors
           |
Validate intended new version and publish via supported atomic rename
           |
Synchronize containing directory where supported; check result
           |
Verify application content and retain independent recovery copy
```

**Why create a separate file?** The old destination is not truncated while the new bytes are being assembled. Exclusive creation reduces accidental collision with an existing temporary name. The same directory keeps source and destination within the intended namespace and simplifies the directory-sync scope.

**Why check writes and flush?** The application may buffer data or encounter incomplete writes. A file synchronization request must concern the data that actually reached the operating system; unflushed private buffers are not automatically synchronized by the kernel. The new bytes must also satisfy the intended application contract. A later successful synchronization cannot transform wrong data into correct data.

**Why synchronize the temporary file?** Under supported file-sync semantics, this requests persistence of file data and relevant metadata before publication. It does not universally establish persistence of the directory entry naming the temporary file. The subsequent close is important for resource and error handling; close alone is not a durability guarantee.

**Why rename after file sync?** Publishing an incomplete file could make a malformed new version visible. Atomic replacement of the name helps prevent readers from opening a partly assembled replacement when the writer's protocol is followed. It is a namespace guarantee, not a file-content validation guarantee.

**Why synchronize the directory?** A file's synchronized payload and the persistent directory mapping are distinct. Under applicable Linux/local filesystem semantics, synchronization of the containing directory can be necessary for durability of a creation or replacement name. Cross-directory operations can need synchronization of both affected directories, with appropriate ordering and platform-specific validation. No cross-directory publication is performed here.

**Why retain a backup?** Even after checked synchronization, a device can fail permanently, the new configuration may be logically wrong, or an application may need to return to an earlier compatible version. A publication pattern is not a backup policy.

### 7.3 Error boundaries

| Stage where an error is detected | Safe reasoning in this lesson |
|---|---|
| Temporary creation or write | Do not publish incomplete or unverified content; report the failure. |
| Library flush or file sync | Do not assert new bytes are durable; stop the planned publication. |
| Close reports a relevant error | Do not assume success; handle according to documented API and preserve evidence. |
| Rename fails or result is uncertain | Do not blindly claim old or new namespace state; use appropriate documented inspection and recovery policy. |
| Directory sync fails after successful rename | The new name may be visible; do not assert durable publication or assume the old name is automatically restored. |
| Semantic check fails | Do not mark application version correct merely because bytes are persistent. |

Cleanup and rollback are themselves state changes. A real implementation needs an explicit plan and authorization to avoid removing uncertain or still-needed data. Do not remove temporary names, retry replacement, synchronize directories or manipulate a journal for this lesson.

## 8. Required interruption timeline and worked examples

### 8.1 Original five-stage model (S)

| S — teaching interruption point | Safe inference (assuming previously durable old file, same-fs rename) |
|---|---|
| Before temporary write | Old version expected intact under assumed failure model |
| During temporary write, before rename | Old version expected intact; temp may be incomplete or absent |
| After temp sync, before rename | Old name unchanged; temp's namespace may not be durable unless synchronized |
| After rename, before directory sync | Live namespace may show new file; no blanket assertion of post-crash namespace |
| After successful required file + directory sync | Expected new version durable under stated supported semantics; still require recovery verification and backups |

The table is conditional on the assumptions in Section 7, especially the previously durable old file and the supported local filesystem. It provides safe inferences, not a universal enumeration of all recovery outcomes. An application process exit alone is not the same interruption as a full loss of volatile kernel/device state.

### 8.2 Trace each interruption point

**Point 1 — before temporary write:** the old version has already been declared durable. No planned replacement has happened. The old destination is expected intact under the model. The existence and persistence of a newly created but unwritten temporary name, if any, are separate matters.

**Point 2 — during temporary write:** the destination still names the old object. The temporary file could contain partial data or not survive at all. Even if all its bytes happened to reach storage, the protocol has not established completion. Do not treat an apparently readable temporary version as a committed replacement.

**Point 3 — after temporary file sync, before rename:** the new file's synchronized contents are expected persistent under the assumptions, but the destination still names the old version. If the temporary directory entry was never made durable, the temporary file might not be accessible under that name after recovery. File sync is not necessarily namespace sync.

**Point 4 — after rename, before directory sync:** a later live reader can see the new destination mapping. We have not established the required namespace persistence, so the paper model makes no blanket promise about the name after system failure. In particular, do not invent a universal rule that the old name must come back or that the new name must survive.

**Point 5 — after all required successful synchronization:** the expected durable result is the new version under the declared supported semantics and failure model. A later verification can check recovery content and its application invariants. It cannot guarantee survival of a different failure such as complete loss of the storage device.

### 8.3 Exact old/new bytes (S/C)

Use two paper versions of a configuration fragment. They are not replacements for the canonical dataset's YAML or JSON contract. Assume ASCII (also identical UTF-8 bytes), one LF at the end and no BOM.

| Version | Displayed notation | Exact hexadecimal bytes | Logical length |
|---|---|---|---:|
| Old | `version=1\n` | `76 65 72 73 69 6F 6E 3D 31 0A` | 10 B |
| New | `version=2\n` | `76 65 72 73 69 6F 6E 3D 32 0A` | 10 B |

Here `\n` represents one byte `0A`, not two printed characters. Both have 10 bytes; only the byte at zero-based offset 8 differs. Equal length does not imply equal content. Under the same-filesystem replacement scenario, a new successful open after publication should see `version=2` plus LF; a pre-existing reader of the old object may still see the old bytes. Neither live observation alone would establish post-crash durability. For this exercise, record S/C rather than O.

### 8.4 Additional error scenario (S)

Suppose a writer requested 10 bytes but the underlying write operation reported only 6 bytes transferred. In a simple model where those are the first six bytes of the new version, the written prefix is `versio` and 4 bytes remain. The writer must not call the result complete. A real program uses interface-specific handling of partial I/O, errors and retries; we do not implement that logic here. If synchronization is attempted on a partial file and succeeds, it does not establish that the intended 10-byte file exists. Synchronization concerns the state provided, not unprovided data.

## 9. Application consistency and recovery policy

### 9.1 One atomic name is not a multi-file transaction

Consider a service requiring its configuration and index to refer to the same artifact version. Each of the two files may be individually well-formed and durable. The application invariant is `config_version = index_version`.

| Configuration version | Index version | Individually valid files assumed | Application invariant |
|---:|---:|---|---|
| 1 | 1 | Yes | Satisfied |
| 2 | 1 | Yes | Violated |
| 1 | 2 | Yes | Violated |
| 2 | 2 | Yes | Satisfied |

A transition from `(1,1)` to `(2,2)` implemented by replacing configuration first can expose `(2,1)`. Both rename operations could be individually atomic and still leave an inconsistent pair. A filesystem journal does not know the application's version equality rule. Reordering the two operations does not solve the general problem; it merely changes which mixed state can occur.

### 9.2 Versioned artifact publication awareness (A)

A later design may keep immutable versioned artifact sets, validate all of a candidate set and publish a manifest or reference that readers use to select one version. Readers must follow the selection protocol and avoid mixing versions. A single manifest publication is only one part of such a protocol: referenced artifacts must be complete, verified and persistent before publication, and old versions must remain available as required by active readers and recovery policy. The manifest itself must also have appropriate publication and durability semantics. Concurrent writers, garbage collection, authorization and remote object stores require additional design.

```text
Version 1 artifacts (retained)     Version 2 candidate artifacts
    config + index                     config + index
           ^                                  ^
           |                                  |
    active selection                  validate whole set
                                              |
                            publish selection using supported protocol
```

This is not a proposed implementation of database transactions or distributed consistency. Those topics have their own failure models, isolation, commit mechanisms and recovery protocols, and are deferred.

### 9.3 Consistency versus integrity versus backups

A filesystem-consistent state can contain a stale index. A byte-perfect copy of that stale index preserves the wrong version faithfully. A hash comparison can show whether bytes match a trusted reference; it cannot determine whether the reference itself satisfies business requirements. A backup can support recovery of an older valid version but must be tested. Later lessons and projects require actual integrity checks and a verified separate-destination restore. No paper crash model substitutes for that live gate.

## 10. Engineering trade-offs and quantitative reasoning

The journal and publication examples have costs. The following arithmetic is a supplied model; it is not a benchmark or an implementation estimate for a named filesystem.

### 10.1 Illustrative metadata write amplification

Suppose an isolated transaction modifies 3 metadata blocks, each 4 KiB. In an idealized redo-journal model, the 3 blocks are written once to the journal and once to their normal locations, and one additional 4 KiB block records commitment. Ignore headers, merging, padding, device-level amplification and all file payload writes.

- Logical modified metadata: `3 × 4096 = 12,288 B = 12 KiB`.
- Journal and home-location writes: `2 × 3 × 4096 = 24,576 B = 24 KiB`.
- Commit record: `4096 B = 4 KiB`.
- Total modeled bytes written: `28,672 B = 28 KiB`.
- Modeled write amplification relative to modified metadata: `28 / 12 = 7/3 ≈ 2.3333` times.

Define `A = W / L`, where W is modeled bytes written and L is logical changed bytes, both nonzero for this example. A is dimensionless. This does not include actual storage controller/flash behavior or predict ext4/XFS write amplification. Real journal records can be combined, differ in size or be subject to additional work.

### 10.2 Illustrative publication waiting time

Suppose the checked file-sync step adds 3 ms of serial waiting and the subsequent directory-sync step adds 2 ms. Other costs are explicitly omitted. For one publication, modeled added waiting is `3 + 2 = 5 ms`. For 20 sequential publications under the same assumption, it is `20 × 5 = 100 ms = 0.1 s`. This is not total application latency, and the two steps cannot be removed merely because they cost time.

Batching, fewer publications or retaining immutable versions may change the engineering trade-off, but only if the required recovery semantics still hold. The batching calculation in Lesson 13 relates to unsynchronized writes; it does not imply that grouping independent rename operations creates multi-file atomicity.

### 10.3 Space and lifetime trade-off

Suppose old and new regular-file payloads are 6 MiB and 8 MiB, respectively. In a simplified logical payload model with separate objects, both present during preparation, no other copies and no shared allocation assumed, their combined logical size is `6 + 8 = 14 MiB = 14,680,064 B`. This is not actual allocated or free space, and open readers may extend the lifetime of an old object after its name is replaced. Real storage includes metadata, allocation and other workloads; never use this calculation as a sufficient real-space preflight. The lesson does not create files of these sizes.

### 10.4 Real-world decisions

| Decision | Benefit | Cost or qualification |
|---|---|---|
| Journal protected metadata changes | Recover coherent filesystem state after applicable interruption | Extra I/O, ordering and recovery complexity. |
| Journal file data where supported | Can strengthen applicable data consistency guarantees | Added writes and latency; not a substitute for sync or app transactions. |
| Stage and publish a complete file | Avoid exposing a partly assembled replacement to name-based readers | Temporary space, permissions, platform contracts and sync costs. |
| Retain immutable prior versions | Supports rollback and coherent readers under a protocol | Storage use and explicit lifecycle management. |
| Verify and retain recovery copies | Helps detect bad results and restore data | Additional storage, validation time and recovery procedures. |

## 11. Safe practical work and evidence

### 11.1 Mandatory safety boundaries

All crash and rename examples in this file are paper-only. No actual crash, power interruption, forced process termination, cache clearing, journal inspection/editing, disk checking/repair, privileged operation, filesystem configuration change or target overwrite is required. Do not issue low-level rename, sync or recovery commands to reproduce the examples. Do not alter the original dataset, backup or evidence.

If a safe canonical sandbox is already available from the module, an optional ordinary read-only review of known `dataset/docs/notes.txt` may reinforce how visible content differs from durable content. Open only the known tiny synthetic file with a trusted plain-text viewer and close it without saving. Do not claim that this read observed a disk access or a recovery. If the file is unavailable, use the supplied exact old/new bytes in Section 8 instead. No setup, new tools or elevation is necessary.

Retain the module safety ceilings: private local non-synced learner-owned workspace, normal account, at least 128 MiB available, only permitted fixtures (nine regular files, at most 1 MiB each and 4 MiB total); workspace at most 32 MiB logical contents and 100 created files, one small foreground operation at a time and stop if it exceeds 30 seconds or the scope becomes uncertain. No archive extraction is part of this lesson. Record sanitized aliases only. If any safety condition is uncertain, use paper.

### 11.2 Guided paper laboratory

1. Draw the object-42 allocation/name state before and after creation. Identify the two simplified partial states.
2. Redraw the journal diagram from memory. Mark preparation, valid commitment, later home-location writes and possible recovery replay.
3. Classify T1 and T2 from Section 4 using valid-commit status, not the mere presence of a journal record.
4. Draw the old and new file objects, destination and temporary names, and one existing reader's open reference. Trace the supported rename and a later reader.
5. For each of the five interruption points, write a live namespace inference, a permitted post-crash inference and a statement of uncertainty. State all assumptions first.
6. Explain why `(config=2,index=1)` violates the application invariant even if both files are valid and durable.
7. Solve the metadata-write and publication-wait examples with units. Label them C.
8. Explain which recovery-copy and integrity checks would be necessary later. Do not perform a destructive restore or replace a file.

### 11.3 Evidence worksheet (blank learner record)

| Item | Your result | Evidence label | Assumptions or limitations |
|---|---|---|---|
| Journal phases drawn | — | — | — |
| T1/T2 commit reasoning | — | — | — |
| Rename mapping and old reader | — | — | — |
| Interruption points 1–5 | — | — | — |
| Application invariant | — | — | — |
| Worked arithmetic | — | — | — |
| Optional safe file-view observation | — | — | — |
| Recovery verification plan | — | — | — |

Use S/C for supplied/calculated outcomes and O only for actual personal observations. An unavailable optional observation is U. The worksheet is not a report of a real crash. Do not enter fabricated timings, filesystem configuration details, hashes or recovery results.

## 12. Common mistakes and diagnostic reasoning

| Misconception | Correction |
|---|---|
| Journaling means every application write is saved immediately. | Journal coverage and commitment are scoped; unsynchronized writes may be lost. |
| A valid journal commit is the same as all home blocks already written. | In the simplified model, committed changes can be applied later and replayed if needed. |
| Copy-on-write removes the need for ordering or synchronization. | It still requires a correct publication and persistence protocol. |
| Atomic rename means the entire update is durable. | Destination lookup atomicity and crash persistence are distinct. |
| Rename changes all already open readers to the new object. | Existing references may retain the old object. |
| Moving across drives is just an atomic rename. | Cross-filesystem moves may use copy/delete. Drive letters alone also do not identify device or filesystem boundaries. |
| File sync always persists the name. | Directory-entry persistence may need its own synchronization. |
| Closing after a write proves durability. | Close has resource and error-handling semantics, not a universal persistence guarantee. |
| A failed sync means no bytes persisted. | Some state may have persisted; the requested guarantee is not established. |
| A journal can recover permanently destroyed storage. | Independent backups or other recovery mechanisms are needed. |
| Two valid configuration files must be mutually consistent. | Application-level invariants need independent validation. |
| A paper crash trace is an actual recovery test. | It is a supplied model and inference, not an observation. |

A sound diagnostic approach asks: What operation returned success? Which object or name did it concern? Was the intended data complete? What synchronization was requested and did it succeed? What failure model is being considered? Which content or application invariant must be checked? What recovery copy is available? If the evidence is incomplete, state what cannot be concluded rather than assuming the best or the worst state.

## 13. Independent exercises (closed notes)

Answer independently before opening the key. All scenarios are paper-based. State assumptions, units and the scope of each guarantee.

1. Define filesystem consistency and identify two illustrative metadata invariants. Why might creating a file involve several updates?
2. In the object-42 model, classify the four combinations of allocation and directory-entry state. Explain the limits of the model.
3. Draw the simplified journal transaction diagram. Explain commitment, normal-location writes and recovery replay.
4. T1 has a valid durable commit but incomplete home changes; T2 has no valid commit. Which may be replayed under the teaching model? Does T2's incomplete status prove none of its bytes reached media?
5. Compare ext4 `data=ordered` and `data=journal`. Why does the latter not guarantee all user-intended changes survived?
6. Contrast XFS metadata logging with Btrfs/APFS copy-on-write awareness. State one common limitation.
7. Define atomicity, consistency, visibility and durability. Give an example satisfying visibility but lacking established durability.
8. A reader has an open reference to object 42. A completed same-filesystem replacement makes `current.txt` name object 77. Trace the old reader and a later successful open. What determines eligibility to reclaim object 42?
9. Explain why a Linux rename across different mounted filesystems may fail and how copy/delete differs. Does a Windows drive letter prove a separate physical disk?
10. Reconstruct the ordered single-file publication pattern from memory, including checked errors and the separate directory step. Explain why a temp file in the same directory is helpful.
11. Reproduce all five original interruption cases. For each, distinguish an expected live state from an established crash-durable state.
12. A file sync succeeds but directory sync fails after replacement. What can be said about the live destination and post-crash guarantee? Should an engineer assert the old name has automatically returned?
13. Write the bytes of `version=1\n` and `version=2\n` in hex. Calculate logical lengths and the zero-based differing offset. Does equal length establish integrity?
14. If a 10-byte write reports transferring 6 bytes, how many remain? Why is syncing the partial file insufficient?
15. Define the config/index invariant and list all four version pairs from Section 9. Explain why two atomic renames do not establish a multi-file transaction.
16. In the same illustrative journal model, change the input to 4 metadata blocks of 4 KiB, with one 4 KiB commit block and two writes of each changed block. Calculate logical bytes, modeled total write bytes and amplification. Is this a benchmark?
17. Under the serial-wait model, file sync adds 3 ms, directory sync adds 2 ms. Calculate the added waiting for 20 publications. Explain why the result does not justify omitting required synchronization.
18. Explain how filesystem recovery, content verification and independent backups complement each other. Describe a safe paper evidence record and name two prohibited experiments.

## 14. Answer key and remediation

1. Consistency means satisfying the relevant invariants. For example, a live name refers to a valid object and allocation bookkeeping agrees with assigned storage in the simplified model. Initialization, allocation and naming can be separate changes. Review Section 3 if you confuse payload and metadata.
2. Free/absent is old valid state; allocated/initialized and named is intended valid new state; free/named is an invalid reference; allocated/absent is potentially unreachable in the simplified model. Actual systems can legitimately retain objects without names through open references or recovery structures, so the last combination is not universally inconsistent.
3. Draw preparation, valid commitment, normal-location writes, and eventual recoverability/reclamation. Under the simplified model incomplete uncommitted transactions are not treated as committed; valid committed changes can be replayed. The journal is not an application log of every intended change.
4. T1 is eligible for replay; T2 is not treated as committed. Its incomplete status does not prove that no physical bytes were written. Review Section 4.3 and distinguish an operation's commitment from physical partial state.
5. Ordered mode journals metadata and orders relevant data writeout before the associated metadata commit. Data journaling also journals applicable file data. Buffering, commit timing, sync requirements and the failure model still determine what is durable. Neither enforces application business rules.
6. XFS uses metadata logging; Btrfs and APFS employ copy-on-write techniques, with their own additional mechanisms. All require valid update/publication and storage behavior. None universally provides an independent recovery copy or multi-file business transaction.
7. Atomicity concerns indivisibility within scope; consistency concerns invariants; visibility concerns observation; durability concerns survival of the stated failure. A successful buffered write can be visible through local coherent reads before volatile dirty pages reach persistent storage.
8. The old reader may still access object 42 through its existing reference; the later open of the destination accesses object 77. In the Unix-like model, the last relevant open reference and hard-link name must disappear for object 42 to become eligible for reclamation, subject to filesystem semantics. Review Lessons 06–07 if needed.
9. Linux can report `EXDEV` across different mounted filesystems. Copy/delete is a sequence rather than a single namespace operation and can expose incomplete intermediate results. A Windows drive letter does not establish a separate disk or even a unique physical storage device.
10. Exclusive temp creation in the target directory → checked complete write → checked library flush → checked file sync → close/error handling → supported atomic publication of validated content → checked required directory sync → content/recovery verification and backup. Same-directory staging avoids cross-mount rename and simplifies affected directory scope. Actual implementation requires platform-specific verification.
11. Before temp write: old expected intact. During temp write: old expected intact, temporary content may be incomplete or absent. After temp sync before rename: old destination unchanged; temporary name may not persist. After rename before directory sync: live destination may be new; no blanket crash namespace assertion. After required checked syncs: new expected durable within the declared model, still verify recovery and retain backups. See exact table in Section 8.
12. The new destination may already be visible. Required namespace persistence is not established by the failed directory sync. Do not claim that the old name automatically returns, that all writes failed, or that the new version is definitely durable.
13. `76 65 72 73 69 6F 6E 3D 31 0A` versus `76 65 72 73 69 6F 6E 3D 32 0A`; both 10 B, offset 8 differs. Equal logical length does not establish equality. Review Lesson 09 for byte-level interpretation.
14. `10 − 6 = 4 B` remain. A successful sync of incomplete data is not proof that the intended complete file was written. Later programming lessons cover correct error and partial-write handling.
15. Require `config_version = index_version`; `(1,1)` and `(2,2)` satisfy it; `(1,2)` and `(2,1)` violate it. Atomic replacement of each name separately does not exclude a mixed state between operations. A versioned artifact selection protocol or appropriate transaction mechanism needs application-level design.
16. Logical changed bytes `4 × 4096 = 16,384 B = 16 KiB`. Modeled total ` (2 × 4 + 1) × 4096 = 36,864 B = 36 KiB`. Amplification `36/16 = 2.25` times. It is an assumed arithmetic model with no measured filesystem performance.
17. `20 × (3 + 2) ms = 100 ms = 0.1 s` added serial wait. The model excludes all other costs and does not change the correctness requirements. Performance improvement must preserve the needed durability scope.
18. Filesystem recovery restores applicable internal consistency; byte and semantic verification check expected data; independent recovery copies help restore when local mechanisms cannot. Record paper inference with S/C/I, limitations and no O claim. Prohibited experiments include actual crashes or power cuts, journal editing, disk repair, and destructive replacements. The live restore and hash requirements later remain mandatory.

For any incorrect answer, return to the associated section, redraw or recalculate the example without consulting the answer, and solve a fresh variant. Do not promote a partially correct explanation of durability to mastery.

## 15. Mastery and completion criteria

Use the module's 0/1/2 scale: 0 = not demonstrated, 1 = partial or dependent on help, 2 = independently correct with assumptions and limitations. This lesson is ready for mastery review only when every core item below is independently correct at score 2.

| Core competency (M) | Required evidence |
|---|---|
| Metadata consistency and journal phases | Correct drawing and explanation of committed versus incomplete transactions. |
| Journal scope and alternatives | Explain ordered versus data journaling and limits; recognize XFS logging and COW awareness. |
| Atomicity versus durability | Distinguish all terms and give a counterexample to their equivalence. |
| Name/object/open-reference reasoning | Correct before/after mapping, old-reader lifetime and cross-filesystem limitation. |
| Reliable publication pattern | Ordered stages with error checking and relevant directory synchronization, platform and failure-model qualifications. |
| Crash timeline | All five mandatory interruption explanations correct without blanket post-crash claims. |
| Application consistency | Identify the version-matching invariant and why separate renames do not enforce it. |
| Numerical reasoning | Exact byte lengths, partial-write count, and illustrative journal/sync arithmetic correct with units. |
| Safety and evidence | Completed paper worksheet with honest labels and no unsafe operations or invented observations. |

The optional read-only observation can be U with equivalent paper reasoning. Do not substitute paper for the module's mandatory later live integrity and restore gates. Record results and remediation in [learning-notes.md](learning-notes.md). Revisit after approximately 24 hours and again after one week using fresh examples; schedule alone does not establish mastery. Later [practice questions](practice-questions.md) and the [module review](module-review-and-mastery-check.md) retain their original requirements. Delivery of a file is not learner completion.

## 16. Learning summary and next lesson

A filesystem can need several metadata changes for one operation. Journaling and copy-on-write mechanisms support recoverable updates under their own protocols and assumptions. Atomic rename helps publish a complete replacement in a supported namespace; it does not automatically persist the name or make separate files one transaction. Checked writes, library flushing, file synchronization, checked replacement and necessary directory synchronization each address a different part of reliable local publication. Filesystem consistency is distinct from application correctness. Crash recovery, content verification and independent backups work together rather than replace one another.

**Deferred:** journal design and replay implementation, filesystem checking/repair, real failure injection, detailed device cache protocols, production file-replacement code, database recovery/WAL, asynchronous and direct I/O, distributed transactions and disaster-recovery engineering.

**Next lesson:** [15 — Checksums, Integrity, Backups, and Restore Verification](15-checksums-integrity-backups-and-restore-verification.md). Proceed only after the core reasoning above is demonstrated; the next lesson develops byte-level integrity and evidence-based recovery without destructive tests.
