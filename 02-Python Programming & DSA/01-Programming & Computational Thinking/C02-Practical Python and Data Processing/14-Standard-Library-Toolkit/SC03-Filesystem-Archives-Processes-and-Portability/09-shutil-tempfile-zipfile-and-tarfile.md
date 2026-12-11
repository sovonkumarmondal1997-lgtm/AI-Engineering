# shutil, tempfile, zipfile and tarfile

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C02-Practical Python and Data Processing/`  
**Module:** `14-Standard-Library-Toolkit/`  
**Subcategory:** `SC03-Filesystem-Archives-Processes-and-Portability/`  
**File:** `09-shutil-tempfile-zipfile-and-tarfile.md`  
**Scheduled position:** category 42/88; module 10/26  
**Baseline:** Python 3.13, standard library only.  
**Suggested study time:** 5–7 focused hours plus independent project work; mastery depends on demonstrated skills, not hours.

## 1. Purpose and learning progression

Imagine a monitoring service exports a small CSV report and a text summary. An engineer must copy the originals into a staging workspace, package the copies into one transferable artifact, verify that the package contains exactly the intended bytes, and remove the temporary files even if verification fails. A careless program might overwrite the originals, recursively copy an unexpected tree, restore an archive into the wrong directory, or leave confidential data in scratch storage. These are correctness failures, not merely housekeeping issues.

Python supplies four complementary modules. `shutil` performs high-level file and directory operations. `tempfile` creates temporary resources with controlled lifetimes. `zipfile` and `tarfile` work with two archive formats. They solve different problems: copying duplicates data, moving changes its location, archiving packages members together, and compression encodes data in a potentially smaller representation. None of those operations alone is a backup policy, encryption mechanism, transaction, or guarantee of secure extraction.

This is the first lesson of SC03. It builds on Module 07 path handling and safe file access, Module 06 resource management, and the earlier iterator lesson's resource ownership principles. It prepares the Module 14 file-and-time toolkit and future data export, dataset preparation, model-artifact packaging, deployment and log-processing tasks. Detailed binary format parsing, decompression limits under hostile inputs and adversarial archive drills belong to Module 15 SC03, particularly `10-untrusted-archives-and-decompression-resource-limits.md`. Subprocesses and deeper filesystem portability are the next SC03 lessons. Here, execute only small, locally generated, trusted fixtures; no arbitrary downloaded archive is an acceptable input.

### 1.1 Prerequisite diagnostic

| Knowledge | Revision location | Demonstrate before proceeding |
|---|---|---|
| Strings, bytes, lists, mappings and functions | C01 Modules 02–04 | Explain why a byte length is not necessarily a character count. |
| Exceptions and context managers | Module 06, especially 06.05 | Explain what happens to an open file when an exception leaves a `with` block. |
| Reading/writing text and path manipulation | Module 07.01–02 | Create a small file under a scratch directory with `Path` and read it back. |
| Safe paths, overwrite prevention and untrusted input | Module 07.12 | Explain why concatenating a user-supplied path to a base path does not ensure containment. |
| Incremental processing | Module 07.10 and Module 14.07 | Explain why bounded reads differ from `read()` on a large file. |
| Testing and assertions | Module 06.08; Module 09 bridge | Distinguish input validation from a test assertion; propose a negative test. |
| Filesystem basics | Computer Systems and Linux foundations | Explain the difference between a file, directory and symbolic link. |

Diagnostic: sketch a directory containing `source/report.txt` and `staging/report.txt`. Which file should remain after copying? Which should remain after moving only the staged copy? If an archive contains a name with parent-directory components, why is the name a concern before any extraction? If uncertain, revisit the prerequisite lesson and repeat the explanation without AI.

### 1.2 Learning outcomes and method

By the end you can select an appropriate file utility, explain metadata preservation and its limits, manage temporary resources with `with`, create and inspect trusted ZIP/TAR files, compare restored bytes, identify unsafe member metadata without extracting it, reason about storage and execution cost, and implement a tested, bounded local packaging workflow. Predict each example before execution; trace paths and resource ownership; check normal and failure cases; complete independent tasks after the guided lab. A working copied script is not sufficient evidence of mastery.

## 2. Setup, terminology and safe working boundary

Run `python --version` and `python -c "import sys; print(sys.executable)"`. Use Python 3.13 (Windows launcher alternative: `py -3.13`). Use a non-administrator local account and a private scratch folder outside the curriculum tree. Save each Python block as a separate script there, not as a new canonical curriculum file. All examples create their own `TemporaryDirectory` or temporary file. Run `python script.py` from the scratch folder. The two guided-lab scripts must be saved with the specified names in the same scratch folder. No network, external packages, credentials, model files, production logs or elevated permissions are required. ZIP compression in these examples requires the standard-library `zlib` extension, normally included with CPython; if absent, install a supported Python build or use `ZIP_STORED` only for the ZIP compression demos, recording the limitation. Do not silently change expected results.

The examples print deterministic expected outputs except explicitly marked measurements. Do not treat them as your execution logs. Run only the supplied synthetic operations. Never change the target of `rmtree`, `move`, `extractall` or any archive operation to your home directory, repository, system paths, shared directories or an unverified download. Stop if a path is unexpected, the scratch directory is not private, free space is insufficient, or a permission error occurs. Close handles before cleanup. Do not suppress cleanup errors or retry with elevated privileges. Record failures and clean only your own known scratch resources.

| Term | Meaning |
|---|---|
| File contents | Sequence of bytes stored by the filesystem, separate from attributes. |
| Metadata | Information such as size, timestamps, permissions, owner or file type. |
| Directory tree | Directory entries and recursively reachable children. |
| Symbolic link | A filesystem entry referencing another path; it may be broken or point outside the intended tree. |
| Hard link | Another directory entry referring to the same underlying file on supporting filesystems. |
| Staging area | An isolated workspace used to prepare or verify data before publication. |
| Archive | A container recording members and their associated metadata. |
| Member | One archive entry; it need not be an ordinary file. |
| Compression | Encoding that may reduce size; it is not encryption. |
| Manifest | A list of intended or observed member names and selected attributes. |
| Round trip | Create a package, read/restore it, and verify the reconstructed data. |
| Resource budget | Explicit limit on bytes, member count, memory, disk, time or other resources. |
| Integrity | Data matches the expected contents; not necessarily proof of origin. |
| Atomic visibility | Observers see an old or new namespace entry, not an intermediate replacement, subject to OS guarantees. Different from durable persistence. |

A workspace has an owner: the code acquiring a temporary directory normally owns its cleanup; a function receiving an existing file object usually does not own that object's lifetime unless its contract says otherwise. Keep a clear nesting order: workspace outermost, archive and member handles inside it, then close all handles before workspace deletion. Do not return paths into a directory that will be removed upon return.

## 3. Filesystem fundamentals and library selection

### 3.1 Names, data and metadata

A path is not a file handle. `Path('report.txt')` constructs a path representation, without opening or proving the existence of the file. Opening a path asks the OS to resolve it and grants a handle according to permissions and mode. A path can refer to different data over time. A check such as `path.exists()` followed by a write is not a race-free reservation: another process may change the directory between the two calls. In a private scratch directory with no concurrent writers this concern is reduced, but that assumption must be explicit.

A regular file's contents and its metadata are different. Two copies may have the same bytes but different permission bits, owners, timestamps or ACLs. A link is an additional complication: copying a link itself and copying the referenced contents are not equivalent. If the original path is an untrusted link, following it could disclose data outside the expected folder. A hard link can reference the same file even when paths differ, so string inequality does not establish distinct storage.

### 3.2 Select the right abstraction

| Need | Tool | Rationale / limitation |
|---|---|---|
| Construct paths, create a directory, read a tiny file | `pathlib.Path` | Express filesystem paths; `Path` does not enforce a security boundary. |
| Copy bytes from one existing path | `shutil.copyfile` | No general metadata preservation. |
| Copy bytes plus mode or more attributes | `shutil.copy`, `shutil.copy2` | More metadata, not an exact clone. |
| Copy open binary streams | `shutil.copyfileobj` | Starts at current position, caller owns handles. |
| Copy a directory recursively | `shutil.copytree` | Can traverse large trees; explicit symlink and collision policy. |
| Relocate a path | `shutil.move` | Rename or copy/remove fallback; not universally atomic. |
| Inspect free filesystem space | `shutil.disk_usage` | A snapshot, not reserved capacity. |
| Remove an owned scratch subtree | `shutil.rmtree` | Recursive and destructive; prefer automatic lifetime management. |
| Securely create scratch resources | `tempfile` | Avoid predictable names and name-creation races. |
| ZIP packaging and individual member access | `zipfile` | ZIP container with per-member compression choices. |
| TAR packaging with Unix-style metadata | `tarfile` | TAR records, optional whole-stream compression. |
| Convenience packaging | `shutil.make_archive`, `unpack_archive` | Less control over individual members; do not use unpack as a trust boundary. |

### 3.3 Directory layout and ownership

The lab uses a tree created solely for the exercise:

```text
<private temporary directory>/
├── source/
│   ├── metrics.csv
│   └── notes.txt
├── stage/
│   ├── metrics.csv
│   └── notes.txt
├── bundle.zip OR bundle.tar
└── restored/
    ├── metrics.csv
    └── notes.txt
```

The two names are fixed by the lab contract. Files are regular, small and locally generated. The archive is outside the source and staging subtrees; this prevents accidentally adding the archive to itself during recursive packaging. The source remains unchanged. The restored directory is newly created only after verification of the entire small payload. All of it is removed when the temporary directory's lifetime ends. The diagram shows the layout after successful verification, not a required persistent project structure.

## 4. shutil: copying, moving and metadata

### 4.1 API reference and behavior

| API | Parameters and return | Important error / side effect |
|---|---|---|
| `copyfile(src, dst, *, follow_symlinks=True)` | Source and exact destination paths; returns destination. | Replaces existing file, same underlying file raises `SameFileError`; filesystem failures propagate. |
| `copy(src, dst, *, follow_symlinks=True)` | Destination may be directory; returns actual destination path. | Copies data and permission mode, not full metadata. |
| `copy2(src, dst, *, follow_symlinks=True)` | Like `copy`, also attempts to copy additional metadata. | Metadata support differs; source read and destination write errors still matter. |
| `copymode(src, dst, *, follow_symlinks=True)` | Copies permission mode without copying contents. | Permissions/platform may constrain results. |
| `copystat(src, dst, *, follow_symlinks=True)` | Copies supported stat metadata, not contents or owner/group. | Availability varies; may copy extended attributes on Linux where possible. |
| `copyfileobj(fsrc, fdst, length=0)` | Open file-like objects, optional buffer length; returns `None`. | Copies from current source position; does not guarantee destination is flushed; negative length may read all at once. |
| `move(src, dst, copy_function=copy2)` | Relocate source; returns resulting destination. | May rename, or copy then remove; destination directory changes target semantics. |

`copy2` is not a full filesystem backup. Ownership, ACLs, alternate streams and other platform-specific information may be absent. `follow_symlinks=False` can reproduce a symlink rather than follow its target; that does not make the resulting link harmless. For this lesson, do not copy any links; only create known regular files. `copyfile` and related functions may use efficient OS copying mechanisms. These optimizations do not change the requirement to verify copied data and handle partial failure.

### 4.2 Demonstration 1 — Copy and move within a private workspace

```python
from pathlib import Path
from tempfile import TemporaryDirectory
import shutil

with TemporaryDirectory(prefix='copy-lesson-') as d:
    root = Path(d)
    source = root / 'source.txt'
    source.write_bytes(b'latency=12\n')
    copied = Path(shutil.copy2(source, root / 'copy.txt'))
    moved = Path(shutil.move(copied, root / 'moved.txt'))
    print(source.exists(), copied.exists(), moved.exists())
    print(source.read_bytes() == moved.read_bytes())
    print(moved.stat().st_size)
print(root.exists())
```

Expected output:

```text
True False True
True
11
False
```

Trace: `write_bytes` creates 11 bytes (including newline). `copy2` creates another file. `move` relocates the copy, not the source. The old copied path no longer exists. Byte equality and size verify the intended content. Exiting the outer context removes both remaining files. This is not proof that all metadata matched, and the move's implementation mechanism was not observed by this example.

### 4.3 Demonstration 2 — Copying from a stream position

```python
from io import BytesIO
from shutil import copyfileobj

with BytesIO(b'abcdef') as src, BytesIO() as dst:
    src.seek(2)
    result = copyfileobj(src, dst, length=2)
    print(result)
    print(dst.getvalue())
    print(src.tell(), dst.tell())
```

Expected output:

```text
None
b'cdef'
6 4
```

The initial cursor skips `ab`. The operation reads `cd` then `ef` with a positive buffer-size request; the destination ends at byte four. Real streams can return fewer bytes per read, buffer writes or fail. When using real buffered files, flush or close the destination before reopening for verification. The `length` parameter is not a total byte limit. If you need a total limit, count consumed bytes yourself and stop according to an explicit policy. An archive stream can also allocate internal buffers independently of your chosen read size.

### 4.4 Demonstration 3 — Mode and timestamps are a separate concern

```python
from pathlib import Path
from tempfile import TemporaryDirectory
import os
import shutil

with TemporaryDirectory(prefix='metadata-lesson-') as d:
    root = Path(d)
    source = root / 'source.txt'
    source.write_bytes(b'abc')
    os.utime(source, (1_700_000_000, 1_700_000_000))
    plain = root / 'plain.txt'
    rich = root / 'rich.txt'
    shutil.copyfile(source, plain)
    shutil.copy2(source, rich)
    print(source.read_bytes() == plain.read_bytes() == rich.read_bytes())
    print(source.stat().st_size, rich.stat().st_size)
    print(source.stat().st_mtime_ns == rich.stat().st_mtime_ns)
```

Expected properties: first line `True`; second line `3 3`; final line is normally `True` for a source/destination on the same ordinary local filesystem supporting the recorded timestamp. Treat the final value as an observation: filesystem timestamp precision and metadata support can differ. Do not assert that the plain file always has a different modification time, or that every timestamp, mode and permission is preserved. The explicit historical timestamp makes the experiment more informative than copying two files created almost simultaneously.

### 4.5 Move semantics, overwrites and failure recovery

On a suitable same-filesystem move, a rename often changes directory entries without copying payload bytes. Across filesystems, a high-level move may copy the data then remove the old path. That means additional disk space, time, and more failure points. Even within one filesystem, rename behavior depends on destination type, permission, platform and filesystem. `move(source, existing_directory)` targets a child named after the source; `move(source, existing_file)` may replace it depending on OS semantics. Never assume the return means durable storage after power loss. A failure may leave both source and a partial destination. In a production workflow, verify before deleting the only source, use a private stage, and plan recovery.

For a newly produced file, `open(path, 'xb')` fails if a target exists and gives you an exclusive create rather than silently truncating it. In a private tree this is a useful no-overwrite primitive. For intentional replacement of an owned output, a same-filesystem `os.replace` can offer atomic namespace replacement where supported; it is not a multi-file transaction or a durability guarantee. Proper durable publication may also need file and directory synchronization and recovery logic, with platform-specific caveats. Do not implement destructive production replacement in this exercise.

## 5. shutil: directory operations and resource budgets

### 5.1 Recursive APIs

| API | Main contract | Caution |
|---|---|---|
| `copytree(src, dst, symlinks=False, ignore=None, copy_function=copy2, ignore_dangling_symlinks=False, dirs_exist_ok=False)` | Copy tree, return destination; copy_function handles regular files. | Default follows links; `dirs_exist_ok=True` permits overwrites; failures may leave partial tree. |
| `ignore_patterns(*patterns)` | Produce an ignore callback for `copytree`. | Name patterns are not a comprehensive data-leak prevention policy. |
| `rmtree(path, ignore_errors=False, onerror=None, *, onexc=None, dir_fd=None)` | Recursively remove tree, returns `None`. | Destructive; do not suppress errors. `onerror` deprecated in 3.12. |
| `disk_usage(path)` | Tuple-like object with `total`, `used`, `free` in bytes. | May fail on unsupported paths; free space changes and quotas can be smaller. |
| `make_archive(base_name, format, root_dir=None, base_dir=None, ...)` | Archive according to registered format; returns archive name. | Explicit root and base; avoid including unrelated files and output itself. |
| `unpack_archive(filename, extract_dir=None, format=None, *, filter=None)` | Extract using format handler. | Avoid arbitrary inputs; filter support differs by format (do not pass a TAR filter to ZIP). |

`rmtree` has platform-dependent resistance to symlink races, exposed as `rmtree.avoids_symlink_attacks`. It is not authorization to delete any path. On Python 3.13, nested `FileNotFoundError` during removal is ignored (not a missing top-level path). Other failures should be reported. Only use direct `rmtree` in the following exercise on a known child you just created. Prefer the `TemporaryDirectory` context for the entire workspace.

### 5.2 Demonstration 4 — Copy a controlled tree, filter, and remove the copy

```python
from pathlib import Path
from tempfile import TemporaryDirectory
import shutil

with TemporaryDirectory(prefix='tree-lesson-') as d:
    root = Path(d)
    src = root / 'source'
    src.mkdir()
    (src / 'report.txt').write_bytes(b'ok')
    (src / 'debug.tmp').write_bytes(b'test')
    dst = root / 'staged'
    shutil.copytree(src, dst, ignore=shutil.ignore_patterns('*.tmp'))
    print(sorted(p.name for p in dst.iterdir()))
    print((dst / 'report.txt').read_bytes() == (src / 'report.txt').read_bytes())
    shutil.rmtree(dst)  # only the freshly created child in this private tree
    print(src.exists(), dst.exists())
```

Expected output:

```text
['report.txt']
True
True False
```

The ignore callback is applied to names encountered within directories, not an allow-list of every permitted file. For sensitive exports, explicitly select intended members. Traversal can encounter hidden files, mounts, symlinks, enormous trees or permission failures; this demo creates none. When `copytree` raises `shutil.Error`, inspect its underlying error information rather than assuming the operation rolled back.

### 5.3 Demonstration 5 — Disk space is a snapshot

```python
from pathlib import Path
from tempfile import TemporaryDirectory
from shutil import disk_usage

with TemporaryDirectory() as d:
    usage = disk_usage(Path(d))
    print(usage.total > 0)
    print(0 <= usage.free <= usage.total)
    print(0 <= usage.used <= usage.total)
```

Expected properties on a normal local filesystem: three `True` lines. Do not rely on `used + free == total`; reserved blocks or filesystem accounting can differ. Free space does not reserve future writes, prove quota availability, or prevent a decompressor from exceeding the budget. A production worker should maintain its own limits, check errors, and use quotas or isolated storage where necessary.

## 6. tempfile: lifetime management and internal mechanisms

### 6.1 Why not invent a filename?

Consider a program that chooses `scratch.txt`, checks that the path does not exist, and then opens it for writing. The check and creation are separate operations. In a shared directory another process could create that name or a link between the two. Random-looking names alone are not sufficient: the creation operation must reserve the name without overwriting an existing entry. `tempfile` combines generated names with secure creation primitives. Avoid `tempfile.mktemp()`, which only provides a proposed name and leaves a race before opening it. Choose a trusted parent directory and explicit permissions appropriate for your environment.

| API | Typical use and result | Lifecycle / compatibility notes |
|---|---|---|
| `TemporaryDirectory(suffix=None, prefix=None, dir=None, ignore_cleanup_errors=False, *, delete=True)` | Context yields directory path as a string. | Default cleanup on exit; `delete` option added in 3.12. Do not disable cleanup for these exercises. |
| `TemporaryFile(mode='w+b', ..., dir=None)` | Open file-like object for scratch bytes. | Closes on exit; visible filename is not portable. |
| `NamedTemporaryFile(mode='w+b', ..., delete=True, *, delete_on_close=True)` | Named file-like object, accessible through `.name`. | `delete_on_close` added in 3.12; reopening rules vary by OS. |
| `SpooledTemporaryFile(max_size=0, mode='w+b', ...)` | File-like object initially using memory, can roll to disk. | Positive `max_size` controls rollover threshold, not overall file limit. Calling `fileno()` or `rollover()` can force rollover. Default zero does not impose a finite memory threshold. |
| `mkstemp(suffix=None, prefix=None, dir=None, text=False)` | Pair `(fd, absolute_path)`. | Caller must close descriptor and remove file. Prefer high-level APIs. |
| `mkdtemp(suffix=None, prefix=None, dir=None)` | Directory path; Python 3.12+ returns absolute path. | Caller must remove directory. |
| `gettempdir()` | String naming chosen default temporary directory. | Selection depends on environment and platform; not necessarily your project or a private parent. |

A high-level context manager is normally simpler than manually allocating and cleaning low-level resources. On a supporting Linux filesystem, `TemporaryFile` may be implemented without a visible directory entry; on other platforms it may have a name. Do not depend on this implementation detail. Closing a temporary file also does not mean securely erasing all physical storage copies. Avoid real secrets in the exercises.

### 6.2 Demonstration 6 — Automatic cleanup after an exception

```python
from pathlib import Path
from tempfile import TemporaryDirectory

try:
    with TemporaryDirectory(prefix='lifetime-lesson-') as d:
        root = Path(d)
        path = root / 'sample.txt'
        with path.open('wb') as stream:
            stream.write(b'partial')
            raise ValueError('controlled failure')
except ValueError as exc:
    print(str(exc))
print(stream.closed)
print(root.exists())
```

Expected output:

```text
controlled failure
True
False
```

Execution unwinds the inner context first, closing its stream. It then unwinds the outer context, removing the directory. The error reaches the specific exception handler after cleanup. Catching `Exception` everywhere or swallowing cleanup errors would make evidence unreliable. The handler in this demonstration handles only an intentional educational `ValueError`. Normal Python unwinding is not equivalent to crash recovery: power loss, forced termination and deletion failures may leave scratch artifacts. Do not treat a context manager as a guarantee against these external events.

### 6.3 Demonstration 7 — Anonymous-style and named scratch files

```python
from pathlib import Path
from tempfile import TemporaryDirectory, TemporaryFile, NamedTemporaryFile

with TemporaryDirectory(prefix='file-lesson-') as d:
    with TemporaryFile(dir=d) as f:
        f.write(b'hello')
        f.seek(0)
        print(f.read())
    print(f.closed)
    with NamedTemporaryFile(dir=d, delete_on_close=False) as g:
        name = Path(g.name)
        g.write(b'report')
        g.close()
        print(name.read_bytes())
        print(name.exists())
    print(name.exists())
```

Expected output on a normally writable local filesystem:

```text
b'hello'
True
b'report'
True
False
```

The default binary mode is deliberate. Seeking to zero changes the read position, not the contents. For the named file, `delete_on_close=False` lets us close its handle and reopen the path before context exit; the enclosing context still owns deletion. This avoids relying on reopening a still-open named handle on Windows. Close all extra handles before leaving. Do not copy the path to an external service or retain it after cleanup. When passing a temporary path to a library that expects a filename, prefer a closed named file or an explicitly created path within a temporary directory. Validate the receiving library's ownership contract.

### 6.4 Demonstration 8 — Spooling, not an unlimited cache

```python
from tempfile import TemporaryDirectory, SpooledTemporaryFile

with TemporaryDirectory() as d:
    with SpooledTemporaryFile(max_size=4, dir=d) as f:
        f.write(b'abcd')
        f.write(b'ef')
        f.seek(0)
        print(f.read())
        f.rollover()  # public method, safe even if already rolled
        f.seek(0)
        print(f.read(2))
    print(f.closed)
```

Expected output:

```text
b'abcdef'
b'ab'
True
```

The configured threshold is exceeded after the second write. In-memory contents can move into a disk-backed temporary file. The example demonstrates preserved content rather than inspecting private attributes to claim a precise storage implementation. An application can still write many bytes to disk; enforce a separate total-byte budget before writing. Spooling trades temporary memory for potential I/O and storage cost. It is useful for small payloads that occasionally exceed an expected memory size, but it is not a streaming parser or a secure storage boundary.

### 6.5 Cleanup failure and ownership

If you must use `mkstemp`, understand that its first result is an integer OS descriptor, not a Python file object. Convert it with `os.fdopen` (which normally assumes descriptor ownership), or close it with `os.close`, and ensure the path is removed in a `finally` block. Avoid double-close and do not unlink a name you did not create. This lesson uses high-level APIs instead. For `mkdtemp` a `try/finally` with removal of the returned, owned directory is necessary. Never combine `ignore_cleanup_errors=True` with a claim of confirmed cleanup. Report unexpected failures, retain only sanitized evidence, and stop if the remaining files are outside your authorization. If the OS prevents deletion because of an open handle, release that handle rather than changing global permissions.

## 7. Archive fundamentals and format choice

### 7.1 Archive versus compression

Consider three files of 100, 200 and 300 bytes. Their content total is 600 bytes. An archive has additional records identifying names, sizes and metadata, so an uncompressed container is usually larger than 600 bytes. A compressor may reduce redundancy in the data and metadata, but it has its own headers and computational cost. Random-like or already compressed content may grow. An archive can exist without compression; a compressor can process one byte stream without grouping multiple files. Neither provides authenticity or confidentiality by default.

ZIP and TAR have different access models. A normal ZIP container records a directory of entries, commonly near its end, enabling lookup of individual files. Each file can be independently stored or compressed. TAR is a sequence of headers and payloads with padding; it represents Unix-like metadata and can be processed sequentially. A plain TAR has no required compression. A `.tar.gz` is a TAR stream compressed using gzip. Accessing a member in such a stream can require decompression of preceding data or seeking with additional work. Format extensions describe a convention; they do not validate actual bytes. Do not rename a `.zip` into `.tar` and expect a conversion.

| Dimension | ZIP | TAR / TAR.GZ |
|---|---|---|
| Typical use | Exchange bundles, Python wheels, cross-platform data delivery | Unix-style distribution archives, toolchains, deployment bundles |
| Compression | Per member; stored, DEFLATE and other supported codecs | Optional stream compression; plain TAR or gzip/bzip2/xz in 3.13 |
| Entry metadata | Name, sizes, CRC, timestamps, flags, external attributes | Names, size, type, mode, mtime, owner/group, link metadata |
| Member lookup | Central-directory lookup | Often requires scanning or index-building |
| Metadata fidelity | Depends on creator and extractor | More representation of Unix types; still not complete filesystem backup |
| Extraction risk | Names, duplicates, unexpected attributes, resource consumption | Same plus rich link and special-file semantics |
| Trust | CRC helps detect some corruption, not origin | Header checks do not authenticate payloads |

Standard ZIP and TAR can contain duplicate names. They are ordered records, not automatically a unique-name dictionary. A manifest that uses a dict without checking duplicates may silently lose evidence. A tool that extracts multiple versions can overwrite earlier members. Define policy before reading or restoring. The lab rejects duplicates outright.

### 7.2 Content size, compression ratio and budgets

Let U be the total logical uncompressed bytes and C be the compressed payload bytes for a member. For C > 0, U/C is its expansion ratio. Example: U=1024, C=128 gives 8. If the representation is 128 bytes, the payload-size reduction is `(1024-128)/1024 = 0.875`, or 87.5%. The complete ZIP size also includes directory and member records. Never compute a ratio with a zero denominator; use an explicit empty-data policy. A ratio alone cannot bound resource use: a 2:1 expansion can still require enormous disk space. File count, total bytes, individual bytes, filename lengths, nested archives, CPU, memory and wall-clock budgets must all be considered. Do not create a high-expansion fixture here; this arithmetic is illustrative. Module 15 will study actual decompression resource limits.

## 8. zipfile: creation, inspection and reading

### 8.1 Main APIs

| API | Purpose and contract |
|---|---|
| `ZipFile(file, mode='r', compression=ZIP_STORED, allowZip64=True, compresslevel=None, *, strict_timestamps=True, metadata_encoding=None)` | Archive context; `r` read, `w` truncate/create, `x` exclusive create, `a` append. Use `x` for new owned paths. Unsupported compression or malformed input raises. |
| `write(filename, arcname=None, compress_type=None, compresslevel=None)` | Add existing path under explicit archive name. Returns `None`. Do not let absolute host paths leak into names. |
| `writestr(zinfo_or_arcname, data, compress_type=None, compresslevel=None)` | Add string (encoded as UTF-8) or bytes; optionally supply `ZipInfo`. Returns `None`. |
| `namelist()` / `infolist()` | List member names / `ZipInfo` records in archive order. |
| `getinfo(name)` | Look up member info by name; unknown name raises `KeyError`. Ambiguous names require info objects instead. |
| `open(name, mode='r', pwd=None, *, force_zip64=False)` | Open member stream, accepts name or `ZipInfo`; use a nested context. |
| `read(name, pwd=None)` | Return complete member bytes; unsuitable for unbounded input. |
| `testzip()` | Check members' CRC and headers; returns first bad member name or `None` if no bad member is found. Reads data; can be expensive and raise exceptions. |
| `extract(member, path=None, pwd=None)` / `extractall(path=None, members=None, pwd=None)` | Write members to filesystem; only trusted, inspected data in these exercises. Explicit destination required by our policy. |
| `is_zipfile(filename)` | Quick format recognition; not a full integrity/security check. |

`ZIP_STORED` does not compress; `ZIP_DEFLATED` requires `zlib`; BZIP2 and LZMA require respective extensions and some external tools may not support them. The 3.13 baseline supports ZIP64, with `allowZip64=True` by default. ZIP64 increases format limits, not application budgets. The standard library can read some encrypted ZIPs but does not create encrypted ZIPs. Do not infer secrecy from the filename or compression setting. ZIP timestamps have format limitations (including a restricted representable year range); `strict_timestamps=False` can clamp out-of-range timestamps rather than preserve them exactly. `ZipInfo.compress_level` is public in 3.13; advanced new codecs and APIs in later versions are not assumed here.

### 8.2 Demonstration 9 — Create, close and inspect a ZIP

```python
from pathlib import Path
from tempfile import TemporaryDirectory
from zipfile import ZipFile, ZIP_DEFLATED, is_zipfile

with TemporaryDirectory(prefix='zip-lesson-') as d:
    root = Path(d)
    source = root / 'metrics.csv'
    source.write_bytes(b'id,ms\n1,12\n')
    archive = root / 'bundle.zip'
    with ZipFile(archive, 'x', compression=ZIP_DEFLATED) as z:
        z.write(source, arcname='metrics.csv')
        z.writestr('notes.txt', b'ok')
    print(is_zipfile(archive))
    with ZipFile(archive, 'r') as z:
        print(z.namelist())
        print([(i.filename, i.file_size) for i in z.infolist()])
        print(z.testzip() is None)
        with z.open('metrics.csv') as member:
            print(member.read(12) == source.read_bytes())
print(root.exists())
```

Expected output:

```text
True
['metrics.csv', 'notes.txt']
[('metrics.csv', 11), ('notes.txt', 2)]
True
True
False
```

The archive is closed after creation so the directory records are finalized. The `arcname` is intentionally a simple relative member name. `namelist` and `infolist` are metadata inspection, not extraction. The known tiny CSV has 11 bytes, and a 12-byte read is sufficient to obtain the whole trusted member. `testzip` detects some corruption; it does not authenticate who created the package. The expected contents were compared independently against the original. On larger trusted files use bounded reads and streaming equality or verified digests; a hash lesson is scheduled in SC05.

### 8.3 ZipInfo fields and reading policy

| Field or method | Interpretation |
|---|---|
| `filename` | Parsed member name; archive naming rules are not necessarily host filesystem rules. |
| `file_size` | Declared uncompressed size in bytes. |
| `compress_size` | Declared stored/compressed payload size. |
| `compress_type` | Compression method identifier. |
| `CRC` | Stored CRC-32 integrity value; not a cryptographic signature. |
| `date_time` | ZIP-format timestamp tuple. It need not identify an unambiguous UTC instant. |
| `flag_bits` | Format flags, including encryption bit 0. |
| `create_system`, `external_attr` | Origin system and external attributes; interpretation varies, including Unix file type/mode conventions. |
| `is_dir()` | Whether the entry's name identifies a ZIP directory (trailing slash). Not a complete type/security validator. |

File sizes in metadata are declared, not proof of actual readable contents. Limits checked after opening cannot bound all parser allocations. A ZIP central directory is typically read when the archive opens, before you iterate over its entries. For hostile files, external resource constraints and further validation are required. This lesson intentionally keeps archive sizes and payloads tiny and trusted.

### 8.4 Demonstration 10 — Member reads, explicit extraction, and collision handling

```python
from pathlib import Path
from tempfile import TemporaryDirectory
from zipfile import ZipFile

with TemporaryDirectory() as d:
    root = Path(d)
    archive = root / 'trusted.zip'
    with ZipFile(archive, 'x') as z:
        z.writestr('report.txt', b'hello')
    out = root / 'restored'
    out.mkdir()
    with ZipFile(archive) as z:
        info = z.getinfo('report.txt')
        if z.namelist() != ['report.txt'] or info.file_size != 5:
            raise ValueError('unexpected trusted fixture')
        print(z.read(info))
        z.extract(info, path=out)
    print((out / 'report.txt').read_bytes() == b'hello')
    try:
        with (out / 'report.txt').open('xb'):
            pass
    except FileExistsError:
        print('collision prevented')
    print((out / 'report.txt').read_bytes())
```

Expected output:

```text
b'hello'
True
collision prevented
b'hello'
```

The demonstration uses exactly the archive created in the previous lines, a fresh destination, and a known member name. It does not make `extract` safe for arbitrary files. An extractor may normalize names, handle collisions, or overwrite files; a security policy should reject unexpected names rather than silently normalize them. `zipfile.Path` offers convenient archive traversal but does not sanitize member paths for you. In the guided lab, avoid general extraction entirely: read the exact verified members into bounded bytes, then write to fresh known filenames with exclusive creation. This avoids restoring unknown metadata and keeps the scope simple.

## 9. tarfile: creation, inspection and controlled extraction

### 9.1 Main APIs and modes

| API | Purpose and contract |
|---|---|
| `tarfile.open(name=None, mode='r', fileobj=None, bufsize=10240, **kwargs)` | Return a `TarFile`. `r:*` detects supported compression, `r:` requires plain TAR, `r:gz` expects gzip. `x` creates exclusively; `x:gz` creates a gzip-compressed TAR. |
| `add(name, arcname=None, recursive=True, *, filter=None)` | Add a file or directory with an optional archive name. `recursive=False` prevents adding children of a directory, not adding the directory itself. This filter is for archive creation, not extraction. |
| `getmembers()` / `getnames()` | Collect member metadata / names; may require scanning. |
| `getmember(name)` | Return matching `TarInfo`; with duplicates the last occurrence is selected. |
| `extractfile(member)` | Return a binary reader for supported file-like members, or `None` for unsupported kinds. It does not restore the path into a destination directory. |
| `extract(member, path='', set_attrs=True, *, numeric_owner=False, filter=None)` | Restore a member, optionally attributes; use explicit filter and destination. |
| `extractall(path='.', members=None, *, numeric_owner=False, filter=None)` | Restore members. Can partially extract before an error. No general rollback. |
| `is_tarfile(name)` | Detect a readable TAR format; not an authenticity check. |

Mode `r|*` provides sequential stream-oriented reading when the source is not seekable. It constrains random access, but does not automatically enforce a resource budget. TAR supports types that are unnecessary for our educational package: symlinks, hard links, device entries, FIFOs, directories and sparse files. A regular-file-only policy is often appropriate for data artifacts. Do not restore ownership and mode blindly from an archive. In particular, the `extractfile` API is not a regular-file validator; inspect type first.

### 9.2 Demonstration 11 — Plain TAR and its metadata

```python
from pathlib import Path
from tempfile import TemporaryDirectory
import tarfile

with TemporaryDirectory(prefix='tar-lesson-') as d:
    root = Path(d)
    source = root / 'notes.txt'
    source.write_bytes(b'ok')
    archive = root / 'bundle.tar'
    with tarfile.open(archive, 'x') as t:
        t.add(source, arcname='notes.txt', recursive=False)
    with tarfile.open(archive, 'r:') as t:
        members = t.getmembers()
        print([(m.name, m.size, m.isfile()) for m in members])
        if len(members) != 1 or not members[0].isfile():
            raise ValueError('unexpected trusted fixture')
        stream = t.extractfile(members[0])
        if stream is None:
            raise ValueError('no member stream')
        with stream:
            print(stream.read(3))
    print(source.read_bytes())
print(root.exists())
```

Expected output:

```text
[('notes.txt', 2, True)]
b'ok'
b'ok'
False
```

The plain TAR may be much larger than two bytes because headers, padding and end-of-archive blocks are needed. The archive's actual size is not asserted. `TarInfo` carries member attributes such as `name`, `size`, `type`, `mode`, `mtime`, `uid`, `gid`, `uname`, `gname` and `linkname`. `isfile()`, `isdir()`, `issym()`, `islnk()` and related methods describe member type. The guided lab narrows acceptance further to ordinary regular-file type codes and excludes sparse metadata. The data bytes are verified without applying archived ownership or permissions.

### 9.3 Extraction filters and version boundaries

Python 3.12 introduced TAR extraction filters. On the 3.13 teaching baseline, do not rely on the default policy; pass `filter='data'` explicitly for our trusted data extraction example. Python 3.14 changes the default to `data` and adds TAR Zstandard support when available. Some security-related features may be backported to earlier maintenance releases, so feature detection such as `hasattr(tarfile, 'data_filter')` matters when supporting older runtimes. Do not silently fall back to unrestricted extraction if the filter is absent.

The named filters express different trust assumptions: `fully_trusted` preserves broad archive functionality; `tar` restricts certain potentially dangerous filesystem effects; `data` restricts further, including certain links and special files and metadata restoration. They are not equivalent to forbidding every link, rejecting every suspicious name, or bounding decompression. The `data` filter can transform metadata and reject some paths; it is not a complete validation or resource-isolation layer. Extraction filters are applied as members are processed, so an earlier member may already be on disk when a later one fails. The usual `errorlevel=1` aborts on a filter refusal; do not set it to zero to bypass safety failures. Use a private fresh directory, explicit allowed member names and limits, and remove the failed stage. In this lesson only trusted, locally created archives are extracted. Do not use the following example for downloaded input.

### 9.4 Demonstration 12 — Trusted compressed TAR, explicit filter and byte verification

```python
from pathlib import Path
from tempfile import TemporaryDirectory
import tarfile

with TemporaryDirectory(prefix='targz-lesson-') as d:
    root = Path(d)
    source = root / 'report.txt'
    source.write_bytes(b'hello\n')
    archive = root / 'bundle.tar.gz'
    with tarfile.open(archive, 'x:gz') as t:
        t.add(source, arcname='report.txt', recursive=False)
    out = root / 'restored'
    out.mkdir()
    if not hasattr(tarfile, 'data_filter'):
        raise RuntimeError('Python with TAR data filter required')
    with tarfile.open(archive, 'r:gz') as t:
        members = t.getmembers()
        if len(members) != 1:
            raise ValueError('unexpected trusted fixture')
        m = members[0]
        if (m.name, m.size, m.type) != ('report.txt', 6, tarfile.REGTYPE):
            raise ValueError('unexpected member metadata')
        t.extractall(path=out, members=[m], filter='data')
    print(sorted(p.name for p in out.iterdir()))
    print((out / 'report.txt').read_bytes() == source.read_bytes())
print(root.exists())
```

Expected output:

```text
['report.txt']
True
False
```

There are six bytes including the newline. A gzip-compressed TAR remains an archive, not a ZIP. The expected name, count, size and type were checked before the controlled restore. The destination was created by this code and contained no earlier files or links. The explicit filter is defense in depth in this trusted case. The example does not demonstrate safe handling of malicious data, nor is its metadata test sufficient to make arbitrary TAR extraction secure.

### 9.5 Convenience utilities versus per-member control

`shutil.make_archive` can simplify conventional packaging when the source tree and format are known. It accepts a base filename (without format extension), format, root directory and optional base directory. For standard formats Python's implementations support the root parameter; custom registered archivers may have different behavior, including temporary changes to process working directory if they do not support it. Prefer explicit paths and known standard handlers. `shutil.get_archive_formats()` and `get_unpack_formats()` enumerate available registrations. Do not let untrusted users choose arbitrary format handlers or locations. `shutil.unpack_archive` is a convenience interface to extraction, not a sandbox. On 3.13 explicitly pass `filter='data'` when unpacking trusted TAR files via that interface; ZIP unpacking does not accept the same filter. In the following demonstration we deliberately create but do not automatically unpack the archive.

### 9.6 Demonstration 13 — make_archive with a narrow source directory

```python
from pathlib import Path
from tempfile import TemporaryDirectory
import shutil
from zipfile import ZipFile

with TemporaryDirectory() as d:
    root = Path(d)
    source = root / 'source'
    source.mkdir()
    (source / 'data.txt').write_bytes(b'example')
    archive = shutil.make_archive(str(root / 'package'), 'zip', root_dir=source)
    print(Path(archive).name)
    with ZipFile(archive) as z:
        print(z.namelist())
        print(z.read('data.txt'))
```

Expected output:

```text
package.zip
['data.txt']
b'example'
```

The output is placed outside the source directory, eliminating self-inclusion in this small tree. Direct `ZipFile.write` with a fixed list of members provides more precise inclusion control than generic tree packaging; choose the direct approach when a manifest is part of the application contract.

## 10. Extraction safety and resource-aware engineering

### 10.1 Threat model: what can go wrong?

The destination path of a restored member is derived from archive-controlled metadata. A path containing parent traversal, an absolute path, an alternate separator, a drive prefix or other ambiguous components may resolve differently from what a programmer expects. On a case-insensitive filesystem, two names that are different as strings can target the same entry. Names may also conflict with Windows reserved device names, trailing dots/spaces, Unicode normalization conventions or existing directories. Symbolic links may point outside a staging tree; hard links may refer to the same underlying file. Special entries can have semantics unlike normal files. A path check that ignores links or a concurrent writer may still be wrong. Merely checking `str(path).startswith(str(root))` is not a path containment test.

A good educational policy is narrower than a general archive implementation. The lab allows only two exact lowercase ASCII filenames, not arbitrary subdirectories or extensions; it rejects duplicates and checks types, sizes and bytes. No path derived from an unknown member is ever written. No arbitrary archive is opened. The fact that these checks are useful does not make them a comprehensive adversarial parser: the ZIP reader may normalize metadata, archive parsing can allocate before checks, compressed streams may consume CPU or buffers, and an attacker controlling a workspace could exploit race conditions. An actual untrusted-input service needs a separate security design, updated libraries, process isolation, OS-level disk/memory/CPU limits, timeouts and a trusted publication policy. These are studied later.

| Risk | Prevention at this level | Remaining concern in real systems |
|---|---|---|
| Traversal / absolute names | Exact allow-list, fresh owned output, no unknown name writes. | Complex path encodings, normalization and concurrency. |
| Duplicate / case collision | Require exactly one entry per canonical filename. | Filesystem and Unicode-specific equivalence. |
| Links and special files | Do not create links; reject unsupported type metadata; restore ordinary bytes only. | Parser semantics, unexpected metadata, pre-existing filesystem links. |
| File overwrite | Fresh directory, exclusive `xb` output writes. | Publication collision and TOCTOU in shared trees. |
| Resource exhaustion | Small trusted archive cap, member count, byte budgets and bounded reads. | Limits before parser allocation, CPU, compression ratio, nested archives and aggregate worker usage. |
| Data corruption | Compare exact original bytes; reject discrepancy. | Authentication of source, cryptographic digests/signatures, durability. |
| Confidentiality | Synthetic content; no host paths, credentials or logs in fixtures. | Permissions, shared temp storage, retention, encryption, redaction. |
| Failure leaves partial output | Verify before restoration; stage under context-managed workspace. | Crash recovery, output publication, cleanup failures. |

### 10.2 Safe path reasoning without extracting anything

The following example is a pure name-policy exercise. It does not create any archive entry or access any candidate path. It is intentionally stricter than general ZIP or TAR member naming rules.

### Demonstration 14 — Allow-list and duplicate detection

```python
ALLOWED = {'metrics.csv', 'notes.txt'}


def allowed_names(names):
    return len(names) == len(ALLOWED) and set(names) == ALLOWED


for names in (
    ['metrics.csv', 'notes.txt'],
    ['notes.txt', 'metrics.csv'],
    ['metrics.csv', 'metrics.csv'],
    ['metrics.csv', 'NOTES.TXT'],
    ['metrics.csv', 'subfolder/notes.txt'],
    ['metrics.csv', '../notes.txt'],
):
    print(allowed_names(names))
```

Expected output:

```text
True
True
False
False
False
False
```

A name policy here checks exact count and set equality. Set equality without count could accept a duplicate appended to a valid list. A generic filename policy is harder; do not change this exercise into a general extraction tool. The next stage of the curriculum covers hostile archive validation, not merely listing suspicious names.

### 10.3 Failure boundaries and least privilege

For the local lab, the process owns the temporary directory and is the only writer. There is no reason to run as administrator. All data is synthetic and the maximum logical payload is 1,536 bytes. The archive is at most 32,768 bytes under the application policy. If an input fails the contract, stop before restore. If a write fails after restore begins, the workspace owner removes the staging directory as part of normal exception unwinding. Do not publish or treat partially restored data as verified. Catch only anticipated errors at an appropriate boundary, for example `FileExistsError`, `PermissionError`, `zipfile.BadZipFile`, `tarfile.ReadError` or the application's `ValueError`. Avoid returning empty data on errors, which would confuse valid empty members with broken archives.

Disk space, CPU and memory budgets are different dimensions. A cap on on-disk bytes does not bound all decompressed content; a cap on declared metadata is not a proof of actual consumption. For this lab, trusted fixture provenance is an essential precondition. Do not remove it even if all tests pass. In a production setting, a supervised isolated worker would enforce independent quotas and a deadline, and a publisher would validate output before atomic visibility or a durable commit. That architecture is a later topic.

## 11. Complexity, measurement and format trade-offs

Let N be the number of files, B the total input bytes, A the archive bytes and M the largest member. These symbols describe the intended trusted workload, not worst-case malicious parsing complexity.

| Operation | Typical work / resource behavior |
|---|---|
| Copy a regular file | Reads/writes data proportional to its length; kernel fast-copy or filesystem optimizations can change observed work. |
| Move on same filesystem | Often metadata-dominated; actual filesystem behavior varies. |
| Copy/remove move fallback | Additional work and temporary space proportional to moved data, plus tree traversal. |
| Recursive copy or delete | Traverses N entries; copying regular contents additionally processes B bytes. |
| ZIP creation | Reads B bytes plus compression and metadata work; central directory proportional to number/size of metadata entries. |
| Plain TAR creation | Processes B plus headers/padding; compressed TAR adds codec work. |
| Member inspection | ZIP typically loads metadata/index at open; TAR inspection may scan the archive, and compressed TAR may decode preceding data. |
| `read()` of one whole member | Materializes M bytes (plus buffers); not appropriate for unbounded data. |
| Bounded streaming comparison | Retains a bounded chunk at a time plus stream/parser buffers; compares every byte. |
| Small lab restore | Keeps expected and verified bytes plus metadata, writes a copy; O(B+N) logical payload memory and O(B+A) staging disk up to constant factors. |

The `shutil` high-level API is valuable because it can delegate work to efficient OS operations. Do not extrapolate that a move always takes constant time or that compression improves runtime. Compression may reduce network and disk transfer bytes at the cost of CPU and memory, but a small artifact can be dominated by metadata. The appropriate decision depends on workload, codec availability, compression levels, I/O bottlenecks, distribution clients and required metadata. Measure a representative dataset before selecting defaults.

### 11.1 Demonstration 15 — Controlled size and elapsed-time observation

```python
from pathlib import Path
from tempfile import TemporaryDirectory
from time import perf_counter_ns
from zipfile import ZipFile, ZIP_STORED, ZIP_DEFLATED
import tarfile

payload = b'latency=12\n' * 80  # 880 bytes; small trusted example
with TemporaryDirectory() as d:
    root = Path(d)
    src = root / 'report.txt'
    src.write_bytes(payload)
    for label, compression in [('stored', ZIP_STORED), ('deflated', ZIP_DEFLATED)]:
        path = root / f'{label}.zip'
        start = perf_counter_ns()
        with ZipFile(path, 'x', compression=compression) as z:
            z.write(src, 'report.txt')
        elapsed = perf_counter_ns() - start
        with ZipFile(path) as z:
            correct = z.read('report.txt') == payload
        print(label, len(payload), path.stat().st_size, elapsed >= 0, correct)
    path = root / 'report.tar'
    with tarfile.open(path, 'x') as t:
        t.add(src, 'report.txt', recursive=False)
    print('tar', len(payload), path.stat().st_size)
```

Expected properties: the stored and deflated lines each report input size 880, a positive archive size, and two `True` values. The TAR line reports 880 and a positive archive size. On a typical build, the DEFLATE archive is smaller than the stored ZIP for this repetitive payload; exact sizes can vary with metadata and codec. This is not a performance benchmark asserting a winner. The elapsed-time comparison only demonstrates use of a monotonic performance clock; the actual duration is not printed. As a follow-up, record `elapsed` in nanoseconds for five fresh runs per format and describe OS page caching and scheduling as confounders. Keep the workload under the provided small limit. A repeated measurement does not prove the same behavior for already compressed model weights, random-like data or large directory trees.

## 12. Guided practical lab — Verified local service-report bundle

**Difficulty:** intermediate foundational. **Associated theory:** §§3–11. **Tools:** Python 3.13, `pathlib`, `shutil`, `tempfile`, `zipfile`, `tarfile`, `stat`, `unittest`. **Prerequisites:** read and write bytes, compare mappings, raise exceptions, use context managers, run tests. **Goal:** build a trusted ZIP or plain TAR from fixed synthetic records, verify the complete manifest and content, restore into a newly created private child, and clean up on both success and failure. This is a deliberately small data packaging utility, not a general archive extractor.

### 12.1 Contract and acceptance specification

| Contract field | Requirement |
|---|---|
| Inputs | `kind`: exact string `zip` or `tar`; `payloads`: ordinary dict with exactly `metrics.csv`, `notes.txt`, each exact `bytes`. |
| Payload budgets | Each member 0–1,024 bytes; combined 0–1,536 bytes. Exact boundary accepted. |
| Archive budget | On-disk file size at most 32,768 bytes; only locally created, regular archives in a private workspace. |
| ZIP mode | Create exclusively with DEFLATE; read only stored/deflated, unencrypted, non-directory entries; reject non-regular Unix type metadata where provided. |
| TAR mode | Plain TAR only, exclusively created, ordinary regular-file entries; no sparse entries, no links or special entries. |
| Name policy | Exactly the two allowed names once each, independent of archive order; no normalization or silently skipping extras. |
| Copy policy | Source unchanged; copy via `copy2`; move the staged `pending` directory into `stage`, not the source. |
| Verification | Check metadata against expected lengths; read each member at most expected length + 1; compare exact bytes against original known data. |
| Restore | Fresh `restored` directory after full verification; exclusive binary writes, verify restored bytes; do not apply archive permissions or ownership. |
| Output | Report mapping with `kind`, `members` (ordered tuple of `(filename, byte_count)` pairs), `total_bytes` (int). No path into deleted scratch directory. |
| Invalid input | `ValueError` for unsupported kind, schema, limits, unexpected manifest or payload mismatch. I/O and archive parser exceptions propagate; no broad suppression. |
| Ownership | `roundtrip` owns temporary directory; `run_workspace` requires caller-owned fresh empty private directory and does not delete it itself. All member/archive handles close before cleanup. |
| Safety | No real external archive, credentials, concurrent writer, arbitrary destination, recursive source import or uncontrolled resource load. |

The report is a successful-return summary, not a cryptographic signature. It is deterministic for given inputs; ZIP/TAR bytes need not be identical between runs because headers/timestamps/compression implementations differ. Byte comparison is a simple independent reference for these small inputs. Integrity of a received package is a separate problem that requires trusted expected data or authenticated metadata. The project later integrates a manifest and hashing lesson.

Representative input: `{'metrics.csv': b'id,ms\n1,12\n', 'notes.txt': b'ok'}`. Expected total: 11 + 2 = 13 bytes, and ordered manifest `(('metrics.csv', 11), ('notes.txt', 2))` in either format. A valid empty member has zero bytes; it must not be confused with a missing member. A malformed package is an error, not a partial success report.

### 12.2 Decompose before coding

1. Validate configuration and payloads before creating or opening anything.
2. Create the source and pending directories under the owned root; write the two known names, copy bytes and verify the staged data.
3. Move only the pending directory into a new stage directory. Make a ZIP or TAR under the root, not under stage.
4. Inspect member metadata and require exact count, names, sizes and supported types before any member content is restored.
5. Read and compare bounded data with the original bytes. Use the `ZipInfo` or `TarInfo` record, not ambiguous name lookups.
6. Only after all checks pass, create the restored directory, write each expected name in exclusive mode, and compare file contents.
7. Return the manifest and count; close resources and let the owner remove the workspace.

State flow: validated input → source/pending → stage → closed archive → verified payloads → restored scratch output → report → cleanup. Failure at any stage prevents a successful report. Note that `run_workspace` does not promise rollback on its own; the caller's outer context is responsible for cleaning partial files.

### 12.3 Guided implementation

Save the next Python block as `bundle_lab.py` in your private scratch folder. It contains a callable library and a tiny guarded demonstration. Do not import it into a production process as an untrusted-input service. Every public path argument is restricted by the stated private-workspace and trusted-fixture contract, not a security sandbox.

```python
from pathlib import Path
import shutil
import stat
import tarfile
from tempfile import TemporaryDirectory
from zipfile import ZipFile, ZIP_DEFLATED, ZIP_STORED

NAMES = ('metrics.csv', 'notes.txt')
MAX_MEMBER = 1_024
MAX_TOTAL = 1_536
MAX_ARCHIVE = 32_768


def validate(kind, payloads):
    if type(kind) is not str or kind not in ('zip', 'tar'):
        raise ValueError('kind must be zip or tar')
    if type(payloads) is not dict or set(payloads) != set(NAMES):
        raise ValueError('exactly the two expected filenames required')
    if any(type(key) is not str for key in payloads):
        raise ValueError('filenames must be strings')
    if any(type(data) is not bytes for data in payloads.values()):
        raise ValueError('payloads must be bytes')
    if any(len(data) > MAX_MEMBER for data in payloads.values()):
        raise ValueError('member too large')
    if sum(map(len, payloads.values())) > MAX_TOTAL:
        raise ValueError('total too large')
    return {name: payloads[name] for name in NAMES}


def check_manifest(entries, expected):
    # Each entry is (name, declared logical size, allowed regular type).
    if len(entries) != len(NAMES):
        raise ValueError('unexpected member count')
    seen = set()
    for name, size, allowed in entries:
        if name not in expected or name in seen or not allowed:
            raise ValueError('unexpected member name or type')
        if size != len(expected[name]):
            raise ValueError('unexpected member size')
        seen.add(name)
    if seen != set(expected):
        raise ValueError('missing member')


def read_checked(stream, expected):
    # This uses binary member readers for tiny, self-generated fixtures.
    data = stream.read(len(expected) + 1)
    if data != expected:
        raise ValueError('member content mismatch')
    return data


def zip_allowed(info):
    if info.is_dir() or info.flag_bits & 1:
        return False
    if info.compress_type not in (ZIP_STORED, ZIP_DEFLATED):
        return False
    if info.create_system == 3:
        file_type = stat.S_IFMT(info.external_attr >> 16)
        if file_type not in (0, stat.S_IFREG):
            return False
    return True


def tar_allowed(info):
    return (info.type in (tarfile.REGTYPE, tarfile.AREGTYPE)
            and info.sparse is None)


def create_archive(path, kind, stage):
    # Internal helper; caller already validated kind and owns all paths.
    if kind == 'zip':
        with ZipFile(path, 'x', compression=ZIP_DEFLATED) as archive:
            for name in NAMES:
                archive.write(stage / name, arcname=name)
    else:
        with tarfile.open(path, 'x') as archive:
            for name in NAMES:
                archive.add(stage / name, arcname=name, recursive=False)


def read_trusted_bundle(path, kind, payloads):
    # Preconditions: self-generated fixture in private non-concurrent storage.
    expected = validate(kind, payloads)
    if not stat.S_ISREG(path.lstat().st_mode):
        raise ValueError('regular archive file required')
    if path.stat().st_size > MAX_ARCHIVE:
        raise ValueError('archive too large')
    found = {}
    if kind == 'zip':
        with ZipFile(path, 'r') as archive:
            infos = archive.infolist()
            check_manifest([(i.filename, i.file_size, zip_allowed(i))
                            for i in infos], expected)
            for info in infos:
                with archive.open(info) as stream:
                    found[info.filename] = read_checked(stream, expected[info.filename])
    else:
        with tarfile.open(path, 'r:') as archive:
            infos = archive.getmembers()
            check_manifest([(i.name, i.size, tar_allowed(i))
                            for i in infos], expected)
            for info in infos:
                stream = archive.extractfile(info)
                if stream is None:
                    raise ValueError('missing member stream')
                with stream:
                    found[info.name] = read_checked(stream, expected[info.name])
    return found


def run_workspace(root, kind, payloads):
    expected = validate(kind, payloads)
    # root must be a freshly created, private directory owned by caller.
    if any(root.iterdir()):
        raise ValueError('workspace must be empty')
    source = root / 'source'
    pending = root / 'pending'
    stage = root / 'stage'
    source.mkdir()
    pending.mkdir()
    for name, data in expected.items():
        with (source / name).open('xb') as stream:
            stream.write(data)
        shutil.copy2(source / name, pending / name)
        if (pending / name).read_bytes() != data:
            raise ValueError('copy mismatch')
    shutil.move(pending, stage)
    archive = root / f'bundle.{kind}'
    create_archive(archive, kind, stage)
    verified = read_trusted_bundle(archive, kind, expected)
    restored = root / 'restored'
    restored.mkdir()
    for name in NAMES:
        with (restored / name).open('xb') as stream:
            stream.write(verified[name])
        if (restored / name).read_bytes() != expected[name]:
            raise ValueError('restore mismatch')
        if (source / name).read_bytes() != expected[name]:
            raise ValueError('source changed')
    manifest = tuple((name, len(verified[name])) for name in NAMES)
    return {'kind': kind, 'members': manifest,
            'total_bytes': sum(size for _, size in manifest)}


def roundtrip(kind, payloads):
    expected = validate(kind, payloads)
    with TemporaryDirectory(prefix='bundle-lab-') as d:
        return run_workspace(Path(d), kind, expected)


if __name__ == '__main__':
    payloads = {'metrics.csv': b'id,ms\n1,12\n', 'notes.txt': b'ok'}
    for kind in ('zip', 'tar'):
        print(roundtrip(kind, payloads))
```

Expected output:

```text
{'kind': 'zip', 'members': (('metrics.csv', 11), ('notes.txt', 2)), 'total_bytes': 13}
{'kind': 'tar', 'members': (('metrics.csv', 11), ('notes.txt', 2)), 'total_bytes': 13}
```

### 12.4 Trace the implementation and limitations

- `validate` produces a new mapping of immutable byte objects in fixed order; it does not deep-copy arbitrary objects or coerce text to bytes. The maximum total is independently checked because two individually valid members can exceed it together. These caps are chosen for this lesson, not universal industry thresholds.
- `check_manifest` is a preflight over metadata, not a proof of readable contents. A duplicate entry fails even if its size is correct. The method receives simple tuples built from trusted parser metadata. Both ZIP and TAR collect metadata before the loop; a cap on archive bytes before parsing is useful but does not bound parser allocations or arbitrary malicious inputs. Do not expand the trust boundary.
- `read_checked` performs one bounded read of a ZIP/TAR file member reader. It is not a universal protocol for arbitrary streams, which might return short reads or block indefinitely. For these trusted regular-file fixtures, we compare the resulting bytes exactly. A valid zero-length payload returns `b''`; a missing stream is an error.
- `run_workspace` verifies staging, retains the original, creates the archive, then restores verified bytes. `copy2` and `move` are not transactional; the owner cleans the root on failure. There is no attempt to publish a persistent file. A failure midway through `run_workspace` leaves partial scratch state until its caller exits the directory context. Do not call it on a non-private tree. In `roundtrip`, Python evaluates the return value, exits the `with` context, then returns the report; if cleanup raises, no report is successfully returned.
- The code only restores known regular bytes with fixed paths; archived mode, timestamps and owners are intentionally not restored. Both ZIP type conventions and TAR parser behavior have richer edge cases than this restricted exercise. A valid archive can still exceed application budgets. No safety claim extends to external archives, malicious metadata, concurrent modifications or arbitrary decompression.

### 12.5 Guided tests

Save as `test_bundle_lab.py` in the same scratch folder. Use `unittest` rather than bare `assert` so checks remain active under `-O`. The tests create only small owned fixture archives. The duplicate and directory entries are ordinary locally created records; suspicious path-name cases are pure metadata tuples and never extracted or written as member paths. The malformed format fixture is three inert bytes. Do not substitute a downloaded archive. Tests explicitly exercise the expected contents, count, limits, type policy, error propagation and cleanup.

```python
from io import BytesIO
from pathlib import Path
from tempfile import TemporaryDirectory
import tarfile
import unittest
import warnings
from zipfile import ZipFile, BadZipFile

import bundle_lab as lab


class BundleTests(unittest.TestCase):
    def setUp(self):
        self.data = {'metrics.csv': b'abc', 'notes.txt': b'de'}
        self.members = (('metrics.csv', 3), ('notes.txt', 2))

    def test_reports_and_input_unchanged(self):
        original = dict(self.data)
        for kind in ('zip', 'tar'):
            with self.subTest(kind=kind):
                self.assertEqual(lab.roundtrip(kind, self.data),
                                 {'kind': kind, 'members': self.members, 'total_bytes': 5})
        self.assertEqual(self.data, original)

    def test_workspace_contents_and_normal_cleanup(self):
        for kind in ('zip', 'tar'):
            with self.subTest(kind=kind):
                with TemporaryDirectory() as d:
                    root = Path(d)
                    lab.run_workspace(root, kind, self.data)
                    self.assertFalse((root / 'pending').exists())
                    self.assertTrue((root / f'bundle.{kind}').is_file())
                    for folder in ('source', 'stage', 'restored'):
                        self.assertEqual(sorted(p.name for p in (root / folder).iterdir()),
                                         list(lab.NAMES))
                        for name, data in self.data.items():
                            self.assertEqual((root / folder / name).read_bytes(), data)
                self.assertFalse(root.exists())

    def test_empty_and_exact_limits(self):
        for kind in ('zip', 'tar'):
            self.assertEqual(lab.roundtrip(kind, dict.fromkeys(lab.NAMES, b''))['total_bytes'], 0)
            self.assertEqual(lab.roundtrip(kind, {'metrics.csv': b'a' * 1024,
                                                'notes.txt': b'b' * 512})['total_bytes'], 1536)

    def test_invalid_schema_and_size(self):
        for data in ({}, {'metrics.csv': b''},
                     {'metrics.csv': b'', 'notes.txt': 'text'},
                     {'metrics.csv': bytearray(), 'notes.txt': b''},
                     {'metrics.csv': b'a' * 1025, 'notes.txt': b''},
                     {'metrics.csv': b'a' * 1024, 'notes.txt': b'b' * 513}):
            with self.subTest(data_type=type(data)):
                with self.assertRaises(ValueError):
                    lab.roundtrip('zip', data)
        with self.assertRaises(ValueError):
            lab.roundtrip('rar', self.data)

    def test_metadata_policy_without_extraction(self):
        good = [('metrics.csv', 3, True), ('notes.txt', 2, True)]
        lab.check_manifest(good[::-1], self.data)
        for entries in (good[:1], good + good[:1],
                        [good[0], good[0]],
                        [good[0], ('NOTES.TXT', 2, True)],
                        [good[0], ('../notes.txt', 2, True)],
                        [good[0], ('notes.txt', 1, True)],
                        [good[0], ('notes.txt', 2, False)]):
            with self.subTest(entries=entries):
                with self.assertRaises(ValueError):
                    lab.check_manifest(entries, self.data)

    def test_wrong_content_same_length(self):
        with TemporaryDirectory() as d:
            root = Path(d)
            path = root / 'wrong.zip'
            with ZipFile(path, 'x') as z:
                z.writestr('metrics.csv', b'xyz')
                z.writestr('notes.txt', b'de')
            with self.assertRaisesRegex(ValueError, 'content mismatch'):
                lab.read_trusted_bundle(path, 'zip', self.data)

    def test_duplicate_zip_rejected(self):
        with TemporaryDirectory() as d:
            path = Path(d) / 'duplicate.zip'
            with ZipFile(path, 'x') as z:
                z.writestr('metrics.csv', b'abc')
                with warnings.catch_warnings():
                    warnings.simplefilter('ignore', UserWarning)
                    z.writestr('metrics.csv', b'abc')
            with self.assertRaises(ValueError):
                lab.read_trusted_bundle(path, 'zip', self.data)

    def test_wrong_tar_type_rejected(self):
        with TemporaryDirectory() as d:
            path = Path(d) / 'wrong.tar'
            with tarfile.open(path, 'x') as t:
                regular = tarfile.TarInfo('metrics.csv')
                regular.size = 3
                t.addfile(regular, BytesIO(b'abc'))
                directory = tarfile.TarInfo('notes.txt')
                directory.type = tarfile.DIRTYPE
                t.addfile(directory)
            # Match the declared lengths to isolate the type-policy failure.
            expected = {'metrics.csv': b'abc', 'notes.txt': b''}
            with self.assertRaisesRegex(ValueError, 'unexpected member name or type'):
                lab.read_trusted_bundle(path, 'tar', expected)

    def test_corrupt_format_propagates(self):
        with TemporaryDirectory() as d:
            path = Path(d) / 'invalid.zip'
            path.write_bytes(b'bad')
            with self.assertRaises(BadZipFile):
                lab.read_trusted_bundle(path, 'zip', self.data)
            with self.assertRaises(tarfile.ReadError):
                lab.read_trusted_bundle(path, 'tar', self.data)

    def test_archive_budget_before_parser(self):
        with TemporaryDirectory() as d:
            path = Path(d) / 'too-big.zip'
            path.write_bytes(b'x' * (lab.MAX_ARCHIVE + 1))
            with self.assertRaisesRegex(ValueError, 'archive too large'):
                lab.read_trusted_bundle(path, 'zip', self.data)

    def test_nonempty_workspace_unchanged(self):
        with TemporaryDirectory() as d:
            root = Path(d)
            sentinel = root / 'existing.txt'
            sentinel.write_bytes(b'keep')
            with self.assertRaises(ValueError):
                lab.run_workspace(root, 'zip', self.data)
            self.assertEqual(list(root.iterdir()), [sentinel])
            self.assertEqual(sentinel.read_bytes(), b'keep')

    def test_exception_cleanup(self):
        with self.assertRaisesRegex(ValueError, 'controlled'):
            with TemporaryDirectory() as d:
                root = Path(d)
                lab.run_workspace(root, 'tar', self.data)
                raise ValueError('controlled failure')
        self.assertFalse(root.exists())


if __name__ == '__main__':
    unittest.main()
```

Run `python bundle_lab.py`, then `python -m unittest -v test_bundle_lab`, and finally `python -O -m unittest -v test_bundle_lab`. Expected outcome: twelve test methods pass each time (test runner durations vary). Review the traceback if a test fails; do not remove a test or change an expected value to force a green result. `setUp` resets fixture inputs per test. `subTest` supplies case context. The explicit `assertRaises` checks reject invalid inputs rather than merely checking that output is empty. The cleanup test deliberately raises after actual filesystem operations, and checks the path no longer exists after the exception escapes the owned context. It does not simulate power loss or permission failures.

### 12.6 Guided trace, debugging and evidence

Trace the example in §12.3 using a table with columns phase, known paths, member names, bytes read/written, open resource owner, and next expected outcome. At the archive phase verify both names are present once. At the verified phase the original byte mapping and found byte mapping must agree. At the report phase the total is 13, not the physical ZIP/TAR size. At cleanup the root no longer exists. To observe the intermediate tree, call `run_workspace` with a directory created by your own outer `TemporaryDirectory` and inspect only paths inside it. Do not disable cleanup or return that directory for reuse.

If `FileExistsError` appears, determine which path was already present; start a fresh owned workspace instead of overwriting. If a parser raises, distinguish unsupported format from corrupted data; never blindly retry with unrestricted extraction. If `PermissionError` occurs, stop, close handles, and verify your scratch permissions. If the content comparison fails, compare sizes and use a tiny synthetic fixture to locate the discrepancy. Do not log real data bytes. If a cleanup error is raised, do not claim success; retain safe failure information and address only owned resources.

**Evidence and acceptance:** submit the source code you typed, Python version, exact commands, the two actual test summaries, the intermediate trace, the normal and exception cleanup observations, and explanation of the limits and ownership contract. Verify one extra boundary case independently. Explain why a successful `ZipFile.testzip()` would not replace comparison against known originals. The guided implementation is educational reference code; independent tasks below require your own solutions. Passing these supplied tests establishes only the exercised behavior, not broad production readiness.

## 13. Independent practical exercises

All exercises use Python 3.13, the standard library and synthetic data, in a private scratch folder. Scripts and datasets are temporary practice artifacts, not additional curriculum files. Each exercise uses an outer `TemporaryDirectory` owned by the exercise driver. Never take a user-supplied filesystem path or downloaded archive for these tasks. Use exact byte comparisons on small data. Stop on unexpected paths, errors or exhausted budgets; no elevated permissions or destructive retry. Implement your own solutions and tests before requesting feedback. Hints progress from design to implementation guidance; complete independent solutions are intentionally withheld.

### Exercise 1 — Copy, compare and relocate a report

**Level:** beginner. **Objective and prerequisites:** apply §4 and §6, use `Path`, binary mode and exceptions. **Problem:** create a verified copy of a tiny text report and relocate only the copy. **Input contract:** fixed filename `report.txt`, exact bytes `b'count=3\n'` (8 bytes); no external paths. **Output contract:** a mapping with `size`, `source_intact`, `staged_intact`, `old_copy_absent`, all three flags true on success. A separate driver observes cleanup.

**Functional requirements:** create source/staging children; use `copy2` with an explicit nonexistent target; compare content; move the copy into a fresh child name; verify original and moved bytes; prevent overwriting any existing target (within your private non-concurrent workspace); return a report, not the scratch path. Do not delete the source manually. Separate path planning from actual copying. Trace the three paths and existence states after every operation. Try `b''` and exactly 128 bytes as boundary inputs; reject 129 bytes before writing. An intentional collision uses a known sentinel you created in your own scratch tree and must preserve the sentinel. Do not simulate permissions by modifying real system permissions.

**Hints:** first sketch source/copy/final; then choose `copy2` and `move`; finally check expected bytes and existence before return. If a report claims success although the copied path still exists, inspect the `move` destination's directory semantics. **Tests:** normal report, empty input, limit, limit+1, destination collision, controlled exception with cleanup. Use `unittest` assertions, including exact original content, and run under normal and optimized modes. Compare source and final bytes rather than just equal sizes. The workload is O(B) logical copied bytes, and at most two small file copies are needed at a time. **Deliverables and acceptance:** script, tests, trace, actual output and cleanup evidence; every test passes and you can explain the metadata guarantee and why cross-filesystem move may differ. Do not claim cross-filesystem testing from this local move.

### Exercise 2 — Temporary-resource lifecycle journal

**Level:** beginner/intermediate. **Objective and prerequisites:** apply §6 with file handles, exception propagation and byte-position management. **Problem:** implement a `summarize_chunks(chunks)` function that writes a bounded sequence of byte chunks to a `SpooledTemporaryFile` and reads back its total size. Use `max_size=16` as the spool threshold, not as the total limit. **Input:** a list or tuple of at most four exact `bytes` chunks, at most 16 bytes per chunk, maximum total 48 bytes. **Output:** `{'chunks': n, 'bytes': total, 'preview': first_4_bytes}`; no returned handle or path. Reject wrong types or over-budget input before writing. Use a private directory as the spool location. A separate driver must prove cleanup after a deliberately raised local `ValueError` after writing.

Example: `[b'ab', b'cdef']` → `{'chunks': 2, 'bytes': 6, 'preview': b'abcd'}`. Empty input → count and size zero, `b''` preview. A 16-byte chunk plus one byte crosses the spool threshold; content and size should remain correct. **Decomposition:** validate counts and lengths, allocate context, write sequentially, use position to track bytes, seek to start, read a bounded preview, return immutable data, close. Record an ownership trace. **Hints:** `tell()` reports a position, not always total length; here writes begin at zero and never seek backward until the end. Explicit `rollover()` may help you explore spooling but is not required. **Tests:** zero chunks, exactly threshold, threshold+1, maximum total, total+1, non-bytes, too many chunks, exception cleanup. Avoid private `_rolled` as a public contract or claiming actual physical disk I/O from a name. A total budget controls payload work but not all memory and disk overhead. **Deliverables and acceptance:** implementation, actual tests and explanation of why spooling is not a cap on total bytes; demonstrate no leaked handle, no stale path and error propagation. No arbitrary streams or real secrets.

### Exercise 3 — Manifest comparison across trusted ZIP and TAR

**Level:** intermediate. **Objective and prerequisites:** apply §§7–10, mapping equality, sorting and archive contexts. **Problem:** create the same three synthetic regular files in both formats and produce a canonical logical manifest without extracting them. **Input schema:** exactly `a.txt`, `b.txt`, `c.txt` with bytes `b'A'`, `b'BB'`, `b''`; allow payload variations of up to 32 bytes each. **Output:** tuple `(('a.txt', 1), ('b.txt', 2), ('c.txt', 0))` plus total size 3 for either format. The physical archive sizes are separate observed fields, not expected to match. Reject extra or missing members, duplicates and non-regular member types; check every payload against its known original.

**Requirements:** create exclusively, use explicit archive names, plain TAR only, inspect member metadata before reading, read bounded bytes from exact member info objects, do not call general extraction. Use a separate normalized representation for comparison. Test two different insertion orders to ensure your manifest is canonical; the archived order itself may differ. **Hints:** first compare a list of names with a set of expected names plus count; then build `(name, size)` entries; finally sort by name and compare with an independently calculated manifest from the original mapping. Never silently deduplicate. **Tests:** normal, empty member, maximum-size fixture, missing member, benign duplicate, same-length changed content, and unexpected directory metadata; construct only self-generated fixtures, never restore an unexpected one. Check cleanup on success and a controlled failure. O(B+N log N) logical work for reading and sorting with N=3, plus library parsing/codec overhead. **Deliverables and acceptance:** program, tests, exact logical reports and observed physical sizes; explain why a CRC success alone cannot prove the expected manifest and why archive size differs from uncompressed size.

### Exercise 4 — Validation-first restoration into private staging

**Level:** intermediate/advanced foundational. **Objective and prerequisites:** compose §10 and §12 concepts without copying the guided implementation. **Problem:** restore a small, self-generated plain TAR with one expected file `summary.txt` and a known payload no longer than 64 bytes. **Output:** success report `{'filename': 'summary.txt', 'size': 4}` for `b'done'`, plus a separate driver check of restored bytes. Reject absent, extra, duplicate, wrong-name, wrong-type and wrong-size metadata before creating a destination. No general nested directories or archived permissions. A metadata test for an unexpected path is performed using a tuple/string only, never an actual extraction. **Requirements:** caller owns a fresh private root and archive; validate exact manifest, read expected length+1, compare bytes; only then create a new `verified` child and use exclusive binary creation. Do not overwrite a sentinel in a deliberately nonempty destination; fail instead. If content mismatches, no restored directory is created. On I/O failure after writing starts, the outer context cleans the workspace. Avoid `extractall` because this exercise needs no arbitrary path restoration.

**Hints:** first design separate `check` and `restore` functions; second ensure the check returns verified bytes not an untrusted path; third keep writes outside the verification loop. Use an independent literal expected payload to catch same-length corruption. **Tests:** ordinary, empty, exact 64-byte limit, 65-byte reject, metadata rejection without filesystem changes, wrong same-length bytes, destination exists, controlled failure cleanup. Test under `-O`. Do not create a real symlink or unsafe archive to test this lesson's name policy. The data buffer is bounded by the small exercise contract; parser allocation, crash recovery and concurrent interference are outside its scope. **Deliverables and acceptance:** code, tests, rejection reasons, trace of preflight vs write, before/after directory listings, normal and exception cleanup evidence. Explain why the function is suitable only for its stated trusted input and why `filter='data'` would not prove full safety for other inputs.

## 14. Integrated independent mini-project — Synthetic export and restore verifier

This mini-project connects the lesson to the scheduled Module 14 file-and-time toolkit project without creating a new canonical project directory. It is an independent assignment, not a supplied production-ready tool or a verified learner-completed project. Use no real logs or downloaded data.

### 14.1 Business problem and requirements

A fictional ML service emits a small metrics CSV and a run-summary text file. Your offline tool needs to stage, package and verify the export in one isolated workflow. The consumer is a local analyst who wants a deterministic report of logical members, not access to arbitrary filesystem paths. Support `zip` and plain `tar` formats. Implement a small `argparse` interface with `--format {zip,tar}` and `--scenario {normal,empty,boundary,mismatch}`; no positional paths, network, or user-provided archive filenames. The default run uses the normal fixture. Create a private workspace for each run, with fixed children and exclusive writes. You are allowed to select internal functions and error types, but the observable contract below must remain stable.

| Scenario | `metrics.csv` payload | `notes.txt` payload | Expected |
|---|---|---|---|
| normal | `b'id,ms\n1,12\n'` | `b'ok'` | 13 logical bytes, verified. |
| empty | `b''` | `b''` | 0 logical bytes, verified (both entries still present). |
| boundary | `b'a' * 1024` | `b'b' * 512` | 1,536 logical bytes, verified. |
| mismatch | same as normal | original `b'ok'`, package substitute `b'no'` | verification fails, no restored output, no success JSON. |

The boundary fixture is a byte-budget test, not semantically valid CSV; the project verifies byte packaging, not CSV syntax. If you choose to add CSV schema validation as an extension, isolate that feature and use distinct test fixtures; do not silently change this contract.

**Output schema:** one JSON object on stdout on success, containing `format` (string), `members` (list of objects with `name` and `bytes`, lexicographically sorted by name), `total_bytes` (integer), and `verified` (Boolean true). On failure return exit status 1 for verification/I/O errors and a concise diagnostic on stderr; invalid CLI arguments use `argparse`'s normal error behavior. No success JSON or partial final artifact on failure. The private workspace must be gone after ordinary exit, before emitting success JSON. Do not include temporary absolute paths, credentials, or raw payloads in final reports. Example expected stdout object (whitespace is not significant):

```json
{"format":"zip","members":[{"name":"metrics.csv","bytes":11},{"name":"notes.txt","bytes":2}],"total_bytes":13,"verified":true}
```

The tool should use application limits identical to the guided lab (1,024 individual, 1,536 total, 32,768 archive bytes). You may choose ZIP stored or DEFLATE but must document the choice and compare logical bytes, not physical archive size. Plain TAR only for this project. All filenames are fixed; no links or directory metadata are accepted as payload members. Verify source, staged copy, manifest, bytes and restored output. Never use `rmtree` with externally supplied paths. Do not preserve temporary artifacts to make debugging convenient; collect sanitized evidence inside the owned context. No durable publication required.

### 14.2 Implementation milestones and hints

| Milestone | Required independent work | Evidence |
|---|---|---|
| 1 — contract | Define constants, input fixture factory, validation and error behavior. | Table of accepted/rejected examples, tests for bounds. |
| 2 — staging | Create fresh root, preserve source bytes, copy into owned stage. | File-state trace, explicit verification. |
| 3 — packaging | Create both formats under known filenames outside stage. | Manifest inspection, archive size recorded separately. |
| 4 — verification | Preflight names/count/types/sizes, read bounded payloads, compare originals. | Wrong-content and missing-member tests; no restoration before full verification. |
| 5 — restoration | Write exclusively to fresh child and verify output. | Source/stage/restored byte comparison. |
| 6 — CLI | Convert successful results to JSON, propagate meaningful failure and cleanup. | stdout/stderr/exit-code contract observations. |
| 7 — independent review | Test both formats and all scenarios, review unsafe paths and resource lifetime. | Test transcript, correction log and independent oral defense. |

Write tests before the final implementation where feasible. For a first hint, split `create`, `inspect`, `verify`, `restore`, and `main`; a second hint is to define a plain expected manifest from fixture data without using archive libraries, and compare it to both formats. A third hint: return only a report from the temporary context and print after it has exited. Use direct calls to your functions for unit tests; CLI smoke tests can be run manually until you study `subprocess` in the next lesson. Do not introduce a shell-based script or arbitrary commands here.

### 14.3 Test matrix and acceptance

Run all four scenarios for each format (eight configurations). Add unit tests for exact member-size limit, total budget exceeded by one byte, invalid format, wrong data type, benign duplicate/missing/extra members, wrong type metadata, equal-size different bytes, an existing destination that remains unchanged, malformed tiny format, and failure after staging with verified cleanup. Use synthetic metadata-only name tests for traversal and case conflicts, not extraction attempts. An independent oracle derives expected sorted member names and sizes from the known input dictionary. Do not derive expected values from the function under test. Confirm all paths created by each run are removed under normal exception unwinding. Compare parsed JSON objects, not formatting. Document actual execution mode, version, commands and actual output. Deliberately introduce one reversible defect in a temporary copy (for example a skipped same-size content comparison) and show the unchanged tests fail, then restore the original and rerun. Never modify approved curriculum files to perform mutation testing.

**Acceptance gate:** both formats produce exact successful logical reports; all invalid scenarios fail without success output; all stated normal and exception cleanup cases pass; no hidden file, credential, external input or uncontrolled directory access is introduced; the test suite remains effective under `python -O`; the learner can explain the threat model and scope limitations. Do not claim crash resilience or safe external archive handling. Submit scripts and tests only in your private practice workspace, actual sanitized execution evidence, and a short trade-off analysis comparing ZIP and TAR. The curriculum deliverable here specifies the project; the independent implementation is intentionally left to you.

## 15. Engineering applications, troubleshooting and review

### 15.1 Applied engineering patterns

| Domain | Useful pattern | Important limitation |
|---|---|---|
| Data engineering | Package a verified small export manifest and stage temporary conversions. | Real data pipelines need streaming, quotas, schema checks and durable publication. |
| ML engineering | Bundle evaluation results or local artifact metadata for transport. | Large checkpoints, secrets and third-party model archives need independent trust/size checks. |
| MLOps and DevOps | Build reproducible release inputs from an explicit file allow-list. | Metadata, permissions, timestamps and compression may change byte reproducibility. |
| SRE | Create sanitized diagnostic bundles in a private workspace. | Redaction must happen before packaging; copying a whole logs folder risks leaking data. |
| Backend services | Work with temporary upload buffers and clean up after validation. | External uploads are untrusted; enforce OS-level limits and isolate processing. |
| AI infrastructure | Compare compressed artifact transfer size and extraction cost. | Do not assume model weights compress well; benchmark actual workload and account for storage/CPU. |

These are application patterns, not claims that the teaching lab meets enterprise deployment standards. Production artifacts often have manifests, checksums, provenance, signed metadata, access controls and retention policies. A later SC05 lesson covers hash and authentication primitives; later modules cover stronger untrusted data and system design.

### 15.2 Troubleshooting table

| Symptom | Likely cause | Safe diagnostic / correction |
|---|---|---|
| `SameFileError` | Paths resolve to same underlying file. | Inspect intended source and destination in your scratch workspace. Choose a new target. |
| `FileExistsError` | Exclusive creation or fresh tree contract rejected collision. | Preserve existing file. Create a fresh owned workspace rather than overwriting. |
| `PermissionError` | Directory or file access disallowed, or Windows open-handle deletion. | Close handles, inspect private workspace permissions, report failure. Do not escalate privileges. |
| Copied file has different owner or ACL | `copy2` is not full metadata replication. | Compare only supported fields and documented requirements; never assume universal preservation. |
| Source disappeared after move | Moved original instead of staged copy. | Trace path arguments; recreate synthetic fixture; do not reproduce on real data. |
| `BadZipFile` / `ReadError` | Invalid/truncated data or wrong format. | Check provenance and correct mode with known fixture; do not blindly try extraction. |
| Output has fewer members | Duplicate names overwritten in dict, or unexpected skip. | Inspect ordered metadata, check count and uniqueness before mapping. |
| Sizes match but bytes differ | Content substitution or wrong source. | Compare independent expected bytes. Do not accept size alone. |
| ZIP write cannot use DEFLATE | Optional compression module unavailable. | Verify Python build, record limitation, use stored format only in explicitly allowed alternative. |
| TAR filter not available | Older or unsupported Python build. | Feature-check and use supported updated Python; do not disable filtering. |
| Temporary path remains | Lifetime owner didn't exit, external termination, or cleanup error. | Inspect own handle state and error; only clean the known owned scratch directory. |
| Archive much larger than content | Headers, padding or poor compression. | Compare logical size and physical size separately; don't assume compression always shrinks. |

### 15.3 Version and portability checklist

- Python 3.13 core baseline; use supported security-patched installations. `NamedTemporaryFile(delete_on_close=...)` and `TemporaryDirectory(delete=...)` require 3.12+. TAR extraction filters were introduced in 3.12 (and may be backported). Explicit `data` filter remains the lesson policy regardless of the 3.14 default change.
- Python 3.13 documents a public `ZipInfo.compress_level` attribute and changed nested `rmtree` missing-file handling; this lesson does not depend on private API names. Python 3.14 TAR Zstandard support is version-/build-dependent; not required here.
- Some filesystems have case-sensitive names; others may be case-insensitive or normalize names. Keep fixed ASCII filenames in the exercises. Use `Path` for native paths and explicit relative archive names; do not build paths by assuming `/` or `\\` is the host separator.
- POSIX and Windows differ in mode/owner information, open-handle deletion, rename behavior, link support and timestamp granularity. This lesson verifies contents and simple existence invariants, not exact permissions or timestamps across platforms. ZIP timestamps are not an unambiguous UTC audit record. The preceding datetime lesson provides canonical timestamp policy if needed.
- Check the format/compression support of the intended consumer; do not infer compatibility from one successful local test. Kernel fast-copy, network filesystem semantics, quotas, atomic rename and persistence need deployment-specific verification.

### 15.4 AI-assisted coding verification protocol

Attempt the four independent exercises before asking AI for an implementation. You may ask for a hint, an explanation of a traceback or a review of your own code. Treat generated suggestions as hypotheses. Reject suggestions that silently accept arbitrary archive paths, disable TAR filters, overwrite existing output, ignore cleanup failures, relax byte budgets or delete tests. Do not provide actual logs, credentials or sensitive filenames to an AI coding tool. Ask the reviewer to identify which function owns each resource, then verify it in your own execution trace. Keep an untouched baseline test suite and an independent manifest oracle. If an AI claims all tests passed, reproduce the command and inspect the actual output. Inject a small, controlled defect into a scratch copy to establish that the tests actually discriminate; do not use dangerous archive payloads. Be able to rewrite the name policy and explain the cleanup path without AI.

## 16. Knowledge and practical assessment

Attempt these without notes first, then use the lesson to correct gaps. Answers to independent assessments are not provided before your attempt.

1. Distinguish copying, moving, archiving, compression and encryption using one example each.
2. What does `Path('a.txt')` prove about the filesystem?
3. Explain why two paths can refer to one underlying file.
4. What is the difference between `copyfile`, `copy`, and `copy2`? Name metadata that may not survive.
5. Trace `copyfileobj` when the source cursor begins halfway through a six-byte file. Is its buffer size a total budget?
6. Explain the difference between moving into an existing directory and moving to a new file path.
7. Why might a cross-filesystem move require additional disk and time?
8. Can `copy2` or `move` guarantee a transaction or durable persistence? Explain.
9. Why does `copytree`'s default link behavior require care? Why is `ignore_patterns` not a complete privacy policy?
10. Why must `rmtree` be scoped to a known owned tree? What does its platform-specific symlink resistance not establish?
11. Why is `disk_usage().free` a snapshot rather than a reservation?
12. Compare `TemporaryDirectory`, `TemporaryFile`, `NamedTemporaryFile`, and `SpooledTemporaryFile`.
13. Explain why a proposed filename from `mktemp` is not safe creation.
14. What is the ownership difference between `mkstemp` and a context-managed temporary file?
15. Trace nested context exits after a `ValueError` occurs while writing a scratch file. What external failures are not covered?
16. Explain why a spool threshold does not cap total bytes.
17. Compare ZIP per-member compression with a gzip-compressed TAR stream.
18. Given logical 600 bytes and compressed payload 150 bytes, calculate the expansion ratio and reduction percentage; explain why neither is complete archive size.
19. Why use explicit `arcname` and place the archive outside the source tree?
20. What is the difference between inspecting member metadata, reading member data and extracting it?
21. Why is checking CRC or equal sizes insufficient to verify intended content?
22. Explain why a dict built directly from member names can conceal duplicates.
23. What is the 3.13/3.14 TAR filter default distinction? Why is an explicit `data` filter still insufficient for hostile files?
24. Why can a symbolic link undermine a textual containment check? Why must a filename policy consider case collisions and alternate separators?
25. Distinguish member count, archive bytes, logical bytes and CPU time as resource dimensions. Why is a size check after opening an archive not a complete parsing limit?
26. Trace the guided lab when two members each have 1,024 bytes. Which check rejects the input and why?
27. Design an independent test that catches same-size wrong content, without constructing any unsafe archive.
28. Given a malformed fixture, identify the exception boundary that prevents success JSON. Explain why swallowing errors as empty output is wrong.
29. Explain what `roundtrip` promises about workspace cleanup under ordinary exceptions and what `run_workspace` leaves to its caller.
30. Implement and defend Exercise 4 without AI. Explain why fixed output names and a fresh private directory are necessary assumptions rather than a universal security guarantee.

## 17. Mastery gate, evidence and handoff

Record study date, version, environment, scripts executed, actual outputs, expected outputs, failure observations, debugging corrections and test results. Distinguish proposed results, observed local results and conclusions. Do not paste the lesson's expected output as your own execution evidence. A practical pass requires every guided test and all independent exercise tests to pass, both normal and optimized modes for validation, all eight mini-project scenario runs to match their contracts, successful controlled cleanup, and a coherent independent explanation of security boundaries. A suggested knowledge threshold is at least 24 of 30 questions answered correctly, with mandatory correctness on overwrite prevention, temporary ownership, exact content verification, duplicate handling, extraction trust and resource limitations. These are proposed local learning checks, not evidence of an institutional approval or a universal industry standard.

If you miss a safety-critical question, repeat the relevant demonstration and explain the failure before advancing. If you pass the code but cannot explain why archive metadata is untrusted, revisit §§7–10. If tests cannot detect a skipped content check, strengthen tests with a same-length substitution. If cleanup cannot be confirmed, investigate only the known owned resources and do not claim mastery. If the Python build or filesystem prevents a demonstration, record the blocked competency, study the contract and revisit in a supported environment. Do not substitute simulated results for execution.

**Completion checklist:** demonstrate copy/move and byte comparison; verify temporary cleanup on normal and exception exit; create and inspect ZIP and TAR; restore trusted known data with explicit policy; explain why archive compression is separate from packaging; defend the limits and portability caveats; complete the independent tasks and evidence log; explain every important design choice without AI. The next scheduled file is `10-subprocess-and-running-external-commands-safely.md` in the same SC03 directory. Do not advance until this lesson's competencies are independently verified and the applicable curriculum approval requirements are satisfied.
