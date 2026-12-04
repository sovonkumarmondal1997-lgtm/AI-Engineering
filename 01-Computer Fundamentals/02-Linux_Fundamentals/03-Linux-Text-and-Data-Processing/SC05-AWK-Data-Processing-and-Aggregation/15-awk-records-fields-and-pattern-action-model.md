# AWK: Records, Fields, and the Pattern–Action Model

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `03-Linux-Text-and-Data-Processing/`  
**Subcategory:** `SC05-AWK-Data-Processing-and-Aggregation/`  
**File:** `15-awk-records-fields-and-pattern-action-model.md`  
**Version:** 1.0 — reviewed learning candidate  
**Suggested study time:** 3–5 hours, including independent practice (adjust to mastery).

## 1. Purpose, prerequisites and learning outcomes

AWK is a programming language for examining and processing text records. The name comes from its original authors, Aho, Weinberger and Kernighan. Unlike a command that simply selects matching lines or fixed columns, AWK can read each record, inspect its fields, evaluate conditions and execute instructions. It is particularly useful for small, local, well-defined data-processing tasks where the input grammar is known.

You have already studied bytes and encoding, `wc`, `head`, `tail`, `grep`, regex, `cut`, sorting, deduplication, `tr` and `sed`. This lesson joins these skills into a programmable record-processing model. It is not a lesson on advanced AWK arithmetic or aggregation, general CSV parsing, SQL, distributed processing or Python application development.

Before starting, revise:

| Prerequisite | What you must be able to do |
|---|---|
| [File 01](../SC01-Text-Data-Fundamentals-and-File-Inspection/01-text-binary-files-newlines-encodings-and-locale.md) | Explain bytes, LF, CRLF and encoding versus locale. |
| [File 02](../SC01-Text-Data-Fundamentals-and-File-Inspection/02-wc-line-word-byte-counts-and-data-volume.md) | Distinguish newline and record counts. |
| [File 06](../SC02-Search-Pattern-Matching-and-Regular-Expressions/06-regular-expressions-anchors-classes-groups-and-quantifiers.md) | Explain ERE, anchors and character classes. |
| [File 08](../SC03-Field-Extraction-Joins-Sorting-and-Deduplication/08-cut-delimiters-fields-and-character-ranges.md) | Explain literal delimiter splitting and empty fields. |
| [File 13](../SC04-Text-Transformation-and-Stream-Editing/13-sed-addresses-substitution-and-stream-editing.md) | Explain sed's cycle and standard output. |
| `01-Linux-Fundamentals-and-Command-Line/` | Quote arguments, redirect streams, capture exit statuses and explain `pipefail`. |
| `02-Linux-Filesystem-and-System-Administration/` | Use a private workspace, inspect paths and verify hashes. |

Entry diagnostic: without executing a command, identify the three fields of `a:x:10`, explain why `a::10` has an empty second field, distinguish a blank line from an empty file, and explain why a quoted comma defeats naive CSV splitting. Predict what the shell does to `$1` inside double quotes. If you cannot answer, revisit the relevant prerequisite before proceeding.

By the end you should be able to trace the AWK interpreter's default input loop; write a pattern–action rule; distinguish records and fields; choose FS and RS; use `$0`, `$1`, `$NF`, NR, FNR, NF, OFS and ORS; explain BEGIN and END; print selected records and fields from files and stdin; recognize string/numeric coercion; detect invalid record shapes; and independently verify outputs and execution status. You should be able to explain why an exit status of zero alone is not evidence of correct extraction.

## 2. Where AWK fits in the Linux toolkit

| Tool | Appropriate use | Boundary |
|---|---|---|
| `grep` | Select lines based on patterns | Not a structured field parser by default. |
| `cut` | Extract fields from simple known delimiters or byte positions | Limited conditional processing; does not parse arbitrary CSV. |
| `tr` | Map, delete or squeeze characters | No record-level conditions. |
| `sed` | Address and rewrite text streams | A different execution model; field-oriented logic can be cumbersome. |
| `awk` | Apply rules and actions to records and fields | Delimiter splitting is not general format parsing. |
| Format-aware CSV/JSON/YAML parser | Interpret the format's grammar | Still needs application-specific validation. |

Example problem: a synthetic telemetry file has service, region and latency columns, separated by colons. You want the first and third fields from records with the region `east`. `cut` can extract columns, but AWK can check the region and extract the columns in one program. AWK is not always faster: measure comparable workloads and choose the simplest correct tool.

AWK is an interpreted domain-oriented language, not merely a collection of flags. It has variables, expressions, regular expressions, rules, functions and arrays. The interpreter parses the program and executes it over inputs; implementations may compile expressions to internal instructions or use other strategies. Do not assume all implementations share the same internal representation. This lesson focuses on the observable execution model, not a particular implementation's virtual machine.

## 3. The pattern–action model

The general form is:

```text
awk [options] 'pattern { action }' [file operands...]
awk [options] -f program.awk [file operands...]
```

The single quotes are shell syntax; AWK receives the program as one argument without those quotes. AWK braces delimit the action. The pattern can be omitted (apply to every record); an omitted action on an ordinary pattern is equivalent to printing the whole record. BEGIN and END require actions. Multiple rules can occur on separate lines; several statements inside an action can be separated by semicolons or suitable newlines. Prefer readable multi-line scripts for anything beyond a simple inspection.

Conceptual execution:

```text
shell: parse command, preserve quoted AWK program, open redirections
                      |
                      v
              AWK: parse program/options
                      |
                    BEGIN             (once, before ordinary input loop)
                      |
                open input source
                      |
             read next record via RS <-----------------------+
                      |                                      |
                      v                                      |
          set $0, NR, FNR; determine fields via FS            |
          $1, $2, ... $NF; NF                                |
                      |                                      |
              test rule 1 -> if true, action 1               |
                      |                                      |
              test rule 2 -> if true, action 2               |
                      |                                      |
                   ...                                       |
                      +---- more records / next file --------+
                      |
              normal end of all input
                      |
                     END              (once, normal completion)
                      |
               exit status + streams
```

Field splitting may be performed lazily by an implementation; the logical field values are associated with the record. Ordinary rules are visited in source order, not an exclusive if/else chain. A later rule sees changes made by an earlier rule to the current record, fields or variables. `next` skips remaining rules for the current input record and begins processing the next record. `exit` ends ordinary processing and normally runs END actions; fatal errors may prevent END from running. An END report is not proof that every input was consumed (an explicit `exit` can stop early). A program with only BEGIN actions and no input-reading operation need not read input at all.

Trace two rules on `a:x:10` and `b:y:20` with FS set to colon:

```text
rule 1: $2 == "x" { print $1 }
rule 2: NF == 3   { print $3 }

record 1 -> fields a, x, 10 -> rule 1 true: a -> rule 2 true: 10
record 2 -> fields b, y, 20 -> rule 1 false -> rule 2 true: 20
output: a LF 10 LF 20 LF
```

Both rules run on record 1. If the action changes `$2`, subsequent rules can observe the new value. If rule 1 executes `next`, rule 2 is skipped for that record. A regex pattern `/ERROR/` tests the current whole record, while `$2 ~ /ERROR/` tests field 2. AWK normally uses extended regular expressions (ERE), not grep's default BRE; do not assume PCRE features such as look-around or regex backreferences are available. An exact string comparison `$2 == "ERROR"` is usually clearer for an enumerated field.

## 4. Records, fields, and built-in variables

A record is the unit passed through the rule loop. With default RS a newline-terminated input line becomes one record without its terminating LF. A field is a portion of a record defined by the splitting rules. Fields are one-based; `$0` is the entire current record, not field number zero in a schema.

```text
input bytes: a : x : 1 0 LF
             |   |   |        RS removes the LF boundary
record $0:   a : x : 1 0
FS = ":"      |   |    |
fields:      $1  $2   $3
values:       a   x   10
NF = 3, $NF = 10
```

| Variable | Default / meaning | Example |
|---|---|---|
| `$0` | Entire current record, initially as read without its record separator | `a:x:10` |
| `$1`, `$2`, ... | Fields from index 1 upward | `$2` is `x` |
| `$NF` | Field indexed by the current NF | `10` when NF is 3; guard NF > 0 first |
| `NF` | Number of fields in current record | 3 |
| `NR` | Record ordinal across ordinary input files | 4 after four records |
| `FNR` | Record ordinal in current input file | 1 at first record of each nonempty file |
| `FILENAME` | Current file name during ordinary processing | `input/a.txt` |
| `FS` | Input field separator; default single space (special rule) | `:` |
| `RS` | Input record separator; default LF | `;` for declared semicolon-framed data |
| `OFS` | Output field separator for comma-separated `print` arguments; default space | tab or `\|` |
| `ORS` | Output record terminator appended by `print`; default LF | LF or `;` |

`$NF` is dynamic field selection. `$NR` is not the record number: it selects the field whose number is NR. `NF` is not `$NF`. In a record with no fields, NF is 0, and `$NF` resolves to `$0`; do not use it as evidence that a last field exists. `$(i)` is the field whose index is computed by expression `i`; use parentheses when needed for clarity. Reading a positive field index greater than NF returns an empty string, which can be converted to numeric zero; this does not make the field present. A negative field index is invalid for this lesson and can fail. Do not manually assign to NR/FNR to disguise record counts.

If the ordinary input loop reads a blank line, that is one record, usually with NF=0. An empty file supplies no ordinary records. An unterminated final line is treated as a record by the tested mawk runtime, even though `wc -l` does not count a newline for it; POSIX text-file assumptions do not guarantee this edge case on every system. CRLF input read with RS=LF retains the CR as part of `$0` and potentially the last field. A BOM can be part of the first field. Neither is automatically normalized by basic AWK. Inspect and validate bytes first rather than stripping characters without a data contract.

## 5. Field separator rules: whitespace, delimiters and regex

### 5.1 Default whitespace splitting

The default FS is exactly one space, which is a special setting: runs of separating blanks (space and tab, and newline within records under the default splitting rule) are treated as a delimiter and leading/trailing separating whitespace is ignored. Thus `  a   x<TAB>10  ` has three fields. This differs from `cut -d ' '`, which treats each individual space as a separator. It also differs from an arbitrary regex separator such as `[ ]+` in its handling of leading/trailing delimiters and tabs. Do not equate default FS with every Unicode whitespace character or assume CR is removed.

### 5.2 Explicit single-character delimiter

Set `-F ':'` or `BEGIN { FS=":" }` before reading records. For a single non-space separator, use a literal character. Adjacent separators mark empty fields, and leading/trailing separators can produce empty fields. A record without the separator has one field if nonempty. An empty record has NF=0 in the tested environment.

| Input | FS | NF | Fields |
|---|---|---:|---|
| `a:x:10` | `:` | 3 | `a`, `x`, `10` |
| `a::10` | `:` | 3 | `a`, empty, `10` |
| `:x:` | `:` | 3 | empty, `x`, empty |
| `::` | `:` | 3 | empty, empty, empty |
| `a` | `:` | 1 | `a` |
| empty record | `:` | 0 | no fields |

A single-character separator such as `.` or `|` is treated literally under ordinary FS rules, despite its meaning as a regex operator elsewhere. Use `-F '[|:]'` when the input contract intentionally allows either delimiter. Do not use a regex that collapses adjacent delimiters (`:+`) when empty fields are significant. For example, `a::10` with `FS=":+"` has two fields, not three. A bracket class such as `[,:]` matches one comma or colon, not a quoted CSV field. A longer string separator is normally an ERE. Be careful with two levels of escaping in a string containing an ERE: AWK first reads the string, then the regex engine reads its contents. Prefer simple bracket expressions and test representative inputs.

`FS=""` is not a portable way to split into individual characters; POSIX.1-2017 leaves it unspecified. GNU AWK provides character splitting, and mawk's character handling depends on its implementation. Do not use it for Unicode grapheme extraction. Choose a known byte/character contract and verify local behavior.

### 5.3 Input versus output formatting

FS determines input field boundaries. OFS determines the separator when `print` has multiple expressions separated by commas. ORS is appended after each `print` statement. `print $1, $3` is not the same as `print $1 $3`: the latter concatenates without OFS. `print` or `print $0` prints the current whole record followed by ORS, even when OFS differs from FS. `print` with no arguments is equivalent to printing `$0` in ordinary record processing. For exact formatting later, `printf` gives more control and does not automatically append OFS or ORS; detailed formatting belongs to File 16.

Setting OFS does not change the original input or immediately change `$0`. Assigning to an existing field reconstructs `$0` by joining fields using OFS; assigning to `$0` causes fields/NF to be recalculated using the field-splitting rules. Setting a positive field beyond NF can create empty intervening fields and increase NF. These operations affect the interpreter's current in-memory record, not the original file unless you separately write/replace it. Preserve data semantics before modifying fields; do not use `$1=$1` as a universal normalization technique. It can discard input separator spacing and change byte identity. Set FS before reading the intended records (with -F, -v FS or BEGIN); do not rely on changing FS halfway through a record to resplit it. Use explicit parsing if the grammar changes.

## 6. Record separators and physical versus logical records

RS defaults to LF; ORS defaults to LF. You can select a single alternative record separator with a known grammar, such as `RS=";"`. A final delimiter terminates the final record and need not introduce an extra empty record; test the exact data contract. For multiline records, POSIX has paragraph mode (`RS=""`) based on blank-line separation, with special newline-as-field-separator rules. mawk documents a difference from POSIX for newline field handling in paragraph mode with non-default FS. GNU AWK and mawk also support regex-valued RS; do not assume it is portable POSIX. GNU AWK exposes `RT` (matched record terminator); this is not a portable replacement for RS. Use only simple single-character RS for mandatory alternate framing here.

```text
input: a:10;b:20;c:30;
RS = ";"; FS = ":"
record 1 = a:10   -> a,10
record 2 = b:20   -> b,20
record 3 = c:30   -> c,30
```

This is valid only when semicolon cannot occur as data in a field. A format with escaped or quoted record separators requires a parser that understands those boundaries. A pipe is a byte stream, not an AWK record queue; AWK reconstructs records from the byte stream according to RS. A producer may fail after writing apparently valid records. A successful consumer cannot establish that the producer completed.

## 7. BEGIN, ordinary rules and END

BEGIN is useful for configuring FS/OFS/RS/ORS, defining constants and printing a header. Multiple BEGIN blocks run in source order. END is useful for emitting a footer or simple inspection counters after the ordinary input loop; multiple END blocks also run in source order. Do not depend on NF, `$0` or FILENAME before reading an actual record; behavior in special blocks and empty-input cases can differ across versions. With default input processing, NR is initially zero. Use `NR` at END for a simple count of records encountered, not a guarantee that the data is valid. A file with no data can still trigger BEGIN and END. A file with a header has at least one physical record but may have zero data rows.

An example header and footer:

```text
BEGIN { FS=":"; OFS="|"; print "service", "value" }
{ print $1, $3 }
END { print "records", NR }
```

These rules output a header, selected columns and an inspection count. A machine-readable data file should not mix unrelated footer rows into the declared data schema: keep counts in a separate report or clearly define a diagnostic format. In this lesson outputs that mix record types are labeled human inspection views. The next lesson teaches validated calculations; File 17 teaches group-level summaries.

## 8. Command-line interfaces and safe shell interaction

| Invocation pattern | Purpose |
|---|---|
| `awk '{print $1}' input/a.txt` | Run one ordinary rule. |
| `awk -F ':' '{print $1,$3}' input/a.txt` | Select input delimiter. |
| `awk -v OFS='\|' -F ':' '{print $1,$3}' input/a.txt` | Set output delimiter before BEGIN. |
| `awk -f input/inspect.awk input/a.txt` | Load a trusted static program from a file. |
| `awk -F ':' '{print $1}' < input/a.txt` | Read stdin using shell redirection. |
| `awk -F ':' '{print $1}' input/a.txt input/b.txt` | Process two files in the listed order. |
| `awk -v wanted=x -F ':' '$2 == wanted {print $1}' input/a.txt` | Pass a simple trusted string as a variable. |

Do not use double quotes around an AWK program containing `$1`: the shell can expand it to a shell positional argument. Do not build executable program text by interpolating user data or file contents. Pass bounded, validated values as `-v name=value` and use a string equality test when the goal is literal matching. `-v` can interpret AWK escape sequences in values; for arbitrary backslash-containing values, define an appropriate data-passing contract and test it. A dynamic regex still interprets regex syntax; passing a value via `-v` does not make it literal. Avoid executing unreviewed AWK scripts: AWK can open files, redirect output and invoke commands (not required here). Use known file paths such as `./input/a.txt` to avoid option-like operands or bare `name=value` being interpreted as assignments. Quoting protects argument boundaries but does not change AWK's interpretation of `name=value` operands. An assignment operand after the program occurs as that operand is reached; `-v` assigns before BEGIN. Do not specify both `-F` and `-v FS=...` in the same invocation; their precedence is not a useful portable contract.

Standard output is for selected records; diagnostic output belongs on stderr. `awk` can exit successfully while emitting no records: a nonmatching pattern is not a utility failure. Missing/unreadable inputs, invalid programs, I/O failures or deliberate `exit` can give nonzero statuses. Exact error status values vary; capture them, report them and distinguish valid emptiness from an input or validation failure. Do not rely on `set -e` alone; use explicit checks, `pipefail` and independent output verification.

## 9. Strings, numbers and type-preserving inspection

AWK variables are dynamically typed. A field read from input may have string properties and numeric-string properties, depending on its contents and implementation. A variable may be initialized implicitly (empty string / numeric zero in context). String concatenation, arithmetic and comparisons may cause conversion. It is therefore unsafe to interpret a value as numeric merely because AWK accepts arithmetic on it.

| Input field | String as read | Typical numeric conversion in the tested C-locale runtime |
|---|---|---|
| `001` | `001` | 1 |
| `12` | `12` | 12 |
| `12ms` | `12ms` | 12 |
| `bad` | `bad` | 0 |
| empty field | empty | 0 |

`print $1` can preserve input spelling like `001`; `print $1+0` intentionally converts it. A malformed token `12ms` may be converted to its numeric prefix; `bad` may become zero, indistinguishable in a numeric report from genuine zero. Numeric-looking strings and typed string constants may compare differently; choose explicit textual or numeric semantics. For identifier equality where leading zeros are significant, compare a nonnumeric prefixed string (`("id:" $1) == ("id:" wanted)`), not a numeric conversion. This avoids treating `001` and `1` as the same ID. Before arithmetic, establish a grammar, check NF and required fields, validate whole-field numeric syntax, bounds and units. Avoid assuming exact arithmetic for unbounded integers or decimals. Standard implementations typically use floating-point numeric representations; precision and extensions vary. Do not use AWK numeric conversion as a substitute for exact currency or identifier handling. File 16 develops arithmetic, filtering and formatting; File 17 handles grouped aggregation and memory implications.

## 10. Laboratory admission and fixture preparation

Use a dedicated Bash session on an authorized Linux VM, native Linux or WSL guest filesystem. A non-root container is acceptable if the workspace and tools are isolated. No root access, package installation, paid compute or production logs are required. Do not run examples in a shared or attacker-writable repository. Use synthetic data only; never disclose secrets, credentials or real inference payloads. Choose an authorized private writable parent. Check available storage, inodes and memory; use a maximum of 1 MiB fixtures, 10 MiB scratch, and a 10-second bound for each test in a suitably limited environment. `timeout` can bound elapsed time, not all resource use; use a separate shell/sandbox with OS resource limits for untrusted workloads. If setup fails, stop. All code blocks marked `bash` are guided blocks G01–G12, to be run sequentially in the same dedicated shell; expected outputs are illustrative for the stated runtime, with no claim about your actual execution. Use no user data. The authoring environment test evidence is separate.

### G01 — Create a new private lab and immutable inputs

The first block sets up a fresh workspace. Do not rerun it in an existing workspace. Use ordinary user permissions and known local commands. It exits the dedicated lab shell if admission fails. Run `awk -W version` for mawk and `gawk --version` for GNU AWK if present; versions differ. `df -h .`, `df -i .` and `free -m` may be used separately for admission (inspect locally; do not paste host details). The lab assumes GNU Linux `sha256sum`, `mktemp`, `cmp`, and `od`; use the local equivalents only after validation.

```bash
# G01
if [ "$(id -u)" -eq 0 ]; then printf 'Non-root lab required\n' >&2; exit 1; fi
for tool in id awk mktemp mkdir sha256sum cmp wc od grep rm cat mv df free timeout; do
  command -v "$tool" >/dev/null || exit 1
done
umask 077
lab=$(mktemp -d ./awk-records-lab.XXXXXX) || exit 1
cd -- "$lab" || exit 1
export LC_ALL=C
set -o pipefail
mkdir input output || exit 1
printf 'a:x:10\nb:y:20\n' > input/fields.txt || exit 1
printf '  a   x\t10  \n b\t y  20\n' > input/space.txt || exit 1
printf 'a::10\n:x:\n::\nsolo\n\n' > input/edges.txt || exit 1
printf 'a:x:10\nb:y:20\n' > input/a.txt || exit 1
printf 'c:x:30\n' > input/b.txt || exit 1
: > input/empty.txt || exit 1
printf 'a:1;b:2;c:3;' > input/framed.txt || exit 1
printf '001:12\n002:12ms\n003:bad\n004:\n' > input/values.txt || exit 1
printf 'a:x:10\nb:y:20' > input/no-lf.txt || exit 1
printf 'a:x:10\r\n' > input/crlf.txt || exit 1
printf 'id,name\n1,"Doe, Jane"\n2,"two\nlines"\n' > input/quoted.csv || exit 1
printf 'a:x:10\nb::20\nsolo\n' > input/invalid.txt || exit 1
printf 'BEGIN { FS=":"; OFS="|" }\nNF==3 { print $1,$3 }\n' > input/inspect.awk || exit 1
sha256sum input/* > output/input.sha256 || exit 1
printf 'fixtures=%s\n' "$(wc -l < output/input.sha256)"
```

Expected stdout:

```text
fixtures=13
```

All paths are deliberately fixed safe relative names. The checksums establish the original fixture bytes against a trusted locally generated reference. They do not establish semantic correctness. `output/` is only for disposable lab outputs; no shell redirection targets an input after setup. The `input/inspect.awk` program is also a fixture and must not be modified. All following blocks use this working directory. Do not run them on arbitrary files.

## 11. Guided practice: from first records to verified extraction

For each block: read its purpose; predict the output by hand; execute within the admitted workspace; capture stdout, stderr and exit status; compare with the expected output; change a disposable synthetic input only in `output/` and predict the new result. If a block fails, stop and diagnose. A matching printed result is not enough if execution status or input integrity fails.

### G02 — The first AWK record trace

```bash
# G02
awk -F ':' '{print NR, NF, $1, $3}' input/fields.txt || exit 1
awk -F ':' '{print $0}' input/fields.txt || exit 1
```

Expected stdout:

```text
1 3 a 10
2 3 b 20
a:x:10
b:y:20
```

For record 1: `$0=a:x:10`, NF=3, `$1=a`, `$2=x`, `$3=10`. NR increments on each record. The first command prints four expressions separated by the default OFS. The second prints each current record intact plus ORS. Input and output may be identical here because both source lines end in LF; `print $0` is not a general byte-preserving copy (it appends ORS).

### G03 — Default FS versus explicit whitespace regex

```bash
# G03
awk '{print NF, "[" $1 "]", "[" $2 "]", "[" $3 "]"}' input/space.txt || exit 1
printf '  a  b  \n' | awk -F '[ ]+' '{print NF, "[" $1 "]", "[" $NF "]"}' || exit 1
```

Expected stdout:

```text
3 [a] [x] [10]
3 [b] [y] [20]
4 [] []
```

The regex separator `[ ]+` separates runs of spaces, leaving empty boundary fields in the supplied example. The default special-space behavior trims the boundary runs and also recognizes tabs. The displayed brackets are not data from the original field; they make empty strings visible. The pipeline uses `pipefail` from G01. A literal `FS=" "` is not equivalent to any arbitrary whitespace regex.

### G04 — Empty fields, missing fields and dynamic indexing

```bash
# G04
awk -F ':' '{print NR,NF,"[" $1 "]","[" $2 "]","[" $3 "]","[" $4 "]"}' input/edges.txt || exit 1
awk -F ':+' 'NR==1 {print NF,$1,$2}' input/edges.txt || exit 1
awk -F ':' 'NF>0 {print NR,$NF}' input/fields.txt || exit 1
```

Expected stdout:

```text
1 3 [a] [] [10] []
2 3 [] [x] [] []
3 3 [] [] [] []
4 1 [solo] [] [] []
5 0 [] [] [] []
2 a 10
1 10
2 20
```

`$4` is absent in each record; a missing field and an existing empty field print identically without an NF check. The `:+` separator collapses the two colons in the first record, erasing the empty field. Guard `NF>0` before printing `$NF` when records may be empty. For this contract all three fields are required; NF alone does not ensure all are nonempty.

### G05 — Rules, default action, and `next`

```bash
# G05
awk -F ':' '$2 == "x" {print $1} NF == 3 {print $3}' input/fields.txt || exit 1
awk -F ':' '/^b:/' input/fields.txt || exit 1
awk -F ':' '$2 == "x" {print "selected",$1; next} {print "other",$1}' input/fields.txt || exit 1
```

Expected stdout:

```text
a
10
20
b:y:20
selected a
other b
```

Both matching rules execute for the first record. The second command uses a regex as a pattern and the implicit whole-record print action. The final command executes `next` after printing the `x` record, preventing the later ordinary action from running on that record. This is why independent rules are not automatically mutually exclusive.

### G06 — Input versus output separators and record rebuilding

```bash
# G06
awk -F ':' 'BEGIN {OFS="|"; ORS="\n"} {print $1,$3; print $1 $3; print $0; $2="z"; print $0}' input/fields.txt || exit 1
awk -F ':' 'BEGIN {OFS="|"} NR==1 {$4="extra"; print NF,$0; $0="new:k:5"; print NF,$1,$3}' input/fields.txt || exit 1
```

Expected stdout:

```text
a|10
a10
a:x:10
a|z|10
b|20
b20
b:y:20
b|z|20
4|a|x|10|extra
3|new|5
```

Changing OFS affects comma-separated output expressions, not original field separators. Assignment to `$2` rebuilds `$0` with OFS. Adding `$4` changes NF and `$0`. Assigning to `$0` splits the new record again. The last line shows the recalculated values, not stale fields. No source files were changed. In the `4|...` line, the first `4` is the diagnostic NF, then a separate `$0` containing four fields; do not interpret that combined diagnostic line as the original record schema.

### G07 — BEGIN, END and empty-input behavior

```bash
# G07
awk 'BEGIN {FS=":"; OFS="|"; print "service","value"} {print $1,$3} END {print "records",NR}' input/fields.txt || exit 1
awk 'BEGIN {print "begin",NR} {print "record",NR} END {print "end",NR}' input/empty.txt || exit 1
```

Expected stdout:

```text
service|value
a|10
b|20
records|2
begin 0
end 0
```

The first command creates a human inspection view with a header and footer. The second proves BEGIN and END can run without ordinary records. A header/footer does not certify input completeness or validity. Keep data outputs and audit summaries separate in actual machine-readable workflows. A single `BEGIN {print "ready"}` program can run without reading stdin, whereas ordinary record rules read until end-of-input unless interrupted.

### G08 — Multiple files, standard input and a static program file

```bash
# G08
awk -F ':' '{print FILENAME,NR,FNR,NF,$1}' input/a.txt input/empty.txt input/b.txt || exit 1
awk -F ':' '{print NR,$1,$3}' < input/fields.txt || exit 1
awk -f input/inspect.awk input/a.txt input/b.txt || exit 1
```

Expected stdout:

```text
input/a.txt 1 1 3 a
input/a.txt 2 2 3 b
input/b.txt 3 1 3 c
1 a 10
2 b 20
a|10
b|20
c|30
```

NR advances across both nonempty files; FNR restarts for `input/b.txt`. The empty file has no ordinary record so it produces no row; a per-record `FNR==1` rule cannot report empty files. To prove every intended file was present, maintain an explicit input manifest and check readability separately. The redirection form reads only the selected file through stdin. A trusted program file makes the logic easier to review, test and reuse than a long shell-quoted command. The shell redirection is applied by Bash, not AWK's field parser.

### G09 — Alternate record framing and ORS

```bash
# G09
awk 'BEGIN {RS=";"; FS=":"} {print NR,NF,$1,$2}' input/framed.txt || exit 1
awk -F ':' 'BEGIN {OFS="/"; ORS=";"} {print $1,$3}' input/fields.txt || exit 1
printf '\n'
```

Expected stdout:

```text
1 2 a 1
2 2 b 2
3 2 c 3
a/10;b/20;
```

No LF exists in `framed.txt`, yet there are three declared semicolon-framed records. ORS is appended after every print; the explicit Bash `printf '\n'` makes the final display readable, not part of AWK's own output. If semicolons could appear in values or quoting were allowed, this framing would not be safe. Learn paragraph and regex-valued RS through documentation only until your implementation and grammar are verified.

### G10 — Numeric coercion and exact identifier strings

```bash
# G10
awk -F ':' '{print "[" $1 "]", "[" $2 "]", $2+0}' input/values.txt || exit 1
awk -F ':' -v wanted=001 '("id:" $1) == ("id:" wanted) {print $1,$2}' input/values.txt || exit 1
printf '001\n1\n' | awk '{print "[" $1 "]", ($1+0 == 1), (("id:" $1) == "id:001")}' || exit 1
```

Expected stdout:

```text
[001] [12] 12
[002] [12ms] 12
[003] [bad] 0
[004] [] 0
001 12
[001] 1 1
[1] 1 0
```

This is an intentional demonstration of unsafe coercion, not a recommended cleaning rule. Prefixing both values with `id:` forces a nonnumeric string comparison. Numeric equality cannot preserve leading-zero identifiers. The two invalid tokens and empty field must not be transformed into valid measurements without an explicit contract. All arithmetic in this example is tiny and deliberately chosen; do not extrapolate floating-point precision to arbitrary numeric identifiers.

### G11 — Line endings, record counts and CSV counterexamples

```bash
# G11
printf 'LF count: '; wc -l < input/no-lf.txt || exit 1
awk -F ':' 'END {print "AWK records:",NR}' input/no-lf.txt || exit 1
awk -F ':' '{print $3}' input/crlf.txt | od -An -tx1 || exit 1
awk -F ',' '{print NR,NF,"[" $2 "]"}' input/quoted.csv || exit 1
```

Expected stdout (GNU `od` alignment spaces may vary):

```text
LF count: 1
AWK records: 2
 31 30 0d 0a
1 2 [name]
2 3 ["Doe]
3 2 ["two]
4 1 []
```

The CR remains in the third field and `print` adds LF. In the CSV example the quoted comma in `Doe, Jane` causes false splitting, and the quoted newline creates a false record boundary. A correct parser recognizes a header and two data records, with names `Doe, Jane` and `two` followed by a literal newline and `lines`. Four physical lines are not four logical CSV records. A parser must implement the relevant quoting and escaping grammar. A constrained, declared TSV with no embedded tabs/newlines can use `FS="\t"`; arbitrary TSV dialects may permit escapes or other conventions. GNU AWK versions offering `--csv` have a dedicated parsing mode, not ordinary comma FS; verify installed capability and dialect. Do not use it as a substitute for the later format-aware lessons (Files 26–27). `--csv` was not run in this lesson.

### G12 — Strict field inspection, failure gate and immutable input proof

Define the input contract: Synthetic ASCII records separated by LF (a final LF is optional in this tested runtime), exactly three colon-separated fields, field 1 one or more lowercase ASCII letters, field 2 one lowercase ASCII letter, field 3 one or more ASCII digits, no headers, at least one record. This is a shape/lexical contract only: it does not prove numeric range, business validity or unique keys. The program does not separately certify input encoding or a required final LF; the declared synthetic fixture contract and exact expected bytes supply that context. For a stricter format, add independent byte/framing validation before invoking AWK. Produce a two-column pipe-delimited projection. Fail the entire run if any invalid record occurs or if the source is empty. Do not publish partial output. The fixture contains only allowed characters under this contract; do not apply the same rule to arbitrary files.

```bash
# G12
(
  set -o pipefail
  # Private, single-writer directory; publish only the named disposable file.
  dest=output/selected.txt
  test ! -L "$dest" || exit 1
  if [ -e "$dest" ] && [ ! -f "$dest" ]; then exit 1; fi
  tmp=$(mktemp output/.selected.XXXXXX) || exit 1
  trap 'rm -f -- "$tmp"' EXIT
  inspect='BEGIN {FS=":"; OFS="|"}
  NF!=3 || $1 !~ /^[a-z]+$/ || $2 !~ /^[a-z]$/ || $3 !~ /^[0-9]+$/ {bad=1; next}
  {print $1,$3}
  END {if (NR==0 || bad) exit 3}'
  printf 'a|10\nb|20\n' > output/expected.txt || exit 1
  awk "$inspect" input/fields.txt > "$tmp" || exit "$?"
  cmp -s "$tmp" output/expected.txt || exit 1
  mv -T -- "$tmp" "$dest" || exit 1
  printf 'published:\n'; cat "$dest" || exit 1
  # The invalid source can emit some rows before END returns failure.
  if awk "$inspect" input/invalid.txt > "$tmp"; then exit 1; else rc=$?; fi
  test "$rc" -eq 3 || exit 1
  printf 'invalid status=%s\n' "$rc"
  cmp -s "$dest" output/expected.txt || exit 1
  # Missing input: even an ordinary rule may have printed the first file.
  if awk -F ':' '{print $1}' input/fields.txt input/not-present.txt > "$tmp" 2> output/missing.err; then exit 1; fi
  printf 'missing input rejected\n'
  # Producer writes a plausible record, then fails. pipefail detects it.
  if (printf 'a:x:10\n'; exit 7) | awk "$inspect" > "$tmp"; then exit 1; else rc=$?; fi
  test "$rc" -eq 7 || exit 1
  printf 'producer failure=%s\n' "$rc"
  cmp -s "$dest" output/expected.txt || exit 1
  printf 'previous result preserved\n'
) || exit 1
sha256sum -c output/input.sha256 || exit 1
```

Expected stdout:

```text
published:
a|10
b|20
invalid status=3
missing input rejected
producer failure=7
previous result preserved
input/a.txt: OK
input/b.txt: OK
input/crlf.txt: OK
input/edges.txt: OK
input/empty.txt: OK
input/fields.txt: OK
input/framed.txt: OK
input/inspect.awk: OK
input/invalid.txt: OK
input/no-lf.txt: OK
input/quoted.csv: OK
input/space.txt: OK
input/values.txt: OK
```

This demonstration uses a known static AWK program stored in a shell variable, not user-supplied code. The validation pattern marks malformed records as bad and skips them, but valid records may still be emitted into a temporary file. The END action intentionally exits 3 on invalid or empty input. That status is the example program's policy, not a universal AWK error code. An explicit check of missing input and `pipefail` protects against masked producer failures. The `cmp` oracle is independently specified for the tiny fixture, not generated by the same AWK program. The private single-writer directory, fixed target, GNU `mv -T`, and same-filesystem rename are assumptions for the bounded example. After publication the old staging pathname is absent; later tests recreate only that owned path, removed by the trap. This is not a secure concurrent-writer protocol or a crash-durability guarantee. Do not use this technique in an attacker-writable directory; no check-then-use sequence eliminates races. Do not use `awk ... input > input`, which truncates input before AWK reads it. Leave the prior valid result unchanged on failures. File 37 provides the dedicated publication lesson.

## 12. Worked reasoning and resource estimates

### 12.1 Record and output byte accounting

Input `a:x:10\nb:y:20\n` has two records, each six visible ASCII bytes plus LF = seven bytes. Total 14 bytes. Field count = 3 per record, total 6 fields (not necessarily meaningful for variable schemas). `awk -F ':' '{print $1,$3}'` produces `a 10\nb 20\n`: five bytes per line, total 10 bytes. The `OFS="|"` projection in G12 is also 10 bytes. Reduction = (14−10)/14 × 100 = 28.57% rounded. This is projection, not compression: discarded values cannot generally be reconstructed. Predict the output from the input grammar and verify `wc -c` on the staged file. With variable-length fields or a different encoding, compute actual bytes rather than multiplying a guessed mean.

### 12.2 Estimating a large but hypothetical dataset

For 100,000 records of exactly 120 bytes each including the delimiter, input size = 12,000,000 bytes = 12 MB (decimal) ≈ 11.44 MiB (binary). If the projection produces exactly 30 bytes per record including ORS, output size = 3,000,000 bytes = 3 MB ≈ 2.86 MiB. Expected row count = 100,000 only if each record produces exactly one output row and no failure/selection changes cardinality. Output alone does not establish complete input processing. These are arithmetic estimates, not measured performance. For a staged output with an existing 3 MB prior result and 3 MB new result, plan at least 6 MB of those output bytes concurrently, plus filesystem overhead, input storage and any other artifacts. Do not fill a disk to test insufficient space.

AWK can handle a fixed-state inspection by consuming one record at a time. It must store at least the current record, fields, runtime buffers and program state; longest record size, field count, regex behavior and implementation matter. It is not necessarily constant-memory relative to arbitrary input. Arrays or accumulated strings can grow with input; group cardinality is covered in File 17. Large records can exhaust memory even in a streaming pipeline. Multiple file operands do not inherently load all files at once. Use bounded input, avoid complex untrusted patterns, inspect available memory and disk, and measure on representative synthetic data rather than asserting universal throughput. No timing measurement is required for this lesson.

## 13. Portability and engineering boundaries

| Capability | Portable baseline (POSIX.1-2017-oriented) | Implementation-specific notes |
|---|---|---|
| Pattern–action, BEGIN/END | Standard | Interpreter internals differ. |
| `$0`, `$1`, NR/FNR/NF, FS/OFS/RS/ORS | Standard | Edge cases and locale behavior may differ. |
| `-F`, `-v`, `-f` | Standard | Long options and version flags differ. |
| ERE | Standard baseline | Regex extensions and escape behavior vary. |
| Single-character RS, paragraph mode | Standard | mawk documents a paragraph-mode FS/newline difference. |
| Regex-valued RS, `RT` | Not portable | gawk and mawk support regex RS; RT is gawk-specific relative to this baseline. |
| `FS=""` | Unspecified | Implementations may split into units of characters/bytes. |
| `FPAT`, `FIELDWIDTHS`, `BEGINFILE` / `ENDFILE` | Not portable | GNU AWK extensions; check version and compatibility mode. |
| `--csv` | Not baseline | Supported by newer gawk versions; semantics differ from FS. |
| Arbitrary Unicode/graphemes | Not established by portable lesson | Locale and implementation affect character handling; gawk supports locale-aware multibyte operations, but code points are not graphemes. |
| Unterminated final line / NUL inputs | Outside ordinary POSIX text-file assumptions | Test locally; no binary parser claim. |

Check which `awk` is installed: `command -v awk`; on the tested Debian Linux environment, `awk -W version` reports mawk 1.3.4 (20250131). On systems with gawk use `gawk --version`; do not assume `awk --version` works for every implementation. `awk` may be an alternative, symlink or executable chosen by PATH. BSD/macOS, BusyBox, WSL, containers and Linux distributions may select different builds. WSL guest tools generally follow their Linux distribution, but mounted host files can differ in permissions and newline conventions. Use C locale for these ASCII fixtures; do not force C locale over a multilingual contract without understanding byte semantics. GNU AWK capabilities are documentation-based in this lesson, not live-tested here. If an optional tool is missing, use portable baseline examples and record the missing capability rather than inventing results or installing on a main machine without authorization.

Select AWK when records are simple and the contract allows deterministic local transformations. Choose a format-aware parser for CSV with quotes, JSON/JSONL, YAML, and nontrivial escaping; choose a reviewed general-purpose program for stateful validation and complex recovery. This lesson does not authorize scanning real datasets or system configuration. It teaches foundations for Lab 03, Project 01 and Project 02, where further validation and aggregation will be required.

## 14. Troubleshooting and engineering applications

| Symptom | Likely explanation | Verification / corrective approach |
|---|---|---|
| `$1` unexpectedly absent | Shell expanded `$1` | Use single-quoted AWK code or trusted script file. |
| Whole line appears in first field | Wrong FS, or input has no delimiter | Inspect bytes and grammar; print NF before extracting. |
| Empty field disappeared | Regex collapses adjacent separators | Use literal delimiter if empties meaningful. |
| Empty field and absent field look equal | Reading missing field yields empty value | Check NF and required-field conditions. |
| `print $1 $3` merges fields | Concatenation | Use comma-separated expressions and explicit OFS. |
| OFS did not change raw separators | OFS does not automatically rebuild `$0` | Print individual fields, or deliberate reconstruction under contract. |
| Rule runs unexpectedly twice | Two independent patterns match | Trace rule order; use `next` only when intended. |
| Counters restart | FNR resets on each file | Use NR for global ordinal; track files independently. |
| Header printed on empty input | BEGIN runs before input | Validate required nonempty data separately. |
| Nonempty malformed value becomes 0 | Implicit conversion | Validate syntax, bounds, types and units before conversion. |
| `001` becomes `1` | Numeric coercion | Preserve string representation; avoid arithmetic on identifiers. |
| Unexpected trailing CR | CRLF with LF record separator | Inspect hex bytes; normalize only by explicit contract (File 25). |
| CSV name truncated | Quoted delimiter not parsed | Switch to format-aware parser. |
| No stdout, status 0 | No matched records or BEGIN/END-only program | Compare expected match count and input manifest. |
| Output exists, but upstream failed | Pipeline status masked or valid partial rows emitted | Use pipefail, statuses, staging and independent oracle. |
| Memory grows despite stdin | Long records or state accumulation | Bound sizes, inspect implementation and program state. |

Debug method: confirm command and version, working directory and authorized input paths; inspect a bounded synthetic record at byte level; declare FS, RS, locale and field count; trace the program on one record; check all rule conditions, output field boundaries and statuses; compare with an independently specified small oracle; test absent, empty and malformed data; rerun after the correction; document limitations. Do not suppress stderr just to make outputs look clean. Do not print raw sensitive values in diagnostics. In a production workflow, reject reasons and record indices can be preferable to raw records.

Examples of appropriate applications: local software engineering — inspect simple build-event fields; data engineering — inspect a constrained TSV before ingest; DevOps/SRE — extract severity from a declared synthetic log grammar, not infer root cause; ML/MLOps — audit record shape and retain ID spelling before profiling, not claim dataset suitability; GenAI/AI agents — inspect synthetic inference metadata with declared simple text schema, not parse arbitrary JSONL as colon-separated text; backend and infrastructure — inspect controlled service or resource records with bounded workloads. The main engineering trade-off is concise local processing versus robust parsing, validation, portability and maintainability. Measure cost only after defining equivalent correctness and scope.

## 15. Independent practice (attempt before checking with your mentor)

Do these in a fresh admitted lab or write new synthetic inputs only in a new dedicated subdirectory under `output/`. Keep the original G01 inputs unchanged. No complete solution is provided here. Derive expected results manually, capture actual results and compare. Use a non-root shell and bounded workloads. The validation descriptions are acceptance contracts, not solution scripts.

| Exercise | Task | Evidence and acceptance |
|---|---|---|
| E01 | Create 4 records with tabs, repeated spaces and leading spaces. Inspect first/last fields with default FS. | Handwritten NF and field table matches output; explain why `cut -d ' '` differs. |
| E02 | Create 5 colon records including leading, trailing and consecutive delimiters, a delimiter-free record and a blank line. | Distinguish present empty fields from absent fields using NF and field indices. |
| E03 | Write two independent rules that both match one record; add `next` in a second version. | Predict the exact output ordering and explain the change without guessing. |
| E04 | Project two fields with a custom OFS; compare with whole-record printing and concatenation. | Exact byte comparison; show source hash unchanged. |
| E05 | Process three files, one empty, with different numbers of records. | Correct NR/FNR/FILENAME trace; explicitly account for empty file in an inventory. |
| E06 | Build a trusted static AWK program containing BEGIN, ordinary rules and END. | Explain when each block runs on nonempty and empty input; separate human report from machine output. |
| E07 | Inspect semicolon-framed records; include an ambiguous embedded semicolon in a separate invalid fixture. | Correct count under declared framing; reject ambiguous format by contract rather than silently splitting. |
| E08 | Construct leading-zero identifiers, bad numbers, missing fields, zero and a numeric prefix. | Show string-preserving output and explain why arithmetic is not validation. |
| E09 | Construct quoted CSV with a comma and newline; compare naive AWK field counts with a manually specified logical-record table. | Demonstrate the counterexample; do not claim naive AWK parses CSV. |
| E10 | Design a nonempty simple input projection with malformed-row and failed-producer tests. | Stage only, fail on invalid data, compare previous valid output hash, preserve original input hashes and report actual statuses. |

### Reasoning questions

1. What distinguishes a record from a field, and when is a record not a physical line?
2. Why is `$0` not the same as `$1`?
3. What is the difference between NF and `$NF`? What happens when NF is zero?
4. Trace `a::10` with literal colon FS and regex `:+`.
5. Why does the default FS not behave like `cut -d ' '`?
6. Explain when the pattern is optional and when the action is optional.
7. Can two patterns run for the same record? How does `next` change that?
8. What does changing OFS do to `$0` before and after a field assignment?
9. How does assigning to `$0` affect NF and other fields?
10. Explain why NR and FNR differ across two input files and why an empty file has no FNR=1 output.
11. How do BEGIN and END behave when a file has zero records? Can END run after early `exit`?
12. Why can a missing field become numeric zero, and why is this unsafe?
13. Explain how to preserve a leading-zero ID and compare it as text.
14. Why does `wc -l` disagree with AWK on an unterminated line in this lab?
15. Why does `awk -F ','` fail on `1,"Doe, Jane"`?
16. Why is an AWK exit status of zero insufficient to prove all producers completed or all data was valid?
17. Estimate bytes for 50,000 records of 80 bytes each, then a 20-byte projection; state assumptions and decimal/binary units.
18. Identify which of RS regex, `--csv`, and `FS=""` can be assumed portable; explain how to verify your implementation.

## 16. Evidence, cleanup and mastery gate

Record environment and version, locale, synthetic input contract, file inventory and hashes, commands/programs, manual predictions, actual stdout/stderr/status, independent expected-output comparisons, negative-test results, rejected-input counts and known limitations. Avoid collecting secrets, unrelated environment variables, real filesystem contents or actual user data. The learner's own execution evidence must be recorded separately from this lesson's illustrative outputs. Before cleanup verify `pwd -P`, the exact workspace name, ownership, and that no other process relies on it. Retain the approved evidence files if needed. Delete only the known disposable lab directory under the authorized lab policy, preferably using a file manager after verifying its exact path; do not use wildcard deletion or copy-paste recursive removal commands. G12 cleans only its own temporary file. Inputs remain immutable after setup. Recovery from a failure is diagnosis and rerun in a fresh lab or restoration from a verified prior artifact, not a promise of automatic rollback.

Proposed mastery gate (not an existing numeric curriculum threshold): pass each safety and correctness requirement, not an average score. Explain the execution model without assistance; trace records and fields accurately; choose the right separator and distinguish missing versus empty; demonstrate multiple files and BEGIN/END; preserve string identifiers; explain the CSV counterexample and GNU/POSIX boundaries; pass all guided blocks and independent tasks with evidence; prove invalid input and upstream failure cannot replace the prior valid output. Missing tools or unverified platform behavior blocks live mastery of that affected activity; revise the relevant section and retest. A successful guided demonstration does not establish independent mastery. Do not proceed until you can explain the commands you wrote and verify results on unfamiliar synthetic inputs.

**Next:** [16-awk-filtering-computed-columns-and-formatting.md](16-awk-filtering-computed-columns-and-formatting.md) extends the same model with conditional expressions, computed fields, validation, numeric behavior and output formatting. [17-awk-grouping-counts-sums-and-aggregations.md](17-awk-grouping-counts-sums-and-aggregations.md) develops associative arrays and group-level summaries. [Lab 03](../Labs/03-awk-aggregation-and-sort-deduplication.md) integrates these skills with sorting and deduplication. Do not perform those later activities before their prerequisite instruction and admission checks.
