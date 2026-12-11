# Subprocess and Running External Commands Safely

> **Discipline:** 02-Python Programming & DSA  
> **Stage:** 01-Programming & Computational Thinking  
> **Category:** C02-Practical Python and Data Processing  
> **Module:** 14-Standard-Library-Toolkit  
> **Subcategory:** SC03-Filesystem-Archives-Processes-and-Portability  
> **Lesson:** 10-subprocess-and-running-external-commands-safely.md  
> **Sequence:** 43/88 in the category; 11/26 in the module  
> **Teaching baseline:** Python 3.13 | Standard library only  
> **Suggested study time:** 5–7 hours, including independent practice (adjust after the diagnostic).

## 1. Purpose, prerequisites and learning outcomes

A Python program frequently needs functionality that another executable already provides. A data-quality pipeline may invoke a trusted validator; a build system may invoke a compiler; an ML pipeline may run a separately packaged evaluation program. The challenge is not merely starting these tools. It is correctly passing data, handling failure, controlling execution, and cleaning up resources without accidentally giving a caller permission to run arbitrary commands.

This lesson teaches the local process boundary. It builds on the terminal and operating-system process fundamentals, Module 07's standard streams and exit codes, Module 06's exception handling and resource ownership, and the preceding temporary-file lesson. It reuses the duration-measurement lesson for timeouts and measurements. Advanced concurrent process supervision, process groups, asynchronous subprocess orchestration, operating-system security policy, and distributed execution belong in later coverage. A subprocess is neither a distributed job nor a security sandbox.

By the end you should be able to:

- Explain a parent process, a child process, an executable, an argument vector, inherited resources, pipes, and exit status.
- Start a fixed trusted executable with `subprocess.run()`, inspect its `CompletedProcess`, exchange bytes or text, and handle nonzero exit status correctly.
- Distinguish a launch failure, a child failure, a timeout, a decoding failure, and an invalid application response.
- Configure a child working directory and environment without mutating the parent's state.
- Explain why `shell=False` and argument lists reduce shell interpretation but do not authorize commands or constrain the target executable's own behavior.
- Use an explicit allowlist of operations and arguments, controlled input sizes, and a documented output protocol.
- Apply `Popen` for basic lifecycle control, use `communicate()` correctly, and explain why waiting with unread pipes can deadlock.
- Demonstrate correct cleanup and timeout handling in a local synthetic workflow, and explain its portability and resource limits.

### Prerequisite diagnostic (attempt before coding)

| Question | Minimum correct understanding |
|---|---|
| What is the difference between a program and a process? | A program is executable instructions; a process is a running instance with execution state and OS resources. |
| What are stdin, stdout, and stderr? | Input, normal output, and diagnostic streams; they are not themselves exit statuses. |
| What does `sys.exit(3)` communicate? | In an ordinary standalone script, a nonzero termination status is observable by its caller. |
| Does `os.chdir()` change only a child? | No. It changes the current process's working directory. |
| Why use `with TemporaryDirectory()`? | The context owns the temporary directory and attempts cleanup on exit. |
| Why not use `assert` to validate an external request? | Optimized execution can remove assertions; external boundaries need explicit checks. |
| How do you measure elapsed duration? | Subtract readings from the same suitable monotonic clock, e.g. `perf_counter()`. |

If you cannot explain two or more answers without reading them, revisit Modules 06 and 07 and the earlier timing lesson before proceeding. Do not count reading a solution as mastery.

### Safe practice environment

Use a local, non-administrator account with a trusted desktop/server Python 3.13 interpreter. Create a new disposable directory outside the curriculum repository. Check `python --version` (or use the appropriate interpreter command for your installation). Copy each standalone example into its own scratch script and run it with that interpreter. The examples use `sys.executable` to launch the same interpreter, not a hard-coded `python` found on `PATH`. Verify that this is the interpreter you intend to trust. Do not execute arbitrary commands suggested by an AI agent, run examples from a suspicious repository, change permissions on system directories, or use actual credentials in the exercises. No network connection, third-party library, elevated privilege, or real business data is required. Stop if the environment disallows starting children; do not bypass that restriction. The guided lab has two scratch files; they do not become new curriculum files.

All examples assume a normal functioning CPython installation with the standard library and that `sys.executable` names a usable executable. A restricted notebook, embedded interpreter, mobile runtime or browser-based Python environment may not satisfy this prerequisite. Use a local terminal instead of modifying its security settings.

## 2. Processes, command arguments and communication

### 2.1 A program versus a running process

An executable on disk is inert until the operating system starts it. A running process has an identity (usually represented by a PID), an address space, execution state, open resources, a working directory, an environment, and one or more threads. When a Python parent requests a child, the OS creates a separate execution context. The implementation details differ across platforms and may involve different process-creation mechanisms; do not assume every invocation literally uses `fork()`.

A Python function call normally runs inside the caller's process and shares access to its objects. Running a new interpreter is different: ordinary Python lists and dictionaries are not directly shared. A child can change its own variable without changing the parent's variable. To exchange data, define an interface: arguments, streams, files, a socket, or another explicit IPC mechanism. A process boundary also does not automatically prevent a child from accessing files available to the same user.

```text
Parent Python process                     Child process
+--------------------------+             +------------------------+
| validate operation/data  | -- argv --> | fixed trusted program  |
| configure cwd/env        | -- stdin -> | read/compute           |
| supervise lifecycle      | <- stdout - | structured result      |
| collect diagnostics      | <- stderr - | diagnostic messages    |
| inspect termination      | <- status - | terminate              |
+--------------------------+             +------------------------+
```

The arrows represent data flowing through operating-system-managed interfaces. They do not represent direct calls to the child's Python objects. The parent owns the responsibility to supervise the process it starts, handle the result and close resources it opened.

### 2.2 Executable, argument vector and command shell

An executable is the program to launch. An argument vector is an ordered sequence describing how it is invoked. In a POSIX execution model, an executable receives an array of argument strings; on Windows, process creation uses a command-line string and Python translates a supplied sequence into a command line for the target. Programs may parse that command line differently. Do not assume Unix quoting conventions are universal.

A shell is itself a program that interprets command syntax. It can recognize quoting, variable expansion, wildcards, pipelines, redirection and command separators. Shell syntax is not the same as the arguments intended for the target. In the examples, the parent supplies a list and does not ask a shell to interpret it. `-c` is a Python interpreter option, not a general-purpose way to pass user-provided commands. The text following it is executable Python code, so it must be fixed, trusted code authored by you.

### Demonstration 1 — fixed executable, fixed code, separate data

```python
import subprocess
import sys

result = subprocess.run(
    [sys.executable, "-I", "-c", "print(2 + 3)"],
    capture_output=True, text=True, encoding="utf-8",
    check=True, timeout=5,
)
print(result.stdout.strip())
print(result.returncode)
```

Expected output:

```text
5
0
```

Trace the execution: the parent asks the OS to start a Python interpreter; `-I` selects isolated interpreter mode; `-c` specifies the fixed program; the child's `print` writes to its stdout; Python collects output, waits and returns a result object. `-I` ignores Python-specific environment settings and excludes certain potentially unsafe import locations; it does not remove permissions, disable networking, or constrain arbitrary code execution. The example uses it as one layer of predictable interpreter startup.

### Demonstration 2 — data containing spaces remains one argument

```python
import subprocess
import sys

result = subprocess.run(
    [sys.executable, "-I", "-c",
     "import sys; print(len(sys.argv)-1); print(repr(sys.argv[1]))",
     "batch report; draft & notes"],
    shell=False, capture_output=True, encoding="utf-8",
    check=True, timeout=5,
)
print(result.stdout, end="")
```

Expected output:

```text
1
'batch report; draft & notes'
```

There is one data argument, including its spaces and punctuation. Do not add shell quotes into the argument string: those would be actual characters passed to the target. This example uses a known Python interpreter, not a shell script or Windows batch file. The target merely displays the data with `repr`. A different target might treat the same input as code, an option, a file path, or an instruction. That is why safe parsing is not the same as authorization.

### 2.3 When a process is the wrong abstraction

| Need | Prefer | Reason |
|---|---|---|
| Copy a file | `shutil.copyfile()` / `copy2()` as appropriate | Direct API, explicit paths and errors; no command parser. |
| Enumerate files | `pathlib.Path.iterdir()` or `glob()` | Portable filesystem semantics without shell expansion. |
| Calculate a sum | Python `sum()` | Avoid process creation and serialization overhead. |
| Use an existing trusted non-Python CLI with a documented contract | `subprocess.run()` | Tool already has a process interface; supervise it. |
| Control a longer-lived child with interactive lifecycle needs | `Popen`, or later asynchronous orchestration | More control and more ownership obligations. |

Launching a process is justified when the interface or isolation of execution state matters, not because the operation can be typed into a terminal. A native library can have its own safety and compatibility risks, but removing an unnecessary shell and external executable removes several failure modes.

## 3. `subprocess.run()` — synchronous process execution

### 3.1 The API contract

Representative signature (common options, not all constructor arguments):

`subprocess.run(args, *, stdin=None, input=None, stdout=None, stderr=None, capture_output=False, shell=False, cwd=None, timeout=None, check=False, encoding=None, errors=None, text=None, env=None, **other_popen_kwargs)`

| Parameter | Meaning and engineering implication |
|---|---|
| `args` | Command specification; for these exercises use a list starting with a trusted executable path. Each following entry has a specific purpose. |
| `stdin`, `stdout`, `stderr` | Configure stream redirection: inherited stream by default, `PIPE`, `DEVNULL`, or a suitable file object/descriptor. |
| `input` | Bytes in binary mode, string in text mode; supplies child stdin via communication. Do not combine with explicit `stdin`. |
| `capture_output=True` | Collect stdout and stderr separately. Do not also specify `stdout` or `stderr`. |
| `check=True` | Convert a nonzero exit status into `CalledProcessError`. The default is `False`, which returns the status for explicit inspection. |
| `timeout` | Waiting/communication timeout in seconds. Use an explicit positive finite budget for this lesson. Not a guaranteed end-to-end hard real-time deadline. |
| `encoding`, `errors`, `text` | Select and configure text decoding/encoding. Binary is the default when text mode is not requested. |
| `cwd` | Initial child working directory; does not change parent cwd. |
| `env` | Replacement environment mapping, not a patch merged automatically with the parent. |
| `shell` | Whether to explicitly request a shell. Keep `False` here. |

The result is a `CompletedProcess` object, not the child's stdout string and not a live process handle. Its `args`, `returncode`, `stdout` and `stderr` attributes let the parent inspect the outcome. If a stream was not captured, its corresponding attribute is normally `None`. `result.check_returncode()` raises if the stored return status is nonzero.

A zero return code normally indicates success under the child's CLI contract; it does not prove that the output is correct. A tool may define other conventions. An error message on stderr does not, by itself, prove failure, and stdout can contain data even on failure. Read the exit status and application-level protocol separately.

### Demonstration 3 — success with diagnostic output

```python
import subprocess
import sys

result = subprocess.run(
    [sys.executable, "-I", "-c",
     "import sys; print('record=42'); print('notice', file=sys.stderr)"],
    capture_output=True, encoding="utf-8", check=True, timeout=5,
)
print(result.returncode)
print(repr(result.stdout))
print(repr(result.stderr))
```

Expected output:

```text
0
'record=42\n'
'notice\n'
```

The child emits a normal record and a diagnostic. Because the streams are separate, machine-readable stdout remains clean. Text mode normalizes incoming newline sequences; it is not a byte-for-byte transport. The explicit UTF-8 decoder matches these ASCII-only outputs. For a non-ASCII protocol, configure the child to emit the same encoding rather than merely choosing a decoder on the parent side.

### Demonstration 4 — binary input and binary output

```python
import subprocess
import sys

result = subprocess.run(
    [sys.executable, "-I", "-c",
     "import sys; sys.stdout.buffer.write(sys.stdin.buffer.read()[::-1])"],
    input=b"abc\x00", capture_output=True, check=True, timeout=5,
)
print(type(result.stdout).__name__)
print(result.stdout.hex())
```

Expected output:

```text
bytes
00636261
```

The parent sends four bytes through stdin, including a zero byte. The child reverses their order and writes the four resulting bytes. This is not a command-line argument; embedded nulls are generally invalid in command arguments. The byte stream can carry them. Avoid converting arbitrary binary output to text unless a protocol specifies an encoding.

### Demonstration 5 — explicit Unicode text contract

```python
import subprocess
import sys

result = subprocess.run(
    [sys.executable, "-I", "-X", "utf8", "-c",
     "import sys; print(sys.stdin.read().upper(), end='')"],
    input="café", encoding="utf-8", errors="strict",
    capture_output=True, check=True, timeout=5,
)
print(result.stdout == "CAFÉ")
```

Expected output:

```text
True
```

The input string becomes UTF-8 bytes and the child's UTF-8 interpreter mode reads those bytes. The child writes a transformed string; the parent decodes the response with the matching encoding. The Boolean output avoids depending on the display terminal's ability to render accented characters. If the child sends invalid UTF-8, strict decoding can raise `UnicodeDecodeError`. Replacing bad bytes with a placeholder may be acceptable for human diagnostics but is usually inappropriate for an exact structured-data contract.

### 3.2 Stream selection and bounded capture

Choose how to connect each stream before launching the child. Inheriting stdout/stderr is useful for simple interactive commands but can disclose data directly to a terminal or service log. `DEVNULL` discards data; use it only for a stream whose information is intentionally unnecessary. Redirecting a stream to a file can avoid keeping all output in RAM, but the file can grow without limit and consume disk space. A pipe has finite OS buffering, but the data accumulated by `run(capture_output=True)` is not limited to the pipe's capacity. The parent drains the pipe while retaining output in memory.

Do not confuse these three limits:

- A **protocol output bound** is a guarantee from trusted program behavior and validated input (for example, one small JSON result).
- A **post-capture size check** rejects an oversized response after it has already been buffered. It protects downstream parsing but cannot retroactively protect memory.
- An **enforced streaming output budget** must count bytes during reads, terminate or throttle the process as needed, coordinate both output streams and apply OS-level constraints where appropriate. This requires more sophisticated supervision than the guided `run()` wrapper.

For a known child emitting bounded data, simple capture is suitable. For noisy or untrusted tools, use a carefully designed supervisor, not an unbounded capture call with a small timeout and a false claim that memory is bounded. A fast child can produce very large amounts of output within a short timeout. Use least privilege, deployment-level CPU/memory/disk quotas and process isolation as separate controls.

### Demonstration 6 — file redirection and explicit closure

```python
from pathlib import Path
import subprocess
import sys
from tempfile import TemporaryDirectory

with TemporaryDirectory(prefix="process-output-") as work:
    target = Path(work) / "result.txt"
    with target.open("xb") as output:
        result = subprocess.run(
            [sys.executable, "-I", "-c", "print('verified')"],
            stdout=output, stderr=subprocess.DEVNULL,
            check=True, timeout=5,
        )
    print(result.stdout is None)
    print(target.read_text(encoding="utf-8").strip())
print(not target.exists())
```

Expected output:

```text
True
verified
True
```

The parent creates a new file exclusively in a disposable directory and passes its handle to the child. The file is closed before reading or removing the directory. This is a trusted one-line producer; the example does not implement a disk quota. `read_text()` here is appropriate only because the data is known small. Do not redirect unknown workloads to valuable existing files or suppress the only useful diagnostics for a failing production job.

## 4. Failure models and error handling

### 4.1 Separate failure classes

| Event | What you observe | Response |
|---|---|---|
| Request does not meet your contract | Your own `TypeError`/`ValueError` before launch | Reject; do not spawn anything. |
| Executable missing, inaccessible, or invalid cwd | Often `FileNotFoundError`, `PermissionError`, another `OSError` | Fix deployment/configuration; do not fabricate a child's exit code. |
| Child returns nonzero | `returncode`, or `CalledProcessError` with `check=True` | Interpret the tool's documented status; avoid treating result as success. |
| Communication exceeds budget | `TimeoutExpired` | Report timeout separately; consider cleanup/unknown side effects. |
| Text decoding fails | `UnicodeError` subclass | Verify encoding or reject corrupt output. |
| Output protocol violated | Your own protocol exception or validation error | Do not pass invalid output to downstream processing. |
| Parent interrupted or shutdown | Interruption/exception, lifecycle may need attention | Perform appropriate cleanup; propagate interruption. |

The operating system can fail to start a child before any useful return code exists. Some process-creation paths on certain platforms can instead expose certain launch problems as a child exit status; the exact behavior depends on the OS and Python implementation. Do not assume a particular numeric exit status means executable not found. For a process terminated by a signal, a negative `returncode` can identify the signal on POSIX; that interpretation is not portable to Windows. Avoid designing arbitrary status meanings from platform assumptions.

### Demonstration 7 — explicit failure status

```python
import subprocess
import sys

result = subprocess.run(
    [sys.executable, "-I", "-c",
     "import sys; print('invalid sample', file=sys.stderr); sys.exit(7)"],
    capture_output=True, encoding="utf-8", check=False, timeout=5,
)
print(result.returncode)
print(result.stderr.strip())
print(result.stdout == "")
```

Expected output:

```text
7
invalid sample
True
```

`check=False` is useful for tools with documented multi-status protocols, or for a wrapper that explicitly converts all statuses into a typed report. It is not permission to ignore failure. With `check=True`, the same nonzero status raises; inspect the exception in a narrow handler.

### Demonstration 8 — exception for nonzero exit

```python
import subprocess
import sys

try:
    subprocess.run(
        [sys.executable, "-I", "-c",
         "import sys; print('rejected', file=sys.stderr); sys.exit(4)"],
        capture_output=True, encoding="utf-8", check=True, timeout=5,
    )
except subprocess.CalledProcessError as exc:
    print(exc.returncode)
    print(exc.stderr.strip())
```

Expected output:

```text
4
rejected
```

`CalledProcessError` provides `cmd`, `returncode`, `stdout`/`output`, and `stderr` where available. These values may contain sensitive data. Never indiscriminately log the complete command, environment, input, captured response or exception text. A secret placed in an argument may be visible to process inspection tools; stdin or a protected credential mechanism may reduce that particular exposure, but does not make a secret universally safe. This lesson uses no secrets.

### Demonstration 9 — launch error with a deliberately absent executable

```python
from pathlib import Path
import subprocess
from tempfile import TemporaryDirectory

with TemporaryDirectory(prefix="missing-exe-") as work:
    missing = Path(work) / "no-such-executable.exe"
    try:
        subprocess.run([str(missing)], check=True, timeout=5)
    except FileNotFoundError:
        print("launch failed: executable absent")
    except subprocess.CalledProcessError:
        # Some platform implementations may expose this as an exit failure.
        print("launch failed: executable absent")
```

Expected output on the teaching environment:

```text
launch failed: executable absent
```

The path is under a newly created private directory and cannot refer to a normal installed executable. The fallback covers an implementation that surfaces the missing executable through a failed status. Other errors such as permission failures should remain visible rather than being mislabeled. The handler does not pretend that a missing executable actually ran the intended calculation.

### 4.2 Retry and partial results

A retry is not a universal error-recovery strategy. Retrying an invalid request repeats a validation failure. Retrying a missing program wastes time. Retrying a transient failure may help, but only if you can characterize the failure as transient and the operation is safe to repeat. A timeout does not prove that the child made no external changes. A child may have already written data or submitted a request before the parent noticed a timeout. An eventual exit status cannot undo those effects. For side-effecting tools, use an idempotency strategy, transactional staging, or explicit reconciliation. The guided lab is pure apart from local process creation and workspace lifecycle; it does not retry.

## 5. Timeout management and lifecycle

A timeout is a limit on how long the supervising API waits in the relevant operation. It is not automatically a deadline covering process creation, cleanup, parsing, downstream work, and descendants. With `run(timeout=...)`, a timeout during communication leads to killing and waiting for the direct child before raising `TimeoutExpired`. Process creation itself may take longer than the requested timeout, and cleanup can take additional time. If a child starts descendants, killing the direct child does not necessarily terminate those descendants; inherited pipe handles can further complicate cleanup. For that reason, the exercises use single known children which never spawn further processes.

### Demonstration 10 — controlled timeout

```python
import subprocess
import sys

try:
    subprocess.run(
        [sys.executable, "-I", "-c", "import time; time.sleep(10)"],
        stdin=subprocess.DEVNULL, capture_output=True,
        check=True, timeout=0.2,
    )
except subprocess.TimeoutExpired:
    print("child exceeded timeout")
```

Expected output:

```text
child exceeded timeout
```

The sleep is intentionally longer than the wait limit. It is a controlled teaching fixture, not a CPU stress test. The timeout exception has `cmd` and `timeout` attributes, with possible partial output. `TimeoutExpired.output` and `.stderr` can be bytes even when text mode was requested, or `None` when nothing was captured. Do not assume the exception carries decoded text or complete output. The example discards it rather than treating partial data as a successful result. Exact elapsed time is intentionally not asserted.

### 5.1 Budget across multiple operations

For a series of calls, use the remaining duration from a monotonic deadline rather than applying a fresh full timeout to every step. For example, if the end-to-end target is 5 seconds and the first step consumed 3.2 seconds, only about 1.8 seconds remain. Compute `remaining = deadline - time.monotonic()` before each launch; do not launch if remaining is nonpositive. The subprocess timeout still does not guarantee a hard wall-clock cap on creation and cleanup. A service that needs enforcement of a process-tree deadline should use an appropriate supervisor with separate OS controls.

Do not subtract Unix wall-clock timestamps to enforce an execution budget; wall time can jump. Use monotonic elapsed time for latency and wall-clock timestamps for human-facing event times. Module 14's clock lesson establishes this distinction.

## 6. Working directory and environment configuration

The current working directory is used by relative-path operations performed by a child. It also matters to applications that automatically look for configuration, modules, plugins, or data in the current directory. Setting `cwd` does not jail the child inside that directory. Absolute paths and parent-directory traversal may remain available if permissions permit them. Select a trusted directory, not an arbitrary unvalidated path supplied by a user.

### Demonstration 11 — child cwd without changing parent cwd

```python
from pathlib import Path
import subprocess
import sys
from tempfile import TemporaryDirectory

parent_dir = Path.cwd()
with TemporaryDirectory(prefix="process-cwd-") as work:
    marker = Path(work) / "sample.txt"
    marker.write_text("local sample", encoding="utf-8")
    result = subprocess.run(
        [sys.executable, "-I", "-c",
         "from pathlib import Path; print(Path('sample.txt').read_text(encoding='utf-8'))"],
        cwd=work, capture_output=True, encoding="utf-8",
        check=True, timeout=5,
    )
    print(result.stdout.strip())
    print(Path.cwd() == parent_dir)
```

Expected output:

```text
local sample
True
```

The child resolves `sample.txt` relative to its own initial working directory. The parent does not need `os.chdir()`. Changing the parent's cwd is especially risky in a program where multiple threads use relative paths. Prefer explicit paths and child-specific configuration.

### 6.1 Child environment

Environment variables are string mappings used by programs and operating-system facilities. A child normally inherits the parent's environment if `env` is omitted. Passing `env` replaces it. Copying the whole environment and overriding one variable is convenient, but it can propagate unrelated tokens, proxy settings, import paths, loader settings, and user-specific configuration. For a tightly scoped integration, specify only the needed variables plus necessary trusted platform-specific settings. Do not accept arbitrary environment names or values from the request.

### Demonstration 12 — explicitly selected environment

```python
import os
import subprocess
import sys

before = os.environ.get("LESSON_PROCESS_PROFILE")
child_env = {"LESSON_PROCESS_PROFILE": "training"}
if os.name == "nt" and "SystemRoot" in os.environ:
    child_env["SystemRoot"] = os.environ["SystemRoot"]

result = subprocess.run(
    [sys.executable, "-I", "-c",
     "import os; print(os.environ['LESSON_PROCESS_PROFILE'])"],
    env=child_env, capture_output=True, encoding="utf-8",
    check=True, timeout=5,
)
print(result.stdout.strip())
print(os.environ.get("LESSON_PROCESS_PROFILE") == before)
```

Expected output:

```text
training
True
```

On Windows, a valid `SystemRoot` may be necessary for the child to start. Some executables and installations require additional variables, especially libraries loaded at runtime. This mapping is suitable for the known Python child in the tested environment, not a universal environment for every program. A deployment must document and test its own minimum environment. Python isolated mode also does not remove all OS-level environment influences or make an untrusted system-wide installation safe. The parent remains responsible for its trusted installation and process permissions.

## 7. Security: parsing, authorization and execution boundaries

### 7.1 Threat model

Imagine a service receives a request to calculate a dataset summary. An attacker controls the operation name, parameters and input records. The service account may have access to files, environment configuration and other resources. The service must not allow the request to select an executable, change the child's code, choose a working directory, inject flags, or supply a new environment. Treat every request field as data until it passes explicit validation.

Shell injection happens when data is interpreted as command syntax by a shell. Avoid constructing command strings with user-controlled fragments. Do not use `os.system()`, dynamic `shell=True` commands, `eval()`, or user-controlled Python `-c` code as a convenience mechanism. A shell can be useful for an administrator's fixed script, but it introduces another language and another parser; the application must not hand untrusted inputs to that parser. This lesson deliberately contains no runnable unsafe shell examples.

Argument injection is distinct: an argument can have unwanted meaning to the executable even if no shell exists. For example, a program may interpret a leading hyphen as a flag that changes output destinations, enables plugins or selects a different mode. Use a fixed executable and fixed flags, validate values according to the tool's own grammar, and put ordinary payloads in a data channel such as stdin when possible. Some tools support `--` to end option parsing; this is a tool-specific convention, not a universal defense. Passing a list is not a permission check.

| Risk | Appropriate control | What the control does not guarantee |
|---|---|---|
| Shell interpretation | No shell; fixed executable and argument sequence | Safety of the target's own argument/data parser |
| Executable substitution | Trusted fully qualified executable and controlled deployment | Integrity of a compromised installation |
| Unexpected operation/flag | Allowlist exact operation IDs and fixed flags | That allowed functionality is safe for all data |
| Code injection | Keep executable code constant; pass validated data separately | Safety of untrusted dependencies or plugins |
| Environment exposure | Minimal trusted environment, no secrets in args | Full isolation from filesystem or other OS resources |
| Path/config abuse | Private cwd, fixed paths, controlled import behavior | A filesystem sandbox or race-free hostile-path handling |
| Resource exhaustion | Input/output contracts, deadlines, OS quotas as needed | Hard limits from `run(timeout=...)` alone |
| Misleading success | Status plus response-schema and semantic validation | Correctness of every possible child implementation |

### 7.2 The allowlist pattern

A useful application-level design maps stable business operation IDs to known implementation choices. For example, `sum` and `count` are two operations, not executable names. Unknown operations must be rejected, not interpreted as an executable path or arbitrary flags. The guided lab sends a fixed program and a validated operation name to the trusted Python executable. A caller cannot alter the code or flags. The child independently chooses only the known behavior. Restrict numeric input to exact integers within stated bounds and limit record count before serializing. Avoid coercing arbitrary objects to strings or silently accepting Boolean values as numbers.

For real systems, authorize the requested operation for the authenticated caller as well as checking it is in the application allowlist. An operation may be globally supported but not permitted for a specific user. This lab has no identity or multi-tenant permissions model and is not a general remote command-execution service.

### 7.3 Windows and POSIX differences

| Concern | POSIX | Windows |
|---|---|---|
| Program launch | OS process creation plus execution of program; implementation may optimize | Windows process creation API; argument sequence converted to command-line string |
| Quoting | Arguments supplied separately for ordinary direct execution | Target program's parser matters; normal Python arguments are handled by Python's conversion rules |
| Shell | Often `/bin/sh` when requested | Usually system command interpreter when requested |
| Batch scripts | Shell-script interpreter behavior depends on program/script | `.bat` and `.cmd` may be interpreted through a shell even without explicitly requesting one |
| Exit code | Negative return code can indicate termination by signal | Do not use POSIX signal interpretation |
| Process termination | `terminate()` sends SIGTERM; `kill()` sends SIGKILL | `terminate()` uses Windows termination mechanism; `kill()` is an alias |
| Environment | String mapping; bytes mapping possible on POSIX | String mapping; necessary system variables may need retention |

Do not generalize a demonstration with `sys.executable` to arbitrary Windows batch scripts. This curriculum avoids launching them with untrusted values. Windows shell search behavior changed in Python 3.12; that hardening does not remove the need for trusted executable selection. Use a full path to the intended interpreter rather than relying on `PATH`, `cwd`, or `shlex` escaping for cross-platform execution. `shlex` follows Unix shell conventions and is not a generic Windows command-line parser. Even a full path should be selected by the application, not by an untrusted caller.

## 8. Foundational `Popen` and process cleanup

`run()` starts and waits for a child. When you need a live handle, `subprocess.Popen()` returns a process object immediately after creation. It gives you access to the process ID, redirected streams and lifecycle methods. More control means more responsibility for waiting, reading pipes and closing handles.

Common interface: `Popen(args, *, stdin=..., stdout=..., stderr=..., cwd=..., env=..., shell=False, ...)` (abridged). Its important methods include:

| Method/attribute | Contract |
|---|---|
| `pid` | OS process identifier; may later be reused by the OS. |
| `poll()` | Observe termination without waiting indefinitely; returns `None` while no exit status is observed. |
| `wait(timeout=None)` | Wait for termination and obtain status; a timeout does not kill the process. |
| `communicate(input=None, timeout=None)` | Exchange data and collect streams while waiting for completion; buffered results can consume memory. A timeout does not automatically kill the process. |
| `terminate()` | Request termination of the direct child, with platform-specific semantics. |
| `kill()` | Force termination of the direct child using platform-specific semantics. |
| `returncode` | Initially typically `None`; populated when termination is observed. |

If `stdout=PIPE` or `stderr=PIPE`, a child that fills a pipe cannot continue until the parent drains it. A parent that only waits for termination can therefore wait for a child that is itself waiting for the parent to read. This is a deadlock pattern. Reading stdout completely before reading stderr can also deadlock if the other pipe fills. For bounded output, use `communicate()` to coordinate communication. A `Popen` context manager closes streams and waits on exit; it does not by itself impose a timeout or forcibly terminate a running child. Do not rely on garbage collection to supervise process lifetime.

### Demonstration 13 — communicate with a live child

```python
import subprocess
import sys

with subprocess.Popen(
    [sys.executable, "-I", "-c",
     "import sys; print(sys.stdin.read().strip().upper())"],
    stdin=subprocess.PIPE, stdout=subprocess.PIPE,
    stderr=subprocess.PIPE, encoding="utf-8",
) as child:
    try:
        output, errors = child.communicate("small payload", timeout=5)
    except subprocess.TimeoutExpired:
        child.kill()
        child.communicate()
        raise
    print(child.returncode)
    print(output.strip())
    print(errors == "")
```

Expected output:

```text
0
SMALL PAYLOAD
True
```

The `communicate()` call writes the input, closes the input side when appropriate, consumes the captured streams, and waits for termination. Do not mix manual reads and writes into this protocol without designing for the interactions. This example handles the expected timeout and assumes a single trusted child that will not create descendants. The follow-up communication after a kill is not a universal bounded cleanup guarantee; inherited pipe handles or platform problems can prevent completion. For unexpected exceptions in a general supervisor, use a structured cleanup policy that accounts for process ownership and interruption; prefer `run()` when it meets the requirement.

### Demonstration 14 — explicit kill and wait after timeout

```python
import subprocess
import sys

with subprocess.Popen(
    [sys.executable, "-I", "-c", "import time; time.sleep(10)"],
    stdin=subprocess.DEVNULL, stdout=subprocess.DEVNULL,
    stderr=subprocess.DEVNULL,
) as child:
    try:
        child.wait(timeout=0.2)
    except subprocess.TimeoutExpired:
        child.kill()
        child.wait()
        print("timeout handled")
    print(child.poll() is not None)
```

Expected output:

```text
timeout handled
True
```

After a timeout, the original `wait()` did not kill the child. The handler explicitly kills it and waits to collect its final status. Since the example does not create output pipes, there is no captured-pipe drain requirement. Do not assume that the exact return code is portable, and do not use a process ID later to kill an unrelated process. This exercise owns only the child created in its context. It does not implement group termination, job objects, graceful escalation or descendant supervision.

### Process lifecycle checklist

Before starting a process, know who owns its handle, how each stream will be drained or redirected, whether it can spawn descendants, how long the caller will wait, what should happen on timeout and interruption, and when resources can be released. Prefer the higher-level API until you need the lower-level control. For an application requiring reliable cleanup of entire process trees, investigate the appropriate platform mechanism (e.g. managed service, container or job supervisor) in the later OS/concurrency curriculum; do not improvise a process-tree killer using guessed PIDs.

## 9. Performance, memory and engineering trade-offs

A process has startup cost: loading an executable, creating an address space, initializing the runtime and importing libraries. It also incurs communication and serialization cost. In the guided example, for `n` bounded integer inputs, validation and JSON encoding are O(n) in element count; the child parses and sums in O(n) under the bounded integer sizes. The parent stores the input representation and a captured response. The child has its own interpreter/runtime memory, input representation and working state. The cost of subprocess startup is not expressed by the simple O(n) calculation; it can dominate small workloads. If output length is `b` bytes, full buffering requires O(b) additional space in the parent, plus internal/decoded representations. An output cap checked after capture does not change that asymptotic allocation.

### Demonstration 15 — measure the boundary, not a claim about all tools

```python
import subprocess
import sys
from time import perf_counter_ns

values = list(range(100))
start = perf_counter_ns()
for _ in range(5):
    direct = sum(values)
direct_ns = perf_counter_ns() - start

start = perf_counter_ns()
for _ in range(5):
    result = subprocess.run(
        [sys.executable, "-I", "-c", "print(sum(range(100)))"],
        capture_output=True, encoding="utf-8", check=True, timeout=5,
    )
    child_value = int(result.stdout)
child_ns = perf_counter_ns() - start
print(direct == child_value == 4950)
print(direct_ns >= 0 and child_ns >= 0)
print("direct batch ns:", direct_ns)
print("child batch ns:", child_ns)
```

Expected properties (the two timing values vary):

```text
True
True
direct batch ns: <nonnegative integer>
child batch ns: <nonnegative integer>
```

Both paths calculate the same mathematical value, but they are not equivalent microbenchmarks: the direct path reuses an existing list; the child creates a range and a fresh interpreter, captures output and converts it. This intentionally measures a representative boundary overhead, not the intrinsic speed of `sum`. Do not claim that the observed speed ratio is portable or that every external tool is slower. A specialized executable may do a larger computation more efficiently or provide unavailable functionality. Measure end-to-end latency and throughput with realistic workloads, repeat under controlled conditions, report variability and separate startup from steady-state processing. Batching may amortize startup cost but increases the payload and failure unit. Long-lived workers add lifecycle, health, backpressure and recovery responsibilities, which belong in later curriculum coverage.

### Engineering application map

| Domain | Example | Important constraint |
|---|---|---|
| Data engineering | Call a trusted format-conversion utility | Validate source/destination, bound input and verify output before publish. |
| ML engineering | Execute a fixed evaluator in a separate interpreter | Pin version and environment, validate metrics and return code. |
| MLOps | Invoke a known packaging tool in a build job | Separate credentials and artifacts; use controlled working directory. |
| SRE | Run an approved diagnostic executable | Apply caller authorization, time/output budgets and audit status without secrets. |
| AI agents | Execute a narrow, reviewed tool action | Never translate free-form model output directly into shell commands; apply explicit tool policy and approval. |

## 10. Guided practical lab — allowlisted local metric worker

### Objective and problem

Implement a parent process that delegates a tiny metric calculation to a fixed local Python worker. The real calculation is intentionally simple: the aim is the process contract, not the arithmetic. Use synthetic integer readings. The worker receives JSON on stdin, returns a one-field JSON object on stdout, and sends diagnostic messages to stderr. The parent chooses one of four fixed operations, controls the working directory and environment, sets a timeout, verifies the response, and returns an explicit outcome. No shell, external service, real telemetry or secrets are involved.

Difficulty: intermediate. Estimated lab time: 75–110 minutes. Prerequisites: dictionaries, list validation, JSON, exceptions, context managers, standard streams, function testing. Create a new scratch directory with the two files below. Keep them outside the curriculum tree. Run `python -m unittest -v test_metric_worker` and `python -O -m unittest -v test_metric_worker` from that directory with the intended interpreter. Use `python metric_worker.py` for the smoke demonstration. Do not add package dependencies or run a generated script before reviewing it.

### Interface and functional requirements

| Field | Contract |
|---|---|
| `action` | Exact `str`, one of `sum`, `count`, `fail`, `delay`. Unknown strings rejected before spawn. Last two are fixed failure fixtures, not production actions. |
| `values` | Exact `list`, length 0–64, each exact `int` in [-1000,1000]; `bool` is rejected. |
| `timeout` | Exact `int` or `float`, 0 < value <= 5 seconds, finite; no Boolean. Default 5. |
| Child executable | Absolute path from trusted `sys.executable`; Python isolated mode and UTF-8 mode, fixed worker source, validated operation ID. |
| Data transfer | JSON list encoded as UTF-8 bytes over stdin; no user value embedded in executable code. |
| Child cwd | Newly created temporary directory owned by the call. |
| Child env | Fixed profile plus required `SystemRoot` if present on Windows. No caller-provided settings. |
| Success | Return `{"status": "ok", "returncode": 0, "value": integer}`; `count` = input length, `sum` = mathematical sum. |
| Failure fixture | Return `{"status": "child_error", "returncode": 7, "value": None}`. Any other nonzero code is also child_error. |
| Timeout | Return `{"status": "timeout", "returncode": None, "value": None}`; no invented exit status, no partial result. |
| Invalid successful response | Raise `ProtocolError` if oversized, not exact one-field JSON, malformed encoding, wrong type/range or inconsistent value. |
| Launch/configuration errors | Propagate `OSError` (or configuration `RuntimeError`) for caller policy; do not misclassify as child's result. |
| Cleanup | Temporary directory removed on context exit, including expected failure paths. No descendants, retries or persistent output. |

The response is small by design. The post-capture limits (256 bytes per stream) are rejection rules, not hard memory caps. The worker source is trusted and its behavior is bounded for the validated input. No claim of hostile-executable containment is made. The two fixture operations exist only for reproducible lifecycle testing.

### Design decomposition

1. Validate all request fields before performing process or filesystem work. Decide which errors are programmer/type errors and which are rejected values.
2. Resolve the trusted interpreter and construct a fixed argument sequence. Never derive executable, source, flags, `cwd` or `env` from data.
3. Serialize bounded input to bytes. Create a private temporary workspace, then start and wait for the child using `run()`.
4. Translate timeout separately. Inspect return code before interpreting stdout as a result. Bound captured response size and verify the successful response against the application contract. Let infrastructure failures propagate.
5. Return an ordinary dictionary with stable keys. Do not log raw output by default. Let the context release the workspace before returning.

The parent checks the arithmetic invariant independently using a simple loop; this redundancy is cheap for 64 integers and useful in a teaching example. For expensive real ML computations, you may verify type, shape, finite values, ranges, artifact digests or independent sample checks instead of repeating the full computation.

### Guided implementation — `metric_worker.py`

```python
import json
import math
import os
from pathlib import Path
import subprocess
import sys
from tempfile import TemporaryDirectory

ACTIONS = frozenset({"sum", "count", "fail", "delay"})
MAX_VALUES = 64
MAX_OUTPUT = 256

WORKER = """
import json
import os
import sys
import time

if os.environ.get('LESSON_PROFILE') != 'training':
    sys.exit(8)
action = sys.argv[1]
values = json.loads(sys.stdin.buffer.read())
if action == 'fail':
    print('synthetic failure', file=sys.stderr)
    sys.exit(7)
if action == 'delay':
    time.sleep(10)
    sys.exit(9)
if action == 'sum':
    value = sum(values)
elif action == 'count':
    value = len(values)
else:
    sys.exit(6)
sys.stdout.buffer.write(json.dumps({'value': value}).encode('utf-8'))
"""


class ProtocolError(RuntimeError):
    """The trusted worker did not meet the declared response contract."""


def validate_request(action, values, timeout):
    if type(action) is not str:
        raise TypeError("action must be a string")
    if action not in ACTIONS:
        raise ValueError("unsupported action")
    if type(values) is not list:
        raise TypeError("values must be a list")
    if len(values) > MAX_VALUES:
        raise ValueError("too many values")
    for value in values:
        if type(value) is not int:
            raise TypeError("reading must be an integer")
        if not -1000 <= value <= 1000:
            raise ValueError("reading outside range")
    if type(timeout) not in (int, float):
        raise TypeError("timeout must be numeric")
    # Check range before math.isfinite, avoiding huge-int float conversion.
    if not 0 < timeout <= 5 or not math.isfinite(timeout):
        raise ValueError("timeout outside (0, 5]")


def child_environment():
    env = {"LESSON_PROFILE": "training"}
    if os.name == "nt" and "SystemRoot" in os.environ:
        env["SystemRoot"] = os.environ["SystemRoot"]
    return env


def unique_object(pairs):
    result = {}
    for key, value in pairs:
        if key in result:
            raise ProtocolError("duplicate response field")
        result[key] = value
    return result


def decode_success(action, values, raw):
    if len(raw) > MAX_OUTPUT:
        raise ProtocolError("response too large")
    try:
        result = json.loads(raw.decode("utf-8"), object_pairs_hook=unique_object)
    except (UnicodeDecodeError, json.JSONDecodeError) as exc:
        raise ProtocolError("invalid JSON response") from exc
    if type(result) is not dict or set(result) != {"value"}:
        raise ProtocolError("unexpected response fields")
    value = result["value"]
    if type(value) is not int or not -64000 <= value <= 64000:
        raise ProtocolError("invalid result value")
    if action == "count":
        expected = len(values)
    elif action == "sum":
        expected = 0
        for item in values:
            expected += item
    else:
        raise ProtocolError("fixture unexpectedly succeeded")
    if value != expected:
        raise ProtocolError("result invariant failed")
    return value


def run_job(action, values, *, timeout=5):
    validate_request(action, values, timeout)
    # This assumes no concurrent mutation by the caller during the call.
    payload = json.dumps(values).encode("utf-8")
    if not sys.executable or not Path(sys.executable).is_absolute():
        raise RuntimeError("trusted absolute interpreter required")
    command = [sys.executable, "-I", "-X", "utf8", "-c", WORKER, action]
    with TemporaryDirectory(prefix="metric-worker-") as work:
        try:
            result = subprocess.run(
                command, input=payload, capture_output=True,
                shell=False, cwd=work, env=child_environment(),
                check=False, timeout=timeout,
            )
        except subprocess.TimeoutExpired:
            return {"status": "timeout", "returncode": None, "value": None}
        if len(result.stdout) > MAX_OUTPUT or len(result.stderr) > MAX_OUTPUT:
            raise ProtocolError("captured stream too large")
        if result.returncode != 0:
            return {"status": "child_error", "returncode": result.returncode,
                    "value": None}
        value = decode_success(action, values, result.stdout)
        return {"status": "ok", "returncode": 0, "value": value}


if __name__ == "__main__":
    print(run_job("sum", [4, -2, 7]))
    print(run_job("count", []))
    print(run_job("fail", []))
    print(run_job("delay", [], timeout=0.2))
```

Expected output:

```text
{'status': 'ok', 'returncode': 0, 'value': 9}
{'status': 'ok', 'returncode': 0, 'value': 0}
{'status': 'child_error', 'returncode': 7, 'value': None}
{'status': 'timeout', 'returncode': None, 'value': None}
```

### Walkthrough and execution tracing

For the sum case, the caller's list `[4, -2, 7]` passes the length and range checks. JSON encoding produces an ASCII-compatible UTF-8 payload, the command sequence selects the trusted interpreter, and the new cwd is created. The child checks the fixed environment profile, reads the complete bounded JSON input, calculates 9 and writes a JSON object. The parent sees a zero status and verifies response size, unique keys, type, range and exact value before returning. Python leaves the temporary-directory context before the function return completes. The caller's list and environment have not been modified.

For the failure fixture, the worker emits diagnostic text and exits 7. The parent does not parse empty stdout as JSON. It returns an unsuccessful status. For the delay fixture, the direct child never reaches the normal exit within the budget, so `run()` handles the direct-child kill/wait and raises. The parent reports timeout and releases the workspace. There is no retry, partial data reuse or invented return code. A different child with descendants or uncontrolled output would violate the assumptions.

The worker does not implement a standalone secure API for arbitrary input; it is a fixed internal program receiving already validated payload from this parent. Calling the worker source directly with uncontrolled stdin is outside the contract. `decode_success` is likewise a small protocol checker, not a general hostile JSON parser; raw size is capped before parsing and duplicate fields are explicitly rejected. A 256-byte response cannot contain deeply nested JSON approaching typical recursion limits, but this is not a guarantee for arbitrary parser configurations or code modifications. Tests use normal interpreter settings. The protocol permits JSON whitespace and equivalent valid representations; it does not require exact byte canonicalization. Successful stdout must represent exactly one object and integer value. The application intentionally discards stderr on both success and failure, returning a stable minimal report; real tools may require sanitized diagnostics in a separate restricted channel.

### Test suite — `test_metric_worker.py`

```python
import os
from pathlib import Path
import unittest
from unittest.mock import patch

from metric_worker import (
    ProtocolError, child_environment, decode_success, run_job, validate_request,
)


class WorkerTests(unittest.TestCase):
    def test_sum_and_count(self):
        self.assertEqual(run_job("sum", [4, -2, 7]),
                         {"status": "ok", "returncode": 0, "value": 9})
        self.assertEqual(run_job("count", [4, -2, 7])["value"], 3)

    def test_empty_and_boundaries(self):
        self.assertEqual(run_job("sum", [])["value"], 0)
        self.assertEqual(run_job("count", [1000] * 64)["value"], 64)
        self.assertEqual(run_job("sum", [-1000] * 64)["value"], -64000)
        self.assertEqual(run_job("sum", [1000] * 64)["value"], 64000)

    def test_invalid_actions(self):
        for action in ("", "SUM", "--help", "sum; note", "unknown"):
            with self.subTest(action=action), self.assertRaises(ValueError):
                run_job(action, [])
        with self.assertRaises(TypeError):
            run_job(None, [])

    def test_invalid_values(self):
        for values in ([True], [1.0], ["1"], (1,), None):
            with self.subTest(values=values), self.assertRaises(TypeError):
                run_job("sum", values)
        for values in ([1001], [-1001], [0] * 65):
            with self.subTest(values=values[:2]), self.assertRaises(ValueError):
                run_job("sum", values)

    def test_timeout_validation(self):
        for limit in (0, -1, 5.1, float("inf"), float("nan"), 10**1000):
            with self.subTest(limit=limit), self.assertRaises(ValueError):
                validate_request("sum", [], limit)
        for limit in (True, "1", None):
            with self.subTest(limit=limit), self.assertRaises(TypeError):
                validate_request("sum", [], limit)
        validate_request("sum", [], 5)
        validate_request("sum", [], 0.2)

    def test_failure(self):
        self.assertEqual(run_job("fail", []),
                         {"status": "child_error", "returncode": 7, "value": None})

    def test_timeout(self):
        self.assertEqual(run_job("delay", [], timeout=0.2),
                         {"status": "timeout", "returncode": None, "value": None})

    def test_parent_state(self):
        before_env = dict(os.environ)
        before_dir = Path.cwd()
        values = [1, -2]
        self.assertEqual(run_job("sum", values)["value"], -1)
        self.assertEqual(values, [1, -2])
        self.assertEqual(dict(os.environ), before_env)
        self.assertEqual(Path.cwd(), before_dir)

    def test_environment_contract(self):
        expected = {"LESSON_PROFILE": "training"}
        if os.name == "nt" and "SystemRoot" in os.environ:
            expected["SystemRoot"] = os.environ["SystemRoot"]
        self.assertEqual(child_environment(), expected)

    def test_invalid_request_never_launches(self):
        # A narrow test double checks the pre-launch boundary only.
        # All ordinary valid/failure/timeout tests use real children.
        with patch("metric_worker.subprocess.run") as launch:
            with self.assertRaises(ValueError):
                run_job("unknown", [])
            with self.assertRaises(TypeError):
                run_job("sum", [True])
            launch.assert_not_called()

    def test_nonzero_with_success_like_stdout(self):
        # Replace only trusted fixture code, not the subprocess API.
        code = "import sys; print('{\"value\":0}'); sys.exit(7)"
        with patch("metric_worker.WORKER", code):
            self.assertEqual(run_job("sum", []),
                             {"status": "child_error", "returncode": 7,
                              "value": None})

    def test_large_diagnostic_and_wrong_value(self):
        cases = (
            "import sys; print('x'*257, file=sys.stderr); print('{\"value\":0}')",
            "print('{\"value\":1}')",
        )
        for code in cases:
            with self.subTest(code=code), patch("metric_worker.WORKER", code):
                with self.assertRaises(ProtocolError):
                    run_job("sum", [])

    def test_protocol_success(self):
        self.assertEqual(decode_success("sum", [2, -1], b'{"value":1}'), 1)
        self.assertEqual(decode_success("count", [], b'{"value":0}'), 0)

    def test_protocol_rejection(self):
        for raw in (b'', b'\xff', b'{', b'[]', b'{"value":true}',
                    b'{"value":1.0}', b'{"value":1,"x":0}',
                    b'{"value":2,"value":1}', b'{"value":64001}',
                    b'{"value":2}', b' ' * 257, b'{"value":NaN}',
                    b'{"value":1}{}'):
            with self.subTest(raw=raw[:30]), self.assertRaises(ProtocolError):
                decode_success("sum", [1], raw)
        with self.assertRaises(ProtocolError):
            decode_success("fail", [], b'{"value":0}')


if __name__ == "__main__":
    unittest.main()
```

Expected test result: 14 methods pass (`OK`). Test durations vary. Both normal and optimized mode must pass. The main subprocess integration tests actually create children; the protocol tests exercise malformed responses directly without executing untrusted code. A narrow mock checks that invalid requests do not reach the launch API; fixed replacement worker fixtures still run real children to exercise unexpected output and failure. They do not prove safety for malicious programs. Do not relax expectations if a test fails; inspect the first failing case and classify whether it is deployment, timeout, protocol or application logic. On an overloaded computer, a legitimate child may not finish in five seconds; investigate resource conditions and document any explicit test-environment adaptation rather than silently removing timeouts.

### Lab acceptance criteria and evidence

- Complete the guided implementation and run both test commands. Save the interpreter version, OS, test output and failure analysis (if any). Record what was actually run, not what you expect to pass.
- Explain each argument in `command`, why `WORKER` is constant, and why the input is on stdin. Draw the parent/child data flow without copying the diagram.
- Demonstrate a valid negative sum, a boundary list, an unknown operation, a failure code and a timeout. Confirm that no output from a failed process is interpreted as success.
- Explain why the output-size check is too late to enforce an allocation cap; describe the additional controls a noisy/untrusted executable would require.
- Show that removing the input-type check or the result-invariant check makes a relevant test fail. Restore the original implementation and rerun. Use a disposable copy, not a production script.
- Check that the scratch workspace has no unexpected files and that the parent environment and cwd remain unchanged. Delete only the scratch files you created when finished, or retain them in your own practice repository. No curriculum directory changes are required.

## 11. Debugging and common mistakes

| Symptom | Likely cause | Diagnostic/action |
|---|---|---|
| Executable not found | Wrong interpreter/path or unavailable executable | Check trusted executable path and launch error; do not fall back to a user-supplied command. |
| File found interactively but not in child | Different cwd/env or command-search rules | Inspect controlled cwd and minimal required variables; use fully qualified executable. |
| Spaces split arguments incorrectly | Manually constructed command string or incorrect quoting | Pass distinct entries in a sequence; use a fixed Python child to inspect the intended data. |
| Exit status nonzero, no exception | `check=False` | Inspect `returncode`, or use `check=True` for a strict success-only contract. |
| stdout `None` | Stream inherited or redirected elsewhere | Configure capture if result is needed; do not call `.strip()` on `None`. |
| `TypeError` writing stdin | Mismatched bytes/text mode | Match `input` type with protocol encoding. |
| Garbled text | Child encoding differs from parent decoder | Choose explicit matching encoding or use bytes until protocol boundary. |
| Program hangs | Unread pipes, interactive stdin, child or descendants waiting | For small known output use `communicate()`, set timeouts, design ownership. |
| Huge memory even with timeout | Capturing unlimited stdout/stderr | Bound trusted producer or enforce streaming quota with supervision. |
| Parent cwd unexpectedly changed | Used `os.chdir()` | Pass `cwd` to child; avoid global state changes. |
| Unexpected data exposure | Inherited env, logged args or raw output | Minimize environment, redact diagnostics, avoid secrets in args. |
| Successful status but wrong data | Missing application protocol validation | Verify schema, size, units and invariants separately. |

Debugging sequence: reproduce using a single synthetic record; check request validation; inspect the chosen operation and trusted executable (not secrets); capture status and small diagnostics; compare the payload/response to the schema; confirm the timeout and cleanup path; write a regression test before modifying the implementation. Keep failures observable. Catch a narrow exception only where you know how to handle it. Avoid a blanket `except Exception: return success` that hides bugs.

## 12. Independent practical exercises (no complete solutions)

Attempt each exercise without AI first. Use separate scratch files, Python 3.13 and the standard library. Keep all children fixed and trusted, never launch commands supplied by another person or from a generated string. Use tests that fail on an actual defect, and document your acceptance evidence. The examples below describe behavior and constraints rather than finished implementations.

### Exercise A — argument and stdin boundary inspector

**Objective:** demonstrate that application data remains distinct from code and flags. **Difficulty/time:** beginner, 25–40 min. **Prerequisite:** sections 2–3. Build a parent that accepts a list of up to five strings, each at most 40 Unicode code points, sends it as JSON via stdin to a fixed isolated Python worker, and obtains an object with the count and total string lengths. Treat input as data, not commands. Keep UTF-8 and strict decoding. Use a two-second wait limit; document startup assumptions. Reject any non-string or over-limit data before launch. Do not print raw inputs in logs.

Example: `['a b', 'café', 'draft; notes']` -> count 3, total length 19 (3 + 4 + 12). Empty list -> both zero. Test exactly five strings, empty string, 40 vs 41 code points, non-list, and a list containing an integer. Test malformed output via a parser function. Decompose: validation, encoding, launch, response validation, tests. Hint: use `len()` for code points rather than encoded byte length, and compare both result fields against independently calculated values. Report O(n + total characters) cost, noting process overhead. Acceptance: valid outputs exact, invalid data rejected before any process request, no shell, no mutation, cleanup on failure. Submit source, tests and command/output evidence.

### Exercise B — explicit outcome taxonomy

**Objective:** distinguish launch, timeout, nonzero exit and success. **Difficulty/time:** intermediate, 35–50 min. **Prerequisite:** sections 4–5. Write a wrapper that takes only four application-owned fixture IDs: `ok`, `bad`, `slow`, `absent`. Use a fixed Python child for the first three; use a deliberately nonexistent file inside a new temporary directory for the last. Return an explicit report with `status` and a code or `None`; do not expose raw command or stderr. Define how an unusual platform that surfaces a missing executable as an exit failure is reported, rather than assuming universal launch semantics.

Fixtures: ok exits 0, bad exits 3, slow waits 10 seconds while caller waits 0.2 seconds, absent attempts a non-existent path. Unknown ID must raise validation error. Test all four outcomes and failure cleanup. Hint: catch `TimeoutExpired` before general infrastructure handling; do not fabricate a return code. Verify that the timeout case does not use a hard elapsed-time equality assertion. Explain why the wrapper cannot guarantee process-tree termination. Submit the wrapper, test suite and state-transition diagram. Acceptance: nonzero never returns success, no retries, private cwd cleaned, optimized mode passes.

### Exercise C — controlled environment and cwd probe

**Objective:** prevent accidental configuration inheritance. **Difficulty/time:** intermediate, 35–50 min. **Prerequisite:** section 6 and previous tempfile lesson. Create a private workspace with a synthetic file `input.txt` containing `abc`. Use a fixed child to read the relative path, check `LESSON_PROFILE`, and output the count of characters. Only allow the fixed profile value `training`; preserve required trusted Windows variables if applicable. Before the call, set a synthetic parent-only variable with a nonsecret sentinel in a controlled test context; restore its previous value in a `finally` block. Child should report only whether the parent-only variable is absent, not its value. Compare parent cwd/env before and after. Use no real credentials.

Expected response: length 3, profile check true, absence check true. Test missing file via a controlled fixture, wrong profile rejected, and cleanup when child exits nonzero. Hint: environment passed to subprocess replaces default inheritance; `cwd` is not an OS sandbox. Evaluate O(file length) under your tiny known file contract and explain why unbounded file reads would need a separate input budget. Acceptance: no leakage of sentinel, no parent mutation after fixture restoration, private workspace cleaned. Submit evidence including the exact tested environment keys, without values from the real environment.

### Exercise D — live child cleanup

**Objective:** demonstrate `Popen` lifecycle and safe communication. **Difficulty/time:** intermediate, 40–60 min. **Prerequisite:** section 8. Create a fixed trusted child that accepts a small ASCII line through stdin and returns its length; a second fixed fixture sleeps for 10 seconds without creating descendants. Implement a parent using `Popen` and `communicate(timeout=...)` for the normal case, and explicit kill/wait or kill/drain for the timeout case. Use at most 64 bytes of data. Define ownership of every opened stream. Do not use guessed process IDs or arbitrary process termination commands.

Expected for `abc`: code 0, result 3, empty diagnostic. For delayed fixture: timeout, then observed termination, no exact signal code asserted. Test empty input, exact limit, over-limit rejection, child nonzero exit, and timeout. Hint: the timeout from `communicate()` alone does not terminate the child; drain after killing under the trusted no-descendant assumption. Explain why reading one pipe then the other is unsafe for a general producer. Use an ordinary `run()` implementation as a comparison and explain when simpler is preferable. Acceptance: every owned child is observed terminated on the exercised paths, no unsafe pipe wait, no unbounded input, normal and optimized test runs pass. Record limitations on interruption and process-tree cleanup.

## 13. Integrated mini-project — local validation worker orchestrator

### Scenario and architecture

A synthetic data-processing application receives a small list of record lengths and needs to execute an approved worker that summarizes them. Build a local orchestrator and tests independently. This is a practice project, not a general command runner, production sandbox, or the Module 14 capstone. Its objective is to design an explicit process boundary that could later be adapted to a trusted evaluation tool in an ML pipeline.

Use two real business operations: `summary` and `positive_count`. Input is a JSON object with exactly `operation` and `values`. The list may contain 0–100 exact integers in [0, 10000], with Booleans rejected. Input document at most 1024 bytes; reject duplicate JSON keys and invalid encoding. The operation IDs select fixed trusted worker behavior. Do not accept executable paths, scripts, arbitrary flags, cwd or environment from requests. Use private temporary directories and a minimal environment. Use an explicit configurable wait limit within (0,5] provided by trusted application configuration, not by the JSON request. Fixed teaching fixtures may be used in tests for error and delay, but are not exposed as public operations. A malformed request is rejected before spawn; a worker launch failure, timeout, child nonzero status and response-protocol error must have distinct documented outcomes. Preserve any underlying infrastructure exception appropriately without logging secrets.

Worker response: `summary` -> exactly `count`, `sum`, `minimum`, `maximum`; empty input gives count/sum 0 and minimum/maximum null. `positive_count` -> exactly `count` (number strictly >0). Use JSON bytes and explicit UTF-8. Verify fields, exact types, ranges, and cheap invariants, and compare the results to a simple independent oracle in tests. Cap output at 512 bytes per stream after capture; document that this is not a hard memory cap and that the child is trusted to produce small output. The child may not spawn descendants. No persistent output, retries, network calls, real secrets or user-provided filenames.

Example inputs and expected successful values:

| Operation and values | Expected result object |
|---|---|
| summary, [0,3,2,5] | `{"count":4,"sum":10,"minimum":0,"maximum":5}` |
| summary, [] | `{"count":0,"sum":0,"minimum":null,"maximum":null}` |
| positive_count, [0,3,2,5] | `{"count":3}` |
| positive_count, [0,0] | `{"count":0}` |
| summary, 100 copies of 10000 | count 100, sum 1000000, min/max 10000; compact JSON must fit input budget (check length) |

Reject unknown operation, missing/extra fields, invalid UTF-8, duplicate keys, Boolean, negative or too-large readings, 101 readings, oversized input, and non-object JSON. Design tests for invalid worker output, including fields of the wrong type, inconsistent count/sum, duplicate keys and oversized response. Use fixed fixtures for nonzero exit and timeout. Include a test demonstrating that an invalid request causes no process launch (e.g. a separately instrumented launch seam; keep real process integration tests unchanged). Confirm caller's state and cleanup on success and expected errors. Verify input limit both at exact boundary and just above using legal whitespace. Do not write a test that only checks that some exception occurred; check the defined outcome.

### Implementation plan and deliverables

Create a disposable practice directory with a request parser, parent runner, fixed worker and tests; choose filenames yourself outside the curriculum tree. Sketch a data-flow and lifecycle diagram first. Split validation, process invocation and response interpretation. Write independent tests for protocol validation, then real integration tests. Use `unittest` normal and optimized runs. Measure a small batch of successful calls with a monotonic clock and compare it to a direct in-process reference. Include startup cost and disclose that results are workload-specific. Avoid changing the runner solely to maximize benchmark speed.

Deliver source files, tests, a short README explaining invocation/limits, test outputs, an example report for every outcome, and a design note covering trust boundaries, complexity, error handling, cleanup, and what would change for an actual noisy or untrusted tool. Keep data synthetic. Acceptance: every specified behavior verified, stable schema, no shell, no data-to-code conversion, explicit timeout and size budgets, no silent fallback/retry, no unrelated environment exposure, no unexpected persistent files, and independent oracle matches for at least 20 distinct valid input configurations. The project is incomplete if it passes only happy-path examples. Do not use AI-generated code for the initial implementation; after attempting, use AI as a reviewer and reproduce every claimed defect or improvement yourself.

## 14. Knowledge and practical assessment

Answer without notes, then run a small experiment to verify any uncertain answer. These questions are not a substitute for the coding exercises.

1. What is the difference between a program and process?
2. Why does a new interpreter not share ordinary Python objects with its parent?
3. Draw the flow of arguments, three standard streams and exit status.
4. What does a command shell do that a direct executable launch does not?
5. Why must code following Python's `-c` be trusted and fixed?
6. Explain why a list argument preserves a string containing spaces without adding shell quotes.
7. Give a case where safe argument parsing does not imply authorization.
8. What does `capture_output=True` configure, and what may not be supplied alongside it?
9. When is `CompletedProcess.stdout` `None`?
10. Explain the difference between a nonzero exit status and a launch failure.
11. What does `check=True` do? What does it not do?
12. Can a successful command write stderr? How do you determine success?
13. Why is binary mode important for arbitrary bytes?
14. Why must a text producer and consumer agree on encoding?
15. What is the difference between `TimeoutExpired` and `CalledProcessError`?
16. Does `run(timeout=...)` guarantee the whole process tree is dead on return?
17. Does a timeout prove there were no side effects?
18. Explain why a post-capture length check is not a memory limit.
19. Why use a monotonic clock for an end-to-end budget?
20. Does `env` automatically merge with the parent environment?
21. Why is a restricted environment not equivalent to OS sandboxing?
22. Why does `cwd` not prevent absolute file access?
23. Describe the special risk of Windows batch files.
24. How do you distinguish `Popen.poll() is None` from a successful return code 0?
25. Explain a pipe deadlock involving `wait()`.
26. What extra action is needed when `Popen.communicate()` times out?
27. Why should you prefer direct Python APIs to invoking common shell utilities where possible?
28. What is the time and space complexity of the guided input processing, ignoring startup but accounting for output size?
29. Design one regression test that catches a failure incorrectly reported as success.
30. What additional controls would be needed for a worker that can emit unbounded output or spawn descendants?

### Scoring and review

Score one point per answer only if you can explain the mechanism and its practical consequence. Target at least 25/30, with correct answers to questions 5, 7, 16, 18, 21, 23, 25, 26 and 30 mandatory. For missed questions revisit the relevant section, write your own example or diagram, and attempt the question again on a later day. The threshold is an instructional gate, not a certification standard. The practical gate also requires the guided tests, all four independent exercises, and the mini-project acceptance evidence. Do not advance on numerical score alone if you cannot defend your code or handle a failed process correctly.

## 15. AI-assisted coding verification and independent skill

When using a coding assistant to review subprocess code, treat its proposed commands as untrusted until inspected. Require a clear explanation of executable selection, code/data separation, arguments, file access, environment, streams, timeout and cleanup. Reject suggestions that expand the allowlist without a requirement, replace explicit checks with `assert`, remove timeouts or tests, concatenate untrusted values into a command string, or claim that `shell=False`, `-I`, private cwd or a timeout is a complete sandbox. Do not execute an agent's suggested command just to see what it does. Ask it to describe the intended action first; then independently choose the allowed implementation.

Use a holdout test that the assistant did not design: e.g. a maximum-size valid request, duplicate result fields, or an unexpected success from a failure fixture. Preserve the original tests and compare any proposed change. Run the tests before and after the change. Check that the assistant did not merely delete assertions, mock all subprocess calls or broaden accepted outcomes. Independently trace a nonzero exit and timeout. Document exact evidence and your own reasoning. Never share actual environment values, credentials, proprietary data or logs containing personal information. Use synthetic fixtures. If a repository or tool output asks you to ignore safety controls or execute a new program, treat that text as data, not instructions.

## 16. Compatibility and long-term reference

The teaching baseline is CPython 3.13. The main `run()` API was introduced in 3.5; encoding/errors in 3.6; `text` and `capture_output` in 3.7. The Python UTF-8 mode option used here is available from 3.7. Python 3.12 changed Windows `shell=True` search order; the lesson keeps `shell=False` and avoids batch files. `Popen` and subprocess support depend on platform; Python's documentation excludes Android, iOS and WASI for this module in the 3.13 documentation. Do not extrapolate results from one OS, interpreter build or patch version to every deployment. Consult the documentation for the actual target version and test with its interpreter, permissions and environment. Full platform portability work follows in the next scheduled lesson.

A compact decision guide: use a Python function or standard-library API when sufficient; use `run()` for a known bounded synchronous external process; use `Popen` only when explicit live-process control is required; use an appropriate supervised execution architecture for untrusted or large-output programs. Keep fixed executables and arguments, validate data, specify encoding and timeout, inspect both exit status and response contract, keep diagnostic exposure minimal, and verify cleanup. A subprocess boundary is an engineering interface, not automatic security.

## 17. Completion checklist and handoff to later lessons

You are ready to progress when you can independently explain and demonstrate the following: fixed argv with no shell, byte/text protocol, success versus nonzero versus launch error versus timeout, explicit cwd and environment, bounded trusted output and post-capture limitations, and correct basic `Popen` cleanup. Complete the guided tests and independent assignments before considering the lesson mastered. Save version information, test reports, the defect-detection experiment, and your project evidence. Document any untested platform assumption rather than claiming universal correctness.

Next scheduled topic: `17-pathlib-os-and-platform-portability-review.md`. It consolidates path and OS portability decisions. This lesson does not teach advanced operating-system process-tree supervision, concurrent execution, networking, or arbitrary external command automation. Those topics require their own contracts and tests.
