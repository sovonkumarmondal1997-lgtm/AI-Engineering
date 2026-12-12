# 01 — Bytes, Bytearray and Memoryview

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C02-Practical Python and Data Processing/`  
**Module:** `15-Bytes-Binary-Data-and-Advanced-Text-Processing/`  
**Subcategory:** `SC01-Binary-Representation-and-Binary-Formats/`  
**Scheduled position:** 59/88 in category · 01/16 in module  
**Level:** Beginner → intermediate → advanced within binary buffer handling  
**Technical baseline:** Python 3.13; standard library only  
**Suggested study time:** 2–3 focused hours plus independent practice (estimate, not a mastery deadline).

## 1. Purpose and learning outcomes

Most software exchanges information as bytes: an uploaded image, a model artifact, a network response, a compressed document or encoded text. Python provides distinct abstractions for immutable data, editable storage and access to existing storage. Choosing the wrong abstraction can produce unnecessary copies, stale data, unexpected mutation or resource-lifetime bugs.

This lesson moves from the familiar `str` and sequence operations to binary processing. It prepares you to inspect binary headers in File 02, manage text boundaries in Files 03 and 09, process compressed data in File 07, and release views of mapped files in File 08. The module project will use these skills to validate binary framing and decode an explicitly designated text field.

By the end, you should independently be able to:

- Convert between binary, hexadecimal, decimal and Python byte sequences.
- Construct, index, slice, compare and transform `bytes` and `bytearray`.
- Explain encoding and decoding without confusing text length with byte length.
- Choose an immutable snapshot, a mutable buffer or a borrowed view according to ownership requirements.
- Inspect a view's format, size, shape, strides, writability and contiguity.
- Demonstrate sharing versus copying, perform a bounded in-place edit, and release all views before resizing their exporter.
- Reuse a small input buffer, process only valid bytes, test failure cases and explain resource costs without unsupported performance claims.

### 1.1 Prerequisites and entry diagnostic

| Prerequisite | Quick diagnostic | Revision if blocked |
|---|---|---|
| Computer Fundamentals: bits, bytes, hexadecimal, RAM, storage | Convert `0x41` to decimal; explain why a file and its in-memory copy are different resources. | Number systems, storage and memory lessons |
| C01 Module 02: strings, sequences, mutation and identity | Predict `list([1, 2])` and what happens when two names reference the same list. | Core types, indexing and mutability |
| C01 Modules 03–05: loops, functions, validation and complexity | Write a function counting values equal to zero. | Loops, function contracts, collection processing |
| Module 06: exceptions and `with` | Catch a specific `ValueError`; explain cleanup on exception. | 06.03, 06.05, 06.07–08 |
| Module 07: text files, encodings and bounded reads | Encode `é` in UTF-8, then decode it; explain why `rb` returns bytes. | 07.01, 07.05, 07.10 |
| Module 14: standard library and resource helpers | Create a temporary fixture without overwriting real data. | 14.09, 14.18 (as needed) |

Answers to the first diagnostic: `0x41 = 65`; a file is persistent storage, while a read creates or fills a separate in-memory representation. If the encoding exercise or mutation diagnostic is difficult, revise before continuing. Module 12 supplies deeper context-manager mechanics; only its usage is needed here. Module 09 owns systematic testing; the test class later in this lesson is a minimal usage preview.

### 1.2 Study method and setup

Work in a learner-owned scratch directory, separate from the canonical curriculum. Check your interpreter with `python --version` and `python -c "import sys; print(sys.executable)"`. On Windows you may use `py -3.13` instead of `python` if appropriate. No packages, API keys, external endpoints or GPUs are required. Each numbered demonstration is a standalone script; save and run it independently. Output blocks describe **expected** behavior, not your observed results. Predict first, run, modify, test and explain without AI. Use only synthetic fixtures; keep input under 1 MiB and individual exercise records at or below 64 KiB unless an explicitly smaller limit is specified. Never allocate memory from an unchecked external length.

## 2. Binary data from first principles

A bit represents one of two values, 0 or 1. A byte in Python's binary types has eight bits and represents an unsigned value from 0 to 255. Eight independent binary positions give `2 ** 8 = 256` possible patterns. Hexadecimal uses base 16: digits 0–9 and A–F. Four bits correspond to one hexadecimal digit, so two hex digits represent one byte.

| Binary | Hexadecimal | Decimal | ASCII interpretation, if applicable |
|---|---|---:|---|
| `00000000` | `00` | 0 | NUL control value |
| `00001010` | `0a` | 10 | Line feed |
| `01000001` | `41` | 65 | A |
| `01100001` | `61` | 97 | a |
| `10000000` | `80` | 128 | Not an ASCII character |
| `11111111` | `ff` | 255 | Not an ASCII character |

Worked example: `01000001` = `0×128 + 1×64 + 0×32 + 0×16 + 0×8 + 0×4 + 0×2 + 1×1 = 65`. In hex it is `4×16 + 1 = 65`. A byte does not inherently mean a letter, pixel, signed integer or instruction; the format and consumer decide its meaning. For example, `ff` could represent an unsigned 255 or a signed -1 under an agreed one-byte two's-complement interpretation. Multi-byte integer layout belongs to File 02.

**Demonstration 1 — representation**

```python
for value in (0, 10, 65, 97, 128, 255):
    print(f"{value:08b} {value:02x} {value}")
print(bytes([0, 65, 255]).hex(" "))
```

Expected:

```text
00000000 00 0
00001010 0a 10
01000001 41 65
01100001 61 97
10000000 80 128
11111111 ff 255
00 41 ff
```

`08b` displays at least eight binary digits with zero padding; `02x` displays at least two hexadecimal digits. Formatting does not change the integer. `0x41` is an integer literal; `b"41"` consists of two ASCII bytes `34 31` in hex, not the single byte `41`.

## 3. Immutable binary sequences: `bytes`

A `bytes` object represents an immutable sequence of integers in the byte range. Its value cannot be edited in place. Use it for stable payloads, immutable snapshots, expected test fixtures and dictionary keys. It is hashable; this does not mean its Python hash is a cryptographic digest or a stable identifier across processes.

### 3.1 Constructors and notation

| Expression | Meaning | Result |
|---|---|---|
| `b"ABC"` | ASCII bytes literal | `b'ABC'` |
| `b"\x00\xff"` | Two explicit hex escapes | `b'\x00\xff'` |
| `bytes()` | Empty sequence | `b''` |
| `bytes(3)` | Three zero bytes, not the number 3 | `b'\x00\x00\x00'` |
| `bytes([3])` | One byte with value 3 | `b'\x03'` |
| `bytes("é", "utf-8")` | Encode text explicitly | `b'\xc3\xa9'` |
| `bytes.fromhex("41 00 ff")` | Parse pairs of hex digits | `b'A\x00\xff'` |
| `bytes(bytearray(b"AB"))` | Immutable snapshot of mutable data | `b'AB'` |

A bytes literal can contain ASCII source characters and escapes; write non-ASCII text as `str` and encode it. An iterable passed to the constructor must supply integers in 0–255. `bytes(-1)` and `bytes([256])` raise `ValueError`; `bytes("ABC")` without encoding raises `TypeError`. Hex parsing ignores ASCII whitespace between byte pairs, but odd-length or nonhex input fails with `ValueError`. `hex()` returns a text representation, not a different stored byte value.

### 3.2 Indexing, slicing and membership

**Demonstration 2 — inspect a payload**

```python
payload = b"A\x00\xffB"
print(len(payload), payload[0], payload[-1])
print(payload[1:3], payload[0:1])
print(list(payload), payload.hex(" "))
print(255 in payload, b"\x00\xff" in payload)
print(payload.find(b"B"), payload.find(b"Z"))
print(bytes.fromhex(payload.hex()) == payload)
```

Expected:

```text
4 65 66
b'\x00\xff' b'A'
[65, 0, 255, 66] 41 00 ff 42
True True
3 -1
True
```

Indexing returns an integer, whereas slicing returns a byte sequence. A slice's stop index is exclusive. Out-of-range indexing raises `IndexError`; ordinary slices clamp to the available range, so a parser must validate lengths rather than assume slicing will reject truncation. Negative indices count from the end. Membership can test either a byte integer or a binary subsequence. `find` returns `-1` for absence; do not use that value as an index without checking it.

`bytes` supports iteration, `+`, repetition with `*`, and binary comparison. A proper partial slice normally materializes byte data; an immutable full slice or other unchanged result may reuse an object. Identity is not a reliable allocation test. Concatenation leaves the original values unchanged; repeated growth with `+=` can repeatedly copy prior contents.

## 4. Text and binary boundaries

`str` stores Unicode text at the language level. An encoding specifies how text becomes a sequence of bytes; decoding interprets bytes under that encoding. A byte length is not necessarily the number of Unicode code points or user-perceived characters. Do not apply `decode` to arbitrary image or model data without a format contract.

```text
Unicode text (str)  -- encode('utf-8') -->  binary data (bytes)
Unicode text (str)  <-- decode('utf-8') --  binary data (bytes)
```

**Demonstration 3 — multilingual round trip**

```python
for text in ("A", "é", "বা", "🙂"):
    encoded = text.encode("utf-8")
    print(ascii(text), len(text), len(encoded), encoded.hex(" "))
    print(encoded.decode("utf-8") == text)
try:
    b"\xff".decode("utf-8")
except UnicodeDecodeError:
    print("invalid UTF-8 rejected")
print(ascii(b"\xff".decode("utf-8", errors="replace")))
print(str(b"ABC"), b"ABC".decode("ascii"))
```

Expected (escaped display avoids dependence on terminal encoding):

```text
'A' 1 1 41
True
'\xe9' 1 2 c3 a9
True
'\u09ac\u09be' 2 6 e0 a6 ac e0 a6 be
True
'\U0001f642' 1 4 f0 9f 99 82
True
invalid UTF-8 rejected
'\ufffd'
b'ABC' ABC
```

UTF-8 uses one to four bytes per Unicode scalar value. Bengali `বা` contains two code points here; do not infer display width or grapheme count from either length. `str(b"ABC")` gives a representation of the bytes, not decoded text. `encode` can raise `UnicodeEncodeError`, for example when an ASCII codec cannot represent `é`. The default `strict` error policy rejects malformed text; `replace` and `ignore` change or discard information and should only be used under an explicit display/recovery policy. An arbitrary encoding that happens to decode without exception is not proof of correctness. Files 03 and 09 own normalization and incremental decoding, respectively.

## 5. Mutable binary sequences: `bytearray`

A `bytearray` is an editable sequence of bytes. Choose it when you own a working buffer and need to modify, append or fill it. Unlike `bytes`, it is not hashable. Assignment to a new name does not copy it.

**Demonstration 4 — mutation and snapshots**

```python
buf = bytearray(b"abc")
alias = buf
snapshot = bytes(buf)
independent = buf[:]
buf[0] = 65
buf[1:3] = b"XY"
buf.append(33)
buf.extend(b"!")
print(buf, alias, snapshot, independent)
print(buf.pop(), buf)
del buf[1:3]
print(buf)
```

Expected:

```text
bytearray(b'AXY!!') bytearray(b'AXY!!') b'abc' bytearray(b'abc')
33 bytearray(b'AXY!')
bytearray(b'A!')
```

Trace: both names `alias` and `buf` refer to the same object. The snapshot is immutable and independent of future edits. The slice is a separate editable buffer. `append` accepts a single integer, `extend` accepts an iterable of byte values or suitable binary input, `pop` returns an integer, and a regular slice assignment may grow or shrink the buffer. Extended-slice assignment must match the selected length. An element assignment requires an integer 0–255, not `b"A"`.

| Operation | Effect | Return/result |
|---|---|---|
| `bytearray(8)` | Allocate eight zero bytes | New buffer |
| `buf[i] = 65` | Replace one byte | Assignment, no return |
| `buf[i:j] = b"XY"` | Replace slice, possibly resize | Assignment |
| `buf.append(0)` / `buf.extend(b"AB")` | Grow buffer | `None` |
| `buf.reverse()` / `buf.clear()` | Mutate in place | `None` |
| `buf.copy()` | Independent mutable copy | `bytearray` |
| `bytes(buf)` | Independent immutable value | `bytes` |
| `buf.replace(b"A", b"B")` | Does not mutate `buf` | New `bytearray` |

### 5.1 Binary transformations

**Demonstration 5 — known ASCII-compatible protocol fields**

```python
record = b"ID:42|OK"
print(record.startswith(b"ID:"), record.endswith(b"OK"))
print(record.split(b"|"), b"|".join([b"A", b"B"]))
print(record.replace(b"OK", b"NO"))
working = bytearray(b"ab")
changed = working.upper()
print(working, changed)
print(b"\x00DATA\x00".strip(b"\x00"))
```

Expected:

```text
True True
[b'ID:42', b'OK'] b'A|B'
b'ID:42|NO'
bytearray(b'ab') bytearray(b'AB')
b'DATA'
```

Binary search, split, join and replace use byte patterns. ASCII case methods such as `upper` only have the intended text meaning when the format calls for them. `strip` removes matching values at the ends, not an exact prefix, and can destroy significant zero bytes. Never blindly strip, case-convert or replace arbitrary binary payloads. `bytearray` methods with names shared by `bytes` may return new objects rather than mutate; use the contract, not the name, to decide.

## 6. Shared buffers and the buffer protocol

A **buffer** is a memory region containing data. An **exporter** is an object that exposes such a region through Python's buffer protocol. A **consumer** requests access to it; `memoryview` is a built-in consumer that makes access available through Python-level operations. The protocol communicates characteristics such as element format, length, dimensions, layout and allowed access. It is not a promise that every object exposes a buffer or that every consumer accepts every layout.

`bytes`, `bytearray` and `array.array` support the protocol; an ordinary list or `str` does not. A bytes-like input usually means an object exporting a suitable contiguous byte buffer, not simply anything convertible with `bytes()`. Consult each API's accepted layout and writability. Python 3.12 introduced Python-level buffer-export hooks; writing custom exporters and C extensions is outside this lesson.

### 6.1 Copy versus view

```text
                   original bytearray
                  [ 61 | 62 | 63 | 64 ]
                           ^    ^
                           |    |
                       view[1:3]  (same storage)

independent slice     [ 62 | 63 ]  (separate storage)
```

**Demonstration 6 — observe sharing**

```python
source = bytearray(b"abcd")
copy = source[1:3]
with memoryview(source) as whole:
    with whole[1:3] as part:
        part[0] = ord("X")
        source[2] = ord("Y")
        print(source, copy, part.tobytes())
        print(whole.obj is source, whole.readonly)
print(source)
```

Expected:

```text
bytearray(b'aXYd') bytearray(b'bc') b'XY'
True False
bytearray(b'aXYd')
```

The slice of the bytearray owns copied bytes; the view slice references the corresponding range. Its local index 0 maps to source index 1. The change is visible from both sides. `tobytes()` materializes an immutable value; creating or slicing the view itself does not copy these payload bytes, but still creates a view object and metadata. Assignment and external APIs can allocate temporary storage; no end-to-end zero-copy guarantee follows.

### 6.2 Metadata, layouts and casts

| Attribute or method | Meaning |
|---|---|
| `obj` | Underlying exporting object |
| `format` | Element representation; `B` means unsigned byte in this example |
| `itemsize` | Bytes per element |
| `ndim`, `shape` | Number of dimensions and their lengths |
| `strides` | Byte displacement for a step along each axis |
| `nbytes` | Logical total byte size, not necessarily physical span or allocated capacity |
| `readonly` | Whether this view permits writes |
| `c_contiguous`, `f_contiguous`, `contiguous` | Whether the layout is contiguous in the indicated order |
| `tobytes()`, `hex()`, `tolist()` | Materialize bytes, a hex string or Python values |
| `cast(format, shape=None)` | Reinterpret eligible contiguous storage without copying payload |
| `toreadonly()` | Obtain a read-only view of shared storage |
| `release()` | End this view's buffer access |

**Demonstration 7 — strided view and non-byte elements**

```python
from array import array

with memoryview(b"abcdef") as whole:
    with whole[::2] as step:
        print(step.format, step.itemsize, step.ndim)
        print(step.shape, step.strides, len(step), step.nbytes)
        print(step.c_contiguous, step.tobytes())
        try:
            step.cast("B")
        except TypeError:
            print("non-contiguous cast rejected")
values = array("H", [1, 2, 3])
with memoryview(values) as typed:
    print(typed.tolist(), len(typed), typed.nbytes == 3 * typed.itemsize)
    with typed.cast("B") as raw:
        print(len(raw) == typed.nbytes, raw.format)
```

Expected:

```text
B 1 1
(3,) (2,) 3 3
False b'ace'
non-contiguous cast rejected
[1, 2, 3] 3 True
True B
```

A strided view selects offsets 0, 2 and 4. Its logical byte length is three even though those bytes are not adjacent. In a one-dimensional view `len` counts elements, not necessarily bytes; in multidimensional views it describes the first dimension, and a zero-dimensional view raises `TypeError` for `len` on Python 3.12+. The native `array('H')` size and byte order can vary by platform; we intentionally do not predict its raw hex. `cast` is reinterpretation, not numeric conversion or endian conversion; it requires supported format/layout and compatible total sizes. The full binary format contract is File 02. Do not cast arbitrary network data and assume native layout is portable.

### 6.3 Writability is not immutability

**Demonstration 8 — read-only alias versus snapshot**

```python
buf = bytearray(b"abc")
with memoryview(buf) as writable:
    with writable.toreadonly() as reader:
        snapshot = reader.tobytes()
        try:
            reader[0] = 65
        except TypeError:
            print("read-only write rejected")
        writable[0] = 65
        print(reader.tobytes(), snapshot)
with memoryview(b"abc") as immutable_view:
    print(immutable_view.readonly)
```

Expected:

```text
read-only write rejected
b'Abc' b'abc'
True
```

Read-only means the current view cannot write. It does not stop the owner or another writable view from editing mutable storage. To retain a stable value, make a snapshot under an ownership policy that prevents concurrent mutation during capture. A read-only view of immutable bytes has a stable underlying value. A view is not automatically a hashable dictionary key; eligible read-only one-dimensional views with formats `B`, `b` or `c` and a hashable exporter support hashing, whereas mutable-backed views are not a safe substitute for immutable keys.

## 7. Resource ownership and lifetime

A live view can keep its exporter alive and constrain changes to storage. Resizing a bytearray while views remain exported is rejected, because relocating or changing its storage could invalidate the borrowed region. Equal-length byte updates are allowed for a writable view. View slice assignment must match its structure and length: it cannot resize the exporter. Release all derived views, not only the parent. Do not depend on reference counting or garbage collection timing for deterministic release.

```text
allocate exporter -> acquire root view -> acquire child view
                    -> use child -> release child -> release root
                    -> resize or close exporter when permitted
```

**Demonstration 9 — explicit lifetime**

```python
buf = bytearray(b"abc")
root = memoryview(buf)
child = root[1:]
try:
    root.release()
    child[0] = 88
    try:
        buf.append(33)
    except BufferError:
        print("resize blocked by child")
finally:
    child.release()
    root.release()
buf.append(33)
print(buf)
try:
    root[0]
except ValueError:
    print("released view rejected")
```

Expected:

```text
resize blocked by child
bytearray(b'aXc!')
released view rejected
```

`release` is repeatable; subsequent data access is invalid. A child can remain valid after parent release, so the restriction persists until outstanding exports end. Prefer nested `with` blocks: they release entered views even when normal Python exceptions occur. Never return a view from a context that has released that very view. If returning a *new* view intentionally, document that the recipient must release it, and that its exporter must remain valid. In later `mmap` work, release views before closing the mapping. Concurrent mutation and resizing are separate concerns; a view is not a lock or thread-safety mechanism.

**Demonstration 10 — exceptional cleanup**

```python
buf = bytearray(b"ab")
try:
    with memoryview(buf) as view:
        with view[:1] as child:
            child[0] = 65
            raise RuntimeError("synthetic failure")
except RuntimeError:
    print("failure propagated")
buf.extend(b"!")
print(buf)
```

Expected:

```text
failure propagated
bytearray(b'Ab!')
```

Cleanup releases access; it does not undo already committed mutations. Validate all inputs before modifying storage when possible. If atomic replacement or rollback is required, design a separate transaction or copy-and-publish policy.

## 8. Guided practical coding — bounded in-place byte replacement

**Problem:** An internal binary-processing component owns a small `bytearray`. A validated caller requests replacement of exactly one byte in a designated range. We want to demonstrate shared view editing without copying the entire buffer.

**Contract:** accept exactly a built-in `bytearray` (no subclasses for this lab), size at most 65,536 bytes; exact integer `start`, `stop`, `index`, `value` (reject Boolean values); `0 <= start < stop <= len(buffer)`, `0 <= index < stop-start`, and `0 <= value <= 255`. The index is relative to the requested range. Return `None`; only one byte changes. Wrong type raises `TypeError`, invalid size/range/value raises `ValueError`. Reject before editing; caller must have exclusive mutation ownership for the duration of the operation. This is a demonstration of view semantics, not a claim that a view is necessary for a single-byte edit (direct indexing is simpler).

Save as `binary_edit.py`:

```python
MAX_BUFFER = 65_536


def replace_byte(buffer, start, stop, index, value):
    """Edit one byte inside a validated region of an owned bytearray."""
    if type(buffer) is not bytearray:
        raise TypeError("buffer must be a bytearray")
    if any(type(x) is not int for x in (start, stop, index, value)):
        raise TypeError("offsets and value must be integers")
    if len(buffer) > MAX_BUFFER:
        raise ValueError("buffer exceeds lesson limit")
    if not 0 <= start < stop <= len(buffer):
        raise ValueError("invalid region")
    if not 0 <= index < stop - start:
        raise ValueError("invalid relative index")
    if not 0 <= value <= 255:
        raise ValueError("invalid byte value")
    with memoryview(buffer) as whole:
        with whole[start:stop] as region:
            region[index] = value


if __name__ == "__main__":
    data = bytearray(b"ABCD")
    replace_byte(data, 1, 3, 1, ord("X"))
    print(data.hex(" "))
    data.append(33)
    print(data)
```

Expected:

```text
41 42 58 44
bytearray(b'ABXD!')
```

Execution trace:

| Step | State / reasoning |
|---|---|
| Validate | Buffer length 4, region `[1,3)`, local index 1, value 88 |
| Acquire root | Exposes four bytes |
| Acquire child | Region covers absolute offsets 1 and 2 |
| Edit | Absolute offset `1 + 1 = 2`; `43` becomes `58` hex |
| Release | Child exits before root; no owned view escapes |
| Caller | Can append because this function no longer exports views |

Validation is explicit, not an assertion, so it still runs under `python -O`. The other bytes remain unchanged. The function does not allocate a copy of the whole buffer, although it allocates small Python objects and views. Direct `buffer[start + index] = value` would be a reasonable simpler implementation; choose a view when you need a region to pass to a compatible consumer.

### 8.1 Automated contract tests

Save in the same scratch directory as `test_binary_edit.py`. `unittest.TestCase` groups tests; `assertEqual` checks a result and `assertRaises` checks an expected failure. This is an API usage preview, not a requirement to master classes now.

```python
import unittest
from binary_edit import MAX_BUFFER, replace_byte


class BinaryEditTests(unittest.TestCase):
    def test_relative_index_and_unchanged_neighbors(self):
        data = bytearray(b"ABCD")
        self.assertIsNone(replace_byte(data, 1, 3, 1, 88))
        self.assertEqual(data, b"ABXD")

    def test_lower_and_upper_byte_values(self):
        data = bytearray(b"ab")
        replace_byte(data, 0, 2, 0, 0)
        replace_byte(data, 0, 2, 1, 255)
        self.assertEqual(data, b"\x00\xff")

    def test_single_byte_region(self):
        data = bytearray(b"abc")
        replace_byte(data, 1, 2, 0, 90)
        self.assertEqual(data, b"aZc")

    def test_invalid_ranges_do_not_mutate(self):
        cases = [(-1, 2, 0, 65), (0, 4, 0, 65), (2, 1, 0, 65),
                 (1, 1, 0, 65), (0, 2, -1, 65), (0, 2, 2, 65),
                 (0, 2, 0, -1), (0, 2, 0, 256)]
        for args in cases:
            with self.subTest(args=args):
                data = bytearray(b"abc")
                with self.assertRaises(ValueError):
                    replace_byte(data, *args)
                self.assertEqual(data, b"abc")
                data.append(0)

    def test_wrong_types(self):
        with self.assertRaises(TypeError):
            replace_byte(b"abc", 0, 1, 0, 65)
        for args in [(True, 2, 0, 65), (0, 2, 0, True), (0, 2, 0, 1.5)]:
            data = bytearray(b"abc")
            with self.assertRaises(TypeError):
                replace_byte(data, *args)
            self.assertEqual(data, b"abc")

    def test_empty_and_maximum_buffer(self):
        with self.assertRaises(ValueError):
            replace_byte(bytearray(), 0, 1, 0, 65)
        data = bytearray(MAX_BUFFER)
        replace_byte(data, MAX_BUFFER - 1, MAX_BUFFER, 0, 255)
        self.assertEqual(data[-1], 255)
        oversized = bytearray(MAX_BUFFER + 1)
        with self.assertRaises(ValueError):
            replace_byte(oversized, 0, 1, 0, 65)
        self.assertEqual(oversized[0], 0)

    def test_success_releases_views(self):
        data = bytearray(b"abc")
        replace_byte(data, 0, 1, 0, 65)
        data.extend(b"!")
        self.assertEqual(data, b"Abc!")

    def test_nested_views_release_after_failure(self):
        data = bytearray(b"abc")
        with self.assertRaises(RuntimeError):
            with memoryview(data) as root:
                with root[:1] as child:
                    child[0] = 65
                    raise RuntimeError("injected failure")
        data.append(33)
        self.assertEqual(data, b"Abc!")


if __name__ == "__main__":
    unittest.main()
```

Run `python binary_edit.py`, `python -m unittest -v test_binary_edit` and `python -O -m unittest -v test_binary_edit`. Expected: eight test methods pass in both modes; subtests cover several separate input cases. Timing varies. The oversize fixture deliberately exceeds the function's 64 KiB limit by just one byte and is below the overall lab budget. Do not replace real tests with mocks or remove negative cases to force a pass.

## 9. Guided practical coding — reuse a bounded read buffer

Binary I/O returns bytes or can populate a caller-provided writable buffer via `readinto`. In a repeated read loop, the returned count is essential: a short read leaves unused storage containing old data. Process only `buffer[:count]` through a view. This example uses a controlled in-memory binary stream (`io.BytesIO`) to avoid filesystem and network dependencies. It does not prove operating-system or hardware zero-copy behavior.

**Demonstration 11 — count zero bytes without retaining chunks**

```python
from io import BytesIO


def count_zero_bytes(stream):
    """Read a trusted blocking binary stream; reject over 16 input bytes."""
    limit = 16
    buf = bytearray(4)
    total = zeros = 0
    with memoryview(buf) as whole:
        while True:
            # Read at most one byte beyond the remaining budget to detect excess.
            requested = min(len(buf), limit - total + 1)
            with whole[:requested] as target:
                count = stream.readinto(target)
                if type(count) is not int or not 0 <= count <= requested:
                    raise ValueError("invalid read count")
                if count == 0:
                    break
                if total + count > limit:
                    raise ValueError("input exceeds byte budget")
                with target[:count] as valid:
                    zeros += sum(value == 0 for value in valid)
                total += count
    return total, zeros


with BytesIO(b"\x00A\x00BC\x00") as source:
    print(count_zero_bytes(source))
with BytesIO(b"") as source:
    print(count_zero_bytes(source))
with BytesIO(b"\x00" * 16) as source:
    print(count_zero_bytes(source))
try:
    with BytesIO(b"x" * 17) as source:
        count_zero_bytes(source)
except ValueError:
    print("oversized stream rejected")
```

Expected:

```text
(6, 3)
(0, 0)
(16, 16)
oversized stream rejected
```

Trace for the six-byte fixture:

| Read | Bytes actually written | Full buffer after read | Count | Running total / zeros |
|---:|---|---|---:|---|
| 1 | `00 41 00 42` | `00 41 00 42` | 4 | 4 / 2 |
| 2 | `43 00` | `43 00 00 42` | 2 | 6 / 3 |
| 3 | none (EOF) | `43 00 00 42` | 0 | 6 / 3 |

If we process the entire buffer on read 2, the stale zero at offset 2 causes an incorrect extra count. The final one-byte probe detects data beyond the configured limit; no partial aggregate is returned on failure. The function borrows the stream but does not close it: the caller owns and closes it. It assumes a trusted blocking `readinto` implementation with normal EOF semantics, not a malicious Python object or nonblocking socket. The source already resides in memory in this demonstration; only **additional working buffer** usage is bounded. Production ingestion also needs input admission, duration and cancellation policies, appropriate stream semantics, and potentially OS/process limits. No real network or unbounded I/O is used here.

### 9.1 Binary file variation

**Demonstration 12 — safe temporary fixture**

```python
from pathlib import Path
from tempfile import TemporaryDirectory

with TemporaryDirectory() as directory:
    path = Path(directory) / "fixture.bin"
    with path.open("xb") as output:
        output.write(b"A\x00\xff\r\n")
    buf = bytearray(8)
    with path.open("rb") as source:
        count = source.readinto(buf)
        with memoryview(buf) as view:
            with view[:count] as valid:
                print(count, valid.hex(" "))
```

Expected:

```text
5 41 00 ff 0d 0a
```

`xb` avoids accidental overwrite, `rb` avoids newline translation, and the temporary directory is cleaned after the file and views are closed. A read count can be smaller than the capacity; this demonstration reads a known five-byte fixture, not arbitrary full records. For external sources, loop, limit, and validate instead of assuming one read returns a complete message.

## 10. Engineering decisions, complexity and memory costs

| Requirement | Preferred representation | Trade-off |
|---|---|---|
| Stable input for a pure parser, cache key or retained result | `bytes` | Immutable; capturing mutable storage requires a copy |
| Owned editable binary buffer | `bytearray` | Efficient local edits; mutation and resizing require ownership discipline |
| Temporary range of an existing compatible buffer | `memoryview` | Avoids copying range data; adds lifetime and layout constraints |
| Arbitrary byte operations with independent data | `bytes` or `bytearray` slice | Simpler ownership, but copies the selected data in typical partial slices |
| Durable snapshot of data from a reusable buffer | `bytes(view)` | Intentional copy prevents later overwrites from changing the result |
| Sequential bounded I/O | Fixed `bytearray` with `readinto` | Caller must handle counts, EOF and failure correctly |

For a one-dimensional contiguous byte buffer of length `n` and a selected range of `k` bytes, the following are a useful cost model, not timing guarantees. Assume ordinary built-in types and successful operations, ignoring interpreter object headers and allocator details.

| Operation | Approximate time | Additional payload or working storage |
|---|---|---|
| Read/write a single byte | O(1) | O(1) |
| Proper partial bytes/bytearray slice | O(k) | O(k) |
| Create or slice a one-dimensional view | O(1) | O(1) metadata, no range payload copy |
| Materialize `bytes(view)` / `view.tobytes()` | O(k) | O(k) |
| Hex display of k bytes | O(k) | 2k hex characters plus separators if requested |
| Copy entire mutable buffer | O(n) | O(n) |
| Concatenate two sequences of lengths n and k | O(n+k) for materialized result | O(n+k) |
| Count bytes using fixed chunk size c | O(n) | O(c) buffer, plus bounded counters and input/stream overhead under the stated limit |

For example, a 64 KiB buffer contains 65,536 bytes. Selecting a 16-byte partial slice copies just 16 payload bytes, not 65,536. A view avoids that range copy but can keep the entire 65,536-byte exporter alive; copying the tiny range may be better for long-lived results. Repeatedly concatenating one byte to an immutable result can require a quadratic total amount of copying; for n one-byte additions the logical materialized lengths sum to n(n+1)/2. Use `bytearray.extend` or one `b''.join(parts)` where appropriate, but remember that growth may reallocate and `join` may need temporary storage. No amortized allocation strategy is assumed for every interpreter.

Do not infer memory use from `id`, `len`, or `sys.getsizeof(view)` alone. They do not measure all backing storage, allocator effects, or peak memory. A view can avoid a user-space payload copy while I/O, decoding, casts rejected by consumers, serialization, or device transfers still introduce allocations and copies. Module 21 teaches profiling; benchmark only after establishing correctness and comparing equivalent operations under documented conditions. This lesson makes no latency, throughput, memory-savings percentage or zero-copy pipeline claims.

### 10.1 Architecture and trust boundaries

```text
binary source -> admission limit -> owned mutable buffer
                 -> borrowed bounded region -> validation / transformation
                 -> consume immediately OR copy stable output
                 -> release borrowed region -> reuse buffer
```

A binary-processing interface should document allowed types, contiguous/layout requirements, read/write permission, accepted lengths, who owns the exporter, who releases the view, and whether the result can outlive the input. Make copies at ownership boundaries when independence matters. Use strict decoding only for fields designated as text. The caller, not a small byte-edit helper, decides whether to reject a record, quarantine it or abort a batch. A slice is not a size check; compare actual lengths to required lengths before processing. Do not log complete binary payloads, which may include personal information or credentials; prefer a bounded size and stable error category. Hex is reversible representation, not encryption, anonymization or integrity protection.

For untrusted files or messages, validate maximum admitted length before allocating a buffer, bound aggregate processing as well as each record, and never trust declared lengths. Do not accept arbitrary Python objects as trusted buffer exporters from hostile plugins; a Python object can implement executable methods. Do not introduce threads or device-backed buffers in this lab. A shared buffer's contents may change between validation and use unless ownership is controlled. Module 17 owns the deeper security treatment, Module 19 concurrency, Module 21 performance and Module 27 CPython runtime internals.

### 10.2 Industry applications and limits

| Domain | Example application of this lesson | Engineering boundary |
|---|---|---|
| Software/backend | Inspect fixed-size protocol header and pass body region to a parser | A read boundary is not automatically a message boundary |
| Data engineering | Ingest framed records with bounded scratch buffers | Schema, version, checksums and recovery rules are separate |
| DevOps/platform | Inspect binary health/event files without dumping secrets | Preserve diagnostic metadata and enforce access policy |
| ML/MLOps | Read image/audio/model artifacts and validate byte counts | A view alone does not validate dtype, tensor shape or model safety |
| GenAI/AI agents | Handle uploaded binary attachments before format-specific extraction | Never decode arbitrary file bytes as UTF-8 or trust extensions |
| AI infrastructure | Reduce unnecessary host-side intermediate copies in compatible APIs | GPU/device transfers, native libraries and transport copies require their own measurements |

## 11. Debugging and common mistakes

| Symptom | Likely cause | Corrective action |
|---|---|---|
| `TypeError` on assigning to `bytes` | Immutable sequence | Convert to an owned `bytearray` only if mutation is intended |
| `TypeError` on `buf[0] = b'A'` | Index assignment needs an integer | Use `65` or `ord('A')` |
| `ValueError` for 256 | Outside byte range | Validate the field rather than silently wrap |
| `UnicodeDecodeError` | Wrong codec or malformed/incomplete encoded bytes | Inspect bounded synthetic hex; follow declared encoding and framing |
| `BufferError` on append or resize | A live view still exports storage | Release parent and all child views; do not hide error |
| `TypeError` writing through read-only view | Export or view forbids writing | Choose writable owned storage or a separate copy |
| `ValueError` accessing released view | Use after lifetime end | Acquire a new view while exporter is valid |
| `ValueError` on view assignment | Mismatched slice size or structure | Validate format, shape and size; do not resize via view |
| Incorrect record length without exception | A slice silently truncated | Validate actual available bytes before selecting range |
| Incorrect final chunk count | Stale buffer tail processed | Use returned read count, not capacity |
| Unexpectedly changing retained record | A view of reused mutable storage was retained | Copy the needed range before reuse |
| Cast or consumer refuses view | Non-contiguous or incompatible format | Use compatible layout or deliberately materialize a copy |

Debugging procedure: reproduce on a tiny synthetic fixture; write expected bytes in hex; inspect `type`, `len`, and (for an active view) `format`, `nbytes`, `readonly` and `contiguous`; trace absolute and relative offsets; isolate the earliest divergence; test the smallest correction and rerun earlier cases. Do not print raw customer data or treat an exception message as the full root cause.

**Demonstration 13 — negative-case probes**

```python
cases = [
    ("byte overflow", lambda: bytes([256]), ValueError),
    ("odd hex", lambda: bytes.fromhex("a"), ValueError),
    ("text without encoding", lambda: bytes("a"), TypeError),
    ("out-of-range index", lambda: b"a"[1], IndexError),
    ("ASCII encode failure", lambda: "é".encode("ascii"), UnicodeEncodeError),
]
for label, operation, expected in cases:
    try:
        operation()
    except expected:
        print(label, expected.__name__)
    else:
        raise RuntimeError(f"missing expected failure: {label}")
with memoryview(bytearray(b"abc")) as view:
    try:
        view[:2] = b"X"
    except ValueError:
        print("view size mismatch ValueError")
    else:
        raise RuntimeError("missing expected slice failure")
```

Expected:

```text
byte overflow ValueError
odd hex ValueError
text without encoding TypeError
out-of-range index IndexError
ASCII encode failure UnicodeEncodeError
view size mismatch ValueError
```

## 12. Independent programming exercises (without AI)

Implement these in your scratch workspace. Write expected cases before coding. Do not use the guided solution as a copy-and-paste answer; justify every conversion and resource lifetime. All input is synthetic, at most 64 KiB per record and at most 1 MiB total.

| ID / level | Task and contract | Independent acceptance cases |
|---|---|---|
| E1 / beginner | `inspect_bytes(data)` accepts exact `bytes`, returns `(length, spaced_hex, sum_of_byte_values)`; reject wrong type or >64 KiB. | `b'A\x00\xff'` → `(3, '41 00 ff', 320)`; empty → `(0, '', 0)`; `str` rejected |
| E2 / beginner | `utf8_round_trip(text)` accepts exact `str` of at most 16,384 code points (UTF-8 at most 64 KiB), returns `(encoded, codepoint_count, byte_count)`; strict encoding; reject invalid type or length. | `é` → `(b'\xc3\xa9', 1, 2)`; `বা` → lengths 2 and 6; lone surrogate rejected; empty accepted |
| E3 / intermediate | `zero_region(buf, start, stop)` edits exact `bytearray`, max 64 KiB, validate integer bounds `0 <= start <= stop <= len(buf)`; empty range is a no-op; return number of positions selected; release views. | `bytearray(b'ABCD'),1,3` → `b'A\x00\x00D'`, return 2; invalid/Boolean indices rejected without mutation; append afterward succeeds |
| E4 / intermediate | Demonstrate a copied slice, a writable view and a read-only view of the same buffer. Write one negative test for a live child blocking resize and one for access after release. | Read-only alias observes owner edit; copy does not; all views released before append |
| E5 / advanced | Implement `count_byte(stream, target, limit)` using a reusable 8-byte buffer and `readinto`. Accept exact integer target 0–255 and limit 0–64 KiB; trusted blocking stream; reject more than limit, return count only on success. Caller owns stream. | Empty/zero limit; length equal to limit; one byte over; final short read containing stale tail; a controlled read failure; invalid target rejected before reading |
| E6 / advanced | Modify a synthetic fixed-size four-byte record in an owned buffer: change status at offset 1 only if magic first byte is `0x51`, length is exactly four, and status is 0 or 1. Return immutable snapshot of the changed record; reject invalid values before mutation. | `51 00 ff 00` → `51 01 ff 00`; short/extra records, invalid magic/status rejected; retained output remains unchanged after owner edits |

Hints, not implementations: use `bytes.hex(' ')` for E1; for E3 validate the range and then assign integer zero per element through a scoped view (no large zero-filled temporary needed); for E5 count only the returned length and probe one byte beyond the limit; for E6 write a table of offsets before coding. For E5 construct synthetic failing stream in a separate test with a tiny `readinto` implementation that raises `OSError`; verify the error propagates and the caller closes its resource. Never fake an external read to conceal a defect.

## 13. Mini-project — binary inspection and bounded edit lab

This is a lesson-level practice lab, not a replacement for `Projects/01-unicode-and-binary-record-parser.md` and not a new canonical curriculum file. Build it independently after the exercises.

**Scenario:** A data ingestion service receives a small binary status sample. It needs a safe inspector and a controlled editor. A toy sample consists of exactly four bytes: magic `0x51` at offset 0, status `0` or `1` at offset 1, and opaque payload at offsets 2–3. This is an illustrative exercise layout, **not** the module project's Q1/length/UTF-8 format. Do not interpret opaque payload as text.

**Functional requirements:** accept an owned exact `bytearray` of exactly four bytes; reject malformed size, magic and status (both existing and requested) without mutation; expose an inspector that returns length and a spaced hex string for synthetic fixtures only; implement a status change using a scoped view; return immutable bytes snapshot; show a copy vs view comparison; handle invalid input explicitly. Separate pure validation from mutation and demonstration I/O; no external services or persistent writes.

**Implementation steps:** write a byte-offset contract and tests first, inspect a known fixture, validate before mutation, acquire the smallest region needed, perform the edit, release the view, then capture the snapshot. Run tests under normal and optimized Python. Review alternatives: direct indexing is likely simpler for one byte; explain why this learning exercise intentionally uses a view.

| Acceptance ID | Input / observation | Required behavior |
|---|---|---|
| A1 | `51 00 ff 00`, new status 1 | `51 01 ff 00`; unchanged opaque payload |
| A2 | `51 01 00 ff`, new status 0 | `51 00 00 ff` |
| A3 | Length 0, 3 or 5 | Reject, no partial mutation |
| A4 | Wrong magic, existing status 2, requested status 2 or `True` | Reject with documented `TypeError` for non-integer type or `ValueError` for invalid value; unchanged input |
| A5 | Mutate owner after return | Snapshot remains unchanged |
| A6 | Resize after successful edit | Succeeds if no other exports exist |
| A7 | Inject an exception inside nested view contexts on a separate fixture | Exception propagates, both views release; explain mutation is not rollback |
| A8 | Run normal and optimized tests | Same validation behavior; no skipped safety tests |

**Deliverables in scratch workspace:** implementation script, independent tests, short contract and ownership note, commands and observed results, limitations, and a two-minute no-AI explanation. The acceptance table is a requirement, not proof of completed implementation. Use the stage templates when available. Do not modify the original roadmap or claim completion of the module project.

## 14. Knowledge assessment and mastery verification

Answer before reading the cues.

1. Why can a byte contain 256 distinct values but not the integer 256?
2. What is the difference between `bytes(3)` and `bytes([3])`?
3. Why does `b'ABC'[0]` return 65 rather than `b'A'`?
4. What is the difference between `b'41'` and `bytes.fromhex('41')`?
5. Why can text length and UTF-8 byte length differ?
6. Why is a read-only view not an immutable snapshot?
7. Why can releasing a parent leave resizing blocked?
8. When can a view be non-contiguous? What does `nbytes` measure?
9. Why does `readinto` not guarantee end-to-end zero-copy, and why is its return value important?
10. Why can retaining a 16-byte view of a large buffer cost more memory than copying 16 bytes?
11. What happens to changes already made when a view is released after an exception?
12. Why is blindly applying ASCII case conversion or stripping zero bytes dangerous?
13. How should a parser respond to a claimed length larger than its admitted maximum?
14. In what situation would you choose `bytes` instead of `memoryview` even though copying has a cost?

**Answer cues:** 1: 2^8 patterns indexed 0–255. 2: three zero bytes versus one byte valued 3. 3: integer element semantics. 4: ASCII `34 31` versus `41`. 5: variable-width encoding and distinct units. 6: other aliases may mutate. 7: live child retains export. 8: a stride such as `::2`; logical represented bytes, not physical span. 9: other layers may copy; count tells valid region. 10: view retains exporter. 11: changes remain, only access is released. 12: binary format may attach different meanings to these bytes. 13: reject before allocation/use. 14: when a stable value must survive mutation, reuse or release.

### 14.1 AI-assisted code review exercise

Consider a proposed patch that replaces `bytes(buffer)` with `memoryview(buffer)` to supposedly optimize a parser returning retained records. Before accepting it, identify the changed ownership contract, construct a test where the owner overwrites a byte after return, check release behavior and check downstream layout compatibility. If returned records must stay stable, reject the patch or make a justified copy at the retention boundary. Review tests before and after; do not weaken assertions, delete malformed inputs, use fake passes, or claim faster execution without measurement. Independently reproduce the failure and explain why a read-only view is insufficient. Then modify one of your own programs without AI and defend its behavior using a dry run and a held-back test such as an empty region or maximum-length fixture.

### 14.2 Completion evidence and gate

Record the following in your learner-owned evidence file. Replace placeholders with observed results, not expected results.

| Evidence field | Learner record |
|---|---|
| Interpreter, version, OS, command path | Pending |
| Lesson revision / input fixture hex and length | Pending |
| Expected vs actual demo outputs and exceptions | Pending |
| Normal and optimized test commands and observed counts | Pending |
| E1–E6 independent implementation and failure cases | Pending |
| Mini-project A1–A8 evidence and ownership rationale | Pending |
| AI-free modification, held-back test and explanation | Pending |
| Safety checks, limits, cleanup and unresolved gaps | Pending |

Pass this lesson only when you can independently demonstrate a bounded edit without copying the whole buffer, predict copy/view mutation behavior, explain and reproduce live-child resize rejection and released-view failure, correctly count a short final chunk, and pass your own negative/boundary tests under normal and optimized execution. Explain encoding vs byte length and justify one deliberate copy. Every safety-critical failure blocks progression; do not average it away. If blocked, revise the relevant section, reproduce a minimal example, fix it and rerun regression cases, then repeat the explanation without assistance. Revisit after one day and one week. Learner status starts as **not started** until you record actual evidence.

## 15. Compatibility and next lesson

The selected curriculum baseline is Python 3.13, not a claim that it is the newest release. `memoryview` context management and `release` date to 3.2; `tobytes` is available earlier than this baseline, hex helpers and their optional separators have version-dependent history (hex separators from 3.8), and `toreadonly` is available from 3.8. Python-level buffer-export hooks and the zero-dimensional `len` change arrived in 3.12. The lesson uses no external packages or 3.14-only features. Treat native multi-byte formats and exact allocation behavior as platform/interpreter dependent; rerun tests on your own system. Full protocol implementation and specialized native/GPU buffers are beyond scope.

Next: [02 — Struct and binary file formats](02-struct-and-binary-file-formats.md), after the current lesson's mastery requirements are met. It will build on byte values, lengths, slices, shared buffers and validation to interpret explicit layouts, byte order and framing. The later [stream decoding lesson](../SC02-Unicode-Regex-and-Text-Utilities/09-text-binary-boundaries-and-stream-decoding.md) handles multibyte chunks, and [mmap lesson](../SC04-Memory-Mapped-and-Large-Binary-Files/08-mmap-and-large-binary-files.md) builds on resource lifetime. The [module project](../Projects/01-unicode-and-binary-record-parser.md) integrates them. These links identify original scheduled curriculum files; their existence or approval in your local repository is not asserted.
