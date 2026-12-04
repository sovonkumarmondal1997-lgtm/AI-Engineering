# 22 — sha256sum, sha512sum and checksum verification

> **Curriculum:** `01-Computer Fundamentals/` → `02-Linux_Fundamentals/` → `02-Linux-Filesystem-and-System-Administration/` → `SC04-Archives-Compression-and-Integrity-Verification/`
>
> **Scheduled file:** 22/70. **Original lesson:** 22. **Type:** theory, guided investigation and independent assessment. **Suggested study time:** 3–4 hours (planning estimate, not a mastery threshold).
>
> **Evidence convention:** D = documented behavior; I = illustrative model; S = simulation; E = executed observation; P = pending live verification. Predictions and expected outcomes are not your observations. Record actual evidence before claiming mastery.

## 1. Purpose and learning outcomes

An AI engineer downloads a model shard, transfers a dataset archive and restores a backup. All three operations can appear to succeed even when the resulting bytes differ from what was intended. File size, filenames and a successful transfer status are not enough to identify those changes. Cryptographic hashing provides a compact, deterministic fingerprint of a byte sequence. A checksum manifest associates expected fingerprints with names so that an engineer can independently check a collection of files.

By the end of this lesson you should independently be able to:

- Explain checksums, digests, cryptographic hash functions, collision resistance, preimage resistance and second-preimage resistance at a foundational level.
- Describe SHA-256 and SHA-512 preprocessing, block processing, state mixing, digest encoding and streaming implementation without implementing cryptographic primitives yourself.
- Generate and interpret both algorithms' output with `sha256sum` and `sha512sum`, including stdin, mode markers and manifest syntax.
- Create a bounded, complete, trusted manifest and verify the corresponding ordinary files from the intended working directory.
- Correctly interpret successful matches, content mismatches, missing files, malformed records and incomplete inventory; distinguish parser success from policy admission.
- Detect accidental corruption and unexpected changes while keeping the original reference unchanged; compare restored bytes and metadata independently.
- Explain why an untrusted file and an untrusted matching digest do not establish authenticity, why a signature requires trusted key identification and freshness, and why hashing does not provide confidentiality.
- Choose a verification workflow for software packages, datasets, backups and model artifacts; handle sensitive digest and filename information responsibly.

This is an operational foundation, not a cryptography implementation, public-key infrastructure administration, malware-analysis or production supply-chain security module.

## 2. Prerequisites, progression and safety admission

| Prerequisite | Reuse here |
|---|---|
| Stage 1 overview and Module 01 command line | Ordinary shell, quoting, redirection, working directory, streams, exit status, pipelines, subshells, safe command execution |
| [Lesson 03 — file types and links](../SC01-Filesystem-Architecture-and-File-Search/03-file-types-inodes-links-and-directory-entries.md) | Separate name, file object and byte content; recognize symbolic and hard links |
| [Lesson 11 — scoped find](../SC01-Filesystem-Architecture-and-File-Search/11-find-by-name-type-size-time-owner-and-permissions.md) | Inventory separate from digest verification |
| [Lesson 07 — modes and umask](../SC02-Users-Groups-Permissions-and-Privilege-Management/07-symbolic-and-octal-permissions-and-umask.md) | Protect manifests and temporary copies |
| [Lesson 10 — least privilege](../SC02-Users-Groups-Permissions-and-Privilege-Management/10-sudo-su-least-privilege-and-safe-visudo-concepts.md) | Ordinary identity; no privilege escalation for hashing |
| [Lesson 13 — capacity and inodes](../SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/13-df-du-filesystem-capacity-and-inode-usage.md) | Bound work and account for logical bytes versus allocated size |
| [Lesson 18 — durability](../SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/18-sync-buffered-writes-and-data-durability.md) | Verified readability is not necessarily crash durability |
| [Lesson 19 — tar](19-tar-archive-creation-listing-and-safe-extraction.md) | Archive digest versus member inventory, safe extraction |
| [Lesson 20 — compression](20-gzip-gunzip-zcat-bzip2-xz-and-zstd.md) | Encoded and decoded objects have different byte sequences |
| [Lesson 21 — ZIP](21-zip-unzip-and-archive-integrity.md) | CRC checks detect many errors but do not authenticate a publisher |

**Study order:** Read the conceptual model, predict the examples and consult installed `man sha256sum`, `man sha512sum` or `--help` (manual availability varies). Run §9 exactly once in an admitted environment, classify each status, reconcile with the predicted policy outcome, then solve §11 independently. Do not advance merely because a command prints OK.

**Safety classes:** R = bounded inspection; F = writes only to new private synthetic fixtures; V = authorized disposable VM; H = high-impact or unapproved operations excluded. All executable guided examples use R/F. Do not hash secrets, raw devices, arbitrary host directories, `/proc` objects, FIFOs, customer data, external manifests or downloaded executables. A manifest can instruct a checker to read arbitrary named files accessible to the account. It is not a harmless list of numbers. A hash of a secret can reveal equality, permit offline guessing and disclose the existence of a known object. Do not publish hashes, paths, or diagnostic logs containing sensitive data without review.

Admission: trusted GNU/Linux Bash and GNU core utilities; `/usr/bin/python3` with standard library for the supplied inspection helper; non-root real/effective UID, zero permitted and effective capabilities, authorized local home owned by the learner, no competing writers. Use a disposable VM if your actual home is shared, remote, or contains production data subject to policy. Proposed guards: 16 MiB free space, 100 free inodes, 1 MiB maximum regular output file size (`ulimit -f 1024` in ordinary non-POSIX Bash), 256 MiB process virtual-memory limit, ten-second check/helper timeouts, core dumps disabled. The guards are not a sandbox, do not bound aggregate resource consumption and do not authorize hostile input. If a prerequisite fails, stop and record P. Do not install packages, change permissions on your real home, elevate privileges or relax limits to force completion. A private mode-0700 directory protects against ordinary unrelated users, not hostile processes with your UID, administrators, or every possible ACL/security policy.

## 3. Checksums and cryptographic hashing

### 3.1 From bytes to a fixed-length digest

A checksum is a value computed from data for later comparison. A simple additive checksum or CRC can be useful against accidental transmission errors, but such values are not designed to resist an adversary deliberately constructing matching values. A cryptographic hash function has additional security goals. Write `H(M)` for the digest of the exact bytes of message M. In this lesson H is SHA-256 or SHA-512, both members of SHA-2.

```text
Trusted reference bytes R       Candidate bytes C
          |                              |
          v                              v
      SHA-256(R)                     SHA-256(C)
          |                              |
          +---------- compare -----------+
                         |
       equal: evidence of content agreement
       unequal: definite difference in observed hashed bytes
                         |
       separate inventory, provenance and policy checks
```

Same algorithm, same input bytes, same digest. Different bytes will overwhelmingly likely produce different digests, but equality is not a mathematical proof that the inputs are identical. The output space is finite while possible input messages are far more numerous, so collisions must exist. A mismatch rules out identical inputs assuming correct algorithm, complete reads and correct comparison. A match is strong evidence under the algorithm, implementation, reference and threat-model assumptions. It does not tell you which version is correct. A missing or unreadable file is not a mismatch of two fully observed byte strings; it is an inability to obtain the required observation.

Hashing is byte-sensitive, not meaning-sensitive. `abc` and `abc` followed by LF are different inputs. CRLF and LF text, a BOM, serialization order, whitespace in JSON, a changed compression header or different floating-point encodings may affect the hash even if a human regards the content as equivalent. Conversely, the same bytes can have different filenames, modes, ownership, inode numbers or application interpretations.

### 3.2 Security properties and limitations

| Property | Given | Goal that should be computationally difficult |
|---|---|---|
| Preimage resistance | Target digest | Find an input hashing to it |
| Second-preimage resistance | A specific input | Find a different input with that digest |
| Collision resistance | Freedom to choose both inputs | Find any two distinct inputs with a shared digest |

For ideal n-bit outputs, generic preimage search costs on the order of 2^n trials and generic collision search on the order of 2^(n/2) trials. These are order-of-magnitude classical idealized security models, not guaranteed real attack costs. Very long messages can affect the second-preimage security bounds for iterative SHA-2; do not equate all security properties with the digest bit length. A 256-bit output is not a 256-bit collision-strength claim. A one-bit change often changes about half of the digest bits (diffusion/avalanche behavior), but no exact half-bit change is promised for each input pair, and a small experiment does not prove cryptographic security.

Hashing is not a reversible compression codec. The digest cannot reconstruct an arbitrary file. It is not encryption and has no encryption key; an attacker who can guess a short message can calculate its hash and compare it. Do not use ordinary fast SHA-2 directly as a password-storage scheme; specialized salted, deliberately expensive password hashing belongs to downstream security study. Do not invent authentication by concatenating a secret with a message and hashing it: use a reviewed MAC such as HMAC when a shared-secret protocol calls for it. MD5 and SHA-1 have known collision weaknesses and are unsuitable as modern adversarial artifact-integrity defaults; legacy metadata may exist but should not replace a stronger authorized verification mechanism.

### 3.3 What is and is not hashed

For an ordinary readable file, the utility reads the logical byte stream. Sparse holes read as zeros; the digest is not a fingerprint of physical disk extents. A hard link and its other name refer to the same inode at a given time. A separately copied regular file can have the same digest but a different inode. A normal file open through a symlink may resolve to another object; the filename's link target string is not what the regular checksum operation generally hashes. Do not assume a path is a regular file because it has an extension. A FIFO can block, a device can represent an unbounded or sensitive stream, and a virtual file can have unstable contents. Directories are collections of entries, not an ordinary file byte stream. The manifest is an explicit set of claims, not a standard recursive directory hash.

A regular file can change during or immediately after hashing. `sha256sum` is not a snapshot or lock service. A concurrent writer can make the observed stream inconsistent with any intended application state. Prefer a versioned immutable artifact, a correctly quiesced snapshot or a controlled staging directory; keep candidate and manifest unchanged between admission, verification and publication. Size/mtime/inode checks before and after are useful detection but not race-proof guarantees. Read permissions still apply; hash utilities do not bypass DAC, ACL or other security policies.

## 4. SHA-256 and SHA-512 internal architecture

### 4.1 Parameters and preprocessing

| Parameter | SHA-256 | SHA-512 |
|---|---:|---:|
| Output bits | 256 | 512 |
| Output bytes | 32 | 64 |
| Hexadecimal digits | 64 | 128 |
| Input block bits | 512 | 1,024 |
| Input block bytes | 64 | 128 |
| Word bits | 32 | 64 |
| State words | 8 | 8 |
| Rounds per block | 64 | 80 |
| Encoded original bit-length field | 64 bits | 128 bits |
| Standard message-length domain | fewer than 2^64 bits | fewer than 2^128 bits |

The algorithm initializes eight state words from fixed constants. It pads the input with a 1 bit, enough 0 bits, then the original length in bits in a fixed-width big-endian field. The resulting bit string fits an integral number of algorithm blocks. For byte-aligned input this begins by appending a byte with hexadecimal value `80`, then zero bytes, then the length field. The padding is processed internally; it does not change the source file on disk.

For SHA-256, choose the least nonnegative k such that `(L + 1 + k) mod 512 = 448`; append a 64-bit length. For SHA-512 use modulus 1024 and target 896, then append a 128-bit length. L is original message length in bits. For a byte-oriented file with B bytes, padded block count is `ceil((B + 1 + length_field_bytes) / block_bytes)` within the algorithm's length domain. SHA-512 is not SHA-256 run twice; the parameters, constants and computation differ. SHA-512/256 is a distinct standardized algorithm with its own initialization, not simply the first 256 bits from ordinary SHA-512.

### 4.2 Iterative compression (not file compression)

```text
Message byte stream
     |
     +--- block 1 --- schedule W[0..63 or 79] ---+
     |                                          v
     |       fixed initial state H0 ------> round mixing --> H1
     +--- block 2 --- schedule -----------------------> mixing --> H2
     ...                                                   |
     +--- final padded block(s) ----------------------> mixing --> HN
                                                               |
                                              concatenate eight state words
                                                               |
                                             binary digest -> hex text
```

Each block is parsed into 16 words. A deterministic message schedule expands these into 64 words for SHA-256 or 80 for SHA-512. The compression function uses eight working words, schedule values and round constants, combining rotations, shifts, XOR, AND, NOT and addition modulo the word width. Conceptually the choice function selects bits from two inputs according to a third; the majority function returns the majority at each bit position. Rotations circulate bits without dropping them; modular addition discards carry beyond the word size. The working words are combined with the incoming state at the end of a block. The final eight state words are serialized as the digest. This internal compression refers to fixed-size state computation, not reversible storage compression.

The state depends on previous blocks, so hashing chunks separately and concatenating their digests does not produce the ordinary SHA-256 or SHA-512 digest of the combined file. A tree-hash or multipart manifest must define its own ordering and encoding scheme. A real implementation feeds chunks into a single evolving state, records the length and handles final padding. It does not require storing the entire file in memory; internal hash state and buffers are bounded. OS page cache, filesystem I/O, CPU instructions, implementation and parallel workloads affect measured throughput. Larger SHA-512 output does not guarantee slower or faster hashing on a particular machine. Never infer performance or compliance merely from the algorithm name or a successful known-answer test.

### 4.3 Worked examples (predict first)

**Example 1 — digest representation (I).** A hexadecimal digit represents 4 bits. SHA-256 uses 256/4 = 64 hex digits and 256/8 = 32 raw bytes; SHA-512 uses 128 digits and 64 raw bytes. The ASCII text representation has twice as many bytes as the binary digest, excluding filenames and record delimiters. Hex is an encoding, not encryption.

**Example 2 — padding boundaries (D/I).** For `abc`, L = 24 bits. SHA-256 pads with 1 bit + 423 zero bits + 64 length bits, for 512 total; SHA-512 pads with 1 + 871 + 128 bits, for 1024. A 55-byte SHA-256 message requires one block; a 56-byte one requires two (56 + 1 + 8 = 65). SHA-512 has the analogous 111/112-byte boundary (112 + 1 + 16 = 129). This is internal padding; a 56-byte source remains 56 bytes.

**Example 3 — ideal output-space model (I).** In a hypothetical collection of one million independently uniform SHA-256 outputs, the approximate chance of at least one accidental collision is `m(m-1)/(2 * 2^256)` ≈ 4.32 × 10^-66. This birthday approximation assumes independent uniform random outputs and small collision probability; it is not a guarantee about adversarial inputs, implementation defects or a manifest's trust. The probability of one independent random digest matching one given digest is 2^-256, a different question. No practical workload should rely on this arithmetic alone as a security design.

**Example 4 — actual one-bit input change (E in author environment; repeat independently).** ASCII c = 0x63 and b = 0x62, differing in one low bit. `abc` and `abb` differ by one bit. Their SHA-256 digests differ in 124 of 256 bit positions (48.4375%); SHA-512 digests differ in 271 of 512 (52.9296875%). Hamming distance counts differing bit positions, not differing printed hex characters. This small demonstration is neither a randomness test nor a collision-resistance proof.

## 5. sha256sum and sha512sum command reference

### 5.1 Generation and input selection

Use only an authorized known ordinary file. In examples below `data/a.txt` and `data/b.txt` are the private synthetic files built in §9; do not substitute real data. `sha256sum -- data/a.txt` computes SHA-256, `sha512sum -- data/a.txt` computes SHA-512. GNU `--` ends option parsing; a subsequent string beginning with a hyphen is not interpreted as an option, but a lone `-` still means stdin for these utilities. For stdin, `printf 'abc' | sha256sum` hashes exactly three bytes and reports `-` as the input name. `printf 'abc\n'` emits four bytes. Prefer `printf` for known input because `echo` can interpret options/escapes and usually appends LF. In a pipeline enable `pipefail` or check each component's status; a checksum of partial/empty output may be perfectly valid as a checksum but not the intended input. Never use shell variables or command substitution to hold arbitrary binary payloads.

Actual known-answer SHA-256 of three ASCII bytes `abc` (no newline):

```text
ba7816bf8f01cfea414140de5dae2223b00361a396177a9cb410ff61f20015ad
```

SHA-512 of the same three bytes:

```text
ddaf35a193617abacc417349ae20413112e6fa4e89a97ea20a9eeee64b55d39a2192992a274fc1a836ba3c23a3feebbd454d4423643ce80e2a9ac94fa54ca49f
```

A public known-answer vector establishes agreement for one test input only. It is not cryptographic module certification or proof of full implementation correctness.

### 5.2 Manifest syntax and options

GNU's default untagged text output for simple names has a hex digest, one space separator, an input mode marker (space for text, `*` for binary), then the filename and LF. The two spaces visible in text mode have distinct roles. GNU/Linux does not translate text/binary file content based on these flags. On platforms distinguishing modes, consult the implementation. GNU also supports tagged output with an algorithm label and filename syntax; do not mix formats without an explicit parser and algorithm policy.

```text
ba7816bf8f01cfea414140de5dae2223b00361a396177a9cb410ff61f20015ad  data/a.txt
|-------------------------- 64 hex --------------------------|^^|--- path ---|
```

This illustration is an explanation, not a manifest to execute with the annotation line included. The SHA-512 format uses 128 hexadecimal digits. The digest does not include the filename unless you intentionally define a different protocol hashing the name too. In the ordinary untagged format the intended algorithm is determined by the tool, not by a separate algorithm label in the record. Do not compare different algorithms or truncate to make widths match.

| Form | Purpose | Caution |
|---|---|---|
| `sha256sum -- data/a.txt data/b.txt` | Generate one record per input | Check generation exit status; output can be partial |
| `sha512sum -- data/a.txt` | Generate SHA-512 | Not interchangeable with SHA-256 |
| `sha256sum -b -- data/a.txt` | Binary marker | No byte transformation on GNU/Linux |
| `sha256sum -t -- data/a.txt` | Text marker | GNU default for named inputs |
| `sha256sum --tag -- data/a.txt` | Tagged output | Not accepted by this lesson's narrow admission helper |
| `sha256sum -z -- data/a.txt` | NUL-terminated generation output | Not supported as a check-mode input by GNU `--check`; not a normal text manifest |
| `sha256sum -c -- manifest.sha256` | Check recorded files | Reads named paths; scope and trust must already be established |
| `sha512sum -c -- manifest.sha512` | Check SHA-512 manifest | Use corresponding algorithm |
| `--strict` | Treat malformed lines as failure | Does not enforce completeness, uniqueness, path safety or authenticity |
| `--warn` (`-w`) | Diagnose malformed lines | Not a substitute for strict failure policy |
| `--quiet` | Suppress per-file OK lines | Retain status and appropriate diagnostics |
| `--status` | Request status-only reporting | Not a guarantee of silence for every operational error/version |
| `--ignore-missing` | Allow absent files in selected subset workflows | Not acceptable for a complete restore gate; at least one verified file required for success |

Ordinary filenames can contain spaces, newlines and backslashes; GNU escaping and leading escape indicators preserve such names in its standard output. Do not parse arbitrary manifests with `for word in $(cat manifest)` or split on spaces and assume every token is a pathname. Do not use `eval`, `source` or execute a manifest. `--` protects the utility option boundary, not filenames inside a manifest. The guided helper accepts only two exact ordinary ASCII relative names, lowercase hex, exact text-mode separators and LF endings. This deliberate restriction avoids a general parser exercise. A general production verifier needs a well-defined supported format, pathname policy, limits and a securely isolated read environment.

### 5.3 Creation and verification workflow

Inside the private synthetic working directory after generating and admitting the exact known files, the roadmap's core operations are `sha256sum -- data/a.txt data/b.txt > manifest.sha256` and `sha512sum -- data/a.txt data/b.txt > manifest.sha512`, followed by `sha256sum -c --strict --warn -- manifest.sha256` and `sha512sum -c --strict --warn -- manifest.sha512`. The `>` redirection creates or truncates its output before the utility runs. Never direct generation to an existing trusted manifest or one of its input files; a partial output from a failed generation must not be published. In production generate a fresh candidate outside the data inventory, check all source read statuses and completeness, then publish under a reviewed atomic/durability policy (Lesson 18). The lab uses newly created names only.

The checker resolves relative filenames from its current working directory, not automatically from the manifest's location. For a manifest at `restored/manifest.sha256` listing `data/a.txt`, verification in the original directory can silently check original data instead of restored data if those same names exist. Enter the intended root in a controlled subshell before checking. In §9 an empty directory demonstrates the wrong-root failure; a wrong root containing identically named data can give misleading success, which is why the actual root and identity are evidence. Absolute names and `../` escapes are excluded in the lab. A directory containing a symlink may escape scope even with a syntactically relative name; reject symlink components and special file types. Trust of the manifest and confinement of reads are separate questions.

### 5.4 Status and diagnostics

| Observation | GNU interpretation / policy response |
|---|---|
| All required records matched, status 0 | Digest verification succeeded for records actually checked; apply inventory, metadata and trust gate |
| `FAILED`, nonzero | At least one observed digest differs; reject candidate and preserve reference |
| `FAILED open or read`, nonzero | Required file could not be read; cannot conclude its contents |
| Malformed line with other valid matches | Non-strict GNU checking can still return 0; use strict mode and separate grammar validation |
| No valid records | Nonzero; cannot establish any required file match |
| Missing with `--ignore-missing` | May return 0 when another file matches; missing is not verified |
| Subset or repeated valid records with `--strict` | Can return 0; does not imply intended inventory or distinct coverage |
| Timeout / signal / invocation failure | Not a digest match; classify as operational failure and investigate |

Do not assign a different error code to each cause unless the installed utility documents it. In the tested implementation the mismatch, missing file, malformed strict record and wrong-root examples all returned 1. Preserve diagnostic context in protected evidence. An ordinary shell `if command; then ...; else rc=$?; ...; fi` captures status directly; `$?` after another command refers to that command, and `! command` inverts status. With `set -e`, put intentionally negative tests in conditional branches. `timeout` status has its own meaning (often 124 on timeout); do not conflate this with utility output. When automating, fail closed on unexpected failures and distinguish expected negative test from an actual successful artifact admission.

## 6. Trust, authenticity, confidentiality and completeness

### 6.1 Why the expected digest matters

```text
UNTRUSTED DELIVERY                      TRUSTED VERIFICATION CHAIN
candidate file + candidate hash         approved release/version policy
        |                                        |
        v                                        v
calculate digest -> matches             authenticated expected manifest
        |                                 (e.g., valid signature under
        v                                  a trusted authorized key)
content agrees with claim                       |
source authenticity UNKNOWN                     v
                                         validate manifest scope/coverage
                                                 |
                                                 v
                                         verify candidate file bytes
                                                 |
                                                 v
                                         separate safety + release checks
```

A changed file and freshly computed matching digest can pass the same checker. The checker cannot determine whether the digest came from the original publisher. A hash copied from the same compromised location as the artifact adds no independent protection from substitution by that source. An expected digest obtained from an independently trusted, authorized mechanism enables meaningful integrity verification against that reference. Examples: an authenticated release catalog with controlled updates, a signed manifest validated using an independently trusted authorized key, a previously protected baseline generated from known-good content, or authenticated metadata from an approved artifact service. HTTPS protects a connection under its certificate and endpoint trust assumptions; it does not by itself establish that the origin has not been compromised. A signature must bind the relevant data, key identity and allowed release; verify freshness/anti-rollback policy, revocation and intended version. A valid signature is not proof the contents are safe or that all dependencies are authorized. Do not fetch a replacement key from the same untrusted bundle and treat that alone as proof of identity.

| Property | Meaning | Appropriate mechanism / limitation |
|---|---|---|
| Integrity | Content is consistent with a specified expected state | Cryptographic digest against trusted expected value; not inherently origin authentication |
| Authenticity | Confidence in authorized origin or identity | Digital signature with trusted public key, or MAC in an appropriate shared-secret scheme; key trust and policy required |
| Confidentiality | Unauthorized parties cannot read protected information | Encryption under appropriate key management/access controls; plain hashes do not encrypt |
| Availability | Data/services remain accessible when needed | Redundancy and recovery planning; hashes cannot restore files |
| Completeness | All required objects are present and accounted for | Expected inventory, uniqueness, count and scope checks; manifest OK alone insufficient |
| Durability | State persists across a declared failure model | Appropriate synchronization/storage contract and recovery tests; checksum success today does not establish future persistence |

Authenticated encryption can provide confidentiality plus integrity/authentication under a defined scheme; ordinary encryption alone is not automatically an integrity mechanism. HMAC uses a secret and an approved construction. A public-key signature can be checked with a trusted public key, whereas ordinary SHA-256 needs no key. These are conceptual distinctions only. No keys are generated, installed or changed here. The repository-signature workflow belongs to [Lesson 26](../SC05-Package-Management-and-OS-Patching/26-package-repositories-signatures-updates-and-pinning.md).

### 6.2 Completeness, metadata and privacy

A manifest containing only `a.txt` may pass even when `b.txt` is absent. Two copies of the same record do not represent two unique verified objects. Extra files not listed are not checked. A manifest is not an inventory unless its record set is verified against an independent expected inventory. Decide explicitly whether extras are disallowed or treated separately; a release package should often reject unexpected entries. Compare file counts, names, expected sizes, object types, owner/group/mode, ACL and other required metadata separately. Ordinary hashes omit these attributes. In the guided demonstration, changing mode from 0600 to 0400 leaves content digest unchanged, even though access policy changed. A trusted digest of an archive validates the archive's bytes, not extraction safety, target permission policy, application readiness or independent backup recoverability. A hash may permit deduplication candidate lookup but do not use it alone to delete copies or bypass collision policy, retention and tenant isolation.

Avoid logging raw filenames or hashes of sensitive artifacts if disclosure would reveal membership or enable guessing. Use a protected evidence store, minimized metadata, access controls and retention policy. Never print the contents of a real suspect file merely to compare it. Keep the expected baseline separately protected and versioned; do not regenerate it automatically after a mismatch. For backups, a manifest stored only on the same failed medium can be lost or changed together with the data. Independent recoverability requires independent trusted copies and an actual restore drill.

## 7. Mathematical and engineering capacity reasoning

**Example 5 — manifest storage (I/E).** `data/a.txt` and `data/b.txt` each contain ten ASCII filename bytes. For GNU unescaped text records with LF, each SHA-256 record is `64 + 2 + 10 + 1 = 77` bytes; two are 154. SHA-512 is `128 + 2 + 10 + 1 = 141` bytes; two are 282. A single 100,000-entry SHA-256 manifest with a mean 40-byte name and no escaping is approximately `100000 * (64+2+40+1) = 10,700,000` bytes = 10.7 MB ≈ 10.20 MiB. Extra metadata or signatures change overhead. Small source files can be smaller than their manifest records. The size of a text manifest is not a measure of the number of distinct paths or verified objects.

**Example 6 — ideal verification read time (I).** A 20 GiB model artifact read at a fixed 200 MiB/s requires `20*1024/200 = 102.4 s` for one full read. If effective hashing throughput is 150 MiB/s and reading/hashing can overlap perfectly, a lower-bound model is max(102.4, 136.53) = 136.53 s. If strictly serial without overlap the sum is 238.93 s. Real software operates with buffers and overlapping effects; these are idealized examples, not benchmarks. Independently checking SHA-256 and SHA-512 with two separate utilities reads the logical stream twice; cached reads may reduce physical I/O but still consume CPU/memory bandwidth. Do not claim exact disk traffic from file size. Measure cold/warm cache contexts, throughput and competing load using an authorized representative dataset; do not drop kernel caches or flood a shared system merely to benchmark.

**Example 7 — coverage and recovery (I).** A release expects 24 shards. 23 match, one is missing. Verified required-object coverage = 23/24 × 100 = 95.8333%, but gate outcome is REJECT. If a record is duplicated, count unique required names instead of OK lines; 24 OK lines may still mean 23 distinct shards. A 100% hash match across all required shards still needs configuration, tokenizer, version consistency and application-level validation. This is a binary acceptance gate with diagnostic progress, not a probability of correctness.

| Workload factor | Engineering consideration |
|---|---|
| Large immutable files | Stream reads; bound concurrent hashing to avoid starving training/serving |
| Many tiny files | Per-file open/metadata overhead and inode count may dominate; manifest format/ordering matters |
| Compression and archives | Hash encoded artifact and required decoded/selected content at clearly named boundaries |
| Storage and egress | Local verification consumes I/O and CPU; remote retrieval may incur bandwidth charges; avoid re-reading unneeded data without compromising policy |
| Versioning | Tie algorithm + digest + exact artifact version + expected inventory to policy; avoid mutable tags alone |
| Repeated verification | Balance periodic integrity scans, I/O impact, risk and immutable storage contract; measure before tuning |

## 8. Safe checksum-manifest handling

### 8.1 Threat model and admission gate

A checksum manifest has data-driven read operands. A malicious or mistaken list can name files outside the workspace, follow symlinks, name a FIFO, request repeated very large reads or expose filenames in error output. Although the normal checksum parser does not execute shell syntax from a record, an unsafe wrapper can. Parsing an unknown manifest and immediately feeding it into `sha256sum -c` is not authorized. Avoid hashing actual home trees, system files, secret files or device nodes. Do not use privileged rights to overcome missing access.

```text
Acquire immutable expected inventory and authorized reference
    -> authenticate reference and bind intended version
    -> enforce manifest byte length, record count, grammar and algorithm
    -> compare exact unique permitted relative names and expected sizes
    -> establish safe root; verify regular types and no unexpected link components
    -> bound execution and verify only admitted immutable files
    -> verify coverage, content, metadata and application acceptance
    -> publish evidence / candidate only after all required gates pass
```

For the beginner lab the root is freshly constructed by the same ordinary identity and has no competing writers. The validator accepts only exact lines for two predetermined names, in one order, with fixed digest widths. It rejects duplicates, subsets, extra paths, escaped forms, CRLF, trailing material and malformed digest syntax. This is a format and scope check, not a verification of digest correctness or provenance. It doesn't open file paths mentioned by a rejected manifest. The script only checks manifest data that it generated or copied itself. The subset and duplicate tests deliberately bypass admission solely to illustrate command semantics with fixed safe names; never use such a bypass for received manifests. A production boundary needs a reviewed parser matched to the checker, race-resistant file opens relative to an authorized root, no escape via links or mounts, immutable snapshots or protected handles, bounded resource usage, explicit policy and isolation. A regex, `realpath` check, file extension, ordinary `stat` check or private directory is not by itself a hostile-input security boundary.

### 8.2 Diagnose and reject safely

| Symptom | Investigate before making changes | Response |
|---|---|---|
| Wrong algorithm/width | Release metadata, tool selection, tagged/untagged format | Obtain the correct trusted reference; don't trim hex |
| Content mismatch | Intended version, byte encoding, transfer completeness, concurrent changes, trusted baseline | Quarantine/reject staging copy; reacquire from authorized source |
| File missing | Current root, expected path, transfer inventory | Restore/reacquire required file; do not silently ignore |
| Malformed lines | Format, encoding, CRLF, escaping, corruption | Reject or use reviewed format conversion backed by trusted bytes; do not edit signed reference in place |
| Matching hash but wrong file set | Independent inventory and duplicate coverage | Reject incomplete or unexpected set |
| Valid signature but old release | Version, expiration, revocation, trusted signer policy | Enforce release/freshness rules |
| Permission denial | Expected owner, mode, ACL and authorized read scope | Request appropriate scoped access; do not use blanket sudo/chmod |
| Slow or stuck checker | Regular-file type, source scope, storage health, timeouts | Stop own bounded job, investigate; avoid probing devices or special files |

Preserve the last verified version. A failed check does not authorize deletion, overwrite, archive repair or deployment. Reuse Lesson 17 recovery reasoning for actual storage faults. If an artifact and its baseline are both suspect, the correct response is to obtain a verified reference from the approved authority. A mismatch only indicates disagreement, not which side was altered or why. Never force a success by updating the reference to the observed bytes without a separate authorized baseline-creation process.

## 9. Guided practical investigation — synthetic data only

### 9.1 Predict and prepare

The script creates two local files, `data/a.txt` containing exactly `abc` (3 bytes) and `data/b.txt` containing `abc` plus LF (4 bytes). Their manifests list exactly those two names. It creates a separate `restored/` tree on the same filesystem to represent a restoration candidate. This is ordinary copying, not an independent backup or recovery test. It changes one bit in a *restored* file and later replaces that candidate with a verified copy of the original. No original is intentionally altered. It temporarily changes a candidate permission, removes only its second file and recreates it. It checks deliberately incomplete/malformed local lists and tests a path-escape line only through the restricted validator, never passing it to the checksum utility.

Read the supplied Python snippets as small inspection helpers: `pathlib` accesses exact local fixture paths, `lstat` inspects a final object without following a symlink, `re.fullmatch` checks the complete two-line syntax, `hashlib` reconstructs expected digest values from fixed byte literals, and `stat.S_ISREG` checks ordinary-file type. You do not need to have studied Python yet. No third-party libraries are needed. The helpers assume exclusive access to the fixture, not protection from races. Do not generalize them to untrusted directory trees. The known-answer vectors are public test data, not secrets.

Predictions: both baseline checks return 0; changing only file mode preserves the digest; changing content causes status 1; a new manifest of changed data can pass but is not the trusted baseline; missing file fails unless a deliberately weaker mode permits a partial check; malformed line can be ignored in default check mode; strict rejects malformed syntax but accepts a valid subset and repeated records. Predict manifest lengths and verify that the current root matters. Run the whole block in one fresh ordinary Bash session. It uses a subshell, so shell options, limits, working directory and umask do not persist into the caller. If admission or execution fails, stop; do not blindly rerun or remove arbitrary directories.

### 9.2 Exact guided block

```bash
(
set -euo pipefail
umask 077
export LC_ALL=C
export PATH=/usr/bin:/bin
unset CDPATH BASH_ENV ENV
fail() { printf 'STOP: %s\n' "$*" >&2; exit 1; }
[ "$(id -u)" -ne 0 ] && [ "$(id -ru)" -eq "$(id -u)" ] || fail 'ordinary identity required'
awk '/^Cap(Eff|Prm):/ { n++; if ($2 !~ /^0+$/) bad=1 } END { exit !(n==2 && !bad) }' /proc/self/status || fail 'capability admission failed'
for cmd in sha256sum sha512sum stat cmp cp cat head tail chmod mkdir mktemp df awk timeout rm rmdir; do command -v "$cmd" >/dev/null || fail "missing $cmd"; done
[ -x /usr/bin/python3 ] || fail 'system Python unavailable'
cd -P -- "$HOME"
[ "$(stat -c %u -- .)" = "$(id -u)" ] || fail 'home not owned by current UID'
# Run only in an independently authorized local home, without other writers.
space=$(df -Pk .); inodes=$(df -Pi .)
printf '%s\n' "$space" | awk 'NR==2 && $4 ~ /^[0-9]+$/ && $4>=16384 {ok=1} END {exit !(NR==2 && ok)}' || fail 'insufficient or unknown space'
printf '%s\n' "$inodes" | awk 'NR==2 && $4 ~ /^[0-9]+$/ && $4>=100 {ok=1} END {exit !(NR==2 && ok)}' || fail 'insufficient or unknown inodes'
ulimit -c 0
ulimit -f 1024
ulimit -v 262144
lab=$(mktemp -d -- "$PWD/sha22.XXXXXXXX")
chmod 00700 -- "$lab"
cd -P -- "$lab"
lab_id=$(stat -c '%d:%i' -- .)
[ "$(stat -c %a -- .)" = 700 ] || fail 'private fixture required'
printf 'LAB=%s ID=%s\n' "$lab" "$lab_id"
# On unexpected failure, preserve the private fixture for inspection; never recursively delete it.
trap 'printf "Exit status %s; inspect named fixture if it remains: %s\n" "$?" "$lab" >&2' EXIT
printf 'CP1 PASS: non-root private workspace\n'

mkdir -- data restored empty
mkdir -- restored/data
printf 'abc' > data/a.txt
printf 'abc\n' > data/b.txt
chmod 600 -- data/a.txt data/b.txt
# Public known-answer vectors: exactly three bytes, with no newline.
a256=ba7816bf8f01cfea414140de5dae2223b00361a396177a9cb410ff61f20015ad
a512=ddaf35a193617abacc417349ae20413112e6fa4e89a97ea20a9eeee64b55d39a2192992a274fc1a836ba3c23a3feebbd454d4423643ce80e2a9ac94fa54ca49f
s256=$(printf 'abc' | sha256sum); s512=$(printf 'abc' | sha512sum)
[ "$s256" = "$a256  -" ] && [ "$s512" = "$a512  -" ] || fail 'known-answer mismatch'
sha256sum -- data/a.txt data/b.txt > manifest.sha256
sha512sum -- data/a.txt data/b.txt > manifest.sha512
cat manifest.sha256 manifest.sha512
# The validator accepts only two exact names in exact order, GNU untagged text format.
# It does not open any file named by an untrusted manifest.
validate() {
  timeout 10s /usr/bin/python3 -I - "$1" "$2" <<'PY'
import pathlib, re, stat, sys
p = pathlib.Path(sys.argv[1]); n = int(sys.argv[2])
if n not in (64, 128) or not stat.S_ISREG(p.lstat().st_mode) or p.stat().st_size > 1024:
    sys.exit(1)
raw = p.read_bytes()
pattern = rb'[0-9a-f]{' + str(n).encode() + rb'}  data/a\.txt\n[0-9a-f]{' + str(n).encode() + rb'}  data/b\.txt\n'
sys.exit(0 if re.fullmatch(pattern, raw) else 1)
PY
}
validate manifest.sha256 64; validate manifest.sha512 128
[ "$(stat -c %s -- manifest.sha256)" = 154 ] && [ "$(stat -c %s -- manifest.sha512)" = 282 ] || fail 'unexpected manifest length'
printf 'manifest lengths: 154 and 282 bytes\n'
# Separate byte reconstruction, not another read of the source as the expected value.
timeout 10s /usr/bin/python3 -I - <<'PY'
from pathlib import Path
import hashlib
for alg in ('sha256','sha512'):
    expected = b''.join(hashlib.new(alg, x).hexdigest().encode() + b'  ' + name.encode() + b'\n'
        for name, x in [('data/a.txt', b'abc'), ('data/b.txt', b'abc\n')])
    if Path('manifest.'+alg).read_bytes() != expected:
        raise SystemExit('independent digest mismatch')
print('independent expected digest comparisons: 4')
PY
printf 'CP2 PASS: vectors, two manifests, independent hashes\n'

check() { timeout 10s "$1" --check --strict --warn -- "$2"; }
check sha256sum manifest.sha256; check sha512sum manifest.sha512
# Save the original digests in process variables, not a regenerating baseline.
base256=$(sha256sum -- manifest.sha256); base512=$(sha256sum -- manifest.sha512)
cp -- data/a.txt restored/data/a.txt; cp -- data/b.txt restored/data/b.txt
cp -- manifest.sha256 restored/manifest.sha256; cp -- manifest.sha512 restored/manifest.sha512
(cd restored; validate manifest.sha256 64; validate manifest.sha512 128; check sha256sum manifest.sha256; check sha512sum manifest.sha512)
cmp -s -- data/a.txt restored/data/a.txt; cmp -s -- data/b.txt restored/data/b.txt
[ "$(stat -c '%d:%i' -- data/a.txt)" != "$(stat -c '%d:%i' -- restored/data/a.txt)" ] || fail 'not independent copy'
[ "$(stat -c '%d:%i' -- data/b.txt)" != "$(stat -c '%d:%i' -- restored/data/b.txt)" ] || fail 'not independent copy'
[ "$(stat -c %a -- restored/data/a.txt)" = 600 ] && [ "$(stat -c %a -- restored/data/b.txt)" = 600 ] || fail 'unexpected copy mode'
printf 'CP3 PASS: baseline and restored bytes\n'

# A permission change is not a content change. Same private enclosing directory.
chmod 400 -- restored/data/a.txt
(cd restored; check sha256sum manifest.sha256)
[ "$(stat -c %a -- restored/data/a.txt)" = 400 ] || fail 'mode not changed'
chmod 600 -- restored/data/a.txt
printf 'abb' > restored/data/a.txt
# Capture failure immediately, not after another command.
if (cd restored; check sha256sum manifest.sha256); then fail 'unexpected modified-file acceptance'; else rc=$?; fi
[ "$rc" -eq 1 ] || fail "unexpected mismatch status $rc"
printf 'modified SHA-256 status=%s\n' "$rc"
if (cd restored; check sha512sum manifest.sha512); then fail 'unexpected SHA-512 modified-file acceptance'; else rc=$?; fi
[ "$rc" -eq 1 ] || fail "unexpected SHA-512 mismatch status $rc"
printf 'modified SHA-512 status=%s\n' "$rc"
# Create a NEW candidate manifest, never overwrite the trusted baseline.
(cd restored; sha256sum -- data/a.txt data/b.txt > changed.sha256; validate changed.sha256 64; check sha256sum changed.sha256)
cp -- data/a.txt restored/data/a.txt
(cd restored; check sha256sum manifest.sha256)
printf 'CP4 PASS: metadata limitation, modification and substituted baseline\n'

rm -- restored/data/b.txt
if (cd restored; check sha256sum manifest.sha256); then fail 'unexpected missing-file acceptance'; else rc=$?; fi
[ "$rc" -eq 1 ] || fail "unexpected missing status $rc"
printf 'missing status=%s\n' "$rc"
(cd restored; timeout 10s sha256sum -c --strict --ignore-missing -- manifest.sha256)
printf 'ignore-missing status=0 (incomplete)\n'
cp -- data/b.txt restored/data/b.txt
if (cd empty; check sha256sum ../manifest.sha256); then fail 'unexpected wrong-root acceptance'; else rc=$?; fi
[ "$rc" -eq 1 ] || fail "unexpected wrong-root status $rc"
printf 'wrong-root status=%s\n' "$rc"
printf 'CP5 PASS: missing-file and working-directory checks\n'

# All raw check inputs below contain only known safe synthetic paths.
cp -- manifest.sha256 mixed.sha256
printf 'not a checksum line\n' >> mixed.sha256
if sha256sum -c -- mixed.sha256; then printf 'mixed nonstrict status=0\n'; else fail 'unexpected nonstrict result'; fi
if check sha256sum mixed.sha256; then fail 'unexpected strict acceptance'; else rc=$?; fi
[ "$rc" -eq 1 ] || fail "unexpected strict status $rc"
printf 'mixed strict status=%s\n' "$rc"
head -n 1 -- manifest.sha256 > subset.sha256
cat manifest.sha256 manifest.sha256 > duplicate.sha256
check sha256sum subset.sha256; check sha256sum duplicate.sha256
printf 'subset and duplicate raw statuses=0\n'
for m in subset.sha256 duplicate.sha256 mixed.sha256; do
  if validate "$m" 64; then fail "scope admission accepted $m"; else rc=$?; fi
  [ "$rc" -eq 1 ] || fail 'validator did not return rejection'
done
# Path escape example is just text; never send it to sha256sum -c.
{ printf '%s  ../outside.txt\n' "$a256"; tail -n 1 -- manifest.sha256; } > outside.sha256
if validate outside.sha256 64; then fail 'path admission failed'; else rc=$?; fi
[ "$rc" -eq 1 ] || fail 'unexpected validator status'
printf 'CP6 PASS: format and coverage rejection\n'

# Exact expected tree, before final baseline and cleanup (no generic tree hash).
timeout 10s /usr/bin/python3 -I - <<'PY'
from pathlib import Path
import stat, os
for root in (Path('data'), Path('restored/data')):
    if not stat.S_ISDIR(root.lstat().st_mode) or {p.name for p in root.iterdir()} != {'a.txt','b.txt'}:
        raise SystemExit('unexpected inventory')
    for name, payload in [('a.txt',b'abc'),('b.txt',b'abc\n')]:
        p = root/name; s = p.lstat()
        if not stat.S_ISREG(s.st_mode) or s.st_nlink != 1 or s.st_uid != os.getuid() or stat.S_IMODE(s.st_mode)!=0o600 or p.read_bytes()!=payload:
            raise SystemExit('unexpected file content or metadata')
PY
[ "$(sha256sum -- manifest.sha256)" = "$base256" ] && [ "$(sha256sum -- manifest.sha512)" = "$base512" ] || fail 'baseline changed'
check sha256sum manifest.sha256; check sha512sum manifest.sha512
(cd restored; check sha256sum manifest.sha256; check sha512sum manifest.sha512)
printf 'CP7 PASS: independent final inventory, metadata and baseline checks\n'

[ "$(pwd -P)" = "$lab" ] && [ "$(stat -c '%d:%i' -- .)" = "$lab_id" ] || fail 'workspace identity changed'
# Verify exact object inventory and reject unexpected types before any cleanup.
timeout 10s /usr/bin/python3 -I - <<'PY'
from pathlib import Path
import stat, os
files={'data/a.txt','data/b.txt','restored/data/a.txt','restored/data/b.txt','manifest.sha256','manifest.sha512','restored/manifest.sha256','restored/manifest.sha512','restored/changed.sha256','mixed.sha256','subset.sha256','duplicate.sha256','outside.sha256'}
dirs={'data','restored','restored/data','empty'}
seen=set()
for p in Path('.').rglob('*'):
    name=str(p); s=p.lstat(); seen.add(name)
    if s.st_uid!=os.getuid() or not ((name in files and stat.S_ISREG(s.st_mode) and s.st_nlink==1) or (name in dirs and stat.S_ISDIR(s.st_mode))):
        raise SystemExit('unexpected cleanup object')
if seen != files | dirs: raise SystemExit('cleanup inventory mismatch')
PY
rm -- data/a.txt data/b.txt restored/data/a.txt restored/data/b.txt manifest.sha256 manifest.sha512 restored/manifest.sha256 restored/manifest.sha512 restored/changed.sha256 mixed.sha256 subset.sha256 duplicate.sha256 outside.sha256
rmdir -- restored/data restored data empty
cd -P -- "$HOME"
[ "$(stat -c '%d:%i' -- "$lab")" = "$lab_id" ] || fail 'cleanup identity mismatch'
rmdir -- "$lab"
[ ! -e "$lab" ] && [ ! -L "$lab" ] || fail 'cleanup incomplete'
trap - EXIT
printf 'CP8 PASS: guarded cleanup\n'
)
```

### 9.3 Interpret the eight checkpoints

| Checkpoint | Expected evidence | Policy lesson |
|---|---|---|
| 1 | Non-root, no capabilities, private directory identity | Prevent unintended scope expansion |
| 2 | Two known-answer vectors; four independently constructed manifest digest records | Test exact bytes/encoding, not trust of arbitrary sources |
| 3 | Both algorithm checks match in both roots; byte equality, separate inodes | Restoration check must address intended root and object scope |
| 4 | Permission-only change still matches; content change status 1; new baseline passes | Content-only hash and expected-reference trust are separate |
| 5 | Missing status 1, ignore-missing status 0 with another match, wrong-root status 1 | Partial verification is not complete acceptance |
| 6 | Mixed syntax default status 0, strict status 1; subset/duplicate raw status 0, validator rejects | Format checking is not inventory checking |
| 7 | Exact expected ordinary names, owner/mode/content; original manifest digests unchanged | Independent evidence and baseline preservation |
| 8 | Identity and object inventory admitted, explicit known-file cleanup, path absent | Do not delete unknown state |

Actual author-side observation (E; your environment may differ): GNU Coreutils 9.7, Bash 5.2, Python 3.13 on Debian 13.3 Linux OverlayFS under ordinary non-root identity. All eight final checkpoints completed, including expected nonzero negative tests. The actual synthetic data manifests had the predicted record grammar. For the SHA-256 second file `abc\n` the digest was `edeaaff3f1774ad2888673770c6d64097e391bc362d7d6fb34982ddf0efd18cb`; for SHA-512 it was `4f285d0c0cc77286d8731798b7aae2639e28270d4166f40d769cbbdca5230714d848483d364e2f39fe6cb9083c15229b39a33615ebc6d57605f7c43f6906739d`. Do not copy these observations as your own evidence. Expected warning diagnostics on stderr are part of negative tests, not unresolved errors if the corresponding status and condition were explicitly checked. In a real failure investigation retain stdout, stderr and status separately without exposing secrets.

### 9.4 Interrupted-run recovery and no-tool fallback

The block prints the exact private path and device:inode identity after admission. If interrupted, do not run a wildcard removal or `rm -rf`. Confirm from an independently authorized session that the printed path is still inside your authorized home, has the same identity and UID, is not a link, and contains only the expected named ordinary objects at the expected phase (compare the script's checkpoint operations); ensure no process still uses it. Remove only individually verified fixture files, then empty directories with `rmdir`. If any identity, mount or inventory is ambiguous, preserve it and request assistance. If failure occurred before the identity was printed, do not guess which directory to delete; inspect and establish provenance first. No cleanup of pre-existing user data is authorized.

On systems without the GNU commands, use the conceptual predictions and known-answer outputs, mark live work P, and consult the approved platform's checksum utility. Other platforms may use `shasum` or platform-specific hashing commands with different output, path syntax and options; do not assume GNU `-c`, `--strict` or escaping is available. WSL, network filesystems and native Windows filename rules, ACLs and access behaviors require separate testing. If only Python is absent, in an authorized lab the simple two-file checksum creation and check workflow can be studied after manually verifying the exact fixed paths, but the structured admission, independent digest and cleanup helper gates remain P. Do not run the full block with missing prerequisites or claim a full pass.

## 10. Industry applications and trade-offs

| Engineering discipline | Representative artifact and workflow | Evidence / trade-off |
|---|---|---|
| Software engineering and backend | Build immutable versioned artifact; signed release manifest; verify before deployment | Release identity, verified required file set, compatible runtime and tests; digest alone cannot prove code safety |
| Debian package management | APT verifies authenticated repository release metadata, package index hashes and package bytes | Use approved trust configuration; repository authentication is distinct from each package having its own signature; compromised signing authority remains a risk |
| Data engineering | Dataset snapshot/shards, schema/version manifest and pipeline output verification | Complete unique shard inventory, digest, row/schema and data-quality checks; same bytes do not establish correct semantics |
| ML and MLOps | Weights, tokenizer, configs, checkpoint shards and evaluation artifacts | Pin immutable version, validate every required object, reject extras per policy, load only with trusted safe loader and validate results |
| AI infrastructure and platform | Large staged artifacts across hosts or object storage | Stream verification, control concurrency and retry budget, avoid assuming object-store ETag equals SHA-256; use provider-documented checksum semantics |
| SRE and DevOps | Configuration drift, backup manifests and rollback release | Separate expected digest from current state, approved update of baseline, track failure/coverage metrics and restore evidence |
| Security and governance | Artifact authenticity, tenant separation and protected evidence | Trusted signer, authorization, version/freshness, audit records; prevent secret hash leakage and unapproved cross-tenant deduplication |

For a model delivery, do not treat a matching digest as permission to deserialize untrusted model formats: model loading can carry executable behavior or exploit parser bugs. Verify provenance and format/loader policy independently. For a dataset, identical file hashes do not guarantee label quality, fairness, schema alignment or legal usage rights. For backups, protect manifest and independent recovery references; hash match after restore is only a content gate. For supply-chain release, do not sign or approve an unreviewed hash simply because it was produced locally. A valid signature on a malicious or wrong version is possible if the trusted authority approved it or was compromised. Keep risk boundaries clear.

## 11. Independent exercises — attempt without copying the guided script

Work only with small newly created synthetic files in an admitted ordinary environment. Design your own evidence; do not read solutions into your answer. If a tool is missing, record P and explain the intended test. No external inputs or real secrets are needed.

1. Explain the difference between checksum, cryptographic hash, CRC, digest encoding, encryption and signature. Include one limitation of each.
2. Derive the hexadecimal width and byte width of SHA-256 and SHA-512. Explain why SHA-512/256 is not SHA-256.
3. Predict padded block counts for 0, 55, 56, 64, 111, 112 and 128-byte messages under both algorithms. Explain why this does not change the file's size.
4. Generate a trusted known-answer test for exactly three ASCII bytes, then a four-byte newline-terminated input. Capture statuses and explain the difference.
5. Design a two-file manifest for different safe ASCII names with SHA-256 and SHA-512. Verify expected unique coverage and explain why generation status matters.
6. Copy the fixture to another fresh directory, verify from the correct root and demonstrate (with synthetic paths only) how a wrong root can cause failed or misleading verification.
7. Alter a single byte in a separate copy, compare against unchanged expected manifest, capture nonzero status and restore from the original. Explain why regenerating a baseline would not be a valid repair of trust.
8. Construct a missing-file case with one other matching file. Explain why ignore-missing is inappropriate for a full restoration and what an intentional partial verification should report.
9. Design a local malformed record and a valid subset/duplicate manifest using only predetermined known paths; compare default and strict behavior, then reject invalid coverage separately. For out-of-scope path examples, test admission as text only; do not send them to a checker.
10. Demonstrate a permission-only change on your own synthetic copy, verify unchanged content digest and separately report mode, type, owner and inventory. Explain metadata limitations.
11. Calculate text manifest storage for 10,000 names averaging 24 bytes, then estimate one-pass verification time for 12 GiB at 150 MiB/s. State assumptions and why measured I/O may differ.
12. Draw a trust-chain architecture for a software release or dataset, distinguishing expected version, trusted signer/key, digest, verification, safety and application test. Explain how to prevent accepting an older valid release. No actual key or repository changes.
13. Design a model checkpoint verification and rollback runbook with multiple shards, exact unique inventory, protected baseline, staged validation, failure classification, no automatic baseline overwrite and independent backup recovery. Define evidence and operational limits.

## 12. Evidence, mastery gate and handoff

### 12.1 Evidence record template

| Field | Learner record |
|---|---|
| Date/environment, utility version, shell, filesystem | Record verified values; avoid disclosing unnecessary system details |
| Authorization and safety admission | Non-root identity, scope, private root, no competing writers, limits |
| Algorithm and expected-reference source | Which algorithm, exact immutable version, provenance and trust mechanism |
| Expected inventory and grammar | Unique names, object types, count, logical lengths, metadata policy |
| Predicted result for each check | Status and explanation before execution |
| Observed result | Record actual status, relevant bounded stdout/stderr, digest match/mismatch |
| Coverage and independent verification | Unique required names checked, byte/metadata comparison, extras and missing paths |
| Negative tests | Modified, missing, wrong root, malformed and subset/duplicate cases |
| Discrepancies and recovery | Root cause evidence or unresolved blocker; original baseline preserved |
| Cleanup | Known fixture identity and removal verified; unexpected state preserved |
| Acceptance decision | Pass only when required checks and scope gates satisfied; distinguish P |

### 12.2 Proposed assessment rubric (20 points)

| Criterion | Points |
|---|---:|
| SHA-2 concepts, exact bytes, padding, digest encoding and security-property distinctions | 4 |
| Manifest generation and positive SHA-256/SHA-512 verification with captured status | 4 |
| Negative testing and status interpretation; missing, malformed, modified and wrong-root cases | 4 |
| Exact scope/coverage and separate metadata verification; guarded cleanup | 4 |
| Trust-chain and industry design, privacy, capacity and recovery reasoning | 4 |

Proposed mastery threshold: 16/20, plus mandatory safety and correctness gates. Any unauthorized path, secret handling, unsafe manifest execution, unverified baseline replacement, false claim that a hash proves authenticity, or misclassification of failed/incomplete checks as a complete pass invalidates the practical gate regardless of score. Required live outcomes cannot be replaced by copied author evidence. Explain without notes how a digest is computed, why SHA-256 yields 64 hex digits, why relative paths matter, why `--strict` is not a security policy and why a matching digest obtained from an untrusted source does not establish authenticity. Demonstrate both a valid and intentionally mismatching check and retain the status. If the environment blocks a required test, mark P, retain the learning evidence and repeat in an authorized environment before mastery.

### 12.3 Curriculum handoff

Next: [Lesson 23 — cmp, diff and file integrity comparison](23-cmp-diff-and-file-integrity-comparison.md) develops exact and textual comparisons, directory comparison and difference/error statuses. Reuse these checksum gates in [Lab 04 — archive, checksum and restore verification](../Labs/04-archive-checksum-and-restore-verification.md), [Lesson 38 — backups and restoration](../SC10-Backups-Synchronization-and-Restore/38-backup-copy-rotation-restore-and-verification.md) and [Project 03 — verified dataset backup and disaster recovery](../Projects/03-verified-dataset-backup-and-disaster-recovery-drill.md). This lesson is not the full backup, digital signature, package management or cryptographic engineering curriculum. Author review and learner mastery are separate; advance only after recording required learner evidence.
