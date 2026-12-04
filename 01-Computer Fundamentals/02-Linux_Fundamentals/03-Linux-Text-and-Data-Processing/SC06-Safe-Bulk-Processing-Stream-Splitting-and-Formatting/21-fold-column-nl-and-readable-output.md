# 21 — `fold`, `column`, `nl` and Readable Output

| Curriculum field | Value |
|---|---|
| Discipline | `01-Computer Fundamentals/` |
| Stage | `02-Linux_Fundamentals/` (Stage 1) |
| Module | `03-Linux-Text-and-Data-Processing/` |
| Subcategory | `SC06-Safe-Bulk-Processing-Stream-Splitting-and-Formatting/` |
| File | `21-fold-column-nl-and-readable-output.md` |
| Scheduled position | 21/59; lesson 21 of 39 numbered lessons |
| Version | 1.0 — reviewed lesson candidate; unconditional freeze withheld |
| Review date | 2026-12-05 |
| Suggested study time | 90–120 minutes, excluding remediation |

> **Engineering rule:** Preserve canonical data. Generate a separate human-readable view only after checking the input contract. A readable table is not proof of data validity, and a formatted view is not a substitute for the original records.

## 1. Curriculum context and learning objectives

This is the last numbered lesson in SC06. Lesson 20 introduced stream duplication and file chunks; lesson 21 introduces presentation of the resulting text. The target is local Linux command-line fluency, not advanced terminal UI programming, CSV parsing, log analytics, or data-pipeline deployment.

Source alignment: the attached `03-Linux-Text-and-Data-Processing(2).md`, especially §§2–4, lesson 21 in §5 (lines 760–786 in the supplied reference), Lab 04, §§9–11, and the attached `Pasted text(20261204-222516).txt` are the design basis. The latter is a module-roadmap prompt; the current instruction narrows its applicable requirements to this one lesson. The exact target subtree was compared across both attachments and the available `Computer_Fundamentals(20261204-222049).md` (72 tree lines including root and 12 directories; 59 Markdown entries). All three matched. The specifically named `Computer_Fundamentals(2).md` is not present under that name; equivalence of its entire contents to the available dated tree is not established. Prior lesson bodies and populated upstream governance documents are not attached; their names and roadmap guidance establish intended coverage, not verified learner mastery. No earlier files or directory definitions are modified.

### 1.1 Prerequisite diagnostic

| Upstream knowledge | Quick check before proceeding |
|---|---|
| Stage 0 number systems and digital data representation | Explain why UTF-8 `é` occupies two bytes but usually one display cell. |
| Stage 0 terminals and shells; Module 01 streams, quoting and redirection | Explain stdin, stdout, stderr, `>`, and why `>` can truncate the target before a command reads it. |
| Module 02 permissions, file integrity and storage | Explain how a SHA-256 check compares bytes with a previously trusted digest. |
| Lesson 01 and 02 | Distinguish bytes, physical LF counts and logical records. |
| Lesson 08 (direct prerequisite in roadmap) | Extract the second field from `a:10` with `cut -d ':' -f2`. |
| Lessons 16–17 | Understand AWK `printf` and an independently calculated grouped count. |
| Lessons 18–20 | Explain why NUL-delimited paths must not be converted into ambiguous newline lists for further processing. |

If any answer is uncertain, revisit that lesson and test a small example. No Python, SQL, ML or cloud knowledge is required.

### 1.2 Outcomes

By the end you should be able to:

1. Explain why byte length, character count, terminal width and number of records are separate properties.
2. Wrap controlled ASCII text with `fold`, and explain its width, blank-boundary and byte-mode limitations.
3. Format simple, declared delimiter-separated records into a table with util-linux `column`, without treating it as a CSV parser.
4. Use `nl` to number all or selected lines, choose numbering styles, and explain logical-page delimiter behavior.
5. Select the correct tool based on the intended presentation, preserve the source hash, capture failure statuses and verify the formatted output independently.
6. Produce a separate readable report from a tiny synthetic data source, and recognize where a format-aware parser or a different tool is necessary.

## 2. Foundation: data representation versus presentation

Imagine a ledger with one record per line. Its raw text is designed for programs: delimiters and newlines have precise meanings. A printed report is designed for people: spacing, alignment, wrapping and line labels help a reader scan the contents. Both may communicate the same information, but their bytes and structure are not necessarily equivalent.

```text
canonical source (known format, unchanged)
       |
       +--> validation / extraction / aggregation --> canonical result
       |                                               |
       |                                               +--> subsequent processing
       |                                               |
       |                                               +--> display-only view
       |                                                     fold / column / nl
       +--> input hash and independent checks
```

| Term | Meaning | Example |
|---|---|---|
| Byte | Eight bits of stored data | ASCII `A` is 0x41. |
| Code point | Unicode numeric identifier | `é` is U+00E9 (precomposed). |
| Encoded character | Byte representation in an encoding | `é` in UTF-8 is C3 A9. |
| Display cell | Position in a monospaced terminal grid | A tab can advance several cells; many combining marks take zero extra cells. |
| Physical line | Text separated by LF in these examples | `a\nb\n` has two LF bytes. |
| Logical record | Unit defined by a data contract | A quoted CSV field may contain a newline inside one record. |
| Field | One component of a record | `api` in `api|12`. |

A grapheme (user-perceived character) may contain multiple code points. Font, emoji sequences, terminal policy and locale affect rendering. `fold` is not a Unicode grapheme segmenter and `column` is not a general layout engine. Do not assume equal bytes and display width. [S1–S4]

### Worked example: physical lines and bytes

`abcdef` followed by LF has 6 ASCII bytes + 1 LF = 7 bytes and 1 physical line. Wrapping at 3 produces `abc` + LF + `def` + LF = 8 bytes and 2 physical lines. The content has gained one LF, or one byte. It has not gained a second logical data record. If the original line was one record, treating the wrapped result as two records corrupts the dataset.

## 3. Safe laboratory admission

Use a dedicated Bash session in a private, authorized, writable Linux directory. A local VM or guest-native WSL filesystem is sufficient; a non-root container with no sensitive mounts also works. Never run on real logs, primary personal files, untrusted binary data or important configuration files. No package installation, sudo, paid cloud or network is required for the core exercise. `column` is optional for studying theory but required for live mastery of that utility.

Before running, inspect the approved parent with `pwd -P`, `id -u`, `df -h .`, `df -i .`, `free -h`, and verify the tools with `command -v bash fold nl awk wc cmp sha256sum mktemp timeout od`. Inspect `fold --version`, `nl --version`, `locale -a`; if `command -v column` succeeds, also inspect `column --version` and `column --help`. Use trusted distro packages only after separate authorization in an appropriate lab. On Debian the util-linux implementation of `column` is packaged in `bsdextrautils` (verify the release's package inventory). [S5–S8]

For this lesson the fixtures are under 1 KiB; the proposed lab input cap is 1 MiB and scratch cap is 100 MiB, with 10 seconds per small demonstration. Do not enlarge workloads for this exercise. Check available resources before running. `timeout` bounds runtime of a command, not all CPU, memory, disk or process activity; the separate authoring harness enforces a per-test timeout. No destructive testing or resource-exhaustion tests. Keep the workspace private, use a trusted single writer, and stop on any failed setup command. The following block runs in a fresh dedicated shell; `exit` stops that shell on failure. Do not run it in a shell whose state you need to preserve.

```bash
if [ "$(id -u)" -eq 0 ]; then
    printf '%s\n' 'Non-root lab required' >&2
    exit 1
fi
umask 077
lab=$(mktemp -d ./linux-format-lab.XXXXXX) || exit 1
cd -- "$lab" || exit 1
mkdir input output || exit 1
export LC_ALL=C
set -o pipefail
printf 'abcdef\n' > input/long.txt || exit 1
printf 'one two three\n' > input/words.txt || exit 1
printf 'a\nb\n' > input/simple.txt || exit 1
printf 'a\n\nb\n' > input/blank.txt || exit 1
printf 'service|count\napi|12\nworker|3\n' > input/services.txt || exit 1
printf 'id|state|note\n001||retry\n002|ok|done\n' > input/empty-fields.txt || exit 1
sha256sum input/long.txt input/words.txt input/simple.txt input/blank.txt \
    input/services.txt input/empty-fields.txt > output/input.sha256 || exit 1
printf 'Workspace: %s\n' "$PWD"
```

All examples below assume these fixtures, an admitted environment, and that setup succeeded. Run one example at a time. New output files are only for this sandbox; for reruns, create a fresh sandbox or explicitly choose new output names. Do not direct stdout to an input pathname. Stop if input or output paths are no longer under your control. Verify `sha256sum -c output/input.sha256` before and after the practice. Clean up through the authorized lab policy after retaining synthetic evidence; no recursive deletion command is needed.

## 4. `fold`: wrap long text for display

### 4.1 What it does and why it matters

`fold` reads text and inserts line breaks so long lines become shorter segments. This helps review long synthetic messages on narrow screens or in reports. It emits a new byte stream; it does not merely change the terminal's visual wrapping setting. By default GNU `fold` uses width 80, measured according to its display-column rules; bytes can be requested explicitly. [S1, S2]

```text
Input:    a b c d e f LF
Width:    1 2 3 1 2 3
Output:   a b c LF d e f LF
```

The conceptual mechanism tracks a segment's width, inserts a newline at a suitable boundary and continues. In word-aware mode it may retain a candidate blank to choose the break. A long word still has to be broken if no suitable blank exists. This is a conceptual model, not a claim about every internal implementation.

### 4.2 Syntax and core options

```text
fold [OPTIONS] [FILE ...]
```

| Option | Meaning | Example |
|---|---|---|
| `-w N` | Set positive target width N | `fold -w 3 input/long.txt` |
| `-s` | Prefer a break after a fitting blank | `fold -s -w 8 input/words.txt` |
| `-b` | Measure width in bytes instead of display-column rules | `fold -b -w 2` |
| no file or GNU `-` | Read standard input | `printf 'abcdef\n' \| fold -w 3` |

GNU long forms are `--width`, `--spaces`, `--bytes`. The short options above have POSIX counterparts. `-b` is not uniquely GNU. Exit 0 means the utility completed; nonzero means an error. A successful exit says nothing about structured-record preservation. [S1–S3]

### 4.3 Guided example A — hard wrapping

Predict the output before running:

```bash
fold -w 3 input/long.txt
```

Expected stdout (matches bounded GNU 9.7 test):

```text
abc
def
```

Now compare counts in a new output file:

```bash
fold -w 3 input/long.txt > output/wrapped.txt &&
    wc -l -c input/long.txt output/wrapped.txt
```

Expected per-file counts (padding varies): input `1 7`; output `2 8`. The combined totals are 3 LF and 15 bytes. The operation reads the input and writes a separate result. A golden byte comparison is more reliable than looking at the terminal.

### 4.4 Guided example B — word boundaries and hidden whitespace

```bash
fold -s -w 8 input/words.txt
```

Expected stdout (the first line ends in a space):

```text
one two 
three
```

`one` (3) + space (1) + `two` (3) + space (1) = 8 cells for this ASCII fixture. `three` takes 5. The original has 14 bytes including LF; the result has 15. `-s` does not strip the blank used for breaking and does not promise linguistic word segmentation. Inspect bytes without relying on display:

```bash
fold -s -w 8 input/words.txt | od -An -tx1
```

Expected sequence: `6f 6e 65 20 74 77 6f 20 0a 74 68 72 65 65 0a`.

### 4.5 Intermediate — tabs and width accounting

For controlled ASCII input, a tab advances to the next traditional eight-column stop; backspace can move back one column and carriage return resets the position. In byte mode, each such control byte counts as one byte instead. These control characters are not removed. [S1–S3]

```bash
printf 'a\tb\n' | fold -w 8 | od -An -tx1
printf 'a\tb\n' | fold -b -w 3 | od -An -tx1
```

Expected sequences on the tested implementation:

- Default width 8: `61 09 0a 62 0a` (tab reaches the eighth column; b begins the next segment).
- Byte width 3: `61 09 62 0a` (three content bytes fit; no extra LF).

Do not infer actual visual layout for arbitrary terminal escape sequences from these rules. Do not display untrusted control characters; use escaped or hexadecimal inspection instead.

### 4.6 Advanced boundary — Unicode and implementation differences

POSIX's internationalized text model describes locale-sensitive character handling and width, including preservation of complete characters in conforming text input under its stated constraints. GNU Coreutils versions may differ: the reference runtime's GNU `fold` 9.7 was observed to split UTF-8 bytes even with `LC_ALL=C.utf8`. Do not infer multibyte safety from the default column-mode description or merely setting a UTF-8 locale. [S1–S4]

The following demonstration intentionally shows a broken *display stream*, never a recommended encoding transformation. Run only if `locale -a` lists `C.utf8`; otherwise select the locally installed equivalent and record it. The octal escapes are the UTF-8 bytes of `é`.

```bash
printf '\303\251X\n' | LC_ALL=C.utf8 fold -w 1 | od -An -tx1
printf '\303\251\n' | LC_ALL=C.utf8 fold -b -w 1 | od -An -tx1
```

Observed in GNU 9.7:

```text
c3 0a a9 0a 58 0a
c3 0a a9 0a
```

Alignment of `od` output can differ. These inserted LFs separate the two bytes of `é`, so the resulting stream is not valid UTF-8. Never assume a portable result for arbitrary multibyte input; use a verified Unicode-aware rendering tool when needed. Lesson 22 deepens byte inspection; lesson 23 covers conversion and invalid input. Do not use fold for chunking machine-readable JSONL or CSV, or to guarantee model token counts.

## 5. `column`: align simple records for people

### 5.1 What it does

The util-linux implementation supports arranging a list into columns and constructing tables from simple fields. Its table mode identifies fields and lays them out using computed widths and separators. This alignment can require retaining rows or other table state; do not assume constant memory just because input comes through a pipe. It is for presentation, not validation or format-aware CSV parsing. [S5, S6]

```text
service|count      -->   service  count
api|12                   api      12
worker|3                 worker   3
```

The first column's maximum ASCII width is 7 (`service`); the second is 5 (`count`). For a display layout with two spaces between columns, maximum nominal width is 7 + 2 + 5 = 14 cells. `api` requires four padding spaces plus the two separator spaces before the next field. The final field may not be padded. This is a calculation for the declared fixture, not an observed table output.

### 5.2 Syntax, options and compatibility

```text
column [OPTIONS] [FILE ...]
```

| Option (util-linux) | Purpose | Warning |
|---|---|---|
| no option | Arrange list items, filling columns before rows | Not table mode; may change reading order. |
| `-x` | Fill rows before columns in list mode | Not sorting or field extraction. |
| `-t` | Make a table | Does not validate schema or data types. |
| `-s '|'` | Use `|` as an input separator | Separator characters, not a regex or quoting grammar. |
| `-o ' | '` | Set the output separator in table mode | Rendered output is still a view. |
| `-c 60` | Request an output width | Not guaranteed to truncate or constrain every value. |
| `-R 2` | Right-align the second table column | Version-dependent; verify help. |
| `-L` | Retain whitespace-only lines on versions that support it | Blank behavior is implementation-dependent. |

`column` is not a POSIX utility. BSD variants, BusyBox builds and util-linux versions can differ. Check exact installed options; do not copy GNU/coreutils assumptions to `column`. In util-linux manuals, interactive width and redirected width differ (commonly 80 for noninteractive output); options like `-c 0` are version-sensitive. Modern util-linux typically does not collapse repeated explicit separator characters the way older releases did (historical change in 2.23). Invalid byte sequences and blank lines may be transformed/omitted. Keep to known ASCII for these demonstrations. [S5–S7]

### 5.3 Guided example C — declared delimiter-separated table

Input contract: ASCII, LF terminated, exactly two fields, one literal pipe between fields, no escaping, embedded delimiter, embedded newline, leading/trailing spaces or blank rows. First row is a header. Both counts are known synthetic integers. A real parser or validation step is needed for more general data.

Before formatting, check the expected input shape and domain:

```bash
awk -F '|' '
  NR==1 {if ($0!="service|count") bad=1; next}
  NF!=2 || $1 !~ /^[a-z]+$/ || $2 !~ /^[0-9]+$/ {bad=1; next}
  {n++}
  END {if (bad || n!=2) exit 2; print "valid rows:",n}
' input/services.txt
```

Expected stdout: `valid rows: 2`; expected status 0. This narrow demonstration checks shape, simple types, header and row count; it does not establish uniqueness, correct business meaning or numeric bounds. Later lessons teach systematic validation.

Only if the validation succeeded and `column` is present with these options:

```bash
column -t -s '|' input/services.txt
column -t -s '|' -o ' | ' input/services.txt
```

Illustrative expected output of the first command (spacing may vary):

```text
service  count
api      12
worker   3
```

Illustrative expected output of the second command:

```text
service | count
api     | 12
worker  | 3
```

These `column` commands were **not executed in the authoring runtime**; verify exact bytes, exit status and diagnostic behavior in your admitted environment. A human-readable table with whitespace padding is not interchangeable with the original pipe-separated text. Do not feed it into `cut -d '|'` or back into machine ingestion without a separately specified format and parser.

### 5.4 Intermediate — empty fields, CSV and arbitrary text

The fixture `input/empty-fields.txt` contains `001||retry`: the middle field is empty, not the string `retry`. Compare the display against the actual source. If supported, try:

```bash
column -t -s '|' -o ' | ' input/empty-fields.txt
```

On a compatible modern util-linux implementation the empty middle cell should be represented, not shifted into the wrong column. This is a documented expectation; exact spacing and behavior require live checks. `001` is a string identifier, not a count to be converted to 1. Default whitespace splitting cannot reliably represent empty fields or fields containing spaces.

For CSV, `1,"Doe, Jane"` has two fields under ordinary CSV quoting rules. Splitting naively on commas can produce three fragments. `column -t -s ','` has no general CSV quoting parser; a visually plausible result could still be wrong. Lessons 26–27 cover the correct structured-parser route. JSON/YAML likewise need appropriate parsers before rendering selected fields. A newline-delimited filename display is not a replacement for the NUL-delimited manifest of lessons 18–19.

### 5.5 Fallback when `column` is missing

For the *already validated*, small two-field fixture only, use the AWK formatting skills from lesson 16:

```bash
awk -F '|' '{printf "%-8s %5s\n",$1,$2}' input/services.txt
```

Expected stdout (observed with equivalent fixture):

```text
service  count
api         12
worker       3
```

Here `%-8s` left-aligns in a minimum field width of 8, the literal space separates fields, and `%5s` right-aligns a string in a minimum field width of 5. These widths do not limit longer values, and this fallback does not parse general CSV or replace live `column` competency. Use direct TSV/plain-text viewing as another alternative. Do not install a package without authorization just to complete the lesson.

## 6. `nl`: add line labels

### 6.1 Numbering model

`nl` reads text, tracks a numbering state and writes a numbered view. It recognizes logical pages with header, body and footer sections. Plain text without section delimiters is treated as a body. GNU default body style numbers nonempty lines; an empty line contains no characters before LF, while a line containing spaces is not empty for this distinction. GNU default starting number is 1, step 1, number width 6, right justification, and tab separator. GNU `nl` treats multiple input files as one document. [S9–S11]

```text
Input           -bt (nonempty)       -ba (all body lines)
a               1:a                 1:a
[empty]         [padding]            2:
b               2:b                 3:b
```

Use line labels to discuss a known synthetic file with another engineer. Do not equate display numbering after filtering, wrapping, or page interpretation with original source locations or unique request IDs.

### 6.2 Syntax and options

```text
nl [OPTIONS] [FILE ...]
```

| Option | Meaning |
|---|---|
| `-b a` / `-ba` | Number every body line, including empty ones (default blank grouping 1). |
| `-b t` | Number nonempty body lines (default). |
| `-b n` | Number no body lines. |
| `-b 'pBRE'` | Number lines matching a basic regular expression. Replace BRE with the pattern. |
| `-v N` | Starting number for a logical page. |
| `-i N` | Increment for numbered lines. |
| `-w N` | Number field width, not total line width. |
| `-n ln`, `-n rn`, `-n rz` | Left, right, or right zero-padded numbers. |
| `-s STRING` | Set the separator after the number. |
| `-h STYLE`, `-f STYLE` | Choose header and footer numbering. |
| `-l N` | Group consecutive empty lines for numbering; not a deletion operation. |
| `-p` | Continue numbering instead of resetting at a new logical page. |
| `-d CC` | Change logical-page delimiter characters. GNU `-d ''` disables section recognition (extension; check installed version). |

Use short options for core portability; GNU extensions require version checks. Exit 0 is successful execution, nonzero is an error. [S9–S11]

### 6.3 Guided example D — blank lines

```bash
nl -bt -w1 -s ':' input/blank.txt
nl -ba -w1 -s ':' input/blank.txt
```

Observed equivalents in GNU 9.7 (first empty line includes two padding spaces):

```text
1:a
  
2:b
```

```text
1:a
2:
3:b
```

Why? `-bt` skips numbering the blank body line, but does not delete it. `-ba` labels all three body lines. `nl` still emits a physical line for that blank record. `nl` formatting changes bytes.

### 6.4 Guided example E — numbering format

```bash
nl -ba -v 10 -i 5 -n rz -w 3 -s ': ' input/simple.txt
```

Expected stdout (verified):

```text
010: a
015: b
```

The first label is 10, then 10 + 5 = 15. Three-digit zero padding affects display only. To label selected lines without filtering them out, use `nl -b 'p^a' -w1 -s ':' input/simple.txt` (BRE starts with a). This keeps `b` in the output unnumbered. To filter and report original line positions, revisit `grep -n` instead; numbering after grep labels the filtered stream.

### 6.5 Advanced boundary — logical pages and numbering resets

The default `nl` delimiter pair consists of backslash and colon. A line containing exactly three pairs (`\:\:\:`) marks a header, two pairs (`\:\:`) a body, one pair (`\:`) a footer. Recognized delimiter lines are replaced by empty output lines, and new-page numbering normally restarts. This means `nl -ba` alone is not a general raw line-indexing tool. [S9–S11]

```bash
printf '%s\n' first '\:\:\:' head '\:\:' body '\:' foot |
    nl -ba -w1 -s ':'
```

Observed (unlabelled head/foot lines have leading padding):

```text
1:first

  head

1:body

  foot
```

To preserve these literal marker lines and number them as ordinary lines on the verified GNU implementation:

```bash
printf '%s\n' first '\:\:\:' head '\:\:' body '\:' foot |
    nl -d '' -ba -w1 -s ':'
```

Observed:

```text
1:first
2:\:\:\:
3:head
4:\:\:
5:body
6:\:
7:foot
```

`-p` can prevent reset, but does not disable section interpretation or preserve delimiter bytes. For portable plain line labelling when no `nl` extension is available, the previously learned `awk '{print NR ":" $0}'` is an alternative for a declared LF-separated text file. It changes the output, and should not be used to claim byte-identical data preservation. For missing final LF and binary inputs, separately test or reject according to the declared contract; these examples use LF-terminated ASCII only.

## 7. Choosing a tool and composing a safe report

| Need | Select | Avoid |
|---|---|---|
| Fit known ASCII prose to a narrower view | `fold -s -w N` | Wrapping structured records before parsing |
| Align simple validated fields | `column -t -s DELIM` | Using `column` as a CSV parser |
| Number physical lines of a declared plain-text file | `nl -ba`, optionally GNU `-d ''` | Treating line labels as persistent IDs |
| Locate original lines matching a pattern | `grep -n` on the original file | Filtering first and then assuming `nl` recovers original positions |
| Preserve all bytes and record boundaries for later processing | Keep canonical source and separately validated canonical result | Replacing canonical data with formatted output |
| Produce fixed layout from known simple fields | AWK `printf` | Assuming fixed minimum widths truncate or constrain long fields |

### Guided mini-project: readable service-count report

**Problem:** An engineer needs a compact report of the synthetic service counts (api: 12, worker: 3) while automated processing still needs the original pipe-separated records. Calculate the total independently: 12 + 3 = 15. There are two data rows and one header. Define the display view as a separate, noncanonical artifact. The solution below uses the available AWK fallback so it is reproducible without `column`; adapt only the display step to the locally verified `column` command later.

**Procedure:** Predict the exact bytes of the report, run the following once in the private lab, then compare them to the independent golden fixture. The initial hash is captured by setup. The input contract is intentionally narrower than general delimited data. Reject every unexpected row, missing header, duplicate/unknown service, and nonmatching value for this known fixture before publishing the display view. This small teaching harness checks the given fixture rather than implementing a general schema engine.

```bash
(
  set -o pipefail
  set -o noclobber
  sha256sum -c output/input.sha256 || exit 1
  # Create a new staged file; it is not the canonical input.
  stage=$(mktemp output/.report.XXXXXX) || exit 1
  trap 'rm -f -- "$stage"' EXIT
  # >| is intentional: only overwrite the private file just created by mktemp.
  if ! LC_ALL=C awk -F '|' '
      NR==1 {if ($0!="service|count") bad=1; next}
      NF!=2 {bad=1; next}
      $1=="api" && $2=="12" && length($2)==2 {a++; next}
      $1=="worker" && $2=="3" && length($2)==1 {w++; next}
      {bad=1}
      END {
        if (bad || a!=1 || w!=1) exit 2
        printf "%-8s %5s\n", "service", "count"
        printf "%-8s %5s\n", "api", "12"
        printf "%-8s %5s\n", "worker", "3"
      }
    ' input/services.txt >| "$stage"; then
    printf '%s\n' 'Input validation or report generation failed' >&2
    exit 1
  fi
  printf '%s\n' 'service  count' 'api         12' 'worker       3' \
    > output/expected-report.txt || exit 1
  cmp -- "$stage" output/expected-report.txt || exit 1
  sha256sum -c output/input.sha256 || exit 1
  # Hard-link a complete file to an absent final path; fails if target exists.
  # GNU -T treats the target as a file, not as an existing directory.
  ln -T -- "$stage" output/service-report.txt || exit 1
  nl -d '' -ba -w1 -s ': ' output/service-report.txt || exit 1
)
```

The explicit equality checks in this fixture-specific version are a test oracle, not an algorithm for arbitrary service counts. The AWK output is a fixed golden view after verifying the two expected records. It is intentionally not a reusable aggregation implementation; use lesson 17 for aggregation. GNU `ln -T` is used in a private same-filesystem directory to avoid overwriting an existing destination. This single-file exercise is a no-clobber publication demonstration, not a crash-durability, multi-file transaction or general deployment guarantee; lesson 37 teaches validated rename-based publication in depth. If the filesystem lacks hard-link support, stop at a verified staged/display view or use a fresh, approved guest-native workspace. Do not use force flags. The trap removes only the private staged path on normal shell exit; it cannot handle every termination scenario.

Expected final numbered view (preceded by input hash check messages):

```text
1: service  count
2: api         12
3: worker       3
```

The file `output/service-report.txt` itself has no line numbers. Its three lines occupy 15 bytes each including LF (45 bytes total). The canonical `input/services.txt` has 14 + 7 + 9 = 30 bytes and three LF characters. This demonstrates that equal line counts do not establish byte equality. Compare the source hashes and the report golden bytes; do not use the report's SHA-256 in place of the source digest.

**Failure semantics:** A nonzero validation result or golden comparison must stop the run before the final link. A final display error after linking does not undo the already-created verified report. Rerun in a fresh workspace, not by deleting an existing report or ignoring status. Preserve diagnostic evidence and input hashes. The temporary/golden artifacts are local teaching outputs, not independently verified durable production records. The integrated demonstration and its negative fixture are tested in §11.

## 8. Troubleshooting, security and engineering trade-offs

| Symptom | Likely cause | Evidence-driven response |
|---|---|---|
| More output lines after `fold` | Inserted LF changes segmentation | Compare `wc -l -c` and `od`; use raw input for parsing. |
| Unexpected broken UTF-8 | Byte-oriented implementation or width rule | Check version/locale and inspect bytes; stop using that view for Unicode. |
| `fold -s` still splits a word | No suitable blank before width | Predict with known ASCII example; increase display width if appropriate. |
| Misaligned columns | Wrong delimiter, mixed field widths, unknown format, implementation | Check source contract, options and a bounded golden fixture. |
| Missing blank row or shifted empty field | Formatter-specific blank or separator behavior | Compare original records; use a real parser if empty fields matter. |
| `column: command not found` | Utility not installed | Use bounded plain-text or AWK view; mark `column` live gate pending. |
| Line numbers skip blank lines | Default `nl -bt` | Select `-ba` for all body lines; check logical page behavior. |
| Numbering restarts or literal delimiter disappears | `nl` interpreted a logical-page marker | Inspect raw bytes; use verified GNU `-d ''` or a declared plain-text alternative. |
| Report looks correct but pipeline failed | Earlier producer failed after partial output | Check pipeline status with `pipefail`; validate before any publication. |
| Hash check fails | Source changed or manifest not matched to source | Stop. Do not regenerate manifest to hide a mismatch. Restore from known-good authorized copy if necessary. |

### 8.1 Resource and safety reasoning

- `fold` and `nl` generally operate incrementally over text, but line or segment length, implementation buffering and output expansion matter. A single enormous line can consume significant memory. No universal constant-memory guarantee is made.
- `column` may need to retain table rows and width information; avoid running it on an entire multi-gigabyte data file. Make a bounded canonical summary first using suitable tools. No runtime or memory benchmark is claimed.
- Formatting can add whitespace or LF bytes, omit/reinterpret rows, or encode invalid sequences. It is not lossless serialization. Do not feed it into machine ingestion without a specified and independently tested format.
- Terminal control characters (including escape sequences), unknown encodings and untrusted logs can mislead a human reviewer. These utilities do not provide a general terminal sanitization or secret-redaction guarantee. Use whitelisted synthetic fields and escaped/hex representations where necessary.
- Never write `fold ... > input/same.txt` or `nl ... > input/same.txt`; shell redirection may truncate the source before the program opens it. Avoid uncontrolled wildcard output, untrusted shared directories, and arbitrary shell evaluation. Use explicit owned paths and stop on unexpected collisions.
- Preserve exact NUL-delimited filename data for machine operations. A numbered or aligned filename view can be ambiguous if names contain embedded LF, whitespace or control bytes. Keep any human view explicitly escaped and separate.

### 8.2 Failure detection drill

The following producer intentionally fails with status 7 after printing some data. This is a synthetic diagnostic, not a normal data source. Do not redirect it to a final report.

```bash
(
  set -o pipefail
  (printf 'partial\n'; exit 7) | fold -w 4
  printf 'pipeline=%s stages=%s\n' "$?" "${PIPESTATUS[*]}"
)
```

Expected:

```text
part
ial
pipeline=7 stages=7 0
```

The formatter can succeed and still receive incomplete input. The `printf` captures status values before another command resets them. The enclosing diagnostic subshell ends with `printf`, so its final exit status is not the failed pipeline's status; do not use this diagnostic as a publication gate. Lesson 36 develops complete failure propagation. The correct engineering decision here is to reject the partial view rather than infer success from its appearance.

## 9. Industry applications and downstream handoff

| Discipline | Appropriate use of this lesson |
|---|---|
| Software and backend engineering | Display a short synthetic service inventory or number a bounded reproduction fixture; preserve source line identity. |
| Data engineering | Present a separately validated ETL summary; keep typed and delimited machine-readable data untouched. |
| DevOps / SRE / platform engineering | Display small operational summaries from approved, sanitized fields; do not assume a formatted log proves incident completeness. |
| ML / MLOps | Align small dataset-profile or label-count reports without changing the training data or manifest. |
| Generative AI / AI infrastructure | Present synthetic model-service error-count or latency summaries; no raw prompts, keys or personal data. Wrapping does not measure tokens or context length. |

Downstream: SC07 lesson 22 uses bytes and hex to verify what formatting actually produced; SC08 lessons 26–31 introduce format-aware parsing; SC10 lessons 34–39 extend validation, memory reasoning, failure handling, publication and provenance. Lab 04 reuses safe filename boundaries; projects 01–03 may use formatted *views* alongside canonical reports. The next Linux modules reuse inspection for authorized remote diagnostics and performance investigation. Do not re-teach distributed data processing, advanced observability or ML pipelines here.

## 10. Independent practice, assessment and mastery gate

### 10.1 Exercises (predict before execution)

1. Create a new authorized fixture containing `1234567890\n`. Wrap at width 4. Predict LF count and byte count before and after. Verify using `wc` and `od`.
2. Use `fold -s -w 6` on `red blue green\n`. Identify the preserved trailing blanks and independently write expected output bytes. Test with one word longer than the target width.
3. Build a new simple `name|jobs` table with two named services and manually calculate the total. Validate two fields and the header before creating an aligned view. If `column` is missing, record the fallback and pending live gate.
4. Number a new fixture containing a blank line and a line consisting of spaces using `-bt` and `-ba`. Explain the difference. Then add a logical-page marker and test the GNU `-d ''` option if supported.
5. Show that `grep -n` on a known three-line file finds the original line number, whereas numbering the filtered output may start from 1. Do not overwrite the original.
6. In a fresh copy of the mini-project workspace, create a deliberately malformed synthetic service input *before* computing its manifest (do not change the earlier source). Confirm the validation branch rejects it, and the final report is absent. Keep stderr/status evidence and prove the malformed fixture's hash did not change during the run.

### 10.2 Answer cues and worked reasoning

- Exercise 1: content has 10 bytes plus LF = 11; segments 4 + 4 + 2 yield 3 LF and 13 bytes. The added two LF bytes do not mean two new logical records in the source.
- Exercise 2: `red `, `blue `, `green`, each followed by LF, for the verified ASCII word-break rules; a word with no fitting blank is hard-wrapped. Verify spaces via hex, not the terminal display.
- Exercise 3: the exact counts depend on your new fixture; the independent oracle is your manual count and sum, not a second rendering of the same command.
- Exercise 4: GNU `-bt` skips truly empty body lines but not a line containing spaces. `-ba` numbers both; logical-page recognition can still reinterpret markers unless disabled.
- Exercise 5: a label assigned after filtering is a position in the new stream. Original positions must be captured before loss of context.
- Exercise 6: a validation failure is not a valid empty report. Nonzero status, final-path absence and unchanged source digest are mandatory.

### 10.3 Independent mastery task

Without copying the worked report, design a small synthetic job-count summary with three records, one known empty field in a separate diagnostic fixture, one long ASCII description and a known source line position. Define input grammar and expected totals. Produce a canonical result and a separately labelled human view. Use `fold`, `nl` and, where available, `column`. Test blank rows, delimiter mismatch, malformed row, missing file, partial producer failure and accidental output collision using only synthetic private paths. Compare to independent expected outputs and verify original hashes. Explain each command and why its success status is insufficient. No AI coding assistance during the independent demonstration; use local manuals as permitted by the module roadmap.

### 10.4 Evidence record and acceptance rubric

Record: date, OS and tool versions, locale, non-root lab confirmation, input contract, fixture sizes, expected outputs, observed stdout/stderr/exit status, hashes, negative-case disposition, correction and retest, limitations and cleanup. Do not include real credentials or environment dumps. Mark observed results separately from documentation-based or simulated expectations. Suggested scoring (a lesson-specific proposed rubric, not a replacement for the stage assessment):

| Criterion | Weight | Required evidence |
|---|---:|---|
| Conceptual distinctions | 20% | Explain bytes, cells, records, presentation and Unicode limits. |
| Command proficiency | 30% | Correctly predict and execute fold, nl and compatible column cases. |
| Independent correctness | 25% | Golden bytes/counts and source hash verification. |
| Safe handling and failures | 25% | Private input, no overwrite, failure statuses and negative tests. |

Suggested pass: at least 80% overall, at least 70% per category, all essential command demonstrations and all safety/correctness gates passed. Any silent data loss, unauthorized overwrite, source hash mismatch, misleading status or missing required utility execution blocks live mastery regardless of numerical score. If a tool is missing, conceptual study can be completed but the associated execution gate remains pending. Review failed skills and retest independently. Learner execution is not inferred from authoring tests.

## 11. Authoring verification and evidence

Reference runtime: Debian GNU/Linux 13 (trixie), GNU Coreutils 9.7 (`fold`, `nl`), Bash, C locale with C.utf8 specifically for Unicode checks. Controlled tests execute as `nobody` (ordinary UID), in temporary private directories with restricted PATH, no network, no packages installed, `pipefail`, and per-case timeout of eight seconds. The harness uses fresh equivalent synthetic inputs, not the learner's machine. The exact command behavior and limitations apply to this runtime only. The following records distinguish actual tests, calculations and pending cases.

### 11.1 Actual execution results

All 15 available Bash blocks in this lesson (including setup) ran successfully with the expected output or verified postconditions. Two blocks containing `column` commands were not run. Eight additional bounded cases passed. The malformed and collision cases deliberately returned nonzero. Exact output is represented with escaped whitespace below where material. The results were checked against separately specified expected bytes, hexadecimal tokens, statuses and filesystem conditions; this is not an exhaustive portability or behavior certification.

| Check | Status observed | Observed result / assertion |
|---|---:|---|
| Private lab setup | 0 | Six synthetic source files and initial checksum manifest created. |
| Hard wrap | 0 | `abc\ndef\n` |
| Counts | 0 | Input 1 LF / 7 bytes; output 2 LF / 8 bytes; total 3 / 15. |
| Space-aware wrap | 0 | `one two \nthree\n` |
| Space-aware hex | 0 | `6f 6e 65 20 74 77 6f 20 0a 74 68 72 65 65 0a` |
| Tab modes | 0 | `61 09 0a 62 0a`; `61 09 62 0a` |
| UTF-8 locale experiment | 0 | `c3 0a a9 0a 58 0a`; `c3 0a a9 0a`; invalid UTF-8 deliberately demonstrated. |
| Simple contract validation | 0 | `valid rows: 2\n` |
| Table alignment and separator options | Not run | `column` absent; expected output documented only. |
| Empty-field table | Not run | `column` absent; pending. |
| AWK fixed view | 0 | `service  count\napi         12\nworker       3\n` |
| Blank-line numbering | 0 | `1:a\n  \n2:b\n1:a\n2:\n3:b\n` |
| Custom numbering | 0 | `010: a\n015: b\n` |
| Logical pages | 0 | `1:first\n\n  head\n\n1:body\n\n  foot\n` |
| Disable page recognition | 0 | Seven numbered literal input lines, including all three markers. |
| Integrated report | 0 | Golden bytes matched; input hashes passed; report 45 bytes vs canonical 30 bytes; stage removed. |
| Failure demonstration | 0 (diagnostic wrapper) | `part\nial\npipeline=7 stages=7 0\n`; producer failed as intended. |

Additional checks (separate from the 17 code blocks):

| Case | Observed | Outcome |
|---|---|---|
| Invalid `fold` width 0 | status 1; no stdout; invalid width diagnostic | Pass |
| Missing `nl` input | status 1; no stdout; missing file diagnostic | Pass |
| Empty input to `nl` | status 0; empty stdout | Pass |
| Independent ASCII wrap, exercise 1 | status 0; `1234\n5678\n90\n` | Pass |
| Word wrap, exercise 2 | status 0; `red \nblue \ngreen\n` | Pass |
| Selective numbering | status 0; `1:a\n  b\n` | Pass |
| Malformed fixture, fresh manifest | status 1; validation diagnostic; final path absent; owned stage cleaned; unchanged source hashes | Pass |
| Pre-existing final output collision | status 1; file-exists diagnostic; previous bytes preserved; stage cleaned; unchanged source hashes | Pass |

A final separate checksum verification also passed in the successful workspace. Multiple command blocks contain multiple demonstrations; the count above is per block, not per utility invocation. All checks are bounded and local. No real production input, paid compute, installation, workload benchmark, terminal TTY rendering, BSD/BusyBox, WSL or native Windows compatibility test was performed. `column` exit statuses, empty-row behavior, rendered padding and version-dependent options are still documentation-based for this lesson.

### 11.2 Calculation verification and correction/re-review

- `abcdef\n`: 7 bytes; `abc\ndef\n`: 8 bytes; input one LF, output two. Verified with `wc`.
- `one two three\n`: 3+1+3+1+5+1 = 14 bytes; result 15. Verified wrap bytes by `od`.
- `service|count\napi|12\nworker|3\n`: 14+7+9=30 bytes. Fixed formatted view: three lines of 8+1+5+1=15 bytes each, total 45. Verified by filesystem byte size and byte comparison. Totals: 12+3=15 counts (manual arithmetic, no production metric).
- Numbering: 10 then 10+5=15, observed zero-padded display.
- Exercise 1: 10+1=11 input bytes, 10+3=13 output bytes. Verified exact output.
- Corrected the roadmap-level implication that `-b` is GNU-specific: POSIX specifies the short option. Documented GNU 9.7's byte-splitting behavior after execution instead of claiming locale alone guarantees Unicode safety. Added logical-page marker handling to prevent treating `nl -ba` as unconditional physical indexing. Tested separate `-d ''` behavior. Used a separate fixed-layout view and collision-rejecting publication, and tested both positive and negative cases. No failed assertions remain in the recorded available checks.

## 12. Technical source register

Research performed for this lesson on 2026-12-05. These are external technical references, not substitute curriculum sources. Read matching local manuals before relying on implementation-specific options. The sources were retrieved as web pages or search extracts; this is targeted cross-checking, not full exhaustive review of all documentation or all releases.

| ID | Source and relevance | Verification boundary |
|---|---|---|
| S1 | [GNU Coreutils manual](https://www.gnu.org/software/coreutils/manual/coreutils.html) — formatting and common utilities | Search extracts; individual current fold/nl chapter URLs failed retrieval. |
| S2 | [GNU Coreutils 8.26 manual source, Debian Sources](https://sources.debian.org/src/coreutils/8.26-3/doc/coreutils.texi) — fold width, blanks, controls and byte mode | Relevant opened section; historical manual, corroborated by local 9.7 execution. |
| S3 | [POSIX fold(1p), Linux man-pages mirror](https://man7.org/linux/man-pages/man1/fold.1p.html) — short flags, text-input assumptions, locale, status | Opened; normative model differs from observed GNU 9.7 multibyte behavior. |
| S4 | [Unicode UTF FAQ](https://www.unicode.org/faq/utf_bom.html) and [UAX #11 East Asian Width](https://unicode.org/reports/tr11/) — encoding size and width distinctions | Search extracts; no exhaustive grapheme/rendering specification review. |
| S5 | [util-linux 2.41.3 upstream column manual source](https://kernel.googlesource.com/pub/scm/utils/util-linux/util-linux/%2B/refs/tags/v2.41.3/text-utils/column.1.adoc) — list and table modes, separators, width | Opened tagged source; not an installed version. |
| S6 | [column(1), Linux manual page](https://man7.org/linux/man-pages/man1/column.1.html) — options, history, invalid sequences and empty lines | Opened; newer manual, live execution pending. |
| S7 | [Debian trixie column(1)](https://dyn.manpages.debian.org/trixie/bsdextrautils/column.1.en.html) — distro packaging and options | Search extract, 2.41 manual. |
| S8 | [Debian trixie bsdextrautils package file list](https://packages.debian.org/trixie/i386/bsdextrautils/filelist) — includes column binary | Search extract, i386 package; verify local distribution/architecture. |
| S9 | [GNU historical nl manual](https://ftp.gnu.org/old-gnu/Manuals/coreutils-4.5.4/html_node/coreutils_11.html) — page delimiters and numbering mechanism | Opened; use current local options instead of historical long names. |
| S10 | [Debian bookworm GNU nl(1)](https://manpages.debian.org/bookworm/coreutils/nl.1.en.html) — defaults, options and empty delimiter extension | Opened 9.1 manual; local GNU 9.7 tests corroborate selected behavior. |
| S11 | [POSIX nl(1p)](https://man7.org/linux/man-pages/man1/nl.1p.html) — numbering filter and logical pages | Search extract; GNU extension not assumed portable. |
| S12 | [GNU Bash pipeline manual](https://www.gnu.org/software/bash/manual/html_node/Pipelines.html) and [Bash Reference Manual](https://www.gnu.org/software/bash/manual/bash.html) — pipeline return status and PIPESTATUS | Search extracts and executed failure drill. |
| S13 | [GNU ln documentation in Coreutils manual](https://www.gnu.org/software/coreutils/manual/coreutils.html) and [Debian ln(1)](https://manpages.debian.org/testing/coreutils/ln.1.en.html) — hard links, absent destination and `-T` | Search extracts and controlled success/collision tests. |

Cross-verification: fold GNU documentation vs POSIX plus local tests; nl GNU and Debian vs POSIX plus local tests; column tagged upstream source vs current and distro manual, with live checks pending. Section 7's hard-link semantics were checked against S13 and execution; section 8.2 uses S12 and recorded statuses. No claim that every source is fully read, every implementation verified or every edge case executed. Recheck versions, documentation and actual behavior if the learner's environment differs. Source-verification requirements for unrelated later lessons are not satisfied by this lesson.

## 13. Mandatory review and quality assurance

The attached prompt's 76 criteria were evaluated for applicability to File 21. The full module-roadmap obligations are not re-executed here; the user's direct request restricts scope to File 21. See the following lesson-specific review and the full criterion disposition register. A bounded pass means only the stated tested or structural evidence; a conditional result prevents unconditional freeze when the applicable verification is mandatory. An out-of-scope result is not a claim of passing the corresponding module-level gate.

| Lesson-specific criterion | Status | Evidence or unresolved issue |
|---|---|---|
| Target file, exact tree and numbering | Structural pass | Three module trees exactly match; filename/path preserved. |
| Prerequisites and downstream links | Addressed; conditional upstream bodies | §1 and §9; actual populated prerequisite and policy files unavailable. |
| Beginner-to-advanced teaching and diagrams | Addressed | §§2–6, stepwise syntax, trace examples and calculations. |
| `fold` correctness | Bounded pass | ASCII, tabs, blanks, invalid width and observed Unicode behavior. |
| `nl` correctness | Bounded pass | Blank lines, options, page delimiters, missing/empty input and selective numbering. |
| `column` correctness | Conditional | Multiple authoritative sources; actual binary unavailable. |
| Output correctness and integrity | Bounded pass | Independent golden bytes, `wc`, `od`, `cmp`, SHA-256 and report checks. |
| Pipeline failure and publication | Bounded pass | Diagnostic failure statuses, malformed input rejection, collision protection. No crash guarantee. |
| Security and cost safety | Addressed / bounded pass | Synthetic local files, ordinary UID, private workspace, bounded execution; no installations. |
| Portability and Unicode | Conditional | GNU 9.7 only executed; no multi-platform tests; differences explicitly recorded. |
| Practical exercises and mastery | Addressed; learner pending | §10; no claim of learner mastery. |
| Authoritative verification | Conditional | Targeted multi-source checks; full exhaustive source and optional tool validation not completed. |
| Structural and scope management | Structural pass | One requested lesson generated; no other lesson created. |

### 13.1 Prompt criteria disposition register

| # | Original review criterion | Disposition for File 21 | Basis |
|---:|---|---|---|
| 1 | Instruction compliance | Conditional | §1, §13; lesson scope only, freeze conditions remain |
| 2 | Curriculum alignment | Conditional | §1 and §9; exact subtree, upstream bodies unavailable |
| 3 | Project tree coverage | Structural pass | §1; one target file and exact matching tree |
| 4 | Topic completeness | Conditional | §§4–6; column live checks pending |
| 5 | Technical accuracy | Conditional | §§11–12; tested subset and documented limitations |
| 6 | Source verification | Conditional | §12; targeted authoritative cross-checks, not exhaustive |
| 7 | Learning sequence | Addressed | §§1–10 progressive progression |
| 8 | Beginner accessibility | Addressed | §§2–6 simple examples |
| 9 | Technical depth | Addressed | §§4–8 operational trade-offs |
| 10 | Text and binary data accuracy | Addressed | §2 and §4.6 |
| 11 | Character encoding accuracy | Conditional | §4.6 Unicode boundary; version-specific test |
| 12 | Data-volume calculation accuracy | Bounded pass | §11.2 independent counts |
| 13 | Large-file inspection | Deferred / outside target | Owned by another lesson, lab, project or module-level deliverable; no pass claimed |
| 14 | Grep accuracy | Deferred / outside target | Owned by another lesson, lab, project or module-level deliverable; no pass claimed |
| 15 | Regular expression accuracy | Deferred / outside target | Owned by another lesson, lab, project or module-level deliverable; no pass claimed |
| 16 | Shell quoting accuracy | Addressed | §3 and quoted operands in §§4–7 |
| 17 | Ripgrep accuracy | Deferred / outside target | Owned by another lesson, lab, project or module-level deliverable; no pass claimed |
| 18 | Field-extraction accuracy | Addressed | §5 parser boundary; cut prerequisite only |
| 19 | Dataset combination accuracy | Deferred / outside target | Owned by another lesson, lab, project or module-level deliverable; no pass claimed |
| 20 | Sorting accuracy | Deferred / outside target | Owned by another lesson, lab, project or module-level deliverable; no pass claimed |
| 21 | Locale-dependent behavior | Conditional | §4.6 C and C.utf8, no cross-platform test |
| 22 | Deduplication accuracy | Deferred / outside target | Owned by another lesson, lab, project or module-level deliverable; no pass claimed |
| 23 | Character transformation | Deferred / outside target | Owned by another lesson, lab, project or module-level deliverable; no pass claimed |
| 24 | Sed accuracy | Deferred / outside target | Owned by another lesson, lab, project or module-level deliverable; no pass claimed |
| 25 | Safe file editing | Addressed | §3 and §7; no in-place edits |
| 26 | AWK processing accuracy | Deferred / outside target | Owned by another lesson, lab, project or module-level deliverable; no pass claimed |
| 27 | AWK transformation accuracy | Bounded pass | §5.5 fixed AWK view and §7 |
| 28 | Aggregation accuracy | Deferred / outside target | Owned by another lesson, lab, project or module-level deliverable; no pass claimed |
| 29 | Bulk-processing accuracy | Deferred / outside target | Owned by another lesson, lab, project or module-level deliverable; no pass claimed |
| 30 | Filename-handling safety | Addressed | §8; NUL data not rendered for machine use |
| 31 | Stream splitting and formatting | Conditional | §§4–6; fold/nl tested, column not executed; splitting deferred to 20 |
| 32 | Binary inspection accuracy | Deferred / outside target | Owned by another lesson, lab, project or module-level deliverable; no pass claimed |
| 33 | Encoding-conversion accuracy | Deferred / outside target | Owned by another lesson, lab, project or module-level deliverable; no pass claimed |
| 34 | Base64 accuracy | Deferred / outside target | Owned by another lesson, lab, project or module-level deliverable; no pass claimed |
| 35 | Line-ending normalization | Deferred / outside target | Owned by another lesson, lab, project or module-level deliverable; no pass claimed |
| 36 | CSV and TSV accuracy | Addressed | §5.4 quoted CSV counterexample; full parser deferred |
| 37 | Structured CSV parsing | Deferred / outside target | Owned by another lesson, lab, project or module-level deliverable; no pass claimed |
| 38 | JSON format accuracy | Deferred / outside target | Owned by another lesson, lab, project or module-level deliverable; no pass claimed |
| 39 | Jq processing accuracy | Deferred / outside target | Owned by another lesson, lab, project or module-level deliverable; no pass claimed |
| 40 | JSONL processing accuracy | Deferred / outside target | Owned by another lesson, lab, project or module-level deliverable; no pass claimed |
| 41 | YAML processing accuracy | Deferred / outside target | Owned by another lesson, lab, project or module-level deliverable; no pass claimed |
| 42 | Yq implementation compatibility | Deferred / outside target | Owned by another lesson, lab, project or module-level deliverable; no pass claimed |
| 43 | Compressed-stream processing | Deferred / outside target | Owned by another lesson, lab, project or module-level deliverable; no pass claimed |
| 44 | Log-processing accuracy | Deferred / outside target | Owned by another lesson, lab, project or module-level deliverable; no pass claimed |
| 45 | Data-validation accuracy | Bounded pass | §7 narrow fixture validation and negative case |
| 46 | Data-transformation correctness | Bounded pass | §11 golden view and original hash; not general transformation validation |
| 47 | Streaming and memory behavior | Addressed | §8.1 resource reasoning; no benchmarks |
| 48 | Pipeline failure handling | Bounded pass | §8.2 and §11 failure drill |
| 49 | Safe output publication | Bounded pass | §7 absent-target hard-link exercise; rename lesson deferred |
| 50 | Idempotency and reproducibility | Addressed | §7 fixed golden view; rerun requires fresh workspace; full idempotency deferred |
| 51 | Large-data processing | Deferred / outside target | Owned by another lesson, lab, project or module-level deliverable; no pass claimed |
| 52 | Data provenance accuracy | Addressed | §10 evidence record, full manifests deferred |
| 53 | Data-integrity verification | Bounded pass | §7 and §11 independent bytes, hashes and counts |
| 54 | ETL project accuracy | Deferred / outside target | Owned by another lesson, lab, project or module-level deliverable; no pass claimed |
| 55 | ML dataset profiling | Deferred / outside target | Owned by another lesson, lab, project or module-level deliverable; no pass claimed |
| 56 | AI inference log-analysis project | Deferred / outside target | Owned by another lesson, lab, project or module-level deliverable; no pass claimed |
| 57 | Command and pipeline verification | Conditional | §11; 15 blocks run, 2 pending |
| 58 | Platform compatibility | Conditional | §§3–6; GNU/Linux only tested |
| 59 | Troubleshooting methodology | Addressed | §8 troubleshooting table |
| 60 | Evidence integrity | Addressed | §11 evidence classification |
| 61 | Practical applicability | Addressed | §§7, 9–10 |
| 62 | Practical safety and accessibility | Conditional | §3 private non-root; missing column alternative |
| 63 | Data protection | Bounded pass | §11 unchanged hashes and collision rejection |
| 64 | Security and privacy | Addressed | §§3, 8 synthetic data and escaped inspection |
| 65 | Redaction correctness | Deferred / outside target | Owned by another lesson, lab, project or module-level deliverable; no pass claimed |
| 66 | Resource and cost awareness | Addressed | §3 and §8.1; no benchmarks or spend |
| 67 | Laboratory coverage | Addressed | §9 Lab 04 handoff; full lab not generated |
| 68 | Practical project coverage | Addressed | §9 project handoffs and §7 mini-project; full projects deferred |
| 69 | Supporting document coverage | Addressed | §10 evidence and notes; separate support files deferred |
| 70 | Prerequisite management | Conditional | §1 diagnostic and prerequisite body limitation |
| 71 | Scope management | Addressed | §1 and §9 scope boundary |
| 72 | Learning outcomes | Addressed | §1.2 outcomes |
| 73 | Assessment coverage | Addressed | §10 exercises, rubric and independent task |
| 74 | Industry relevance | Addressed | §9 industry use cases |
| 75 | Structural consistency | Structural pass | §1 exact tree and target path |
| 76 | Objective fulfillment | Conditional | §13–14; lesson candidate not frozen |

## 14. Finalization, freeze status and next scheduled file

**Deliverable:** `21-fold-column-nl-and-readable-output.md` — reviewed candidate, suitable for study with explicit verification limits. **Unconditional freeze: WITHHELD.** The applicable live `column` checks remain unexecuted, cross-platform behavior and full primary-source verification remain conditional, and the precise upstream reference `Computer_Fundamentals(2).md` plus populated governance/previous-lesson bodies are unavailable. The supplied roadmap itself has an outstanding unconditional freeze. Do not describe this file or the module as approved, fully verified or frozen under the attached strict acceptance standard. Learner execution remains pending.

To resolve: use an authorized compatible environment with `column`; record its version and exact outputs/statuses for table mode, custom separators, empty fields, blank lines and malformed/delimiter-mismatch inputs, verify source hashes and negative tests; reconcile upstream references and outstanding applicable source/platform checks. Re-review the candidate after any correction with explicit authorization.

**Next scheduled file (22/59), subject to freeze requirements and explicit instruction:**

```text
03-Linux-Text-and-Data-Processing/
└── SC07-Binary-Inspection-Encoding-and-Normalization/
    └── 22-strings-od-xxd-and-hexdump-binary-inspection.md
```

No subsequent file has been generated.
