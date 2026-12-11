# Standard-library file and time toolkit

**Module 14 — Standard Library Toolkit | Integrated practical project | Category 53/88 · Module 21/26**

## 1. Project overview and engineering problem

A dataset-processing team receives small batches of local artifacts. Before a downstream program consumes a batch, the team needs to know which files were received, how many bytes they contain, whether the contents have changed since an earlier inventory, and which UTC day each recorded event belongs to. Different machines may use different path syntax and local time settings. Input might be incomplete, a file might be unreadable, configuration might be incorrect, or publication of the report might fail.

Build a **local, reusable manifest and timestamp summary toolkit**. The tool inspects a controlled directory, validates its inputs, calculates a SHA-256 digest for each file incrementally, normalizes separately supplied event timestamps to UTC, counts files by type and UTC day, and publishes a deterministic JSON manifest without overwriting an earlier run. It measures elapsed processing time separately from reproducible business data. The implementation should be small enough that you can understand, test and explain every branch yourself.

This is an implementation specification, not a prebuilt application. Code fragments in this document create fixtures, illustrate narrow API behaviors or calculate independent expected results. You write the application, tests, operational documentation and acceptance evidence yourself. Do not treat an expected result as an observation. Do not claim project completion before running your implementation.

### 1.1 Why this matters in engineering

- A data engineer can use a manifest to establish what artifacts entered an ingestion stage.
- An ML engineer can compare dataset versions and identify unexpected byte changes before training.
- An MLOps engineer can associate a reproducible input inventory with an experiment; a digest alone cannot establish provenance or access authorization.
- An operations engineer can diagnose slow processing using elapsed time, while event chronology uses wall-clock timestamps.
- A software engineer can separate parsing, validation, calculation, orchestration and publication so each part is independently testable.

**Scope boundary:** this is a single-process, local, synthetic-data project in a private stationary workspace. It is not a secure upload service, a recursive production crawler, a backup system, a cryptographic signature service, a distributed transaction, or a database/network application. No cloud account, paid API, GPU, container, third-party package or administrative privilege is necessary. Advanced branches are small separate sublabs, not dependencies of the core CLI.

### 1.2 Learning objectives

After independent implementation, you should be able to:

1. Explain and implement the difference between a path value, a filesystem entry, a file handle and file contents.
2. Inspect a controlled directory with native paths and reject prohibited entries before reading their contents.
3. Design strict configuration and timestamp metadata contracts, with deterministic precedence and explicit failure behavior.
4. Compute byte sizes and SHA-256 digests using bounded reads and close resources even on exceptions.
5. Convert offset-aware timestamps into a canonical UTC representation and group by UTC date rather than local date.
6. Use `Counter` appropriately and explain the memory bound of materialized manifest rows.
7. Publish a manifest in a new private directory using temporary staging, preserving earlier runs and input files.
8. Measure durations with a performance counter, distinguish timing from event metadata, and avoid false performance claims.
9. Test normal, boundary, invalid-input and failure scenarios using independent expectations, not the production functions as their own oracle.
10. Demonstrate transaction rollback, safe subprocess execution, HTTP error handling, archive listing and dynamic cleanup in focused sublabs.
11. Explain platform limitations, authorization assumptions, privacy risks and how the application would need to change for production.

## 2. Prerequisite assessment and curriculum integration

### 2.1 Readiness gate

The core depends on C01 functions, loops, collections, basic imports and algorithmic reasoning; Module 06 exception handling and cleanup; Module 07 files, JSON, paths, CLI, logging and configuration. Basic environment/import knowledge from Module 08 and basic test/debugging practice from Module 09 are required bridges. Object/context/iterator concepts from Modules 10 and 12 support the advanced branches. If these later modules are not yet studied in depth, use the narrow examples already taught in Module 14; record any missing prerequisite and defer the dependent branch rather than claiming mastery. No advanced SQL, networking or object model course is required for the core.

Before writing the project, independently perform the following diagnostic in a private scratch folder. Do not copy an existing lesson solution.

| Check | Evidence | Remediation if blocked |
|---|---|---|
| Read a 3-byte file in two positive-sized chunks | Trace bytes and EOF; show handle closed | Module 07 file operations, Module 12 iterator preview |
| Explain `ValueError`, `OSError`, `finally`, and why `assert` is unsuitable for input validation | One successful call and one explicit rejected input under `python -O` | Module 06 |
| Convert an offset-aware timestamp to UTC, reject a naive timestamp | Exact string and a negative test | 14.01 |
| Distinguish `datetime.now(UTC)` from `perf_counter_ns()` | Explain each clock's role and units | 14.05 |
| Count extensions from three names using a dictionary or `Counter` | Independently calculate expected counts | 14.02 |
| Use `Path`, `TemporaryDirectory` and binary reads | Create and remove a disposable fixture | 14.09, 14.17 |
| Explain `hashlib.sha256().update()` and `hexdigest()` | Digest of `b"abc"` and changed-byte check | 14.12 |
| Parse TOML and distinguish `True` from integer `1` at a type boundary | Reject a Boolean limit | 14.14 |
| Run a small `unittest` suite with an actual failing test, then repair it | Actual test transcript and explanation | Module 09 bridge |

Mark each item `ready`, `needs remediation`, or `blocked`. The five sublabs also require their associated lessons. The purpose of this diagnostic is to establish readiness, not to repeat the entire module.

### 2.2 Map of module lessons to implementation

Use these relative links for revision. Not every library belongs in the implementation. A reasoned decision *not* to use a library is part of the assessment.

| Lesson | Application or scope decision |
|---|---|
| [14.01 datetime](../SC01-Time-Numeric-and-Statistical-Utilities/01-datetime-timezones-and-timestamps.md) | Offset-aware UTC normalization; named-zone capability check |
| [14.04 math/decimal/fractions](../SC01-Time-Numeric-and-Statistical-Utilities/04-math-decimal-fractions-and-numerical-utilities.md) | Exact integer bytes and counts; no unnecessary float or Decimal conversion |
| [14.05 time](../SC01-Time-Numeric-and-Statistical-Utilities/05-time-monotonic-perf-counter-and-duration-measurement.md) | Monotonic elapsed duration |
| [14.13 random/statistics](../SC01-Time-Numeric-and-Statistical-Utilities/13-random-and-statistics.md) | Optional reproducible test-data generation; no random business output |
| [14.02 collections](../SC02-Collections-Iteration-and-Functional-Utilities/02-counter-defaultdict-and-deque.md) | `Counter` for extension and UTC-day summaries |
| [14.03 functools](../SC02-Collections-Iteration-and-Functional-Utilities/03-functools-cache-and-partial.md) | Do not cache changing file contents by path; explicit reasoning |
| [14.06 bisect/heapq](../SC02-Collections-Iteration-and-Functional-Utilities/06-bisect-heapq-and-sorted-collection-utilities.md) | Full deterministic sorting suffices for the bounded inventory |
| [14.07 itertools](../SC02-Collections-Iteration-and-Functional-Utilities/07-itertools-and-iteration-recipes.md) | Incremental iteration; distinguish streaming reads from materialized results |
| [14.08 operator](../SC02-Collections-Iteration-and-Functional-Utilities/08-operator-and-functional-composition.md) | Optional readable key extraction, no hidden effects in sorting keys |
| [14.09 shutil/tempfile/archives](../SC03-Filesystem-Archives-Processes-and-Portability/09-shutil-tempfile-zipfile-and-tarfile.md) | Staging, copy verification and archive listing sublab |
| [14.10 subprocess](../SC03-Filesystem-Archives-Processes-and-Portability/10-subprocess-and-running-external-commands-safely.md) | Separate fixed-command sublab |
| [14.17 pathlib/os](../SC03-Filesystem-Archives-Processes-and-Portability/17-pathlib-os-and-platform-portability-review.md) | Native path operations, metadata and publication |
| [14.11 sqlite3](../SC04-Database-Access-and-Transaction-Lifecycle/11-sqlite3-embedded-database.md) | Separate database sublab |
| [14.20 transactions](../SC04-Database-Access-and-Transaction-Lifecycle/20-database-connections-transactions-commit-rollback-and-resource-cleanup.md) | Real rollback and explicit connection close |
| [14.12 hashlib/HMAC/secrets/UUID](../SC05-Security-Identifiers-and-Configuration/12-hashlib-hmac-secrets-and-uuid.md) | SHA-256 integrity observation; authentication not claimed |
| [14.14 config](../SC05-Security-Identifiers-and-Configuration/14-tomllib-and-configparser.md) | TOML, typed settings and explicit overrides |
| [14.15 urllib/sockets](../SC06-Networking-and-HTTP-Clients/15-urllib-sockets-and-http-server-basics.md) | Separate mock HTTP error exercise |
| [14.19 Requests/HTTPX](../SC06-Networking-and-HTTP-Clients/19-practical-http-clients-with-requests-or-httpx.md) | Optional client comparison only; no dependency for the core |
| [14.16 weakref/contextvars/copy](../SC07-Object-Copying-Context-and-Resource-Composition/16-weakref-contextvars-and-copy.md) | Ownership and snapshot reasoning; no global mutable context or weak-reference cleanup |
| [14.18 contextlib](../SC07-Object-Copying-Context-and-Resource-Composition/18-contextlib-resource-composition-and-cleanup-recipes.md) | Context managers, partial acquisition sublab |

Downstream transfer: log investigation uses UTC chronology and error evidence; the validation library reuses boundary contracts; the concurrent API data collector reuses bounded response and timeout reasoning; streaming log processing reuses incremental reads and resource budgets; the plugin-based task execution engine reuses explicit operation selection and ownership. Module 19 owns concurrent HTTP, Module 21 owns profiling, Module 15 owns advanced binary/hostile archive handling, and the data engineering discipline owns SQL depth. Do not implement those larger systems here.

## 3. Tools, environment and workspace

**Baseline:** Python 3.13 (the curriculum reference interpreter is CPython 3.13.5). Use a local Python 3.13 environment and record the exact patch version, OS and interpreter. The project uses `pathlib`, `os`, `stat`, `datetime`, `zoneinfo` (capability exercise), `time`, `collections`, `hashlib`, `json`, `tomllib`, `argparse`, `tempfile`, `shutil`, `contextlib`, `re`, `unittest` and `unittest.mock`. Separate sublabs use `sqlite3`, `subprocess`, `urllib.error`, `urllib.request`, `io` and `zipfile`. Optional HTTPX/Requests comparison is not required for core or sublab acceptance. Some Python installations lack SQLite or IANA zone data; verify availability and record a blocked/deferred capability where applicable. Fixed-offset timestamp conversion does not require an IANA database. Windows often requires a separately installed first-party `tzdata` package for named zones; do not silently install a dependency or change the machine timezone.

Check the environment before building:

```bash
python --version
python -c "import platform, sys; print(platform.system(), sys.implementation.name)"
python -c "import sqlite3; print(sqlite3.sqlite_version)"
python -m unittest --help
```

Use your own local authorized development directory; do not use a repository containing personal files, credentials or production data. If `python` resolves to a different interpreter, select your Python 3.13 executable explicitly (`py -3.13` on compatible Windows installations, for example). Use that same interpreter for every subsequent command. A virtual environment is optional for the standard-library core; if one is created, record its interpreter and do not install unrelated packages.

### 3.1 Proposed learner-owned implementation structure

This is a **proposed working directory**, not an addition to the curriculum tree. The canonical `Projects/` directory contains only the assigned Markdown project brief and its index. Create the code elsewhere, in a learner-controlled scratch repository; do not add implementation files to the curriculum without authorization.

```text
file-time-toolkit-work/
├── toolkit.py             # CLI and reusable functions (your implementation)
├── make_fixture.py        # provided fixture-only helper
├── test_toolkit.py        # your tests
├── test_sublabs.py        # your focused exercise tests
├── README.md              # your implementation usage notes
├── evidence/             # observed logs, decisions, test reports
└── fixture/              # created by make_fixture.py, never production data
    ├── input/
    │   ├── alpha.txt
    │   └── beta.bin
    ├── timestamps.json
    ├── config.toml
    └── runs/             # initially empty; individual run directories are new
```

A single implementation module is sufficient; split it into a few modules only when there is a tangible readability or testing benefit. No database, package publishing, container orchestration, dependency injection framework or web server in the core. `README.md` above is your implementation documentation, not the upcoming canonical `Projects/README.md`.

### 3.2 Trust and resource model

The operator explicitly authorizes a private workspace, its input files and its output directory. Parent directories are trusted, stable and owned/controlled by the operator; other processes do not mutate them during execution. The CLI accepts a workspace argument from the operator, **not** from an input record, TOML setting, URL or environment variable. Reject links and nonregular entries within that workspace according to the policy below. It is impossible to guarantee safe operation against hostile concurrent filesystem changes merely by checking `is_symlink()` or resolving a path first. Never describe this educational check as an OS sandbox or a proof against time-of-check/time-of-use races. Do not run this toolkit on system, network-mounted, shared or attacker-controlled folders for the project. No recursive deletion of arbitrary user paths, no following links to inspect their targets, and no automatic overwrite or cleanup of pre-existing runs.

All data is synthetic. Do not print or record secret environment variables, absolute user paths, arbitrary exception messages containing paths, or file contents. Only explicitly permitted relative names and bounded, sanitized diagnostic codes may appear in public outputs. Local private debugging can inspect a traceback on synthetic inputs, but redact before sharing. No external requests or paid compute. Use finite fixtures, bounded timeouts on subprocess/mock or loopback exercises, and fresh temporary directories for tests. A resource budget violation is a failure, not an invitation to raise the limit without a recorded decision.

## 4. Functional and non-functional requirements

| ID | Functional requirement |
|---|---|
| F01 | Validate the workspace layout, a new run name, and bounded configuration before opening data files. |
| F02 | Enumerate the immediate `input/` directory, bound raw entry count, reject disallowed names, symlinks, junctions, hard-linked regular files and nonregular entries; do not recurse. |
| F03 | Read strict UTF-8 timestamp metadata with exactly one offset-aware timestamp per accepted name. |
| F04 | Inspect metadata and hash file bytes in positive bounded chunks; enforce actual per-file and total-byte limits. |
| F05 | Produce canonical UTC timestamps and deterministic relative-name order. |
| F06 | Summarize file count, total byte count, counts by extension and counts by UTC day. |
| F07 | Serialize one deterministic manifest; stage it in a fresh output run, publish without overwriting an earlier run, and clean temporary resources. |
| F08 | Measure elapsed time using a monotonic performance counter and report it separately from deterministic bytes. |
| F09 | Expose a CLI with explicit success and failure outcomes; preserve input and existing outputs. |
| F10 | Demonstrate byte-copy integrity, SQL rollback and close, subprocess status/timeout, mock HTTP error, bounded trusted-archive listing and ExitStack failure cleanup in distinct focused exercises. |

| ID | Non-functional requirement |
|---|---|
| N01 | Correctness: manifest schema and mathematical invariants are checked by independent expected values. |
| N02 | Reproducibility: identical authorized input bytes, event metadata and schema yield identical manifest bytes across repeat runs in the same verified environment. |
| N03 | Portability: native paths for I/O, a restricted ASCII name grammar, binary hashing and explicit UTC. Run on actual supported hosts before claiming portability. |
| N04 | Resource awareness: fixed upper limits on input names, byte counts, metadata size, config size, chunk size and output size. No unbounded cache or collection. |
| N05 | Reliability: fail fast with no successful partial manifest; close acquired resources on all ordinary exception paths. |
| N06 | Security/privacy: private workspace, no secrets, no arbitrary commands or URLs, no archive extraction, no destructive operation. |
| N07 | Maintainability: small functions with documented inputs, outputs, errors and ownership; clear variable names; tests independent of implementation details where possible. |
| N08 | Observability: safe stage/error identifiers, exit codes and independent elapsed measurement. No invented latency or speedup target. |

## 5. Exact input and configuration contracts

### 5.1 Workspace layout and selection

An explicitly supplied workspace contains four required existing objects: ordinary directory `input/`, ordinary files `timestamps.json` and `config.toml`, and private ordinary directory `runs/`. The root, these children and input entries must not be symlinks or junctions. Inspect links themselves (e.g. `lstat()` and Python 3.13 `Path.is_junction()`), not just targets. For regular file inputs and control files reject link counts other than one; this is deliberately conservative and can reject legitimate files. Document unsupported link-count semantics rather than silently bypassing this rule. For output `runs/<run-name>` any existing directory, regular file or dangling symlink is a conflict. Exclusive creation of the run directory is the authoritative conflict check, not `exists()` alone. Do not resolve an untrusted child path and then infer it was never a link. Root and its ancestors are operator-authorized under the stationary-workspace assumption.

The input directory is **flat**. Every immediate entry must be a regular file matching the exact, case-sensitive ASCII name profile `[a-z][a-z0-9_-]{0,31}\.(txt|bin)` (whole-string match). Examples: `alpha.txt`, `beta.bin`, `part-01.txt`. Reject uppercase, nested paths, absolute paths, dot segments, backslashes, spaces, Unicode, extra dots, unsupported extensions, directories, symlinks (including dangling ones), junctions and special files. Also reject the stem `con`, `prn`, `aux`, `nul`, `com1`–`com9`, `lpt1`–`lpt9` because those are reserved on Windows. Do not silently skip entries that violate the contract. The relative name in the report is the bare filename; no absolute paths or OS-specific separators. The restricted grammar is an application policy, not a complete operating-system filename validator. The input directory may be empty; in that case the metadata mapping must be empty and the manifest has zero entries and zero totals.

Use the same lowercase stem grammar and reserved-name restrictions for `--run-name` without an extension. There is no slash in a run name. A run name identifies an output destination, not a timestamp or authorization token. Paths come only from the trusted workspace and validated components. Reject a missing workspace, unreadable directory, unexpected entry, and an output collision. No recursive search, implicit glob expansion or current-working-directory-dependent internal paths.

### 5.2 Limits and precedence

The required TOML file contains exactly one top-level `[limits]` table; that table may be empty. Reject unknown fields and extra top-level tables. Read at most 4,097 bytes in binary mode and reject more than 4,096 before decoding strict UTF-8 and parsing with `tomllib.loads`. The configuration parser is not itself a schema validator. Use exact integers in TOML (`type(value) is int`, so `true` is not `1`); do not accept strings as native numeric fields. In environment and CLI layers accept only whole-string ASCII decimal text of 1–7 digits, then convert to integers. Leading zeroes are accepted in textual layers. No whitespace, signs, exponents or floating point. CLI syntax errors may be handled by `argparse`. Duplicate TOML definitions are syntax errors. Repeated CLI flags follow argparse's last-occurrence semantics; validate the resulting layer, not the discarded occurrences.

| Field | Default | Inclusive permitted range | Environment key | CLI option |
|---|---:|---|---|---|
| `max_files` | 8 | 1–64 | `FILETIME_MAX_FILES` | `--max-files` |
| `max_file_bytes` | 1024 | 1–1048576 | `FILETIME_MAX_FILE_BYTES` | `--max-file-bytes` |
| `max_total_bytes` | 4096 | 1–4194304 | `FILETIME_MAX_TOTAL_BYTES` | `--max-total-bytes` |
| `chunk_bytes` | 256 | 1–65536 | `FILETIME_CHUNK_BYTES` | `--chunk-bytes` |

Precedence from lowest to highest: **defaults → TOML → environment → CLI**. Require every supplied value in each layer to pass its own type and range checks even if it will later be overridden. Check `max_file_bytes <= max_total_bytes` on the merged snapshot; do not reject a lower layer merely because its cross-field combination will be corrected by an upper layer. Ignore unrelated environment keys; reject unknown `FILETIME_`-prefixed keys (use platform-supplied environment key casing; on Windows `os.environ` uppercases keys). Expose only these allowed names and resolved values in private evidence; never dump the environment. Treat a supplied empty string as invalid, not missing. Tests inject a mapping instead of requiring changes to global environment. Omitted flags must not accidentally override environment/file values; use `argparse.SUPPRESS` or an equivalent explicit absence representation. Return a snapshot independent of mutable input mappings, with provenance `default`, `file`, `environment` or `cli` for each field. Use a frozen dataclass of primitive values if comfortable, or a new explicitly owned dictionary with a documented nonmutation rule. Do not let callers mutate policy midway through a run.

Additional fixed policy ceilings (not configurable): metadata file 8,192 bytes, timestamp text at most 40 characters, manifest 65,536 bytes including the final LF, at most one input data stream open at any time in the core. Per-file, total and file-count limits are application bounds. A configured limit of one permits empty files. Empty inventory is valid even though the configured maximum is positive. `chunk_bytes` can be greater than a file's remaining byte budget; clamp the actual read request to the remaining budget plus one detection byte. Never call `read()` with a negative size or unbounded size in the toolkit.

### 5.3 Timestamp metadata

`timestamps.json` is a UTF-8 JSON object mapping every accepted relative name to a timestamp string. The mapping must match the set of input names exactly: no missing or extra name and no duplicate JSON property. Read at most 8,193 bytes, reject oversized content, reject BOM/non-UTF-8 and malformed JSON. Use an `object_pairs_hook` that rejects duplicate keys; reject any nonstandard JSON constants (`NaN`, `Infinity`, `-Infinity`) using `parse_constant` or an equally explicit policy. Validate top-level object and exact string values. An object is parsed once under a finite input-size limit, not streamed. Do not coerce numbers or `null` to timestamps. JSON cannot by itself establish semantic correctness.

Accepted profile (the same narrow profile as lesson 14.01): `YYYY-MM-DDTHH:MM:SS[.ffffff](Z|±HH:MM)`, with optional fraction of 1–6 ASCII digits; offset hours 00–23 and minutes 00–59. Check whole-string grammar, reject `-00:00` by policy, leap seconds, absent offsets, date-only strings, alternate separators, excess precision, invalid calendar fields and overflow during UTC conversion. `datetime.fromisoformat()` accepts additional forms; using it alone is not the validation contract. Canonical output is `YYYY-MM-DDTHH:MM:SS.ffffff+00:00` via aware conversion to UTC with `timespec="microseconds"`. Use an explicit `datetime.UTC` timezone. Never interpret naive text as machine-local time or attach a timezone with `replace(tzinfo=...)` to change an already-aware instant.

`timestamp_utc` describes the **recorded event time**, not the file's modification time. Separately inspect `st_size`, `st_mtime_ns`, regular-file type, and link count in private evidence (and check available metadata before/after reads). File modification time is filesystem metadata with platform-specific precision and behavior; it need not reflect the event. Do not insert machine-dependent file modification time into the deterministic manifest. Do not claim that unchanged metadata proves unchanged contents or provides a transactional snapshot.

## 6. Output model, error contract and reproducibility

### 6.1 Manifest schema (version 1)

| Object / field | JSON type | Rule |
|---|---|---|
| `schema_version` | integer | exactly 1 |
| `files` | array | one entry per file, sorted ascending by relative name |
| `files[].name` | string | accepted filename profile |
| `files[].size_bytes` | integer | actual number of bytes read, nonnegative |
| `files[].sha256` | string | exactly 64 lowercase hexadecimal characters |
| `files[].timestamp_utc` | string | canonical UTC format above |
| `file_count` | integer | number of entries |
| `total_bytes` | integer | sum of all `size_bytes` |
| `counts_by_extension` | object | only observed suffixes, including leading dot, positive integer counts |
| `counts_by_utc_day` | object | only observed canonical `YYYY-MM-DD` UTC dates, positive integer counts |

No extra fields. Use exact integer arithmetic; counts include zero-byte files. The sum of each frequency mapping equals `file_count`. For empty input both maps are `{}` and the file list is `[]`. `Counter` accepts hashable keys and tracks counts; create ordinary dictionaries for the serialization boundary. Compute UTC day after conversion, not from the source string. Sort names explicitly: native directory iteration is not a stable ordering contract. Key sorting and row sorting are different operations. Serialize `json.dumps(manifest, sort_keys=True, indent=2, ensure_ascii=True, allow_nan=False) + "\n"`, encode UTF-8, and enforce the output ceiling on bytes. Write in binary mode (or explicit UTF-8 and `newline="\n"`); do not rely on platform newline defaults. This is project-specific deterministic formatting, not a universal canonical JSON standard. No timestamp of execution, elapsed duration, absolute paths, file mode, run name or environment-specific configuration provenance in the manifest. Record provenance and observed mtime separately. A different accepted policy that produces the same successful rows produces the same manifest.

### 6.2 CLI and lifecycle

From the learner work directory, the intended interface is:

```bash
python toolkit.py --workspace fixture --run-name baseline
python toolkit.py --workspace fixture --run-name repeat --max-files 8
```

These commands refer to your future implementation. Resolve a relative workspace from the invocation directory once; subsequent paths derive from that root. When running from another directory, supply an explicitly authorized absolute workspace and script path. The tool does not call `chdir` or mutate its environment. The `--workspace` and `--run-name` flags are required. `--help` is a standard argparse informational operation (exit 0, human-readable help, no project execution). A successful normal run writes exactly one JSON object on one logical stdout line (LF or native CRLF is acceptable for this stream; the manifest itself requires LF bytes):

```json
{"elapsed_ns":12345,"manifest":"runs/baseline/manifest.json"}
```

The example elapsed value is illustrative, **not** a measured result. The path always uses `/` separators. `elapsed_ns` is a nonnegative integer measured by subtracting two `time.perf_counter_ns()` readings. Start after argument parsing and before configuration I/O; stop after successful publication and temporary-resource cleanup, before stdout serialization. `perf_counter()` returns fractional seconds; the integer variant avoids float rounding in duration reporting. Measure a duration, not an epoch. It is valid for two measurements to differ or even for very short measurements to be zero. Do not compare these counts across separate processes as timestamps. Diagnostic output goes to stderr, never to the manifest or normal success stdout. Default argparse errors can echo offending arguments; if your CLI uses argparse, override its error-reporting boundary to emit a safe fixed usage diagnostic instead of displaying raw argument text. Do not expose unexpected tracebacks on the public CLI.

| Exit status | Meaning | Output behavior |
|---:|---|---|
| 0 | Normal successful publish (or `--help`) | One success object for a run; no error |
| 2 | CLI usage, invalid config, filename, metadata or input budget | No success object; safe error category |
| 3 | Filesystem/input I/O or detected file-change failure, output conflict, publication or cleanup failure | No success object; safe error category; report residual run path only if newly owned and permitted |
| 1 | Unexpected internal failure | No success object; preserve failure for private debugging |

This is a chosen application contract, not a universal exit-code convention. Treat malformed JSON/TOML and invalid scalar data as validation errors; missing/unreadable *required* files as I/O errors. If an unauthorized object is discovered through metadata inspection, treat it as invalid input; if inspection itself fails, treat as I/O failure. A prior run collision returns 3 and leaves prior bytes unchanged. Use exceptions in reusable helpers (e.g. `ValueError` for contract failures; `OSError` for I/O, or narrowly defined domain exceptions). Catch expected exceptions at the CLI boundary, use exception chaining for private diagnostics, avoid blanket `except BaseException`, never report success after swallowing a processing or cleanup error. Tests may inject trusted functions that fail with a known exception. A failed stdout write after a successful publication is a reporting failure, not a rollback of an already published file; if it occurs, do not claim publication did not occur or remove an earlier successful run. No success object can be guaranteed on a broken stream. Ordinary failure tests assume working standard streams. Abrupt termination or hardware failure can leave partial work; no crash-durability claim.

### 6.3 Output publication and ownership

The application **owns only the run directory it successfully creates**. Process and validate all input first. Then exclusively create `runs/<run-name>` with `mkdir(exist_ok=False)`; never create parents from untrusted paths. Only after successful creation set a flag recording ownership. Stage the manifest in a `TemporaryDirectory` within that run directory; write and close the file, check bytes/size using a bounded read, and move into `manifest.json` with `os.replace()` only within this newly owned private run. No overwrite is authorized outside that new directory. `os.replace()` is an overwrite-capable API, not a no-clobber primitive; the exclusive directory plus no concurrent modifications is the no-overwrite policy. Staging on the same filesystem avoids ordinary cross-device replacement. Atomic replacement of one file where supported is not crash durability or a transaction over multiple files. Do not advertise a visible run directory as ready before the command succeeds.

Close staging handles before replacement (especially on Windows). Clean the temporary directory on both success and failure. If publication or post-publication staging cleanup fails, the newly owned run must not be accepted: attempt to remove only the newly created manifest (if present) and the now-empty owned run directory; report cleanup failures and a safe relative residual location rather than hide them or perform broad recursive deletion. Never remove a pre-existing output or unowned input. Do not retry a failed write blindly. If a failure occurs before creation, no run directory should exist. Under the stated stationary private-workspace assumptions, ordinary failure tests should leave no residual run or temporary directory. Forced process death, OS-level close failures and power loss are outside this promise. Record how your tests check actual file/directory state, not just an exception class.

## 7. Architecture and implementation interfaces

```text
Operator CLI + environment + authorized workspace
                  |
     CLI parsing, run name validation
                  |
   bounded TOML read + validated settings merge
                  |
   inspect directory + exact accepted name set
                  |
   bounded JSON metadata + UTC normalization
                  |
   sorted per-file inspect/read/hash/close
                  |
      manifest rows + Counter summaries
                  |
   deterministic JSON + output byte validation
                  |
    new private run + temporary staging
                  |
       close -> replace -> cleanup
                  |
      manifest path + elapsed summary

Any expected failure -> release acquired resources
                     -> safe stderr category + nonzero status
```

Use explicit boundaries. Keep pure calculations free of file writes. Do not use decorators, singleton state, an unbounded cache or complex functional composition merely to demonstrate that a module exists. The following proposed interfaces give a consistent testing target. Type annotations are optional at your current level; write clear docstrings even if you choose a simple dictionary rather than a dataclass. They are design contracts, not a complete implementation.

| Component/function | Responsibility | Ownership and failure contract |
|---|---|---|
| `parse_cli(argv)` | Produce workspace, run name and present-only scalar overrides | Does not open files; invalid CLI syntax exits 2 |
| `load_settings(path, env, overrides)` | Bounded TOML parse, typed precedence, final cross-field check | Owns and closes file; returns independent snapshot and provenance |
| `discover_files(input_dir, settings)` | Bounded raw directory iteration and regular-file/name checks; sorted paths | Returns at most configured `max_files` paths; no open handles returned |
| `normalize_timestamp(text)` | Validate and convert one offset-aware timestamp | Pure function; validation failure explicit |
| `load_timestamps(path, names)` | Bounded JSON read, exact key set, normalize all | Owns and closes file; returns new mapping |
| `inspect_and_hash(path, settings, remaining_total)` | Inspect metadata, bounded byte reading, digest; compare byte counts and metadata | Owns and closes one data handle; return byte count and digest; no output write |
| `build_manifest(rows)` | Count/summarize, sort, verify invariants, construct independent result | Pure for supplied bounded rows; no input mutation |
| `publish_manifest(run_root, run_name, encoded)` | Own new output, stage and publish; clean after failure | Never touch prior output; returns final relative location only after success |
| `main(argv=None)` | Wire functions, measure, classify failures, write appropriate streams | Returns exit code; entry point `raise SystemExit(main())` |

Use one I/O orchestration layer. A trusted injectable opener or publisher is allowed for testing failures; it must not become a configurable plugin that executes untrusted code. Prefer real file tests for behavior that can be reproduced. Use small fault injection at otherwise nondeterministic failure points and label the results simulated. Verify opened objects' regular-file status with `os.fstat()` when available and compare size, modification time and identity (`st_dev`, `st_ino` where meaningful) with pre/post observations. Treat differences as a detected-change failure. This is a best-effort consistency check in a stationary workspace, not a defense against races. Never make identity checks on a platform that reports meaningless values into a guarantee; record limitations.

### 7.1 Algorithm, numerical invariants and complexity

Let F be the number of accepted files, B the number of bytes actually read, C the positive configured chunk ceiling, M the bounded metadata/config memory, and J the serialized manifest size. Count directory entries as you iterate: stop at the first entry beyond `max_files`, before retaining an unbounded collection. Do not use `list(input_dir.iterdir())` before applying the count restriction. Every entry counts toward the raw cap, including disallowed entries; fail at the first detected invalid entry. Do not require a specific validation-error priority when multiple independent violations coexist. Sort the bounded list (O(F log F) comparisons for the usual comparison-sort upper bound), hash each file O(B), count O(F) expected with dictionaries, serialize O(J) apart from bounded key-sorting cost. File hashing keeps O(C) application data buffer plus hash state; the overall application also retains O(F) rows and names plus M and J. JSON key sorting adds at most O(F log F) comparisons for day keys. There may be Python/I/O/library buffering and OS page cache beyond these application-level structures. No claim of constant total memory, exact OS memory limit or hard deadline. No unbounded reads even for metadata, and no accumulation of all chunks.

For each positive read use at most `min(chunk_bytes, remaining_file_budget + 1, remaining_total_budget + 1)` bytes. At a limit, request one byte to distinguish EOF from excess. If that byte exists, reject rather than accept a truncated digest. Actual bytes—not `st_size` alone—enforce the contract. Early metadata rejection of files already larger than the budget is useful, but insufficient. Never count a rejected file as successfully processed. Check `bytes_read == initial_size == final_size` within the contract and compare meaningful identity and mtime information; this detects certain changes but not every possible same-size write. Do not promise a snapshot across files or after return. If `max_total_bytes` is exhausted, subsequent empty files are valid; one-byte probe determines whether each empty file really is empty. A read error is not EOF. Update the digest incrementally; no string decoding of arbitrary file content. Validate that every output digest represents the bytes read. Use the source name order for processing and output, independent of directory iteration order.

Engineering trade-offs: sorting retains F names but makes reproduction simple; a streaming JSONL format would require a different contract and publication design. Metadata prechecks save work on obviously oversized files but are not sufficient for actual-byte enforcement. More frequent hashing reads can increase interpreter overhead; large chunks consume more memory. Hashing two independent observations cannot make an attacker-controlled manifest authentic; use a separately trusted expected digest, or a reviewed authentication mechanism in another system. `zoneinfo` supports named-zone conversions but fixed-offset inputs are simpler and portable; do not infer a named zone from a numeric offset. Opening a file only when needed lowers handle usage; `ExitStack` is appropriate when simultaneous acquisition is truly necessary.

## 8. Guided fixture, worked example and independent expected results

### 8.1 Create the fixture (provided code; not a solution)

Save the following as `make_fixture.py` in your newly created private work directory. Run it there exactly once. It intentionally fails if `fixture` already exists, including if an existing entry is a dangling symlink. If a fixture creation operation fails, inspect the newly created directory privately, keep evidence, and use a different fresh work directory for the next attempt. Do not remove an arbitrary existing directory. In tests, call the fixture function with a new child of a `TemporaryDirectory` rather than reusing persistent fixtures.

```python
from pathlib import Path


def make_fixture(root: Path) -> None:
    root.mkdir(exist_ok=False)
    inputs = root / "input"
    inputs.mkdir()
    (root / "runs").mkdir()
    (inputs / "alpha.txt").write_bytes(b"abc")
    (inputs / "beta.bin").write_bytes(b"")
    (root / "timestamps.json").write_bytes(
        b'{"alpha.txt":"2025-01-02T00:15:00+05:30",'
        b'"beta.bin":"2025-01-02T02:00:00-04:00"}\n'
    )
    (root / "config.toml").write_bytes(
        b"[limits]\nmax_files = 8\nmax_file_bytes = 1024\n"
        b"max_total_bytes = 4096\nchunk_bytes = 256\n"
    )


if __name__ == "__main__":
    make_fixture(Path.cwd() / "fixture")
    print("created fixture")
```

```bash
python make_fixture.py
```

Expected stdout: `created fixture`. Both data files are deliberately tiny, and one is empty. No newline is appended to `alpha.txt`; do not create it using `echo` or a text editor which adds a newline. `beta.bin` contains exactly zero bytes. The timestamp metadata is distinct from the filesystem's current modification time. Record the actual observed file sizes and metadata; they are not determined by this document except for byte length. Inspect and record the original file hashes before implementing or running the tool.

### 8.2 Trace a valid baseline run by hand

| File | Exact bytes | Byte size | Source timestamp | UTC timestamp |
|---|---|---:|---|---|
| alpha.txt | `b"abc"` | 3 | 2025-01-02T00:15:00+05:30 | 2025-01-01T18:45:00.000000+00:00 |
| beta.bin | `b""` | 0 | 2025-01-02T02:00:00-04:00 | 2025-01-02T06:00:00.000000+00:00 |

Subtract five hours and thirty minutes from the first local clock reading, moving to the preceding calendar day. Add four hours to the second local clock reading. Both source dates are January 2, but their UTC dates are different. This is why grouping source strings without normalization is wrong. With a 2-byte chunk size for the first file, successful reads would be `b"ab"`, `b"c"`, then `b""` (EOF), yielding three actual bytes. With the default chunk size the file can be read in a single nonempty read, followed by EOF. Updating one digest state with the chunks must equal hashing their concatenation.

Expected SHA-256 for `b"abc"`: `ba7816bf8f01cfea414140de5dae2223b00361a396177a9cb410ff61f20015ad`.

Expected SHA-256 for `b""`: `e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855`.

Expected total bytes = 3 + 0 = 3; number of files = 2; each extension and each UTC day appears once. Sorting means `alpha.txt` precedes `beta.bin` even if beta was created first. The exact expected UTF-8 manifest is the following JSON, with one LF after the final brace (623 bytes total for this exact fixture). Do not hand this file to the application as input or hard-code its contents as implementation. It is a public acceptance fixture for one case.

```json
{
  "counts_by_extension": {
    ".bin": 1,
    ".txt": 1
  },
  "counts_by_utc_day": {
    "2025-01-01": 1,
    "2025-01-02": 1
  },
  "file_count": 2,
  "files": [
    {
      "name": "alpha.txt",
      "sha256": "ba7816bf8f01cfea414140de5dae2223b00361a396177a9cb410ff61f20015ad",
      "size_bytes": 3,
      "timestamp_utc": "2025-01-01T18:45:00.000000+00:00"
    },
    {
      "name": "beta.bin",
      "sha256": "e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855",
      "size_bytes": 0,
      "timestamp_utc": "2025-01-02T06:00:00.000000+00:00"
    }
  ],
  "schema_version": 1,
  "total_bytes": 3
}
```

If `alpha.txt` is replaced in a *separate test fixture* with `b"abd"`, the expected new digest is `a52d159f262b2c6ddb724a61840befc36eb30c88877a4030b65cbe86298449c9`; its byte count, event timestamp and all other summary fields remain unchanged. A one-byte edit of equal length cannot be detected by size alone. SHA-256 equality is useful comparison evidence; it is not a proof of authenticity, and finite digests cannot uniquely identify all possible inputs.

### 8.3 Narrow API checkpoints (run before implementation)

The following independent demonstration uses known literal bytes, not the application under development. It provides expected values for a small case; use a separate external SHA-256 utility where available and record its name/version. A test may read the entire *tiny known fixture* for an independent one-shot digest; that is not the application hashing strategy.

```python
from datetime import UTC, datetime
from hashlib import sha256
from collections import Counter

print(sha256(b"abc").hexdigest())
print(sha256(b"").hexdigest())
print(sha256(b"abd").hexdigest())
first = datetime.fromisoformat("2025-01-02T00:15:00+05:30")
second = datetime.fromisoformat("2025-01-02T02:00:00-04:00")
converted = [t.astimezone(UTC) for t in (first, second)]
for moment in converted:
    print(moment.isoformat(timespec="microseconds"))
print(dict(Counter(t.date().isoformat() for t in converted)))
```

Expected stdout:

```text
ba7816bf8f01cfea414140de5dae2223b00361a396177a9cb410ff61f20015ad
e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855
a52d159f262b2c6ddb724a61840befc36eb30c88877a4030b65cbe86298449c9
2025-01-01T18:45:00.000000+00:00
2025-01-02T06:00:00.000000+00:00
{'2025-01-01': 1, '2025-01-02': 1}
```

Named-zone checkpoint: use `ZoneInfo` to display a *known UTC instant* in `Asia/Kolkata`. This does not parse naive wall-clock input or infer the originating timezone. Record whether IANA data is present. Where the data is missing, the named-zone demonstration is explicitly blocked until an authorized source is available; the fixed-offset core remains testable.

```python
from datetime import UTC, datetime
from zoneinfo import ZoneInfo, ZoneInfoNotFoundError

try:
    zone = ZoneInfo("Asia/Kolkata")
except ZoneInfoNotFoundError:
    print("named-zone data unavailable")
else:
    instant = datetime(2025, 1, 1, 18, 45, tzinfo=UTC)
    print(instant.astimezone(zone).isoformat(timespec="seconds"))
```

With suitable IANA data, expected output is `2025-01-02T00:15:00+05:30`. On an installation without that data, the alternate diagnostic is expected. For evidence, record the installed tzdata source/version if known; do not invent it.

### 8.4 Configuration precedence trace

This is another public fixture for configuration behavior. Start with `[limits]` containing `max_files = 4`, `max_file_bytes = 8`, `max_total_bytes = 16`, `chunk_bytes = 2`. Inject environment `{"FILETIME_MAX_FILES": "6", "FILETIME_CHUNK_BYTES": "3"}` and CLI overrides `{"max_files": "8", "max_total_bytes": "32"}`. Expected effective snapshot:

| Field | Effective value | Source |
|---|---:|---|
| max_files | 8 | cli |
| max_file_bytes | 8 | file |
| max_total_bytes | 32 | cli |
| chunk_bytes | 3 | environment |

Confirm default provenance with an empty `[limits]` table and empty upper layers. Now substitute a TOML Boolean `max_files = true` and retain the valid CLI override; the run must fail instead of masking an invalid supplied value. With TOML `max_file_bytes = 20` and `max_total_bytes = 16`, a valid CLI override `max_total_bytes = 32` repairs the cross-field inconsistency because individual values are permitted. Trace this difference before implementing.

## 9. Step-by-step implementation plan (guided decomposition)

The following milestones are deliberately guidance rather than complete code. At the end of each milestone, record the command, observed result, failure evidence, and a short explanation. Write the smallest test first when practical. Do not proceed to more complex orchestration while a basic helper is wrong.

### Milestone 1 — Establish contracts and version record

Create your own `README.md`, `toolkit.py` and `test_toolkit.py`. Write a one-page architecture decision note stating the scope, input authorization assumption, strict fail-fast policy, no-overwrite policy, clock choices and why a database and HTTP client are not part of the core. Record the Python executable/version and operating system privately. Run the fixture creator in an empty work directory. Copy the expected manifest from Section 8 into a **test expectation**, not the production implementation. For every stage, state what would constitute a failure. Acceptance: you can draw the component graph, explain which function owns which file handle and demonstrate that recreating an existing fixture does not overwrite it.

### Milestone 2 — Configuration and CLI

Implement the four scalar validation functions or one parameterized validator. Make a configuration function that receives a TOML file path, an explicit environment mapping and CLI overrides. Use the size limit before parsing. Validate each layer before combining it; validate final relations afterward. Do not mutate caller-supplied mappings, and do not use `bool()` or `int()` as the only boundary validator. Bind argparse options to the proper names with absent options distinguishable from explicitly supplied values. Test defaults, each override layer, the precedence trace, a Boolean, unknown field and a cross-field failure. Acceptance: the exact field and provenance trace matches Section 8.4; no data files are opened during invalid configuration tests.

### Milestone 3 — Portable inventory and timestamp validation

Check authorized workspace layout and run-name grammar. Write a bounded directory discovery function using native `Path` operations or context-managed `os.scandir`. Count raw entries as they are yielded. Check links and regular-file status before opening; reject prohibited names rather than treating them as absent. Sort accepted names. Implement a strict timestamp validator separately from JSON parsing. First write tests for the midnight-crossing fixture and offset/grammar failures. Reject metadata key mismatches and duplicate keys. Acceptance: ordering is independent of creation order and invalid metadata prevents successful publication. For foreign syntax inspection use `PureWindowsPath`/`PurePosixPath` on example strings only; do not attempt I/O on foreign paths.

### Milestone 4 — Hashing and metadata consistency

Start with one authorized file. Measure metadata, open in binary mode, check a positive chunk size, maintain an integer count and a new SHA-256 state, update with each chunk and validate actual byte limits. Verify EOF, count consistency and meaningful pre/post metadata. Close the file before returning. Use a trusted opener seam for tests that raise during a read or report controlled metadata changes; do not create a malicious file or race process. Trace the 2-byte-chunk case manually. Test empty input, exact limit and one extra byte. Acceptance: the three digests in Section 8.2 match; read requests never exceed the computed cap; a simulated read failure closes the real handle and leaves no partial manifest.

### Milestone 5 — Manifest and summary

Build the bounded list of rows, use `Counter` to summarize extensions and normalized UTC dates, and calculate total bytes. Verify invariants before serialization. Use a pure manifest-construction function that does not mutate its input. Compare expected output byte-for-byte with the fixed fixture JSON after deterministic formatting. Test empty inventory and multiple files on the same UTC day, including two different source offsets representing the same instant. Acceptance: exact known manifest and independently computed sums match; data contains no runtime-specific timestamps or paths.

### Milestone 6 — Publication and elapsed time

Implement exclusive creation of a new run directory. Stage one manifest in a same-directory temporary subdirectory, close it, verify bytes, move it to its final name, and remove temporary resources. Keep a clearly scoped record of ownership. Deliberately fail before replacement and during replacement using injected or patched trusted functions; verify no pre-existing directory is touched. Include one simulated cleanup failure to demonstrate visible failure and residual-location reporting (then clean the tiny private fixture manually). Measure using `perf_counter_ns()` and return the safe success object only after cleanup. Acceptance: two different run names give identical manifest bytes; attempting the same run name again returns failure and preserves existing bytes. A reporting error after publication is separately identified, not misrepresented as a rollback.

### Milestone 7 — CLI integration, fault tests and documentation

Wire `main` and run tests using `unittest`. Use subprocess for the CLI integration tests, with a fixed interpreter and arguments referring only to your own trusted script and fresh fixture, `shell=False`, finite timeout and controlled captured output. Re-run from a second working directory using absolute script and workspace paths. Check exact exit codes and stdout/stderr, input digests and output directory state. Add operational instructions for reruns and recovering from reported residual owned run directories. Acceptance: all core cases in Section 12 pass in both ordinary and optimized execution, or a blocker is recorded honestly. Do not patch or discard a failing test solely to obtain a passing status.

## 10. Independent implementation and extension tasks

Complete these after the guided milestones. They are assessed separately; no full reference solutions are provided.

### I01 — Boundary-focused fixture generator

Write a helper which generates small deterministic combinations of 0–4 valid files, varying extensions, empty and nonempty payloads, equal and different UTC days, and creation order. Create each case in a fresh private temporary directory. Compute expected counts using explicit loops and one-shot hashes of the literal fixture bytes. Do not use the candidate's parser, sorting or grouping functions to generate the expected result. Exercise at least 12 distinct configurations with a documented selection strategy. Record accepted/rejected cases and actual comparison results. A fixed seed is optional; exhaustive small combinations are preferable when feasible. Explain whether any boundary was missed. Hint: compute fixture expectations from your input-generation variables before writing files.

### I02 — Byte-budget proof and metadata change

Use a trusted recording stream/opener test seam to capture actual read sizes and handle closure. Construct a fixture exactly at both byte limits; then add one byte and verify rejection. With the total budget exhausted, test an additional empty file and an additional nonempty file separately. Simulate a read failure after a successful chunk and a changed metadata observation after a read. Do not create a competing filesystem process. Record what metadata check can and cannot prove. Hint: an extra-byte probe distinguishes EOF from truncation. Your tests should detect if the application hashes only the first chunk or stops at a budget without checking EOF.

### I03 — Copy and organization integrity exercise

Use `shutil.copyfile()` or a context-managed bounded copy loop for a known small regular file that you created inside a temporary directory. Create a fresh `copies/` subdirectory; derive destination only from a validated bare name. Never use a destination that already exists. Copy the baseline `alpha.txt` and the empty `beta.bin` into this new area, compare exact bytes and source/destination digests, then change one byte **in the copy only**. Show that the source is unchanged and the digest comparison fails for the altered copy. Record what metadata is and is not preserved by your chosen copy API (do not assert preservation of ownership, ACLs or all timestamps). Release all handles before temporary cleanup. This is a controlled organization exercise, not part of the manifest CLI and not a general copy service. For a larger-file implementation, discuss how input and output budget enforcement would differ from merely calling `copyfile`.

### I04 — Unseen change request and code review

Without AI or copying a lesson solution, add an optional `--max-output-bytes` flag to a private experimental branch of your implementation, within 1–65,536 inclusive and with no new TOML/environment behavior. It may lower, not exceed, the fixed maximum; a value larger than the allowed ceiling must fail. The baseline contract remains unchanged when absent. Test the exact encoded byte length and one byte below it. Failure must occur before creating a run directory. Explain where the new check belongs and why the emitted bytes, not Python character count, determine the limit. Record your diff and regression results; do not silently revise the canonical project requirements or earlier learning files. Revert or keep the extension separately from the baseline accepted implementation.

## 11. Separate focused standard-library sublabs

These are distinct assessment exercises, not runtime dependencies of the manifest CLI. Complete each when its prerequisites are available. If blocked, record the reason, owner lesson, required remediation and evidence still missing. The module exit check requires subprocess status and SQLite rollback evidence; the roadmap also asks for separate HTTP, archive and ExitStack evidence. Do not count the core manifest alone as completion. Use only synthetic private resources. Each exercise needs positive and negative tests and observed cleanup evidence. Write the solutions yourself using the corresponding lessons.

### S01 — SQLite rollback and explicit close (14.11, 14.20)

**Problem:** a synthetic batch has a row count and an audit note; a failed audit insert must not leave the count updated. Use a temporary *file* database so a separate connection can verify committed persistence. Create a `batches` table with one primary-key text ID and nonnegative integer count, and an `audit` table with a primary-key text ID and non-null note. Initialize `batch-a` count 3 and audit ID `initial` with a short note; commit setup. Open with explicit `autocommit=False` (Python 3.12+). Use parameter binding, not string interpolation. For the successful transaction set count to 5 and insert audit ID `ok`. For the failing transaction set count to 7 and then attempt another insert of the already-existing audit ID `ok`. Let the `IntegrityError` escape the transaction scope; catch outside. Close the database connection explicitly after commit/rollback, e.g. a connection-closing scope outside its transaction context. Close cursors too. A `with connection:` block commits/rolls back according to its transaction mode but does not close the connection.

| State | Batch count | Audit IDs sorted |
|---|---:|---|
| Initial committed | 3 | initial |
| After successful unit | 5 | initial, ok |
| After rejected duplicate unit | 5 | initial, ok |

Verify from a separate reopened connection; do not rely solely on the error. Confirm operations on the closed original connection raise `sqlite3.ProgrammingError`. Close the verification connection before exiting `TemporaryDirectory`. A successful cleanup of the database folder is additional evidence, not the only proof of connection closure. Do not change autocommit mode mid-unit or catch and swallow the violation within the unit. Explain why `executemany` alone is not the transaction boundary and why a filesystem write outside SQLite would not roll back with SQL. Advanced contention, WAL and crash recovery belong to later depth. **Deliverable:** schema, your code, actual rows after each stage, close/rollback tests and explanation.

### S02 — Fixed subprocess status and timeout (14.10)

**Problem:** demonstrate safe orchestration of a trusted local computation and classify child failures. Use `sys.executable` for the fixed interpreter. Build command lists from constants, not user-supplied commands or shell strings; set `shell=False`, `cwd` to a private temporary directory, `stdin=DEVNULL`, capture only the small controlled output and use a finite timeout. `-I` selects isolated mode; this is not an OS security sandbox and does not guarantee that every environment variable is hidden. Do not supply secrets to the child. Do not run arbitrary external executables, shell scripts, or commands downloaded from the internet.

| Case | Constant argument list after interpreter | Expected behavior |
|---|---|---|
| Success | `-I`, `-c`, `print(6 * 7)` | return code 0, stdout `42\n`, empty stderr using text mode |
| Child failure | `-I`, `-c`, `import sys; sys.exit(7)` | nonzero 7; `CalledProcessError` if `check=True` |
| Timeout | `-I`, `-c`, `import time; time.sleep(5)` | `TimeoutExpired` with a 0.5-second timeout |

Use e.g. 10 seconds for the two quick commands and 0.5 seconds for the deliberate sleep. If process startup itself is too slow for the quick-command timeout, record an environment blocker or retry with a justified test-specific larger timeout; do not label an unfinished test as passed. A timeout is not a strict wall-clock cap for process creation. `subprocess.run` handles killing and waiting for its immediate child on timeout; no descendant processes are created here. Check the actual exception/status, record elapsed time separately and prove no unapproved output file appeared. Captured output is safe only because these child programs are fixed and tiny; `capture_output=True` is not a general byte limit. **Deliverable:** command allowlist, actual status/timeout observations, safe diagnostics, cleanup proof and tests.

### S03 — Mock HTTP failure (14.15, 14.19)

**Problem:** classify a response status failure without contacting any external endpoint. Create an injected trusted callable representing an opener; it returns a small in-memory response or raises `urllib.error.HTTPError` with code 503 and a file-like body (`io.BytesIO(b"busy")`). For the success case use a minimal context-managed fake response with status 200 and bytes `b'{"count":2}'`. Use the fixed illustrative URL `http://127.0.0.1:8000/status` only as a value passed to the mock, **never to a real network opener** in this exercise. Pass an explicit finite timeout (e.g. 1.0 seconds) to the mock and record that it was supplied; this does not test real elapsed timeout enforcement. Require status 200, a maximum body length of 64 bytes (read at most 65), valid UTF-8 JSON, an exact object containing `count` as an exact nonnegative integer, no duplicate keys/nonstandard constants. Reject 503 as HTTP failure and close the error's file-like body; handle `HTTPError` before `URLError`. Also simulate a `URLError` transport failure, an invalid JSON payload, a Boolean count and a 65-byte body. No retries in this sublab. The success result is integer 2; all failure cases return no success value. Track real in-memory stream `.closed` on each owned response, including error responses. Mock errors are controlled policy tests, not proof of network behavior. Optional real loopback extension only after 14.15 readiness: bind a private server to 127.0.0.1 with an OS-assigned port, fixed route, finite request timeout, bounded fixture, explicit server cleanup; no external DNS, proxies or TLS test claims. **Deliverable:** test matrix, observed status classification, timeout argument capture and stream-closure evidence.

### S04 — Bounded listing of a trusted ZIP archive (14.09)

**Problem:** inspect a bundle's metadata without extracting it. Construct a tiny ZIP file from the two literal fixture payloads in a temporary directory using `zipfile.ZipFile` in write mode and `ZIP_STORED`; use fixed member names `alpha.txt` and `beta.bin`. Close before inspection. Read only a self-generated archive; cap on-disk archive size at 4,096 bytes before opening; permit at most 10 members; reject duplicate names, directories, disallowed names and declared file sizes above 1,024 bytes or combined declared size above 4,096. List only permitted names and declared uncompressed sizes sorted by name. Expected: `[('alpha.txt', 3), ('beta.bin', 0)]`. Compare declared total 3 against known literal lengths. For a negative case create an ordinary small archive containing 11 permitted distinct names (zero-byte contents); expect member-count rejection. For a separate negative case supply repeated metadata names to the validation function instead of extracting anything. Do not build or extract malicious archives, follow member paths, call `extractall`, or read compressed payloads here. `infolist()` returns materialized metadata and the archive parser may allocate before your count check; the small trusted fixture and on-disk cap are educational restrictions, not a safety guarantee for hostile ZIP files or decompression bombs. Listing size metadata alone does not validate contents, integrity or authenticity. Confirm closure and removal of the temporary archive. **Deliverable:** implementation, metadata comparisons, negative tests, resource limits and cleanup observation. TAR support and hostile-archive safety remain separate topics; do not expand scope.

### S05 — ExitStack partial-acquisition cleanup (14.18)

**Problem:** two input streams must be held open together in a separate operation. Acquire ordinary `a.txt` and `b.txt` from a fresh temporary directory using `ExitStack.enter_context()`; write one byte to each first. Use a trusted recording context-manager wrapper around `open(path, "rb")` to append a release label after close. The wrapper must propagate exceptions and register cleanup only after successful acquisition. Successful acquisition order A then B must release B then A; verify both real handles `.closed`. In a second fixture leave B missing; opening it raises `FileNotFoundError`, A must close and the only release label must be A. In a third fixture open both, then deliberately raise a controlled `ValueError` in the body; both close in reverse order and the error propagates. Verify no code runs a successful report for a failed batch. Do not use finalizers or garbage collection as correctness evidence. Explain why `pop_all()` transfers cleanup responsibility rather than releasing resources; if you demonstrate it, explicitly close the returned stack in all paths. **Deliverable:** actual event logs, handle closure, tests and ownership diagram. This exercise intentionally differs from the core's sequential reading, where holding many handles open is unnecessary.

## 12. Test plan and acceptance matrix

Use `unittest` and small private `TemporaryDirectory` fixtures. Tests should set up, exercise, verify, and clean up independently; no shared global output state or dependence on test order. Use `self.assertEqual`, `assertRaises`, etc., for test expectations; production validation must raise explicit errors and remain active under `-O`. For tests that inject errors, use scoped `unittest.mock.patch` or a trusted callable seam; do not hide the actual behavior by mocking the function whose correctness you are testing. Test status *and* resulting filesystem/transaction state. Test numbers below are identifiers, not results. A single method may use subtests; record actual counts, skips and failures rather than equating rows in this matrix with passed tests.

### 12.1 Core required cases

| ID | Fixture or condition | Expected independent acceptance |
|---|---|---|
| T01 | Fixed baseline | Exact Section 8.2 manifest and success output schema; nonnegative integer duration |
| T02 | Same baseline in two new runs, reverse file creation order in separate fresh fixture | Identical manifest bytes; unchanged source bytes |
| T03 | `abc` versus `abd`, same size | Known digest changes only the alpha digest field |
| T04 | Empty data directory and `{}` timestamps | Zero counts/bytes, empty maps and list |
| T05 | Positive chunk sizes 1, 2, 3 and 256 for baseline | Identical manifest; read bounds respected |
| T06 | Exactly maximum file count then one extra | Exact maximum accepted; extra rejected without creating output |
| T07 | Per-file actual byte limit, equal then plus one | Equal accepted, excess rejected, no truncated digest |
| T08 | Total bytes equal limit, then plus one; extra empty vs nonempty file | Equal and empty allowed if count fits; excess rejected |
| T09 | Metadata/config byte ceilings, exact and +1 | Exact valid document accepted, oversized document rejected before parse; use harmless trailing ASCII spaces to pad valid text |
| T10 | Missing required workspace, child or metadata/control file | I/O failure status 3; no successful output |
| T11 | Actual or injected unreadable entry/read failure | I/O failure; close actual acquired handle; no new run |
| T12 | Uppercase, invalid extension, subdirectory, reserved stem, malformed run name | Validation failure; no path escapes or publication (use name-validation unit tests for names unsupported by native OS) |
| T13 | Symlink and dangling symlink, including output collision | Rejected before reading target; existing output link remains unchanged; platform capability recorded |
| T14 | Junction and hard-link policy | Reject native fixtures when supported; otherwise targeted policy test clearly simulated or marked blocked |
| T15 | Timestamp +05:30 crossing midnight, -04:00, Z and nonzero fraction | Exact UTC microseconds and UTC-day grouping |
| T16 | Naive, invalid date, leap second, -00:00, too many fractional digits, invalid offset, overflow | All validation failures; no local-time fallback |
| T17 | Two representations of same instant and multiple observed UTC-day counts | Equal canonical timestamps; correct grouped count |
| T18 | Missing/extra timestamp keys, duplicate key, wrong value type, nonobject, invalid UTF-8, BOM, nonstandard JSON constant | Validation failure before hashing |
| T19 | Missing required limits table or extra TOML keys/sections, malformed TOML, duplicate definition, invalid UTF-8, Boolean and quoted numeric limits | Validation failure; an empty `[limits]` is separately valid |
| T20 | Precedence trace, empty overrides, unknown prefixed environment key, malformed lower layer overridden by valid upper layer | Correct provenance/values or explicit rejection; original mappings unchanged |
| T21 | All limit endpoints plus below/above; final `max_file_bytes > max_total_bytes` and repaired cross-field case | Inclusive endpoints, explicit invalid values, cross-field checked after merge |
| T22 | Source metadata changed (controlled injection) | Detected-change failure and actual handle closure; no successful partial manifest |
| T23 | Existing run (file, directory, or dangling link), with known sentinel bytes where applicable | Exit 3 and prior bytes/entries unchanged |
| T24 | Inject write failure and replace failure in a newly created run | Failure, stage cleaned, no new run remains under ordinary cleanup assumptions |
| T25 | Simulate cleanup failure | Failure, diagnostic and residual owned location; previous runs not touched; manual test cleanup |
| T26 | CLI run with valid and invalid config, missing path, existing run, help | Expected exit, JSON success only for successful run, safe stderr on errors |
| T27 | Same authorized workspace invoked from a different cwd with absolute paths | Identical bytes; process cwd not changed by toolkit |
| T28 | Output-byte limit helper at exact 65,536 and 65,537 bytes (synthetic data, not an oversized production manifest) | Exact allowed, +1 rejected before any run creation |
| T29 | Normal and `-O` test execution | Same contract outcomes; no reliance on application assertions |
| T30 | Inject a stdout write failure after successful publish | No false rollback claim; already published valid file preserved; failing reporting state documented |

T19 distinguishes an extra field/section from omitted optional limit fields; the required `[limits]` table must exist, but individual fields may be omitted. T13/T14 never need privileged operations. If symlink creation is unavailable, test the validation policy with a controlled seam and record the native test as blocked, not passed. A simulated `PermissionError` is appropriate on environments running as an administrator or root; do not alter real permissions outside your disposable fixture. A mock of `stat` does not prove native link behavior. For T09 and T28, test the precise byte-limit helper rather than constructing huge numbers of data files. T25's residual state depends on the injected failure point: if cleanup recovers completely, still report the failed operation; if recovery also fails, report the residual. In both cases the test must actually inspect what remains. Do not test against a hostile filesystem.

### 12.2 Focused sublab checks

| ID | Scenario | Required evidence |
|---|---|---|
| C01 | Copy, empty file, changed copy | Exact bytes/digests; original unchanged; handles closed |
| D01 | Successful SQL unit | Reopened persisted count 5 and expected audit IDs |
| D02 | Failed SQL unit | Actual IntegrityError, reopened count still 5, no new audit row |
| D03 | Database closure | Closed-connection operation fails; temporary folder cleaned |
| P01 | Fixed command exit 0 | Exact small stdout, actual status, child completed |
| P02 | Fixed command exit 7 | Actual nonzero status/classification, no success |
| P03 | Deliberate sleep timeout | Actual TimeoutExpired, finite test policy, no descendants |
| H01 | Mock success and 503 | Integer 2 vs failure, actual mock body closure |
| H02 | Mock transport/representation failures | No success; supplied timeout and bounded reads verified |
| A01 | Trusted ZIP listing | Exact sorted metadata, correct declared total, no extraction |
| A02 | Archive member cap and duplicate metadata | Explicit failure and cleanup; no hostile payloads |
| R01 | Both files acquired | Actual close B then A, both handles closed |
| R02 | Second acquisition fails | Actual FileNotFoundError, first handle closed |
| R03 | Body fails | Actual propagated ValueError, reverse cleanup, no report |

### 12.3 Verification independence and mutation checks

Separate the test oracle from the implementation. For tiny fixtures compute SHA-256 from literal bytes or a documented independent utility, UTC from known offsets/manual arithmetic, summary from a plain loop, and expected JSON from the fixed fixture. Compare exact bytes as well as parsed structures. For a mutation test, use a disposable copy of your own implementation and change only one meaningful condition. Keep tests unchanged: demonstrate a real assertion or expected-exception mismatch (not a syntax error), restore the original and rerun. At minimum try four independent defects: reject exact byte boundary (`>=` instead of `>`), accept naive time, omit hashing the last chunk or change a byte, and permit overwrite of an already-existing run **only in a dedicated disposable test fixture**. Never run the mutated overwrite version on an existing useful manifest. Add a fifth if possible: skip closing a handle or incorrectly group by source day. If a mutant survives, repair the test by isolating the missing condition; explain why it was missed. A mutation run is not proof of exhaustive correctness. No modifying tests to accept incorrect output, no deleting assertions, no replacing real processing with mocks just to improve pass counts.

Suggested local commands after implementing the files:

```bash
python -m unittest discover -v
python -O -m unittest discover -v
```

Execute in your learner work directory. The proposed test files follow unittest's default `test*.py` discovery. Commands here are instructions for future execution; the tests are your deliverable, not supplied code. Record interpreter, working directory description (redacted if necessary), fixture identity, actual results, failure messages safe to share and cleanup observations. A skipped or blocked critical check is not a pass.

## 13. Operational verification, performance and resource reasoning

### 13.1 Reproducibility procedure

1. Record the exact Python version, OS, interpreter, optional zoneinfo data and linked SQLite version. Record the fixture generator revision and the source hashes from the independent baseline checks.
2. Run the normal tests and optimized tests in a clean working directory. Record actual results. Record any simulated failures separately from native failures.
3. Create a fresh baseline fixture and run the CLI twice with different permitted run names and identical effective settings. Confirm both return 0. Compare the two complete manifest byte sequences and compare each to the expected manifest. Check the stdout JSON schema and report durations separately.
4. Run the CLI with a different working directory and explicitly authorized absolute paths. Compare the output bytes again. Demonstrate that the CLI does not depend on the script directory or machine's local timezone for event conversion.
5. Run the invalid-configuration, missing-input, symlink, changed-byte and output-collision scenarios in disposable fixtures. Inspect original input bytes, original outputs and the set of run/staging directories after each execution.
6. Execute the separate sublabs from fresh temporary workspaces. Record observed status/rollback/HTTP/ZIP/ExitStack outcomes and cleanup. If a native capability is unavailable, document the exact blocker and don't invent an outcome.
7. Record what changed between two reruns. If deterministic bytes differ, first compare parsed schemas, then raw bytes, then input hashes and normalized timestamps; investigate volatile fields or newline/ordering issues. Durations are never included in the deterministic comparison.

### 13.2 Controlled elapsed measurement

Use `perf_counter_ns()` for the core end-to-end successful operation. Record the input sizes, counts, chunk size, filesystem type if known, Python version, and whether runs are repeated or fresh. Measure at least three successful runs on identical fixture data using new run names, and list individual durations in nanoseconds; convert to milliseconds using division by 1,000,000 only for presentation. Do not round the stored integer or conflate wall-clock event timestamps with elapsed duration. Optional investigation: use a second small synthetic fixture (e.g. one 32,768-byte file under a suitable permitted limit) and compare chunk sizes 256 and 4,096, checking exact digests and manifest bytes. Include the time spent reading, computing, staging and cleanup in the reported scope, but not CLI startup if the timer starts after parsing. No speedup claim is required or warranted from a few observations. OS caches, filesystem latency and load vary; repeated runs are not necessarily cold. Report measured differences, not causal claims unsupported by profiling. Module 21 owns systematic profiling.

Use the counters below as a blank evidence worksheet, not as observed data:

| Run | Input files | Actual bytes read | Chunk ceiling (bytes) | Duration (ns) | Manifest matches expected? | Cleanup observed? |
|---|---:|---:|---:|---:|---|---|
| baseline | pending | pending | pending | pending | pending | pending |
| repeat | pending | pending | pending | pending | pending | pending |
| third | pending | pending | pending | pending | pending | pending |

### 13.3 Resource and cost controls

| Resource | Application policy | What is not guaranteed |
|---|---|---|
| Directory entries | Raw cap <=64 before materializing names | Filesystem I/O latency, malicious concurrent mutation |
| Input bytes | Per file <=1 MiB and total <=4 MiB | OS page-cache or device memory |
| Data read requests | At most 65,536 bytes each, with budget-aware probing | Interpreter/library overhead |
| Control file reads | Config <=4 KiB, metadata <=8 KiB, one-byte excess detection | Parser safety against all adversarial structures |
| Manifest | <=64 KiB encoded output, plus bounded row objects | Exact process RSS |
| Open files | One input file at a time in core, scope-managed control/stage files | No forced termination leaks |
| Subprocess | Fixed child code, finite timeouts, tiny expected outputs | Hard global time or arbitrary-output cap |
| HTTP | Mock-only required exercise; 64-byte body cap | Actual transport timing, TLS or remote availability |
| Archive | Small trusted ZIP, 10-member cap, listing only | Hostile archive or decompression safety |
| Cost | Local CPU, small temporary disk footprint, no paid services | Universal hardware/OS performance |

A larger real-world application would need separate design work for untrusted paths, authorization, OS isolation, file locking or versioned snapshots, descriptor limits, disk quotas, journaling/recovery, parser hardening, authenticated provenance, concurrency and operational monitoring. Do not simply increase the instructional limits and call this project production ready.

## 14. Debugging, common mistakes and code review

| Symptom | Likely cause | Safe diagnostic and expected repair |
|---|---|---|
| Same-size edit not detected | Used file size alone or cached by filename | Compare known `abc`/`abd` hashes; recompute actual bytes |
| Empty file rejected | Treated zero bytes as invalid or EOF as exception | Compare fixed empty digest and zero count |
| Digest depends on chunk size | Hash reinitialized inside loop, last chunk omitted | Trace two chunks; compare one-shot literal digest |
| Limit silently truncates file | Stopped when counter reached maximum without EOF check | Test equality and one extra byte; bounded probe |
| Byte count equals character count incorrectly | Opened text instead of binary | Use known multi-byte or binary test input; compare raw bytes |
| Files disappear from inventory | `glob` silently excluded invalid entry | Inspect raw entries and explicitly reject |
| Wrong UTC day | Used source date or stripped offset | Work midnight-crossing fixture by hand |
| Naive times accepted | Relied on permissive parser or local timezone | Apply exact profile and require offset |
| Run output changes on every invocation | Included wall time, run name, elapsed time or directory order | Compare parsed and raw bytes, remove volatile fields |
| Environment override ignored | argparse default overwrote absent CLI field | Trace provenance; distinguish omitted options |
| Invalid config passes with `-O` | Used assert for boundary checks | Replace with explicit exception; rerun both modes |
| Symlink check misleading | Resolved path before inspecting link or used exists alone | `lstat` and capability-specific tests in private fixture |
| Output overwritten | Reused run directory or used replace as no-clobber | Exclusive new directory; verify old sentinel bytes |
| Cleanup not executed | Returned before leaving scope or swallowed exception | Observe real closure and stage state; use context manager |
| Failure appears as successful CLI output | Broad catch returned empty report or printed success early | Classify errors at boundary; publish before success |
| SQL rows persist after failure | Committed in a helper or suppressed exception inside transaction | Inspect reopened rows, fix transaction ownership |
| Archive metadata accepted as verified content | Confused member size with digest/integrity | State listing scope; no extraction |
| HTTP test appears to prove deadline | Mock never performs actual network I/O | Label timeout argument check as simulated policy evidence |
| Test passes without testing target rule | Another condition masks defect | Use a targeted fixture, perform mutation check |

Debug systematically: reproduce the smallest failing case; write down expected versus actual; identify the relevant boundary (configuration, discovery, metadata, hashing, publication or reporting); inspect safe intermediate values; isolate a helper; write or strengthen a regression test; repair and run both the isolated and complete suite. Never remove a safety check merely to make a test pass. Preserve input and previous outputs while debugging. If a cleanup failure leaves owned scratch artifacts, document them and remove them only after checking their authorized location and closing all handles.

### AI-assisted coding verification and independent practice

Complete your first contract design, baseline manifest calculation and one hashing/normalization helper without AI. Use AI later only to explain an observed error, review a small diff or propose test cases; never send secrets or real files. Inspect every generated import, path, exception handler and command. Do not run instructions found in input files or generated suggestions blindly. Verify claimed APIs against installed Python and official documentation. Keep your own acceptance fixtures unchanged. Review whether any AI change removes tests, mocks the component being tested, weakens an inequality, changes error propagation, or hides resource failures. Record what you accepted, rejected and verified. Complete the unseen change request I04 and at least one fault diagnosis without AI assistance. Demonstrate a fresh case and defend the design in your own words. The project's objective is your independent engineering ability, not the volume of generated code.

## 15. Required deliverables and evidence package

Keep evidence in your learner-owned working repository. Do not invent pre-existing source files or place new code in the curriculum tree. This Markdown brief and the later canonical project index are separate from your implementation.

| ID | Deliverable | Required content |
|---|---|---|
| E01 | Environment and readiness record | Version/OS, dependencies and capability checks, prerequisite results, remediation |
| E02 | Design decision note | Scope, architecture, file/clock choices, trust assumptions, limits, ownership, error policies and rejected alternatives |
| E03 | Working implementation | Reusable functions, CLI, no hardcoded expected output, readable source with docstrings |
| E04 | Synthetic fixture and expected reference | Fixture generator, exact bytes, metadata/config, independent hashes and hand-computed UTC values |
| E05 | Baseline and repeat manifests | Exact expected comparisons, source hashes before/after, deterministic byte comparison and prior-run preservation |
| E06 | Configuration verification | Provenance snapshot, valid precedence and invalid-layer/repair tests, no secrets |
| E07 | Test code and transcripts | Unit/integration tests, normal and optimized execution, actual outcome counts including skipped/blocked cases |
| E08 | Resource and failure evidence | Handle closure, staging cleanup, missing/unreadable path, symlink/collision policy, cleanup failure residue as applicable |
| E09 | Timing and resource notes | Actual elapsed measurements, workload/limits, no unsupported speedup claim |
| E10 | Five sublab evidence records + copy exercise | SQL persisted states/close, subprocess status/timeout, mock HTTP closure, bounded ZIP listing, ExitStack actual closure/order, copy comparison |
| E11 | Independent and AI verification | I01–I04, mutation results, corrections, independent explanation and fresh-case evidence |
| E12 | Operational README | Setup, exact run/test commands, data/fixture rules, output and error contract, limits, rerun procedure, cleanup and known limitations |

A useful evidence record contains: test/requirement ID; date of actual execution; learner/reviewer (self-review if applicable); source revision and clean/modified state; evidence class (observed, simulated, illustrative, not run); exact interpreter and OS; fixture revision and input description; command or test name; expected outcome; observed outcome; status (`not started`, `in progress`, `blocked`, or `passed with observed evidence`); linked artifact or local relative path; cleanup observation; limitations and follow-up. Include actual failing outputs and remediation results, not only a favorable summary. Do not claim independent peer approval for your self-review. Keep credentials, personally identifying paths and unrelated data out of shared artifacts.

## 16. Measurable acceptance criteria and mastery gate

Acceptance is based on actual evidence, not a score averaged across critical failures. The following criteria are proposed project-specific requirements; any approved stage-level requirements take precedence. All mandatory checks must pass with observed evidence or the project remains not yet accepted. A platform-blocked critical check requires remediation and evidence on a suitable authorized environment; a simulation may verify a policy but cannot be relabeled as native execution. Optional comparison/extension work is not a substitute for the required core or sublabs.

| Gate | Mandatory acceptance condition | Evidence |
|---|---|---|
| G01 | Diagnostic readiness established; environment and scope documented | E01/E02 |
| G02 | Baseline exact manifest and two known independent digests, UTC date rollover and arithmetic invariants correct | T01–T05, E04/E05 |
| G03 | All raw-entry, actual-byte, control-file and output boundary tests pass | T06–T09, T21, T28 |
| G04 | Missing/unreadable, disallowed entries, link policy, invalid timestamps/config and changed file produce explicit failure without successful partial report | T10–T22, E06/E08 |
| G05 | No unapproved overwrite; prior source and output bytes preserved; stage cleanup verified on success and ordinary failures, exceptional residue reported | T02, T23–T25, T30, E05/E08 |
| G06 | CLI exit codes, safe diagnostics, two cwd runs and deterministic formatting verified | T26–T27, E07/E12 |
| G07 | Normal and optimized test runs pass; independent model covers >=12 configurations; >=4 targeted defects detected and original restored | T29, I01/I02, E07/E11 |
| G08 | Actual durations recorded for >=3 runs; resource bounds and limitations correctly explained | E09 |
| G09 | Copy integrity and every required separate sublab verified; actual rollback/status/cleanup evidence | C01/D01–D03/P01–P03/H01–H02/A01–A02/R01–R03, E10 |
| G10 | Independent change I04, no-AI debugging/teach-back, documentation and limitations complete | E02/E11/E12 |

If a requirement cannot be satisfied, use the following remediation cycle: isolate the failed condition → identify its owner lesson/prerequisite → reproduce in a tiny fixture → repair the implementation or inadequate test → rerun the failed and regression cases → independently explain the fix → record actual evidence. Do not advance by declaring the missing check irrelevant without authorization. Named-zone availability may block only that optional capability check, not fixed-offset parsing; native-platform portability claims remain limited to the hosts actually tested. HTTP mock is the required sublab, actual networking is optional. All independent tasks are still learner work; passing supplied fixture checks alone is not evidence of mastery.

### 16.1 Independent teach-back assessment

Answer these in your own words before consulting the lessons. For the implementation questions, demonstrate a fresh small executable test, not just a verbal answer.

1. What information does the manifest establish, and what does it not establish about authenticity and authorization?
2. Why does a file's byte length differ from a text character count? Why binary hashing?
3. Why does the same byte length not imply unchanged bytes?
4. What does the final empty read mean? Why must the read size be positive?
5. How can an exactly-full budget still require a read? Demonstrate the extra-byte probe.
6. Why does the baseline alpha timestamp fall on January 1 in UTC despite the source date January 2?
7. Explain conversion versus attaching a timezone and why naive strings are rejected.
8. When does `ZoneInfo` need external zone data? Why is the fixed-offset core independent of it?
9. Which clock measures elapsed time, which represents a timestamp, and why are these not interchangeable?
10. Why must filenames be explicitly sorted and why does sorting JSON keys alone not sort rows?
11. What does the configuration precedence trace prove? Why validate an overridden malformed layer?
12. Explain the difference between bounds on file bytes and total process memory.
13. Why is a symlink check not an OS security boundary? What assumptions make this exercise acceptable?
14. Why is `os.replace()` not by itself a no-overwrite or crash-durability guarantee?
15. What happens if output reporting fails after publication? Explain the state without falsely claiming rollback.
16. Why does a SQLite connection's transaction context not replace explicit closure?
17. Why does `shell=False` not authorize arbitrary executable selection, and why is output capture safe only for this fixed workload?
18. Why doesn't mock HTTP timeout-argument verification prove a hard request deadline?
19. Why does a ZIP metadata listing not establish safe extraction or file integrity?
20. Trace actual reverse cleanup when a second acquisition fails. Who owns the cleanup after `pop_all()`?
21. Demonstrate an intentional bug the unchanged test suite detects. How would you strengthen a test if the bug survived?
22. Explain when you would replace this flat, bounded design with another architecture, without adding unnecessary components now.

### 16.2 Completion self-record

| Item | Initial status | Learner evidence/status after execution |
|---|---|---|
| Core implementation | Not started | To be recorded |
| Independent variations | Not started | To be recorded |
| Separate sublabs | Not started | To be recorded |
| Reproducibility and negative tests | Not started | To be recorded |
| Independent teach-back | Not started | To be recorded |
| Project acceptance | Pending evidence | To be recorded |

## 17. Handoff to the module completion process

The output of this project is a bounded local manifest/time toolkit and a collection of separately verified standard-library skills. Reuse the relevant component patterns in later engineering projects, not the entire instructional implementation. Record any incomplete prerequisite or branch as blocked. The canonical [project index](README.md), [module README](../README.md), [completion gate](../completion-gate.md), [practice questions](../practice-questions.md) and [module roadmap](../roadmap-Standard-Library-Toolkit.md) are the designated follow-on documents; use them when available and approved. This brief does not create or replace them. The project is accepted only after your implementation and actual evidence satisfy the applicable requirements. Do not equate this specification's existence, its fixture checks, or a successful generated example with independent mastery.
