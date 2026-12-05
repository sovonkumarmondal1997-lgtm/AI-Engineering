# 32 — Compressed streams: zcat, zgrep and zstdcat

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `03-Linux-Text-and-Data-Processing/`  
**Subcategory:** `SC09-Compressed-Streams-and-Log-Processing/`  
**File:** `32-compressed-streams-zcat-zgrep-and-zstdcat.md` (32/59)  
**Version:** 1.0 — reviewed lesson candidate; unconditional freeze withheld.  
**Review date:** 2026-12-05.  
**Suggested study time:** 3–4 hours plus remediation (planning estimate).

## 1. Purpose, prerequisites and scope

A service may rotate yesterday's logs into `app.log.gz` or `app.log.zst`. You want to count failures without leaving a large plaintext copy on disk. Compressed-stream utilities decode bytes and pass them to ordinary text-processing commands. They do not parse application records, certify data provenance or automatically protect a machine from excessive expansion.

The attached module roadmap §5, File 32 requires gzip/zcat, zgrep, zstdcat, integrity tests, bounded resource usage, late truncation detection and distinction between archives and compressed streams. Its three-line fixture and two-error count are reproduced below. The original prompt supplies the research, safe execution, progression, evidence and review gates. All 59 file names and 12 child directories match in the roadmap, prompt and available dated Computer Fundamentals tree. The exact earlier `Computer_Fundamentals(2).md` revision named by the prompt is unavailable; earlier lesson content and learner mastery are not inferred from file names.

```text
01-Computer Fundamentals/
└── 02-Linux_Fundamentals/
    └── 03-Linux-Text-and-Data-Processing/
        └── SC09-Compressed-Streams-and-Log-Processing/
            └── 32-compressed-streams-zcat-zgrep-and-zstdcat.md
```

| Reuse | Entry diagnostic |
|---|---|
| Stage 0 bytes, storage and process fundamentals | Explain file bytes, RAM and a pipe separately. |
| Stage 1 overview and command-line module | Explain permissions, quoting, redirection, stdout/stderr and exit status. |
| Module 02 archives, compression and checksums | Distinguish archive packaging from compression; compare a known SHA-256. |
| Files 01–04, 17 | Distinguish LF count, literal matching and event aggregation. |
| Files 20, 22–25 | Explain partial output, byte offsets, encodings and record boundaries. |
| Files 26–31 | Explain why decoded structured data still requires a suitable parser. |

Remediate any failed diagnostic before advancing. No knowledge of Python, distributed computing, ML or compression mathematics beyond the preceding modules is required.

### 1.1 Learning outcomes

By the end you should independently be able to select the matching decompressor, predict a pipe's input and output, count compressed and uncompressed bytes separately, search compressed logs, distinguish no matches from failure, verify complete streams, detect late corruption, enforce a bounded workload, and reject incomplete or semantically incorrect reports without overwriting inputs. Explain and defend your result without copying commands.

Progression: concept → hand trace → guided demonstrations → failure experiments → integrated mini-project → independent practice → mastery check. File 33 owns detailed log grammar and timestamps, File 35 owns streaming/memory comparisons, File 36 owns SIGPIPE and pipeline failures, File 37 owns publication and durability, File 39 owns manifests; this lesson introduces only the parts needed for safe compressed streams. Lab 07 will reuse these demonstrations. No real service logs, archive extraction, distributed log platform or cloud spending.

## 2. From raw bytes to compressed streams

Lossless compression produces a different byte representation from which the original bytes can be recovered exactly by a compatible decoder. Repeated patterns and frequently occurring symbols can often be represented compactly. A tiny or already compressed file may grow because a format needs metadata and framing. Lossless does not imply encryption, authentication, redaction or lossless conversion of subsequent text operations.

A compressor is a program that reads bytes and encodes them. A decompressor reverses that encoding. A codec is the format/algorithm and its implementation. A compressed stream may contain multiple independently decodable units. GNU gzip ordinarily writes a gzip member containing a DEFLATE payload; Zstandard writes a frame containing compressed or other block types. Both may be concatenated; decoding concatenates the corresponding byte sequences without inserting record delimiters. [S01–S04]

```text
original bytes        compressed bytes             recovered bytes
  A A A ...   ──────> [header | payload | check] ──────> A A A ...
              encoder                            decoder

archive of multiple files (tar) -> optional compression (gzip/zstd)
compressed log file             -> decompressor -> one byte stream
```

A tar archive carries file entries and metadata; compression alone is not an archive inventory. A `.tar.gz` normally yields tar bytes after decompression, not directly readable log records. Never pipe an unknown archive to a terminal or extract it for this exercise. Even a correctly decoded tar stream is not a text dataset.

### 2.1 What happens internally (conceptual model)

1. The decoder reads a format header and establishes the decoding state.
2. It reads encoded blocks incrementally, reconstructs original bytes using the algorithm's history/window and coding tables, and sends bytes downstream as available.
3. At the appropriate boundary it checks supported integrity fields; it may discover truncation or a mismatching checksum only after producing output.
4. The decoder exits with a status. The next process must interpret the byte stream according to its declared text or structured-data format.

DEFLATE uses a history of earlier bytes (LZ77) plus Huffman coding [S11]; Zstandard combines match sequences with entropy coding. The exact algorithm design is outside this lesson. A gzip trailer contains CRC32 and an uncompressed-size field modulo 2^32. Zstandard frames may contain a content-size field and an optional four-byte content checksum derived from XXH64. Checksums detect many accidental corruptions but are not cryptographic authentication. Frame-size metadata can be absent or insufficient to predict total expansion, especially with concatenated units. [S02–S04]

Common initial magic bytes (hex): gzip `1f 8b`, with DEFLATE method byte `08`; ordinary Zstandard frame `28 b5 2f fd`. These are clues, not full validation. Zstandard also defines skippable frames; the narrow lab project accepts only ordinary initial frame magic. A suffix can lie, an initial header can be valid while the rest is corrupt, and a multi-format decoder may accept other formats. Do not infer strict format identity from success alone.

### 2.2 What a pipe changes

```text
 .gz/.zst file -> [decoder] --stdout--> [kernel pipe] --> [grep/wc/awk]
                    | stderr                               | stderr
                 status D                                status C
```

The kernel pipe has finite buffering and transfers bytes; it does not preserve application record boundaries. A slow reader can block the producer. There may be decoder state, a long record buffer, a sorting buffer or a large aggregation state despite streaming. If the reader exits early, a producer may encounter a broken pipe/SIGPIPE or another write error. This depends on scheduling and buffering; never promise a specific exit code in every preview. [S05,S06]

A complete verified scan must reach the end of every admitted member/frame, account for every stage's status, and validate output. A preview with `head`, `grep -q`, or `grep -m` may be valuable for exploration but is not that scan.

## 3. Command reference and selection

The following are GNU gzip 1.13 and Zstandard CLI 1.5.7 target interfaces. Check `command -v` and local help before using options; similarly named tools from zutils, BusyBox, BSD or other builds can differ. [S01,S03,S04,S07]

| Command / option | Input and output | Side effect / limitation |
|---|---|---|
| `gzip -n -c FILE > NEW.gz` | Compress to stdout; shell writes named new file | `-n` omits original name/time metadata; not a universal reproducible byte guarantee. |
| `zcat FILE.gz` | Decodes to stdout; equivalent to GNU `gzip -dc` | Preserves named source; does not necessarily enforce gzip-only identity. |
| `gzip -t FILE.gz` | Integrity test, no decoded stdout | Nonzero means error or warning; full decoding can consume resources. |
| `gzip -l FILE.gz` | Metadata/list display | For multi-member input, uncompressed size and CRC describe last member, not total decoded bytes. |
| `zgrep -n -e 'PATTERN' FILE.gz` | Search decoded lines with line numbers | GNU gzip wrapper; some grep options (e.g. `-r`, `-z`) unsupported. Can search plain input. |
| `zgrep -F -c -e 'ERROR' FILE.gz` | Count matching lines | Not occurrence count; not a schema or severity parser. |
| `zstd -q --check -c FILE > NEW.zst` | Compress to stdout with checksum requested | `-q` reduces routine messages; check failure status. |
| `zstdcat FILE.zst` | Decode to stdout; reference CLI uses `-dcf` | Force behavior can pass unrecognized plain input through. Not an admission gate. |
| `zstd -q -dc -M64MB FILE.zst` | Decode to stdout with decoder-memory option | Not a whole-process RAM or output-byte limit; supported alternate codecs may be auto-detected. |
| `zstd -t FILE.zst` | Decode/test without retaining raw copy | Not a resource cap or semantic check; optional checksum behavior matters. |
| `zstd -l FILE.zst` | List available frame metadata | Content size can be unavailable; not an independent full scan. |

Never use `gzip FILE` or `gunzip FILE.gz` on an important original: ordinary file-to-file mode may replace the source. Use stdout mode into a fresh private output. Do not add `-f` to force overwrite, `--rm` to delete input, or options that ignore checksums. Redirection opens a destination before the utility starts; a failing command may leave a truncated/partial file. Keep stdout data and stderr diagnostics separate.

Select the codec based on trusted metadata and local version, not on speed claims or suffix alone. Use zgrep for convenient bounded gzip-text searches; use explicit decoder + appropriate parser when you need separate stage statuses, data contracts, output caps or Zstandard processing. Some zstd builds decode gzip and other formats too; do not assume cross-codec behavior, or that GNU zgrep automatically handles Zstandard. Verify both supported format and expected decoded content independently.

## 4. Safe laboratory setup and admission

Use an approved Linux VM, native Linux private directory, WSL 2 guest filesystem or isolated unprivileged container. The examples need Bash, GNU gzip/zcat/zgrep, Zstandard CLI, grep, mawk-compatible awk, GNU Coreutils (`head`, `tail`, `wc`, `cmp` from diffutils, `od`, `tr`, `sha256sum`, `timeout`, `ln`, `mktemp`) and no network. Check versions and package origin. No root, no host mounts containing secrets, no real logs or shared writable directories. If a tool is missing, use the documented example with manual prediction and mark that live gate pending; install only trusted distribution packages in an authorized environment with separate consent.

Lab contract: trusted synthetic input only; compressed file ≤64 KiB, decoded project bytes ≤64 KiB, output sentinel 65,537 bytes, per-decoder wall time 5 s, initial scratch budget 100 MiB. The setup contains only small fixtures, including a benign 70,000-byte boundary sample. Check available space, inodes and memory before starting (`df -h .`, `df -i .`, `free -m`). Stop if the budget is not available. No hostile inputs or decompression-bomb experiments. A compressed-size limit alone is not safe; a memory option is not an output limit, and `timeout` is not a CPU/memory/IO isolation guarantee. Use external resource isolation for untrusted workloads; it is outside this lab.

Run B01 in a **dedicated ordinary-user Bash session** in an approved writable parent. It changes the current directory into a newly created private sandbox. Run B02 onward in that same session, in order. To repeat, start a fresh sandbox; never reuse the paths in an existing dataset. `set -euo pipefail` is used for these controlled blocks, not as a substitute for explicit status policy. Expected negative commands are deliberately guarded. `set -C` (noclobber) protects normal redirections to existing regular files; it is not a general sandbox/security boundary. The examples create files only in this sandbox. Stop on any unexpected failure. Record path for cleanup; do not paste commands into production shells.

<!-- execution-block: B01 -->
```bash
if [ "$(id -u)" -eq 0 ]; then printf 'Non-root lab required\n' >&2; exit 1; fi
set -euo pipefail
umask 077
export LC_ALL=C
unset GREP GZIP ZSTD_CLEVEL ZSTD_NBTHREADS
for tool in gzip zcat zgrep zstd zstdcat grep awk wc cmp od tr sha256sum timeout head tail ln mktemp find; do
  command -v "$tool" >/dev/null || exit 1
done
lab=$(mktemp -d ./compressed-streams-lab.XXXXXX)
cd -- "$lab"
mkdir input output expected scripts
set -C
printf 'INFO req-1 ok\nERROR req-2 rate\nERROR req-3 timeout\n' > input/log.txt
printf 'INFO req-4 ready\n' > input/quiet.txt
printf 'ERROR req-9 invalid extra\n' > input/malformed.txt
printf 'INFO req-5 ok' > input/no-lf.txt
: > input/empty.txt
printf 'INFO req-1 ok\nERROR req-2 rate\nERROR req-3 timeout\n' > expected/log.raw
printf 'INFO req-4 ready\n' > expected/quiet.raw
printf 'events\t3\nINFO\t1\nERROR\t2\n' > expected/log.tsv
printf 'events\t1\nINFO\t1\nERROR\t0\n' > expected/quiet.tsv
printf '\n' > expected/lf
for name in log quiet malformed no-lf empty; do
  gzip -n -c -- "input/$name.txt" > "input/$name.gz"
  zstd -q --check -c -- "input/$name.txt" > "input/$name.zst"
done
head -c -1 input/log.gz > input/bad.gz
head -c -1 input/log.zst > input/bad.zst
cat input/log.gz input/log.gz > input/multi.gz
cat input/log.zst input/log.zst > input/multi.zst
cat expected/log.raw expected/log.raw > expected/multi.raw
printf 'events\t6\nINFO\t2\nERROR\t4\n' > expected/multi.tsv
cp -- input/log.txt input/plain.gz
cp -- input/log.txt input/plain.zst
cp -- input/log.zst input/wrong.gz
cp -- input/log.gz input/wrong.zst
awk 'BEGIN {for(i=0;i<5000;i++) print "INFO req-1 ok"}' > input/large.txt
gzip -n -c -- input/large.txt > input/large.gz
zstd -q --check -c -- input/large.txt > input/large.zst
ln -s log.gz input/link.gz
sha256sum input/*.txt input/*.gz input/*.zst > expected/input.sha256
printf 'setup=ready\n'
```

Expected stdout (whitespace in utility count columns may vary; diagnostics are separate):

```text
setup=ready
```

`head -c -1` is the GNU option to omit the last byte; it corrupts **only a new copy**. The link remains inside the private sandbox, solely to test the rejection policy. The manifest includes the link target through `sha256sum`; this is not a symlink inventory or authenticity proof. The expected files are independently written from the declared synthetic dataset, not obtained by copying decoder output.

Record tool versions (`gzip --version`, `zgrep --version`, `zstd --version`, `bash --version`, `grep --version`, `awk -W version`, `wc --version`) and current locale. Do not dump your environment variables. Compression sizes and diagnostics may vary by release; compare decoded bytes instead of compressed byte sequences unless you explicitly pin format, settings and version.

## 5. Guided demonstrations: predict, execute, verify

### 5.1 Verify format clues and byte-for-byte recovery

Predict the first bytes for the two formats. The roadmap example uses `gzip -c`; we add `-n` for stable omission of metadata and use the already-created compressed files. `cmp` returning 0 means the two files/streams have identical bytes; 1 indicates difference and greater than 1 indicates trouble. The checksum check later also detects changed original fixtures.

<!-- execution-block: B02 -->
```bash
od -An -N3 -tx1 input/log.gz | tr -d ' \n'; printf '\n'
od -An -N4 -tx1 input/log.zst | tr -d ' \n'; printf '\n'
gzip -t -- input/log.gz
zstd -q -t -- input/log.zst
zcat -- input/log.gz | cmp - expected/log.raw
zstdcat -- input/log.zst | cmp - expected/log.raw
printf 'both-codecs=verified\n'
```

Expected stdout (whitespace in utility count columns may vary; diagnostics are separate):

```text
1f8b08
28b52ffd
both-codecs=verified
```

In this small known fixture the full streams were consumed by `cmp` because the values are equal. On a difference, `cmp` may stop early; that mismatch is a rejection, not an integrity pass. The separate `-t` commands are meaningful here because input size and provenance are controlled. Do not use `-t` as a preflight on an unknown, potentially enormous compressed file.

### 5.2 Count and search gzip logs

Trace the source: INFO, ERROR, ERROR. Three LF-terminated physical lines, exactly two ERROR severity records under the declared simple grammar. `-F` searches literal text; `-E '^ERROR '` anchors the severity label in this fixture. `-c` counts selected lines, not multiple occurrences per line.

<!-- execution-block: B03 -->
```bash
zcat -- input/log.gz | wc -l
zgrep -c ERROR input/log.gz
zgrep -n -E -e '^ERROR ' input/log.gz
zstdcat -- input/log.zst | wc -l
zstdcat -- input/log.zst | grep -c -E -e '^ERROR '
```

Expected stdout (whitespace in utility count columns may vary; diagnostics are separate):

```text
3
2
2:ERROR req-2 rate
3:ERROR req-3 timeout
3
2
```

The commands process the same decoded text. `zgrep` internally invokes grep; it can hide the intermediate stage details behind a wrapper status. Do not choose it as an arbitrary structured-data parser. `zstdcat | jq` would be suitable only with the JSON/JSONL framing and validation contracts from Files 28–30. An `ERROR` substring within an INFO message is not necessarily an ERROR event; in this lesson the declared grammar makes the anchored pattern meaningful.

### 5.3 No match is not failure

GNU gzip's zgrep documents 0 for match, 1 for no match and 2 for trouble. For ordinary GNU grep, 0/1/2 have corresponding meanings. Decompressors have different status conventions; GNU gzip uses 0 success, 1 failure, 2 warning. Zstandard nonzero is failure for the lab policy; avoid hardcoding an undocumented full exit-code taxonomy. [S01,S03,S07,S08]

<!-- execution-block: B04 -->
```bash
if zgrep -c -E -e '^ERROR ' input/quiet.gz; then rc=0; else rc=$?; fi
printf 'no-match-status=%s\n' "$rc"
[ "$rc" -eq 1 ]
if zgrep -c -E -e '^ERROR ' input/bad.gz 2>output/zgrep.err; then rc=0; else rc=$?; fi
printf 'corrupt-search-status=%s\n' "$rc"
[[ $rc == 2 && -s output/zgrep.err ]]
if zstd -q -dc -M64MB -- input/quiet.zst | grep -c -E -e '^ERROR '; then
  stages=("${PIPESTATUS[@]}")
else
  stages=("${PIPESTATUS[@]}")
fi
printf 'quiet-stages=%s\n' "${stages[*]}"
[[ ${stages[*]} == '0 1' ]]
```

Expected stdout (whitespace in utility count columns may vary; diagnostics are separate):

```text
0
no-match-status=1
2
corrupt-search-status=2
0
quiet-stages=0 1
```

The corrupt search count is a **reference-environment observation**, not a universal result: the decoder emitted all matching text before discovering the missing final byte. Other implementations may emit less. Only the failure status matters. In a separate pipeline, `(decoder=0, grep=1)` means no matches, whereas any nonzero decoder status invalidates the result even when grep returns 1. Do not use `|| true` to normalize the entire pipeline. Avoid `grep -q` in a full validation pass.

### 5.4 Late truncation and masked producer failures

The trailer/frame end was deliberately truncated in B01. Predict whether a count can still look correct. Capture each command's status immediately; `PIPESTATUS` is a Bash array reset by subsequent commands. [S05,S06]

<!-- execution-block: B05 -->
```bash
for codec in gz zst; do
  if [ "$codec" = gz ]; then decoder=(zcat); tester=(gzip -t); else decoder=(zstdcat); tester=(zstd -q -t); fi
  if "${tester[@]}" -- "input/bad.$codec" 2>"output/test-$codec.err"; then rc=0; else rc=$?; fi
  printf '%s integrity-status=%s\n' "$codec" "$rc"
  [ "$rc" -ne 0 ]
  if "${decoder[@]}" -- "input/bad.$codec" 2>"output/decode-$codec.err" >"output/partial-$codec.txt"; then rc=0; else rc=$?; fi
  printf '%s decode-status=%s bytes=' "$codec" "$rc"; wc -c <"output/partial-$codec.txt"
  [ "$rc" -ne 0 ]
done
( set +o pipefail; zcat -- input/bad.gz 2>output/masked.err | wc -l; printf 'last-status=%s\n' "$?" )
if zcat -- input/bad.gz 2>output/checked.err | wc -l; then
  result=("$?" "${PIPESTATUS[@]}")
else
  result=("$?" "${PIPESTATUS[@]}")
fi
printf 'pipeline-status=%s stages=%s %s\n' "${result[0]}" "${result[1]}" "${result[2]}"
[[ ${result[1]} != 0 && ${result[2]} == 0 ]]
```

Expected stdout (whitespace in utility count columns may vary; diagnostics are separate):

```text
gz integrity-status=1
gz decode-status=1 bytes=51
zst integrity-status=1
zst decode-status=1 bytes=51
3
last-status=0
3
pipeline-status=1 stages=1 0
```

In the reference build both truncated files emitted all 51 original bytes. Do not require that output length or code 1 across versions; the nonzero producer/test result and rejection are the portable intent. With `pipefail` disabled the last command succeeds; enabling it exposes the failure. A later valid command cannot rescue a failed run. These partial files are **diagnostic only** and must not be published. Even comparing the decoded bytes with a trusted oracle cannot excuse a failed integrity status.

### 5.5 Multiple members and frames

A gzip file can hold several members and a Zstandard stream several frames. Both decoders concatenate the bytes of each unit. Record counts are additive only if boundaries are compatible: a missing newline can join two records. [S01–S04]

<!-- execution-block: B06 -->
```bash
gzip -t -- input/multi.gz
zstd -q -t -- input/multi.zst
zcat -- input/multi.gz | wc -c
zstdcat -- input/multi.zst | wc -l
zcat -- input/multi.gz | cmp - expected/multi.raw
zstdcat -- input/multi.zst | cmp - expected/multi.raw
gzip -l -- input/multi.gz | awk 'NR==2 {print "listed-uncompressed=" $2}'
```

Expected stdout (whitespace in utility count columns may vary; diagnostics are separate):

```text
102
6
listed-uncompressed=51
```

The last line documents an implementation behavior of gzip's list command on concatenated members; do not use it as a total uncompressed byte count. A full successful byte-count scan gives 102 bytes. Metadata alone is insufficient to establish integrity or capacity needs.

### 5.6 Detect format ambiguity instead of trusting a suffix

The following experiments use only the tiny known synthetic files. Some zstd builds support gzip, and zstdcat's force behavior can pass through unrecognized plaintext. This demonstrates why a successful decoder is not a strict format verifier. [S03,S04,S07]

<!-- execution-block: B07 -->
```bash
if zcat -- input/wrong.gz >output/wrong.raw 2>output/wrong.err; then rc=0; else rc=$?; fi
printf 'zcat-zstd-status=%s\n' "$rc"
[ "$rc" -ne 0 ]
zstdcat -- input/plain.zst | cmp - expected/log.raw
printf 'zstdcat-plaintext=passed-through\n'
zstd -q -dc -- input/wrong.zst | cmp - expected/log.raw
printf 'zstd-gzip=decoded\n'
zgrep -c -E -e '^ERROR ' input/plain.gz
```

Expected stdout (whitespace in utility count columns may vary; diagnostics are separate):

```text
zcat-zstd-status=1
zstdcat-plaintext=passed-through
zstd-gzip=decoded
2
```

The exact outcomes of B07 depend on build flags and utility implementation. If your locally tested build rejects a case that was accepted here, record it as a compatibility difference, not a reason to force it. Never send an unknown byte stream directly to the terminal. Use verified format metadata plus constrained validation, not only the suffix or a successful `zstdcat` call.

## 6. Worked calculations and engineering trade-offs

Let U be uncompressed bytes and C compressed bytes, both positive for the following ratios. Always name the direction of the ratio.

- Expansion/compression ratio = U/C (e.g. 4:1 means four original bytes per compressed byte).
- Compressed fraction = C/U.
- Storage saving (%) = 100 × (U−C)/U; negative means expansion during compression.
- For a valid zero-length input, saving fraction is undefined (division by zero); report bytes instead. If C=0, U/C is undefined; zero bytes are not evidence of a valid encoded empty stream.

Hand calculation for the roadmap fixture: `INFO req-1 ok` is 13 ASCII bytes + LF = 14; `ERROR req-2 rate` is 16 + LF = 17; `ERROR req-3 timeout` is 19 + LF = 20. Total U = 14+17+20 = 51 bytes; LF count = 3. In the reference environment both gzip and zstd outputs were 58 bytes: U/C = 51/58 ≈ 0.87931, saving = (51−58)/51 ×100 ≈ −13.73%. Tiny files can grow. The GNU gzip `-l` ratio has its own reporting convention and should not be substituted for the explicitly defined whole-file saving calculation.

Hypothetical workload (not measured): 25 compressed MB expands to 250 MB. Ratio 10:1, saving 90%; one full raw copy requires 250 MB of additional file content, not merely 25 MB. If read throughput is 50 MB/s compressed, ideal reading time is 25/50 = 0.5 s; decode at a hypothetical 100 MB/s uncompressed takes 250/100 = 2.5 s. Stages may overlap, so neither summing nor taking the maximum alone guarantees runtime; overhead, scheduling, CPU and storage contention matter. MB is decimal here. 250 MB/1,048,576 ≈ 238.42 MiB. Do not extrapolate one codec's performance from a three-line sample.

### 6.1 Observe the actual size rather than guess

<!-- execution-block: B08 -->
```bash
u=$(wc -c <input/log.txt)
for codec in gz zst; do
  c=$(wc -c <"input/log.$codec")
  awk -v u="$u" -v c="$c" -v codec="$codec" 'BEGIN {printf "%s raw=%d compressed=%d ratio=%.5f saving=%.2f%%\n",codec,u,c,u/c,100*(u-c)/u}'
done
zcat -- input/multi.gz | wc -c
```

Expected stdout (whitespace in utility count columns may vary; diagnostics are separate):

```text
gz raw=51 compressed=58 ratio=0.87931 saving=-13.73%
zst raw=51 compressed=58 ratio=0.87931 saving=-13.73%
102
```

The exact compressed byte counts in B08 are **observed on the reference environment**, not required for other versions. Recalculate using your actual sizes. Byte counts are not allocated filesystem blocks or process memory. Streaming avoids a full decoded disk copy, but CPU decompression and memory state still exist; storing a bounded stage can be a reasonable correctness trade-off. Repeated full scans cost CPU and IO. If many different analyses are required, evaluate a bounded validated copy versus repeated decompression in an authorized system; do not create plaintext copies of sensitive logs without authorization and retention controls.

### 6.2 Bounded preview versus full scan

A preview is not a complete read. A full scan with a byte limit can intentionally stop when the output exceeds a policy cap. A one-byte sentinel distinguishes exactly-at-limit from beyond-limit; test the count even if the decoder finished before the reader closed. A limit that truncates data without rejecting it is unsafe. Check every status; don't interpret expected early close as successful full decode. The project below implements this as a bounded staged copy, not as a production sandbox. [S10,S12]

## 7. Integrated mini-project: compressed event-log intake and summary

### 7.1 Problem, data contract and acceptance tests

You are building a small local verification exercise for a hypothetical service log. The task is to accept only known synthetic streams, reconstruct the trusted raw fixture, validate every physical record, and publish one TSV summary. This is not a general archive scanner or production log ingestion service. The trusted raw oracle and manually authored report are available precisely because this is a controlled test dataset; in a real service, trusted manifests, parser/schema validation and separate test oracles replace a full known copy. Do not claim arbitrary inputs can be proven identical to an unknown original.

Input contract: one private regular file (no symlink), basename restricted to letters/digits/dot/underscore/hyphen, specified gzip or zstd mode, compressed ≤65,536 bytes, ordinary initial magic matching chosen mode, decoded length 1..65,536 bytes, ASCII lines ending with LF. Each line consists of exactly `INFO` or `ERROR`, one space, `req-` and 1–6 ASCII digits, one space, 1–32 lowercase ASCII letters/hyphens beginning with a letter. Blank lines, extra fields, CR, tabs, malformed rows and final missing LF are rejected. Repeated request IDs are allowed; counts are events, not distinct requests. The raw bytes must match an independently trusted fixture and the aggregate must match a separately calculated summary. This explicitly narrower grammar does not validate all log formats or every member's codec identity; mixed-codec members are not independently classified. The lab uses known fixtures and a first-header check, not hostile format forensics.

Output contract: exactly three TSV rows with fixed labels `events`, `INFO`, `ERROR`, counts in decimal, LF terminators. Expected outputs: baseline 3/1/2; quiet 1/1/0; concatenated 6/2/4. No output if a decoder, validator or oracle fails. No overwrite even of a regular previous destination. The stage lives in a trusted private output directory. A same-filesystem hard link makes the verified report name visible only if the destination is absent; it does not guarantee crash durability, atomic multi-file commit or safety in an adversarial directory. Reuse detailed publication design in File 37. [S10,S13]

```text
admitted compressed fixture + trusted expected bytes + expected summary
      | header/size/path checks
      v
 timeout decoder -> head cap+1 -> private staged raw
      | any failed stage or excess bytes -> reject
      v
 LF/grammar checks + full raw equality -> fixed TSV counts
      | independent summary equality -> publish once (ln -T)
      v
 report + recorded status; remove owned stage files
```

### 7.2 Implement the bounded workflow

The following supplied Bash script reuses Module 01 and earlier filesystem checks. Read it line by line; do not memorize it blindly. It uses explicit failure categories: 10 input admission, 11 header, 12 cap, 13 decoder/pipeline, 14 record contract, 15 raw oracle, 16 report oracle, 17 publication or stage error. These are project-specific, not utility exit codes. Paths are constrained to the fresh synthetic sandbox; this does not defend against an attacker mutating directory contents concurrently. The only cleanup targets are two files owned by the newly created private stage and that empty directory. `timeout --kill-after=1s 5s` bounds ordinary decoder wall time (not an absolute resource guarantee). The output limiter captures at most 65,537 bytes, including if a decoder fails after writing all data.

<!-- execution-block: B09 -->
```bash
cat > scripts/intake.sh <<'BASH'
#!/usr/bin/env bash
set -euo pipefail
export LC_ALL=C
umask 077
unset GREP GZIP ZSTD_CLEVEL ZSTD_NBTHREADS
[[ $(id -u) != 0 && $# == 5 ]] || exit 10
codec=$1; name=$2; raw=$3; golden=$4; report=$5
for value in "$name" "$raw" "$golden" "$report"; do
  [[ $value =~ ^[A-Za-z0-9][A-Za-z0-9._-]{0,79}$ ]] || exit 10
done
src="input/$name"; oracle="expected/$raw"; want="expected/$golden"; dest="output/$report"
for d in input expected output; do [[ -d $d && ! -L $d ]] || exit 10; done
for f in "$src" "$oracle" "$want"; do [[ -f $f && ! -L $f ]] || exit 10; done
[[ ! -e $dest && ! -L $dest ]] || exit 17
bytes=$(wc -c < "$src") || exit 10
(( bytes > 0 && bytes <= 65536 )) || exit 10
magic=$(od -An -N4 -tx1 -- "$src" | tr -d ' \n') || exit 11
case "$codec" in
  gz) [[ $magic == 1f8b08* ]] || exit 11; decoder=(gzip -dc) ;;
  zst) [[ $magic == 28b52ffd ]] || exit 11; decoder=(zstd -q -dc -M64MB) ;;
  *) exit 10 ;;
esac
stage=$(mktemp -d output/.intake.XXXXXX) || exit 17
trap 'rm -f -- "$stage/raw" "$stage/report"; rmdir -- "$stage"' EXIT
# Both branches capture immediately, even when pipefail reports a failure.
if timeout --kill-after=1s 5s "${decoder[@]}" -- "$src" | head -c 65537 > "$stage/raw"; then
  stages=("${PIPESTATUS[@]}")
else
  stages=("${PIPESTATUS[@]}")
fi
n=$(wc -c < "$stage/raw") || exit 17
(( n <= 65536 )) || exit 12
[[ ${stages[0]} == 0 && ${stages[1]} == 0 ]] || exit 13
(( n > 0 )) || exit 14
tail -c1 -- "$stage/raw" | cmp -s - expected/lf || exit 14
# Reject any invalid line, even if it would not be counted as ERROR.
# Use an explicit literal single-space grammar, then length bounds.
awk '
  !/^(INFO|ERROR) req-[0-9]+ [a-z][a-z-]*$/ || length($2)>10 || length($3)>32 {bad=1; next}
  {n++; if($1=="INFO") info++; else err++}
  END {if(bad || n==0) exit 1; printf "events\t%d\nINFO\t%d\nERROR\t%d\n",n,info,err}
' "$stage/raw" > "$stage/report" || exit 14
cmp -s -- "$stage/raw" "$oracle" || exit 15
cmp -s -- "$stage/report" "$want" || exit 16
ln -T -- "$stage/report" "$dest" || exit 17
BASH
bash -n scripts/intake.sh
printf 'intake-script=syntax-ok\n'
```

Expected stdout (whitespace in utility count columns may vary; diagnostics are separate):

```text
intake-script=syntax-ok
```

The `req-` prefix is four characters, so length 10 means at most six digits. The anchored grammar requires at least one digit, exactly one ASCII space at each boundary and only admitted message characters. AWK sees one LF-delimited record per line; the final LF gate prevents an unterminated final record. The strict raw comparison protects against tool-specific oddities in malformed byte handling under this controlled contract. No output is published merely because an aggregate appears plausible. Source files and golden files remain untouched. The script has no dynamic code execution, no recursive scans and no in-place edit.

### 7.3 Verify success with both codecs, no-match and concatenated cases

<!-- execution-block: B10 -->
```bash
for codec in gz zst; do
  for name in log quiet multi; do
    bash scripts/intake.sh "$codec" "$name.$codec" "$name.raw" "$name.tsv" "$name-$codec.tsv"
    cmp -- "output/$name-$codec.tsv" "expected/$name.tsv"
    printf '%s-%s=verified\n' "$name" "$codec"
  done
done
cat output/log-gz.tsv
cat output/quiet-zst.tsv
cat output/multi-gz.tsv
```

Expected stdout (whitespace in utility count columns may vary; diagnostics are separate):

```text
log-gz=verified
quiet-gz=verified
multi-gz=verified
log-zst=verified
quiet-zst=verified
multi-zst=verified
events	3
INFO	1
ERROR	2
events	1
INFO	1
ERROR	0
events	6
INFO	2
ERROR	4
```

Independent reasoning: baseline has 3 records = 1 INFO + 2 ERROR; quiet has 1 INFO, so zero errors is valid; repeated members double the counts to 6/2/4 but not necessarily unique request IDs. Compare the two codec reports and the manual TSV oracle. These tests are bounded and do not establish a throughput guarantee.

### 7.4 Negative tests and preservation checks

For each row predict the project exit category and verify that the intended new output is absent. The first eight failures per codec check corrupt data, wrong magic, plaintext, unsupported records, missing LF, empty stream, oversized expansion and incorrect expected raw. A separate wrong-summary case exercises the semantic gate. We intentionally exercise only owned copies. Suppress diagnostic text into individual synthetic evidence files, not by discarding the status.

<!-- execution-block: B11 -->
```bash
reject() {
  local want=$1 codec=$2 name=$3 raw=$4 golden=$5 tag=$6 rc
  if bash scripts/intake.sh "$codec" "$name" "$raw" "$golden" "$tag.tsv" 2>"output/$tag.err"; then rc=0; else rc=$?; fi
  [[ $rc == "$want" && ! -e output/$tag.tsv && ! -L output/$tag.tsv ]] || return 1
  printf '%s=%s\n' "$tag" "$rc"
}
for codec in gz zst; do
  reject 13 "$codec" "bad.$codec" log.raw log.tsv "bad-$codec"
  reject 11 "$codec" "wrong.$codec" log.raw log.tsv "wrong-$codec"
  reject 11 "$codec" "plain.$codec" log.raw log.tsv "plain-$codec"
  reject 14 "$codec" "malformed.$codec" log.raw log.tsv "malformed-$codec"
  reject 14 "$codec" "no-lf.$codec" log.raw log.tsv "no-lf-$codec"
  reject 14 "$codec" "empty.$codec" log.raw log.tsv "empty-$codec"
  reject 12 "$codec" "large.$codec" log.raw log.tsv "large-$codec"
  reject 15 "$codec" "log.$codec" quiet.raw log.tsv "raw-mismatch-$codec"
  reject 16 "$codec" "log.$codec" log.raw quiet.tsv "summary-mismatch-$codec"
done
reject 10 gz link.gz log.raw log.tsv symlink
reject 10 gz missing.gz log.raw log.tsv missing
# Destination collision: previous known-good report must remain unchanged.
if bash scripts/intake.sh gz log.gz log.raw log.tsv log-gz.tsv; then rc=0; else rc=$?; fi
[[ $rc == 17 ]]
cmp -- output/log-gz.tsv expected/log.tsv
printf 'collision=%s\n' "$rc"
sha256sum --check --status expected/input.sha256
printf 'input-hashes=unchanged\n'
remaining=$(find output -maxdepth 1 -type d -name '.intake.*' -print) || exit 1
[[ -z $remaining ]]
printf 'stage-cleanup=verified\n'
```

Expected stdout (whitespace in utility count columns may vary; diagnostics are separate):

```text
bad-gz=13
wrong-gz=11
plain-gz=11
malformed-gz=14
no-lf-gz=14
empty-gz=14
large-gz=12
raw-mismatch-gz=15
summary-mismatch-gz=16
bad-zst=13
wrong-zst=11
plain-zst=11
malformed-zst=14
no-lf-zst=14
empty-zst=14
large-zst=12
raw-mismatch-zst=15
summary-mismatch-zst=16
symlink=10
missing=10
collision=17
input-hashes=unchanged
stage-cleanup=verified
```

'
A failed run must leave no new final report; the prior report survives a collision. Retain sanitized diagnostics and record the exact category. For this exercise, `head` may close its input when the cap is exceeded; the cap check rejects the run even if decoder status differs across versions. Do not increase the cap to "fix" unexpected expansion. A cleanup failure, interruption or SIGKILL may leave a stage; inspect only your own named stage in the authorized lab and follow the lab cleanup policy. Hard-link publication requires compatible local filesystem semantics. No power-loss recovery guarantee is made.

### 7.5 Deliverables and acceptance

Save the declared contract, fixture list, tool versions, commands, exact expected and actual report, per-stage statuses, compressed/raw counts, hashes, rejection matrix, resource settings and limitations. Verify all six positive cases and 21 negative/collision checks. Explain the difference between successful decoding, complete integrity validation and semantic correctness. Test without assistance using a different small known dataset. Do not claim completion based on the authoring tests.

## 8. Common mistakes and troubleshooting

| Symptom | Likely cause | Safe diagnostic/action |
|---|---|---|
| `not in gzip format` | Wrong codec or mislabeled file | Check admitted source metadata, initial bytes and matching decoder; do not force. |
| `unexpected end of file` or premature end | Truncated file or incomplete transfer | Reject; retrieve authorized known-good copy and compare trusted hash. |
| Checksum error | Damaged content or unsupported check | Reject even if all text appears correct; do not disable checking. |
| `zgrep` prints zero and returns 1 | No matching lines | Accept only if complete input/decoder integrity is known and zero is allowed. |
| `zgrep` prints count then returns 2 | Search/decompression trouble | Preserve diagnostics separately; reject report. |
| `zstdcat` prints plaintext | Reference CLI force/passthrough behavior | Treat output as insufficient format evidence; enforce the contract. |
| Metadata size disagrees with `wc -c` | Multi-member input, missing/limited metadata | Full bounded successful scan and compare with trusted expected count. |
| `head` returns success while producer fails | Early reader closure or corrupt producer | Preview only; capture `PIPESTATUS` immediately; do not publish a full report. |
| High CPU or scratch usage | Large expansion, repeated scans or retained state | Stop within budget; record limits; redesign workload with authorization. |
| Wrong count on CSV/JSONL | Physical-line count is not necessarily logical count | Reuse format-aware validation and record framing from Files 26–30. |
| Output file unexpectedly exists | Prior run or accidental redirection | Refuse overwrite; inspect own lab output, create a fresh unique sandbox. |
| `ln` unsupported or cross-device | Filesystem constraints | Keep stage/output on one supported private guest filesystem; do not bypass gate. |

Diagnostic order: verify authorization and file scope → verify utility/version → inspect bounded header and metadata → establish codec and record contract → check resource budget → run controlled decode with all statuses → validate full raw and semantic report → compare independent expected values → publish only if all gates pass. Stop on unknown data or environment; do not run against live services. A successful check of a gzip/zstd stream is not evidence that its contents are trustworthy, safe to execute or correctly labeled.

## 9. Industry relevance and trade-offs

| Discipline | Foundational use | Boundary |
|---|---|---|
| Software/backend engineering | Inspect a synthetic rotated application log for failures | No live customer records; request vs event semantics matter. |
| Data engineering | Validate small compressed ingestion artifacts and counts | Distributed ingestion, schema registries and orchestration belong later. |
| DevOps/SRE/platform engineering | Inspect compressed diagnostic logs without a permanent raw copy | Real incident response, authorization and retention policies are separate. |
| ML/MLOps | Verify compressed dataset transfer against a trusted digest and parser contract | No statistical or model-training claims from file integrity alone. |
| Generative AI / AI infrastructure | Summarize sanitized inference error events | Never print prompts, completions, access tokens or actual customer payloads. |
| Distributed/cloud systems | Understand bandwidth versus decoding cost and backpressure | Network transport, object-store range reads and distributed workloads come later. |

Codec trade-offs include compatibility, compression level, decompression window, CPU, bandwidth and storage cost. gzip may fit established pipelines; Zstandard may be attractive where supported, but measure equivalent representative datasets with the same validation policy before making a selection. The small test fixture does not compare performance. Compression is not redaction; plaintext can be reconstructed and exposed in pipeline output, temporary files and diagnostics. Minimize exposure and keep temporary storage private. No hardware or software purchase is needed.

## 10. Independent practice and mastery assessment

Complete the following after the guided work. Predict results on paper first; use a fresh authorized sandbox and change only owned synthetic inputs. Do not execute hostile workloads.

1. Create four LF-terminated records (two INFO, two ERROR). Calculate byte counts from ASCII strings including LF. Encode with gzip and zstd; compare decoded bytes with your hand-authored raw fixture. Measure compressed sizes and compute ratios.
2. Use the correct decoder and anchored severity search. Demonstrate a valid no-match file separately from a missing file. Record per-stage statuses, not only printed counts.
3. Concatenate two complete gzip members and two Zstandard frames. Predict bytes and lines. Explain how a missing LF changes the record boundary without changing codec validity.
4. Truncate only a new small copy by one byte. Require integrity-test failure and reject any partial output, even if it exactly matches the original visible text.
5. Add an unexpected severity, extra space or missing final LF to a valid compressed fixture. Show codec integrity may pass while the record contract fails.
6. Without copying the implementation, design a cap+1 output test for a hypothetical 1,024-byte policy. Explain why compressed size, decoder memory limit and timeout alone are insufficient. Use small synthetic fixtures only.
7. Re-run your own report pipeline against an existing destination. Verify the original report hash is unchanged, and confirm owned stage cleanup. Do not remove or replace any other file.
8. Describe what evidence would be needed to process an authorized but previously unknown compressed stream safely in a later production architecture. Distinguish trusted manifests, resource isolation, parser validation and release policy.

### 10.1 Recall questions (answer before reading cues)

| Question | Answer cue |
|---|---|
| What does lossless mean? | Compatible decoding reconstructs bytes; it is not encryption or authentication. |
| Is `.tar.gz` the same as a gzipped text log? | No; decoded tar bytes contain archive structure. |
| Can a decoder emit correct bytes and fail? | Yes, e.g. late missing trailer. |
| Why can `gzip -l` underreport total decoded size? | Last-member metadata on concatenated input. |
| Is a zgrep status of 1 always a broken file? | No; no selected lines, subject to full producer validity. |
| Does `zstdcat` success prove Zstandard input? | No; the reference build can pass through text and support other formats. |
| Why capture `PIPESTATUS` immediately? | A later command replaces the previous pipeline statuses. |
| Does `pipefail` prevent partial output? | No; it exposes failure status, not rollback or semantic correctness. |
| Why is 58/51 not the chosen compression ratio? | The defined ratio is original/compressed = 51/58; name the direction. |
| Does `-M64MB` limit decoded bytes? | No; it is a decoder memory option, not an expansion or process-RSS limit. |
| Why is `head -c CAP+1` followed by a count check? | Distinguishes exact limit from excess; must reject excess regardless of statuses. |
| Can two ERROR lines prove two failed requests? | No; retries/duplicates and log grain may differ. |
| Does a CRC or content checksum establish provenance? | No; use trusted source/authentication and independent contract. |

### 10.2 Mastery gate (proposed scoring, not learner evidence)

| Category | Weight | Evidence |
|---|---:|---|
| Concepts and mechanism | 20% | Explain codecs, framing, byte channel, late error, archive distinction. |
| Command proficiency | 25% | Independently select codec, search, count, inspect and preserve source. |
| Correctness and calculations | 25% | Manual oracle, exact byte comparison, size ratios, no-match vs failure. |
| Reliability and safety | 30% | Reject corrupt/oversize/malformed input, preserve previous output and document limits. |

Suggested gate: at least 80% overall, at least 70% each category, and all applicable safety/correctness tests passed. Safety violation, hidden pipeline failure, unverified codec, incorrect published count or overwritten input is a veto, regardless of score. Missing utilities or incomplete execution evidence leave the live mastery gate pending. Reattempt failed categories with a fresh fixture. Explain the script and alternatives without AI assistance using manual pages only during the independent phase.

### 10.3 Learning evidence and cleanup

Record date, local distribution, tool versions, locale, private path (sanitized), fixture contract, compressed/raw counts, expected result, actual stdout/stderr/status, individual stages, independent byte and semantic comparisons, negative cases, remaining questions and remediation. Distinguish actual local observation from documented behavior, illustrative calculations and pending work. Retain only synthetic data. Close the dedicated session and remove only the identified private lab directory through the authorized lab cleanup policy after preserving necessary evidence; do not issue a broad recursive deletion. No changes to host configuration. Carry the verified workflow into Lab 07 and File 33.

## 11. Technical source register and verification boundary

References consulted on 2026-12-05 (opened HTML/manual or search result, paraphrased rather than copied). Exact installed versions were checked locally. [S01] and [S07] corroborate gzip CLI behavior; [S03] and [S04] corroborate Zstandard interface and frame behavior, with [S09] version-specific documentation. [S05] and [S06] distinguish kernel byte pipes from Bash statuses. Local tests resolve implementation-specific behavior instead of assuming every build matches online documentation.

| ID | Authoritative source | Verified scope |
|---|---|---|
| S01 | [Debian trixie gzip(1)](https://manpages.debian.org/trixie/gzip/gzip.1.en.html) | gzip/zcat options, list limitations, checks, status, concatenation. |
| S02 | [RFC 1952](https://www.rfc-editor.org/rfc/rfc1952.html) | Gzip member and header/trailer fields, CRC and size. Informational specification. |
| S03 | [Debian trixie zstd(1)](https://manpages.debian.org/trixie/zstd/zstd.1.en.html) | CLI, zstdcat force, test, memory setting, concat, formats. |
| S04 | [RFC 8878](https://www.rfc-editor.org/rfc/rfc8878.html) | Zstandard frames, optional fields/checksum; informational specification. |
| S05 | [Linux pipe(7)](https://man7.org/linux/man-pages/man7/pipe.7.html) | Byte-stream pipe, finite buffer, closure and SIGPIPE. |
| S06 | [Bash manual page](https://man7.org/linux/man-pages/man1/bash.1.html) | Pipeline exit status, pipefail and PIPESTATUS. |
| S07 | [Debian trixie zgrep(1)](https://manpages.debian.org/trixie/gzip/zgrep.1.en.html) | Wrapper interface, options and 0/1/2 statuses. |
| S08 | [GNU grep exit status](https://www.gnu.org/software/grep/manual/html_node/Exit-Status.html) | Search status distinction, quiet-mode exception (search extract); installed grep tested. |
| S09 | [Zstandard v1.5.7 upstream CLI documentation](https://github.com/meta/zstd/blob/v1.5.7/programs/zstd.1.md) | Version-pinned CLI documentation, corroborating distribution manual. |

| S10 | [GNU Coreutils manual](https://www.gnu.org/software/coreutils/manual/coreutils.html) | Search extract for count, head, timeout and link semantics; local 9.7 tested. |
| S11 | [RFC 1951](https://www.rfc-editor.org/rfc/rfc1951.html) | DEFLATE algorithm overview. |
| S12 | [timeout(1)](https://man7.org/linux/man-pages/man1/timeout.1.html) | Time limit and kill-after semantics. |
| S13 | [ln(1)](https://man7.org/linux/man-pages/man1/ln.1.html) | Hard links and no-overwrite default. |

Direct retrieval of GNU gzip invocation and GNU Bash Pipelines HTML chapters failed; distribution/manual alternatives and execution evidence were used. Not every command option, codec, format extension or cross-platform behavior has been exhaustively verified; no production-scale or adversarial workload was attempted. The attached roadmap is the source for curriculum requirements, not proof of external command behavior.

## 12. Authoring execution evidence and review
### 12.1 Execution method and results

Reference runtime: Debian GNU/Linux 13 (trixie), GNU gzip/zgrep 1.13, Zstandard CLI 1.5.7, GNU grep 3.11, Bash 5.2.37, GNU Coreutils 9.7, mawk 1.3.4 (20250131). Actual Markdown Bash blocks extracted and syntax-checked using `bash -n`; executed in order in a new private temporary directory under UID/GID 65534 with supplementary groups removed, restricted PATH, C locale and no shell startup files. Each block had a 30-second harness timeout; project decoders separately used the documented five-second limit. No installation, network access or host modifications during execution. The harness reproduced the session's safety settings for separate blocks. It checked exact stdout bytes and exit status; expected error diagnostics were captured by the examples into private files. The reference environment is not the learner's machine.

| Block | Result | Evidence |
|---|---|---|
| B01 | PASS | Synthetic fixtures and independent golden files created; setup=ready. |
| B02 | PASS | Both format clues, complete test and exact decoded-byte comparisons. |
| B03 | PASS | Both codecs produce 3 lines and 2 matching errors; matching line numbers 2 and 3. |
| B04 | PASS | No-match 1; corrupt zgrep 2 despite count 2; quiet pipeline statuses 0 1. |
| B05 | PASS | Both truncated inputs return nonzero after emitting 51 bytes; masked status 0, checked statuses 1 0. |
| B06 | PASS | 102 decoded bytes, 6 lines, exact concatenation; gzip list size 51. |
| B07 | PASS | zcat rejects Zstandard, zstdcat passes plaintext, zstd decodes gzip in this build, zgrep searches plaintext. |
| B08 | PASS | Both actual compressed sizes 58 bytes, 0.87931 ratio and −13.73% saving. |
| B09 | PASS | Supplied intake script syntax verified. |
| B10 | PASS | Six successful report outputs match manual TSV oracles. |
| B11 | PASS | 20 fresh-destination rejection cases and one collision; no incorrect publication, original input hash checks and stage cleanup. |

All 11/11 Bash blocks were syntax-checked and executed with matching exact stdout and status. Each block is an authored demonstration, not an independent full conformance test. An additional independent Python harness (not a learner prerequisite) decoded three gzip samples with the standard-library decoder, independently calculated six expected reports from declared raw bytes, and compared their bytes with the six actual reports. It checked all 26 original regular input-file SHA-256 values before/after the guided blocks and separately checked the original symlink target. The B01 manifest also verifies the link's target bytes; neither mechanism establishes authenticity. Independent arithmetic checked the 51-byte original, 102-byte concatenation and 70,000-byte boundary workload; ratio arithmetic follows the displayed formulas.

### 12.2 Additional boundary and fault checks

| Test | Expected | Observed |
|---|---|---|
| Independent gzip fixture, exactly 65,536 decoded bytes | Successful publication | status 0, report exists |
| Independent gzip fixture, 65,537 decoded bytes | Reject expansion | status 12, absent report |
| Gzip CRC field changed on a new copy | Reject integrity failure | status 13, absent report |
| Concatenation with a truncated second gzip member | Reject late failure | status 13, absent report |

These four checks supplement rather than duplicate the 21 B11 cases. Boundary/CRC/late-member extra tests were executed for gzip; the Zstandard tests cover truncation, expansion beyond cap and complete concatenated frames in the lesson, not all corresponding additional edge cases. Large-scale performance, decoder timeout injection, process-RSS measurement, arbitrary mixed-codec frame classification, exhaustive format conformance and crash-durability testing were not performed. Cleanup of the authoring test directory was performed by the isolated harness. No prior lesson was modified: SHA-256 of all 12 previously generated files (20–31) matched their pre-authoring values.

### 12.3 Correction and re-review

Exploratory tests exposed permissive format detection and late errors even after complete-looking stdout. The lesson now distinguishes decoder success, format identity, integrity and semantic correctness; rejects wrong initial magic, retains all stage statuses, and bounds output with a cap+1 sentinel. The B04 compound test was tightened into a single mandatory assertion and the setup tool-admission list was extended to include `find`. All 11 blocks and four additional checks were rerun after the correction, with no unexpected failures. The output-collision and stage cleanup checks are bounded to a trusted private directory; they are not adversarial race or crash tests. Learner practice remains pending.

## 13. Mandatory review register

All 76 original module-level review criteria are considered below at the individual-lesson level. **Bounded pass** = a specified local check succeeded; **Reviewed** = content addressed and internally reviewed, not exhaustive proof; **Conditional** = unmet or incomplete verification obligation; **Deferred** = other curriculum file owns the topic and no module-level completion is implied. A structural check is not a mastery check. Source-derived requirements and newly designed examples are distinguished throughout.

| # | Original criterion | Status | Basis and limitation |
|---:|---|---|---|
| 1 | Instruction compliance | Conditional | Applicable topic instructions addressed; exact upstream revision and exhaustive checks pending. |
| 2 | Curriculum alignment | Reviewed | §1 aligns prerequisites, scope and downstream handoff. |
| 3 | Project tree coverage | Structural pass | 59 files/12 directories compared; only scheduled File 32 generated. |
| 4 | Topic completeness | Reviewed | §§2–8 cover all File 32 roadmap requirements. |
| 5 | Technical accuracy | Conditional | Sources and local tests support core behavior; conformance and portability incomplete. |
| 6 | Source verification | Conditional | §11 13 references; two direct GNU chapters unavailable, alternatives used. |
| 7 | Learning sequence | Reviewed | Theory to guided and independent work, §§1,5,7,10. |
| 8 | Beginner accessibility | Reviewed | ASCII fixture, diagrams, glossary in context, worked examples. |
| 9 | Technical depth | Reviewed | Mechanism, concatenation, failure, cap and validation within scope. |
| 10 | Text and binary data accuracy | Bounded pass | B02/B03 binary magic and decoded text. |
| 11 | Character encoding accuracy | Reviewed | ASCII-only project contract; no arbitrary encoding conversion. |
| 12 | Data-volume calculation accuracy | Bounded pass | B08 and §6 ratio and byte count arithmetic. |
| 13 | Large-file inspection | Reviewed | §6.2 preview vs full scan, output cap tested. |
| 14 | Grep accuracy | Bounded pass | B03/B04 match and no-match/error behavior. |
| 15 | Regular expression accuracy | Bounded pass | Anchored severity and project grammar, B10/B11. |
| 16 | Shell quoting accuracy | Bounded pass | Quoted arguments, basename checks and fixed paths in B09. |
| 17 | Ripgrep accuracy | Deferred | File 07 owns ripgrep. |
| 18 | Field-extraction accuracy | Bounded pass | B09 AWK fields restricted by declared grammar. |
| 19 | Dataset combination accuracy | Reviewed | B06 concatenation is byte composition, not a relational join; File 09 owns joins. |
| 20 | Sorting accuracy | Deferred | Files 10 and 38 own sorting. |
| 21 | Locale-dependent behavior | Reviewed | C locale and ASCII policy pinned; other locales not tested. |
| 22 | Deduplication accuracy | Deferred | File 11 owns deduplication; project counts events not distinct IDs. |
| 23 | Character transformation | Bounded pass | B02/B09 tr removes only formatting from known od output. |
| 24 | Sed accuracy | Deferred | Files 13–14 own sed. |
| 25 | Safe file editing | Bounded pass | Fresh private staging, input hash and collision checks. |
| 26 | AWK processing accuracy | Bounded pass | B09 one LF record and restricted grammar. |
| 27 | AWK transformation accuracy | Bounded pass | B08/B09 numerical formatting and counts. |
| 28 | Aggregation accuracy | Bounded pass | Six outputs independently reconciled. |
| 29 | Bulk-processing accuracy | Reviewed | Loops over bounded synthetic names; Files 18–19 own bulk operations. |
| 30 | Filename-handling safety | Bounded pass | B09 symlink and missing path rejection; no arbitrary traversal. |
| 31 | Stream splitting and formatting | Reviewed | B06 concatenation and B05 partial output; File 20 owns splitting. |
| 32 | Binary inspection accuracy | Bounded pass | B02 initial magic bytes with od. |
| 33 | Encoding-conversion accuracy | Deferred | File 23 owns encoding conversion. |
| 34 | Base64 accuracy | Deferred | File 24 owns Base64. |
| 35 | Line-ending normalization | Reviewed | B11 rejects absent LF; File 25 owns normalization. |
| 36 | CSV and TSV accuracy | Reviewed | Physical versus logical records and simple TSV output only. |
| 37 | Structured CSV parsing | Deferred | Files 26–27 own format-aware CSV parsing. |
| 38 | JSON format accuracy | Deferred | File 28 owns JSON format and selector semantics. |
| 39 | Jq processing accuracy | Deferred | Files 28–30 own jq. |
| 40 | JSONL processing accuracy | Reviewed | Decoded JSONL requires File 30 framing; not reimplemented. |
| 41 | YAML processing accuracy | Deferred | File 31 owns YAML. |
| 42 | Yq implementation compatibility | Deferred | File 31 owns yq implementations. |
| 43 | Compressed-stream processing | Bounded pass | B02–B08 gzip, zgrep, zstdcat, full tests and late failure. |
| 44 | Log-processing accuracy | Bounded pass | Simple synthetic severity grammar, B09–B11; File 33 owns timestamps/IDs. |
| 45 | Data-validation accuracy | Bounded pass | B11 rejects malformed, empty, missing LF and mismatch. |
| 46 | Data-transformation correctness | Bounded pass | Decoded bytes and summary independently compared. |
| 47 | Streaming and memory behavior | Reviewed | Pipe and decoder state explained; cap tested; no RSS benchmark. |
| 48 | Pipeline failure handling | Bounded pass | B04/B05 and project stage checks; timeout injection not tested. |
| 49 | Safe output publication | Bounded pass | B10/B11 same-filesystem link and collision; durability not claimed. |
| 50 | Idempotency and reproducibility | Reviewed | Same fixture yields same summary; no-overwrite rerun rejects; no general idempotency claim. |
| 51 | Large-data processing | Conditional | Bounded 70 KB workload and cap tests; no large-scale measurement. |
| 52 | Data provenance accuracy | Reviewed | Trusted synthetic oracle and digest limitations; File 39 owns manifests. |
| 53 | Data-integrity verification | Bounded pass | Exact comparisons and input hashes; CRC/late corruption rejected. |
| 54 | ETL project accuracy | Deferred | Projects/01 owns full ETL workflow. |
| 55 | ML dataset profiling | Deferred | Projects/02 owns full dataset profiling. |
| 56 | AI inference log-analysis project | Reviewed | Bounded synthetic event report prepares Projects/03; no actual JSONL project run. |
| 57 | Command and pipeline verification | Bounded pass | 11 executed blocks, 21 rejection/collision checks, 4 additional checks. |
| 58 | Platform compatibility | Conditional | Reference Linux builds only; native/WSL/container differences not exhaustively tested. |
| 59 | Troubleshooting methodology | Reviewed | §8 symptom-to-cause diagnostic table. |
| 60 | Evidence integrity | Reviewed | Actual, expected, hypothetical, and pending evidence separated. |
| 61 | Practical applicability | Reviewed | Guided exercises, mini-project and independent cases. |
| 62 | Practical safety and accessibility | Reviewed | Non-root private lab, no untrusted input; optional missing-tool alternative. |
| 63 | Data protection | Bounded pass | 26 input hashes, output collision, cleanup and oracle checks. |
| 64 | Security and privacy | Reviewed | Synthetic data, no plaintext secret logs, authorization boundaries. |
| 65 | Redaction correctness | Deferred | File 14 and Lab 02 own redaction; compression is not redaction. |
| 66 | Resource and cost awareness | Reviewed | Byte cap, decoder option and timeout; no resource isolation guarantee. |
| 67 | Laboratory coverage | Reviewed | Lab 07 handoff; original lab file not generated or executed in full. |
| 68 | Practical project coverage | Reviewed | Lesson mini-project tested; original three module projects not executed. |
| 69 | Supporting document coverage | Reviewed | Evidence template/recall supplied; separate module documents owned by later files. |
| 70 | Prerequisite management | Conditional | Prerequisite checks listed; exact wider source and learner mastery unverified. |
| 71 | Scope management | Reviewed | §1 names boundaries and next owners; no redesign. |
| 72 | Learning outcomes | Reviewed | Explicit outcomes and independent gates. |
| 73 | Assessment coverage | Reviewed | §10 exercises, answer cues and proposed scoring. |
| 74 | Industry relevance | Reviewed | §9 maps relevant engineering uses without production claims. |
| 75 | Structural consistency | Structural pass | Exact path, filename, sequence and tree preserved; prior hashes unchanged. |
| 76 | Objective fulfillment | Conditional | Usable reviewed candidate; mandatory verification limits remain. |

Review totals: 7 Conditional, 31 Reviewed, 2 Structural pass, 22 Bounded pass, 14 Deferred. Deferred criteria remain obligations of their owning lessons, labs or projects; no claim that all module-wide requirements have been met.

### 13.1 Finalization and freeze status

**Generated and reviewed:** Version 1.0 is a reviewed individual lesson candidate. **Unconditional freeze: withheld.** Native gzip/zcat/zgrep and Zstandard CLI demonstrations have passed bounded local checks, but exhaustive codec conformance, cross-platform and optional-build compatibility, complete independent multi-source verification, exact earlier upstream reference revision equivalence and wider curriculum/lab verification remain unresolved. In particular, this project does not classify every frame in mixed-codec streams, enforce whole-process resource isolation or prove durability, and is only authorized for known synthetic inputs. Prior lesson freeze blockers are not resolved by this file. Learner execution and independent mastery remain pending. Do not describe this as an approved frozen document. Any subsequent modification should be explicitly authorized, versioned and re-reviewed.

Design decisions: synthetic fixtures, narrow ASCII event contract, 64 KiB project caps, five-second decoder timeout, hard-link no-overwrite publication, exact trusted fixture comparison, project-specific exit categories and proposed mastery rubric were authored for this lesson within the roadmap's safety requirements. They are not pre-existing curriculum mandates or general production defaults.

## Next scheduled file — subject to outstanding freeze requirements

**Start — Next Scheduled File (33/59)**

**Module:** `03-Linux-Text-and-Data-Processing/`

**Subcategory:** `SC09-Compressed-Streams-and-Log-Processing/`

**File:** `33-log-parsing-timestamps-levels-and-request-identifiers.md`
