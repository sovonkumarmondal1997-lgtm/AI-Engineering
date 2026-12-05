# 25 — dos2unix, unix2dos, and Line-Ending Normalization

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `03-Linux-Text-and-Data-Processing/`  
**Subcategory:** `SC07-Binary-Inspection-Encoding-and-Normalization/`  
**File:** `25-dos2unix-unix2dos-and-line-ending-normalization.md`  
**Scheduled position:** 25/59 (25th of 39 numbered lessons).  
**Version:** 1.0 — reviewed lesson candidate; unconditional freeze withheld.  
**Review date:** 2026-12-05.  
**Suggested study time:** 90–150 minutes, plus independent practice (planning estimate).

## 1. Curriculum context and learning contract

This lesson expands the exact File 25 entry in `03-Linux-Text-and-Data-Processing(2).md` and applies the topic, research, safety and QA requirements in `Pasted text(20261204-222516).txt`. The complete 59-file module subtree (71 entries including directories) matches both attachments and the available `Computer_Fundamentals(20261204-222049).md` after removing parent indentation. The exact `Computer_Fundamentals(2).md` named in the prompt is unavailable; structural agreement does not establish equivalence of that revision or the contents of every upstream lesson. The attached roadmap itself withholds unconditional freeze. Previous generated lessons and pending checks are unchanged.

```text
03-Linux-Text-and-Data-Processing/
└── SC07-Binary-Inspection-Encoding-and-Normalization/
    ├── 22-strings-od-xxd-and-hexdump-binary-inspection.md
    ├── 23-iconv-encoding-conversion-and-invalid-input.md
    ├── 24-base64-encoding-decoding-and-why-it-is-not-encryption.md
    └── 25-dos2unix-unix2dos-and-line-ending-normalization.md
```

### 1.1 Prerequisites and admission

| Reused knowledge | Independent entry check |
|---|---|
| Stage 0 number systems, files, encodings | Explain `0d` and `0a` in hexadecimal and decimal. |
| Stage 0 OS processes; Stage 1 Module 01 | Explain a shebang, quoted paths, redirection, stdin, stderr and nonzero status. |
| Stage 1 overview and Module 02 | Explain private non-root workspace, SHA-256, `cmp`, input preservation and safe destination selection. |
| Lessons 01–03 | Distinguish bytes, newlines and logical records; explain a missing final LF. |
| Lessons 13–14, 22–23 | Explain sed's end-of-pattern-space anchor, byte inspection with `od`, and why encoding must be established before normalization. |
| Lesson 24 | Distinguish encoding from normalization and encryption. |

If any diagnostic fails, revisit its owner and retry before running the integrated exercise. The target is local plain-text normalization, not binary repair, arbitrary Unicode transformation, CSV parsing, source-control administration, or enterprise ETL. File 26 owns CSV/TSV grammar; Files 34–39 deepen validation, scaling, failure handling, output publication and provenance. No Python or paid computing resources are required for the learner.

### 1.2 Learning outcomes and progression

After study, explain LF/CRLF/CR at byte level; classify line endings and final terminators; choose a conversion direction and explicit data contract; use `dos2unix`/`unix2dos` safely when available; detect unsupported input and distinguish skipped conversions from success; prove expected bytes, counts and input integrity; diagnose CRLF-related Linux script failures; and explain when normalization is inappropriate. Progress from theory → byte arithmetic → guided demonstrations → native utility practice → negative tests → independent project → assessment. Predict outputs before executing. Record tool versions and actual results rather than memorizing them.

## 2. What a line ending is and why it matters

A line ending is a convention for representing the end of a physical text line. The operating system stores file bytes; the writer and reader decide how those bytes represent text and records. The historical names carriage return (CR) and line feed (LF) refer to returning to the beginning of a line and moving down a line. Modern file storage does not itself perform those physical motions.

| Convention | Escaped notation | Hex bytes in ASCII / UTF-8 | Decimal | Typical context |
|---|---|---|---|---|
| LF | `\n` | `0a` | 10 | Unix, Linux, modern macOS text |
| CRLF | `\r\n` | `0d 0a` | 13, 10 | Common Windows text and some protocol/file contracts |
| CR | `\r` | `0d` | 13 | Classic Mac text; also a control character in other contexts |

These are conventions, not mandatory properties of every file on an OS. Linux can store CRLF unchanged; Windows applications can write LF. UTF-16 and other encodings need interpretation at their code-unit boundaries (e.g. CRLF is `0d 00 0a 00` in UTF-16LE). The table does not authorize searching arbitrary binary data for these patterns.

For two lines `a` and `b`:

```text
CRLF:  61 [0d 0a] 62 [0d 0a]  = 6 bytes
LF:    61 [0a]    62 [0a]     = 4 bytes
CR:    61 [0d]    62 [0d]     = 4 bytes
```

The visible letters remain the same, but the stored byte sequence and checksum change. LF and CRLF share a final LF byte; counting LF cannot distinguish the two styles. A final unterminated fragment may be a valid record under a particular input contract, but `wc -l` counts LF bytes, not all logical records [S5]. An empty file is different from a file containing a single newline (one empty physical line). Blank lines, trailing spaces and a final newline are separate policy choices.

### 2.1 Why engineering systems care

- Linux shell scripts can fail to launch when the interpreter path in a shebang contains a trailing CR; an apparently identical script may behave differently when invoked through a shell.
- A CR at the end of a simple line-oriented field can make a literal comparison fail, contaminate keys, or cause a numerical/string discrepancy.
- Dataset producers on different operating systems can generate differing checksums for visually identical text. Hash the raw source and separately hash the normalized representation.
- Some serialized formats specify line conventions or preserve embedded newline characters as field content. Do not treat all text as freely normalizable. See File 26 for CSV; RFC 4180 permits line breaks in quoted fields [S7].

## 3. Internal mechanism: normalize only after declaring the contract

```text
raw bytes (immutable)
       |
       v
identify expected encoding, format and newline policy
       |
       +-- unsupported / unknown --> reject or investigate; no conversion
       v
inspect byte boundaries, CRLF / LF / bare CR, final terminator
       |
       v
convert into separate staged output
       |
       v
check command status + expected bytes + record/count policy
       |
       +-- failure --> discard owned stage, keep source and prior output
       v
verified local artifact + evidence
```

For this lesson's strict ASCII plain-text project, the accepted bytes are printable ASCII (`0x20`–`0x7e`), tab, CR and LF. Only nonempty, fully terminated, uniform LF or uniform CRLF inputs are allowed. Embedded bare CR, mixed line endings, NUL, BOM, invalid/non-ASCII bytes and an unterminated final line are rejected. This deliberately narrow teaching contract is not a universal definition of text. It keeps the normalization procedure separate from encoding detection and structured parsing. Other applications may permit mixed endings, UTF-8, empty data, or an unterminated last record; such decisions require a different explicitly tested policy.

Conceptual CRLF-to-LF state machine (not a claim about a particular utility's source implementation): read a byte; if CR is encountered, inspect the next byte; replace CRLF with LF, otherwise reject or preserve according to the declared contract. For LF-to-CRLF, replace each LF in an already verified LF-only stream with CRLF. Applying this expansion naively to CRLF introduces an extra CR. A converter must not mistake a CRLF pair for a lone LF. State can be maintained across read-buffer boundaries; a pipe does not preserve record boundaries.

### 3.1 Worked calculations

Let `P` be payload bytes excluding terminators, `r` CRLF terminators, `u` lone LF terminators, and `c` bare CR bytes (not part of CRLF). For ASCII/UTF-8 bytes under a policy that removes CR only from CRLF and leaves bare CR unchanged:

- Input bytes = `P + 2*r + u + c`.
- Output bytes = `P + r + u + c`.
- Difference = `r` bytes. LF byte count stays `r + u`.
- Expanding verified LF-only data to CRLF adds one byte per LF.

Example 1: `a\r\nb\r\n` has P=2, r=2, u=c=0. Input 2+4=6; output 2+2=4; 2 bytes removed, reduction 2/6×100≈33.33%. Two LF bytes remain.

Example 2: `alpha\r\nbeta\r\n` has P=5+4=9, r=2. Input=13, output=11; reduction 2/13×100≈15.38%.

Example 3: 1,000,000 records with 120 payload bytes and CRLF each have 122,000,000 bytes (122 MB). After normalization: 121,000,000 bytes (121 MB); savings 1,000,000 bytes = 1 MB ≈ 0.953674 MiB, or 0.819672% of input. This is an arithmetic estimate, not a measured runtime or storage benchmark. A file-to-file conversion still needs output capacity; temporary staging, backups and logs may increase disk demand.

The formula is invalid if BOM or encoding changes occur, additional newlines are inserted, or a different format is parsed. Validate actual byte counts, not a presumed saving.

## 4. Safe laboratory setup

Use a dedicated Bash session in an authorized writable Linux guest-native directory (native Linux, VM, WSL 2 Linux filesystem, or unprivileged container without host secrets). No root, no sudo, no global config changes, no recursive conversion, no real datasets. Verify working directory, identity, capacity, installed commands and local manual versions. The examples use GNU sed/coreutils and Bash. Proposed limit: synthetic inputs at most 1 MiB each, total scratch budget 100 MiB, 10-second authoring-test timeout for the bounded suite; adapt downward on constrained hosts. Timeout is not a complete resource sandbox. Use a fresh session for a repeat rather than overwrite previous evidence.

Run blocks marked **RUN** in order in the same dedicated Bash session. They intentionally stop on unexpected failures. Blocks marked **NATIVE — PENDING** are separate optional practice, not included in the reference execution results. Do not paste illustrative expected outputs into the shell. Keep originals unchanged; clean only your own known workspace through the approved lab procedure after collecting evidence.

**RUN 01 — setup and immutable synthetic fixtures.**

```bash
[ "$(id -u)" -ne 0 ] || { printf '%s\n' 'Non-root lab required' >&2; exit 1; }
set -euo pipefail
umask 077
export LC_ALL=C
lab=$(mktemp -d ./eol-lab.XXXXXX)
cd -- "$lab"
mkdir input expected output evidence
printf 'a\r\nb\r\n' > input/dos.txt
printf 'a\nb\n' > input/unix.txt
printf 'a\rb\r' > input/mac.txt
printf 'a\r\nb\n' > input/mixed.txt
printf 'a\rb\n' > input/bare-cr.txt
printf 'a\r\nb' > input/noeol.txt
printf 'a\r' > input/final-cr.txt
printf 'a\000b\r\n' > input/nul.txt
printf '\357\273\277a\r\n' > input/bom.txt
printf '\377\r\n' > input/nonascii.txt
printf 'A\303\251\r\n' > input/utf8.txt
printf '\377\376a\000\r\000\n\000' > input/utf16le.txt
printf 'a\r\n\r\nb\r\n' > input/blank-lines.txt
printf 'a\n\nb\n' > expected/blank-lines.txt
: > input/empty.txt
printf '#!/bin/sh\r\nprintf "hello\\n"\r\n' > input/script-crlf.sh
printf '#!/bin/sh\nprintf "hello\\n"\n' > expected/script-lf.sh
printf 'alpha\r\nbeta\r\n' > input/report.txt
printf 'alpha\nbeta\n' > expected/report.txt
printf 'a\nb\n' > expected/basic-lf.txt
printf 'a\r\nb\r\n' > expected/basic-crlf.txt
printf 'a' > expected/final-cr-removed.txt
# Set mode before recording hashes; subsequent commands do not change input files.
chmod u+x input/script-crlf.sh
sha256sum input/* > evidence/input.sha256
printf 'fixture-count=%s\n' "$(wc -l < evidence/input.sha256)"
```

Expected: `fixture-count=16`. `input/*` is safe here solely because the private fixture set has fixed simple names, no unexpected entries and no hostile concurrent writer. It is not a general filename manifest protocol. The setup creates only new synthetic files. The original-input hash manifest checks content, not metadata or provenance authenticity.

## 5. Beginner guided demonstrations: inspect before converting

### 5.1 Inspect exact bytes and counts

**RUN 02 — compare LF, CRLF, CR and mixed input.**

```bash
for f in dos unix mac mixed noeol empty; do
    printf '%s bytes=%s LF=%s\n' "$f" "$(wc -c < "input/$f.txt")" "$(wc -l < "input/$f.txt")"
    od -An -v -tx1 "input/$f.txt"
done
```

Expected stdout (leading alignment may vary):

```text
dos bytes=6 LF=2
 61 0d 0a 62 0d 0a
unix bytes=4 LF=2
 61 0a 62 0a
mac bytes=4 LF=0
 61 0d 62 0d
mixed bytes=5 LF=2
 61 0d 0a 62 0a
noeol bytes=4 LF=1
 61 0d 0a 62
empty bytes=0 LF=0
```

`od -An -v -tx1` hides the address column, disables duplicate-line suppression and prints one-byte hex units. It reads bytes without interpreting the data as executable code [S10]. Inspect only bounded known fixtures; use `-N` to limit previews if needed. `wc -c` counts bytes; `wc -l` counts LF. Neither proves the file is a valid dataset. An incomplete final line can be overlooked by a newline count.

### 5.2 GNU sed fallback for known ASCII CRLF text

The roadmap demonstrates `sed 's/\r$//'` on a controlled CRLF fixture. In GNU sed, each ordinary cycle processes a line without its LF terminator; `\r` denotes CR and `$` is the end of the pattern space. The substitution removes a trailing CR, and sed writes the resulting text. This is not a universal newline detector; a trailing CR in an unterminated final fragment can also be removed. Do not use it until the contract has been established. GNU-specific escape syntax is not assumed portable to every sed implementation [S3, S8].

**RUN 03 — convert known CRLF and reconstruct verified LF input.**

```bash
sed 's/\r$//' input/dos.txt > output/basic-lf.txt
cmp output/basic-lf.txt expected/basic-lf.txt
sed 's/$/\r/' input/unix.txt > output/basic-crlf.txt
cmp output/basic-crlf.txt expected/basic-crlf.txt
od -An -v -tx1 output/basic-lf.txt
od -An -v -tx1 output/basic-crlf.txt
printf 'round-trip-oracles=PASS\n'
```

Expected: `61 0a 62 0a`, then `61 0d 0a 62 0d 0a` (one line each), then `round-trip-oracles=PASS`. The LF-to-CRLF command is restricted to LF-only, fully terminated text. Do not run it repeatedly on its output. The two files are compared with independent expected fixtures, not just with each other.

### 5.3 Counterexamples: why blanket substitution is dangerous

**RUN 04 — intentional incorrect transformations on synthetic data only.**

```bash
# Wrong for general text: erases every CR, including meaningful internal CR.
tr -d '\r' < input/bare-cr.txt > output/unsafe-tr.txt
# Wrong for general text: may remove final bare CR even without an LF.
sed 's/\r$//' input/final-cr.txt > output/unsafe-sed.txt
cmp output/unsafe-sed.txt expected/final-cr-removed.txt
# Wrong direction / precondition: already-CRLF input receives extra CR bytes.
sed 's/$/\r/' input/dos.txt > output/unsafe-expansion.txt
for f in unsafe-tr unsafe-sed unsafe-expansion; do
    printf '%s: ' "$f"
    od -An -v -tx1 "output/$f.txt"
done
```

Expected hex (alignment may vary): `61 62 0a`, `61`, `61 0d 0d 0a 62 0d 0d 0a`. The command statuses are successful but the transformations violate the intended data contract. A line-ending fix is not the same as deleting every CR, normalizing all Unicode characters, or repairing invalid input. Never use an unsafe counterexample on personal or production files.

## 6. Native conversion utilities — documented behavior and pending practice

The upstream dos2unix package supplies both programs. The installed version and build options determine available features. Consult `man dos2unix`, `dos2unix --version`, `unix2dos --version`, and local help. Reference [S1] describes upstream 7.5.7, while [S2] is the Debian trixie package manual. These document the behavior; neither executable was present in the reference runtime. No installation was attempted. Native commands below are deliberately marked pending.

### 6.1 Syntax and option reference

| Purpose | Command or option | Engineering caution |
|---|---|---|
| Inspect | `dos2unix -i FILE` | Information only; counts and text/binary indication, not format validity. |
| CRLF → LF | `dos2unix -n IN OUT` | Explicit pair; ensure output is a new distinct path. |
| LF → CRLF | `unix2dos -n IN OUT` | Confirm input contract and expected bytes. |
| Overwrite input | `-o` or ordinary file operand | Default upstream old-file behavior; do not use in this course. |
| BOM policy | `-b` keep; `-r` remove; `-m` add | Separate from line ending policy; verify encoding and expected bytes. |
| Final newline | `-e` / `--add-eol` | Changes unterminated final line; use only if intentional and supported. |
| Binary safety | `-s` (default); `--error-binary` in documented versions | Heuristic, not validation; default skip can be success. Never force binary conversion (`-f`). |
| Legacy Mac mode | `-c mac` | Only when bare CR is the known terminator, not arbitrary CR-bearing data. |
| Stream output | `-O` in supporting versions | Redirect to a fresh stage; confirm local availability. |
| Preserve timestamp | `-k` | Does not establish identical bytes or metadata. |
| Quiet | `-q` | Avoid: manuals document status suppression for many errors. |

New-file mode does not guarantee that a pre-existing destination is safe to overwrite. In particular, never supply the same input and output, uncontrolled wildcard pairs, a symlink or a directory. Use a fresh single-owner directory and explicit `--` before dash-prefixed file operands where applicable. Do not select code-page conversion modes or UTF-16 options without understanding the separate encoding policy. The docs describe BOM and UTF-16 conversion behavior [S1, S2]; raw-byte equality is not expected if those choices change the encoding. `-i` flags such as `d`, `u`, `m`, `b`, `t` select inspection fields; `0` is the NUL-termination option in supporting versions. A human-readable inventory containing filenames is not a safe argument stream by default (reuse Files 18–19).

### 6.2 Native tool admission and safe forward/reverse exercise

**NATIVE — PENDING 01.** In the same private lab, after completing setup, use these commands only when both tools are installed and the options are confirmed. If missing, stop this optional block, record missing utility and use the verified GNU sed fallback for the strict fixtures. Do not install packages on the primary computer merely to complete the lesson; seek authorization for a trusted distro package in a suitable lab.

```bash
(
    set -euo pipefail
    command -v dos2unix
    command -v unix2dos
    dos2unix --version
    unix2dos --version
    dos2unix -i input/dos.txt input/unix.txt input/mac.txt input/mixed.txt input/noeol.txt
    mkdir output/native
    dos2unix -n input/dos.txt output/native/lf.txt
    cmp output/native/lf.txt expected/basic-lf.txt
    unix2dos -n output/native/lf.txt output/native/crlf.txt
    cmp output/native/crlf.txt expected/basic-crlf.txt
    sha256sum -c evidence/input.sha256
)
```

Documented expectation, not an observed run: counts for `dos.txt` are 2 DOS, 0 Unix, 0 Mac; `unix.txt` 0,2,0; `mac.txt` 0,0,2; `mixed.txt` 1,1,0; `noeol.txt` 1,0,0. Expected outputs are LF and CRLF golden files; both comparisons and hash checks must succeed. Exact information columns and diagnostics are version-dependent. Keep warnings visible. Success means the named checks passed for this fixture, not general format or encoding correctness.

### 6.3 Native special cases and status matrix

**NATIVE — PENDING 02.** Run once in the private lab only if local manual confirms `-e`, `-r`, `-b`, `-c mac` and `--error-binary`. If an option is missing, mark that case pending separately rather than guessing syntax. The expected fixtures are defined independently.

```bash
(
    set -euo pipefail
    mkdir output/native-special
    printf 'a\nb' > output/native-special/want-noeol
    printf '\357\273\277a\n' > output/native-special/want-bom
    printf 'a\n' > output/native-special/want-no-bom
    dos2unix -n input/noeol.txt output/native-special/noeol
    cmp output/native-special/noeol output/native-special/want-noeol
    dos2unix -e -n input/noeol.txt output/native-special/added-eol
    cmp output/native-special/added-eol expected/basic-lf.txt
    dos2unix -b -n input/bom.txt output/native-special/keep-bom
    cmp output/native-special/keep-bom output/native-special/want-bom
    dos2unix -r -n input/bom.txt output/native-special/drop-bom
    cmp output/native-special/drop-bom output/native-special/want-no-bom
    dos2unix -c mac -n input/mac.txt output/native-special/from-mac
    cmp output/native-special/from-mac expected/basic-lf.txt
    if dos2unix --error-binary -n input/nul.txt output/native-special/rejected; then
        printf '%s\n' 'Unexpected successful binary conversion/skip' >&2; exit 1
    else
        printf 'binary-check-status=%s\n' "$?"
    fi
    sha256sum -c evidence/input.sha256
)
```

These are documented expectations pending live verification. Record stderr, exact status, destination existence and bytes for each case; if binary detection does not reject the fixture, stop, do not force conversion, and review the version. A default binary skip can return success; `--error-binary` is not a universal parser or encoding validator. A skipped file, a system error, a missing program, and an output that violates policy require distinct evidence. Do not use quiet mode to hide warnings. The native exercise is not a prerequisite for executing the fallback examples, but its absence blocks full native-tool mastery.

## 7. Encoding boundaries, scripts and data formats

### 7.1 BOM and multibyte encodings

A UTF-8 BOM is `ef bb bf`, not a newline. A UTF-16LE BOM is `ff fe`; each ASCII-range UTF-16LE code unit here occupies two bytes. Line ending conversion and encoding conversion are logically distinct operations, even if a program combines them. Use lesson 23's explicit encoding contract and validation procedure before treating a stream as ASCII-compatible. A byte-oriented sed replacement must not be assumed to normalize UTF-16 or unknown encodings. Do not remove BOMs by default from arbitrary files; a receiving format may require a specific policy.

**RUN 05 — read-only byte inspection of encoding cases.**

```bash
for f in bom utf8 utf16le; do
    printf '%s: ' "$f"
    od -An -v -tx1 "input/$f.txt"
done
```

Expected hex: `ef bb bf 61 0d 0a`; `41 c3 a9 0d 0a`; `ff fe 61 00 0d 00 0a 00`. The UTF-8 payload A plus é occupies 3 bytes, then CRLF adds 2. These examples do not establish full encoding validation.

### 7.2 CRLF in Linux shebangs

Linux interpreter scripts begin with a `#!` directive specifying the interpreter [S4]. CRLF can introduce an unwanted CR into that interpreter path on Linux. The executable may exist yet fail with an interpreter-related error. Do not fix by globally changing the system shell or installing an unrelated interpreter. Check first-line bytes, permissions, intended interpreter path and line endings. `bash script` bypasses direct shebang selection but does not necessarily solve CR elsewhere in the script.

**RUN 06 — reproduce and fix a known harmless synthetic script.**

```bash
od -An -v -tx1 -N 11 input/script-crlf.sh
if ./input/script-crlf.sh > evidence/crlf.stdout 2> evidence/crlf.stderr; then
    printf '%s\n' 'Unexpected direct execution success; investigate environment' >&2; exit 1
else
    printf 'crlf-direct-status=%s\n' "$?"
fi
sed 's/\r$//' input/script-crlf.sh > output/script-lf.sh
cmp output/script-lf.sh expected/script-lf.sh
chmod u+x output/script-lf.sh
./output/script-lf.sh > evidence/lf.stdout
printf 'hello\n' > expected/script-stdout.txt
cmp evidence/lf.stdout expected/script-stdout.txt
cat evidence/lf.stdout
```

Expected first bytes: `23 21 2f 62 69 6e 2f 73 68 0d 0a`. Direct execution is expected to fail in the admitted Linux environment (exact diagnostics/status can vary), and the verified LF copy prints `hello`. A filesystem mounted `noexec` can make both scripts fail; do not bypass an execution restriction. The input script was explicitly authored and is the only input executable used. No unknown downloaded executable is run.

### 7.3 Format-aware caution and source control

For CSV, a physical CRLF may separate records or occur inside a quoted value. Blind newline conversion can change a field's semantic content or violate a receiving convention. Preserve raw bytes and use a format-aware parser and explicit serialization policy in Files 26–27. Do not use this lesson's strict scanner as a CSV schema validator. JSONL framing, YAML indentation, signed payloads and checksum-verified artifacts likewise require format-specific rules. Byte changes invalidate old byte hashes and may invalidate signatures; do not repair signed artifacts without an authorized re-signing workflow.

In a later Git-managed repository, a reviewed `.gitattributes` policy such as `*.sh text eol=lf` can control text normalization/checkouts for shell scripts [S6]. This is a conceptual preview, not a command to change an existing repository. Review binary rules, configuration precedence and working-tree changes before introducing policies; do not modify global `core.autocrlf` or renormalize a real repository as part of this lesson.

## 8. Intermediate practice: inspect and enforce a byte-level contract

We need a reusable preflight rather than a guessed filename extension. The following bounded scanner consumes decimal bytes printed by `od`; AWK maintains a pending CR flag, counts pairs, lone LF and bare CR separately, counts disallowed bytes, tracks size and last byte. It rejects a CR followed by anything other than LF as a bare CR (including a trailing CR at EOF). Because the scanner reads numeric byte values rather than raw text, NUL cannot disappear due to string handling. It uses simple upstream AWK and pipeline knowledge rather than teaching AWK again. It is a local ASCII policy example, not a full Unicode detector, structured parser or high-throughput implementation.

**RUN 07 — define inspection and strict validation functions.**

```bash
inspect_eol() {
    od -An -v -tu1 -- "$1" | awk '
        { for (i=1;i<=NF;i++) {
            b=$i+0; n++; last=b
            if (b!=9 && b!=10 && b!=13 && (b<32 || b>126)) bad++
            if (pending) {
                if (b==10) { dos++; pending=0; continue }
                bare++; pending=0
            }
            if (b==13) pending=1
            else if (b==10) unix++
        }}
        END {
            if (pending) bare++
            printf "%d %d %d %d %d %d\n",n,dos,unix,bare,bad,(n>0 && last==10)
        }'
}
check_eol() {
    # Contract: trusted regular non-symlink file, 1..1048576 bytes,
    # ASCII allowed set, no bare CR, uniform LF or CRLF, final LF.
    local f=$1 report size n dos unix bare bad final
    [[ -f "$f" && ! -L "$f" ]] || return 2
    size=$(wc -c < "$f") || return 3
    (( size>0 && size<=1048576 )) || return 4
    report=$(inspect_eol "$f") || return 3
    read -r n dos unix bare bad final <<< "$report" || return 3
    (( n==size && bare==0 && bad==0 && final==1 && dos+unix>0 )) || return 4
    (( dos==0 || unix==0 )) || return 4
    if (( dos>0 )); then printf 'CRLF %d %d\n' "$n" "$dos"
    else printf 'LF %d %d\n' "$n" "$unix"; fi
}
printf 'scanner-ready\n'
```

`inspect_eol` columns are bytes, CRLF pairs, lone LF, bare CR, invalid-policy bytes, ends-with-LF flag. `check_eol` outputs style, bytes, terminator count or returns a local policy status: 2 path/type failure, 3 inspection/I/O failure, 4 contract violation. These are custom function statuses, not native utility status codes. The preflight assumes an immutable trusted file and private single-owner directory; the checks do not eliminate time-of-check/time-of-use races. AWK numeric arithmetic is safe for the bounded fixture sizes, not arbitrary very large integers. `od` expands bytes to text and incurs significant overhead; production scale requires a suitable parser/streaming implementation (File 35).

**RUN 08 — exercise positive and negative cases.**

```bash
for f in dos unix mac mixed bare-cr noeol final-cr nul bom nonascii utf8 utf16le blank-lines empty; do
    printf '%s: ' "$f"
    inspect_eol "input/$f.txt"
done
[[ $(check_eol input/dos.txt) == 'CRLF 6 2' ]]
[[ $(check_eol input/unix.txt) == 'LF 4 2' ]]
[[ $(check_eol input/blank-lines.txt) == 'CRLF 8 3' ]]
for f in mac mixed bare-cr noeol final-cr nul bom nonascii utf8 utf16le empty; do
    if check_eol "input/$f.txt" > evidence/policy-rejected.stdout; then
        printf 'unexpected acceptance: %s\n' "$f" >&2; exit 1
    else
        [[ $? -eq 4 ]]
    fi
done
printf 'valid=3 policy-rejected=11\n'
```

Expected inspection values (six numeric columns):

| Fixture | Bytes | CRLF | Lone LF | Bare CR | Disallowed bytes | Ends LF |
|---|---:|---:|---:|---:|---:|---:|
| dos | 6 | 2 | 0 | 0 | 0 | 1 |
| unix | 4 | 0 | 2 | 0 | 0 | 1 |
| mac | 4 | 0 | 0 | 2 | 0 | 0 |
| mixed | 5 | 1 | 1 | 0 | 0 | 1 |
| bare-cr | 4 | 0 | 1 | 1 | 0 | 1 |
| noeol | 4 | 1 | 0 | 0 | 0 | 0 |
| final-cr | 2 | 0 | 0 | 1 | 0 | 0 |
| nul | 5 | 1 | 0 | 0 | 1 | 1 |
| bom | 6 | 1 | 0 | 0 | 3 | 1 |
| nonascii | 3 | 1 | 0 | 0 | 1 | 1 |
| utf8 | 5 | 1 | 0 | 0 | 2 | 1 |
| utf16le | 8 | 0 | 1 | 1 | 5 | 0 |
| blank-lines | 8 | 3 | 0 | 0 | 0 | 1 |
| empty | 0 | 0 | 0 | 0 | 0 | 0 |

UTF-16LE's byte-pattern counts above deliberately do not represent decoded line endings. UTF-8 is not necessarily malformed; it is outside this ASCII project contract. Distinguish an unsupported format from corrupt input. Final line: `valid=3 policy-rejected=11`.

## 9. Integrated mini-project: source-preserving plain-text intake

**Scenario:** a team receives a known ASCII line-oriented synthetic report from Windows and Linux. Normalize to LF for downstream command-line processing without changing source bytes or dropping records. This is not an arbitrary document converter or CSV parser.

**Acceptance contract:** the scanner in §8 admits only uniform fully terminated ASCII; destination is a new regular file path in a trusted private output directory. Provide a separately authored expected LF artifact for each small exercise. Count LF terminators and verify byte-length reduction, strict output contract, byte-for-byte expected output, original checksum and status. Reject unsupported data, missing input, incorrect oracle, existing target and symlink. On a failure before publication, existing output remains untouched. File 37 will teach general publication and durability; this exercise uses only a simple same-directory rename, no crash or concurrent-writer guarantee.

```text
input/report.txt → strict preflight → fresh stage → LF output validation
        |                                  |            |
    raw SHA-256                      count/size      golden cmp
        |                                  |            |
        +---------------------------- verified ----------+
                                       |
                              new report.lf.txt + evidence
```

**RUN 09 — implement a bounded normalizer.**

```bash
normalize_lf() (
    set -o pipefail
    local src=$1 dest=$2 oracle=$3 info style bytes lines after outstyle outbytes outlines tmp
    # Fixed approved destination namespace, no overwrite; single-writer lab only.
    [[ "$dest" == output/* && "${dest#output/}" != */* && -n "${dest#output/}" ]] || exit 5
    [[ ! -e "$dest" && ! -L "$dest" ]] || exit 5
    info=$(check_eol "$src") || exit "$?"
    read -r style bytes lines <<< "$info" || exit 3
    [[ -f "$oracle" && ! -L "$oracle" ]] || exit 6
    tmp=$(mktemp output/.eol.XXXXXX) || exit 3
    trap 'rm -f -- "$tmp"' EXIT
    if [[ "$style" == CRLF ]]; then
        sed 's/\r$//' -- "$src" > "$tmp" || exit 7
    else
        cat -- "$src" > "$tmp" || exit 7
    fi
    after=$(check_eol "$tmp") || exit 8
    read -r outstyle outbytes outlines <<< "$after" || exit 8
    [[ "$outstyle" == LF ]] && (( outlines==lines )) || exit 8
    if [[ "$style" == CRLF ]]; then (( outbytes==bytes-lines )) || exit 8
    else (( outbytes==bytes )) || exit 8; fi
    cmp -s -- "$tmp" "$oracle" || exit 6
    [[ ! -e "$dest" && ! -L "$dest" ]] || exit 5
    mv -T -- "$tmp" "$dest" || exit 7
    printf 'style=%s input-bytes=%d output-bytes=%d lines=%d\n' "$style" "$bytes" "$outbytes" "$outlines"
)
normalize_lf input/report.txt output/report.lf.txt expected/report.txt
normalize_lf input/unix.txt output/already-lf.txt expected/basic-lf.txt
normalize_lf input/blank-lines.txt output/blank-lines.lf.txt expected/blank-lines.txt
cmp output/report.lf.txt expected/report.txt
```

Expected:

```text
style=CRLF input-bytes=13 output-bytes=11 lines=2
style=LF input-bytes=4 output-bytes=4 lines=2
style=CRLF input-bytes=8 output-bytes=5 lines=3
```

This small golden-oracle exercise is intentionally not a generic production system. The trusted caller supplies an independent oracle; deriving it using the same transformation would be circular. The scope guard is not a general sandbox against malicious paths. The EXIT trap deletes only the private stage, even when pre-publication validation fails; SIGKILL/power loss are not covered. Inputs are immutable during the run. No production replacement or rollback is claimed. Status 5 means destination policy failure, 6 oracle failure, 7 conversion or rename failure, 8 output validation failure; input preflight statuses propagate. The rename does not guarantee crash durability.

**RUN 10 — negative tests and integrity verification.**

```bash
expect_reject() {
    local want=$1; shift
    local got
    if "$@" > evidence/reject.stdout 2> evidence/reject.stderr; then
        printf '%s\n' 'Unexpected acceptance' >&2; return 1
    else got=$?; fi
    [[ "$got" == "$want" ]] || { printf 'expected %s got %s\n' "$want" "$got" >&2; return 1; }
}
for f in mac mixed bare-cr noeol final-cr nul bom nonascii utf8 utf16le empty; do
    expect_reject 4 normalize_lf "input/$f.txt" "output/reject-$f" expected/basic-lf.txt
    [[ ! -e "output/reject-$f" && ! -L "output/reject-$f" ]]
done
expect_reject 2 normalize_lf input/missing.txt output/reject-missing expected/basic-lf.txt
expect_reject 6 normalize_lf input/report.txt output/reject-oracle expected/basic-lf.txt
[[ ! -e output/reject-oracle ]]
expect_reject 5 normalize_lf input/report.txt output/report.lf.txt expected/report.txt
ln -s report.lf.txt output/reject-link
expect_reject 5 normalize_lf input/report.txt output/reject-link expected/report.txt
[[ -L output/reject-link ]]
cmp output/report.lf.txt expected/report.txt
# Verify the normalized copy is already LF and a rerun produces the same bytes.
normalize_lf output/report.lf.txt output/report-repeat.txt expected/report.txt
cmp output/report-repeat.txt output/report.lf.txt
staged=$(find output -maxdepth 1 -name '.eol.*' -print)
[[ -z "$staged" ]]
sha256sum -c evidence/input.sha256
printf 'rejection-tests=15; prior-output=unchanged; stage-cleanup=PASS\n'
```

Expected: `style=LF input-bytes=11 output-bytes=11 lines=2`, sixteen `OK` entries from SHA-256 verification and the final success summary. The rejection tests cover 11 invalid contract fixtures, missing input, incorrect oracle, output collision and destination symlink. No failure output is published. Re-run to a fresh output name; identical bytes demonstrate idempotent *normalization*, not that arbitrary writes or repeated jobs are idempotent.

**RUN 11 — demonstrate failure status despite plausible partial output.**

```bash
if (printf 'a\r\n'; exit 7) | sed 's/\r$//' > output/partial-demo.txt; then
    printf 'unexpected pipeline success\n' >&2; exit 1
else
    printf 'pipeline=%s stages=%s\n' "$?" "${PIPESTATUS[*]}"
fi
od -An -v -tx1 output/partial-demo.txt
```

Expected `pipeline=7 stages=7 0`, then `61 0a`. The output looks valid but is incomplete. Capture statuses immediately [S9]. Do not publish this intentionally partial demonstration artifact. Full failure handling is File 36. Keeping stages separate from final destinations prevents an incomplete stream from masquerading as the intended artifact.

## 10. Troubleshooting, safety and engineering trade-offs

| Symptom | Diagnose first | Safe next action |
|---|---|---|
| Script shows interpreter not found, yet interpreter exists | Inspect first bytes with `od`; check path, mode and mount | Normalize a separate verified copy only; preserve the original. |
| Text shows `^M` or strange cursor movement | Inspect bytes; distinguish display from data | Check encoding and intended record grammar before conversion. |
| `wc -l` unchanged | LF count may remain unchanged after CRLF normalization | Compare exact bytes and expected length reduction; verify logical records independently. |
| Native utility returns success but output absent | Read diagnostics; binary skip or wrong target | Check output existence/type and use supported error policy; never force binary conversion. |
| Output has `0d 0d 0a` | Naive expansion on already-CRLF input | Reject mixed/bare CR; restart from immutable source. |
| BOM unexpectedly changed | Check prefix and encoding policy | Use explicit documented BOM mode and separate golden output. |
| Partial output or nonzero status | Inspect stderr and stage statuses | Discard owned stage, retain raw source and prior output. |
| `command not found` | Check executable and version | Use authorized lab package or bounded documented fallback, mark native mastery pending. |
| Report hashes differ across platforms | Compare raw and normalized artifacts separately | Pin input format, tool version, encoding, newline policy; do not infer tampering from hash difference alone. |

**Tool choice:** dedicated converters are convenient for known plain-text files, while a narrow GNU sed fallback is suitable only after the preflight. A byte-level inspector is stronger for diagnosing exact boundaries but less efficient than a specialized streaming implementation. Format-aware parsers are needed when newline bytes carry structural or field semantics. Normalization can be streaming with bounded state in principle, yet the actual utility's memory use, line buffering and temporary-file behavior must be measured for large inputs (deferred to Files 35 and 38). Do not infer constant memory simply from use of pipes. Preserve original bytes; a conversion that discards CR cannot necessarily reconstruct a mixed-style original.

Use no force conversion, unrestricted recursive globs, in-place operations, unapproved installs, sensitive logs, real signed artifacts or primary-system changes. Never send unknown binary or control-rich files directly to a terminal. A local sandbox/VM/container does not imply authorization to access host data. WSL mounted filesystems and Windows-native utilities can differ in text-mode I/O, ownership and execution; the tested commands apply to the Linux reference runtime only.

## 11. Independent learning, exercises and assessment

### 11.1 Exercises (predict first; then reproduce with new fixtures)

1. Explain why `printf 'A\r\nB\r\n'` occupies six bytes. Write the expected LF bytes in hex without a tool, then verify in a fresh workspace.
2. Make a mixed input containing two CRLF and one lone LF. Predict `inspect_eol` columns and rejection status. Explain why a policy could intentionally accept this input but this project does not.
3. Create a fully terminated report containing a blank line and trailing spaces. Write an independent expected LF artifact. Verify both blank line and spaces survive, byte count changes exactly by the CRLF count, and raw SHA-256 remains identical.
4. Use two fixtures with different encodings and an identical visible letter. Explain why newline detection must follow encoding admission. Use byte inspection only; do not convert unknown data.
5. Independently demonstrate a native forward/reverse conversion and compare against your golden data, if the utilities are available. Record native version and status; if absent, repeat the restricted fallback and leave native mastery pending.
6. Add an oversized *simulated policy* case by lowering the limit in a separate copy of the scanner; do not fill disk. Explain the difference between a rejected input and an interrupted conversion. Show that existing output is unchanged after a failure.

### 11.2 Practice questions and answer key

| Question | Answer cue (read after attempting) |
|---|---|
| LF and CRLF bytes? | `0a` and `0d 0a`; ASCII/UTF-8, not universal code-unit lengths. |
| Why can two files show equal `wc -l` but different sizes? | Both have equal LF count but CRLF includes an extra CR. |
| Does `wc -l` count a final unterminated record? | No LF to count; record acceptance depends on format. |
| Is deleting every CR a valid general converter? | No, meaningful bare CR and structured data can be altered. |
| Why is a successful round trip insufficient on its own? | Two incorrect transforms can cancel; compare against an independent golden representation and declared contract. |
| Why avoid native default old-file mode? | It changes the input; use fresh separate output and explicit pairs. |
| Can native binary detection certify text? | No; heuristic skips and false classifications are possible. |
| Does `-e` merely change CRLF to LF? | No; where supported it can add a final terminator. |
| Why not normalize arbitrary CSV with sed? | Newline bytes may belong to quoted values; grammar and serialization policy matter. |
| Can a checksum certify semantic correctness? | Only byte equality against a trusted reference; validate meaning separately. |
| Is normalization encryption or compression? | No; normalization chooses a representation, with no confidentiality or general compression guarantee. |
| Why might direct Linux execution fail on a CRLF script? | The interpreter pathname may contain CR. Inspect bytes rather than blindly installing an interpreter. |

### 11.3 Mastery gate (proposed local rubric)

| Category | Points | Evidence |
|---|---:|---|
| Byte/encoding reasoning and calculations | 20 | Correct hex, LF counts, final terminator, size calculation. |
| Native converter knowledge and practical execution | 20 | Version-matched syntax, inspection and paired conversions, expected-output comparison. |
| Safe fallback and validation | 25 | Independently written golden fixture, correct strict preflight and exact output. |
| Negative tests and troubleshooting | 20 | Detect bare CR, mixed, unsupported encoding, incomplete, collision and partial failure. |
| Documentation and security | 15 | Original integrity, evidence, resources and privacy boundaries. |

Suggested threshold 80/100 with every applicable safety/correctness gate passed, and live execution of both native tools for full lesson mastery. Missing tools are pending, not automatic pass or zero-penalty completion. A failed integrity check, unauthorized write, silent data loss or accepted unsupported input is a veto. Assess with an unseen fixture and manuals only during the independent phase. Record actual observations, not authoring results. Revise weak topics and repeat independently. Lab 05 and File 26 reuse the format-boundary lesson; subsequent reliable pipeline and ML dataset profiling work reuses raw-versus-normalized integrity evidence.

## 12. Evidence record template

| Field | Learner entry |
|---|---|
| Date, environment, shell, versions, locale | Pending |
| Authorization, private path and resource budget | Pending |
| Input contract, encoding, final newline and BOM policy | Pending |
| Raw byte length, newline counts, SHA-256 | Pending |
| Command and expected output derived independently | Pending |
| Actual stdout, stderr, exit status | Pending |
| Output byte length, newline counts, SHA-256, cmp | Pending |
| Negative test results and prior-output integrity | Pending |
| Native tool availability, untested options, limitations | Pending |
| Cleanup and remediation | Pending |

Do not record personal paths, real tokens, sensitive data or full machine environment dumps. Clearly distinguish actual execution, documented behavior, theoretical calculations, illustrative output, simulated scenarios and pending practice. This author's checks are not evidence of learner mastery.

## 13. Technical source register and cross-checks

Sources retrieved on 2026-12-05 (documentation access, not necessarily the runtime version). Exact source revision and options should be checked locally before execution. The explanations use original worked examples and summaries, not reproduced manual passages.

| ID | Source | Verification scope |
|---|---|---|
| S1 | [dos2unix upstream manual](https://dos2unix.sourceforge.io/dos2unix/man1/dos2unix.htm) | Upstream 7.5.7: modes, options, line types, BOM/UTF-16, skip and status behavior. |
| S2 | [Debian trixie dos2unix manual](https://manpages.debian.org/trixie/dos2unix/dos2unix.1.en.html) | Distribution documentation corroborates paired mode, inspection, defaults and binary safety. |
| S3 | [sed(1), Linux manual](https://man7.org/linux/man-pages/man1/sed.1.html) | Substitution and stream editor usage; local GNU sed 4.9 verifies CR and end-anchor examples. |
| S4 | [execve(2), Linux manual](https://man7.org/linux/man-pages/man2/execve.2.html) | Interpreter-script behavior; local synthetic direct-execution experiment demonstrates CRLF symptom. |
| S5 | [wc(1), Linux manual](https://man7.org/linux/man-pages/man1/wc.1.html) | LF/byte counting; corroborated with fixture observations. |
| S6 | [Git gitattributes documentation](https://git-scm.com/docs/gitattributes) | Text/eol policy preview; no repository modifications or live Git test. |
| S7 | [RFC 4180](https://www.rfc-editor.org/rfc/rfc4180) | Informational CSV convention, quoted fields and record separators; full CSV work deferred. |
| S8 | [GNU sed manual](https://www.gnu.org/software/sed/manual/sed.html) | Search extract corroborates GNU control-character escapes; local execution confirms examples. |
| S9 | [Bash(1), Linux manual](https://man7.org/linux/man-pages/man1/bash.1.html) | Shell grammar and status behavior; bounded local checks. |
| S10 | [od(1), Linux manual](https://man7.org/linux/man-pages/man1/od.1.html) | Byte-unit inspection and duplicate-line suppression. |

Direct GNU sed escape and GNU Bash pipeline chapter retrieval failed; do not count those direct retrieval attempts as retrieved sources. Local GNU sed and Bash behavior is execution-tested below. The two native manuals corroborate major options, but no live native utility or exhaustive version/cross-platform testing occurred. Full Unicode, legacy Mac conversion and BOM cases in the native exercise remain pending. The exact upstream tree revision and actual upstream policies are not supplied. No claim of exhaustive multi-source proof of every technical detail is made.

## 14. Authoring execution evidence and review

**Reference runtime:** Debian GNU/Linux 13 (trixie), Bash 5.2.37, GNU sed 4.9, GNU Coreutils 9.7, mawk 1.3.4 20250131. `dos2unix` and `unix2dos` were absent. All 11 RUN blocks were extracted from the Markdown itself, concatenated in order and executed in a fresh private temporary directory as `nobody` with a restricted PATH, C locale, no startup profiles and a 10-second suite timeout. No network, package installation, system configuration change or personal data was used in execution. Both native blocks passed Bash syntax checking only (`bash -n`); neither native conversion was executed.

| Block | Result | Observed evidence |
|---|---|---|
| 01 | PASS | 16 original fixtures, private workspace and manifest. |
| 02 | PASS | Byte and LF counts matched the six illustrative cases. |
| 03 | PASS | Both conversion byte sequences matched independent golden files. |
| 04 | PASS | Intentional unsafe transforms produced the predicted erroneous bytes. |
| 05 | PASS | UTF-8, UTF-8 BOM and UTF-16LE prefix bytes matched. |
| 06 | PASS | Direct CRLF script returned 127; diagnostic reported required file not found. LF copy printed exactly `hello` followed by LF. |
| 07 | PASS | Scanner and preflight definitions loaded. |
| 08 | PASS | Three valid and eleven rejected contract cases; all 14 numeric rows matched independent oracle. |
| 09 | PASS | Three positive project outputs; sizes 13→11, 4→4 and 8→5 bytes; LF counts 2, 2, 3. |
| 10 | PASS | Fifteen rejection cases; collision target and symlink unchanged; repeat bytes equal, no leftover stage; all 16 input hashes match. |
| 11 | PASS | Pipeline status 7, per-stage statuses 7 and 0; two partial bytes `61 0a`. |
| Native 01–02 | PENDING | Bash syntax accepted; required converters missing. |

**Independent verification:** a separate Python authoring harness built expected raw bytes for all 16 source fixtures, recalculated SHA-256, derived scanner counts using byte-pattern counting rather than the AWK state machine, checked all 11 resulting regular output files against independent byte constants, checked exact output directory membership and the retained destination symlink, and verified script stdout and pipeline status. This harness is author-side verification, not a Python prerequisite for the learner. All 16 fixture-byte/hash comparisons, 14 scanner cases and 11 output-byte comparisons passed. These categories overlap with the block tests and must not be added into a fictitious count of unique independent tests.

**Calculation and correction review:** corrected the initial blank-line fixture expectation from 9→6 to 8→5 bytes (3+2+3 input bytes, 2+1+2 output bytes); retained three terminators. Independently checked the 6→4 and 13→11 examples and the million-record arithmetic: 122,000,000→121,000,000 bytes, 1,000,000/1,048,576≈0.953674 MiB and 100/122≈0.819672%. Removed a redundant expected-file write and added the GNU sed option terminator to the project source operand. Reran the complete available suite after the corrections; exit 0, no unexpected stderr. No full native utility, cross-platform, production dataset, concurrency, interruption, storage durability, or performance benchmark was executed.


## 15. Mandatory quality assurance and freeze

The attached prompt provides 76 module-level criteria. Each is accounted for below; only the current lesson's applicable scope is assessed. `Reused` and `Out of scope` do not mean those topics or files have independently passed. `Addressed` means teaching guidance is present; `Bounded pass` refers only to the executed fixtures; `Conditional` blocks unconditional approval.

| # | Original criterion | Scoped status | Evidence / limitation |
|---:|---|---|---|
| 1 | Instruction compliance | Conditional | Lesson-specific adaptation; native tools and exact reference pending. |
| 2 | Curriculum alignment | Conditional | §1 structural alignment; upstream lesson bodies not independently supplied. |
| 3 | Project tree coverage | Pass (structural) | Exact 59-file subtree comparison across three available sources; one requested file generated. |
| 4 | Topic completeness | Conditional | §§2–11 cover File 25; native practical cases still pending. |
| 5 | Technical accuracy | Conditional | §§2–10 and execution evidence; native documentation only. |
| 6 | Source verification | Conditional | §13 targeted authoritative corroboration; exhaustive cross-source checks incomplete. |
| 7 | Learning sequence | Addressed | §1 progressive learning and §11 independent transfer. |
| 8 | Beginner accessibility | Addressed | §§2–5 plain-language examples and explicit byte notation. |
| 9 | Technical depth | Addressed | §§3–9 mechanisms, counterexamples, contract, project. |
| 10 | Text and binary data accuracy | Bounded pass | §§2,5,7,8; explicit text-vs-binary contract and byte oracle. |
| 11 | Character encoding accuracy | Conditional | §7 separates encodings; no comprehensive Unicode validation. |
| 12 | Data-volume calculation accuracy | Bounded pass | §3 calculations and §14 independent fixture arithmetic. |
| 13 | Large-file inspection | Reused | §5 bounded byte previews; File 03 owns full head/tail coverage. |
| 14 | Grep accuracy | Out of scope | Owned by another numbered lesson or scheduled module deliverable; no claim of verification here. |
| 15 | Regular expression accuracy | Reused / tested | GNU sed end anchor and CR escape verified in §5; full regex topic belongs to File 06. |
| 16 | Shell quoting accuracy | Bounded pass | Quoted approved paths and explicit option terminators; §§4,8,9. |
| 17 | Ripgrep accuracy | Out of scope | Owned by another numbered lesson or scheduled module deliverable; no claim of verification here. |
| 18 | Field-extraction accuracy | Out of scope | Owned by another numbered lesson or scheduled module deliverable; no claim of verification here. |
| 19 | Dataset combination accuracy | Out of scope | Owned by another numbered lesson or scheduled module deliverable; no claim of verification here. |
| 20 | Sorting accuracy | Out of scope | Owned by another numbered lesson or scheduled module deliverable; no claim of verification here. |
| 21 | Locale-dependent behavior | Conditional | C locale pinned; other locales/platforms not execution-tested. |
| 22 | Deduplication accuracy | Out of scope | Owned by another numbered lesson or scheduled module deliverable; no claim of verification here. |
| 23 | Character transformation | Bounded pass | §5 CR deletion counterexample and controlled transformations. |
| 24 | Sed accuracy | Bounded pass | GNU sed 4.9 verified on specified fixtures only. |
| 25 | Safe file editing | Bounded pass | §§4,9 separate outputs and collision tests; native modes pending. |
| 26 | AWK processing accuracy | Reused / tested | §8 uses existing AWK concepts for scanner; no full AWK reteaching. |
| 27 | AWK transformation accuracy | Reused / tested | §8 counts and formatting verified for bounded ASCII fixtures. |
| 28 | Aggregation accuracy | Out of scope | Owned by another numbered lesson or scheduled module deliverable; no claim of verification here. |
| 29 | Bulk-processing accuracy | Out of scope | Owned by another numbered lesson or scheduled module deliverable; no claim of verification here. |
| 30 | Filename-handling safety | Reused | §6 filename caution; no bulk conversion performed. |
| 31 | Stream splitting and formatting | Reused | Fixed known names only; §§4,6 reuse NUL-safe inventory principles. |
| 32 | Binary inspection accuracy | Bounded pass | od byte-level inspection §§5,7,8; other binary tools owned by File 22. |
| 33 | Encoding-conversion accuracy | Reused | §7 encoding admission; iconv belongs to File 23. |
| 34 | Base64 accuracy | Reused | §11 representation vs encryption; File 24 owns Base64. |
| 35 | Line-ending normalization | Conditional | Core lesson: fallback verified; both native converters pending. |
| 36 | CSV and TSV accuracy | Reused | §7 CSV quoting caution; File 26 owns parser grammar. |
| 37 | Structured CSV parsing | Reused | §7 CSV quoting caution; File 26 owns parser grammar. |
| 38 | JSON format accuracy | Out of scope | Owned by another numbered lesson or scheduled module deliverable; no claim of verification here. |
| 39 | Jq processing accuracy | Out of scope | Owned by another numbered lesson or scheduled module deliverable; no claim of verification here. |
| 40 | JSONL processing accuracy | Out of scope | Owned by another numbered lesson or scheduled module deliverable; no claim of verification here. |
| 41 | YAML processing accuracy | Out of scope | Owned by another numbered lesson or scheduled module deliverable; no claim of verification here. |
| 42 | Yq implementation compatibility | Out of scope | Owned by another numbered lesson or scheduled module deliverable; no claim of verification here. |
| 43 | Compressed-stream processing | Out of scope | Owned by another numbered lesson or scheduled module deliverable; no claim of verification here. |
| 44 | Log-processing accuracy | Reused | §10 source preservation and diagnostic relevance; File 33 owns log processing. |
| 45 | Data-validation accuracy | Bounded pass | §8 strict local contract; empty, mixed, bad byte cases rejected. |
| 46 | Data-transformation correctness | Bounded pass | §9 golden byte and record comparisons. |
| 47 | Streaming and memory behavior | Addressed | §§3,8,10 bounded state and overhead; no large-scale benchmark. |
| 48 | Pipeline failure handling | Bounded pass | §9 explicit pipeline failure despite partial output; full topic File 36. |
| 49 | Safe output publication | Bounded pass | §9 private stage and collision tests; full publication File 37. |
| 50 | Idempotency and reproducibility | Bounded pass | §9 LF rerun equal bytes; no general idempotency guarantee. |
| 51 | Large-data processing | Addressed | §4 budget; external sort/scale owned by File 38. |
| 52 | Data provenance accuracy | Reused | §12 evidence fields; full provenance File 39. |
| 53 | Data-integrity verification | Bounded pass | §9 source SHA-256 and independent output bytes. |
| 54 | ETL project accuracy | Out of scope | Owned by another numbered lesson or scheduled module deliverable; no claim of verification here. |
| 55 | ML dataset profiling | Out of scope | Owned by another numbered lesson or scheduled module deliverable; no claim of verification here. |
| 56 | AI inference log-analysis project | Out of scope | Owned by another numbered lesson or scheduled module deliverable; no claim of verification here. |
| 57 | Command and pipeline verification | Conditional | 11 runnable blocks passed; two optional native blocks syntax-checked only. |
| 58 | Platform compatibility | Conditional | Linux GNU versions tested; Windows, WSL, other sed/converter versions not tested. |
| 59 | Troubleshooting methodology | Addressed | §10 symptom/diagnosis/action, no unsafe workaround. |
| 60 | Evidence integrity | Addressed | §§6,12–14 documented, observed, illustrative and pending distinguished. |
| 61 | Practical applicability | Addressed | §§5–11 progressive practice and mini-project. |
| 62 | Practical safety and accessibility | Addressed | §4 private bounded non-root workspace; native alternative and stop conditions. |
| 63 | Data protection | Bounded pass | §9 original hashes, no overwrite, staged cleanup, rejection checks. |
| 64 | Security and privacy | Addressed | §§4,7,10,12 synthetic non-sensitive data only. |
| 65 | Redaction correctness | Out of scope | Owned by another numbered lesson or scheduled module deliverable; no claim of verification here. |
| 66 | Resource and cost awareness | Addressed | §§3,4,8,10 arithmetic, limits and no unnecessary spending. |
| 67 | Laboratory coverage | Reused | §11 links downstream labs; no independent generation of module lab files. |
| 68 | Practical project coverage | Addressed | §9 local lesson mini-project; original module projects remain separately scheduled. |
| 69 | Supporting document coverage | Reused | §12 learning evidence; supporting files separately scheduled. |
| 70 | Prerequisite management | Conditional | §1 entry checks and downstream boundaries; exact upstream policy unresolved. |
| 71 | Scope management | Addressed | §1 and §§7–10 explicit topic ownership. |
| 72 | Learning outcomes | Addressed | §1.2 outcomes and §11 mastery gate. |
| 73 | Assessment coverage | Addressed | §11 independent practice, questions and assessment; learner results pending. |
| 74 | Industry relevance | Addressed | §2.1, §7, §9, §10 practical engineering application. |
| 75 | Structural consistency | Pass (structural) | Original path and numbering preserved; no other file changed. |
| 76 | Objective fulfillment | Conditional | Reviewed candidate only; native tools, exact upstream reference and freeze verification pending. |


### Finalization and change control

The lesson is a reviewed candidate, not an approved frozen file. Unconditional freeze approval is withheld pending native `dos2unix` and `unix2dos` execution, missing exact upstream reference, exhaustive applicable platform/version review and the prior outstanding freeze requirements. Do not mark missing execution or learner assessment as complete. The strict ASCII input policy, proposed resource budget, synthetic fixture names, mini-project and scoring rubric are authored teaching decisions, not changes to the authoritative module tree. Reconcile original upstream policy documents when available. Only authorized versioned changes with re-review should follow; no previous file has been modified.

**Next scheduled file, subject to outstanding freeze requirements:** File 26/59 — `SC08-Structured-Data-CSV-TSV-JSON-JSONL-and-YAML/26-csv-tsv-delimiters-headers-and-quoted-field-pitfalls.md`.
