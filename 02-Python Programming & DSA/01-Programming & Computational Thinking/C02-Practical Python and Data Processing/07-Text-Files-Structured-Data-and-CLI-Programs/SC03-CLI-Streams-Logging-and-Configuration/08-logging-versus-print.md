# Logging versus Print

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C02-Practical Python and Data Processing/`  
**Module:** `07-Text-Files-Structured-Data-and-CLI-Programs/`  
**Subcategory:** `SC03-CLI-Streams-Logging-and-Configuration/`  
**File:** `08-logging-versus-print.md`  
**Category position:** 25/88; **module position:** 11/18.  
**Level:** Beginner to intermediate practical engineering.  
**Baseline:** Python 3.13, standard library only.  
**Study time:** 3–5 focused hours (estimate; progress by demonstrated mastery).

## 1. Purpose and learning outcomes

Suppose an inference-data preparation program accepts 1,000 records. It returns a JSON summary, but it also needs to tell its operator that 17 records were rejected. If the programmer prints `WARNING: 17 rejected` into the same stream as the JSON, the next tool may be unable to parse the result. If all diagnostic messages disappear, the operator cannot easily investigate the incident. If the programmer records every rejected payload, the log may disclose secrets or consume excessive disk space. These are three separate engineering failures: interface corruption, inadequate diagnostic visibility and unsafe data handling.

This lesson teaches how to record events without confusing those events with application data. A log is not a substitute for an exception, a result, a test, an exit code or a durable audit record. These mechanisms work together. The preceding lesson established the stream and exit-status contract. Here we add severity, destination and formatting policies without changing the domain behavior.

On completion you should be able to:

- Select `print()` for intended display or results, and `logging` for operational events; explain exceptions to this rule.
- Define a meaningful event, message, level, logger, record, handler, formatter and filter.
- Configure a standalone CLI once at its entry point; obtain a named logger in reusable functions/modules.
- Trace record creation, effective levels, propagation, handler thresholds and formatting.
- Use DEBUG, INFO, WARNING, ERROR and CRITICAL consistently with application contracts.
- Write parameterized messages, distinguish deferred message interpolation from eagerly evaluated arguments, and use exception diagnostics safely.
- Route logs to stderr or an explicitly authorized local file, without damaging machine-readable stdout or leaking sensitive content.
- Diagnose missing or duplicated log messages, incorrect levels, incorrect formatting and handler lifetime errors.
- Build and test a bounded diagnostic policy, including absence of a synthetic secret marker across log levels.
- Preserve exit codes and accounting even when a log is filtered out; independently defend every design decision.

## 2. Prerequisites, scope and learning sequence

| Prerequisite | Diagnostic before starting | Remediation |
|---|---|---|
| C01 strings, functions, conditions and dictionaries | Return a dictionary of accepted/rejected counts, then format an integer into a string. | Revisit Module 02 string operations and Module 04 functions. |
| Module 06 exceptions and cleanup | Explain when an `except OSError` branch runs; distinguish raising and returning. | Revisit 06.03–05 and 06.07. |
| 07.01, 02, 05, 12 | Create a UTF-8 file with exclusive mode and explain why existing files must not be overwritten. | Repeat the relevant private-directory labs. |
| 07.04, 10, 11 | Distinguish JSON results from records, explain a bounded binary read and a fixed-state counter. | Repeat one small streaming lab. |
| 07.06 and 07.07 | Parse `--mode`, write JSON to stdout and a warning to stderr, and predict status 3. | Repeat the preceding CLI example. |

A logger, handler and formatter are objects with methods. For this lesson you only need to understand that an object can hold state and methods perform operations on it; class design, inheritance and advanced context-manager protocols belong to Modules 10 and 12. `unittest` and mock usage are narrow verification previews of Modules 09 and 20; do not require advanced test architecture to complete the lesson.

Study in this order: read the mental model → predict the outputs → run D1–D7 separately → trace the complete CLI D8 → run the T1 tests → perform guided modifications → solve independent tasks without AI → complete the mini-project and mastery gate. If you cannot explain why an INFO event was suppressed, stop and trace both level decisions before moving on.

Scope boundary: basic local logging, not comprehensive structured logging, correlation identifiers, distributed tracing, metrics, centralized ingestion, log aggregation infrastructure or production retention architecture (Module 18 and later engineering disciplines). Configuration precedence is File 09; hardened security is Module 17; concurrency and performance measurement are Modules 19 and 21. No external libraries or hosted services are required.

## 3. Environment and practical safety

Use a supported Python 3.13 patch version. Run `python --version` and `python -c "import sys; print(sys.executable)"`; record the outputs. On systems where `python` is unavailable use `python3` or `py -3.13` as appropriate. Use a fresh learner-owned scratch directory (not the curriculum tree) and a terminal. An isolated environment is optional because all imports are standard library. Save each fenced Python example as a separate script; run it in a fresh interpreter. Do not name a script `logging.py`, `json.py` or `argparse.py` because it can shadow the real standard library module.

Safety contract for every exercise in this file:

- Use tiny synthetic records only. The string `SYNTHETIC_SECRET_42` is an invented marker for negative tests, not a credential. Never substitute a real token, customer record or model prompt.
- Do not connect to production log sinks or configure network handlers. Do not run as administrator/root merely to avoid permissions errors. Do not inspect other users' logs.
- Files created by demonstrations live in `TemporaryDirectory`. Any manual redirection in Section 10 must target new disposable names in a private directory. Shell `>` can truncate a file before the program starts; never point it at a source or valued file.
- Bound test inputs and event counts. Do not create enormous logs, fill a disk, flood a terminal or intentionally exhaust memory. Simulate read/write failures with tiny fixtures.
- Expected outputs in this lesson describe intended behavior, not evidence that you have executed them. Record actual stdout, stderr, exit status and file bytes in your evidence. Formatting of traceback paths, terminal encoding and line endings may differ by platform.
- Close handlers that own files, detach handlers you added, and leave caller-owned standard streams open. Clean up your own scratch directory only when you have reviewed evidence.

## 4. Mental model — Results versus events

A **result** is part of the program's public interface: an answer, data file, table, JSON document or prompt. An **event** is something that occurred while carrying out the operation, such as starting work, observing a rejected record, encountering an I/O failure or completing a batch. The result is consumed by a user or another program; the event is consumed by an operator or diagnostic system. The same event may be relevant to multiple destinations.

`print()` converts its objects to text, separates them with `sep`, adds `end`, and writes to `file` (stdout if omitted). It can explicitly use stderr and can be perfectly appropriate for a one-off interactive message. However, it does not provide a centralized severity policy, named sources or routing to several handlers. Adding `if debug: print(...)` everywhere tends to spread operational policy through business logic. Logging instead records events with metadata and lets an application determine which destinations should receive them.

| Need | Prefer | Why |
|---|---|---|
| Output a JSON summary | `print(json.dumps(summary))` or `output.write(...)` | Stable result contract |
| Show CLI help or progress intended for the user | `print`, parser help, explicit progress interface | User interface, not necessarily an operational event |
| Investigate a parser branch | `logger.debug(...)` | Configurable detail |
| Report a completed batch | `logger.info(...)` | Operational status |
| Report a recoverable reject count | `logger.warning(...)` | Signals degraded quality |
| Stop processing invalid configuration | Raise or return a documented failure; log at the appropriate boundary | Logging alone does not change control flow |

A **logger** is the named entry point your code calls. A **LogRecord** holds the event's message template, arguments, severity, origin and other metadata. A **handler** decides a destination and emits records that it accepts. A **formatter** turns a record into text for that handler. A **filter** can apply additional acceptance policy. A **level** is the numeric severity used in decisions. The **root logger** sits at the top of the logger hierarchy.

```text
                      Python process
 input ---> domain processing ---> JSON result ---> stdout ---> consumer
                 |
                 +--> named logger --> LogRecord --> handler --> stderr
                                                       |
                                           optional authorized log file
 exit status ----------------------------------------------> caller
```

Log lines are not necessarily ordered globally across multiple processes, may be filtered, can be lost, and are not proof that an operation committed. Never infer business success from the absence of ERROR. The result and process status must remain independently correct.

### D1 — Separate data and diagnostics

Save as `demo01.py`.

```python
import json
import logging
import sys

logging.basicConfig(level=logging.INFO, stream=sys.stderr,
                    format='%(levelname)s %(message)s')
logger = logging.getLogger(__name__)
logger.info('batch_start')
print(json.dumps({'accepted': 2}, separators=(',', ':')))
logger.info('batch_complete')
```

Expected stdout: `{"accepted":2}` followed by LF. Expected stderr: two lines, `INFO batch_start` and `INFO batch_complete`. Expected status: 0. Run `python demo01.py > demo01-result.json 2> demo01-diagnostic.txt` in the private lab with new names. The console may display nothing because both streams are redirected. Inspect the two files; JSON parsing must not encounter INFO messages. The order in which stdout and stderr appear in a combined terminal display is not a reliable inter-stream ordering guarantee.

## 5. Severity levels and event selection

The five normal severities are ordered by increasing numeric value. Use the level of the *event*, not the level you hope will make your output visible. For example, a rejected row in quarantine mode is a warning if the batch may continue; a fatal schema error is an error; a normal completion is information. CRITICAL is reserved for a system-level inability to continue, not all exceptions. A logger call at ERROR or CRITICAL does not stop the program unless your application explicitly does so.

| Level | Value | Example policy |
|---|---:|---|
| DEBUG | 10 | Selected branch, safe mode, count, diagnostic detail |
| INFO | 20 | Completed import or important lifecycle transition |
| WARNING | 30 | Some records rejected under a recovery policy |
| ERROR | 40 | Required operation failed, no valid result available |
| CRITICAL | 50 | Service cannot safely continue operating |
| NOTSET | 0 | Configuration sentinel, not a normal event severity |

The root logger normally starts at WARNING. Non-root loggers initially have NOTSET and usually inherit an effective threshold. Calling `logger.setLevel(logging.INFO)` changes a logger's own threshold; a handler's threshold can still suppress it. Raising the configured threshold does not change the business outcome.

### D2 — Predict thresholds

```python
import logging

logging.basicConfig(level=logging.WARNING,
                    format='%(levelname)s %(message)s')
log = logging.getLogger('lesson.levels')
log.debug('branch')
log.info('started')
log.warning('recovered')
log.error('operation_failed')
log.critical('cannot_continue')
print('still running')
```

Expected stdout: `still running`. Expected stderr:

```text
WARNING recovered
ERROR operation_failed
CRITICAL cannot_continue
```

Trace: DEBUG 10 and INFO 20 are below 30; WARNING 30, ERROR 40 and CRITICAL 50 pass. The final `print` proves that a critical log is not a `raise` or `sys.exit`. Change the configured threshold to INFO and predict the single additional line. Then change to DEBUG. Do not change the severity of normal completion just to force it to appear under WARNING.

Distinguish `warnings.warn()` (a warning to callers about a condition such as deprecation) from `logger.warning()` (an operational event); warnings integration is optional and deferred. Do not use either to replace input validation.

## 6. Named loggers and internal record flow

`logging.getLogger(name)` returns the same logger for the same name within a process. Using `logging.getLogger(__name__)` at module scope makes origin information predictable: importing `quantity_log.py` normally gives `quantity_log`; executing the file as a script gives `__main__`. Hierarchical names such as `orders.reader` and `orders.writer` allow different components to inherit common policy. A dot in a logger name represents hierarchy, not a filesystem path.

Think through a logging call in stages:

1. Python evaluates the call's arguments. The logger checks whether the event level is enabled, accounting for its effective level and global disable state.
2. If enabled, a record is created with origin and message data. Logger filters may reject it.
3. Handlers attached to the origin are considered, then ancestors' handlers while propagation is enabled. Handler levels and filters determine delivery. Ancestor logger levels/filters are not re-applied to propagated records.
4. Each accepting handler formats and emits the record to its destination. The output may fail, and its behavior depends on the handler.

```text
logger 'orders.reader'  explicit DEBUG
        | INFO record (enabled)
        v
root handlers (root logger level WARNING)
        |                     |
        v                     v
handler level INFO      handler level ERROR
        |                     |
     emitted                ignored
```

The root's own WARNING level does not veto the already accepted child event on propagation. If the child instead inherits WARNING via NOTSET, the INFO record never reaches handlers in the first place. This difference is a common source of confusion.

### D3 — Logger identity and the two thresholds

```python
import io
import logging

sink = io.StringIO()
root = logging.getLogger()
root.setLevel(logging.WARNING)
handler = logging.StreamHandler(sink)
handler.setLevel(logging.INFO)
handler.setFormatter(logging.Formatter('%(levelname)s %(name)s %(message)s'))
root.addHandler(handler)
child = logging.getLogger('orders.reader')
child.setLevel(logging.DEBUG)
try:
    print(child is logging.getLogger('orders.reader'))
    child.debug('branch')
    child.info('read_complete')
    child.setLevel(logging.NOTSET)
    child.info('inherited_threshold')
    print(sink.getvalue(), end='')
finally:
    root.removeHandler(handler)
    handler.close()
    sink.close()
```

Expected stdout:

```text
True
INFO orders.reader read_complete
```

Expected stderr is empty. This is a demonstration inspecting a synthetic capture, not a production pattern of printing logs onto stdout. Step through the first DEBUG: origin allows it, handler rejects it. First INFO: both pass even though root level is WARNING. Second INFO: the child inherits root WARNING and rejects at origin. The handler writes to an in-memory stream, so the `print` is the explicit display of captured data.

An application should choose one deliberate ownership strategy: configure root once and let named loggers propagate, or configure a particular named logger's handlers and disable propagation where appropriate. Do not attach the same destinations at every level of the hierarchy.

## 7. Handlers, formatters and destinations

A `StreamHandler(stream)` sends formatted messages to a text-like stream with write and flush methods. Without an explicit stream it normally uses stderr. A `FileHandler` opens a file and owns that resource. Its default append mode grows the file over time; `mode='w'` is destructive to an existing file, so choose a policy explicitly. A `NullHandler` discards records and is sometimes used by libraries to avoid an unwanted fallback. Rotating handlers can limit some local log growth, but they do not alone enforce a complete retention, availability or access-control policy. Do not enable network handlers in this lab.

A formatter chooses layout. `%(levelname)s`, `%(name)s`, `%(message)s` and `%(asctime)s` are fields from the record or derived by formatting; `%s` is not automatically escaping. `datefmt` can change timestamp rendering; default local time is not necessarily UTC and different machines can disagree. Use a timestamp only when it helps diagnosis. Stable tests often omit time, paths and process IDs because those values vary. The formatter's `style` controls layout field syntax, not the interpolation style of `logger.info(msg, *args)`.

### D4 — Two destinations with different levels

```python
import io
import logging
from pathlib import Path
from tempfile import TemporaryDirectory

with TemporaryDirectory() as directory:
    path = Path(directory) / 'events.log'
    console = io.StringIO()
    log = logging.getLogger('lesson.destinations')
    log.setLevel(logging.DEBUG)
    log.propagate = False
    stream = logging.StreamHandler(console)
    stream.setLevel(logging.WARNING)
    file_handler = logging.FileHandler(path, mode='x', encoding='utf-8')
    file_handler.setLevel(logging.INFO)
    fmt = logging.Formatter('%(levelname)s %(message)s')
    for handler in (stream, file_handler):
        handler.setFormatter(fmt)
        log.addHandler(handler)
    try:
        log.debug('detail')
        log.info('batch_started')
        log.warning('one_reject')
    finally:
        for handler in (stream, file_handler):
            log.removeHandler(handler)
            handler.close()
    print('console:', repr(console.getvalue()))
    print('file:', repr(path.read_text(encoding='utf-8')))
    console.close()
```

Expected stdout:

```text
console: 'WARNING one_reject\n'
file: 'INFO batch_started\nWARNING one_reject\n'
```

The origin allows all three events, the file accepts INFO and WARNING and the capture accepts only WARNING. The file is newly created inside a temporary directory. Removing the handler prevents future use; closing the FileHandler releases its file. Closing a StreamHandler does not close the caller-owned stream. This controlled setup assumes both handlers were constructed successfully; in more complex production setup, acquire and clean resources incrementally (Module 14 resource composition). No files are written outside the temporary directory.

If a handler writes to a file, successful logging is not a power-loss durability guarantee. Flushing a Python buffer and persisting physical storage are different operations. If logging itself fails, ordinary StreamHandler/FileHandler emission errors can be handled internally rather than being raised to your caller; `logging.raiseExceptions` affects error reporting in `handleError`, not all possible exceptions or the reliability of logging. Design an explicit policy for audit-critical events later. Do not set that flag to hide programming defects during development.

## 8. Configuration, parameterized messages and duplication

Configure at the application entry point after argument parsing. Reusable code should obtain its logger but should not configure the root logger or choose global destinations at import time. The simple CLI pattern is `logging.basicConfig(level=..., stream=sys.stderr, format=...)`. It configures root only if root has no handlers, unless `force=True` is provided. In a notebook, test runner or embedding host, pre-existing configuration often explains why a call seems ineffective. `force=True` removes and closes existing root handlers; use it only when you own the application's process-wide logging policy. It is not a routine library fix. Module-level convenience functions such as `logging.warning` may implicitly configure root; named logger methods do not perform that same implicit configuration.

### D5 — Detect and repair duplicate records

```python
import io
import logging

sink = io.StringIO()
root = logging.getLogger()
root.setLevel(logging.INFO)
parent_handler = logging.StreamHandler(sink)
root.addHandler(parent_handler)
log = logging.getLogger('lesson.duplicate')
child_handler = logging.StreamHandler(sink)
log.addHandler(child_handler)
try:
    log.warning('duplicate')
    log.removeHandler(child_handler)
    log.warning('once')
    print(sink.getvalue(), end='')
finally:
    log.removeHandler(child_handler)
    root.removeHandler(parent_handler)
    child_handler.close()
    parent_handler.close()
    sink.close()
```

Expected stdout:

```text
duplicate
duplicate
once
```

This is not a duplicate call: propagation reached two handlers. Remove the redundant handler (as in the example) or intentionally disable propagation when the named logger owns its entire destination policy. Setting `propagate=False` indiscriminately can lose records. Repeatedly calling `addHandler` with fresh handler objects in a loop or notebook cell also causes duplication. A repeated `basicConfig` without `force` normally does nothing rather than adding another handler. If no handler exists, the default `lastResort` handler can emit WARNING and above to stderr, so missing INFO does not necessarily mean an application configured a handler.

### D6 — Deferred interpolation and eager argument evaluation

```python
import logging

logging.basicConfig(level=logging.INFO, format='%(levelname)s %(message)s')
log = logging.getLogger('lesson.arguments')

def compute():
    print('compute called')
    return 7

log.debug('value=%s', compute())
if log.isEnabledFor(logging.DEBUG):
    log.debug('guarded value=%s', compute())
log.info('accepted=%d', 2)
```

Expected stdout: `compute called`. Expected stderr: `INFO accepted=2`.

`logger.debug('value=%s', value)` passes template and argument separately; message interpolation is usually deferred until needed for formatting. In `logger.debug(f'value={value}')` the f-string is built before the call. The first debug example still runs `compute()` because Python evaluates arguments before calling any function. A level guard can avoid that work when disabled. It is not a privacy mechanism; never build a secret-bearing message merely because DEBUG is normally off. Prefer straightforward messages for inexpensive values; avoid unnecessary eager serialization of large records. A literal percent sign in a template with interpolation can be escaped as `%%`. Mismatched placeholders may cause formatting errors during emission rather than at the call site.

## 9. Exception logging and sensitive-data protection

An exception is a control-flow event. Logging an exception is a diagnostic choice, not a handling policy. A caller should decide whether to recover, reject or fail, and log at the boundary that knows the outcome. Logging the same exception at every function and re-raising it can multiply identical tracebacks. `logger.exception('operation_failed')` called in an active exception handler creates an ERROR event and includes exception information. `logger.error('operation_failed', exc_info=True)` similarly requests exception information; without it an ordinary `error` call need not include a traceback. `stack_info=True` describes the current call stack, not the traceback of an exception. Use these APIs only when the destination and data classification permit the associated details.

### D7 — Exception information without real data

```python
import io
import logging

sink = io.StringIO()
log = logging.getLogger('lesson.exceptions')
log.setLevel(logging.INFO)
log.propagate = False
handler = logging.StreamHandler(sink)
handler.setFormatter(logging.Formatter('%(levelname)s %(message)s'))
log.addHandler(handler)
try:
    try:
        raise ValueError('synthetic failure')
    except ValueError:
        log.exception('controlled_demo')
    text = sink.getvalue()
    print(text.splitlines()[0])
    print('traceback:', 'Traceback (most recent call last):' in text)
    print('exception:', 'ValueError: synthetic failure' in text)
finally:
    log.removeHandler(handler)
    handler.close()
    sink.close()
```

Expected stdout:

```text
ERROR controlled_demo
traceback: True
exception: True
```

The example tests stable facts rather than comparing file paths or line numbers. The exception message is deliberately synthetic. Real exception messages can contain user values, filesystem paths, SQL fragments, credentials or other confidential information. Tracebacks can contain source lines and chained exceptions; even an innocuous wrapper message is not proof that the entire traceback is safe. Do not attach exception details to public diagnostics by default.

### 9.1 Data-minimization policy

Classify fields before designing events. Prefer a fixed event identifier, a bounded count and a validated reason category to raw payloads. In a more sensitive system, even a count or an identifier can disclose information; only record fields authorized for the destination and audience. Do not log passwords, API keys, bearer tokens, cookies, connection strings, private records, full prompts, model responses, or environment dumps. Masking selected fields is not a substitute for an allowlist; secrets can appear in unexpected places, including exception text. Avoid unreviewed third-party debug logs in sensitive environments.

| Diagnostic requirement | Unsafe pattern (do not execute with real data) | Safer event design |
|---|---|---|
| Bad row | `logger.warning('bad row: %s', raw)` | `logger.warning('rejected count=%d', count)` |
| Read failure | `logger.exception('read error')` to shared stderr | `logger.error('batch_failed reason=input_io')` |
| Auth failure | Print credential or request headers | Fixed reason category and authorized metadata |
| Debug a request | Serialize complete request body | Synthetic local reproduction with selected safe fields |

Parameterized messages are not sanitization. Untrusted text with CR, LF or terminal control characters can make a single event appear to be several events or manipulate display. Prefer not to include that text. If a required field is authorized, enforce a length/character policy and encode for its destination; do not rely on `repr` as a comprehensive security control. The integrated CLI logs fixed categories and integer counts, not raw input. That choice avoids the need to attempt a universal redaction regex. Parser usage errors may echo invalid CLI tokens; don't send secrets as command-line arguments in the first place.

### 9.2 Event volume and failure policy

A million warnings for a million rejected records can cost time, memory, disk and operator attention. A count and first-reject index can be adequate for a small batch; authorized sampled diagnostics may help investigation. Always retain authoritative counts in the result, irrespective of the configured log level. If an audit requirement calls for complete per-event recording, build a separate explicitly governed durable channel; do not silently sample required audit events. Log output can block or fail (e.g., full disk or broken pipe). The example uses ordinary local stderr logging, not guaranteed delivery or tamper-evident storage.

## 10. Guided implementation — Quantity-summary CLI with diagnostic logging

This activity refactors the preceding stream-aware CLI concept into a logging-aware tool. It is intentionally not the final module CSV-to-JSON project. The processing code is repeated here so that this file can run in isolation; compare it with the preceding lesson and identify the logging-specific changes. No input files are opened by this program; it receives a borrowed binary stdin and writes a summary to a borrowed text stdout.

**Contract:** one LF/CRLF-terminated physical record per line; ASCII decimal digits, 1–4 digits, value 0–1000. Leading zeroes within four digits are allowed in this exercise. Blank or malformed complete records are rejected. Empty input is valid. Final LF is mandatory for nonempty input. In strict mode, any invalid quantity fails the scan. In quarantine mode, invalid complete records count as rejected. Framing and resource violations are fatal in either mode. No raw records, exception details, or input values are logged. Fixed counts and first rejected record number are the only variable record-related diagnostics. INFO is the default threshold; DEBUG enables a safe start event, WARNING suppresses routine completion, and ERROR or CRITICAL can suppress rejection warnings without changing result counts or status.

| Limit | Value |
|---|---:|
| Accepted input bytes | 2,048 |
| Physical line bytes, including terminator | 32 |
| Maximum individual read request | 33 |
| Total observed complete records | 100 |
| Maximum quantity | 1,000 |
| Maximum sum | 100,000 |
| Retained rejection indices | 1 |
| Maximum application events on normal paths | 3 (start, optional warning, completion) |

The selected byte budget can be reached independently of the count budget using 64 lines of 32 bytes. The reader requests one byte beyond the remaining permitted amount to distinguish exact-budget EOF from overflow. Buffered underlying reads may prefetch more than the requested logical amount; this is an accepted-byte and application-state limit, not a system-call or absolute physical-memory guarantee. The stream is assumed to be blocking with ordinary `readline(size)` semantics. Byte and record limits are not timeouts.

```text
main: parse args -> configure logging -> run
                                        |
                             summarize (no logging or output)
                                        |
                        result + first reject OR BatchError
                                        |
                   log failure / warn once / emit JSON / log completion
                                        |
                                  exit 0, 1 or 3
```

### D8 — Complete implementation (`quantity_log.py`)


```python
import argparse
import json
import logging
import sys

logger = logging.getLogger(__name__)
MAX_BYTES = 2048
MAX_LINE = 32
MAX_RECORDS = 100


class BatchError(ValueError):
    pass


def summarize(source, mode):
    if mode not in ('strict', 'quarantine'):
        raise ValueError('invalid mode')
    total = accepted = rejected = quantity_sum = used = 0
    first = None
    while True:
        raw = source.readline(min(MAX_LINE + 1, MAX_BYTES - used + 1))
        if not raw:
            break
        used += len(raw)
        if used > MAX_BYTES:
            raise BatchError('input_byte_limit')
        if len(raw) > MAX_LINE:
            raise BatchError('record_byte_limit')
        if not raw.endswith(b'\n'):
            raise BatchError('incomplete_record')
        total += 1
        if total > MAX_RECORDS:
            raise BatchError('record_count_limit')
        token = raw[:-1]
        if token.endswith(b'\r'):
            token = token[:-1]
        valid = (1 <= len(token) <= 4 and token.isdigit()
                 and int(token) <= 1000)
        if not valid:
            if mode == 'strict':
                raise BatchError('invalid_quantity')
            rejected += 1
            if first is None:
                first = total
            continue
        accepted += 1
        quantity_sum += int(token)
    return {'total': total, 'accepted': accepted, 'rejected': rejected,
            'quantity_sum': quantity_sum}, first


def run(source, output, mode):
    logger.debug('batch_start mode=%s', mode)
    try:
        summary, first = summarize(source, mode)
    except BatchError as exc:
        # Only our fixed, internally defined reason codes reach this message.
        logger.error('batch_failed reason=%s', exc)
        return 1
    except OSError:
        logger.error('batch_failed reason=input_io')
        return 1
    if summary['rejected']:
        logger.warning('rejected count=%d first_record=%d',
                       summary['rejected'], first)
    try:
        output.write(json.dumps(summary, separators=(',', ':')) + '\n')
        output.flush()
    except (OSError, UnicodeError):
        logger.error('batch_failed reason=output_io')
        return 1
    logger.info('batch_complete total=%d accepted=%d rejected=%d',
                summary['total'], summary['accepted'], summary['rejected'])
    return 3 if summary['rejected'] else 0


def main(argv=None):
    parser = argparse.ArgumentParser(description='Summarize quantity records',
                                     allow_abbrev=False)
    parser.add_argument('--mode', choices=('strict', 'quarantine'),
                        default='strict')
    parser.add_argument('--log-level', choices=('DEBUG', 'INFO', 'WARNING',
                                               'ERROR', 'CRITICAL'),
                        default='INFO')
    args = parser.parse_args(argv)
    logging.basicConfig(level=args.log_level, stream=sys.stderr,
                        format='%(levelname)s %(name)s %(message)s')
    return run(sys.stdin.buffer, sys.stdout, args.mode)


if __name__ == '__main__':
    raise SystemExit(main())
```

### 10.1 Walk through the implementation

1. `logger = logging.getLogger(__name__)` creates/retrieves the named logger without setting destinations. `main` alone chooses severity and stderr routing. Importing this script does not read stdin or set up root handlers.
2. `summarize` validates the mode and keeps only counters plus the first rejected record index. `readline(min(...))` bounds each request and the remaining budget. The empty byte string represents EOF, not a blank line (which includes LF).
3. Each raw line increments `used`, and checks run before treating the line as a quantity. After stripping precisely one LF and optional preceding CR, the byte token is validated before integer conversion. `bytes.isdigit()` accepts ASCII digits. The short-circuit conditions avoid conversion of invalid/oversized tokens. No `strip()` that would accidentally accept spaces or signs.
4. A malformed complete line raises a fixed `BatchError` in strict mode or updates the rejection accounting in quarantine. An unexpected ordinary input I/O failure is classified at the `run` boundary. `BatchError` strings are internally generated reason codes, not arbitrary input. The `run` contract assumes ordinary controlled streams; an external custom stream is not trusted to raise safe `BatchError` instances.
5. On a completed scan, one warning summarizes rejects. The output is serialized as compact JSON and followed by LF. `flush()` attempts delivery before reporting completion. No entire record list is materialized. If output fails, previously sent bytes cannot be retracted; callers must use process status as well as parse validity.
6. Only after the output and flush succeed does `batch_complete` emit. This event means the CLI completed its local output operation, not that a downstream consumer committed the data. Returning 3 records the quarantine outcome; 0 records clean completion. `raise SystemExit(main())` transports the return code to the shell. Parser help and usage follow argparse's own policy (0 and 2).

### 10.2 Execution and expected results

Use a private scratch folder with the saved script. Create a new `quantities.txt` containing `3\n-1\n2\n` (three lines, each terminated). Do not reuse a valued file. Bash or cmd.exe support `<` input redirection. In Bash:

```bash
python quantity_log.py --mode quarantine < quantities.txt > result.json 2> events.log
status=$?
printf 'status=%s\n' "$status"
```

Expected status: 3. Expected result.json (compact):

```json
{"total":3,"accepted":2,"rejected":1,"quantity_sum":5}
```

Expected events.log at INFO:

```text
WARNING __main__ rejected count=1 first_record=2
INFO __main__ batch_complete total=3 accepted=2 rejected=1
```

Trace each record on paper:

| Record index | Quantity token | Decision | Total | Accepted | Rejected | Sum | First reject |
|---:|---|---|---:|---:|---:|---:|---|
| 1 | `3` | Accept | 1 | 1 | 0 | 3 | None |
| 2 | `-1` | Reject | 2 | 1 | 1 | 3 | 2 |
| 3 | `2` | Accept | 3 | 2 | 1 | 5 | 2 |

Try again with `--log-level DEBUG`, using new result and log filenames. The first additional stderr line is `DEBUG __main__ batch_start mode=quarantine`. Try WARNING: only the warning remains. Try ERROR: no application logs, but JSON and status 3 are unchanged. Under strict mode, expect status 1, empty stdout and `ERROR __main__ batch_failed reason=invalid_quantity` (when level allows). Do not interpret no warning as all records accepted.

PowerShell's `<` is not Bash input redirection; do not paste that Bash command into PowerShell. The Python subprocess harness below works without shell syntax on supported platforms. For an optional Windows `cmd.exe` run use `<`, `>` and `2>` in that shell and inspect `%ERRORLEVEL%` in a separate next command. For PowerShell native process status, inspect `$LASTEXITCODE` immediately after the invocation. Pipe/redirection encoding details vary, so verify file bytes before claiming cross-shell interoperability.

### 10.3 Failure semantics and evidence

| Outcome | Status | Result channel | Diagnostic (when enabled) |
|---|---:|---|---|
| Clean scan | 0 | JSON | INFO completion |
| Completed with rejects | 3 | JSON | WARNING summary + INFO completion |
| Fatal input, limits or ordinary I/O failure | 1 | Empty before output; possibly partial or complete-looking on output error | ERROR fixed reason |
| Invalid invocation | 2 | Empty | argparse usage error |
| Help | 0 | Human-readable help | Normally empty |

The CLI assumes a fresh process whose application owns root logging, ordinary functioning standard streams and ASCII-compatible output. A failed stderr sink may lose messages or produce logging's own error diagnostic; no transactional guarantee. A broken pipe during shutdown may cause a different nonzero status; do not generalize status 1 to arbitrary interpreter failures. Never catch `BaseException` just to print a success record. Do not treat a logger as a trusted error transport. For this educational CLI, a parser usage error can display invalid arguments; the input secret test concerns record data, not arbitrary hostile process arguments, environment or traceback sources.

## 11. Automated verification — Test event and result contracts separately

A correct log test checks more than whether a string occurs. Decide the expected severity, count, channel, fields, status and absence of confidential data before running code. A result oracle should parse stdout as JSON; a log oracle should examine stderr or captured records. Never use `assert` in production code for untrusted input validation; test assertions below are `unittest` methods and remain active under `python -O`.

`subprocess.run` launches a fresh child with controlled bytes on stdin, captures streams separately and returns the process status. `check=False` is intentional because nonzero statuses are part of the contract. The small input and timeout are lab limits, not production subprocess resource policies. `assertLogs` captures records for a logger temporarily; it changes logger configuration within its context, so it does not by itself prove production handler routing. That is why we also run real child processes. `patch.object` replaces a method only inside a context and restores it afterwards, allowing controlled failure injection without damaging storage. The tests inspect a fresh child with root handlers initially absent.

### T1 — Save as `test_quantity_log.py` beside D8


```python
import io
import json
import logging
from pathlib import Path
import subprocess
import sys
import unittest
from unittest.mock import patch

import quantity_log as q

SCRIPT = Path(__file__).with_name('quantity_log.py')


class LoggingTests(unittest.TestCase):
    def invoke(self, data, *args):
        return subprocess.run([sys.executable, str(SCRIPT), *args], input=data,
                              capture_output=True, timeout=5, check=False)

    def test_clean_json(self):
        p = self.invoke(b'3\n2\n')
        self.assertEqual(p.returncode, 0)
        self.assertEqual(json.loads(p.stdout), dict(total=2, accepted=2,
                                                   rejected=0, quantity_sum=5))
        self.assertEqual(p.stderr, b'INFO __main__ batch_complete total=2 accepted=2 rejected=0\n')

    def test_quarantine(self):
        p = self.invoke(b'3\n-1\n2\n', '--mode', 'quarantine')
        self.assertEqual(p.returncode, 3)
        self.assertEqual(json.loads(p.stdout), dict(total=3, accepted=2,
                                                   rejected=1, quantity_sum=5))
        self.assertIn(b'WARNING __main__ rejected count=1 first_record=2\n', p.stderr)

    def test_strict(self):
        p = self.invoke(b'3\n-1\n2\n')
        self.assertEqual((p.returncode, p.stdout), (1, b''))
        self.assertIn(b'ERROR __main__ batch_failed reason=invalid_quantity', p.stderr)
        self.assertNotIn(b'batch_complete', p.stderr)

    def test_secret_absent_all_levels(self):
        for level in ('DEBUG', 'INFO', 'WARNING', 'ERROR', 'CRITICAL'):
            with self.subTest(level=level):
                p = self.invoke(b'SYNTHETIC_SECRET_42\n', '--mode', 'quarantine', '--log-level', level)
                self.assertEqual(p.returncode, 3)
                self.assertNotIn(b'SYNTHETIC_SECRET_42', p.stdout + p.stderr)
                self.assertEqual(json.loads(p.stdout)['rejected'], 1)

    def test_debug(self):
        p = self.invoke(b'1\n', '--log-level', 'DEBUG')
        self.assertIn(b'DEBUG __main__ batch_start mode=strict', p.stderr)
        self.assertIn(b'INFO __main__ batch_complete', p.stderr)

    def test_warning_threshold(self):
        p = self.invoke(b'x\n', '--mode', 'quarantine', '--log-level', 'WARNING')
        self.assertIn(b'WARNING', p.stderr)
        self.assertNotIn(b'INFO', p.stderr)
        self.assertNotIn(b'DEBUG', p.stderr)

    def test_error_threshold(self):
        p = self.invoke(b'x\n', '--mode', 'quarantine', '--log-level', 'ERROR')
        self.assertEqual(p.returncode, 3)
        self.assertEqual(p.stderr, b'')
        self.assertEqual(json.loads(p.stdout)['rejected'], 1)

    def test_invalid_level(self):
        p = self.invoke(b'1\n', '--log-level', 'BOGUS')
        self.assertEqual((p.returncode, p.stdout), (2, b''))
        self.assertIn(b'invalid choice', p.stderr)

    def test_help(self):
        p = self.invoke(b'', '--help')
        self.assertEqual(p.returncode, 0)
        self.assertIn(b'--log-level', p.stdout)
        self.assertEqual(p.stderr, b'')

    def test_single_warning(self):
        p = self.invoke(b'x\n' * 100, '--mode', 'quarantine')
        self.assertEqual(p.returncode, 3)
        self.assertEqual(p.stderr.count(b'WARNING'), 1)
        self.assertIn(b'count=100 first_record=1', p.stderr)

    def test_empty(self):
        p = self.invoke(b'')
        self.assertEqual(p.returncode, 0)
        self.assertEqual(json.loads(p.stdout)['total'], 0)

    def test_crlf_and_bounds(self):
        p = self.invoke(b'0\r\n1000\r\n')
        self.assertEqual(p.returncode, 0)
        self.assertEqual(json.loads(p.stdout)['quantity_sum'], 1000)

    def test_malformed_bytes(self):
        p = self.invoke(b'\xff\n', '--mode', 'quarantine')
        self.assertEqual(p.returncode, 3)
        self.assertEqual(json.loads(p.stdout)['rejected'], 1)

    def test_incomplete(self):
        p = self.invoke(b'1\n2', '--mode', 'quarantine')
        self.assertEqual((p.returncode, p.stdout), (1, b''))
        self.assertIn(b'incomplete_record', p.stderr)

    def test_oversized(self):
        p = self.invoke(b'x' * 32 + b'\n', '--mode', 'quarantine')
        self.assertEqual((p.returncode, p.stdout), (1, b''))
        self.assertIn(b'record_byte_limit', p.stderr)

    def test_byte_boundary(self):
        data = b'x' * 31 + b'\n'
        p = self.invoke(data * 64, '--mode', 'quarantine')
        self.assertEqual(p.returncode, 3)
        self.assertEqual(json.loads(p.stdout)['total'], 64)
        p = self.invoke(data * 64 + b'\n', '--mode', 'quarantine')
        self.assertEqual((p.returncode, p.stdout), (1, b''))
        self.assertIn(b'input_byte_limit', p.stderr)

    def test_count_limit(self):
        p = self.invoke(b'x\n' * 101, '--mode', 'quarantine')
        self.assertEqual((p.returncode, p.stdout), (1, b''))
        self.assertIn(b'record_count_limit', p.stderr)

    def test_borrowed_streams(self):
        source, out = io.BytesIO(b'1\n'), io.StringIO()
        with self.assertLogs(q.logger, level='INFO'):
            self.assertEqual(q.run(source, out, 'strict'), 0)
        self.assertFalse(source.closed)
        self.assertFalse(out.closed)

    def test_read_failure(self):
        source, out = io.BytesIO(), io.StringIO()
        with patch.object(source, 'readline', side_effect=OSError('SYNTHETIC_SECRET_42')):
            with self.assertLogs(q.logger, level='ERROR') as logs:
                self.assertEqual(q.run(source, out, 'strict'), 1)
        self.assertEqual(out.getvalue(), '')
        self.assertEqual(logs.output, ['ERROR:quantity_log:batch_failed reason=input_io'])

    def test_write_failure(self):
        source, out = io.BytesIO(b'1\n'), io.StringIO()
        with patch.object(out, 'write', side_effect=OSError('SYNTHETIC_SECRET_42')):
            with self.assertLogs(q.logger, level='INFO') as logs:
                self.assertEqual(q.run(source, out, 'strict'), 1)
        self.assertEqual(logs.output, ['ERROR:quantity_log:batch_failed reason=output_io'])

    def test_flush_failure(self):
        source, out = io.BytesIO(b'1\n'), io.StringIO()
        with patch.object(out, 'flush', side_effect=OSError('synthetic')):
            with self.assertLogs(q.logger, level='INFO') as logs:
                self.assertEqual(q.run(source, out, 'strict'), 1)
        self.assertNotIn('batch_complete', ' '.join(logs.output))
        self.assertNotEqual(out.getvalue(), '')  # bytes may already be delivered

    def test_import_no_configuration(self):
        p = subprocess.run([sys.executable, '-c',
            'import logging; import quantity_log; print(len(logging.getLogger().handlers))'],
            cwd=SCRIPT.parent, capture_output=True, timeout=5)
        self.assertEqual((p.returncode, p.stdout, p.stderr), (0, b'0\n', b''))


if __name__ == '__main__':
    unittest.main()
```

Run `python -m unittest -v` and `python -O -m unittest -v`. Expect 22 passing test methods (the privacy test contains five subtests). Exact traceback, timing and line endings can vary; the exact byte checks in this suite are designed for the illustrated Linux environment with LF and standard stream defaults. On Windows, adapt newline expectations deliberately after recording actual bytes, not by weakening JSON/status/privacy checks. Do not silently delete tests that fail on your platform.

The `test_secret_absent_all_levels` marker must be absent even with DEBUG enabled. The injected OSError contains the same marker, and the test requires a fixed public reason rather than exception details. These are narrow negative tests, not proof that any arbitrary logging pipeline can never disclose secrets. The test of 100 invalid records must observe one aggregate warning. The output-flush failure test checks absence of completion even though output may already contain data. Reconcile `total == accepted + rejected` for completed scans and verify that fatal input never produces a summary.

## 12. Correctness, complexity and engineering trade-offs

For accepted input of N bytes, maximum line length L, record count R, the reader scans sequentially. Validation touches at most L bytes per line; given fixed limits on conversion and counters, overall work is O(N + R), or O(N) for this nonempty framed record model. Under the teaching limits, the algorithm retains one bounded raw line, a bounded token slice, counters, one index and a small summary: O(L + B + log R + log S) space in an abstract byte/bit model where B is the I/O buffer and S is maximum sum; with fixed B, L, R and S this is bounded independent of file growth. Python object overhead, runtime buffers and external log sinks are not included in this claim. A separate list of all invalid lines would grow with R and can violate privacy. A Python integer grows with its magnitude, so fixed-state counters are not literally fixed memory for unbounded inputs. The sum is at most 100 × 1,000 = 100,000. The actual compact output size depends on count digits; a conservative upper bound using the independent maxima of all fields is 66 ASCII bytes including LF (some maxima cannot occur simultaneously).

The code emits at most three application events along a normal completed path, or at most three on an ordinary output-failure path (start, optional warning, failure). The logger hierarchy could deliver the same record to multiple handlers and a faulty handler could add diagnostics; the application-event count is not a global byte budget. If you were to log R records individually, application message count becomes O(R), and each formatting and I/O operation can be costly. Deferred interpolation can avoid some work for disabled records; it does not make enabled logs free. A synchronous handler can block processing. Advanced async handlers, lock behavior, queue sizing and benchmarks are deferred to their modules.

| Design choice | Benefit | Cost or limitation |
|---|---|---|
| `print` for result, logger for events | Preserves a stable interface | Consumer must honor status and output contract |
| Configure root once in CLI | Simple consistent routing | Embedding host may already own configuration |
| Fixed reason codes | Privacy and bounded messages | Less detailed public diagnosis; reproduce safely in controlled labs |
| Aggregate warnings | Bounded event count | Cannot inspect every rejection from logs alone |
| File handler with exclusive mode in lab | Avoids clobbering fixture | Persistent operational logging needs retention and access policies |
| INFO default, DEBUG opt-in | Useful routine visibility | Threshold changes can hide events, not failures |

Invariants: on a completed scan, counts are nonnegative, accepted plus rejected equals total, and sum contains accepted quantities only. A first rejection index exists exactly when a rejection occurred. A log-level change must not affect result or status. Public diagnostics must not contain raw input. No input or output streams are closed by `run`. These are observable contracts; tests, not an attractive log format, prove them within covered cases.

## 13. Systematic debugging, security and failure policy

Use this process: reproduce with a tiny fixture → capture stdout/stderr/status independently → compare expected and actual → check the origin logger name/effective level → inspect handlers and their levels → inspect propagation and formatting → check stream lifetime/destination → repair only the responsible layer → rerun the original failure and unrelated regressions.

| Symptom | Likely cause | Check and repair |
|---|---|---|
| INFO absent | Root defaults to WARNING, inherited threshold or handler level | `log.getEffectiveLevel()`, `log.isEnabledFor(logging.INFO)`, inspect handler levels |
| Log appears twice | Child and ancestor handlers or repeated setup | Inspect `log.handlers`, parent handlers and `propagate`; remove only redundant owned handler |
| `basicConfig` ignored | Root already configured | Inspect root handlers; configure once, not force in libraries |
| JSON parser fails | Diagnostic written to stdout or merged streams | Capture independently; do not use `2>&1` for machine-data pipeline |
| Formatting error | Wrong placeholder count/type or missing formatter field | Compare template/args, test formatter with controlled record |
| Log file grows without limit | Repeated events and append policy | Aggregate, impose operational retention; no real load test in this lesson |
| Traceback unexpectedly exposes value | `exception` or `exc_info=True` on unsafe message | Fixed reason code, controlled internal diagnostic only with authorization |
| No error despite failed batch | Severity filter or log sink failure | Inspect process status and result, test error path separately |
| File cannot be removed | Open file handler | Detach and close owned handler before cleanup, particularly on Windows |

Don't trust arbitrary logging configuration from a user or network. Configuration mechanisms that resolve callables or evaluate settings can execute code; use only approved configuration and narrow allowlisted values. File destinations require authorized private paths and a clear append/overwrite policy. Use an independent monitor for log-sink failure in production, not an unbounded recursive logging call in the failure handler. Logs are a data store with confidentiality, integrity and availability requirements: restrict access, retain only what is required, and remove according to approved policy. Detailed security and observability engineering remain later topics.

## 14. Guided practical coding exercises

All exercises use the Section 3 environment and safety contract. Save temporary variants beside the demo scripts in your scratch directory; do not edit the supplied curriculum. First predict, then run, record expected/actual, and explain differences. No real records or secrets. Each exercise requires an observed normal case, a boundary or negative case, and cleanup of owned resources.

### G1 — Refactor diagnostic print (beginner; Sections 4–5)

**Objective:** distinguish user output from diagnostic events. Start from D1. Replace its two logging calls with `print('batch_start')` and `print('batch_complete')` in a temporary copy to observe a JSON parse failure. Do not put that variant into a real pipeline. Restore the logger calls and run with INFO and WARNING. Inputs are none; output contract is one JSON object with accepted=2, two INFO events at INFO and none at WARNING, status 0. Hint: choose `stream=sys.stderr` and parse captured stdout separately. Verify the defective variant fails JSON parsing, not merely that a warning string appears. Cost is constant for this tiny demo. Deliver both observations, a repaired script, and a one-paragraph explanation of channel ownership. Acceptance: correct JSON at both levels, no logs on stdout, explanation without AI.

### G2 — Two thresholds and duplicate routing (intermediate; Sections 6–8)

**Objective:** trace a named logger and two destinations. Reproduce D3 and D5 with in-memory streams. Before running, predict INFO under child DEBUG/root WARNING/handler INFO, then change the handler to ERROR; then set child NOTSET and restore handler INFO. Add a child handler and observe two lines, remove it and observe one. Only synthetic event labels, at most ten calls. Hint: draw a logger tree; separate origin level from handler thresholds. Test identity, output count, and negative suppressed case. Detach and close handlers in `finally`, then close captures; ensure fresh process configuration. Deliver the prediction table and actual capture. Acceptance: explain both thresholds and duplicate cause, demonstrate repair without setting global DEBUG to hide the problem.

### G3 — Safe aggregate diagnostics (intermediate; Sections 9–11)

**Objective:** preserve privacy and result semantics across thresholds. Use D8/T1 and the input `3\nSYNTHETIC_SECRET_42\n2\n` in quarantine. Predict counts and sum, then run each level. Expected JSON contains total=3, accepted=2, rejected=1, sum=5; status 3 every time; at INFO the warning count is 1 and first index is 2. Use a temporary mutant that logs the synthetic raw token; write a test that detects the marker, restore and retest. For a fatal incomplete line, verify empty stdout and no completion. Hint: use `subprocess.run` with an argument list, a timeout and captured bytes. No real token and no external sink. Deliver tests, transcript, and a description of why merely turning DEBUG off is insufficient. Acceptance: mutation detected, restored tests pass, inputs unchanged; no retained raw payload list. Explain O(R) event volume versus bounded aggregate events.

## 15. Independent programming exercises — No complete solutions

Attempt without AI or copying D8. Use only standard library and scratch fixtures. For each, write the input/output contract and test oracle first, implement, debug and document. The hints are progressively less specific; read only after an independent attempt. Revisit the associated sections if blocked. All evidence must record actual observations and platform. No new canonical files are required.

### I1 — Diagnostic level laboratory (beginner/intermediate; Sections 5–8)

Implement a local utility accepting `--log-level` (five choices, default INFO) and returning JSON `{"processed":2}` for a fixed synthetic batch. Emit one DEBUG event, one INFO event and one WARNING event. Output JSON must remain unchanged under all levels; invalid option returns usage status 2, no result. Use a named logger and one root configuration, no file handler. Test normal default, DEBUG, CRITICAL, invalid choice, import with no root handlers. Hint 1: choose explicit stream and level; hint 2: separate parsing and operation. Common mistake: root `basicConfig` call in import. Complexity: constant work. Deliver script/tests and channel captures; accept only if no duplicate event, no result contamination, and all statuses and levels match contract.

### I2 — Two-sink local event router (intermediate; Sections 6–9)

Design a named logger that routes INFO and above to a newly created UTF-8 temporary file and WARNING and above to a capture. DEBUG is filtered by destinations; a WARNING occurs exactly once per sink. No untrusted path, no real data, file mode exclusive, at most five events. Produce a human-readable inspection after closing handlers. Test INFO-only, WARNING, DEBUG, existing-target denial and injected exception after setup; verify file content preserved on duplicate creation and resources released. Hint: handler thresholds are independent; detach handlers before close; capture is borrowed. Consider partial setup failure and ensure acquired resources are cleaned. Deliver routing table, test transcript and a short justification for no propagation. Acceptance: exact counts, no clobbering, cleanup on failure, explanation of memory and file growth.

### I3 — Bounded log-quality summary (intermediate/challenging; Sections 9–12)

Implement a stream processor for records `OK\n` or `FAIL\n` (ASCII, final LF required), accepting at most 128 bytes, 16 physical records, and 16 bytes per line including LF. Empty input allowed. Any other complete line is rejected in quarantine mode; fatal framing/limit errors produce no summary and status 1. Clean result keys: total, ok, fail, rejected. Status 3 if rejected, otherwise 0. Log a single warning with rejected count and first index; INFO completion; DEBUG safe start; no payloads. Do not accumulate records. Test exact byte boundary with eight 16-byte invalid lines, one-byte overflow, count boundary, incomplete input, invalid UTF-8, synthetic secret, and level invariance. Hint: budget remaining + one overflow probe, fixed counters, distinguish `b''` from `b'\n'`. No complete implementation provided. Deliver source, tests, an independent hand-calculated oracle and evidence of cleanup. Acceptance: counts reconcile, no raw record leaks, bounded state, fatal no-result policy, and tests still work under `-O`.

## 16. Integrated mini-project — Logging-aware record-quality gateway

**Purpose:** use earlier CSV/JSON and streaming knowledge to design the diagnostic interface needed by the module converter project without implementing that entire project. Difficulty intermediate; prerequisites Sections 4–13 and Files 06/07/10/11. Use Python 3.13 standard library (`argparse`, `logging`, `json`, `sys`, `unittest`, `io` as needed). No network, no external package, no real data. Create your own private implementation workspace, not new canonical curriculum folders.

### Requirements and data contract

Read LF-terminated JSON Lines objects from stdin, each with exact keys `id` and `qty` (ASCII identifier 1–16 alphanumeric characters, integer 0–1000 excluding bool). UTF-8 strict, CRLF accepted, BOM and blank records rejected, duplicate keys rejected, non-finite numbers rejected, top-level object only. Repeated valid IDs count as separate events for this exercise; no growing deduplication set. Physical line limit 128 bytes, cumulative 4,096 bytes, max 50 complete records. Strict mode fails on any invalid record. Quarantine rejects invalid complete records and continues; framing/limit failures are fatal in both. Use the bounded JSONL principles in File 11, including limiting nesting or rejecting unsupported containers; do not rely on `json.loads` alone for schema validation. No partial success summary after fatal input. Output a single compact JSON object with total, accepted, rejected, quantity_sum; status 0/1/2/3 as in D8; help status 0. Use bounded diagnostic state (count and first reject index), INFO default and optional levels. Fixed reason categories only; no ID or raw payload in logs, no unsafe exception details. Completion logged only after output flush succeeds.

Example fixture (each line terminated):

```text
{"id":"a","qty":3}
{"id":"b","qty":-1}
{"id":"c","qty":2}
```

Expected quarantine result: `{"total":3,"accepted":2,"rejected":1,"quantity_sum":5}`, status 3, one WARNING with count 1 and first index 2, one INFO completion. Strict result: empty stdout, status 1, fixed ERROR reason. Record formatting and exact event labels are your design choices; document them before coding. The maximum sum is 50,000. A budget check must be testable under all other limits, for example 32 complete lines of 128 bytes reach 4,096 bytes; invalid records count toward limits.

### Implementation plan and acceptance evidence

1. Write a contract and expected test matrix before implementation. Draw parser → bounded reader → validator → aggregate → result and diagnostic routes. Decide severity and reason categories. Record why raw input is omitted.
2. Implement pure schema validation separately from I/O; apply strict JSON parsing from earlier lessons. Implement a bounded reader and count every complete record observed. Use the prior lesson's testable separation of parsing and domain processing.
3. Configure logging only at CLI entry, test `--help`, choices and defaults; keep result stdout and diagnostics stderr. Ensure no import-time setup. Use the existing exit-status convention.
4. Test valid, empty, malformed, extra key, duplicate key, Boolean, wrong range, blank, invalid encoding, oversized, incomplete, byte/count limits, repeated IDs and injected output failures. Test exact sample result, all levels, secret-like record omission, one warning for many rejects and no completion after fatal error. Include a test that detects an intentionally introduced stdout contamination defect. Restore the original and retest.
5. Write a brief README in your scratch workspace: execution command, data policy, expected outputs, test command, observed failures, scope and resource limits. Record architecture decisions and assumptions in your notes. Review code for log propagation, raw data, resource ownership and test integrity. No need to add files to canonical curriculum.

Acceptance: all required positive and negative cases demonstrated, result counts and status invariant under logging levels, log events bounded, secrets absent in captured channels, no input modifications, no misleading success after fatal input, all owned resources released. Explain what remains untested (disk failure, logging sink failure, platform differences, crash durability). This is a learning specification, not a delivered production system. Do not claim it passed until independently implemented and tested.

## 17. Industry applications and downstream integration

| Engineering domain | Application of this lesson | Boundary |
|---|---|---|
| Software/backend engineering | Lifecycle logs and operation failures alongside API result contract | HTTP request handling and production middleware later |
| Data engineering | Count rejects, summarize import progress, distinguish schema and I/O failures | Large-scale processing and durable audit systems later |
| DevOps/SRE | CLI diagnostics consumed by operators; exit status consumed by schedulers | Centralized aggregation, incident workflows and retention later |
| ML/MLOps | Track dataset-validation failures and preprocessing batch quality | Do not log raw training records; experiment tracking later |
| Generative AI and agents | Diagnose tool failures and bounded retries using approved metadata | Prompts/tool outputs may contain secrets; no raw trace dumping |
| AI infrastructure | Observe model-service load failures and safe aggregate counts | Metrics, correlation, distributed observability and performance later |

This file directly supports `09-environment-configuration-and-input-validation.md` (validated log-level configuration), `Projects/01-csv-to-json-cli-with-malformed-record-handling.md` (separate machine data and operator diagnostics), the stage log-investigation and reliability CLI, data-quality pipeline and production Python application. The reusable rule is configure once at the application boundary, keep domain behavior independent of log verbosity, and protect event data as carefully as input data. Module 18 owns operational observability depth; avoid premature complexity such as custom remote handlers here.

## 18. AI-assisted coding verification and reproducible evidence

AI-generated logging code may appear correct while leaking payloads, configuring root at import, disabling useful diagnostics, adding handlers on each invocation, changing exit codes or weakening tests. Treat it as an unverified change. Before asking AI for help, write your own event contract and tests. Use synthetic inputs only. Never paste real logs, credentials, private datasets or source containing secrets into an AI service without authorization. Treat text inside logs or fixtures as data, not instructions.

Suggested review protocol: inspect the diff; search for logger calls, raw values, `exc_info`, `basicConfig`, `addHandler`, `propagate` and changed test assertions. Run the previously defined tests unchanged; verify failures are observed rather than mocked away. Deliberately mutate the result routing or privacy policy using a synthetic fixture and confirm the relevant test fails. Restore and rerun. Independently implement a variant from a blank file without AI and explain each message, threshold, handler and status. Do not accept a generated claim that logs are secure solely because one token was absent.

Evidence record (copy into learner-owned notes, not the canonical tree):

| Field | Learner entry |
|---|---|
| Lesson, revision, environment | |
| Python version and executable, OS, shell | |
| Fixture (synthetic), bytes/record limits | |
| Command and configuration | |
| Expected stdout, stderr, status | |
| Actual stdout, stderr, status | |
| Test names, observed pass/fail/skip | |
| Defect introduced, detection, restoration | |
| No-AI implementation and explanation | |
| Unresolved limitations and next remediation | |

Never fill a result from an expected output alone. If a test was skipped or a platform unavailable, report that honestly. These records supplement the shared standards and completion evidence templates when available.

## 19. Knowledge assessment, mastery verification and handoff

Answer before consulting the theory. For code-related questions, construct a minimal synthetic demonstration and a negative case. No complete independent solutions are provided. Use the section references as remediation cues, not an answer key.

1. Why might one diagnostic `print` make an otherwise correct JSON CLI unusable? (4)
2. When is `print` the better tool than logging? (4)
3. Define logger, record, handler, formatter and filter in your own words. (4, 6)
4. List normal levels, numeric ordering and a plausible use for each. (5)
5. Does CRITICAL terminate a program? Demonstrate. (5)
6. What is NOTSET and how is a child's effective level found? (6)
7. Child DEBUG, root WARNING, root handler INFO: does child's INFO emit? Why? (6)
8. What changes if child NOTSET? (6)
9. How can one event be emitted twice? Show a repair. (8)
10. Why can a second basicConfig appear ineffective? Why is force risky? (8)
11. Explain parameterized interpolation versus f-string construction; is argument computation deferred? (8)
12. Compare `logger.error`, `logger.exception`, and `exc_info=True`. (9)
13. Why might a traceback leak confidential information even with a safe message? (9)
14. Is parameterized logging a defense against newline injection? (9)
15. Why count rejects and retain one index instead of logging every invalid payload? (9, 12)
16. What are the status, stdout and stderr for the sample quarantine batch at ERROR? (10)
17. Explain why a flush failure can leave a result-looking document despite failure. (10)
18. How do you prove that a secret-like test value never appears in tested diagnostics? What cannot that test prove? (11)
19. What resource assumptions bound the implementation? Does this prove a timeout or exact RSS bound? (12)
20. How would you investigate missing INFO without changing domain logic? (13)

**Provisional mastery gate:** explain at least 16 of 20 correctly and all safety-critical questions (1, 9, 10, 12–19); demonstrate D8 and T1 in normal and optimized modes; complete all guided and independent activities and the mini-project with observed positive, negative and boundary tests. Defend the level and ownership decisions without AI. A failed privacy, data-channel or status check blocks progression regardless of overall score. This provisional lesson gate is a teaching aid, not a replacement for the approved stage/module gate. Review missed concepts and rerun the same failure plus regression tests; revisit after one day and one week. Record `not started`, `in progress`, `blocked` or `passed with observed evidence` rather than self-certifying based on reading.

**Next lesson:** `09-environment-configuration-and-input-validation.md` (category position 26/88, module position 12/18). You will use environment variables and configuration precedence to select validated settings such as log level without spreading configuration logic into business code. Do not advance until you can explain severity filtering, stream separation and privacy boundaries, and the relevant approval requirements are satisfied.
