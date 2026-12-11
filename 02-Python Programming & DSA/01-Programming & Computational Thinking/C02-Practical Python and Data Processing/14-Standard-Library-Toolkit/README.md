# Module 14 — Standard Library Toolkit

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C02-Practical Python and Data Processing/`  
**Module:** `14-Standard-Library-Toolkit/`  
**Location:** module-root `README.md` · Category 55/88 · Module 23/26  
**Teaching baseline:** Python 3.13 (reference execution environment: CPython 3.13.5)  
**Original roadmap study estimate:** 40–60 focused hours including the module project. See the scheduling discrepancy in §4 before planning your study time.

## 1. Start here — purpose and scope

This is the module landing page. Read it before beginning the technical lessons, revisit it at each subcategory checkpoint, and use it to locate the project and completion materials. The central objective is **choosing the right Python utility instead of reinventing it**. You will progress from selecting a suitable library for a small calculation to composing a bounded, reproducible data-processing application that handles failure and cleans up its resources.

The standard library is the set of modules distributed with Python, subject to build and platform availability. It provides reusable implementations for common tasks. It does not automatically make an application correct, secure, portable or efficient. For example, a collection may have the wrong lifetime policy, a file operation may overwrite existing data, a database operation may leave a transaction open, and a network read may outlive the intended elapsed-time budget. Your responsibility is to select an API according to its contract and verify its behavior under both success and failure.

This module connects the error-handling and resource-management skills in Module 06 and structured file/CLI skills in Module 07 to practical engineering libraries. It introduces synchronous HTTP clients as a deliberately scoped third-party exception to the standard-library focus. It is not a comprehensive algorithms course, production database course, cryptography course, web framework course or concurrency course.

### Learning outcomes

By the end, independently demonstrate the following abilities, with observed evidence rather than a self-rating:

- Normalize aware event timestamps and choose an appropriate elapsed-time clock; distinguish approximate measurements, decimal arithmetic and exact rational values.
- Generate reproducible synthetic inputs and interpret sample versus population statistics without silently accepting invalid data.
- Choose specialized collections, bounded caches, priority extraction and lazy iterator pipelines; explain ordering, exhaustion, mutation and resource trade-offs.
- Perform portable file operations, manage temporary resources, inspect trusted archives and execute fixed external commands safely.
- Use parameterized SQL, preserve a logical transaction invariant and separately close connections and cursors.
- Distinguish hashes, authentication tags, secure randomness and identifiers; validate typed configuration and source precedence without exposing secrets.
- Build a bounded local HTTP client, classify failures and verify cleanup; distinguish operation timeouts from an overall elapsed budget.
- Explain aliasing, weak ownership and context-local binding; compose acquired resources and handle partial acquisition failures.
- Integrate these skills in the project, defend design decisions, reproduce results and independently repair a defect without AI.

**Learning status:** The presence of generated lesson text, examples or project specifications does not establish your competency. Record your own execution and assessment results as you work. The module completion gate and applicable approved stage governance determine readiness, not a progress percentage or the estimate above.

## 2. Prerequisites and readiness diagnostic

Use this diagnostic before entering each relevant branch. The foundational material belongs to its original modules; this README does not replace it. Complete the relevant bridge even when its module number is higher than 14. Do not interpret file-number order as a prerequisite waiver.

| Prerequisite owner | What you need | Independent check and remediation if blocked |
|---|---|---|
| Computer fundamentals / terminal and OS basics | Files, folders, current directory, processes and shell | Locate a private scratch folder, identify the interpreter and explain a child process. Revisit the corresponding computer-system and terminal lessons. |
| C01 programming foundations | Types, functions, control flow, lists/dicts/sets/tuples, equality, sorting, basic complexity | Write a count-and-group function using a loop; predict its result on empty input; explain the difference between assignment and mutation. Revisit the relevant C01 functions, numeric or collections lesson. |
| Module 06 — Exceptions, Validation and Resource Management | Specific exceptions, `try/finally`, `with`, boundary validation and failure policy | Open a synthetic file in a context, raise a controlled exception and inspect closure; explain why `assert` is not input validation. Revisit 06.05, 06.07 and 06.08. |
| Module 07 — Text Files, Structured Data and CLI Programs | Paths, text/bytes, encoding, JSON, incremental I/O, arguments, streams and configuration | Parse a small UTF-8 JSON file, reject an invalid field, use portable paths and separate stdout from stderr. Revisit 07.02, 07.05, 07.12, 07.04, 07.07 and 07.09 as appropriate. |
| Module 08 — import/environment bridge | Imports, interpreter selection, virtual environments and package installation | Import a standard module, identify the interpreter used by pip, and explain why the HTTPX package is external. Complete the relevant dependency bridge before 14.19. |
| Module 09 — tests and debugging bridge | Unit tests, failure reproduction, fixtures and meaningful assertions | Write one positive and one negative `unittest` test with independently calculated outcomes; deliberately break the function and see a test fail. |
| Modules 10 and 12; Module 13 object-model bridge for 14.16 | Object identity, mutable references, callable/decorator syntax, iterators/generators and context-manager protocol | Draw two aliases to a nested list, predict a mutation, exhaust an iterator and explain `__enter__`/`__exit__`. Complete the corresponding object/context lesson before SC07. |
| Basic SQL awareness | Tables, rows, simple predicates, keys | Explain the difference between a single SQL statement and a transaction; use synthetic rows only. SC04 teaches the Python integration; deeper SQL belongs downstream. |
| Basic networking awareness | IP, port, client/server, TCP stream and HTTP concepts | Explain how a request can connect successfully but fail at HTTP or application level; review networking fundamentals before SC06. |
| Basic byte representation (15.01 preview when needed) | `str` versus `bytes`, UTF-8, byte counts | Encode a non-ASCII string and explain why character count differs from byte length. Review the prerequisite before hashing or protocol exercises. |

Use one evidence entry per diagnostic: topic, input, predicted result, actual result, test command, status and next action. A failure is a prerequisite gap to remediate, not permission to remove the topic. Advanced branches may remain blocked while you complete independent ready branches, but all required branches must ultimately be verified. Do not bypass environment restrictions to complete a test.

## 3. Complete original module tree

The following structure is unchanged. There are seven subcategory directories and one project directory; 20 numbered technical lessons, one project specification, one project index and four module-root supporting files (including this README) make 26 Markdown files. The numbers embedded in filenames are original identifiers, not the sequential study positions.

```text
14-Standard-Library-Toolkit/
├── SC01-Time-Numeric-and-Statistical-Utilities/
│   ├── 01-datetime-timezones-and-timestamps.md
│   ├── 04-math-decimal-fractions-and-numerical-utilities.md
│   ├── 05-time-monotonic-perf-counter-and-duration-measurement.md
│   └── 13-random-and-statistics.md
├── SC02-Collections-Iteration-and-Functional-Utilities/
│   ├── 02-counter-defaultdict-and-deque.md
│   ├── 03-functools-cache-and-partial.md
│   ├── 06-bisect-heapq-and-sorted-collection-utilities.md
│   ├── 07-itertools-and-iteration-recipes.md
│   └── 08-operator-and-functional-composition.md
├── SC03-Filesystem-Archives-Processes-and-Portability/
│   ├── 09-shutil-tempfile-zipfile-and-tarfile.md
│   ├── 10-subprocess-and-running-external-commands-safely.md
│   └── 17-pathlib-os-and-platform-portability-review.md
├── SC04-Database-Access-and-Transaction-Lifecycle/
│   ├── 11-sqlite3-embedded-database.md
│   └── 20-database-connections-transactions-commit-rollback-and-resource-cleanup.md
├── SC05-Security-Identifiers-and-Configuration/
│   ├── 12-hashlib-hmac-secrets-and-uuid.md
│   └── 14-tomllib-and-configparser.md
├── SC06-Networking-and-HTTP-Clients/
│   ├── 15-urllib-sockets-and-http-server-basics.md
│   └── 19-practical-http-clients-with-requests-or-httpx.md
├── SC07-Object-Copying-Context-and-Resource-Composition/
│   ├── 16-weakref-contextvars-and-copy.md
│   └── 18-contextlib-resource-composition-and-cleanup-recipes.md
├── Projects/
│   ├── 01-standard-library-file-and-time-toolkit.md
│   └── README.md
├── README.md
├── completion-gate.md
├── practice-questions.md
└── roadmap-Standard-Library-Toolkit.md
```

## 4. Recommended learning sequence and file-by-file navigation

Study in the order below, after completing the indicated prerequisites. The numbers in the first column are the module positions (not the original lesson filename numbers). The **40–60 hour** estimate is a roadmap planning range, not a promise that every learner will finish in that time. Revisit configuration (14.14) before using it in a file workflow, pathlib/os (14.17) before an archive workflow if necessary, and contextlib (14.18) when composing the earlier resources. These dependency revisits are allowed without renumbering any file.

**Scheduling discrepancy:** The original roadmap assigns 40–60 hours to the module including the project. The twenty delivered lesson headers individually suggest ranges totaling 86–127 hours, some excluding additional independent work. These estimates do not reconcile. Preserve both as estimates, not measured durations or revised approved policy. Plan from your diagnostic and actual progress; do not compress practice to meet the smaller estimate. The module roadmap review should explicitly resolve the discrepancy before freeze.

Relative links assume files are placed at their original paths. If a lesson was delivered as an individual download, place that exact file in the indicated subcategory before following its link. Supporting files that have not yet been generated will become navigable when delivered.

### SC01 — Time, numeric and statistical utilities

`SC01-Time-Numeric-and-Statistical-Utilities/`

Separate event time, elapsed time, numerical representation and descriptive statistics.

| Position / lesson | What to learn | Independent evidence | Prerequisites and engineering boundary |
|---|---|---|---|

| 01/26 · [Date/time, timezones and timestamps](SC01-Time-Numeric-and-Statistical-Utilities/01-datetime-timezones-and-timestamps.md) | Aware datetimes, ISO text, UTC, ZoneInfo, offsets and DST ambiguity. | Normalize three offset-bearing events; reject naive input; demonstrate a repeated/missing local time using a synthetic case. | 07.05; record timezone-data capability; do not guess an unknown timezone. |

| 02/26 · [Math, Decimal and Fraction](SC01-Time-Numeric-and-Statistical-Utilities/04-math-decimal-fractions-and-numerical-utilities.md) | Finite floats, approximate comparisons, stable sums, decimal rounding and rational values. | Choose types for sensor values, exact decimal amounts and ratios; test rounding and invalid input. | C01 numeric types; tolerances do not replace exact invariants. |

| 03/26 · [Clocks and duration measurement](SC01-Time-Numeric-and-Statistical-Utilities/05-time-monotonic-perf-counter-and-duration-measurement.md) | Wall-clock timestamps, monotonic deadlines and performance counters. | Measure repeated operations; test a deadline with a fake clock and simulate a wall-clock jump. | 14.01; distinguish duration from calendar time and do not claim speedup from one sample. |

| 04/26 · [Random and statistics](SC01-Time-Numeric-and-Statistical-Utilities/13-random-and-statistics.md) | Local seeded generators, sampling, central tendency and dispersion. | Reproduce a synthetic fixture, evaluate an outlier and distinguish stdev from pstdev; test empty input. | 14.04; record versions; no security tokens from random. |

### SC02 — Collections, iteration and functional utilities

`SC02-Collections-Iteration-and-Functional-Utilities/`

Select purpose-built containers and transformations, then check ordering and memory behavior.

| Position / lesson | What to learn | Independent evidence | Prerequisites and engineering boundary |
|---|---|---|---|

| 05/26 · [Counter, defaultdict and deque](SC02-Collections-Iteration-and-Functional-Utilities/02-counter-defaultdict-and-deque.md) | Frequency counts, factory-based grouping and bounded history. | Compare with plain collections; check missing-key effects, duplicate counts and eviction. | C01 loops/collections; a deque is not durable storage. |

| 06/26 · [functools, cache and partial](SC02-Collections-Iteration-and-Functional-Utilities/03-functools-cache-and-partial.md) | Memoization, LRU eviction, instrumentation and argument binding. | Show hits, misses, bounded entries, changed configuration and explicit invalidation; bind rounding with partial. | Functions/decorator preview; no stale hidden dependencies or shared mutable cached output. |

| 07/26 · [bisect, heapq and sorted collections](SC02-Collections-Iteration-and-Functional-Utilities/06-bisect-heapq-and-sorted-collection-utilities.md) | Sorted insertion points, min-heap priority and top-k extraction. | Verify duplicate boundaries, FIFO ties at equal priority and top-k against sorting. | Sorted lists; search cost differs from insertion cost; formal proofs belong to DSA. |

| 08/26 · [itertools and iteration recipes](SC02-Collections-Iteration-and-Functional-Utilities/07-itertools-and-iteration-recipes.md) | Lazy composition, bounded iteration, batching, adjacent grouping and combinations. | Cap an infinite iterator, compute running totals, group adjacent keys and show strict/non-strict batching. | 12 iterator/generator bridge; single-use iteration and buffered helpers need care. |

| 09/26 · [operator and functional composition](SC02-Collections-Iteration-and-Functional-Utilities/08-operator-and-functional-composition.md) | Callable operators, extraction keys, stable sorting and readable transformations. | Rank records using itemgetter; compare named key and lambda; test input non-mutation. | 14.07 and higher-order functions; prefer simple sum or loops when clearer. |

### SC03 — Filesystem, archives, processes and portability

`SC03-Filesystem-Archives-Processes-and-Portability/`

Manage local I/O and external processes in authorized workspaces, preserving ownership and platform limits.

| Position / lesson | What to learn | Independent evidence | Prerequisites and engineering boundary |
|---|---|---|---|

| 10/26 · [shutil, tempfile, ZIP and TAR](SC03-Filesystem-Archives-Processes-and-Portability/09-shutil-tempfile-zipfile-and-tarfile.md) | Copy/move, temporary resources, archive metadata and trusted archive handling. | Copy known bytes, build and inspect self-generated archives; verify cleanup and reject invalid names. | 07 paths and 06 cleanup; archive filters are not hostile-input guarantees. |

| 11/26 · [subprocess and safe commands](SC03-Filesystem-Archives-Processes-and-Portability/10-subprocess-and-running-external-commands-safely.md) | Child processes, arguments, pipes, exit statuses, timeouts and cleanup. | Execute a fixed Python child, check stdout/stderr and nonzero exit, then exercise timeout. | 07 streams/CLI; allowlist operations; shell=False alone is not authorization. |

| 12/26 · [pathlib, os and portability](SC03-Filesystem-Archives-Processes-and-Portability/17-pathlib-os-and-platform-portability-review.md) | Native and pure paths, metadata, directory scanning and controlled replacement. | Compare POSIX/Windows syntax, inspect metadata and run the same script from two working directories. | 07.02/07.12; pure paths simulate syntax, not a real OS test. |

### SC04 — Database access and transaction lifecycle

`SC04-Database-Access-and-Transaction-Lifecycle/`

Preserve relational data invariants and distinguish commit/rollback from resource closure.

| Position / lesson | What to learn | Independent evidence | Prerequisites and engineering boundary |
|---|---|---|---|

| 13/26 · [SQLite embedded database](SC04-Database-Access-and-Transaction-Lifecycle/11-sqlite3-embedded-database.md) | Local schemas, parameterized CRUD, row mapping and constraints. | Use an in-memory database and a temporary file; test duplicate rejection and reopen persistence. | Basic SQL; SQLite build/version matter; never construct queries from raw values. |

| 14/26 · [Database transaction lifecycle](SC04-Database-Access-and-Transaction-Lifecycle/20-database-connections-transactions-commit-rollback-and-resource-cleanup.md) | Explicit autocommit policy, logical work units, commit, rollback and closure. | Inject failure during a multi-row operation and at commit; inspect persisted state and close connection separately. | 14.11, 06.05; transaction scope is not connection ownership. |

### SC05 — Security, identifiers and configuration

`SC05-Security-Identifiers-and-Configuration/`

Choose integrity/authentication/randomness/identifier mechanisms and validate runtime policy.

| Position / lesson | What to learn | Independent evidence | Prerequisites and engineering boundary |
|---|---|---|---|

| 15/26 · [hashlib, HMAC, secrets and UUID](SC05-Security-Identifiers-and-Configuration/12-hashlib-hmac-secrets-and-uuid.md) | Byte digests, keyed authentication, secure randomness and identifiers. | Change a byte and detect it; verify HMAC with a synthetic key; validate an identifier without treating it as a credential. | Bytes/07 encoding; no live secrets, no raw hash for password storage. |

| 16/26 · [tomllib and configparser](SC05-Security-Identifiers-and-Configuration/14-tomllib-and-configparser.md) | Typed TOML, INI conversion/interpolation and precedence. | Parse both formats; reject malformed and conflicting settings; demonstrate a validated snapshot. | 07.09; parsing is not schema validation; document interpolation. |

### SC06 — Networking and HTTP clients

`SC06-Networking-and-HTTP-Clients/`

Use bounded local network operations and a reusable synchronous HTTP client.

| Position / lesson | What to learn | Independent evidence | Prerequisites and engineering boundary |
|---|---|---|---|

| 17/26 · [urllib, sockets and HTTP server](SC06-Networking-and-HTTP-Clients/15-urllib-sockets-and-http-server-basics.md) | TCP bytes, framing, URL parsing, local HTTP and cleanup. | Use bounded socket reads and fixture-created HTTP URL; validate scheme/host and classify response failure. | 07.07, 06.05, network basics; loopback only, no exposed server. |

| 18/26 · [Practical HTTPX/Requests clients](SC06-Networking-and-HTTP-Clients/19-practical-http-clients-with-requests-or-httpx.md) | Third-party synchronous clients, pooling, timeouts, streaming and retry policy. | Test 200, 404, invalid JSON, timeout and oversized body; demonstrate reusable client and closure. | 14.15, 08, 09; executable HTTPX path, Requests comparison; no blind retries of writes. |

### SC07 — Object copying, context and resource composition

`SC07-Object-Copying-Context-and-Resource-Composition/`

Control aliasing, context-local state and acquired-resource lifetime.

| Position / lesson | What to learn | Independent evidence | Prerequisites and engineering boundary |
|---|---|---|---|

| 19/26 · [weakref, contextvars and copy](SC07-Object-Copying-Context-and-Resource-Composition/16-weakref-contextvars-and-copy.md) | Non-owning references, shallow/deep copying, context bindings and tokens. | Predict nested aliasing; check weak ownership without requiring exact GC timing; restore context after failure. | 10/13 object model, 12 contexts; async revisit in 19; context bindings are not deep copies. |

| 20/26 · [contextlib and cleanup recipes](SC07-Object-Copying-Context-and-Resource-Composition/18-contextlib-resource-composition-and-cleanup-recipes.md) | Generator context managers, closing, nullcontext, ExitStack and ownership transfer. | Fail opening the second of two files; inspect first-file closure and reverse order; explain pop_all. | 06.05 and 12; do not swallow unexpected exceptions; async composition deferred. |


### Project and module-supporting files

| Position | File | Purpose and when to use |
|---|---|---|
| 21/26 | [Project specification](Projects/01-standard-library-file-and-time-toolkit.md) | Detailed contract, architecture, seven implementation milestones, test matrix and acceptance requirements. Use after the relevant lessons. |
| 22/26 | [Projects/README.md](Projects/README.md) | Project orientation, setup, commands, evidence navigation and learner progress. Read before implementing. |
| 23/26 | `README.md` (this file) | Module landing page, original inventory, prerequisites, learning order and progress checkpoint. Read first; revisit at exit. |
| 24/26 | [completion-gate.md](completion-gate.md) | Module-specific competency verification and remediation. Use after completing the lessons and project; its approved version governs exit. |
| 25/26 | [practice-questions.md](practice-questions.md) | Independent retrieval, code tracing, modifications and assessment practice. Answer before consulting cues; revisit after a delay. |
| 26/26 | [roadmap-Standard-Library-Toolkit.md](roadmap-Standard-Library-Toolkit.md) | Detailed module study plan and dependency-aware milestones. Use with this landing page when available. |

The project index and this module README are different documents. Your implemented application's operational README belongs to your own working repository, not to the canonical curriculum tree. Do not place test files, scratch scripts, virtual environments, generated manifests or review reports inside the canonical tree.

## 5. Environment and tools

### 5.1 Runtime and dependency choices

Select a supported Python 3.13 patch release compatible with your authorized operating system and dependencies. CPython 3.13.5 is the reference execution environment used for the preceding lesson examples, not an instruction to downgrade a patched environment. Record the actual interpreter, Python version, OS and installed package versions. Windows, Linux and macOS are intended learning environments, but their actual capabilities must be tested separately.

| Area | Standard library and tools | Additional requirements or capability check |
|---|---|---|
| SC01 | `datetime`, `zoneinfo`, `math`, `decimal`, `fractions`, `time`, `random`, `statistics` | IANA timezone database (system data or approved `tzdata` package when necessary). Fixed-offset conversion does not require named-zone data. |
| SC02 | `collections`, `functools`, `bisect`, `heapq`, `itertools`, `operator` | 3.13 includes `batched(strict=True)`; use APIs of the selected version. |
| SC03 | `shutil`, `tempfile`, `zipfile`, `tarfile`, `subprocess`, `pathlib`, `os`, `stat`, `sys` | Authorized scratch filesystem; supported compression codecs and permissions; trusted Python executable. |
| SC04 | `sqlite3`, `contextlib` | SQLite support in the Python build; record linked SQLite version; explicit 3.12+ autocommit policy. |
| SC05 | `hashlib`, `hmac`, `secrets`, `uuid`, `tomllib`, `configparser` | Supported hash algorithms and cryptographic provider; no actual credentials required. |
| SC06 | `urllib.request`, `urllib.parse`, `urllib.error`, `socket`, `http.server`, `ssl`, `json` | Local loopback permission where real HTTP is required. File 19 uses external HTTPX 0.28.1; Requests 2.32.5 is a comparative tested version, not a required second installation. |
| SC07 | `weakref`, `contextvars`, `copy`, `contextlib`, `gc` | Explicit ownership and object-model prerequisites; async examples are previews only. |
| All branches | Terminal, text editor, `unittest`, `unittest.mock`, `venv`, `pip` when installing external packages, version control when available | No required cloud, GPU, API key, paid software, public server or administrator privileges. |

Module 14 is not entirely standard-library-only: the practical HTTP client lesson explicitly requires one external client library. The core manifest project and its five focused sublabs are standard-library-only. Do not install a package named after a standard module to fix an import failure. Diagnose the selected interpreter, module shadowing or optional build capability first.

### 5.2 Baseline environment preflight

Run the following from an authorized terminal, not a Python prompt. Use the interpreter command appropriate to your system consistently (`python`, `python3.13`, or `py -3.13` when available).

```bash
python --version
python -c "import sys, platform; print(sys.implementation.name, platform.system())"
python -c "import sqlite3; print(sqlite3.sqlite_version)"
python -m unittest --help
```

These commands should identify the runtime, platform and SQLite build, and show the unittest CLI help. The actual version and platform strings are observations, not fixed expected strings. If SQLite support is absent, mark SC04 blocked and obtain an authorized compatible environment. Do not ignore a failed import. Avoid printing absolute home-directory paths in shared transcripts.

The named-zone capability check below is intentionally narrow. An unavailable timezone database is not an incorrect UTC arithmetic result; record it separately. Other errors propagate instead of being silently hidden.

```python
from datetime import UTC, datetime
from zoneinfo import ZoneInfo, ZoneInfoNotFoundError

instant = datetime(2025, 1, 1, tzinfo=UTC)
try:
    zone = ZoneInfo("Asia/Kolkata")
except ZoneInfoNotFoundError:
    print("Named-zone capability unavailable")
else:
    print(instant.astimezone(zone).isoformat())
```

With the relevant timezone data, the expected output is `2025-01-01T05:30:00+05:30`. If the database is missing, follow the appropriate prerequisite lesson to obtain an approved timezone-data source; do not change your system clock or invent a local offset for an unknown naive timestamp. Record the timezone-data version where available.

### 5.3 Isolated HTTP-client environment

For File 19, use its setup instructions in a private scratch folder. The following are alternatives, not commands to run together. Only use an approved package index or preapproved wheels; do not install from an unknown URL, disable certificate verification or modify a system-wide Python installation.

```bash
# Linux/macOS, when python3.13 is available
python3.13 -m venv .venv
.venv/bin/python -m pip install 'httpx==0.28.1'
.venv/bin/python -m pip check
.venv/bin/python -m pip freeze
```

```powershell
# Windows PowerShell, when the Python launcher is available
py -3.13 -m venv .venv
.\.venv\Scripts\python.exe -m pip install "httpx==0.28.1"
.\.venv\Scripts\python.exe -m pip check
.\.venv\Scripts\python.exe -m pip freeze
```

A virtual environment separates dependencies; it is not a security sandbox. The direct version pin is a tested teaching reference, not a full transitive lock or current security approval. Record the resolved dependencies and use the same environment for every File 19 test. If installing packages is prohibited, use an authorized prepared environment or record that branch as blocked. No external service requests are required for the labs.

### 5.4 Compatibility checkpoints

The baseline is Python 3.13. Avoid accidentally using newer APIs in examples: `tomllib` was added in 3.11; SQLite `autocommit`, `itertools.batched()` and TAR extraction filters were introduced in 3.12 (some security features may be backported); the `strict` option for batching and `copy.replace()` are available in 3.13. Public max-heap APIs and direct `ContextVar` token context-manager syntax require 3.14. Follow the version guidance in each lesson. A syntax-only or pure-path test is not proof of cross-platform operation.

## 6. Theory-to-practice workflow

For every lesson use the following repeatable cycle. Begin with its diagnostic and stop at any missing prerequisite. Read the mechanism before copying the API. The technical lesson owns detailed examples and explanations; this README tells you how to use them.

1. **Predict:** Describe the input, return type, side effects, errors, owner and termination condition. Write down the expected result before running anything.
2. **Reproduce:** Run the standalone examples in private scratch scripts. Record version, command and actual output separately from the provided expected result.
3. **Trace:** Explain which function runs, what objects or resources it creates, what state changes and why the result has that value. Compare the implementation with an ordinary loop or other simple reference when helpful.
4. **Vary:** Change one condition (empty input, duplicate, exact boundary, timeout, invalid type, failed acquisition). Check the contract rather than assuming the implementation is correct.
5. **Implement:** Complete guided lab activities, then solve the independent tasks without copying the solution. Write your own normal, boundary and failure tests. Use synthetic inputs only.
6. **Review:** Check correctness, exception behavior, resource ownership, complexity, dependency assumptions and safety. Observe actual failure state, not merely the exception class. Measure representative workloads before optimizing.
7. **Teach back:** Explain the mechanism and an alternative without notes or AI. Record remaining gaps and a specific remediation task. Revisit missed concepts after one day and one week, as suggested by the roadmap.

### Selecting the appropriate utility

Use the following decision checkpoints when solving a new problem. They summarize the design distinctions taught by the module, not additional algorithms or project requirements.

| Situation | Appropriate starting point | What to verify |
|---|---|---|
| Compare two observed sensor values | `math.isclose` with a justified absolute/relative tolerance | Near-zero behavior and finite-number validation. |
| Represent exact decimal amounts | `Decimal` constructed from decimal strings, with explicit rounding | Rounding boundary and exact invariants; don't use float tolerance to hide mistakes. |
| Count records, group by key, track recent events | `Counter`, `defaultdict`, bounded `deque` | Missing-key effects and eviction; entry count does not bound each entry's size. |
| Reuse a pure computation | Bounded `lru_cache` | Complete cache key, invalidation, mutation policy, measured hit rate. |
| Find a range or choose top-k | `bisect` for sorted positions; heap utilities for priority extraction | Sorted invariant, ties, operation costs and actual workload. |
| Process a bounded stream | Iterator composition, `islice`, `batched` | Source pulls, exhaustion, output size, retained buffers. |
| Publish a local file | `pathlib`, `tempfile`, `os.replace` within the authorized contract | Ownership, no unapproved overwrite and cleanup; replacement is not crash durability. |
| Run a fixed external operation | `subprocess` with fixed executable/arguments and timeout | Exit status, bounded streams, child cleanup and authorization. |
| Store related rows atomically | `sqlite3` with explicit transaction and close scopes | Actual persisted state after injected failure and commit failure. |
| Detect a changed file or authenticate a message | SHA-256 for digest comparison; HMAC for keyed authentication | Independent digest/tag and key handling; neither provides confidentiality. |
| Read application settings | TOML or INI with a validated merge policy | Exact types, precedence and rejected invalid settings. |
| Fetch a local HTTP report | urllib or reusable HTTPX client | Status, size, schema, timeout policy, retry bounds and closure. |
| Isolate nested mutable data | Copy according to ownership requirements | Identity as well as equality; do not copy live handles indiscriminately. |
| Acquire a variable number of resources | `ExitStack` | Cleanup registration after acquisition, reverse order and ownership transfer. |

## 7. Integrated project — implementation and evidence

Read [Projects/README.md](Projects/README.md) first, then use the [Standard-library file and time toolkit specification](Projects/01-standard-library-file-and-time-toolkit.md) as the detailed project contract. The project solves a local data-ingestion problem: inspect authorized files, verify byte contents, normalize recorded event timestamps, aggregate counts, publish deterministic JSON, and report elapsed time separately. This application is deliberately small enough to implement independently; it is not a distributed data platform.

```text
Validated CLI / configuration
             ↓
Authorized flat input directory + timestamp metadata
             ↓
Portable metadata checks + bounded streaming SHA-256
             ↓
Aware UTC conversion + sorted rows + Counter summaries
             ↓
Deterministic JSON manifest, staged in a newly owned run
             ↓
Publication / cleanup + elapsed-time and status report
```

The core implementation uses `pathlib`, `os`, `stat`, `tempfile`, `datetime`, `time`, `hashlib`, `collections`, `tomllib`, `json`, `argparse` and context managers. Use plain collections and explicit functions whenever they meet the requirement; do not force every utility into one application. Named timezone support is a separate capability exercise. The specification's strict flat-directory and stationary-workspace assumptions are not a defense against hostile concurrent filesystem mutation.

### Project contract checkpoints

These are navigation summaries only. The exact validation grammar, configuration defaults/ranges, expected bytes, error priority and required tests remain defined in the specification §§4–8 and 12–16. If any summary appears inconsistent, resolve it against the detailed contract before implementation.

| Requirement area | What to verify |
|---|---|
| Workspace and inputs | Explicit authorized workspace with `input/`, `timestamps.json`, `config.toml`, `runs/`; ordinary files only under the specified grammar; no unauthorized links, directories or special files. |
| Configuration | Defaults → TOML → environment → CLI; every supplied value passes type/range validation before final cross-field checks. Preserve provenance outside the deterministic manifest. |
| Event timestamps | Reject naive/invalid values; normalize explicit offset-bearing strings to UTC. Distinguish recorded event time from filesystem modification time. |
| Actual byte budgets | Enforce configured file count and actual byte limits, not just a size estimate from metadata. Read bounded chunks; one input data stream open at a time in the core. |
| Output | Deterministic, sorted JSON manifest with version, relative names, byte sizes, SHA-256 digests, UTC timestamps and counts. Two known-file fixture outputs must match independently calculated reference bytes (623 bytes for the supplied baseline). |
| Publication | Create a fresh run directory exclusively; stage and replace only inside the newly owned location. Preserve existing input and prior output; report failure and residue accurately. |
| CLI result | Exit 0 for success/help, 2 for validation/usage, 3 for I/O/publication/cleanup, 1 for unexpected failure; normal run success is one JSON object on stdout, diagnostics go to stderr. Elapsed time is separate from the manifest. |
| Evidence | Run normal and optimized tests; verify the baseline and a repeat run, negative cases, actual closure and independently calculated outcomes. |

The specification supplies a two-file fixture, three executable example blocks, an exact expected manifest and setup commands. The commands `python toolkit.py --workspace fixture --run-name baseline` and `python toolkit.py --workspace fixture --run-name repeat --max-files 8` refer to your **future implementation**, not a supplied runnable toolkit. Do not execute them against unrelated files. Create the fixture in the learner-owned directory described in the project index. Use a fresh run name for each new run and the same authorized input for reproducibility checks.

### Separate exercises and milestones

Implement the seven project milestones in order: contracts and versions; configuration/CLI; inventory/time validation; hashing/metadata; manifest/summary; publication/elapsed time; CLI integration, fault testing and documentation. The four independent tasks I01–I04 (boundary fixtures, byte budgets/metadata change, copy integrity, unseen change/code review) remain your work. Complete all required focused sublabs independently:

| ID | Library-specific activity | Required evidence focus |
|---|---|---|
| S01 | SQLite rollback and explicit close | Related changes roll back together; verify persisted states and connection closure. |
| S02 | Fixed subprocess operation | Actual status/stdout/stderr and timeout; resource cleanup. |
| S03 | Mock HTTP failure | Classify an error, bound response processing and verify error-body closure. |
| S04 | Bounded trusted ZIP metadata listing | Verify member count/size policy without extraction. |
| S05 | ExitStack partial acquisition failure | First resource closed when next acquisition fails; reverse release order. |

The mandatory HTTP project sublab uses mock responses; an optional real local HTTP extension does not replace the technical lesson's own local integration tests. The project does not require a third-party package, external endpoint or database service. All five sublabs and the copy exercise are part of the project acceptance contract; a successful core manifest is insufficient.

## 8. Assessment and module completion

The planned [practice questions](practice-questions.md) support retrieval and transfer; the planned [completion gate](completion-gate.md) supplies the formal module-level competency checks. Do not use this navigation page as a substitute for either, and do not treat a not-yet-generated document as an approved policy.

### 8.1 Theory and coding evidence

For each of the twenty lessons, produce an independent example, an explanation of the mechanism, and an observed negative test. Demonstrate the applicable guided lab and complete its independent exercises. Use the lesson's own mastery criteria; keep any questions answered with assistance distinguishable from an unaided attempt. Record your readiness per subcategory. Before module exit, revisit each failed or blocked criterion and verify the correction on a fresh case. A critical safety, correctness or cleanup check cannot be averaged away by a high score elsewhere.

### 8.2 Project acceptance

Follow the specification's thirty core cases, fourteen copy/sublab cases, twelve evidence deliverables E01–E12, and ten acceptance gates G01–G10. In particular, the independent model must cover at least twelve configurations, four or more targeted defects must be detected and the original implementation restored, and at least three actual elapsed measurements must be recorded. These are project-specific acceptance requirements from the existing brief, not a newly defined module scoring rule. Both normal and optimized test runs are required. Run the test commands from your actual learner implementation directory after tests exist; a successful run discovering zero tests is not evidence of correctness.

```bash
python -m unittest discover -v
python -O -m unittest discover -v
```

Check observed test counts, failures, errors and skips. A simulation can establish behavior against an injected failure policy but is not native operating-system evidence. Use independently derived expected values, not the output of the function under test. For project acceptance, all mandatory criteria must pass with observed evidence under the approved rules; document and remediate blocked mandatory cases. Do not count instructor example executions as your application tests.

### 8.3 Evidence, review and AI-assisted coding

Apply the stage's approved shared standards where available: the lesson/coding-exercise templates for your work, test-plan and edge-case template for cases, security/data-handling checklist for safe execution, code review checklist for inspection, architecture-decision record for significant choices, completion-evidence template for results, and project README template for your operational documentation. The stage governance files own completion and AI-assisted coding rules; this page supplies navigation, not a replacement policy.

Use a compact evidence record such as the following in your working repository (illustrative field names, not a new official template):

| Field | Record |
|---|---|
| Objective / requirement ID | Exact lesson, project requirement, test or acceptance criterion |
| Revision and environment | Date, learner/reviewer, source revision, Python/OS/dependencies, fixture identity |
| Evidence class | Observed, simulated, illustrative, or not run |
| Prediction and execution | Expected result, exact command, actual output/exit status, test counts and skips |
| Resource and safety check | Closure, input preservation, limits, redacted artifacts, residual files if any |
| Review and remediation | Failure, diagnosis, correction, rerun, status and outstanding limitation |

Treat AI-proposed code as an unverified suggestion. Write a solution independently before requesting help when the exercise calls for it. Do not delete tests, weaken assertions, hardcode expected output or replace real integration behavior with fake success. Inspect every changed line, run tests, independently calculate outcomes, introduce a fresh boundary case and explain the fix without assistance. Record the assistance honestly. A green test transcript or copied answer alone does not establish mastery.

### 8.4 Learner progress checkpoint

Update the table after actual study and verification. Initial entries below intentionally say `not started` because no learner results are established here. Use `not started`, `in progress`, `blocked`, or `passed with observed evidence`; record exact evidence references and any unresolved required check. Do not edit the canonical curriculum to invent a result; maintain your working copy or evidence record.

| Subcategory / activity | Required scope | Learner status | Evidence / blockers |
|---|---:|---|---|
| SC01 | 4 lessons | not started | — |
| SC02 | 5 lessons | not started | — |
| SC03 | 3 lessons | not started | — |
| SC04 | 2 lessons | not started | — |
| SC05 | 2 lessons | not started | — |
| SC06 | 2 lessons | not started | — |
| SC07 | 2 lessons | not started | — |
| Core project and independent tasks | 1 project, I01–I04 | not started | — |
| Focused sublabs / copy exercise | S01–S05 and copy evidence | not started | — |
| Practice and module gate | All required assessments | not started | — |

## 9. Safety, security and resource rules

- Keep every exercise in an authorized private scratch location with synthetic inputs. No real personal data, financial records, API keys, access tokens or private dataset paths in fixtures or logs. Dispose of only resources you own.
- Define limits before reading or materializing data. Enforce actual bytes/records, collection cardinality, cache entries and operation duration as appropriate. Lazy iteration, a bounded queue or an entry-limited cache does not automatically bound total memory.
- Use trusted filenames and validated paths; avoid unapproved overwrites. Do not treat a resolved path or a metadata check as a complete security boundary. For archives, inspect only small trusted self-generated fixtures and use the explicit extraction policy of the lesson. Hostile archive handling belongs to Module 15.
- Use a fixed trusted subprocess executable and explicit operation allowlist. Do not pass untrusted command text to a shell, run arbitrary commands or infer authorization from argument escaping. A timeout is not a guarantee of descendant-process containment.
- Use parameterized SQL and explicit logical transaction boundaries. Check persisted state after failure; close owned connections and cursors separately. Do not assume database rollback reverses external file or network effects.
- Keep secrets out of config files and logs. Use `secrets` for security randomness; do not treat UUIDs as authorization credentials, digests as encryption or plain hashes as keyed authentication. Use disposable synthetic keys for practice.
- For networking, use loopback or mock fixtures, explicit timeouts, limited retries and bounded reads. Do not fetch arbitrary untrusted URLs, disable TLS verification or bind a public server. A per-operation timeout or cooperative elapsed check is not a hard cancellation boundary.
- Release acquired resources explicitly, including partial acquisition and error paths. Weak references and garbage collection are not reliable timely cleanup mechanisms. Observe actual handle closure, owned-directory cleanup and restoration of context-local bindings.
- Record benchmark conditions, actual values and limitations; compare equivalent workloads where claiming a performance difference. Traced allocations are not necessarily total process memory. Respect platform permissions and use mock failures only with accurate evidence labels.

## 10. Handoff to subsequent curriculum

| Later owner or project | What this module prepares you to do | What is deliberately deferred |
|---|---|---|
| Module 15 — Bytes, Binary Data and Advanced Text Processing | Reason about byte budgets, encoded messages, hashing and trusted archive metadata | Binary layout, Unicode normalization, incremental decoding, unsafe serialization and hostile compression depth |
| Module 17 — security | Protect identifiers/configuration, verify integrity, authenticate synthetic messages, identify subprocess and network boundaries | Secure password storage, threat modeling, dependency and production security depth |
| Module 19 — concurrency | Understand connection lifetimes, operation deadlines, context-local state, cache concurrency caveats | Concurrent HTTP collectors, async cancellation, backpressure and concurrency architecture |
| Module 21 — profiling | Measure elapsed time, compare bounded data structures and state memory assumptions | Systematic profiling, process-memory analysis and optimization engineering |
| Stage 2 — Data Structures & Algorithms | Use sorted insertion, heaps, collections, iterators and operation-cost intuition | Formal proofs, algorithm design and advanced interview patterns |
| Data Engineering and later AI/ML engineering | Validate data artifacts, normalize event time, group records, choose typed configuration, manage local persistence and APIs | Comprehensive SQL, distributed storage and streaming, model training, deployment and production architecture |
| Stage-level integrated projects | Reuse the log investigation, validation library, concurrent API data collector, streaming log processing toolkit and plugin-based task execution engine patterns | Full implementations and their later project-specific acceptance contracts |

At the end of this module, confirm that all twenty lesson links resolve in your organized curriculum copy, the project evidence is complete and the completion gate has been satisfied under the applicable approved governance. Fix broken navigation or record an unresolved prerequisite rather than silently skipping it. Continue into Module 15 only when the relevant module progression requirements are met. The next *document-design* step is the module completion gate, not the next curriculum module; that distinction matters because document delivery, curriculum freeze and learner readiness are separate milestones.
