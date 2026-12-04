# 20 — `tee`, `split` and `csplit` for streams and file chunks

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `03-Linux-Text-and-Data-Processing/`  
**Subcategory:** `SC06-Safe-Bulk-Processing-Stream-Splitting-and-Formatting/`  
**File:** `20-tee-split-and-csplit-for-streams-and-file-chunks.md`  
**Scheduled position:** 20/59 (requested after Files 21 and 22)  
**Version:** 1.0 — reviewed lesson candidate; unconditional freeze withheld as described in §15.  
**Review date:** 2026-12-05.

## 1. Curriculum context and learning objectives

This lesson implements the File 20 specification in the supplied `03-Linux-Text-and-Data-Processing(2).md`, §5, SC06, and applies the relevant requirements of `Pasted text(20261204-222516).txt`. The attached roadmap and prompt are authoritative for scope; the available `Computer_Fundamentals(20261204-222049).md` tree is the structural cross-check. The earlier prompt names `Computer_Fundamentals(2).md`, which is not the exact available revision. Earlier lesson bodies and the original overview safety-policy documents are not all supplied; use their actual requirements when available. This lesson does not redesign the tree or certify other lessons. Files 21 and 22 remain unchanged.

```text
03-Linux-Text-and-Data-Processing/
└── SC06-Safe-Bulk-Processing-Stream-Splitting-and-Formatting/
    └── 20-tee-split-and-csplit-for-streams-and-file-chunks.md
```

**Problem:** A data-processing pipeline produces a stream of bytes. You need to preserve a copy while continuing processing, partition an input into manageable pieces, or isolate sections separated by recognizable boundaries. You must be able to demonstrate that nothing disappeared, changed order or was accidentally overwritten.

**Prerequisites and reuse:**

| Prior topic | Required knowledge | Quick diagnostic |
|---|---|---|
| Stage 0 digital data, filesystems and process management | bytes, LF, storage and process I/O | Explain why a newline is a byte in ASCII text, and why a pipe is not a file. |
| Module 00 | authorized lab and evidence policy | Identify a non-root private workspace and a safe output path. |
| Module 01 | stdin/stdout/stderr, quoting, pipes and Bash status | Explain `producer \| consumer` and how to detect a producer failure. |
| Module 02 | file integrity, storage space, safe file operations | Explain byte comparison versus checksum comparison and check capacity. |
| Module 03 lessons 01–03, 06, 08 | lines/records, encodings, counts, previews, BRE and simple fields | Predict line counts with and without final LF; explain `^SECTION`. |
| Module 03 lessons 18–19 | safe filenames and bulk argument passing | Explain why filenames must not be split on whitespace. |

If a diagnostic fails, revisit the prerequisite before the practical work. No Python or advanced ML is required. Study in this order: understand streams → duplicate → split by line/byte → split by context → verify → diagnose failure → build a small reproducible workflow → independent assessment.

**Learning outcomes:** independently select and explain `tee`, `split`, `csplit`; predict chunk sizes and boundaries; preserve original bytes; reassemble in exact order; understand stdout and status differences; reject partial or lossy artifacts; choose an appropriate format-aware alternative when needed. Next, File 21 covers readable views (`fold`, `column`, `nl`), SC07 covers binary/encoding inspection, SC08 covers structured parsers, and SC10 formalizes failure handling, publication and manifests. This is local foundational processing, not distributed sharding, advanced ETL orchestration or production storage design.

## 2. Foundations: streams, copies and boundaries

A stream is data delivered over time, not necessarily all available at once. A regular file stores bytes with a finite length at a particular observation time; a pipe transports bytes between processes. Pipes have limited buffering and no inherent record framing. When a reader is slow, a writer may block; when all readers close, a subsequent write can trigger SIGPIPE or EPIPE. [S8]

```text
producer stdout -> kernel pipe -> tee -> kernel pipe -> consumer stdout
                                   |
                                   +--> copy on disk
producer stderr ------------------------> diagnostic channel (separate)
```

`tee` is like a branching water pipe: the same data is copied into multiple destinations. It does not divide the data into equal portions. By contrast, `split` partitions a sequence and `csplit` locates boundaries using positions or text patterns.

```text
input:       A B C D E
tee:         A B C D E    A B C D E    (duplicate)
split:       A B | C D | E             (partition)
csplit:      preamble | SECTION A ... | SECTION B ... (context)
```

Three contracts matter: (1) **input**: known format, immutable source, size and delimiters; (2) **partition**: unit, naming, order, and whether any bytes may be dropped; (3) **output**: expected count, byte total, content and statuses. A correct lossless contiguous split has concatenation of the ordered chunks equal to the original, not just the same sum of sizes. A round-robin split needs interleaving rather than ordinary concatenation. A successful exit does not prove the input format was valid.

A physical line ends at LF for ordinary line-based tools. The final nonempty unterminated fragment may be processed as a record without contributing to `wc -l`. For example, `a\nb` is 3 bytes, one LF and two text fragments. A UTF-8 character can occupy multiple bytes. A quoted CSV field can contain LF; a JSON document can span lines. Therefore equal byte ranges, lines and semantic records are different things.

## 3. Safe laboratory admission

Use a dedicated Bash session in an authorized writable directory on a private Linux filesystem (VM, native Linux, WSL 2 guest filesystem, or unprivileged container). Do not run as root. Use only generated fixtures, never customer data, real inference logs, secrets, devices or shared writable trees. No installation, elevated privileges or paid infrastructure needed. The lab assumes GNU Coreutils and Bash; inspect your installed versions before proceeding. If a utility is unavailable, use its verified reference examples on paper, then retest in an authorized GNU environment; mark live mastery pending. Do not install on a primary machine without permission.

Budget: fixtures below 1 MiB, at most 10 MiB input for independent variants, 100 MiB scratch allowance, no more than 100 chunk files, a 10-second per-demo target. Check free bytes and inodes (`df -h .`, `df -i .`) first. These are admission limits, not enforced kernel quotas. Never run on endless input. Use an external approved timeout and resource-limited sandbox if experimenting with larger inputs; timeout alone is not a storage quota. Avoid broad wildcard deletion and arbitrary `--filter` shell commands. Every demo creates a new output directory. Stop if it already exists; rerun in a fresh lab. The code uses subshells with `set -e -o pipefail` for straightforward fail-fast examples, not a general error-handling guarantee; expected failures are tested explicitly.

### B00 — setup (one time, in a dedicated session)

Check identity, working directory, capacity, and installed commands before starting; the following creates only synthetic input files and a private output directory. `exit` here terminates the dedicated lab session on setup failure. Record the printed directory for cleanup. The following examples assume you remain in it. Bash code blocks B01–B15 are individually executable after B00 and should not be run in any other directory.

```bash
if [ "$(id -u)" -eq 0 ]; then printf 'Non-root lab required\n' >&2; exit 1; fi
umask 077
export LC_ALL=C
for tool in tee split csplit cmp wc sha256sum od awk; do
    command -v "$tool" >/dev/null || exit 1
done
lab=$(mktemp -d ./linux-chunks-lab.XXXXXX) || exit 1
cd -- "$lab" || exit 1
mkdir input output || exit 1
printf 'a\nb\nc\nd\ne\n' > input/letters.txt || exit 1
printf 'abcdefghij' > input/bytes.txt || exit 1
printf 'preamble\nSECTION A\na1\na2\nSECTION B\nb1\n' > input/sections.txt || exit 1
printf 'A\303\251B\n' > input/utf8.txt || exit 1
printf 'a\nb' > input/no-final-lf.txt || exit 1
: > input/empty.txt || exit 1
printf 'id,name\n1,"Doe\nJane"\n' > input/quoted.csv || exit 1
sha256sum input/letters.txt input/bytes.txt input/sections.txt input/utf8.txt input/no-final-lf.txt input/empty.txt input/quoted.csv > input.sha256 || exit 1
pwd -P
```

All fixtures are deliberately small. `input/utf8.txt` has bytes `41 c3 a9 42 0a`: A, é, B, LF. `input/quoted.csv` has a header and one logical CSV record, with a newline inside a quoted field. The checksum manifest is an input baseline, not proof of data semantics or authenticity. Verify after exercises and keep the original files untouched. `LC_ALL=C` makes ASCII comparisons predictable; it does not convert encodings.

Record `tee --version`, `split --version`, `csplit --version`, Bash version and locale. Read matching local help (`--help`) or manual. In demonstrations, expected output is an independently predicted oracle; actual authoring observations are recorded in §12. A blank output on success is not evidence by itself.

## 4. `tee`: duplicate a byte stream

**What and why:** A pipeline generally sends a producer's stdout to the next process. `tee` copies the stream to stdout and named outputs, allowing intermediate inspection without rerunning the producer. For example, save a synthetic error summary while counting its lines. `tee` is not a logger with automatic rotation or an atomic multi-destination commit. [S1–S3]

Syntax: `tee [OPTION]... [FILE]...`

| Option | Meaning / caveat |
|---|---|
| no option | create file or truncate existing file; also write stdout |
| `-a` | append, so rerunning may duplicate records |
| `-i` | ignore SIGINT; avoid in beginner labs |
| GNU `-p` | use pipe-oriented output error handling (`warn-nopipe`) |
| GNU `--output-error=exit` | stop and report output write failures; no rollback |
| GNU `--` | end option parsing before file operands |

`tee` takes data from stdin, not from a positional input file. A filename operand is a destination. To discard only its stdout, redirect `> /dev/null`; file writes still occur. It copies arbitrary bytes without parsing, including NUL. Ordinary stderr is not part of the stream unless redirected deliberately. Never mix diagnostics into a structured dataset just to capture everything. The POSIX `tee` command provides the portable baseline; GNU error-mode flags are extensions. [S2, S3, S10]

**Working model:** read available input into a working buffer, write to each live output, repeat until EOF or a failure. The kernel may buffer writes; success is not proof of persistence after power loss. A slow output can delay all branches. The program does not need to understand a record or field. Do not confuse the user-space `tee` command with the Linux `tee(2)` system call.

### B01 — duplicate and continue processing

Predict: 5 lines, 10 bytes, exactly identical file and consumer input.

```bash
(
    set -e -o pipefail
    mkdir output/tee-basic
    tee output/tee-basic/copy.txt < input/letters.txt | wc -l
    cmp input/letters.txt output/tee-basic/copy.txt
    wc -c < output/tee-basic/copy.txt
)
```

Expected stdout:

```text
5
10
```

`cmp` returns zero silently when equal. The original is read-only in this operation; the new copy and pipe receive the same bytes. A line count alone would not detect substitution or reordered lines.

### B02 — multiple destinations and append versus overwrite

Only deliberately generated output files are overwritten here; never reuse a real input path as a `tee` operand. The repeated append is intentional to illustrate non-idempotency.

```bash
(
    set -e -o pipefail
    mkdir output/tee-multi
    printf 'first\n' | tee output/tee-multi/a.txt output/tee-multi/b.txt > /dev/null
    cmp output/tee-multi/a.txt output/tee-multi/b.txt
    printf 'second\n' | tee -a output/tee-multi/a.txt > /dev/null
    cat output/tee-multi/a.txt
    printf 'replacement\n' | tee output/tee-multi/a.txt > /dev/null
    cat output/tee-multi/a.txt
    cat output/tee-multi/b.txt
)
```

Expected stdout:

```text
first
second
replacement
first
```

A source and destination pointing to the same inode (including hard links or symlinks) can cause corruption or truncation; never attempt this as a demonstration. `set -C` (noclobber) protects certain shell redirections, not files opened internally by `tee`, `split` or `csplit`. Fresh private output paths are the protection in this lesson.

### B03 — separate data and diagnostics

```bash
(
    set -e -o pipefail
    mkdir output/tee-stderr
    (printf 'event=ok\n'; printf 'synthetic diagnostic\n' >&2) 2> output/tee-stderr/diagnostic.txt |
        tee output/tee-stderr/data.txt > /dev/null
    cat output/tee-stderr/data.txt output/tee-stderr/diagnostic.txt
)
```

Expected stdout:

```text
event=ok
synthetic diagnostic
```

The data copy contains only the first line. The second line is in the separate diagnostic file. This is the foundation for safe evidence collection, not a redaction guarantee. Production logs may contain credentials; do not duplicate them without an approved data-handling policy.

## 5. `split`: divide an input by count or size

**What and why:** use it when you know the desired chunk rule. GNU `split` reads a named file or stdin (`-`), creates pieces and generally writes no stdout unless a mode or diagnostic option requests it. Default: chunks of 1000 lines, prefix `x`. [S1, S4, S5, S11]

Syntax: `split [OPTION]... [INPUT [PREFIX]]`

| Option | When to choose it |
|---|---|
| `-l N` | at most N LF-oriented records per file, with remaining fragment in final chunk |
| `-b SIZE` | fixed byte capacity, not character or record preservation |
| `-C SIZE` (GNU) | try to fit whole lines into size cap; overlong lines can be split |
| `-d` (GNU) | numeric suffixes beginning at zero |
| `-a N` | explicit suffix width; choose capacity before processing |
| `--additional-suffix=.txt` (GNU) | file extension after generated suffix |
| `-n N`, `-n l/N`, `-n r/N` (GNU) | target chunk count; size-based, line-preserving boundary, or round-robin respectively |
| `-e` (GNU) | omit empty files in `-n` mode |
| `-t SEP` (GNU) | choose record separator, e.g. literal `\0` for NUL, rather than LF |
| `--filter=COMMAND` (GNU) | shell-based per-chunk command; not used in this course due to execution complexity and injection risk |

Important: `-n l/N` uses size-derived boundaries and may produce uneven or empty chunks, not necessarily equal record counts. `-n r/N` distributes records cyclically and does not preserve original order under concatenation. Size-dependent modes may need temporary buffering for stdin whose size is not known. Never assume that a pipe implies constant memory/disk. For portability, use `-l`, `-b`, `-a` and alphabetic suffixes; verify local size suffix rules. GNU supports `1K` = 1024, `1KB` = 1000. Do not assume every implementation supports every GNU extension.

**Conceptual algorithm:** determine chunk rule → read bytes/records → open next controlled output when boundary reached → write remainder → check read/write success. For a fixed byte count, record structure is ignored. For line count, a large single record can exceed any practical chunk byte target. Byte-based, line-count and size-derived modes have different buffering requirements; no measured memory bound is asserted here.

### Worked calculations

- Five terminated lines, `-l 2`: `ceil(5/2) = 3` files containing 2, 2 and 1 lines. Every fixture line is 2 bytes, so 4 + 4 + 2 = 10 bytes.
- Ten bytes, `-b 4`: `ceil(10/4) = 3` files, sizes 4, 4 and 2. Last remainder = 10 − 2 × 4 = 2 bytes. Exact multiples do not require an extra empty chunk in ordinary GNU byte mode.
- 25,000 complete simple records at 120 bytes each: 3,000,000 bytes = 3 MB ≈ 2.861 MiB. `-l 1000` produces 25 chunks of 120,000 bytes under this fixed-length assumption. The total payload is unchanged; splitting adds filesystem metadata.
- Numeric suffix width 2 supports 100 values (00–99); width 3 supports 1000. Explicit fixed widths can be exhausted; GNU automatic suffix expansion depends on mode/options. Choose a sufficient explicit width, and enforce the lab's maximum 100 files. Do not infer order from unpadded integers (`1,10,2`).
- Keeping source S, one full `tee` copy S, chunks S, and a rebuilt file S consumes approximately 4S payload storage. For 10 MiB source, that is 40 MiB, before metadata and temporary data. This is a theoretical budget, not a performance measurement.

### B04 — fixed line-count chunks and exact reassembly

```bash
(
    set -e -o pipefail
    mkdir output/line-split
    split -l 2 -d -a 2 -- input/letters.txt output/line-split/chunk-
    for f in output/line-split/chunk-00 output/line-split/chunk-01 output/line-split/chunk-02; do
        printf '%s: ' "${f##*/}"
        wc -l < "$f"
    done
    cat output/line-split/chunk-00 output/line-split/chunk-01 output/line-split/chunk-02 > output/line-split/rebuilt.txt
    cmp input/letters.txt output/line-split/rebuilt.txt
)
```

Expected stdout:

```text
chunk-00: 2
chunk-01: 2
chunk-02: 1
```

The chunk names are explicit because the fixture is known. In a general system, use a validated ordered manifest containing exactly the intended chunk paths. Never use `cat *` in a directory with mixed outputs or previous runs. Do not redirect to a file matching the chunk set. A `cmp` comparison is stronger than matching byte counts.

### B05 — fixed bytes, including an unterminated file

```bash
(
    set -e -o pipefail
    mkdir output/byte-split
    split -b 4 -d -a 2 -- input/bytes.txt output/byte-split/part-
    for f in output/byte-split/part-00 output/byte-split/part-01 output/byte-split/part-02; do
        printf '%s: ' "${f##*/}"
        wc -c < "$f"
    done
    cat output/byte-split/part-00 output/byte-split/part-01 output/byte-split/part-02 | cmp - input/bytes.txt
)
```

Expected stdout:

```text
part-00: 4
part-01: 4
part-02: 2
```

Chunks contain `abcd`, `efgh`, `ij`, without added newline. Binary byte splitting is valid for lossless transport/reassembly, but a piece is not necessarily independently decodable or executable.

### B06 — UTF-8 boundary counterexample

```bash
(
    set -e -o pipefail
    mkdir output/utf8-split
    split -b 2 -d -a 2 -- input/utf8.txt output/utf8-split/p-
    for f in output/utf8-split/p-00 output/utf8-split/p-01 output/utf8-split/p-02; do
        od -An -tx1 "$f"
    done
    cat output/utf8-split/p-00 output/utf8-split/p-01 output/utf8-split/p-02 | cmp - input/utf8.txt
)
```

Expected stdout (leading alignment may vary):

```text
 41 c3
 a9 42
 0a
```

The `c3 a9` byte sequence represents one UTF-8 character, é. Neither isolated half is a complete UTF-8 character. Byte reassembly succeeds but each chunk is not guaranteed valid text. SC07 teaches encoding validation. Use byte inspection rather than sending arbitrary binary to a terminal.

### B07 — missing final LF, empty input, and oversized line

```bash
(
    set -e -o pipefail
    mkdir output/edge-split
    split -l 1 -d -a 2 -- input/no-final-lf.txt output/edge-split/lf-
    wc -l < output/edge-split/lf-01
    wc -c < output/edge-split/lf-01
    split -b 4 -d -a 2 -- input/empty.txt output/edge-split/empty-
    matches=$(find output/edge-split -maxdepth 1 -type f -name 'empty-*' -print)
    test -z "$matches"
    printf 'empty input: no byte chunks\n'
    printf 'abcdef\n' | split -C 3 -d -a 2 - output/edge-split/long-
    for f in output/edge-split/long-00 output/edge-split/long-01 output/edge-split/long-02; do
        wc -c < "$f"
    done
)
```

Expected stdout:

```text
0
1
empty input: no byte chunks
3
3
1
```

The last fragment is `b` (1 byte, zero LF). Empty input creates no byte chunks on the tested version; define whether emptiness is allowed by the business contract. `-C` cannot preserve a 7-byte line under a 3-byte cap. The find predicate is restricted to controlled names and used only as an emptiness check, not arbitrary filename parsing.

### B08 — round-robin is not a contiguous split

```bash
(
    set -e -o pipefail
    mkdir output/round-robin
    split -n r/2 -d -a 2 -- input/letters.txt output/round-robin/r-
    cat output/round-robin/r-00 output/round-robin/r-01 > output/round-robin/concatenated.txt
    cat output/round-robin/concatenated.txt
    if cmp -s input/letters.txt output/round-robin/concatenated.txt; then exit 1; else test "$?" -eq 1; fi
    printf 'ordinary concatenation changes order\n'
)
```

Expected stdout:

```text
a
c
e
b
d
ordinary concatenation changes order
```

The chunk byte total and line total are unchanged; sequence is wrong. Reconstruct by original row index or interleaving according to an explicit partition contract, not a simple concatenation. The negative comparison checks status 1 (different), not every nonzero status (which could be an I/O failure).

## 6. `csplit`: split at context boundaries

Use `csplit` for known text sections, e.g. a generated report with `SECTION` markers. It supports position and basic regular expression boundaries. The match is the start of the following section by default, not the end of the preceding one. It does not parse CSV, XML or arbitrary log grammars. [S1, S6, S7, S12]

Syntax: `csplit [OPTION]... FILE PATTERN...`

| Form | Purpose |
|---|---|
| `-f PREFIX`, `-n DIGITS` | control generated file names, default xx00, xx01... |
| `-s` | suppress per-piece size messages, not errors |
| `-k` | retain files on failure; use only for isolated diagnosis |
| GNU `-z` | omit zero-length chunks |
| `NUMBER` | boundary before specified line number |
| `'/BRE/'` | boundary before matching line |
| `'/BRE/+1'` | shift boundary by one line, including marker in prior chunk |
| `'%BRE%'` | discard preceding segment until matching boundary; intentionally lossy |
| `'{N}'` | repeat previous pattern N additional times |
| GNU `'{*}'` | repeat previous pattern while possible |
| GNU `--suppress-matched` | omit matched boundary lines; intentionally lossy |

Quote patterns so shell metacharacters are not expanded. The regex engine uses BRE; reuse lesson 06. Default `csplit` removes files it created on an error unless `-k` is used; this is not restoration of overwritten originals, crash recovery or transactional rollback. Use a new directory every time. After requested boundaries, remaining data goes into a final chunk, possibly empty depending on input/options. `-z` changes output inventory and may renumber files; do not assume exact names without checks.

**Working model:** scan successive text lines, locate requested positions/patterns, assign contiguous intervals, output one file per interval. A look-back offset or pattern search may require retained data. Do not assert a fixed memory bound for every pattern. Marker syntax must be a real, unambiguous boundary by input contract.

### B09 — split report by context

Input has six lines: `preamble` (9 bytes including LF), `SECTION A` (10), `a1` (3), `a2` (3), `SECTION B` (10), `b1` (3). Total 38 bytes. Expected pieces 9, 16, 13 bytes.

```bash
(
    set -e -o pipefail
    mkdir output/context
    csplit -f output/context/sec- -n 2 input/sections.txt '/^SECTION /' '{1}'
    cat output/context/sec-01
    cat output/context/sec-00 output/context/sec-01 output/context/sec-02 | cmp - input/sections.txt
)
```

Expected stdout (first three numbers are byte counts from csplit):

```text
9
16
13
SECTION A
a1
a2
```

A match at line 2 starts `sec-01`; a match at line 5 starts `sec-02`. The first segment is the preamble. The repeated pattern requests one additional match. The reported sizes are not logical record counts. Ordinary concatenation in known order restores input.

### B10 — numeric boundary and offset

```bash
(
    set -e -o pipefail
    mkdir output/context-offset
    csplit -s -f output/context-offset/n- input/sections.txt 3
    cat output/context-offset/n-00
    csplit -s -f output/context-offset/o- input/sections.txt '/^SECTION /+1'
    cmp output/context-offset/n-00 output/context-offset/o-00
    cat output/context-offset/o-00 output/context-offset/o-01 | cmp - input/sections.txt
)
```

Expected stdout:

```text
preamble
SECTION A
```

Boundary before line 3 is equivalent for this fixture to first marker plus one line. The numeric and offset variants are not generally equivalent for other inputs.

### B11 — missing marker and deliberate discard

```bash
(
    set -e -o pipefail
    mkdir output/context-negative
    if csplit -s -f output/context-negative/missing- input/sections.txt '/^NOT_PRESENT$/' 2> output/context-negative/error.txt; then
        printf 'unexpected success\n' >&2; exit 1
    else
        printf 'missing marker rejected\n'
    fi
    test -s output/context-negative/error.txt
    matches=$(find output/context-negative -maxdepth 1 -type f -name 'missing-*' -print)
    test -z "$matches"
    csplit -s -f output/context-negative/drop- input/sections.txt '%^SECTION %'
    wc -c < output/context-negative/drop-00
    if cmp -s input/sections.txt output/context-negative/drop-00; then exit 1; else test "$?" -eq 1; fi
)
```

Expected stdout:

```text
missing marker rejected
29
```

The first run must fail with a diagnostic and no retained chunk. The second intentionally skips 9 preamble bytes and produces 29 bytes. That is acceptable only if the contract explicitly permits discarding the preamble. It is not lossless. An anchored marker may still occur in a data field; parse the real format when context is ambiguous.

## 7. Combining streams and checking failure

### B12 — roadmap integration: tee → split → cmp

The roadmap example uses a three-line stream. This version adds explicit fail-fast checks and a dedicated output directory. The producer emits six bytes, tee preserves them, split forms two chunks, and reassembly must be byte-identical.

```bash
(
    set -e -o pipefail
    mkdir output/stream
    printf 'a\nb\nc\n' | tee output/stream/copy.txt | split -l 2 -d -a 2 - output/stream/chunk-
    cat output/stream/chunk-00 output/stream/chunk-01 | cmp - output/stream/copy.txt
    printf 'a\nb\nc\n' | cmp - output/stream/copy.txt
    wc -l < output/stream/copy.txt
)
```

Expected stdout:

```text
3
```

The second comparison is against an independent expected stream, because a tee copy and chunks could both be identical yet incomplete. The pipe does not automatically ensure the producer emitted the intended number of records.

### B13 — partially successful pipeline

The producer writes one line then returns status 7. The downstream commands can succeed at processing that partial stream. This is a controlled negative exercise, not a real fault on disk. Capture `PIPESTATUS` immediately, with no intervening commands. The first run omits pipefail deliberately inside a subshell; the second enables it. Both use unique output directories. Never publish the outputs.

```bash
(
    set -e
    mkdir output/partial
    (
        set +e +o pipefail
        (printf 'partial\n'; exit 7) | tee output/partial/default.txt | wc -l
        printf 'default=%s stages=%s\n' "$?" "${PIPESTATUS[*]}"
    )
    (
        set +e -o pipefail
        (printf 'partial\n'; exit 7) | tee output/partial/checked.txt | wc -l
        result=("$?" "${PIPESTATUS[@]}")
        printf 'pipefail=%s stages=%s %s %s\n' "${result[@]}"
        test "${result[*]}" = '7 7 0 0'
    )
    printf 'partial output is not accepted\n'
)
```

Expected stdout:

```text
1
default=0 stages=7 0 0
1
pipefail=7 stages=7 0 0
partial output is not accepted
```

`pipefail` exposes the rightmost nonzero stage status; it does not remove partial files. Even a zero status cannot establish correct output semantics. A downstream preview (e.g. head) may close its read end early. The exact observed behavior depends on buffering and scheduling. GNU `tee -p` can continue writing to other outputs after an output pipe breaks, according to its selected error mode; do not mistake that for success of all destinations. [S2, S3, S8, S9] No early-close demonstration is required in this lab because nondeterministic scheduling makes a single expected status unreliable. File 36 develops that topic.

## 8. Format boundaries and tool selection

| Requirement | Appropriate tool | Important limitation |
|---|---|---|
| copy stream and continue | `tee` | duplicate storage, partial output, slow branches |
| fixed byte chunks for later reconstruction | `split -b` | breaks characters/records |
| complete LF-delimited plain records | `split -l` | final unterminated fragment, long lines, CSV exceptions |
| bounded chunk byte size with line preference | `split -C` | overlong lines are divided |
| recognizable section headings | `csplit` | ambiguous/missing marker and regex offsets |
| general CSV, multiline JSON, YAML | format-aware parser | defer implementation to SC08; don't use line splitting as a parser |
| pretty readable display | File 21: `fold`, `column`, `nl` | output is a view, not canonical input |

### B14 — multiline CSV counterexample and final integrity check

```bash
(
    set -e -o pipefail
    mkdir output/csv-counterexample
    split -l 1 -d -a 2 -- input/quoted.csv output/csv-counterexample/p-
    cat output/csv-counterexample/p-01
    cat output/csv-counterexample/p-02
    cat output/csv-counterexample/p-00 output/csv-counterexample/p-01 output/csv-counterexample/p-02 | cmp - input/quoted.csv
    sha256sum -c input.sha256
)
```

Expected stdout:

```text
1,"Doe
Jane"
input/letters.txt: OK
input/bytes.txt: OK
input/sections.txt: OK
input/utf8.txt: OK
input/no-final-lf.txt: OK
input/empty.txt: OK
input/quoted.csv: OK
```

The first two displayed lines are separate chunks, not two CSV records. There is one logical data record (after header). Reassembly restores bytes; individual chunks are not valid stand-alone CSV datasets. Do not add headers blindly or train a model on these fragments. Use a CSV-aware parser and define dialect and header handling (lessons 26–27). The checksums demonstrate unchanged fixture bytes against the baseline; not semantic correctness.

## 9. Guided mini-project — bounded stream capture and chunk manifest

**Scenario:** a synthetic engineering service emits a five-event LF-delimited status report. Save the canonical stream and divide into 2-record chunks. Demonstrate exact order, record count and byte preservation with an independently authored oracle. This is a local precursor to Lab 04 and the three module projects, not a new tree entry or production pipeline. Suggested time 30–45 minutes.

**Contract:** ASCII text, five events, unique IDs r1–r5, newline at end of each, fields separated by one literal space, severity INFO or ERROR. Expected events: r1 INFO; r2 ERROR; r3 INFO; r4 ERROR; r5 INFO. Three INFO, two ERROR. Expected chunk sizes: 17, 17, 8 bytes (each INFO line 8 bytes, ERROR line 9). Total 42 bytes. Chunks 2/2/1 lines, exact fixed names. The bounded workload is 42 bytes; the directory creation gate rejects pre-existing outputs. No formal multi-file atomic publication: treat output as a private candidate until all checks succeed.

### B15 — integrated implementation

```bash
(
    set -e -o pipefail
    mkdir output/project
    mkdir output/project/chunks
    # Oracle is specified independently of the producer's loop.
    printf 'r1 INFO\nr2 ERROR\nr3 INFO\nr4 ERROR\nr5 INFO\n' > output/project/expected.txt
    for n in 1 2 3 4 5; do
        if (( n % 2 == 0 )); then severity=ERROR; else severity=INFO; fi
        printf 'r%d %s\n' "$n" "$severity" || exit 1
    done | tee output/project/capture.txt | split -l 2 -d -a 2 - output/project/chunks/event-
    cmp output/project/expected.txt output/project/capture.txt
    # Exact expected inventory; arrays preserve argument boundaries.
    shopt -s nullglob
    chunks=(output/project/chunks/event-*)
    test "${#chunks[@]}" -eq 3
    test "${chunks[0]}" = output/project/chunks/event-00
    test "${chunks[1]}" = output/project/chunks/event-01
    test "${chunks[2]}" = output/project/chunks/event-02
    for f in "${chunks[@]}"; do test -f "$f" && test ! -L "$f" || exit 1; done
    cat "${chunks[@]}" > output/project/rebuilt.txt
    cmp output/project/expected.txt output/project/rebuilt.txt
    test "$(wc -l < output/project/rebuilt.txt)" -eq 5
    test "$(wc -c < output/project/rebuilt.txt)" -eq 42
    test "$(wc -l < "${chunks[0]}")" -eq 2
    test "$(wc -l < "${chunks[1]}")" -eq 2
    test "$(wc -l < "${chunks[2]}")" -eq 1
    test "$(wc -c < "${chunks[0]}")" -eq 17
    test "$(wc -c < "${chunks[1]}")" -eq 17
    test "$(wc -c < "${chunks[2]}")" -eq 8
    # Separate deterministic manifest for this fixed safe-name fixture.
    sha256sum "${chunks[@]}" > output/project/chunks.sha256
    sha256sum -c output/project/chunks.sha256
    awk '{n[$2]++} END {printf "INFO=%d ERROR=%d\n",n["INFO"],n["ERROR"]}' output/project/rebuilt.txt
    printf 'PASS: 5 records, 42 bytes, 3 ordered chunks\n'
)
```

Expected stdout:

```text
output/project/chunks/event-00: OK
output/project/chunks/event-01: OK
output/project/chunks/event-02: OK
INFO=3 ERROR=2
PASS: 5 records, 42 bytes, 3 ordered chunks
```

Note that the prefix glob is used **only** in a fresh, private, single-writer directory with a declared ASCII prefix, pinned locale, exact inventory and no symlinks. For arbitrary filenames use the NUL-safe techniques from lessons 18–19; never treat a textual filename manifest as universally unambiguous. The Bash loop's producer checks each write. All stages must complete; the oracle independently tests the full byte sequence. A failed check stops the exercise; keep partial output quarantined, never mark PASS from a later command. For a retry use a new sandbox; reusing the project directory deliberately fails. This is no-clobber run isolation, not idempotent replacement of an existing published report.

**Independent variants:** create a fresh seven-event fixture with an independently calculated oracle; adjust expected number of chunks and totals before execution. Swap two chunks, remove one, add a stale chunk, change a single byte, and simulate producer status 7; demonstrate that each fault is rejected. Keep faulted copies separate from the validated run. Record the original checksum again. Do not test by filling a disk. No real service logs, cloud storage or model API calls are needed.

**Deliverables:** declared record grammar, input oracle, captured stream, ordered chunk list, per-chunk counts and hashes, reassembled file, exact comparison status, failure matrix, command versions/locale, workspace budget, sanitized run notes. Independent check: write expected event IDs/counts by hand and compare to actual. The lesson authoring tests verify the fixed example only, not the learner's independent variant.

## 10. Engineering trade-offs, troubleshooting and recovery

| Symptom | Diagnostic | Corrective action |
|---|---|---|
| copy unexpectedly empty | input length, redirection, producer status | verify source first; never feed same file to tee as input and output |
| append doubles counts | compare repeated run and hashes | choose fresh output, not append, for deterministic reports |
| chunk name collision | check private directory creation and path | stop, use unique directory; no overwrite of stale files |
| expected bytes but wrong order | exact `cmp`, ordered inventory | restore manifest order; round-robin needs inverse mapping |
| invalid text at chunk edge | inspect byte sequences with `od` | reassemble or use format/character-aware segmentation |
| `csplit` fails or extra empty segment | inspect actual marker lines, offsets, pattern quoting | align regex and expected inventory; keep diagnostics separate |
| missing producer data despite status 0 | immediate per-stage status, expected full-input oracle | enable pipefail and validate independently |
| too many files or temporary-space shortage | input budget, `df -i`, `df -h`, suffix width | reduce workload; abort before publication; do not fill storage |
| command missing/unsupported option | `command -v`, version and manual | use tested compatible syntax or mark live exercise pending |
| slow tee fan-out | downstream progress, storage throughput | bound input; inspect slow destination later in module 05 |

The safe troubleshooting loop is reproduce on smallest synthetic fixture → verify paths, permissions, versions and locale → inspect bytes/records → isolate each stage → capture stdout/stderr/status → compare exact oracle → change one factor → rerun positive and negative tests. Never disable validation to make a command succeed. An interrupted write may leave partial data; do not call `csplit` cleanup a rollback. Preserve the last known-good result outside the failed run directory. Store only approved evidence; remove your owned temporary sandbox through the overview's authorized cleanup policy after reviewing its absolute path and content. No recursive cleanup command is provided because the user's actual directory and authorization are not known.

**Resource and cost reasoning:** a second stream copy increases bytes written; splitting adds file open/close and filesystem metadata costs. More chunks can improve scheduling flexibility but increase inode pressure and orchestration overhead. A pipe can reduce materialization of intermediates but fan-out and size-based modes can add I/O. Do not benchmark a tiny synthetic example and extrapolate throughput. Resource measurements belong in the later performance module; distributed partitioning, retries, object storage multipart semantics and durability guarantees belong in subsequent roadmaps. No cloud expenditure is necessary.

**Applications (illustrative, not claims about a real deployment):**

| Discipline | Use of these primitives | Boundary |
|---|---|---|
| Software/backend engineering | preserve sanitized test output while tallying results | not a structured logging framework |
| Data engineering | bounded simple-record batch preparation and verified reconstruction | format-aware CSV/JSON processing next |
| DevOps/SRE/platform | isolate sections of generated diagnostic reports | no production log capture without consent |
| ML/MLOps | prepare synthetic dataset shards and integrity evidence | no training-set split policy or leakage prevention by these commands alone |
| GenAI/AI infrastructure | chunk sanitized inference telemetry after framing validation | no token-level/model-aware partitioning; do not expose prompts |
| Cloud/distributed systems | stage bounded transfer pieces locally | no distributed commit, security or retry guarantees |

## 11. Independent practice, review and mastery gate

Complete theory first, then guided examples, then an unseen fixture without copying the solutions. Use local manuals in the independent phase. Document predictions, results and explanations. Revisit prerequisites if you cannot explain the evidence.

### Recall and worked-answer checks

1. What distinguishes `tee` from `split`? — Tee duplicates the complete input; split partitions it.
2. Does `tee input.txt` read that file? — No; it opens it as a destination. Use stdin redirection from a different file if appropriate.
3. What is the effect of `tee -a` twice? — Appends twice; may duplicate data.
4. A 17-byte file split at 5 bytes yields what sizes? — 5, 5, 5, 2; four files. 17 = 3×5 + 2.
5. Eleven complete records at 4 per chunk? — 4, 4, 3; three chunks.
6. Why can chunk total match input while reconstruction is wrong? — Order or content may differ; compare exact bytes.
7. Does `-C` preserve every line? — No; overlong lines can be cut.
8. Where does a default `/^SECTION /` marker go? — Start of next section (offset or suppression can change this).
9. `csplit` returns failure and removes chunks; is that safe rollback? — No, existing files could have been overwritten, and removal is not restoration.
10. Why can `wc -l` return zero for a nonempty chunk? — No LF bytes, e.g. final unterminated fragment.
11. Why is line split not valid CSV partitioning? — Quoted logical fields can contain newline.
12. Why can a successful consumer conceal failure? — Shell default pipeline status is last command's; capture each status and validate expected data.
13. Is `tee -p` a guarantee of complete replication? — No; it changes output-error handling, not semantic correctness or durability.
14. Does a matching hash establish source authenticity? — Only equality to a trusted reference under the hash assumption; not provenance or semantic validation.
15. Why choose explicit safe suffix width? — Deterministic naming and enough capacity; fixed-width names can be exhausted.

### Independent practical assessment

| Task | Acceptance evidence | Points |
|---|---|---:|
| Explain stream and tool choice | distinguish duplicate, partition, context, byte vs record | 15 |
| Capture an unseen five-line synthetic stream | independent oracle, exact file equality, stderr separation | 20 |
| Split 7 records at 3 per file and reconstruct | 3/3/1 records, expected inventory/order, byte comparison | 20 |
| Context split of a three-section report with preamble | predicted segment counts/sizes, marker retention, missing marker failure | 20 |
| Fault diagnosis | reject swapped/missing chunk, UTF-8 cut, producer failure, stale destination | 15 |
| Evidence and resource safety | source hash unchanged, versions/locale, bounded private workspace, no secrets | 10 |

Proposed threshold 80/100 and at least 70% of each category's points; all safety, exact-reassembly and failure-detection gates mandatory regardless of score. The rubric is lesson-specific, not a replacement for the module's assessment. Learner execution remains pending. If any tool is absent, complete conceptual work and arrange a compatible authorized lab before claiming mastery.

Record a learning note: what the commands read/write, predicted counts, actual statuses, version, byte comparisons, failure cause, recovery decision and limitations. Review again after 1, 3 and 7 days if useful, then use this evidence in Lab 04 and subsequent pipeline exercises. The next curricular topic by number is File 21; it and File 22 already exist and have separate outstanding freeze conditions. Do not regenerate them without explicit instruction.

## 12. Authoring verification and evidence

Reference environment: Debian GNU/Linux 13 (trixie), GNU Coreutils 9.7 (`tee`, `split`, `csplit`), Bash 5.2.37; each exact Bash block from this Markdown was executed in a new process with a shared fresh private temporary lab, UID/GID 65534, minimal PATH, C locale, umask 077, no startup profiles, 10-second subprocess timeout. The authoring harness created the isolated parent directory and dropped privileges before launching each shell. No network, package installation, real data or configuration edits occurred during tests. Setup B00 output path is redacted. All other stdout comparisons were exact (including LF and spaces), not just normalized. Each block returned zero; stderr was empty at the outer block boundary (expected error diagnostics redirected to private files in negative tests). The harness independently specified expected byte sequences for the seven input files and project chunks. Python is used only by the authoring test harness, not required for the learner.

| Block | Status | Observed stdout (escaped) |
|---|---|---|
| B00 | PASS; exit 0 | `'<private temporary lab path>\n'` |
| B01 | PASS; exit 0 | `'5\n10\n'` |
| B02 | PASS; exit 0 | `'first\nsecond\nreplacement\nfirst\n'` |
| B03 | PASS; exit 0 | `'event=ok\nsynthetic diagnostic\n'` |
| B04 | PASS; exit 0 | `'chunk-00: 2\nchunk-01: 2\nchunk-02: 1\n'` |
| B05 | PASS; exit 0 | `'part-00: 4\npart-01: 4\npart-02: 2\n'` |
| B06 | PASS; exit 0 | `' 41 c3\n a9 42\n 0a\n'` |
| B07 | PASS; exit 0 | `'0\n1\nempty input: no byte chunks\n3\n3\n1\n'` |
| B08 | PASS; exit 0 | `'a\nc\ne\nb\nd\nordinary concatenation changes order\n'` |
| B09 | PASS; exit 0 | `'9\n16\n13\nSECTION A\na1\na2\n'` |
| B10 | PASS; exit 0 | `'preamble\nSECTION A\n'` |
| B11 | PASS; exit 0 | `'missing marker rejected\n29\n'` |
| B12 | PASS; exit 0 | `'3\n'` |
| B13 | PASS; exit 0 | `'1\ndefault=0 stages=7 0 0\n1\npipefail=7 stages=7 0 0\npartial output is not accepted\n'` |
| B14 | PASS; exit 0 | `'1,"Doe\nJane"\ninput/letters.txt: OK\ninput/bytes.txt: OK\ninput/sections.txt: OK\ninput/utf8.txt: OK\ninput/no-final-lf.txt: OK\ninput/empty.txt: OK\ninput/quoted.csv: OK\n'` |
| B15 | PASS; exit 0 | `'output/project/chunks/event-00: OK\noutput/project/chunks/event-01: OK\noutput/project/chunks/event-02: OK\nINFO=3 ERROR=2\nPASS: 5 records, 42 bytes, 3 ordered chunks\n'` |

Additional bounded checks (not all incorporated into learner copy-paste blocks; results are actual harness observations):

| Test | Result | Evidence |
|---|---|---|
| Input bytes against independent Python oracle | PASS | 7 fixture byte sequences |
| Exact project chunk content | PASS | 3 independently specified byte sequences |
| Reject rerun without changing existing project | PASS | actual exit 1; original project hashes unchanged |
| Missing marker keeps files only with -k | PASS | assertion exit 0 |
| Invalid suffix capacity fails (bounded) | PASS | assertion exit 0 |
| tee missing destination fails despite consumer success | PASS | assertion exit 0 |
| Reordered chunks rejected | PASS | assertion exit 0 |
| Missing chunk rejected | PASS | assertion exit 0 |
| Extra stale chunk rejected by inventory | PASS | assertion exit 0 |
| Modified byte rejected by exact comparison | PASS | assertion exit 0 |
| Exact multiple produces no extra chunk | PASS | assertion exit 0 |
| UTF-8 fragments invalid and full source valid | PASS | strict Python decoding of 2 fragments and original |
| Post-test input checksum baseline | PASS | assertion exit 0 |

**Totals:** 16/16 executed Bash blocks passed, 13/13 additional checks passed, 7/7 original fixture byte sequences and 3/3 exact project chunk contents verified. These are 29 successful bounded test cases, not a guarantee of all implementations or failure schedules.

**Calculation review:** independent arithmetic confirmed all principal fixture sizes, chunk counts and 3,000,000 / 1,048,576 = 2.86102294921875 MiB. The section total is 38 bytes and loss of 9 leaves 29. Project output is 3×8 + 2×9 = 42 bytes. Storage estimate of 4S is conditional on retaining four full payload equivalents and excludes overhead.

**Correction and re-review:** corrected the setup block range from B01–B14 to B01–B15; clarified `tee -i` as SIGINT; assigned find output before checking emptiness in B07 and B11 so a failed find cannot be hidden by `test`. Reran the complete 16-block suite and 13 additional checks successfully. The mini-project collision test confirms the original output hashes stay unchanged on retry.

**Unexecuted cases:** `tee -p`, all explicit GNU output-error modes and scheduling-dependent broken-pipe behavior, `split -n l/N` / size-derived stream buffering, NUL separator mode, GNU `csplit -z`, `--suppress-matched`, `-b` and `{*}` (where described) were reviewed from documentation but not live-tested. No cross-platform, real disk exhaustion, crash durability, high-volume throughput, concurrent adversarial mutation or learner-specific test was attempted. The complete source tree is verified structurally, not every underlying upstream file body.

## 13. Technical source register

Research consulted 2026-12-05; links are provided for independent checking. Technical claims are paraphrased and focused on this lesson. Version-matched Debian 9.7 manual pages are cross-checked against GNU manuals and bounded local execution; POSIX pages describe a portability baseline, not verification of BSD or BusyBox. Source IDs below are lesson-local.

| ID | Reference | Access and purpose |
|---|---|---|
| S1 | [GNU Coreutils 9.11 manual](https://www.gnu.org/software/coreutils/manual/coreutils.html) | retrieved search excerpts for tee, split and csplit; direct individual chapter URLs failed |
| S2 | [GNU tee(1), man7](https://man7.org/linux/man-pages/man1/tee.1.html) | opened, newer GNU 9.11 flags and error modes |
| S3 | [Debian trixie tee(1)](https://manpages.debian.org/trixie/coreutils/tee.1.en.html) | opened, matching GNU 9.7 |
| S4 | [GNU split(1), man7](https://man7.org/linux/man-pages/man1/split.1.html) | opened, newer GNU 9.11 split modes and buffering |
| S5 | [Debian trixie split(1)](https://manpages.debian.org/trixie/coreutils/split.1.en.html) | opened, matching GNU 9.7 |
| S6 | [GNU csplit(1), man7](https://man7.org/linux/man-pages/man1/csplit.1.html) | opened, newer GNU 9.11 pattern and output options |
| S7 | [Debian trixie csplit(1)](https://manpages.debian.org/trixie/coreutils/csplit.1.en.html) | opened, matching GNU 9.7 |
| S8 | [Linux pipe(7)](https://man7.org/linux/man-pages/man7/pipe.7.html) | opened, byte stream, blocking and closure |
| S9 | [GNU Bash manual page](https://man7.org/linux/man-pages/man1/bash.1.html) | opened, pipelines and statuses; direct GNU pipeline chapter retrieval failed, local Bash test corroborates |
| S10 | [POSIX tee(1p)](https://man7.org/linux/man-pages/man1/tee.1p.html) | opened, portable options |
| S11 | [POSIX split(1p)](https://man7.org/linux/man-pages/man1/split.1p.html) | opened, default naming, fixed suffix limits and empty input |
| S12 | [POSIX csplit(1p)](https://man7.org/linux/man-pages/man1/csplit.1p.html) | opened, context boundaries and cleanup |

Research limits: direct access to three GNU HTML subchapters and Bash pipeline subchapter failed; retrieved GNU full-manual excerpts, distribution pages and local tests provide targeted corroboration. No claim of exhaustive independent verification of all flags, platform versions, resource bounds, scheduling outcomes or crash behavior. The supplied roadmap's original source IDs S01 and S19 cover GNU Coreutils and Linux pipe behavior; this local register extends those for File 20. Optional/explained modes not used in a Bash block are documentation-based and identified as such in §12. Use version-matched local documentation on your environment.

## 14. Mandatory review and quality assurance

This is a lesson-specific adaptation of all 76 original module-roadmap review criteria. The original tree was compared after removing its parent indentation: exact match between the supplied roadmap, prompt and available Computer Fundamentals tree (59 Markdown files). Only File 20 is delivered; module-wide obligations are not silently counted as completed by this lesson. **Structural pass** means the supplied tree matches; **Bounded pass** means selected actual execution evidence supports the scoped criterion; **Addressed** means instruction reviewed without claiming full live verification; **Referenced** means the relevant upstream/downstream topic remains its owner; **Conditional** means an outstanding verification obligation; **Not applicable** means unrelated to this file (not a module-wide pass).

| # | Original criterion | Status | Evidence or scope boundary |
|---:|---|---|---|
| 1 | Instruction compliance | Conditional | Scoped lesson only; upstream bodies, freeze and comprehensive option verification incomplete. |
| 2 | Curriculum alignment | Conditional | Exact module subtree matches all three available references; upstream revision differs (§1). |
| 3 | Project tree coverage | Structural pass | All 59 original files accounted for in matching tree; generation limited to requested file. |
| 4 | Topic completeness | Addressed | Required tee, split, csplit content in §§2–11; additional modes documented. |
| 5 | Technical accuracy | Bounded pass | 16 execution blocks and 13 extra checks; remaining documented modes not tested. |
| 6 | Source verification | Conditional | 12 sources; direct GNU chapter retrieval failed; cross-check limits §13. |
| 7 | Learning sequence | Addressed | Progressive sequence and prerequisites §1. |
| 8 | Beginner accessibility | Addressed | Definitions and diagrams §§2–3; worked examples. |
| 9 | Technical depth | Addressed | Mechanisms, options, boundaries, trade-offs §§4–10. |
| 10 | Text and binary data accuracy | Bounded pass | Byte/line distinctions and UTF-8 fixture B06–B07. |
| 11 | Character encoding accuracy | Bounded pass | UTF-8 split counterexample; conversion deferred to SC07. |
| 12 | Data-volume calculation accuracy | Bounded pass | Worked calculations §5, §6, §9 and test arithmetic. |
| 13 | Large-file inspection | Referenced | Preview limitations §7; full large-file instruction belongs in File 03. |
| 14 | Grep accuracy | Not applicable | Owned by another lesson/module; not re-taught or generated here. |
| 15 | Regular expression accuracy | Bounded pass | BRE boundaries and offsets B09–B11; full regex syntax owned by File 06. |
| 16 | Shell quoting accuracy | Addressed | Quoted BRE, array expansions, literal prefixes §§5–9. |
| 17 | Ripgrep accuracy | Not applicable | Owned by another lesson/module; not re-taught or generated here. |
| 18 | Field-extraction accuracy | Not applicable | Owned by another lesson/module; not re-taught or generated here. |
| 19 | Dataset combination accuracy | Bounded pass | Exact contiguous reassembly B04–B06, B09–B10, B12; not join semantics. |
| 20 | Sorting accuracy | Referenced | C locale and known chunk ordering; sorting lesson owns detailed sort. |
| 21 | Locale-dependent behavior | Addressed | C locale and deterministic fixture ordering §§3,9. |
| 22 | Deduplication accuracy | Not applicable | Owned by another lesson/module; not re-taught or generated here. |
| 23 | Character transformation | Not applicable | Owned by another lesson/module; not re-taught or generated here. |
| 24 | Sed accuracy | Not applicable | Owned by another lesson/module; not re-taught or generated here. |
| 25 | Safe file editing | Bounded pass | Fresh dirs, deliberate generated-file overwrite only, collision check. |
| 26 | AWK processing accuracy | Not applicable | Owned by another lesson/module; not re-taught or generated here. |
| 27 | AWK transformation accuracy | Referenced | AWK summary reused in B15; no new AWK language lesson. |
| 28 | Aggregation accuracy | Bounded pass | B15 group counts INFO=3 ERROR=2; no new aggregation curriculum. |
| 29 | Bulk-processing accuracy | Addressed | Bounded file count, private prefix and argument safety §§3,9. |
| 30 | Filename-handling safety | Addressed | Explicit paths, quoted arrays; NUL-safe reuse §§1,9. |
| 31 | Stream splitting and formatting | Bounded pass | All three target tools live tested; formatting deferred to File 21. |
| 32 | Binary inspection accuracy | Referenced | Byte inspection B06; full binary inspection File 22. |
| 33 | Encoding-conversion accuracy | Not applicable | Owned by another lesson/module; not re-taught or generated here. |
| 34 | Base64 accuracy | Not applicable | Owned by another lesson/module; not re-taught or generated here. |
| 35 | Line-ending normalization | Not applicable | Owned by another lesson/module; not re-taught or generated here. |
| 36 | CSV and TSV accuracy | Bounded pass | Multiline CSV counterexample B14; full CSV/TSV lesson deferred. |
| 37 | Structured CSV parsing | Not applicable | Owned by another lesson/module; not re-taught or generated here. |
| 38 | JSON format accuracy | Not applicable | Owned by another lesson/module; not re-taught or generated here. |
| 39 | Jq processing accuracy | Not applicable | Owned by another lesson/module; not re-taught or generated here. |
| 40 | JSONL processing accuracy | Not applicable | Owned by another lesson/module; not re-taught or generated here. |
| 41 | YAML processing accuracy | Not applicable | Owned by another lesson/module; not re-taught or generated here. |
| 42 | Yq implementation compatibility | Not applicable | Owned by another lesson/module; not re-taught or generated here. |
| 43 | Compressed-stream processing | Not applicable | Owned by another lesson/module; not re-taught or generated here. |
| 44 | Log-processing accuracy | Referenced | Synthetic telemetry scenario only; full log parsing File 33. |
| 45 | Data-validation accuracy | Bounded pass | Exact inventory and independent oracle, negative checks §9,12. |
| 46 | Data-transformation correctness | Bounded pass | Lossless reconstruction vs deliberate discard and reorder. |
| 47 | Streaming and memory behavior | Addressed | Backpressure, storage and state; not measured resource bounds. |
| 48 | Pipeline failure handling | Bounded pass | B13 and destination-failure check; SIGPIPE scheduling untested. |
| 49 | Safe output publication | Conditional | Private candidate output only; publication and durability deferred to File 37. |
| 50 | Idempotency and reproducibility | Bounded pass | Collision rejection, deterministic data oracle and manifest; append not idempotent. |
| 51 | Large-data processing | Addressed | Bounded chunk/resource budget; no large-scale tests. |
| 52 | Data provenance accuracy | Referenced | Manifest and provenance limits; full provenance File 39. |
| 53 | Data-integrity verification | Bounded pass | 7 input baselines, exact reassembly, 3 independent chunk oracles. |
| 54 | ETL project accuracy | Referenced | Prepares project 01; no ETL project generation. |
| 55 | ML dataset profiling | Referenced | Prepares project 02; no dataset profiling project generation. |
| 56 | AI inference log-analysis project | Referenced | Prepares project 03; no actual inference or JSONL project generation. |
| 57 | Command and pipeline verification | Bounded pass | All executable blocks and extra assertions; untested modes §12. |
| 58 | Platform compatibility | Conditional | GNU/Linux reference only; portability guidance from POSIX; WSL/BSD/BusyBox not tested. |
| 59 | Troubleshooting methodology | Addressed | Diagnostic and recovery table §10. |
| 60 | Evidence integrity | Addressed | Actual vs expected outputs, theoretical estimates and limitations §12. |
| 61 | Practical applicability | Addressed | Guided exercises, mini-project and independent assessment. |
| 62 | Practical safety and accessibility | Bounded pass | Non-root isolated execution; learner environment remains untested. |
| 63 | Data protection | Bounded pass | Input checksums, output collision gate, deliberate generated-output overwrite only. |
| 64 | Security and privacy | Addressed | Synthetic data, no secrets, no shell-injected filters, private outputs. |
| 65 | Redaction correctness | Not applicable | Owned by another lesson/module; not re-taught or generated here. |
| 66 | Resource and cost awareness | Addressed | Resource admission and theoretical budget; no paid compute. |
| 67 | Laboratory coverage | Referenced | Relevant Lab 04 handoff; lab file not regenerated. |
| 68 | Practical project coverage | Addressed | Scoped mini-project; original module projects not regenerated. |
| 69 | Supporting document coverage | Referenced | Learning notes, assessment and evidence reuse; original supporting files not changed. |
| 70 | Prerequisite management | Conditional | Upstream mappings from roadmap and available tree; lesson bodies not verified. |
| 71 | Scope management | Addressed | Only requested File 20; adjacent topic scope boundaries explicit. |
| 72 | Learning outcomes | Addressed | Learning outcomes §1 and measurable gates §11. |
| 73 | Assessment coverage | Addressed | Recall, independent assessment, mandatory safety gates §11; learner pending. |
| 74 | Industry relevance | Addressed | Illustrative engineering use cases and limits §10. |
| 75 | Structural consistency | Structural pass | Exact target path and 59-entry module tree preserved. |
| 76 | Objective fulfillment | Conditional | Scoped objective addressed; unresolved freeze requirements §15. |

**Re-review conclusion:** no failed bounded test remains. The known scope and evidence limitations are not resolved by test success; do not declare unconditional freeze. Earlier lesson and module review obligations remain separate.

## 15. Finalization, freeze status and next scheduled file

**Finalization status:** generated and internally reviewed for the scoped lesson. **Unconditional freeze: withheld** because exact upstream reference revision/lesson bodies and full platform and option verification are unavailable, and previous module/lesson freeze requirements were not resolved. This document is a candidate for future approval; the user must authorize any subsequent revision. Passing bounded authoring tests is not learner mastery, certification or a production guarantee. The synthetic fixtures, budgets and rubric are author-designed and explicitly scoped. No other topic file or original tree is changed.

**Sequence note:** File 20 was requested out of order after Files 21 and 22. The numerical successor is File 21, already generated. The next not-yet-generated scheduled file in this conversation is 23/59, `SC07-Binary-Inspection-Encoding-and-Normalization/23-iconv-encoding-conversion-and-invalid-input.md`, subject to the outstanding freeze requirements. Wait for the learner's instruction before generating it.
