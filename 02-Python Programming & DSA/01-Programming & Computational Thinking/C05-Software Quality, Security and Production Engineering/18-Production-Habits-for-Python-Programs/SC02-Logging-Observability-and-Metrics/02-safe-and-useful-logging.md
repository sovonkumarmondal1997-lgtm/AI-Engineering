# 02 — Safe and Useful Logging

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C05-Software Quality, Security and Production Engineering/`  
**Module:** `18-Production-Habits-for-Python-Programs/`  
**Subcategory:** `SC02-Logging-Observability-and-Metrics/`  
**File:** `02-safe-and-useful-logging.md`  
**Scheduled position:** 38/69 in the category; 04/18 in the module (supplied generation schedule).  
**Learning baseline:** Python 3.13; standard-library application, pytest for tests.  
**Level:** Foundation → intermediate, with production-oriented reasoning.  
**Suggested study effort:** 3–5 focused hours plus optional remediation and mini-project time (planning estimate, not a mastery guarantee).

## 1. Purpose and learning outcomes

Imagine a batch program that successfully finishes on your laptop but fails when scheduled overnight. Nobody was watching the terminal. The output file is missing. The operator must decide whether the input is invalid, the configuration is wrong, the filesystem failed, or there is a bug. A message that says only `Error` provides almost no information. A message that dumps the entire input, environment and traceback may reveal private records or API credentials. Neither is an acceptable engineering default.

Application logging is the deliberate recording of selected events from a running program. Its purpose is to help a human or an automated consumer understand what happened, where and with what outcome, with sufficient information to investigate problems without creating another security problem. A log is evidence of what the instrumentation reported, not independent proof of everything that actually happened.

This file advances the introductory logging work in Module 07 and applies the secret-protection controls of Module 17. The three preceding Module 18 topics define configuration, status and validated startup. Here you design the diagnostic interface alongside those contracts. The next topic, `10-structured-logs-correlation-ids-and-basic-metrics.md`, expands the events into structured records, correlation and basic measurements. This file does not implement a monitoring platform, distributed tracing, full audit infrastructure or incident-management system.

After studying and completing the practical work, you should be able to:

- Decide whether a fact belongs in a business result, an exception, a log or a separate operational measurement.
- Use `logging`, named loggers, standard levels, handlers, formatters and filters; trace a record through their respective gates.
- Configure the application entry point without mutating the logging policy of applications importing your code.
- Design stable event identifiers, accurate severity, actionable messages, safe context and bounded logging volume.
- Explain the differences between `error`, `exception`, `exc_info` and ordinary exception propagation.
- Avoid raw secrets, sensitive data, uncontrolled messages and log injection; explain the limits of redaction.
- Keep stdout machine-readable, stderr diagnostic, and process status truthful; distinguish rejected records from failed jobs.
- Verify logs at the record level and at the actual output boundary, including negative controls for disclosure, missing logs, wrong severity and false success.
- Reason about disk consumption, blocking I/O, duplicate events, retention, sink failures and the limits of local operational logging.
- Implement a changed requirement independently and defend the logging decisions without an AI-generated solution.

## 2. Prerequisites and how to study

| Prior curriculum | Required skill | Quick readiness check |
|---|---|---|
| Computer Fundamentals / OS, terminal and shell | Process, inherited environment, stdout/stderr, redirection | Explain why redirecting stdout does not necessarily redirect stderr. |
| M02–04 | Types, conditions, functions, dictionaries, formatted strings | Distinguish `0`, `False`, `None`, and `"0"`. |
| M06 exceptions and cleanup | `try`, `except`, `finally`, exception boundaries | Explain why catching an exception does not automatically mean the task recovered. |
| M07 SC03 | CLI streams, logging vs print, environment | Identify the output channel for a JSON CLI and for diagnostics. |
| M08, M09 | Isolated environment, pytest, `tmp_path`, monkeypatch, Arrange–Act–Assert | Write a test that detects an incorrect status instead of merely checking a string. |
| M16, M17.05 and M17.11 | Boundary separation and secret handling | Explain why `%s` or `repr=False` is not secret protection. |
| M18.01, .03 and .12 | Typed settings, explicit validation, status conventions | Predict whether a missing input is opened if configuration is invalid. |

If you cannot answer a readiness question, revise its owning topic and write a small local demonstration before working on the integrated lab. Knowledge of OpenTelemetry, monitoring servers, agents, cloud systems or ML models is not required.

Study sequence: predict the examples → run the mechanism demonstration → design an event contract before reading the main implementation → type and execute the guided program → construct independent test expectations → run the test suite → reproduce a deliberate defect → complete the independent variation and mini-project → record evidence. Do not judge understanding by reading code or seeing a green test count alone. All demonstrations use invented inputs, a private scratch directory and no network. Expected outputs below are illustrative unless expressly labeled as your own observations; record what your execution actually produced.

## 3. What logging is and what it is not

### 3.1 A running program has several interfaces

Consider a command-line program that processes an input list and returns a total. The result is the business interface. The caller may parse the result with another program. The logs are a separate diagnostic interface. The process exit status is a compact success/failure signal for the caller. Exceptions are a mechanism inside Python for transferring control when an operation cannot fulfill its contract.

```text
                         Python application
                                |
              +-----------------+------------------+
              |                 |                  |
        stdout / result    stderr / diagnostics  exit status
              |                 |                  |
         JSON consumer      human/operator      shell/scheduler
```

Do not use logs as a replacement for one of the other interfaces. An `ERROR` log does not set a nonzero process exit status. A nonzero exit status does not automatically write an application log. A program can print an incomplete result and fail later. A caller should check the status and then validate the result's format and semantics. A successful status says that the program reports success under its contract, not that every log was delivered or that all inputs were accepted.

| Mechanism | Typical use | Example |
|---|---|---|
| `print` or explicit stdout write | Return data or human-facing command result | JSON summary of accepted records |
| `logger.info` | Lifecycle or normal milestone | Batch processing finished |
| `logger.warning` | Recoverable issue that the operator may investigate | Invalid row rejected under a documented partial-acceptance policy |
| `raise` | Tell the caller that an operation cannot fulfill its contract | Configuration invalid |
| `warnings.warn` | Python warning, often about use of a library or API | Deprecation notice; distinct warning mechanism |
| Metric (preview) | Numeric aggregation over time | Number of failed jobs in a time interval |
| Audit record (preview) | Evidence of accountable, policy-relevant activity | Authorized administrative state change under dedicated protection and retention policies |

Diagnostic logging supports investigation of technical behavior: a developer may want to know that the parser returned 20 rows. Operational logging supports running the service: an operator needs to know that a job failed because input was unavailable and what action is appropriate. Security events support a separate security purpose and can overlap with operational events. An audit trail can require stronger delivery, integrity and access controls than ordinary diagnostic messages. Do not infer an audit trail from `logging.info` calls alone.

### 3.2 Vocabulary

| Term | Meaning in this lesson |
|---|---|
| Event | A selected occurrence or state transition, such as `BATCH_STARTED`. |
| Log record | Python object representing the event, including logger name, level, time, message template, arguments and possible exception metadata. |
| Message | Human-readable or machine-consumable representation of the event. |
| Severity | Classification of importance, not a measurement of business impact by itself. |
| Logger | Named entry point and routing node. |
| Handler | Delivers accepted records to a destination such as a stream or file. |
| Formatter | Renders record attributes as text or another output representation. |
| Filter | Selects records or, on supported versions, transforms them before delivery. |
| Sink | Destination ultimately receiving records, e.g. stderr collector or file. |
| Context | Approved fields that locate or explain the event. |
| Redaction | Removing or masking selected protected values. |
| Log injection | Untrusted data alters log structure or appearance, creating misleading or forged-looking records. |
| Retention | Policy describing how long logs remain and how they are disposed of. |

A log record is not necessarily a line in a file. One record may be sent to several handlers. One rendered exception record can span many lines. One handler may discard a record. A sink may fail. Distinguish these stages when counting events or investigating missing information.

## 4. Python's logging mechanism

### 4.1 Start with a named logger

The usual library pattern is to obtain a logger with `logging.getLogger(__name__)`. Inside a module named `orders.parser`, `__name__` gives a useful namespace. When running a file directly, `__name__` is `__main__`; you may deliberately choose a stable application name when a command needs a predictable operational identifier. Calling `getLogger` repeatedly with the same name normally returns the same logger in that interpreter. It does not create a new independent logger for each call.

For example, in a module that has imported `logging`:

```text
logger = logging.getLogger(__name__)
logger.info("event=BATCH_COMPLETE count=%d", count)
```

This is a fragment: `count` must already be a trusted bounded integer and a host application must have configured the logging destination. The call does not inherently write a file. A library usually should not choose the application's sinks or thresholds. A library that wants no default diagnostic output when unconfigured may install a `NullHandler` at its package namespace, leaving the application free to route records. Do not set up file handlers during import.

### 4.2 Standard severity levels

| Name | Value | A useful decision rule | Example |
|---|---:|---|---|
| DEBUG | 10 | Technical detail useful for diagnosis but not routine operations | Number of records parsed |
| INFO | 20 | Important normal milestone or state change | Valid startup, result successfully written |
| WARNING | 30 | Unexpected or degraded but permitted behavior | Invalid row skipped |
| ERROR | 40 | A requested operation failed or could not meet its contract | Required input unreadable |
| CRITICAL | 50 | Severe condition threatens continued operation or a critical invariant | Required safety subsystem unavailable; program cannot operate safely |
| NOTSET | 0 | Inheritance behavior for loggers; no severity cutoff for handlers | Child logger inherits parent threshold |

The default root level in an otherwise unconfigured interpreter is WARNING. The root is the ancestor of named loggers. The exact semantics of an event belong to your application, not to a universal fixed mapping: a rejected row can be a normal INFO event in one pipeline, a warning in a tolerant preview, or an ERROR in an all-or-nothing batch. Choose severity by consequences and required response. Not every exception deserves CRITICAL. Conversely, a permanent failure should not be called DEBUG simply to keep a dashboard quiet.

### 4.3 Record creation and dispatch, step by step

```text
  logger.info(template, arguments)
             |
  Is this logger enabled for INFO?
  (disabled/global disable/effective level)
       no -> return, normally no LogRecord
       yes
             |
  Create record (name, level, time, msg, args, optional exception data)
             |
  Originating logger's filters
             |
  Send to local handlers and, while propagate=True, ancestor handlers
             |
  For each handler: level threshold -> filter(s) -> formatter -> emit
             |
  stream/file/other sink (may block or fail)
```

1. A logger at NOTSET inherits the first non-NOTSET level of its ancestors; if a child specifies DEBUG, it may accept records below its parent's configured level. Global disabling and a logger's disabled flag can suppress records too.
2. If enabled, logging captures contextual metadata and the message arguments into a `LogRecord`. `msg` and `args` are retained until formatting; `getMessage()` combines them when needed. Avoid passing raw secrets even if you think a filter will remove them later.
3. The original logger's filters decide whether to proceed. Parent logger filters and levels are not rechecked for a propagated record. A parent handler's own threshold and filters still apply.
4. `propagate=False` stops traversal at that logger after its handlers have been considered. It does not disable local handlers. If no handlers are found, a fallback handler may emit WARNING or above to stderr in an otherwise unconfigured standard logging system; do not rely on this fallback as your application policy.
5. Each handler may render and deliver the record differently. Attaching the same handler at multiple points can produce duplicate output. Two handlers are intentional only when you have two separately defined destinations or policies.

For example: logger `orders.parser` at DEBUG, root at WARNING, root handler at INFO. `orders.parser.info(...)` can reach that handler because the child accepts INFO and the handler accepts INFO. The root level is not reapplied during propagation. If the child were NOTSET instead, it would inherit WARNING and INFO would be rejected before record creation. This distinction is central to diagnosing a logging system.

### 4.4 Handler, formatter and filter design

`StreamHandler` writes to a text stream and defaults to stderr if no stream is supplied. `FileHandler` opens a file and renders records to it. `logging.handlers` provides other destinations and rotation mechanisms. `Formatter` chooses representation using attributes such as `%(levelname)s`, `%(name)s`, `%(message)s` and `%(asctime)s`. Wall-clock timestamps are useful for locating an event. They can change due to clock corrections; use monotonic time for elapsed durations in the next topic. A trailing `Z` must mean UTC, not local time falsely labeled as UTC.

A handler filter can restrict a namespace (`logging.Filter("orders")` accepts `orders` and its descendants), select a permitted event, or enrich a record. A logger filter on a parent does not automatically screen all child records; attach controls to the relevant handler as well. Since Python 3.12 a filter can return a replacement `LogRecord` instead of altering the original. Before 3.12, a truthy record return is not treated as replacement; do not assume the same redaction behavior. The original record can still be visible to other handlers or in memory. Neither namespace routing nor log filtering authenticates the source of a record.

The `style` argument of `Formatter` selects its record-format syntax, not the message-template syntax used by `logger.info`. For ordinary logging calls use a constant percent-style message and pass separate arguments. This allows formatting to be deferred; it does not defer argument evaluation. Compare `logger.debug("size=%d", expensive_size())` with guarding the expensive calculation using `logger.isEnabledFor(logging.DEBUG)`. The function call itself happens before the logging call in the first case. The guard is an optimization, not a privacy boundary. Do not calculate sensitive information merely to decide whether to log it.

### 4.5 Guided mechanism demonstration — `logging_demo.py`

Purpose: predict and observe level inheritance, propagation, handler filtering and exception rendering. Create a new private scratch directory with this file. Use Python 3.13, no dependencies. Do not import and run this demonstration in a shared notebook process: it deliberately changes named logger state in a disposable interpreter. It closes the owned handler and buffer; process exit discards remaining logger state.

```python
# file: logging_demo.py
import io
import logging


def main() -> None:
    # A fresh, standalone demonstration; not a reusable logging configurator.
    stream = io.StringIO()
    parent = logging.getLogger("lesson")
    worker = logging.getLogger("lesson.worker")
    other = logging.getLogger("lesson.other")
    parent.setLevel(logging.ERROR)
    parent.propagate = False
    worker.setLevel(logging.DEBUG)
    other.setLevel(logging.DEBUG)
    handler = logging.StreamHandler(stream)
    handler.setLevel(logging.INFO)
    handler.addFilter(logging.Filter("lesson.worker"))
    handler.setFormatter(logging.Formatter("%(levelname)s %(name)s %(message)s"))
    parent.addHandler(handler)
    try:
        worker.debug("event=DETAIL")
        worker.info("event=READY count=%d", 2)
        other.warning("event=OTHER")
        try:
            raise RuntimeError("synthetic fixture unavailable")
        except RuntimeError:
            worker.exception("event=FIXTURE_FAILED")
        print(stream.getvalue(), end="")  # inspect the private captured buffer
    finally:
        parent.removeHandler(handler)
        handler.close()
        stream.close()


if __name__ == "__main__":
    main()
```

Run `python logging_demo.py`. Predicted essential output (the traceback path and line number vary):

```text
INFO lesson.worker event=READY count=2
ERROR lesson.worker event=FIXTURE_FAILED
Traceback (most recent call last):
    ...
RuntimeError: synthetic fixture unavailable
```

The DEBUG event passed the child threshold but failed the handler threshold. The INFO event passed both despite the parent's ERROR level, and the other namespace was rejected by the handler filter. The synthetic exception was rendered with its stack. This demo prints a private in-memory diagnostic buffer so you can see the result; the real CLI later directs logs only to stderr. Use only this invented exception, never inspect a live credential-bearing traceback.

**Guided changes:** predict what happens if the worker level is NOTSET; run a disposable copy and compare. Restore it. Then change only the handler threshold to WARNING; the READY message should disappear while the exception remains. Restore and remove only the namespace filter; the OTHER warning should now appear. For a duplicate demonstration in the private buffer, attach the same handler to the worker as well as the parent, then log READY once; expect two copies. Remove the extra attachment afterward. Capture the observed lines and explain each gate. If your observations differ, inspect `getEffectiveLevel()`, `propagate`, handler levels, and filters before making changes. Acceptance: baseline has exactly two events (plus traceback lines), and your recorded variations match your predictions or you explain discrepancies.

## 5. Configure logging at the application boundary

A configuration decision selects the destination, threshold, format, ownership and privacy policy of your logging interface. The preceding startup lesson showed how to resolve settings before opening operational resources. Apply the same principle here: choose a minimal trusted bootstrap diagnostic path, validate the effective logging settings, then configure normal logging. An invalid level must not quietly become an unrelated mode of operation. Bootstrap errors should use a small, fixed message that does not contain the bad setting.

| Technique | Appropriate use | Limitations |
|---|---|---|
| `logging.basicConfig(level=..., stream=..., format=...)` | Simple standalone CLI with one root destination | Normally does nothing if root already has handlers. `filename` and `stream` are alternatives. |
| `basicConfig(handlers=[handler], level=...)` | Entry point owns explicitly constructed handlers | Cannot combine `handlers` with `stream` or `filename`. The application's lifetime owns the handlers. |
| Explicit `setLevel`, `addHandler`, `setFormatter`, `addFilter` | Fine control over specific named loggers or destinations | Must manage lifetime, propagation and duplicate configuration. |
| `logging.config.dictConfig` | Larger applications with declarative configuration | Trusted configuration only; can construct objects and invoke factories, and may affect existing loggers. |

Calling `basicConfig(force=True)` removes and closes existing root handlers before configuring again. This can destroy pytest's capture handler or a host framework's logging. Use it only if the process owner intentionally replaces the policy; never as a routine fix in imported modules. The core lab uses `basicConfig` once in a fresh interpreter, without force. In a web server, notebook or test runner, the surrounding application usually owns root configuration. An embedded caller can use the lab's `run` function with an appropriately configured logger instead.

Typical settings contract: `APP_LOG_LEVEL` is absent → INFO default; explicitly supplied value must be one of DEBUG, INFO, WARNING or ERROR, uppercase. The lab intentionally excludes CRITICAL as a selectable threshold because doing so would hide expected ERROR diagnostics. Empty strings and unknown values are invalid. This is a local choice, not a Python restriction. In deployments where required security events must be retained even when verbosity changes, use a separately controlled policy and sink. Restrict who may change diagnostic settings and record approved changes without recording secrets. The rest of the Module 18 configuration workflow can be extended to include this setting; this lesson's standalone example deliberately uses only an environment setting to avoid re-teaching precedence.

## 6. Design messages that help someone act

### 6.1 Begin with operational questions

Before adding a logging call ask: Who will need this event? What decision can they make? Can a stable event code represent this condition? What small, safe context will distinguish failures? Will a high-volume path cause repeated messages? Is this the right boundary to report the failure, or will another caller report it again?

Consider a message `error in data`. It does not identify the failed action, whether a retry is possible, or the scope. A better lab event is `event=INPUT_UNAVAILABLE action=CHECK_LOCAL_INPUT`. A record rejection might say `event=ROW_REJECTED row=2 reason=QUANTITY_INVALID`. The row index is meaningful only relative to the input for that run; it is not a customer identifier and must not be treated as a globally unique reference. It is also context-dependent: even a row index can be sensitive when tied to protected data. Our input is synthetic and local.

Design stable event names instead of constructing a name from arbitrary input (`event=ERROR_` plus request contents). The name categorizes the event; the controlled fields explain it. Maintain the meaning of existing event IDs as part of an operational contract. Add approved fields rather than forcing operators to parse changing English messages. Text `key=value` conventions in this lab are readable but are not a general structured logging serialization format; the next lesson handles structured event encoding and schema evolution.

| Include when needed and approved | Exclude by default |
|---|---|
| Controlled event and reason codes, bounded counts, component name, UTC time | Credentials, API keys, tokens, cookies, authorization headers, entire environment |
| Fixed operation name, approved next action | Confidential request or response bodies, model prompts, private documents |
| Approved local record index or opaque run context | Raw input, unnecessary personal information, full user-controlled file paths |
| Sanitized outcome or dependency category | Complete exception messages from external systems, object representations, raw SQL or connection strings |

Operational success must describe the state actually reached. `BATCH_STARTED` means processing began, not that startup dependencies were all satisfied. `BATCH_COMPLETE` in the lab means the summary was written and flushed successfully at the Python stream boundary, not that the downstream consumer durably stored it. Do not emit completion before the last operation required by the declared success contract. Later safe-write and idempotency lessons cover durable state and commit points.

### 6.2 Exception reporting without losing the truth

`logger.error("event=FAILURE")` logs at ERROR, normally without a stack. `logger.exception(...)` logs at ERROR with exception information by default and is normally called from an active exception handler. `logger.error(..., exc_info=True)` requests similar exception information. `stack_info=True` describes the current call stack rather than the traceback of an exception. The default formatter may append these details to the formatted message, independent of how harmless the message text looks. A traceback can include file paths, source lines, exception text and chained exceptions; other tooling may also inspect local variables. Even a constant logging message is not enough to protect a record if exception information is attached.

Inside domain logic, raise meaningful typed exceptions and preserve context when useful. At an operational boundary, classify the failure and report once with a safe event and appropriate status; do not repeatedly log and re-raise the same failure through every layer. If you need a full traceback, reproduce the defect with synthetic input in an isolated development environment, or use a separately authorized, reviewed diagnostic mechanism with appropriate access and redaction. DEBUG is not permission to expose secrets. `raise ... from None` suppresses implicit chaining in normal traceback display but is not a secrecy boundary; the exception context can still exist in memory.

| Scenario | Recommended public behavior in this lab |
|---|---|
| Row invalid but preview explicitly permits rejection | WARNING with bounded row index and fixed reason; continue and report counts. |
| Entire input cannot be parsed or exceeds limits | ERROR with `INPUT_INVALID`, status 2, no result. |
| Input file unavailable | ERROR with `INPUT_UNAVAILABLE`, status 1, no result. |
| Unexpected bug | ERROR with `INTERNAL_ERROR`, status 1; reproduce privately; no raw exception in public log. |
| Summary stream fails | ERROR with `OUTPUT_FAILED`, status 1; discard potentially incomplete result. |

A catch-all at the outer application boundary can translate an unexpected `Exception` into an operational failure, but should not pretend it recovered. Do not catch `BaseException` indiscriminately: interrupts and process termination have their own semantics. Full shutdown policy belongs to File 11.

## 7. Treat logging as a security boundary

### 7.1 Threat model and defense in depth

```text
 Untrusted input / config / external exception
                |
        validation & classification
                |
   controlled event ID + allowlisted fields    <--- application boundary
                |
   handler selection / optional redaction
                |
        output encoding & bounded volume
                |
   protected sink, access, retention, disposal  <--- operational boundary
```

The primary protection is not to put sensitive data into a record. A secret copied into `msg`, `args`, `extra`, exception info or stack metadata can be captured before a redacting formatter or handler processes it. Even an apparently safe `repr(config)` can contain fields that were never intended to be public. An exception object or database URL may include credentials. Use a controlled event ID and intentionally selected, typed, bounded context. Do not send the entire `os.environ`, request, response, data frame, input row or model output to the logging API. Do not pass arbitrary objects just because `%s` is used: their string methods may reveal values or raise exceptions.

| Asset / threat | Control in the lab | Residual risk outside the lab |
|---|---|---|
| Confidentiality: raw input or secret copied to logs | Fixed templates and integer counts/indices; no exception metadata in public records | Third-party loggers, memory dumps, instrumentation and other sinks are not covered by these tests. |
| Integrity: injected CR/LF, terminal controls or delimiter characters | No raw untrusted text in emitted fields | Future fields require format-specific encoding and validation. |
| Availability: excessive events, disk or stream pressure | Byte/row limits, first three rejection details plus aggregate | Repeated jobs, many concurrent producers, blocked I/O and sink retention need broader controls. |
| Misleading outcome: failure appears as success | Exact status and final milestone contract | Process kill, downstream consumption and external durability not verified. |
| Unauthorized read or alteration of logs | Private lab; no real secrets; no remote collector | Deployment needs permission, lifecycle, access review and integrity safeguards. |

Log injection can occur even with a constant message template. If an input string contains carriage return, line feed or terminal escape characters, a text sink may interpret that string as an extra line or alter how the text is displayed. Delimiters can also confuse a parser. For text that is genuinely necessary, validate its form and size, remove or encode control characters, and use the output format's serializer rather than hand-concatenating syntax. JSON encoding prevents embedded literal newlines in a string from becoming physical line breaks in ordinary compact JSON, but downstream decoding/display still requires care, and JSON is not a secret-redaction system. Never trust logs merely because they look structured.

### 7.2 Redaction is a secondary control — small synthetic demo

Sometimes a legacy component cannot yet be changed to avoid recording a protected value. A carefully scoped redaction filter may reduce exposure at a particular handler while you repair the source. The following demonstration uses a *known dummy sentinel* in an isolated in-memory buffer. It deliberately passes invented data to a record to show why replacing a record at one handler is not enough. It is not an application redaction framework, and must never be connected to real credentials.

Create `redaction_demo.py` and run it only in a fresh Python 3.13 process:

```python
# file: redaction_demo.py
import copy
import io
import logging


DUMMY = "SYNTHETIC_ONLY_123"


def mask_demo_record(record: logging.LogRecord) -> logging.LogRecord:
    # Python 3.12+: return a replacement for this handler only.
    safe = copy.copy(record)
    text = record.getMessage().replace(DUMMY, "[REDACTED]")
    safe.msg = text.replace("\r", "\\r").replace("\n", "\\n").replace("\x1b", "\\x1b")
    safe.args = ()
    safe.exc_info = None
    safe.exc_text = None
    safe.stack_info = None
    return safe


def main() -> None:
    with io.StringIO() as buffer:
        logger = logging.getLogger("mask_demo")
        logger.setLevel(logging.INFO)
        logger.propagate = False
        handler = logging.StreamHandler(buffer)
        handler.addFilter(mask_demo_record)
        handler.setFormatter(logging.Formatter("%(levelname)s %(message)s"))
        logger.addHandler(handler)
        try:
            logger.info("event=DEMO token=%s note=%s", DUMMY, "first\nsecond")
            print(buffer.getvalue(), end="")
        finally:
            logger.removeHandler(handler)
            handler.close()


if __name__ == "__main__":
    main()
```

Expected output (one physical line; `\n` represents two literal characters here):

```text
INFO event=DEMO token=[REDACTED] note=first\nsecond
```

The filter receives the original record, renders the synthetic message, replaces the known value, escapes selected control characters and returns a shallow copy. Clearing `args` prevents the old arguments from being used to format the replacement. Clearing `exc_info`, `exc_text` and `stack_info` removes these fields from this particular output. The original record remains unmodified, and other attributes and other handlers are not sanitized by this example. A different spelling, encoded secret, partial token, arbitrary `extra` field, unknown credential, Unicode control, sensitive path or other sink can bypass this simple logic. `getMessage()` can itself fail for arbitrary objects. This exact-match demonstration is deliberately narrow; do not use it as a general credential detector. If running on Python 3.11 or earlier, this replacement semantics is unavailable, so do not reuse the example expecting it to protect output.

Guided verification: capture the script output in a private buffer or temporary text file, check that the expected safe event is present, that the known sentinel and literal newline within the message are absent, and that there is exactly one output line. Change the dummy note to include a carriage return and verify the representation; restore it. Think through whether a second handler without the filter would receive the raw record. You do not need to emit it. If a real credential has appeared in logs, stop additional exposure through the authorized incident process, inform the responsible security owner, revoke/rotate it, assess the affected sinks and retention copies, and verify remediation. Merely deleting a log file or adding a filter does not invalidate a leaked credential. Do not share logs containing the credential with an AI assistant.

## 8. Guided lab — a safe, observable local batch preview

### 8.1 Problem and functional contract

A data engineer needs a read-only preview of a small synthetic batch before an actual processing job is started. The preview accepts a UTF-8 JSON list from a fixed `records.json` file in a private working directory. It counts valid quantities, rejects invalid rows with safe diagnostic events, and writes exactly one JSON summary to stdout on success. It creates no business output files and performs no network requests. This is a new demonstration, not a change to the preceding File 03 all-or-nothing example. The preview *intentionally* permits row rejection; if business requirements instead prohibit partial acceptance, the contract and severity/status rules must change before the code is reused.

| Requirement | Contract |
|---|---|
| Input selection | Fixed filename; trusted private, stable directory; regular file; no arbitrary user-provided paths. |
| Input cap | Read at most 8193 bytes; reject more than 8192 bytes before parsing. Maximum 100 list elements after parsing. |
| Row contract | A dict with `quantity` of exact Python type `int`, 0–100 inclusive. Booleans, floating-point values, strings, missing fields and non-dict rows are rejected. Other fields are ignored, not validated or logged. |
| Parser contract | Uses Python's default JSON decoder semantics (including repeated keys resolving to the last value and nonstandard numeric constants); those constants are not valid quantities. This is not a strict interchange schema validator. No independent depth limit; the small byte cap bounds input size but does not prove bounded parse cost. |
| Config | `APP_LOG_LEVEL` absent defaults to INFO. Explicit level must be DEBUG, INFO, WARNING or ERROR. No arguments are accepted; invalid configuration/arguments fail before input read. |
| Result | Object with keys `accepted`, `rejected`, `total_quantity` and integer values. `accepted + rejected == number of input rows`; sum only valid quantities. Empty list yields three zeros. |
| Status | 0 for a completed preview (including permitted rejects), 2 for invalid configuration/arguments or overall input invalid, 1 for input unavailability, unexpected processing failure or output publication failure. |
| Logs | UTC timestamp, severity, stable logger name, controlled event and approved scalar fields. Send to stderr, never mix with stdout. No raw exception or untrusted string values. |
| Volume | At most three detailed rejection warnings per run, plus one aggregate rejection warning if any rejects occur. No per-row DEBUG spam. |
| Failure effects | No output on pre-publication failure; write/flush failure may leave partial stdout. Nonzero status instructs caller to discard output. Input file not modified. |

Use a fixed integer maximum to prevent accidental huge computation and limit output. `type(quantity) is int` is deliberate: `isinstance(True, int)` is true in Python, but Boolean quantities are not valid business values. This lab is not a production data-ingestion implementation; it assumes a stable private directory, ordinary local file reads, a fresh process, a functioning stdout contract and trusted application logging configuration.

### 8.2 Event catalog (write expected events before coding)

| ID | Level | When | Safe context and operator interpretation |
|---|---|---|---|
| `CONFIG_LOG_LEVEL_INVALID` | ERROR | Startup setting invalid | Fixed action `CHECK_APP_LOG_LEVEL`; do not echo supplied value. |
| `ARGUMENT_INVALID` | ERROR | Unsupported argument supplied | Fixed action `RUN_WITHOUT_ARGUMENTS`. |
| `BATCH_STARTED` | INFO | Processing phase entered | No raw path or config. |
| `INPUT_READY` | DEBUG | Top-level input parsed and bounded | Number of rows (not the rows). |
| `ROW_REJECTED` | WARNING | Invalid quantity in first three rejected rows | 1-based row index and fixed reason. |
| `REJECTION_SUMMARY` | WARNING | At least one row rejected | Total rejects and omitted detailed warnings. |
| `INPUT_INVALID` | ERROR | Invalid input shape, decoding, parse or size | Fixed action `CHECK_FORMAT_AND_LIMITS`. |
| `INPUT_UNAVAILABLE` | ERROR | Local read failed | Fixed action `CHECK_LOCAL_INPUT`. |
| `INTERNAL_ERROR` | ERROR | Unexpected processing defect | Fixed action `CONTACT_MAINTAINER`. |
| `OUTPUT_FAILED` | ERROR | Result write/flush failed | Fixed action `DISCARD_PARTIAL_OUTPUT`. |
| `BATCH_COMPLETE` | INFO | Write and flush succeeded | Accepted/rejected counts. |

At WARNING or ERROR threshold, some lower-severity lifecycle events will be absent by design. The absence of a completion log at ERROR is not proof of a failed job. At INFO threshold, a completion event must follow successful publication; if a standard handler fails to deliver it, the app's result and status can still report success because these are best-effort operational logs, not mandatory audit records.

### 8.3 Environment and learner-created files

Create a new private scratch directory named `logging-lab` under a location you own. Do not overwrite any actual curriculum files or personal application config. The Python application uses only standard-library modules. The test dependency is pytest; the companion review records the verified version. Use the approved locked environment from M08 where available. If pytest is not installed, review the package origin and install the approved pinned version in an isolated environment, not globally. No install or network access is required for running the application itself.

```text
logging-lab/                 # learner workspace, not new curriculum entries
├── logging_demo.py
├── redaction_demo.py
├── batch_preview.py
├── records.json
└── tests/
    └── test_batch_preview.py
```

Check `python --version` and `python -m pytest --version` in the chosen interpreter; run `python -m venv .venv` only if creating a new environment, then use its Python executable (`.venv/bin/python` on POSIX, `.venv\Scripts\python.exe` on Windows) for the commands. If approved dependency installation is unavailable, mark the test work blocked rather than declaring tests passed. Keep all output private and synthetic. For manual runs, ensure `APP_LOG_LEVEL` is not set to a real application value; use the temporary child-only environment commands below or an isolated shell. Avoid system-wide environment changes.

### 8.4 Implementation — `batch_preview.py`

Read the event catalog and predict the outcomes for valid, invalid and missing input before typing this implementation. Notice how configuration and diagnostics remain separate from computation.

```python
# file: batch_preview.py
from collections.abc import Mapping
from pathlib import Path
from typing import TextIO
import json
import logging
import os
import stat
import sys
import time

LOGGER = logging.getLogger("batch_preview")
MAX_BYTES = 8192
MAX_ROWS = 100
MAX_QUANTITY = 100
SAMPLE_LIMIT = 3
LEVELS = {name: getattr(logging, name) for name in ("DEBUG", "INFO", "WARNING", "ERROR")}


class ConfigError(ValueError):
    pass


class InputError(ValueError):
    pass


def read_level(env: Mapping[str, str]) -> int:
    name = env.get("APP_LOG_LEVEL", "INFO")
    if name not in LEVELS:
        raise ConfigError("CONFIG_LOG_LEVEL_INVALID")
    return LEVELS[name]


def configure_logging(level: int, stream: TextIO) -> None:
    """Only for the owner of a fresh standalone process, not a library."""
    handler = logging.StreamHandler(stream)
    handler.setLevel(level)
    handler.addFilter(logging.Filter("batch_preview"))
    formatter = logging.Formatter(
        "%(asctime)sZ %(levelname)s %(name)s %(message)s",
        datefmt="%Y-%m-%dT%H:%M:%S",
    )
    formatter.converter = time.gmtime
    handler.setFormatter(formatter)
    logging.basicConfig(level=level, handlers=[handler])
    # Best-effort operational logging: do not dump internal handler diagnostics.
    logging.raiseExceptions = False


def read_input(root: Path) -> bytes:
    path = root / "records.json"
    # Private, stable lab directory only; this check is not race-proof.
    if not stat.S_ISREG(path.lstat().st_mode):
        raise OSError("expected regular local file")
    with path.open("rb") as source:
        raw = source.read(MAX_BYTES + 1)
    if len(raw) > MAX_BYTES:
        raise InputError("INPUT_TOO_LARGE")
    return raw


def parse_rows(raw: bytes) -> list[object]:
    if len(raw) > MAX_BYTES:
        raise InputError("INPUT_TOO_LARGE")
    try:
        rows = json.loads(raw.decode("utf-8"))
    except (ValueError, RecursionError):
        raise InputError("INPUT_INVALID") from None
    if not isinstance(rows, list) or len(rows) > MAX_ROWS:
        raise InputError("INPUT_INVALID")
    return rows


def summarize(rows: list[object], logger: logging.Logger) -> dict[str, int]:
    if len(rows) > MAX_ROWS:
        raise InputError("INPUT_INVALID")
    accepted = rejected = total = 0
    for index, row in enumerate(rows, start=1):
        quantity = row.get("quantity") if isinstance(row, dict) else None
        if type(quantity) is int and 0 <= quantity <= MAX_QUANTITY:
            accepted += 1
            total += quantity
        else:
            rejected += 1
            if rejected <= SAMPLE_LIMIT:
                logger.warning("event=ROW_REJECTED row=%d reason=QUANTITY_INVALID", index)
    if rejected:
        logger.warning("event=REJECTION_SUMMARY rejected=%d omitted=%d",
                       rejected, max(0, rejected - SAMPLE_LIMIT))
    return {"accepted": accepted, "rejected": rejected, "total_quantity": total}


def run(root: Path, stdout: TextIO, logger: logging.Logger) -> int:
    logger.info("event=BATCH_STARTED")
    try:
        try:
            raw = read_input(root)
        except OSError:
            logger.error("event=INPUT_UNAVAILABLE action=CHECK_LOCAL_INPUT")
            return 1
        rows = parse_rows(raw)
        logger.debug("event=INPUT_READY rows=%d", len(rows))
        result = summarize(rows, logger)
    except InputError:
        logger.error("event=INPUT_INVALID action=CHECK_FORMAT_AND_LIMITS")
        return 2
    except Exception:
        # Error category is public; exception text, args and stack are not.
        logger.error("event=INTERNAL_ERROR action=CONTACT_MAINTAINER")
        return 1
    try:
        text = json.dumps(result, sort_keys=True) + "\n"
        if stdout.write(text) != len(text):
            raise OSError("short output write")
        stdout.flush()
    except Exception:
        logger.error("event=OUTPUT_FAILED action=DISCARD_PARTIAL_OUTPUT")
        return 1
    logger.info("event=BATCH_COMPLETE accepted=%d rejected=%d",
                result["accepted"], result["rejected"])
    return 0


def main() -> int:
    try:
        level = read_level(os.environ)
    except ConfigError:
        configure_logging(logging.INFO, sys.stderr)
        LOGGER.error("event=CONFIG_LOG_LEVEL_INVALID action=CHECK_APP_LOG_LEVEL")
        return 2
    configure_logging(level, sys.stderr)
    if sys.argv[1:]:
        LOGGER.error("event=ARGUMENT_INVALID action=RUN_WITHOUT_ARGUMENTS")
        return 2
    return run(Path.cwd(), sys.stdout, LOGGER)


if __name__ == "__main__":
    raise SystemExit(main())
```

### 8.5 Walkthrough and trace

- `read_level` validates the effective log-level setting; `main` translates its exception at the entry point. It configures a safe INFO bootstrap handler for invalid settings. No input read occurs on that path. `configure_logging` sets the logger threshold through the root, the handler threshold explicitly, the UTC formatter, and a namespace filter. This filter routes the application namespace; it is not an authorization mechanism or universal redactor. `logging.raiseExceptions=False` is a process-global policy selected here only by the owner of the standalone CLI. Standard handler error processing may suppress internal logging failures; it does not make arbitrary custom handlers exception-safe, nor detect lost records. A real operator needs an independent sink-health signal and failure policy.
- `read_input` checks a regular final path and reads at most the bound plus one byte, releasing the file through `with`. The lstat/open sequence is not safe against concurrent malicious replacement or hostile ancestor directories; the exercise assumes a private stable directory. Permission errors are expected operational failures. A stalled filesystem can still block.
- `parse_rows` decodes bytes and classifies parser failures. It checks top-level type and count, not the schema of each row. `summarize` checks the quantity contract and tracks three integers. It takes a logger as a dependency; the caller configures routing. No file writes or secret values are needed for that function.
- The first three rejected rows emit one warning each. The aggregate warning includes how many additional detailed warnings were omitted. Counting all rejects is independent of whether logs are displayed. The operator can understand the degraded outcome without reconstructing it from many lines.
- `run` classifies an input read error only around the read operation, so an unrelated unexpected error is not mislabeled as an unavailable file. It does not catch `KeyboardInterrupt` or `SystemExit`. It writes the result, checks the number of characters accepted by the text stream and flushes before logging completion. A short write or flush failure can leave partial output; return 1, not 0. Final interpreter shutdown and external pipe behavior can still affect process status and visibility. No durability claim is made.

For `records.json` containing the following invented data:

```json
[
  {"quantity": 0},
  {"quantity": 5, "note": "SYNTHETIC_ONLY_DO_NOT_LOG"},
  {"quantity": "bad"},
  {"quantity": 100},
  {"quantity": true}
]
```

Manually trace the loop:

| Row | Valid? | Accepted | Rejected | Total | Detail warning? |
|---:|---|---:|---:|---:|---|
| 1 | Yes | 1 | 0 | 0 | No |
| 2 | Yes | 2 | 0 | 5 | No |
| 3 | No | 2 | 1 | 5 | Yes |
| 4 | Yes | 3 | 1 | 105 | No |
| 5 | No | 3 | 2 | 105 | Yes |

Expected stdout:

```json
{"accepted": 3, "rejected": 2, "total_quantity": 105}
```

Expected stderr at INFO (replace the illustrative `<UTC>` with an actual timestamp such as a UTC date/time ending in Z):

```text
<UTC> INFO batch_preview event=BATCH_STARTED
<UTC> WARNING batch_preview event=ROW_REJECTED row=3 reason=QUANTITY_INVALID
<UTC> WARNING batch_preview event=ROW_REJECTED row=5 reason=QUANTITY_INVALID
<UTC> WARNING batch_preview event=REJECTION_SUMMARY rejected=2 omitted=0
<UTC> INFO batch_preview event=BATCH_COMPLETE accepted=3 rejected=2
```

Expected process status: 0. Neither the note nor the bad quantity is logged. DEBUG would add `INPUT_READY rows=5` between start and first reject. WARNING would suppress both INFO events. ERROR would suppress every event for this valid preview with permitted rejects.

### 8.6 Run, inspect, and reproduce failure

POSIX shells, from the scratch directory using the intended Python:

```bash
APP_LOG_LEVEL=INFO python batch_preview.py > result.json 2> diagnostic.log
status=$?
printf 'status=%s\n' "$status"
if [ "$status" -eq 0 ]; then python -m json.tool result.json; fi
cat diagnostic.log
```

`>` and `2>` create or truncate the named scratch files. Use only new disposable paths. Redirection is performed by the shell before the application starts; even an invalid run can create an empty `result.json`. That is different from an application creating an output artifact. Check the status before trusting the file. Do not parse failed output. Run `APP_LOG_LEVEL=DEBUG python batch_preview.py` to inspect the extra milestone, then `APP_LOG_LEVEL=INVALID python batch_preview.py` to verify the fixed startup diagnostic and status 2. Inspect `$?` immediately after each relevant command, not after `cat` or another command. Rename only the synthetic `records.json` to an unused scratch name, run with INFO and confirm `INPUT_UNAVAILABLE` and status 1, then restore it. Never rename actual data files.

PowerShell equivalent for a controlled local run (save and restore the previous environment value, including absence; use a scratch directory):

```powershell
$previous = [Environment]::GetEnvironmentVariable('APP_LOG_LEVEL', 'Process')
try {
    $env:APP_LOG_LEVEL = 'INFO'
    python batch_preview.py 1> result.json 2> diagnostic.log
    $status = $LASTEXITCODE
    Write-Output "status=$status"
    if ($status -eq 0) { Get-Content result.json }
    Get-Content diagnostic.log
} finally {
    [Environment]::SetEnvironmentVariable('APP_LOG_LEVEL', $previous, 'Process')
}
```

PowerShell versions differ in native command redirection and file encoding; do not use redirection bytes as a universal format guarantee. The subprocess tests below capture the actual application streams separately. Avoid relying on relative paths unless your working directory is intentional. For invalid JSON, replace only the synthetic fixture with `{` after saving its original contents, run, observe status 2 and no `BATCH_COMPLETE`, then restore. Record output and status in an evidence note. The test suite repeats normal and negative scenarios in isolated paths without needing manual mutation of your fixture.

## 9. Automated verification — meaningful checks, not just absence of errors

### 9.1 What to test and why

A useful test observes an event that the contract actually demands. `assert "SECRET" not in caplog.text` can pass when logging is completely broken, so first prove that the expected event appeared at the correct level. Then test non-disclosure and the business outcome. Establish independent expected values from the table before reading the function. Do not recompute the same algorithm as the implementation in your oracle.

| Evidence level | Checks |
|---|---|
| Unit | Valid/invalid log level, type/range of quantity, parsing bounds, sample limit. |
| Record capture | Event names, severity, approved arguments, exact counts, no raw exception metadata or sentinel. |
| Failure injection | Unexpected exception with synthetic secret and newline, output failure and short write, parser recursion failure. |
| Local integration | Actual private files, real JSON decoder, output buffer, no changes to input. |
| Real subprocess | Actual stdout, stderr, exit status, selected threshold and no input read path on bad startup; optimized mode validation. |

`caplog` captures records in pytest and exposes `records`, `record_tuples` and rendered `text`. Its `set_level` method can temporarily select a threshold, and pytest restores changed levels. `caplog.at_level` can scope a temporary change using a context manager. `records` corresponds to the current pytest phase; use `get_records("setup")` etc. if the contract requires other phases. Capturing records does not prove final destination formatting or delivery. A handler with `propagate=False` may not reach pytest's root capture handler; test that destination directly instead. Do not replace pytest's root handlers to make logs appear. The lab calls `run` directly with a named logger for capture tests, and calls the real entry point in a fresh process for the routing contract. The subprocess helper uses an explicit child environment to avoid copying developer credentials, and a 10-second timeout to bound the test wait (process creation and platform details may vary). It executes only the local script with synthetic files.

### 9.2 Complete test implementation — `tests/test_batch_preview.py`

Create the file below in the learner workspace. Do not modify the main implementation solely to satisfy a mistaken test; resolve the intended contract first. `tmp_path` gives a unique private test directory, `monkeypatch` restores patched functions, and `StringIO` avoids writing a real result file. Synthetic values intentionally resemble a secret but are not credentials.

```python
# file: tests/test_batch_preview.py
import io
import json
import logging
import os
from pathlib import Path
import subprocess
import sys

import pytest

import batch_preview as app

SCRIPT = Path(app.__file__).resolve()
SECRET = "SYNTHETIC_SECRET_18_02"


def events(caplog):
    return [(r.levelno, r.getMessage()) for r in caplog.records
            if r.name == app.LOGGER.name]


def write_rows(root, rows):
    (root / "records.json").write_text(json.dumps(rows), encoding="utf-8")


def child(root, level=None, args=(), optimized=False):
    # Avoid copying real credentials into the child environment.
    env = {k: os.environ[k] for k in ("SYSTEMROOT", "WINDIR") if k in os.environ}
    if level is not None:
        env["APP_LOG_LEVEL"] = level
    cmd = [sys.executable, *(["-O"] if optimized else []), str(SCRIPT), *args]
    return subprocess.run(cmd, cwd=root, env=env, capture_output=True,
                          text=True, encoding="utf-8", timeout=10, check=False)


@pytest.mark.parametrize("env,want", [({}, logging.INFO),
    ({"APP_LOG_LEVEL": "DEBUG"}, logging.DEBUG),
    ({"APP_LOG_LEVEL": "INFO"}, logging.INFO),
    ({"APP_LOG_LEVEL": "WARNING"}, logging.WARNING),
    ({"APP_LOG_LEVEL": "ERROR"}, logging.ERROR)])
def test_level(env, want):
    assert app.read_level(env) == want


@pytest.mark.parametrize("value", ["", "debug", " INFO", "CRITICAL", SECRET])
def test_invalid_level(value):
    with pytest.raises(app.ConfigError, match="^CONFIG_LOG_LEVEL_INVALID$"):
        app.read_level({"APP_LOG_LEVEL": value})


@pytest.mark.parametrize("quantity,accepted", [(0, 1), (100, 1), (-1, 0),
    (101, 0), (True, 0), (1.0, 0), ("3", 0), (None, 0)])
def test_quantity(quantity, accepted, caplog):
    caplog.set_level(logging.INFO, logger=app.LOGGER.name)
    result = app.summarize([{"quantity": quantity}], app.LOGGER)
    assert result == {"accepted": accepted, "rejected": 1 - accepted,
                      "total_quantity": quantity if accepted else 0}
    assert len(events(caplog)) == (0 if accepted else 2)


@pytest.mark.parametrize("raw", [b"{", b"{}", b"\xff",
    b"[" + b"0," * 100 + b"0]", b" " * 8193])
def test_parse_rejects(raw):
    with pytest.raises(app.InputError):
        app.parse_rows(raw)


def test_parser_recursion_failure(monkeypatch):
    def fail(_text):
        raise RecursionError("synthetic parser failure")
    monkeypatch.setattr(app.json, "loads", fail)
    with pytest.raises(app.InputError, match="^INPUT_INVALID$"):
        app.parse_rows(b"[]")


def test_nested_valid_json_is_a_rejected_row(caplog):
    caplog.set_level(logging.WARNING, logger=app.LOGGER.name)
    rows = app.parse_rows(b"[[[]]]")
    assert app.summarize(rows, app.LOGGER) == {"accepted": 0, "rejected": 1, "total_quantity": 0}
    assert len(events(caplog)) == 2


def test_parse_exact_byte_and_row_limits():
    assert app.parse_rows(b"[]" + b" " * 8190) == []
    assert len(app.parse_rows(json.dumps([{}] * 100).encode())) == 100


def test_caplog_context_and_severity(caplog, tmp_path):
    caplog.set_level(logging.DEBUG, logger=app.LOGGER.name)
    write_rows(tmp_path, [{"quantity": 2, "note": SECRET}, {"quantity": SECRET}])
    out = io.StringIO()
    assert app.run(tmp_path, out, app.LOGGER) == 0
    assert json.loads(out.getvalue()) == {"accepted": 1, "rejected": 1, "total_quantity": 2}
    assert events(caplog) == [
        (logging.INFO, "event=BATCH_STARTED"),
        (logging.DEBUG, "event=INPUT_READY rows=2"),
        (logging.WARNING, "event=ROW_REJECTED row=2 reason=QUANTITY_INVALID"),
        (logging.WARNING, "event=REJECTION_SUMMARY rejected=1 omitted=0"),
        (logging.INFO, "event=BATCH_COMPLETE accepted=1 rejected=1")]
    assert SECRET not in caplog.text
    assert all(SECRET not in repr(r.__dict__) and r.exc_info is None
               for r in caplog.records if r.name == app.LOGGER.name)


def test_sample_budget(caplog):
    caplog.set_level(logging.WARNING, logger=app.LOGGER.name)
    result = app.summarize([None] * 100, app.LOGGER)
    assert result == {"accepted": 0, "rejected": 100, "total_quantity": 0}
    assert events(caplog) == [
        (logging.WARNING, "event=ROW_REJECTED row=1 reason=QUANTITY_INVALID"),
        (logging.WARNING, "event=ROW_REJECTED row=2 reason=QUANTITY_INVALID"),
        (logging.WARNING, "event=ROW_REJECTED row=3 reason=QUANTITY_INVALID"),
        (logging.WARNING, "event=REJECTION_SUMMARY rejected=100 omitted=97")]


@pytest.mark.parametrize("count", [0, 1, 3, 4])
def test_sample_boundary(count, caplog):
    caplog.set_level(logging.WARNING, logger=app.LOGGER.name)
    app.summarize([{}] * count, app.LOGGER)
    assert len(events(caplog)) == min(count, 3) + int(count > 0)


def test_unexpected_exception_safe(caplog, tmp_path, monkeypatch):
    def broken(_root):
        raise RuntimeError(SECRET + "\nFORGED_EVENT")
    monkeypatch.setattr(app, "read_input", broken)
    caplog.set_level(logging.INFO, logger=app.LOGGER.name)
    out = io.StringIO()
    assert app.run(tmp_path, out, app.LOGGER) == 1
    assert out.getvalue() == ""
    assert events(caplog)[-1] == (logging.ERROR, "event=INTERNAL_ERROR action=CONTACT_MAINTAINER")
    assert "BATCH_COMPLETE" not in caplog.text
    assert SECRET not in caplog.text and "FORGED_EVENT" not in caplog.text
    assert all(r.exc_info is None for r in caplog.records)


@pytest.mark.parametrize("failure", ["write", "flush", "short"])
def test_output_failure(caplog, tmp_path, failure):
    class BadOutput(io.StringIO):
        def write(self, value):
            if failure == "write":
                raise OSError(SECRET)
            if failure == "short":
                return super().write(value[:5])
            return super().write(value)
        def flush(self):
            if failure == "flush":
                raise OSError(SECRET)
            return super().flush()
    write_rows(tmp_path, [])
    caplog.set_level(logging.INFO, logger=app.LOGGER.name)
    assert app.run(tmp_path, BadOutput(), app.LOGGER) == 1
    assert events(caplog)[-1] == (logging.ERROR, "event=OUTPUT_FAILED action=DISCARD_PARTIAL_OUTPUT")
    assert "BATCH_COMPLETE" not in caplog.text and SECRET not in caplog.text


@pytest.mark.parametrize("level,expected", [(None, ["BATCH_STARTED", "ROW_REJECTED", "REJECTION_SUMMARY", "BATCH_COMPLETE"]),
    ("DEBUG", ["BATCH_STARTED", "INPUT_READY", "ROW_REJECTED", "REJECTION_SUMMARY", "BATCH_COMPLETE"]),
    ("WARNING", ["ROW_REJECTED", "REJECTION_SUMMARY"]), ("ERROR", [])])
def test_real_cli_levels_and_streams(tmp_path, level, expected):
    write_rows(tmp_path, [{"quantity": 3, "note": SECRET}, {"quantity": SECRET + "\r\nFORGED_EVENT"}])
    before = (tmp_path / "records.json").read_bytes()
    proc = child(tmp_path, level)
    assert proc.returncode == 0
    assert json.loads(proc.stdout) == {"accepted": 1, "rejected": 1, "total_quantity": 3}
    assert [line.split("event=", 1)[1].split()[0] for line in proc.stderr.splitlines()] == expected
    assert all("Z " in line and " batch_preview " in line for line in proc.stderr.splitlines())
    assert SECRET not in proc.stdout + proc.stderr and "FORGED_EVENT" not in proc.stderr
    assert (tmp_path / "records.json").read_bytes() == before
    assert sorted(p.name for p in tmp_path.iterdir()) == ["records.json"]


@pytest.mark.parametrize("value", ["", SECRET])
def test_cli_invalid_config_first(tmp_path, value):
    proc = child(tmp_path, value)
    assert proc.returncode == 2 and proc.stdout == ""
    assert "ERROR batch_preview event=CONFIG_LOG_LEVEL_INVALID" in proc.stderr
    assert "BATCH_STARTED" not in proc.stderr and "INPUT_UNAVAILABLE" not in proc.stderr
    assert SECRET not in proc.stderr and len(proc.stderr.splitlines()) == 1


def test_cli_missing_file(tmp_path):
    proc = child(tmp_path, "ERROR")
    assert proc.returncode == 1 and proc.stdout == ""
    assert "ERROR batch_preview event=INPUT_UNAVAILABLE" in proc.stderr
    assert len(proc.stderr.splitlines()) == 1


@pytest.mark.parametrize("raw", [b"{" + SECRET.encode(), b" " * 8193])
def test_cli_malformed_or_oversize(tmp_path, raw):
    (tmp_path / "records.json").write_bytes(raw)
    proc = child(tmp_path, optimized=True)
    assert proc.returncode == 2 and proc.stdout == ""
    assert "ERROR batch_preview event=INPUT_INVALID" in proc.stderr
    assert "BATCH_COMPLETE" not in proc.stderr and SECRET not in proc.stderr


def test_cli_unknown_arguments(tmp_path):
    proc = child(tmp_path, args=(SECRET,))
    assert proc.returncode == 2 and proc.stdout == ""
    assert "event=ARGUMENT_INVALID" in proc.stderr and SECRET not in proc.stderr
    assert "BATCH_STARTED" not in proc.stderr


def test_cli_nonregular_input(tmp_path):
    (tmp_path / "records.json").mkdir()
    proc = child(tmp_path)
    assert proc.returncode == 1 and proc.stdout == ""
    assert "event=INPUT_UNAVAILABLE" in proc.stderr


def test_import_does_not_configure_root(tmp_path):
    code = ("import logging,sys; sys.path.insert(0,sys.argv[1]); "
            "before=list(logging.getLogger().handlers); import batch_preview; "
            "assert logging.getLogger().handlers == before")
    env = {k: os.environ[k] for k in ("SYSTEMROOT", "WINDIR") if k in os.environ}
    proc = subprocess.run([sys.executable, "-c", code, str(SCRIPT.parent)],
                          cwd=tmp_path, env=env, capture_output=True, timeout=10)
    assert (proc.returncode, proc.stdout, proc.stderr) == (0, b"", b"")
```

### 9.3 Run and interpret the suite

From the project root with the intended isolated interpreter:

```bash
python -m pytest --collect-only -q
python -m pytest -q
python -m pytest -q -k 'caplog_context or sample_budget or unexpected_exception or real_cli'
```

These commands should collect and execute the tests in the supplied test file. Test counts can differ if you add other files; inspect the inventory, do not hide skipped or uncollected tests. Verify the return status and actual failure explanation, not only the summary text. For a narrower view of records emitted during test execution, use `python -m pytest -q -o log_cli=true --log-cli-level=INFO` in this synthetic workspace. This changes pytest output policy, not application logging configuration. Do not use live debug display with sensitive data. Pytest dependencies and its plugins must be reviewed; use a clean environment to reduce unrelated interference.

Read the tests as contracts. `test_caplog_context_and_severity` checks exactly the expected milestones and warning reason, not merely that logging occurred. `test_sample_budget` shows 100 rejected rows create three details plus one summary. `test_unexpected_exception_safe` injects a deliberately sensitive-looking exception and checks both the failure status and absence of the synthetic data. `test_real_cli_levels_and_streams` tests actual formatting and separation; a `caplog` test alone would miss accidental routing to stdout. `test_cli_invalid_config_first` uses a missing input and confirms the startup failure is reported instead of the missing input. This is useful observable evidence but is not a general proof that no possible I/O occurred; add an independent spy if adapting the design to acquire resources. The output failure tests do not assert a specific partial stdout content, because the stream can fail at different stages; they assert a nonzero status and no false completion.

### 9.4 Negative control and independent debugging

In a disposable copy, change exactly the `ROW_REJECTED` call from `logger.warning` to `logger.info`. Run `python -m pytest -q -k caplog_context_and_severity`. Predict the test fails because the recorded severity changes from WARNING (30) to INFO (20), even though the summary output remains correct. Inspect the failing assertion. Restore the original line and run the focused test and full suite again. A test failing for a syntax error is not evidence that it detected the intended severity defect. Record the changed line, failing assertion, restoration and final result. For a second learner-designed control, remove the sample cap and check that `test_sample_budget` detects the additional records. Use no real sensitive value and do not weaken assertions to obtain green.

## 10. Operational reasoning: volume, destinations and failure modes

### 10.1 Quantify log volume before adding messages

Suppose a batch has n rows and r rejected rows. With naive per-row rejection logging, r details are produced. In this lab with sample limit s = 3, the number of detail warnings is min(r, 3); add one summary warning if r > 0. For r = 100, we produce 3 + 1 = 4 warning records rather than 100 detailed warnings. We omit 97 detail records, not 97 rejected rows. The final result still contains all 100 rejects. With INFO enabled a successful job also emits start and completion, and with DEBUG enabled one additional input-ready event. Thus the maximum successful-run event count is 7 at DEBUG, 6 at INFO, 4 at WARNING, 0 at ERROR, assuming one sink and the documented policy. This is a record-count bound for a single run, not an exact byte or disk quota. Exceptions and added handlers could change line counts or deliveries in a modified program.

For a hypothetical service emitting 50 records/s of 250 bytes each (including line separators), the uncompressed logical data rate is 12,500 bytes/s. Over one day: 12,500 × 86,400 = 1,080,000,000 bytes, approximately 1.08 decimal GB, or 1.006 GiB. Seven days at the same rate yields 7.56 GB before indexing, replication, metadata or compression. This is arithmetic using assumed values, not a measured benchmark. If average size doubles, byte volume doubles. Reducing verbosity may reduce costs but can make rare failures harder to diagnose. Aggregate repetitive events while preserving meaningful failure signals and separately protect mandatory events.

For the guided program, reading B input bytes uses O(B) storage for the raw input and decoded objects (additional allocations, parser complexity and nesting depend on content and implementation). Summarizing n bounded rows takes O(n) ordinary operations and O(1) additional counter state beyond the parsed list under the bounded integer contract. Event count is O(1) per run due to sampling, but each accepted handler has formatting and I/O work. Handler locks and slow sinks can delay callers. Deferred formatting avoids some computation for rejected records; expensive arguments, filters and output formatting still cost resources. Measure a representative workload in Module 18 File 06; do not claim an optimization from this calculation alone.

### 10.2 Where should records go?

| Destination | When useful | Operational responsibility |
|---|---|---|
| stderr stream | CLI/container where a supervisor or shell separates diagnostics from results | Ensure collector captures it, access is limited, and retention/rotation is managed externally. |
| Local file (`FileHandler`) | Standalone desktop or batch job with approved local log directory | Choose encoding, permissions, disk budget, retention, backup and cleanup. Default append grows without a policy. |
| Local rotation (`RotatingFileHandler` / `TimedRotatingFileHandler`) | Single-owner local file logs needing rollover | Configure size/time policy and backup count, validate ownership and failure paths; do not assume a strict disk quota or multi-process safety. |
| In-memory buffer | Small unit test or controlled demonstration | Bound size, do not store sensitive records, close or release after use. |
| Managed collector | Larger deployment | Later DevOps/SRE discipline owns transport, access, retention, monitoring and availability. |

For a hypothetical single writer using `RotatingFileHandler` with `maxBytes=1_000_000`, `backupCount=3`, the nominal set is active log plus three backups, approximately 4 MB of log payload. The exact footprint depends on record sizes, text encoding, rotation behavior, other files and filesystem details. If size or backup count is zero, size-triggered rotation is not effective. Multi-process writers can race while rotating the same file; centralize ownership or use an appropriate logging architecture instead. Rotation is not encryption, reliable delivery, secure deletion or regulatory compliance. Do not grant public read access to logs or create them in attacker-writable locations. The optional file exercise later uses a temporary directory only.

A standard `StreamHandler` normally formats, writes and flushes while holding its handler lock. Slow storage or a blocked pipe may delay the application. `logging.raiseExceptions=False` can suppress internal error reporting for handlers that use `handleError`; it neither retries nor guarantees delivery. When a sink is unavailable, decide explicitly whether the business job can continue (best-effort diagnostics) or must stop (e.g. an approved critical audit requirement). Do not recursively log a sink failure through the same failing sink. Use a separately monitored health channel in real deployments and avoid unbounded buffers or queues. A queue can decouple producers from I/O but introduces saturation, ordering, shutdown and loss policies; detailed concurrent logging architecture belongs with later concurrency and platform topics.

### 10.3 Troubleshooting decision procedure

Start with the requirement, not the symptom. Identify which logger produced the event, its effective threshold, whether a record was captured, each handler's threshold and filters, and the actual destination. Use synthetic data to reproduce one failure at a time. Record the expected vs observed event list and process status; use a focused test to guard the correction.

| Symptom | Plausible cause | Controlled investigation and correction |
|---|---|---|
| INFO never appears | Logger inherits WARNING; handler threshold too high; startup configuration not applied | Inspect effective logger and handler levels in a private run. Verify configuration source; set intended threshold at entry point. |
| Event appears twice | Handler attached to child and root; repeated setup | Enumerate handler identities and propagation; retain one owner per intended route. Do not remove pytest or host handlers indiscriminately. |
| Parent level change has no effect | Child has explicit level; parent handler sees propagated records | Reproduce the hierarchy demo; choose child inheritance or handler threshold intentionally. |
| caplog empty but stderr has logs | `propagate=False`, host reconfiguration, capture threshold | Inspect capture route; test the real sink separately. Keep root capture handler installed. |
| stderr contains traceback/secret | Exception metadata, raw message arguments, unsafe third-party debug | Reproduce with sentinel only; remove unsafe fields at source, test records and output; follow incident procedure if real leak. |
| JSON cannot be parsed | Logs mixed into stdout; result incomplete after failure | Capture streams separately, check status first, fix destination and publication contract. |
| Log formatting error | Mismatched `%d` / argument type or missing record attribute | Inspect controlled template and types; test rendering, not only calls. Avoid blindly switching to f-strings. |
| Job has status 0 but warnings exist | Contract permits degradation | Check result counts; if policy demands all rows valid, revise status and atomicity requirements. |
| Job failed but no diagnostic | Threshold, handler failure, process interruption, disabled logging | Use exit status and independent reproduction, inspect sink health. Missing log is not proof of no failure. |
| Huge files or slow jobs | Per-item log spam, duplicates, slow sink | Count expected records, measure actual throughput, cap details, aggregate and review retention. |

Use a debugger only if the failure requires inspecting private program state. Do not dump the entire `LogRecord` from a real system while troubleshooting; it can contain exactly the data you intended to protect. Avoid sharing unsanitized pytest output: assertion failures and captured records can expose values even when the final application log is redacted.

## 11. Industry applications and boundaries

| Engineering area | Safe, actionable event example | Avoid / defer |
|---|---|---|
| Backend / software engineering | Request handling failed, approved route category and response outcome | Raw URLs with query tokens, cookies, bodies; distributed tracing later. |
| Data engineering | Schema validation failed, source alias and rejected count | Raw customer records, credentials or full SQL statements; pipeline-wide metrics later. |
| DevOps / SRE | Service startup blocked, dependency category and fixed remediation | Full environment dump; log shipping, alerting, SLOs and retention infrastructure later. |
| ML engineering | Feature validation rejected batch, feature schema version and count | Full feature vectors, training records or identifiers; model evaluation later. |
| MLOps | Model artifact loading failed, approved artifact version and error category | Storage signed URLs, model artifact contents, access keys; deployment health later. |
| Generative AI | Provider call failed, approved provider/model alias and categorized failure | Prompts, completions, retrieved passages, raw provider exceptions/headers; token-cost measurements later. |
| Agent engineering | Tool call denied, approved tool type and fixed policy reason | Raw tool inputs or agent memory, unrestricted command strings; policy enforcement beyond logging. |
| AI infrastructure | Worker could not allocate required capacity, approved resource class | Infrastructure credentials and sensitive host identifiers; distributed operational metrics later. |

For example, an LLM application may need to know whether a provider call failed due to authorization or timeout without recording the provider response body. It can log a controlled category from a validated adapter. A cost optimization platform may aggregate approved usage totals without storing prompts. An agent may record that a tool action was denied without copying untrusted instructions into an operational message. In each case, safe fields depend on the actual information classification and purpose. Logging does not prevent unauthorized actions; enforcement must occur before the action. Nor does an event alone establish correctness of a model, security of an agent, or causal explanation of an infrastructure incident.

## 12. Independent programming exercises (complete before consulting hints)

Use Python 3.13 and pytest in the same type of isolated workspace. Create separate copies/subdirectories named `exercise-a` through `exercise-d` and leave the guided baseline unchanged. All tasks use synthetic inputs, no network, bounded files and no personal or system-wide configuration. For each submit the input/output contract, event catalog or diff, implementation, unit/negative tests, actual commands and output, limitations, and a short explanation of what changed. Verify collection and run the full relevant suite before review. Roll back by restoring only the disposable copy; delete only your own temporary resources. Do not interpret a completed specification as a completed implementation.

### Exercise A — Choose a policy for permitted rejection (foundation)

Purpose: adapt event severity to business semantics rather than to the presence of an exception. Prerequisites: §§4, 6, 8–9. In a copy of the lab add a validated setting `APP_REJECTION_POLICY` with `preview` default and `strict` as the only alternative. Preview retains the existing output/status rules. Strict rejects the entire batch if even one invalid row exists: no stdout, status 2, one ERROR event `event=STRICT_BATCH_REJECTED rejected=<count>`; bounded detailed warnings remain permitted, no completion event. In either mode an empty list is valid, and invalid settings fail before input read with a fixed error. Do not echo settings. Use the same input and size caps.

Example: quantities `[2, -1, 0]` produce accepted 2, rejected 1, total 2 and status 0 in preview; in strict mode they produce status 2, no result and a strict failure event. All-valid strict input succeeds. Plan the policy and test oracle before coding. Hint 1: validate the policy once at startup and pass it explicitly. Hint 2: decide whether to publish only after classification. Test absent/empty/wrong policy, zero, all invalid, all valid, one reject, status/streams, and a synthetic note. Reproduce a bug where completion is logged before deciding strict status. Acceptance: all specified outcomes, no forbidden fields or false completion, tests detect the deliberate bug after restoration. Explain why merely changing WARNING to ERROR does not change the process outcome.

### Exercise B — Bound local file logs (intermediate)

Purpose: study file-handler ownership and storage consumption without creating large files. Prerequisites: §10 and M07/M17 filesystem lessons. In `rotation_demo.py`, configure a single named logger with propagation disabled and a `RotatingFileHandler` in a `tempfile.TemporaryDirectory`. Use UTF-8, `maxBytes=200`, `backupCount=2`, and 20 short fixed events of approximately 40 ASCII characters each. Do not write any unbounded loop or use actual application paths. Ensure each formatted record is shorter than the rollover threshold. Capture the set of files and inspect events before cleanup; close and remove the handler before the temporary directory is removed (especially on Windows).

Expected behavior: after rollover there is one active file and up to two backups; earlier records may be discarded according to rotation. Do not assert that the files store all 20 events or that the byte cap is a universal quota. Test valid file names, count at most three, that the final event is in the active file for this single-writer setup, and no synthetic secret. Test an unavailable destination by using a path whose parent is missing inside the temporary directory; treat the construction error as a controlled failure rather than recursively logging it. Hint 1: import `RotatingFileHandler` from `logging.handlers`. Hint 2: remove and close owned handlers in `finally`. Run with `python rotation_demo.py` and `python -m pytest -q` after adding tests. Acceptance: bounded events and files, explicit cleanup, failure evidence, explanation of why rotation does not imply audit durability or concurrent-writer safety.

### Exercise C — A safe diagnostic boundary for a fake provider (intermediate)

Purpose: transfer logging discipline to an AI-shaped adapter without calling a real API. Prerequisites: §§6–7 and M17. Create `provider_preview.py` and `tests/test_provider_preview.py`. Implement a function that calls an injected fake adapter returning an invented status. It receives no real credential, prompt, or network client. On a successful fake outcome, log `event=PROVIDER_COMPLETE` with only an allowlisted alias (`demo-a` or `demo-b`) and a bounded integer result count; return an approved result. On a typed local timeout exception, log ERROR `event=PROVIDER_TIMEOUT` and return/raise the documented failure; on unexpected `Exception`, use `PROVIDER_INTERNAL_ERROR`. The synthetic failure exception should contain a dummy sentinel and newline; neither may enter public records. No automatic retries (File 09 owns them). Validate unknown alias and count outside 0–100 before logging. Do not log arbitrary extra fields.

Example: alias `demo-a`, fake count 4 → one INFO completion with count 4. Fake timeout with sentinel → one ERROR fixed reason, no completion. Hints: inject a callable; test a success fake plus a raising fake; compare `record.getMessage()`, `record.exc_info` and a real formatted buffer. Reproduce a leaking `exc_info=True` in the disposable copy; your test should detect it even when the message is fixed. Restore. Acceptance: no real network/secret, normal/boundary/invalid/failure tests, documented behavior for every failure, actionable safe event and an explanation of remaining leakage paths.

### Exercise D — Debug a missing or duplicated event without AI (independent)

Purpose: independently reason about logging state. Prerequisites: hierarchy demonstration, M09 debugging. In a disposable `routing_exercise.py`, configure a parent handler at INFO, child logger at NOTSET, parent logger at WARNING, and one intended stderr destination. Requirement: a child INFO milestone should appear exactly once without enabling DEBUG. First reproduce the missing milestone. Then deliberately introduce a duplicate by attaching a second route while the child is set to INFO. Before fixing, draw the threshold/propagation flow and write a test with `StringIO` that detects both missing and duplicate messages. Do not globally force root reconfiguration to conceal the defect. Correct the ownership and level policy, preserve host handlers, ensure cleanup, and rerun. Add a failure case with invalid configuration. Expected result: one INFO line for one milestone, DEBUG suppressed, no uncontrolled raw fields. No AI until after you have completed the implementation and written the explanation. Hints only if stuck: check the effective level first; check handler identity and propagation next. Acceptance: observed red/green evidence for each defect, exact emitted record count, no residual handlers owned by the exercise, and an oral explanation of why the ancestor logger's level is not checked during propagation.

## 13. Mini-project — Operational logging adapter for a read-only batch job

**Objective:** independently create a reusable local logging boundary to carry forward to `Projects/01-idempotent-batch-job-with-runbook.md`. This is a learner project, not the module's final project implementation. It produces no durable business state, performs no retries, and does not implement audit infrastructure.

**Proposed learner layout:** `batchlog-lab/` containing `config.py`, `logging_setup.py`, `preview.py`, `cli.py`, `tests/test_logging.py`, `tests/test_cli.py`, `fixtures/records.json`, `README.md`, and `evidence.md`. These are local practice artifacts, not additions to the original curriculum tree. Use a standard-library application with pytest, Python 3.13 and private fixtures. Reuse concepts from the configuration lessons rather than copying multiple loaders into unrelated modules.

Requirements: process a bounded synthetic list under an explicitly documented preview or strict policy. Use a typed effective configuration with default INFO and explicit accepted log levels. Configure only at the entry point, use stable event IDs and an approved field catalog; no confidential data or raw exception fields. Separate result from diagnostics, preserve 0/1/2 convention, report completion only after successful publication. Sample at most three repeated rejections and emit aggregate counts. Handle invalid configuration before operational resource acquisition. Include local sink-health limitations in the README. An independent maintainer should be able to run the CLI and reproduce a controlled failure using only the README.

Implementation sequence: write the result and event contracts and manually calculate two fixture outputs; draw responsibilities from config → setup → domain → CLI; implement and test parsing and safe event creation first; wire a real stderr handler at CLI boundary; test all failure statuses and actual output; inject a synthetic exception with a fake secret and CR/LF; inject one defect and restore it; document cleanup and operational instructions; run the independent review. Do not include real network calls or credentials. No AI solution generation until the first independent implementation is complete. If AI review is later used, record only sanitized diffs and verify each claim yourself.

| ID | Measurable acceptance evidence |
|---|---|
| A18-02-01 | Clean local invocation with one JSON result and declared status. Independently calculated counts match. |
| A18-02-02 | Invalid startup logs only safe error, status 2; independent spy shows operational reader not called. |
| A18-02-03 | At least one warning and one failure exercised, exact event IDs and severity asserted, no false completion. |
| A18-02-04 | At least two synthetic sentinel placements (row and exception) and CR/LF input; expected events appear but sentinels absent in records and actual formatted streams. |
| A18-02-05 | 100 synthetic rejects produce at most three details and one summary; summary counts correct independently of threshold. |
| A18-02-06 | Output-write failure and missing input return nonzero; no persistent business output; private fixtures and handlers cleaned up. |
| A18-02-07 | Negative control fails for the predicted reason, restoration passes focused and full tests; commands, versions and limitations recorded. |
| A18-02-08 | Independent reviewer receives only approved synthetic evidence and can reproduce normal and failed cases without your help. |

Deliverables: implementation, tests, event catalog, short architecture decision note comparing stream vs file sink, README instructions including failure actions and limitations, observed results and completion evidence. If a tool, version or review requirement is missing, mark it blocked. This mini-project does not replace the module-level idempotent job and runbook acceptance criteria. No learner mastery is implied by the existence of this brief.

## 14. Knowledge assessment and answer guidance

Answer in your own words before looking at the guidance. For each, give a concrete example or counterexample. Aim to explain the mechanism, not recall a keyword.

1. Why is `print` not inherently wrong? When should a CLI use it instead of logging?
2. A child logger has level DEBUG, parent logger ERROR, and parent handler INFO. With propagation enabled, will a child INFO record reach the parent handler? What changes if the child level becomes NOTSET?
3. Why can `caplog.text` be empty even when the application's real stderr contains log lines?
4. Explain the distinct responsibilities of a logger, handler, formatter and filter. Where should a destination-specific filtering policy live?
5. Why does parameterized logging not protect credentials? What else can a record contain?
6. Compare `logger.error` and `logger.exception`. What might be leaked by the second call even with a constant message?
7. If 10,000 rows fail and the detail sample limit is 3, how many rejection warning records would the lab's sampling formula produce if that many rows were allowed? How many detailed warnings are omitted? Does this change the rejected count?
8. Why can a `WARNING` accompany status 0? When would that be unacceptable?
9. Explain why a successful `stdout.flush()` is not a durability guarantee.
10. Why should a library not call `basicConfig(force=True)` at import time?
11. A filter replaces one record in one handler. Does this protect another handler? What is the relevant Python version boundary?
12. How can you prove that a leak-prevention test does not pass merely because all logging was disabled?
13. A file sink fails while the business result succeeds. What two distinct policies might a system adopt? How would you make the choice?
14. How would you investigate duplicate logs without weakening the application's error reporting?
15. Name three appropriate fields and three forbidden fields for a hypothetical LLM API operation.
16. Why do useful local logs not establish comprehensive observability, audit integrity or production readiness?

**Answer guidance:**

1. The output contract determines the mechanism. Business output is stdout; diagnostic events are logged to a separately configured destination. A machine-readable result should not be contaminated by diagnostics.
2. Yes, assuming the handler filter accepts it; the parent logger level is not reapplied during propagation. NOTSET inherits ERROR and prevents record creation for INFO.
3. A non-propagating logger, removed capture handler or level/filter selection may explain it. Test the real sink independently.
4. Logger accepts and routes; handler chooses destination/threshold; formatter renders; filter selects or modifies records. A handler filter applies at that destination, unlike a parent logger filter for descendants.
5. The values still enter the record and may be rendered or retained. Args, extra fields, exception and stack information also carry data. Avoid sensitive values before record construction.
6. `exception` normally requests active exception details. Exception text, source/path and chains may disclose data even if the public message itself is fixed.
7. Four records: three details and one summary; 9,997 details omitted. Rejection count remains 10,000. The actual lab's cap is 100, so this is a hypothetical calculation only.
8. Preview explicitly permits degraded but useful output. A strict transaction or policy requiring all inputs valid would need a different contract and failure status.
9. Flushing a Python stream requests transfer of buffered data; it does not prove another process consumed it or storage persisted it across failures.
10. Forced configuration removes and closes existing root handlers and can disrupt the host or test capture. The process owner chooses policy.
11. No. Python 3.12 added replacement record semantics; a handler-specific copy affects that handler, not all copies or the original.
12. Assert the expected positive event and severity first, then absence from both the record and actual output, and include a negative control.
13. Best-effort diagnostic logging can allow the result to proceed with independent sink-health monitoring. Mandatory audit evidence may require a fail-closed or durable workflow; determine from the explicit requirements and risk, not convenience.
14. Identify the origin logger, handlers and propagation. Reproduce one event, count deliveries, remove unintended routes, and retest every required sink.
15. Approved provider alias, controlled operation/status code and bounded aggregate usage can be appropriate; raw prompts, auth headers and unreviewed response bodies are not default log fields.
16. Logs are selective, can be filtered or lost, do not establish delivery/accuracy or cover every dependency, and require complementary measurements, tracing and operational controls.

## 15. AI-assisted coding verification and evidence discipline

Use AI as a reviewer after your independent attempt, not as the oracle for your own tests. Provide only synthetic examples and sanitized code. Do not upload live environment variables, stack traces with secrets, actual logs or customer data. Ask a reviewer to identify what would cause a false success event, which logging gates could hide a failure, and which fields might leak. Trace each claim to the implementation and an independent test. If a suggestion changes behavior, justify the requirement change before accepting it.

When reviewing AI-generated logging code, inspect every call including `debug`, `exception`, f-strings, format args, `extra`, handler filters, exception chains and third-party configuration. Check `basicConfig(force=True)`, duplicate attachments and global state changes. Inspect the test diff for deleted negative assertions, ignored statuses, excessive mocks, broad exception catches or `caplog` checks that pass when no event exists. Do not let AI remove a regression test to make the suite green. Run an unseen synthetic failure case and explain why it fails or passes; change one requirement and implement it independently. A generated review is not execution evidence.

## 16. Completion evidence and mastery gate

Record the exact Python interpreter and version, pytest version, OS/shell, dependency lock or approved environment reference, working-directory assumptions, synthetic fixture version/digest if useful, effective nonsecret settings and actual commands. Record which tests were collected, which passed or failed, what was skipped or not run, and why. Store sanitized evidence only. Record expected output separately from observed output. Include the red/green negative-control evidence, your independent implementation and a short explanation of residual risk. If you cannot run the tests, mark verification blocked. A passing local suite is not proof of all environments, security or production readiness.

| Mastery requirement | Evidence you must produce |
|---|---|
| Explain the routing mechanism | Correctly trace child and ancestor levels, handlers, filters, and propagation without referring to a solution. |
| Build useful diagnostic events | Stable IDs, correct severity, minimal fields, actionable errors and clear event contract. |
| Verify privacy boundary | Synthetic sentinel absence from expected record and actual output paths while positive events are present. Explain untested sinks. |
| Preserve CLI contract | Correct stdout JSON and status, failure diagnostics on stderr, no false completion. |
| Manage volume | Explain the sample cap, independently calculate aggregate counts, test the boundary. |
| Debug independently | Reproduce wrong severity/duplicate event, explain root cause, restore and rerun meaningful tests. |
| Transfer knowledge | Complete independent exercises and scoped mini-project, defend choices without AI. |
| Document limitations | Explain best-effort delivery, partial output, logging vs audit, and environmental assumptions. |

If any mandatory evidence is missing, revisit the associated section and repeat. Do not claim completion merely because the supplied code was copied or tests ran once. The category's governing completion standards, where available, take precedence over this topic-level learning gate.

## 17. Key takeaways and downstream connection

A logging system is part of an application contract. Choose meaningful events, classify severity according to actual impact, and route records intentionally. Validate configuration before acquiring resources. Protect sensitive information at the source; use narrowly scoped filtering and encoding only as additional controls. Keep results, diagnostics and exit status separate. Bound event volume, distinguish completion from durability, and verify both records and emitted output under normal and failed conditions. Logs can fail or mislead, so do not treat them as infallible proof.

In the next scheduled lesson, `10-structured-logs-correlation-ids-and-basic-metrics.md`, you will retain these safe event semantics but learn to encode structured events, relate events using correlation/job IDs, measure durations with appropriate clocks, and define basic counters, gauges and histograms. Later idempotency, safe-write, retry, shutdown, performance and runbook files rely on accurate operational events at real state transitions. Move on only after you can explain and independently demonstrate the current contract.
