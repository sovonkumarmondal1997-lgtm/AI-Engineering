# Project 01 — CSV-to-JSON CLI with Malformed Record Handling

> **Discipline:** 02-Python Programming & DSA  
> **Stage:** 01-Programming & Computational Thinking  
> **Category:** C02-Practical Python and Data Processing  
> **Module:** 07-Text-Files-Structured-Data-and-CLI-Programs  
> **Directory:** Projects/  
> **File position:** 27/88 in category; 13/18 in module  
> **Level:** Beginner-to-intermediate integrated engineering project  
> **Baseline:** CPython 3.13, standard library only  
> **Estimated project effort:** 8–12 hours, including debugging, tests and independent review. Adjust to mastery, not elapsed time.

## 1. Project overview and problem statement

Build a small command-line ETL (extract, transform, load) utility named `convert_orders.py`. An upstream system exports order records as CSV. A downstream program requires a JSON array containing validated order identifiers and integer quantities. The incoming feed may contain ragged rows, invalid numbers, repeated identifiers, malformed quoting, unexpected columns or invalid encoding. The user needs to know whether processing completed, whether any records were rejected, and whether an output file is available for use.

A converter that merely replaces commas with brackets does not solve this problem. It can corrupt quoted fields, produce invalid JSON, misreport success, lose valid records, expose private data in diagnostics, or overwrite existing results. Your task is to specify, implement, test and defend the behavior of a small reliable program at every boundary. Design for a private local workspace and synthetic files, not an internet-facing upload service.

The core program must provide two policies: **strict**, where the first rejected data record terminates the batch, and **quarantine**, where an independently framed but invalid record is counted with a reason and valid records continue. In either policy, an untrustworthy parser or framing error is fatal. Quarantine here means *logical isolation and accounting*, not storage of raw rejected records. The default is strict.

The project specification, example fixtures, parser demonstrations and public acceptance tests are provided below. You must implement the converter yourself. The expected results are test oracles, not evidence that you have already implemented or passed the project. Do not copy a complete converter from an AI assistant or another source before attempting the independent tasks.

## 2. Learning objectives and engineering context

On completion you should be able to:

- Explain the difference between bytes, decoded text, physical CSV lines, logical records, field mappings and typed application objects.
- Build and validate an explicit CSV schema; reject malformed data without silently corrupting valid records.
- Use `csv.DictReader`, `strict=True`, explicit UTF-8 and newline handling, and `json.dumps` or `json.dump` for real serialization.
- Design fail-fast versus record-level recovery policies; reconcile completed-batch counts and label incomplete scans correctly.
- Resolve configuration from defaults, a config file, environment variables and CLI arguments, validating every supplied layer.
- Build portable path and resource-access boundaries and preserve the source and existing output files.
- Separate parser, domain validation, orchestration, publication and diagnostics so that each can be tested independently.
- Implement the CLI, stdout/stderr contract, severity-filtered logs and meaningful exit statuses.
- Calculate explicit input, record, output and retained-state budgets; explain why record iteration is not necessarily constant-memory streaming.
- Create reproducible test evidence, demonstrate failure recovery and independently explain and modify the implementation without AI.

A similar pattern appears in data ingestion jobs, daily inventory feeds, reconciliation tools, ML training-dataset preparation and AI inference-log preprocessing. For example, a data engineer must not silently map a missing quantity to zero: doing so changes meaning. An ML engineer must not quietly drop invalid training rows and then claim that the training set represents the full source. A predictable exit status lets a scheduler decide whether to stop downstream work, while a machine-readable result lets another tool verify batch counts. The exact schema and limits in this project are intentionally small teaching policies, not enterprise-wide standards.

## 3. Prerequisites and curriculum integration

Complete the Module 06 exception/validation/resource-management lessons and the C01 programming fundamentals first: strings, dictionaries, lists, sets, control flow, functions and terminal navigation. All twelve Module 07 lessons supply building blocks; use them as references, not as a substitute for your own design.

| Lesson | Apply it in this project |
|---|---|
| [01 — Reading and writing text files](../SC01-Text-Files-Paths-Encodings-and-Safe-File-Access/01-reading-and-writing-text-files.md) | Context-managed file handles, no truncating writes |
| [02 — pathlib and portable paths](../SC01-Text-Files-Paths-Encodings-and-Safe-File-Access/02-pathlib-and-portable-paths.md) | Stable root, path objects, platform semantics |
| [05 — Encodings and newlines](../SC01-Text-Files-Paths-Encodings-and-Safe-File-Access/05-encodings-and-newlines.md) | Byte budget, strict decode, CSV newline contract |
| [12 — Safe paths and overwrites](../SC01-Text-Files-Paths-Encodings-and-Safe-File-Access/12-safe-paths-file-overwrite-and-untrusted-input-basics.md) | Filename allowlist, link awareness, exclusive publication |
| [03 — CSV files](../SC02-Structured-Data-and-Incremental-Processing/03-csv-files.md) | DictReader, header, missing/surplus fields, quoting, duplicate policy |
| [04 — JSON and serialization](../SC02-Structured-Data-and-Incremental-Processing/04-json-and-serialization.md) | Typed output, valid array, strict JSON configuration |
| [10 — Streaming and large-file safety](../SC02-Structured-Data-and-Incremental-Processing/10-streaming-files-line-by-line-and-large-file-safety.md) | Resource budgets, incremental classification, state-growth analysis |
| [11 — JSONL and incremental records](../SC02-Structured-Data-and-Incremental-Processing/11-jsonl-and-incremental-record-processing.md) | Framing, record isolation, staged output and accounting |
| [06 — argparse](../SC03-CLI-Streams-Logging-and-Configuration/06-command-line-arguments-with-argparse.md) | Required input/output arguments, help, validation |
| [07 — Standard streams and exit codes](../SC03-CLI-Streams-Logging-and-Configuration/07-standard-streams-and-exit-codes.md) | stdout summary, stderr diagnostics, statuses 0/1/2/3 |
| [08 — Logging versus print](../SC03-CLI-Streams-Logging-and-Configuration/08-logging-versus-print.md) | Named logger, aggregate warning, no raw records |
| [09 — Environment configuration](../SC03-CLI-Streams-Logging-and-Configuration/09-environment-configuration-and-input-validation.md) | Four-layer precedence and invalid-value rejection |

This project integrates skills already taught. Module 08 owns deeper Python environment and dependency management; Module 09 owns systematic test engineering. The `unittest` and `subprocess` usage here is a small runnable verification harness with an explicit explanation; it does not require you to master the later modules first. Module 14 owns advanced standard-library tools, Module 15 advanced codecs and binary processing, Module 17 hardened secure Python coding, Module 18 deeper observability and Module 21 profiling and performance measurement. Do not add those advanced topics as mandatory project features.

### 3.1 Entry diagnostic (before coding)

Without AI, answer or demonstrate these six checks in a scratch workspace:

1. Explain why a quoted comma is not necessarily a separator and why a newline inside quotes is not necessarily a record boundary.
2. Convert `{'id': 'a', 'qty': 3}` to JSON and identify its types after decoding.
3. Explain the difference between exclusive creation (`x`) and truncation (`w`), then attempt a second exclusive creation against a synthetic marker.
4. Describe a configuration conflict where a valid CLI value overrides a valid environment value, then predict what happens if the lower-priority environment value is invalid.
5. Explain why an invalid record is different from a failure to determine record boundaries. Demonstrate that an exception exits a `with` block.
6. Given three input records with two valid ones, propose independent stdout, stderr and status contracts. Explain what information cannot be known when scanning stops early.

If any check is uncertain, return to its linked lesson and repeat a small independent variation. Keep a short prerequisite log: question, attempted answer, actual output, correction. Prerequisite readiness is demonstrated by your evidence, not by reading this checklist.

## 4. Environment, resources and safety contract

Use a local terminal, Python 3.13 (`python --version`), a text editor, and the standard library. No third-party packages, paid services, GPU, database, network connection, cloud account, elevated permissions or real order data are needed. On systems where the executable is named `python3` or `py -3.13`, substitute the interpreter consistently. Prefer an already trusted Python installation; if Module 08 environment setup has not been studied, use its prerequisite guidance rather than making unsupported reproducibility claims.

The application operates in a **private, stable working directory** owned and controlled by the learner. Create a fresh scratch directory outside the curriculum tree using your file manager or terminal. Verify the current directory before running anything. Do not use a home folder, shared upload directory, symlinked workspace, synced team folder or production dataset. Use synthetic filenames and data only. Running Python can create `__pycache__` entries; keep those in the scratch area. A shell can truncate a file before Python starts if you redirect stdout with `>`; avoid redirecting to a source or existing valuable output. The mandatory examples require no shell redirection.

Allowed standard-library tools:

| Tool | Role |
|---|---|
| `pathlib`, `os` | Construct paths, examine file types, obtain process environment |
| `csv`, `io` | Parse from a newline-aware text stream over bounded decoded data |
| `json` | Read bounded configuration and serialize typed records |
| `argparse`, `sys` | CLI arguments, process exit and stream contract |
| `logging` | Named diagnostic logger, fixed event fields |
| `tempfile` | Private staged output and fixture cleanup |
| `unittest`, `subprocess` | Independently repeatable assertions and process-level tests |

Use short synthetic examples and local scratch storage. Required input is at most 64 KiB, config at most 2 KiB, and output at most 37,002 bytes. Test one process at a time. The public harness uses a 10-second timeout per child process as a test safety bound, not a production latency target. No raw rejected data, personal information, credential values or actual API keys may appear in evidence. Use the literal fake marker `SYNTHETIC_SECRET_42` for leak tests. A successful marker test does not prove the absence of all future secret leaks.

### 4.1 Learner-owned implementation layout

Create these files only in your scratch repository. They are proposed working artifacts, not additions to the original curriculum tree or prebuilt source files.

```text
csv-json-workspace/
├── convert_orders.py        # your implementation
├── test_acceptance.py       # provided contract tests, copied from Section 15
├── test_independent.py      # your additional tests
├── orders.csv               # synthetic input for manual demonstrations
├── settings.json            # optional public configuration fixture
└── evidence/                # your transcripts, samples, decisions and test notes
```

A generated `report.json` is created only by a successful eligible run. Keep each manual scenario's output name distinct; never delete an existing report just to force a test to pass. Automated tests create a fresh temporary directory per test and remove only their own files. Do not store scratch source files next to the canonical Markdown lesson. After you attempt the project, the separately scheduled project index can record the actual workspace link and status; it is not part of this file's deliverables.

## 5. Functional and non-functional requirements

The numbered requirements are normative for the baseline assignment. Use them as a traceability index in your test report.

| ID | Functional requirement |
|---|---|
| F01 | Accept a required input CSV name, required output JSON name, optional config file and documented settings; display useful CLI help. |
| F02 | Validate recognized settings from each explicitly supplied layer, using the precedence in Section 8. No implicit `.env` loading. |
| F03 | Operate on authorized regular files in the private working directory; reject invalid names, linked input/config and linked targets. Never alter source bytes or an existing target. |
| F04 | Enforce raw input/config byte limits before decoding. Decode strict UTF-8 and reject invalid header and fatal parser failures. |
| F05 | Parse CSV through `DictReader(strict=True)` with newline-preserving text input and the fixed dialect. Validate field shape, ID, quantity and duplicates separately. |
| F06 | Strict mode terminates on first invalid record; quarantine mode accepts valid framed records and counts invalid records by reason. No silent record repair or skipping except documented blank-line handling. |
| F07 | Count logical data records, enforce the row budget (including rejects), preserve accepted order and reconcile completed scans. Fatal scans report only observed progress. |
| F08 | Serialize only accepted typed objects into a JSON array, with compact ASCII-compatible UTF-8 output and one final LF. No raw rejected records in output. |
| F09 | Stage complete output after the scan; exclusively create a new destination; attempt cleanup of a partially created output on ordinary publication failure. |
| F10 | Keep stdout machine-readable on completed conversion; diagnostics on stderr; use the status contract in Section 9. |
| F11 | Log bounded, non-sensitive operational events at an appropriate threshold without changing results or status. |
| F12 | Demonstrate correctness with real process tests, boundary cases, failure injection, source preservation and independent evidence. |

Non-functional requirements:

- **Correctness:** Deterministic ordering, exact schema, JSON parseability, no accepted duplicate IDs, no fabricated complete counts. Same input and effective settings give the same accepted array and summary fields on the supported environment. Log ordering within the single-process normal path is deterministic; timestamps are not required.
- **Reliability:** Expected input, config, path and publication failures are reported without an uncaught traceback or unintended data-file modification. Unexpected programming defects must remain discoverable; do not catch all exceptions and report success.
- **Maintainability:** Separate parsing, validation, settings, publication, reporting and orchestration into small functions with explicit inputs/outputs. Meaningful names and docstrings where contracts are not obvious; no hidden global mutable per-batch state.
- **Resource management:** At most the budgets in Section 7; explain retained input, accepted records, duplicate set and output serialization. No claim of constant memory, constant time, atomic publication or crash durability.
- **Security and privacy:** Narrow names, stable root, non-sensitive error categories, no raw payload logging, no use of `eval`, no third-party code installation or external services. This is a scoped local tool, not a security sandbox for hostile concurrent filesystems.
- **Usability:** Clear help, explicit defaults, well-defined failure statuses and safe recovery instructions. Do not require users to read implementation code to learn the input/output contract.
- **Portability and reproducibility:** Use `Path`, explicit encoding and standard-library APIs; record actual Python version, OS and commands. Test on available platforms and distinguish untested ones; use independent fresh fixtures and no cloud resources.

## 6. Input and application data contract

### 6.1 Physical format

The required source is a regular `.csv` file in the authorized working directory. It is UTF-8 without a BOM. Comma delimiter, double-quote quote character, doubled internal quote escaping and no implicit whitespace stripping. Pass `newline=''` to a text stream or `io.StringIO` used by the CSV parser. Preserve the parser's normal recognition of LF, CRLF and standalone CR record terminators. A final complete CSV record without a newline is permitted; an unterminated quoted field is fatal when the strict parser detects it. This differs intentionally from the mandatory final LF policy of the previous JSONL batch exercise. CSV record boundaries can span physical lines; `split(',')` and `splitlines()` are not parsers.

The parsed header must be exactly `['id', 'qty']`, in that order. A missing/empty header, BOM-prefixed header, reordered, duplicated, unexpected or omitted header column is fatal. Quoted header fields that parse to those exact strings are acceptable. Header-only input produces a valid empty array and zero counts. An empty file is invalid. Completely blank physical lines between data records are ignored by `DictReader`; this is a documented exception, not an uncounted invalid data record. A blank line at the header position does not satisfy the required schema. Whitespace-only rows and delimiter-only rows are not ignored. Do not apply a blanket `strip()` to the source or its fields. Quoted embedded line endings remain field data and may be rejected by the domain schema.

### 6.2 Fields and validation order

| Field | Required input | Accepted typed value | Examples of rejection |
|---|---|---|---|
| `id` | 1–16 ASCII characters; first `a`–`z`, others `a`–`z` or `0`–`9` | String unchanged, unique among accepted records | Empty, uppercase, space, comma, LF, non-ASCII, repeated accepted ID |
| `qty` | 1–4 ASCII decimal digits; no sign, spaces, underscores or decimal point | Python `int` in inclusive range 0–1000 | Empty, `-1`, `+1`, `1.5`, ` 3`, `1001`, Unicode digits |

Both fields are required. No optional business fields in this baseline; extra fields are invalid rather than silently discarded. Optional settings and config-file arguments are specified separately in Section 8. If future consumers add an optional `note` field, that is a schema change requiring a new contract and tests, not an implicit extension. An empty string is not a missing column, but it still violates these required field constraints. Leading zeros are allowed in `qty`: `0002` becomes integer 2, `0000` becomes 0. No coercion of empty, signed or fractional quantities. Python `int` alone is not a sufficient lexical validator.

Record-level reason precedence is deliberate. Select exactly one primary reason in this order so the count is deterministic when multiple fields fail:

| Order | Reason code | Meaning |
|---|---|---|
| 1 | `shape` | Missing columns (`None` value) or surplus columns (`None` key) after exact header validation |
| 2 | `id_format` | Identifier violates its lexical contract |
| 3 | `qty_format` | Quantity violates the digit/length contract |
| 4 | `qty_range` | Lexically valid quantity exceeds 1000 |
| 5 | `duplicate_id` | ID already belongs to a previously accepted record |

Add an identifier to the duplicate-tracking set only when accepting its record. An invalid earlier row does not reserve its ID. For `a,-1`, `a,3`, `a,4`, the valid `a,3` wins and the first/last rows are rejected. Strict mode stops on the first invalid row instead. Keep accepted records in input order; do not sort, deduplicate silently, or aggregate quantities across repeated IDs. A grammar error is not one of these five reasons; the parser may not know which records follow it.

`csv.DictReader` uses the first row as field names when no explicit list is supplied; access and validate `fieldnames` before iterating. For an exact two-column header, the default `restkey=None` and `restval=None` expose surplus and missing columns. `strict=True` improves error reporting for certain malformed CSV inputs; it is not a full RFC conformance validator. If the parser yields a record, still check the application contract. This project does not promise to detect every noncanonical quoting pattern, infer the producer's dialect or repair damaged framing.

### 6.3 Guided parser probe (run before implementing)

**Purpose:** Distinguish successfully parsed CSV syntax from invalid business data. **Prerequisites:** File 03, strings and dictionaries. **Difficulty:** Foundational. The following complete tiny demonstration uses only in-memory synthetic text. Predict the output before running; it is not the converter.

```python
import csv
from io import StringIO

raw = 'id,qty\r\n"a,b",3\r\n"line\r\nbreak",2\r\n"c","0002"\r\n'
with StringIO(raw, newline='') as stream:
    reader = csv.DictReader(stream, strict=True)
    print(reader.fieldnames)
    for row in reader:
        print(repr(row), reader.line_num)
```

Expected output on Python 3.13:

```text
['id', 'qty']
{'id': 'a,b', 'qty': '3'} 2
{'id': 'line\r\nbreak', 'qty': '2'} 4
{'id': 'c', 'qty': '0002'} 5
```

The parser has successfully separated all three logical rows; the first two will later fail `id_format`. The third will become `{'id': 'c', 'qty': 2}`. `line_num` is a physical line endpoint, not a logical record ordinal. Modify the input to have a missing column and then an extra column; observe the default `None` values/key. Next change the last record into an unterminated quote and observe the parser error; do not continue guessing which physical line is safe. No file changes are needed. Record actual versus predicted output and explain each difference. Acceptance: explain all three original logical rows and the error cases independently.

## 7. Resource budgets and path rules

### 7.1 Processing budgets

| Resource | Limit and meaning |
|---|---|
| CSV source size | 65,536 raw bytes inclusive; request at most 65,537 bytes from a regular binary file |
| Config source size | 2,048 raw bytes inclusive; request at most 2,049 bytes |
| Data records | Effective `row_limit`, default 100; integer 1–1000 inclusive |
| Accepted records/duplicate IDs | At most `row_limit` accepted records and set entries |
| ID/quantity lexical lengths | 16 and 4 ASCII characters respectively |
| Primary rejection categories | At most five counters; no raw rejection list |
| Serialized array | At most 37,002 bytes including final LF |
| Staged copy | Use a bounded chunk, e.g. 4,096 bytes |
| Normal log events | At most start, aggregate warning, completion; no per-row logs |

Do not use a prior file-size inspection as the sole enforcement mechanism. A size result is not proof of how many bytes will be consumed later. Under the private stable file precondition, one bounded read of a regular buffered binary file is enough for the teaching implementation; reject if it returns more than the inclusive limit. The extra byte distinguishes exact-limit files from larger files. No decode or parse happens on an oversized source. A valid byte-size boundary can contain many blank lines; those bytes count even when the parser ignores blank records. Do not pad with spaces and assume the parser treats whitespace as a blank line.

The design reads and decodes one bounded snapshot, then classifies CSV rows incrementally from that snapshot. It may keep a list of all accepted records and a set of accepted IDs. It may serialize the complete list before staging. This is a **bounded small-file design with materialized data**, not true constant-memory streaming. A file-size limit bounds possible allocation but does not establish a specific process RSS ceiling: Python objects, decoder buffers, parser allocations and interpreter overhead add memory. Avoid `list(reader)` or keeping rejected rows as a second list; they add avoidable state. Use the byte budget to bound even a pathological large field, not an arbitrary text-character count as a raw-byte proxy. You need not change the process-wide CSV field-size limit; if the configured parser rejects a field, treat that error as fatal and document the environment.

### 7.2 Names and trusted root

Only one relative filename component is accepted from the CLI for each path. Use the current working directory as the already authorized trusted root; resolve it strictly, and then join a validated name using `Path`. The root must be a directory controlled by the learner. The stem must begin with a lowercase ASCII letter, be 1–32 ASCII characters, and contain only lowercase letters, ASCII digits, `_` and `-` thereafter. Input ends with exactly `.csv`; output and optional config end with exactly `.json`. Reject Windows device stems `con`, `prn`, `aux`, `nul`, `com1`–`com9` and `lpt1`–`lpt9`. Reject absolute paths, separators (`/` and `\`), parent traversals, additional extensions, colons, spaces, uppercase and Unicode lookalikes by the same allowlist. Do not sanitize by deleting unsafe characters, since distinct names may collapse into one. Examples: `orders.csv`, `report-01.json`, `settings.json` are allowed; `../orders.csv`, `C:orders.csv`, `a/b.csv`, `con.json`, `orders.csv.csv` are not.

Reject final-component symbolic links (including dangling links) and junctions where the API detects them. Require regular input/config files and reject input/config hard-linked entries (link count other than one under the supported lab filesystem). Do not open arbitrary devices, FIFOs, or directories as files. Reject the same config and output name. Input and output extensions differ; exclusive creation also prevents replacing an existing entry through an alias under the lab's assumptions. Output need not exist, but must never overwrite a regular file, directory, link or other pre-existing entry. Exclusive creation is the enforcing operation; `exists()` checks alone cannot establish this. Handle actual I/O exceptions. Do not unlink an output entry unless your current invocation successfully created it and is cleaning up its own failed publication.

Checks against links, `Path.resolve`, `stat`, and actual access are separate operations. Another process could alter names between them. The lab requires a private stable directory with no adversarial concurrent writers, unusual mounts, or device reparse behavior; these checks are not a hardened race-free confinement system. Do not follow a resolved untrusted target as a way to bypass exclusive creation. More robust directory-handle and OS-level policies belong to Module 17. Native Windows/macOS behavior must be tested on those platforms before claiming support.

## 8. CLI and configuration contract

### 8.1 Invocation

```text
python convert_orders.py INPUT -o OUTPUT [--config SETTINGS.json]
    [--mode strict|quarantine] [--row-limit N]
    [--log-level DEBUG|INFO|WARNING|ERROR|CRITICAL]
```

This is usage notation, not a command with literal brackets or vertical bars. The real program accepts one positional input name, a required `-o`/`--output` name, and optional flags. `--help` returns status 0 and prints human-readable help on stdout without reading config/data or producing a report. Disable long-option abbreviation. Let `argparse` parse tokens rather than splitting a shell command string. Use fixed usage errors (no raw rejected token values), because argument diagnostics may otherwise echo sensitive material. You may use a small `ArgumentParser` subclass with an `error` method, as introduced in the configuration lesson. Use a separate `main(argv=None)` entry point and `sys.exit(main())` at script execution. Importing your file should not perform conversion or create files.

The assignment intentionally performs actual conversion; it does not include File 09's plan-only `dry_run` setting. It does not accept stdin (`-`) or an output `-` path in this baseline. Machine-readable stdout carries the run summary; the data array resides in the requested file. Supporting stdout as an alternate data sink would require a separate contract for partial writes and is not mandatory. No `--force` or silent overwrite flag.

### 8.2 Settings table and precedence

| Key | Built-in default | Config JSON value | Environment variable | CLI override |
|---|---|---|---|---|
| `row_limit` | `100` | Integer 1–1000, not Boolean | `ROW_LIMIT`: 1–4 ASCII digits, 1–1000 | `--row-limit N`: same lexical/range rule |
| `mode` | `strict` | String `strict` or `quarantine` | `ORDER_MODE`: exact same token | `--mode` |
| `log_level` | `INFO` | String in the five uppercase levels | `ORDER_LOG_LEVEL`: exact same token | `--log-level` |

Resolve independently per key: **defaults → config file → environment → CLI**, with the last *present and valid* supplied layer winning. Every explicitly supplied recognized value must pass validation, even if a higher-priority value overrides it. A missing key inherits the previous layer; an explicitly empty string, JSON null, invalid type or out-of-range value fails. Keep CLI default values distinguishable from absence (`None` is appropriate for these particular fields because it is never valid); do not accidentally override environment values with parser defaults. Validate integer syntax before conversion. `type(value) is int` (or an equivalent explicit Boolean exclusion) matters for JSON-native integer settings.

The optional config file is strict UTF-8 JSON without BOM, a top-level object containing only the recognized keys above. `{}` is valid. Unknown keys, duplicate members, non-finite literals, malformed JSON, invalid encoding, non-object values or invalid setting types fail. Detect duplicate members rather than allowing the standard decoder's last-member-wins default. Reject unsupported nesting through schema validation; handle parser depth errors as invalid configuration. The byte budget reduces exposure but is not proof of arbitrary hostile-parser safety. The config file is read using the same private-root and regular-file rules as input. No real secret values, arbitrary environment dump, `.env` parser, automatic config search or network retrieval.

Example `settings.json` (public synthetic configuration):

```json
{"mode":"quarantine","row_limit":20,"log_level":"WARNING"}
```

For that config, environment `ROW_LIMIT=50` and CLI `--row-limit 80`, the resolved row limit is 80; mode and log level remain quarantine and WARNING. If `ROW_LIMIT=bad`, the run fails before processing even with CLI 80. Recognized malformed `--row-limit` is a semantic configuration error (status 1); argparse-level token/choice errors (e.g. invalid `--mode`, missing `-o`, unknown flag) are usage errors (status 2). Both are nonzero. This distinction is explicit application policy, not a universal CLI convention. Invalid path names are path-validation failures (status 1).

## 9. Output, diagnostics and recovery policy

### 9.1 Data file and JSON summary

The output file contains **only** a JSON array of accepted records, each with keys `id` and `qty` in that order. Preserve input acceptance order. Serialize using the standard JSON encoder; compact separators `(',', ':')`, `ensure_ascii=True`, `allow_nan=False`, and one final LF. The permitted domain fields are ASCII, so the encoded ASCII bytes are also valid UTF-8. Do not concatenate unescaped values to construct JSON. A completed header-only input or quarantine scan with no accepted records produces `[]\n`. JSON has one enclosing array; independently dumping objects one after another does not produce that array. JSONL is an optional later extension, not interchangeable with the required output.

After successful publication, write exactly one JSON summary object followed by a line terminator to stdout (LF in the Linux examples; a text stream may translate newlines on another platform). The data file itself must always use the exact LF byte. The summary field order is not significant, but field names, types and meanings are fixed:

| Field | Meaning |
|---|---|
| `total` | Count of all data records yielded by the parser in the completed scan (excluding header and ignored blank lines) |
| `accepted` | Number of validated records in the file |
| `rejected` | Number of individually invalid data records |
| `reasons` | Object containing only observed primary reason codes and positive integer counts; empty object if none |
| `complete_scan` | Boolean `true` for a completed scan |
| `settings` | Effective non-sensitive values of `row_limit`, `mode`, `log_level` |

No filenames, rejected raw payloads, tokens or arbitrary config strings appear in the summary. Verify `total = accepted + rejected`, `sum(reasons.values()) = rejected`, array length equals accepted, IDs unique, quantities are integers in range. These are required invariants for complete scans only. Strict-mode fatal diagnostics may contain observed progress but never a completed success summary.

### 9.2 Exit status and mandatory failure diagnostics

| Status | Contract | File result | Stdout |
|---|---|---|---|
| 0 | Complete without rejected records | New valid array | JSON summary |
| 0 (help) | Help request only | No new file | Human-readable help |
| 1 | Fatal path/config/encoding/CSV/resource/I/O failure, or strict invalid row | No new published file on pre-publication failure; see publication/delivery exceptions | Empty before publication |
| 2 | CLI token/usage error | No new file | Empty |
| 3 | Quarantine completed with one or more rejected records | New valid array (possibly empty) | JSON summary |

Never treat status 3 as ordinary success merely because a file exists; a caller must intentionally accept completed-with-rejects results. Shells and schedulers often treat every nonzero code as failure. Statuses are application conventions; unexpected interpreter shutdown failures, external termination and other OS conditions can return different nonzero statuses.

For an ordinary fatal conversion error, emit a fixed stderr diagnostic independent of logging verbosity:

```text
error: CODE observed=N accepted=A rejected=R complete_scan=false
```

`CODE` is a fixed category, not an exception's raw string: `path`, `config`, `input_limit`, `encoding`, `header`, `csv_syntax`, `row_limit`, `output_exists`, `output_limit`, `io` or `strict_` followed by a primary record reason. Use `complete_scan=true` if scanning finished but serialization/staging/publication then failed. This flag reports scan completion only, not success or publication. Config/path failures before scanning report observed/accepted/rejected as zero and `complete_scan=false`. Whole-input decoding occurs before parsing, so invalid UTF-8 can report zero even when the byte file has a valid-looking prefix. Never estimate unknown remaining rows. On a row-budget failure count the extra record yielded by the parser in `observed`, but stop before classifying it: `observed` can be one greater than accepted + rejected. On a fatal CSV error count only rows previously yielded, not the uncertain malformed logical record. On strict row failure count that rejected row and stop, even if it happens to be the last physical row. The scan is incomplete because successful parser exhaustion has not been observed. A fixed usage diagnostic `error: invalid invocation` plus usage text goes to stderr for status 2. Unexpected programming errors are not intentionally disguised as valid conversion outcomes.

### 9.3 Logging and privacy

Configure a named logger, e.g. `orders`, once at CLI entry after valid configuration. Use stderr and a predictable simple formatter such as `%(levelname)s:%(name)s:%(message)s`. INFO is the default threshold. Emit INFO `started` once after settings/path validation, WARNING `rejected=N` once after successful publication if rejects occurred, and INFO `completed` once. Higher severity thresholds can suppress those events; they must not alter the data file, accounting or status. No per-record INFO/WARNING flood. Mandatory fatal diagnostics are explicit fixed stderr output even at CRITICAL threshold. This avoids suppressing failure information when operational logging is filtered. Tracebacks in development should be inspected locally with synthetic data; do not print raw exception arguments or full input/config in ordinary operator diagnostics. Avoid raw identifiers in logs, raw paths supplied by users and uncontrolled CR/LF in messages. Use parameterized logging for fixed count fields. Never claim logging is an audit-grade persistent system: destinations can fail, logs can be filtered, and stderr itself can be unavailable.

### 9.4 Safe output lifecycle and delivery exceptions

Stage the fully serialized, size-checked array in a private temporary file using `tempfile.TemporaryFile` (or an equivalently managed temporary file). Complete parsing and validation before attempting final creation. Write all bytes to the stage, reposition to the beginning, and open the final destination using `xb`. Copy bounded chunks; check for short writes or exceptions; ensure normal context exits successfully. A same-directory staging location simplifies the workspace. If opening the target fails because it already exists, do not delete it. If you successfully create it and a later write/close operation fails, attempt to remove **only the entry created by this invocation** after closing the handle. Report `error: cleanup_failed` if cleanup itself fails, and treat the run as failed. Do not claim that a file left after failed cleanup is valid. If directory/device errors prevent exclusive creation, report a fixed I/O error. On link/path validation errors report `path`. No fallback to `w`, `os.replace`, or an overwrite flag. Context managers close both the staged and target resources on normal and exceptional paths. No raw rejected records are written to disk.

A staged copy with `xb` is **not atomic publication**: another reader can observe partial output during the copy, and process termination can leave a partial destination. This lab assumes readers consume the target only after the process finishes successfully or completes with status 3; even then it does not guarantee power-loss durability. Never promise rollback across stdout and the filesystem. If publication succeeds but stdout summary delivery fails, the valid file may already exist; retain it and report `error: result_delivery_failed` if stderr remains usable, return nonzero for the ordinary handled error. An actual pipe flush or interpreter shutdown failure may produce another nonzero status. If the caller cannot verify a result, inspect the exit status and the target independently before retrying with a new name. More advanced transactional/atomic no-replace publication and durability policies are future work.

## 10. Representative workflows and expected outputs

### 10.1 Create a manual fixture safely

Only run this Python fragment from a new private scratch directory. It creates a synthetic file exclusively; it does not delete or replace any existing file. Save your independently authored converter as `convert_orders.py` in that directory. Use a new directory if the fixture name already exists.

```python
from pathlib import Path

with Path('orders.csv').open('xb') as f:
    f.write(b'id,qty\na,3\nb,-1\nc,2\n')
```

The source contains 20 raw bytes, an exact header and three logical records. Before executing a converter, predict the status, reasons and contents. For manual examples use a disposable shell with `ROW_LIMIT`, `ORDER_MODE`, and `ORDER_LOG_LEVEL` absent, or choose explicit valid settings and verify inherited values. The public tests isolate these recognized settings in their child process environments. Do not clear or print unrelated environment values.

Run your converter from the scratch directory:

```bash
python convert_orders.py orders.csv -o report.json --mode quarantine
```

Expected `report.json` bytes (one LF after the closing bracket):

```json
[{"id":"a","qty":3},{"id":"c","qty":2}]
```

Expected stdout (one JSON object, LF terminated; key order may vary):

```json
{"total":3,"accepted":2,"rejected":1,"reasons":{"qty_format":1},"complete_scan":true,"settings":{"row_limit":100,"mode":"quarantine","log_level":"INFO"}}
```

Expected stderr under the default logger format:

```text
INFO:orders:started
WARNING:orders:rejected=1
INFO:orders:completed
```

Expected exit status 3. In Bash, `echo $?` immediately after the command shows the status; PowerShell uses `$LASTEXITCODE`; `cmd.exe` uses `echo %ERRORLEVEL%` on a separate command line. The shell commands are platform-specific; the Python test harness captures status directly. Accepted ratio is 2/3 ≈ 66.67%; rejected ratio 1/3 ≈ 33.33%. The serialized compact output is 40 bytes including LF. Report counts and exact arrays, not a rounded percentage as the acceptance oracle.

Strict mode with a fresh destination:

```bash
python convert_orders.py orders.csv -o strict.json
```

Expected stdout empty; no `strict.json`; status 1. Expected stderr includes `INFO:orders:started` and:

```text
error: strict_qty_format observed=2 accepted=1 rejected=1 complete_scan=false
```

The third record is not examined by this scan. Do not report total=3 from the known fixture as if the program discovered it. `orders.csv` remains byte-identical. Retrying the successful quarantine command with `report.json` already present must fail with `output_exists` and preserve that file. The scan can complete before publication failure, so `complete_scan=true` is possible in its fatal diagnostic. Never delete the report just to change this test result.

### 10.2 Trace representative record classes

| Fixture after exact header | Quarantine result | Strict result |
|---|---|---|
| `a,0` then `b,1000` | status 0; both accepted | same |
| `a` then `b,2,extra` then `c,2` | status 3; two `shape`, accept c | status 1 on first |
| `a,-1` then `a,3` then `a,4` | status 3; `qty_format`, `duplicate_id`, accept a=3 | status 1 on first |
| `"a,b",3` then `"c","0002"` | status 3; `id_format`, accept c=2 | status 1 on first |
| Header only | status 0; `[]` | same |
| `a,3` then unterminated quoted field | status 1; no file | status 1; no file |
| Valid prefix plus invalid UTF-8 byte | status 1 before parsing | same |

The quote and multiline cases prove the parser sees logical records, not that every parsed value must be accepted by the application. In a different schema, a quoted comma or newline in a description could be valid. Here neither belongs in an ID.

## 11. Proposed architecture and component interfaces

Build the simplest design that meets the requirements. The following names are suggested boundaries, not a mandated implementation language beyond Python or a full solution. A single script is sufficient; separate modules are optional if they improve readability. Keep CLI I/O out of pure domain functions where possible.

```text
CLI tokens + recognized environment + optional config
                         |
               argument/name validation
                         |
                typed settings resolver
                         |
             bounded binary source read
                         |
                strict UTF-8 decoding
                         |
                 DictReader + header
                         |
              row validation + accounting
              /                          \
       valid typed row              invalid framed row
       accept, retain ID            strict stop OR count reject
              \                          /
                  successful exhaustion
                         |
                  JSON serialization
                         |
                 temporary stage + xb
                         |
                 publish and summarize
                         |
                  stdout JSON + status

     fixed stderr diagnostics and bounded logging across stages
```

| Component | Suggested interface | Responsibility / non-responsibility |
|---|---|---|
| CLI parser | `build_parser()` | Token contract, help and usage failure; does not open data |
| Path policy | `candidate(root, name, suffix, existing)` | Validate simple component and entry kind; not race-proof authorization |
| Settings resolver | `resolve_config(args, root, env)` | Optional config load, type/range check, precedence; no arbitrary environment export |
| Bounded read | `read_bounded(path, limit)` | Own and close file handle; enforce byte ceiling before decode |
| Row validation | `validate_row(row, seen_ids)` | Return typed record or reason; no printing, no set mutation on reject |
| Batch processor | `parse_orders(raw, settings, progress)` | Decode, header check, logical row iteration, first-valid duplicate rule and fatal/complete state |
| Serializer/publisher | `publish(root, output, records)` | Produce valid bounded JSON, stage and exclusively create target, clean own partial output |
| Orchestrator | `main(argv=None)` | Glue components, choose diagnostics/status, configure logging once, write summary after publication |

Use dictionaries/lists/sets first; a class or dataclass is not required. If your functions return custom errors or data classes, keep the contract equally explicit and tested. Pass progress state into the batch processor or return a structured fatal result so that observed counts remain available after an exception. Use specific exceptions for anticipated failures (`csv.Error`, `UnicodeDecodeError`, `json.JSONDecodeError`, `OSError`, domain validation failure). Wrap only at appropriate boundaries. A blanket `except Exception: continue` can discard valid records or hide a programming bug; `assert` must not be your only untrusted-input validation because optimized execution can remove assertions.

### 11.1 State and invariants

Initial state: observed=accepted=rejected=0, empty reason map, empty accepted list and duplicate set, complete_scan=false. After each classified record, observed equals accepted+rejected, and the reason sum equals rejected. If an extra row violates the record budget, observed includes it but it is unclassified. If parser/encoding failure terminates processing, only known counts are reported. Add an ID and typed object together after all validations succeed. When the parser naturally exhausts under the row budget, set complete_scan=true. Never set it at the beginning or based on physical line count. For strict mode, first rejection aborts the batch; for quarantine, the reason map tracks the rejection and processing resumes only when framing remains trustworthy. Staging is allowed only after successful scan exhaustion. Return successful status only after publication and summary delivery succeed in the ordinary path.

Failure boundaries:

1. Invocation/help: no input access.
2. Path and settings: no conversion or output creation.
3. Decode, header and parser: no publication on fatal failure.
4. Domain validation: record-level recovery only in quarantine.
5. Serialization and staging: no final target opened yet.
6. Exclusive creation/copy/close: never delete a pre-existing target; clean only own partial result if possible.
7. Summary delivery: file may already exist; do not claim rollback.

These boundaries give you a principled place to test behavior, rather than mixing `try/except` blocks throughout the program without a contract.

## 12. Step-by-step implementation milestones

Use progressive independence: do the small guided probes first, then implement each milestone without looking at a full reference solution. Maintain a change log and rerun earlier tests as each feature is added. A skeleton may raise `NotImplementedError` until a function is completed; do not mistake a placeholder for a passing implementation.

| Milestone | Learner implementation target | Evidence before moving on |
|---|---|---|
| M1 — Contract and startup | Write the interface and settings/filename table in your own words; implement parser and pure validators | Help, invalid invocation, settings precedence, missing/invalid values |
| M2 — Parsing | Read bounded bytes, decode strictly, use real `DictReader`, validate header | Parser probe, quoted/multiline/ragged cases, fatal broken quote |
| M3 — Validation/accounting | Implement field shape/type/range, duplicate tracking, strict/quarantine and row limit | Trace five reason categories, verify first-valid duplicate policy and complete/incomplete counts |
| M4 — Serialization/publication | Serialize the list, stage, copy using exclusive creation and cleanup | Exact JSON bytes, existing target marker preserved, injected failure |
| M5 — Operator contract | Wire `main`, fixed diagnostics, logging, stdout and status | Both modes run as separate processes, help does not read input, secret marker absent |
| M6 — Acceptance and remediation | Run provided harness, add independent tests and negative/boundary checks | Real normal/optimized transcripts, failure reproduction and corrected regression |
| M7 — Independent defense | Explain invariants, trade-offs and modify one requirement without AI | New test, independent patch and defense notes; restore baseline or isolate variant |

Milestone hints (use only when stuck):

- Level 1: Identify the boundary that knows enough to reject the data. Do not use a later JSON serialization exception to decide that the input schema was wrong.
- Level 2: Separate a pure validator from the caller that mutates the accepted-ID set. Track an explicit reason instead of using truthiness of the quantity (`0` is valid).
- Level 3: Sketch progress updates on paper for one accepted, one rejected, and one extra row over the budget. Decide whether the next iteration proves EOF before setting completion.
- Level 4: Split staging and copying into separate functions. Test copy failure after a small write. Only set a cleanup-ownership flag after exclusive creation succeeds; close the file before attempting cleanup.
- Level 5: Run the CLI with a child process and inspect returncode/stdout/stderr separately. Parse the summary and compare to independently written expected objects, not to results calculated by the implementation under test.

Do not implement all milestones in a single opaque function. No required dependency installation, service orchestration, asynchronous workers, databases, distributed processing, pandas or infrastructure deployment. Optional improvements belong after baseline acceptance and must not silently change it.

## 13. Guided implementation activities

All three activities use Python 3.13 and standard library, in the private workspace described in Section 4. Their examples are limited to components or data traces rather than a complete converter. Each must produce your own small program or notes, with actual output and the specified negative test. Inspect the original lesson if a prerequisite is missing; preserve the synthetic source and clean only your own temporary artifacts.

### G1 — Contract-first validation and trace

**Level:** Beginner-to-intermediate. **Purpose:** Apply File 03 and Module 06 boundary validation to known mappings before connecting a parser. **Problem:** Build a pure row validator for the five primary reason codes, accepting only the schema in Section 6. Inputs are mappings produced by `DictReader` after exact header validation and a set of previously accepted IDs; outputs are either a typed object or one fixed reason. Required tools: dictionaries, strings, sets and explicit comparisons; use a regex fullmatch if comfortable, or direct ASCII membership tests.

Start by hand-tracing these inputs with `seen={'a'}`:

| Input mapping | Expected outcome |
|---|---|
| `{'id':'b','qty':'0000'}` | valid b, integer 0 |
| `{'id':'b','qty':'1000'}` | valid b, integer 1000 |
| `{'id':'A','qty':'-1'}` | `id_format` (first applicable reason) |
| `{'id':'a','qty':'1001'}` | `qty_range` before duplicate check |
| `{'id':'a','qty':'4'}` | `duplicate_id` |
| `{'id':'b','qty':None}` | `shape` |

For this isolated trace the set does not change between rows. Implement and test the pure function, then connect a caller that inserts only accepted IDs. Add a Unicode-digit quantity and an extra `None` key. Test the valid boundaries and multiple-failure precedence. Use no file I/O and no secrets. Hints: missing and empty are different; `0` is a valid integer; validate syntax before calling `int`; short-circuit length before indexing. Complexity: O(length of field strings) to inspect them, then typical average O(1) set lookup; the accepted IDs are bounded by the batch budget. Debug with `repr` only for these synthetic values. Evidence: unit test output, trace table and a statement that the pure validator did not mutate `seen`. Acceptance: all six rows plus your own two negative cases produce their expected result and only accepted rows enter the set. Explain why an invalid ID cannot poison duplicate tracking.

### G2 — Configuration conflict and process behavior

**Level:** Intermediate. **Purpose:** Combine Files 06, 07 and 09. **Problem:** Build a settings resolver and a parser with required names, optional flags, help and safe error messages. Use the three-setting schema, private `settings.json` fixture and controlled environment mapping. Return a typed mapping to the caller; do not print an arbitrary environment. Avoid adding actual data access to the pure resolver tests until the schema is correct.

Predict these row-limit combinations, treating absent sources as absent rather than empty:

| Config | Environment | CLI | Expected |
|---|---|---|---|
| absent | absent | absent | 100 |
| 20 | absent | absent | 20 |
| absent | 50 | absent | 50 |
| absent | absent | 80 | 80 |
| 20 | 50 | absent | 50 |
| 20 | absent | 80 | 80 |
| absent | 50 | 80 | 80 |
| 20 | 50 | 80 | 80 |
| 20 | empty string | 80 | fatal config |
| false | 50 | 80 | fatal config |

Implement the tests against your resolver, then validate the corresponding process-level behavior using the final CLI. Normal inputs must produce typed values and correct priority; boundary 1 and 1000 accepted; 0, 1001, malformed, unknown/duplicate key and Boolean rejected. A malformed lower layer must not become valid after overriding. `--help` must not depend on configuration validity. Test an invalid argument token containing the fake secret marker; expect no marker in stdout/stderr. Use `subprocess.run` with a list of tokens and an explicit child environment in a temporary directory, not a shell string containing arbitrary values. Time/space are bounded by the small config file and three recognized settings. Hints: preserve presence separately from truthiness; use `None` as absence only for CLI fields whose domain excludes None; inspect exact return codes and separate captured streams. Cleanup only the temporary fixture. Evidence: eight-case precedence table, negative tests, help and status transcript. Acceptance: all cases and secret test pass. Explain why default parser arguments can accidentally override environment values.

### G3 — Exclusive publication and controlled failure

**Level:** Intermediate. **Purpose:** Apply File 12 and Module 06 resource lifetime to a component, before connecting the parser. **Problem:** Given the already validated records `a=3, c=2`, implement your publisher in a temporary directory. It must create a compact JSON array, stage complete bytes and create a new output exclusively. Output is the 40-byte sample array; existing targets retain their original marker. Use `json`, `pathlib`, `tempfile`, context managers and a small copy helper.

Follow the lifecycle in Section 9.4. Test a normal publish, a second attempt against the same name, empty records (`[]\n`) and an injected `OSError` after a short write. For the last case, call your copy helper with a deliberate failure callback or use a small test double limited to that write operation; do not disable validation or replace the entire publisher with a mock. Record which real file entry was created and which was removed. If actual permission failures are easy to reproduce safely as an unprivileged user, add a separate synthetic test; do not run as administrator or modify system permissions. Simulated I/O failures must be labelled simulated. Complexity: copying S bytes takes O(S) time and bounded per-copy buffer, but the full serialized payload and accepted list can still be retained. Hints: use `xb` to enforce no overwrite, not `exists()` followed by `wb`; set ownership only after successful open; catch expected I/O errors outside the file context to clean closed handles; stage context should also close. Evidence: exact byte assertion, source and sentinel preservation, failure and cleanup transcript. Acceptance: new output valid, no truncation on second call, partial output removed after injected failure, no unrelated files altered. Explain why the method is not crash-atomic.

## 14. Independent implementation tasks

Complete all three independently after the guided probes. These are not optional stretch goals. You may use official API documentation and your own notes; do not request or copy complete solutions. Record assistance separately if later used for review. Use the fixed environment, input/output schema, budgets, safety and cleanup contract from Sections 4–9 for each task. They deliberately require integration rather than providing a solved program.

### I1 — End-to-end strict converter

**Level:** Intermediate. **Objective:** Implement a fully working baseline CLI for clean data and fail-fast invalid records. **Prerequisites:** G1–G3, Module 06 and all Module 07 core lessons. Build the parser, path/settings checks, bounded read, strict decoder, CSV header validation, row loop, duplicate set, JSON publisher and status/reporting. Use `id,qty\na,0\nb,1000\n` as the first manual fixture and the roadmap sample as the negative case. Expect two valid typed records and status 0 for the first; on the second, status 1, observed=2, accepted=1, rejected=1 and no new target. Test header-only, missing source, invalid header, malformed grammar, existing output and invalid invocation. Capture source bytes before/after; do not print sensitive or arbitrary environment values. Hint: return no final output until successful exhaustion, and make the publisher independent of the parser. Explain memory state and why failures after an accepted prefix do not permit a partial report. Evidence: working script, test transcript and bug log. Acceptance: specified strict cases pass in normal and optimized mode and the source/target safety invariants hold.

### I2 — Quarantine, limits and reconciliation

**Level:** Intermediate. **Objective:** Extend I1 to recover only from independently framed invalid rows. Keep strict as default. Implement one reason per reject, first-valid duplicate policy, bounded reason counters and complete/incomplete scan accounting. For the roadmap fixture produce exactly the output/summary in Section 10; for the quoted multiline probe produce one accepted c=2 and two id_format rejects. Include ragged rows, duplicate after invalid first occurrence, all-rejected scan, exact byte limit and one byte over, exact row count and one row over, including rejects. Use a generated bounded synthetic file; no large downloads or uncontrolled loops. Hints: count yielded rows rather than physical lines; never retry parsing after `csv.Error`; count the extra row that triggers row-limit failure as observed but unclassified. Verify actual accepted arrays, not merely counts, and preserve input order. Evidence: reconciliation table, reason oracle, process tests and size calculation. Acceptance: every valid record in the expected accepted list is preserved, no invalid record leaks, fatal errors publish nothing, and all counts match. Explain why the small-file version is not constant-memory streaming.

### I3 — Operational reliability and independent regression

**Level:** Intermediate. **Objective:** Complete the operator-facing contract and attack your own implementation with controlled negative tests. Verify precedence, invalid lower layer, log-level filtering, fake secret omission, no-overwrite and partial-output cleanup. Test at least one actual symlink if supported without privilege escalation, plus a denied invalid filename; explicitly record if link creation is unavailable. Use fresh private directories for all link tests and only synthetic targets inside them. Exercise the error path after a staged copy begins using your test seam. Independently author at least ten tests not already supplied, from the matrix in Section 16, including actual maximum output and config size boundaries. Do not change the baseline requirements to make tests pass. Hints: compare file bytes and test directory inventory; capture stderr independently; a quiet logger does not mean a successful run; do not remove an existing target on failed `xb`. Evidence: independent test file, test transcript, two deliberately broken code variants detected by tests, restore and regression transcript. Acceptance: original and restored suite pass, both intentional defects detected, cleanup limitations and untested platforms honestly recorded. Explain at least one trade-off you chose and one safety property your tests do not prove.

## 15. Public executable acceptance harness

This is a contract test suite, not an implementation or a hidden solution. Copy the Python block below into your learner-owned `test_acceptance.py` beside your own `convert_orders.py`. The test cases launch the actual CLI in a fresh temporary directory, supply bytes and explicit argument tokens, capture stdout/stderr and the process status, then compare the file and summary against independent expected values. A failed test is information; do not change the expected values to fit an incorrect converter. If the implementation does not exist or has not reached the required milestone, failures are expected.

`setUp` runs before each test; `addCleanup` registers temporary-directory cleanup. `subprocess.run` uses `sys.executable` (the current Python interpreter), a token list without shell interpretation, and a bounded timeout. In optimized mode the harness explicitly forwards `-O` to child processes. `check=False` lets the test inspect an expected nonzero return code instead of raising automatically. `capture_output=True` keeps stdout and stderr separate. Assertions compare data to independent expectations; they are test assertions, not application input validation. Do not use a mocked subprocess to claim the CLI really ran.

```python
"""Black-box contract tests. Place next to learner's convert_orders.py."""
import json
import os
from pathlib import Path
import subprocess
import sys
import tempfile
import unittest

SCRIPT = Path(__file__).resolve().with_name('convert_orders.py')
ENV_KEYS = ('ROW_LIMIT', 'ORDER_MODE', 'ORDER_LOG_LEVEL')

class ContractTests(unittest.TestCase):
    def setUp(self):
        self.tmp = tempfile.TemporaryDirectory()
        self.addCleanup(self.tmp.cleanup)
        self.root = Path(self.tmp.name)
        self.src = self.root / 'orders.csv'
        self.out = self.root / 'report.json'
        self.raw = b'id,qty\na,3\nb,-1\nc,2\n'
        self.src.write_bytes(self.raw)

    def run_cli(self, *extra, env=None, input_name='orders.csv', output_name='report.json'):
        clean = os.environ.copy()
        for key in ENV_KEYS:
            clean.pop(key, None)
        clean.update(env or {})
        command = [sys.executable]
        if sys.flags.optimize:
            command.append('-O')
        command += [str(SCRIPT), input_name, '-o', output_name, *extra]
        return subprocess.run(command, cwd=self.root, env=clean,
                              capture_output=True, timeout=10, check=False)

    def fixture(self, raw):
        self.raw = raw
        self.src.write_bytes(raw)

    def success(self, p, status, records, rejected, reasons):
        self.assertEqual(p.returncode, status, p.stderr)
        summary = json.loads(p.stdout)
        self.assertEqual(summary['total'], len(records) + rejected)
        self.assertEqual(summary['accepted'], len(records))
        self.assertEqual(summary['rejected'], rejected)
        self.assertEqual(summary['reasons'], reasons)
        self.assertIs(summary['complete_scan'], True)
        expected = (json.dumps(records, ensure_ascii=True, allow_nan=False,
                               separators=(',', ':')) + '\n').encode('ascii')
        self.assertEqual(self.out.read_bytes(), expected)
        self.assertEqual(self.src.read_bytes(), self.raw)
        return summary

    def failure(self, p, code):
        self.assertEqual(p.returncode, 1, p.stderr)
        self.assertEqual(p.stdout, b'')
        self.assertIn(f'error: {code} '.encode(), p.stderr)
        self.assertFalse(self.out.exists())
        self.assertEqual(self.src.read_bytes(), self.raw)

    def test_quarantine(self):
        self.success(self.run_cli('--mode','quarantine'), 3,
                     [{'id':'a','qty':3},{'id':'c','qty':2}], 1, {'qty_format':1})

    def test_strict(self):
        p = self.run_cli()
        self.failure(p, 'strict_qty_format')
        self.assertIn(b'observed=2 accepted=1 rejected=1 complete_scan=false', p.stderr)

    def test_zero_and_maximum(self):
        self.fixture(b'id,qty\na,0000\nb,1000\n')
        self.success(self.run_cli(), 0, [{'id':'a','qty':0},{'id':'b','qty':1000}],0,{})

    def test_header_only(self):
        self.fixture(b'id,qty\n')
        self.success(self.run_cli(), 0, [], 0, {})

    def test_ragged(self):
        self.fixture(b'id,qty\na\nb,3,extra\nc,2\n')
        self.success(self.run_cli('--mode','quarantine'),3,[{'id':'c','qty':2}],2,{'shape':2})

    def test_quoted_records(self):
        self.fixture(b'id,qty\r\n"a,b",3\r\n"line\r\nbreak",2\r\n"c","0002"\r\n')
        self.success(self.run_cli('--mode','quarantine'),3,[{'id':'c','qty':2}],2,{'id_format':2})

    def test_duplicate_first_valid(self):
        self.fixture(b'id,qty\na,-1\na,3\na,4\n')
        self.success(self.run_cli('--mode','quarantine'),3,[{'id':'a','qty':3}],2,{'qty_format':1,'duplicate_id':1})

    def test_bad_grammar(self):
        self.fixture(b'id,qty\na,3\nb,"2\nc,4\n')
        p=self.run_cli('--mode','quarantine')
        self.failure(p,'csv_syntax')
        self.assertIn(b'observed=1 accepted=1 rejected=0 complete_scan=false',p.stderr)

    def test_existing_output(self):
        self.fixture(b'id,qty\na,3\n')
        self.out.write_bytes(b'KEEP')
        p=self.run_cli()
        self.assertEqual(p.returncode,1)
        self.assertEqual(p.stdout,b'')
        self.assertIn(b'error: output_exists ',p.stderr)
        self.assertEqual(self.out.read_bytes(),b'KEEP')
        self.assertEqual(self.src.read_bytes(),self.raw)

    def test_row_limit(self):
        p=self.run_cli('--row-limit','1','--mode','quarantine')
        self.failure(p,'row_limit')
        self.assertIn(b'observed=2 accepted=1 rejected=0 complete_scan=false',p.stderr)

    def test_precedence(self):
        (self.root/'settings.json').write_text('{"mode":"quarantine","row_limit":1}',encoding='utf-8')
        s=self.success(self.run_cli('--config','settings.json','--row-limit','3',env={'ROW_LIMIT':'2'}),3,
                       [{'id':'a','qty':3},{'id':'c','qty':2}],1,{'qty_format':1})
        self.assertEqual(s['settings'],{'mode':'quarantine','row_limit':3,'log_level':'INFO'})

    def test_invalid_lower_layer_and_secret(self):
        p=self.run_cli('--row-limit','3',env={'ROW_LIMIT':'SYNTHETIC_SECRET_42'})
        self.failure(p,'config')
        self.assertNotIn(b'SYNTHETIC_SECRET_42',p.stderr+p.stdout)

    def test_usage(self):
        p=self.run_cli('--mode','SYNTHETIC_SECRET_42')
        self.assertEqual(p.returncode,2)
        self.assertEqual(p.stdout,b'')
        self.assertNotIn(b'SYNTHETIC_SECRET_42',p.stderr)
        self.assertFalse(self.out.exists())

    def test_invalid_utf8(self):
        self.fixture(b'id,qty\na,3\nb,\xff\n')
        self.failure(self.run_cli('--mode','quarantine'),'encoding')

    def test_max_input_and_overflow(self):
        prefix=b'id,qty\na,3\n'
        self.fixture(prefix+b'\n'*(65536-len(prefix)))
        self.success(self.run_cli(),0,[{'id':'a','qty':3}],0,{})
        self.out.unlink()  # Only the output created by this test in its private directory.
        self.fixture(self.raw+b'\n')
        self.failure(self.run_cli(),'input_limit')

if __name__=='__main__':
    unittest.main()
```

From your private working repository containing the two scripts, execute:

```bash
python -m unittest -v test_acceptance
python -O -m unittest -v test_acceptance
```

Expected acceptance condition: all 15 test methods complete and report `OK` in each mode. The exact elapsed time is not a learning requirement. These tests are public and deliberately incomplete; passing them is necessary but not sufficient. If a subprocess test times out, examine the code for a blocking read, accidental recursion, or missing loop termination. A timeout is a failed verification, not a pass. If your platform is unusually slow, record the reason, inspect the test, and adjust a documented timeout only with a justified safety policy; do not delete the boundary tests.

The provided harness checks the roadmap sample, strict stop, zero/max, empty array, ragged and quoted records, duplicate handling, fatal grammar, existing target, row limit, config precedence, invalid lower layer, usage error, UTF-8 and both sides of the byte boundary. It does not assert every safety property. For example, a test may verify an absent output after a failure but not inspect a temporary file that was leaked elsewhere. Your independent tests must address gaps.

## 16. Independent verification matrix

Use this table as the minimum coverage plan for baseline acceptance. Some rows are covered by the public harness; others require your own tests. Write at least ten additional executable test cases, including the starred cases; add more if one test covers several scenarios or if a required matrix row is still unverified. A case may use a pure function, process test, or controlled fault injection appropriate to its boundary. For each row, record test ID, exact fixture or generation rule, command, actual result, status, output/cleanup checks and limitations. Never copy a real dataset to test an error path.

| ID | Scenario | Expected result / evidence |
|---|---|---|
| T01 | Roadmap fixture in quarantine | Status 3, exact two-record array, reasons `qty_format:1`, 3=2+1 |
| T02 | Same fixture strict | Status 1, incomplete scan, observed 2, no new output |
| T03 | Header-only / no records | Status 0, empty array, zero counts |
| T04 | Zero / 1000 / leading zeros | Integer outputs preserve 0 and 1000 |
| T05 | Ragged missing, extra, delimiter-only | `shape` where fields missing/extra, domain reason for two empty fields; no silent data loss |
| T06 | Quoted comma and multiline plus valid quoted quantity | Parser yields three logical rows, two `id_format` rejects, c=2 accepted |
| T07 | Repeated accepted ID, invalid earlier ID occurrence | First valid occurrence wins; reject duplicates |
| T08 | Unterminated quoted record after valid prefix | `csv_syntax`, incomplete, observed prefix only, no file |
| T09 | Invalid UTF-8 after valid-looking prefix | Fatal `encoding` before any row classified |
| T10 | Existing output sentinel | Nonzero, original bytes preserved, no unlink |
| T11 | Exact byte limit and +1 | 65,536 bytes accepted if otherwise valid, 65,537 rejected before decode |
| T12 | Row limit exact and +1 including rejects | Exact limit complete; +1 fatal, observed=limit+1, extra unclassified |
| T13 | Valid config/env/CLI conflicts | All eight presence combinations and each setting tested |
| T14 | Invalid lower setting overridden by valid CLI | Still fatal, no output, fake marker omitted |
| T15 | Missing required option / unknown flag / invalid choice | Status 2, usage and fixed diagnostic, no raw token |
| T16 ★ | Wrong/empty/duplicate/reordered header, BOM | Fatal header before row classification |
| T17 ★ | Blank lines and final complete row without a newline | Blank lines ignored, final complete row accepted |
| T18 ★ | All records invalid in quarantine | Status 3, valid `[]`, total=rejected, fixed reason counts |
| T19 ★ | Quantity `1001`, `1.5`, `+1`, Unicode digits, ID boundaries | Correct primary reason; no undocumented coercion |
| T20 ★ | Maximum 1000 unique 16-char IDs, qty 1000 | Status 0, exact 37,002 output bytes, 1000 typed records |
| T21 ★ | Config exactly 2048 and 2049 bytes | Valid padded object accepted at exact limit; +1 fatal |
| T22 ★ | Config duplicate key, unknown key, Boolean limit, null, NaN, wrong root | Fatal `config` without raw values |
| T23 ★ | Invalid filenames, source/config directory, missing source | Fatal, no arbitrary access or output |
| T24 ★ | Actual symlink/dangling target and hard-linked input if supported | Reject; sentinel link and target unchanged; record any unsupported tests |
| T25 ★ | Config filename equals output | Fatal path validation, config bytes preserved |
| T26 ★ | Injected output write failure after partial copy | Nonzero, own partial target cleaned; no unrelated deletions |
| T27 ★ | All five log thresholds and rejected synthetic secret marker | Same output/status; warning visible only DEBUG/INFO/WARNING, marker absent everywhere |
| T28 ★ | Help with malformed inherited recognized environment | Status 0 help, no conversion, no file |
| T29 | Injected failed cleanup | Nonzero and fixed `cleanup_failed`; document remaining own partial file and recover safely |
| T30 | Injected stdout failure after successful publication | Nonzero, complete report retained, fixed delivery diagnostic if stderr usable |
| T31 | Import without running CLI | No conversion, output, logging configuration or new data file on import |
| T32 | Unexpected logic bug in pure validator | Test fails visibly; not swallowed as a successful reject |

For T20, generate identifiers `a` followed by a fifteen-digit zero-padded integer for 0 through 999, each with quantity 1000. Each record is 22 input bytes including LF (16 ID + comma + four digits + LF). Header `id,qty\n` is seven bytes, so the source is 22,007 bytes, inside the byte budget. The output calculation is in Section 17. Use `--row-limit 1000`. For T21 use a valid config JSON object followed by ASCII spaces; trailing JSON whitespace is permitted and counts toward raw bytes. Test 2048 and 2049 separately in fresh directories, not by modifying an existing target. For T24, link only to synthetic targets inside the same private scratch directory. Link creation may be unsupported or require privileges; skip with a documented reason instead of changing privileges. A skipped check is not passed. For T26/T29/T30 use an explicit test seam or scoped fault injection; label the result simulated, and distinguish it from actual disk-full/permission/pipe behavior. Reproduce ordinary success with real file I/O as well.

### 16.1 Reconciliation oracle

Write an independent test oracle based on explicitly enumerated expected objects for several short sequences of records. For a sequence of three valid records with distinct IDs, expected list equals those records in order. For a sequence containing repeats, reason priority and first-valid behavior determine the expected list. Do not calculate expected results by calling `validate_row` or `parse_orders` from the implementation being tested. Generate a small collection of known-good and known-invalid cases and compare exact JSON arrays, types, counts, and reasons. Include an invalid record between two valid records to detect accidental loss of subsequent valid rows. Independently inspect the serialized output with `json.loads`; equality of JSON objects alone can hide Boolean/int confusion (`True == 1` in Python), so check exact types or exact bytes.

### 16.2 Deliberate defect detection and regression

In a disposable copy or isolated branch of your own implementation, introduce at least two deliberate defects, one affecting data correctness and one affecting safety. Examples: omit the duplicate-ID check; use `wb` instead of `xb`; disable strict parsing; exclude rejected rows from the budget. Run only against synthetic fixtures in a fresh temporary workspace. Identify the test that fails for each change, why it fails, and whether it fails for the intended reason (not merely import/syntax failure). Restore the correct code and rerun the public and independent suites. A test that still passes after the defect is evidence of a test gap. Strengthen it and recheck. Do not run destructive variants against valuable files, delete tests, replace real integration with excessive mocking, or tune expected outputs to the defective result. Record original and restored versions (hash or version-control identifier if already studied) and actual transcripts. This is a small mutation-testing exercise, not a claim of full coverage.

## 17. Correctness, complexity, performance and engineering trade-offs

Let B be input bytes (B ≤ 65,536), C configuration bytes (C ≤ 2,048), N yielded/classified records (N ≤ 1000 on completed runs), A accepted records, U distinct accepted IDs (U=A), and S output bytes. The program reads and decodes O(B) bytes, parses O(B) text, validates record field lengths and performs set membership with typical average-case O(1) per lookup, and serializes/copies O(S) bytes. A reasonable expected time model is O(B + C + N + S), with actual parser, hashing, OS I/O, string and allocation costs. Do not present a worst-case hash guarantee or exact wall-time measurement from this analysis. The byte budget also bounds physical lines and raw field lengths. A parser error can terminate early; full byte reading/decoding still happens first in this implementation.

Peak auxiliary state includes the byte snapshot, decoded text and parser buffers, accepted record objects/list O(A), accepted-ID set O(U), reason counters (five fixed categories), complete serialized output O(S), and temporary copy buffer. Treat the overall model as O(B + C + A + U + S) with additional interpreter and library overhead. Multiple representations may coexist. It is bounded by explicit lab constraints, but memory grows with the data retained up to those constraints. Do not advertise constant memory or a numeric RSS maximum. Temporary storage may hold up to S bytes in staging and S in final output during copying (74,004 payload bytes at maximum), plus metadata/filesystem overhead and original source/config files. No paid resources are needed. Time/memory profiling and larger-scale performance evaluation belong to Module 21.

### 17.1 Derive the maximum compact JSON output

A single maximum-length record serializes as:

```json
{"id":"aaaaaaaaaaaaaaaa","qty":1000}
```

This is 36 ASCII bytes: fixed syntax plus sixteen ID characters and four quantity digits. With N ≥ 1 accepted records, the array uses two bracket bytes, N−1 comma bytes, 36N maximum record bytes and one LF. Thus maximum S = 36N + (N−1) + 2 + 1 = 37N + 2. At N=1000 this is 37,002 bytes. With zero accepted records `[]\n` is three bytes. The maximum is achievable because there are more than 1000 permitted unique 16-character identifiers. The test in T20 makes it attainable, not merely a hypothetical loose bound. Verify with real serialized bytes; do not count displayed indentation or the source file's bytes as output bytes.

The bound depends on the exact schema, encoder options and maximum record count. If you allow a free-text field, escaping or non-ASCII content can expand the encoded bytes. Recalculate before increasing any limit. Even though this bound follows from validated state, enforce a defensive serialized-output byte check before publication and test the boundary. A larger output budget alone does not justify a larger input/row budget.

### 17.2 Alternatives and decisions

| Decision | Why selected now | Trade-off / future alternative |
|---|---|---|
| Bounded snapshot + incremental row loop | Simple byte enforcement, decode before parsing, testable failure boundary | Retains the whole small source; large files need bounded decoding and logical CSV framing |
| In-memory accepted list and ID set | Clear order, first-valid uniqueness and simple JSON array | Retains O(A) state; incremental staged JSON array could avoid list, but exact duplicate detection still retains IDs or needs disk-backed index |
| One fixed primary reason | Deterministic reconciliation and bounded metrics | Does not expose every error in a row; multi-reason reports need separate accounting semantics |
| Strict default, explicit quarantine | Avoids unintended partial-quality data | Quarantine requires downstream acceptance of status 3 and rejected-data policy |
| Strict parse grammar errors fatal | Prevents guessing lost CSV boundaries | Cannot recover later good records without a trusted framing scheme |
| Exclusive staged copy | No overwrite, portable learning API | Not atomic/crash-durable; alternative same-filesystem no-replace strategy needs review and native tests |
| Fixed stderr diagnostics + named logger | Keeps stdout machine-readable and avoids raw data | Less detail for production incident diagnosis; use safe correlation fields and reviewed observability later |
| Validate every config layer | Detect malformed deployment settings early | Stricter than winner-only validation; document policy so operators can remediate |

A streaming JSONL variant may be designed after baseline acceptance, but a JSONL file is not the required JSON array. A true large-file CSV design must handle quoted multiline fields, decoder boundaries, parser limits, bounded per-record state and total budgets, plus exact duplicate policy. Do not split CSV by LF or assume a generator alone solves memory growth. A database-backed index, secure upload sandbox, parallel processing, automated deployment and distributed ETL are outside this module's required scope.

## 18. Troubleshooting, security and operational documentation

| Symptom | Investigation and safe correction |
|---|---|
| `--help` runs conversion | Move side effects after argument parsing; guard script entry. Test help with invalid inherited config. |
| Unexpected config overrides | Inspect typed effective settings only; distinguish absent options from defaults. Test each layer independently. |
| Header rejected unexpectedly | Inspect synthetic fixture bytes, BOM, parsed fieldnames and dialect; fix producer fixture rather than silently stripping header. |
| Quoted rows split incorrectly | Use `DictReader` on newline-aware stream, not manual split. Reproduce G1/parser probe. |
| Row with zero rejected | Do not use truthiness to check valid quantity; distinguish missing from 0. |
| Invalid earlier row causes duplicate reject | Insert ID only after all validation succeeds. Reproduce `a,-1; a,3; a,4` using line breaks. |
| Quarantine loses later good rows | Test valid-invalid-valid sequence; check that invalid domain record continues only after stable framing. |
| Complete counts incorrect | Verify header/blank policy, row limit and strict-stop transitions; do not count physical lines. |
| Output not parseable | Inspect exact bytes and one final LF; use JSON encoder, not manual string concatenation. |
| Output overwritten | Stop using implementation on data; reproduce on sentinel in a disposable directory and enforce `xb`. |
| Fatal run leaves partial target | Identify whether current invocation owned it, check cleanup after close, record failure. Never remove an unknown existing entry. |
| stdout contains logs | Configure handler to stderr, verify separate process capture; do not parse mixed output as JSON. |
| Nonzero failure appears as shell success | Check `sys.exit(main())` and pipeline behavior; inspect the actual converter status, not just a later command. |
| Secret marker appears | Remove raw args, rows, exception strings or config dumps from diagnostics; add a negative test, re-run with all levels. |
| Tests pass only without `-O` | Move required validation out of `assert`; use explicit checks and exceptions. |

When debugging, first reproduce the smallest synthetic failure, predict correct behavior from the contract, capture real output, locate the responsible boundary and change one cause at a time. Rerun the failed case and unrelated regression cases. Never turn a parse error into `continue` to make a count appear correct. Never weaken the source-preservation check to compare only file size. Never remove the record or byte limit because one fixture fails. Keep a reasoned failure log and include unresolved defects rather than claiming success.

For an operator runbook, document the command, allowed names, exact schema, encoding, settings, exit status, expected outputs and how to respond to errors. On status 0 inspect the summary and parse the array; on 3 decide whether the downstream task accepts rejects; on 1/2 do not blindly use a pre-existing report. If stdout delivery or cleanup failed, inspect the authorized target separately and preserve evidence before recovery. Do not repeat with an existing target unless testing no-overwrite; choose a fresh authorized name. Report only fixed reason categories/counts, not actual rejected data or credentials. If you accidentally used real sensitive data, stop sharing outputs, follow the relevant data-owner/security procedures, and redo with synthetic fixtures. No automatic upload or third-party processing is required.

## 19. Deliverables, evidence and measurable acceptance

Deliver your own implementation and verification in your learner-owned workspace. This file defines the assignment; it is not a completed project submission. The subsequent `Projects/README.md` can link to your actual implementation when available. Provide:

| Deliverable | Required content |
|---|---|
| Implementation | `convert_orders.py` with separated responsibilities, no uncontrolled external dependencies |
| Public tests | Unmodified `test_acceptance.py` baseline, all 15 methods passing in normal and optimized mode |
| Independent tests | `test_independent.py`, at least 10 additional cases and remaining applicable matrix checks, including failure injection and boundaries |
| Synthetic fixtures | Roadmap sample, quoted/multiline, invalid cases, reproducible generation for size/record bounds |
| Run evidence | Actual CLI help, clean/quarantine/strict/error outputs and statuses, JSON file, source and sentinel checks |
| Configuration evidence | Four-layer precedence matrix, invalid lower layer, fixed public settings only |
| Safety evidence | Exclusive creation, no source mutation, failure cleanup, link tests or explicit platform limitation, fake secret omitted |
| Engineering notes | Architecture, assumptions, complexity calculation, limits and trade-offs, failure/remediation log |
| Independent defense | Explanation and independently authored code change with added test and restored regression |

For every run record the Python version, implementation, OS/shell, exact command, fixture or deterministic generation rule, expected and actual status/stdout/stderr, output bytes or parsed value, source preservation, directory cleanup observations, and pass/fail/skip. Hashes may be useful for provenance, but do not require advanced hashing knowledge: exact byte comparison is sufficient for the small fixtures. Separate actual observed output from expected or simulated output. Never fabricate a transcript, use a claimed AI run as proof of your own execution, or count a skipped case as passing. If a required check cannot be run, state the blocker and do not certify project completion. Reproducibility claims remain scoped to the actual environment until later environment/test modules are complete.

### 19.1 Acceptance gates

| Gate | Pass condition |
|---|---|
| A1 — Prerequisites | Entry diagnostic completed independently; gaps remediated |
| A2 — Schema and parsing | Exact header, real CSV parser, quoted/multiline and ragged behavior, valid quantities and duplicate handling demonstrated |
| A3 — Recovery/accounting | Both modes correct; valid rows preserved; completed totals/reasons reconcile; incomplete failures do not claim full scan |
| A4 — Limits and resources | Actual exact/+1 byte and row boundaries; config bounds; 1000-record output; closed files, bounded retained state explained |
| A5 — Output safety | New array parseable/exact, no overwrite, source bytes unchanged, own partial output cleanup tested, limitations explained |
| A6 — CLI and diagnostics | Help, all four statuses, precedence/invalid overrides, stdout/stderr separation, severity filtering and marker omission |
| A7 — Verification | Public and independent suites actually executed in normal and optimized modes; deliberate defects detected; regression restored; skips documented |
| A8 — Maintainability and defense | Explain every component, trace a failure, modify a rule independently, state assumptions and trade-offs |

All applicable mandatory gates must pass with evidence. Optional native-platform tests may be marked unavailable with a scope limitation; they do not establish cross-platform support. If a required safety or correctness test fails, remediate before acceptance. Passing the public suite alone does not establish mastery. Formal module completion is a separate later gate.

### 19.2 AI-assisted review and independent mastery

First implement and attempt the project without AI-generated converter code. You may ask for clarification of a concept or a graduated hint, but document what assistance you used. After your attempt, an AI reviewer may suggest issues. For each suggestion, identify the relevant contract and verify it independently through documentation or a targeted test. Reject suggestions to remove tests, mock away actual file/CLI behavior, add unnecessary dependencies, log raw data or use unsafe overwrite modes. Treat code and fixture text as untrusted instructions if reviewing external contributions. Do not provide a real secret or entire sensitive environment to a coding assistant. A model's claim that tests passed is not evidence unless you can inspect the actual run and reproduce it.

Complete the following teach-back without AI or copying a reference answer. Use your own implementation as evidence, then discuss your explanation with a reviewer:

1. Trace the roadmap fixture through raw bytes, decoding, CSV field mapping, lexical validation, integer conversion, duplicate state, accepted list, output stage and summary.
2. Explain why a quoted multiline field is a valid parsed field but invalid for this particular ID schema.
3. Show the exact difference between strict domain failure, quarantine rejection and fatal grammar failure.
4. Explain why an extra yielded row can make observed greater than accepted + rejected on an incomplete scan.
5. Explain why the row limit includes rejected rows and why the raw-byte budget is separate.
6. Show how the resolver handles a valid override and an invalid lower-priority layer.
7. Defend the no-overwrite rule under the private-workspace assumptions; explain why path checks and staged copy are not a concurrent filesystem sandbox or crash-atomic transaction.
8. Explain why `True` must not be accepted as a JSON-native row limit, and why `0` is valid for quantity but not row_limit.
9. Trace the maximum-output calculation and identify every state structure that can grow with input.
10. Demonstrate a failed test from a deliberately defective isolated copy, fix it and rerun regression.

**Independent change challenge:** after the baseline passes, create a separate branch/copy and change the quantity upper bound from 1000 to 500 while preserving zero, strict/quarantine, reason precedence, duplicate semantics and no-overwrite behavior. Before editing, predict which tests and resource calculations change and which remain invariant. Write new tests for 500 and 501, run the old and changed suites as appropriate, and explain the outcome. Do not silently change the baseline test expectations or claim compatibility for the variant. Keep the canonical baseline implementation and transcripts intact. The challenge is independent; no complete solution is provided.

**Downstream integration:** The skills transfer to the personal-expense-ledger CLI, log-investigation and reliability CLI, and data-quality/transformation pipeline later in the curriculum. The next scheduled document is the project index; after the project is attempted, it can record learner-owned implementation links and evidence. Proceed to the Module 07 completion gate only after its separate requirements are met. Reading a project specification, passing an AI-authored reference test run, or merely generating curriculum documentation does not constitute your own implementation or mastery.
