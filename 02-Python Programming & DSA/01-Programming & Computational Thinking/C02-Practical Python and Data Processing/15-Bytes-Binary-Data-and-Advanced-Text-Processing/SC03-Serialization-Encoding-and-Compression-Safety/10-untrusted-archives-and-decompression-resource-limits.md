# 10 — Untrusted Archives and Decompression Resource Limits

**Discipline:** Python Programming & DSA · **Stage:** Programming & Computational Thinking  
**Category:** C02 — Practical Python and Data Processing · **Module:** 15 — Bytes, Binary Data and Advanced Text Processing  
**Subcategory:** SC03 — Serialization, Encoding and Compression Safety  
**Scheduled position:** Category 67/88; module 09/16 (topic number 10).  
**Baseline:** Python 3.13, standard library only. Suggested study time: 5–8 hours, depending on prerequisite fluency.

## 1. Purpose, prerequisites and learning outcomes

A data pipeline receives a small compressed bundle of text records. Its business requirement is to accept valid records, not to give the uploader permission to create arbitrary files, consume all storage, or decide what code runs on the server. Opening an archive therefore crosses two boundaries: interpreting bytes and creating filesystem objects. A successful decompression is only one part of the job.

By the end of this lesson you should be able to:

- Explain the difference between a compressed stream, an archive, a member and the extracted filesystem object.
- Identify untrusted metadata, unsafe path components, links, special files, duplicate destinations and nested archives.
- Design a conservative admission policy and produce a report without extracting rejected members.
- Calculate per-member, aggregate, member-count and elapsed-time budgets independently.
- Implement bounded streaming extraction of small trusted ZIP and uncompressed TAR fixtures into a private temporary directory; verify cleanup on rejection.
- Explain the difference between metadata preflight, actual returned bytes, library internal resources and OS-enforced quotas.
- Compare Python-version-dependent extraction protections and defend why no filter alone is a security boundary.

### 1.1 Prerequisite check

The required earlier material is topic 15.07 (Base64, zlib, gzip and stream compression), module 14 topic 09 (`09-shutil-tempfile-zipfile-and-tarfile.md`), and module 07 topic 12 (`12-safe-paths-file-overwrite-and-untrusted-input-basics.md`). Revisit topic 15.01 for bytes, 15.02 for framing and declared lengths, 15.09 for stream boundaries, and 15.06 for the deserialization trust boundary. You should already know `with`, exceptions, loops, file modes and basic `pathlib` operations. Later security material develops threat modeling and isolation further.

Before starting, explain why `read(8)` might return fewer than eight bytes, why a declared length cannot be trusted, and why a gzip checksum cannot identify an authorized sender. Predict what happens to a `TemporaryDirectory` after leaving its context. If these are unclear, revisit the prerequisite lessons before implementing the lab.

**Safety rule for all exercises:** use only the tiny self-generated fixtures shown or specified here, inside a private scratch directory. Do not download unknown archives, create real resource-exhaustion bombs, extract deliberately unsafe names, construct symlinks on disk, or escalate privileges. An invalid member name is a string in an admission manifest; test rejection of that string rather than writing outside a directory. Link and device examples are metadata only. The budgets are deliberately low enough to demonstrate failures with harmless samples. Never replace a fixture with a live customer upload.

### 1.2 Learning sequence

Read §§2–5, predict each demo, execute it in a clean scratch script, vary one small value, and record the expected and observed behavior. Then write the files in §§6–8, execute the tests, trace a failure with a debugger, complete the independent exercises and mini-project, and defend your decisions without AI. The expected outputs here are teaching oracles, not records of your own execution.

## 2. Archive fundamentals and threat boundaries

### 2.1 Different layers solve different problems

| Layer | Example | Purpose | Not guaranteed |
|---|---|---|---|
| Binary-to-text encoding | Base64 | Represent bytes using printable symbols | Secrecy, compression |
| Compression | zlib, gzip | Reduce representation size on suitable data | Authenticity, bounded expansion |
| Archive/container | ZIP, TAR | Group member data with metadata | Safe paths, valid content |
| Application schema | A versioned record | Interpret content and its constraints | Authorized origin |
| Authentication | Verified signature or authenticated channel | Establish integrity and origin under a trust model | Benign content or bounded work |

ZIP usually stores member compression separately and includes a central directory describing entries. TAR organizes headers and member data sequentially, with padding; it is often compressed as a whole (for example, `.tar.gz`). Gzip alone has no directory of ordinary archive entries. Treat extensions and magic bytes as hints, not as proof of format or safety. A package may be signed yet still contain more data than your service can handle.

An archive member is a named logical entry. Some represent regular files; others represent directories, symbolic links, hard links, or special filesystem objects. Metadata can also describe file mode, ownership, times, compressed size, expanded size, checksums or format extensions. Do not grant the archive authority to choose the host filesystem layout.

### 2.2 Where a trust boundary occurs

```text
External bytes ──> intake size cap ──> isolated parser
                                       │
                          metadata admission + policy
                                       │
                          bounded member data stream
                                       │
                          private temporary staging
                                       │
                           content/schema validation
                                       │
                          controlled publication or reject
```

The parser itself is exposed to input, even if no file is extracted. ZIP metadata may be collected at open time; TAR extension headers may be processed before a member is returned. A member-count check in your loop does not automatically bound allocations inside the parser. An intake byte cap limits one input representation, not all possible CPU, memory or disk effects. The outer supervisor must also constrain resources if inputs are truly untrusted.

Define trust in terms of who produced the bytes, who can modify them, and what authority the service grants. A file's location on disk, its suffix, a hash provided by the sender, a passing CRC, or a familiar uploader name alone is insufficient. A hash compared against an independently trusted expected digest can detect changes; a checksum is not cryptographic authentication. Do not load pickle, marshal or shelve artifacts after extraction simply because the bundle passed its archive checks.

### 2.3 Threat model and consequences

| Risk | Why it matters | Primary control in a restricted design |
|---|---|---|
| Unsafe path | Writes can escape an extraction root | Explicit destination-name policy |
| Absolute or drive-qualified name | Host-specific resolution can bypass intended root | Reject, not repair |
| Symlink or hardlink | A member may point at existing data or outside staging | Reject all link members; private root |
| Device, FIFO, socket, sparse file | Unexpected I/O, special semantics or logical size | Allow only supported regular-file types |
| Duplicate/colliding names | Overwrite or ambiguous record selection | Reject duplicates and platform-equivalent names |
| Excessive expansion | Disk, memory or CPU exhaustion | Input/output limits, isolation and deadlines |
| Too many small members | Metadata, inodes and per-file work grow | Member-count and name-length limits |
| Nested archive | Every layer can add work and output | Do not recursively unpack by default |
| Malformed/truncated member | Partial data may look valid | Complete reads, format error handling, no early publication |
| Parser/library bug | Policy checks may never run or may be bypassed | Patched dependencies and isolated execution |

A decompression bomb is an input designed to consume disproportionately large resources when interpreted or expanded. You do not need a dangerous fixture to learn rejection: a harmless nine-byte payload under an eight-byte policy tests the same boundary. High expansion is not inherently malicious; normal repetitive data also compresses well. Reject because a budget is exceeded, not because you inferred intent.

## 3. Path containment and metadata admission

### 3.1 Path semantics and portable policy

A relative name is interpreted relative to a directory. An absolute name can select a location independently of that directory. `..` can refer to a parent, and `.` to the current directory. POSIX commonly uses `/`; Windows also treats `\` as a separator and supports drive-qualified and UNC paths. A path that looks innocent on one OS can be dangerous or ambiguous on another.

Consider these strings only as manifest data (do not create files using them):

| Member name | Reason for rejection in the lab |
|---|---|
| `../report.txt` | Parent traversal |
| `/report.txt` | Absolute path |
| `C:report.txt` | Drive-relative Windows path |
| `folder/report.txt` | Nested directory not allowed by this contract |
| `folder\report.txt` | Backslash separator/ambiguity |
| `report.txt:other` | Colon and possible alternate stream semantics |
| `CON.txt` | Reserved device naming on Windows; uppercase also disallowed |
| `report.txt ` | Trailing-space ambiguity |
| `report.zip` | Unsupported suffix; no nested archive processing |

A general archive service may need directories, international names and case-insensitive filesystems. That requires a more sophisticated contract (components, normalization/collision policy, symlink-safe directory handling and target-platform rules). This lab does not implement that feature. It accepts a flat ASCII lowercase stem of 1–32 characters from `a-z`, `0-9`, `_`, `-`, plus `.txt`, with reserved Windows device stems excluded. It rejects rather than renames. This ensures the generated destination is a single component under a privately created directory. A `.txt` suffix is not content validation; bytes may contain anything, so downstream text decoding and schema checks remain necessary. The lab never recursively opens members.

Do not check containment with string `startswith`: `/work/safe-other` shares a prefix with `/work/safe` but is not a child. `Path.resolve()` and `is_relative_to()` are useful in a general design when applied to resolved paths, but resolving then opening is not atomic. A different process could replace a path component between those operations (time-of-check/time-of-use race). Private directories, no links, exclusive creation, least privilege, descriptor-relative no-follow operations where supported, and isolation are complementary controls. The lab assumes a trusted private parent with no concurrent writer and never extracts over an existing tree.

### 3.2 Pure metadata decisions

**Demo 1 — component-aware comparison, without touching the filesystem.**

```python
from pathlib import PurePosixPath, PureWindowsPath

root = PurePosixPath('/lab/safe')
other = PurePosixPath('/lab/safe-other/item.txt')
print(str(other).startswith(str(root)))
print(other.is_relative_to(root))
print(PureWindowsPath('C:report.txt').drive)
print(PureWindowsPath('C:report.txt').is_absolute())
```

Expected output:

```text
True
False
C:
False
```

A drive-relative name is not necessarily absolute, so checking only `is_absolute()` is inadequate. Pure paths do not perform filesystem resolution; they are appropriate for this illustrative comparison but are not a complete security filter.

**Demo 2 — classify a harmless metadata-only manifest.**

```python
import stat

manifest = [
    ('notes.txt', stat.S_IFREG | 0o600),
    ('link.txt', stat.S_IFLNK | 0o777),
    ('pipe.txt', stat.S_IFIFO | 0o600),
]
for name, mode in manifest:
    print(name, stat.S_ISREG(mode))
```

Expected output:

```text
notes.txt True
link.txt False
pipe.txt False
```

No filesystem objects are created. A symbolic link stores a reference to a target path; following it can redirect access outside the intended tree. A hardlink gives another name to an existing filesystem object (on a supporting filesystem); writing through it can modify the same underlying data. A FIFO can block waiting for a peer, a device node may access device-specific I/O, and a sparse file may have a logical size much larger than its allocated blocks. Those are useful filesystem features in other applications, not required for this data contract. TAR supplies distinct member types; ZIP has platform-dependent external attributes. ZIP Unix mode bits can identify some links and special types, but a missing mode is not proof of origin. In the restricted extractor we never restore permissions or create links; we manually create ordinary files from member bytes. Reject explicit special types and directory markers; check member name, compression method, encryption flag and size fields. Never call a generic extraction function and hope its defaults enforce your business policy.

### 3.3 Duplicates and semantic collisions

A ZIP may have multiple entries with the same name. Use individual `ZipInfo` objects when reading, not ambiguous string lookups. A case-insensitive filesystem could conflate `A.txt` and `a.txt`; some filesystems normalize Unicode representations or ignore trailing characters. The ASCII lowercase policy makes accepted names unambiguous for this small exercise; still reject duplicate accepted names. A real multilingual policy needs explicit normalization and collision checks without altering original content silently.

**Demo 3 — distinguish archive metadata from data.**

```python
import io
import zipfile

buf = io.BytesIO()
with zipfile.ZipFile(buf, 'w', compression=zipfile.ZIP_DEFLATED) as z:
    z.writestr('note.txt', b'hello')
with zipfile.ZipFile(io.BytesIO(buf.getvalue()), 'r') as z:
    info = z.infolist()[0]
    print(info.filename, info.file_size, info.is_dir())
    with z.open(info) as member:
        print(member.read(2), member.read(3), member.read(1))
```

Expected output:

```text
note.txt 5 False
b'he' b'llo' b''
```

The member read is bounded by a requested count, and a short read is not necessarily EOF. In a valid blocking binary stream `b''` indicates EOF. For ZIP, the standard library interprets the member metadata and checks CRC as applicable when the member is fully consumed. It is not an independent forensic verifier of every byte in the underlying compressed stream. In particular the public member reader can depend on declared sizes. Counting bytes returned by it bounds bytes the application writes; it does not prove the archive's physical compressed stream contains no additional concealed data. The same distinction applies to TAR, where member reads use header size and archive readers may tolerate some trailing data or end-marker conventions. If an exact canonical wire format is required, use a separately validated format/parser rather than this classroom subset.

**Demo 4 — regular TAR member versus a metadata-only link.**

```python
import io
import tarfile

buf = io.BytesIO()
with tarfile.open(fileobj=buf, mode='w:', format=tarfile.USTAR_FORMAT) as t:
    info = tarfile.TarInfo('note.txt')
    info.size = 3
    t.addfile(info, io.BytesIO(b'abc'))
with tarfile.open(fileobj=io.BytesIO(buf.getvalue()), mode='r:') as t:
    member = t.next()
    print(member.name, member.size, member.isfile())
    with t.extractfile(member) as source:
        print(source.read(3))
link = tarfile.TarInfo('reference.txt')
link.type = tarfile.SYMTYPE
print(link.issym(), link.isfile())
```

Expected output:

```text
note.txt 3 True
b'abc'
True False
```

TAR `extractfile` returns a readable file-like object for supported members (including some link cases), not a safe decision to materialize that member. Check type first. Use `r:` for uncompressed TAR, not automatic decompression, in this restricted lab. Compressed TAR needs an additional bounded outer decompression layer before parsing; do not simply substitute `r:*` and assume the compressed-input cap bounds intermediate expanded TAR headers and padding.

## 4. Resource budgets, expansion and time

### 4.1 Independent limits

A robust service has separate limits on the compressed intake (C), member count (N), individual expanded bytes (P), cumulative expanded bytes (A), name length, nesting depth, elapsed time, and concurrent jobs. A disk quota, inode quota, native-memory limit and CPU/process limit address resource consumption outside ordinary Python counters. Apply them before parsing begins. A policy may reject metadata early, but a streaming counter enforces actual returned output.

The roadmap's illustrative policy allows at most ten regular files and 1 MiB aggregate expanded bytes. Here we use those defaults, a 256 KiB per-file ceiling, 64 KiB total input ceiling, 4 KiB read chunks, and a five-second cooperative deadline. Limits are policy decisions, not universal recommended production thresholds. The test fixtures use much lower limits. 1 KiB = 1,024 bytes; 1 MiB = 1,048,576 bytes. A 1 MiB logical output budget does not include filesystem block rounding, metadata, input storage, temporary copies, or logging.

For a member with observed output `p` and previously accepted output `a`:

```text
remaining_member = P - p
remaining_total  = A - a - p
remaining        = min(remaining_member, remaining_total)
request          = min(chunk_size, remaining + 1)
```

The `+1` is a bounded sentinel. At zero remaining, a read of one byte distinguishes EOF from additional output. Reject before writing a block if its length exceeds either remaining budget. Do not pass zero to a decompressor API where zero means unlimited. Check actual bytes even after preflight; do not allocate a buffer of attacker-declared size.

Example: P = 8, A = 12, a = 7, p = 4. Member remaining is 4, aggregate remaining is 1, and with chunk size 4 the next request is 2. If two bytes are returned, reject both before writing them. If one is returned, the remaining aggregate budget becomes zero; only EOF is acceptable on the next probe. The already-staged prefix is not a publishable result.

**Demo 5 — numeric accounting.**

```python
member_cap, total_cap, prior, written, chunk = 8, 12, 7, 4, 4
remaining = min(member_cap - written, total_cap - prior - written)
print(remaining, min(chunk, remaining + 1))
print(len(b'xy') > remaining)
print(1024 * 1024, 256 * 1024, 64 * 1024)
```

Expected output:

```text
1 2
True
1048576 262144 65536
```

### 4.2 Compression ratios and nested archives

Define expansion ratio as expanded bytes divided by compressed bytes, when the denominator is positive. A 12-byte result from a 4-byte representation has ratio 3.0. These illustrative values are not a claim that any particular archive has those sizes. A zero compressed size needs a special policy: do not divide by zero. A ratio by itself cannot enforce an absolute disk limit; a ratio of 2 can still be huge on a large input. A high ratio can be legitimate on a tiny sample. Size fields in headers can be inaccurate or malicious. Use the ratio as a diagnostic or supplemental admission signal, not the sole guard.

If one archive contains another, each processing stage can amplify the prior stage. Conceptually, factors of 3 and 4 give a factor of 12 relative to the original data for that path, ignoring framing overhead. An outer output limit does not reset at the next layer. If recursion is genuinely needed, enforce a maximum depth, total members and cumulative bytes across the complete job, and charge intermediate bytes and work. The lab depth is one archive layer; inner contents stay opaque. It does not perform recursive signature detection.

**Demo 6 — safe size and ratio observation.**

```python
import zlib

raw = b'abc' * 4
packed = zlib.compress(raw)
print(len(raw), len(packed) > 0)
print(zlib.decompress(packed) == raw)  # trusted tiny fixture only
print(round(12 / 4, 1), 3 * 4)
```

Expected output:

```text
12 True
True
3.0 12
```

One-shot decompression is used only for the locally generated 12-byte sample. For the outer compression layer of a real design, reuse the earlier topic's single-stream bounded decoder (`decompressobj`, positive `max_length`, `unconsumed_tail`, `eof`, trailing-data policy and staged result). An archive reader adds further costs even when the decompressed TAR byte length is limited. Do not feed arbitrary compressed data to `zlib.decompress` and check its length afterward: the allocation already occurred.

### 4.3 Duration and cancellation

Use `time.monotonic()` for elapsed-time checks. Wall-clock timestamps are useful for incident records, but time-of-day corrections can make them unsuitable for measuring a duration. Set one deadline per job, not one per member. Check before and after parsing, reads and writes; a cooperative check can reject as soon as control returns. It cannot interrupt a blocked read, long native decoder call, metadata parsing, close or cleanup. A trusted monotonic clock is part of the control mechanism, not a parameter supplied by the uploader.

For genuinely hostile workloads, use a supervisor with a hard wall-time deadline, kill and reap the worker if necessary, cap CPU/RAM/disk/inodes, disable unnecessary network access, limit file descriptors and concurrent jobs, and run without elevated privileges. OS-level controls are platform-specific; verify them in the actual deployment. A deadline around a Python function, thread or future is not necessarily cancellation of its underlying work. Cleanup after abrupt process termination requires a supervisor-owned quarantine and recovery process. Neither hard isolation nor hard timeouts are implemented in this lab.

**Demo 7 — deterministic deadline arithmetic (no sleeping).**

```python
started, duration = 100.0, 5.0
deadline = started + duration
for now in (104.0, 105.0, 106.0):
    print(now >= deadline)
```

Expected output:

```text
False
True
True
```

This is simulated time, not a benchmark. Equality with the deadline is considered expired. A real monotonic clock has an unspecified reference point; only differences or comparisons with a deadline derived from that same clock are meaningful.

## 5. Version-dependent protections and engineering policy

### 5.1 TAR and ZIP API choices

| API/feature | What it is useful for | What it does not establish |
|---|---|---|
| `tarfile.open(..., mode='r:')` | Read an uncompressed TAR | Authenticity, complete structural validation or bounded parser work |
| `TarFile.next()` / iteration | Inspect entries incrementally | Limits on hidden extension-header processing |
| `TarFile.extractfile(info)` | Read member data as a binary stream | Automatic approval of links or safe destination paths |
| `TarFile.extractall(filter='data')` | A layer of safer extraction rules | Hard resource quotas, rejection of every link, rollback |
| `ZipFile.infolist()` | Inspect central-directory entries | Safe metadata allocation before list construction |
| `ZipFile.open(info)` | Read a selected member, verify applicable ZIP integrity | Independent measurement of all raw decompressor output |
| `ZipFile.extractall()` | Convenience extraction | Your strict name, collision, member-count and aggregate policy |
| `zipfile.Path` | Traverse archive names | Automatic sanitization of untrusted names |

TAR extraction filters were introduced in Python 3.12 (some security changes may be backported). In 3.13 the historical fully-trusted default remains when no filter is configured; use explicit policy rather than depend on defaults. Python 3.14 changes the default to `data`. Even `data` may permit links within the destination and does not enforce all resource constraints; archive processing can leave partial results after an error. Feature-detect `hasattr(tarfile, 'data_filter')` and review the actual runtime documentation and patch level, rather than assuming that version numbers alone describe every security backport. Prefer supported patched versions. The guided lab does not call `extract` or `extractall`; it applies its narrower member policy and manually copies bytes into exclusively created ordinary files.

ZIP support for methods varies by Python version and installed optional modules. The lab admits only stored and DEFLATE members, rejects encrypted entries and uses explicit ZIP format selection. It ignores archived permissions and timestamps. A ZIP reader may normalize member names; check the original exposed name as well, including NUL. Do not extract to a shared destination or follow existing symlinks. Unsupported or ambiguous formats must fail closed. An archive with valid syntax is not necessarily suitable for this policy.

### 5.2 Failure handling and lifecycle

A safe staged workflow has clear ownership:

1. Upstream caller owns a bounded immutable `bytes` object and trusted private parent. An external stream must be capped before constructing that object (read incrementally up to limit plus one, not unbounded `read()`).
2. Archive reader and source buffer are owned by the extractor and closed before yielding the stage.
3. The extractor owns a new `TemporaryDirectory`; no archive member selects its location. No file is published until every member has passed preflight and actual copying.
4. A caller receives the staged directory and immutable admission report only after archive handles close successfully. It must not modify the directory, create links, persist paths beyond the context or publish before independent content validation.
5. On ordinary rejection, I/O error, or consumer exception, context managers close resources and remove the staging tree. Cleanup failures must be reported, not hidden. Process crashes, OS faults and hostile concurrent modifications are outside this guarantee.

Separate a policy rejection (bad name, limit, malformed archive) from an operational failure (disk full, permission problem). A retry of the same policy-rejected input with a larger budget is not a safe automatic recovery. Return a stable reason code, avoid printing raw member paths or private content, record sanitized audit details and release resources. Use explicit exceptions rather than `assert` for runtime validation, because optimized Python can remove assertions.

## 6. Guided practical coding — restricted archive admission and staging

### 6.1 Contract and implementation plan

Implement `archive_gate.py` in your scratch working directory, not as a new canonical curriculum file. The function is an educational extractor for tiny self-generated fixtures, with a defensive design but not a production sandbox. It supports flat regular-file ZIP (stored or DEFLATE) and uncompressed TAR (ordinary regular types, no sparse or effective PAX metadata). It rejects unsupported formats, duplicate names, declared budget overflow, invalid names, explicit nonregular types, ZIP encryption and disallowed compression methods. Empty archives and empty files are permitted when valid for the reader. It validates member count, declared sizes, actual returned bytes and a cooperative deadline. The result is visible only within the yielded context. Use independent data validation before publication. A `.txt` name does not force bytes to be UTF-8. No automatic archive recursion or content execution.

| Parameter | Default | Allowed configuration |
|---|---:|---|
| `max_input` | 65,536 bytes | 1–65,536 |
| `max_members` | 10 | 0–10 |
| `max_member` | 262,144 bytes | 0–262,144 |
| `max_total` | 1,048,576 bytes | 0–1,048,576 |
| `chunk_size` | 4,096 bytes | 1–4,096 |
| `seconds` | 5 | integer 1–30 |

Zero member/total budgets intentionally allow empty data, while a zero count allows no members. Exact `int` types reject booleans; exact `bytes` prevents mutation during parsing. The cap is checked before parsing, but a `bytes` caller could already have allocated the object, so upstream intake is a separate requirement. The deadline begins when the context is entered. `parent` and injected clock are trusted configuration, not archive fields. An attacker who can modify the private parent or control the clock invalidates assumptions. Empty root is always fresh. Output budget is for logical bytes written, not exact native memory or allocated disk blocks.

**Demo 8 — save as `archive_gate.py`.** This module defines functions and produces no stdout by itself. Read the helpers first, then trace `staged_archive` from start to yield.

```python
import io
import stat
import tarfile
import tempfile
import time
import zipfile
import zlib
from contextlib import contextmanager
from dataclasses import dataclass
from pathlib import Path


class Rejected(ValueError):
    """Stable policy/format rejection code, without raw member names."""


@dataclass(frozen=True)
class Policy:
    max_input: int = 65536
    max_members: int = 10
    max_member: int = 262144
    max_total: int = 1048576
    chunk_size: int = 4096
    seconds: int = 5

    def __post_init__(self):
        bounds = (
            (self.max_input, 1, 65536),
            (self.max_members, 0, 10),
            (self.max_member, 0, 262144),
            (self.max_total, 0, 1048576),
            (self.chunk_size, 1, 4096),
            (self.seconds, 1, 30),
        )
        for value, low, high in bounds:
            if type(value) is not int or not low <= value <= high:
                raise ValueError('invalid_policy')


@dataclass(frozen=True)
class MemberReport:
    name: str
    declared: int
    written: int


ALPHABET = frozenset('abcdefghijklmnopqrstuvwxyz0123456789_-')
RESERVED = frozenset(
    ['con', 'prn', 'aux', 'nul']
    + [f'com{i}' for i in range(1, 10)]
    + [f'lpt{i}' for i in range(1, 10)]
)


def validate_name(name):
    if type(name) is not str or not 5 <= len(name) <= 36:
        raise Rejected('name')
    if not name.endswith('.txt'):
        raise Rejected('name')
    stem = name[:-4]
    if stem in RESERVED or any(c not in ALPHABET for c in stem):
        raise Rejected('name')
    return name


def zip_metadata(info):
    # orig_filename retains the original exposed name before truncation
    # at a NUL or separator normalization by ZipInfo.
    if info.orig_filename != info.filename:
        raise Rejected('name')
    name = validate_name(info.filename)
    mode_type = stat.S_IFMT(info.external_attr >> 16)
    if info.is_dir() or info.external_attr & 0x10:
        raise Rejected('member_type')
    if mode_type not in (0, stat.S_IFREG):
        raise Rejected('member_type')
    if info.flag_bits & 1:
        raise Rejected('encrypted')
    if info.compress_type not in (zipfile.ZIP_STORED, zipfile.ZIP_DEFLATED):
        raise Rejected('compression_method')
    if info.compress_size < 0:
        raise Rejected('metadata_size')
    return name, info.file_size


def tar_metadata(info):
    name = validate_name(info.name)
    if info.type not in (tarfile.REGTYPE, tarfile.AREGTYPE):
        raise Rejected('member_type')
    if info.sparse is not None or info.pax_headers:
        raise Rejected('tar_extension')
    return name, info.size


def plan_members(members, metadata, policy, check_time):
    plan = []
    seen = set()
    total = 0
    iterator = iter(members)
    while True:
        check_time()
        try:
            info = next(iterator)
        except StopIteration:
            check_time()
            break
        check_time()
        if len(plan) >= policy.max_members:
            raise Rejected('member_count')
        name, size = metadata(info)
        if name in seen:
            raise Rejected('duplicate')
        if type(size) is not int or size < 0:
            raise Rejected('metadata_size')
        if size > policy.max_member:
            raise Rejected('declared_member')
        if size > policy.max_total - total:
            raise Rejected('declared_total')
        total += size
        seen.add(name)
        plan.append((info, name, size))
    return plan


def copy_member(source, target, declared, prior, policy, check_time):
    """Copy one admitted member; source/target owned by the caller.

    Internal helper: declared/prior must already be nonnegative integers
    within the preflight policy. Tests exercise false declared lengths
    with safe BytesIO streams, independent of archive parser behavior.
    """
    written = 0
    while True:
        check_time()
        member_left = policy.max_member - written
        total_left = policy.max_total - prior - written
        request = min(policy.chunk_size, member_left + 1, total_left + 1)
        block = source.read(request)
        check_time()
        if type(block) is not bytes or len(block) > request:
            raise Rejected('stream_contract')
        if not block:
            break
        if len(block) > member_left:
            raise Rejected('actual_member')
        if len(block) > total_left:
            raise Rejected('actual_total')
        if len(block) > declared - written:
            raise Rejected('size_mismatch')
        if target.write(block) != len(block):
            raise OSError('short_write')
        written += len(block)
        check_time()
    if written != declared:
        raise Rejected('size_mismatch')
    return written


def stage_members(plan, opener, root, policy, check_time):
    reports = []
    total = 0
    for info, name, declared in plan:
        check_time()
        with opener(info) as source:
            # name is a single admitted component; root is fresh and private.
            with (root / name).open('xb') as target:
                written = copy_member(
                    source, target, declared, total, policy, check_time
                )
        check_time()
        total += written
        reports.append(MemberReport(name, declared, written))
    return tuple(reports)


@contextmanager
def staged_archive(blob, kind, parent, policy=Policy(), *, clock=time.monotonic):
    if type(blob) is not bytes:
        raise TypeError('expected immutable bytes')
    if type(policy) is not Policy:
        raise TypeError('expected Policy')
    if len(blob) > policy.max_input:
        raise Rejected('input_bytes')
    if kind not in ('zip', 'tar'):
        raise Rejected('format')
    deadline = clock() + policy.seconds

    def check_time():
        if clock() >= deadline:
            raise Rejected('deadline')

    check_time()
    with tempfile.TemporaryDirectory(dir=parent, prefix='stage-') as path:
        root = Path(path)
        try:
            with io.BytesIO(blob) as buf:
                check_time()
                if kind == 'zip':
                    with zipfile.ZipFile(buf, 'r') as archive:
                        check_time()
                        plan = plan_members(
                            archive.infolist(), zip_metadata, policy, check_time
                        )
                        reports = stage_members(
                            plan, archive.open, root, policy, check_time
                        )
                else:
                    with tarfile.open(fileobj=buf, mode='r:') as archive:
                        check_time()
                        plan = plan_members(
                            archive, tar_metadata, policy, check_time
                        )
                        reports = stage_members(
                            plan, archive.extractfile, root, policy, check_time
                        )
            check_time()
        except (zipfile.BadZipFile, tarfile.TarError, EOFError,
                zlib.error, UnicodeError, NotImplementedError) as exc:
            raise Rejected('malformed_archive') from exc
        # All archive/source handles are closed; no output yielded on failure.
        # Exceptions from the consumer are not relabeled as malformed input.
        yield root, reports
```

### 6.2 Trace and invariants

- `Policy` is immutable and validates configuration at creation. Bounds are not taken from archive metadata.
- `validate_name` restricts the exact name, not a transformed replacement. No accepted name can contain a separator, dot component, colon, non-ASCII character or uppercase character. This avoids the need to restore directory entries. The reserved list covers DOS device stems that can occur in this deliberately narrow alphabet.
- Preflight visits members until rejection or EOF, counts entries and sums declared sizes. ZIP constructs its metadata earlier; TAR may process extensions invisibly. A successful plan is not a resource-proof parser result.
- `copy_member` calculates remaining budgets before each read, asks for at most one sentinel byte beyond the minimum remaining allowance, rejects before writing overflow, checks declared length consistency at EOF, and counts actual bytes written. A malformed reader returning too much or a non-`bytes` value violates the helper contract. No `flush()` or unbounded `read()` is used on compressed member data.
- `stage_members` creates output files exclusively with `xb`; it never sets permissions, ownership or times from metadata. A failure after a prefix is written leaves that prefix only in private staging until cleanup. `with` closes the files even if an exception propagates.
- `staged_archive` closes archive and source buffer before yielding. The `try` block is deliberately before the yield, so an unrelated exception from the consumer is not converted into a parser error. Operational errors remain visible to the caller. The translated exception list is not a complete classifier for every malformed input or runtime-specific parser failure; unexpected exceptions also prevent publication and trigger context cleanup. Exception chaining preserves diagnostic cause; avoid emitting raw exception text to an untrusted client.

The program may reject an archive because it is outside its supported subset even if another tool considers it valid. It does not establish that every raw ZIP or TAR byte is consumed, every extension was visible, or the stored metadata is truthful. Application counters measure only bytes delivered by the library, not hidden native decoder work. The cooperative deadline is not a hard timeout. A production deployment must enforce isolation externally; do not advertise the lab as a secure general-purpose extractor.

## 7. Run the guided implementation

**Demo 9 — save as `archive_demo.py` next to the module.** Only trusted locally generated archive data is supplied. The low cap makes rejection harmless.

```python
import io
import tarfile
import tempfile
import zipfile
from pathlib import Path
from archive_gate import Policy, Rejected, staged_archive, validate_name


def make_zip(rows):
    buf = io.BytesIO()
    with zipfile.ZipFile(buf, 'w', compression=zipfile.ZIP_DEFLATED) as z:
        for name, data in rows:
            z.writestr(name, data)
    return buf.getvalue()


def make_tar(rows):
    buf = io.BytesIO()
    with tarfile.open(fileobj=buf, mode='w:', format=tarfile.USTAR_FORMAT) as t:
        for name, data in rows:
            info = tarfile.TarInfo(name)
            info.size = len(data)
            t.addfile(info, io.BytesIO(data))
    return buf.getvalue()


if __name__ == '__main__':
    policy = Policy(max_member=8, max_total=12, chunk_size=3)
    rows = [('a.txt', b'abc'), ('b.txt', b'hello')]
    with tempfile.TemporaryDirectory() as parent:
        for kind, blob in [('zip', make_zip(rows)), ('tar', make_tar(rows))]:
            with staged_archive(blob, kind, parent, policy) as (root, report):
                print(kind, [(r.name, r.written) for r in report])
                print((root / 'b.txt').read_bytes())  # known five-byte fixture
            print('clean:', not list(Path(parent).iterdir()))
        try:
            validate_name('../note.txt')  # manifest string only
        except Rejected as exc:
            print('manifest rejected:', str(exc))
        try:
            with staged_archive(make_zip([('a.txt', b'123456789')]),
                                'zip', parent, policy):
                raise RuntimeError('unexpected admission')
        except Rejected as exc:
            print('archive rejected:', str(exc))
        print('clean:', not list(Path(parent).iterdir()))
```

Expected output:

```text
zip [('a.txt', 3), ('b.txt', 5)]
b'hello'
clean: True
tar [('a.txt', 3), ('b.txt', 5)]
b'hello'
clean: True
manifest rejected: name
archive rejected: declared_member
clean: True
```

The first two archives have eight total returned bytes; the third archive is rejected by declared size preflight because nine exceeds eight. That demonstrates early admission, not streaming overflow. We separately test false declarations with an independent tiny stream and verify rejection before the over-budget block is written. A legitimate reader may obey a false header and never return extra bytes; the helper test does not claim to detect every possible malformed archive.

## 8. Automated testing and independent verification

Save the following as `test_archive_gate.py` in the same scratch directory. Execute `python -m unittest -v test_archive_gate` and `python -O -m unittest -v test_archive_gate`. Expect all tests to pass; exact timing text and test ordering details may vary. Use only the supplied synthetic data. Test invalid path strings and link types at metadata level, not by writing links or unsafe destinations.

```python
import io
import stat
import tarfile
import tempfile
import unittest
import warnings
import zipfile
from pathlib import Path
from unittest.mock import patch

from archive_gate import (
    Policy, Rejected, copy_member, staged_archive, tar_metadata,
    validate_name, zip_metadata,
)
from archive_demo import make_zip, make_tar


class ArchiveTests(unittest.TestCase):
    def setUp(self):
        self.parent = tempfile.TemporaryDirectory()
        self.addCleanup(self.parent.cleanup)
        self.policy = Policy(max_member=8, max_total=12, chunk_size=3)

    def clean(self):
        self.assertEqual(list(Path(self.parent.name).iterdir()), [])

    def reject(self, blob, kind, reason, policy=None, **kwargs):
        with self.assertRaisesRegex(Rejected, '^' + reason + '$'):
            with staged_archive(blob, kind, self.parent.name,
                                policy or self.policy, **kwargs):
                self.fail('unexpected publication')
        self.clean()

    def test_valid_round_trips(self):
        rows = [('a.txt', b'abc'), ('b.txt', b'hello')]
        for kind, factory in [('zip', make_zip), ('tar', make_tar)]:
            with self.subTest(kind=kind):
                with staged_archive(factory(rows), kind, self.parent.name,
                                    self.policy) as (root, report):
                    self.assertEqual([(r.name, r.written) for r in report],
                                     [('a.txt', 3), ('b.txt', 5)])
                    self.assertEqual((root / 'a.txt').read_bytes(), b'abc')
                    self.assertEqual((root / 'b.txt').read_bytes(), b'hello')
                self.clean()

    def test_exact_budgets_and_empty(self):
        rows = [('a.txt', b'12345678'), ('b.txt', b'abcd'), ('c.txt', b'')]
        for kind, factory in [('zip', make_zip), ('tar', make_tar)]:
            with staged_archive(factory(rows), kind, self.parent.name,
                                self.policy) as (_, report):
                self.assertEqual(sum(r.written for r in report), 12)
            self.clean()
            zero = Policy(max_members=0, max_member=0, max_total=0)
            with staged_archive(factory([]), kind, self.parent.name,
                                zero) as (_, report):
                self.assertEqual(report, ())
            self.clean()

    def test_name_policy(self):
        for name in ('a.txt', 'report_2.txt', 'a' * 32 + '.txt'):
            self.assertEqual(validate_name(name), name)
        for name in ('../a.txt', '/a.txt', 'C:a.txt', 'dir/a.txt',
                     'dir\\a.txt', 'a.txt:stream', 'con.txt', 'lpt9.txt',
                     'A.txt', 'a.txt ', 'a.zip', '.txt', 'a\x00.txt',
                     'é.txt', 'a' * 33 + '.txt'):
            with self.subTest(name=repr(name)), self.assertRaises(Rejected):
                validate_name(name)

    def test_tar_types_and_extensions(self):
        for member_type in (tarfile.SYMTYPE, tarfile.LNKTYPE,
                            tarfile.FIFOTYPE, tarfile.CHRTYPE,
                            tarfile.BLKTYPE, tarfile.DIRTYPE):
            info = tarfile.TarInfo('a.txt')
            info.type = member_type
            with self.subTest(member_type=member_type):
                with self.assertRaisesRegex(Rejected, '^member_type$'):
                    tar_metadata(info)
        info = tarfile.TarInfo('a.txt')
        info.pax_headers = {'comment': 'synthetic'}
        with self.assertRaisesRegex(Rejected, '^tar_extension$'):
            tar_metadata(info)
        info.pax_headers = {}
        info.sparse = []
        with self.assertRaisesRegex(Rejected, '^tar_extension$'):
            tar_metadata(info)

    def test_zip_types_flags_and_methods(self):
        info = zipfile.ZipInfo('a.txt')
        for mode in (stat.S_IFLNK, stat.S_IFIFO, stat.S_IFDIR):
            info.external_attr = mode << 16
            with self.assertRaisesRegex(Rejected, '^member_type$'):
                zip_metadata(info)
        info.external_attr = 0x10
        with self.assertRaisesRegex(Rejected, '^member_type$'):
            zip_metadata(info)
        info.external_attr = 0
        info.flag_bits = 1
        with self.assertRaisesRegex(Rejected, '^encrypted$'):
            zip_metadata(info)
        info.flag_bits = 0
        info.compress_type = zipfile.ZIP_BZIP2
        with self.assertRaisesRegex(Rejected, '^compression_method$'):
            zip_metadata(info)
        with self.assertRaisesRegex(Rejected, '^name$'):
            zip_metadata(zipfile.ZipInfo('a.txt\x00tail'))

    def test_declared_limits(self):
        for kind, factory in [('zip', make_zip), ('tar', make_tar)]:
            self.reject(factory([('a.txt', b'x' * 9)]), kind, 'declared_member')
            self.reject(factory([('a.txt', b'x' * 8), ('b.txt', b'y' * 5)]),
                        kind, 'declared_total')
            self.reject(factory([('a.txt', b''), ('b.txt', b'')]), kind,
                        'member_count', Policy(max_members=1))

    def test_duplicate(self):
        rows = [('a.txt', b'x'), ('a.txt', b'y')]
        # Only the known duplicate-name warning is suppressed for this fixture.
        with warnings.catch_warnings():
            warnings.filterwarnings('ignore', message='Duplicate name:.*',
                                    category=UserWarning)
            blob = make_zip(rows)
        self.reject(blob, 'zip', 'duplicate')
        self.reject(make_tar(rows), 'tar', 'duplicate')

    def test_input_and_format(self):
        blob = make_zip([('a.txt', b'x')])
        self.reject(blob, 'zip', 'input_bytes', Policy(max_input=len(blob) - 1))
        with staged_archive(blob, 'zip', self.parent.name,
                            Policy(max_input=len(blob))) as (_, report):
            self.assertEqual(report[0].written, 1)
        self.clean()
        self.reject(blob, 'rar', 'format')
        self.reject(b'not an archive', 'zip', 'malformed_archive')
        self.reject(b'not a tar', 'tar', 'malformed_archive')

    def test_truncated_zip(self):
        blob = make_zip([('a.txt', b'hello')])
        self.reject(blob[:len(blob) // 2], 'zip', 'malformed_archive')

    def test_actual_member_overflow(self):
        target = io.BytesIO()
        with self.assertRaisesRegex(Rejected, '^actual_member$'):
            copy_member(io.BytesIO(b'x' * 9), target, 8, 0,
                        self.policy, lambda: None)
        self.assertLessEqual(len(target.getvalue()), 8)

    def test_actual_aggregate_overflow(self):
        target = io.BytesIO()
        with self.assertRaisesRegex(Rejected, '^actual_total$'):
            copy_member(io.BytesIO(b'12345'), target, 4, 8,
                        self.policy, lambda: None)
        self.assertLessEqual(8 + len(target.getvalue()), 12)

    def test_size_mismatch_and_short_reads(self):
        class ShortReader(io.BytesIO):
            def read(self, n):
                return super().read(min(n, 1))
        target = io.BytesIO()
        self.assertEqual(copy_member(ShortReader(b'abc'), target, 3, 0,
                                     self.policy, lambda: None), 3)
        self.assertEqual(target.getvalue(), b'abc')
        for raw, declared in [(b'ab', 3), (b'abcd', 3)]:
            with self.assertRaisesRegex(Rejected, '^size_mismatch$'):
                copy_member(io.BytesIO(raw), io.BytesIO(), declared, 0,
                            self.policy, lambda: None)

    def test_deadline(self):
        class Clock:
            calls = 0
            def __call__(self):
                self.calls += 1
                return 0.0 if self.calls < 5 else 5.0
        self.reject(make_zip([('a.txt', b'x')]), 'zip', 'deadline', clock=Clock())

    def test_cleanup_after_partial_write(self):
        # Fault injection only: first member is actually written, second read
        # fails after a real prefix write. No unsafe archive is constructed.
        from archive_gate import copy_member as real_copy
        calls = []
        def fail_second(source, target, declared, prior, policy, check_time):
            calls.append(prior)
            if len(calls) == 2:
                target.write(source.read(1))
                raise OSError('synthetic disk failure')
            return real_copy(source, target, declared, prior, policy, check_time)
        with patch('archive_gate.copy_member', side_effect=fail_second):
            with self.assertRaisesRegex(OSError, 'synthetic disk failure'):
                with staged_archive(make_zip([('a.txt', b'abc'), ('b.txt', b'x')]),
                                    'zip', self.parent.name, self.policy):
                    self.fail('unexpected publication')
        self.assertEqual(calls, [0, 3])
        self.clean()

    def test_actual_overflow_cleanup(self):
        # Real metadata and first member; independent synthetic overrun for
        # the second member reader. This is not a malformed archive fixture.
        real_open = zipfile.ZipFile.open
        def open_with_overrun(archive, info, *args, **kwargs):
            if info.filename == 'b.txt':
                return io.BytesIO(b'12345')
            return real_open(archive, info, *args, **kwargs)
        blob = make_zip([('a.txt', b'12345678'), ('b.txt', b'1234')])
        with patch.object(zipfile.ZipFile, 'open', new=open_with_overrun):
            self.reject(blob, 'zip', 'actual_total')

    def test_consumer_exception_and_policy(self):
        with self.assertRaisesRegex(RuntimeError, 'consumer'):
            with staged_archive(make_zip([('a.txt', b'x')]), 'zip',
                                self.parent.name, self.policy):
                raise RuntimeError('consumer')
        self.clean()
        for kwargs in ({'chunk_size': 0}, {'max_members': 11},
                       {'max_total': -1}, {'seconds': True}):
            with self.assertRaises(ValueError):
                Policy(**kwargs)


if __name__ == '__main__':
    unittest.main()
```

### 8.1 Why these tests matter

The two actual-output tests bypass the archive parser using real `BytesIO` streams and a false declaration; their goal is to test the copy helper independently. Metadata-only tests verify links and names without constructing unsafe filesystem objects. The fault-injection test replaces one internal helper for the specific purpose of simulating an operational failure after a prefix write. It does not replace real ZIP/TAR round trips or the actual-byte checks. A separate integration test substitutes a five-byte stream for the second member after genuine metadata preflight and a real first member; this verifies that an actual aggregate overflow removes both partially staged files. The other archive tests use real `zipfile`, `tarfile`, and ordinary temporary files. Preserve all tests while changing the implementation. Run optimized mode to show runtime validation is not dependent on `assert`.

A good additional test corrupts a small stored member's content while leaving the original CRC, verifies `BadZipFile` at full read, and checks the private staging directory is removed. Use a self-generated fixture with unique known payload, not an unknown archive. A separate test of a short TAR payload should distinguish what your parser reports from exact structural validity; do not claim that all truncated TAR files are rejected by a general reader. Capture results and limitations rather than treating any reader behavior as a security guarantee.

## 9. Complexity, architecture and resource trade-offs

Let C be input bytes already accepted by the caller, N admitted entries, L total admitted name characters, A actual delivered output bytes, and B the requested read chunk size. The explicit plan uses O(N + L) additional metadata; the actual archive objects may use more, notably ZIP's central-directory list and TAR's internal metadata processing. The copy loop performs work proportional to delivered bytes and number of reads (plus decoder and filesystem overhead). Short reads increase call count; CPU cost of decompression and parser work is format/data dependent. The copy loop stores O(B) application block data, not O(A), but the code also holds the input bytes and library state; `BytesIO` ownership/copy details and native allocations are implementation dependent. Disk holds up to A logical staged bytes plus filesystem overhead. Do not label this O(1) total memory or guaranteed linear wall time for hostile inputs. The deadline is checked around operations, not inside native work.

| Approach | Advantages | Trade-offs |
|---|---|---|
| Never extract; process required member in isolation | Less filesystem exposure | Still needs parsing and output budgets |
| Full in-memory decompression | Simple for tiny known fixtures | Entire output allocated before checks if one-shot |
| Stream to private disk | Bounds application blocks and permits whole-job staging | Disk quota and cleanup required; file overhead |
| General archive extraction | Convenient feature support | Broad attack surface, path/collision/metadata rules |
| Dedicated isolated worker | Hard resource enforcement and smaller blast radius | Operational complexity and monitoring overhead |

A production service might use ingress limits at the gateway, an authenticated intake service, a quarantined immutable object, a least-privileged worker with CPU/RAM/disk/inode and deadline controls, schema validation, then an explicit publish transaction to a separately managed destination. Stage cleanup on normal exit is not durable transactional publication or secure erase. Add a supervisor that removes abandoned job directories safely after verified ownership and handles cleanup failures. Do not publish by blindly moving into a destination chosen by the archive; conflict resolution, authorization, atomicity and crash durability need their own contract.

### Industry applications

| Domain | Example | Design concern |
|---|---|---|
| Software engineering | Plugin or document import | Never execute extracted content merely because extraction passed |
| Data engineering | Batch-delivered data files | Schema, count, bytes, duplicate identities, quarantine |
| Backend engineering | Customer upload endpoint | Rate limits, worker isolation, per-tenant budgets |
| DevOps/SRE | Backup or deployment bundle | Verify provenance, least privilege, bounded restore plan |
| ML engineering/MLOps | Model/dataset artifact ingestion | Format allowlists; no unsafe model deserialization; manifest verification |
| Generative AI | Compressed multilingual knowledge base | Decode strict UTF-8 only after byte framing, validate content and retrieval policy |
| Agentic AI | Agent-produced archives | Treat artifact metadata as data, not instructions; do not grant tools automatic authority |
| AI infrastructure | Multi-tenant bulk ingestion | Admission queues, quotas, deadlines, backpressure, cost controls |

Think about an ingestion service handling ten concurrent jobs. A 1 MiB logical budget per job allows up to 10 MiB of logical staged payload simultaneously, not a bound on total process RAM/disk. Each job may also hold the input, intermediate data and metadata. Limit concurrent jobs and aggregate tenant usage separately. Measuring p95 processing duration and failure rates in authorized load tests is useful later; this lesson does not provide performance benchmark claims.

## 10. Systematic debugging and failure diagnosis

| Symptom | Probable cause | Verify and correct |
|---|---|---|
| Accepted `../` manifest | Name validator not used for all formats | Test pure manifest and reject before opening a target |
| One member silently disappears | Duplicate names or string lookup ambiguity | Preflight all metadata and read specific info objects |
| Budget exceeds limit despite size checks | Trusting metadata; counting after writing | Check returned block against both remaining limits before writing |
| Exact-cap valid record rejected | No EOF probe at zero budget | Request one sentinel byte; accept only empty result |
| Infinite or blocking operation | Misunderstood short read, deadline or parser | Blocking-read contract; external worker timeout; avoid infinite retries |
| Failure leaves files | Early publication or missing context scope | Keep stage private until complete; verify cleanup in exception tests |
| Wrong error class for consumer error | `try` wraps yield | Limit parser exception translation to pre-yield code |
| TAR works on one version, not another | Different filter defaults or patch levels | Feature-detect, use explicit policy and record version |
| `a.txt` contains binary bytes | Name/suffix mistaken for content schema | Apply strict downstream validation; do not recurse |
| High RSS despite small chunks | Library state, input copy, allocator or concurrency | Measure actual worker memory; cap all layers |

Debug a failed test by first reproducing the smallest synthetic input, reading the traceback from the bottom for exception class and message, then finding the first relevant application frame. A syntax error occurs before execution; a runtime `Rejected` means the program deliberately denied the input; a logic error can yield incorrect output with no exception. Inspect `written`, `prior`, `member_left`, `total_left`, and the requested read size before a write. Never debug by deleting a validation test or increasing limits until the fixture passes. Add regression tests for the discovered defect. Separate stable public reason codes from internal tracebacks; never log confidential bytes, raw untrusted names or secrets.

## 11. Independent coding exercises

Complete in order. Write your own code and tests before consulting AI. Use the given small fixtures only; no external files or archive bombs. Each exercise has an oracle, not a complete solution.

### Exercise 1 — Manifest admission (beginner)

Implement a pure function taking a small list of name strings and returning accepted names and stable rejection reasons. Use the same flat-name policy as the guided code, reject duplicate accepted names, and do not construct paths on disk. Fixture: `a.txt`, `a.txt`, `b_2.txt`, `../bad.txt`, `CON.txt`, `x.zip`. Expected accepted names in order: `a.txt`, `b_2.txt`; duplicate count 1, invalid-name count 3. Add empty and 32/33-character stem cases. Explain why `resolve()` alone cannot solve concurrent replacement.

### Exercise 2 — Metadata budget calculator (beginner/intermediate)

Given an already-authorized metadata manifest of `(name, declared_size)`, apply limits of three members, eight bytes/member and twelve total bytes. Define precedence: name/duplicate before size within a member, count before other checks on the next entry. Try `[(a.txt,8),(b.txt,4),(c.txt,0)]` (accept total 12), `[(a.txt,8),(b.txt,5)]` (aggregate rejection), and `[(a.txt,9)]` (member rejection). Use real strings in code. Reject negative, boolean and noninteger sizes; do not allocate based on declared length.

### Exercise 3 — Bounded copy without archive libraries (intermediate)

Independently implement a blocking byte-stream copier using `BytesIO`, chunk size 2, member cap 5 and total cap 7. Previously accepted bytes = 3. Input `b'abcd'` must succeed at aggregate cap; `b'abcde'` must reject before the extra byte is written. Check actual returned bytes, declared length mismatch, zero remaining budget, short reads and invalid read results. Test a target that simulates a short write. Keep target ownership with caller and document that rejected partial output must be discarded. Do not use asserts for admission.

### Exercise 4 — Cooperative job deadline (intermediate)

Create a pure fake monotonic clock returning a bounded sequence of values. Start at 10, deadline 13, and test 12.9, 13, 13.1. Extend the guided implementation's test to expire immediately after a member read or write. Verify that no result is yielded and staging is removed. Explain why the deadline cannot interrupt a blocked read. Do not use sleeps, busy waits or runaway processes. Draw a supervisor design (not implementation) for hard limits.

### Exercise 5 — Real checksum and cleanup regression (advanced within scope)

Create a tiny ZIP with one `ZIP_STORED` regular member named `a.txt` containing the unique bytes `b'fixture-abc-123'`. Work on an immutable copy, confirm the payload occurs exactly once in the archive bytes, change one payload byte while leaving header and CRC metadata unchanged, and call the guided extractor with a cap that permits the declared 15 bytes. Expect a malformed-archive rejection and an empty private parent afterward. Do not alter size metadata or create an expanding payload. Also test ordinary consumer exceptions. Record which operation raises and why partial output must not be published.

### Exercise 6 — Design review and test integrity (advanced within scope)

Without looking at the guided implementation for the first attempt, sketch an admission state machine and list its invariants. Then compare with the code. On a scratch copy only, deliberately disable duplicate-name rejection and run the original unchanged tests. At least the duplicate test must fail (possibly through exclusive file creation rather than the expected rejection). Restore the implementation and rerun. Repeat with removal of the `actual_member` check while preserving the test; describe which failure category changes. Do not remove the rest of the guardrails or run against anything except the provided tiny fixtures. If a mutation survives, strengthen the test and explain why. Record actual results, not assumed results.

## 12. Mini-project — Bounded Archive Intake Auditor

### 12.1 Problem and scope

A small internal pipeline receives synthetic text export bundles. Build a local intake auditor that decides whether a bundle fits the restricted policy, stages only approved files, then applies strict UTF-8 decoding and checks simple record content. It emits a stable report without logging original text. This project is independent of the later Q1 binary parser. Reuse `staged_archive` but design your own batch and content validation, test harness and report. No networking, downloads, recursive unpacking, unsafe deserialization or persistent extraction is required.

### 12.2 Functional and non-functional requirements

| Requirement | Contract |
|---|---|
| Input | At most eight locally generated jobs, each `(id, kind, bytes)`; distinct short ASCII IDs, kind `zip` or `tar` |
| Per-job policy | max_input 16,384; max_members 3; max_member 8; max_total 12; chunk_size 3; seconds 5 |
| Batch intake | Charge every attempted job's input bytes; cap at 49,152 bytes. Reject before parsing if remaining input budget is insufficient |
| Batch output | At most 16 bytes of accepted staged payload across batch; pass `min(12, remaining)` as per-job total policy. Zero-byte jobs may succeed at exact cap |
| Content | Strict UTF-8 for each staged regular file; decoded text is either empty or contains no newline or carriage return. Do not change/normalize original bytes. |
| Failure behavior | Fail the whole job if one member fails; do not charge rejected job to accepted output budget; do charge attempted input. Reject unsupported formats and content with stable codes. |
| Report | Per-job ID, accepted/rejected, stable reason, accepted file count and bytes; batch totals. Never include raw text or arbitrary names. |
| Cleanup | Parent directory empty after each job, including content rejection and operational exceptions; never retain stage paths |

The accepted-output budget is a business acceptance limit, not a total resource-work limit. Rejected jobs can consume temporary bytes and CPU; count attempted input, jobs and work in a production supervisor. For this exercise a batch that exceeds its input cap stops before parsing the offending job and reports it as rejected; no further jobs are parsed. Decide whether remaining jobs are marked not processed and document it. The table below remains below input cap, including TAR padding (ordinary tiny TAR created by the demo uses a 10,240-byte record). Before processing, verify actual fixture input sizes; do not rely on guessed ZIP compressed lengths. A caller should validate the batch envelope and IDs before parsing. Do not decode content until the full stage has passed its archive checks.

### 12.3 Fixtures and expected results

Construct with `make_zip` and `make_tar` using only safe filenames. Use rows in the following order. The invalid name case belongs to the pure manifest exercise, not an archive to extract. All data here is synthetic.

| ID | Kind and rows | Expected status | Accepted bytes |
|---|---|---|---:|
| J1 | ZIP: `a.txt` → `b'abc'`, `b.txt` → `b'de'` | accepted | 5 |
| J2 | TAR: `a.txt` → `b'12345678'` | accepted | 8 |
| J3 | ZIP: `a.txt` → `b'1234'` | reject `declared_total` (remaining 3) | 0 |
| J4 | ZIP: `a.txt` → `b'\xff'` | reject `text_decode` | 0 |
| J5 | ZIP: `a.txt` → `b'a\nb'` | reject `text_newline` | 0 |
| J6 | ZIP: `a.txt` → `b'xyz'` | accepted | 3 |
| J7 | ZIP: `a.txt` → `b''` | accepted | 0 |
| J8 | ZIP: `a.txt` → `b'x'` | reject `declared_total` (remaining 0) | 0 |

Expected batch: four accepted, four rejected; five accepted files; sixteen accepted bytes. J4 and J5 stage bytes successfully but fail content validation. Charge the accepted-output budget only after every member passes. For a `.txt` member in this mini-project, reading its contents at once after the eight-byte bound is reasonable; do not use unbounded reads for unknown external files. Strict decode is a semantic contract, not a general sanitization guarantee.

### 12.4 Implementation plan and evidence

Create a learner-owned scratch repository with an auditor module, test module, fixture factory and a short README describing setup, policy and limitations. Separate batch-envelope validation, per-job admission, content validation and report construction. Use deterministic iteration order and never use filename or extension to auto-select a parser. Use explicit exceptions for content failure; distinguish operational failures and document whether they stop the batch (recommended fail closed). Calculate actual attempted input bytes before each parse. Keep `TemporaryDirectory` around the entire batch parent; verify it is empty after each job. Do not retain paths after context exit.

Acceptance requires the eight fixture classifications and totals, all stage cleanup checks, additional tests for exact input-budget boundary and one-byte overflow, malformed/truncated input, duplicate IDs, empty batch, count overflow and consumer error. Test each critical guard under normal and optimized Python. Add at least one held-back valid and one held-back malformed or budget-exceeding tiny fixture not used while writing code. Record commands and actual outcomes. Explain why no new files appear in the canonical curriculum tree. The mini-project is a specification and independent implementation activity, not a prebuilt production system.

## 13. Knowledge assessment and mastery gate

Answer these questions without copying the lesson. Then demonstrate the behavior with code or a trace.

1. Why is a valid ZIP CRC insufficient to authorize an extraction?
2. Explain how archive metadata and actual returned output differ. Where might a library trust metadata itself?
3. Why is an absolute-path check alone insufficient for Windows paths? What does the flat-name policy buy and cost?
4. How can a symbolic link or hardlink change the meaning of a seemingly safe destination? Why reject special files and sparse entries?
5. If a member cap is 10, total cap 16, prior total 9 and current member has written 6 bytes, what is the remaining allowance and request with B=4? What if two bytes are returned?
6. Why check a deadline after a read as well as before? What can a worker supervisor enforce that this code cannot?
7. Why does TAR's `data` filter not constitute a complete extraction policy? Which default changes between Python 3.13 and 3.14?
8. Why can ZIP metadata parsing exhaust resources before a member-count guard? How does a cap on original input differ from an OS memory cap?
9. Why is a `.txt` name insufficient to prove valid text? What happens to a nested archive masquerading as `.txt` in the lab?
10. Why stage all files before exposing them? What happens on partial failure, consumer failure or a process crash?
11. Distinguish policy rejection from operational failure. Should the service increase a budget automatically after rejection?
12. Defend a production design for 100 simultaneous upload requests without implementing a live service. Identify isolation and aggregate admission controls.

For question 5, use the formula in §4 rather than estimating from the member cap alone. For question 7, identify actual policy behavior, not only the name of the filter. For question 12, include a hard deadline, CPU, memory, disk and inode quotas, rate limiting, a least-privileged worker, no automatic nested extraction and a supervisor cleanup plan. Compare your design with the scope of the lab.

### Completion criteria

- Explain the archive/container distinction and trace the admission, staging, and cleanup lifecycle without AI.
- Implement the pure name policy, budget calculator and independent copy exercise; pass normal, boundary, false-declaration and short-read tests.
- Run the guided tests and own additional tests in normal and optimized mode. Explain why metadata preflight is not sufficient and why the deadline is cooperative.
- Complete the independent mini-project with measured acceptance results, no leftover stage, and stable error classification. Defend the restricted format and its limitations.
- If AI helps, predict the behavior yourself first; review every proposed edit, reject unsafe suggestions, verify source/API assumptions, and preserve tests. Demonstrate independent debugging of at least one defect and explain every validation guard without AI. If no AI is used, perform the same independent code review.

Keep this evidence record in your working repository:

| Evidence | Your observed result |
|---|---|
| Python patch version, OS, zlib version, available TAR filter | Pending |
| Policy settings and synthetic fixture sizes | Pending |
| Demo expected/actual comparisons | Pending |
| Test commands, results and held-back cases | Pending |
| Mutation and restored regression results | Pending |
| Cleanup and batch totals | Pending |
| Deadline and isolation limitations | Pending |
| Independent explanation, remaining gaps and completion decision | Pending |

Reading or copying this lesson is not proof of mastery. Mark completion only when the evidence exists.

## 14. Compatibility and curriculum boundaries

Python 3.13 is the baseline. Explicit TAR modes and type checks avoid relying on extraction defaults. The supported ZIP methods require the appropriate standard-library modules; DEFLATE uses zlib. Check `python --version` and `zlib.ZLIB_RUNTIME_VERSION` in your local environment. File creation, locking, permission behavior, cleanup, temporary directory semantics and path interpretation vary by OS. The restricted ASCII flat-name policy is intended to avoid many ambiguities, not guarantee identical results on all platforms. A supported, security-patched runtime and independently tested worker isolation are essential for actual external inputs. All practical examples are local and tiny, not adversarial stress tests or performance benchmarks.

Topic 07 owns Base64 and bounded single-stream compression/decompression; topic 09 owns incremental UTF-8 decoding and finalization; topic 06 owns unsafe deserialization. This topic adds archive member/path admission and aggregate resource budgets, not a new Q1 format. The module project remains magic `Q1`, unsigned 16-bit big-endian payload byte length, maximum 64 bytes, strict UTF-8 and NFC only for the designated field. Its small compression fixture remains separate from its framing. The next topic covers memory mapping and file-backed pages, not archive recursion. Deeper security, distributed resource enforcement and production performance measurement belong to later modules.

**Next scheduled lesson:** [08-mmap-and-large-binary-files.md](../SC04-Memory-Mapped-and-Large-Binary-Files/08-mmap-and-large-binary-files.md). Complete the independent practice before advancing; topic 08 is the tenth scheduled file because the original subcategory order is preserved.
