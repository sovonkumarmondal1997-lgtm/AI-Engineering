# Path Traversal and Safe File Handling

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C05-Software Quality, Security and Production Engineering/`  
**Module:** `17-Secure-Python-Coding/`  
**Subcategory:** `SC02-Unsafe-Data-Files-Commands-and-Database-Access/`  
**Lesson:** 17.03 | Scheduled module file 05/18 | Category file 21/69  
**Instructional baseline:** Python 3.13 | Suggested study: 3–5 hours including independent practice.

## 1. Purpose, prerequisites and learning outcomes

A report service is meant to return one of two public reports. It runs as a process that can also read its own private configuration and other application files. A caller supplies a report name. If the service treats that name as an unrestricted filesystem path, the caller may gain access to files that the service account can read but that the caller is not entitled to receive. Similarly, a file exporter that accepts arbitrary destination paths might overwrite an existing file. Neither defect requires the caller to run Python code directly: the service performs the sensitive operation on the caller's behalf.

This lesson teaches how to constrain that authority. You will learn to separate a business identifier from a filesystem address, reason about path resolution and file identity, design a limited file adapter and verify that a rejected request does not open or overwrite unintended files. You will also understand why a path check followed by an open is not a universal race-free security mechanism.

M07 taught reading and writing files; M14 introduced standard-library filesystem utilities; M17.01 introduced validation and injection, M17.08 threat modelling, M17.10 resource limits and M17.02 safe data reconstruction. Here the sensitive sink is the filesystem itself, before any parser sees the bytes. This is defensive application engineering, not penetration testing, OS kernel development, or enterprise access-control architecture.

### 1.1 Readiness diagnostic

| Prerequisite | Check before studying | Remediation |
|---|---|---|
| Computer Fundamentals / Linux | Explain a process's current directory, file descriptor, file permissions and directory entries. | Revisit filesystem, process and permission fundamentals. |
| M06 exceptions and cleanup | Write a `with` block and distinguish `FileNotFoundError` from `PermissionError`. | Review exception hierarchy and context managers. |
| M07 files, pathlib, bytes and CLI | Join two `Path` objects; read a small binary file; explain `r`, `w`, `x`. | Review M07.01, .02, .05 and .12. |
| M09 tests | Write a pytest test using `tmp_path` and a test that verifies an expected exception. | Review fixtures, boundary tests and isolated tests. |
| M14 utilities | Explain what a temporary directory is and who owns cleanup. | Review M14 filesystem utilities. |
| M17.01, .08, .10, .02 | Draw a trust boundary, name a sink and a resource cap; explain why data format does not authorize file access. | Revise the preceding four lessons. |

If you cannot answer a diagnostic independently, revise before the lab. Reading prior lessons alone is not evidence of competence.

### 1.2 Objectives

By the end you should be able to:

- Distinguish a path string, directory entry, filesystem object and open file handle.
- Explain relative and absolute paths, platform-specific anchors, lexical normalization and filesystem resolution.
- Identify traversal and unintended overwrite risks in Python code reviews, including absolute path replacement and symbolic links.
- Apply a trusted-root policy and component-aware containment checks, preferring fixed identifiers and regular files.
- Distinguish application authorization, permissions, containment, exclusive creation, atomicity and durability.
- Explain time-of-check to time-of-use (TOCTOU) risks, why symlink and containment checks do not solve them universally, and when stronger OS-level mechanisms are required.
- Implement bounded local reads and exclusive file creation; verify meaningful positive, negative, boundary and failure cases in temporary fixtures.
- Independently diagnose a faulty path policy, preserve original test oracles, articulate residual risks and produce reproducible evidence.

Study sequence: foundations → path reasoning → threat/control design → guided implementation and tests → independent exercises → assessment and mastery.

## 2. Filesystem fundamentals: names are not objects

### 2.1 Terminology

| Term | Meaning in this lesson |
|---|---|
| Filesystem | OS-managed organization of named resources and their metadata. |
| Directory | Container of entries associating names with filesystem objects. |
| Path | A sequence of components used to locate a resource. |
| File descriptor / handle | An OS-level reference obtained when a process opens a resource; a Python file object manages access to it. |
| Current working directory (CWD) | Process context used to interpret ordinary relative paths. |
| Trusted root | A directory selected by the application's trusted configuration, under an explicit ownership and modification policy. It is not automatically trusted merely because a variable is named `root`. |
| Containment | A requirement that an intended target lies within an authorized directory hierarchy under a specified path-resolution model. |
| Symbolic link | An entry that refers to another pathname. |
| Hard link | Another directory entry for the same underlying filesystem object, where supported. |
| Regular file | Ordinary file content, distinguished from directories, sockets, devices and pipes. |
| Path traversal | Access outside an intended filesystem boundary because path selection or resolution is improperly constrained (CWE-22). |
| Least privilege | Give a process only the OS permissions and resources it needs. |
| TOCTOU | A race in which relevant state changes between a check and the later operation that relies on it (CWE-367). |

Think of a path as an address on a map, not a key to a particular room. A directory entry may be changed, and a link may redirect lookup. An already opened handle typically refers to an object rather than repeatedly resolving its original name. That distinction is important for concurrency and identity, though it does not make the object's contents immutable.

### 2.2 How a Python read reaches the OS

```text
Python str or Path
       |
       v
Path.open('rb') / built-in open()
       |
       v
OS pathname lookup (directory components, link rules, mount rules)
       |
       v
Access checks against process credentials and filesystem policy
       |
       v
Open handle -> Python buffered binary stream -> read(n) -> bytes
```

Constructing a `Path` does not open a file. Performing a filesystem query such as `stat`, `resolve` or `open` crosses a different boundary. The exact kernel lookup details differ across operating systems and filesystems. The security decision at the application layer must be made before granting content access, while OS access checks remain an independent defense.

A common confused-deputy problem occurs when a caller with restricted privileges asks a more privileged service to open a resource. The OS checks the service's credentials, not automatically the caller's business permissions. Therefore application-level authorization is essential even if OS permissions are configured correctly.

### 2.3 Absolute and relative paths

An absolute path is anchored to a filesystem root (and, where relevant, a drive or share). An ordinary relative path is interpreted using a base directory. `.` denotes the current directory and `..` the parent in ordinary path lookup. On POSIX, `/` separates path components. Windows has drives, drive-relative paths, rooted paths and UNC share paths, and recognizes different separator and naming rules. A path that is not absolute may still have a drive or root and be unsuitable as an untrusted relative filename.

Consider these invented locations, purely on paper:

```text
lab/
├── reports/
│   ├── daily.txt
│   └── weekly.txt
└── outside.txt       # synthetic protected sentinel
```

If CWD is `lab/`, `reports/daily.txt` addresses the report. If CWD is `lab/reports/`, the same string refers to a different location. A stable service should not let incidental CWD determine access. Use a configured base that is absolute after trusted initialization.

| Input or expression | Meaning / security consequence |
|---|---|
| `daily.txt` | Single relative component; validity as a business ID is a separate question. |
| `reports/daily.txt` | Relative hierarchy; depends on base. |
| `reports/../outside.txt` | Parent navigation in the synthetic tree; not confined to `reports`. |
| `base / absolute_path` | On POSIX an absolute right-hand operand replaces the preceding path; Windows also has anchor/drive-specific joining behavior. |
| `PureWindowsPath('C:report.txt')` | Drive-relative, not fully absolute. |
| `PureWindowsPath('C:/reports/daily.txt')` | Fully anchored Windows path. |

Do not treat `if not path.is_absolute()` as a complete safe-relative-path policy. An application that accepts only `daily` and `weekly` need not interpret any of these pathname forms at all.

### 2.4 Pure paths and concrete paths

`PurePosixPath` and `PureWindowsPath` let you inspect path syntax without contacting a filesystem. Use them to reason about different platform conventions on any host. `Path` uses the current platform's concrete path class and supports I/O. Syntax tests using pure paths are not proof of actual Windows filesystem behavior.

The `/` operator joins path objects or path strings. It is not a security filter. `.name` extracts a final component; it does not establish authorization or preserve the intended identity. Silently replacing an invalid name with its basename can cause collisions or authorize a different request than the one received. Reject instead of silently repairing security-sensitive identifiers.

## 3. How path traversal arises

### 3.1 Threat model for a tiny report service

Business contract: a caller may read one published report and create one new export, but may not select a pathname, read a private record, replace an existing export or request an unbounded workload. The application process is given a privately controlled root directory containing only lab data. The caller supplies data, never the root or the file mapping.

```text
Untrusted caller                Trusted local process / policy
 report ID, slot, payload ----> validation -> fixed ID mapping
         trust boundary                     |
                                            v
                                  containment / file type
                                            |
                                            v
                                  bounded read or exclusive create
                                            |
                                   OS permissions and namespace
                                            |
                         private reports root (synthetic fixtures)

               outside.txt (sibling sentinel) is not an allowed content sink
```

Assets include report confidentiality, export integrity, directory namespace, file handles, disk capacity and stable error behavior. The attacker model for the runnable lab is limited to callers controlling request values; pre-existing unexpected symbolic links are modelled with synthetic fixtures. The trusted administrator, root path, mapping, OS and running Python code are not adversary-controlled. Concurrent namespace modification is discussed, but deliberately excluded from the implementation's guarantee. Do not deploy this design unchanged when another user can modify the directory.

| Risk | Defensive requirement | Evidence to seek |
|---|---|---|
| T1: caller selects an arbitrary pathname | Exact ID lookup before any per-request filesystem access | Invalid ID plus sentinel that fails if filesystem lookup begins |
| T2: link redirects a mapped file outside root | Resolve and compare components, reject link, require ordinary file | Static synthetic symlink escape rejected before content open |
| T3: caller selects directory or special resource | Check regular-file type before opening | Directory fixture rejected; do not open real devices or pipes |
| T4: export overwrites existing bytes | Fixed destination; exclusive creation | Existing file remains byte-for-byte equal |
| T5: payload or file too large | Explicit byte bounds | Exact limit accepted, limit+1 rejected |
| T6: I/O failure exposes partial export | Close handles; clean only newly created file on handled write errors | Inject small write failure; inspect state and subsequent recovery |
| T7: public error leaks internal paths or content | Fixed public error codes; no raw path logging | Synthetic sensitive-looking names absent from public diagnostic |
| T8: directory changes after checks | Private ownership and least privilege; stronger OS design if assumption fails | Documented limitation; no race-exploit exercise |

### 3.2 Why concatenation and prefix checks fail

An unsafe architecture hands a caller's path directly to a general-purpose file API, perhaps after joining it to a nominal root. The OS interprets components according to its rules, not the intended business policy. Even a check that the resulting string starts with the root name can be misleading: `/lab/reports-backup` starts with `/lab/reports` but is a sibling, not a descendant.

A lexical path check also treats components as text. For example, `PurePosixPath('/lab/reports/../outside.txt').is_relative_to('/lab/reports')` is true even though the path is not necessarily inside the intended root after resolution. This example does not access any filesystem. A trailing separator in a string prefix does not fix links, anchor behavior, parent components, case rules or race conditions.

Do not attempt to blacklist sequences of dots or separators. The request may be decoded by different layers; a string representation may differ from the final OS interpretation. Blindly stripping characters may change a meaningful identifier to another valid identifier. Choose an exact business allowlist where possible. For a web application, validate the actual decoded value that will be consumed and avoid performing additional decoding after the policy check; the web framework owns transport parsing.

### 3.3 What normalization and resolution actually do

| Operation | What it provides | What it does not establish |
|---|---|---|
| `os.path.normpath` | Lexical cleanup of separators and parent components | Actual object identity, link resolution or permissions; collapsing components can change meaning with links. |
| `Path.absolute()` | An absolute representation | Normalization or link resolution. |
| `Path.resolve(strict=True)` | An absolute filesystem-resolved path for an existing target; raises on resolution failure | Permission to disclose bytes; future namespace stability. |
| `Path.resolve(strict=False)` | Resolves available portions and appends unresolved remainder | Existing target, future existence, safe creation or race protection. |
| `Path.relative_to(root)` | Component-wise lexical relative-path computation, raising `ValueError` if incompatible/outside | Symlink resolution or access checks by itself. |
| `Path.is_relative_to(root)` | Boolean lexical relationship | Resolution or special interpretation of `..`. |
| `os.path.commonpath` | Common component path (unlike `commonprefix`) | Actual identity or authorization; may reject incompatible anchors. |
| `stat()` / `lstat()` | Metadata about target / link entry respectively | Future stability, trustworthy contents or business permissions. |

For an existing file in a privately owned stable tree, a useful defense is: resolve the trusted root once, resolve the candidate strictly, require candidate to be a strict descendant using components, then enforce file type and the link policy. Check exact root equality separately if the root itself is not a valid file target. If either resolution or containment fails, reject before content opening. This is a scoped check, not a universal security boundary.

For creation of a nonexistent leaf, strict resolution of the final filename cannot succeed by definition. Validate the trusted existing parent and choose a single fixed leaf, then use an exclusive creation operation. Do not use non-strict resolution as proof that a future leaf will be safe. The root and parent must remain under trusted control for this design.

## 4. Links, permissions and race conditions

### 4.1 Symbolic links, hard links and special files

In the synthetic tree, imagine that `reports/daily.txt` is a symbolic link referring to `outside.txt`. The pathname supplied to the application still appears to be inside `reports`, but the OS resolves the link to another target. `is_file()` normally follows links; it may report true for a link to a regular file. In Python 3.13 the `follow_symlinks` option on `Path.is_file()` and `Path.is_dir()` can alter that behavior. `Path.is_symlink()` and `lstat()` inspect the entry rather than assuming the target type. Broken links and loops must be treated as errors or explicit rejection, not a reason to fall back to an unchecked open.

A hard link is different: two names refer to the same object. Resolving the pathname does not reveal a single canonical original name, and a file can appear to be a regular file inside the root even when an outside name refers to the same object. The lab excludes hostile hard-link creation through ownership and controlled provisioning. A link count can be useful in a narrowly specified policy, but is not universal proof of provenance or isolation.

Directory junctions and other reparse points on Windows, bind mounts, network filesystems and mount changes require additional platform-specific reasoning. A lexical subtree is not necessarily a security or storage isolation boundary. Pipes, devices and sockets can have side effects or block when opened. The lab will use only ordinary files, directories and controlled symbolic links to synthetic ordinary files; it never opens a device or FIFO.

### 4.2 Filesystem permissions and application authorization

| Layer | Example responsibility |
|---|---|
| Authentication | Establish which caller is making a request. |
| Application authorization | Decide whether that caller may read a specific report or create an export. |
| ID allowlist | Decide which business objects the interface can address at all. |
| Path policy | Constrain actual filesystem locations and file types. |
| OS permission / ACL | Limit which resources the service process can access, even if application logic fails. |
| Resource policy | Limit bytes, concurrent work and storage usage. |

On typical POSIX filesystems, read/write/execute permissions apply to owner, group and others. For directories, read allows listing names, execute/search allows traversing accessible entries, and write together with search generally enables creating or removing entries, subject to other controls. Being unable to write a file does not necessarily prevent someone with directory modification rights from replacing its name. ACLs, capabilities, sticky bits, mount options and mandatory controls can change the effective policy. Windows uses a different access-control model; do not assume a Unix permission mode is equivalent to a Windows ACL.

For a private POSIX directory, owner-only permissions are often appropriate for a single-user process. A requested creation mode is affected by the process's umask and other filesystem rules. A secure deployment needs verified ownership, effective permissions on the root and its ancestors, and a minimally privileged service identity. A temporary directory helper is useful for exercises but is not a sandbox against arbitrary code running as the same user.

Do not run this lab as an administrator to bypass `PermissionError`. Investigate why the service needs the access. Do not change system directories, disable OS security checks, or run broad permission changes. In this single-user exercise the caller is assumed entitled to the two published reports and the one export slot; a multi-user service must perform object-level authorization before calling the adapter.

### 4.3 TOCTOU: a correct check at one instant is not a promise about the next

```text
Time       Application                              Namespace
 t0        Resolve trusted root and candidate       candidate -> ordinary file A
 t1        Confirm containment and type             still file A
 t2        Other actor changes a directory entry    namespace no longer the same
 t3        Open by pathname                         lookup happens again
```

The application has validated a fact about the namespace at t1. The open at t3 may observe a different namespace. This is a race even if all earlier path checks were correct. A second check, a short delay or a retry does not eliminate the fundamental gap. Checking file existence before `open('w')` is a similar mistake: another writer may create the name after the check, and `w` may then truncate it.

An open file descriptor can anchor subsequent operations to the opened object. On Unix, selected `os` functions accept a directory descriptor (`dir_fd`) so a relative lookup can start at an already opened directory. Where available, `O_NOFOLLOW` restricts final-component link following and `O_DIRECTORY` constrains a directory open. For a multi-component path, a final-component flag alone is not enough; a carefully designed descriptor-relative traversal, checking opened objects with `fstat`, and a policy for mounts, hard links, special files and directory ownership are required. Availability and semantics depend on OS and filesystem; inspect `os.supports_dir_fd` and documented platform capabilities. Windows needs appropriate native handle/reparse-point and ACL design, not an assumed equivalent Unix flag.

These are conceptual design directions, not a ready-to-deploy race-proof recipe. Even a stable descriptor does not freeze file contents or prove their provenance. Opening some resource types can itself have an effect before a metadata check. Stronger isolation or an application-controlled artifact store may be preferable to implementing arbitrary path traversal. No hostile concurrent mutation or race-winning attempt is part of this lesson.

## 5. Designing a safer file API

### 5.1 Prefer business identifiers to user-controlled paths

A report ID such as `daily` belongs to the application domain. A filename such as `daily.txt` belongs to the storage adapter. Keeping them separate means the public API cannot express arbitrary filesystem locations. This is an application of separation of concerns (M16), not simply better string manipulation.

```text
request('daily')  -> immutable policy {'daily': 'daily.txt', ...}
                  -> private root / trusted leaf
                  -> boundary checks and read
request('unknown') -> reject before per-request lookup
```

For systems with millions of objects, a database or trusted catalog can map opaque IDs to controlled storage references. An unpredictable ID is not an authorization check. The catalog must itself be protected, and the storage reference must remain subject to the boundary policy. Never accept a caller's supplied root, access mode or arbitrary storage path as part of this interface.

The lab uses exact case-sensitive ASCII IDs; `DAILY`, whitespace and Unicode lookalikes are rejected intentionally. User-facing display names can preserve legitimate international text separately from storage names. For file uploads, generate server-side storage names, enforce size and type/content policies, and avoid executable/public directories. File extension and content type are hints, not proof of safe contents. M17.02 still governs how accepted bytes may be parsed.

### 5.2 Choose opening mode according to the effect

| Mode | Effect | Use in secure code |
|---|---|---|
| `rb` | Open existing content as bytes for reading | Bounded read before parsing or decoding. |
| `wb` | Create or truncate and write bytes | Only when replacement/truncation is specifically authorized and recovery design is appropriate. |
| `xb` | Create exclusively; fail if name already exists | New-only export in this lab. |
| `ab` | Append bytes (create if needed) | Only with explicit append and concurrency policy; not a substitute for safe audit storage. |
| `r+b` | Existing file read/write | Requires deliberate mutation authorization and consistency policy. |

Exclusive creation asks the filesystem to enforce the nonexistence precondition as part of creation, rather than a separate `exists` check. It does not by itself guarantee a fully written file, crash durability, safe parent resolution, access permissions, or a distributed transaction. On failure after creation a partial file may be visible. The lab removes the newly created file for handled `OSError` write/close failures under private ownership. It does not delete a pre-existing file, and it reports cleanup failure separately. Abrupt termination, power loss or unexpected failures may leave partial files; plan reconciliation before retry. M18.05 owns the deeper temporary-write/atomic-replacement/durability workflow.

### 5.3 Bounded reading and writing

For a regular local file with cap `L=128` bytes, request at most `L+1=129` bytes in a bounded read. If 129 are returned, reject; if at most 128 are returned at EOF, accept. This avoids trusting `stat().st_size` as a guarantee that the content remains that size. The example uses a buffered blocking regular-file stream, not an arbitrary nonblocking or network stream (see M17.10 for short-read loops and deadlines). Internal buffering and filesystem caches may use more than 129 bytes; the cap is on returned content, not process RSS or disk I/O.

Validate `bytes` payload and length before creation. With one allowed output slot of 128 bytes, the application-level successful export content is limited to 128 bytes per fixture. This does not limit metadata, disk blocks, failed cleanup artifacts, other processes or aggregate multi-user activity. For N concurrent requests, retained payload content alone can reach N × 128 bytes (e.g. 100 requests → 12,800 bytes). This is theoretical, not a memory measurement. Production needs admission controls, quotas and timeout policies; a synchronous read can still block on OS I/O.

For `n` path components, namespace lookup involves traversing components and potentially resolving links; exact OS cost varies. The lab's fixed ID map has constant size and bounded input length, so membership overhead is bounded. Reading/writing `b` admitted bytes requires O(b) transfer and O(b) Python payload storage; metadata operations, buffering, link resolution and filesystem latency are additional. Do not advertise deterministic latency or memory usage from these asymptotic statements.

### 5.4 Failure policy and least information

Reject invalid IDs and payloads explicitly, never with `assert`, which is not reliable runtime enforcement in optimized Python. Return a stable reason code for the local caller. For externally exposed services, review which distinctions can be disclosed; differentiating missing and denied objects may reveal their existence. Do not log raw untrusted paths, secret-containing filenames or file contents; exception chains and tracebacks may contain paths even when the public message is fixed. `raise ... from None` suppresses normal display of a chained cause, not its storage or all possible diagnostic disclosure. Centralize safe error translation; preserve restricted diagnostics where appropriate and avoid blanket exception catching that masks programming bugs.

## 6. Guided practical lab — bounded private report store

**Difficulty:** Intermediate. **Objective:** implement an adapter that grants only fixed read and create capabilities, then validate it with actual synthetic filesystem operations and negative tests. **Prerequisites:** §1.1 and M09. **Tools:** Python 3.13, standard library (`pathlib`, `stat`, `tempfile`, `typing`, `types`; tests also use `errno`) and reviewed pytest. No external services, privileged operations, unsafe datasets or paid tools.

### 6.1 Setup, scope and safety

Use an isolated environment from M08. In a fresh disposable local working directory outside the curriculum tree, create only these files from the two code blocks below:

```text
report-lab/             # learner-created temporary workspace, not a new curriculum folder
├── report_store.py
└── test_report_store.py
```

Use a regular non-administrator account and a local filesystem. If pytest is missing, use the approved package source and reviewed pinned version for your course environment; do not install arbitrary packages from this lesson. Commands:

```bash
python --version
python -m pip --version
python -m pytest --version
python report_store.py
python -O report_store.py
python -m pytest --collect-only -q
python -m pytest -q
```

The demo creates a fresh `TemporaryDirectory` and removes it on context exit. Pytest's `tmp_path` creates separate test directories; pytest may retain recent run directories for diagnostics. Keep all fixture contents synthetic and remove only your known disposable workspace after the run using your normal trusted file manager. Do not point the program at a home directory, system directory, shared writable directory or live data store. Use a local test time budget (for example 30 seconds at the runner level); stop and investigate a hang instead of increasing it blindly. The application does not enforce a hard I/O deadline.

Symlink tests create links only inside a test's private fixture to synthetic files. If the OS does not support creating them or denies permission, record a skip or blocker, do not elevate privileges. A skipped link test is not a pass for link security.

### 6.2 Requirements, interfaces and contracts

| ID | Requirement and independent oracle |
|---|---|
| R1 | Read IDs exactly `daily` and `weekly`; create slot exactly `receipt`. Any wrong type, unknown ID or path string → `FileRejected('selection')` before per-request filesystem resolution. |
| R2 | Root is a trusted existing directory, resolved at initialization. Invalid root → `root`. Never select root from a request. |
| R3 | For reads, strictly resolve mapped leaf, require strict containment and reject symlink leaves (even in-root). Existing outside-link → `outside`; in-root link → `link`; missing/dangling or failed resolution → `unavailable`. No outside content open. |
| R4 | Only regular files readable. Directory → `not_regular`; metadata or read OSError → `unavailable`. |
| R5 | Read at most 128 content bytes; exactly 128 accepted, 129 rejected with `too_large`; empty report is permitted by this adapter. |
| R6 | `create(slot, payload)` admits exact `bytes` length 1–128, uses a fixed leaf and `xb`, returns `None`. Invalid type/size → `payload` before opening. Existing destination → `exists` and unchanged content. |
| R7 | Handled OSError after successful exclusive creation → close and remove newly created file; if cleanup fails → `cleanup_failed`, otherwise `write_failed`. Open failures other than existing name → `write_failed`; no deletion if creation was not confirmed. |
| R8 | Public exceptions carry fixed codes; no raw paths or payloads. All synthetic protected sentinel contents remain unchanged in tested scenarios. |

**Preconditions:** root and ancestors are trusted and stable; the mapping is trusted; service is single-user and no other writer changes entries or creates hard links, mounts or reparse points during operations. Test symlinks are static. Root is configured by the lab, not validated as a general sandbox. Caller input is already a Python value; transport and authentication are outside this adapter. No secret data in fixture. **Postconditions:** accepted reads return literal bytes; accepted writes create only the fixed leaf; rejected selections cannot reach the per-request filesystem sink; handled write failure behaves as R7. These are not claims about every possible OS failure or concurrent change.

### 6.3 Implementation — `report_store.py`

```python
from pathlib import Path
import stat
from tempfile import TemporaryDirectory
from types import MappingProxyType
from typing import BinaryIO, Mapping

MAX_BYTES = 128
READ_FILES: Mapping[str, str] = MappingProxyType({
    "daily": "daily.txt",
    "weekly": "weekly.txt",
})
WRITE_FILES: Mapping[str, str] = MappingProxyType({
    "receipt": "receipt.txt",
})


class FileRejected(ValueError):
    """Stable public failure code for this local adapter."""

    def __init__(self, code: str) -> None:
        self.code = code
        super().__init__(code)


def select_leaf(selection: object, allowed: Mapping[str, str]) -> str:
    # Check type and length before membership; no user path is constructed.
    if type(selection) is not str or not 1 <= len(selection) <= 16:
        raise FileRejected("selection")
    if selection not in allowed:
        raise FileRejected("selection")
    return allowed[selection]


def _write_payload(stream: BinaryIO, payload: bytes) -> None:
    if stream.write(payload) != len(payload):
        raise OSError("short write")


class ReportStore:
    """Adapter for a trusted, stable, privately owned local directory.

    Not a sandbox or a race-proof adapter for hostile writable trees.
    The root and its parents must not be replaceable by untrusted actors.
    """

    def __init__(self, root: Path) -> None:
        try:
            canonical = root.resolve(strict=True)
            if not canonical.is_dir():
                raise FileRejected("root")
        except OSError:
            raise FileRejected("root") from None
        self._root = canonical

    def _read_target(self, leaf: str) -> Path:
        candidate = self._root / leaf
        try:
            target = candidate.resolve(strict=True)
            try:
                target.relative_to(self._root)
            except ValueError:
                raise FileRejected("outside") from None
            if target == self._root:
                raise FileRejected("outside")
            if candidate.is_symlink():
                raise FileRejected("link")
            if not stat.S_ISREG(target.stat().st_mode):
                raise FileRejected("not_regular")
            return target
        except OSError:
            raise FileRejected("unavailable") from None

    def read(self, report_id: object) -> bytes:
        leaf = select_leaf(report_id, READ_FILES)
        target = self._read_target(leaf)
        try:
            with target.open("rb") as stream:
                content = stream.read(MAX_BYTES + 1)
        except OSError:
            raise FileRejected("unavailable") from None
        if len(content) > MAX_BYTES:
            raise FileRejected("too_large")
        return content

    def create(self, slot: object, payload: object) -> None:
        leaf = select_leaf(slot, WRITE_FILES)
        if type(payload) is not bytes or not 1 <= len(payload) <= MAX_BYTES:
            raise FileRejected("payload")
        # The mapping is trusted and the parent is the stable canonical root.
        target = self._root / leaf
        try:
            stream = target.open("xb")
        except FileExistsError:
            raise FileRejected("exists") from None
        except OSError:
            raise FileRejected("write_failed") from None

        # Only this branch owns a newly created entry. Never unlink on an
        # unsuccessful exclusive open, and never retry using 'wb'.
        try:
            with stream:
                _write_payload(stream, payload)
        except OSError:
            try:
                target.unlink(missing_ok=True)
            except OSError:
                raise FileRejected("cleanup_failed") from None
            raise FileRejected("write_failed") from None


def main() -> None:
    with TemporaryDirectory(prefix="report-lab-") as directory:
        root = Path(directory) / "reports"
        root.mkdir()
        # Trusted fixture setup only, never caller-selected paths.
        (root / "daily.txt").write_bytes(b"orders=3\n")
        store = ReportStore(root)
        print(store.read("daily").decode("ascii"), end="")
        store.create("receipt", b"saved\n")
        print("created receipt")
        for operation in (
            lambda: store.read("unknown"),
            lambda: store.create("receipt", b"replacement\n"),
        ):
            try:
                operation()
            except FileRejected as error:
                print(f"rejected={error.code}")
        print("receipt=" + (root / "receipt.txt").read_text(encoding="ascii"), end="")


if __name__ == "__main__":
    main()
```

**Expected demonstration output** (compare with your actual run; this is a predicted contract, not your execution evidence):

```text
orders=3
created receipt
rejected=selection
rejected=exists
receipt=saved
```

### 6.4 Execution trace and design decisions

1. `MappingProxyType` supplies a read-only view of the fixed literal mappings; it is not a security boundary against arbitrary Python code executing in the process. The values are developer-controlled single-component names. `select_leaf` receives `object` because untrusted inputs are not necessarily strings. The strict `type` check and short-circuit `or` prevent `len` and membership on wrong input types. Length 16 bounds lookup input and exact membership decides validity; do not normalize IDs implicitly.
2. Construction resolves the trusted `Path` strictly and checks the directory. This is trusted configuration, not a caller-selected parameter. An ordinary path error is converted to a fixed code. Programming errors are not blanket-caught. The canonical root remains subject to the stable-namespace assumption.
3. For `read('daily')`, the fixed leaf is joined, then resolution obtains the target. `relative_to` is intentionally applied to resolved paths; it raises `ValueError` outside the root. Equality is explicitly refused. A static in-root symlink is also refused by policy. `stat.S_ISREG` checks the resolved file's type before opening. This is useful under the stated private-root assumption, not race-safe if another actor can change entries.
4. Opening in binary mode avoids text decoding before the content-size check. The context manager closes on ordinary completion and exceptions; the adapter returns bytes only when their length is at most 128. Later code owns data-format parsing and schema validation. No raw file bytes enter error messages.
5. For `create('receipt', b'saved\n')`, selection and payload checks occur before the destination is opened. `xb` ensures the existing-name precondition is enforced by exclusive creation. The code separates the open from the write phase so it never unlinks an existing file when open fails. A short write is treated as an I/O failure; buffered close may also raise an OSError. The handled write error path attempts to remove the newly created file, after context-manager exit. Cleanup is only safe under the stated single-writer assumption. A rare failure within `open` itself may leave an uncertain state; the adapter deliberately avoids deleting without confirmed ownership. Unexpected exceptions, termination and cleanup failure require inspection/reconciliation, not blind retry.
6. The demo uses `write_bytes` only for trusted fixture initialization. Using that convenience method as a public arbitrary-path writer would violate the contract. The fixture setup deliberately uses no actual configuration or protected data.

### 6.5 Hand trace before tests

| Request / fixture | Decision path | Expected effect |
|---|---|---|
| `read('daily')`, ordinary 9-byte report | selection → resolution → containment → type → bounded read | Return `b'orders=3\n'`. |
| `read('weekly')`, absent file | selection → resolution fails | `unavailable`; no content open. |
| `read('DAILY')` | exact membership fails | `selection`; no per-request resolution. |
| static daily link to synthetic sibling | resolved target outside root | `outside`; metadata lookup may occur, no outside content open. |
| `read('daily')`, 129 bytes | open/close → cap fails | `too_large`; no returned content. |
| `create('receipt', b'x')` | valid → exclusive create → close | One-byte new file. |
| repeat creation with other bytes | exclusive creation fails | `exists`; original bytes unchanged. |
| simulated write failure after one byte | close → cleanup | `write_failed`; file absent if cleanup succeeds. |

Notice the difference between “no filesystem metadata lookup” for rejected selectors and “no outside content open” for a mapped static link. Resolution itself can inspect metadata outside the root; do not describe it as zero filesystem access. A design that cannot even inspect an outside path needs a stronger strategy.

### 6.6 Automated verification — `test_report_store.py`

The tests are written from R1–R8, not by copying the implementation's conditions into a test oracle. A failing sentinel checks that the dangerous operation is not reached; real file integration tests establish actual bytes and directory state. Test fixtures, expected literals and monkeypatches are restricted to temporary directories and the local adapter.

```python
from pathlib import Path, PurePosixPath, PureWindowsPath
import errno

import pytest

import report_store as app


@pytest.fixture
def layout(tmp_path):
    root = tmp_path / "reports"
    root.mkdir()
    (root / "daily.txt").write_bytes(b"orders=3\n")
    (root / "weekly.txt").write_bytes(b"orders=7\n")
    outside = tmp_path / "outside.txt"
    outside.write_bytes(b"synthetic-private")
    return root, outside, app.ReportStore(root)


def rejected(call, code):
    with pytest.raises(app.FileRejected) as caught:
        call()
    assert type(caught.value) is app.FileRejected
    assert caught.value.code == code
    assert str(caught.value) == code


def no_open(*args, **kwargs):
    pytest.fail("content open must not be reached")


def make_link(link, target):
    try:
        link.symlink_to(target)
    except (NotImplementedError, OSError) as error:
        # Do not hide unexpected setup errors such as a wrong fixture path.
        if isinstance(error, NotImplementedError) or (
            isinstance(error, OSError)
            and (error.errno in (errno.EPERM, errno.EACCES, errno.ENOSYS, errno.ENOTSUP)
                 or getattr(error, "winerror", None) == 1314)
        ):
            pytest.skip("symlink creation unavailable in this environment")
        raise


@pytest.mark.parametrize("report_id, expected", [
    ("daily", b"orders=3\n"),
    ("weekly", b"orders=7\n"),
])
def test_read_known(layout, report_id, expected):
    _, outside, store = layout
    assert store.read(report_id) == expected
    assert outside.read_bytes() == b"synthetic-private"


@pytest.mark.parametrize("bad", [
    None, True, 1, [], {}, b"daily", "", "DAILY", "daily ",
    "daily.txt", "../outside.txt", "reports/daily.txt", "x" * 17,
    "daily\x00", "ｄａｉｌｙ", "receipt", "unknown",
])
def test_unknown_id_no_lookup(layout, monkeypatch, bad):
    _, _, store = layout
    monkeypatch.setattr(Path, "resolve", no_open)
    monkeypatch.setattr(Path, "open", no_open)
    rejected(lambda: store.read(bad), "selection")


def test_absolute_synthetic_path_no_lookup(layout, monkeypatch):
    _, outside, store = layout
    supplied = str(outside)
    monkeypatch.setattr(Path, "resolve", no_open)
    monkeypatch.setattr(Path, "open", no_open)
    rejected(lambda: store.read(supplied), "selection")


@pytest.mark.parametrize("bad", ["daily", "receipt.txt", "../outside.txt", None])
def test_unknown_slot_no_open(layout, monkeypatch, bad):
    _, _, store = layout
    monkeypatch.setattr(Path, "open", no_open)
    rejected(lambda: store.create(bad, b"x"), "selection")


@pytest.mark.parametrize("kind", ["missing", "file"])
def test_bad_root(tmp_path, kind):
    root = tmp_path / "root"
    if kind == "file":
        root.write_bytes(b"fixture")
    rejected(lambda: app.ReportStore(root), "root")


def test_missing_read_no_content_open(layout, monkeypatch):
    root, _, store = layout
    (root / "daily.txt").unlink()
    monkeypatch.setattr(Path, "open", no_open)
    rejected(lambda: store.read("daily"), "unavailable")


def test_directory_read_no_content_open(layout, monkeypatch):
    root, _, store = layout
    (root / "daily.txt").unlink()
    (root / "daily.txt").mkdir()
    monkeypatch.setattr(Path, "open", no_open)
    rejected(lambda: store.read("daily"), "not_regular")


def test_outside_symlink_no_content_open(layout, monkeypatch):
    root, outside, store = layout
    leaf = root / "daily.txt"
    leaf.unlink()
    make_link(leaf, outside)
    with monkeypatch.context() as patch:
        patch.setattr(Path, "open", no_open)
        rejected(lambda: store.read("daily"), "outside")
    assert leaf.is_symlink()
    assert outside.read_bytes() == b"synthetic-private"


def test_in_root_link_rejected(layout, monkeypatch):
    root, _, store = layout
    leaf = root / "daily.txt"
    leaf.unlink()
    make_link(leaf, root / "weekly.txt")
    monkeypatch.setattr(Path, "open", no_open)
    rejected(lambda: store.read("daily"), "link")


def test_dangling_link_rejected(layout, monkeypatch):
    root, _, store = layout
    leaf = root / "daily.txt"
    leaf.unlink()
    make_link(leaf, root / "absent.txt")
    monkeypatch.setattr(Path, "open", no_open)
    rejected(lambda: store.read("daily"), "unavailable")


@pytest.mark.parametrize("size", [0, 1, 127, 128])
def test_read_boundary(layout, size):
    root, _, store = layout
    content = b"a" * size
    (root / "daily.txt").write_bytes(content)
    assert store.read("daily") == content


@pytest.mark.parametrize("size", [129, 130])
def test_read_over_limit(layout, size):
    root, outside, store = layout
    content = b"a" * size
    (root / "daily.txt").write_bytes(content)
    rejected(lambda: store.read("daily"), "too_large")
    assert (root / "daily.txt").read_bytes() == content
    assert outside.read_bytes() == b"synthetic-private"


def test_read_budget_and_close(layout, monkeypatch):
    root, _, store = layout
    (root / "daily.txt").write_bytes(b"a" * 130)
    real_open = Path.open
    observations = []

    class ObservedStream:
        def __init__(self, stream):
            self.stream = stream

        def __enter__(self):
            self.stream.__enter__()
            return self

        def __exit__(self, *exc):
            return self.stream.__exit__(*exc)

        def read(self, count):
            observations.append((count, self.stream))
            return self.stream.read(count)

    def observed_open(path, *args, **kwargs):
        return ObservedStream(real_open(path, *args, **kwargs))

    with monkeypatch.context() as patch:
        patch.setattr(Path, "open", observed_open)
        rejected(lambda: store.read("daily"), "too_large")
    assert len(observations) == 1
    count, stream = observations[0]
    assert count == 129
    assert stream.closed


def test_root_independent_of_working_directory(layout, monkeypatch):
    root, _, store = layout
    monkeypatch.chdir(root.parent)
    assert store.read("daily") == b"orders=3\n"


def test_read_open_failure_and_recovery(layout, monkeypatch):
    _, _, store = layout

    def fail(*args, **kwargs):
        raise PermissionError("synthetic-sensitive-path")

    with monkeypatch.context() as patch:
        patch.setattr(Path, "open", fail)
        rejected(lambda: store.read("daily"), "unavailable")
    assert store.read("daily") == b"orders=3\n"


@pytest.mark.parametrize("size", [1, 127, 128])
def test_create_boundary(layout, size):
    root, outside, store = layout
    data = b"z" * size
    assert store.create("receipt", data) is None
    assert (root / "receipt.txt").read_bytes() == data
    assert outside.read_bytes() == b"synthetic-private"


@pytest.mark.parametrize("payload", [None, "text", bytearray(b"x"), b"", b"z" * 129])
def test_invalid_payload_no_open(layout, monkeypatch, payload):
    root, _, store = layout
    with monkeypatch.context() as patch:
        patch.setattr(Path, "open", no_open)
        rejected(lambda: store.create("receipt", payload), "payload")
    assert not (root / "receipt.txt").exists()


def test_no_overwrite(layout):
    root, outside, store = layout
    store.create("receipt", b"first")
    rejected(lambda: store.create("receipt", b"second"), "exists")
    assert (root / "receipt.txt").read_bytes() == b"first"
    assert outside.read_bytes() == b"synthetic-private"


def test_existing_symlink_not_overwritten(layout):
    root, outside, store = layout
    leaf = root / "receipt.txt"
    make_link(leaf, outside)
    rejected(lambda: store.create("receipt", b"new"), "exists")
    assert leaf.is_symlink()
    assert outside.read_bytes() == b"synthetic-private"


def test_dangling_destination_not_created(layout):
    root, _, store = layout
    target = root / "absent.txt"
    link = root / "receipt.txt"
    make_link(link, target)
    rejected(lambda: store.create("receipt", b"new"), "exists")
    assert link.is_symlink()
    assert not target.exists()


def test_open_failure_does_not_delete(layout, monkeypatch):
    root, outside, store = layout
    existing = root / "receipt.txt"
    existing.write_bytes(b"original")

    def fail(*args, **kwargs):
        raise PermissionError("synthetic denied")

    with monkeypatch.context() as patch:
        patch.setattr(Path, "open", fail)
        patch.setattr(Path, "unlink", no_open)
        rejected(lambda: store.create("receipt", b"new"), "write_failed")
    assert existing.read_bytes() == b"original"
    assert outside.read_bytes() == b"synthetic-private"


def test_partial_write_cleanup_and_recovery(layout, monkeypatch):
    root, outside, store = layout
    streams = []

    def fail_after_one(stream, payload):
        streams.append(stream)
        stream.write(payload[:1])
        raise OSError("synthetic write failure")

    with monkeypatch.context() as patch:
        patch.setattr(app, "_write_payload", fail_after_one)
        rejected(lambda: store.create("receipt", b"new"), "write_failed")
    assert len(streams) == 1 and streams[0].closed
    assert not (root / "receipt.txt").exists()
    assert outside.read_bytes() == b"synthetic-private"
    store.create("receipt", b"recovered")
    assert (root / "receipt.txt").read_bytes() == b"recovered"


def test_cleanup_failure_is_not_success(layout, monkeypatch):
    root, outside, store = layout

    def fail_after_one(stream, payload):
        stream.write(payload[:1])
        raise OSError("synthetic write failure")

    def fail_unlink(*args, **kwargs):
        raise PermissionError("synthetic cleanup failure")

    with monkeypatch.context() as patch:
        patch.setattr(app, "_write_payload", fail_after_one)
        patch.setattr(Path, "unlink", fail_unlink)
        rejected(lambda: store.create("receipt", b"new"), "cleanup_failed")
    assert (root / "receipt.txt").read_bytes() == b"n"
    assert outside.read_bytes() == b"synthetic-private"
    # Fixture owner reconciles known partial entry; never a caller path.
    (root / "receipt.txt").unlink()
    store.create("receipt", b"reviewed")
    assert (root / "receipt.txt").read_bytes() == b"reviewed"


def test_lexical_relationship_is_not_resolution():
    base = PurePosixPath("/lab/reports")
    sibling = PurePosixPath("/lab/reports-backup/daily.txt")
    assert str(sibling).startswith(str(base))
    assert not sibling.is_relative_to(base)
    assert (base / "../outside.txt").is_relative_to(base)
    assert base / "/lab/outside.txt" == PurePosixPath("/lab/outside.txt")


def test_windows_syntax_without_windows_io():
    drive_relative = PureWindowsPath("C:report.txt")
    assert drive_relative.drive == "C:"
    assert not drive_relative.is_absolute()
    assert PureWindowsPath("C:/reports/daily.txt").is_absolute()
```

### 6.7 Test design and evidence interpretation

The test suite combines unit-level policy reasoning (pure paths and selection) with real local filesystem integration. For negative selection cases, the spy substitute fails if `Path.resolve` or `Path.open` is called; the root is already initialized before patching. For the symlink case, real resolution and type checks occur, while only the content-open operation is guarded. Do not mock `ReportStore.read` or force `relative_to` to succeed; that would replace the behavior under examination.

The `rejected` helper checks exact exception type, code and stable string. Keep the operation under test narrowly inside `pytest.raises`; do not wrap unrelated setup. Parametrization creates separate collected cases. `monkeypatch.context` restores the temporary patch before postcondition file reads. A fake permission error tests exception handling deterministically; it does not prove actual OS access control. Symlink creation may be skipped on some platforms; report this separately. The errno skip list is an explicit limited lab policy, not a universal portable classification; unexpected errors should fail for investigation.

| Requirement | Representative test | Independent observable |
|---|---|---|
| R1 | `test_unknown_id_no_lookup`, absolute and unknown slot cases | Exact `selection`; no resolve/open per request for read |
| R2 | `test_bad_root` | Exact `root` |
| R3 | outside/in-root/dangling link tests | Correct rejection; no content open; synthetic sentinel unchanged where checked |
| R4 | directory/missing/permission failure | Explicit reason; valid read works after patch removed |
| R5 | boundary and over-limit cases | Exact bytes, or `too_large`; request size 129 and closed handle checked; original file unchanged |
| R6 | create boundary, invalid payload and no overwrite | Correct bytes, no new entry on rejection, original unchanged |
| R7 | open failure, partial write and cleanup failure | No deletion without ownership, closed handle, absent or explicitly uncertain entry, recovery |
| R8 | `rejected` helper, outside sentinel comparisons | Fixed code string, protected synthetic bytes unchanged |

Observe collection count, actual pass/fail/skip results and exit code. A green test suite supports only the exercised contracts and environment; no external security certification follows. The no-call spy is stronger than merely comparing returned values, but not a system-wide proof of all filesystem effects. Test output is expected to contain no failures in a compatible environment; if a critical link case skips, label its verification blocked rather than declaring universal success.

### 6.8 Guided debugging and regression-first activity

Use a disposable copy, not the canonical lesson. First run `python -m pytest -q -k read_boundary` and record the baseline. Introduce one safe, restrictive boundary defect: change `if len(content) > MAX_BYTES:` to `if len(content) >= MAX_BYTES:`. Predict which exact-boundary case should fail. Run the same targeted tests; the 128-byte case should be rejected unexpectedly, while 0, 1 and 127 should succeed. Confirm the exception is `too_large` rather than a setup failure. Restore the original comparison without changing the tests; rerun the targeted and full suites. This demonstrates detection of a selected boundary regression, not a comprehensive mutation score. No unsafe open or overwrite is introduced.

If a test fails unexpectedly: reproduce it alone, inspect the fixture and exception class, state a hypothesis, change one variable at a time, rerun, then check the full suite. Do not weaken `pytest.raises` or remove a symlink case to make tests green. If the platform does not allow a required operation, record the limitation and plan a compatible authorized environment.

### 6.9 Troubleshooting and safe recovery

| Symptom | Investigation / corrective action |
|---|---|
| `selection` for a filename | The contract accepts IDs rather than names. Check exact ID; do not strip or reinterpret it. |
| `root` | Confirm the trusted lab fixture directory exists, is a directory and is accessible. Never fall back to CWD. |
| `outside` / `link` | Inspect the known synthetic fixture's link metadata; do not open its target to debug security checks. Repair trusted provisioning. |
| `unavailable` | In a controlled environment inspect missing/denied/malformed path or I/O fault; keep public diagnostics fixed. Do not bypass permissions. |
| `not_regular` | Verify provisioning; do not open special resources as a workaround. |
| `too_large` | Check byte units, content length and expected cap. Do not simply remove limit. |
| `exists` | Existing output is a protected state; do not automatically truncate or delete. Decide whether to use an authorized new slot in a changed design. |
| `write_failed` | Inspect known fixture state; if uncertain, reconcile before retry. A failed open is not proof no entry was created. |
| `cleanup_failed` | Quarantine the known owned fixture, investigate cleanup permissions and reconcile with owner. Do not report success or retry blindly. |
| Symlink test skipped | Record environment limitation; rerun on an approved system supporting links, without elevating privileges. |

Close the workspace after preserving only safe logs, version records and hashes of synthetic fixtures. No uncontrolled cleanup or recursive deletion of an unverified path.

## 7. Engineering trade-offs and application transfer

### 7.1 Choosing a design based on threat assumptions

| Design | Strength | Limitation / appropriate use |
|---|---|---|
| Exact ID → fixed leaf, private root | Small API, easy review and test | Requires trusted catalog, owner-controlled namespace, caller authorization separately. Best for a known report or artifact set. |
| Validated relative paths + resolve + containment | Supports more flexible hierarchies | More policy complexity; check/use gap, platform rules, links and ownership. Only a scoped defense for stable controlled directories. |
| Descriptor-relative/native handle strategy | Can reduce pathname re-resolution races | Platform-specific, needs careful component/type/ownership rules and security review. Not a universal solution. |
| Dedicated object store / isolated service | Can reduce direct filesystem exposure | Requires identity, IAM, key namespace, versioning, quotas and distributed failure design. |

A flexible API may save development time initially but increase the attack surface and verification burden. Restrictive IDs may inconvenience users, so separate display names from storage IDs. Read-only mounts or isolated worker identities limit damage when a validation defect exists. These controls have operational costs; choose them according to the assets and adversaries, not a generic checklist.

### 7.2 Industry examples

- **Software/backend engineering:** a document download endpoint authorizes document IDs, then accesses service-managed storage; client filenames are metadata. Uploads use generated names, bounded parsing, restricted access and non-executable storage.
- **Data engineering:** an ingestion job maps dataset IDs to approved roots, rejects unexpected file types, and isolates untrusted archives. Archive member validation, decompression budgets and extraction races are distinct concerns (M15 and M17.10).
- **DevOps/SRE:** automation uses fixed configuration or artifact locations and a least-privileged identity. Logs, credentials and deployment files have separate access policies. Release artifacts require controlled provenance and safe publication (M22 and later DevOps).
- **Machine learning/MLOps:** a model loader resolves an approved registry artifact rather than a caller-supplied checkpoint path; verify provenance and safe format separately before loading. Training data and model cache directories should not be shared across unrelated trust domains without isolation.
- **Generative AI and agent engineering:** treat tool arguments produced by an LLM as untrusted. Offer a tool such as `get_report(report_id)` rather than unrestricted `read_file(path)`. Validate tool arguments and enforce authorization outside the model. Prompt text is not a reliable access-control mechanism; an allowlist does not replace retrieval tenant isolation, safe parsing or deployment policy.
- **AI infrastructure:** worker processes access approved scratch/artifact mounts with minimal rights and capacity limits. Job-supplied storage references should not determine host filesystem access. Isolation, quotas and cleanup require system design beyond this adapter.

### 7.3 Common review misconceptions

| Misconception | Correct engineering reasoning |
|---|---|
| “The string begins with the root, so it is inside.” | Names may share prefixes; compare resolved components under an explicit model. |
| “The path contains no `..`, so it is safe.” | Absolute paths, anchors, links and namespace changes still matter. |
| “`resolve()` prevents all traversal attacks.” | It observes a resolution at a time; permissions, authorization and concurrency remain separate. |
| “`is_file()` proves the path is safe.” | It can follow links and metadata can change; it says nothing about authorization or contents. |
| “`xb` means the write is atomic and durable.” | Exclusive creation controls name collision, not complete publication or crash persistence. |
| “A temporary directory is a sandbox.” | It provides convenient private fixtures, not isolation from same-user code or malicious libraries. |
| “A `PermissionError` means I should run as admin.” | Least privilege is a security control; investigate and correct provisioning without bypass. |
| “A pass on Linux establishes Windows compatibility.” | Pure path syntax tests are not Windows I/O tests; permissions, links and names differ. |
| “Scanner passed, so filesystem security is proven.” | Scanners find selected patterns; they cannot establish ownership, business authorization, race freedom or all resource behavior. |

## 8. Independent practical exercises (solutions withheld)

All exercises use Python 3.13, pytest and only a fresh temporary workspace with synthetic files. Use the setup commands from §6.1, record exact versions, keep every input bounded (at most 256 bytes unless a smaller cap is specified), limit test runs and clean known owned fixtures after recording evidence. No real paths, secrets, network requests, live scans, hostile races, special devices or privileged actions. Use explicit exceptions, stable public codes and no arbitrary path repair. Do not copy the guided implementation unchanged: derive requirements, test oracles and design first. Exercise files are temporary learner artifacts, not additions to the curriculum tree.

### Exercise A — new report selector (foundational)

**Goal/prerequisites:** practice M17.01 allowlists and §5.1. **Problem:** design `select_template(template_id: object) -> str` for a local document preview service. IDs `short` and `long` map to `short.txt` and `long.txt`; all else raises `ValueError('selection')`. No filesystem access. Only exact strings length 1–8. Return `short.txt` for `short`; reject `Short`, `short.txt`, `None`, `short ` and unknown values. **Non-functional:** deterministic, clear, no hidden normalization. Create `selector.py` and `test_selector.py` in the disposable workspace. Write normal cases, empty, length 8 and 9, wrong types, separators and Unicode lookalike cases. Distinguish a length-admitted but nonmember value from a valid ID. Inject a restrictive mistake in your membership policy and demonstrate a positive test detects it; restore without editing expected outcomes. **Hints:** first decide allowed values; then check type before any length or membership operation. A table can express independent expected values. **Acceptance:** two accepted IDs return exact leaves, every nonmember tested is rejected, no I/O; explain why this is not caller authorization. Submit contract, code, tests, command outputs and a brief review.

### Exercise B — fixed file reader with a separate authorization policy (intermediate)

**Goal/prerequisites:** M09, M17.08 and §§3–5. **Problem:** implement a private root containing `team.txt` and `public.txt`. An authenticated principal supplied by a trusted test harness is `reader` or `editor`; only editor may read `team`, both may read `public`. Design `read_document(principal, document_id)` with cap 64 bytes. Use exact IDs, fixed leaves, regular-file and static link policy; reject unauthorized requests before content resolution/open. No real authentication service. Example: reader/public fixture `b'hello'` returns bytes; reader/team rejects `denied`; missing permitted file rejects `unavailable`. Decide a non-disclosing external error policy. **Structure:** `documents.py`, `test_documents.py`, temporary root and synthetic sibling. **Tests:** all four permission pairs, unknown principal/ID, 63/64/65 bytes, missing and directory fixtures, static symlink to synthetic sibling if available. Spy to prove denied requests cannot resolve/open; real reads for permitted paths. Assert sentinel unchanged. **Failure recovery:** inject denied read, restore and rerun. **Hints:** authorization and selection are separate pure decisions; only call the adapter after both; resolve existing targets under stable-root assumption. **Acceptance:** all defined permissions and limits exercised, no protected read for denial, no live authentication claims, residual races/hard links documented. Submit a small threat/control/test register and actual test evidence.

### Exercise C — create-only export with recovery (intermediate/advanced)

**Goal/prerequisites:** §5.2, M06 cleanup and M09 regression tests. **Problem:** support two exact slots `draft` and `final`, each mapping to a fixed new file. Payload is bytes 1–32. Repeated creation must refuse overwrite. Design `create_export(slot, payload) -> None`; fixed exception codes for selection, invalid payload, exists, write failure and cleanup failure. A successful `draft` of `b'abc'` yields a three-byte file; an attempted new value cannot change it. No arbitrary filename or replacement policy. **Structure:** `exports.py`, `test_exports.py`, synthetic private root. **Tasks:** plan ownership transitions before coding; test 0/1/32/33 bytes, both slots, invalid IDs, existing file, static destination symlink if supported, failed open, partial write and cleanup failure. Prove no cleanup of pre-existing file; verify a normal create succeeds after reconciliation. **Hints:** ask which operation transfers ownership; handle open and later write failures separately; do not replace exclusive mode with a check-then-truncate pattern. **Acceptance:** exact original content retained, bounded output, deterministic errors, closed resources on handled failures; document the crash/visibility gap and why this is not atomic publication. Submit design note, tests, observed recovery and residual risk. Full atomic replacement is deferred to M18.05.

### Exercise D — architecture review and independent change (advanced within scope)

**Goal/prerequisites:** M16 design boundaries and §§3–7. **Problem:** a small ML artifact browser proposes accepting relative paths from users and using a string prefix to check an artifact root. Redesign on paper and implement only a fixed-ID adapter for three fictional manifest records, each no larger than 64 bytes. API `get_manifest(artifact_id)` returns manifest bytes; no executable artifact loading, downloads or external storage. One record is missing; choose and document a stable error. **Constraints:** private stable root, no race experiments, no real checkpoints, no raw path logs. **Tasks:** draw data flow; identify at least six risks, control, owner and residual risk; explain a pure-path prefix counterexample using invented names; propose a production strategy if the root becomes shared writable; implement and test the restricted design with valid/missing/unknown/type/size/link cases. Then independently change a requirement to a fourth ID with a separately calculated expected result; show the original tests remain meaningful. **Hints:** reduce the expressiveness of the public API; separate provenance checks from filesystem selection; consider what a descriptor can and cannot guarantee. **Acceptance:** trace each sensitive operation to an authorization decision or explicit single-user assumption, verify fixed selection and no outside content open, record platform limitations and review your own diff. Submit threat register, adapter, tests, version/run evidence and a no-AI oral defense.

## 9. Assessment, AI-assisted coding and mastery

### 9.1 Knowledge assessment (answer before consulting the lesson)

1. What is the difference between a pathname and an open file descriptor?
2. How does a caller-controlled path allow a service to exercise more authority than the caller has?
3. Why can a string prefix check confuse sibling directories?
4. What is the difference between lexical normalization and filesystem resolution? Give a counterexample involving a link on paper.
5. Why is `Path.is_relative_to()` alone insufficient for an untrusted path containing parent components?
6. Explain why a drive-relative Windows path is not necessarily safe just because it is not absolute.
7. Why might `is_file()` be true for a symlink? How does `lstat()` differ from `stat()`?
8. Explain a hard-link limitation of pathname containment.
9. Draw a TOCTOU timeline. Why does another check not eliminate the gap?
10. What can a directory descriptor and final-component no-follow option contribute? What remains unaddressed?
11. Compare directory write permission with file write permission; why protect parent directories?
12. Compare `xb` and `wb`. Why is exclusive creation not complete atomic publication or durable persistence?
13. Why does the lab read 129 bytes for a limit of 128? What resource guarantees does it not provide?
14. How do you prove an invalid ID did not open a file? What does that test not prove?
15. Why must cleanup happen only after confirmed ownership of a newly created entry? What if cleanup fails?
16. Explain why an AI agent's tool-generated file argument is untrusted.
17. Which claims would require actual Windows execution or a stronger production threat model?
18. Explain why an approved model file path does not establish safe deserialization.

### 9.2 AI-assisted coding verification

First implement a small selector and tests without AI. If an AI later proposes a helper, inspect the diff line by line. Trace every untrusted input to `open`, `unlink`, resolution, OS calls or parser. Identify all privilege and namespace assumptions. Reject proposals that add arbitrary paths, use string prefix checks as complete security, remove negative tests, broaden exception matching, mock the protected implementation, hide skip counts, or automatically truncate files. Verify any new dependency or command against approved sources; never send real filenames, credentials or private file content to a model.

Write independent expected cases before accepting suggested tests. Keep a holdout negative case (e.g. an unseen invalid ID or a static link fixture) separate from implementation assistance. Run the suite, introduce the harmless restrictive regression from §6.8, restore code and review the actual diff. Explain why the negative control is meaningful and what it does not test. Be able to modify the selector and byte limit, predict outcomes and debug one failure without AI. Do not accept an agent's claim that a scan or test ran without inspecting the actual execution evidence.

### 9.3 Mastery gate and evidence packet

This is a proposed lesson-level gate, not the module completion gate. Pass only when you can demonstrate all of the following independently:

| Gate | Required evidence |
|---|---|
| G1 Conceptual | Explain containment, resolution, links, permissions and TOCTOU; draw data flow and identify sensitive operations. |
| G2 Practical | Build the guided adapter from a clean environment; record actual collection, results and errors. |
| G3 Defensive | Demonstrate unknown ID rejection before lookup, static outside link rejection before content open (or mark blocked), exact byte boundaries and existing-file preservation. |
| G4 Recovery | Demonstrate controlled partial-write cleanup, cleanup-failure reporting and subsequent valid operation; explain crash limits. |
| G5 Independence | Solve Exercises A and B without AI-generated solutions; complete C and D and defend the design choices. |
| G6 Evidence integrity | Show a meaningful failing regression, restoration, unchanged tests, full rerun; list skips, untested platforms and assumptions. |
| G7 Safe execution | Use only synthetic authorized fixtures, no privileged actions or live resources, and clean owned workspace. |

Record lesson ID, date, Python/pytest version, OS/filesystem, command and exit status, collection and pass/fail/skip counts, synthetic fixture contract, changed code diff, expected versus actual behavior, protected effects, failure/recovery evidence, residual risks and reviewer disposition. Do not treat a skipped test or proposed design as executed evidence. If a gate is unresolved, mark `BLOCKED` or `NEEDS REWORK`; revisit the relevant concept and verify again. Learner mastery is demonstrated by the learner, not by this file's existence.

## 10. Curriculum connections and next step

The current adapter reuses M06 explicit exceptions, M07 `pathlib` and bounded file processing, M09 negative tests and isolated fixtures, M14 temporary resources, M16 boundaries, and preceding M17 validation, threat modelling, resource caps and data-only parsing. The next scheduled file is `04-shell-and-subprocess-injection.md` in the same subcategory. There you will apply the same data-versus-instruction distinction to external process execution. M17.09 will apply it to SQL values; M17.05/.11 to credentials and safe errors; M17.06 to network destinations. M18.05 will extend file-write reasoning to publication, replacement and durability. M20 expands test architecture and independent verification. M17's project later combines fixed file and command selectors with other defensive controls. Do not claim that this lab alone implements that project or establishes production filesystem security.

After completing the mastery gate, wait for the next scheduled learning instruction. The core principle is: design the interface so callers express permitted business operations, not arbitrary filesystem authority; enforce and verify every remaining trust assumption explicitly.
