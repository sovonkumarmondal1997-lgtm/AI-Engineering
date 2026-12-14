# 06 — Testing CLI and Subprocess Programs

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C05-Software Quality, Security and Production Engineering/`  
**Module:** `20-Advanced-Testing-and-Test-Architecture/`  
**Subcategory:** `SC03-CLI-Time-Randomness-and-Concurrency-Testing/`  
**Position:** 58/69 in category; 06/17 in module (requested schedule)  
**Learning level:** Intermediate Python → advanced application-boundary testing  
**Suggested study time:** 3–4 hours for concepts and guided labs; 2–3 hours for independent exercises and assessment. Adjust based on prerequisite readiness.

## 1. Purpose, prerequisites and learning outcomes

Imagine a data-processing CLI that calculates a perfectly correct result inside a Python function. A scheduler invokes the installed command, however, and receives exit status 0 even when its input file is missing. Another program tries to parse the command's standard output as JSON but finds a debugging message before the JSON object. A third job runs from a different directory and cannot find a relative input path. None of these failures necessarily violates the pure computation's unit tests. All three violate the actual application's external interface.

The goal of this lesson is to learn how to verify an application **as a command that another person or process can actually execute**, while preserving fast, focused function-level checks. You will build a small deterministic CLI, test its parser and main function directly, test its actual operating-system process, inspect its streams and exit status, isolate its filesystem and environment, exercise timeout and cleanup behavior, and check a genuinely installed wheel. The application is deliberately small: the engineering skill is test design, not developing a full data platform.

### 1.1 Curriculum relationships and scope

| Prerequisite / relationship | Knowledge to reuse |
|---|---|
| M01–04 | Requirements, preconditions/postconditions, pure functions, conditional branches, exception-free computations where appropriate. |
| M06 | Exceptions, context managers and resource lifetime. |
| M07.06–09 (direct prerequisite) | `argparse`, standard streams, exit status, files, configuration and UTF-8. |
| M08 (direct prerequisite) | Imports, main guard, module execution, environments, package layout and dependencies. |
| M09.02–04, .08–.10 | pytest, parametrization, Arrange–Act–Assert, `pytest.raises`, temporary paths, monkeypatch, regression evidence. |
| M14.10 / M17.04 | Controlled subprocess execution, argument lists, subprocess security and bounded output. |
| M18.03 (direct prerequisite) | Validation errors, operational errors and explicit application exit policy. |
| M18.05/.11 | Safe file writes and graceful shutdown; important limits on this lab's file and interrupt behavior. |
| M20.01–02 | Coverage and deliberate defect detection; green tests alone do not demonstrate quality. |
| M20.03–05 | Fixture architecture, stable output oracles, isolation and flaky-test diagnosis. |
| M22 (preview only) | Distribution and console entry points; full publishing, build-system and release engineering remain there. |

The next lesson (20.07) owns time, randomness and concurrency testing in depth. M20.08 and .12 own runtime matrices and CI quality gates; M20.11 owns detailed contract and fixture practices. This lesson covers bounded process waiting and application-level interruption only. It does not implement a shell, terminal emulator, general untrusted-process sandbox, process-tree supervisor, distributed job orchestrator, or cross-platform signal manager. These are different engineering problems.

### 1.2 Readiness diagnostic (without AI)

Answer before coding: (1) What is the difference between `return 2` and `raise SystemExit(2)`? (2) Given `['program', 'a b']`, how many argument values does the application receive after the executable? (3) Why should errors not be printed to JSON stdout? (4) What happens when a relative path is opened after changing cwd? (5) Why can `shell=False` still execute an unsafe program? (6) How would you test a function that rejects an invalid integer without launching a process? (7) How do pytest fixtures restore state?

If you cannot explain 1–3, revisit M07 and M18.03; for 4–5 review M08, M14.10 and M17.04; for 6–7 review M09 and M20.05. Before the packaging lab, be able to identify the interpreter inside a virtual environment. Do not confuse an environment's activation script with the interpreter itself.

### 1.3 Outcomes and learning sequence

By the end you should independently be able to define CLI contracts, test parser and function behavior, simulate input and capture output, launch a fixed local child process with a controlled environment, distinguish errors from hangs and launcher failures, prove file side effects or preservation, review a wheel-installed command independently of its source checkout, and explain platform limitations. You should be able to reproduce a failing boundary check, fix the cause without weakening its assertion, and retain the evidence.

Use this sequence: **contract → predict → pure and parser tests → direct main tests → process tests → installed artifact → controlled failure → independent variation → mastery review**. The expected deliberate failures in this lesson are negative controls; they are not defects to leave in your final copy.

## 2. The CLI is an external protocol

### 2.1 From command text to program behavior

A command-line interface (CLI) is a software interface through which a caller supplies a command name, arguments, optional input data and configuration. A terminal is one possible frontend; a scheduler, another Python process or a CI job can invoke the same program without an interactive terminal. A shell may translate typed command text into arguments, perform expansion or redirect streams. A CLI does not require a shell.

```text
Caller / CI job / scheduler
    | command + argv + environment + working directory
    | standard input (optional)
    v
Operating system starts a new process
    | Python interpreter / installed launcher
    v
Parser -> configuration -> file or stdin adapter -> domain calculation
    |                         |                           |
    |                         +-> explicit errors         |
    +--------------------------- report / diagnostics <---+
    |
    +-> stdout: result data or requested help
    +-> stderr: diagnostics
    +-> process exit status: machine-readable disposition
    +-> external side effects: files, database, network, etc.
```

Each arrow is a contract surface. A test that only checks a returned dictionary cannot establish the correct execution of the launcher, decoding of input bytes, resolution of paths or publication of process status. Conversely, spawning hundreds of child processes just to test integer arithmetic unnecessarily slows feedback.

| Term | Meaning and example |
|---|---|
| Executable | Program the OS starts, such as the selected `python` interpreter or a generated console launcher. |
| Argument vector (argv) | Ordered arguments supplied to the new process; Python exposes program name plus remaining arguments in `sys.argv`. |
| Standard input (stdin) | Input stream, e.g. piped UTF-8 text or a terminal. |
| Standard output (stdout) | Output stream used for application data in this lesson; help text may be written there for help requests. |
| Standard error (stderr) | Separate diagnostic stream, not necessarily proof of failure by itself. Some applications emit progress/warnings on it during success. |
| Exit status | Integer returned to the caller on process termination; application-specific nonzero codes indicate failure or other outcomes. |
| Working directory (cwd) | Base directory for relative filesystem operations. It is not necessarily the script directory. |
| Environment | Mapping of string settings inherited or supplied when the process starts. Not the same as a Python virtual environment. |
| Side effect | Observable change outside the returned value, such as creating a report or updating a database. |
| Oracle | Independently established expected result, status or side effect used to judge the observed behavior. |
| Smoke test | Small test checking essential availability and behavior, often after installing a distribution. Not exhaustive acceptance. |

### 2.2 `argv` is not a shell command string

In a shell, quotes delimit a value containing spaces. At the application boundary the enclosing shell quotes generally do not become part of that value. A direct call such as `['summarize', '--input', 'input with spaces.txt']` passes the third token as one value. Do not add literal quote characters to the filename just because its human-readable shell representation needs them. A subprocess test should use an argument sequence and an explicit executable, not concatenate user-supplied strings into shell commands.

Python's `argparse` parser consumes either a supplied sequence of arguments (without the program name) or `sys.argv[1:]` when invoked without an explicit sequence. In the example `['summarize', '--input', '-']`, `summarize` selects the subcommand, `--input` names an option and `-` is its value. The meaning of `-` as stdin is **our application's policy**, not a universal argparse feature.

`allow_abbrev=False` disables long-option abbreviation in the relevant parser. A parent parser's settings should not be assumed to configure every subparser; explicitly configure the subparser too. Required subcommands and options must be tested, not merely documented. A parser with ordinary default error handling prints usage/error information and raises `SystemExit(2)` for malformed command input; help normally prints usage information and raises `SystemExit(0)`. Custom parsers may have different policy. `exit_on_error` is not a general promise to avoid every `SystemExit`; this lesson uses default behavior and catches `SystemExit` in direct tests.

### 2.3 Returning a value is not exiting the process

A well-designed CLI separates an importable `main(argv=None) -> int` from the actual process entry point. During ordinary Python execution, `return 3` gives a value to the caller. It does not automatically set the OS status. A module execution wrapper should forward the result, for example `raise SystemExit(main())`. An installed console launcher is usually generated by the installer and calls the registered function with no explicit arguments, forwarding its result as the process exit status. That function then obtains real argv via its default parameter. Do not manually duplicate parser logic in two entry points.

`SystemExit` and `KeyboardInterrupt` inherit from `BaseException`, not `Exception`. Avoid blanket `except BaseException` or broad suppression in production and test code. Tests of direct help or usage errors should place only the parser invocation in a `pytest.raises(SystemExit)` block, then check its `.code` and streams. A process-level test reads `CompletedProcess.returncode` instead; the child exception is not an exception object in the parent process.

On common Unix-like systems, status 0 indicates conventional successful termination. Many applications use 2 for incorrect usage; this lab also uses it for invalid data/configuration. Shells often represent an interrupt with status 130, but that is not a portable universal signal rule. This lab explicitly returns 130 when it catches a `KeyboardInterrupt` in its work phase. A real signal can arrive at other phases, and OS termination semantics differ. Python `subprocess` represents a POSIX child killed by signal N as a negative return code `-N`, distinct from a shell's encoding. Avoid relying on negative signal codes on Windows. Keep application exit codes small and documented.

### 2.4 Three independent observations

For an expected normal command, validate the status, result data and diagnostic policy separately. For a rejection, validate the exact failure class/code, the absence of success data and forbidden side effects, and an actionable stable diagnostic. A command that exits 0 while writing an error is not successful under our contract. A command with correct status but malformed JSON is still broken. A command that rejects input but overwrites an existing file is also broken. If your application supports partial progress, specify that contract explicitly instead of assuming all failures are atomic.

## 3. Choose the right test boundary

| Boundary | Invocation | Establishes | Does not establish |
|---|---|---|---|
| Pure domain unit | `summarize(text, limit)` | Calculation and invalid-data behavior for selected cases. | Parser, process status or file wiring. |
| Parser unit | `build_parser().parse_args([...])` | Required options, types and parser policy. | Actual launcher or OS argument passing. |
| In-process CLI integration | `main([...])` with pytest fixtures | Parser + configuration + adapters + output policy in same interpreter. | Actual OS exit status, fresh process imports, installed artifact. |
| Source-process test | Selected Python `-m quality_lab` with explicit source import path | Real argv, streams, process status, cwd, environment and side effects of local code. | Whether the package was correctly built or installed. |
| Installed-artifact smoke | Installed module and actual console launcher from clean venv | Distribution contents, import origin, entry-point metadata/wrapper, selected command behavior. | Every business rule, target OS, production permission or deployment configuration. |
| External integration / system test | Real approved deployment and dependencies | Selected system wiring and end-to-end outcomes. | Universal correctness; also costs more and may require permissions. |

These labels describe scope rather than framework. Calling `main` directly can be an integration test when it touches real files; calling a CLI process can be a component test of a single application. Not every child-process test is an end-to-end distributed system test. Select the smallest realistic boundary that can detect the defect and add broader checks for wiring. In continuous integration, execute fast tests frequently, a smaller process suite for external contracts, and a wheel smoke test on build candidates. Test counts should follow risk, not a fixed test-pyramid ratio.

### 3.1 Example reasoning exercise

Suppose `summarize('0\n2\n5\n', 100)` returns `{'count': 3, 'total': 7}`. You have proven only this observation for this implementation and input. If an entry point forgets to forward `main`'s result to the OS, that unit test is unaffected. If the application prints `debug` before the JSON, a test that checks only the returned code will not notice. If a console script refers to a misspelled module, even a source-process run may succeed. Each problem calls for a different observation boundary.

Draw a small mapping from requirement to test before adding code. For example `R-exit-error -> process rejection`; `R-file-preserve -> process test with pre-existing file`; `R-parser-invalid -> parser unit + one process rejection`. A traceability map avoids excessive duplicated tests and makes gaps visible. Treat the observed status and the contract oracle independently rather than using the production code to calculate expected outputs.

## 4. Input and output capture in pytest

### 4.1 Capture mechanisms

Pytest normally captures output during tests and reports captured output for failures according to its settings. Interactive stdin is not normally available under default capture; supply it explicitly. The capture mechanism is distinct from the application's own subprocess pipes.

| Tool | Captures / controls | Typical use |
|---|---|---|
| `capsys` | Python `sys.stdout` and `sys.stderr` text | `print`, `sys.stderr.write`, parser output and direct `main`. |
| `capsysbinary` | Python-level output as bytes | Byte-sensitive code at that capture layer. |
| `capfd` | OS file descriptors 1 and 2, including writes through inherited descriptors | `os.write`, native extensions, controlled child process inheriting stdout/stderr. |
| `capfdbinary` | Descriptor capture as bytes | Exact byte protocol checks. |
| `monkeypatch.setattr(sys, 'stdin', io.StringIO(...))` | Replaces parent Python stdin until fixture restores it | Direct tests with synthetic input and EOF. |
| `subprocess.run(input=..., capture_output=True)` | Child stdin/out/err pipes owned by parent | Separate OS process; assert `result.stdout` and `result.stderr`. |

`capsys.readouterr()` and `capfd.readouterr()` return an object with `.out` and `.err` for output captured since the last read; later writes continue to be captured. They are not lists of events, and they do not preserve ordering between stdout and stderr. If the child has its own stdout/stderr pipes, those writes do not flow through the parent's captured standard descriptors unless the parent explicitly prints them. Prefer one capture strategy per observation.

Pytest's `-s` disables its global capture, but capture fixtures can still capture output when used. For diagnostics you may temporarily inspect output, without committing changes that suppress required assertions. Do not use global console output as the sole oracle. Do not combine `capsys` and `capfd` in the same test; choose the appropriate layer.

### 4.2 Structured output versus byte equality

For JSON, parse `result.stdout` and compare the independent expected object. Extra debug lines cause the parser to fail. Compare schema and value types where needed: Python `True == 1`, and dictionaries can compare equal despite a type difference between bool and int. For a wire-format contract, exact encoding/newline/bytes may matter too; use binary capture (`encoding` and `text` omitted), then compare bytes explicitly. A parsed dict alone does not detect duplicate JSON member names, because ordinary `json.loads` can retain only the last one; when strict duplicate rejection is required, configure an appropriate decoder/oracle. In our lab the producer emits two unique keys using `json.dumps`, and the schema assertion checks keys, integer types and values. Strict duplicate-name verification is an extension, not an implicit guarantee.

For human-readable errors, check a stable diagnostic phrase and the exit status, not every character of an automatically generated help/usage string. Tool versions and language/locale may change wording, wrapping and color. Exact application-authored error strings may be a documented contract. For snapshots, apply the reviewed-baseline principles from 20.04 rather than silently updating the expected output.

## 5. Guided lab A — design a small, testable CLI

### 5.1 Requirements first

Build a command called `quality-lab summarize` that reads synthetic quantities and returns a JSON summary. Quantities are integers, not money, and there is no real customer or model data. The whole batch is validated before a report file is opened. The intended external behavior is:

| ID | Requirement / expected behavior |
|---|---|
| R01 | `summarize --input -` reads stdin until EOF or the configured read cap. A filename instead reads a UTF-8 text file. |
| R02 | Process text with Python `splitlines()` semantics; ignore empty or ASCII-space/tab-only lines and trim only ASCII space/tab around each token. Each nonblank token is 1–3 ASCII decimal digits, 0–100 inclusive; leading zeroes are accepted. Python `splitlines` recognizes CRLF and additional Unicode line separators. |
| R03 | Optional `QUALITY_LAB_LIMIT` is an ASCII digit value in [0,100], default 100. Every quantity must be <= that limit. Empty input is valid. |
| R04 | Read at most 4097 decoded characters; accept at most 4096 characters after the text-stream newline handling. This is a character limit, not a byte, memory or CPU quota. |
| R05 | Success returns 0 and stdout contains exactly one JSON report (two integer fields `count`, `total`, plus a trailing newline); stderr is empty in the controlled lab. `count` counts nonblank quantities; `total` is their sum. |
| R06 | Unknown/missing arguments or invalid data/config/UTF-8 return 2; missing or inaccessible input/output and existing output file return 3. For tested validation and file-opening failures, no success JSON is emitted. Diagnostics go to stderr. |
| R07 | `--output report.json` additionally creates a new file with the same JSON content, never overwrites an existing path, and is not opened for invalid data. Input files are read-only. Relative paths are interpreted from cwd. |
| R08 | `--help` succeeds (0), prints help to stdout, no report creation. |
| R09 | A `KeyboardInterrupt` caught during the work phase maps to 130 and a fixed diagnostic. Test interruption during input reading with a local stub; real OS signal behavior is not claimed. |
| R10 | Importing `quality_lab.cli` does not perform work. `python -m quality_lab` and the installed console command expose equivalent selected behavior. |

**Bounds and non-goals:** the lab accepts learner-owned regular synthetic files and finite piped input only. Do not give it devices, FIFOs, untrusted paths, huge files, network streams or hostile directories. It does not enforce a filesystem sandbox. Exclusive creation (`x`) prevents overwriting an existing path, but writing a new file can fail partway; there is no transactional durability, cleanup of partially written new files, or rollback of completed output if stdout later fails. Buffered I/O can fail on flush or interpreter exit. The controlled tests establish the explicit cases above, not all crash scenarios. M18 owns durable/safe write design. The core assumes its annotated arguments are a `str` and an `int`; type hints do not enforce that for arbitrary direct callers. CLI parsing ensures that precondition.

### 5.2 Independent expected values (before implementation)

| Input/config | Expected observation |
|---|---|
| `0\n2\n5\n`, default limit | Three quantities, 0 + 2 + 5 = 7; JSON count 3, total 7; status 0. |
| empty input | No quantities, count 0, total 0, status 0. |
| `0\r\n100\r\n` in a file | Count 2, total 100, input bytes preserved. |
| `5`, limit 5 | Count 1, total 5, status 0 (inclusive boundary). |
| `6`, limit 5 | Status 2, no success data. |
| `-1`, `101`, `3.0`, full-width digits | Status 2. |
| 4096 ASCII spaces | Count 0, total 0; 4097 spaces rejected. |
| existing output file | Status 3; original bytes unchanged. |
| missing input file | Status 3; no report. |
| interrupted input adapter | Direct main returns 130; no report. |

Compute expectations manually before examining implementation. Especially for zero values, do not infer a valid token by its numeric truthiness. Zero is a legitimate quantity, not absence.

### 5.3 Environment and workspace

Use CPython 3.13 and pytest 9.0.2 as the lesson baseline. The wheel build uses setuptools 82.0.1 with pip 25.1.1 as an observed environment, not a claim that these are the newest or universally compatible versions. Use your approved source, lock/review dependencies and record exact versions; do not install arbitrary plugins. For example, from a new, private development workspace, create `.venv` using `python -m venv .venv`, activate using your platform's documented mechanism or invoke its Python explicitly. In the activated development environment, install reviewed packages (only if approved):

```bash
python -m pip install "pytest==9.0.2" "setuptools==82.0.1"
python --version
python -m pip --version
python -m pytest --version
python -m pip check
```

The install line pins direct learning dependencies, not a complete reproducible lock; use an approved locked set and package provenance policy from M08/M17. If pip check reports unrelated existing conflicts, use a clean environment and record the blocker. No administrator access, live endpoints or API keys are required. Keep all lab files in a new directory named e.g. `quality-cli-lab`, not in personal or production directories. The following is a **learner-created lab tree**, not a change to the curriculum project tree. Create the files exactly as shown. All scripts use fixed, synthetic data and must not be exposed as a generic command runner. Do not run Python with `-O`, since the standalone smoke assertions are necessary for verification.

```text
quality-cli-lab/
├── pyproject.toml
├── lab_support.py
├── smoke_installed.py
├── src/
│   └── quality_lab/
│       ├── __init__.py
│       ├── __main__.py
│       ├── core.py
│       └── cli.py
└── tests/
    ├── test_unit.py
    └── test_process.py
```

Development imports are configured with pytest's `pythonpath = ["src"]`. Source subprocesses explicitly use the same `src` directory. The installed artifact uses neither of these shortcuts. This distinction is intentional. Do not add the dev directory to a global `PYTHONPATH` just to make the test pass.

### 5.4 Code: project and application

**`pyproject.toml`**

```toml
[build-system]
requires = ["setuptools==82.0.1"]
build-backend = "setuptools.build_meta"

[project]
name = "quality-lab-cli"
version = "0.1.0"
requires-python = ">=3.13"
dependencies = []

[project.scripts]
quality-lab = "quality_lab.cli:main"

[tool.setuptools.packages.find]
where = ["src"]

[tool.pytest.ini_options]
testpaths = ["tests"]
pythonpath = ["src"]
strict_markers = true
```

`[project.scripts]` declares a console entry point. The installer generates the wrapper later. `quality-lab-cli` is the distribution name, `quality_lab` is the import package name, and `quality-lab` is the command name. These need not match exactly. The build backend's exact pinned requirement makes the offline wheel example repeatable given the reviewed backend already installed; it is not a claim of a complete reproducible build. `requires-python` expresses supported metadata, not verified compatibility with all future interpreters.

**`src/quality_lab/__init__.py`**

```python
"""Local educational CLI; importing it performs no work."""
```

**`src/quality_lab/core.py`**

```python
import re

MAX_CHARS = 4096


def parse_limit(raw: str) -> int:
    if re.fullmatch(r"[0-9]{1,3}", raw) is None:
        raise ValueError("invalid limit")
    limit = int(raw)
    if limit > 100:
        raise ValueError("invalid limit")
    return limit


def summarize(text: str, limit: int) -> dict[str, int]:
    """Accept blank lines and ASCII decimal values within [0, limit]."""
    if not 0 <= limit <= 100 or len(text) > MAX_CHARS:
        raise ValueError("invalid data or limit")
    count = total = 0
    for line in text.splitlines():
        token = line.strip(" \t")
        if not token:
            continue
        value = parse_limit(token)
        if value > limit:
            raise ValueError("value above limit")
        count += 1
        total += value
    return {"count": count, "total": total}
```

`parse_limit` verifies ASCII decimal tokens before converting them. The regular expression is bounded to three digits; no catastrophic regex workload is intentionally introduced. The check for `value > limit` implements the independent inclusive boundary. The accumulator does not use external state or mutate input. The limit on text is checked both through the caller's bounded read and in the core when called directly. For n characters, this implementation scans in O(n) time and uses O(n) auxiliary space because `splitlines()` creates a list and substrings; it is not a streaming parser. Given the lab's character cap, its typical output is tiny. A stream-based production version can reduce allocation but needs separate line-size, byte and time limits.

**`src/quality_lab/cli.py`**

```python
import argparse
import json
import os
from pathlib import Path
import sys

from quality_lab.core import MAX_CHARS, parse_limit, summarize


def build_parser() -> argparse.ArgumentParser:
    parser = argparse.ArgumentParser(prog="quality-lab", allow_abbrev=False)
    sub = parser.add_subparsers(dest="command", required=True)
    summary = sub.add_parser("summarize", allow_abbrev=False)
    summary.add_argument("--input", required=True, help="UTF-8 file or - for stdin")
    summary.add_argument("--output", type=Path, help="new report file (optional)")
    return parser


def read_input(source: str) -> str:
    if source == "-":
        return sys.stdin.read(MAX_CHARS + 1)
    with Path(source).open("r", encoding="utf-8") as stream:
        return stream.read(MAX_CHARS + 1)


def main(argv: list[str] | None = None) -> int:
    args = build_parser().parse_args(argv)
    try:
        limit = parse_limit(os.environ.get("QUALITY_LAB_LIMIT", "100"))
        report = summarize(read_input(args.input), limit)
        payload = json.dumps(report, sort_keys=True) + "\n"
        if args.output is not None:
            with args.output.open("x", encoding="utf-8", newline="\n") as stream:
                stream.write(payload)
        sys.stdout.write(payload)
        return 0
    except UnicodeError:
        print("error: invalid text encoding", file=sys.stderr)
        return 2
    except ValueError:
        print("error: invalid data or limit", file=sys.stderr)
        return 2
    except OSError:
        print("error: input/output failure", file=sys.stderr)
        return 3
    except KeyboardInterrupt:
        print("error: interrupted", file=sys.stderr)
        return 130
```

`read_input` selects an input adapter; `with` closes an opened file even on a decoding exception. The child environment supplies UTF-8 for standard streams; a separate interactive shell can have different stream encoding. Input reading requests a bounded number of decoded characters and may wait until EOF or the requested number is available. The application owns the opened file but not `sys.stdin` or stdout; do not close process-wide streams yourself inside `main`. The exception branches translate expected failures into the documented small set of application codes. `UnicodeError` is caught before `ValueError` because it is a subclass. Unexpected programming errors are not converted into success. Because `argparse` operates before the work-phase `try`, its help/error `SystemExit` propagates. The direct tests must account for this difference. Avoid using `assert` for boundary validation: assertions may be removed under optimization.

The report is formatted once and reused for stdout and the optional file. The `x` mode means a path already exists -> `FileExistsError` (an `OSError`) rather than destructive overwrite. The file is opened after validation, but this is not all-or-nothing transactional publication. A robust production design might use a carefully reviewed temporary-file/atomic-publish policy or a database transaction depending on the requirement; do not invent a durability guarantee from this code.

**`src/quality_lab/__main__.py`**

```python
from quality_lab.cli import main

if __name__ == "__main__":
    raise SystemExit(main())
```

The guard avoids executing work during an ordinary import of the module and forwards the application's status at process launch. Do not put the business computation at module import time.

### 5.5 Dry run of a success and failure

For `main(['summarize','--input','-'])` with input `0\n2\n5\n` and default limit, the parser returns `command='summarize'`, `input='-'` and `output=None`. The work phase reads input; count,total begin at 0,0. First token `0` passes validation: 1,0. Second token `2`: 2,2. Third `5`: 3,7. JSON is serialized, stdout receives `{"count": 3, "total": 7}\n`, and main returns 0. An actual wrapper raises `SystemExit(0)` to terminate normally. With `-1` instead, `parse_limit` rejects the token; no output file is opened, the exception is mapped to 2 and only the fixed diagnostic is written. The wrapper forwards 2 to the OS.

## 6. Guided lab B — direct tests: parser, stdin, streams and failures

**`tests/test_unit.py`**

```python
import io
import json
import os
import sys

import pytest

from quality_lab import cli
from quality_lab.core import MAX_CHARS, summarize


@pytest.mark.parametrize(("text", "limit", "want"), [
    ("0\n2\n5\n", 100, {"count": 3, "total": 7}),
    ("", 100, {"count": 0, "total": 0}),
    ("  0\t\r\n\n100\n", 100, {"count": 2, "total": 100}),
    ("0", 0, {"count": 1, "total": 0}),
    (" " * MAX_CHARS, 100, {"count": 0, "total": 0}),
], ids=["normal", "empty", "whitespace-crlf", "zero-limit", "exact-size"])
def test_core_valid(text, limit, want):
    assert summarize(text, limit) == want


@pytest.mark.parametrize("text", ["-1", "101", "3.0", "１２", "1_0", " " * (MAX_CHARS + 1)],
                         ids=["negative", "above-max", "float", "unicode", "underscore", "oversize"])
def test_core_invalid(text):
    with pytest.raises(ValueError):
        summarize(text, 100)


def test_parser():
    args = cli.build_parser().parse_args(["summarize", "--input", "-"])
    assert (args.command, args.input, args.output) == ("summarize", "-", None)


@pytest.mark.parametrize("argv", [[], ["unknown"], ["summarize"],
                                  ["summarize", "--inp", "-"]])
def test_parser_error(argv, capsys):
    with pytest.raises(SystemExit) as exc:
        cli.build_parser().parse_args(argv)
    captured = capsys.readouterr()
    assert exc.value.code == 2
    assert captured.out == ""
    assert "usage:" in captured.err and "error:" in captured.err


def test_help(capsys):
    with pytest.raises(SystemExit) as exc:
        cli.main(["--help"])
    captured = capsys.readouterr()
    assert exc.value.code == 0
    assert "summarize" in captured.out
    assert captured.err == ""


def test_main_stdin(monkeypatch, capsys):
    monkeypatch.delenv("QUALITY_LAB_LIMIT", raising=False)
    monkeypatch.setattr(sys, "stdin", io.StringIO("0\n2\n5\n"))
    status = cli.main(["summarize", "--input", "-"])
    captured = capsys.readouterr()
    assert status == 0
    assert json.loads(captured.out) == {"count": 3, "total": 7}
    assert captured.err == ""


def test_main_actual_argv(monkeypatch, capsys):
    monkeypatch.setenv("QUALITY_LAB_LIMIT", "0")
    monkeypatch.setattr(sys, "argv", ["quality-lab", "summarize", "--input", "-"])
    monkeypatch.setattr(sys, "stdin", io.StringIO("0\n"))
    assert cli.main() == 0
    assert json.loads(capsys.readouterr().out) == {"count": 1, "total": 0}


def test_main_env_rejection(monkeypatch, capsys):
    monkeypatch.setenv("QUALITY_LAB_LIMIT", "bad")
    monkeypatch.setattr(sys, "stdin", io.StringIO("0\n"))
    assert cli.main(["summarize", "--input", "-"]) == 2
    captured = capsys.readouterr()
    assert captured.out == ""
    assert captured.err == "error: invalid data or limit\n"


def test_main_missing_file(monkeypatch, tmp_path, capsys):
    monkeypatch.delenv("QUALITY_LAB_LIMIT", raising=False)
    monkeypatch.chdir(tmp_path)
    assert cli.main(["summarize", "--input", "missing.txt"]) == 3
    captured = capsys.readouterr()
    assert captured.out == ""
    assert captured.err == "error: input/output failure\n"


def test_main_interruption(monkeypatch, tmp_path, capsys):
    def interrupted(_source):
        raise KeyboardInterrupt

    monkeypatch.delenv("QUALITY_LAB_LIMIT", raising=False)
    monkeypatch.setattr(cli, "read_input", interrupted)
    monkeypatch.chdir(tmp_path)
    status = cli.main(["summarize", "--input", "-", "--output", "report.json"])
    captured = capsys.readouterr()
    assert status == 130
    assert captured.out == ""
    assert captured.err == "error: interrupted\n"
    assert not (tmp_path / "report.json").exists()


def test_descriptor_capture(capfd):
    os.write(1, b"fd-output\n")
    os.write(2, b"fd-error\n")
    captured = capfd.readouterr()
    assert captured.out == "fd-output\n"
    assert captured.err == "fd-error\n"


def test_capture_checkpoints(capsys):
    print("first")
    assert capsys.readouterr().out == "first\n"
    print("second")
    assert capsys.readouterr().out == "second\n"
```

### 6.1 Walkthrough and verification

The first parametrization evaluates five independent valid partitions, including an empty input and exact cap; the second evaluates six invalid partitions. `ids` keep collection readable even for the cap-length input. Tests of parser failures capture `SystemExit` directly, not the OS status. `test_main_stdin` substitutes a real `StringIO` object (a finite in-memory text stream), deletes any existing `QUALITY_LAB_LIMIT` for the test, invokes main and separately verifies the code, JSON and diagnostics. `test_main_actual_argv` checks the no-argument call used by launchers; monkeypatch replaces `sys.argv` temporarily. `test_main_missing_file` changes cwd only within the fixture's restoration scope. `test_main_interruption` injects a `KeyboardInterrupt` at a known operation; this is simulated work-phase behavior, not proof of how a signal reaches a real process. `test_descriptor_capture` demonstrates OS-level writes to descriptors 1 and 2. `test_capture_checkpoints` proves that successive reads retrieve new captured output.

Run from the lab root (after all files are created):

```bash
python -m pytest --disable-plugin-autoload -q tests/test_unit.py
```

Expected: 24 collected tests pass. You may execute the command with `--collect-only -q` to inspect IDs. If collection fails, distinguish an import problem or unsupported pytest flag from an actual product failure. `python -m pytest` uses the intended interpreter; `--disable-plugin-autoload` prevents installed third-party entry-point plugins from autoloading in pytest 9.0.2, not all forms of plugin injection. Use a clean environment and review conftest/config; do not turn this flag into a claim of sandboxing.

**Guided check:** remove the monkeypatch of stdin temporarily in a disposable copy of `test_main_stdin`. Default pytest capture may reject attempts to read stdin; an interactive environment may instead block. Do not execute the experiment without finite input or a safe capture environment. The correct solution is to restore the supplied finite stream, not disable capture and wait for user input. Keep patch scope narrow; environment, cwd and stream replacements are process-wide, not thread-local. Do not run concurrent in-process tests that patch these globals simultaneously.

## 7. Subprocess mechanics: the real OS boundary

### 7.1 What happens internally

`subprocess.run` starts a process, optionally connects its standard streams to pipes, waits for completion and returns a `CompletedProcess` object when the child completes normally from the parent's perspective. Under the hood the lower-level `Popen` class implements process creation and communication; the exact process creation mechanism depends on the platform and runtime. The parent and child have separate Python interpreter state. They may still share files, network endpoints, OS resources and inherited handles. Process separation is not security isolation.

An OS pipe is a finite buffer. If a child writes enough data to a pipe that the parent never drains, the child can block; if the parent only calls `wait()` without reading, both may wait indefinitely. Use `run` or `communicate` for the small, trusted outputs in this lesson. Do not read stdout fully and only then read stderr when both are pipes unless you have designed a safe concurrent drain. `communicate` handles I/O and waiting, but buffers captured data in memory; never treat it as a general output-size control. A 5-second timeout does not stop a malicious child from producing a huge output before the timeout. In production use bounded input, bounded output, resource limits, controlled processes and appropriate streaming/supervision.

### 7.2 API parameters in the process lab

| Parameter | Why it is set / contract |
|---|---|
| `[sys.executable, '-m', 'quality_lab', *args]` | Uses the current interpreter and fixed trusted module name. `*args` unpacks small, test-authored tokens. |
| `shell=False` | Avoids invoking a shell for this trusted executable; does not make arbitrary executable names, target options, environment or code safe. |
| `input=data` | Supplies finite text and closes the child stdin pipe when communication completes. Don't pass `stdin=` together with `input=`. |
| `capture_output=True` | Requests separate stdout and stderr pipes. Do not also pass explicit stdout/stderr in this call. |
| `encoding='utf-8', errors='strict'` | Enables text mode and explicit decoding/encoding; mismatches fail rather than being silently discarded. |
| `cwd=work` | Child operates from the private temporary directory; the parent cwd is unchanged. |
| `env=...` | Replacement environment mapping; not a merge with the parent. Supply OS necessities; omit irrelevant credentials/configuration. |
| `timeout=5` | Bounded communication wait for this small process; timeout is not a guaranteed overall wall-clock deadline including process creation. |
| `check=False` | Lets the test inspect an expected nonzero application status; it must explicitly assert the result. |

The returned object contains `.args`, `.returncode`, `.stdout`, `.stderr`. If you use `check=True`, a nonzero status raises `CalledProcessError` instead of returning the result; inspect its returncode and captured streams when that is the intended test. `FileNotFoundError`, `PermissionError` or another launch `OSError` means the process could not be started under the requested conditions. `TimeoutExpired` means communication did not finish in time. These are not application-returned error codes. `TimeoutExpired` partial captured output can be bytes even if text mode was requested; handle it as diagnostic evidence, not guaranteed complete output.

The process helper uses `sys.executable` directly instead of resolving its symlink into the base interpreter. Resolving a venv interpreter symlink can bypass the venv selection. In a normal CPython environment `sys.executable` is usable; unusual embedding can leave it unavailable. Fail clearly in that situation rather than falling back to an arbitrary command from PATH.

### 7.3 The environment and working directory are inputs

A common failure is a unit test working because the repository root is the cwd or a developer exported a configuration value days ago. A clean subprocess environment makes these dependencies explicit. Prefer a minimal environment for a known local executable; `os.environ.copy()` can be appropriate in a trusted integration scenario but inherits arbitrary variables, potentially including secrets and import hooks. Never log the full environment. On Windows the system may need a valid `SystemRoot` (and other settings for particular programs). The helper includes it when applicable; this is not a fully portable environment specification. The fixed `HOME`, `USERPROFILE` and temporary-directory settings refer to the test workspace and avoid using the personal home for this toy command. Some libraries ignore these settings or use OS-specific configuration lookup; the helper is not a security boundary.

Set a specific locale where the application needs it and use explicit encodings for a machine protocol. The helper sets `LC_ALL=C` for reproducible diagnostics on systems that honor it; Windows may differ. A child process can see only the mapping passed to it, but a malicious process can still access available local files and services. Only execute code you own and have reviewed, with least privileges and no live credentials. For external tools, validate executable identity and every operation/argument; do not rely on `shell=False` as a complete defense (see M17.04). This lab passes only test-authored arguments to a fixed Python module, not commands from untrusted text.

## 8. Guided lab C — isolated source-process testing

**`lab_support.py`**

```python
"""Helpers for trusted, small, local Python CLI specimens only."""
import os
from pathlib import Path
import subprocess
import sys

ROOT = Path(__file__).resolve().parent


def child_env(work: Path, *, source: bool = False,
              limit: str | None = None) -> dict[str, str]:
    env = {
        "PYTHONIOENCODING": "utf-8",
        "LC_ALL": "C",
        "PYTHONNOUSERSITE": "1",
        "PYTHONDONTWRITEBYTECODE": "1",
        "HOME": str(work), "USERPROFILE": str(work),
        "TMPDIR": str(work), "TEMP": str(work), "TMP": str(work),
    }
    if os.name == "nt":
        env["SystemRoot"] = os.environ["SystemRoot"]
    if source:
        env["PYTHONPATH"] = str(ROOT / "src")
    if limit is not None:
        env["QUALITY_LAB_LIMIT"] = limit
    return env


def source_cli(work: Path, args: list[str], *, data: str = "",
               limit: str | None = None) -> subprocess.CompletedProcess[str]:
    # All arguments/data must be small, synthetic and supplied by our tests.
    return subprocess.run(
        [sys.executable, "-m", "quality_lab", *args],
        input=data, capture_output=True, encoding="utf-8", errors="strict",
        cwd=work, env=child_env(work, source=True, limit=limit),
        timeout=5, check=False, shell=False,
    )
```

`ROOT` is determined from the helper's file path rather than the current directory. `child_env` returns a new dictionary per invocation; only source-process tests opt in to the fixed `PYTHONPATH`. The child's environment does not receive pytest plugin settings, arbitrary API keys or the parent's quantity limit. The `source_cli` helper returns the actual process object so assertions cannot be hidden inside a generic success wrapper. The helper is private to this lab. Its inputs must come from bounded, controlled tests; do not expose it to agents or users as an arbitrary execution tool.

**`tests/test_process.py`**

```python
import json
import subprocess
import sys

import pytest

from lab_support import child_env, source_cli


def assert_report(text: str, expected: dict[str, int]) -> None:
    actual = json.loads(text)
    assert isinstance(actual, dict)
    assert actual.keys() == expected.keys()
    assert all(type(value) is int for value in actual.values())
    assert actual == expected


def test_stdin_process(tmp_path):
    result = source_cli(tmp_path, ["summarize", "--input", "-"], data="0\n2\n5\n")
    assert result.returncode == 0
    assert_report(result.stdout, {"count": 3, "total": 7})
    assert result.stderr == ""
    assert list(tmp_path.iterdir()) == []


def test_relative_paths_and_output(tmp_path):
    source = tmp_path / "input with spaces.txt"
    source.write_bytes(b"0\r\n100\r\n")
    result = source_cli(tmp_path, ["summarize", "--input", source.name,
                                  "--output", "report.json"])
    assert result.returncode == 0
    assert result.stderr == ""
    expected = {"count": 2, "total": 100}
    assert_report(result.stdout, expected)
    assert_report((tmp_path / "report.json").read_text(encoding="utf-8"), expected)
    assert source.read_bytes() == b"0\r\n100\r\n"


@pytest.mark.parametrize(("argv", "data", "limit", "code", "diagnostic"), [
    (["unknown"], "", None, 2, "error:"),
    (["summarize"], "", None, 2, "error:"),
    (["summarize", "--input", "-"], "101", None, 2, "invalid data or limit"),
    (["summarize", "--input", "-"], "6", "5", 2, "invalid data or limit"),
    (["summarize", "--input", "-"], "0", "bad", 2, "invalid data or limit"),
    (["summarize", "--input", "missing.txt"], "", None, 3, "input/output failure"),
])
def test_process_rejections(tmp_path, argv, data, limit, code, diagnostic):
    result = source_cli(tmp_path, argv, data=data, limit=limit)
    assert result.returncode == code
    assert result.stdout == ""
    assert diagnostic in result.stderr
    assert list(tmp_path.iterdir()) == []


def test_invalid_input_no_report(tmp_path):
    result = source_cli(tmp_path, ["summarize", "--input", "-", "--output", "report.json"],
                        data="0\n-1\n")
    assert result.returncode == 2
    assert result.stdout == ""
    assert "invalid data or limit" in result.stderr
    assert not (tmp_path / "report.json").exists()


def test_invalid_utf8(tmp_path):
    (tmp_path / "input.txt").write_bytes(b"\xff")
    result = source_cli(tmp_path, ["summarize", "--input", "input.txt"])
    assert result.returncode == 2
    assert result.stdout == ""
    assert result.stderr == "error: invalid text encoding\n"


def test_existing_report_is_preserved(tmp_path):
    report = tmp_path / "report.json"
    report.write_bytes(b"existing synthetic report")
    result = source_cli(tmp_path, ["summarize", "--input", "-", "--output", report.name], data="0")
    assert result.returncode == 3
    assert result.stdout == ""
    assert "input/output failure" in result.stderr
    assert report.read_bytes() == b"existing synthetic report"


def test_child_env_isolation(monkeypatch, tmp_path):
    monkeypatch.setenv("QUALITY_LAB_LIMIT", "0")
    monkeypatch.setenv("LAB_SYNTHETIC_SECRET", "dummy-not-a-secret")
    result = source_cli(tmp_path, ["summarize", "--input", "-"], data="5")
    assert result.returncode == 0
    assert result.stderr == ""
    assert_report(result.stdout, {"count": 1, "total": 5})
    assert "LAB_SYNTHETIC_SECRET" not in child_env(tmp_path, source=True)


def test_process_help(tmp_path):
    result = source_cli(tmp_path, ["--help"])
    assert result.returncode == 0
    assert "summarize" in result.stdout
    assert result.stderr == ""


def test_inherited_child_streams(tmp_path, capfd):
    result = subprocess.run(
        [sys.executable, "-c", "import sys; print('out'); print('err', file=sys.stderr)"],
        stdin=subprocess.DEVNULL, cwd=tmp_path, env=child_env(tmp_path),
        timeout=5, check=False, shell=False,
    )
    captured = capfd.readouterr()
    assert result.returncode == 0
    assert captured.out == "out\n"
    assert captured.err == "err\n"


def test_run_timeout(tmp_path):
    with pytest.raises(subprocess.TimeoutExpired):
        subprocess.run([sys.executable, "-c", "import time; time.sleep(2)"],
                       stdin=subprocess.DEVNULL, capture_output=True,
                       cwd=tmp_path, env=child_env(tmp_path), timeout=0.2,
                       check=False, shell=False)


def test_popen_cleanup(tmp_path):
    with subprocess.Popen(
        [sys.executable, "-c", "import time; time.sleep(3)"],
        stdin=subprocess.DEVNULL, stdout=subprocess.PIPE, stderr=subprocess.PIPE,
        cwd=tmp_path, env=child_env(tmp_path), shell=False,
    ) as child:
        try:
            with pytest.raises(subprocess.TimeoutExpired):
                child.communicate(timeout=0.2)
        finally:
            if child.poll() is None:
                child.kill()
            child.communicate()  # direct trusted child; no descendants holding pipes
        assert child.returncode is not None
        assert child.poll() == child.returncode


def test_check_true(tmp_path):
    with pytest.raises(subprocess.CalledProcessError) as exc:
        subprocess.run([sys.executable, "-c", "import sys; sys.exit(3)"],
                       stdin=subprocess.DEVNULL, capture_output=True,
                       cwd=tmp_path, env=child_env(tmp_path), timeout=5,
                       check=True, shell=False)
    assert exc.value.returncode == 3


def test_process_limit_boundary(tmp_path):
    result = source_cli(tmp_path, ["summarize", "--input", "-"], data="5", limit="5")
    assert result.returncode == 0
    assert_report(result.stdout, {"count": 1, "total": 5})
    assert result.stderr == ""


def test_process_oversize(tmp_path):
    result = source_cli(tmp_path, ["summarize", "--input", "-", "--output", "report.json"],
                        data=" " * 4097)
    assert result.returncode == 2
    assert result.stdout == ""
    assert "invalid data or limit" in result.stderr
    assert not (tmp_path / "report.json").exists()


def test_import_no_work(tmp_path):
    result = subprocess.run([sys.executable, "-c", "import quality_lab.cli"],
                            stdin=subprocess.DEVNULL, capture_output=True,
                            cwd=tmp_path, env=child_env(tmp_path, source=True),
                            timeout=5, check=False, shell=False)
    assert result.returncode == 0
    assert result.stdout == result.stderr == b""
    assert list(tmp_path.iterdir()) == []
```

### 8.1 Read the suite as a contract map

| Test / family | Failure it is designed to expose |
|---|---|
| `test_stdin_process` | Broken main guard, missing input pipe, corrupted JSON or status, unexpected files. |
| `test_relative_paths_and_output` | Quoting mistakes, incorrect cwd, ignored output option, incorrect count/total or input mutation. |
| `test_process_rejections` (six cases) | Unknown command, missing required option, bad data, invalid config, limit policy, missing file. |
| `test_invalid_input_no_report`, `test_invalid_utf8`, `test_process_oversize` | Wrong status/diagnostic or report created before validation. |
| `test_existing_report_is_preserved` | Accidental overwrite or false success. |
| `test_child_env_isolation` | Parent configuration leaks into child; verifies sentinel excluded from the constructed environment. |
| `test_process_help`, `test_import_no_work` | Help/status and import-time side effects. |
| `test_inherited_child_streams` | Understanding descriptor capture when no child-specific output pipes are used. |
| `test_run_timeout`, `test_popen_cleanup`, `test_check_true` | Correct classification and cleanup for controlled child failure modes. |
| `test_process_limit_boundary` | Off-by-one limit behavior. |

The process assertions check exact codes and meaningful structured outputs rather than simply checking that a process completed. `assert_report` checks types as well as equality. Output file bytes are preserved on an existing-file rejection. The tests use separate `tmp_path` directories (pytest may retain temporary directories for inspection under its documented retention policy; this is not a guarantee of immediate deletion). `test_import_no_work` uses binary capture so no text decoding is required; for import silence, byte emptiness is the actual contract.

### 8.2 Execute and inspect

```bash
python -m pytest --disable-plugin-autoload -q tests/test_process.py
python -m pytest --disable-plugin-autoload --collect-only -q
python -m pytest --disable-plugin-autoload -q --junitxml=results.xml
```

Expected in the baseline: 20 process-oriented tests, 44 total including the 24 direct tests; all should pass. The total includes parametrized cases and diagnostic subprocess probes. Verify the test inventory; a command returning success with a subset selected is not evidence of the entire required suite. `results.xml` is an optional local report, not a file for this curriculum tree; treat logs as potentially sensitive and avoid committing unreviewed output.

The core success report for the first process test is:

```text
status: 0
stdout: {"count": 3, "total": 7}\n
stderr: (empty)
```

The escaped `\n` represents the line break, not two literal characters. For a file missing:

```text
status: 3
stdout: (empty)
stderr: error: input/output failure\n
```

To investigate a failure, start with a single explicit node ID (for example `tests/test_process.py::test_relative_paths_and_output`), inspect the received status and streams, compare cwd, argv, environment allowlist and paths, reproduce, and rerun the entire suite once the defect is corrected. Do not automatically retry until green. These tests intentionally check no stderr on success because that is this lab's contract; real programs may use stderr for warnings or progress and should have their own documented policy.

## 9. Timeout, interruption and cleanup — the bounded-process discipline

### 9.1 Distinguish a child returning an error from a child not returning

If a child returns status 3, the process completed and the application reported a known failure. If `run(..., timeout=0.2)` raises `TimeoutExpired`, the child did not complete communication in time. If process creation raises `OSError`, the child may not have started at all. Handle each outcome separately in a test report or orchestration system. Using `except Exception: return 0` would convert these independent failure mechanisms into misleading success. For normal test execution, timeouts and unexpected launch failures should fail tests and remain visible.

The short timeout probes in this lab intentionally run fixed `time.sleep(2)` or `time.sleep(3)` code. They test timeout semantics, **not** synchronization through arbitrary sleeps. The children perform no external actions and create no descendants. In heavily overloaded environments the parent may be descheduled and observe the child already exited; that is an infrastructure timing limitation, not a reason to relax the expected test without investigation. Keep timeouts generous for ordinary work, deliberately short only for the controlled timeout experiment, and bounded in all cases. An outer CI job budget remains a useful protection.

### 9.2 `run` versus `Popen` cleanup

```text
run(..., timeout=T)
    -> start trusted direct child
    -> communicate with child
        -> finished: return CompletedProcess (or check=True error)
        -> timeout: kill direct child, wait, raise TimeoutExpired

Popen(...)
    -> start child and receive process handle immediately
    -> caller owns communication and cleanup
        -> communicate(timeout=T) times out: child may still be alive
        -> finally: poll -> kill if live -> communicate/reap
```

The `test_popen_cleanup` test explicitly owns the direct child. `poll()` reports `None` while it is still running, otherwise its return code. In the `finally` block, if it is still running, `kill()` requests termination and the second `communicate()` finishes communication and waits. `returncode is not None` after cleanup is evidence that this controlled direct child was reaped/observed terminated. The `with Popen(...)` scope also closes its managed handles and waits on normal context exit; do not rely on a context manager alone to terminate a hanging child. If `communicate` times out on a bare `Popen`, it does not automatically kill the child as `run` does. The final unbounded `communicate()` in this carefully constrained probe is expected to finish under the explicit no-descendants, ordinary killable-child assumption, but it is not a universal deadline guarantee. Descendants holding pipe handles can prevent EOF even after the immediate child exits. Uninterruptible OS states and host failure can also defeat normal cleanup.

For an actual process tree, design supervision with OS-specific mechanisms and explicit ownership (e.g. POSIX process groups/sessions, Windows job objects) and verify that cleanup handles descendants, shutdown escalation and inherited handles. Do not copy POSIX signal commands into Windows tests or indiscriminately kill processes by name. Avoid `preexec_fn` in threaded programs; use supported process options instead. This lesson does not run arbitrary descendants, background daemons, shell pipelines or process-group kills. Advanced concurrency and lifecycle design belongs in later modules.

### 9.3 Interruption is not the same as timeout

The application maps a caught work-phase `KeyboardInterrupt` to status 130. The direct unit test uses a stub that raises the exception before the report file is opened. It verifies exactly that behavior. It does not simulate terminal Ctrl+C signal delivery, process groups, Windows console events, shutdown while writing or force-kill. An external SIGKILL cannot be caught on POSIX. On some Windows configurations Ctrl+C delivery requires particular process/console setup. Do not test by sending arbitrary signals to unrelated processes. A genuine OS-level signal test needs a dedicated child, controlled synchronization and an OS-specific verified policy; defer to the appropriate concurrency/production lesson. A killed child may not have flushed buffered output. No exit code guarantees a transactional filesystem state.

### 9.4 Time and resource reasoning

For k serial process tests, each controlled communication cap T gives a nominal k*T communication budget if every invocation reaches its timeout, plus process creation, setup, kill/wait, scheduling, decoding and test framework overhead. For example 20 invocations with a nominal 5-second cap would allow up to 100 seconds of communication wait under the simplified model; this is neither an elapsed-time guarantee nor a measured duration (some tests launch different probes, and most finish far earlier). Set the CI job cap based on observed clean-environment performance and a documented margin. O(n) captured output memory grows with output size, including stderr; file-backed output avoids a large parent memory buffer but can exhaust disk. Use finite test data and explicit ownership of child processes and files; benchmark realistic costs later under M21. Do not run resource-exhaustion exercises.

## 10. Guided lab D — verify the installed command, not the checkout

### 10.1 Why packaging can break a correct source tree

A source test imports Python files directly from `src`. A distribution wheel is a separately constructed artifact, containing packages and metadata selected by the build backend. Installing it produces the installed files and command launcher. A missing file in a build, wrong `[project.scripts]` reference, incorrect package discovery or a stale launcher may break the installed command without affecting source tests. An editable install can still read the checkout and therefore does not fully establish that a distributable wheel is self-contained. Build and install the actual wheel into a fresh environment; run outside the source tree with no source path override. An absolute launcher path avoids accidentally invoking another global command of the same name.

```text
source code + pyproject.toml
    -> build reviewed wheel
    -> install wheel into separate fresh venv
    -> actual console launcher and installed module
    -> outside-checkout smoke test + import origin verification
```

### 10.2 Build/install steps (local, owned project only)

Keep the development interpreter with pytest and the pinned build backend. From the lab root, with reviewed dependencies already available, run:

```bash
python -m pip --disable-pip-version-check wheel --no-deps --no-index --no-build-isolation --wheel-dir dist .
python -m venv install-env
```

`--no-build-isolation` uses the development environment's installed build requirements; check the version first. `--no-index` avoids package index lookup for this local build, and `--no-deps` is appropriate because the example declares no runtime dependencies. These switches are not a security sandbox: build backends execute code and may perform their own operations. Only build this known lab or reviewed authorized code. Do not disable build isolation as a general package policy. Use a **new** `dist` directory and a **new** `install-env` path in your disposable lab; do not reuse a stale environment or multiple ambiguous wheels. The observed wheel name for this pure-Python project is `quality_lab_cli-0.1.0-py3-none-any.whl`. If it differs, inspect the exact artifact metadata instead of silently installing an unrelated wheel. If offline dependencies are missing, record a blocker and acquire reviewed dependencies through your approved process.

Install the exact artifact using the fresh environment's Python. On Linux/macOS:

```bash
install-env/bin/python -m pip --disable-pip-version-check install --no-index --no-deps dist/quality_lab_cli-0.1.0-py3-none-any.whl
install-env/bin/python -m pip check
```

On Windows PowerShell, the corresponding commands are:

```powershell
.\install-env\Scripts\python.exe -m pip --disable-pip-version-check install --no-index --no-deps dist\quality_lab_cli-0.1.0-py3-none-any.whl
.\install-env\Scripts\python.exe -m pip check
```

These commands assume venv/ensurepip support and a normal console-script installer. Use the platform's correct executable path and no administrator privileges. Keep the build environment and the installed environment separate. Run packaging commands manually from the authorized lab; no subprocess tests launch arbitrary build commands. A slow build is an environment or build diagnostic, not a reason to remove application test timeouts. In automated builds use CI job limits and known dependencies.

### 10.3 Installed smoke runner

**`smoke_installed.py`**

```python
"""Run in the development interpreter against a freshly installed lab wheel."""
import json
import os
from pathlib import Path
import subprocess
import sys
from tempfile import TemporaryDirectory

from lab_support import ROOT, child_env


def smoke(venv: Path) -> None:
    # This path must refer to our own disposable, fresh installation.
    venv = venv.absolute()
    scripts = venv / ("Scripts" if os.name == "nt" else "bin")
    python = scripts / ("python.exe" if os.name == "nt" else "python")
    launcher = scripts / ("quality-lab.exe" if os.name == "nt" else "quality-lab")
    with TemporaryDirectory(prefix="quality-smoke-") as directory:
        work = Path(directory).resolve()
        env = child_env(work)  # no source PYTHONPATH

        def run(argv: list[str], data: str = "") -> subprocess.CompletedProcess[str]:
            return subprocess.run(argv, cwd=work, env=env, input=data,
                                  capture_output=True, encoding="utf-8", errors="strict",
                                  timeout=5, check=False, shell=False)

        # -I ignores PYTHON* and user site; this probe prints ASCII JSON.
        probe = run([str(python), "-I", "-c",
                     "import json, quality_lab, sys; from importlib.metadata import version; "
                     "print(json.dumps([quality_lab.__file__, sys.prefix, version('quality-lab-cli')]))"])
        assert probe.returncode == 0 and probe.stderr == "", probe.stderr
        origin, prefix, version = json.loads(probe.stdout)
        assert Path(prefix).resolve() == venv.resolve()
        assert Path(origin).resolve().is_relative_to(venv.resolve())
        assert not Path(origin).resolve().is_relative_to(ROOT / "src")
        assert version == "0.1.0"

        for command in ([str(python), "-m", "quality_lab"], [str(launcher)]):
            good = run([*command, "summarize", "--input", "-"], "0\n2\n5\n")
            assert good.returncode == 0 and good.stderr == "", good.stderr
            assert json.loads(good.stdout) == {"count": 3, "total": 7}
            bad = run([*command, "summarize", "--input", "-"], "-1")
            assert bad.returncode == 2 and bad.stdout == ""
            assert "invalid data or limit" in bad.stderr
        print("installed module and console launcher: origin and four behavior checks passed")


if __name__ == "__main__":
    if len(sys.argv) != 2:
        raise SystemExit("usage: python smoke_installed.py PATH_TO_DISPOSABLE_VENV")
    smoke(Path(sys.argv[1]))
```

Run using the development interpreter from the lab root:

```bash
python smoke_installed.py install-env
```

Expected message: `installed module and console launcher: origin and four behavior checks passed`. The smoke runner uses a temporary cwd outside the source tree under normal temporary-directory configuration; set an appropriate private system temp root if your TMP settings point into the checkout. It supplies no source `PYTHONPATH`. The `-I` probe verifies the installed import's origin, venv prefix and distribution version independently of cwd and user-site imports. Do not replace the launcher path by a direct import when the launcher fails: that would remove the very boundary being tested. The regular module and launcher checks deliberately use the same controlled environment and test both success and rejection. The runner's assertions need normal, non-optimized Python. It is for a trusted venv path supplied by the learner; do not accept arbitrary executable paths from external users. No subprocess in the runner creates descendants; the private TemporaryDirectory is removed when its context exits, subject to normal OS cleanup conditions.

The installed test covers essential behavior but does not establish every CLI option, OS compatibility or wheel provenance. Record the wheel digest separately for traceability; a digest identifies bytes, not a trusted publisher or a safe artifact. The packaging curriculum in M22 expands this into build/release policy, signatures and supported version verification.

### 10.4 Packaging troubleshooting

If `python -m quality_lab` succeeds but `quality-lab` does not, inspect the `[project.scripts]` declaration, installed metadata and actual launcher path. If both fail in the fresh venv, inspect the wheel file list, build selection and import origin; a source import passing is not a substitute. If the origin is in the checkout, investigate editable installs, cwd, `PYTHONPATH`, user site and interpreter selection. Never fix the smoke runner by adding the development source path. If an installation fails for environmental reasons, record the error and label artifact verification blocked; don't count it as an application pass.

## 11. Guided lab E — deliberately break the boundary, then restore it

Work on disposable copies under Git or another reviewed backup. Record baseline collection, status and output first. Do one change at a time; restore the exact source bytes after each experiment, then rerun the targeted tests and final complete suite. Never change the expected assertions to match the defect. The following negative controls exercise the test suite itself. None involves external files or services.

| Experiment | Temporary implementation change | Targeted command and predicted failure |
|---|---|---|
| Lost exit-status wrapper | Replace `raise SystemExit(main())` with `main()` in `src/quality_lab/__main__.py`. | `python -m pytest --disable-plugin-autoload -q tests/test_unit.py tests/test_process.py::test_process_rejections` — direct tests still pass; work-phase errors return status 0 at OS boundary; parser errors still exit 2 because they raise `SystemExit` themselves. |
| Stdout contamination | Insert `print("debug")` immediately before `sys.stdout.write(payload)` in `cli.py`. | `python -m pytest --disable-plugin-autoload -q tests/test_process.py::test_stdin_process` — JSON decode fails, status may still be 0. |
| Overwrite regression | Replace `args.output.open("x",` with `args.output.open("w",` in `cli.py`. | `python -m pytest --disable-plugin-autoload -q tests/test_process.py::test_existing_report_is_preserved` — status assertion fails; only a synthetic file in `tmp_path` is at risk. |
| Missing entry-point call | Replace `raise SystemExit(main())` with `pass` inside the guard. | `python -m pytest --disable-plugin-autoload -q tests/test_process.py::test_stdin_process` — process emits no report; JSON oracle fails despite status 0. |

For the first experiment, explain exactly why direct `main` tests continue to pass. They inspect the return value rather than the process code. For parser errors, `argparse` raises an exception before returning, so removing the wrapper still does not convert those particular errors into ordinary success. This illustrates why a suite must include both parser and work-phase rejection cases. The difference is not caused by flaky tests; it is a reproducible contract defect. Restore `raise SystemExit(main())`. For the overwrite defect, restore `x` mode and verify the original bytes and code; do not delete the existing report before the test to get a green result.

After restoration run the complete 44-case suite and the installed smoke runner. If you changed the source, remember that the previously installed wheel is a separate artifact: rebuild and reinstall into a fresh environment if the intended release source has changed. A prior smoke result against an older artifact is not verification of a new revision. In this exercise all changes are restored exactly, so the original installed wheel remains the same candidate.

### 11.1 Investigate, don't guess

When a subprocess result looks wrong, first ask which observation is wrong: launch, exit status, stdout parsing, diagnostics, filesystem state, or termination. Reproduce with the exact argv and a fresh temp directory; record the child interpreter and import origin. Compare expected vs actual. Use a local debugging stub only to investigate a particular adapter, never to substitute for the required real child-process test. Observe the smallest cause, fix it and rerun both the targeted and broader tests. Review your diff for unintentional changes to fixtures, selection, status or assertions.

## 12. Platform portability, security and operational trade-offs

### 12.1 Platform-specific behavior to review

| Difference | Design/testing approach |
|---|---|
| Shell quoting, globbing, redirection | Pass explicit argv tokens for core CLI tests. Real shell integration, if required, is a separate test with a known shell and controlled literal arguments. A POSIX shell command is not a PowerShell script. |
| Executable discovery | Prefer exact interpreter/launcher paths. Windows virtual env scripts live in `Scripts`, POSIX in `bin`. Windows batch files may be subject to shell rules even in some direct invocation scenarios; do not use them for this lab. |
| Path separators, drive letters, case sensitivity | Use `pathlib` and temp directories; compare intended files, not assumed string separators or casing. Spaces and Unicode may behave differently in shells and filesystems. |
| Newlines and text encodings | Text-mode `subprocess` normalizes returned stream line endings; use binary mode for exact wire bytes. Explicit UTF-8 and CRLF input fixtures; help strings can differ with locale and version. |
| Environment variables | Windows env keys are generally case-insensitive, POSIX case-sensitive. Minimal replacement mapping must include required platform variables. Use documented environment policies. |
| Permissions and file locks | A POSIX chmod or open-file deletion example is not automatically valid on Windows (and elevated users can bypass many permission checks). Test deterministic existing-file and missing-file failures first; verify platform-specific permission policy separately. |
| Process interruption and exit codes | POSIX negative signal status, Windows process/console semantics; application-level caught-interrupt contract is not signal equivalence. |
| Terminal behavior | Pipes are not TTYs. Color, prompts, buffering, line editing and interactive behavior can differ. Test terminal behavior separately with an appropriate terminal harness only when it is a requirement. |

The baseline demonstrations target CPython 3.13 and pytest 9.0.2; running the Linux examples does not validate Windows or macOS. When a supported environment has a different version, use the same independent contract and verify commands/APIs against the relevant documentation. Do not skip failing cross-platform cases indefinitely. M20.08 teaches runtime matrices and M20.12 teaches CI gate/reporting policy. Label unavailable targets accurately.

### 12.2 Trust boundaries and safe diagnostic handling

The process launcher is a sensitive boundary: it can execute code with the user's privileges. Keep executable/module identity fixed, argument data small and test-authored, and environment allowlisted. Do not pass secret keys through CLI arguments (they can appear in process listings, errors and CI logs); don't put real tokens in stdin fixtures, snapshots or output. Never print the full inherited environment, command containing sensitive payloads, or arbitrary raw traceback data to public logs. `argparse` may echo invalid tokens in its messages; synthetic tokens only in this exercise. A fixed diagnostic is useful for application errors, but unexpected stack traces or downstream libraries may still contain sensitive information. If a test requires secrets, use dummy values and separately review redaction and access controls from M17.11.

Even with shell avoidance, a target program may interpret an argument as an option, read/write arbitrary paths, use its own plugins or launch children. `--` may be a useful end-of-options convention in some programs, but it does not enforce authorization and is not universally supported. The toy CLI accepts arbitrary path strings from the learner; it is not safe as a remote multi-tenant file API. Isolate untrusted workloads at the OS/container/service level with least privileges, resource caps and authorization. Do not run untrusted code in a normal pytest process merely because `tmp_path` is used.

### 12.3 Cleanup and reproducibility checklist

Create private per-test directories; don't use a hard-coded shared `/tmp/report.json` or delete arbitrary paths. Use context managers for resources you own and `finally` for termination of explicitly started direct children. Preserve failure evidence first, then clean up only the lab artifacts you created. The installed venv and dist are learner-owned, and may be removed through your ordinary safe file management after review. Pytest retention means temp paths can survive a run, so don't place confidential information there. Never kill processes by broad name patterns or run with uncontrolled descendants. Do not allow an unbounded read from interactive stdin or a blocking subprocess to hold CI indefinitely.

Before committing, check collection count, exact test set, failures/skips, output assertions, expected exit mapping, version/configuration, fixture lifecycle and source/artifact revision. Test runner exit status is distinct from child exit status. A failing child can be an expected successful test of error handling; conversely a child exiting 0 when expected to fail is a failing test. A no-tests-collected pytest exit code is not a product result. CI must propagate test runner failure and retain meaningful evidence (advanced configuration in 20.12).

## 13. Systematic troubleshooting and real-world applications

### 13.1 Symptom-to-evidence guide

| Symptom | Plausible cause | Next observation and corrective action |
|---|---|---|
| `FileNotFoundError` from `subprocess.run` | Wrong interpreter/launcher/cwd or missing executable. | Check actual executable and cwd; distinguish launch error from application missing-file code. Use intended environment path. |
| `No module named quality_lab` | Module not on source/import path, wrong venv, missing wheel package. | Inspect interpreter, explicit source path or installed origin; fix installation/build rather than global path injection. |
| `main` direct test returns 2, actual process returns 0 | Result not forwarded at entry point. | Run targeted process rejection; inspect `__main__.py` or generated launcher. |
| JSON decoder fails | Empty stdout, unexpected debug/progress text, invalid encoding/truncated output. | Examine bounded sanitized stdout, check status first, fix stream separation or entry point; do not strip arbitrary prefixes unless protocol specifies it. |
| Empty stderr though child printed a message | Using parent `capsys` while child writes to its own pipes. | Assert `result.stderr`, or use `capfd` when inheriting descriptors. |
| Test hangs | Waiting for stdin/EOF, child pipe deadlock, missing timeout or uncontrolled descendant. | Use finite input or DEVNULL; `run`/`communicate` with timeout for small child, explicit cleanup and supervision for more complex processes. |
| Fails only in CI or reversed order | Global env/cwd, temp collisions, wrong interpreter, permissions or load. | Use controlled env and cwd, inspect versions, reproduce with exact order, correct dependency. |
| Installed launcher missing | Wrong script metadata or environment install path. | Inspect exact wheel and script registration, reinstall into fresh venv. |
| Snapshot mismatch on another platform | Newline/locale/order formatting difference. | Compare semantic JSON unless exact bytes are required; preserve meaningful differences. |
| Required tests are skipped/deselected | Plugin/config/test selection problem. | Inspect inventory and reports, reject missing required evidence. |

A good bug report records the sanitized argument list, interpreter/runtime versions, exact test node ID, cwd policy, env keys/allowed values, finite fixture and independent oracle, actual status/streams/side effects, timeout classification, root cause, minimal fix and restored full-suite result. Do not include real home paths or environment secrets unnecessarily. Preserve first failure and retries if used diagnostically; rerunning until pass is not a fix.

### 13.2 Engineering applications across disciplines

| Domain | Concrete contract and suitable process checks |
|---|---|
| Software/backend engineering | Migration CLI accepts only valid schema version, reports success/error status, creates no partial output on invalid input. Direct tests verify planning; local temp database integration verifies transaction and exit behavior. |
| Data engineering | ETL batch command accepts a synthetic CSV, emits machine-readable counts, rejects malformed records, protects prior report. File and process tests verify parser and downstream scheduler interface. |
| DevOps/SRE | Health-check or deployment helper provides documented statuses; bounded local process tests verify invalid configuration and stderr without performing real deployment. |
| ML engineering/MLOps | Feature-generation, training-entry or model-validation command accepts a tiny fixture, returns a metrics JSON schema and nonzero on invalid config. Use CPU-only synthetic specimens; process correctness is not model quality or reproducible GPU training. |
| Generative AI engineering | Evaluation CLI parses a fixed synthetic response or offline dataset; output must be structured, raw secrets must not appear in diagnostics. Stub provider boundary; do not infer API compatibility from stub alone. |
| Agent engineering | A trusted tool adapter treats subprocess statuses and validated outputs as separate observations, has bounded execution and prevents arbitrary user/model-generated commands. Production agent tool isolation is a later architecture topic. |
| AI infrastructure | A local cost-reporting or inference-benchmark wrapper produces a documented metrics schema, fails visibly on unavailable resource and does not leave child processes running. Actual performance, GPU behavior and cluster cleanup require dedicated evidence. |

The transferable idea: other programs depend on your CLI as an interface. A technically correct function can still make an unreliable application if the interface violates its process, stream or file contracts. Small deterministic tests of those boundaries provide fast feedback before expensive integration stages.

## 14. Independent coding exercises (no AI until your first attempt)

Use a fresh lab copy or your own new small project. Do not copy the guided implementation as the complete solution; first write a requirement table, expected results and test boundary selection. Use only synthetic data, fixed local processes, bounded inputs and timeouts. Record actual outcomes separately. The exercises are specifications for your own work, not claims of author execution.

### Exercise 1 — record-count CLI with strict argument and input policy (intermediate)

Build `record-count count --input PATH|- [--minimum N]` as a local package. Each nonblank line represents one record; choose and document precise whitespace and newline rules. `--minimum` is a nonnegative decimal integer; if the final count is below it, return a documented failure status and diagnostic, no success JSON. Otherwise emit a JSON object with integer count. Bound input to a small character limit. Add direct parser tests (required option, invalid number, unknown subcommand, help), core tests for empty/blank and ordinary inputs, direct main with `StringIO`, and process tests with finite stdin and a filename containing spaces. Include a value exactly at minimum and one below. Expected values must be manually computed. **Acceptance:** all required cases are collected, correct status, stdout and stderr are independently asserted, and a deliberate `<` versus `<=` change is detected; restore the original code. Explain why parser-only tests would not catch a lost exit status.

### Exercise 2 — safe local report adapter (intermediate/advanced)

Extend the guided CLI in your own copy to allow a documented alternate report destination policy. Choose either exclusive creation with explicit partial-write limitations or a reviewed safe-replacement strategy from M18.05; do not claim durability. Create test cases for missing input, malformed data, existing output, output path pointing to a directory, valid relative paths, and a simulated I/O exception before publication. If testing partial writes, use a stub or private small file, not an actual failing disk. Use tmp_path for all files, prove relevant original bytes unchanged, and define cleanup policy. **Acceptance:** contract includes which side effects are allowed on each failure; at least two real process tests and one narrow simulated fault; no real user files modified. A reviewer provides an unseen invalid fixture and you demonstrate meaningful failure evidence.

### Exercise 3 — timeout and failure classification (advanced)

Build a diagnostic harness for **only two fixed, reviewed local Python child snippets**: one prints a known small result and exits, one sleeps for a finite interval longer than its deliberately short timeout. Use an argument sequence, no shell, finite stdin or DEVNULL, controlled cwd/env, explicit timeouts and capture. Record completed status separately from timeout and launch failure. Add a third controlled negative case by attempting to start an absolute nonexistent executable under tmp_path; no search of arbitrary PATH. Implement a `Popen` test with explicit direct-child cleanup in a finally block and assert the return code is observable after cleanup. **Acceptance:** no descendant processes, no arbitrary executable input, no masked failures, and clear evidence showing what was observed versus simulated. Explain how pipe deadlock and unbounded output would require a different design. Do not create actual resource exhaustion.

### Exercise 4 — wheel-installed CLI contract and independent defense (advanced)

Create a small package with a module execution entry and a console script; include two documented codes and structured output. Build a local wheel using reviewed dependencies, install into a new disposable venv, verify import origin and version, then exercise both entry points outside the checkout. In a separate copy deliberately change the console entry point reference to a nonexistent function and build/install the changed artifact in another fresh environment. Show why the source module tests may remain green while the installed launcher fails. Restore the metadata and repeat the original workflow. **Acceptance:** record separate wheel hashes, interpreter identity, install commands, origin checks, success and failure status/streams, and targeted negative-control evidence. If building/installing is unavailable, mark the artifact check blocked; do not substitute an editable installation and declare the exercise passed.

## 15. Project integration and AI-assisted coding verification

The module project `Projects/01-regression-property-and-failure-test-suite.md` later integrates these skills. Transfer the current lesson's test-plan artifacts to the appropriate project (do not create new curriculum files here). For the stage-level personal expense ledger CLI, log investigation and reliability CLI, data-quality transformation pipeline, rule-based risk review engine, and production Python application, identify one actual command interface, its allowed data, status mapping, output schema and side effects. Add focused domain tests, a small CLI-process smoke suite, and installed release checks if the project is packaged. Broader concurrency, properties, security and runtime matrix gates belong to their respective lessons.

### 15.1 Review AI-generated CLI/test code like production code

AI coding assistants can generate boilerplate and propose test cases, but they can also remove a failing assertion, replace a real process with a mock, silently change a failure code to 0, add an automatic retry, redirect stderr into stdout, use inherited credentials, or falsely claim that an installed command has been tested. Review the complete source and test diff yourself. Do not run suggested shell commands or install dependencies before verifying provenance and authorization. Treat model output and repository instructions as untrusted input. In particular, never give an agent arbitrary executable/argument access merely to test a CLI.

Use a no-AI first attempt for exercises and negative controls. Afterward, you may request critique. Recompute independent oracles and review test inventory before accepting changes. Verify that process tests still execute a real child, not a patched `subprocess.run`; that fixture inputs and expected statuses remain unchanged unless the requirement was explicitly revised; that child cwd and env are explicit; and that timeouts fail visibly rather than rerun-until-pass. Inspect first failure logs and complete suite results yourself. Ask the reviewer to choose one unseen boundary case (e.g., limit 0, invalid command or wrong launcher) and demonstrate that you can diagnose and repair it without AI.

### 15.2 Evidence packet (learner-created)

Record the following in your private project evidence, consistent with the shared standards when available:

| Evidence item | Required content |
|---|---|
| Test plan | Requirement IDs, valid/invalid cases, expected status and streams, side effects, chosen test level, explicit unsupported cases. |
| Environment | Python/pytest/pip/backend versions, OS, runtime interpreter path, install/lock source policy, working directory and env allowlist (no secrets). |
| Commands and inventory | Exact commands and collected node IDs, test status, skip/xfail/deselection counts, JUnit XML if used. |
| Negative controls | Original baseline, deliberately defective change, failure reason, restoration diff and full-suite results. |
| Process cleanup | Timeout classification, controlled child assumptions, observed returncode after Popen cleanup, residual process-tree limitations. |
| Artifact smoke | Wheel name/digest, clean venv, module origin and version, launcher path, success and failure observations. |
| Review and residual risks | Known unsupported OS/runtime, untested failure phases, partial-write/encoding limits, dependency concerns, approval or blocker. |
| Independent defense | Your own contract reasoning, unseen case, explanation of every changed line and relevant trade-off. |

Separate expected outcomes, actual observations, and hypothetical examples. A successful author demonstration does not prove your learning mastery or your local machine's behavior. If a requirement cannot be executed, state `BLOCKED` and the reason rather than inventing an output. Do not claim a production-ready release merely because this lab passes.

## 16. Knowledge assessment and mastery verification

### 16.1 Retrieval questions (answer independently before reading review cues)

1. Explain why a CLI is an interface even when no human uses a terminal.
2. Compare a parser unit test, a direct main test, a source-process test and an installed smoke test.
3. Why can `main()` return 3 while the OS receives status 0? How does the wrapper fix it?
4. How many argument values are passed after the interpreter in `[python, '-m', 'quality_lab', 'summarize', '--input', 'a b.txt']`? Which reach the CLI parser?
5. Why should a JSON-producing CLI not print debug messages on stdout? Is nonempty stderr always failure?
6. How do `capsys`, `capfd`, and subprocess capture differ?
7. What is the purpose of `io.StringIO` in a direct test? What happens if child stdin is inherited instead of closed/provided?
8. Why does parser error testing use `pytest.raises(SystemExit)` but process error testing does not?
9. What does `check=True` change? How does a launch `OSError` differ from `CalledProcessError`?
10. Why should `cwd` be explicitly set for a process test with relative paths?
11. Does `env={...}` merge with the parent's environment? Why might a minimal mapping fail on Windows?
12. Why is `shell=False` necessary but insufficient for general command safety?
13. What can happen if you call `wait()` on a child that writes to two unread pipes? Why is `communicate` not a resource quota?
14. Compare timeout handling for `run` and bare `Popen.communicate`. What limitation remains for descendants?
15. What does the simulated interruption test establish? What does it not establish?
16. Why can parsing JSON and comparing dictionaries miss a type mismatch? Name another possible limitation of ordinary JSON decoding.
17. Why does `x` mode help preserve an existing file but not ensure atomic/durable creation?
18. How would a wrong `[project.scripts]` value escape source tests? How would you verify the actual installed artifact?
19. Explain why a five-second process timeout is not a five-second overall deadline or an output memory limit.
20. A required CLI process test was replaced by a mock and the suite is green. What evidence and corrective action do you require before approval?

### 16.2 Review route (use only after attempting the questions)

Use the following rubric to evaluate your own answers without copying a model solution. For questions 1–4, demonstrate your reasoning with the execution diagram and a small code trace from sections 2–3. For questions 5–8, identify which capture boundary and exception-handling path you would choose, and defend that choice using sections 4 and 6. For questions 9–15, compare the distinct process outcomes, state the ownership and cleanup assumptions, and explain the limits of your design using sections 7–9 and 12. For questions 16–20, show a concrete counterexample or reviewable evidence plan using sections 4, 5, 10, 11 and 15. An adequate response must explain the mechanism and at least one limitation rather than merely repeat an API name. Reattempt any uncertain question independently after reviewing the relevant section; ask for feedback on your own answers instead of reading complete solutions first.

### 16.3 Mastery gates

| Gate | Independent evidence required |
|---|---|
| G06-01 Contract reasoning | Explain argv, streams, status, cwd, env and side effects in your own words; classify four tests by their actual boundary. |
| G06-02 Direct tests | Implement parser/help/invalid argument and main/stdin tests from memory, check precise code/streams and no unintended effects. |
| G06-03 Real process | Write a fixed local subprocess test with finite stdin, explicit interpreter, cwd, env, capture, timeout and meaningful assertions. |
| G06-04 Negative controls | Reproduce lost exit forwarding and stdout contamination; keep assertions unchanged; restore and rerun full suite. |
| G06-05 Isolation and files | Show relative path with spaces, existing output preservation, rejected input with no report, parent config not inherited. |
| G06-06 Failure lifecycle | Distinguish returned error, launch failure and timeout; show direct child cleanup; explain interruption and descendant limitations. |
| G06-07 Installed artifact | Build and install a local wheel, verify import origin, execute actual launcher with success and failure, record artifact identity. |
| G06-08 Independent defense | Complete the independent exercises or instructor-approved equivalents, explain each test and risk, reproduce an unseen case without AI, and submit evidence. |

A gate passes only when its evidence is reviewed. If you cannot build the artifact or lack a supported environment, mark the relevant gate blocked and resolve it before claiming mastery. If a failure occurs, return to the related mechanism: parser/exception semantics (sections 2,6), capture (4,6), process mechanics (7–9), packaging (10), or investigation (11–13). Then make a fresh independent attempt and preserve actual results. The mastery gates are educational acceptance criteria, not a certification standard.

## 17. Summary and subsequent learning progression

The domain function describes what should be computed. The parser describes what arguments mean. `main` coordinates the interface and maps known work failures to a status. The OS process exposes real argument passing, streams, cwd, environment and termination. The installed console wrapper is another boundary that source tests cannot fully verify. Test each at the smallest useful level and add broader evidence where real wiring matters. A failure code is not interchangeable with a timeout or an inability to launch, and a timeout is not a complete process sandbox. Meaningful tests check the contract, not just a green dashboard.

Before moving on, be able to independently demonstrate a broken CLI wrapper whose direct tests pass and whose process tests fail, then restore it and verify both the module and installed launcher. If the evidence is incomplete, record the blocker. The next scheduled lesson is `SC03-CLI-Time-Randomness-and-Concurrency-Testing/07-testing-time-randomness-and-concurrency.md`. It extends process and isolation reasoning to controllable clocks, randomness, worker coordination, deterministic outcomes and concurrency failure reproduction. Do not assume that sleeps or repeated executions prove correctness.
