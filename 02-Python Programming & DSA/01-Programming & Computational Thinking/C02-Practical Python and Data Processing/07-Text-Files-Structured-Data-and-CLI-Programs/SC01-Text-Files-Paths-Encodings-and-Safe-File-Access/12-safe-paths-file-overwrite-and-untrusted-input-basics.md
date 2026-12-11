# 12 — Safe Paths, File Overwrite, and Untrusted Input Basics

**Discipline:** 02-Python Programming & DSA  
**Stage:** 01-Programming & Computational Thinking  
**Category:** C02-Practical Python and Data Processing  
**Module:** 07-Text-Files-Structured-Data-and-CLI-Programs  
**Subcategory:** SC01-Text-Files-Paths-Encodings-and-Safe-File-Access  
**File:** `12-safe-paths-file-overwrite-and-untrusted-input-basics.md`  
**Level:** Foundational → intermediate practical engineering  
**Teaching baseline:** Python 3.13, standard library only  
**Suggested study time:** 4–6 focused hours, including independent practice (estimate, not a deadline).

## 1. Purpose and learning outcomes

Imagine a data-processing utility that receives a filename from a configuration record and produces a report. The utility correctly reads UTF-8, transforms the data and writes a result. Yet a filename such as `../report.txt` could select a file outside the intended directory, a symbolic link could point somewhere unexpected, and opening a previously generated report in `w` mode could erase its contents before processing even begins. The data transformation may be correct while the application as a whole is unsafe.

The previous three lessons taught file objects, modes and context management; portable paths; and text encodings and line endings. This final SC01 lesson combines those foundations into a small, explicit file-access contract. The central engineering principle is that **a path supplied by a user describes a requested location; it does not authorize access to that location**. Likewise, permission from the operating system does not establish permission from the application or the data owner.

By the end you should independently be able to:

- Identify which parts of a file request are trusted configuration and which are untrusted values, and explain how trust is established.
- Define an allowlist for a simple portable filename; reject absolute paths, traversal components, separators, drive prefixes and invalid names before I/O.
- Explain lexical path checks, filesystem resolution, directory containment, symbolic links, hard links and Windows junctions at a foundational level.
- Check resolved containment using path components, not a textual prefix; explain why the check cannot make a mutable directory safe.
- Choose read-only input and exclusive output creation, demonstrate denied escape and denied overwrite, and preserve source and pre-existing destination bytes.
- Separate a missing input, invalid request, denied permission, existing output, malformed text and other I/O failures into meaningful error categories.
- Apply a small raw-byte input limit before decoding; distinguish a teaching limit from a complete resource-control system.
- Use securely created temporary resources with ordinary exception cleanup, and distinguish no-clobber output, staged authorized replacement and crash durability.
- Write and test a bounded, small-file utility inside a private workspace and explain all safety preconditions without claiming it is an adversarial filesystem sandbox.

## 2. Prerequisites, scope and learning sequence

| Prior knowledge | Entry capability | Revision if blocked |
|---|---|---|
| Computer Fundamentals: storage, filesystem, OS, terminal | Distinguish a directory, a file, a process and file permissions | Explain a relative path from a current working directory; review ordinary-user versus administrator privileges. |
| C01: strings, loops, sets, functions, conditions | Check characters, use membership, return or raise from a function | Implement a function that accepts only lowercase ASCII letters. |
| Module 06: validation, exceptions and cleanup | Validate explicitly, catch specific exceptions, use `with` | Revisit boundary validation (06.07) and file cleanup (06.05); demonstrate a missing file. |
| Module 07 File 01 | Choose `r`, `x`, `w`, `a`; close handles | Repeat the exclusive creation example using a private fixture. |
| Module 07 File 02 | Join `Path` components, resolve paths, distinguish lexical operations from I/O | Explain `Path.cwd()`, `.parent`, `.resolve()` and why a path is not a handle. |
| Module 07 File 05 | Explicit UTF-8, strict decode, LF/CRLF | Encode and decode `বাংলা`; predict byte versus character count. |

**Entry diagnostic (before coding):** Why is `open(name, 'w')` dangerous if `name` exists? Why is a successful `Path.exists()` check not permission to open? Does `'..'` always name a forbidden file, or is it a special path component? Is `len('é')` its UTF-8 byte length? Can `assert` enforce filename validation under `python -O`? Answers: truncation occurs at open; state and permissions can change and authorization is separate; a parent component; no (one code point, two UTF-8 bytes); no. Revisit the appropriate earlier lesson if any answer is uncertain.

### Scope ownership

We teach a deliberately narrow, single-component filename policy, stable private directories, bounded small text files, and publication semantics. We do not implement a public upload service, an adversarial multi-user filesystem sandbox, directory-descriptor traversal, race-free cross-platform access, filesystem transactions, full permission management, distributed coordination, encrypted storage or storage durability certification. Module 17 owns hardened secure Python coding; Module 14 owns filesystem utilities and portability in depth; Module 15 owns binary processing and archive safety; 07.10 owns streaming and large-file bounds. Module 09 owns testing infrastructure; `unittest` appears here only as a small verification tool. Module 18 owns production operations; Module 21 owns measured profiling. CSV/JSON/JSONL grammar and CLI parsing remain later lessons.

Study in sequence: predict a path operation → trace a request and its trust boundary → run controlled demonstrations → implement a policy → write a contract and negative tests → solve independent tasks → complete the mini-project → teach back the limitations. Do not equate reading with competence.

## 3. Environment and practical safety contract

```sh
python --version
python -c "import sys; print(sys.executable)"
```

Use a supported Python 3.13 patch release and ordinary user privileges. Substitute `python3` or `py -3.13` if that is your installed launcher. No external package, paid service or network connection is required. Save the eight complete code blocks D1–D8 as `demo01.py` through `demo08.py` in a learner-owned scratch folder, not the canonical curriculum directory. Save the test block as `test_demo08.py` alongside them. Commands such as `python demo01.py` assume this scratch folder is your working directory. Each runnable demonstration creates its own temporary workspace and uses only synthetic content. Do not pass your home directory, a real application directory, production logs, credentials, customer data, network share or another person's files to any helper.

The following restrictions apply to every exercise and mini-project in this file unless a tighter contract is stated:

- The root directory is created by the learner's program with `TemporaryDirectory`, under a trusted local temporary location. Its path and lifetime belong to the program, not the user request. On a shared or untrusted system, isolation and permissions need independent verification; use a trusted local environment for the labs.
- The workspace and its ancestors are stable for the duration of operations. No other writer (including another thread of the same program) modifies entries, permissions, links, or directories. Fixtures are regular files created by your program, except for the explicitly controlled link and directory test cases. Never apply the example helpers to a directory populated by an adversary.
- Synthetic input only, maximum 1,024 raw bytes per input, 1,024 bytes per output, at most 12 fixture files and 16 KiB total fixture content per run. These are learning budgets, not universal safe limits. Use at most a 1,025-byte fixture for the oversized-input test; it is an intentional one-byte exception. Stop and investigate a run that unexpectedly exceeds 30 seconds; this is a manual lab guideline, not a timeout implementation.
- No recursive deletion commands, manual permission changes to real directories, forced disk-full conditions, deliberate system crashes, real file disclosure, elevated privileges or concurrent attack experiments. Link demonstrations point only to synthetic files inside the same temporary workspace, but outside a designated child directory.
- A failed direct exclusive write can leave an incomplete file at the final name. Do not silently retry, truncate, or delete a pre-existing file. Inspect only your own scratch artifact, report the failure and use a new isolated run. A context manager is not a transaction.

Expected outputs are supplied to guide comparison. A printed `True` is not enough if the program never evaluated the intended condition. Record actual output and exceptions separately. Do not copy a transcript and claim to have executed it.

## 4. Mental model: paths, objects and authorization

### 4.1 A path is a request, not a file object

A filename is one directory entry name; a path is a sequence of components that identifies a possible location. A filesystem maps names to objects. An open file handle represents a resource the OS has opened. Path construction need not access the filesystem. Resolution and opening do access it, and can fail for different reasons. An open handle can remain attached to an object even when its pathname changes (exact behavior and sharing rules are platform-dependent).

```text
Untrusted request       Trusted application configuration
filename string         program-owned input/output roots
       |                            |
       +-----------> validate <-----+
                           |
                construct candidate path
                           |
          inspect/resolve (snapshot of filesystem)
                           |
                 open with intended mode
                           |
               read/write bounded content
                           |
                     close resource
                           |
              success or explicit failure
```

An input from a command-line argument, environment variable, CSV field, HTTP request, tool call, AI-generated instruction or uploaded filename should be treated as untrusted when it crosses an application boundary. Even an internal string may be derived from user-controlled data. Trust means there is an established reason to rely on its origin and constraints; it does not mean it can never be malformed. Configuration such as the program-owned root directory must also be established and validated by an authorized owner, not arbitrarily supplied by the request.

| Property | Meaning | Not equivalent to |
|---|---|---|
| Syntactically valid filename | Matches application rules | A file exists |
| Containment | Resolved location is within an intended directory at check time | Permission or proof of identity |
| Authorization | Policy permits this principal to perform this operation | OS account is technically capable |
| OS permission | Operating system permits a requested operation | Application authorization |
| Exclusive creation | A new entry is created only if the target name is not already present | Complete publication or durability |
| Data validity | Content satisfies the format and semantic contract | Path safety |

Think of an office with authorized rooms. A key that opens a room does not establish that a visitor may ask you to enter that room. The directory boundary is the set of rooms assigned to the application; the filename is the visitor's request, not the permission slip.

### 4.2 Path traversal and unexpected roots

Path traversal occurs when a supplied name is interpreted as a path capable of selecting objects beyond the intended directory boundary. The danger is not the characters themselves but their interpretation during path construction and resolution. `..` names a parent directory; `.` names the current directory; an absolute component can discard earlier components during joining. Different OS path grammars matter. On POSIX, a backslash is ordinarily a filename character, whereas Windows treats it as a separator. Windows also has drive-relative paths (`C:report.txt`), rooted paths, UNC network paths and reserved device names. A drive-relative path is not a normal absolute path and is not a safe simple filename either.

The safest learning approach is to avoid accepting a general-purpose path at all. If the feature only needs a report name, accept a report name. If a system needs a nested upload path, it needs a separate, carefully designed authorization and access policy; do not extend this example by relaxing the checks.

### D1 — Compare path grammars without touching the filesystem

```python
from pathlib import PurePosixPath, PureWindowsPath

base = PurePosixPath('/workspace/input')
print(base / 'report.txt')
print(base / '../report.txt')
print(base / '/other/report.txt')
for raw in ['report.txt', 'sub/report.txt', r'sub\report.txt',
            r'C:report.txt', r'C:\report.txt']:
    p = PurePosixPath(raw)
    w = PureWindowsPath(raw)
    print(repr(raw), len(p.parts), len(w.parts), bool(w.drive), w.is_absolute())
```

Expected output:

```text
/workspace/input/report.txt
/workspace/input/../report.txt
/other/report.txt
'report.txt' 1 1 False False
'sub/report.txt' 2 2 False False
'sub\\report.txt' 1 2 False False
'C:report.txt' 1 2 True False
'C:\\report.txt' 1 2 True True
```

The doubled backslashes in `repr` describe literal backslashes, not two characters in the original string. Pure paths compute path representations; the illustrative absolute paths in this example are never opened. Predict why rejecting only `Path(name).is_absolute()` would miss `C:report.txt`, path separators and traversal components. Rejecting only `..` would also miss absolute paths and links.

## 5. Designing a narrow portable filename contract

### 5.1 Allowlist rather than guessing or repairing

For this lesson, the application accepts a simple lowercase ASCII filename with an exact `.txt` extension. The stem (the part before the extension) must be 1–32 characters, begin with an ASCII lowercase letter, and contain only lowercase ASCII letters, ASCII digits, underscores and hyphens after that. Reject Windows reserved device stems `con`, `prn`, `aux`, `nul`, `com1`–`com9`, `lpt1`–`lpt9`. This conservative subset is a *business policy*, not a complete filesystem-name standard. It intentionally rejects many legitimate names, such as names written in Bengali, uppercase names and filenames containing spaces. Text **content** still supports Unicode. In a real multilingual system, store display names as metadata and use independently generated storage identifiers or a reviewed broader name policy.

The maximum length is 36 ASCII bytes (32 stem bytes plus four for `.txt`). No separator, colon, percent sign, embedded NUL, trailing dot/space, repeated extension or Unicode lookalike can pass the allowlist. The reserved-name check covers the relevant names within this alphabet; the policy excludes superscript digits and other Windows-specific forms by construction. It does not certify that a complete path is short enough or supported by every filesystem.

Do not implement validation by deleting `../`, stripping separators, calling `.name` to silently discard components, converting every string to lowercase, or repeatedly decoding it. These change the request and may turn an invalid request into a different valid file. Validate the final representation after any format decoding required by the interface; this lab accepts already-decoded Python strings and performs no URL decoding. A denylist of a few dangerous strings is usually less reliable than an explicit permitted grammar for a small feature.

### D2 — Implement the name policy

```python
from string import ascii_lowercase, digits

ALLOWED = set(ascii_lowercase + digits + '_-')
RESERVED = {'con', 'prn', 'aux', 'nul'} | {
    prefix + str(n) for prefix in ('com', 'lpt') for n in range(1, 10)
}


def validate_name(name):
    if not isinstance(name, str):
        raise TypeError('filename must be a string')
    if not 5 <= len(name) <= 36 or not name.endswith('.txt'):
        raise ValueError('invalid filename')
    stem = name[:-4]
    if stem[0] not in ascii_lowercase or stem in RESERVED:
        raise ValueError('invalid filename')
    if any(char not in ALLOWED for char in stem):
        raise ValueError('invalid filename')
    return name


if __name__ == '__main__':
    samples = ['report.txt', 'a_2-final.txt', 'a' * 32 + '.txt',
               '../report.txt', '/report.txt', r'folder\report.txt',
               'C:report.txt', 'con.txt', 'com9.txt', 'name.txt ',
               'বাংলা.txt', 'a\x00.txt', 'a' * 33 + '.txt', None]
    for sample in samples:
        try:
            validate_name(sample)
        except (TypeError, ValueError) as exc:
            print(type(exc).__name__)
        else:
            print('accepted')
```

Expected output (one line per sample):

```text
accepted
accepted
accepted
ValueError
ValueError
ValueError
ValueError
ValueError
ValueError
ValueError
ValueError
ValueError
ValueError
TypeError
```

**Walkthrough:** First reject unsupported types. The length and suffix check ensures a nonempty stem before indexing `stem[0]`. The first-letter restriction keeps the grammar simple. The remaining character check is equivalent to verifying every stem character against a set. The reserved set is constructed once from fixed constants. No filesystem operation occurs. The function returns the original validated string; it never repairs or normalizes it. All rejections use fixed messages, so external values are not echoed into diagnostics.

| Input | Expected | Reason |
|---|---|---|
| `a.txt` | Accept | Minimum valid stem |
| `a` repeated 32 times + `.txt` | Accept | Maximum valid stem |
| `a` repeated 33 times + `.txt` | Reject | Length limit |
| `folder/report.txt` | Reject | Nested path not supported |
| `report.TXT` | Reject | Exact extension policy |
| `nul.txt` | Reject | Reserved device stem |
| `report.txt.txt` | Reject | Period inside stem |
| `None` | Reject with `TypeError` | Not a string |

A common mistake is `str.isalnum()` without an ASCII restriction: it can accept non-ASCII letters/digits. Another is relying on an assertion that disappears under optimization. Use explicit conditions and exceptions.

## 6. Containment and filesystem resolution

### 6.1 Lexical checks versus actual resolution

`root / name` is a path construction operation. `Path.resolve(strict=True)` resolves links, makes a path absolute and requires the path to exist. `strict=False` permits missing suffix components, resolves as much as possible, and is useful when validating a prospective output. It is not proof that the destination is usable, that all failures have been eliminated, or that a future open will succeed. Actual I/O can still fail. `Path.is_relative_to(root)` compares path components; on its own it does not resolve links or interpret `..` as directory movement. Use it with resolved paths when checking a snapshot of directory containment. An exact string-prefix comparison is incorrect: `/work/data-old` starts with `/work/data` but is not a child of that directory.

### D3 — Observe lexical and resolved containment

```python
from pathlib import Path
from tempfile import TemporaryDirectory

with TemporaryDirectory() as tmp:
    base = Path(tmp).resolve(strict=True)
    root = base / 'data'
    root.mkdir()
    neighbor = base / 'data-old'
    neighbor.mkdir()
    candidate = neighbor / 'report.txt'
    print(str(candidate).startswith(str(root)))
    print(candidate.is_relative_to(root))
    lexical = root / '..' / 'data-old' / 'report.txt'
    print(lexical.is_relative_to(root))
    print(lexical.resolve().is_relative_to(root.resolve()))
    print((root / 'new.txt').resolve().is_relative_to(root.resolve()))
```

Expected output:

```text
True
False
True
False
True
```

All paths are created or computed inside a temporary directory. No neighboring file is read or written. The lexical `..` case starts with the root components and therefore passes a lexical containment check, but resolution reveals a different directory. The final case demonstrates a legitimate missing output path. Explain why neither containment check authorizes a write and why a new file might still fail to open (permissions, storage exhaustion, invalid full path, or a conflicting entry).

### 6.2 The contract for this lesson

Establish the trusted root first: the caller creates a private directory, retains control of its lifetime, and passes that root to a helper. Resolve the root with `strict=True` and check that it is a directory. Validate the requested name. Join the validated single component to the canonical root. Reject final-component symbolic links, including dangling links, and Windows junctions where detectable. Resolve the candidate and compare components with the resolved root. Do not return the resolved path as a replacement for an untrusted name; return the original candidate beneath the established root so an exclusive create does not accidentally redirect to a resolved target.

The validation and resolution are useful defense-in-depth against mistakes and existing unsafe entries, but are **not** a sandbox for attacker-controlled directories. The private, stable workspace precondition is an essential part of the contract, not an optional detail.

## 7. Symbolic links, other aliases and time-of-check/time-of-use

### 7.1 What a symbolic link does

A symbolic link is a directory entry that points to another path. Many normal file operations follow links. A dangling link points to a target that is absent. A path may look like a child of a directory while its resolved target is elsewhere. A directory link or Windows junction can redirect traversal of later components. A hard link is different: two directory entries refer to the same file object; resolving the pathname does not reveal all other names. Mount points and other filesystem mechanisms can also cross administrative boundaries.

```text
private temporary workspace (authorized lab)
├── input/                  intended input root
│   └── alias.txt ----------+
└── sibling/                outside input root, inside lab
    └── marker.txt <--------+
```

Checking `.exists()` alone can miss a dangling link because it checks the target; `.is_symlink()` can identify the link itself. `stat()` generally follows links; `lstat()` inspects the final entry without following a symbolic link. `Path.is_junction()` is available in Python 3.12+; it is always false on non-Windows platforms. In this lab we reject these entries and rely on trusted roots. We do not try to enumerate every kind of reparse point or mounted object.

### D4 — Inspect links without opening their targets through the links

```python
from pathlib import Path
from tempfile import TemporaryDirectory

with TemporaryDirectory() as tmp:
    base = Path(tmp).resolve(strict=True)
    root = base / 'input'
    root.mkdir()
    sibling = base / 'sibling'
    sibling.mkdir()
    marker = sibling / 'marker.txt'
    marker.write_bytes(b'keep\n')
    link = root / 'alias.txt'
    dangling = root / 'dangling.txt'
    try:
        link.symlink_to(marker)
        dangling.symlink_to(sibling / 'absent.txt')
    except (OSError, NotImplementedError):
        print('SKIP: symbolic links unavailable in this environment')
    else:
        print(link.is_symlink(), link.is_relative_to(root))
        print(link.resolve().is_relative_to(root))
        print(dangling.is_symlink(), dangling.exists())
        print(marker.read_bytes() == b'keep\n')
```

Expected on a system that permits these synthetic links:

```text
True True
False
True False
True
```

Otherwise the explicit `SKIP` line is expected; do not change privileges to force the test. The example only inspects link metadata and reads the known marker by its trusted path. It never follows the link to read or modify a file. Python may need additional platform permissions or filesystem support to create links on Windows; a skipped example is not evidence of link protection.

### 7.2 Why a check cannot guarantee a future open

TOCTOU means time-of-check to time-of-use. The program inspects an entry at T1 and uses a name at T3, but a different process or thread can change the directory at T2.

```text
T1: inspect name and resolve -> apparently acceptable
T2: filesystem state changes -> old observation no longer valid
T3: open by pathname -> OS resolves the name in the new state
```

This is a conceptual timeline, not an attack exercise. Even repeated checks or reducing the time gap cannot eliminate the gap. `exists()` followed by `open(..., 'w')` is especially dangerous: a file can appear between the two operations. Exclusive creation moves the existence decision into the opening operation. It protects the final-name creation operation on a filesystem honoring exclusive creation, but does not secure a mutable parent directory or guarantee identity of an input. Similarly, checking a path then calling `resolve()` or `stat()` does not freeze the directory tree.

**Engineering boundary:** For hostile shared directories, prefer an architecture that avoids exposing mutable paths to untrusted parties (service-owned storage, generated identifiers, separate privileges, isolated workers). Platform-specific directory handles and no-follow/open flags, identity validation, and concurrency controls may be appropriate in later security modules; availability and semantics vary and the complete design must be reviewed for all path components. Simply adding one low-level flag or checking `is_symlink()` is not a universal solution. Do not use this lesson's helper as a public upload or multi-tenant authorization boundary.

## 8. File modes, overwrite policy and operating-system permissions

### 8.1 Select mode according to the contract

| Mode/API | Behavior | Appropriate use |
|---|---|---|
| `r`, `rb` | Open existing file for reading; absent input fails | Source data, read-only analysis |
| `x`, `xb` | Create new file exclusively; conflicting name fails | New reports, exports, immutable artifacts |
| `w`, `wb` | Create or truncate an existing file on successful open | Only deliberately authorized destructive writes; not this default |
| `a`, `ab` | Open for append or create | Authorized append-only semantics at application level; not automatic concurrency safety |
| `r+` | Read/write existing content | Deliberate in-place mutation; not safe default |
| `Path.write_text`, `Path.write_bytes` | Write, normally replacing existing contents | Tiny trusted fixture setup only in this lesson |
| `os.replace` | Publish by replacing destination when permitted | Explicitly authorized staged replacement, not no-clobber |

`w` can truncate before the first call to `write`. `x` does not require an `exists()` check before opening. A duplicate is an ordinary outcome that the caller can report; it is not a reason to downgrade to `w`. `a` is not a backup or transactional append. If the same file is reachable by multiple names, mode `w` may damage an object shared with other paths. Never write to an input handle. Keep input and output roles separate even if both contain text.

### D5 — Prove no-clobber by inspecting exact bytes

```python
from pathlib import Path
from tempfile import TemporaryDirectory

with TemporaryDirectory() as tmp:
    target = Path(tmp) / 'report.txt'
    with target.open('x', encoding='utf-8', newline='\n') as handle:
        handle.write('original\n')
    before = target.read_bytes()
    try:
        with target.open('x', encoding='utf-8', newline='\n') as handle:
            handle.write('replacement\n')
    except FileExistsError:
        print('duplicate refused')
    print(target.read_bytes() == before)
    print(repr(target.read_bytes()))
```

Expected:

```text
duplicate refused
True
b'original\n'
```

Notice that the second context never acquires a file handle if opening fails. The exception is handled around the whole context. Compare bytes after the operation rather than trusting the exception alone. Do not run the same experiment on real reports.

### 8.2 Permissions and least privilege

On POSIX-like systems, file read/write permissions and directory permissions serve different purposes. Directory search (execute) permission is required for path lookup, directory write and search permissions commonly govern adding/removing names, and ownership, ACLs, sticky bits, mount options and other controls can affect the result. A read-only file may still be replaceable if directory policy permits it. Windows uses security descriptors, access-control lists and sharing semantics; an open file can prevent rename or deletion. Exact rules depend on filesystem, OS and policy. Do not assume that `chmod` on a file makes its directory safe or that an administrator account represents a normal user.

An OS denial commonly raises `PermissionError`, a subclass of `OSError`. Other `OSError` subclasses or error codes can arise depending on the operation and platform. Use least privilege: a processing task should be able to read only authorized source areas and write only authorized outputs. The program should not ask for administrator rights when a file open fails. `os.access()` or metadata inspection is not a substitute for attempting the intended operation and handling the result; permissions or identity can change between inspection and use. An application-level rejection such as `ValueError('filename not allowed')` is distinct from OS denial. Use stable error categories externally; do not disclose sensitive absolute paths or raw exception strings to arbitrary users.

## 9. Temporary resources, partial output and publication

A temporary resource is short-lived storage with a defined owner. `TemporaryDirectory()` creates a unique directory and normally removes it and its contents when the context exits. `TemporaryFile()` is convenient for unnamed or implementation-dependent temporary storage; do not assume it has a reusable path. `NamedTemporaryFile()` has a name but reopening or deleting it while open can differ between OSes. Lower-level `mkstemp()` returns an open OS descriptor and a pathname and requires explicit close and deletion; defer its use to Module 14. Do not use the deprecated `tempfile.mktemp()` pattern (select a name without reserving it). Do not build predictable temporary paths in a shared directory. Context managers help with ordinary exit and exceptions; cleanup can fail, and forced termination may leave artifacts. Never ignore a cleanup error just to claim success.

### 9.1 Closing is not rollback

A direct `x` write protects an existing destination from being overwritten, but readers may see a newly created empty/partial file before the write finishes. A later write, flush or close can fail. Validate everything you can before opening, keep the result invisible to consumers by workflow when using direct creation, and document what happens to incomplete output. An exclusive create is not a guarantee of exactly-once processing or atomic file content publication.

### D6 — Controlled failure and ordinary temporary cleanup

```python
from pathlib import Path
from tempfile import TemporaryDirectory

with TemporaryDirectory() as tmp:
    root = Path(tmp)
    target = root / 'partial.txt'
    try:
        with target.open('x', encoding='utf-8', newline='\n') as handle:
            handle.write('first part\n')
            raise RuntimeError('synthetic processing failure')
    except RuntimeError:
        print('failed')
    print(handle.closed)
    print(target.read_bytes() == b'first part\n')
print(root.exists())
```

Expected:

```text
failed
True
True
False
```

This deliberately raises an ordinary exception *after* a successful write. The context closes the handle, but the bytes remain until the temporary directory is cleaned up. A genuine I/O failure might leave a different amount of data; this is not a disk-failure simulation or a general guarantee about partial bytes. Never infer that a file is complete merely because it exists or was closed.

### 9.2 Staging and authorized replacement

When replacement is explicitly authorized, produce a complete file at a temporary location on the same filesystem, close it successfully, validate the staged contents as appropriate, and publish to the known destination with `os.replace`. When successful, rename is atomic under the documented contract (POSIX requires atomicity): observers resolving the final pathname see the previous or new entry, not a sequence of in-place writes. Already open handles and concurrent writers have separate semantics. On Windows, sharing rules can prevent replacement. Cross-filesystem replacement can fail. A staged file may have different permissions/ownership or metadata than the old file; publication policies need to account for this.

| Requirement | Direct exclusive create | Staged authorized replacement |
|---|---|---|
| Must not clobber existing output | Yes, for final name on supported filesystem | No: replacement explicitly allows clobbering |
| Final name hidden until complete content | No | Staged content is closed before final rename |
| Failed preparation preserves old target | Existing target not opened for write | Yes, before publication under lab assumptions |
| Survives sudden power loss | Not guaranteed | Not guaranteed by rename alone |
| Need for staging storage | No separate staging copy | Additional temporary space on same filesystem |

No-overwrite **and** atomic publication require a suitable no-replace publication primitive or a storage design with equivalent guarantees; `if not dst.exists(): os.replace(...)` is not that primitive. Do not silently substitute `os.rename` as a portable no-clobber operation (platform semantics differ). In the module CSV project, keep no-overwrite publication as a separate acceptance requirement; the production design must reconcile it with staged output. For learning, the direct exclusive-create utility is not an implementation of a complete atomic-publish protocol. Durability is different again: Python buffer flushing, OS page cache, filesystem journaling and storage caches are distinct. `os.fsync` can request synchronization of a file descriptor, but full crash persistence can require directory metadata synchronization and platform/storage-specific protocols. No durability guarantee or crash experiment is provided here.

### D7 — Separate replacement authorization from preparation

```python
import os
from pathlib import Path
from tempfile import TemporaryDirectory


def publish_authorized_report(root, payload, fail_before_publish=False):
    # Fixed, trusted report; NOT a user-controlled path or general replacement API.
    target = root / 'report.txt'
    with TemporaryDirectory(dir=root) as stage:
        staged = Path(stage) / 'prepared.txt'
        with staged.open('xb') as handle:
            handle.write(payload)
        if staged.read_bytes() != payload:
            raise OSError('staged verification failed')
        if fail_before_publish:
            raise RuntimeError('synthetic preparation failure')
        os.replace(staged, target)


if __name__ == '__main__':
    with TemporaryDirectory() as tmp:
        root = Path(tmp).resolve(strict=True)
        target = root / 'report.txt'
        with target.open('xb') as handle:
            handle.write(b'old\n')
        try:
            publish_authorized_report(root, b'new\n', fail_before_publish=True)
        except RuntimeError:
            print('preparation failed')
        print(target.read_bytes() == b'old\n')
        print(sorted(p.name for p in root.iterdir()))
        publish_authorized_report(root, b'new\n')
        print(target.read_bytes() == b'new\n')
        print(sorted(p.name for p in root.iterdir()))
```

Expected:

```text
preparation failed
True
['report.txt']
True
['report.txt']
```

The target is a fixed synthetic report created and owned by the same code; both its replacement and temporary cleanup are explicitly authorized within the demonstration. The input payloads are small trusted bytes. Do not expose this function to user-controlled root or target arguments. Its injected failure occurs before the rename, not during a disk operation. If replacement succeeds but later cleanup fails, the report may already have been published; do not describe every subsequent exception as proof that the old file remains. No file outside the temporary directory is modified.

## 10. Guided engineering demonstration — bounded safe text copy

We will design a small utility that reads an authorized source file from a program-owned input directory, strictly decodes UTF-8, normalizes CRLF/CR to LF, and creates a new output file under a separately owned output directory. This joins Files 01, 02 and 05, and applies Module 06 boundary validation. It is a **private stable-workspace example**, not a general-purpose public upload handler.

### 10.1 Define the contract before implementation

| Dimension | Requirement |
|---|---|
| Roots | Caller creates and controls two distinct directories inside its temporary workspace; no other writer or untrusted entry creation; root paths themselves are trusted configuration. |
| Names | `validate_name` policy from D2 applies to both names. Only one component, exact lowercase `.txt`. |
| Entry type | Reject final symbolic links and detectable junctions; input must be a regular file, with one hard-link name in this lab; input root and ancestors stable. |
| Input | At most 1,024 raw bytes, strict UTF-8, no BOM removal; an empty file is allowed. |
| Processing | Convert CRLF to LF, then remaining CR to LF; preserve other code points and whether a final terminator exists (CR is treated as a terminator). No Unicode normalization or trim. |
| Output | UTF-8 encoded bytes, at most 1,024; create only with `xb`; no pre-check used to authorize overwriting; no append. |
| Return value | Number of output bytes written, only after successful context exit. |
| Failure | Propagate useful exception type; no success return if open/read/validation/write/close fails; duplicate leaves existing bytes unchanged. |
| Publication | Direct no-clobber creation, not atomic content publication. An incomplete new output may remain on I/O failure. The caller does not mark it accepted. |
| Source preservation | Source opened only in `rb`; successful or rejected requests must not alter it. |

The byte bound matters. `read(1024)` on a text stream counts characters, not raw bytes. Instead, request at most 1,025 bytes in binary mode and reject a result longer than 1,024. Buffered I/O can have internal read-ahead; this is a bound on returned payload and on the amount decoded, not on every kernel read, disk use or wall-clock time. We use this simple binary-mode preview only to enforce a raw byte contract; advanced stream decoding belongs to Module 15. A small size limit does not protect against arbitrary devices, concurrent modification, blocked remote I/O, or many repeated requests.

### D8 — Complete implementation (save as `demo08.py`)

```python
from pathlib import Path
from string import ascii_lowercase, digits
from tempfile import TemporaryDirectory
import stat

MAX_BYTES = 1024
ALLOWED = set(ascii_lowercase + digits + '_-')
RESERVED = {'con', 'prn', 'aux', 'nul'} | {
    prefix + str(n) for prefix in ('com', 'lpt') for n in range(1, 10)
}


def validate_name(name):
    if not isinstance(name, str):
        raise TypeError('filename must be a string')
    if not 5 <= len(name) <= 36 or not name.endswith('.txt'):
        raise ValueError('invalid filename')
    stem = name[:-4]
    if stem[0] not in ascii_lowercase or stem in RESERVED:
        raise ValueError('invalid filename')
    if any(char not in ALLOWED for char in stem):
        raise ValueError('invalid filename')
    return name


def candidate_path(root, name):
    """For a trusted, private, stable root only; not race-free."""
    name = validate_name(name)
    root = Path(root).resolve(strict=True)
    if not root.is_dir():
        raise NotADirectoryError('configured root is not a directory')
    candidate = root / name
    if candidate.is_symlink() or candidate.is_junction():
        raise ValueError('linked entry is not allowed')
    if not candidate.resolve(strict=False).is_relative_to(root):
        raise ValueError('path outside configured root')
    return candidate


def read_small_text(root, name):
    source = candidate_path(root, name)
    info = source.lstat()
    if not stat.S_ISREG(info.st_mode) or info.st_nlink != 1:
        raise ValueError('input must be a regular single-link file')
    with source.open('rb') as handle:
        raw = handle.read(MAX_BYTES + 1)
    if len(raw) > MAX_BYTES:
        raise ValueError('input exceeds byte limit')
    return raw.decode('utf-8', errors='strict')


def write_new_text(root, name, text):
    target = candidate_path(root, name)
    if not isinstance(text, str):
        raise TypeError('output must be text')
    # A UTF-8 code point takes at least one byte when validly encoded.
    # Reject clearly oversized text before making a second large object.
    if len(text) > MAX_BYTES:
        raise ValueError('output exceeds byte limit')
    payload = text.encode('utf-8', errors='strict')
    if len(payload) > MAX_BYTES:
        raise ValueError('output exceeds byte limit')
    with target.open('xb') as handle:
        count = handle.write(payload)
        if count != len(payload):
            raise OSError('incomplete write')
    return count


def copy_normalized_text(input_root, input_name, output_root, output_name):
    # Validate both requested names before reading source data.
    validate_name(input_name)
    validate_name(output_name)
    if Path(input_root).resolve(strict=True) == Path(output_root).resolve(strict=True):
        raise ValueError('input and output roots must differ')
    text = read_small_text(input_root, input_name)
    normalized = text.replace('\r\n', '\n').replace('\r', '\n')
    return write_new_text(output_root, output_name, normalized)


if __name__ == '__main__':
    with TemporaryDirectory() as tmp:
        workspace = Path(tmp).resolve(strict=True)
        inputs = workspace / 'input'
        outputs = workspace / 'output'
        inputs.mkdir()
        outputs.mkdir()
        source = inputs / 'note.txt'
        original = 'বাংলা\r\nA\rB'.encode('utf-8')
        with source.open('xb') as handle:
            handle.write(original)
        count = copy_normalized_text(inputs, 'note.txt', outputs, 'report.txt')
        result = outputs / 'report.txt'
        print('written:', count)
        print(ascii(result.read_text(encoding='utf-8')))
        try:
            copy_normalized_text(inputs, 'note.txt', outputs, 'report.txt')
        except FileExistsError:
            print('duplicate refused')
        try:
            copy_normalized_text(inputs, 'note.txt', outputs, '../escape.txt')
        except ValueError:
            print('escape refused')
        print(source.read_bytes() == original)
        print(sorted(p.name for p in outputs.iterdir()))
        print((workspace / 'escape.txt').exists())
```

Expected:

```text
written: 19
'\u09ac\u09be\u0982\u09b2\u09be\nA\nB'
duplicate refused
escape refused
True
['report.txt']
False
```

### 10.2 Walk through the implementation

1. **`validate_name`:** Pure policy function. Both requested names are checked before source reading. `TypeError` means the caller violated the API type contract; `ValueError` means the value fails the domain policy. The fixed allowlist is repeated from D2 so D8 can run independently.
2. **`candidate_path`:** Convert the trusted root to an absolute resolved path and verify directory type. Validate the single requested component, reject final link/junction entries and inspect resolved containment. Return a `Path` representing the candidate under the root. Do not accept the root from a request. The function is not an authorization service, a lock or a race-free open.
3. **`read_small_text`:** `lstat` inspects the final entry. `stat.S_ISREG(info.st_mode)` asks whether the entry is a regular file; the narrow single-link rule rejects known multiple hard-link names. This additional policy is not proof of the origin or identity of a file. There is still a gap between inspecting the entry and opening it. Within the stable workspace precondition, it avoids reading directories or special files. `FileNotFoundError` from `lstat` is allowed to propagate. Read at most 1,025 returned bytes and close before checking the limit and decoding; on invalid input no output is opened.
4. **Normalization:** Replace CRLF first, then CR, so `\r\n` becomes one LF, not two. This is a deliberate format transformation and not the same as stripping whitespace or removing a BOM. Empty input remains empty; no new trailing newline is invented.
5. **`write_new_text`:** Validate the destination name and path. Validate type and length, then encode with strict UTF-8 before opening. A valid Unicode code point needs at least one UTF-8 byte, so rejecting strings longer than 1,024 code points is a valid early rejection; shorter strings may still exceed the byte bound. `xb` prevents an existing entry from being opened for overwrite. The check on the write count plus context exit is not a durability guarantee; failures from either write or close propagate. The code does not delete partial results because it does not own a safe publication/cleanup protocol for arbitrary callers.
6. **Top-level orchestration:** Input/output roots must differ by resolved path in this lab. This check is not a proof of disjoint file identities, e.g., bind mounts, aliases or nested roots; the separate caller-created directory contract is essential. The two read/write helpers independently validate names, so direct calls also enforce the narrow rules. `if __name__ == '__main__'` means importing the module for tests does not execute its demonstration (a preview of Module 08). No broad exception handler pretends that an unexpected error means success.

### 10.3 Dry run and byte calculation

`বাংলা` contains five code points in this exact literal: U+09AC, U+09BE, U+0982, U+09B2, U+09BE. Each encodes to three UTF-8 bytes. The original has 15 Bengali bytes + two CRLF bytes + one `A` + one CR + one `B` = 20 bytes. Normalization removes one byte by replacing CRLF with LF and changes CR to LF without changing its size. Result: 19 bytes. This count is not a count of user-perceived characters.

| Step | Input/result | Resource state |
|---|---|---|
| Validate names | `note.txt`, `report.txt` accepted | No handles open |
| Inspect/read | 20 raw bytes | Read handle open only within context |
| Decode | UTF-8 string with CRLF and CR | Read handle closed |
| Transform/encode | 19 output bytes | No handles open |
| Create/write | `report.txt` newly created | Output handle open only within context |
| Close/return | integer 19 | Both handles closed |
| Retry same output | `FileExistsError` | Existing report not opened for writing |
| Attempt escape | `ValueError` before file I/O | No escape file created |

A source read may succeed and a later output creation fail. That is still a failed copy, not a successful copy with a warning. For any interface that exposes these operations to users, distinguish failure before publication, direct partial output, successful publication and cleanup failure after publication. Do not infer a failed operation's complete state solely from an exception class.

## 11. Error contracts, debugging and troubleshooting

| Observation / exception | Likely layer | Safe next step |
|---|---|---|
| `TypeError` | Invalid API argument type | Fix caller contract; do not coerce arbitrary objects to paths. |
| `ValueError` (fixed policy message) | Filename, linked entry, nonregular input, byte limit or root-role policy | Reject request; identify field/category without echoing raw values. |
| `UnicodeDecodeError` | Source bytes do not satisfy UTF-8 contract | Reject input; investigate documented source encoding using synthetic fixture. |
| `UnicodeEncodeError` | Invalid text for strict UTF-8 (e.g. isolated surrogate) | Reject before opening output. |
| `FileNotFoundError` | Missing source/root or changed path | Report missing authorized input or misconfiguration; don't search arbitrary locations. |
| `FileExistsError` | Exclusive output already present (on supported filesystem) | Refuse overwrite; use an authorized new name or separate approved replacement workflow. |
| `PermissionError` | OS denied operation | Check ownership, directory policy and account in authorized environment; don't elevate privileges. |
| `NotADirectoryError`, `IsADirectoryError` | Wrong kind of path component/entry | Check trusted configuration and actual filesystem object. |
| Other `OSError` | Storage, name resolution, sharing, I/O, etc. | Fail with a diagnostic category; investigate locally; retry only after determining safety. |

Specific exceptions are subclasses of broader ones. Catch `UnicodeDecodeError` before `ValueError` if you need distinct diagnostics, because `UnicodeDecodeError` inherits from `UnicodeError`, which inherits from `ValueError`. Catch `PermissionError`, `FileNotFoundError`, and `FileExistsError` before `OSError`. Avoid handling `Exception` and returning a success count. Treat a permission error as a real failure; a broad fallback to a writable directory violates the output policy.

**Debugging workflow:** First reproduce using fresh synthetic data. Record the requested operation (read, create, replace), expected policy, fixed field label, error type and whether any new output was created. Inspect the trusted root and input/output roles, compare exact bytes to the fixture oracle, and reduce the case to the smallest operation that fails. Do not log user filenames unescaped or disclose absolute paths, data payloads, credentials or traceback internals to untrusted callers; use authorized local diagnostics as appropriate. Fix the root cause, rerun the negative case and the normal case. If the failure occurs after a write begins, mark the result incomplete and do not overwrite or delete unknown existing data. The learner can restart the entire temporary workspace instead.

### Common misconceptions

| Incorrect claim | Correction |
|---|---|
| `Path(name).name` makes any input safe | It discards request components and may select a different file; reject invalid requests. |
| A filename ending `.txt` is valid UTF-8 | Extension does not establish content or trust; decode explicitly and validate content. |
| `.resolve()` prevents all path attacks | Resolution is a snapshot; directory state, hard links, mount points and permissions matter. |
| `str(path).startswith(str(root))` proves containment | Use path components after resolution; prefix collisions are possible. |
| `exists()` then `w` is safe | A race or stale check can lead to truncation; use `x` for no-clobber. |
| If `x` fails, fall back to `w` | This defeats the requested no-overwrite policy. |
| `with` rolls back writes on exceptions | It closes the resource; already written data may remain. |
| `os.replace()` refuses an existing target | It deliberately permits replacement; use only with explicit authorization. |
| `os.replace()` guarantees crash survival | Atomic rename and durability are different properties. |
| If one negative test passes, the system is secure | Tests demonstrate behavior within specific assumptions, not proof against all attacks. |

## 12. Automated verification — normal, boundary and negative cases

We will use `unittest` as a minimal framework preview. A test case is executable evidence of an expected behavior. `setUp` creates a new workspace for every test; `addCleanup` registers its cleanup even if the test later fails. `assertEqual` and `assertRaises` are test methods, not production validation. `subTest` checks several cases independently within one test. Conditional skips for unavailable links are visible and must not be counted as successful link tests.

Save the following standalone test module as `test_demo08.py` next to `demo08.py`. Do not alter D8 to make a test pass by weakening the contract. The tests include D7 only via an independent demonstration transcript, not by importing a second lesson file.

```python
import unittest
from pathlib import Path
from tempfile import TemporaryDirectory
from demo08 import (MAX_BYTES, validate_name, candidate_path,
                    read_small_text, write_new_text, copy_normalized_text)


class SafeTextTests(unittest.TestCase):
    def setUp(self):
        temp = TemporaryDirectory()
        self.addCleanup(temp.cleanup)
        self.base = Path(temp.name).resolve(strict=True)
        self.inputs = self.base / 'input'
        self.outputs = self.base / 'output'
        self.inputs.mkdir()
        self.outputs.mkdir()
        self.source = self.inputs / 'note.txt'
        self.original = 'বাংলা\r\nA\rB'.encode('utf-8')
        self.source.write_bytes(self.original)  # owned fixture setup only

    def copy(self, source='note.txt', target='report.txt'):
        return copy_normalized_text(self.inputs, source, self.outputs, target)

    def assert_no_output(self):
        self.assertEqual(list(self.outputs.iterdir()), [])

    def test_valid_copy_and_source_preservation(self):
        expected = 'বাংলা\nA\nB'.encode('utf-8')
        self.assertEqual(self.copy(), 19)
        self.assertEqual((self.outputs / 'report.txt').read_bytes(), expected)
        self.assertEqual(self.source.read_bytes(), self.original)

    def test_filename_boundaries(self):
        for name in ('a.txt', 'a_2-final.txt', 'a' * 32 + '.txt'):
            with self.subTest(name=name):
                self.assertEqual(validate_name(name), name)
        with self.assertRaises(ValueError):
            validate_name('a' * 33 + '.txt')
        with self.assertRaises(TypeError):
            validate_name(None)

    def test_invalid_names(self):
        for name in ('', '.', '..', '.txt', '1a.txt', 'a.TXT',
                     'a.txt.txt', 'a.txt ', 'con.txt', 'lpt9.txt',
                     'বাংলা.txt', 'a\x00.txt', 'a%2f.txt'):
            with self.subTest(name=name):
                with self.assertRaises(ValueError):
                    validate_name(name)
        self.assert_no_output()

    def test_escape_requests(self):
        marker = self.base / 'marker.txt'
        marker.write_bytes(b'keep\n')
        for name in ('../marker.txt', str(marker), r'..\marker.txt',
                     'C:marker.txt', 'sub/marker.txt', r'\marker.txt'):
            with self.subTest(name=name):
                with self.assertRaises(ValueError):
                    self.copy(target=name)
                with self.assertRaises(ValueError):
                    self.copy(source=name)
        self.assert_no_output()
        self.assertEqual(marker.read_bytes(), b'keep\n')
        self.assertEqual(self.source.read_bytes(), self.original)

    def test_duplicate_refused(self):
        target = self.outputs / 'report.txt'
        target.write_bytes(b'old report\n')
        with self.assertRaises(FileExistsError):
            self.copy()
        self.assertEqual(target.read_bytes(), b'old report\n')
        self.assertEqual(self.source.read_bytes(), self.original)

    def test_missing_source(self):
        with self.assertRaises(FileNotFoundError):
            self.copy(source='absent.txt')
        self.assert_no_output()

    def test_invalid_root(self):
        with self.assertRaises(FileNotFoundError):
            candidate_path(self.base / 'missing', 'a.txt')
        with self.assertRaises(NotADirectoryError):
            candidate_path(self.source, 'a.txt')
        self.assert_no_output()

    def test_directory_is_not_input(self):
        (self.inputs / 'folder.txt').mkdir()
        with self.assertRaises(ValueError):
            self.copy(source='folder.txt')
        self.assert_no_output()

    def test_empty_input(self):
        self.source.write_bytes(b'')  # owned fixture setup
        self.assertEqual(self.copy(), 0)
        self.assertEqual((self.outputs / 'report.txt').read_bytes(), b'')

    def test_exact_raw_limit(self):
        self.source.write_bytes(b'a' * MAX_BYTES)
        self.assertEqual(self.copy(), MAX_BYTES)
        self.assertEqual((self.outputs / 'report.txt').read_bytes(), b'a' * MAX_BYTES)

    def test_oversized_input(self):
        # Normalization would shrink this oversized source enough to fit the
        # output budget. The raw input limit must still reject it first.
        raw = b'\r\n' * (MAX_BYTES // 2) + b'a'
        self.source.write_bytes(raw)
        with self.assertRaisesRegex(ValueError, 'input exceeds byte limit'):
            self.copy()
        self.assert_no_output()
        self.assertEqual(self.source.read_bytes(), raw)

    def test_malformed_utf8(self):
        self.source.write_bytes(b'\xff')
        with self.assertRaises(UnicodeDecodeError):
            self.copy()
        self.assert_no_output()
        self.assertEqual(self.source.read_bytes(), b'\xff')

    def test_output_byte_limit_and_encoding(self):
        with self.assertRaisesRegex(ValueError, 'output exceeds byte limit'):
            write_new_text(self.outputs, 'large.txt', 'é' * 513)
        with self.assertRaises(UnicodeEncodeError):
            write_new_text(self.outputs, 'bad.txt', '\ud800')
        self.assert_no_output()

    def test_same_root_denied(self):
        with self.assertRaises(ValueError):
            copy_normalized_text(self.inputs, 'note.txt', self.inputs, 'copy.txt')
        self.assertEqual(self.source.read_bytes(), self.original)
        self.assertFalse((self.inputs / 'copy.txt').exists())

    def test_link_to_sibling_denied(self):
        marker = self.base / 'marker.txt'
        marker.write_bytes(b'keep\n')
        alias = self.inputs / 'alias.txt'
        try:
            alias.symlink_to(marker)
        except (OSError, NotImplementedError):
            self.skipTest('symbolic link unavailable')
        with self.assertRaises(ValueError):
            read_small_text(self.inputs, 'alias.txt')
        self.assertEqual(marker.read_bytes(), b'keep\n')
        self.assert_no_output()

    def test_dangling_output_link_denied(self):
        missing = self.base / 'absent.txt'
        alias = self.outputs / 'alias.txt'
        try:
            alias.symlink_to(missing)
        except (OSError, NotImplementedError):
            self.skipTest('symbolic link unavailable')
        with self.assertRaises(ValueError):
            self.copy(target='alias.txt')
        self.assertTrue(alias.is_symlink())
        self.assertFalse(missing.exists())

    def test_hardlink_input_denied(self):
        alias = self.inputs / 'alias.txt'
        try:
            alias.hardlink_to(self.source)
        except (OSError, NotImplementedError):
            self.skipTest('hard link unavailable')
        with self.assertRaises(ValueError):
            self.copy(source='alias.txt')
        self.assertEqual(self.source.read_bytes(), self.original)
        self.assert_no_output()


if __name__ == '__main__':
    unittest.main()
```

Run from the scratch folder:

```sh
python -m unittest -v test_demo08
python -O -m unittest -v test_demo08
```

Expected: 17 tests reported, each passing if all link types are supported; otherwise documented link skips may occur. In both modes, no failure or unexpected error should occur. Elapsed time and transcript formatting vary. The explicit production conditions must still run under optimization. Record any skip as a limitation and do not claim it passed. The tests are not a proof of safety in shared mutable directories, genuine disk failure or all OS permission models. A real permission-denial test should be performed only in an authorized ordinary-user isolated environment with controlled permissions, not by altering real directories or elevating privileges. The provided learner suite does not force such a denial; author-side platform checks, if available, are documented separately in the review report.

### Negative-control review

In a disposable copy of your scratch implementation, temporarily change only the output mode in `write_new_text` from `xb` to `wb` (never run this altered code outside the test workspace). Before running, predict which test should fail. Run the suite; the duplicate-refusal test should fail. Restore `xb` immediately and rerun. Next, temporarily change only the input limit check from `len(raw) > MAX_BYTES` to `len(raw) > MAX_BYTES + 1`; predict the oversized-input test result, run and restore. The oversized CRLF fixture would shrink to 513 bytes after normalization, so the incorrect implementation can wrongly produce an accepted output. The test verifies the input-specific error and absence of output. If either mutation unexpectedly passes, investigate test discovery and strengthen the oracle without modifying the contract. Do not change tests to accommodate defective code.

For a separate holdout test of your own, choose a case not covered here (e.g. output path that is an existing directory, an exact output byte bound using multibyte text, or input valid UTF-8 with a leading BOM that must be preserved). Write the oracle before running. Record the actual platform exception category if testing a directory conflict; do not assume all operating systems raise the same subclass. The test must use fresh synthetic fixtures and check the source, output entry set and relevant exact bytes.

## 13. Correctness, resource complexity and engineering trade-offs

### 13.1 Preconditions, postconditions and invariants

Preconditions: roots are program-owned, trusted, stable and distinct, directory entries are controlled fixtures, the request provides two simple names, and the byte and fixture budgets apply. Root equality is checked but trust, exclusive ownership and stability are external assumptions. Do not claim they are enforced by `resolve` or `is_dir`.

Normal postconditions: the source bytes are unchanged; a previously absent output now contains exactly the strict UTF-8 encoding of the normalized text; the returned integer equals the output byte count; file handles are closed. Negative cases before output creation (invalid name, missing/invalid/oversized input, encoding failure) leave no new output. Duplicate creation leaves the existing entry unchanged under the stable-root and filesystem assumptions. A failure during write/close can create partial output and is not a success. Temporary directory cleanup is expected on ordinary exit but errors propagate. The program never opens the source for writing.

A useful invariant is: every candidate name entering an actual access operation was validated against the same allowlist and constructed from a trusted root. A second invariant is: no output creation path uses a truncating mode. A third is: no full source payload exceeding the bound is decoded. Each invariant depends on specific code and preconditions; make tests measure them rather than assert them in prose.

### 13.2 Cost model

Let `m` be the requested filename length, `d` the cost/number of path components inspected by the OS (including link resolution), `n` the accepted raw byte count, and `k` the number of decoded code points. For the fixed grammar, the scan is O(m) in the worst case, with a constant-size set of allowed characters; the early length check limits scanned names to at most 36 code points. This excludes the memory already allocated by the caller for the input string. Set membership is ordinarily expected O(1) per character in Python's hash-table implementation; formal complexity and implementation details are later topics. The code creates a short stem slice. The time for path resolution is not just a string scan: OS lookup, directory metadata, links, filesystem/cache and I/O latency matter. Do not assert a precise runtime from `d` alone.

The bounded read requests at most 1,025 returned bytes; accepted `n` is at most 1,024. UTF-8 decoding, newline replacements and encoding are linear in the respective input lengths for these straightforward operations. Additional working memory grows O(n + k) for raw bytes, decoded string, intermediate strings and payload, bounded by the lab contract; Python object overhead and I/O buffers are additional. No measured timing or memory guarantee is implied. For example 513 copies of `é` are 513 code points but 1,026 UTF-8 bytes; the output character precheck passes and byte check rejects them. 512 copies are 1,024 bytes and allowed. If the requirement expands to multi-gigabyte data, change the processing design rather than raising a constant without analysis. Use File 10 and Module 15 for incremental processing, bounded records and byte-aware decoding.

### 13.3 Choosing the simplest adequate architecture

| Choice | Benefit | Cost / limitation |
|---|---|---|
| Generated storage names | Avoids exposing user-controlled path syntax to the storage layer | Requires mapping IDs/display names to authorized records |
| Narrow name allowlist | Easy to reason about and test across platforms | Rejects many legitimate display names |
| Private root | Reduces mutation and cross-user access risk | Requires OS/account/ownership setup outside the function |
| Path inspection + exclusive create | Clear small-lab behavior and no-clobber | Cannot establish race-free identity or atomic full-file output |
| Staged authorized replace | Avoids exposing an incomplete final target during preparation | Extra storage, replacement authorization, platform sharing and durability concerns |
| Strict decode + explicit byte limit | Predictable text contract | Rejects unsupported data; caller needs remediation policy |
| Stronger OS-specific storage access | Can address adversarial path risks with a reviewed design | Portability and correctness complexity; later specialist module |

Separate pure policy (`validate_name`), path selection (`candidate_path`), input and output boundaries, and orchestration. This reduces test coupling and makes it easier to review side effects. Do not build an abstract filesystem framework just to implement this small learning utility. Conversely, do not use a toy helper as a production security boundary merely because it is short and tested.

## 14. Guided practical exercises

All activities use the environment and safety contract in Section 3. Create temporary fixture content inside your scratch scripts; do not add permanent exercise files to the curriculum tree. Start with the stated oracle, predict the result, then run and record what actually happens. Each exercise includes a verification task rather than just a syntax demonstration.

### G1 — Filename validator: build a boundary matrix (beginner)

**Purpose and prerequisite:** Apply Section 5, strings, membership, conditional checks and exception handling. Use the D2 or D8 validator, Python 3.13, and no filesystem access.

**Problem and contract:** A report service accepts only the simple filename grammar in Section 5. For each of the following synthetic inputs, produce one result (`accepted`, `ValueError`, `TypeError`). Preserve the original string when accepted. Do not repair rejected input or include raw names in public diagnostics. Keep the sample set small (at most 20 items per execution).

| Input | Expected category |
|---|---|
| `a.txt` | accepted |
| `abc-3_2.txt` | accepted |
| `a` repeated 32 times + `.txt` | accepted |
| `a` repeated 33 times + `.txt` | ValueError |
| `report.txt.txt` | ValueError |
| `COM1.txt` | ValueError |
| `com1.txt` | ValueError |
| `sub/report.txt` | ValueError |
| `C:report.txt` | ValueError |
| `a%2f.txt` | ValueError |
| `''` | ValueError |
| `42` (integer) | TypeError |

**Guided steps:** Use a list of pairs of input and expected outcome; loop through it; call `validate_name`; catch the two specified exception categories, otherwise label it accepted. Compare each observed value with its oracle using an explicit check or test method. Print counts: 3 accepted, 8 invalid values and 1 invalid type. Check that every case is accounted for. Trace the empty string and minimum filename through the length condition before indexing the stem.

**Independent variation:** Add three test cases of your own, one accepted and two rejected (one Unicode or whitespace boundary). Write their expected categories before execution. Verify the validator in normal and optimized mode. Do not alter the grammar to accept a specific fixture.

**Hints:** Start with the length and suffix rule; then the first character; then permitted characters; finally reserved stems. Test both forward and backward separators even on Linux. If a valid name is rejected, inspect which rule is responsible, not just the final message.

**Evidence and acceptance:** Submit the scratch script, case matrix, actual counts, interpreter version and an explanation of why the policy is intentionally narrower than OS rules. All cases must agree, and no path is opened. The scan uses O(m) time for a bounded name. No cleanup is needed beyond ordinary scratch management. Mastery: explain without AI why checking only suffix or `is_absolute()` is insufficient.

### G2 — Compare three containment checks (beginner → intermediate)

**Purpose and prerequisite:** Apply Sections 6–7 and `pathlib` operations. Use only paths under a fresh `TemporaryDirectory`; no external files. Create `data/` and `data-old/` as siblings and one synthetic `data-old/marker.txt` containing `keep\n`.

**Problem and contract:** Compute a textual prefix check, lexical component check and resolved component check for three path objects. Do not open any candidate through the untrusted path. The sole trusted marker read at the end is allowed to confirm preservation.

| Candidate relative to workspace | Prefix check | Lexical containment | Resolved containment |
|---|---|---|---|
| `data/new.txt` | True | True | True |
| `data-old/marker.txt` | True | False | False |
| `data/../data-old/marker.txt` | True | True | False |

**Guided steps:** Reuse the root setup from D3; compute and print each row; compare with the table. Optionally create one symbolic link `data/alias.txt` to the controlled marker, if permitted. For this row prefix and lexical checks are true, resolved containment false. If unavailable, record skip and continue; never change privileges. Confirm marker bytes still equal `b'keep\n'` before context exit and the workspace is removed on ordinary completion.

**Independent variation:** Test a missing destination under `data/` with both strict and non-strict resolution. Predict `FileNotFoundError` for strict resolution and successful path construction/resolution for the non-strict variant under the stated fixture. Explain why the latter result does not authorize a write.

**Hints and debugging:** Use `.resolve()` before component comparison. Do not compare suffixes, or compare textual prefixes as your final policy. A different platform may display different path separators; compare booleans, not printed absolute path text. If link creation fails, distinguish skip from verification.

**Evidence and acceptance:** Table of predicted/actual results, marker preservation, cleanup evidence, optional link status, and an explanation of the T1/T2/T3 timeline. No arbitrary target access; no actual race experiment. Only bounded metadata operations and tiny fixtures are needed.

### G3 — Diagnose duplicate, missing and malformed input (intermediate)

**Purpose and prerequisite:** Apply Sections 8–12; use D8 as a library, UTF-8, exception hierarchy and exact-byte checks. This activity teaches the distinction between a rejected request, a failed operation and successful output.

**Problem and contract:** In a fresh workspace create `input/` and `output/` plus synthetic inputs `ok.txt` (`b'A\r\nB'`) and `bad.txt` (`b'\xff'`). Call the normalized-copy helper four times in the stated order. No existing output may be modified.

| Source → output | Expected category | Output state after call |
|---|---|---|
| `ok.txt` → `report.txt` | success, 3 bytes | `report.txt` has `b'A\nB'` |
| `ok.txt` → `report.txt` | `FileExistsError` | Same 3 bytes |
| `missing.txt` → `other.txt` | `FileNotFoundError` | No `other.txt` |
| `bad.txt` → `other.txt` | `UnicodeDecodeError` | No `other.txt` |

**Guided steps:** Create the fixture once. Write a wrapper using specific `except` branches to return a fixed status category instead of exposing raw input. Do not catch all errors as success. Check source bytes and output entry set after each call. Remember `UnicodeDecodeError` comes before `ValueError` when both are caught. Record the four status values and compare to the matrix. Confirm the context cleans up the workspace.

**Independent variation:** Add an oversized source of 1,025 bytes and a request with an invalid destination name. Decide which error is expected for each and why the output remains absent. Include one test for an empty valid file if you want to verify that empty is not missing.

**Hints and debugging:** If the duplicate is accepted, inspect mode; if malformed text yields output, inspect error policy and the order of preparation and creation. If a source changes, investigate the path roles and all writing operations. A count of zero can be a success for an empty input; use a separate status rather than truthiness of the count.

**Evidence and acceptance:** Scratch code, six-case matrix including the two mandatory variations, exact content checks, cleanup evidence and no production data. Do not weaken exception handling or delete an existing report to obtain a pass. Time/space are bounded by small fixtures, not a benchmark. Mastery: explain why success must be recorded only after the output context exits successfully.

## 15. Independent programming exercises (no full solutions)

Attempt each without AI-generated implementation. If blocked, use the graduated hints one at a time. Requirements, examples and expected outcomes are the specification, not a completed implementation. Use only Python 3.13 standard library, local temporary workspaces and synthetic fixtures under Section 3 limits. Write tests before reviewing any solution. For each exercise submit a scratch implementation, test command and actual results, failed-case evidence, and a short explanation of time/space and cleanup behavior. Do not add files to the curriculum tree.

### I1 — Name policy and controlled batch classification (beginner)

**Objective and prerequisites:** Design a pure validation function using strings, conditions, sets, loops and explicit exceptions (Sections 4–5). Independently reproduce the D2 policy from its requirements, not by copying the demonstration.

**Contract:** Implement `classify_names(names)` for a list of at most 20 already-decoded Python values. For every value return a status label `accepted`, `invalid_name` or `invalid_type` in the same order; also return counts for all three labels. The sum of counts equals input length. Accept no nested paths, and perform no filesystem access. Preserve the distinction between empty list (zero counts) and malformed item (one counted rejection). Assume a list at entry or reject another container with a documented type error; choose and document one behavior and test it.

Example: `['a.txt', '../a.txt', 9, 'b-2.txt']` → statuses `['accepted', 'invalid_name', 'invalid_type', 'accepted']`, counts `{'accepted': 2, 'invalid_name': 1, 'invalid_type': 1}`.

**Implementation guidance:** First define the pure single-item contract and a test matrix. Then write a loop that adds one category and increments exactly one count per input. Hints: (1) preserve order in a list; (2) start counts at zero; (3) validate before indexing; (4) handle only the expected type/value failures.

**Tests and acceptance:** Empty list, minimum and maximum stems, invalid Unicode, reserved device stem, both separators, absolute and drive-relative paths, NUL, invalid type, exactly 20 values and 21 values (reject before classifying). Test all outcomes under `python -O` as well. No data loss by silent omission; no raw external value in status output. Time O(total scanned name lengths) within the specified bounded batch, result space O(number of values). No cleanup beyond ordinary scratch. Teach back why a pure validation function is easier to test than one that opens files.

### I2 — New report writer with explicit failure policy (intermediate)

**Objective and prerequisites:** Combine Sections 5–9 and explicit encoding with file resource management. Independently implement a function `create_report(root, name, lines)` where `root` is a caller-owned stable private directory and `name` follows the lesson grammar.

**Contract:** `lines` is a list of at most 10 nonempty `str` values, each containing no `\r` or `\n` and at most 64 code points. Empty list is valid and yields a zero-byte file. Join each line with a final LF per line; encode strictly to UTF-8; reject payload over 1,024 bytes before opening. Reject linked entries, check resolved containment, use exclusive creation and return byte count after close. Existing target must remain byte-identical. Wrong types and values raise documented exceptions. A write/close error can leave incomplete new output; report failure and do not auto-overwrite or remove an unknown existing file.

Example: `['one', 'বাংলা']` produces `b'one\n' + 'বাংলা\n'.encode('utf-8')`, 20 bytes. Calling again with `['different']` on the same name must fail without modifying it.

**Hints:** (1) validate all lines first; (2) calculate the bytes of the combined text; (3) keep I/O separate from formatting; (4) use exact-byte verification, not merely `exists()`. Do not use `write_text` for the output.

**Tests and acceptance:** Valid multilingual output; empty list; too many lines; empty line; embedded line ending; wrong item type; surrogate encoding failure; payload over byte limit (e.g. 10 lines of 64 Bengali code points); duplicate with preservation; unsafe name; directory or link conflict (record actual supported platform behavior). At most one fresh output per successful call and no new output on pre-write rejection. No privileged permission tests. Complexity O(total text size) within the input limits; bounded intermediate payload memory. Use temporary directories and record cleanup. Independently defend mode, newline policy and byte calculations.

### I3 — Staged replacement review and independent implementation (intermediate)

**Objective and prerequisites:** Apply Section 9, error recovery and resource lifetime. Build a narrowly authorized report replacement procedure, not a general upload API.

**Contract:** In a fresh private directory create fixed trusted `summary.txt` with `b'old\n'`. Implement `replace_summary(root, new_text, *, fail_before_publish=False)` for that fixed target only. Accept strict UTF-8 text at most 1,024 encoded bytes, reject malformed text before staging. Use a securely created temporary directory inside the trusted root, create a stage file exclusively, close and compare bytes, optionally raise a controlled exception *before* replacement, then replace only the fixed authorized target. The fixture begins with an existing regular file owned by the program. No user-supplied destination and no real data. Never present this as a no-overwrite implementation or a durability guarantee.

**Expected examples:** `new_text='new\n'` changes the fixture to `b'new\n'` after success. In a separate fresh fixture, `fail_before_publish=True` raises a documented synthetic error and leaves the original `b'old\n'`. No stage directory remains after ordinary cleanup. If cleanup fails after publication, record outcome as potentially published; do not claim rollback.

**Hints:** (1) decide authorization before staging; (2) `TemporaryDirectory(dir=root)` puts the stage under the target directory; (3) successful close and validation precede publication; (4) distinguish the exception location in the trace. Do not solve no-clobber publication with an existence check and replacement.

**Tests and acceptance:** Successful replacement, injected failure before replacement, invalid encoding, oversized content, empty valid output, cleanup after success/failure, and unchanged original for all pre-publication failures. State that simulated failure is not disk-full or crash testing. Verify exact bytes, not just filenames. Extra space proportional to stage size; no durability benchmark. Submit test evidence and a comparison of direct exclusive create versus staged replacement. Mastery requires explaining which of the two policies is appropriate for an immutable model evaluation report versus an explicitly authorized mutable summary.

## 16. Integrated mini-project — Private text-ingestion workspace

**Status:** Independent practice specification. This is a small topic-level learning slice, not the canonical Module 07 CSV-to-JSON project or an extra repository. Implement it yourself only after the exercises. It prepares you to reason about input roles, output contracts and rejected records before implementing structured data or CLI parsing.

**Business scenario:** A synthetic document-ingestion job receives a fixed list of source and destination filenames, reads small UTF-8 note files, normalizes line endings and writes new text artifacts. Operators want a trustworthy outcome summary and assurance that an invalid name or duplicate cannot modify a source or another existing report.

**Prerequisites and tools:** Module 06 boundary validation and cleanup, earlier SC01 lessons, D8 interface principles, strings, loops, dicts, functions, Python 3.13 `pathlib`, `tempfile`, `stat`, `unittest`. No CSV/JSON parser, network or CLI requirement; the caller supplies a Python list, not a shell argument. Work only inside the private stable directory contract. No real documents or sensitive names.

### Input and output contracts

Create `input/` and `output/` as distinct directories within one `TemporaryDirectory`. Use exactly the following synthetic initial data (UTF-8 bytes unless stated):

| Relative path | Initial content |
|---|---|
| `input/note.txt` | `b'A\r\nB'` |
| `input/empty.txt` | `b''` |
| `input/bad.txt` | `b'\xff'` (invalid UTF-8) |
| `input/large.txt` | `b'a' * 1025` (intentional limit violation) |
| `output/old.txt` | `b'preserve\n'` |
| `marker.txt` | `b'keep\n'`, outside both roles but inside workspace |

The fixed manifest contains seven requests, processed in order. Define a tuple `(input_name, output_name)` as the manifest record. Maximum 7 requests for this exercise; each raw payload is bounded to 1,024 bytes accepted. Reuse the exact simple filename grammar. Design a summary with `total`, `processed`, `accepted`, `rejected`, `bytes_written`, `reasons` (mapping from stable reason labels to counts), and `status` (`complete`, `completed_with_rejections`, or `incomplete`). Record `bytes_written` only for accepted outputs; it is not a measure of physical storage usage or partially written data.

| Request | Expected result |
|---|---|
| `note.txt` → `a.txt` | accepted, 3 bytes |
| `empty.txt` → `empty.txt` | accepted, 0 bytes |
| `bad.txt` → `bad.txt` | rejected, invalid_encoding |
| `large.txt` → `large.txt` | rejected, size_limit |
| `note.txt` → `old.txt` | rejected, output_exists |
| `absent.txt` → `missing.txt` | rejected, missing_input |
| `note.txt` → `../marker.txt` | rejected, invalid_name |

**Expected completed result:** `total=7`, `processed=7`, `accepted=2`, `rejected=5`, `bytes_written=3`, `status='completed_with_rejections'`; each of the five reason labels has count one. Output entries are exactly `a.txt`, `empty.txt`, `old.txt`; contents are `b'A\nB'`, `b''`, `b'preserve\n'`. All source bytes and the marker remain unchanged. `accepted + rejected = processed`; `processed = total` only on completed runs. Keep reasons free of raw file content or absolute paths. Use narrowly classified application rejections; you may define separate result codes or narrowly typed exceptions (preview of Module 06.06), but do not parse arbitrary OS error text to classify errors.

### Design and implementation milestones

1. Write the data contract and expected fixture snapshot; decide how to distinguish invalid names, byte limits, missing source, duplicate target and encoding failures at their respective boundaries.
2. Build pure filename validation and newline normalization separately. Validate the full manifest shape, count and configured roots before any output side effect. Per-record filename validation remains part of processing so the invalid-name record is counted as a rejection.
3. Implement a small read/transform/create function using separate trusted directories and `xb` output. Keep the strict UTF-8 and raw-byte limit checks before opening output; enforce the output byte limit too. Do not use a broad catch to label every `ValueError` as the same cause. Validate or classify within the specific stage that knows what failed.
4. Orchestrate the manifest. Only the five documented per-record rejection categories are recoverable in this lab. Missing input is a recoverable category only when the authorized root has been established and the source lookup fails, not when workspace setup is invalid. Other filesystem failures and unexpected exceptions are fatal: stop, mark the summary incomplete, report counts for fully classified requests only and record a separate fatal category. A fatal attempt may have left a partial output; never report it accepted. Prior accepted output remains; there is no batch rollback.
5. Test each record in isolation, then the integrated manifest. Simulate a fatal failure using a controlled injected function that raises `OSError` before output creation on the second request; do not provoke a real disk failure. Expect `processed=1`, `accepted=1`, `rejected=0`, `bytes_written=3`, `total=7`, `status='incomplete'` with a separate fatal category; the five remaining requests after the failed attempt are not processed. Clearly mark the second attempt as unclassified. No misleading full reconciliation. Later modules will refine fault injection and CLI reporting.
6. Run from a fresh workspace again and compare exact outputs. Record interpreter, fixture definitions, commands, observed results, assumptions, error-policy decision and limitations. Independently explain why rerunning in the same workspace without a new output policy produces duplicate failures rather than idempotent success.

### Acceptance, safety and completion evidence

| Check | Required evidence |
|---|---|
| Correct normal run | Exact summary counts and output bytes; verified zero-byte result |
| Invalid names and bounds | Each rejection classified correctly, no escape file, no unbounded read |
| Source integrity | Before/after snapshots match all four source fixtures and marker |
| No overwrite | `old.txt` exact original bytes, no truncating output mode |
| Fatal failure | Incomplete summary with accurate observed counts; no false success |
| Cleanup | Temporary workspace removed on ordinary exit, or reported cleanup failure |
| Independence | Explain code and implement a new test without AI |
| Reproducibility | Same defined manifest in a fresh workspace produces same logical summary |

Deliver the learner-owned scratch code, tests, manifest contract, test transcript and brief decision record choosing no-clobber instead of replacement. The stage project may use more advanced publication later; do not claim this mini-project supplies it. Complexity is linear in the total accepted/inspected small payload sizes plus path lookup and fixed per-request overhead; bounded fixture and manifest counts constrain accumulated state. No performance, concurrency or security certification follows from this lab.

## 17. Industry application and downstream integration

| Discipline | Use of this lesson | What remains to learn |
|---|---|---|
| Software/backend engineering | File upload naming, report destinations, separate input/output roles | Authentication, tenant authorization, quotas, file-type validation, hardened storage |
| Data engineering | Ingestion staging, raw-data preservation, rejected records, run-specific outputs | CSV/JSON schemas, incremental ETL, atomic and transactional pipeline contracts |
| DevOps/SRE | Bounded log tooling, configuration-driven paths, safe generated artifacts | OS service identities, filesystem permissions, operational runbooks, log rotation |
| ML/MLOps | Preserve input datasets and immutable evaluation artifacts; avoid accidental checkpoint replacement | Artifact registries, versioned datasets, provenance, checkpoint integrity and distributed publication |
| Generative AI/RAG | Validate identifiers for document ingestion and generated evaluation reports | Document sanitization, prompt-injection defenses, authorization, extraction and retrieval quality |
| Agentic AI | Treat agent-selected filenames as untrusted tool arguments; scope write tools to authorized storage | Tool policy enforcement, isolation, approval for side effects, audit and adversarial evaluations |
| AI infrastructure | Separate source model artifacts and produced results; handle write/close failure explicitly | Storage capacity, durable checkpoints, object store semantics, concurrent workers and platform controls |

For the stage-level personal-expense-ledger CLI, this lesson motivates no accidental clobbering of an export. For the log-investigation CLI, it motivates read-only inputs and bounded data access. For the data-quality pipeline, it motivates role-separated input and output directories and accounting of rejected requests. For the risk-review engine, it motivates preserving source evidence and writing distinct decision artifacts. The remaining stage projects will reuse these principles where appropriate, but none is implemented or validated by this lesson alone. In an object store, filesystem paths, atomic rename and permissions may have different semantics; choose an interface contract suited to the storage system instead of assuming `os.replace` transfers unchanged.

The next Module 07 topic will use this contract to read a small CSV fixture, parse fields using the standard library instead of splitting strings, and validate records. The later JSON/JSONL, streaming and CLI topics add structure, bounds and user-facing error reporting. The canonical project `01-csv-to-json-cli-with-malformed-record-handling.md` combines them; its strict/quarantine and publication contracts must be separately implemented and tested. Module 17 owns the secure-coding depth required for hostile directories; do not postpone the simple protections you can already apply, but be explicit about their limits.

## 18. AI-assisted coding verification and reproducible evidence

AI-generated code may look correct and still erase existing data. Before accepting a suggestion, review the entire path from request to side effect. Confirm that generated filenames are validated, roots are not derived from untrusted input, both slash conventions and drive-relative paths are considered, and the filename policy is not weakened by silent normalization. Inspect every mode string, all uses of `write_text`, `write_bytes`, `rename`, `replace` and deletion, and every fallback after an exception. Ask what happens before the first write, after a partial write, and after publication. Check whether a claim of atomicity or durability is supported by the actual interface. Do not run AI-suggested commands that access real user files, elevate privileges or alter permissions to make a test pass.

Independent review procedure:

1. Write the contract and at least one holdout test before asking for help. Use a fresh fixture and a byte-exact oracle for source and pre-existing destination preservation.
2. Predict D1–D8 outputs and implement I1 and I2 without AI. Only then compare suggestions and explain every substantive difference.
3. Run normal and negative tests in both normal and optimized execution. Deliberately introduce the two controlled mutations from Section 12 in a disposable test copy. A test that fails for the intended reason is stronger evidence than a success-only transcript.
4. Restore the original, rerun the suite, and inspect tests for skipped checks, mocks replacing the behavior under test, weakened assertions, deleted cases and swallowed exceptions. A mock can verify propagation, not actual OS behavior.
5. Defend the code unaided: explain why the root is trusted, why checking containment isn't enough, why `x` is not atomic content publication, and why permission errors should not be bypassed. If you cannot, return to the relevant subsection.

### Provisional completion evidence form

Use the approved shared evidence template when available; the following is a working record for this lesson, not a replacement for official stage policy. Fill it with your own results rather than expected results copied from the lesson.

| Field | Learner record |
|---|---|
| Lesson revision / filename | |
| Python version and executable | |
| OS, filesystem context and ordinary-user status | |
| Scratch location category (no sensitive absolute path) | |
| Input fixture and budget | |
| Expected result or exception | |
| Exact execution command | |
| Observed result / actual exit status | |
| Source and existing-output preservation | |
| Normal and optimized test outcomes / skips | |
| Mutation and restored regression outcomes | |
| Independent holdout and implementation evidence | |
| Cleanup outcome | |
| Known limitations and corrective action | |
| Status (not started / in progress / blocked / passed with evidence) | |

Use synthetic input only, standard-library dependencies, no network, no unnecessary resource consumption. Report an unavailable link capability or blocked permission test explicitly. Retain no credentials, raw confidential records or unnecessary machine details in your evidence. A test suite passed by the lesson author does not establish that the learner has completed the exercises.

## 19. Knowledge assessment, mastery verification and handoff

Answer the following in your own words before inspecting the cues. Where a question asks for a demonstration, write a tiny script in a fresh temporary directory and show expected versus observed behavior. Aim for precise semantics, not memorized slogans.

| No. | Question |
|---:|---|
| 1 | What is the difference between a path string, an open handle and application authorization? |
| 2 | Why is an environment-supplied filename not automatically trusted? |
| 3 | How can joining an absolute component discard a base directory? |
| 4 | Why does checking only `is_absolute()` fail for a drive-relative name? |
| 5 | Why is a narrow allowlist different from sanitizing a filename by deleting characters? |
| 6 | Why reject `con.txt` even if it could be an ordinary name on your current OS? |
| 7 | Explain lexical containment, resolved containment and a string-prefix collision. |
| 8 | What changes when `resolve(strict=False)` is used for a missing output? |
| 9 | What is a dangling symbolic link, and why might `exists()` be false? |
| 10 | How does a hard link differ from a symbolic link? |
| 11 | Explain a TOCTOU race without performing one. Why is checking twice insufficient? |
| 12 | What exactly does `x` protect, and what does it not protect? |
| 13 | Why can `w` cause loss even before `write()` is called? |
| 14 | Why can permission to read a file differ from permission to replace its directory entry? |
| 15 | What is the distinction between application policy rejection and `PermissionError`? |
| 16 | Why can a closed file still be incomplete? |
| 17 | Why does `os.replace` require a distinct overwrite authorization, and why is same-filesystem staging important? |
| 18 | Why is successful atomic rename not proof of crash durability? |
| 19 | Why is `read(1024)` on a text stream not a 1,024-byte bound? How does D8 enforce its bound? |
| 20 | How would you test an oversized input, a duplicate target and source preservation without using real files? |

### Answer cues (read only after attempting)

1. Path represents a possible name; handle is an acquired resource; policy controls who may use it.
2. Origin may cross a trust boundary; environment is not a validation mechanism.
3. An anchored component can reset joining according to the path grammar.
4. A drive can be specified without an absolute root; separators and drive syntax must be rejected by the simple-name policy.
5. Allowlist accepts a defined grammar or rejects; repair may change which object is selected.
6. Device-name restrictions on Windows and consistent cross-platform application policy.
7. Component comparison alone does not resolve `..` or links; resolved paths reflect current state; `data-old` is not within `data`.
8. Non-strict mode can return a prospective path; not proof it exists or can be opened.
9. A link whose target is absent; existence checks ordinarily follow its target.
10. A hard link is another name for the same object; resolution does not enumerate aliases.
11. State may change between inspection and use; repeated checks do not eliminate that gap.
12. Exclusive final-name creation on a filesystem honoring it; not parent integrity, complete content publication or persistence.
13. Truncation is part of successful open in that mode.
14. Directory lookup and entry mutation permissions differ from file-content access, with OS-specific rules.
15. Application can deny valid OS operations; OS denial is a separate resource failure.
16. A context closes the handle, not a transaction; partial output may remain.
17. `os.replace` may replace an existing file; cross-filesystem rename may fail, so stage locally.
18. Visibility of an entry change and persistence after power loss are different contracts.
19. Text read size counts code points; binary read requests one extra byte and rejects beyond the limit before decode.
20. Fresh temporary roots, fixed byte oracles, one-byte-over-limit fixture, duplicate test and before/after comparisons.

### Provisional topic completion gate

- **Theory:** Answer at least 17 of 20 correctly without cues (proposed threshold) and explain all critical safety concepts: trusted root, traversal, symlinks/hard links, TOCTOU, `x` versus `w`, permission, partial output, replacement versus durability, byte bounds and cleanup. A critical misconception cannot be averaged away.
- **Hands-on:** Reproduce all demonstrations independently, account for platform skips, implement G1–G3 variations and I1–I3 without copying full solutions. Show the 17-test suite results and at least one independent holdout. Demonstrate both mutation failures and restored passes. If a required platform capability is unavailable, record the gap and remediate in an authorized environment before claiming the corresponding competency.
- **Project:** Complete the mini-project with exact expected counts, byte preservation and fatal-failure semantics. Explain all policies and trade-offs without relying on AI. Record commands, actual results and limitations.
- **Safety:** No unintended write outside the private fixture, no overwrite, no real secrets or data, no privilege escalation, no false claim of atomic/durable or race-free security. Failure of any critical safety requirement blocks completion.
- **Remediation:** Reproduce the smallest failing case, identify the relevant prerequisite/section, correct code or understanding, rerun the negative and regression cases, then explain again. Revisit after one day and one week by reproducing the name policy and no-overwrite test from memory. Use the governing stage completion policy when available; this topic gate is provisional.

### Curriculum handoff

This is the last SC01 topic; it assumes the knowledge from the previous three lessons, not evidence that you have completed them. Only after demonstrating mastery, proceed to [03-csv-files.md](../SC02-Structured-Data-and-Incremental-Processing/03-csv-files.md), which uses explicit UTF-8, portable paths, safe access and context management to handle structured records. The link is a planned curriculum navigation entry; it does not imply that the next file has been generated or approved. The next module project and formal gates remain separate deliverables.
