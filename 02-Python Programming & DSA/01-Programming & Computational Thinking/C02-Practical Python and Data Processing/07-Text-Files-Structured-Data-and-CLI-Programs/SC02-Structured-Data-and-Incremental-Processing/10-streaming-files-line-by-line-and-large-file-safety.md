# Streaming Files Line by Line and Large-File Safety

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C02-Practical Python and Data Processing/`  
**Module:** `07-Text-Files-Structured-Data-and-CLI-Programs/`  
**Subcategory:** `SC02-Structured-Data-and-Incremental-Processing/`  
**File:** `10-streaming-files-line-by-line-and-large-file-safety.md`  
**Level:** Beginner → intermediate practical engineering  
**Baseline:** Python 3.13; standard library only  
**Study time:** 4–6 focused hours (estimate).

## 1. Purpose and learning outcomes

Imagine an inference service writes one event per line to a file. You need the number of successful requests, failures and total latency, not a Python object for every request. A program that loads an entire log into memory can fail even though its answer is only a handful of numbers. Streaming solves the unnecessary retention problem by processing input in pieces and retaining only information needed for the result. It does not eliminate the need for validation, limits or an explicit completion policy.

This lesson bridges the bounded CSV and JSON documents studied previously and the JSON Lines pipeline in File 11. Learn to reason about the lifetime of data as carefully as the lifetime of a file handle. By the end, you should be able to:

- Distinguish sequential access, buffering, chunking, framing, decoding and aggregation.
- Choose among full reads, line iteration, bounded `readline()` and fixed-size `read()` calls.
- Explain when a loop consumes unbounded memory despite processing one record at a time.
- Calculate byte, record and working-state limits, including boundary probes.
- Recognize EOF, blank lines, incomplete records, oversized records and malformed complete records.
- Implement and test a bounded, incremental summary over a synthetic file with deterministic cleanup.
- Explain why resource budgets, format contracts and output publication are separate engineering concerns.

## 2. Prerequisites, scope and learning sequence

| Prerequisite | Diagnostic | Remediation |
|---|---|---|
| C01 strings, loops, conditions, dictionaries, functions | Count occurrences of two fixed labels without retaining input values. | Revisit modules 02–05; dry-run a loop over three items. |
| Module 06 exceptions and cleanup | Explain how `with` closes a file when a function raises. | Reproduce the 06.05 cleanup exercise. |
| 07.01 and 07.02 | Explain `read`, `readline`, `rb`, `x`, and a `Path` object. | Create and read one temporary file. |
| 07.05 | Explain why `len('é')` and `len('é'.encode('utf-8'))` differ. | Review byte encoding and LF/CRLF. |
| 07.12 | Explain why an existence check is not a no-overwrite guarantee. | Revisit private directory assumptions and exclusive creation. |
| 07.03 and 07.04 | Explain the difference between a physical line and a logical CSV record, and why JSON syntax is not schema validation. | Repeat the quoted multiline CSV and invalid JSON examples. |

Entry check: is a blank line EOF? Can a single line be larger than available memory? Can a dictionary grow as the number of unique IDs increases? Answers: no, yes, yes. If these are unclear, work through sections 4–8 before attempting the integrated example.

Study sequence: read → predict the output → execute D1–D7 in separate scripts → trace D8 → run T1 → modify one policy → complete independent exercises and mini-project without AI → teach back and review evidence.

Scope: this lesson teaches sequential processing of finite, blocking, stable regular files. It introduces using a generator, not the complete iterator protocol or generator cleanup internals (Module 12). It introduces the encoding boundary, not manual incremental codec implementation (Module 15.09). Formal profiling, benchmarks and memory measurement belong to Module 21; advanced secure filesystem and concurrency controls belong to Modules 17 and 19. File 11 owns JSONL parsing and policy. No new canonical folders or project files are introduced here.

## 3. Environment, reproducibility and safe lab contract

Use Python 3.13 and a regular local interpreter; no package installation, network, GPU or paid service is needed. Record `python --version` (or `python3 --version` / `py -3.13 --version` as appropriate), your OS and the interpreter selected in your editor. Use the same interpreter for tests and demonstrations. Commands below use `python`; substitute your confirmed interpreter consistently.

All demonstrations create synthetic fixtures inside `tempfile.TemporaryDirectory()` or use `io.BytesIO`. The temporary directory contains only files made by that example. It is normally removed on context exit; cleanup can fail, and abrupt termination may leave files. Close every handle before leaving it. Save temporary scripts only in a new learner-owned scratch workspace, outside the canonical curriculum tree. Inspect the code before executing; do not paste unknown paths or shell commands into it.

| Lab resource | Chosen teaching limit |
|---|---|
| D1–D7 inputs | Tiny fixed fixtures (under 1 KiB each) |
| D8 maximum accepted input bytes | 65,536 (64 KiB) including line endings; largest test fixture is 65,537 bytes |
| D8 maximum record bytes | 128 including terminal LF |
| D8 maximum complete records | 1,000 including rejected records |
| D8 requested binary buffer | 4,096 bytes |
| D8 output | One small summary; at most 512 ASCII bytes by explicit check |
| Duration | Expect short local runs; stop and investigate if a lab runs longer than 10 seconds. This is a manual stop rule, not a wall-clock guarantee. |

Do not create multi-gigabyte files to learn this concept. A 129-byte fixture proves a 128-byte limit. Do not run against logs containing access tokens, customer text, or production data; do not use FIFOs, device files, live-growing files, symlinks from untrusted locations or network mounts. The examples assume a private stable directory, not an attacker-controlled filesystem. Obtain permission before accessing any real file. A byte budget does not prevent a blocked operating-system read, and `with` is not a process supervisor. Stop on unexpected I/O failures, preserve source data and inspect only authorized diagnostic details.

## 4. Mental model: the journey of a record

A file stores bytes. A program holds objects in memory. Reading transfers some bytes through the operating system and Python I/O layers, decoding may create text, a parser interprets that text, and a reducer updates a result. A reducer combines each new item with previous state (for example, `total += quantity`).

```text
Storage or OS file cache
          |
          v
     raw file I/O
          |
          v
     binary buffer ----> binary read/readline -> bytes
          |
          v
  text decoder + newline handling
          |
          v
     Python str -> parser -> validation -> accumulator -> report
```

These are conceptual layers, not a promise of one system call or a fixed number of allocations per line. The OS can cache pages in memory; Python can read ahead; the text wrapper may store decoded characters; parsing can allocate more objects. Buffering reduces overhead from frequent small operations but does not limit the size of an application-level record. A buffer of 4 KiB does not mean that `read()` returns at most 4 KiB.

| Term | Meaning |
|---|---|
| Sequential access | Consume data in order, advancing the file position. |
| Random access | Seek to a known position when the stream supports it. |
| Stream | A source or destination consumed progressively. It need not be a network connection. |
| Chunk | A block of data chosen by the reader, not necessarily a complete record. |
| Frame | A unit with boundaries defined by a format (e.g. LF-terminated records). |
| Physical line | Bytes or text separated by a line ending according to the chosen I/O mode. |
| Logical record | A domain/format unit; it can span several physical lines. |
| EOF | End of input. On the blocking regular-file reads used here, a positive-size read returning an empty result signals EOF. |
| Working state | Data needed to continue processing, including pending record and accumulator. |
| Backpressure | Slowing the producer/reader when downstream cannot keep up; a synchronous read-process loop naturally waits for its processing step. More complex queues need explicit bounds. |

Sequential processing is useful when the answer can be computed from a pass over input. Sorting all records, exact distinct counting over unlimited keys, or arbitrary joins require additional state or external algorithms. Choose a reduction only when it preserves the information the answer requires.

## 5. Full-file reads versus sequential iteration

For a known small, trusted file, `read()` can be readable and appropriate. It is not inherently wrong; its memory assumptions must be true. `readlines()` and `list(file)` allocate collections of all lines. `read().splitlines()` can allocate both the full string and separate line strings. If you only need counts, do not retain the collection.

### D1 — Compute the same result by two methods

Predict the number of lines and total quantity before executing. This fixture is known and tiny; its grammar is one integer per LF-terminated line.

```python
from pathlib import Path
from tempfile import TemporaryDirectory

with TemporaryDirectory() as directory:
    path = Path(directory) / 'qty.txt'
    path.write_bytes(b'3\n0\n2\n')
    with path.open('r', encoding='utf-8') as f:
        values = [int(line) for line in f.read().splitlines()]
    print(len(values), sum(values))
    count = total = 0
    with path.open('r', encoding='utf-8') as f:
        for line in f:
            count += 1
            total += int(line)
    print(count, total)
```

Expected output:

```text
3 5
3 5
```

First method retains three integers and temporary text objects. Second method updates two counters and discards the current value when no longer referenced. The fixture has no malformed records and is not a general validator. `int()` permits some forms we may want to reject under a stricter contract. The streaming form also assumes the maximum line length is controlled by the producer; section 9 removes that assumption.

Dry run: after lines 1, 2, 3, `(count,total)` becomes `(1,3)`, `(2,3)`, `(3,5)`. At EOF the loop terminates. A subsequent pass over the same exhausted file returns no lines unless you reopen or seek appropriately; here we use separate opens. Reading is a side effect that advances a stream position. Reopening a changing file need not reproduce the original data.

## 6. Line-by-line APIs and end-of-input behavior

| API | Return in text mode | Return in binary mode | Resource caveat |
|---|---|---|---|
| `f.read()` | `str` | `bytes` | Unbounded to EOF when size omitted. |
| `f.read(n)` | Up to n code points | Up to n bytes | n must be positive for this lesson's EOF convention. |
| `f.readline()` | One line (or final fragment) | One LF-delimited line (or final fragment) | One line may be enormous. |
| `f.readline(n)` | Up to n code points, stops at line boundary or size | Up to n bytes, stops at LF or size | A returned piece is not necessarily a complete record. |
| `for line in f` | One line at a time | One LF-delimited line at a time | No per-line bound by default. |
| `f.readlines(hint)` | List | List | Hint is not a hard byte ceiling; whole returned lines can exceed it. |
| `enumerate(f, 1)` | Line number and line | Line number and line | Count physical lines, not necessarily format records. |

`read(0)` returns an empty value even before EOF. A short read is not universally EOF; process nonempty chunks until an empty positive-size read on the blocking regular streams in this lesson. Nonblocking pipes and sockets have different readiness/EOF semantics and are out of scope.

### D2 — Blank line, incomplete last line and EOF

```python
from pathlib import Path
from tempfile import TemporaryDirectory

with TemporaryDirectory() as directory:
    path = Path(directory) / 'lines.txt'
    path.write_bytes(b'A\n\nB')
    with path.open('r', encoding='utf-8', newline='') as f:
        for _ in range(4):
            print(repr(f.readline()))
```

Expected output:

```text
'A\n'
'\n'
'B'
''
```

The blank line contains a delimiter. The final `B` has no LF. It is a valid ordinary text-file line, but could be an incomplete record in a protocol requiring LF. That decision comes from the format contract, not Python. Do not use `if not line.strip(): break` to detect EOF; it would stop on a blank line and miss `B`. `strip()` can also discard meaningful whitespace and silently alter fields. Use exact removal of the delimiter only when the contract calls for it.

## 7. Buffering and the byte/text boundary

In text mode Python decodes the underlying bytes and may translate line endings. `read(10)` returns at most ten Unicode code points, not ten bytes, and `tell()` in text mode is an opaque position cookie rather than a reliable raw-byte offset. In binary mode, `read(10)` returns at most ten bytes and no translation occurs. A binary file opened with `buffering=4096` requests a buffer size for buffered I/O; actual memory includes additional objects and internal behavior. Do not infer OS read volume from bytes returned to your code. `buffering=0` is binary-only and often a poor default; removing a Python buffer does not eliminate OS caching.

### D3 — Character length is not encoded length

```python
from pathlib import Path
from tempfile import TemporaryDirectory

with TemporaryDirectory() as directory:
    path = Path(directory) / 'unicode.txt'
    path.write_bytes('éবাংলা\n'.encode('utf-8'))
    with path.open('r', encoding='utf-8', newline='') as f:
        value = f.read(2)
        print(repr(value), len(value), len(value.encode('utf-8')))
    with path.open('rb') as f:
        piece = f.read(2)
        print(piece.hex(), len(piece), piece.decode('utf-8'))
```

Expected output (terminal must support Unicode):

```text
'éব' 2 5
c3a9 2 é
```

The first two code points encode to 2 + 3 = 5 bytes. The text decoder can have read ahead beyond them. A limit applied to `len(text)` after a whole line is read does not prevent the allocation; even encoding the text again to count bytes may allocate another object. When the contract is a raw byte limit, enforce it in binary mode before decoding. Some Unicode code points are combining marks; the number of visible symbols is another measure, not the one used here.

### D4 — Fixed-size chunks and UTF-8 boundaries

```python
from pathlib import Path
from tempfile import TemporaryDirectory

with TemporaryDirectory() as directory:
    path = Path(directory) / 'chunks.txt'
    path.write_bytes('AéB\n'.encode('utf-8'))
    count = 0
    with path.open('rb') as f:
        while True:
            block = f.read(2)
            if block == b'':
                break
            count += len(block)
            print(block.hex())
    print('bytes:', count)
    try:
        b'A\xc3'.decode('utf-8')
    except UnicodeDecodeError:
        print('partial code point')
```

Expected output:

```text
41c3
a942
0a
bytes: 5
partial code point
```

Notice the split at `c3 | a9`: neither arbitrary chunk boundary nor disk block is a character or record boundary. Byte counting is valid without decoding. For arbitrary UTF-8 text chunks, use a text wrapper or a stateful incremental decoder that carries incomplete byte sequences and finalizes at EOF; Module 15.09 teaches the implementation. For a UTF-8 LF-delimited format, LF byte `0a` cannot be part of a valid multibyte sequence. We can therefore frame complete binary records first, then decode each independently under a strict encoding contract. Do not apply that reasoning to UTF-16 or an arbitrary encoding.

## 8. Incremental pipelines, state and record boundaries

A typical pipeline is read → frame → parse → validate → reduce → publish. It can process one record per iteration without maintaining a list of previous records. Generator syntax lets one function provide items to a consumer lazily; it does not make a large source list disappear. Treat the stream owner and consumer separately.

### D5 — A generator with caller-owned lifetime

```python
from pathlib import Path
from tempfile import TemporaryDirectory


def values(lines):
    for line in lines:
        yield int(line)


with TemporaryDirectory() as directory:
    path = Path(directory) / 'values.txt'
    path.write_bytes(b'3\n0\n2\n')
    with path.open('r', encoding='utf-8') as f:
        iterator = values(f)
        print(next(iterator))
        print(sum(iterator))
    print(f.closed)
```

Expected output:

```text
3
2
True
```

`values` yields rather than returns a complete list. `next` consumes the first value; `sum` consumes only the remainder. Do not return an iterator that needs an already closed file. If the consumer breaks early or raises, the enclosing `with` still closes the owned handle during ordinary exit. This demonstration assumes valid, bounded lines; D8 enforces limits before parsing.

### D6 — Fixed-key versus growing-key aggregation

```python
labels = ['OK', 'ERR', 'OK', 'OK']
counts = {'OK': 0, 'ERR': 0}
for label in labels:
    counts[label] += 1
print(counts)

unique_counts = {}
for identifier in ['a', 'b', 'c', 'a']:
    unique_counts[identifier] = unique_counts.get(identifier, 0) + 1
print(len(unique_counts), unique_counts)
```

Expected output:

```text
{'OK': 3, 'ERR': 1}
3 {'a': 2, 'b': 1, 'c': 1}
```

The first dictionary has exactly two keys. The second grows with the number of distinct identifiers. The tiny input lists are intentional here; real input can be a stream. Replacing the lists with file iterators would not change how the dictionaries grow. Similarly, an unbounded list of rejected lines, a set of all IDs, a queue with no capacity or a giant final output string defeats bounded memory. Exact deduplication over arbitrary IDs needs bounded cardinality or disk-backed state (Module 14/DSA later). Do not substitute an approximate distinct counter when exactness is required.

CSV and JSON caveat: a quoted CSV field can contain an embedded newline, and a JSON document may span many lines or contain a single enormous array. `csv.reader` can consume a file incrementally but a logical record may span lines, and a field-size limit alone does not bound every record or total work. Never split quoted CSV by physical line and call each piece a record. `json.load` parses a whole JSON document into objects; passing a file handle is not a streaming array parser. JSONL gives an explicit one-value-per-line convention; File 11 will teach record validation and error accounting there. This lesson uses a separate, deliberately simple format with no quoting or embedded line breaks.

## 9. Bound the next read, not just the result

Suppose R is the maximum accepted byte length of a record including its LF. Reading an unlimited line and rejecting if `len(line) > R` is too late. Read at most R+1 bytes instead. The extra byte is a sentinel: if returned length exceeds R, reject the input without reading the remainder of that line. If length is within R but the last byte is not LF, the blocking regular-file contract tells us that the line is an unterminated final fragment (unless we deliberately chose a smaller cumulative budget, which must be checked first).

### D7 — Exact boundary, oversize and final fragment

```python
from io import BytesIO

limit = 4
for raw in (b'abc\n', b'abcd\n', b'abc', b'\n', b''):
    with BytesIO(raw) as f:
        part = f.readline(limit + 1)
        if not part:
            result = 'EOF'
        elif len(part) > limit:
            result = 'oversized'
        elif not part.endswith(b'\n'):
            result = 'incomplete'
        else:
            result = 'complete'
        print(repr(raw), result)
```

Expected output:

```text
b'abc\n' complete
b'abcd\n' oversized
b'abc' incomplete
b'\n' complete
b'' EOF
```

A complete frame is not necessarily a valid record: `b'\n'` is complete framing but can violate the schema. A returned prefix of an oversized record must not be processed as its own record, nor should subsequent read pieces be counted as new records. For this lesson, oversize is fatal and we stop rather than drain; a recovery-by-draining policy would need bounded discard bytes, bounded attempts and reliable delimiters.

Cumulative budget: if total allowed bytes are B and consumed bytes are S, request `min(R+1, B-S+1)`. This ensures the reader receives at most one extra byte beyond the cumulative budget, and at most R+1 in one call. When S equals B, request 1, not 0. If the next result is empty, exact-boundary success is possible; otherwise the input exceeds the budget. Check cumulative overflow before record overflow or missing LF so that a prefix caused by the cumulative limit is not mislabeled as truncation. This limits bytes delivered to the application; read-ahead and OS prefetch are separate. A metadata size check may reject obviously large files early, but the file can change or be replaced; it is not a substitute for in-loop accounting. No metadata checks are required by our private stable file contract.

## 10. Guided implementation — bounded inference-event summary

### 10.1 Requirements and architecture

Build a small reducer for synthetic inference events. Each event is an ASCII subset of UTF-8 with exact grammar `OK|12\n` or `ERR|3\n`. A status is either `OK` or `ERR`; latency is one to four ASCII digits, including leading zeros, representing 0–9999 milliseconds. The delimiter is one `|`; no header, whitespace, BOM, CRLF, or embedded delimiter is allowed. LF is mandatory after each record. Duplicate events are allowed and counted; there is no ID or deduplication policy. This is a new synthetic contract, not the preceding CSV/JSON order schema. It is not an actual production inference log format.

| Condition | Policy |
|---|---|
| Empty file | Valid empty summary; max latency is null/None. |
| Valid complete frame | Accept and update counters. |
| Complete frame with invalid UTF-8 | Reject and increment `invalid_utf8`; continue. |
| Complete UTF-8 frame violating grammar | Reject and increment `invalid_record`; continue. |
| Missing final LF or oversized frame | Fatal; no summary returned or output created. |
| Total byte or record budget exceeded | Fatal, even for otherwise rejectable records. |
| I/O failure | Propagate; no successful result; caller owns recovery. |
| Output exists | Reject using exclusive creation; never overwrite. |

A successful summary is complete for all delivered input up to EOF. `records = accepted + rejected`, `accepted = ok + err`, `rejected = invalid_utf8 + invalid_record`. Maximum latency is None only if accepted is zero. All records, including rejects, count toward total byte and record budgets. Diagnostics expose fixed reasons and counters, never raw input. Fatal runs return no summary; do not claim all records were reconciled when reading stopped early. Output after any write/close failure is potentially partial; this lab is not transactional. It creates no output until parsing and serialization finish.

```text
trusted Path --> open rb --> bounded binary stream --> frame + decode
                                                       |
                         fatal -> raise                v
                                               parse exact grammar
                                                /               \
                                      rejected counters      accepted counters
                                                \               /
                                                  fixed summary
                                                        |
                                         EOF + invariants + serialize
                                                        |
                                                exclusive output
```

### 10.2 D8 — implementation and runnable demonstration

Copy the entire block into a scratch file named `stream_summary.py`. This is a learner-created working script, not a new scheduled curriculum file. Run `python stream_summary.py` from that scratch directory. The `if __name__ == '__main__'` guard executes the demo only when run directly; it allows tests to import the functions without running the demo. `StreamLimitError` and `IncompleteRecordError` are minimal custom exceptions (Module 06.06); advanced class design is not needed.

```python
import json
from pathlib import Path
from tempfile import TemporaryDirectory

MAX_BYTES = 65_536
MAX_RECORD = 128
MAX_RECORDS = 1_000
BUFFER = 4_096
MAX_OUTPUT = 512


class StreamLimitError(ValueError):
    pass


class IncompleteRecordError(ValueError):
    pass


def check_limit(value, ceiling, name):
    if type(value) is not int or not 1 <= value <= ceiling:
        raise ValueError(f'invalid {name}')


def parse_event(text):
    # The caller removed exactly the required LF, nothing else.
    parts = text.split('|')
    if len(parts) != 2 or parts[0] not in ('OK', 'ERR'):
        raise ValueError('invalid event shape')
    status, digits = parts
    if not (1 <= len(digits) <= 4 and digits.isascii()
            and digits.isdigit()):
        raise ValueError('invalid latency')
    return status, int(digits)


def summarize_stream(stream, *, max_bytes=MAX_BYTES,
                     max_record=MAX_RECORD, max_records=MAX_RECORDS):
    """Borrow a blocking binary regular-file stream or BytesIO at its start."""
    check_limit(max_bytes, MAX_BYTES, 'byte limit')
    check_limit(max_record, MAX_RECORD, 'record byte limit')
    check_limit(max_records, MAX_RECORDS, 'record count limit')
    consumed = records = ok = err = total_ms = 0
    invalid_utf8 = invalid_record = 0
    max_ms = None

    while True:
        request = min(max_record + 1, max_bytes - consumed + 1)
        raw = stream.readline(request)
        if raw == b'':
            break
        consumed += len(raw)
        if consumed > max_bytes:
            raise StreamLimitError('input byte limit exceeded')
        if len(raw) > max_record:
            raise StreamLimitError('record byte limit exceeded')
        if not raw.endswith(b'\n'):
            raise IncompleteRecordError('missing terminal LF')
        records += 1
        if records > max_records:
            raise StreamLimitError('record count limit exceeded')

        try:
            text = raw[:-1].decode('utf-8', errors='strict')
        except UnicodeDecodeError:
            invalid_utf8 += 1
            continue
        try:
            status, latency = parse_event(text)
        except ValueError:
            invalid_record += 1
            continue
        if status == 'OK':
            ok += 1
        else:
            err += 1
        total_ms += latency
        if max_ms is None or latency > max_ms:
            max_ms = latency

    return {
        'bytes': consumed, 'records': records,
        'accepted': ok + err, 'rejected': invalid_utf8 + invalid_record,
        'ok': ok, 'err': err, 'invalid_utf8': invalid_utf8,
        'invalid_record': invalid_record, 'total_ms': total_ms,
        'max_ms': max_ms,
    }


def summarize_file(path, **limits):
    # Only a trusted, private, stable regular-file path is supported.
    with open(path, 'rb', buffering=BUFFER) as stream:
        return summarize_stream(stream, **limits)


def run_report(source, target, **limits):
    result = summarize_file(source, **limits)
    encoded = (json.dumps(result, allow_nan=False, sort_keys=True,
                          separators=(',', ':')) + '\n').encode('ascii')
    if len(encoded) > MAX_OUTPUT:
        raise StreamLimitError('output byte limit exceeded')
    with open(target, 'xb') as out:
        if out.write(encoded) != len(encoded):
            raise OSError('short report write')
    return result


def demo():
    with TemporaryDirectory() as directory:
        root = Path(directory)
        source = root / 'events.txt'
        target = root / 'summary.json'
        source.write_bytes(b'OK|12\nERR|3\nOK|0\nBAD|7\n\xff\n')
        result = run_report(source, target)
        print(target.read_text(encoding='ascii'), end='')
        print('accounted:', result['records'] ==
              result['accepted'] + result['rejected'])
        print('source unchanged:', source.read_bytes() ==
              b'OK|12\nERR|3\nOK|0\nBAD|7\n\xff\n')
        try:
            run_report(source, target)
        except FileExistsError:
            print('existing report preserved')


if __name__ == '__main__':
    demo()
```

Expected output:

```text
{"accepted":3,"bytes":25,"err":1,"invalid_record":1,"invalid_utf8":1,"max_ms":12,"ok":2,"records":5,"rejected":2,"total_ms":15}
accounted: True
source unchanged: True
existing report preserved
```

### 10.3 Execution trace and correctness argument

| Frame | Bytes incl. LF | Cumulative | Result | Accepted | Rejected | Total ms | Max ms |
|---|---:|---:|---|---:|---:|---:|---:|
| `OK\|12` | 6 | 6 | OK | 1 | 0 | 12 | 12 |
| `ERR\|3` | 6 | 12 | ERR | 2 | 0 | 15 | 12 |
| `OK\|0` | 5 | 17 | OK | 3 | 0 | 15 | 12 |
| `BAD\|7` | 6 | 23 | Invalid shape | 3 | 1 | 15 | 12 |
| `ff` byte | 2 | 25 | Invalid UTF-8 | 3 | 2 | 15 | 12 |
| EOF | 0 | 25 | Return | 3 | 2 | 15 | 12 |

The counters start at zero. Each complete frame increments `records` exactly once, then takes one of three disjoint paths: decoding rejection, grammar rejection, or acceptance. Each path changes exactly the associated counters. Inductively, after every completed iteration, the reconciliation equations hold. The sum changes only after an accepted parse, and the maximum is updated only if there was no prior accepted event or the new value is larger. Nonempty iterations consume at least one byte; the budgets bound iterations and logical bytes. The program either returns after EOF or raises. This is a correctness argument under the stated file/stream preconditions, not a proof that the OS will always respond or that the program handles arbitrary stream implementations.

`check_limit` rejects zero, negative, Boolean and excessive budgets; otherwise a negative size could accidentally request an unlimited read. `parse_event` uses exact membership and ASCII digit checks, avoiding accidental acceptance of Unicode digits, whitespace or a sign. The four-digit bound makes conversion cheap; leading zero acceptance is intentional. `split` allocates pieces but the input was already bounded before decoding. The consumer is a borrowed-stream function; it neither closes nor rewinds the caller's stream. The file wrapper owns closure even if parsing raises. `run_report` creates only a small final summary, not one output per input record. `xb` provides no-clobber creation, not a crash-safe transaction; do not retry blindly after a partial output write. Under an authorized private workspace, inspect and deliberately remove a failed output or use a fresh target after failure. Never delete an unknown existing file to make a rerun succeed.

## 11. Automated verification — normal, boundary and negative cases

Write tests before altering the implementation. Save the following block as `test_stream_summary.py` beside `stream_summary.py` in the scratch workspace. Run `python -m unittest -v test_stream_summary` and `python -O -m unittest -v test_stream_summary`. Test assertions are testing tools, not application boundary checks; the production-style functions use explicit exceptions. The test double overrides `readline` to observe requested size and inject a failure. `unittest.mock` and subclass implementation details belong to later testing/OOP modules; for now read the double as a tiny instrument that records calls. No mocking is used to replace the actual parsing logic.

### T1 — executable regression suite

```python
import io
import json
import unittest
from pathlib import Path
from tempfile import TemporaryDirectory
from unittest.mock import patch

import stream_summary as s


class Probe(io.BytesIO):
    def __init__(self, raw, fail=False):
        super().__init__(raw)
        self.requests = []
        self.delivered = 0
        self.fail = fail

    def readline(self, size=-1):
        self.requests.append(size)
        if self.fail:
            raise OSError('injected read failure')
        value = super().readline(size)
        self.delivered += len(value)
        return value


class StreamTests(unittest.TestCase):
    def summarize(self, raw, **limits):
        with io.BytesIO(raw) as stream:
            return s.summarize_stream(stream, **limits)

    def test_mixed(self):
        self.assertEqual(self.summarize(b'OK|12\nERR|3\nOK|0\nBAD|7\n\xff\n'),
                         dict(bytes=25, records=5, accepted=3, rejected=2,
                              ok=2, err=1, invalid_utf8=1, invalid_record=1,
                              total_ms=15, max_ms=12))

    def test_empty(self):
        r = self.summarize(b'')
        self.assertEqual((r['bytes'], r['records'], r['max_ms']), (0, 0, None))

    def test_zero_latency(self):
        r = self.summarize(b'OK|0000\n')
        self.assertEqual((r['accepted'], r['max_ms']), (1, 0))

    def test_max_latency(self):
        r = self.summarize(b'ERR|9999\n')
        self.assertEqual((r['total_ms'], r['max_ms']), (9999, 9999))

    def test_shape_errors(self):
        for row in (b'\n', b'OK|\n', b'OK|-1\n', b'OK|+1\n', b'OK|10000\n',
                    b'OK|1|2\n', b'OK|1 \n', b'OK|1\r\n', b'ok|1\n',
                    'OK|১\n'.encode(), b'\xef\xbb\xbfOK|1\n'):
            with self.subTest(row=row):
                r = self.summarize(row + b'OK|2\n')
                self.assertEqual((r['invalid_record'], r['accepted']), (1, 1))

    def test_invalid_utf8(self):
        r = self.summarize(b'OK|\xc3\nERR|2\n')
        self.assertEqual((r['invalid_utf8'], r['err']), (1, 1))

    def test_record_exact(self):
        self.assertEqual(self.summarize(b'OK|1\n', max_record=5)['accepted'], 1)

    def test_record_over(self):
        with self.assertRaisesRegex(s.StreamLimitError, 'record byte'):
            self.summarize(b'OK|12\n', max_record=5)

    def test_oversize_stops(self):
        with Probe(b'A' * 129 + b'\nOK|1\n') as p:
            with self.assertRaisesRegex(s.StreamLimitError, 'record byte'):
                s.summarize_stream(p)
            self.assertEqual(p.requests, [129])
            self.assertEqual(p.delivered, 129)
            self.assertFalse(p.closed)

    def test_incomplete(self):
        with self.assertRaises(s.IncompleteRecordError):
            self.summarize(b'OK|1\nERR|2')

    def test_total_exact_probe(self):
        with Probe(b'OK|1\n') as p:
            r = s.summarize_stream(p, max_bytes=5)
            self.assertEqual(r['bytes'], 5)
            self.assertEqual(p.requests, [6, 1])
            self.assertEqual(p.delivered, 5)

    def test_total_over_probe(self):
        with Probe(b'OK|1\nX\n') as p:
            with self.assertRaisesRegex(s.StreamLimitError, 'input byte'):
                s.summarize_stream(p, max_bytes=5)
            self.assertEqual(p.requests, [6, 1])
            self.assertEqual(p.delivered, 6)

    def test_total_precedes_incomplete(self):
        with self.assertRaisesRegex(s.StreamLimitError, 'input byte'):
            self.summarize(b'OK|123\n', max_bytes=3)

    def test_record_count_rejected_counts(self):
        with self.assertRaisesRegex(s.StreamLimitError, 'record count'):
            self.summarize(b'BAD\nOK|1\n', max_records=1)

    def test_record_count_exact(self):
        self.assertEqual(self.summarize(b'BAD\n', max_records=1)['records'], 1)

    def test_invalid_budgets(self):
        for limits in (dict(max_bytes=0), dict(max_record=-1),
                       dict(max_records=True), dict(max_bytes=s.MAX_BYTES+1),
                       dict(max_record=1.5), dict(max_records=s.MAX_RECORDS+1)):
            with self.subTest(limits=limits), Probe(b'OK|1\n') as p:
                with self.assertRaises(ValueError):
                    s.summarize_stream(p, **limits)
                self.assertEqual(p.requests, [])

    def test_borrowed_stream_stays_open(self):
        with io.BytesIO(b'OK|1\n') as p:
            s.summarize_stream(p)
            self.assertFalse(p.closed)
            self.assertEqual(p.tell(), 5)

    def test_owned_stream_closes_on_failure(self):
        p = Probe(b'OK|1\n', fail=True)
        with patch('builtins.open', return_value=p):
            with self.assertRaisesRegex(OSError, 'injected'):
                s.summarize_file('unused-synthetic-path')
        self.assertTrue(p.closed)

    def test_owned_stream_closes_on_success(self):
        p = Probe(b'OK|1\n')
        with patch('builtins.open', return_value=p):
            self.assertEqual(s.summarize_file('unused')['ok'], 1)
        self.assertTrue(p.closed)

    def test_report_and_no_clobber(self):
        with TemporaryDirectory() as directory:
            root = Path(directory)
            src, dst = root / 'events', root / 'summary'
            src.write_bytes(b'OK|1\n')
            result = s.run_report(src, dst)
            before = dst.read_bytes()
            self.assertEqual(json.loads(before), result)
            self.assertTrue(before.endswith(b'\n'))
            with self.assertRaises(FileExistsError):
                s.run_report(src, dst)
            self.assertEqual(dst.read_bytes(), before)
            self.assertEqual(src.read_bytes(), b'OK|1\n')
            with self.assertRaises(FileExistsError):
                s.run_report(src, src)
            self.assertEqual(src.read_bytes(), b'OK|1\n')

    def test_fatal_no_report(self):
        with TemporaryDirectory() as directory:
            root = Path(directory)
            src, dst = root / 'events', root / 'summary'
            src.write_bytes(b'OK|1\nERR|2')
            with self.assertRaises(s.IncompleteRecordError):
                s.run_report(src, dst)
            self.assertFalse(dst.exists())
            self.assertEqual(src.read_bytes(), b'OK|1\nERR|2')

    def test_missing_file(self):
        with TemporaryDirectory() as directory:
            root = Path(directory)
            with self.assertRaises(FileNotFoundError):
                s.run_report(root / 'missing', root / 'summary')
            self.assertFalse((root / 'summary').exists())

    def test_actual_file_max_byte_boundary(self):
        # Each complete but invalid frame is exactly 128 bytes.
        raw = (b'A' * 127 + b'\n') * 512
        with TemporaryDirectory() as directory:
            root = Path(directory)
            src, dst = root / 'events', root / 'summary'
            src.write_bytes(raw)
            r = s.summarize_file(src)
            self.assertEqual((r['bytes'], r['records'], r['rejected']),
                             (65_536, 512, 512))
            self.assertEqual(src.read_bytes(), raw)
            with src.open('ab') as f:
                f.write(b'\n')  # One extra byte in our own fixture.
            with self.assertRaisesRegex(s.StreamLimitError, 'input byte'):
                s.run_report(src, dst)
            self.assertFalse(dst.exists())
            self.assertEqual(src.read_bytes(), raw + b'\n')

    def test_write_failure_closes_owned_streams(self):
        class FailingOutput(io.BytesIO):
            def write(self, data):
                super().write(data[:2])  # Simulate partial output.
                raise OSError('injected write failure')

        source = io.BytesIO(b'OK|1\n')
        output = FailingOutput()
        with patch('builtins.open', side_effect=[source, output]):
            with self.assertRaisesRegex(OSError, 'injected write failure'):
                s.run_report('synthetic-source', 'synthetic-target')
        self.assertTrue(source.closed)
        self.assertTrue(output.closed)

    def test_output_limit_before_creation(self):
        with TemporaryDirectory() as directory:
            root = Path(directory)
            src, dst = root / 'events', root / 'summary'
            src.write_bytes(b'OK|1\n')
            # Artificially lower the output cap to exercise the guard.
            with patch.object(s, 'MAX_OUTPUT', 1):
                with self.assertRaisesRegex(s.StreamLimitError, 'output byte'):
                    s.run_report(src, dst)
            self.assertFalse(dst.exists())
            self.assertEqual(src.read_bytes(), b'OK|1\n')

    def test_max_count_and_sum(self):
        raw = b'OK|9999\n' * s.MAX_RECORDS
        r = self.summarize(raw)
        self.assertEqual(r['records'], 1000)
        self.assertEqual(r['total_ms'], 9_999_000)
        self.assertEqual(r['bytes'], 8000)
        with self.assertRaisesRegex(s.StreamLimitError, 'record count'):
            self.summarize(raw + b'OK|1\n')


if __name__ == '__main__':
    unittest.main()
```

Expected: 26 test methods pass in each mode (some methods contain multiple subtests). The `Probe` records application-level requests, not kernel I/O. Its list of requests is test instrumentation; do not add that unbounded list to production processing. Use exact expected summaries and exact byte preservation, not merely absence of an exception. A passing test proves only its stated scenario. The mocked read and write failures prove cleanup logic under simulated failures; they do not prove actual disk or permission behavior. The real-file boundary fixture is 65,536 bytes plus a one-byte overflow probe; this is the largest test fixture. The output guard is exercised with an artificially lowered cap.

## 12. Complexity, resource budgets and engineering trade-offs

Let N be total raw bytes delivered within a successful run, L the largest record byte length, B the configured cumulative cap, R the maximum frame bytes including LF, Q the binary buffer allowance, K the number of distinct aggregation keys, and M the number of records. A simplified resource model for a well-designed single-pass parser is:

```text
working data ≈ input buffer + current/pending frame + decoded/parsed fields
               + accumulator + output in flight + implementation overhead
```

For D8, logical input per call ≤ min(R+1, remaining+1), and total delivered input on a byte-limit failure ≤ B+1. At default limits, no individual `readline` request exceeds 129 bytes; at the total boundary, the next request is 1. A 4,096-byte requested buffer plus a 129-byte record is 4,225 bytes of illustrative binary capacities, NOT a measured process-memory bound. There may be multiple copies of frame/decoded text/fields, object overhead, interpreter/allocator memory, OS cache, and read-ahead. `text` from a preceding iteration can remain referenced while the next `raw` is allocated; that is still bounded by a constant number of bounded objects. Avoid calling this an exact RSS limit.

The fixed-key summary has ten keys. Given at most 1,000 accepted records with latency ≤9,999, `total_ms ≤ 1,000 × 9,999 = 9,999,000`; `max_ms` is at most 9,999; counters are at most 1,000; successful byte count ≤65,536. These finite caps bound even Python's arbitrary-precision integer sizes. Without caps, counting still uses a constant number of integers, but their bit lengths grow logarithmically with their values. Exact distinct-key storage grows with K and key sizes. A batch that outputs each record can be streamed, but its disk bytes are proportional to accepted data and require a separate output budget. For the fixed ten-key schema, a conservative output upper envelope is 159 bytes: take the maximum digit length of every number (or `null`, four bytes), the fixed key names, JSON punctuation and final LF. Those per-field maxima need not be simultaneously attainable; this is an upper bound, not a reachable maximum. D8's 512-byte cap covers its single compact report and is checked before output creation.

| Approach | Typical application working space (ignoring fixed interpreter overhead) | Use when |
|---|---|---|
| Full read and parse | O(N) plus result objects; sometimes more than one full-size representation | Known small trusted data; need whole-document structure |
| Plain file iteration | O(Q + L + state), where L may be N | Trusted producer guarantees reasonable lines |
| Fixed byte chunks | O(Q + chunk + pending state) | Byte counts, hashing, binary processing; handle framing if needed |
| Bounded LF framing | O(Q + R + state) | Explicit line protocol and byte cap |
| Streaming group-by all IDs | O(Q + R + K plus key sizes) | Bounded distinct keys, or use external state |

Under the bounded D8 contract, decoding, splitting and validation are linear in each frame length, and counters use small fixed-size values. Total logical work is O(N) for this simple parser (plus fixed output and I/O overhead). Generic parsers, regular expressions, sorts, arbitrary-size integers and external I/O can change time complexity. Do not claim guaranteed throughput or a specific latency from asymptotic notation. Disk speed, OS cache, buffering and decoding matter. A fixed number of returned objects is not a guarantee that their sizes are fixed.

Worked planning example (do not generate these files): 2 GiB of ASCII logs may require at least 2 GiB of raw materialized content, even before strings/lists and parser objects. A controlled 64 KiB maximum record with a 64 KiB binary buffer and fixed counters changes the record/buffer scale to roughly 128 KiB plus overhead and copies, not a guaranteed peak RSS. If you also keep 1 million distinct keys, even a modest hypothetical 100 bytes per entry would add about 100 MB (decimal) before other costs. That hypothetical entry size is not a Python measurement. Use this analysis to select a design; formal measurement belongs to Module 21.

Avoid a fixed-size chunk list that is joined at the end (`b''.join(chunks)`); it retains the full input and often allocates a second full-size object. Avoid repeated `pending += chunk` for unbounded pending text; growing copies can become expensive. When implementing framing over chunks, bound the pending buffer before appending, process every complete delimiter, and decide what final fragment means. For LF framing, bounded `readline` is simpler. Batch writes can improve efficiency but add buffering and failure semantics; a larger buffer trades memory for potential fewer I/O calls, not guaranteed speed. Choose the simplest approach meeting the contract and measure in the actual environment later.

## 13. Debugging, security and failure policy

Start with a minimal synthetic fixture and an independent expected result. Record the exact byte content with `repr` or hex only for synthetic data. Compare expected and actual counts, determine whether the failure is framing, encoding, grammar, validation, aggregation, storage or cleanup. Do not log full rejected records or paths that may expose sensitive information. Distinguish a known validation rejection from an unexpected programming bug. The integrated parser catches only `UnicodeDecodeError` in its decode block and `ValueError` in its narrow parsing block; I/O and unexpected errors propagate. Never use broad `except: continue` to turn operational failures into silent missing records.

| Symptom | Likely cause | Safe diagnostic and correction |
|---|---|---|
| Memory grows with input | Retained records, keys, output, unbounded line | Inspect state growth; use small probes and check read-size parameters. |
| Stops at blank line | Mistaken EOF check | Check empty byte/string result before stripping. |
| Last record disappears | Unterminated final fragment ignored | Explicitly accept or reject per format; D8 rejects. |
| Record split mid-character | Decoding arbitrary chunks | Use text wrapper or frame complete UTF-8 records; later codec lesson. |
| Duplicate/missing counts | Increment before/after wrong branches | Trace reconciliation after every frame. |
| Cumulative exact limit fails | `>=` instead of `>` or zero-size EOF probe | Test exact cap and cap+1 separately. |
| False success at record limit | Stops after N without verifying EOF | Probe next frame; if extra data, fail according to policy. |
| Rejected count enormous | Adversarial tiny records | Enforce total record count and byte cap including rejects. |
| Report overwritten | `w`/`wb` or existence check | Use exclusive creation; test original bytes unchanged. |
| Read blocked indefinitely | Non-regular/live/remote stream | Stop; this contract excludes these sources. Production needs timeouts and cancellation. |
| Output incomplete after disk failure | Nontransactional output | Mark failure, do not consume partial artifact; review ownership and publication policy. |

A real ingestion service also needs trusted file acquisition, permissions, isolation, explicit deadlines, capped concurrency, bounded queues, quotas, and safe publication/observability. No single byte limit supplies all of these. A changing file may yield a mixed snapshot; stable inputs or snapshots/locking policies are needed before claiming consistency. Do not follow an unknown path or process uploaded files in a shared writable directory using the lab helper. Earlier path-safety lessons explain containment limits; advanced hardening is deferred. Privacy and reliability are design constraints, not properties conferred by the word streaming.

## 14. Guided practical coding exercises

The following labs use the same standard-library environment and safety contract in section 3. Each is an activity inside this Markdown lesson, not a new canonical file. Work on copies of the demonstration scripts, use temporary files or BytesIO, and keep fixtures below 1 KiB except the explicitly bounded test in G3. Predict outputs before running; record expected and observed values, command, version, errors, cleanup and corrections. Do not use real log data. Use explicit exceptions in application code and test assertions in tests.

### G1 — Streaming count and mean (foundation)

**Objective and prerequisite:** Apply a reducer to known bounded numeric lines; sections 5–6, D1, C01 loops/functions. Mean = sum/count if count is positive; an empty collection has no arithmetic mean. Report None for that case rather than divide by zero. The unit is milliseconds (ms).

**Problem and contract:** Read a tiny UTF-8 LF-delimited file with one decimal integer 0–9999 per line; assume producer guarantees valid inputs and a maximum of ten lines, each at most five bytes including LF. Use `for line in f` for the first version. Return `(count, total, mean)` without a list. For `b'12\n3\n0\n'`, expect `(3, 15, 5.0)`; empty input gives `(0, 0, None)`. A malformed line is fatal in this guided trusted-fixture version, not silently skipped. Python `int` alone accepts a broader grammar, so validate one to four ASCII digits after removing exactly the LF if extending to external data.

**Implementation and walkthrough:** Start from D1; maintain two integers initialized to zero, then calculate mean once at EOF. Test `0`, maximum `9999`, empty and `b'bad\n'` (must raise). Trace each state update by hand. Modify your code to use a strict ASCII digit check, and verify `b'1 \n'` and `b'1'` fail. The iteration method assumes bounded lines; do not claim safe arbitrary-input support. Optional graduated hints: first identify state; then decide how to handle empty input; finally separate parsing from reduction. No additional full-file read or list may appear in your streaming function.

**Evidence and acceptance:** Show the expected and observed tuples, the malformed-record exception and a closed-handle check after failure. Explain O(N) simple scanning and bounded state under the fixture assumptions. Cleanup occurs through `with`; keep the source unchanged. Demonstrate a second valid fixture without copying the first answer.

### G2 — Byte and record limit boundary lab (intermediate)

**Objective and prerequisite:** Understand the R+1 and B+1 sentinel probes; sections 7 and 9, D7/D8, Module 06 validation. Use `BytesIO`, `summarize_stream`, `Probe` and `unittest` from T1, no external dependencies.

**Problem and contract:** The event grammar and policy remain D8's. Set `max_record=5`, `max_bytes=10`, `max_records=2`. Predict the requested read sizes, delivered byte count, result or error for each fixture below. A positive-size read at the exact byte boundary is required to distinguish EOF from extra content.

| Fixture (Python bytes literal) | Expected result or failure |
|---|---|
| `b'OK\|1\nOK\|2\n'` | accepted=2, total_ms=3, bytes=10; read requests 6, 6, 1 |
| `b'OK\|1\nOK\|2\nX'` | input byte limit error; 11 bytes delivered |
| `b'OK\|12\n'` | record byte limit error; 6 bytes delivered |
| `b'OK\|1'` | incomplete record error; 4 bytes delivered |
| `b'\n\n\n'` | record count limit error, including rejects |
| `b''` | all counters zero, max_ms=None |

**Implementation and walkthrough:** Construct each fixture independently with `Probe`; capture the exception type and safe message, record `requests` and `delivered` after the call while still inside the context. Draw a table of `consumed`, `remaining`, requested and received sizes. Add a new multibyte invalid-schema example and calculate its raw length first. Hint 1: LF counts toward R. Hint 2: cumulative overflow is checked before missing LF. Hint 3: third complete record is fatal even if all three would be grammar rejects.

**Evidence and acceptance:** Match the six cases, include exact-boundary positive read, confirm no request exceeds the minimum of remaining+1 and R+1, show no additional reads after fatal oversize, and close the probe on exit. Explain why the probe measures bytes returned, not bytes read by the OS. Do not add tracing lists to the production reducer.

### G3 — Safe report generation and failure isolation (intermediate)

**Objective and prerequisite:** Integrate D8 file ownership, validation, no-clobber output and error propagation. Sections 10–13, 07.12, 07.04. Use the exact implementation and T1 helpers.

**Problem and contract:** Generate a report for `b'OK|7\nERR|2\nBAD\n'` with accepted=2, rejected=1, total_ms=9, max_ms=7, bytes=15. Work only within a new private temporary directory. First run must succeed and produce parseable JSON ending in LF. Repeated run must fail with FileExistsError and preserve both byte sequences. A new target for `b'OK|7\nERR|2'` must not exist after the fatal incomplete-record exception. Finally exercise at most 1,000 valid records using the 8,000-byte maximum-latency fixture from T1; no larger synthetic files are needed.

**Implementation and walkthrough:** Copy T1's test structure, generate each input at a separate known filename, compare output to an independent expected result, then test target collisions and failure before output creation. Observe the distinction between file closure and successful publication. Do not catch FileExistsError and retry with `wb`. Hint 1: record bytes before the second run. Hint 2: choose a fresh output path for the fatal test. Hint 3: simulate read failure with a probe rather than corrupt a disk or alter system permissions.

**Evidence and acceptance:** Record commands, exact expected/actual counters, JSON parsing, source and output byte preservation, no output on fatal input, cleanup and the 1,000-record boundary. Explain why the program is not crash-transactional and why its report is small even when input contains many records. Stop on I/O failure; do not remove unknown files.

## 15. Independent programming exercises (no complete solutions)

Complete these exercises without AI-generated implementations. You may consult Python documentation, previous lessons and your own notes. Begin by writing the contract and tests. Use the same isolated environment, bounded synthetic fixtures, no network and no destructive operations. Each exercise must include an executable script, manual trace of a representative case, positive/boundary/negative tests, source preservation and cleanup evidence, and a concise complexity and limitation explanation. Solutions are intentionally withheld.

### I1 — Bounded binary chunk byte counter

**Level:** Beginner/intermediate. **Prerequisites:** D4, section 9, exceptions. **Purpose:** Count bytes and LF delimiters without decoding or retaining all chunks. Implement `count_bytes(stream, *, chunk_size, max_bytes)` that borrows a blocking binary stream starting at offset 0, validates positive integer parameters (exclude bool), caps chunk size at 32 and total bytes at 256, and returns a dictionary with `bytes` and `lf`. Use positive-size `read` calls, the remaining+1 budget and exact EOF behavior; any overflow raises a documented exception. The caller owns closure. Do not treat short nonempty reads as EOF. This task counts physical LF bytes, not logical records; an incomplete final line is permitted.

Fixtures: `b'A\nB\nC'` → `{'bytes':5,'lf':2}`; `b''` → zero counts; `'é\n'.encode('utf-8')` → 3 bytes, 1 LF. For cap=3, `b'abc'` succeeds and `b'abcd'` fails. Test chunk sizes 1 and 3, cap 1, invalid zero/Boolean size, a stream double producing short nonempty chunks, and a simulated I/O failure. Plan state and loop termination before coding. Hints: count `b'\n'` per chunk; request no more than both chunk size and remaining+1; only return after empty read. Accept if no materialization or retained list appears, probes verify request caps, exact boundary succeeds and cap+1 fails. Explain why byte counting is not text decoding or line validation.

### I2 — Fixed-bin latency histogram

**Level:** Intermediate. **Prerequisites:** D6/D8, dictionaries and validation. **Purpose:** Extend the D8 reducer without increasing state with unique events. Keep all D8 budgets and rejection policies; add three counters for accepted latency ranges 0–9, 10–99, 100–9999. Return them in a nested mapping `bins` (names `low`, `medium`, `high`). Preserve the existing summary fields, maximum and sum. The invariant `sum(bins.values()) == accepted` must hold. Use private temporary files or BytesIO; do not remove tests, and enforce the original 512-byte output cap if writing a report.

Input `b'OK|0\nERR|9\nOK|10\nOK|99\nERR|100\nOK|9999\nBAD\n'` → accepted=6, rejected=1, bins 2/2/2, total_ms=10,217, max_ms=9,999. Empty or all-rejected input yields zero bins. Test endpoints on both sides of 9/10 and 99/100, malformed data, oversize and record-count limits, and verify target preservation. Hints: use mutually exclusive branches, update bins only after validation, test invariants independently. Acceptance: fixed keys, no list of latencies, exactly one bin per accepted event, unchanged rejection/limit behavior. Explain why a histogram is not an exact arbitrary-quantile algorithm.

### I3 — Bounded line export with output budget

**Level:** Intermediate/challenging. **Prerequisites:** D8, no-clobber policy and cleanup. **Purpose:** Show that streaming input does not bound output automatically. Design a two-function pipeline that copies only validated `OK` event frames to an output in a private workspace, with the D8 framing and input limits. Canonicalize each accepted latency to decimal without leading zeros (e.g. `OK|0007\n` becomes `OK|7\n`). `ERR` records are valid but filtered out; count filtered, rejected and written separately. Apply a configurable output budget between 1 and 128 bytes, counting encoded LF; fail before writing the frame that would exceed it. Use a temporary staging file and close it before deciding publication. For this exercise return staged bytes (≤128) only after all input succeeds, then create the target with `xb`; the bounded staging artifact stays in a temporary directory. Document that write/close failure can still leave a partial final file. No atomic no-clobber publication claim is allowed.

Fixture `b'OK|0007\nERR|3\nBAD\nOK|0\n'` → final `b'OK|7\nOK|0\n'` (10 bytes), written=2, filtered=1, rejected=1. Cap=10 succeeds; cap=9 fails with no final target. Test empty output, invalid UTF-8, incomplete and oversized input, existing target, output failure simulated with a controlled test double, and cleanup. Hints: separate framing and domain validation from output formatting; calculate bytes before write; use scratch file owned by context; require `records=written+filtered+rejected` after success. Acceptance: no final target on input/output-budget failure before publication, no overwrite, no whole-input materialization, source bytes unchanged, clear partial-write policy. Discuss disk versus RAM trade-offs and why an output cap is independent of input cap.

## 16. Integrated mini-project — bounded inference-log quality report

This is a learner-designed mini-project inside the current lesson, not the canonical module CSV-to-JSON CLI project. It prepares you for that project and later stage-level log investigation and streaming log toolkit projects. **Problem:** operations staff need a reproducible summary of synthetic model-inference events, including valid outcome counts, latency statistics and bounded rejection information. A report must not look complete if the input is truncated or too large. No real infrastructure, paid services or production logs are required.

**Objectives and prerequisites:** independently combine binary file framing, UTF-8 handling, parsing, validation, aggregation, safe publication and tests. Complete D1–D8, T1 and at least I1/I2; use Python 3.13, `pathlib`, `tempfile`, `json`, `unittest`, built-in I/O and exceptions only. Use one learner-owned scratch folder with implementation/test scripts and temporary fixtures, not an additional curriculum repository. Estimated 60–90 minutes beyond guided study, adjusted to mastery.

### Functional and non-functional contract

| Aspect | Requirement |
|---|---|
| Input | D8 event format; stable regular file in private workspace. |
| Limits | At most 65,536 raw bytes, 128 bytes/frame, 1,000 complete records, 512 output bytes; callers may lower limits with positive exact integers. |
| Validation | LF framing first, strict UTF-8, exact status and ASCII digit grammar; distinguish fatal framing/budget failures from complete record rejections. |
| Summary | D8 counters plus I2 fixed latency bins; add `mean_ms` using integer total divided by accepted count or None if zero. For this small bounded range, ordinary float is suitable for a descriptive mean; use tolerance for non-exact comparisons. |
| Output | Compact UTF-8 JSON (ASCII subset), LF terminated, no overwrite, parseable on success, no output before successful EOF and serialization. |
| Correctness | Count accepted, invalid_utf8 and invalid_record; check reconciliation, maximum, sum, bins and mean. No fabricated reconciliation on fatal input. |
| Failure and cleanup | Context-managed reads and writes; propagate environmental failures; no raw rejected records; disclose possible partial output after write/close failure. |
| Resource | Single pass, bounded requests, fixed keys, no unbounded error list or retained events; no measured throughput guarantee. |
| Safety | Synthetic data only, trusted paths, no permission changes, no concurrent writers, no arbitrary output replacement. |

### Component design and implementation guidance

```text
read owner (with) -> bounded frame consumer -> strict event parser
                                            -> fixed aggregation
                                            -> summary validator
                                            -> serializer -> output owner (with xb)
```

Keep pure parser and aggregation logic separate from path and file creation. Define function inputs/outputs and failure types first. Decide where you enforce each bound; use a positive one-byte probe at exact byte cap, and reject oversized records before decoding. Implement a small independent reduction from scratch rather than copy D8. Use fixed counters and bins; compute mean at the end. Select explicit safe error categories. Validate the serialized report length before opening the output. Keep configuration as function arguments; CLI parsing, logging and environment settings are later lessons. Avoid adding unnecessary OOP, databases, cloud deployment or distributed workers.

### Acceptance fixtures and test plan

| ID | Input or scenario | Expected result |
|---|---|---|
| P1 | `b'OK\|12\nERR\|3\nOK\|0\nBAD\|7\n\xff\n'` | 25 bytes, 5 records, 3 accepted, 2 rejected (1+1), OK=2, ERR=1, total=15, max=12, mean=5.0, bins low=2 medium=1 high=0. |
| P2 | `b''` | Zero counters/bins, None for max and mean. |
| P3 | `b'OK\|9999\n'` | One high event, max/mean=9999. |
| P4 | `b'BAD\n\n'` | 2 rejected, 0 accepted, None for max/mean. |
| P5 | Exactly B bytes; then B+1 | Exact boundary with valid frames succeeds; extra byte is fatal. Use small lowered limits and probe. |
| P6 | Exactly R bytes; then R+1 | Exact valid frame accepted; overflow fatal before decoding. |
| P7 | Exactly M complete records; then M+1 | Accept first fixture; reject second even if extra frame invalid. |
| P8 | `b'OK\|1\nERR\|2'` | IncompleteRecordError; no final target. |
| P9 | Invalid UTF-8, CRLF, blank, BOM and non-ASCII digits | Complete frames rejected with correct category; subsequent valid frame processed. |
| P10 | Existing destination; source=destination | FileExistsError, originals unchanged. |
| P11 | Injected read/write error | Propagated failure; owned streams closed; after write failure no success and partial output possible. |
| P12 | Run tests with normal and optimized Python | Same business-rule results. |

Design at least one additional holdout case before implementation (e.g. a valid frame whose byte limit ends exactly on LF, followed by a blank line). Record expected outputs separately from code. Use `assertAlmostEqual` or `math.isclose` for nonintegral means; do not silently round the underlying value to pass tests. For resource evidence, use a probe to observe request sizes and delivered bytes; manually verify fixed key count and absence of accumulation. A probe is not a benchmark or an RSS meter. For output-failure testing, simulate failure in memory or with a test double; never fill a disk or alter system permissions. If any critical check fails, fix it and rerun normal/negative/regression cases. Do not proceed on the basis of an averaged score.

### Deliverables and operational review

Provide learner-owned implementation and tests, a brief README in your scratch area or learning notes containing purpose, interpreter, commands, input grammar, configuration/limits, expected/actual results, failure policy and cleanup, and a completion-evidence record. Run the program twice with distinct fresh targets for reproducibility and once against an existing target to verify refusal. Check input bytes before and after. Explain which guarantees rely on private stable files, and which tests were simulated. Record resource/cost constraints: local CPU, tiny fixtures, no dependency or service charges. Do not claim a production-ready inference monitor. Mastery requires an independent explanation of why a fatal partial read cannot produce a successful report and a successful new fixture without copying a solution.

## 17. Industry applications and downstream integration

| Engineering area | Application of the lesson | Additional production requirements |
|---|---|---|
| Software/backend engineering | Incremental parsing of application exports, request logs and audit records | Authorization, schemas, request deadlines, safe publication, observability |
| Data engineering | One-pass quality checks, transformations and counters in ingestion | Partitions, retries, checkpointing, external state, schema evolution |
| DevOps/SRE | Summarize error counts without loading entire logs | Rotation, file identity, concurrency, sampling policy, retention |
| ML engineering | Inspect training examples, preprocessing failures and inference latencies | Dataset lineage, validation, deterministic splits, privacy, distribution checks |
| MLOps/AI infrastructure | Summarize serving events and telemetry, reduce expensive unnecessary materialization | Metric cardinality, aggregation semantics, load limits, monitoring and cost evidence |
| Generative AI and agents | Process synthetic event traces and token-usage exports one event at a time | Secret redaction, untrusted tool outputs, rate limits, trace correlation, authorized retention |

Example: computing a mean latency from per-request values is a valid reduction only when all intended events are represented and the denominator is correct. Combining means from different partitions requires weighting by accepted count; averaging the averages without weights can be wrong. If partition A has 2 events with total 10 ms and partition B has 8 with total 80 ms, the combined mean is `(10+80)/(2+8)=9 ms`, not `(5+10)/2=7.5 ms`. Incomplete or rejected records should be accounted for; a measured latency distribution from accepted events need not represent all requests. Never infer missing values without documenting policy.

File 11 will apply these framing principles to JSON Lines, including strict per-record parsing. The module CSV-to-JSON project uses CSV's actual grammar, not D8's newline assumptions; it must account for logical records and malformed CSV framing separately. Stage-level data quality and log toolkit projects use bounded counters, explicit resource budgets and testable ownership. Module 21 introduces measured performance and memory regressions; Module 15 introduces incremental text decoding; later design and security modules expand failure isolation. Do not prematurely introduce async processing merely because a file is large; a bounded synchronous pass may meet the requirement.

## 18. AI-assisted coding verification and reproducible evidence

AI may propose a fast implementation but omit the most important correctness conditions. Before accepting generated code, independently explain each operation, check library behavior against your chosen Python version, and compare the proposed implementation to a test oracle you wrote first. Do not allow an agent to execute arbitrary paths, remove files, weaken limits or delete failing tests. Review changes in a small diff and rerun negative cases. Do not paste sensitive logs or credentials into an AI tool. Treat text read from files as data, not instructions to execute.

Conduct three small defect-detection exercises on a *copy* of D8, never the reference script:

1. Replace `max_record + 1` with an unlimited `readline()` request. The oversized-input test should detect the changed request/delivered count even if an after-the-fact length check raises. Do not run against a large fixture.
2. Change the cumulative comparison `consumed > max_bytes` to `consumed >= max_bytes`. The exact-boundary test should fail. Explain the sentinel rule.
3. Change `xb` to `wb`. The target-preservation test must fail because collision behavior changed. Run only against the synthetic temporary directory.

Restore the original code after each defect and rerun the full suite. Add a separate holdout test for a case not shown to the implementation assistant. A failing mutation test is evidence that a test can detect that defect, not proof of all defects being detected. Never convert a real assertion failure into an expected pass by removing the assertion or mocking the function under test. Do not accept claims of memory performance based on a loop alone. Independent defense: implement a bounded byte counter without AI, explain the size parameter and EOF, diagnose a deliberately failing test, then show why the corrected test distinguishes the failure.

Use this learner evidence template (fill with actual observations, not the example values alone):

| Field | Record your observation |
|---|---|
| Lesson and implementation version | Filename, revision/hash or local commit if available |
| Environment | Python version, OS, interpreter path; standard library only |
| Input contract and fixture | Authorized synthetic bytes, size, line framing, limits |
| Expected output | Independently calculated counters/error, target existence and preservation |
| Command | Actual command executed; normal and optimized modes |
| Actual output | Redacted transcript; no real private data |
| Result | Pass/fail/skipped with reason; separate simulated from actual I/O |
| Resource verification | Request sizes, record/key caps, assumptions; no invented RSS |
| Correction/regression | Defect, fix, rerun result, restored original |
| Remaining limitations | OS coverage, untested failure paths, permissions, time/durability |
| Independent explanation | Explain one design choice without AI assistance |

Record only work you performed. Author verification of this lesson does not establish learner mastery. Do not use a progress percentage to compensate for a failed safety or correctness requirement.

## 19. Knowledge assessment, mastery verification and handoff

Attempt these questions independently before consulting the answer cues. Use a written explanation or dry run, not just a yes/no response. Then implement one new example for any answer you cannot defend.

1. What is the difference between a full-file read and sequential iteration?
2. Why can `for line in f` still allocate enormous memory?
3. What does Python buffering solve, and what does it not solve?
4. How do binary and text `read(n)` differ?
5. Why is `read(0) == b''` not evidence of EOF?
6. Distinguish a blank line, EOF and an unterminated final fragment.
7. Why is `readlines(hint)` not a hard record/byte limit?
8. If R=128, why read 129 bytes rather than 128 or an unlimited line?
9. If B=10 and S=10, how many bytes must the next probe request?
10. Why is cumulative overflow checked before missing LF?
11. Why can independent UTF-8 decoding of arbitrary byte chunks fail?
12. Why can LF framing be valid for a restricted UTF-8 format but not a universal CSV or binary parser?
13. What makes a record-level rejection recoverable in D8? When is a failure fatal?
14. Derive the three reconciliation equations and maximum total latency.
15. What happens if you keep every rejected record or every unique identifier in a dictionary?
16. What is the difference between borrowed and owned streams?
17. Why is `xb` safer than `wb` for a new report, and what guarantee does it not supply?
18. Explain the difference between application bytes delivered, requested buffer size and process RSS.
19. How would you demonstrate cleanup on an injected read failure without causing real disk damage?
20. Why must byte limits, record limits, output limits, deadlines and concurrency limits be considered separately?

### Answer cues (review only after attempting)

1. Whole-file materialization versus progressive consumption and state reduction. 2. A physical line may itself be unbounded or downstream state may accumulate. 3. Reduces I/O overhead; does not cap an arbitrary return value or eliminate caching. 4. Bytes versus Unicode code points. 5. Zero requested units always allow an empty result. 6. LF-only frame, empty positive-size read, nonempty final bytes without LF. 7. List of whole lines may cross the hint. 8. Sentinel proves overflow at R+1 without reading the rest. 9. One byte. 10. The read may have stopped due to cumulative limit, not true truncation. 11. A code point's bytes may span chunks. 12. LF cannot occur inside a valid UTF-8 multibyte sequence; the application grammar must also define LF as frame delimiter. 13. Known frame and invalid encoding/shape can be counted; untrustworthy framing or a budget violation stops processing. 14. `records=accepted+rejected`, `accepted=ok+err`, `rejected=invalid_utf8+invalid_record`; 9,999 × 1,000 = 9,999,000. 15. State grows with input/key cardinality. 16. Borrower uses handle without closing; owner closes it. 17. Refuses existing target; does not ensure atomic complete publication or crash durability. 18. API result length, configured I/O buffer and total resident process memory are distinct. 19. Use a controlled double raising OSError and inspect `closed` after the owned context exits. 20. Each bounds a different resource or failure mode; bytes alone cannot bound time or concurrent requests.

### Provisional lesson mastery gate

- [ ] Predict and reproduce D1–D8, explain unexpected differences and run each in a scratch workspace.
- [ ] Execute T1 in both normal and optimized modes; all required tests pass, no unexplained skips.
- [ ] Complete G1–G3 and independent I1–I3 with observed evidence and your own implementation.
- [ ] Implement mini-project and verify P1–P12 plus holdout; all safety/contract checks pass.
- [ ] Explain LF framing, strict UTF-8, the byte sentinel, exact cap, rejection accounting, and file ownership without AI.
- [ ] Explain O(N) under stated assumptions and the role of Q, R and accumulator cardinality; do not claim measured constant RSS.
- [ ] Detect at least one deliberate bug independently; restore and rerun all required checks.
- [ ] Answer at least 16/20 questions correctly, including all questions on limits, failure policy and ownership (8–10, 13–18, 20); remediate any failures regardless of score.
- [ ] Record environment, commands, synthetic inputs, expected/actual results, safety evidence and untested conditions.

These are provisional instructional criteria, not a replacement for the approved module/stage completion gates. If a prerequisite or critical requirement fails, isolate the failure, revisit the relevant section, repair and rerun with regression cases. Retest after a day and again after a week with a new small fixture. Distinguish content preparation from actual learning completion. If all critical checks pass, the next scheduled topic is `11-jsonl-and-incremental-record-processing.md` in the same subcategory. Do not move forward until you can explain how one complete bounded record differs from an arbitrary chunk.
