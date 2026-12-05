# 26 — CSV, TSV, Delimiters, Headers, and Quoted-Field Pitfalls

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `03-Linux-Text-and-Data-Processing/`  
**Subcategory:** `SC08-Structured-Data-CSV-TSV-JSON-JSONL-and-YAML/`  
**File:** `26-csv-tsv-delimiters-headers-and-quoted-field-pitfalls.md`  
**Scheduled position:** 26/59 (26th of 39 numbered lessons).  
**Version:** 1.0 — reviewed lesson candidate; unconditional freeze withheld.  
**Review date:** 2026-12-05.  
**Suggested study time:** 90–150 minutes plus independent practice (estimate).

## 1. Curriculum context and learning contract

This lesson expands File 26 of the attached `03-Linux-Text-and-Data-Processing(2).md` roadmap using the requirements of `Pasted text(20261204-222516).txt`. The 71 descendant entries (59 files and 12 directories) match the module subtree in both attachments and `Computer_Fundamentals(20261204-222049).md` after removing parent indentation. The exact older `Computer_Fundamentals(2).md` named by the prompt is not supplied; neither full upstream lesson bodies nor learner mastery are established by structural agreement. The roadmap's unconditional freeze was withheld. Earlier files and their pending checks are unchanged.

```text
03-Linux-Text-and-Data-Processing/
└── SC08-Structured-Data-CSV-TSV-JSON-JSONL-and-YAML/
    ├── 26-csv-tsv-delimiters-headers-and-quoted-field-pitfalls.md  <-- current
    ├── 27-csvkit-or-miller-for-structured-csv-processing.md
    ├── 28-jq-json-types-selectors-and-pretty-printing.md
    ├── 29-jq-filter-map-select-and-object-construction.md
    ├── 30-jq-grouping-aggregation-and-jsonl-processing.md
    └── 31-yq-yaml-processing-and-implementation-differences.md
```

### 1.1 Prerequisites and admission

| Reused owner | Entry diagnostic |
|---|---|
| Stage 0 files/data formats, byte representation, operating systems | Explain `2c`, `09`, `22`, `0d 0a` as comma, tab, double quote, CRLF in ASCII/UTF-8. |
| Stage 1 overview and Module 01 | Explain shell quoting, redirection, statuses and `pipefail`; identify a private non-root lab. |
| Module 02 | Explain checksums, separate destinations, path permissions and input preservation. |
| Lessons 01–03, 08 | Distinguish bytes, LF count, logical records and delimiter extraction. |
| Lessons 13–17 | Explain why line substitutions and AWK field splitting are not automatically structured parsers. |
| Lessons 18–21 | Explain why a file chunk or formatted display can destroy record boundaries. |
| Lessons 22–25 | Inspect bytes, choose a declared encoding and explain why normalizing line endings inside quoted fields may change data. |

Revisit the relevant owner and retry if a diagnostic fails. No Python programming knowledge, SQL, statistics, ML, or distributed computing is assumed. A supplied Python standard-library reader is used as a black-box reference aid for small synthetic cases, not as a programming lesson. File 27 owns actual csvkit/Miller workflows; File 34 owns general schema validation, Files 35–39 deepen memory, failure handling, output publication and provenance. Lab 05 and Projects 01–02 will reuse these contracts and oracles. Do not mark those files or their practical gates complete here.

### 1.2 Learning outcomes and method

After this lesson you should be able to:

- Distinguish a file's physical lines, logical records, fields, delimiter, header and schema.
- Explain quoted delimiters, escaped quotes, multiline fields, empty fields and dialect differences.
- Trace a conceptual CSV reader state by state; calculate byte counts and record counts independently.
- Demonstrate why `cut`, `awk -F`, line-based sorting and splitting may silently corrupt CSV.
- Define a limited TSV contract where simple field tools are appropriate, and reject violations.
- Choose a format-aware parser and verify values, record counts, header uniqueness and field width.
- Preserve identifiers, whitespace, original bytes and non-sensitive evidence; recognize spreadsheet formula risks.
- Explain a defensible acceptance/rejection decision before handing off to File 27.

Progress through theory → hand-traced examples → controlled demonstrations → independent oracle → mini-project → assessment. Predict each result before running it, then compare exact bytes or parsed values. Do not confuse a zero command status with data correctness.

## 2. Why delimited data exists

A table is a set of rows with ordered fields. A serialization is the byte representation of those rows in a file or stream. A parser converts serialized text back to rows; a schema defines what those rows are allowed to mean. CSV (comma-separated values) and TSV (tab-separated values) are convenient interchange formats for tools that may not share a programming language or database.

| Concept | Meaning | Example |
|---|---|---|
| Record | One logical row | ID 001 and name Doe, Jane |
| Field | One cell in the row | `Doe, Jane` |
| Delimiter | Separator between fields under the dialect's grammar | comma or tab |
| Record terminator | Boundary between logical rows outside quoted fields | LF or CRLF, according to dialect |
| Header | Names or labels of fields; not a type declaration | `id,name` |
| Quote character | Character used by some dialects to enclose a field | `"` |
| Escape convention | Representation of a literal syntax character | `""` inside a double-quoted CSV field |
| Dialect | Serialization rules agreed by producer and consumer | UTF-8, comma, double quotes, doubled quote escape, CRLF |
| Schema | Meaning and constraints of parsed fields | ID is exactly three digits, unique; name nonempty |

A CSV extension does not prove the delimiter, encoding, header, or validity. A visually aligned table is not necessarily a delimited file. A CSV file is not an Excel workbook. A header called `amount` does not establish units, type, currency or precision. Files and pipes carry bytes, not typed spreadsheet cells.

Engineering applications: software imports/exports exchange records; data engineers ingest transactions; DevOps staff inspect synthetic job summaries; ML engineers preserve dataset identifiers and label text; MLOps engineers hand off evaluation results. In each case the producer's contract and the consumer's parser determine the meaning, not the appearance of the text.

## 3. CSV grammar and dialects

RFC 4180 is an informational description of a common CSV format, not a universal mandatory standard. Its conventional record separator is CRLF; a final terminator is optional, and a header may be present. Delimiters in quoted values and line breaks inside quoted values require the reader to recognize quoting. A literal double quote inside a quoted value is represented by two double quotes. Spaces are meaningful unless a different contract says otherwise [S1, S3]. Many Linux-generated CSVs use LF. In this lesson the synthetic dialect explicitly permits LF or CRLF, and the exact fixture bytes are stated. Do not advertise all the examples as strict RFC 4180 conformance.

### 3.1 Start with three simple rows

```csv
id,name
001,Ada
002,Lin
```

Parsed header: `['id', 'name']`. Parsed data: `['001', 'Ada']`, `['002', 'Lin']`. The quotes in these list notations are explanatory boundaries, not stored CSV characters. Keep `001` as an identifier string. Converting it to integer 1 loses information about the original representation.

### 3.2 Embedded delimiters and literal quotes

```csv
id,name
001,"Doe, Jane"
002,"Bob ""B"""
```

For the first data row, the comma after `001` separates fields; the comma between `Doe` and ` Jane` belongs to the name. For the second, the doubled quotes inside the quoted field represent literal quotes around B. The final three consecutive double quotes consist of a doubled literal quote and the closing field quote.

| Serialized field | Logical value |
|---|---|
| `Ada` | Ada |
| `"Doe, Jane"` | Doe, Jane |
| `"Bob ""B"""` | Bob "B" |
| `""` | empty string |
| `" Ada "` | Ada with one leading and one trailing space |

Do not delete quotes globally. The delimiters, quoting and escaping must be interpreted together. Backslash is not the quote-escape convention in the chosen dialect; another exporter may define a different convention.

### 3.3 Multiline values

```csv
id,name,note
001,"Doe, Jane","first line
second line"
002,"Bob ""B""",plain
003,Lin,
```

Physical lines: five including the header. Logical rows: four including the header. Data records: three. Row 001 has three fields, not two separate records. The second physical line of its note is a continuation. Row 003 has an empty third field, not a missing field. A correct parser reconstructs `first line\nsecond line` as a single value.

```text
bytes in file
    |
    v
encoding decoder --> invalid encoding: reject
    |
    v
CSV tokenizer + quote state --> malformed framing: reject / investigate
    |
    v
ordered logical records and fields
    |
    v
header/width/type/key checks --> invalid data: reject / quarantine by policy
    |
    v
approved records --> transformation --> independent semantic verification
```

### 3.4 Conceptual parser state machine

This simplified strict grammar is an explanation, not a complete parser implementation.

| Current state | Input | Action / next state |
|---|---|---|
| Start of field | delimiter | Emit empty field; remain at field start. |
| Start of field | quote | Enter quoted field; do not emit quote. |
| Start of field | normal character | Append character; enter unquoted field. |
| Unquoted field | delimiter | Emit field; start next field. |
| Unquoted field | record terminator | Emit field and record; start next record. |
| Quoted field | delimiter or newline | Append as data; remain quoted. |
| Quoted field | quote | Enter after-quote state. |
| After quote | quote | Append literal quote; return to quoted state. |
| After quote | delimiter or record terminator | Close field; next field or record. |
| After quote | unexpected character | Reject under strict grammar. |
| End of input | unclosed quoted field | Reject under strict grammar. |

The actual parser must also handle empty input, final unterminated records, empty fields, CRLF as a pair outside quotes, invalid characters and dialect rules. Some readers accept deviations, including stray quotes in unquoted fields. Even a parser with a `strict` setting is not necessarily a full RFC validator. This lesson tests that distinction explicitly.

Trace the input `001,"Doe, Jane"`: read `001` in the unquoted state, emit on first comma, enter quoted state on `"`, append all nine name characters (including comma and space), close on final quote, emit on record end. Counting raw commas would report three apparent fields, but only two logical fields exist.

## 4. TSV: when a simpler contract is sufficient

The IANA registration describes tab-separated records with a header, equal field counts and no embedded tabs [S2]. Actual tabular exporters may define other TSV dialects, including escaping or CSV-style quoting; do not assume interoperability. The following lesson-specific *simple TSV* contract allows empty fields explicitly (an extension beyond the nonempty-field grammar in that registration), UTF-8 text with LF separators, no embedded tab or line break, no CR or NUL, exact header, and exactly three fields per physical record. It treats quotes and backslashes as literal data.

```text
id<TAB>name<TAB>note<LF>
001<TAB>Doe, Jane<TAB>ok<LF>
002<TAB>Lin<TAB><LF>
```

`<TAB>` and `<LF>` above are visual markers only. The actual stored separator is byte `09`, not spaces or the two-character sequence backslash+t. `cut -f2` uses tab by default. `awk -F '\t'` selects a tab separator on the tested AWK. Default AWK whitespace splitting is different: it groups runs of spaces/tabs and may discard leading/trailing empty fields. If data can contain tabs/newlines, use a format-aware parser or a deliberately chosen representation; do not blindly replace commas with tabs or vice versa.

| Question | Common CSV dialect | Simple TSV lesson contract |
|---|---|---|
| Field separator | Comma | Actual tab |
| Comma inside name | Quote if needed | Ordinary value character |
| Embedded separator | Quoted field | Prohibited |
| Embedded record newline | Quoted field may contain it | Prohibited |
| Quote behavior | Grammar-dependent | Literal character |
| Empty field | Allowed by contract | Allowed by this local contract |
| Tool choice | Format-aware reader | Simple field tools only after validation |

A CSV reader configured with a tab delimiter and quote processing is a different dialect from this literal-quote TSV contract. Specify both separator and quoting behavior, not just the extension.

## 5. Headers, missingness, types and calculations

### 5.1 Header and schema

Require exact expected names and order when the consumer relies on positions. Duplicate column names are ambiguous for name-based selection. A missing header must not cause the first data record to be dropped. A header-only file can be valid for some contracts (zero rows); this lesson's mini-project explicitly requires at least one data row. Blank physical lines outside quotes are not automatically ignorable. A schema must define the exact row width and which values are mandatory.

| Input with header `id,name,note` | Interpretation under chosen contract |
|---|---|
| `001,Ada,` | Three fields, empty note; allowed. |
| `001,Ada` | Two fields; reject as missing column. |
| `001,Ada,,` | Four fields; reject as extra column. |
| `001,,ok` | Three fields but required name empty; reject. |
| `001,Ada,NULL` | Literal string `NULL`, unless explicit null-marker policy says otherwise. |
| `001,Ada,0` | String `0`; not missing. |
| `001,Ada,""` | Empty note; same parsed value as unquoted empty in common readers. |
| `001,Ada, ` | One space, not empty; do not trim implicitly. |

CSV does not intrinsically store typed nulls, dates, numeric precision or primary keys. Quoting a number does not universally force string interpretation in spreadsheet applications. Preserve leading zeros and apply an explicit conversion policy only after parsing. If quoted-empty and unquoted-empty must be distinguished, choose a parser/format that retains that distinction; the supplied reference reader does not.

### 5.2 Worked byte and record calculations

For `id,name\n001,"Doe, Jane"\n` in ASCII (a subset of UTF-8):

- Header: `id` (2) + comma (1) + `name` (4) + LF (1) = 8 bytes.
- Data: `001` (3) + comma (1) + two enclosing quotes (2) + `Doe, Jane` (9) + LF (1) = 16 bytes.
- Total = 24 bytes; 2 LF bytes; 2 logical rows; 1 data record; 2 fields in the data row.
- Changing the two terminating LF bytes to CRLF adds 2 bytes, yielding 26 bytes.

For the five-line fixture in §3.3, `wc -l` returns 5. A naive `wc -l` minus one header gives 4 data records, but the true data count is 3. That is an overcount of 1/3 × 100 ≈ 33.33%. An absent final LF can instead cause an undercount. Neither offset is universal.

If one million records average 120 serialized bytes each (including record separators), data size is 120,000,000 bytes = 120 MB ≈ 114.44 MiB, before header, parser memory or other overhead. This is an estimate, not a measured throughput or memory benchmark. An extra embedded LF contributes to byte and LF counts but not necessarily record count. UTF-8 character count and display width differ from byte length.

## 6. Safe laboratory admission and fixture creation

Use an approved ordinary-user Linux VM, guest-native WSL filesystem or isolated container with no host secrets mounted. No sudo, installation, network, real customer exports, or actual spreadsheet opening is needed. Start in a private authorized writable parent; verify `id -u`, `pwd -P`, `df -h .`, `df -i .` and available memory. Stop if root, untrusted directory, missing required commands or insufficient resources. Use less than 1 MiB of synthetic input, no more than 10 MiB scratch, and a 10-second timeout per parser invocation. These are proposed lab limits, not a full resource sandbox. Do not process unknown arbitrary input with this exercise.

All numbered `RUN` Bash blocks run in the same dedicated Bash session in order. If a block unexpectedly fails, stop and diagnose. `set -o pipefail` detects pipeline-stage failures; `set -e` is not a substitute for explicit checks and is not required here. The optional reference-reader blocks require Python 3 standard library only. If unavailable, run blocks 01–05, hand-trace blocks 06–11 and compare to printed golden values; live parser verification remains pending. Do not install packages on a primary system merely to complete this lesson. All paths below are fixed private fixture names. Never substitute real files. Do not rerun write blocks in the same workspace; start a fresh sandbox. Keep original fixtures and evidence separate.

### RUN 01 — Create synthetic fixtures

```bash
if [ "$(id -u)" -eq 0 ]; then printf '%s\n' 'Non-root lab required' >&2; exit 1; fi
umask 077
export LC_ALL=C
set -o pipefail
lab=$(mktemp -d ./csv-lesson26.XXXXXX) || exit 1
cd -- "$lab" || exit 1
mkdir input output || exit 1
printf 'id,name\n001,"Doe, Jane"\n' > input/quoted.csv || exit 1
printf 'id,name,note\n001,"Doe, Jane","first line\nsecond line"\n002,"Bob ""B""",plain\n003,Lin,\n' > input/good.csv || exit 1
printf 'id,name\r\n001,"Doe, Jane"\r\n' > input/crlf.csv || exit 1
printf 'id,name\n001,Ada' > input/no-final.csv || exit 1
printf 'id\tname\tnote\n001\tDoe, Jane\tok\n002\tLin\t\n' > input/simple.tsv || exit 1
printf 'id\tname\tnote\n001\tAda\textra\ttab\n' > input/extra.tsv || exit 1
printf 'id,name,note\n001,Ada\n' > input/short.csv || exit 1
printf 'id,name,note\n001,Ada,ok,extra\n' > input/extra.csv || exit 1
printf 'id,name,name\n001,Ada,ok\n' > input/duplicate-header.csv || exit 1
printf 'id,name,note\n001,Ada,ok\n001,Lin,ok\n' > input/duplicate-id.csv || exit 1
printf 'id,name,note\n001,,ok\n' > input/empty-name.csv || exit 1
printf 'id,name,note\n001,Ada,"unterminated\n' > input/bad-quote.csv || exit 1
printf 'id,name,note\n001,Ada,ok\n\n' > input/blank.csv || exit 1
printf 'id,name,note\n' > input/header-only.csv || exit 1
printf '\357\273\277id,name,note\n001,Ada,ok\n' > input/bom.csv || exit 1
printf 'id,name,note\n001,\377,ok\n' > input/bad-utf8.csv || exit 1
printf 'id,name,note\n001,Ada,\000\n' > input/nul.csv || exit 1
printf 'id,name,note\n1,Ada,ok\n' > input/bad-id.csv || exit 1
printf 'id,name,note\n001,Ad"a,ok\n' > input/stray-quote.csv || exit 1
printf '001,Ada,ok\n' > input/no-header.csv || exit 1
: > input/empty.csv || exit 1
sha256sum -- input/* > output/input.sha256 || exit 1
printf 'fixtures=%s\n' "$(wc -l < output/input.sha256)"
```

Expected: `fixtures=21`. All inputs are created once inside the new directory. The manifest lists only the known synthetic fixtures. It is evidence of byte identity relative to this baseline, not a guarantee of data validity or authenticity.

### RUN 02 — Inspect delimiters, terminators and byte counts

```bash
od -An -tx1 input/quoted.csv || exit 1
printf 'LF counts: '; wc -l < input/good.csv || exit 1
printf 'quoted bytes: '; wc -c < input/quoted.csv || exit 1
printf 'CRLF bytes: '; wc -c < input/crlf.csv || exit 1
printf 'unterminated LF count: '; wc -l < input/no-final.csv || exit 1
od -An -tx1 input/simple.tsv || exit 1
```

Expected (hex alignment can vary):

```text
 69 64 2c 6e 61 6d 65 0a 30 30 31 2c 22 44 6f 65
 2c 20 4a 61 6e 65 22 0a
LF counts: 5
quoted bytes: 24
CRLF bytes: 26
unterminated LF count: 1
 69 64 09 6e 61 6d 65 09 6e 6f 74 65 0a 30 30 31
 09 44 6f 65 2c 20 4a 61 6e 65 09 6f 6b 0a 30 30
 32 09 4c 69 6e 09 0a
```

The unterminated file has one LF byte but two logical CSV rows. The `od` view exposes real tabs and quote bytes. `head` and `tail` previews are not proof of complete logical rows; avoid displaying unknown binary or sensitive input.

## 7. Demonstrate the wrong tools on purpose

`cut -d DELIM -f LIST FILE` is a line-oriented field extractor. `-s` suppresses lines without the delimiter; it does not make quoting work. Default delimiter is tab. `awk -F ','` with ordinary field splitting also treats a comma as a separator rather than tracking quote state [S4, S10]. Some AWK implementations have additional CSV-specific modes; that is not the same as plain `-F ','` and is not assumed here.

### RUN 03 — Observe silent corruption and misleading success

```bash
cut -d ',' -f2 input/quoted.csv
rc=$?
printf 'cut status=%s\n' "$rc" || exit 1
[ "$rc" -eq 0 ] || exit 1
awk -F ',' '{printf "physical=%d apparent_fields=%d\n",NR,NF}' input/good.csv || exit 1
cut -d ',' -f2 input/good.csv || exit 1
```

Expected:

```text
name
"Doe
cut status=0
physical=1 apparent_fields=3
physical=2 apparent_fields=4
physical=3 apparent_fields=1
physical=4 apparent_fields=3
physical=5 apparent_fields=3
name
"Doe
second line"
"Bob ""B"""
Lin
```

The apparent name `"Doe` is wrong. The continuation line has no comma and passes through ordinary `cut`; suppressing it would merely hide data. The Bob value is not decoded; literal quote doubling remains. Exit 0 proves that the utility performed its defined operation, not that it parsed a CSV row.

### RUN 04 — Why simple TSV must be validated

```bash
cut -f2 input/simple.tsv || exit 1
awk -F '\t' '{printf "line=%d fields=%d last_length=%d\n",NR,NF,length($NF)}' input/simple.tsv || exit 1
awk -F '\t' '{printf "line=%d fields=%d\n",NR,NF}' input/extra.tsv || exit 1
```

Expected:

```text
name
Doe, Jane
Lin
line=1 fields=3 last_length=4
line=2 fields=3 last_length=2
line=3 fields=3 last_length=0
line=1 fields=3
line=2 fields=4
```

A declared simple TSV can safely use these tools for extraction after verifying encoding, line/field boundaries and schema. The extra-tab fixture violates the contract. Width validation alone does not detect all semantic errors (e.g. a valid-width swapped field or two errors that cancel). If a producer allows literal embedded tabs, one cannot infer the correct field grouping from tab counts alone.

### RUN 05 — A physical-line split breaks CSV framing

```bash
split -l 2 -d -- input/good.csv output/chunk- || exit 1
printf 'first chunk LF count: '; wc -l < output/chunk-00 || exit 1
printf 'second chunk LF count: '; wc -l < output/chunk-01 || exit 1
cat output/chunk-00 output/chunk-01 output/chunk-02 > output/reassembled.csv || exit 1
cmp -- input/good.csv output/reassembled.csv || exit 1
printf '%s\n' 'raw reassembly matches; individual chunks not certified' || exit 1
```

Expected:

```text
first chunk LF count: 2
second chunk LF count: 2
raw reassembly matches; individual chunks not certified
```

GNU `split -l` counts physical lines with the default separator [S12]. Chunk 00 ends with an open quote; chunk 01 starts with the continuation. Byte-for-byte reconstruction does not make each chunk an independently parseable CSV document. Similarly, `sort` sorts physical lines, `uniq` compares adjacent physical lines, and `sed` substitutions may alter syntax. Use the proper parser before row-level sorting, filtering, chunking or converting delimiters. Do not manually remove `\r` from quoted data or concatenate multiple CSVs including duplicate headers.

## 8. Use a format-aware reader as a verification aid

A format-aware parser interprets quote state, field separators and logical record boundaries together. File 27 teaches csvkit or Miller and their implementation-specific flags. Neither is installed in the reference environment. Python's standard-library `csv.reader` is available and provides a small independent demonstration of parsed records [S6]. You do not need to write or understand Python syntax yet: run this supplied reference command and compare its escaped list representation against your hand-calculated values. It reads the specified synthetic file with UTF-8, newline handling delegated to the reader, comma delimiter and double-quote rules; `strict=True` requests the implementation's stricter error behavior, not full RFC validation. The output uses `repr` for safe visible delimiters/line breaks; it is not CSV output.

### RUN 06 — Inspect logical rows using a supplied reader

```bash
command -v python3 >/dev/null || exit 1
cat > output/show_rows.py <<'PY' || exit 1
import csv
import sys
with open(sys.argv[1], encoding='utf-8', newline='') as source:
    reader = csv.reader(source, delimiter=',', quotechar='"',
                        doublequote=True, skipinitialspace=False, strict=True)
    for index, row in enumerate(reader, 1):
        print(f'row={index} physical_end={reader.line_num} fields={len(row)} {row!r}')
PY
timeout 10s python3 output/show_rows.py input/good.csv
```

Expected:

```text
row=1 physical_end=1 fields=3 ['id', 'name', 'note']
row=2 physical_end=3 fields=3 ['001', 'Doe, Jane', 'first line\nsecond line']
row=3 physical_end=4 fields=3 ['002', 'Bob "B"', 'plain']
row=4 physical_end=5 fields=3 ['003', 'Lin', '']
```

`physical_end` is the number of input lines consumed at the end of that record, not a record index. The header is row 1. Note the leading zeros, embedded comma, embedded LF and decoded quotes. Three data rows, each width 3.

### RUN 07 — Compare LF, CRLF and missing final LF

```bash
timeout 10s python3 output/show_rows.py input/quoted.csv || exit 1
timeout 10s python3 output/show_rows.py input/crlf.csv || exit 1
timeout 10s python3 output/show_rows.py input/no-final.csv || exit 1
```

Expected:

```text
row=1 physical_end=1 fields=2 ['id', 'name']
row=2 physical_end=2 fields=2 ['001', 'Doe, Jane']
row=1 physical_end=1 fields=2 ['id', 'name']
row=2 physical_end=2 fields=2 ['001', 'Doe, Jane']
row=1 physical_end=1 fields=2 ['id', 'name']
row=2 physical_end=2 fields=2 ['001', 'Ada']
```

Different serialized bytes can have identical parsed values. The missing final LF case is accepted by the supplied reader. Compare semantic values for interoperability; compare raw bytes when the exact serialization itself is the contract. For embedded CRLF in a quoted field, newline handling must preserve the value if that is required by the contract.

### RUN 08 — Syntax failure, partial output and parser limitations

```bash
if timeout 10s python3 output/show_rows.py input/bad-quote.csv > output/bad.preview 2> output/bad.err; then
    printf '%s\n' 'Unexpected success' >&2; exit 1
else
    rc=$?
    [ "$rc" -eq 1 ] || exit 1
    printf 'malformed status=%s\n' "$rc"
fi
printf 'partial preview: '; cat output/bad.preview || exit 1
timeout 10s python3 output/show_rows.py input/stray-quote.csv || exit 1
```

Expected:

```text
malformed status=1
partial preview: row=1 physical_end=1 fields=3 ['id', 'name', 'note']
row=1 physical_end=1 fields=3 ['id', 'name', 'note']
row=2 physical_end=2 fields=3 ['001', 'Ad"a', 'ok']
```

A parser can emit correct earlier rows before finding an error. Do not publish that partial result. The supplied reader in the tested version accepts a stray quote in an unquoted field even with strict mode. This is a documented observation of the tested version, not permission to treat that spelling as valid strict RFC grammar. If an integration requires strict RFC-style lexical grammar, require a validator that enforces it and test explicitly. No general RFC conformance guarantee is made in this lesson.

## 9. Integrated mini-project — synthetic dataset intake audit

**Problem:** A team receives a small synthetic CSV export with three columns. Before later processing, prove that the agreed dialect is readable and records satisfy a small schema. Report only aggregate counts, never raw rows. The project is local and bounded; no database, network or deployment. This is not the module's separate ETL project or an enterprise ingestion system.

### 9.1 Contract and independent oracle

- Input: private, known regular fixture, at most 1 MiB, UTF-8 without BOM; reject NUL. Reader-defined comma/double-quote dialect as in §8, expecting LF or CRLF and allowing a final unterminated record; bare CR is also accepted by this reader and is not independently rejected by this audit. The chosen acceptance dialect is the installed reader's behavior, **not** full RFC lexical compliance; the stray-quote case remains a separately documented limitation. Reject blank records, wrong widths and unexpected header. Do not infer encoding or delimiter.
- Header exactly `id,name,note` in order; unique, not optional here.
- At least one data record, at most 1,000; ID is exactly three ASCII digits, unique. Name must contain at least one non-whitespace character. Note may be empty; preserve spaces, quotes and line breaks as parsed. Treat all fields as strings; no implicit null/type inference.
- Reject the whole run on any decoding, parsing, count or schema error. Output a small sanitized summary only after successful full scan. Report rejected reason (not raw field values). Do not claim an accurate logical-record count after a fatal parsing error.
- Independent expected results for `good.csv`: 3 data rows; 1 header; 5 physical input lines consumed; 1 empty note; 1 note containing LF; 3 unique IDs; parsed names `Doe, Jane`, `Bob "B"`, `Lin` (verified by manual oracle). No row data is included in published report.
- No spreadsheet compatibility or formula sanitization guarantee. No attempt to rewrite source data. Downstream exact grammar and security requirements may be stricter; stop if they differ.

### RUN 09 — Create bounded reference audit tool

The code is a provided learning aid. Study the contract, not the programming syntax. The tool checks a bounded synthetic file in memory, then parses incrementally from that bounded snapshot. A production parser needs stronger resource and filesystem controls; the supplied lab paths are private, fixed and trusted, not arbitrary external input paths.

```bash
cat > output/audit.py <<'PY' || exit 1
import csv
import io
import re
import sys
from pathlib import Path

class Reject(Exception):
    pass

try:
    with Path(sys.argv[1]).open('rb') as source:
        raw = source.read(1024 * 1024 + 1)
    if len(raw) > 1024 * 1024:
        raise Reject('size')
    if raw.startswith(b'\xef\xbb\xbf') or b'\0' in raw:
        raise Reject('bom-or-nul')
    text = raw.decode('utf-8', errors='strict')
    reader = csv.reader(io.StringIO(text, newline=''), delimiter=',',
                        quotechar='"', doublequote=True,
                        skipinitialspace=False, strict=True)
    if next(reader, None) != ['id', 'name', 'note']:
        raise Reject('header')
    seen = set()
    count = empty = multiline = 0
    for row in reader:
        if len(row) != 3:
            raise Reject('width')
        ident, name, note = row
        if not re.fullmatch(r'[0-9]{3}', ident):
            raise Reject('id')
        if ident in seen:
            raise Reject('duplicate-id')
        if not name.strip():
            raise Reject('empty-name')
        seen.add(ident)
        count += 1
        if count > 1000:
            raise Reject('row-limit')
        empty += (note == '')
        multiline += ('\n' in note or '\r' in note)
    if not count:
        raise Reject('no-data')
except Reject as exc:
    print(f'REJECT {exc}', file=sys.stderr)
    sys.exit(2)
except (OSError, UnicodeError, csv.Error):
    print('REJECT read-encoding-or-parse', file=sys.stderr)
    sys.exit(2)
print(f'data_rows={count} unique_ids={len(seen)} empty_notes={empty} multiline_notes={multiline} physical_lines={reader.line_num}')
PY
printf '%s\n' 'audit tool prepared'
```

Expected: `audit tool prepared`. The parser's default field-size limit can cause conservative rejection of very large fields even within the file size limit; no promise of accepting every possible record. The size limit and timeout are not production sandbox controls. One additional bound is memory for up to 1,000 distinct keys. The reader accepts bare CR as a line terminator; the project uses the reader-defined framing policy, with LF/CRLF as expected inputs, and does not independently certify newline grammar. For an LF/CRLF-only delivery require additional dialect validation. This limitation is explicit rather than treating the audit as a universal validator.

### RUN 10 — Verify a successful audit and publish a new report

```bash
(
    set -o pipefail
    tmp=$(mktemp output/.audit.XXXXXX) || exit 1
    trap 'rm -f -- "$tmp"' EXIT
    timeout 10s python3 output/audit.py input/good.csv > "$tmp" || exit 1
    printf 'data_rows=3 unique_ids=3 empty_notes=1 multiline_notes=1 physical_lines=5\n' > output/expected.txt || exit 1
    cmp -s -- "$tmp" output/expected.txt || exit 1
    # New-only publication in the trusted private directory; hard link fails if target exists.
    ln -T -- "$tmp" output/report.txt || exit 1
) && cat output/report.txt || exit 1
```

Expected:

```text
data_rows=3 unique_ids=3 empty_notes=1 multiline_notes=1 physical_lines=5
```

This local GNU `ln -T` [S11] creates a new destination name for the already complete regular staged file in the same filesystem; it fails if the destination exists. Cleanup removes only the owned staging name, not the report. No replacement, crash-durability, cross-filesystem, or concurrent/untrusted directory guarantee is claimed. If hard links are unavailable, retain verified staged output privately and mark publication pending; do not force overwrite. File 37 owns broader publication design. The expected file is a manual oracle, not a second invocation of the same parser.

### RUN 11 — Negative tests, reproducibility and source preservation

```bash
for f in short extra duplicate-header duplicate-id empty-name bad-quote blank header-only bom bad-utf8 nul bad-id no-header empty; do
    if timeout 10s python3 output/audit.py "input/$f.csv" > output/reject.preview 2> output/reject.err; then
        printf 'unexpected success: %s\n' "$f" >&2; exit 1
    else
        rc=$?
        [ "$rc" -eq 2 ] && [ ! -s output/reject.preview ] || exit 1
        printf '%s: ' "$f"; cat output/reject.err || exit 1
    fi
done
timeout 10s python3 output/audit.py input/good.csv > output/repeat.txt || exit 1
cmp -- output/repeat.txt output/report.txt || exit 1
cmp -- output/report.txt output/expected.txt || exit 1
sha256sum -c -- output/input.sha256 > output/hash-check.txt || exit 1
printf 'verified source hashes=%s\n' "$(wc -l < output/hash-check.txt)"
printf '%s\n' 'repeat and previous report unchanged'
```

Expected:

```text
short: REJECT width
extra: REJECT width
duplicate-header: REJECT header
duplicate-id: REJECT duplicate-id
empty-name: REJECT empty-name
bad-quote: REJECT read-encoding-or-parse
blank: REJECT width
header-only: REJECT no-data
bom: REJECT bom-or-nul
bad-utf8: REJECT read-encoding-or-parse
nul: REJECT bom-or-nul
bad-id: REJECT id
no-header: REJECT header
empty: REJECT header
verified source hashes=21
repeat and previous report unchanged
```

The negative tests must fail for the expected reason, not simply any nonzero code (e.g. missing Python or timeout is not data rejection). All rejected previews must be empty. Use fixed output filenames only in this private sandbox; their overwrites in this loop are explicitly limited to the owned diagnostic scratch files. An earlier successful report remains unchanged. Keep original source hashes, report and test evidence. For cleanup, leave the lab directory, record its exact path and follow the authorized lab policy to remove only that owned workspace after review; no recursive deletion command is needed.

### 9.2 Independent project extension (learner task, pending)

Create a fresh synthetic fixture with four IDs, one quoted comma, one doubled quote, one multiline note and one empty note. Calculate all parsed rows and counts manually before executing the supplied reader. Add at least four independent negative cases (e.g. duplicate ID, missing header, empty name, malformed quotation). Compare the audit result to your own expected report; show a failed run cannot change the known-good output. Verify source hashes and explain why the stray-quote case is not strict-RFC-certified. If Python is unavailable, do the paper trace and retain the actual tool gate as pending until File 27 can be completed using an admitted format-aware parser.

## 10. Troubleshooting and engineering decisions

| Symptom | Likely cause | Diagnostic / action |
|---|---|---|
| Name split at comma | Naive delimiter splitting | Compare hand-traced fields with parser values; switch to format-aware reader. |
| Extra row in `wc -l` | Embedded newline | Count parsed logical records, not physical lines. |
| Fewer lines than records | Missing final terminator | Inspect last bytes and contract; avoid blindly adding a row. |
| Header not recognized | BOM, wrong delimiter, missing/wrong header | Inspect bytes and explicit producer contract; reject mismatches rather than silently repairing. |
| Duplicate header silently mapped | Name-based projection with ambiguous names | Validate header list before constructing name mapping. |
| `001` changed to `1` | Type inference or spreadsheet coercion | Keep identifier strings; compare exact parsed values. |
| Empty field lost | Whitespace splitting or trimming | Choose explicit delimiter/quoting and missingness policy. |
| Field count differs | Wrong dialect, broken quoting or actual malformed record | Isolate minimal synthetic example; inspect byte and quote state; reject if unknown. |
| Partial output despite failure | Parser emitted earlier rows | Check status, stage, verify full result, do not publish partial output. |
| Two CSV files concatenated but extra header appears | Header treated as ordinary row | Parse both with declared headers; write one header with a proper writer later. |
| Displayed report has aligned columns but source differs | Display formatting is not serialization | Keep canonical source separate; verify parsed fields, not visual appearance. |
| TSV columns shifted | Embedded tab or incorrect whitespace splitting | Validate simple TSV contract; use appropriate parser or reject. |
| Formula-looking text in export | Spreadsheet interpretation | Do not open untrusted file as spreadsheet; apply target-specific export policy and verify separately. |

### 10.1 Performance and resource trade-offs

Line tools are often simple, fast and low-state for declared line-oriented formats, but correctness precedes speed. A CSV reader can process records incrementally, yet a single huge quoted field or unterminated quotation can consume substantial memory/time. Sorting, grouping, type inference and whole-table loading have further state costs. The project reads up to 1 MiB plus a sentinel byte before decoding, and retains up to 1,000 distinct IDs (briefly one additional ID before rejection); no constant-memory claim for arbitrary data. Avoid benchmarking on real workloads until resource admission and profiling lessons. No paid tools or cloud compute are needed.

### 10.2 Security and privacy

Treat parsed values as data, never shell commands, executable formulas or SQL fragments. Use literal arguments, no `eval`, no interpolated command programs. Do not dump real transaction records, prompts, keys or personal information into logs. CSV formula injection is a separate consumer risk: spreadsheet software may evaluate formula-like cells even when serialized with CSV quotes. Quoting for CSV syntax is not a spreadsheet security control; a target-specific policy and safe import mode are required, and some applications change escaping on save/reopen [S7]. Use only benign synthetic text in this exercise; do not open unknown CSVs in spreadsheets. Avoid globally stripping quotes, tabs, CR, spaces or control characters as a substitute for correct parsing. Preserve raw files under authorized storage and use independent validated output paths.

### 10.3 Parser selection decision

```text
Known producer contract?
  no  -> stop; obtain dialect, encoding, schema and examples
  yes -> simple line-based TSV with no embedded separators/newlines?
          yes -> validate width and semantic constraints; simple tools may suffice
          no  -> CSV or other structured format?
                  yes -> use matching format-aware parser; validate whole records
                  no  -> investigate format; do not guess from extension
  all paths: verify source integrity, status, parsed values and count reconciliation
```

For actual CSV CLI processing, File 27 introduces csvkit and Miller. csvkit can infer dialect/types; Miller has its own supported format modes. Record version and configure intended delimiter/quoting and string preservation rather than assuming defaults [S8, S9]. If not installed, use authorized compatible environment, documented examples or manual oracle; do not silently replace a required CSV parser with `cut`. Current online docs may be newer than installed versions. Native Linux, WSL, VM, container and BSD tool behavior depends on installed utilities, filesystem and locale. The current lesson uses GNU utilities and Python 3.13; no cross-platform tests have been run.

## 11. Independent exercises and mastery verification

Complete without copying the guided solution. Write predictions first, then compare a new fixture with the reference reader. Keep answers separate until after attempting.

1. Draw a two-column CSV with a name containing a comma and a double quote; serialize it and trace the quote states.
2. Given `id,name\n001,"A\nB"\n002,C` (literal escapes denote bytes), calculate LF count, logical rows and data rows.
3. Explain the difference between `001,Ada,`, `001,Ada`, and `001,Ada,""` with the three-column header.
4. Explain why `cut -s -d ',' -f2` still fails on the quoted example.
5. Draw a simple TSV with an empty final note; show its hex separator and expected width. Add a literal embedded tab and explain why the contract rejects it.
6. Design an exact header and missing-value policy for a synthetic ML classification dataset (ID, label, text). Include an identifier with leading zeros and a text field containing an LF.
7. Explain why byte equality is stronger than visual equality for serialization but does not prove valid schema or trusted provenance.
8. Give a negative case where a parser succeeds but schema validation fails, and one where a parser fails after emitting a valid header.
9. Explain why changing CRLF to LF within quoted data is potentially a semantic transformation.
10. Explain why correct CSV quoting does not prevent formula interpretation in a spreadsheet.

### Answer cues (read after attempt)

1. `001,"Doe, ""Jane"""` parses to `001` and `Doe, "Jane"` (one comma inside the quoted name).
2. LF count 3, logical rows 3 including header, data rows 2. Embedded LF increases LF count while missing final LF decreases it; these can cancel numerically without proving correctness.
3. Empty note, missing third field, empty note respectively; quotes do not intrinsically encode null.
4. `-s` only suppresses lines without a delimiter; quote state is still absent.
5. `001<TAB>Ada<TAB><LF>` has three fields and two `09` separators; an extra literal tab changes width.
6. Require an exact header and string ID; declare unique IDs, valid label set, multiline text parsing and allowed missingness. No statistical or feature engineering is needed.
7. Same bytes prove equivalence to a trusted byte reference; they do not prove domain validity. Different bytes can parse to identical values.
8. Duplicate ID with valid CSV syntax; unterminated quote after a header.
9. LF/CRLF inside a quoted field belongs to the field value; a blanket replacement changes it.
10. CSV quoting controls parsing; formula interpretation is an application behavior.

### Mastery assessment (proposed rubric)

| Component | Points | Required evidence |
|---|---:|---|
| Conceptual reasoning and grammar | 25 | Explain dialect, quoting, header, record boundaries and missingness without notes. |
| Hand-traced counts and values | 20 | Correct independent oracle on unseen fixture, byte arithmetic and logical row count. |
| Tool selection and command practice | 20 | Predict and demonstrate incorrect naive tools and correct parser behavior. |
| Independent intake audit | 25 | Positive and negative fixtures, correct statuses, no partial publication, repeat check. |
| Safety, limitations and evidence | 10 | Private workspace, original hashes, explicit parser/format limitations, no real data. |

Proposed pass: at least 80/100 and at least 70% in each component; every critical gate must pass regardless of total: correct quoted/multiline values, no silent record loss, no unauthorized writes or leaks, no partial result accepted, original hashes unchanged, and independently explain parser limitations. Paper-only completion is not live mastery. If a gate fails, revisit relevant section and rerun with fresh synthetic fixtures. Learner assessment remains pending.

## 12. Evidence and downstream handoff

Record date, workspace class (VM/WSL/native/container), tool versions, locale, dialect, header/schema, predicted rows, raw input SHA-256, commands, observed stdout/stderr/status, logical/physical count differences, test results, limitations and cleanup. Store only synthetic evidence. Record actual vs expected vs documented vs pending explicitly. The learner should retain a small golden CSV/TSV corpus for File 27, Lab 05 and future dataset profiling. This lesson does not generate those files. Do not claim all valid CSV dialects were tested or that the example audit meets enterprise security or schema requirements.

## 13. Technical source register

Targeted research on 2026-12-05. References are authoritative primary documentation or established security guidance; explanations and examples above are original and scoped to the lesson. Direct GNU HTML pages for cut/wc were inaccessible in this session; Linux manual mirrors plus installed versions and tests were used. Exact online docs may reflect a later patch/version. The full contents of every reference were not independently cross-checked line by line.

| ID | Reference | Verified relevance / limitation |
|---|---|---|
| S1 | [RFC 4180](https://www.rfc-editor.org/rfc/rfc4180) | Informational common CSV convention, headers, CRLF, quotes, optional final terminator. |
| S2 | [IANA text/tab-separated-values registration](https://www.iana.org/assignments/media-types/text/tab-separated-values) | Simple TSV header, tab separator, equal widths, embedded tabs disallowed; local empty-field extension is explicit. |
| S3 | [W3C Model for Tabular Data and Metadata on the Web](https://www.w3.org/TR/tabular-data-model/) | Separates tabular model and metadata; dialect and parsing considerations. |
| S4 | [cut(1)](https://man7.org/linux/man-pages/man1/cut.1.html) | Field extraction, default tab delimiter, no-delimiter line behavior; mirror may document newer version. |
| S5 | [wc(1)](https://man7.org/linux/man-pages/man1/wc.1.html) | LF counts versus byte counts; local test corroboration. |
| S6 | [Python 3.13 csv documentation](https://docs.python.org/3.13/library/csv.html) | Reader dialect, newline handling, string fields, strict mode and line_num; local patch version differs. |
| S7 | [OWASP CSV Injection](https://owasp.org/www-community/attacks/CSV_Injection) | Spreadsheet formula interpretation and limitations of escaping. |
| S8 | [csvkit documentation](https://csvkit.readthedocs.io/en/latest/) | Dialect sniffing and type inference caveats; tool not installed, File 27 scope. |
| S9 | [Miller file formats](https://miller.readthedocs.io/en/latest/file-formats/) | CSV/TSV format choices; tool not installed, File 27 scope. |
| S10 | [POSIX awk(1p)](https://man7.org/linux/man-pages/man1/awk.1p.html) | Record and field splitting, default whitespace behavior. |
| S11 | [ln(1)](https://man7.org/linux/man-pages/man1/ln.1.html) | Default new-only link behavior and GNU -T. |
| S12 | [split(1)](https://man7.org/linux/man-pages/man1/split.1.html) | Physical-line splitting and numeric suffixes. |

Cross-checks: RFC 4180 against W3C and Python reader docs for dialect interpretation; IANA TSV against W3C and known literal TSV bytes; cut/wc manual against local execution; Python reader against independently calculated row values and known negative fixtures; OWASP guidance informs separate spreadsheet boundary. These are targeted checks, not exhaustive conformance tests. The strict grammar illustration and the more permissive reference reader are intentionally distinguished. No performance measurement or test on the user's machine is claimed.

## 14. Authoring execution and correction evidence

Reference environment: Debian GNU/Linux 13 (trixie), GNU Coreutils 9.7, GNU Bash 5.2.37, mawk 1.3.4 20250131 and CPython 3.13.5 (`/usr/bin/python3`). The authoring harness extracted the actual 11 Bash blocks from the Markdown, ran them in order in a fresh temporary directory owned by an unprivileged user (`nobody`), with restricted PATH, C locale, no shell profile and a 45-second outer timeout on the final run. No installation, network, production input or host configuration changes were performed during tests. The overall status was 0 and the external stderr stream was empty; expected parser/rejection diagnostics were captured separately by the commands. The harness checked each block's final status and compared its stdout to the authored expected text (outer whitespace stripped). This is not a guarantee of all intermediate failure paths, arbitrary dialects, or user-machine behavior.

| Block | Status | Observed verification |
|---|---|---|
| 01 | PASS | 21 fixtures; exact manifest count. |
| 02 | PASS | Exact hex dumps; 5 LF for multiline CSV, 24/26 bytes for LF/CRLF pair, 1 LF for unterminated input. |
| 03 | PASS | Intentional incorrect `cut` output and status 0; AWK apparent widths 3,4,1,3,3. |
| 04 | PASS | Literal tab extraction and trailing empty field; extra tab creates width 4. |
| 05 | PASS | First two chunks have 2 LF each; raw reassembly equal. |
| 06 | PASS | Four logical rows, three data rows, exact field values and physical-line endpoints. |
| 07 | PASS | LF/CRLF pair parses identically; unterminated last record accepted. |
| 08 | PASS | Malformed input status 1 and partial preview; strict reader accepts stray quote. |
| 09 | PASS | Reference audit script created. |
| 10 | PASS | Golden summary matches; new-only report created. |
| 11 | PASS | 14 rejection cases with exact reasons and no report stdout, repeat report unchanged, 21 hashes verified. |

An independent author-side harness constructed literal expected fixture bytes and compared all 21 files and manifest hashes; computed the report from hand-specified parsed rows rather than rerunning the CSV parser as the oracle; verified the expected byte/count arithmetic, exact reassembly and repeat report. Four extra controlled checks passed: a second attempted report publication failed without altering the existing report or leaving staging names; the first chunk failed strict reader parsing after emitting its header; bare CR was accepted as a terminator by this reader; an embedded CRLF inside a quoted field was preserved by the reader with newline handling disabled in the input stream. These extra checks are not learner exercises or tests of all dialects. The authoring test harness is not a required learner programming task. The 11 Bash block tests, 14 rejection cases, 21 byte/hash comparisons and four extra checks overlap in scope; do not add them into an invented count of independent tests.

**Corrections and re-review:** Added explicit failure checks to successful extraction/splitting examples and script creation, clarified the bare-CR behavior and the difference between reader-defined acceptance and strict RFC grammar, and identified the optional Python prerequisite as a supplied aid rather than assumed programming knowledge. Reran all 11 available blocks and the independent verification after corrections; all expected stdout comparisons passed. Reviewed all 76 original criteria below. Direct GNU cut/wc documentation retrieval failed; manual mirrors and local tests were used. No actual csvkit/Miller execution, strict RFC conformance suite, arbitrary input fuzzing, adversarial/concurrent publication, cross-platform test, spreadsheet execution or production benchmark has been performed. Prior lesson files 20–25 matched pre-generation SHA-256 hashes.

## 15. Mandatory quality assurance and freeze

All 76 module-level review criteria from the attached prompt are accounted for in the scoped table. `Addressed` means guidance exists; `Bounded pass` means a specific execution/oracle test passed; `Structural pass` means the path/tree matched; `Conditional` means a mandatory verification limitation remains. `Reused` or `Out of scope` does not certify other topics. This review applies to File 26 only.

| # | Original criterion | Scoped status | Evidence / limitation |
|---:|---|---|---|
| 1 | Instruction compliance | Conditional | Lesson adaptation; exact older reference and full verification pending. |
| 2 | Curriculum alignment | Conditional | §1 scope aligned; complete upstream bodies unavailable. |
| 3 | Project tree coverage | Structural pass | 71 descendant entries match three available trees; only one file generated. |
| 4 | Topic completeness | Addressed | §§2–11 cover grammar, TSV, headers, quotes and pitfalls. |
| 5 | Technical accuracy | Conditional | §14 bounded execution; exhaustive dialect and platform conformance pending. |
| 6 | Source verification | Conditional | §13 targeted authoritative research; direct GNU retrieval and exhaustive corroboration incomplete. |
| 7 | Learning sequence | Addressed | §1.2 progressive theory, examples, practice and assessment. |
| 8 | Beginner accessibility | Addressed | §§2–5 plain-language definitions and trace. |
| 9 | Technical depth | Addressed | §§3–10 state model, trade-offs, negative tests. |
| 10 | Text and binary data accuracy | Bounded pass | §§3–6 known bytes and logical boundaries. |
| 11 | Character encoding accuracy | Conditional | UTF-8, BOM, NUL and invalid bytes tested; no exhaustive encoding coverage. |
| 12 | Data-volume calculation accuracy | Bounded pass | §5 and §14 independent 24/26-byte and record-count arithmetic. |
| 13 | Large-file inspection | Reused | §6 bounded byte inspection; File 03 owns large-file previews. |
| 14 | Grep accuracy | Out of scope | Owned by another lesson or separately scheduled deliverable; not certified here. |
| 15 | Regular expression accuracy | Reused | §9 ASCII ID check in supplied reference tool; regex lesson owns general syntax. |
| 16 | Shell quoting accuracy | Bounded pass | §§6–9 quoted paths, fixed format strings and literal heredocs. |
| 17 | Ripgrep accuracy | Out of scope | Owned by another lesson or separately scheduled deliverable; not certified here. |
| 18 | Field-extraction accuracy | Bounded pass | §7 intentional cut corruption and literal-tab success. |
| 19 | Dataset combination accuracy | Out of scope | Owned by another lesson or separately scheduled deliverable; not certified here. |
| 20 | Sorting accuracy | Out of scope | Owned by another lesson or separately scheduled deliverable; not certified here. |
| 21 | Locale-dependent behavior | Conditional | C locale pinned; other locale and Unicode behavior not exhaustively tested. |
| 22 | Deduplication accuracy | Out of scope | Owned by another lesson or separately scheduled deliverable; not certified here. |
| 23 | Character transformation | Reused | §§3–4 warn against delimiter/quote replacement. |
| 24 | Sed accuracy | Reused | §7 warns against naive sed rewrites; no new sed lesson. |
| 25 | Safe file editing | Bounded pass | §9 preserves inputs and new-only report; §14 collision check. |
| 26 | AWK processing accuracy | Bounded pass | §7 basic AWK separator example only. |
| 27 | AWK transformation accuracy | Reused | §7 width/length output; no advanced AWK topic duplicated. |
| 28 | Aggregation accuracy | Bounded pass | §9 counts checked against hand-written oracle. |
| 29 | Bulk-processing accuracy | Out of scope | Owned by another lesson or separately scheduled deliverable; not certified here. |
| 30 | Filename-handling safety | Reused | §6 fixed private paths; unusual filenames owned by earlier lessons. |
| 31 | Stream splitting and formatting | Bounded pass | §7 chunk breakage and exact reassembly. |
| 32 | Binary inspection accuracy | Reused / tested | §6 od view; File 22 owns binary inspection. |
| 33 | Encoding-conversion accuracy | Reused | §§3,6,9 UTF-8 admission; File 23 owns conversion. |
| 34 | Base64 accuracy | Out of scope | Owned by another lesson or separately scheduled deliverable; not certified here. |
| 35 | Line-ending normalization | Reused / tested | §§3,8 LF/CRLF and embedded CRLF; no blind normalization. |
| 36 | CSV and TSV accuracy | Conditional | Core lesson; reader-specific cases verified, full dialect conformance not claimed. |
| 37 | Structured CSV parsing | Conditional | §8 reference reader verified; File 27 owns missing csvkit/Miller execution. |
| 38 | JSON format accuracy | Out of scope | Owned by another lesson or separately scheduled deliverable; not certified here. |
| 39 | Jq processing accuracy | Out of scope | Owned by another lesson or separately scheduled deliverable; not certified here. |
| 40 | JSONL processing accuracy | Out of scope | Owned by another lesson or separately scheduled deliverable; not certified here. |
| 41 | YAML processing accuracy | Out of scope | Owned by another lesson or separately scheduled deliverable; not certified here. |
| 42 | Yq implementation compatibility | Out of scope | Owned by another lesson or separately scheduled deliverable; not certified here. |
| 43 | Compressed-stream processing | Out of scope | Owned by another lesson or separately scheduled deliverable; not certified here. |
| 44 | Log-processing accuracy | Reused | §10 data minimization and record boundaries; log parsing owned by File 33. |
| 45 | Data-validation accuracy | Bounded pass | §9 14 rejection cases, chosen parser-defined contract only. |
| 46 | Data-transformation correctness | Bounded pass | §§7–9 compare parsed values, report and byte reconstruction. |
| 47 | Streaming and memory behavior | Addressed | §10 bounded read and state; no production benchmark. |
| 48 | Pipeline failure handling | Bounded pass | §8 partial preview and nonzero status; §9 rejection handling. |
| 49 | Safe output publication | Bounded pass | §9 new-only local hard link, collision; File 37 owns full publication. |
| 50 | Idempotency and reproducibility | Bounded pass | §9 repeat report byte-identical; no general idempotency claim. |
| 51 | Large-data processing | Addressed | §§5,6,10 estimated volume and limits; scale topics deferred. |
| 52 | Data provenance accuracy | Reused | §12 evidence and source manifest, File 39 owns provenance. |
| 53 | Data-integrity verification | Bounded pass | §14 original hashes and independent byte/value oracles. |
| 54 | ETL project accuracy | Reused | §1 links Project 01; no separate project generation. |
| 55 | ML dataset profiling | Reused | §11 identifier and text contract; Project 02 remains scheduled. |
| 56 | AI inference log-analysis project | Out of scope | Owned by another lesson or separately scheduled deliverable; not certified here. |
| 57 | Command and pipeline verification | Conditional | 11 blocks tested; no universal parser or environment coverage. |
| 58 | Platform compatibility | Conditional | GNU and CPython reference environment only; no WSL/BSD/other tests. |
| 59 | Troubleshooting methodology | Addressed | §10 symptom, cause and corrective action. |
| 60 | Evidence integrity | Addressed | §§12–14 expected, observed, estimated, pending distinguished. |
| 61 | Practical applicability | Addressed | §§6–11 practical examples and independent project. |
| 62 | Practical safety and accessibility | Addressed | §6 private non-root, synthetic limits and fallback learning. |
| 63 | Data protection | Bounded pass | §§9,14 verified input hashes, no report overwrite. |
| 64 | Security and privacy | Addressed | §10 safe arguments, no real data, separate formula risk. |
| 65 | Redaction correctness | Out of scope | Owned by another lesson or separately scheduled deliverable; not certified here. |
| 66 | Resource and cost awareness | Addressed | §§5,6,10 explicit resource bounds, no paid compute. |
| 67 | Laboratory coverage | Reused | §§1,12 Lab 05 handoff; no claim of lab completion. |
| 68 | Practical project coverage | Addressed | §9 lesson-level mini-project; module projects remain pending. |
| 69 | Supporting document coverage | Reused | §12 evidence; supporting files separately scheduled. |
| 70 | Prerequisite management | Conditional | §1 entry diagnostics; upstream exact policies not all available. |
| 71 | Scope management | Addressed | §1 excludes programming curriculum and later parser/scale lessons. |
| 72 | Learning outcomes | Addressed | §1.2 learning outcomes. |
| 73 | Assessment coverage | Addressed | §11 questions, rubric and gates; learner pending. |
| 74 | Industry relevance | Addressed | §§2,9,10 practical data engineering, ML and operations. |
| 75 | Structural consistency | Structural pass | Exact filename and path; prior files unchanged. |
| 76 | Objective fulfillment | Conditional | Useful reviewed candidate; unresolved verification and previous freeze gates remain. |

### Finalization and change control

The file is a reviewed lesson candidate, not an approved frozen file. **Unconditional freeze is withheld** pending exact older upstream-reference verification, exhaustive applicable dialect/source and cross-platform validation, and inherited outstanding freeze obligations. csvkit and Miller are unavailable; their live workflows belong to File 27. The supplied CPython reader is intentionally not a universal RFC conformance validator. Do not interpret the successful bounded tests as learner mastery. The local dialect, fixture corpus, report-only project, resource bounds and rubric are authored instructional decisions, not changes to the project tree. No other topic file has been modified. Subsequent revisions require explicit authorization, versioning and re-review.

**Next scheduled file, subject to outstanding freeze requirements:** File 27/59 — `SC08-Structured-Data-CSV-TSV-JSON-JSONL-and-YAML/27-csvkit-or-miller-for-structured-csv-processing.md`.
