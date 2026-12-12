# Module 15 Project — Unicode and Binary Record Parser

> Project specification and guided laboratory. This is not a completed learner project, a production parser, or proof of engineering mastery.

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C02-Practical Python and Data Processing/`  
**Module:** `15-Bytes-Binary-Data-and-Advanced-Text-Processing/`  
**Directory:** `Projects/`  
**Scheduled position:** Category 69/88; module 11/16.  
**Target:** CPython 3.13, standard library only.  
**Suggested project effort:** 7–11 hours, including independent development and review; part of the module's 22–34-hour estimated study workload, not an additional mandatory time quota.

## 1. Purpose and learning outcomes

Build a local, format-aware intake component for small synthetic multilingual records. Imagine a data engineering service receiving bytes from a telemetry exporter. The bytes are not yet text, a record boundary is not necessarily a read boundary, and the declared length is not necessarily honest. A correct component must understand the format before interpreting text, reject malformed input without publishing a misleading partial result, and preserve the original representation alongside a deliberately normalized field.

This project combines the ten technical lessons in Module 15. It is deliberately smaller than a network server, archive extraction service, model-file reader or production ingestion platform. The design decisions you practice here transfer to those systems, but the toy format is not an industry-standard interchange format.

By completion, independently demonstrate that you can:

1. Describe the on-wire representation, calculate field sizes and record offsets, and derive known-answer bytes without the parser.
2. Validate magic, declared lengths, stream boundaries and resource budgets before consuming a payload.
3. Reconstruct valid UTF-8 across arbitrary short reads and reject invalid or unfinished code points at each frame boundary.
4. Preserve raw bytes and original text while applying NFC only to the designated text field; explain the difference between equality of bytes, text and normalized text.
5. Extend a single-frame parser to bounded multiple-frame input without borrowing bytes from another record to finish a character.
6. Integrate one controlled gzip member under compressed-input and expanded-output limits, rejecting trailing or incomplete streams before publication.
7. Compare buffered reads with read-only memory mapping on a stable local fixture, explaining trade-offs rather than promising performance gains.
8. Write meaningful tests, diagnose defects independently, document resource ownership and demonstrate cleanup on success and failure.

### 1.1 Prerequisite diagnostic

Use these checks before starting. Do not infer mastery from the existence of the earlier Markdown files. Revisit the relevant material until you can answer unaided.

| Required knowledge | Diagnostic | Revision reference |
|---|---|---|
| Numeric representation and byte order | Explain why 258 becomes `01 02` in a 16-bit big-endian field. | Computer Fundamentals; 15.02 |
| File lifecycle and exceptions | Read a binary file in `with`; distinguish an invalid format from an `OSError`. | Module 06, including resource cleanup; Module 07 file processing |
| Structured data and Unicode | Explain why three UTF-8 bytes may decode to two code points. | 07.04/05/10; 15.01/03/09 |
| Standard library file helpers | Generate a fixture in a temporary directory and remove it without modifying other files. | Module 14 |
| Iterators and context managers | Explain consumption and what happens when a context exits on an exception. | Module 12; revisit before iterator/context-composition work |
| Security awareness | Explain why an unknown pickle cannot be treated like JSON or plain bytes, and why compressed size does not bound output. | Module 17 security awareness; 15.06/07/10 |
| Virtual memory | Explain the distinction between virtual mapping length and physical residency. | Computer Fundamentals; 15.08 |

If an advanced prerequisite is missing, complete the basic single-frame milestones using trusted local fixtures, and defer the corresponding extension until ready. Do not try unknown files to learn error handling. All hostile-input scenarios in this project mean small, synthetic negative fixtures.

### 1.2 Lesson integration map

| Topic | Applied here |
|---|---|
| [15.01 — Bytes and buffers](../SC01-Binary-Representation-and-Binary-Formats/01-bytes-bytearray-and-memoryview.md) | Binary reads, bounded mutable header accumulation, optional buffer view and release |
| [15.02 — Struct](../SC01-Binary-Representation-and-Binary-Formats/02-struct-and-binary-file-formats.md) | Explicit `>2sH` framing; Q1 preview, not BR teaching format |
| [15.03 — Unicode](../SC02-Unicode-Regex-and-Text-Utilities/03-unicode-normalization-and-text-pitfalls.md) | Strict text representation and field-specific NFC, original preservation |
| [15.04 — Regex](../SC02-Unicode-Regex-and-Text-Utilities/04-advanced-regular-expressions.md) | Optional bounded fullmatch on a derived synthetic label, not on the binary frame |
| [15.05 — Text utilities](../SC02-Unicode-Regex-and-Text-Utilities/05-difflib-textwrap-and-string-utilities.md) | Optional escaped diagnostic comparison, not semantic validation |
| [15.09 — Stream decoding](../SC02-Unicode-Regex-and-Text-Utilities/09-text-binary-boundaries-and-stream-decoding.md) | Short reads, incremental UTF-8 and finalization at each payload boundary |
| [15.06 — Serialization risks](../SC03-Serialization-Encoding-and-Compression-Safety/06-pickle-marshal-and-shelve-risks.md) | No unsafe object deserialization or unknown model artifact loaders |
| [15.07 — Encoding/compression](../SC03-Serialization-Encoding-and-Compression-Safety/07-base64-zlib-gzip-and-stream-compression.md) | Reuse verified single-stream decoder with explicit input/output caps |
| [15.10 — Archive safety](../SC03-Serialization-Encoding-and-Compression-Safety/10-untrusted-archives-and-decompression-resource-limits.md) | Fail closed, no archive extraction, aggregate budgets and deadline limitations |
| [15.08 — Memory mapping](../SC04-Memory-Mapped-and-Large-Binary-Files/08-mmap-and-large-binary-files.md) | Stable read-only comparison; release views and close map before file deletion |

The `BR`, `MR01` and other lesson-local formats remain separate. Do not import their extra version/flag fields into Q1. No third-party packages, external downloads, cloud accounts, databases or large fixtures are necessary.

## 2. Project scope and acceptance contract

### 2.1 Format Q1, version 1

All offsets are zero-based byte offsets from the beginning of the current frame. A half-open range includes its first offset and excludes its end.

| Field | Offset range | Width | Representation | Validation |
|---|---|---:|---|---|
| Magic/version tag | [0, 2) | 2 bytes | ASCII bytes `51 31` (`Q1`) | Must match exactly; tag also identifies the format version |
| Payload length L | [2, 4) | 2 bytes | Unsigned 16-bit big-endian integer | 0 ≤ L ≤ 64 |
| Text payload | [4, 4+L) | L bytes | Strict UTF-8, no implicit BOM removal | Decode exactly L bytes; normalize only the text field after successful decoding |

There is **no separate version byte, checksum, padding, delimiter or terminator**. A future Q2 would require a separately documented schema and reader. An unknown tag is rejected, not guessed. The 16-bit representation could encode 65,535, but this protocol permits only 64. The maximum frame is 4 + 64 = 68 bytes. In a single-frame fixture, the next read after the payload must return EOF. An empty payload is valid (four-byte frame); an empty *file* is invalid. The empty-payload decision is consistent with the earlier Q1 preview and is an explicit project policy.

```text
Offset   0    1    2    3    4 ... 4+L-1
        +----+----+----+----+------------+
        | 51 | 31 | hi | lo | UTF-8 ...  |
        +----+----+----+----+------------+
           Q1      length L    L bytes
```

`struct.Struct('>2sH')` describes the fixed four-byte header. `>` selects big-endian standard widths with no native alignment, `2s` is one two-byte byte-string field and `H` is one unsigned two-byte integer. The tag and length cap are semantic checks beyond what `struct` itself enforces. Never use `@` or native byte ordering for this contract.

### 2.2 Worked known-answer fixture

Input text `e\u0301` contains U+0065 and U+0301. Its UTF-8 representation is `65 cc 81`, i.e. three bytes, two code points. NFC transforms it to U+00E9 (`é`), whose UTF-8 encoding is `c3 a9`, i.e. two bytes, one code point. The **original** header declares three, not two.

| Field | Hex | Interpretation |
|---|---|---|
| Tag | `51 31` | Q1 |
| Length | `00 03` | 3 = 0 × 256 + 3 |
| Payload | `65 cc 81` | decomposed accent |
| Entire frame | `5131000365cc81` | 7 bytes |

Consider a second frame containing the single ASCII letter `B`, represented by `5131000142`. It begins at absolute byte offset 7. Its length field starts at offset 9 and its payload starts at 11. The concatenation ends at offset 12 (exclusive). Its two frame lengths sum to 7 + 5 = 12. Calculate these offsets yourself using a paper table before running code. Never calculate the next frame offset from `len(normalized_text)`.

### 2.3 Text and identity policy

A successful `Record` contains `offset` (absolute frame start relative to the logical input start), `raw` (immutable original payload bytes), `text` (original strictly decoded string) and `normalized` (NFC of `text`). Keep all four. Normalization does not modify the wire payload or length. Retain case, whitespace, punctuation, compatibility distinctions, and legitimate combining characters. For example, `Ａ` (fullwidth A) remains fullwidth in NFC; this project does not use NFKC or casefold as an identity policy. `é` and `e\u0301` are distinct byte representations but compare equal after NFC. Bengali and emoji are not ASCII and must not be rejected merely for being non-ASCII. `len(str)` counts code points, not grapheme clusters or encoded byte length.

Accept all strictly decodable Unicode scalar sequences within the length and normalization limits, including empty text, NUL, newlines and U+FEFF. This is a binary field parser, not a safe display engine. Do not strip BOM, controls, whitespace, or replace invalid sequences. Escape or omit user content in logs and terminal output. A later application may impose tighter field-specific validation, but that is not the Q1 grammar. No language detection, sanitization, spoof protection or uniqueness guarantee is inferred from NFC.

### 2.4 Resource and input contract

The primary input is a finite blocking binary source exposing `read(n)` for positive integers. It returns bytes of length at most n; `b''` means definitive EOF. A short nonempty read is legal. `None`, text, or more than n bytes violates the source contract. A nonblocking socket, a live pipe with no EOF, concurrent mutable file or unbounded remote stream is outside this lab. For paths use only caller-owned immutable regular files in an authorized private temporary/work directory. Do not map untrusted mutable files or accept arbitrary paths from records. The parser borrows the stream and never closes it. The caller closes it even if parsing fails.

| Limit | Value | Rationale |
|---|---:|---|
| Header | 4 bytes | Fixed wire layout |
| Payload | 64 bytes/frame | Roadmap requirement, checked before payload reads |
| Read chunk | 1–16 bytes, default 4 | Observe split code points; header request is at most 4 |
| NFC encoded output | 256 bytes/frame | Educational output cap, check before returning a record; not a promise about transient allocation |
| Multi-frame input | 8 records and 544 bytes total | 8 × 68; count headers as well as payloads |
| Multi-frame NFC total | 2,048 bytes | 8 × 256; count actual normalized UTF-8 byte lengths |
| Compression exercise | 128 compressed bytes; 68 expanded bytes | One gzip member containing exactly one Q1 frame |
| Mapping comparison | 68 bytes, nonempty stable fixture | Optional comparison path only, never a production parser requirement |

The additional limits are teaching decisions, not new universal Q1 wire fields. On reaching a maximum, read at most one extra byte to distinguish exact EOF from overflow, and do not publish the result if extra input exists. Count that probe as an observation; accepted bytes never include the probe. The multi-frame cap cannot be bypassed with empty frames. Normalize only bounded payloads, check the output limit before return, and account for transient decoder, string, tuple and interpreter overhead. Storing up to eight records is intentional bounded staging, not constant-space parsing for arbitrarily many records. No claim of a hard native-memory quota or hard wall-clock timeout follows from these limits.

### 2.5 Functional and non-functional requirements

| ID | Requirement | Verification |
|---|---|---|
| F01 | Parse one valid Q1 frame and no trailing bytes. | Known-answer fixture; malformed and trailing tests |
| F02 | Reject wrong magic, excessive length, short header/payload before publication. | Recording reader; truncation matrix |
| F03 | Decode UTF-8 incrementally, with a fresh decoder and final flush per record. | Split and truncated sequence tests |
| F04 | Preserve original bytes/text; NFC only on designated field. | Composed/decomposed, compatibility and multilingual cases |
| F05 | Independently implement multi-frame parsing with exact offsets, record and aggregate caps. | Independent two-frame and eight-frame fixtures; ninth frame rejected |
| F06 | Independently integrate bounded single-member gzip admission and strict Q1 parsing. | Valid, truncated, trailing, over-budget and invalid-payload fixtures |
| F07 | Release resources on normal and exceptional paths. | Observe closed stream/stage/map in controlled tests; no orphaned output |
| F08 | Compare buffered access and read-only mmap for a trusted stable fixture where supported. | Equal record output; explain unsupported platform or mapping failure |
| N01 | No untrusted object reconstruction, archive extraction, automatic format detection or network I/O. | Review imports, entry points and trust policy |
| N02 | All public validation uses explicit exceptions, not `assert`. | Run tests normally and with `-O` |
| N03 | Deterministic input fixtures, output and rejection categories. | Re-run from clean working directory; independently compute byte values |
| N04 | Fail closed and publish only after whole input is accepted. | Valid prefix + invalid tail, late gzip checksum failure, simulated read failure |
| N05 | Error messages expose safe category and absolute frame offset, not arbitrary payloads. | Inspect failures and log policy |
| N06 | Document limits, ownership, assumptions, known limitations and independently defend code. | Evidence packet and teach-back |

### 2.6 Error and output policy

Use `RecordError`, a `ValueError` subclass with `code` and `offset`, for invalid source data. Suggested categories are `empty_input`, `short_header`, `bad_magic`, `length_limit`, `short_payload`, `invalid_utf8`, `normalized_limit`, `trailing_data`, `record_limit`, `input_limit`, `output_limit`, `source_contract`. A bad configuration (e.g. `chunk_size=True` or 0) raises `ValueError` before reading. Propagate operational `OSError` rather than pretending it is malformed data. For gzip reuse the earlier `StreamError` contract and document translation at the project boundary; do not catch every exception and call it success. The offset in a format error is the *frame start*, not necessarily the exact corrupt byte. `UnicodeDecodeError.start` is relative to that decoder call's combined input, not necessarily an absolute file offset. Do not log the original exception's raw data by default; debugging synthetic data locally may use an exception chain.

A syntax error prevents Python from compiling the source; an I/O failure is a runtime exception; using a normalized byte length to advance the wire offset is a logic error that can run without immediately raising. During debugging inspect the exception type, last line and relevant user-code frame, then reproduce with a minimal synthetic input. Preserve the test that found the problem. A caller may print a safe acceptance summary only after success. On any rejection the result is absent, not a truncated list of accepted prefixes. A successful record is not proof of authorization, authenticity or correctness of business meaning.

## 3. Development environment and proposed workspace

Create your implementation in a separate learner-owned working directory, **not** by changing the canonical course tree. The following files are proposals for your own project repository, not supplied artifacts. This Markdown contains the guided reference and tests; copy them manually into the suggested scratch names to run. The independent modules are to be created by you.

```text
q1-parser-lab/
├── q1_single.py              # guided reference; retype and explain
├── q1_multi.py               # independent implementation
├── q1_compressed.py          # independent integration
├── bounded_stream.py         # reuse topic 07 verified_stream
├── test_q1_single.py         # guided tests; preserve originals
├── test_q1_multi.py          # independent tests
├── test_q1_compressed.py     # independent tests
├── mapping_compare.py       # comparison lab
└── evidence.md               # learner-owned observations and decisions
```

Use `python --version` and `python -c "import unicodedata,zlib; print(unicodedata.unidata_version,zlib.ZLIB_RUNTIME_VERSION)"` to record the actual interpreter and Unicode/compression versions. Select the appropriate Python command for your system. Python 3.13 is the curriculum baseline; use a maintained security-patched environment for work outside this lab. Run `python -m unittest discover -v` and `python -O -m unittest discover -v` from the scratch directory. No `pip install` is required. On systems without `mmap`, record that limitation and complete the buffered baseline. Do not create fake test outputs to fill missing evidence.

## 4. Architecture and implementation plan

```text
Caller owns binary source
        |
        v
bounded header read --> validate tag and length before reading body
        |
        v
exact-length payload read --> strict incremental UTF-8 (frame-local state)
        |
        v
final=True at payload boundary --> preserve original + NFC designated field
        |
        v
check output and record budgets --> private bounded staging
        |
        v
whole-input EOF / verified compressed member --> return accepted result

Any invalid condition --> raise safe error --> caller/stage context cleanup
```

Distinguish the reader, decoder, normalizer, framing/orchestration and admission layers. The compression adapter unwraps bytes **before** the Q1 parser; never treat compressed bytes as Unicode or redefine the frame. The mapping exercise is an alternative source for controlled stable bytes; it is not a prerequisite for the parser. No automatic fallback from a malformed gzip member to plain Q1, pickle, or another format. No publication inside a record loop.

| Milestone | Activity | Completion evidence |
|---|---|---|
| M0 | Diagnose prerequisites and prepare workspace | Version output, paper offset table |
| M1 | Derive fixtures and implement/retype guided single-frame parser | Known-answer stdout, tests, short-read traces |
| M2 | Independently implement multi-frame parser | Acceptance matrix, count/byte guards, no partial output |
| M3 | Independently integrate compression adapter | Verified stage lifecycle, malformed and overflow rejection |
| M4 | Read-only comparison lab and optional diagnostic label | Equal output, ownership trace, limitations |
| M5 | Independent review, mutation and teach-back | Evidence packet, unchanged tests, explicit remaining gaps |

### 4.1 Worked buffer inspection (guided)

Use an independent byte representation rather than constructing every fixture with the same format string used by the parser. This example demonstrates a `bytearray` for a small header and a `memoryview` for inspection. Releasing the view before resizing or discarding the exporter is important; the `bytes` snapshot deliberately copies.

```python
import struct

raw = bytes.fromhex('5131000365cc81')
header = bytearray(raw[:4])
with memoryview(header) as view:
    magic, length = struct.unpack('>2sH', view)
    snapshot = bytes(view)
header.append(0)  # Safe after the view is released.
print(magic, length, len(snapshot), len(raw))
print(raw[4:].hex(), raw[4:].decode('utf-8').encode('unicode_escape'))
```

Expected output:

```text
b'Q1' 3 4 7
65cc81 b'e\\u0301'
```

No need to use `memoryview` everywhere. A copy of at most 64 bytes is a reasonable, simple ownership choice. A live view on a mutable exporter is not a stable immutable snapshot.

## 5. Guided implementation — exactly one frame

### 5.1 Read before decode, but never beyond the frame

The helper requests only the remaining header/payload count. It tolerates short reads but rejects invalid source return types. Its caller validates the length first. The decoder holds only partial UTF-8 state, not the whole file. The reference retains raw bytes because preserving the input is an explicit requirement. Each record gets a separate incremental decoder; finalization must occur even for an empty payload. No `assert` guards application data. `decode()` can raise immediately on invalid bytes or on the final call for a pending sequence.

Save the following as `q1_single.py`. The reference deliberately omits multi-frame orchestration and compressed intake so you have meaningful independent work. You may reuse `read_frame` after understanding its contract: it consumes exactly one frame or raises; **it does not verify whole-source EOF**. Call `parse_single` for the single-fixture public entry point.

```python
import codecs
import io
import struct
import unicodedata
from dataclasses import dataclass

HEADER = struct.Struct('>2sH')
MAX_PAYLOAD = 64
MAX_NORMALIZED = 256


class RecordError(ValueError):
    def __init__(self, code, offset):
        self.code = code
        self.offset = offset
        super().__init__(f'{code} at frame offset {offset}')


@dataclass(frozen=True)
class Record:
    offset: int
    raw: bytes
    text: str
    normalized: str


def check_chunk(chunk_size):
    if type(chunk_size) is not int or not 1 <= chunk_size <= 16:
        raise ValueError('chunk_size must be an int in [1, 16]')


def read_piece(source, n, offset):
    # Internal precondition: n is a small positive integer.
    chunk = source.read(n)
    if type(chunk) is not bytes or len(chunk) > n:
        raise RecordError('source_contract', offset)
    return chunk


def read_header(source, offset, *, allow_eof=False):
    buf = bytearray()
    while len(buf) < HEADER.size:
        piece = read_piece(source, HEADER.size - len(buf), offset)
        if not piece:
            if not buf and allow_eof:
                return None
            code = 'empty_input' if not buf else 'short_header'
            raise RecordError(code, offset)
        buf.extend(piece)
    return bytes(buf)


def read_frame(source, offset=0, *, chunk_size=4, allow_eof=False):
    check_chunk(chunk_size)
    if type(offset) is not int or offset < 0:
        raise ValueError('offset must be a nonnegative int')
    header = read_header(source, offset, allow_eof=allow_eof)
    if header is None:
        return None
    magic, length = HEADER.unpack(header)
    if magic != b'Q1':
        raise RecordError('bad_magic', offset)
    if length > MAX_PAYLOAD:
        raise RecordError('length_limit', offset)

    decoder = codecs.getincrementaldecoder('utf-8')(errors='strict')
    payload = bytearray()
    pieces = []
    try:
        while len(payload) < length:
            request = min(chunk_size, length - len(payload))
            chunk = read_piece(source, request, offset)
            if not chunk:
                raise RecordError('short_payload', offset)
            payload.extend(chunk)
            pieces.append(decoder.decode(chunk, final=False))
        pieces.append(decoder.decode(b'', final=True))
    except UnicodeDecodeError as exc:
        raise RecordError('invalid_utf8', offset) from exc

    text = ''.join(pieces)
    normalized = unicodedata.normalize('NFC', text)
    if len(normalized.encode('utf-8')) > MAX_NORMALIZED:
        raise RecordError('normalized_limit', offset)
    return Record(offset, bytes(payload), text, normalized)


def parse_single(source, *, chunk_size=4):
    record = read_frame(source, chunk_size=chunk_size)
    if read_piece(source, 1, 0):
        raise RecordError('trailing_data', 0)
    return record


if __name__ == '__main__':
    fixture = bytes.fromhex('5131000365cc81')
    with io.BytesIO(fixture) as stream:
        record = parse_single(stream, chunk_size=1)
        print(record.offset, record.raw.hex())
        print(len(record.raw), len(record.text), len(record.normalized))
        print(record.normalized.encode('utf-8').hex())
        print('caller owns source:', not stream.closed)
    print('closed:', stream.closed)
```

Expected output:

```text
0 65cc81
3 2 1
c3a9
caller owns source: True
closed: True
```

### 5.2 Trace one-byte reads

| Action | Input/condition | Decoder result | Invariant |
|---|---|---|---|
| Header | `51 31 00 03` | Not passed to decoder | Valid tag; declared 3 ≤ 64 |
| First payload read | `65` | `e` | 1 of 3 consumed |
| Second | `cc` | Empty string; pending byte | 2 of 3 consumed |
| Third | `81` | U+0301 | 3 of 3 consumed |
| Final flush | `b''`, `final=True` | Empty string | No pending incomplete sequence |
| Normalize | `e\u0301` | `é` | Original unchanged |
| EOF probe | `b''` | Not passed to decoder | Exact single-frame acceptance |

For the declared-one-byte payload `c3`, the first decode produces no complete character. At the frame boundary, finalization raises. Even if the next frame contains an `a9` byte, its bytes cannot complete this frame. If the source ends *before* the declared number of payload bytes, the read layer reports `short_payload` unless an invalid UTF-8 sequence was already detected. First detected violation wins; tests for deterministic categories isolate one defect at a time.

### 5.3 Make a controlled variation

Before consulting the tests, change the known fixture to `51310002c3a9`, predict the result, and demonstrate that the normalized text is equal but the original payload and text are distinct. Then test the empty frame `51310000`, one-byte truncation, invalid tag, and oversize declaration `51310041`. Explain why no payload read is needed for an oversize header. Do not modify the guided parser merely to force an expected output.

## 6. Guided verification suite

Save as `test_q1_single.py`. The fixture helper uses `int.to_bytes`, independently of the parser's `struct` layout. Small negative cases contain only controlled bytes. A recording stream checks behavior, not merely return values. Do not weaken these tests when creating the independent implementation.

```python
import io
import unittest
from q1_single import RecordError, parse_single, read_frame


def fixture(payload):
    return b'Q1' + len(payload).to_bytes(2, 'big') + payload


class ShortReader(io.BytesIO):
    def read(self, n):
        return super().read(min(n, 1))


class RecordingReader(io.BytesIO):
    def __init__(self, value):
        super().__init__(value)
        self.requests = []

    def read(self, n):
        self.requests.append(n)
        return super().read(n)


class SingleTests(unittest.TestCase):
    def reject(self, blob, code):
        with io.BytesIO(blob) as source:
            with self.assertRaises(RecordError) as cm:
                parse_single(source, chunk_size=1)
            self.assertEqual(cm.exception.code, code)
            self.assertEqual(cm.exception.offset, 0)
            self.assertFalse(source.closed)
        self.assertTrue(source.closed)

    def test_known_answer(self):
        with io.BytesIO(bytes.fromhex('5131000365cc81')) as source:
            r = parse_single(source)
        self.assertEqual((r.offset, r.raw, r.text, r.normalized),
                         (0, b'e\xcc\x81', 'e\u0301', '\u00e9'))

    def test_empty_payload_not_empty_file(self):
        with io.BytesIO(bytes.fromhex('51310000')) as source:
            self.assertEqual(parse_single(source).normalized, '')
        self.reject(b'', 'empty_input')

    def test_short_reads_and_multilingual(self):
        text = 'A\u00e9\u09ac\U0001f642'
        with ShortReader(fixture(text.encode('utf-8'))) as source:
            r = parse_single(source, chunk_size=16)
        self.assertEqual(r.text, text)
        self.assertEqual(r.normalized, text)

    def test_preserve_distinctions(self):
        text = '\uff21\x00\ufeff\n '
        with io.BytesIO(fixture(text.encode('utf-8'))) as source:
            r = parse_single(source)
        self.assertEqual(r.normalized, text)
        self.assertEqual(r.raw, text.encode('utf-8'))

    def test_maximum_payload(self):
        with io.BytesIO(fixture(b'A' * 64)) as source:
            self.assertEqual(parse_single(source).raw, b'A' * 64)

    def test_oversize_before_payload_read(self):
        with RecordingReader(b'Q1\x00\x41' + b'A') as source:
            with self.assertRaises(RecordError) as cm:
                parse_single(source)
            self.assertEqual(cm.exception.code, 'length_limit')
            self.assertEqual(source.tell(), 4)
            self.assertEqual(source.requests, [4])

    def test_magic(self):
        self.reject(b'Q2\x00\x01A', 'bad_magic')

    def test_truncated_header_and_payload(self):
        sample = bytes.fromhex('51310003414243')
        for n in range(1, len(sample)):
            with self.subTest(n=n):
                self.reject(sample[:n], 'short_header' if n < 4
                            else 'short_payload')

    def test_malformed_utf8(self):
        for raw in (b'\xff', b'\xc0\xaf', b'\xed\xa0\x80',
                    b'\xf4\x90\x80\x80'):
            with self.subTest(raw=raw.hex()):
                self.reject(fixture(raw), 'invalid_utf8')

    def test_finalization_and_boundary(self):
        self.reject(fixture(b'\xc3'), 'invalid_utf8')
        with io.BytesIO(fixture(b'\xc3') + fixture(b'\xa9')) as source:
            with self.assertRaises(RecordError) as cm:
                read_frame(source, offset=0, chunk_size=1)
            self.assertEqual(cm.exception.code, 'invalid_utf8')
            self.assertEqual(source.tell(), 5)

    def test_trailing_bytes(self):
        self.reject(fixture(b'A') + b'X', 'trailing_data')
        self.reject(fixture(b'A') + fixture(b'B'), 'trailing_data')

    def test_configuration_and_source_contract(self):
        with RecordingReader(fixture(b'A')) as source:
            for size in (True, 0, 17, 1.5):
                with self.subTest(size=size), self.assertRaises(ValueError):
                    parse_single(source, chunk_size=size)
            self.assertEqual(source.requests, [])
        for value in (None, 'Q1', b'A' * 5):
            class BadReader:
                def read(self, n):
                    return value
            with self.assertRaises(RecordError) as cm:
                parse_single(BadReader())
            self.assertEqual(cm.exception.code, 'source_contract')

    def test_operational_failure_and_cleanup(self):
        class FailingReader(io.BytesIO):
            def read(self, n):
                if self.tell() >= 4:
                    raise OSError('simulated read failure')
                return super().read(n)
        source = FailingReader(fixture(b'A'))
        with self.assertRaises(OSError):
            with source:
                parse_single(source)
        self.assertTrue(source.closed)

    def test_frame_helper_clean_eof(self):
        with io.BytesIO(b'') as source:
            self.assertIsNone(read_frame(source, 12, allow_eof=True))
        with io.BytesIO(b'Q') as source:
            with self.assertRaises(RecordError) as cm:
                read_frame(source, 12, allow_eof=True)
            self.assertEqual((cm.exception.code, cm.exception.offset),
                             ('short_header', 12))


if __name__ == '__main__':
    unittest.main()
```

Expected verification: 14 test methods, no failures or errors, in both normal and optimized execution. Subtests are separate cases inside methods; do not report subtests as methods. Actual timing and traceback line numbers vary by environment. Record actual execution in `evidence.md` rather than treating this expected result as your own run.

## 7. Independent milestone M2 — Multiple framed records

Do not request a complete solution from an AI tool before your first attempt. Implement `parse_many(source, *, chunk_size=4) -> tuple[Record, ...]` in `q1_multi.py`. The source is initially positioned at the beginning of the logical input; offsets are relative to this point. Borrow the source and do not close it. Require at least one record; an empty source is rejected. A tuple is returned only after the entire input has been accepted. For the exercise, the return tuple serves as the publication boundary; if a later consumer persists records, that consumer must separately implement transactional publication.

You may reuse `read_frame` and `read_piece`, but must write orchestration yourself. Use a bounded private list, frame offset, accepted count, wire-byte count and normalized-byte count. Validate the configuration before reading. At fewer than eight accepted frames, a clean EOF ends the batch; a partial header at EOF is an error. Once eight frames have been parsed, probe at most one byte to distinguish EOF from a ninth record or trailing garbage; any extra byte is `record_limit` at the next frame start. This explicit precedence is a project decision. The record count and 68-byte maximum frame size together mathematically bound accepted wire input to 544 bytes. The aggregate NFC limit follows from the per-record cap, but keep the aggregate accounting visible and verify it. If you later lower the aggregate budget, enforce the remaining budget before reading the next payload, not merely after parsing it. Do not add arbitrary custom budget knobs for this required baseline.

To advance the offset, add `HEADER.size + len(record.raw)`, not the length of `record.text` or `record.normalized`. An `allow_eof=True` result of `None` is allowed only at a clean boundary, and cannot be mistaken for a valid empty-payload record. Each call to `read_frame` creates its own decoder. A malformed second record makes the *whole* batch fail, even after the first record has been staged. Returning from inside the loop or yielding individual records publicly violates this contract.

### 7.1 Independent test matrix

Build `test_q1_multi.py` independently before coding orchestration. Use `int.to_bytes` or literal hex, not a round trip alone. These are mandatory fixture oracles, not a provided implementation.

| Case | Wire data or construction | Expected |
|---|---|---|
| M2-01 | `5131000365cc815131000142` | Two records, offsets `(0, 7)`, normalized `('é', 'B')`, total wire 12, total normalized UTF-8 bytes 3 |
| M2-02 | `5131000051310000` | Two valid empty records, offsets `(0, 4)`, wire 8 |
| M2-03 | Eight frames each containing 64 ASCII `A` bytes | Eight records at 0, 68, 136, 204, 272, 340, 408, 476; exactly 544 wire bytes, 512 normalized bytes |
| M2-04 | Nine empty frames | `record_limit` at offset 32; only one extra byte read after first eight |
| M2-05 | Eight 68-byte frames + one extra byte | `record_limit` at offset 544; at most 545 total observed bytes |
| M2-06 | `513100014151` | `short_header` at offset 5; no accepted result |
| M2-07 | `513100014151310041` | `length_limit` at offset 5; no payload reads for second frame |
| M2-08 | `51310001c351310001a9` | `invalid_utf8` at offset 0; no byte of second frame consumed |
| M2-09 | `513100014151310002c3` | `short_payload` at offset 5; no accepted result |
| M2-10 | Empty input | `empty_input` at offset 0 |
| M2-11 | Valid first frame + wrong-magic second frame | `bad_magic` at second frame start; no partial tuple |
| M2-12 | Valid first frame followed by injected `OSError` | Operational failure propagates; source closed by caller context; no output |
| M2-13 | Every allowed chunk size (1–16), plus legal one-byte short reads | Same records and offsets for M2-01 |
| M2-14 | Invalid chunk size, including `True` | `ValueError` before reading |

Compute total wire bytes from each record's raw bytes and header width. For M2-03, the payloads total 512 bytes and headers total 32; for M2-04, the eighth empty frame ends at 32. Verify the read-call trace rather than only the exception class. Record all actual outcomes; write at least two additional tests that are not listed here. An example is a valid frame with U+0344, whose NFC representation contains two code points instead of one. Verify that the next frame offset still comes from the original payload length.

### 7.2 Debugging exercise

Temporarily introduce a bug in a scratch copy of *your* implementation: advance the offset using normalized UTF-8 length instead of raw payload length. Predict the failure in M2-01 before executing. Restore your original code, rerun unchanged tests, and record the failure and repair. Independently explain why a generator that yields each record before knowing whether the tail is valid does not satisfy this project's all-or-nothing contract.

## 8. Independent milestone M3 — Bounded compressed intake

Compression is a separate envelope, never part of the Q1 header. Use one self-generated gzip member wrapping exactly one Q1 frame. Do not extract archives or attempt to process unknown compressed files. Reuse `verified_stream` from the [compression lesson](../SC03-Serialization-Encoding-and-Compression-Safety/07-base64-zlib-gzip-and-stream-compression.md): copy the guided module to `bounded_stream.py` in your scratch workspace. It uses `zlib.decompressobj`, limits output per call, tracks `unconsumed_tail`, checks `eof` and rejects `unused_data`/later trailing bytes. It stages output in a temporary file and yields only after the compressed member is fully verified. Read the implementation and explain these conditions before reuse.

Implement `parse_gzip_single(source, *, chunk_size=4) -> Record` in `q1_compressed.py`, independently. Explicitly select the gzip wrapper with `max_input=128`, `max_output=68`; use small bounded compressed read chunks (e.g. seven bytes). Validate parser chunk configuration before consuming the source. Consume the yielded stage with `parse_single` *inside* the verified context; the stage is owned by the context manager and must not escape. The original compressed source is caller-owned. A stage is not a public output until both gzip verification and Q1 validation succeed. A valid gzip member can still contain invalid Q1 or invalid UTF-8. Never invoke `gzip.decompress` on arbitrary input and only inspect its output size afterward, because that already materializes the expanded content. Do not replace the bounded implementation with unbounded `decompress` or `flush`.

Document compressed failure categories (`input limit`, `output limit`, `invalid compressed stream`, `truncated stream`, `trailing data`) from `StreamError` distinctly from `RecordError`. For this project the two exception types may propagate unchanged; a caller may report the safe category without raw bytes. Do not reinterpret a checksum as proof of provenance. Compression reduces repetitive data but may enlarge tiny or incompressible inputs; compression and encoding are not encryption or authentication. Never load pickled, marshalled or shelved objects from external sources. No archive member paths, symlinks, recursive expansion, Base64 auto-detection or unknown model artifacts are part of the project.

### 8.1 Controlled fixture generation (guided, not the adapter solution)

```python
import gzip

q1 = bytes.fromhex('5131000365cc81')
blob = gzip.compress(q1, mtime=0)
print(len(q1), blob[:2].hex())
print(gzip.decompress(blob) == q1)  # Only this tiny self-generated fixture.
print(len(blob) <= 128)
```

Expected output:

```text
7 1f8b
True
True
```

The complete compressed byte sequence is not an independent portable oracle: compression library versions and headers can vary. Use a known raw frame and a known gzip header signature as checks. `mtime=0` removes timestamp variability, but does not guarantee identical bytes across every implementation. The fixture-only `gzip.decompress` above is not the intake algorithm.

### 8.2 Compression acceptance matrix

All rows are intentionally small. Generate gzip fixtures from known payloads with `mtime=0` and check limits as stated. Do not run large expansion or stress tests.

| Case | Construction | Expected |
|---|---|---|
| C01 | `gzip.compress(bytes.fromhex('5131000365cc81'), mtime=0)` | Same record as known answer; stage closed after return |
| C02 | Gzip of empty Q1 frame `51310000` | Valid empty text |
| C03 | Gzip of one 68-byte frame with 64 `A` payload bytes | Accept at exact expanded limit, after EOF/checksum verification |
| C04 | Gzip of 69 `A` bytes | `StreamError` output limit; no Q1 parser invocation |
| C05 | C01 minus last byte | `StreamError` truncated or invalid compressed stream; no Q1 parser invocation |
| C06 | C01 with one trailing byte; repeat with two C01 members concatenated | `StreamError` trailing data; no Q1 parser invocation |
| C07 | C01 with one byte of the CRC trailer changed in memory (byte at index -8 XOR 1) | `StreamError` invalid compressed stream; no Q1 parser invocation |
| C08 | Gzip of `51310001c3` | `RecordError` invalid_utf8; verified stage closes after parser failure |
| C09 | Gzip of `51310001415131000142` | `RecordError` trailing_data; one-frame adapter rejects two frames |
| C10 | Gzip of `51310041` | `RecordError` length_limit; no payload read |
| C11 | Gzip member with long optional filename and permitted seven-byte raw fixture (procedure below) | Input limit rejection at configured 128-byte budget |
| C12 | Inject a read exception into compressed source, after at least one nonempty read | `OSError` propagates; no output; caller and staging contexts cleaned |

For C11, use an in-memory `io.BytesIO()` as the destination and `gzip.GzipFile(filename="a" * 110, mode="wb", fileobj=destination, mtime=0)` as the writer. Write the seven-byte known-answer frame, close the gzip writer, and inspect `destination.getvalue()` before closing the destination. This creates a long optional header filename, not a physical file with that name. Confirm that the resulting member is greater than 128 bytes but below 256; verify an input-limit rejection without changing the adapter. Do not assume that every malformed input of that size fails for the same reason: an earlier format error may win. Inspect the exception category rather than treating any error as equivalent.

For cleanup evidence, observe real temporary-file objects using a narrowly scoped test spy around the earlier module's `TemporaryFile` factory that delegates to the real factory and retains a reference for inspection. Assert that objects are closed after C01, C04, C07, C08 and C12. Do not mock away decompression or validation. You may also use a wrapper that observes the real context manager entry/exit. Explain why the caller owns the compressed input. Test that the public adapter does not return a stage or expose a partial record. If a cleanup failure occurs, report it; do not silently claim success. OS crash recovery and hard resource quotas are beyond this exercise.

## 9. Milestone M4 — Read-only mapping comparison

Create a nonempty immutable fixture in a temporary directory; finish writing and close the writer before reading. Use the ordinary buffered parser as baseline. Compare a read-only mapping of the same fixture if `mmap` is supported. This is not a performance benchmark and is not an external-file intake path. Mapping length zero maps the whole nonempty file under the demonstrated API; a zero-length file can fail on some platforms, so the comparison rejects it beforehand. A stable-file contract is essential: another process truncating a mapping can cause a fatal fault on some OSes. Do not try to reproduce that hazard. A file size check is not a lock; it cannot prevent races. Only map the controlled fixture under exclusive ownership.

```python
import mmap
from pathlib import Path
from tempfile import TemporaryDirectory
from q1_single import parse_single

with TemporaryDirectory() as directory:
    path = Path(directory) / 'known.q1'
    fixture = bytes.fromhex('5131000365cc81')
    path.write_bytes(fixture)
    if not 0 < path.stat().st_size <= 68:
        raise ValueError('mapping comparison size policy')
    with path.open('rb') as source:
        buffered = parse_single(source, chunk_size=1)
    with path.open('rb') as source:
        with mmap.mmap(source.fileno(), 0, access=mmap.ACCESS_READ) as mapped:
            mapped_record = parse_single(mapped, chunk_size=1)
        print('mapping closed:', mapped.closed)
    print('same result:', buffered == mapped_record)
    print('source closed:', source.closed)
print('fixture removed:', not path.exists())
```

Expected output on a platform supporting this mapping:

```text
mapping closed: True
same result: True
source closed: True
fixture removed: True
```

A successful `mmap` does not guarantee faster access, lower RSS or zero-copy decoding. This parser still copies bounded payload bytes and creates strings. A mapping consumes virtual address space and may fault pages into resident memory. For sequential small inputs, buffered I/O is simpler; for repeated random-access reads of immutable large snapshots, mapping may warrant measurement. Variable-length Q1 records do not provide fixed offsets for arbitrary random access; an index would have to be built and validated separately. Do not change the Q1 format to add such an index. If mapping fails or is unsupported, record the exact limitation; do not pretend a buffered fallback was mapped. If you create a memoryview of a mapping in an independent experiment, release all exported views before closing the mapping. Keep the buffered path the mandatory implementation; the comparison exercise is conditional on platform support.

### 9.1 Optional bounded regex and reporting variation

The Q1 text field has no identifier grammar. Do not introduce a regular expression that rejects multilingual records as a core parser requirement. For an optional downstream *separate* synthetic label field, use `re.fullmatch(r'[A-Z]{2}[0-9]{3}', label)` only after a five-code-point length check and explicit string-type validation. Record the distinction between syntax and business validation. For safe diagnostic comparisons, use escaped `repr` or `ascii` on synthetic text and `difflib` only when bounded. Do not interpret a similarity score as identity, and do not log real sensitive data. This optional variation is not required for Q1 acceptance.

## 10. Integrated test strategy and engineering constraints

### 10.1 Independent evidence beyond round trips

Implement or collect the following reviewer checks. Keep fixture generation and expected results independent from the parser, and distinguish actual observations from predicted outputs. Run the guided tests unchanged before and after your integration. Add regression tests for every discovered defect.

| Category | Required observation |
|---|---|
| Header calculation | `struct.calcsize('>2sH') == 4`; literal known answer agrees with independently calculated byte fields |
| Record bounds | All 65 payload lengths from 0 through 64 accepted for ASCII payload; 65 and 65,535 declarations rejected before payload read |
| Short reads | A short nonempty read is not EOF; request never crosses frame end; full fixture reconstructed |
| Unicode | Test composed/decomposed, Bengali, emoji, combining-mark expansion, NUL and BOM preservation; no replacement characters introduced for invalid input |
| Chunk partitions | For the three-byte decomposed payload, test all four partitions: `[3]`, `[1,2]`, `[2,1]`, `[1,1,1]`; derive independent expected text |
| Truncation | All proper prefixes of a valid nonempty frame rejected, including zero-length source |
| Malformed | Wrong magic, invalid UTF-8 including a terminal partial code point, excessive length, extra bytes |
| Batch semantics | All M2 rows; a late failure returns no partial tuple; exact absolute offsets |
| Compression | All C rows and actual stage cleanup; output-cap rejection occurs before parser or publication |
| Mapping | Equality with buffered baseline; close map and source before fixture deletion; no real concurrency fault |
| Runtime failure | Inject an ordinary read error, observe propagation and caller cleanup; distinguish simulation from real I/O failure |
| Mutation | At least two independent bugs detected by unchanged tests; restore and rerun |

A full Unicode conformance suite is not required for this lab. Test the selected encoding and normalization behavior, not the entire Unicode Standard. A malformed input may violate multiple rules; document first-detected precedence. In tests, assert specific codes and side effects, not just that *some* exception was raised. Assertions in `unittest` methods are appropriate; runtime security checks in application code must remain active under `python -O`.

### 10.2 Complexity and resource reasoning

Let N be total accepted wire bytes, R record count, L a frame payload length, and U the normalized encoded size. For the guided parser, byte reads, accumulation and UTF-8 decoding are proportional to input length for these bounded fixtures. Do not assert universal linear-time normalization for arbitrary Unicode patterns or implementation versions without evidence. There is O(L + U) logical retained content per record, plus decoder and object overhead; a multi-frame staged tuple retains O(N + sum U + R) logical data. These are asymptotic descriptions with representation constants, not exact heap measurements. The actual payload limits keep the input small, and the EOF probe may consume one additional rejected byte. Decoder state and codec native allocations are not precisely accounted for by this calculation. Gzip expansion is bounded separately from input; zlib internal state, temporary file I/O and filesystem overhead remain. Avoid reading a full large compressed input just to inspect its size. A `TemporaryFile` is not an assurance of disk-only memory use or crash durability. No CPU, RSS, open-file, disk, inode, network or wall-clock quota is enforced by the guided reference. For real untrusted ingestion, use a separate admission boundary, OS/worker isolation, hard deadlines and measured budgets, updated dependencies, authorization and transactional publication; design those in the owning later modules.

| Engineering trade-off | Decision here | Alternative for a later system |
|---|---|---|
| Native format vs explicit wire | Portable big-endian standard sizes | Formal schema/version negotiation for external protocols |
| Copy vs view | Immutable copy of a small payload | Measured buffer reuse with explicit ownership/lifetime |
| Reject vs replace malformed UTF-8 | Reject; preserve evidence | Separate recovery pipeline with explicitly lossy policy |
| NFC vs broader normalization | NFC only; raw retained | Field-specific search keys, language-aware policy, collision handling |
| Yield vs all-or-nothing | Bounded private staging | Transactional sink or documented per-record commit for large streams |
| Gzip wrappers | Single verified member | Separate bounded multi-member/archival policy; not implicit here |
| Buffered I/O vs mapping | Buffered default | Stable read-only indexed snapshot and benchmark when justified |

### 10.3 Real-world transfer

- Software/backend engineering: parser boundaries separate transport from business data; stable version tags and explicit errors simplify contract evolution.
- Data engineering: input bytes, decoding and normalization are separate from schema validation, deduplication and lineage. Keep the original field to investigate collisions and data quality.
- DevOps/SRE: report safe rejection categories, byte and record counts, and controlled resource usage without leaking payloads. Later monitor rate limits and failure budgets.
- ML engineering/MLOps: model input readers must verify format and provenance before processing; unknown Python object serialization is not an appropriate external interchange mechanism. A valid model input is not automatically trustworthy.
- Generative AI/Agentic AI: streamed tokens/text may cross byte boundaries; incremental decoding alone is not message or tool-call framing. Treat retrieved strings as data, not instructions. AI infrastructure optimization must measure memory and time instead of assuming mmap or compression is always cheaper.

## 11. Acceptance and delivery checklist

The required deliverable is your own learner repository and evidence packet. No repository, project README, independent module or learner evidence is supplied by this specification. Do not add or rename canonical curriculum files. Submit the proposed implementation files and tests, the wire-format table, a fixture manifest, an error-policy table, and `evidence.md`. The scheduled `Projects/README.md` is a separate curriculum artifact and will be designed later; it is not the learner's completed evidence file.

| Gate | Measurable acceptance | Status initially |
|---|---|---|
| G0 Prerequisites | Diagnostic explanations and version/fixture setup recorded | Pending |
| G1 Single frame | Guided 14 tests pass unchanged; independent fixture and truncation checks pass | Pending learner run |
| G2 Multi-frame | M2-01 to M2-14 and two novel tests pass; no partial results; actual read limits and offsets verified | Pending independent implementation |
| G3 Compression | C01 to C12 verified; size/EOF/checksum/trailing policy; real staging cleanup evidence | Pending independent implementation |
| G4 Mapping | Equal results and cleanup on supported platform; otherwise explicit documented exception and buffered baseline | Pending learner run |
| G5 Engineering review | Normal and optimized runs, two detected mutations, regression restoration, no unsafe loaders, review of limits and ownership | Pending |
| G6 Mastery | No-AI implementation/repair and explanation; unseen fixture assessment passed | Pending |

The project is accepted only when applicable gates pass and evidence is independently reviewed. A generated implementation, passing happy-path demo or AI-written report does not establish learner mastery. If an applicable gate cannot be verified, mark it blocked or pending with reasons rather than converting it to pass. No production claim follows from educational project acceptance.

### 11.1 Evidence packet template

Fill in your actual values. These are fields, not example results.

| Field | Learner entry |
|---|---|
| Date, OS, architecture, Python version | Pending |
| Unicode DB and zlib runtime versions | Pending |
| Source revision or commit ID, code files reviewed | Pending |
| Format version and documented wire layout | Pending |
| Fixture hex, offsets, expected and actual output | Pending |
| Normal/optimized test commands, counts, failures, logs | Pending |
| Read-boundary trace and malformed-input categories | Pending |
| Batch count/aggregate byte evidence | Pending |
| Compressed input/output counts and stage lifecycle | Pending |
| Mapping availability, equality and cleanup | Pending |
| Mutations introduced, unchanged failing test, restored rerun | Pending |
| Known assumptions, blocked requirements, resource limits | Pending |
| AI assistance disclosure and independent work evidence | Pending |
| Reviewer decision and remaining corrective actions | Pending |

Keep synthetic fixtures and test logs in your private working repository. Do not include secrets, production records, private paths, downloaded archives or raw confidential text. Preserve exact byte evidence using hex for the synthetic known-answer cases; use safe categories for errors. Do not manufacture timing, resource usage, test coverage or pass percentages.

## 12. Independent assessment and review

Answer without copying the explanation. Then demonstrate code and run your own tests.

1. Derive `5131000365cc81` by hand and explain why the NFC payload must not retroactively change the length header.
2. What are the differences among EOF, short read, partial header and incomplete UTF-8 at a complete frame boundary?
3. Why does a new incremental decoder belong to each frame rather than the whole stream?
4. A file contains eight maximum-sized frames and an extra byte. Calculate accepted wire length, maximum observed bytes and rejection offset.
5. Explain the error policy when a valid first record precedes a malformed second record. Why is returning a generator of accepted records not equivalent?
6. Explain how the gzip adapter prevents oversized output before Q1 parsing. Why is validating a gzip checksum insufficient for security?
7. Why are `pickle`, `marshal` and `shelve` inappropriate fallbacks for external inputs? Is a matching checksum enough to establish trust?
8. Why can `mmap` still consume physical memory? Why is an immutable, nonempty fixture part of the comparison contract?
9. Explain the distinction between an application-level size budget and an OS-enforced resource quota or deadline.
10. Show a failed test caused by a deliberate bug in your code, restore the implementation and rerun the same test suite.

### 12.1 No-AI mastery exercise

In a fresh scratch file, without AI completion, write a bytes-only function for one Q1 frame that validates exact length and magic and returns the raw payload. Then add strict decoding and NFC. Do not consult the guided code during the attempt. Use paper-derived bytes and explain each branch to a reviewer. Afterward compare with the guided reference, identify at least one difference, and revise only when you can defend the change. Independently change your multi-frame code to report aggregate counts without changing acceptance behavior. Add a test proving no accepted prefix escapes on late failure.

The reviewer should supply at least three unseen small fixtures after you have written your tests: a valid multilingual frame, an invalid/truncated frame, and a multi-frame boundary case with a late failure. The exact held-back fixture bytes are not prescribed here, so do not mistake the public matrices for independent holdout evidence. Derive expected outcomes independently, compare actual outcomes, and require all three to pass before marking mastery. If AI assistance was used later, record prompts or change summaries, inspect every proposed edit, check for removed or weakened tests, run the unchanged tests, and demonstrate an independent modification and repair without AI. Never run a suggested shell command or install a suggested dependency without understanding its effect and authorization.

### 12.2 Review sequence

Review the implementation against F01–F08 and N01–N06, verify all applicable gates and record unresolved issues. Correct failures with focused tests; do not change the Q1 schema to make tests pass. Keep rejected cases small and authorized. Only claim project acceptance after the evidence supports it. Only claim mastery after the independent assessment supports it. These are separate from the curriculum file's own documentation review.

## 13. Scope boundaries and next scheduled file

The project preserves the original Q1 contract and demonstrates a controlled local ingestion workflow. Production deployment, high-volume asynchronous I/O, archive extraction, true adversarial fuzzing, custom Unicode algorithms, schema registries, indexing, hard resource quotas, security isolation, and representative performance profiling belong to later curricula or a separately authorized extension. Do not infer ML artifact security or real-world throughput from a toy parser. The next scheduled canonical artifact is `Projects/README.md` (category 70/88, module 12/16), followed by the module supporting documents. The independent learner implementation remains a separate activity.
