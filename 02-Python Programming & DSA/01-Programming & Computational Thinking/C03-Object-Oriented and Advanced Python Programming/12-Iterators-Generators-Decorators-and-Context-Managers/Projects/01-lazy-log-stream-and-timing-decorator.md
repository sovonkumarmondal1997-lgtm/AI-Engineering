# Project 01 — Lazy Log Stream and Timing Decorator

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C03-Object-Oriented and Advanced Python Programming/`  
**Module:** `12-Iterators-Generators-Decorators-and-Context-Managers/`  
**Directory:** `Projects/`  
**File:** `01-lazy-log-stream-and-timing-decorator.md`  
**Scheduled position:** 44/69 (category), 09/14 (module)  
**Revision:** 1.0  
**Target runtime:** Python 3.13; standard library only  
**Suggested workload:** 6–9 hours of implementation and verification, excluding prerequisite remediation.

> This is an implementation assignment, not a completed application or a turnkey solution. You must design, write, test, and defend your implementation. The small guided demonstrations are independent examples, not the final project. All acceptance results are expected outcomes until you produce actual evidence.

## 1. Project overview and problem statement

Imagine a small inference service that emits diagnostic records into local text files. An engineer wants to find error records, report the number of errors and the combined length of their messages, and measure the time spent actually processing them. The file may contain many records. Loading everything into a list wastes memory when only a running aggregate is needed. Moreover, a consumer might stop after the first error, a record might be malformed, or the second of two input files might be unavailable. The application must not leave files open on those paths.

Build a small synchronous log-processing toolkit that reads synthetic records incrementally, validates and parses each record on demand, filters selected levels, performs bounded-state aggregation, and times the consuming operation through a reusable typed decorator. Demonstrate that the timing wrapper preserves the original callable's behavior, not just its name. Compare the lazy pipeline with an intentionally eager baseline using the same input and aggregation contract.

This project is deliberately a local library and experiment, not an observability product, model server, asynchronous consumer, distributed log collector or deployment. The primary problem is to make processing, ownership and failure behavior independently verifiable. A correct solution requires no GPU, cloud service, API token, database, package server or paid subscription.

## 2. Objectives and curriculum integration

By completing this assignment, you should be able to:

- Identify the differences between an iterable container, an iterator, a generator function and an instantiated generator; use each according to its contract.
- Convert eager collection processing into a pull-based pipeline and explain exactly when each operation runs.
- Design a pure parser and composable lazy transformations with explicit error policies and typed interfaces.
- Separate owned resources from borrowed inputs; verify normal completion, early stop, exceptional completion and partial acquisition cleanup.
- Build a reusable timing decorator using a monotonic duration clock, `try/finally`, `functools.wraps`, `ParamSpec` and a return type variable.
- Verify metadata, displayed signature, static callable relationships and actual runtime results/errors independently.
- Compare equal computations using reproducible allocation and duration experiments, distinguish theoretical analysis from observations, and explain limits.
- Independently write tests, diagnose failures, review changes, preserve contracts, and document evidence.

### 2.1 Required knowledge and lesson map

| Prerequisite | Application here |
|---|---|
| Computer Fundamentals: processes, RAM, storage, Linux/terminal | Understand that open handles and allocations are finite; execute local scripts safely. |
| M02–M05: strings, conditions, loops, functions, closures, collections and complexity | Parser, predicates, aggregation, reference behavior and timing wrapper. |
| M06: exceptions, `try/finally`, `with`, boundary validation | Failure propagation and resource lifetime. |
| M07: text files, UTF-8, streams | Portable path and incremental reading. |
| M08/M09: local environment, modules, unit tests, debugging | Reproducible commands and independent behavioral checks. |
| M10: classes and dataclasses | Small immutable value records and reports. |
| M11: generics, callable types, static vs runtime validation | `Iterable`, `Iterator`, `Generator`, `Callable[P, R]`. |
| [12.01 Iterables, iterators and generators](../SC01-Iteration-Generators-and-Lazy-Pipelines/01-iterables-iterators-and-generators.md) | Pull-based consumption, counting source and exhaustion. |
| [12.02 Generator expressions and memory trade-offs](../SC01-Iteration-Generators-and-Lazy-Pipelines/02-generator-expressions-and-memory-tradeoffs.md) | Lazy transformation and eager comparison. |
| [12.03 Delegation and pipeline composition](../SC01-Iteration-Generators-and-Lazy-Pipelines/03-yield-from-generator-lifecycle-and-lazy-pipeline-composition.md) | Composition, `yield from` and lifecycle. |
| [12.08 Cleanup and exception propagation](../SC01-Iteration-Generators-and-Lazy-Pipelines/08-generator-cleanup-and-exception-propagation.md) | Explicit closure and producer/consumer failure. |
| [12.04 Decorators](../SC02-Decorators-and-Signature-Preservation/04-decorators.md) | Factory, closure, call boundaries and forwarding. |
| [12.05 Signature preservation](../SC02-Decorators-and-Signature-Preservation/05-decorator-functools-wraps-and-preserving-function-signatures.md) | `wraps`, `inspect.signature`, typed wrapper. |
| [12.06 Context managers](../SC03-Context-Managers-and-Resource-Composition/06-context-managers.md) | Successful entry, deterministic exit and ownership. |
| [12.07 Resource composition](../SC03-Context-Managers-and-Resource-Composition/07-enter-exit-contextlib-contextmanager-and-exitstack.md) | Reverse cleanup, `ExitStack`, partial acquisition. |

Later reuse: stage projects `02-log-investigation-and-reliability-cli/`, `03-data-quality-and-transformation-pipeline/`, and `08-streaming-log-processing-toolkit/`. M14 extends standard-library utilities; M15 expands encoding and binary handling; M18 owns production telemetry failure policy; M19 owns concurrency; M21 owns deeper profiling. Do not import those advanced concerns into this lab.

### 2.2 Admission diagnostic (without AI)

Before writing project code, predict the output of `next(iter([1, 2]))`, explain why calling a generator function does not run its body, and write a 10-line `try/finally` or `with` example that closes a text stream after an error. Explain why `break` alone does not close a retained generator. Write an ordinary wrapper that forwards positional and keyword arguments. Explain why `wraps` is not a substitute for runtime validation. Finally, state the expected error count for the fixture in section 6 without running code.

If you cannot do a task, revisit its owning lesson and repeat a fresh variant. A lesson file existing in the curriculum does not establish your mastery.

## 3. Technical stack, workspace and safety

Use a supported patch release of Python 3.13 in an isolated local environment. The required modules are `pathlib`, `io`, `collections.abc`, `dataclasses`, `contextlib`, `functools`, `inspect`, `typing`, `time`, `tracemalloc`, `tempfile`, `statistics`, `unittest`, `platform` and `sys`. All are standard library. A compatible pinned mypy or Pyright installation is required for the static acceptance evidence; choose one, not both. Its installation is a separate development-tool step, not a runtime dependency. No particular checker version is assumed: record and verify your actual version against Python 3.13. Use M08 environment practices; do not install unverified packages. No third-party log parser or data frame library is necessary.

Use a disposable workspace outside the curriculum Markdown tree. The following is a proposed learner implementation layout, not a change to the original roadmap:

```text
lazy-log-stream-lab/
├── README.md                         # your implementation runbook
├── pyproject.toml                    # optional tool configuration; no packaging required
├── logstream.py                      # models, parser, lazy stages, resource adapters
├── timing.py                         # reusable decorator and bounded timing recorder
├── fixtures.py                       # deterministic synthetic data generator
├── benchmark.py                      # equal-work memory and timing experiments
├── demo.py                           # local end-to-end demonstration
├── tests/
│   └── test_logstream.py              # independent acceptance tests
├── typing_checks/
│   ├── positive.py
│   └── negative.py                    # expected failure, excluded from passing checks
└── evidence/
    ├── acceptance.md
    ├── measurements.csv
    ├── environment.txt
    ├── resource-lifetime-adr.md
    └── independent-review.md
```

The two curriculum project documents are this specification and the scheduled `Projects/README.md`. The workspace README is a separate output you produce; do not confuse them. Source and evidence belong in your workspace; generated files should be created in temporary directories rather than mixed with curriculum content. Keep credentials, absolute private paths and real logs out of source, screenshots and evidence.

Suggested setup, from an empty learner-owned directory:

```bash
python --version
python -m venv .venv
```

Activate `.venv` using the operating-system-specific instructions from M08 (POSIX shell: `source .venv/bin/activate`; PowerShell: `.venv\Scripts\Activate.ps1` if allowed by local policy). Alternatively call the environment's interpreter directly; do not weaken execution policies to activate it. Check `python --version` again. Create the implementation files yourself, then run from the workspace root:

```bash
python -m unittest discover -s tests -v
python demo.py
python benchmark.py
```

These commands apply once your files exist. Record the exact Python build, operating system, checker version and commands. Run tests in ordinary interpreter mode, not `-O`. Assertions are test checks, never a substitute for validation of raw input.

## 4. Requirements and constraints

### 4.1 Functional requirements

| ID | Requirement |
|---|---|
| FR-01 | Parse a single synthetic `LEVEL message` record into a typed value with explicit validation. |
| FR-02 | Expose lazy parse and filter generators; use a generator expression for the message-length transformation. |
| FR-03 | Provide a bounded-state summary of selected records and an independent, eager small-fixture oracle. |
| FR-04 | Consume caller-owned files inside their `with` scope; also supply a separately owned file generator and explicit closing contract. |
| FR-05 | Compose two local sources with `ExitStack`, preserving input order and reverse cleanup; test second-open failure. |
| FR-06 | Time a synchronous consumer using a reusable typed decorator, recording one duration/outcome per invocation with a bounded safe sink. |
| FR-07 | Preserve result identity, exceptions, metadata, displayed signature and static callable relationships. |
| FR-08 | Compare lazy and eager aggregate equality, peak traced allocations and separate untraced duration trials on increasing synthetic inputs. |

### 4.2 Non-functional requirements

| Concern | Requirement |
|---|---|
| Correctness | Preserve record order, duplicates, Unicode message length, and zero totals. No silent skip or invented records. |
| Memory | No full input materialization in the lazy path. Retain a bounded number of records and scalar counters. Limit physical read length and concurrent open files. |
| Reliability | Close every successfully acquired owned resource on success, early stop and ordinary exceptions. Propagate application failures. |
| Testability | Inject a counting source, file opener for tracking, and deterministic clock. Use at least one actual temporary file, not only test doubles. |
| Observability | Report duration in seconds and outcome, not raw message text, credentials, full file paths or arguments. |
| Maintainability | Small typed functions with one responsibility; no generic framework, unnecessary inheritance or global unbounded collections. |
| Cost | Local CPU, small deterministic synthetic files, no network, paid resources or background services. |
| Reproducibility | Fixed data formulas, exact commands, measured environment, evidence with expected and actual results. |

### 4.3 Scope decisions

The core assignment accepts only synthetic, finite local input. Maximum record payload: 256 decoded Unicode code points, including level and separator but excluding a trailing line terminator. Maximum simultaneous file sources: two. The benchmark sizes are 1,000, 5,000 and 20,000 lines. The core failure policy is fail-fast; count-and-skip is optional only after core acceptance. The timed unit is a synchronous consumer of records, not an asynchronous task or the constructor of a generator. Do not use threads, subprocesses, cloud endpoints or external logs. The limits are instructional controls rather than universal production defaults.

## 5. Architecture and responsibilities

```text
               caller-owned with scope / owned generator + closing
                                   │
          local file A ──┐         │
                          ├─ ordered lines (bounded reads, pull)
          local file B ──┘         │
                    ExitStack      ▼
                             parse_records
                                   │  LogRecord
                                   ▼
                             filter_level
                                   │  selected LogRecord
                                   ▼
                    message-length generator expression
                                   │  int
                                   ▼
                    summarize (count, total length)
                                   ▲
                  timing wrapper around consuming call
                                   │
                            bounded TimingSample sink
```

The arrows describe data flow. Demand moves in the opposite direction: the consumer requests an item, which may cause multiple reads until a matching record is found. A filter is not a one-input/one-output transform. A single call to `next()` may read many nonmatching records; the first-match test therefore must use a known sequence. No work is scheduled in the background.

| Component | Responsibility | Does not own |
|---|---|---|
| `LogRecord` | Structured immutable-by-normal-assignment level and message | Files, clocks, parser rules beyond its documented construction boundary |
| `parse_line` | Pure string validation and conversion | Source iteration, logging, timing |
| `parse_records` | Incremental parse of caller-owned iterable | Closing borrowed input |
| `filter_level` | Lazy selection in order | Closing borrowed iterator or silently repairing malformed data |
| `bounded_lines` | Incremental bounded text reads | Closing its borrowed handle |
| `owned_records` | Open, parse and release its own file | Caller-owned other resources |
| `two_file_records` | Own up to two files through a single stack and delegate ordered parsing | Retaining the entire file |
| `summarize` | Reduce selected messages into a count and total length | I/O ownership, telemetry retention |
| `timed` | Preserve call semantics while measuring invocation duration | Parsing, aggregation and source ownership |
| `TimingRecorder` | Keep last timing sample and count only | Storing all samples or raw input |
| `fixtures`, `benchmark`, `tests` | Synthetic data, repeatable experiments and independent checks | Production deployment |

Composition here is function composition and a small value model; a class hierarchy would add no clear benefit. Keep the parser and aggregation callable separately. The timing factory captures its clock and recorder in a closure; each invocation uses its own local start and outcome values. Separate record and timing data. Do not store a stream in `LogRecord` or share mutable recorder state unintentionally between tests.

## 6. Input grammar, output and fixtures

### 6.1 Record contract

Use UTF-8 with strict decoding (`encoding="utf-8", errors="strict", newline=None`). Text-file universal newline mode normalizes CRLF and CR line endings to LF; a directly supplied string accepts only LF, CRLF or no terminator. This is a deliberate interface distinction. A physical file may omit its final newline. A blank line is invalid, not EOF; only `readline()` returning the empty string signals EOF. A direct empty string passed as a record is invalid.

The allowed levels are exactly `DEBUG`, `INFO`, `WARNING`, `ERROR`, `CRITICAL`. Case matters. Split once at the first ASCII space. The prefix is the level; the remainder is the message. Require a nonempty message containing at least one non-whitespace character; preserve its other spaces rather than trimming it. Reject embedded carriage return or newline and NUL. Other Unicode characters (including tabs in a nonblank message) are permitted. Use Python `len` for decoded string length, not bytes, grapheme clusters or displayed width. Do not print raw invalid content. A malformed record raises `ValueError` (a custom subclass is permitted); use fixed reasons such as `invalid record level`, `missing message`, `record too long`, or `invalid character`. Non-string direct parser input raises `TypeError` with a fixed reason. File decode errors and I/O errors propagate. Do not intentionally print their raw exception details to application telemetry; detailed local traceback is restricted to synthetic data.

For `bounded_lines`, read using `handle.readline(258)`. With normalized newlines, a valid payload of 256 characters plus optional LF has length at most 257. A returned chunk of 258 characters is necessarily invalid and must raise `ValueError` immediately; do not feed the remainder as another record. Also reject a payload exceeding 256 if EOF yields a shorter chunk without a newline. The parser repeats its payload validation because it also accepts nonfile iterables. Do not call `strip()` on the entire record or `split()` with arbitrary whitespace. The text layer may read ahead and buffer bytes internally: the limit bounds each decoded returned chunk, not total process memory or bytes read from disk. For arbitrary iterable sources the caller may already have allocated a huge string; the parser cannot undo upstream allocation.

### 6.2 Fixed fixtures

Create fixtures with explicit newlines; the following code fence is a text fixture, not executable Python.

**mixed.log** (LF; final newline present)

```text
INFO x
ERROR y
WARNING wait
ERROR retry now
DEBUG trace
ERROR café
```

Expected selected ERROR records, in order: `("ERROR", "y")`, `("ERROR", "retry now")`, `("ERROR", "café")`. Expected summary: `count=3`, `message_chars=14` (1 + 9 + 4). The small roadmap fixture `INFO x\nERROR y\n` yields exactly one record `ERROR y` and summary `(1, 1)`.

**empty.log**: zero bytes, not a file containing a newline. Expected summary `(0, 0)`.

**malformed.log**: `ERROR ok\nINVALID secret-placeholder\nERROR unread\n`. Expected first selected record `ERROR ok`, then `ValueError` on next demand; the third line is not yielded. `secret-placeholder` is synthetic and must not appear in parser diagnostics or timing telemetry.

**two-file case**: `a.log` contains `INFO x\nERROR A\n`; `b.log` contains `ERROR B\n`. Expected ordered messages `A`, `B`; summary `(2, 2)`. In the missing-file scenario ensure `missing.log` does not exist in the temporary directory. `FileNotFoundError` must propagate, and a retained reference to `a.log`'s handle must show `.closed is True`.

**Boundary cases** (construct independently): final newline omitted; CRLF; 256-character payload (`"ERROR " + "x" * 250`); 257-character payload; 10,000-character physical line (small bounded local failure fixture); non-ASCII text; duplicated records; only nonmatching levels; blank or whitespace-only message; wrong level casing; tab instead of separator; NUL; embedded newline; non-string direct input; invalid UTF-8 bytes. Do not add real log content.

### 6.3 Output contract

Use small frozen dataclasses or an equally clear immutable-by-interface value representation:

| Model | Fields and invariants |
|---|---|
| `LogRecord` | `level: str` in the allowed set; `message: str` validated by parser; payload length within bound. |
| `Summary` | `count: int`, `message_chars: int`, both nonnegative; for the valid nonempty-message grammar each selected record contributes at least one code point; zero count implies zero total. |
| `TimingSample` | `elapsed_seconds: float` finite and nonnegative under trusted clock contract, `succeeded: bool`. No arguments, result or exception payload. |

Construct `LogRecord` through `parse_line` at raw-data boundaries. If you expose public direct construction for untrusted input, explicitly validate there too; a frozen dataclass alone does not enforce types or deep immutability. For this lab other models are internal trusted results, constructed by valid code paths. Avoid hashing or custom special methods unless justified. A recorder holds a single last sample (or `None` before the first call) plus a counter. Counters are Python integers, not fixed-width machine integers.

The demonstration may print `count=3 message_chars=14` and one nonnegative elapsed time. The measured number is variable; it is not a golden value. The summary is the return value of the consumer, not a string printed by a generator.

## 7. Public interfaces and behavioral contracts

Use the following interface design (signatures, not a complete implementation). Choose a consistent name scheme and retain these semantics. Record any changes in the resource-lifetime ADR. `Path`, `TextIO`, `Iterable`, `Iterator`, `Generator`, `Callable`, `ParamSpec`, `TypeVar` are standard typing/library constructs.

| Interface | Preconditions and postconditions |
|---|---|
| `parse_line(line: str) -> LogRecord` | Pure, deterministic, no mutation, validates line; raises fixed-message `ValueError` or `TypeError`. |
| `bounded_lines(handle: TextIO) -> Iterator[str]` | Open caller-owned readable text stream using specified newline policy; yields each bounded line; error on oversized record; never closes handle. |
| `parse_records(lines: Iterable[str]) -> Iterator[LogRecord]` | Borrowed finite iterable; parsing starts on first demand; preserves order; errors propagate at consumption. |
| `filter_level(records: Iterable[LogRecord], level: str) -> Iterator[LogRecord]` | Level must be supported; invalid level raises `ValueError` on first demand (including empty source), before consuming upstream. Records are trusted parsed objects. |
| `owned_records(path: Path, *, opener: Callable[[Path], TextIO] = open_text) -> Generator[LogRecord, None, None]` | Trusted opener returns an open readable file or raises without retaining resources. Acquires inside generator body; owns and closes on termination or explicit `close()`. A never-started generator opens nothing. |
| `two_file_records(first: Path, second: Path, *, opener: Callable[[Path], TextIO] = open_text) -> Generator[LogRecord, None, None]` | Opens both files on first demand, in order; if second acquisition fails closes first and yields nothing. Processes all first-file records then second-file records. Owns both until exhaustion, error or explicit closure. |
| `summarize(records: Iterable[LogRecord]) -> Summary` | Consumes selected records to exhaustion; returns count and total length. Does not acquire or close external resources. No partial report on error. |
| `timed(recorder: TimingRecorder, *, clock: Callable[[], float] = perf_counter)` | Factory for a decorator preserving callable parameter and return relationships; trusted synchronous clock and recorder. See section 10. |

The opener `open_text(path)` should use `path.open("r", encoding="utf-8", errors="strict", newline=None)` and return a handle whose responsibility transfers to the caller. Type annotations are not a runtime security barrier. Do not open unknown paths based on raw log contents. For tests, injected openers must behave like the contract and retain handles for inspection, not deliberately violate file acquisition ownership.

### 7.1 State and ownership

```text
Owned generator: CREATED (no handle)
        next() -> RUNNING (open handle)
        yield  -> SUSPENDED (handle remains open)
        next() -> RUNNING
        exhaustion / exception / explicit close -> CLOSED (cleanup attempted)

Borrowed stage: CREATED -> SUSPENDED -> CLOSED
        closing stage does not transfer or release caller's file ownership
```

The diagram assumes successful cleanup. If a close operation itself raises, surface the failure; do not claim the resource closed merely because an exit was called. An unexpected release failure can become the active exception with the original failure available through exception chaining; do not suppress it to manufacture a pass. Use actual `.closed` and test evidence. An exception raised by the consumer outside the generator does not automatically enter that generator. Use the owning scope to close it. Do not rely on reference-counting or garbage collection timing.

## 8. Implementation sequence — guided to independent

| Milestone | Work | Evidence before continuing |
|---|---|---|
| A | Write contracts, hand-calculate expected results, create small synthetic fixtures | Inputs and expected outputs committed before implementation |
| B | Implement pure parser and test invalid cases | Parser tests including Unicode and record-length boundaries |
| C | Implement lazy parsing, filtering, generator expression and summary | First-demand trace, exhaustion, empty and malformed input tests |
| D | Add caller-owned file path, owned generator and two-file `ExitStack` scope | Actual handle state, early termination, exception and partial acquisition tests |
| E | Implement decorator and recorder | Deterministic clock, metadata, signature, result identity, exception identity and invalid-call tests |
| F | Integrate end-to-end demo, benchmark equal computations | Small golden fixture, memory results and separately timed repeats |
| G | Independently review, mutate and restore implementation; run static checker and complete acceptance | Evidence and independent defense |

Do not implement every function at once. After each step, predict outcomes, test the smallest interface, inspect the first failing assertion, fix the underlying issue, and rerun the tests. Keep tests and source changes small and reviewable. Do not start benchmarking an incorrect program.

### 8.1 Guided activity A — prove pull behavior with a counting source

Run this independent demonstration in a new scratch script; it intentionally has no parser or file dependency.

```python
from collections.abc import Iterator

produced: list[str] = []  # small test trace only, not production state


def source() -> Iterator[str]:
    for value in ("INFO x", "ERROR y", "ERROR z"):
        produced.append(value)
        yield value


rows = source()
selected = (row for row in rows if row.startswith("ERROR "))
assert produced == []
assert next(selected) == "ERROR y"
assert produced == ["INFO x", "ERROR y"]
assert list(selected) == ["ERROR z"]
assert list(selected) == []
print("pull behavior verified")
```

The generator expression evaluates its outermost iterable expression at construction; in this case obtaining an iterator from an existing generator does not advance its body. On first demand it consumes `INFO x` and `ERROR y`, and stops before `ERROR z`. Notice that `list(selected)` consumes what remains. The trace deliberately uses a short list for test observability. In your project test, replace `startswith` with your actual parser and filter and use a counter; assert no third item read. Test direct first-record demand from `parse_records` separately (one upstream record).

### 8.2 Guided activity B — deterministic closure and partial acquisition

This demonstration uses `StringIO` handles, retains references and triggers a second acquisition failure. It is not a substitute for the required real-file test.

```python
from contextlib import ExitStack
from io import StringIO

first = StringIO("ERROR A\n")
try:
    with ExitStack() as stack:
        stack.enter_context(first)
        # A second open would fail here.
        raise FileNotFoundError("synthetic missing source")
except FileNotFoundError:
    pass  # test harness handles the expected failure, not the pipeline
else:
    raise AssertionError("expected second acquisition failure")
assert first.closed
print("partial acquisition cleanup verified")
```

Your implementation must use the actual opener for both files. Register each successful entry before the next acquisition. Put `yield from` inside the stack scope, not after it exits. Add a tracking opener in tests that records acquisition and close order using a tiny context-managed fake or a delegating handle; separately retain actual file objects to assert `.closed`. A manager that fails during its own entry must release its own partial acquisitions: the surrounding stack cannot register an exit that was never successfully entered. Standard file opening returns a usable handle or raises. Verify reverse release on both normal and exceptional exit.

### 8.3 Guided activity C — timing boundary and signature

Use this independent example to see why measuring generator construction is not measuring consumption. The event trace deliberately avoids any dependence on the computer’s actual speed.

```python
from functools import wraps
from inspect import signature

steps: list[str] = []


def produce():
    steps.append("work")
    yield 1


def trace_call(fn):
    @wraps(fn)
    def wrapper(*args, **kwargs):
        steps.append("start")
        try:
            return fn(*args, **kwargs)
        finally:
            steps.append("end")
    return wrapper


def consume(rows, *, factor=1):
    """Consume all records."""
    return sum(rows) * factor


created = trace_call(produce)()
assert steps == ["start", "end"]
wrapped = trace_call(consume)
assert signature(wrapped) == signature(consume)
assert wrapped(created, factor=3) == 3
assert steps == ["start", "end", "start", "work", "end"]
print("measurement boundary verified")
```

This traces ordering, not elapsed seconds. Your typed timing adapter must use `perf_counter` and a deterministic fake clock for tests. Explain why `wraps` lets the default `inspect.signature` follow `__wrapped__` but does not alter the underlying `*args, **kwargs` binding. In an actual decorated call the target still enforces its own parameter constraints.

## 9. Implementation tasks: parser, lazy stages and resource scopes

### 9.1 Pure parser (independent)

Start with the line format in section 6. Write `parse_line` from scratch. Do not read files or print inside it. Remove at most one allowed trailing line terminator, then enforce payload length, disallowed characters and exact first-space grammar. Validate message and level and construct the record. Write tests first for fixed valid and invalid fixtures. Compare error messages with a fixed expected reason; verify raw payload is not included. Avoid broad `except Exception` around parsing; a programming defect is not a malformed record.

### 9.2 Lazy stages and aggregate (independent)

Implement `parse_records` using a generator function, `filter_level` using a loop or generator with first-demand validation, and `summarize` using a generator expression producing one `len(message)` per selected record. Compute both count and total in a single loop over lengths. Do not calculate count using a separate pass over the same iterator. Preserve duplicates and order; filtering never skips malformed records because parsing is upstream. For a small eager oracle, independently construct expected record tuples from fixed fixtures; then also build an eager implementation that parses every input record and materializes the selected records before aggregation. Compare outputs and summaries, but do not use an eager implementation sharing the same parser as your only oracle.

Prohibited in the lazy processing path: `read()`, `readlines()`, `list(lines)`, `list(records)`, sorting the full source, a growing set of all messages, accumulating raw records in telemetry, or consuming the iterable twice. Small test fixtures may use lists for expected outputs. Do not claim lazy memory savings from merely returning a generator while storing all upstream inputs in a list.

### 9.3 Resource scopes (independent)

Implement three modes and test each independently:

1. **Caller-owned:** `with open_text(path) as handle:` then build a borrowed bounded-lines/parse/filter chain and consume within the block. Closing a borrowed stage is not ownership transfer. Never return a live borrowed iterator from inside a file scope for use after the scope.
2. **Generator-owned:** acquire inside the generator body with a `with` scope; delegate to the parser. The caller must use `with closing(owned_records(path)) as records:` around partial consumption or any use where failure could interrupt exhaustion. Confirm that a never-started generator opens nothing, normal exhaustion closes, and explicit closure works after one yield. For the real-file test keep a reference to the handle through a tracking opener. Force a parser error and a consumer exception separately. Retain references so immediate CPython object destruction cannot hide a defect.
3. **Two owned files:** `with ExitStack() as stack:` inside the generator body; `enter_context` each handle in input order before yielding; use `yield from` for each parser iterator while the stack is active. Wrap the whole generator in `closing` at the call site if not guaranteeing full consumption. The first file is opened before the second, but no records are delivered until both are acquired. The stack holds two exits, not all records. If a second acquisition fails, the first closes immediately; if the consumer stops during first-file processing, both handles close in reverse order.

You can design a manager factory instead of a generator-owned API as an optional comparison, but the core task requires you to demonstrate explicit closure of an owned generator. Document which object owns each resource and which layer is responsible for early termination. Do not close arbitrary input iterables from a generic parser or filter. If a borrowed `yield from` is used, remember that closing a delegating generator may forward close to the delegated iterator; only delegate to an iterator whose closure semantics you control. A `for`/`yield` stage avoids assuming ownership of a borrowed iterator. Do not return from a `finally` block to hide an exception.

## 10. Implementation task: typed timing decorator

### 10.1 Measurement and behavior

The timer wraps a normal synchronous function such as `summarize_selected(records, *, level)` that filters and consumes its input. Start immediately before invoking the wrapped function, stop in `finally` after it returns or raises. Return its exact object, not a reconstructed equal copy. Re-raise the same application exception (a bare `raise` if an `except` branch is used). Do not catch ordinary exceptions simply to report success. Record one sample on either completion path, including `KeyboardInterrupt` under the trusted sink/clock contract, without suppressing it. A returned generator is not consumed by the decorator; applying this decorator to a generator function measures creation only and is not the project metric.

Define success as the wrapped callable returning normally. It does not imply the caller later closes a source successfully or the overall application succeeded. The consumer timer includes the work of upstream `next()` calls it triggers, including deferred opening if the generator owns the file. It excludes setup completed before the call and cleanup performed after it. If you wish to measure end-to-end open/consume/close, wrap a separate synchronous orchestrator containing all those operations and label the boundary. Never compare measurements from different boundaries as though they measured the same operation.

Use a trusted non-throwing finite monotonic clock and a safe in-memory recorder retaining the last sample plus count only; no file I/O, network calls or arbitrary third-party sinks. Default clock is `time.perf_counter`, and test doubles return deterministic finite nondecreasing numbers. Use the difference of calls, not the absolute counter value. For this local scope, unexpected ordinary instrumentation exceptions should not replace the target outcome: protect start/end sampling and recording, discard an unsuccessful sample, and still call/return/propagate the target as appropriate. An invalid injected clock is a dependency contract failure, not a measured duration; don't record negative or nonfinite values. You may use `math.isfinite` for this check. Do not catch `BaseException` from the instrumentation to hide interruption; external interrupts, process termination and memory exhaustion are outside guaranteed telemetry behavior. Test the normal trusted path and an ordinary failing sink. No promise of successful telemetry during process failure. The production policy for reporting telemetry failures belongs to M18.

### 10.2 Interface design and implementation guidance

Use a `ParamSpec` for the argument list and a `TypeVar` for the result, rather than an untyped `Callable[..., Any]` or unsupported cast. The inner decorator takes `Callable[P, R]` and returns `Callable[P, R]`. The wrapper receives `*args: P.args`, `**kwargs: P.kwargs`, returns `R`, and is decorated by `wraps(fn)`. The factory closes over its recorder and clock. Its callable type may be expressed using an explicitly generic decorator protocol or a checker-supported generic factory; verify with the selected checker. No need to build a complex generic class hierarchy just for this wrapper. Do not edit `__signature__` to hide bad forwarding.

Pseudocode (not executable Python, you must implement):

```text
factory(recorder, clock):
    return decorator(fn):
        wrapper(*args, **kwargs):
            try to sample start; if ordinary instrumentation failure, mark unavailable
            succeeded = false
            try:
                result = fn(*args, **kwargs)
                succeeded = true
                return result
            finally:
                if start available:
                    try to sample end, validate duration, and record sample
                    on ordinary instrumentation failure, discard sample
        apply metadata preservation to wrapper
        return wrapper
```

Avoid `return` inside `finally`. Use isolated recorder instances in tests. Preserve the original name, docstring, annotations and `__wrapped__` relationship as applicable to ordinary functions; check default `inspect.signature` against the original and use `follow_wrapped=False` to inspect the actual wrapper. Actual runtime tests must call it with a positional-only argument, a keyword-only argument and invalid combinations; verify the result is identical by `is`, not merely equal, and that the raised exception instance is identical. Do not use `sleep()` to test duration. Use `iter([10.0, 10.25])` or a small fake clock in a deterministic test and assert exactly `0.25`. Use a second fresh recorder and clock for error-path tests. Test a zero elapsed value; zero is valid. The sample count tracks successful recordings, not necessarily all invocations if the instrument failed.

## 11. Integrated demo and independent test design

Build `demo.py` with a `main()` and main guard. Generate the fixed synthetic fixture in a `TemporaryDirectory`, run all three source modes in their own scopes, and print only the selected summary and elapsed value for the main happy path. Demonstrate early stop with a retained generator and `closing` without printing raw data. For failure demonstrations, handle only the expected type in the outer demo/test, not in parser or pipeline. Use fresh sources per run. No partially successful summary may escape from a failed aggregate. Avoid logging each record; that would create another consumer and distort benchmark results.

### 11.1 Verification matrix — original acceptance IDs

All eight are required. Subchecks make the original roadmap outcomes measurable; IDs are preserved. Expected values below are requirements, not recorded test results.

| ID | Arrange / action | Required observation and evidence |
|---|---|---|
| LOG-01 | Small `INFO x`, `ERROR y`; mixed fixture; duplicate/Unicode records | Exactly `ERROR y` for small fixture; mixed records in specified order and `(3,14)`; duplicates preserved. Unit assertions against independent expected tuples. |
| LOG-02 | Counting input yielding `INFO x`, `ERROR y`, `ERROR z`; build pipeline, request one selected item | Zero records consumed at construction; exactly 2 after first selected item; direct first parsed item consumes 1; third remains unread until next demand. Record exact counter values. |
| LOG-03 | Empty stream and only nonmatches; consume exhausted iterator again | Empty output; `(0,0)` summary; no invented rows; exhausted iterator produces nothing. |
| LOG-04 | Valid, malformed, valid; construct parser/filter, call next twice; boundary and decode tests | Construction succeeds, first item valid, second raises `ValueError` without raw content; third not yielded. Invalid level argument fails before upstream consumption. Invalid UTF-8 propagates during file consumption (decoder read-ahead can surface it before a preceding line is yielded). |
| LOG-05 | Real owned file and retained handle; normal exhaustion, early stop, parser failure, consumer failure, never-started close; borrowed mode | Closed on all owned termination paths after acquisition; never-started acquires zero; borrowed handle remains open until caller exit. Check `.closed`, not only flags. |
| LOG-06 | First and second files; missing second; successful pair then early stop/exception | Second-open `FileNotFoundError` unchanged in type, first handle closed, no record delivered; successful acquisitions in A,B order and release B,A; real files plus tracked event double. |
| LOG-07 | Decorate normal callable, failing callable, invalid call and timed consumer; deterministic clock | Return identity, exception identity, metadata/`__wrapped__`, displayed signature, parameter forwarding, nonnegative sample; exact fake duration; consumer work inside timing boundary. Trusted recorder one sample per call, ordinary recorder failure doesn't change target outcome. Checker evidence per section 12. |
| LOG-08 | N=1,000,5,000,20,000, generated bounded records; eager and lazy modes with same summary | Expected count and length by independent formula, equality for all N, actual peak traced bytes for each and independent timing repeats; source/consumer buffering and environment disclosed; no fixed speed or universal ratio claim. |

### 11.2 Test suite requirements

Use `unittest.TestCase` with `assertEqual`, `assertIs`, `assertRaises`, `assertTrue`, `assertFalse`, and `subTest` where appropriate. Use `TemporaryDirectory` or `addCleanup` to keep tests isolated. Every test must either assert an exact observable outcome or explicitly fail if an expected exception is absent. Keep a real file handle reference in ownership tests until after checking state, and register a fallback cleanup for test hygiene; fallback occurs after assertion so it cannot hide the defect. A test double is useful for counting reads, acquisition order and clocks, but do not mock the parser, filter or timing wrapper that you are supposed to test.

Suggested individual test cases (group subtests only when they represent the same contract):

| Test name suggestion | Checks |
|---|---|
| `test_parse_known_records` | All supported levels, Unicode, duplicate order, CRLF direct input and omitted newline. |
| `test_invalid_records` | Unknown level, lowercase level, missing separator, missing/whitespace-only message, NUL, embedded newline, non-string, no raw payload in error. |
| `test_line_limit` | 256 accepted, 257 and 10,000 rejected, no truncated line emitted. |
| `test_filter_and_summary` | LOG-01 exact records and summary. |
| `test_lazy_first_match` | LOG-02 exact consumption. |
| `test_empty_and_exhaustion` | LOG-03. |
| `test_deferred_failure` | LOG-04 exact demand trace and malformed line. |
| `test_invalid_filter_before_read` | Invalid selection even on empty source, no upstream advance. |
| `test_borrowed_resource` | Caller owns handle, stage closure not file closure, caller exit closes. |
| `test_owned_normal_early_and_never_started` | Three separate ownership scenarios. |
| `test_owned_parser_and_consumer_failures` | Two independent exception paths. |
| `test_bad_utf8` | Temporary invalid byte fixture, decoding failure and actual handle closure. |
| `test_second_open_failure` | Real missing file and retained first handle. |
| `test_pair_order_and_early_close` | A,B acquisition and B,A release; correct message order. |
| `test_timer_success_and_failure` | Identity, metadata and exact deterministic duration. |
| `test_timer_invalid_calls` | Positional-only/keyword-only forwarding and TypeError. |
| `test_instrumentation_failure` | Ordinary recorder failure and failed clock; original result/error preserved. |
| `test_timing_consumption_boundary` | Target consumes generator between clock samples. |
| `test_eager_lazy_golden` | Equal summaries and formula; not only equality between two implementations. |

Test names are illustrative; coverage of each scenario matters more than a count. For acceptance LOG-08, actual measurements are a separate experiment, not a timing assertion in unit tests. Never assert a specific peak allocation value or that a lazy implementation is faster on every computer.

### 11.3 Real-file fixture creation demonstration

Run independently to see safe temporary-file ownership, not as your project implementation:

```python
from pathlib import Path
from tempfile import TemporaryDirectory

with TemporaryDirectory() as tmp:
    path = Path(tmp) / "sample.log"
    path.write_text("INFO x\nERROR y\n", encoding="utf-8", newline="\n")
    with path.open(encoding="utf-8", errors="strict", newline=None) as handle:
        assert handle.readline(258) == "INFO x\n"
        assert handle.readline(258) == "ERROR y\n"
        assert handle.readline(258) == ""
    assert handle.closed
assert not path.exists()
print("temporary fixture verified")
```

In your fixture generator create files line by line rather than building a giant string. Use a new temporary directory per run. Do not create or overwrite a named file outside that directory. No need for administrator privileges. Use known fixture names only.

## 12. Static callable and interface verification

Use a checker configured for Python 3.13 with strict diagnostics, recording its exact installed version. For mypy, after implementing source and the positive fixture, run from workspace root:

```bash
python -m mypy --strict --python-version 3.13 logstream.py timing.py typing_checks/positive.py
python -m mypy --strict --python-version 3.13 typing_checks/negative.py
```

The second command is expected to fail. Review actual diagnostic location and category, not just a nonzero status (missing imports or syntax errors are not evidence of correct typing). If using Pyright, configure `pythonVersion: "3.13"`, `typeCheckingMode: "strict"`, and equivalent includes/excludes; invoke the negative file separately. Record exact settings and output. If neither checker is available, mark static verification outstanding; do not claim acceptance. Tests and demo need not have the same strict check configuration unless included, but annotate public interfaces and independently check code that is included. No unnecessary `Any`, broad `# type: ignore` or unsupported casts. Type contracts are independent of runtime correctness.

Positive fixture design: define an ordinary function `combine(n: int, /, *, suffix: str) -> str`, decorate with `timed`, then call it correctly and use `typing.assert_type(result, str)` in a checker-positive fixture. Also assign the typed consumer result to `Summary` and use the iterator return annotations in a real loop. Negative fixture: call the decorated function with a string where `int` is expected; omit the required keyword-only `suffix`; pass it positionally; assign a string result to an integer; pass raw strings to the summary that expects `LogRecord`. Keep the negative file out of ordinary runtime discovery. These are proposed diagnostics, not pre-executed checker results. Do not give the checker a dummy reimplementation of the decorator instead of your actual code.

Verify four distinct contracts: copied metadata, introspection via `inspect.signature`, static parameter/result relationship and runtime invocation. A passing checker alone does not prove valid data or cleanup; a correct `inspect.signature` alone does not prove forwarding.

## 13. Benchmark and memory-efficiency protocol

### 13.1 Theory and controlled workload

Let N be record count, L the maximum decoded payload length and K the number of selected records. Scanning and parsing all records is O(N·L) under ordinary string operations; for fixed L this is linear in N. Both eager and lazy full-work paths do comparable parser/filter/aggregation work. An eager retained list of K selected records takes O(K·L) extra payload storage plus container/reference overhead. A one-pass lazy summary retains O(L) record payload plus a bounded number of pipeline frames, buffers and aggregate fields, assuming no downstream retention. Two-file ownership uses a fixed number of handles. Arbitrary precision counts grow logarithmically in bit size with N; calling the scalar aggregate constant-size refers to its number of fields, not unbounded integer bit size. A file can still be large on disk; a text decoder may buffer beyond the current line. Time-to-first-match depends on how many upstream records must be inspected. Generators are synchronous and do not imply concurrency or automatic backpressure beyond demand on the local iterator.

Use deterministic synthetic input: for `i` in `range(n)`, emit `ERROR item` when `i % 4 == 0`, otherwise `INFO item`, with LF. The selected message `item` has four code points. Expected error count for any nonnegative N is `(N + 3) // 4`; expected total is four times that. This independent formula and the small golden fixtures protect against the two implementations sharing a defect.

| N | Expected count | Expected total message characters |
|---:|---:|---:|
| 1,000 | 250 | 1,000 |
| 5,000 | 1,250 | 5,000 |
| 20,000 | 5,000 | 20,000 |

The required memory comparison uses a fresh **generated iterable** for each trial to isolate record materialization from file buffering. Implement `fixtures.generated_lines(n)` lazily; no prebuilt list. Lazy path: `summarize(filter_level(parse_records(generated_lines(n)), "ERROR"))`. Eager path: materialize the same selected records into a list then call `summarize` on it. Keep the list alive during aggregation. This isolates the cost of retaining selected records; it is not a comparison of different parsers. Use the same source, filter and consumer, no decorator or recorder in either benchmark path. Also run a real file of the same fixture for correctness (optional separate measured file-backed comparison); do not combine file-based results with generated-source results in the same series.

### 13.2 Measure peak traced allocation

Use a fresh ordinary process without tracing already enabled. Imports and test setup occur before tracing; start tracing immediately before creating/consuming the fresh source. Collect peak in bytes using `tracemalloc.get_traced_memory()[1]` before stopping. Stop in `finally`. Verify results outside the measured interval, and never print inside it. Use three independent trials per N and mode. Alternate order by trial to reduce systematic warm-up bias; report all raw peaks and median. If an experiment fails, keep its failure record and rerun after fixing the cause, not after changing the expected outcome.

The following executable demonstration measures a tiny unrelated workload; adapt the measurement helper for your typed `Summary` return and your actual workload. It does not report project measurements.

```python
import tracemalloc
from collections.abc import Callable


def measure_peak(work: Callable[[], int]) -> tuple[int, int]:
    if tracemalloc.is_tracing():
        raise RuntimeError("start in a process without active tracing")
    tracemalloc.start()
    try:
        result = work()
        _, peak = tracemalloc.get_traced_memory()
    finally:
        tracemalloc.stop()
    return result, peak


result, peak = measure_peak(lambda: sum(range(100)))
assert result == 4950
assert peak >= 0
assert not tracemalloc.is_tracing()
print("allocation measurement helper verified")
```

Peak traced allocations are not total RSS, GPU memory, all native allocations, file-cache memory or a guaranteed physical memory footprint. The tracer itself adds overhead. Some values and runtime internals may already be allocated. Report exactly what is measured. Repeated interned or constant strings can affect the allocation pattern; the `LogRecord` objects and list still represent retention. If the lazy path grows unexpectedly, inspect retained source data, consumer accumulation, telemetry history and buffering before claiming a memory benefit.

### 13.3 Measure time separately

After correctness and memory trials, run one untraced warm-up for each mode and N. Use five timed trials per mode and N with fresh source per call, alternating order; take `perf_counter()` immediately before and after the same computation boundary used for both. Record seconds, median and range. Confirm `tracemalloc.is_tracing()` is false. Do not use a timed trial with tracing enabled as an ordinary runtime comparison. Include generation, parsing, filtering and aggregate work in both paths; exclude fixture creation on disk, imports, result verification and printing. Do not test performance with synthetic clock values. A zero duration may be possible for very short work at clock resolution; don't divide by zero when reporting throughput. Throughput is optional, calculated as N / elapsed seconds only when meaningful, labeled with its workload and boundary.

A generator pipeline may be slower because of per-item suspension and function calls. A list may improve repeated traversal but consumes storage; this assignment uses a single pass. Do not force a conclusion or selectively report the best result. A failed memory expectation is an investigation, not permission to alter or omit measurements. No hard allocation or speed threshold independent of machine/environment is imposed.

### 13.4 Evidence format

Write raw rows to `evidence/measurements.csv` using columns:

```text
source_kind,n,mode,measurement_kind,trial,selected_count,message_chars,peak_bytes,elapsed_seconds
```

For allocation trials use `measurement_kind=peak` and leave elapsed blank; for untraced timing trials use `measurement_kind=duration` and leave peak blank. Expected raw core trials: 3 sizes × 2 modes × (3 + 5) = 48 rows (warmups excluded). Verify independent formula on each row. Report the median of each appropriate column grouped by N and mode, range of elapsed times, any anomalies, interpreter, OS, clock info, tracing status, and the exact code revision. Do not fill a table with plausible but unobserved numbers.

| N | Mode | Expected summary | Median peak bytes (actual) | Median seconds (actual) |
|---:|---|---|---|---|
| 1,000 | lazy / eager (separate rows in evidence) | (250, 1000) | pending | pending |
| 5,000 | lazy / eager | (1250, 5000) | pending | pending |
| 20,000 | lazy / eager | (5000, 20000) | pending | pending |

If your machine is constrained, keep the small three sizes; reduce optional experiments, not core acceptance. Record resource limitations and any unexecuted trial honestly. Do not scale to millions of lines, download datasets or run unbounded loops for this assignment.

## 14. Security, failure handling and operational constraints

- Treat raw logs as input, never executable code. Use explicit validation; no `eval`, dynamic imports, shell command construction, pickle, or reading a path extracted from a message. Use only the synthetic fixtures under your own temporary workspace. Never inspect real service logs or upload sensitive data.
- Fail fast on malformed input, invalid level, missing file, encoding errors and unexpected I/O. No broad catches that convert a failure into an empty successful report. Optional recovery comes later; distinguish format errors from I/O and programmer errors.
- Resource ownership is explicit. Close only what you own; no `del` or `gc.collect()` as a cleanup strategy. A never-started generator acquires nothing. Test early termination and failure under retained references. Scope all file accesses and test temporary directory removal.
- Limit read chunks, open files, benchmark sizes and recorder retention. These controls bound this exercise, not arbitrary untrusted sources; trusted local scope avoids symlink/path traversal complexity. Do not treat a resolved path or string prefix as a complete security boundary.
- No user message, exception payload, credentials or arguments in telemetry. Raw invalid UTF-8 or OSError may contain details in traceback; do not expose full tracebacks in user-facing reports. Preserve error for debugging in this synthetic local test harness. Do not pretend sanitizing one error message protects all diagnostics.
- Ordinary instrumentation failure must not mask target result/error. Do not suppress process-control exceptions. A failed close is a real cleanup failure, not a success to report. No retry loops in core; retry and production observability policy are later topics.

## 15. Debugging and engineering trade-offs

| Symptom | Likely cause | Investigation and correction |
|---|---|---|
| No records after an earlier print | Iterator exhausted by debugging | Trace `next()` calls; use fresh source for a second pass. |
| Validation error occurs on construction | Eager parser call or list materialization | Trace when generator body runs; ensure generator stages are created before demand. |
| First match reads all lines | Materialization or lookahead | Use LOG-02 counter with exact expected count. |
| Blank line accepted or final record lost | Confused EOF and empty payload | Compare `readline()` empty return with `"\n"`; test omitted final newline. |
| Excessive memory | Upstream list, retained output, telemetry log or large line | Inspect retention and compare measured peaks under fixed source/consumer. |
| File remains open after `break` | Missing owning scope | Retain handle reference, close explicitly, test before fallback cleanup. |
| Second open failure leaks first | Acquired both before registering cleanup | Register each successful entry immediately inside `ExitStack`. |
| Wrapper returns `None` or loses kwargs | Missing `return`, incomplete forwarding | Test exact identity and keyword-only calls. |
| Correct displayed signature but wrong actual call | `wraps` masks wrapper defect during introspection | Inspect raw signature and execute real valid/invalid calls. |
| Timer seems impossibly fast | Measures generator creation only | Use trace from section 8 and time a consumer. |
| Failure becomes a successful empty result | Overbroad catch or `return` in `finally` | Assert original exception identity and review error branch. |
| Peak is different on each run | Allocation state, tracing boundaries, runtime | Report repeated trials and environment; do not overfit one number. |

Choose simple functions for transformations; use classes only for value models and bounded recorder. Prefer caller-owned scope when all processing fits inside one `with`; an owned generator is useful for a portable streaming interface but adds a caller closure obligation. `ExitStack` is justified when resources are composed and partial acquisition matters; a single file needs only `with`. Eager lists remain reasonable for small repeated or indexed traversal, but not for this single-pass bounded aggregate. A timing wrapper centralizes a cross-cutting concern but creates hidden call overhead and failure policy; direct instrumentation can be clearer for a single experiment. Record these choices, not just pattern names.

## 16. Independent extension and code-review exercise

After the core project passes, implement one independent change without AI or a copied solution. Choose either (A) count ERROR and CRITICAL records in a single pass with separate fixed counters and one overall length, or (B) stop after the first two selected records while guaranteeing owned cleanup and leaving later malformed data unread. Define expected outputs and at least three new tests first. Do not silently modify the original `LOG-01` through `LOG-08` contract; either add a separate function or explicit new mode. If pursuing optional count-and-skip, catch only parser-format errors around one record, count rejections without retaining messages, propagate decoding/I/O failure, and handle overlong physical lines as fail-fast unless implementing a separately specified bounded discard protocol. Optional extensions do not replace core acceptance.

Perform a mutation exercise on a disposable copy after your initial tests pass:

- Mutation 1: change level filter so valid ERROR records are discarded or INFO records included. LOG-01 must fail.
- Mutation 2: remove explicit closure of the owned generator in the early-stop orchestrator, retaining handle and generator references in the test. LOG-05 must fail before fallback cleanup. A mutation that merely changes unreachable code does not demonstrate test quality.
- Mutation 3: drop keyword arguments in the timer or replace return value with `None`. LOG-07 must fail.

Introduce one defect at a time. Run the unchanged tests; record actual failures; restore and rerun all tests. Do not remove assertions, mock the unit under test, weaken expectations, hide diagnostics, or leave a deliberately leaking version in the final deliverable. Keep temporary resources in a test harness with explicit fallback release. If a mutation survives, improve the test, then rerun baseline, mutation and restored implementation.

### 16.1 AI-assisted coding policy

Complete parser, lazy pipeline, and at least the core ownership tests independently before asking for AI review. AI-generated suggestions are hypotheses. For every accepted change, explain what executes at construction vs consumption, who owns each resource, what exceptions may propagate, and how the test detects a wrong result. Inspect diffs for test deletion, blanket exception catches, hidden materialization, unbounded retention, excessive mocks, unsafe shell commands, untrusted dependencies, unsupported casts and telemetry that exposes content. Reject code you cannot defend. Repeat one failed-case repair and one extension independently without AI. Keep a short provenance record of any assistance; do not include sensitive prompts or private paths.

## 17. Evidence, deliverables and operational documentation

Submit the following from your implementation workspace, not additional curriculum files:

| Deliverable | Required content |
|---|---|
| Source modules | Parser, lazy stages, typed models, resource scopes, reusable decorator, deterministic fixture builder, demo and measurement script. |
| Independent tests | Exact outcomes, first-demand counts, resource state, exception identity, failure cases, metadata and mutations. |
| Positive/negative typing fixtures | Actual configured checker output; negative separate from passing suite. |
| Implementation README | Purpose, workspace layout, environment, commands, input/output grammar, failure policy, ownership, sample expected output, limitations, acceptance IDs. |
| `environment.txt` | Interpreter and patch version, platform, checker version/settings, dependencies, code revision, commands, relevant clock info. |
| `measurements.csv` and summary | Raw core trials, formula checks, medians/ranges, boundaries and limitations. |
| Resource-lifetime ADR | Context, options, selected owner policy, cleanup sequence, failure handling, consequences and alternative design. |
| `acceptance.md` | One row per LOG ID with expected, actual, status, test/measurement evidence and remedial action. |
| `independent-review.md` | No-AI trace, mutation evidence, before/after review, independent extension and design defense. |

Keep an evidence table in `acceptance.md`:

```text
ID | Expected outcome | Actual observation | Evidence path / test name | Status | Remediation
LOG-01 | ... | pending | ... | pending | ...
...
LOG-08 | ... | pending | ... | pending | ...
```

Use `Pass`, `Fail`, `Blocked`, `Pending` accurately. A test not executed is not a pass; an exception caught by a test may be an expected pass if the test verifies the correct behavior. Missing checker installation, failed benchmark, unsafe path or missing closure proof remains a blocker. For a design decision, include alternatives considered and why the selected scope is simpler. The curriculum-level `Projects/README.md` provides project navigation; your own README provides actual run instructions. The module completion gate later consumes this evidence; it does not replace project acceptance.

## 18. Final acceptance and mastery verification

All eight LOG IDs must pass with actual evidence. Do not use a percentage to compensate for a failing ownership, correctness, security or exception contract. The static fixture results, measurement evidence, README, ADR and independent mutation/extension are required for completion. If an approved shared completion-evidence template is available, use it rather than inventing a competing stage-wide format. The checklist above defines the project-specific minimum.

### 18.1 Independent oral or written defense

Answer without AI or execution first; then verify with a small independent example:

1. Draw the direction of demand and data flow for the mixed fixture. How many input records are required to produce its first ERROR?
2. Why can a malformed second line remain unread after an early stop? What changes if a decoder buffers bytes or the input is an eager list?
3. Who owns the file in each of the three modes? Why is closing a generic parser not equivalent to closing the source?
4. Why does breaking a loop not ensure deterministic closure? What does `closing` guarantee under ordinary control flow, and what if close raises?
5. What does `ExitStack` do if opening the second file fails? What is the exact order on successful exit?
6. What does the timing decorator actually measure? How would you measure a different boundary without comparing incomparable durations?
7. Which metadata and signature facts are established by `wraps`? Which require static checking or real runtime calls?
8. How does the unchanged test suite prove that a discarded keyword argument, incorrect level or missing closure is detected?
9. Explain the independent formula for the benchmark. Why is traced peak not RSS? Why can lazy be slower?
10. Which limits are instructional assumptions, and what additional work would production log ingestion require?

Implement your independent extension and explain every relevant code change. If you cannot justify a result, reproduce it with a minimal example and revisit the corresponding M12 lesson. A passing project proves scoped local engineering competency; it is not evidence of advanced distributed streaming or production observability mastery. The next curriculum document is the project README, followed by module support documents. Do not treat documentation authoring as proof that you have implemented the project.
