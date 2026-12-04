# 08 — cut: Delimiters, Fields, and Character Ranges

| Curriculum context | Value |
|---|---|
| Parent discipline | `01-Computer Fundamentals/` |
| Parent stage | `02-Linux_Fundamentals/` |
| Module | `03-Linux-Text-and-Data-Processing/` |
| Subcategory | `SC03-Field-Extraction-Joins-Sorting-and-Deduplication/` |
| Scheduled file | 08/59 |
| Lesson | `08-cut-delimiters-fields-and-character-ranges.md` |
| Version | 1.0 — reviewed candidate |
| Suggested study time | 3–5 hours, adjusted to mastery |

## 1. Purpose, learning outcomes and prerequisites

Imagine receiving a synthetic service report with four columns: request ID, region, status and latency. You need only request IDs and latency values. Copying the entire file or manually editing each line is unnecessary. Linux provides `cut`, a utility that projects selected positions from each input record. A projection retains chosen parts rather than deciding which records meet a business condition.

The objective is not simply to memorize `cut -d ':' -f 1,3`. It is to decide when positional extraction is correct, predict output including edge cases, verify a transformation against a declared data contract, and avoid mistaking successful execution for data correctness.

By the end you should independently be able to:

- Identify physical records, fields, separators, field indexes, bytes and characters.
- Select individual positions, disjoint ranges, open-ended ranges and overlapping ranges.
- Explain why input order is retained and why requesting the same position twice does not duplicate it.
- Choose `-b`, `-c` or `-f` correctly, including implementation-specific character handling.
- Explain default tab separation, custom single-character/byte delimiters, empty fields, short records and undelimited lines.
- Process multiple authorized files and standard input while preserving argument boundaries.
- Identify unsafe applications to quoted CSV, escaped delimiters, JSON and variable-width whitespace tables.
- Prove output values, counts, statuses, input integrity and reproducibility before relying on an extracted result.

### Admission diagnostic

| Upstream knowledge | Check before continuing |
|---|---|
| Stage 0 digital representation and filesystems | Explain why an ASCII character and a UTF-8 character may have different byte lengths. |
| Stage 1 overview | Identify an authorized non-root private workspace and the local utility version. |
| Stage 1 command-line fundamentals | Explain quoting, stdout, stderr, stdin, redirection, exit status and pipefail. |
| Stage 1 filesystem administration | Explain why redirecting into the input file can truncate it before the utility reads it. |
| [Lesson 01](../SC01-Text-Data-Fundamentals-and-File-Inspection/01-text-binary-files-newlines-encodings-and-locale.md) | Distinguish LF, CRLF, bytes, code points and display widths. |
| [Lesson 02](../SC01-Text-Data-Fundamentals-and-File-Inspection/02-wc-line-word-byte-counts-and-data-volume.md) | Explain why newline count is not always logical record count. |
| [Lesson 03](../SC01-Text-Data-Fundamentals-and-File-Inspection/03-head-tail-and-streaming-large-file-previews.md) | Explain why a small preview cannot validate a complete file. |
| [Lesson 04](../SC02-Search-Pattern-Matching-and-Regular-Expressions/04-grep-pattern-search-case-inversion-and-line-numbers.md) and lessons 05–07 | Distinguish literal matching, regex and record selection from field projection. |

If any check fails, revisit its upstream lesson and repeat the diagnostic. No Python, SQL, statistics or machine learning knowledge is necessary. We will reuse the text-processing vocabulary without teaching shell fundamentals again. You will use extraction in lessons 09–11 (joining, sorting, deduplication), 15–17 (AWK), 26–27 (CSV parsing), 33–39 (logs, validation and pipeline reliability), Labs 03/05/08 and all applicable projects. These links describe curriculum dependencies, not completed learning activities.

## 2. Data model: records, fields and delimiters

A **record** represents one unit of information according to a declared format. A **field** represents one attribute within that record. A **delimiter** separates adjacent fields. An **index** identifies a position. In this lesson, simple LF-delimited text has one physical line per record, and fields have a single separator which never appears inside a field value. This is an explicit assumption, not a universal file property.

```text
r001:east:OK:120 LF
│    │    │  │
1    2    3  4          field positions (one-based)
ID   zone state ms
```

In a real file LF is one byte `0a`, not the printed letters `LF`. The colons are separators, not part of the values. The first field is `r001`, second is `east`, third is `OK`, fourth is `120`. The result of selecting fields 1 and 4 is `r001:120` followed by a newline. No numeric computation takes place; `120` is copied as text. A value `001` must not silently become `1`.

Consider four different records:

| Input | Interpretation with colon delimiter |
|---|---|
| `a:x:10` | Three nonempty fields |
| `a::10` | Three fields; second is empty |
| `a:x:` | Three fields; third is empty |
| `a:x` | Two fields; third is absent |
| `plain` | No delimiter; a special pass-through case for `cut -f` |
| `:x:10` | Three fields; first is empty |

Empty is not absent. A business contract may prohibit either. `cut` does not know that contract. For simple delimiter grammar, a line with k delimiter occurrences contains k+1 conceptual fields, including empty fields; a blank line still needs an explicit record policy. For an arbitrary CSV record, counting commas is not sufficient.

### A projection is not a filter, parser, join or validator

```text
input lines -> record framing -> position/field selection -> stdout
                                  |
                     no schema inference, no grouping,
                     no record-level business validation
```

`grep` selects records using a pattern; `cut` selects parts of each record. `paste` combines physical lines and `join` combines matching keys (next lesson). `awk` can express conditional logic, field-count rules and computations (later lessons). A CSV parser recognizes quoting and multiline records. These are different operations and may be composed only after declaring their compatible input/output contracts.

## 3. Syntax, argument boundaries and selection lists

General form (square brackets are explanatory, not literal shell characters):

```text
cut -b LIST [FILE ...]
cut -c LIST [FILE ...]
cut -f LIST [-d DELIM] [-s] [FILE ...]
```

Use exactly one selection mode. With no operands, `cut` reads standard input; a file operand `-` denotes stdin at that point in the operand sequence. GNU `--` ends option parsing. A path `./-` refers to an actual file named `-`, while bare `-` denotes stdin. Quote paths containing spaces, and quote delimiters such as `|`, `;`, space or shell metacharacters. A colon does not need quoting in ordinary Bash usage, but quoting makes intent explicit. `-d` is a separator argument, not a regex or a string matching expression. The POSIX interface describes a single delimiter character; GNU Coreutils 9.7 accepts a single byte (so `é` as UTF-8 is rejected). Newer character-aware implementations may differ. Use an ASCII delimiter for these labs; never assume a multi-character token such as `::` is a single separator. `-s` belongs to field mode, not byte or character mode.

| List | Selection |
|---|---|
| `2` | Second position only |
| `1,3` | First and third |
| `2-4` | Second through fourth, inclusive |
| `-3` | First through third |
| `3-` | Third through end of each record |
| `4,1,2,2` | First, second and fourth in input order, once each |
| `1-3,2-4` | First through fourth, no duplicate positions |

Numbering starts at 1, not 0. Out-of-range selections do not necessarily produce errors: absent positions contribute no bytes/fields. Use `1,3` rather than inventing Python-like slices. A backwards range such as `4-2` is invalid on the reference GNU implementation. The output does not reorder the record according to the list. To reorder arbitrary columns, choose an appropriate parser or (for simple data) AWK in its later lesson. `-3` is a selection list when it follows the mode option; it is not negative indexing from the end.

### Mechanism and cost model

For each input record, the utility tracks byte or character positions or counts delimiter boundaries; it tests selected positions against the requested set and emits selected content. The record terminator is distinct from the selected payload. This is a conceptual execution model, not a guarantee of a particular source-code data structure or buffering algorithm. Implementations may read in blocks and buffer portions of lines. For field selection, a prefix may need to be retained until the utility knows whether the line contains a delimiter. The process does not normally need the entire file in memory, but an extremely long record, many ranges or unusual buffering can change resource needs. Do not claim a strict constant-memory bound or that extraction avoids reading the unselected portions of a file.

## 4. Environment, safety and guided setup

All demonstrations use fresh synthetic data. Start a dedicated ordinary-user Bash session inside an approved writable directory in native Linux, a Linux VM, an authorized WSL 2 guest filesystem or an isolated unprivileged container. Do not run as root, scan system files, install software automatically or use actual customer logs. Use an installed GNU `cut` for GNU-specific examples. A distro's `coreutils` package usually supplies it. If unavailable, consult the local manual or an authorized environment; do not download an untrusted replacement. No network, cloud, GPU or privileged operation is needed.

Suggested limits: input fixtures below 1 MiB, total new outputs below 10 MiB, scratch budget 100 MiB, 10 seconds per finite exercise (external timeout if needed), one learner writer. A timeout bounds elapsed execution but is not memory/disk isolation. Inspect storage/inodes before proceeding. Avoid special files, untrusted symlinks, FIFOs and never-ending producers. Avoid raw output of unknown binary data or terminal escape sequences. All demonstrations are intended to run in sequence in the same fresh lab; after a failure, stop and diagnose rather than blindly continue. Code blocks marked `bash` are guided commands; other blocks show expected output or conceptual syntax, not observations from your machine.

### Guided block 01 — create and inventory private fixtures

Run from an approved writable directory. `set -e` is not a general correctness guarantee; the examples use explicit checks where failures are expected. This setup enables it for unexpected simple command failures and enables pipefail. Each redirection creates a new synthetic file in the private directory.

```bash
if [ "$(id -u)" -eq 0 ]; then printf '%s\n' 'Non-root lab required' >&2; exit 1; fi
set -e
set -o pipefail
umask 077
export LC_ALL=C
for tool in cut wc od sha256sum cmp grep head cat mktemp mkdir df locale awk; do
    command -v "$tool" >/dev/null || exit 1
done
cut --version > /dev/null
if ! cut --version | grep -F "GNU coreutils" >/dev/null; then
    printf '%s\n' 'GNU cut required for these guided blocks' >&2; exit 1
fi
lab=$(mktemp -d ./linux-cut-lab.XXXXXX) || exit 1
cd -- "$lab" || exit 1
mkdir input output
printf 'a:x:10\nb:y:20\n' > input/fields.txt
printf 'id:zone:state:ms\nr001:east:OK:120\nr002:west:ERROR:250\nr003:east:OK:080\n' > input/report.txt
printf 'a::10\na:x:\na:x\nplain\n\n:x:10\n' > input/edge.txt
printf 'id\tregion\tms\n001\teast\t010\n002\twest\t020\n' > input/table.tsv
printf 'a  b c\nx y  z\n' > input/spaces.txt
printf 'ABCDE\nXY\n' > input/fixed.txt
printf 'A\303\251Z\n' > input/utf8.txt
printf 'a:b\r\n' > input/crlf.txt
printf 'a:b' > input/no-lf.txt
printf 'id,name,zone\r\n001,"Doe, Jane",east\r\n002,"line1\r\nline2",west\r\n' > input/quoted.csv
printf 'a:x:10\n' > 'input/with space.txt'
printf 'b:y:20\n' > input/-dash.txt
sha256sum -- input/* > output/input.sha256
printf '%s\n' 'fixtures ready'
```

Expected stdout: `fixtures ready`. Separately run `df -h .` and `df -i .` before generating larger workloads, record `cut --version`, `locale`, and the chosen UTF-8 locale if installed. These observations are environment-specific; do not copy someone's actual filesystem values into your evidence. The manifest records names and hashes, not proof of semantic correctness. All fixtures are under your unique private path. Do not reuse an existing lab path or paste any real secret into it.

## 5. Field extraction: from first principles to ranges

### Guided block 02 — basic projection and range order

Predict each result first. The following commands use the roadmap fixture and then a four-field report with a header. `cut` treats a header like any other line.

```bash
cut -d ':' -f 1,3 input/fields.txt
printf '%s\n' '--- range order ---'
cut -d ':' -f 4,1,1 input/report.txt
printf '%s\n' '--- range ---'
cut -d ':' -f 2-3 input/fields.txt
printf '%s\n' '--- suffix ---'
cut -d ':' -f 3- input/fields.txt
printf '%s\n' '--- prefix ---'
cut -d ':' -f -2 input/fields.txt
```

Expected stdout:

```text
a:10
b:20
--- range order ---
id:ms
r001:120
r002:250
r003:080
--- range ---
x:10
y:20
--- suffix ---
10
20
--- prefix ---
a:x
b:y
```

All commands should succeed with status 0. In the report, field 4 was listed before field 1, yet field 1 appears first; the repeated field 1 is emitted only once. Field values are not converted, so latency text `080` stays `080`. Neither header recognition nor numeric range validation is performed.

### Guided block 03 — default tab and exact delimiter behavior

Tab is the default input field delimiter. It is byte `09` in ASCII/UTF-8, not the two characters backslash and t. Ordinary single quotes around `\t` do not create a tab; in Bash `$'\t'` does. Here the default is simpler. Use `od` when exact output matters.

```bash
cut -f 1,3 input/table.tsv | od -An -tx1
printf '%s\n' '--- spaces ---'
cut -d ' ' -f 2 input/spaces.txt | od -An -tx1
```

Expected stdout (normalize leading indentation from `od` only):

```text
 69 64 09 6d 73 0a 30 30 31 09 30 31 30 0a 30 30
 32 09 30 32 30 0a
--- spaces ---
 0a 79 0a
```

The tab-separated output means `id<TAB>ms`, `001<TAB>010`, `002<TAB>020`. In `a  b c`, two consecutive spaces mean an empty field 2. In `x y  z`, field 2 is `y`. If a format defines runs of whitespace as separators instead, use an appropriate whitespace-aware parser such as default AWK field splitting (lesson 15), not ordinary `cut -d ' '`. That alternative also needs a contract about leading/trailing whitespace and empty values.

## 6. Empty, missing, undelimited and short records

### Guided block 04 — compare output policies byte by byte

`-f` without `-s` passes an undelimited line through even when you request a field that would not exist in its conceptual field list. With `-s`, only lines that contain at least one delimiter are emitted; this does not require the selected field to exist or be nonempty. The line count can drop silently on success. A short *delimited* line can yield a blank output line when no requested field exists.

```bash
cut -d ':' -f 3 input/edge.txt | od -An -tx1
cut -s -d ':' -f 3 input/edge.txt | od -An -tx1
cut -s -d ':' -f 2 input/edge.txt | od -An -tx1
```

Expected stdout (hexadecimal):

```text
 31 30 0a 0a 0a 70 6c 61 69 6e 0a 0a 31 30 0a
 31 30 0a 0a 0a 31 30 0a
 0a 78 0a 78 0a 78 0a
```

| Original physical line | `-f 3` output | `-s -f 3` output |
|---|---|---|
| `a::10` | `10` | `10` |
| `a:x:` | empty output line | empty output line |
| `a:x` | empty output line | empty output line |
| `plain` | `plain` | no line |
| blank | empty output line | no line |
| `:x:10` | `10` | `10` |

Thus the first command yields six newline-terminated output lines, the second four. Neither can distinguish missing field 3 from present-but-empty field 3 by looking only at the selected result. If a malformed line is filtered with `-s`, the absence of a corresponding output record is not automatically an acceptable rejection policy. Keep a rejection ledger or fail the input before extraction. Later validation lessons develop those policies more fully.

## 7. Byte ranges, character ranges and Unicode

### Guided block 05 — fixed ASCII positions

For the line `ABCDE` the positions are 1=A, 2=B, 3=C, 4=D, 5=E. In ASCII, bytes and characters correspond one-to-one. Neither selector includes the newline as an ordinary selectable position in default line mode; the utility emits its record separator separately.

```bash
cut -b 2-4 input/fixed.txt | od -An -tx1
cut -c 1,3- input/fixed.txt | od -An -tx1
cut -b 4,1,2,2 input/fixed.txt | od -An -tx1
```

Expected stdout:

```text
 42 43 44 0a 59 0a
 41 43 44 45 0a 58 0a
 41 42 44 0a 58 59 0a
```

`BCD` and `Y` are emitted by the first command. The shorter line `XY` contributes only its existing positions; the tool does not pad it. A fixed-width field contract may specify byte widths or character positions. Verify which before selecting; terminal-aligned text can contain tabs, wide characters and combining marks, so display columns are a separate concept.

### Guided block 06 — compare bytes and characters safely

The fixture `AéZ` followed by LF has bytes `41 c3 a9 5a 0a`. The encoded `é` is two bytes but one Unicode code point. Position 2 in byte mode is `c3`, which alone is not a complete UTF-8 character. Use `od` rather than displaying invalid text. A character-aware implementation in a UTF-8 locale would select both `c3 a9` for character position 2. It would not necessarily select a whole user-perceived grapheme cluster or display column.

```bash
od -An -tx1 input/utf8.txt
LC_ALL=C cut -b 2 input/utf8.txt | od -An -tx1
LC_ALL=C cut -b 2-3 input/utf8.txt | od -An -tx1
locale -a > output/locales.txt
if grep -Fx 'C.utf8' output/locales.txt >/dev/null; then
    utf8_locale=C.utf8
elif grep -Fx 'C.UTF-8' output/locales.txt >/dev/null; then
    utf8_locale=C.UTF-8
elif grep -Fx 'en_US.utf8' output/locales.txt >/dev/null; then
    utf8_locale=en_US.utf8
else
    utf8_locale=''
fi
if [ -n "$utf8_locale" ]; then
    LC_ALL="$utf8_locale" cut -c 2 input/utf8.txt | od -An -tx1
    LC_ALL="$utf8_locale" cut -b 2 -n input/utf8.txt | od -An -tx1
else
    printf '%s\n' 'UTF-8 locale probe pending'
fi
```

Expected on GNU Coreutils 9.7 with available C.utf8:

```text
 41 c3 a9 5a 0a
 c3 0a
 c3 a9 0a
 c3 0a
 c3 0a
```

The last two lines are explicitly version-specific. The 9.7 implementation handles `-c` like byte positions and ignores `-n`. Some newer GNU or other implementations implement character-aware selection and no-partial-character byte selection. The exact semantics of `-n` vary; do not assume it repairs arbitrary invalid UTF-8. Consult `cut --help` and the version-matched manual and record your own probe. If no supported locale is present, complete the ASCII exercises and mark this locale test pending. A locale is interpretation configuration, not a conversion or validity check. `LC_ALL` overrides category settings such as `LC_CTYPE`. A UTF-8 locale does not transform a Latin-1 file into UTF-8.

### Worked reasoning: code points and graphemes

`e` plus combining acute accent U+0301 can be represented in UTF-8 as `65 cc 81`. A character-aware selector could return the base `e` alone while a user sees the two code points as one combined character. A byte selector could split the accent encoding. A grapheme-aware or display-width-aware library is a different abstraction. Never assume `-c` means graphical columns.

## 8. Line endings, record separators and binary boundaries

### Guided block 07 — LF and CRLF

```bash
cut -d ':' -f 2 input/crlf.txt | od -An -tx1
cut -d ':' -f 2 input/no-lf.txt | od -An -tx1
wc -l < input/no-lf.txt
```

Expected on the reference GNU implementation:

```text
 62 0d 0a
 62 0a
0
```

The CR remains in the final field; it is not automatically normalized. The unterminated final input record produces a newline-terminated selected line on GNU 9.7. Thus extraction may change newline counts even with no intentional record filtering. A missing terminal LF is outside strict POSIX text-file assumptions; test the actual tool. Do not infer logical row counts solely from `wc -l`. For an input whose contract requires LF termination and forbids CR, reject the nonconforming file or perform an independently verified normalization into a separate file (lesson 25). Do not silently delete every CR from arbitrary data.

GNU `-z` changes the record terminator to NUL, which is useful for declared NUL-framed data; it does not make arbitrary binary data or every filesystem name a structured delimited record. NUL is not an allowable byte inside a Linux filename, but newline is. See lessons 18–19 for robust bulk filename handling. Do not parse newline-separated filenames indiscriminately. A raw binary file is not necessarily meaningful line-oriented input.

## 9. Standard input, multiple files and shell quoting

### Guided block 08 — stream and operand order

```bash
printf 'r009:east:OK:005\n' | cut -d ':' -f 1,4
cut -d ':' -f 1,3 -- 'input/with space.txt' input/-dash.txt
printf 'c:z:30\n' | cut -d ':' -f 1,3 -- input/fields.txt -
printf 'a|b|c\n' | cut -d '|' -f 2
```

Expected:

```text
r009:005
a:10
b:20
a:10
b:20
c:30
b
```

When reading multiple files, `cut` concatenates selected outputs in operand order and does not add filename labels or separators between files. If source provenance is needed, preserve it independently. Repeated header rows may become indistinguishable from data; define and verify header policy before combination. `--` is conventional GNU option termination; a relative path with `./` also prevents an option-like name from being interpreted as an option. Quote `"$path"` for a trusted file variable; use a Bash array for a known list of operands. Never construct shell commands from file contents or run `eval`. A pipe transmits bytes; `cut` interprets them according to its own record and field rules. It cannot know whether the producer completed successfully unless your shell checks status.

## 10. GNU extensions and deliberate output formatting

### Guided block 09 — complement, custom output delimiter and NUL records

```bash
cut -d ':' -f 1 --complement input/fields.txt
cut -d ':' -f 1,3 --output-delimiter=' | ' input/fields.txt
printf 'abcdef\n' | cut -b 1,3-4 --output-delimiter='|'
printf 'a:x\0b:y\0' | cut -z -d ':' -f 2 | od -An -tx1
```

Expected:

```text
x:10
y:20
a | 10
b | 20
a|cd
 78 00 79 00
```

`--complement` retains positions outside the selected set. In field mode `--output-delimiter` separates retained fields with a chosen output string; for GNU byte/character mode it can separate disjoint selected ranges rather than every individual byte. This is not CSV serialization or escaping. A field containing the new delimiter can make the result ambiguous. On an undelimited input line that passes through, changing the output delimiter does not magically insert or replace absent boundaries. Treat custom output strings as explicit formatting decisions. The GNU options shown here are not a portable POSIX baseline. Some newer builds provide other short/long options; discover them locally rather than assuming they exist everywhere.

## 11. Structured-data limitations and parser selection

### Guided block 10 — intentional failure of naive CSV splitting

The fixture contains two logical data records and a header. One quoted field contains an embedded comma; another contains a CRLF. In common CSV dialects, quotes carry structural meaning and doubled quotes can encode literal quotes. An escaped delimiter in another text format can also be field content rather than a separator. For example, in a grammar that uses backslash to escape colon, `a:x\:y:10` could mean three logical fields (`a`, `x:y`, `10`). Ordinary colon splitting sees four pieces instead. `cut` has no CSV quoting state or escape-sequence interpretation.

```bash
cut -d ',' -f 2 input/quoted.csv | od -An -tc
wc -l < input/quoted.csv
```

Expected stdout (spacing and wrapping may vary):

```text
   n   a   m   e  \n   "   D   o   e  \n   "   l   i   n   e   1
  \r  \n   w   e   s   t  \r  \n
4
```

The `od` display is a byte-oriented view. The incorrect projection as four output records is `name`, `"Doe`, `"line1\r`, `west\r`; the last is taken from the continuation of the second logical CSV data record. The correct logical name values are `Doe, Jane` and `line1\r\nline2`, not those fragments. Here `wc -l` counts four LF bytes but there are only three logical CSV records including the header. `cut` may exit 0 even though the semantics are wrong.

| Input contract | Appropriate approach |
|---|---|
| Simple colon-delimited records, fixed column count, no embedded colons | `cut -d ':' -f LIST` after contract checks |
| Simple TSV, no embedded tabs/newlines or quoting semantics | `cut -f LIST` after validation |
| Fixed-width ASCII, offsets specified in bytes | `cut -b LIST` |
| Multibyte character positions | Verify a character-aware tool and locale; use a Unicode-aware parser where required |
| Variable whitespace fields | AWK or a parser matched to the grammar; do not assume runs are literal single separators |
| CSV with quoted commas, escaped quotes or embedded newlines | csvkit or Miller, with explicit dialect and schema checks (lessons 26–27) |
| JSON/JSONL | jq with correct document and record validation (lessons 28–30) |
| YAML | Version-matched yq and schema checks (lesson 31) |
| Unspecified encoding, escaping or record boundaries | Stop and identify the format before transformation |

Do not use `cut` as general-purpose CSV, JSON or YAML parser. A file extension is not proof of its grammar; a successful sample does not establish the entire file is simple. A CSV file that happens to contain no quoted delimiters may work under a narrow, independently verified contract, not a blanket rule. Using AWK's ordinary delimiter splitting in its place does not resolve general CSV quoting either. Do not preprocess arbitrary quoted commas by guessing replacement rules. Parser installation and syntax belong to the later lessons; no new dependency is required here.

## 12. Failure modes, statuses and independently verified output

`cut` normally exits 0 if operations succeeded and nonzero when an error occurs. It has no grep-style no-match status. Empty output may be expected, may arise from short fields, or may hide invalid data. GNU 9.7 rejects conflicting modes, invalid lists and non-single-byte field delimiters; diagnose the stderr rather than relying on a particular error string across versions. It can emit useful-looking partial output when one of several inputs fails. With shell pipefail disabled, a successful downstream command can mask an upstream error.

### Guided block 11 — negative tests and pipeline failure

The `if` conditions deliberately handle nonzero statuses; without this, the setup's `set -e` could terminate the session. All intentionally failed results go to private output files, not to a final destination.

```bash
if cut -d ':' -f 0 input/fields.txt > output/invalid.txt 2> output/invalid.err; then
    printf '%s\n' 'unexpected success'; exit 1
else
    printf 'invalid selection status=%s\n' "$?"
fi
if cut -d ':' -f 1 input/fields.txt input/missing.txt > output/partial.txt 2> output/missing.err; then
    printf '%s\n' 'unexpected success'; exit 1
else
    printf 'missing input status=%s\n' "$?"
fi
wc -l < output/partial.txt
if (printf 'x:y\n'; exit 7) | cut -d ':' -f 2 > output/producer-partial.txt; then
    printf '%s\n' 'unexpected success'; exit 1
else
    printf 'pipeline status=%s stages=%s\n' "$?" "${PIPESTATUS[*]}"
fi
```

Expected on GNU 9.7 and Bash:

```text
invalid selection status=1
missing input status=1
2
pipeline status=7 stages=7 0
```

The missing-file command wrote two selected lines before failing; they cannot be assumed to be a complete intended result. The synthetic producer emitted one record then exited 7, while `cut` itself succeeded. Capturing `$?` and `PIPESTATUS` in the first diagnostic command matters because a subsequent command can overwrite them. The examples retain partial data only for this lab's diagnostic purpose. Do not publish it as the final output. In real processing, explicitly handle each failure, protect prior outputs, and stage validated results. Full SIGPIPE semantics and atomic output publication belong to lessons 36–37.

### Guided block 12 — strict simple-data contract and independent oracle

Declare this contract for **only** `input/report.txt`: ASCII, LF-terminated lines, header `id:zone:state:ms`, exactly four fields, no quotes/escapes/CR, identifiers `r` followed by three digits, region `east` or `west`, state `OK` or `ERROR`, exactly three ASCII latency digits, unique request ID, precisely three data records for this synthetic fixture. This is an intentionally narrow teaching contract, not a generic business requirement. Preserve latency representation as text. Precheck the whole fixture against a known expected fixture and use an independent expected output file, not `cut` itself, as the oracle. A later AWK lesson will introduce general record validation; you do not need to write AWK programs yet.

```bash
printf 'id:zone:state:ms\nr001:east:OK:120\nr002:west:ERROR:250\nr003:east:OK:080\n' > output/expected-input.txt
cmp -s input/report.txt output/expected-input.txt || exit 1
printf 'id:ms\nr001:120\nr002:250\nr003:080\n' > output/expected-projection.txt
cut -d ':' -f 1,4 input/report.txt > output/staged-projection.txt
cmp -s output/staged-projection.txt output/expected-projection.txt || exit 1
printf 'input lines=%s output lines=%s\n' "$(wc -l < input/report.txt)" "$(wc -l < output/staged-projection.txt)"
printf 'input bytes=%s output bytes=%s\n' "$(wc -c < input/report.txt)" "$(wc -c < output/staged-projection.txt)"
sha256sum -c output/input.sha256 > output/integrity.log
printf '%s\n' 'projection and original inputs verified'
```

Expected stdout:

```text
input lines=4 output lines=4
input bytes=71 output bytes=33
projection and original inputs verified
```

The exact-input check is deliberately a fixture oracle, not a scalable general schema validator. It proves this known file matches the contract because the expected bytes were declared independently, but it would reject every legitimate new dataset. For a changing dataset you would need a grammar/field-count check, explicit uniqueness and domain tests, an encoding and framing check, input/output reconciliation, and independent expected results for test fixtures. The output is staged for inspection, not automatically published. No input is replaced. For a subsequent run, create a new private lab rather than overwrite any prior staged outputs. `cmp -s` checks byte equality; SHA-256 confirms the original files match the stored byte digests. Neither mechanism alone establishes that arbitrary upstream inputs are trustworthy or semantically correct.

## 13. Engineering calculations and resource decisions

### 13.1 Count and volume reconciliation

For `input/report.txt`, the four input record byte lengths including LF are 17, 17, 20, 17 respectively. The corresponding output lengths are 6, 9, 9, 9. Reconcile these counts against the actual `wc -c` output rather than trusting arithmetic alone. A projection drops data by design, so output size is not expected to equal input size. Header policy matters: the record count is four physical/logical rows including the header and three data records.

For a different hypothetical fixed-width dataset, suppose each of 1,000,000 LF-terminated records occupies 120 bytes and the projected record occupies 24 bytes including LF. No header, no dropped records, no compression and no output-delimiter change:

- Input = 1,000,000 × 120 = 120,000,000 bytes = 120 MB ≈ 114.44 MiB.
- Output = 1,000,000 × 24 = 24,000,000 bytes = 24 MB ≈ 22.89 MiB.
- Bytes avoided in downstream storage = 96,000,000 bytes (96 MB).
- Reduction = (120,000,000 − 24,000,000) / 120,000,000 × 100 = 80%.
- If original plus staged output are retained simultaneously, the data payload alone occupies 144 MB. Add filesystem allocation, temporary files, evidence and a safety margin before admitting a run.

These are calculated estimates, not benchmarks. The utility may still need to read the full input and process every record. Reducing downstream volume does not guarantee an 80% reduction in CPU, elapsed time or infrastructure cost. Compression, filesystem caching, record width, encoding and downstream processing determine actual resource savings.

### 13.2 Resource and failure trade-offs

| Choice | Benefit | Limitation |
|---|---|---|
| Narrow field projection | Less data to carry through later stages | Loses unselected context; may retain sensitive fields if wrong positions chosen |
| Byte range | Precise for byte-defined format | Can split multibyte encoding or binary structures |
| Character range | Appropriate when implementation supports required character semantics | Not a grapheme/display-width selector |
| `-s` | Excludes delimiter-free records | Can silently remove legitimate or malformed records |
| Format-aware parser | Correct structural interpretation | More dependencies, format configuration and validation work |
| Full validation before extraction | Better correctness and rejection evidence | Additional passes, CPU and I/O |

Avoid enormous synthetic files solely to measure a basic utility. Use bounded inputs and version-matched tools. Compare a small golden dataset first, then estimate resource requirements. If a file contains a huge single record, ordinary streaming assumptions may not hold. Do not claim throughput figures without an actual measured method.

## 14. Troubleshooting and real-world engineering uses

| Symptom | Likely explanation | Safe diagnostic and remedy |
|---|---|---|
| Entire line printed when selecting one field | Delimiter missing or wrong | Inspect a bounded byte sample, confirm delimiter, decide whether absence is allowed |
| Unexpected empty result line | Empty field or nonexistent selected field | Inspect original record and declared field count; do not infer null automatically |
| Fewer output rows | `-s` or upstream filtering/failure | Reconcile input, accepted and rejected logical rows and check status |
| Fields in unexpected order | Selection list treated as a set | Use a parser capable of reordering; don't repeat indices |
| Incorrect Unicode fragments | Byte positions or version-specific `-c` behavior | Inspect output with `od`, test locale and character-aware alternative |
| Last field contains CR | CRLF file | Inspect bytes; follow normalization contract, preserve original |
| Quoted CSV split in middle of name | Naive comma splitting | Select format-aware parser and validate dialect |
| Command treats path as option | Incorrect operand quoting/option termination | Quote known paths; use `--` or `./` as appropriate |
| Output looks valid but status nonzero | Earlier input or producer failed | Keep staging isolated, inspect stderr and per-stage status, rerun after correction |
| Success with incorrect header or types | Utility is not schema-aware | Validate header, field count, semantic types and independent expected results |

### Application scenarios

- Software engineering: extract selected columns from a declared simple build manifest; verify the manifest schema and retain source identity.
- Data engineering: perform lightweight projection of validated simple TSV before joining, sorting and grouping. Do not replace a structured parser or warehouse engine with `cut`.
- DevOps/SRE: extract service and status from an authorized synthetic colon-delimited diagnostic report; do not parse arbitrary logs with inconsistent timestamps and escaping.
- ML and MLOps: retain stable string identifiers from an already validated simple dataset for a later reconciliation step; don't infer model suitability or train a model here.
- Generative AI and agent systems: extract explicitly declared fields from a simple synthetic job inventory. JSON inference events require jq or another JSON parser. Never expose model prompts, request payloads, personal data or tokens in evidence.
- AI infrastructure: reduce an intermediate artifact's payload before a later local count or join, without claiming measured runtime or cost improvements from size alone.

## 15. Independent practice — do not use AI to solve the exercises

Create a fresh private lab for independent exercises. Predict expected outputs before running each command. Use the guided examples only as reference; the complete solutions are intentionally withheld until you attempt the tasks. Check output bytes where appropriate, exit status, unchanged input digest and your manually constructed expected output. Any unexpected error must be investigated before treating an output as valid.

1. **Field contract:** construct three colon-delimited records with four fields, including an identifier with leading zeros. Extract positions 1 and 4. Record expected output by hand and compare bytes.
2. **Range semantics:** use a five-field fixture and select a mixed list containing an open range, overlap and repeated index. Predict order and uniqueness. Explain why the result cannot reorder columns.
3. **Short records:** create a fixture with missing delimiter, absent third field, empty third field, blank row and leading delimiter. Compare extraction with and without `-s`; reconcile physical lines and describe a rejection policy without silently dropping data.
4. **Tabs versus spaces:** create an actual TSV and a multiple-space table with similar visual alignment. Explain which contract `cut` satisfies and prove differences using hexadecimal output.
5. **Fixed width:** create ASCII rows of unequal length and extract a byte range partially outside one row. Demonstrate whether status detects a short record.
6. **Unicode:** create a fixture containing a multibyte code point and one combining sequence. Inspect bytes, compare `-b` and `-c` under C and an installed UTF-8 locale, and record your implementation version and limitations. If no UTF-8 locale is available, mark live Unicode gate pending.
7. **Format counterexample:** design a CSV with a quoted comma and quoted multiline field. Demonstrate why line count and naive field extraction are not valid parser results. Give the expected parsed values manually; defer actual parser implementation to lesson 27 if needed.
8. **Status and failure:** combine two synthetic operands, one absent, and capture stdout/stderr/status separately. Use a finite producer that emits a record and returns nonzero. Explain how pipefail changes the result and why no partial file should be published.
9. **Integrity and extraction:** create a small golden simple dataset, record its checksum and logical count, extract a whitelisted column set, compare with manually authored expected bytes, and prove the original checksum remains unchanged. Repeat from fresh inputs.
10. **Resource reasoning:** estimate uncompressed input and projected output sizes for 250,000 rows with 200 bytes and 48 bytes respectively (both include LF). Calculate reduction and simultaneous storage payload; state all assumptions and why this is not a performance measurement.

## 16. Reasoning questions and mastery gate

Answer without executing commands first; verify afterward where meaningful.

1. What distinguishes a field from a record? Is every physical line a logical record?
2. What does `cut` project that `grep` does not? What is its default field separator?
3. Why does requesting `4,1,1` not reorder or duplicate columns?
4. What is the difference between an empty field and a missing field? Can an empty extracted line prove which one existed?
5. Why does a delimiter-free line pass through `-f 5` without `-s`?
6. Does `-s` validate that there are at least five fields? Explain.
7. Why does `cut -d ' ' -f 2` fail for some whitespace-aligned reports?
8. What does `-b 2` select from UTF-8 bytes `41 c3 a9 5a`? Is the resulting text valid UTF-8?
9. How can an implementation's `-c` and `-n` behavior differ from documented POSIX intent?
10. Why can CRLF produce a CR in the last selected field? Why can an unterminated final record change the output newline count?
11. Why can `cut` exit 0 after an incorrect CSV projection?
12. Why is `cut -d ':' -f 1 input.txt > input.txt` unsafe?
13. How does a partial result differ from a valid empty result? Which evidence establishes the difference?
14. Why is a valid SHA-256 check not proof of business correctness?
15. When would you choose a parser, AWK, or a general-purpose program instead of `cut`?
16. What happens to output provenance when multiple file operands are concatenated?

### Proposed file-level mastery rubric

This is suggested instructional guidance, not a pre-existing numerical curriculum pass threshold. Do not pass solely by reading or copying commands. Each gate requires independent evidence; a failure in a safety or correctness gate is blocking.

| Gate | Required evidence |
|---|---|
| Conceptual model | Explain records/fields, one-based ranges, byte vs character vs display width and parser choice without reference |
| Field projection | Independently solve exercises 1–4 with exact expected bytes and justified handling of empty/absent/undelimited lines |
| Encoding and format | Solve exercises 5–7, demonstrate local UTF-8 behavior or mark unavailable test pending, explain CSV counterexample |
| Failure detection | Exercise 8: nonzero errors, pipeline status and explicit decision to reject partial outputs |
| Integrity | Exercise 9: exact oracle comparison, unchanged input hashes, correct record-count reconciliation |
| Resource reasoning | Exercise 10: correct arithmetic, assumptions and no fabricated performance claims |
| Safety | Private non-root workspace, no unauthorized reads, no accidental overwrite, bounded processing, no sensitive data in artifacts |

Evidence record template:

```text
Exercise ID:
Input contract and authorized workspace:
Tool version and locale:
Expected bytes/records and why:
Exact command and arguments:
Actual stdout/stderr and status:
Independent oracle and comparison result:
Input digest before/after:
Observed discrepancy and remediation:
Remaining portability or resource limitations:
Status: not attempted / passed / remediation / pending environment
```

Retain only synthetic and sanitized evidence. Do not pretend expected output is your actual result. If a gate fails, revisit the appropriate section, fix the cause, and repeat with a new fixture. Cleanup: exit the dedicated shell when finished; identify the exact lab directory and preserve required evidence. Use the approved safe-file policy to remove only the known synthetic files/directories after verifying ownership, scope and contents; do not paste a recursive deletion command against an unverified path. Nothing in the lesson requires replacing an original data file. No final mastery status is asserted here.

## 17. Consolidation and next lesson

Use `cut` for projection on a declared simple line-oriented format. Select exactly one mode, quote delimiters and paths, verify the local character behavior, distinguish undelimited/empty/absent fields, and validate the full input and output independently. For quoted, nested or multiline structured data, select a format-aware parser. For failures, preserve inputs, reject incomplete staged output, and document evidence. For large data, estimate resource budgets and avoid unbounded experiments.

Next: [09 — paste, join and comm with sorted inputs](09-paste-join-and-comm-with-sorted-inputs.md). The next lesson builds on field positions to distinguish positional combination, key-based joining and sorted-line comparison. Review lesson 10's key-sorting example when its material is available; joins require a declared ordering and key policy. Do not advance until the current file's mastery gates are demonstrated or the missing environment-dependent gates are explicitly remediated.
