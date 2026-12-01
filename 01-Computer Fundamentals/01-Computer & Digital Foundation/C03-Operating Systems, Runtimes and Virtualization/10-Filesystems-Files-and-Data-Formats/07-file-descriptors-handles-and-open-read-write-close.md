# 07 — File Descriptors, Handles and Open, Read, Write, Close

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C03-Operating Systems, Runtimes and Virtualization/`  
**Module:** `10-Filesystems-Files-and-Data-Formats/`  
**Lesson:** 07 — File Descriptors, Handles and Open, Read, Write, Close

## 1. Introduction: opening a file is more than finding its name

Imagine that a data-processing application needs to read a dataset of customer records. It knows the path `dataset/data/records.csv`, but a path alone does not give it permission to read the file, keep track of progress, or guarantee that the file is still available. The application asks the operating system (OS) to open the file. If the request succeeds, the OS provides a reference through which subsequent operations can be performed.

Think of a library checkout: a book's catalogue entry helps locate it, while a checkout record represents a particular authorized interaction with it. Two readers can use the same book's contents at different positions. This analogy is limited: an actual file can be shared by several processes, and the operating system has its own rules for access, lifetime, and synchronization.

A file descriptor in a POSIX-style interface and a file handle in the Windows native interface are ways to refer to an opened resource. They are not the filename, the file's persistent identity, or the actual contents. Understanding these distinctions is essential for loading datasets, serving file downloads, managing logs, and avoiding resource leaks.

The aim here is to reason independently about file-access operations, not to implement file APIs or manipulate kernel resources. You will trace small byte sequences on paper, inspect a trusted file with a read-only viewer if a safe workspace exists, and explain why a successful write or close does not automatically guarantee persistence.

## 2. Prerequisites, objectives and study method

### 2.1 Recall before starting

| Prerequisite | What you should recall |
|---|---|
| Module 02 — Number Systems and Digital Data Representation | Bytes, ASCII, UTF-8, zero-based indexing and basic arithmetic. |
| Module 06 — Storage Devices and Data Persistence | Storage blocks, device caches, logical file data versus physical storage, durability. |
| Module 08 — Operating Systems and Process Management | Processes, user/kernel mode, controlled system calls and resources. |
| Module 09 — Operating System Memory Management | RAM, cached file pages, dirty pages and writeback. |
| Lessons 01–03 | Filesystem namespace, file objects, paths, name and format distinctions. |
| Lessons 04–06 | Scoped file identifiers, mounted filesystems, hard links and object lifetime. |

Revisit [Lesson 02](02-absolute-relative-paths-and-working-directory.md), [Lesson 04](04-filesystem-metadata-timestamps-and-file-identifiers.md), and [Lesson 06](06-inodes-hard-links-and-symbolic-links-intuition.md) if these distinctions are unclear.

**Entry diagnostic (closed notes):**

1. How many bytes are in the ASCII sequence `ABC`?
2. Is a relative path independent of a process's working directory?
3. What does a file identifier identify in the simple inode model?
4. Why must a typical unprivileged program ask the OS to access a file?
5. Can a successful write leave bytes in RAM?
6. In the POSIX teaching model, can an opened file remain accessible after its final hard-link name is removed?

**Key:** 1. Three bytes. 2. No; it is resolved using a contextual directory. 3. A filesystem object within the relevant filesystem and lifetime. 4. The kernel mediates resource access and protection. 5. Yes, depending on buffering and storage semantics. 6. Yes, if relevant open references remain. Correct all six before proceeding; review the corresponding prerequisites if needed. This local recall check is not a replacement for the module entry gate.

### 2.2 Learning objectives

By the end of this lesson, independently:

- Distinguish a pathname, filesystem identifier, POSIX descriptor, open file description, Windows HANDLE and library-level file object.
- Draw how an application requests access through the OS to an underlying file object and its storage.
- Explain open, read, write, seek and close; recognize access modes and dangerous truncation.
- Calculate offsets, actual transfer lengths, short reads and end-of-file outcomes for a stable binary file.
- Compare separate opens with duplicated descriptors, including shared offsets and the effect of closing one reference.
- Diagnose common errors without changing permissions, inspecting other processes, or testing destructive conditions.
- Explain why closing a file releases resources but does not necessarily make data durable.

Depth: **M** = independently master; **A** = awareness; **D** = defer implementation. Concepts and numerical traces are M unless explicitly marked otherwise. API names are A, not executable instructions.

### 2.3 Learning process

Recall → draw the architecture → reproduce the source diagram → predict each byte operation → check the trace independently → solve fresh exercises → record reasoning and errors in [learning-notes.md](learning-notes.md). Use paper by default. If a viewer is available, complete the optional read-only observation. Revisit the material after 24 hours and one week. Progress is based on mastery, not hours spent.

Evidence labels: S = supplied synthetic example; C = calculated expectation; D = documented fact; O = actual learner observation; I = inference; U = unknown. V denotes author-side verification, not learner evidence. All numeric states in this lesson are supplied or calculated, not live readings from your computer.

## 3. Basic terminology and the layers of file access

### 3.1 What exactly is being referenced?

| Term | Plain-language meaning | Example | Important distinction |
|---|---|---|---|
| Pathname | Name or sequence of names used to locate an object | `dataset/data/records.csv` | Can resolve differently over time or in another context. |
| File object / file identity | Underlying filesystem object, with metadata and contents | ID 42 on the supplied filesystem | Not the path string or a process's open reference. |
| File descriptor (FD) | Nonnegative integer referring to an entry in a process's descriptor table in the POSIX-style model | FD 3 | Number is local to a process and may be reused. |
| Open file description | Kernel-managed state of an open instance, including offset where applicable and file status flags | Description X | Can be shared by multiple descriptors. |
| Windows HANDLE | Opaque reference supplied by a native Windows API | HANDLE H1 (illustrative label) | Not a POSIX FD number or a disk file ID. |
| Library file object / stream | Application-level abstraction wrapping access, sometimes with buffering or text decoding | A text-reader object | May maintain its own state in addition to the OS state. |
| Offset | Logical byte position used for an applicable file operation | Offset 2 | Not a physical sector address or RAM address. |
| EOF | End of file; no further bytes at that position in the stable regular-file model | Offset 5 in a five-byte file | Not necessarily an error or a special stored byte. |
| I/O | Input/output: transferring data between software and resources | Read bytes into memory | Completion is not equivalent to durability. |
| API | Application programming interface | Named OS or library operations | Conceptual vocabulary here, not a programming prerequisite. |

POSIX means Portable Operating System Interface. It provides standardized interfaces for many Unix-like systems. The detailed descriptor model used in this lesson is Linux/POSIX-style; not every OS implements the same internal objects or error reporting.

### 3.2 Why the operating system mediates access

Applications ordinarily do not manipulate disk blocks directly. The OS controls access using the process's security context, filesystem lookup, permissions and applicable policies. It also maintains references to resources and handles errors. Different applications may access the same object under different modes. Opening for reading is not authorization to write.

Consider two applications reading the same dataset. They should not need to know where each byte is physically stored. They need a logical interface: locate the object, establish an authorized reference, request bytes, check results, and release resources when finished.

The following is a simplified local buffered regular-file model, not a mandatory ordering for every filesystem, cache or I/O mode.

```text
Application: path + requested operation
        |
        v
Library-level file object (optional buffer and text decoder)
        |
        v
OS file-access interface / kernel boundary
        |
        v
Namespace lookup + applicable access checks (at open)
        |
        v
Process reference -> kernel open-file state -> filesystem object
                                                    |
                                                    v
                                         File data / OS page cache
                                                    |
                                                    v
                                         Filesystem and storage I/O
                                                    |
                                                    v
                                         Device cache / persistent media
```

For later ordinary reads and writes using an open reference, the OS need not repeat full pathname lookup. It uses the open state and underlying object, subject to relevant access constraints and errors. Cache hits may satisfy reads without device I/O. Remote, virtual, memory-backed and special files may behave differently; a regular file need not have data resident on a physical disk.

A library may issue several system calls for one logical operation, or satisfy a small read from an existing buffer. Do not assume one-to-one correspondence between library methods and kernel operations.

## 4. Opening a file and obtaining a reference

### 4.1 The open operation

The word **open** means establishing a usable reference to a resource with requested access and other options. Opening normally requires the OS to interpret the pathname and check whether the requested operation is permitted. Some modes require an existing file, some may create a file, and some may truncate an existing file.

In a simplified existing-file, read-only scenario:

```text
Request: open known path for reading
        |
        v
Resolve directory components and final name
        |
        v
Check applicable access / resource availability
        |
        +-- failure --> report error; no successful new reference
        |
        v
Establish kernel open state and process reference
        |
        v
Return usable reference to application
```

This is conceptual, not a syscall implementation order. Access checks, lookup, creation and allocation can be interleaved by actual implementations. A successful open is not proof of correct format, complete data, trustworthy content, or future availability. A failed operation involving creation or truncation should not be treated as a universal promise that no side effects occurred.

### 4.2 Example: two readers of the same object

Suppose a trusted file contains five ASCII bytes, `ABCDE`, and its filesystem object ID is 42. Process A opens it twice for reading. The OS creates two open file descriptions, X and Y, for the separate successful opens. They both refer to the same underlying file object but have separate current positions in the model.

One description may be positioned at offset 4 while the other remains at 0. There is no need to duplicate the file contents to support two positions.

### 4.3 Linux/POSIX-style descriptor table and open file descriptions (M)

On Linux, a successful `open` returns an FD: a small nonnegative integer referring to an entry in the calling process's descriptor table. The open file description contains the current offset (for applicable files), access mode and file status flags. A descriptor can have descriptor-specific properties too; detailed flags and descriptor manipulation are deferred.

The roadmap's original diagram is reproduced below. It is a snapshot of a local teaching model, not a promise about actual descriptor numbers.

```text
process A FD 3 -> open description X (offset 4, read) -> file ID 42
process A FD 4 -> open description Y (offset 0, read) -> same ID 42
process A FD 5 -> duplicate of FD 3 -> X (shared offset)
```

Interpret every arrow:

- FD 3 refers to description X, not directly to the pathname string.
- FD 4 refers to Y, an independently opened description of the same file.
- FD 5 is a second descriptor referring to X. It is not an independent open.
- The offset is associated with X or Y in this model, not stored as a permanent offset in file ID 42.
- If an operation through FD 5 advances X, FD 3 observes the new X position on its next ordinary sequential operation.
- The diagram labels X as offset 4 and Y as offset 0. The later worked trace starts from a fresh initial state X = Y = 0; do not accidentally combine the two snapshots.

A duplicated or inherited descriptor may refer to the same description. The descriptor number itself is not globally unique: process B may also have FD 3, pointing to a completely different file. After close, an FD number may be assigned to a new resource. A saved old integer is not a permanent access token or an object identity.

### 4.4 Standard descriptors (A)

In conventional Unix-like process environments:

| Descriptor number | Conventional role |
|---:|---|
| 0 | Standard input |
| 1 | Standard output |
| 2 | Standard error |

These may refer to a terminal, pipe, file, device or other resource, or may be closed or redirected. A pipe typically cannot be treated as a seekable regular file. The numbers are conventions, not proof of a particular object. You are not required to inspect any process descriptor table or change redirection.

### 4.5 Windows native file handles (M distinction; API names A)

Windows exposes file and other I/O resources through native HANDLE references. An application can request that a file be opened or created, specify desired access, sharing behavior and creation disposition, and receive a HANDLE on success. A HANDLE is an opaque value to be used with compatible APIs, not a number to decode into a file ID or location on disk.

| Conceptual action | Linux/POSIX-style interface name | Windows native interface name |
|---|---|---|
| Establish a reference | `open` | `CreateFileW` |
| Read bytes | `read` | `ReadFile` |
| Write bytes | `write` | `WriteFile` |
| Reposition applicable file access | `lseek` | `SetFilePointerEx` |
| Release a reference | `close` | `CloseHandle` |

These names describe analogous actions, not interchangeable APIs. Their arguments, return values, sharing, error semantics, asynchronous options and lifetime rules differ. Windows also has language/runtime descriptor abstractions distinct from native HANDLEs. Some handles can be inherited or duplicated subject to rules; the exact offset-sharing behavior of a particular API and mode must be checked rather than assumed from the Linux diagram.

```text
Application file object / runtime wrapper
                 |
                 v
           Windows HANDLE
                 |
                 v
     OS-managed access and file state
                 |
                 v
       File object on a filesystem
```

This is a simplified conceptual view. Desired access describes what the opener wants to do; share mode constrains compatible access by other opens; creation disposition governs whether an existing or new object is opened, created or truncated. An allowed access request can still fail because another open conflicts with the requested sharing policy. Windows deletion and rename behavior depend on such policies and implementation; do not import POSIX unlink guarantees unconditionally.

### 4.6 Library streams and text versus binary modes

A library file object makes common operations convenient. It may keep a buffer, decode bytes into characters, translate line endings, and report logical positions using library-specific rules. A read of two displayed characters need not mean two OS bytes were consumed. For example, `Aé` encoded in UTF-8 contains bytes `41 C3 A9` (hexadecimal), two code points and three bytes. The library may read ahead more than it immediately returns to the application.

A binary model instead treats the file as a sequence of bytes, without character decoding or newline translation. All offset exercises below refer to ordinary binary file operations on a stable regular file; they are not instructions for text-stream seeking. Lesson 09 revisits encoding and newlines, and Lesson 13 explains buffering in more detail.

## 5. Access modes and their consequences

### 5.1 Original roadmap reference table

The following common library mode spellings are conceptual examples. They are not commands, not the complete set of modes, and not exact native OS API flags.

| Mode (typical library conventions, not universal API spellings) | Intent | Safety |
|---|---|---|
| `r` / read only | existing content read | default for inspection |
| `w` | write; often create or truncate | never open originals with this mode |
| `a` | append; may create | mutation copy only; not for evidence baseline |
| `r+` | read/write without initial truncation in common libraries | modifies file, not needed |
| `x` / exclusive create | fail if already exists (Python example) | used by helper |

For precision, `r+` permits modification; opening in that mode alone need not change the contents. `x` in the Python example creates a new writable file only if the name does not already exist. These modes are illustrated on paper, not practiced against actual files here. The prewritten fixture helper later uses exclusive creation for its known disposable files; no programming is required in this lesson.

### 5.2 Opening for writing can destroy data before any write

Consider a supplied existing file containing `ABCDE` (5 B). Under common Python-style library semantics, a successful open in `w` mode truncates the file to zero logical bytes immediately, before the application writes the first new byte. Merely intending to add one line does not prevent truncation. By contrast, read-only access does not intentionally alter payload bytes; access metadata may still be updated.

| S — separate hypothetical starting state each row | Mode and action | Result in the stated common binary-mode model |
|---|---|---|
| `ABCDE` | `r`, read 2 | `AB` returned; file contents unchanged |
| `ABCDE` | `w`, open successfully and write nothing | Empty file, 0 B |
| `ABCDE` | `a`, successfully append `XY` | `ABCDEXY`, 7 B |
| `ABCDE` | `r+`, at offset 1 write `XY` | `AXYDE`, 5 B |
| `ABCDE` | `x`, attempt exclusive creation at same existing name | Open fails rather than truncating existing file |

Assumptions: the corresponding binary variants of these library modes, ordinary local file, successful permitted operations except the exclusive-create failure, exact bytes, no other writers and no storage errors. The `r+` example overwrites existing bytes; it does not insert bytes and shift the remainder. An append operation generally targets the current end under the documented append semantics, not a previously selected interior offset. Do not infer multi-record transaction safety from append mode; network or unusual filesystem implementations can impose further limitations.

### 5.3 Access mode is not the complete access policy

A read-only open can fail because a directory cannot be searched or the process lacks permission. A read-write request can fail even when the file can be read. Read-only volumes, share restrictions, resource limits, security policy and I/O failures also matter. The requested mode is an expression of intent, not a way to bypass permissions. Lesson 08 covers the permissions model.

## 6. File offsets and sequential byte calculations

### 6.1 Zero-based byte indexing

Let the exact supplied file be `ABCDE`. Each letter is one ASCII byte. Its length is five bytes, and the valid positions of its stored bytes are 0 through 4.

```text
Byte index:     0     1     2     3     4
              +-----+-----+-----+-----+-----+
Contents:     |  A  |  B  |  C  |  D  |  E  |
              +-----+-----+-----+-----+-----+
Offset:      0     1     2     3     4     5
             ^                             ^
          start                        end boundary
```

The offset describes a position for a future applicable operation. Offset 5 is the boundary immediately after the last byte, not a sixth byte. Offset is a logical byte position measured from the beginning of the file, not the number of characters displayed or the sector number on a device.

### 6.2 Mathematical model for a stable regular-file read (M)

Definitions:

- `L`: logical file length in bytes (B).
- `p`: nonnegative current offset in bytes.
- `n`: nonnegative number of bytes requested.
- `a`: actual number of bytes successfully returned.
- `R`: bytes remaining at or after offset `p`, under the stable-file assumption.

The remaining bytes are `R = max(0, L - p)`. The maximum possible returned data in the ordinary sequential model is `min(n, R)`. Here `max` selects the larger value; `min` selects the smaller value. If the read is successful and returns all available requested bytes, then:

```text
R = max(0, L - p)
a = min(n, R)
p_new = p + a
```

In real reads, `a` can be smaller even before EOF. The offset advances by the actual successful transfer, not by the requested amount. The formula for the maximum is not a guarantee of a full read. The model excludes errors, concurrent modifications, pipes, nonblocking behavior and text-mode translation.

Example: `L = 5 B`, `p = 3 B`, `n = 4 B`.

1. Remaining: `max(0, 5 - 3) = 2 B`.
2. Maximum returned: `min(4, 2) = 2 B`.
3. Assuming the full available read, bytes at indices 3 and 4 are `DE`.
4. New offset: `3 + 2 = 5 B`.
5. A subsequent positive-length read at that position returns zero bytes in the stable model, indicating EOF.

A request for zero bytes can also return zero without being at EOF. Likewise, a short positive read alone is not universal proof that no further bytes can become available.

### 6.3 Seeking changes position, not payload

Seeking means repositioning the offset of a seekable resource. Three reference points are useful:

| Reference point | Calculation | Example with length 5, current offset 2 |
|---|---|---|
| Beginning | `p_new = d` | Move to 4: offset 4 |
| Current position | `p_new = p + d` | Move by +1: offset 3 |
| End | `p_new = L + d` | Move by -2: offset 3 |

`d` is a signed displacement in bytes; positive means forward and negative means backward, relative to the chosen base. For ordinary regular files in the Linux model, a resulting negative position is invalid. Seeking beyond EOF can be permitted. It does not by itself increase file size or write bytes. A later write beyond EOF may extend the logical file and create a gap that reads as zero bytes; whether the gap is stored sparsely depends on the filesystem. Sparse-file internals are A and must not be demonstrated by creating large holes.

A pipe, terminal or other resource may not support seeking. Text-library seek operations have different rules; use the documented abstraction in future programming lessons.

### 6.4 Writing and offset advancement (paper-only)

For ordinary successful non-append binary writes to a stable regular file, if `w` bytes are actually written starting at offset `p`, the new offset is `p + w`. For a positive-length write without concurrent changes, the new length is `max(L, p + w)`; an overwrite wholly within the existing length does not change it. This model excludes failures, metadata side effects, buffering, and special I/O. A zero-byte write is not a file extension rule.

Example 1: existing bytes `ABCDE`, offset 1, write `XY` successfully.

```text
Before:  A B C D E
Write:     X Y
After:   A X Y D E
Offset:  1 + 2 = 3
Length:  max(5, 3) = 5 B
```

Example 2: existing bytes `ABCDE`, offset 4, write `XY` successfully. Byte 4 becomes `X`, byte 5 becomes `Y`; result `ABCDXY`, length 6 B, offset 6. This is overwrite plus extension, not insertion. The file-position math says nothing about disk allocation, storage durability, or whether another process is allowed to read it.

Example 3: request 6 B, the OS reports that only 2 B were successfully written starting at offset 0. The confirmed progress is 2 B; 4 B of the requested transfer remain unconfirmed. Do not assume all six were accepted, silently report success, or blindly repeat the entire six-byte request. Recovery depends on the API, actual file state, error and safety policy. Learners should record the failure and stop; implementation of retry and partial-write handling belongs downstream.

## 7. Required worked trace: two independent opens and one shared descriptor

### 7.1 Inputs and assumptions

S: stable file ID 42, exact ASCII bytes `ABCDE`, length 5 B. Process A has FD 3 referring to X and FD 4 referring to Y. X and Y start at offset 0. FD 5, when present, duplicates FD 3 and shares X. No other writers, no library read-ahead, no errors and no other references unless specified. Reads return the maximum available requested bytes in this example.

### 7.2 Step-by-step trace

| Step | Operation | Returned content / count | Offset X | Offset Y | Explanation |
|---:|---|---|---:|---:|---|
| 0 | Initial independent opens | — | 0 | 0 | Same file identity, separate open positions. |
| 1 | Read 2 from X | `AB`, 2 B | 2 | 0 | X advances by 2, Y unaffected. |
| 2 | Read 1 from Y | `A`, 1 B | 2 | 1 | Y still had its own start position. |
| 3 | Seek X to absolute offset 4 | Position 4 | 4 | 1 | No payload bytes are transferred. |
| 4 | Read 4 from X | `E`, 1 B | 5 | 1 | Only one byte remains; valid short read. |
| 5 | Read again from X, positive request | 0 B, EOF | 5 | 1 | Stable regular file at its end. |
| 6 | Inspect FD 5's shared X position conceptually | Offset 5 | 5 | 1 | A duplicated descriptor sees the same state. |
| 7 | Close FD 3 while FD 5 remains | FD 3 released | 5 | 1 | X remains accessible via FD 5. |

`—` means not applicable, not an error code. Step 6 is conceptual, not a learner command. If FD 5 had not existed, the last descriptor for X would have been released at step 7 under this model. Y would remain independent. The exact number 3 may be reused by a future open, which is one reason not to treat a descriptor as persistent identity.

### 7.3 Cross-check using a byte card

Write `A B C D E` on five paper squares. Make two separate markers labeled X and Y, initially at the left edge of A. For X read 2, copy A and B, and move X to C. For Y read 1, copy A and move Y to B. Move X directly to E (seek to 4), then request four squares but return only E. X ends at the right edge of E. Mark FD 3 and FD 5 with arrows to the single X marker. Erase only the FD 3 arrow on close. No actual files are opened or changed in this activity.

For a fresh variation, use `123456`, with two independent positions initially zero. Read three bytes through X, read two through Y, seek X to 5, read three through X, and close one duplicated reference. Predict all bytes and positions before checking the exercises.

## 8. Resource lifecycle: close, sharing and durability

### 8.1 Why close is important

Opening establishes state and consumes resources: descriptor table entries, open descriptions and references, possibly library buffers and other implementation resources. Closing a reference releases the corresponding resource entry and allows later reuse. The final relevant reference may allow underlying state to be freed. Failure to close resources in long-running software can gradually exhaust available descriptors or handles.

```text
not opened --> open request --> open reference established
                    |                    |
                    |                    +--> read / write / seek (as allowed)
                    v                    |               |
                 error                   |<--------------+
                                         v
                                      close
                                         |
                                         v
                           reference no longer usable
```

Closing one descriptor is not the same as deleting a filename or closing every other reader. If another descriptor refers to the same description, shared state remains. Separately opened descriptions still refer to the file until released. In Linux/POSIX-style lifetime reasoning, an unlinked file may remain usable through relevant open references until the final reference is released (Lesson 06). Windows rules must be considered separately.

A failed close can report delayed I/O errors. It is not generally safe to blindly repeat a native close call with the same descriptor value, because it may already have been released and reused; platform-specific semantics matter. For a beginner using a viewer, report an error and stop rather than attempting low-level recovery.

### 8.2 Close does not guarantee durability

A successful operation can mean that data has reached one layer but not a later one. A buffered library write may be accepted into application memory. A successful native write may leave bytes in the OS page cache. Closing a library file object may flush its user-space buffer and release the native reference, but successful close is not a universal guarantee that every necessary byte and metadata update has reached persistent media.

```text
Application buffer --flush at library layer--> OS page cache
                                                 |
                                      writeback / synchronization
                                                 |
                                                 v
                                       Storage stack / device cache
                                                 |
                                                 v
                                       Persistent medium (if achieved)
```

| Event | What it can indicate | What it does not by itself guarantee |
|---|---|---|
| Open succeeds | A usable reference under requested conditions | Valid data format or correct application data. |
| Read succeeds | Some requested bytes were returned | Entire requested count, trustworthy data, or future availability. |
| Write succeeds | Reported bytes accepted at the applicable interface | Crash-resistant storage of all data. |
| Close succeeds | Reference released under its interface | A durable dataset or verified backup. |
| File synchronization succeeds | Stronger completion request under the documented scope | Universal persistence across all hardware, filesystem configurations and failure models. |

Visibility to another reader and durability after a failure are different properties. Synchronization operations such as Linux `fsync` or Windows `FlushFileBuffers` are awareness-level previews; Lesson 13 teaches synchronization scope and Lesson 14 teaches crash-consistency caveats. Do not run synchronization, crash, power-loss or disk stress experiments in this lesson.

## 9. Diagnosing file-access failures without unsafe experiments

Errors are information about a failed request, not reasons to bypass security or modify the system. The following Linux names are illustrative error categories; native Windows and library exceptions use different identifiers and may give different detail.

| Scenario | Possible cause/category | Safe response |
|---|---|---|
| Path cannot be opened | Missing object or path component (`ENOENT`), incorrect working directory | Verify known sandbox path and expected filename; do not search unrelated directories. |
| Intermediate component is a regular file | A directory was required (`ENOTDIR`) | Recheck the directory tree and path components. |
| Access denied | Permission or traversal denial (`EACCES`), other policy | Stop; record limitation. Do not elevate or broaden permissions. |
| Storage unavailable | Removed device, inaccessible filesystem, I/O error | Stop; use supplied example. No mounting, repair or raw disk access. |
| Too many open files | Per-process or system resource exhaustion (`EMFILE`, `ENFILE`) | Record the category; application engineers review resource ownership. No stress test. |
| Short read | Near EOF, interruption, resource behavior | Check actual count and context; do not presume corruption. |
| Partial write / disk full | Space or quota limitation (`ENOSPC`, `EDQUOT`), other I/O failure | Stop and protect existing data; no automatic retry or deleting unrelated files. |
| Invalid descriptor | Closed, stale or inappropriate reference (`EBADF`) | Do not reuse it; investigate lifecycle conceptually. |
| Seek unsupported | Nonseekable object (e.g., pipe, `ESPIPE`) | Use appropriate abstraction downstream; no live experiment. |
| Sharing violation (Windows) | Requested open conflicts with existing sharing constraints | Do not close another process's handles; stop and document. |
| Close reports error | Delayed I/O or other platform-dependent condition | Treat operation as not fully verified; do not claim durability. |

A successful open is only the first stage: later I/O can fail. The same apparent problem can have multiple causes; state a hypothesis and the evidence needed rather than treating an error as proof of one cause. For this module, ordinary learner observation is limited to known safe files and read-only tools. Never intentionally provoke disk full, descriptor exhaustion, unauthorized access or missing-device conditions.

## 10. Safe practical activity: paper simulation and read-only viewer

### 10.1 Workspace and stopping conditions

Follow [README.md](README.md)'s safety contract. Use a normal account, a private local writable non-synced folder on a stable filesystem, and a new unique sandbox for any actual activity. No work against the curriculum tree or existing projects; avoid personal data, network mounts and unknown links. Verify the actual path and available free space of at least 128 MiB; stop at security prompts, uncertain paths, unknown links, low-space warnings or unexpected behavior. Keep sample files at or below 1 MiB each and 4 MiB total dataset payload; workspace at most 32 MiB logical contents and 100 created files. One small foreground operation at a time, cancel normally if longer than 30 seconds. No installs, admin privileges, permission changes, write tests, process descriptor inspection, destructive operations or crash simulation.

No new fixture creation is required. If the already available trusted G inbox or organized dataset is not safely accessible, use the paper route. Do not prematurely perform the guided dataset organization lab. Use no code or command for this lesson; the table of API names is explanatory only.

### 10.2 Required paper activity

1. Draw the original descriptor diagram from Section 4.3 without copying it. Label the process, three FDs, two open descriptions and shared file ID.
2. Create the five byte cards and markers from Section 7.3. Record a prediction for each operation in the original worked trace before revealing the answer.
3. Repeat with `123456`, then choose an independent trace where one read reaches EOF and a duplicated descriptor shares a position. Verify by counting returned byte cards separately from offset arithmetic.
4. Use the mode table to classify read-only, overwrite, append, read/write and exclusive-create scenarios on paper. Predict whether existing content could be harmed.
5. Draw the lifecycle from open request through close and distinguish visibility from persistence. Give two plausible failure categories with safe responses.

### 10.3 Optional read-only inspection on one OS

Choose one route only; no advanced terminal or programming knowledge is required. Use a trusted small plain-text fixture, such as case G `notes.txt` in its inbox or `dataset/docs/notes.txt` if the organized dataset already exists in the safe case. Its reference contents are `G: café` followed by LF (UTF-8, no BOM, 9 B). Do not create or change the sample for this lesson. Confirm the actual file is a known regular file rather than a shortcut/link. Inspect via a built-in or already approved text viewer with read-only/preview functionality, not a spreadsheet or active-content processor.

| Platform | Example inspection route |
|---|---|
| Windows | File Explorer Properties for size; an already available plain-text read-only preview/viewer for trusted bytes. |
| macOS | Finder Get Info for size; Quick Look or trusted read-only text viewer. |
| Linux | File manager Properties for size and an already available plain-text read-only viewer. |

If no safe read-only viewer is available, do not use an editor that may autosave; use paper instead. No permission or configuration changes. Open only the selected synthetic text file, note its visible content and any reported exact logical size, then close the viewer normally without saving. If a save or elevation prompt appears, stop and cancel. Reading content can change access-time metadata, and a GUI application may maintain its own recent-items state; this is not a guarantee of zero OS-side changes. No inspection of internal descriptors or handles is needed.

The viewer may hide the final newline or show characters rather than bytes. Compare its observed text with the S reference. Do not claim actual descriptor numbers, offsets, mode flags, or durability from a visible preview. If exact size or encoding is unavailable, mark U. If no safe workspace exists, mark the optional observation U and complete the supplied paper example; the later live hash/restore gate is still mandatory.

### 10.4 Evidence worksheet (complete in private notes)

| Field | Your entry |
|---|---|
| Date and platform/route | ___ |
| Source fixture alias or paper case | ___ |
| Safe scope confirmed (or paper fallback reason) | ___ |
| S: known reference content and length | ___ |
| C: predicted bytes, counts and offsets | ___ |
| O: visible content / exact size if exposed | ___ |
| D/I: interpretation and reasoning | ___ |
| U: unexposed descriptor, OS offset or encoding | ___ |
| Error encountered and safe response | ___ |
| Independently redrawn architecture / trace alias | ___ |
| Remediation and re-test date / score | ___ |

Do not record private home paths, user or group names, device IDs, sensitive contents or actual unrelated process handles. Blank fields are not observed evidence. A calculated byte count does not become O because it matches an example.

## 11. Engineering relevance and trade-offs

| Engineering context | Why this lesson matters |
|---|---|
| Software and backend engineering | Reliable file upload/download code must manage open references, partial transfers and error paths. |
| Data engineering | Dataset loaders need a stable path contract, appropriate read modes, bounded reads and resource cleanup. |
| Distributed systems | Remote storage may present different visibility, sharing and error semantics; a local POSIX model is not a universal remote-storage guarantee. |
| DevOps, SRE and platform engineering | Leaked descriptors can degrade long-running services; operators diagnose resource pressure rather than changing access controls blindly. |
| ML and deep learning | Reading training samples, model weights and checkpoints depends on valid paths, correct bytes and lifecycle management. |
| MLOps and AI infrastructure | Checkpoint persistence and artifact publication need more than a successful write and close; downstream lessons introduce verified durability and integrity. |
| Generative AI and agentic systems | Tool-generated files and retrieved documents need bounded access and explicit permission, not arbitrary paths or uncontrolled file writes. |

### 11.1 Example: a dataset-loader design reasoning exercise

A future service opens a dataset for each incoming request and forgets to release it. Repeated requests accumulate references. Even if the file itself is small, the service can eventually hit descriptor or handle limits. A production design must establish resource ownership, close on both success and failure, bound simultaneous work and check transfer results. Later programming modules will teach language mechanisms for structured resource cleanup.

A second service opens the same file twice because two stages require different positions. Separate opens give independent position state in the ordinary POSIX model. A duplicated descriptor instead shares state; this may be intentional but can lead to surprising interactions when another reader advances it. Concurrency, locking and thread-safe design are deferred. A third service writes an output file using a truncating mode before it has validated its source. A failure after open can leave an empty or incomplete output. Choosing safe destinations, checking results and applying verified replacement patterns are future engineering requirements.

### 11.2 Trade-offs

| Choice | Benefit | Cost or limitation |
|---|---|---|
| Keep an open reference for repeated access | Avoid repeated full pathname lookup; maintain position | Consumes resources and may preserve access to an older object after a namespace change. |
| Separate independent opens | Independent position state | Additional kernel and library state; sharing constraints may apply. |
| Duplicate a descriptor | Share an existing open description where appropriate | Shared position can surprise callers; lifetime management matters. |
| Read-only access for inspection | Reduces accidental payload mutation | Does not prove content integrity or prevent every metadata side effect. |
| Buffered library abstraction | Convenient operations and potentially fewer native calls | Library position and OS position may differ; delayed output or errors are possible. |
| Explicit persistence policy | Helps meet defined durability requirements | Can add latency, complexity and hardware/filesystem dependencies; detailed policy belongs to later lessons. |

Keep the scope at conceptual reasoning: no C, Python or Windows API implementation, asynchronous I/O, direct I/O, syscall tracing, descriptor manipulation, lock programming, resource-limit tuning or kernel filesystem implementation.

## 12. Common mistakes and misconceptions

| Mistake | Correction |
|---|---|
| A path is an open file descriptor. | A path locates; an FD refers to an open state. |
| FD 42 means filesystem ID 42. | They belong to different identity scopes. Numeric equality is accidental. |
| Every process's FD 3 means the same file. | Descriptor values are process-scoped and can be reused. |
| Two opens of the same file must have a shared offset. | Independent opens normally have separate open descriptions. |
| A duplicated descriptor creates a second independent position. | It refers to the same open description in the POSIX-style model. |
| An offset is a byte already read. | It is the position for the applicable next operation. |
| Reading 4 B always advances by 4. | Advance by the actual successful transfer count. |
| A zero return always means permanent EOF. | Zero-length requests and other resource types require context; the regular-file example assumes positive request and stable contents. |
| Seek writes bytes. | Seek changes position; it does not by itself extend the file. |
| Write at offset 1 inserts bytes. | Ordinary binary writing overwrites bytes and can extend the file. |
| Opening in `w` is safe until the first write. | A common truncating mode can erase contents at open. |
| Read permission and requested access mode are identical. | Access policy and requested mode are distinct. |
| Close removes the file from the filesystem. | Close releases an open reference; name removal is different. |
| Close makes the bytes durable. | Additional synchronization and failure-model assumptions may be required. |
| A text character equals one byte. | Encoding and translation can change byte counts and positions. |
| A GUI preview proves the exact native handle and its offset. | Those fields are not established by a visible preview. Mark U. |

## 13. Independent practice questions

Work closed notes first. All cases are S or C, not executable instructions. Assume stable local binary regular files, successful operations returning all requested available bytes unless specified, no concurrent mutation, and Linux/POSIX-style semantics where relevant.

1. Explain pathname, file ID, FD, open file description and library object using one connected diagram.
2. Draw the original three-descriptor diagram. If X is at 4 and Y at 0, what are the positions seen by FD 3, FD 4 and FD 5?
3. Process B has FD 3. Can you conclude it refers to process A's file ID 42? Explain descriptor reuse after close.
4. Reproduce every step of the original `ABCDE` trace in Section 7 from memory, including the close step.
5. Stable `123456`: independently open X and Y at 0. Read 3 from X, read 2 from Y, seek X to 5, read 3 from X. Give returned bytes, counts and both offsets after each step.
6. For `ABCDE`, begin at offset 1 and request 3 B. Calculate remaining bytes, actual bytes under the full-available assumption and new offset.
7. For the same file, begin at offset 5 and request 2 B. Then compare with a request of 0 B at offset 1. Explain why the two zero returns have different meanings.
8. A read requests 10 B and successfully returns 4 B while at offset 7. Calculate the new offset. Can you infer the total file size from this alone?
9. In a six-byte file, with current offset 2, calculate independent seeks to beginning +4, current -1, end -2, and beginning +8. Does the last operation alone change size?
10. For `ABCDE`, predict the result, length and offset after a successful non-append binary write of `XY` at offset 2. Repeat for offset 4, treating each as a fresh input.
11. A request to write 9 B at offset 10 reports 5 B written successfully. Calculate the resulting position and the unconfirmed remainder. What should a learner do when seeing an incomplete result?
12. Classify the five access modes in Section 5: which is safest for inspecting an existing file, which can truncate immediately, which targets the end, which permits nontruncating read/write, and which rejects an already existing name in the Python example?
13. X is shared by FD 3 and FD 5; Y by FD 4 only. Close FD 3. What remains? If the final hard-link name of the underlying file has been removed in the POSIX-style model, does closing FD 3 alone necessarily reclaim its data?
14. Explain the difference between native Windows HANDLE, POSIX descriptor and library object. Why can a Windows open fail even if desired read access seems permitted?
15. Distinguish missing path, permission denial, resource exhaustion and partial write. Give a safe response for each. Should you elevate or intentionally reproduce resource exhaustion?
16. Draw the application-to-storage write path. Explain why a successful close is not proof of durable contents, and why no real crash test is appropriate here.
17. UTF-8 `Aé` without newline or BOM: how many code points and bytes? Why might a buffered text-reader position differ from the native byte position?
18. Complete the paper activity, and submit the sanitized worksheet for optional observation or supplied fallback. Mark any unknown native FD or offset explicitly U; explain why a visible text preview is not a native file-state inspection.

## 14. Answer key and remediation

1. A pathname identifies a route in the namespace. The OS establishes an FD referring to an open description, which refers to a filesystem object with scoped identity. A library object can wrap the FD and maintain additional state. A correct diagram labels all five without conflation.
2. FD 3 sees X offset 4, FD 4 sees Y offset 0, FD 5 sees X offset 4. Two descriptions, three descriptors, one underlying file identity. Duplicated FD 5 shares X.
3. No; FD numbers are scoped to a process's table. They may be reused after close, so an old integer is not permanent identity.
4. Initially X/Y = 0/0. Read X2 → `AB`, 2 B, X/Y = 2/0. Read Y1 → `A`, 1 B, 2/1. Seek X4 → 4/1. Read X4 → `E`, 1 B, 5/1. Read X again with positive count → 0 B, 5/1. FD5 sees X = 5. Close FD3 while FD5 remains → X survives at 5, Y at 1.
5. X read 3 → `123`, 3 B, X/Y = 3/0. Y read 2 → `12`, 2 B, 3/2. Seek X5 → 5/2. Read X3 → `6`, 1 B, 6/2. The final offset equals length, not index of the final byte.
6. Remaining `5 - 1 = 4 B`. Actual `min(3,4) = 3 B`, `BCD`, new offset `1 + 3 = 4`.
7. At offset 5, remaining 0, result 0 B and offset stays 5; positive request at stable EOF. A zero-byte request at offset 1 can return 0 even though four bytes remain; offset stays 1. It does not establish EOF.
8. New offset `7 + 4 = 11`. A short successful transfer can have reasons besides EOF; total size cannot be concluded from the count alone.
9. Positions: 4, `2 - 1 = 1`, `6 - 2 = 4`, 8. The last is beyond EOF, but seeking alone leaves length 6 B under the stated model.
10. At offset 2: `ABXYE`, length `max(5,2+2)=5 B`, offset 4. At offset 4: `ABCDXY`, length `max(5,4+2)=6 B`, offset 6. No insertion or shifting of the remaining original bytes.
11. Position `10 + 5 = 15`, unconfirmed remainder `9 - 5 = 4 B`. Do not claim completion or blindly retry. Record failure and stop; safe recovery is API- and state-dependent.
12. `r`, `w`, `a`, `r+`, `x`, respectively. `r+` permits writes even though it need not truncate at open. Do not execute the destructive-mode examples.
13. FD 5 still refers to X and FD 4 to Y. Releasing FD 3 alone cannot establish reclamation, because relevant references remain. Final name removal and final reference release are distinct.
14. Windows native HANDLE is an opaque OS reference; POSIX FD is a small process-scoped integer referring to an open description in the stated model; library object may add buffering and text decoding. A conflicting share mode, among other policies and resource constraints, can prevent open. Interfaces and errors differ.
15. Missing: verify known path; denial: stop and use fallback, no elevation; exhaustion: record category, no resource stress; partial write: protect baseline, record actual count and failure, do not assume completion. No unauthorized or destructive experiment.
16. Application buffer → OS cached pages → filesystem/storage I/O → device cache/media. Close can release resources and flush a library buffer, but persistence depends on documented synchronization scope and the storage/failure model. Real crash tests can threaten existing work and are prohibited here.
17. Two code points, three bytes (`41 C3 A9`). Buffering/read-ahead, decoding or newline translation can make library and OS positions differ; text positions are not necessarily raw byte counts.
18. Verify the learner's own architecture and trace, preflight or fallback reason, correct evidence labels and sanitized scope. No fabricated O measurements. Actual FD and offset are U when not exposed. Optional observation can be unavailable without invalidating the paper competency; later live core integrity/restore gates remain required.

**Remediation:** If Q1–3 or Q13–14 fail, redraw the reference graph and explicitly label scope and shared state. If Q4–11 fail, use byte cards, track actual transfer counts and check with a second arithmetic method. If Q12 or Q15–16 fail, revisit access modes, error categories and safety/durability distinctions before any further activity. If Q17–18 fail, review byte representation and evidence labels; do not guess a missing measurement. Solve a new variation after each correction rather than memorizing the key.

## 15. Mastery and completion criteria

Use the module's 0/1/2 system: 0 = unable or incorrect; 1 = partial or assisted; 2 = independent and correct. Score each required competency separately. The following checks operationalize the roadmap's Lesson 07 gate; they are instructional criteria, not professional certification. All must reach 2 before advancing. A paper route is acceptable for this lesson's practical reasoning, and does not waive later live hash and restore requirements.

| Required competency | Independent success condition | Score |
|---|---|---|
| Architecture and identity | Correctly draw path, library object, process FD/HANDLE concept, open state and underlying object; distinguish ID scopes. | ___ |
| Shared versus independent position | Reproduce original diagram and explain FD5 sharing X, FD4 independence, and reference release. | ___ |
| Original trace | All returned bytes, actual counts, offsets, EOF and close outcome correct. | ___ |
| Fresh offset exercise | Solve read, seek, partial read/write and EOF variation with independent check. | ___ |
| Access modes | Classify all five modes, recognize truncation and exclusive creation, choose safe read-only inspection. | ___ |
| Errors and lifetime | Explain failure categories, resource leaks, safe stop conditions and last-reference behavior with platform caveats. | ___ |
| Durability | Distinguish acceptance, visibility, resource release and persistent storage; no universal guarantee from close. | ___ |
| Safe evidence | Completed paper simulation and sanitized worksheet; actual observation or explicit supplied fallback; no invented output. | ___ |

- [ ] All eight competency scores are 2, with no unresolved safety or evidence violation.
- [ ] Original diagram and mode table can be reproduced and explained without the answer key.
- [ ] All required offset and EOF outcomes are correct, with assumptions stated.
- [ ] Independent exercises are corrected and a fresh variant has been solved where needed.
- [ ] Lesson notes contain a teach-back, mechanism diagram, calculation, evidence labels, errors, remediation and review dates.
- [ ] Formative questions 19–21 in [practice-questions.md](practice-questions.md) are scheduled after this lesson; the full formative and summative gates remain as stated in the module README.

Record a score only after performing the work. If a competency remains below 2, revisit it and retest with a new example. Do not advance on the basis of reading the document alone.

## 16. Learning summary and next lesson

A pathname is a way to locate a resource; a filesystem ID describes the underlying object in its applicable scope; an open reference represents access to that resource. In the Linux/POSIX-style model, independent opens have independent descriptions, while duplicated descriptors can share one description and offset. Windows HANDLEs provide analogous native references with distinct APIs and sharing rules. Library objects may add buffering and decoding. For ordinary binary sequential I/O, advance the position by the number of bytes actually transferred, not the number requested. Check errors, use read-only access for inspection, release resources, and do not mistake closing a file for durable storage.

After mastering this lesson, proceed to [08-file-permissions-ownership-and-access-control.md](08-file-permissions-ownership-and-access-control.md). Lesson 08 explains how ownership, permission bits and access-control policies determine whether a requested file operation is allowed. [Lesson 13](13-buffered-io-os-page-cache-and-flush-fsync-intuition.md) later develops buffering and synchronization. The module's guided laboratory and project remain separate: [Labs/README.md](Labs/README.md), [Projects/README.md](Projects/README.md), and [module-review-and-mastery-check.md](module-review-and-mastery-check.md).
