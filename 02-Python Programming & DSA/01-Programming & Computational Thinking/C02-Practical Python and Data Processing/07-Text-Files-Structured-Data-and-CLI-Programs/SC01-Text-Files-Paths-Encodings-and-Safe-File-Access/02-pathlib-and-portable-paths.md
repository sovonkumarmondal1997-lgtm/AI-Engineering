# 02 — pathlib and Portable Paths

**Discipline:** 02-Python Programming & DSA  
**Stage:** 01-Programming & Computational Thinking  
**Category:** C02-Practical Python and Data Processing  
**Module:** 07-Text-Files-Structured-Data-and-CLI-Programs  
**Subcategory:** SC01-Text-Files-Paths-Encodings-and-Safe-File-Access  
**File:** `02-pathlib-and-portable-paths.md`  
**Level:** Foundational → intermediate practical engineering  
**Teaching baseline:** Python 3.13; standard library only  
**Suggested study time:** 3–5 focused hours, including independent practice (estimate).

## 1. Purpose and learning outcomes

A Python program that reads `orders.txt` may work on your laptop and fail when a colleague runs it from another directory, when a CI job starts in a different workspace, or when an ML pipeline is deployed on Linux instead of Windows. The underlying file may be perfectly valid. The problem is that the program has not defined how it locates its inputs and outputs.

File 01 taught you how to operate on an open text stream. This lesson teaches you how to represent, construct, interpret and inspect the location passed to that operation. A portable file-processing program establishes an explicit base directory, uses platform-appropriate path operations, handles actual filesystem failures and avoids unintended writes.

By the end you should independently be able to:

- Describe absolute and relative paths, roots, drives, anchors, directories, path components and the current working directory (CWD).
- Construct paths using `Path`, `/` and `joinpath`, without manually inserting native separators.
- Inspect `.name`, `.parent`, `.parents`, `.parts`, `.stem`, `.suffix`, `.suffixes`, `.anchor`, `.drive` and `.root`; construct new names with `with_name`, `with_stem` and `with_suffix`.
- Distinguish lexical manipulation from filesystem access; compare `absolute()` and `resolve()` and explain strict resolution.
- Use `exists`, `is_file`, `is_dir`, `stat`, `mkdir`, `iterdir`, `glob` and `rglob` in controlled workspaces.
- Use a context-managed `Path.open()` and choose safe output creation instead of accidental replacement.
- Explain platform-specific path behavior, symbolic links, relative-to-base operations and the limitations of inspection as a security control.
- Demonstrate a working-directory bug, repair it by passing an explicit base path, and verify source preservation and failure behavior.

## 2. Prerequisites, scope and study method

| Prior learning | Required capability | Remediation if blocked |
|---|---|---|
| Computer Fundamentals: storage, OS, filesystem, terminal | Distinguish files, directories, processes and working directories | Navigate an authorized scratch folder; explain what a process inherits from its launcher. |
| C01 Module 02: strings and collections | Understand string literals, escaping, lists and tuples | Predict `repr('a\\nb')` versus `repr('a\nb')`. |
| C01 Modules 03–05: control flow, functions and collections | Filter entries and separate pure processing from I/O | Write a function that sorts and returns a list of names. |
| Module 06: exceptions and cleanup | Catch specific failures; use `with` and `finally` | Explain how `FileNotFoundError` differs from `PermissionError`. |
| Module 07 File 01 | Choose `r`/`x`, explicit UTF-8, and scoped file access | Reproduce the exclusive-creation and read-back example without AI. |

Entry diagnostic: (1) Is `Path('data/input.txt')` an open file? (2) Which directory does a relative path start from? (3) Does a successful `exists()` prove that a subsequent read will succeed? (4) What happens when `open(..., 'x')` targets an existing file? Answer before continuing. If unsure, revise File 01 and the relevant OS foundations. The first three answers are no, the process CWD, and no; the fourth is an exclusive-creation failure (`FileExistsError` for an existing ordinary file).

Scope boundaries: File 05 owns detailed encodings/newlines; File 12 owns untrusted filename validation, containment and safe publication; File 10 owns large-input bounds. CSV/JSON/JSONL and CLI arguments are separate lessons. Module 14 owns more advanced filesystem tools and portability review, Module 17 owns hardened secure coding, Module 19 owns concurrency, and Module 21 owns profiling. This lesson previews risk without claiming to solve adversarial filesystem access. The object terminology is usage-level; class internals belong to C03.

Study sequence: understand the model → predict outputs → run demonstrations separately → trace CWD and path changes → modify one case → complete guided and independent exercises → mini-project → assess and record evidence. Do not use an AI-generated solution for the independent tasks before attempting them.

## 3. Environment and practical safety

```sh
python --version
python -c "import sys; print(sys.executable)"
```

Use a supported Python 3.13 patch version. If your launcher is `python3` or `py -3.13`, substitute it consistently. No dependency installation, network access, elevated privileges, or cloud services are needed. Save numbered Python examples as separate scripts in a learner-owned scratch folder outside the curriculum tree; execute with `python demo01.py` (replace the number). All executable demonstrations are standalone. `TemporaryDirectory` supplies a fresh workspace for each run; fixtures are deliberately synthetic and tiny.

Safety contract for all demonstrations and exercises:

- Operate only in a newly created private temporary directory and fixed, lesson-defined names. Do not substitute home, production, shared or externally supplied paths. Do not follow links from unknown sources.
- Budget: at most 20 fixture entries, each text file at most 1 KiB (UTF-8 bytes), less than 32 KiB total generated content; a few seconds on a typical local system is an expectation, not an enforced timeout. The fixtures are controlled by construction; these are not guards for arbitrary directories. If a run exceeds 30 seconds, stop and inspect your scratch environment rather than retry blindly.
- Use `x` to create files, `r` to read, no real-file deletion or replacement. A few demonstrations intentionally create and clean up temporary data; the only automatic recursive cleanup is the context manager's own workspace. Do not run the examples with administrator/root privileges just to avoid permission errors.
- Close file handles before temporary directory cleanup. If changing CWD in a demonstration, restore it in `finally` before cleanup; never change CWD in a concurrent application for this purpose. A terminated process or cleanup error may leave scratch residue. Inspect only your own temporary workspace before authorized removal.
- The optional symlink demonstration creates a link only to another synthetic fixture within the same temporary directory. If unsupported or denied, record a skipped capability rather than elevating privileges or modifying policy. Never resolve then open a demonstrated escape target.
- Failure to access a path is not proof of missing data; report the real operation and failure. Do not print sensitive absolute paths or raw external contents in production diagnostics.

## 4. Filesystem mental model and terminology

Imagine a tree of named directory entries. A directory lets you find entries by name. A file stores bytes; a path describes a route to an entry. A symbolic link is an entry referring to another path. On many filesystems several names can refer to the same underlying object. A path is therefore not a permanent identity, a permission token, or an open resource.

```text
workspace/                       <-- application base directory
├── data/
│   ├── orders.txt               <-- input file
│   └── archive/
│       └── old.txt
└── reports/
    └── summary.txt              <-- output file

Path object -> OS path lookup -> opened file object -> read/write bytes as text
              (may fail)           (owns a resource; close it)
```

| Term | Meaning | Example |
|---|---|---|
| Component | One portion of a path | `data` in `data/orders.txt` |
| Directory | Container of named entries | `reports/` |
| Root | Starting directory of a filesystem path | `/` or `\\` as part of a Windows anchor |
| Drive | Windows volume designator or UNC share | `C:` or `\\server\share` |
| Anchor | Drive plus root, where applicable | `C:\` or `/` |
| Absolute path | Path with sufficient anchor for its flavour, independent of CWD | `/work/data.txt`, `C:\work\data.txt` |
| Relative path | Location interpreted relative to an appropriate base (normally CWD for ordinary filesystem calls) | `data/orders.txt` |
| `.` | Current directory marker | `./data` |
| `..` | Parent traversal component | `data/../reports` |
| CWD | Current working directory of a process | Launch directory, unless changed |
| Lexical operation | Manipulates path representation without checking storage | `.name`, `/`, `.parent` |
| Resolution | Consults filesystem to interpret a path, including links where applicable | `.resolve(strict=True)` |
| Metadata | Information about an entry, such as size or permissions | `p.stat().st_size` |
| Symlink | A named reference to another path | `alias.txt` referring to `orders.txt` |

A relative path is like directions starting from an assumed location. An absolute path has its starting anchor included, but it is not guaranteed to exist or be accessible. A Windows drive-relative path such as `C:orders.txt` is a special case, not the same as `C:\orders.txt`.

## 5. Constructing and manipulating paths

### 5.1 Why pathlib instead of string concatenation?

`pathlib` is in the standard library. `Path` selects the native concrete path flavour for your operating system. It stores a path representation, not file contents. The constructor does not create a file or check that it exists. Import it with `from pathlib import Path`.

Use `Path('data') / 'orders.txt'` rather than `'data' + '/' + 'orders.txt'` or `'data\\orders.txt'`. `/` is overloaded for path joining; it does not perform numerical division here. `Path('data', 'orders.txt')` and `Path('data').joinpath('orders.txt')` express the same simple join. Path objects can be passed to `open` because they support the path-like interface. `str(path)` produces a native-style string; `.as_posix()` produces a forward-slash representation for display or defined formats, not an OS conversion guarantee.

### Demonstration 1 — path composition and immutable transformations

```python
from pathlib import Path

p = Path('data') / 'incoming' / 'orders.tar.gz'
print(p.as_posix())
print(p.name)
print(p.parent.as_posix())
print(p.parts)
print(p.stem, p.suffix, p.suffixes)
print(p.with_suffix('.txt').as_posix())
print(p.with_name('new.txt').as_posix())
print(p.with_stem('backup').as_posix())
print(p.as_posix())
```

Expected output:

```text
data/incoming/orders.tar.gz
orders.tar.gz
data/incoming
('data', 'incoming', 'orders.tar.gz')
orders.tar .gz ['.tar', '.gz']
data/incoming/orders.tar.txt
data/incoming/new.txt
data/incoming/backup.gz
data/incoming/orders.tar.gz
```

Trace: the first join produces `data/incoming`; the second adds the filename. `name` returns its final component. `parent` removes one lexical component. `stem` removes the final suffix only, so the stem is `orders.tar`. `with_suffix` replaces only the last suffix and `with_stem` replaces the entire stem, retaining `.gz`. These operations return new paths; the original is unchanged. Nothing is created, moved or renamed.

| API | Result / meaning | Important limitation |
|---|---|---|
| `p.parts` | Tuple of components; anchored paths include anchor | Not raw split on `/` |
| `p.parent` | Immediate lexical parent | Does not resolve `..` or symlinks |
| `p.parents` | Indexable sequence of ancestors, nearest first | Stops at anchor or `.` |
| `p.name` | Last name, empty for anchor-only paths | Does not confirm type |
| `p.stem` | Name without final suffix | Not all suffixes removed |
| `p.suffix` | Final extension including dot, or empty | Filename convention, not validated format |
| `p.suffixes` | List of suffixes | `.tar.gz` has two in this example |
| `p.with_name(name)` | New path with replaced final name | Invalid name or missing final component can raise `ValueError` |
| `p.with_suffix(suffix)` | New path with changed extension; `''` removes it | Does not rename a file |
| `p.with_stem(stem)` | New path with new stem and retained final suffix | Not a filesystem operation |

For a leading-dot name such as `.env`, Python 3.13 has no suffix; `Path('README').suffix` is empty. Extension parsing is not format validation: a file called `report.csv` may contain arbitrary bytes. Version-sensitive unusual names (e.g. trailing dots) require explicit policy; do not assume newer versions behave identically.

## 6. Absolute, relative and cross-platform paths

### 6.1 Path flavours

`PurePosixPath` and `PureWindowsPath` are lexical tools. They allow you to inspect path grammar from a different OS without accessing that OS's files. `Path` is the native concrete path and has filesystem methods. A Windows-looking string passed to Linux `Path` is interpreted using POSIX rules, not Windows rules. Backslash is typically a separator on Windows but can be part of a POSIX filename. Python string literals also interpret escapes such as `\n` and `\t`; use raw strings for illustrative Windows path literals (a raw string cannot end with an odd number of backslashes).

### Demonstration 2 — anchors and join semantics without filesystem I/O

```python
from pathlib import PurePosixPath, PureWindowsPath

p = PurePosixPath('/work/data.txt')
w = PureWindowsPath('C:/work/data.txt')
print(p.anchor, p.is_absolute())
print(w.drive, w.root == '\\', w.is_absolute())
print(PureWindowsPath('C:data.txt').is_absolute())
print(PureWindowsPath('/data.txt').is_absolute())
print(PureWindowsPath('//server/share/data.txt').is_absolute())
print((PurePosixPath('/base') / '/other').as_posix())
print((PureWindowsPath('C:/base') / '/other').as_posix())
print((PureWindowsPath('C:/base') / 'D:/other').as_posix())
print(PurePosixPath('a//./b/../c').as_posix())
print(PureWindowsPath('A.txt') == PureWindowsPath('a.txt'))
print(PurePosixPath('A.txt') == PurePosixPath('a.txt'))
```

Expected output:

```text
/ True
C: True True
False
False
True
/other
C:/other
D:/other
a/b/../c
True
False
```

The first Windows path includes a drive and root; `C:data.txt` includes a drive but no root, and `/data.txt` includes a root but no drive. A UNC path has a server/share anchor. These are lexical examples, not remote connection attempts. A later anchored segment may discard some or all earlier components. Notice also that ordinary redundant separators and `.` may be normalized but `..` remains. Removing it blindly could change the meaning when a preceding component is a link.

**Engineering consequence:** Joining an externally supplied string to a trusted base is not enough to keep access inside that base. Do not interpret `base / supplied_name` as a sandbox. Detailed rejection and containment policies are the subject of File 12.

### 6.2 Portability is broader than separators

| Concern | POSIX-like systems | Windows systems | Design approach |
|---|---|---|---|
| Native separator | `/` | `\` (many APIs accept `/`) | Join components with `Path` |
| Anchors | `/` | Drive-root or UNC; drive-relative special cases | Inspect correct flavour, avoid hard-coded roots |
| Case | Often sensitive | Often insensitive | Do not rely on names differing only by case |
| Filename rules | NUL and `/` not allowed as ordinary filename contents | Additional restricted characters, reserved device names, trailing-dot/space handling | Use conservative controlled names |
| Symlinks | Support depends on filesystem and permissions | Support and privilege/policy vary | Detect capabilities and test on target OS |
| Long paths and permissions | Filesystem and OS dependent | Filesystem, OS and configuration dependent | Keep names modest; handle failures |

Path flavour equality is not a test of real filesystem identity. Filesystems may have case settings different from their host defaults. Choose lower-case ASCII names with letters, digits, hyphens, underscores and a clear extension for these exercises. International filenames can be legitimate; the narrow naming convention is a lab policy, not a universal security validator. Filesystem name encoding is also distinct from the text encoding used to read file contents.

## 7. Working directory versus project directory

A process has a CWD. The shell or launcher usually sets it; Python does not automatically change it to the directory containing your script. `Path.cwd()` returns the current directory. `Path('.')` represents a relative path to the CWD at use time. `Path(__file__).resolve().parent` commonly identifies the directory of a normal script file, not necessarily a repository root; `__file__` can be unavailable in interactive sessions/notebooks, and packaged resources can need different APIs. `Path.home()` finds a user's home directory; do not use it for these exercises. `Path('~/data')` does not expand `~` automatically; `.expanduser()` requests that expansion and may fail.

Consider a script at `project/tools/read.py`, input at `project/data/orders.txt`, invoked from `project/` or `project/tools/`. A relative `data/orders.txt` targets different locations in those two launches. The script path and CWD are independent. Prefer explicit application root passed to an I/O function, or deliberately document a caller-relative contract. An explicit root is testable and avoids global state.

### Demonstration 3 — reproduce and repair a CWD bug

```python
import os
from pathlib import Path
from tempfile import TemporaryDirectory

with TemporaryDirectory() as tmp:
    root = Path(tmp).resolve()
    a = root / 'a'
    b = root / 'b'
    a.mkdir()
    b.mkdir()
    with (a / 'input.txt').open('x', encoding='utf-8', newline='\n') as f:
        f.write('alpha\n')
    relative = Path('input.txt')
    stable = a / relative
    original_cwd = Path.cwd()
    try:
        os.chdir(a)
        print(Path.cwd().name, relative.read_text(encoding='utf-8').strip())
        os.chdir(b)
        try:
            relative.read_text(encoding='utf-8')
        except FileNotFoundError:
            print('b: relative input missing')
        print(Path.cwd().name, stable.read_text(encoding='utf-8').strip())
    finally:
        os.chdir(original_cwd)
    print('cwd restored:', Path.cwd() == original_cwd)
```

Expected output:

```text
a alpha
b: relative input missing
b alpha
cwd restored: True
```

Trace table:

| Step | CWD | `relative` represents | Actual target / result |
|---|---|---|---|
| First read | `root/a` | `input.txt` | `root/a/input.txt`: alpha |
| Second read | `root/b` | Same object | `root/b/input.txt`: missing |
| Third read | `root/b` | Stable absolute path used instead | `root/a/input.txt`: alpha |
| Cleanup | Original directory | No active file handle | Temporary directory can be removed |

`read_text` is a convenient whole-file read for the tiny known input. It opens and closes the file internally. For larger files use scoped `open` and later streaming techniques. `.strip()` here removes the final newline for human-readable display only; do not apply it blindly to data fields.

## 8. Directory creation and filesystem inspection

### 8.1 Creating directories

`p.mkdir(mode=0o777, parents=False, exist_ok=False)` requests a directory. The default does not create missing parents and errors when an entry already exists. `parents=True` permits creating missing intermediate directories. `exist_ok=True` allows an existing directory, not an ordinary file with the same name. POSIX permission mode is affected by umask and filesystem rules; it is not a portable access-control guarantee. Existing directories are not made private by passing a mode. Directory creation may leave some parent directories behind if a later step fails.

### Demonstration 4 — create a controlled directory tree and inspect it

```python
from pathlib import Path
from tempfile import TemporaryDirectory

with TemporaryDirectory() as tmp:
    root = Path(tmp)
    data = root / 'data' / 'incoming'
    try:
        data.mkdir()
    except FileNotFoundError:
        print('parent missing')
    data.mkdir(parents=True)
    data.mkdir(parents=True, exist_ok=True)
    p = data / 'orders.txt'
    print('before:', p.exists())
    with p.open('x', encoding='utf-8', newline='\n') as f:
        f.write('a\nb\n')
    print('after:', p.exists(), p.is_file(), p.is_dir())
    print('directory:', data.is_dir())
    print('bytes:', p.stat().st_size)
    try:
        p.mkdir(exist_ok=True)
    except FileExistsError:
        print('file blocks directory')
    print(p.read_bytes() == b'a\nb\n')
```

Expected output:

```text
parent missing
before: False
after: True True False
directory: True
bytes: 4
file blocks directory
True
```

`stat().st_size` reports the byte size for this regular file, not the character count. The example writes LF explicitly so the four-byte expectation is stable across the intended platforms. `read_bytes` is used solely for exact fixture verification, not advanced binary processing.

### 8.2 Inspection and error contracts

| Method | What it tells you | What it does not prove |
|---|---|---|
| `exists()` | Whether a path refers to an existing entry by default following links | Ability to open later, authorization, safety |
| `is_file()` | Whether the target is a regular file | Contents match the suffix; target remains unchanged |
| `is_dir()` | Whether the target is a directory | Read/write access or completeness of its listing |
| `is_symlink()` | Whether the entry itself is a symbolic link | Absence of links in parent components |
| `stat()` | Metadata of target (normally follows symlinks) | Atomic snapshot across multiple operations |
| `lstat()` | Metadata of the entry itself | Safety of later traversal |

For Python 3.13 these boolean methods may raise certain `OSError` exceptions, including permission errors; do not assume all failures become False. Missing paths and broken target links normally produce False for target-following queries. `exists(follow_symlinks=False)` (3.12+) inspects a link entry itself; `is_file` and `is_dir` have the keyword in 3.13. Later Python releases can change suppression rules. Actual operations remain authoritative. A permission denial is not the same as nonexistence.

## 9. Directory discovery, patterns and deterministic ordering

A directory can be scanned with `iterdir()`, which yields immediate children. `glob('*.txt')` selects matching immediate entries; `rglob('*.txt')` searches recursively. A matching path might be a directory named `archive.txt` or a symbolic link. A pattern is not a content validator. Sort when stable output order matters. The simplest deterministic policy here sorts by exact relative-name strings; never depend on enumeration order.

### Demonstration 5 — discover only regular text inputs in a tiny private tree

```python
from pathlib import Path
from tempfile import TemporaryDirectory

with TemporaryDirectory() as tmp:
    root = Path(tmp)
    (root / 'nested').mkdir()
    (root / 'folder.txt').mkdir()
    for name in ('b.txt', 'a.txt', 'notes.csv', 'nested/c.txt'):
        with (root / name).open('x', encoding='utf-8', newline='\n') as f:
            f.write('demo\n')
    print('children:', sorted(p.name for p in root.iterdir()))
    immediate = sorted(p.name for p in root.glob('*.txt') if p.is_file())
    recursive = sorted(p.relative_to(root).as_posix()
                       for p in root.rglob('*.txt') if p.is_file())
    print('immediate:', immediate)
    print('recursive:', recursive)
```

Expected output:

```text
children: ['a.txt', 'b.txt', 'folder.txt', 'nested', 'notes.csv']
immediate: ['a.txt', 'b.txt']
recursive: ['a.txt', 'b.txt', 'nested/c.txt']
```

Here `p.relative_to(root)` computes a lexical relative path because the enumeration yielded names beneath `root`. It does not resolve links or check physical containment. The fixture has no links by design. `is_file()` follows links by default, so this is **not** a secure filter for arbitrary trees.

Pattern basics: `*` matches a sequence within a component, `?` one character, `**` recursive components. `glob`/`rglob` can match dot-prefixed names; default case matching depends on flavour, and `case_sensitive=True` can request exact-case matching (3.12+). In Python 3.13, `recurse_symlinks=False` is the default for globbing: recursive `**` expansion avoids following directory links, but this is not a blanket no-link policy for all matching operations. Scanning `OSError` exceptions are suppressed by `glob`/`rglob` in 3.13. Therefore an empty or incomplete result is not proof of a readable, completely scanned directory. `iterdir()` can raise on inaccessible directories and is preferable for a strict single-level inventory, subject to change during the scan. For untrusted or huge trees, use explicit limits and later security guidance.

## 10. Lexical operations, absolute conversion and resolution

A path can contain `..` even after it is made absolute. `absolute()` anchors a path without resolving links or eliminating `..`. `resolve()` makes it absolute, resolves links and eliminates `..` as far as the chosen strict policy permits. With `strict=True`, missing components or link loops cause errors. With `strict=False` (default), unresolved remainder can be returned; this is not a guarantee the resulting path exists. In Python 3.13 link-loop behavior was aligned with other resolution errors (strict raises `OSError`, non-strict does not raise for the loop itself); earlier versions differed.

`relative_to(base)` calculates a lexical relative path if the given base is an ancestor (or equal); otherwise it raises `ValueError` by default. `is_relative_to(base)` is the boolean counterpart. It compares components, not filesystem identity; neither interprets `..` specially. `relative_to(..., walk_up=True)` (3.12+) can generate parent components, which is not a containment check. Use default behavior for this lesson.

### Demonstration 6 — lexical containment is not real containment

```python
from pathlib import Path, PurePosixPath
from tempfile import TemporaryDirectory

base = PurePosixPath('/work/data')
candidate = base / '..' / 'other.txt'
print(candidate.is_relative_to(base))
print(candidate.relative_to(base).as_posix())
print(PurePosixPath('/work/database').is_relative_to(base))

with TemporaryDirectory() as tmp:
    root = Path(tmp).resolve()
    data = root / 'data'
    data.mkdir()
    other = root / 'other.txt'
    with other.open('x', encoding='utf-8') as f:
        f.write('synthetic')
    candidate = data / '..' / 'other.txt'
    print('absolute keeps ..:', '..' in candidate.absolute().parts)
    print('resolved target:', candidate.resolve(strict=True) == other)
    print('resolved inside data:', candidate.resolve(strict=True).is_relative_to(data))
    missing = data / 'missing.txt'
    print('non-strict name:', missing.resolve().name)
    try:
        missing.resolve(strict=True)
    except FileNotFoundError:
        print('strict: missing')
```

Expected output:

```text
True
../other.txt
False
absolute keeps ..: True
resolved target: True
resolved inside data: False
non-strict name: missing.txt
strict: missing
```

Why this matters: the lexical candidate contains `data` as its prefix, but traversal actually goes to its parent. A naive string-prefix check also incorrectly accepts `/work/database` under `/work/data`. Component-based comparison fixes that particular error, not the `..` or symlink issues. Resolving both a known base and a candidate before comparison can detect escapes in a stable filesystem snapshot, but cannot prevent changes between check and open. This demonstration only inspects the escape candidate; it does not read through it.

### Demonstration 7 — optional symbolic-link observation

```python
from pathlib import Path
from tempfile import TemporaryDirectory

with TemporaryDirectory() as tmp:
    root = Path(tmp).resolve()
    target = root / 'target.txt'
    alias = root / 'alias.txt'
    with target.open('x', encoding='utf-8') as f:
        f.write('synthetic')
    try:
        alias.symlink_to(target.name)
    except (OSError, NotImplementedError):
        print('SKIP: symlink capability unavailable')
    else:
        print('link:', alias.is_symlink())
        print('file:', alias.is_file())
        print('same target:', alias.resolve(strict=True) == target)
        print('different lexical names:', alias != target)
```

Expected output if supported:

```text
link: True
file: True
same target: True
different lexical names: True
```

Otherwise the single `SKIP` line is expected and must be recorded as a skipped capability, not a pass of link behavior. The relative target name is interpreted from the link's containing directory, not necessarily the calling process's CWD. Link creation is the only optional filesystem capability here. Do not alter permissions or create links outside this workspace. Ordinary target-following checks see the file, while `is_symlink` sees the link entry. A broken link can exist as a directory entry even when target-following `exists` returns False.

## 11. Path-based I/O and the check-then-use problem

`Path.open(mode='r', encoding=...)` provides the same ordinary stream interface as `open(path, ...)`. Context management gives scoped ownership. `read_text(encoding=...)` returns a complete string; `write_text(data, encoding=...)` opens for writing and **replaces existing contents**. It is not appropriate for an output that must never be overwritten. Use `Path.open('x', ...)` instead. `read_bytes` and `write_bytes` operate on bytes; the latter also overwrites. Neither helper creates missing parent directories.

A check-then-use race occurs when the filesystem changes between observation and action. For example:

```text
T1: program checks output.exists() -> False
T2: another process creates output
T3: program opens output in 'w' -> truncates existing data
```

This is a conceptual trace, not a concurrent exercise. Use exclusive creation for no-clobber output at the actual open operation. It does not establish authorized path traversal, prevent partial output on write failure, guarantee crash durability or make directory parents trustworthy. Do not implement a catch-and-retry fallback from `x` to `w`. File 12 develops the next level of safe handling.

### Demonstration 8 — explicit base, specific failure and source preservation

```python
from pathlib import Path
from tempfile import TemporaryDirectory

with TemporaryDirectory() as tmp:
    root = Path(tmp).resolve()
    source = root / 'data' / 'orders.txt'
    output = root / 'reports' / 'summary.txt'
    source.parent.mkdir()
    output.parent.mkdir()
    with source.open('x', encoding='utf-8', newline='\n') as f:
        f.write('a\nb\n')
    before = source.read_bytes()
    try:
        with source.open('r', encoding='utf-8') as f:
            count = sum(1 for line in f if line.strip())
        with output.open('x', encoding='utf-8', newline='\n') as f:
            f.write(f'records={count}\n')
    except FileNotFoundError:
        print('required path missing')
        raise
    except PermissionError:
        print('file access denied')
        raise
    print(output.read_text(encoding='utf-8').strip())
    try:
        with output.open('x', encoding='utf-8') as f:
            f.write('replacement')
    except FileExistsError:
        print('existing output preserved')
    print('source unchanged:', source.read_bytes() == before)
    print('output unchanged:', output.read_bytes() == b'records=2\n')
```

Expected output:

```text
records=2
existing output preserved
source unchanged: True
output unchanged: True
```

Walkthrough: construct paths from the explicit root; create known directories; write the synthetic source; read and count; exclusively create output; attempt duplicate creation and observe rejection. No I/O path is supplied externally. A write or close error can leave an incomplete new file; stop and mark the run failed, and do not publish it as a successful artifact. The lesson does not implement rollback or atomic publication.

## 12. Systematic debugging and failure handling

| Symptom / exception | Possible cause | Diagnostic and corrective action |
|---|---|---|
| `FileNotFoundError` | Wrong CWD, missing source or parent, broken link | Check documented base and fixture creation; distinguish read from mkdir/open failure. |
| `FileExistsError` | Duplicate exclusive output, directory collision | Preserve existing entry, choose authorized new output or stop. |
| `NotADirectoryError` | Intermediate component is an ordinary file | Inspect controlled path components; do not delete it to continue. |
| `IsADirectoryError` or platform-specific access error | Tried to open directory as file | Check actual contract and exception; Windows may report differently. |
| `PermissionError` | Access rights or OS restrictions | Stop, confirm authorized workspace; do not escalate privileges. |
| `OSError` | Link loop, invalid filename, I/O fault or resource issue | Retain cause, identify failing operation, report safe category. |
| `ValueError` | Invalid path operation (e.g. `relative_to` on unrelated paths) | Recheck anchors/components and caller contract. |
| `UnicodeDecodeError` | Wrong text encoding or corrupt data | Check input format; do not fix by guessing or ignoring errors. |
| Empty glob results | No matches, wrong base/pattern, or suppressed scan errors | Verify base and policy with explicit inspection; do not assert completeness. |

Debug workflow: reproduce in a tiny synthetic workspace; record `python --version`, OS, CWD and intended base (redact real paths). Print `repr(str(p))` locally to expose escape characters. Compare the target's lexical and resolved forms only inside authorized fixtures. Trace the exact failing operation, catch only the expected failure, repair the base/contract and rerun positive and negative cases. Do not use `except Exception: pass` or silently create missing input files.

## 13. Design and resource trade-offs

Use explicit input and output roots as function parameters. Keep name selection and text transformation separable from filesystem effects. A function may accept a native `Path` contract and leave CLI parsing to a later boundary. Avoid changing process CWD in libraries. Do not store personal absolute paths in source code or commit local temporary artifacts.

```text
Caller (chooses authorized root)
    -> path construction (pure name operations)
    -> I/O boundary (actual open, errors, scoped cleanup)
    -> processing (strings, counts, validation)
    -> output boundary (exclusive creation, check result)
```

| Choice | Advantage | Limitation |
|---|---|---|
| `Path` with fixed components | Readable native joins and methods | Not security enforcement or remote URI handling |
| Relative to CWD | Natural for interactive tools | Fragile if launcher contract unclear |
| Explicit absolute base | Stable against CWD changes | Base must be supplied and authorized; not permanent identity |
| Script-relative path | Useful for source-tree examples | Not necessarily correct for notebooks/installed packages |
| `iterdir` | Single-level enumeration; explicit errors on failed directory access | Not recursive; concurrent changes not snapshot-consistent |
| `glob` / `rglob` | Concise pattern discovery | Suppressed scan errors, traversal cost, link/case policy |
| `read_text` | Convenient for small known files | Whole file allocated; no size limit |
| `open` in `x` | Protects existing output name | Partial new output possible; not transactional |

Complexity: let L be path representation length, N the number of visited directory entries, K the number of selected names, and S the total length of those names. Lexical work generally scales with path length; exact costs are implementation dependent. Filesystem operations add system calls and storage latency; resolution may consult multiple components and links. A single-level scan examines N entries; recursive scans can visit the whole tree, not just matching files. Sorting K names takes O(K log K) comparisons in the usual worst-case bound, with name-comparison cost depending on string length. Materializing names uses O(K + S) storage plus sort overhead. Reading a small text file of B bytes requires memory proportional to decoded text size plus buffers; streaming a line at a time does not guarantee bounded memory when a line is huge or state accumulates. These are theoretical models, not measured performance guarantees. Do not recursively scan large home directories or network shares for a benchmark.

## 14. Guided practical exercises

Each exercise uses Python 3.13, standard library, the private temporary workspace and limits in Section 3. Keep exercise scripts outside the canonical tree. Before coding, write the expected results; after coding, record actual outputs and negative checks. For all exercises, close handles and allow the temporary context to clean up; stop on unexpected failure. No external input paths or permission changes.

### G1 — Construct and inspect portable names (beginner)

**Purpose/prerequisite:** Sections 4–6; strings, tuples, path composition. **Task:** reproduce Demo 1 with `data/2026/report.csv.gz`, derive a sibling `summary.txt` and remove the final suffix. No files should be created. **Input contract:** fixed path components. **Expected:** name `report.csv.gz`, stem `report.csv`, suffixes `['.csv', '.gz']`; sibling `data/2026/summary.txt`; removed suffix `data/2026/report.csv`. **Guide:** construct using `/`, inspect `.parts`, use `.with_name` and `.with_suffix('')`. Trace original/new values. **Independent variation:** try `.env`, `README`, and unrelated bases; predict `relative_to` failure. **Hints:** inspect the final component first; do not split by separators. **Verification:** compare `as_posix()` and original unchanged, record `ValueError` for unrelated lexical bases. **Acceptance:** all expected names and negative case; explain why no I/O was needed. **Cost:** proportional to short path strings.

### G2 — CWD independence (intermediate)

**Purpose/prerequisite:** Section 7, `try/finally`, File 01. **Task:** adapt Demo 3 with two subdirectories both containing `input.txt`, with distinct contents `alpha\n` and `beta\n`. **Input/output:** relative path yields alpha under first CWD and beta under second; explicit absolute first path always yields alpha. Add a missing name and confirm `FileNotFoundError`. **Guide:** create fixtures with `x`, capture original CWD, change only inside `try`, restore in `finally`, and print names rather than absolute paths. **Independent variation:** raise a controlled `RuntimeError` inside the CWD block and confirm restoration in an outer handler. **Hints:** a relative `Path` object does not store the CWD; restoration must precede temporary cleanup. **Acceptance:** both relative results correct, stable result correct, missing path not silently created, CWD restored on success and injected failure. **Evidence:** trace table, transcript and cleanup observation. **Cost:** bounded tiny file reads. Never use this CWD-changing technique in concurrent code.

### G3 — Deterministic discovery (intermediate)

**Purpose/prerequisite:** Sections 8–9, loops, filtering/sorting. **Task:** adapt Demo 5 with `z.txt`, `a.txt`, `data.csv`, `nested/b.txt` and directory `not-a-file.txt`. **Expected:** immediate regular `.txt` names `['a.txt', 'z.txt']`; recursive names `['a.txt', 'nested/b.txt', 'z.txt']`. **Guide:** build directories first, create fixed files with `x`, filter `is_file`, convert relative names with `as_posix` and sort. **Independent variation:** empty directory returns empty list; a file used as a directory should raise on `iterdir()`. **Hints:** wildcard matches names, not entry types; avoid recursive scan outside the fixture. **Acceptance:** exact list ordering, no directory treated as file, empty and invalid-root cases differentiated; source files unchanged. **Cost:** N entries examined, selected names stored and sorted. **Evidence:** input tree and expected/actual comparison.

## 15. Independent programming exercises (solutions withheld)

Use the same environment, limits and cleanup rules. Design contracts and tests before implementation. These are independent tasks, not instructions to build the later CSV-to-JSON module project. Submit your own script, tests, exact fixture, trace, version and results. Hints are graduated; use only after attempting a solution.

### I1 — Portable input locator (beginner)

Implement `read_fixture(base)` for a caller-supplied trusted absolute `Path` to a private temporary directory. It reads fixed `data/message.txt` using UTF-8 and returns the exact text (including newline). Do not change CWD or create a missing input. **Fixture:** `hello\n`; expected exact string. **Cases:** valid fixture, empty file returns `''`, missing file raises `FileNotFoundError`, another CWD yields same result. **Hints:** (1) separate base and components; (2) use `Path.open('r', ...)` or `read_text`; (3) build the base from the temporary directory before CWD changes. **Tests:** compare returned text and source bytes, verify CWD unchanged and cleanup. **Debug:** if it works only from one directory, inspect the base used by the actual open. **Acceptance:** all cases pass and no source modifications. **Complexity:** O(B) read for trusted tiny input; no arbitrary-file support.

### I2 — Directory manifest (intermediate)

Implement `list_text_inputs(data_dir)` returning sorted, exact-case, immediate regular-file names ending in `.txt`; no recursive search. Contract: trusted private stable directory with no links; do not silently accept a missing/non-directory root. Use `iterdir()` and check each entry. **Fixture:** `z.txt`, `a.txt`, `notes.csv`, `upper.TXT`, and directory `archive.txt`. Expected `['a.txt', 'z.txt']`. Empty directory yields `[]`. Missing directory raises `FileNotFoundError`; non-directory raises `OSError` (record actual subclass). **Hints:** (1) use a loop; (2) compare `.suffix` exactly; (3) sort selected string names only after collecting. **Tests:** positive, empty, invalid roots, case policy and no nested content. **Debug:** avoid treating an empty glob as success for a missing root. **Acceptance:** deterministic exact names and actual failure propagation, all source bytes unchanged. **Cost:** O(N) inspection plus sorting selected names; fixture limit applies.

### I3 — Exclusive report writer (intermediate)

Implement `save_report(root, text)` with a trusted absolute temporary base, fixed `reports/result.txt`, and a pre-existing `reports` directory. Create the output exclusively, UTF-8 with LF. Return the resulting `Path` only after successful context exit. **Fixture:** text `ready\n`; expected exact bytes `b'ready\n'`. **Cases:** new output, duplicate target with sentinel bytes (must raise `FileExistsError`), missing parent (must raise `FileNotFoundError`), empty string allowed. **Hints:** (1) choose the mode based on the contract; (2) do not check then write in `w`; (3) leave recovery policy to caller. **Tests:** byte preservation, no implicit directory creation, no misleading success. **Debug:** mutation from `x` to `w` should fail a duplicate-target test on synthetic data only. **Acceptance:** all cases pass; explain that output may be partial after a failed write and that no crash guarantee was tested. **Cost:** O(B) write; controlled tiny text.

## 16. Integrated mini-project — portable text manifest utility

**Objective:** apply the lesson to a small data-ingestion preparation tool. This is an in-lesson exercise, not a new canonical project or a replacement for the later CSV-to-JSON CLI. Complete without AI-generated implementation. Use standard library only and prerequisites in Section 2.

### Contract and synthetic fixture

Implement `build_manifest(root)` with trusted absolute `Path`, private stable directory, no symlinks, only controlled tiny regular files and directories. Required `data/` exists; `reports/` may be absent. Enumerate immediate regular files with exact lowercase `.txt` suffix using `iterdir`, sorted by exact name. Each selected file is read as strict UTF-8 (whole-file allowed for lab fixtures). Count nonblank logical lines using `splitlines()` and `line.strip()` for this specific report policy; accept empty files. This is not a general CSV/JSON parser. Output fixed `reports/manifest.txt` in UTF-8, LF, exclusive creation. No output if input read/validation fails. Return the resulting path only on success. Existing output must remain untouched. No external paths or CWD changes in the implementation.

```text
root/
├── data/
│   ├── b.txt       content: two\n\nthree\n
│   ├── a.txt       content: one\n
│   ├── empty.txt   content: empty file
│   ├── ignore.csv  content: x,y\n
│   └── nested.txt/ (directory)
└── reports/        (optional at start)
```

Expected exact manifest (including final LF):

```text
a.txt: 1
b.txt: 2
empty.txt: 0
TOTAL: 3
```

For empty data directory, output `TOTAL: 0\n`. Output counts nonblank lines, not raw bytes or all physical lines. In this synthetic contract filenames are fixed simple names; do not extend to attacker-controlled names. Do not read any source that is a symlink; the private no-links precondition is required, not an adversarial check.

### Architecture and implementation guidance

1. Write a test plan first. Create fixtures with `TemporaryDirectory`, `mkdir` and exclusive text writes.
2. Build `data_dir` and `output` from the caller's root. Do not change CWD.
3. Separate listing/filtering, text counting and report formatting into small functions if useful.
4. Read and validate all selected tiny inputs before opening output. If a required read fails, propagate the actual failure. Avoid creating `reports/` until input processing succeeds.
5. Create output parent with `mkdir(exist_ok=True)` as needed; open output in `x`. Ensure successful close before returning. No replacement or fallback write mode.
6. Compare output bytes and pre/post input bytes, not just console messages. Run from two different CWDs using fresh workspaces. If a write/close error occurs, mark failed; a new partial file or directory may remain until workspace cleanup.

### Required verification matrix

| ID | Condition | Expected behavior |
|---|---|---|
| P1 | Fixture above | Exact manifest bytes, 3 total, sorted names |
| P2 | Empty data directory | Exact `TOTAL: 0\n` |
| P3 | Missing `data` | `FileNotFoundError`, no final output |
| P4 | `data` is an ordinary file | `OSError`, no final output |
| P5 | Existing manifest with sentinel content | `FileExistsError`, sentinel bytes preserved |
| P6 | Invalid UTF-8 in selected file (tiny `b'\xff'` fixture) | `UnicodeDecodeError`, no final output |
| P7 | Directory named `.txt` and non-text file | Excluded, no content read |
| P8 | Different caller CWD with explicit root | Same output from fresh fixture; caller CWD unchanged |
| P9 | Source integrity | All original source bytes remain identical |

Additional test: `reports` already exists as an ordinary file; expect an actual filesystem error and no replacement. Permission failures can be simulated using a tiny test double or observed only where naturally denied in an authorized workspace; label simulation separately. Do not use `chmod` on system files. No network, elevated access or large data. Complexity: listing/sorting plus O(total selected text bytes) processing, with bounded fixture-sized report/state. For unknown-size inputs or many names, redesign limits before use.

**Deliverables:** your scratch implementation, test code, expected/actual result table, input tree, sample output, source preservation evidence, cleanup observation, OS/version, design decisions and limitations. Use the available shared evidence templates when supplied. **Acceptance:** all mandatory cases pass, no overwritten input/output, CWD unchanged, no swallowed failure, explain every line and reproduce a variation unaided. A failed critical condition blocks mastery; do not average it away.

## 17. Automated verification — test the path contract

The following is a guided test demonstration, not a solution to the independent mini-project. It verifies a narrower example: a trusted-root text reader and exclusive fixed-name writer. `unittest` is previewed at use level; Module 09 teaches test architecture. The test case methods each receive a fresh directory through `setUp`; `addCleanup` registers removal even if a later setup operation fails. Test assertions are `unittest` methods, not production validation, and remain active under `python -O`.

### Demonstration 9 — executable test suite

Save this complete script as `test_paths.py` in your scratch folder. Run `python -m unittest -v test_paths` from that folder and repeat with `python -O -m unittest -v test_paths`. Do not run it against existing project data.

```python
import os
import unittest
from pathlib import Path, PurePosixPath, PureWindowsPath
from tempfile import TemporaryDirectory


def read_message(root):
    with (root / 'data' / 'message.txt').open('r', encoding='utf-8') as f:
        return f.read()


def publish_message(root, text):
    output = root / 'reports' / 'message.txt'
    with output.open('x', encoding='utf-8', newline='\n') as f:
        f.write(text)
    return output


class PathContractTests(unittest.TestCase):
    def setUp(self):
        workspace = TemporaryDirectory()
        self.addCleanup(workspace.cleanup)
        self.root = Path(workspace.name).resolve()
        (self.root / 'data').mkdir()
        (self.root / 'reports').mkdir()
        self.source = self.root / 'data' / 'message.txt'
        with self.source.open('x', encoding='utf-8', newline='\n') as f:
            f.write('hello\n')

    def test_read_exact_and_preserve(self):
        before = self.source.read_bytes()
        self.assertEqual(read_message(self.root), 'hello\n')
        self.assertEqual(self.source.read_bytes(), before)

    def test_missing_source(self):
        with self.assertRaises(FileNotFoundError):
            read_message(self.root / 'absent')
        self.assertFalse((self.root / 'absent').exists())

    def test_write_exact(self):
        self.assertEqual(publish_message(self.root, 'ok\n'),
                         self.root / 'reports' / 'message.txt')
        self.assertEqual((self.root / 'reports' / 'message.txt').read_bytes(), b'ok\n')

    def test_no_clobber(self):
        out = publish_message(self.root, 'sentinel\n')
        with self.assertRaises(FileExistsError):
            publish_message(self.root, 'unexpected\n')
        self.assertEqual(out.read_bytes(), b'sentinel\n')

    def test_missing_output_parent(self):
        with self.assertRaises(FileNotFoundError):
            publish_message(self.root / 'absent', 'ok\n')
        self.assertFalse((self.root / 'absent').exists())

    def test_cwd_independence(self):
        original = Path.cwd()
        try:
            os.chdir(self.root / 'reports')
            self.assertEqual(read_message(self.root), 'hello\n')
            self.assertEqual(Path.cwd(), self.root / 'reports')
        finally:
            os.chdir(original)
        self.assertEqual(Path.cwd(), original)

    def test_lexical_escape(self):
        base = self.root / 'data'
        candidate = base / '..' / 'reports'
        self.assertTrue(candidate.is_relative_to(base))
        self.assertFalse(candidate.resolve(strict=True).is_relative_to(base))

    def test_pure_path_flavours(self):
        self.assertFalse(PureWindowsPath('C:input.txt').is_absolute())
        self.assertTrue(PureWindowsPath('C:/input.txt').is_absolute())
        self.assertEqual((PurePosixPath('/base') / '/other').as_posix(), '/other')
        self.assertNotEqual(PurePosixPath('A.txt'), PurePosixPath('a.txt'))

    def test_directory_collision(self):
        with self.assertRaises(FileExistsError):
            self.source.mkdir(exist_ok=True)
        self.assertEqual(self.source.read_bytes(), b'hello\n')

    def test_invalid_utf8(self):
        malformed_root = self.root / 'malformed'
        (malformed_root / 'data').mkdir(parents=True)
        with (malformed_root / 'data' / 'message.txt').open('xb') as f:
            f.write(b'\xff')
        with self.assertRaises(UnicodeDecodeError):
            read_message(malformed_root)


if __name__ == '__main__':
    unittest.main(verbosity=2)
```

Expected summary in either mode (runtime and order may vary):

```text
Ran 10 tests in ...s

OK
```

Why these tests are useful: the write test verifies exact bytes rather than a printed success message; the duplicate test detects a dangerous mode change even if all ordinary writes work; the CWD test verifies the function does not depend on where it is called. The malformed UTF-8 test is a tiny failure fixture, not a general encoding test suite. Pure Windows tests exercise path grammar, not a Windows filesystem.

Mutation exercise: copy the script to a scratch-only version named `test_paths_mutation.py`; change only `publish_message` from `x` to `w`, run the copy and predict a failure in `test_no_clobber`. Restore `x`, rerun and compare. Do not edit or weaken tests to make the mutation pass. Do not apply the mutation to real files or the canonical lesson. Record expected failure, actual failure and regression result. A passing test suite is evidence for its tested contracts, not proof of all possible behaviors.

## 18. Engineering applications and AI-assisted verification

| Domain | Example application | What this lesson contributes | What is still required |
|---|---|---|---|
| Software/backend engineering | Local import/export, document generation | Explicit data/output directories and predictable failures | Authenticated upload handling, transactions, security controls |
| Data engineering | File ingestion and staging of daily batches | Deterministic manifest, suffix selection, source preservation | Schema validation, size bounds, distributed/object storage |
| DevOps/SRE | CI artifacts, configuration and log collection | Avoid CWD-dependent scripts; reliable scratch workspaces | Permissions, deployment policies, monitoring and failure recovery |
| ML/MLOps | Locate training datasets and experiment artifacts | Explicit dataset roots; no accidental run-artifact overwrite | Dataset lineage, artifact versioning, distributed execution |
| GenAI/agent engineering | Read evaluation fixtures, write experiment reports | Controlled input/output names and safe local paths | Untrusted tool inputs, sandboxing, access control, resource limits |
| AI infrastructure | Locate model metadata and benchmark reports | Reproducible local file layouts | Storage abstractions, concurrency, model format and device placement |

Illustrative scenario: an ML evaluation job runs from a CI workspace instead of the source repository. Its relative `data/eval.txt` works locally but fails in CI. Rather than searching the entire disk or changing CWD globally, establish a configured dataset root at the application boundary and pass that path to the reader. The reader should not silently create missing evaluation input. Output gets a run-specific path or an explicitly approved overwrite policy. Pathlib is appropriate for local filesystem paths; `s3://...` and HTTP URLs are not native filesystem paths merely because they look hierarchical. Use the corresponding storage or network interfaces in later disciplines.

### Reviewing AI-generated path code

Before accepting generated code, write your own contract, draw the directory tree and predict the path for two launch directories. Review every I/O operation, including helper methods that may overwrite. Check for absolute-segment replacement, `..`, `startswith`-based containment, `exists()` followed by destructive writes, implicit CWD changes, broad exception suppression and unbounded recursive scans. Review tests for missing failure cases, skipped tests and overly broad assertions. Never grant an agent permission to run operations outside the scratch workspace for this lesson.

Independent defence: implement I2 without AI, then use an assistant only to critique it. Preserve the original tests and create a holdout case with a directory named `archive.txt`. Explain every suggested change and reject suggestions that turn a missing directory into success or weaken no-clobber behavior. Prove that the negative tests can fail using the controlled mutation exercise. Do not present AI claims as observed results.

## 19. Knowledge assessment, mastery and next lesson

Answer without referring to the demonstrations; then compare with the answer cues. For coding questions, write and execute a minimal safe fixture rather than relying on verbal answers alone.

1. What is the difference between a path, a file and a file object?
2. Why can a path be constructed successfully even though its file does not exist?
3. What does `.suffix` return for `report.tar.gz`? What does `.stem` return?
4. Does `.with_suffix('.json')` rename a file?
5. Explain the output of `PurePosixPath('/a') / '/b'`.
6. Why are `C:report.txt` and `C:/report.txt` different?
7. Why can a relative path work from a shell but fail from an IDE?
8. What is the difference between CWD and script directory? When might `__file__` be unavailable?
9. Compare `absolute()` and `resolve(strict=True)`.
10. Can `is_relative_to()` alone reject a path containing `..` that escapes its base?
11. When would you use `mkdir(parents=True, exist_ok=True)`? What happens if the target is a file?
12. Why might `glob('*.txt')` return a directory or miss an inaccessible subdirectory?
13. Why can `exists()` return True and `open()` still fail?
14. What is the difference between `Path.write_text` and `Path.open('x')` for existing output?
15. Why does an exclusive creation test not prove atomic publication or crash durability?
16. How would you prove that a path-based function is independent of CWD?
17. Why do PureWindowsPath comparisons on Linux not verify Windows filesystem behavior?
18. Given 100 matching names, what additional work is introduced by sorting and collecting the names? Which assumptions matter?

### Answer cues (consult after your attempt)

1–4: path is a location representation; file is stored data; stream is an acquired resource. Construction is lexical. Final suffix `.gz`, stem `report.tar`; name transforms return new objects. 5–8: `/b` replaces the earlier POSIX anchor path; drive-relative is not fully anchored; launcher controls CWD; script-relative base differs and interactive code may not define `__file__`. 9–12: absolute conversion preserves `..`, strict resolve consults filesystem and can fail; lexical containment cannot interpret traversal; mkdir can create intermediate directories but not replace an existing file; patterns match names and 3.13 glob suppresses scanning errors. 13–15: access and state can change; `write_text` overwrites, `x` refuses an existing target; incomplete writes and persistence failures remain possible. 16–18: run with an explicit trusted base from different CWDs and verify results and unchanged CWD; pure paths model grammar only; collection memory scales with names and sorting comparison cost is typically bounded by O(K log K), plus comparison length.

### Proposed lesson mastery gate

Record each as not started, in progress, blocked, or passed with observed evidence. This is a lesson-local learning check; applicable approved stage standards take precedence.

- [ ] Explain path representation, native versus pure flavours, anchors and lexical name operations without notes.
- [ ] Predict all demonstrations, execute them, record actual outputs; label optional symlink skip separately and explain the missing capability.
- [ ] Reproduce CWD independence and restoration after an injected failure.
- [ ] Demonstrate actual directory creation, collision, missing source and duplicate output without touching real data.
- [ ] Explain lexical traversal, resolution, link following and the race limitation in your own words.
- [ ] Pass all ten guided tests in normal and optimized mode; demonstrate the no-clobber mutation fails then restore and pass.
- [ ] Complete independent exercises I1–I3 and all mini-project mandatory cases, including byte preservation and fail-before-output.
- [ ] Independently explain and modify your code, produce a new holdout test and verify the result without AI.
- [ ] Record environment, fixture, command, expected and actual results, test status, skipped features and unresolved limits; distinguish your execution evidence from expected examples.

If any critical safety or correctness case fails, isolate the failure, revise the relevant section, repair without weakening tests, rerun the failed case plus regressions, and explain the repair. A self-review is not independent peer approval. A platform capability skip does not prove that capability and should be revisited on an authorized target environment when required. Revisit the knowledge questions after one day and one week (suggested learning intervals).

### Evidence record (copy into your own study notes)

| Field | Learner record |
|---|---|
| Python version / executable / OS | Pending |
| Example ID / input fixture / command | Pending |
| Expected output / actual output | Pending |
| Test pass/fail/skip and evidence | Pending |
| Source/output preservation and cleanup | Pending |
| Independent variant and reasoning | Pending |
| Limitations and remediation | Pending |

Next scheduled topic: `05-encodings-and-newlines.md` in this same subcategory. It builds on path selection and text I/O to explain characters, bytes, UTF-8, error handling and newline translation. The subsequent File 12 extends safe path handling. Do not claim this lesson certifies arbitrary user-supplied paths or large-file safety. Complete the prerequisite checks before moving forward.
