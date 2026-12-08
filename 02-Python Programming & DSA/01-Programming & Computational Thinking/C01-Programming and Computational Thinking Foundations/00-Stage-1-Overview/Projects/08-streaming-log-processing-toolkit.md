# Project 08 — Streaming Log Processing Toolkit

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C01-Programming and Computational Thinking Foundations/`  
**Module:** `00-Stage-1-Overview/`  
**Repository:** [`08-streaming-log-processing-toolkit/`](08-streaming-log-processing-toolkit/)  
**Level:** Integrated Python engineering — lazy pipelines, resource lifecycle and performance verification  
**Project type:** Local CLI and controlled memory/throughput experiment  
**Learning status:** Preview now; implement independently after prerequisite admission.  
**Specification revision:** 1.0 — proposed contract, subject to governance reconciliation.

## 1. Project overview

### Problem statement

A reliability engineer needs counts of log messages by severity and component. Reading an entire file into a list makes it easy to inspect individual records, but the program can retain a copy of every row even when its only output is a handful of counters. Processing one record at a time avoids that particular accumulation. It does not, by itself, make the program memory-bounded: a single enormous line, an unbounded set of unique components, retained exception objects, a list of rejected messages or an oversized output can still cause growth.

Build a local toolkit that reads a finite synthetic log file incrementally, validates each physical record, aggregates valid records, reconciles malformed records, and reports deterministic summaries. Build an intentionally eager whole-file baseline using the same parsing and aggregation contract. Compare the two on identical input and document independently measured elapsed time and peak traced Python allocations. Demonstrate a memory-regression test that would detect accidental row retention.

A **stream** is a sequence of data consumed progressively; here it is a finite file, not a live message broker. An **iterator** supplies one item at a time; a **generator** is a convenient iterator whose execution suspends at `yield`. **Lazy evaluation** delays work until requested; it does not guarantee constant space. **Aggregation** combines records into a summary without preserving their individual values. **Cardinality** is the number of distinct keys, e.g. component names. **Batching** groups a limited number of items; it may trade memory and latency for processing convenience. **Backpressure** in this synchronous pull pipeline means the next item is not requested until the consumer is ready; there are no background producers or queues.

Use fictional logs only, a disposable local workspace, no paid services and no network. Do not process customer logs, attach real production files, or claim this is a production observability platform. All toolkit commands and outputs are expected behavior after implementation, not actual application runs. The small self-contained exercise in §10 is separate from the future toolkit.

## 2. Learning objectives and industry relevance

After implementing, testing and defending the project, you should be able to:

- Explain iterable versus iterator versus generator, the one-shot nature of a generator, and why laziness can be lost at a consumer.
- Trace a byte stream through record framing, UTF-8 decoding, syntax validation and incremental aggregation.
- Distinguish a recoverable malformed physical record from fatal read, size-budget and configuration failures.
- Implement bounded binary reads that do not allocate an entire oversized line; safely discard the rest of that physical record.
- Manage file ownership explicitly and demonstrate cleanup on EOF, early break, exception and cancellation by the caller.
- Maintain exact severity and rejection totals and capped component counts; explain order dependence and why overflow is not a distinct-key estimate.
- Compare batching sizes without changing core results, and reason about memory in terms of line length, batch size and key cardinality.
- Construct independent hand-derived and repeated-input oracles; verify equivalent eager and streaming outputs before comparing performance.
- Separate Python allocation measurements from process resident memory (RSS); design a reproducible benchmark and detect regressions without inventing measurements.
- Explain trade-offs and independently repair or extend the implementation without AI.

| Engineering domain | Transferable skill | Deliberately deferred |
|---|---|---|
| Data engineering | File ingestion, bounded transforms, rejection accounting | Distributed streaming, Kafka, checkpoints, exactly-once processing |
| SRE / DevOps | Log summarization, failure analysis, regression budgets | Live tailing, observability clusters, incident SLOs |
| Backend | Bounded request/file parsing and resource ownership | Network streams, multi-tenant services, authentication |
| ML engineering | Incremental feature/data preprocessing, memory budgets | Training data pipelines, GPU memory profiling |
| AI engineering | Bounded trace/event preprocessing and evaluation logs | LLM calls, token metering, agent execution |

Project 02 establishes log parsing and reporting; Project 03 establishes reconciliation; Project 07 reinforces bounded workloads. Reuse their concepts, not their unverified code or schemas. This project focuses on lazy consumption and measured allocation behavior, not a repetition of the earlier investigation CLI. Project 10 may reuse an accepted implementation after verifying its contract and provenance.

## 3. Prerequisites and learning sequence

Roadmap prerequisite set: **01–09, 12, 14–15, 17–18, 20–21**. Generator and profiling topics are mandatory. Module 00's file placement is a planning location, not permission to implement before those modules. Confirm prerequisite evidence using the approved stage tracker; missing evidence requires remediation. No requirement to complete Module 19 concurrency or advanced OOP before this synchronous project.

| Module | Competency | Admission demonstration (without AI) |
|---|---|---|
| 01 — Computational Thinking and Program Design | Requirements, invariants and state | Trace one accepted and one rejected physical record. |
| 02 — Python Core Language and Data Types | Strings, integers, mappings, lists | Explain immutable bytes versus decoded text. |
| 03 — Control Flow and Iteration | Loops and termination | Trace a discard loop to its next LF or EOF. |
| 04 — Functions, Scope and Functional Programming | Pure functions | Separate parsing from counter mutation. |
| 05 — Problem-Solving, Collections and Algorithmic Habits | Grouping, complexity, regex | Show why a dictionary of all unique keys grows. |
| 06 — Exceptions, Validation and Resource Management | Error classification and context managers | Close a file after an injected read error. |
| 07 — Text Files, Structured Data and CLI Programs | CLI, encoding, files | Read a small UTF-8 fixture and identify newline forms. |
| 08 — Modules, Packages, Dependencies and Code Quality | src layout and imports | Install a local package and import outside its source tree. |
| 09 — Testing and Systematic Debugging | Independent tests | Create a boundary test that fails before the fix. |
| 12 — Iterators, Generators, Decorators and Context Managers | Lazy pipelines and generator lifecycle | Demonstrate one-item consumption and explicit closing. |
| 14 — Standard Library Toolkit | pathlib, time, argparse, JSON | Measure elapsed time using a monotonic performance counter. |
| 15 — Bytes, Binary Data and Advanced Text Processing | Byte lengths, UTF-8 and decoding | Explain why a byte cap differs from a character cap. |
| 17 — Secure Python Coding | Untrusted inputs and safe paths | Reject unauthorized paths and a control-bearing component. |
| 18 — Production Habits for Python Programs | Reproducibility and measurement | Record commands, environment and failure evidence. |
| 20 — Advanced Testing and Test Architecture | Fakes, fault injection, regression tests | Inject an I/O error without replacing the aggregation logic. |
| 21 — Profiling, Memory and Runtime Performance | Allocation and timing measurements | Explain peak versus current allocations and run a matched comparison. |

Required lesson anchors (under their original module directories):

- Module 07: `10-streaming-files-line-by-line-and-large-file-safety.md`, `05-encodings-and-newlines.md`, `12-safe-paths-file-overwrite-and-untrusted-input-basics.md`.
- Module 12: `01-iterables-iterators-and-generators.md`, `02-generator-expressions-and-memory-tradeoffs.md`, `03-yield-from-generator-lifecycle-and-lazy-pipeline-composition.md`, `08-generator-cleanup-and-exception-propagation.md`; project `01-lazy-log-stream-and-timing-decorator.md`.
- Module 21: `04-tracemalloc-and-memory-leak-hunting.md`, `03-timeit-and-microbenchmark-pitfalls.md`, `10-baseline-measurement-and-end-to-end-performance-regression.md`, `11-memory-vs-throughput-tradeoffs-for-streaming-data.md`; project `01-profile-and-optimize-a-streaming-parser.md`.

Reuse Stage 0 filesystem, file descriptors, RAM, virtual memory, byte representation, UTF-8 and terminal knowledge. Before coding, manually trace a generator consumed twice, explain why `list(generator)` is eager, calculate the result of adding four distinct keys to a two-key capped map, and design a memory test that detects a hidden list. Record the independent answers and review gaps; reading this specification is not mastery evidence.

## 4. Requirements and scope

| ID | Functional requirement | Observable acceptance |
|---|---|---|
| FR01 | Validate configuration and local input admission | Invalid settings fail before reading any data. |
| FR02 | Bounded physical-line framing | One outcome per LF-delimited line; no unbounded line read in streaming mode. |
| FR03 | Strict parser | Valid timestamp, severity, component and message; stable rejection reason. |
| FR04 | Recoverable malformed rows | Continue after bad encoding, grammar or oversize line; no raw payload in report. |
| FR05 | Lazy pipeline | No pre-reading entire input or retaining all records; pull one event at a time by default. |
| FR06 | Incremental aggregation | Exact accepted/rejected, severity and component totals. |
| FR07 | Explicit cardinality cap | Keep first K distinct valid keys; all other occurrences enter separate overflow count. |
| FR08 | Bounded optional batches | Batch sizes 1–128; no dropped final partial batch; same summary. |
| FR09 | Eager comparison baseline | Read bounded file into memory, materialize events, use identical aggregation. |
| FR10 | CLI and deterministic output | Stable schema, sorted maps, exit codes and safe diagnostics. |
| FR11 | Cleanup and fatal-error handling | Close owned handles; no successful/partial summary on fatal input failure. |
| FR12 | Reproducible benchmark and memory regression | Matched semantic results, raw runs, documented limits and independent regression oracle. |

| ID | Non-functional requirement | Criterion |
|---|---|---|
| NFR01 | Bounded input | Max 16 MiB physical bytes and 200,000 physical records per run; enforced while reading. |
| NFR02 | Bounded line | Max 4096 payload bytes (excluding LF or CRLF); discard oversized records in bounded chunks. |
| NFR03 | Bounded aggregate | K <= 128, four severity counters, fixed reason set and no rejected-row samples. |
| NFR04 | Bounded batching | B <= 128 events, default 1; retain only current batch and summary. |
| NFR05 | Determinism | Equivalent complete input bytes, K and schema yield identical core JSON across modes and B. |
| NFR06 | Security and privacy | No raw messages, tokens, absolute private paths, terminal controls or external interactions in reports. |
| NFR07 | Lifecycle | Explicit file ownership and context exit on all supported paths. |
| NFR08 | Compatibility | Proposed CPython 3.12/3.13; record actual interpreter/platform and dependencies. |
| NFR09 | Evidence quality | Separate timing from tracing, compare identical work, record all trials and unresolved failures. |

Non-goals: arbitrary log formats, multiline stack traces, CSV import, compression, live tailing, concurrent readers, sorting all records, exact global top-k, deduplication, a database, checkpointing, RSS enforcement, cloud deployment and real sensitive logs. The format is deliberately simpler than general syslog or CSV. Later work can introduce those independently. No unsupported claims of leak freedom or constant total memory.

## 5. Technology stack and environment

| Tool | Role |
|---|---|
| CPython 3.12 / 3.13 | Proposed supported versions; use one exact patch version per benchmark. |
| `io`, `pathlib`, `contextlib` | Binary I/O, path checks, explicit lifecycle. |
| `datetime`, `re` | Calendar validation and bounded lexical checks. |
| `itertools`, `collections` (optional) | Bounded batching and counters; do not use unbounded `Counter` for components. |
| `argparse`, `json` | CLI and deterministic serialization. |
| `tracemalloc`, `time`, `statistics` | Traced allocations, elapsed time, median and spread. |
| `tempfile`, `hashlib`, `platform`, `sys` | Isolated workloads, input hashes, environment manifest. |
| pytest | Development-only tests, parametrization, temporary paths and fault injection. |
| setuptools / pip | Local src-layout installation. |

Use a non-administrator account, local writable disposable workspace, Python virtual environment and a terminal. No third-party runtime dependency. Proposed development tools are `pytest>=8,<9` and `setuptools>=68`; these are compatibility ranges, not a lockfile or claims of current security/support. Record resolved versions; use approved offline wheels or explicitly authorized package acquisition. Verify target interpreter and platform before accepting; avoid changing global Python. Use a local disk with at least 256 MiB available and 512 MiB available RAM as conservative planning guidance, not a measured requirement. Start with the smallest workload; abort on resource pressure. Windows, macOS and Linux require separate compatibility evidence where claimed.

From the project root (POSIX example; on Windows substitute `.venv\Scripts\python.exe` and `py -3.12`):

```bash
python3.12 -m venv .venv
.venv/bin/python -m pip install -e '.[test]'
.venv/bin/python -m pip check
.venv/bin/python -m pytest -q
.venv/bin/python -m streamlogs.cli --help
```

Installation may use network unless approved offline constraints are provided; in an offline lab use prevalidated local wheels, `--no-index --find-links <approved-wheel-dir>` with the actual authorized directory. Do not paste the placeholder literally. For release evidence also install a locally built wheel into a fresh environment and import from outside the checkout. Do not publish a package or claim fully reproducible builds from version ranges.

## 6. Architecture and original repository structure

```text
08-streaming-log-processing-toolkit/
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
│   └── streamlogs/
│       ├── __init__.py
│       ├── aggregate.py
│       ├── benchmark.py
│       ├── cli.py
│       ├── parser.py
│       └── stream.py
└── tests/
    ├── test_aggregate.py
    ├── test_memory_regression.py
    ├── test_parser.py
    └── test_stream.py
```

All 18 original repository file leaves are retained. This companion specification is beside, not inside, that directory. Generated fixtures, wheels, benchmark output and environments are local disposable artifacts; do not add mandatory curriculum leaves. No separate `config.py`, `models.py`, `test_cli.py` or benchmark report leaf is invented.

```text
CLI: admit arguments and paths; select mode
              |
              v
      open input with owner context
       /                         \
 streaming binary reader       eager bounded read + BytesIO
       |                         |
 physical frames (bounded)       same physical framing
       |                         |
 parser (pure)                  same parser -> materialized events
       |                         |
 optional bounded batches       iterate materialized events
       \                         /
         incremental aggregate (capped keys)
                       |
         reconcile -> stable JSON -> exit status

 benchmark: generate one fixture per size -> run both modes
            -> verify equal summaries -> measure and report
```

| Component | Interface proposal and responsibility | Must not do |
|---|---|---|
| `__init__.py` | Minimal package marker; no import-time processing. | Read files, allocate workload, start benchmarks. |
| `stream.py` | `iter_frames(source, *, max_bytes, max_rows, max_line_bytes) -> iterator`; `iter_events(source, limits)`; `iter_batches(events, size)`; `summarize_file(path, mode, limits) -> dict` owns context. | Retain prior rows in stream mode; leave owned handles open; aggregate counters directly. |
| `parser.py` | `parse_frame(line_no, payload) -> event` pure conversion from bounded bytes; returns valid or rejected event. | Open files, mutate aggregates, print data. |
| `aggregate.py` | `summarize(events, *, max_components) -> dict`; `check_summary(summary)` validates internal invariants before output. | Materialize input, store unbounded keys or messages, mutate caller-owned events. |
| `benchmark.py` | `generate_fixture(directory, copies) -> path`; `run_trial(path, mode, limits, metric) -> dict`; `compare(workspace, copies, repeats, limits) -> dict`. | Compare unequal work, claim theoretical numbers as measured, overwrite caller files. |
| `cli.py` | `main(argv=None) -> int`; parse options, admit paths, dispatch, render complete JSON and map known errors. | Own parser/aggregation rules; emit successful result after fatal failure. |

Value records are dictionaries or tuples with explicit keys, not required dataclasses or advanced typing. Function signatures above are descriptive, not complete source. `stream` depends on `parser` and `aggregate`; `benchmark` depends on `stream`; `cli` depends on `stream` and `benchmark`. `parser` and `aggregate` do not import `cli` or `benchmark`. Keep standard-library imports direct and avoid cycles. Named limits can be passed as a validated dictionary of plain integers. Expected programmer defects should propagate to test failures rather than be mislabeled as bad records.

Supporting-file ownership:

| File | Required later content |
|---|---|
| `.env.example` / `.gitignore` | Document harmless local settings, ignore `.venv`, caches, generated logs/reports and `.env`; tracked secrets require separate inspection. |
| `README.md` | Reproducible setup, format, commands, exit codes, safety and actual measured limits. |
| `acceptance-criteria.md` | Traceability from FR/NFR to tests, thresholds, raw evidence and defects; approve before measuring. |
| `architecture-and-decisions.md` | Data flow, ownership, first-K policy, baseline fairness, resource bounds, alternatives and limitations. |
| `data/README.md` | Synthetic fixture provenance, exact bytes, repeat generation, encoding and expected counts; no real logs. |
| `learning-notes.md` | Independent design, no-AI tasks, benchmark manifest/results, remediation and limitations. |
| `pyproject.toml` | Package metadata, local entry point, test settings; no dependency lock claim. |
| Four test modules | Responsibilities and scenario mapping in §12. |

## 7. Data contract and state model

### 7.1 Physical framing and encoding

One physical record per LF (`0x0A`); CRLF accepted by removing exactly one CR immediately before LF. Final nonempty record without LF is accepted; a trailing LF does not create another record. Bare CR is not a separator; a lone CR in payload is invalid. Empty file has zero records; blank physical lines are rejected. UTF-8 strict decoding per record; BOM is not accepted. Do not normalize away invalid bytes or use `errors='ignore'`. Limits apply to bytes, not Unicode code points. A line with payload length 4096 bytes is valid in size; 4097 is oversized. A rejected oversized record still counts once; discard to its LF or EOF without retaining its full contents. If a global byte/row budget is exceeded while discarding, the entire run fails.

Logical format (no header):

```text
YYYY-MM-DDTHH:MM:SSZ|SEVERITY|component|message
```

| Field | Rule |
|---|---|
| Timestamp | Exact ASCII `YYYY-MM-DDTHH:MM:SSZ`, year 0001–9999, real Gregorian date/time, seconds 00–59; no fractions, offsets or leap seconds. Use fixed lexical check then calendar validation. |
| Severity | Exactly `DEBUG`, `INFO`, `WARN`, `ERROR`; case sensitive. |
| Component | ASCII `[a-z][a-z0-9_-]{0,31}` full match; no normalization. |
| Message | 1–1024 Unicode code points, at least one non-whitespace code point; no C0/C1 controls, DEL, U+2028 or U+2029; may contain additional `|` characters. No trimming or logging raw content. |

Use `text.split('|', 3)`; require four fields. The message is validated but discarded immediately. Validated event stores only `line_no`, `severity`, `component`; timestamp is validated but not aggregated. No global date ordering assumption. Duplicate valid physical records count separately, including identical messages. Deduplication would change semantics and introduce additional state.

### 7.2 Event and error contract

Framing emits `(line_no, payload)` with `payload=None` only for oversize lines, otherwise `bytes`. EOF is iterator termination, not a record. Parser yields exactly one of:

```python
{"line_no": 1, "kind": "valid", "severity": "INFO", "component": "api"}
{"line_no": 5, "kind": "rejected", "reason": "BAD_SEVERITY"}
```

First matching rejection wins in this exact order: `LINE_TOO_LONG` (framer), `BAD_UTF8`, `BAD_FORMAT` (wrong number of fields), `BAD_TIMESTAMP`, `BAD_SEVERITY`, `BAD_COMPONENT`, `BAD_MESSAGE`. Blank line -> `BAD_FORMAT`; BOM in timestamp -> `BAD_TIMESTAMP`; invalid encoding on an oversized line -> `LINE_TOO_LONG`. Do not attach exception objects, messages or raw bytes to events. For valid events, only the known fields above are retained.

Fatal failure is not a malformed row: invalid options, denied path, read/open failure, file changed during controlled benchmark (hash mismatch), global byte or row budget exceeded, invariant violation, or interrupted run. Stop processing and do not emit a complete-result JSON. Unexpected exceptions are internal defects; keep a restricted debug trace in the development environment if needed, but do not expose payloads in default CLI output.

### 7.3 Summary schema and cardinality

`schema_version` is integer 1. `rows`, `accepted`, `rejected`, `overflow`, `max_components` are nonnegative integers (max_components >=1). `severity` contains all four keys even if zero. `reasons` contains all seven reason codes even if zero. `components` maps at most K validated names to positive occurrence counts. `overflow` is a separate integer, never a fake component key.

First-K policy: when a valid record arrives, increment its existing component if already tracked; otherwise admit it if fewer than K distinct keys have been admitted; otherwise increment overflow. Do not evict, track overflow identities, or pretend overflow is the number of distinct untracked components. Order matters for component membership but not global totals. An overflow occurrence still counts in accepted and severity totals. Empty input yields zero counters, empty components and the configured K.

Invariants after every consumed event:

```text
rows = accepted + rejected
accepted = sum(severity.values())
rejected = sum(reasons.values())
accepted = sum(components.values()) + overflow
0 <= len(components) <= K
all stored component counts are positive
```

All counts refer to physical records, not bytes or distinct events. JSON output excludes implementation mode, wall time, file path and batch size so equality is meaningful. Benchmark output is a separate schema with timings and provenance.

## 8. Command contract and worked examples

Commands are proposed post-implementation interfaces. Use the installed console script `streamlogs` or `python -m streamlogs.cli` with the same arguments. Run from the approved disposable project root; `--input` is a relative path beneath that root. Defaults: `--mode stream`, `--max-components 2`, `--batch-size 1`. Baseline requires batch-size 1. Modes are `stream` and `eager`.

```bash
streamlogs summarize --input data/synthetic.log
streamlogs summarize --input data/synthetic.log --mode eager
streamlogs summarize --input data/synthetic.log --max-components 3 --batch-size 4
streamlogs benchmark --copies 100 1000 5000 --repeats 5 --max-components 2
```

Benchmark uses the internal canonical fixture below and a temporary directory in the approved workspace, with batch size 1 in both modes; no arbitrary input path, no external services. `--copies` accepts one to three strictly increasing distinct integers from 1 through 5000; default 100,1000,5000. `--repeats` integer 3–5, default 5. `--help` returns 0 without opening anything. CLI integer flags accept ASCII decimal digits only (no signs, floats, bool-like text); validate before I/O. All expected errors are concise sanitized stderr messages. Successful summaries use UTF-8 JSON, `sort_keys=True`, `ensure_ascii=True`, `allow_nan=False`, compact separators and one final LF (compare bytes on same platform or explicitly emit binary UTF-8 LF). No partial JSON on logical failures before publication. OS output interruption may produce partial bytes; consumers must require exit status and parse success, not assume stdout is transactional.

| Exit status | Meaning |
|---|---|
| 0 | Complete summary with zero rejected rows, or benchmark completed with equality checks satisfied (intentional malformed fixture permitted). |
| 1 | Complete summary containing at least one rejected row; aggregate still reconciles. |
| 2 | CLI/configuration/admission error; no summary. |
| 3 | Fatal I/O, resource limit, invariant or benchmark-equivalence failure; no successful report. |
| 130 | Handled keyboard interruption; best-effort cleanup, no successful report. |

Benchmark completion does not imply memory-regression gate passed; tests and evidence review are separate. Unexpected bugs must surface as failures, never 0/1. No `sys.exit` inside library functions; `cli` owns exit mapping.

### Canonical synthetic fixture

Create `data/synthetic.log` locally as UTF-8 bytes with LF after every displayed row, including the last. The empty line between the two indicated rows is intentional. No header, leading spaces or extra trailing lines. The following is the entire fixture (12 physical records):

```text
2026-01-01T00:00:00Z|INFO|api|started
2026-01-01T00:00:01Z|ERROR|db|query failed
2026-01-01T00:00:02Z|WARN|worker|queue high
2026-01-01T00:00:00Z|INFO|api|started
2026-01-01T00:00:04Z|TRACE|api|unsupported

2026-01-01T00:00:06Z|ERROR|cache|miss storm
2026-01-01T00:00:07Z|INFO|worker|processed
2026-01-01T00:00:08Z|DEBUG|api|step|detail
2026-02-30T00:00:09Z|INFO|api|invalid date
2026-01-01T00:00:10Z|ERROR|queue|delayed
2026-01-01T00:00:11Z|WARN|db|slow
```

| Line | Outcome | Tracked components after row (K=2) | Overflow |
|---:|---|---|---:|
| 1 | INFO api | api:1 | 0 |
| 2 | ERROR db | api:1, db:1 | 0 |
| 3 | WARN worker | unchanged | 1 |
| 4 | INFO api (duplicate counts) | api:2, db:1 | 1 |
| 5 | BAD_SEVERITY | unchanged | 1 |
| 6 | BAD_FORMAT | unchanged | 1 |
| 7 | ERROR cache | unchanged | 2 |
| 8 | INFO worker | unchanged | 3 |
| 9 | DEBUG api | api:3, db:1 | 3 |
| 10 | BAD_TIMESTAMP | unchanged | 3 |
| 11 | ERROR queue | unchanged | 4 |
| 12 | WARN db | api:3, db:2 | 4 |

Expected semantic JSON (shown pretty-printed for readability; CLI uses compact serialization):

```json
{
  "schema_version": 1,
  "rows": 12,
  "accepted": 9,
  "rejected": 3,
  "max_components": 2,
  "severity": {"DEBUG": 1, "INFO": 3, "WARN": 2, "ERROR": 3},
  "components": {"api": 3, "db": 2},
  "overflow": 4,
  "reasons": {"LINE_TOO_LONG": 0, "BAD_UTF8": 0, "BAD_FORMAT": 1,
    "BAD_TIMESTAMP": 1, "BAD_SEVERITY": 1, "BAD_COMPONENT": 0, "BAD_MESSAGE": 0}
}
```

Both eager and streaming summaries must equal this oracle and exit 1. With K=3 and B=4, components become `api:3, db:2, worker:2`, overflow 2; all other counts unchanged except max_components. K=1 yields api:3 and overflow 6. K>=5 yields all five components, overflow 0. For 100 identical copies concatenated, rows=1200, accepted=900, rejected=300, api=300, db=200, overflow=400. The first two admitted keys remain unchanged because the fixture order repeats. These numbers are expected results, not measured throughput or actual toolkit output.

## 9. Configuration, path admission and resource limits

| Parameter | Default / upper bound | Notes |
|---|---|---|
| `max_bytes` | 16,777,216 bytes (16 MiB) | Hard maximum on actual consumed bytes; stat size alone is insufficient. |
| `max_rows` | 200,000 | Physical lines including rejected rows; exact boundary accepted. |
| `max_line_bytes` | 4096 | Payload only; not terminator. |
| `max_components` | 2, allowed 1–128 | First K admitted keys, fixed overflow counter. |
| `batch_size` | 1, allowed 1–128 | Eager and benchmark require 1; stream summarize can vary. |
| read/discard chunk | at most L+2 bytes | Plus remaining-budget sentinel; no unlimited readline. |
| benchmark copies | 100,1000,5000 | At most 60,000 rows, under file budget. |
| repeats | 5, allowed 3–5 | For each size/mode/metric; warmup separately. |

Hard limits not user-overridable via CLI or environment; internal smaller limits can be injected by tests. Validate plain integers and exclude `bool` at internal boundaries. The `.env.example` is documentation only, e.g. `STREAMLOGS_WORKSPACE=.` as an example of a local workspace variable for the operator; the program does not automatically load `.env` or use this variable to override its root. No credentials, remote paths or output destinations. Current working directory is the authorized workspace root, not an arbitrary user-supplied absolute root.

Admission: require relative input, reject `..` components, absolute paths and Windows drive/UNC forms, resolve within authorized root, reject symlink components and non-regular files (devices, FIFO, sockets, directories); verify the opened descriptor is regular using `fstat` where supported. Check byte cap before opening where possible, enforce during read regardless. This is a trusted single-user disposable directory policy, not a race-proof path sandbox. Do not permit untrusted users to mutate directory entries during admission or files during a run. OS-level isolation and robust descriptor-relative opens are deferred. Read-only mode; never truncate or overwrite inputs. Benchmark creates unique `TemporaryDirectory` under root, writes fresh synthetic files exclusively, closes them before reading, hashes outside timed regions, and cleans only its owned directory. Verify unchanged hash after all runs; any mismatch invalidates measurements. No cleanup of arbitrary paths.

## 10. Algorithms, state and correctness reasoning

### 10.1 Bounded physical-line algorithm

Use a buffered **binary** file (not unrestricted text iteration). `readline(size)` returns up to size bytes and stops after LF if found. L+2 allows detection of a maximal payload plus CRLF. A byte budget wrapper counts every chunk including delimiters and discarded tails. A read call requests at most `min(L+2, remaining_bytes+1)` bytes; if it receives more than remaining, raise fatal `BYTE_LIMIT`. At exact budget, one-byte probe distinguishes EOF from excess. Do not call `readline(0)` to detect EOF. Buffered internals may prefetch a fixed-size block; measure and distinguish that overhead from logical bytes consumed.

```text
used = 0; row_no = 0
repeat:
    chunk = budgeted_readline()  # at most L+2 bytes
    if chunk is empty: stop       # actual EOF
    if row_no == max_rows: fatal ROW_LIMIT
    row_no += 1
    if chunk ends in LF:
        remove LF, then remove one immediately preceding CR if present
        if payload length > L: yield (row_no, None)
        else: yield (row_no, payload)
    else if length(chunk) <= L:
        # regular buffered file contract: short non-LF read = final EOF
        yield (row_no, chunk)
    else if length(chunk) == L+1 and chunk ends in CR:
        next_chunk = budgeted_readline()
        if next_chunk == LF: yield (row_no, chunk without final CR)
        else:
            if next_chunk is nonempty and does not end in LF:
                drain to LF or EOF with bounded reads
            yield (row_no, None)
    else:
        drain to LF or EOF with bounded reads; yield (row_no, None)
```

For a normal buffered file or `BytesIO`, a non-LF read of length L+1 ending CR can occur when the remaining byte budget truncates the read or the file ends. Resolve it with a budgeted read: if LF is obtained within budget then remove that CR and treat as valid L bytes; if EOF, the CR is payload and the line is oversized; any excess byte causes fatal budget failure. In ordinary reads of L+2, such a short non-LF chunk indicates EOF; the explicit probe is safe. For any other non-LF chunk > L, oversize is certain: drain until a chunk ends in LF or an empty read; if input ends, emit exactly one rejection. The discarded chunks do not increment row_no. A regular-file short non-LF chunk <= L is final EOF unless limited by budget; a budget-limited read with no LF either exceeded remaining (fatal immediately) or reached EOF. The wrapper is not a general nonblocking socket reader; custom test doubles must honor the documented buffered-file read semantics or deliberately inject failure. Never silently skip the next valid line.

### 10.2 Parser, batching and aggregation

Parser has no I/O; validate only one bounded payload and return the event; no error stores the original text. For `iter_batches`, repeatedly consume up to B events into one list (or tuple), yield a nonempty batch, release it before requesting the next. A final partial batch is yielded once; no empty batch. Consumer iterates each batch immediately; do not store batches. B=1 may bypass list allocation. The stream pipeline should explicitly close the generator chain on early exit; the owner context closes the file even if the generator remains referenced. A borrowed source passed to `iter_frames` is not closed by that low-level function; caller owns it. `summarize_file` opens/closes its own file, wraps the generator in `contextlib.closing` where appropriate and ensures nested generators are closed in `finally`. Do not rely on garbage collection or `break` to close a generator. Unexpected generator errors propagate, not swallowed as EOF.

```text
initialize rows, accepted, rejected, overflow = 0
initialize fixed severity and reason counters to zero; components = empty map
for event in input events (flatten bounded batches if used):
    rows += 1
    if event.kind == rejected:
        rejected += 1; reasons[event.reason] += 1
    else:
        accepted += 1; severity[event.severity] += 1
        if component already tracked: increment existing count
        else if len(components) < K: insert with count 1
        else: overflow += 1
validate summary invariants and return
```

Proof sketch: initially zero totals satisfy all equalities. A rejection increments rows, rejected and exactly one reason, preserving all equalities; a valid event increments rows, accepted, exactly one severity and exactly one tracked/overflow count. New keys are inserted only when below K. Induction establishes conservation for every prefix and completed run. No proof of correct parsing follows from conservation alone: independent field and fixture tests remain mandatory.

Eager reference mode reads `max_bytes+1` in one bounded operation on a regular file; excess is fatal. Use `io.BytesIO` on the exact bytes and the same framing/parser, materialize all events into a list, then call the same aggregate. Keep byte buffer and event list live through aggregation to demonstrate an explicit eager baseline, but do not artificially create unrelated extra copies. Baseline is a fair comparison of the selected materialization strategy, not an independent correctness oracle. Compare with a hand-derived oracle as well. Use identical policy and output, input bounds and exception classification in both modes. No output until full successful aggregation, including row limit checks.

### 10.3 Small guided experiment (not the toolkit implementation)

Predict the output first. Run this standalone example in an isolated Python session. Explain why the iterator cannot be replayed and why its `finally` executes at explicit close. Do not copy it as the full parser or file reader.

```python
def numbers():
    try:
        for value in range(3):
            print("produce", value)
            yield value
    finally:
        print("closed")

items = numbers()
print("created")
print("got", next(items))
items.close()
print("remaining", list(items))
```

Expected output:

```text
created
produce 0
got 0
closed
remaining []
```

Independent variant (no supplied answer): make a generator that yields one bounded batch of squares at a time; prove its consumer stops after one batch and does not evaluate the remaining values. Use an injected source that counts pulls. Add an exception in the consumer and demonstrate resource cleanup with explicit ownership.

## 11. Guided implementation and independent tasks

| Milestone | Work to complete | Evidence before proceeding |
|---|---|---|
| M1 — Contract and manual design | Write acceptance criteria, fixture, hand trace, error table and path policy; identify fatal vs recoverable. | No-AI trace and oracle reviewed; no implementation yet. |
| M2 — Framing and parser | Implement bounded binary reads, discard and strict parser; use BytesIO tests and real temporary files. | Boundary and malformed-record tests, read-size spy, exact byte/row cap evidence. |
| M3 — Incremental aggregation | Implement summary, fixed counters and first-K overflow; test duplicate and order dependence. | Hand oracle match; high-cardinality fixture capped; invariants checked. |
| M4 — Lazy pipeline and CLI | Wire stream and batch consumer, owner context, config, JSON and exit codes; implement eager mode. | Same core outputs across modes/B; no output on fatal error; close tests. |
| M5 — Benchmark | Generate repeated inputs incrementally; hash, verify independent expected counts, separate timing/tracing and compare. | Raw samples, environment manifest, equality and metric labels. |
| M6 — Regression and failure drill | Establish preapproved tolerance, demonstrate a deliberate materialization mutation fails, restore and retest; inject read failure. | Original failure logs, fix diff, restored test results, cleanup evidence. |
| M7 — Independent defense | Make a small unassisted change, rerun clean installation/tests, document residual risks. | Reproduction, review and teach-back; no unsupported mastery claims. |

For M2, start with L=8 and small binary fixtures to trace a line split exactly at cap. Add strict UTF-8 only after framing tests pass. For M3, write expected summary before implementation. For M4, first make `summarize_file` accept a safe test fixture; then add CLI tests without adding a new roadmap leaf. For M5, do not run high sizes until correctness and smallest workload succeed. For M6, preserve an untouched copy of approved tests, use disposable branch for mutants and remove mutants before submitting.

Independent tasks (complete without AI before requesting review): design a new fixture including oversize then valid line, choose an alternative deterministic key-retention policy and explain its trade-offs without changing the accepted contract, write an independent test for a final partial batch, diagnose a supplied regression where all events are appended to a hidden list, and extend a safe reporting field (e.g. count WARN+ERROR derived from existing severity totals) with requirement/test changes approved first. Do not read a full generated implementation before attempting these tasks. Record time, own reasoning, attempts, bugs and corrections, then use AI as reviewer only if allowed. Never weaken tests to match generated code.

## 12. Testing and independent oracle

Use pytest fixtures `tmp_path`, `BytesIO`, `monkeypatch` for controlled fault injection and subprocess CLI smoke tests. Use actual file reads for integration, not only mocks. Place CLI/failure lifecycle tests in `test_stream.py`, CLI summary equality tests in `test_aggregate.py`, benchmark CLI checks in `test_memory_regression.py`; original tree unchanged. Test input generation is incremental and local. No real files, remote calls or sleeps required. All scenarios below are planned test groups, not executed test results.

| ID | Scenario / expected result | File / requirement |
|---|---|---|
| T01 | Valid four severity values and valid leap date | parser / FR03 |
| T02 | Blank line and fewer than three delimiters -> BAD_FORMAT | parser / FR03 |
| T03 | Extra delimiters in message preserved for validation, no payload retained | parser / FR03 |
| T04 | Invalid calendar date, leap second, offset, malformed timestamp | parser / FR03 |
| T05 | TRACE and lowercase severity -> BAD_SEVERITY | parser / FR03 |
| T06 | Empty, uppercase, 33-char, Unicode or control component -> BAD_COMPONENT | parser / FR03 |
| T07 | Empty/whitespace-only, 1025 code points, C0/C1/DEL/U+2028/U+2029 message -> BAD_MESSAGE | parser / FR03 |
| T08 | Valid 1024-code-point message within byte cap; multibyte UTF-8 | parser / FR03 |
| T09 | Invalid UTF-8 followed by valid line -> one rejection then valid | parser, stream / FR04 |
| T10 | Multiple faults -> first reason by documented precedence; BOM rejected | parser / FR03 |
| T11 | LF, CRLF and final nonempty unterminated record; lone CR remains payload | stream / FR02 |
| T12 | Empty file -> zero; trailing LF not extra row; blank lines counted | stream / FR02 |
| T13 | L-1, L, L+1 payload bytes with LF/CRLF/no terminator | stream / FR02 |
| T14 | Oversize many chunks followed by valid row; exactly one rejection | stream / FR02,04 |
| T15 | Oversize EOF; no phantom line, bounded read sizes | stream / FR02 |
| T16 | Exact byte cap succeeds; +1 fails including discarded bytes and delimiters | stream / FR01,11 |
| T17 | Exact row cap succeeds; +1 fails including malformed rows | stream / FR11 |
| T18 | Read-size spy rejects any unbounded stream read; first next does not consume entire source (logical reads) | stream / FR02,05 |
| T19 | EOF, early break with explicit close, consumer exception close owned file; borrowed file stays caller-owned | stream / FR11 |
| T20 | Inject OSError during discard or normal read; no complete summary and cleanup | stream / FR11 |
| T21 | Batch sizes 1,2,4,128, final partial batch; no empty batches | stream / FR08 |
| T22 | Baseline fixture exact JSON and exit 1, independent hand oracle | aggregate / FR06,10 |
| T23 | Empty accepted/rejected counters and all fixed keys zero | aggregate / FR06 |
| T24 | Duplicate valid row counted twice; no global deduplication | aggregate / FR06 |
| T25 | K=1,2,3,5,128 and repeat known key after cap | aggregate / FR07 |
| T26 | >128 distinct components, cap holds; overflow counts occurrences not distinct keys | aggregate / FR07 |
| T27 | Permuted rows change retained first K but preserve accepted/severity/reasons | aggregate / FR07 |
| T28 | Every prefix satisfies reconciliation; inconsistent internal event fails explicitly | aggregate / FR06,11 |
| T29 | Streaming/eager semantic and byte-equivalent JSON for same K; vary B | aggregate / FR08–10 |
| T30 | Invalid config (bool at internal API, 0/129, unknown flags, invalid eager B) fails before open | stream / FR01 |
| T31 | Missing file, directory, symlink, path traversal/absolute, special file safely refused | stream / FR01,11 |
| T32 | Fatal input no successful JSON; expected stderr and codes; help has no I/O | stream / FR10,11 |
| T33 | No raw message in report, rejection or diagnostic; terminal control input safely rejected | stream / NFR06 |
| T34 | Import does not start processing; clean installed-package smoke test | stream / NFR08 |
| T35 | Repeated fixture hash and exact row/aggregate formula at all sizes | memory_regression / FR12 |
| T36 | Timed/traced modes same work and summary; tracing stops after failure | memory_regression / FR12 |
| T37 | At least two sizes: streaming peak growth within frozen budget and large streaming below eager ratio | memory_regression / FR12 |
| T38 | Controlled row-retention mutant fails regression test; restore and retest | memory_regression / FR12 |
| T39 | High-cardinality size increase retains at most K; memory probe separately from low-cardinality baseline | memory_regression / FR07,12 |
| T40 | Benchmark rejects bad repeats/copies, hash mismatch, or unequal summary; temporary cleanup | memory_regression / FR01,11,12 |

### Independent oracle and regression discipline

Hand-derive §8 and write expected dictionaries as literals in tests before coding. For repetition r, expected rows=12r, accepted=9r, rejected=3r, severity=(DEBUG:r, INFO:3r, WARN:2r, ERROR:3r), api=3r, db=2r, overflow=4r, reasons BAD_FORMAT/BAD_TIMESTAMP/BAD_SEVERITY each r; other reasons zero. The eager mode is only a differential comparison, not the oracle. Use an independent reference count over small known input, not a function imported from the parser to produce expected answers. Test cap with independently generated unique names and a small manually derived prefix; no huge expected-output dictionary. Holdout data should be prepared by a reviewer after contract freeze, not visible during implementation; solo learner can record a precommitted fixture and ask for fresh unseen variation during defense. Do not label self-authored visible fixtures as blind holdouts.

Negative controls: mutate the component cap to K+1, change severity acceptance, discard the row after an oversize record, omit final partial batch and retain every event. Each relevant test must fail when the corresponding mutation is present, then pass after restoration. Record actual commands, exits and failure output; do not delete or weaken tests, inflate coverage by mocks or substitute expected results. Test resource cleanup through explicit context/close tracking; handle platform-specific permissions and symlinks honestly (skip only with reason, never count a skip as a pass). For keyboard interrupt, inject KeyboardInterrupt before publication and observe cleanup/130; do not send signals to unrelated processes.

## 13. Performance, resource management, security and trade-offs

### 13.1 Complexity and memory reasoning

Let S be input bytes, N physical records, L the maximum admitted payload bytes, B the batch size, K the component cap, C the maximum component-name length, and P the maximum size of a decoded/parsed event. Here L, B, K and C are bounded; P is bounded by the event schema (including line-number digits under the row limit). Assume ordinary hash-table behavior and fixed-width bounded counters for the admitted workload. Framing and validation scan O(S) bytes in total; each record incurs constant bounded calendar and counter work, so expected processing time is O(S+N). Sorting only capped summary keys adds O(K log K) comparisons; with variable key lengths include comparison cost. Discarding an oversized line costs time proportional to bytes discarded, not memory proportional to its length. Adversarial hashing, allocator behavior and arbitrary-precision integer growth are not universal constant-time/constant-space guarantees.

Streaming live working state consists of a bounded read buffer, one decoded line, at most a small constant number of batches of B events (generator and consumer may briefly overlap references), K retained keys, fixed counters, and bounded output serialization. Auxiliary space is O(L + B·P + K·C) plus interpreter, buffering, counters and runtime overhead. Without fixed row limits, counter/line-number bit lengths can grow logarithmically with N. Eager mode holds O(S + N·P) data plus aggregate state. A naive file iterator may allocate an entire giant line; an uncapped dictionary may grow with unique components even if input is lazy. A top-K frequency report would need different semantics; first-K is not top-K. No claim of exact physical process memory bound follows from these formulas.

| Decision | Benefit | Cost / limitation |
|---|---|---|
| Binary bounded reads | Explicit byte budget and recovery after malformed lines | More framing code than simple `for line in file`. |
| First-K admission | Predictable key state, exact total counts | Retained keys depend on file order; loses per-key detail of overflow. |
| Strict decoding | Detects corruption rather than silently changing data | Invalid records rejected; no encoding autodetection. |
| No per-row diagnostics | Bounded state and privacy | Cannot reconstruct rejected records from output; use authorized synthetic debug fixture. |
| Batch size 1 | Lowest intentional buffering | More per-item overhead possible; measure before changing. |
| Eager baseline | Simple, observable materialization cost | More memory; not a claim all eager approaches are equally costly. |
| No deduplication | Exact occurrence counts with no ID set | Repeated identical events counted; document consumer expectations. |

### 13.2 Reproducible benchmark protocol

The performance question is: on the same finite input, at fixed K=2, does the streaming implementation avoid retaining all records and have smaller peak traced allocation than the deliberately materialized baseline? A second question is the elapsed-time trade-off; no speedup target is assumed. Use identical interpreter, package revision, input bytes, parser, aggregation, batch size 1 and output contract. The reference workload is the §8 fixture repeated r times, generated by writing each copy in a loop, never `fixture * r` in a timed trial. Record SHA-256 and size, expected counts, and actual rows processed. Generate one file per r and reuse it. Default workload:

| Copies r | Physical rows | Accepted | Rejected | Overflow at K=2 |
|---:|---:|---:|---:|---:|
| 100 | 1,200 | 900 | 300 | 400 |
| 1,000 | 12,000 | 9,000 | 3,000 | 4,000 |
| 5,000 | 60,000 | 45,000 | 15,000 | 20,000 |

Use a dedicated process for the benchmark, no concurrently running tests, IDE tracing or unrelated heavy tasks if possible. Record CPU, RAM, OS, filesystem type if known, Python implementation and exact version, package revision/hash, dependencies, GC policy, tracing frame depth and any resource constraints. Do not disable GC in only one mode, change data content, or force a system-wide cache drop. One unmeasured warmup per mode and size; alternate order across repeats (stream/eager then eager/stream). Report warm-cache/mixed-cache limitations, not a cold-disk claim. Run the smallest size first and abort on memory pressure or failure. No timing or allocation evidence is fabricated here.

Two separate trial types:

1. **Timing:** tracing disabled; call `time.perf_counter_ns()` immediately before `summarize_file`, immediately after it returns. Include open/read/parse/aggregate/close; exclude data generation, SHA hashing, JSON serialization, process startup, report rendering, and independent oracle comparison. Save elapsed nanoseconds and verify complete result against the oracle outside the timed interval. If elapsed time is zero, throughput is unavailable, not infinity. Compute records/s = rows × 1,000,000,000 / elapsed_ns. Report each run and median/min/max; no extrapolation to real production workload.
2. **Allocation:** perform the same call without timing claim. Require tracing inactive at trial entry; start `tracemalloc` with one frame, record starting current allocation immediately before processing, `reset_peak()`, run operation, obtain `(current, peak)` while returned summary is still live, stop tracing in `finally`. Record start/current/peak bytes and `peak_delta_bytes=max(0, peak-start_current)`; the latter is the regression metric. It represents maximum traced allocation above the starting traced level, not total allocated bytes over time. Do not keep prior results, raw events or tracing snapshots in the timed/traced region. Hold only the returned summary. Trace each mode independently; verify the same oracle after the trace. Tracing has overhead, and start/stop does not measure allocations made before tracing or all native/system allocations. Never report traced allocation as RSS or actual memory limit. A high peak does not prove a leak; a low peak does not prove absence of leaks.

Optional RSS investigation only after core acceptance: use isolated child processes for each mode/size; report operating system, mechanism, units, current vs peak definition and whether process startup is included. `resource.getrusage` is Unix-specific and `ru_maxrss` units differ by platform; do not subtract an unrelated process's lifetime maximum or equate it with `tracemalloc`. If a reliable compatible RSS measurement is unavailable, mark it not measured. RSS includes resident pages and can reflect interpreter/native allocations and allocator retention; it is not the same as live Python object size.

Benchmark JSON (schema version 1) must include environment metadata, exact settings, per-size input SHA/byte size/row count, for each mode and trial metric raw sample arrays, summary-equality result, and derived median/min/max and throughput for timing only. Report peak deltas in bytes (optionally also KiB, divide by 1024). Do not mix timing and tracing samples. Store only bounded trial arrays, not raw per-record data. Fatal mismatch or measurement failure invalidates the run; keep diagnostic evidence separately, do not publish a successful benchmark. Record actual command, output, exit and revision. If insufficient evidence, use `not measured`/`blocked` in learning notes, never fill with zero or an estimate.

### 13.3 Memory-regression gate and controlled mutation

Proposed initial **lab-specific** test budget (subject to pre-implementation approval, not a universal performance guarantee): compare 100 and 5,000 copies at K=2 and B=1, with three allocation trials per mode/size. Require exact independent summary equality in all runs. Let Ps and Pl be median streaming peak-delta bytes at small and large input, El the median eager peak-delta at large input. Require:

```text
max(0, Pl - Ps) <= 262144 bytes
2 * Pl <= El
El > 0
```

The first detects growth, the second compares large input materialization, and the third avoids a meaningless zero baseline. These thresholds are proposed, not measured claims. Establish/approve them using clean baseline and mutation evidence before accepting the implementation. If a target environment cannot meet a threshold, report failure and investigate overhead, data retention or environment variance; do not silently widen the tolerance, skip, or xfail. Any revised budget requires documented approval, fresh measurements and a mutation sensitivity check. Record all raw trial values and variation. A passing bounded experiment is empirical evidence only for the specified data, metric, environment and implementation revision.

Use a disposable copy of `stream.py` to intentionally materialize `list(iter_events(...))` in stream mode and keep it live through aggregation; preserve output semantics. Run the exact unchanged T37 test. It must fail at least one memory inequality with all correctness checks still passing; if not, the test is insensitive and the gate is blocked. Restore the source and rerun the unchanged test. Do not commit the mutant as working code. Independently run a high-cardinality workload (e.g. 100 and 10,000 valid rows with `c00000`, `c00001`, ... unique component names, fixed timestamp/message, K=2) and check first two keys each count 1 and overflow N−2. Measure allocation growth with the same protocol, separate from the canonical workload; cap and independently approved growth threshold must hold. A cap bypass can be detected by correctness even before memory is measured.

### 13.4 Operational safety and troubleshooting

No network or paid resources are needed. Do not use real logs or secrets even for rejected rows. A message can contain personal data; omission from summary does not make arbitrary source data safe. Keep workspace private; avoid raw values in exception chains and reports. Apply finite file, line, row, component and batch limits; do not rely on `assert` for input validation. No arbitrary regex patterns, `eval`, shell commands from data, or symlink-following outside the authorized directory. Do not benchmark system logs, devices or unbounded streams. Use disposable data and explicit context managers; test a real read and failure-injected read, check input unchanged after run. Disk and memory planning are estimates, not guaranteed safety; stop on pressure and record partial evidence as failed/blocked. Clean up only generated files created by the program, retain approved evidence separately. The program neither rotates nor deletes input logs.

## 14. Reproducibility, deliverables and acceptance gates

### Proposed packaging metadata

This is the configuration contract for the future original `pyproject.toml`, not a new repository file delivered here. Use the following minimal metadata as a starting point, after checking approved standards and environment availability:

```toml
[build-system]
requires = ["setuptools>=68"]
build-backend = "setuptools.build_meta"

[project]
name = "streamlogs-training"
version = "0.1.0"
description = "Local synthetic streaming log processing lab"
requires-python = ">=3.12,<3.14"
dependencies = []

[project.optional-dependencies]
test = ["pytest>=8,<9"]

[project.scripts]
streamlogs = "streamlogs.cli:main"

[tool.setuptools.packages.find]
where = ["src"]

[tool.pytest.ini_options]
testpaths = ["tests"]
addopts = "-ra"
```

Use the exact distribution name and version only for this local learning package; avoid public publishing or assuming uniqueness on a package registry. Record interpreter and package versions, actual dependency resolution, install commands, test exit and package import location. Virtual environments and generated fixtures do not belong in Git. Run tests from a clean workspace and additionally verify the installed distribution outside the source checkout. `python -m streamlogs.cli` requires the normal `if __name__ == '__main__': raise SystemExit(main())` guard; importing modules must not process logs.

### Deliverables and gates

Deliver all 18 original repository leaves, with documentation as described in §6. The learner must produce source, tests, local synthetic data instructions, exact command examples, architecture decisions, independent notes and actual acceptance evidence. Keep benchmark run records and fixture hashes in `learning-notes.md` or an approved generated evidence directory outside the tracked tree; no extra mandatory file. Follow the stage-level governance and shared standards when available:

- [`../SC01-Learning-Planning-Prerequisites-and-Progress/prerequisite-and-learning-sequence.md`](../SC01-Learning-Planning-Prerequisites-and-Progress/prerequisite-and-learning-sequence.md) and `progress-tracker.md` in the same folder.
- [`../SC02-Engineering-Verification-Sources-and-Completion/project-acceptance-and-evidence-standard.md`](../SC02-Engineering-Verification-Sources-and-Completion/project-acceptance-and-evidence-standard.md), `ai-assisted-coding-verification-rules.md`, `source-and-version-register.md`, and `stage-completion-gates.md` in the same folder.
- [`../../../00-Shared_Standards_and_Templates/`](../../../00-Shared_Standards_and_Templates/) — use applicable project README, ADR, code review, test-plan, security and completion evidence templates. These are roadmap references; verify actual content before freeze.

| Gate | Required measurable evidence | Veto / remediation |
|---|---|---|
| G1 — Admission | Required modules and generator/profiling diagnostic, approved requirements, independently derived oracle | Missing prerequisites or unclear contract: remediate before implementation. |
| G2 — Correctness | All applicable T01–T34 pass, exact fixture and batch/cap invariants, no unapproved skips | Any wrong counts, missing rejection or lost row: block and repair. |
| G3 — Safety/lifecycle | Exact byte/row/line boundaries, no raw content, denied unsafe paths, read failure and cleanup, unchanged fixture | Unsafe read, unbounded accumulation or leaked owned handle: veto. |
| G4 — Performance evidence | All T35–T40, matched outputs, raw samples and labeled peak traced allocation vs RSS, frozen tolerance and failing mutant | Missing/unequal work, insensitive test or invented measurements: block. |
| G5 — Reproducibility | Clean environment install/import and complete tests, supported interpreter checks, exact commands and manifest | Unverified compatibility or environment-specific failure: report and retest. |
| G6 — Mastery | Independent change, debugging case, oral/written defense, verified fresh reproduction | AI-only code or inability to explain: remediate; no mastery claim. |

No averaged score can override a critical gate failure. Record each gate as not started, in progress, pass, fail or blocked, with evidence path/command and revision. All gates currently require learner implementation and review; this specification is not evidence they passed. A project-level freeze is separate from the individual specification's freeze and must follow stage governance. Review any changes to the parser schema, cap policy or performance threshold through documented change control before rerunning dependent checks.

Suggested local verification sequence: create fixture, manually record expected results, install, run parser and stream tests, run aggregation tests, run complete suite, run small benchmark, verify outputs, run larger approved benchmark, perform mutation drill, restore and rerun full suite, clean install, record evidence. Keep original failing and corrected output. No background jobs or external service credentials.

## 15. Common mistakes and debugging guide

| Symptom | Likely cause | Diagnostic / correction |
|---|---|---|
| Extra row after final LF | EOF treated as physical record | Trace blank line vs empty read; assert empty-file and trailing-LF cases. |
| Max-size CRLF rejected | Cap counted terminator | Compare raw bytes and payload after exact stripping. |
| Next valid row lost | Drain loop read beyond first LF | Trace bounded reads with a spy and known sentinel next row. |
| Memory spike for one large line | Unbounded readline or read_text | Measure requested sizes; use bounded binary read and discard. |
| Incorrect Unicode length | Counted characters instead of bytes for framing | Test multibyte text and strict decode after size check. |
| Missing accepted records | Bad severity classification or final batch dropped | Inspect independent expected event sequence; compare B=1 and B=4. |
| Components grow with N | Used unbounded dictionary/Counter | Assert cap every prefix, separate overflow. |
| Sum of components less than accepted | Overflow excluded or misinterpreted | Check tracked+overflow equality. |
| Stream appears slower | Different workload, tracing enabled, cache effects | Reproduce matched run with separate timing/tracing, report variation. |
| Stream peak grows like eager | Retained events, batches, exception tracebacks, debug list | Isolate allocation profile; review references, run deliberate mutant. |
| Memory test passes with mutant | Threshold insensitive, wrong mode, excluded materialization | Confirm actual measured call and same output; fix test under approval. |
| File handle still open after break | Assumed generator GC/implicit close | Use explicit close and owner context; test caller ownership. |
| Eager/stream outputs differ | Different parsing/error ordering or sorting | Compare first differing event and oracle; do not weaken test. |
| Unexpected partial output | Output started before validation or broken pipe | Build complete summary first; consumer checks exit and valid JSON. |

Debug systematically: reproduce on a small synthetic input, state expected result, inspect one boundary at a time, isolate the earliest divergence, write failing test, fix cause, rerun full suite and relevant benchmark. Preserve the failing case without exposing sensitive data. Avoid optimizing a broken implementation.

## 16. Mastery review and handoff

Answer before consulting AI or a reference solution:

1. What is the difference between a lazy generator and bounded total memory? Give two counterexamples.
2. Why is a binary `readline(L+2)` preferable to unrestricted `for line in file` for this particular contract? Trace L=8 for CRLF and an oversized record.
3. Why does the owner context matter when a generator is abandoned? What does `close()` do if the generator was already exhausted?
4. Trace the canonical fixture at K=1 and explain how it differs from K=2. Why is overflow not unique-key count or top-K?
5. Explain why `rows == accepted+rejected` alone cannot establish correct parsing.
6. Compare `tracemalloc` peak, current allocation, cumulative allocation and RSS. What does this experiment actually measure?
7. Why must the timing and allocation trials be separate and workload semantics identical?
8. Explain which evidence would disprove the claim that streaming avoids retaining every event.
9. What happens if a read fails after 50 valid lines? Why is it not a complete report with 50 accepted rows?
10. Which resource bounds apply when B and K grow? How would you extend the system for exact global component counts without promising bounded memory?

Independent assessment: implement the new bounded-batch feature variant from §10, write a fresh held-out scenario from §11 with review assistance only after attempt, then demonstrate one independently diagnosed failure and one approved small change. Explain every relevant line of code, show actual test failure before fix and passing rerun, reproduce the benchmark with approved thresholds, and defend why the implementation fits its limited local scope. A reviewer should use a new fixture or changed cap to test transfer, not replay memorized answers. Record which assistance was used; do not claim unassisted work if AI generated it. Do not mark mastery without G1–G6 evidence.

Downstream handoff: a verified toolkit may contribute bounded iteration, schema rejection, aggregate caps and benchmark methodology to Project 10 and future data engineering work. Project 09 is a separate plugin project; this file does not define its contract. Retain the exact approved revision and evidence for future reuse. Completion of this specification alone is not project completion, stage completion, formal freeze or professional production readiness.
