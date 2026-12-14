# Shell and Subprocess Injection

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C05-Software Quality, Security and Production Engineering/`  
**Module:** `17-Secure-Python-Coding/`  
**Subcategory:** `SC02-Unsafe-Data-Files-Commands-and-Database-Access/`  
**Lesson:** 17.04 | Scheduled module file 06/18 | Category file 22/69  
**Instructional baseline:** Python 3.13 | Suggested study: 3–5 hours including independent practice.

## 1. Purpose, prerequisites and outcomes

Imagine a Python report service that offers two operations: count records or summarize their numeric values. Its developer decides to call a command-line utility. The service has permission to start programs, and those programs may inherit the service's access to files, credentials and other resources. If a request can choose the program or change the meaning of its arguments, the service has unintentionally delegated some of that authority to its caller. A correct count on ordinary input is not evidence that the interface is safe.

This lesson teaches how to design the interface so that a caller selects only a business operation, not a command. You will learn why a shell is an interpreter, how a child process receives arguments, where validation must occur, how to choose and constrain executable code, and how to verify rejection and cleanup. You will first remove the need for a process and then study a controlled process adapter for situations where one is genuinely required. The lesson is defensive secure programming, not offensive testing or a generic command execution service.

### 1.1 Entry readiness

| Prerequisite | Independent check | Revision route |
|---|---|---|
| Computer Fundamentals and Linux | Explain a process, PID, standard streams, CWD, environment and OS permissions. | Review process management and shell fundamentals. |
| M06 | Explain `raise`, `try/except` and cleanup in `with`. | Revisit exceptions and resource ownership. |
| M07 | Distinguish CLI arguments from stdin and exit status from stdout. | Revise argparse and standard streams. |
| M09 | Write a negative test with `pytest.raises` and a spy that verifies no call. | Revise exception contracts, test doubles and isolation. |
| M14.10 | Explain `subprocess.run`, a list of arguments and a return code. | Review subprocess fundamentals. |
| M17.01, .08, .10 | Trace untrusted input to a sink; state a threat, control, test and budget. | Review trust boundaries, threat modelling and resource limits. |
| M17.03 | Explain why a fixed identifier is preferable to an arbitrary path. | Review safe file selection and TOCTOU. |

If you cannot complete a check without assistance, revise that topic before the lab. Prior lesson delivery is not proof of mastery.

### 1.2 Outcomes

By the end, you should be able to distinguish shell injection from argument injection; explain process creation, streams and exit status; identify unsafe command construction in a review without running it; replace unnecessary commands with Python APIs; design an allowlisted executable/argument contract; control the working directory and child environment; reason about timeout, output and privilege limits; implement and test a small bounded trusted-child adapter; and explain what remains unverified. Follow the progression: theory → trace → guided implementation → tests → independent tasks → assessment → evidence.

## 2. Process and interpreter fundamentals

### 2.1 Vocabulary

| Term | Meaning |
|---|---|
| Executable | A program the operating system can start; selection may involve a path, loader or interpreter. |
| Process | A running instance of a program with resources and execution state. |
| Parent / child | The initiating process and the new process it starts. |
| Shell | A program that reads a command language, interprets its syntax and performs operations. |
| Argument vector (argv) | Ordered argument values delivered to a program under its platform's invocation conventions. |
| Option / operand | An argument selecting behavior versus one identifying data to process; the target defines these semantics. |
| Environment | Key/value strings supplied to a process, which may influence initialization and behavior. |
| CWD | Current working directory used for relative file resolution and potentially program discovery. |
| stdin / stdout / stderr | Conventional input, normal output and diagnostic streams. |
| Exit status | Result indicator returned to the parent on termination. |
| Sensitive sink | A call that can create a process, select an executable or interpret instructions. |
| Injection | Untrusted data influences interpretation in a way the application did not authorize. |
| Least privilege | Grant only the permissions necessary for the intended operation. |

A shell is itself a process. A terminal is a user interface for communicating with processes; it is not the same as a shell. `subprocess` is a Python interface for starting and interacting with processes. Starting a child does not inherently require a shell or a visible terminal.

### 2.2 Follow the data across layers

```text
Caller (untrusted)               Application (trusted code and policy)
  operation ID ─── boundary ──> validate type and domain
                                      │
                                 authorize if required
                                      │
                              fixed operation registry
                                      │
                             trusted process adapter
                                      │ OS boundary
                       executable + argv + cwd + env
                                      │
                               child program parser
                                      │
                           stdout / stderr / exit status
                                      │ boundary
                             validate result / report
```

On a typical POSIX system a program receives separate argument strings. On Windows the native process-creation interface uses a command-line string; Python converts a supplied sequence according to a documented convention. The target program may parse that string differently. At either layer the target has its own semantics. The child can subsequently open files, import code, interpret configuration or create further processes if its code and OS privileges permit. The parent is not automatically an authority boundary around every descendant.

Contrast three representations (these are explanatory values, not commands to execute):

| Representation | Meaning |
|---|---|
| `"summary"` | A domain identifier in a report API. |
| `["trusted-program", "summary"]` | Two conceptual argv entries; executable name and one argument. |
| `"trusted-program summary"` | Text; meaning depends on the consumer and its parser. |

An argument containing a space can remain one argument when delivered as a structured sequence. Adding shell-style quotes inside a list item often changes the actual data. A shell command string instead goes through shell tokenization and other interpretation steps. Do not use `str.split()` to turn arbitrary command text into an authorized command; it is not a security policy.

### 2.3 Process lifecycle

```text
VALIDATE → BUILD INVOCATION → START → EXCHANGE DATA → WAIT
    │                            │                    │
 reject (no child)           start failure         exited / timed out
    │                            │                    │
    └──────── public error ──────┴──── cleanup ←──────┘
                                              │
                                     validate result or reject
```

Starting a process allocates OS resources and incurs scheduling and initialization costs. A synchronous parent waits for the requested operation. Pipes move bytes between processes. A child writing to a full pipe may block until a reader consumes bytes. Waiting for exit before reading a busy pipe can deadlock. A library helper that reads while waiting helps with pipe coordination but may buffer all output in memory. Child exit does not certify correct business behavior. A process can return success while producing malformed output; a failed process can already have caused side effects.

## 3. Command injection and argument injection

### 3.1 The root cause: confusing data with instructions

OS command injection (CWE-78) concerns unintended command interpretation caused by externally influenced input. Argument injection (CWE-88) concerns unintended arguments or argument semantics. In practical code review, distinguish the interpreter that accepts a command language from the target program that parses its arguments. The categories can overlap, but treating them as separate review questions reveals different controls.

A risky design is described below as non-executable pseudocode. Do not implement or run it:

```text
receive caller's free-form text
append text to a command-language string
ask a shell to interpret that string
```

The defect is architectural: there is no fixed boundary between the developer's instructions and the caller's data. Shells have syntax for quoting, sequencing, pipelines, redirection, expansion and substitution. These features are useful in trusted automation; they are not business input semantics. Reviewers should recognize metacharacter categories such as quotes, `;`, `|`, `&`, `<`, `>`, `$` and newlines. Exact interpretation depends on shell, platform and quoting context. We will not construct or execute injection payloads. Tests use inert values or reject invalid identifiers before any child starts.

### 3.2 Why argument separation is necessary but insufficient

Suppose an application calls a fixed program without a shell. The target may interpret its argument as an option, filename, URL, expression, configuration reference or executable script. A value with a leading hyphen can have option semantics in some programs, even though it is a single perfectly separated argument. A `--` end-of-options marker is supported by some tools, not universally; it cannot repair unsafe file access or unsafe interpretation within an operand. Consult the specific program's documented interface and permit only the arguments required for the business capability.

A Python child with `-c` interprets its next value as Python code. Never put request text in that position, even with `shell=False`. Likewise a caller must not choose an interpreter, script, module, plugin, expression or arbitrary executable path. Avoid dynamically composed code in any interpreter. Our laboratory uses reviewed constant child programs only; no caller data enters code, executable, option positions, or working-directory selection.

### 3.3 Context-specific controls

| Proposed approach | Evaluation |
|---|---|
| Remove some punctuation | A denylist cannot express all valid operation semantics; do not repair rejected values into a different request. |
| Quote all text | Quoting rules are parser-specific; does not authorize an option, file or executable. |
| Use `shell=False` with a sequence | Removes the explicitly requested shell layer for normal native executables; still review target parsing and selection. |
| Allow only a program name | Too broad if callers can select arbitrary flags or operands. |
| Map a validated operation to complete fixed argv | Strong fit for a finite set of operations; code and deployment configuration must remain trusted. |
| Use a direct Python API | Prefer when feasible; eliminates external process interpretation, not all other security risks. |

A shell-specific quoting utility is not a general input sanitizer. POSIX shell quoting is not Windows quoting. Do not treat `shlex.split` or `shlex.quote` as authorization. If a trusted administrative shell script is genuinely necessary, review it separately and avoid routing untrusted text to its instruction language. This lesson does not require shell execution at all.

## 4. Design the security boundary before coding

### 4.1 Business contract and assumptions

Our synthetic local report tool processes a fixed tuple `(1, 2, 3)`. Its public input is one exact string: `summary` or `count`. Summary returns `total=6`; count returns `count=3`. Both operations are read-only. The lab assumes the local learner is authorized to use both; this is a deliberate simplification, not an authentication or authorization implementation. A real service must derive caller identity from a trusted authentication layer, check access per operation and resource, and deny by default before invocation.

Assets: integrity of the selected operation, confidentiality of parent environment, availability of parent resources, integrity of executable and child code, and reliable result interpretation. Trust assumptions: the parent source, runtime installation and private temporary-directory base are trusted; no hostile same-account modifications; no malicious native loader, compromised runtime or child; ordinary local POSIX process execution; no descendants, external files, network calls or persistent changes by the child. Input values are decoded ordinary Python objects, not adversarial Python objects executing their own methods.

| ID | Threat / failure | Control | Evidence and residual risk |
|---|---|---|---|
| T1 | Caller changes program or shell instructions | Exact action registry and fixed argument vector | Reject unknown values; spy no call. Parent code compromise remains outside scope. |
| T2 | Argument interpreted as an unexpected option or code | No caller strings inserted into argv; code constants only | Assert complete argv. A future registry entry needs review. |
| T3 | Wrong executable due to search or replacement | Absolute interpreter from trusted runtime; no PATH search | Inspect invocation. Absolute path does not prove provenance or prevent replacement. |
| T4 | Parent secrets or configuration reach child | Explicit replacement environment; no request env | Real child checks a synthetic sentinel; loader integrity still assumed. |
| T5 | Relative file / import resolution influenced by caller | Private temporary CWD and isolated Python startup | Spy observes empty CWD; cleanup observed; not a filesystem sandbox. |
| T6 | Hanging process or output overload | Timeout, trusted bounded child, stdin and stderr discarded | Actual finite delay test; no hard deadline or arbitrary-child output guarantee. |
| T7 | Failed or malformed result accepted | Nonzero status checked; exact expected response | Real failure and protocol tests; no rollback of arbitrary child effects. |
| T8 | Diagnostics leak data or retries amplify failure | Stable public errors, no raw child output, no retries | Error contract tests; tracing and external logs require separate review. |

Control hierarchy: remove unnecessary authority → constrain business interface → choose trusted executable and arguments → constrain launch context → bound and monitor execution → verify output and failure behavior → enforce deployment-level isolation if required. Input validation is one layer, not authorization or complete enforcement.

### 4.2 First choice: no subprocess

For this requirement Python already supplies `sum` and `len`. No process is needed. For ordinary file and directory work, use appropriate `pathlib` or standard-library APIs after the file-access checks taught in M17.03. For other operations use a library with a small typed interface instead of invoking a shell. External processes are justified when the necessary capability exists only as a vetted CLI or isolation/compatibility requirements demand a separate worker. A process boundary alone is not a sandbox.

The guided lab implements both a direct path and an external path. The external path is intentionally educational: process startup would be wasteful for counting three integers. The pure path is the preferred real design for this specific task.

### 4.3 Input contract and fail-closed behavior

| Input | Expected behavior |
|---|---|
| `summary` | Accept; fixed summary action. |
| `count` | Accept; fixed count action. |
| Empty, uppercase, padded, unknown string | Reject `unsupported_operation`. |
| More than 16 code points | Reject `unsupported_operation` before lookup. |
| `None`, integer, list, boolean, bytes | Reject `unsupported_operation` before membership. |
| Unknown option-like value or literal punctuation | Reject; no shell or process call. |

No stripping, coercion or case folding: the protocol is intentionally exact. `type(value) is str` is a deliberate narrow boundary contract, useful for ordinary decoded data. Checking type first avoids unhashable list membership and confusing exceptions. Do not rely on `assert` for validation: optimized Python can omit assertion statements. Return an explicit exception with a fixed code and no raw request text. Validation must happen before acquiring temporary resources or starting a process.

## 5. Process APIs, controls and failure semantics

### 5.1 Reading the interface

The standard-library `subprocess.run` is suitable when one trusted child can be executed synchronously and its output is known to be small. `Popen` is the lower-level interface for coordinating longer-lived processes and streams. Prefer the simpler API if it meets the contract. This table is a reference for the lab, not a recipe for an unrestricted runner.

| Parameter / result | Role and engineering consideration |
|---|---|
| `args` | Sequence describing executable and arguments. Keep executable and executable code fixed. |
| `shell=False` | Explicitly does not request shell interpretation; platform exceptions and target behavior still matter. |
| `cwd` | Child's initial directory; does not change the parent's CWD or confine the child there. |
| `env` | Explicit environment mapping replaces normal inheritance. It must contain whatever trusted values the target/platform requires. |
| `stdin=DEVNULL` | Child receives no interactive input from the parent terminal. |
| `stdout=PIPE` | Capture normal output; memory use depends on output volume. |
| `stderr=DEVNULL` | Discard child diagnostics for this narrow lab; a production adapter should design bounded, sanitized diagnostics. |
| `capture_output=True` | Convenience to capture both streams; incompatible with separately supplied stdout/stderr arguments. Not used in lab. |
| `text=True`, `encoding`, `errors` | Text decoding options; choose an explicit protocol or use bytes to avoid implicit locale assumptions. |
| `close_fds=True` | Limit inheritance of other descriptors/handles; not a restriction on new files the child can open. |
| `timeout` | Seconds passed to the waiting/communication logic; not an absolute end-to-end deadline. |
| `check=True` | Raise `CalledProcessError` for nonzero child status. |
| `CompletedProcess` | Contains arguments, return code and captured streams where requested. |

`run` waits for completion; a startup error can occur before a return code exists. On POSIX, a negative return code indicates termination by the corresponding signal. Do not treat every positive nonzero code as a particular cause without the target's documented contract. A normal zero status means that program reported success, not that it did the authorized thing.

### 5.2 Executable and environment selection

An unqualified program name can be resolved differently depending on platform, environment and working directory. Even a familiar name does not establish identity. `sys.executable` gives the current interpreter's path where available. In this lab it is trusted installation data, checked to be an absolute existing file. We preserve its path rather than resolving away a virtual-environment launcher; this is a deployment trust assumption, not file integrity verification. Do not accept executable paths from callers or download a tool during a request. A reviewed deployment should protect tool installation, dependencies and configuration from modification and record versions and provenance.

Inheriting the entire parent environment may pass credentials and unexpected configuration to a child. A minimal environment avoids incidental inheritance. It does not prevent a child with sufficient OS permissions from reading other accessible resources. Our POSIX-specific lab passes an empty mapping, sufficient for the trusted local interpreter used here. This controls what the parent supplies at launch; the runtime may initialize its own environment entries (for example locale-related settings), so do not assume the child’s final environment is literally empty. A different native tool might require carefully selected locale, runtime or application variables. On Windows an explicit environment may need a valid `SystemRoot` and other platform-specific settings. Do not blindly apply the POSIX example to Windows or copy all variables as a fallback. Test the actual supported platform and tool.

Python's `-I` uses isolated startup settings (ignores `PYTHON*` environment variables and avoids user-site and unsafe initial import paths). `-S` suppresses automatic `site` initialization. They reduce startup dependencies for this tiny child. Neither flag removes all native loader behavior, disables network or filesystem access, or isolates OS credentials. The interpreter is still executing Python code with the child's authority. Keep all code constants reviewed and never interpolate input into them.

### 5.3 CWD and least privilege

A child starting in a caller-selected directory may encounter unintended relative paths, configuration, imports and other resources. Use an application-owned directory with an appropriate ownership policy. The lab creates a fresh private temporary directory for each accepted operation and removes it when the synchronous invocation finishes. Temporary directory creation and cleanup can fail; handle ordinary I/O errors. If the OS stops the parent abruptly, cleanup is not guaranteed. Do not make the process run as administrator/root for convenience. Real production systems may need dedicated service accounts, restricted filesystem permissions, network egress policy, container or OS isolation, resource quotas and separation of credentials. Those are independent controls and require testing in the deployment environment.

### 5.4 Timeouts, pipe capacity and process cleanup

When `run` times out, its documented behavior includes killing and waiting for the direct child before raising `TimeoutExpired`. Initial process creation may itself take time that is not interruptible by the timeout. OS scheduling, setup, termination and cleanup can add latency. A timeout is not a CPU or memory limit. It is not a guarantee that descendants stop, that files roll back, or that a complete request takes no more than the specified seconds. Our fixed child creates no descendants; the real timeout test starts a single process executing a finite sleep and observes the mapped exception. It does not inspect the OS process table or prove tree-wide termination.

With `Popen`, the application owns more lifecycle decisions: drain streams safely, terminate/kill as appropriate on failure, wait for the child, close descriptors, and establish an OS-specific process-tree strategy when descendants are allowed. Merely calling `wait` while a child writes a full pipe can block. Merely timing out `communicate` does not automatically kill a child in that lower-level API. A robust untrusted worker requires independently bounded I/O and OS-level containment; do not improvise a generic sandbox from this lesson.

Captured stdout consumes memory proportional to the bytes returned. The lab's normal output is bounded by construction (fixed code prints exactly eight bytes for each allowed action on POSIX), not by `PIPE` or by the later protocol check. A check after capture cannot prevent earlier allocation. For a child with unknown output size, do not use unrestricted capture: design streaming with concurrent draining of relevant streams, a total byte budget, deadlines and cleanup on violation, or use controlled storage with enforced quotas. Writing everything to disk simply moves an exhaustion risk. Discarding stderr avoids capturing it, but does not cap the child's CPU or rate of attempted writes. M17.10 owns resource-budget design; M19/M20 cover concurrency and deterministic testing in more depth.

Worked calculation: `total=6\n` and `count=3\n` are each eight ASCII bytes (five letters, `=`, digit, newline). Ten simultaneous normal child responses would contain 80 captured payload bytes, ignoring all object, pipe and process overhead. Ten children with a hypothetical 2 MiB response each would instead yield 20 MiB of payload alone. This is a planning calculation, not a measured RSS or maximum concurrency guarantee. A 2-second wait timeout is independent of both quantities. Use bounded admission and capacity measurements in production.

### 5.5 Platform differences

| Concern | POSIX | Windows |
|---|---|---|
| Process arguments | Native program receives argv under POSIX conventions. | Python converts a sequence to a command line; target parsing can differ. |
| Shell | Shell mode usually invokes a shell such as `/bin/sh`. | Shell semantics and search conventions differ; batch files may involve system shell processing even without explicit shell mode. |
| Executable lookup | CWD and environment can affect relative/search behavior. | Native process creation uses different lookup rules; a full path avoids many ambiguities. |
| Exit behavior | Negative return codes can represent signals. | Do not apply the POSIX signal convention blindly. |
| Environment / cleanup | POSIX environment and permission semantics apply. | Required environment values, handle inheritance and deletion semantics differ. |

Use an approved native executable, not a `.bat`/`.cmd` wrapper for untrusted data. The lab explicitly rejects non-POSIX hosts rather than implying it was validated everywhere. WSL or a trusted Linux learning environment is a possible study route for Windows users. Python's mobile and WebAssembly platforms may lack subprocess support. The relevant interpreter and OS must be part of the supported-environment contract.

## 6. Guided practical lab — allowlisted report operation adapter

### 6.1 Overview and setup

Difficulty: intermediate; prerequisite checks in §1.1. Goal: prove separation of data and process instructions, meaningful rejection, controlled launch context, direct child failure handling, and output validation. Use Python 3.13 and pytest in an existing reviewed isolated environment. Runtime is standard library only. Do not use sudo, external commands selected by user input, external services, real credentials, or files outside the disposable exercise workspace. The child programs are fixed synthetic calculations; the few fault tests use only a short finite sleep, an intentional nonzero exit or small literal output. No shell-based examples are executed.

Create a fresh temporary learning directory under your own private workspace, not an additional folder in the curriculum tree. Create these two files from the following blocks. Use a trusted interpreter. Verify `python --version`, `python -m pip --version`, `python -m pytest --version`. If pytest is not installed, follow M08 to install a reviewed pinned version from your approved source in the virtual environment; never install packages suggested by a request or test fixture. Reference runtime: CPython 3.13; lab test dependency: pytest 9.0.2. No paid services needed. Close the environment and remove only the disposable workspace after saving sanitized evidence.

```text
<temporary learning directory>/
  report_commands.py
  test_report_commands.py
```

Functional contract: `direct_report(operation)` and `external_report(operation)` return the same exact string for the two allowed operations. Other input raises `ReportRejected` with a stable code. External execution takes no caller-selected executable, code, directory or environment. On POSIX, the adapter must use an absolute trusted interpreter, fixed argv, no shell, explicit environment, private CWD, closed inherited descriptors, no input, bounded known child output and timeout. Failure must not produce success or raw diagnostic contents. No retry. Temporary directories must be cleaned on exercised success and ordinary failure paths. Exact public error codes: `unsupported_operation`, `unsupported_platform`, `runtime_unavailable`, `child_timeout`, `child_failed`, `local_io_failure`, `invalid_result`.

### 6.2 Implementation — save as `report_commands.py`

```python
import os
from pathlib import Path
import subprocess
import sys
from tempfile import TemporaryDirectory
from types import MappingProxyType


class ReportRejected(ValueError):
    def __init__(self, code: str) -> None:
        self.code = code
        super().__init__(code)


# Reviewed internal constants; no caller-provided text is executable.
_ACTIONS = MappingProxyType({
    "summary": ("print('total=' + str(sum((1, 2, 3))))", b"total=6\n"),
    "count": ("print('count=' + str(len((1, 2, 3))))", b"count=3\n"),
})
_TIMEOUT_SECONDS = 2.0


def _select(operation: object) -> str:
    if type(operation) is not str or len(operation) > 16:
        raise ReportRejected("unsupported_operation")
    if operation not in _ACTIONS:
        raise ReportRejected("unsupported_operation")
    return operation


def direct_report(operation: object) -> str:
    action = _select(operation)
    values = (1, 2, 3)
    if action == "summary":
        return f"total={sum(values)}"
    return f"count={len(values)}"


def _trusted_interpreter() -> str:
    if os.name != "posix":
        raise ReportRejected("unsupported_platform")
    raw = sys.executable
    if not raw:
        raise ReportRejected("runtime_unavailable")
    executable = Path(raw)
    try:
        if not executable.is_absolute() or not executable.is_file():
            raise ReportRejected("runtime_unavailable")
    except OSError:
        raise ReportRejected("runtime_unavailable") from None
    return str(executable)


def external_report(operation: object) -> str:
    action = _select(operation)  # reject before creating any child or workspace
    executable = _trusted_interpreter()
    code, expected = _ACTIONS[action]
    argv = [executable, "-I", "-S", "-c", code]
    try:
        with TemporaryDirectory(prefix="report-child-") as workspace:
            result = subprocess.run(
                argv,
                shell=False,
                cwd=workspace,
                env={},
                stdin=subprocess.DEVNULL,
                stdout=subprocess.PIPE,
                stderr=subprocess.DEVNULL,
                close_fds=True,
                timeout=_TIMEOUT_SECONDS,
                check=True,
            )
    except subprocess.TimeoutExpired:
        raise ReportRejected("child_timeout") from None
    except subprocess.CalledProcessError:
        raise ReportRejected("child_failed") from None
    except OSError:
        raise ReportRejected("local_io_failure") from None
    # Exact protocol check AFTER capture; not an output allocation limit.
    if result.stdout != expected:
        raise ReportRejected("invalid_result")
    return expected.decode("ascii").removesuffix("\n")


if __name__ == "__main__":
    for operation in ("summary", "count"):
        print(direct_report(operation))
        print(external_report(operation))
    try:
        external_report("unknown")
    except ReportRejected as exc:
        print(exc.code)
```

### 6.3 Walk through execution before running

1. `_select` sees a regular string of at most 16 code points. It compares the value against the immutable registry. For `count` the lookup succeeds; no code evaluation is involved. For a list, short-circuiting prevents `len` from being needed; explicit rejection precedes dictionary membership.
2. `_trusted_interpreter` validates the environment support and interpreter pathname. `Path.is_file()` is a metadata check, not an integrity proof. As in M17.03, checking and later using a path is not race-proof; the trusted installation assumption is essential.
3. The registry returns two values: the constant Python instruction and independently specified expected bytes. `MappingProxyType` prevents ordinary modification through the mapping interface; it is not a security boundary against Python code running in the parent.
4. `argv` has five entries. Only trusted runtime path and developer-owned constants appear. Even the original valid action string is not passed to the child as an argument. This is complete mapping rather than arbitrary option validation.
5. The `with` block owns the working directory. `run` starts the child in it, replaces the environment, discards stdin and stderr, collects stdout bytes and waits. The child computes `len((1, 2, 3))` and prints the fixed representation. It never reads a request or external dataset.
6. On normal return, the context manager cleans the temporary directory. The parent then checks actual bytes against expected bytes. Because only an exact match is returned, decoding the known ASCII protocol is safe within this contract. A failure is not silently converted into a legitimate count.
7. The exception handlers convert operational errors to stable codes. `from None` suppresses automatic display of chained exception context, but does not erase all exception internals. A real API must serialize only the public code, not traceback objects, exception internals, argv or arbitrary logs. Cleanup failure can supersede a child failure; this simplified lab reports local I/O failure and requires operational investigation. No retries are attempted.

Expected output of `python report_commands.py` (prediction, not a learner execution record):

```text
total=6
total=6
count=3
count=3
unsupported_operation
```

The module is importable without starting a child because the demonstration is under the main guard. Run `python -O report_commands.py` to observe that explicit validation is still used. Do not run a purposely unsafe shell implementation to demonstrate a defect.

### 6.4 Contract and acceptance test plan

| ID | Requirement | Test oracle |
|---|---|---|
| R1 | Both allowed actions have correct semantics | Compare pure and real child outputs to hand-calculated strings. |
| R2 | Invalid operations cannot start a process or create a workspace | Fail-on-call spy for both resources; assert exact rejection. |
| R3 | Complete invocation is controlled | Spy captures exact argv, kwargs, absolute CWD, empty directory and post-call cleanup. |
| R4 | Real child does not receive a parent sentinel | Fixed internal test child checks a synthetic variable; no real secret. |
| R5 | Start failure, nonzero exit and timeout reject safely | Simulated start failure, real fixed exit and real bounded delay; stable codes. |
| R6 | Child success is not accepted on wrong protocol | Real fixed wrong outputs; zero is insufficient. |
| R7 | Cleanup on success and operational failures | Spy wraps actual `run` and checks recorded workspace is gone. |
| R8 | Unsupported runtime fails before child creation | Simulated unavailable interpreter; platform guard tested at the resolver only. |

Test types: pure unit tests check `_select` through public functions and direct result. Interaction tests verify the protected process boundary without launching a child for invalid inputs. Integration tests run actual trusted local children and temporary directories. The demo is a local smoke test, not a full deployed-service end-to-end test. The oracles are explicit values, not computed by repeating implementation logic. For the test-only fault scenarios, replace the private action registry with a small constant mapping using `monkeypatch`; this is not a public feature, and does not use untrusted data.

### 6.5 Automated tests — save as `test_report_commands.py`

```python
from pathlib import Path
import subprocess
import sys
from types import MappingProxyType

import pytest
import report_commands as app


@pytest.mark.parametrize("operation,expected", [
    ("summary", "total=6"), ("count", "count=3"),
])
def test_direct(operation, expected):
    assert app.direct_report(operation) == expected


@pytest.mark.parametrize("operation,expected", [
    ("summary", "total=6"), ("count", "count=3"),
])
def test_real_report(operation, expected):
    assert app.external_report(operation) == expected


def fail_on_call(*args, **kwargs):
    pytest.fail("protected operation was invoked")


def rejected(call, operation, code):
    with pytest.raises(app.ReportRejected) as error:
        call(operation)
    assert type(error.value) is app.ReportRejected
    assert error.value.code == code
    assert str(error.value) == code


@pytest.mark.parametrize("value", [
    None, True, 1, 1.0, b"count", [], {}, "", "Count", " count",
    "count ", "unknown", "--help", "name with space", ";", "|", "&",
    "\n", "\x00", "a" * 16, "a" * 17,
])
def test_rejected_never_acquires_resources(monkeypatch, value):
    monkeypatch.setattr(app.subprocess, "run", fail_on_call)
    monkeypatch.setattr(app, "TemporaryDirectory", fail_on_call)
    rejected(app.external_report, value, "unsupported_operation")
    rejected(app.direct_report, value, "unsupported_operation")


@pytest.mark.parametrize("action,code,response", [
    ("summary", "print('total=' + str(sum((1, 2, 3))))", b"total=6\n"),
    ("count", "print('count=' + str(len((1, 2, 3))))", b"count=3\n"),
])
def test_exact_invocation(monkeypatch, action, code, response):
    recorded = []

    def spy(argv, **kwargs):
        assert argv == [str(Path(sys.executable)), "-I", "-S", "-c", code]
        assert Path(argv[0]).is_absolute()
        workspace = Path(kwargs["cwd"])
        assert workspace.is_absolute() and workspace.is_dir()
        assert list(workspace.iterdir()) == []
        assert kwargs == {
            "shell": False, "cwd": str(workspace), "env": {},
            "stdin": subprocess.DEVNULL, "stdout": subprocess.PIPE,
            "stderr": subprocess.DEVNULL, "close_fds": True,
            "timeout": 2.0, "check": True,
        }
        recorded.append(workspace)
        return subprocess.CompletedProcess(argv, 0, stdout=response)

    monkeypatch.setattr(app.subprocess, "run", spy)
    assert app.external_report(action) == response.decode().rstrip("\n")
    assert len(recorded) == 1
    assert not recorded[0].exists()


def use_test_child(monkeypatch, code, expected=b"count=3\n"):
    # Only test-authored constants are allowed here; never use request input.
    monkeypatch.setattr(app, "_ACTIONS", MappingProxyType({
        "count": (code, expected),
    }))


def record_real_workspace(monkeypatch):
    real_run = subprocess.run
    recorded = []

    def spy(argv, **kwargs):
        recorded.append(Path(kwargs["cwd"]))
        return real_run(argv, **kwargs)

    monkeypatch.setattr(app.subprocess, "run", spy)
    return recorded


def test_real_environment_is_replaced(monkeypatch):
    monkeypatch.setenv("REPORT_LAB_SENTINEL", "synthetic-not-a-secret")
    use_test_child(monkeypatch, (
        "import os; print('count=3' if 'REPORT_LAB_SENTINEL' "
        "not in os.environ else 'unexpected')"
    ))
    assert app.external_report("count") == "count=3"


def test_real_nonzero_exit(monkeypatch):
    use_test_child(monkeypatch, "raise SystemExit(7)")
    recorded = record_real_workspace(monkeypatch)
    rejected(app.external_report, "count", "child_failed")
    assert len(recorded) == 1 and not recorded[0].exists()


def test_real_timeout(monkeypatch):
    # A finite harmless delay, not an unbounded workload.
    use_test_child(monkeypatch, "import time; time.sleep(1)")
    monkeypatch.setattr(app, "_TIMEOUT_SECONDS", 0.2)
    recorded = record_real_workspace(monkeypatch)
    rejected(app.external_report, "count", "child_timeout")
    assert len(recorded) == 1 and not recorded[0].exists()


@pytest.mark.parametrize("code", [
    "print('count=4')", "print('count=3', end='')",
    "print('count=3'); print('extra')", "pass",
])
def test_real_wrong_protocol(monkeypatch, code):
    use_test_child(monkeypatch, code)
    recorded = record_real_workspace(monkeypatch)
    rejected(app.external_report, "count", "invalid_result")
    assert len(recorded) == 1 and not recorded[0].exists()


@pytest.mark.parametrize("exc", [FileNotFoundError, PermissionError])
def test_start_failure_cleanup(monkeypatch, exc):
    recorded = []

    def fail(argv, **kwargs):
        recorded.append(Path(kwargs["cwd"]))
        raise exc("synthetic diagnostic")

    monkeypatch.setattr(app.subprocess, "run", fail)
    rejected(app.external_report, "count", "local_io_failure")
    assert len(recorded) == 1 and not recorded[0].exists()


def test_real_success_cleanup(monkeypatch):
    recorded = record_real_workspace(monkeypatch)
    assert app.external_report("count") == "count=3"
    assert len(recorded) == 1 and not recorded[0].exists()


@pytest.mark.parametrize("value", ["", "relative-python"])
def test_bad_runtime_before_process(monkeypatch, value):
    monkeypatch.setattr(app.sys, "executable", value)
    monkeypatch.setattr(app.subprocess, "run", fail_on_call)
    monkeypatch.setattr(app, "TemporaryDirectory", fail_on_call)
    rejected(app.external_report, "count", "runtime_unavailable")


def test_unsupported_platform(monkeypatch):
    # Patch only the module's os reference, not os.name globally.
    from types import SimpleNamespace
    monkeypatch.setattr(app, "os", SimpleNamespace(name="nt"))
    monkeypatch.setattr(app.subprocess, "run", fail_on_call)
    monkeypatch.setattr(app, "TemporaryDirectory", fail_on_call)
    rejected(app.external_report, "count", "unsupported_platform")
```

### 6.6 Run, inspect and explain

From the disposable directory, run these trusted commands one at a time:

```text
python report_commands.py
python -O report_commands.py
python -m pytest --collect-only -q
python -m pytest -q
python -m pytest -q -k rejected_never_acquires_resources
python -m pytest -q -k 'timeout or nonzero or start_failure'
```

Expected: 40 collected and passing tests on a suitable POSIX CPython environment. Check the actual collection rather than assuming it. A very busy machine can affect the real timeout test; the chosen finite sleep and timeout check exception behavior, not an exact stopwatch duration. The tests assert that the temporary directory no longer exists; they do not measure kernel-level process state or filesystem security. The spy calls the real `run` for selected integration tests. The pure interaction test intentionally does not launch a child, so it cannot replace real process evidence. The monkeypatch fixture restores each change after that test. Do not run these process-global patches concurrently within the same process.

For reproduction, record the runtime, platform, command, exit status and collection count. Distinguish failing setup, wrong exception, unexpected result, no tests collected and actual test failure. Do not suppress failing tests or widen the exception expectation. Do not print the parent environment or a raw process exception. A traceback may include argv, captured bytes and paths; inspect only sanitized synthetic material in this lab. Save test logs without secrets. If a failure occurs, isolate one failing node, state the violated requirement, predict which branch should have executed, change the smallest justified part and rerun the full suite.

### 6.7 Controlled regression (safe negative control)

In a disposable copy of the source only, temporarily change the exact protocol comparison from `if result.stdout != expected:` to `if result.stdout == expected:`. This is a restrictive/incorrect result-checking mutation, not a command injection exercise. Run `python -m pytest -q -k real_report`. Expect two failures because valid output is now rejected. Restore the original source immediately; rerun the full suite. Keep the test file unchanged and compare its SHA-256 before and after if using the evidence record. The test oracle must remain the specified `total=6` and `count=3`. A failed test for the wrong reason (such as import failure) is not useful evidence. This demonstrates selected test effectiveness, not a full mutation-testing score. M20 owns automated mutation analysis.

### 6.8 Troubleshooting matrix

| Symptom | Investigation | Correction and verification |
|---|---|---|
| `unsupported_operation` for a legitimate request | Check exact spelling, type and length; inspect protocol, not secrets. | Correct caller contract or review a deliberate interface change; retain invalid tests. |
| `runtime_unavailable` | Check interpreter path and trusted installation, not arbitrary PATH fallback. | Use the approved interpreter; rerun resolver and integration tests. |
| `unsupported_platform` | Check supported OS. | Use POSIX lab environment or design and validate a separate platform adapter. |
| `child_failed` | Confirm fixed child code and documented exit behavior in synthetic context. | Correct code; run targeted and normal tests. Never ignore nonzero status. |
| `child_timeout` | Check actual workload, startup and environment load. | Diagnose rather than repeatedly extending timeout or retrying. |
| `invalid_result` | Compare bytes to independently defined protocol, including newline. | Correct producer or deliberately version protocol; keep negative tests. |
| `local_io_failure` | Determine whether temporary directory, spawn or cleanup failed. | Fix trusted configuration/permissions; inspect and safely clean only owned workspace. |
| Hanging custom `Popen` code | Check whether a pipe is full and whether waiting precedes draining. | Use reviewed bounded I/O and lifecycle logic; do not increase buffers blindly. |

## 7. Engineering analysis and transfer

### 7.1 Complexity, contracts and limits

With a fixed action set, dictionary membership is expected constant-time with respect to number of entries, subject to hashing and implementation assumptions. Hashing a newly encountered string costs work proportional to its length; our allowed check bounds that length to 16 code points before lookup. The upstream request parser and already allocated Python object are outside this check. The pure count of a Python tuple uses its stored length; the sum traverses the tuple. Generalizing to N numeric values, sum takes O(N) arithmetic operations under a fixed-cost number model, with additional cost for arbitrary-precision integers. For this lab N=3. Process execution adds startup overhead, OS resources and captured output allocation. No performance benchmark has been claimed. Measure before deciding that a process boundary is worth its cost.

Preconditions: caller is authorized by the lab assumption, normal request objects, trusted runtime, private temporary base. Postconditions: on allowed success, exact specified output; on rejection, no launch for invalid operation; on handled runtime failure, no success value. Invariant: public input never becomes executable code, executable name, argv options, environment or CWD. The child code and test harness are trusted. A compromised parent can change registry bindings, executable, imports or process functions. Do not mistake an underscore-prefixed helper or mapping proxy for OS security.

### 7.2 Design trade-offs

| Decision | Benefit | Cost / remaining risk |
|---|---|---|
| Direct library | Smaller attack surface and startup cost | Library may have its own parser or security issues. |
| Fixed operation registry | Auditable finite capability surface | New functionality requires reviewed code and tests. |
| Minimal child environment | Reduces credential inheritance | Tool compatibility requires deliberate environment contract. |
| Private CWD | Reduces ambient file discovery | Disk setup overhead; no containment guarantee. |
| Exact result protocol | Simple independent oracle | Real variable results need bounded schema validation. |
| Discard stderr | Avoids unbounded diagnostic buffering in lab | Loses useful detail; production needs safe bounded diagnostic plan. |
| Wait timeout | Limits ordinary waiting | No universal hard deadline, process-tree or resource guarantee. |
| Least privilege | Limits possible impact of a defect | Needs deployment policy and access testing outside this lab. |

### 7.3 Review a proposed process integration

Before approval, answer: Is the subprocess necessary? Who owns executable and script selection? What inputs reach which argument positions? Does the target interpret expressions, files, configuration or plugins? Can the caller choose CWD, environment, inherited handles or redirection? Is authorization checked before side effects? What is the expected output bound, failure contract, process lifetime and cancellation policy? Are executable dependencies reviewed? Are credentials segregated? Does the child create descendants or persistent state? What controls are provided by the OS? What real and simulated tests distinguish intended rejection from failure after unsafe execution?

For a production worker, process-tree cancellation, concurrent admission, hard resource limits, credential isolation and recovery require a separate design. If a child can mutate state, a timeout does not tell you whether its mutation occurred. Do not retry without a safe idempotency/reconciliation contract (M18). Validate child results as data from another boundary, including bounded lengths and schema (M17.02/10). Scanner findings can help locate process calls but cannot decide whether a business action is authorized; M17.07 covers scanning.

### 7.4 Industry scenarios

| Discipline | Example and transfer |
|---|---|
| Software / backend | Report conversion via a vetted tool: accept a report ID, enforce per-resource access, map fixed invocation, validate response. |
| Data engineering | A pipeline invokes a trusted format converter: approved input artifact and fixed conversion profile, bounded output and temporary resources. |
| DevOps / SRE | A maintenance job performs approved health operations: narrow capabilities, least privilege, sanitized diagnostics, explicit exit status and deadlines. |
| ML / MLOps | A training launcher selects a reviewed job profile rather than arbitrary flags; approved artifact formats and resource budgets, no untrusted checkpoint execution. |
| Generative AI | Model output suggesting an operation is untrusted data; parse to a typed intent, validate, authorize, choose a fixed tool capability and check results. |
| Agentic AI | Never translate arbitrary model text directly into a shell command. Enforce a server-side tool registry, permissions, approval for consequential actions and isolated execution. |
| AI infrastructure | Worker scheduling uses validated profiles, process/account isolation, per-job quotas, cleanup evidence and controlled result protocols. |

These are engineering applications of the same reasoning, not claims of production deployment. The model, caller and authenticated user can all be wrong or adversarial. A model instruction cannot grant permissions the application does not possess. Security policy belongs outside generated text.

## 8. Independent practical exercises (no solutions supplied)

Use the same POSIX Python 3.13 environment, reviewed pytest, disposable workspace, no network, no real credentials, no untrusted executable or shell, no large/indefinite workloads. Create temporary scripts/tests only inside the exercise workspace, not in the original project tree. For every task produce a contract, threat/control table, independent expected results, collected test inventory, actual commands and exit codes, a failure reproduction, minimal correction and full rerun. Use explicit exceptions, bounded workloads and cleanup. Review source for process calls, avoid executing suspicious code, do not disable tests or scanners. If optional approved static-analysis tooling is unavailable, record it as not executed; M17.07 teaches its workflow. Preserve learner independence: attempt first, consult hints sequentially, then request review.

### 8.1 Exercise A — remove unnecessary authority (beginner/intermediate)

Objective: replace an imagined external counting requirement with pure Python. Design `report_value(operation, values)` for a tuple of at most eight exact integers each in 0–9. Permit `count` and `summary` only; return an integer. Empty tuple is valid. Invalid operation, input type, member type (including bool) or range raises a fixed domain error, before computing a result. No mutation, process or file access.

Representative cases: `count,(2,3)` → 2; `summary,(2,3)` → 5; `summary,()` → 0; `summary,(True,)` → rejection; nine values → rejection. Write `exercise_a.py` and `test_exercise_a.py` and run `python -m pytest -q test_exercise_a.py`. Test 0, 8 and 9 entries; min/max values; negative and wrong types; unknown action; no process invocation. A test spy at the hypothetical process boundary is supplementary; source inspection must confirm there is no external execution. Trace one accepted and one rejected case. Hints: first separate action selection from value validation; next validate types before arithmetic; finally compare hand-calculated results. Acceptance: every contract partition tested, all input unchanged, no process or filesystem sink; explain O(N) validation and why the process was unnecessary. If an accidental subprocess call appears, remove the dependency rather than mocking the whole implementation. Save test results and clean the workspace.

### 8.2 Exercise B — new fixed capability (intermediate)

Objective: extend a disposable copy of the guided adapter with a third action `maximum`. Expected `max=3` for the same fixed fixture. Retain the old behavior and existing tests unchanged. Add a reviewed fixed internal child definition, explicit expected bytes and matching direct result. Do not add arbitrary text, user-supplied data, options, filenames or execution modes. All existing rejection, environment, timeout and cleanup guarantees must remain. Test both direct and real child behavior, exact complete argv for the new action, near-spellings and an invalid action that never acquires resources. Use the same two-file structure with an additional temporary test file if desired; run the full pytest suite. Hints: consider both pure and external paths; specify the exact output before writing code; identify how action additions interact with the existing `else` branch. Acceptance: old tests still pass, new result independently verified, unknown value no call, no output or authority expansion beyond the new business capability. Reproduce one incorrect expected output safely, restore source, record red/green evidence. Explain maintenance trade-offs and cleanup.

### 8.3 Exercise C — classify failure before responding (intermediate/advanced)

Objective: build a small caller-facing function around the existing safe adapter. Return a dictionary with `status` and `value` on success or `status` and `code` on `ReportRejected`; unexpected programming errors must not become success. Do not return raw exception strings other than the fixed validated code contract, tracebacks, environment or raw child output. No automatic retries. Test synthetic `count` success; unknown action; simulated permission failure; actual fixed exit and finite timeout using trusted test-only constants, not externally supplied code. Use a spy to verify at most one child attempt; inspect temporary-directory cleanup. Create `exercise_c.py` and `test_exercise_c.py`; run `python -m pytest -q test_exercise_c.py` plus the original suite. Hints: distinguish domain rejection from operational failure; keep the public serialization narrow; patch the boundary, not the behavior being assessed. Acceptance: all defined response shapes match independent expected dictionaries, no raw diagnostic sentinel appears in response, no retries and no false success. Document that complete log/trace redaction is not tested; M17.11 covers it. Trace a failure and show recovery by running a new valid request, not by retrying the same operation automatically.

### 8.4 Exercise D — design review without executing risky code (advanced reasoning)

Objective: review a hypothetical document-conversion service whose initial specification allows a caller to select a free-form program name, arguments, working directory and environment. Do not implement that specification. Propose a replacement contract with two fixed conversion profiles, an authorized opaque artifact ID, an application-owned input mapping and workspace, fixed output protocol, resource and cancellation policy, and safe errors. Use synthetic fixture names only. Specify at least six threats with corresponding controls, tests, owners and residual risks, including target parsing, credentials, executable trust, filesystem authorization, output size and descendant cleanup. Implement only a pure plan builder returning an immutable representation of a reviewed synthetic invocation; no process creation. Verify allowed and invalid profiles, unapproved artifact IDs, caller-supplied option-like values and exact plan fields. Use `exercise_d.py`, `test_exercise_d.py`; run local pytest. Hints: separate policy, plan and execution adapter; independently derive the expected plan from requirements; for untested OS controls write a verification proposal, not a success claim. Acceptance: no caller-selected executable or code, reject before plan creation, clear authorization assumption and at least one residual risk per major boundary. Include a deployment review checklist, not a runnable generic command executor. Submit the threat register and evidence. Clean all synthetic files.

## 9. Assessment, AI-assisted verification and mastery

Answer independently before consulting the lesson. For each answer explain the mechanism, one counterexample or limitation, and a test or review method where relevant.

1. How does a shell differ from a terminal and a process?
2. Why is structured argv different from shell command text?
3. What is command injection? How does argument injection differ in a design review?
4. Why does `shell=False` not make arbitrary executable or argument selection safe?
5. Why is a caller-supplied `-c` program unacceptable even with an argument list?
6. Why is a denylist of shell punctuation insufficient?
7. When should an operation use a direct Python API instead?
8. What trust assumptions accompany an absolute executable path?
9. What changes when a child receives `env={}`? What does not change?
10. Why is `cwd` not a sandbox? How does isolated Python startup help and where does it stop?
11. What happens if a process returns a nonzero status with `check=True`?
12. What does a timeout guarantee for the direct child in `run`, and what does it not guarantee?
13. Why can captured output exhaust memory even when a timeout exists?
14. Why can waiting on a child with a full pipe cause a deadlock?
15. How do Windows argument parsing and batch files affect a portable security policy?
16. What is the difference between validation, authorization and least privilege?
17. Which test proves invalid input does not reach process creation? Why is a rejection exception alone insufficient?
18. How would you distinguish real child integration evidence from a mocked success?
19. Why should a zero exit status not be the sole oracle?
20. How would you redesign an AI tool interface that receives arbitrary generated instructions?

### 9.1 Independent defence and AI-assisted coding review

Without AI, sketch the data flow and implement one changed operation on paper or in a private copy. Explain each argument position, resource owner, exception and test. If AI proposes a solution, review the actual diff before executing; reject dynamic shell strings, arbitrary interpreter inputs, invented dependencies, broad environment inheritance, silent exceptions, unbounded capture, missing cleanup, and tests that mock away security behavior. Inspect whether tests were deleted, marked skipped, given weaker assertions, or modified to match incorrect output. Keep independent expected values and holdout cases. Never pass real secrets or private command logs to an AI tool. AI-generated explanations, scanner results and green tests are not proof of security. Verify with the actual interpreter and trusted fixtures.

### 9.2 Evidence packet and proposed mastery gate

Record environment (Python version, OS, interpreter, pytest, approved dependency source), exact lesson version, code and test hashes, contract, threat register, expected vs actual outputs, command statuses, collected/pass/fail/skip counts, negative-control evidence, cleanup observations, known limitations and remediation decisions. Do not claim OS privilege isolation, hard deadlines, general output bounding, platform compatibility, coverage or CI success without actual evidence. Save only sanitized logs. Label expected outcomes separately from actual observations.

Proposed gate: answer at least 16 of 20 questions accurately, including all of questions 4, 5, 9, 12, 13, 16 and 17; complete the guided lab and exercises A–D; demonstrate rejection before protected effects, exact fixed invocation, actual normal child behavior, handled timeout/failure and tested cleanup; independently implement a reviewer-specified safe variation without weakening tests; explain residual risk. A missing critical security check is a blocker regardless of score. Review errors and repeat the relevant prerequisite if needed. This is a lesson-level instructional gate, not formal stage approval. No learner mastery is presumed.

## 10. Curriculum connections and next step

M17.01 established the data/instruction boundary; M17.08 provides the threat-register technique; M17.10 provides resource limits; M17.03 provides trusted file and path selection. M14.10 owns basic process usage; this file owns the defensive invocation contract. The next scheduled lesson, `09-parameterized-sql-and-safe-local-database-access.md`, applies data/instruction separation to a different interpreter: SQL. Do not reuse shell quoting as database escaping. The later M17 project `Projects/01-secure-file-and-command-validation-lab.md` integrates file identifiers and fixed command profiles. M17.05/.11 address secrets and logging, M17.07/.12 scanning and provenance, M18 operational recovery, M19 concurrency, M20 advanced testing and runtime matrices. Reuse the same review principles in stage projects involving validation libraries, data collectors, plugin-based task execution and production Python applications.

The central engineering principle: select a narrowly defined authorized capability, not a command supplied by an untrusted caller. Prefer eliminating the interpreter boundary; when process execution is required, control the entire invocation and verify both intended effects and absence of forbidden effects within stated assumptions.
