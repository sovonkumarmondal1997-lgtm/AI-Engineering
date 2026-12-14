# 06 — Tracebacks, Logging and Minimal Reproductions

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C05-Software Quality, Security and Production Engineering/`  
**Module:** `09-Testing-and-Systematic-Debugging/`  
**Subcategory:** `SC02-Systematic-Debugging-and-Minimal-Reproduction/`  
**Scheduled position:** 07/69 category; 07/16 module (lesson number 06)  
**Baseline:** CPython 3.13; pytest 9.0.2. **Suggested study time:** 3–4 hours plus independent practice and remediation.

## 1. Purpose and learning outcomes

Imagine a batch-processing program that rejects a perfectly valid record. Its user sees only `batch failed`. The programmer sees a `ValueError` from a conversion function. Neither observation alone explains why an acceptable value arrived at that function in an unacceptable form. A stack trace can reveal where the failure surfaced; carefully chosen logs can reveal events leading to it; a small reproduction can turn a complicated, unreliable problem into a repeatable experiment.

File 05 taught live inspection of calls, frames and object state. This lesson teaches investigation using diagnostic artifacts, including when the original process has already exited or pausing it is inappropriate. You will connect exception propagation, logging, minimal reproducible examples (MREs), independent oracles and regression verification. The central skill is not memorizing diagnostic APIs; it is reducing uncertainty without destroying evidence or disclosing sensitive data.

By the end, you should independently be able to:

1. Read a Python traceback from the outer caller to the failing operation, and distinguish the failure location from its cause.
2. Explain implicit exception context, explicit causes, suppressed display and re-raising; inspect a chain without treating its outer exception as the whole explanation.
3. Choose an appropriate diagnostic method: traceback, controlled logging, live debugger, post-mortem debugger or a smaller reproduction.
4. Configure a basic local logger, use levels and message arguments, and understand what `logger.exception()` includes and what it does not guarantee.
5. Build a minimal, self-contained and repeatable example while preserving an independently established failure signature.
6. Form competing hypotheses, gather discriminating observations and make one justified correction.
7. Verify both the original and reduced failure cases, preserve relevant positive and rejection contracts, and distinguish observed results from expected outputs.
8. Create a useful, sanitized issue report without exposing input records, credentials, personal identifiers or raw exception text unnecessarily.

Learning loop: **contract → expected vs actual → capture evidence → hypothesize → isolate and reduce → confirm cause → minimal repair → regression verification → independent defence**.

## 2. Prerequisites and readiness diagnostic

| Prerequisite | Required capability | Remediation if missing |
|---|---|---|
| M01 and M04 | Decompose functions, state pre/postconditions, evaluate truthiness and name binding | Dry-run a nested function on zero and missing input; write expected results before running. |
| M06 | Exceptions, narrow catches, `raise`, chaining, `with` and cleanup | Revise M06 lessons 02–06; trace a raised `ValueError` through two functions. |
| M07 | UTF-8 files, JSON, CLI arguments, stdout/stderr, basic logging | Read a tiny local JSON file; identify invalid JSON and missing file behavior. |
| M08 | Isolated environments, imports, test execution, small changes | Verify the intended interpreter and `python -m pytest --version`. |
| M09 01–04, 08 | Test levels, assertions, fixtures, AAA, boundary and exception contracts | Design a zero-value test with a literal oracle and a narrow `pytest.raises` test. |
| [File 05](05-debuggers-breakpoints-and-call-stacks.md) | Stack frames, breakpoint inspection and evidence-based diagnosis | Explain the caller and callee; inspect a synthetic local variable with `pdb`. |

Readiness check (no AI): predict the result of `0 or ''`, `None or ''`, and `'0' or ''`; explain which values are different in a data contract. Predict which exception `int('bad')` produces. Explain why catching `Exception` and returning an empty list can hide a defect. Write a test that distinguishes an empty result from a rejected batch. If you cannot explain all four, revise the corresponding prerequisites first.

**Scope:** use only ordinary synchronous Python calls, local synthetic data and a small diagnostic workflow. The next lessons own test doubles, temporary-resource architecture and regression-first CI. M17 owns deeper security and secret-redaction design; M18 owns operational logging, metrics and recovery; M20 owns advanced logging/test architecture, flaky-test and runtime-matrix investigations. You do not need production services, cloud accounts, GPUs or advanced libraries here.

## 3. Foundations: from a symptom to a testable claim

### 3.1 Essential terminology

| Term | Meaning in this lesson |
|---|---|
| Requirement / contract | What the program promises for specified inputs and state, including specified failure behavior. |
| Oracle | Independent basis for deciding what should happen (specification, hand calculation, agreed example). |
| Error / exception | An exception is a Python object representing an abnormal condition or control-flow event; not every exception implies a program defect. Error can also mean a mistaken state or human decision; name the meaning. |
| Defect | A flaw in implementation, configuration or other artifact that can cause wrong behavior. |
| Failure / symptom | An observed departure from expected behavior, e.g. rejection of valid zero. |
| Traceback | Information about execution frames associated with an exception's propagation. A formatted stack trace is a textual representation, not a complete history. |
| Frame | Execution context of a code block, including bindings and current execution position. |
| Diagnostic log | A recorded event intended to help explain what happened, not necessarily a statement of root cause. |
| Reproduction | Repeatable steps yielding the relevant failure under stated conditions. |
| Failure signature | Selected evidence identifying the failure (contract violated, exception class/code and causal location, or incorrect output); not necessarily exact traceback bytes. |
| Hypothesis | A proposed explanation predicting an observation that could contradict it. |
| MRE | A reduced, complete, repeatable specimen of the same relevant failure. |
| Regression test | Executable check preserving established behavior across changes, including checks for previously discovered defects. |

### 3.2 Different failure types require different evidence

A parsing error in Python source prevents the affected code from starting; a syntax diagnostic may point to where the parser noticed the problem, not its origin. An execution exception may propagate, be caught and translated, or terminate an invocation. A logic defect can produce a wrong value with exit status zero and no traceback whatsoever. A test assertion failure shows a mismatch with a test's expectation; the expectation itself must be reviewed before blaming the implementation. An external failure (e.g. a missing file) can be normal rejection under a contract.

| Observation | First investigation | Wrong shortcut |
|---|---|---|
| SyntaxError | Inspect indicated code and immediately preceding syntax | Add broad exception handler around unrelated code |
| ValueError in a parser | Check actual input and the caller's transformation | Assume all invalid inputs are the user's fault |
| `AssertionError` in a test | Read expected/actual; verify oracle and reproduction | Change expected value to match result |
| Wrong but plausible total | Compare intermediate counts and contract; use small fixtures | Wait for a traceback that may never occur |
| FileNotFoundError | Check fixture creation, working directory and allowed path | Create files in arbitrary system paths |
| Intermittent result | Record conditions and repeated trials; isolate state | Declare fixed after one pass |

### 3.3 Diagnostic workflow and evidence separation

```text
Requirement and known input
          |
          v
Observed failure? ---- no ----> record conditions; do not invent failure
          |
         yes
          v
Capture command, actual output, exit status, exception chain
          |
          v
Hypotheses + predictions  <------- contrary evidence / revised hypothesis
          |
          v
Reduce input or dependency, one change per trial
          |
          v
Same failure signature? --- no ---> restore last reproducing version
          |
         yes
          v
First violated assumption + causal explanation
          |
          v
Failing regression -> minimal implementation correction
          |
          v
Original case + reduced case + neighboring contracts -> review diff
```

Record *facts* (the actual value was an empty string), *inferences* (a defaulting expression may have removed zero) and *decisions* (inspect the adapter next) separately. A temporal sequence does not itself establish causation. Test at least one prediction that would rule out an alternative. When multiple defects coexist, changing one may expose another; keep a separate report and reproduction for each when possible.

## 4. Exception tracebacks and stack interpretation

### 4.1 How a traceback arises

A call creates an execution context. When an exception is raised and is not handled at that point, execution leaves the active block (running applicable cleanup) and searches enclosing handlers as it propagates through callers. If a handler catches it, the handler can inspect the exception object. If an ordinary Python script leaves an exception unhandled, the interpreter normally displays diagnostic information to stderr and exits unsuccessfully. A traceback is associated with the exception; it is not a recording of every call the process ever made. Calls that already completed normally do not generally appear in the propagation traceback. A traceback can be attached to an exception that is handled without ending the process.

```text
main()              <- outer caller
  load_batch()
    decode_field()  <- operation that raises ValueError
         |
         +-- exception propagates outward (cleanup may run)

Default formatted trace: outer caller first, innermost recorded frame last,
then exception class and message. A chain can contain multiple such traces.
```

Read the exception type/message first for orientation, then read frames top-to-bottom to reconstruct the caller path, and inspect the deepest relevant application frame and its arguments. Walk outward to the point where a requirement first became false. Library frames often describe where a bad value was consumed, not where it was created. Frame line numbers relate to the executed source version; a later edited file can make displayed source text misleading. Tracebacks can be abbreviated by test runners; use `--tb=long` for a local synthetic pytest case when necessary. Do not infer hidden local values from a line of source code alone.

### 4.2 Guided activity G1 — Read a nested conversion failure

**Difficulty:** beginner. **Goal:** reconstruct calls and distinguish conversion failure from its upstream cause. **Tools:** Python 3.13, terminal, no extra dependencies. **Contract:** the following helper deliberately attempts integer conversion of supplied text; the caller example supplies a known invalid literal. The expected exception is `ValueError`. Use only the provided data. Files are scratch artifacts, not curriculum additions. See §6 for setup before execution.

<!-- lab-file: trace_demo.py -->
```python
def decode_field(text):
    return int(text)


def load_batch(text):
    return [decode_field(text)]


def main():
    return load_batch("lab-bad")


if __name__ == "__main__":
    main()
```

Run `python trace_demo.py`. Expected excerpt (paths and expression indicators vary; abbreviated, not an actual transcript):

```text
Traceback (most recent call last):
  ... in <module>
    main()
  ... in main
    return load_batch("lab-bad")
  ... in load_batch
    return [decode_field(text)]
  ... in decode_field
    return int(text)
ValueError: invalid literal for int() with base 10: 'lab-bad'
```

Work through these frames: the module starts `main`; `main` supplies the text; `load_batch` forwards it; the conversion operation rejects it. This is a specified failure of `int`, not a defect in Python. If the higher-level contract instead required acceptance of this input, the discrepancy might be in the input contract or caller. Change only the literal in a separate scratch copy to `"7"`; predict the normal return `[7]` (not printed by this driver). Change it back before saving the reproduction. Record the exception class, command, nonzero exit status and call path. Explain why merely catching the error would not make the original conversion succeed.

### 4.3 Inspect the traceback programmatically

A traceback object is reachable through `exc.__traceback__`. `traceback.extract_tb()` produces frame summaries useful for local inspection; `traceback.format_exception()` returns a list of formatted strings, which may contain chain details; `traceback.print_exc()` prints the current exception while handling it (normally to stderr). `traceback.TracebackException.from_exception(exc, capture_locals=False)` captures a representation for later formatting rather than retaining the original exception object and its live frames. It can still contain sensitive message text, file paths and source lines. Do not turn on `capture_locals=True` for real data merely to obtain more information.

<!-- lab-file: inspect_trace.py -->
```python
import traceback
from trace_demo import main


if __name__ == "__main__":
    try:
        main()
    except ValueError as exc:
        frames = traceback.extract_tb(exc.__traceback__)
        print("frames:", [frame.name for frame in frames])
        print("type:", type(exc).__name__)
        summary = traceback.TracebackException.from_exception(
            exc, capture_locals=False
        )
        print("formatted:", bool(list(summary.format())))
```

Expected: frame names are `['<module>', 'main', 'load_batch', 'decode_field']`, type is `ValueError`, formatted is `True`. The driver catches the known exception for teaching and exits normally; that does not mean the operation succeeded. Do not rely on `bool(formatted)` as a proof of correct content. Raw exceptions and frames may retain references to large objects; store only necessary reviewed summaries and release exception objects when done. `extract_tb` and formatting can require time and memory proportional to the number of represented frames and text; avoid keeping thousands of full traces. Actual costs depend on chain depth, text, source lookup and runtime.

## 5. Context, explicit causes and re-raising

### 5.1 Why exceptions are translated

A low-level conversion exception tells you about a primitive operation; a domain exception can tell the caller that the input violates an intake contract. Retaining the relation between them helps maintainers. Translating a specific exception at an interface is not the same as suppressing it or converting failure into success.

| Syntax / attribute | Behavior |
|---|---|
| `raise NewError(...)` while handling an exception | Python attaches implicit `__context__`; usual display shows both with a handling relationship. |
| `raise NewError(...) from exc` | Explicit `__cause__`; ordinary display emphasizes the direct-cause relation. The context may still exist. |
| `raise NewError(...) from None` | Suppresses context in normal display; does not guarantee deletion of `__context__` or confidentiality. |
| Bare `raise` inside an active handler | Re-raises the active exception without substituting a new exception; use to preserve diagnostic continuity. |
| `raise exc` inside handler | Raises the named object; adds the explicit raise site to the traceback in the ordinary case. Not preferred for a straightforward re-raise. |
| `__suppress_context__` | Controls display of implicit context; explicit causes have their own display rules. |

### 5.2 Guided activity G2A — Compare chains

**Goal:** distinguish explicit cause, implicit context and hidden display. **Input:** `"lab-bad"`. **Output:** intentionally failing script; the first three modes should propagate `IntakeError`; the re-raise mode propagates `ValueError`. **Assumption:** all inputs are synthetic. **Tools:** Python, pytest for a small contract check. **Acceptance:** demonstrate the expected cause/context and nonzero status; do not confuse a missing printed cause with absent data.

<!-- lab-file: chain_demo.py -->
```python
import sys


class IntakeError(ValueError):
    pass


def convert(text, mode):
    try:
        return int(text)
    except ValueError as exc:
        if mode == "explicit":
            raise IntakeError("conversion failed") from exc
        if mode == "implicit":
            raise IntakeError("conversion failed")
        if mode == "hidden":
            raise IntakeError("conversion failed") from None
        if mode == "reraise":
            raise
        raise RuntimeError("unknown lab mode") from exc


if __name__ == "__main__":
    convert("lab-bad", sys.argv[1] if len(sys.argv) == 2 else "explicit")
```

Run `python chain_demo.py explicit`, then `python chain_demo.py implicit`, then `python chain_demo.py hidden`, then `python chain_demo.py reraise` separately. Each exits unsuccessfully for this input. For explicit mode expect the original ValueError and a direct-cause separator, followed by IntakeError. For implicit mode expect a handling-context separator. For hidden mode expect only IntakeError in ordinary display. For reraise mode expect the original ValueError. Do not compare literal paths, caret layout or all rendered text.

<!-- lab-file: test_chain_demo.py -->
```python
import pytest
from chain_demo import IntakeError, convert


def test_explicit_cause():
    with pytest.raises(IntakeError) as captured:
        convert("lab-bad", "explicit")
    error = captured.value
    assert type(error.__cause__) is ValueError
    assert error.__suppress_context__ is True


def test_implicit_context():
    with pytest.raises(IntakeError) as captured:
        convert("lab-bad", "implicit")
    assert captured.value.__cause__ is None
    assert type(captured.value.__context__) is ValueError
    assert captured.value.__suppress_context__ is False


def test_hidden_context_still_present():
    with pytest.raises(IntakeError) as captured:
        convert("lab-bad", "hidden")
    assert type(captured.value.__context__) is ValueError
    assert captured.value.__cause__ is None
    assert captured.value.__suppress_context__ is True


def test_reraise_preserves_exception_type():
    with pytest.raises(ValueError) as captured:
        convert("lab-bad", "reraise")
    assert type(captured.value) is ValueError
```

Run `python -m pytest -q test_chain_demo.py`; expected four passes. Notice why `pytest.raises(ValueError)` alone would also match `IntakeError`, which subclasses it; exact-type verification matters here. In real software, choose an exception interface based on consumer requirements. Do not assert a full implementation-specific traceback unless that is actually the interface being tested. If an operation succeeded, absence of an exception does not establish the returned value is correct.

## 6. Safe diagnostic logging and environment preparation

### 6.1 Scratch workspace and reproducibility

Create an empty, private directory named `m09-trace-lab` in your own practice workspace, not inside production or shared repositories. All file creation instructions below refer to this directory. Use the verified Python 3.13 interpreter (substitute its actual command if necessary). No administrative privileges. Installation from an approved source is the only optional network activity; all labs themselves are offline. Reuse the isolated M08 environment if the versions match. Otherwise:

```bash
# Linux/macOS, from the new scratch directory
python3.13 -m venv .venv
source .venv/bin/activate
python -m pip install "pytest==9.0.2"
python --version
python -m pytest --version
python -m pip check
```

```powershell
# Windows PowerShell, from the new scratch directory
py -3.13 -m venv .venv
.\.venv\Scripts\python.exe -m pip install "pytest==9.0.2"
.\.venv\Scripts\python.exe --version
.\.venv\Scripts\python.exe -m pytest --version
.\.venv\Scripts\python.exe -m pip check
```

On Windows you can substitute `.\.venv\Scripts\python.exe` for every `python` command instead of changing execution policy. These are setup recipes, not claims that your installation has been executed. A direct pytest pin is not a complete transitive lock; use M08's reviewed lock if reproducibility policy requires it. If any install fails, record the blocker, do not bypass repository trust or alter a shared environment. Record platform, interpreter implementation, versions and relevant configuration. Avoid Python optimization flags for these tests. For a clean experiment, ensure no unintended `PYTHONPATH`, `PYTHONOPTIMIZE`, `PYTEST_ADDOPTS` or third-party pytest plugins affect collection. Do not dump the complete environment into a report.

Create files from the named code blocks in this lesson. Suggested scratch structure:

```text
m09-trace-lab/
  trace_demo.py
  inspect_trace.py
  chain_demo.py
  test_chain_demo.py
  log_demo.py
  quantity_transform.py
  intake.py
  test_intake.py
  mre.py
  zero.json
```

Use only synthetic records, at most 10 rows and 4096 input bytes in the integrated lab. No network services, system-wide changes, live credentials or customer files. Pytest's `tmp_path` gives a per-test directory; its retention behavior is not secure deletion and may keep recent run artifacts. Use synthetic data there too. To clean up, close terminals/processes using the workspace, retain only approved sanitized evidence, and remove only your own scratch files/directory after confirming its location. Do not issue recursive deletion commands against uncertain paths.

### 6.2 Logging concepts and mechanism

A print is useful for expected command-line results. Logging lets diagnostic events carry severity, origin and consistent fields and be directed separately. A logger receives a call; an effective severity threshold (and configured disabling/filtering) decides whether it is processed; a record holds details of the event; handlers receive records according to configuration, filters and handler thresholds; formatters render them; handlers emit to destinations such as stderr. A child logger can propagate records to ancestor handlers. During propagation, ancestor handler rules apply; ancestor logger levels and filters are not reapplied in the same way as the originating logger's gate. Duplicated handlers plus propagation can duplicate events. A logger configuration is not a security sandbox.

```text
logger.info("rows=%d", count)
      -> effective logger level -> LogRecord -> logger filters -> selected handler(s)
      -> handler level / filters -> formatter -> destination
```

| Level | Typical use (policy varies by application) |
|---|---|
| DEBUG | Detailed bounded observations used in local diagnosis. |
| INFO | Normal meaningful milestones. |
| WARNING | Unexpected/recoverable conditions or rejected input, depending on policy. |
| ERROR | An operation failed. |
| CRITICAL | A severe condition threatening continuation; logging at this level does not itself stop the process. |

`logging.getLogger(__name__)` is useful for module-level loggers; configure output at the application entry point rather than every imported library. `logging.basicConfig(level=..., format=...)` is convenient for a fresh standalone process; it may do nothing if the root already has handlers unless forced. Avoid `force=True` in reusable code/tests: it can remove other handlers, including capture infrastructure. The default stream handler uses stderr unless configured otherwise. Use `%s`/`%d` arguments for deferred message interpolation, but this does not defer evaluation of argument expressions and does not sanitize them.

`logger.error("event")` emits an error-level event without exception details unless asked. `logger.exception("event")` normally emits ERROR with exception information, and belongs inside an active exception handler. `logger.error("event", exc_info=True)` can also include it. `stack_info=True` requests the current call stack at the logging site, which is different from the exception propagation traceback. A formatted exception may expose sensitive messages/source/paths even if the event text is constant. Use full traces only in a controlled synthetic lab or approved protected diagnostics after review; regular user-facing or shared logs should use safe field allowlists.

### 6.3 Guided activity G2B — A diagnostic log versus a safe event

**Goal:** see what an exception logger renders, then use a deliberately less revealing diagnostic boundary. **Tools:** logging, local terminal. **Input:** a fixed dummy string; never substitute a real token or personal record. **Expected behavior:** demo catches a known `ValueError` and exits normally as a teaching program, with either detailed local output or safe event. This is not a successful conversion.

<!-- lab-file: log_demo.py -->
```python
import logging
import sys

logger = logging.getLogger("intake_lab")


def demo(detail):
    logger.debug("event=convert_start")
    try:
        int("SYNTHETIC_PRIVATE_MARKER")
    except ValueError:
        if detail:
            logger.exception("event=convert_failed")
        else:
            logger.error("event=convert_failed code=INVALID_INTEGER")


if __name__ == "__main__":
    logging.basicConfig(level=logging.DEBUG, format="%(levelname)s %(name)s %(message)s")
    demo(sys.argv[1:] == ["detail"])
```

Run `python log_demo.py detail` then `python log_demo.py safe`. Both return status zero by design because the demo handles the failure. First predict whether the marker will appear. In the detailed mode the marker can appear in the traceback's source line and in the exception message. In the safe mode only the DEBUG start event and ERROR code are expected. No traceback is needed to tell a caller that this conversion failed. Change the configured level to INFO temporarily and predict which event is suppressed, then restore DEBUG. This experiment illustrates why redacting an explicit log argument is insufficient to ensure that a traceback is safe. It does not prove absence of leaks in arbitrary applications.

**Acceptance for G1–G2:** save your own command/output/status observations; identify the caller chain and exception type; show the four chain tests passing; explain why context suppression is not a security control; demonstrate marker present in detailed synthetic output and absent in safe mode. Use no sensitive inputs; remove scratch logs after reviewing approved sanitized evidence. If you see duplicate events, inspect handler configuration and propagation instead of adding more handlers blindly.

## 7. Guided integrated lab G3 — Reproduce a batch-intake failure

### 7.1 Problem and behavioral contracts

**Difficulty:** intermediate. **Associated lessons:** M06/M07, M09 01–04, 08, 05. **Goal:** isolate the actual cause of a valid numeric zero failing in a data intake adapter, not reimplement the domain transform. Earlier files defined an exact-integer quantity domain from 0 to 100. Keep that implementation unchanged; introduce a separate JSON adapter for external data. The adapter accepts raw integer quantities and a narrowly defined decimal string representation. This is a new lab interface, not a modification to the earlier core contract.

| ID | Requirement / independent oracle |
|---|---|
| R1 | The raw record is a dictionary with `quantity`; missing, `None`, bool, float or other types are rejected. Integers (exact type `int`) or text containing 1–3 ASCII decimal digits are accepted as candidates. Strings such as `"007"` mean seven; signs, whitespace, empty text and non-ASCII digits are rejected. |
| R2 | After conversion, quantities 0 through 100 inclusive are accepted by the existing domain transform; negative and over-100 values are rejected. Output is a new `{"quantity": integer}` dictionary. Other input fields are ignored, not retained or logged. |
| R3 | Batch must be a list of at most 10 records. Empty batch returns `[]`. Preserve order; reject entire batch on any invalid record; do not mutate input or publish partial results. |
| R4 | Local JSON loader reads at most 4097 bytes and rejects files exceeding 4096 bytes; UTF-8 and syntactically valid JSON required. JSON parsing uses standard Python defaults (including acceptance of nonstandard constants such as NaN and last-value handling of duplicate object keys; not a strict-JSON schema or hardened hostile-input service). Relevant quantity values still undergo R1–R2. |
| R5 | Known validation problems raise `IntakeError` with controlled codes: `RECORD`, `QUANTITY`, `BATCH`, `SIZE`, `JSON`. Conversion/domain failures retain an explicit cause. Missing or unreadable file propagates `OSError` to the CLI boundary. |
| R6 | CLI success emits JSON on stdout and status 0. Known rejected data or file errors emit a constant-format event/code on stderr and status 2, with no partial stdout. Unexpected exceptions are not turned into known success/rejection. |

Example: `[{'quantity': 7}, {'quantity': 0}, {'quantity': '100'}]` should produce `[{'quantity': 7}, {'quantity': 0}, {'quantity': 100}]`. Independently reason that both `0` and `"0"` represent zero. A missing field is not zero. The range includes 101 possible integer values; this does not mean all possible record/file shapes are covered.

Architecture:

```text
local JSON bytes -> load_records -> process_records -> normalize_record
                                                        |
                                                        v
                                              decode_quantity -> core transform
                                                        |
             public CLI <- complete result OR controlled error (code)
```

Local file input is a trust boundary even in a teaching program. Use only privately owned regular synthetic files and small inputs. The size cap bounds the read but does not establish defense against all parser CPU/depth risks, hostile symlinks, special devices or concurrent file modification. This is not a network service or arbitrary-path security mechanism. Leave advanced path policy and bounded deserialization to M17.

### 7.2 Create the original failing specimen

Copy the corrected core from File 05 or use the exact code here. Do not change the previous lesson or edit this core as a workaround.

<!-- lab-file: quantity_transform.py -->
```python
def transform_quantity(record):
    if not isinstance(record, dict):
        raise ValueError("record must be a dictionary")
    quantity = record.get("quantity")
    if type(quantity) is not int:
        raise ValueError("quantity must be an integer")
    if not 0 <= quantity <= 100:
        raise ValueError("quantity outside allowed range")
    return {"quantity": quantity}


def transform_batch(records):
    if not isinstance(records, list):
        raise ValueError("records must be a list")
    return [transform_quantity(record) for record in records]
```

The adapter intentionally contains one faulty defaulting expression. Do not fix it until you have red evidence and a prediction. `json.loads` receives text decoded from a bounded byte read. `run()` owns the user-visible boundary, `normalize_record()` owns conversion, and `transform_quantity()` owns the exact integer rule. Keep business functions free of logging side effects except where explicitly added for controlled investigation.

<!-- lab-file: intake.py -->
```python
import argparse
import json
import logging
from pathlib import Path

from quantity_transform import transform_quantity

logger = logging.getLogger(__name__)
MAX_BYTES = 4096
MAX_ROWS = 10


class IntakeError(ValueError):
    def __init__(self, code):
        self.code = code
        super().__init__(code)


def decode_quantity(raw):
    if type(raw) is int:
        return raw
    if type(raw) is str and 1 <= len(raw) <= 3 and raw.isascii() and raw.isdecimal():
        return int(raw)
    raise ValueError("expected integer or short ASCII decimal text")


def normalize_record(record):
    if not isinstance(record, dict) or "quantity" not in record:
        raise IntakeError("RECORD")
    raw = record["quantity"] or ""
    try:
        quantity = decode_quantity(raw)
        return transform_quantity({"quantity": quantity})
    except ValueError as exc:
        raise IntakeError("QUANTITY") from exc


def process_records(records):
    if not isinstance(records, list) or len(records) > MAX_ROWS:
        raise IntakeError("BATCH")
    return [normalize_record(record) for record in records]


def load_records(path):
    with path.open("rb") as stream:
        data = stream.read(MAX_BYTES + 1)
    if len(data) > MAX_BYTES:
        raise IntakeError("SIZE")
    try:
        return json.loads(data.decode("utf-8"))
    except (UnicodeDecodeError, json.JSONDecodeError) as exc:
        raise IntakeError("JSON") from exc


def run(path):
    try:
        result = process_records(load_records(path))
    except IntakeError as exc:
        logger.error("event=intake_rejected code=%s", exc.code)
        return 2
    except OSError:
        logger.error("event=intake_rejected code=FILE")
        return 2
    print(json.dumps(result))
    return 0


def main():
    parser = argparse.ArgumentParser(description="Synthetic quantity intake lab")
    parser.add_argument("input", type=Path)
    args = parser.parse_args()
    logging.basicConfig(level=logging.INFO, format="%(levelname)s %(message)s")
    return run(args.input)


if __name__ == "__main__":
    raise SystemExit(main())
```

<!-- lab-file: zero.json -->
```json
[{"quantity": 7}, {"quantity": 0}, {"quantity": "100"}]
```

Run `python intake.py zero.json`. Expected before repair: exit 2; stdout empty; stderr `ERROR event=intake_rejected code=QUANTITY`. This identifies the failed stage broadly but intentionally does not disclose raw input or an exception chain. This expected code is not the root cause. Confirm the input contract manually first.

## 8. Regression test, hypothesis and minimal reproduction

### 8.1 Add tests from the requirements

Create the following test file *before* modifying implementation. `caplog` captures Python logging records in pytest; `capsys` captures writes to Python stdout/stderr; `tmp_path` provides fresh local file paths. The deeper fixture architecture is deferred. Use structured evidence (level and constant message) instead of entire rendered log bytes. Avoid tests that compute the expected result using the function under test. The E2E case uses the actual child process rather than a mocked CLI. The fixed interpreter and argv avoid shell expansion; timeout limits the wait for the ordinary child invocation (not a universal process-tree or resource sandbox). Captured output is intentionally small, not a general bound on arbitrary child output.

<!-- lab-file: test_intake.py -->
```python
from copy import deepcopy
import json
import logging
from pathlib import Path
import subprocess
import sys

import pytest

from intake import IntakeError, load_records, normalize_record, process_records, run
from quantity_transform import transform_quantity


@pytest.mark.parametrize("raw,want", [
    (0, 0), ("0", 0), (7, 7), ("007", 7), (100, 100), ("100", 100),
])
def test_accepts_quantity(raw, want):
    record = {"quantity": raw, "extra": "ignored"}
    before = record.copy()
    result = normalize_record(record)
    assert result == {"quantity": want}
    assert type(result["quantity"]) is int
    assert result is not record
    assert record == before


@pytest.mark.parametrize("raw", [-1, 101, "101", True, False, None, 1.0, "", " 7", "-1", "١", "0000"])
def test_rejects_quantity(raw):
    record = {"quantity": raw}
    before = record.copy()
    with pytest.raises(IntakeError) as captured:
        normalize_record(record)
    assert captured.value.code == "QUANTITY"
    assert type(captured.value.__cause__) is ValueError
    assert record == before


@pytest.mark.parametrize("record", [{}, []])
def test_invalid_record(record):
    with pytest.raises(IntakeError) as captured:
        normalize_record(record)
    assert captured.value.code == "RECORD"


def test_core_accepts_zero_independently():
    assert transform_quantity({"quantity": 0}) == {"quantity": 0}


def test_batch_preserves_zero_and_order():
    records = [{"quantity": 7}, {"quantity": 0}, {"quantity": "100"}]
    before = deepcopy(records)
    assert process_records(records) == [{"quantity": 7}, {"quantity": 0}, {"quantity": 100}]
    assert records == before


def test_invalid_batch_preserves_input():
    records = [{"quantity": 7}, {"quantity": -1}]
    before = deepcopy(records)
    with pytest.raises(IntakeError) as captured:
        process_records(records)
    assert captured.value.code == "QUANTITY"
    assert records == before


def test_batch_limits():
    assert process_records([]) == []
    assert process_records([{"quantity": 1}] * 10) == [{"quantity": 1}] * 10
    for data in ({}, [{"quantity": 1}] * 11):
        with pytest.raises(IntakeError) as captured:
            process_records(data)
        assert captured.value.code == "BATCH"


@pytest.mark.parametrize("data,code", [(b"{", "JSON"), (b"\xff", "JSON"), (b" " * 4097, "SIZE")])
def test_loader_rejects(tmp_path, data, code):
    path = tmp_path / "input.json"
    path.write_bytes(data)
    with pytest.raises(IntakeError) as captured:
        load_records(path)
    assert captured.value.code == code


def test_loader_exact_byte_limit(tmp_path):
    path = tmp_path / "input.json"
    path.write_bytes(b"[]" + b" " * 4094)
    assert load_records(path) == []


def test_safe_rejection_event(tmp_path, caplog, capsys):
    path = tmp_path / "input.json"
    marker = "SYNTHETIC_PRIVATE_MARKER"
    path.write_text(json.dumps([{"quantity": 7, "note": marker}, {"quantity": marker}]), encoding="utf-8")
    with caplog.at_level(logging.ERROR, logger="intake"):
        status = run(path)
    assert status == 2
    assert capsys.readouterr().out == ""
    events = [r for r in caplog.records if r.name == "intake"]
    assert [(r.levelno, r.getMessage()) for r in events] == [
        (logging.ERROR, "event=intake_rejected code=QUANTITY")
    ]
    assert all(r.exc_info is None and r.stack_info is None for r in events)
    assert marker not in caplog.text


def test_missing_file(tmp_path, caplog, capsys):
    with caplog.at_level(logging.ERROR, logger="intake"):
        status = run(tmp_path / "never-created.json")
    assert status == 2
    assert capsys.readouterr().out == ""
    assert "event=intake_rejected code=FILE" in caplog.messages


def invoke_cli(path):
    script = Path(__file__).with_name("intake.py").resolve()
    return subprocess.run(
        [sys.executable, str(script), str(path)], cwd=script.parent,
        capture_output=True, text=True, encoding="utf-8", timeout=5,
        check=False, shell=False,
    )


def test_cli_zero(tmp_path):
    path = tmp_path / "input.json"
    path.write_text('[{"quantity": 0}]', encoding="utf-8")
    result = invoke_cli(path)
    assert result.returncode == 0
    assert json.loads(result.stdout) == [{"quantity": 0}]
    assert result.stderr == ""


def test_cli_rejects_without_partial_output(tmp_path):
    path = tmp_path / "input.json"
    path.write_text('[{"quantity": 7}, {"quantity": "SYNTHETIC_PRIVATE_MARKER"}]', encoding="utf-8")
    result = invoke_cli(path)
    assert result.returncode == 2
    assert result.stdout == ""
    assert result.stderr.strip() == "ERROR event=intake_rejected code=QUANTITY"
    assert "SYNTHETIC_PRIVATE_MARKER" not in result.stderr
```

Run `python -m pytest --collect-only -q test_intake.py`, then `python -m pytest -q test_intake.py`. Expected: 32 collected; three fail (integer-zero unit case, batch case, CLI case), 29 pass. The CLI failure is an assertion about status; the unit/batch failures show `IntakeError`. Different output formatting is normal. If there are additional failures, stop and distinguish setup/import errors from contract failures. Do not claim a red result if no tests were collected. Run `python -m pytest -q test_intake.py -k 'test_core_accepts_zero_independently'` (expected one pass). The two zero representations can receive different generated IDs (pytest may add suffixes to disambiguate). Select a single case using its exact collected node ID, or select the group with `-k test_accepts_quantity`. The group should have one failure and five passes. Use the group selection as the portable primary regression command with `--tb=long` to inspect the chain:

```bash
python -m pytest -q --tb=long -k test_accepts_quantity test_intake.py
```

### 8.2 Form hypotheses that make distinct predictions

| Hypothesis | Prediction / experiment | Interpretation before repair |
|---|---|---|
| H1: core excludes zero | Core called directly with `{'quantity': 0}` raises | Core test should pass, so this explanation is contradicted for this input. |
| H2: JSON reading changes zero | Parsing supplied file yields something other than integer zero; a direct record works | Unit test already fails without file reading, so file I/O is not necessary to reproduce. Inspect actual loaded value too. |
| H3: adapter changes zero before decode | Original field is int 0, `raw` local is empty text, `decode_quantity(0)` returns 0 | Inspect both values and direct decode; if true, supports H3. |
| H4: text zero is also rejected | Direct string-zero case fails | That neighboring test should pass; defect is representation-dependent. |

You can gather evidence with a temporary DEBUG event reporting a type category and whether a fixed synthetic value is zero, without dumping records. A direct `pdb` inspection is also suitable. Use the existing File 05 technique to inspect only synthetic values at the line after assignment. The following local probe does not require any source change:

```bash
python -c "from pathlib import Path; from intake import load_records, decode_quantity; r=load_records(Path('zero.json')); print(type(r[1]['quantity']).__name__, r[1]['quantity']); print(decode_quantity(0))"
```

Expected lines: `int 0` and `0`. To confirm the adapter-local value rather than merely infer it, use the actual traceback in a local post-mortem session:

```bash
python -m pytest -q -x --pdb -k test_accepts_quantity test_intake.py
```

At the debugger, use `where` to inspect current stack and select the `normalize_record` frame with `up`/`down` as needed. On this synthetic specimen evaluate `p record['quantity']`, `p type(record['quantity']).__name__`, `p raw`, `p type(raw).__name__`. The outer exception's last frame should be at the adapter's raise; the previous chain originated from the decoder. The selected adapter frame should show `0`, `'int'`, `''`, `'str'`. Do not modify any variables. Quit with `q`; pytest may report an interrupted nonzero run, which is not a correction. These values are safe only in this toy input. No raw debugger transcript from production should be pasted into a public issue.

### 8.3 Reduce while preserving the failure signature

Define signature S: valid numeric zero is rejected; outer `IntakeError` code `QUANTITY`; explicit cause type `ValueError` from the quantity decoder after the adapter changes the raw representation. The displayed line numbers and frames outside the relevant path can change. CLI exit 2 and no stdout are the broader interface symptom; a reduced domain example need not reproduce the CLI status. State that limitation explicitly.

| Reduction step | Remove or replace | Required observation |
|---|---|---|
| Original CLI | Nothing | status 2, known event, no result |
| Bypass CLI | invoke `process_records(load_records(...))` directly | same chain S |
| Bypass file | supply in-memory original list | same chain S |
| Reduce batch | supply only `{'quantity': 0}` to adapter | same chain S |
| Inline smallest relevant pieces | remove range transform only after verifying direct core accepts zero; keep defaulting + decoding + translation | same chain S; no longer checks domain-range behavior |
| Contrast | change exactly numeric `0` to string `"0"` | success in reduced program; supports representation-sensitive trigger |

Run each step separately in the scratch directory, leaving code unchanged:

```bash
python -c "from pathlib import Path; from intake import process_records, load_records; print(process_records(load_records(Path('zero.json'))))"
python -c "from intake import process_records; print(process_records([{'quantity': 7}, {'quantity': 0}, {'quantity': '100'}]))"
python -c "from intake import normalize_record; print(normalize_record({'quantity': 0}))"
```

These should each fail with the chain. They exercise different boundaries; an import error, unrelated `KeyError`, or unrelated exception is not equivalent evidence. If a reduction changes the signature unexpectedly, revert that reduction and try another. A dependency may be essential to the defect (e.g. a CSV parser); then retain the actual dependency in a minimal fixture instead of replacing it blindly. A smaller example is not necessarily stronger if it discards the triggering condition.

### 8.4 Standalone MRE (no file, framework or external dependency)

<!-- lab-file: mre.py -->
```python
class IntakeError(ValueError):
    def __init__(self, code):
        self.code = code
        super().__init__(code)


def decode_quantity(raw):
    if type(raw) is int:
        return raw
    if type(raw) is str and 1 <= len(raw) <= 3 and raw.isascii() and raw.isdecimal():
        return int(raw)
    raise ValueError("expected integer or short ASCII decimal text")


def reproduce(record):
    raw = record["quantity"] or ""
    try:
        return decode_quantity(raw)
    except ValueError as exc:
        raise IntakeError("QUANTITY") from exc


if __name__ == "__main__":
    print(reproduce({"quantity": 0}))
```

Run `python mre.py`. It should exit unsuccessfully and display the same two exception classes and explicit cause relation, without the unrelated file, batch or logging code. The class and parser are duplicated only to make this throwaway reproduction standalone; do not introduce this duplication into production code. `reproduce` is deliberately not a complete replacement for `normalize_record` (no missing-field check, range validation or output dictionary). Its expected result for *this input* is integer `0`. For a counterexample, run `python -c "from mre import reproduce; print(reproduce({'quantity': '0'}))"`; expected 0. A self-contained report should include exact minimal code, expected `0`, observed exception and how to execute it on a clean local interpreter. If using the MRE to seek help, first inspect source and formatted diagnostics for private data.

## 9. Root-cause analysis, focused correction and verification

Evaluate the faulty expression independently:

| Field | `record['quantity'] or ''` | Type after expression | Should be accepted by adapter? |
|---|---|---|---|
| `0` | `''` | str | Yes — but now incorrectly rejected |
| `'0'` | `'0'` | str | Yes |
| `7` | `7` | int | Yes |
| `False` | `''` | str | No, bool is invalid |
| `None` | `''` | str | No |

`or` returns an operand according to truthiness, not necessarily a Boolean. The first violation occurs in the adapter: it replaces a valid zero before the decoder. The parser is correctly rejecting the empty string it actually received. The core is never reached on this path. The observed `ValueError` is a symptom of altered input, not evidence that its message or decoder is wrong. The explicit cause chain helped locate the rejection; the direct core, file and representation experiments established the cause. Replacing zero with `1`, expanding the decoder to accept empty strings as zero, catching the exception and returning `[]`, or deleting the zero case would violate other requirements.

After saving red evidence, modify only this expression in `intake.py` and separately in `mre.py`:

```diff
-    raw = record["quantity"] or ""
+    raw = record["quantity"]
```

The adapter already checks field membership. Its decoder explicitly rejects `None`, `False` and empty text and the domain checks the range. The correction does not remove those checks. Do not edit `quantity_transform.py` or test expectations.

Run in this order:

```bash
python -m pytest -q -k test_accepts_quantity test_intake.py
python mre.py
python intake.py zero.json
python -m pytest -q test_intake.py test_chain_demo.py
python -m pytest -q test_chain_demo.py test_intake.py
```

Expected: 6 accepted cases pass; the reduced specimen prints 0; the original CLI prints `[{"quantity": 7}, {"quantity": 0}, {"quantity": 100}]` with status zero and no error; the combined suite passes all 36 cases in either listed order. Verify the invalid cases and no-partial-output check still pass. The local file opened in `load_records` is closed on exit from the `with` block; the bounded read occurs before parsing, and no output file is created. Tests use only synthetic private paths. Repeated output is not evidence of a general idempotency guarantee. The core source should be identical to File 05's repaired implementation.

**G3 acceptance:** show the original red CLI and 3 failing tests; gather direct core/decoder evidence; produce one relevant traceback and a post-mortem observation; show at least three reductions with matching S; show minimal MRE red and green with unchanged input; review one-line diff; show original CLI corrected and all 36 tests passing; preserve log safety evidence. If a test fails after repair, do not delete it. Triage input, environment, contract and application defects separately. Repeat the full run without debugger or extra logging after investigation. A single green MRE is not sufficient: it intentionally omits integration behavior.

## 10. Engineering trade-offs, privacy and troubleshooting

### 10.1 Choosing the tool

| Tool | Use when | Limitation |
|---|---|---|
| Traceback | Exception occurred and call path matters | Missing historical values; no exception for many logic defects. |
| Diagnostic log | Need events before/after a failure or across runs | May be filtered, incomplete, reordered or misleading; event is not necessarily proof of causality. |
| Live/post-mortem debugger | Need selected local values and stack relationships | Can affect timing, expose sensitive state, retain objects; no access to completed unrelated calls. |
| MRE | Need repeatable low-cost experiment or help | Can remove essential dependencies or timing; does not establish full-system correctness. |
| Regression test | Need permanent behavior check | Detects only chosen behavior and oracle; a weak test may pass with defect. |

For a batch of n records with bounded field lengths, the transformation is O(n) time and O(n) output space; the list is materialized before printing, so a rejected record prevents this CLI from publishing a partial list. File parsing uses memory related to input and parsed data, plus the output and serialized text. With a 4096-byte lab bound and 10 rows these are deliberately small, not measured throughput or a guarantee for arbitrary workloads. Exception formatting scales with the represented chain, frames and strings; logging every row and every stack at scale can dominate useful computation or fill storage. Prefer bounded relevant events, not speculative optimization. M21 owns actual profiling; M18 owns log retention and operational metrics.

### 10.2 Privacy-first diagnostics

Before sharing anything, ask: Who needs this evidence? Which fields are necessary? Could an input, exception string, filename, stack local, environment variable, URL, HTTP header, identifier, prompt, retrieval passage or model output reveal a secret? Prefer a synthetic reconstruction, constant event codes and reviewed field allowlists. Avoid logging raw input or `repr(exc)` by default. A traceback may contain message text, source lines and paths; a traceback with local capture can disclose even more. `raise ... from None` is not redaction; exception context can remain accessible. Do not trust regex-only masking to cover every output channel. Sanitize/control untrusted line breaks and delimiters in logs when dynamic input is permitted; the lab avoids the issue by logging only controlled codes. Do not send complete dumps to an AI tool or a public tracker. If real credentials were exposed, restrict access and follow the authorized incident process (revoke/rotate as appropriate); deleting the text alone does not invalidate a credential. This lesson is not a complete incident response or secret management architecture.

After the corrected suite is green, optionally change only the `except IntakeError` branch's `logger.error(...)` call to `logger.exception(...)` in a disposable copy. Run `python -m pytest -q test_intake.py -k "safe_rejection_event or cli_rejects_without_partial_output"`. Expect both cases to fail: the log record now carries exception information and rendered stderr includes an unwanted traceback. The controlled cause message in this adapter may still omit the marker, so marker absence alone would miss this change. Restore the original logger call, then rerun the full suite. Never change the tests to tolerate unintended diagnostics.

The safe-log test verifies one selected code path and marker, absence of exception/stack metadata in captured events and absence of stdout on rejection. The child-process test inspects rendered stderr for one selected invalid case. Other handlers, instrumentation, uncaught failures, files, OS diagnostics and third-party loggers can have different behavior. Treat those as residual risks rather than claiming complete redaction. Store diagnostics according to organizational access/retention policies, and use synthetic evidence in this curriculum.

### 10.3 Troubleshooting

| Symptom | Investigation / remedy |
|---|---|
| Trace points to a library function | Inspect actual argument and the boundary that produced it. Do not patch the library merely to suppress an error. |
| `raise from None` hides useful context | Inspect controlled local exception attributes; keep cause internally when needed. Do not expose it to an unauthorized user. |
| Logs not visible | Check effective logger level, handler configuration, pytest capture, stream, and whether code executed. `basicConfig` may be ignored in an already configured process. |
| Duplicate logs | Check root and child handlers and propagation; do not suppress all error reporting. |
| `caplog` empty | Set appropriate logger level with `caplog.at_level`; avoid reconfiguring/removing capture handlers. |
| Correct log but wrong exit status | Check CLI boundary and whether failure was caught and converted to zero. Logs do not decide status. |
| Different exception after reduction | Compare type/code, first violated contract and cause; restore previous reproducing specimen. |
| MRE works only on your machine | Record interpreter, dependency versions, OS, cwd, minimal config, encoding and fixture. Retest elsewhere only with authorization; do not claim universal compatibility. |
| Tests pass but reported defect persists | Verify collected tests, exact revision, input/representation, integration path, oracle and hidden state. |
| Unexpected `RecursionError` from deeply nested JSON | Outside the bounded teaching contract; do not generate stress payloads. Record residual limitation and defer hardening to M17. |

For nondeterministic failures, keep a record of observed frequency and conditions, not just a single successful run. Control time, input order and randomness where relevant; avoid adding arbitrary sleeps. Concurrency investigation requires M19/M20; a sequential reduction may remove the trigger entirely. Debugging instrumentation itself can perturb behavior. No full-system observability guarantee follows from basic logging.

## 11. Real engineering transfer and AI-assisted verification

| Discipline | Typical failure | Apply this lesson |
|---|---|---|
| Software/backend engineering | A valid request rejected by an adapter | Correlate safe error code to local reproduction; trace input through layers; verify API contract. |
| Data engineering | Batch rejects a legitimate zero or schema version | Reduce to a synthetic row; preserve parser behavior; compare original batch and reduced case. |
| ML engineering | Preprocessing changes missing/zero distinction | Inspect feature type and conversion path; use deterministic fixtures and independent feature oracle. |
| MLOps / DevOps / SRE | Scheduled job fails with a nested configuration error | Record job revision, exit status, bounded safe events and environment; reproduce locally, not against production. |
| GenAI / agent engineering | Tool-call arguments rejected or silently defaulted | Treat model output as untrusted; use synthetic arguments and local test doubles later, never replay actual external actions merely to debug. |
| AI infrastructure | Serving component fails after config or dependency change | Isolate the minimal component and runtime assumptions; preserve version/command evidence; distinguish model-quality failure from software exception. |

A software trace does not measure model quality, hallucination rate, drift or system reliability by itself. Later evaluation and platform disciplines add those methods.

**AI-assisted debugging workflow:** first reproduce and describe the contract yourself. Write at least two competing hypotheses and the experiment that discriminates them. Only then ask an AI to critique a *sanitized synthetic* MRE. Treat suggested edits and terminal commands as untrusted until reviewed. Compare the proposed change with the first violated assumption, check actual code/test diff, run the original red case on the old source if necessary, then run the same tests on the repair. Do not permit AI to remove failing tests, replace core behavior with mocks, weaken expected results, silently skip cases, upload logs or run unrelated shell commands. Check collection and exact revision. Explain the repair without AI and solve a variation independently. A plausible AI explanation or generated green transcript is not execution evidence.

## 12. Independent coding exercises and mini-project (no complete solutions)

Do these after G1–G3 without copying a solution. Every task uses the same scratch setup or a new private subdirectory, CPython 3.13 and pytest 9.0.2; no real data, network or production resources. Use small fixtures (at most 10 records or 4096 bytes), explicit UTF-8, narrow exception tests and reviewed fixed argv if a child is needed. Keep tests unchanged during corrective edits. For each activity submit a contract, hypotheses, red evidence, reduction history, minimal diff, green evidence and remaining risks. For an exercise that lacks I/O, file cleanup and configuration are not applicable; remove your own scratch artifacts when finished. Do not enable unsafe operations or alter system configuration to solve a problem.

### I1 — Wrong caller in a nested conversion (beginner)

**Purpose:** read a stack trace and prove where the invalid argument originates. **Prerequisites:** §§3–5, functions, exact keys. **Contract:** a record with `value` equal to decimal text `"8"` and `label` equal to `"sample"` should return integer 8; a missing value should be rejected with `KeyError`, and nonconvertible value text with `ValueError`. No mutation or logging of raw records. Save the following faulty starter as `exercise_i1.py` in your own scratch directory.

```python
def convert(text):
    return int(text)


def read_value(record):
    return convert(record["label"])


def calculate(record):
    return read_value(record)
```

Write a driver and pytest tests yourself. Use the dictionary `{'value': '8', 'label': 'sample'}`. Include a zero-text case, missing `value` with a present label, invalid value with a numeric label, and independent literal expectations. Run `python -m pytest -q test_exercise_i1.py`. Record the actual exception path. Reduce to the smallest call chain and demonstrate why patching the integer conversion is inappropriate. Hints: (1) inspect the argument at each caller; (2) use a differing label/value pair; (3) try a case where the faulty version returns a plausible but wrong value instead of raising. **Acceptance:** red case genuinely fails; report identifies the first incorrect argument; all required cases pass after a focused change; no input mutation and no full solution from AI. Unhandled expected exceptions in your driver should exit unsuccessfully; record them as failures, not passes.

### I2 — Error translation and safe diagnostics (intermediate)

**Purpose:** retain causality internally without leaking a dummy marker to ordinary logs. **Prerequisites:** §§5–6, pytest caplog. **Problem:** design `parse_count(text)` accepting only text convertible by Python `int(text)` for a nonnegative count from 0 to 100; explicitly reject non-str types with a domain `CountError` carrying code `TYPE`, conversion failure with `FORMAT`, out-of-range with `RANGE`. `TYPE`/`RANGE` need no cause; `FORMAT` must retain an explicit `ValueError` cause. Design `run_count(text)` returning a tuple `(status, value)` with `(0, count)` or `(2, None)` on known rejection; log exactly one ERROR event with code only on rejection and no exception info. Unexpected programming exceptions propagate. This is a new small interface; do not alter the quantity lab.

Representative oracles: `"0" → (0, 0)`, `"100" → (0, 100)`, `"101" → (2, None)`, `True → (2, None)`, `"SYNTHETIC_PRIVATE_MARKER" → (2, None)`. Use small strings at most 20 characters; this is an exercise assumption, not an implemented size-limit requirement. Create `count_adapter.py` and `test_count_adapter.py`. Write contract tests first, including one intentionally broken variant that logs exception details; verify the privacy check catches the marker or exception metadata, then restore correct safe event behavior. Hints: (1) decide type before conversion; (2) separate expected errors from unexpected bugs; (3) inspect caplog records, not just returned status. **Acceptance:** at least six representative cases, cause contract, exact event and level, marker absent, no exception metadata, no broad catch, controlled red/green evidence; explain which other diagnostic sinks remain untested.

### I3 — Reduction of a silent logic failure (intermediate)

**Purpose:** demonstrate MRE for wrong output without traceback. **Prerequisites:** lists, dictionaries, pure functions, AAA. **Problem:** implement a test driver around the supplied faulty `summarize_rows` function. Contract: `rows` is a list of dictionaries whose `count` field is an exact integer in [0,100]; a valid list returns a fresh dictionary with `records` equal to the number of rows and `total` equal to the sum of all counts. Empty list returns both zero; invalid rows are explicitly rejected (the starter does not implement this). Keep valid-input diagnosis separate from the later validation task.

```python
def summarize_rows(rows):
    selected = [row for row in rows if row["count"]]
    return {"records": len(selected), "total": sum(row["count"] for row in selected)}
```

Use a four-row fixture with counts `[3, 0, 5, 0]` and hand oracle `{'records': 4, 'total': 8}`. Create `row_summary.py`, `test_row_summary.py`, and a small local driver. Compare stdout/return value and status; reduce to the fewest valid rows that preserve the record-count violation; demonstrate a nonzero-only contrast. Then correct the logic and implement required validation separately, with tests for `True`, missing key, negative, 101, empty input and no mutation. Decide and document the exception type before coding; use explicit validation, not production asserts. Hints: (1) ask which rows are selected; (2) identify the field whose oracle is violated; (3) the total alone is insufficient. **Acceptance:** one failing count assertion even though program runs normally, minimal counterexample, justified correction, separate validation changes and tests, no mutation, all intended cases pass. Report any untested cases rather than promising universal correctness.

### P1 — Independent mini-project: Reproducible Feature Intake Incident

**Objective:** investigate a faulty miniature feature-ingestion pipeline and deliver a reproduction package a teammate could run. **Level:** intermediate; estimated 60–90 minutes. This is a lesson exercise, not a new official project folder and not a solution to the later M09 capstone. Use a private scratch workspace with `feature_intake.py`, `test_feature_intake.py`, `repro.py`, `incident-notes.md` and optional synthetic fixture; no additional curriculum entries. Use a JSON list (max 10 rows, max 4096 bytes) of feature records with an integer `score` in [0,100] or ASCII decimal text of 1–3 digits. The input path is a trusted local lab path; invalid type, missing value, invalid text, out-of-range, malformed file or unreadable file must reject the batch with a documented domain code or controlled file error; no mutation, partial output or raw input logs. Output is a new ordered list of integer-score dictionaries, with extra fields discarded. Empty batch yields `[]`. Use explicit UTF-8, bounded read, `with` and clear CLI status 0/2; unexpected errors propagate. This does not claim hostile-filesystem or full parser hardening.

**Starter defect:** implement the contract using a pure parser and separate loader/CLI. In a disposable version intentionally introduce exactly one defect *different from the guided truthiness expression*: e.g. change the upper-bound predicate so 100 is rejected. Have a peer choose the defect if available; otherwise create it after writing independent expectations, then switch to investigator mode and do not inspect the diff until you have evidence. Preserve the clean baseline privately. A known seeded defect is a simulation; do not misrepresent it as a discovered production incident. If you identify another defect, report it separately.

**Test plan (minimum):** 0, 100, `"007"`, empty batch; -1, 101, bool, missing, malformed JSON, oversized fixture; mixed valid/invalid batch with no partial output; exact-byte boundary; marker absent from safe event; real local loader plus a child CLI smoke test with timeout. Expected examples: `[{"score": "007"}, {"score": 100}] → [{"score": 7}, {"score": 100}]`; `[{"score": 1}, {"score": 101}] → rejection, no output`; empty list → `[]`. Establish oracles first. Choose appropriate levels and test only the relevant collaborators; no mocking of the function being verified.

**Implementation and investigation:** (1) write the contract and test matrix, including exception codes; (2) create baseline implementation and verify; (3) preserve test hashes/diff, inject defect in a separate scratch copy; (4) reproduce via CLI and targeted test; (5) capture chain and a sanitized event, form at least two hypotheses and test them one at a time; (6) reduce file to list to record to minimal expression if signature remains; (7) run standalone `repro.py` using only stdlib and synthetic data; (8) correct demonstrated cause only; (9) rerun targeted, full and original CLI; (10) independently explain root cause, risk and boundary trade-offs. Run `python -m pytest --collect-only -q` then `python -m pytest -q` from project scratch root. Optional child process execution: use fixed Python argv, no shell, timeout 5 seconds and tiny output. If unable to use a child, record the E2E blocker rather than marking it passed.

**Deliverables:** source, tests, minimal specimen, sanitized reproduction commands, input and independent output oracle, error signature, hypothesis table, red/green actual results, version record, test diff and unresolved limitations. **Acceptance:** all applicable requirements have checks; seeded defect detected at expected boundary; at least two reduction steps preserve signature; before/after MRE and original interface demonstrate correction without changing tests; negative behavior intact; no credentials or private data; no partial result; independent explanation without AI. Do not use this project as evidence of production hardening or ML model evaluation. Reviewer supplies a new defect variation or unseen valid/invalid synthetic case. If no reviewer exists, prepare a self-check with a new input chosen before running and label it self-reviewed, not external approval.

## 13. Knowledge assessment — answer independently

1. What distinguishes a failure, defect, exception and error? Give a case where an exception is specified behavior.
2. Why can a traceback's deepest frame point to a symptom rather than the root cause?
3. In what order do ordinary Python exception frames appear? What information is normally missing?
4. Compare implicit context, explicit cause and `from None`; what attributes retain the relationship?
5. Why prefer bare `raise` for a simple re-raise? When might you translate an exception?
6. What is the difference between `logger.error` and `logger.exception`? When does exception information become a disclosure risk?
7. Describe logger, record, handler and formatter; explain how levels and propagation can affect output.
8. Why is an exit status not determined by a logging level? Give an example of silent incorrect success.
9. What makes an MRE complete and minimal? How do you verify that it still represents the original failure?
10. Why is `0 or ''` a potential defect? Contrast missing, bool, integer zero and text zero under the lab contract.
11. How would you test the hypothesis that JSON conversion causes the observed zero failure?
12. Why run both the MRE and the original broader regression after a fix?
13. Which diagnostic fields should you exclude or replace before sharing with an AI service or public tracker?
14. Why is a marker absent from one log test not a comprehensive confidentiality guarantee?
15. What should you do if your teammate cannot reproduce an intermittent failure with your MRE? Describe an evidence-preserving plan.

Write answers in your own words; include at least one executable or hand-traced counterexample for questions 2, 4, 8, 10 and 14. No answer key is supplied before your attempt. Review the relevant sections only after making your first attempt, then revise with reasoning rather than memorizing definitions.

## 14. Mastery verification and evidence record

### 14.1 Reproduction/incident template (copy into your own notes)

```text
Issue title (behavior, not speculative cause):
Date/time with timezone; investigator; revision/source identity:
Environment (OS, CPython version, pytest version, relevant configuration):
Authorized scratch scope; synthetic-data statement:
Requirement ID / expected behavior / independent oracle:
Exact command and working-directory assumptions:
Minimal synthetic input and format:
Actual stdout/stderr, status, exception type/code, relevant frames/cause:
Sanitized artifact location (do not include secrets or raw production records):
Failure signature and repeatability (attempts, successes, failures):
Hypotheses (prediction -> experiment -> actual observation -> disposition):
Reduction log (change, same signature?, evidence, restore if not):
First violated assumption and causal explanation:
Correction (before/after source diff, scope):
Regression commands, collection counts, actual red/green results:
Neighboring/invalid/integration checks; test diff (unchanged?):
Resource cleanup, remaining risks, untested configurations:
Independent variation and explanation (AI use, if any, after attempt):
Disposition: NOT RUN / NEEDS REWORK / BLOCKED / READY FOR REVIEW
```

Example issue summary (illustrative, not a learner result): “Numeric zero rejected by intake adapter; expected integer 0 accepted. Direct domain call succeeds. Standalone synthetic MRE shows an explicit `IntakeError(QUANTITY)` caused by decoder rejection. Investigate raw argument before conversion. Full batch/CLI regression required.” Do not report a root cause before evidence establishes it. Keep internal protected diagnostics separate from external issue text; only necessary sanitized artifacts should be shared. Use the official shared evidence/test plan templates if available; this compact note is an instructional aid, not a replacement for an approved template.

### 14.2 Lesson completion gate

- [ ] Readiness diagnostic completed independently; able to explain truthiness, call stack and narrow exception contract.
- [ ] G1–G2 completed with own actual records: nested frames, four chain tests, logging detail versus safe event.
- [ ] G3 reproduced, diagnosed by observations and competing hypotheses, reduced and repaired; full suite and original CLI reverified; tests not weakened.
- [ ] All three independent exercises attempted and reviewed, with failing evidence and independent correction.
- [ ] Mini-project satisfies its applicable acceptance criteria or explicitly records blockers.
- [ ] At least 12 of 15 assessment answers correct on review, with questions 2, 4, 9, 12, 13 and 14 correct regardless of total. This is a proposed lesson study threshold, not institutional policy.
- [ ] Independently demonstrate a new synthetic variation and explain why the chosen fix addresses the cause, without AI assistance.
- [ ] Evidence packet records actual versions, observations, status, tests and unresolved risks; contains no sensitive data; temporary resources handled responsibly.

If any critical practical evidence or safety requirement is missing, mark BLOCKED or NEEDS REWORK, revisit the specific section and retry with new evidence. No green test count alone establishes mastery. The module-level project and completion gate later assess broader abilities; reading this lesson or receiving a reviewed document is not completion of those activities.

## 15. Summary and subsequent learning progression

A traceback provides a causal investigation starting point, not a full explanation. Chaining keeps domain failures connected to lower-level exceptions. Logging supplies selected diagnostic events but may hide or disclose too much depending on configuration. An MRE preserves the essential failure while removing irrelevant complexity. Effective debugging relies on an independent requirement, controlled evidence, a falsifiable hypothesis and a focused repair verified against both the original and reduced cases. Protect sensitive data at every step.

This lesson closes the planned topic sequence for SC02; practical mastery still requires your own evidence. Next in the prescribed sequence is `07-mocking-and-test-doubles.md` under `SC03-Test-Doubles-and-Isolated-Test-Environments/`. There you will isolate collaborators deliberately rather than removing essential behavior indiscriminately. Proceed only after meeting the current prerequisites and applicable curriculum completion requirements.
