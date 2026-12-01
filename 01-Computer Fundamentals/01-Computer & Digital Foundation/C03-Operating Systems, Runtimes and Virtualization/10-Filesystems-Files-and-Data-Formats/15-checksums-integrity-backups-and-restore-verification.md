# 15 — Checksums, Integrity, Backups, and Restore Verification

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C03-Operating Systems, Runtimes and Virtualization/`  
**Module:** `10-Filesystems-Files-and-Data-Formats/`  
**Lesson:** 15 — Checksums, Integrity, Backups, and Restore Verification

## 1. Introduction and purpose

Imagine that a machine learning engineer downloads a dataset, transfers it to a training machine, and restores an older copy after discovering a problem. Each operation reports success. The filenames appear correct, and the dataset opens. Yet one label has changed, a model configuration belongs to the wrong version, and one expected file is absent. Can the engineer establish that the recovered dataset is the intended one? What evidence is needed before training starts?

**Integrity verification** compares actual data with a trustworthy expectation. A **backup** preserves recovery information for a defined scope and failure model. **Restore verification** tests that the required information can actually be recovered into a usable state. None of these is equivalent to simply seeing a file in a directory.

This final theoretical lesson combines the module's namespace, file identity, permissions, byte representation, structured formats, multimedia, compression, buffering and crash-recovery topics. Its central engineering skill is producing evidence of a recoverable, byte-verified dataset while protecting the original. You will use this skill directly in the guided laboratory, independent practice, project and final mastery assessment. No advanced cryptography, privileged operations or destructive recovery simulation is required.

## 2. Prerequisites, outcomes and study method

| Earlier material | Recall before studying |
|---|---|
| Module 02 — Number Systems and Digital Data Representation | Bits, bytes, hexadecimal, ASCII, UTF-8 and file signatures. |
| Module 06 — Storage Devices and Data Persistence | Storage failures, redundancy, capacity, durability and backups. |
| [Lesson 01](01-files-directories-and-directory-trees.md) and Lesson 02 | Directory trees, exact names, relative paths, root and working directory. |
| Lessons 03–06, especially [Lesson 04](04-filesystem-metadata-timestamps-and-file-identifiers.md) | Filename hints, metadata, filesystem boundaries, hard links and symbolic links. |
| [Lesson 07](07-file-descriptors-handles-and-open-read-write-close.md) and Lesson 08 | Opening, reading, resource lifetime and access control. |
| [Lesson 09](09-text-versus-binary-files-and-line-endings.md) | Exact bytes, encodings, BOM and newline conventions. |
| [Lesson 10](10-csv-json-yaml-and-plain-text-format-awareness.md) | Syntax, structure, semantic checks and trusted fixtures. |
| Lesson 11 and [Lesson 12](12-lossless-lossy-compression-and-archives.md) | Encoded versus raw data, bounded archive inspection and lossless recovery. |
| Lesson 13 and [Lesson 14](14-journaling-atomic-renames-and-crash-recovery-intuition.md) | Visibility, persistence, journaling, atomicity and application recovery. |

**Entry diagnostic:** Can two 9-byte files contain different data? Can two names refer to one object? Can a visible, readable file still be non-durable? Can a valid JSON file have a wrong total? Does a ZIP extension prove its entries are safe? Does a copy on the same disk survive loss of that disk?

**Key:** Yes, yes, yes, yes, no, no. Explain each answer before continuing; revisit the earlier topic if uncertain.

By the end, independently:

- Distinguish CRC32, SHA-256, encryption and digital signatures, including collision and trust limitations.
- Calculate digest sizes in bits, bytes and hex digits; interpret known test vectors using exact input bytes.
- Explain the role of a manifest and verify the exact regular-file tree, size and digest of a known dataset.
- Detect a controlled change without modifying the original or rewriting the expected manifest.
- Explain full, incremental and differential backups, failure domains, retention, accessibility and restore testing.
- Distinguish integrity, authenticity, availability, durability and recoverability.
- Complete the canonical G backup/restore workflow and prepare to repeat it independently with I and P.
- Record actual observations, assumptions, failures and limitations without inventing results.

**Depth:** M = independent mastery (hash interpretation, manifest, mismatch diagnosis, safe live restore and evidence); A = awareness (cryptographic construction, signatures, backup strategy, RPO/RTO); D (depth) = deferred implementation. Evidence notation is separate: S supplied scenario, C calculation, D documented behavior, O actual learner observation, I inference, U unknown/unavailable, V author verification. An author result or a predicted result never becomes O by being copied into your notes.

Study the theory and worked examples first. Predict the results before performing the tiny controlled exercise. Record each independent result before comparing with the key. Use [README.md](README.md) for the common safety contract and [learning-notes.md](learning-notes.md) for progress and remediation. The live integrity and separate-destination restore gate cannot be waived by reading the theory.

## 3. What does data integrity mean?

Integrity means that information has not been changed in a way that violates an expected representation or requirement. At this depth, separate two important kinds of verification:

| Verification scope | Example | What remains unknown |
|---|---|---|
| Byte-level equality | Compare SHA-256 of an expected CSV with the candidate CSV. | Whether the reference is authentic or the CSV contains correct labels. |
| Structural correctness | Verify exact paths, object types, fields and record counts. | Whether values are correct for the business problem. |
| Semantic correctness | Verify that CSV counts sum to the total declared in JSON. | Whether the fictional counts correspond to real-world events. |
| Recovery completeness | Verify every required restored file and dependency. | Whether recovery from every possible disaster is achievable. |

A change can arise from incomplete transfer, accidental edits, incorrect character encoding, storage errors, copying the wrong version, or an unauthorized modification. The fact that two file lengths match does not reveal which cause occurred. An integrity mismatch is evidence of a failed comparison, not proof of a specific cause or a specific attacker.

A file can be structurally valid but semantically wrong. A valid CSV with `3` changed to `4` still parses, yet its total may no longer agree with the JSON. A filename can be correct but refer to unrelated bytes; a valid image can be the wrong image. A hash of the wrong reference is also wrong for the intended verification purpose.

## 4. Checksums and cryptographic hashes

### 4.1 From bytes to a compact result

A checksum or hash function processes bytes and produces a compact value. The exact algorithm and input representation must be specified. Conceptually, a verifier uses the same algorithm on an expected sequence and a candidate sequence and compares the resulting values. A function is deterministic if the same input under the same algorithm and parameters gives the same result.

A deliberately weak teaching checksum illustrates the principle: add byte values, keeping only the remainder modulo 256. This is not CRC32 or SHA-256, and must never be used as the course integrity mechanism.

- ASCII `AB` is `41 42` in hex, or 65 and 66 in decimal. Sum = 131; remainder modulo 256 = 131 (`83` hex).
- ASCII `BA` is 66 and 65. Sum = 131, the same result despite a different byte sequence.
- ASCII `AC` is 65 and 67. Sum = 132 (`84` hex).

The first two inputs collide in this weak function. A collision is two different inputs with the same output, not two copies of the same input. The example also shows why simply adding all bytes fails to represent order reliably. Real checksum and hash functions process sequences with more carefully designed rules.

### 4.2 CRC32: accidental-error detection

A cyclic redundancy check (CRC) is a family of error-detecting computations based on polynomial arithmetic over bits. At awareness depth, the input is processed according to fixed parameters, producing a remainder-derived result. CRC-32/ISO-HDLC, the common CRC32 convention used by zlib, yields a 32-bit value. A CRC is useful for detecting accidental changes within its designed error model; it is not designed for adversarial collision resistance or origin authentication. Other CRC variants can produce different values for the same input; the variant matters.

The known test input `123456789` is nine ASCII bytes, without a final newline. Its CRC-32/ISO-HDLC result is `CBF43926`. The output has eight hex digits, equivalent to 32 bits or four bytes in a binary representation. Hex display order and storage byte order are different issues. A CRC field in a ZIP archive can help check accidental entry corruption, but it does not establish the archive's trustworthiness, exact expected tree, safe extraction paths or resistance to deliberate modification.

### 4.3 SHA-256: strong byte-comparison evidence

SHA-256 is a member of the SHA-2 family of cryptographic hash functions. Conceptually, a standardized algorithm processes the ordered input bytes, with algorithm-defined padding and internal state updates, and returns a fixed 256-bit digest. Input length can vary within the algorithm's defined bounds; output length does not vary with ordinary file length. The internal round functions, padding implementation and cryptographic security proofs are deferred. Hash an exact file byte sequence, not its filename, displayed text, extension or inode number.

```text
Application reads known file as bytes
                |
                v
Hash algorithm processes ordered bytes (possibly in chunks)
                |
                v
Fixed-length binary digest -> hexadecimal display for a manifest
```

For a large file, a library may feed blocks of bytes into a single hash state and finalize once; the resulting digest corresponds to their concatenation in the correct order. It is not generally equal to concatenating individually calculated block digests. Chunked processing can avoid loading the whole file into application memory, but does not avoid reading the required data. This is an awareness explanation, not a requirement to implement a hashing library.

The engineering reason to use a cryptographic hash is that finding useful collisions or a substitute input matching a particular trusted digest should be computationally difficult for a sound modern algorithm. Changing even one byte commonly gives a substantially different digest. Do not claim that every changed input necessarily produces a unique digest. A fixed finite output space cannot assign a distinct output to every possible longer input. A hash match is strong practical evidence under the trust and algorithm assumptions, not absolute mathematical proof of equality or file identity. Direct comparison of two stable byte streams is an alternative when both are available and exact equality must be established without relying solely on hash equality.

### 4.4 Calculating digest lengths and interpreting hex

Let `b` be the binary digest length in bits. For digest lengths divisible by eight, binary size = `b / 8` bytes. Each hex digit represents four bits, so hex length = `b / 4` digits for lengths divisible by four.

| Algorithm | Bits | Binary digest bytes | Hex digits |
|---|---:|---:|---:|
| CRC-32/ISO-HDLC | 32 | 4 | 8 |
| SHA-256 | 256 | 32 | 64 |

Calculation: `256 / 8 = 32 B`; `256 / 4 = 64 hex digits`. If stored as 64 ASCII hex characters in a text manifest, the digest field alone is 64 bytes, not 32 bytes; separators, path, size and newline add more bytes. Leading zeros are significant for fixed-width display. Lowercase and uppercase hex represent the same numeric digest, but path spelling remains exact under this module's profile.

There are `2^256` possible 256-bit strings. This is the output-space size, not a claim about how many distinct files can be securely stored or a guarantee about attack complexity. No collision-probability model is needed for this module.

### 4.5 Mandatory known vectors (S/V)

| Algorithm | Exact input | Input bytes (hex) | Expected output |
|---|---|---|---|
| SHA-256 | `abc`, no newline | `61 62 63` | `ba7816bf8f01cfea414140de5dae2223b00361a396177a9cb410ff61f20015ad` |
| SHA-256 | Empty byte sequence | None (0 B) | `e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855` |
| CRC-32/ISO-HDLC | `123456789`, no newline | `31 32 33 34 35 36 37 38 39` | `CBF43926` |

An empty file has zero payload bytes, but its SHA-256 digest is defined and is not 64 zeros. Adding a newline to `abc` creates a four-byte sequence and changes the known-vector input. Do not use an editor or shell output command that might silently add newline bytes or a BOM when reproducing a test vector. If exact byte creation is not safely available, interpret the supplied vector on paper and perform live hashing on the trusted canonical fixtures instead. No installation is required.

### 4.6 Checksums, hashes, encryption and signatures are not interchangeable

| Mechanism | Main purpose | Key/trust consideration | Important limitation |
|---|---|---|---|
| Noncryptographic checksum | Detect common accidental errors. | Algorithm/variant and reference must be known. | Not designed to resist deliberate substitution. |
| Cryptographic hash | Strong comparison of data against a trusted digest. | Unkeyed hash alone does not authenticate who supplied it. | Collisions possible; no confidentiality. |
| Encryption | Protect confidentiality by transforming plaintext using a cryptographic key. | Decryption needs the applicable key and algorithm. | Confidentiality alone does not necessarily authenticate or detect tampering. |
| Digital signature | Verify signed data using an appropriate public key and signature scheme. | The verification key must be trusted and linked to the asserted signer. | Does not itself encrypt data or ensure the signed content is factually correct or available. |

A SHA-256 digest is not encrypted file content: it is not a reversible encoding from which a recipient can reconstruct the file. Hashes are not a privacy guarantee, particularly for guessable inputs. Do not upload sensitive files or their digests to online tools for this course. Message authentication and authenticated encryption are awareness concepts only; implementation and key management are deferred.

## 5. Trusted references and comparison architecture

A verifier requires a trustworthy expectation obtained before the comparison, associated with the intended source/version and inventory root. A checksum calculated from a candidate alone only describes that candidate. If the original file and an unprotected manifest are both replaced, hashing the substituted file may give a perfect match against the substituted manifest while failing the intended verification. Protect the reference and record its provenance. In this learning environment, keep the supplied canonical reference and the separately captured baseline outside the dataset and mutation destination; do not edit the reference merely to make a comparison pass. The same local disk is still not an independent production trust or failure boundary.

```text
original byte sequence -> SHA-256 -> trusted expected digest (protected manifest)
candidate byte sequence -> SHA-256 -> observed digest
                             compare -> match / mismatch
                           plus exact paths, counts, sizes, format and recovery scope
```

| Condition | Safe conclusion |
|---|---|
| Candidate hash differs from trusted expected hash, same algorithm, valid observations. | Bytes differ (or the comparison inputs/measurement are wrong); investigate without modifying the baseline. |
| Candidate hash matches, trusted reference and sound algorithm. | Strong evidence of matching bytes, not proof of identity, provenance or every other property. |
| Candidate cannot be read. | Integrity not verified; do not declare match. |
| Reference missing or provenance uncertain. | Candidate digest can be recorded but trusted equality is unestablished. |
| Expected file missing or unexpected file present. | Required tree comparison fails, even if checked file hashes match. |

Separate content bytes from file identity: two independent copies or two hard-link names may produce equal hashes. Changing timestamps, permissions or names alone need not affect file-byte digests. A symlink is not an independent copy; hashing a target via a link may hide the distinction between the expected object types. Inspect and require ordinary regular files, with no unexpected links or reparse points, in the course dataset. Do not follow unknown targets.

## 6. Manifest design, inventory and mathematical reasoning

### 6.1 What a manifest contains

A manifest is a structured list of expected files and their verification information. For this module, use three tab-separated fields per row: relative path, exact logical byte count and SHA-256 hex digest, in deterministic sorted path order. Record algorithm, root alias, case, reference provenance, date/timezone, tool/version and encoding separately in evidence notes. Use exact ASCII lowercase paths from the manifest, no BOM or extra metadata rows in the three-field TSV; this simple profile is not a general manifest interchange standard. A manifest is not included among the files it lists. Store `evidence/baseline.tsv` outside `dataset/`, never overwrite it with a later observed manifest.

```text
fs10-<unique>/
├── dataset/             expected root for the nine relative paths
│   ├── config/
│   ├── data/
│   ├── docs/
│   └── media/
└── evidence/
    └── baseline.tsv     expected comparison record, not a dataset member
```

Before comparing digests, verify the root, expected regular-file path set, expected directories, absence of extra entries and disallowed object types, and count. Case-sensitive exact spellings are required in the teaching contract even on a case-insensitive volume. A sorted listing makes comparisons reproducible; sorting does not itself establish completeness. Use the fixed nine paths, not an unbounded traversal of unrelated storage. Compare the actual inventory separately with the canonical list. Reject missing, unreadable or unexpected entries, and stop if a path is ambiguous. Do not remove unknown objects to make a dataset pass.

### 6.2 Original two-file worked example

Assume expected `a.txt` contains 3 B and `b.txt` contains 5 B. The expected logical payload is `3 + 5 = 8 B` and expected file count is two. If `a.txt` matches and `b.txt` is missing, the verified file coverage is `1 / 2 × 100% = 50%`; verified expected byte coverage is `3 / 8 × 100% = 37.5%`. Both are useful diagnostics, but the recovery result is incomplete. If both expected digests appear under the wrong names, file content may be present but the required path structure is wrong. If both files have the correct sizes but one digest mismatches, the restore also fails.

Define `N` as the expected file count, `n` as the number of expected paths with successful type, size and digest checks, `B` as the expected payload sum and `b` as the expected bytes of those verified files. For `N > 0` and `B > 0`:

- File coverage (%) = `100 × n / N`.
- Byte coverage (%) = `100 × b / B`.

Use the expected lengths of verified paths in the numerator, not the candidate total size. A zero denominator is not a valid percentage; report counts and exact sizes instead. A 100% coverage value alone is not a pass when extra paths, disallowed entries, semantic failures or required metadata failures remain.

### 6.3 Canonical Case G reference manifest

The following supplied manifest defines the nine exact files for the guided case. It is a reference, not an observed inventory. Exact bytes and digests must be checked locally. The common media files are identical across G, I, P and M by design; other files differ by case. Use the case-specific references in the module materials for later independent work. Do not reuse G results for I or P.

| Relative path | Bytes | SHA-256 |
|---|---:|---|
| `config/config.yaml` | 59 | `0ecc68827028b29c67d6195eafc485d93ec5071a9861cb7f977ae3857933eff4` |
| `data/records.csv` | 46 | `6f3e3a4cc5a0ddcb5c13cd9c750bff74c39379f18b77da1a07d6b4d2dcb4ac62` |
| `data/signature.bin` | 5 | `55dac8f61b77db2a7a173a21f64e21f65029cfbabbe89c61fc0dc23d1be77fd4` |
| `data/summary.json` | 32 | `049b9f358f19c89a3db91c0b54fc112ab635527ad68eec94810b27101f67bdf3` |
| `docs/notes.txt` | 9 | `6c8299228b226a5de4a96cb55ec1401f7cce58cb409a024cc4158dd11c6c8868` |
| `docs/repeat.txt` | 512 | `b0c72b007622e7241502ed7e2fcdfdb812b17ec6028d977c30519e40ef46fdfd` |
| `media/clip.mp4` | 1591 | `4d9775fe3b5f265be149321209075aee3d61eca9be580ca498ae808515936420` |
| `media/tile.png` | 79 | `391bd6997c169f75e81c06d47031e13c1ee5df527107c044c6689086edee5776` |
| `media/tone.wav` | 1644 | `c726d333dd159a31423f3480dbb1c5c4a9dfcd30efe1f7e12ade390dc92e8908` |

Sum: `59 + 46 + 5 + 32 + 9 + 512 + 1591 + 79 + 1644 = 3977 B`. This is logical file-payload size, not disk allocation. Four immediate subdirectories are expected under `dataset/` and nine regular files. Each file is below 1 MiB, and the total is below 4 MiB. The reference G CSV contains two data rows, counts 3 and 5, totaling 8. Its JSON declares case G, rows 2, total 8. The restricted YAML declares case G, columns `id,label,count`, strict Boolean true. The three media references are the 79 B PNG, 1644 B PCM WAVE and 1591 B MP4 from Lesson 11. File-level hash verification and these semantic/readability checks complement one another.

| Case | Expected regular files | Logical payload | Expected CSV total |
|---|---:|---:|---:|
| G (guided) | 9 | 3977 B | 8 |
| I (independent) | 9 | 3981 B | 11 |
| P (project) | 9 | 3980 B | 19 |
| M (mastery) | 9 | 3976 B | 11 |

### 6.4 Controlled mutation example (S/C/V)

The canonical G note contains `G: café` followed by one LF. Exact bytes: `47 3A 20 63 61 66 C3 A9 0A`. Append one ASCII exclamation mark before the final LF in a disposable copy only. The intended changed bytes are `47 3A 20 63 61 66 C3 A9 21 0A`. The input length increases from 9 B to 10 B. The originals and backup must not change.

| Sequence | Logical size | SHA-256 reference |
|---|---:|---|
| Original G note | 9 B | `6c8299228b226a5de4a96cb55ec1401f7cce58cb409a024cc4158dd11c6c8868` |
| Intended mutation G note | 10 B | `f20a01fc15f9e313d53fa96da587a5aa39cbb56032c9f5432c4e7e2c5e90adc0` |
| Paper-only same-length substitute `G: cafXX` plus LF | 9 B | `7cd82bd5c4b6ffc4523abc0606b0da8533249416b5ea70480eaee00c08b0e81e` |

The same-length substitute replaces the two UTF-8 bytes `C3 A9` with two ASCII `X` bytes (`58 58`), while retaining every other byte. Its length remains 9 B, but its digest differs. This is a supplied comparison, not an additional required file edit.

If the editor also changes LF into CRLF or adds a BOM, the actual changed hash and length may differ from the intended mutation. Record the actual result and its verified bytes if available; do not copy the reference value into the observation column. Preserve the expected reference and original. The point is that a controlled change is detected, not that every editor produces a specific mutation. Do not modify the original to obtain a particular output.

## 7. Backups and recoverability

### 7.1 Why a backup is more than a copy

A backup is retained recovery information for a defined data scope and failure model. It should preserve an appropriate version, be independently accessible when required, and have a tested recovery procedure. The appropriate independence depends on the failures considered: an accidentally edited file, a lost device, a site outage or compromised access may require different protections. A separate logical copy in the course sandbox can help recover from an isolated mutation of a disposable file. It shares the same filesystem/device, account and environment and is not a complete disaster-recovery solution.

| Mechanism | What it may provide | Why it is not automatically sufficient |
|---|---|---|
| Ordinary file copy | Another logical file and initial byte equality if checked. | Same-device/account failure may affect both; version history may be absent. |
| Synchronization | Replicates changes to another destination, depending on policy. | May propagate deletion, corruption or unauthorized changes; versioning varies. |
| RAID redundancy | Availability through some device failures under the chosen array design. | Not protection against logical errors or all device/site failures; deletion affects the logical dataset. |
| Snapshot | A point-in-time version within supported storage semantics. | Can share devices or credentials; application consistency and independence vary. |
| Independent versioned backup | Recovery copy and history in a chosen failure domain. | Still requires access, retention, trusted reference, relevant dependencies and successful restore tests. |

A **failure domain** is a set of resources that may be affected by one failure. Two folders on the same storage device share its failure domain. A different device may still share a site, administrative account or ransomware exposure. Separate copies do not automatically remove all common dependencies. In production, consider off-device/offsite, offline or appropriately immutable versions, protected access, confidentiality and recovery accessibility. These are design considerations, not activities to perform on personal or business data during this module.

### 7.2 Full, incremental and differential backups (A)

| Backup type | Data selected (simplified model) | Restore dependencies |
|---|---|---|
| Full | Entire selected data scope at that backup point. | Chosen full backup and its necessary metadata/tools. |
| Incremental | Changes since the last relevant backup, often full or incremental. | Full plus applicable incrementals in order; exact product rules vary. |
| Differential | Changes since the last full backup. | Full plus the selected latest differential in this model. |

Worked scenario: Sunday full = 100 MiB; Monday changes = 8 MiB; Tuesday changes = 5 MiB, entirely disjoint from Monday; assume no deletion, compression, deduplication or overhead. Tuesday incremental chain occupies `100 + 8 + 5 = 113 MiB`; Tuesday differential holds `8 + 5 = 13 MiB`, so restoring Tuesday with the Sunday full and Tuesday differential requires 113 MiB of logical backup payload. If Monday differential is also retained, storage for both differentials and the full is `100 + 8 + 13 = 121 MiB`. Incremental chain depends on Monday and Tuesday sets; losing Monday may prevent restoration from that chain. Actual products may use different strategies, synthetic fulls, changed-block tracking and metadata rules; do not infer exact stored bytes or restoration performance from these teaching figures.

### 7.3 Retention, access and recovery objectives (A)

Retention determines which versions remain available and for how long. If corruption is detected late, the latest copy may contain the corrupt version too; history helps choose an earlier known-good point. A backup must be readable by an authorized recovery operator when primary systems are unavailable. Encryption can protect confidentiality but lost recovery keys may prevent restoration. Backup creation, key access, metadata and restore procedures all matter. Periodic recovery tests are more useful than assuming a successful backup-job log guarantees a complete recovery.

RPO (recovery point objective) expresses the target point to which information should be recoverable, often described as an allowable data-loss interval. RTO (recovery time objective) expresses a target interval for restoring the required capability. These are objectives, not measured results or guarantees. For a paper scenario with last verified recoverable point at 10:00 and an interruption at 10:20, the elapsed gap is 20 minutes. An RPO target of 15 minutes would not be met by that recovery point. If an illustrative restoration begins at 10:20 and the required capability is restored at 10:50, elapsed recovery time is 30 minutes. Whether that satisfies an RTO depends on the declared target and its start/end definitions. Do not report these times as live measurements.

## 8. Restore verification architecture

Restoration means recovering the required version into an appropriate destination. Verification confirms that the recovered result meets the defined contract, including required paths, sizes, content, readability and dependencies. Copying a backup to a fresh folder is the learning exercise; it is not evidence of recovery after an actual device failure or system crash.

```text
Trusted canonical reference + captured baseline (kept unchanged)
                 | compare against all paths/types/sizes/digests
                 v
Original dataset ---- copy ----> backup/dataset (verify before mutation)
       |                                  |
       | copy only known note             | restore COPY into fresh destination
       v                                  v
mutation/notes.txt (edited)       restored/dataset (verify full tree)
       |                                  |
       v                                  v
Expected mismatch                 path + bytes + hash + format checks
       |                                  |
       +------ preserve original ---------+--> record evidence and limits
```

The restore source is `backup/dataset`, not the original and not the mutation copy. The separate destination is `restored/dataset`. Never delete the original to make the test more realistic. No overwriting existing paths, no synchronization/mirroring, no arbitrary archive extraction. If using the optional self-created ZIP route, follow [Lesson 12](12-lossless-lossy-compression-and-archives.md) and still perform the required directory-copy restore.

A successful verified content restore should establish all of the following within the declared scope:

1. Intended source/version, destination and expected root are correctly identified.
2. Exact expected directory structure and regular-file paths are present; missing, extra, linked or inaccessible entries fail the contract.
3. Counts and exact per-file logical byte lengths agree with the trusted reference or explicitly declared reduced-route baseline.
4. All expected SHA-256 values match using actual observations; algorithm and reference are known.
5. Selected trusted files are structurally and semantically readable: G CSV/JSON/YAML reconcile, selected media properties agree where supported. Unsupported features must be labeled U and assessed via the supplied fixture where permitted.
6. Any required metadata and dependencies have separate verification criteria. Do not infer ACL, timestamp, file identity, key access, application availability or crash durability from matching digests.
7. The result and its limitations are recorded. All failures are explicit; nothing is silently skipped or repaired to obtain a pass.

## 9. Integrity, authenticity, availability, durability and recoverability

| Concept | Question it answers |
|---|---|
| Integrity | Are bytes/content unchanged relative to trustworthy expectation? |
| Authenticity | Is the asserted source/identity trustworthy? |
| Availability | Is required data/service accessible when needed? |
| Durability | Will accepted data survive the defined failure model? |
| Recoverability | Can required data and dependencies be restored and verified? |

Consider an exact backup of an old model checkpoint. Its hash can match its original reference (integrity), the asserted publisher may be unverified (authenticity unknown), its encrypted storage may be temporarily inaccessible (availability problem), and its persistence may be unknown (durability unknown). Recovery might also fail because a tokenizer or configuration is missing (recoverability problem). These are independent engineering questions. A signed artifact may be authentic but contain an incorrect schema or a defective model. A durable artifact may be persistently wrong. A readable cached file may not be crash-durable. An intact backup may not be recoverable when required. Lessons 13 and 14 explain the separate guarantees of synchronization, publication and crash recovery.

## 10. Safe practical activity — guided integrity and restoration

### 10.1 Preflight and permitted routes

Follow the common workspace contract in [README.md](README.md). Work as a normal account in a private, locally writable, non-synced learner-owned folder on a stable filesystem. Choose a fresh unique `fs10-<unique>` case folder, visually confirm it is not a system, shared, production or network location, and avoid links/reparse points in the destination or its ancestors. Ensure at least 128 MiB available, with no low-space warning. Do not enter real credentials, personal files or a real training dataset into the exercise. Do not install tools solely for this course. Use a trusted existing file manager, plain-text editor and local hashing utility. The prewritten fixture maker in the module materials is optional; use it only in the safe chosen learning parent after reading its instructions. Otherwise use mentor-provided fixtures or the explicitly reduced route.

| Limit | Contract |
|---|---|
| Canonical dataset | Exactly nine allowed regular files; each ≤1 MiB; total ≤4 MiB. |
| Workspace | At most 32 MiB logical contents, no more than 100 created files, retain ≥128 MiB available. |
| Workload | One small foreground operation at a time; stop if it exceeds 30 seconds; no benchmarks, stress tests or uncontrolled traversal. |
| Modifications | Only new disposable destinations and one separate note copy; no baseline edits, overrides or recursive removal. |
| Evidence | Use case aliases, redact usernames, private paths, IDs and access details. Record synthetic content only. |

Stop if a destination already exists, a security prompt appears, the source is unexpected, an object is unreadable, a link or reparse point is encountered, an operation starts unexpectedly, or limits are exceeded. Use normal cancellation if needed and document incomplete evidence. Never elevate privilege, change permissions, manipulate mounts, execute unknown files, deliberately corrupt storage or simulate a power failure. Do not follow an unknown path or attempt filesystem repair. No online hash calculator or validator is required.

If no safe workspace or hash utility is available, complete paper reasoning and mark the live practical gate pending. If the canonical media cannot be created safely, a reduced route with at least CSV, JSON, YAML and notes is permitted under the common contract. Capture a new honest noncanonical baseline if editor bytes differ, rather than pretending they match the supplied G manifest. Retain the nine-path paper inventory and media properties. Live hashing of at least two actual content types, a controlled actual mismatch and a verified separate-destination directory restore remain required. Missing tools do not waive them.

### 10.2 Hash a known file (one platform route)

GUI first: confirm the intended `dataset/docs/notes.txt` path and exact size in Properties/Get Info. If a trusted local hash utility already exists, choose SHA-256 and inspect only the known synthetic file. Otherwise, if comfortable with the terminal, use the read-only commands below. First confirm the working directory is the chosen case root; examples are relative to it, not universal absolute paths. Run one command at a time. If a command is unavailable or fails, record the error and use the documented fallback; no administrative workaround.

| Platform | Verify working directory | Hash exact known path |
|---|---|---|
| Linux (GNU utility installed) | `pwd` | `sha256sum dataset/docs/notes.txt` |
| macOS (shasum available) | `pwd` | `shasum -a 256 dataset/docs/notes.txt` |
| Windows PowerShell | `Get-Location` | `Get-FileHash -LiteralPath 'dataset/docs/notes.txt' -Algorithm SHA256` |

These commands compute the hash of file contents, not the text of the path. `-a 256` selects SHA-256 in `shasum`; `-LiteralPath` avoids wildcard interpretation in PowerShell. The output layout may differ by tool. Record the digest exactly, normalize hex letter case only for comparison, and record the relative path separately. A tool's ordinary output is not necessarily the module's three-field TSV format. Do not pass the TSV directly to a tool expecting its own check-file syntax. No globbing or recursive hashing of an arbitrary directory. Before every new call, confirm the expected path is a regular file within the intended tree. Record errors instead of inventing a result.

Optional known-vector verification: use only a new disposable scratch file outside `dataset/`, if a trusted local editor/tool can create exactly three bytes `61 62 63` without BOM or newline. Verify size and hash, then compare to the `abc` reference. If uncertain about exact editor output, use the canonical note instead and interpret the known vectors on paper. Do not run commands that create or truncate an existing file. The mandatory live hash activity is on actual trusted fixtures, not just these published vectors.

### 10.3 Guided sequence for Case G

**Predict first.** Use the supplied Case G manifest to write the expected path set, four immediate child directories, nine regular files, 3977 B logical total and CSV total 8 on paper. Identify which note will be changed, its initial size and expected changed size. Predict that the original, backup and restored versions should match the protected reference, while the mutation copy should mismatch. Keep these predictions separate from observations.

1. Obtain the synthetic G fixture in `inbox/` using the module-approved route. Confirm the exact files and workspace scope before copying.
2. Create a new `dataset/` and four child folders (`config`, `data`, `docs`, `media`) through the GUI. Copy the exact known files to their manifest-relative paths. Preserve inbox contents. Do not use cut, links, shortcuts or existing destination folders. Stop on overwrite prompts or unknown entries.
3. Inspect all four directories and nine known files; record the complete actual tree and exact byte lengths. Compare to the supplied manifest. Check known CSV/JSON/YAML content in a trusted plain-text viewer and selected media properties where supported. Never open arbitrary CSV in spreadsheet software or load unknown YAML.
4. Hash each of the nine exact regular files one at a time. Record each actual result and compare against the expected digest. If all checks pass, create new `evidence/baseline.tsv` outside the dataset (three fields per row in sorted path order). Record provenance and scope separately. If any check fails, stop, document and seek an approved fresh fixture rather than editing the reference.
5. Create a new `backup/`, copy the complete `dataset/` into it, producing `backup/dataset/...`. Confirm its actual tree and each size/hash independently against the baseline. The backup must be a real separate copy, not links or an alias. Do not proceed if verification fails.
6. Create a new `mutation/` and copy only `dataset/docs/notes.txt` into it. Verify its initial byte length/hash before changing it. Edit only `mutation/notes.txt`: append `!` before the final LF where possible. Use a plain-text editor and preserve UTF-8; if the editor changes other bytes, record that fact rather than forcing a match. Reinspect size and calculate actual SHA-256; a changed digest relative to the original is expected. A failed or unchanged edit is not evidence of a controlled mismatch; do not fake it. Recheck original and backup notes and retain the baseline unchanged.
7. Confirm the original dataset and backup still have the required tree, sizes and matching digests. Create a new `restored/` and copy `backup/dataset/` into it to form `restored/dataset/...`. Confirm the source is the backup and destination is new and empty; the original remains untouched. Do not create a simulated disaster by deleting originals.
8. Inspect the restored tree independently. Check every expected path and object type, no unexpected entries, nine files, per-file sizes and SHA-256 values. Verify selected trusted data structure and readability. Reconcile restored CSV and JSON row count and total and YAML contract. Record media observations only when supported. If any required check fails, mark the result failed or pending and preserve evidence; do not silently skip a file.
9. Close viewers and record the final result, scope, selected route, remaining unknowns and remediation. Keep the original, backup and baseline until restoration and documentation are complete. If uncertain about cleanup, leave the bounded workspace in place. Do not use recursive deletion or remove important data.

Repeat the independent process with a fresh Case I only when instructed in the laboratory sequence; P uses a fresh project case. The theory lesson previews the workflow, not permission to skip the guided lab, independent practice or project gates. The actual restore is required at module level even if archive or platform-specific observations are paper-only.

### 10.4 Evidence worksheet (blank learner record)

Do not fill an O field from the canonical or author-verified values. Add one row per expected path and per checkpoint. Use the exact relative path from the dataset root. For all four phases, record any unexpected path separately. For the mutation only, explicitly use the note under the separate mutation folder and compare against the original note reference.

| Field | Learner entry |
|---|---|
| Case, route and root alias | |
| Date/timezone and OS/tool version | |
| Preflight available space, scope and safety checks | |
| Reference provenance, case, algorithm and expected root | |
| Dataset inventory count and logical bytes (O) | |
| Backup source/destination, inventory and verification (O) | |
| Mutation before and after size/digest (O) | |
| Original and backup note rechecks (O) | |
| Restore source/destination, inventory and verification (O) | |
| CSV rows/sum and JSON/YAML reconciliation (O or U) | |
| Selected media readability/properties (O or U) | |
| Unexpected paths, errors, failed checks and hypotheses | |
| Final result, limitations and follow-up | |

| Phase | Relative path | Expected B (S/C) | Actual B (O/U) | Expected SHA-256 | Actual SHA-256 (O/U) | Type / comparison result |
|---|---|---:|---:|---|---|---|
| Original | `docs/notes.txt` | 9 | | From G reference | | |
| Backup | `docs/notes.txt` | 9 | | From protected baseline | | |
| Mutation | `notes.txt` | 10 intended | | Original digest, mismatch expected | | |
| Restored | `docs/notes.txt` | 9 | | From protected baseline | | |

Expand the original, backup and restored phases to all required paths. Do not interpret the four example rows as a complete record. Use a separate mismatch ledger with expected versus observed values, action taken, and outcome. A copy operation reporting success is not equivalent to completing the ledger.

### 10.5 Supplied successful reference outcome (V, not O)

A controlled author test using the roadmap's fixed Case G byte generator and fresh Linux scratch directories confirmed the original, backup and restored directory inventories and all nine exact file sizes and digests. The restored CSV had two rows totaling 8 and the restored JSON matched. The separate mutation contained the intended 10-byte sequence, with the digest in §6.4. All 36 canonical reference path/length/digest rows across G, I, P and M were independently recalculated with two SHA-256 implementations. This is a reference test of synthetic payloads, not an observation of your machine, a native Windows/macOS test or a disaster recovery experiment. Selected media decoding was covered in Lesson 11; the current test checks those files' exact digests, not a new end-to-end multimedia application restart. Record your own results and limitations.

## 11. Troubleshooting and engineering trade-offs

A mismatch should trigger a controlled diagnosis, not a blind retry, a permission relaxation or an attempt to "repair" the source. Identify the failed comparison first, then distinguish direct observations from plausible causes.

| Observation | Safe diagnostic interpretation | Appropriate next step |
|---|---|---|
| File name and length match; digest differs. | Candidate bytes or measurement/reference differ. | Reconfirm exact path, algorithm and reference version; inspect only trusted bytes; document failure. |
| Note grew by one byte after edit. | Size change observed; the intended exclamation or newline conversion may explain it. | Compare actual bytes/digest where possible; do not infer exact edit from size alone. |
| G CSV opens and parses, but JSON total is wrong. | Semantic contract fails even if each file is syntactically valid. | Record the discrepancy; select the correct trusted version, do not silently alter totals. |
| All checked hashes match, but one required path is absent. | Verification incomplete. | Record missing path and stop; do not claim full recovery. |
| Restored note matches but an extra file is found. | Exact-tree contract fails. | Preserve evidence, stop and investigate scope; do not delete unknown files. |
| Hash command reports access denied or read error. | No valid digest observation for that file. | Stop, record U/error, use approved alternative; do not broaden permissions. |
| All restored files match but the application cannot start. | Byte-level restore passed; required dependency or runtime capability may be missing. | Distinguish content verification from application recovery; identify missing dependency separately. |
| Same-disk backup verified. | Content recovery verified for this controlled test. | State common failure domain; do not infer device-loss resilience. |

### 11.1 Engineering applications

- Data engineering: compare input artifacts to a declared manifest before parsing, then check row counts, field types and cross-file semantic requirements. Immutable version references help avoid training on silently altered input.
- ML engineering: associate model checkpoint, configuration, tokenizer and dataset version; verify each required dependency instead of assuming a checkpoint digest proves reproducibility.
- MLOps and deployment: verify release artifacts before publication, retain recovery versions and test restoration in a safe separate environment. Artifact signatures can add provenance evidence, but content checks and runtime compatibility still matter.
- Infrastructure operations: balance backup retention, storage cost, recovery accessibility, failure isolation and verification effort. Redundant storage and snapshots may complement independent backup strategies rather than replace them.
- Multimodal AI: compare exact encoded media bytes for artifact fidelity and check dimensions, codec support and sample properties for functional readability. Lossless re-encoding may preserve decoded samples while changing a file's digest.

Hashing requires reading data and computational work. For a hypothetical serial scan of 100 MiB at an effective 50 MiB/s, the ideal scan time is `100 / 50 = 2 s`, with startup, competing workload, caching and other costs omitted; this is a paper model, not a benchmark. A manifest can accelerate comparisons if trusted and current but requires storage and provenance control. Backup copies consume capacity; retention improves historical coverage but increases storage and management overhead. A recovery design trades off read/write overhead, restore latency, failure independence and recovery completeness. Never extrapolate these small teaching examples to a production SLA or assume a particular physical throughput.

## 12. Common misconceptions

| Incorrect claim | Correction |
|---|---|
| SHA-256 is 256 bytes. | It is 256 bits, 32 binary bytes, or 64 hex digits. |
| A hash is an encryption of the file. | A digest is not reversible ciphertext or a confidentiality mechanism. |
| Every distinct file must have a distinct hash. | Collisions are possible in a finite output space. |
| CRC32 and SHA-256 are equally appropriate for adversarial verification. | CRC32 is not designed as a cryptographically collision-resistant function. |
| A match against any downloaded manifest proves authenticity. | Trust and provenance of the manifest are essential. |
| Hashes include file ownership and timestamps. | An ordinary file-content hash covers the bytes fed to it, not separate filesystem metadata. |
| A copy and a hard link are equivalent backups. | Hard links share the same underlying file object and mutation risk. |
| RAID or sync replaces independent backups. | Redundancy and replication do not necessarily preserve independent recoverable history. |
| A backup job succeeded, so restoration must work. | Recovery depends on accessibility, completeness and a verified procedure. |
| A 100% file-hash match means the entire application is recoverable. | Expected path set, metadata, semantic consistency, dependencies and recovery scope still matter. |
| Journaling replaces backups. | Filesystem recovery is not recovery from device loss or all logical mistakes. |
| Paper test results can count as learner observations. | Only actual observed actions and outputs are O. |

## 13. Independent exercises (closed notes)

Complete these before viewing the key. Use paper for unsafe or unavailable scenarios. Label every input and result S, C, D, O, I or U as appropriate. Exercises 17–18 require actual work in a safe environment; no invented measurement.

1. Explain the difference between byte-level integrity, structural validity and semantic correctness using a CSV whose total is wrong.
2. Compute the weak sum-modulo-256 checksum of `AB`, `BA` and `AC`; identify the collision and explain the limitation.
3. Convert CRC32 and SHA-256 digest lengths to bytes and hex digits. State the text size of a 64-character ASCII digest field.
4. Write the exact hex input for `abc` without newline and the empty-input length. State the supplied SHA-256 references and explain why a newline matters.
5. State the CRC32 known vector input and result, and explain why the variant must be specified and why CRC is not authentication.
6. Explain collision possibility without claiming that a matching SHA-256 digest is worthless. Distinguish collision from same-input determinism.
7. Explain why replacing both the artifact and its unprotected manifest can defeat naive verification. Distinguish hash, encryption and signature.
8. Draw the expected-versus-observed hash flow; name three non-byte properties that are not established by a hash alone.
9. A dataset expects `a.txt` 3 B and `b.txt` 5 B. `a.txt` verifies and `b.txt` is absent. Calculate total expected payload, file coverage and byte coverage, and decide the result.
10. In G, compute total logical bytes from the manifest and expected file count. Suppose only the 9 B note fails and all other expected paths pass. Calculate verified file and byte coverage to two decimal places. Can the restore pass?
11. Explain why two matching files at wrong relative paths, and an unexpected extra file alongside all nine correct files, each fail the exact-tree contract.
12. Compare the original G note and intended mutation byte sequence, length and digest. Explain why matching displayed text or matching lengths cannot replace hash verification.
13. Explain the limitations of ordinary copy, synchronization, RAID and snapshots as independent backup strategies. Identify a failure domain shared by two directories on one device.
14. For the Sunday full and Monday/Tuesday change scenario, calculate both chain sizes and storage when the two differentials are retained. List restore dependencies.
15. Classify these failures: untrusted publisher; unavailable backup key; wrong file bytes; data lost on power failure; missing required tokenizer during restore. Relate each to the five concepts in §9; multiple concerns may coexist.
16. In the supplied 10:00/10:20/10:50 scenario, calculate recovery-point gap and illustrative recovery time. Explain why neither is an actual measured RPO/RTO guarantee.
17. In the guided or approved reduced-route case, obtain actual hashes for at least two content types, detect a controlled mutation in a separate note copy, and verify that the original and backup notes still match the baseline. Record all actual results, sizes and paths using the worksheet. State what you cannot verify.
18. Restore from the verified backup to a new empty separate destination; independently check exact expected inventory, logical sizes, all actual hashes and selected semantic/readability requirements. Document failure or success and limitations. Explain why a successful same-disk recovery test does not establish disaster recovery.

## 14. Answer key and remediation

1. Byte integrity asks whether the bytes match the trusted reference. Structural validity asks whether required fields/records parse and satisfy structure. Semantic correctness asks whether the data meets the declared rule; a CSV whose counts do not match the required JSON total fails that rule even if syntax is valid.
2. `AB = 65+66 = 131`; `BA = 66+65 = 131`; `AC = 65+67 = 132`. First two collide despite different order. This weak algorithm cannot distinguish them; never use it for course verification.
3. CRC32: `32/8=4 B`, `32/4=8` hex digits. SHA-256: `256/8=32 B`, `256/4=64` digits. A 64-character ASCII field occupies 64 B, before TSV overhead.
4. `61 62 63`, length 3 B; empty length 0 B. `abc`: `ba7816bf8f01cfea414140de5dae2223b00361a396177a9cb410ff61f20015ad`. Empty: `e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855`. A newline contributes another byte in LF encoding and is not in either known vector. Look up the supplied values rather than treating memorization of 64 hex digits as engineering mastery.
5. ASCII `123456789` (9 B, no LF): CRC-32/ISO-HDLC `CBF43926`; variants differ in algorithm parameters. CRC is designed for accidental-error detection rather than adversarial security.
6. There are finitely many 256-bit outputs but more possible sufficiently long input sequences, so some distinct sequences collide. A sound modern cryptographic hash is designed to make useful collision/substitution attacks computationally difficult. Matching digests with a trusted reference are strong practical evidence; hashing the same exact bytes deterministically is not a collision.
7. The new untrusted manifest can describe substituted bytes exactly, so matching it does not establish the intended reference. Keep reference provenance and protection. Encryption targets confidentiality; a hash summarizes bytes; a verified signature can add authenticity/integrity with trusted key identity.
8. Expected bytes -> trusted digest; candidate bytes -> observed digest; compare using the same algorithm. Also compare paths, sizes, exact object types and scope. Non-byte properties include ACL, mtime, file ID and path identity.
9. `8 B`, `1/2×100%=50%`, `3/8×100%=37.5%`. Incomplete restore; failure under the full contract.
10. `3977 B`, 9 files. Verified paths 8, verified expected bytes `3977−9=3968 B`. File coverage `8/9×100≈88.89%`; byte coverage `3968/3977×100≈99.77%`. Neither meets the full restore contract. If data outside the assumed paths is unexpected, fail on that too.
11. Path locations are part of the intended structure. Matching content under swapped names is insufficient. Extra paths also fail even if the nine expected files independently match; do not delete the extra path to conceal the failure.
12. Original `47 3A 20 63 61 66 C3 A9 0A` (9 B); mutation `47 3A 20 63 61 66 C3 A9 21 0A` (10 B). Compare against §6.4 digests. An editor can display equivalent glyphs despite different encoding/newline bytes. Equal size does not guarantee equal content.
13. Same-disk copy shares the device failure domain; sync may propagate errors; RAID only tolerates specified failures and is not history; snapshots may share storage and access. Use retained, independently accessible versions appropriate to the failure model and test restore. Exact mechanism features vary.
14. Full + Monday incremental + Tuesday incremental = `100+8+5=113 MiB`; full + Tuesday differential = `100+13=113 MiB`; retaining both differentials = `100+8+13=121 MiB`. Incremental depends on the relevant ordered chain, differential on selected full + latest relevant differential, under the stated disjoint-change assumptions.
15. Untrusted publisher: authenticity; unavailable key: availability and recoverability; wrong bytes: integrity; data lost on power failure: durability; missing tokenizer: recoverability and possibly application availability. State that these can overlap; classify the evidence instead of using a single vague "bad file" label.
16. Recovery-point gap 20 minutes, illustrative restoration interval 30 minutes. Targets and failure model determine whether requirements are met; these times are supplied paper inputs, not actual measurements. A 15-minute RPO target fails the example gap.
17. No universal learner output exists. Compare actual values against the declared reference. For exact G note bytes, expect the baseline 9 B digest and intended mutation 10 B digest from §6.4; confirm actual mutation and original/backup equality. If editor produces a different mutation, verify changed bytes/digest honestly and record cause as hypothesis unless observed. Without actual safe hashes and mismatch, live criterion remains pending.
18. Expected exact G tree: four immediate child folders and nine files totaling 3977 B; each actual digest must match its protected reference; CSV/JSON/YAML must reconcile, supported media observations recorded. Reduced route must meet its own declared baseline and permitted minimum. All required checks are mandatory. A source copy in the same sandbox does not protect against device or common-account loss, and not all metadata/dependencies are checked. Without a live separate-destination restore, gate remains pending.

Remediation: for byte or digest mistakes revisit Lesson 09 and §4–6; for path/alias errors revisit Lessons 01, 02 and 06; for semantic failures revisit Lesson 10; for archive mistakes revisit Lesson 12; for durability versus recoverability revisit Lessons 13–14. Correct paper reasoning first. A failed practical attempt must retain its discrepancy record; restart with a fresh approved bounded case only after checking scope, not by overwriting a prior baseline.

## 15. Mastery and completion criteria

Score each criterion 0 (cannot explain or perform), 1 (needs hints or has incomplete evidence), or 2 (independent and accurate). Core rows require 2; all required safety and practical gates must pass. Paper reasoning, supplied results and author verification are not substitutes for actual live evidence. An unavailable practical gate is pending, not failed by default and not passed. Record the reason and revisit with a safe route.

| Competency | Required independent evidence | Depth |
|---|---|---|
| Exact byte representation and digest length | Explain known vectors, SHA-256 lengths and CRC variant/limitations. | M |
| Hash reasoning and trust | Distinguish collision, match evidence, unkeyed hash, encryption and signature; identify untrusted reference failure. | M |
| Inventory and manifest | Correct exact paths/types/counts/sizes/digests, sorted manifest, provenance and no extra entries. | M |
| Mismatch interpretation | Solve 50% coverage example, preserve reference and explain same-size/content distinctions. | M |
| Actual hash comparison | Real hashes of at least two safe content types, controlled mutation mismatch, verified original and backup notes. | M |
| Live verified recovery | Separate backup and restore destinations, all expected inventory/size/digest checks and selected semantic/readability evidence. | M |
| Recovery limits | Explain integrity/authenticity/availability/durability/recoverability; distinguish redundancy, snapshot, sync and independent backup. | M |
| Safety and evidence | No original modification, no unknown data/links, no fabricated O, limits observed, errors and U recorded. | M |
| Backup strategy terminology | Explain full/incremental/differential and RPO/RTO as objectives, not observed guarantees. | A |

Revisit independently after 24 hours and one week; record scores and any missing evidence in learning-notes. Complete the guided and independent laboratory files and subsequent project and module-review gates in their scheduled order. Passing the theory is not passing the module. Final module acceptance requires the separate project, formative and mastery thresholds in the module roadmap; do not redefine them here or mark them complete from this lesson.

## 16. Summary and next scheduled file

A hash is a compact deterministic result over exact bytes. CRC32 is appropriate for accidental error detection; SHA-256 supplies strong evidence of byte equality against a trustworthy reference, without absolute uniqueness, provenance or confidentiality guarantees. A manifest associates exact relative paths with logical sizes and digests. Verified restoration requires a complete tree, matching byte evidence, relevant semantic/readability checks and explicit limits. Backups must be recoverable and appropriately independent for their failure model. Neither a copy, RAID, sync, journal nor snapshot automatically supplies a complete recovery strategy.

This concludes the 15 theoretical lessons. Next: [Labs/README.md](Labs/README.md), the laboratory orientation and safety/setup gate, followed by the guided and independent practical activities. Do not advance until the scheduled instruction and safe preflight are available.
