# 39 — Permission Denied, Path Not Found and Executable Errors

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `05-Linux-Performance-Monitoring-and-Troubleshooting/`  
**Subcategory:** `SC10-Application-Network-and-Service-Troubleshooting/`  
**Scheduled file:** 39/66 — first lesson of SC10.

## 1. Purpose, prerequisites and learning outcomes

A Linux job can fail before it does any useful computation. A data pipeline may not find its executable; a training script may be present but inaccessible to the service account; an inference service may have a binary built for the wrong platform. Adding CPU or memory will not repair these failures. This lesson teaches you to locate the failing layer, collect enough evidence to distinguish competing explanations, apply the smallest authorized correction, and verify functionality without weakening security.

You have already learned how to observe resources and investigate process failures. Now apply that knowledge to the launch and file-access path. The primary question is not simply “how do I make this command work?” but “what did the intended identity attempt, where did it fail, and what evidence shows that the correction preserves the required access boundary?”

### Prerequisite admission

| Upstream curriculum | Knowledge to reuse |
|---|---|
| Stage 0 computer and digital foundation: operating systems/process management; filesystems; programs/languages/runtimes; security; virtualization | Process versus executable file, system calls, file metadata, interpreter, binary architecture, identity and isolation. |
| Stage 1 overview | Authorization, non-root lab admission, trusted utilities, evidence classification, safe commands and mastery gates. |
| Module 01 — Linux fundamentals and command line | Absolute/relative paths, quoting, shell expansion, PATH, command lookup, shebangs, exit status, stdout/stderr. |
| Module 02 — Filesystem and system administration | Owner/group/other, directory search permission, ACLs, MAC, mounts, service identities, logs and rollback. |
| Module 03 — Text and data processing | Byte inspection, checksums, input validation, safe evidence handling. |
| Module 04 — Networking and remote server management | Remote execution context; do not assume a login shell and remote service share environment. |
| [Lesson 20](../SC06-System-Call-Tracing-Profiling-and-NUMA/20-strace-system-call-tracing-on-owned-processes.md) | Launch-only tracing of an owned synthetic process; syscall names, errno, overhead. |
| [Lesson 38](../SC09-Resource-Bottlenecks-and-Process-Failure-Diagnosis/38-stuck-processes-zombies-orphans-and-signal-diagnosis.md) | An application that never started is different from a running process that has stopped making progress. |

Before practical work, answer: What is the difference between reading a file and executing it? Why must every ancestor directory be searchable? What does `$?` contain immediately after a command? What is a process's working directory? Why should you never test an unknown executable just to see what happens? If any answer is unclear, revise the corresponding upstream material. Prior generation of learning files does not establish your mastery.

### Outcomes

By the end you should be able to:

- Distinguish shell lookup, pathname traversal, kernel execution, interpreter/loader initialization and application-level failure.
- Explain EACCES, ENOENT, ENOTDIR, ELOOP, ENOEXEC and relevant shell statuses without treating one error as a unique diagnosis.
- Inspect paths, modes, identity, command selection, shebang bytes, mount options, ELF metadata and applicable security-policy evidence.
- Reproduce the roadmap's two failures and one narrow permission fix using only synthetic files; preserve unrelated files.
- Reason about missing interpreters, shared libraries, architecture/ABI mismatches, ACLs, SELinux, AppArmor and environment differences.
- Document a controlled before/after test, functional contract, authorization, rollback, regression checks and outstanding uncertainty.

Study sequence: sections 2–5 for mechanism and interpretation, section 6 for tool selection, section 7 for guided cases, section 8 for safe hands-on practice, sections 9–11 for application, independent practice and mastery. Estimated active study: 90–150 minutes, excluding prerequisite remediation and lab admission (ESTIMATED planning time, not a curriculum deadline).

## 2. The execution pipeline: from shell text to running application

A command is text you ask a shell to interpret; an executable is an object that can be used to start a program under the right conditions; a process is a running or otherwise existing execution context. A shell builtin such as `cd` is executed by the shell rather than by loading an external executable. A shell function can likewise run within the shell. External command execution uses a different path.

```text
User / scheduler / service manager
  | command text, arguments, identity, working directory, environment
  v
Shell expansion and parsing (only if a shell is involved)
  | builtin/function? -> execute shell operation
  | external name without slash? -> command search / PATH / cached lookup
  | name contains slash? -> explicit pathname
  v
Path resolution in the calling process's filesystem view
  | search permission on directory components; symlink targets
  | target exists? correct object type?
  v
Kernel execution request (execve or related interface)
  | access checks: identity, DAC/ACL, mount, security policy
  | recognized format? architecture supported?
  +--> script: shebang interpreter must be accessible and executable
  +--> dynamic ELF: program interpreter (loader) must be available
  +--> static ELF: no dynamic ELF interpreter normally needed
  v
Interpreter or dynamic loader startup (as applicable)
  | libraries, interpreter arguments, language dependencies
  v
Application initialization
  | opens configuration/data/model/output paths, checks settings
  v
Functional work and exit status (or service readiness)
```

This is a teaching model, not a promise of exact kernel check ordering. Checks may overlap, and interpreters and loaders perform additional accesses. A service manager may launch the executable directly; shell expansion, aliases, startup files and PATH search are not automatically the same as interactive Bash.

### 2.1 What `execve` does

At awareness level, `execve(path, argv, envp)` requests a new program image for the calling process. `path` names the executable; `argv` is its argument vector; `envp` is its environment. The kernel resolves the path using the caller's root and mount namespace, checks access, identifies a supported executable format, and prepares the new image. Success replaces the current program image; it does not create a new PID by itself and does not return to the old program. A shell commonly creates a child to run an external command and that child requests execution. A failed ordinary `execve` returns an error to the caller; no successful program replacement occurred. Rare failure after image teardown is outside this lesson.

An ELF (Executable and Linkable Format) file includes metadata describing its machine architecture and loading requirements. For a dynamically linked executable, its program interpreter is normally a dynamic loader. For a script beginning with a valid `#!` line, the kernel resolves the designated interpreter, which then reads and interprets the script. Successful kernel execution does not establish that libraries, configuration, model artifacts, permissions for output, or application health are correct.

### 2.2 Where to look first

| Symptom | Candidate layer | Immediate discriminating question |
|---|---|---|
| `command not found` | Shell search, alias/function context or child command | Did the failing shell find the intended command at all? |
| `No such file or directory` | Target/ancestor, broken link, interpreter/loader, application input | Which pathname was requested by which component? |
| `Permission denied` | Directory traversal, file mode, ACL, policy, noexec, application file open | Which identity and operation were denied? |
| `Exec format error` | Format, architecture, executable recognition | Is the file the expected binary/script and compatible with this environment? |
| `error while loading shared libraries` | Dynamic loader after launch | Is the loader present but a required library missing/incompatible? |
| Application-specific configuration error | Program initialized but dependency access failed | Did exec succeed and what operation subsequently failed? |

An error message is evidence of a symptom, not yet a verified root cause. The same text can come from different programs. Record the exact failing command, arguments with secrets removed, error stream, immediate status, timestamp, identity and environment scope before any change.

## 3. Path resolution, shell search and execution context

### 3.1 Absolute versus relative path

An absolute path starts with `/` and is resolved from the process's root directory. A relative path normally starts at its current working directory; APIs such as `openat` can instead resolve relative to a directory descriptor. The same relative path can refer to different files in two different directories. `/opt/demo/config.ini` refers to the process's view of that absolute location, not necessarily the physical host's file. A container, chroot or service with mount isolation may see a different root or different mounted content.

ILLUSTRATIVE tree:

```text
/lab/run-a/
  bin/start.sh
  input/data.txt
/lab/run-b/
  input/data.txt
```

When the current directory is `/lab/run-a`, `./bin/start.sh` refers to the first script. In `/lab/run-b`, the same command is missing. `input/data.txt` exists in both places, but its contents can differ. An absolute path to the first script may launch successfully while the script's relative data lookup still fails. Launch path and input path are separate evidence items.

Use `pwd -P` for the shell's physical working directory; `pwd` may show logical symlink components depending on implementation/options. Use `stat -- ./bin/start.sh` only for a known authorized path. If the working directory was deleted or is inaccessible, `pwd -P` can fail: do not treat blank output as a valid root path. Check the exit status. Quote names such as `"./model artifacts/start.sh"` so spaces remain part of the same argument; quoting also avoids wildcard expansion. Do not construct commands with `eval` from log text.

### 3.2 How Bash selects a command

For an ordinary unqualified command name, Bash can resolve a function, builtin or executable found via its command lookup rules. Aliases are expanded during parsing in applicable contexts. PATH is a colon-separated search list for executable commands. Bash may cache a pathname in its hash table. A command name containing a slash, such as `./start.sh`, bypasses PATH search for that command. A script can still perform PATH searches internally (or via an `env` shebang).

ILLUSTRATIVE: if PATH is `/opt/tools/bin:/usr/bin:/bin`, a command named `processor` may be selected from an earlier directory rather than the one you intended. Do not assume the current directory is searched. Adding `.` or empty PATH components can create unsafe search behavior; use a reviewed explicit path for owned artifacts. Do not modify global PATH or shell startup files to fix one job.

- `command -v sh` reports the resolution of `sh` in the current shell; output is not always an external executable path for other names.
- `type -a sh` shows available resolutions in Bash. `type` may identify aliases, functions or builtins.
- `hash -t name` (Bash) can inspect a cached entry; no entry is a legitimate result. If a stale entry is verified, `hash -r` in a dedicated shell clears that shell's cache, not the system. Do not change production launch context merely to experiment.
- `printf '%s\n' "$PATH"` can help in a private environment, but paths may reveal private project or user details. Do not dump the entire environment; record only necessary sanitized entries.

A command working in your interactive terminal but failing under a scheduler is not paradoxical. A service can use a different identity, groups, working directory, PATH, configuration values, executable path, filesystem namespace or security policy. A script may assume environment activation that exists only in your login shell. Verify the service's declared context with its authorized owner; lesson 41 develops systemd-specific diagnosis. Do not copy private environment variables or credentials from `/proc/PID/environ`.

### 3.3 Components, links and file types

The kernel resolves each path component. For `./inputs/current/data.txt`, it must traverse `.` and `inputs` and `current`. A symbolic link may point elsewhere; the target may be absent, forbidden or in another filesystem. A non-directory in the middle produces an error rather than being traversed as a directory. Cycles or excessive symlink traversal can fail. A trailing slash can require a directory. Filename case is filesystem-dependent; typical native Linux filesystems distinguish `Model` from `model`, but mounted filesystems can behave differently.

| Errno (symbolic) | Interpretation within a failing syscall | Competing causes to consider |
|---|---|---|
| ENOENT | Required path component not found | Wrong cwd, typo, broken link, missing script interpreter or ELF interpreter |
| ENOTDIR | Component used as directory is not one | Wrong layout or incorrect path construction |
| ELOOP | Too many symbolic link resolutions; other exec recursion limits may apply | Link cycle or recursive interpreter configuration |
| EACCES | Access refused | Missing search or execute permission, ACL/MAC, non-executable mount or inaccessible interpreter |
| ENOEXEC | Executable format not accepted | Unsupported architecture, invalid header, unknown format |
| EROFS | Attempted change on read-only filesystem | Output/configuration write fails even if executable runs |
| EPERM | Operation prohibited | Capability/policy or operation-specific restrictions; not interchangeable with EACCES |

An errno is returned by an interface to the caller; the displayed string is chosen by the caller/library and locale. An errno number is not the shell exit status. For instance, on typical Linux architectures EACCES is 13; Bash often uses 126 when an executable is found but cannot run. Do not infer errno 126. Compare syscall, exact pathname and return value.

## 4. Permissions, security policy and mount restrictions

### 4.1 File permissions versus directory permissions

Reuse Module 02 rather than memorizing a new permission model. Basic discretionary access control (DAC) uses identity, ownership and permission bits. Linux filesystem checks normally use filesystem credentials (typically effective UID/GID plus supplementary groups); ACLs and capabilities can modify the effective decision. For ordinary users, a file owner is not automatically entitled to every operation when the necessary permission is absent. Root/capabilities can behave differently; never use root to test ordinary-user access.

| Bit | Regular file | Directory |
|---|---|---|
| r | Read file content | List names (subject to other checks for metadata/access) |
| w | Modify content | Modify directory entries, normally requires search as well |
| x | Execute as a program, subject to format and other checks | Search/traverse a named child |

Read permission on a binary is not universally required for direct kernel execution; a script normally also needs interpreter-readable content. The ability to list a directory is not equivalent to the ability to traverse it. Conversely, a searchable but non-listable directory can allow access to known names. Removing a directory entry generally depends on parent directory permissions and other rules (e.g., sticky bit), not just the mode of the file. Do not test deletion of any real files here.

ILLUSTRATIVE permission analysis, caller is the owner, no special capability, ACL or policy:

```text
/lab              drwx------  700
/lab/inputs       drw-------  600  <- search permission missing
/lab/inputs/job   -rwx------  700
```

The executable's mode looks sufficient, but the lookup of `job` is blocked at `inputs`. Applying another execute bit to `job` cannot repair that directory's search restriction. Identify why the directory is intentionally restricted; only the owner-approved minimal change may be suitable. Never recursively make an entire tree accessible.

### 4.2 Worked octal calculation

Permission triads encode r=4, w=2, x=1. `600` means owner 4+2+0=6, group 0, other 0. For an owned synthetic script that must be directly executable, `chmod u+x` changes the owner triad from 6 to 7 (=4+2+1), so mode 600 becomes 700. Group and other remain 0. `777` would instead set all three triads to 7, granting unnecessary access and write permission to every class under the ordinary mode-bit model. That is not an acceptable repair.

For an illustrative directory mode `750`, owner 7 has r/w/x; group 5 (=4+0+1) has read and search but not write; other 0 has no access. Changing owner-only search in a directory mode 600 to 700 may resolve traversal for the owner without changing the access of other classes. Real ACL masks and policies must be considered separately; never apply this example blindly.

### 4.3 ACL and mandatory access control

An access control list (ACL) allows additional user/group entries. For example, a named user's `rwx` entry constrained by an ACL mask `r--` has effective read-only rights for that entry. The mask limits named users, named groups and the owning group class; it does not mask the owner entry or other entry. The displayed group mode bits correspond to the ACL mask when an extended access ACL has a mask. `ls -l` may show a `+` marker for alternate access methods, but marker behavior and filesystem support vary. `getfacl` on an authorized path can expose the ACL and effective access. It is not enough to read `ls -l` and assume all identities get identical access.

Mandatory access control (MAC) can constrain a process even when DAC and ACL would allow the operation. SELinux uses policy decisions involving process and object security contexts; AppArmor applies profiles that constrain program operations, commonly by path. Both depend on configuration and enforcement mode. A policy denial is not a defect in itself; it may be correctly enforcing the security boundary.

SIMULATED log fragments, deliberately not genuine audit records:

```text
SELinux: avc: denied { execute } ... scontext=demo_service_t tcontext=demo_data_t ...
AppArmor: apparmor="DENIED" operation="open" profile="demo-worker" name="/lab/config.ini" ...
```

Correlate event time, operation, authorized process identity, object and enforcement state. An AVC record in permissive mode or a different process's denial does not prove the target was blocked. Missing log entries do not rule out policy (retention, rate limiting, access restriction or suppressed auditing). Inspect `getenforce` or `aa-status` only when installed and authorized; restricted output means unknown, not disabled. `ls -Z` may report contexts on SELinux-enabled systems; absent context support is not proof of allow. A security administrator should validate expected labeling or profile policy. Never disable SELinux/AppArmor, add blanket allow rules or use arbitrary `chcon`, `setenforce`, `audit2allow`, or policy modifications to get the job running. Those operations are outside this lesson.

### 4.4 Mount policies

A mount with `noexec` can prevent direct execution of otherwise executable files. The mount options that matter are those in the caller's filesystem view for the path concerned, including bind mounts and separate namespaces. `findmnt -T ./nonexec.sh -o TARGET,FSTYPE,OPTIONS` can help identify the containing mount for an existing path. Read options privately; network source names and mount configuration may be sensitive. If the mount disallows execution, an approved executable location or deployment correction is the solution, not remounting it.

Distinguish `noexec` from `ro` (read-only, restricts writes) and `nosuid` (restricts privilege effects of execution). A script might be readable by an interpreter even on a noexec mount; invoking an interpreter manually is not an authorized workaround for an execution policy. Do not do so to circumvent controls. On WSL-mounted Windows filesystems, permission semantics may reflect mount metadata settings and Windows access controls. Choose the approved Linux-side workspace, not a drive with unknown policy.

## 5. Interpreters, formats, loaders and environment errors

### 5.1 Shebang and line endings

An executable script may begin with `#!/bin/sh` or another valid interpreter path. The kernel interprets the shebang according to Linux script execution rules; the interpreter must exist and be accessible. `/bin/sh` is not necessarily Bash (on many distributions it is another POSIX-oriented shell). A script that uses Bash features should use its declared Bash interpreter and be installed in a compatible environment. The kernel does not use PATH to resolve a bare interpreter name as though it were a shell command. A common `#!/usr/bin/env bash` pattern launches `env`, which then searches its inherited PATH for `bash`; `/usr/bin/env` itself and the selected interpreter must be valid. Multiple arguments on shebangs have portability constraints, and `env -S` is version-dependent. Follow the declared project contract, do not rewrite a shebang to an arbitrary interpreter just to suppress the error.

If a script exists but the shebang names a missing interpreter, a direct launch can fail with ENOENT for the interpreter, not the script. If the first line uses CRLF line endings, a carriage return may become part of the interpreter path (or argument); a visually correct line can still fail. A UTF-8 byte-order mark before `#!` can also prevent kernel shebang recognition. A script without a recognized shebang may be interpreted by a shell's fallback on ENOEXEC, so testing it through Bash is not proof it is directly executable under a service manager.

ILLUSTRATIVE byte view of `#!/bin/sh` followed by LF:

```text
23 21 2f 62 69 6e 2f 73 68 0a
```

With CRLF, the end becomes `68 0d 0a`. Decimal values: 0x0d = 13, 0x0a = 10. The CRLF version has 11 bytes for this first line instead of 10. Detect the byte difference using a bounded read such as `head -n 1 -- ./owned-script.sh | od -An -tx1` in a private lab; inspect both pipeline statuses (`PIPESTATUS` in Bash) if you use the pipeline. This is for a tiny known synthetic script; not arbitrary untrusted files. Normalize a reviewed source artifact via its approved build/editor pipeline with an original backup and a diff, and verify the interpreter and behavior. Never mass-convert a repository blindly; binary files and legitimate carriage returns can be corrupted.

### 5.2 ELF architecture and ABI

A binary can be perfectly readable, have mode 755, and still be unusable. x86-64 machine code is not natively executable on an AArch64 CPU without a suitable compatibility/emulation mechanism. Even matching machine architecture is insufficient: 32-/64-bit class, endianness, ABI, kernel facilities and library versions can matter. An ELF file for a different OS or ABI may fail even on a matching CPU. Some hosts have registered binary format handlers/emulation; never assume every architecture mismatch yields the same error.

Inspect a known trusted file without running it: `file -- ./owned-binary`, `readelf -h ./owned-binary`, `uname -m`. `file` describes recognized contents rather than proving safety. `readelf -h` displays ELF header fields such as class, data encoding and machine. `uname -m` describes the running kernel's machine type, not all supported process ABIs. Use an approved parser in a disposable environment for suspicious inputs; do not open arbitrary hostile binaries on a sensitive host. If a binary is incompatible, obtain the correct verified artifact from the authorized build/release process. Avoid downloading random compatibility libraries or enabling emulation in production as a diagnostic shortcut.

### 5.3 Missing ELF interpreter versus missing shared library

The ELF program header can specify an interpreter, normally a dynamic linker/loader. If the kernel cannot find that interpreter in the process's root/mount namespace, executing an existing ELF can fail with ENOENT. If the interpreter is available but cannot find a required shared library, the kernel launch may have succeeded and the loader emits its own initialization error. The file's own existence does not distinguish the two cases.

```text
existing app binary -> kernel reads ELF -> PT_INTERP path
                                              |
                                       loader available?
                                        no -> exec failure
                                        yes -> loader starts
                                              |
                                    required objects resolved?
                                        no -> loader error
                                        yes -> app initialization
```

Use `readelf -l ./owned-binary` to examine program headers and the requested interpreter when present. Use `readelf -d ./owned-binary` to inspect declared dynamic tags, including NEEDED and relevant RPATH/RUNPATH. These identify static metadata, not all transitive/dynamically opened dependencies or the actual loaded paths. The glibc loader's search can depend on dependency names, RPATH/RUNPATH, `LD_LIBRARY_PATH` (subject to secure-execution rules), loader cache and default directories. Exact behavior varies by libc and environment. Do not export a global `LD_LIBRARY_PATH`, use `LD_PRELOAD` or download unreviewed `.so` files as a fix. Never run `ldd` on an untrusted executable; some implementations or unusual executable interpreters can result in code execution. For a trusted binary, an approved environment may use `ldd` under its documented constraints; prefer metadata inspection for this lesson. The trusted project should restore the intended compatible runtime/image rather than hand-editing system loader files.

### 5.4 Environment and application errors

A process inherits environment variables supplied by its parent; only exported shell variables enter ordinary child environments unless explicitly supplied by a launcher. For example a script can start, then try opening a config path derived from an unset `APP_CONFIG`. It can also call a missing helper via its own PATH. These are not necessarily failures of the original executable. A relative `APP_CONFIG=./config.ini` depends on cwd; a missing or unauthorized absolute path still fails. Runtime language dependency resolution (for example import paths) is another layer, not a substitute for filesystem diagnosis. Do not activate arbitrary environments or reveal API keys to debug; compare only allowlisted non-secret values under the actual authorized execution context.

## 6. Diagnostic tools and measurement discipline

### 6.1 Use the least intrusive tool that discriminates the hypothesis

All examples below are syntax references for authorized paths; `./owned-script.sh` and `./owned-binary` are placeholders for real, verified synthetic artifacts, not supplied binary files. The lab in section 8 creates its own exact paths. Check installed manuals and tool versions before using optional tools; do not install untrusted packages or elevate privilege. `stat`, `head`, `od`, `chmod`, `sha256sum`, `mktemp` and `timeout` commonly come from GNU coreutils; `namei` and `findmnt` from util-linux; `getfacl` from ACL utilities; `readelf` from binutils; `file` from file/libmagic; `strace` from its distribution package. Names/options vary with BusyBox, distro and version.

| Command / syntax | What it measures or inspects | Interpretation and limitation |
|---|---|---|
| `pwd -P`, `id` | Current physical directory and identity/group context | Applies to calling shell; redact usernames/paths before publishing. |
| `command -v sh`, `type -a sh` | Command resolution in current shell | Existence/lookup not proof of launch; nonzero if unresolved. |
| `stat -c '%a %A %F %s' -- ./owned-script.sh` | Octal/symbolic mode, object type, byte size | GNU stat; symlink metadata vs target depends on dereference option. Nonzero indicates failed metadata request. |
| `namei -l -- ./owned-script.sh` | Components, type, long-form mode and ownership | Follow authorized links only; missing component/permission needs interpretation. |
| `getfacl -- ./owned-script.sh` | Access ACL and effective rights | Optional; inspect mask and identity; no ACL writes. |
| `findmnt -T ./owned-script.sh -o TARGET,FSTYPE,OPTIONS` | Mount containing existing path in current namespace | Not universal host mount view; no mount modifications. |
| `head -n 1 -- ./owned-script.sh` | First line of a tiny reviewed text file | Text display can conceal CR; `od -An -tx1` shows bytes. Do not print real secrets. |
| `file -- ./owned-binary`, `readelf -h ./owned-binary` | Format and ELF header | Metadata only; does not establish executable safety or full compatibility. |
| `readelf -l ./owned-binary`, `readelf -d ./owned-binary` | Program headers and dynamic section | Inspect loader path and declared dependencies, not complete runtime library resolution. |
| `ps -p "$p" -o pid,ppid,stat,comm` | Scoped process snapshot | Only after defining and verifying an owned still-existing PID; process may exit before sampling. |
| `strace -o trace.txt -e trace=execve,openat -- command ...` | Selected syscalls, arguments, results and errno | Launch a known synthetic command only; syntax illustration, replace command with exact lab fixture. Restricted access, privacy and overhead. |

A command status of zero only indicates the command's reported success in its own contract, not the conclusion you wish to establish. A failed `stat` is evidence that the particular metadata access failed, not proof of nonexistence; `test -e` can also be false for inaccessible or dangling-link targets. Inspect exact error and path context. A check then use can race with file replacement; do not treat earlier path metadata as a security guarantee. Use a fresh private workspace and trusted deployment controls.

### 6.2 Exit status is not the same as errno

Immediately after an invocation in Bash, store `rc=$?` before running other commands. Bash convention: 0 success, 126 located but not executable, 127 command not found; some interpreter failures can also produce 127 and applications can return these numbers themselves. The exact status and diagnostic vary across shells, versions, launchers and errors. For scripts with `set -e`, intentional negative tests may exit early; use explicit `if` to capture status rather than globally changing an existing script's safety settings. A shell pipeline normally reports its last command unless `pipefail` is enabled; capture component statuses when necessary. Shell syntax errors are not necessarily execution errors. A signal-terminated program may yield 128+signal in Bash; do not confuse that with a direct exec failure (lesson 38).

ILLUSTRATIVE observations:

| Attempt | stderr | Bash status | Interpretation |
|---|---|---:|---|
| `./nonexec.sh` | Permission denied | 126 | Candidate execute/traverse/ACL/mount/policy failure |
| `./absent.sh` | No such file or directory | 127 | Missing path candidate, verify correct cwd |
| `./missing-interpreter.sh` | cannot execute: required file not found | 127 (example) | Script may exist; inspect shebang |
| `./nonexec.sh` after narrow correction | empty | 0 | Launch succeeds in tested context; check output and invariants too |

No one-to-one map between exit status and error origin exists. Record command identity, stderr, elapsed context and exit value separately.

### 6.3 Narrow tracing when static inspection is insufficient

Lesson 20 teaches tracing mechanics; here the objective is to identify the failed access and locate its layer. For an owned synthetic command, selected `execve` calls can show whether kernel replacement failed; `openat` calls show later file access. `execve` returning 0 in trace output indicates successful exec (as observed by the tracer), while `= -1 ENOENT` identifies a failed attempt. Library initialization can legitimately probe many absent paths and then succeed. Follow the final application outcome and specific required resource; do not declare every ENOENT a defect.

SIMULATED trace fragment A:

```text
execve("./missing-interpreter.sh", ["./missing-interpreter.sh"], ...) = -1 ENOENT (No such file or directory)
```

The missing pathname could be script, ancestor or interpreter. The kernel's internal interpreter lookup is not necessarily a separate user-space `openat` trace entry. Inspect metadata and shebang rather than demanding a second syscall.

SIMULATED trace fragment B:

```text
execve("./trusted-worker", ["./trusted-worker"], ...) = 0
openat(AT_FDCWD, "./config.ini", O_RDONLY) = -1 EACCES (Permission denied)
```

The second process started and then failed to read configuration. Making `trusted-worker` executable again cannot solve that configuration denial. Check the operation, identity, path traversal and policy of the config file. The excerpt is not a real trace or a complete program history.

Use tracing only if authorized in the private environment, with selected syscalls and short finite commands, no attachment to unrelated processes. Trace outputs can include paths, arguments and secrets; do not request verbose environment dumps or payloads. `strace` adds overhead, can be denied by ptrace/seccomp controls, and may change behavior of privilege-sensitive exec. No privilege escalation, policy modifications or security-control bypass to obtain a trace. Missing trace is PENDING/BLOCKED, not evidence that no syscall failed.

### 6.4 Evidence worksheet and comparable tests

For each attempt record UTC time, exact synthetic invocation, scope (VM/container/shell identity), cwd, selected command path, relevant file mode and type, mount policy if known, interpreter/loader metadata if applicable, stderr excerpt, status, functional output count/hash, observation label and uncertainty. For comparisons change one factor and hold identity, workload, paths, shell and other configuration fixed. A failed launch with negligible CPU time is not evidence of an I/O-bound job; prior lessons 34–38 remain relevant only if workload execution actually occurs. For a short timing comparison reuse lesson 21's wall/user/system concepts, three trials and median/range if admitted; never compare duration of failure to useful successful work as speedup. No timing benchmark is necessary for this lesson.

## 7. Guided troubleshooting cases

All cases in this section are SIMULATED. Values and logs are teaching fixtures, not measured incidents. For each, distinguish the symptom, hypothesis, corroboration, discriminating test and residual uncertainty. Stop if an attempted investigation would require unauthorized access or a policy change.

### Case A — The ETL script is present but cannot execute

A synthetic ETL launcher has mode 600, belongs to the intended user, is on an executable local mount, and is stored beneath searchable directories. The reviewed first line is `#!/bin/sh`, and the interpreter is available. `./nonexec.sh` returns 126. An earlier launch under another user is irrelevant to this scope.

- Symptom: the launch failed; the file is not necessarily corrupt.
- HYPOTHESIS: owner execute bit is missing. Alternative: a policy denial would remain after the bit is corrected.
- Discriminator: inspect path components, exact mode, caller identity, mount and shebang. Under admission, change only `u+x` on this owned fixture; retain prior mode and content checksum.
- Expected: mode changes from 600 to 700, launch exits 0, contents remain unchanged and unrelated fixture remains unchanged. Revert to 600 and observe failure again, then reapply only if the teaching plan calls for it.
- Conclusion: if all observed checks agree, the missing bit was a causal constraint under the tested context. Do not infer permissions on a production ETL account from your own shell test.

### Case B — Wrong cwd or PATH in a scheduled job

A synthetic repository contains `/lab/demo/bin/prepare` and `/lab/demo/input/data.txt`. The interactive shell launches `./bin/prepare` from `/lab/demo`; the scheduled launcher starts in `/lab`, attempts the same command and exits 127. A second version invokes `prepare` without slash; its approved PATH does not include `/lab/demo/bin`.

| Evidence | Interactive | Scheduled fixture |
|---|---|---|
| cwd | `/lab/demo` | `/lab` |
| Invocation | `./bin/prepare` | `./bin/prepare` |
| Resolved candidate | `/lab/demo/bin/prepare` | `/lab/bin/prepare` |
| Status (simulated) | 0 | 127 |

First distinguish slash-containing command from bare command. PATH modifications cannot repair the first variant's relative-path resolution. An approved launcher can specify the intended absolute executable path and declared working directory; both the launch and the subsequent `input/data.txt` lookup require validation. In the bare-command variant compare scoped `command -v` results and set a reviewed launcher-specific search path if appropriate. Do not add `.` to global PATH, copy executables into `/usr/bin`, or rely on a different user's shell setup. A missing data file after successful launch would be a second failure, not proof that the launch correction was wrong.

### Case C — Existing script, missing interpreter or CRLF

Synthetic `start.sh` has mode 700 and an ordinary path. One fixture declares `#!/lab/missing/sh`; a second has `#!/bin/sh` followed by CRLF. Both can produce missing-file-like diagnostics despite existing script content.

Inspect the first line and its bytes; establish whether the exact interpreter is available in the same filesystem view. For the CRLF fixture, bytes `0d 0a` at line end are the distinguishing evidence. Repair the source packaging only through the authorized project pipeline. For a missing interpreter, verify that the script actually targets the intended interpreter; obtain the approved dependency or correct the reviewed shebang to a supported intended interpreter. A known Bash-specific script cannot safely be converted to arbitrary `/bin/sh` merely by changing the first line. Test the same direct invocation and expected output. A successful `bash start.sh` is not proof that direct execution works and must not be used to bypass security policy.

### Case D — Existing binary but loader or architecture mismatch

A deployment artifact appears as an x86-64 ELF binary with a requested interpreter `/lib64/ld-linux-x86-64.so.2`. The teaching target is an AArch64 guest, with no supported x86 emulation. `readelf -h` reports machine x86-64 while `uname -m` reports aarch64. This supports an architecture hypothesis; actual support must be established, not inferred solely from these strings. A different fixture runs on an x86-64 environment but lacks the specified ELF interpreter; ENOENT is consistent with that failure. A third fixture has a valid loader but reports a missing `libdemo.so.1` during startup. These are three different problems.

Choose the right build artifact for the machine and ABI first. For a missing loader or dependency, verify the intended base image/runtime and declared NEEDED tags; compare to an approved package or image manifest. Inspect only trusted artifacts. Do not fetch random shared libraries, symlink incompatible loaders, or use `ldd` on unknown binaries. A correct ELF header alone is insufficient for acceptance: verify a bounded functional smoke test under the intended environment after authorized deployment.

### Case E — Directory, ACL, MAC or mount denial

A synthetic executable has mode 755. The intended service account cannot traverse a parent directory with mode 700 owned by another user. Independently, another synthetic path has an extended ACL mask that removes execute from a named user; a third is on a `noexec` mount. A fourth has a matching enforcing SELinux execute denial while DAC would permit access.

| Candidate cause | Positive evidence | What would not establish a fix |
|---|---|---|
| Parent search | Same identity, first inaccessible directory, relevant owner/group/ACL | Changing executable mode alone |
| ACL | Named-user/group entry and effective mask | Reading only owner mode |
| Mount | Correct namespace, target path, effective noexec option | Running as root or inspecting another mount namespace |
| MAC | Matching event, operation, enforcing state and policy context | Seeing any unrelated denial or disabling policy |

For a real service, ask the owner to determine the intended security contract. A legitimate denial may mean the launcher or artifact belongs elsewhere. If access should exist, use the approved least-privilege configuration correction, not a broad relaxation. Preserve original modes/ACLs/policy records through an approved change procedure; the learner must not change actual service, mount or MAC policy in this lesson. Confirm intended access and continued denial for identities that should not gain access, using authorized test identities and evidence. Do not impersonate other users.

### Case F — Application starts but cannot read the model configuration

SIMULATED inference startup trace shows successful exec followed by `openat(AT_FDCWD, "./model.conf", O_RDONLY) = -1 ENOENT`. The launcher cwd differs from the expected workspace. In another fixture the path exists but opening it yields EACCES. Capture the relevant error from the application rather than restarting repeatedly. Determine whether cwd, the configured path, traversal, access rights or policy explains the failure. An approved non-secret absolute configuration reference or launcher cwd may be appropriate; ensure the app is using the intended model/configuration and can complete a representative synthetic request. A process existing in `ps` or reporting status 0 at one stage is not necessarily ready. Lesson 40 covers transport and health checks; lesson 41 covers service status and log correlation.

## 8. Guided hands-on exercises — private synthetic files only

### 8.1 Admission and resource budget

Prefer an explicitly authorized disposable Linux VM, ordinary non-root user, known local Linux filesystem that allows the intended execution, private writable directory and a recovery console. Stage 1 overview G3/G4 safety and live lab gates apply. No elevated privileges, no external requests, no real service or customer files, no package installs, no changes to system directories, real mount options, MAC policies, global PATH or ownership. Never run on a shared host without specific lab authorization. No deliberate disk/memory/process exhaustion, raw devices, GPU or stress tests.

Confirm `id -u` is not 0; verify owner-approved workspace with `pwd -P`, `df -Pk .`, `df -Pi .`, `free -h`, `findmnt -T .` if present, and local documentation. Require >64 MiB writable free space, sufficient inodes, agreed memory/CPU/thermal headroom and no known filesystem policy conflict. This lesson uses at most a few KiB synthetic input data (hard proposed limit 8 MiB total plus 8 MiB private diagnostic output), one finite foreground worker at a time, and at most three repeated small trials per comparison. Each tiny script simply exits or prints a fixed marker; optional tracing uses a five-second watchdog. A watchdog is not a guarantee for uninterruptible I/O. Stop on unexpected access failure, identity or path mismatch, missing required utility, loss of responsiveness, unusual pressure, resource limit, permission/namespace mismatch or evidence exposure. Do not run any block if admission is uncertain. Use the simulated cases instead and record PENDING/BLOCKED for live skills.

Use a dedicated Bash shell with a reviewed trusted PATH, default ordinary-user permissions and no custom command overrides, not an existing production shell. Inspect `type -a` and local `--help` for relevant tools. Blocks are complete Bash scripts in subshells so cwd and shell options do not persist. The `if` tests record expected failures without changing the caller's `errexit`; explicit `|| exit 1` guards important setup. The private directory is intentionally retained if a check fails so evidence is not lost. Do not continue to a repair after an unexpected outcome. Record exact timestamps, utility versions and exit statuses privately. Expected outputs below are illustrative, not author-side results.

### 8.2 Guided activity 1 — Two launch failures and the smallest fix

Prediction: an owned regular file with 600 mode and valid `/bin/sh` shebang should fail direct execution with Bash status 126, and an absent path should produce 127. After the narrow owner execute-bit change, the reviewed script should exit 0. These predictions assume the admitted ordinary-user environment and normal Bash behavior; deviation is a reason to investigate rather than force the result. This activity preserves the exact roadmap's `nonexec.sh` content (`#!/bin/sh` and `exit 0`) and `absent.sh` test. It adds an unchanged sentinel and content hash to verify integrity.

```bash
(
  uid=$(id -u) || exit 1
  if ! [[ $uid =~ ^[0-9]+$ ]] || [ "$uid" -eq 0 ]; then
    printf 'Refusing root or unknown-identity lab\n' >&2; exit 1
  fi
  umask 077
  LAB=$(mktemp -d "$PWD/linux05-39a.XXXXXXXX") || exit 1
  cd -- "$LAB" || exit 1
  printf 'Private workspace: %s\n' "$(pwd -P)"
  date -u +%FT%TZ || exit 1
  command -v sh || exit 1
  if [ ! -x /bin/sh ]; then printf 'Interpreter unavailable\n' >&2; exit 1; fi
  printf '#!/bin/sh\nexit 0\n' > nonexec.sh || exit 1
  printf 'unchanged sentinel\n' > sentinel.txt || exit 1
  chmod 600 -- nonexec.sh sentinel.txt || exit 1
  sha256sum -- nonexec.sh sentinel.txt > before.sha256 || exit 1
  stat -c '%a %A %F %s' -- nonexec.sh sentinel.txt || exit 1
  head -n 1 -- nonexec.sh || exit 1
  if command -v namei >/dev/null 2>&1; then namei -l -- ./nonexec.sh || exit 1; fi
  if command -v findmnt >/dev/null 2>&1; then
    findmnt -T ./nonexec.sh -o TARGET,FSTYPE,OPTIONS || exit 1
  fi
  if [ -e ./absent.sh ] || [ -L ./absent.sh ]; then exit 1; fi
  if ./nonexec.sh; then rc=0; else rc=$?; fi
  printf 'nonexec status=%s\n' "$rc"
  [ "$rc" -eq 126 ] || exit 1
  if ./absent.sh; then rc=0; else rc=$?; fi
  printf 'absent status=%s\n' "$rc"
  [ "$rc" -eq 127 ] || exit 1
  chmod u+x -- nonexec.sh || exit 1
  [ "$(stat -c '%a' -- nonexec.sh)" = 700 ] || exit 1
  if ./nonexec.sh; then rc=0; else rc=$?; fi
  printf 'fixed status=%s\n' "$rc"
  [ "$rc" -eq 0 ] || exit 1
  sha256sum -c before.sha256 || exit 1
  [ "$(stat -c '%a' -- sentinel.txt)" = 600 ] || exit 1
  # Roll back precisely the fixture's original mode and verify it.
  chmod 600 -- nonexec.sh || exit 1
  [ "$(stat -c '%a' -- nonexec.sh)" = 600 ] || exit 1
  if ./nonexec.sh; then rc=0; else rc=$?; fi
  printf 'rollback status=%s\n' "$rc"
  [ "$rc" -eq 126 ] || exit 1
  sha256sum -c before.sha256 || exit 1
  printf 'Verified fixture invariants; removing only owned fixtures.\n'
  rm -- nonexec.sh sentinel.txt before.sha256 || exit 1
  cd -- .. || exit 1
  rmdir -- "$LAB" || exit 1
)
```

`umask 077` restricts initial ordinary creation; `mktemp -d` makes a unique private directory; `chmod 600` defines the exact starting mode. `stat` shows the requested metadata, not a security-policy verdict. `sha256sum` records content digests before the change; `-c` verifies those digests later. Hash agreement is strong evidence for unchanged content in the fixture, not proof that every metadata field or every host file is unchanged. The explicit `if` statements save the launch status before any other command. Expected 126/127/0/126 sequence tests failure, missing path, correction, rollback. The script has no stdout payload; its reviewed contract is to exit 0. In a real task, assert actual outputs and correctness as well. The sentinel content and mode checks give a bounded regression test, not a whole-system audit.

The lesson does not infer that a successful `chmod` is sufficient: the fixed direct launch, original mode check and sentinel checks are required. If fixed launch remains 126, do not make the mode broader; inspect mount, path, ACL and policy. If 127 persists, investigate interpreter and context. If a setup step fails, stop and retain the named workspace privately. Do not reuse an unexpected path or run recursive cleanup. Recheck exact directory identity and list only the fixture names you created; remove individually with owner approval, then `rmdir` the verified empty directory. No automatic deletion of an unknown directory is included. On unexpected residual files preserve them for review.

### 8.3 Guided activity 2 — Missing interpreter and CRLF, without changing system dependencies

This second exercise creates a private path with an intentionally absent interpreter and a CRLF shebang, then verifies an independently created healthy control script. Do not create or install the absent interpreter. The fixture uses a relative shebang interpreter name containing a slash (`./missing-interpreter`); Linux resolves this relative to the launch cwd. To avoid relying on that behavior across other systems, the fixture also tests a CRLF case with the known absolute interpreter `/bin/sh`. Run only in Linux Bash with the admission above. The healthy control prints a fixed marker and verifies it exactly. No external tools are launched by the fixture scripts themselves except the declared shell interpreter. Optional `strace` traces only the intentionally missing-interpreter launch; if tracing is not authorized, leave the switch at `no`.

```bash
(
  uid=$(id -u) || exit 1
  if ! [[ $uid =~ ^[0-9]+$ ]] || [ "$uid" -eq 0 ]; then
    printf 'Refusing root or unknown-identity lab\n' >&2; exit 1
  fi
  umask 077
  LAB=$(mktemp -d "$PWD/linux05-39b.XXXXXXXX") || exit 1
  cd -- "$LAB" || exit 1
  printf 'Private workspace: %s\n' "$(pwd -P)"
  date -u +%FT%TZ || exit 1
  [ -x /bin/sh ] || exit 1
  [ ! -e ./missing-interpreter ] && [ ! -L ./missing-interpreter ] || exit 1
  # A fixed private relative path; no PATH lookup by the kernel.
  printf '#!./missing-interpreter\nexit 0\n' > missing.sh || exit 1
  printf '#!/bin/sh\r\nexit 0\n' > crlf.sh || exit 1
  printf '#!/bin/sh\nprintf "fixture-ok\\n"\n' > control.sh || exit 1
  chmod 700 -- missing.sh crlf.sh control.sh || exit 1
  stat -c '%a %s' -- missing.sh crlf.sh control.sh || exit 1
  head -n 1 -- missing.sh || exit 1
  # Show all bytes of tiny fixture, avoiding a pipeline that masks read errors.
  od -An -tx1 -- crlf.sh || exit 1
  if ./missing.sh; then rc=0; else rc=$?; fi
  printf 'missing interpreter status=%s\n' "$rc"
  [ "$rc" -ne 0 ] || exit 1
  if ./crlf.sh; then rc=0; else rc=$?; fi
  printf 'CRLF status=%s\n' "$rc"
  [ "$rc" -ne 0 ] || exit 1
  if ./control.sh > control.out; then rc=0; else rc=$?; fi
  printf 'control status=%s\n' "$rc"
  [ "$rc" -eq 0 ] || exit 1
  printf 'fixture-ok\n' > expected.out || exit 1
  cmp -- control.out expected.out || exit 1
  # Set to yes ONLY after separate tracing admission and tool/version checks.
  TRACE_AUTHORIZED=no
  if [ "$TRACE_AUTHORIZED" = yes ]; then
    command -v strace >/dev/null 2>&1 || exit 1
    command -v timeout >/dev/null 2>&1 || exit 1
    if timeout 5s strace -o trace.txt -e trace=execve,openat -- ./missing.sh; then
      trc=0
    else
      trc=$?
    fi
    printf 'trace invocation status=%s\n' "$trc"
    printf 'Review trace privately; a nonzero status alone is not proof of ENOENT.\n'
    # Keep trace and fixtures for manual review. Never elevate if denied.
    exit "$trc"
  fi
  rm -- missing.sh crlf.sh control.sh control.out expected.out || exit 1
  cd -- .. || exit 1
  rmdir -- "$LAB" || exit 1
)
```

Expected: the missing-interpreter and CRLF direct launches fail, while `control.sh` succeeds and `cmp` confirms the exact marker. The status for a missing interpreter is commonly 127 in Bash, but the exercise intentionally accepts a nonzero result and requires you to inspect the specific error. A noexec mount or policy restriction may also cause failure: the healthy direct-launch control distinguishes a blanket denial but cannot by itself rule out per-file policy. Do not claim an ENOENT syscall was observed without a successful trace or equivalent evidence. The CRLF fixture must show `0d 0a` at the first line ending; a failure without the expected bytes does not support the CRLF hypothesis. `cmp` status 0 means byte equality for these files. The optional trace may fail due to restrictions or the intended exec failure; timeout status 124 generally means the timeout expired (consult local manual); 125/126/127 can also have wrapper/tool-specific meanings. Inspect the trace, command status and error layer; an empty or inaccessible trace is PENDING/BLOCKED. No tracing privilege changes. When tracing is enabled the block returns the trace invocation status and retains the directory for manual review; review and remove only `missing.sh`, `crlf.sh`, `control.sh`, `control.out`, `expected.out` and `trace.txt` if present and verified, then remove the empty directory. Retain sanitized evidence according to the module contract. Never use the directory name from an unrelated shell or a stale variable as a deletion target.

### 8.4 Alternative analytical path (no admitted VM or optional tools)

Use cases A–F and the illustrative outputs instead. Draw the launch pipeline, predict the status, calculate permission changes and identify the minimum sufficient independent checks. For each missing utility specify alternative evidence and limitations: no `namei` → inspect each known component with metadata under the correct identity; no `getfacl` → ACL remains unknown; no `readelf` → rely on an approved artifact manifest, do not pretend you inspected ELF headers; no trace → use exact stderr, metadata and a discriminating controlled test, syscall claim remains unverified. No GPU, paid API or cloud compute is required. Record conceptual analysis separately from live command proficiency.

## 9. Operational recovery, reliability and cost

### 9.1 Decision procedure

```text
Establish authorized target and intended execution context
  -> record exact attempt, stderr, status and impact
  -> shell lookup failure? inspect name, PATH, cwd, shell resolution
  -> explicit pathname failure? inspect all components and links
  -> permission denial? identify identity, DAC/ACL, mount, MAC
  -> executable present? inspect format, shebang, ELF loader/dependencies
  -> exec succeeds? inspect application input/config and relevant logs
  -> choose a narrow change with approval, backup and rollback
  -> retest original invocation and correct workload output
  -> check negative access expectations, unrelated files and regressions
  -> document remaining unknowns; escalate rather than bypass security
```

The questions can overlap and need not follow a rigid order. Do not change several layers at once. For an actual service, stop repeated retries if they risk data loss, duplicate writes or operational overload; obtain the service owner's approval for any mitigation. Preserve the original artifact hash, metadata and configuration via approved backup and recovery procedures before modification. A config rollback requires restoring the exact known-good artifact and appropriate permission/security context, not copying unrelated data. If a deployment is incompatible, rollback to a previously approved release or escalate to the release owner. Do not apply this lesson's synthetic chmod recipe to real services without authorization.

Functional verification: run the exact original launch in the intended context, assert expected output/input checksum or count, verify required access remains permitted and unrelated access remains denied, review relevant bounded logs and check repeated correct runs. A service may require a readiness check even after launch. Record the before/after identity, input, artifact revision, mode, timestamps, statuses and output evidence; if the original failure disappears but the output changes unexpectedly, recovery is not verified. A full postmortem is lesson 46's scope.

### 9.2 Engineering use cases and trade-offs

| Discipline | Example | Trade-off and evidence |
|---|---|---|
| Software / backend engineering | Executable not available in release image | Explicit dependencies improve reproducibility; absolute paths may reduce portability if the deployment contract differs. |
| Data engineering | ETL job cannot read mounted input or write output | Preserve data integrity; access expansion increases exposure. Check exact identity and directory semantics. |
| DevOps/SRE/platform/cloud | CI/CD runner succeeds, service fails under different environment | Reproducible artifacts and explicit runtime configuration reduce debugging; security policy must remain enforced. |
| ML/MLOps/AI infrastructure | Training job cannot launch a preprocessing helper or load native runtime library | Check compatibility before allocating expensive accelerators; GPU inventory alone does not prove launch success. |
| GenAI/agentic AI/full-stack | Tool worker starts but cannot open model/config | Separate process execution from application readiness; never allow an agent to relax permissions or disclose secrets on its own. |
| Distributed systems/solution engineering | Node-specific artifact/namespace mismatch | Compare node context and versions; don't assume a healthy node proves every target healthy. |

ILLUSTRATIVE cost reasoning: a reserved training VM billed at ₹120/hour for 30 minutes of failed retries incurs ₹120 × (30/60) = ₹60, assuming uniform elapsed-time billing and no minimum, tax or other charge. If a bounded preflight takes 2 minutes and prevents those retries, its comparable cost is ₹4 and the hypothetical difference is ₹56. These are invented planning numbers, not prices or observed savings; preflight may not catch all failures, and billing granularity and reservation terms matter. Preflight should use the intended context and verify actual dependencies, not just `test -x` or a GPU inventory. A more expensive host does not repair a missing file. Avoid unnecessary invasive tracing; start with metadata to minimize overhead and privacy risk.

## 10. Common mistakes and compatibility boundaries

| Mistake | Better approach |
|---|---|
| `chmod 777` or recursive permission changes for any denial | Identify actual denied operation and minimum authorized access; preserve unrelated classes. |
| Run everything as root | Reproduce under the intended ordinary authorized identity; root may hide the issue. |
| A file exists, therefore ENOENT is impossible | Verify interpreter/loader, ancestors and actual namespace. |
| A file is readable, therefore executable | Check execute/search permissions, mount, policy and format. |
| Use `bash script` to bypass direct execution | Respect mount and policy; verify intended interpreter and launch mechanism. |
| Change global PATH or load random libraries | Validate exact artifact and approved scoped environment. |
| A successful `which`, `test -x`, or `stat` proves execution | These are partial observations; verify the actual invocation and functional output. |
| Use `ldd` to inspect unknown binaries | Prefer approved metadata inspection in isolation; do not execute untrusted content. |
| Treat all failed `openat` calls as root cause | Distinguish normal probing from required resource failure; correlate with outcome. |
| Publish entire environment or audit logs | Collect minimum allowed evidence, redact private paths, identities and credentials. |

Native Linux, VMs and containers differ in filesystem root, mount namespace, UID/GID mapping, security profiles, available interpreter, architecture and libc. WSL 2 uses a Linux kernel but Windows-mounted file modes and case rules can differ; use admitted Linux-side files. GNU tools and BusyBox may have different options and error texts; Bash and other shells have different command lookup/fallback details. Some systems do not use systemd or SELinux/AppArmor, and availability of audit logs is not guaranteed. Package names and versions depend on distro. Inspect the installed `man` or built-in `help` before running optional commands. No need to install a runtime, driver, kernel module or emulator to finish conceptual study.

## 11. Independent practice and mastery verification

Attempt these without the guided cases visible. Do not use administrative access, real service files or unknown artifacts. No complete solutions are supplied for the independent work. Use paper fixtures if live admission is unavailable.

1. A file is 640 and a parent directory is 600; the intended caller owns both. Predict whether direct execution can succeed assuming all other layers allow it. State the minimal mode changes, preserving group/other rights, and why each is needed. Explain why an actual deployment may intentionally prohibit either change.
2. A job runs from `/lab/repo` but a service starts at `/lab` and calls `./bin/run`. Draw both resolved paths. Design one controlled test and a separate validation of an input path read by the program.
3. A script exists with mode 700. Its first line bytes end in `0d 0a`; the shell reports missing file. Provide two competing hypotheses, a metadata/byte inspection plan, and a source-level correction/rollback plan without running a bypass invocation.
4. A simulated ELF header says AArch64; the target kernel reports x86_64. Design a safe metadata-based compatibility check and an approved release correction. Explain what the header cannot prove.
5. A simulated `execve` succeeds, then an `openat` of `./config.ini` fails EACCES. Explain what is and is not proven. Identify three possible access layers and evidence for each.
6. A service's mode bits allow execution, but an enforcing policy denial is reported for a matching path. Explain the evidence needed to correlate the denial; define a safe escalation and negative access regression check without disabling policy.
7. In an admitted fresh private directory, repeat activity 1 using a new synthetic script that prints a known line. Choose one permission change, capture status/output before and after, confirm checksum and unaffected sentinel, restore original mode and clean up. Independently write a short safe script, with no broad deletion, no privilege changes and a stop-on-unexpected-outcome rule. If you lack admission, present your plan and mark live work pending.
8. Calculate the cost of a hypothetical 45-minute failed job at ₹80/hour, then a 3-minute preflight at the same rate. State assumptions and why this is not a claim of realized savings.

### Evidence submission

| Required field | Your record |
|---|---|
| Environment admission, scope, identity and tool versions | |
| Time, command, expected behavior and observed status | |
| Exact sanitized error, path metadata, shebang/format or trace evidence | |
| Strongest hypothesis and competing explanation | |
| One controlled change or proposed discriminator, authorization, rollback | |
| Functional output and negative/regression checks | |
| Cleanup verification and remaining uncertainty | |
| Evidence classification | |

Use the module labels: DOCUMENTED for manual behavior; ILLUSTRATIVE for conceptual examples; SIMULATED for invented incident fixtures; OBSERVED only when executed in an admitted environment with command, time, scope and status recorded; RECORDED only with provenance; CALCULATED for arithmetic from stated inputs; ESTIMATED for planning; HYPOTHESIS for candidate explanation; VERIFIED FINDING only with independent scoped evidence and a discriminator; PENDING/BLOCKED for unavailable execution or evidence. Missing is not zero, and successful status is not proof of correct interpretation.

### Proposed lesson mastery gate

- Theory: explain all five launch layers, directory search, 126 vs 127 vs errno, missing interpreter versus missing library, and why DAC alone is insufficient; identify at least two alternatives for a single EACCES/ENOENT symptom.
- Practical: reproduce the two roadmap failures and one narrow correction, verify expected functional outcome, original mode rollback, unchanged sentinel and safe cleanup. Document statuses and actual scoped evidence; no unsafe permission changes.
- Independent reasoning: solve at least six of the eight exercises correctly as a proposed study threshold, including mandatory correctness of exercises 5–7's safety and diagnostic decisions. An unsafe change, fabricated evidence or unsupported conclusion is a veto regardless of score. For exercise 7, an analytical plan is not a live pass; the practical gate remains pending until actual authorized execution is evidenced.
- Explain your work without command notes, identify remaining uncertainty and know when to escalate. If a gate fails, revise the relevant upstream topic and repeat a bounded exercise. Learner mastery is not automatically granted by lesson completion.

## 12. Handoff and curriculum boundaries

This lesson provides foundational application-execution troubleshooting, not advanced ELF implementation, compiler toolchains, package building, kernel development, exploitation, policy engineering or production change authority. Reuse the diagnostic worksheet in [lesson 40](40-port-conflicts-dns-failures-and-connection-timeouts.md), [lesson 41](41-systemd-failed-service-and-log-correlated-troubleshooting.md), [lesson 45](../SC12-Controlled-Benchmarking-Incident-Response-and-Recovery/45-incident-triage-hypothesis-evidence-and-root-cause-analysis.md), and [lesson 46](../SC12-Controlled-Benchmarking-Incident-Response-and-Recovery/46-safe-remediation-rollback-verification-and-postmortems.md). The skills support [Lab 07](../Labs/07-troubleshoot-failed-service-and-port-conflict.md), [Lab 08](../Labs/08-build-incident-timeline-and-validate-remediation.md), and [Project 03](../Projects/03-ai-inference-host-incident-response-and-performance-report.md), followed by the integrated Linux capstone. These future scheduled references are navigation to the original tree, not assertions that those lesson files or labs already exist or have been mastered.

Proceed to lesson 40 only after reviewing this lesson's learning outcomes and recording any pending practical verification. No lesson or module freeze is implied by reading this material.
