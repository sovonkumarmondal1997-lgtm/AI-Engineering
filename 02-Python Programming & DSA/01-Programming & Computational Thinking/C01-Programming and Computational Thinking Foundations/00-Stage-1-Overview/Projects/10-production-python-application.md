# Project 10 — Production Python Application

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C01-Programming and Computational Thinking Foundations/`  
**Module:** `00-Stage-1-Overview/`  
**Repository:** [`10-production-python-application/`](10-production-python-application/)  
**Level:** Integrated stage capstone — production-style local Python engineering  
**Learning status:** Preview now; implement after stage-core admission.  
**Specification revision:** 1.0 — proposed design; reconcile with approved governance before freeze.

## 1. Project overview

Build **WorkJournal**, a local command-line application for registering and completing fictional engineering work items, inspecting current state, and replaying mutation commands safely after uncertain outcomes. An operator may register the same request twice because a terminal disconnects immediately after a database commit. A naive program might create a second item or apply the operation twice. Your application must instead distinguish a new request, an exact replay of a previously committed request, and a conflicting reuse of its identifier.

A work item is a record with an identifier, a short synthetic title and a lifecycle state. A mutation request is an instruction that may change persistent state. An **idempotency key** identifies one intended mutation, and its associated canonical payload distinguishes a retry from an unrelated request. A **transaction** groups changes into one commit boundary. A **recovery drill** demonstrates restoration or reconciliation using disposable data, not merely a description of recovery. **Production-style** means applying relevant engineering disciplines and recording evidence; it does not establish a production deployment, customer acceptance, regulatory compliance or security certification.

The operator must be able to initialize an empty workspace, submit a work item, complete it, inspect it, summarize state and verify database consistency. A committed request must have exactly one persisted operation record. An invalid request must not consume its key. If an output is lost after commit, rerunning the same request must return its original business result without repeating the mutation. The application must be installable as a wheel, tested from outside its source tree, and accompanied by an operator runbook, security review, benchmark report and release checklist.

Use only synthetic titles and identifiers. The core is a single-operator, local, synchronous application, with no remote actions, customer data, credentials, network service, public publishing, AI inference, payment or autonomous agent. SQLite is an embedded storage engine, not a reason to build a distributed service. All command outputs and acceptance results in this document are **expected** until you execute the actual implementation and record evidence.

## 2. Learning objectives and industry relevance

By the end, independently translate requirements into data models, explicit preconditions, postconditions, error contracts and a testable service interface. Demonstrate that the package can be built and installed without importing from the working tree; configuration is validated before side effects; data changes and replay records commit together; invalid input, exceptions and uncertain commits are handled truthfully; logs carry safe operational context; and release decisions depend on verifiable evidence rather than a successful demo.

| Engineering capability | WorkJournal application | Downstream reuse |
|---|---|---|
| Computational thinking | Trace request classification and state transitions | Backend API and agent-action design |
| Python data modelling | Validated immutable scalar records; typed interfaces | Data contracts and ML configuration |
| Data engineering | Schema versioning, deduplication, reconciliation | Repeatable ingestion and checkpoint design |
| Software architecture | CLI adapter, service, repository, error boundary | Layered services and replaceable adapters |
| Production habits | Transactional persistence, safe retries and logs | Reliability and operational ownership |
| Quality engineering | Unit, integration, security, recovery and mutation tests | CI quality gates and model evaluation |
| Performance engineering | Matched workloads and measured regression budgets | ML and AI performance evaluation |
| Security engineering | Path admission, parameter binding, least privilege | Secure tools and constrained agent execution |

The previous nine projects are learning inputs, not mandatory runtime dependencies. Project 01 contributes exact data and persistence reasoning; 02 safe diagnostics; 03 validation and reconciliation; 04 deterministic decisions; 05 domain/service separation; 06 reusable validation contracts; 07 explicit deadlines and truthful failure outcomes; 08 memory measurement; 09 stable interfaces and trust boundaries. Reuse verified code only if compatible, licensed, tested and attributed. Do not import an unbuilt sibling project or force concurrency, streaming or plugins into a problem that does not need them.

## 3. Prerequisites and learning sequence

The roadmap requires **all applicable core Stage 1 modules** and completion review after Categories C02–C07. This overview is not an authorization to skip later modules. Admission requires the applicable core completion evidence, not simply reading this file. Specialist depth is conditional on the chosen problem and approved stage policy. Consult the stage tracker, boundary map and shared templates before implementing.

| Curriculum group / modules | Required demonstration before capstone work |
|---|---|
| C01, M01–05: computational thinking, types, control flow, functions, collections | Hand-trace a request and derive a separate expected state; write a pure normalization function without AI. |
| C02, M06–07, 14–15, 25 (conditional visualization/notebook depth): exceptions, files/CLI, standard library, bytes/text | Close resources on exceptions; parse bounded UTF-8 configuration; demonstrate SQLite parameter binding and transaction rollback (M14 sqlite3 lesson); apply only relevant text depth. |
| C03, M10–13: OOP, typing, iterators/decorators/context managers and advanced language foundations | Design immutable records, service/repository interface and explicit resource ownership; demonstrate relevant language contracts. |
| C04, M08, 16, 22–23: package/dependencies, design, distribution and code review | Explain dependency direction, build a wheel, install in an isolated environment, check actual import path and dependency versions; reconcile the exact stage requirements. |
| C05, M09, 17–18, 20: testing, secure coding, production habits, advanced testing | Derive a negative case, inject a storage fault, design log allowlist, explain idempotency, run subprocess tests and kill a targeted mutation. |
| C06, M19, 21: concurrency and performance | Explain why single-operator execution is appropriate; distinguish a lock wait from an end-to-end deadline; design matched workload measurement. Concurrency implementation is not required here. |
| C07, M24, 26–27: modern features, dynamic Python, runtime | Verify the supported version matrix; explain why no dynamic loading or CPython-internal optimization is necessary. Specialist work follows the approved core/conditional/elective map. |

Computer Fundamentals prerequisites: terminal navigation, process exit status, filesystem permissions, relative/absolute paths, files versus memory, UTF-8, resource measurement and local process lifecycle. Use a non-administrator disposable workspace. For any missing evidence, mark admission blocked, complete the owning lesson and retest independently. Do not declare the overall stage complete based on this specification or a single application.

Suggested implementation order: requirements and oracle → pure models → persistence and transaction boundary → vertical CLI slice → configuration and logs → failure drills → installed artifact and CI → measurements → acceptance and independent defense.

## 4. Requirements and scope

### 4.1 Functional requirements

| ID | Requirement | Observable success condition |
|---|---|---|
| FR01 | Explicit initialization | `init` creates schema v1 in an admitted workspace with no DB or sidecars; repeat on an existing DB that passes full check reports EXISTING without reset. |
| FR02 | Validate startup | Invalid config, workspace, DB identity or unsupported schema fails before business mutation. |
| FR03 | Submit item | Valid unique item and new key create one OPEN item and one operation record in one transaction. |
| FR04 | Complete item | Valid OPEN item becomes COMPLETED and records the mutation in the same transaction. |
| FR05 | Exact replay | Same key and canonical request return original business result; no new state or operation row, even after later state changes. |
| FR06 | Conflicting replay | Same key with different canonical request returns KEY_CONFLICT; no mutation. |
| FR07 | Domain rejection | Duplicate item, missing item or already completed item with a new key are rejected without reserving that key. |
| FR08 | Read current state | `get` returns current item; `summary` returns counts of OPEN, COMPLETED, total items and committed operations. |
| FR09 | Check state | `check` checks physical integrity, foreign keys, schema and semantic reconciliation; failure is nonzero. |
| FR10 | Safe structured diagnostics | Machine-readable stdout results and bounded JSON stderr events; never emit raw exception text or raw titles in logs. |
| FR11 | Recover failures | Roll back known pre-commit failures; reconcile uncertain outcomes by same-key replay after reopening; verify backup restore in a fresh disposable workspace. |
| FR12 | Reproducible release | Build/install wheel, run tests in documented matrix, measure workload, record security/recovery evidence and enforce release vetoes. |

### 4.2 Non-functional requirements

| ID | Requirement | Proposed measurable criterion |
|---|---|---|
| NFR01 | Determinism | Same logical state and request yield identical result JSON fields, excluding explicitly documented replay disposition; logs are separate nondeterministic observations. |
| NFR02 | Consistency | At each committed boundary, domain and operation invariants in §7 hold. No successful mutation can exist without its matching operation record. |
| NFR03 | Bounded scope | At most 2,000 items, 4,000 committed operations; title ≤80 ASCII characters, config ≤16 KiB. Limit violations reject new mutations, not exact replays. |
| NFR04 | Safe storage | Fixed local DB name, explicit init, no implicit creation on normal commands, no deletion of journals or overwrite of failed DBs. |
| NFR05 | Error integrity | Every admitted command has documented outcome and exit status; no false success following commit/output uncertainty. |
| NFR06 | Testability | Pure domain tests plus real SQLite and subprocess tests; every requirement mapped to evidence; targeted mutations detected. |
| NFR07 | Compatibility | Proposed CPython 3.12/3.13 matrix; record SQLite runtime version; verify target OS rather than assuming portability. |
| NFR08 | Security/privacy | No secrets, real data, SQL string interpolation, dynamic code loading or privileged execution; negative tests verify trust boundaries. |
| NFR09 | Performance/release | Repeat matched workloads, report actual latency/allocation/disk data, and require a reviewed baseline and documented thresholds before release. |

### 4.3 Non-goals and assumptions

No editing/deleting/reopening items, multi-user access, remote synchronization, database migrations, arbitrary SQL, network filesystems, job scheduling, API server, authentication, encryption-at-rest, exactly-once external effects, or high-availability guarantees. No automatic retry on arbitrary I/O errors. The operator controls a private workspace and runs one invocation at a time. A second writer is outside supported operation; lock-contention tests characterize safe failure, not supported concurrency. Do not manually edit the database. Generated database files and evidence are runtime artifacts, not new required source-tree leaves. Revisit this decision if the project requirements change.

## 5. Technology stack and environment

| Tool | Role / admission rule |
|---|---|
| CPython 3.12 and 3.13 | Conservative proposed learning matrix, not latest-version claim; verify support and patch releases before work. |
| `sqlite3` | Embedded transactions, bound parameters, backup API and consistency checks; record `sqlite3.sqlite_version`. |
| `dataclasses`, `typing`, `enum` (optional) | Small domain models and interface contracts; annotations do not replace validation. |
| `argparse`, `json`, `tomllib`, `pathlib`, `logging`, `uuid`, `datetime` | CLI, deterministic data formatting, config, path admission, operational events. |
| `time.perf_counter_ns`, `tracemalloc`, `statistics`, `hashlib` | Timings, Python allocation measurements, trial summary and artifact integrity. |
| pytest | Test parametrization, disposable fixtures, subprocess and controlled fault injection. |
| setuptools, build, pip | Local src-layout wheel; no runtime third-party packages. |
| mypy (development) | Verify source-level annotations; no downstream installed typing claim without a marker. |
| Git and GitHub Actions | Reviewed commits and least-privilege CI; local execution first, no publishing. |

Use a regular laptop or VM, terminal and editor, a private local directory on a filesystem supported by SQLite, and an isolated virtual environment. Suggested lab budget: ≤256 MiB free workspace allocation for generated databases, journals, backups and evidence (excluding interpreter/dependency environment); verify available space before each trial. No GPU or paid service is required. On a slower machine reduce benchmark workloads with explicit disclosure, not correctness tests. Obtain authorization before installing packages or triggering paid hosted CI. Do not copy secrets into shell commands, `.env.example` or test fixtures.

## 6. Architecture and original repository structure

```text
Operator -> cli.py (parse, preflight, composition root, output)
                |-> config.py (validated settings + workspace admission)
                |-> logging_setup.py (safe event emitter)
                v
            service.py (use cases and transaction coordination)
                |-> models.py (canonical records, pure validation)
                v
            storage.py (repository and SQLite unit of work)
                v
          workjournal.sqlite3 (items + operation records)

errors.py provides shared typed failures; __init__.py has no I/O.
```

Static imports should flow from outer adapters inward: CLI imports service/config/storage/logging/models/errors; service imports models/errors and depends on a narrow storage protocol declared in `storage.py` (storage must not import service); storage imports models/errors and standard-library SQLite; models/config/logging depend only on their own allowed standard-library dependencies and shared errors. Avoid circular imports and global connections. Inject repository factory and log sink from CLI; pure models never access environment, database or clock. Tests may use a fake repository for service decisions but must also exercise real transactions. The service controls the logical transaction scope; the storage adapter executes SQL and commit/rollback on a single connection.

### 6.1 Original repository tree (unchanged)

```text
10-production-python-application/
├── .env.example
├── .github/
│   └── workflows/
│       └── ci.yml
├── .gitignore
├── README.md
├── acceptance-criteria.md
├── architecture-and-decisions.md
├── benchmark-report.md
├── config.toml
├── data/
│   └── README.md
├── learning-notes.md
├── pyproject.toml
├── release-checklist.md
├── runbook.md
├── security-review.md
├── src/
│   └── prodapp/
│       ├── __init__.py
│       ├── cli.py
│       ├── config.py
│       ├── errors.py
│       ├── logging_setup.py
│       ├── models.py
│       ├── service.py
│       └── storage.py
└── tests/
    ├── test_cli.py
    ├── test_failure_recovery.py
    ├── test_integration.py
    ├── test_security.py
    └── test_unit.py
```

### 6.2 Component contracts

Signatures below are proposed interfaces, not imports from existing files. Implement one clear equivalent and record changes before freezing; do not create additional source modules merely to satisfy a pattern.

| File | Responsibility and interface |
|---|---|
| `__init__.py` | Minimal package initialization; no reads, logging setup, SQLite connection or task execution on import. Version from installed package metadata at CLI `--version`. |
| `models.py` | `Item(item_id, title, state)`, `Request(key, kind, item_id, title)` (title None for COMPLETE), `MutationResult(item_id, state, disposition)`; frozen scalar dataclasses; `normalize_request(...)`, `validate_item(...)`, `canonical_request(...)`. No storage side effects. |
| `errors.py` | `AppError` base with stable code; `InputError`, `ConfigError`, `DomainError`, `StorageError`, `IntegrityError`, `OutcomeUnknownError`; never derive public errors directly from raw SQLite messages. |
| `config.py` | `load_settings(workspace, env, overrides) -> Settings`; validate admitted directory, configuration precedence, file size and types; no database connection. |
| `logging_setup.py` | `configure_logging(level, stream)` returns owned emitter/handler; `emit(event, command, outcome, code, correlation_id, duration_ms)` constructs allowlisted JSON; cleanup handler. |
| `storage.py` | `initialize()`, `transaction(write: bool)` context manager, `get_item(id)`, `get_operation(key)`, `insert_item(item)`, `mark_completed(id)`, `insert_operation(request)`, `counts()`, `check_integrity()`; methods inside an active connection/transaction; adapter implements schema, parameter binding and error classification. |
| `service.py` | `submit(request)`, `complete(request)`, `get(item_id)`, `summary()`, `check()`; canonicalize before storage, coordinate transaction, exact replay precedence and result derivation. |
| `cli.py` | `main(argv=None) -> int`; parse, preflight, open owned resources, invoke use case, emit result/error and log event, close; entry point raises `SystemExit(main())` only under main guard. |
| `tests/test_unit.py` | Pure normalization, models, error mapping and service decisions with controlled doubles. |
| `tests/test_integration.py` | Real DB schema, mutations, replay, reopen, counts and consistency. |
| `tests/test_cli.py` | Installed console script/subprocess, stdout/stderr/exit, config precedence and import purity. |
| `tests/test_security.py` | Path, symlink, input, SQL binding, log disclosure, unexpected config and permissions. |
| `tests/test_failure_recovery.py` | Rollback, lock wait, post-commit loss, backup/restore and corrupt DB handling. |

Supporting documents own their respective evidence: `data/README.md` describes synthetic fixtures, `acceptance-criteria.md` maps requirement IDs to tests, `architecture-and-decisions.md` records trade-offs, `benchmark-report.md` records measured data, `runbook.md` provides verified operations and recovery, `security-review.md` records threats and residual risks, `release-checklist.md` blocks release when evidence is missing, `learning-notes.md` documents learner work and defects. README describes install and use; the TOML/YAML/config files must agree with all these contracts.

## 7. Data contracts, state model and storage

### 7.1 Input fields and normalization

| Field | Rule |
|---|---|
| `item_id` | Exact ASCII `W-` followed by 3–8 decimal digits (`[0-9]`, not Unicode digit class); case-sensitive, no trimming. |
| `key` | Exact ASCII `op-` followed by 3–12 decimal digits; case-sensitive, no trimming; unique across SUBMIT and COMPLETE. |
| `kind` | SUBMIT or COMPLETE, assigned by trusted command selection. |
| `title` | Exact str, raw length ≤80, characters U+0020–U+007E only, trim ASCII spaces at both ends; normalized length 1–80; preserve case and internal spaces. COMPLETE requires None. |
| `state` | OPEN or COMPLETED. The client cannot set it directly. |

Reject type confusion, bool-as-int in numeric configuration, control characters, Unicode lookalikes and unsupported identifiers. Do not silently normalize item IDs or keys. Titles are fictional only; printable ASCII includes apostrophes and semicolons so SQL-binding tests exercise meaningful content. Do not use title as a path, log format string, shell command or SQL identifier. Validation is bounded and must raise a documented failure; assertions are not runtime validation.

Canonical request equality compares the tuple `(kind, item_id, title)` with exact normalized field equality; no digest is required and there is no hash-collision decision. Store canonical fields in the operation table. SUBMIT historical result is OPEN; COMPLETE historical result is COMPLETED. The replay disposition is REPLAYED, while new committed results use APPLIED. Replay of a SUBMIT after completion still returns OPEN in the mutation result; `get` returns COMPLETED. This is intentional and must be explained in README.

### 7.2 State transitions

| State before | Request with new key | State after | Result |
|---|---|---|---|
| Absent | SUBMIT | OPEN | APPLIED |
| OPEN | COMPLETE | COMPLETED | APPLIED |
| OPEN or COMPLETED | SUBMIT | Unchanged | ITEM_EXISTS |
| Absent | COMPLETE | Absent | ITEM_NOT_FOUND |
| COMPLETED | COMPLETE | COMPLETED | INVALID_TRANSITION |
| Any valid current state | Exact previously committed key/payload | Unchanged | REPLAYED, historical state |
| Any | Existing key, changed payload | Unchanged | KEY_CONFLICT |

Key lookup occurs before domain-state and capacity checks **after** request validation. A malformed replay is still invalid input; a valid exact replay remains available when capacity is exhausted. An operation record is written only for a successful mutation. A rejected key may be used for a later valid request. No key expiration or pruning in v1; backup restore rolls the entire history back to a known point, which may remove later keys and requires operator reconciliation before retrying.

### 7.3 Proposed schema v1

Use one reviewed schema, created inside an explicit transaction after exclusive file creation in the trusted workspace. SQL constraints are defense-in-depth; Python validation and semantic checks remain mandatory. This schema is deliberately small; not a general-purpose database migration system.

```sql
CREATE TABLE items (
    item_id TEXT PRIMARY KEY NOT NULL,
    title TEXT NOT NULL CHECK(length(title) BETWEEN 1 AND 80),
    state TEXT NOT NULL CHECK(state IN ('OPEN', 'COMPLETED'))
);
CREATE TABLE operations (
    key TEXT PRIMARY KEY NOT NULL,
    kind TEXT NOT NULL CHECK(kind IN ('SUBMIT', 'COMPLETE')),
    item_id TEXT NOT NULL REFERENCES items(item_id),
    title TEXT,
    UNIQUE(item_id, kind),
    CHECK((kind = 'SUBMIT' AND title IS NOT NULL AND length(title) BETWEEN 1 AND 80)
       OR (kind = 'COMPLETE' AND title IS NULL))
);
PRAGMA user_version = 1;
```

Store only the two tables above, with their expected constraints and SQLite-created indexes. On each normal open verify `user_version`, expected table/column/constraint/index definitions against a reference schema produced from the reviewed DDL (semantic introspection plus reviewed DDL comparison; do not accept arbitrary equivalent-looking schemas), and absence of unexpected user-created triggers/views/tables/indexes. Only use trusted, app-created databases or verified backups. Schema/integrity checks are not a sandbox against malicious SQLite files. No schema modification on normal opens. An interrupted initialization may leave an empty or partial file; do not auto-reinitialize; follow runbook on a fresh workspace.

Configure each connection outside transactions: `PRAGMA foreign_keys = ON`, verify value 1; use rollback-journal DELETE mode and `synchronous=FULL` on initialized local databases (verify mode and settings, reject unsupported mode; do not silently migrate); disable extension loading, never attach arbitrary databases. Use `sqlite3.connect(..., autocommit=True, timeout=...)` on 3.12+ and explicit SQL `BEGIN IMMEDIATE` (writes), `BEGIN` (reads), `COMMIT`, `ROLLBACK`. With `autocommit=True`, Python `commit()`/`rollback()` do not perform the explicit SQL transaction work; do not mix conventions. Close the connection explicitly in `finally` or owned context; the SQLite connection context manager is not a close operation. Use `uri=True` and URI mode `rw` for an existing file to avoid accidental creation; construct the URI from the admitted resolved path (`Path.as_uri()` plus fixed `?mode=rw`). For initialization reserve the absent file with exclusive creation under the admitted directory, then open it in `rw` mode. All actual SQL statements are static and values use placeholders. Never use `executescript` inside the mutation unit of work; create schema with individual statements. Treat rollback or commit exceptions conservatively; do not claim byte-identical database contents after rollback.

### 7.4 Invariants and consistency checks

For logical item set I and committed operation set O:

- All identifiers and titles satisfy canonical validation, all keys unique, item IDs unique; each operation refers to an existing item.
- Each item has exactly one SUBMIT row matching its title. OPEN has zero COMPLETE rows; COMPLETED has exactly one COMPLETE row, with NULL title. No extra or orphan operations.
- `open + completed = total_items`; `total_operations = total_items + completed`.
- 0 ≤ completed ≤ total_items ≤ 2,000; 0 ≤ total_operations ≤ 4,000. Every newly committed mutation increases operations by one, and only SUBMIT increases items by one.
- A successful mutation transaction commits both the domain update and operation record or neither. Every ordinary failure before commit, with confirmed rollback, preserves logical state; if rollback/commit certainty cannot be established, report OUTCOME_UNKNOWN instead.

`check` runs in a consistent read transaction: verify expected schema, `PRAGMA integrity_check` result exactly `ok`, `PRAGMA foreign_key_check` no rows, then independently traverse item and operation rows (bounded retrieval; fail on cap+1) to validate canonical fields and all relational invariants. Integrity check alone does not cover foreign-key violations or business semantics. Return only a stable status and counts when successful; no raw database diagnostic or title in logs. Normal reads and mutations verify schema and the rows they rely on; `summary` checks aggregate invariants; full semantic traversal is explicit `check` and release/recovery requirement. On suspected corruption stop mutations and run the recovery procedure, not repair by guessing.

## 8. Command contract and worked examples

Global options precede the subcommand. Use `prodapp --workspace <existing-directory> [--log-level INFO|WARNING] [--busy-timeout-ms N] COMMAND ...`. `--help` and `--version` require no workspace. All other commands require a workspace. `init`, `summary`, `check` take no command arguments; `submit --key K --item-id I --title T`; `complete --key K --item-id I`; `get --item-id I`. Reject unsupported arguments; no shell interpretation by the application.

Successful business commands produce exactly one UTF-8 JSON object and newline on stdout. Serialize with `sort_keys=True`, compact separators, `ensure_ascii=True`, `allow_nan=False`. `get` fields `item_id,title,state`; mutation fields `item_id,state,disposition`; init field `disposition` CREATED/EXISTING; summary fields `open,completed,total_items,total_operations`; check fields summary plus `status` OK. All failures return no stdout business result and safe structured stderr, except if output itself fails after commit (partial output is possible and must be discarded). JSON logs are separate from business output. Help/version are plain text. Output examples are shown compactly; line endings can follow platform conventions, compare parsed JSON for cross-platform tests.

| Exit | Code(s) | Operator interpretation |
|---:|---|---|
| 0 | OK | Successful command (including replay or existing initialization). |
| 2 | INPUT_INVALID, CONFIG_INVALID, WORKSPACE_INVALID | Correct request or startup configuration; no business mutation. Parser errors must not echo raw argument values. |
| 3 | ITEM_EXISTS, ITEM_NOT_FOUND, INVALID_TRANSITION, KEY_CONFLICT, CAPACITY | Business rejection; no new operation. |
| 4 | STORAGE_UNAVAILABLE, DB_MISSING, SCHEMA_UNSUPPORTED, INTEGRITY_FAILED, INTERNAL_ERROR, OUTPUT_FAILED | Fail closed. STORAGE_UNAVAILABLE is appropriate for known pre-commit storage failure; INTERNAL_ERROR only when no ambiguous mutation remains. Investigate; do not recreate DB automatically. |
| 5 | OUTCOME_UNKNOWN, OUTPUT_FAILED_AFTER_COMMIT | Reconcile original key and request before any new mutation; no promise that change did not occur. |
| 130 | INTERRUPTED | Interrupt before commit with confirmed rollback or no mutation. Interrupt with uncertain outcome uses 5 when controllable; hard kill has OS-dependent status and no guaranteed diagnostics. |

Every handled failure after argument admission attempts to emit an allowlisted terminal stderr event with its code and a fixed message (see §9). Parser failures use a sanitized fixed message and code, even when config is unavailable; do not expose raw arguments. `BrokenPipeError` or another output failure during a read-only command uses OUTPUT_FAILED, exit 4; if a mutation (including creation of the schema by `init`) was committed, use OUTPUT_FAILED_AFTER_COMMIT, exit 5. Flush stdout at the delivery boundary to detect buffered write failures where possible. For uncertain initialization, inspect the workspace and repeat init only if the existing database passes all checks; init has no operation key. A caller must not infer rollback merely from no stdout or a nonzero exit status. The OS may prevent a log/exit from being delivered; document this residual risk.

### 8.1 Canonical fixture (derive expected results before coding)

Create a new disposable directory `lab-a` and copy the repository's nonsecret `config.toml` into it. The following commands run after `prodapp --workspace lab-a init` (expected `{"disposition":"CREATED"}`). The prefix `prodapp --workspace lab-a` applies to each command below. The table defines the exact operation order and expected logical results.

| Step | Command | Exit | Expected outcome | Items / operations |
|---:|---|---:|---|---|
| 1 | `submit --key op-001 --item-id W-001 --title "Review fixture"` | 0 | APPLIED OPEN | 1 / 1 |
| 2 | `submit --key op-002 --item-id W-002 --title "Check totals"` | 0 | APPLIED OPEN | 2 / 2 |
| 3 | `complete --key op-003 --item-id W-001` | 0 | APPLIED COMPLETED | 2 / 3 |
| 4 | `submit --key op-001 --item-id W-001 --title " Review fixture "` | 0 | REPLAYED OPEN | 2 / 3 |
| 5 | `complete --key op-003 --item-id W-001` | 0 | REPLAYED COMPLETED | 2 / 3 |
| 6 | `submit --key op-001 --item-id W-001 --title "Changed"` | 3 | KEY_CONFLICT | 2 / 3 |
| 7 | `submit --key op-004 --item-id W-002 --title "Duplicate"` | 3 | ITEM_EXISTS | 2 / 3 |
| 8 | `complete --key op-005 --item-id W-999` | 3 | ITEM_NOT_FOUND | 2 / 3 |
| 9 | `submit --key op-004 --item-id W-003 --title "Write notes"` | 0 | APPLIED OPEN | 3 / 4 |
| 10 | `complete --key op-006 --item-id W-002` | 0 | APPLIED COMPLETED | 3 / 5 |
| 11 | `complete --key op-007 --item-id W-002` | 3 | INVALID_TRANSITION | 3 / 5 |

Expected step 4 stdout:

```json
{"disposition":"REPLAYED","item_id":"W-001","state":"OPEN"}
```

Expected `get --item-id W-001` after step 11:

```json
{"item_id":"W-001","state":"COMPLETED","title":"Review fixture"}
```

Expected `summary`:

```json
{"completed":2,"open":1,"total_items":3,"total_operations":5}
```

Expected `check`:

```json
{"completed":2,"open":1,"status":"OK","total_items":3,"total_operations":5}
```

Final stored items: W-001 COMPLETED, W-002 COMPLETED, W-003 OPEN. Operation keys: op-001, op-002, op-003, op-004, op-006. There are five APPLIED, two REPLAYED and four rejected mutations; 11 attempts in all, no new operations for replays or rejections. Repeat `init`: EXISTING, no reset. Close process and repeat get/summary/check in a fresh process. Independently inspect the logical tables with read-only queries on the disposable database; do not generate expected values using the application.

### 8.2 Failure and recovery extension

Use a copy of the baseline workspace, not the only database. Inject a storage exception after inserting W-004 using `op-008` but before inserting its operation record. With confirmed rollback, expect exit 4, baseline counts 3/5, W-004 absent, key absent. Remove fault, repeat exact request; expect APPLIED, 4 items/6 operations. In a separate branch from the baseline, inject failure after commit before publishing success for the same mutation. Expect exit 5 or simulated lost output; reopen, repeat exact key/payload; expect REPLAYED, 4 items/6 operations. The two branches converge to the same logical state after successful reconciliation, but first-attempt outcomes differ. A real power outage is not simulated by raising a Python exception; label the evidence accurately.

## 9. Configuration, path admission, resource and packaging contracts

### 9.1 Configuration

The repository `config.toml` is a nonsecret template; copy it into a new workspace as `config.toml`. If absent, documented defaults apply; malformed or unreadable existing config fails closed. Unknown top-level keys or sections, wrong types and invalid values fail even if later overridden. Precedence: validated defaults < validated file < validated environment < explicitly supplied validated CLI options. A layer is validated before merging; no invalid input is hidden by a higher-priority layer. Environment only consumes two named variables; do not reject unrelated environment keys. Never auto-load a `.env` file.

```toml
[app]
log_level = "INFO"
busy_timeout_ms = 1000
```

`log_level` exactly INFO or WARNING; `busy_timeout_ms` int (not bool) 0–5000 inclusive; environment strings must be ASCII unsigned decimal digits of at most four characters, no whitespace, then convert/range-check. CLI uses the same lexical contract. Configuration file size ≤16,384 bytes, read at most limit+1 bytes, strict UTF-8 and TOML parse; exactly one optional `app` table with only the supported optional keys. Defaults match the template. Do not use TOML config to select arbitrary DB paths, executable plugins or SQL. Convert milliseconds to seconds for `sqlite3.connect(timeout=ms / 1000)`; this is a busy-lock timeout, not a guaranteed whole-command deadline.

`.env.example` contains only documented placeholders/defaults:

```dotenv
PRODAPP_LOG_LEVEL=INFO
PRODAPP_BUSY_TIMEOUT_MS=1000
```

### 9.2 Workspace and resource policy

Admit an existing private local directory explicitly selected by the operator. Reject `..` path components, symlink/reparse-point workspace components and config/DB symlinks, non-regular files, special devices, unexpected sidecar file types and filesystem errors before opening. Check resolved location is the admitted workspace, use fixed file names `config.toml` and `workjournal.sqlite3` and known SQLite sidecars only. Refuse preexisting sidecars when initializing a missing DB. For existing trusted app-created DBs, permit regular SQLite-owned journal sidecars and let SQLite recover them; never delete a journal manually. On platforms where no-follow/reparse detection cannot be established, restrict to newly created private directories and report limitation. Path checks are not a defense against an adversary concurrently replacing filesystem entries; threat model excludes adversarial shared directories. Never test against someone else's files. Do not use `chdir` in library modules; resolve paths at composition boundary.

Hard logical caps: 2,000 items, 4,000 operations; each query/iteration used for checking must be bounded at cap+1; maximum title/ID/key lengths as §7. Proposed disk admission: 32 MiB main database before open and before backup; ≤256 MiB workspace planning budget; inspect sidecar sizes and free space before lab. These checks are not an enforced filesystem quota and SQLite may grow during operations. Stop if budget exceeded, keep recovery artifacts, investigate. No unlimited retries, background workers or full-table unbounded output. Ensure connections and handlers close on every path. OS lock wait, interruption and write failures must be tested rather than claimed solved by configuration.

### 9.3 Logging contract

Use one owned stderr handler per invocation; prevent duplicate handlers and propagation to unrelated root loggers; no logging configuration at import. Emit one terminal JSON object for normal admitted commands and handled failures (INFO success; WARNING domain/config failure; ERROR storage/internal/uncertainty). WARNING level suppresses successful INFO events, not errors. Help/version are exempt. Preflight failures use safe default INFO configuration or fallback fixed sanitized event; failures before a valid command use command UNKNOWN. Correlation IDs are generated by the app using UUID4 (test with injected value); never reuse a secret or idempotency key as correlation ID. Do not include raw item IDs, keys, titles, paths, environment, database errors, tracebacks, SQL payload or user-provided format strings. UTC timestamp and nonnegative elapsed milliseconds are observations, not part of deterministic stdout. A correlation ID is not durable evidence of a business commit. Log transport failure must not retroactively undo a commit or be reported as a rollback; best effort with safe fallback, no retry mutation. If normal stdout is delivered, log failure does not change business success; record residual lack of diagnostics. Keep logs in controlled captures with retention limits rather than a permanently growing application log file.

Example terminal event (illustrative fixed clock and ID):

```json
{"code":"OK","command":"submit","correlation_id":"00000000-0000-4000-8000-000000000001","duration_ms":3,"event":"command_finished","level":"INFO","message":"Command completed","outcome":"APPLIED","timestamp":"2026-01-01T00:00:00Z"}
```

Use fixed message/code mapping, allowlisted command/outcome values, JSON escaping and a bounded output record (≤1024 bytes before newline). Test that raw sensitive canaries are absent from stderr, including malformed arguments and SQL exceptions. Do not use global `logging.exception` with untrusted exception messages in normal output.

### 9.4 Package and CI contract

Proposed `pyproject.toml` metadata (version constraints are design baselines to verify and record before installing, not a locked environment):

```toml
[build-system]
requires = ["setuptools>=68"]
build-backend = "setuptools.build_meta"

[project]
name = "workjournal-prodapp"
version = "0.1.0"
description = "Local educational work-item journal"
requires-python = ">=3.12,<3.14"
dependencies = []

[project.optional-dependencies]
dev = ["pytest>=8,<9", "mypy>=1,<2", "build>=1,<2"]

[project.scripts]
prodapp = "prodapp.cli:main"

[tool.setuptools.packages.find]
where = ["src"]

[tool.pytest.ini_options]
testpaths = ["tests"]
addopts = "-ra --strict-markers"

[tool.mypy]
python_version = "3.12"
strict = true
```

Do not claim downstream PEP 561 typing without `py.typed` (not in original tree). Record exact resolved tool versions, hashes of wheel and reviewed dependencies, source commit, Python/SQLite/OS and environment setup in release evidence. Ranges alone are not reproducibility; before acceptance use an approved version-pinned dependency manifest/wheelhouse as generated evidence, not an invented new source leaf. No public publishing. `.gitignore` must exclude `.venv/`, caches, `build/`, `dist/`, egg-info, `.env`, generated workspace DB/journal/backup and local evidence; never ignore original `data/README.md` or `config.toml`. Ignore rules do not remove tracked secrets; review Git index and history separately.

CI design for `.github/workflows/ci.yml`: push and pull_request on authorized repo; read-only contents permission, reviewed action SHAs pinned to full commit, no `pull_request_target` execution of untrusted code, no credentials, no deployment/publishing. Matrix CPython 3.12/3.13 on Linux, plus Windows target check when supported/authorized; record actual jobs and OS. Set bounded job timeout (e.g. 10 minutes) and no continue-on-error for mandatory gates. Install approved dev/build versions, build a wheel, install that exact wheel into a clean test environment, run mypy on source separately, run all five test files from an external cwd via absolute tests path without `PYTHONPATH` or editable install, run `pip check` and installed CLI smoke. Keep logs and JUnit evidence with commit and artifact hash; optional upload uses reviewed SHA, only safe synthetic output. Do not fabricate action SHAs or claim CI ran before it does. If hosted CI is unavailable, record local matrix results and leave hosted gate pending per approved policy.

## 10. Algorithms, state and correctness reasoning

### 10.1 Mutation pseudocode

```text
validate and canonicalize request before opening write transaction
open admitted existing database, validate schema and settings
BEGIN IMMEDIATE
    read operation for key
    if operation exists:
        validate stored operation and related item invariants
        if stored canonical tuple differs: reject KEY_CONFLICT
        result = historical state, REPLAYED
        COMMIT (no logical mutation)
    else:
        verify relevant domain state (duplicate/missing/completed)
        verify applicable capacity limits
        if SUBMIT: insert OPEN item
        if COMPLETE: guarded update OPEN -> COMPLETED, exactly one row
        insert canonical operation record
        derive APPLIED result
        COMMIT
close connection
publish result, then emit best-effort terminal log
```

On a domain rejection or pre-commit exception, roll back the active transaction and verify no ambiguous write remains; if commit was attempted and failed or rollback failed, classify conservatively as OUTCOME_UNKNOWN, close, reopen and reconcile. If commit returned normally, durable state is known within SQLite's documented assumptions, but delivery can still fail. Never catch a failure and return an APPLIED result before commit. If a replay's read transaction cannot be closed successfully, do not report a successful result. Do not use `finally` to return values or suppress errors. Handle `KeyboardInterrupt` explicitly at CLI boundary, not as an ordinary domain exception. No automatic re-execution inside the transaction. Retrying the same canonical request after a trusted reopen is the recovery protocol. If key absent, a fresh execution is permitted only after integrity/operational checks establish database consistency and no uncertain restore history remains; otherwise escalate. If key matches, return historical result; if key conflicts, stop and investigate.

### 10.2 Pure exercise before repository work

Predict the result of each function call before running the example. This demonstrates a narrow pure transition, not the entire application or replay mechanism.

The runnable exercise (save in a disposable scratch file, not an additional required repository leaf):

```python
from dataclasses import dataclass, replace

@dataclass(frozen=True)
class Item:
    item_id: str
    state: str

def complete(item: Item) -> Item:
    if item.state != "OPEN":
        raise ValueError("invalid transition")
    return replace(item, state="COMPLETED")

original = Item("W-001", "OPEN")
updated = complete(original)
assert original.state == "OPEN"
assert updated.state == "COMPLETED"
try:
    complete(updated)
except ValueError:
    print(original.state, updated.state, "rejected")
else:
    raise RuntimeError("expected rejection")
```

Expected output: `OPEN COMPLETED rejected`. Frozen dataclasses restrict assignment through the normal interface; they do not establish a security boundary. The full model adds validated title and identifiers; the service adds replay and transaction semantics. Implement these independently rather than copying the illustration as the final code.

### 10.3 Reasoning obligations

Precondition: admitted workspace, compatible schema, canonical request and consistent relevant state. Postcondition: APPLIED means one new durable operation and appropriate state transition; REPLAYED means unchanged logical state and original result; rejected means unchanged logical state if rollback known. If outcome uncertain, do not assert either postcondition until reconciliation. Inductive argument: initialization satisfies empty invariants; submit adds one item/operation, complete adds one operation and moves one item from OPEN to COMPLETED; replay/reject preserve counts; atomic commit prevents half-applied operations. `check` detects divergence but cannot by itself prove the entire historical sequence or recover external effects.

Time/space: indexed primary-key lookups are typically logarithmic in table size for SQLite's B-tree indexes, not a Python dictionary O(1) guarantee. Capacity count queries and full summary/check scans can be O(n+m) in rows, with SQLite planner and I/O dependent behavior. Full validation may use O(n+m) bounded auxiliary space for maps; a streaming variant can reduce retention at cost of more queries. Model validation is O(L) bounded by field length. One command holds a bounded connection and result; database/journal size and actual latency depend on page size, disk, OS and workload. Do not claim O(1) total memory solely because one result is emitted.

## 11. Guided implementation and independent tasks

| Milestone | Guided work | Independent checkpoint / evidence |
|---|---|---|
| M1 Requirements | Draw request/commit/output boundary; create decision table from §7. | Before coding, independently derive §8 fixture and a fresh 4-request variant. Record oracle and non-goals. |
| M2 Pure models | Implement canonical validation, immutable data and typed error classes. | Write normal/boundary/invalid tests without AI, including bool and control-character rejection. Run pure exercise. |
| M3 Persistence | Implement connection ownership, schema v1, explicit init and transactions with bound SQL. | Demonstrate real SQLite rollback after domain insert, not a mocked success. Reopen and inspect both tables. |
| M4 Vertical slice | Implement service, CLI, exact replay and get/summary/check. | Run canonical fixture through installed entry point; explain historical vs current state; test changed-payload reuse. |
| M5 Operational boundaries | Validate config layers, paths, logs and error mapping; rehearse lock and output failures. | Independently inject a failure and explain why no new key should be minted. Write security review and runbook. |
| M6 Packaging and verification | Build local wheel, clean-install, test matrix, static checks and CI workflow. | Prove installed import origin outside repository; deliberately break a critical assertion and show gate fails. |
| M7 Measurement and release | Repeated benchmark, backup/restore, final security and acceptance review. | No-AI change/defense, reproduce from fresh workspace, record commit/hash and actual evidence; mark unresolved risks. |

Guided assistance decreases each milestone. First write pseudocode and expected outcomes without generated code. If using an AI tool, restrict it to disposable synthetic repository scope, no credentials or external actions; record prompts and changed files, review every diff, verify imports and APIs from documentation, independently execute commands, and do not accept agent claims as evidence. Preserve protected tests and holdout fixture; never delete, mock away, skip or loosen a test merely to pass. If a test itself is wrong, document the independent oracle and approval before changing it.

Independent extension (after baseline): add an operator-visible `list-open` read-only command returning IDs sorted ascending with a fixed maximum of 20 and explicit total/returned counts. No new table, dynamic SQL or new mutation behavior. Before implementation propose input/output and failure contracts, tests, updated architecture/release docs and versioning decision. Treat as separately reviewed extension; do not mix with core acceptance or modify frozen baseline without authorization. Explain why read-only filtering belongs in service/storage rather than CLI business logic.

## 12. Testing and independent oracle

All tests use synthetic temporary directories and real local SQLite when testing transactional behavior. Use parameterized pure tests, controlled fakes for unit boundary logic, and subprocess tests of the installed wheel. Never mutate production files, use network services or require real credentials. Run tests from a clean working directory with no repository import shadowing. Independent expected values come from hand traces or independently written table queries, not the application implementation. Capture actual command, exit, state, test result and commit; the table below is a plan, not an executed test suite.

| ID | Group / owner | Required assertion |
|---|---|---|
| T01 | Unit — item ID | W-001 and max digits accepted; wrong prefix, Unicode digits, whitespace and length rejected. |
| T02 | Unit — key | min/max digit counts, case and invalid symbols; no implicit normalization. |
| T03 | Unit — title | empty, all spaces, 80/81 raw characters, control characters, non-ASCII, apostrophe; only valid title trimmed. |
| T04 | Unit — request shape | COMPLETE has None title; SUBMIT needs str; type confusion and unknown kind rejected. |
| T05 | Unit — immutable model | complete returns new record; original unchanged; invalid state cannot enter model. |
| T06 | Unit — canonical equality | outer spaces normalize; case/internal space differ; kind and item ID included. |
| T07 | Unit — error mapping | all stable codes map to documented exits, no raw exception text. |
| T08 | Unit — config defaults | absent config uses exact defaults; no DB creation from config load. |
| T09 | Unit — config precedence | valid file/env/CLI layers win in order; invalid lower layer still rejects. |
| T10 | Unit — config type | bool/float/negative/5001 rejected; 0 and 5000 accepted. |
| T11 | Security — TOML | malformed, unknown section/key, oversized and invalid UTF-8 rejected. |
| T12 | Security — environment | invalid numeric lexical forms and log values reject; unrelated variables ignored. |
| T13 | Integration — init | empty workspace creates exactly schema v1; valid repeat EXISTING, no reset. |
| T14 | Integration — missing DB | get/summary/submit do not implicitly create; DB_MISSING. |
| T15 | Integration — schema | wrong user_version, missing constraint, extra trigger/view/index rejected. |
| T16 | Integration — submit | item OPEN and operation inserted in one commit; counts 1/1. |
| T17 | Integration — complete | guarded update and operation committed; counts 1/2; OPEN 0. |
| T18 | Integration — canonical fixture | all 11 expected exits/results and final 3/5 counts; verify exact rows independently. |
| T19 | Integration — replay after state change | SUBMIT replay returns OPEN, get returns COMPLETED; no extra rows. |
| T20 | Integration — changed key payload | changed kind, ID or title gives KEY_CONFLICT, unchanged rows. |
| T21 | Integration — rejected key reuse | duplicate or missing item request leaves key absent; valid new request can reuse. |
| T22 | Integration — capacity | new submit at item cap rejected; valid completion remains possible; replay survives cap; test small injected limit plus actual max boundary. |
| T23 | Integration — persisted reopen | new process sees exact state and operation history. |
| T24 | Integration — integrity | `check` passes valid state; missing operation, mismatched title/state and foreign-key errors detected on disposable tampered copy. |
| T25 | Integration — schema constraints | direct duplicate key/operation and invalid state insertion fail in isolated SQLite test. |
| T26 | CLI — installed artifact | import path outside repo, entry point and version, no I/O at import; no editable shadowing. |
| T27 | CLI — help/version | no workspace required, no DB or log side effects. |
| T28 | CLI — valid output | one parseable JSON line, required fields, stable business results, documented stdout/stderr separation. |
| T29 | CLI — invalid argument | exit 2 and sanitized fixed diagnostic; no raw canary or DB mutation. |
| T30 | CLI — logging | allowed fields, correlation ID/UTC timestamp/duration, no duplicate handlers, WARNING suppresses success INFO. |
| T31 | Security — path admission | path traversal, symlinks, nonregular files, unsupported directory rejected in safe disposable fixtures; record OS skip limitation. |
| T32 | Security — SQL binding | title `O'Reilly; SELECT 1` persists literally; no unexpected schema or rows; verify parameter usage by review. |
| T33 | Security — log canary | malformed argv/config and injected DB exception with synthetic secret never leak to stderr. |
| T34 | Recovery — domain insert fault | exception before operation insert rolls back both tables; same key valid after retry. |
| T35 | Recovery — operation insert fault | exception before commit after both writes rolls back both; reopen verifies baseline. |
| T36 | Recovery — commit uncertainty | simulate exception at commit boundary; report OUTCOME_UNKNOWN, inspect persisted state and reconcile before retry. |
| T37 | Recovery — post-commit lost output | committed mutation survives, no second operation after exact replay; exit 5 when controlled. |
| T38 | Recovery — SQLite lock | controlled second connection holds write transaction; bounded configured wait, no indefinite application retry; release lock and reconcile. |
| T39 | Recovery — corrupted/missing DB | corrupt disposable copy rejected; original preserved; no auto-reset or journal deletion. |
| T40 | Recovery — backup restore | create consistent backup, verify integrity/hash/logical counts, restore to new workspace and replay old key; no writes to original. |
| T41 | Recovery — interrupted init/close | pre-commit interrupt with rollback, abandoned init file fail closed; connections close even after error; hard-kill case optional supervised child only. |
| T42 | Security/release — resource admission | oversize input/config/DB check, cap+1 traversal and output bound; no real disk exhaustion. |
| T43 | Independent mutation test | remove operation insert or move it after commit; tests must detect invariant break; revert only disposable branch. |
| T44 | Independent mutation test | change replay precedence or skip payload comparison; fixture/holdout detects wrong replay/conflict. |
| T45 | Integration/release — holdout | reviewer supplies fresh keys, failure order and invalid config after test plan lock; compare hand oracle, protect results. |
| T46 | Benchmark/release | same correctness state across trials, baseline reproducibility, budget decision and actual measured evidence. |

T41 hard-kill extension is conditional and must use only a controlled child process, parent timeout and disposable database; no power-off or filesystem sabotage. Record unsupported platform-specific tests as pending rather than green. A failure injected at a Python seam demonstrates application control flow, not storage hardware durability. A mock proving rollback was called is insufficient; inspect real persisted rows after reopen. For T22, a test-only limit dependency must not expose production CLI knobs; at full default limits use controlled bulk fixture construction preserving schema/invariants, then check. No actual resource exhaustion.

### 12.1 Traceability and independent test design

| Requirements | Minimum test groups |
|---|---|
| FR01–02 | T08–15, T27, T29, T31, T39, T41 |
| FR03–07 | T01–07, T16–23, T25, T34–38, T43–45 |
| FR08–09 | T18–24, T28, T39–40 |
| FR10 | T07, T28–30, T33, T37 |
| FR11 | T34–41, T43 |
| FR12 | T26, T42–46, release evidence gates |
| NFR01–05 | T06, T13–24, T28–29, T34–42 |
| NFR06–09 | all test groups, version/CI evidence, T26, T31–33, T42–46 |

Before executing, freeze expected fixture and holdout separately from implementation (reviewer or learner records timestamp/hash and keeps independent copy). For each test capture requirement ID, input, expected, observed, command, platform, pass/fail and evidence path. Assertions must check both result and state, not merely exit code. Run complete mandatory suite, no unexplained xfails/skips; retain failures and corrected reruns. Record coverage if used as a diagnostic, not substitute for mutation detection. Do not report an example as a test result.

## 13. Performance, security, recovery and engineering trade-offs

### 13.1 Benchmark protocol

Baseline workload: start fresh DB for each trial; for N = 100, 500, 1,000 unique items submit each then complete every even-index item, then replay every original submit, then summary/check. Generate deterministic IDs W-0001… and unique op-000001…; title `Synthetic item NNNN`. Use operation keys 1..N for submit, N+1..N+N/2 for complete, replay original submit key/payload. Expected counts after each full workload: total_items=N, completed=N/2, open=N/2, total_operations=3N/2, mutation calls=5N/2. All N even. Compare logical results before measuring. Capacity fits all sizes. Avoid shell loops that accidentally call live services. Use installed service in a controlled harness to time operations separately from process startup; also measure ten installed CLI subprocess invocations of a read command separately. No addition to original required tree; retain harness as reviewed generated evidence or test helper.

| N | Applied operations | Replays | Mutation calls | Open / completed |
|---:|---:|---:|---:|---|
| 100 | 150 | 100 | 250 | 50 / 50 |
| 500 | 750 | 500 | 1,250 | 250 / 250 |
| 1,000 | 1,500 | 1,000 | 2,500 | 500 / 500 |

Run one unrecorded warm-up on separate disposable state, then at least three independent timing trials per size (fresh database, same interpreter, filesystem, SQLite settings, logging policy, fixture hash and hardware). Record raw elapsed ns, median and min/max; throughput = mutation calls / mutation elapsed seconds (label whether read checks included; exclude read checks from mutation timing). Separate allocation trials with `tracemalloc` started/reset at documented boundary; report peak traced Python bytes, not total RSS or SQLite native memory. Record main DB and sidecar disk bytes and workspace maximum observed, not hard quota. No invented benchmark numbers. Proposed regression alert: median time >1.25× approved same-environment baseline or peak traced allocations >1.5× baseline triggers investigation; zero baseline, changed environment or noisy trials invalidate ratio, not automatic pass. Establish baseline before comparing; reviewer approves budget based on measured device and intended workload. No universal latency/SLO claim. Keep a per-trial 120-second supervisor cap for local lab; timeout is a failed/incomplete trial, stop safely, inspect database before reuse. If machine cannot complete full sizes, report smaller sizes and leave full benchmark gate pending. Never weaken synchronous settings to create misleading speedup.

### 13.2 Threat model and residual risk

| Threat | Control | Evidence / residual risk |
|---|---|---|
| Invalid or adversarial CLI input | Allowlist types/lengths, explicit state machine, parameterized SQL | T01–07, T29, T32; no shell or SQL interpolation. |
| Path escape or accidental overwrite | Fixed DB/config names, private workspace, no-follow checks, explicit init | T14/T31/T39; no defense against concurrent malicious filesystem changes. |
| Duplicate writes after uncertain delivery | Atomic operation ledger, exact canonical equality, replay before current-state checks | T18–21/T34–37; no exactly-once external effects, restore can lose keys. |
| Data disclosure through logs | Strict allowlist, fixed diagnostics and synthetic-only data | T29–33; terminal captures/command history can still contain titles, use synthetic data only. |
| Corruption and lock contention | Transaction, busy timeout, integrity/foreign-key/semantic checks, trusted backup | T24/T38–40; filesystem/hardware reliability not established. |
| Supply-chain or CI compromise | Approved package provenance, exact versions/hashes, pinned action SHAs, least privilege | Review manifest/workflow; no claim of vulnerability-free software or certification. |
| Resource exhaustion | Logical caps, bounded reads, supervised tests, disk admission | T22/T42/T46; no OS-level quota or guaranteed hard deadline. |

No real secret should be needed. If a secret accidentally enters Git, stop, revoke/rotate through its authorized owner and follow the relevant security lesson; merely deleting the file is insufficient. Avoid third-party package installation from unreviewed URLs. Treat SQLite files and repo instructions from unknown sources as untrusted. Use only authorized, locally generated data; do not turn this into a generic file viewer or command runner.

### 13.3 Operational recovery drill and runbook contract

1. Stop further mutations after unexpected storage, schema, integrity or outcome-unknown error. Record sanitized code, correlation ID, exact synthetic key and canonical request in private evidence, observed exit and last known backup. Do not generate a new key to bypass uncertainty.
2. Close application processes normally. Preserve DB and any journal files; do not copy a live database with ordinary file copy, delete journals, run repair SQL or recreate original. On known lock contention, release only your own controlled test connection. If a process was hard-killed, allow trusted SQLite recovery on reopen; if that fails, preserve evidence and stop.
3. For uncertain initialization, inspect the existing file and run check if possible; valid schema and consistent state permit repeating init as EXISTING. A partial or corrupt file requires a fresh workspace, not resetting the original. For an uncertain mutation on a healthy trusted DB: reopen, run `check`, then same-key replay with original canonical payload. If key exists and matches, replay returns original result; if absent and integrity passes, a new execution with the original key may apply, provided no restore changed history; if conflict or check fails, escalate. This is not a generic retry loop.
4. Backup on a healthy quiescent admitted database using Python `Connection.backup` to a **new** exclusively reserved destination in a separate private lab directory, not over an existing backup. Source and destination must differ; open source with existing-file mode and normal SQLite settings, verify integrity before backup; close both handles, check the backup with the same schema and semantic checks in the separate workspace; record SHA-256, logical counts, version, timestamp, source commit, and last confirmed key. Only declare backup usable after checks. Cleanly failed backup is not promoted; keep or remove failed disposable destination only with explicit operator confirmation. No backup CLI required; runbook documents a small reviewed local procedure using the official API, no arbitrary source paths.
5. Restore by copying the **closed verified backup** into a new empty private workspace as `workjournal.sqlite3`, with known safe config; verify hash before opening; do not overwrite original. Run `check`, compare all logical rows and expected key history against backup evidence, replay a known committed key, then verify new synthetic operation in a disposable restored branch. Never assume newer operations survived restore. Reconcile any requests after backup timestamp before resuming; external reconciliation is out of scope and must be escalated.
6. Recovery acceptance: original remains preserved; restored state matches backup (not necessarily latest original); all expected rows/key behavior and exit statuses verified; capture observed timing and note limitations. Recovery time is measured for this exercise only; no RTO/RPO guarantee. Keep evidence safe and clean up generated fixtures only when authorized, after review.

Trade-offs to record in architecture decisions: SQLite vs JSON snapshot (transactional multi-record consistency vs dependency-free file simplicity); explicit request tuple vs hash (small bounded payload exact comparison vs general larger payloads); no key expiry vs unbounded growth (cap plus explicit rejection); one transaction per command vs batching (clear durability boundary vs throughput); single operator vs concurrent multi-client access (scope and simpler reasoning); safe allowlisted logs vs rich diagnostics (privacy vs troubleshooting); embedded DB vs network DB (local reproducibility vs scalability). Do not add infrastructure merely for portfolio aesthetics.

## 14. Reproducibility, deliverables and acceptance gates

### 14.1 Clean environment procedure

Run commands in a private clone or copy with the expected tree. Check Python version and SQLite runtime first. Use a venv and its interpreter explicitly; examples below use POSIX shell syntax. Windows PowerShell equivalents use `.venv\Scripts\python.exe` and `.venv\Scripts\prodapp.exe`; do not assume activation commands are interchangeable. Install approved pinned tools from trusted local wheelhouse or authorized package source (record actual versions/hashes). Example sequence after tools are installed:

```bash
python -m venv .venv
# Install reviewed build/test tools into .venv before the following commands.
.venv/bin/python -m build --wheel --no-isolation
.venv/bin/python -m mypy src/prodapp
```

Use a fresh output directory or a clean checkout; identify the single expected wheel by actual filename and hash. Create a second test venv outside the repository, install approved test dependencies and exact wheel (use `--no-index --find-links` with approved wheelhouse if offline), no editable install. From an external cwd execute that interpreter's `-m pip check`, `-c "import prodapp; print(prodapp.__file__)"`, installed `prodapp --version`, and `-m pytest /absolute/path/to/project/tests` with no `PYTHONPATH`. The import must resolve to the installed artifact, not `src/`. Run the canonical commands in a new private workspace; close/reopen and record results. `--no-isolation` is appropriate only after reviewed build requirements are installed; fail if unavailable. Commands are procedures for the future implementation, not claims of executed builds. Record exact commands and actual outputs including failures. Do not use a broad destructive cleanup command to remove evidence or shared directories.

### 14.2 Documentation cross-file consistency matrix

| Artifact | Must agree with / evidence obligation |
|---|---|
| README | CLI options, exits, schema, install matrix, synthetic fixture, limitations and runbook links. |
| `acceptance-criteria.md` | FR/NFR IDs, T01–T46, independent oracle, evidence paths, vetoes. |
| `architecture-and-decisions.md` | Interfaces, transaction/commit boundary, replay precedence, DDL version and threat assumptions. |
| `benchmark-report.md` | Exact fixture sizes, counts, raw measurements, environment, commit/hash, baseline and thresholds; no expected values presented as measured. |
| `config.toml`, `.env.example` | Exact allowed keys, types/defaults/precedence, no secrets or unknown overrides. |
| `data/README.md` | Fixture steps, canonical titles/keys and rights, safe regeneration, no live data. |
| `pyproject.toml`, `ci.yml` | Package name/version, entry point, Python matrix, build/test tooling, actual approved pin manifest, fail on mandatory test failure. |
| `runbook.md` | Init/normal operations, codes, uncertain outcome procedure, backup/restore evidence and safety. |
| `security-review.md` | Threat matrix, controls, negative-test references, residual risks, no certification claim. |
| `release-checklist.md` | Six gates below; wheel SHA, commit, CI, recovery and benchmark evidence; no release on unresolved critical issues. |
| `learning-notes.md` | No-AI design/changes, independent trace, mistakes, root causes and corrected reruns; attribution and remaining gaps. |
| Source + tests | Implement only approved contracts; tests independently derived, cover both output and persisted state. |

### 14.3 Acceptance gates (all mandatory unless approved stage policy explicitly allows otherwise)

| Gate | Pass evidence | Veto |
|---|---|---|
| G1 Scope and prerequisites | Applicable Stage 1 core admission; approved requirements, oracle, original tree and safety budget. | Missing admission, unexplained scope deviation or no independent oracle. |
| G2 Correctness and persistence | All core functional tests pass, exact fixture/reopen, schema/relational invariants, no mutation after rejected requests. | Wrong replay, false success, partial write, corrupt state or missing test. |
| G3 Failure/security/recovery | Real rollback, uncertainty and restore drills on disposable DB, path/log/SQL negative tests, residual risks documented and reviewed. | Data loss, leak, unsafe overwrite, unresolved ambiguous commit or unverified restore. |
| G4 Packaging and CI | Clean installed artifact, static checks, dependency/commit/hash provenance, mandatory matrix tests and actual CI gate evidence. | Source shadowing, unpinned/unreviewed supply chain, failed/skipped mandatory checks or unverified CI. |
| G5 Performance and operations | Repeatable measured workload, correctness equivalence, reviewed baseline/budget, operational runbook reproduced and resource limits assessed. | Fabricated numbers, incompatible comparisons, uninvestigated regressions or unavailable required benchmark. |
| G6 Independent acceptance | Learner no-AI trace, implementation change, debugging/holdout, test effectiveness and release review; stage governance reconciled. | Cannot explain commit/replay or recover, tests weakened, evidence missing or claims exceed scope. |

The final release checklist records PASS/FAIL/BLOCKED separately for each gate, with commit, artifact digest, exact environments, commands, observed results, evidence location, reviewer, date and residual risk/owner. No averaging a failed security or consistency gate into a passing score. A learner can complete some activities while release remains blocked. A local educational release is not an assertion of production readiness; subsequent deployment and enterprise controls belong to their owning roadmaps. Preserve original filenames; generated evidence is not a substitute for required repository leaves. Do not mark the stage complete until stage-wide requirements and independent mastery are satisfied.

## 15. Common mistakes and debugging guide

| Symptom | Likely cause / investigation | Correction and retest |
|---|---|---|
| Same key creates second row | Lookup after mutation, key not unique or operation stored separately | Verify transaction scope and unique key; rerun T18–21/T43. |
| Replay returns current COMPLETED instead of original OPEN | Result reconstructed from current item state | Derive historical state from stored operation kind; T19. |
| Duplicate item rejection burns key | Key inserted before domain checks outside transaction | Inspect operation table after reject; T21. |
| Rollback appears to work but data persists | Mixing `autocommit=True` with ineffective Python rollback or multiple connections | Explicit SQL rollback on same active connection; reopen real DB; T34–35. |
| Missing DB silently created | Default sqlite connect opens absent filename | Existing-file URI mode; T14. |
| Database locked | Another process/transaction or leaked connection | Stop other authorized invocation, inspect ownership, honor busy timeout; T38; do not delete journals. |
| Corruption fixed by init | Unsafe destructive reset | Preserve original, restore to new directory and compare; T39–40. |
| SQL error includes title on stderr | Raw exception/log argument forwarding | Allowlisted codes/messages, bound parameters; T32–33. |
| Test passes but installed CLI fails | Editable install/source path or stale wheel | Clean install explicit artifact, external cwd and import origin; T26. |
| Benchmark speed improves after unsafe config | Different durability settings or workload, missing checks | Restore matched settings, validate state, rerun G5. |
| CI green with failed tests | continue-on-error, wrong test selection, skipped matrix | Inspect test collection/exit and intentionally fail critical test; G4. |
| Restore replays unexpected new request | Backup older than lost operations | Reconcile history; never assert latest state after restore; G3. |

Debug systematically: reproduce in fresh disposable workspace; write expected versus actual; inspect error code and safe log; isolate pure decision vs storage vs output; use independent SQL query on controlled DB; identify root cause; add regression test before correction; retest affected and full suite; record changes and limitations. Do not edit state directly to make a test pass. Keep faulty fixture for evidence when safe, and restore only through documented process.

## 16. Mastery review and handoff

Answer without AI before reviewing the implementation: (1) Why does key lookup precede checking current item state? (2) Why is exact replay not the same as current state? (3) Which rows change together and which SQL boundary commits them? (4) What can be asserted after confirmed rollback versus uncertain commit? (5) Why does a missing stdout line not prove no mutation? (6) Why must `PRAGMA foreign_key_check` and semantic checks accompany integrity checks? (7) Why is a busy timeout not an end-to-end deadline? (8) What does `tracemalloc` exclude? (9) Why can a clean wheel smoke test find problems an editable install hides? (10) Why are path checks and local SQLite not security isolation? (11) How can an older backup invalidate idempotency history? (12) Which specific tests prove the system detects deletion of the operation record?

Independent defense: derive a new fixture with at least one changed-payload conflict, one post-commit delivery failure and one rejected key later reused; explain every expected row and exit without reading implementation. Implement the independent read-only extension only after baseline review. Introduce a controlled defect in a disposable branch, predict the failing test, demonstrate it, restore the approved behavior and rerun. Perform clean install, recovery and benchmark evidence review with a reviewer or recorded self-review clearly marked as such. Document any AI assistance and distinguish personally demonstrated skills from generated content. If you cannot explain a boundary or reproduce evidence, revisit owning modules, write a fresh test and repeat the defense.

**Completion status template:** Prerequisite admission ___; G1 ___; G2 ___; G3 ___; G4 ___; G5 ___; G6 ___; commit ___; artifact hash ___; unresolved blockers ___; learner independent mastery ___; reviewer/date ___. No statuses prefilled. Record the project in the stage tracker only after evidence exists. Use the [Projects index](README.md), [project acceptance standard](../SC02-Engineering-Verification-Sources-and-Completion/project-acceptance-and-evidence-standard.md), [AI verification rules](../SC02-Engineering-Verification-Sources-and-Completion/ai-assisted-coding-verification-rules.md), [stage completion gates](../SC02-Engineering-Verification-Sources-and-Completion/stage-completion-gates.md), and stage [shared templates](../../../00-Shared_Standards_and_Templates/). Reconcile their actual approved versions before freeze. This project is the last of ten Stage 1 project briefs; it is not the final stage-wide completion gate itself. Downstream use: reuse only the verified package/evidence or architectural pattern in later software, data, ML or AI projects, and independently assess the additional requirements of those contexts.
