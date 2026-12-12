# 08 — Memory-Mapped and Large Binary Files

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C02-Practical Python and Data Processing/`  
**Module:** `15-Bytes-Binary-Data-and-Advanced-Text-Processing/`  
**Subcategory:** `SC04-Memory-Mapped-and-Large-Binary-Files/`  
**Scheduled position:** 68/88 in category · 10/16 in module  
**Baseline:** Python 3.13, standard library, ordinary desktop/server OS with `mmap` support.  
**Study estimate:** 3–4 focused hours plus independent practice; not a mastery deadline.

## 1. Purpose, prerequisites and learning outcomes

Imagine a local binary telemetry file holding millions of fixed-width readings. An engineer wants the 20 readings around a particular index, not a Python `bytes` copy of the entire file. Ordinary binary I/O can seek to the right position and read a small block. Memory mapping provides a second approach: associate a file region with virtual addresses so that code can inspect it through a byte-oriented object. The choice is about access patterns, lifetime, correctness and measured resource cost, not a rule that mapping is always faster.

This lesson builds on binary representation, explicit `struct` layouts and resource cleanup. It introduces the operating-system mechanism only to the depth needed to make correct Python engineering decisions. It does not replace the Computer Fundamentals virtual memory lessons or later performance profiling.

By the end, you should independently be able to:

- Explain virtual addresses, file-backed pages, page faults, resident memory and dirty pages.
- Create a read-only mapping of a nonempty stable file; compare indexing, slicing, `find`, `seek` and `read` with binary I/O.
- Distinguish `ACCESS_READ`, `ACCESS_WRITE` and `ACCESS_COPY`, including effects on persistence and copy costs.
- Calculate aligned mapping offsets and window lengths; check file and record bounds before mapping.
- Release borrowed views, close mappings and files in the correct order, and explain flushing versus durable transactions.
- Implement and test a bounded random-access binary reader with a buffered alternative.
- Recognize empty files, unsupported platforms, concurrent truncation, unsafe paths and resource-exhaustion risks.
- Design a fair comparison of access strategies and defend a choice based on evidence rather than assumed speedups.

### 1.1 Entry diagnostic

| Prerequisite | Diagnostic | If blocked |
|---|---|---|
| Computer Fundamentals: storage, RAM, virtual memory | Can a virtual address exist without its page being resident? | Revisit OS memory management and file-backed storage. |
| Module 06, topic 05: `with` and resource lifetime | Predict cleanup when an exception occurs within nested `with` blocks. | Review context managers and handle cleanup. |
| Module 15, topic 01 | Explain why slicing bytes and borrowing a memoryview differ. | Revisit `01-bytes-bytearray-and-memoryview.md`. |
| Module 15, topic 02 | Compute byte offset of record index 3 in a file with an 8-byte header and 8-byte records. | Revisit `02-struct-and-binary-file-formats.md`. |
| Modules 07 and 14: binary I/O, temporary files | Open a synthetic file in `rb` and read four bytes, then close it. | Review binary mode, `seek`, and `TemporaryDirectory`. |

Diagnostic cues: a page can be mapped but not currently resident; nested scopes exit inside-out; the record starts at `8 + 3 × 8 = 32`. A `bytes` slice is a byte value, not a promise of shared storage. Complete these tasks without AI before continuing.

### 1.2 Setup and safety contract

Use a scratch directory separate from the canonical curriculum. Check `python --version`; on Windows the launcher `py -3.13` may be appropriate. Each numbered demonstration is standalone. The guided module and test module below must be saved together. Output blocks are expected outputs, not claims about your environment. Use a fresh `TemporaryDirectory` for each fixture, never map an unknown file, device, network share, active log or live model artifact. No fixture exceeds 1 MiB; the guided reader imposes a much smaller format-specific bound. Do not intentionally cause a truncation race, exhaust address space or allocate a huge mapping. If `import mmap` is unsupported, use the buffered conceptual alternative and record the mapping lab as blocked, not passed.

## 2. From storage to virtual addresses

### 2.1 Buffered reads versus mapping

A file is a sequence of bytes with a persistent backing store. With binary I/O, `read(n)` asks for bytes from the current file position. Python may buffer reads to avoid repeated system calls. A kernel may also keep recently accessed file data in its page cache. The two buffering layers are not identical: the Python buffer is in process memory; the kernel cache is managed by the operating system.

With a file-backed mapping the operating system reserves a virtual address range associated with a file region. The `mmap` object is Python's handle to that region. On access the OS resolves virtual addresses to physical pages as necessary. Already-cached pages may be available without disk I/O. Page faults may be satisfied from existing memory or require storage access. The mapping is not a Python list of pages, and making a mapping does not imply that every mapped byte is immediately copied into RAM.

```text
Ordinary buffered access:
file offset -> OS read / page cache -> Python buffer -> bytes returned to caller

File-backed mapping:
file offset -> virtual address range -> page table / page fault
                                      -> resident file-backed page when needed
                                      -> mmap indexing / slice / buffer consumer
```

Both can benefit from OS caching and read-ahead. Neither eliminates storage latency. Some systems support direct I/O or different caching policies; those are outside the lab contract.

### 2.2 Virtual memory vocabulary

| Term | Meaning for this lesson |
|---|---|
| Virtual address | Address used by a process, translated by hardware and OS memory management. |
| Page | A unit of virtual memory management; size is OS-dependent. |
| File-backed page | Page whose contents correspond to a region of a file. |
| Page fault | An access needing OS handling of an absent or otherwise unavailable translation; not automatically a program error. |
| Resident memory | Physical memory currently associated with a process's mapped pages; shared pages complicate attribution. |
| Dirty page | Modified page whose backing storage may need updating; private copy-on-write pages are not written back to the mapped file. |
| Allocation granularity | Required mapping-offset alignment exposed by `mmap.ALLOCATIONGRANULARITY`; can differ from page size. |

If a 1 GiB file is mapped, the virtual range is roughly 1 GiB plus platform-dependent overhead; it is not evidence that 1 GiB of private physical RAM was consumed. Touching all pages can still bring substantial data into memory. Mapping a large file can fail on limited address spaces or under OS resource constraints. Resident-set size (RSS) alone does not measure Python allocations, shared-memory attribution or disk activity. A mapping size is not RSS; a `tracemalloc` report is not total process memory. Later performance lessons teach how to measure those separately.

### 2.3 Access locality and cost

Sequential scanning tends to access neighboring pages, so buffered reads or mapping can both benefit from read-ahead. Sparse random reads may benefit from avoiding explicit `seek`/`read` per small record, but can fault on many pages and suffer from poor locality. A single small random read often needs only a simple bounded `seek` and `read`. Mapping/unmapping for every tiny request has overhead. Reusing a mapping over a stable snapshot can amortize setup, but extends lifetime and address-space occupation. Neither approach guarantees speed or zero copying.

## 3. The `mmap` API and lifetime

For ordinary read-only local regular files, use `open(path, 'rb')`, obtain its descriptor with `fileno()`, then call `mmap.mmap(f.fileno(), length, access=mmap.ACCESS_READ, offset=...)`. For this lesson, use a positive explicit length, or `0` only with a known nonempty file and offset zero (map current file size). The mapping's length is fixed unless deliberately resized; file growth is not automatically included. Avoid resizing entirely here.

### 3.1 Basic operations and cursor independence

| API | What to expect |
|---|---|
| `len(mm)` | Length of the mapped region, not necessarily the entire file size. |
| `mm[i]` | Integer byte value; out-of-range index raises `IndexError`. |
| `mm[a:b]` | `bytes` slice, with slice clipping; can copy significant data. |
| `mm.find(b'key', start, end)` | Mapping-relative first matching index or `-1`. |
| `mm.seek(n)` / `mm.tell()` | Set/query mapping cursor; do not rely on `seek` return value across Python versions. |
| `mm.read(n)` | Reads bytes at mapping cursor, advances it; may return fewer bytes at boundary. |
| `mm.size()` | Backing file size where supported; may differ from `len(mm)`. |
| `mm.close()` / `mm.closed` | Release mapping, inspect closed state. |

Indexing and slicing do not consume the mapping cursor. The mapping cursor is independent of the file object's cursor. `find` does not decode the contents as text. A successful search is an offset, not validation of a record's grammar.

**Demonstration 1 — read, find and compare a stable local file**

```python
import mmap
from pathlib import Path
from tempfile import TemporaryDirectory

with TemporaryDirectory() as folder:
    path = Path(folder) / 'sample.bin'
    path.write_bytes(b'ABCD|key|END')
    with path.open('rb') as f:
        with mmap.mmap(f.fileno(), 0, access=mmap.ACCESS_READ) as mm:
            print(mm[:4], mm[0], len(mm))
            print(mm.find(b'key'), mm.find(b'no'))
            mm.seek(5)
            print(mm.read(3), mm.tell(), f.tell())
            print(mm[:4] == f.read(4))
        print(mm.closed, f.closed)
    print(f.closed)
```

Expected output:

```text
b'ABCD' 65 12
5 -1
b'key' 8 0
True
True False
True
```

Trace: `A` is 65, `key` occupies offsets 5–7, the next mapping cursor is 8, and file cursor was 0 until the buffered read. The nested contexts ensure the mapping is closed before the file and directory. This is a deliberate portable ownership policy; on some systems mappings can outlive the original descriptor, but that is not a pattern this course relies on.

### 3.2 Copies, borrowed views and buffer consumers

`mm[:]` can allocate a bytes object as large as the mapping. A `memoryview(mm)` borrows existing memory and can avoid that intermediate byte allocation, but the exporter must remain alive. `struct.unpack_from` can read directly from a suitable buffer at an offset and returns Python values; it is not a guarantee of an allocation-free operation. `bytes(view)` explicitly takes a byte snapshot. A slice of a view may itself be a live exported view. Do not return a view or an iterator retaining the mapping from a function that is about to close it.

**Demonstration 2 — release order and snapshot**

```python
import mmap
import struct
from pathlib import Path
from tempfile import TemporaryDirectory

with TemporaryDirectory() as folder:
    path = Path(folder) / 'pair.bin'
    path.write_bytes(bytes.fromhex('00010102'))
    with path.open('rb') as f:
        with mmap.mmap(f.fileno(), 0, access=mmap.ACCESS_READ) as mm:
            with memoryview(mm) as view:
                with view[2:4] as child:
                    snapshot = bytes(child)
                    print(view.readonly, struct.unpack_from('>H', child))
                print(struct.unpack_from('>HH', mm))
            print(snapshot.hex())
        print(mm.closed)
print(snapshot.hex())
```

Expected output:

```text
True (258,)
(1, 258)
0102
True
0102
```

The child is released before its parent, both before `mm` closes. On CPython, attempting to close a mapping with an exported buffer can raise `BufferError`. A copied `bytes` value is independent of the mapping. Avoid retaining `struct.iter_unpack` iterators beyond the map's lifetime: they may retain a buffer export. Prefer eager conversion of the bounded result or explicit lifetime ownership.

## 4. Access modes, modification and persistence

| Mode | Python file mode in this lab | Mapping writes | Effect on original file |
|---|---|---|---|
| `ACCESS_READ` | `rb` | Rejected | No mapping writes permitted; not protection against other writers. |
| `ACCESS_WRITE` | `r+b` | Permitted within mapped bounds | Shared/write-through changes affect file contents; flush when required. |
| `ACCESS_COPY` | `rb` | Permitted privately | Changes remain private to the mapping, not written into original file. |
| `ACCESS_DEFAULT` | Platform-specific | Depends on mapping flags/protection | Avoid relying on defaults for portable intent. |

Read-only mapping is not a snapshot. Another process may still modify or truncate the backing file; visibility of concurrent changes is not a safe consistency contract. Copy-on-write does not guarantee a snapshot of all future external modifications. For a private mapping, writing to a page can require a private physical page and increase memory use. On Unix, `MAP_SHARED`/`MAP_PRIVATE` and `PROT_READ`/`PROT_WRITE` give lower-level control; do not combine `access` with `flags`/`prot` in the same portable constructor. Windows has its own constructor parameters such as optional named mappings. No platform-specific flags are needed here.

### 4.1 Isolated mutation lab

Do not map a real dataset in write mode. Create your own small file and close the initial writer before opening a mapping. Updating a fixed-size field is not insertion; slice assignment must have the same byte length as the selected range. `mm.write(data)` writes at the current cursor and cannot extend beyond its mapped extent. `ACCESS_READ` assignment raises `TypeError`.

**Demonstration 3 — copy-on-write versus shared writes**

```python
import mmap
from pathlib import Path
from tempfile import TemporaryDirectory

with TemporaryDirectory() as folder:
    path = Path(folder) / 'private.bin'
    path.write_bytes(b'abcd')
    with path.open('rb') as f:
        with mmap.mmap(f.fileno(), 4, access=mmap.ACCESS_COPY) as mm:
            mm[0] = 65
            print(mm[:])
    print(path.read_bytes())
    with path.open('r+b') as f:
        with mmap.mmap(f.fileno(), 4, access=mmap.ACCESS_WRITE) as mm:
            mm[1:3] = b'XY'
            mm.flush()
    print(path.read_bytes())
    with path.open('rb') as f:
        with mmap.mmap(f.fileno(), 4, access=mmap.ACCESS_READ) as mm:
            try:
                mm[0] = 90
            except TypeError:
                print('read-only rejected')
```

Expected output:

```text
b'Abcd'
b'abcd'
b'aXYd'
read-only rejected
```

Observe that the first edit is private while the second changes the file. This example checks ordinary read-back after closing; it is not a crash-durability experiment.

### 4.2 Flushing, synchronization and transactions

A buffered file writer's `flush()` drains Python-side buffering to the OS. Flush it before creating a mapping that must see those writes. Mapping `flush()` requests synchronization of mapped changes with backing storage for applicable shared mappings. A partial flush uses mapping-relative offset and size, with platform alignment restrictions; use full `mm.flush()` in the isolated exercise. `os.fsync` is a separate file-descriptor synchronization operation. Operating-system and filesystem semantics matter; even combining calls is not proof of transactional atomicity, crash-safe replacement or directory-entry durability. A multi-field write can be observed partially by other readers. Design durable writes with an explicit persistence protocol, synchronization, atomic publication where applicable, and recovery tests. Do not call `flush()` to try to persist `ACCESS_COPY` changes. Read-only maps require no write-back call.

**Demonstration 4 — fixed-width field edit**

```python
import mmap
import struct
from tempfile import TemporaryDirectory
from pathlib import Path

with TemporaryDirectory() as folder:
    path = Path(folder) / 'counter.bin'
    with path.open('w+b') as f:
        f.write(struct.pack('>I', 7))
        f.flush()
        with mmap.mmap(f.fileno(), 4, access=mmap.ACCESS_WRITE) as mm:
            struct.pack_into('>I', mm, 0, 258)
            mm.flush()
    print(path.read_bytes().hex())
    print(struct.unpack('>I', path.read_bytes()))
```

Expected output:

```text
00000102
(258,)
```

A four-byte unsigned integer at offset zero changed from 7 to 258. The layout remains the same length; 258 is `0x0102`, padded to four bytes in big-endian representation. This example does not provide locking, transaction isolation or cross-process consistency.

## 5. Mapping offsets, windows and platform behavior

### 5.1 Calculate the mapping window

Suppose a file has size `S` bytes and you need `N` bytes starting at file offset `P`. The valid range is `0 <= P <= S` and `0 <= N <= S - P`. A zero-byte request does not need a map. For positive `N` and granularity `G = mmap.ALLOCATIONGRANULARITY`:

```text
base = (P // G) * G
relative = P - base
map_length = relative + N
file range mapped: [base, base + map_length)
requested subrange: [relative, relative + N) within mapping
```

Why this works: `base` is a multiple of `G`, `0 <= relative < G`, and `base + map_length = P + N <= S`. The mapped interval starts earlier than the desired data, but does not extend beyond its requested end. The kernel may round internal page coverage; the Python mapping's valid index range is its declared length. Never use the alignment prefix as additional authorized record data.

Worked example (hypothetical G = 4096, not a universal constant): P = 4101, N = 12, S = 8192. Base = 4096, relative = 5, map length = 17. Last requested file byte is 4112; exclusive end is 4113. Last requested mapping byte is 16. For a 65536-byte granularity the same arithmetic gives base 0, relative 4101, length 4113. Query the actual constant rather than hard-coding either value.

**Demonstration 5 — real nonzero aligned offset**

```python
import mmap
from pathlib import Path
from tempfile import TemporaryDirectory

G = mmap.ALLOCATIONGRANULARITY
if G <= 0 or G > 1024 * 1024 - 16:
    raise RuntimeError('granularity outside this bounded lab')
with TemporaryDirectory() as folder:
    path = Path(folder) / 'window.bin'
    path.write_bytes(b'\x00' * G + b'1234567890ABCDEF')
    p, n = G + 5, 4
    base = (p // G) * G
    delta = p - base
    with path.open('rb') as f:
        with mmap.mmap(f.fileno(), delta + n, access=mmap.ACCESS_READ,
                       offset=base) as mm:
            print(base == G, delta, len(mm))
            print(mm[delta:delta + n])
        f.seek(p)
        print(f.read(n))
```

Expected output on supported environments within the lab cap:

```text
True 5 9
b'6789'
b'6789'
```

`len(mm)` is 9, not `G + 16`. The underlying file has length `G + 16`, so this map is wholly inside the stable file. This is a concrete use of windows for large binary files without allocating a full-size Python read buffer.

### 5.2 Platform boundaries

- Offset must be aligned to `ALLOCATIONGRANULARITY` (on Unix generally the page size; Windows can require a larger alignment). `PAGESIZE` is not a portable replacement for allocation granularity.
- An empty file cannot be mapped with length zero on Windows; common Unix implementations also reject empty mappings. Choose a deliberate empty-file policy before attempting the constructor. Do not infer portability from a single OS exception message.
- Windows may extend a writable file if a requested mapping length exceeds file size; this lesson validates bounds before mapping on every platform.
- Unix `trackfd=False` was added in Python 3.13; it can reduce duplicated descriptor use but disables methods such as `size` and `resize`. It is Unix-specific, not used by the portable examples. Resource budgets must include file handles and mappings.
- Mapping and I/O APIs can fail with `OSError`, `ValueError`, or other errors depending on environment. Propagate operational failures instead of silently returning an empty dataset. Python 3.13's `mmap` is unavailable on WASI.
- Keep the file open during mapping and close the mapping before file close and temporary-directory deletion. Windows has different file sharing/deletion rules. Do not assume POSIX unlink behavior is portable.

**Demonstration 6 — explicit empty-file policy**

```python
import os
import mmap
from pathlib import Path
from tempfile import TemporaryDirectory

def prefix(path):
    with path.open('rb') as f:
        size = os.fstat(f.fileno()).st_size
        if size == 0:
            return b''
        with mmap.mmap(f.fileno(), min(size, 4), access=mmap.ACCESS_READ) as mm:
            return mm[:]

with TemporaryDirectory() as folder:
    path = Path(folder) / 'empty.bin'
    path.write_bytes(b'')
    print(prefix(path))
    path.write_bytes(b'xyz')
    print(prefix(path))
```

Expected output:

```text
b''
b'xyz'
```

This prefix utility is intentionally permissive about empty files. A format-specific parser may instead reject empty files as missing a required header. Both can be correct under different contracts. The fixture is stable while being read.

### 5.3 Concurrent truncation and unsafe sources

A descriptor's `fstat` gives an observation, not a lock or guarantee about the future. Another writer can shrink the file after size validation or alter bytes while a mapping is accessed. On Linux, accessing a mapped page beyond the end of a truncated file may deliver `SIGBUS`, potentially terminating the process; a normal `try/except` is not a reliable recovery boundary. Do not reproduce this failure in the lab. Read-only mappings prevent your own writes, not external ones. Advisory locks require cooperating writers. Atomic rename of a replacement file may leave existing mappings attached to an old file object; it is not a substitute for a stable snapshot contract across platforms.

For external input, choose an authorized intake path, bounded copy into privately owned storage, content validation, immutable publication and lifecycle coordination. A read-only filesystem permission bit alone does not prove immutability. The guided reader accepts only caller-authorized, stable local regular files, not arbitrary hostile paths. Its descriptor type and size checks do not solve symlink races, concurrent modifications, filesystem stalls, hard quotas or parser sandboxing. Never invoke this lab on a mutable adversarial file. Use buffered reads for external streams with bounded processing and a documented consistency policy; buffered reading still cannot guarantee a consistent snapshot during concurrent writes.

## 6. Sequential scanning and random access

For an exact byte pattern, a whole-file mapping can use `find`. A buffered scanner must account for patterns that cross chunk boundaries. Carry at most `len(needle)-1` trailing bytes from the previous processed block. For a finite, stable, bounded input, compare the result with the mapping and with a known-answer fixture. Do not use a huge needle or read all data to find a tiny pattern. Text encoding and incremental decoding are separate layers (Topic 09).

**Demonstration 7 — pattern crossing a chunk boundary**

```python
import mmap
from pathlib import Path
from tempfile import TemporaryDirectory

def find_buffered(f, needle, chunk_size):
    if not 1 <= len(needle) <= 16 or not 1 <= chunk_size <= 64:
        raise ValueError('invalid lab configuration')
    carry = b''
    consumed = 0
    while True:
        block = f.read(chunk_size)
        if not block:
            return -1
        combined = carry + block
        hit = combined.find(needle)
        if hit != -1:
            return consumed - len(carry) + hit
        consumed += len(block)
        keep = len(needle) - 1
        carry = combined[-keep:] if keep else b''

with TemporaryDirectory() as folder:
    path = Path(folder) / 'pattern.bin'
    path.write_bytes(b'abcNEEDLExyz')
    with path.open('rb') as f:
        print(find_buffered(f, b'NEEDLE', 4))
        f.seek(0)
        print(find_buffered(f, b'absent', 4))
        with mmap.mmap(f.fileno(), 0, access=mmap.ACCESS_READ) as mm:
            print(mm.find(b'NEEDLE'), mm.find(b'absent'))
```

Expected output:

```text
3
-1
3 -1
```

First chunk `abcN` ends with a partial match; `EEDL` follows, then `Exyz`. Keeping overlap lets the scanner see the complete sequence. The helper uses small finite lab files only; it has no total-read or deadline guard for infinite streams. For general intake add total input, time and cancellation limits. Its returned offset is relative to the initial stream position (the demo begins at zero). For fixed-width records, avoid searching by accidental magic bytes in data; use the explicit layout and validate offsets.

## 7. Guided practical implementation — Bounded fixed-record window reader

### 7.1 Engineering problem and contract

Implement two equivalent read strategies for a **separate teaching format** MR01, not the module project's Q1 format. An immutable sensor snapshot contains a fixed header followed by fixed-length records. Read a contiguous range of at most 64 records without reading the whole file into a Python bytes object. This provides a meaningful random-access example while keeping every allocation tiny. Real snapshots may be much larger; the lab maximum is deliberately bounded. No requirement to map large untrusted artifacts.

| Field | Offset from header/record start | Format | Bytes | Contract |
|---|---:|---|---:|---|
| Magic/version | 0 | `4s` | 4 | `b'MR01'` |
| Record count | 4 | `I` | 4 | 0–8192 |
| Record ID | 0 | `I` | 4 | 1–4294967295 |
| Measurement | 4 | `h` | 2 | -32768–32767, illustrative integer units |
| Flags | 6 | `H` | 2 | only 0 or 1 permitted |

Both layouts use `>` (standard big endian): header `>4sI`, record `>IhH`. Header H = 8, record R = 8. Record index `i` starts at `H + i × R`. Expected size is `8 + count × 8`; reject trailing and truncated bytes, oversized counts, wrong magic, invalid requested intervals and invalid selected records. The format permits a header-only snapshot with zero records; a zero-byte file is invalid. IDs need not be unique and measurement values are not interpreted as calibrated sensor values. Header validation checks framing for the whole file, but **only selected records receive semantic validation**. This is not whole-file semantic certification.

Example: two records `(1, -2, 1)`, `(258, 300, 0)`.

```text
4d523031 00000002 | 00000001 fffe 0001 | 00000102 012c 0000
header: 8 bytes  | record 0: 8 bytes   | record 1: 8 bytes
```

Expected size 24 bytes; record 1 starts at offset 16. Signed `-2` in 16 bits = 65536 − 2 = 65534 = `fffe`. `300 = 0x012c`. The hard format cap is `8 + 8192 × 8 = 65544` bytes; requested data cap is `64 × 8 = 512` bytes. The maximum mapping length is at most `min(file size, G - 1 + 512)` for a positive request. This bounds application-level mapped range, not OS resident memory, faults, CPU time or internal allocation sizes.

### 7.2 Processing order and ownership

```text
caller authorizes stable local regular file
    -> validate method/start/count types and request cap
    -> open rb; fstat descriptor; validate observed size and file type
    -> read fixed header; validate magic/count and exact physical length
    -> validate requested range against declared record count
    -> empty selection? return empty tuple without mmap
    -> buffered: seek + exact bounded read
       OR mapped: align offset + mmap validated window
    -> unpack and validate selected fields
    -> return immutable tuple of Python integer tuples
    -> mapping closed -> file closed
```

A tuple of Python values is independent of the mapping. A failure before return publishes no partial result. Explicit exceptions implement validation, rather than `assert`, so checks remain active under `python -O`. Invalid data gets `FormatError`, invalid selections get `ValueError` or `TypeError`, and operational failures propagate. Do not catch everything or switch methods silently after a failure.

### 7.3 Implementation

Save the following complete block as `window_reader.py` in your scratch directory.

```python
import mmap
import os
import stat
import struct

HEADER = struct.Struct('>4sI')
RECORD = struct.Struct('>IhH')
MAGIC = b'MR01'
MAX_RECORDS = 8192
MAX_REQUEST = 64
MAX_FILE_BYTES = HEADER.size + MAX_RECORDS * RECORD.size

class FormatError(ValueError):
    """Snapshot violates the teaching format contract."""


def window_geometry(file_size, start, length, granularity):
    for value in (file_size, start, length, granularity):
        if type(value) is not int:
            raise TypeError('geometry requires integers, not bool')
    if granularity <= 0 or file_size < 0 or start < 0 or length <= 0:
        raise ValueError('invalid geometry')
    if start > file_size or length > file_size - start:
        raise ValueError('window outside file')
    base = (start // granularity) * granularity
    delta = start - base
    return base, delta, delta + length


def _decode_selected(buffer, offset, count):
    rows = []
    for i in range(count):
        record_id, measurement, flags = RECORD.unpack_from(
            buffer, offset + i * RECORD.size
        )
        if record_id == 0 or flags not in (0, 1):
            raise FormatError('invalid selected record')
        rows.append((record_id, measurement, flags))
    return tuple(rows)


def read_records(path, start, count, *, method='buffered'):
    """Read bounded records from a caller-authorized stable local file."""
    if type(start) is not int or type(count) is not int:
        raise TypeError('start and count must be integers, not bool')
    if start < 0 or not 0 <= count <= MAX_REQUEST:
        raise ValueError('invalid selection')
    if method not in ('buffered', 'mapped'):
        raise ValueError('unknown method')
    with open(path, 'rb') as f:
        info = os.fstat(f.fileno())
        if not stat.S_ISREG(info.st_mode):
            raise FormatError('not a regular file')
        size = info.st_size
        if not HEADER.size <= size <= MAX_FILE_BYTES:
            raise FormatError('file size outside contract')
        header = f.read(HEADER.size)
        if len(header) != HEADER.size:
            raise FormatError('short header')
        magic, declared = HEADER.unpack(header)
        if magic != MAGIC or declared > MAX_RECORDS:
            raise FormatError('invalid header')
        if size != HEADER.size + declared * RECORD.size:
            raise FormatError('length mismatch')
        if start > declared or count > declared - start:
            raise ValueError('selection outside record range')
        if count == 0:
            return ()
        offset = HEADER.size + start * RECORD.size
        length = count * RECORD.size
        if method == 'buffered':
            f.seek(offset)
            block = f.read(length)
            if len(block) != length:
                raise FormatError('short selection')
            return _decode_selected(block, 0, count)
        base, delta, mapped_length = window_geometry(
            size, offset, length, mmap.ALLOCATIONGRANULARITY
        )
        with mmap.mmap(f.fileno(), mapped_length, access=mmap.ACCESS_READ,
                       offset=base) as mm:
            return _decode_selected(mm, delta, count)
```

Notes: a local blocking buffered file read is expected to return requested bytes unless EOF or failure; explicit length checks reject short data. The map consumes a descriptor for the stable file; no view or lazy iterator escapes. The mapping begins at an aligned prefix, but the decoder starts at the requested relative offset. The declared count is bounded before multiplying; Python integers do not wrap, yet large untrusted values still cause unsafe resource requests in many systems. The public selection limit is applied before opening the file. The caller must not pass a pipe/device path (opening it may block before `fstat`) or path controlled by an untrusted concurrent actor. The code is an educational reader, not an external ingestion security boundary.

### 7.4 Demonstration 8 — Known-answer fixture

Save as `window_demo.py` beside the module.

```python
from pathlib import Path
from tempfile import TemporaryDirectory
from window_reader import read_records, FormatError

fixture = bytes.fromhex('4d52303100000002 00000001fffe0001 00000102012c0000')
with TemporaryDirectory() as folder:
    path = Path(folder) / 'fixture.bin'
    path.write_bytes(fixture)
    for method in ('buffered', 'mapped'):
        print(method, read_records(path, 1, 1, method=method))
    print(read_records(path, 2, 0, method='mapped'))
    path.write_bytes(fixture[:-1])
    try:
        read_records(path, 0, 1, method='mapped')
    except FormatError as exc:
        print(str(exc))
```

Expected output:

```text
buffered ((258, 300, 0),)
mapped ((258, 300, 0),)
()
length mismatch
```

The fixture is defined independently as known bytes, rather than using the same encoder as the reader. The file is modified only after previous calls have closed all mappings and descriptors. Predict each row, then execute.

## 8. Automated verification

Save as `test_window_reader.py`. Run `python -m unittest -v test_window_reader` and then `python -O -m unittest -v test_window_reader`. The suite is a guided verification baseline, not a substitute for your own tests. All actual fixtures are tiny, local, self-generated and stable during reading. `mock.patch` is used only to observe a call boundary or simulate a documented failure; the normal file and mapping paths use real I/O. A failed negative test must not be removed merely to make the suite pass.

```python
import mmap
import struct
import unittest
from pathlib import Path
from tempfile import TemporaryDirectory
from unittest.mock import patch
from window_reader import (
    HEADER, RECORD, MAX_FILE_BYTES, MAX_RECORDS, MAX_REQUEST,
    FormatError, read_records, window_geometry,
)

FIXTURE = bytes.fromhex('4d52303100000002 00000001fffe0001 00000102012c0000')
ROWS = ((1, -2, 1), (258, 300, 0))
METHODS = ('buffered', 'mapped')

class WindowTests(unittest.TestCase):
    def setUp(self):
        folder = TemporaryDirectory()
        self.addCleanup(folder.cleanup)
        self.path = Path(folder.name) / 'snapshot.bin'
        self.path.write_bytes(FIXTURE)

    def test_known_answer(self):
        for method in METHODS:
            with self.subTest(method=method):
                self.assertEqual(read_records(self.path, 0, 2, method=method), ROWS)
                self.assertEqual(read_records(self.path, 1, 1, method=method), ROWS[1:])

    def test_empty_selection_no_map(self):
        with patch('window_reader.mmap.mmap', side_effect=AssertionError('unexpected map')):
            self.assertEqual(read_records(self.path, 2, 0, method='mapped'), ())
            self.path.write_bytes(b'MR01\x00\x00\x00\x00')
            self.assertEqual(read_records(self.path, 0, 0, method='mapped'), ())
            self.assertEqual(read_records(self.path, 0, 0, method='buffered'), ())

    def test_geometry(self):
        self.assertEqual(window_geometry(8192, 4101, 12, 4096), (4096, 5, 17))
        self.assertEqual(window_geometry(8192, 4101, 12, 65536), (0, 4101, 4113))
        self.assertEqual(window_geometry(8, 7, 1, 4), (4, 3, 4))
        for args in ((8, 8, 1, 4), (8, 0, 0, 4), (8, -1, 1, 4), (8, 0, 1, 0)):
            with self.subTest(args=args), self.assertRaises(ValueError):
                window_geometry(*args)
        with self.assertRaises(TypeError):
            window_geometry(8, True, 1, 4)

    def test_every_truncated_prefix(self):
        for length in range(len(FIXTURE)):
            self.path.write_bytes(FIXTURE[:length])
            for method in METHODS:
                with self.subTest(length=length, method=method), self.assertRaises(FormatError):
                    read_records(self.path, 0, 1, method=method)

    def test_header_and_trailing_data(self):
        for data in (b'BAD!' + FIXTURE[4:], FIXTURE + b'!',
                     b'MR01' + (MAX_RECORDS + 1).to_bytes(4, 'big')):
            self.path.write_bytes(data)
            with patch('window_reader.mmap.mmap', side_effect=AssertionError('unexpected map')):
                for method in METHODS:
                    with self.subTest(data=data[:8], method=method), self.assertRaises(FormatError):
                        read_records(self.path, 0, 1, method=method)

    def test_request_validation(self):
        for start, count in ((-1, 1), (0, -1), (0, MAX_REQUEST + 1), (3, 0), (2, 1)):
            for method in METHODS:
                with self.subTest(start=start, count=count, method=method), self.assertRaises(ValueError):
                    read_records(self.path, start, count, method=method)
        for start, count in ((True, 1), (0, False), (0.0, 1)):
            with self.assertRaises(TypeError):
                read_records(self.path, start, count)
        with self.assertRaises(ValueError):
            read_records(self.path, 0, 1, method='unknown')

    def test_selected_semantics(self):
        self.path.write_bytes(FIXTURE[:16] + bytes.fromhex('00000102012c0002'))
        for method in METHODS:
            self.assertEqual(read_records(self.path, 0, 1, method=method), ROWS[:1])
            with self.assertRaisesRegex(FormatError, 'invalid selected record'):
                read_records(self.path, 0, 2, method=method)
        self.path.write_bytes(FIXTURE[:8] + bytes.fromhex('00000000fffe0001') + FIXTURE[16:])
        for method in METHODS:
            with self.assertRaises(FormatError):
                read_records(self.path, 0, 1, method=method)

    def test_max_file_and_request(self):
        data = HEADER.pack(b'MR01', MAX_RECORDS) + RECORD.pack(1, -32768, 0) * MAX_RECORDS
        self.assertEqual(len(data), MAX_FILE_BYTES)
        self.path.write_bytes(data)
        expected = ((1, -32768, 0),) * MAX_REQUEST
        for method in METHODS:
            self.assertEqual(read_records(self.path, MAX_RECORDS - MAX_REQUEST, MAX_REQUEST,
                                          method=method), expected)
        self.path.write_bytes(data + b'!')
        for method in METHODS:
            with self.assertRaisesRegex(FormatError, 'file size outside contract'):
                read_records(self.path, 0, 1, method=method)

    def test_aligned_window_real(self):
        g = mmap.ALLOCATIONGRANULARITY
        if g > MAX_FILE_BYTES - 16:
            self.skipTest('nonzero aligned window outside teaching file cap')
        index = g // RECORD.size + 1
        rows = [(i + 1, i % 101, i % 2) for i in range(index + 1)]
        self.path.write_bytes(HEADER.pack(b'MR01', len(rows)) +
                              b''.join(RECORD.pack(*row) for row in rows))
        self.assertEqual(read_records(self.path, index, 1, method='mapped'), (rows[index],))

    def test_map_closed_on_success_and_failure(self):
        real_map = mmap.mmap
        created = []
        def observe(*args, **kwargs):
            mm = real_map(*args, **kwargs)
            created.append(mm)
            return mm
        with patch('window_reader.mmap.mmap', side_effect=observe):
            self.assertEqual(read_records(self.path, 0, 2, method='mapped'), ROWS)
            self.path.write_bytes(FIXTURE[:16] + bytes.fromhex('00000102012c0002'))
            with self.assertRaises(FormatError):
                read_records(self.path, 0, 2, method='mapped')
        self.assertEqual(len(created), 2)
        self.assertTrue(all(mm.closed for mm in created))
        self.path.unlink()
        self.assertFalse(self.path.exists())

    def test_mapping_failure_propagates(self):
        with patch('window_reader.mmap.mmap', side_effect=OSError('simulated failure')):
            with self.assertRaisesRegex(OSError, 'simulated failure'):
                read_records(self.path, 0, 1, method='mapped')
        self.assertEqual(read_records(self.path, 0, 1), ROWS[:1])

    def test_missing_file_propagates(self):
        self.path.unlink()
        with self.assertRaises(FileNotFoundError):
            read_records(self.path, 0, 1)

if __name__ == '__main__':
    unittest.main()
```

Expected summary on a supported OS whose allocation granularity fits the lab: 12 tests run, all pass. If the real nonzero-offset case is skipped, report the skip and the platform constraint. Timing varies. The tests cover exact raw bytes, 24 truncated prefixes in both modes, malformed magic and length, empty selection, request bounds, semantic validation, maximum format size, aligned offsets, close-on-exception, missing file and an injected operational failure. They do not reproduce real concurrent truncation or certify all possible operating-system behavior.

### 8.1 Independent verification plan

Before trusting a successful test run, write an independent oracle using `int.from_bytes` and manually calculated offsets. Compare both strategies against the oracle for many selections in a small generated file. For each geometry check, verify `base % G == 0`, `base + delta == start`, `base + mapped_length == start + length`, and `0 <= delta < G`. Include the last valid record and header-only case. For a deliberate regression, modify only a scratch copy of the implementation to ignore invalid flags, then run the unchanged original tests. They should fail. Restore the implementation and rerun the suite. Do not modify the test expectations or use `-O` to skip validation. The learning evidence must include the observed failure and restoration, not just a green summary.

## 9. Resource costs, profiling and engineering design

### 9.1 Complexity and budget reasoning

Let `S` be total file bytes, `k` be selected records, `R` be fixed record width, `G` be alignment granularity, `C` be buffered chunk size and `M` the needle length. In the guided reader, header work is fixed, selected decoding is O(k) with fixed R, and returned tuples occupy O(k) Python object space. Buffered read copies kR bytes into a Python object; the mapping reserves `delta + kR` virtual bytes, potentially covering more than the selected range. Physical residency and page fault behavior cannot be predicted exactly by those formulas. No entire-file Python allocation is made in either reader. OS caching and Python buffering introduce other costs. The application caps do not establish a hard native-memory quota.

| Operation | Data/space consideration | Typical trade-off |
|---|---|---|
| `f.read()` on entire file | Python bytes allocation proportional to file size | Simple but poor default for large or untrusted data. |
| `f.seek` + bounded read | Requested bytes plus buffering and result objects | Good for small selections, simple lifetime. |
| Full-file read-only map | Virtual mapping proportional to file size; residency depends on accesses | Repeated random reads or searches on stable files; address space may be limiting. |
| Aligned mapping window | Requested bytes plus alignment prefix | Bounds mapped range; setup per window can be costly. |
| `mm[:]` | Copies entire mapped interval to bytes | Undermines copy avoidance. |
| `unpack_from(mm, offset)` | Creates decoded Python values without explicit intermediate slice | Useful with explicit schemas and careful bounds. |
| Buffered pattern scan | O(C + M) temporary bytes per step; total work depends on search and overlap | Good sequential strategy; explicit carry needed. |

For the maximum request (64 records) the selected bytes are 512. On a system with G = 4096, at most 4095 extra prefix bytes can be mapped; the formula gives 4607 bytes (loose bound; record alignment may reduce it). On a system with G = 65536, the same arithmetic gives 66047 bytes, but the whole-file cap 65544 further limits the actual mapping. Do not mistake these bounds for resident memory or exact overhead. If reads span many windows, total time includes setup and page accesses; a small O(k) Python loop does not bound storage latency.

### 9.2 Fair measurement protocol (optional micro-lab)

Measure with identical, prevalidated data and identical selected results. Use synthetic files only, at most 1 MiB. Do not change system cache settings, require privileges, benchmark a production disk or use uncontrolled repetition. Separate these comparisons:

1. End-to-end: open, validate, read or map, decode, close; includes setup.
2. Repeated access: same already-open file or mapping, same offsets and same decoded work; excludes setup. Do not compare one method's setup against the other's reuse.
3. Sequential versus scattered access: fixed reproducible order, same number of records, same output checks. Random access may revisit pages; document that.

**Demonstration 9 — reproducible comparison harness (no fixed timing claim)**

Save as `compare_windows.py` beside `window_reader.py`.

```python
import platform
import statistics
import sys
from pathlib import Path
from tempfile import TemporaryDirectory
from time import perf_counter_ns
from window_reader import HEADER, RECORD, read_records

rows = tuple((i + 1, i % 100, i % 2) for i in range(1024))
selections = (0, 127, 511, 1023, 256, 15, 800, 400)
with TemporaryDirectory() as folder:
    path = Path(folder) / 'sample.bin'
    path.write_bytes(HEADER.pack(b'MR01', len(rows)) +
                     b''.join(RECORD.pack(*row) for row in rows))
    print(sys.version.split()[0], platform.system(), platform.machine())
    print('file bytes', path.stat().st_size)
    expected = tuple(rows[i] for i in selections)
    def run(method):
        return tuple(read_records(path, i, 1, method=method)[0] for i in selections)
    for method in ('buffered', 'mapped'):
        if run(method) != expected:
            raise RuntimeError('wrong warm-up result')
    samples = {method: [] for method in ('buffered', 'mapped')}
    for trial in range(6):
        order = ('buffered', 'mapped') if trial % 2 == 0 else ('mapped', 'buffered')
        for method in order:
            begin = perf_counter_ns()
            actual = run(method)
            elapsed = perf_counter_ns() - begin
            if actual != expected:
                raise RuntimeError('wrong timed result')
            samples[method].append(elapsed)
    for method in ('buffered', 'mapped'):
        print(method, 'median ns/batch', statistics.median(samples[method]))
```

Expected output structure (timings and platform vary): Python version, OS and architecture; `file bytes 8200`; two labeled nonnegative median durations in nanoseconds per batch of eight selections. The code warms both approaches, alternates order and validates every result. It is a tiny end-to-end warm-ish experiment, not a cold-cache or throughput benchmark. Record raw samples if you extend it. Convert nanoseconds to milliseconds by dividing by 1,000,000; median per batch is not per-record latency. With six trials, a median is descriptive, not statistical proof of a universal winner. No speedup is promised. Do not extrapolate this experiment to remote storage, very large models or concurrent services. For production evaluation, record dataset size, access distribution, warm/cold conditions, storage, Python and OS versions, memory metric definition, page-fault statistics and error handling; profile under an authorized resource envelope. Later Module 21 covers richer measurement.

### 9.3 Real-world choices

| Engineering area | Application | Key constraint |
|---|---|---|
| Software/backend engineering | Fixed-record indexes, local lookup tables | Immutable snapshots and bounded offsets. |
| Data engineering | Local binary partitions and fixed-width staging data | Explicit schema; columnar/compressed formats need real format-aware readers. |
| DevOps/SRE | Inspect archived stable telemetry segments | Never map actively rotated or truncated logs without coordination. |
| ML engineering | Read numeric arrays and local feature snapshots | Shape, dtype, endian and provenance validation; prefer established format libraries. |
| MLOps | Load immutable versioned artifacts from a verified cache | Ownership, digest/provenance and publication; mapping alone cannot make an unsafe loader safe. |
| Generative AI and infrastructure | Read regions of trusted model weights or embedding indexes | Address-space, page cache, cold-start and storage behavior; no GPU-memory or latency savings inferred. |
| Agentic AI | Inspect bounded binary tool outputs or local indexes | Tool permissions and file trust must be enforced separately; no automatic execution/deserialization. |

A tensor library may implement file mapping internally, but mapping bytes does not prove a valid model format or eliminate conversion to device memory. A compressed stream is not normally randomly indexable in its expanded representation without an appropriate index/format. Do not map unknown serialized Python artifacts and then unpickle them; Topic 06's trust boundary still applies.

## 10. Systematic debugging and common pitfalls

| Symptom | Likely cause | Investigation and correction |
|---|---|---|
| `ValueError`/`OSError` constructing map | Empty file, misaligned offset, unsupported access or invalid length | Check descriptor size, granularity, permissions and explicit contract; do not retry with a larger size. |
| `struct.error` | Wrong format or insufficient bytes | Compare `calcsize`, header count, byte offsets and bounds before decode. |
| Wrong record decoded | File-relative offset passed as mapping-relative | Trace `base`, `delta`, record width and requested index; compare known bytes. |
| `TypeError` on assignment | Read-only mapping | Correct the design; do not silently elevate permissions. |
| `BufferError` closing map | Active view/iterator holds a buffer export | Release child and parent views, exhaust or discard buffer-retaining iterators, then close mapping. |
| File unchanged after edit | `ACCESS_COPY` or unflushed/unpublished data | Check mode, writer flush and persistence design; use isolated fixtures. |
| RAM rises despite mapping | Pages touched, private copy-on-write, large slice or returned Python objects | Inspect distinct memory metrics; narrow windows and avoid unnecessary copies. |
| Windows deletion failure | Live handle or mapping | Close every export/map/file before directory cleanup. |
| Process termination on external truncation | Invalidated backing storage | Avoid mutable mapped files; use owned stable snapshots. Do not attempt a crash reproduction. |
| Benchmark faster one run, slower next | Cache, scheduling, setup or workload differences | Compare like-for-like repeated samples and output equality; do not discard inconvenient runs. |

A syntax error prevents valid Python code from being parsed; a runtime exception occurs during execution; a logic error may produce a plausible but incorrect result without raising. Debugging procedure: record expected bytes and selected indices; derive absolute offsets on paper; print sanitized diagnostic values (`size`, `declared`, `base`, `delta`, `length`); check exact file length and method; isolate the smallest fixture reproducing the problem; write a negative test; fix the cause, not the test. For exceptions, inspect the final exception type/message and first relevant frame in your code. Separate a malformed data contract (`FormatError`) from invalid function arguments (`ValueError`/`TypeError`) and operational failures (`OSError`, including `FileNotFoundError`). A programming defect such as a miscomputed offset must not be reported as a successful empty result. Avoid logging file contents, credentials, private paths or other sensitive data in production diagnostics.

## 11. Independent programming exercises

Do not copy the guided implementation as your entire answer. Work without AI for the first attempt. Each exercise requires a design note, a runnable script, at least one normal and one negative test, and a short explanation of what is copied or borrowed. Use only temporary, self-generated fixtures. Keep every file within 1 MiB, every requested result within 512 bytes unless explicitly smaller, and never simulate a real concurrent truncation.

### Exercise 1 — Prefix inspector (beginner)

Implement `inspect_prefix(path, n)` accepting an integer from 0 to 16. Return a bytes snapshot of the first `min(n, size)` bytes of a stable file. Empty file and zero request return `b''` without mapping. Reject negative n and Boolean values. For `b'ABCD'`, n=3 returns `b'ABC'`; n=10 returns `b'ABCD'`. Use a read-only mapping only when needed. Prove the bytes snapshot survives cleanup and your file can be deleted afterwards.

### Exercise 2 — Geometry calculator (beginner/intermediate)

Write a pure function for aligned windows without importing the mapping constructor. Input file size, requested offset, positive length and granularity; return aligned base, relative offset and map length. Reject invalid bounds, zero/negative granularity, Boolean arguments and zero-length requests. Use independently calculated oracles: `(8192, 4101, 12, 4096) -> (4096, 5, 17)` and `(100, 99, 1, 64) -> (64, 35, 36)`. Generate combinations around boundaries for artificial granularities 4 and 16. Assert the mapping end equals the requested end; no unsafe mapping is needed to test arithmetic.

### Exercise 3 — Boundary-aware binary search (intermediate)

Build a buffered scanner and mapped comparator for a stable synthetic binary file of at most 128 bytes. Require a nonempty needle of at most 8 bytes and chunk size 1–16; return first match or -1. Check total input size before scanning; do not accumulate all chunks. Fixture `b'abcNEEDLExyz'` has `b'NEEDLE'` at 3; `b'abc'` at 0; `b'xyz'` at 9; absent `b'ZZ'` returns -1. Test a one-byte needle, empty-file policy, repeated and boundary-spanning matches. Compare each strategy with an independent expected-offset table.

### Exercise 4 — Isolated field editing (intermediate)

Build a disposable four-byte big-endian counter fixture. Implement a checked fixed-width edit of a private copy and a separate shared mapping; accept integer values 0–65535 (deliberately smaller than the unsigned 32-bit field). Reject Boolean, negative or oversized values before editing. Initial counter 7; new value 258. Expected original bytes after `ACCESS_COPY` are `00000007`, after `ACCESS_WRITE` plus flush they are `00000102`. Reopen after closing all mappings; never modify a real file. Explain why this is not a durable transaction and why a read-only map is not an authorization mechanism.

### Exercise 5 — Independent record lookup (advanced within scope)

Design a new teaching format with a four-byte magic `b'IDX1'` followed by at most 32 unsigned 16-bit big-endian values. Derive count from file size; reject missing/wrong magic, odd trailing byte and oversized data. Read indices 0–31 with a mapped and buffered path; reject out-of-range selections. Known fixture `4944583100010102ffff` returns 1, 258, 65535 at indices 0, 1, 2. Your implementation must not depend on the MR01 reader. Verify final valid index, header-only data, wrong index type, invalid lengths and file cleanup. Compare `int.from_bytes` oracle with `struct.unpack_from` behavior.

### Exercise 6 — Evidence-driven decision (advanced within scope)

Extend the measurement harness with sequential and deterministic scattered selections. Use a maximum 64 KiB synthetic file, at most eight selections per batch and six measured repetitions for each configuration. Report environment, file size, selection order, units, individual samples, median and output verification. Compare both end-to-end methods; optionally add a separately labeled reuse experiment. Explain which approach you would choose for a single record, a repeated read-only local lookup workload, a mutable external log and a nonseekable stream. No required winner. If actual timing is unavailable, report blocked evidence rather than invent results.

## 12. Lesson mini-project — Immutable Snapshot Window Auditor

### 12.1 Problem and deliverables

A data engineer receives versioned synthetic telemetry snapshots in the MR01 teaching format. Build a small auditor that validates selected windows, compares two access strategies, and records accepted or rejected jobs without retaining any mappings. This is a lesson-sized project, not the module capstone. Use the guided reader as an API reference, but independently design the orchestration, fixture generation, oracle and tests.

Use a scratch workspace such as `window-auditor/` containing `reader.py`, `audit.py`, `test_audit.py` and `README.md`; these are learner-created files, not additions to the canonical curriculum tree. No external dependencies. Use `TemporaryDirectory`, binary I/O and `mmap`, `struct`, `unittest`. The project does not accept arbitrary external paths, run concurrent writers or deserialize data. All input files must be generated by the project itself and stable for each audit call.

### 12.2 Contracts

- Batch of at most eight jobs, each a path to an owned regular-file fixture and a start/count pair. Reject an oversized batch before processing.
- Each file follows MR01 and is at most 65544 bytes; each job requests at most 64 records. Maximum total selected bytes for accepted jobs: 1024. Reserve capacity before a job runs; rejected jobs publish no result or selected bytes.
- Run buffered and mapped strategies on the same stable fixture. Check equality and compare known expected values in tests. Never count a mismatch as accepted. Treat operational I/O or mapping failure as `operational_error`, not valid empty data.
- Report per job `accepted`/`rejected`/`operational_error`, requested count, a safe reason code and accepted selected-byte count; no raw private paths or payloads in a public report. Sum accepted bytes and counts separately from attempted input. If comparison fails, reject with `mismatch` and do not publish rows. The report is not proof of whole-file semantics.
- Clean up every fixture; file handles and views must not escape. No performance claim without actual comparable measurements. Keep total retained accepted result bytes within budget; the report itself is also bounded by the eight-job cap.

### 12.3 Known-answer audit fixture matrix

All bytes below are synthetic. `F = 4d52303100000002 00000001fffe0001 00000102012c0000` (spaces are visual grouping). Run jobs in order.

| Job | Fixture | Start, count | Expected classification | Accepted selected bytes |
|---|---|---|---|---:|
| 1 | F | 0, 2 | accepted | 16 |
| 2 | F | 1, 1 | accepted | 8 |
| 3 | `4d52303100000000` | 0, 0 | accepted | 0 |
| 4 | zero-byte file | 0, 0 | rejected, format | 0 |
| 5 | F without final byte | 0, 1 | rejected, format | 0 |
| 6 | F with magic `BAD!` | 0, 1 | rejected, format | 0 |
| 7 | F with last flag `0002` | 1, 1 | rejected, format | 0 |
| 8 | F | 2, 1 | rejected, selection | 0 |

Expected summary: 3 accepted jobs, 5 rejected jobs, 3 accepted records and 24 accepted selected bytes. For job 1 the oracle is `((1, -2, 1), (258, 300, 0))`; job 2 returns only the second row; job 3 returns `()`. These are expected results; execute your own project to establish actual evidence.

Additional acceptance fixtures: three valid 64-record jobs against an owned snapshot; the first two consume `2 × 64 × 8 = 1024` bytes, the third must be rejected before decoding (aggregate budget). Test a ninth job, missing file, injected mapping failure, injected comparison mismatch, and failure after a previous accepted job. Verify no partial rows for failed jobs. Fault injection for operational behavior is allowed only with clear disclosure and separate real I/O success tests. Use unchanged tests when introducing and restoring a controlled mutation.

### 12.4 Implementation milestones and acceptance

1. Write schema and failure taxonomy, implement independent byte oracle.
2. Implement and test bounded reader and auditor admission; enforce size limits before processing.
3. Compare both real read strategies; preserve ownership and check result equality.
4. Add fault handling, aggregate accounting, safe reporting and cleanup.
5. Run `python -m unittest discover -v` and optimized tests, record environment, outputs, failures and corrective actions. Explain design and trade-offs without AI.

Completion requires independently observed fixture results, budget enforcement, successful cleanup, reproducible commands, unchanged negative tests, and a demonstrated ability to modify an offset calculation without assistance. A project specification is not a completed implementation.

## 13. Knowledge assessment and mastery gate

Answer without looking at earlier sections. First explain, then demonstrate with a scratch script where appropriate.

1. Why can a 1 GiB virtual mapping have a much smaller resident footprint? Why can it still consume substantial RAM?
2. What happens to the source file after `ACCESS_COPY` and `ACCESS_WRITE` assignments? What does `ACCESS_READ` not protect against?
3. Given file size 9000, start 8193, length 7, granularity 4096, calculate base, relative offset, map length and exclusive file end.
4. Why is `mm[:]` not a zero-copy operation? What must happen to child views before closing the map?
5. Why does checking `fstat` not make concurrent truncation safe? Why is `try/except` not sufficient on Linux?
6. What is the difference between Python-file flushing, mapped flushing and a durable transaction?
7. Why reject empty physical files before mapping while allowing an empty selection of valid records?
8. Why does a buffered pattern scanner need overlap? How many carry bytes for a five-byte needle?
9. Is `len(mm)` necessarily backing-file size? Explain mapping-relative versus file-relative offsets.
10. Explain why a benchmark of eight warm reads cannot establish a universal performance winner.
11. For MR01 with 100 records, calculate expected file size and byte offset of record 99. What data has the reader actually validated when reading just that record?
12. How would you choose between a bounded buffered reader, a reused mapping and a nonseekable stream decoder?

Check numerical answers after attempting: Q3 base 8192, relative 1, length 8, exclusive end 8200. Q8 carry at most 4. Q11 size 808, offset 800. Other answers require a teach-back and evidence; do not memorize a single sentence as a substitute for reasoning.

### Completion evidence checklist

- [ ] Explain virtual versus resident memory, page-cache behavior and access locality.
- [ ] Independently calculate an aligned window and defend its bounds.
- [ ] Demonstrate mapping and buffered equivalence for known byte fixtures.
- [ ] Show read-only rejection, private and shared edits, and cleanup ordering on an isolated fixture.
- [ ] Run both normal and optimized tests; record skipped cases honestly.
- [ ] Demonstrate an invalid record and a controlled test-detected mutation; restore and rerun.
- [ ] Complete independent exercises and mini-project with actual evidence, including resource limits and cleanup.
- [ ] Explain why the solution is not safe for adversarial mutable files and why benchmark findings are limited.
- [ ] Independently modify one feature, explain each changed line and write a new regression test without AI.

Suggested evidence record (copy into your scratch repository):

```text
Date / Python version / OS / architecture:
Allocation granularity / page size:
Fixture schema / known hex / expected result:
Command / actual stdout or test summary / skips:
Negative case / actual error / cleanup evidence:
Mutation introduced in scratch copy / detected failure / restoration:
Resource budget / actual selected bytes / measurement conditions:
My independent change and explanation:
Unresolved prerequisite or platform limitation:
Status: not started | in progress | blocked | passed with observed evidence
```

Use AI as a reviewer only after your independent attempt. Check every proposed API, run code yourself, keep tests intact and compare observed results to independent oracles. AI-generated code or a completed document does not establish your mastery. Do not move past a critical failed competency just because other tasks passed.

## 14. Compatibility, scope boundaries and next learning

The examples target Python 3.13 on an OS supporting `mmap`, `tempfile`, `struct` and ordinary file operations. Standard library only. Mapping constructor parameters, alignment, permissions, `seek` return values, file deletion, error classes/messages and memory accounting vary by OS and version; use explicit `access`, portable file modes, runtime granularity and the nested lifetime contract. On constrained or unsupported platforms, use bounded buffered I/O, record mapping practice as blocked and obtain an appropriate authorized lab. Do not treat a single execution as cross-platform validation.

Review Topic 01 for view lifetimes, Topic 02 for portable layouts, Topic 09 for incremental text boundaries, Topics 07 and 10 for decompression budgets and hostile intake. Computer Fundamentals owns OS internals; Module 21 owns deeper profiling. Data engineering and ML specialization own actual columnar formats, tensors and production artifact readers. This lesson does not introduce new canonical format requirements for the module project.

The next scheduled file is `../Projects/01-unicode-and-binary-record-parser.md` (category 69/88, module 11/16). Its existing roadmap contract is unchanged: magic `Q1`, unsigned 16-bit big-endian payload byte length, maximum 64 bytes, UTF-8 with strict decoding and NFC only for the designated field. Memory mapping is an optional read-only comparison on trusted stable fixtures; a bounded buffered parser remains the baseline. MR01 and IDX1 are separate teaching examples. The next file supplies the actual project specification; do not treat the preview as authorization to change its schema. Complete the current learning evidence before beginning the project.
