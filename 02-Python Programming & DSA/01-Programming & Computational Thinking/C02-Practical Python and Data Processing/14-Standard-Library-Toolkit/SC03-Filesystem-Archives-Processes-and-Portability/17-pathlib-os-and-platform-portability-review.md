# pathlib, os and Platform Portability Review

> **Discipline:** 02-Python Programming & DSA  
> **Stage:** 01-Programming & Computational Thinking  
> **Category:** C02-Practical Python and Data Processing  
> **Module:** 14-Standard-Library-Toolkit  
> **Subcategory:** SC03-Filesystem-Archives-Processes-and-Portability  
> **Lesson:** 17-pathlib-os-and-platform-portability-review.md  
> **Sequence:** 44/88 in category; 12/26 in module  
> **Teaching baseline:** Python 3.13; standard library only  
> **Suggested study time:** 5–7 hours, adjustable after the diagnostic.

## 1. Purpose, prerequisites and outcomes

A script that works on your laptop may fail when a teammate runs it from another directory, a Windows workstation processes a dataset produced on Linux, or a deployment has a read-only volume. Portability means identifying which behavior your program requires, separating those requirements from accidental assumptions, and verifying them on the environments you actually support. It does not mean that every operating system behaves identically.

This review consolidates the path and safe-file lessons in Module 07 (07.02 and 07.12) and the temporary-resource lesson 14.09. It applies the exception and cleanup patterns from Module 06 and the controlled child-process execution from 14.10. The module's eventual file-and-time toolkit will reuse these skills to inventory files and publish reports. Later database lessons also depend on explicit path selection and resource ownership. We do not repeat the whole introductory file-I/O curriculum, teach filesystem-driver implementation, or build a hostile-filesystem sandbox. Advanced binary formats and Unicode normalization have their own lessons.

After completing this lesson, you should be able to explain path syntax versus filesystem identity; select `Path`, pure paths, `os.path`, `os`, and `shutil`; interpret metadata without assuming permission semantics; detect missing, inaccessible and unsupported entries; design explicit directory and environment contracts; recognize link and name-collision hazards; publish a small report through a same-directory replacement; and verify the same script from different working directories and actual target operating systems.

### 1.1 Prerequisite diagnostic

Cover the right column before answering. Explain each concept with a small example; merely recognizing a word is not enough.

| Question | Minimum understanding |
|---|---|
| Does `Path('data')` create a directory? | No; it represents a pathname. |
| What does `with open(...)` manage? | The lifetime of the opened file object. |
| What is a relative path relative to? | Normally the process's current working directory when the OS operation occurs. |
| Why not use `assert` to reject invalid external names? | Optimized Python can omit assertions. Explicit validation remains necessary. |
| How does `FileNotFoundError` differ from `PermissionError`? | Missing path versus access denied; both are subclasses of `OSError`. |
| What does `TemporaryDirectory` own? | A temporary directory and its contents, with cleanup attempted on context exit. |
| Does a subprocess automatically inherit the parent's intended project root? | It normally inherits current directory unless explicitly configured; a project root is an application concept. |
| Is a string length the byte length of its UTF-8 encoding? | Not necessarily. |

If you miss any of the path, exception or resource-lifetime questions, revisit those corresponding lessons before the lab. If you miss two or more of the others, repeat short examples before progressing.

### 1.2 Environment and safety contract

Use a trusted Python 3.13 installation, a local terminal, and an ordinary non-administrator account. Run `python --version` (or your installation's corresponding command). Work in a new disposable directory outside the curriculum repository. Each Python demonstration is a standalone scratch script; the guided lab specifies two scratch scripts and a temporary test runner. No extra curriculum files, network connection, third-party packages, production records, credentials, system directories, or elevated privileges are required.

All examples that create files use `TemporaryDirectory`. They change permissions only on disposable files and restore them, if applicable. The link demonstration can report that link creation is unavailable. Do not enable privileges to force it to work. Do not run directory scans against private data or arbitrary shared folders. The lab trusts a private, stable workspace under the control of one user and one writer. It is not designed to resist concurrent directory substitution, special mount configurations, adversarial reparse points or malicious filesystem providers. Stop rather than expanding that trust boundary.

The displayed outputs are expected results for the supplied fixtures; where values depend on the host, a property or alternative outcome is specified instead. Preserve your own actual execution evidence. Do not copy expected output into a test log.

## 2. Mental model: paths, objects and the operating system

A pathname is an address in a naming system. A filesystem object is the entity that address denotes at a particular instant. Opening the address gives the program a file handle, which the OS associates with an opened object. The name can later be removed or replaced. An already-open reader may still observe the earlier object on some systems. The same object may have multiple names (hard links), and different names may lead through symbolic links to one target. A path string is therefore not a stable object identity.

```text
Application policy: trusted base directory, permitted name, operation
                           |
                  Path / os.path (representation)
                           |
               stat / open / rename / scandir
                           |
                OS pathname resolution + access checks
                           |
            filesystem entries, file data, metadata, handles
```

Constructing a path typically performs lexical work: it combines components and represents them. Calls such as `stat`, `mkdir`, `open` and `resolve` can consult the filesystem. Accessing `.name` on a path does not prove that the file exists. A `Path` object does not keep a file open or pin a directory entry. File objects and directory iterators have separate lifecycles. This distinction is central to safe code: the Python object can outlive the object that a filename referenced.

### 2.1 Tool selection

| Tool | Responsibility | Typical choice |
|---|---|---|
| `pathlib.Path` | Native path operations and convenient filesystem methods | Most application paths |
| `PurePosixPath`, `PureWindowsPath` | Lexical modeling of a specified path dialect | Parse paths in metadata from another platform |
| `os.path` | Native string/path-like path manipulation | Interoperate with existing string-based interfaces |
| `posixpath`, `ntpath` | Explicit dialect of string operations | Format analysis, not foreign filesystem access |
| `os` | OS services and lower-level filesystem calls | Metadata, replacement, directory scanning, environment |
| `stat` | Interpret mode fields | Differentiate regular files, directories, links and other types |
| `shutil`, `tempfile` | Higher-level copy/move and temporary resource ownership | Reuse lesson 14.09 rather than implementing these from scratch |
| `platform`, `sys` | Host/runtime identification | Report environment and select supported behavior |

A path-like object implements a protocol accepted by many filesystem functions. `os.fspath(p)` obtains its underlying string or bytes representation. It does not resolve the path or check access. Prefer text paths for application-facing APIs, rather than mixing string and bytes paths; low-level POSIX byte paths and filename encoding edge cases require explicit design. A filesystem path is not a URL, and string operations for URLs cannot be assumed correct for native paths.

### Demonstration 1 — Native composition and interoperation

```python
from pathlib import Path
import os

p = Path('logs') / 'app.log'
print(p.parts)
print(p.name, p.stem, p.suffix)
print(os.fspath(p) == os.path.join('logs', 'app.log'))
print(p.is_absolute())
```

```output
('logs', 'app.log')
app.log app .log
True
False
```

The `/` operator constructs a new path. `parts` exposes its components as a tuple. `name` is the last component, `stem` removes the final suffix, and `suffix` is that suffix including its leading dot. These are lexical properties, not file-type detection: an executable can be named `report.txt`. `Path('archive.tar.gz').suffixes` exposes the two suffixes; it does not decompress anything. `os.fspath` converts a path-like object to the representation expected by older APIs; `str(p)` is useful for human diagnostics. Avoid serializing native absolute paths as portable record identifiers.

## 3. POSIX and Windows path conventions

A POSIX absolute path begins at `/`. Windows paths can include drive letters, a drive's root, or a UNC share identifying a network location. A Windows drive-relative path is not the same as a drive-rooted absolute path. A path beginning with a backslash but no drive has a root without a complete drive specification. A POSIX parser treats backslash as an ordinary character rather than the usual Windows separator. These distinctions affect joins and validation, not just display formatting.

### Demonstration 2 — Compare dialects without filesystem access

```python
from pathlib import PureWindowsPath as W, PurePosixPath as P

for raw in ['C:/data', 'C:data', '/data', '//server/share/data']:
    p = W(raw)
    print(raw, repr(p.drive), repr(p.root), p.is_absolute())
print(P('C:/data').parts)
print(P('/data').is_absolute())
print(W('C:/data').drive)
```

```output
C:/data 'C:' '\\' True
C:data 'C:' '' False
/data '' '\\' False
//server/share/data '\\\\server\\share' '\\' True
('C:', 'data')
True
C:
```

The escaped backslashes are the output of `repr`, not additional separators. The UNC expression is inspected as text only; it does not connect to a server. A `PureWindowsPath` has no file-opening methods. `WindowsPath` is concrete and cannot be instantiated on a POSIX host; a `PosixPath` is not a Windows filesystem adapter. A pure path passed into a native I/O API may still be interpreted using native OS rules, so do not send foreign paths into native `open` or `stat`.

| Raw path syntax | POSIX interpretation | Windows interpretation |
|---|---|---|
| `logs/app.log` | relative | relative |
| `/logs/app.log` | absolute | rooted, current drive unspecified |
| `C:/logs/app.log` | relative | absolute drive-rooted |
| `C:logs/app.log` | relative | drive-relative |
| `//server/share/logs` | special leading double slash may be implementation-defined | UNC absolute |
| `../logs` | relative parent reference | relative parent reference |

Use `PureWindowsPath` to inspect path strings supplied by Windows software and `PurePosixPath` for POSIX-format identifiers. Neither class is a validator of all platform or volume naming rules. Pure paths may normalize separators and single-dot components, while preserving parent components because a preceding component could refer to a symlink.

### Demonstration 3 — Joining does not enforce containment

```python
from pathlib import PurePosixPath as P, PureWindowsPath as W

print(P('/safe/base') / 'logs' / 'app.log')
print(P('/safe/base') / '/elsewhere')
print((W('C:/safe/base') / '/elsewhere').as_posix())
print((W('C:/safe/base') / 'D:/elsewhere').as_posix())
print(P('a/./b/../c').parts)
```

```output
/safe/base/logs/app.log
/elsewhere
C:/elsewhere
D:/elsewhere
('a', 'b', '..', 'c')
```

An anchored right operand can discard the left prefix; rooted Windows operands may preserve the drive but discard the rest. This is why `root / supplied_name` is not a validation routine. A path may also contain parent components, links, drive-relative syntax or a namespace prefix. Do not try to remove `../` with string replacement: removing a substring can leave another dangerous form. For a flat name contract, reject separators, colon, parent references and any other out-of-policy input, instead of repairing it. For a tree contract, validate all components before joining, then consider actual traversal and link behavior separately.

### 3.1 `os.path` and lexical containment

| API | Behavior and important limit |
|---|---|
| `os.path.join(a, *parts)` | Compose in native dialect; an anchored part can reset earlier components. |
| `os.path.normpath(path)` | Lexical simplification; can change meaning if a component is a link. |
| `os.path.abspath(path)` | Native absolute normalized path; does not guarantee existence or resolve links. |
| `os.path.realpath(path, *, strict=False)` | Resolve according to OS and Python version; strict mode exposes resolution errors. |
| `os.path.commonpath(paths)` | Component-wise common path, raises `ValueError` for incompatible forms such as mixed absolute/relative paths or different drives. |
| `os.path.commonprefix(paths)` | Character prefix, not a containment check. |
| `PurePath.is_relative_to(other)` | Lexical relationship only; does not check links or collapse parent references. |
| `os.path.expanduser(path)`, `expandvars(path)` | Explicit expansion when application policy permits it; not automatic, not validation. |

### Demonstration 4 — Common prefix is not common directory

```python
import posixpath
from pathlib import PurePosixPath

paths = ['/data/job', '/data/jobs-secret/file']
print(posixpath.commonprefix(paths))
print(posixpath.commonpath(paths))
print(PurePosixPath(paths[1]).is_relative_to(paths[0]))
print(PurePosixPath('/data/job/../outside').is_relative_to('/data/job'))
```

```output
/data/job
/data
False
True
```

The last result is intentionally surprising. A lexical relationship may include `..`. A resolved containment check against a resolved trusted base can help in a stable filesystem, but a later attacker-controlled replacement can invalidate the check. That time gap is a time-of-check/time-of-use (TOCTOU) race. For a private directory, explicit validated names and no concurrent writers simplify the problem. A production boundary exposed to hostile directory changes needs OS-specific handle-based techniques, careful treatment of links and mounts, and security review; this lesson does not implement them.

## 4. Current working directory and application roots

The OS maintains a current working directory (CWD) for the process. Relative paths are resolved against it when an operation is performed. Running a script by absolute name does not automatically change the CWD to the script's containing directory. An IDE, scheduler, test runner, terminal or parent process can start the exact same code in different locations.

Use an explicit base-directory parameter for data. A configuration supplied by the operator can be absolute, or a documented relative value resolved once against a specified reference directory. Do not guess project roots by repeatedly traversing parents. If code needs a packaged resource, the correct resource API may be `importlib.resources`, because packages need not be ordinary filesystem directories. In an ordinary file-based script `Path(__file__).resolve().parent` can be appropriate for adjacent script resources, but `__file__` is not guaranteed in notebooks and it does not define an application's configurable data directory.

### Demonstration 5 — Two child working directories

```python
from pathlib import Path
from tempfile import TemporaryDirectory
import subprocess
import sys

with TemporaryDirectory() as folder:
    base = Path(folder).resolve()
    a, b = base / 'a', base / 'b'
    a.mkdir()
    b.mkdir()
    (a / 'record.txt').write_text('alpha', encoding='utf-8')
    (b / 'record.txt').write_text('beta', encoding='utf-8')
    script = base / 'read_record.py'
    script.write_text(
        'from pathlib import Path\n'
        'import sys\n'
        'print(Path("record.txt").read_text(encoding="utf-8"))\n'
        'print((Path(sys.argv[1]) / "record.txt").read_text(encoding="utf-8"))\n',
        encoding='utf-8', newline='\n',
    )
    for cwd in (a, b):
        result = subprocess.run(
            [sys.executable, '-I', str(script), str(a)], cwd=cwd,
            capture_output=True, text=True, encoding='utf-8',
            check=True, timeout=20,
        )
        print(cwd.name, result.stdout.splitlines())
```

```output
a ['alpha', 'alpha']
b ['beta', 'alpha']
```

This is the same trusted script, interpreter and explicit base argument twice. Only the child CWD changes. The implicit relative read changes; the explicit-base read does not. `-I` isolates Python-specific startup behavior; it is not an OS sandbox. `cwd` changes the child directory, not the parent. The child is bounded to a fixed program and tiny synthetic output. `timeout` applies to waiting for the child, with process-creation caveats from lesson 14.10. If your environment prohibits child creation, report the test as blocked, not passed.

`os.getcwd()` returns a string; `Path.cwd()` returns a native `Path`. `os.chdir(path)` changes process-global state and may affect other threads and libraries. Prefer passing absolute paths instead. If changing CWD is indispensable in a single-threaded disposable script, save it, restore it in a `finally` block and handle restoration failures (the old directory might have disappeared). Never change the caller's working directory inside a reusable library just to make relative paths work.

### Demonstration 6 — Environment as explicit configuration

```python
from pathlib import Path
from tempfile import TemporaryDirectory
import os

with TemporaryDirectory() as folder:
    # A synthetic mapping, not a dump or mutation of the real environment.
    env = {'APP_DATA_DIR': str(Path(folder).resolve())}
    root = Path(env['APP_DATA_DIR'])
    print(root.is_absolute(), root.is_dir())
    print(env.get('APP_MODE', 'local'))
    print(os.fspath(root) == env['APP_DATA_DIR'])
```

```output
True True
local
True
```

In real code, obtain a specific configuration field with `os.environ.get('APP_DATA_DIR')` or `os.getenv('APP_DATA_DIR')`. Validate missing values, blank strings and relative/foreign paths. `os.environ` is a process environment mapping, normally containing strings; changing it affects future children and the current process. On Windows Python normalizes its keys to uppercase. On POSIX case-sensitive names may be distinct. Use one documented uppercase key. `os.putenv` alone does not update the mapping; prefer assignment to `os.environ` when intentional. Inject a dictionary into tests rather than editing global state. To configure a child, construct an appropriate environment mapping and pass `env=` to `subprocess.run`; do not dump or log the full environment because it may contain secrets.

## 5. Names, case sensitivity and portable representation

Path syntax is not the full naming contract. On many POSIX filesystems, a case-sensitive name such as `Readme.txt` differs from `readme.txt`. Windows commonly resolves names case-insensitively while retaining spelling, but configurations can differ. macOS volumes may be case-sensitive or insensitive. Network-mounted filesystems and application protocols can introduce further variation. Never infer volume behavior from `os.name` alone.

Windows APIs have reserved characters (including `:`, `*`, `?` and backslash as a separator), special device names (for example `CON`, `NUL`, `COM1`, including certain names with extensions), and limitations around trailing periods/spaces. Path length limits depend on the API, configuration, component length, volume and encoded representation. Unicode filenames may be represented or compared differently across filesystems. A Python string can contain Unicode that is invalid on the target volume. These problems are more subtle than a maximum character count. Unicode normalization is not a universal collision-prevention strategy; it is a deliberate application-level policy and is treated in Module 15.

For this lesson, a portable **application-owned** naming policy will be narrower: lowercase ASCII names, a short bounded stem, no path separators, and a specific extension. Reject reserved device stems even on Linux. This intentionally excludes many valid user filenames. Do not silently rename arbitrary user data to meet the policy: two different source names could collapse to one output name, causing data loss. Use a mapping, conflict detection and explicit user authorization if a real migration requires renaming.

### Demonstration 7 — Pure equality is not disk identity

```python
from pathlib import PureWindowsPath as W, PurePosixPath as P

print(W('Logs/APP.txt') == W('logs/app.txt'))
print(P('Logs/APP.txt') == P('logs/app.txt'))
print(W('logs/app.txt').as_posix())
```

```output
True
False
logs/app.txt
```

The first two are pure path comparison rules, not observations from either actual volume. `.as_posix()` chooses forward-slash representation and does not convert a foreign path into an authorized native path. Use `.as_posix()` for relative, validated logical identifiers in your own portable manifest, not to guess an actual location on another host.

### Demonstration 8 — Probe the actual scratch volume

```python
from pathlib import Path
from tempfile import TemporaryDirectory

with TemporaryDirectory() as folder:
    root = Path(folder)
    upper = root / 'Probe.txt'
    lower = root / 'probe.txt'
    with upper.open('x', encoding='utf-8') as stream:
        stream.write('one')
    try:
        with lower.open('x', encoding='utf-8') as stream:
            stream.write('two')
    except FileExistsError:
        print('case variants collide in this directory')
    else:
        print('case variants coexist in this directory')
    print(upper.read_text(encoding='utf-8') == 'one')
```

Expected property: exactly one observation line, then `True`. The actual collision/coexistence outcome is platform and volume dependent. Exclusive mode `x` avoids overwriting the first fixture. Other errors are not automatically proof of a case collision; let them propagate. This probe measures one scratch directory, not every volume on the machine. Delete neither real files nor user-provided paths to run it.

## 6. Filesystem metadata and permission semantics

Metadata is information about a file or directory rather than its contents. The OS exposes a stat result for an existing entry (subject to access checks). Important fields include:

| Field | Meaning | Caveat |
|---|---|---|
| `st_mode` | Encodes object type and mode information | Interpret with `stat`, not a hardcoded decimal value. |
| `st_size` | Logical size in bytes for ordinary regular files | Not disk blocks, compressed size, text character count, or recursive directory size. |
| `st_mtime_ns` | Last modification timestamp in integer nanoseconds | Returned unit does not imply nanosecond clock resolution. |
| `st_atime_ns` | Last-access timestamp | Update policy may suppress or defer access-time changes. |
| `st_ctime_ns` | Metadata change timestamp on POSIX | Windows historically exposed creation time here; deprecated for that purpose since 3.12. Do not use as portable creation time. |
| `st_birthtime` / `st_birthtime_ns` | Birth timestamp where available | Feature-dependent, not universal. |
| `st_dev`, `st_ino` | Device and inode-style identifiers | Availability and guarantees depend on OS/filesystem; not persistent global IDs. |
| `st_nlink` | Link count | Filesystem-dependent; multiple names may refer to one object. |

`Path.stat(*, follow_symlinks=True)` returns an `os.stat_result`; it typically follows links. `Path.lstat()` requests the entry itself for symbolic links. `stat.S_ISREG(mode)`, `stat.S_ISDIR(mode)` and `stat.S_ISLNK(mode)` distinguish types. `stat.S_IMODE(mode)` selects permission/special bits rather than the type bits. A directory can have metadata size, but that is not the sum of the files within it. Report file sizes as nonnegative integers and make the unit explicit. A sparse file can have a large logical size while consuming fewer physical blocks; hard-linked names may make the sum of logical sizes exceed unique stored bytes.

### Demonstration 9 — Inspect metadata from a controlled fixture

```python
from pathlib import Path
from tempfile import TemporaryDirectory
import stat

with TemporaryDirectory() as folder:
    p = Path(folder) / 'sample.txt'
    text = 'café\n'
    p.write_text(text, encoding='utf-8', newline='\n')
    info = p.stat()
    print(len(text), len(text.encode('utf-8')), info.st_size)
    print(stat.S_ISREG(info.st_mode), stat.S_ISDIR(info.st_mode))
    print(isinstance(info.st_mtime_ns, int))
```

```output
5 6 6
True False
True
```

Trace: `c`, `a`, `f`, `é` and newline are five code points; in UTF-8 the accented letter occupies two bytes. Explicit LF prevents Windows text output from translating the newline into CRLF. The file's logical size is six. Modification time is a timestamp, not a monotonic duration measurement. If converting metadata into timestamps for a report, reuse lesson 14.01 and decide how to preserve precision; do not treat the date as proof of a successful copy or hash equality. The guided manifest deliberately excludes volatile timestamps for reproducibility.

### 6.1 POSIX permission model and Windows differences

For a conventional POSIX mode, `r`, `w`, `x` are read, write and execute/search flags. Three groups of bits represent owner, group and other. Each group is a three-bit number: read = 4, write = 2, execute = 1. Thus `0o640` expresses owner read/write, group read, other no permissions. Directory read relates to listing names, execute to traversing/searching, and write to modifying entries (usually alongside search permission). A process may need directory access even if the file itself has read bits. Deletion is an operation on a containing directory entry, not merely writing file contents.

Actual authorization also depends on identity, ACLs, mount policy, effective privileges, file sharing state and platform rules. Windows commonly uses access control lists; `os.chmod` on Windows can manipulate the read-only attribute but is not a general POSIX permission administration interface. Do not try to create identical ACLs using numeric modes. On POSIX a creation mask (umask) can remove permission bits at creation; changing it affects process-global state, so do not alter it in this lesson.

### Demonstration 10 — Inspect mode without assuming access rights

```python
import os
import stat
from pathlib import Path
from tempfile import TemporaryDirectory

with TemporaryDirectory() as folder:
    p = Path(folder) / 'mode.txt'
    p.write_bytes(b'x')
    original = stat.S_IMODE(p.stat().st_mode)
    if os.name == 'posix':
        try:
            p.chmod(0o640)
            print(oct(stat.S_IMODE(p.stat().st_mode)))
        finally:
            p.chmod(original)
    else:
        print('POSIX mode experiment skipped')
    print(p.read_bytes() == b'x')
```

Expected on a POSIX filesystem supporting the requested mode: `0o640` then `True`; on other OS families the first line is a skip message. A POSIX host with a filesystem that rejects or emulates permission changes can behave differently; record it. A privileged account may still read files with ordinary read bits removed, so a `chmod(0)` test is not a reliable way to guarantee `PermissionError`. Never use such an experiment on actual application or system files. Do not modify ACLs to make a test pass.

### 6.2 Handle real operation errors rather than predicting them

The OS performs permission checks at the actual operation. `os.access(path, mode)` is useful for certain diagnostics but is not a guarantee that a later open will succeed. A precheck can also use different identities from the actual access attempt. Prefer a narrowly scoped `try` around the operation; classify errors accurately.

### Demonstration 11 — Missing and permission failure handling

```python
from pathlib import Path
from tempfile import TemporaryDirectory
from unittest.mock import patch


def read_label(p):
    try:
        return ('ok', p.read_text(encoding='utf-8'))
    except FileNotFoundError:
        return ('missing', None)
    except PermissionError:
        return ('denied', None)


with TemporaryDirectory() as folder:
    root = Path(folder)
    p = root / 'label.txt'
    print(read_label(p))
    p.write_text('ready', encoding='utf-8')
    print(read_label(p))
    # Explicitly simulated OS denial; this is not a permission configuration test.
    with patch.object(Path, 'read_text', side_effect=PermissionError('simulated')):
        print(read_label(p))
    print(read_label(p))
```

```output
('missing', None)
('ok', 'ready')
('denied', None)
('ok', 'ready')
```

The real filesystem missing case is different from the injected permission failure. `patch.object` temporarily replaces the selected class method and restores it when the context exits. The mock verifies branch behavior, not OS permissions. Actual access-denied verification must use an authorized environment with a suitable nonprivileged account. `read_label` is a demonstration for tiny text fixtures; it is not a bounded untrusted-file reader. Other errors, including malformed UTF-8 and I/O failures, are intentionally not swallowed.

## 7. Symbolic links, hard links, junctions and resolution

A symbolic link is a filesystem entry whose stored target is another path. A relative link target is interpreted from the link's containing directory. A dangling link points to a missing target. Hard links are multiple directory entries for the same underlying object (where supported). Windows junctions redirect directory access and are not identical to ordinary symbolic links. Other reparse-point mechanisms and mount boundaries can also alter traversal. A generic `is_file()` may follow a link and tell you about the target, not the link. If the policy forbids links, inspect the entry itself rather than asking whether the target is regular.

| API | Meaning |
|---|---|
| `Path.is_symlink()` | Detect a symbolic link, including a dangling one. |
| `Path.is_junction()` | Detect a Windows junction; other platforms normally return false. |
| `Path.readlink()` | Retrieve link target as a path; not the resolved target. |
| `Path.stat(follow_symlinks=False)` / `lstat()` | Inspect link metadata. |
| `Path.exists(follow_symlinks=False)` | Query the link/entry, not necessarily a live target. |
| `Path.samefile(other)` | Compare filesystem identity using OS metadata; may raise if either cannot be accessed. |
| `Path.resolve(strict=True)` | Resolve to absolute path, resolving links and parent components; fails on missing/unresolvable components. |
| `Path.absolute()` | Make absolute without resolving symbolic links or necessarily removing parent components. |

### Demonstration 12 — A dangling link is still an entry

```python
from pathlib import Path
from tempfile import TemporaryDirectory
import stat

with TemporaryDirectory() as folder:
    root = Path(folder)
    target = root / 'target.txt'
    link = root / 'alias.txt'
    target.write_bytes(b'abc')
    try:
        link.symlink_to('target.txt')
    except (OSError, NotImplementedError):
        print('link creation unavailable; skipped')
    else:
        print(link.is_symlink(), stat.S_ISLNK(link.lstat().st_mode))
        print(link.samefile(target), link.stat().st_size)
        print(link.resolve(strict=True) == target.resolve(strict=True))
        target.unlink()
        print(link.exists(), link.exists(follow_symlinks=False))
```

Expected if link creation succeeds:

```output
True True
True 3
True
False True
```

If link creation is not supported or authorized, the expected alternative is the single skip message. Record the underlying failure separately if running a platform test. The fixture is entirely private. `target.unlink()` removes the target entry; the remaining dangling link is removed when the temporary directory is cleaned. Unlinking a symbolic link normally removes the link entry, not the target. Do not follow arbitrary symlinks during recursive deletion. Do not call `resolve` on a foreign path and assume the result identifies a real file on that foreign system.

### 7.1 A safe-design boundary

Consider a trusted base `/private/run`, an input `reports/a.txt`, and a symlink `/private/run/reports` redirecting elsewhere. Lexical checking sees a child of the base. Actual resolution can lead outside. Even if the program resolves and confirms containment now, a concurrent writer can replace a component before the subsequent `open`. Directory descriptors and `follow_symlinks` options may help on systems that support them, but they do not provide one portable universal sandbox recipe. The correct response to a hostile workspace is to redesign the isolation/authorization boundary, not add a few extra `exists()` checks. This lesson checks ordinary symbolic links and junctions in a trusted private workspace; it does not claim to detect every link, mount, hard link or reparse-point situation.

## 8. Directory traversal and deterministic output

`Path.mkdir(mode=0o777, parents=False, exist_ok=False)` creates a directory. The OS applies permissions and creation masks; the default mode is not a guarantee. `parents=True` permits missing parents to be created, and `exist_ok=True` tolerates an existing directory, not a regular file at the same name. `Path.iterdir()` enumerates immediate children in unspecified order. `os.listdir(path)` returns a list of names. `os.scandir(path)` returns a closeable iterator of `DirEntry` objects; use a context manager. A `DirEntry` can reuse cached type or metadata information, which is useful for a directory scan but not a guarantee of freshness after mutation.

`Path.glob` and `rglob` are convenient for matching known patterns. In Python 3.13 scanning errors during globbing are suppressed, so an empty result may not mean there are no matches. `Path.walk` (introduced in 3.12) supports an error callback and options controlling link traversal. For correctness-critical inventory, choose an API that exposes failures and explicitly state the traversal policy. Recursive following of directory links can lead to cycles or escape the intended tree. Avoid following them by default. The lab does not recurse at all. Enumeration is not a transactional snapshot; a concurrent directory change can affect results.

### Demonstration 13 — Scan and sort names explicitly

```python
from pathlib import Path
from tempfile import TemporaryDirectory
import os

with TemporaryDirectory() as folder:
    root = Path(folder)
    for name, data in [('b.txt', b'abc'), ('a.txt', b'x')]:
        (root / name).write_bytes(data)
    (root / 'subdir').mkdir()
    with os.scandir(root) as entries:
        rows = [(e.name, e.stat(follow_symlinks=False).st_size)
                for e in entries if e.is_file(follow_symlinks=False)]
    print(sorted(rows))
    print(sorted(p.name for p in root.iterdir()))
```

```output
[('a.txt', 1), ('b.txt', 3)]
['a.txt', 'b.txt', 'subdir']
```

The directory iterator closes even if a metadata operation raises. Sorting the final records defines a stable output independent of native enumeration order. The example is tiny and has no concurrent changes. A directory traversal over a huge volume may allocate substantial memory, perform many metadata calls and block on I/O. Impose a scope and entry budget before collecting; note that API-level buffering may still occur. Do not assume that sorting a million entries is free. When the required output is global deterministic order, external sorting or a dedicated store may become appropriate later in the curriculum.

## 9. Replacement, overwrite policy and recovery

When a report is written directly to its final name using `w` mode, the original contents are truncated before the replacement is complete. A reader may see incomplete contents. When a program fails halfway through serialization, it may leave a broken file. Instead, for a small replaceable report in a trusted private directory, write the new contents to a uniquely created temporary file in the same destination directory, close it, then publish it by replacing the final pathname.

```text
Old manifest remains readable
        |
create unique sibling temp -> write complete data -> close handle
        |                                           |
        | failure                                   | os.replace(temp, final)
        v                                           v
remove owned temp; report error             new manifest at final name
```

`os.replace(src, dst, *, src_dir_fd=None, dst_dir_fd=None)` accepts path-like arguments and returns `None` on success. A successful replacement is an atomic rename as required by POSIX; if an existing file is replaceable, it can be replaced. Cross-filesystem replacement may fail. This is why a temporary directory in a different volume is not a suitable default staging location for this operation. `Path.replace(target)` is the path-object alternative, returning the new path. `os.rename` differs in its treatment of existing destinations on different systems. Do not assume it is a portable no-overwrite operation. Use explicit exclusive creation for a new file and an explicit replacement policy for an existing file.

Atomic visibility is not durable persistence after a power failure. Closing a file flushes Python-level buffers, but data may remain in OS/device caches. `os.fsync` can request flushing an open file descriptor; a durable publish protocol may also need directory synchronization, filesystem-specific guarantees and error recovery. It is not enough to assert that a rename succeeded. Windows sharing restrictions, read-only attributes, network storage and other environmental constraints can prevent a rename or affect semantics. A file replacement is not a multi-file transaction. The forthcoming database lessons address transactions; this lesson implements a single-file publish in a normal local workspace, not a general crash-consistency protocol.

### Demonstration 14 — Publish a complete local replacement

```python
from pathlib import Path
from tempfile import TemporaryDirectory, NamedTemporaryFile
import os

with TemporaryDirectory() as folder:
    root = Path(folder)
    final = root / 'report.txt'
    final.write_bytes(b'old')
    staging = None
    try:
        with NamedTemporaryFile(mode='wb', dir=root, prefix='.stage-',
                                delete=False) as stream:
            staging = Path(stream.name)
            stream.write(b'new report')
        print(final.read_bytes())
        os.replace(staging, final)
        print(final.read_bytes(), staging.exists())
    finally:
        if staging is not None:
            staging.unlink(missing_ok=True)
```

```output
b'old'
b'new report' False
```

The temporary file is created exclusively by the library. `delete=False` transfers deletion responsibility to the caller; the context still closes the handle. Closing before replacing is important for portability, especially on Windows. The `finally` attempts to remove only the staging path this operation owns. It suppresses only the expected missing-file case. A cleanup error must not be mistaken for success; production code may need to report both the primary and cleanup errors. The example's enclosing temporary directory provides an additional cleanup boundary. It does not leave intentionally persistent files. The result shows old and new states observed by this script; it is not a concurrency or crash-recovery test.

## 10. Platform detection, capabilities and compatibility

Choose a behavior based on requirements, not a growing collection of OS-name guesses. `os.name` distinguishes broad OS-interface families (typically `posix` or `nt` on desktop/server platforms). `sys.platform` provides a finer-grained runtime identifier (e.g. `linux`, `darwin`, `win32`). `platform.system()` gives a descriptive system name such as Linux, Darwin or Windows, while `platform.platform()` is intended for human-readable reporting rather than parsing. `platform.machine()` and Python's version are useful for recording test environments; they do not describe every filesystem capability.

`os.supports_dir_fd`, `os.supports_fd` and `os.supports_follow_symlinks` are sets of functions supporting selected optional argument behavior on the host. Membership is a capability check for that API; a volume, policy or permission can still reject an operation. Use `hasattr` to detect optional symbols when needed, but existence of a function is not proof of operational support. Prefer an actual small authorized capability probe in the directory where the application will operate when a capability is critical.

### Demonstration 15 — Record runtime and optional support

```python
import os
import platform
import sys
from pathlib import Path

print('python', sys.version_info[:3])
print('os', os.name, sys.platform, platform.system())
print('native path', type(Path('.')).__name__)
print('stat dir_fd', os.stat in os.supports_dir_fd)
print('chmod follow_symlinks', os.chmod in os.supports_follow_symlinks)
```

Expected properties: a Python version tuple; non-secret platform identifiers; a native concrete path type; two Boolean capability results. Exact values depend on the host. For Python 3.13 on typical Linux, the concrete type is `PosixPath`; on native Windows it is `WindowsPath`. Do not record machine hostnames, full environment dumps or private paths in shared evidence.

### 10.1 Selected version differences

| Feature | Availability / behavior | Implication |
|---|---|---|
| `Path` and pure path classes | Introduced in Python 3.4 | Use the lesson's 3.13 baseline. |
| `os.PathLike`, `os.fspath` | 3.6 | Most modern APIs accept `Path` directly. |
| `Path.stat(follow_symlinks=False)` | 3.10 | Request link metadata without separate conversion. |
| `Path.exists(follow_symlinks=False)`, `Path.is_junction`, `Path.walk` | 3.12 | Older deployments require explicit compatibility decisions. |
| `Path.is_file/is_dir(follow_symlinks=False)` | 3.13 | Do not pass these keyword arguments to older versions. |
| `Path.read_text(newline=...)` | 3.13 | Use `open` for explicit newline policy on older versions. |
| `os.path.isreserved` | 3.13, Windows path module | Do not assume native `os.path.isreserved` exists on POSIX. The lab uses its own stricter grammar. |
| `Path.resolve` symlink-loop error handling | Changed in 3.13 | Strict mode now raises `OSError` for loops; earlier versions could raise `RuntimeError`. |
| `Path.exists` and related type queries | In 3.14 suppress any OS `OSError` and return false | Use `stat()`/`lstat()` when you need failure classification, especially across versions. |

Do not add complicated polyfills without a supported-version requirement. The lab assumes Python 3.13 and validates on that baseline. Any compatibility statement about another version is an API expectation to be confirmed by running tests, not evidence of execution on that version.

## 11. Guided lab — Portable file manifest and safe publication

### 11.1 Objective and design contract

You are implementing a tiny file inventory for a synthetic data-processing pipeline. Its consumers need stable relative identifiers and logical byte counts. The same input files should produce identical manifest bytes regardless of the current directory and enumeration order. The caller gives an absolute, trusted local workspace; only a fixed child directory is scanned. The output is a single JSON report in the workspace, outside the data directory. It is not a backup, checksum, content integrity guarantee or filesystem sandbox. A file can change without changing size.

The lab uses only Python 3.13, `pathlib`, `os`, `stat`, `re`, `json`, `tempfile` and `argparse`; tests additionally use `unittest`, `unittest.mock` and `subprocess`. Use two scratch files named `portable_manifest.py` and `test_portable_manifest.py`, plus the smoke driver described below. No extra curriculum files are created. Use temporary directories and small generated fixtures only.

| Contract field | Requirement |
|---|---|
| Workspace | Absolute native path to an existing, trusted, private directory; root is resolved once. Caller controls it. |
| Input directory | Fixed direct child `data`; must be a real directory, not a symbolic link or junction. |
| Members | Direct regular files only; reject any directory, symbolic link, junction, or unsupported type. No recursion. |
| Name | `[a-z][a-z0-9_-]{0,31}\.txt`, exact lowercase ASCII; reject Windows reserved stems `con`, `prn`, `aux`, `nul`, `com0`–`com9`, `lpt0`–`lpt9` (the policy deliberately includes zero). |
| Size | Each regular file has 0–4096 logical bytes; at most 64 entries; total at most 16384 logical bytes. No file contents read by inventory. |
| Output | Fixed `manifest.json`, outside data; may replace an ordinary existing regular file only. Reject links, junctions and other types. |
| Ordering | Sort by name ascending, independent of enumeration. |
| Format | UTF-8 JSON, one final LF, compact stable separators, fixed key order; all values are integers or ASCII strings. |
| Validation | Fail fast; never silently skip invalid entries. Missing or denied metadata operations propagate as specific OS errors. |
| Publication | Validate all input before writing; close same-directory staging file then use `os.replace`. Clean owned stage on failure. |
| Trust | Stable workspace, no other writer, no malicious links, mounts, hard-linked objects or filesystem providers. Ordinary link checks are defense in depth. |

This policy intentionally rejects many names supported by individual operating systems. It is an instructional application contract, not a complete implementation of Windows naming validation. For simplicity and a conservative policy, the implementation also rejects `com0` and `lpt0`, whether or not a particular filesystem would permit them. No case-folding or Unicode repair is performed. The workspace path itself may contain spaces or non-ASCII characters if the local environment supports them. Do not construct foreign paths for this parameter.

Example directory (logical bytes shown):

```text
workspace/
  data/
    alpha.txt    3
    empty.txt    0
    zeta.txt     2
  manifest.json  (generated outside the input directory)
```

Expected manifest text (followed by one LF):

```json
{"schema":1,"files":[{"path":"alpha.txt","size_bytes":3},{"path":"empty.txt","size_bytes":0},{"path":"zeta.txt","size_bytes":2}],"count":3,"total_bytes":5}
```

Do not use metadata timestamps as input ordering. `schema` is a small integer version for the format. `path` is a logical flat identifier, not an absolute path to the original file. `count` must equal the number of entries; `total_bytes` must equal their sizes summed once per name. Empty input is valid. A single invalid member invalidates the batch: that policy avoids falsely publishing a complete manifest for partial data.

### 11.2 Decomposition and implementation

Keep each responsibility separate: `validate_name` is pure; `require_directory` reads entry metadata; `build_manifest` reads and validates a bounded set of metadata; `publish_manifest` writes only its own stage and final output; `run` establishes the root and coordinates operations; `main` translates known failure types into an exit status. This separation makes it possible to test pure rules without a disk and test the lifecycle with real files.

Copy the following into `portable_manifest.py`:

```python
import argparse
import json
import os
from pathlib import Path
import re
import stat
import sys
from tempfile import NamedTemporaryFile

MAX_ENTRIES = 64
MAX_FILE_BYTES = 4096
MAX_TOTAL_BYTES = 16384
NAME = re.compile(r'[a-z][a-z0-9_-]{0,31}\.txt', re.ASCII)
RESERVED = {'con', 'prn', 'aux', 'nul'} | {
    f'{prefix}{digit}' for prefix in ('com', 'lpt') for digit in range(10)
}


class ManifestError(ValueError):
    """The input or output entry violates the application contract."""


def validate_name(name):
    if (type(name) is not str or NAME.fullmatch(name) is None
            or name[:-4] in RESERVED):
        raise ManifestError('invalid portable filename')
    return name


def require_directory(path):
    info = path.lstat()
    if not stat.S_ISDIR(info.st_mode) or path.is_junction():
        raise ManifestError('expected a real directory')


def build_manifest(data):
    require_directory(data)
    rows = []
    total = 0
    with os.scandir(data) as entries:
        for entry in entries:
            if len(rows) >= MAX_ENTRIES:
                raise ManifestError('entry limit exceeded')
            name = validate_name(entry.name)
            info = entry.stat(follow_symlinks=False)
            if not stat.S_ISREG(info.st_mode) or Path(entry.path).is_junction():
                raise ManifestError('expected a regular file')
            size = info.st_size
            if not 0 <= size <= MAX_FILE_BYTES:
                raise ManifestError('file size limit exceeded')
            total += size
            if total > MAX_TOTAL_BYTES:
                raise ManifestError('total size limit exceeded')
            rows.append({'path': name, 'size_bytes': size})
    rows.sort(key=lambda row: row['path'])
    return {'schema': 1, 'files': rows, 'count': len(rows), 'total_bytes': total}


def publish_manifest(root, report):
    # Internal helper: report is the bounded, validated result of build_manifest.
    final = root / 'manifest.json'
    try:
        info = final.lstat()
    except FileNotFoundError:
        pass
    else:
        if not stat.S_ISREG(info.st_mode) or final.is_junction():
            raise ManifestError('refusing to replace non-regular output')
    payload = (json.dumps(report, ensure_ascii=True, separators=(',', ':'))
               + '\n').encode('utf-8')
    stage = None
    try:
        with NamedTemporaryFile(mode='wb', dir=root, prefix='.manifest-',
                                delete=False) as stream:
            stage = Path(stream.name)
            stream.write(payload)
        os.replace(stage, final)
    finally:
        if stage is not None:
            stage.unlink(missing_ok=True)
    return final


def run(workspace):
    root = Path(workspace)
    if not root.is_absolute():
        raise ManifestError('workspace must be absolute')
    root = root.resolve(strict=True)
    require_directory(root)
    report = build_manifest(root / 'data')
    publish_manifest(root, report)
    return report


def main(argv=None):
    parser = argparse.ArgumentParser(description='Inventory a private fixture')
    parser.add_argument('workspace', type=Path)
    args = parser.parse_args(argv)
    try:
        report = run(args.workspace)
    except (ManifestError, OSError) as exc:
        # Keep public diagnostics limited; detailed local traceback for debugging.
        print(f'manifest failed: {type(exc).__name__}', file=sys.stderr)
        return 1
    print(f"files={report['count']} bytes={report['total_bytes']}")
    return 0


if __name__ == '__main__':
    raise SystemExit(main())
```

The entry limit is checked before accepting a 65th entry. Enumeration must obtain that entry to discover overflow, so this is an accepted-entry limit, not a claim that the OS enumerates at most 64 entries internally. Because failure is immediate for any invalid entry, `len(rows)` counts all preceding successfully inspected entries. `os.scandir` closes its directory iterator on success or error. `entry.stat(follow_symlinks=False)` inspects each entry rather than its ordinary symlink target. `require_directory` rejects ordinary symbolic links by testing their mode, and junctions explicitly; the trusted root itself is intentionally resolved and accepted as an operator-selected directory. This does not rule out every reparse point, hard link, mount or race. Do not pass untrusted roots. The two internal helpers expect a validated trusted path/report; callers should use `run` instead of treating them as external security boundaries.

The output is serialized before opening the staging file, so a serialization error cannot truncate an old report. Binary output preserves the LF and bytes on every supported host. Closing the stage before replacement avoids relying on Windows sharing behavior. The `finally` attempts removal on write or replacement failure; cleanup failures propagate. In the normal successful case the temporary name no longer exists. Only the fixed report may be overwritten, and only when an ordinary regular-file entry or missing entry is observed. No input file is opened for writing or removed. No recursive operations occur. `main` catches expected contract and OS errors, returns a nonzero status and avoids printing sensitive path details by default. Unexpected programming errors still raise, which is useful for debugging. A CLI missing its required argument is handled separately by `argparse` with exit status 2.

### 11.3 Trace the algorithm before running it

For enumeration order `zeta.txt`, `empty.txt`, `alpha.txt`:

| Step | Accepted name | Bytes | Running total | Row count |
|---|---|---:|---:|---:|
| Start | — | — | 0 | 0 |
| 1 | zeta.txt | 2 | 2 | 1 |
| 2 | empty.txt | 0 | 2 | 2 |
| 3 | alpha.txt | 3 | 5 | 3 |
| Sort | alpha, empty, zeta | — | 5 | 3 |

At each accepted step `total == sum(size_bytes for rows)` and `len(rows) <= 64`. At step 2, the zero-byte file is still a record. After sorting, the row order is deterministic. For a failure on the second step, `build_manifest` raises; no report is returned and `publish_manifest` is not entered. If there was an old valid output it remains untouched by validation. For a later publication error, staging cleanup is attempted; there is no blanket guarantee about unusual filesystem failures or concurrent changes.

### 11.4 Smoke test and repeatable two-directory execution

Copy this separate temporary driver alongside the lab script as `smoke_manifest.py` in your scratch directory. It invokes the same lab script from two different working directories using the previous lesson's fixed child-process pattern. Both runs must produce identical bytes.

```python
from pathlib import Path
from tempfile import TemporaryDirectory
import subprocess
import sys

script = Path(__file__).resolve().with_name('portable_manifest.py')
with TemporaryDirectory() as folder:
    root = Path(folder).resolve()
    (root / 'data').mkdir()
    (root / 'cwd_a').mkdir()
    (root / 'cwd_b').mkdir()
    for name, payload in [('zeta.txt', b'xy'), ('alpha.txt', b'abc'), ('empty.txt', b'')]:
        (root / 'data' / name).write_bytes(payload)
    results = []
    for cwd in (root / 'cwd_a', root / 'cwd_b'):
        completed = subprocess.run(
            [sys.executable, '-I', str(script), str(root)], cwd=cwd,
            capture_output=True, text=True, encoding='utf-8', check=True, timeout=20,
        )
        print(cwd.name, completed.stdout.strip())
        results.append((root / 'manifest.json').read_bytes())
    print('same bytes:', results[0] == results[1])
    print(results[0].decode('utf-8').rstrip('\n'))
```

```output
cwd_a files=3 bytes=5
cwd_b files=3 bytes=5
same bytes: True
{"schema":1,"files":[{"path":"alpha.txt","size_bytes":3},{"path":"empty.txt","size_bytes":0},{"path":"zeta.txt","size_bytes":2}],"count":3,"total_bytes":5}
```

Notice that the script location, data root and CWD are three different roles. The smoke driver derives the script's location using `__file__`; it passes the data root explicitly. The lab never changes its working directory. It can replace its own manifest twice but cannot overwrite input files. The `TemporaryDirectory` cleans up after both children finish. If a run fails, retain the error category, then reproduce it in a new private fixture; never retry with a broader directory or elevated privileges.

### 11.5 Automated tests

Write the following as `test_portable_manifest.py`. Run from the scratch directory with `python -m unittest -v test_portable_manifest` and `python -O -m unittest -v test_portable_manifest`. Both commands must pass the same checks (legitimate symlink capability skips must be recorded). The tests use explicit unittest assertions; they do not depend on the removable Python `assert` statement.

```python
from pathlib import Path
from tempfile import TemporaryDirectory
from unittest.mock import patch
import json
import os
import unittest

import portable_manifest as pm


class ManifestTests(unittest.TestCase):
    def setUp(self):
        temp = TemporaryDirectory()
        self.addCleanup(temp.cleanup)
        self.root = Path(temp.name).resolve()
        self.data = self.root / 'data'
        self.data.mkdir()
        self.final = self.root / 'manifest.json'

    def put(self, name, data):
        (self.data / name).write_bytes(data)

    def test_empty(self):
        self.assertEqual(pm.run(self.root),
                         {'schema': 1, 'files': [], 'count': 0, 'total_bytes': 0})
        self.assertEqual(self.final.read_bytes(),
                         b'{"schema":1,"files":[],"count":0,"total_bytes":0}\n')

    def test_sorted_and_input_unchanged(self):
        self.put('z.txt', b'xyz')
        self.put('a.txt', b'')
        report = pm.run(self.root)
        self.assertEqual(report['files'], [{'path': 'a.txt', 'size_bytes': 0},
                                           {'path': 'z.txt', 'size_bytes': 3}])
        self.assertEqual((report['count'], report['total_bytes']), (2, 3))
        first = self.final.read_bytes()
        self.assertEqual(json.loads(first), report)
        self.assertEqual(pm.run(self.root), report)
        self.assertEqual(self.final.read_bytes(), first)
        self.assertEqual((self.data / 'z.txt').read_bytes(), b'xyz')
        self.assertEqual(sorted(p.name for p in self.data.iterdir()), ['a.txt', 'z.txt'])

    def test_names(self):
        for name in ('a.txt', 'log_1-a.txt', 'a' * 32 + '.txt'):
            with self.subTest(name=name):
                self.assertEqual(pm.validate_name(name), name)
        for name in ('A.txt', 'a.TXT', 'a.txt\n', '../a.txt', 'a/b.txt', 'a\\b.txt',
                     'c:a.txt', 'con.txt', 'nul.txt', 'com0.txt', 'lpt9.txt',
                     'a' * 33 + '.txt', 'é.txt', 'a.txt ', '.txt', 7, None):
            with self.subTest(name=name), self.assertRaises(pm.ManifestError):
                pm.validate_name(name)

    def test_bad_name_preserves_output(self):
        self.final.write_bytes(b'previous')
        self.put('invalid.csv', b'x')
        with self.assertRaises(pm.ManifestError):
            pm.run(self.root)
        self.assertEqual(self.final.read_bytes(), b'previous')
        self.assertEqual(list(self.root.glob('.manifest-*')), [])

    def test_file_limit(self):
        self.put('a.txt', b'x' * 4096)
        self.assertEqual(pm.run(self.root)['total_bytes'], 4096)
        old = self.final.read_bytes()
        self.put('a.txt', b'x' * 4097)
        with self.assertRaises(pm.ManifestError):
            pm.run(self.root)
        self.assertEqual(self.final.read_bytes(), old)

    def test_total_limit(self):
        for name in ('a.txt', 'b.txt', 'c.txt', 'd.txt'):
            self.put(name, b'x' * 4096)
        self.assertEqual(pm.run(self.root)['total_bytes'], 16384)
        self.put('e.txt', b'x')
        with self.assertRaises(pm.ManifestError):
            pm.run(self.root)

    def test_entry_limit(self):
        for i in range(64):
            self.put(f'f{i}.txt', b'')
        self.assertEqual(pm.run(self.root)['count'], 64)
        self.put('extra.txt', b'')
        with self.assertRaises(pm.ManifestError):
            pm.run(self.root)

    def test_directory_member(self):
        (self.data / 'nested.txt').mkdir()
        with self.assertRaises(pm.ManifestError):
            pm.run(self.root)
        self.assertFalse(self.final.exists())

    def test_missing_data_and_relative_root(self):
        self.data.rmdir()
        with self.assertRaises(FileNotFoundError):
            pm.run(self.root)
        with self.assertRaises(pm.ManifestError):
            pm.run(Path('relative'))

    def test_output_directory(self):
        self.final.mkdir()
        with self.assertRaises(pm.ManifestError):
            pm.run(self.root)
        self.assertTrue(self.final.is_dir())
        self.assertEqual(list(self.root.glob('.manifest-*')), [])

    def create_link(self, link, target, *, directory=False):
        try:
            link.symlink_to(target, target_is_directory=directory)
        except (OSError, NotImplementedError) as exc:
            self.skipTest(f'symlink capability unavailable: {type(exc).__name__}')

    def test_input_link(self):
        target = self.root / 'outside.txt'  # outside data, still inside private root
        target.write_bytes(b'keep')
        self.create_link(self.data / 'alias.txt', target)
        with self.assertRaises(pm.ManifestError):
            pm.run(self.root)
        self.assertEqual(target.read_bytes(), b'keep')
        self.assertFalse(self.final.exists())

    def test_output_link(self):
        target = self.root / 'keep.txt'
        target.write_bytes(b'keep')
        self.create_link(self.final, target)
        with self.assertRaises(pm.ManifestError):
            pm.run(self.root)
        self.assertEqual(target.read_bytes(), b'keep')
        self.assertTrue(self.final.is_symlink())

    def test_data_directory_link(self):
        self.data.rmdir()
        other = self.root / 'other'
        other.mkdir()
        (other / 'a.txt').write_bytes(b'keep')
        self.create_link(self.data, other, directory=True)
        with self.assertRaises(pm.ManifestError):
            pm.run(self.root)
        self.assertEqual((other / 'a.txt').read_bytes(), b'keep')
        self.assertFalse(self.final.exists())

    def test_dangling_output_link(self):
        missing = self.root / 'missing.txt'
        self.create_link(self.final, missing)
        with self.assertRaises(pm.ManifestError):
            pm.run(self.root)
        self.assertTrue(self.final.is_symlink())
        self.assertFalse(missing.exists())

    def test_simulated_scan_denial(self):
        self.final.write_bytes(b'previous')
        with patch.object(pm.os, 'scandir', side_effect=PermissionError('simulated')):
            with self.assertRaises(PermissionError):
                pm.run(self.root)
        self.assertEqual(self.final.read_bytes(), b'previous')

    def test_simulated_replace_failure(self):
        self.final.write_bytes(b'previous')
        self.put('a.txt', b'new')
        with patch.object(pm.os, 'replace', side_effect=PermissionError('simulated')) as replace:
            with self.assertRaises(PermissionError):
                pm.run(self.root)
            replace.assert_called_once()
            source, destination = replace.call_args.args
            self.assertEqual(source.parent, self.root)
            self.assertEqual(destination, self.final)
        self.assertEqual(self.final.read_bytes(), b'previous')
        self.assertEqual(list(self.root.glob('.manifest-*')), [])


if __name__ == '__main__':
    unittest.main()
```

The test suite contains real file creation, metadata, replacement and cleanup scenarios, plus two explicitly simulated failures. `patch.object(pm.os, ...)` temporarily changes a shared module attribute; keep this test single-threaded and narrow in scope. The scan-denial mock checks exception propagation; the replacement mock checks that a stage was created in the right directory, the correct destination was attempted, and no stage remains after failure. It does not establish the real behavior of a filesystem after a partially failed rename. Link tests call a real link operation and can skip on platforms lacking permission; a skip is not a pass. Test setup owns each directory and registers cleanup even when a later test fails.

### 11.6 Debugging and acceptance

Before considering the guided lab complete, manually trace a valid record, a zero-length file, a forbidden name, and an excessive total. Run the normal and optimized test suites and smoke driver. Inspect the exact output bytes, not just the parsed JSON. Confirm source files are unchanged and that no staging entry remains after a simulated publish failure. Record interpreter and OS identity, the local volume case probe, whether actual link creation worked, and the two CWD outputs. If your result differs, first compare the input fixture and absolute root, then inspect a traceback in a scratch environment. Do not replace `lstat` with `stat` to make a link test pass. Do not relax size checks or delete a failing test.

Acceptance: exact expected manifest; empty and boundary fixtures accepted; over-limit, invalid names and unsupported entries rejected; error propagation preserved; two CWD runs produce identical bytes; input remains intact; normal and optimized suites pass all supported tests; any unavailable operation is explicitly marked skipped/blocked. Learner evidence includes actual command output, a short explanation of the trust boundary, and at least one additional independent test. Do not report mastery merely because the supplied solution ran.

## 12. Cost model and engineering trade-offs

Let `n` be the number of direct directory entries, `L` the maximum filename length and `B` the payload bytes if content is read. The lab examines at most 64 accepted entries and potentially one extra to detect overflow. In an ordinary filesystem each metadata query has an OS-dependent cost; a network mount can make it much more expensive than Python arithmetic. In abstract terms, validation takes O(nL) text work and O(n) metadata requests, sorting O(n log n) comparisons (string comparison itself can cost O(L)), report serialization O(nL) bytes of identifier data plus numeric fields, and memory O(nL) for the retained rows and encoded output. Here lengths and numeric fields are bounded. It never reads B bytes of input, so its report does not establish content integrity. Size limits constrain logical data accounted for, not disk usage or an OS-level scanning budget. Directory enumeration may have its own buffering and blocking costs.

| Approach | Strength | Limitation |
|---|---|---|
| `Path.iterdir()` + `stat()` | Clear high-level code | May create more path objects and metadata calls; measure on target. |
| `os.scandir()` | May reuse directory entry metadata | Cached observations may become stale; lifetime and error handling matter. |
| `glob()` for convenience | Concise matching | Scan failures may be suppressed; unsuitable as sole completeness proof. |
| Metadata-only inventory | Low input-data I/O | No checksum, format validation or content proof. |
| Streaming content checksum | Detect many content changes | Reads file bytes; concurrent mutations still complicate snapshots. Hashing is a later lesson. |
| Same-directory replacement | Avoids writing partial report directly to final name | Overwrites intentionally; no durable multi-file transaction; can fail on OS constraints. |
| Pure path simulations | Cheap repeatable syntax tests on one host | Cannot verify permissions, links, case policy or native I/O elsewhere. |

### Demonstration 16 — Measure comparable scans (optional experiment)

```python
from pathlib import Path
from tempfile import TemporaryDirectory
import os
import timeit

with TemporaryDirectory() as folder:
    root = Path(folder)
    for i in range(128):
        (root / f'f{i}.txt').write_bytes(b'abc')

    def paths():
        return sorted((p.name, p.lstat().st_size) for p in root.iterdir())

    def entries():
        with os.scandir(root) as scan:
            return sorted((e.name, e.stat(follow_symlinks=False).st_size) for e in scan)

    a, b = paths(), entries()
    print('same:', a == b, 'records:', len(a))
    for label, operation in [('Path', paths), ('scandir', entries)]:
        samples = timeit.repeat(operation, repeat=3, number=10)
        print(label, round(min(samples) / 10 * 1000, 6), 'ms/scan')
```

Expected first line `same: True records: 128`; each subsequent timing is nonnegative and host-dependent. This benchmark assumes every fixture is a regular file and compares only name/size scans, not full manifest validation. Setup, file creation and deletion are excluded. Both operations sort the same output. The best of three batches reduces some scheduling noise but is not a representative latency distribution. OS caches, directory entry metadata availability, filesystem implementation and Python version affect results; `scandir` is not automatically faster in every case. This 128-file timing fixture is separate from the manifest lab's 64-entry policy. Do not scale it to an unbounded system directory.

## 13. Troubleshooting and portability verification

| Symptom | Investigate | Correct response |
|---|---|---|
| Works from IDE, fails from terminal | `Path.cwd()`, actual explicit root | Configure root explicitly; do not rely on IDE CWD. |
| `FileNotFoundError` | Relative base, missing parent, dangling link | Diagnose missing component; don't create directories without policy. |
| `PermissionError` | Actual operation, access policy, file sharing | Report and use authorized workspace; do not bypass or elevate. |
| `NotADirectoryError` | Parent is a file or wrong fixture shape | Correct structure; do not overwrite a conflicting object. |
| Unexpected duplicate filename | Case-insensitive volume or normalization | Define policy, reject conflict before writing. |
| `is_file()` true for a link | Follow behavior | Inspect `lstat` and type; do not dereference forbidden entries. |
| Empty glob but files expected | Pattern case and suppressed scanning errors | Verify explicit directory access; use failure-aware enumeration. |
| `os.replace` fails | Different volume, destination type, access/sharing | Stage in same directory and keep old output where possible; report failures. |
| Manifest differs across runs | Unsorted enumeration, volatile fields, newline/encoding | Sort logical names, fix serialization and contract. |
| Link tests skip on Windows | Link capability/privilege not available | Record skipped; obtain authorized test environment if required. |
| Pure Windows test passes on Linux | Only lexical behavior exercised | Execute actual tests on Windows before asserting support. |

A disciplined investigation: reproduce on a small private fixture; record version, environment and exact exception class; isolate representation from I/O; inspect the intended CWD and root; inspect entry metadata without following a link when relevant; check the contract and invariants; add a failing regression test; change the smallest responsible function; rerun normal and optimized suites. Do not print credentials or confidential directory names in shared logs. Use redacted identifiers rather than full machine paths where possible.

### Cross-platform verification matrix (fill with your own evidence)

| Scenario | Linux | Windows | macOS |
|---|---|---|---|
| Runtime version, native path class | Not yet recorded | Not yet recorded | Not yet recorded |
| Pure path grammar and join tests | — | — | — |
| Two child working directories | — | — | — |
| Case probe in target scratch volume | — | — | — |
| Metadata size + explicit UTF-8/LF | — | — | — |
| Real link creation and rejection | — | — | — |
| Real local replacement | — | — | — |
| Simulated PermissionError propagation | — | — | — |
| Normal/optimized unit tests | — | — | — |
| Cleanup and output non-mutation | — | — | — |

Mark each row pass, fail, skipped, blocked or not run, with evidence. Record actual OS version, Python version, and relevant filesystem type/configuration if known. A simulated denial never counts as actual access-policy testing. A pure Windows-path test on Linux belongs to the grammar row, not the Windows execution column. If the application supports only Linux, document that scope explicitly; otherwise a CI matrix or access to authorized test hosts is necessary. CI machines may also use different volumes from production, so targeted volume tests remain important. Do not claim a global filesystem guarantee from one machine.

## 14. Independent practical exercises

Implement these without copying the lab solution. Work in the same Python 3.13 scratch environment, with the standard library, generated data and a private temporary directory for every I/O test. No elevated privileges, real customer files, external tools or network services. Use the preceding lessons as references. Start with a written contract and a hand-calculated expected result. Run tests normally and with `-O`; keep failing evidence until you have corrected the bug. The expected results and hints below are not full solutions.

### Exercise 1 — Portable filename classifier (foundation)

**Objective:** Separate lexical rules from physical existence and build a pure testable policy function. Prerequisites: strings, functions, conditions, pure paths, explicit validation. Create `classify_name(value)` returning `'valid'` or one of `'type'`, `'empty'`, `'syntax'`, `'reserved'`. In this exercise the accepted grammar is a lowercase ASCII stem beginning with a letter, 1–16 characters, subsequent letters/digits/hyphens only, followed by `.json`. Reject reserved device stems from the lab including the extra `com0` and `lpt0`. Define priority of failure categories: exact `str` first, empty string second, grammar third, reserved fourth. Do not normalize, call OS APIs or create files from the input. A non-string value must yield `'type'` rather than a conversion.

| Input | Expected |
|---|---|
| `model-2.json` | valid |
| `a.json` | valid |
| `abcdefghijklmnop.json` | valid |
| `abcdefghijklmnopq.json` | syntax |
| `../model.json` | syntax |
| `Model.json` | syntax |
| `com1.json` | reserved |
| `a.json\n` (actual newline) | syntax |
| `''` | empty |
| `None` | type |

**Decomposition and guided reasoning:** Draw a decision tree with four gates. Trace `'con.json'` through it; why should it pass grammar but fail policy? Trace `True`; why not use `str(value)`? Verify the 16-character boundary and use full-match rather than a substring match. **Independent task:** write the function, 12+ independent tests and a short explanation of why the pure Windows path class is not a complete name validator. Hints in order: use exact type; isolate the suffix; restrict the stem with a bounded character set; apply a separate reserved-name set. Cost: O(L) scan for bounded names (the regex should reject overlong input without collecting it); O(1) auxiliary data for the fixed grammar. No I/O is needed. Acceptance: all supplied cases and your additional edge cases pass, no source coercion, no silent repair, exact classification in both execution modes. Explain how the policy intentionally differs from real OS support.

### Exercise 2 — Explicit-root text reader (intermediate)

**Objective:** Eliminate CWD assumptions and bound I/O. Prerequisites: Module 07 text/encoding and 14.10 subprocess. Design `read_status(root)` to read exactly the fixed regular file `status.txt` below an absolute trusted private root. Allow 0–256 bytes, UTF-8 strict decoding, with no newline normalization: preserve decoded text exactly. Return the string. Use binary mode and a read of at most 257 bytes to enforce the budget rather than relying exclusively on metadata, which can become stale. Forbid ordinary symlinks and junctions; do not claim race-safe handling. Raise a specific contract error for an oversized file, invalid root or non-regular entry; propagate missing/denied/Unicode errors. Do not create missing files or truncate any existing data.

**Fixture:** two directories each have a `status.txt`; one contains `b'ready\r\n'` and the other `b'other'`. Launch your script twice from different child CWDs using the same absolute root. Expected value in both runs: `'ready\r\n'` (seven bytes). Add empty, exactly 256 bytes, 257 bytes, malformed UTF-8 (`b'\xff'`), missing, directory, and a real symbolic-link case when permitted. Inject a `PermissionError` at the file-open boundary, labeling it simulated. **Trace:** root selection -> metadata guard -> bounded read -> length check -> decode -> close. **Hints:** use `with`, keep the byte cap separate from character count, use an absolute argument, and catch only errors you can handle. **Independent deliverables:** implementation, fixed smoke driver, automated tests, test log and a note on actual vs simulated portability. Time O(min(B,257)) plus OS overhead, bounded data memory, no automatic proof against replacement races. Acceptance: exact preservation of CRLF, identical CWD results, explicit errors, no file changes, clean fixture removal. Explain why reading a whole file then checking length would violate the cap.

### Exercise 3 — Metadata compare without reading payload (intermediate)

**Objective:** Distinguish metadata from content and design a deterministic comparison. Prerequisites: dictionaries, stable ordering, manifest lab. Given two independently validated report dictionaries from the lab, return a dictionary with sorted `added`, `removed`, `size_changed` and `same_size` lists of identifiers. Assume schema 1 reports meeting the exact contract; if accepting arbitrary reports is a feature you add, validate every field first, including duplicate names and numeric types. Never treat `same_size` as `unchanged_content`. Do not touch a filesystem during comparison; tests may generate reports in temporary directories separately.

| Name | Old bytes | New bytes |
|---|---:|---:|
| alpha.txt | 3 | 3 |
| beta.txt | 4 | — |
| gamma.txt | 1 | 2 |
| zeta.txt | — | 0 |

Expected: `added=['zeta.txt']`, `removed=['beta.txt']`, `size_changed=['gamma.txt']`, `same_size=['alpha.txt']`. Create a test changing the contents of `alpha.txt` from `b'abc'` to `b'xyz'` to show why metadata does not prove equality. Test empty reports, all removed, all added, equal reports, reversed input ordering (if allowed by your helper contract), and zero lengths. Do not compare only total bytes. **Design hint:** index by name, compare set differences and common keys, sort each result. **Independent task:** implement it and a second slow loop-based oracle for small cases. Test that inputs are unmodified. Time roughly O(n+m) expected dictionary work plus sorting of the result names; memory O(n+m), with the lab bounds. Deliver code and tests, expected/actual comparison table, and a limitation statement. Acceptance: correct partition of names and no content-integrity claim; any unsupported schema explicitly rejected if you extend the boundary.

### Exercise 4 — Failure-aware report publisher (advanced)

**Objective:** Demonstrate resource ownership and rollback-style thinking for a single report. Prerequisites: `NamedTemporaryFile`, `os.replace`, explicit exceptions and `unittest.mock`. Implement a helper `publish_status(root, payload)` for a private absolute workspace. Accept bytes of length 0–512 only (strict bytes type). Publish to fixed `status.bin`; allow ordinary missing/existing regular output, reject a directory or link. The helper may replace its own report, never inputs; stage in the same destination directory, close before replacement, attempt cleanup in `finally`. Return the final path. Do not implement cross-filesystem fallback or claim power-loss durability.

Normal fixture: existing `status.bin` contains `b'old'`, payload `b'new'`; expect new bytes and no stage. Boundary: 512 bytes allowed, 513 rejected before stage creation. Invalid: non-bytes, relative root, existing directory, real symlink when supported. Simulated failure: replace raises `PermissionError`; old bytes unchanged and no stage remains. Also test a serialization/validation error before staging and a simulated write failure after creating a stage; ensure your mock actually exercises that branch. **Hints:** draw the lifecycle and identify exactly who owns the staging path; use a test double only for the relevant failing call; after exiting the patch, check actual files. **Independent task:** implement and test; intentionally remove cleanup in a temporary copy and check that a real test fails. Cost O(B) small write and memory; OS metadata and rename costs are environment-dependent. Clean all test fixtures, no actual permission modifications. Acceptance: normal, boundary and failure scenarios pass, defect detected, original restored, no new residual files; explain why atomic visibility is different from durability and from an atomic multi-file operation.

## 15. Integrated mini-project — Portable inventory comparison CLI

### 15.1 Problem, scope and architecture

A local dataset preparation job creates a small directory of text artifacts. A developer needs a repeatable inventory and a size-based comparison against a previously recorded snapshot. Build a standalone local CLI that can create and compare inventories independent of the terminal location. This is a preparation exercise for the Module 14 file-and-time toolkit; it is not that full module project or a production backup system.

Prerequisites: guided lab, Modules 06/07 and lessons 14.09, 14.10, this lesson's naming policy and Exercise 3. Tools: Python 3.13 standard library only, terminal and editor, `unittest`, JSON, local private fixture directory. No web, database, packages or paid infrastructure. Use your own scratch source and tests, not new curriculum files. Keep the implementation small. Synthetic data only. No recursion, external input roots, hostile mounts, cross-volume rename, concurrent writers, checksums, content equivalence, or crash-durability claims. No persistent modifications outside your disposable workspace.

```text
CLI arguments (explicit absolute trusted root)
      | parse + validate mode
      +-- snapshot --> validate names/types/limits --> build report --> publish manifest.json
      |
      +-- compare --> validate previous manifest --> build current report (read-only)
                               |                                 |
                               +-- compare identifiers + sizes --+
                                                    |
                                           stable JSON on stdout
```

### 15.2 Functional and data contracts

- `snapshot ROOT` generates the exact schema-1 report from the lab, applying the same flat file names, type rules and limits. Write only `manifest.json` via a same-directory stage. Print a short summary to stdout.
- `compare ROOT` reads the previous fixed `manifest.json` (ordinary regular file only, no links/junctions), validates it and builds the current metadata-only report. It must not overwrite the previous report. Print the four sorted comparison lists from Exercise 3 as compact JSON followed by LF (or define text stdout newline translation explicitly). No arbitrary output paths.
- Enforce a 16 KiB cap on the previous report read (read at most 16 KiB + one byte), reject invalid UTF-8, invalid JSON, duplicate JSON object fields, unexpected keys, wrong schema, invalid names, duplicate identifiers, unsorted identifiers, Boolean/non-integer sizes and counters, or totals not equal to the derived sums. Enforce the lab's size/count constraints. Do not trust metadata alone to bound the read. JSON parsing can fail for deeply nested content; classify `RecursionError` as invalid report at this narrow parsing boundary and never treat parser errors as a valid empty manifest. The size cap is not a parser sandbox. Input is an application-owned report, not arbitrary hostile JSON.
- Validation policy is fail-fast; no report on invalid input. Exit 0 success, 1 known application/OS failure, 2 invalid CLI syntax (argparse). Diagnostics to stderr without private paths or complete input dumps. Unexpected bugs should remain observable in local debugging.
- Test the two commands from distinct child CWDs. Do not change CWD inside the application. Preserve exact LF/UTF-8 for persisted report bytes. Make the comparison pure and independently testable. The CLI may accept a root containing spaces when passed as a single argument; do not construct shell command strings.

Example before snapshot: `a.txt=b'abc'`, `b.txt=b'xy'`. Snapshot yields 2 records, 5 bytes. Then in the private fixture change `a.txt` to `b'abcd'`, remove `b.txt`, add empty `c.txt`. Compare expected output:

```json
{"added":["c.txt"],"removed":["b.txt"],"size_changed":["a.txt"],"same_size":[]}
```

The comparison must not rewrite the previous snapshot; rerunning it gives the same result until input changes. A same-size content edit is reported under `same_size`, not a content check. Scope `data` has at most 64 accepted entries. Previous report size is bounded. Time is dominated by metadata scan plus sorting; reading/parsing the previous bounded report adds work proportional to its byte count under ordinary JSON structure. Do not assert worst-case parser memory exactly equals file size. No process-wide memory quota is implemented.

### 15.3 Implementation plan and independent testing

1. Write the exact schema and failure table first. Define an application error class and a pure validator for report objects; manually trace empty and duplicate reports.
2. Reimplement the manifest builder from your own reasoning without the guided solution visible; use the lab as a behavioral reference afterward.
3. Build a bounded previous-report reader, reject duplicate object keys using an appropriate JSON decoding hook, and validate the decoded structure. Keep parsing and domain checks separate. Add tests before composing the CLI.
4. Implement the pure comparison with an independent slow reference for small fixtures. Do not conflate equality of metadata with content equality.
5. Implement a single-file publisher and separate CLI actions. In compare mode inspect output file bytes before and after to verify no write occurred. Reuse the prior subprocess lesson for fixed-script invocation.
6. Test normal and optimized modes, two CWDs, and fixtures containing spaces in the root name. Run a local case probe and link capability check. Record actual OS/runtime/version and untested hosts.
7. Review code for global CWD/environment mutation, broad exception swallowing, path joins with unvalidated input, uncontrolled recursion, unbounded reads, stale checks and accidental overwrite. Improve only after you can explain the defect.

| Test scenario | Required outcome |
|---|---|
| Empty dataset snapshot and compare | Count/total zero; all lists empty. |
| Example change above | Exact expected comparison; previous snapshot bytes unchanged. |
| Exactly 64 zero-byte files | Snapshot valid. |
| 65 entries or oversized input file | Failure; existing report unchanged. |
| Previous report missing or malformed | Compare fails; no auto-generated replacement. |
| Duplicate report field or duplicate name | Explicit invalid-report failure. |
| Report with `true` as size/count | Reject; do not treat bool as integer. |
| Invalid Unicode or report >16 KiB | Fail before accepting a report. |
| Different child working directory | Same results with explicit root. |
| Existing output link / wrong type | Refuse; no target changes. |
| Simulated replace error | Failure, old report preserved for this simulation, stage removed. |
| Actual link feature unavailable | Record skip, not pass. |

**Deliverables:** source code, automated tests, short README in your private exercise workspace, exact example input/output, normal/optimized test logs, cross-platform evidence matrix and limitations. At least 20 independently designed tests across the functional requirements, including failure and mutation checks; no mandatory external dependency. **Acceptance:** all required outcomes, no source-file mutation, compare mode preserves previous manifest, no unauthorized filesystem operations, all supported tests pass, scope and actual host results documented. Stop and remediate if any data-loss risk, unbounded read or false success remains. This project's implementation is yours; do not request a complete AI solution before your own attempt.

## 16. Knowledge assessment and AI-assisted coding verification

Answer before using the earlier tables. For each practical answer, explain the invariant and one failure scenario. Target at least 24 of 30 correct with all safety-critical questions correct (marked *). These are instructional thresholds, not a professional certification.

| # | Question |
|---:|---|
| 1 | Distinguish a path representation from an opened file object. |
| 2 | When would you use `PureWindowsPath` rather than `Path`? |
| 3 | What does `os.fspath` return, and what does it not do? |
| 4 | Explain `C:data` versus `C:/data` in Windows syntax. |
| 5* | Why can joining a trusted root and an unvalidated name escape the intended root? |
| 6* | Why is `commonprefix` not a safe containment check? |
| 7 | Predict `PurePosixPath('a/b/../c').parts`. |
| 8 | Distinguish `Path.absolute()` and `resolve(strict=True)`. |
| 9* | Explain the TOCTOU race between validation and open. |
| 10 | Why can the same script read different files from two CWDs? |
| 11 | When is `__file__` useful, and why isn't it a universal application root? |
| 12 | What are the differences between `os.getcwd` and `Path.cwd`? |
| 13* | Why is changing CWD or umask inside a library problematic? |
| 14 | How can environment-variable naming differ between platforms? |
| 15* | Why should a shared diagnostic never dump the whole environment? |
| 16 | Explain the narrow filename policy and why it rejects legal POSIX names. |
| 17 | Why does equality of pure Windows paths not establish actual disk identity? |
| 18 | Predict the UTF-8 byte size of `café\n` with explicit LF. |
| 19 | Explain `st_size` versus physical storage allocation. |
| 20 | Explain `0o640` under POSIX semantics and why it cannot define Windows ACLs. |
| 21* | Why is `os.access` not sufficient authorization for subsequent open? |
| 22 | What is the difference between `stat` and `lstat` for a dangling link? |
| 23* | Why don't ordinary symlink checks prove that a workspace is sandboxed? |
| 24 | Why might an empty `glob` result be misleading in 3.13? |
| 25 | Explain why enumeration needs explicit ordering and a resource budget. |
| 26* | Why should the temporary report be in the same directory as the destination? |
| 27* | Distinguish atomic rename visibility from crash durability. |
| 28 | Compare `os.name`, `sys.platform` and `os.supports_dir_fd`. |
| 29* | What does a simulated `PermissionError` test prove, and what does it not prove? |
| 30* | Which evidence is necessary before you claim actual Windows and macOS support? |

Review your answers against sections 2–13. For missed questions, run a small relevant example, rewrite the explanation in your own words and add a test when appropriate. Do not count recognizing the expected answer as independent mastery.

### Independent debugging challenge

An AI-generated inventory script proposes the following changes (illustrative pseudocode, not executable instructions):

```text
use current working directory if root is missing
strip '../' from supplied name and join with root
use glob and ignore permission errors
replace lstat with stat because is_file works for links
write the report directly to its final name
if the output has the same size, declare all content identical
report that Windows is supported because PureWindowsPath tests pass
```

Explain each defect, map it to a requirement and propose a test that would fail under that change. Then independently modify a temporary copy of your own program to introduce one safe logic defect (for example, remove the sort or use `>=` instead of `>` for the total limit). Run the unchanged tests, observe the failure, restore the correct code and run again. Do not introduce unsafe writes, weaken actual permissions, or operate outside the test fixture. If tests fail to catch the defect, improve the test suite rather than declaring success.

Use AI only after you have attempted the task: ask it to explain an error, critique an explicit design contract or suggest additional edge cases. Never let it silently change input limits, remove tests, replace real filesystem tests with mocks, or mark skipped cases passed. Review every suggested command; reject destructive operations and any proposal to run with elevated privileges. Verify library claims against the documentation for your Python version and against actual execution. Keep a short record of original code, suggested change, independent reasoning, tests before/after, and unresolved limitations. A generated response is not itself evidence that a file was tested.

## 17. Mastery gate and engineering transfer

You are ready to proceed when you can independently implement the mini-project and meet its acceptance criteria, explain all safety-critical questions, run the same script from two distinct CWDs, interpret actual metadata and permission limitations, and distinguish lexical simulation, mocked failure, and native OS tests. Evidence: your source, tests, actual outputs and platform matrix; a written trace of a failed publish; a non-mutation check; an explanation of the trust boundary; and a defense of your design without AI assistance. Any failed safety-critical requirement blocks mastery even if your numerical score exceeds 80%. If actual Windows/macOS hosts are unavailable, mark their execution as not run and limit your portability claim. Do not confuse that limitation with an error in the pure syntax model.

Remediation: if relative paths are wrong, repeat Demonstrations 1–5 and Exercise 2; if metadata or permissions are unclear, repeat Demonstrations 9–12 using only private fixtures; if output changes between runs, trace the sort and serialization contract; if stage cleanup fails, repeat the resource lifecycle diagram and Exercise 4. Reattempt failed assessments before moving on.

In software engineering, these ideas support reproducible build artifacts, platform-independent developer utilities and configuration loading. In data engineering they support batch manifests, local staging, dataset inspection and failure-aware ingestion. In ML/AI engineering they apply to model/checkpoint location, dataset paths, evaluation artifacts and reproducible pipeline jobs. A size manifest is a starting point, not content integrity, provenance or a model registry. A portable Python API does not remove OS-level constraints; specify supported behavior, keep boundaries small and test the actual environments.

The next scheduled lesson introduces `sqlite3` embedded databases. Reuse explicit application paths, handle lifetimes and failure reporting when opening database files; do not assume a filesystem rename is a substitute for a database transaction. Complete the present mastery gate before progressing.
