# Safe File Writes

**Discipline:** 02-Python Programming & DSA  
**Stage:** 01-Programming & Computational Thinking  
**Category:** C05-Software Quality, Security and Production Engineering  
**Module:** 18-Production-Habits-for-Python-Programs  
**Subcategory:** SC03-Idempotency-Safe-Writes-Retries-and-Recovery  
**Lesson:** 18.05 — scheduled file 07/18; category position 41/69 in the supplied generation schedule.  
**Baseline:** Python 3.13, standard library, pytest; private local temporary directories.  
**Level:** Foundation to intermediate, including production-oriented engineering reasoning.

---

## 1. Purpose and learning outcomes

Imagine a batch job that calculates an inventory summary every night. Yesterday's report is correct and is being consumed by another process. Today's calculation also produces the correct result, but the computer runs out of disk space while the new JSON report is being written. If the job has opened yesterday's report in write mode, the old report may already have been destroyed. Neither the correct calculation nor the idempotent database transaction from Lesson 18.04 prevents this failure. You need a safe *publication* boundary in addition to a correct computation.

This lesson teaches how to prepare replacement content without damaging existing content, publish it using a filesystem operation, and reason about the result when a failure occurs. The goal is not simply to call `os.replace()`; it is to know which guarantees that call provides, which guarantees require additional steps and which cannot be provided by this technique alone.

By the end, you should independently be able to:

- Explain truncation, partial writes, buffering, file descriptors, filesystem boundaries, atomic visibility and durability.
- Choose between direct creation, exclusive creation, append, replacement, a database transaction and versioned storage.
- Construct a securely created temporary file in the intended destination directory and manage its entire lifecycle.
- Flush Python buffers, synchronize file data, close the file, replace the destination and, when appropriate and supported, synchronize the parent directory.
- Define a failure contract distinguishing pre-replacement failure, uncertain replacement and confirmed replacement with unconfirmed durability.
- Verify exact old and new bytes, normal and failure paths, permissions, cleanup, repeated publication and residual concurrency risks.
- Restore a known-good synthetic report or regenerate a derived report without repeating a committed business effect.
- Explain why no small local writer is a universal crash-safe, multiwriter or distributed transaction system.

**Ownership:** This file deals with one derived file on a trusted local filesystem. It builds on SC01 validated startup, SC02 operational evidence and Lesson 18.04 durable job identity. Detailed retry policy belongs to 18.09, broader shutdown/recovery to 18.11, profiling to 18.06, concurrency to M19. Network filesystems, object storage protocols, distributed transactions and production storage infrastructure are later disciplines. The example is an educational component, not a validated enterprise storage service.

## 2. Prerequisites and learning approach

| Earlier knowledge | Why needed | Readiness check |
|---|---|---|
| Computer Fundamentals: processes, filesystems, storage and OS caches | Distinguish a process buffer from kernel and device state | Explain why RAM differs from persistent storage. |
| M06 exceptions and context managers | Handle failures and close resources | Explain `with` when an exception leaves the block. |
| M07 file modes, pathlib, encodings, JSON | Identify destructive opens and byte representation | Write and read a small UTF-8 JSON file in a temporary directory. |
| M09 tests and isolated fixtures | Establish old/new oracles and inject failures | Use `tmp_path` and `pytest.raises`. |
| M14 tempfile, os, SQLite | Temporary ownership and transaction comparison | Explain what commit/rollback mean for a database. |
| M16 separation of side effects | Separate rendering and publication | Design a pure function returning bytes. |
| M17.03 safe file handling, M17.11 secret protection | Restrict destinations and diagnostics | Explain why checking a path does not prevent a later path swap. |
| 18.01/03/12 configuration and startup | Validate before side effects | Distinguish invalid input from an I/O failure. |
| 18.02/10 logging and metrics | Record useful operational outcomes | Explain why a raw exception or full report should not be logged. |
| 18.04 idempotency | Regenerate reports from committed data | Explain why replaying a report is not replaying a receipt. |

Study in order: predict the destructive example → trace the I/O mechanism → implement the staged writer → run exact-content tests → inject failures at named boundaries → complete independent exercises → integrate a mini-project → defend limitations. Suggested workload: 4–6 hours including practice (adjust according to prerequisite gaps). If you cannot explain binary vs text modes, revisit M07 and M15 first. If you cannot write a test that genuinely fails for a wrong outcome, revisit M09. Do not treat reading or copying the examples as mastery.

**Safety contract for every activity:** Work in a new disposable local workspace, with generated synthetic data only. No personal documents, live databases, real credentials, mounted production drives, actual disk-filling, power cuts or permission changes outside the fixture. Do not run as administrator to make a test pass. All data-writing demonstrations use `TemporaryDirectory` or pytest `tmp_path`; do not repoint them to real files. Use a private directory not writable by other users/processes, and no untrusted path components. Stop if those assumptions cannot be established. Use approved isolated Python environments and record actual versions. No network is needed for the examples after pytest is available.

## 3. Why ordinary writes fail

### 3.1 Names, files and handles

A path is a name used to locate an object in the filesystem. Opening a file obtains a handle to that object; Python wraps the operating-system handle with a file object. On Unix-like systems a file descriptor is a small integer identifying an entry in a process's open-file table. An inode is a filesystem object containing metadata and references to file data (details vary by filesystem). Directory entries map names to file objects. These distinctions matter: changing a name does not necessarily change what an already open handle references.

A file is bytes. A JSON document is a convention for interpreting bytes. The operating system does not know that your opening brace needs a closing brace. It does not automatically validate a CSV header, verify a model checksum or keep a report's row count consistent with a database.

| Mode | Existing target | Typical appropriate use | Important risk |
|---|---|---|---|
| `r` / `rb` | Read, no creation | Inspect an existing report | Read may fail or see inconsistent data if another process writes in place. |
| `w` / `wb` | Truncate on successful open | New disposable output | Previous bytes can be lost before the first write. |
| `x` / `xb` | Fail if name exists | Exclusive new-file creation | A crash can still leave an incomplete newly created file. |
| `a` / `ab` | Append | Suitable append-style logs | Duplicate or incomplete records, ordering/interleaving limitations; not a transaction. |
| `r+` / `r+b` | Modify existing file | Deliberate random-access format | Mixed old/new bytes, truncation policy, reader inconsistency. |

`Path.write_text()` and `Path.write_bytes()` are convenient for disposable fixtures. They do not turn an ordinary overwrite into a safe replacement. `with` closes the handle; it cannot reconstruct overwritten content. Never assume an exception from the write means the destination remained untouched.

### 3.2 Step-by-step destructive failure

Suppose the old document is 48 bytes and the writer wants to produce a 50-byte replacement (illustrative sizes). The sequence is:

```text
Before open:         [valid old document, 48 bytes]
open("wb"):          [empty file]
write first chunk:   [new prefix, e.g. 12 bytes]
write raises:        [new prefix, or other incomplete content]
close/cleanup:       [still incomplete, not automatically restored]
```

The demonstration in Section 7 reproduces this using a disposable file. It deliberately raises an exception after writing a prefix; context-manager exit closes the stream, so the incomplete prefix is observable. The chosen simulation is deterministic; an actual I/O failure may leave a different prefix or report an error later. The lesson is about the absence of rollback, not a prediction of exact real-world disk failure bytes.

A **partial write** may mean an API accepts fewer bytes than requested, an exception occurs after some data was accepted, or a program dies before all intended content reaches storage. Raw writes can report short counts; buffered writes may report acceptance before the OS or device completes I/O. A correct byte count from `write()` is not proof that the bytes survived a crash. Encoding failures, serialization errors and application exceptions can also produce an incomplete document even when the disk itself works perfectly.

### 3.3 Failure taxonomy

| Failure condition | Possible result of direct overwrite | Safer design response |
|---|---|---|
| Invalid report schema | Old report may be destroyed before error discovered | Render and validate first. |
| Encoding failure | Prefix or empty file | Encode before opening a destination. |
| Disk full / quota | Incomplete content or delayed error | Stage separately; test with a simulated `ENOSPC`, never fill a disk. |
| Permission denied | Failure during open, write, replacement or cleanup | Record phase and safe diagnostics; fix ownership/configuration. |
| Another reader opens during write | Empty or partially updated document | Publish a completed object under the final name. |
| Process interruption | Partial file, orphan resources | Context management plus explicit recovery policy; do not rely solely on cleanup. |
| OS/power/device failure | Lost cached writes or metadata | Consider synchronization, storage guarantees and tested restore procedures. |
| Concurrent writer | Mixed content or overwritten update | Serialize read–modify–write, or use a suitable transaction/version protocol. |

A correct business calculation is necessary but not sufficient. The system also needs a correct representation, a safe publication mechanism and a defined failure/recovery contract.

## 4. Internal mechanism: buffering, synchronization and replacement

### 4.1 Follow the bytes

```text
Python object (dictionary)
    | serialize + UTF-8 encode
    v
bytes object
    | stream.write(bytes)
    v
Python I/O buffer (may defer writes)
    | flush()
    v
Operating-system file interface / kernel page cache
    | fsync(file descriptor)
    v
Filesystem and storage stack complete requested synchronization
    | close handle; replace destination name
    v
Directory entry now refers to replacement object (on successful atomic replace)
    | fsync(parent directory), if supported and required
    v
Directory metadata synchronization requested/completed
```

This is a conceptual model, not a complete diagram of every filesystem or storage controller. Different operating systems and devices implement caching differently. A write can go through several layers and return at different points. Distinguish visibility to other processes from persistence after a crash.

- `write(data)` sends data to a stream. For the blocking buffered binary file used here, check that the returned number equals the payload length; exceptions also matter.
- `flush()` drains Python-level pending writes toward the OS. It can raise an error; it does not itself establish that the device has persisted the data.
- `fileno()` gets the operating-system descriptor used by the real file stream. In-memory streams such as `BytesIO` generally do not provide a usable real descriptor.
- `os.fsync(fd)` requests file synchronization. Call it after flushing the Python buffer. It can be expensive, can fail, and its guarantees depend on the actual OS, filesystem and storage device.
- `close()` releases the handle and may flush pending writes. It does not imply a full crash-durability guarantee. Do not ignore a close failure before publication.
- `os.replace(src, dst)` changes the destination name to refer to the completed source. It is an overwrite operation, not a no-clobber operation. Successful replacement is atomic under the POSIX requirement; platform and filesystem conditions must be verified.
- Synchronizing a directory after the replacement addresses persistence of the name change on systems/filesystems that support directory synchronization. File synchronization alone does not necessarily persist that directory entry.

Do not reverse the order of flush and file sync: bytes still in Python's buffer may not be covered by the sync. Do not sync a file by its name *after* another writer could replace it and assume you synchronized the intended version. Sync the staging descriptor that actually owns the intended bytes. Directory synchronization may need additional steps for newly created directories or more complex storage layouts; this lab assumes an already existing stable parent.

### 4.2 Atomicity versus durability, consistency and isolation

| Property | Meaning here | Does successful `os.replace` alone establish it? |
|---|---|---|
| Atomic visibility | One target name switches from old object to new object without exposing a half-staged replacement under that name | Yes on supported atomic rename semantics, subject to the single-target assumptions. |
| Durability | Completed state survives a specified failure model | No; data and metadata synchronization and storage guarantees matter. |
| Semantic consistency | The new document satisfies its business schema/invariants | No; validate content. |
| Multi-file transaction | A set of files becomes visible all together or not at all | No; separate replacements are separate operations. |
| Writer isolation | Concurrent updates cannot overwrite each other's logical changes | No; additional coordination needed. |
| Idempotent business effect | Replaying the same job does not duplicate committed effects | No; use the state/identity design of Lesson 18.04. |

For an already existing regular destination in the private local POSIX setting, a new path lookup around a successful replacement sees the old or the new object, not an intermediate prefix written to the staging file. An existing reader that opened the old file can continue reading that old object; a subsequent open can see the new one. That is desirable snapshot-like behavior for a single open, not snapshot isolation across multiple opens or multiple files. If the target was absent, observers before publication can legitimately see no file. If another program modifies either object in place or deletes the target, these guarantees no longer describe the whole system.

For two files A and B, replacing A and then B permits a reader (or a crash) between the two replacements: `(A_new, B_old)`. Neither individual replacement is broken. The application protocol is incomplete. Use a database transaction when it is suitable, or a carefully specified versioned artifact/pointer scheme with coordinated reader rules, recovery, and retention. Do not hand-roll a distributed transaction in this module.

### 4.3 Timeline and commit point

```text
Target report.json                Temporary .report-<random>.tmp
OLD                               absent
OLD                               created (empty)
OLD                               prefix written
OLD                               complete bytes, flushed
OLD                               file synchronized, handle closed
OLD -- os.replace succeeds --> NEW     temporary name consumed
NEW                               directory sync attempted (optional)
```

In this algorithm the *publication point* is successful replacement, not the moment bytes are written to the staging file. The optional durability-related step follows publication. An error after publication cannot be treated as proof that the old report is still present. An operator who sees only a generic "job failed" may otherwise restore the wrong data or duplicate a business operation.

## 5. Design choices: filesystem boundaries, metadata and trust

### 5.1 Secure temporary-file creation

Use `tempfile.NamedTemporaryFile(mode="wb", dir=root, prefix=".report-", suffix=".tmp", delete=False)` for a named staging file. The random name and exclusive creation provided by the library avoid a predictable-name collision. Setting `dir` explicitly locates the temporary file in the destination directory; by default it might be created on a different filesystem. `delete=False` is deliberate: the file must still have a name after closing so it can be replaced. You now own cleanup. `delete_on_close` (added in Python 3.12) does not override `delete=False`.

An alternative is `tempfile.mkstemp`, which returns a descriptor and a path and requires manual ownership of both (e.g. wrap with `os.fdopen` and ensure close on error). `TemporaryFile` may not have a usable visible name; it is not always suitable for a named replacement. A manually constructed name such as `report.json.tmp` is not safe against concurrent creation or pre-existing links. Checking that a file does not exist and then opening it is not equivalent to exclusive creation.

Choose the destination directory rather than an arbitrary system temp directory. On a local POSIX filesystem a rename across mounts can fail with `EXDEV` even when paths look similar. A fallback that copies and deletes is a different operation; it may expose partial data. `shutil.move` is useful for file moves but is not a universal atomic publication primitive. Do not implement a silent copy fallback on replacement failure. Same directory avoids the ordinary cross-filesystem staging problem in our stable local-directory contract; it does not guarantee arbitrary filesystems support the required semantics.

### 5.2 Permissions and metadata

When replacing an existing file, the replacement is the staged object, not the old object with magically updated contents. Do not assume old mode bits, ownership, ACLs (access-control lists), extended attributes, labels, timestamps, hard-link relationships or alternate data streams are retained. On POSIX, a securely created temporary file normally has restrictive owner access (possibly narrowed by the process umask). The example deliberately retains this staging policy; a previous public-readable report may therefore become unreadable to an intended service account. This is safer than silently making a sensitive file public, but it may violate an application's access contract. Plan intended ownership and permissions, test them with the actual deployment identity, and apply appropriate platform-specific metadata before publication and synchronization. Windows access control differs; POSIX mode bits are not a full Windows ACL policy. Copying metadata with `shutil.copy2` cannot preserve all metadata on every platform.

A directory's permissions influence who can create, rename or delete entries; file write permission alone is not a complete prediction of replacement rights. A read-only mount, ACL, immutable file flag, security policy or open handle can change the result. Windows open/share/delete access rules may prevent replacement when handles remain open; closing our own staging handle avoids one common conflict, but cannot control other programs. Network filesystem behavior, caching, failure reporting and synchronization must be validated separately; even an error from a remote rename may leave an uncertain outcome. On Linux, directory `fsync` requires opening a suitable directory descriptor, and support varies across filesystems. On macOS and Windows do not assume Linux crash-durability behavior; use applicable platform documentation and actual verification before promising durability.

### 5.3 Trust boundary and threat model

```text
Trusted startup config --> private, stable report directory
Validated business summary --> pure renderer --> bounded bytes
                                  |
                                  v
                          staging writer --> fixed report.json
```

| Asset/risk | Control in this lab | Residual risk |
|---|---|---|
| Existing report lost through accidental overwrite | Only explicit publication of complete bytes; pre-replace failures isolated | Successful replacement intentionally discards the previous name's reference. |
| Unexpected destination / path traversal | Fixed filename, caller-supplied trusted absolute directory, reject non-regular existing entry | No authorization, sandbox or race-resistant resolution is implemented. |
| Temporary-name collision | Library-created random exclusive name | Hostile directory owner could still manipulate names. |
| Credential or personal-data exposure | Synthetic data, fixed error fields, restrictive staging | Raw exception causes, backups, debugging and crash dumps can disclose data. |
| Storage exhaustion | Maximum payload 65,536 bytes, bounded fixtures, no automatic retry | Other processes, quota, metadata and repeated orphan accumulation can exhaust storage. |
| Stale/duplicate update | Single modifying writer assumption, regenerate from committed source | No locking or compare-and-swap; stale writers can win. |

`lstat()` inspects an entry without following its final symlink; the code rejects a symlink or nonregular destination when inspected. This does **not** protect against concurrent path changes (time-of-check/time-of-use), symlinks in parent paths, mount changes or hostile writers. Our root is created by the lab and already known to the caller, not a user-selected filename. Do not expose the root directly to untrusted web requests or AI-generated tool arguments. An attacker-controlled directory needs stronger OS-level controls, e.g. constrained descriptor-relative operations, no-follow semantics where appropriate, reviewed filesystem access policies and least-privilege execution. Those are not implemented here. Do not experiment against shared or sensitive files.

### 5.4 Select the appropriate mechanism

| Requirement | Candidate mechanism | Caveat |
|---|---|---|
| Disposable fixture | Direct write | Destructive failure acceptable in the fixture only. |
| Never overwrite an existing name | Exclusive creation or versioned immutable name | Exclusive creation alone doesn't hide an incomplete new file. |
| Publish one complete derived snapshot | Staging + replacement | Need explicit overwrite authority and single-writer policy. |
| Multiple related business records | Database transaction | Respect transaction boundaries and deployment/storage guarantees. |
| Multiwriter read–modify–write | Lock or transactional/versioned update protocol | Must coordinate all writers, validate stale versions, handle failure. |
| Retain prior generations | Validated backups or versioned objects | Retention, access and restore verification are separate. |

Do not use `if not path.exists(): os.replace(...)` as a no-overwrite guarantee. That is a check-then-act race. A no-clobber publication primitive must be designed and verified for its target platform; this lesson intentionally uses overwrite semantics.

## 6. Requirements and design of the guided report publisher

### 6.1 Scenario and contracts

The batch job from Lesson 18.04 has already committed receipts. A reporting component receives an independently calculated summary, e.g. one receipt with quantity seven, and later two receipts with total quantity ten. It publishes a derived JSON snapshot. No database is modified here. A report failure is a publication failure, not proof that a receipt transaction was rolled back. Recompute from authoritative data instead of adding quantities a second time.

The pure renderer accepts two exact integers (not `bool` or floats). Each must be between 0 and 10,000 inclusive, and the total quantity must be at most 100 times the number of receipts. The prior lesson used a maximum individual quantity of 100; here the total cap of 10,000 is an additional lab policy. Zero receipts implies zero quantity. The JSON schema has `schema_version`, `receipts`, `quantity`; keys are sorted, separators compact, UTF-8, final LF. Independent oracle:

```text
{"quantity":7,"receipts":1,"schema_version":1}\n
{"quantity":10,"receipts":2,"schema_version":1}\n
```

Here `\n` denotes one actual newline byte. This fixed-schema rendering is deterministic; it is not a universal canonical JSON specification. Stable bytes help compare reports, but publication may still change metadata and trigger watchers. It is idempotent only with respect to intended file content, not every observable side effect.

`publish_report(root: Path, payload: bytes, *, sync_directory: bool = False) -> None` receives already validated bytes of length 1..65,536, an absolute `Path` to an existing private stable directory, and an explicit Boolean sync policy. It intentionally does not parse JSON or accept an arbitrary filename. Caller uses the renderer for this report schema; direct passing of bytes is a lower-level boundary (the max-size test uses non-JSON bytes). A production API may hide that lower-level writer behind a typed reporting service to prevent misuse. One writer owns the target, and no other process modifies staged/target content or directory entries. The caller explicitly authorizes replacement of `report.json` only. No directory creation, automatic backup, automatic retry, logging of payload or network activity occurs.

Return `None` means that replacement returned successfully and all requested steps completed. The default requests file synchronization but not parent-directory synchronization. On supported POSIX-like systems an opt-in directory sync is available; this is still not a guarantee against every crash/hardware failure. Unsupported flag/platform combinations are rejected before creation; actual filesystem support can fail after replacement. `ValueError` means invalid contract input (or unsupported option); OS errors during the procedure are wrapped in `PublishError`, which carries a fixed phase and an outcome. Unexpected programming errors and `KeyboardInterrupt` are propagated rather than converted into apparent success.

### 6.2 Failure-state model and operational interpretation

| Phase when I/O error reported | `outcome` | What caller should conclude |
|---|---|---|
| inspect, create, write, flush, file_sync, close | `not_replaced` | No replacement attempted by this call. Under the lab assumptions the old name/content is unaffected (or still absent). |
| replace | `replace_unknown` | Replacement call did not return normally. Reconcile actual state; an injected failure can occur before or after effect. |
| directory_sync | `replaced` | Replacement returned; new bytes are published under this contract, requested directory sync/close did not complete normally. Durability not confirmed. |

For the last case, do not delete the new report to "undo" the error. It may already have been read. For the uncertain case, compare exact bytes or a trusted digest plus schema/version to determine which version is visible. A match verifies observed content, not proof of durability. For cleanup failure, inspect the private staging directory after stopping the owned writer; cleanup may need separate remediation. Use safe phase codes in logs and retain raw causes only in appropriately restricted diagnostic contexts; formatting a chained traceback can still expose sensitive path details.

### 6.3 Resource budget and cost

With old size O and new size N, at least O + N logical content bytes may coexist before replacement; filesystem block allocation, metadata, copies/snapshots, retained readers and backups add overhead. For example 40 KiB old plus 60 KiB staging is 100 KiB (= 102,400 bytes) of logical data, not a guaranteed allocation or a free-space threshold. With maximum N = 65,536 bytes, our staging workload is bounded per call, but multiple orphan files or concurrent writers can increase storage consumption. Report serialization allocates bytes in memory; this tiny schema is constant-size relative to a large input batch. For arbitrary N-byte payload, reading/constructing/writing N bytes is O(N) in data volume, writer uses O(1) additional Python state apart from stream buffers and supplied payload. OS buffers/cache consumption and sync latency depend on the system. Staging can stream larger reports in bounded chunks, with validation and limits before publication; that is an independent exercise, not an excuse to allow unlimited data.

`fsync` may incur storage latency even for a small file. Do not remove it to improve speed without identifying the durability contract, measuring representative workloads and verifying correctness. Do not estimate latency as a universal number. File 06 and M21 own measurement and profiling.

## 7. Guided coding demonstration — publish one complete report

**Goal:** Observe destructive write failure, implement a reusable staged publication function and verify the complete file lifecycle. **Difficulty:** intermediate. **Requirements:** Python 3.13, pytest already approved and available, no other dependencies, a private disposable working directory. Use the following learner-created scripts in that workspace only; they are not additions to the curriculum tree.

```text
safe-write-lab/       (create in a new disposable workspace)
├── safe_report.py
├── demonstrate.py
└── test_safe_report.py
```

Check `python --version` and `python -m pytest --version` using the intended interpreter. If pytest is missing, follow the approved M08 environment/locked dependency installation process, not an unreviewed package install. The tests perform local file operations inside pytest-owned temporary paths; the demo owns and deletes its own temporary directory. No actual full disk, privileged permission changes or system termination are required. The subprocess tests exercise only an owned child process with a 10-second timeout.

### 7.1 Implement the complete writer (`safe_report.py`)


```python
"""Publish one derived report in a trusted, private local directory."""
import errno
import json
import os
import stat
import tempfile
from pathlib import Path
from typing import BinaryIO

REPORT_NAME = "report.json"
TEMP_PREFIX = ".report-"
MAX_BYTES = 65_536
MAX_COUNT = 10_000


class PublishError(RuntimeError):
    """Fixed diagnostic fields; the original cause is for restricted debugging."""

    def __init__(self, stage: str, outcome: str, cleanup_failed: bool):
        self.stage = stage
        self.outcome = outcome
        self.cleanup_failed = cleanup_failed
        super().__init__(f"publication_failed stage={stage} outcome={outcome} "
                         f"cleanup_failed={str(cleanup_failed).lower()}")


def render_report(*, receipts: int, quantity: int) -> bytes:
    for name, value in (("receipts", receipts), ("quantity", quantity)):
        if type(value) is not int or not 0 <= value <= MAX_COUNT:
            raise ValueError(f"invalid {name}")
    if quantity > 100 * receipts:
        raise ValueError("quantity exceeds receipt capacity")
    record = {"schema_version": 1, "receipts": receipts, "quantity": quantity}
    return (json.dumps(record, sort_keys=True, separators=(",", ":")) + "\n").encode("utf-8")


def _write_payload(stream: BinaryIO, payload: bytes) -> None:
    written = stream.write(payload)
    if written != len(payload):
        raise OSError(errno.EIO, "incomplete write")


def _sync_directory(root: Path) -> None:
    # Called only on supported POSIX-like platforms; FS support may still vary.
    fd = os.open(root, os.O_RDONLY | os.O_DIRECTORY)
    try:
        os.fsync(fd)
    finally:
        os.close(fd)


def publish_report(root: Path, payload: bytes, *, sync_directory: bool = False) -> None:
    """Replace report.json with complete bytes; root must be private and stable.

    No concurrent modifying writers, hostile directory entries or remote FS
    are supported by this contract. Payload must already be semantically valid.
    """
    if not isinstance(root, Path) or not root.is_absolute():
        raise ValueError("root must be an absolute Path")
    if type(payload) is not bytes or not 1 <= len(payload) <= MAX_BYTES:
        raise ValueError("payload must be nonempty bounded bytes")
    if type(sync_directory) is not bool:
        raise ValueError("sync_directory must be bool")
    if sync_directory and (os.name != "posix" or not hasattr(os, "O_DIRECTORY")):
        raise ValueError("directory synchronization unavailable")

    dest = root / REPORT_NAME
    temp: Path | None = None
    stage = "inspect"
    outcome = "not_replaced"
    try:
        if not stat.S_ISDIR(root.stat().st_mode):
            raise ValueError("root must be a directory")
        try:
            mode = dest.lstat().st_mode
        except FileNotFoundError:
            pass
        else:
            if not stat.S_ISREG(mode):
                raise ValueError("destination must be a regular file or absent")

        stage = "create"
        with tempfile.NamedTemporaryFile(
            mode="wb", dir=root, prefix=TEMP_PREFIX, suffix=".tmp", delete=False
        ) as stream:
            temp = Path(stream.name)
            stage = "write"
            _write_payload(stream, payload)
            stage = "flush"
            stream.flush()
            stage = "file_sync"
            os.fsync(stream.fileno())
            stage = "close"
        # Close before replacing (important for portability).
        stage = "replace"
        outcome = "replace_unknown"
        os.replace(temp, dest)
        outcome = "replaced"
        temp = None  # the temporary name no longer belongs to us
        if sync_directory:
            stage = "directory_sync"
            _sync_directory(root)
    except BaseException as exc:
        # Cleanup also on ordinary Python interruption; do not swallow it.
        cleanup_failed = False
        if temp is not None:
            try:
                temp.unlink(missing_ok=True)
            except OSError:
                cleanup_failed = True
                exc.add_note("staging cleanup failed; inspect private directory")
        if isinstance(exc, OSError):
            raise PublishError(stage, outcome, cleanup_failed) from exc
        raise
```

### 7.2 Walk through the implementation

1. `render_report` is pure. It receives values, checks exact types, range and cross-field rule, serializes into a stable byte sequence, and returns bytes. It opens no file. Do not use `assert` for runtime input checks because optimized Python can remove assertions.
2. `publish_report` performs argument validation before creating any staging resource. `root.stat()` checks that the trusted root is a directory. The existing destination must be a regular file or absent. This is a defensive type check, not a security boundary against concurrent path modifications. Missing root is an operational inspection error; the program does not guess or create it.
3. `stage` is updated immediately before each potentially failing operation. This yields useful operational context. `outcome` begins as `not_replaced`. `temp` is `None` until a staging name is acquired.
4. `NamedTemporaryFile` creates an exclusive named file with restrictive creation permissions. We request binary mode (`wb`) so lengths are byte counts and the writer does not translate line endings. The random staging name is never generated by concatenating untrusted strings.
5. `_write_payload` checks the returned count. The stream is buffered; flush and file sync can still fail after it accepts the bytes. Then exiting the context closes the stream. If close reports an error, the replace call has not occurred.
6. Only after the handle closes do we attempt `os.replace(temp, dest)`. We mark the outcome as uncertain immediately before the call. On normal return, the new file is published and the staging name no longer belongs to us. Clear `temp` so later cleanup does not remove another object that might have that name.
7. Optional directory sync opens a directory descriptor, calls `fsync`, and closes it in `finally`. It occurs after publication. `os.O_DIRECTORY` checks for a directory on platforms supporting it. The flag is screened at startup, but the actual filesystem can still reject the operation. A sync error or descriptor close error yields a post-publication error; it is not automatically rolled back.
8. The exception handler catches `BaseException` solely to perform cleanup and then re-raise or wrap the original `OSError`. It does not suppress ordinary Python interrupts. `missing_ok=True` tolerates a staging name already consumed; an `OSError` deleting it is recorded. The original exception remains chained for restricted debugging; the safe message omits its text. If closing itself fails during unwinding, Python may report the closing error with earlier error in context. An abrupt exit, another interruption during cleanup, or an allocation failure before staging ownership is recorded can defeat cleanup; don't promise that every possible exception leaves zero orphans.

The design keeps rendering separate from filesystem effects and keeps operational error classification separate from business logic. `_write_payload` is a small test seam; it is not mocked in ordinary success tests. The writer uses one transaction-like publication boundary, not a database transaction.

### 7.3 Execute a bounded unsafe/safe comparison (`demonstrate.py`)

```python
import sys
from pathlib import Path
from tempfile import TemporaryDirectory

from safe_report import PublishError, publish_report, render_report


def main() -> None:
    with TemporaryDirectory(prefix="safe-write-demo-") as directory:
        root = Path(directory).resolve()
        dest = root / "report.json"
        old = render_report(receipts=1, quantity=7)
        new = render_report(receipts=2, quantity=10)
        # Unsafe example: the exception is a local, controlled simulation.
        dest.write_bytes(old)
        try:
            with dest.open("wb") as stream:
                stream.write(b'{"quantity":')
                raise OSError("simulated failure")
        except OSError:
            print("unsafe bytes:", dest.read_bytes())
        # Restore the fixture and publish complete replacement bytes.
        dest.write_bytes(old)
        try:
            publish_report(root, new)
        except PublishError as error:
            print(str(error), file=sys.stderr)  # no path, payload or raw underlying exception
            raise SystemExit(1) from None
        print("published:", dest.read_text(encoding="utf-8").strip())
        publish_report(root, new)
        print("repeated bytes equal:", dest.read_bytes() == new)
        print("staging files:", len(list(root.glob(".report-*.tmp"))))


if __name__ == "__main__":
    main()
```

Run from the disposable workspace:

```shell
python demonstrate.py
```

Expected output (deterministic fixture):

```text
unsafe bytes: b'{"quantity":'
published: {"quantity":10,"receipts":2,"schema_version":1}
repeated bytes equal: True
staging files: 0
```

Before executing, write down why the unsafe branch loses the previous report even though the context manager closes correctly. Predict the file bytes after the exception. Next, identify the exact line in `publish_report` at which the final name becomes visible. Explain why repeating the new bytes gives the same content but might change metadata. The printed values are synthetic; do not copy this print-everything behavior to applications containing sensitive data. The demo exits 1 with a fixed safe stderr diagnostic on an expected publication I/O failure in its first safe publication; it is a local demonstration, not a full production CLI with a structured error boundary.

## 8. Automated tests and independent verification

A successful call without an exception is not a sufficient oracle. Establish expected bytes independently of the production renderer. Test the real local filesystem on success and inspect destination content and staging names on failures. A test double should introduce a fault at a selected boundary; do not mock all filesystem behavior and infer that actual replacement works. Use the same real fixture for failure injection wherever possible. Test error fields and side effects, not just exception existence.

| ID | Scenario | Required observable result |
|---|---|---|
| W01 | Valid rendering and boundaries | Exact expected bytes; independent decoded values. |
| W02 | Invalid report or payload | Explicit rejection; previous content untouched. |
| W03 | Missing target, successful replacement, repeated same content | Exact complete new bytes and no staging entries. |
| W04 | Staging creation, short/partial write, flush, sync, close fail | No replacement attempted; old bytes retained; cleanup attempted. |
| W05 | Replace failure before effect or simulated error after effect | Uncertain status; old/new bytes respectively in the controlled scenarios. |
| W06 | Directory sync fails after publication | New bytes remain and outcome is `replaced`. |
| W07 | Cleanup refused | Preserve primary I/O cause and report orphan; explicitly clean after test restores permission behavior. |
| W08 | Interruption before replacement / abrupt child exit | Ordinary interruption propagates and cleans where possible; abrupt exit can leave an orphan. |
| W09 | Replace sequence | Staged file in destination directory; flushed, synced, closed; target unchanged until replace. |
| W10 | Existing reader and metadata | On POSIX, old handle retains old bytes and replacement has staging permissions. |
| W11 | Recovery and stale writers | Verified restoration/republication; demonstrated lost update without coordination. |
| W12 | Rejection under `python -O` | Runtime validation remains active. |

### 8.1 Complete pytest suite (`test_safe_report.py`)

```python
import errno
import io
import os
import stat
import subprocess
import sys
from contextlib import contextmanager
from pathlib import Path

import pytest

import safe_report as sr

OLD = b'{"quantity":7,"receipts":1,"schema_version":1}\n'
NEW = b'{"quantity":10,"receipts":2,"schema_version":1}\n'


@pytest.fixture
def old_report(tmp_path):
    dest = tmp_path / sr.REPORT_NAME
    dest.write_bytes(OLD)
    return dest


def staging(root):
    return list(root.glob(".report-*.tmp"))


def fail(*args, **kwargs):
    raise OSError(errno.EIO, "synthetic detail DO_NOT_LOG_123")


def test_render_exact_bytes():
    assert sr.render_report(receipts=2, quantity=10) == NEW


@pytest.mark.parametrize("receipts,quantity", [(0, 0), (1, 100), (10_000, 10_000)])
def test_render_boundaries(receipts, quantity):
    import json
    assert json.loads(sr.render_report(receipts=receipts, quantity=quantity)) == {
        "schema_version": 1, "receipts": receipts, "quantity": quantity
    }


@pytest.mark.parametrize("receipts,quantity", [(-1, 0), (1, -1), (10_001, 1),
                                              (1, 10_001), (True, 1), (1, False),
                                              (1.0, 1), ("1", 1), (0, 1), (1, 101)])
def test_render_invalid(receipts, quantity):
    with pytest.raises(ValueError):
        sr.render_report(receipts=receipts, quantity=quantity)


@pytest.mark.parametrize("payload", [b"", b"x" * 65_537, "text", bytearray(b"x"), None])
def test_bad_payload_preserves_old(old_report, payload):
    with pytest.raises(ValueError):
        sr.publish_report(old_report.parent, payload)
    assert old_report.read_bytes() == OLD
    assert staging(old_report.parent) == []


def test_payload_maximum(tmp_path):
    payload = b"x" * 65_536  # writer contract is bytes, not JSON schema
    sr.publish_report(tmp_path, payload)
    assert (tmp_path / "report.json").read_bytes() == payload
    assert staging(tmp_path) == []


def test_relative_root_rejected():
    with pytest.raises(ValueError):
        sr.publish_report(Path("relative"), NEW)


def test_sync_flag_is_boolean(old_report):
    with pytest.raises(ValueError):
        sr.publish_report(old_report.parent, NEW, sync_directory=1)
    assert old_report.read_bytes() == OLD


def test_missing_root(tmp_path):
    root = tmp_path / "missing"
    with pytest.raises(sr.PublishError) as info:
        sr.publish_report(root, NEW)
    assert info.value.stage == "inspect"
    assert info.value.outcome == "not_replaced"
    assert not root.exists()


def test_root_is_file(tmp_path):
    root = tmp_path / "file"
    root.write_bytes(OLD)
    with pytest.raises(ValueError):
        sr.publish_report(root, NEW)
    assert root.read_bytes() == OLD


def test_first_publication(tmp_path):
    sr.publish_report(tmp_path, NEW)
    assert (tmp_path / "report.json").read_bytes() == NEW
    assert staging(tmp_path) == []


def test_replace_and_repeat(old_report):
    for _ in range(2):
        sr.publish_report(old_report.parent, NEW)
        assert old_report.read_bytes() == NEW
        assert staging(old_report.parent) == []


def test_directory_destination_rejected(tmp_path):
    dest = tmp_path / "report.json"
    dest.mkdir()
    with pytest.raises(ValueError):
        sr.publish_report(tmp_path, NEW)
    assert dest.is_dir()
    assert staging(tmp_path) == []


def test_symlink_destination_rejected(tmp_path):
    other = tmp_path / "other"
    other.write_bytes(OLD)
    dest = tmp_path / "report.json"
    try:
        dest.symlink_to(other)
    except (OSError, NotImplementedError):
        pytest.skip("symlink creation unavailable in test environment")
    with pytest.raises(ValueError):
        sr.publish_report(tmp_path, NEW)
    assert dest.is_symlink()
    assert other.read_bytes() == OLD
    assert staging(tmp_path) == []


def test_creation_failure(old_report, monkeypatch):
    monkeypatch.setattr(sr.tempfile, "NamedTemporaryFile", fail)
    with pytest.raises(sr.PublishError) as info:
        sr.publish_report(old_report.parent, NEW)
    assert (info.value.stage, info.value.outcome) == ("create", "not_replaced")
    assert old_report.read_bytes() == OLD
    assert staging(old_report.parent) == []


def test_partial_write_failure(old_report, monkeypatch):
    def partial(stream, payload):
        stream.write(payload[:5])
        raise OSError(errno.ENOSPC, "synthetic full disk")
    monkeypatch.setattr(sr, "_write_payload", partial)
    with pytest.raises(sr.PublishError) as info:
        sr.publish_report(old_report.parent, NEW)
    assert info.value.stage == "write"
    assert info.value.outcome == "not_replaced"
    assert info.value.__cause__.errno == errno.ENOSPC
    assert old_report.read_bytes() == OLD
    assert staging(old_report.parent) == []


def test_short_write_detected():
    class ShortStream(io.BytesIO):
        def write(self, data):
            return super().write(data[:3])
    with pytest.raises(OSError):
        sr._write_payload(ShortStream(), NEW)


@pytest.mark.parametrize("stage", ["flush", "close"])
def test_stream_failure(old_report, monkeypatch, stage):
    real = sr.tempfile.NamedTemporaryFile

    @contextmanager
    def wrapper(**kwargs):
        with real(**kwargs) as stream:
            if stage == "flush":
                monkeypatch.setattr(stream, "flush", fail)
            yield stream
        if stage == "close":
            # The handle has closed; simulate an error reported at close.
            fail()
    monkeypatch.setattr(sr.tempfile, "NamedTemporaryFile", wrapper)
    with pytest.raises(sr.PublishError) as info:
        sr.publish_report(old_report.parent, NEW)
    assert info.value.stage == stage
    assert info.value.outcome == "not_replaced"
    assert old_report.read_bytes() == OLD
    assert staging(old_report.parent) == []


def test_file_sync_failure(old_report, monkeypatch):
    monkeypatch.setattr(sr.os, "fsync", fail)
    with pytest.raises(sr.PublishError) as info:
        sr.publish_report(old_report.parent, NEW)
    assert info.value.stage == "file_sync"
    assert info.value.outcome == "not_replaced"
    assert old_report.read_bytes() == OLD
    assert staging(old_report.parent) == []


def test_replace_failure(old_report, monkeypatch):
    monkeypatch.setattr(sr.os, "replace", fail)
    with pytest.raises(sr.PublishError) as info:
        sr.publish_report(old_report.parent, NEW)
    assert info.value.stage == "replace"
    assert info.value.outcome == "replace_unknown"
    assert not info.value.cleanup_failed
    assert "DO_NOT_LOG_123" not in str(info.value)
    assert isinstance(info.value.__cause__, OSError)
    assert old_report.read_bytes() == OLD
    assert staging(old_report.parent) == []


def test_replace_effect_then_error(old_report, monkeypatch):
    real = sr.os.replace
    def effect_then_error(source, dest):
        real(source, dest)
        fail()
    monkeypatch.setattr(sr.os, "replace", effect_then_error)
    with pytest.raises(sr.PublishError) as info:
        sr.publish_report(old_report.parent, NEW)
    assert info.value.outcome == "replace_unknown"
    assert old_report.read_bytes() == NEW
    assert staging(old_report.parent) == []


def test_first_publish_failure_leaves_no_dest(tmp_path, monkeypatch):
    monkeypatch.setattr(sr.os, "replace", fail)
    with pytest.raises(sr.PublishError):
        sr.publish_report(tmp_path, NEW)
    assert not (tmp_path / "report.json").exists()
    assert staging(tmp_path) == []


def test_cleanup_failure_reported(old_report, monkeypatch):
    real_unlink = Path.unlink
    def refuse_temp(self, *args, **kwargs):
        if self.name.startswith(sr.TEMP_PREFIX):
            raise PermissionError(errno.EACCES, "synthetic cleanup refusal")
        return real_unlink(self, *args, **kwargs)
    with monkeypatch.context() as m:
        m.setattr(sr.os, "replace", fail)
        m.setattr(Path, "unlink", refuse_temp)
        with pytest.raises(sr.PublishError) as info:
            sr.publish_report(old_report.parent, NEW)
        assert info.value.cleanup_failed
        assert info.value.stage == "replace"
        assert info.value.__cause__.errno == errno.EIO
        assert len(staging(old_report.parent)) == 1
    assert old_report.read_bytes() == OLD
    for temp in staging(old_report.parent):
        temp.unlink()
    assert staging(old_report.parent) == []


def test_keyboard_interrupt_preserved(old_report, monkeypatch):
    def interrupt(stream, payload):
        stream.write(payload[:2])
        raise KeyboardInterrupt
    monkeypatch.setattr(sr, "_write_payload", interrupt)
    with pytest.raises(KeyboardInterrupt):
        sr.publish_report(old_report.parent, NEW)
    assert old_report.read_bytes() == OLD
    assert staging(old_report.parent) == []


def test_unexpected_bug_not_relabelled(old_report, monkeypatch):
    def bug(stream, payload):
        raise TypeError("synthetic bug")
    monkeypatch.setattr(sr, "_write_payload", bug)
    with pytest.raises(TypeError):
        sr.publish_report(old_report.parent, NEW)
    assert old_report.read_bytes() == OLD
    assert staging(old_report.parent) == []


def test_order_and_same_directory(old_report, monkeypatch):
    real_temp = sr.tempfile.NamedTemporaryFile
    real_sync = sr.os.fsync
    real_replace = sr.os.replace
    calls = []
    opened = []

    @contextmanager
    def observe_temp(**kwargs):
        with real_temp(**kwargs) as stream:
            opened.append(stream)
            original_flush = stream.flush
            def observe_flush():
                calls.append("flush")
                return original_flush()
            monkeypatch.setattr(stream, "flush", observe_flush)
            yield stream
        calls.append("closed")

    def observe_sync(fd):
        assert calls == ["flush"]
        calls.append("file_sync")
        real_sync(fd)

    def observe_replace(source, dest):
        assert source.parent == dest.parent == old_report.parent
        assert opened[0].closed
        assert source.read_bytes() == NEW
        assert dest.read_bytes() == OLD
        calls.append("replace")
        real_replace(source, dest)

    monkeypatch.setattr(sr.tempfile, "NamedTemporaryFile", observe_temp)
    monkeypatch.setattr(sr.os, "fsync", observe_sync)
    monkeypatch.setattr(sr.os, "replace", observe_replace)
    sr.publish_report(old_report.parent, NEW)
    assert calls == ["flush", "file_sync", "closed", "replace"]
    assert old_report.read_bytes() == NEW


POSIX_DIR_SYNC = os.name == "posix" and hasattr(os, "O_DIRECTORY")


@pytest.mark.skipif(not POSIX_DIR_SYNC, reason="POSIX directory descriptor required")
def test_directory_sync_order(old_report, monkeypatch):
    real = sr.os.fsync
    calls = []
    def observe(fd):
        directory = stat.S_ISDIR(os.fstat(fd).st_mode)
        calls.append("directory" if directory else "file")
        assert old_report.read_bytes() == (NEW if directory else OLD)
        real(fd)
    monkeypatch.setattr(sr.os, "fsync", observe)
    sr.publish_report(old_report.parent, NEW, sync_directory=True)
    assert calls == ["file", "directory"]
    assert staging(old_report.parent) == []


@pytest.mark.skipif(not POSIX_DIR_SYNC, reason="POSIX directory descriptor required")
def test_directory_sync_failure_after_replace(old_report, monkeypatch):
    real = sr.os.fsync
    def maybe_fail(fd):
        if stat.S_ISDIR(os.fstat(fd).st_mode):
            fail()
        real(fd)
    monkeypatch.setattr(sr.os, "fsync", maybe_fail)
    with pytest.raises(sr.PublishError) as info:
        sr.publish_report(old_report.parent, NEW, sync_directory=True)
    assert info.value.stage == "directory_sync"
    assert info.value.outcome == "replaced"
    assert old_report.read_bytes() == NEW
    assert staging(old_report.parent) == []


@pytest.mark.skipif(not POSIX_DIR_SYNC, reason="POSIX directory descriptor required")
def test_directory_descriptor_closed_on_failure(tmp_path, monkeypatch):
    captured = []
    def record_fail(fd):
        captured.append(fd)
        fail()
    monkeypatch.setattr(sr.os, "fsync", record_fail)
    with pytest.raises(OSError):
        sr._sync_directory(tmp_path)
    assert len(captured) == 1
    with pytest.raises(OSError) as info:
        os.fstat(captured[0])
    assert info.value.errno == errno.EBADF


@pytest.mark.skipif(os.name != "posix", reason="POSIX file descriptor semantics")
def test_existing_reader_retains_old_file(old_report):
    with old_report.open("rb") as reader:
        sr.publish_report(old_report.parent, NEW)
        assert reader.read() == OLD
        assert old_report.read_bytes() == NEW


@pytest.mark.skipif(os.name != "posix", reason="POSIX mode bits")
def test_replacement_uses_staging_permissions(old_report):
    old_report.chmod(0o644)
    sr.publish_report(old_report.parent, NEW)
    mode = stat.S_IMODE(old_report.stat().st_mode)
    assert mode & 0o077 == 0  # do not require exact owner bits under every umask


def test_lost_update_demonstration(old_report):
    import json
    a = json.loads(old_report.read_bytes())["quantity"]
    b = json.loads(old_report.read_bytes())["quantity"]
    sr.publish_report(old_report.parent, sr.render_report(receipts=2, quantity=a + 3))
    sr.publish_report(old_report.parent, sr.render_report(receipts=2, quantity=b + 5))
    assert json.loads(old_report.read_bytes())["quantity"] == 12
    assert json.loads(old_report.read_bytes())["quantity"] != 15


def test_backup_restore_via_validated_bytes(old_report):
    backup = old_report.read_bytes()  # synthetic in-memory known-good snapshot
    sr.publish_report(old_report.parent, NEW)
    sr.publish_report(old_report.parent, backup)
    assert old_report.read_bytes() == OLD


def test_recovery_after_replace_failure(old_report, monkeypatch):
    with monkeypatch.context() as m:
        m.setattr(sr.os, "replace", fail)
        with pytest.raises(sr.PublishError):
            sr.publish_report(old_report.parent, NEW)
    # Operator has reconciled the fixture; no other writer exists.
    assert old_report.read_bytes() == OLD
    sr.publish_report(old_report.parent, NEW)
    assert old_report.read_bytes() == NEW
    assert staging(old_report.parent) == []


def test_abrupt_child_exit_leaves_orphan(old_report):
    code = """
import os, sys
from pathlib import Path
import safe_report as sr
def stop(stream, payload):
    stream.write(payload[:4])
    stream.flush()
    os._exit(23)
sr._write_payload = stop
sr.publish_report(Path(sys.argv[1]), b'new payload')
"""
    result = subprocess.run([sys.executable, "-c", code, str(old_report.parent)],
                            cwd=Path(sr.__file__).parent, capture_output=True, timeout=10)
    assert result.returncode == 23
    assert old_report.read_bytes() == OLD
    orphans = staging(old_report.parent)
    assert len(orphans) == 1
    assert orphans[0].read_bytes() == b"new "  # incomplete staging bytes
    orphans[0].unlink()  # only after the owned child has exited
    assert staging(old_report.parent) == []


def test_validation_active_under_optimization(tmp_path):
    code = """
import sys
from pathlib import Path
import safe_report as sr
try:
    sr.publish_report(Path(sys.argv[1]), b'')
except ValueError:
    sys.exit(2)
sys.exit(0)
"""
    result = subprocess.run([sys.executable, "-O", "-c", code, str(tmp_path)],
                            cwd=Path(sr.__file__).parent, capture_output=True, timeout=10)
    assert result.returncode == 2
    assert list(tmp_path.iterdir()) == []
```

### 8.2 Run and interpret the suite

```shell
python -m pytest --collect-only -q
python -m pytest -q
python -m pytest -q test_safe_report.py::test_partial_write_failure
python -m pytest -q test_safe_report.py::test_order_and_same_directory
```

Expected collection: 51 test cases including parametrized inputs. On a compatible local POSIX environment with directory synchronization and symlink creation support, expect all 51 to pass. Other platforms may skip explicitly marked tests or encounter unsupported filesystem operations; record the actual outcome and investigate rather than treating skipped tests as verified. The test suite itself contains a deliberately abrupt owned-child exit (`os._exit(23)`), which bypasses Python cleanup in the child, not a simulated power cut or host shutdown. It uses only a tiny private fixture, waits for the child with a timeout, verifies an orphan and removes that orphan after the child is gone. Do not run the subprocess snippet against real paths or processes.

Observe the difference between tests: `test_short_write_detected` uses an in-memory short-writing stream only for the count-check helper; `test_partial_write_failure` uses an actual temporary file, deliberately writes a prefix and raises a simulated `ENOSPC`; `test_replace_effect_then_error` performs actual replacement and then deliberately raises to check conservative failure classification; `test_directory_sync_order` delegates to the actual file and directory sync functions on supported platforms. The flush/close tests simulate error reporting at selected boundaries; they do not reproduce all kernel/device failure modes. The close error injection happens after the real handle has closed, and the descriptor test confirms the directory handle is released on the exercised sync failure. No actual disk exhaustion, permission revocation or device failure is induced.

`monkeypatch` restores state after each test. In places we patch `os` or `Path` attributes that are shared within the process; use these narrowly scoped tests sequentially, not concurrent threads using those APIs. The actual `fsync` and `replace` calls are retained in success/order tests. Inspect collection before interpreting a passing result. A pass validates the exercised cases, not all possible schedules, filesystems or power-loss states.

### 8.3 Regression-first negative control

Work in a disposable copy of the scripts. Temporarily replace the call `os.replace(temp, dest)` with `temp.unlink()` (delete the staging file instead of publishing it). Predict that `test_replace_and_repeat` fails because destination bytes remain OLD. Run just that test; inspect the actual assertion failure. Restore the correct call, review your diff, and rerun the entire suite. Do not alter the expected value or remove the test. This is a simple manually injected defect, not a measured mutation-testing score. Record red/green results.

### 8.4 Read the failure evidence

The fixed output `publication_failed stage=file_sync outcome=not_replaced cleanup_failed=false` tells the operator where the failure was observed, what was attempted and whether cleanup itself reported an OS error. It does not reveal the report, path or raw OS diagnostic. The exception cause carries more detail for authorized debugging; inspect only synthetic values during the lab. A plain `str(error)` is not the same as formatting its complete traceback. Test expected old/new content, check staging ownership and examine the original exception class and `errno` when investigating a local fixture. Do not automatically interpret every `OSError` as transient. Lesson 18.09 will add bounded retry decisions; this lesson's publisher deliberately does not retry.

## 9. Troubleshooting and recovery procedure

### 9.1 Diagnose systematically

| Symptom | Hypothesis | Safe evidence / next step |
|---|---|---|
| Empty JSON after failed direct write | Destination truncated during open | Reproduce on fresh fixture; inspect old/new bytes and mode. Adopt staging. |
| Staging error at `create` | Root missing, read-only, permissions or quota | Verify trusted configured directory, identity and storage policy; do not create arbitrary parents or run as admin. |
| `write`, `flush` or `file_sync` error | IO failure/disk quota/unsupported storage | Inspect safe phase, synthetic error in tests, check actual operational limits through authorized tooling. |
| `replace` error | Destination access/share conflict, filesystem boundary, missing source | Reconcile destination and stage; inspect source/dest parent and open-handle policy. No copy fallback. |
| `directory_sync` error | Unsupported directory sync, storage problem or close failure | New file may already be visible; record unconfirmed durability and review platform guarantees. |
| Staging files remain | Abnormal termination or cleanup refusal | Stop owned writer, identify owned files and preserve evidence; never delete by broad wildcard during active jobs. |
| New report unreadable by another user | Changed mode/owner/ACL | Verify expected metadata using authorized deployment identity; plan metadata policy before replacing. |
| Correct JSON but wrong total | Stale input snapshot or lost update | Reconcile with authoritative database; atomic visibility is not business correctness. |

Use a controlled fixture, make one hypothesis at a time, write a failing regression test for the observed contract violation, and verify the original case and full suite after a focused correction. Do not disable sync or validation solely to eliminate a failing test. Record platform, filesystem, Python/tool versions, commands, fixture hashes/bytes, expected/actual outcomes, failures and remaining assumptions. Optional static checks from the approved M08/M17 toolchain may be run on learner-created scripts (`ruff check safe_report.py demonstrate.py test_safe_report.py` and other checks according to the approved setup); inspect findings, don't blanket-suppress or claim a clean scan without executing it. `python -m py_compile safe_report.py demonstrate.py test_safe_report.py` checks compilation, not type safety or semantic correctness.

### 9.2 Backups and recovery decision tree

Replacement is not backup. After a successful replacement, the previous file's name no longer identifies it. An old open handle is not a reliable retention strategy. Backups must have their own access, integrity, retention and restore policy. A derived report can often be regenerated from an authoritative database or immutable source snapshot; for irreplaceable input data, a tested versioned backup is essential. Never assume a backup is restorable merely because a copy command returned success. `shutil.copy2` attempts metadata preservation but does not preserve everything or establish crash-safe publication. A backup written directly over the sole previous good backup can fail destructively too. Prefer unique backup generations with explicit publication/verification and retention; a digest detects bytes changed relative to a trusted expected digest, not authenticity by itself.

```text
Publication error
  |
  +-- not_replaced --> verify old or absent as expected; fix cause
  |
  +-- replace_unknown --> reconcile current bytes/schema/version against source
  |
  +-- replaced --> verify new bytes; investigate unconfirmed sync/close
  |
  +-- cleanup_failed --> quiesce writer, inspect private staging ownership
          |
          v
Decide whether report needs regeneration or authorized known-good restore
          |
          v
Validate replacement bytes and publish safely; verify the resulting report
```

For the guided lab, a known-good snapshot can be kept in memory (bounded synthetic data) and restored through the same writer after validation. `test_backup_restore_via_validated_bytes` demonstrates this narrow scenario. It is not a persistent backup strategy. In a real restore, validate backup provenance, schema, version and digest; ensure the restored snapshot is not stale relative to current business requirements. Quiesce concurrent writers. Preserve necessary evidence. Record that restoration is another publication and may itself fail. If the authoritative state is newer, prefer regeneration, not automatically restoring yesterday's snapshot. If neither source nor backup can be trusted, stop and escalate rather than fabricate a report. Do not perform restore drills on actual production artifacts.

### 9.3 Crash and concurrency reasoning

Ordinary Python exception handling gives the program a chance to close and unlink. Abrupt termination may bypass every `finally` block. A process exiting before replace may leave a complete or partial staging file; do not automatically publish it on restart just because its name matches the pattern. After replacement but before directory sync, new content may be visible now while persistence of the name after a crash is unconfirmed. On a particular storage stack, even successful synchronization cannot be extrapolated to every possible failure (e.g. hardware failure, faulty firmware, disaster). The lab tests order and actual local system calls, not host crashes. Never simulate a power failure on your personal machine for this lesson.

Lost update example: report quantity starts at 7. Writer A reads 7, intends +3, computes 10. Writer B reads 7, intends +5, computes 12. A publishes 10 atomically; B publishes 12 atomically. Final value is 12, not the expected 15 if both independent increments should apply. Every published report can be structurally complete. The defect is in coordination. The suite demonstrates this with deterministic stale-read sequencing, not a stress test of concurrent threads. A lock must cover the entire read–modify–write critical section and be respected by all writers, not just protect the final rename. Locking an old file object can be wrong when its name later refers to a new object. Prefer transactional authoritative state and a single report publisher; version/conflict checks must themselves be coordinated. Distributed locking and concurrency engineering are later topics.

## 10. Industry transfer and engineering trade-offs

| Discipline | Example | What safe publication helps with | What remains necessary |
|---|---|---|---|
| Software/backend | Generate local configuration or application state snapshot | Avoid readers seeing half-written replacement | Validate schema and authorization, reload protocol, backups. |
| Data engineering | Publish derived daily quality report | Preserve prior complete report if generation fails | Source lineage, job ID, partition/version consistency, orchestrator recovery. |
| DevOps/SRE | Publish a local health summary | Safe single-file visibility and clear failure phase | Monitoring of stale artifacts, identity/permissions, runbook and actual storage tests. |
| ML engineering | Publish model evaluation JSON | Prevent incomplete evaluation artifact | Validate metrics, dataset/model version, independent evaluation, artifact integrity. |
| MLOps | Stage a model artifact then publish manifest | Readers select a complete local version when protocol is correct | Multi-file consistency, signatures/provenance, deployment rollback and platform guarantees. |
| Generative AI | Save synthetic prompt-evaluation summary | Preserve previous complete report on local failures | Sensitive prompt protection, evaluation validity, cost/retry policies. |
| Agentic AI | Persist bounded plan or tool-result snapshot | Avoid reading truncated JSON state | Trusted tool authorization, durable idempotency, explicit workflow state machine. |
| AI infrastructure | Produce local usage/cost snapshot | Atomic visibility of one report | Accurate metering, multiworker consistency, billing audits, storage/compute cost budgets. |

For object storage, do not assume a local rename operation exists. An API might implement move as copy-plus-delete or provide version/conditional update semantics; design using its documented consistency and failure guarantees. Likewise, a complete serialized ML artifact may still be unsafe to deserialize, a correct JSON document may contain false metrics, and a restored agent state may be semantically stale. Safe file publication is one control in a larger system.

Choose file sync vs directory sync based on the required failure model, storage environment and recoverability. Derived, cheaply recomputable reports may prioritize atomic visibility and recovery over strong crash-persistence requirements. Authoritative or costly state needs stronger transaction/durability and retention strategies. Explicitly define and test the choice; do not optimize away safety on intuition. Do not treat a locally successful call as evidence of real disk power-loss durability.

## 11. Independent programming exercises (do not copy a complete solution)

All tasks use the common safety/environment contract from §2 and a separate disposable workspace; use pytest `tmp_path` for every data-writing test. Reuse Python 3.13, standard library and approved pytest. Create scripts only as learner artifacts; no additional curriculum files. Record `python -m py_compile` and `python -m pytest -q` results, review meaningful assertions, record optional static checks only if actually executed, and show test counts and skipped cases. Each exercise begins without AI assistance. Hints are progressively more specific; use them only after an attempt. Do not include real secrets or raw personal data in evidence.

### Exercise 1 — Repair an unsafe report update (foundation)

**Objective and prerequisite:** Apply modes, context management and staged replacement (§3–6, M07/M09). **Problem:** A function opens an existing synthetic `summary.txt` with `w`, writes one line and then fails. Create `repair.py` and `test_repair.py` inside the disposable workspace. Design `publish_summary(root: Path, lines: tuple[str, ...]) -> None`, fixed name `summary.txt`. Accept 1..10 lines, each 1..40 ASCII letters/digits/spaces only; one LF per line, total maximum 410 bytes. Reject invalid shape/type/characters before file creation. Use explicit UTF-8 bytes; prepare complete content, stage in private root, check write count, flush, file sync, close, replace, clean up. No directory sync required for this exercise; document why that does not establish crash durability.

Example: old bytes `b"old\n"`, input `("received 3", "received 5")`, expected bytes `b"received 3\nreceived 5\n"`. For a forced exception after first staged line, expect old bytes unchanged and no staging file after successful cleanup. Test maximum count/length, empty tuple, newline-containing value, wrong types, creation failure and simulated replace error. On replacement uncertainty, do not silently claim old bytes remain in all environments. Use fixed diagnostics; no automatic retries.

**Steps/hints:** First reproduce destructive failure on a fixture. Write expected bytes before implementing. Hint 1: move validation before I/O. Hint 2: make staging ownership explicit. Hint 3: inject the failure into the staged write, not the target. Deliver source, tests, one red/green regression and a short trace of the stages. **Acceptance:** exact valid bytes, explicit invalid rejection, actual old-content preservation in tested pre-replace failures, temp cleanup, no external writes. Defend why `with` alone did not fix the defect.

### Exercise 2 — Design a bounded streaming publisher (intermediate)

**Objective/prerequisite:** Extend staged writing with bounded memory and error cleanup (§4, §6, M07 streaming). Create `stream_publish.py` and tests. Design `publish_chunks(root: Path, chunks: Iterable[bytes]) -> None`, fixed `export.bin`. Accept 1..32 chunks, each 1..1024 bytes, total at most 8192 bytes. Reject nonbytes, empty chunks, excess count or excess total; no unlimited collection into a list. Input is a trusted local iterable; producer must be finite and responsive, and its cleanup contract must be documented. It can raise after yielding a prefix. Accumulate counts while streaming into the staging file, never into final file. When an iteration/validation error occurs, preserve old target; close staging and attempt cleanup. No live external generator, network or unbounded iteration. Do not claim byte limits guarantee a producer deadline.

Example: input `[b"abc", b"def"]` yields `b"abcdef"`. Boundary: eight 1024-byte chunks accepted; a ninth nonempty chunk rejected. Another boundary: 32 one-byte chunks accepted; 33 rejected. Include a producer that yields `b"prefix"` then raises a synthetic exception. Test generator cleanup/ownership according to your documented contract and check no final mutation on failure. Use a controlled short-write double, actual normal file write and precise total assertions. Add tests proving that the code does not keep consuming after a count/size failure. Distinguish rendering/validation errors from publication errors; state whether the optional file/directory sync policy is retained.

**Hints:** A counter and running byte total are sufficient for the bound; validate before writing each chunk; a complete staged file is still private until replace. Deliver code, boundary table, red/green evidence and reasoned memory complexity in terms of max chunk and buffering (including producer limitations). **Acceptance:** correct concatenation, all specified boundaries, old content unchanged after generator failure, cleanup verified, no unbounded accumulation, no false durability or timeout claim.

### Exercise 3 — Investigate metadata and stale writer behavior (intermediate)

**Objective/prerequisite:** Distinguish visibility, access and logical isolation (§5, §9; M17 filesystem security). Create `test_metadata_and_versions.py`. Use a fixture report with synthetic `generation` integer, starting at 0 and payload quantity 7. A and B read generation 0 and compute 10 and 12. Publish both with an atomic writer and demonstrate final quantity 12/generation 1 under the deliberately uncoordinated protocol. Now design a single-writer local scheduler or an explicitly serialized in-process read–modify–write mechanism; demonstrate both increments produce 15/generation 2. This is not a distributed lock task. Bound to two updates, no unbounded waits, no background jobs. If using threads, use bounded waits and ensure cleanup; a deterministic sequential simulation is sufficient for the conceptual part. Explain which tests actually exercise concurrency and which only model it.

On POSIX, create a disposable old file with mode `0o644`, replace it and observe mode bits of the result. Do not change permissions on real paths; do not use world-writable settings. On Windows, record the platform limitation instead of asserting POSIX bits. Design a metadata policy for the intended reader, including explicit ownership/ACL verification for the deployment platform. Do not claim actual ACL conformance without testing it.

**Hints:** A generation check performed outside a lock is not a compare-and-swap. A report derived from committed records need not perform read–modify–write at all. Deliver observed bytes/generations, mode evidence or platform limitation, a diagram of the coordination boundary, and tests. **Acceptance:** demonstrate the lost update, demonstrate correct coordinated behavior in the chosen scope, explain why per-rename atomicity is insufficient, document metadata limitations and no hostile-directory claims.

### Exercise 4 — Recovery decisions under uncertainty (advanced within scope)

**Objective/prerequisite:** Apply the failure state model, backups and safe diagnostics (§6–9; 18.04). Create `recover_report.py` and tests. Use a bounded known-good backup and an authoritative synthetic source; each at most 4096 bytes, validated schema and trusted expected SHA-256 digest. Inputs: old version 1, intended version 2; inject failures before replace, during replace (both before and after effect), and after replace at directory sync. Design a function that takes a structured publication outcome and reads the current report once in the private fixture (bounded read of at most 4097 bytes) to decide `needs_regeneration`, `current_matches_intent`, or `requires_review`. Do not infer persistence from digest equality. Do not automatically restore an older version if authoritative source is newer. A corrupt backup or unreadable/oversized report must stop automated recovery with a safe reason. Include cleanup-refusal scenario and require explicit orphan ownership before removing anything. No actual disk fault, power cut or broad wildcard cleanup.

**Hints:** Distinguish content reconciliation from durability verification. Calculate the expected digest from a separately prepared fixture, not the file being checked. Compare actual bytes/schema and version to intent; use an explicit operator decision for restore. Deliver implementation, fault matrix, sample safe diagnostics and a short recovery runbook. **Acceptance:** all specified uncertainty cases classified, no duplicate business effect, no destructive action on unknown state, recovery via validated staged publication when authorized, no claim that a digest proves authenticity or persistence. Explain how this connects to bounded retry decisions in the next lesson.

## 12. Mini-project — derived report publication adapter for an idempotent job

This is a learner implementation task, not the module capstone itself. It prepares `Projects/01-idempotent-batch-job-with-runbook.md`. **Objective:** integrate the safe publication boundary with the persistent job identity concept without turning file writes into authoritative business-state transactions.

**Specification:** Use a temporary workspace and an SQLite database containing up to 20 synthetic receipt records, each with a stable unique operation key and quantity 0..100 inclusive (exact integer, no booleans). Use the previously learned 18.04 marker/effect approach or a reviewed equivalent with atomic transaction semantics. A stable logical job ID and deterministic payload are required; reuse with changed payload must be rejected. Build a small reporting adapter that reads a committed snapshot, computes receipt count and total, validates them, renders a stable report and publishes to a fixed `report.json` inside the private directory. No actual external service or distributed worker. Use the previously defined 0/1/2 exit-status convention for your CLI (0 success, 1 expected operational failure, 2 validation/conflict); stdout for safe result, stderr for fixed diagnostic fields and non-sensitive correlation/run ID. If publication fails after DB commit, report that commit is not undone. No automatic retry yet. The caller should be able to rerun the same job after reconciling its state, regenerate the file and observe no duplicate receipt.

Suggested learner workspace: `receipt_job.py`, `report_adapter.py`, `cli.py`, `test_receipt_job.py`, `test_report_adapter.py`, `test_cli.py`, a short README/runbook/evidence note, all inside a disposable private workspace. SQLite/JSON/tempfile/pathlib/pytest only. Keep DB and report paths under the known root; tests use temporary directories. No real data, privileged commands or power-loss tests. Document the source snapshot definition, what a committed receipt means and the difference between run identity and logical job identity.

**Implementation sequence:** Define independent fixture oracles first (e.g. receipts 7 and 3 → 2 records, sum 10). Implement transaction handling and replay verification from earlier lesson. Separate the pure report renderer from the file side effect. Inject one pre-replace failure after business commit; inspect committed DB rows and prior report bytes. Reconcile and rerun same operation identity; confirm exactly the expected receipt rows, correct new report and no extra staging files. Inject post-replacement directory-sync error on supported local environment or use an explicitly marked simulation; ensure status describes new file visibility and unconfirmed durability, not DB rollback. Add known-good restore/regeneration decision and document concurrency limitations.

| Acceptance ID | Required evidence |
|---|---|
| P1 | Fresh valid execution commits expected rows, publishes exact validated report, returns status 0. |
| P2 | Same identity/payload replay does not add business effects; output content matches committed state. |
| P3 | Same identity/different payload rejected; state unchanged and status 2. |
| P4 | Pre-replace error after commit: old report unchanged, DB remains committed, status 1, no orphan when cleanup succeeds. |
| P5 | Controlled rerun/regeneration after P4: expected report and exactly the original committed effects. |
| P6 | Post-replace failure: report visibility reconciled; no unconditional rollback or duplicate operation. |
| P7 | Invalid startup/root, invalid report, cleanup failure, or unsupported sync policy explicitly reported and tested. |
| P8 | Separate process CLI test, safe stdout/stderr, bounded synthetic data, reproducible commands and actual test counts. |
| P9 | Runbook describes quiescing, orphan identification, authoritative state, backup validation, escalation, platform/durability limits. |

Deliver source/test scripts, a requirements-to-test matrix, red/green regression evidence, independently computed expected data, safe run logs, a simple architecture decision record on sync and overwrite policy, and a runbook. Do not claim P1–P9 passed before actual verification. If you cannot complete a requirement (e.g. directory sync on the target OS), label it pending and document the limitation. A reviewer supplies an unseen valid payload and a pre-replace fault; defend the full transaction/file boundary without AI. The actual module capstone will additionally integrate bounded retries and graceful recovery after their lessons.

## 13. Knowledge assessment and answer guidance

Attempt these questions in writing first. These are conceptual answer guides, not complete independent programming exercise solutions.

1. **Why can `open(..., "w")` destroy the old report before a write?** The mode truncates on successful opening; it does not wait for the new document to be complete.
2. **Does `with open(...)` provide rollback?** No. It manages resource exit and may flush/close. It cannot restore old data after a destructive write.
3. **Why use binary mode for the staging writer?** It makes length an exact byte count and avoids implicit encoding or newline conversion. Render/encode separately.
4. **What is a short write?** Fewer bytes accepted than requested; the write may also raise after partial progress. Check count and exceptions, then flush/sync as required.
5. **What does `flush()` do that `fsync()` does not do by itself?** It moves pending Python-buffered bytes toward the OS; otherwise the file descriptor sync may not cover pending Python data.
6. **Why close the staging file before replacement?** Detect close errors before publication, release the handle, avoid a common Windows open-handle conflict. Other handles may still interfere.
7. **Why stage in the destination directory?** Avoid ordinary cross-filesystem rename failure and support one-directory publication; not a guarantee for every storage system.
8. **Does `os.replace` prevent accidental overwriting?** No, it intentionally replaces an existing permitted destination. Fixed authorized paths and explicit overwrite policy are required.
9. **What is atomic visibility?** Under the supported atomic replacement semantics, the final name switches to a complete new object; a staged prefix is not exposed under that name.
10. **Does an old open reader necessarily see new data?** No; on POSIX it can retain the previous file object, even after new opens see the replacement.
11. **Why can file sync be insufficient for crash durability?** The name change is directory metadata; supported directory synchronization and storage guarantees may also be required.
12. **What if directory sync fails after replacement?** New data may already be visible. Record a post-publication failure and unconfirmed durability; reconcile instead of assuming rollback.
13. **Why classify replace errors as uncertain in the lab?** A caller may not know whether an effect occurred; the simulated error-after-effect case makes this explicit. The exact local OS guarantee depends on the failure and platform.
14. **Why can two atomic replacements lose an update?** They do not coordinate stale read–modify–write operations. Atomicity of name change is not isolation.
15. **Why are two independent replacements not a transaction?** A reader or crash can occur between them and observe mixed versions.
16. **Do original permissions follow the destination name automatically?** No. The replacement object has its own metadata; verify intended access and platform-specific policy.
17. **Why is `lstat()` not complete path security?** It describes a point-in-time entry, not immutable ownership or race-free resolution; trusted directory and least privilege remain necessary.
18. **What does a successful digest comparison establish?** Observed bytes match trusted expected bytes (subject to the digest's properties); it does not establish authenticity, current business intent or persistence by itself.
19. **If a receipt commits but report publication fails, should the receipt be inserted again?** No. Reconcile using stable operation identity and regenerate the derived report from committed state.
20. **Does passing the test suite establish power-loss durability?** No. It checks particular local observations, real operations and controlled faults. Crash behavior and other platforms require separate evidence.

Independent oral defence: draw the publication timeline without notes. Given a new fault point, state whether replacement has been attempted, which bytes should be observed under the assumptions, what is uncertain and what the operator must verify. Calculate the minimum logical staging/old-content overlap for a 22 KiB existing report and 31 KiB new report (53 KiB, 54,272 bytes); explain why this is not a disk allocation prediction. Trace a stale writer example with different values. Explain which facts are documented OS properties, which are application policies and which require actual execution evidence.

## 14. AI-assisted coding verification and review

AI may propose an atomic writer that directly opens the target, omits flush, creates temp in the wrong filesystem, uses a predictable name, suppresses `OSError`, never cleans up, unconditionally deletes a staging path after successful replace, claims atomicity implies durability or rewrites old metadata with a permissive policy. It may add `assert` for runtime validation or tests that mock replacement entirely and only check that it was called. None of these is sufficient evidence. Review code line by line: validate inputs, establish ownership, follow descriptors and names through the failure timeline, independently calculate expected bytes and test old/new state, check safe diagnostics and residual risks. Use only synthetic values in AI prompts; never share a real report, directory structure containing secrets or raw traces.

Complete the independent exercises first without AI. Then, optionally ask for a critique of the smallest non-sensitive snippet. Require any suggested change to explain the violated invariant and include a meaningful regression test. Preserve original test expectations; review all diffs, test collection and negative controls. Do not accept removed tests, overly broad exception catches, mock-only success evidence or fabricated benchmark/coverage claims. Independently explain why each change is needed, rerun actual tests and document what remains unverified. A reviewer can provide unseen malformed input, a failure after publication or a changed permission requirement; solve it without AI assistance before declaring mastery.

## 15. Completion evidence and mastery gate

Prepare the following learner evidence (using approved shared templates when available):

| Evidence | Minimum standard |
|---|---|
| Prerequisite diagnostic | Explain modes, exception cleanup, validation, safe paths and prior idempotency contract. |
| Reproducible setup | Record OS/filesystem type where known, Python/pytest versions, environment, commands, actual output and skipped cases. |
| Guided code | Three scripts created in disposable workspace, compiled, demo observed. |
| Test plan/results | Independent old/new byte oracles, stage tests, actual collection/pass/fail counts, negative control and restoration. |
| Security review | Trusted directory assumption, metadata policy, no raw diagnostic leakage claim beyond checked fields, bounded resources, orphan policy. |
| Independent exercises | All four with acceptance evidence and explanations; no copied solutions. |
| Mini-project | P1–P9 verified or outstanding explicitly blocked; source state reconciled with report state. |
| Independent defence | Explain atomics vs durability, multiple files, concurrency, failure after replace and recovery under changed requirements. |

Do not advance on the basis of reading or green tests alone. Pass only when you can implement the method independently, detect a planted defect for the intended reason, recover a failed synthetic publication without repeating a business effect, and explain limitations honestly. If a required verification cannot run on the intended platform, record BLOCKED or NEEDS REWORK and seek an approved compatible environment or documented alternative. Do not silently treat skipped tests, unexpected failures or hypothetical results as successes. Cleanup disposable lab resources after recording safe evidence; never delete unrelated files. Curriculum document approval and learner mastery are separate.

## 16. Key takeaways and next dependencies

Prepare and validate complete content before touching the final name. Securely stage it on the same filesystem, check writes, flush, synchronize as required, close, then replace. Treat publication and durability as different milestones. A post-replace failure is not proof of no effect. Backups, semantic validity, metadata, writer isolation and multi-file consistency require separate contracts. Use a trusted local directory and explicitly verified platform assumptions; test real file behavior and controlled faults rather than infer safety from a happy-path run.

The next scheduled lesson, `09-bounded-retries-timeouts-backoff-and-jitter.md`, builds on the distinction between known pre-effect failure and uncertain/post-effect outcomes. Do not add an automatic retry loop before learning how to bound attempts and deadlines and prove re-execution is appropriate. `11-graceful-shutdown-and-recovery-from-partial-failure.md` extends interruption and orphan recovery; the module project integrates the database/report boundary with operational evidence and a runbook.
