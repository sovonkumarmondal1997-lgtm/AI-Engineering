# 03 — Validation Errors and Exit Codes

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C05-Software Quality, Security and Production Engineering/`  
**Module:** `18-Production-Habits-for-Python-Programs/`  
**Subcategory:** `SC01-Configuration-Validation-and-Startup/`  
**Design sequence:** Module position 02/18; category position 36/69 under the supplied generation schedule.  
**Learning level:** Foundation → intermediate production-oriented Python  
**Runtime baseline:** Python 3.13; guided tests use pytest 9.0.2.  
**Suggested study allocation:** 2–3 hours for theory and guided work, then independent practice according to readiness.

## 1. Purpose and learning outcomes

A Python program can finish without a traceback and still fail operationally. Suppose a scheduled batch job cannot read its input, catches the error, prints `Something went wrong`, and returns normally. The scheduler may mark it successful. Downstream software may assume new data is available even though nothing was processed. The defect is not merely a bad message; the program has communicated a false outcome at an automation boundary.

The goal of this lesson is to design that boundary deliberately. A useful application distinguishes invalid requests from failures encountered while performing valid work, gives the user safe and actionable information, and communicates the outcome to its caller through a documented status. This is the bridge between the configuration contract in File 01 and the complete validated startup design in File 12.

After studying this file, you should be able to independently:

- Write an input contract, identify its trust boundaries, and validate syntax, types, ranges and semantic requirements before protected operations.
- Distinguish configuration rejection, data rejection, operational failure and an unexpected software defect; explain why an exception class alone does not determine an application status.
- Separate library exceptions from CLI termination; trace propagation, exception chaining, cleanup and the translation at an entry point.
- Use standard output, standard error, `main() -> int`, `sys.exit()` and `raise SystemExit(main())` correctly.
- Design a documented exit-code contract and a stable machine-readable diagnostic schema, while recognizing platform limitations.
- Implement and test a read-only, bounded batch validation CLI that returns 0, 1 or 2; demonstrate no successful output or unintended file changes after rejected input.
- Diagnose a false-success defect, prove a regression test detects it, and defend your design without depending on AI-generated code.

This lesson focuses on single-process application behavior. Full configuration source merging, dependency preflight and resource acquisition ordering belong to File 12. Logging architecture belongs to File 02; safe writes, idempotency, retries and recovery are taught in their respective later lessons. Advanced subprocess test architecture belongs to Module 20. Nothing here establishes distributed transaction guarantees or enterprise production readiness.

## 2. Prerequisites and study method

| Prior learning | Required skill | Revision if missing |
|---|---|---|
| Computer Fundamentals / Linux | Parent and child processes, working directory, shell redirection | Run a harmless command and inspect its exit status immediately. |
| M04 | Parameters, return values, functions and side effects | Write a pure function returning a value, then a separate caller printing it. |
| M06 — Exceptions | Specific catches, `raise`, chaining, `finally`, `with`, explicit validation | Compare an invalid conversion with an inaccessible file; explain cleanup. |
| M07 — Files and CLI | `pathlib`, CSV, standard streams, `argparse`, environment variables | Read a synthetic file and keep diagnostics separate from output. |
| M08 — Modules | Main guard, virtual environments, reproducible dependencies | Import a module without executing its application. |
| M09 — Testing | AAA, boundary cases, `pytest.raises`, `tmp_path`, test doubles | Write one success test and one rejection test. Review 09.08 for exception contracts. |
| M16 and M17 | Dependency boundaries, secret protection, trusted paths and input limits | Draw a trust boundary and identify what must not enter a diagnostic. |
| M18.01 | Missing versus empty configuration, typed settings and validation | Explain why `APP_LIMIT=0` must not silently select a default. |

Readiness diagnostic: predict the outcome of `int('abc')`, `int('0')`, and reading a nonexistent file. Explain whether each case is a language exception, an application validation error, or an operational failure in a particular contract. Explain why a function returning `2` does not automatically make its process exit with status 2. If you cannot answer, revise M04, M06 and M07 before the lab.

Study in this order: contract → failure taxonomy → process mechanics → streams and diagnostics → guided implementation → actual subprocess tests → defect investigation → independent exercises → mastery evidence. Predict results before running examples. All practical work uses a new private scratch directory with invented data. Never inspect or dump your actual environment, credentials or production inputs.

## 3. Start with an application contract

### 3.1 Terminology

| Term | Meaning |
|---|---|
| Input contract | Documented conditions under which an operation accepts input and what result or failure it promises. |
| Precondition | A condition that must hold before an operation can proceed. |
| Postcondition | A condition guaranteed when an operation finishes with a specified outcome. |
| Invariant | A property that must remain true throughout the relevant operation. |
| Validation | Checking input against a contract; not automatically sanitization or authorization. |
| Exception | A Python object indicating abnormal control flow; it can be caught or propagated. |
| Diagnostic | Information intended to explain an outcome to an operator or machine. |
| Exit status | A process termination result observed by its caller; not a Python return value until explicitly translated. |
| Fail fast | Reject a known invalid prerequisite before beginning work that depends on it. |
| Operational failure | The required operation could not complete in the current execution environment. |

A contract is a design decision made before implementation. A quantity may be valid for one business and invalid for another. A missing file can be an invalid user selection in an interactive tool, or a failed operational prerequisite in a scheduled pipeline. Neither the filename nor the Python exception determines the policy by itself.

### 3.2 Layers of validation

Take a batch limit supplied through an environment variable. The raw value might be absent, empty, `'20'`, `'2.5'`, `'0'` or a string containing unrelated content. A check of its data type alone is insufficient. Under the local contract inherited from File 01:

| Raw environment value | Interpretation | Decision |
|---|---|---|
| Missing | Optional setting not supplied | Default 100 |
| `''` | Explicit empty setting | Reject |
| `'20'` | Valid integer representation and range | Accept as integer 20 |
| `'0'` | Valid representation, outside 1–1000 | Reject |
| `'1001'` | Valid representation, outside range | Reject |
| `'2.5'` | Not an accepted integer representation | Reject |
| `' 20 '` | Whitespace not permitted by this contract | Reject |

Representation checks and semantic checks are distinct. The string `'0'` converts successfully but violates the range. Type annotations do not run these checks. `assert` is not an appropriate mechanism for external input validation, since optimization may remove assertions. Use explicit conditions and exceptions.

For the batch job, configuration validation is a startup gate. Dataset validation is a second gate. The first must complete before opening the business input. The second must complete before publishing the successful result. Configuration reading itself can require limited I/O; fail-fast does not mean that absolutely no I/O is allowed at startup.

```text
CLI arguments + selected settings
              |
              v
    Parse and validate startup inputs -- invalid --> reject request
              |
          accepted
              v
    Acquire required input resource -- cannot read --> operational failure
              |
              v
    Validate all records -- malformed --> reject request
              |
              v
    Compute and publish result -- cannot publish --> operational failure
              |
              v
    Success status
```

### 3.3 Design for a safe failure, not simply a detected error

For a read-only report program, the precondition is valid settings and a valid input file. The success postcondition is a complete, correctly computed result. The rejection postcondition is no published success result and no application-created file or database changes. The invariant is that no unvalidated record contributes to a published result. Reading several records before discovering a bad final record is permitted; returning a partial sum as if it were a complete report is not.

Do not promise rollback unless you have actually designed rollback. A program that commits each row while validating later rows has already changed state when it rejects a record. A nonzero status alone cannot undo those changes. In this lesson, read-only processing and deferred publication make the rejection contract straightforward. Later lessons address persistence and recovery.

## 4. Failure taxonomy and engineering decisions

### 4.1 What kind of failure occurred?

| Condition in our batch CLI | Category | Example Python mechanism | Appropriate action |
|---|---|---|---|
| Invalid command option | Request validation | Custom `ArgumentError` | Explain allowed options; reject. |
| Invalid `APP_LIMIT` | Configuration validation | Custom `ConfigError` | Stop before work; correct configuration. |
| Invalid CSV header, encoding, field or record count | Data validation | Custom `InputError` | Reject batch; correct data. |
| Required input missing or unreadable | Operational failure | `FileNotFoundError`, `PermissionError`, other `OSError`, translated to `OperationalError` | Restore input availability or access, investigate. |
| Result cannot be written to the output stream | Operational failure | `OSError` or `BrokenPipeError` | Treat publication as failed; caller must discard incomplete results. |
| Unexpected invariant break or implementation defect | Internal failure | `TypeError`, `AttributeError`, unexpected `RuntimeError` etc. | Fail, investigate protected diagnostics, fix software. |
| Operator interruption | External termination / interruption | `KeyboardInterrupt` or platform signal | Do not misclassify as invalid data; shutdown policy is later. |

A predictable failure can still be serious. Disk access errors are not necessarily transient. An invalid credential might be configuration, authorization or an expired dependency credential depending on which contract was violated. A timeout can be ambiguous if an external operation may already have taken effect. Do not retry every nonzero status: a caller needs an explicit recovery policy, and later File 09 teaches bounded retries.

### 4.2 Why exception classes should reflect responsibility

A function converting a field should not know which operating system started the program. It should return a valid value or raise a documented exception. The CLI adapter decides how that failure is represented to its particular caller. A web adapter might map the same exception to an HTTP response; a batch orchestrator might map it to a failed task. The mapping belongs at the interface, not scattered across business functions.

In Python, `ValueError` is suitable for a value that violates a function's contract, `TypeError` for inappropriate types in many interfaces, and `OSError` for failures reported by the operating system. A custom subclass can distinguish a known domain validation failure from unrelated `ValueError` exceptions. Never assume every `ValueError` in a large application means user error: an internal algorithm can raise one too.

### 4.3 Propagation and translation

When a function raises, normal execution of its current frame stops. Python searches for a matching handler as the exception propagates outward, executing applicable cleanup along the way. A `with` block invokes its context manager's exit protocol; whether an exception is suppressed depends on that implementation. The normal file context manager closes its file. A `finally` clause executes during ordinary exception unwinding, but not after every possible abrupt process kill.

Use narrow exception translation where you understand the source. If opening an input file fails, translate the known `OSError` to a domain `OperationalError`. Keep the original cause with `raise ... from exc` when a protected diagnostic path needs it. `raise ... from None` suppresses display of implicit exception context; it does not erase the underlying exception from memory or guarantee secret removal. Do not expose the original exception string, traceback or locals to an untrusted caller. The lab uses safe fixed descriptions and a generic CLI error for unexpected defects, with no raw exception rendering.

A bare `except:` catches termination-related exceptions as well. `except Exception:` normally excludes `SystemExit`, `KeyboardInterrupt` and `GeneratorExit`. Broad handling is sometimes justified at a top-level application boundary to guarantee failure signaling and prevent accidental disclosure, but broad handling in business functions obscures defects. Preserve diagnostic evidence via an approved restricted channel in a real system; do not add unsafe debug output simply to make a generic error more informative.

## 5. From Python execution to process termination

### 5.1 Four things that are not equivalent

| Expression | Effect |
|---|---|
| `return 2` inside a function | Sends an integer to its Python caller; the process can keep running. |
| `raise ValueError(...)` | Starts exception propagation; may be handled inside the process. |
| `print('failure')` | Writes characters to a stream; does not set the process status. |
| `sys.exit(2)` | Raises `SystemExit` carrying the integer 2; if it propagates out of the main thread to the interpreter, it normally requests process exit with that status. |

A common pattern is `def main() -> int:` followed by `if __name__ == '__main__': raise SystemExit(main())`. The guard prevents application execution at ordinary import time. The library and `main` remain callable in tests. Calling `main()` alone does not forward its return value to the OS. `sys.exit(main())` is the corresponding alternative.

`sys.exit()` does not immediately destroy the process. A handler can intercept `SystemExit`; ordinary cleanup can run. A call in a worker thread generally terminates only that thread if uncaught, not the whole application. `sys.exit()` or `sys.exit(None)` requests zero, and a non-integer object such as a string generally produces an error message on stderr and status 1. Avoid passing raw exception objects or secret text. Prefer a small documented integer and a separately controlled diagnostic. On CPython, errors during final interpreter cleanup, such as failure to flush buffered streams, can change the exit status to 120. Thus a requested status and the parent's observed status need not always match.

`os._exit()` is different: it bypasses ordinary Python cleanup and buffering; it is not a replacement for `sys.exit()` in ordinary application code. Do not use it in the guided implementation. An uncaught ordinary exception usually causes a nonzero status and traceback, but its detailed behavior is not an application error contract.

### 5.2 Guided micro-demonstration — `exit_demo.py`

Save in a new lab directory. This is a complete local script; all arguments and messages are synthetic.

```python
# file: exit_demo.py
import sys


def main() -> int:
    if sys.argv[1:] == ["fail"]:
        print("requested failure", file=sys.stderr)
        return 2
    print("success")
    return 0


if __name__ == "__main__":
    sys.exit(main())
```

In Bash (Linux/macOS), with the intended Python interpreter selected:

```bash
python exit_demo.py
printf 'status=%s\n' "$?"
python exit_demo.py fail
printf 'status=%s\n' "$?"
```

Expected terminal observations: `success` then `status=0`, and `requested failure` then `status=2`. The diagnostic in the second invocation goes to stderr; its location on a combined terminal is not proof of stream identity.

In PowerShell on Windows, run the equivalent commands (platform syntax reference; verify locally):

```powershell
python exit_demo.py
$LASTEXITCODE
python exit_demo.py fail
$LASTEXITCODE
```

Capture the status immediately after the command. In Bash, `$?` is the status of the most recent pipeline/command; running another command can replace it. PowerShell's `$LASTEXITCODE` records the most recent native executable's or relevant script's exit code; `$?` is a Boolean success indicator with its own rules. Do not substitute the Boolean for an exact numeric status. Windows Command Prompt uses `%ERRORLEVEL%` expansion, but be aware of its expansion rules inside compound commands. Run commands on separate lines when learning.

Change the last line temporarily to `main()` in a scratch copy, not your reference. Predict what happens when `main` returns 2 and nobody forwards it. Run it, observe the false success, restore the original and rerun. This is a minimal example of a real automation defect.

### 5.3 Status conventions and platform differences

Our program deliberately uses three portable small codes. The exact meanings are application policy, not universal definitions:

| Code | Meaning in this lesson | Caller action |
|---:|---|---|
| 0 | Successful report, or explicitly requested help | For a report invocation, consume stdout only after validating its schema. Help is not a report. |
| 2 | Invalid arguments, selected configuration or input data | Correct the request; do not blindly retry. |
| 1 | Operational or unexpected internal failure | Do not consume output; investigate the diagnostic code and actual state. |

Many Unix CLIs conventionally use 2 for command syntax errors and 1 for other failures. `argparse` normally prints usage to stderr and exits 2 on parser errors; help normally exits 0. We deliberately extend 2 to other request rejections. Some tools use nonzero for meaningful query outcomes rather than errors (for example, a search with no match); read the tool contract. A status cannot by itself convey the exact root cause. Add stable diagnostic identifiers when necessary.

On POSIX, normal exit statuses observed by shells are limited in width; Bash reports values from 0 to 255 and has special values such as 126 for a located but non-executable command and 127 for a command not found. For fatal signal number N, Bash uses 128 + N. Python's direct `subprocess` return code instead can be negative `-N` for a child terminated by a signal on POSIX. Do not treat these two representations as identical. For example, signal 15 may appear as 143 to Bash and -15 to a Python parent; neither means this lesson's CLI intentionally returned 143 or -15. Windows process termination and shell conventions differ, so do not extrapolate POSIX signal rules. Avoid application-defined codes that collide with platform-reserved conventions; 0, 1 and 2 suffice here.

A command that cannot be started is different from a started child that returned nonzero. With `subprocess.run`, a missing executable can raise `FileNotFoundError` in the parent. A child that cannot open its own required input can return 1 according to its contract. A parent-side timeout raises `TimeoutExpired`; it is not an ordinary returned status. A parent needs to handle all three situations. Hosted CI systems often treat nonzero as failure; workflow options and wrappers can change this behavior. Do not equate a green orchestration job with successful work if status propagation is broken.

## 6. Streams and safe diagnostic design

### 6.1 stdout, stderr and exit status are separate interfaces

```text
                       child process
                   +------------------+
 parent --> stdin  |      Python      | --> stdout: result data
                   |                  | --> stderr: diagnostics
                   +------------------+
                          |
                          v
                    termination status
                          |
                        parent
```

Standard input receives data. Standard output is the primary data channel. Standard error is the diagnostic channel; shells usually label the streams as descriptors 0, 1 and 2 on POSIX. The number 2 used for stderr is not an exit status. Both streams often appear on the same terminal but can be redirected independently. Python's `print(..., file=sys.stderr)` selects the diagnostic stream. `print` defaults to stdout. Buffering and concurrent scheduling can alter the order in which output appears; do not rely on interleaving of the two streams as a causal record.

A machine parsing stdout as JSON will fail if you prepend `Starting job...` or append `Done!`. The correct policy is a single successful JSON result on stdout and diagnostics on stderr. If output could contain a partial result because of an I/O failure, the caller must discard it on failure. A shell redirection can create or truncate a file before Python runs. Therefore even a read-only application cannot promise a shell-redirection target will be absent after failure.

### 6.2 Human-readable versus machine-readable errors

A useful error explains the category, what failed, and an allowed next action. It must not reveal raw settings, credential values, personal data, unrestricted filesystem paths or untrusted line breaks. Avoid `print(os.environ)`, `print(exc)` at a public boundary, and raw exception tracebacks. A malicious or malformed value may contain terminal control characters; even JSON encoding is not a confidentiality control. Prefer allowlisted fields and fixed diagnostic templates. A row index can be safe in this lab, but in other contexts metadata may be sensitive too.

Our human format is `ERROR CONFIG_INVALID: APP_LIMIT must be an integer from 1 to 1000.` A machine caller can request a JSON object on stderr with stable keys `code` and `message`. `code` is the programmatic identifier; `message` is for humans and may evolve. The parent checks status first, then parses the diagnostic if present. It must also tolerate no diagnostic, non-JSON stderr, or a failure before Python starts. The machine option does not guarantee all OS/interpreter/stream failures follow the schema.

| Diagnostic ID | Status | Operator guidance |
|---|---:|---|
| `ARGUMENT_INVALID` | 2 | Use only the documented invocation forms. |
| `CONFIG_INVALID` | 2 | Correct `APP_LIMIT`. |
| `INPUT_INVALID` | 2 | Check encoding, CSV schema, ranges, count and size. |
| `INPUT_UNAVAILABLE` | 1 | Check required input is present and readable. |
| `OUTPUT_FAILED` | 1 | Investigate stdout destination; discard incomplete output. |
| `INTERNAL_ERROR` | 1 | Escalate for restricted debugging. |

Do not put real secrets in CLI arguments: process listings, history and error messages may reveal them. General-purpose parsers may include the offending argument in their default diagnostics. For the tiny lab we use an exact allowlist of three invocation shapes so no untrusted tokens are reflected; in a real CLI prefer a maintained parser with a reviewed diagnostic policy, especially as complexity grows. This is not a recommendation to replace `argparse` everywhere.

## 7. Guided lab — a bounded batch validation CLI

### 7.1 Design contract before coding

The application reads a synthetic `input.csv` in a private working directory and produces a JSON report of the number and sum of integer quantities. It shares the `APP_LIMIT` default and range from File 01, but uses only that one setting. Other File 01 settings and configuration-source resolution are deliberately excluded. This lab reads neither `.env` nor TOML, makes no network requests, and does not create report files. Never place a symlink, special device, real confidential data or concurrently modified file in the lab. The fixed filename reduces scope; it is not a general hostile-filesystem security control.

| Interface | Contract |
|---|---|
| Arguments | No arguments (human errors), exactly `--json-errors` (JSON errors), or exactly `--help` (help only). Any other combination rejected. JSON errors are selected when the exact flag occurs even in an invalid combination. |
| Configuration | Missing `APP_LIMIT` → 100; otherwise 1–4 ASCII digits representing 1–1000. Explicit empty, whitespace, signs, non-ASCII digits and out-of-range values rejected. Other environment keys ignored. |
| Input resource | `input.csv`, trusted regular file in private working directory, UTF-8, at most 8192 bytes; required. |
| Data schema | CSV with exactly one header field `quantity`; standard CSV quoting interpreted by `csv.reader(strict=True)`. No BOM under this schema. At least one row, no blank rows, exactly one field per row. Decoded field is 1–3 ASCII digits representing 0–100. Leading zeros within width accepted. At most effective `APP_LIMIT` data rows. |
| Success | Status 0, single JSON report with integer keys `count` and `total`, stderr empty. `--help` is a separate successful text response that does not validate config or access input. |
| Rejection | Status 2, empty stdout, one safe diagnostic if stderr is available; no application-created data artifact. |
| Operational/internal failure | Status 1 requested, safe diagnostic if possible; no success result for failures before publication; output failure may leave incomplete stdout. Do not use failed output. |
| Side effects | Reads file and writes streams only; does not change the file or create an output file. |

For rows `0`, `7`, `12`, independently compute count = 3 and total = 19. Zero is valid. A row `101` invalidates the entire batch, even if all previous rows were valid. If `APP_LIMIT=2`, the third row causes rejection. Maximum total under this contract is 1000 × 100 = 100,000. This is a mathematical upper bound, not a measured performance result; the byte cap may further restrict particular serializations.

### 7.2 Create the scratch environment

Use the virtual environment and reviewed dependency workflow established in M08. For this lab create a new private directory and the following learner-created files (not additions to the curriculum tree):

```text
validation-lab/
├── exit_demo.py
├── batch_check.py
├── input.csv
├── caller_demo.py
└── tests/
    └── test_batch_check.py
```

Select Python 3.13, create a virtual environment if needed (`python -m venv .venv`), activate with the appropriate shell or call its interpreter directly. Bash activation is `source .venv/bin/activate`; PowerShell activation is `.\.venv\Scripts\Activate.ps1` where permitted by local policy. Do not bypass system policies to activate. Check `python --version`, `python -m pip --version` and `python -m pytest --version`. The CLI uses only the standard library; pytest 9.0.2 is the reviewed test-version baseline for this lesson. If not already available, install it only in the isolated environment through your approved M08 dependency workflow, including transitive dependency review. Do not install or upgrade anything globally. Record the actual versions.

Save the following UTF-8 CSV as `input.csv` in the scratch directory:

```csv
quantity
0
7
12
```

### 7.3 Complete implementation — `batch_check.py`

Read the contract again before copying. Predict which function owns each validation decision. This implementation is intentionally small enough to trace from the entry point to the exception boundary.

```python
# file: batch_check.py
from collections.abc import Callable, Mapping, Sequence
from pathlib import Path
from typing import TextIO
import csv
import io
import json
import os
import re
import sys


MAX_INPUT_BYTES = 8192
INPUT_FILE = Path("input.csv")


class ArgumentError(ValueError):
    """Invocation does not satisfy the supported argument contract."""


class ConfigError(ValueError):
    """Selected runtime configuration is invalid."""


class InputError(ValueError):
    """Input data violates the batch contract."""


class OperationalError(RuntimeError):
    """A required input resource could not be read."""


def read_limit(env: Mapping[str, str]) -> int:
    raw = env.get("APP_LIMIT", "100")
    if not isinstance(raw, str) or re.fullmatch(r"[0-9]{1,4}", raw) is None:
        raise ConfigError("APP_LIMIT has invalid integer representation")
    limit = int(raw)
    if not 1 <= limit <= 1000:
        raise ConfigError("APP_LIMIT is out of range")
    return limit


def read_input() -> bytes:
    # Trusted regular file in the private scratch working directory only.
    try:
        with INPUT_FILE.open("rb") as stream:
            return stream.read(MAX_INPUT_BYTES + 1)
    except OSError:
        raise OperationalError("required input cannot be read") from None


def summarize(raw: bytes, limit: int) -> dict[str, int]:
    # Also check the function's explicit limit contract for direct callers.
    if type(limit) is not int or not 1 <= limit <= 1000:
        raise ConfigError("invalid effective batch limit")
    if len(raw) > MAX_INPUT_BYTES:
        raise InputError("input is too large")
    try:
        text = raw.decode("utf-8")
    except UnicodeDecodeError:
        raise InputError("invalid input encoding") from None

    count = 0
    total = 0
    try:
        with io.StringIO(text, newline="") as stream:
            rows = csv.reader(stream, strict=True)
            if next(rows, None) != ["quantity"]:
                raise InputError("invalid header")
            for row in rows:
                if len(row) != 1 or re.fullmatch(r"[0-9]{1,3}", row[0]) is None:
                    raise InputError("invalid quantity representation")
                quantity = int(row[0])
                if not 0 <= quantity <= 100:
                    raise InputError("quantity is out of range")
                if count >= limit:
                    raise InputError("record limit exceeded")
                count += 1
                total += quantity
    except csv.Error:
        raise InputError("invalid CSV syntax") from None

    if count == 0:
        raise InputError("at least one record is required")
    return {"count": count, "total": total}


# A controlled mapping, never derived from raw exception messages.
DIAGNOSTICS: dict[str, tuple[int, str]] = {
    "ARGUMENT_INVALID": (2, "Use no arguments, --json-errors, or --help."),
    "CONFIG_INVALID": (2, "APP_LIMIT must be an integer from 1 to 1000."),
    "INPUT_INVALID": (2, "Check input.csv encoding, schema, values, count and size."),
    "INPUT_UNAVAILABLE": (1, "Check that input.csv exists and is readable."),
    "OUTPUT_FAILED": (1, "Result publication failed; discard incomplete output."),
    "INTERNAL_ERROR": (1, "Unexpected application failure; contact the maintainer."),
}


def report_error(code: str, *, as_json: bool, stderr: TextIO) -> int:
    status, message = DIAGNOSTICS[code]
    if as_json:
        diagnostic = json.dumps({"code": code, "message": message})
    else:
        diagnostic = f"ERROR {code}: {message}"
    try:
        print(diagnostic, file=stderr, flush=True)
    except (OSError, ValueError):
        # Broken/closed diagnostic sink: failure still matters.
        # Interpreter cleanup may affect the final observed status.
        pass
    return status


def run(
    argv: Sequence[str],
    env: Mapping[str, str],
    stdout: TextIO,
    stderr: TextIO,
    reader: Callable[[], bytes] = read_input,
) -> int:
    args = tuple(argv)
    as_json = "--json-errors" in args
    try:
        if args not in ((), ("--json-errors",), ("--help",)):
            raise ArgumentError("unsupported invocation")
        if args == ("--help",):
            result = "Usage: python batch_check.py [--json-errors | --help]"
        else:
            limit = read_limit(env)  # Validate before opening input.
            raw = reader()
            result = json.dumps(summarize(raw, limit))
    except ArgumentError:
        return report_error("ARGUMENT_INVALID", as_json=as_json, stderr=stderr)
    except ConfigError:
        return report_error("CONFIG_INVALID", as_json=as_json, stderr=stderr)
    except InputError:
        return report_error("INPUT_INVALID", as_json=as_json, stderr=stderr)
    except OperationalError:
        return report_error("INPUT_UNAVAILABLE", as_json=as_json, stderr=stderr)
    except Exception:
        # Only the entry-point boundary catches unexpected ordinary errors.
        # A real service needs a separately protected diagnostic mechanism.
        return report_error("INTERNAL_ERROR", as_json=as_json, stderr=stderr)

    try:
        print(result, file=stdout, flush=True)
    except (OSError, ValueError):
        return report_error("OUTPUT_FAILED", as_json=as_json, stderr=stderr)
    return 0


def main() -> int:
    return run(sys.argv[1:], os.environ, sys.stdout, sys.stderr)


if __name__ == "__main__":
    raise SystemExit(main())
```

### 7.4 Walkthrough and execution trace

1. The interpreter imports definitions and constants. `Path('input.csv')` constructs a path object but does not open the file. The guard is false during ordinary import, so no job runs. `main` explicitly supplies the environment and streams at invocation time.
2. `run` validates its argument shape. It handles help without touching configuration or input. This is an explicit exception to the ordinary report startup sequence, not a report success.
3. `read_limit` uses a default only for absence. `re.fullmatch` demands the entire string satisfy the expression. `[0-9]` restricts digits to ASCII; `int` is called only after representation validation. The separate range check rejects `0` and `1001`. The function returns an integer, not an exit code.
4. The default `reader` is the real file adapter. It reads at most 8193 bytes, allowing the next stage to distinguish an allowed file of exactly 8192 bytes from an oversized one. This is a size limit, not a read deadline. An `OSError` from opening, reading or closing is translated to a known operational failure. The context manager releases the file in ordinary execution and unwinding.
5. `summarize` is independent of filesystem and streams. It checks the effective limit even for direct callers; `type(limit) is int` excludes Boolean objects, which are integer subclasses. The function requires bytes from its internal reader contract; it is not an arbitrary-object parsing API. It bounds the input before decoding, decodes UTF-8 and parses the CSV using a context-managed in-memory text stream. `strict=True` catches certain CSV parser errors; it is not a complete validation of the application schema, which the subsequent explicit checks enforce.
6. The row count check executes before adding the next row. A blank row, extra column or wrong representation fails. `0` remains valid. Every successfully processed prefix satisfies `count <= limit` and `0 <= total <= 100 * count`; neither is published until the entire file is validated. A malformed last row therefore never produces a partial successful report.
7. On success, JSON serialization occurs before publication. On a known exception, `run` maps the type to a fixed error identifier. Unexpected ordinary exceptions in processing are mapped to `INTERNAL_ERROR`, not a validation status. It deliberately does not catch `BaseException` or suppress cancellation. `report_error` writes a diagnostic then returns a nonzero code even if the ordinary diagnostic sink is broken. A closed stream commonly raises `ValueError`; this catch is narrowly scoped to writing.
8. The final stream write is separate from request processing. A write or flush can fail after some bytes were sent. The handler returns a nonzero request, but cannot retract bytes already delivered. The final parent-observed status can also be affected by interpreter cleanup or abrupt termination. The caller must check the observed status and output schema rather than trust partial stdout.

Trace the sample manually:

| Step | count | total | Explanation |
|---|---:|---:|---|
| Before data rows | 0 | 0 | Header accepted; local state initialized. |
| Read `0` | 1 | 0 | Valid boundary quantity. |
| Read `7` | 2 | 7 | One valid record added. |
| Read `12` | 3 | 19 | Final record added. |
| EOF | 3 | 19 | Publish complete result. |

If limit is 2, the third row triggers `InputError` before count or total changes. The local prefix total 7 is discarded as a report. If limit is 0, `reader` is not called at all. These are different failure boundaries and should be tested separately.

### 7.5 Run the real program

From the lab directory with the sample fixture, use a command-scoped environment in Bash so values do not persist. For the default case, unset the variable in a subshell rather than altering your regular environment:

```bash
(unset APP_LIMIT; python batch_check.py)
printf 'status=%s\n' "$?"
APP_LIMIT=0 python batch_check.py
printf 'status=%s\n' "$?"
APP_LIMIT=2 python batch_check.py --json-errors
printf 'status=%s\n' "$?"
APP_LIMIT=0 python batch_check.py --help
printf 'status=%s\n' "$?"
```

Expected results (shown as separate logical channels):

| Invocation | stdout | stderr | status |
|---|---|---|---:|
| Default with sample | `{"count": 3, "total": 19}` | Empty | 0 |
| Limit 0 | Empty | `ERROR CONFIG_INVALID: APP_LIMIT must be an integer from 1 to 1000.` | 2 |
| Limit 2, JSON errors | Empty | `{"code": "INPUT_INVALID", "message": "Check input.csv encoding, schema, values, count and size."}` | 2 |
| Help, limit 0 | `Usage: python batch_check.py [--json-errors \| --help]` | Empty | 0 |

To test missing input without deleting your sample, make a separate empty private scratch subdirectory and run the absolute path of `batch_check.py` there with `APP_LIMIT=100`. Expect status 1, empty stdout and `ERROR INPUT_UNAVAILABLE: Check that input.csv exists and is readable.` Restore your working directory afterward. Test malformed data by creating a separate synthetic fixture containing `quantity` followed by `101`. Expect `INPUT_INVALID` and status 2.

PowerShell alternative for the invalid limit example (use a scratch session; restore state even after ordinary errors):

```powershell
$oldLimit = [Environment]::GetEnvironmentVariable('APP_LIMIT', 'Process')
try {
    $env:APP_LIMIT = '0'
    python batch_check.py
    $status = $LASTEXITCODE
    Write-Output "status=$status"
} finally {
    [Environment]::SetEnvironmentVariable('APP_LIMIT', $oldLimit, 'Process')
}
```

This uses the process environment; it does not write a permanent user or machine setting. PowerShell's treatment of empty environment assignments can vary by version; use Python's explicit subprocess environment in the tests for reproducible empty-value cases.

## 8. Verification — unit, boundary and actual subprocess tests

### 8.1 Design the evidence first

A successful test must fail when its requirement is violated. A test that calls `main()` and checks the returned integer proves a Python function contract, not necessarily the actual process status. Conversely, an end-to-end test may establish status but fail to identify exactly which validation step was bypassed. Use both levels. Test expectations are derived from the contract and hand-calculated examples, not by calling the production function to compute the expected answer.

| Requirement | Evidence |
|---|---|
| Absence selects default, empty rejects | Direct `read_limit` tests. |
| Boundary quantity and limit | Direct parser and subprocess checks, including 0, 100 and 101. |
| Reject before input access | Inject an observable reader and verify zero calls. |
| Actual 0/1/2 exit statuses | Real child processes with controlled environment and cwd. |
| stdout/stderr separation and machine schema | Capture streams separately, parse only the promised channel. |
| No invalid-input artifacts | Compare scratch file inventory and file bytes; verify stdout empty. |
| Internal failure not treated as request error | Inject an unrelated ordinary exception at the boundary; verify status 1 and no raw text. |
| Output/diagnostic failures | Controlled in-memory broken streams, distinguish requested status from OS outcomes. |
| Secret protection | Synthetic sentinel in rejected setting, row, argument and internal error; assert absence in tested streams. |
| Import safety | Child imports module from lab root; no result or diagnostic emitted. |

### 8.2 Complete test suite — `tests/test_batch_check.py`

Save exactly under `tests/`. Run pytest from the scratch lab root using `python -m pytest`. The tests use an explicit child environment and a bounded parent timeout. The absolute Python executable and script path avoid relying on shell expansion. On Windows retain necessary system-root environment variables if present; these commands still require a functioning local interpreter. No credentials or arbitrary parent environment values are copied to children. All test data is synthetic.

```python
# file: tests/test_batch_check.py
import io
import json
import os
from pathlib import Path
import subprocess
import sys
from unittest.mock import Mock

import pytest

from batch_check import ConfigError, InputError, read_limit, run, summarize


SCRIPT = Path(__file__).resolve().parents[1] / "batch_check.py"
GOOD = b"quantity\n0\n7\n12\n"
SENTINEL = "SYNTHETIC_SECRET_18_03"


def child_env(limit: str | None = None) -> dict[str, str]:
    env = {"PYTHONIOENCODING": "utf-8"}
    if os.name == "nt":
        for key in ("SystemRoot", "WINDIR"):
            if key in os.environ:
                env[key] = os.environ[key]
    if limit is not None:
        env["APP_LIMIT"] = limit
    return env


def invoke(cwd: Path, *args: str, limit: str | None = None):
    return subprocess.run(
        [sys.executable, str(SCRIPT), *args],
        cwd=cwd,
        env=child_env(limit),
        capture_output=True,
        text=True,
        encoding="utf-8",
        timeout=5,
        check=False,
        shell=False,
    )


@pytest.mark.parametrize("raw,want", [
    (None, 100), ("1", 1), ("1000", 1000), ("0001", 1),
])
def test_valid_limit(raw, want):
    env = {} if raw is None else {"APP_LIMIT": raw}
    assert read_limit(env) == want


@pytest.mark.parametrize("raw", ["", "0", "1001", "-1", " 2 ", "2.5", "１２", "00001"])
def test_invalid_limit(raw):
    with pytest.raises(ConfigError):
        read_limit({"APP_LIMIT": raw})


def test_summary_normal_and_quantity_boundaries():
    assert summarize(GOOD, 3) == {"count": 3, "total": 19}
    assert summarize(b"quantity\n0\n100\n", 2) == {"count": 2, "total": 100}


@pytest.mark.parametrize("raw,limit", [
    (b"", 100),
    (b"wrong\n1\n", 100),
    (b"quantity\n", 100),
    (b"quantity\n\n", 100),
    (b"quantity\n1,2\n", 100),
    (b"quantity\n-1\n", 100),
    (b"quantity\n101\n", 100),
    (b"quantity\n0000\n", 100),
    (b"quantity\n\xff\n", 100),
    (b'quantity\n"7\n', 100),
    (GOOD, 2),
    pytest.param(b"x" * 8193, 100, id="oversized-input"),
])
def test_invalid_batch(raw, limit):
    with pytest.raises(InputError):
        summarize(raw, limit)


@pytest.mark.parametrize("limit", [True, 0, 1001])
def test_direct_invalid_effective_limit(limit):
    with pytest.raises(ConfigError):
        summarize(GOOD, limit)


def test_invalid_startup_never_reads():
    reader = Mock(side_effect=AssertionError("must not be called"))
    out, err = io.StringIO(), io.StringIO()
    status = run([], {"APP_LIMIT": "0"}, out, err, reader)
    assert status == 2
    reader.assert_not_called()
    assert out.getvalue() == ""
    assert err.getvalue().startswith("ERROR CONFIG_INVALID:")


def test_internal_error_is_not_input_error_and_no_leak():
    reader = Mock(side_effect=ValueError(SENTINEL))
    out, err = io.StringIO(), io.StringIO()
    status = run(["--json-errors"], {}, out, err, reader)
    assert status == 1
    assert out.getvalue() == ""
    assert json.loads(err.getvalue())["code"] == "INTERNAL_ERROR"
    assert SENTINEL not in err.getvalue()
    reader.assert_called_once_with()


class BrokenStream(io.StringIO):
    def write(self, text):
        raise OSError("synthetic stream failure")


def test_output_failure():
    err = io.StringIO()
    status = run([], {}, BrokenStream(), err, lambda: GOOD)
    assert status == 1
    assert err.getvalue().startswith("ERROR OUTPUT_FAILED:")


def test_diagnostic_failure_does_not_report_success():
    out = io.StringIO()
    reader = Mock()
    status = run([], {"APP_LIMIT": "0"}, out, BrokenStream(), reader)
    assert status == 2
    assert out.getvalue() == ""
    reader.assert_not_called()


def test_keyboard_interrupt_not_swallowed():
    reader = Mock(side_effect=KeyboardInterrupt)
    with pytest.raises(KeyboardInterrupt):
        run([], {}, io.StringIO(), io.StringIO(), reader)


def test_cli_success(tmp_path):
    source = tmp_path / "input.csv"
    source.write_bytes(GOOD)
    result = invoke(tmp_path)
    assert result.returncode == 0
    assert json.loads(result.stdout) == {"count": 3, "total": 19}
    assert result.stderr == ""
    assert {p.name for p in tmp_path.iterdir()} == {"input.csv"}
    assert source.read_bytes() == GOOD


def test_cli_missing_file(tmp_path):
    result = invoke(tmp_path, "--json-errors", limit="100")
    assert result.returncode == 1
    assert result.stdout == ""
    assert json.loads(result.stderr) == {
        "code": "INPUT_UNAVAILABLE",
        "message": "Check that input.csv exists and is readable.",
    }
    assert list(tmp_path.iterdir()) == []


@pytest.mark.parametrize("limit", ["0", "", SENTINEL])
def test_cli_invalid_config_before_missing_file(tmp_path, limit):
    result = invoke(tmp_path, "--json-errors", limit=limit)
    assert result.returncode == 2
    assert result.stdout == ""
    assert json.loads(result.stderr)["code"] == "CONFIG_INVALID"
    assert SENTINEL not in result.stderr
    assert list(tmp_path.iterdir()) == []


@pytest.mark.parametrize("raw,limit", [
    (b"quantity\n0\n101\n", "100"),
    (GOOD, "2"),
    (b"quantity\n" + SENTINEL.encode("ascii") + b"\n", "100"),
    pytest.param(b"x" * 8193, "100", id="oversized-input"),
])
def test_cli_invalid_data_preserves_input(tmp_path, raw, limit):
    source = tmp_path / "input.csv"
    source.write_bytes(raw)
    result = invoke(tmp_path, "--json-errors", limit=limit)
    assert result.returncode == 2
    assert result.stdout == ""
    assert json.loads(result.stderr)["code"] == "INPUT_INVALID"
    assert SENTINEL not in result.stderr
    assert {p.name for p in tmp_path.iterdir()} == {"input.csv"}
    assert source.read_bytes() == raw


def test_cli_human_diagnostic(tmp_path):
    result = invoke(tmp_path, limit="0")
    assert result.returncode == 2
    assert result.stdout == ""
    assert result.stderr.strip() == (
        "ERROR CONFIG_INVALID: APP_LIMIT must be an integer from 1 to 1000."
    )


def test_cli_bad_arguments_do_not_echo(tmp_path):
    result = invoke(tmp_path, "--json-errors", SENTINEL, limit="0")
    assert result.returncode == 2
    assert result.stdout == ""
    assert json.loads(result.stderr)["code"] == "ARGUMENT_INVALID"
    assert SENTINEL not in result.stderr
    assert list(tmp_path.iterdir()) == []


def test_cli_help_bypasses_config_and_input(tmp_path):
    result = invoke(tmp_path, "--help", limit="0")
    assert result.returncode == 0
    assert result.stdout.startswith("Usage:")
    assert result.stderr == ""
    assert list(tmp_path.iterdir()) == []


def test_import_has_no_application_output():
    result = subprocess.run(
        [sys.executable, "-B", "-c", "import batch_check"],
        cwd=SCRIPT.parent,
        env=child_env("0"),
        capture_output=True,
        text=True,
        encoding="utf-8",
        timeout=5,
        check=False,
        shell=False,
    )
    assert (result.returncode, result.stdout, result.stderr) == (0, "", "")
```

### 8.3 Run and understand the tests

```bash
python -m pytest --collect-only -q
python -m pytest -q
```

The first command must show actual collected tests and exit successfully. The second must execute the collected suite with no failures or unexpected skips. The parameterized cases are separate collected tests; a green message with zero relevant cases is not sufficient. Record your actual count and results, not a fabricated transcript. Use `python -m pytest -q tests/test_batch_check.py::test_cli_missing_file` to isolate a real process case. Run the invalid-config test even if input is absent: status 2, rather than 1, proves the startup check wins over the missing-file condition for that case. The injected spy proves the read dependency is not reached.

`capture_output=True` captures both streams in separate pipes. `text=True` and `encoding='utf-8'` decode the child output into strings. `check=False` allows inspection of intentionally failing children; it does not assert success. `timeout=5` limits waiting for these tiny local child runs (process creation can itself take time); it is not a complete resource quota. The child is a fixed bounded program, so capturing its expected small output is suitable. Avoid unbounded capture for uncontrolled workloads. In pytest, `pytest.raises(InputError)` evaluates the narrow operation; absence of the exception, or an incompatible exception, fails the test.

A direct injected `BrokenStream` shows how a known write failure maps to a requested nonzero status. It does not reproduce every OS pipe error or interpreter shutdown behavior. The tests of an exception with a synthetic sentinel establish absence only from the tested outputs. They do not prove that memory, crash dumps, external logs or other integrations are safe. The import test verifies absence of application output in the exercised import, not absence of every possible import side effect. All ordinary file and test fixtures are controlled; no hostile filesystem is exercised.

### 8.4 Negative control — prove the exit-status tests matter

Create a disposable copy of the lab implementation. In that copy only, replace `raise SystemExit(main())` with `main()`. Do not change the test. Run the missing-file subprocess test. Predict: the diagnostic may still be correct, but the observed status becomes 0 because `main` returned 1 and nobody propagated it. The test should fail at the status assertion for the intended reason. Restore the original code and rerun the entire suite. Save the red/green logs and diff. A failure caused by an import error, broken fixture or absent executable is not evidence of this defect. Never weaken tests to accommodate incorrect exit behavior.

## 9. Caller-side integration: use both status and schema

A Python caller should not treat a child's stdout as a successful result merely because it parses. It should distinguish launch failure, timeout, nonzero termination and a zero status with a violated output contract. The following small adapter consumes only the guided report command (not help), validates the report shape, and prints a safe status. It is an illustrative local consumer, not a scheduler with retry policies.

```python
# file: caller_demo.py
import json
from pathlib import Path
import os
import subprocess
import sys


def main() -> int:
    script = Path(__file__).resolve().with_name("batch_check.py")
    env = {"APP_LIMIT": "100", "PYTHONIOENCODING": "utf-8"}
    if os.name == "nt":
        for key in ("SystemRoot", "WINDIR"):
            if key in os.environ:
                env[key] = os.environ[key]
    try:
        result = subprocess.run(
            [sys.executable, str(script), "--json-errors"],
            cwd=script.parent,
            env=env,
            capture_output=True,
            text=True,
            encoding="utf-8",
            timeout=5,
            check=False,
            shell=False,
        )
    except (OSError, subprocess.TimeoutExpired, UnicodeError):
        print("child launch, timeout, or decoding failure", file=sys.stderr)
        return 1

    if result.returncode != 0:
        # Do not forward raw child stderr. The child is a separate boundary.
        # This caller has its own contract: any child failure => 1.
        print(f"child failed (status {result.returncode})", file=sys.stderr)
        return 1

    try:
        data = json.loads(result.stdout)
    except (ValueError, RecursionError):
        print("invalid child result", file=sys.stderr)
        return 1
    if (
        not isinstance(data, dict)
        or data.keys() != {"count", "total"}
        or type(data["count"]) is not int
        or type(data["total"]) is not int
        or not 1 <= data["count"] <= 100
        or not 0 <= data["total"] <= 100 * data["count"]
        or result.stderr != ""
    ):
        print("invalid child result contract", file=sys.stderr)
        return 1
    print(f"accepted report: {data['count']} records, total {data['total']}")
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
```

With the original fixture, `python caller_demo.py` should print `accepted report: 3 records, total 19` and terminate 0. In a separate copy of the lab containing the scripts but no input, it should print `child failed (status 1)` to stderr and terminate 1. This caller has its own status contract; it intentionally collapses child statuses to 1 while preserving the numeric child status in a fixed diagnostic. A different caller might preserve 2 for invalid requests. Check `result.returncode` before decoding business output as JSON. The schema check verifies plausibility, not the actual correctness of every computation; the earlier independently calculated tests provide that evidence. The caller assumes a trusted bounded child. It does not safely process unbounded or hostile subprocess output.

An equivalent shell policy is to run the program, save its status immediately and consume the result only if the status is 0. Avoid `python batch_check.py || true` in a quality gate. That compound command can succeed despite the Python process failing. A Bash pipeline normally reports the last command's status; a filter such as `tee` can hide a failed producer unless you deliberately check pipeline statuses or configure `pipefail` in Bash. A pipeline may also consume partial data before a failure becomes visible; for critical data prefer staging and validation before publication (later File 05).

## 10. Systematic debugging and operational usability

When a job fails, use a repeatable diagnostic procedure: record the invoked command (without secrets), interpreter and working directory; capture the observed status and sanitized diagnostic; compare it to the documented contract; reproduce using a synthetic minimal input; formulate a hypothesis; change one variable; rerun the failing case and the rest of the suite. Keep domain logic and status mapping separate to localize the defect.

| Symptom | Hypothesis / evidence | Corrective action |
|---|---|---|
| Error message but exit 0 | `main()` return ignored, catch returns 0, or wrapper masks status | Invoke directly, inspect guard and wrapper, add real subprocess regression. |
| Status 1 instead of 2 for invalid setting | Configuration read too late or unrelated exception caught | Reproduce with missing input plus invalid config; inspect reader spy. |
| JSON parse failure after successful report | Debug print on stdout, help invoked, unexpected schema | Capture stdout/stderr separately; check invocation and schema. |
| All bad data classified as internal failure | Known parser exception not translated, or handler catches wrong type | Narrow the parser scope, test malformed encoding and CSV syntax separately. |
| Secret text appears in error | Raw `str(exc)`, argument echo or environment dump | Remove raw formatting; use fixed fields; add sentinel tests; if real leak occurred follow approved rotation/revocation incident procedure. |
| Missing file despite known fixture | Wrong cwd or missing resource | Inspect scratch directory and intended path; do not create an empty replacement silently. |
| Exit status differs after pipe failure | Flush or parent pipe closed | Treat nonzero and partial output as failure, investigate publication path; do not assume status 1 in every OS-level failure. |
| CLI succeeds when test calls `run`, but automation fails | Difference in actual environment, script guard, launcher or runtime | Reproduce via real child with explicit cwd/environment; compare version and direct result. |

### Troubleshooting scenario

An engineer reports that a nightly task succeeded despite an empty dataset. You reproduce with `quantity` and no data rows. A correct implementation rejects this with 2, so either the contract changed, the `count == 0` condition was removed, or the status was ignored. Determine whether stdout is empty, what stderr says, and whether the actual process status is 0 or 2. If the process returns 2 and the scheduler succeeds, the bug is in the wrapper rather than the parser. Write the regression at the boundary that failed. Do not modify the count check merely because the scheduler reports green.

## 11. Security, resource usage and trade-offs

### 11.1 Small threat model

| Asset / boundary | Risk | Control in this lab | Remaining limitation |
|---|---|---|---|
| Environment and arguments → startup | Invalid setting, unexpected option, accidental secret echo | Explicit bounded syntax/range and exact argument shapes; fixed messages | Environment delivery is not secret storage or authorization. |
| File → parser | Oversize, malformed encoding or CSV, unintended path | Fixed trusted local name, bounded read, schema/range/count checks | Not hostile path/symlink/race protection; no read deadline; only trusted regular files. |
| Internal exception → diagnostic | Raw credential or traceback disclosure | Controlled taxonomy and fixed messages | Unexpected failures outside guarded regions, Python runtime, debug tools and other sinks are not covered. |
| Child → parent | False success, malformed or partial result | Explicit nonzero mapping, captured streams, schema check | Parent assumes bounded trusted child; streams are not transactional. |
| Tests → developer machine | Environment or filesystem contamination | Temp dirs, minimal child env, no network, synthetic values | No proof of all deployment environments or platform behavior. |

The application does not accept arbitrary path arguments or run external user-selected commands. Do not point it at personal or production files. A path fixed to `input.csv` can still resolve to a symlink, special file or a path in an untrusted directory; the private regular-file assumption matters. A file size limit bounds the amount read, not I/O latency, CPU in every parser or memory of an arbitrary caller. The default reader returns bounded bytes; `summarize` receives already allocated bytes. It is not a general defense against arbitrary external allocations. A process-level timeout is a supplemental control, not a universal deadline or kill-tree guarantee.

### 11.2 Complexity and resource reasoning

Let B be the number of bytes provided to the parser (at most 8192 for accepted input), and N the number of records accepted (at most 1000 and the selected limit). Decoding and scanning a bounded CSV stream take approximately O(B) time for ordinary input under the specified parser; row checks perform bounded-width matching and integer conversion, then constant-size arithmetic for the accepted value ranges. Aggregation itself is O(N) time with O(1) additional accumulator state. The implementation stores raw bytes and decoded text, and constructs an in-memory text stream; total working memory scales O(B), not O(1) overall. No list of all rows is retained. The result and diagnostic sizes are bounded by this contract. This is algorithmic reasoning, not a benchmark or measured memory guarantee.

### 11.3 Design choices

| Alternative | Benefit | Cost / risk |
|---|---|---|
| Raise typed exceptions in library; map once at boundary | Composable, testable, explicit mapping | Requires a documented exception taxonomy. |
| Return a result object with error fields | Explicit expected outcomes, useful for per-row validation | Every caller must inspect it; easy to ignore if poorly designed. |
| Exit directly in library | Short script code | Terminates caller unexpectedly, impairs reuse/testing, mixes responsibilities. Avoid in shared logic. |
| Fail fast at first error | Simple, bounded diagnostics, avoids unnecessary work | User may need multiple correction cycles. |
| Collect several validation errors | More actionable batch feedback | Requires cap, privacy rules and clear all-or-nothing semantics. |
| Broad catch at outer boundary | Limits raw error exposure and ensures known failure signaling | Can obscure defects without protected diagnostics; keep internal APIs and independent tests explicit. |
| Human errors plus opt-in JSON | Useful for humans and automation | Requires schema maintenance and parser robustness. |

In production, failure messages should be stable enough for runbooks and automation, and detailed enough for operators with appropriate authorization. A public response and restricted diagnostic event serve different audiences. File 02 introduces safe logging; File 10 adds structured events and basic metrics. Do not send secrets to either audience. A generic public message without a protected diagnostic path is insufficient for real incident response; the lab intentionally leaves the protected logging implementation for the later lesson.

## 12. Guided-to-independent exercises

Do not read an AI-generated solution before your first attempt. Each exercise requires a written contract, independently chosen expected cases, implementation and verification. Work in disposable copies and preserve the original tests.

### Exercise A — additional required configuration (foundation)

Add `APP_JOB_MODE`, required for report invocations and restricted to `summary` or `count`. Help must remain available without configuration. Missing, empty and unknown values must reject with status 2 before the reader is called. A valid `count` mode produces a JSON object containing only `count`; update the caller contract explicitly rather than silently accepting any schema. Retain the default behavior of `APP_LIMIT` and the data validation rules. Write at least four negative cases and two valid mode cases. Explain which parts are backward-incompatible and how you would version the result schema. The setting name is intentionally new; do not confuse it with File 01's deployment mode.

### Exercise B — error categories and stable IDs (intermediate)

Split `INPUT_INVALID` into controlled identifiers for size, schema and value violations, while preserving status 2. Add a safe integer record index only for row-related errors; define whether it is a logical record index or physical line number (quoted fields can span lines). Do not put raw rows in diagnostics. Use a fixed allowed set of identifiers and verify human and JSON formats. Add malformed final row and invalid encoding tests. Explain why the caller should not branch on mutable message text.

### Exercise C — integrate File 01 without duplicating its loader (intermediate)

Use the earlier lesson's `Settings` and `ConfigError` as an existing dependency in a separate scratch project. Call its configuration loader once, then map that known exception at the CLI boundary. Document that its unreadable explicit configuration file is currently classified as configuration rejection under the File 01 loader contract, whereas a missing required business input is operational failure here. If your policy needs a separate operational configuration error, propose an explicit interface change; do not silently catch every `ValueError` or modify the earlier file. Keep path policy, mode and token checks intact, never expose a token, and use only synthetic local input. Verify a missing required production token yields no business-resource calls. Full source precedence and dependency startup design follow in File 12.

### Exercise D — diagnose false success without AI (independent)

Ask a reviewer to inject one unseen defect from this family: lost return code, swapped stderr/stdout, invalid input checked after reader invocation, or unexpected failure mapped to 2. Given only the public contract and a failing invocation, produce a minimal reproduction, choose the test level, write a regression that fails for the right reason, repair the smallest responsible layer and rerun all tests. Explain every changed line and why a green suite alone cannot prove the absence of defects.

## 13. Mini-project — Operationally usable batch preflight

Design a small separate `preflight.py` program for a synthetic data-processing job. It validates a required deployment setting and a bounded local input before signaling readiness. It must not process real workloads, create business artifacts or contact external services. This mini-project is a learner exercise, not the module's integrated idempotent batch project.

**Functional requirements:** Document the invocation, settings and input schema, including missing/empty distinctions. Implement typed configuration and data-validation errors; translate known input-resource failures at the adapter. Provide documented 0/1/2 behavior, one machine-readable result on successful preflight, a help mode and controlled human/JSON errors. No raw sensitive input in diagnostics. A caller must treat nonzero as unsuccessful and validate the successful result shape.

**Non-functional requirements:** Use a private scratch directory, bounded fixture size and input counts, no real credentials or network, standard library where possible, isolated tests, explicit working directory and child environment. Make ownership of resources clear. No claim of atomic file writes, rollback, retries or distributed reliability. Document which failure classes are not safely handled and when to escalate.

| Acceptance ID | Requirement and evidence |
|---|---|
| P18-03-A | Valid invocation returns actual status 0 with correct independently calculated readiness result. |
| P18-03-B | Invalid config and invalid data return 2; stdout empty. Invalid startup never invokes resource reader. |
| P18-03-C | Missing required business input returns 1; no application-created file changes. |
| P18-03-D | Stable machine diagnostic identifier, safe human message, synthetic sentinel absent on exercised error paths. |
| P18-03-E | Unexpected ordinary error at boundary fails rather than returning success; test exception handling and stream failure. |
| P18-03-F | Parent-side consumer rejects nonzero and malformed-success results; no assumption of retries. |
| P18-03-G | Intentional lost-status defect detected by original tests; restored full suite passes; evidence saved. |
| P18-03-H | README documents exact commands, statuses, schema, platform assumptions, known limitations and safe remediation. |

Implementation order: write the contract and acceptance cases first, then implement pure validation, the resource adapter, entry point and consumer. Test each boundary. Compare actual files and streams on rejection. Document rollback as not applicable to read-only operations; removal of disposable scratch fixtures is cleanup, not a transactional rollback. Finally demonstrate a changed input rule independently. Use the shared test-plan, review and completion-evidence templates if available; otherwise record the same information explicitly without claiming template compliance.

## 14. Real-world engineering transfer

| Discipline | Example of this lesson's contribution |
|---|---|
| Software/backend engineering | Translate domain validation into a CLI or HTTP adapter response; keep protocol mapping out of shared library code. HTTP status codes are a different protocol and not OS statuses. |
| Data engineering | Reject malformed batch configuration and schema before publishing a success artifact; distinguish bad data from unavailable storage. |
| DevOps / SRE / platform | Make jobs observable to shell wrappers and schedulers using documented statuses; design runbooks and gates that do not mask failures. |
| ML engineering | Validate model or feature configuration before loading expensive models; reject incompatible feature schema rather than silently substituting data. |
| MLOps | Mark invalid training settings separately from unavailable artifacts; preserve job failure for orchestrators. |
| Generative AI / LLM engineering | Reject invalid token budgets and unsupported provider settings before requesting a model; avoid exposing API keys in errors. No live API calls are needed to test the contract. |
| Agentic AI | Validate tool inputs; translate tool failure to typed tool results rather than instructing an agent to retry blindly. A generated tool call is still untrusted input. |
| AI infrastructure | Fail early on invalid resource configuration before allocating costly compute; later lessons add bounded retries, cleanup and operational evidence. |

A real training or inference service may need readiness endpoints, telemetry, structured failure envelopes, retry budgets and distributed state coordination. The local CLI is only the application-level foundation. Do not equate a nonzero code, a successful test or a validation routine with a complete production reliability system.

## 15. Knowledge assessment and independent defence

Answer before consulting the following review guidance.

1. Why does `return 2` not automatically terminate a Python process with status 2?
2. Why can `sys.exit()` be caught? Does it necessarily stop an entire multithreaded application?
3. What distinguishes missing from empty configuration? Why does the lab reject `0` after successful conversion?
4. Why is missing `input.csv` status 1 here, while invalid CSV content is status 2? Could a different CLI choose another policy?
5. Why is stderr descriptor 2 unrelated to exit status 2?
6. Why should an automation consumer check status before parsing stdout? What if stdout is valid JSON but the status is 1?
7. Why is catching all `ValueError` as invalid input dangerous? Why does the CLI catch `Exception` only at the processing boundary?
8. How can `raise ... from None` reduce displayed context without securely erasing sensitive information?
9. If Bash reports 143 after a signal, what might a Python parent observe on POSIX? Why should you not use those values as normal application codes?
10. How do the startup spy and real subprocess tests provide different kinds of evidence?
11. Can a failed run leave a file created by shell redirection? Can a successful JSON write be rolled back after a pipe failure?
12. Which risks remain after all the secret-sentinel tests pass?
13. Trace the accumulator with a final invalid record; explain why no complete report may be published.
14. Explain how a green CI step could hide a failed child and how to prove propagation is correct.
15. What does the byte cap guarantee, and what does it not guarantee?

**Review guidance (compare after attempting):** A return crosses a function boundary, while a `SystemExit` crosses an interpreter boundary if not intercepted. Environment absence and explicit invalid input require different policies. Status meanings depend on the application contract, and streams are distinct from the status channel. A parent must discard nonzero output even if syntactically valid. Specific exceptions and narrow translation prevent accidental misclassification. Display suppression does not remove in-memory context. POSIX subprocess signal returns and Bash's 128+N convention are different. A spy proves a selected dependency is not called; real process tests establish external status and stream behavior. Redirection is a shell side effect, and a stream is not a transaction. Sentinel tests cover only selected sinks and inputs. Bounded reads limit requested input bytes, not every resource or latency. A wrapper needs explicit failure handling.

Independent oral or written defence: without AI or copied code, sketch `validate → acquire → process → map failure → terminate`, write a minimal entry point with two custom exceptions, and predict three actual subprocess outcomes. Then adapt it to a new requirement supplied by a reviewer. Explain why help is a distinct successful invocation and why no retry is automatically justified by a status.

## 16. Evidence and mastery gate

Record your own results; the availability of this lesson does not establish that you have completed it. Keep a sanitized evidence packet containing the following fields:

| Field | Required evidence |
|---|---|
| Environment | Python version, pytest version, OS/shell, virtual environment and reviewed dependency record. |
| Contract | Input rules, status table, stdout/stderr schema, known assumptions and non-goals. |
| Positive execution | Command, actual status 0, complete parsed report and independently calculated oracle. |
| Negative execution | Actual statuses 2 and 1, diagnostics and output absence for pre-publication failures. |
| Isolation | Evidence reader not invoked for invalid config; input contents and scratch inventory unchanged. |
| Regression | Intentional defect diff, correctly failing test, restored implementation, full suite actual result. |
| Security | Synthetic sentinel test evidence, untested sinks and filesystem assumptions. |
| Independent practice | Your implementation, changed requirement, tests and reasoning. |
| Disposition | Pass / needs rework / blocked, reasons, remaining limitations and reviewer if applicable. |

You are ready to proceed when you can implement the pattern without copying, explain both Python and process-level behavior, show three actual subprocess outcomes, demonstrate no application-created artifact on invalid input, verify the startup gate with a real dependency spy, detect the lost-status defect and defend residual risks. If any required evidence is missing, mark that item blocked or needs rework, revisit the relevant section, and rerun. Do not advance based only on reading or a passing test count.

For reproducibility, clean up only the scratch directories and files you created. Keep sanitized evidence separately. Do not delete or modify personal input data or global configuration. Review your diff for accidental credentials, unsupported claims and weakened tests before saving your work.

## 17. Key takeaways and next dependency

Validate at explicit boundaries. Distinguish invalid requests, operational failures and unexpected defects. Use typed exceptions in reusable logic and translate them once into a documented process contract. Keep results on stdout, diagnostics on stderr, and propagate a nonzero status when work fails. Prove behavior with both isolated tests and real subprocesses. Treat diagnostic content as a security boundary and treat failure signaling as separate from recovery or durability.

Next, `12-configuration-precedence-and-validated-startup.md` combines configuration sources and explicit precedence rules with startup dependency checks and resource-acquisition gates. The present lesson supplies the error and status contract that such a startup procedure needs. Later lessons extend this to logging, repeatable jobs, safe persistence and recovery. Wait until you have established the mastery evidence before proceeding in your learning sequence.
