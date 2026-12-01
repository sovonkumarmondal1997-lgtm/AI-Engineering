# 12 — Lossless, Lossy Compression and Archives

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C03-Operating Systems, Runtimes and Virtualization/`  
**Module:** `10-Filesystems-Files-and-Data-Formats/`  
**Lesson:** 12 — Lossless, Lossy Compression and Archives

## 1. Introduction and purpose

Suppose you have a dataset containing text records, configuration files, images and recordings. You need to transfer it to another computer without losing information, preserve the directory structure, and verify that the receiver recovered the original files. Sending each file individually is inconvenient, and some of the stored bytes may be represented more compactly.

**Compression** is the process of representing information with fewer bits or bytes when the representation and input permit it. **Archiving** is the process of packaging files, their names, directory relationships and possibly metadata into a common container. These operations solve different problems. A package can be uncompressed, a compressed stream can contain only one file's bytes, and a compressed archive can combine both operations. None of these operations automatically establishes authenticity, recovery readiness or security.

Consider a machine learning pipeline with two inputs: an exact numerical CSV dataset and a set of photographic images. The CSV must preserve the original values, quoting and encoding if byte fidelity is required. Photos might tolerate some changes to their numerical pixel values for a particular downstream task, but that must be evaluated rather than assumed. Applying the same compression policy indiscriminately can damage a dataset or waste resources. Likewise, a small archive may contain unexpectedly large expanded data or unsafe entry names. Knowing how to inspect, bound and verify recovery matters as much as knowing how to calculate savings.

This lesson builds a foundation for storage planning, dataset delivery and reproducible engineering artifacts. It does not teach codec development, entropy mathematics, production archive extraction, filesystem repair or disaster-recovery architecture.

## 2. Prerequisites, learning objectives and study methodology

### 2.1 Prerequisites

| Earlier material | Recall before starting |
|---|---|
| Module 02 — Number Systems and Digital Data Representation | Bits, bytes, KiB/MiB and kB/MB, decimal rates and basic arithmetic. |
| Module 06 — Storage Devices and Data Persistence | Logical size is not allocated storage; redundancy is not an independent backup. |
| [Lesson 01](01-files-directories-and-directory-trees.md) | File payloads, directories and relative inventory paths. |
| [Lesson 02](02-absolute-relative-paths-and-working-directory.md) | Lexical path simplification is not actual safe object resolution. |
| [Lesson 03](03-file-names-extensions-hidden-files-and-case-sensitivity.md) | Extensions are hints; case collisions may occur. |
| [Lesson 06](06-inodes-hard-links-and-symbolic-links-intuition.md) | Links, aliases, target paths and independent copies. |
| [Lesson 09](09-text-versus-binary-files-and-line-endings.md) | Exact bytes, character encodings, BOM and newline differences. |
| [Lesson 10](10-csv-json-yaml-and-plain-text-format-awareness.md) | Syntax, structural and semantic validation. |
| [Lesson 11](11-images-audio-and-video-as-digital-data.md) | Raw versus encoded multimedia payloads, codecs and containers. |

**Entry diagnostic (closed notes):** (1) Convert 1 MiB to bytes. (2) How many bits are in 12 MB? (3) Is 8 Mb/s equal to 8 MB/s? (4) If two files have identical lengths, are their bytes necessarily identical? (5) Is a hard link an independent backup? (6) Does `../` in an archive entry require a safety decision before extraction?

**Key:** (1) 1,048,576 B; (2) 96,000,000 bits; (3) no, 8 Mb/s = 1 MB/s under decimal units; (4) no; (5) no; (6) yes, reject under the module policy. Correct all six before continuing; this is supplemental lesson readiness, not a new module-level gate.

### 2.2 Learning objectives

By the end, independently:

- Explain redundancy, representation, compression and decompression, including why not every input becomes smaller.
- Distinguish lossless byte reconstruction, lossless sample reconstruction and lossy approximation; identify appropriate use cases and failure modes.
- Trace a simple count-symbol example without implementing a compression algorithm.
- Calculate original size, package size, ratio, savings, percentage reduction, compressed percentage and ideal transfer time using explicit units.
- Compare ZIP, TAR, GZIP and TAR.GZ, including archive entries, directory structure, metadata, stored versus compressed members and tool compatibility.
- Explain why archive overhead, prior encoding, data distribution, CPU work and I/O affect practical engineering outcomes.
- Recognize unsafe paths, duplicate or case-colliding names, links, special entries, encryption, nested archives, excessive expanded size and overwrite risks before extraction.
- Inspect and optionally recover a tiny self-created Case G ZIP into a new destination, verify the allowed file set, byte lengths, SHA-256 and required readable structure, or complete the supplied paper alternative.
- Distinguish an observed compression measurement from a supplied scenario or author verification, and distinguish a successful local archive round trip from an independent backup or disaster recovery guarantee.

### 2.3 Method and conventions

Study theory, draw the mechanisms, solve each numerical example before reading its solution, perform a safe activity or paper fallback, record assumptions and evidence, then attempt the independent exercises. Record mistakes and retests in [learning-notes.md](learning-notes.md). Read the module [README.md](README.md) before practical work.

Evidence labels: **S** supplied scenario/fixture, **C** calculated expectation, **D** documented fact, **O** your own observation, **I** inference, **U** unknown/unavailable, **V** author verification (not your observation). Mastery depth: **M** independently master, **A** explain at awareness level, **D (depth)** defer implementation. Compression calculations and safety decisions are M. Advanced compression implementation, entropy, codec tuning and production hardening are deferred. Mathematical variables `O` and `C` in section 5 are sizes, not evidence labels.

## 3. Compression fundamentals

### 3.1 Bytes, representation and redundancy

A regular file has logical contents: an ordered byte sequence. A byte may encode a letter, part of an image sample, an integer field, a compressed token or another value depending on the format. A representation specifies how those values are encoded. Compression changes a representation, rather than simply renaming its file or moving it into a directory.

**Redundancy** means predictable or repeated structure in data that can sometimes be represented with fewer bits. For example, a text log might repeat the same timestamp prefix many times, a flat-color image might have many similar pixel samples, and a recording of silence might contain repeated sample values. A compact encoding can exploit such structure. A decoder needs the encoding rules to reconstruct the represented data.

```text
Original byte sequence
      | encoder (uses a declared representation)
      v
Encoded representation + any required format information
      | decoder (understands that representation)
      v
Recovered bytes or represented values
```

This is an educational model. Actual formats contain their own headers, dictionaries, tables, block structures, checksums, or other metadata; not all encoders use all of these. The stored length includes this overhead. Compression may take place in an application, an archive utility, a storage engine or a filesystem; this lesson concerns file/stream and archive compression rather than transparent filesystem implementation.

Information content and byte count are related but not interchangeable. A sequence with predictable structure may allow a shorter representation, while an already-compressed stream may have little exploitable structure left for another general-purpose compressor. Random-looking bytes are not automatically encrypted or meaningless, and a large file is not automatically compressible. A compressor cannot guarantee a fixed reduction for every dataset.

### 3.2 Worked educational count-symbol example (lossless)

Assume each character below is represented by one ASCII byte. The input is exactly `AAAAABBB` with no newline or header.

```text
A A A A A B B B             8 original bytes
|---------| |---|
    5 A       3 B
       -> (5,A) (3,B)       4 bytes in the teaching encoding
       -> A A A A A B B B   8 reconstructed bytes
```

Assume each count is one unsigned byte, each symbol is one byte, pairs appear in sequence, and the decoder already knows these rules. The count is a numerical byte (5 = hex `05`, 3 = hex `03`), not the ASCII characters of the written parentheses and commas. ASCII `A` is hex `41`; `B` is hex `42`. Under this educational representation, the four bytes are `05 41 03 42`. The decoder reads count 5 followed by `A`, outputs five As, then reads count 3 followed by `B` and outputs three Bs.

- Original: 8 B.
- Encoded: 2 pairs × 2 B/pair = 4 B.
- Savings: 8 − 4 = 4 B.
- Ratio: 8/4 = 2:1.
- Reduction: 4/8 × 100% = 50%.

Now use `ABABABAB`. It contains eight runs of one symbol each. The same illustrative scheme would need 8 pairs × 2 B = 16 B. It expands the original 8 B by 8 B (100%). Neither result includes any real-format header or overhead. This is a paper model of run-length encoding intuition, not an implementation of ZIP, DEFLATE, PNG or any actual file standard. A practical format must also define maximum counts, malformed-data behavior, framing and resource limits; these are deferred.

### 3.3 Why every input cannot shrink

There are 256 possible values for each byte. Consider all possible one-byte inputs: 256 distinct sequences. The only zero-byte sequence is the empty sequence. If every one-byte input had to compress to zero bytes, the decoder would receive the same representation for 256 different originals and could not decide which one to reconstruct.

More generally, there are fewer distinct shorter byte strings than all strings of a fixed larger length. An exact decoder must distinguish its possible inputs, including any side information needed to reconstruct them. Therefore a fixed lossless scheme cannot shorten every possible input. Some inputs remain the same size or grow. This simple counting argument is sufficient at this stage; detailed information theory is not required.

### 3.4 Compression is not other data operations

| Operation | Purpose | Does it guarantee smaller logical bytes? |
|---|---|---|
| Compression | Encode information compactly where possible | No. |
| Archiving | Package entries and associated metadata | No. |
| Encryption | Protect confidentiality with a key and defined cryptographic scheme | No. |
| Hashing | Compute a fixed-size digest for comparison | No reconstruction; not a replacement for the data. |
| Renaming | Change a namespace entry | No conversion of payload. |
| Copying | Reproduce data in another logical object | Usually preserves logical bytes; storage allocation may differ. |

Compression is not an encryption mechanism. A compressed archive may expose its file names and contents to an appropriate tool. An encrypted archive is outside the practical profile for this module. A checksum is not a compression format: a 32-byte SHA-256 digest cannot be decoded into an arbitrary original file.

## 4. Lossless and lossy compression

### 4.1 Lossless compression (M)

A lossless encoder preserves enough information that a compatible successful decoder can reconstruct the input exactly within the stated representation. If `x` represents the input byte string, `E` is the lossless byte encoder and `D` the corresponding decoder, then the required property is:

`D(E(x)) = x`

Here the equality is exact byte equality for a byte compressor. This assumes valid, intact compressed data, the required decoding parameters or dependencies, and correct implementations. A corrupted or incompatible stream may fail to decode.

Use lossless byte compression for source code, CSV, JSON, YAML, binary model artifacts, records that must be retained exactly and any other files whose exact bytes are part of the contract. ZIP's stored and losslessly compressed entries can preserve file payload bytes on recovery; metadata preservation is a separate question. For media, specify what is preserved: PNG is lossless for its supported represented raster sample values, and FLAC for represented audio samples under its format. Re-encoding a PNG or converting WAVE PCM to FLAC and back can preserve the relevant samples while producing different file headers, metadata or encoded bytes. That is not the same as reconstructing an original PNG or WAVE **file** byte-for-byte. To preserve original encoded files exactly, package their existing bytes with a lossless byte compressor or copy them intact.

### 4.2 Lossy compression (M)

A lossy encoder reduces representation size by discarding, coarsening or approximating some information in a controlled way. Its decoded representation may be acceptable for a particular purpose but is not generally an exact reconstruction of the original input samples or bytes.

```text
Original represented samples
       | lossy encoding (some distinctions no longer retained)
       v
Compact encoded representation
       | decode
       v
Approximate reconstructed samples
```

For example, imagine two input numerical values 101 and 103 are both rounded to 100 by a hypothetical coarse encoder. The decoder receives 100 and cannot uniquely determine which input produced it. The example illustrates irreversibility of an approximation; it is not a description of how JPEG or MP3 implements compression. Typical photographic JPEG workflows and MP3 audio use lossy coding. Some codec families support multiple modes, so do not infer every encoding choice from a suffix or family name.

For photographic previews, streaming media and other applications tolerant of some approximation, lossy encoding can be useful. But in a machine learning dataset, clinically relevant details, faint text, acoustic cues or small object boundaries may matter. Evaluate quality against downstream requirements and keep exact source artifacts where required. A file that looks acceptable to a person can still have altered numerical values that affect an algorithm.

### 4.3 Lossless versus lossy comparison

| Dimension | Lossless | Lossy |
|---|---|---|
| Decoded result | Exact input within its specified representation | Approximation of input values in general |
| Suitable when | Exact data, reproducibility and auditability matter | Task allows measured approximation |
| Compression effectiveness | Depends on redundancy and overhead | Depends on quality settings, data and codec; not guaranteed smaller for every case |
| Repeated encoding | Lossless decoding preserves represented input; encoded bytes may differ after re-encoding | Repeated decode/re-encode can add degradation |
| Example | ZIP DEFLATE for file bytes, PNG raster, FLAC audio samples | Typical JPEG photos, MP3 audio |
| Validation | Compare exact bytes or samples according to contract | Measure appropriate quality/semantic criteria; original bytes not expected to match |

Ordinary file copying does not itself perform lossy re-encoding. A copied MP3 remains the same encoded bytes if the copy is exact. Opening an MP3 and exporting a new lossy version may alter its representation. Do not deliberately re-encode the module media fixtures: lesson calculations use supplied properties and optional archive recovery only.

### 4.4 Already-compressed files and overhead

In a dataset containing CSV, text, PNG, MP4 and WAVE files, different inputs may compress differently. Text may have repetition, silence in PCM may contain repeated values, and an MP4 may already be efficiently encoded. No individual filename can establish the actual compression result. A lossless compressor applied to an encoded media file preserves its encoded bytes if the round trip succeeds; it does not automatically decode or improve the media.

A small compressed representation can grow once headers, entry names, checksums, timestamps, directory records or other required structures are included. For a large collection, overhead per member may be important. The correct comparison for a package delivery decision is the total input logical payload versus the full package logical length, including overhead. Disk allocation may differ and is not substituted for this measurement.

## 5. Mathematical foundations and worked calculations (M)

### 5.1 Notation and units

Let `O` = original logical input bytes and `C` = compressed logical output bytes (or full archive logical length for package analysis). For multiple regular input files, `O` is the sum of their lengths counted once per intended entry under the module's no-links policy. It is not the free space, allocated disk usage or total physical-device capacity.

| Quantity | Formula | Interpretation |
|---|---|---|
| Original size | `O = sum of included logical file lengths` | Input bytes |
| Saved bytes | `S = O − C` | Positive savings, zero unchanged, negative expansion |
| Compression ratio | `O/C : 1`, with `C > 0` | Original-to-compressed convention |
| Percentage reduction | `(O − C)/O × 100%`, with `O > 0` | Negative means expansion |
| Compressed percentage | `C/O × 100%`, with `O > 0` | Can exceed 100% |
| Recovered size from ratio `r` | `C = O/r`, for `r > 0` | Exact if the ratio is exact and result is an integral byte count |
| Ideal transfer time | `t = 8 × B/R` | `B` = payload in bytes, `R` = bit/s, `t` = seconds |

For the four required examples below `O > 0` and `C > 0`. If `O = 0`, percentage reduction and compressed percentage are undefined; report actual lengths. If `C = 0`, do not divide by zero for a ratio. For arbitrary input, not all ratios represent feasible integral byte counts; label estimates and rounding. In formula explanations, the suffix `:1` is a ratio notation, not another arithmetic operation. Industry sources sometimes express the inverse ratio; always state the convention.

`B` is byte, `b` is bit, 1 B = 8 bits, 1 MB = 1,000,000 B, 1 MiB = 1,048,576 B, 1 Mb/s = 1,000,000 bit/s. Use bytes or a common unit throughout a ratio. Do not divide by a size in MiB and a size in MB without converting. The 100 in percentage expressions converts a fraction to percent; percentage reduction plus compressed percentage equals 100% when `O > 0`.

### 5.2 Required example 1 — 12 MiB to 3 MiB

S: original = 12 MiB; compressed = 3 MiB. C:

1. Original bytes: `12 × 1,048,576 = 12,582,912 B`.
2. Compressed bytes: `3 × 1,048,576 = 3,145,728 B`.
3. Saved bytes: `12,582,912 − 3,145,728 = 9,437,184 B = 9 MiB`.
4. Ratio: `12/3 = 4:1`.
5. Reduction: `(12 − 3)/12 × 100% = 75%`.
6. Compressed percentage: `3/12 × 100% = 25%`.

Interpretation: output uses one quarter of the original length; three quarters of the input length is saved. This is not a guarantee about another dataset or physical allocation.

### 5.3 Required example 2 — 100 B packaged as 140 B

S: original = 100 B; package = 140 B. C:

1. Savings: `100 − 140 = −40 B`.
2. Ratio: `100/140 = 5/7 ≈ 0.7143:1`.
3. Reduction: `−40/100 × 100% = −40%`.
4. Compressed percentage: `140/100 × 100% = 140%`.

The package is 40% larger than the original payload. Overhead, compression framing or unsuitable input may explain expansion; the calculation alone does not establish which cause occurred. A package may still be useful because it groups and identifies files.

### 5.4 Required example 3 — ideal transfer time

S: network payload rate is 8 Mb/s (decimal); original payload is 12 MB (decimal); compressed payload is 3 MB. Assume constant effective payload rate, no protocol overhead, contention, latency or encode/decode time. C:

1. `R = 8,000,000 bit/s`.
2. Original transfer: `12,000,000 B × 8 bit/B / 8,000,000 bit/s = 12 s`.
3. Compressed transfer: `3,000,000 B × 8 / 8,000,000 = 3 s`.
4. Ideal transfer-time reduction: `12 − 3 = 9 s` (75% of the original ideal transfer time).

If compression and decompression added 11 s in a strictly sequential hypothetical workflow, the compressed route would take 14 s, longer than 12 s. If added work were only 2 s, the compressed route would take 5 s. These are supplied theoretical illustrations, not benchmarks. Real systems may overlap processing and transfers, use variable rates and perform additional verification. Do not measure network speed or run stress tests in this module.

### 5.5 Required example 4 — paper fallback 4096 B to 1200 B

S: `O = 4096 B`; `C = 1200 B`. C:

- Savings: `4096 − 1200 = 2896 B`.
- Ratio: `4096/1200 ≈ 3.4133:1`.
- Reduction: `2896/4096 × 100% = 70.703125%`.
- Compressed percentage: `1200/4096 × 100% = 29.296875%`.

No archive was created by solving this paper problem. Do not enter these values as a measured result for Case G.

### 5.6 Other worked reasoning: per-entry versus total package length

S: three files have original logical lengths 400 B, 600 B and 1000 B; compressed entry lengths are 100 B, 300 B and 1000 B. Assume 200 B of complete package overhead. C: `O = 400 + 600 + 1000 = 2000 B`. The entry compressed sum is `1400 B`. Complete package `C = 1400 + 200 = 1600 B`. Package savings = 400 B; ratio = 1.25:1; reduction = 20%. If you compare only the entry compressed sum, you get 30% reduction, which is not the package-level result. The overhead value is supplied, not a universal ZIP header size.

If 10,000 independent files each have 80 B of hypothetical per-entry overhead, that component is 800,000 B = 0.8 MB even before considering shared archive records. This illustrates why small files can have meaningful per-entry cost; it does not authorize creating a large fixture or benchmarking.

## 6. Archive formats and architecture

### 6.1 What an archive stores

An archive is a structured file or stream that groups entries. A member is an item represented inside the archive. Regular file entries typically contain a relative name, data and some metadata. Directory entries may exist explicitly, or paths can imply their parent directories. Formats may also represent links or special objects; this module excludes them. Packaging does not inherently reproduce every timestamp, ACL, owner, filesystem-specific flag or allocation property. Those properties depend on the format, producer, options, extractor, OS, privileges and destination filesystem.

```text
Original dataset/                  Archive entries (conceptual)
├── config/                       config/config.yaml -> file bytes + selected metadata
│   └── config.yaml               data/records.csv   -> file bytes + selected metadata
└── data/
    └── records.csv
```

The left tree is abbreviated; the right shows its two illustrative members. The actual case contains all nine declared files. A logical archive record name is not permission to write anywhere on the receiving system. Extraction must map allowed relative names to a verified destination, not blindly interpret entry names as trusted local paths.

### 6.2 Mandatory roadmap comparison

| Type | Meaning and safe interpretation |
|---|---|
| ZIP | Archive with multiple entries; can store without compression or compress individual entries, has metadata/CRC, different methods supported. |
| TAR | Serial archive of entries and metadata, commonly uncompressed by itself; can include links/special entries, which are excluded here. |
| GZIP | Compressed data stream format (RFC 1952); often used for one file/stream, may have concatenated members; not a directory-tree archive by itself. |
| TAR.GZ | TAR archive compressed as a GZIP stream; archiving and compression are separate operations. |

ZIP can contain both stored and compressed members; DEFLATE is a common lossless method. A ZIP archive includes structural records used to identify and locate entries. TAR serializes file/member headers and data; a TAR package by itself does not inherently compress its member data. GZIP is a compressed stream format with framing and an error-detection value; a GZIP file is not a general directory archive. TAR.GZ first represents a set of entries as TAR and then compresses that stream using GZIP. `.tgz` is a common filename convention for such a combination. Extensions alone do not prove format validity or safety.

```text
Multiple files -> TAR archive -> GZIP encoder -> TAR.GZ file
Multiple files -> ZIP archive with stored or compressed member data -> ZIP file
Single input stream -> GZIP encoder -> GZIP stream file
```

ZIP's member-oriented storage can make accessing an individual member convenient when supported by the reader. An ordinary compressed TAR stream may require decoding earlier portions to reach a later member; specialized indexes and formats exist but are deferred. The choice depends on compatibility, intended access pattern, metadata requirements, compression efficiency and receiver support. Do not create TAR or GZIP packages in this lesson; the module's optional live activity is restricted to one trusted ZIP.

### 6.3 Original archive workflow diagram

The following exact diagram is the roadmap's simplified workflow. The arrow from inspection to recovery is conditional: reject the package if any requirement is uncertain or violated.

```text
files + relative paths -> archive container (with metadata)
         | optional lossless compression
         v
new practice.zip -> inspect entries, sizes, types and destination
         | only if all allowed and bounded
         v
new zip-restored/ -> verify exact file paths, sizes, SHA-256 and readable structure
```

### 6.4 Integrity versus metadata and authenticity

CRC (cyclic redundancy check) is commonly used in archive formats to detect accidental corruption. CRC does not establish cryptographic authenticity; a modified archive can include a new matching CRC. SHA-256 computes a 256-bit digest (32 B, typically shown as 64 hex digits). Use a trusted, independently recorded baseline of each intended file to verify bytes after a round trip. Hashes are finite, so equality is strong practical evidence relative to the reference, not a mathematical proof of byte equality or proof of the source's identity. Exact direct byte comparison is also possible for these small known fixtures.

An archive can be syntactically readable and pass CRC while containing wrong files, a missing member, wrong dataset totals, different metadata or unexpected names. Required verification checks the exact expected paths, counts, lengths, trusted hashes and relevant readable/semantic structure. Metadata requirements must be specified and separately verified. Lesson 15 will develop integrity and recovery in more depth; do not treat a passing archive test as a complete backup strategy or proof of crash durability.

## 7. Safe archive handling and diagnostic reasoning (M)

### 7.1 Why extraction is security-sensitive

An extractor consumes compressed input, interprets paths and metadata, creates directories and files, and may allocate storage and memory. An archive can have a tiny compressed length but expand to very large data. It can also contain names that refer outside the intended destination or collide with existing files. The same hazards apply even if the filename is familiar, the data appears to be a ZIP, or the program offers a convenient extract-all action.

The module's rules are deliberately more restrictive than general-purpose archive specifications. Use only the self-created archive from the exact trusted synthetic fixture, never a downloaded, emailed, third-party, unknown or hostile archive. Do not construct a malicious archive to learn about its risks. Reject on paper instead.

### 7.2 Required rejection cases — paper only

| S entry or condition | Decision and reason |
|---|---|
| `../outside.txt` | Reject; parent traversal can escape the extraction root. |
| `/tmp/x` | Reject; rooted Unix-like path, not an allowed relative entry. |
| `C:\x` | Reject; rooted Windows drive-qualified path; disallowed in this profile. |
| Duplicate `data/records.csv` | Reject; ambiguous identity and overwrite risk even though the path is expected. |
| Symbolic link entry | Reject; a link may resolve elsewhere or later redirect an operation. |
| UNC name such as `\\server\share\x` | Reject; network/rooted location, not an allowed local relative entry. |
| `Data/records.csv` beside `data/records.csv` | Reject; unexpected spelling and potential case collision. |
| Hard-link or special object entry | Reject; not an independent regular file; may have unexpected semantics. |
| Encrypted member or nested archive | Reject; unsupported and outside this bounded module profile. |
| Declared total uncompressed length above 4 MiB | Reject; expanded-data limit exceeded, regardless of compressed size. |
| Expected-looking file name but unknown type or length | Reject; insufficient evidence to establish safe extraction. |
| Existing destination or unexpected object within it | Stop; do not overwrite, merge or delete. |

These are examples of conditions to **recognize and reject**, not archive contents to create or extract. Lexical normalization alone is not sufficient to prove containment: links, reparse points, filesystem naming rules and concurrent changes can change what a path actually refers to. The only live path list is the exact allowlist below. No discovery of arbitrary filesystem trees, automatic path repair, permissive extraction or testing of hostile concurrency is permitted.

### 7.3 Resource ceilings and preflight

Use a normal account, a private locally writable non-synced learning folder, stable filesystem and new unique `fs10-` case sandbox. Work only on the supplied synthetic data. Keep the original curriculum and all existing personal data untouched. Confirm actual source and destination paths visually, verify the sandbox has no symbolic links, junctions or reparse points in its relevant ancestry or data, and ensure no concurrent modification. Confirm the actual location is not a network share, production environment, system folder or shared directory. No administrator/root access, permission changes, formatting, mount changes, raw-device access or crash tests.

| Resource | Mandatory limit |
|---|---|
| Dataset (full canonical route) | Exactly 9 regular files; ≤1 MiB each; ≤4 MiB total. |
| Entire case workspace | ≤32 MiB logical contents, ≤100 created files, leave ≥128 MiB free. |
| Optional archive | One self-created ZIP; ≤4 MiB compressed length. |
| Declared expanded archive | ≤4 MiB total uncompressed; exact nine regular file entries, plus at most 10 expected directory entries if GUI uses them. The supplied helper uses no directory entries. |
| Actual recovery | Verify size bounds and exact paths; new empty destination; no unexpected file types, links, encryption, nested archives or duplicates. |
| Operations | One small foreground operation at a time; stop if beyond 30 s; no benchmark, stress test, parallel workers or installation. |
| Evidence | Sanitize paths, identifiers and personal information. No external upload of file contents. |

Preflight free-space minimum is not permission to consume that space: the workspace ceiling is independent, and ≥128 MiB must remain available during the activity. Reserve enough headroom for the tiny planned output before starting. The limits are procedural, not an enforced operating-system CPU/RAM sandbox; tool and interpreter overhead is platform-dependent. Stop if the tool cannot establish relevant facts or enforce the bounds, unexpected activity occurs, a privilege prompt appears, the destination already exists, or the source changes. Cancel normally if safe. Leave partial results isolated and record the failure; do not attempt repair of real storage or retry over existing files. Use the paper alternative instead.

## 8. Canonical Case G: archive input and reference manifest

### 8.1 Exact full-route input

Use the guided fixture from the module roadmap §6.2, organized according to §6.5. If the guided dataset has not yet been created and its baseline has not been verified, complete this lesson's paper analysis now and carry out the optional live ZIP activity at the guided lab. Do not create a separate conflicting dataset, invent missing media or alter original fixtures. The same nine relative names are used for G, I, P and M; contents vary for six files. This lesson uses G only. The three multimedia files are common, as explained in [Lesson 11](11-images-audio-and-video-as-digital-data.md).

```text
fs10-<unique>/
├── inbox/                    original fixture inputs, unchanged
├── dataset/                  verified full Case G input
│   ├── config/
│   │   └── config.yaml
│   ├── data/
│   │   ├── records.csv
│   │   ├── signature.bin
│   │   └── summary.json
│   ├── docs/
│   │   ├── notes.txt
│   │   └── repeat.txt
│   └── media/
│       ├── clip.mp4
│       ├── tile.png
│       └── tone.wav
├── evidence/                 protected baseline and sanitized evidence
├── practice.zip              initially absent; optional ZIP activity
└── zip-restored/             initially absent; new optional recovery destination
```

This is a practical case tree, not an addition to the curriculum project tree. Other case folders (`backup`, `mutation`, `restored`) are used by the separate required directory-copy workflow, not included in the archive.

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

The table contains S/V reference values from the canonical roadmap, not observations. The sum is `59 + 46 + 5 + 32 + 9 + 512 + 1591 + 79 + 1644 = 3977 B`. There are nine regular files and four child directories under `dataset`. No evidence, backup or restoration artifacts belong inside it. For a GUI-created ZIP with an explicitly declared single outer `dataset/` prefix, compare after accounting for exactly that expected prefix; no arbitrary rewriting of names is allowed. If the tool cannot establish entry names and types safely, use the helper or paper.

### 8.2 Example reference verification (V/C, not your result)

A controlled author test generated the exact canonical G bytes in a new temporary Linux case directory using the supplied fixture payload definitions and original ZIP helper. Python 3.13.5 produced these results:

| Quantity | Value | Evidence |
|---|---:|---|
| Input paths and sizes/hashes matching reference | 9/9 | V |
| Original logical payload | 3977 B | V |
| Sum of compressed member lengths | 1211 B | V |
| Complete ZIP logical length | 2197 B | V |
| Difference between ZIP and compressed member sum | 986 B | C |
| Recovered paths and sizes/hashes matching reference | 9/9 | V |
| Package savings | 1780 B | C |
| Package ratio | approximately 1.8102:1 | C |
| Package reduction | approximately 44.7574% | C |

These observations apply to that particular implementation and run, not to every ZIP creator, filesystem or compression setting. Timestamps, metadata, entry ordering, method and implementation can affect the output. Do not treat 2197 B as an acceptance threshold or overwrite your observed result to match it. The required success is a bounded, verified round trip, not a specific compression ratio. This test establishes the selected byte-level round trip; it does not independently test every native GUI, restore metadata, hardware failure behavior or full archive-format conformance.

## 9. Practical study: optional bounded ZIP round trip

### 9.1 Preparation and choice of route

The required live directory-copy restore remains in the guided and later labs, regardless of whether ZIP is used. This section is optional; use the paper workflow if the full canonical dataset, approved tool or safe workspace is absent. Read the full preflight in section 7.3 and the module README. Confirm all input paths, sizes, canonical hashes and the protected baseline before creating the optional archive. If a reduced noncanonical route was used, do **not** run the full-route helper. Use paper for the ZIP part and complete the required live directory-copy hash and restore on the supported subset as specified in the roadmap.

Route A uses an already installed, trusted local GUI archive manager only if it can establish all allowed entry names/types/lengths and safely constrain output. Route B uses the original reviewed helper (Python 3.10+ already installed with standard-library `zlib` support). No coding knowledge, tool installation or shell administration is required. Do not use both routes in the same case. Use only one self-created ZIP; no untrusted archives.

### 9.2 GUI route (platform-independent concepts)

1. In the file manager confirm the private case folder and `dataset` tree. Verify that the input contains only the nine regular files under the four expected child directories. Verify the baseline and remaining workspace headroom. Neither `practice.zip` nor `zip-restored` may exist.
2. Use the existing trusted archive creator to package only the intended dataset members into new `practice.zip` outside `dataset`. Choose lossless ZIP, no encryption, no nested archives or links. Do not include unrelated folders or files. If the tool cannot satisfy the profile, stop rather than experiment with other formats.
3. Inspect the full archive member list before recovery. Count entries, confirm exact allowed relative names, type, sizes, no duplicate/case collision, no absolute/drive/UNC/parent paths, and the declared uncompressed total. Confirm archive logical length ≤4 MiB and expansion ≤4 MiB. The only permitted optional directory entries are those that represent the expected tree, up to ten; a single outer `dataset/` prefix may be declared as above. Unknown entry attributes mean stop, not assume regular files.
4. Confirm the new destination will be empty and local; never extract into `dataset`, `inbox`, `backup` or an existing folder. Only perform the controlled extraction if the tool can respect the exact names, types, size bounds and no-overwrite policy. Monitor the bounded operation and stop on any uncertainty. If a GUI cannot establish these properties, use the supplied helper or paper, not a generic extract-all command on unknown input.
5. Verify the recovered file set, count, exact sizes, SHA-256 against the protected baseline and relevant readable/semantic content. Use the established read-only local methods from the module README. Record original payload, ZIP length, optional member length sum, savings, ratio and reduction. A CRC test alone does not pass. Record U for unavailable nonessential metadata. Do not alter the baseline if there is a mismatch.
6. Keep the archive and recovered tree isolated until evidence is complete. Close the viewer. If cleanup is necessary, follow the module's GUI-only exact disposable-folder policy after evidence and backups are protected; never remove files merely to make the output match. If uncertain, leave the sandbox untouched.

### 9.3 Optional original prewritten helper

This script is supplied in the roadmap §6.6 and reproduced without changing its code. It is for the **full canonical case only**; it does not verify the protected external baseline itself. Verify the baseline first and compare after recovery. It checks an exact input tree, regular object types and limits, reads bounded data, creates one new archive exclusively, inspects the archive it just created, compares recovered payload in memory, and writes the exact fixed names into a new destination. It does not use arbitrary extraction. It may temporarily hold multiple copies of small payloads; the input limit is not a process memory cap. It does not defend against malicious concurrency or arbitrary archive modification. Do not run it in a shared, synced, symlinked or reparse-pointed case. No code changes are necessary.

Save the block below, without Markdown fences, as the optional learner-local `fs10_zip.py` in the confirmed case root (not `dataset`) using a trusted plain-text editor. This is an optional runtime scratch script already prescribed by the roadmap, not a new curriculum file. If saved outside the case, use the known absolute script path appropriate to your own OS instead. Verify it is exactly the trusted script and that the selected case name begins with `fs10-`. Use a normal terminal only if comfortable; verify current working directory using `pwd` (Linux/macOS) or `Get-Location` (Windows PowerShell). If an existing case or path is unclear, use paper.

| Route | Optional command from the verified case root | Meaning |
|---|---|---|
| Linux/macOS | `python3 fs10_zip.py` | Run the existing Python interpreter on the supplied script. |
| Windows PowerShell | `py -3 fs10_zip.py` | Run installed Python 3 via the Windows launcher, if present. |

If the command or zlib is unavailable, do not install anything. The commands create the archive and new recovery directory; they are **not read-only**. The script checks a minimum free-space threshold before starting, but you must independently leave the required free-space margin, verify workspace totals, check actual root and relevant ancestry, and prevent concurrent changes. Do not run over a previous or partial result. Stop after 30 s using ordinary cancellation if it does not finish; record partial output and leave it isolated. Never use administrator privileges. Use a GUI route or supplied paper fallback when a required precondition cannot be verified.

```python
# Optional FS10 self-created ZIP round trip. Only the canonical full-route sandbox.
# Run once in a fresh case root after organizing dataset. Never use foreign ZIPs.
from pathlib import Path
import hashlib, shutil, stat, zipfile

NAMES = ('config/config.yaml','data/records.csv','data/signature.bin',
         'data/summary.json','docs/notes.txt','docs/repeat.txt',
         'media/clip.mp4','media/tile.png','media/tone.wav')
CAP = 4*1024**2
root = Path.cwd().resolve()
if not root.name.startswith('fs10-') or shutil.disk_usage(root).free < 128*1024**2:
    raise SystemExit('STOP: wrong folder or low space')
if (root/'practice.zip').exists() or (root/'practice.zip').is_symlink() or (root/'zip-restored').exists() or (root/'zip-restored').is_symlink():
    raise SystemExit('STOP: destination already exists')

def plain(path, directory=False):
    info = path.lstat()  # inspect the name itself, not its link target
    if getattr(info, 'st_file_attributes', 0) & 0x400:  # Windows reparse point
        raise ValueError('STOP: reparse point')
    ok = stat.S_ISDIR(info.st_mode) if directory else stat.S_ISREG(info.st_mode)
    if not ok:
        raise ValueError('STOP: unexpected object type')
    return info

source = root/'dataset'; plain(source, True)
if {p.name for p in source.iterdir()} != {'config','data','docs','media'}:
    raise SystemExit('STOP: unexpected dataset entries')
for folder in ('config','data','docs','media'):
    sub = source/folder; plain(sub, True)
    if {p.name for p in sub.iterdir()} != {Path(n).name for n in NAMES if n.startswith(folder+'/')}:
        raise SystemExit('STOP: unexpected filenames')

# The dataset is learner-owned and quiescent; no concurrent modification allowed.
original = {}
for name in NAMES:
    path = source/name
    if plain(path).st_size > 1024**2:
        raise ValueError('STOP: input too large')
    with path.open('rb') as f:
        data = f.read(1024**2+1)
    if len(data) > 1024**2 or sum(map(len,original.values()))+len(data)>CAP:
        raise ValueError('STOP: input limit')
    original[name] = data
with (root/'practice.zip').open('xb') as f:
    with zipfile.ZipFile(f, 'w', compression=zipfile.ZIP_DEFLATED) as z:
        for name, data in original.items():
            z.writestr(name, data)
archive = root/'practice.zip'
if plain(archive).st_size > CAP:
    raise ValueError('STOP: archive limit')
with zipfile.ZipFile(archive, 'r') as z:
    entries = z.infolist()
    if len(entries)!=len(NAMES) or {i.filename for i in entries}!=set(NAMES):
        raise ValueError('STOP: unexpected or duplicate paths')
    if sum(i.file_size for i in entries)>CAP:
        raise ValueError('STOP: expansion limit')
    restored = {}
    for info in entries:
        mode = stat.S_IFMT(info.external_attr >> 16)
        if (info.is_dir() or mode not in (0,stat.S_IFREG) or info.flag_bits & 1
                or info.file_size!=len(original[info.filename])):
            raise ValueError('STOP: unexpected ZIP entry')
        print('Entry:', info.filename, 'uncompressed:', info.file_size)
        with z.open(info,'r') as f:
            data = f.read(info.file_size+1)
        if data!=original[info.filename]:
            raise ValueError('STOP: content mismatch')
        restored[info.filename]=data
# Do not use extractall. Write only fixed names into a new destination.
dest = root/'zip-restored'; dest.mkdir(exist_ok=False)
for folder in ('config','data','docs','media'):
    (dest/folder).mkdir(exist_ok=False)
for name,data in restored.items():
    with (dest/name).open('xb') as f:
        f.write(data)
for name,data in original.items():
    with (dest/name).open('rb') as f:
        got=f.read(len(data)+1)
    if got!=data:
        raise ValueError('STOP: restored bytes differ')
    print('SHA256', hashlib.sha256(got).hexdigest(), name)
print('Original bytes:',sum(map(len,original.values())), 'ZIP bytes:',archive.stat().st_size)
print('Round trip verified against input; compare with your protected baseline too.')
```

The expected successful output lists the nine entry names and sizes, prints nine SHA-256 digests, displays total original and ZIP logical bytes, and states that the round trip was verified against the input. The final line is not an assertion that the trusted baseline, semantic validation, durability or metadata have passed. Compare the printed and actual recovered hashes to the protected baseline and check required readable content yourself. If the script reports an error or stops partway, record failure and do not treat partial files as recovered success. The exact source code is retained for alignment, not presented as a hardened archive utility.

### 9.4 Evidence worksheet (fill only actual results)

| Field | Your entry | Evidence type |
|---|---|---|
| Case ID and tool/version (sanitized) | — | O/U |
| Verified source and fresh destination | — | O/U |
| Expected path set and declared expanded total | 9 entries, 3977 B for full G | S/C |
| Actual source length and reference match | — | O/U |
| Actual archive length and method | — | O/U |
| Actual compressed member sum, if exposed | — | O/U |
| Actual entries and types; forbidden entries absent? | — | O/U |
| Calculated saved bytes, ratio and reduction | — | C based on O or S |
| Actual restored paths, sizes, hashes against baseline | — | O/U |
| Relevant readability / semantic check | — | O/U |
| Unavailable fields, errors and remediation | — | O/I/U |
| Result: pass / fail / paper only / pending | — | based on evidence |

Use a separate row per recovered file in the integrity ledger: relative path, expected length, actual length, expected digest, actual digest, match/fail, format/readability note, evidence type. A sample reference table is not a learner observation. Preserve any mismatch and the original baseline, diagnose without modifying the input or rerunning extraction into the same destination. If you cannot perform the optional ZIP round trip, document it as paper only or pending, not a practical success.

### 9.5 Paper alternative (complete even if live route is unavailable)

S: a supplied package contains the exact nine G regular paths, length 2197 B, declared total 3977 B, no directory entries, links, encryption, nested archives, duplicates or case collisions. Its source is a self-created trusted case, the intended output is new and empty, and the hypothetical recovered paths, sizes and SHA-256 all match the supplied manifest. Selected content validation is reported successful in this supplied scenario. No actual learner extraction is claimed. Calculate the savings, ratio, percentage reduction and explain why the policy admits the package under these assumptions. Contrast with an otherwise identical hypothetical package containing one extra entry `../outside.txt`: reject before writing anything even if total length is still small. Also solve the required 4096/1200 fallback calculation in section 5.5. Record S/C, not O. If a live core hash/restore is unavailable later, the module practical gate remains pending.

## 10. Real-world engineering applications and trade-offs

| Area | Example and engineering relevance |
|---|---|
| Software engineering | Package a release with a declared archive layout and checksums; keep build artifacts byte-reproducible. |
| Data engineering | Bundle a small data delivery with relative names and a manifest; validate exact contents and schema before ingestion. |
| Backend and distributed systems | Transfer or store compressed payloads to reduce egress or request size when justified; account for resource ceilings, decoding and partial failures. |
| DevOps, SRE and platform engineering | Use trusted release bundles and controlled recovery, not archives that overwrite a live configuration. Track integrity and recovery evidence. |
| ML and deep learning | Preserve exact labels, model weights and preprocessing inputs. Evaluate media quality separately from file bytes. |
| MLOps and AI infrastructure | Estimate artifact distribution, storage and decoding cost. Compressed disk length is not model runtime memory. |
| Generative AI and agentic engineering | Treat files supplied by users or retrieved by agents as untrusted inputs; do not grant arbitrary extraction or filesystem access. Restrict privileges and scope. |

Compression decisions depend on input distribution, required fidelity, compatible decoding tools, storage/transfer prices, compute overhead and access patterns. Higher compression can cost additional processing, but the relationship is implementation-dependent. A compressed stream can reduce transfer bytes while increasing decompression memory or read latency. An archive may simplify distribution while increasing packaging overhead or making individual access inconvenient. Choosing a format for collaboration involves compatibility and data preservation, not simply picking the smallest output. A data archive is not necessarily an independent backup; it may reside on the same device or omit required context. These are engineering considerations at awareness depth; production policy, benchmarking, codecs and archive infrastructure are deferred.

## 11. Common misconceptions and troubleshooting

| Misconception | Correct reasoning |
|---|---|
| Every compressor makes files smaller. | Input redundancy and overhead determine actual length; lossless compression cannot shorten all possible inputs. |
| ZIP means encrypted or secure. | A ZIP can contain ordinary unencrypted entries, malicious paths or wrong bytes. The module rejects unknown/encrypted archives. |
| TAR and GZIP are interchangeable. | TAR packages members; GZIP compresses streams. TAR.GZ combines them. |
| Copying an MP3 adds lossy degradation. | Exact file copying preserves encoded bytes; lossy re-encoding can alter data. |
| A lossless media conversion restores the original file bytes. | It may preserve decoded samples but change headers, container and other metadata. |
| Compressed member length equals package size. | The full archive includes additional structure and metadata. |
| Matching archive CRC proves authenticity. | CRC is an error-detection mechanism, not proof of origin. Compare with trusted reference and separately validate authenticity where required. |
| A small ZIP is always safe to extract. | Expanded size, object types, entry paths, resource limits and provenance all matter. |
| A normalized path that looks safe is necessarily contained. | Actual namespace lookup and links can redirect it. Use verified fixed paths and a new destination. |
| An archive that opens successfully has passed recovery. | Check exact expected paths, lengths, hashes and required semantics; extra or missing entries fail. |
| The reference compressed size is a mandatory target. | Output varies by implementation/settings. Correctness is the acceptance criterion. |

Diagnostic order: identify the intended preservation contract → confirm the exact input set and reference → examine archive provenance, length, member types and paths → check scope and resource bounds → recover only under the safe route → verify complete restored contents and record any discrepancy. If the compression ratio is poor, first check whether you compared full logical bytes, used the same units and included the same input set. Do not repeatedly compress already-encoded media hoping for an arbitrary target size. If the recovered digest differs, keep the original and baseline; do not silently repair the files or change expected values.

## 12. Independent exercises

Attempt closed notes first. Calculator permitted. All unsafe entries are paper-only scenarios. Label supplied facts S, calculations C, and observations O only when personally measured. Explain your assumptions and show your work.

1. Define compression, archiving and decompression. Give one example of packaging without compression and one of compression without a directory-tree archive.
2. Reproduce the count-symbol encoding for `AAAAABBB`, including its four hex bytes; reconstruct the original and calculate ratio and reduction. Then calculate the size for `ABABABAB` under the same scheme.
3. Explain using one-byte input counting why a lossless encoder cannot shorten every possible input.
4. A scientist must preserve an exact CSV and a photographer permits evaluated approximation in a preview. Which compression properties matter and why? Explain why a lossless media conversion does not necessarily recreate an original container file.
5. For 12 MiB to 3 MiB, calculate bytes, savings, ratio, reduction and compressed percentage.
6. For 100 B to 140 B, calculate the same quantities and correctly describe expansion.
7. For 12 MB and 3 MB at 8 Mb/s, compute ideal transfer times. If strictly sequential encode/decode adds 11 s, is the compressed route faster?
8. Calculate all four size metrics for 4096 B to 1200 B; state why this is not an observed Case G result.
9. Calculate package metrics for 8000 B to 2000 B and 120 B to 150 B. Explain how to report an empty input without a percentage denominator.
10. Original payload is 2000 B, compressed member sum 1400 B and complete ZIP overhead 200 B. Compare member-only reduction and package reduction.
11. Classify ZIP, TAR, GZIP and TAR.GZ; explain stored members, compressed members and why an extension is insufficient to prove valid format.
12. Reproduce the original archive workflow diagram. List the exact checks that must precede extraction and those required after recovery.
13. On paper, reject or accept under the module profile: `../outside.txt`, `/tmp/x`, `C:\x`, duplicate `data/records.csv`, and a symbolic-link member. Explain each.
14. A trusted-looking 2 B compressed input declares 10 GiB expanded, or a small ZIP contains a case-colliding duplicate name. What action is permitted? Why not normalize or discard entries and proceed?
15. Why do file-level SHA-256 checks, path sets, length checks and semantic checks serve different roles? Does a CRC pass prove the archive comes from the intended producer?
16. For supplied G author reference O=3977 B, C=2197 B, compute savings, ratio and reduction. If your GUI produces a different ZIP length but the exact recovered content matches and all limits hold, is size inequality by itself failure?
17. Fill the evidence worksheet for a safe optional ZIP round trip or the supplied paper scenario. Describe the distinction between the optional archive and the required independent directory-copy restore. If a destination already exists or a restored hash differs, give the safe response.
18. A multimodal ML pipeline has compressible text, already-compressed video and exact numerical model artifacts. Propose a conceptual preservation and packaging policy; identify at least three trade-offs and one reason not to compare encoded disk length to runtime memory.

## 13. Answer key and remediation

1. Compression encodes compactly where possible; decompression decodes the representation; archiving groups files and metadata. TAR by itself is a packaging example, GZIP of one stream a compression example. ZIP can do both or store uncompressed members.
2. Count-symbol pairs `(5,A),(3,B)` produce hex `05 41 03 42` (4 B). Reconstruct five As followed by three Bs. Ratio 2:1, savings 4 B, reduction 50%. Alternating symbols produce eight 2 B pairs = 16 B, 100% expansion. Excludes headers.
3. The 256 distinct one-byte values cannot all map to the one empty byte string and remain exactly decodable. Exact reconstruction requires distinguishable representations. The argument includes required side information, not a hidden uncounted store.
4. Preserve CSV bytes using lossless compression (or exact copy) if required by the contract. Evaluate lossy preview suitability and retain the source as required. Sample equality after lossless media conversion need not preserve original file framing, metadata or encoded bytes.
5. 12,582,912 B to 3,145,728 B; 9,437,184 B = 9 MiB saved; 4:1; 75% reduction; 25% compressed percentage.
6. Savings −40 B, ratio about 0.7143:1, reduction −40%, compressed percentage 140%. Output is 40% larger.
7. 12 s and 3 s. Compressed route plus 11 s = 14 s, so it is slower than 12 s under the stated sequential assumptions.
8. 2896 B; approximately 3.4133:1; 70.703125% reduction; 29.296875% compressed percentage. S/C only, not learner O.
9. 8000→2000: 6000 B savings, 4:1, 75% reduction, 25% compressed fraction. 120→150: −30 B, 0.8:1, −25% reduction, 125% compressed fraction. If O=0 report original and package lengths; no percentage division by zero. If C=0 ratio undefined.
10. Member-only reduction 30%; complete package 1600 B, 400 B savings, 1.25:1 ratio, 20% reduction. The package result is the relevant delivery comparison.
11. ZIP packages entries with stored or compressed member bytes; TAR is a serial archive; GZIP compresses a stream; TAR.GZ is compressed TAR. Format depends on structure and decoder, not suffix.
12. See section 6.3 exact diagram. Verify trusted self-created source, exact allowlist, names/types, entry count, compressed/expanded sizes, safe actual destination and available resources before extraction. Afterwards check paths, counts, byte sizes, trusted hashes and readable structure; metadata if specifically required. No unsafe or unknown archive.
13. Reject all five: parent traversal, rooted Unix path, rooted Windows path, duplicate overwrite ambiguity, link redirection/unsupported object type. Do not create them.
14. Reject both before extraction; 10 GiB exceeds the 4 MiB bound, and collision violates exact names/uniqueness. Renaming or silently dropping entries would change the contract and could leave unsafe assumptions. Use paper or the trusted self-created fixture only.
15. Paths establish membership/location, lengths detect certain changes, SHA-256 tests exact bytes against a trustworthy baseline, and semantic checks test the data's meaning. CRC cannot establish producer authenticity.
16. 1780 B saved, ratio about 1.8102:1, reduction about 44.7574%, compressed percentage about 55.2426%. Different size alone is not failure if safe, compatible and byte-correct; record actual metrics.
17. Use the worksheet. The paper case is S/C; actual results must be O. The optional ZIP round trip supplements, not replaces, a live separate-destination directory-copy restore. Stop if a destination exists; preserve original and baseline, record mismatch and investigate safely. Retry only after prerequisites are re-established in a new destination. Never overwrite the baseline.
18. Preserve exact text, labels and numerical artifacts with lossless bytes or exact copies; do not assume further compression of video is beneficial. If lossy media variants are acceptable, evaluate downstream task fidelity and retain required source. Package using supported formats, verify a manifest and bound expansion. Trade-offs include CPU/decode work, bandwidth/storage, quality, compatibility, access patterns and recovery risk. Runtime memory depends on decoded representation, dimensions, sample type, layout, batching and processing, not just archive length.

For any incorrect ratio, recompute using the same byte units and original/compressed direction. For any incorrect safety classification, revisit section 7, state the applicable constraint and solve a fresh paper variant before doing live work. For an incorrect fidelity explanation, compare byte equality with decoded sample equality and revisit [Lesson 11](11-images-audio-and-video-as-digital-data.md). For an evidence error, preserve the original entry, explicitly correct its label and record what changed in your reasoning.

## 14. Mastery and completion criteria

Score independently: 0 = cannot explain/perform, 1 = partial or with help, 2 = correct independently. The following all require score 2 at the stated depth before progression. Paper equivalence is allowed for the optional archive activity, not the later mandatory core live hash and restore gate.

| Competency | Required evidence |
|---|---|
| Compression concepts | Explain lossless versus lossy, reproduce count-symbol encoding, explain why every input cannot shrink. |
| Four required numerical cases | Correct 12 MiB/3 MiB, 100/140 B, 12/3 MB transfer at 8 Mb/s, 4096/1200 B. Show units and signed savings. |
| Format classification | Correct ZIP, TAR, GZIP, TAR.GZ meanings and archive versus compression distinction. |
| Safety | Reject all five original unsafe cases; explain expanded-size, duplicate, collision and destination checks; no prohibited operation. |
| Verification | Demonstrate exact allowed archive inspection/recovery and baseline comparison or equivalent supplied record. Explain limits of CRC, byte hashes and metadata. |
| Engineering transfer | Explain quality, overhead, resource and access trade-offs, and distinguish encoded bytes from decoded values. |
| Evidence integrity | Record S/C/D/O/I/U/V accurately, no private or fabricated data; note missing tools or failed checks. |

If any mandatory item is below 2, remediate and solve a new variant without assistance. Do not claim lesson mastery merely because the file exists or the answer key has been read. Save a teach-back, one diagram, one independently checked exercise, the evidence worksheet and the decision in [learning-notes.md](learning-notes.md). Revisit after 24 hours and one week. Complete relevant formative questions in [practice-questions.md](practice-questions.md) when available. In particular, Q34–Q36 cover compression and unsafe archive decisions; correct every critical question specified by the module. The final mastery review is in [module-review-and-mastery-check.md](module-review-and-mastery-check.md). All later practical requirements still apply.

## 15. Learning summary and next lesson

You now know how data redundancy and representation enable compression, why lossless and lossy guarantees differ, and how to reason about total package bytes instead of assuming savings. You can distinguish four common archive/compression formats, calculate ratios and transfer estimates with explicit units, and recognize why decompression is a bounded operation requiring trusted inputs and a fresh destination. A verified archive recovery provides scoped evidence about recovered contents, not a universal backup, durability or security guarantee.

The optional archive activity is part of the guided case described in [Labs/01-organize-inspect-and-verify-a-sample-dataset-guided-lab.md](Labs/01-organize-inspect-and-verify-a-sample-dataset-guided-lab.md). The later integrity lesson and labs specify the required live hash, mutation and separate-destination restore workflow. Do not add other files to the curriculum tree.

**Next lesson:** [13-buffered-io-os-page-cache-and-flush-fsync-intuition.md](13-buffered-io-os-page-cache-and-flush-fsync-intuition.md). It explains the layers between an application's accepted write and persistent storage. Advance only when you meet the above lesson requirements and explicitly choose to continue.
