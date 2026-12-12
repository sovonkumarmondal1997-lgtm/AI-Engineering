# 02 — Struct and Binary File Formats

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C02-Practical Python and Data Processing/`  
**Module:** `15-Bytes-Binary-Data-and-Advanced-Text-Processing/`  
**Subcategory:** `SC01-Binary-Representation-and-Binary-Formats/`  
**Scheduled position:** 60/88 in category · 02/16 in module  
**Level:** Beginner → intermediate → advanced within structured binary processing  
**Technical baseline:** Python 3.13; standard library only  
**Suggested study time:** 3–4 focused hours plus independent practice; an estimate, not a mastery deadline.

## 1. Purpose, prerequisites and learning outcomes

In File 01 you learned to represent, edit and view raw bytes. This lesson answers the next engineering question: how do we turn a sequence of bytes into meaningful, correctly typed fields, and how do we know that the sequence actually follows the expected format?

A sensor may send two numeric readings, a model artifact may begin with a format identifier, and a storage engine may store a length followed by a record. In every case the reader and writer must agree on the meaning, width, order and validity of fields. The `struct` module implements the low-level conversion, while your application must enforce the larger data contract. Without that separation a parser can run successfully and silently produce incorrect values.

By the end you should be able to:

- Calculate unsigned and signed integer ranges and interpret their byte patterns.
- Draw a layout with byte offsets, field widths, alignment and padding.
- Choose an explicit byte order for interoperable files and distinguish native layouts.
- Pack and unpack values with `struct`, including offset-based and fixed-record operations.
- Design a small versioned binary record; validate its magic, version, length, field semantics, truncation and trailing data.
- Process a blocking binary stream with bounded reads, explicit ownership and predictable failure behavior.
- Verify a parser using independently constructed fixtures, negative tests, regression tests and an independent implementation.

### 1.1 Entry diagnostic

| Prerequisite | Diagnostic | Revision if blocked |
|---|---|---|
| Computer Fundamentals: binary, hex, byte order, storage | Convert `0x0102` to decimal; explain why a file is not a Python object. | Number systems and storage fundamentals |
| C01 Module 02: numeric types, sequences, mutability | Predict `b'AB'[0]` and `b'AB'[0:1]`. | Core types and sequence operations |
| C01 Modules 03–05: loops, functions, contracts | Write a loop that accumulates a byte count; explain a precondition. | Control flow and function design |
| Module 06: validation, exceptions, cleanup | Explain why `assert` is not an external-input check. | 06.03, 06.05, 06.07–08 |
| Module 07: files, binary/text boundary, bounded reads | Explain `rb` and why `len(text)` is not necessarily its UTF-8 size. | 07.01, 07.05, 07.10 |
| Module 14: temporary files and resource helpers | Create and clean up a private temporary fixture. | 14.09, 14.18 |
| [File 01](01-bytes-bytearray-and-memoryview.md): bytes and views | Explain copy versus view and why an exported buffer may not be resized. | File 01, especially buffer lifetime |

Diagnostic cues: `0x0102 = 1 × 256 + 2 = 258`; byte indexing returns `65`, slicing returns `b'A'`. If you cannot explain these independently, revise before the guided parser. Module 09 testing and Module 12 iterator/context-manager depth are useful bridges; we use only their basic interfaces. Security Module 17 and profiling Module 21 own deeper hardening and measured performance.

### 1.2 Study method and environment

Use a private learner-owned scratch directory, not the canonical lesson directory. Check `python --version` and `python -c "import sys; print(sys.executable)"`. Use Python 3.13; on Windows `py -3.13` may be appropriate instead of `python`. No dependencies, paid service, network, GPU or real user data are required.

For each demonstration: predict output on paper → run in a separate script → modify one input → check a failure → explain the outcome without AI. Output blocks specify expected behavior; record your actual results separately. Use synthetic inputs below 1 MiB, individual record sizes below 64 KiB, and the much smaller limits stated for each exercise. Never allocate from a length field before checking its range. Do not test with genuine hostile or resource-exhausting files.

## 2. From bytes to structured data

A **binary format** is an agreement about how information is represented as bytes. A **field** is a defined part of a record, a **record** is a collection of related fields, a **header** precedes content and supplies metadata, and a **payload** is the content itself. A **schema** specifies field layout, types and semantic constraints. A **protocol** may additionally define communication rules, message sequences and failure handling.

A byte stream carries no inherent labels that identify its integers or text. The bytes `01 02` may represent two one-byte values (1, 2), one unsigned big-endian integer (258), or one little-endian integer (513). The bytes alone cannot tell us which meaning is intended.

Imagine a record representing a device ID and sample count. Each is an unsigned two-byte integer, high-order byte first:

```text
offset:       0    1    2    3
hex:         00   01   01   02
field:       | ID  |   | count |
width:         2 B       2 B
value:          1        258
```

Offsets start at zero. A field at offset 2 with width 2 occupies offsets 2 and 3; its half-open slice is `[2:4]`. If the specification contains no padding, the next offset equals the previous offset plus the previous field width. The total record size is 4 bytes, not 4 Python integers and not 4 characters. A hex dump displays two digits per byte, excluding separators.

Binary formats can be compact, fixed-offset and efficient to exchange, but they need a specification and inspection tools. Text formats such as JSON are more self-describing and human-readable, but also require parsing and validation. Neither is automatically more secure or faster in every application.

## 3. Integer representation and byte order

### 3.1 Unsigned and signed fields

A field of `w` bytes contains `8w` bits. There are `2**(8*w)` patterns. Unsigned values range from zero to `2**(8*w) - 1`. Signed two's-complement values range from `-2**(8*w-1)` to `2**(8*w-1)-1`.

| Width | Bits | Unsigned range | Signed range |
|---:|---:|---:|---:|
| 1 B | 8 | 0 to 255 | -128 to 127 |
| 2 B | 16 | 0 to 65,535 | -32,768 to 32,767 |
| 4 B | 32 | 0 to 4,294,967,295 | -2,147,483,648 to 2,147,483,647 |
| 8 B | 64 | 0 to 18,446,744,073,709,551,615 | -9,223,372,036,854,775,808 to 9,223,372,036,854,775,807 |

Python integers have arbitrary precision (subject to available resources), but a fixed-width field has a finite representable range. Converting an out-of-range value is an error, not permission to wrap it silently.

For a two-byte field, `ff fe` is unsigned 65,534. In signed two's complement the highest bit is set, so subtract `2**16 = 65,536`: the signed result is -2. To encode -2 into two bytes, compute `65,536 - 2 = 65,534`, then write `ff fe`. The same bits can therefore represent different values according to the schema.

### 3.2 Endianness

**Big-endian** places the most significant byte first; **little-endian** places the least significant byte first. This is the ordering of bytes within a multibyte field, not a reversal of the entire record or of bits within each byte.

For 258: divide by 256 → quotient 1, remainder 2. Big-endian: `01 02`; little-endian: `02 01`. If `01 02` is mistakenly read as little-endian, the value becomes `1 + 2 × 256 = 513`. This often causes a logic error without an exception.

Network byte order is big-endian for protocols that specify network order. It is not true that every file or network protocol uses it; follow the actual specification. Single-byte fields do not have a byte-order distinction.

**Demonstration 1 — calculate and verify using integer conversion**

```python
value = 258
print(value.to_bytes(2, 'big').hex())
print(value.to_bytes(2, 'little').hex())
print(int.from_bytes(bytes.fromhex('0102'), 'little'))
print((-2).to_bytes(2, 'big', signed=True).hex())
print(int.from_bytes(bytes.fromhex('fffe'), 'big', signed=True))
print(int.from_bytes(bytes.fromhex('fffe'), 'big', signed=False))
try:
    (65536).to_bytes(2, 'big')
except OverflowError:
    print('out of range')
```

Expected output:

```text
0102
0201
513
fffe
-2
65534
out of range
```

Walkthrough: `to_bytes` constructs the requested-width representation; `from_bytes` interprets it using explicit order and signedness. `signed=False` is the default. The last conversion rejects 65,536, the first impossible unsigned 16-bit value. Try zero, -32,768 and 32,767 in signed mode. Do not use a variable external width without first limiting it.

## 4. The `struct` module

`struct` is a Python standard library module for translating between Python values and layouts built from fixed-size fields. A format string is a compact layout description. Packing serializes values into bytes; unpacking interprets bytes as Python values. The format is supplied by your program, not inferred from the data. It cannot tell whether a field named `count` is an acceptable business value.

### 4.1 Format strings and field codes

The first character optionally controls byte order, width and alignment. Subsequent characters describe fields. A numeric repeat count repeats numeric fields; with `s` it specifies one fixed-width byte string. Whitespace between complete format codes is permitted, but not between a count and its code. Prefer compact explicit constants.

| Prefix | Byte order | Field sizes | Implicit alignment |
|---|---|---|---|
| `@` or omitted | Native | Native | Native |
| `=` | Native | Standard | None |
| `<` | Little-endian | Standard | None |
| `>` | Big-endian | Standard | None |
| `!` | Network (big-endian) | Standard | None |

Common codes below show **standard** sizes, not promises about native C layout:

| Code | Meaning | Width | Python value |
|---|---|---:|---|
| `b` / `B` | signed / unsigned byte | 1 | int |
| `h` / `H` | signed / unsigned short | 2 | int |
| `i` / `I` | signed / unsigned int | 4 | int |
| `l` / `L` | signed / unsigned long (standard layout) | 4 | int |
| `q` / `Q` | signed / unsigned long long | 8 | int |
| `e` / `f` / `d` | binary16 / binary32 / binary64 float | 2 / 4 / 8 | float |
| `?` | Boolean | 1 | bool on unpack |
| `c` | single-byte string | 1 | bytes of length 1 |
| `Ns` | fixed-width byte string | N | bytes of length N |
| `Np` | length-prefixed Pascal-style fixed field | N | bytes |
| `x` | one pad byte | 1 | no value |

`P` (pointer) and `n`/`N` (native size types) are native-only, unsuitable for portable file contracts. `Ns` pads shorter inputs with zero bytes or truncates longer inputs; `Np` is a specialized fixed field with a one-byte length capped at 255. Neither should be used to silently truncate unvalidated data. For `?`, packing uses truthiness; if the file demands literal 0 or 1 on input, use `B` and validate the integer. For real money, use explicitly scaled integers or another documented representation rather than assuming binary floats exactly encode decimal amounts.

### 4.2 Packing, unpacking and size calculation

**Demonstration 2 — roadmap two-field header**

```python
import struct

fmt = '>HH'
packet = struct.pack(fmt, 1, 258)
print(struct.calcsize(fmt))
print(packet.hex())
print(struct.unpack(fmt, packet))
print(struct.unpack('<HH', packet))
print(struct.pack('!HH', 1, 258) == packet)
print(struct.unpack('>H', b'\x00\x01'))
```

Expected output:

```text
4
00010102
(1, 258)
(256, 513)
True
(1,)
```

`>HH` requires exactly two unsigned 16-bit values. There is no padding, so its total width is `2+2=4`. `pack` returns a bytes value. `unpack` requires exactly the expected number of bytes and returns a tuple even for one field (`(1,)`). `calcsize` uses the same layout rules as packing. Reading with the wrong byte order is still a valid layout operation, producing wrong domain values. `!HH` and `>HH` express the same standard layout.

**Demonstration 3 — range and size failures**

```python
import struct

for value in (-1, 65536):
    try:
        struct.pack('>H', value)
    except struct.error:
        print('invalid unsigned field')
for data in (b'\x00', b'\x00\x01\x02'):
    try:
        struct.unpack('>H', data)
    except struct.error:
        print('wrong exact length')
print(struct.pack('>h', -2).hex())
```

Expected output:

```text
invalid unsigned field
invalid unsigned field
wrong exact length
wrong exact length
fffe
```

`struct.error` signals format/value/layout problems, but not all API misuse raises it (for example a non-buffer argument may raise `TypeError`). Catch only what you can handle. Validate external values with an application contract; do not replace every unexpected exception with a misleading "bad file" message. A wrong expected field count or invalid hardcoded format is usually a developer error, not a recoverable external record.

### 4.3 Mixed fields and fixed-size strings

**Demonstration 4 — record with a tag, identifier and reading**

```python
import struct

layout = struct.Struct('>2sHh')
record = layout.pack(b'T1', 258, -2)
print(layout.size)
print(record.hex(' '))
print(layout.unpack(record))
print(struct.pack('>4s', b'AB').hex())
print(struct.pack('>2s', b'ABC').hex())
print(struct.pack('>BxH', 1, 258).hex())
```

Expected output:

```text
6
54 31 01 02 ff fe
(b'T1', 258, -2)
41420000
4142
01000102
```

| Field | Offset | Size | Bytes | Value |
|---|---:|---:|---|---|
| tag | 0 | 2 | `54 31` | `b'T1'` |
| identifier | 2 | 2 | `01 02` | 258 |
| reading | 4 | 2 | `ff fe` | -2 |

`Struct` represents a reusable compiled format; `.size`, `.pack`, `.unpack`, `.pack_into`, `.unpack_from` and `.iter_unpack` use that format without repeating it. It can simplify repeated use; benchmark rather than promising a speedup. A `2s` field does not check that the tag is exactly `T1`, and it does not encode Python `str` automatically. An application that expects exactly two bytes should reject any other length *before* packing. `x` emits padding and consumes no argument; unpacking ignores that pad, so if a reserved byte must be zero, represent it as `B` and explicitly check it.

**Demonstration 5 — floating-point preview**

```python
import struct

print(struct.pack('>f', 1.5).hex())
print(struct.unpack('>f', bytes.fromhex('3fc00000')))
print(struct.pack('>d', 1.5).hex())
print(struct.unpack('>f', struct.pack('>f', 0.1))[0] == 0.1)
```

Expected output:

```text
3fc00000
(1.5,)
3ff8000000000000
False
```

The standard float codes use IEEE 754 binary formats. The sign of 1.5 is positive, its binary normalized form is `1.1 × 2**0`, and for binary32 the biased exponent is 127 with the leading fraction bit set. This yields `0x3fc00000`. A binary32 encoding of 0.1 loses precision compared with Python's usual binary64 float. For sensor readings define valid ranges, non-finite-value policy (e.g. `math.isfinite`) and tolerances; `struct` itself does not enforce them. Detailed numerical precision belongs to Modules 02 and 14.

## 5. Alignment, padding and portability

**Alignment** is a placement constraint for certain native machine types. **Padding** is extra space inserted to satisfy alignment or specified by a format. For example, assume a C layout that aligns a 4-byte integer to multiples of four. A byte at offset 0 is followed by three pad bytes; the integer begins at offset 4. A following 2-byte field might occupy offsets 8–9.

```text
Illustrative native alignment (not a universal ABI):
0       1   2   3       4   5   6   7       8   9
[B]     [ padding ]     [     I     ]       [ H ]

Explicit standard layout >BIH:
0       1   2   3   4       5   6
[B]     [     I     ]       [ H ]
```

Native C sizes and alignment depend on the interpreter build, compiler and ABI (application binary interface: rules for binary-level interoperability). Python's `struct` native automatic padding is inserted between members, not automatically at the beginning or end. A C compiler can add trailing padding to an entire struct; don't assume `struct.calcsize('@BIH')` equals `sizeof` a C struct. A zero-repeat native format code can align the end if appropriate; this requires knowledge of the actual C ABI. Standard formats do not implicitly align fields. If an external format requires padding, specify it explicitly.

**Demonstration 6 — explicit versus native formats**

```python
import struct
import sys

print(struct.calcsize('>BIH'))
print(struct.pack('>BIH', 1, 258, 3).hex())
print(struct.calcsize('=BIH'))
print(struct.calcsize('@BIH') >= sum(struct.calcsize('@' + c)
                                    for c in 'BIH'))
print(sys.byteorder in ('little', 'big'))
```

Expected output:

```text
7
01000001020003
7
True
True
```

The explicit layout has widths 1, 4 and 2, offsets 0, 1 and 5, total 7. Inspect `struct.calcsize('@BIH')`, `struct.calcsize('@BIH0I')` and `sys.byteorder` on your own system; do not hardcode their exact native outputs. `=` removes implicit padding but still uses host byte order, so it is not sufficient for a cross-endian format. For file exchange select `<` or `>` according to the specification; use `!` when network byte order is required. Native mode is useful for deliberate ABI interoperation only when matching the external native layout has been independently established.

## 6. Offset-based access and repeated fixed records

A parser often needs to interpret one field from a larger buffer. A bytes slice can materialize new data; `unpack_from` takes a byte offset into a readable buffer and avoids creating a separate slice in your code. It still creates decoded Python objects. `pack_into` writes into an existing writable buffer with sufficient space. It does not grow the buffer, and failures should not be assumed to be atomic updates. Do not publish a partially written buffer after a packing failure.

**Demonstration 7 — edit and read a bounded buffer**

```python
import struct

storage = bytearray(b'AB' + b'\x00' * 4 + b'Z')
struct.pack_into('>HH', storage, 2, 1, 258)
with memoryview(storage) as view:
    print(struct.unpack_from('>HH', view, 2))
    print(struct.unpack_from('>B', view, -1))
    print(view.nbytes)
print(storage.hex())
```

Expected output:

```text
(1, 258)
(90,)
7
4142000101025a
```

Offsets 2–5 become the packed values; the prefix `AB` and suffix `Z` remain unchanged. A negative offset counts from the end; application parsers should usually reject negative external offsets instead of inheriting this behavior. The view is released before any possible later resizing of storage. A contiguous readable buffer is needed for decoding, and a contiguous writable one for packing. For typed views, use byte-based sizes (`nbytes`) instead of assuming `len(view)` is byte length. No blanket zero-copy or zero-allocation claim is made.

| Operation | Result / required condition |
|---|---|
| `pack(fmt, *values)` | New bytes representation; values must fit |
| `unpack(fmt, data)` | Tuple; data size exactly `calcsize(fmt)` |
| `calcsize(fmt)` | Required layout size in bytes |
| `pack_into(fmt, buffer, offset, *values)` | Writes into existing buffer; sufficient writable space |
| `unpack_from(fmt, buffer, offset=0)` | Tuple; enough bytes starting at offset |
| `iter_unpack(fmt, buffer)` | Iterator of tuples; total bytes divisible by nonzero record size |
| `Struct(fmt)` | Reusable layout and methods |

**Demonstration 8 — fixed-width batch**

```python
import struct

layout = struct.Struct('>Hh')
data = bytes.fromhex('0001fffe00020100')
print(layout.size)
for row in layout.iter_unpack(data):
    print(row)
try:
    list(layout.iter_unpack(data + b'\x00'))
except struct.error:
    print('partial fixed record')
```

Expected output:

```text
4
(1, -2)
(2, 256)
partial fixed record
```

The second record starts at offset 4. Dividing 8 bytes by 4 yields two records; 9 bytes leaves a remainder. The iterator lazily creates tuples, but the supplied buffer is already in memory. Do not resize or mutate a borrowed buffer during iteration. For very large files, read bounded record batches, handle partial reads, and carry only bounded incomplete data. Do not use `iter_unpack` for variable-length frames. The full iterator lifetime and mmap integration belong to later lessons.

## 7. Designing an explicit binary file format

A file format is more than a struct format string. It also needs field names, byte order, version rules, payload encoding, allowable values, maximum sizes, framing, and a policy for malformed content. Choose the format before implementing the parser.

### 7.1 Lesson-local teaching format: BR version 1

This format is a small demonstration, **not the module project's Q1 format**. The roadmap's eventual project uses `Q1`, a big-endian unsigned 16-bit length and UTF-8 payload up to 64 bytes; that design remains intact. Here we deliberately add a separate version and reserved flags field to practise explicit header validation.

One file contains exactly one BR record. Header layout: `>2sBBH`.

| Field | Offset | Width | Type | Allowed value |
|---|---:|---:|---|---|
| magic | 0 | 2 | bytes | `b'BR'` |
| version | 2 | 1 | uint8 | 1 |
| flags | 3 | 1 | uint8 | 0 (reserved) |
| length | 4 | 2 | uint16 | 0 through 64 |
| payload | 6 | length | bytes | opaque binary bytes |

`magic` helps identify a candidate format; it is not authentication. The version determines the layout contract; unknown versions are rejected, not guessed. In version 1 the reserved field must be zero. The payload may be empty; all byte values are permitted. No trailing bytes are allowed. No checksum, authentication, encryption, compression or text decoding is part of BR. Adding any of these requires a new explicit contract and security review.

Header width `2+1+1+2=6`. Maximum total frame width `6+64=70`. For payload `00 ff 41` (three bytes), the expected fixture is:

```text
offset:       0  1 | 2 | 3 | 4  5 | 6  7  8
hex:         42 52 |01 |00 |00 03 |00 ff 41
meaning:       BR  |v1 |flag| len  | payload
```

Total 9 bytes. Field offsets are counted in bytes, not hex digits. The encoded length is a count of *payload* bytes; it does not include the header. For a hypothetical UTF-8 payload `é`, the byte length is 2 (`c3 a9`), not the number of code points (1). This format leaves the content opaque; only a separately declared text field should be decoded. Unicode normalization and stream decoding are owned by Files 03 and 09.

### 7.2 Validation order and error policy

```text
Read exactly the fixed header (6 B) or reject
              |
Decode using constant layout >2sBBH
              |
Check magic, supported version, reserved flags
              |
Check declared length <= 64 before payload read
              |
Read exactly that length, reject premature EOF
              |
Read one byte to reject trailing content
              |
Return validated immutable payload
```

For an already-owned immutable byte buffer, check actual total size against `header_size + declared_length` before slicing. For a blocking stream, read at most the needed bytes in a loop; the last one-byte probe tests EOF for the one-record contract. On a live network connection that probe could block waiting for EOF: do not apply this file parser directly to sockets. Network framing, timeouts and deadlines require a separate protocol. The stream may be malformed, but the stream *object* is assumed to obey its Python read contract. Never accept arbitrary executable objects as untrusted data.

If header length is wrong, framing is no longer trustworthy. Fail the file instead of scanning blindly for the next magic sequence, which might be part of the payload. For a trusted single-record file a trailing byte is an error. Multi-record formats would have a different EOF policy. Error messages should be stable and identify a category, not echo raw payloads. OS errors should remain distinguishable from format errors.

## 8. Guided implementation: bounded binary record reader and writer

### 8.1 Exercise contract

**Difficulty:** Intermediate. **Goal:** implement the BR layout and prove that malformed bytes are rejected before a payload is returned. **Prerequisites:** Sections 2–7, `with`, functions, bytes and exceptions. **Tools:** Python 3.13, `struct`, `io`, `pathlib`, `tempfile`, `unittest`; no third-party packages. The stream is a trusted blocking binary file-like object, opened at the beginning of one record by the caller. It contains untrusted byte data. The parser consumes the record and its EOF probe but does not close the stream. The writer accepts exactly immutable `bytes`, length 0–64, and returns an immutable complete record. It rejects other types with `TypeError`, oversized payloads with `ValueError`. The reader raises `RecordError` (a domain-specific `ValueError` subclass) for invalid framing; external I/O errors propagate. No partial result is returned on failure.

First draw the byte map. Calculate expected output for the three-byte fixture without running the writer. Define a reusable header format; use explicit validations before reading or allocating the payload. Build an exact-read helper because a blocking stream may produce short reads before reaching EOF. Limit this helper to 64 bytes; the header is only six. On each iteration, the number of bytes still required decreases. A zero return before completion signals truncation. A return of `None` is not EOF; nonblocking streams are out of scope. This exercise's helper raises `TypeError` when the stream violates the assumed bytes-returning contract. It cannot constrain an arbitrary malicious Python object's execution or allocations.

Save the following as `br_record.py` in your scratch workspace.

```python
import struct
from pathlib import Path
from tempfile import TemporaryDirectory

HEADER = struct.Struct('>2sBBH')
MAGIC = b'BR'
VERSION = 1
MAX_PAYLOAD = 64


class RecordError(ValueError):
    """Invalid BR record framing or header."""


def encode_record(payload):
    if type(payload) is not bytes:
        raise TypeError('payload must be bytes')
    if len(payload) > MAX_PAYLOAD:
        raise ValueError('payload exceeds limit')
    return HEADER.pack(MAGIC, VERSION, 0, len(payload)) + payload


def read_exact(stream, size):
    if type(size) is not int or not 0 <= size <= MAX_PAYLOAD:
        raise ValueError('invalid read size')
    data = bytearray()
    while len(data) < size:
        remaining = size - len(data)
        chunk = stream.read(remaining)
        if type(chunk) is not bytes or len(chunk) > remaining:
            raise TypeError('invalid blocking binary stream response')
        if not chunk:
            raise RecordError('truncated record')
        data.extend(chunk)
    return bytes(data)


def read_record(stream):
    raw_header = read_exact(stream, HEADER.size)
    magic, version, flags, length = HEADER.unpack(raw_header)
    if magic != MAGIC:
        raise RecordError('wrong magic')
    if version != VERSION:
        raise RecordError('unsupported version')
    if flags != 0:
        raise RecordError('invalid reserved flags')
    if length > MAX_PAYLOAD:
        raise RecordError('payload exceeds limit')
    payload = read_exact(stream, length)
    tail = stream.read(1)
    if type(tail) is not bytes or len(tail) > 1:
        raise TypeError('invalid blocking binary stream response')
    if tail:
        raise RecordError('trailing data')
    return payload


def main():
    with TemporaryDirectory() as directory:
        path = Path(directory) / 'sample.br'
        encoded = encode_record(b'\x00\xffA')
        with path.open('xb') as handle:
            handle.write(encoded)
        with path.open('rb') as handle:
            payload = read_record(handle)
        print(encoded.hex())
        print(payload.hex())
        print(handle.closed)


if __name__ == '__main__':
    main()
```

Expected output from `python br_record.py`:

```text
42520100000300ff41
00ff41
True
```

### 8.2 Execution trace and invariants

| Step | Operation | Position after step | Outcome |
|---|---|---:|---|
| 1 | read 6-byte header | 6 | `42 52 01 00 00 03` |
| 2 | unpack and validate | 6 | magic BR, version 1, flags 0, length 3 |
| 3 | read 3-byte payload | 9 | `00 ff 41` |
| 4 | read 1-byte EOF probe | 9 | empty bytes; exact frame accepted |
| 5 | return and leave file context | closed | immutable payload remains usable |

For a stream that yields at most two bytes per read, the header loop observes lengths 2, 4, 6; the payload loop observes 2, 3. An empty payload requires no payload read, but still requires the EOF check. The maximum accepted frame is 70 bytes; on a rejected trailing-data input the parser reads at most 71 bytes (at the Python stream interface). Underlying buffered I/O can prefetch more than the application requests. The implementation bounds requested reads and application-owned working storage, not OS caches, arbitrary stream implementations or total process memory. The temporary directory owns the file; `xb` refuses to overwrite an existing path. Leaving the file context closes the handle even on an ordinary exception. The temporary directory is removed on normal context exit and ordinary exceptions; abrupt process termination may leave artifacts. `read_record` does not attempt to seek back after failure: the caller must discard or explicitly reposition the stream if allowed.

### 8.3 Independent variation and hints

Before reading the tests, modify only a scratch copy to implement a bytes-buffer reader using `HEADER.unpack_from`, rejecting if `len(data) != HEADER.size + length` before slicing. Accept exact `bytes` only to avoid a concurrently mutable input. Keep the same `RecordError` categories. Hint 1: check minimum header size first. Hint 2: apply the header validations in the same order. Hint 3: distinguish shorter and longer total lengths. Compare independently constructed hex fixtures, not just the output of your encoder. Verify both readers agree on valid and invalid data. If your implementation allocates or slices before checking the length, change it. Deliver code, expected/actual output, the tests below adapted for the second reader, and a short explanation of why the stream interface and buffer interface have different ownership rules.

### 8.4 Automated verification

Save the next script as `test_br_record.py` beside `br_record.py`. `unittest` is included in Python. A test method uses `self.assertEqual` to compare actual and expected values, and `self.assertRaisesRegex` to verify a specific failure. Unlike a bare `assert` in application code, these test methods are ordinary method calls. Run `python -m unittest -v test_br_record` and `python -O -m unittest -v test_br_record`. Do not treat the test count alone as proof: inspect every expected value and reason.

```python
import io
import struct
import unittest
from pathlib import Path
from tempfile import TemporaryDirectory

from br_record import HEADER, RecordError, encode_record, read_exact, read_record


class ShortReader(io.BytesIO):
    def read(self, size=-1):
        if size < 0:
            raise RuntimeError('unbounded read')
        return super().read(min(size, 2))


class TrackingReader(io.BytesIO):
    def __init__(self, data):
        super().__init__(data)
        self.requests = []

    def read(self, size=-1):
        self.requests.append(size)
        if not 0 <= size <= 64:
            raise RuntimeError('unbounded read')
        return super().read(size)


class BrokenReader:
    def read(self, size):
        raise OSError('synthetic I/O failure')


class TestBR(unittest.TestCase):
    def test_known_answer(self):
        fixture = bytes.fromhex('42520100000300ff41')
        self.assertEqual(HEADER.size, 6)
        self.assertEqual(encode_record(b'\x00\xffA'), fixture)
        with io.BytesIO(fixture) as stream:
            self.assertEqual(read_record(stream), b'\x00\xffA')
            self.assertFalse(stream.closed)
        self.assertTrue(stream.closed)

    def test_empty_and_maximum(self):
        for payload in (b'', bytes(range(64))):
            with self.subTest(length=len(payload)):
                with io.BytesIO(encode_record(payload)) as stream:
                    self.assertEqual(read_record(stream), payload)

    def test_writer_invalid_input(self):
        with self.assertRaises(TypeError):
            encode_record('abc')
        with self.assertRaises(TypeError):
            encode_record(bytearray(b'a'))
        with self.assertRaisesRegex(ValueError, 'exceeds limit'):
            encode_record(b'x' * 65)

    def test_header_errors(self):
        cases = [('585201000000', 'wrong magic'),
                 ('425202000000', 'unsupported version'),
                 ('425201010000', 'invalid reserved flags')]
        for hex_data, message in cases:
            with self.subTest(message=message):
                with TrackingReader(bytes.fromhex(hex_data)) as stream:
                    with self.assertRaisesRegex(RecordError, message):
                        read_record(stream)
                    self.assertEqual(stream.requests, [6])

    def test_oversize_precedes_payload_read(self):
        for length_hex in ('0041', 'ffff'):
            with TrackingReader(bytes.fromhex('42520100' + length_hex)) as stream:
                with self.assertRaisesRegex(RecordError, 'exceeds limit'):
                    read_record(stream)
                self.assertEqual(stream.requests, [6])
                self.assertEqual(stream.tell(), 6)

    def test_every_truncation(self):
        fixture = bytes.fromhex('42520100000300ff41')
        for end in range(len(fixture)):
            with self.subTest(end=end):
                with io.BytesIO(fixture[:end]) as stream:
                    with self.assertRaisesRegex(RecordError, 'truncated'):
                        read_record(stream)

    def test_trailing_data(self):
        with TrackingReader(bytes.fromhex('425201000000ff')) as stream:
            with self.assertRaisesRegex(RecordError, 'trailing data'):
                read_record(stream)
            self.assertEqual(stream.requests, [6, 1])

    def test_short_reads(self):
        fixture = bytes.fromhex('42520100000300ff41')
        with ShortReader(fixture) as stream:
            self.assertEqual(read_record(stream), b'\x00\xffA')

    def test_io_failure_propagates(self):
        with self.assertRaisesRegex(OSError, 'synthetic I/O failure'):
            read_record(BrokenReader())

    def test_invalid_read_size(self):
        with TrackingReader(b'') as stream:
            for size in (-1, 65, True, 1.5):
                with self.subTest(size=size):
                    with self.assertRaises(ValueError):
                        read_exact(stream, size)
            self.assertEqual(stream.requests, [])

    def test_cleanup_on_failure(self):
        with TemporaryDirectory() as directory:
            path = Path(directory) / 'bad.br'
            with path.open('xb') as handle:
                handle.write(b'B')
            with self.assertRaises(RecordError):
                with path.open('rb') as handle:
                    read_record(handle)
            self.assertTrue(handle.closed)
        self.assertFalse(Path(directory).exists())

    def test_format_layout(self):
        self.assertEqual(struct.calcsize('>BIH'), 7)
        self.assertEqual(struct.pack('>BIH', 1, 258, 3),
                         bytes.fromhex('01000001020003'))


if __name__ == '__main__':
    unittest.main()
```

Expected result: 12 test methods pass, including subtests for truncation and invalid sizes. Your exact elapsed time varies. Tests use independent literal bytes for the main oracle; a writer and reader that both use the wrong byte order can still round-trip, so round-trip testing alone is inadequate. The tracking stream checks that oversized lengths do not trigger payload reads. The short reader tests exact-read logic; it does not replace the real temporary-file cleanup test. The deliberately broken reader confirms I/O failure is not misclassified as a data error. For an extra negative case, implement a tiny stream returning `None` and show that it violates the blocking contract, not that it reached EOF.

Acceptance: expected fixture matches exactly; empty and 64-byte payloads work; 65 and 65,535-byte declarations fail before payload read; every truncated prefix, unsupported version, reserved flag and trailing byte is rejected; all tests pass in normal and optimized mode; acquired resources close, and no external files or credentials are used. Deliver the two scratch scripts, command/output transcripts, a hand-drawn byte map and independent variation. Demonstrate that the independent implementation does not rely on encoder output as its sole oracle.

## 9. Resource efficiency and engineering trade-offs

### 9.1 Costs and assumptions

Let `n` be the number of bytes of an input already in memory, `k` the selected record width, `r` the number of records and `L` the maximum permitted payload. Assume fixed small format strings and conventional contiguous buffers. The following are useful cost models, not documented universal performance guarantees.

| Approach | Work | Extra application storage / trade-off |
|---|---|---|
| Decode a fixed header | O(1) for fixed width | Fixed output tuple; no need to read entire file |
| `unpack(fmt, data[offset:offset+k])` | O(k) for copied slice and conversion | May allocate a slice plus results |
| `unpack_from(fmt, data, offset)` | O(k) for conversion | Avoids separate slice; still allocates Python results |
| Iterate fixed records | O(r × k), O(r) if k fixed | One result at a time if not accumulated; input buffer remains retained |
| `list(iter_unpack(...))` | O(r × k) | O(r) tuples for fixed-size records |
| Bounded exact reader for one record | O(L) worst-case payload work | O(L) bytearray, immutable result and temporary chunk; header fixed |
| Full file read | O(n) | O(n) for the input representation, plus decoded results |

A length-limited parser prevents one declared field from causing arbitrary application allocation. It does not guarantee overall system safety: a huge number of tiny records, blocking I/O, slow storage, concurrent requests and retained results can exhaust resources. If you extend to multiple records, bound total input bytes, count, processing duration and accumulated output; require positive progress and document EOF between records. A wall-clock timeout needs enforcement at the I/O or process boundary, not just a check after a blocking read. An immutable snapshot may be worth a copy when a shared buffer could change; use views only with a documented lifetime and mutation policy. Memory mapping and performance measurement are deferred to File 08 and Module 21.

### 9.2 File-format design decisions

| Decision | Benefit | Trade-off |
|---|---|---|
| Fixed fields | Simple offsets and validation | Limited width, less flexible evolution |
| Length-prefixed payload | Handles variable content | Needs explicit size bounds and truncation handling |
| Version in header | Predictable compatibility decisions | Must maintain version-specific contracts |
| Reserved byte validation | Rejects unknown semantics | Future extensions need explicit version policy |
| Strict one-record EOF | Detects extra bytes and wrong framing | Cannot directly serve persistent streams or concatenated frames |
| Explicit byte order | Portable format | Native ABI exchange needs separate treatment |
| Magic field | Quick format identification | Does not prove integrity, authenticity or safety |
| Immutable payload output | Caller can retain without shared-buffer mutations | Copies may be necessary |

A format version is not the Python runtime version. Do not silently change a field width, byte order, payload encoding or units while retaining the same format version. Plan migration explicitly; write known-answer fixtures for every supported version and reject unsupported ones. A format may be syntactically valid but contain a negative quantity, impossible timestamp, or unsupported flags: semantic checks belong to the domain layer. Separate byte framing, semantic conversion and downstream business logic. Avoid writing output until all required validation has passed; if publishing files, follow the safe temporary-output and authorized-replacement policy from Module 07. This lesson does not claim crash durability or transactional file writes.

### 9.3 Real-world applications

| Engineering area | Application | What the engineer must verify |
|---|---|---|
| Backend / network | Decode length-prefixed messages | Framing, short reads, byte order, timeouts and bounds |
| Data engineering | Parse telemetry or legacy binary records | Schema version, field units, malformed-record policy |
| DevOps / SRE | Inspect binary diagnostic artifacts | Safe file access, bounded reading, redacted errors |
| ML engineering | Read feature records or numeric samples | Element type, byte order, shape, units and valid values |
| MLOps | Inspect artifact metadata before loading | Supported format, size limits and trusted provenance |
| Generative AI | Process audio/image bytes or model artifact headers | Correct codec/format library; no guessing from magic alone |
| Agentic AI | Receive structured tool output or attachments | Treat data as untrusted; reject invalid lengths and avoid arbitrary deserialization |
| AI infrastructure | Inspect fixed metadata or buffer transfers | Ownership, portability, measured copying and latency costs |

Use `struct` for small known layouts, not as a replacement for full format implementations (e.g. image codecs, columnar data or model serialization). Real formats can include nested fields, checksums, indexes and compression. Use supported format libraries and specifications rather than reverse-engineering by trial and error. Revisit security in Module 17, standard-library hashing in 14.12, and unsafe serialization in File 06. A checksum detects some accidental corruption; authentication requires a suitable authenticated scheme and trusted key or provenance. Neither is implemented in the teaching format.

## 10. Systematic debugging

When a parser fails, inspect the smallest authorized fixture, not a production payload. Record the expected layout, actual byte count, expected versus actual offset, safe error category, Python version and exact command. Verify the known-answer fixture independently, then reproduce the failing case and change one variable at a time. Do not log raw confidential buffers or infer a codec from arbitrary bytes.

| Symptom | Likely cause | Investigation and correction |
|---|---|---|
| `struct.error` during unpack | Too few or too many bytes | Compare `calcsize` with actual byte size; use correct exact or offset API |
| Plausible wrong numeric value | Wrong byte order or signedness | Compare `01 02` in both orders; inspect known-answer fixture |
| Unexpected native size | ABI alignment/padding | Compare `@`, `=`, `>` sizes; use explicit external format |
| Truncated tag | `Ns` silently shortened input | Validate exact tag length before packing |
| Buffer write failure | Read-only, noncontiguous or insufficient buffer | Inspect capacity/writability; use fixed valid offset |
| `BufferError` during resize | Live exported view/iterator | End iterator/view lifetime before resizing |
| Valid header, truncated payload | Declared size exceeds bytes received | Exact-read loop; reject unexpected EOF |
| Parser hangs on EOF check | Applied file contract to persistent stream | Use a separate bounded message protocol |
| Tests pass but external fixture fails | Encoder and decoder share same bug | Use independently authored literal bytes |
| Large memory use despite iterator | Retained input or result accumulation | Bound input, process incrementally and measure |

**Debugging task (guided):** take the known bytes `00 01 01 02`. Predict values under `>HH`, `<HH`, and `>hH`. Change the expected schema to `>HB` and identify why exact `unpack` fails on a four-byte input. Do not "fix" it by ignoring bytes unless the specification actually permits an additional field. Expected reasoning: big-endian unsigned gives `(1,258)`; little gives `(256,513)`; signed first field still gives 1; `>HB` requires three bytes. A correctly sized prefix is not proof of a valid complete record.

## 11. Independent programming exercises

Use Python 3.13 and standard library only, with synthetic bytes in a private scratch workspace. Each exercise requires you to write code without AI, predict fixture bytes, record execution and negative cases, then explain design decisions. Deliver a script plus tests (or a separate `unittest` file), byte layout, commands and expected/actual evidence. For every function validate the stated contract explicitly; reserve test assertions for tests. The exercises grow in difficulty and intentionally withhold complete solutions. Stop on failed checks, correct and rerun regression cases. No external endpoints, real sensitive data or unrestricted file access; all acquired handles must close. Complexity estimates below concern application-owned extra storage; never claim production throughput without measurement.

### Exercise 1 — Integer representation inspector (beginner)

**Objective and prerequisite:** Sections 2–3; demonstrate signed and unsigned interpretation. **Problem:** implement `inspect_word(raw)` accepting exactly immutable `bytes` of length 2; return a tuple `(unsigned_big, signed_big, unsigned_little, signed_little)`. Reject wrong types with `TypeError` and wrong width with `ValueError`. Use `int.from_bytes`; no format guessing.

| Fixture hex | Expected result |
|---|---|
| `0102` | `(258, 258, 513, 513)` |
| `fffe` | `(65534, -2, 65279, -257)` |
| `0000` | `(0, 0, 0, 0)` |
| `8000` | `(32768, -32768, 128, 128)` |
| `ff`, `000000` | `ValueError` |

Hint: calculate unsigned first, then use `signed=True` and compare. Trace each byte weight on paper. Include `b'\xff\xff'` and a wrong type in tests. The function is fixed-width O(1); no file resources. Acceptance: all cases match and you can derive -257 without Python. Debug wrong results by checking byte order, not by changing the expected values.

### Exercise 2 — Portable telemetry record (beginner/intermediate)

**Objective and prerequisite:** Sections 4–5; use a fixed layout and validate semantic ranges. Design a writer and reader for `>HhB`: device ID (1–65,535), temperature in tenths of a degree Celsius (-500 through 1500), status (0 or 1). Accept exact `int` values, rejecting bool; reader accepts exact `bytes`. Wrong types → `TypeError`; wrong size or domain values → `ValueError`. No trailing bytes. Return a tuple from the reader and bytes from the writer.

Known answer: ID 258, temperature -25 (i.e. -2.5 °C), status 1 → `0102ffe701`. The fields start at 0, 2 and 4; width is 5. Test minimum/maximum values, device 0, temperature -501, status 2, truncated data, extra byte and wrong types. Hint: write validation shared by writer and reader; use `Struct.size`; represent temperature as integer, not a float. Complexity is constant per record. Acceptance: independently derived fixture matches exactly; out-of-domain but structurally valid bytes are rejected. Explain why `struct` accepts some values that this application forbids.

### Exercise 3 — In-place field update (intermediate)

**Objective and prerequisite:** File 01 and Section 6; update without replacing the whole buffer. Implement `set_status(storage, offset, status)` on an exact `bytearray` containing one or more Exercise 2 records, with total length at most 320 bytes and divisible by 5. `offset` must be an exact integer (not bool), nonnegative, aligned to a record start, and leave five bytes in bounds. `status` must be exact int 0 or 1. Reject wrong types with `TypeError`, contract violations with `ValueError`. Validate the target record's current semantic values first. Return `None`; failure on validation leaves storage unchanged. Do not resize. Use `unpack_from` and `pack_into('>B', ...)` at `offset+4`.

Example: `0102ffe7010001000000`, offset 0, status 0 → `0102ffe7000001000000`. Test the second record, empty buffer, offset -1, offset 1, offset 10, status 2 and invalid current status. Include an existing `memoryview` of the storage in a success case and release it. Hint: snapshot tiny test buffers before negative calls and compare; in the implementation inspect only the target record. Time/space O(1) with these fixed widths; a live writable alias is not a concurrency lock. Acceptance: only the status byte changes; rejected requests leave the buffer identical. Explain why an unchecked negative offset would be dangerous.

### Exercise 4 — Fixed-width batch summary (intermediate)

**Objective and prerequisite:** Section 6 and Exercise 2. Accept exact `bytes` at most 320 bytes, divisible by 5. Decode Exercise 2 records with `Struct.iter_unpack`, validate semantics, return `(count, minimum_temperature, maximum_temperature)`. Empty input returns `(0, None, None)`. Reject wrong types with `TypeError`, wrong sizes and invalid fields with `ValueError`. Do not return partially computed summaries on invalid data.

Example: `0102ffe7010001000000` → `(2, -25, 0)`. Test empty, one, 64 records, 65 records, invalid status in the final record and a one-byte remainder. Hint: track minimum/maximum incrementally without materializing a list. Trace the accumulator after each row. Time O(r), additional summary state O(1); input buffer retained. Acceptance: result matches independently calculated extrema, and no retained decoded list. Discuss why a batch-size cap still matters for an iterator.

### Exercise 5 — Q1 framing preview (intermediate/advanced)

**Objective and prerequisite:** Section 7–8, encoding awareness from 07.05 and 15.01. Implement a bytes-only reader and writer for the framing portion of the module project's Q1 layout: magic `b'Q1'`, unsigned 16-bit big-endian payload byte length, at most 64 payload bytes, exactly one frame. Use `>2sH`; return opaque bytes here, leaving Unicode processing to the module project. Empty payload is accepted for this preview. Wrong types → `TypeError`; invalid framing → `ValueError` or a documented subclass. No trailing bytes. Example `5131000365cc81` → `65cc81` (three bytes; text interpretation deferred). Check `51310000`, `51310041`, `5131000365cc`, wrong magic and an extra byte. Hint: compute header size 4, compare actual length to `4+declared` before slicing. Time/space O(L) for bounded payload; do not allocate from declared lengths before validation. Acceptance: every truncation and oversize declaration rejected, exact valid fixture returned. Explain why the lesson's BR layout is not the same format as Q1.

### Exercise 6 — Multi-record bounded stream (advanced within scope)

**Objective and prerequisite:** Guided BR parser, Module 07 streaming and basic iterator knowledge. Implement a separate function that reads zero or more concatenated BR frames from a trusted blocking file stream. Return a record count and total payload byte count, not a list. Limit count to 10 and total frame bytes to 700; enforce both before reading a payload beyond the allowed budget. EOF before any byte of a new header is normal; EOF partway through a header or payload is invalid. Validate all header fields and stop at the first invalid frame; never search for magic to resynchronize. Do not call the single-record reader unchanged because it expects EOF after each frame. The caller owns the stream. Return no summary if framing fails. `RecordError` for malformed input or exceeded limits; I/O failures propagate.

Example: concatenating `42520100000141` and `425201000000` gives count 2, total payload 1. An empty stream yields `(0, 0)`. Test exactly 10 maximal frames, an eleventh header/record (reject), every partial header length 1–5, incomplete payload, and short reads. To distinguish exactly 10 frames followed by EOF from an eleventh, permit a one-byte boundary probe; similarly a maximum-byte stream may use one excess-detection byte, not an unbounded read. Count all bytes consumed; do not return success on extra data. Hint 1: first read one byte, then exact-read the remaining five if present. Hint 2: keep counters and check limits before payload read. Hint 3: each accepted frame consumes at least six bytes. Time O(total processed bytes), extra storage O(max record size), fixed counters. Acceptance: no more than the documented maximum plus an excess probe is read at the application interface; no unbounded reads, all negative tests pass, and caller retains cleanup responsibility. Explain the difference between file EOF and network message boundaries.

## 12. Lesson mini-project — Binary fixture verifier

This is a lesson-sized project, not the canonical module project. It prepares you for the actual Unicode and binary record parser without implementing the later Unicode, compression or memory-mapping lessons. Build a local utility that inspects synthetic files containing Exercise 2 telemetry records, rejects malformed inputs and returns a trustworthy summary.

**Context:** A data ingestion engineer receives small batches from a known telemetry device. An incorrect signedness or partial record could corrupt downstream features. The engineer needs a reproducible verifier before handing data to a pipeline.

**Requirements and architecture:** Python 3.13 standard library, no external services. Use three logical functions in one scratch module if preferred: `decode_record` (fixed layout and validation), `summarize_stream` (bounded input and aggregation), and `inspect_file` (owned file context). Keep data-processing logic separate from file opening. Use only a private temporary directory and synthetic names chosen by the program. Do not accept arbitrary external paths. Choose a fixed record width of 5 bytes (`>HhB`); maximum 64 records, 320 accepted bytes; one extra byte may be consumed to detect oversize. Require at least one record for this project. Return a dictionary with count, minimum temperature in tenths, maximum temperature in tenths, and number of status-1 records. No partial summary on error. Reject malformed size and domain fields using a documented `ValueError` subclass or `ValueError`; allow I/O errors to propagate. No persistence or database needed.

```text
synthetic fixture -> context-managed binary file -> bounded record reader
       -> validate each record -> incremental summary -> return on valid EOF
       -> reject with stable error on invalid framing/fields
```

**Implementation guidance:** First write a format table and independent hex fixtures. Reuse your Exercise 2 decoder only after its tests pass. Implement a blocking exact-read helper that distinguishes empty EOF at a record boundary from partial EOF. Accumulate counters without retaining rows. At the 64-record limit, probe one byte and reject if present. Test using real local fixtures and a short-read test double. Keep the parser independent of the filesystem; the caller that opens the file owns the handle. Document configuration constants; do not accept unchecked user-supplied limits. Write a learner-created `README.md`, `telemetry_verify.py` and `test_telemetry_verify.py` in the scratch workspace, not in the canonical curriculum tree.

| Test fixture | Expected outcome |
|---|---|
| `0102ffe7010001000000` | `{'count': 2, 'min_temperature': -25, 'max_temperature': 0, 'status_one': 1}` |
| 64 valid records | Accepted, count 64 |
| Empty input | Reject |
| One valid record plus 1–4 bytes | Reject partial record |
| 65 valid records | Reject on one-byte excess probe |
| Device ID zero, status 2, temperature out of range | Reject even if layout is complete |
| Missing fixture | `FileNotFoundError` propagated |
| Synthetic short reads | Same result as ordinary stream |
| Synthetic I/O exception | Failure propagated, owned resources closed |

**Non-functional requirements:** O(number of bytes read) work, O(1) additional application storage with a fixed five-byte record and counters; no claim about underlying buffers or OS caches. No raw confidential data in diagnostics; no credentials, networking or third-party dependency. Use only bounded test fixtures, no resource-exhaustion attempts. Temporary outputs must be cleaned on ordinary failure. Record version, interpreter path, test command, input hex, expected/actual results and outstanding limitations. A production verifier would need real schema governance, authorization, operational monitoring, timeouts and measured capacity; this exercise does not establish those capabilities.

**Deliverables and mastery:** Independent code, tests, README with contract/format map and commands, and evidence table. Acceptance requires all cases above, correct known-answer calculations, source input unchanged, no unbounded read, no partial result, and cleanup on failure. Defend why the record width is 5 and why a maximum length is still required for a fixed-record stream. Demonstrate one changed fixture without consulting AI or copying the guided BR implementation unchanged.

## 13. Knowledge assessment and mastery verification

Answer independently before looking at the cues. Explain rather than memorize.

1. Why can `01 02` represent both 258 and 513?
2. Derive the signed and unsigned ranges for 16 bits.
3. What is the size of `>2sBBH`, and where is its length field?
4. Why does `struct.unpack('>H', b'\x00\x01\x02')` fail but `unpack_from` succeed at offset 0?
5. Why is `=I` not a portable cross-endian format?
6. Why can `@BIH` differ in size from `>BIH`?
7. What risk exists when packing a 3-byte string with `2s`?
8. Why does an immutable `bytes` snapshot sometimes make sense even if a view is available?
9. Why should the maximum payload be checked before reading it?
10. What is the difference between a valid magic value and trusted provenance?
11. How can a round-trip test miss an endian bug?
12. Why does a short read not necessarily mean EOF?
13. Why is a one-byte trailing-data check appropriate for BR files but not for a live network connection?
14. What storage remains in memory when you use `iter_unpack`?
15. How would you make a multi-record stream bounded in count, bytes and duration?

<details>
<summary>Answer cues — open only after attempting</summary>

1. Different byte weights according to byte order. 2. 0–65,535 and -32,768–32,767. 3. Six bytes; offset 4, width 2. 4. Exact total size versus sufficient suffix size. 5. Native byte order remains. 6. Native sizes and implicit alignment padding. 7. Truncation may silently change data. 8. Stable independent ownership and reduced aliasing risk. 9. Prevent unchecked read/allocation and reject an invalid contract before touching the body. 10. Magic identifies a candidate layout, not a trusted producer. 11. Both directions can agree on the same incorrect order. 12. Blocking stream may deliver fewer bytes before EOF; accumulate until requested length or empty bytes. 13. A persistent connection may not close at the message boundary. 14. The original buffer and current/retained output tuples. 15. Explicit caps, positive progress, bounded output and I/O-level deadline or cancellation; don't rely on a post-read clock check alone.

</details>

### 13.1 AI-assisted coding verification

Complete the exercises and key tests independently first. If you later ask an AI coding assistant for a review, compare its proposed patch with your contract and fixtures. Reject changes that use native endianness, remove maximum-length checks, silently ignore trailing bytes, weaken negative tests, replace real file checks with mocks, or replace runtime validation with bare assertions. Never supply secrets or private files. Test a held-back synthetic fixture whose expected bytes you derived independently. Introduce a deliberate endian or length bug in a scratch copy and prove that your test suite detects it; restore correct code and rerun. Explain every accepted change without AI, including what bytes are read, when buffers are allocated, and who closes the file.

### 13.2 Completion evidence

| Evidence item | Your record |
|---|---|
| Interpreter and OS | Not recorded yet |
| Known-answer hex and manual derivation | Not recorded yet |
| Exact run/test commands | Not recorded yet |
| Expected versus actual result | Not recorded yet |
| Normal / boundary / negative / cleanup checks | Not recorded yet |
| Independent reader and variation | Not recorded yet |
| Held-back test and deliberate bug detection | Not recorded yet |
| Limitations and remediation | Not recorded yet |

Mark completion only after you can calculate field widths and offsets without Python, select the right byte order, demonstrate exact header/payload validation including a read-before-cap regression test, run the automated tests in normal and optimized mode, implement at least Exercises 1–5 independently, and explain the multi-frame extension and mini-project trade-offs. Complete Exercise 6 and the mini-project to demonstrate bounded stream competence. Any failed critical safety or correctness check blocks mastery; do not average it away. Revisit the relevant section, rerun failure and regression tests, then teach back the mechanism. These are lesson-local checks, not a replacement for the module or stage completion gate.

## 14. Compatibility, boundaries and next lesson

Python 3.13 supports the APIs used here; `iter_unpack` has existed since Python 3.4, the `e` half-precision code since 3.6. Native format sizes, alignment and `sys.byteorder` vary by build. The explicit layouts in this lesson are designed to be portable, but actual deployment compatibility still requires testing on supported environments. Standard float formats are fixed width; do not extrapolate native C ABI behavior. Standard library only; no packages to install.

Continue after mastering this lesson:

- [Previous: Bytes, Bytearray and Memoryview](01-bytes-bytearray-and-memoryview.md) — revisit sharing and buffer lifetime if needed.
- [Next: Unicode Normalization and Text Pitfalls](../SC02-Unicode-Regex-and-Text-Utilities/03-unicode-normalization-and-text-pitfalls.md) — when a payload field is declared text, preserve its intended meaning.
- [Text/binary boundaries and stream decoding](../SC02-Unicode-Regex-and-Text-Utilities/09-text-binary-boundaries-and-stream-decoding.md) — handle multibyte characters across chunk boundaries.
- [Module project: Unicode and Binary Record Parser](../Projects/01-unicode-and-binary-record-parser.md) — combine Q1 framing with later text and resource-safety lessons.

The links refer to original curriculum paths; some may not yet have been authored. Advanced format specifications, Unicode normalization, unsafe object serialization, compression, memory mapping, concurrent I/O and benchmarking remain in their designated lessons. This file establishes the binary framing and layout foundation, not a general-purpose production parser.
