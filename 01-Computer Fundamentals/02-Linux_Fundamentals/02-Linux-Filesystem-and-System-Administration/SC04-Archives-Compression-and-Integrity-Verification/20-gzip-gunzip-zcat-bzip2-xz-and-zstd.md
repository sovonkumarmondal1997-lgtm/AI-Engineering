# 20 — gzip, gunzip, zcat, bzip2, xz and zstd

> **Curriculum:** `01-Computer Fundamentals/` → `02-Linux_Fundamentals/` → `02-Linux-Filesystem-and-System-Administration/` → `SC04-Archives-Compression-and-Integrity-Verification/`
>
> **Scheduled file:** 20/70. **Original lesson:** 20. **Type:** theory, guided practical investigation and independent assessment. **Suggested study time:** 3–4 hours (a planning estimate, not a mastery threshold).
>
> **Evidence:** D = documented behavior; I = illustrative model; S = simulation (paper or executed as specified); E = observed execution; P = pending live verification. Unless stated otherwise, predictions and conceptual examples are D/I, not measurements. Record your own E evidence.

## 1. Purpose and learning outcomes

A dataset, log segment, package, model artifact or backup stream can be expensive to store, transmit and repeatedly read. Lossless compression is an engineering technique for reducing the number of bytes used to represent data without sacrificing any original byte. Choosing a codec is not simply choosing the smallest output: compatibility, encoding latency, decoding latency, memory, concurrent load, data integrity and recovery matter. This lesson builds on the archive architecture in Lesson 19 and capacity accounting in Lesson 13. It does not teach model quantization, lossy image/audio codecs, full backup orchestration, compression-library programming or cryptographic signing.

By the end, you should be able to:

- Explain why a lossless decoder reconstructs exactly the original byte sequence and why no compressor makes every possible input shorter.
- Distinguish a codec, encoded format, compressed stream, archive, file extension and filesystem allocation.
- Explain the high-level mechanisms and format structure of gzip/DEFLATE, bzip2, xz/LZMA2 and Zstandard; understand why levels, data distribution and dictionaries affect resource use.
- Compress a known ordinary file without replacing it, test its encoded stream, independently decode it to a fresh destination, and verify size, bytes and expected digest.
- Use `gzip`, `gunzip`, `zcat`, `bzip2`, `xz` and `zstd` with correctly interpreted operands, stream options, error statuses and tool-specific memory settings.
- Calculate compression ratio, fractional size, savings, expansion, throughput, bandwidth savings, break-even latency and storage headroom.
- Design and interpret a fair bounded codec experiment. Reject unsupported claims about a universally fastest or most efficient codec.
- Explain why testing an encoded stream is not authentication, why advertised output size cannot be trusted as an enforcement boundary and why a compressed tar file has two separate validation layers.
- Select a defensible format for AI dataset distribution, logs, software artifacts and model checkpoints, while preserving original data and respecting the recovery boundary.

## 2. Prerequisites, progression and safe admission

| Prerequisite | Retrieve and apply; do not re-study the full topic |
|---|---|
| Stage 1 Module 01 — command line and streams | Quoting, filenames, redirections, stdout/stderr, exit status, pipes, `pipefail`, subshells, command lookup and ordinary file operations |
| [Lesson 03 — filesystem objects](../SC01-Filesystem-Architecture-and-File-Search/03-file-types-inodes-links-and-directory-entries.md) | Regular files, hard links, symbolic links, device/inode identity |
| [Lesson 11 — find](../SC01-Filesystem-Architecture-and-File-Search/11-find-by-name-type-size-time-owner-and-permissions.md) | Scoped file inventories and safe pathname handling |
| [Lesson 06 — ownership and permissions](../SC02-Users-Groups-Permissions-and-Privilege-Management/06-ownership-chown-chgrp-and-permissions-chmod.md) | Permissions of source and output directories |
| [Lesson 07 — umask](../SC02-Users-Groups-Permissions-and-Privilege-Management/07-symbolic-and-octal-permissions-and-umask.md) | Restrictive creation modes and inheritance caveats |
| [Lesson 10 — least privilege](../SC02-Users-Groups-Permissions-and-Privilege-Management/10-sudo-su-least-privilege-and-safe-visudo-concepts.md) | Ordinary account execution and authorization |
| [Lesson 13 — df and du](../SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/13-df-du-filesystem-capacity-and-inode-usage.md) | Logical lengths, allocation, free blocks/inodes and unit conversions |
| [Lesson 18 — durability](../SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/18-sync-buffered-writes-and-data-durability.md) | Completion, publication and persistence are different |
| [Lesson 19 — tar](19-tar-archive-creation-listing-and-safe-extraction.md) | Archive versus compression, trusted fixture and member admission |

**Study sequence:** Read §§3–8, predict the results on paper, inspect the installed help and manual pages, then run §9 in one ordinary Bash session. Interpret the output and compare it with the predicted relationships. Attempt §11 without copying the guided script or relying on the worked answers. Record discrepancies rather than forcing a result. The prerequisite roadmap is not evidence that you have mastered it.

**Safety classifications:** R = observation; F = bounded changes to new private synthetic fixtures; V = authorized disposable VM with dedicated bounded resources; H = high-impact operation, excluded. The guided exercise is F, with R inspection. It uses only local, self-generated text and its derived streams. It does not process external archives, change system configuration, install packages, invoke privileged commands, decompress real model weights or use an actual production log. No external data, network, secret, device node or shared production directory is an input.

Admission: ordinary non-root GNU/Linux Bash, no effective/permitted capabilities, trusted installed binaries, authorized local home directory, no competing writers, 32 MiB available and 100 available inodes, known compatible GNU tools, and at least 256 MiB of permitted virtual-address-space headroom for the example's process limit. These are proposed laboratory limits, not universal production thresholds. The Bash subprocess limits each regular output file to 1 MiB, virtual memory to 256 MiB per process, core-file size to zero, and each codec operation to ten seconds. Decoder-specific limits are additional. A private fixture is created with mode 0700. If a prerequisite is unavailable, record P, do not install or elevate to force success. If the available home is remote, shared, unfamiliar or contains production data, select an independently authorized disposable Linux VM before starting. Limits here are not a hostile-input sandbox; they do not bound aggregate resources across all processes or all files, and are not permission to decode untrusted data.

## 3. Compression fundamentals and architecture

### 3.1 What compression does

Consider a text sequence containing the same sensor record 4,096 times. Its file has 4,096 separate records, but the repeated text supplies an opportunity to encode the same information with fewer bytes. An encoder detects patterns and writes a structured byte stream that a compatible decoder can interpret. The encoded output includes information such as headers, coding parameters and possibly checksums. Lossless means exact reconstruction of bytes, including whitespace, binary zeros and line terminators. It does not mean exact restoration of inode identity, directory layout, ACLs or original ownership.

```text
Known original bytes X
        |
        v
   [encoder: format + preset + optional dictionary]
        |
        v
Encoded bytes Y = C(X)  ---> stored file / network stream
        |
        v
   [matching decoder + required dictionary]
        |
        v
Restored bytes X'          verify X' == X
```

The lossless requirement is `D(C(X)) = X` for every supported input X and its corresponding decoder configuration. Encoding is not encryption. Anyone with the appropriate decoder and required dictionary can normally read the data. A digest is not compression: a fixed-length hash cannot reconstruct an arbitrary input. A lossy transformation intentionally discards information; model quantization, image resampling and audio coding may alter the content itself. Do not conflate them with byte-for-byte lossless compression.

### 3.2 Why redundancy matters

Several families of techniques help explain actual codecs:

| Technique | Conceptual operation | Important limitation |
|---|---|---|
| Run-length encoding (RLE) | Replace consecutive identical symbols with a count and value | Alternating or random-like symbols may cost more than literals |
| Dictionary / LZ-style matching | Refer to previously occurring byte sequences by a distance and a length | Search effort, history/window size and decoder memory matter |
| Burrows–Wheeler transform (BWT) | Reorder a block reversibly so related contexts often cluster together | Transform alone is not a compressor; block memory and subsequent encoding matter |
| Entropy coding | Assign shorter representations to more predictable symbols or sequences | Coding tables, symbol distributions and framing have costs |

For an I example, suppose a toy format stores a run as exactly two bytes (one count, one symbol), supports counts 1–255 and has no framing. Six ASCII A bytes can be represented as `[6, A]`, reducing six bytes to two. Six alternating A/B bytes become six count/symbol pairs, increasing six bytes to twelve. This is not the on-disk representation of any of the four CLI codecs. It illustrates why a method's benefit depends on data.

No injective lossless mapping can shorten every n-byte string: there are 256^n possible n-byte inputs but fewer distinct byte strings of length strictly less than n. Mapping every input into those shorter strings would cause collisions, so a decoder could not reconstruct all of them. Good encoders handle incompressible data by choosing an appropriate representation, often storing raw blocks or accepting framing overhead. Already compressed media, encrypted material and some dense numeric arrays can have little exploitable redundancy at the outer codec layer. Do not assume every model checkpoint is compressed or incompressible; evaluate its actual serialization and workload.

### 3.3 Format, algorithm, container and metadata

The codec defines how data is encoded and decoded; the file format specifies framing and fields a decoder expects. The file extension is a convention, not proof of format, valid content or provenance. An ordinary compressed file may contain multiple concatenated members or frames, but it is not a general directory archive with a full pathname inventory. A tar stream supplies that packaging layer, while a compressor operates on the serialized bytes. ZIP, covered next, supports separately compressed archive members.

| Utility family | Conventional extension | Core mechanism | Framing and integrity awareness |
|---|---|---|---|
| gzip / gunzip / zcat | `.gz` | DEFLATE: LZ77-style matches and Huffman coding | One or more members, optional original name/time, CRC32 and original size modulo 2^32 |
| bzip2 / bunzip2 / bzcat | `.bz2` | Block sorting (BWT), move-to-front, run-length and Huffman stages | Block-based stream, checks for accidental data corruption |
| xz / unxz / xzcat | `.xz` | Normally LZMA2: dictionary matching with range-coded symbols and optional filters | Stream, blocks, index, footer; selectable data integrity check (normally CRC64 in CLI) |
| zstd / unzstd | `.zst` | LZ-style sequences; Huffman and finite-state entropy coding | Frames, blocks, optional original length, optional dictionary ID and content checksum (low 32 bits of XXH64) |

These are conceptual summaries, not full specifications. The CLI can recognize more than one format depending on build and invocation. In particular, raw DEFLATE, zlib framing and gzip framing are different representations even if they share a compression mechanism. A `.zip` is not a `.gz`. An xz container can contain filter chains beyond the default. Zstd can also use a separately trained dictionary; the receiver must have the compatible dictionary when one is required. An identifier alone is not the dictionary content or an authentication guarantee. This lesson does not train dictionaries.

### 3.4 Internal behavior in Linux

```text
 source pathname -> VFS access check -> ordinary file / open descriptor
                                            |
                                      read / page cache
                                            |
                               codec process in user space
                               + buffers / match dictionary
                               + block / entropy processing
                               + format and check generation
                                            |
                       stdout -> shell-created output FD or pipe
                                            |
                                   kernel write / cache
                                            |
                                  destination filesystem
```

These command-line compressors normally execute in user space. The shell resolves redirections before starting the command. A file output is opened or created by the shell (subject to permissions and mask); the codec writes to its stdout descriptor. With a pipe, the receiving process reads the byte stream; stderr remains a separate diagnostic channel. Data can travel through kernel pipe buffers without first storing the entire uncompressed stream on disk, but decoder history, buffers and the downstream consumer still use memory. Filesystem compression is a different storage-layer mechanism; `stat` and `du` from Lesson 13 remain important when measuring logical length versus allocated bytes. Encoder success means its requested operations succeeded as reported; it does not imply a durable commit, safe extraction or complete source snapshot.

## 4. Gzip, gunzip and zcat

### 4.1 DEFLATE and gzip members

DEFLATE can represent repeated sequences as references into a sliding history (up to 32 KiB) plus literal symbols and Huffman coding. It can also use uncompressed blocks. A gzip member wraps this encoded payload with a header, optional fields and a trailer carrying a CRC32 and a 32-bit size field for the uncompressed data modulo 2^32. A stream can concatenate members; a compatible gzip decoder expands them in order. `gzip -l` is a convenience summary, not a general reliable output bound: in GNU gzip the uncompressed size and CRC for a multi-member stream refer to the last member, and the size field can wrap for large members. Count actual decoded bytes only within a trusted, bounded operation. Neither CRC32 nor the stored size authenticates a sender.

The default gzip file-mode operation may replace the named input with its compressed counterpart after successful compression; gunzip may similarly replace the compressed input with decoded output. This behavior is exactly why the laboratory uses stdout mode. `gzip -n` omits usual original filename and time information during compression; it helps remove metadata variation for these simple inputs but does not promise bit-identical compressed bytes across encoder versions, settings or builds. Do not use `-N` to restore names from unknown sources.

### 4.2 Command reference (GNU gzip)

Syntax pattern: `gzip [options] -- INPUT`; with `-c`, stdout contains the encoded/decoded bytes. Use a trusted fresh filename for a redirection. Without filenames, the utility can read stdin. `gunzip` and `zcat` are gzip-family invocation forms; check the installed implementation and aliases before scripting.

| Form (D; trusted fixtures only) | Purpose | Inputs and outputs |
|---|---|---|
| `gzip -n -c -- tiny.txt > tiny.gz` | Encode, preserve original | Reads ordinary file, writes new encoded stream through shell |
| `gzip -dc -- tiny.gz > restored.txt` | Decode without removing encoded source | `-d` selects decompression and `-c` selects stdout |
| `gunzip -c -- tiny.gz > restored2.txt` | Equivalent gzip-family decoding intent | Explicit stdout; preserve input |
| `zcat -- tiny.gz` | Stream decoded content | No paging or output limit by itself; only show known small text on terminal |
| `gzip -t -- tiny.gz` | Test integrity | Decodes/checks the stream and discards decoded bytes; can still consume resources |
| `gzip -l -- tiny.gz` | Inspect summary | Size/ratio information has limitations; not a validation or authorization gate |
| `gzip -1 -c -- sample.txt` | Lower preset | Faster-oriented encoding choice, not guaranteed faster on every input |
| `gzip -9 -c -- sample.txt` | Higher preset | More compression effort intended; measure actual result |
| `gzip -k INPUT` | Keep input in file mode on GNU gzip | Still creates a named output via codec; not used by lab |

GNU gzip normally uses level 6 by default; levels 1–9 are compression presets. `-d`, `-c`, `-t`, `-l`, `-k` and `-n` have specific roles; they are not arbitrary interchangeable letters. For gzip, status 0 means normal success, 1 an error and 2 a warning; the lab accepts only expected success or its specifically documented negative test. Do not suppress warnings merely to make a test pass. GNU gzip `-f` has force and pass-through behavior in some stdout situations; it is excluded, as are recursive file-mode operations. In GNU gzip, `zcat` may also accept other recognized formats; it does not guarantee that every input is gzip. Never use a force option to bypass a format rejection.

### 4.3 Preview versus validation

For a small known text fixture, `zcat` is useful for seeing decoded content without creating a file. For production, use a bounded decoder and consumer. A conceptual pipeline `gzip -dc -- known.gz | consumer` saves an intermediate file, not total decompression work. Piping through `head` can terminate the producer early (SIGPIPE), so it is not proof that the remainder is valid. `pipefail` and explicit status evaluation matter. Do not treat a partial preview or some correct prefix bytes as full-stream integrity. Do not display arbitrary binary content or secrets to a terminal. Inspecting an unknown stream can itself consume excessive memory/CPU or expose parser vulnerabilities.

## 5. bzip2, xz and zstd

### 5.1 bzip2: reversible block sorting and memory

Bzip2 typically divides input into blocks, transforms each block to group related byte contexts, transforms symbol representations and entropy-encodes the result. A decoder reverses these operations. It has no magic ability to predict all data. In bzip2 1.0.8, levels 1–9 select decimal block sizes of 100,000 through 900,000 bytes (default 9), not the same sort of search-effort knob as gzip. Small inputs that fit a block may yield identical encoded bytes at several levels or differ only in header fields. The selected block size influences decoder memory; changing a decompression level does not change the stored block size. `-s` reduces memory in supported versions at a speed/ratio cost, and is not the same option as gzip's `-S` suffix option.

| Form | Intent |
|---|---|
| `bzip2 -1 -c -- sample.txt > sample.bz2` | Encode with low block-size preset, preserve source |
| `bzip2 -t -- sample.bz2` | Check encoded stream |
| `bzip2 -dc -- sample.bz2 > restored.txt` | Decode to fresh stdout destination |
| `bunzip2 -c -- sample.bz2` / `bzcat -- sample.bz2` | Decoder invocation forms, when installed |

Typical bzip2 statuses: 0 normal; 1 environmental/operational problem; 2 corrupted compressed data; 3 internal consistency failure. The tool may replace input in ordinary named file mode; `-c` or supported `-k` preserve input. Avoid force, overwrite and link-breaking options. These are documented semantics; the lab exercises successful bzip2 tests, not each failure code.

### 5.2 xz: dictionary-oriented compression

XZ's usual LZMA2 filter exploits repeated byte sequences using a history dictionary and coding model. Larger dictionaries and more search effort can improve some compression workloads, but increase resource requirements; decoding a stream may require significant dictionary memory. A compressed `.xz` stream carries filter configuration, blocks and indexing/framing information; the integrity-check type can be selected when encoding. The standard CLI's usual CRC64 check is not authentication. Index sizes and reported stream lengths do not replace trusted independent limits. The legacy `.lzma` representation is not `.xz` and has different properties.

The `-0` through `-9` presets change dictionary size and other encoding parameters. `-6` is the usual default in XZ Utils. Higher settings are not inherently better for small inputs. `-e` changes compression effort in combination with a preset; it can consume additional time. `-T` controls threads; thread count and memory caps can change behavior. Explicit single-thread mode `-T1` is used for this small comparison. The xz manual's indicative single-thread compression/decompression memory for preset 0 is around 3/1 MiB and for preset 3 around 32/5 MiB; these are version-dependent algorithm estimates, not actual RSS measurements. Peak memory also depends on the file, executable, threading and platform.

| Form | Intent |
|---|---|
| `xz -T1 -0 -c -- sample.txt > sample.xz` | Bounded low preset encode to stdout |
| `xz -T1 --memlimit-decompress=64MiB -t -- sample.xz` | Format test with decoder memory admission |
| `xz -T1 --memlimit-decompress=64MiB -dc -- sample.xz > restored.txt` | Decode preserving original and encoded source |
| `xz -l -- sample.xz` | Inspect stream summary where supported |
| `unxz -c -- sample.xz` / `xzcat -- sample.xz` | Alternative decoder invocation names |

Memory restrictions during encoding and decoding are separate; xz can alter encoding settings when compression memory limits apply, while an incompatible decoder memory limit can cause a failure. Do not automatically relax it. Typical XZ Utils statuses are 0 success, 1 error, 2 warning without an actual error. `-k` is available to keep named input in applicable file modes. In the lab, the output-size, time and virtual-address limits are separate controls from the decoder limit; none is a comprehensive isolation policy.

### 5.3 Zstandard: configurable speed/ratio balance

Zstd encodes frames with block-level representations, literal data and repeated-sequence descriptions. Its encoding uses Huffman and finite-state entropy mechanisms. It may use an external dictionary for repeated small records or similar schemas; version, dictionary contents and negotiated decoder compatibility must be managed as dependencies. Frames may store uncompressed length, window information and an optional content checksum. The checksum is 32 bits derived from XXH64, not a 64-bit cryptographic signature. The tested CLI's checksum is enabled explicitly with `--check`. A compatible decoder reconstructs bytes from frame data and any required dictionary.

The ordinary Zstandard CLI levels 1–19 express different encoder configurations (usual default 3); fast modes and higher `--ultra` levels exist in supported builds but are excluded from this lab. Level numbers do not have comparable meaning across codecs. `-T1` specifies one compression worker when the build supports it; it can still involve I/O coordination, unlike `--single-thread`. Avoid unbounded auto-thread settings in shared workloads. Larger windows and long-distance matching can increase required decoder memory. Do not select a dictionary or long window without receiver compatibility and resource requirements.

| Form | Intent |
|---|---|
| `zstd -q --check -T1 -1 -c -- sample.txt > sample.zst` | Encode with explicit level, checksum and worker count |
| `zstd -q --memory=64MiB -t -- sample.zst` | Test with explicit decoder memory limit |
| `zstd -q --memory=64MiB -dc -- sample.zst > restored.txt` | Decode without replacing original |
| `zstd -l -- sample.zst` | Inspect available frame information |
| `unzstd -c -- sample.zst` | Alternative decoder form, if available |

Unlike gzip/bzip2/xz default named-file replacement, the Zstandard CLI normally retains input files; an explicit removal option exists and is not used. `-c` still makes output and source-preservation intent explicit. Do not rely on every `*cat` alias having identical force behavior: `zstdcat` in this CLI is documented as `-dcf`, so the guided procedure uses explicit `zstd -dc` instead. `-q` reduces ordinary progress/verbosity; the lab checks status and requires expected content. Unexpected diagnostics warrant investigation. A zero exit status denotes success; nonzero indicates failure in the tested CLI context. Do not import gzip's 1/2 meaning into zstd. Use the local manual for exact implementation-specific semantics. Explicit suffixes on memory limits are important; the author-side initial `-M64` form failed in the tested decoder, whereas `--memory=64MiB` succeeded.

### 5.4 Unified reference and portability boundaries

| Dimension | gzip | bzip2 | xz | zstd |
|---|---|---|---|---|
| Usual default level | 6 | 9 | 6 | 3 |
| Guided levels | 1, 9 | 1, 9 | 0, 3 | 1, 3 |
| Stdout output | `-c` | `-c` | `-c` | `-c` |
| Decode stdout | `-dc` | `-dc` | `-dc` | `-dc` |
| Test | `-t` | `-t` | `-t` | `-t` |
| Typical named-file mode | Replace input after success | Replace input after success | Replace input after success | Retain input |
| Main deployment question | Decoder ecosystem | Block size and older format support | Dictionary and decoder memory | Decoder versions, windows, dictionaries and throughput |

Options and default behavior above apply to the documented implementations, subject to file type, permissions, existing outputs and version. Do not assume a BusyBox applet, BSD tool, library binding or alternate program has identical switches. Check `command -v`, `--help`, `--version` and installed `man` entries. Consult the stage official documentation register. Shell startup configuration and environment variables such as `GZIP`, `BZIP`, `BZIP2`, `XZ_DEFAULTS`, `XZ_OPT`, `ZSTD_CLEVEL`, `ZSTD_NBTHREADS` and `TAR_OPTIONS` can influence some implementations. The exercise clears these known overrides in its own subshell. Configuration management should explicitly specify format, level, thread count, checks and approved versions. Do not silently assume defaults are invariant across releases.

## 6. Mathematical and engineering reasoning

### 6.1 Define units and metrics before comparing

Let O be original logical bytes, C compressed logical bytes, t_c elapsed encoding seconds and t_d elapsed decoding seconds. Use the same source data and units. For nonempty inputs and nonzero outputs:

- Compression ratio (original : compressed) = O/C : 1; larger is smaller compressed representation.
- Compressed fraction = C/O; compressed percentage = 100 × C/O.
- Space saving = O − C bytes; saving percentage = 100 × (O − C)/O. A negative saving indicates growth.
- Expansion on decoding = O/C times the encoded length. This is a measured relation for a known stream, not an admission rule for unknown input.
- Encode throughput = O/t_c; decode throughput = O/t_d (both in original/uncompressed bytes per second). If using compressed bytes as numerator instead, explicitly state it.
- Data rate in MiB/s = bytes per second / 1,048,576; a decimal MB/s uses 1,000,000. Do not mix the two.

For O = 0, original-relative ratios and savings percentages are undefined; record actual encoded length and status instead. For t = 0 at timer resolution, throughput is unavailable, not infinite. A tiny successful encoded file can be larger than the source. Logical byte savings may differ from allocated-space savings, billed storage, deduplicated capacity, transfer cost or sparse-file behavior. GNU gzip's displayed compression percentage can use format-specific accounting, so use actual logical lengths for this common comparison.

### 6.2 Worked example 1 — roadmap 100 MiB to 25 MiB

O = 100 × 1,048,576 = 104,857,600 B. C = 25 × 1,048,576 = 26,214,400 B.

Ratio = 100/25 = 4:1. Compressed fraction = 25/100 = 0.25, i.e. 25%. Saved = 75 MiB. Saving percentage = 75%. The phrase "75% smaller" refers to byte savings, not a ratio of 75:1. Decompression reconstructs 100 MiB (4× compressed length), so storing both files needs approximately 125 MiB of logical content before filesystem overhead and other reservations.

### 6.3 Worked example 2 — small-input overhead (E relationship from lab)

O = 6 B, C = 26 B. Ratio = 6/26 ≈ 0.2308:1. Fraction = 26/6 ≈ 4.3333. Saving = −20 B. Saving percentage = −333.33%. Output grows by about 333.33% and is about 433.33% of original length. The distinction matters in packaging many tiny records. This specific 26-byte result belongs to the tested gzip version/options and fixture, not all 6-byte inputs.

### 6.4 Worked example 3 — throughput and latency (I)

Suppose a 120 MiB dataset encodes in 3 seconds and decodes in 1.5 seconds, with compressed length 30 MiB. Encode throughput = 120/3 = 40 MiB/s. Decode throughput = 120/1.5 = 80 MiB/s. On a 20 MiB/s link, transfer of original bytes takes 6 s; transfer of encoded bytes takes 1.5 s. Under a serial encode-transfer-decode model with no overlap, compressed path takes 3 + 1.5 + 1.5 = 6 s, exactly equal to raw transfer. Equal transfer latency does not imply equal CPU cost. If data is reused, encoding may be amortized. If stages overlap, bottleneck throughput, queueing, startup and end-of-stream latency govern total time instead.

### 6.5 Worked example 4 — break-even bandwidth (I)

Compare raw transfer `O/B` with serial compression path `t_c + C/B + t_d` for rate B. Compression wins when `(O − C)/B > t_c + t_d`. For O = 120 MiB, C = 30 MiB, t_c = 3 s, t_d = 1.5 s, B_break = 90/4.5 = 20 MiB/s. At B = 10 MiB/s, raw = 12 s, compressed = 7.5 s, saving 4.5 s. At B = 100 MiB/s, raw = 1.2 s, compressed = 4.8 s; compression loses in this simplified latency model. It is not a universal network performance rule.

### 6.6 Worked example 5 — decoder memory and concurrency (I)

Suppose a measured representative decoder peak is 40 MiB per worker process; budget for these workers is 256 MiB, with 64 MiB reserved for coordinator and other overhead. The worker allowance is 192 MiB. `floor(192/40) = 4` workers by this conservative simplified model; 5 × 40 = 200 MiB exceeds 192. The 4-worker case still needs independent aggregate-memory and CPU-load measurement because RSS summation, shared pages, cgroup accounting, peak overlap, allocator behavior and page cache complicate the calculation. A virtual-address-space limit is not equivalent to RSS or physical memory. Select a format and concurrency limit based on receiver resources, not just encoder resources.

### 6.7 Worked example 6 — output headroom (I)

A trusted 25 MiB stream is known to restore to 100 MiB. Retaining the compressed stream and allocating a temporary new 100 MiB restoration alongside a previous 100 MiB published generation requires at least 225 MiB logical bytes if all occupy the same storage, before metadata, temporary workspace, quotas, reserved blocks, sparse/allocation effects and further simultaneous work. This is a planning estimate; it does not infer the actual output size of arbitrary input from an extension or ratio. Use storage checks from Lesson 13, and retain enough space for rollback and verification. The lab intentionally uses much smaller files and a fixed output limit.

### 6.8 Worked example 7 — transfer and retention cost (I)

Assume 200 GiB original data, compressed to 50 GiB, one paid transfer, and a purely hypothetical rate of 2 currency units/GiB. Original transfer costs 400 units, compressed 100 units, gross saving 300 units. If encoding, decoding, retained copies and operation cost total 120 units, modeled net saving = 180 units. Real prices, minimum billing increments, free allowances, CPU/network concurrency, workload latency and operational constraints must be evaluated; no cloud price or workload benchmark is asserted here.

## 7. Archive integration, compatibility and verification

### 7.1 Combining tar with codecs

Reuse Lesson 19's archive semantics. A tar archive has multiple members and metadata; a compressor encodes that archive stream. In GNU tar, explicit integration flags include `-z` (gzip), `-j` (bzip2), `-J` (xz) and `--zstd`. `-a` selects a compressor based on filename suffix on supported GNU tar versions. Do not use the filename as an independent format check. Availability of helpers, compile-time settings and consumer support differ. These are syntax patterns (not a command list to run on existing files):

| Create compressed tar from one trusted regular member | Matching listing form |
|---|---|
| `tar -czf bundle.tar.gz -- tiny.txt` | `tar -tzf bundle.tar.gz` |
| `tar -cjf bundle.tar.bz2 -- tiny.txt` | `tar -tjf bundle.tar.bz2` |
| `tar -cJf bundle.tar.xz -- tiny.txt` | `tar -tJf bundle.tar.xz` |
| `tar --zstd -cf bundle.tar.zst -- tiny.txt` | `tar --zstd -tf bundle.tar.zst` |

Only the gzip integration is run in §9. Archive creation using `-f` may truncate or replace an output; require a fresh private destination and no competing writer. The `tar -I` command selector can run an external command; do not accept it from untrusted input. Use explicitly approved helpers. Compressing already compressed members within a tar archive may produce little saving; headers and other members may still compress. The compressed archive's checksum or format test covers encoded stream consistency, not member safety, restored metadata, application-level correctness or authenticity. Listing only is not a complete integrity test. Use Lesson 19 for directory restoration. Here only a single known regular member is streamed to a new file and compared; no general archive extraction is authorized.

### 7.2 Independent verification workflow

```text
 trusted original + separately established expected digest
      |                     |
 encode with explicit options and preserve source
      |                     |
 test stream; capture status / diagnostics
      |
 decode into new private bounded output
      |
 verify exact expected bytes and logical length
      |
 compare trusted SHA-256 and expected source identity
      |
 approve separately (or reject and retain original)
```

A format integrity test (CRC, selected xz check, zstd checksum) detects many accidental corruptions, depending on check support and the stream. It may not detect a valid stream encoding the wrong data, missing intended members or malicious replacement. A CRC is not cryptographic authentication. A digest establishes correspondence to the expected bytes only when the expected digest itself is trusted and bound to the intended object/version; hashes alone do not establish origin. Lesson 22 owns deeper checksum and manifest methods. Lesson 23 owns `cmp`/`diff`; this lesson uses `cmp` for exact bytes and a known SHA-256 digest as independent validation. Compare command status (0 same, 1 different, other error for GNU cmp) as well as output. Preserve both original and encoded source until validated retention and recovery policy permits deletion. Keep failed partial outputs unpublished. A successful `-t` before actual decoding may introduce an extra full read and decode pass; weigh cost against verification needs. Check errors after the final operation too; a previous test does not eliminate change/race risks or future storage failures.

## 8. Safe execution, benchmarking design and resource controls

### 8.1 Safety principles

A small compressed object can expand dramatically, including multiple members, concatenated frames or nested encodings. Advertised length fields, extensions, compression ratios and successful listings cannot be treated as trusted capacity limits. Decoding to stdout still performs work and can overwhelm downstream memory, logging or pipes. `-t` still decodes/checks data; discarding output is not a CPU or memory bound. Deny unknown external inputs in this beginner lab. If an organizational workflow needs such input, arrange an authorized isolated disposable environment with updated approved tools, no secrets or host mounts, bounded output storage/inodes, enforced aggregate CPU/time and memory limits, no external network and a defined abort path. Set maximum input bytes, actual total output bytes and member count where applicable; limit nested layers; reject malformed/ambiguous content; use approved parsing/format admission; verify before promotion. These are design requirements, not a claim that a specific shell flag implements a complete security boundary.

- Use ordinary privileges. Avoid `sudo`, recursive compression, force (`-f`), remove-input options, replacing real files, unknown streams and remote data. Do not construct decompression bombs or hostile compressed fixtures.
- Shell `>` normally truncates an existing regular file before the compressor starts; `-c` does not protect an existing output path. In particular, redirecting to the source filename can destroy its data before compression. In a private lab, require a fresh path, enable noclobber, disallow links and competing writers. Noclobber is not general race-proof security. Do not use `>|` to override protections. Never direct decoded binary output to a terminal.
- Set explicit resource constraints. A file-size limit applies to each regular output file, not aggregate disk usage or all streams; `ulimit -v` limits per-process address space, not aggregate resident memory; `timeout` bounds a command's elapsed execution under the implemented signal handling, not every possible descendant. `-t` may discard bytes without reaching a regular-file output limit. No malicious input is admitted by the lab. Real isolation and resource policy are separately required.
- An error may leave a partial destination. Do not publish it as a success. Retain originals, inspect the exact private fixture and expected object identity; remove only admitted known files, then empty directories. Never use broad recursive cleanup in this exercise.

### 8.2 Fair performance experiment

Compare exactly the same immutable logical source bytes and record codec/version, preset, thread setting, checksum setting, hardware/OS context, input size/data pattern, compressed size, elapsed encoding and decoding times, resource measurements and verification result. Use representative datasets of equal input for each comparison; preserve a separate holdout to avoid choosing a codec merely for one convenient sample. Avoid mixing file I/O with in-memory throughput results without labeling the difference. Wall time includes waiting and process overhead; CPU time is a different metric. GNU time's `%M` is reported maximum RSS in KiB on Linux, not a measure of aggregate machine use. Do not divide by a zero rounded elapsed time. The tiny lab deliberately cannot resolve speed reliably. For a later authorized performance study, use repeated runs with bounded representative input, stable resources, consistent cache/warm-up policy and randomized run order; record medians and variation rather than one fastest observation. Do not flush system-wide caches or benchmark a production host merely to standardize results.

Decision sequence: (1) compatibility and trust requirements, (2) output and decoder resource constraints, (3) correctness and recoverability, (4) measured encoding/decoding speed and ratio, (5) total end-to-end cost and SLA. Reject any candidate that violates the first three gates regardless of ratio. A stronger ratio is useful only if the deployment can accept the resulting cost and resource contract.

## 9. Guided practical investigation — bounded local codec comparison

### 9.1 Admission and prediction

Before executing: choose a trusted authorized local home storage location (the script uses `$HOME`); read every command; check the required tools via their local help; ensure no competing writers, ordinary account with zero capabilities, adequate space/inodes and memory budget. The script is one Bash fence and should be run as a complete subshell, not copied piecemeal into a privileged shell. It creates an unpredictable private directory. Do not point any command at a different path. If a tool is missing, stop, record P for the relevant gate, and use the worked/supplied results below for conceptual learning; do not install tools or substitute flags blindly. The script uses `set -euo pipefail` as a conservative abort aid, explicit checks for known errors, `set -o noclobber` for fresh redirections and bounded commands. GNU time is an external program (not the Bash `time` keyword). Its elapsed result is recorded in seconds with hundredth-second display resolution. The test fixture is 60 KiB = 61,440 bytes, built from a 15-byte synthetic line repeated 4,096 times. All output filenames are fixed under the new directory. Expected source digests were independently calculated from literal synthetic payloads. No external compression sample is used.

Predict: (a) Which payload is likely to grow? (b) Will all decompressed files equal their sources? (c) Does the higher preset always produce a smaller file? (d) Will a concatenated pair of valid gzip members decode both payloads? (e) Does truncating a known stream make its format test fail? (f) Does a valid gzip stream prove its decoded tar members are safe? Write your reasoning before reading the author observations.

### 9.2 Execute the complete eight-checkpoint procedure

**Class F / R.** Normal shell redirections are permitted only inside the admitted private fixture. The negative test removes one byte from a self-created 26-byte gzip stream, not a malicious input or a system file. The gzip tar demonstration lists one known member and streams its content; no directory extraction. The timing comparison measures one call per setting, not a benchmark ranking. Do not modify or increase the supplied limits just to force a pass.

```bash
(
set -euo pipefail
set +o posix
set -o noclobber
umask 077
export LC_ALL=C
unset GZIP BZIP BZIP2 XZ_DEFAULTS XZ_OPT ZSTD_CLEVEL ZSTD_NBTHREADS TAR_OPTIONS
fail() { printf 'STOP: %s\n' "$*" >&2; exit 1; }
[[ $(id -u) != 0 ]] || fail 'non-root only'
awk '/^Cap(Eff|Prm):/ {n++; if ($2 !~ /^0+$/) bad=1} END {exit !(n==2 && !bad)}' /proc/self/status || fail 'capability admission'
for cmd in gzip gunzip zcat bzip2 xz zstd tar awk stat df find sort cmp sha256sum head cat timeout mktemp chmod mkdir rm rmdir id grep; do
  command -v "$cmd" >/dev/null || fail "missing utility: $cmd"
done
[[ -x /usr/bin/time ]] || fail 'GNU time required for this exercise'
cd -- "$HOME"
[[ $(df -Pk . | awk 'NR==2 {print $4}') =~ ^[0-9]+$ ]] || fail 'unknown byte capacity'
[[ $(df -Pi . | awk 'NR==2 {print $4}') =~ ^[0-9]+$ ]] || fail 'unknown inode capacity'
(( $(df -Pk . | awk 'NR==2 {print $4}') >= 32768 )) || fail 'less than 32 MiB available'
(( $(df -Pi . | awk 'NR==2 {print $4}') >= 100 )) || fail 'less than 100 inodes available'
ulimit -f 1024  # 1 MiB per regular output file in non-POSIX Bash
ulimit -v 262144 # 256 MiB virtual address space per process, KiB units
ulimit -c 0
lab=$(mktemp -d -- "$PWD/compression20.XXXXXXXX")
chmod u=rwx,go=,g-s -- "$lab"
[[ ! -L $lab && -O $lab && $(stat -c %a -- "$lab") == 700 ]] || fail 'private directory admission'
root_id=$(stat -c '%d:%i' -- "$lab")
trap 'rc=$?; if ((rc!=0)); then printf "STOP: inspect private fixture %q (identity %s); no automatic recursive cleanup\n" "$lab" "$root_id" >&2; fi' EXIT
cd -- "$lab"
printf 'PASS 1: admission and bounded private workspace\n'

# Checkpoint 2 — independent source bytes and integrity baseline.
printf 'alpha\n' > tiny.txt
awk 'BEGIN {for(i=0;i<4096;i++) print "sensor=42,ok=1"}' > sample.txt
[[ $(stat -c %s tiny.txt) == 6 && $(stat -c %s sample.txt) == 61440 ]] || fail 'fixture length'
source_hash=$(sha256sum tiny.txt sample.txt)
source_ids=$(stat -c '%d:%i:%s:%h' tiny.txt sample.txt)
[[ $(sha256sum tiny.txt | awk '{print $1}') == b6a98d9ce9a2d9149288fa3df42d377c3e42737afdcdaf714e33c0a100b51060 ]] || fail 'tiny trusted digest'
[[ $(sha256sum sample.txt | awk '{print $1}') == 7b4dc7b1c0b6eac61bddff499bcea72122c49c756d96f1fd65865bfe80e302b8 ]] || fail 'sample trusted digest'
printf 'PASS 2: 6-byte and 61440-byte sources verified\n'

# Checkpoint 3 — gzip, gunzip, zcat (all stream output).
timeout 10s gzip -n -c -- tiny.txt > tiny.gz
timeout 10s gzip -t -- tiny.gz
timeout 10s gzip -dc -- tiny.gz > gzip.out
timeout 10s gunzip -c -- tiny.gz > gunzip.out
timeout 10s zcat -- tiny.gz > zcat.out
for f in gzip.out gunzip.out zcat.out; do cmp -- tiny.txt "$f" || fail 'tiny round trip'; done
printf 'tiny: original=%s compressed=%s\n' "$(stat -c %s tiny.txt)" "$(stat -c %s tiny.gz)"
printf 'PASS 3: gzip, gunzip and zcat exact round trips\n'

# Checkpoint 4 — same input, two explicit levels per codec.
# GNU time stores elapsed seconds and maximum RSS in KiB; timing excludes
# subsequent verification. Zero displayed elapsed time means below resolution.
run_timed() {
  local dest=$1 timing=$2; shift 2
  [[ ! -e $dest && ! -L $dest && ! -e $timing && ! -L $timing ]] || fail 'output collision'
  timeout 10s /usr/bin/time -f '%e %M' -o "$timing" "$@" > "$dest" || fail 'codec or timing error'
}
printf 'codec level bytes compress_s compress_RSS_KiB decompress_s decompress_RSS_KiB\n'
keys=(gzip1 gzip9 bzip2_1 bzip2_9 xz0 xz3 zstd1 zstd3)
for key in "${keys[@]}"; do
  case $key in
    gzip1|gzip9) codec=gzip; level=${key#gzip}; ext=gz; enc=(gzip -n "-$level" -c); dec=(gzip -dc); test=(gzip -t);;
    bzip2_1|bzip2_9) codec=bzip2; level=${key#bzip2_}; ext=bz2; enc=(bzip2 "-$level" -c); dec=(bzip2 -dc); test=(bzip2 -t);;
    xz0|xz3) codec=xz; level=${key#xz}; ext=xz; enc=(xz -T1 "-$level" -c); dec=(xz -T1 --memlimit-decompress=64MiB -dc); test=(xz -T1 --memlimit-decompress=64MiB -t);;
    zstd1|zstd3) codec=zstd; level=${key#zstd}; ext=zst; enc=(zstd -q --check -T1 "-$level" -c); dec=(zstd -q --memory=64MiB -dc); test=(zstd -q --memory=64MiB -t);;
  esac
  packed="$key.$ext"
  run_timed "$packed" "$key.enc.time" "${enc[@]}" -- sample.txt
  timeout 10s "${test[@]}" -- "$packed" || fail 'format check'
  run_timed "$key.out" "$key.dec.time" "${dec[@]}" -- "$packed"
  cmp -- sample.txt "$key.out" || fail 'sample byte mismatch'
  [[ $(stat -c %s "$key.out") == 61440 ]] || fail 'restored length'
  [[ $(sha256sum "$key.out" | awk '{print $1}') == 7b4dc7b1c0b6eac61bddff499bcea72122c49c756d96f1fd65865bfe80e302b8 ]] || fail 'restored hash'
  read -r enc_s enc_rss < "$key.enc.time"
  read -r dec_s dec_rss < "$key.dec.time"
  printf '%s %s %s %s %s %s %s\n' "$codec" "$level" "$(stat -c %s "$packed")" "$enc_s" "$enc_rss" "$dec_s" "$dec_rss"
done
printf 'PASS 4: eight codec/level format tests and exact round trips\n'

# Checkpoint 5 — concatenate only two known gzip members; verify both.
cat -- tiny.gz tiny.gz > two.gz
cat -- tiny.txt tiny.txt > two.expected
timeout 10s gzip -t -- two.gz
timeout 10s zcat -- two.gz > two.out
cmp -- two.expected two.out || fail 'multi-member output'
[[ $(stat -c %s two.out) == 12 ]] || fail 'multi-member length'
printf 'PASS 5: two known gzip members decoded in order\n'

# Checkpoint 6 — negative test, no attempt to salvage partial output.
head -c -1 -- tiny.gz > truncated.gz
if timeout 10s gzip -t -- truncated.gz 2> truncated.err; then
  fail 'truncated gzip unexpectedly accepted'
else
  rc=$?
  [[ $rc == 1 ]] || fail "unexpected negative-test status: $rc"
  grep -qi 'unexpected end of file' truncated.err || fail 'unexpected diagnostic'
fi
printf 'PASS 6: truncated gzip rejected with status 1\n'

# Checkpoint 7 — tar integration, listing and single known member only.
timeout 10s tar --format=ustar -czf bundle.tar.gz -- tiny.txt
timeout 10s gzip -t -- bundle.tar.gz
[[ $(timeout 10s tar -tzf bundle.tar.gz) == tiny.txt ]] || fail 'unexpected tar inventory'
timeout 10s tar -xzOf bundle.tar.gz -- tiny.txt > tar.out
cmp -- tiny.txt tar.out || fail 'tar member mismatch'
printf 'PASS 7: compressed tar listing and member preview verified\n'

# Checkpoint 8 — source preservation, exact known inventory, guarded cleanup.
[[ $(sha256sum tiny.txt sample.txt) == "$source_hash" ]] || fail 'original digest changed'
[[ $(stat -c '%d:%i:%s:%h' tiny.txt sample.txt) == "$source_ids" ]] || fail 'original identity changed'
known=(tiny.txt sample.txt tiny.gz gzip.out gunzip.out zcat.out two.gz two.expected two.out truncated.gz truncated.err bundle.tar.gz tar.out)
for key in "${keys[@]}"; do
  case $key in gzip*) ext=gz;; bzip2*) ext=bz2;; xz*) ext=xz;; zstd*) ext=zst;; esac
  known+=("$key.$ext" "$key.enc.time" "$key.dec.time" "$key.out")
done
[[ $(stat -c '%d:%i' -- .) == "$root_id" && ! -L $lab && -O $lab ]] || fail 'root identity changed'
[[ $(printf '%s\n' "${known[@]}" | sort) == $(find . -mindepth 1 -maxdepth 1 -printf '%f\n' | sort) ]] || fail 'unexpected fixture inventory'
for f in "${known[@]}"; do
  [[ -f $f && ! -L $f && -O $f && $(stat -c %h -- "$f") == 1 ]] || fail 'unexpected object'
done
rm -- "${known[@]}"
cd -- "$HOME"
[[ ! -L $lab && -O $lab && $(stat -c '%d:%i' -- "$lab") == "$root_id" ]] || fail 'cleanup root identity changed'
rmdir -- "$lab"
[[ ! -e $lab && ! -L $lab ]] || fail 'cleanup incomplete'
printf 'PASS 8: originals preserved through checks; exact fixture removed\n'
)
```

### 9.3 Interpret the checkpoints

| Checkpoint | Prediction and independent verification | If it fails |
|---|---|---|
| 1 — admission | Ordinary UID, zero permitted/effective capabilities, supported utilities, known available space/inodes, private mode and process limits | Stop; use an admitted environment, not privilege elevation or higher limits |
| 2 — source | Tiny length 6 B; sample length 61,440 B; known digest and inode/length/link baseline | Inspect literal generation and line endings; do not accept unexpected bytes |
| 3 — gzip-family | gzip format test succeeds; gzip/gunzip/zcat decoded outputs match the tiny original | Inspect diagnostics and exact options; discard partial output only within known fixture |
| 4 — 8 codec/level trials | Each encoded stream passes its own format test; decoded size, bytes and trusted digest match sample | Record failing codec/version/status; no fallback to force or relaxed memory cap |
| 5 — concatenated members | Two copies of original tiny payload in order, 12 bytes; exact comparison | Verify inputs and local decoder support; a one-member result is not sufficient |
| 6 — truncated known gzip | Expected GNU gzip status 1 and unexpected-end diagnostic | Other statuses/diagnostics are unexpected; do not try to salvage or publish partial decoded output |
| 7 — tar integration | gzip test, exact one-member listing, single-member stdout matches source | Check both layers and stop on mismatch; do not extract unknown paths |
| 8 — cleanup | Both original digests and identities unchanged through experiments; exact expected private inventory, regular single-link objects, root identity and final absence verified | Stop; keep recovery record and inspect before manual cleanup |

Read the diagnostic output and exit status together. A PASS line is evidence of the particular explicit assertions, not proof of complete security or production readiness. If a failure interrupts the lab, the EXIT trap records the private directory path and root device/inode identity; it does not automatically recursively delete anything. Reconfirm that the recorded path is the same private directory (not a symlink, owned by you, mode 0700, matching device/inode), verify no processes are using it, inspect exact names/types and compare to the script's expected prefix of fixture creation. Remove only confirmed individually enumerated ordinary files of that failed run and then the empty directory. If identity or inventory differs, stop and obtain authorized assistance; no wildcard deletion, no `rm -rf`, no broad `$HOME` cleanup. Preserve evidence before removal if diagnosing a failure. If interrupted before a record exists, do not guess the directory name. The laboratory cleanup deletes only the synthetic data it created; in real workflows original-data deletion is a distinct authorized retention decision.

### 9.4 Author-observed sample results (E, not required exact compressed bytes)

The author-side test used GNU/Linux Debian 13.3, Bash 5.2.37, GNU gzip 1.13, bzip2 1.0.8, XZ Utils 5.8.1, Zstandard 1.5.7, GNU tar 1.35, overlay filesystem and an existing ordinary non-root identity. All eight final checkpoints passed. These values describe this specific source, options and versions. Your encoded sizes may differ across environments; the required invariants are format-test acceptance, byte/digest equality, original preservation and safe boundaries.

| Codec and level | Encoded bytes for 61,440 B | Original:compressed ratio (approx.) | Saving (approx.) |
|---|---:|---:|---:|
| gzip 1 | 386 | 159.17:1 | 99.372% |
| gzip 9 | 174 | 353.10:1 | 99.717% |
| bzip2 1 | 81 | 758.52:1 | 99.868% |
| bzip2 9 | 81 | 758.52:1 | 99.868% |
| xz 0 | 156 | 393.85:1 | 99.746% |
| xz 3 | 156 | 393.85:1 | 99.746% |
| zstd 1 | 37 | 1660.54:1 | 99.940% |
| zstd 3 | 37 | 1660.54:1 | 99.940% |

The sample is intentionally extremely repetitive, and the numbers are not typical model-weight compression ratios. Each of the eight settings returned a decoded length of 61,440 B and matched both the original and independent digest. Both sources remained unchanged through testing. The two known gzip members restored 12 bytes. The deliberately truncated gzip failed `gzip -t` with status 1 and the expected unexpected-end diagnostic. The compressed tar listing and known-member stdout comparison passed. The tiny gzip size was 26 B for a 6-byte source. Every measured encode/decode elapsed time was displayed as 0.00 seconds; all throughput estimates from these particular times are therefore unavailable. The separate review report records the reported maximum-RSS observations and their limitations. Do not rank codecs by speed from this result. Equal compressed sizes at two levels do not establish equal contents, resources or general effectiveness; byte identity of different compressed representations was not required.

### 9.5 No-tool or incompatible-environment fallback

If any utility is unavailable, use the worked examples and the E table above as supplied evidence from a different environment, compute the metrics independently, and design a command/verification plan from local documentation. Mark the missing live gates P; supplied evidence cannot replace your actual round trip. A course-provided fixed fixture may be used only after trust and resource admission; never download an arbitrary compressed file just to make a tool test pass. WSL's Linux filesystem inside the distribution and Windows-mounted paths may have different permission, allocation and I/O behavior; do not compare timing across them without controlling placement. Containers can limit visible resources and may not have the tools, and cgroup limits can be lower than the host's memory. A container is not automatically an isolation guarantee. On Fedora/RHEL, Debian/Ubuntu, Alpine/BusyBox, BSD and cloud images, availability and option support vary; package management belongs to Lessons 24–26, not this lab. Use installed versions and approved environments, not undocumented substitutions.

## 10. Troubleshooting, operational design and engineering applications

### 10.1 Diagnose failures systematically

| Symptom | Possible explanation | Safe verification / decision |
|---|---|---|
| `command not found` | Tool absent or PATH/configuration mismatch | `command -v`, approved local manual; stop and record P |
| Unknown option | Version/build/app differs; unsupported shorthand | Inspect local help; do not assume another utility's flag meaning |
| Format not recognized | Wrong codec, extension mismatch, invalid data | Confirm trusted provenance and expected format; reject unknown input, never force pass-through |
| Unexpected end / checksum failure | Truncation or accidental damage | Preserve source/diagnostics, reject partial restoration; retrieve independently trusted copy through authorized workflow |
| Permission denied | Source read or destination directory write/search restriction | Inspect exact source/destination metadata and identity; do not escalate or change system permissions |
| Existing destination | Redirection or codec would overwrite | Stop and choose a verified new private output; preserve previous version |
| No space / quota exceeded | Output allocation, inodes, quota or resource limit | Inspect `df`, `du`, expected length and approved storage policy; do not delete unrelated data |
| Decoder memory failure | Stored dictionary/window needs more than admitted decoder allowance | Record incompatible stream/settings; select approved compatible codec or regenerate trusted artifact at appropriate preset |
| Timeout / termination | CPU cost, contention, resource or signal restriction | Inspect exit status, avoid retry loops; quarantine partial output, preserve source |
| Valid test but wrong restored digest | Wrong artifact/version, stale expected digest, changed input or misleading assumptions | Compare trusted manifest, exact bytes and source identity; block promotion |
| Higher preset no saving | Data too small, similar settings, incompressible input | Measure representative inputs; do not increase level merely to force size difference |
| Valid decoded tar but unsafe members | Compression and archive admission are separate | Apply Lesson 19 policy; reject unsupported members; no extraction just because `-t` passed |

A failed operation can have more than one possible cause. Observe actual errors without assuming a single explanation. Do not use ignore-check or force options to recover a result for the mastery assessment. For genuine storage incidents, preserve evidence and use the approved recovery workflow rather than repeated invasive scanning. A checksum mismatch must not be resolved by replacing the expected digest with the observed one.

### 10.2 Workload selection and trade-offs

| Engineering domain | Typical scenario | Decision criteria |
|---|---|---|
| Software/backend | Transfer source or build artifact | Recipient format support, deployment decompression time, reproducibility, content verification |
| Data engineering | Ship partitioned CSV/JSON batches | Schema/data redundancy, parallel task granularity, read/write cost, consumer support; seekability and record indexing matter |
| DevOps/SRE | Compress closed rotated logs | Preserve active writer semantics; coordinate rotation, retention, investigation access and CPU budget |
| ML/MLOps | Package dataset or checkpoint | Serialization compatibility, training-worker startup, read bandwidth, storage costs, verified checkpoint metadata |
| Generative AI | Distribute tokenizer assets, logs or model manifests | Version/digest binding, receiver compatibility; don't confuse model parameter quantization with compression |
| Platform/cloud | Move artifacts between object stores and machines | Compute cost vs transfer cost, memory limits, end-to-end latency, retry and verification strategy |
| Distributed systems | Compress messages or records | Negotiated codec/dictionary versions, maximum decoded size, backpressure, error handling and independent integrity guarantees |

Gzip is frequently chosen where broad receiver support is a priority. Bzip2 may be needed for legacy pipelines or compatibility with existing datasets. Xz can be useful when storage/transfer reduction matters and the receiver can tolerate the chosen memory/time requirements. Zstd offers configurable speed/ratio/memory trade-offs and dictionary features; verify available decoder support. None of these tendencies constitutes a universal ordering. A container image layer, packaged ML artifact or dataset can already be compressed at another layer. Evaluate outer compression only with representative byte samples and controlled resource budgets. Many training systems need random access or independent chunks; one large sequential compressed stream can increase restore/read amplification. A block/record index, sharding or a format-specific reader may be preferable. Do not invent a new file format merely to reduce bytes. For log rotation, revisit the dedicated downstream lesson; compress a closed, consistent segment rather than assuming an active writer is safe to process.

### 10.3 Production-oriented handoff and reliability

For an approved compression job, declare source generation, immutable input or snapshot semantics, allowed object types, codec/version/options, expected digest, maximum output length, failure policy, identity, resource budget, receiver support and verification procedure. Write to a fresh temporary destination and reject partial or failed streams. Validate structure and expected content, then publish atomically when appropriate under the filesystem semantics in Lesson 18; durability and distributed consistency require additional work. Record generation IDs and independent integrity metadata. Store no private data in logs. Retain the independently usable original/backup until policy and verified restore authorize removal. A compressed copy on the same filesystem is not an independent backup. Audit storage allocation, retention, access controls and lifecycle separately. In production, encoder and decoder security updates are part of approved package management, not an ad hoc install during this exercise.

## 11. Independent exercises — attempt before consulting solutions

These tasks are intentionally not solved here. Use only a new admitted private fixture, trusted generated data, the safety controls in §8/§9 and no external streams. Written exercises require no system changes. If a practical tool is unavailable, record P, provide a paper plan, and do not mark that practical gate complete.

1. Explain to a beginner why byte-for-byte lossless compression is not encryption, a digest, tar archiving or model quantization. Draw encoder/decoder boundaries and identify which inputs and metadata each needs.
2. For a known input of 48 MiB and encoded output of 18 MiB, compute O/C, compressed percentage, saved bytes/MiB and saving percentage. Define the numerator and denominator.
3. For a 9-byte input with 31-byte encoded output, calculate the negative saving percentage and distinguish percentage growth from percentage of original size.
4. A serial job encodes 180 MiB into 60 MiB in 4 seconds and decodes in 2 seconds. Compute both throughputs, break-even link rate, and raw/encoded time at 12 MiB/s and 60 MiB/s. Explain how overlap or repeated reuse would change the model.
5. Given a 192 MiB aggregate budget, 48 MiB non-worker allowance and 35 MiB per decoder, propose a conservative concurrency count and identify additional measurements needed before production admission.
6. Predict, then create a new small synthetic text fixture distinct from the guided sample. Use gzip stdout mode, `gzip -t`, `gunzip -c` and `zcat` to produce fresh outputs. Compare exact bytes and digest; prove original identity and content were retained. Include all command statuses.
7. With the same new input, compare at least two explicit levels of each available bzip2/xz/zstd codec within the same resource limits. Record codec version, size, timing resolution and memory observations. Verify each round trip; make no unsupported claim if elapsed time is unresolved.
8. Design a safe negative test using a truncated self-created small compressed stream (do not use external data or malicious examples). Predict the diagnostic and status class from the relevant local manual, run a bounded format test and explain why any partial output is rejected.
9. Design a bounded inspection workflow for known compressed text. Explain why `head` and `-t` are not sufficient resource or full-stream validation gates. Explain why shell redirection can clobber data even when the codec preserves its input.
10. Given a compressed stream with an advertised original size, unknown source provenance and a user request to decode it on a production host, produce a rejection/escalation decision and an isolation specification without executing the stream.
11. Package two small trusted regular files with tar and gzip in a fresh private workspace; inspect both layers and verify the intended member bytes using Lesson 19's admission model. Explain which integrity properties remain unverified. Do not generalize to arbitrary external archives.
12. Select a format/preset policy for (a) broadly compatible artifact delivery, (b) long-term archival with a decoder memory constraint, and (c) high-rate training dataset ingestion. State assumptions, receiver support, resource bounds, measurements and fallback; choose no universal winner.
13. Defend your work without AI or notes: distinguish gzip members, bzip2 blocks, xz streams and zstd frames, interpret a failed stream test versus a wrong digest, explain a successful byte comparison versus a durable backup, and justify what evidence you would require before promoting a compressed checkpoint.

## 12. Evidence, mastery gate and curriculum handoff

### 12.1 Learner evidence record

Copy this template into your own learning record; avoid collecting real usernames, absolute home paths, secrets, or production files. Use synthetic names and anonymized environment identifiers.

| Field | Learner record |
|---|---|
| Date / environment / kernel / Bash | |
| Filesystem type and authorized private context | |
| Codec versions / GNU time version / availability | |
| Admission (UID non-root, capabilities zero, space/inodes, limits) | |
| Fixture generation method, input size, expected trusted digest | |
| Predicted codec behavior and reasoning | |
| Per-setting format, preset, thread/check flags, encoded length | |
| Elapsed encode/decode time, timing resolution, reported maximum RSS | |
| Ratio, saved bytes, saving percentage, valid throughput or N/A | |
| Format test status / diagnostic / decompression status | |
| Independent `cmp`, length and expected digest verification | |
| Original source identity and digest preservation | |
| Negative-test status and why accepted/rejected | |
| Tar stream/member verification and limits | |
| Cleanup identity and absence verification | |
| Limitations, P gates, discrepancy analysis | |
| Industry decision and justification | |

### 12.2 Proposed assessment rubric (20 points)

| Criterion | Points | Acceptance evidence |
|---|---:|---|
| Fundamentals and architecture | 3 | Correct lossless property, redundancy and archive/codec distinction; internal explanation |
| Command and format knowledge | 4 | Correct tool-specific syntax, presets, memory and replacement semantics |
| Safe practical execution | 5 | Admitted ordinary account, bounded fixture, explicit output handling, no unsafe flags, guarded cleanup |
| Independent integrity and negative evidence | 4 | Correct matching bytes and trusted digest, all original inputs preserved, expected rejection and clear status interpretation |
| Quantitative and engineering judgment | 4 | Correct ratio/percentage/throughput/headroom and justified codec selection with limitations |

Suggested learning gate: at least 16/20 **and** all safety-critical requirements, all required live round trips and integrity checks in an admitted environment, original preservation, cleanup, and oral defense without notes. Any unsafe operation, unresolved required mismatch, unverified required tool or skipped live gate prevents mastery regardless of total score. A paper exercise or author's E observation cannot replace missing learner E evidence. Record P and complete the relevant gate later in an authorized environment. This rubric is an author-designed recommendation; the overall stage assessment policy takes precedence.

### 12.3 Handoff

You have reached the end of the compression lesson, not the end of this subcategory or module. Next: [Lesson 21 — ZIP, unzip and archive integrity](21-zip-unzip-and-archive-integrity.md). Then [Lesson 22 — checksum verification](22-sha256sum-sha512sum-and-checksum-verification.md) and [Lesson 23 — file integrity comparison](23-cmp-diff-and-file-integrity-comparison.md). Reuse this controlled workflow in [Lab 04 — archive, checksum and restore verification](../Labs/04-archive-checksum-and-restore-verification.md). Independent backup/restore and retention are owned by [Lesson 38 — backup copy rotation and restore verification](../SC10-Backups-Synchronization-and-Restore/38-backup-copy-rotation-restore-and-verification.md). Resource limits and log lifecycle are elaborated in [Lesson 35 — ulimit and prlimit](../SC08-Resource-Limits-Kernel-Parameters-and-Isolation/35-ulimit-prlimit-and-resource-limits.md) and [Lesson 30 — log rotation and retention](../SC06-Systemd-Services-and-Logging/30-var-log-logs-logrotate-and-retention.md). These downstream files are curriculum references, not a claim that they have already been authored or frozen. Study only the current lesson until instructed to progress.
