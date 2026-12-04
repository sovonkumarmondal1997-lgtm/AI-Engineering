# 02 — `wc`: Line, Word, Byte Counts, and Data Volume

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `03-Linux-Text-and-Data-Processing/`  
**Subcategory:** `SC01-Text-Data-Fundamentals-and-File-Inspection/`  
**Level:** Foundation → intermediate operational reasoning  
**Suggested study time:** 2–3 hours including independent practice; progress by mastery, not time.

## 1. Purpose and learning outcomes

An engineer receiving a dataset must answer several different questions: How much data arrived? How many newline separators exist? How many valid business records were delivered? Is the input complete enough to process? The `wc` utility (word count) provides useful low-level measurements, but it cannot answer all these questions by itself.

This lesson teaches you to select and interpret the right measurement, predict command results, reconcile counts, estimate storage and recognize when a format-aware parser is needed. These skills are prerequisites for reliable dataset intake, log analysis, ETL, and later AI engineering workflows.

After completing this file, you should be able to:

- Explain how `wc` counts newline characters, words, bytes, characters and maximum display widths.
- Choose `-l`, `-w`, `-c`, `-m`, and GNU `-L`, interpret the output order, and distinguish file operands from stdin.
- Explain the effects of empty input, missing final LF, CRLF, multibyte text, invalid encodings and locale.
- Reconcile multiple-file counts and recognize incomplete results after errors.
- Convert between decimal and binary data-size units, calculate dataset volume and document assumptions.
- Distinguish physical measurements from logical parsed records and model tokens.
- Independently verify a synthetic intake report using byte inspection, hand calculation, declared format semantics and exit statuses.

### 1.1 Prerequisites and diagnostic

| Reference | Reuse here | Check before proceeding |
|---|---|---|
| [01 — Text, binary files, encodings and locale](01-text-binary-files-newlines-encodings-and-locale.md) | Bytes, UTF-8, LF/CRLF, locale and records | How many bytes and Unicode code points are in `41 c3 a9 0a` under UTF-8? |
| Stage 0 `02-Number-Systems-and-Digital-Data-Representation/` | Decimal, binary and hexadecimal units | Convert 1024 bytes into KiB. |
| Stage 0 `06-Storage-Devices-and-Data-Persistence/`, `10-Filesystems-Files-and-Data-Formats/` | File length versus allocation; logical format | Explain why a compressed artifact can occupy fewer bytes than its decoded contents. |
| Stage 1 `00-Stage-1-Overview/` | Private workspace, evidence, mastery gate | Identify your authorized non-root Linux environment. |
| Stage 1 `01-Linux-Fundamentals-and-Command-Line/` | Quoting, stdin, stdout, stderr, pipes, redirection and exit status | Explain the difference between `< file` and `> file`. |
| Stage 1 `02-Linux-Filesystem-and-System-Administration/` | File types, permissions, capacity and hashes | Explain why a file's SHA-256 digest is not its record count. |

First diagnostic: 4 bytes, 3 Unicode code points (`A`, `é`, LF). Second: 1 KiB. If the other checks are unclear, revisit the corresponding upstream lesson. These are prerequisites, not claims that you have already mastered them. No Python, statistics, SQL, paid service or GPU is required.

## 2. Counting is a measurement, not an interpretation of meaning

Imagine a tiny text file containing `one two`, LF, then `three` without a final LF. The underlying bytes are:

```text
Offset:   0  1  2  3  4  5  6  7  8  9 10 11 12
Hex:     6f 6e 65 20 74 77 6f 0a 74 68 72 65 65
Text:     o  n  e SP  t  w  o LF  t  h  r  e  e
```

There are 13 bytes, 13 characters in ASCII, three whitespace-delimited words, one LF, and two apparent text rows if the application accepts an unterminated final row. These are distinct quantities.

| Quantity | What is actually measured | Typical use |
|---|---|---|
| Newline count | LF characters (for the ASCII-compatible input contract used here) | Physical line separators, rough log volume |
| Word count | Runs of non-whitespace characters | Simple text summaries, not linguistic segmentation |
| Character count | Characters interpreted under the selected locale | Valid multibyte text inspection |
| Byte count | Input length in bytes | Artifact and stream volume |
| Maximum display width | GNU `wc -L` estimated display columns for longest line | Terminal formatting and unusually wide text |
| Logical record count | Units defined by a format and application contract | Transaction rows, dataset examples, inference events |

A logical record can span multiple physical lines, and one line can contain several fields. A word need not be a dictionary word. `wc` neither recognizes CSV quoting nor validates JSON, class labels, request identifiers, or machine learning tokenization.

## 3. Command syntax and selection

General GNU syntax:

```text
wc [OPTION]... [FILE]...
```

With no file operand (or with the operand `-`), `wc` reads standard input. With ordinary file operands it reads those inputs and normally prints a row per file. GNU output with multiple files ordinarily includes a total row. With no count-selection option, GNU prints newline, word and byte counts.

| GNU short | GNU long | Meaning | Portability |
|---|---|---|---|
| `-l` | `--lines` | Count newlines | POSIX short option |
| `-w` | `--words` | Count words | POSIX short option |
| `-c` | `--bytes` | Count bytes | POSIX short option |
| `-m` | `--chars` | Count characters | POSIX short option |
| `-L` | `--max-line-length` | Longest display width | GNU semantics; not POSIX |

GNU prints selected fields in the fixed order **newline, word, character, byte, maximum display width**, regardless of option order. Whitespace padding can vary. `-c` and `-m` may be combined in GNU `wc`; portable POSIX syntax treats them as alternatives. Long options and `--total=WHEN` (available in newer GNU versions) must be checked against local `wc --help`. This lesson does not depend on `--total`.

```text
Read one metric?  wc -c < file       -> scalar byte count, no filename
Read multiple?    wc -l -w -c file   -> counts followed by filename
Read a stream?    producer | wc -l   -> count of LFs reaching wc
```

The last case is not proof that the producer completed successfully. A downstream command can receive a valid prefix and return success. Reuse Bash `pipefail` from module 01; lesson 36 expands failure handling.

## 4. Laboratory admission and shared fixtures

All guided examples below use a **fresh, ordinary-user Bash session** in an approved writable parent. They are intended for GNU/Linux (Ubuntu or another compatible distro, guest-native WSL 2 filesystem, or isolated non-root container). Do not execute as root. Confirm the workspace is private and not shared with untrusted writers. Use synthetic data only, no production logs or personal files. The small fixtures total far below 1 MiB; keep additional independent inputs under 1 MiB and a scratch budget of 100 MiB. No recursion, privileged operations, decompression or network access is required. Never count unbounded device streams or unknown FIFOs. Stop long-running work with Ctrl-C; if required use a locally approved timeout as a duration limit, not as a complete resource sandbox.

Commands marked `bash` below are **guided blocks**, intended to run sequentially in the same session. Stop on an unexpected nonzero status or output mismatch. Displayed outputs are illustrative expected results (spacing may differ), not evidence that you have executed them. `printf` is the Bash built-in; fixed octal escapes produce repeatable bytes without depending on your editor. Only the setup block creates input fixtures. All later counts and inspections are observational; the private digest record is created during setup. No real source file is edited. Do not rerun setup inside the existing lab; start again in an approved parent.

### Guided block 1 — create and admit the workspace

```bash
if [ "$(id -u)" -eq 0 ]; then printf '%s\n' 'Non-root lab required' >&2; exit 1; fi
umask 077
command -v wc >/dev/null && command -v sha256sum >/dev/null && command -v od >/dev/null || exit 1
wc --version
locale -a
pwd -P
df -h .
df -i .
lab=$(mktemp -d ./linux-wc-lab.XXXXXX) || exit 1
cd -- "$lab" || exit 1
mkdir input evidence || exit 1
export LC_ALL=C
unset POSIXLY_CORRECT
set -o pipefail
printf 'one two\nthree' > input/count.txt || exit 1
printf 'one two\nthree\n' > input/final-lf.txt || exit 1
printf '' > input/empty.txt || exit 1
printf '\n\n' > input/blank.txt || exit 1
printf 'a\r\nb\r\n' > input/crlf.txt || exit 1
printf 'A\303\251\n' > input/utf8.txt || exit 1
printf 'a\377b\n' > input/invalid.txt || exit 1
printf 'a\tb\n12345\n' > input/width.txt || exit 1
printf 'a\302\240b\n' > input/nbsp.txt || exit 1
printf 'a,b\n1,2\n3,4\n' > input/simple.csv || exit 1
printf 'id,note\r\n1,"hello\r\nworld"\r\n2,ok\r\n' > input/multiline.csv || exit 1
printf '{"id":1}\n{"id":2}' > input/events.jsonl || exit 1
printf 'aa' > 'input/two words.txt' || exit 1
printf 'bb\n' > 'input/-dash.txt' || exit 1
sha256sum input/* > evidence/input.sha256 || exit 1
```

Record GNU version, Bash version (`printf '%s\n' "$BASH_VERSION"`), locale list and approved workspace. `df` output is environment-specific, not a fixed expected value. Ensure capacity and inode availability before creating the fixtures. `umask 077` restricts default permissions. `mktemp -d` creates a unique directory; the known glob in the checksum command expands only within this controlled fixture directory, where names are not attacker-controlled. Quoting protects names containing spaces, and the `input/` prefix prevents a dash-leading basename from becoming an option. The checksums support later input-preservation verification; they are not proof of semantic correctness.

If GNU `wc` is unavailable, use the documented POSIX subset in a compatible authorized environment, or trace the supplied examples on paper. GNU-specific width and Unicode behavior must remain pending until tested with a suitable implementation. Do not install software on a primary system merely for this lesson.

## 5. Newline counts: `wc -l`

A LF (`0a` in ASCII/UTF-8) is one newline. `wc -l` counts these delimiters; it does not count a trailing nonempty segment without LF. POSIX text-line terminology includes the ending newline, so a trailing incomplete line is not a complete newline-terminated line.

### Guided block 2 — first prediction and edge cases

```bash
od -An -tx1 input/count.txt
wc -l < input/count.txt
wc -l < input/final-lf.txt
wc -l < input/empty.txt
wc -l < input/blank.txt
wc -l < input/crlf.txt
```

Expected:

```text
6f 6e 65 20 74 77 6f 0a 74 68 72 65 65
1
2
0
2
2
```

| Fixture | Bytes | LF count | Logical interpretation |
|---|---:|---:|---|
| `count.txt` | 13 | 1 | 2 rows if incomplete final row permitted |
| `final-lf.txt` | 14 | 2 | 2 terminated rows |
| `empty.txt` | 0 | 0 | No rows; validity depends on contract |
| `blank.txt` | 2 | 2 | 2 empty lines; may be invalid records |
| `crlf.txt` | 6 | 2 | 2 rows under CRLF contract |

If the declared simple line format accepts an unterminated final row, and the input is valid ASCII/UTF-8 with LF record separators and no multiline records, a candidate row count is:

```text
rows = LF count + 1 if file is nonempty and does not end in LF
rows = LF count     otherwise
```

This includes blank rows; excluding them requires an explicit policy. Do not use this equation for arbitrary CSV, JSON arrays, binary data or encodings with different byte representations. If a final LF is mandatory, reject the unterminated file instead of adding one silently. The next lesson introduces bounded end-of-file inspection; lesson 34 formalizes validation.

## 6. Word count: `wc -w`

GNU `wc` counts runs of non-whitespace characters separated by whitespace or input boundaries. The conceptual algorithm is a small state machine: start outside a word, enter a word and increment when the first non-whitespace character arrives, stay inside while non-whitespace continues, leave on whitespace. A word can contain punctuation, digits or an entire identifier. Consecutive separators do not create extra words.

```text
one  two\tthree\n
 ^    ^   ^           three word starts
```

### Guided block 3 — whitespace and punctuation

```bash
wc -w < input/count.txt
printf '  alpha\t beta\n\n gamma  \n' | wc -w
printf 'hello,world x-y 123\n' | wc -w
wc -w < input/blank.txt
wc -w < input/empty.txt
```

Expected: `3`, `3`, `3`, `0`, `0`, each on its own line. `hello,world` is one word here, not two, because the comma is not a whitespace boundary. A sentence in a language that does not place whitespace between all words may count very differently from a human linguistic analysis. LLM tokenizers segment according to model-specific vocabulary and encoding rules; `wc -w` cannot provide token counts or accurate API billing estimates. It is useful for simple whitespace statistics only.

### 6.1 Locale and whitespace policy

`LC_ALL` overrides other locale settings, and `LC_CTYPE` controls character interpretation and classification when it is not overridden. GNU also recognizes some Unicode nonbreaking-space-like characters as whitespace independently of the locale's classification when `POSIXLY_CORRECT` is unset. Do not assume that the C locale necessarily disables every GNU-specific whitespace rule. This policy is implementation-specific, so do not assume that every whitespace definition equals a Unicode property or a language tokenizer.

Choose an installed UTF-8 locale, e.g. `C.utf8` or `C.UTF-8`, only after checking `locale -a`. If none is present, skip guided blocks 5–6 until a compatible environment is available. The setup intentionally uses C for reproducible ASCII examples; it does not establish a universal byte-only whitespace policy.

## 7. Byte count: `wc -c`

`-c` measures bytes, including spaces, control characters, newlines, CR, NUL and multibyte text. It is the natural measure for ordinary file content length or stream volume. It does not decode the content or prove that it is valid text. For an unchanged regular file, its logical byte length should agree with the count; allocated disk space can differ because of block allocation, sparse regions, compression or filesystem metadata. For an input stream, the result describes what reached `wc`, not necessarily the original data source.

### Guided block 4 — bytes and combined metrics

```bash
wc -c < input/count.txt
wc -c < input/final-lf.txt
wc -c < input/crlf.txt
wc -c < input/empty.txt
wc -l -w -c < input/count.txt
wc -c -w -l < input/count.txt
```

Expected:

```text
13
14
6
0
1 3 13
1 3 13
```

Spaces may align differently. Trace `one two\nthree`: 3 + 1 + 3 + 1 + 5 = 13 bytes. Adding LF adds one byte and one newline but no word. CRLF uses two bytes per terminator yet only one LF per terminator. In this particular CRLF fixture, `a` + CR + LF + `b` + CR + LF = 6 bytes.

GNU can optimize byte-only counting for suitable seekable files (e.g. by using file information or seeking), while stream byte counts require observing the stream. Do not infer universal I/O cost from one command or assume it is a content-integrity check. A sparse file may have a large logical length but low allocated disk usage. A changing file can produce inconsistent observations; use immutable inputs or a consistent snapshot.

## 8. Character count: `wc -m`

In a compatible UTF-8 locale, counting characters of valid UTF-8 text distinguishes multibyte code points from bytes. It is not grapheme-cluster counting, terminal width calculation, normalization or encoding validation. A UTF-8 `é` encoded as U+00E9 uses two bytes; a decomposed `e` plus combining acute uses two code points and three bytes, often perceived as one displayed letter. See lesson 01 for the underlying representation.

### Guided block 5 — compare UTF-8 and C locale

Set the variable to an exact installed UTF-8 locale before running this block. It uses `C.utf8` as a typical Linux example; replace the assignment if your installed name differs. The `locale charmap` check guards against an incorrect encoding configuration. If the check fails, stop and use the paper alternative.

```bash
utf8_locale=C.utf8
[ "$(LC_ALL="$utf8_locale" locale charmap)" = UTF-8 ] || { printf '%s\n' 'Installed UTF-8 locale required' >&2; exit 1; }
od -An -tx1 input/utf8.txt
LC_ALL=C wc -l -w -m -c < input/utf8.txt
LC_ALL="$utf8_locale" wc -l -w -m -c < input/utf8.txt
printf 'e\314\201\n' | LC_ALL="$utf8_locale" wc -m -c
LC_ALL="$utf8_locale" wc -m -c < input/invalid.txt
```

Illustrative expected GNU/Linux results:

```text
41 c3 a9 0a
1 1 4 4
1 1 3 4
3 4
3 4
```

The C locale treats these bytes individually for GNU counting; the UTF-8 locale interprets `A`, `é`, LF as three characters. Decomposed `e` + combining acute + LF also has three code points and four bytes. The invalid fixture `61 ff 62 0a` has four bytes but GNU `wc -m` in this UTF-8 locale skips the invalid byte when counting characters; the command may return success. **A successful `wc -m` is not a UTF-8 validation gate.** Do not interpret its output as a validated number of characters in malformed input. Lesson 23 covers strict conversion/validation, and lesson 34 covers rejection rules.

### Guided block 6 — test whitespace classification without changing global locale

```bash
LC_ALL=C wc -w < input/nbsp.txt
LC_ALL="$utf8_locale" wc -w < input/nbsp.txt
LC_ALL="$utf8_locale" POSIXLY_CORRECT=1 wc -w < input/nbsp.txt
```

The fixture contains `a`, U+00A0 NO-BREAK SPACE (UTF-8 bytes `c2 a0`), `b`, LF. In the reference GNU Coreutils 9.7 Linux environment, the expected results for these three invocations are `2`, `2`, `1`. Other versions and locale implementations can differ, especially in C-locale handling of multibyte whitespace and the classification used when `POSIXLY_CORRECT` is set. Do not treat these counts as universal across systems. The temporary environment assignments affect each command, not the exported `LC_ALL=C` used for subsequent examples. Record the actual result and environment instead of forcing a match through file edits. If no UTF-8 locale exists, explain all three interpretations using the documented policies and mark live verification pending.

## 9. Maximum line length: GNU `wc -L`

GNU `-L` measures the maximum display width, not the maximum number of bytes or necessarily the maximum number of Unicode code points. It accounts for character display widths and treats tabs as advancing to the next eight-column tab stop. Some control characters have special behavior; do not use this as a universal rendered terminal measurement. Widths for complex emoji sequences and combining characters may not match actual terminal rendering. Other implementations can assign different semantics to `-L` or omit it entirely.

### Guided block 7 — tab expansion and maximum versus total

```bash
od -An -tx1 input/width.txt
LC_ALL=C wc -L < input/width.txt
LC_ALL=C wc -l -c -L < input/width.txt
LC_ALL=C wc -L input/width.txt input/count.txt
```

Expected (ignoring padding):

```text
61 09 62 0a 31 32 33 34 35 0a
9
2 10 9
9 input/width.txt
7 input/count.txt
9 total
```

Trace the first row: `a` occupies one column; the tab advances from column position 1 to 8 (zero-based position); `b` advances to 9. The second row `12345` has width 5. Maximum is 9, not 9 + 5. The first line of `count.txt` has width 7, so the multi-file total width is the maximum of 9 and 7, not their sum. For a data contract requiring maximum field length or maximum byte length, use the appropriate parser and measurement; display width is not a substitute.

## 10. Files, stdin and multiple-file semantics

The shell interprets quotes, redirections and pipes before invoking a utility. With `wc -c input/count.txt`, `wc` opens the named file and includes its filename in output. With `wc -c < input/count.txt`, Bash opens the file as stdin; the utility prints the count without a file label. With `wc -c -`, the explicit `-` operand denotes stdin and may be labeled `-` in GNU output.

### Guided block 8 — compare interfaces and handle names safely

```bash
wc -c input/count.txt
wc -c < input/count.txt
printf 'abc\n' | wc -c
wc -c - < input/count.txt
wc -l -w -c input/count.txt input/final-lf.txt
wc -c -- 'input/two words.txt' 'input/-dash.txt'
```

Expected (ignoring padding):

```text
13 input/count.txt
13
4
13 -
1 3 13 input/count.txt
2 3 14 input/final-lf.txt
3 6 27 total
2 input/two words.txt
3 input/-dash.txt
5 total
```

`--` ends GNU option parsing, and quotes preserve each filename as a single argument. A literal file called `-` can be addressed as `./-`, not as the stdin operand. Do not parse arbitrary file names from human-formatted `wc` rows; names can contain newlines and output formatting may vary. Use one known input with redirection for a scalar result. Advanced NUL-delimited bulk processing is assigned to lessons 18–19.

### 10.1 Concatenating streams is not always equivalent to summing separate counts

### Guided block 9 — boundaries matter

```bash
wc -w 'input/two words.txt' 'input/-dash.txt'
cat -- 'input/two words.txt' 'input/-dash.txt' | wc -w
```

Expected separate word counts: 1 and 1, total 2. Expected concatenated count: 1, because the bytes form `aabb\n` without a separator between the files. Summing byte counts and LF counts across independent inputs is additive. Word counts can change when boundaries disappear; maximum display widths can also change. A multibyte sequence split across inputs can decode differently after concatenation. Preserve record boundaries intentionally; do not concatenate structured documents blindly.

## 11. Error handling and incomplete measurements

A command returning zero means it completed according to its own rules; it does not imply correct interpretation or data completeness. GNU `wc` returns nonzero on read/open errors. A failing invocation may still emit valid counts for earlier files, a partial count or a total from accessible inputs. A failure is not the same as an empty file. Capture `$?` immediately after the operation or handle status in an explicit conditional.

### Guided block 10 — valid zero, missing file and a failing producer

```bash
if result=$(wc -c < input/empty.txt); then
    printf 'empty bytes=%s\n' "$result"
else
    printf 'unexpected empty-file read failure\n' >&2; exit 1
fi
if wc -c input/does-not-exist.txt; then
    printf 'unexpected success\n' >&2; exit 1
else
    printf 'missing-file status=%s\n' "$?"
fi
if wc -c input/count.txt input/does-not-exist.txt; then
    printf 'unexpected success\n' >&2; exit 1
else
    printf 'mixed-input status=%s; reject incomplete total\n' "$?"
fi
if result=$( (printf 'partial\n'; exit 7) | wc -l ); then
    printf 'unexpected success\n' >&2; exit 1
else
    printf 'pipeline status=%s; discard count %s\n' "$?" "$result"
fi
```

Expected key outputs: `empty bytes=0`, a missing-file diagnostic on stderr and nonzero status (typically 1), count(s) for the readable file in the mixed invocation but nonzero status, and `pipeline status=7; discard count 1`. Stderr ordering relative to stdout can vary. `pipefail` was enabled at setup, so producer failure is detected despite `wc` reading one LF successfully. Without it, the last command's success can mask that failure. Even with it, a successful pipeline cannot establish that the input contained the expected records. Do not automatically retry unexpected input failures or publish any incomplete measurement. Keep diagnostic output separate from numeric data.

For routine single-file use, ensure input is an authorized readable regular file and not changing. A preflight check cannot eliminate all races; this lab uses a private immutable fixture directory. Never pass `/dev/zero`, an unknown FIFO, an unrestricted live log-follow command or a network stream with no defined termination to `wc`. Use a finite input, explicit scope and resource budget.

## 12. Physical counts versus logical dataset records

### 12.1 Simple line-delimited table

A declared dataset can guarantee one newline-terminated record per row, no blank lines and a single header. Only under such a verified contract does `wc -l` minus one give the number of data rows (for a nonempty header-containing file). A header-only file has zero data rows; an empty file lacks the header and may be invalid. Counts alone cannot distinguish missing fields, duplicate identifiers or incorrect values.

### Guided block 11 — CSV and JSONL counterexamples

```bash
wc -l -c < input/simple.csv
wc -l -c < input/multiline.csv
wc -l -c < input/events.jsonl
od -An -tx1 input/multiline.csv
```

Expected numeric results: `3 12`, `4 33`, `1 17`. The last output is the bytes of the multiline CSV; compare with the declared CRLF fixture.

| Input | LF count | Logical data records | Explanation |
|---|---:|---:|---|
| `simple.csv` | 3 | 2 | One header + two simple terminated records |
| `multiline.csv` | 4 | 2 | One header + two records, one quoted field contains CRLF |
| `events.jsonl` | 1 | 2 | Two valid JSON values, last line has no LF |

Multiline CSV content (CRLF represented here by visible line breaks):

```text
id,note
1,"hello
world"
2,ok
```

The quoted `hello`/`world` text is one field in one record. CSV permits quoted delimiters and embedded newlines in common dialects; a format-aware parser is required. JSON Lines uses one valid JSON value per physical line, UTF-8, no blank records, with a final newline recommended but not mandatory. A JSON array formatted across several lines has an entirely different framing convention. A count of LF characters cannot establish that the values are valid, conform to the expected schema, or represent unique requests. Detailed CSV, JSON and JSONL processing belongs to lessons 26–30; do not introduce a naive delimiter-based parser as a workaround.

### 12.2 Record-count reconciliation

For a processing contract that partitions each parsed source data record into exactly one of accepted or rejected (no duplication or dropped entries):

```text
N_input_data_records = N_accepted + N_rejected
```

If accepted records are subsequently deduplicated under an explicit rule, and each unique record produces one output record:

```text
N_accepted = N_unique + N_excess_duplicates
N_output = N_unique
```

These equations depend on the operation; joins, splitting and aggregation may change output cardinality differently. Header and metadata rows are separate. A malformed file with unknown record boundaries may make a trusted input record count impossible; fail closed or use a documented parser rejection mechanism, rather than inventing a reconciliation.

**Worked example:** 1,000 parsed data records arrive. 20 fail validation. Of 980 accepted rows, 30 are excess duplicate rows under a verified retention policy. The output contains 950 unique rows. Check 980 + 20 = 1,000 and 950 + 30 = 980. Rejection fraction = 20 / 1,000 × 100 = 2%. A header in each output file does not count as a data record. Identical counts do not establish that the correct values survived; compare a golden dataset or independent record-level verification as well. Full validation and deduplication are later lessons (11, 34).

## 13. Data-volume units and mathematical reasoning

A byte is eight bits. Use explicit units in every report. Decimal units are convenient for storage and network reporting; binary units are common when expressing memory capacity. Neither naming convention implies the exact way a particular tool displays capacity.

| Decimal unit | Exact bytes | Binary unit | Exact bytes |
|---|---:|---|---:|
| 1 kB | 1,000 | 1 KiB | 1,024 |
| 1 MB | 1,000,000 | 1 MiB | 1,048,576 |
| 1 GB | 1,000,000,000 | 1 GiB | 1,073,741,824 |
| 1 TB | 1,000,000,000,000 | 1 TiB | 1,099,511,627,776 |

To convert bytes to a chosen unit, divide by that unit's exact byte multiplier; to convert back, multiply. Lowercase `b` commonly means bit, uppercase `B` byte. A 100 Mbit/s link has a theoretical raw rate of 12.5 MB/s before protocol overhead, contention or other limitations. Do not confuse file size with bandwidth, allocated disk usage or memory requirement.

### Worked example 1 — fixed-width dataset

A file contains exactly 1,000,000 records of 120 bytes each, including their terminators, and no extra header or metadata.

```text
B = N × record_bytes
  = 1,000,000 × 120
  = 120,000,000 B
  = 120 MB
  = 120,000,000 / 1,048,576 MiB ≈ 114.44 MiB
```

If 120 excludes the one-byte LF, the actual estimate is 121,000,000 bytes (121 MB). Do not add a separator twice. With an explicit 30-byte header, add 30 bytes once. Variable-width UTF-8 text, quoting and headers require a more accurate estimate or measurement.

### Worked example 2 — sampled mean size

A representative, already parsed sample contains 250 data records totaling 40,000 bytes (including delimiters but excluding the header). Mean size = 40,000 / 250 = 160 bytes per record. Expected full input for 500,000 similarly distributed records plus a 40-byte header = 500,000 × 160 + 40 = 80,000,040 bytes (80.00004 MB, about 76.29 MiB). This is an estimate, not a measurement or guaranteed upper bound. If the sample omits long-tail record sizes, rare languages or escaped values, the estimate may be biased. Record sample method, format and uncertainty. If the record count is zero, an average per record is undefined; do not divide by zero.

### Worked example 3 — cross-file intake and resource budgeting

Three unchanged input files measure 500,000,000, 750,000,000 and 250,000,000 bytes. Total = 1,500,000,000 B = 1.5 GB ≈ 1.397 GiB. If you need a separate copy of equal size, original plus copy occupy 3 GB of logical content, before filesystem allocation, metadata, staging, sorting or decompression overhead. This is a hypothetical design estimate, not authorization to create these large files. Stream counting generally does not require storing the whole input in RAM. More complex parsers and transforms may allocate far more than the raw size; lessons 35 and 38 quantify those trade-offs. Avoid expensive cloud or GPU resources for these simple checks.

### 13.1 Measurement report template

| Field | Example (synthetic) |
|---|---|
| Input | `input/count.txt` |
| Declared contract | ASCII text, LF; unterminated final row allowed |
| Logical bytes | 13 B |
| LF count | 1 |
| Word count | 3 (GNU, C locale) |
| Logical rows | 2, manually verified under contract |
| Encoding validation | Known generated ASCII fixture; not inferred from `wc` |
| Input preservation | Compare SHA-256 against initial trusted fixture digest |
| Outcome | Counts are consistent with contract; no semantic dataset validation claimed |

Include measured versus estimated labels; tool and locale, scope, source identity, and status. Counts have operational meaning only with the denominator and boundaries defined. Never include real personal paths or confidential raw records in shared evidence. Lesson 39 expands manifests and provenance.

## 14. Internal mechanism and engineering trade-offs

```text
regular file / finite stdin
          |
          v
   byte read or applicable byte-only optimization
          |
          +--> byte count
          +--> LF count
          +--> locale-aware decoding / whitespace classification
                       +--> character count
                       +--> word-boundary state
                       +--> display-width state (GNU)
          |
          v
   stdout counts + separate diagnostics and exit status
          |
          v
   compare with declared format, independent oracle, expected records
```

This is a conceptual model, not the precise source code of every implementation. A buffered reader can accumulate newline, byte, word and width counters without retaining all rows; multibyte decoding and word state must cross buffer boundaries. Counting a finite stream to completion may require reading its entire content, even if it prints a single number. Byte-only operations on seekable files can be optimized. CPU, storage I/O, locale decoding and input type affect performance. Do not claim identical speed across implementations or guaranteed constant execution time. Avoid repeated passes over very large inputs without a reason; combine required count options where supported, and prefer format-aware counting when already parsing for validation.

| Use case | Appropriate choice | Limitation |
|---|---|---|
| Storage capacity estimate | `wc -c` on known file | Logical bytes, not disk allocation or parsed RAM |
| Synthetic plain log volume | `wc -l` after verifying one event per LF | Multiline messages or incomplete final events change meaning |
| Text summary | `wc -w`, record locale | Not linguistic words or LLM tokens |
| Unicode inspection | `wc -m` plus separate encoding validation | Not grapheme count or validation by itself |
| Wide terminal reports | GNU `wc -L` | Display width depends on implementation and locale |
| ML dataset intake | File byte counts plus parser-based row counts | Neither confirms label quality or suitability for training |
| AI inference operations | LF/byte totals as rough telemetry, parsed request/event IDs later | Cannot determine unique requests, latency, error rate or cause |

In production engineering, avoid scanning live files for release decisions; use stable snapshots or completed immutable artifacts, document the counting contract, and validate before publishing. No production system access is needed for this module.

## 15. Troubleshooting and safe verification

| Symptom | Likely cause | Diagnostic and corrective action |
|---|---|---|
| Text looks like two rows but `wc -l` says 1 | Missing final LF | Inspect bounded ending bytes; follow contract, do not silently change input |
| Byte count exceeds character count | Multibyte encoding | Inspect known bytes and confirm valid source encoding + locale |
| Character count unexpectedly low | Invalid encoded bytes or wrong locale | Check charmap, perform strict validation in later lesson; do not infer correctness |
| Word counts differ across machines | Whitespace classification, GNU special policy, locale | Record implementation, `LC_CTYPE`, `LC_ALL`, `POSIXLY_CORRECT` |
| `wc -L` unexpectedly high | Tabs or display width | Inspect tab bytes and compare to width calculation; not field length |
| Extra output row | Multi-file total | Count per-file rows separately; avoid adding total again |
| Numeric script sees filename | File operand adds label | Use stdin redirection for one scalar input; check status |
| Command hangs | Input is an open stream with no EOF | Stop, verify file type and bounded scope |
| Count is zero | Empty file, no LF, or no words | Check metric, bytes, status, and contract separately |
| Count printed alongside errors | Partial input or pipeline failure | Reject result; inspect stderr and per-stage status, retry only after diagnosis |
| Counts agree but dataset is wrong | Values or record identities differ | Compare parser output, schema and independent golden result; counts alone insufficient |
| Unexpected storage requirement | Unit confusion, sparse allocation, compressed data | Specify byte units and measure relevant representation separately |

### Guided block 12 — confirm input preservation

```bash
sha256sum -c evidence/input.sha256
```

Expected: 14 named fixture checks report `OK` (spacing and names may vary); success status 0. A mismatch means stop and investigate; do not regenerate the reference manifest merely to make the check pass. Compare against the original trusted digest and recreate a fresh authorized fixture if necessary. Hash agreement verifies byte equality against that reference, not parser correctness or source authenticity.

**Cleanup:** record only necessary synthetic evidence, leave the private lab when finished (`cd ..` if still in the lab root), and remove only your verified own temporary workspace using the authorized lab cleanup policy. Keep original inputs until review is complete; do not run wildcard deletion or recursive deletion in an unknown path. All guided mutations are creation of fixtures and their evidence in a fresh directory; no backup of preexisting files is required because none is intentionally modified. If setup failed, preserve diagnostics and clean only the incomplete workspace you created. A fresh run is a safe recovery strategy.

## 16. Independent practice — attempt without copying solutions

Create new synthetic fixtures in a separate fresh private lab (same admission rules). Before each command, write your predicted output and explain the metric. Do not read a full solution from another source until you have attempted it. Manual reasoning is your independent oracle; compare observed results, stderr, status and original digest. Mark unsupported environment-specific activities pending rather than pretending they were performed.

| Task | Required evidence / acceptance condition |
|---|---|
| A. Construct an empty file, a file with three terminated rows and a nonempty unterminated final row. Include a blank row in one fixture. | Predict LF, byte and word counts by tracing bytes; explain differences from logical records and blank-row policy. |
| B. Construct a UTF-8 fixture containing an ASCII character, a non-ASCII character, a combining sequence, a tab and LF. | Explain bytes versus code points, compare C and installed UTF-8 locale; distinguish display width and grapheme count. |
| C. Make two simple files where concatenation merges words across a file boundary. | Show per-file counts, combined stream count and reasoning. Use safe quoted paths with spaces and a dash-leading basename. |
| D. Design a CSV fixture with header and an embedded newline in a quoted field. Create a JSONL fixture with an unterminated final valid value. | Derive logical record counts manually and compare with LF counts. Specify where parser validation is required; do not implement a naive CSV parser. |
| E. Estimate the byte size of 2,400,000 fixed 145-byte records, including LF, and a 60-byte header. | Show decimal MB and binary MiB, state assumptions and rounding. Compare an alternative where the LF was excluded from the stated size. |
| F. Reconcile 2,000 parsed source records with 40 rejected and 25 excess duplicates among accepted records under a declared one-to-one output rule. | Show accepted and unique counts, rejection percentage and an independent equation check. Explain when reconciliation is impossible. |
| G. Count a known file and a deliberately nonexistent path. Simulate a finite producer that returns nonzero after writing a prefix. | Show valid zero versus error, stderr and statuses; reject the incomplete count rather than marking it successful. Do not damage an actual file. |
| H. Produce a small intake report for an unseen synthetic fixture supplied by your instructor or made by a peer. | Record format, encoding, tool version, locale, metrics, expected/actual results, rejected cases, input hash and remaining unknowns. Explain what the report cannot prove. |

### Reasoning questions

1. Why does counting bytes not require knowing the file encoding? When might counting characters require it?
2. Why can a successfully completed word count still be unsuitable for estimating model tokens?
3. What is the difference between a valid empty input, an empty output and a read failure?
4. When is `wc -l` minus one an appropriate estimate of CSV data rows? Which assumptions must be independently verified?
5. Why does a GNU multi-file `-L` total differ from the sum of individual widths?
6. Which measurements remain additive under concatenation? Which may depend on the boundary and decoding?
7. Why are two files of equal byte length not necessarily equivalent datasets?
8. How would you estimate volume for variable-sized records? What would make the estimate unreliable?
9. If a producer fails after writing a valid prefix, why can downstream counts look correct? How would you reject them?
10. Why is a full validated scan needed before publishing an intake summary, rather than using a preview of the first few records?

## 17. Evidence and mastery gate

Use this proposed file-level gate in conjunction with the stage's original assessment requirements when available. It is not a substitute for the later module mastery assessment. No numerical score is imposed here; every essential capability must be demonstrated independently.

| Essential capability | Required demonstration |
|---|---|
| Command recall | Choose each of the five count options without relying on a copied pipeline and explain the unit |
| Correct interpretation | Reconcile LF versus logical rows for empty, blank, missing-LF and multiline examples |
| Encoding and locale | Correctly distinguish byte/character/display widths and explain the effect of invalid input and whitespace policy |
| Multiple inputs and stdin | Compare individual and total counts; preserve filename argument boundaries |
| Engineering mathematics | Correct conversions, fixed/variable size estimates and record reconciliation with units and assumptions |
| Failure detection | Handle empty data, missing file and producer failure with status evidence; do not publish incomplete counts |
| Safety and integrity | Non-root private fixtures, bounded execution, original digest unchanged, no confidential data |
| Independent transfer | Complete an unfamiliar fixture intake, explain why `wc` is not a structured parser, and defend results without a supplied solution |

Record each as demonstrated, pending or needs remediation. Provide command/version/locale, fixture creation recipe, expected and actual counts, stdout/stderr, exit statuses, hand calculations, input checksums and interpretation. If a criterion fails, return to the corresponding section, create a fresh example and reassess it independently. If an optional environment-specific demonstration is unavailable, mark it pending; a paper trace is not live evidence. Do not advance merely because you have read the text.

## 18. Learning connections and next lesson

You can now distinguish low-level measurements from parsed data counts, estimate storage needs and reject misleading intake summaries. These measurements feed future sorting, filtering, structured parsing, compressed log analysis, memory estimation and reproducible manifests.

- Next: [03 — Head, tail and streaming large-file previews](03-head-tail-and-streaming-large-file-previews.md). Learn bounded inspection without assuming a preview validates an entire file.
- Later in this module: lessons 26–30 for format-aware parsing; 34 for validation; 35–39 for resource-aware processing, pipeline failures and reproducibility. Lab 01 applies count and search commands; Labs 05–08 test parser correctness, compressed volumes and reliable publication. Projects 01–03 reuse reconciliation and input metrics. Those files are scheduled separately; this is not a claim that they already exist.

Before proceeding, independently explain in one sentence why `wc -l` is not a universal record counter, and demonstrate a count, a conversion and a failure check with your own fixture.
