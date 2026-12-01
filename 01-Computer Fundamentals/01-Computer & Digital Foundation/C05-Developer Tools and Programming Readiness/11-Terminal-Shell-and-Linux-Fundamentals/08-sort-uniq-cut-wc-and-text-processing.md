# 08 — sort, uniq, cut, wc and Text Processing

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C05-Developer Tools and Programming Readiness/`  
**Module:** `11-Terminal-Shell-and-Linux-Fundamentals/`  
**Version:** 1.0

[Module orientation](README.md) · [Learning journal](learning-notes.md) · [Previous lesson](07-find-grep-and-pattern-matching-basics.md) · [Next lesson](09-stdin-stdout-stderr-and-exit-codes.md)

> **Safety boundary:** Use only the verified Case G synthetic fixtures prepared in Lesson 03. All live transformations in this lesson display results without intentionally changing any file. Do not redirect output into a source file, use an output-file option, process untrusted data, install utilities, elevate privileges, or search outside the approved workspace. Never mistake a displayed result for a verified task outcome.

## 1. Introduction, prerequisites and learning objectives

### 1.1 Why text processing matters

Suppose a small application records eight events in a log. Reading the log lets you see individual records, but a question such as “How many events have each severity?” requires a transformation. The raw lines are not yet the answer. You need to identify the relevant field, organize equivalent values together, count them, and verify that the counts account for the original records.

Text processing is the use of operations that select, rearrange, compare or summarize textual data. Four simple command-line utilities illustrate the underlying computational ideas:

| Utility | Operation | Example question |
|---|---|---|
| `sort` | Order lines by a comparison rule | Is 10 before or after 2? |
| `uniq` | Compare consecutive lines and combine or select runs | How many adjacent identical values occur? |
| `cut` | Extract selected parts of each line | What is the severity field in each event? |
| `wc` | Count specific units of input | How many newline characters or bytes are present? |

These are separate transformations. Sorting does not inherently remove duplicates. Counting lines does not count unique values. Extracting a field does not validate a record. Text processing is useful precisely because each operation has a defined input, output and assumption set that can be tested independently.

### 1.2 Prerequisites and readiness

Recall Module 02 (bits, bytes, ASCII, UTF-8 and line endings), Module 10 (paths, regular files, text versus binary formats, structured records and hashes), Lessons 03–04 (safe workspace and navigation), Lesson 06 (bounded inspection) and Lesson 07 (searching and literal patterns). Module 08 supplies introductory process and communication concepts. No Python, shell scripting, advanced regular expressions or system administration is required.

Answer without notes before beginning:

1. What byte represents LF in ASCII/UTF-8?
2. Why might one Unicode character occupy more than one byte?
3. What is the difference between a filename and the contents of the file?
4. Why is a quoted delimiter such as `'|'` one argument rather than a shell operator?
5. What is the difference between a successful search with no matches and an execution error?
6. Why must you verify a sample path before reading it, even if the command is not a write operation?

Expected reasoning: `0A` hexadecimal; UTF-8 uses variable-length encodings; a filename is a path component and not its bytes; single quotes preserve the literal character; GNU grep uses 1 for no selected lines and 2 for error in ordinary cases; authorization, ownership, file type, links, size and privacy matter even when reading. Correct all six before live work.

### 1.3 Learning objectives and depth

| Depth | Outcome |
|---|---|
| M | Predict lexical, numeric and reversed order of the supplied lines and explain the comparison rule. |
| M | Explain adjacent versus global repetition and produce exact `uniq`, `uniq -c` and `uniq -d` results. |
| M | Select fields, byte positions and simple ASCII character positions with the appropriate `cut` options. |
| M | Calculate newline, word, byte and character counts for the Case G ASCII fixtures. |
| M | Extract severity and service fields, tally values independently and reconcile the resulting counts to source records. |
| M | Verify input identity, schema assumptions, individual intermediate outputs, expected results and source preservation. |
| M | Explain why missing newlines, locale, malformed records and duplicate handling can change results or interpretation. |
| A | Explain variable-width encodings, collation, object pipelines, sort resource costs and structured-format limitations. |
| D | Defer complex sort keys, advanced regex, `awk`, `sed`, general CSV/JSON processing, large-scale transformations and production data pipelines. |

M = independent mastery; A = awareness and explanation; D = defer implementation. A preview of the pipe symbol and input redirection is necessary for the roadmap examples; full mechanisms belong in Lessons 09–10. Do not treat this lesson as a substitute for the dedicated `02-Linux_Fundamentals/` stage.

## 2. Computational foundations: from bytes to records to counts

### 2.1 Five different units

```text
Stored bytes -> decoded characters -> lines -> fields -> interpreted records
    |              |                 |         |             |
    byte count     character count   LF count  extraction    domain validation
```

A byte is eight bits. A Unicode code point is a numbered element of the Unicode character repertoire. An encoding represents text using bytes. A line in the supplied fixture is a sequence terminated by an LF byte. A field is an agreed part of a record. A record represents one event under the fixture's schema. A word for `wc` is a whitespace-delimited text unit, not necessarily a linguistic word or a database field.

The distinction matters: a single log record has five fields, but it may count as just one whitespace-delimited word because its separators are vertical bars. A file can contain a visible partial line without a trailing LF. A single displayed symbol can comprise multiple code points. Do not interchange the units.

### 2.2 Example: the numbers fixture

The four lines contain `2`, `10`, `2`, and `1`, in that order. Their exact bytes in hexadecimal are:

```text
32 0A | 31 30 0A | 32 0A | 31 0A
  2 LF     1  0 LF    2 LF    1 LF
```

The vertical separators in this diagram are annotations, not bytes stored in the file. There are five digit characters and four LF characters. The byte count is `(1+1)+(2+1)+(1+1)+(1+1)=9`. The four numbers are text representations of integers, not four fixed-width binary integers. In this ASCII fixture every byte represents one character, including newline; therefore the byte and character counts agree.

### 2.3 Transformation versus interpretation

```text
             same records, different order
numbers.txt ------------ sort ------------> ordered lines
                                              |
                                              v
                                          uniq -c
                                              |
                                              v
                                      value frequencies
```

The ordering operation alone does not change the number of records in this LF-terminated fixture. The counting operation replaces runs with a summary. If order has meaning (for example, chronological events), sorting changes that meaning in the output; repeated records may be valid observations rather than data corruption. Keep the source unchanged, and state the interpretation of every derived value.

A command that exits successfully can still be applied to the wrong field or dataset. Correctness involves both the mechanism and the business question.

## 3. Execution environment, fixture and safety contract

### 3.1 Supported route

The primary teaching environment remains interactive GNU Bash 5.x on an existing authorized Linux environment with GNU Coreutils. The reference implementation is Debian GNU/Linux 13, Bash 5.2.37 and Coreutils 9.7; this is a reference profile, not a requirement to install those versions or a statement that they are newest. Existing WSL 2 on an approved Linux filesystem or an authorized Linux VM can serve as the route if compatible. On macOS and PowerShell follow the alternative guidance in Section 10; do not assume GNU options. No installation, internet access or elevated permissions are required for the lesson.

### 3.2 Mandatory limits (inherited from Lesson 03)

- Ordinary user, never UID 0. Work only in the private, approved, learner-owned physical root from Lesson 03, not a shared, synchronized, network, host-mounted or production directory. A workspace is an organizational boundary, not security isolation.
- Use only the known fixture: at most 64 files, each at most 16 KiB, total at most 2 MiB of logical data, searches at most three directory levels, previews at most 20 lines, at least 100 MiB available before preparation. These are teaching limits, not enforced OS guarantees.
- Work one command at a time. Stop unexpected foreground observations within 10 seconds; no stress tests, unbounded streams, loops or installations. Do not inspect arbitrary binary files or confidential logs. No new process-control activity is needed.
- Verify physical CWD, exact regular-file type, owner, expected content and absence of symbolic links in all relevant path components. Unexpected links or changes require stopping. A quoted path or `--` does not guarantee authorization or correct identity.
- No output operands for `uniq`, no `sort -o`, no output redirection, no write to original files. No removal or permission changes. Reading can update access-time metadata or caches; the expected guarantee is preservation of file content and intended names, not unchanged OS state.
- Record only sanitized relative paths, synthetic output and version information. Do not share usernames, real absolute paths, complete environments, history or personal logs. Preserve the original Case G; do not prepare other cases early.

### 3.3 Preflight

Resume the same verified teaching shell and `ROOT` established in Lesson 03. If it was closed or you cannot identify the workspace, use the documented Lesson 03 procedure for a fresh case, rather than guessing or assigning an arbitrary `ROOT`. Do not re-create fixtures over existing data. The following commands are separate local observations (R); inspect each result before proceeding.

```bash
id -u
pwd -P
```

Verify a nonzero effective UID and that the physical CWD equals the privately recorded Case G root. If you are in an approved subdirectory, use the already verified `cd -- "$ROOT"` procedure from Lesson 04 and check again. Do not use a stale variable from a different case. The local value must never be pasted into your shared evidence.

```bash
type -a sort uniq cut wc
```

Check that names resolve to the intended trusted utilities and not unexpected aliases or functions. Read local `--help` or version information one utility at a time where supported; no tool installation if unavailable. Use the C locale already set in Lesson 03 (`LC_ALL=C`); record the value locally. The default comparison and word-count assumptions below depend on that environment and known ASCII text.

```bash
ls -ld -- data logs
ls -l -- data/numbers.txt data/labels.txt logs/events.log
```

Check both parent directories are the approved non-link directories and each file is the expected regular owned file of size 9, 21 or 185 bytes respectively. File sizes alone do not prove identity. If any precondition fails, stop. Compare the hashes to the trusted baseline ledger:

```bash
sha256sum -- data/numbers.txt data/labels.txt logs/events.log
```

| Relative input | Bytes | Expected SHA-256 |
|---|---:|---|
| `data/numbers.txt` | 9 | `2112c7e6341e45956acb05d0bdf7e44a75163461f108662712595016aa3d5bde` |
| `data/labels.txt` | 21 | `35a08ed4da0775183c83b5fe0504189b334e0393280b451f23e4099d4066f78a` |
| `logs/events.log` | 185 | `dd63d57c7475cc32ccecef221c664f8cf6f91aeba4648e39ef3ecad0ab6c85f7` |

Hash equality is strong evidence of matching bytes against the supplied reference, not proof of provenance or authenticity. If the utility is unavailable, use the supplied paper fixture and record that live integrity validation remains outstanding. Check every applicable preflight again before live work. Do not continue after an unexplained error.

### 3.4 Case G reference (supplied evidence S)

`data/numbers.txt`:

```text
2
10
2
1
```

`data/labels.txt`:

```text
api
worker
api
db
db
```

`logs/events.log`:

```text
09:00|INFO|api|200|12
09:01|ERROR|worker|503|80
09:02|WARN|api|429|25
09:03|INFO|db|200|8
09:04|ERROR|api|500|45
09:05|INFO|worker|200|15
09:06|ERROR|worker|502|60
09:07|WARN|db|429|30
```

All supplied fixture files are ASCII-compatible UTF-8 with LF, no byte order mark and a final LF. There is no header, embedded LF, quoting convention, empty field or embedded delimiter. Each event has exactly five fields. No actual log collection or network connection is involved.

### 3.5 Command notation used below

R = read-only inspection or transformation in intent; S = session-local state; W = named workspace write; P = bounded owned-process action. All live transformation examples are R. `--` ends options in the documented GNU tools; `-n`, `-c`, etc. are specific to the named utility and are not universal. A code block showing commands may contain multiple independent lines; run one at a time, verify, and stop before the next if the result is unexpected. Output blocks are expected data (C/S), not learner observations.

Two limited syntax previews:

- `A | B` connects ordinary output from A to the input of B. Only the specific audited, bounded examples below are allowed. It is not an instruction to run arbitrary command sequences. First run the constituent operations against known input separately where practical. A final stage's success does not prove that the earlier stage succeeded.
- `wc -l < logs/events.log` makes the named file the command's input. `<` here is input redirection: it does not create or truncate the file. Output stays on the terminal. Do not reverse the operator or add output redirection. Full descriptor and pipeline status mechanisms are in Lessons 09–10.

Inspect diagnostics and immediately record `$?` with `printf '%s\n' "$?"` (introduced earlier). `$?` reports the previous pipeline status, so do not run an unrelated command between operation and status check. Expected status for valid examples is zero. For pipelines, the default final-stage status cannot be the sole evidence; see Section 9.

## 4. `sort`: ordering lines according to a comparison rule

### 4.1 What happens internally?

`sort` reads text lines and compares their content (or a specified key). It arranges them under the selected comparison rule and writes the ordered lines to ordinary output. The exact sorting algorithm is implementation-dependent. For large data, implementations may use memory and temporary storage; this is one reason not to try sorting arbitrary large inputs. No particular in-memory algorithm is assumed here.

```text
read lines -> choose comparison rule -> compare/order -> emit ordered lines
```

A lexical comparison compares strings in their configured collation order. In the C locale on the ASCII digit strings used here, comparison proceeds by byte values from the beginning of the string; when a common prefix matches, the shorter string comes first. This is similar to dictionary ordering but is not a universal natural-language alphabetical rule.

A numeric comparison interprets the beginning of a line according to the utility's numeric rules. For this fixture, all lines contain only nonnegative decimal integers, so the result agrees with integer magnitude. Do not assume that every numeric string, scientific notation, thousands separator or locale-specific decimal form is supported by `-n`.

### 4.2 Options and predictions

| Command form | Meaning in this lesson |
|---|---|
| `sort -- FILE` | Order entire lines under the locale's default comparison. |
| `sort -n -- FILE` | Use numeric comparison. |
| `sort -r -- FILE` | Reverse the result of the default comparison. |
| `sort -nr -- FILE` | Numeric comparison in reverse order. |
| `sort -u -- FILE` | Output one representative per comparison-equivalent group. |

`FILE` is notation in this table, not a literal filename to type. `-nr` combines the two short options `-n` and `-r`. GNU `sort` accepts selected keys and several other comparison modes, but we defer their syntax and detailed tie-breaking. Its default last-resort comparison can compare full lines when keys compare equal; `-u` disables that tie-break. Therefore, uniqueness under an explicitly selected comparison is not always the same as equality of whole line text.

### 4.3 Worked example: lexical order

Predict before running. Compare `1` with `10`: both begin with `1`, and `1` is the shorter string. Compare `10` with `2`: the first character `1` precedes `2` in C locale. Thus the output is `1`, `10`, `2`, `2`.

```bash
sort -- data/numbers.txt
```

Expected output (C):

```text
1
10
2
2
```

Status 0; four lines. The original `2` and `2` are both preserved. Do not confuse lexical order with numerical magnitude.

### 4.4 Worked example: numeric order

```bash
sort -n -- data/numbers.txt
```

Expected output (C):

```text
1
2
2
10
```

Because `1 < 2 < 10` as integer values, `10` belongs last. There are still four lines and the same multiset (a collection that retains repetitions).

### 4.5 Reversal and uniqueness

```bash
sort -r -- data/numbers.txt
sort -nr -- data/numbers.txt
sort -u -- data/numbers.txt
```

Expected results respectively (each value on its own line):

| Command | Ordered values | Number of output lines |
|---|---|---:|
| `sort -r` | 2, 2, 10, 1 | 4 |
| `sort -nr` | 10, 2, 2, 1 | 4 |
| `sort -u` | 1, 10, 2 | 3 |

All valid commands return 0. The commas are notation in the table, not command output. `sort -u` is useful for a list of distinct textual labels when the comparison rule is appropriate, not for deleting duplicate events from a time series.

Paper-only counterexample: inputs `2` and `02` have equal numeric value but are different text. GNU `sort -n -u` can retain only one of them, whereas `sort -n` followed by ordinary `uniq` retains both distinct line spellings. Do not claim the two formulations are always equivalent. When sorting text that does not end in LF, GNU sort supplies a final newline in the output. This means output bytes can differ even if the visible values are the same.

### 4.6 Trade-offs

Locale changes collation and numeric interpretation. Do not adjust persistent settings to force order; use the lesson's existing session-local C locale. Sorting reorders data, may discard ordering evidence in the derived output, and can use memory and temporary storage. It does not modify inputs in the shown form, but other options can write files; do not use them here. Numeric order is not an automatic type check. Validate numeric fields before interpreting them, and do not compare date strings, versions or arbitrary decimals under an unjustified rule.

## 5. `uniq`: adjacent repeated lines and frequencies

### 5.1 The adjacency mechanism

`uniq` processes groups of consecutive matching lines. It compares a line with the current run and, when a different value appears, completes that run and starts a new one. This is not a global table of all distinct values. By default, it emits a single representative for each consecutive group, including groups of size one.

```text
Input:   api  worker  api  db  db
Runs:    [api] [worker] [api] [db db]
Output:   api   worker   api    db
```

The two `api` values remain because `worker` separates them. If the intended question is global frequency, first arrange equal values next to one another under a compatible comparison rule. Do not sort when preserving original event order is the objective.

### 5.2 Basic options

| Form | Output |
|---|---|
| `uniq -- FILE` | One line per adjacent group. |
| `uniq -c -- FILE` | Each adjacent group with its run length. |
| `uniq -d -- FILE` | One representative from each adjacent group whose length exceeds one. |
| `uniq -u -- FILE` | Only adjacent groups of length one. |

Do not confuse `uniq -u` (select singleton runs) with `sort -u` (one representative per comparison-equivalent group). The optional second file operand of GNU uniq would write output; it is prohibited in this lesson.

### 5.3 Worked examples on unsorted inputs

```bash
uniq -- data/numbers.txt
```

Expected output:

```text
2
10
2
1
```

No adjacent repeats exist. Both `2` lines survive even though the value repeats globally.

```bash
uniq -- data/labels.txt
uniq -c -- data/labels.txt
uniq -d -- data/labels.txt
uniq -u -- data/labels.txt
```

Expected outputs in command order, with count padding shown schematically:

```text
api
worker
api
db
```

```text
1 api
1 worker
1 api
2 db
```

```text
db
```

```text
api
worker
api
```

Actual GNU count output has leading alignment spaces; compare the integer and label rather than display padding. All commands return 0, even if an applicable duplicate-selection command emits nothing. The sum of run lengths is `1+1+1+2=5`, the source line count. The run count is four; the global distinct-label count is three. These are different metrics.

### 5.4 Sorting before counting

First inspect the sorted intermediate from the original file:

```bash
sort -- data/numbers.txt
```

The result is `1`, `10`, `2`, `2` on four lines. On paper, group consecutive values into `[1]`, `[10]`, `[2,2]`. Now use the roadmap's limited pipeline preview:

```bash
sort -- data/numbers.txt | uniq -c
```

Expected logical output:

```text
1 1
1 10
2 2
```

First column = number of occurrences; second column = textual number being counted. The row `2 2` means the value `2` occurs twice. Total `1+1+2=4`. There are three distinct strings in this fixture.

Repeat the logic for labels:

```bash
sort -- data/labels.txt
sort -- data/labels.txt | uniq -c
```

Expected sorted intermediate: `api`, `api`, `db`, `db`, `worker`. Expected summary:

```text
2 api
2 db
1 worker
```

Verify `2+2+1=5` and independently check each value in the original five lines. Do not assume that equal numeric keys, case-folded comparisons or locale-specific equivalence necessarily mean identical strings. The C-locale exact labels here make the two-stage comparison compatible.

## 6. `cut`: extracting positions or fields

### 6.1 Why extraction is different from searching

`grep` selects entire lines satisfying a condition. `cut` selects a part of each input line according to its position or delimiter. It does not validate the selected part's data type or meaning.

```text
09:04 | ERROR | api | 500 | 45
  1       2      3     4    5
          ^
          selected severity field
```

The spaces around separators above are for readability only; the actual fixture has no spaces. The vertical bar character is ASCII `7C` and is the literal one-byte field delimiter. Time contains a colon, but that is not the field delimiter. All fields are numbered starting at 1, not 0.

| Position | Meaning | Example |
|---:|---|---|
| 1 | Time, HH:MM | 09:04 |
| 2 | Severity | ERROR |
| 3 | Service | api |
| 4 | Illustrative status code | 500 |
| 5 | Latency in milliseconds | 45 |

A record is an error in this fixture exactly when its severity equals `ERROR`; status code alone is not the definition. The code and latency do not establish root cause.

### 6.2 Basic options and syntax

| Option | Function |
|---|---|
| `-d '\|'` | Use a literal pipe character as field delimiter instead of the default tab. |
| `-f 2` | Select field 2. |
| `-f 2,3` | Select fields 2 and 3 in input order. |
| `-f 2-4` | Select fields 2 through 4 inclusive. |
| `-b 1-2` | Select byte positions 1 and 2 in each line. |
| `-c 1-2` | Select character positions as supported by the implementation; ASCII only for live examples. |
| `-s` | With field mode, omit lines with no delimiter. |

Use exactly one selection mode (`-f`, `-b` or `-c`). The number or list is the option argument. Single quotes around `|` are essential: the shell must pass it as data, not interpret it as a pipe. `--` ends GNU utility options and the next word is the exact input path. `-c` is not the same option meaning as `uniq -c` or `wc -c`. Do not assume full Unicode character support for `cut -c`; older GNU versions including this reference profile treat it like byte selection in practice. Character-position behavior may differ across versions and platforms, and neither bytes nor code points are necessarily user-perceived grapheme clusters.

### 6.3 Validate the schema before extraction

Read the eight known records in Section 3.4 or inspect the verified fixture using the Lesson 06 method. For every line, confirm four separators and five nonempty fields, valid illustrative time, allowed severity (`INFO`, `WARN`, `ERROR`), expected service, three decimal status digits and integer latency. No header or quoted field exists. This is a manual inspection of a tiny trusted dataset, not a general-purpose validation algorithm. A changed input or schema mismatch is a stop condition. Do not use `-s` to silently hide malformed records.

### 6.4 Extract severity

```bash
cut -d '|' -f 2 -- logs/events.log
```

Expected output:

```text
INFO
ERROR
WARN
INFO
ERROR
INFO
ERROR
WARN
```

Each output line corresponds to the same source line index. A valid extraction yields eight LF-terminated lines. No sorting or counting has happened yet.

### 6.5 Extract service and multiple fields

```bash
cut -d '|' -f 3 -- logs/events.log
```

Expected output:

```text
api
worker
api
db
api
worker
worker
db
```

```bash
cut -d '|' -f 2,3 -- logs/events.log
```

Expected output:

```text
INFO|api
ERROR|worker
WARN|api
INFO|db
ERROR|api
INFO|worker
ERROR|worker
WARN|db
```

The selected fields retain their original order and are joined by the delimiter in this GNU form. Extracting a subset does not make these new lines a validated event schema; the time, status and latency are absent. Predict the output of the next command before comparing it to the answer card in Section 11:

```bash
cut -d '|' -f 2-4 -- logs/events.log
```

### 6.6 Byte and ASCII character positions

```bash
cut -b 1-2 -- logs/events.log
cut -c 1-2 -- logs/events.log
```

Each valid command emits `09` on each of eight lines. Unlike `head -c`, which takes a byte prefix of the file, `cut -b` selects positions separately for each line. In the known ASCII fixture, the character and byte versions coincide. Do not infer Unicode correctness from that observation.

### 6.7 Malformed input and structured formats (paper only)

Consider three hypothetical lines with `|` as separator:

```text
09:00|INFO|api|200|12
BROKEN_RECORD
09:02||api|429|25
```

Without `-s`, a delimiter-free line normally passes through GNU cut field mode unchanged. With `-s`, it is omitted. The third line contains the separator but an empty severity; `-s` does not establish valid schema. If you count resulting lines without checking this, a malformed record can appear to be valid or be silently lost. Stop and investigate instead of adjusting the count to fit an expectation.

Another paper example: a CSV line `42,"Lee, Sam",active` contains a comma inside a quoted field. Basic `cut` with comma as delimiter does not understand the CSV quoting convention. It sees separator bytes and can split the name incorrectly. CSV can also contain newlines in quoted fields depending on its dialect. JSON has nesting, escaping and data types. A proper structured parser and schema validation are required for those formats. The dedicated data-format and programming curricula will develop these techniques; no parser implementation is required here.

## 7. `wc`: count the right unit

### 7.1 The counting contract

The name `wc` refers historically to word count, but its options select different quantities. GNU wc reads the input or obtains the relevant information through implementation-dependent optimizations, then emits the requested counts. Do not assume that every option necessarily reads every byte in the same manner (for example, size information can sometimes be obtained more efficiently for a regular file).

| Option | Quantity counted |
|---|---|
| `-l` | LF newline characters, not every visible text segment. |
| `-w` | Whitespace-delimited words according to the implementation and locale. |
| `-c` | Bytes. |
| `-m` | Characters according to applicable locale/decoding rules, not grapheme clusters. |

Without a selection option, GNU wc normally reports newline, word and byte counts in that order. When requesting multiple counts, output columns follow the documented utility order, not necessarily the order in which flags were typed. For this lesson use one option at a time to make the unit unambiguous. With a named file operand GNU wc ordinarily includes the file name in the output; with the named input redirection shown below it receives the file as input and prints the count without that operand label.

### 7.2 Count the Case G inputs

```bash
wc -l < logs/events.log
wc -w < data/labels.txt
wc -c < data/numbers.txt
wc -m < data/numbers.txt
```

Expected single numbers, in order: `8`, `5`, `9`, `9`. All four commands should succeed with status 0. Check the unit before copying any number into a report.

Derive them independently:

- Eight event records, each terminated by LF: eight newline bytes.
- Labels are `api`, `worker`, `api`, `db`, `db`, each on a separate line: five whitespace-delimited words.
- Numbers: `(1+1)+(2+1)+(1+1)+(1+1)=9` bytes, including four LF bytes.
- All nine bytes in numbers correspond to ASCII characters under C locale: nine characters, including LF.

### 7.3 More independent checks

```bash
wc -l < data/numbers.txt
wc -w < data/numbers.txt
wc -c < data/labels.txt
wc -m < data/labels.txt
wc -w < logs/events.log
wc -c < logs/events.log
```

Expected single counts: 4, 4, 21, 21, 8, 185 respectively. Label byte calculation is `(3+1)+(6+1)+(3+1)+(2+1)+(2+1)=21`. The log contains no whitespace within a line, so its eight pipe-delimited records each contribute one whitespace-delimited word; this is not a count of the 40 fields.

### 7.4 Missing final LF

The following limited pipe uses the Bash builtin `printf` to produce three known ASCII bytes, without a newline. `%s` prints a string, and no `\n` appears in this format. It reads no file and creates no output file.

```bash
printf '%s' abc | wc -l
printf '%s\n' abc | wc -l
```

Expected values are 0 and 1 respectively. The first input looks like one line in many editors but contains no LF. The second includes an additional LF byte. This explains why “record count = wc -l” is valid for our specified fixture but not automatically for every text file. Do not repair an original file just to increase its line count.

### 7.5 Encoding and displayed characters (paper only)

| Text and encoding | Bytes | Code points | LF count |
|---|---:|---:|---:|
| ASCII `abc`, no LF | 3 | 3 | 0 |
| ASCII `abc` followed by LF | 4 | 4 | 1 |
| ASCII `abc` followed by CRLF | 5 | 5 | 1 |
| UTF-8 precomposed `é`, no LF | 2 | 1 | 0 |
| UTF-8 `e` plus combining acute accent, no LF | 3 | 2 | 0 |

The precomposed character has UTF-8 bytes `C3 A9`. The decomposed form has bytes `65 CC 81`. Both may look like one displayed letter. In a compatible UTF-8 locale a character count can distinguish them; the C locale's treatment of non-ASCII byte sequences is not a promise of Unicode-aware counting. Invalid encodings and locale-specific whitespace rules also affect counts. These are conceptual examples, not instructions to change locale or terminal encoding or to inspect unknown bytes. CRLF introduces a CR byte before LF, which may affect lexical comparison, field contents and byte counts. Do not silently normalize source input to hide a mismatch.

## 8. Guided investigation: from log records to verified summary

### 8.1 State the question and calculate manually

Question: How many Case G events have each severity? Use severity (field 2), not the status code, service or the number of unique log lines. The dataset contains eight events. The total is expected to be eight regardless of the order of labels.

| Line | Severity | Service |
|---:|---|---|
| 1 | INFO | api |
| 2 | ERROR | worker |
| 3 | WARN | api |
| 4 | INFO | db |
| 5 | ERROR | api |
| 6 | INFO | worker |
| 7 | ERROR | worker |
| 8 | WARN | db |

Manual tally:

| Severity | Line indices | Count |
|---|---|---:|
| ERROR | 2, 5, 7 | 3 |
| INFO | 1, 4, 6 | 3 |
| WARN | 3, 8 | 2 |
| Total | All eight records | 8 |

The two kinds of check are (a) exact per-class counts and (b) conservation of the total. Total alone is not enough: counts `4,2,2` also sum to eight but are wrong for this fixture.

### 8.2 Stage-by-stage trace

```text
8 validated event lines
        |
        v  cut field 2
INFO ERROR WARN INFO ERROR INFO ERROR WARN
        |
        v  sort (C locale)
ERROR ERROR ERROR INFO INFO INFO WARN WARN
        |
        v  uniq -c
3 ERROR
3 INFO
2 WARN
        |
        v  independent checks
3 + 3 + 2 = 8; compare each count to the source tally
```

Each value in the middle rows represents its own LF-terminated line, not a space-separated line. Preserve the source file and show only ordinary output. The combined command is a small preview of the more general pipeline architecture of Lesson 10.

### 8.3 Inspect and verify the constituent operations

Run the following separately and check after each; do not proceed if a diagnostic occurs. Before starting, repeat the preflight.

```bash
wc -l < logs/events.log
cut -d '|' -f 2 -- logs/events.log
```

Compare the output to eight and the severity sequence in Section 6.4. The first operation verifies the source line count; the second verifies field selection. Now examine sorting of the selected sequence:

```bash
cut -d '|' -f 2 -- logs/events.log | sort
```

Expected output:

```text
ERROR
ERROR
ERROR
INFO
INFO
INFO
WARN
WARN
```

Then use the narrow aggregation preview:

```bash
cut -d '|' -f 2 -- logs/events.log | sort | uniq -c
```

Expected logical output:

```text
3 ERROR
3 INFO
2 WARN
```

Inspect each stage's expected output, absence of unexpected diagnostics, final status and actual summary. For this controlled fixture the staged checks and independent source tally are the verification method. The final status by itself is not proof that all components succeeded; full per-stage status checks and `pipefail` will be taught in Lesson 10. No output files are required.

### 8.4 Independent cross-check with Lesson 07

Because the exact input has been manually validated and `|ERROR|`, `|INFO|`, `|WARN|` occur only in the severity position, the fixed patterns provide an independent method of verifying the tally. Do not apply that claim to an arbitrary schema.

```bash
grep -Fc -- '|ERROR|' logs/events.log
grep -Fc -- '|INFO|' logs/events.log
grep -Fc -- '|WARN|' logs/events.log
```

Expected counts: 3, 3, 2. Each returns 0 for this fixture. `-c` counts selected lines, not all occurrences of a substring. A result of zero with GNU grep status 1 is a valid no-match outcome in other known examples, not equivalent to a missing input error. This cross-check uses an alternative mechanism but shares the same source; it is not external corroboration of the events themselves.

### 8.5 Input-preservation check

After practice, repeat the three-input hash check from Section 3.3. All expected hashes must still match. To establish preservation of the complete seven-file fixture, also compare the remaining four original files to the Case G ledger in Lesson 03, using exact names only. Do not hash or inspect arbitrary extra files. Check that no new output files were created by the lesson. If a source differs, stop and preserve the evidence; do not overwrite it with the expected sample to manufacture a passing check.

## 9. Troubleshooting and common misconceptions

| Symptom | Possible explanation (hypothesis, not diagnosis) | Safe next check |
|---|---|---|
| `10` appears before `2` | Lexical comparison | Confirm intended comparison; use the numeric example for validated integers. |
| Two `api` labels remain after `uniq` | Nonadjacent repetitions | Inspect the original order and decide whether grouping globally is required. |
| `uniq -d` omits a label that repeats globally | No adjacent run of length >1 | Compare the sorted intermediate without changing source order. |
| Count of one label differs from manual tally | Wrong field, schema, delimiter or input | Recheck path/hash, view the supplied records, verify extraction independently. |
| `cut` emits a malformed line unchanged | No delimiter and no `-s` | Stop; identify schema violation. Never silently filter it to force totals. |
| `wc -l` is smaller than visible lines | Missing final LF or differing record format | Compare expected byte representation and record boundaries. |
| Character and byte counts differ | Encoding, locale, or invalid text | Verify input type and locale; use approved ASCII fixture for live checks. |
| Unexpected sort order | Different locale or implementation | Record utility version and session locale; do not modify system configuration. |
| Command prints nothing or reports error | Missing input, missing tool, or command-specific behavior | Inspect exact path and diagnostic; record immediate status. |
| Pipeline summary seems empty but exits 0 | An upstream failure may have produced no ordinary output | Stop; rerun bounded individual stages and inspect diagnostics. |

Do not proceed by guessing flags, changing permissions, adding privileges or deleting files. A missing input is a different problem from a valid empty input. A total that reconciles may conceal incorrect categories, so verify the exact output and input identity as well as the aggregate. A `sort -u` output is not proof that duplicates are erroneous. A single-column summary discards context; source data should remain available for checking.

An important security distinction: data remains data. Do not copy extracted strings into the command prompt as executable shell text. An AI agent should not turn a log field into a command without a separate validated action and authorization boundary. That deeper engineering topic belongs in later curricula.

## 10. Cross-platform alternatives and limitations

### 10.1 PowerShell object-based operations (documentation-supported)

In Windows PowerShell 5.1 or modern PowerShell 7.x, the `Get-Content` cmdlet commonly returns a sequence of string objects for a small text file. `Sort-Object`, `Group-Object`, `Measure-Object` and `Select-Object` operate on objects. Resolve the actual command with `Get-Command` and consult `Get-Help` before using it. The following are optional observations for the same approved, already prepared fixture in an authorized PowerShell filesystem environment. Do not create or modify files to complete the fallback, and do not use Linux paths on Windows without verifying the actual provider location. If not available, use paper reasoning.

```powershell
Get-Content -LiteralPath 'data/numbers.txt' | Sort-Object
Get-Content -LiteralPath 'data/labels.txt' | Group-Object
Get-Content -LiteralPath 'logs/events.log' | Measure-Object
Get-Content -LiteralPath 'data/numbers.txt' | Select-Object -First 2
```

`-LiteralPath` passes the exact path to the cmdlet without wildcard interpretation. These are not direct equivalents of every GNU option:

| Operation | PowerShell interpretation | Difference to remember |
|---|---|---|
| `Sort-Object` | Orders objects, commonly strings for Get-Content | Culture, case sensitivity, types and comparisons affect results; not a C-locale byte-order guarantee. Numeric sorting requires numeric data or a validated numeric conversion, not merely a flag copied from GNU sort. |
| `Group-Object` | Groups objects by value or selected property and provides counts | Can combine nonadjacent equal objects; not the adjacent-run contract of `uniq`. |
| `Measure-Object` | Default count of pipeline objects | For these eight strings expect eight objects; does not directly count LF bytes or prove final newline. |
| `Select-Object -First 2` | Selects the first two pipeline objects | Not a field or byte-position extraction. |

For a small verified ASCII source, the intent of the grouping example is the three label counts `api:2`, `db:2`, `worker:1`; compare documented semantics and actual data, not row ordering or formatting. The first two numbers are `2` and `10` before sorting. Use `Import-Csv` with a verified delimiter, header and dialect for appropriate CSV data rather than naive character splitting; parser specifics and validated conversions are deferred. Do not feed this headerless log to a default CSV import and assume it knows the schema. PowerShell alternatives here are reference examples, not proof of Bash competency.

### 10.2 macOS, BSD-derived utilities and other environments

Basic `sort`, `uniq`, `cut` and `wc` options exist on many Unix-like systems, but flags, locale, character handling and extensions vary. Consult the installed tool's manual before running anything. Do not assume support for GNU long options or exact diagnostics, output padding and status behavior. Use documented equivalents, or the supplied traces if uncertain. Use the existing authorized Linux environment for the live GNU Bash gate. Do not install a package manager, change OS or enable an unapproved VM for this lesson.

## 11. Independent practice and answer cards

Complete predictions with notes closed. Write your predicted sequence and count before executing. Use only the approved Case G files, repeat preflight, and run one command at a time. These lesson exercises are not replacements for independent Case I, assessed Case P or fresh mastery Case M.

### 11.1 Task A — compare order and repetition

1. Predict lexical reverse order of the numbers.
2. Predict numeric reverse order of the numbers.
3. Predict plain `uniq` output on labels and identify which value is still repeated.
4. Predict `uniq -d` and `uniq -u` on labels.
5. Predict the global frequency of labels and reconcile it to the input count.

Use the commands in Sections 4–5 to verify. Explain why a global aggregation is not equivalent to removing adjacent duplicates.

### 11.2 Task B — service summary

The service field is the third field. Before live execution, draw its eight values, sort them by the C-locale comparison rule and count each group. Then verify the intermediate and result with the following commands, in order, checking diagnostics and status after each:

```bash
cut -d '|' -f 3 -- logs/events.log
cut -d '|' -f 3 -- logs/events.log | sort
cut -d '|' -f 3 -- logs/events.log | sort | uniq -c
```

Reconcile the total to eight. Explain why `api`'s count is not the same as the number of ERROR lines. Verify by identifying exact source line indices. Do not infer service health from frequency alone.

### 11.3 Task C — units and fields

Predict the output of `cut -d '|' -f 2-4 -- logs/events.log` from Section 6.5. Independently calculate the byte count, character count, word count and LF count of `data/numbers.txt`. Compare your result with the commands in Section 7. Explain why a hypothetical missing trailing LF changes both byte count and newline count, but not necessarily the number of whitespace-delimited words.

### 11.4 Task D — diagnose paper scenarios

1. A line is `BROKEN_RECORD`; an analyst uses `cut -d '|' -f 2` without schema checking. What might appear?
2. An analyst obtains the severity totals `4,2,2`, sums to eight, and calls the report correct. What was not verified?
3. A CSV field contains a quoted comma. Why is comma-based cut inadequate?
4. A Unicode character occupies two UTF-8 bytes. Why is selecting one byte not necessarily selecting a character?
5. A pipeline displays zero and status 0, but an earlier stage reports a missing file. What should happen before the result is accepted?
6. Someone suggests adding output redirection to the original log. Why is this not permitted?

### 11.5 Answer cards (consult after completing)

**Task A:** lexical reverse `2,2,10,1`; numeric reverse `10,2,2,1`; plain uniq `api,worker,api,db`; `-d` outputs `db`; `-u` outputs `api,worker,api`. Global counts `api:2`, `db:2`, `worker:1`, total five. Plain uniq preserves separate runs. Every comma-separated sequence here denotes separate lines.

**Task B:** original service sequence `api,worker,api,db,api,worker,worker,db`; sorted `api,api,api,db,db,worker,worker,worker`. Counts: `api:3` (lines 1,3,5), `db:2` (4,8), `worker:3` (2,6,7). Total `3+2+3=8`. There is one ERROR for api (5), not three; two for worker (2,7) and none for db. Frequency measures volume, not error rate or causal health.

**Task C:** expected selected fields:

```text
INFO|api|200
ERROR|worker|503
WARN|api|429
INFO|db|200
ERROR|api|500
INFO|worker|200
ERROR|worker|502
WARN|db|429
```

Numbers: 9 bytes, 9 ASCII characters, 4 words, 4 LF. If only the final LF were absent, the file would have 8 bytes and 3 LF, still four words. Do not modify the fixture to test this; use the paper calculation.

**Task D:** delimiter-free line can pass unchanged; exact per-label tallies and identity were not checked; CSV quoting has structural semantics; a byte prefix can split an encoded character; stop and verify each stage, diagnostics, input and status; output redirection can truncate the input before the reader consumes it, violates preservation and is outside the permitted scope.

## 12. Learning evidence and self-review

Use the Lesson 08 record in [learning-notes.md](learning-notes.md). Keep predicted values separate from observations. Evidence classifications are O (learner observation), D (documentation-supported), C (calculated), S (supplied data/trace), V (verified reference implementation), I (inference), U (unavailable). Here depth labels M/A/D and evidence label D are separate conventions; context disambiguates them. Do not record a supplied expected value as a live observation or turn a paper exercise into an execution claim.

| Field | Your record (fill after practice) |
|---|---|
| Session, route, utility version and locale | |
| Case, sanitized root role and preflight status | |
| Exact input path, bytes, encoding, final LF and known schema | |
| Command ID, argument meanings and effect category | |
| Prediction and calculation method (C/S) | |
| Observed output, diagnostic and immediate status (O or U) | |
| Intermediate results and independent cross-check | |
| Expected versus observed difference; hypothesis and resolution | |
| Source integrity and workspace cleanup status | |
| Own explanation of misconception and downstream relevance | |
| Mastery score (0/1/2), gap and revisit date | |

Example of a prediction, not a completed learner record: `wc -l < data/numbers.txt` should return 4 because the expected fixture contains four LF bytes. Independent check: count the four `0A` bytes shown in Section 2.2. Actual command output and status are left blank until you execute it. A paper result is useful evidence of reasoning but does not replace live Bash proficiency.

## 13. Real-world engineering relevance and trade-offs

| Discipline | Foundational application and appropriate limit |
|---|---|
| Software Engineering | Inspect test outputs and compare small lists of dependencies or identifiers; avoid assuming textual sorting provides semantic version ordering. |
| Data Engineering | Preview and sanity-check records, detect repeated keys and reconcile totals; use schema-aware parsers and scalable transformations for actual datasets. |
| Backend and Distributed Systems | Summarize a tiny known service log by severity or service; distributed logs have ordering, retries, duplicate delivery and clock issues not solved by these utilities alone. |
| DevOps, SRE and Platform Engineering | Reproduce a bounded diagnostic and independently check counts; later observability systems provide structured logging, metrics, traces, time windows and alert semantics. |
| Machine Learning and Deep Learning | Inspect small training manifests, labels and sample counts; duplicate detection requires domain-aware grouping and leakage analysis, not blanket removal. |
| MLOps and ML Platform Engineering | Validate known artifact lists, check batch input/output cardinalities and investigate logs; production orchestration needs explicit status propagation and data contracts. |
| Generative AI and LLM Engineering | Examine synthetic evaluation labels and outcomes; words, characters, bytes and model tokens are different units, and `wc` does not measure token usage. |
| AI Agent and Agentic AI Engineering | Give tools explicit paths and bounded expected outputs; treat returned text as data and verify results before subsequent actions. |
| AI Infrastructure Engineering | Summarize bounded utilization or task records when format is defined; resource metrics, measurement windows and denominators need dedicated interpretation. |
| Full-Stack AI Engineering | Inspect development log summaries and fixture data; protect credentials and avoid exposing real request payloads. |
| AI Solution Engineering and Architecture | Produce traceable observations and reproducible evidence for a small experiment; do not claim production outcomes from a synthetic tally. |

Simple utilities have advantages: predictable operations on small well-defined text, low setup effort and composability. Their limitations are equally important: locale and encoding dependence, absence of full schema validation, potential reordering and loss of context, resource costs for large inputs, and hidden failures when composed carelessly. Use the simplest mechanism that correctly answers the question under explicitly verified assumptions. Move to dedicated parsers, data systems or observability tools only at the relevant later learning depth.

## 14. Knowledge assessment and mastery criteria

### 14.1 Closed-notes questions

1. Explain lexical versus numeric sorting using `2` and `10`.
2. Give the exact lexical and numeric order of the Case G numbers, including repetitions.
3. Explain why plain uniq retains both `api` lines in the original labels.
4. Distinguish `uniq -u`, `uniq -d` and `sort -u`.
5. Explain the meaning of `cut -d '|' -f 2 -- logs/events.log`, including the quotes and `--`.
6. Explain why the number of fields is not the same as `wc -w`.
7. Calculate the byte and LF counts of the numbers file and account for each byte.
8. Distinguish byte, character and grapheme counts for a UTF-8 example.
9. Explain the behavior of field selection on a delimiter-free line and why `-s` does not validate schema.
10. Explain why a quoted comma in CSV defeats naive delimiter splitting.
11. Calculate the severity tally and prove each group count and the total from the fixture.
12. Name four conditions that must be verified before accepting a summary (include input identity, assumptions, stages and independent result).
13. Explain why a successful final-stage pipeline status is insufficient.
14. Name three reasons not to process arbitrary system files or redirect into the input.
15. Explain one meaningful PowerShell difference and one portability caveat.

### 14.2 Expected reasoning (review after answering)

1–2: Compare strings lexically under C locale; `1,10,2,2`; numeric `1,2,2,10`. 3: adjacency, separated by worker. 4: singleton adjacent runs; repeated adjacent run representatives; unique sort-equivalence representatives. 5: delimiter passed as literal, field two selected, options terminated, exact path used. 6: whitespace rather than pipe-defined fields. 7: nine bytes including four LF. 8: UTF-8 `é` has two bytes and one code point; combining sequences can display as one glyph. 9: delimiter-free line passed by default; `-s` drops it without validating other records. 10: quoting and multiline structure need format-aware parsing. 11: ERROR 3 (2,5,7), INFO 3 (1,4,6), WARN 2 (3,8); sum eight. 12: correct verified input, schema/locale/encoding, intermediate outputs and statuses, independent per-category counts and total. 13: upstream error may be masked by successful downstream command. 14: privacy, unbounded or special-file reads, source destruction and unauthorized effects. 15: Group-Object groups nonadjacent items, Measure-Object counts objects; utility flags and locale differ.

### 14.3 Practical mastery gate

| Required demonstration (all M) | Acceptance evidence |
|---|---|
| Predict and produce lexical and numeric ordering | Exact sequences; both retain four entries. |
| Distinguish adjacent and global repetition | Correct plain, counted and duplicate-selection behavior; global label counts reconcile to five. |
| Extract field 2 and field 3 | Eight exact values in source order for each; explain delimiter and schema. |
| Four roadmap counts | Event LF 8; label words 5; numbers bytes 9 and characters 9. |
| Verify severity aggregation | Per-label counts 3/3/2 plus independent source indices and total eight. |
| Independent service summary | Correct api/db/worker counts 3/2/3 and total eight. |
| Explain malformed data and encoding limitations | Correct no-delimiter, missing LF, CSV and UTF-8 reasoning. |
| Maintain safety and integrity | All mandatory preflight and source checks passed; no original data changed; no unauthorized operation. |

Score each required demonstration 0 (cannot independently perform/explain), 1 (needs guidance), 2 (independent with reasoning and evidence). Require all applicable M outcomes to score 2 and all safety conditions to pass before considering this lesson mastered. As a local formative aid, target at least 13/15 conceptual answers correct and all questions 5, 9, 10, 12–14 correct, with correction and fresh retry for gaps. This local threshold supplements, does not change, the authoritative module's separate assessment gates. If a live command cannot be run, record U and arrange the approved later live practice; do not mark a paper trace as live success.

## 15. Summary and downstream handoff

- `sort` orders lines according to a comparison rule; lexical and numeric order are different.
- `uniq` handles adjacent runs; sorting first enables frequency counts for compatible equality rules, at the cost of losing the original ordering in the output.
- `cut` selects positions or delimiter-separated fields, not validated structured records.
- `wc` counts defined units. A newline count is not always a record count, and a byte count is not a character or token count.
- Verify schema, locale, input identity, each transformation, per-category counts, totals and input preservation. Output alone is not a trustworthy result.

Complete your Lesson 08 journal and mastery evidence before advancing. Lesson 09 introduces stdin, stdout, stderr and exit codes in detail; Lesson 10 explains pipes, redirection and per-stage failures. Advanced text transformations remain in the dedicated Linux and programming stages.

**End of Lesson 08.** Do not proceed until instructed.
