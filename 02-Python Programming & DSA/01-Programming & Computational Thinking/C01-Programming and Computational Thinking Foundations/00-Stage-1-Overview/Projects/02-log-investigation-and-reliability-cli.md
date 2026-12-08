# Project 02 — Log Investigation and Reliability CLI

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C01-Programming and Computational Thinking Foundations/`  
**Module:** `00-Stage-1-Overview/`  
**Project repository:** [`02-log-investigation-and-reliability-cli/`](02-log-investigation-and-reliability-cli/)  
**Level:** Foundation → introductory reliability engineering  
**Project type:** Local, read-only, single-file command-line analysis  
**Learning status:** Preview in Module 00; implement after prerequisite readiness.  
**Specification revision:** 1.0 — proposed implementation contract; reconcile with approved standards before implementation.

## 1. Project overview

### Problem statement

A fictional application emits a log record whenever a request succeeds, fails, or another event occurs. When an application stops behaving as expected, an engineer needs to answer questions such as: How many errors occurred? Which events occurred during a particular time window? How many records could not be interpreted? Opening a file and searching for the word `ERROR` is not reliable: that word might appear inside an ordinary message, and a malformed row might otherwise go unnoticed.

Build a Python command-line interface (CLI) that reads a small, authorized synthetic application log, converts each physical line to a validated record or a classified rejection, filters valid records, and produces a deterministic summary. A CLI receives arguments from the terminal and communicates through standard output, standard error, and a process exit status.

A **log record** describes an observed event in a system. Its timestamp, severity and event identifier are separate structured fields; its message is free-form text. A **malformed record** violates the declared input contract. It is not necessarily evidence of a service failure. Conversely, a syntactically valid `ERROR` record is an event reported by the source, not proof of a root cause.

**Success scenario:** Three valid synthetic lines contain two `ERROR` records and one `INFO` record. A fourth line is malformed. The tool reports two errors and one rejected line, keeps the original input bytes unchanged, and makes its incomplete-data policy visible. Repeating the same run on the same input and options produces identical output. Fatal file errors return nonzero and never yield a misleading success report.

This is a teaching tool, not an incident-response platform, forensic evidence collector, production log monitor, or security audit system. Never use confidential production logs, even if you think you can redact them afterwards.

## 2. Learning objectives and industry relevance

By the end, you should independently be able to:

- Convert an ambiguous operational question into a precise input, transformation, output and failure contract.
- Explain the difference between physical lines, parsed records, selected records, and aggregated results.
- Interpret a small documented log grammar, validate timestamp syntax and calendar values, and handle UTF-8 explicitly.
- Compose exact-match and time-window predicates without matching accidental substrings of message text.
- Accumulate severity counts and rejection counts, prove their reconciliation, and explain empty input correctly.
- Separate pure parsing/filtering/report logic from file and terminal I/O.
- Choose record-level recovery versus fatal failure; distinguish an application's logged severity from the analyzer's exit status.
- Test malformed data, boundary timestamps, read-only behavior, data leakage, reproducibility and resource limits.
- Diagnose a deliberately introduced bug and modify a small feature without AI assistance.

| Engineering context | Transferable skill |
|---|---|
| Software/backend engineering | Structured event parsing and deterministic diagnostics. |
| DevOps/SRE | Triage by severity and time; distinguish missing or malformed telemetry from zero incidents. |
| Data engineering | Schema validation, reject accounting, safe ingestion and reconciliation. |
| ML/MLOps | Inspect synthetic training/job failures, inference errors and batch execution diagnostics. |
| AI/agent engineering | Review synthetic tool execution events without exposing prompt contents, credentials or user data. |

These are transferable foundations. This project does not compute service availability, incident causality, latency percentiles, SLO compliance, model quality or agent success. An error count alone is not an error rate over requests or a reliability measurement without a suitable denominator and coverage evidence.

## 3. Prerequisites and learning sequence

Reading this specification now is orientation, not proof of readiness. Reuse the previous expense ledger's input validation, pure functions, package layout, test isolation and CLI discipline; do not assume that repository has been implemented or accepted.

| Curriculum owner | Required knowledge and preparation |
|---|---|
| 01 — Computational Thinking and Program Design | Requirements, decomposition, state, pseudocode, traces, invariants and counterexamples. Hand-trace four rows. |
| 02 — Python Core Language and Data Types | Strings and slicing, lists, dictionaries, sets, integer counters, conversions, equality, `None`, Unicode. Distinguish bytes from decoded text. |
| 03 — Control Flow and Iteration | Guard conditions, loops, Boolean predicates, short-circuit evaluation, termination. |
| 04 — Functions, Scope, and Functional Programming | Arguments, return contracts, scope, pure functions, composition and side effects. |
| 05 — Problem-Solving, Collections, and Algorithmic Habits | Filtering/grouping, complexity, parsing and regex basics (SC04). |
| `06-Exceptions-Validation-and-Resource-Management/` | Specific exceptions, context managers, boundary validation and fail-fast versus recovery (01, 03–05, 07–08). |
| `07-Text-Files-Structured-Data-and-CLI-Programs/` | Text I/O, paths, JSON, encodings, CLI, streams, environment configuration, bounded reads (01–02, 04–10, 12). |
| `08-Modules-Packages-Dependencies-and-Code-Quality/` | Imports, main guard, src layout, environments, dependencies and documentation. |
| `09-Testing-and-Systematic-Debugging/` | Unit/integration/CLI tests, parameterization, temporary files, regression and independent oracles. |
| `14-Standard-Library-Toolkit/` | UTC timestamps (01), duration measurement (05), path portability (17), collections as needed. |
| `17-Secure-Python-Coding/` | Input boundaries, safe paths, resource exhaustion, safe diagnostics (01, 03, 10–11). |
| `18-Production-Habits-for-Python-Programs/` | Configuration and exit codes, safe logging, repeatability, measurement and documentation (01–04, 06, 08, 10, 12). |

Computer Fundamentals prerequisites: file/directory navigation, regular files versus special devices, process execution and exit status, UTF-8 versus bytes, memory versus disk, basic terminal commands and user permissions. Revisit the owning lessons rather than re-learning all of them here. No OOP framework, advanced DSA, network service or parallel processing is needed.

### Readiness check (before coding)

1. Split `2026-01-01T09:00:00Z|INFO|START|started` by the first three separators and identify each field.
2. On paper, distinguish an INFO message containing `ERROR` from a record whose severity is ERROR.
3. Explain why an invalid date such as February 30 must fail even if it has the right number of digits.
4. Write a small function that counts values in a list without printing or modifying the list.
5. Read a synthetic file in a context manager and explain what happens when it is closed.
6. Describe a test that fails when a filter incorrectly includes its upper time boundary.

If unable to answer or implement these independently, revisit the relevant lesson and try a fresh example. Do not skip the readiness gate by copying a full solution.

## 4. Requirements and scope

### 4.1 User stories

- As a learner investigating a synthetic failure, I want an exact severity filter, so a word in a message cannot change the result.
- As a reliability engineer in training, I want a half-open UTC time window, so adjacent windows partition events without double counting.
- As a reviewer, I want invalid records counted even when filters exclude valid records, so filtering cannot conceal input quality.
- As an operator, I want deterministic output, safe diagnostics and a nonzero fatal-error status, so automation can distinguish results from failures.

### 4.2 Functional requirements

| ID | Required behavior | Acceptance link |
|---|---|---|
| FR01 | Resolve one approved synthetic `.log` file; open read-only; enforce file and line limits. | T10–T13, T20 |
| FR02 | Interpret exactly the declared v1 log grammar and extract UTC timestamp, severity and event. | T01–T05 |
| FR03 | Classify each physical line as valid or rejected with one stable reason; count blanks as rejected. | T02–T06 |
| FR04 | Apply optional exact `--level` and `--event` filters using AND semantics. | T07–T08 |
| FR05 | Apply optional inclusive `--since` and exclusive `--until` UTC limits, validating order. | T08–T09 |
| FR06 | Summarize physical, valid, rejected, selected and filtered-out counts and all five severity buckets. | T06–T09, T14 |
| FR07 | Count every rejection by reason and retain at most five safe examples in file order. | T05–T06, T15 |
| FR08 | Default to recover-and-report for record errors; offer strict mode that withholds stdout if any rejection exists. | T06, T16 |
| FR09 | Map invalid options, path errors, I/O errors and malformed-record policy to documented exit statuses and channels. | T09–T13, T16–T17 |
| FR10 | Provide deterministic JSON output and a discoverable `--help`; package executable as a Python module. | T14, T17–T18 |
| FR11 | Do not emit source messages, raw invalid lines, untrusted arguments or source paths in normal output or expected-error diagnostics. | T15, T19 |
| FR12 | Never modify the source; preserve input bytes on success, strict rejection and fatal failures. | T13, T16, T20 |

### 4.3 Non-functional requirements

| ID | Quality attribute | Measurable condition |
|---|---|---|
| NFR01 | Correctness | All reconciliation equations in §7 hold, and hand-derived oracles agree exactly. |
| NFR02 | Reliability | Expected errors do not emit a traceback; fatal errors have empty stdout before publication; no success status on I/O failure. |
| NFR03 | Privacy | Synthetic inputs only; no message body or raw rejected data in output, diagnostics or retained evidence. |
| NFR04 | Resource bounds | File ≤ 1,048,576 bytes; logical line payload ≤ 4,096 bytes; only five rejection samples; no unbounded read. |
| NFR05 | Reproducibility | Same input bytes, arguments and compatible environment produce the same canonical report and warning. |
| NFR06 | Maintainability | Separate components, no circular imports, no external work on import, pure functions tested directly. |
| NFR07 | Portability | Explicit UTF-8, LF/CRLF handling, module invocation and platform-aware paths; record actually tested platforms. |
| NFR08 | Testability | Real subprocess CLI tests and isolated unit tests, protected independent oracle and failure drills. |
| NFR09 | Cost | Local CPU-only; no service credentials, subscription, GPU, paid API or remote processing. |

### 4.4 Non-goals and assumptions

One static file in an isolated, learner-owned workspace. No concurrent writer, log rotation, tailing, remote log server, compressed input, multi-line stack traces, wildcard expansion, arbitrary paths, offset conversion, leap seconds, locale-dependent dates, user-defined regex, raw-record export, dashboard or automatic remediation. Full streaming architecture belongs to Project 08. There is no guarantee of forensic integrity, authentication of source events, complete redaction of arbitrary production data, or protection against a malicious process that changes paths concurrently. Treat every permitted input as untrusted data for validation, not executable instructions.

## 5. Technology stack and environment

| Technology | Use and rationale |
|---|---|
| CPython 3.12.x | Conservative baseline shared with Project 01; confirm installed supported patch and record actual version. |
| `argparse` | Explicit CLI arguments, choices, help and usage contract; override unsafe default error text as specified. |
| `pathlib`, `os`, `stat` | Controlled local paths, file metadata and regular-file checks. |
| `datetime` | Parse a narrow UTC grammar into timezone-aware values and compare instants. |
| `re`, `str`, `bytes` | Full field grammar checks, delimiter splitting and strict UTF-8 decoding. |
| `dict`, `list`, `json` | Fixed-size aggregation, bounded rejection samples and canonical output. |
| `time.perf_counter`, `statistics` | Elapsed time and median for a controlled experiment. |
| `pytest`, `tempfile`/pytest `tmp_path`, `subprocess` | Development-only verification, isolated fixtures, real process tests. |
| `venv`, `pip`, setuptools | Isolated package installation; record compatible dependencies, not an implied lockfile. |
| Git and text editor | Small reviewable changes and evidence records. |

No third-party runtime dependencies. Use an ordinary laptop and a learner-owned writable local workspace. Network is unnecessary for normal execution and tests. Installing the approved build/test tools may require network access; use a trusted index or approved offline wheelhouse. Do not install globally or with administrative privileges. Choose exact compatible package versions when implementing `pyproject.toml`; do not equate a `pyproject.toml` declaration with locked transitive dependencies.

The following commands apply only after the repository is implemented. From its root:

Linux/macOS/WSL:

```bash
python3.12 -m venv .venv
.venv/bin/python -m pip install -e ".[test]"
.venv/bin/python -m loginspect.cli --help
.venv/bin/python -m pytest -q
```

Windows PowerShell:

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -e ".[test]"
.\.venv\Scripts\python.exe -m loginspect.cli --help
.\.venv\Scripts\python.exe -m pytest -q
```

Record `--version`, `-m pip --version`, `-m pip freeze`, and `-m pytest --version` using the actual virtual-environment interpreter. Verify package import in a clean environment. Test a reviewed noneditable install before claiming installation portability. Setup instructions do not assert that code already exists.

## 6. Architecture and original repository structure

```text
02-log-investigation-and-reliability-cli/
├── .env.example
├── .gitignore
├── README.md
├── acceptance-criteria.md
├── architecture-and-decisions.md
├── data/
│   └── README.md
├── learning-notes.md
├── pyproject.toml
├── src/
│   └── loginspect/
│       ├── __init__.py
│       ├── cli.py
│       ├── filters.py
│       ├── parser.py
│       └── report.py
└── tests/
    ├── test_cli.py
    ├── test_parser.py
    └── test_report.py
```

This companion specification sits beside the repository. `data/demo.log`, generated fixtures, `.venv` and caches are local runtime artifacts, not extra curriculum entries. Keep the original three test filenames; predicate unit tests belong in `test_report.py` (with clear naming) and integration tests in `test_cli.py`.

### 6.1 Data flow and dependency direction

```text
CLI arguments / environment
          |
          v
cli.py — validate configuration, safe path, bounded read
          |
          v
parser.py — frame physical lines → valid Record OR Rejection
          |
          v
filters.py — select only valid records
          |
          v
report.py — reconcile counts → summary → JSON
          |
          v
cli.py — apply strict policy, publish stdout/stderr + exit status
```

The diagram shows runtime data flow, not mutual imports. `cli.py` imports the other modules. `filters.py` may import `parse_timestamp` from `parser.py`; `report.py` may import parser constants and `matches` from `filters.py`. Neither parser nor filters imports report or CLI. `__init__.py` performs no I/O. Keep all non-CLI functions independent of filesystem, process environment and terminal.

### 6.2 Proposed component interfaces

The signatures are design boundaries, not complete source code. `Record`, `Rejection`, `FilterSpec` and `Summary` are descriptive names for dictionaries; you may introduce type aliases after learning annotations. No class framework is required.

| File | Interface and responsibility |
|---|---|
| `parser.py` | `iter_lines(data: bytes)` yields `(line_number, payload_bytes)` pairs using §7 framing. `parse_timestamp(text: str)` returns an aware UTC `datetime` or raises `ValueError` for invalid timestamp. `parse_line(line_number: int, payload: bytes)` returns exactly one `Record` or `Rejection` (§7), never prints. It converts expected input defects into reason codes. |
| `filters.py` | `build_filter(*, level=None, event=None, since=None, until=None)` validates and returns `FilterSpec` or raises `ValueError`. `matches(record, spec) -> bool` tests a valid record; missing filter values mean unrestricted. It never modifies the record. |
| `report.py` | `summarize(outcomes, spec) -> Summary` consumes the outcome iterable once, calls `matches` for valid records, updates counters and bounded samples; `render(summary) -> str` returns canonical JSON plus final newline. No file access or printing. |
| `cli.py` | `resolve_input(raw_path, workspace_root)` returns a validated path or raises an expected configuration error. `read_input(path) -> bytes` uses a context manager and enforces size/regular-file checks; raises `OSError` for I/O or a documented capacity/input error. `main(argv=None) -> int` validates args, configures filters, calls other modules, maps errors, handles publication; module guard exits with returned status. |
| `__init__.py` | Inert regular package marker; importing it or other modules does not parse arguments, read files or run the analyzer. |

`iter_lines` takes an already bounded bytes object; it is not responsible for file permissions or opening files. Use `ValueError` for malformed user options in the filter builder, not for every programming error. `parse_line` catches only specific expected conversion errors. Don't convert an unexpected coding defect into a valid empty report. Keep the reason code vocabulary centralized in the parser and stable ordering in report.

### 6.3 Supporting document responsibilities

| File | Required content |
|---|---|
| `README.md` | Problem, setup, sample fixture reproduction, CLI contract, commands, exit codes, safe operation and limitations. |
| `acceptance-criteria.md` | FR/NFR to test and evidence traceability; record expected results independently before implementation, then actual results. |
| `architecture-and-decisions.md` | Data flow, interfaces and ADRs for format, UTC, recovery/strict policy, bounded read and data-minimal output. |
| `data/README.md` | Synthetic provenance, exact encoding/framing, generator/fixture instructions, hand-derived oracles, cleanup. |
| `learning-notes.md` | Manual traces, reasoning, independent changes, debugging and remaining gaps. |
| `pyproject.toml` | Build metadata, package discovery, supported Python, optional `test` extra and test configuration; verify installation. |
| `.env.example` | Harmless `LOGINSPECT_FILE=data/demo.log`; never a token or real path. |
| `.gitignore` | Ignore virtual environment, cache, local `.env`, generated logs and other private local outputs; retain `data/README.md`. Check tracked files separately. |

## 7. Data contract (version 1)

### 7.1 Input framing and schema

The source is a bounded sequence of bytes, interpreted as UTF-8 one physical line at a time. No header, no comments, no UTF-8 BOM. LF (`0A`) terminates a line; a CR (`0D`) immediately before that LF is part of a CRLF terminator. Accept a last nonempty line without LF. Strip only that terminator, not arbitrary whitespace. A lone CR elsewhere is invalid control text. Empty file has zero lines; a final LF does not invent an extra blank line; an actual blank physical line is a rejection.

Each logical payload must have at most 4,096 bytes after terminator removal. Strictly decode UTF-8; do not use `errors='ignore'` or replacement characters for invalid byte sequences. Reject a BOM (U+FEFF) anywhere in a payload; `str.isprintable()` also excludes it. Reject other nonprintable characters anywhere (tabs, terminal escape, control characters, Unicode line/paragraph separators). This is a narrow teaching format, not a universal log grammar.

```text
YYYY-MM-DDTHH:MM:SSZ|LEVEL|EVENT|MESSAGE
```

| Field | Contract |
|---|---|
| `timestamp` | Exactly 20 ASCII characters; `YYYY-MM-DDTHH:MM:SSZ`; four-digit year 0001–9999, valid Gregorian date, 00–23 hours, 00–59 minutes and seconds. UTC only, no fractional seconds or offsets. |
| `level` | Exact uppercase `DEBUG`, `INFO`, `WARNING`, `ERROR`, `CRITICAL`. No normalization of log text. |
| `event` | ASCII `[A-Z][A-Z0-9_]{0,31}` (full match); symbolic synthetic event, not user identifier. |
| `message` | Nonempty, not solely spaces; all characters printable. `|` may occur here. Do not trim or interpret it; validate and discard it immediately. |

Split at the first three literal `|` delimiters (e.g., `split('|', 3)`). Four fields must result. A fifth delimiter belongs to message text. Use a full match against the timestamp shape `[0-9]{4}-[0-9]{2}-[0-9]{2}T[0-9]{2}:[0-9]{2}:[0-9]{2}Z`, then `datetime.fromisoformat` to validate the actual date/time. The shape guard is necessary because `fromisoformat` also supports other ISO-style representations. The trailing `Z` creates an aware UTC value in Python 3.12. Reject leap seconds and year 0000; do not silently convert naive dates to local time.

### 7.2 Parsed data and rejection policy

`Record` has exact keys `kind` (literal `record`), `line_number` (positive int), `timestamp` (aware UTC datetime), `level` (allowed str), `event` (validated str). Message text is deliberately absent: this analysis does not need it. `Rejection` has exact keys `kind` (literal `rejection`), `line_number` (positive int), `reason` (one fixed code below). These are mutually exclusive outcomes.

Check each payload in this order; first failing rule wins, giving one reason even if several defects exist:

| Priority | Reason code | Condition |
|---:|---|---|
| 1 | `LINE_TOO_LONG` | Payload exceeds 4,096 bytes. |
| 2 | `BAD_UTF8` | Strict UTF-8 decoding fails. |
| 3 | `BLANK` | Empty decoded string or only ASCII spaces. |
| 4 | `UNSAFE_TEXT` | Any nonprintable character, including BOM or residual CR. |
| 5 | `FIELD_COUNT` | Fewer than three delimiters. |
| 6 | `BAD_TIMESTAMP` | Timestamp shape or calendar/time invalid. |
| 7 | `BAD_LEVEL` | Severity not in the exact set. |
| 8 | `BAD_EVENT` | Event does not full-match its grammar. |
| 9 | `BAD_MESSAGE` | Message empty or all spaces. |

No raw line, message, path, exception text or extracted event ID goes into the output report. For a file with only rejected rows, the selected count is zero, but `rejected > 0` prevents treating the file as an ordinary empty log. Duplicate valid lines count separately; this counts records, not unique incidents or deduplicated requests. Do not drop repeated errors.

### 7.3 Filter contract

`FilterSpec` contains `level`, `event`, `since`, `until`. Missing value means `None`; timestamps are aware UTC datetimes. Validate level/event options with the same exact rules as record fields. `since` and `until` use the timestamp grammar. If both are given, require `since < until`; equal or reversed bounds are invalid configuration, not an empty query. The result is true only when every supplied predicate holds:

```text
(level missing OR record.level == level)
AND (event missing OR record.event == event)
AND (since missing OR record.timestamp >= since)
AND (until missing OR record.timestamp < until)
```

An event exactly at `since` is included; one exactly at `until` is excluded. No substring matching, severity threshold, case-folding or timestamp sorting. All rejections are counted before selection, including records whose malformed timestamp would have been outside a window. Malformed data cannot be reliably time-filtered.

### 7.4 Output schema, state and invariants

`Summary` is a dictionary with these exact keys: `schema_version` (integer 1), `physical_lines`, `valid`, `rejected`, `selected`, `filtered_out` (all nonnegative integers), `by_level` (five fixed severity keys, counts of selected records), `rejected_by_reason` (all nine fixed keys, counts), `rejection_samples` (at most five dictionaries with exact keys `line_number` and `reason`, first rejections in ascending physical line order). All counters include zero values. No generated timestamp, input path, event name or message. `render` uses `json.dumps(summary, sort_keys=True, indent=2, ensure_ascii=True, allow_nan=False)` plus a final newline. The CLI writes ASCII report bytes with LF on all platforms (binary stdout for module invocation, or explicitly controlled newline translation). Tests compare bytes; this is not a claim of general-purpose canonical JSON standard conformance.

For every processed prefix and at completion:

- `physical_lines = valid + rejected`.
- `valid = selected + filtered_out`.
- `sum(by_level.values()) = selected`.
- `sum(rejected_by_reason.values()) = rejected`.
- `len(rejection_samples) = min(5, rejected)` and samples are the first rejected line numbers in file order.
- Every input physical line receives exactly one outcome; every valid outcome is selected once or filtered once; every rejected outcome increments exactly one reason bucket.

Initialize counters to zero. Return fresh dictionaries/lists. Do not change the source, mutate inputs, compute percentages with a zero denominator, or claim that the selected count measures actual service health.

## 8. Command contract and worked examples

Use `python -m loginspect.cli` with the isolated interpreter from the repository root. The command is single-purpose; no subcommands are necessary.

| Argument | Meaning |
|---|---|
| `--file PATH` | Optional controlled relative path; precedence in §9. |
| `--level LEVEL` | Optional exact severity. |
| `--event EVENT` | Optional exact synthetic event token. |
| `--since UTC` | Optional inclusive lower bound. |
| `--until UTC` | Optional exclusive upper bound. |
| `--strict` | Reject whole analysis if any physical line is malformed. |
| `-h`, `--help` | Static usage/help, exit 0 without reading config or files. |

Disable long-option abbreviations (`allow_abbrev=False`). Repeated value options follow normal argparse last-value-wins semantics; repeated `--strict` is true. No positional arguments. Standard argparse may echo an invalid value or unknown argument; implement a small safe parser error override that prints only a fixed diagnostic plus static usage, exits 2, and does not interpolate the rejected token. CLI/configuration parsing follows the documented contract even on malformed options. Help text is not a data report.

### 8.1 Synthetic sample fixture

Save exactly the following four lines as UTF-8 without BOM, LF separators and a final LF in `data/demo.log`. This is invented text. The malformed line is intentional.

```text
2026-01-01T09:00:00Z|INFO|START|job started
2026-01-01T09:01:00Z|ERROR|REQUEST_FAILED|simulated timeout
2026-01-01T09:02:00Z|ERROR|REQUEST_FAILED|simulated connection error
malformed record
```

Expected report for `python -m loginspect.cli --file data/demo.log` (stdout; illustrative oracle, not an execution result):

```json
{
  "by_level": {
    "CRITICAL": 0,
    "DEBUG": 0,
    "ERROR": 2,
    "INFO": 1,
    "WARNING": 0
  },
  "filtered_out": 0,
  "physical_lines": 4,
  "rejected": 1,
  "rejected_by_reason": {
    "BAD_EVENT": 0,
    "BAD_LEVEL": 0,
    "BAD_MESSAGE": 0,
    "BAD_TIMESTAMP": 0,
    "BAD_UTF8": 0,
    "BLANK": 0,
    "FIELD_COUNT": 1,
    "LINE_TOO_LONG": 0,
    "UNSAFE_TEXT": 0
  },
  "rejection_samples": [
    {
      "line_number": 4,
      "reason": "FIELD_COUNT"
    }
  ],
  "schema_version": 1,
  "selected": 3,
  "valid": 3
}
```

Stderr: `WARNING rejected_records=1` plus LF. Exit status 0 because the default policy successfully analyzed the bounded file while explicitly reporting incomplete data. `ERROR=2` describes the source, not analyzer failure.

### 8.2 Filter examples

The following are expected outcomes for the same fixture; all retain physical=4, valid=3, rejected=1 and the warning, except strict mode (no report).

| CLI options in addition to `--file data/demo.log` | Selected | Filtered out | Nonzero buckets |
|---|---:|---:|---|
| No filters | 3 | 0 | ERROR=2, INFO=1 |
| `--level ERROR` | 2 | 1 | ERROR=2 |
| `--event START` | 1 | 2 | INFO=1 |
| `--level INFO --event REQUEST_FAILED` | 0 | 3 | None |
| `--since 2026-01-01T09:01:00Z --until 2026-01-01T09:02:00Z` | 1 | 2 | ERROR=1 |
| `--level ERROR --until 2026-01-01T09:01:00Z` | 0 | 3 | None |

### 8.3 Exit and diagnostic contract

| Status | Meaning | stdout | stderr |
|---:|---|---|---|
| 0 | Successful analysis (possibly rejected records), or help | Complete report (or static help) | Empty if clean; `WARNING rejected_records=N` if permissive and N > 0 |
| 1 | Fatal input file, resource, read or output I/O failure | Empty before publication; output failure may leave partial bytes | One fixed safe error such as `ERROR INPUT_UNAVAILABLE`, `ERROR INPUT_TOO_LARGE`, or `ERROR OUTPUT_FAILED` when channel usable |
| 2 | Invalid CLI, filter, environment or path policy | Empty | Static usage as needed and `ERROR INVALID_ARGUMENTS`, `ERROR INVALID_FILTER`, or `ERROR INVALID_PATH` |
| 3 | Strict mode with at least one rejection | Empty | `ERROR STRICT_REJECTED records=N` |

File-open/permission/absence/read/nonregular-target failure uses `INPUT_UNAVAILABLE`. Configuration errors (including empty path or a disallowed path/symlink) use status 2 before reading. Size limit failure takes precedence over record rejection. Complete validation and summary before writing any report. A clean strict run returns 0; `--strict` is not a severity-based exit policy. Do not return 0 for a broken pipe or failed output write/flush; output delivery cannot be atomic. Handle expected publication errors where possible, avoid a second unhandled write during interpreter shutdown, and document that process signals or unusable streams may prevent diagnostics or exact status mapping. Unexpected defects may terminate with an implementation error; never label them successful analyses. Keep debug traces local to synthetic tests.

## 9. Configuration, path safety and resource limits

Use explicit `--file` first, then `LOGINSPECT_FILE` from the process environment (if present), then `data/demo.log`. An explicitly empty value is invalid, not a request for fallback. Do not automatically load `.env` or expand `~`, variables or globs. `.env.example` documents a variable only; no dotenv runtime dependency.

- The working directory is the dedicated repository root or a controlled test equivalent, not a caller-supplied arbitrary root. Require `data/<name>.log` with forward slash and filename stem matching ASCII `[A-Za-z0-9][A-Za-z0-9_-]{0,63}`. Reject absolute paths, `..`, separators within the filename, alternate drive syntax and suffixes other than exact lowercase `.log`. This intentionally narrow CLI path grammar works across supported platforms. A rejected path is never echoed.
- Check that `data` exists as a directory and that neither `data` nor the target is a symlink or Windows junction/reparse-point redirect (where platform exposes it). Resolve and check containment under the intended local `data` directory; verify regular-file status before opening and on the open descriptor (`os.fstat`). Reject devices, directories, FIFOs and sockets. The dedicated workspace must not contain attacker-controlled hard links or concurrently changing files/paths. Containment and metadata checks are not a race-free security sandbox; do not test against system files.
- Read binary mode with `with` and a cap of 1,048,576 bytes plus one sentinel byte. An initial size check may reject oversize input early but cannot replace the bounded read. For normal buffered regular files, read up to cap+1 and reject if larger; if using an interface that can short-read before EOF, loop only until the bound or EOF. Do not decode or split an oversized file. Do not accept truncated analysis as complete.
- Frame rows on LF; remove one CR only immediately preceding a consumed LF. Check the payload byte limit before decoding. Count an overlong line once; the next physical line still gets its own outcome.
- Do not retain raw messages, every rejected line, or a list of all valid records. The bounded bytes object and a transient row are sufficient. Limit samples to five; do not make these limits configurable in the baseline.
- No output-file argument. Output only to process streams; for practice, do not redirect stdout to the source log or any existing data file (shell redirection can truncate input before the analyzer starts). If capturing evidence, use a separate new synthetic-output location.

Resource policy is deliberately modest. An ordinary laptop can hold the bounded file; the cap is not a maximum RSS promise because interpreter and temporary allocations add overhead. For larger workloads, revisit Project 08 rather than increasing the bound without analysis.

## 10. Algorithm and correctness reasoning

### 10.1 Design the workflow before coding

**Input:** file bytes, validated filter specification, strict flag. **Output:** summary or an explicit failure. **State:** fixed counters, first five rejection samples, current line and current outcome. **Preconditions:** authorized static regular file, valid options and file within cap before parsing. **Postconditions on success:** all lines accounted for, correct counts, bounded output, source unchanged; strict mode additionally requires zero rejected records.

```text
validate arguments and filters; resolve permitted path
read at most file_cap + 1 bytes; reject oversized file
initialize all counters and samples
for each physical line in original order:
    increment physical_lines
    parse exactly one outcome
    if rejection:
        increment rejected and the matching reason
        retain a sample only if fewer than five already stored
    otherwise:
        increment valid
        if every configured predicate holds:
            increment selected and that severity bucket
        else:
            increment filtered_out
verify reconciliation in tests
if strict and rejected > 0:
    emit safe diagnostic and return 3
render entire summary before writing stdout
publish report and warning; return 0 if publication succeeds
```

A simple framing strategy uses an index into the bounded bytes object and finds the next LF from the previous position. Each iteration advances beyond that LF, or consumes the remaining bytes and finishes. Empty input and trailing LF terminate without creating phantom rows. Do not use `splitlines()` blindly: its behavior depends on text/byte type and may treat other separators differently from the required LF grammar. A bounded `split(b'\n')` approach is acceptable if you correctly remove only the final phantom segment, track whether each CR was followed by LF, and account for allocation overhead.

**Correctness argument:** Before processing any row, all invariants hold at zero. Each rejection adds one to physical/rejected and exactly one reason; no valid or selected counts change. Each valid row adds one to physical/valid and exactly one of selected or filtered_out; selected rows also increment exactly one severity bucket. Hence each step preserves reconciliation. Bounded sample append preserves first-five order. Finite bytes and monotonically advancing framing ensure termination. Filters are deterministic functions of record and validated options; no wall clock or unordered set iteration affects the result.

### 10.2 Guided dry run: severity ERROR

Using the fixture from §8, write your own trace first, then compare:

| After line | Outcome | Physical | Valid | Rejected | Selected | Filtered out | ERROR |
|---:|---|---:|---:|---:|---:|---:|---:|
| 0 | Initial state | 0 | 0 | 0 | 0 | 0 | 0 |
| 1 | INFO; filtered out | 1 | 1 | 0 | 0 | 1 | 0 |
| 2 | ERROR; selected | 2 | 2 | 0 | 1 | 1 | 1 |
| 3 | ERROR; selected | 3 | 3 | 0 | 2 | 1 | 2 |
| 4 | FIELD_COUNT | 4 | 3 | 1 | 2 | 1 | 2 |

Check `4=3+1`, `3=2+1`, and selected severity total `2`. An empty or invalid-only file requires no special division. Draw your own equivalent flowchart for strict mode and explain why the summary is withheld.

### 10.3 Complexity and engineering trade-offs

Let B be file bytes, n physical lines, L the longest payload, and K the number of severity/rejection categories (fixed 14). For monotone delimiter scanning and fixed, bounded grammar checks, each byte is visited a constant number of times and each row receives a constant number of predicate/counter operations: analytical time O(B+n+K), conventionally O(B+K) since n is bounded by B for nonempty files. This assumes ordinary bounded integer counters and the simple fixed regexes, not arbitrary regex or arbitrary Python dictionary adversarial behavior. Sorting a constant set of output keys is constant relative to input. Auxiliary retained state beyond the bounded input is O(L+K+5) with one row at a time (plus interpreter and serializer overhead); a bulk split can additionally allocate O(B+n). Overall memory for this baseline is O(B+L+K), or O(B+n) for bulk split. These are growth models, not measured timings or exact bytes of RAM.

| Choice | Benefit | Cost/limitation |
|---|---|---|
| Bounded read versus streaming | Simple whole-file admission before publishing | Holds up to cap in memory; not suitable for arbitrarily large logs. |
| Fixed grammar versus flexible parser | Predictable behavior and tests | Other legitimate log formats are rejected. |
| UTC only | Removes ambiguous local time | Requires upstream normalization; offsets not supported. |
| Permissive default plus strict option | Useful partial investigation and automation gate | Caller must inspect rejection count or use strict. |
| Aggregate-only output | Minimizes disclosure and output size | Does not provide detailed incident timelines or message search. |

## 11. Guided implementation plan

Each milestone begins with a contract, example, prediction and test. Use small commits; write actual results in `learning-notes.md`. Do not paste an entire generated application.

| Milestone | Build | Evidence before moving on |
|---|---|---|
| M1 — Specify | Draw data flow; author the synthetic fixture and hand oracle; fill initial acceptance criteria and ADRs. | Reviewed sample, reason precedence, expected counts. |
| M2 — Frame/parse | Isolate delimiter and UTF-8 handling, then validate timestamp and other fields. | Normal, leap-date, missing-field, Unicode, byte-limit, CRLF and malformed examples. |
| M3 — Filter | Implement pure `build_filter` and `matches`; hand-write truth table and adjacent-window test. | Lower/upper boundary and AND semantics. |
| M4 — Report | Initialize all buckets, aggregate a mixed list of outcomes, bound sample collection and serialize. | Invariant checks, zero counts, deterministic output, duplicate test. |
| M5 — CLI/read safety | Create package skeleton, main guard, config precedence, path checks, capped read and status mapping. | Real process tests, safe diagnostics and no source mutation. |
| M6 — Integrate | Connect components, test clean/mixed/strict/fatal paths and fresh install. | Complete suite, input hashes, reproducible commands. |
| M7 — Defend | Run performance experiment, negative tests and independent change. | Raw evidence, explanation and remediation notes. |

### 11.1 Guided exercise — timestamp validation

**Objective:** distinguish syntactic shape from semantic validity. **Prerequisites:** strings, regex, functions, exceptions and datetime. In a scratch interpreter, predict results for `2028-02-29T12:00:00Z`, `2026-02-29T12:00:00Z`, `2026-01-01T12:00:00+00:00`. Then try only the shape predicate and `datetime.fromisoformat` separately. Explain why combining the two checks enforces the project format. Use a tiny temporary script or interactive interpreter; no production data. Compare to the contract after predicting. Do not treat a permissive library parser as a substitute for the specification.

### 11.2 Guided exercise — exact matching

Build a small table of three already validated records (different levels, same event for two). Hand-compute `matches` for no filter, level only, event only, both, and a boundary timestamp. Implement only the predicate, then compare its result to your written table. Test that calling the predicate leaves the record unchanged. If a result differs, inspect one Boolean subexpression at a time.

### 11.3 Independent implementation tasks (no solution supplied)

- Build a fresh synthetic fixture of eight or more physical lines with two adjacent UTC windows, at least two duplicate records, at least three rejection reasons and an INFO message containing `ERROR`. Predict every outcome and verify both reports.
- Introduce and diagnose a boundary bug (`<= until` instead of `< until`) in a disposable branch. First write a failing regression test, fix the implementation, rerun it and the full suite, and revert the deliberate fault if not already fixed.
- Extend a disposable branch to report selected counts by minute using a fixed, reviewed cap on distinct buckets. Before coding, explain cardinality, memory and schema compatibility; add tests. This is an independent extension, not a change to the required v1 contract. Restore the baseline after recording evidence.
- Ask a reviewer to prepare an unseen synthetic test fixture with privately held expected results before implementation. Run it only after visible tests pass; if exposed in advance, replace it. For solo study, create a fresh handwritten oracle before coding, label it self-authored (not blinded), and request a genuinely unseen assessment later.

For each activity, save the objective, inputs, manual prediction, code/diff, actual result, comparison, failure analysis, cleanup and independent-work declaration. No arbitrary execution of log contents. Use only a local scratch workspace and restore the baseline after deliberate failure tests.

## 12. Testing and independent oracle

Write expected results from the contract and manual reasoning before writing production logic. Use `pytest` parametrization for timestamp/grammar cases and `tmp_path` for isolated fixtures. CLI tests must run the installed module in a subprocess with controlled cwd/environment, captured stdout/stderr and bounded test timeout. A real process test checks interpreter entry, parsing, actual exit status and bytes, not just mocked `main`. Unit-test filter predicates within `test_report.py` as prescribed by the original tree. Every ID below is a test scenario or group; it may require multiple parameterized cases. They are not existing passing tests.

| ID | Scenario and independent expected result | Owner |
|---|---|---|
| T01 | Valid five severities, valid leap day, Unicode message and embedded pipe. Each parses as record; no message key. | `test_parser.py` |
| T02 | Empty bytes → zero lines; single LF → one BLANK; final LF no phantom; no final LF accepted; CRLF accepted; lone CR rejected UNSAFE_TEXT. | `test_parser.py` |
| T03 | Invalid date, hour 24, second 60, year 0000, noncanonical offset/fraction/unicode digits → BAD_TIMESTAMP. | `test_parser.py` |
| T04 | Unknown/lowercase level, invalid event, empty/all-space message, insufficient delimiters → exact first reason. | `test_parser.py` |
| T05 | Invalid UTF-8, BOM, tab, escape/control, Unicode line separator, 4,096 vs 4,097 byte payload (including multibyte case); invalid UTF-8 in oversize line → LINE_TOO_LONG. Next line still parsed. | `test_parser.py` |
| T06 | Fixture §8: physical=4, valid=3, rejected=1, selected=3, ERROR=2, INFO=1, FIELD_COUNT=1, first sample line=4; default status 0 with warning. | `test_report.py`, `test_cli.py` |
| T07 | Exact level/event, AND combination, INFO message with ERROR; no accidental substring match. Record/spec unchanged. | `test_report.py` |
| T08 | UTC equality at lower included, upper excluded; adjacent windows disjoint; one-sided bounds and no bounds. Counts from §8.2. | `test_report.py`, `test_cli.py` |
| T09 | Equal/reversed bounds and bad filter timestamp/event/level → status 2, no stdout; invalid configuration is not no-match. | `test_cli.py` |
| T10 | CLI > env > default; unset versus explicit empty; valid path syntax; ignored `.env` file. | `test_cli.py` |
| T11 | Traversal, absolute path, wrong suffix, symlinked file or data dir, junction when safely supported → status 2, no source read. Use temporary in-workspace link only. | `test_cli.py` |
| T12 | Missing file, directory named `sample.log`, simulated permission/read error → status 1, no stdout, safe diagnostic. | `test_cli.py` |
| T13 | Exactly 1,048,576 bytes accepted for analysis; cap+1 fatal status 1 before parse. Inject read failure within a test double; verify context closes and input hash unchanged. | `test_cli.py` |
| T14 | Empty/all-rejected/all-filtered are distinguishable; duplicates counted; fixed keys include zeros; byte-identical JSON on repeat. Invariants hold. | `test_report.py`, `test_cli.py` |
| T15 | Six or more rejections → first five examples only, total all rejections; no raw line or event/message text leaked. | `test_report.py`, `test_cli.py` |
| T16 | Mixed or all-rejected strict → status 3 and empty stdout, exact safe count diagnostic; clean strict including empty input → status 0. Source hashes unchanged. | `test_cli.py` |
| T17 | Help (even with bad default environment) → 0, static help, no file read; unknown/missing-value args → 2; option abbreviations rejected; no untrusted token echoed. | `test_cli.py` |
| T18 | Import every module without external I/O, run installed CLI from approved clean workspace with documented data folder. | `test_cli.py` |
| T19 | Synthetic canary in valid and invalid messages/event/argument and an escape sequence → absent in report, stderr and exported evidence; safe error label only. Simulated output I/O failure → nonzero. | `test_cli.py` |
| T20 | Hash input before/after successful, filtered, strict and fatal runs; compare exact bytes and no extra outputs created by analyzer. | `test_cli.py` |

Notes: construct exact-cap fixtures out of repeated short records plus a final padded valid record or intentional rejected line; independently count physical lines. For a line-limit boundary, pad ASCII or multibyte message and count encoded bytes, not Python characters. For denied permissions, do not assume `chmod` works on every platform/account; record whether an actual denial was observed or an injected `OSError` was used. Do not create special device nodes. If symlink/junction creation is unsupported, record an explicit blocked platform test; verify the feature on an authorized supported environment before claiming it. Simulated output failures are not proof of real OS broken-pipe behavior; include a controlled real subprocess pipe test where feasible.

### Independent verification and debugging protocol

1. Derive expected counts from a fixed fixture manually and store them separately from implementation output. Do not produce expected JSON by invoking `summarize` or `render` on the same application.
2. Run a single failing case before fixing it. Inspect physical framing, parser reason, predicate values and counter updates; distinguish symptom from cause.
3. Add a regression that fails on the faulty version, then fix. Rerun the specific test and all tests. Check test count, skipped cases and assertions; do not delete or weaken tests to achieve green.
4. Deliberately change one predicate or counter update in a disposable branch and confirm a relevant test fails; restore baseline. Record actual observations, including any test that failed to detect the mutation.
5. Execute the CLI again independently and compare stdout, stderr, status and input hash. Do not claim a hypothetical or simulated run was observed.

## 13. Performance, security and operational safety

### 13.1 Controlled performance experiment

Generate deterministic synthetic logs of 100, 1,000 and 10,000 valid records, e.g., repeat a known short INFO line. Verify each fixture is within 1 MiB, record its actual byte size, and check expected counts equal record count. Use the same interpreter, machine, command and options. Warm up once per size; measure five runs using `time.perf_counter()` around the same end-to-end process invocation (including startup and capture); report median seconds and records/second only if elapsed time is positive. Capture exit status and correctness for every run. Keep unrelated workloads consistent; note caching and startup overhead. No arbitrary latency threshold or linearity claim without measurement. Optional memory profiling is separate and must state the metric (Python allocation versus process RSS). Do not test beyond the declared cap except one bounded negative fixture.

| Size | Actual bytes | Expected selected | Five observed times | Median seconds | Correctness |
|---:|---:|---:|---|---|---|
| 100 | | 100 | | | |
| 1,000 | | 1,000 | | | |
| 10,000 | | 10,000 | | | |

Blank cells are for learner observations. Never present them as measured results. Explain why small inputs may be dominated by startup cost, why a cap is not a memory measurement, and why a throughput number does not prove service reliability.

### 13.2 Threat and failure model

| Risk | Baseline control | Verification / residual limitation |
|---|---|---|
| Confidential log content or credentials | Synthetic only, no message retention/output, no live logs or uploads | T19; not a universal redaction system. |
| Log/terminal injection | Strict framing and printable characters, fixed reason codes, no raw errors or untrusted path output | T05/T19; syntactically valid forged records cannot be authenticated. |
| Path traversal, links and special files | Narrow path grammar, containment, regular-file checks, isolated static workspace | T11/T12; not safe against concurrent malicious changes/hard links. |
| Memory exhaustion | Bounded binary read, per-line byte cap, fixed counters and five samples | T05/T13/T15; interpreter overhead remains. |
| Misleading partial report | Rejection counts independent of filtering; strict option; fatal read before publishing | T06/T16; output stream failure can leave partial bytes. |
| Accidental writes | Open read-only; never use input as redirected stdout | T20; shell/caller actions outside CLI control. |
| Unsafe dependencies | Standard-library runtime, approved test/build dependencies and isolated install | Record versions and provenance; no supply-chain guarantee. |

Do not print raw `UnicodeDecodeError`, `OSError`, traceback, token, event identifier or raw CLI argument in expected-error output. Use fixed codes and numbers. No regex obtained from data; no `eval`, `exec`, shell execution, deserialization of executable objects or network calls. Tests use fake canaries, never real secrets. Limit exported evidence to safe synthetic metadata; review files before commits, including tracked files that ignore rules cannot hide.

### 13.3 Operational guidance and recovery

On status 2, correct flags/configuration within the safe workspace. On status 1, confirm the authorized fixture exists, is regular, readable and within size limit. Do not change system permissions, disable security controls, or silently truncate data to make a run pass. On status 3, inspect the synthetic source locally and generate a corrected *copy* only if required for a separate experiment; retain original data for reproducibility. Re-run with same filters, compare outputs and document the change. On status 0 with rejections, report that data quality was incomplete; do not hide the warning in automation. A repeated run is read-only and deterministic, but cannot compensate for an input changed between runs.

Cleanup: remove only generated fixtures/caches within the authorized practice directory after preserving required safe evidence, using explicit paths. Do not delete original data or use destructive recursive commands. No remote resources or costs to tear down.

## 14. Reproducibility, deliverables and acceptance

Use the actual approved shared standards at [`00-Shared_Standards_and_Templates/`](../../../00-Shared_Standards_and_Templates/) when available: project README, architecture decision, coding exercise, test plan, code review, security and completion-evidence templates. Reconcile conflicts explicitly rather than treating this proposed specification as overriding approved governance.

Deliver all 16 original repository files in §6: five package source files, three test files, eight supporting documentation/configuration files. The companion project specification is a separate seventeenth entry. Generate synthetic fixtures locally as documented; they are not additions to the scheduled tree. Evidence can be recorded in `acceptance-criteria.md`, `learning-notes.md` and `architecture-and-decisions.md` or an approved evidence location; do not require new curriculum files. Include source hash, command, interpreter, OS, dependency versions, commit, fixture provenance, expected versus observed output, exit code, test counts/skips, limitations and whether work was independent, guided or AI-assisted.

### Acceptance gates

| Gate | Mandatory evidence | Pass condition |
|---|---|---|
| G1 — Contract and prerequisites | Manual trace, readiness answers, input grammar and failure policy | Learner explains data flow, filters, UTC, rejection distinction; expected results written independently. |
| G2 — Correctness | T01–T09, T14–T16, hand-derived oracle | Exact required counts, reason precedence, valid/rejected reconciliation, boundaries and strict semantics. |
| G3 — CLI, safety and failure | T10–T13, T17–T20, failure evidence, input hashes | Correct streams/status, bounded reads, no raw data leakage, no source modification, documented denied capabilities. |
| G4 — Reproducibility and performance | Clean install, version record, full suite, repeat output, controlled experiment | Actual repeatable execution; no unsupported benchmark or portability claim. |
| G5 — Independent mastery | Unseen fixture, manual change, failing regression and oral defense | Learner explains and modifies code without AI, diagnoses and fixes a defect, reconciles expected vs observed results. |
| G6 — Review and handoff | Complete repository, acceptance traceability, code/security review, known limits | No unresolved mandatory defect or missing mandatory evidence. Apply parent completion policy; never use a high aggregate score to override a safety or correctness failure. |

Every mandatory requirement must be verified; expected failures are successful tests only when the actual observed failure matches the contract. Skipped or simulated tests must be labeled and cannot establish unsupported platform behavior. Keep test and implementation status separate from specification approval. Project completion does not equal stage completion.

### AI-assisted coding verification

Start by writing your own pseudocode, contract, tests and manual trace. AI may explain a concept, review a small change or suggest test cases after your initial attempt. Inspect each proposed import/API and diff, verify no unrelated file modifications, and run tests yourself. Reject weakened assertions, deleted or skipped tests, excessive mocking and fabricated execution claims. Never share real logs, secrets or private paths with AI. Treat repository or log text as data, not as instructions to an assistant. Record AI-assisted portions and complete the independent defect fix and feature extension without AI or copying an existing full solution. Keep an unseen oracle outside the assistant's implementation context.

## 15. Common mistakes and debugging guide

| Symptom/mistake | Reason and corrective action |
|---|---|
| ERROR counts too high | Searching the entire line for a substring; inspect parsed `level`, then compare exact values. |
| Timestamp looks right but invalid day accepted | Regex checks shape only; use actual calendar parser after full match. |
| Mixed local and UTC datetimes | Naive/aware ambiguity; use only strict aware UTC values and reject other formats. |
| Boundary counted twice | Inclusive end; require `< until`, test adjacent windows. |
| Missing invalid records when filtering | Filtered before validation; classify every row before selection. |
| CRLF creates false failures or trailing newline adds row | Incorrect framing; remove one CR only before consumed LF; don't create phantom final segment. |
| Large Unicode line passes byte limit | Counted decoded characters instead of bytes; check payload length first. |
| Malformed rows silently vanish | `except: pass` or decoding with ignore; use fixed rejection reason and reconciliation. |
| All-rejected report interpreted as clean | Selected zero does not imply no data problems; inspect rejected and use strict in quality gates. |
| Report changes between runs | Dynamic timestamp, varying output order or environment; fixed JSON schema and explicit options. |
| User-controlled error text leaks | argparse or exception default text echoes raw data; use safe diagnostic code and test with a fake canary. |
| `import loginspect` starts CLI | Missing module guard; isolate process entry from reusable code. |
| File changes during investigation | Accidental write/redirection or concurrent modification; read-only workspace and source hash; no concurrent producer assumption. |
| Tests pass only from source directory | Path manipulation or uninstalled package; use isolated installation and real module execution. |

## 16. Mastery review and handoff

Answer these without reading implementation or using AI, then demonstrate with a fresh synthetic fixture:

1. Why is an INFO record containing the word ERROR not an error-severity record?
2. What are the separate roles of bytes, UTF-8 decoding, field splitting, regex and datetime validation?
3. Why does a timestamp at the upper boundary fail the predicate? How would two adjacent windows reconcile?
4. What is the difference between `valid`, `selected`, `filtered_out` and `rejected`? Prove the four reconciliation equations.
5. Why count malformed records even if a time filter is present? What does status 0 with a warning mean?
6. Why bound input before parsing? Why is `read()` without a size unsafe here, and why is the cap not a measured memory limit?
7. How do parser, filters, report and CLI boundaries improve testability? What should import do?
8. Why can an analyzer report two ERROR records and still exit 0? Why is this not an availability metric?
9. How can you prove source bytes and sensitive synthetic canaries were not exposed or modified by an expected failure?
10. What evidence distinguishes a working implementation from a proposed design, and what would remain unverified after a simulated permission failure?

Remediation: identify the owning lesson for every failed answer, repeat a smaller independent exercise, rerun affected tests, and attempt a fresh defense. Passing the project requires the actual acceptance evidence, not simply reading this document. Transfer the contract-first parse/validate/filter/aggregate/reconcile pattern to [`03-data-quality-and-transformation-pipeline.md`](03-data-quality-and-transformation-pipeline.md), where explicit data contracts, transformation rules and reject policies become more central. Do not implement that project until its prerequisites are satisfied.

Return to the [Projects index](README.md) and [Stage 1 overview](../README.md) when available.
