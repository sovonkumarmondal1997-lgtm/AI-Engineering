# 09 — Text-Binary Boundaries and Stream Decoding

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C02-Practical Python and Data Processing/`  
**Module:** `15-Bytes-Binary-Data-and-Advanced-Text-Processing/`  
**Subcategory:** `SC02-Unicode-Regex-and-Text-Utilities/`  
**Scheduled position:** 64/88 in category · 06/16 in module  
**Technical baseline:** Python 3.13, standard library only  
**Level:** Beginner to advanced within the assigned scope  
**Suggested study time:** 3–4 focused hours, plus independent practice (estimate).

## 1. Purpose, prerequisites and learning outcomes

Imagine that a service receives a Bengali customer message, an accented product label or a generated AI response in several pieces. The underlying bytes may arrive in pieces that end in the middle of a character. Every byte may be correct, yet decoding each piece independently can fail. Ignoring the failure can silently remove characters and alter the meaning of the message.

This lesson teaches how to convert a stream of encoded bytes into Unicode text without making arbitrary transport chunks into text boundaries. It builds on 07.05 (encoding and newlines), 07.10 (bounded file streaming), 15.01 (binary buffers) and 15.03 (Unicode normalization). The result is a transferable skill for file ingestion, network responses, multilingual preprocessing and AI streaming. You will also learn when ordinary text I/O is the simpler, more reliable choice.

### 1.1 Entry diagnostic

| Prerequisite | Check before proceeding | Remediation |
|---|---|---|
| Computer Fundamentals: storage, bytes, memory | Explain why a file's bytes have no inherent text encoding. | Review byte representation and file storage. |
| C01 modules 02–04 | Explain `str`, `bytes`, slices, loops, function arguments and return values. | Review sequence types and functions. |
| 06.03, 06.05, 06.07–08 | Explain exception propagation, cleanup and explicit validation. | Review `with`, exceptions and boundary contracts. |
| 07.05, 07.10 | Explain UTF-8, binary reads, EOF and byte budgets. | Review encoding and streaming. |
| 15.01, 15.03 | Predict `len('é')` and `len('é'.encode('utf-8'))`; compare composed/decomposed text. | [Binary types](../SC01-Binary-Representation-and-Binary-Formats/01-bytes-bytearray-and-memoryview.md) and [Unicode normalization](03-unicode-normalization-and-text-pitfalls.md). |
| 09 testing bridge | Explain why testing only ASCII input misses a decoder defect. | Review basic testing; the lab introduces `unittest` usage. |

Diagnostic answer cues: `len('é')` is 1, its UTF-8 length is 2; arbitrary byte slices need not be valid standalone text. `with` controls a resource's lifetime. `assert` is not an external input guard. If you cannot explain these answers independently, remediate before the lab. Basic generator usage is an optional preview of module 12, not a prerequisite for the guided implementation.

### 1.2 What you will be able to do

- Distinguish byte offsets, Unicode code points, encoded units, read chunks, records and logical streams.
- Trace valid and invalid multibyte sequences and explain why a per-chunk decoding loop fails.
- Use `codecs.getincrementaldecoder`, `decode`, `getstate`, `reset` and finalization correctly; understand the purpose of `iterdecode` and incremental encoders.
- Select strict decoding, documented replacement or a reversible diagnostic policy; avoid silent data loss.
- Select between binary I/O, `TextIOWrapper` and manual incremental decoding according to the input contract.
- Reconstruct valid text regardless of chunk placement, reject malformed or incomplete terminal sequences, and handle independent streams without state leakage.
- Implement and test a bounded UTF-8 reader with explicit resource ownership and no partial result on failure.
- Explain why decoding, normalization, framing, semantic validation and publication are separate operations.

### 1.3 Study method and environment

Use a UTF-8 editor, Python 3.13 and a private scratch directory. Check `python --version` (on Windows use `py -3.13` if appropriate). No pip packages, GPU, paid services, network requests or real user records are needed. Use the supplied tiny synthetic fixtures. Each demonstration is a standalone script; the guided implementation and its tests are the only pair that share files. Expected outputs are learning oracles, not your observed results. Predict, run, compare, modify one boundary, then test one negative case and explain it without AI.

## 2. Text and binary boundaries from first principles

### 2.1 Vocabulary and the data flow

| Term | Definition |
|---|---|
| Byte | An eight-bit unit, represented by a Python integer from 0 through 255 when indexing `bytes`. |
| Code point | A numbered position in Unicode; Python `str` indexes code points, not encoded bytes. |
| Unicode scalar value | A code point other than the surrogate range U+D800 through U+DFFF. UTF-8 encodes scalar values. |
| Encoding | A specified mapping from text to bytes (for this lesson, primarily UTF-8). |
| Decoding | Interpreting bytes under a specified encoding and error policy to produce text. |
| Codec | An implementation of an encoding/decoding transformation. |
| Stream | An ordered flow of data consumed over time; may be finite or long-lived. |
| Chunk | A piece obtained during one read or delivery; its size may vary. |
| Frame / record | A logical message unit defined by an application or protocol. |
| EOF | End of a finite stream; a blocking binary file returns `b''` at EOF on a positive-size read. |
| Buffered state | Information retained between operations to complete later work. |
| Finalization | Telling a stateful decoder that no more input belongs to this logical stream. |

```text
Sender's str -- encode(agreed encoding) --> bytes
                                            |
                            transport / file / byte chunks
                                            |
                              stateful text decoder
                                            |
                                Unicode text fragments
                                            |
                      record framing / semantic validation
                                            |
                        normalization (only if specified)
                                            |
                               accepted application data
```

The diagram shows a text-first framing strategy. A byte-framed binary protocol is different: validate its header, byte length and payload boundaries before decoding the designated text field. Do not run a text decoder over an entire binary container just because one field contains text.

Examples of inappropriate decoding: PNG image bytes, numeric tensor storage, compressed payloads, file signatures and encrypted data. A successful `latin-1` decode of arbitrary bytes does not establish that they were intended to represent text.

### 2.2 UTF-8 byte widths

UTF-8 uses one to four bytes per scalar value. The first byte indicates the sequence width; subsequent continuation bytes have the binary prefix `10`. The ranges in the table exclude surrogate values and overlong encodings.

| Scalar range | Byte count | Bit pattern |
|---|---:|---|
| U+0000–U+007F | 1 | `0xxxxxxx` |
| U+0080–U+07FF | 2 | `110xxxxx 10xxxxxx` |
| U+0800–U+FFFF (excluding surrogates) | 3 | `1110xxxx 10xxxxxx 10xxxxxx` |
| U+10000–U+10FFFF | 4 | `11110xxx 10xxxxxx 10xxxxxx 10xxxxxx` |

The bit patterns are necessary but not sufficient validation rules: for example, an encoding of a small scalar using too many bytes is invalid, and not all lead/continuation combinations represent valid scalars. Use the standard decoder, not a handwritten approximation.

Worked example: U+00E9 (decimal 233) has an 11-bit representation `00011101001`. Split it into five and six payload bits: `00011` and `101001`. Prefixing gives `11000011` and `10101001`, or hex `c3 a9`. A reader that receives `c3` now and `a9` later must retain state between those reads.

Example 1 — inspect different byte widths:

```python
for character in ['A', 'é', 'ক', '😀']:
    encoded = character.encode('utf-8')
    print(f'U+{ord(character):04X}', len(character), len(encoded), encoded.hex(' '))
```

Expected output:

```text
U+0041 1 1 41
U+00E9 1 2 c3 a9
U+0995 1 3 e0 a6 95
U+1F600 1 4 f0 9f 98 80
```

`len()` on `str` counts code points, not grapheme clusters. The Bengali example is one code point, not a general rule about Bengali letters and their combining marks. One displayed glyph may involve several code points; an encoded byte count is different again.

### 2.3 Worked byte-offset calculation

For `Aéক😀`, the cumulative offsets are 0, 1, 3, 6 and 10. The half-open spans `[0, 1)`, `[1, 3)`, `[3, 6)`, `[6, 10)` contain four scalars. A read of three bytes may happen to contain exactly `Aé`; a read of four bytes ends after the first byte of `ক`. The next read starts with a continuation byte. No byte has been corrupted by this split.

Example 2 — demonstrate the failure:

```python
raw = 'Aéক😀'.encode('utf-8')
print(len(raw), raw.hex())
for chunk in (raw[:4], raw[4:]):
    try:
        print(chunk.decode('utf-8'))
    except UnicodeDecodeError:
        print('invalid standalone chunk:', chunk.hex())
print(ascii(raw.decode('utf-8')))
```

Expected output:

```text
10 41c3a9e0a695f09f9880
invalid standalone chunk: 41c3a9e0
invalid standalone chunk: a695f09f9880
'A\xe9\u0995\U0001f600'
```

The first call fails because of an unfinished sequence; the second fails because a continuation byte cannot start an independent UTF-8 sequence. Each `bytes.decode()` call treats the provided data as a complete input. The joined bytes are valid. This is a **logic error in the caller's boundary assumption**, not an indication that valid text should be repaired.

## 3. Incremental decoding: state, execution and finalization

### 3.1 Stateless versus stateful processing

A stateless call receives an input and treats it as a complete unit. A stateful incremental decoder instead remembers what it could not finish during the previous call. For valid UTF-8, at most three unfinished bytes need to be retained between calls because the longest scalar encoding uses four bytes. This describes the unfinished UTF-8 suffix, not the total memory consumed by the decoder, its returned text or surrounding I/O buffers. Other encodings may have additional state.

```text
new decoder
    |
    v
feed chunk (final=False) --> emit complete text; retain unfinished suffix
    ^                              |
    |________ next chunk __________|
                                   |
                           logical end of stream
                                   v
                    decode(b'', final=True)
                         /                    \
                complete /                      \ malformed/incomplete
                  return final text             raise under strict policy
```

Maintain one decoder per logical stream and encoding. Never share state across independent messages, requests or clients unless the protocol explicitly specifies one continuous encoding stream. A failed decoder is discarded in this lesson; do not assume retrying on the same instance restores a valid state.

### 3.2 Codec lookup and decoder API

| API | Input and return value | When to use |
|---|---|---|
| `codecs.lookup(name)` | Encoding name → codec description (`CodecInfo`); unknown name raises `LookupError`. | Inspect known encoding metadata. |
| `codecs.getincrementaldecoder(name)` | Returns the decoder class/factory, not a decoded string. | Create a decoder for one stream. |
| `factory(errors='strict')` | Returns a new incremental decoder instance. | Explicitly choose a policy. |
| `decoder.decode(chunk, final=False)` | Bytes for a text decoder → `str`; may return `''`. | Feed ordered chunks. |
| `decoder.decode(b'', final=True)` | Final output, possibly empty; strict incomplete input raises. | End one logical stream. |
| `decoder.getstate()` | Pair containing buffered input and integer state. | Inspect or checkpoint state for a compatible decoder. |
| `decoder.setstate(state)` | Restore a state returned by a compatible decoder. | Specialized rollback/checkpoint use; not a cross-version persistence format. |
| `decoder.reset()` | Discard current state and return to initial state. | Explicitly abandon a stream, not validate its ending. |
| `codecs.iterdecode(iterator, encoding, errors='strict')` | Iterator of bytes → iterator of decoded text fragments. | Convenient incremental conversion; consume through exhaustion for completion. |

For UTF-8 use `codecs.getincrementaldecoder('utf-8')(errors='strict')`. The first parentheses select the implementation; the second instantiate it. An empty non-final input does not indicate EOF. A caller must decide when the logical stream ends. `final=True` on a nonempty last chunk is also valid.

Example 3 — the roadmap's minimal split-character exercise:

```python
import codecs

d = codecs.getincrementaldecoder('utf-8')(errors='strict')
print(repr(d.decode(b'\xc3', final=False)))
print(d.getstate()[0].hex())
print(ascii(d.decode(b'\xa9', final=True)))
print(d.getstate()[0].hex() or '<empty>')
```

Expected output:

```text
''
c3
'\xe9'
<empty>
```

The first empty string is a successful result: there is no complete character yet. It is not evidence of EOF or missing data. The decoder state contains the lead byte. On the next call it sees the complete sequence and emits `é`. This tiny experiment establishes the mechanism independently of the filesystem.

### 3.3 Detailed execution trace

Example 4 — feed one byte at a time:

```python
import codecs

d = codecs.getincrementaldecoder('utf-8')()
for value in 'Aéক😀'.encode('utf-8'):
    fragment = d.decode(bytes([value]))
    print(f'{value:02x}', ascii(fragment), d.getstate()[0].hex() or '-')
print('final', repr(d.decode(b'', final=True)))
```

Expected output:

```text
41 'A' -
c3 '' c3
a9 '\xe9' -
e0 '' e0
a6 '' e0a6
95 '\u0995' -
f0 '' f0
9f '' f09f
98 '' f09f98
80 '\U0001f600' -
final ''
```

The second column represents emitted text, the third the pending byte suffix. The number of decoded fragments differs from the number of input chunks. There is no requirement that output fragment boundaries align with words, grapheme clusters, lines or application records.

The invariant for valid input: after each feed, previously emitted text followed by the correctly decoded remaining complete text at the next feeds will reproduce the complete original stream. At EOF the pending suffix must be resolved or a strict error raised. A conceptual proof follows from retaining only the unfinished suffix and processing bytes in order; the actual implementation is supplied by Python's codec.

### 3.4 Finalization is part of correctness

Example 5 — detect a truncated tail:

```python
import codecs

d = codecs.getincrementaldecoder('utf-8')()
print(repr(d.decode(b'OK\xe0\xa6')))
try:
    d.decode(b'', final=True)
except UnicodeDecodeError as exc:
    print(type(exc).__name__)
print('stream rejected')
```

Expected output:

```text
'OK'
UnicodeDecodeError
stream rejected
```

The already emitted prefix `OK` is not proof that the entire stream is valid. If you publish it before validation completes, you have a partial-publication contract whether you intended one or not. For a small all-or-nothing batch, keep output private until EOF and finalization pass. For truly continuous output, define how downstream consumers identify incomplete, rejected or aborted results. Do not emit a success marker before finalization.

`reset()` is not a substitute for `final=True`; it can discard pending bytes. A connection close or file close is not the same operation as finalizing a manually managed decoder. If an upstream I/O failure occurs before EOF, mark the stream failed, rather than pretending that the last received prefix was a complete stream.

Example 6 — reset and separate streams:

```python
import codecs

factory = codecs.getincrementaldecoder('utf-8')
a, b = factory(), factory()
a.decode(b'\xc3')
print(b.decode(b'B', final=True))
print(ascii(a.decode(b'\xa9', final=True)))
a = factory()
a.decode(b'\xc3')
a.reset()  # Deliberately abandon a new incomplete stream; NOT validation.
print(a.getstate()[0] == b'')
```

Expected output:

```text
B
'\xe9'
True
```

Use a fresh decoder for an unrelated message. The example uses `reset` only to demonstrate abandonment; a new instance is clearer in typical application code.

### 3.5 Iterator adapter and incremental encoders

Example 7 — `iterdecode` on a finite byte iterator:

```python
import codecs

chunks = [b'A\xc3', b'\xa9', b'\xe0', b'\xa6\x95']
fragments = list(codecs.iterdecode(iter(chunks), 'utf-8', errors='strict'))
print([ascii(part) for part in fragments])
print(ascii(''.join(fragments)))
try:
    list(codecs.iterdecode(iter([b'\xc3']), 'utf-8'))
except UnicodeDecodeError:
    print('truncated tail rejected')
```

Expected output:

```text
["'A'", "'\\xe9'", "'\\u0995'"]
'A\xe9\u0995'
truncated tail rejected
```

The adapter does not promise one emitted fragment per input chunk. `list()` is used only on tiny synthetic data. In a real pipeline process each emitted piece immediately where safe, or accumulate within a declared budget. An iterator abandoned early is not evidence that the remaining input is valid. Iteration and generator cleanup are developed further in Module 12.

An incremental encoder (`codecs.getincrementalencoder`) handles text-to-byte conversion across pieces. UTF-8 encodes each complete scalar independently; some other encodings include state or markers that span calls. Finalization matters for those encoders too. Do not split a UTF-8 byte stream by re-encoding partial decoded pieces under a different encoding without an explicit transcoding contract.

## 4. Error policies, malformed data and encoding selection

### 4.1 Error policies are business decisions

| Policy | Behavior for invalid UTF-8 | Appropriate context | Risk |
|---|---|---|---|
| `strict` | Raises `UnicodeDecodeError`. | Required fields, structured data, signed or audited payloads. | Caller must handle failure explicitly. |
| `replace` | Replaces malformed byte sequences with U+FFFD. | Explicitly lossy display of diagnostics. | Original bytes and distinctions may be lost. |
| `ignore` | Drops undecodable data. | Rare, deliberate lossy transformations only. | Silent corruption and misleading equality. |
| `surrogateescape` | Can map undecodable bytes 0x80–0xFF to special surrogate code points; inverse policy can recover them under the same encoding. | Specialist byte-preserving diagnostic/OS interop. | Surrogates are not valid scalar text; strict UTF-8 output may fail. |
| `backslashreplace` | Decoding represents invalid bytes using escape-like text. | Controlled diagnostics. | Not a unique reversible format without additional escaping; may reveal data. |

Do not implement automatic fallback from UTF-8 to Latin-1 because a decode failed. Encoding comes from the protocol, trusted metadata or an explicitly documented application decision; detection heuristics are not proof. `errors='replace'` is not repair. Counting U+FFFD in the result is not a reliable count of errors because U+FFFD could have been present legitimately and replacement counts depend on malformed sequence grouping.

Example 8 — compare policies with the same bytes:

```python
raw = b'A\xffB'
for policy in ('strict', 'replace', 'ignore', 'surrogateescape', 'backslashreplace'):
    try:
        result = raw.decode('utf-8', errors=policy)
        print(policy, ascii(result))
    except UnicodeDecodeError:
        print(policy, 'rejected')
recovered = raw.decode('utf-8', 'surrogateescape').encode('utf-8', 'surrogateescape')
print('round-trip:', recovered == raw)
```

Expected output:

```text
strict rejected
replace 'A\ufffdB'
ignore 'AB'
surrogateescape 'A\udcffB'
backslashreplace 'A\\xffB'
round-trip: True
```

A `UnicodeDecodeError` exposes `encoding`, `object`, `start`, `end` and `reason`. Offsets are relative to the exception's input object, which can include decoder-buffered bytes, not necessarily the entire original stream. To report an absolute offset reliably, keep an explicit accounting of the bytes processed, including the pending suffix, for the specific codec. Do not blindly add the current chunk index. Avoid logging exception objects or raw payloads at external boundaries; display a safe category and a correlation identifier if available. Internal diagnostics require authorized handling.

### 4.2 Strict validation catches more than truncation

A continuation byte in a starting position, overlong encodings, surrogate encodings and values above U+10FFFF are invalid UTF-8. These are distinct from a valid but application-disallowed character such as NUL or a newline in a single-field name.

Example 9 — small malformed fixtures:

```python
for raw in (b'\x80', b'\xc0\x80', b'\xed\xa0\x80', b'\xf4\x90\x80\x80', b'\x00'):
    try:
        print(raw.hex(), ascii(raw.decode('utf-8')))
    except UnicodeDecodeError:
        print(raw.hex(), 'rejected')
```

Expected output:

```text
80 rejected
c080 rejected
eda080 rejected
f4908080 rejected
00 '\x00'
```

UTF-8 validity does not imply semantic safety, safe SQL, safe HTML, trusted content or safe model input. Apply the relevant application schema after decoding. Do not confuse validation with normalization, which can change the text representation.

### 4.3 BOMs and other encodings

UTF-8 does not require a byte-order marker. Some producers use the initial bytes `ef bb bf` as a signature; plain `utf-8` decodes them as U+FEFF, while `utf-8-sig` removes an initial signature. The decision belongs to the format; do not strip every U+FEFF throughout the text. For UTF-16, byte order matters, and a code point outside the Basic Multilingual Plane requires a surrogate pair in UTF-16. `utf-16-le` and `utf-16-be` specify order explicitly; `utf-16` uses BOM handling when decoding streams. Do not infer a universal chunk size from code unit width. Stateful encoding behavior differs from UTF-8.

Example 10 — partial signature handling:

```python
import codecs

for encoding in ('utf-8', 'utf-8-sig'):
    d = codecs.getincrementaldecoder(encoding)()
    parts = [d.decode(chunk) for chunk in (b'\xef', b'\xbb', b'\xbfA')]
    parts.append(d.decode(b'', final=True))
    print(encoding, ascii(''.join(parts)))
```

Expected output:

```text
utf-8 '\ufeffA'
utf-8-sig 'A'
```

For the guided lab, the encoding is fixed to plain UTF-8; a BOM, if present, is data rather than automatically removed. The next application layer can reject it if the format requires that. Never let untrusted encoding names select arbitrary transformations from the codec registry without a narrow allowlist.

## 5. Buffered text I/O and choosing the right abstraction

### 5.1 Layers of I/O

```text
storage / file descriptor (raw bytes)
               |
        raw binary I/O
               |
        buffered binary I/O  <-- read(size): byte-oriented
               |
          TextIOWrapper      <-- read(size): code-point-oriented
               |
             Python str
```

A binary file opened with `rb` usually has buffering unless configured otherwise. A text file opened with `r`, `encoding='utf-8'` uses a text layer that manages decoding state and optionally translates newlines. Text reads ask for characters rather than raw bytes, and internal read-ahead may consume more bytes than requested characters. Text `tell()` returns an opaque position cookie for seeking, not necessarily a raw byte offset. Do not interleave manual reads from a text wrapper's underlying buffer with wrapper reads; internal buffering may cause data to be skipped or misinterpreted.

For normal UTF-8 text files, let the text layer handle character boundaries. For length-prefixed binary records, byte budgets, explicit network chunks or custom framing, use binary reads and decode designated data yourself. Text wrappers do not impose a total byte or record budget just because they decode incrementally.

Example 11 — compare character reads and byte reads, newline policy and ownership:

```python
import io

raw = 'é\r\nক'.encode('utf-8')
with io.BytesIO(raw) as f:
    print(f.read(1).hex())
for newline in (None, ''):
    underlying = io.BytesIO(raw)
    with io.TextIOWrapper(underlying, encoding='utf-8', errors='strict', newline=newline) as f:
        print(ascii(f.read(1)), ascii(f.read()))
    print('closed:', underlying.closed)
```

Expected output:

```text
c3
'\xe9' '\n\u0995'
closed: True
'\xe9' '\r\n\u0995'
closed: True
```

`newline=None` translates recognized line endings to `\n`; `newline=''` recognizes universal newlines but returns their original endings. Binary reads do not perform newline translation. A text wrapper normally owns and closes its underlying buffer; don't wrap a caller-owned stream without an ownership contract. For a path you own, prefer `with open(path, 'r', encoding='utf-8', errors='strict', newline='') as f:` when original newline representation is required. On text output use a documented newline policy as well.

### 5.2 EOF, short reads and blocking behavior

A positive-size read from a blocking binary file may return fewer bytes than requested. A nonempty short result is data, not an EOF signal. For blocking streams in this lesson, only `b''` ends the input. Nonblocking raw I/O may return `None` when no bytes are available, and other APIs can raise a would-block exception; neither means EOF. A socket's ordered byte stream has no intrinsic application message boundaries; a socket timeout is not a successful logical end. Network implementation and retries are deferred to the dedicated modules. Use no external network in this lab.

Never use `while stream.read(0)` or a zero-size read to detect completion; a zero-size read can return empty even when data remains. Ensure each request makes progress or terminates. A stream read can block indefinitely even when its byte count is bounded; real service adapters require deadlines/cancellation, separate from the decoder. The following lab deliberately supports only trusted blocking file-like implementations and bounded local fixtures.

## 6. Decoding is not framing or normalization

The next layer may need lines, JSON values, length-prefixed payloads or other logical records. A decoder returning `''` has not necessarily produced an empty record. A returned string may contain half a line, many lines, or part of a grapheme cluster. The application needs a framing rule and a bounded buffer for incomplete records. Never call `splitlines()` independently on every fragment and assume complete records; the tail may continue in the next fragment, and CRLF can straddle fragments. `splitlines()` also recognizes line separators beyond ASCII LF, so use a delimiter matching the format.

Two legitimate strategies:

- Byte-oriented framing: for UTF-8 and a format using literal byte `0a` as delimiter, a valid multibyte UTF-8 sequence cannot contain ASCII LF as a continuation byte. Accumulate a bounded byte record, then strictly decode the complete record. This requires clear rules for empty records, CRLF and unterminated records. It is not a general approach for UTF-16 or arbitrary binary formats.
- Text-oriented framing: decode incrementally, then feed emitted text into a bounded record assembler. If the policy allows CRLF, explicitly handle a CR at the end of a fragment. Limit both total bytes and buffered record code points. Reject an incomplete record at logical EOF if the format requires a delimiter.

Unicode NFC is also not chunk-local. If `e` is followed by a combining acute accent in the next fragment, normalizing each fragment separately does not yield the composed result. Apply normalization only to a complete field/record when required by policy. General streaming normalization needs a separate algorithm and boundary guarantees.

Example 12 — demonstrate the normalization pitfall:

```python
import unicodedata

parts = ['e', '\u0301']
wrong = ''.join(unicodedata.normalize('NFC', part) for part in parts)
correct = unicodedata.normalize('NFC', ''.join(parts))
print(ascii(wrong), len(wrong))
print(ascii(correct), len(correct))
print(wrong == correct)
```

Expected output:

```text
'e\u0301' 2
'\xe9' 1
False
```

For the later module project, the existing `Q1` header is two magic bytes and an unsigned 16-bit big-endian payload byte length (maximum 64 bytes). A decoder must not consume bytes belonging to the next record to finish an incomplete character in the current payload. Validate the declared size before reading, and finalize at the end of the specified text payload. Keep strict UTF-8 and NFC for the chosen field, as required by that project. This lesson does not redefine the format or its empty-payload policy.

## 7. Guided practical coding — Bounded UTF-8 Stream Reader

### 7.1 Problem and contract before code

A local ingestion component receives a small, finite UTF-8 text payload via a blocking binary stream. The data may contain multilingual text. A caller must receive either the complete decoded string or an exception. No partial string is published. It is not a general network reader or a large-file loader.

| Contract | Teaching policy |
|---|---|
| Source | Trusted blocking binary file-like object with `read(n)` returning `bytes` of length at most `n`; `b''` indicates EOF. |
| Ownership | Caller owns source; reader does not close, seek or rewind it. |
| Encoding | Plain UTF-8, strict errors, no newline conversion or normalization. |
| Input size | Default 64 bytes; configurable from 0 to 1,024 bytes. |
| Output size | Default 64 code points; configurable from 0 to 1,024 code points. Not a byte or grapheme limit. |
| Chunk size | Integer 1–64 bytes; default 4. |
| Limits | Reject oversized input before decoding the excess read. Read at most one extra byte to distinguish exact-limit EOF from excess. |
| Result | Complete original decoded text, including empty input; no output on failure. |
| Errors | TypeError for invalid parameter/source result types, ValueError for range/size/source contract violations, UnicodeDecodeError for invalid UTF-8, original OSError for I/O failure. |
| Retry | None. On failure the stream may already have advanced. Caller decides whether it can retry from a fresh source. |

These small limits are instructional decisions, not universal safe production values. `bool` is rejected as an integer setting. The stream implementation itself is assumed trusted: a malicious Python object can allocate arbitrarily or block before returning. A buffered file may also read ahead internally; the byte cap governs bytes delivered to this function, not physical disk activity or bytes already prefetched by its caller.

### 7.2 Design and implementation steps

1. Validate limits before touching the source.
2. Instantiate one strict UTF-8 decoder and initialize input/output counters.
3. Request at most the smaller of chunk size and remaining input allowance plus one. The request is always positive.
4. Validate the source response. Treat only `b''` as EOF; don't stop at a short nonempty read.
5. Check cumulative input size before decoding. Decode with `final=False`, accumulate output only if its code-point cap permits.
6. On EOF, call `decode(b'', final=True)` and check any final output against the same cap.
7. Join private fragments and return. On exception, no result is returned; no `except Exception: pass` is allowed.

Save the next block as `bounded_decode.py`. The `main` guard keeps the demonstration from running when the test module imports it. The function accepts a binary stream by its behavior rather than requiring a specific concrete file class.

Example 13 — implementation and demonstration:

```python
import codecs
import io


def _limit(name, value, minimum, maximum):
    if type(value) is not int:
        raise TypeError(f'{name} must be an integer')
    if not minimum <= value <= maximum:
        raise ValueError(f'{name} outside allowed range')


def decode_utf8_stream(source, *, chunk_size=4, max_input=64, max_output=64):
    """Return complete UTF-8 text from a caller-owned blocking binary stream."""
    _limit('chunk_size', chunk_size, 1, 64)
    _limit('max_input', max_input, 0, 1024)
    _limit('max_output', max_output, 0, 1024)
    decoder = codecs.getincrementaldecoder('utf-8')(errors='strict')
    input_count = output_count = 0
    parts = []

    while True:
        request = min(chunk_size, max_input - input_count + 1)
        chunk = source.read(request)
        if type(chunk) is not bytes:
            raise TypeError('expected blocking binary read returning bytes')
        if len(chunk) > request:
            raise ValueError('source exceeded requested read size')
        if chunk == b'':
            break
        input_count += len(chunk)
        if input_count > max_input:
            raise ValueError('input byte limit exceeded')
        fragment = decoder.decode(chunk, final=False)
        output_count += len(fragment)
        if output_count > max_output:
            raise ValueError('output code-point limit exceeded')
        if fragment:
            parts.append(fragment)

    tail = decoder.decode(b'', final=True)
    if output_count + len(tail) > max_output:
        raise ValueError('output code-point limit exceeded')
    if tail:
        parts.append(tail)
    return ''.join(parts)


if __name__ == '__main__':
    with io.BytesIO('Aéক😀'.encode('utf-8')) as source:
        result = decode_utf8_stream(source, chunk_size=2, max_input=10, max_output=4)
        print(ascii(result))
        print('source open:', not source.closed)
    print('source closed:', source.closed)
    with io.BytesIO(b'OK\xc3') as source:
        try:
            decode_utf8_stream(source, chunk_size=1)
        except UnicodeDecodeError:
            print('invalid UTF-8; no successful result')
```

Expected output:

```text
'A\xe9\u0995\U0001f600'
source open: True
source closed: True
invalid UTF-8; no successful result
```

### 7.3 Dry run and correctness reasoning

For the ten-byte sample and two-byte requests:

| Read | Returned hex | Total bytes | Decoder output (escaped) | Pending hex | Output count |
|---:|---|---:|---|---|---:|
| 1 | `41c3` | 2 | `A` | `c3` | 1 |
| 2 | `a9e0` | 4 | `\xe9` | `e0` | 2 |
| 3 | `a695` | 6 | `\u0995` | empty | 3 |
| 4 | `f09f` | 8 | empty | `f09f` | 3 |
| 5 | `9880` | 10 | `\U0001f600` | empty | 4 |
| 6 | empty (one-byte probe) | 10 | final empty | empty | 4 |

Note the difference between input count and output count: the first advances on every accepted byte, the second only on completed code points. The algorithm stops when the blocking source returns an empty read. If the source instead returns one more byte, it fails with a size error before processing that extra byte. If an input is both oversized and malformed, the encountered failure determines which exception is observed; do not rely on a universal error-priority rule.

Loop invariant after an accepted nonempty chunk: input_count is the number of delivered bytes processed so far, within max_input; output_count equals the total length of stored fragments, within max_output; and the decoder holds the state for exactly the accepted byte prefix. At exit, finalization establishes that the entire accepted stream is valid UTF-8. Joining fragments in order gives the original decoded value. No externally visible output occurs inside the reader.

Why a private parts list rather than repeated `result += fragment`? The list makes accumulation and the final join explicit, and avoids depending on interpreter-specific concatenation optimizations. It is bounded by the lab input and output limits, but this is not a constant-memory streaming output function. A large-stream variant should write to a bounded or transactional sink rather than return an unbounded string.

### 7.4 Run with an actual local file

Use a separate script in the scratch directory with `bounded_decode.py`. This example uses only a temporary directory and exclusive creation. It does not write the decoded result to disk. In production, safe publication requires an explicit destination, overwrite policy and failure recovery (07.12); none of those operations are implicitly authorized by decoding.

Example 14 — binary file integration:

```python
from pathlib import Path
from tempfile import TemporaryDirectory
from bounded_decode import decode_utf8_stream

with TemporaryDirectory() as directory:
    path = Path(directory) / 'fixture.bin'
    with path.open('xb') as f:
        f.write('বাংলা\r\n'.encode('utf-8'))
    with path.open('rb') as f:
        result = decode_utf8_stream(f, chunk_size=3)
    print(ascii(result))
    print('byte count:', path.stat().st_size)
    print('file closed:', f.closed)
print('temporary directory removed:', not path.parent.exists())
```

Expected output:

```text
'\u09ac\u09be\u0982\u09b2\u09be\r\n'
byte count: 17
file closed: True
temporary directory removed: True
```

The five Bengali code points require 15 UTF-8 bytes; CR and LF require one each. The function preserves the newline characters exactly. No Unicode normalization or language-specific transformation occurs.

## 8. Testing and independent verification

### 8.1 Test plan

| Case | Oracle |
|---|---|
| Empty input; zero budget | Empty string; one positive-size read detects EOF. |
| Known multilingual hex fixture | Exact literal text for all read sizes 1–10. |
| All chunk partitions (independent extension) | Same text, including empty feed events for a raw decoder. |
| Short reads | Full result, not early termination. |
| Final incomplete sequence | UnicodeDecodeError on finalization. |
| Malformed sequence in middle | UnicodeDecodeError during processing. |
| Exact input limit | Accept if EOF; reject one extra byte without decoding it. |
| Output limit | Equal code-point count accepted; one more rejected. |
| Wrong source result | Reject `None`, `str` and over-returned bytes. |
| Invalid limits | Fail before first source read; bool not an integer setting. |
| Ownership and cleanup | Reader leaves source open; outer context closes even on failure. |
| I/O failure | Propagates; no complete result. |
| Original representation | Preserve BOM and CRLF under plain UTF-8. |
| Independent messages | No decoder state shared across calls. |

Save as `test_bounded_decode.py` alongside `bounded_decode.py`. The tests use explicit `unittest` assertions, not assertions as input guards. A test double here is a tiny fake stream used to reproduce short reads or failures; the suite also exercises actual `BytesIO` and file I/O. The independent known-answer fixture uses literal hex, rather than deriving every expected output from the same implementation.

```python
import io
import unittest
from pathlib import Path
from tempfile import TemporaryDirectory
from bounded_decode import decode_utf8_stream

RAW = bytes.fromhex('41 c3 a9 e0 a6 95 f0 9f 98 80')
TEXT = 'Aéক😀'


class ShortReads(io.BytesIO):
    def read(self, size=-1):
        return super().read(min(size, 1))


class RecordingStream(io.BytesIO):
    def __init__(self, data):
        super().__init__(data)
        self.requests = []

    def read(self, size=-1):
        self.requests.append(size)
        return super().read(size)


class BrokenStream(io.BytesIO):
    def read(self, size=-1):
        if self.tell() > 0:
            raise OSError('synthetic read failure')
        return super().read(min(size, 1))


class WrongResult:
    def __init__(self, result):
        self.result = result

    def read(self, size):
        return self.result


class DecodeTests(unittest.TestCase):
    def test_known_fixture_all_chunk_sizes(self):
        for size in range(1, 11):
            with self.subTest(size=size), io.BytesIO(RAW) as source:
                self.assertEqual(decode_utf8_stream(source, chunk_size=size), TEXT)

    def test_empty_zero_budget(self):
        with RecordingStream(b'') as source:
            self.assertEqual(decode_utf8_stream(source, max_input=0, max_output=0), '')
            self.assertEqual(source.requests, [1])

    def test_short_reads(self):
        with ShortReads(RAW) as source:
            self.assertEqual(decode_utf8_stream(source, chunk_size=6), TEXT)

    def test_truncated_tail(self):
        for raw in (b'OK\xc3', b'\xe0\xa6', b'\xf0\x9f\x98'):
            with self.subTest(raw=raw), io.BytesIO(raw) as source:
                with self.assertRaises(UnicodeDecodeError):
                    decode_utf8_stream(source, chunk_size=1)

    def test_invalid_sequences(self):
        for raw in (b'A\xffB', b'\x80', b'\xc0\x80', b'\xed\xa0\x80', b'\xf4\x90\x80\x80'):
            with self.subTest(raw=raw), io.BytesIO(raw) as source:
                with self.assertRaises(UnicodeDecodeError):
                    decode_utf8_stream(source, chunk_size=2)

    def test_input_limit_exact_and_extra(self):
        with RecordingStream(RAW) as source:
            self.assertEqual(decode_utf8_stream(source, max_input=10), TEXT)
            self.assertEqual(source.tell(), 10)
            self.assertEqual(source.requests, [4, 4, 3, 1])
        with RecordingStream(b'AB\xffEXTRA') as source:
            with self.assertRaisesRegex(ValueError, '^input byte limit exceeded$'):
                decode_utf8_stream(source, max_input=2)
            self.assertEqual(source.tell(), 3)
            self.assertEqual(source.requests, [3])

    def test_output_limit(self):
        with io.BytesIO(RAW) as source:
            self.assertEqual(decode_utf8_stream(source, max_output=4), TEXT)
        with io.BytesIO(RAW) as source:
            with self.assertRaisesRegex(ValueError, '^output code-point limit exceeded$'):
                decode_utf8_stream(source, max_output=3)

    def test_source_contract(self):
        for result in (None, 'text', bytearray(b'A')):
            with self.subTest(result=result), self.assertRaises(TypeError):
                decode_utf8_stream(WrongResult(result))
        with self.assertRaisesRegex(ValueError, 'source exceeded'):
            decode_utf8_stream(WrongResult(b'AB'), chunk_size=1)

    def test_invalid_limits_before_read(self):
        cases = [({'chunk_size': 0}, ValueError), ({'chunk_size': 65}, ValueError),
                 ({'max_input': -1}, ValueError), ({'max_output': 1025}, ValueError),
                 ({'chunk_size': True}, TypeError), ({'max_input': 1.5}, TypeError)]
        for kwargs, error in cases:
            with self.subTest(kwargs=kwargs), RecordingStream(RAW) as source:
                with self.assertRaises(error):
                    decode_utf8_stream(source, **kwargs)
                self.assertEqual(source.requests, [])

    def test_ownership_and_cleanup(self):
        with io.BytesIO(RAW) as source:
            decode_utf8_stream(source)
            self.assertFalse(source.closed)
        self.assertTrue(source.closed)
        bad = io.BytesIO(b'\xc3')
        with self.assertRaises(UnicodeDecodeError):
            with bad:
                decode_utf8_stream(bad)
        self.assertTrue(bad.closed)
        with io.BytesIO(b'\xc3') as source:
            with self.assertRaises(UnicodeDecodeError):
                decode_utf8_stream(source)
            self.assertFalse(source.closed)

    def test_io_error(self):
        with BrokenStream(b'AB') as source:
            with self.assertRaisesRegex(OSError, 'synthetic read failure'):
                decode_utf8_stream(source)

    def test_preserve_original_representation(self):
        with io.BytesIO(bytes.fromhex('efbbbf650d0acc81')) as source:
            self.assertEqual(decode_utf8_stream(source, chunk_size=1), '\ufeffe\r\n\u0301')

    def test_independent_messages(self):
        with io.BytesIO(b'\xc3') as source:
            with self.assertRaises(UnicodeDecodeError):
                decode_utf8_stream(source)
        with io.BytesIO(b'B') as source:
            self.assertEqual(decode_utf8_stream(source), 'B')

    def test_file_fixture(self):
        with TemporaryDirectory() as directory:
            path = Path(directory) / 'sample.bin'
            with path.open('xb') as f:
                f.write(RAW)
            with path.open('rb') as f:
                self.assertEqual(decode_utf8_stream(f, chunk_size=3), TEXT)
            self.assertTrue(f.closed)
        self.assertFalse(path.parent.exists())


if __name__ == '__main__':
    unittest.main()
```

Run from the scratch directory:

```bash
python -m unittest -v test_bounded_decode
python -O -m unittest -v test_bounded_decode
```

Expected result: 14 test methods pass in each run; subtests cover additional inputs. Runtime durations vary. If a test fails, do not weaken its oracle. Locate the violated contract, reproduce it in a smaller example, correct the implementation, and rerun all original tests. In a copy of the implementation only, deliberately omit finalization or the input-limit guard and predict which tests will fail. Restore the correct implementation and rerun the suite. A mutation caught by a test proves that particular defect is detected, not complete coverage.

## 9. Engineering analysis: resource bounds, complexity and design

### 9.1 Reason about memory and time

Let N be accepted input bytes, C maximum read size, K decoded code points, P the number of nonempty output fragments and R the largest logical record buffer if a record assembler is present. For valid UTF-8, K ≤ N; the guided lab enforces an additional independent output limit. Each positive-size nonempty read consumes at least one byte, so there can be at most N successful nonempty reads plus an EOF or excess probe (assuming a compliant source). With full reads, the count is approximately N/C plus an EOF check. Short reads increase call overhead without necessarily increasing bytes.

The UTF-8 conversion and final join require work proportional to the bytes and text processed, plus read-call and allocation overhead; this is a conceptual cost model, not a benchmark. The decoder's unfinished UTF-8 suffix is at most three bytes on valid input. A returned fragment can include the completed scalar from a prior chunk and scalars from the current chunk. The guided function retains P string objects and references, K code points, the current input chunk and the final joined result; during join both fragments and result may coexist. Thus memory grows with accepted text, approximately O(C + K + P) in representation units, plus interpreter object overhead, source buffering and codec temporaries. Python's string internal storage size depends on representation, not simply UTF-8 byte length. A bounded N and K make this finite, not literally zero-copy or a fixed number of RAM bytes.

For a streaming reducer that retains no full output, memory may instead be O(C + R + A), with A denoting bounded accumulator state. If a consumer stores every emitted fragment or uses an unbounded dictionary of distinct keys, this advantage disappears. A single giant record can exceed memory even if the decoder's internal state is tiny. A blocking read can also stall forever; enforce timeouts at an appropriate I/O layer, not with a byte counter alone.

### 9.2 Decision table

| Situation | Preferred approach | Trade-off |
|---|---|---|
| Small known complete UTF-8 payload | `payload.decode('utf-8', 'strict')` after size validation | Simple; holds entire payload. |
| Normal text file, no raw byte budget | `open(..., encoding='utf-8', errors='strict')` with bounded record handling | Automatic state/newline policy; byte read-ahead not controlled by character limit. |
| Arbitrary byte chunks | Incremental decoder | Explicit state, EOF, errors and publication contract required. |
| Length-prefixed binary record | Validate byte framing; decode only that payload | Prevents cross-record contamination; requires format parser. |
| Large streaming text transform | Bounded decoder + bounded record assembler + bounded sink | Lower retained memory; complex partial-failure/commit policy. |
| Unknown or mixed binary formats | Inspect format and trustworthy metadata first | No text codec can establish semantics of arbitrary bytes. |

### 9.3 Responsibilities and security boundaries

Separate the source adapter (read limits and timeout), decoder (encoding policy), record assembler (framing and record limits), validator (field rules), and publisher (atomicity/partial output). This makes each unit independently testable and allows a different storage or transport backend without changing UTF-8 rules. The current function combines a small reader and decoder intentionally for teaching; do not introduce a full class hierarchy prematurely.

Use strict errors for required data. If display replacement is permitted, document the lossy policy and don't use the altered string as an authentication identity or canonical record. Avoid logging raw payloads, even hex: hex is a representation, not redaction. Decode success does not sanitize terminal controls, markup, prompts, paths or SQL. Security decisions such as path authorization, escaping and access control belong to their own layers. Do not trust user-supplied encoding names, declared sizes or record counts. Use a maximum input, output and per-record cap; resource and time limits must be chosen from operational requirements and measured. Never claim these small lab limits make a production service secure.

### 9.4 Real-world applications across the curriculum

| Area | Application and engineering consequence |
|---|---|
| Software/backend engineering | Process uploaded text or streamed responses; preserve exact transport semantics and reject malformed required fields. |
| Data engineering | Ingest multilingual datasets with explicit charset, byte limits and record accounting; distinguish syntactic validity from schema validity. |
| DevOps/SRE | Read log streams where chunk boundaries differ from line boundaries; avoid emitting false healthy status after truncated data. |
| ML/NLP | Decode text before tokenization; record normalization policy separately so training and serving agree. |
| MLOps | Validate textual metadata in model manifests; do not decode arbitrary tensor or checkpoint data as text. |
| Generative AI | Transport-level bytes, protocol messages, model tokens and visible text fragments are different units. Many SDKs already provide decoded text events; do not decode those strings again. |
| Agentic AI | Validate complete structured tool responses after framing; Unicode decoding does not establish trust or authorization. |
| AI infrastructure | Binary artifacts, model-serving traffic and telemetry may mix binary fields and text metadata; define exact boundaries and monitor byte/record limits. |

A model tokenizer's tokens are not guaranteed to correspond to Unicode characters or network chunks. Use the tokenizer's documented APIs; a generic UTF-8 decoder is not a replacement for model-specific token decoding.

## 10. Systematic debugging and common pitfalls

| Symptom | Likely cause | Investigation / correction |
|---|---|---|
| `UnicodeDecodeError` only at certain read sizes | Independent decoding of arbitrary byte chunks | Reproduce with the known two-byte `é` split; use one incremental decoder. |
| Missing last character, no exception | Missing finalization, or lossy policy | Test `b'OK\xc3'` and confirm strict EOF failure. |
| Empty output from a nonempty chunk | Incomplete scalar buffered | Inspect `getstate()` on synthetic data; keep feeding. |
| Stream stops after a short read | Wrong EOF assumption | Simulate one-byte short reads; stop only at documented EOF. |
| Different results between clients | Shared decoder state | Create one decoder per logical stream. |
| Visible replacement symbol | Malformed input or a legitimate U+FFFD | Check source encoding/error policy and diagnostic evidence. |
| Unexpected leading U+FEFF | BOM policy mismatch | Compare `utf-8` and `utf-8-sig`; don't blindly strip all U+FEFF. |
| Unexpected changed line ending | Text wrapper newline translation | Select explicit newline policy, or preserve raw bytes. |
| Output exceeds memory despite streaming | Unbounded parts, record buffer or consumer | Track all retained state; enforce caps and define sink policy. |
| A complete prefix accepted after read failure | Failure treated as EOF | Propagate I/O failure and mark result incomplete. |
| Apparent absolute offset is wrong | Decoder exception includes pending suffix | Track codec state and offset bases; don't assume exception index is global. |
| NFC output differs by chunk size | Normalization applied per fragment | Frame complete field, then normalize according to policy. |

Debug method: record Python and codec names, input fixture length, chunk sizes, expected result and failure type. Reduce to tiny synthetic bytes; print their hex only when authorized. Compare complete decode to incremental decode on a valid fixture. Compare strict error outcomes on malformed data. Change one variable at a time. Preserve the failing test and add it to regression tests.

## 11. Independent programming exercises

Do not read AI-generated solutions before completing an attempt. For every exercise, write the contract and expected outputs first, implement from a blank file, test, and explain the failure path. Use only tiny synthetic data and the standard library. Suggested hints are not complete solutions.

### Exercise 1 — Byte-width inspector (beginner)

Write `inspect_text(text)` returning a list of `(code_point_label, byte_length, hex)` triples for at most 16 code points; reject non-str and larger input. Use strict UTF-8. For `'Aéক😀'`, expect labels U+0041, U+00E9, U+0995, U+1F600 with widths 1, 2, 3, 4 and the known hex values in Example 1. Empty input returns an empty list; a lone surrogate fails encoding. Hint: use `ord`, `encode`, `hex` and explicit validation. Explain why the output isn't a grapheme segmentation.

### Exercise 2 — Partition independence (beginner/intermediate)

Write `decode_chunks(chunks)` for a finite list of at most 16 byte chunks, total ≤64 bytes, strict UTF-8. Empty chunks are legal feed events, not EOF. Finalize after the list ends. Test all single split positions (0 through 10 inclusive) of the known ten-byte fixture, plus one byte at a time and an inserted empty chunk. Reject a truncated final sequence and a non-bytes chunk. Hint: one decoder per list; check limits before processing. Do not concatenate all input just to bypass the incremental exercise.

### Exercise 3 — Newline-aware text reading (intermediate)

Create a tiny file in a temporary directory containing literal bytes `41 0d 0a c3 a9 0d 42 0a`. Read with `newline=None` and `newline=''`, using explicit UTF-8. Predict both strings (`'A\né\nB\n'` and `'A\r\né\rB\n'`), test the results and show that the source bytes remain unchanged. Add an invalid UTF-8 fixture and verify closure on failure. Hint: separate contexts, exclusive creation, no existing files.

### Exercise 4 — Strict and display-only policies (intermediate)

Design `display_preview(raw)` for at most 32 bytes. Return the strictly decoded value when valid, otherwise a replacement-decoded preview plus a Boolean warning. Input `b'A\xffB'` returns `'A\ufffdB'` and warning true; valid encoded `'A\ufffdB'` returns the same display text and warning false. Do not infer the warning from the returned string. Reject oversized input. Explain why the preview may not be used as an identity or authoritative record.

### Exercise 5 — Bounded LF framing (advanced within scope)

Accept a finite blocking UTF-8 byte stream, at most 64 bytes, LF-delimited records of at most 8 code points, at most 4 records. Empty records allowed; CR prohibited; nonempty terminal tail rejected; empty stream accepted. Decode incrementally and assemble records across fragments. Return a list only after full validation. With bytes `c3 a9 0a e0 a6 95 0a`, expect `['é', 'ক']`; with `0a`, expect `['']`. Test every split of the valid fixture, invalid UTF-8, a record too long, missing terminal LF and five empty records. Hint: scan decoded fragments, maintain bounded pending text; distinguish stream EOF from record end.

### Exercise 6 — Payload isolation (advanced within scope)

Use the existing Q1 schema as a narrow integration preview. Construct two separate valid frames using `b'Q1'`, two-byte big-endian lengths, and payloads `b'\xc3\xa9'` and `b'B'`; validate each exact payload length (≤64) and decode with a new decoder per frame. Then use a frame declaring one byte `b'\xc3'` followed by a second frame whose payload starts with `b'\xa9'`. Reject the first frame rather than merging payloads. Test wrong magic, declared length 65, and truncated input. For this exercise only, accept empty payload. This is not a change to the later project's still-to-be-selected empty policy. Hint: don't pass the entire binary header to the UTF-8 decoder. Revisit 15.02 if offsets are unclear.

## 12. Mini-project — Bounded Multilingual Line Ingestion Auditor

### 12.1 Goal and requirements

Build a small local audit component that reads finite UTF-8 text and reports safe record counts and failure categories. This is a lesson-level mini-project, not the canonical Module 15 project. It prepares for the Unicode and Binary Record Parser without replacing its Q1 contract.

Use the standard library, a private scratch workspace and synthetic byte fixtures. Implement it independently, not by copying an AI solution. No network, production input or arbitrary paths. You may reuse the guided decoder only after explaining every line and writing tests for its interface. For the advanced path, process emitted fragments incrementally rather than keeping the entire decoded string; the bounded simple solution may use the guided reader.

Functional contract:

- Caller-owned blocking binary source; strict plain UTF-8, maximum 128 delivered bytes, chunk size 1–16, no silent fallback. One excess-byte probe permitted, as in the guided reader.
- LF-delimited records; no CR, NUL or initial BOM (U+FEFF) in any record at its first position. Empty records are valid. Empty stream means zero records. Nonempty final record without LF is invalid.
- Each record maximum 16 code points, maximum 8 records; preserve each original record until its checks are complete and compute NFC comparison only for complete records. Count records changed by NFC; do not treat that count as corruption.
- Successful return: mapping with `records` (integer count), `code_points` (sum of record lengths excluding delimiters), `nfc_changed` (integer count). Failures raise a documented exception or return a separate structured failure with a stable safe category. Never expose partial success totals as final.
- Source remains caller-owned, no source changes, no raw text/hex in the audit report, no output files needed. Use local contexts for fixture creation and cleanup. Bounds limit retained state, not elapsed read time or interpreter heap size.

### 12.2 Independent fixture oracles

Use literal bytes or independently constructed fixture strings. Record each expected result before running.

| Fixture (Python notation) | Expected result |
|---|---|
| `b''` | records=0, code_points=0, nfc_changed=0 |
| `b'\n'` | records=1, code_points=0, nfc_changed=0 |
| `b'\xc3\xa9\ne\xcc\x81\n'` | records=2, code_points=3, nfc_changed=1 |
| `'বাংলা\n😀\n'.encode('utf-8')` | records=2, code_points=6, nfc_changed=0 |
| `b'OK\n\xc3'` | strict decoding failure; no success totals |
| `b'OK'` | missing LF failure |
| `b'A\r\n'` | CR policy failure |
| `b'\xef\xbb\xbfA\n'` | BOM policy failure |
| `b'A\x00\n'` | NUL policy failure |
| `b'A'*17 + b'\n'` | record length failure |
| `b'\n'*9` | record count failure |
| `b'A'*129` | input byte limit failure in the bounded complete-read variant; incremental variant may reject record size earlier |

If implementing incremental framing, multiple violated limits can be detected in a different order; document precedence. Add valid cases at exactly 128 bytes (e.g. eight records each containing fifteen ASCII `A` bytes plus LF), at exactly 16 code points in a record, and at exactly 8 records. Test chunk sizes 1–16 and a short-read adapter. Add an I/O failure after a valid prefix. Confirm no result is published after any failure. No stress payload or actual resource exhaustion is necessary.

### 12.3 Implementation plan, architecture and deliverables

1. Define input and output contracts and failure categories in a learner-owned README.
2. Implement byte reader/decoder. Prove partition independence and finalization.
3. Implement line assembler (or parse fully decoded bounded text) and semantic validation. Avoid `splitlines` if it changes the exact LF contract.
4. Compute counts; normalize complete records only to calculate `nfc_changed`. Do not modify originals or log them.
5. Write tests with literal independent oracles; include boundary and failure cases.
6. Review resource ownership, output publication and evidence. Record whether you selected bounded complete-read or incremental framing and why.

Suggested scratch files (not additions to the canonical project tree): `audit.py`, `test_audit.py`, `README.md`, and a small test evidence note. Deliver source code, tests, fixture descriptions, expected/actual counts, command output, one design decision and one known limitation. Use `python -m unittest -v test_audit` and repeat with `python -O`. A passing guided lab is not acceptance of this independent project.

Acceptance: all specified valid fixtures produce exact counts, all invalid inputs fail safely, changing the read size does not alter accepted results, no partial success is returned, source ownership and cleanup are demonstrated, and you can independently defend the bounds and normalization policy. The mini-project is complete only with actual learner execution evidence.

## 13. Knowledge assessment, mastery gate and evidence

### 13.1 Retrieval questions (answer before reading cues)

1. Why does `b'\xc3'.decode('utf-8')` fail but an incremental decoder can accept it temporarily?
2. What does an empty decoded fragment mean? How is it different from EOF?
3. What is the maximum unfinished suffix for valid UTF-8? Why isn't that the total memory cost?
4. Why is finalization necessary after the last read?
5. What is the difference between `reset` and finalization?
6. Why is a short read not a reliable EOF signal?
7. Why can `errors='ignore'` change identity or meaning?
8. Why does `len(text)` not measure encoded bytes?
9. What happens if a decoder is reused across independent binary payloads?
10. Why is per-fragment NFC not equivalent to whole-record NFC?
11. How do `newline=None` and `newline=''` differ?
12. Why does a maximum byte count not guarantee a deadline or constant memory?
13. When would a text wrapper be preferable to a manual decoder?
14. What is the ownership contract of `decode_utf8_stream`?
15. Why does a successful decoded prefix not establish whole-stream validity?

Answer cues: (1–2) state retains pending bytes; no complete scalar yet, whereas EOF is a source contract. (3) Three unfinished bytes, plus chunk/output/other buffers. (4–5) strict finalization rejects incomplete input; reset abandons state. (6) data may arrive in smaller pieces. (7) silent loss. (8) code points versus encoded units. (9) contamination across boundaries. (10) combining sequences can span fragments. (11) translation versus preserving endings. (12) time, retained records and sink have separate budgets. (13) ordinary known-encoding text files. (14) caller closes. (15) final bytes or I/O can fail. Explain with your own examples rather than memorizing these phrases.

### 13.2 Independent mastery and AI-assisted coding verification

- Reproduce the split `é` example from memory and manually trace all ten bytes of the multilingual fixture.
- Write an independent decoder function without AI and verify all single split positions plus truncated final sequences.
- Demonstrate one case where removing the finalization call produces false success. Restore the original code and retain the regression test.
- Explain why a byte limit, a code-point limit and a record limit are different, and demonstrate a case for each.
- Complete the mini-project without copying a complete solution. Review any later AI suggestions against the prewritten contract and unchanged tests; reject fabricated execution claims or test deletions.
- Explain and modify every line of your implementation without AI assistance. Add at least one new negative test with an independently derived expected result.

Proposed lesson gate: all critical safety/correctness checks above must pass, at least 12 of 15 retrieval questions answered correctly in your own words, and all independent exercise contracts demonstrated. A missing finalization check or silently dropped malformed byte cannot be averaged away by a quiz score. If blocked, return to the smallest failing example, fix, retest and teach back. This local lesson gate supplements, not replaces, the stage's actual completion policy.

### 13.3 Evidence record

Record the following for every completed exercise and the mini-project. Do not prefill observed values or claim success before running.

| Field | Your evidence |
|---|---|
| Python implementation/version and OS | Pending |
| Unicode database version (`unicodedata.unidata_version`) | Pending |
| Fixture description and synthetic data policy | Pending |
| Encoding, error policy, newline and framing contract | Pending |
| Input/output/record/chunk limits | Pending |
| Commands and test names | Pending |
| Expected versus actual output / exception | Pending |
| Cleanup and ownership observation | Pending |
| Mutation test and restored regression results | Pending |
| Independent explanation and new edge case | Pending |
| Known limitations, failed checks and remediation | Pending |

Use the applicable shared completion-evidence, code-review and test-plan templates when available. Keep raw sensitive data out of evidence. Review after one day and one week; repeat the split-character and truncated-tail demonstrations without looking at the code.

## 14. Compatibility, scope and downstream handoff

The lesson targets Python 3.13 and uses standard-library `codecs`, `io`, `unicodedata`, `pathlib`, `tempfile` and `unittest`. The taught APIs are long-established; verify the version actually installed rather than assuming every Python build or operating system behaves identically. Locale-default encoding is deliberately avoided; explicit encoding and newline policy support portable text semantics. Console rendering of Bengali or emoji may depend on fonts and terminal encoding; `ascii()` in expected outputs avoids reliance on display rendering. Internal buffer allocation, timing and OS file behavior are not portable fixed-size guarantees.

This file teaches finite blocking streams, UTF-8 decoding, explicit limits, and framing awareness. It does not implement production network timeouts, asynchronous cancellation, general Unicode segmentation, arbitrary encoding detection, compression, safe deserialization, or full protocol parsers. Module 12 owns advanced iterator and context-manager mechanics, Module 17 deeper secure coding, Module 19 concurrent I/O and Module 21 profiling. The next scheduled topic is [06 — Pickle, Marshal and Shelve Risks](../SC03-Serialization-Encoding-and-Compression-Safety/06-pickle-marshal-and-shelve-risks.md). The module project will combine the current decoder skills with the binary-layout and Unicode knowledge already developed. Do not load untrusted serialized objects merely to obtain text.
