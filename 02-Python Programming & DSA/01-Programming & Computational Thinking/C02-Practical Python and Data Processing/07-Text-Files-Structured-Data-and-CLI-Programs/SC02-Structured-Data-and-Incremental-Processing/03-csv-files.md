# CSV Files — Structured Records, Validation, and Safe Transformation

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C02-Practical Python and Data Processing/`  
**Module:** `07-Text-Files-Structured-Data-and-CLI-Programs/`  
**Subcategory:** `SC02-Structured-Data-and-Incremental-Processing/`  
**File:** `03-csv-files.md`  
**Level:** Beginner → intermediate practical engineering  
**Baseline:** Python 3.13; standard library only  
**Suggested study time:** 4–6 focused hours including exercises (estimate).

## 1. Purpose and learning outcomes

Suppose a warehouse exports order quantities to a file. Your program needs to read every order, reject invalid quantities, calculate a total and produce another file. A row may include a product name containing a comma, a quoted note containing a newline, or an identifier beginning with zeros. A program that treats each comma as a column boundary or converts every value to a number can silently corrupt valid data.

This lesson moves from plain text to **structured records**. You will learn to separate three different responsibilities: decoding bytes into text, parsing CSV grammar into fields, and interpreting those fields according to an application data contract. These are different correctness boundaries. A syntactically valid CSV record can still be invalid for a business or ML pipeline.

By the end, you should independently be able to:

- Explain records, columns, headers, delimiters, quoting, escaping and dialects; distinguish physical lines from logical records.
- Read and write CSV with `csv.reader`, `csv.writer`, `csv.DictReader` and `csv.DictWriter`, including multiline and multilingual fields.
- Specify UTF-8 and `newline=''` at the text I/O boundary; explain why neither CSV nor a filename extension establishes encoding.
- Validate a known header, missing and surplus fields, required values, types, ranges and duplicate identifiers.
- Separate recoverable record validation failures from fatal framing, encoding and I/O failures; reconcile accepted and rejected counts only for a completed parse.
- Process records incrementally, explain memory trade-offs and implement explicitly bounded small-file processing without accidental overwrite.
- Identify spreadsheet formula interpretation risks, keep raw input private and produce reproducible tests and evidence.

## 2. Prerequisites, boundaries and study sequence

| Dependency | Entry capability | Remediation |
|---|---|---|
| Computer Fundamentals: storage, OS, terminal | File path versus content; run a script | Review working directory and normal-user permissions. |
| C01 modules 02–05 | Strings, lists, dictionaries, sets, loops, functions, conditions and integer conversion | Write a function validating a nonempty string and a bounded integer. |
| Module 06 | Specific exception handlers, explicit boundary validation, `with`, fail-fast versus recovery | Demonstrate `ValueError` and file closure on an ordinary exception. |
| 07.01 and 07.02 | Text modes, `Path`, context-managed access | Create a fresh file with `x`; explain why `w` is destructive. |
| 07.05 | UTF-8, strict decoding, LF and CRLF | Round-trip `বাংলা` and distinguish bytes from characters. |
| 07.12 | Private workspace, trusted paths, output policy | Explain why checking existence before opening does not enforce no-overwrite. |

Entry diagnostic: Is `'003'` the same business identifier as `'3'`? Can `int('abc')` succeed? Does closing a file undo writes? Can a quoted field contain a newline? Is a missing value the same as an empty string? Answer respectively: not unless the schema says so; no; no; yes; not necessarily. Revise the corresponding prerequisite if you cannot explain why.

Study order: mental model → predict and run demonstrations → validate a small record → test an integrated parser → independent exercises → mini-project → mastery review. Do not move on merely because a demonstration runs.

**Scope:** CSV syntax, standard library usage, small bounded data transformations and application-level checks are owned here. JSON serialization belongs to `04-json-and-serialization.md`; streaming bounds and chunk processing to 07.10; JSONL to 07.11; CLI, exit codes, logging and configuration to SC03. Module 17 owns comprehensive secure coding, Module 21 performance measurement, Module 09 testing architecture. Data engineering owns enterprise ingestion, distributed schema registries, orchestration and storage systems. We introduce only the small amount of binary I/O needed to enforce a raw-byte cap; binary internals belong to Module 15. No pandas or external packages are required.

## 3. Environment, reproducibility and safety contract

```sh
python --version
python -c "import sys; print(sys.executable)"
```

Use a supported Python 3.13 patch release, a trusted local machine and an ordinary account. Substitute your installed launcher (`python3` or `py -3.13`) if needed. Copy each complete Python block D1–D8 into a scratch script named `demo01.py` through `demo08.py`; copy T1 to `test_demo08.py` alongside them. Run from that scratch directory. These names are temporary learner-created files, not additions to the canonical project tree. Each file-based example owns a `TemporaryDirectory`; the context removes synthetic artifacts on ordinary exit. No downloads, external services or dependencies are needed. Unicode output is shown as text or escaped representations; use a UTF-8-capable terminal.

All practical activities use synthetic data and a private, stable directory with no concurrent writers, links, special files or untrusted directory entries. File names are fixed by the program, not supplied by a user. Never run these helpers against real customer files, a shared upload folder or an existing production report. The preceding safe-path lesson establishes why this trust assumption matters. Input is bounded to 4,096 raw bytes, at most 50 data records in the integrated example, at most 4,096 output bytes; other examples use smaller fixtures. Deliberate boundary tests use at most 4,097 bytes or 51 data records, one beyond the respective limit. These are teaching limits, not universal safe values. Do not enlarge fixtures to exhaust resources. Stop unexpected runs and investigate; no hard deadline, quota or process isolation is implemented. Use `x`/`xb` for new output, never rewrite source files. A failed write may leave a partial new output, which is not a successful result. Do not blindly retry; inspect only owned scratch output and repeat in a fresh workspace. No crash-durability guarantee is made.

## 4. CSV mental model and terminology

CSV is a text-based representation of tabular data. It is a format family, not a database, not a Python data structure and not a spreadsheet workbook. A common convention has a comma between fields, double quotes around fields needing protection, and CRLF record endings; other producers use semicolons, tabs, LF or different escape rules. Agree on the dialect and encoding before exchanging files. RFC 4180 describes a common format; it is informational, not a guarantee that every file with `.csv` follows it.

```csv
id,product,qty
0007,"Tea, green",3
0008,"Cup ""large""",2
```

| Term | Meaning | Example |
|---|---|---|
| Record (logical row) | One group of fields representing an item | `0007,"Tea, green",3` |
| Field | One value within a record | `Tea, green` |
| Column | Position or named attribute repeated across records | `qty` |
| Header | Optional first record naming columns | `id,product,qty` |
| Delimiter | Character separating fields outside quotes | comma |
| Quote character | Marks a field that can include delimiter or newline | `"` |
| Escape convention | Represents a literal special character | `""` inside a quoted field |
| Physical line | Segment separated by a line ending in the text | a fragment of a quoted note |
| Dialect | Collection of parser/writer conventions | comma, doublequote, CRLF |
| Schema | Application-defined field names, types, constraints | `qty` integer 0–1000 |

CSV has no universal built-in schema. Header presence, field order, identifier semantics, numeric locale, date format and null representation must be agreed externally. Even quoting a value does not guarantee that spreadsheet software keeps it as text. Python's ordinary CSV reader returns strings; `"0007"` and unquoted `0007` both become `'0007'`. Leading zeros survive parsing, but not `int('0007')`.

### Data flow and failure boundaries

```text
Owned source file (bytes)
        |
  UTF-8 strict decode                 -> UnicodeDecodeError: fatal
        |
  CSV parser (dialect/grammar)        -> csv.Error: fatal if framing uncertain
        |
  Record: list[str] or mapping
        |
  Header/shape/field/domain checks    -> bad header: fatal; bad row: policy
        |
  Typed records + count accounting
        |
  Transform and serialize
        |
  New output file (exclusive open)    -> OSError: fatal; possible partial write
```

The parser tracks whether it is outside a field, inside an unquoted field or inside a quoted field. Conceptually, it treats a comma outside quotes as a separator, a comma inside quotes as data, and a doubled quote within quotes as a literal quote. A newline inside a quoted field does not end the record. This is a simplified state-machine model, not a complete formal grammar or CPython implementation description. In CPython, the low-level CSV parser is implemented by `_csv`; application code should rely on documented behavior, not private implementation state.

### D1 — Why splitting on commas breaks

```python
import csv
from io import StringIO

text = 'id,product,qty\n0007,"Tea, green",3\n0008,"Cup ""large""",2\n'
print(text.splitlines()[1].split(','))
with StringIO(text, newline='') as stream:
    for row in csv.reader(stream, strict=True):
        print(row)
```

Expected output:

```text
['0007', '"Tea', ' green"', '3']
['id', 'product', 'qty']
['0007', 'Tea, green', '3']
['0008', 'Cup "large"', '2']
```

Trace: the naive split finds three commas and returns four fragments for the first data record. The CSV parser sees the second comma within quotes and keeps it within one field. On the next record it interprets a pair of quote characters as a literal quote. The header is just another list for `reader`. `StringIO` behaves like a text stream but lives in memory; this isolates parsing from the filesystem. It must still be closed. Predict how a naive `splitlines()` would handle a multiline note; verify in D2.

## 5. Reading CSV: records, fields and line numbers

Use `csv.reader(file, dialect='excel', **fmtparams)` with an iterable of text strings, commonly an open text file. `reader` is an iterator, not a list. `next(reader)` returns the next logical row and raises `StopIteration` when exhausted; `next(reader, None)` returns `None` at exhaustion. A `for` loop handles normal exhaustion automatically. The reader needs its underlying stream to remain open. `list(reader)` consumes all remaining records into memory; it is suitable only for known small inputs. It does not rewind after reaching the end.

### D2 — File-backed reading and multiline fields

```python
import csv
from pathlib import Path
from tempfile import TemporaryDirectory

with TemporaryDirectory() as directory:
    path = Path(directory) / 'notes.csv'
    with path.open('xb') as output:
        output.write('id,note\r\na,"first\r\nsecond"\r\nb,বাংলা\r\n'.encode('utf-8'))
    with path.open('r', encoding='utf-8', newline='') as stream:
        reader = csv.reader(stream, strict=True)
        for row in reader:
            print(reader.line_num, repr(row[1]), len(row))
    print('closed:', stream.closed)
```

Expected output:

```text
1 'note' 2
3 'first\r\nsecond' 2
4 'বাংলা' 2
closed: True
```

| Parser result | Physical lines consumed | Fields |
|---|---:|---:|
| header | 1 | 2 |
| record `a` | 2–3 | 2 |
| record `b` | 4 | 2 |

`line_num` reflects lines read by the underlying iterator, not the number of returned records; with an ordinary text-file iterator it is useful as the last physical line consumed. It is not a byte offset or necessarily the first line of the record. Record `a` contains an actual CRLF inside the value. The `repr` call makes those control characters visible. `newline=''` allows the text stream to recognize line endings while leaving them untranslated for CSV. If `newline=None`, an embedded CRLF can become LF before parsing. This can change the data even if the field count still looks correct.

Always choose the encoding separately. If a producer declares a UTF-8 BOM, explicitly agree whether to accept it with `utf-8-sig`; plain UTF-8 decoding preserves a leading BOM as U+FEFF, which may cause an exact header check to fail. Do not guess a legacy encoding merely because decoding succeeds. File 05 explains the text boundary in detail.

## 6. Writing CSV: quoting, newlines and round-trip correctness

`csv.writer(file, dialect='excel', **fmtparams)` serializes each iterable of values. `writerow(row)` writes one record (returns the result of the underlying write operation); `writerows(rows)` writes records from an iterable. Neither call closes the stream. Ordinary writer behavior converts non-string values into strings, with `None` represented by an empty field; this loses the distinction between null and empty text unless an explicit convention is used. Python 3.12+ introduces `QUOTE_NOTNULL` and `QUOTE_STRINGS`; only use such conventions when all consumers agree and the installed patch behavior has been verified. For portability here, use an explicit schema and ordinary strings.

### D3 — Generate a CSV safely and read it back

```python
import csv
from pathlib import Path
from tempfile import TemporaryDirectory

rows = [['id', 'note', 'qty'], ['0007', 'Tea, green', 3],
        ['0008', 'Cup "large"\r\nFragile', 2]]
with TemporaryDirectory() as directory:
    path = Path(directory) / 'report.csv'
    with path.open('x', encoding='utf-8', newline='') as stream:
        writer = csv.writer(stream, lineterminator='\r\n')
        writer.writerow(rows[0])
        writer.writerows(rows[1:])
    print(repr(path.read_bytes()))
    with path.open('r', encoding='utf-8', newline='') as stream:
        actual = list(csv.reader(stream, strict=True))
    print(actual == [['id', 'note', 'qty'], ['0007', 'Tea, green', '3'],
                     ['0008', 'Cup "large"\r\nFragile', '2']])
    try:
        with path.open('x', encoding='utf-8', newline=''):
            pass
    except FileExistsError:
        print('existing output protected')
```

Expected output:

```text
b'id,note,qty\r\n0007,"Tea, green",3\r\n0008,"Cup ""large""\r\nFragile",2\r\n'
True
existing output protected
```

The round trip preserves field values after interpreting numeric input as text. It does not guarantee the original byte representation of an arbitrary CSV file: writers can choose different quoting or line terminators. Here we additionally inspect the bytes of the generated file to verify the declared output convention. With `newline=''` the writer controls line terminators; otherwise on Windows an extra carriage return can be introduced when the writer already emits CRLF. Default `excel` output uses CRLF. The reader recognizes CR and LF independently of the writer's `lineterminator` setting. For arbitrary fields, keep CRLF here rather than adopting a custom LF-only output without checking standalone carriage returns and consumers.

## 7. Dialects, escaping and interoperability

| Parameter | Purpose | Example or caveat |
|---|---|---|
| `delimiter` | Single separator character | `';'` or `'\t'` |
| `quotechar` | Field quote marker | ` '"' ` is conventional |
| `doublequote` | Literal quote represented twice | `True`: `"A ""B"""` |
| `escapechar` | Special-character escape prefix | `'\\'` if producer agrees |
| `skipinitialspace` | Ignore spaces immediately after delimiter | Not a general whitespace normalization rule |
| `quoting` | Select quote behavior | `QUOTE_MINIMAL`, `QUOTE_ALL`, `QUOTE_NONE`, `QUOTE_NONNUMERIC` |
| `lineterminator` | Writer record separator | `'\r\n'` |
| `strict` | Request parser errors for certain invalid CSV | Not a complete conformance or schema checker |

`QUOTE_MINIMAL` quotes fields as necessary. `QUOTE_ALL` quotes every field; this changes representation, not trust. `QUOTE_NONE` disables quote processing and needs an escape strategy for special characters when writing. `QUOTE_NONNUMERIC` makes a reader convert unquoted fields to floats; it can fail on an unquoted header or text, lose identifier precision or impose inappropriate floating-point semantics. Do not use it for this lesson's schema. `csv.list_dialects()` exposes registered dialect names such as `excel`, `excel-tab` and `unix`; explicit format parameters may override a dialect. Registration changes shared module state; use explicit parameters for simple exercises. `csv.Sniffer` can suggest dialect/header candidates from a small sample, but ambiguous or truncated samples can fool it. Never silently accept its guess as a data contract. Prefer producer metadata; reject unexpected headers.

### D4 — Semicolon dialect and escape conventions

```python
import csv
from io import StringIO

with StringIO(newline='') as stream:
    writer = csv.writer(stream, delimiter=';', quotechar='"',
                        doublequote=False, escapechar='\\', lineterminator='\r\n')
    writer.writerow(['a', 'x;y', 'a"b'])
    print(repr(stream.getvalue()))
    stream.seek(0)
    reader = csv.reader(stream, delimiter=';', quotechar='"',
                        doublequote=False, escapechar='\\', strict=True)
    print(next(reader))
with StringIO('id;qty\na;3\n', newline='') as stream:
    print(next(csv.reader(stream)))
```

Expected output:

```text
'a;"x;y";a\\"b\r\n'
['a', 'x;y', 'a"b']
['id;qty']
```

In the last line, parsing the semicolon input using the default comma dialect succeeds syntactically but produces one field. This is a dangerous silent mismatch; exact header validation exposes it. Do not guess the delimiter from the operating system or change it automatically based on one suspicious row. Distinguish escaping within CSV from Python source-code escaping: the Python string `'\\'` contains one backslash. The printed representation escapes it again for readability.

## 8. Dictionary-based CSV APIs and schema shape

`csv.DictReader` maps each record to a dictionary. By default it obtains field names from the first record, which it excludes from data iteration; explicit `fieldnames` instead treats the first input record as data. Accessing `reader.fieldnames` may consume the header before iteration. For extra fields the default key `None` maps to a list; for missing fields the default value is `None`. You may customize these through `restkey` and `restval`, but avoid collisions with real header names. An empty field is `''`, not a missing field. Duplicate header names are particularly dangerous because dictionary keys must be unique: values can overwrite each other during mapping. Validate the raw `fieldnames` sequence before trusting any mapped data.

### D5 — Inspect ragged rows and header errors

```python
import csv
from io import StringIO

with StringIO('id,qty\na,3\nb\nc,\nd,2,extra\n\ne,1\n', newline='') as stream:
    reader = csv.DictReader(stream, strict=True)
    print(reader.fieldnames)
    for row in reader:
        print(reader.line_num, row)
with StringIO('id,id\na,b\n', newline='') as stream:
    reader = csv.DictReader(stream)
    print(reader.fieldnames, next(reader))
```

Expected output:

```text
['id', 'qty']
2 {'id': 'a', 'qty': '3'}
3 {'id': 'b', 'qty': None}
4 {'id': 'c', 'qty': ''}
5 {'id': 'd', 'qty': '2', None: ['extra']}
7 {'id': 'e', 'qty': '1'}
['id', 'id'] {'id': 'b'}
```

For this input, `DictReader` skips the completely blank physical line between records. A delimiter-only row such as `,` is not a blank line; it contains two empty fields. A whitespace-only line is not blank either. If a producer requires blank lines to be rejected or counted as records, use `csv.reader` with an explicit policy; do not split text into lines before parsing because that may damage quoted multiline data. For this lesson's main contract blank lines between data records are ignored by design; the header cannot be blank. A row with a quoted empty string remains a field. Check shape *before* conversion.

`DictWriter(file, fieldnames, restval='', extrasaction='raise', ...)` provides an explicit column order. `writeheader()` writes the field names; `writerow(mapping)` and `writerows(mappings)` serialize mappings. Missing keys use `restval`; extra keys raise by default (or can be ignored when explicitly requested). These are not business-validation checks. To require exact keys, compare `set(row)` with `set(fieldnames)` before writing. Do not rely on a default empty value to enforce required fields.

### D6 — Output order and missing keys

```python
import csv
from io import StringIO

with StringIO(newline='') as stream:
    writer = csv.DictWriter(stream, fieldnames=['id', 'qty'], lineterminator='\r\n')
    writer.writeheader()
    writer.writerow({'qty': 3, 'id': 'a'})
    writer.writerow({'id': 'b'})
    try:
        writer.writerow({'id': 'c', 'qty': 2, 'extra': 'unexpected'})
    except ValueError:
        print('extra key rejected')
    print(repr(stream.getvalue()))
```

Expected output:

```text
extra key rejected
'id,qty\r\na,3\r\nb,\r\n'
```

The second mapping is incomplete, yet the writer writes a blank field. A production exporter must enforce its own contract. In the integrated example only validated dictionaries reach the writer. Python 3.13 `DictReader` returns ordinary dictionaries (Python 3.6–3.7 returned `OrderedDict`); do not design compatibility assumptions around older runtimes unnecessarily.

## 9. Semantic validation, error classification and recovery

Define requirements *before* implementing. Use the roadmap's order schema as a deliberately narrow application example; the generic CSV API can represent many more values.

| Field | Raw CSV form | Accepted Python value | Rejection examples |
|---|---|---|---|
| Header | exactly `id,qty`, in this order | two names, no BOM | missing, extra, duplicated or reordered names |
| `id` | 1–16 ASCII lowercase letters/digits; leading letter required | same string, unique among accepted records | `''`, `A`, `a-b`, repeated accepted ID |
| `qty` | 1–4 ASCII digits, no signs/spaces; leading zeros allowed | integer 0–1000 | `-1`, `1001`, `1.5`, ` 3`, non-ASCII digits |

These rules are choices for a synthetic order feed, not universal CSV rules. Preserve identifiers exactly. Convert quantity only after validating its lexical form; Python's `int` accepts some strings (whitespace, signs, underscores, Unicode digits) that this particular contract rejects. An application may want different rules, but should document them. A rejected record does not reserve its ID; only accepted IDs enter the set. This makes the first valid occurrence win, not necessarily the first physical occurrence. Do not silently trim fields or convert blanks to zero.

### Error policy decision table

| Condition | Classification | Strict mode | Quarantine mode |
|---|---|---|---|
| Missing input, permission failure, decode error | File/transport failure | Abort | Abort |
| Empty file, incorrect header | Dataset contract failure | Abort | Abort |
| Parser detects broken framing, e.g. unterminated quote | Grammar failure | Abort | Abort |
| Input/record budget exceeded | Resource contract failure | Abort | Abort |
| Ragged row or invalid field | Record failure | Abort | Count and reject that parsed record |
| Duplicate accepted ID | Record failure | Abort | Count and reject that parsed record |
| Existing output or write failure | Output failure | Abort | Abort |

`strict=True` makes the parser raise `csv.Error` for certain malformed inputs, but not for all conceivable deviations from a formal grammar. It does not catch ragged records, duplicate headers, nonnumeric quantities or every suspicious quote. Do not use `strict=True` as a claim of complete RFC conformance. If framing is lost, the next physical line might be part of a quoted field; continuing from it risks accepting corrupt data. Quarantine therefore means only *successfully framed, individually invalid records* here. We retain record numbers and reason codes, not raw rejected values or a copy of sensitive payloads. An uncompleted parse must not report complete reconciliation. An exception carries failure; a caller must not label it a successful run.

### D7 — Grammar failure and a field-size limit

```python
import csv
from io import StringIO

with StringIO('id,qty\na,"3\nb,2\n', newline='') as stream:
    reader = csv.reader(stream, strict=True)
    print(next(reader))
    try:
        next(reader)
    except csv.Error:
        print('grammar error after lines:', reader.line_num)
old_limit = csv.field_size_limit()
try:
    csv.field_size_limit(4)
    with StringIO('abcde,1\n', newline='') as stream:
        try:
            next(csv.reader(stream, strict=True))
        except csv.Error:
            print('field too large')
finally:
    csv.field_size_limit(old_limit)
print('limit restored:', csv.field_size_limit() == old_limit)
```

Expected output:

```text
['id', 'qty']
grammar error after lines: 3
field too large
limit restored: True
```

The parser read two further lines trying to finish the quote; the last physical line is not an independently trustworthy record. `field_size_limit()` returns the current parser limit and optionally changes it. It limits a parsed field, not total bytes, column count, record count or aggregate memory; in the text parser it is not a raw-byte budget. It is shared state within the interpreter, so do not change it concurrently in unrelated tasks. This isolated demonstration restores it in `finally`. The integrated example instead caps total raw bytes before decoding and never changes shared parser settings; it assumes an ordinary unmodified parser limit sufficient for its tiny fixtures. If a lower limit was configured by a caller, the parser may reject earlier, which remains fatal.

## 10. Guided engineering implementation — Bounded order-feed cleaner

This is the first small integration of parsing, validation, transformation and publication in SC02. The output is CSV, not JSON: the module project will reuse this parsing policy and introduce JSON in the next lesson. The helper receives a trusted `Path` to an already-created private workspace. It reads `orders.csv`, writes `accepted.csv` only after completing validation and serialization, and returns a summary. Neither name is externally supplied. A separate pure validation function returns either a typed record or a reason code; it does not touch files.

**Contract:** UTF-8 without BOM, comma delimiter, doublequote convention, exact `id,qty` header; CRLF, LF and standalone CR record separators are recognized by the selected parser; output is always CRLF. Blank lines between records ignored by `DictReader`. Header-only dataset is valid and produces a header-only output. No auto-detection, data repair or implicit deduplication. `mode` is either `strict` or `quarantine`; any other mode fails before I/O. Input limit 4,096 raw bytes, at most 50 data records yielded, output at most 4,096 bytes. Exact limits are inclusive. The caller supplies only regular files in a private stable directory. No external filename acceptance or symlink defense is claimed. All accepted values fit within the ASCII schema, and the fixed output header and allowed values prevent formula-like cells in this particular export; this is not a generic spreadsheet sanitization function.

**Algorithm:** (1) validate mode; (2) read at most limit + 1 bytes and reject oversize before decoding; (3) decode strictly; (4) construct a text parser and check header; (5) iterate and validate shape, lexical content, numeric range and duplicate accepted ID; (6) record bounded reasons or fail immediately; (7) serialize the accepted records into a bounded memory stream; (8) create output exclusively and return summary only after context exit succeeds. Steps 2–7 precede publication. The source handle is already closed when the parser runs. This is a **bounded small-input implementation that materializes input and accepted records**, not a true large-file streaming pipeline. Its incremental record loop is transferable to File 10.

### D8 — Complete implementation and example

```python
import csv
from io import StringIO
from pathlib import Path
from tempfile import TemporaryDirectory

HEADER = ['id', 'qty']
MAX_BYTES = 4096
MAX_RECORDS = 50
MAX_OUTPUT_BYTES = 4096
LETTERS = 'abcdefghijklmnopqrstuvwxyz'
DIGITS = '0123456789'


def validate_row(row, seen):
    if None in row or row['id'] is None or row['qty'] is None:
        return None, 'shape'
    identifier = row['id']
    quantity = row['qty']
    if (not 1 <= len(identifier) <= 16
            or identifier[0] not in LETTERS
            or any(ch not in LETTERS + DIGITS for ch in identifier)):
        return None, 'id'
    if (not 1 <= len(quantity) <= 4
            or any(ch not in DIGITS for ch in quantity)):
        return None, 'qty_format'
    number = int(quantity)
    if not 0 <= number <= 1000:
        return None, 'qty_range'
    if identifier in seen:
        return None, 'duplicate_id'
    return {'id': identifier, 'qty': number}, None


def clean_orders(root, mode='strict'):
    if mode not in ('strict', 'quarantine'):
        raise ValueError('invalid processing mode')
    with (root / 'orders.csv').open('rb') as source:
        raw = source.read(MAX_BYTES + 1)
    if len(raw) > MAX_BYTES:
        raise ValueError('input byte limit exceeded')
    text = raw.decode('utf-8', errors='strict')
    accepted = []
    rejected = []
    seen = set()
    total = 0
    with StringIO(text, newline='') as stream:
        reader = csv.DictReader(stream, delimiter=',', quotechar='"',
                                doublequote=True, strict=True)
        if reader.fieldnames != HEADER:
            raise ValueError('invalid header')
        for row in reader:
            total += 1
            if total > MAX_RECORDS:
                raise ValueError('record limit exceeded')
            record, reason = validate_row(row, seen)
            if reason is not None:
                if mode == 'strict':
                    raise ValueError(f'record {total}: {reason}')
                rejected.append({'record': total, 'end_line': reader.line_num,
                                 'reason': reason})
                continue
            accepted.append(record)
            seen.add(record['id'])
    # Reached normal EOF; only now is full accounting meaningful.
    with StringIO(newline='') as stream:
        writer = csv.DictWriter(stream, fieldnames=HEADER,
                                lineterminator='\r\n')
        writer.writeheader()
        writer.writerows(accepted)
        payload = stream.getvalue().encode('utf-8')
    if len(payload) > MAX_OUTPUT_BYTES:
        raise ValueError('output byte limit exceeded')
    with (root / 'accepted.csv').open('xb') as output:
        output.write(payload)
    return {'total': total, 'accepted': len(accepted),
            'rejected': len(rejected), 'reasons': rejected}


def main():
    fixture = b'id,qty\na,3\nb,-1\nc,2\n'
    with TemporaryDirectory() as directory:
        root = Path(directory)
        with (root / 'orders.csv').open('xb') as stream:
            stream.write(fixture)
        try:
            clean_orders(root, mode='strict')
        except ValueError as exc:
            print('strict:', str(exc))
        print('strict published:', (root / 'accepted.csv').exists())
        print(clean_orders(root, mode='quarantine'))
        print(repr((root / 'accepted.csv').read_bytes()))
        print('source unchanged:', (root / 'orders.csv').read_bytes() == fixture)


if __name__ == '__main__':
    main()
```

Expected output:

```text
strict: record 2: qty_format
strict published: False
{'total': 3, 'accepted': 2, 'rejected': 1, 'reasons': [{'record': 2, 'end_line': 3, 'reason': 'qty_format'}]}
b'id,qty\r\na,3\r\nc,2\r\n'
source unchanged: True
```

### Walkthrough and invariants

| Step | Raw record | Accepted IDs afterward | Accepted count | Reject count | Total observed |
|---|---|---|---:|---:|---:|
| Initialize | header | empty | 0 | 0 | 0 |
| 1 | `a,3` | `{a}` | 1 | 0 | 1 |
| 2 | `b,-1` | `{a}` | 1 | 1 | 2 |
| 3 | `c,2` | `{a,c}` | 2 | 1 | 3 |

The `validate_row` function receives a mapping from a `DictReader` whose exact header is already checked; arbitrary dictionaries are not its public input contract. The initial condition rejects missing columns and surplus data. Short-circuit evaluation protects `identifier[0]` when the length is invalid. We restrict quantity syntax before conversion, so `int` receives at most four ASCII digits. `seen` is read by validation but only changed by the caller when a record is accepted. The negative quantity in the fixture fails the format rule rather than the range rule because signs are forbidden. The `end_line` is a diagnostic physical line endpoint, not a logical record ordinal.

In quarantine mode, after each completed iteration, `total == len(accepted) + len(rejected)` and `len(seen) == len(accepted)` hold. At normal EOF, the quantity sum is 3 + 2 = 5; no rejected quantity contributes. The output contains the header plus two accepted records in input order. In strict mode the second record raises before any destination is created, even though the first record was accepted in memory. In either mode an unexpected parser or I/O exception propagates. No broad exception handler pretends that the run succeeded. The `main` guard allows the functions to be imported for tests without creating a workspace.

A parse error after valid records is still fatal; the implementation does not publish a partial *logical* result. This is distinct from an I/O failure during the final write, which can leave a partial physical output. Exclusive creation prevents truncating an existing file. It is not an atomic all-or-nothing publication mechanism and does not guarantee durability. The eventual module project should choose an appropriate staged publication policy (File 12). A run that fails does not return a summary; the caller can report failure and, in a later CLI lesson, separately report explicitly incomplete progress if desired.

## 11. Automated verification and regression tests

Save the next block as `test_demo08.py` beside `demo08.py`. We use a minimal `unittest` fixture so that the expected outcomes are independently expressed and remain active under `python -O`. `setUp` creates a fresh directory for each test; `addCleanup` schedules its cleanup even if a test fails. `self.assertRaises` verifies an exception type rather than relying on a printed message. `self.assertEqual` compares independently specified expected data. The testing module later explains class-based fixtures in detail; for now follow this pattern without needing to implement a testing framework. All tests use synthetic files created exclusively in their own workspace.

### T1 — Tests for the integrated implementation and CSV round-trip

```python
import csv
from io import StringIO
from pathlib import Path
from tempfile import TemporaryDirectory
import unittest

from demo08 import clean_orders, MAX_BYTES, MAX_RECORDS


class CsvTests(unittest.TestCase):
    def setUp(self):
        directory = TemporaryDirectory()
        self.addCleanup(directory.cleanup)
        self.root = Path(directory.name)
        self.source = self.root / 'orders.csv'
        self.output = self.root / 'accepted.csv'

    def fixture(self, raw):
        with self.source.open('xb') as stream:
            stream.write(raw)

    def assert_fatal(self, raw, error=ValueError, mode='quarantine'):
        self.fixture(raw)
        with self.assertRaises(error):
            clean_orders(self.root, mode)
        self.assertFalse(self.output.exists())
        self.assertEqual(self.source.read_bytes(), raw)

    def test_valid_boundaries(self):
        raw = b'id,qty\na,0000\nb,1000\n'
        self.fixture(raw)
        self.assertEqual(clean_orders(self.root),
                         {'total': 2, 'accepted': 2, 'rejected': 0, 'reasons': []})
        self.assertEqual(self.output.read_bytes(), b'id,qty\r\na,0\r\nb,1000\r\n')
        self.assertEqual(self.source.read_bytes(), raw)

    def test_quarantine_and_counts(self):
        self.fixture(b'id,qty\na,3\nb,-1\nc,2\n')
        result = clean_orders(self.root, 'quarantine')
        self.assertEqual(result, {'total': 3, 'accepted': 2, 'rejected': 1,
                          'reasons': [{'record': 2, 'end_line': 3,
                                       'reason': 'qty_format'}]})
        self.assertEqual(self.output.read_bytes(), b'id,qty\r\na,3\r\nc,2\r\n')

    def test_strict_does_not_publish(self):
        self.assert_fatal(b'id,qty\na,3\nb,-1\n', mode='strict')

    def test_shape_and_empty(self):
        self.fixture(b'id,qty\na\nb,3,x\nc,\n,2\n')
        result = clean_orders(self.root, 'quarantine')
        self.assertEqual((result['total'], result['accepted'], result['rejected']), (4, 0, 4))
        self.assertEqual([r['reason'] for r in result['reasons']],
                         ['shape', 'shape', 'qty_format', 'id'])
        self.assertEqual(self.output.read_bytes(), b'id,qty\r\n')

    def test_duplicate_and_first_valid_wins(self):
        self.fixture(b'id,qty\na,-1\na,3\na,4\n')
        result = clean_orders(self.root, 'quarantine')
        self.assertEqual([r['reason'] for r in result['reasons']],
                         ['qty_format', 'duplicate_id'])
        self.assertEqual(self.output.read_bytes(), b'id,qty\r\na,3\r\n')

    def test_quantity_policy(self):
        self.fixture('id,qty\na,1001\nb,+2\nc, 3\nd,৩\ne,1_0\nf,00000\n'.encode('utf-8'))
        result = clean_orders(self.root, 'quarantine')
        self.assertEqual([r['reason'] for r in result['reasons']],
                         ['qty_range'] + ['qty_format'] * 5)
        self.assertEqual(result['accepted'], 0)

    def test_header_only(self):
        self.fixture(b'id,qty\n')
        result = clean_orders(self.root)
        self.assertEqual(result['total'], 0)
        self.assertEqual(self.output.read_bytes(), b'id,qty\r\n')

    def test_empty_input(self):
        self.assert_fatal(b'')

    def test_duplicate_header(self):
        self.assert_fatal(b'id,id\na,b\n')

    def test_wrong_dialect_header(self):
        self.assert_fatal(b'id;qty\na;3\n')

    def test_bom_header(self):
        self.assert_fatal(b'\xef\xbb\xbfid,qty\na,3\n')

    def test_invalid_utf8(self):
        self.assert_fatal(b'id,qty\na,3\n\xff', UnicodeDecodeError)

    def test_fatal_grammar_after_valid_record(self):
        self.assert_fatal(b'id,qty\na,3\nb,"2\nc,4\n', csv.Error)

    def test_blank_policy_and_multiline_endpoint(self):
        self.fixture(b'id,qty\n\na,1\nb,"2\n3"\nc,4\n')
        result = clean_orders(self.root, 'quarantine')
        self.assertEqual(result, {'total': 3, 'accepted': 2, 'rejected': 1,
                          'reasons': [{'record': 2, 'end_line': 5,
                                       'reason': 'qty_format'}]})
        self.assertEqual(self.output.read_bytes(), b'id,qty\r\na,1\r\nc,4\r\n')

    def test_exact_byte_limit(self):
        header = b'id,qty\n'
        self.fixture(header + b'\n' * (MAX_BYTES - len(header)))
        self.assertEqual(clean_orders(self.root)['total'], 0)

    def test_oversize_raw(self):
        header = b'id,qty\n'
        # All blank lines would otherwise be ignored; no unrelated row error.
        self.assert_fatal(header + b'\n' * (MAX_BYTES + 1 - len(header)))

    def test_exact_record_limit(self):
        raw = b'id,qty\n' + b''.join(f'a{i},1\n'.encode() for i in range(MAX_RECORDS))
        self.fixture(raw)
        self.assertEqual(clean_orders(self.root)['accepted'], MAX_RECORDS)

    def test_record_limit(self):
        raw = b'id,qty\n' + b''.join(f'a{i},1\n'.encode() for i in range(MAX_RECORDS + 1))
        self.assert_fatal(raw)

    def test_existing_output_preserved(self):
        raw = b'id,qty\na,3\n'
        self.fixture(raw)
        with self.output.open('xb') as stream:
            stream.write(b'keep me')
        with self.assertRaises(FileExistsError):
            clean_orders(self.root)
        self.assertEqual(self.output.read_bytes(), b'keep me')
        self.assertEqual(self.source.read_bytes(), raw)

    def test_missing_source(self):
        with self.assertRaises(FileNotFoundError):
            clean_orders(self.root)
        self.assertFalse(self.output.exists())

    def test_invalid_mode_before_io(self):
        with self.assertRaisesRegex(ValueError, 'invalid processing mode'):
            clean_orders(self.root, 'unknown')
        self.assertFalse(self.output.exists())

    def test_quoted_and_multilingual_round_trip(self):
        expected = [['id', 'note'], ['0007', 'Tea, green'],
                    ['0008', 'বাংলা "quoted"\r\nsecond']]
        with self.source.open('x', encoding='utf-8', newline='') as stream:
            csv.writer(stream, lineterminator='\r\n').writerows(expected)
        with self.source.open('r', encoding='utf-8', newline='') as stream:
            actual = list(csv.reader(stream, strict=True))
        self.assertEqual(actual, expected)
        self.assertTrue(stream.closed)


if __name__ == '__main__':
    unittest.main()
```

Run:

```sh
python demo08.py
python -m unittest -v test_demo08
python -O -m unittest -v test_demo08
```

Expected: 22 tests, all passing, on the selected baseline. The elapsed time and temporary paths are environment-dependent. Tests are not proof of all possible behavior. In particular the output budget cannot be reached with current 50-record/16-character-ID constraints; it is a defensive invariant for future contract changes, not a demonstrated failure path of the default contract. Add an independent test for leading-zero identifier preservation in a schema that permits numeric identifiers (the generic D3 already demonstrates CSV preservation). Test a controlled failure after parsing: use an existing destination; never induce a disk-full condition or modify real permissions. For permission errors, explain expected propagation; only use an isolated authorized environment for actual permission tests.

## 12. Incremental processing, complexity and resource trade-offs

CSV iteration processes one *logical record* at a time. For a small trusted fixture you can calculate a running sum without storing every parsed row. In an already validated feed, initialize `count = 0` and `quantity_sum = 0` before the loop, then for each valid parsed mapping increment `count += 1` and `quantity_sum += int(row["qty"])`. When the loop ends normally, these counters represent the accepted records and their sum; neither counter stores the rows. For untrusted feeds, keep all the boundary and recovery checks described above, and update the counters only for accepted records. For example, inside a valid, already schema-checked loop, `total_qty += number` accumulates accepted quantities. If rejected data must be counted, keep counters. Do not confuse iterating over raw text lines with iterating over CSV rows: only the latter respects quoted newlines. A read-ahead buffer may consume more bytes than the record currently returned; it does not mean those bytes have been validated as records yet.

Let B be input bytes, C decoded code points, R logical data records, F fields in the largest record, L the maximum total characters in a record, U distinct accepted IDs, and S output bytes. For the simple UTF-8 lab C is at most B. A sequential parse of ordinary well-formed input plus linear lexical validation is approximately O(B + S) work, assuming normal dictionary/set behavior; actual I/O latency, hash behavior and implementation costs vary. Each membership operation in `seen` has expected constant-time lookup for bounded identifiers, not a guarantee against every workload. The output size is bounded by 8 header bytes plus at most 50 × (16 ID bytes + 1 comma + 4 quantity digits + 2 CRLF bytes) = 1,158 bytes. This is an upper bound, not a measurement. It explains why the 4,096-byte output cap is defensive. Quantity representations with leading zeros may shrink after conversion.

| Approach | Retained state | Appropriate use |
|---|---|---|
| `list(csv.reader(f))` | All records, field objects and text | Small fixtures, exploratory work only |
| `for row in reader` with count/sum | Current record, parser/decoder buffers, counters | Incremental scans when record and input limits are enforced |
| Iteration with `seen` | Current record + O(U) identifiers | Duplicate detection; must bound U or use another design |
| D8 | Raw bytes, decoded text, accepted/rejected collections, output text and bytes | Explicitly bounded small-file validation and before-publication checks |

D8 uses O(B + S + R) auxiliary storage under its narrow fixed-field contract (object overhead and duplicate strings matter); it is not constant-memory for arbitrary input. A single huge field or many fields can cause allocation before the application gets a row. `field_size_limit` alone does not bound total record width, number of records, total bytes or time. This lesson enforces the raw cap *before* parsing so even malformed files remain small. File 10 will address bounded incremental input and accumulator policies. In enterprise systems, disk-backed unique indexes, partitioning or databases may be better than retaining an unbounded set, but those designs are beyond this lesson. Do not claim that a benchmark or a memory bound has been verified without measuring the actual process and workload.

## 13. Security, privacy and spreadsheet compatibility

A valid CSV file is still untrusted data. Treat every external field as text until validation succeeds; never evaluate it as Python code, SQL or a command. Data interpreted by another application can have additional risks. For instance, spreadsheet software may interpret a field beginning with `=`, `+`, `-`, `@`, control characters or some locale-specific equivalents as a formula. CSV quoting controls field boundaries, not spreadsheet evaluation. Quoting every field does not make arbitrary spreadsheet exports safe. Spreadsheet behavior varies with locale, application, import configuration and saving/reopening; there is no single universal escaping strategy safe for every consumer.

For machine-to-machine CSV, preserve domain values and validate the documented contract. For a separate human-facing spreadsheet export, decide which text can be rejected, explicitly imported as text or transformed according to a consumer-specific policy; disclose any value changes. Test the actual spreadsheet and version before claiming mitigation. A numeric negative value can be legitimate for another domain, so indiscriminately removing leading characters is not a general solution. In this lab the narrow `id` and nonnegative integer schema means the serialized values cannot start with formula markers. Do not extend that claim to D3 or arbitrary text columns. Do not open formula-like fixtures in spreadsheet software; verify with Python only. Use synthetic harmless strings for classification exercises.

Do not put raw rejected rows into logs, error messages or report summaries by default. A record number, controlled reason and counts are sufficient for this exercise. A real quarantine store requires authorization, retention rules, access controls and protection against further processing of unsafe content. A CSV cell may also contain text that attempts to instruct an AI system; it is data, not an instruction or authorization. The later secure-coding and AI-assisted coding curriculum owns deeper controls. For path safety use fixed filenames in the private workspace; arbitrary user paths are outside D8's contract. Never treat `csv.Error` as permission to skip arbitrary physical lines or a validation failure as permission to overwrite input.

## 14. Debugging and engineering design

| Symptom | Likely cause to investigate | Small reproducible check / correction |
|---|---|---|
| One field contains the whole row | wrong delimiter | compare parsed header with contract; use explicit dialect |
| Extra columns for a product name | naive split or invalid quoting | run D1; parse with `csv.reader` |
| Multiline note split into two rows | line-oriented processing instead of CSV grammar | run D2 and inspect `line_num` |
| Embedded CRLF becomes LF | newline translation at text layer | compare byte fixture and `repr` with `newline=''` |
| Strange first header character | BOM or incorrect encoding | inspect only synthetic initial bytes; apply documented policy |
| `None` value vs `''` | missing column vs empty field | run D5 and check both separately |
| `csv.Error` | grammar or parser field limit | inspect controlled fixture and last consumed line; abort if framing uncertain |
| `ValueError` from conversion | invalid lexical value | validate first; test signs, spaces and Unicode digits |
| `FileExistsError` | existing output | preserve destination; new authorized target only |
| `PermissionError` / `OSError` | file access or write failure | confirm authorized workspace; do not elevate privileges blindly |
| Counts do not reconcile | dropped or double-counted parsed records | trace each yielded record and compare independent expected count |
| Output is valid CSV but wrong | schema, ordering or transformation defect | reparse output and compare typed expected values, not just presence |

Debug by reproducing the smallest synthetic input, predicting the exact parsed fields, comparing actual output, identifying the first incorrect boundary, fixing one cause, then rerunning both the failing case and regression suite. Never solve a parse problem by setting `errors='ignore'` or catching every exception and continuing. `strict=True` is not a substitute for domain checks. A useful design separates pure validation from I/O and orchestration; D8 deliberately retains a small `clean_orders` orchestration function rather than introducing premature classes or a framework. Larger applications can later split acquisition, parser, domain rules, accounting and publishing into independently testable interfaces. For a schema change, document input and output compatibility, avoid silently changing identifier meaning and test both old and new fixtures. Version a contract explicitly when different producers require different behavior.

## 15. Guided practical coding exercises

Use the common environment and safety contract in Section 3 for each activity: Python 3.13, standard library, private synthetic scratch data, no externally supplied paths, no overwrite, maximum 4 KiB input and output, cleanup on context exit. Record version, command, fixture, predicted and actual outputs, failure type and cleanup. Use the named demonstrations as starting points, not as substitutes for understanding. A guided exercise gives a sequence of steps; you should still type and modify the code yourself.

### G1 — Trace and repair a naive parser (beginner)

**Objective/prerequisite:** Sections 4–5; string operations, loops and file I/O. Prove why a physical line is not a record and a comma is not always a separator.

**Input contract:** UTF-8, comma delimiter, header `id,note`, standard doubled quotes. Create the exact text using a Python string literal: `'id,note\r\n001,"tea, green"\r\n002,"first\r\nsecond"\r\n003,"a ""quote"""\r\n'`. The three data records are valid and identifiers remain strings. Use `csv`, `io.StringIO` or `Path` and `TemporaryDirectory`.

**Guided steps:**

1. On paper, mark each comma that is a delimiter and each comma that belongs to data. Count physical lines and logical records separately.
2. Apply `splitlines()` and `split(',')` to this synthetic string to observe incorrect fragments. Do not write their output into a report.
3. Replace the naive parsing with the D1/D2 reader pattern. Print `repr` of each field and `line_num`. Check exact header and two fields per row; keep IDs unchanged.
4. Use a new temporary fixture with an unterminated quote and confirm a strict reader raises `csv.Error`. Do not resume from a guessed line. Add a header-only case; expect no data records.
5. Close streams and repeat with `newline=None` using the original byte fixture. Explain any difference in the embedded newline rather than treating it as a parsing failure.

**Expected output:** 5 physical lines, 4 logical records including header; data records end at lines 2, 4, 5. `001` remains `001`; `002` has a single note containing CRLF; `003` contains the literal double quotes around `quote`.

**Hints:** Start with D1; then use D2's byte fixture pattern. Use `next(reader, None)` for an explicit header check, and compare row length to 2. Use a simple counter for records. **Complexity:** Linear scan, bounded fixture; collecting rows retains their data. **Acceptance:** exact parsed field equality, correct line endpoints, fatal grammar error, closed streams, no input mutation. **Evidence:** annotated trace, runnable scratch code and normal/negative test results. Teach back the grammar distinction without code.

### G2 — Write a report with explicit field order (beginner to intermediate)

**Objective/prerequisite:** Sections 6–8, dictionaries and context management. Demonstrate schema-aware serialization and byte-level round-trip verification.

**Input:** `[{'qty': 3, 'id': 'a'}, {'id': 'b', 'qty': 0}]`; exact output field order `id,qty`. Integers 0–1000, nonempty synthetic lowercase IDs. Use `csv.DictWriter`, `Path`, `TemporaryDirectory`. The expected bytes are `b'id,qty\r\na,3\r\nb,0\r\n'`.

**Guided steps:**

1. Compare `set(record)` with the required key set and validate types before opening output. Remember `type(qty) is int` rejects Boolean values for a contract requiring true integers.
2. In a fresh workspace, create a destination using `x`, UTF-8 and `newline=''`; specify CRLF. Write header and mappings in input order using `writerows`.
3. Reopen read-only and compare both bytes and dictionaries after reparsing. Explain why `qty` is now a string.
4. Run separate negative fixtures for a missing key, extra key, Boolean quantity, negative number and pre-existing output. The invalid-input checks should occur before output creation. A duplicate destination must retain its original bytes. Test an empty valid collection, which produces a header-only file.
5. Record the actual exception type for each case; do not hide a write failure or claim rollback.

**Hints:** D6 shows that missing keys can be serialized without error; add an exact-key check yourself. Use `type(value)` and range checks from Module 06; use a separate validation pass for these two rows. **Complexity:** O(number of records) validation and serialization for this fixed schema; two passes are acceptable in a small bounded exercise. **Acceptance:** exact bytes, round-trip equality, invalid schema produces no new output, existing output unchanged, cleanup. **Evidence:** code, expected/actual table and independent explanation of why `DictWriter` alone is insufficient.

### G3 — Diagnose recoverable and fatal failures (intermediate)

**Objective/prerequisite:** Sections 9–11, functions, sets and exception handling. Demonstrate the D8 policy on a new fixture without changing its contract.

**Input:** `b'id,qty\na,0\nb,1001\na,2\nc\nd,1000\n'`; use D8's exact schema and limits. In quarantine mode, accepted IDs are `a,d`, accepted count 2, rejected count 3 and total 5; reasons are `qty_range`, `duplicate_id`, `shape` in order. Expected output bytes `b'id,qty\r\na,0\r\nd,1000\r\n'`. Strict mode must fail and publish nothing.

**Guided steps:** Trace each record, then run D8 with the new fixture in separate temporary directories for each mode. Add a fresh malformed fixture `b'id,qty\na,1\nb,"2\nc,3\n'` and verify both modes fail without publishing. Add a header-only case and a collision case. Compare source bytes before/after; use `unittest` checks from T1. Observe that a fatal parse does not return reconciliation. Change a *scratch copy* of the output mode from `xb` to `wb`, predict which test must fail, run the test, restore the original, and rerun all tests. Never do this with an existing real file.

**Hints:** Draw the `seen` set after each accepted record; only then compare reasons. For fatal cases use `assertRaises(csv.Error)` and absence of a destination. **Complexity:** bounded input and record state, no claim of constant-memory operation. **Acceptance:** exact reason order and counts, no false success for broken framing, mutation caught and restored, original bytes intact. **Evidence:** trace table, test transcript including mutation failure and regression pass, and a description of why continuing from the next physical line is unsafe.

## 16. Independent programming exercises (no complete solutions)

Complete each exercise without AI-generated implementation code. Write a contract and expected outputs first. The following are problem specifications and graduated hints, not solutions. Use the common environment, safety, bounded synthetic data, cleanup, and evidence requirements from Section 3. For each exercise submit the learner-owned scratch implementation, tests, predicted versus actual outcomes, error categories, limits and a short teach-back. If blocked, first use hint 1; consult hint 2 only after documenting the attempted approach.

### I1 — Customer-code importer (beginner to intermediate)

**Prerequisites/goal:** Sections 4–8; retain identifier fidelity and parse quoted values. Build a function that consumes a private UTF-8 CSV fixture, validates the exact header `customer_code,name`, and returns ordered records of two strings. Code must contain exactly four ASCII digits (leading zeros meaningful); name must contain 1–40 code points and not be all whitespace. Blank lines between records are ignored; duplicate valid codes are fatal. Do not normalize the name or strip meaningful spaces. Up to 20 data records, 4,096 raw bytes. Any shape, schema, decoding, grammar or domain error fails the entire import; no output file is required. No external packages.

Input: `'customer_code,name\n0007,"Tea, green"\n0008,বাংলা\n'`. Expected mapping list: `[{"customer_code": "0007", "name": "Tea, green"}, {"customer_code": "0008", "name": "বাংলা"}]`. Test quoted newlines within a name, duplicate code, missing or extra columns, incorrect header, `7` instead of `0007`, all-whitespace name, empty file, header-only input, 20 and 21 records, bad UTF-8 and broken quoting. Header-only yields empty list. Keep error messages field-based and private. **Hint 1:** identify the encoding, grammar, shape and semantic boundaries. **Hint 2:** use exact `fieldnames`, check `None` key/value, then validate code characters before checking uniqueness. **Complexity:** linear in bounded bytes and records; returned list and set occupy memory. **Acceptance:** correct string IDs and exact names; all invalid cases fail; original fixture unchanged and handle closes. Evidence includes at least one hand-derived test of an embedded newline.

### I2 — Incremental accepted-quantity report (intermediate)

**Prerequisites/goal:** Sections 9–12; separate aggregation from data retention. Use the same `id,qty` contract, raw-byte cap and 50-record cap as D8 but return a summary only: `total`, `accepted`, `rejected`, `quantity_sum`. Use a grammar-strict reader and the quarantine policy; skip invalid parsed rows with explicit accounting; fatal header/grammar/encoding/I/O/budget errors propagate and no summary is returned. Maintain `seen` only for valid IDs. Do not store all accepted or rejected rows, and do not write files. You may use a bounded full-input read before parsing; clearly distinguish that from true streaming.

Fixture: `id,qty` followed by `a,3`, `b,-1`, `c,2`, `a,9`, `d,0` (LF). Expected summary: `{'total': 5, 'accepted': 3, 'rejected': 2, 'quantity_sum': 5}`. Test zero, maximum quantity, a rejected ID followed by a valid occurrence, all invalid, header-only, repeated accepted IDs, ragged row and malformed grammar after a valid row. **Hint 1:** derive invariant after each row, then choose the minimum retained state. **Hint 2:** record count increments for each yielded row; update sum and `seen` only on acceptance. **Complexity:** bounded raw/text memory plus O(U) IDs; the counters themselves do not retain records. **Acceptance:** exact counts and sum, fatal failures never return a partial success, no record lists, source preserved. Evidence includes a hand-computed trace and a comparison of memory state with D8.

### I3 — Strict semicolon-feed conversion (intermediate challenge)

**Prerequisites/goal:** Sections 6–9 and File 12. Convert a known semicolon-delimited UTF-8 feed with header `id;note;qty` into comma CSV with header `id,note,qty` and CRLF. Same ID and quantity rules as D8; note is 0–64 code points and preserved exactly, including commas, semicolons, quotes and embedded newlines. No duplicate accepted IDs. Limit 20 records and 4,096 bytes each input and output. Any invalid record or fatal error before writing yields no new output. Use fixed distinct filenames in a fresh private directory, validate and serialize before exclusive creation. Output is for programmatic consumption only; do not open it in a spreadsheet.

Representative input: `'id;note;qty\na;"Tea; green";2\nb;"Cup, large";0\n'`. Expected bytes: `b'id,note,qty\r\na,Tea; green,2\r\nb,"Cup, large",0\r\n'`. Verify output fields, not only byte format. Include a note with a literal quote and embedded CRLF, an empty note, duplicate IDs, extra column, bad header, 20/21 records, output collision, byte limit and a grammar error after valid rows. **Hint 1:** input dialect and output dialect are separate configurations. **Hint 2:** parse with `delimiter=';'` and validate before using `DictWriter` with explicit field order and `lineterminator`. **Complexity:** materialized small input and records plus serialized output; enforce limits before publication. **Acceptance:** exact sample bytes and round-trip semantic equality, preserved input and existing output, no false claim of atomic crash-safe writing. Evidence includes an error policy decision table and test transcript.

## 17. Integrated mini-project — Bounded CSV data-quality and transformation report

This is an independent learning slice of the eventual `Projects/01-csv-to-json-cli-with-malformed-record-handling.md`, not that full project. No JSON, CLI parser or logging framework is required yet. Implement from scratch after finishing the independent exercises. Do not create additional canonical curriculum files; keep the temporary implementation and evidence in your own scratch workspace.

**Problem:** A synthetic order feed contains valid quantities, missing fields, duplicated IDs and invalid numbers. A downstream consumer needs a clean CSV and a trustworthy account of rejected records. Deliver a utility accepting a trusted private workspace and a strict/quarantine mode. Use standard library `csv`, `io`, `pathlib`, `tempfile` and optionally `unittest`. There is no external service or persistent customer data.

**Requirements and contract:** Adopt D8's `id,qty` schema, limits, blank policy, first-valid-wins rule and failure classes. In addition to D8, return `quantity_sum` and `reasons_by_type` (a mapping from observed reason code to count). Keep row diagnostics limited to record ordinals, line endpoints and reason codes. Output is `accepted.csv` with header and CRLF; preserve accepted order, canonicalize quantities as decimal integer strings, preserve IDs. No final output before full validation/serialization; no overwrite; fatal failures must propagate. A write/close failure can leave a partial owned output; document recovery, do not claim transactional behavior. Return summary only after successful close. Input and output are limited to 4 KiB, 50 data records. Use synthetic inputs only; no arbitrary user path, spreadsheet execution or shared filesystem.

Representative fixture (LF):

```csv
id,qty
a,3
b,-1
c,2
a,4
d,1000
e
```

Expected quarantine result: total 6, accepted 3, rejected 3, quantity sum 1,005, reasons-by-type `{'qty_format': 1, 'duplicate_id': 1, 'shape': 1}`. Output logical rows are header, `a,3`, `c,2`, `d,1000` (CRLF). Strict mode rejects record 2 and publishes nothing. A header-only dataset returns zero counts and a header-only output. A syntactically malformed quoted record must abort even in quarantine mode.

**Architecture and implementation plan:** Write the acceptance contract first; draw a data-flow diagram showing file acquisition, decoding, CSV parsing, row validation, duplicate tracking, summary and publication. Implement a pure validation function, a parser/orchestrator and output serialization. Choose a small bounded representation and explain why its memory usage is not independent of input size. Define reason-code precedence for rows violating multiple rules (use D8's shape → ID → quantity format → range → duplicate order). Validate mode before I/O; never overwrite. Implement and test each layer independently before integration. Test with fresh temporary directories. Rerun in optimized Python to prove required validation does not depend on `assert`.

| Acceptance ID | Scenario | Required evidence |
|---|---|---|
| A1 | Valid sample, quarantine | Exact output, counts and sum; accepted order preserved |
| A2 | Same sample, strict | exception before publication, source unchanged |
| A3 | Valid boundary values 0 and 1000; header only | exact typed results and output |
| A4 | Ragged rows, empty ID, bad number, duplicate | reasons and independent count reconciliation |
| A5 | Wrong delimiter/header, BOM, invalid UTF-8, malformed quote after valid row | fatal exception; no newly created output |
| A6 | Exact and exceeded byte/record caps | inclusive limits; oversized data fails, not truncated |
| A7 | Pre-existing destination and missing source | error; destination sentinel preserved; no misleading success |
| A8 | Quoted numeric field and invalid multiline quantity | parse correctly before semantic decision; line endpoint accurate |
| A9 | Independent mutation | changed no-overwrite or count logic fails test; restore and regression pass |
| A10 | Resource lifecycle | all handles closed after success/failure; scratch cleanup |

**Deliverables:** scratch implementation and tests, synthetic fixture contents, expected and actual bytes/counts, command/version transcript, one design decision explaining recovery and publication, test matrix with pass/fail/unrun, known limitations and review notes. No full solution is provided before your attempt. If testing a failure not available on your platform, mark it unrun rather than simulating a pass. Review with the stage's approved templates when available.

**Mastery criterion:** All critical acceptance cases A1–A10 must pass with observed evidence (or remain explicitly blocked), and you must independently explain every branch, the reason precedence, why source bytes survive, and why a record parser can handle an embedded newline. A passing example or score cannot compensate for a failed safety or correctness case.

## 18. Engineering applications, AI-assisted coding and evidence integrity

| Domain | Application of this lesson | Important distinction |
|---|---|---|
| Software/backend engineering | Import/export users, inventories and configuration tables | Schema is an application contract, not implied by CSV parsing. |
| Data engineering | Ingest supplier or warehouse feeds, count rejects, reconcile records | A parser error is not necessarily a recoverable row error. |
| DevOps/SRE | Export small incident metrics or inventory reports | Keep diagnostics separate; do not leak raw logs. |
| ML engineering | Import features, labels and evaluation results | Preserve IDs and distinguish missing from empty; prevent silent label corruption. |
| MLOps/AI infrastructure | Model evaluation runs, experiment metadata, resource reports | Version schema, preserve provenance and avoid loading unbounded telemetry. |
| Generative AI/agent engineering | Synthetic evaluation sets, tool-call outcome tables, test cases | CSV cells are untrusted data; do not execute embedded instructions or spreadsheet formulas. |

The stage-level personal-expense ledger can use explicit parsing and storage contracts; the data-quality/transformation pipeline can reuse validation and reconciliation; the risk-review engine needs stable IDs and explicit failure policies; the log-processing toolkit will use incremental processing later. Reusable validation libraries separate domain checks from file I/O. These are downstream connections, not evidence that their projects are complete. Do not replace a database, a data lake or a production feature store with CSV merely because a small exercise succeeds. CSV is useful for simple portable exchange; trade-offs include lack of intrinsic types, limited metadata, no indexing, schema ambiguity, weak random-access ergonomics and dialect variance. JSON is a different serialization model, covered next.

**AI-assisted verification workflow:** Before consulting AI, write the schema, error decision table, at least one quoted multiline test, malformed-framing test and output collision test yourself. Ask AI for a review of a small scratch snippet, not unrestricted file or shell access. Treat suggestions as unverified. Reject any implementation that changes expected results to match its own output, removes negative tests, blindly catches `Exception`, silently uses `errors='ignore'`, defaults a missing quantity to zero, uses `split(',')`, truncates output, or claims true streaming while retaining all data. Check every new API against your installed version. Do not paste confidential files, credentials or real dataset rows. In a scratch copy deliberately introduce a defect and verify the test catches it; restore and rerun. Solve I1–I3 independently and explain code without AI or notes. Preserve failing transcripts as evidence of debugging, not as evidence of success.

**Evidence record (copy into learner-owned notes):**

| Item | Your observed result |
|---|---|
| Python version / executable / OS | Pending |
| Source fixture identity (synthetic bytes or hash) | Pending |
| Exact command and mode | Pending |
| Predicted fields, counts, reason codes, output bytes | Pending |
| Actual output / exception type / test result | Pending |
| Original source and existing destination preservation | Pending |
| Cleanup evidence | Pending |
| Mutation failed as expected; restored regression result | Pending |
| Unrun platform/failure cases and assumptions | Pending |
| Independent implementation and teach-back | Pending |

## 19. Knowledge assessment, mastery verification and handoff

Answer first without viewing the cues. For coding questions, demonstrate using an isolated fixture; a memorized explanation alone is not sufficient.

1. What is the distinction between a physical line and a CSV record?
2. Why does `split(',')` fail for some valid records?
3. How do doubled quotes represent a literal quote?
4. What does the default reader return for `0007` and `3`?
5. What is a dialect? Why is a delimiter guess not a contract?
6. Why open a CSV file with explicit encoding and `newline=''`?
7. Does a file extension establish UTF-8 or RFC conformance?
8. What does `reader.line_num` measure with a text file iterator?
9. What is the difference between missing, empty and surplus fields in `DictReader`?
10. Why validate header names before dictionary mapping?
11. How does `DictWriter` behave when a key is missing or unexpected?
12. Why can a syntactically valid row fail domain validation?
13. Why does strict CSV parsing not guarantee complete schema or RFC validity?
14. Which errors may be recovered at record level and which are fatal here?
15. Why does a duplicate check require additional retained state?
16. Why is `field_size_limit` not a raw-byte or full-memory limit?
17. Why must a summary from a fatal parse not be treated as complete?
18. What does `x` prevent, and what does it not guarantee?
19. Why is quoting all CSV fields not a general spreadsheet security defense?
20. Explain why D8 is bounded small-file processing rather than constant-memory streaming.

### Answer cues (consult after attempting)

1. Newlines may be inside quotes; a record can span multiple physical lines. 2. Commas can belong to field data. 3. A pair of quote characters within a quoted field represents one literal quote. 4. Both strings, leading zeros preserved. 5. A set of syntax conventions; detection is heuristic. 6. Decode correctly and let CSV handle line endings. 7. No. 8. Consumed input lines, not record count. 9. Missing defaults to `None`, empty to `''`, extra fields under `None` by default. 10. Duplicate names can collapse values; wrong schema mislabels data. 11. Missing uses `restval`; extras raise by default. 12. Grammar says nothing about range/ID/quantity semantics. 13. Parser strictness is not full formal conformance or domain validation. 14. Successfully framed invalid rows can be counted/rejected in quarantine; header/grammar/encoding/resource/I/O failures abort. 15. Retain accepted IDs or use another uniqueness mechanism. 16. Only controls parser field size, not raw bytes, columns or total state. 17. Later records may be unknown. 18. Prevents truncation of an existing file, not partial new writes or durability failure. 19. Field delimiters and spreadsheet evaluation are separate. 20. Caps input/rows but retains decoded text, accepted/rejected data and output.

### Provisional lesson completion gate

- [ ] Entry diagnostic explained; prerequisite gaps remediated.
- [ ] All eight demonstrations reproduced with actual outputs and one controlled modification.
- [ ] T1 suite passes normally and under `-O`; at least one independently written negative test and detected/restored mutation.
- [ ] G1–G3 completed; I1–I3 implemented independently with expected and actual evidence.
- [ ] Mini-project critical acceptance cases satisfied and source/destination preservation demonstrated.
- [ ] Explain quoting, multiline record framing, exact header, strict/quarantine distinction, memory limits and spreadsheet risk without AI.
- [ ] Answer at least 16/20 questions correctly and explain every safety-critical question (6, 9, 10, 13–20); correct all gaps before claiming mastery.

These are instructional thresholds, subject to the approved stage governance. If a critical condition fails, mark blocked, reproduce the smallest failure, revisit its prerequisite, repair and rerun negative and regression tests. Reattempt selected questions after one day and one week. Record only observed results; do not mark learner completion based on the author's tests.

**Next lesson:** `04-json-and-serialization.md`. Bring forward the contract-first approach, validated Python dictionaries and lists, explicit encoding, safe output and fatal/recoverable distinctions. Do not assume that JSON syntax validation will imply valid business data. Continue only according to the approved learning and file-design sequence.
