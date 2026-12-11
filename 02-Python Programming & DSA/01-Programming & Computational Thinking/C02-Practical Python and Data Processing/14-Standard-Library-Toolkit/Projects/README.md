# Projects — Standard Library Toolkit

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C02-Practical Python and Data Processing/`  
**Module:** `14-Standard-Library-Toolkit/`  
**Location:** `Projects/README.md` | Category 54/88 · Module 22/26

## 1. Start here

This is the **project orientation and navigation guide** for Module 14. Read it before beginning implementation, revisit it at each milestone, and complete its evidence record after the project. It is not an application, a completed project report, or the module-level README.

| Project | Purpose | Implementation status |
|---|---|---|
| [01 — Standard-library file and time toolkit](01-standard-library-file-and-time-toolkit.md) | Build a local file manifest and UTC timestamp-summary CLI, then verify separate library-specific exercises | Learner implementation not started; acceptance pending evidence |

The [project specification](01-standard-library-file-and-time-toolkit.md) is the detailed contract. Sections cited below refer to that document. Use its functional requirements F01–F10, non-functional requirements N01–N08, tests and acceptance gates rather than inventing a competing specification. If this index and the specification appear inconsistent, stop at the affected requirement, record the discrepancy and obtain a correction before treating either as approved. Applicable approved stage-level rules take precedence.

**Engineering problem.** A small dataset-processing team needs a reproducible record of which local files arrived, their byte lengths, their SHA-256 digests and the UTC days of their recorded events. Your tool validates an authorized flat directory, hashes the contents in bounded chunks, normalizes supplied event times, aggregates counts, and publishes deterministic JSON in a fresh run directory. It reports elapsed duration separately. This pattern supports dataset ingestion, experiment tracking and reproducibility in data and ML engineering. It does not prove dataset authenticity or authorization.

The required work consists of one core implementation, four independent tasks (I01–I04) and five focused sublabs (S01–S05). The core uses the standard library only. The sublabs demonstrate other libraries in isolation, not five additional runtime services. There is no required cloud account, public endpoint, GPU, paid API, database server, deployment framework or third-party package. The module roadmap's 40–60 hour estimate covers the whole module, not this README or the project alone. Progress by demonstrated ability, not hours logged.

## 2. Learning objectives and readiness

By completing the project independently, you should be able to:

- Select suitable standard-library utilities instead of reimplementing them unnecessarily; explain file paths, handles, bytes, metadata and ownership.
- Validate and merge configuration, reject invalid directory entries and timestamp metadata, and normalize offset-aware event times to UTC without relying on the machine timezone.
- Hash bytes incrementally, enforce actual byte budgets, and construct deterministic summaries using integer arithmetic and `Counter`.
- Stage and publish a report without replacing an existing run; demonstrate resource closure during success, partial acquisition and failure.
- Select an elapsed-time clock independently of wall-clock event data; describe measured time, resource consumption and platform limitations accurately.
- Demonstrate database rollback, fixed subprocess status and timeout, mock HTTP failure classification, trusted ZIP listing and reverse-order resource release in focused exercises.
- Build independent test oracles, verify normal and optimized execution, diagnose a deliberately faulty implementation and explain the design without AI.

### Prerequisite checklist

Read the specification §2 before writing code. A missing prerequisite is a readiness issue, not proof that the associated requirement is optional.

| Prerequisite | Demonstration to perform without copying |
|---|---|
| C01 types, loops, functions, collections and basic complexity | Trace a byte counter and aggregate two file extensions |
| Module 06 validation, exceptions and cleanup | Raise an explicit validation error under `python -O`; explain `finally` |
| Module 07 paths, binary file access, JSON, CLI, logging and environment | Read a three-byte file using two positive-sized chunks; explain stdout versus stderr |
| Module 08 imports and environment bridge | Select and identify the Python interpreter used for every command |
| Module 09 debugging and testing bridge | Run a small test suite, observe a failure, repair it, rerun |
| Modules 10 and 12 object/context/iterator concepts | Explain ownership, context exit and incremental consumption; use the narrow Module 14 examples for prerequisite previews |
| Module 14 technical lessons | Complete the core time, file, hash and configuration checks; complete the relevant SQL/network/cleanup prerequisites before the sublabs |

Record `ready`, `needs remediation` or `blocked` for each actual diagnostic in E01. If a prerequisite is unavailable, record its owner and defer the dependent activity rather than marking it passed. No advanced SQL or networking course is required for the core. Use the approved prerequisite map when available.

### Associated theoretical lessons

These are the exact relative lesson paths in the module. Use the lessons as references, not as a collection of solutions to paste together. The scope-decision column comes from the project specification §2.2.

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

The links assume this file is placed under the canonical `Projects/` directory and the lessons have been placed in their original subcategories. If you only have individual downloads, organize them according to the module tree before using relative navigation.

## 3. Environment, tools and working directory

Use Python 3.13; the curriculum reference interpreter is CPython 3.13.5. Record your actual patch version, implementation, OS, SQLite version and named-zone capability in E01. Windows, Linux and macOS are intended learning environments, not a claim of tested support on every filesystem or runtime. A terminal, text editor and an authorized local scratch directory are sufficient. Git may be used for source revisions and independent changes, but do not place credentials or sensitive fixture data in a public repository.

In the terminal, select your Python interpreter and run the following checks:

```bash
python --version
python -c "import platform, sys; print(platform.system(), sys.implementation.name)"
python -c "import sqlite3; print(sqlite3.sqlite_version)"
python -m unittest --help
```

Expect a Python 3.13 version, your actual operating-system/implementation names, a SQLite version if the module is available, and unittest help. The version strings are observations to record, not hardcoded expected answers. If `python` is not your chosen interpreter, substitute its actual command consistently (for example `py -3.13` on a compatible Windows installation). If SQLite is unavailable, S01 is blocked until a suitable authorized environment is available. The named-zone check in §8.3 may require system IANA data or an authorized `tzdata` installation, particularly on Windows. Fixed-offset conversion remains available without it; no silent installation or timezone change is required. A virtual environment is optional; if used, record its interpreter and use it consistently. No third-party HTTP client is required.

| Responsibility | Libraries/tools |
|---|---|
| Core discovery, metadata, safety and copying exercise | `pathlib`, `os`, `stat`, `shutil`, `tempfile` |
| Time and summary | `datetime`, `time`, `collections`, optional `zoneinfo` capability check |
| Hashing, config and structured output | `hashlib`, `tomllib`, `json`, `re` |
| CLI and ownership | `argparse`, `contextlib` |
| Testing and controlled injection | `unittest`, `unittest.mock` |
| Separate exercises | `sqlite3`, `subprocess`, `urllib.error`, `urllib.request`, `io`, `zipfile`, `contextlib` |

### Keep three different README files distinct

The canonical curriculum project directory has exactly two entries:

```text
Projects/
├── 01-standard-library-file-and-time-toolkit.md
└── README.md
```

This index belongs there. The module-level `../README.md` is a separate future module navigation document. Your operational README belongs in your own implementation workspace, along with source and tests; it is an E12 deliverable, not this index.

The specification §3.1 proposes the following **learner-owned layout**. None of the proposed Python files are supplied as a finished application by this index.

```text
file-time-toolkit-work/
├── toolkit.py
├── make_fixture.py
├── test_toolkit.py
├── test_sublabs.py
├── README.md
├── evidence/
└── fixture/
    ├── input/
    │   ├── alpha.txt
    │   └── beta.bin
    ├── timestamps.json
    ├── config.toml
    └── runs/
```

Create this outside the curriculum tree, in a fresh authorized private folder. Once created, record a learner-owned implementation location/revision in §10 below (or a safe link to that workspace). No implementation repository link is known at initial orientation; do not create a broken link to a hypothetical repository. Do not publish the fixture or code automatically. Document provenance of any additional data and any applicable license before sharing it; no project license has been specified by the curriculum.

## 4. Quick start — before and after implementation

### A. Create the baseline fixture (before writing the application)

1. Read [specification §§3–6 and 8](01-standard-library-file-and-time-toolkit.md) for the working environment and exact input/output contracts.
2. In a new learner work directory, save **only the supplied fixture creator from §8.1** as `make_fixture.py`. It is a setup helper, not the project solution.
3. Run the command from that work directory once:

```bash
python make_fixture.py
```

Expected stdout: `created fixture`. If `fixture` already exists, the helper intentionally fails rather than replacing it. Inspect a failed setup and use another new private work directory. Never delete or reuse an unknown existing directory. The `runs/` directory should initially be empty.

4. Independently record the byte lengths, expected hashes and UTC conversions from §8.2. Execute the two narrow API checkpoints in §8.3. Keep the expected manifest in your test evidence, not the production input. The baseline is synthetic and intentionally includes an empty file and a UTC date rollover.

| File | Literal bytes | Size | Expected event timestamp after UTC conversion |
|---|---|---:|---|
| `alpha.txt` | `b"abc"` | 3 | `2025-01-01T18:45:00.000000+00:00` |
| `beta.bin` | `b""` | 0 | `2025-01-02T06:00:00.000000+00:00` |

The recorded event times come from `timestamps.json`, not from filesystem modification time. The baseline manifest must have two entries in ascending filename order, total size 3, extension counts `{ ".bin": 1, ".txt": 1 }`, and UTC-day counts `{ "2025-01-01": 1, "2025-01-02": 1 }`. Use the exact hashes and full expected JSON in §8.2. For that fixture the manifest is **623 UTF-8 bytes, including its final LF**. This is a specified expected result, not a learner execution observation.

### B. Run your implemented CLI (only after the required code exists)

Once milestones 1–7 in §9 are implemented, run these commands from the learner work directory on the baseline fixture, with no conflicting `FILETIME_` environment overrides:

```bash
python toolkit.py --workspace fixture --run-name baseline
python toolkit.py --workspace fixture --run-name repeat --max-files 8
python toolkit.py --workspace fixture --run-name third
```

The first two commands are specified in §6.2; the third gives the third successful run required by §13.2. Each name must be new. The commands are **future implementation entry points**, not commands against a supplied `toolkit.py`. The baseline TOML sets `max_files=8`; the explicit override in the second command retains the same effective value. Confirm that effective limits remain identical across runs before comparing output. With a different invocation directory, use the authorized absolute script path and absolute workspace path, not a path relative to the script's original location.

A successful baseline run produces `fixture/runs/baseline/manifest.json`; stdout contains one JSON object on one logical line, e.g.:

```json
{"elapsed_ns":12345,"manifest":"runs/baseline/manifest.json"}
```

`12345` is illustrative, not an actual duration. The manifest path is relative to the workspace and uses `/`. The elapsed field is a nonnegative integer in nanoseconds, measured separately with `perf_counter_ns()`. The timer begins after argument parsing and before configuration I/O; it ends after successful publication and staging cleanup, before stdout serialization. Compare manifest **bytes**, not elapsed values. Runs must preserve inputs and earlier output. A collision is a failure; choose a fresh run name instead of deleting or overwriting a prior run.

| Exit status | Interpretation (specification §6.2) |
|---:|---|
| 0 | Successful publication and one success object; `--help` is a separate informational success |
| 2 | Usage, configuration, input-contract or resource-budget validation failure |
| 3 | Filesystem/input I/O, detected file change, output conflict, publication or cleanup failure |
| 1 | Unexpected internal failure |

On failure, no successful run object is emitted; diagnostics go to stderr using safe categories. A reporting failure after publication does not undo a valid published file. Follow the exact error and cleanup contract in §§6.2–6.3, including reporting any permitted residual newly owned location.

## 5. Contract and safety checkpoints

Do not implement the application from this short table alone; §§4–7 define the full behavior. Keep these checks visible during implementation and review.

| Contract area | Required checkpoint |
|---|---|
| Workspace | Authorized private, stationary local workspace; required `input/`, `timestamps.json`, `config.toml`, `runs/`. Flat input; strict lowercase ASCII `.txt`/`.bin` profile and reserved-stem rejection. Reject disallowed entries, symlinks, junctions, hard-linked regular files and nonregular files. Do not recurse or silently skip. |
| Configuration | Exactly one `[limits]` table, permitted fields only; precedence defaults → TOML → environment → CLI. Validate every supplied layer even if overridden; check cross-field relation after merge. Preserve provenance. Ignore unrelated environment keys; reject unknown `FILETIME_` keys. |
| Limits | See table below. Bound raw entries, actual bytes read, metadata/config reads, output bytes and simultaneous data streams. Exact boundary accepted; one over rejected. A zero-byte file is valid. |
| Time metadata | Strict UTF-8 JSON object exactly matching input names; reject duplicates and nonstandard constants. Required offset; reject naive strings, `-00:00`, leap seconds and invalid/overflowing times. Canonical UTC microseconds with `+00:00`. |
| Manifest | Schema version 1; sorted rows with `name`, `size_bytes`, `sha256`, `timestamp_utc`; total count/bytes and two frequency maps. Deterministic sorted-key JSON, indent 2, ASCII escapes, no NaN, one final LF. No volatile mtime, duration, run name or absolute paths. |
| Publication | Validate everything first; exclusively create new run; stage in temporary subdirectory of that run; close/verify stage, replace within owned directory, clean up. Report failures and residuals rather than delete unrelated data. |
| Verification | Actual byte counts, source hashes and metadata checks, deterministic bytes, real closure, independent expected values and safe diagnostics. Never infer correctness merely from exit status 0. |

| Field | Default | Inclusive range | Environment | CLI |
|---|---:|---|---|---|
| `max_files` | 8 | 1–64 | `FILETIME_MAX_FILES` | `--max-files` |
| `max_file_bytes` | 1024 | 1–1048576 | `FILETIME_MAX_FILE_BYTES` | `--max-file-bytes` |
| `max_total_bytes` | 4096 | 1–4194304 | `FILETIME_MAX_TOTAL_BYTES` | `--max-total-bytes` |
| `chunk_bytes` | 256 | 1–65536 | `FILETIME_CHUNK_BYTES` | `--chunk-bytes` |

The merged `max_file_bytes` must not exceed `max_total_bytes`. Fixed ceilings: TOML 4,096 bytes; timestamp JSON 8,192 bytes; timestamp string 40 characters; manifest 65,536 bytes including LF; at most one input data stream open in the core. Positive reads may require a one-byte detection probe at a byte boundary; consult §5.2. Do not treat a configured limit as a substitute for actual-byte enforcement.

### Safety boundaries

- Use only self-created synthetic data; never point the tool at production, system, shared, network-mounted or attacker-controlled folders. Do not operate on files outside the authorized workspace.
- Preserve input bytes and prior runs. Link inspection and before/after metadata checks are not a race-proof OS sandbox or snapshot. The workspace must remain stable during execution.
- Keep file operations bounded and close handles on all ordinary exits. Clean only resources you own. `os.replace()` can overwrite; the exclusive new directory is essential to this project's no-overwrite policy. Do not claim power-loss durability or multi-file atomicity.
- Do not log secret values, raw environment mappings, absolute personal paths, file contents or arbitrary exception text. Use safe failure categories and redact private evidence before sharing.
- Use the exact fixed subprocess commands and finite timeout in S02; no arbitrary command execution. S03 uses a mock, not a real URL request. S04 lists a tiny self-generated ZIP without extraction. No hostile payloads, public service or network scanning.
- A SHA-256 digest is integrity comparison evidence, not authentication. Streaming hashes do not make a materialized manifest constant-memory; document record/output bounds. Stop when a budget is violated rather than quietly relaxing it.

## 6. Recommended implementation sequence

Use the [milestones in specification §9](01-standard-library-file-and-time-toolkit.md). For each milestone, first predict outputs and failures, write or refine a test, implement a small reusable component, run the checks and record observations. Do not move a failure into a later layer merely to make an earlier test pass.

| Step | Work | Exit evidence before proceeding |
|---|---|---|
| 1 — Contracts and versions | Set up learner workspace, fixture, ADR and readiness | E01/E02; explain component ownership and no overwrite |
| 2 — Configuration and CLI | Parse and validate each layer, then merge | §8.4 provenance trace, invalid overridden scalar, repaired cross-field case |
| 3 — Inventory and timestamps | Bound enumeration; inspect native entries; strict metadata | Order independence, UTC rollover, invalid metadata prevents processing |
| 4 — Hashing | Read positive bounded chunks; check actual bytes/EOF/metadata | Known digests, boundary and injected read-failure closure |
| 5 — Manifest | Aggregate, validate invariants and serialize | Exact expected JSON; empty and multi-day tests |
| 6 — Publication and duration | Own a new run directory; stage/close/replace/cleanup | Identical repeat bytes, collision preservation, failure residue checks |
| 7 — Integration and documentation | Wire CLI; run from two cwd; exercise failures | T01–T30, operational README, test transcripts and remediation |

Prefer a simple function-based implementation with independently testable boundaries. A database and an HTTP client are deliberately absent from the core. Explain which functions own resources and which only borrow them. A larger architecture is not necessary for this bounded workload.

### Independent work and focused sublabs

These are required separate learner activities, not optional substitutes for core correctness. Use §10 for the independent tasks and §11 for the exact exercise fixtures, limits and acceptance outcomes. Do not count the core manifest as completion of the sublabs.

| ID | Task | Evidence to produce |
|---|---|---|
| I01 | Boundary-focused fixture generator | At least 12 independently calculated report configurations |
| I02 | Byte-budget proof and metadata change | Positive read caps, EOF/extra-byte behavior, actual closure after injected failure |
| I03 | Copy and organization integrity | Equal original/copy bytes, altered copy detected, original preserved, metadata caveat |
| I04 | Unseen change, private experimental branch | Independently implement `--max-output-bytes`; exact and one-below encoded-length tests, diff, regression results; keep baseline unchanged |
| S01 | SQLite rollback and close | Actual persisted count 5 after duplicate-audit failure, audit IDs `initial`, `ok`; explicit close |
| S02 | Fixed subprocess status and timeout | Actual exit 0 with `42\n`, exit 7, actual `TimeoutExpired` |
| S03 | Mock HTTP failures | Mock success count 2, HTTP 503, transport/invalid-body failures, finite timeout argument and actual mock-stream closure; no real request |
| S04 | Trusted ZIP listing | Exact sorted metadata for `alpha.txt` (3), `beta.bin` (0); reject excess members/duplicates; no extraction |
| S05 | ExitStack dynamic cleanup | A then B acquired, B then A released; missing B closes A; body failure propagates after reverse closure |

I04 must be completed without AI. Do not change the accepted core contract to accommodate the experiment. S01–S05 can be developed after their prerequisite lessons, but acceptance requires all of them and I01–I04. Optional HTTPX/Requests comparison or real loopback exercise does not replace the specified mock test. A blocked critical sublab is not a passed sublab.

## 7. Test commands, reproducibility and acceptance

Write your own `test_toolkit.py` and `test_sublabs.py` in the learner workspace. Run after tests exist:

```bash
python -m unittest discover -v
python -O -m unittest discover -v
```

`unittest` discovery uses `test*.py` by default. Inspect the actual discovered test count; a successful command with zero tests is not acceptance. Use explicit exceptions in application validation, not `assert` (optimized execution can remove assertions). Isolate every fixture with a fresh temporary directory and do not share mutable output across tests. Controlled failure injection is allowed, but verify actual state/closure where required; do not mock the behavior being assessed. Record simulated versus native outcomes separately.

### Test navigation

The complete acceptance matrices are in [specification §12](01-standard-library-file-and-time-toolkit.md), not reproduced here. Use these IDs when writing tests and recording evidence:

| Required case IDs | Focus |
|---|---|
| T01–T05 | Exact baseline, repeatability, same-size change, empty inventory, chunk sizes |
| T06–T09, T21, T28 | Entry, byte, control-file, config and output limits (equal and one beyond) |
| T10–T14, T22 | Missing/unreadable entry, disallowed name, link policy, detected file change |
| T15–T20 | UTC conversion, invalid times, JSON/TOML schema and precedence |
| T23–T25, T30 | Output conflicts, write/replace/cleanup and reporting failures |
| T26–T27, T29 | CLI status and diagnostics, cwd independence, normal and optimized execution |
| C01 | Copy integrity |
| D01–D03, P01–P03, H01–H02, A01–A02, R01–R03 | Five sublab acceptance matrices |

The brief defines **30 core and 14 copy/sublab case IDs**. These are requirements, not an observed test count. Each can map to multiple tests or subtests. Test I01 against a separate reference, not the production function itself. For example, compare one-shot hashes of known literal bytes and hand-computed UTC values to actual results; compare exact JSON bytes as well as parsed data. In a disposable implementation copy, demonstrate that unchanged tests detect at least four meaningful injected defects (§12.3), restore the original and rerun. If a defect survives, strengthen the test, record the weakness and retest; never weaken expected output to hide an implementation failure.

Repeat the baseline on identical data with three new run names. Record actual nanosecond durations, effective configuration, file count, actual bytes and comparison results (E09). Compare at least two manifest files byte-for-byte and verify independent known expected bytes. From another cwd, test authorized absolute script/workspace paths. Compare source hashes before and after, verify pre-existing output preservation and inspect residual directories after failure. Follow §13 for reproducibility, resource notes and measurement scope; do not extrapolate a few timings to production throughput or memory usage.

### Acceptance gate navigation

All ten project gates in [specification §16](01-standard-library-file-and-time-toolkit.md) are mandatory. The following table is a concise navigation aid, not an alternative grading system.

| Gate | Required condition | Evidence |
|---|---|---|
| G01 | Readiness, environment and scope established | E01/E02 |
| G02 | Baseline exact manifest, independent digests, UTC rollover and totals | T01–T05, E04/E05 |
| G03 | Input, control-file, byte and output boundaries correct | T06–T09, T21, T28 |
| G04 | Invalid/unreadable/changed input fails without successful partial report | T10–T22, E06/E08 |
| G05 | No unapproved overwrite; preservation and cleanup verified | T02, T23–T25, T30, E05/E08 |
| G06 | CLI, safe diagnostics, two cwd and deterministic formatting | T26–T27, E07/E12 |
| G07 | Both test modes; ≥12 independent configurations; ≥4 meaningful defects detected and original restored | T29, I01/I02, E07/E11 |
| G08 | ≥3 actual successful timings; resource bounds/limitations explained | E09 |
| G09 | Copy exercise and all five sublabs; observed status, rollback and closure | C01 and D/P/H/A/R cases, E10 |
| G10 | I04, no-AI fault diagnosis and teach-back, documentation and limitations | E02/E11/E12 |

Averages and percentages cannot compensate for a failed mandatory gate. Native capabilities that are unavailable must be marked blocked if required; a policy simulation is not native execution. The named-zone check alone may be deferred without blocking the fixed-offset core. This project's acceptance is not the module or stage completion gate, and a self-review is not independent peer approval.

## 8. Deliverables and evidence package

Keep the following records in the learner-owned workspace (see §15). The IDs are canonical to the project brief; suggested filenames are not new curriculum files or mandated repository names. Link actual artifacts from your own operational README after creation.

| ID | Deliverable | What the evidence must demonstrate |
|---|---|---|
| E01 | Environment and readiness | Exact runtime/OS, capabilities, prerequisite diagnostic and remediation |
| E02 | Design decision note | Scope, ownership, clocks, limits, safety and rejected alternatives |
| E03 | Working implementation | Reusable functions and CLI; not hardcoded fixture answers |
| E04 | Synthetic fixture and independent reference | Exact input bytes, config, timestamps, expected hashes and UTC values |
| E05 | Baseline and repeat manifests | Byte comparisons, source preservation and earlier-run preservation |
| E06 | Configuration verification | Effective snapshot/provenance, precedence and invalid-layer tests |
| E07 | Tests and transcripts | Both execution modes, actual counts/failures/skips and environment |
| E08 | Resource and failure evidence | Real closure, collision, links, I/O errors, staging cleanup and residue |
| E09 | Timing and resource notes | Three or more measured runs and bounded-resource reasoning |
| E10 | Copy and five sublab records | Actual required rollback/status/cleanup and simulated HTTP evidence |
| E11 | Independent and AI verification | I01–I04, mutation tests, corrections and independent explanation |
| E12 | Operational README | Actual setup/run/test commands, data rules, output/error contract, limits, recovery and cleanup |

For each evidence item record its requirement/test ID, actual execution date, learner/reviewer, source revision and clean/modified state, runtime/OS/dependencies, fixture identity, command or test name, expected result, observed result and exit status, failures/skips/blocked checks, artifact location and cleanup. Label evidence `observed`, `simulated`, `illustrative` or `not run`; keep this separate from the progress state. Do not copy example outputs into the observed column. Retain failures and correction history, not just the final successful transcript. Follow approved shared templates when available. Redact identifying paths, secrets and unrelated data.

## 9. Troubleshooting, independent verification and remediation

| Symptom | What to examine first |
|---|---|
| Python command or module unavailable | Interpreter selection, actual version and capability record (E01); do not change the global installation blindly |
| Fixture setup fails because directory exists | Existing entry is protected; use a fresh work directory rather than delete an unknown folder |
| Validation exits with status 2 | Check the exact file grammar, timestamp profile, config schema and override provenance in §§5–6 |
| Correct hash for first file only or wrong total | Trace actual bytes and EOF probes; check per-file and shared total limits (14.12, I02) |
| UTC grouping differs | Convert to UTC before extracting day; don't use mtime or source day (14.01) |
| Repeat manifest differs | Compare parsed fields and raw bytes; check sort order, LF, volatile fields and source bytes |
| Status 3 or leftover owned staging | Identify I/O/replace/cleanup stage, inspect only private owned resources, preserve previous runs and follow §6.3; report residue |
| Tests pass only without `-O` | Find production `assert` used for validation; replace with explicit exception and rerun |
| All tests pass suspiciously quickly | Confirm discovered tests actually exercise real logic; inspect mocks, assertions and mutation results |
| Sublab appears complete but resource is open | Check actual `.closed`/closed-connection operation, reverse-order events and cleanup even on failure |

Use the failure cycle in §16: isolate → identify owner lesson → reproduce with a tiny private fixture → repair implementation or test → rerun failed and regression cases → explain the fix independently → record evidence. If blocked, record the exact missing capability, remediation and remaining verification. Do not hide a failure by widening limits or removing tests.

AI can support explanations and reviews after your own attempt. Verify every suggestion against the contract and your unchanged acceptance fixtures. Do not submit code you cannot explain. Specifically review changes for weakened boundary comparisons, skipped validation, altered tests, unnecessary mocks, hidden commits or ignored cleanup. I04 and at least one fault diagnosis must be completed without AI. Complete all 22 teach-back questions in §16.1 independently; where a demonstration is requested, show a fresh executable case and negative test. An answer copied from a lesson or an AI-generated transcript does not establish mastery.

## 10. Project progress record and next steps

This table starts as a blank learner record, not a quality assurance report. Use `not started`, `in progress`, `blocked`, or `passed with observed evidence` for activity status. The initial statuses are placeholders pending actual learner evidence; update after work. Do not change source requirements or approved documents as part of updating progress.

| Activity | Initial status | Actual evidence location / blocker / date |
|---|---|---|
| Readiness and environment | not started | — |
| Milestones 1–7 | not started | — |
| I01–I04 | not started | — |
| S01–S05 | not started | — |
| Core and focused tests, both modes | not started | — |
| Reproducibility, timing and failure evidence | not started | — |
| Independent teach-back and remediation | not started | — |
| E01–E12 evidence package | not started | — |
| Project acceptance G01–G10 | pending evidence | — |

**Learner implementation location/revision:** not yet recorded (replace with your actual safe relative link or authorized repository reference).  
**Operational README and acceptance evidence link:** not yet recorded.  
**Actual learner/reviewer and review date:** not yet recorded.

When G01–G10 have all passed with the required evidence, record actual outcomes and use the following module-level documents **when available and approved**. They are distinct scheduled files; the links are reserved for their original paths and do not imply the files already exist or have been approved.

| Document | Use |
|---|---|
| [Module README](../README.md) | Module scope and study navigation (55/88, 23/26) |
| [Module completion gate](../completion-gate.md) | Verify all lesson and project mastery requirements (56/88, 24/26) |
| [Practice questions](../practice-questions.md) | Retrieval, independent exercises and remediation (57/88, 25/26) |
| [Module roadmap](../roadmap-Standard-Library-Toolkit.md) | Dependency-aware study plan (58/88, 26/26) |

The next documentation file is the module-level README. Learner progression remains governed by actual prerequisite, project and module acceptance evidence. Reuse the verified patterns in subsequent log investigation, validation, API collection, streaming and plugin execution work; do not assume this small private-workspace exercise is ready for production deployment. A completed project index, a verified specification fixture or a passed demonstration is not a completed learner implementation.
