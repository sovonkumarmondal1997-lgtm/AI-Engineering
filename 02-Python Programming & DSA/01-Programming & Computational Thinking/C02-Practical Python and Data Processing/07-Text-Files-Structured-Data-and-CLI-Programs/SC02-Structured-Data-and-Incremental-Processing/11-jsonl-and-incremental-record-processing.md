# JSONL and Incremental Record Processing

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C02-Practical Python and Data Processing/`  
**Module:** `07-Text-Files-Structured-Data-and-CLI-Programs/`  
**Subcategory:** `SC02-Structured-Data-and-Incremental-Processing/`  
**File:** `11-jsonl-and-incremental-record-processing.md`  
**Category position:** 22/88; **module position:** 08/18.  
**Level:** Beginner to intermediate practical engineering.  
**Baseline:** Python 3.13, standard library only.  
**Study time:** 4–6 focused hours (estimate; advance by demonstrated mastery, not time spent).

## 1. Purpose and learning outcomes

Suppose an order service exports thousands of records. An analytics program must convert each order's package quantity into individual units, without storing all orders in a list. A damaged record should not silently disappear or necessarily prevent every other independent order from being processed. But if a file is incomplete or exceeds its resource budget, a report claiming complete processing would be misleading.

JSON Lines (JSONL) is a text format that lets a program serialize one value per physical line. It combines the JSON object representation from File 04 with the framing and bounded processing skills from File 10. This lesson integrates the entire SC02 subcategory: reading structured data, validation, transformation, accounting and safe output.

After completing it, you should be able to:

- Distinguish a JSON document, JSON array, JSON Lines file, physical line and logical record.
- Explain how UTF-8, JSON escaping and LF delimiters combine to define record boundaries.
- Read and write JSONL incrementally using `json.loads` and `json.dumps`.
- Separate framing failures, decoding failures, JSON syntax errors, parser-policy failures and application validation errors.
- Design bounded error reporting and choose when to reject one record or stop a batch.
- Enforce raw-byte, per-line, record-count and output limits before publishing results.
- Preserve existing output and source data, clean up resources and explain what remains unguaranteed.
- Independently reproduce an implementation, test it, diagnose failures and defend its design without relying on AI-generated code.

## 2. Prerequisites, scope and learning sequence

| Prerequisite | Entry diagnostic | Remediation if blocked |
|---|---|---|
| C01 strings, lists, dictionaries, functions and loops | Convert a list of three dictionaries into a running quantity total without copying the list. | Review C01 modules 02–05. |
| Module 06 validation and exceptions | Explain why an unexpected `OSError` should not be treated as a malformed business record. | Review 06.03–07 and file cleanup. |
| 07.01–02 | Explain the difference between `rb`, `x` and `w`, and how to build a path. | Repeat the temporary directory file examples. |
| 07.05 encodings | Compare `len('é')` and `len('é'.encode('utf-8'))`. | Review bytes, UTF-8, LF and CRLF. |
| 07.12 safe paths | Explain why checking existence before opening with `w` is not a no-overwrite guarantee. | Review private directories and exclusive creation. |
| 07.03 CSV | Explain how a quoted newline can be part of a CSV field. | Repeat the multiline CSV example. |
| 07.04 JSON | Explain `loads` versus `load`, duplicate keys, and why `true` is not an integer quantity. | Repeat strict parsing and schema validation. |
| 07.10 streaming | Explain why `for line in f` alone does not cap maximum record memory. | Derive a bounded `readline` request and account for EOF. |

Quick diagnostic: What happens if two JSON objects are written consecutively without delimiters? Can `null` be a JSONL value? Is a blank line a record containing `null`? Can an incomplete last record prove a batch finished? Answer before continuing. Two concatenated objects are not a single valid JSON value; `null` is a JSON value; blank is not `null`; an incomplete tail cannot establish completion.

Study sequence: predict → execute D1–D7 individually → trace D8's processing contract → run T1 → change one policy → solve guided and independent exercises → implement mini-project → teach back and record evidence.

This file owns finite JSONL record processing, not generic CSV grammar, a complete JSON Schema validator, advanced generator internals, async transport, log rotation, distributed queues, exactly-once delivery, database transactions or production profiling. Use Module 12 for iterators/generators, Module 15 for advanced Unicode and compression, Module 17 for secure coding, Module 19 for concurrency, Module 21 for profiling and later data engineering for durable pipeline/checkpoint architecture. The next lesson introduces `argparse`; do not implement an entire CLI here.

## 3. Environment, reproducibility and safe lab contract

Check your interpreter with:

```bash
python --version
python -c "import sys, platform; print(sys.executable); print(platform.platform())"
```

Use Python 3.13 and a new scratch workspace under a directory you control. If your machine uses `python3` or `py -3.13`, use that command consistently. No packages need installation. Every standalone demonstration makes small synthetic fixtures or uses in-memory data; D8 and T1 use `TemporaryDirectory`. Do not point examples at live logs, customer records, credentials, model prompts or files belonging to other programs. Never attempt a deliberately huge memory or disk exhaustion test. Use tiny reduced limits to test behavior instead.

Assume a finite, blocking, stable regular input file in an authorized private directory with no concurrent writers, path substitution, symlink or hard-link manipulation. D8 uses fixed file names. This is a precondition, not a filesystem security guarantee. A real service must enforce directory ownership, file type, authorization and race-resistant access at the appropriate boundary. Do not substitute arbitrary user paths or special files. Use binary reads to enforce limits before decoding and explicit UTF-8 for text interoperability. Keep any generated scratch fixtures out of the canonical learning tree.

Each demonstration is a complete script except the test module, which imports D8. Copy D8 to `jsonl_batch.py` and T1 to `test_jsonl_batch.py` in the same scratch folder. Expected outputs are teaching oracles; record your actual results separately. Do not treat an expected output as evidence you have run it.

## 4. Mental model: a document versus a stream of values

JSON is a representation of one value: object, array, string, number, Boolean or null. A file containing an array can hold many records, but the array is a single JSON document with opening/closing brackets and comma separators. A JSONL file contains separate serialized values, delimited by LF bytes. It does not wrap the records in an outer array or insert commas between lines.

| JSON array document | JSON Lines |
|---|---|
| `[{"id":"a"},{"id":"b"}]` | `{"id":"a"}` followed by LF, then `{"id":"b"}` followed by LF |
| May be formatted over several lines | Each physical line contains a complete value |
| A normal `json.load` materializes the document | A loop can parse one line at a time |
| Use a specialized incremental parser if an array is large | Record framing is already part of the format |
| Syntax error can invalidate the entire document | A malformed complete line can be isolated under a suitable policy |

A single JSON object written without a newline can also be a valid one-record JSONL file. Format identification cannot rely on extension alone: use a declared input contract. JSONL is not an alternative encoding to UTF-8; it uses UTF-8. It is a framing convention for JSON values, not a new serialization algorithm. The `.jsonl` extension is conventional. NDJSON is often used as a related term; check the other system's rules about blank lines, content type and terminators rather than assuming identical contracts.

Terminology:

- **Serialization:** turning a Python value into JSON text; encoding converts that text into bytes.
- **Framing:** finding where a record starts and ends using the declared delimiter.
- **Deserialization:** turning JSON text into a Python object graph.
- **Schema:** application rules specifying fields, types, required keys and ranges.
- **Quarantine:** isolate rejected data or its diagnostic metadata while continuing with trustworthy records. Here, retain only bounded metadata, not raw rejected content.
- **Publication:** making the output available to consumers after a declared processing step succeeds.

### D1 — Compare one array with multiple values

```python
import json

records = [{'id': 'a'}, {'id': 'b'}]
array_text = json.dumps(records, separators=(',', ':'))
lines_text = ''.join(json.dumps(row, separators=(',', ':')) + '\n'
                     for row in records)  # tiny fixture only
print(array_text)
print(lines_text, end='')
print(json.loads(array_text) == [json.loads(line) for line in lines_text.splitlines()])
try:
    json.loads(lines_text)
except json.JSONDecodeError:
    print('multiple values are not one JSON document')
```

Expected:

```text
[{"id":"a"},{"id":"b"}]
{"id":"a"}
{"id":"b"}
True
multiple values are not one JSON document
```

The equality compares two small materialized fixtures. This is not the production parsing strategy. `splitlines()` can split on Unicode line separators other than LF, and creating a complete text plus a list defeats incremental processing. Prefer physical LF framing on files. Calling `json.load` or repeated `json.dump` to a file does not automatically add JSONL delimiters. JSONL needs one explicit delimiter between serialized values.

## 5. Format rules and interoperability

The JSON Lines format has three central requirements: UTF-8, a complete valid JSON value on each line, and LF separation. CRLF works because the carriage return before the LF is permitted JSON whitespace. A terminating LF on the final record is recommended, not required by the format. An empty file has no records; a line consisting solely of whitespace is invalid. A UTF-8 byte order mark at the beginning of a JSONL file is not allowed. A BOM represented by an escaped Unicode character inside a JSON string is a different case; that is data subject to the schema, not a file signature.

| Physical line or file condition | General format interpretation | D8 batch policy |
|---|---|---|
| `{"id":"a","qty":3}` + LF | Valid value and delimiter | Accept if schema valid |
| `null` + LF | Valid JSONL value | Reject: object required |
| `[]` + LF | Valid JSONL value | Reject: object required |
| Blank LF | Not a JSON value | Reject line and count it |
| CRLF at end of valid value | Accepted | Accept and normalize output to LF |
| Valid last value without LF | Permitted | Fatal: stricter batch completeness convention |
| Initial UTF-8 BOM | Disallowed | Fatal file-level format failure |
| Oversized physical line | Format may permit it | Fatal: exceeds resource contract |

Mandatory LF is not proof of a complete export: a truncated file could end immediately after an earlier valid line. A trustworthy producer may also provide a manifest with expected bytes, record count and a digest, together with a completion signal. Never infer stronger completeness from an LF alone.

### D2 — Escapes, Unicode and physical framing

```python
import json

row = {'message': 'বাংলা\nsecond line', 'symbol': 'é'}
text = json.dumps(row, ensure_ascii=False, allow_nan=False, separators=(',', ':'))
raw = (text + '\n').encode('utf-8')
print(raw.count(b'\n'))
print(b'\\n' in raw)
print(json.loads(raw.decode('utf-8')) == row)
print(len('é'), len('é'.encode('utf-8')))
```

Expected:

```text
1
True
True
1 2
```

The newline inside the original string is serialized as a backslash followed by `n`, not a literal LF. The only raw LF comes from the delimiter appended after serialization. This is why each JSONL record can contain complex strings without breaking framing. Do not use `indent=2` for JSONL: nested values could span physical lines. An escaped `\u2028` or a literal Unicode line separator in a JSON string is not the ASCII LF byte. Binary LF framing preserves it. In UTF-8, byte `0x0A` cannot be part of a multibyte encoding of a different character. Decoding a complete bounded frame therefore avoids the arbitrary-chunk decoding problem from File 10, provided the frame has well-formed UTF-8.

## 6. Reading JSONL incrementally

The simplest reader is `for line in file` with a text file opened as UTF-8. This is appropriate for known small, trusted records, but text decoding can read ahead, and a single oversized line can consume substantial memory. `readlines()`, `read()`, `list(file)` and `list(map(json.loads, file))` materialize input and are not appropriate for unbounded data. `json.loads(line)` parses one complete value; it does not validate its business meaning.

### D3 — Read valid scalars and objects, one line at a time

```python
import json
from pathlib import Path
from tempfile import TemporaryDirectory

with TemporaryDirectory() as folder:
    path = Path(folder) / 'values.jsonl'
    path.write_bytes(b'{"id":"a"}\r\nnull\n[1,2]')
    with path.open('r', encoding='utf-8', newline='\n') as source:
        for number, line in enumerate(source, start=1):
            print(number, type(json.loads(line)).__name__)
    print(source.closed)
```

Expected:

```text
1 dict
2 NoneType
3 list
True
```

Notice `newline='\n'`: the reader recognizes LF, returns CRLF unchanged and does not interpret isolated CR as a line separator. JSON whitespace includes CR, LF, space and tab outside strings. This trusted fixture deliberately accepts an unterminated valid last value to show the general format behavior, unlike D8's stricter batch policy. `enumerate` counts physical lines starting from one. Do not infer acceptance from line count alone. A decode error inside a text wrapper can prevent you from receiving earlier lines in the same internal buffer; the main exercise instead uses bounded binary frames for deterministic per-line error handling.

## 7. Writing JSONL incrementally

Use `json.dumps` per object, with `allow_nan=False`, then append `\n`. Write as UTF-8. If using a text file, choose `newline='\n'` explicitly for consistent LF output. If using a binary file, encode the serialized text and delimiter together. `json.dump` can write parts of one value to a text stream, but it still needs a separate delimiter and does not make output transactional. Neither `dumps` nor `dump` automatically enforces schema correctness. Avoid logging confidential objects in exception messages.

### D4 — Exclusive incremental writer and round-trip

```python
import json
from pathlib import Path
from tempfile import TemporaryDirectory

with TemporaryDirectory() as folder:
    path = Path(folder) / 'out.jsonl'
    with path.open('x', encoding='utf-8', newline='\n') as target:
        for i in range(1, 4):
            record = {'id': i, 'text': 'é'}
            target.write(json.dumps(record, ensure_ascii=False, allow_nan=False,
                                    separators=(',', ':')) + '\n')
    with path.open('r', encoding='utf-8', newline='\n') as source:
        for line in source:
            row = json.loads(line)
            print(row['id'], row['text'])
    print(path.read_bytes().count(b'\n'))  # tiny verification fixture only
    try:
        with path.open('x', encoding='utf-8'):
            pass
    except FileExistsError:
        print('no overwrite')
```

Expected:

```text
1 é
2 é
3 é
3
no overwrite
```

A text write returns a count of characters; a binary write returns a count of bytes. Neither by itself proves data reached persistent storage. Buffer flush and close propagate ordinary write errors; neither guarantees crash durability. D4 writes directly to a newly created file: if a later record fails, earlier ones remain. That may be acceptable for append-style ingestion, but not for a batch consumer expecting complete output. D8 stages output before publication. Append mode `a` is not a substitute for record transactions, process synchronization or idempotency; two concurrent writers may corrupt framing or duplicate records. A previous final record without LF must be handled before appending another value. Do not blindly concatenate such files.

## 8. Validation and malformed-record isolation

A line can fail at several levels. Treat them separately instead of catching every exception and continuing.

```text
finite input -> bounded raw LF frame -> strict UTF-8 -> JSON parser
                       |                    |             |
                   fatal limit           reject        reject
                                                         |
                                                         v
                                          domain schema -> transform -> stage
                                               |              |
                                            reject          fatal I/O
```

For a successful run, every observed complete frame belongs to exactly one of two groups: accepted and rejected. A rejection is not an unexpected program error. A malformed complete frame can be skipped because the next LF is a trustworthy boundary for the *declared* one-value-per-line protocol. If a producer emits multiline pretty JSON, the file violates the framing contract; do not claim the rejected line numbers are original logical business records. If there is no LF within the maximum size, abort rather than interpreting the next chunk as a new record. A generic CSV file does not have this recovery property when quoted fields contain newlines.

Python's JSON decoder accepts certain extensions by default, such as non-finite number tokens and repeated object member names. The JSON specification does not allow `NaN` or infinity literals, and recommends unique names for interoperability. `strict=True` only restricts certain unescaped control characters within strings; it does not activate all these policies. For duplicate keys, use `object_pairs_hook`. For nonstandard constants, use `parse_constant`. `parse_float` can apply a separate numeric representation or reject fractions/exponents for an integer-only schema. A syntactically valid number like `1e999` may overflow Python float to infinity; rejecting float tokens prevents that in this specific contract. Bound integer token length before converting. File 04 explains these hooks in detail.

### D5 — The difference between valid JSON and acceptable data

```python
import json

samples = ['null', '{"qty":true}', '{"qty":3}', '{"qty":-1}', '{"qty":3} {}', '']
for text in samples:
    try:
        obj = json.loads(text)
    except json.JSONDecodeError:
        print('syntax')
        continue
    if (type(obj) is dict and set(obj) == {'qty'}
            and type(obj['qty']) is int and 0 <= obj['qty'] <= 1000):
        print('accepted')
    else:
        print('schema')
```

Expected:

```text
schema
schema
accepted
schema
syntax
syntax
```

`bool` is a subclass of `int`; `isinstance(True, int)` is true. Exact type validation is appropriate for this narrow decoded quantity contract. A JSON string `"3"` is not the same as the number `3`. Automatically converting unexpected values can hide errors and change domain semantics. Input validation is not authorization. An order can satisfy every field constraint and still be unauthorized for an operation. Only execute operations on authorized data.

## 9. Bounded framing and processing budgets

The reader owns framing. The parser should receive only a complete bounded frame. File 10 established the one-byte overflow probe. For maximum line bytes `L` (including its terminator) and remaining accepted input bytes `R`, use `request = min(L + 1, R + 1)`. A result larger than `R` is a cumulative limit violation; a result larger than `L` is a line limit violation. A nonempty result without LF, when neither limit is exceeded, is an incomplete final frame on the blocking regular-file interface assumed here. An empty result after a positive-size read signals EOF. Checking for EOF with a positive request when `R == 0` allows exact-limit inputs without treating an extra byte as success.

### D6 — Trace a small bounded binary read

```python
from io import BytesIO

with BytesIO(b'{}\n{}\r\n') as stream:
    remaining = 7
    limit = 4
    while True:
        request = min(limit + 1, remaining + 1)
        raw = stream.readline(request)
        print(request, repr(raw))
        if not raw:
            break
        if len(raw) > remaining or len(raw) > limit or not raw.endswith(b'\n'):
            raise ValueError('invalid frame or limit')
        remaining -= len(raw)
```

Expected:

```text
5 b'{}\n'
5 b'{}\r\n'
1 b''
```

Trace: first request 5 returns 3 bytes, leaving 4; next request 5 returns 4 bytes, leaving 0; final request 1 returns empty. The total is 7 bytes. These are application-returned bytes and request sizes, not exact kernel reads. Buffered I/O can read ahead beyond them. A strict physical network/download quota requires controls at that transport boundary. A total byte limit alone is not a timeout. A malicious producer could send bytes slowly, or an I/O device could hang. Deadlines and process supervision belong to later modules; this lesson uses finite local regular files.

### D7 — Fixed-size diagnostics, not an ever-growing rejection list

```python
import json
from io import BytesIO

raw = b'{"qty":1}\n\n{"qty":2}\n{bad}\n\n'
counts = {'accepted': 0, 'rejected': 0}
samples = []
with BytesIO(raw) as source:
    for number, line in enumerate(source, 1):
        try:
            json.loads(line.decode('utf-8'))
        except (UnicodeDecodeError, json.JSONDecodeError):
            counts['rejected'] += 1
            if len(samples) < 2:
                samples.append(number)
        else:
            counts['accepted'] += 1
print(counts)
print(samples)
```

Expected:

```text
{'accepted': 2, 'rejected': 3}
[2, 4]
```

D7 uses a tiny in-memory fixture and checks only syntax/decoding. It is not the complete contract. A bounded sample preserves the first two failing physical line numbers, not their values. It counts the third failure even when no sample slot remains. Avoid storing unlimited error messages, original lines, IDs or unique error keys. A fixed set of reason codes gives a fixed number of counters. D8 combines this principle with size and count limits and semantic validation.

## 10. Guided implementation — Bounded JSONL order transformer

### 10.1 Problem and contract

An order export records an identifier and the number of packages. Each package represents two individual units in this fictional domain. Produce one transformed record per accepted input. The roadmap requires three valid records, one invalid record, and total/accepted/rejected/reason accounting. We will produce a reusable function and a standalone synthetic demonstration. No CLI argument parsing or logging framework is required yet.

| Contract item | Chosen policy |
|---|---|
| Source and target | `orders.jsonl` → `clean.jsonl` in a private authorized directory |
| Encoding | Strict UTF-8; initial file BOM forbidden |
| Framing | LF required for every frame, including final; CRLF accepted |
| Input schema | Exactly `id` and `qty` keys |
| Identifier | 1–16 ASCII letters/digits/underscore/hyphen, no other characters |
| Quantity | JSON integer token, 0–1000 inclusive; no Boolean, float or coercion |
| Parser policy | Duplicate member names rejected, integer tokens at most four digits excluding optional minus, floats/constants rejected |
| Transformation | Preserve `id`, `qty`; add `units = 2 * qty` |
| Duplicate record IDs | Permitted; no uniqueness guarantee or hidden growing set |
| Output format | Compact UTF-8 JSON object followed by LF, in accepted input order |
| Record-level policy | Reject blank, malformed UTF-8, JSON syntax, duplicate keys, forbidden numbers, invalid schema; continue |
| Fatal policy | Initial BOM, oversize/overcount, missing final LF, output budget or I/O failure; do not publish on parse/limit failure |
| Empty input or all rejects | Successful completed scan, empty output, accurate report; caller must decide whether acceptable |
| Diagnostics | Six fixed reason counters; at most first five `(physical line number, reason)` samples; no raw data |
| Output publication | Temporary binary stage, then exclusive creation; ordinary failure cleanup is best effort; no concurrent-reader atomic visibility or crash durability guarantee |

Limits are teaching choices, not a universal JSONL maximum. They are deliberately small enough for safe exercises; callers may lower them, not increase them or pass a Boolean/float.

| Resource | Ceiling |
|---|---:|
| Accepted input bytes, including line endings | 65,536 |
| One raw line, including line ending | 256 |
| Individual `readline` request | 257 |
| Requested binary buffer and copy chunk | 4,096 |
| Physical records (accepted plus rejected) | 1,000 |
| Encoded output bytes, including LF | 32,768 |
| Diagnostic samples | 5 |

There is no independent parser nesting limit in this exercise. The raw record limit bounds the amount of nested JSON supplied, and the domain schema permits no nested values. Parsing occurs before semantic validation, so this is not a general adversarial JSON parser guarantee. An unexpected parser failure such as `RecursionError` propagates as fatal rather than being swallowed. More demanding threat models need explicit depth, execution and resource isolation policies. The ASCII identifier contract also rejects escaped lone surrogate values and restricts output to interoperable ASCII, although the encoding is UTF-8. General JSONL supports multilingual strings; the narrow ID rule is domain-specific, not a format requirement.

### 10.2 Architecture and control flow

```text
run_batch(root)
  owns source + temporary stage + final output
      |
      v
process_stream(source, stage)
  borrows streams; checks budgets
  loop: read frame -> enforce framing/limits -> transform
              |                              |         |
             EOF                         RecordError   bytes
              |                              |         |
              |                       bounded report  stage.write
              +------------------------------+---------+
              v
      completed report + staged bytes
              |
         rewind stage
              |
         exclusive output creation
              |
         copy bounded chunks -> close -> return report
```

`transform` has no filesystem responsibility. It returns the serialized output for one valid record or raises `RecordError` with a known code. `process_stream` owns counts and data budgets, not the file lifetime. `run_batch` owns acquisition, publication and cleanup. This makes it possible to test transformation and streaming using `BytesIO` without mocking every file operation. A temporary file (not a growing list or `BytesIO` in the implementation) holds output until processing succeeds. The filesystem may be memory-backed; do not claim it is always physical disk. Tests use tiny in-memory streams intentionally.

### D8 — Complete runnable implementation (`jsonl_batch.py`)

Copy this block into a new scratch script. Run `python jsonl_batch.py`.


```python
import json
import string
from pathlib import Path
from tempfile import TemporaryDirectory, TemporaryFile

MAX_INPUT = 65_536
MAX_LINE = 256
MAX_RECORDS = 1_000
MAX_OUTPUT = 32_768
BUFFER = 4_096
REASONS = ('blank', 'encoding', 'syntax', 'duplicate_key', 'number', 'schema')
ID_CHARS = string.ascii_letters + string.digits + '_-'


class BatchError(ValueError):
    """Fatal batch-policy violation; do not publish."""


class RecordError(ValueError):
    """Recoverable record error with a fixed reason code."""


def check_limit(value, ceiling):
    if type(value) is not int or not 1 <= value <= ceiling:
        raise ValueError('invalid budget')


def unique_object(pairs):
    result = {}
    for key, value in pairs:
        if key in result:
            raise RecordError('duplicate_key')
        result[key] = value
    return result


def bounded_int(token):
    if len(token.lstrip('-')) > 4:
        raise RecordError('number')
    return int(token)


def reject_number(token):
    raise RecordError('number')


def transform(raw):
    """Validate one bounded, complete UTF-8 frame and transform it."""
    try:
        text = raw.decode('utf-8', errors='strict')
    except UnicodeDecodeError as exc:
        raise RecordError('encoding') from exc
    if not text.strip(' \t\r\n'):
        raise RecordError('blank')
    try:
        obj = json.loads(text, object_pairs_hook=unique_object,
                         parse_int=bounded_int, parse_float=reject_number,
                         parse_constant=reject_number)
    except json.JSONDecodeError as exc:
        raise RecordError('syntax') from exc
    if type(obj) is not dict or set(obj) != {'id', 'qty'}:
        raise RecordError('schema')
    identifier, qty = obj['id'], obj['qty']
    if (type(identifier) is not str or not 1 <= len(identifier) <= 16
            or any(ch not in ID_CHARS for ch in identifier)
            or type(qty) is not int or not 0 <= qty <= 1_000):
        raise RecordError('schema')
    record = {'id': identifier, 'qty': qty, 'units': 2 * qty}
    return (json.dumps(record, ensure_ascii=False, allow_nan=False,
                       separators=(',', ':')) + '\n').encode('utf-8')


def process_stream(source, stage, *, max_input=MAX_INPUT,
                   max_line=MAX_LINE, max_records=MAX_RECORDS,
                   max_output=MAX_OUTPUT):
    """Borrow two open blocking binary streams; caller owns cleanup."""
    for value, ceiling in ((max_input, MAX_INPUT), (max_line, MAX_LINE),
                           (max_records, MAX_RECORDS), (max_output, MAX_OUTPUT)):
        check_limit(value, ceiling)
    total = accepted = rejected = input_bytes = output_bytes = 0
    reasons = dict.fromkeys(REASONS, 0)
    samples = []
    while True:
        request = min(max_line + 1, max_input - input_bytes + 1)
        raw = source.readline(request)
        if not raw:
            break
        input_bytes += len(raw)
        if input_bytes > max_input:
            raise BatchError('input byte limit')
        if len(raw) > max_line:
            raise BatchError('record byte limit')
        if not raw.endswith(b'\n'):
            raise BatchError('missing final LF')
        total += 1
        if total > max_records:
            raise BatchError('record count limit')
        if total == 1 and raw.startswith(b'\xef\xbb\xbf'):
            raise BatchError('file BOM forbidden')
        try:
            encoded = transform(raw)
        except RecordError as exc:
            reason = str(exc)
            reasons[reason] += 1
            rejected += 1
            if len(samples) < 5:
                samples.append((total, reason))
            continue
        if output_bytes + len(encoded) > max_output:
            raise BatchError('output byte limit')
        if stage.write(encoded) != len(encoded):
            raise OSError('short stage write')
        output_bytes += len(encoded)
        accepted += 1
    return {'total': total, 'accepted': accepted, 'rejected': rejected,
            'input_bytes': input_bytes, 'output_bytes': output_bytes,
            'reasons': reasons, 'samples': samples}


def run_batch(root, **limits):
    """Use fixed filenames in an authorized private, stable directory."""
    root = Path(root)
    target = root / 'clean.jsonl'
    created = False
    try:
        with TemporaryFile(mode='w+b', buffering=BUFFER, dir=root) as stage:
            with open(root / 'orders.jsonl', 'rb', buffering=BUFFER) as source:
                report = process_stream(source, stage, **limits)
            stage.seek(0)  # Flush/position before copying.
            with open(target, 'xb', buffering=BUFFER) as output:
                created = True
                while True:
                    chunk = stage.read(BUFFER)
                    if not chunk:
                        break
                    if output.write(chunk) != len(chunk):
                        raise OSError('short output write')
        return report
    except BaseException as exc:
        # Cleanup only an output we created, then propagate the failure.
        if created:
            try:
                target.unlink()
            except OSError:
                exc.add_note('partial output cleanup failed; inspect workspace')
        raise


def demo():
    with TemporaryDirectory() as directory:
        root = Path(directory)
        raw = (b'{"id":"a","qty":3}\n'
               b'{"id":"b","qty":-1}\n'
               b'{"id":"c","qty":2}\r\n'
               b'{"id":"d","qty":0}\n')
        (root / 'orders.jsonl').write_bytes(raw)
        report = run_batch(root)
        print(report['total'], report['accepted'], report['rejected'])
        print(report['samples'])
        print(report['input_bytes'], report['output_bytes'])
        print((root / 'clean.jsonl').read_text(encoding='utf-8'), end='')


if __name__ == '__main__':
    demo()
```

Expected:

```text
4 3 1
[(2, 'schema')]
78 87
{"id":"a","qty":3,"units":6}
{"id":"c","qty":2,"units":4}
{"id":"d","qty":0,"units":0}
```

### 10.3 Walkthrough and execution trace

The four lines contain a valid quantity, a negative quantity, a valid CRLF-terminated line, and a valid zero quantity. The `json.loads` call accepts CRLF whitespace. The invalid negative value is a valid JSON integer, so its rejection is `schema`, not `syntax`. A duplicate key encoded using an escape is detected after keys have been decoded by the parser, not by matching raw substrings.

| Line | Raw bytes including ending | Result | Running accepted | Running rejected | Staged bytes |
|---:|---:|---|---:|---:|---:|
| 1 | 19 | Write units 6 | 1 | 0 | 29 |
| 2 | 20 | Reject negative quantity | 1 | 1 | 29 |
| 3 | 20 | Write units 4 | 2 | 1 | 58 |
| 4 | 19 | Write units 0 | 3 | 1 | 87 |
| EOF | 0 | Complete scan | 3 | 1 | 87 |

Total raw bytes = 19 + 20 + 20 + 19 = 78. Output bytes = 3 × 29 = 87. The 4 records reconcile: `4 = 3 + 1`. All reason counts sum to 1. For every accepted record, `units` is between 0 and 2000. The report does not claim the producer emitted every expected order; it only accounts for the completed scan of the provided finite file under its contract.

Key implementation details:

- `bounded_int` runs only on integer tokens recognized by the JSON parser. Its length check is not an independent validator of JSON grammar. The parser distinguishes an integer token from a float/exponent token. `reject_number` raises a stable reason without echoing the token.
- `unique_object` runs for each parsed JSON object. A repeated decoded key produces a controlled `RecordError`. The exact-key set comparison happens only after confirming a dictionary, so scalars and arrays are not indexed as dictionaries.
- `process_stream` checks the input budget before the line budget, then checks completeness, increments count, and enforces record count. If multiple errors coexist, this ordering defines which fatal reason appears first. Rejected complete frames consume input and count budgets. No unbounded read or unbounded sample list is used.
- The line terminator is included in the byte budget. The body may contain whitespace; `.strip(' \t\r\n')` only identifies an empty JSON body. No normalization silently removes invalid payload bytes.
- The output budget is checked before staging an accepted record. A failure after earlier valid records stops the batch; staged bytes are not yet visible at the final target. `stage.seek(0)` positions the staged file for reading after writes; ordinary flush failures propagate.
- `run_batch` uses `xb`, not `wb`, to prevent truncating an existing target. It tracks whether creation succeeded. It catches `BaseException` only to attempt cleanup and re-raise; this is different from a broad record handler that swallows exceptions. A cleanup failure adds a note to the original exception. Filesystem failures are not automatically retryable. The private stable-directory assumption is essential to safe cleanup by name. A rare failure during acquisition/entry before the `created` flag is set is not claimed to be covered by this cleanup logic.
- Output may become visible during the final copy. Ordinary write/close failures trigger best-effort removal of an output created by this invocation; a process kill, power loss or unlink failure can leave a partial file. Staging alone is not atomic publication. Use later OS-specific atomic no-clobber or authorized replacement strategies, and durable commit/manifest protocols when required. Do not replace `xb` with `os.replace` without explicit overwrite authorization.

### 10.4 Correctness conditions

On a successful completed scan, these properties must hold:

1. `total == accepted + rejected` and `sum(reasons.values()) == rejected`.
2. Every accepted input produces exactly one complete output line in the same order; no rejected record is emitted.
3. All output objects satisfy the transformed schema, and `units == 2 * qty`.
4. Input bytes, record count and output bytes remain within their configured ceilings; sample count is at most 5.
5. An existing target and the source remain unchanged. An unsuccessful parse or budget check does not publish final output. Publication failures have the cleanup limitations above.

Use these as test oracles, not assertions that enforce untrusted-input policies. Runtime guards use explicit exceptions, including under optimized Python. If output has been produced for a completed scan with rejections, the caller must explicitly decide whether that is acceptable. In File 07 later, exit codes can distinguish clean success and success with rejects. A fatal run does not return the completed report; if a later service needs partial progress, design separate explicitly incomplete metrics.

## 11. Automated verification

### T1 — Test module (`test_jsonl_batch.py`)

Run `python -m unittest -v` and `python -O -m unittest -v` in the scratch folder. `unittest` assertions remain active under optimization. Tests deliberately use synthetic tiny fixtures and reduced limits; one bounded file reaches the default total input limit. Subtests exercise multiple values while remaining part of one test method. `TraceReader` records read request sizes; `patch` replaces only the module's file opener in one injected failure case. A passing injected failure test is not evidence of actual disk corruption or permission behavior. Module 09 owns deeper test architecture.


```python
import io
import json
import unittest
from pathlib import Path
from tempfile import TemporaryDirectory
from unittest.mock import patch

import jsonl_batch as batch

GOOD = b'{"id":"a","qty":3}\n'
EXPECTED = b'{"id":"a","qty":3,"units":6}\n'


class TraceReader(io.BytesIO):
    def __init__(self, data):
        super().__init__(data)
        self.requests = []

    def readline(self, size=-1):
        self.requests.append(size)
        return super().readline(size)


class JsonlTests(unittest.TestCase):
    def process(self, data, **limits):
        with io.BytesIO(data) as source, io.BytesIO() as stage:
            report = batch.process_stream(source, stage, **limits)
            return report, stage.getvalue()

    def reject(self, raw, reason):
        report, output = self.process(raw + GOOD)
        self.assertEqual((report['total'], report['accepted'], report['rejected']), (2, 1, 1))
        self.assertEqual(report['samples'], [(1, reason)])
        self.assertEqual(report['reasons'][reason], 1)
        self.assertEqual(output, EXPECTED)

    def test_three_valid_one_invalid(self):
        report, output = self.process(GOOD + b'{"id":"b","qty":-1}\n' + GOOD * 2)
        self.assertEqual((report['total'], report['accepted'], report['rejected']), (4, 3, 1))
        self.assertEqual(output, EXPECTED * 3)
        self.assertEqual(report['output_bytes'], len(output))
        self.assertEqual(sum(report['reasons'].values()), report['rejected'])

    def test_empty(self):
        report, output = self.process(b'')
        self.assertEqual((report['total'], report['input_bytes'], output), (0, 0, b''))

    def test_blank(self):
        self.reject(b' \t\r\n', 'blank')

    def test_invalid_utf8(self):
        self.reject(b'{"id":"\xff","qty":1}\n', 'encoding')

    def test_invalid_json(self):
        self.reject(b'{"id":"a",}\n', 'syntax')

    def test_multiple_values(self):
        self.reject(b'{} {}\n', 'syntax')

    def test_duplicate_key(self):
        self.reject(b'{"id":"a","qty":1,"\\u0071ty":2}\n', 'duplicate_key')

    def test_numbers(self):
        for token in (b'NaN', b'Infinity', b'-Infinity', b'1.0', b'1e999', b'12345'):
            with self.subTest(token=token):
                self.reject(b'{"id":"a","qty":' + token + b'}\n', 'number')

    def test_boolean_qty(self):
        self.reject(b'{"id":"a","qty":true}\n', 'schema')

    def test_bad_shape(self):
        for raw in (b'null\n', b'[]\n', b'1\n', b'{"id":"a"}\n',
                    b'{"id":"a","qty":1,"extra":0}\n', b'{"id":"a","qty":{}}\n'):
            with self.subTest(raw=raw):
                self.reject(raw, 'schema')

    def test_bad_id(self):
        for identifier in ('', 'a b', '../x', 'বাংলা', 'a' * 17, '\ud800'):
            with self.subTest(identifier=identifier):
                raw = (json.dumps({'id': identifier, 'qty': 1}) + '\n').encode('ascii')
                self.reject(raw, 'schema')

    def test_range(self):
        for qty in (-1, 1001):
            self.reject(f'{{"id":"a","qty":{qty}}}\n'.encode(), 'schema')

    def test_maximum_record_output(self):
        report, output = self.process(b'{"id":"abcdefghijklmnop","qty":1000}\n')
        self.assertEqual(len(output), 50)
        self.assertEqual(json.loads(output), {'id': 'abcdefghijklmnop', 'qty': 1000, 'units': 2000})
        self.assertEqual(report['accepted'], 1)

    def test_crlf(self):
        report, output = self.process(GOOD[:-1] + b'\r\n')
        self.assertEqual(output, EXPECTED)
        self.assertEqual(report['input_bytes'], len(GOOD) + 1)

    def test_initial_bom_fatal(self):
        with self.assertRaisesRegex(batch.BatchError, 'BOM'):
            self.process(b'\xef\xbb\xbf' + GOOD)

    def test_missing_final_lf_fatal(self):
        with self.assertRaisesRegex(batch.BatchError, 'missing final LF'):
            self.process(GOOD + GOOD[:-1])

    def test_record_exact(self):
        raw = GOOD[:-1] + b' ' * (256 - len(GOOD)) + b'\n'
        report, output = self.process(raw)
        self.assertEqual((len(raw), report['input_bytes'], output), (256, 256, EXPECTED))

    def test_record_over(self):
        with self.assertRaisesRegex(batch.BatchError, 'record byte limit'):
            self.process(GOOD[:-1] + b' ' * (257 - len(GOOD)) + b'\n')

    def test_bounded_requests_and_exact_input(self):
        with TraceReader(GOOD) as source, io.BytesIO() as stage:
            batch.process_stream(source, stage, max_input=len(GOOD))
            self.assertEqual(source.requests, [len(GOOD) + 1, 1])

    def test_total_over(self):
        with self.assertRaisesRegex(batch.BatchError, 'input byte limit'):
            self.process(GOOD + b'\n', max_input=len(GOOD))

    def test_count_rejected_counts(self):
        with self.assertRaisesRegex(batch.BatchError, 'record count limit'):
            self.process(b'\n' + GOOD, max_records=1)

    def test_count_exact(self):
        report, output = self.process(GOOD * 2, max_records=2)
        self.assertEqual((report['total'], output), (2, EXPECTED * 2))

    def test_output_exact(self):
        report, output = self.process(GOOD, max_output=len(EXPECTED))
        self.assertEqual((report['output_bytes'], output), (len(EXPECTED), EXPECTED))

    def test_output_over(self):
        with self.assertRaisesRegex(batch.BatchError, 'output byte limit'):
            self.process(GOOD, max_output=len(EXPECTED) - 1)

    def test_sample_cap(self):
        report, output = self.process(b'\n' * 8)
        self.assertEqual((report['rejected'], len(report['samples']), output), (8, 5, b''))
        self.assertEqual(report['reasons']['blank'], 8)

    def test_invalid_limits(self):
        for limits in ({'max_input': True}, {'max_line': 0}, {'max_records': 1001}, {'max_output': 32769}):
            with self.subTest(limits=limits), self.assertRaisesRegex(ValueError, 'invalid budget'):
                self.process(GOOD, **limits)

    def test_disk_success_and_preservation(self):
        with TemporaryDirectory() as directory:
            root = Path(directory)
            source = root / 'orders.jsonl'
            source.write_bytes(GOOD)
            report = batch.run_batch(root)
            self.assertEqual((root / 'clean.jsonl').read_bytes(), EXPECTED)
            self.assertEqual(source.read_bytes(), GOOD)
            self.assertEqual(report['accepted'], 1)
            self.assertEqual(sorted(p.name for p in root.iterdir()), ['clean.jsonl', 'orders.jsonl'])

    def test_existing_output_preserved(self):
        with TemporaryDirectory() as directory:
            root = Path(directory)
            (root / 'orders.jsonl').write_bytes(GOOD)
            target = root / 'clean.jsonl'
            target.write_bytes(b'old')
            with self.assertRaises(FileExistsError):
                batch.run_batch(root)
            self.assertEqual(target.read_bytes(), b'old')
            self.assertEqual((root / 'orders.jsonl').read_bytes(), GOOD)

    def test_fatal_no_publication(self):
        with TemporaryDirectory() as directory:
            root = Path(directory)
            raw = GOOD + GOOD[:-1]
            (root / 'orders.jsonl').write_bytes(raw)
            with self.assertRaises(batch.BatchError):
                batch.run_batch(root)
            self.assertEqual([p.name for p in root.iterdir()], ['orders.jsonl'])
            self.assertEqual((root / 'orders.jsonl').read_bytes(), raw)

    def test_missing_file(self):
        with TemporaryDirectory() as directory:
            root = Path(directory)
            with self.assertRaises(FileNotFoundError):
                batch.run_batch(root)
            self.assertEqual(list(root.iterdir()), [])

    def test_real_input_max(self):
        with TemporaryDirectory() as directory:
            root = Path(directory)
            raw = (GOOD[:-1] + b' ' * (256 - len(GOOD)) + b'\n') * 256
            (root / 'orders.jsonl').write_bytes(raw)
            report = batch.run_batch(root)
            self.assertEqual((report['input_bytes'], report['total']), (65536, 256))
            self.assertEqual((root / 'clean.jsonl').read_bytes(), EXPECTED * 256)

    def test_output_failure_cleanup(self):
        real_open = open
        class FailingOutput:
            def __init__(self, file):
                self.file = file
            def __enter__(self):
                self.file.__enter__()
                return self
            def __exit__(self, *args):
                return self.file.__exit__(*args)
            def write(self, data):
                self.file.write(data[:3])
                raise OSError('injected write failure')
        def injected_open(path, mode, **kwargs):
            file = real_open(path, mode, **kwargs)
            return FailingOutput(file) if mode == 'xb' else file
        with TemporaryDirectory() as directory:
            root = Path(directory)
            (root / 'orders.jsonl').write_bytes(GOOD)
            with patch('jsonl_batch.open', side_effect=injected_open, create=True):
                with self.assertRaisesRegex(OSError, 'injected write failure'):
                    batch.run_batch(root)
            self.assertEqual([p.name for p in root.iterdir()], ['orders.jsonl'])
            self.assertEqual((root / 'orders.jsonl').read_bytes(), GOOD)


if __name__ == '__main__':
    unittest.main()
```

Expected: 32 test methods pass in each execution mode; timings vary. The maximum output record test checks a 16-character ID and the largest allowed quantity. Observe which tests use `BytesIO` and which exercise a real temporary file. Verify the source bytes independently and inspect that no stage file remains. Do not replace meaningful failure tests with broad mocks that bypass the actual parser.

To debug a test, run it in isolation, for example:

```bash
python -m unittest -v test_jsonl_batch.JsonlTests.test_duplicate_key
```

Before you change the program, predict which tests should fail. The no-overwrite test must detect `xb` changed to `wb`; the duplicate-key test must detect the removal of `object_pairs_hook`; the exact-size test must detect an off-by-one boundary change. Restore the code before moving on, then run the entire suite. These are deliberately introduced defects in disposable scratch copies, never changes to a live program or original curriculum file.

## 12. Complexity and engineering trade-offs

Let `B` be input bytes, `L` be maximum returned frame size (256 accepted, 257 with probe), `N` be physical record count, `O` be emitted output bytes and `C` be the configured copy chunk. A sequential pass performs input decoding, parsing, schema validation, transformation and staging. The final copy reads and writes `O` bytes. For this bounded, narrow schema and ordinary parser behavior, the work scales approximately with `B + O`; exact parser and dictionary costs depend on input shape and implementation. No timing benchmark is claimed. A general JSON parser can have more complex behavior, especially on malicious or deeply nested values.

Application live data consists of a raw frame, decoded string, parsed object, serialized output, fixed diagnostic counters/samples, and I/O buffers; publication adds one bounded copy chunk. With a fixed schema and hard limits, live working storage is bounded with respect to the number of records (not a measured RSS claim). Python objects, decoder allocations, allocator retention, OS cache, temporary files on memory-backed filesystems and integer counter widths all affect actual memory. Without caps on record size or accumulator cardinality, streaming does not guarantee bounded memory. A list of accepted objects or a dictionary of all unique IDs grows with input. A temporary staging file uses additional filesystem space proportional to `O`; during copy both stage and target coexist, up to `2 * 32,768 = 65,536` logical output bytes, excluding filesystem metadata/allocation and source. No claim about physical blocks or page cache follows from this arithmetic.

Maximum output line derivation: `{"id":"abcdefghijklmnop","qty":1000,"units":2000}\n` (where `\n` represents one LF byte) has 50 bytes: constant syntax and field names plus 16 ID characters and two four-digit quantities. The theoretical count-only upper bound is `1000 * 50 = 50,000` bytes, but the 32,768-byte output guard is more restrictive. The input limit can further restrict reachable output depending on record lengths. It is possible to hit the output limit with enough short, maximum-length accepted records; abort rather than silently truncate. All three limits (line, cumulative input, cumulative output) are independent. The exact upper bound on successful staged output is at most 32,768 bytes; actual successful totals may be smaller depending on line lengths. A one-byte probe can read at most one extra logical byte past the cumulative cap before raising. The stage does not retain all input objects.

| Choice | Benefit | Cost / limitation |
|---|---|---|
| Full JSON array load | Simple complete-document semantics | Materializes the document; unsuitable for unbounded data |
| Plain text JSONL iteration | Clear and convenient | No raw byte bound; decoder read-ahead affects isolation |
| Bounded binary JSONL | Precise logical frame budgets | More policy and error-handling code |
| Immediate incremental output | Low latency and no staging copy | May expose partial output after failures |
| Staged incremental output | Parse/limit failure before publication | Extra storage and copy; still not atomic or durable by itself |
| Exact duplicate-ID detection | Stronger cross-record validation | State grows with distinct IDs unless explicitly bounded or externally indexed |
| Fixed rejection counters | Bounded diagnostic state | Cannot reconstruct every rejected payload |

For an actual large batch, choose limits from expected workload, deployment quotas, privacy classification, and downstream service-level objectives. Do not increase the teaching ceilings simply to make a large file run. Partition approved input or implement an appropriate higher-scale design with separate authorization, benchmarking and failure tests. There is no production SLA or memory measurement here.

## 13. Systematic debugging, security and failure policy

| Symptom | Likely cause | Investigation and corrective action |
|---|---|---|
| `Extra data` | Two serialized values in one frame | Inspect a tiny synthetic reproduction; check producer delimiter placement |
| Unexpected `JSONDecodeError` | Trailing comma, invalid literal, raw control character or multiline formatting | Compare one frame against the declared grammar; do not repair silently |
| `encoding` count rises | Non-UTF-8 or damaged bytes | Verify source encoding contract; do not set `errors='ignore'` |
| `duplicate_key` | Repeated member names, possibly escaped equivalent names | Correct producer; never accept arbitrary last-wins without policy |
| `number` | Float/exponent, nonstandard constant or oversized integer token | Review domain numeric contract; avoid weakening it just to accept data |
| `schema` | Missing/extra keys, wrong type, out-of-range quantity or bad ID | Check schema version and conversion rules |
| `missing final LF` | Tail truncated or file follows optional-LF convention | Confirm producer completeness contract; explicitly change policy only if authorized |
| `record byte limit` | Long line or wrong framing | Stop safely; do not retry with unlimited `readline()` |
| `FileExistsError` | Target already exists | Keep target; choose authorized new workspace or replacement workflow |
| `OSError` | File access/write/flush or device failure | Stop, inspect authorized error category and partial output; no fake success |
| Successful report but rejected records | Data-quality failure, not necessarily batch execution failure | Reconcile counts; caller chooses acceptance or reprocessing |

Troubleshoot by first reproducing the smallest fixture, isolating the stage (framing, decoding, parsing, schema, transformation, publication), comparing expected and actual values, then repairing only the faulty layer and rerunning negative and positive tests. Do not print real raw records or exception messages that contain user values. In a service, diagnostics may expose paths, keys or payloads; log only approved fields and bounded metadata. Input size limits do not guarantee CPU/time limits, nor do they eliminate parser vulnerabilities. Parsing JSON does not execute Python code like unsafe deserialization formats can, but valid values can still be hostile to a downstream operation (for example, path or prompt injection). Treat content as data and validate it at each use boundary.

A line-oriented batch can recover after a malformed complete line because the format contract treats LF as framing, not because arbitrary corrupted streams are reliably resynchronizable. An upstream producer could truncate at a valid boundary or emit several lines per record; use a manifest and provenance when completeness matters. Preserve source data for authorized remediation, but avoid retaining personal or secret rejected content by default. Compression needs independent expanded-byte budgets, not just compressed size; covered in Module 15. Do not add gzip processing to this lab.

## 14. Guided practical coding exercises

All exercises use Python 3.13 standard library and the private synthetic workspace of §3. Each is a standalone exercise; keep your implementations separate from D8 and T1. Include a short contract, expected vs actual output, tests, cleanup evidence and a teach-back. Do not claim success without running. The solutions below are decompositions and hints, not finished implementations.

### G1 — Basic incremental JSONL inventory writer (beginner)

**Purpose / prerequisites:** Apply §§4–7, `open`, loops, dictionaries and JSON serialization. Create a new UTF-8 JSONL file containing three objects with integer `id` and `qty` fields. Input is `[{"id":1,"qty":2},{"id":2,"qty":0},{"id":3,"qty":4}]` as a small literal fixture. Write one value per line in order, using exclusive creation, compact separators and LF. Read the file back line by line and compute the total quantity, 6; count 3. Do not create a list of output objects in the reader.

Steps: create the temporary directory; predict the exact bytes of the first line `{"id":1,"qty":2}\n`; iterate and serialize; reopen and sum; check file closure and raw line count in this tiny fixture. For an empty list, expect empty file and zero total. For a target containing `old`, expect `FileExistsError` and unchanged bytes. Reject negative quantity or Boolean in your input validation before serialization. Design a validation-first or staged output strategy for invalid records; document the policy. Hints: use `allow_nan=False`, `newline='\n'`, `type(value) is int`, and no `readlines`. Failure modes: forgetting LF, using `w`, or converting `True` to one. Complexity: one pass per direction; live state of the reader is one bounded trusted record plus sum. Deliver code, test cases for normal/empty/invalid/existing target, and explain why the exercise is not an untrusted-large-file reader.

### G2 — Classify malformed complete lines (intermediate)

**Purpose / prerequisites:** §§8–9 and Module 06 exceptions. Write a bounded in-memory classifier over `b'{"qty":2}\n\n{"qty":true}\n{bad}\n{"qty":0}\n'`. Schema: exactly a `qty` integer, 0–1000. Accept two, reject three (blank, schema, syntax) and sum accepted quantity 2. Use a 64-byte maximum frame including LF, 128-byte cumulative limit and 10-frame cap. Use strict UTF-8, explicit LF check and the one-byte probe. Return fixed counters and at most two diagnostic samples. For this exercise implement duplicate-key rejection too, using the same hook pattern as §10; reject numeric extensions rather than defaulting them.

Steps: split responsibilities into bounded reader and parser; define reason codes before coding; hand-trace five frames; classify only expected exceptions; compare sum and reconciliation. Test exact frame boundary (pad a valid record with spaces before LF), one-byte excess, invalid UTF-8, a duplicate key, EOF, and final fragment. Hint: use a positive-size `readline` request even when no byte budget remains. Do not catch `Exception` to continue. Deliver the function, tests and a trace table. Acceptance: 5 = 2 + 3; sum 2; no unlimited accumulation; all malformed complete frames counted and fatal limits reported separately.

### G3 — Add strict policy to a staged batch (intermediate)

**Purpose / prerequisites:** D8/T1 and resource-lifetime skills. Copy D8 into a new scratch implementation and introduce an explicit `strict` Boolean (default false). In strict mode, any `RecordError` must stop the batch without publishing; in quarantine mode preserve the original 3/1 behavior. Do not change the framing or size policy. Validate the option at the boundary using explicit checks. Use D8's four-line fixture. Strict expected: raises a controlled batch-level error at line 2, source unchanged, target absent. Quarantine expected: 3 accepted, 1 rejected. A pre-existing target must remain unchanged in either case. Hints: decide within the narrow record exception handler; propagate or translate with a stable message; do not continue in strict mode. Test clean success, invalid first/last line, strict invalid option, exact output budget and injected write failure. Explain why using a temporary stage is relevant even in strict mode, and why an output stage does not imply atomic publication. Deliver code, tests and a policy decision record.

## 15. Independent programming exercises (without AI)

Use the same safety and evidence requirements. Before coding, write inputs, outputs, invariants and tests. Try independently for a focused session; use the hints only after identifying a specific blocker. Do not change D8 or its tests to make your solution pass.

### I1 — Streaming status counter

**Problem:** A synthetic inference-event JSONL file has exactly `status` (`ok` or `error`) and `latency_ms` (integer 0–10000). Transform no output records; return counts, total latency and mean latency of `ok` requests (`None` when there are no `ok` requests). For `{"status":"ok","latency_ms":10}`, `{"status":"error","latency_ms":30}`, `{"status":"ok","latency_ms":20}` followed by LF each, expect counts 2/1, total latency 60 and mean-ok 15. Invalid complete records must be counted with bounded reason categories; limits 128 bytes per frame, 4096 total bytes and 100 frames. Require LF, no initial BOM; reject non-finite numbers and duplicate members. Do not divide by zero or average rounded intermediate values. Use an authorized temporary file and no external libraries. Test empty, all errors, zero and maximum latency, malformed UTF-8, oversized frame and missing final LF. Hints: maintain count and sum separately; one record contributes to at most one status counter. Complexity: one pass and fixed working state subject to bounds. Deliver a reusable function, tests, expected/actual table and explain why storing every latency would grow memory.

### I2 — Bounded distinct-order validation

**Problem:** Extend the `id,qty` contract in a new program to reject repeated accepted identifiers. Choose a hard maximum of 20 distinct accepted IDs; when another valid new ID would exceed the cap, abort before publishing. Invalid records do not reserve IDs; repeated IDs produce the `duplicate_id` reason. Use the same safe file and byte limits as D8. Example lines `a,3`, `a,2`, `b,0` encoded as JSON objects yield two accepted, one duplicate rejection. Test rejected first use of ID followed by valid use, exactly 20 distinct IDs and a 21st, duplicate at capacity, source and target preservation. Hints: validate before membership mutation; check cardinality before adding new accepted ID; do not use a list for repeated lookup. Explain the distinction between bounded distinct state and unbounded uniqueness; a disk-backed database or external index is a later design. Deliver a contract, implementation and regression suite. No raw IDs in diagnostics.

### I3 — Document-to-JSONL conversion with bounded input

**Problem:** Convert a small JSON array document of objects into JSONL using the strict integer and `id,qty` schema from File 04 and this lesson. Input is a finite UTF-8 array of at most 20 records and 4096 bytes. Source `[ {"id":"a","qty":3}, {"id":"b","qty":2} ]` should produce two compact LF-terminated object records. Reject non-array values, duplicate keys, invalid types, bad range and oversized input; do not publish any partial output on invalid data. Use temporary staging and exclusive publication, with output <=4096 bytes. A bounded `read(4097)` is allowed for the small *array* input, not unbounded loading. Test empty array, invalid second member, extra data, malformed UTF-8, input/output budgets, and existing output. Hints: distinguish whole-document parsing from line parsing; validate before output; reuse a pure schema function. Explain why this design must not be advertised as a constant-memory parser of arbitrary JSON arrays. Deliver code, tests, documentation of failure policy and an independent hand-trace.

## 16. Integrated mini-project — JSONL order quality and transformation pipeline

### 16.1 Problem and scope

Build a reusable local pipeline that consumes a finite `orders.jsonl` feed and produces a transformed JSONL export plus a quality summary returned to the caller. This is a small exercise in engineering data contracts, not the module's scheduled CSV-to-JSON CLI project. Use a private temporary workspace; no real personal/financial/production data or network access. Prerequisites: complete the earlier SC01 and SC02 lessons, D8/T1 and independent practice. Tools: Python 3.13, `json`, `pathlib`, `tempfile`, `unittest`; no dependencies.

### 16.2 Requirements and acceptance contract

Reuse D8's input schema, framing/encoding, limits, transformation and rejection accounting. Extend it with explicit strict and quarantine modes from G3 and bounded duplicate checking from I2 (maximum 20 accepted distinct IDs). Make the duplicate policy a deliberate documented rule. The output schema remains `id`, `qty`, `units`. No external data, logging frameworks, command-line parsing, or databases needed. Provide a completed-run summary with accepted/rejected/total, input/output bytes, reason counts, fixed diagnostic samples and policy name. Do not store raw rejected records. In fatal runs, propagate a documented error instead of returning a misleading complete report. Strict mode stops before publication on the first invalid record. Quarantine mode continues through recoverable line errors but stops on fatal framing/budget failures. Do not blindly retry publication.

| Fixture | Expected behavior |
|---|---|
| Three valid lines and one invalid negative quantity | Quarantine: 4 total, 3 accepted, 1 rejected, `schema` count 1 |
| Same fixture in strict mode | Fatal, no target, source unchanged |
| Complete malformed JSON followed by valid line | Quarantine: reject first and emit second |
| Duplicate accepted ID | Rejection with fixed reason; strict mode stops |
| 21st distinct accepted ID | Fatal state budget; no final output |
| Exact byte/record limit | Accepted when all other requirements hold |
| Missing LF, oversized frame, initial BOM | Fatal regardless of mode |
| Existing target | Never overwrite or delete it |
| Simulated output failure | Propagate; attempt removal of newly created partial output; document cleanup failures |
| Empty file | Completed scan, zero counts, empty output; caller policy determines acceptability |

### 16.3 Implementation plan and suggested scratch structure

```text
jsonl-quality-lab/                 # learner-created scratch folder, not canonical tree
  README.md                      # contract and run/test instructions
  pipeline.py                    # pure parse/validate/transform + streaming orchestrator
  test_pipeline.py               # normal, negative, boundary and failure tests
  evidence.md                    # commands, versions, expected/actual, limitations
```

1. Write the data contract and a decision table before coding. Explain why strict and quarantine are different modes, and which failures are always fatal.
2. Implement a pure transform function. Test it on one record without a filesystem. Include a duplicate *member* test separate from duplicate *record ID* testing.
3. Implement bounded framing; use binary `readline` with positive overflow probes and fixed reason counters. Test reduced limits with small fixtures.
4. Implement fixed state and the distinct-ID cap; rejected rows consume record/byte budgets, but do not enter the accepted-ID set. Check the cap before staging the next accepted record.
5. Implement resource ownership and publication; explicitly document visibility, no-overwrite and durability limits. Test a fatal error after earlier valid records and a simulated write failure.
6. Reconcile counts and byte totals against an independently written oracle for a few small fixtures. Run normal and optimized suites, retain tests and compare source/target bytes.
7. Complete the README, record actual evidence and review security, maintainability and data privacy. Explain how the next CLI lesson could call your orchestration function without mixing argument parsing into the pure transform.

Deliverables: runnable scratch code, README, tests, at least three representative expected/actual fixture traces, decision record (mode and duplicate policy), evidence log including environment, commands, failed tests and corrections. Do not declare completion until all required cases pass and you can explain each code branch independently. A critical failure (source overwrite, missing limit or silent data loss) cannot be offset by other successful tests. The project is a learner task, not an already-implemented or accepted artifact.

## 17. Real-world applications and downstream integration

| Discipline | Use of JSONL | Engineering consideration |
|---|---|---|
| Software/backend engineering | Export records and exchange batches between services | Version schema and specify output completeness; JSONL is not an authorization mechanism |
| Data engineering | Ingest events, transform records and route invalid data | Define source partitions, schema, rejection accounting, checkpoints and replay semantics |
| DevOps/SRE | Process newline-delimited structured logs | Rotation, concurrent writers, truncation, redaction and retention need explicit policies |
| ML engineering | Prepare training/evaluation examples, prediction outputs | Validate labels/features, track dataset versions and split leakage; do not silently lose bad records |
| MLOps and AI infrastructure | Analyze inference requests, errors and usage | Bound cardinality of metrics, measure latency and cost correctly, avoid collecting sensitive payloads |
| Generative AI/LLM engineering | Store evaluation cases or structured prompt/response records | Follow the chosen platform's actual schema; redact secrets and personal data; treat prompt content as untrusted |
| Agentic AI engineering | Record tool calls and task events for later analysis | Do not treat event text as executable instructions; preserve provenance and isolate side effects |

JSONL makes append-oriented and sequential workflows convenient. It does not by itself supply transactions, exactly-once processing, database indexing, concurrent-write safety, confidentiality, authentication or guaranteed delivery. An event log may be part of a distributed design, but log offsets, checkpoint commits and idempotent sinks require additional protocols. Do not confuse the lab's completed scan with a durable production commit.

Downstream: the module's CSV-to-JSON CLI project may emit a JSON array as required, with JSONL as an optional separate format. Do not substitute JSONL for its canonical JSON contract without explicit authorization. Reuse parser/validator separation, bounded diagnostics, file safety and tests. File 06 introduces command-line arguments; Files 07–09 introduce standard streams, exit codes, logging and configuration. The stage-level streaming log toolkit, data-quality pipeline and later ML data engineering build on these contracts. In Module 15 learn incremental codecs/compression; in Module 21 measure memory and performance rather than relying on theoretical bounds alone.

## 18. AI-assisted coding verification and reproducible evidence

First implement the independent exercises without AI. If using AI after your attempt, ask for a review of a specific failure rather than a replacement program. Check every claimed API against the Python 3.13 environment, inspect diffs and independently run tests. Never provide real records, credentials, customer logs or private paths to a tool. AI-generated code must not weaken safety guards, alter acceptance criteria, replace tests with meaningless assertions, remove negative cases or catch all errors as success.

Use a mutation exercise in a disposable code copy: replace exclusive output mode with overwrite mode, remove the duplicate-key hook, weaken a byte limit, remove the LF requirement, or count only accepted records. Predict which test should fail. Run it and confirm a real assertion failure for the intended reason, restore the code and rerun the suite. If a defect survives, improve the test rather than celebrating a green suite. Add a holdout case unknown to the code generator, such as an escaped duplicate key or valid padded record exactly at a budget. Preserve the baseline suite; do not edit a failed expected value without independently proving the specification requires the change.

Evidence template (provisional local format; use the approved stage template when available):

| Field | What you record |
|---|---|
| Source/version | Lesson revision or checksum and code version |
| Environment | Python version, OS, interpreter path, dependencies (standard library only) |
| Contract | Encoding, framing, schema, mode, limits, authorization assumptions |
| Fixture | Synthetic input, byte length, expected output/diagnostics |
| Execution | Exact command, actual output, test method and result |
| Failure evidence | Expected error, observed error, source/target preservation, cleanup |
| AI use | What was suggested, what you verified, rejected changes, independent implementation evidence |
| Limitations | Untested platforms, untested failure modes, measurement gaps |
| Status | Not started / in progress / blocked / passed with observed evidence |

Explain the algorithm in your own words and recreate a minimal bounded parser without reading D8. Demonstrate how to debug a malformed frame, then extend it without relying on AI. Do not claim code has been executed based solely on a generated transcript. Learner completion and technical review of a lesson are different outcomes.

## 19. Knowledge assessment, mastery verification and handoff

### 19.1 Retrieval questions

Answer these without consulting the lesson; use the answer cues only after writing your answers.

| # | Question | Answer cue (check after attempting) |
|---:|---|---|
| 1 | How does JSONL differ from a JSON array document? | Independent LF-framed values vs one array document. |
| 2 | Is `null` valid in JSONL? Is it valid for D8? | Format yes; object-only application schema no. |
| 3 | Is a blank line a valid JSONL value? | No; count it as a malformed frame under this policy. |
| 4 | Why must a JSONL file use UTF-8? | Encoding is part of the format contract. |
| 5 | Are CRLF and a missing final LF permitted by the general format? | CRLF yes; final LF recommended, not mandatory. |
| 6 | Why does D8 reject a valid last value without LF? | Deliberately stricter local completeness policy, not a format rule. |
| 7 | Why does a string containing a newline not create an extra physical line after serialization? | JSON escapes the embedded control character. |
| 8 | Why avoid indentation for JSONL? | Pretty formatting may span physical lines. |
| 9 | Why use `loads` rather than `load` per frame? | One bounded frame is already a string; `load` consumes a file document. |
| 10 | What does `allow_nan=False` do? | Rejects non-finite floats on serialization; does not configure decoding. |
| 11 | How are duplicate object members detected? | `object_pairs_hook` observes decoded key-value pairs before last-wins collapse. |
| 12 | Why use exact integer type checks? | Booleans are `int` subclasses in Python; schema excludes them. |
| 13 | Why is `readline(limit+1)` useful? | One-byte probe distinguishes exact limit from excess without unlimited line allocation. |
| 14 | What is the difference between EOF and a blank line in binary reads? | `b''` vs nonempty `b'\n'`. |
| 15 | Why count rejected records against input budgets? | They still consume processing resources; cannot allow endless invalid records. |
| 16 | Why cap diagnostic samples? | Prevent growing memory/privacy exposure while maintaining aggregate counts. |
| 17 | Why is staging different from crash durability? | Staging delays publication; copy can fail/appear partial and close is not durable commit. |
| 18 | How many bytes can one maximum D8 output line contain? | 50 including LF; verify with the test and hand calculation. |
| 19 | When does streaming still grow memory with input? | Unbounded records, accumulated objects, distinct IDs, caches or queues. |
| 20 | What should a fatal incomplete scan report? | Failure or explicitly incomplete progress, never a completed reconciliation. |

### 19.2 Practical mastery gate

Provisional learner checkpoint, subject to the actual approved stage gates. Complete D1–D8 and T1 and compare actual outputs. Complete G1–G3, independently implement I1–I3, and demonstrate the mini-project against the acceptance contract. Without AI, write a small bounded LF reader, validate a parsed object, and explain the difference between a format rule and your stricter local policy. Reconcile the four-record roadmap fixture, verify an exact-size case, diagnose an invalid UTF-8 case, prove existing output is unchanged and demonstrate cleanup after injected failure. Describe limitations in output visibility, completeness, untrusted paths and memory measurement.

Required critical checks (all must pass): explicit UTF-8 policy, duplicate-key policy, correct framing and raw-byte/count/output budgets, no silent invalid-record loss, fixed diagnostics, no unintended overwrite, cleanup ownership, meaningful negative tests, and independent explanation. Aim for at least 16 of 20 retrieval questions correct on the first closed-book pass; revisit missed questions and reach correct explanations for all critical items before advancing. This numerical threshold is a study aid, not official stage policy. Re-run failed tests and regressions after remediation; retry the exercise after a day and a week.

### 19.3 Handoff

The next scheduled lesson is `../SC03-CLI-Streams-Logging-and-Configuration/06-command-line-arguments-with-argparse.md`. You will learn to accept input/output configuration and modes as command-line arguments while keeping processing separate from the CLI. The current subcategory has introduced structured file parsing, serialization and safe incremental processing. Do not confuse prepared lesson content with mastered skills; preserve your actual learner evidence before proceeding.
