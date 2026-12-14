# Project 01 — Idempotent Batch Job with Runbook

**Discipline:** 02-Python Programming & DSA  
**Stage:** 01-Programming & Computational Thinking  
**Category:** C05-Software Quality, Security and Production Engineering  
**Module:** 18-Production-Habits-for-Python-Programs  
**Directory:** Projects/  
**Type:** Integrated independent engineering project with guided milestones  
**Runtime:** CPython 3.13 (reference patch 3.13.5)  
**Project status:** Specification and proposed test plan; learner implementation, execution, independent acceptance and mastery are pending.

## 1. Mission, business problem and learning outcomes

A small warehouse receives synthetic inventory receipts. Each receipt has an operation key and a positive quantity. A batch job must record each intended receipt once, even if the operator runs the same input again after a failure. An output report summarizes committed receipts. An interruption might occur after a database commit but before the report is published. The operator must know whether to retry, inspect, regenerate or escalate rather than blindly deleting state or applying a receipt again.

Build a local command-line program that makes those situations explicit and recoverable. The inventory is purely fictional; recording a receipt means inserting a row, not shipping goods or contacting another system. The primary business source of truth is a SQLite database. The JSON report is derived from it and is never used to decide whether a receipt has already been applied.

A successful project demonstrates engineering decisions, not just a working happy-path script. You must be able to:

- Resolve and validate configuration before opening a database or creating an output file; communicate validation, operational and interrupted outcomes through documented exit statuses.
- Define an explicit operation identity and implement persistent deduplication with transactionally consistent markers and effects. Reject changed intent under a reused key.
- Design pure validation and transformation boundaries independently of persistence, retry and publication.
- Publish complete reports using same-directory temporary files, handle replacement errors and reconcile derived state after interruption.
- Retry only a classified transient, replay-safe operation using attempt limits, timeouts, a monotonic deadline, capped backoff and jitter. Preserve failure causes safely.
- Stop admitting work on cooperative shutdown, close owned resources and restart from durable committed state rather than an in-memory counter.
- Emit structured, correlated, secret-safe operational evidence and reconcile metrics with independently observed state.
- Measure an equivalent workload before proposing optimization; document environment, dependency changes, release checks and rollback constraints.
- Design meaningful unit, integration, regression, subprocess and fault-injection tests, and defend the implementation without AI assistance.
- Deliver a README and runbook that a second person can use to execute, diagnose and recover the program within the stated local model.

**Non-goals:** distributed exactly-once processing; a real warehouse or payments system; cloud services, schedulers, containers, distributed locks or external APIs; multi-writer correctness; high availability; authentication infrastructure; comprehensive database administration; advanced profiling, asynchronous cancellation and enterprise deployment. Do not expand the project into these areas to compensate for a missing core acceptance gate.

## 2. Readiness, scope and learning sequence

The project integrates Modules 06–09 (exceptions, cleanup, package and environment management, testing/debugging), Module 14 (SQLite and clocks), Module 16 (domain boundaries), Module 17 (secure programming), all twelve Module 18 lessons, and introductory concurrency awareness. Module 19 and later modules own deeper concurrency or runtime engineering. If you cannot explain why a transaction and a report replacement are distinct commit boundaries, revisit the relevant lessons before coding.

| Earlier Module 18 topic (relative to module root) | Application in this project |
|---|---|
| [01 — Configuration and environment files](../SC01-Configuration-Validation-and-Startup/01-configuration-and-env-files.md) | Typed configuration, environment injection, secret handling |
| [03 — Validation errors and exit codes](../SC01-Configuration-Validation-and-Startup/03-validation-errors-and-exit-codes.md) | CLI boundary and stable error contracts |
| [12 — Configuration precedence](../SC01-Configuration-Validation-and-Startup/12-configuration-precedence-and-validated-startup.md) | Resolved values, provenance, preflight |
| [02 — Safe logging](../SC02-Logging-Observability-and-Metrics/02-safe-and-useful-logging.md) | Safe event identifiers, levels and stream separation |
| [10 — Structured logs and metrics](../SC02-Logging-Observability-and-Metrics/10-structured-logs-correlation-ids-and-basic-metrics.md) | Run identifiers and measurement reconciliation |
| [04 — Idempotency](../SC03-Idempotency-Safe-Writes-Retries-and-Recovery/04-idempotency-and-repeatable-jobs.md) | Stable keys and atomic marker/effect |
| [05 — Safe file writes](../SC03-Idempotency-Safe-Writes-Retries-and-Recovery/05-safe-file-writes.md) | Stage, flush, replace and cleanup |
| [09 — Bounded retries](../SC03-Idempotency-Safe-Writes-Retries-and-Recovery/09-bounded-retries-timeouts-backoff-and-jitter.md) | Explicit retry policy and injectable time |
| [11 — Graceful shutdown](../SC03-Idempotency-Safe-Writes-Retries-and-Recovery/11-graceful-shutdown-and-recovery-from-partial-failure.md) | Safe work boundaries and recovery |
| [06 — Profiling](../SC04-Performance-Dependencies-and-Release-Operations/06-profiling-and-measuring-before-optimizing.md) | Baseline and correctness-preserving measurement |
| [07 — Dependency upgrades](../SC04-Performance-Dependencies-and-Release-Operations/07-dependency-upgrades-and-supply-chain-awareness.md) | Reviewed lock, environment reproduction and rollback |
| [08 — Operational documentation](../SC04-Performance-Dependencies-and-Release-Operations/08-readmes-runbooks-and-release-basics.md) | Usable operator instructions, smoke tests, release decision |

These links assume the original curriculum directory layout. The project index and module completion gate are separate curriculum documents, not part of this file. Study the project index when available before beginning implementation.

### Readiness diagnostic (without AI)

On paper, answer: (1) how do you distinguish missing configuration from empty text; (2) why is a successful file replacement not a database commit; (3) what happens if a receipt commits and stdout fails; (4) why does a timeout not establish that a side effect did not occur; (5) how would you test a deadline without waiting in real time; (6) why can an exit code of zero still mask a wrong business result? Then write a small independent test that would fail if a pure function returned a different quantity. If you cannot construct an oracle without calling the function under test, remediate with Module 09.

Suggested workflow: contract and risk review → independent design → milestone implementation → negative controls → recovery rehearsal → measured baseline → release packet → independent review and defence. Treat every gate as pending until actual evidence exists. Do not measure mastery by reading time or generated lines of code.

## 3. Authorized environment and project organization

Use a new private directory owned by the learner and an unprivileged account. Use synthetic data only. Never point the program at a real database, a shared directory, a live secret, a production service or an arbitrary command. Run one application process per workspace; reviewer and tests must not modify a live workspace concurrently. The program is not a multi-tenant sandbox. Reject symlinked workspace roots and expected data files, check containment, and assume no malicious concurrent directory modification. A path check is not a complete defence against races in hostile directories.

Technology stack: Python 3.13, standard-library `argparse`, `dataclasses`, `tomllib`, `json`, `sqlite3`, `hashlib`, `pathlib`, `tempfile`, `os`, `logging`, `uuid`, `datetime`, `time`, `random`, `signal`; approved `pytest` for tests. No runtime third-party dependency is necessary. `.env.example` is documentation, not an implicit loader; local environment injection is sufficient. If adding a dotenv library later, review the lock and do not change this project's precedence contract silently.

Suggested **learner-created implementation tree** (not additional entries in the curriculum):

```text
receipt-batch/
├── receipt_batch/
│   ├── __init__.py
│   ├── __main__.py
│   ├── settings.py
│   ├── domain.py
│   ├── store.py
│   ├── report.py
│   ├── retry.py
│   ├── telemetry.py
│   ├── shutdown.py
│   └── cli.py
├── tests/
│   ├── test_settings.py
│   ├── test_domain.py
│   ├── test_store.py
│   ├── test_report.py
│   ├── test_retry.py
│   ├── test_shutdown.py
│   ├── test_telemetry.py
│   ├── test_recovery.py
│   └── test_cli.py
├── tools/
│   ├── prepare_recovery_demo.py
│   └── benchmark.py
├── fixtures/
│   ├── settings.toml
│   ├── receipts-initial.json
│   ├── receipts-conflict.json
│   └── receipts-extension.json
├── docs/
│   ├── architecture-decision.md
│   ├── test-plan.md
│   ├── security-checklist.md
│   └── release-checklist.md
├── evidence/                      # sanitized, no live state or secrets
├── requirements-dev.lock          # reviewed, exact resolved versions/hashes
├── .env.example
├── .gitignore
├── README.md
└── runbook.md
```

A disposable execution workspace lies outside version-controlled source (or under an ignored private scratch directory). It contains fixed names `settings.toml` (optional), `receipts.json` (required for run), `receipts.db` (created only after validation), `report.json` and owned temporary files. The CLI never accepts an arbitrary database/output filename. The learner's test harness creates directories under pytest `tmp_path`. Do not share SQLite sidecar files, credentials, or raw fault traces in version control. Ignore `.venv/`, `.env`, scratch state, `__pycache__/`, database and journal files, report artifacts and raw logs; retain only reviewed synthetic fixtures and sanitized evidence.

### Setup procedure to reproduce in the learner README

1. Create a new repository and virtual environment (`python -m venv .venv`). Activate it using your platform's supported method or invoke its interpreter directly. Verify `python --version` shows the chosen 3.13 patch; record `python -m pip --version` and SQLite version.
2. Review the development dependency source, provenance, compatibility and advisories; generate and review a complete lock for the chosen interpreter/platform using the approved Module 08 workflow. Do not invent hashes or copy this project's suggested reference version as an approval decision. Use a trusted local wheelhouse if available.
3. With the environment active and only reviewed artifacts present, a pip-format fully hashed lock can be installed using `python -m pip install --no-index --find-links ./approved-wheelhouse --require-hashes -r requirements-dev.lock`. The wheelhouse is an operator-supplied approved input, not supplied here. If absent, document the authorized approved-source procedure or mark installation blocked. Do not fall back to arbitrary internet packages. Run `python -m pip check`, `python -m pytest --version` and later `python -m pytest -q` from the repository root.
4. Use `python -c "import sqlite3; print(sqlite3.sqlite_version)"` to record the runtime library, and record OS, architecture, Git revision and lock digest. Test from a fresh environment, not only your working development environment.
5. Copy a fixture to the fixed input filename within a fresh workspace using a safe explicit file operation (do not overwrite a used workspace without approval). Only execute the CLI after you have implemented it. The following are interface requirements, not runnable supplied application commands.

```bash
python -m receipt_batch --help
python -m receipt_batch --workspace scratch/demo run
python -m receipt_batch --workspace scratch/demo run
python -m receipt_batch --workspace scratch/demo recover-report
python -m pytest -q
```

On PowerShell check `$LASTEXITCODE`; on a POSIX shell capture `$?` immediately. A subsequent command overwrites these values. Do not interpret an output file's existence alone as proof of current success. Capture stdout and stderr separately; do not pipe the command into another process and accidentally observe the pipeline's last exit status instead.

## 4. Proposed architecture and boundaries

```text
Operator / private workspace
   |
   v
CLI -> settings resolution -> whole input validation (pure)
   |                                    |
   | invalid: exit 2, no business I/O     v
   |                              ordered receipt units
   |                                    |
   v                                    v
stop controller <- admission check -> replay-safe preflight (bounded retry)
                                        |
                                        v
                     SQLite explicit transaction (one receipt)
                     inspect key + payload, insert marker and effect
                          |                            |
                    rollback on failure           commit or replay
                          |                            |
                          +-------- outcome -----------+
                                        |
                        after all requested units succeed
                                        v
                      validated committed-state snapshot
                                        |
                      canonical report -> staging file -> replace
                                        |
                         terminal status + safe logs/metrics

recover-report: validate config -> validate existing database -> snapshot -> publish
```

Dependencies should flow from orchestration to pure domain logic and explicit adapters. `domain.py` should know nothing of environment variables, filesystem, SQLite, clocks or logging. `settings.py` returns immutable typed settings and a safe provenance map. `store.py` owns SQL and connection lifecycle. `report.py` renders/publishes derived state without modifying the database. `retry.py` receives an operation, clock, sleeper, random source and cancellation check. `shutdown.py` owns stop request state. `telemetry.py` emits allowlisted JSON events and a finite summary. `cli.py` sequences these pieces and maps exceptions to safe boundary outcomes. `__main__.py` propagates the returned integer with `SystemExit`. Avoid globals that make test order matter, imports that acquire resources, or broad retry decorators that accidentally repeat file publication or database writes.

The project contract is normative; proposed module/function names below can be adapted with an ADR (architecture decision record) if the CLI, behavior and tests remain consistent. Recommended signatures (interface sketches, not supplied implementation):

```text
resolve_settings(cli_values, environ, optional_toml) -> Settings, provenance
parse_manifest(raw_bytes) -> immutable sequence of Receipt
payload_digest(quantity) -> lowercase hex string
apply_receipt(connection, receipt, *, stop_check, fault_hook) -> COMMITTED | REPLAYED
read_verified_snapshot(connection) -> immutable ordered receipts
render_report(snapshot) -> bytes
publish_report(workspace, data, *, fault_hook) -> publication outcome
retry_preflight(operation, policy, *, clock, sleeper, rng, stop_check) -> result
main(argv) -> int
```

Implement one composition point that supplies real adapters during normal use, fake ones in tests. Fault hooks belong to test/support code and are not reachable through normal CLI configuration. Hooks must not make test outcomes tautological (e.g., a fake `apply_receipt` returning success proves neither database constraints nor transactions).

## 5. Functional contracts and expected behavior

### 5.1 Configuration and startup (R01)

Global CLI arguments precede the subcommand. `--workspace` is required, a trusted existing private directory selected by the operator; it is not an environment/TOML setting. Resolve the fixed optional `settings.toml`, only if it exists. Precedence for policy keys: built-in defaults < TOML < injected environment < explicitly supplied CLI flags. A flag absent from the CLI must not overwrite lower layers. Missing file is allowed, unreadable or malformed present file is invalid. Read at most 8 KiB of UTF-8 TOML (read at most limit + 1 before parsing). Reject unknown keys, wrong TOML types, unknown `BATCH_` environment keys, and syntactically invalid supplied values even in shadowed layers. After merge validate relationships on the final typed snapshot. Environment values unrelated to `BATCH_` are ignored; never log the environment. Missing values use lower layers; empty values are invalid. TOML uses a flat mapping; no interpolation or implicit `.env` lookup.

| Field | Default | TOML key | Env | CLI option | Valid final domain |
|---|---:|---|---|---|---|
| max_attempts | 3 | max_attempts | BATCH_MAX_ATTEMPTS | --max-attempts | integer 1–5 inclusive |
| attempt_timeout_ms | 100 | attempt_timeout_ms | BATCH_ATTEMPT_TIMEOUT_MS | --attempt-timeout-ms | integer 1–1000 |
| retry_deadline_ms | 400 | retry_deadline_ms | BATCH_RETRY_DEADLINE_MS | --retry-deadline-ms | integer 1–5000 |
| base_delay_ms | 20 | base_delay_ms | BATCH_BASE_DELAY_MS | --base-delay-ms | integer 1–500 |
| cap_delay_ms | 80 | cap_delay_ms | BATCH_CAP_DELAY_MS | --cap-delay-ms | integer 1–1000 |
| shutdown_budget_ms | 2000 | shutdown_budget_ms | BATCH_SHUTDOWN_BUDGET_MS | --shutdown-budget-ms | integer 0–5000 |
| log_level | INFO | log_level | BATCH_LOG_LEVEL | --log-level | DEBUG, INFO, WARNING, ERROR |

For text layers require canonical ASCII decimal digits for integers (no sign, fraction, whitespace or leading zeros except `0`). Reject Booleans as integers in TOML; type-check before range checking. Validate `base_delay_ms <= cap_delay_ms` and `attempt_timeout_ms <= retry_deadline_ms`; all units are milliseconds at the boundary and seconds only for clock APIs, with explicit conversion. All keys are non-secret; `DEMO_SECRET_SENTINEL` is an unrelated synthetic test variable that is ignored. No application credentials are needed.

Example `settings.toml` fixture:

```toml
max_attempts = 4
attempt_timeout_ms = 80
retry_deadline_ms = 400
base_delay_ms = 20
cap_delay_ms = 80
shutdown_budget_ms = 2000
log_level = "INFO"
```

Expected resolution for `BATCH_MAX_ATTEMPTS=2` and `--max-attempts 3`: default 3, file 4, environment 2, CLI 3 → effective value 3, source CLI. With only the file, 4; with file and environment, 2. A present empty environment value is an error, even if the flag is supplied. Show this precedence matrix in evidence. Do not implement this policy using `value or default` (zero is meaningful for the shutdown budget).

Validate subcommand, settings, workspace safety and, for `run`, the entire manifest before opening or creating the database, starting preflight, staging a report or acquiring mutable resources. `recover-report` does not require a manifest, but requires an existing verified database and must never create one. Read-only configuration/manifest inspection is allowed before this gate. Invalid startup on an existing workspace must preserve business state and report bytes, not merely avoid a new file.

### 5.2 Input data (R02)

`receipts.json` is a UTF-8 JSON object with exactly one member `receipts`, whose value is a list of 1–100 objects. Total input maximum 16 KiB. Read a bounded amount; reject invalid UTF-8, invalid JSON, duplicate JSON object keys at any level, nonfinite constants and parser resource errors. Every element has exactly `job_key` and `quantity`; no implicit defaults or normalization of invalid data. `job_key` matches ASCII full match `[a-z][a-z0-9-]{0,31}`. `quantity` is a JSON integer 1–1000, rejecting Boolean, strings, fractional values and null. Repeated keys within one manifest are invalid even when quantities match. Across separate valid invocations repeated keys are expected. All validation occurs before any receipt is applied. Process valid receipts in manifest order. Empty lists are invalid for `run`; `recover-report` may export an already initialized empty database.

`fixtures/receipts-initial.json` (copy as `receipts.json` into a fresh workspace):

```json
{"receipts":[{"job_key":"receipt-001","quantity":7},{"job_key":"receipt-002","quantity":5}]}
```

`fixtures/receipts-conflict.json` (after initial successful run):

```json
{"receipts":[{"job_key":"receipt-001","quantity":8}]}
```

`fixtures/receipts-extension.json` (after initial successful run):

```json
{"receipts":[{"job_key":"receipt-001","quantity":7},{"job_key":"receipt-003","quantity":7}]}
```

The first manifest records two independent receipts, total 12. Running it twice does not make 24. The conflict is not a request to edit an existing receipt. The extension has a new key but the same quantity as receipt-001; that is new business intent and raises the total to 19. Deduplicating solely by payload fingerprint would incorrectly drop receipt-003.

### 5.3 Domain identity, database and transaction (R03)

The sole business effect is one committed receipt row. The key identifies intent; the SHA-256 digest detects inconsistent payloads for that key. Define the canonical digest input as the exact ASCII bytes of `receipt-v1:` followed by canonical base-10 quantity (no newline). For quantity 7, the input is `receipt-v1:7`, and the expected digest is `caf832efe80ce7204ba1c277092525823836df72a76d4ada18031398275c9a05`. This is a versioned fingerprint, not an authentication mechanism. Store and compare the actual quantity as well as the fingerprint; do not equate matching hashes alone with proof of identical intent. Different keys may have the same digest.

Use two tables named `job_markers` (`job_key`, `payload_digest`) and `receipt_effects` (`job_key`, `quantity`). Each key is non-null and unique in its table; the effect refers to its marker through a foreign key. Include database-level type/range constraints where practical (SQLite affinity is not a substitute for application validation). Enable and verify foreign-key enforcement on every connection before opening a transaction. Document schema version 1 (e.g., SQLite `user_version`) and use parameterized SQL for values. No dynamic SQL from untrusted input. A new database may be initialized only after valid startup; create both tables and schema metadata as one transaction. For a valid run, initialize or verify the database before admitting the first preflight, so a failed first preflight may leave a valid empty schema. Check stop before initialization if a stop request has already been observed. Existing databases must match the intended schema and have no orphan marker or effect, invalid quantity/key or mismatched digest. On mismatch fail closed, preserve evidence and escalate; never silently recreate, migrate or discard a database. Record SQLite integrity check and schema verification in the runbook. A corrupt file is an operational failure, not an empty database.

Before each admitted unit use one explicit SQLite transaction. Decide one consistent transaction-control strategy (e.g., `sqlite3.connect(..., autocommit=True)` with SQL `BEGIN IMMEDIATE`, `COMMIT`, `ROLLBACK`; Python connection `commit()`/`rollback()` are not substitutes in that mode). Configure a finite lock wait such as 100 ms and do not automatically retry database lock errors in this project. Close connections explicitly; a connection transaction context manager alone does not close the handle. A rollback should be attempted when a transaction remains active; preserve original failure if rollback itself fails. On uncertain commit outcome, inspect in a fresh verified connection or report unknown and escalate; never assume rollback or blind reapplication.

Within the transaction, inspect the marker and effect for the key:

| Observed committed state | Required decision | Expected change |
|---|---|---|
| Neither row exists | Insert marker and effect and commit | Exactly one row in each table |
| Both exist, digest and quantity match | Replay (no-op) and close transaction | No new business rows or changed quantities |
| Both exist, different valid quantity/digest | Reject conflict | No changes to either table |
| Missing counterpart or inconsistent stored digest | Operational integrity failure | No changes; preserve evidence |

Cap total persisted distinct keys at 1000, checked for a new key inside the transaction. A replay at capacity is allowed; a new key beyond the cap fails operationally, preserving existing state. Quantities are bounded to 1000, so aggregate quantity is at most 1,000,000. The transaction protects the pair of rows, not the entire manifest. If unit 1 commits and unit 2 fails, unit 1 remains committed; the old report may now be stale. Stop at the first failure/conflict; do not admit following units. Restart with the same valid manifest to replay earlier commits and process only uncommitted units. Do not change the identity of a previously committed receipt to bypass a conflict.

The database is the recovery checkpoint: the set of valid committed markers/effects, not a separate `last_index` file. An in-memory index is insufficient after restart. The report is regenerated only after every requested unit returns success/replay, or through the explicit recovery command. Document any transaction journal and durability settings; do not disable SQLite safety mechanisms for benchmark convenience. No promise of power-loss recovery or external exactly-once delivery is implied.

### 5.4 Output report and publication (R04)

`report.json` represents **all** committed effects in the workspace, not only the latest input. Read a consistent verified snapshot sorted by ASCII `job_key` ascending. Render a JSON object with exactly `receipt_count` (integer), `receipts` (array of `job_key`/`quantity` objects), `schema_version` (integer 1), `total_quantity` (integer sum). Encode UTF-8 (all allowed content ASCII); use sorted object keys, compact separators `,` and `:`, no extra spaces, and exactly one trailing LF. Do not include run ID, elapsed time or timestamp in report bytes. Bound serialized report to 128 KiB and reject unexpected state/size before staging. With 1000 rows each of key length at most 32, four quantity digits and compact JSON, the maximum-width fixture occupies 63,080 bytes (including LF), below 131,072 bytes; independently reproduce this bound. Example expected initial output, as one line plus LF:

```json
{"receipt_count":2,"receipts":[{"job_key":"receipt-001","quantity":7},{"job_key":"receipt-002","quantity":5}],"schema_version":1,"total_quantity":12}
```

Expected SHA-256 of those exact 150 bytes including LF: `bfcdc61bd7e96fc7c042f8f57ed2582c6d04e91d95beaac1661b6d4717c6f010`. A replay must preserve exact report bytes, even if a new temporary file is used to regenerate them. A report count matching the DB does not prove per-row agreement; compare rows, quantities and digest.

Publication sequence: render fully → securely create unique temp in destination directory with a fixed prefix `.report-` and suffix `.tmp` → write complete bytes (check short write) → flush Python buffers → synchronize file with `os.fsync` → close handle → `os.replace` to fixed `report.json`. On a known pre-replacement failure, leave existing report byte-for-byte unchanged; remove only the temporary file owned by that invocation, and report cleanup failure separately. On a replacement call with ambiguous outcome, inspect actual state; do not claim previous bytes survived or delete the destination. Directory synchronization may be an explicitly documented optional supported-platform extension; file sync plus replace is not a universal durability guarantee. Reject an existing report symlink or unexpected target type before publication. The directory is private and exclusively owned during the run; same-directory staging avoids cross-filesystem replacement issues.

If database commit succeeded and report generation failed, return non-success and mark report state stale/unknown. Do not roll back an already committed database using ad hoc compensating inserts/deletes. `recover-report` must validate existing state, rebuild the report with the same renderer/publisher and make zero receipt mutations. It is safe to repeat. If the report is missing, corrupted or stale, regenerate from verified committed state; a corrupt database instead requires escalation. Normal cleanup cannot guarantee orphan removal after abrupt termination; inspect only lab-owned files after exclusive access is established. Never bulk-delete a directory or SQLite journal/sidecar files as a recovery step.

### 5.5 CLI outcomes (R05)

| Exit | Meaning | Required interpretation |
|---:|---|---|
| 0 | All requested units succeeded/replayed and report published, or recovery export succeeded | Verify expected business result; code alone is insufficient |
| 2 | Invalid CLI/config/manifest, or valid request conflicts with previously committed intent | No effects for invalid startup; for conflict after prior units, earlier commits remain |
| 1 | Operational failure, integrity mismatch, storage cap, retry exhaustion, timeout or output-publication/delivery failure | Some commits may exist; inspect persistent state; no blind replay |
| 3 | Observed cooperative stop or handled `KeyboardInterrupt` before successful terminal completion | May contain committed units; inspect and restart safely |

Application-specific 3 is a project decision, not the shell's convention for all interrupts. Abrupt OS termination may report a different status and may emit no terminal event. On a validated invocation attempt to emit a single stdout JSON summary after the terminal outcome is known, with `status` (`ok`, `invalid`, `conflict`, `failed`, `stopped`), `reason` (allowlisted code), `report_state` (`current`, `stale_or_unknown`), `run_id` (UUID hex), `mode` (`run`, `recover-report`). Startup validation errors after parsing may use the same schema with a generated run ID; argparse's own early usage error/help may use conventional text and 2/0, documented as exceptions. Diagnostics go to stderr. `current` requires a successful publication from a verified snapshot; conservative `stale_or_unknown` on unsuccessful business execution even if the previous report happens to match. A stdout write/flush error after commit or publication must not trigger reprocessing; return 1 where possible, use safe stderr if available, and treat delivered summary as untrusted/incomplete. A signal observed after the last commit but before publication stops publication; a signal during an admitted replacement may permit that bounded unit to finish, but report 3 if the request is observed before successful terminal completion. Once normal completion is reported, a later external signal is outside that invocation's successful contract.

## 6. Retry, timeout and shutdown design (R06, R07)

### 6.1 Retry scope and deterministic contract

Introduce a harmless local simulated preflight operation before applying each receipt (for example, a synthetic dependency readiness probe that makes no business writes). During ordinary execution it succeeds immediately; injected transient faults exist only in the test/support adapter. It receives a timeout allowance and cooperates with it. The project does not require a real network dependency; distinguish the simulated operation timeout from real connection/read timeouts reviewed in File 09. Do not wrap the entire batch, database transaction, report replacement or stdout in a generic retry loop. Use only an explicitly classified `TransientPreflightError` for retry; a permanent or unexpected exception stops with exit 1, and invalid data is rejected earlier. Never catch `BaseException` as a retryable condition.

The attempt limit includes the first attempt. Create a monotonic deadline once per receipt's preflight; before each attempt, stop if cancellation requested or remaining time is nonpositive. Pass `min(attempt_timeout, remaining)` in seconds. On return check cancellation and deadline again; a result that arrives at or after deadline is not a successful preflight. After a transient failure, preserve its cause (internal exception chain, sanitized public reason), stop on exhaustion, calculate `ceiling = min(cap_delay, base_delay * 2**(attempt_number - 1))` for the failed attempt number starting at 1. Full jitter chooses uniformly in `[0, ceiling]`. Never sleep for a delay greater than or equal to the remaining deadline; fail instead if no time for another attempt. Check before/after the injected sleeper; use short cooperative wait slices or an interruptible wait during normal use. Zero delay is allowed because attempts remain bounded. No additional retry occurs at a second layer. The injected clock and sleeper use the same units. Record oversleep and late operation behavior, not a false hard deadline claim. For unexpected invalid adapter return or clock value, fail rather than spin.

Worked arithmetic (expected deterministic test scenario, not measured runtime): defaults `3` attempts, attempt timeout `100 ms`, deadline `400 ms`, base `20 ms`, cap `80 ms`. Suppose attempt 1 transient after 40 ms, chosen jitter 10 ms; attempt 2 transient after 50 ms, chosen jitter 20 ms; attempt 3 succeeds after 30 ms. Timeline: 0 → 40 → 50 → 100 → 120 → 150 ms. Upper backoffs are 20 and 40 ms; total sleep 30 ms, operation durations 120 ms, elapsed 150 ms, remaining 250 ms. All three allowances are 100 ms. For a separate test with deadline 100 ms, timeout 80 ms, base 20 ms and chosen delay 10 ms: first failure at 70 ms, next starts at 80 ms with allowance 20 ms; a success arriving at exactly 100 ms is rejected. For exhaustion after three immediate failures, exactly three attempts and at most two waits; never sleep after the final failure. For a permanent failure on first call, exactly one attempt and zero sleeps. Use deterministic fake time and fixed jitter samples for assertions; a seeded random source alone is not a substitute for independent expected boundaries.

Maximum nominal preflight budget per 100-unit invocation is 100 × 5 s = 500 s at maximum policy settings (plus other work). Default budget ceiling is 100 × 0.4 s = 40 s, not an overall process deadline. Enforce bounds per receipt, document total worst-case resource consumption, and use subprocess test timeouts. A blocking adapter ignoring the allowance or an OS call can exceed the cooperative budget. A general hard application timeout or scheduler is outside this project.

### 6.2 Graceful stop and recovery contract

In the main thread install supported SIGINT/SIGTERM handlers that only request a stop (simple flag). Restore prior handlers when leaving the owned scope. Do not log, acquire locks, issue SQL, flush files or perform blocking cleanup in a signal handler. On platforms where registration is unsupported, document available mechanisms and test cooperative flag directly. Handle `KeyboardInterrupt` at a suitable boundary, release resources and map incomplete work to 3 when possible. Do not assume forced termination invokes Python cleanup.

When the application first observes the stop flag, set a monotonic shutdown deadline once (now + `shutdown_budget_ms`); repeated signals must not extend it. Admit no new unit or publication after observing stop. During an admitted transaction check stop at controlled safe boundaries, including before commit. If stop is observed and budget is exhausted, roll back any active uncommitted transaction; otherwise allow the already admitted unit to commit only if the last check permits it. A budget of zero means no new commit after observation at a check boundary. After a successful commit never pretend it was rolled back merely because time elapsed; record the outcome and stop. A publication already admitted may finish staging/replacement or abort before replacement when safe; preserve known state and do not claim atomicity across database and file. Close resources in `finally`/context managers; do not intentionally abandon required cleanup to satisfy a number. If work or cleanup exceeds the budget, record overrun and non-success. The deadline is cooperative and begins at observation, not signal delivery; an uninterruptible call can overrun it.

Test a request before unit 1, between units, inside a transaction before commit with budget zero, after commit before reporting, and during a retry delay. On restart, verify committed rows before resuming. On supported platforms optionally send a real SIGINT/SIGTERM to an isolated child only, with an explicit ready handshake and parent timeout; terminate only the child you created, never a real service or other process. Actual forced-kill/power-loss or hardware durability experiments are not required and must not be claimed from simulated exceptions. Never use `kill -9` on a shared application. Report OS-specific skips as unverified.

## 7. Observability, security and resource contracts (R08, R09)

### 7.1 Structured logging and metrics

Emit newline-delimited JSON on stderr with a bounded field allowlist: `timestamp` (UTC ISO 8601), `level`, `event`, `run_id` (fresh generated UUID hex for each invocation), optional `unit_index` (1-based integer), `attempt` (integer), `reason` (fixed enum), `elapsed_ms` (finite nonnegative number), and terminal `metrics` object. Do not log raw input, paths, environment, configuration dumps, arbitrary exception text or SQL bind values. Use explicit reason identifiers such as `INVALID_CONFIG`, `INVALID_MANIFEST`, `KEY_CONFLICT`, `STATE_INVALID`, `STORE_FAILURE`, `PREFLIGHT_PERMANENT`, `RETRY_EXHAUSTED`, `RETRY_DEADLINE`, `REPORT_FAILURE`, `STOP_REQUESTED`, `OUTPUT_FAILURE`, `OK`. Add an ADR for other fixed reasons, preserving stable meanings. Suggested events: `startup_validated`, `unit_committed`, `unit_replayed`, `preflight_retry`, `unit_failed`, `stop_observed`, `report_published`, `terminal_summary`. Use DEBUG/INFO for routine events, WARNING for retries/stop, ERROR for failures. Respect configured minimum severity for nonterminal events; always attempt one terminal summary independent of level. Best-effort logging failure must not replay a side effect; document delivery limitations, retain safe status where possible. No guarantee of telemetry delivery after forced termination.

Use per-invocation in-memory metrics, not a durable counter pretending to be authoritative. Count logical unit outcomes mutually exclusively. For a valid run `planned = len(manifest)`; `committed_new`, `replayed`, `failed_unit`, `aborted_unit`, `unstarted` are integers >= 0; exactly one terminal category per planned unit. A unit is admitted when it passes the stop gate and begins preflight. An unsuccessful admitted unit is failed (conflict, permanent error, timeout, etc.) or aborted (cooperative stop), not both; already committed stays committed. `unstarted = planned - committed_new - replayed - failed_unit - aborted_unit` when there are no unknown outcomes (see full invariant below). `preflight_attempts` counts actual calls, `retry_waits` counts scheduled waits actually invoked (including zero-delay invocation; if cancelled before invocation, zero). `report_published` is 0 or 1 for known successful publication; unknown replacement outcome does not set it to 1. `duration_ms` measures monotonic elapsed invocation time to terminal summary preparation, not exact process lifetime. On an ambiguous DB commit or interruption before outcome observation, do not fabricate counts: include `unknown_unit` in the partition, mark the run incomplete, and reconcile using a fresh connection. Accordingly the full invariant is `planned = committed_new + replayed + failed_unit + aborted_unit + unknown_unit + unstarted` and known outcomes can be asserted on controlled tests. `recover-report` has `planned=0`, zero unit/attempt counters and one publication if successful. Invalid startup uses a separate fixed diagnostic, no business metrics required.

Example expected initial run: `planned=2, committed_new=2, replayed=0, failed_unit=0, aborted_unit=0, unknown_unit=0, unstarted=0, preflight_attempts=2, retry_waits=0, report_published=1`. Second identical run: `committed_new=0, replayed=2`, other values unchanged except run ID/time. Extension: one replay and one new commit. If first commits and second suffers permanent preflight failure: `committed_new=1, failed_unit=1, preflight_attempts=2, report_published=0`. On a publication failure after both commits: `committed_new=2`, `failed_unit=0`, `report_published=0`; don't attribute an export failure to a receipt. Compare these with actual DB differences, not with the same internal counter implementation. No run IDs, raw keys or arbitrary paths as metric label dimensions; run ID belongs in logs, not high-cardinality metric labels. Keep at most O(units × attempts) routine events, do not emit repeated per-byte diagnostics. With at most 100 units and five attempts, even a simple per-attempt plus per-unit policy is bounded; define and test a concrete maximum (e.g., 1200 emitted lines per run, each <= 2048 UTF-8 bytes).

### 7.2 Threat and residual-risk register

| Asset / boundary | Failure or misuse | Required control | Independent verification / residual risk |
|---|---|---|---|
| Manifest, TOML, CLI/env | Malformed, huge, duplicate keys, type coercion | Bounded reads, strict schema, explicit precedence | Invalid fixtures leave existing DB/report unchanged; parser limits not a hostile-input sandbox |
| Workspace paths | Symlink, unexpected special file, accidental overwrite | Private exclusive workspace, fixed names, containment/type checks | Symlink test on supported OS; race against malicious writer excluded |
| Receipt identity | Same key with different payload, duplicate replay | Unique keys, digest plus quantity, transaction | Query rows directly; no distributed protection |
| SQL boundary | Injection, inconsistent rows | Parameterized SQL, FK/constraints, verify stored state | Invalid key and intentionally inconsistent test DB; no hostile DB file security guarantee |
| Report | Truncation, stale output, orphan temp | Same-directory stage/replace, ownership-aware cleanup, recovery export | Compare old/new bytes and actual files; durability and concurrent writers not guaranteed |
| Logs/evidence | Credential or raw exception disclosure, log injection | Allowlist, JSON serialization, finite values/size, sanitized exception mapping | Search synthetic sentinel in all public streams and evidence; no universal redaction claim |
| Retry | Amplification, runaway wait, unsafe re-execution | Single retry layer, budgets, explicit failure types | Fake-clock tests, operation count oracle; noncooperative calls may overrun |
| Dependency and release | Wrong artifact, hidden transitive change | Approved sources, lock/hashes, regression and smoke tests | Clean environment evidence; hash is not publisher authentication |
| Process termination | Lost in-memory progress, incomplete file | Atomic local marker/effect, recovery from DB, scoped cleanup | Controlled interruption and restart; forced kill, OS failure, power loss not established |

Use synthetic sentinel such as `DEMO_ONLY_SECRET_18_7A9` (never a real key) in an unrelated env variable and an injected exception message; also include newline/control text in invalid input. Search stdout, stderr, report, sanitized evidence and any generated diagnostics for the sentinel. The input fixture intentionally contains the sentinel in its invalid-input case; do not include that fixture in the no-leak surface list. Never print full exception strings or full env in error handling. Capture raw debug traces only in temporary private test state if essential, redact before sharing. All resources must be owned and closed: use context managers for file handles, explicit connection close, restore signal handlers and clean staging paths. Bound input, persisted rows, output bytes, retries and log size. A trusted lab cannot prove resistance to all adversarial local attacks.

## 8. Guided build milestones — implementation remains independent

Do these milestones in order. The guidance explains which boundaries to implement and verify, without supplying the final application or the acceptance test suite. Commit a small reviewable change at each milestone. The evidence item is a requirement, not a claim that you have produced it. Before looking at a preceding lesson's solution, attempt your own design and test oracle.

### M1 — Contracts, configuration and pure domain

Create an ADR covering identity, transaction scope, workspace assumptions, report authority and configuration precedence. Write pure parser tests before implementation; distinguish missing keys, unknown keys, duplicate JSON members and Boolean quantities. Define immutable receipt/settings records. Derive a typed payload digest from a validated quantity. Use fixture values rather than calling your digest function to compute its expected result. Show why `int(True)` is a dangerous shortcut. Draw a table of all source layers and compute the winner for three conflicts. Implement CLI argument parsing and safe errors without a database. Independently verify that invalid input cannot trigger a store factory or report publisher; then add a real workspace test proving no artifacts appeared. **Deliver:** R01/R02 tests, precedence table, ADR, input oracle and no-side-effect evidence. Stop if A18-01 fails.

### M2 — Real transaction and replay behavior

Define SQL schema and constraints on paper. Decide how you will identify an existing empty schema versus a wrong schema. Implement schema initialization and stored-state verification, then a real per-unit transaction. First write tests for one new receipt and the same key replay using separate connections and processes. Compare row sets, not simply aggregate quantity. Include two different keys with identical quantity. Add conflict tests, rollback between the two inserts, rollback after the effect insert, and a known commit followed by a raised exception in the calling layer. Failure after commit is not the same as failure before commit. Independently query the two tables using a separate test connection. Capture a before/after state snapshot and reopen after each failure. **Deliver:** A18-02–04 evidence and schema ADR. If your tests can pass with the effect insert deleted, your oracle is inadequate.

### M3 — Safe report publication and recovery

Write renderer tests from the literal fixture JSON and digests in this document. Render before touching output. Implement the staging adapter and real replacement in a private directory. Inject short write, flush/sync and replacement failures at the narrow I/O boundary. Do not replace the whole publisher with a fake that returns the desired answer. Check old bytes, temp entries and resource closure; verify the DB did not change during export. Add `recover-report` using the same renderer and publisher, but never the mutation path. Reopen a previously committed database in a new process, delete or damage only a disposable derived report under test, recover and compare the exact bytes. **Deliver:** A18-05–06 evidence and a recovery state matrix. Avoid relying on a transaction context manager to close files or connections.

### M4 — Bounded retry and graceful interruption

Construct the fake-clock model on paper, then code a retry controller and scripted operation. Test the example timelines in Section 6; verify the operation receives decreasing allowance, that no sleep follows the last failure, and no permanent error is retried. Test cancellation before attempts and after a delay. Inject a stop at the transaction boundary with a zero budget, after commit and between units. Assert no new receipt is admitted after observation, and inspect state independently before restart. Treat rollback, replay, timeout and unknown commit outcomes differently. **Deliver:** A18-07 and shutdown/restart traces. No real sleep in deterministic unit tests; subprocess tests use bounded parent timeouts and independent readiness handshakes.

### M5 — Operational evidence and integration

Implement structured JSON events and a terminal summary using an injected logger/stream rather than global state. Write tests that parse every emitted line, check expected schema, levels, finite numeric values and consistent run ID. Test separate invocations yield different IDs. Reconcile the terminal counters against actual DB state and the fixture's planned units. Fault the output stream after commit and ensure the next run is safe. Test synthetic sentinel exclusion, including malformed inputs and injected exceptions. Run end-to-end CLI subprocess tests with captured streams, exact exit status and explicit cwd/env/timeout. **Deliver:** A18-08, privacy checklist, evidence of cleanup and an integration trace for normal/replay/failure/recovery.

### M6 — Measurement, dependency review and release rehearsal

Build the repeatable synthetic benchmark described in Section 10; establish baseline and preserve raw observations. Decide whether any optimization is warranted. Produce a dependency/environment record and review the lock. Run regression tests in a fresh approved environment, assemble the release artifact identity and smoke oracle, then prepare the independent operator recovery rehearsal. Your documentation is not correct merely because you understand what you meant. **Deliver:** release checklist, benchmark report, README, runbook, A18-09 independent operator transcript or explicit blocker. Do not claim acceptance when the independent reviewer has not executed the runbook.

## 9. Proposed test plan, fault injection and acceptance gates

### 9.1 Test design and isolation

Use pytest as established in Module 09. Test pure functions without database or filesystem where possible; use function-scoped `tmp_path` workspaces for real SQL and filesystem integration, and `monkeypatch` for isolated environment variables/adapters. Use parametrization for invalid variants but retain meaningful IDs and independent expected results. For subprocess tests use the current environment's `sys.executable`, an argument list (`shell=False`), a known cwd, explicit environment, captured output and finite timeout. Do not launch arbitrary commands from data. The subprocess tests must exercise the real CLI with real SQLite files. Verify committed state via separate connections after the child exits; close all handles. A fake clock advances only via scripted operation durations and sleeper, and has no wall-clock wait. Fault injections must be test-scoped, deterministic and reversible. Do not modify the production implementation permanently to force a failure. No scanner, coverage score or generic nonzero exit can substitute for exact behavioral assertions.

Define test oracles before implementation. A useful test has an initial state, stimulus, expected exit/exception, exact persistent state, file outcome and evidence of cleanup when applicable. Record actual separately. Avoid `except Exception: pass`, checking only `assert result`, comparing outputs to themselves, and `sleep`-based race tests. For the minimal pure example below, independently verified literal bytes are used rather than computing expected values with production code. This example does not implement any application function; it is a runnable oracle-integrity drill:

```python
import hashlib

expected = b'{"receipt_count":2,"receipts":[{"job_key":"receipt-001","quantity":7},{"job_key":"receipt-002","quantity":5}],"schema_version":1,"total_quantity":12}\n'
assert len(expected) == 150
assert hashlib.sha256(expected).hexdigest() == "bfcdc61bd7e96fc7c042f8f57ed2582c6d04e91d95beaac1661b6d4717c6f010"
print("oracle bytes and digest agree")
```

Run this as an isolated snippet, then create your own test calling the real renderer and comparing its output directly with the literal fixture. Never use `assert` as a production input-validation mechanism. Tests should still exercise the CLI under `python -O` to catch accidental assertion-dependent validation.

### 9.2 Canonical state table (independent expected outcomes)

Use a fresh private workspace for each independent scenario unless a row explicitly depends on the preceding state. `M/E` means marker/effect row counts. An absent DB and an initialized empty DB are different states. `H0`, `H1`, `H2`, `H3` identify the exact report hashes below. Preserve the old report when a pre-replace error is known; no report exists before the first successful publication. In rows describing a stop/failure after a commit, the database is authoritative and an old report is stale until regenerated. Expected results only.

| ID | Input / action | Initial state | Expected exit | Expected M/E and quantity sum | Expected report |
|---|---|---|---:|---|---|
| S01 | Invalid configuration | Fresh | 2 | DB absent | Absent |
| S02 | Valid initial manifest | Fresh | 0 | 2/2, 12 | H2 |
| S03 | Same initial manifest again | S02 | 0 | 2/2, 12 | H2 identical |
| S04 | Conflict manifest | S02 | 2 | 2/2, 12 | H2 unchanged |
| S05 | Extension manifest | S02 | 0 | 3/3, 19 | H3 |
| S06 | Fail after marker insertion on first new unit | Fresh, valid | 1 | 0/0, 0 (schema may be initialized) | Absent |
| S07 | Fail after effect insertion on second unit | Fresh, initial | 1 | 1/1, 7 | Absent |
| S08 | Restart initial manifest after S07 | S07 | 0 | 2/2, 12 | H2 |
| S09 | Inject known pre-replace failure on extension | S02 | 1 | 3/3, 19 | H2 unchanged |
| S10 | Recover report only after S09 | S09 | 0 | 3/3, 19 | H3 |
| S11 | Repeat recover-report after S10 | S10 | 0 | 3/3, 19 | H3 identical |
| S12 | Request stop between initial units | Fresh, initial | 3 | 1/1, 7 | Absent |
| S13 | Restart after S12 | S12 | 0 | 2/2, 12 | H2 |
| S14 | Request stop before first commit; zero budget | Fresh, initial | 3 | 0/0, 0 | Absent |
| S15 | Permanent preflight failure on first unit | Fresh, initial | 1 | 0/0, 0 | Absent |
| S16 | Exhaust transient retries on first unit | Fresh, initial | 1 | 0/0, 0 | Absent |
| S17 | Recover-report on missing DB | Fresh | 1 | DB absent | Absent |
| S18 | Recover-report on verified empty initialized DB | Empty schema | 0 | 0/0, 0 | H0 |
| S19 | Output flush failure after both initial commits and report replace | Fresh, initial | 1 | 2/2, 12 | H2 published; verify independently; no reprocessing |
| S20 | Recover-report on S12 without finishing batch | S12 | 0 | 1/1, 7 | H1 (does not complete remaining input) |

Expected digests include exactly one trailing LF. They are constants for the given specification, not observed application outputs.

| Report | Byte count | SHA-256 |
|---|---:|---|
| H0 empty | 72 | `bee075b198dd4451dd723f10b22999efb9d2b25700d9d2fb8b992c46bac1f2ed` |
| H1 first receipt only | 110 | `7b68d6c215e64ef85d56ac0e5a707a336c1c8782b6bcb269f5334ba00faad89a` |
| H2 first two | 150 | `bfcdc61bd7e96fc7c042f8f57ed2582c6d04e91d95beaac1661b6d4717c6f010` |
| H3 three | 189 | `41409d4fab4212bcce2de1756ba5933282ba6ca633d551a6864d65aeaeea17ab` |

### 9.3 Traceability to the nine mandatory roadmap gates

All A18 identifiers below are retained exactly. Subtests are proposed acceptance evidence; all execution statuses are **NOT RUN** until the learner supplies actual results. Supplemental requirements R01–R09 in earlier sections refine these gates rather than replace or renumber them.

| Gate | Mandatory behavior | Required cases / oracle | Evidence artifact | Status |
|---|---|---|---|---|
| A18-01 | Invalid startup creates no output or DB effect | S01; missing/empty/unknown settings, precedence conflict, whole-manifest invalid last item; existing DB/report unchanged | precedence matrix, before/after paths and logical rows, safe exit 2 | NOT RUN |
| A18-02 | Initial commit then replay exactly one effect per key | Single-key fixture across separate processes, S02/S03/S05; distinct keys same payload | independent row sets, digest, statuses, no new effect | NOT RUN |
| A18-03 | Reused key with changed payload rejected | S04; conflict after earlier valid unit; earlier commit remains, following unstarted | DB state, exit 2 and safe conflict reason | NOT RUN |
| A18-04 | Failure before commit leaves both tables unchanged for that unit | S06/S07; inject after marker and effect; fresh connection sees unchanged unit; no partial commit | fault trace and before/after row sets, rollback verification | NOT RUN |
| A18-05 | Failed replacement leaves old file and no temp residue | S09 with known no-effect failure; prior report bytes, temp ownership, cleanup | old/new digest, directory listing, actual exit 1 | NOT RUN |
| A18-06 | Rerun regenerates report from DB | S08/S10/S11/S13/S20; repeat manifest after export failure as well as recovery-only | cross-process DB rows, report exact bytes and digest | NOT RUN |
| A18-07 | Bounded retry; no permanent-error retry; exhaustion | S15/S16, fake-clock deadline/timeout/backoff/jitter/cancellation schedules | call counts, allowances and sleep trace, final cause | NOT RUN |
| A18-08 | Logs safe and counts correct | initial, replay, conflict, transient success, partial failure, stop, publication failure, S19; sentinel and JSON schema | sanitized logs, metric reconciliation and actual row counts | NOT RUN |
| A18-09 | Reviewer completes recovery from runbook | independent operator performs Section 11 from clean environment with prepared stale report, verifies exact result | signed/attributed reviewer transcript and decision | NOT RUN |

### 9.4 Required negative, boundary and integration tests

The following are additional test design obligations. Integrate them into the above gate IDs; a pass count is not a substitute for the cases. A case can be implemented with parametrization, not necessarily one separate test function.

| Family | Case and independent expectation |
|---|---|
| Config | Missing file uses defaults; present unreadable/invalid file fails; unknown TOML/env key rejected; Boolean, zero attempt, upper limits, inverted base/cap, timeout greater than deadline; explicit CLI overrides only; shadowed malformed value rejected |
| Manifest | 1 and 100 valid rows; 0 and 101 invalid; quantities 1/1000 accepted and 0/1001/true/false/1.0/"7"/null rejected; keys 1/32 chars valid and 33 invalid; duplicate JSON keys, duplicate job IDs, nonfinite, invalid UTF-8, unexpected structure, oversized bytes and parser error rejected |
| Startup ordering | Invalid final element after valid first creates no effect; same test in populated workspace compares logical state and report bytes; invalid config never calls mutation adapter |
| Persistent identity | Same key same payload across processes; new key same quantity; changed quantity conflict; stored digest mismatch and orphan marker cause failure, not automatic repair; capacity replay allowed, new key denied |
| Transactions | SQL constraint enforcement; failure between rows and before commit; prior independent commits survive; separate connections; lock contention bounded and no blind retry; commit-ack failure reconciled or explicit unknown |
| Report | Empty verified snapshot, sorted rows, exact trailing LF and bytes; max allowed row/key/quantity size; preexisting symlink rejected; missing report recoverable; short write/sync/replace failure; cleanup failure escalated; post-replace ambiguity handled without false old-file claim |
| Retry | Transient then success; permanent/unexpected first failure; exhaustion exact attempts; no wait after final failure; cap reached; jitter endpoints, decreasing allowance; equality at deadline, oversleep, late success, cancellation before/after sleep |
| Shutdown | Stop before admission, during retry, between units, zero budget before commit, request after commit, repeated request no extension, overrun detection, restored handlers, no new work; restart separate process |
| Telemetry | JSON parsing/allowlist, terminal event survives severity filtering, stable run ID per invocation and fresh next ID, nonnegative finite duration, exact partition counters, no high-cardinality metric labels, bounded event count/size, secret/control-character test |
| Output delivery | stdout/stderr separation, safe reason code, exit 0/1/2/3, `--help` exception to JSON contract, stdout write/flush fault after commit, no repeated effect on restart |
| Environment | Actual CPython version and SQLite runtime, fresh approved environment, `pip check`, optimized CLI invalid-input case, platform-dependent signal/symlink skips explicitly recorded |

Negative controls: temporarily in an isolated copy (1) bypass payload conflict comparison, (2) commit the marker before the effect, (3) skip report replacement, (4) allow one extra retry, (5) output raw injected exception message. For each predict a named test that should fail, run it unchanged, record the exact expected failure (not an unrelated import error), then discard the copy and rerun the intact suite. Do not intentionally leave defects in your deliverable or weaken assertions to obtain green tests. These are focused defect checks, not a formal mutation score. Advanced mutation testing, property-based frameworks, coverage architecture and fuzzing belong to Module 20; optional basic coverage can identify untested branches but does not prove acceptance.

### 9.5 Failure investigation workflow

If an assertion fails, preserve the exact minimal fixture, command, stderr, exit and before/after state in private evidence. Reproduce independently in a fresh directory. Identify the violated contract (input, persistence, time, publication, telemetry), trace the first state divergence, inspect stack/variables using debugger or focused instrumentation and compare against your independent oracle. Check whether the test itself is incorrect; change an oracle only with a documented requirement-based reason. Make one focused fix, rerun the previously failing test, then related regression tests and the full suite. Record unresolved failures as blockers; do not delete DBs or modify expected report values to force a pass.

## 10. Performance, dependency and release evidence

### 10.1 Measurement plan

Measure before optimizing. Define the objective (for example, repeatable processing latency for 100 receipts on the chosen local runtime), correctness and safety constraints. Generate synthetic workloads deterministically: 10 fresh unique receipts, 100 fresh unique receipts, 100 replays of a preseeded database, and a mixed manifest of 50 existing and 50 new distinct keys. Stay within capacity. For fresh runs use a different new workspace/database for each round; for replay/mixed seed the same logical baseline outside the timed interval in each independent workspace. Record whether initialization and report publication are included; recommended end-to-end measurement includes CLI-equivalent invocation through report completion but excludes fixture and preseed creation. Do not compare fresh baseline against warmed/replay candidate. Verify exact final rows and output for every round outside timing. Keep file sync and integrity checks enabled.

Use `time.perf_counter()` duration, a warm-up in separate disposable state, at least seven rounds per scenario and alternating baseline/candidate order if testing a change. Record raw durations, median, min/max, environment, storage type if known, interpreter and code identity. Profile a separate representative execution using `python -m cProfile -s cumulative -m receipt_batch --workspace scratch/profile run` only after implementing CLI and preparing a fresh fixture; profiling changes execution cost and is not a benchmark comparison. CPU time is a clue, not wall time. Report resource bounds theoretically (100 input units, 1000 stored keys, 128 KiB output). Do not claim measured memory, production throughput or GPU savings without actual observations.

Mathematical illustration, not benchmark evidence: if 100 units complete in 0.8 s, throughput is 125 planned units/s; if another correct version completes in 0.6 s, speedup is 0.8/0.6 = 1.333×, reduction 25%. Distinguish planned unit throughput from new committed throughput (replay workload may have zero new commits). If an apparent improvement is smaller than run variability or worsens a representative workload, defer it. A valid conclusion is “no change justified.” Never remove a consistency check, fsync, tests or safety control to manufacture speedup.

### 10.2 Dependency and release requirements

Runtime has no third-party requirement in this design; pytest and its resolved transitive dependencies are development tools. Document exact Python patch, SQLite runtime, approved sources, dev lock digest, tool versions and any security advisory assessment. `pip check` validates declared dependency metadata, not application behavior or known vulnerabilities. If approved vulnerability scanning/static analysis is available, run it and record database freshness, scope, result and limitations; otherwise mark blocked/unexecuted. No upgrade is mandated simply to obtain a newer version. Review changelogs and transitive changes if upgrading. Reproduce tests in a clean environment from reviewed artifacts. Keep a known-good source revision and environment record for rollback. Version 1 uses schema and report version 1; do not deploy a previous incompatible schema reader without checking compatibility.

Prepare `docs/release-checklist.md` with actual evidence links for each item: source revision and artifact SHA-256 (manifest from a trusted review process), environment lock, full test outcomes including skips, acceptance gate results, threat review and residual risks, profile/benchmark record, README command rehearsal, recovery transcript, reviewer approval or blocker. A passing hash check establishes byte identity, not correctness or authenticated origin. Release smoke test must execute a fresh initial manifest and replay, verify exit, rows, exact H2, and inspect safe logs. A release is not eligible if any mandatory gate is missing, unsafe or failing. Treat this as local teaching release readiness, not enterprise deployment approval.

## 11. Operational runbook and independent reviewer rehearsal

Write your own `README.md` and `runbook.md` from these requirements, using the Module 18 File 08 document specimens as references rather than copying unrelated commands. The following is a required procedure specification and minimum content, not a supplied executed runbook. A reviewer must be able to follow the actual commands without coaching.

### 11.1 Required runbook sections and operational decisions

| Section | What the operator must be able to do |
|---|---|
| Scope and owner | Identify local synthetic workspace, app revision, authorized operator and one-process constraint |
| Preflight | Confirm approved environment, fixed paths, input/config limits, no symlinks, exclusive ownership; no credentials |
| Start | Prepare initial fixture, run exact CLI, capture stdout/stderr and status; verify expected H2 and row set |
| Routine replay | Run same manifest, verify no added rows and same H2; explain why a fresh run ID is not a new job key |
| Stop | Request supported graceful stop, observe status, wait for process to exit; inspect durable state; no force-kill guarantee |
| Incident triage | Separate invalid config, conflict, retry exhaustion, interrupted work, uncertain commit, report failure and suspected DB corruption |
| Recovery | Reconcile verified DB then regenerate report; restart same manifest only when remaining work is intended |
| Escalation | Stop on unknown commit, orphan/inconsistent state, permission issue, corrupted DB, unknown artifact or cleanup failure; preserve evidence |
| Rollback | Reconstruct known-good compatible code/environment; retain DB; verify schema/report compatibility and smoke output; no destructive reversal |
| Verification and record | Capture actual command, timestamps, process status, row sets, report hashes, recovery point, residual risks and operator decision |

### 11.2 Decision table

| Symptom | Immediate action | Recovery condition |
|---|---|---|
| Exit 2 invalid startup | Correct approved configuration/input; do not change committed data | Revalidate; rerun only intended input |
| Exit 2 key conflict | Inspect intended identity and actual stored quantity; escalate to operator | Never change key merely to avoid conflict; new key only for genuinely new intended receipt |
| Exit 1 preflight exhaustion | Inspect fixed failure reason and policy; stop automatic loops | After dependency/condition is known safe, replay same intended manifest |
| Exit 1 after known DB commit and failed report publication | Confirm DB integrity and exact committed rows; do not reapply effect | `recover-report` recreates derived report; verify hash and row count |
| Exit 3 stop | Confirm process exited; inspect state/checkpoint and temp files | Recover report if needed; rerun original manifest to finish pending work |
| No terminal status or uncertain commit | Do not assume rollback; inspect separate verified connection after exclusive ownership | Reconcile actual state, escalate if inconsistent; only replay same identity when safe |
| Corrupt/inconsistent DB or incompatible schema | Stop; preserve state; consult owner | No automatic restore/reset; approved recovery beyond this lab |
| Orphan `.report-*.tmp` | Confirm no active process, identify owned artifact, record path | Remove only explicitly identified lab-owned orphan with operator approval; rerun verified export |

Do not instruct operators to delete the database, manually insert compensating receipts, disable locks, or erase logs. SQLite may have sidecar files necessary for recovery; do not remove them. A report-only recovery may restore report freshness while leaving a batch incomplete; explicitly identify the last committed receipt and remaining work. Recovery point here is the last observed consistent committed unit, not a measured RPO/RTO guarantee.

### 11.3 Independent recovery drill (A18-09)

Create a learner-owned `tools/prepare_recovery_demo.py` support script (not shipped as a production fault flag) that accepts a path to a **new** private directory, refuses existing targets, uses only fixed synthetic data and injects one known pre-effect replacement error. It must use the actual adapters except the narrow injected replacement failure, and assert its prepared state before handing the directory to the reviewer. It should first run initial receipts successfully (H2), then extension manifest (one replay plus new receipt) with the fault, recording exit 1, three marker/effect rows and total 19, old H2 report unchanged, no owned temp residue. Print only a safe scenario identifier and preparation results; no raw exceptions or env. Preserve fixture/manifest and state; never prepare over an existing project or operator workspace.

Reviewer procedure (after the author has completed code and documentation):

1. Reproduce approved environment and run the README's documented setup, including version check and smoke test in a separate fresh workspace. Record any missing prerequisites rather than asking author to silently fix them.
2. From the documented repository root execute `python tools/prepare_recovery_demo.py --workspace scratch/reviewer-01` using a new target. If preparation fails, stop and record the actual state, do not manually fabricate the stale report or mutate the database to make the scenario pass.
3. Read the documented error/status and identify the distinction between a committed effect and failed export. Verify exclusive process ownership. Use the documented read-only inspection method to independently confirm exactly keys receipt-001, receipt-002, receipt-003 with quantities 7, 5, 7; equal row sets in both tables, count 3, total 19, old H2. Recompute digests and check integrity/schema using a read-only connection. Do not run the mutation command until you understand the scenario.
4. Follow the runbook's recovery command: `python -m receipt_batch --workspace scratch/reviewer-01 recover-report`. Capture immediate exit and both streams; verify exit 0, H3 exact 189 bytes, total 19, zero unit mutations, no staging residue. Inspect actual row sets again.
5. Execute the same recovery command again; verify identical report bytes and database row sets. Run the stored extension manifest once more only after confirming its intended identity; expected two replays, zero new commits, H3. Stop on any mismatch, and preserve the evidence.
6. Record instructions that were unclear, missing expected outcomes, manual corrections required, exact commands and actual results. A18-09 passes only when an independent reviewer completes the procedure using the documented steps without author intervention that changes state or conceals a failure. If unavailable, mark NOT RUN/BLOCKED; self-rehearsal is useful but not independent acceptance.

For read-only inspection the runbook may supply a small reviewed script using SQLite URI mode `ro` (correctly encode an absolute path), `PRAGMA integrity_check`, `PRAGMA foreign_key_check`, and explicit ordered SELECTs of both tables. Validate row identities and quantities against expected fixtures independently of app code. Do not dump a real database or execute untrusted SQL. Use `hashlib.sha256` on the bounded report bytes to compare with the expected digest; the hash calculation is independent of the program's renderer. If any mismatch exists, record it and escalate. The reviewer need not know the internal implementation to follow the runbook.

## 12. Required deliverables and assessment

### 12.1 Submission packet

| Deliverable | Minimum contents |
|---|---|
| Source and dependency record | Code, reviewed exact dev lock, environment versions, synthetic fixture files, source revision, `.gitignore` |
| Requirements and ADR | R01–R09 mapping, identity/precedence/transaction/retry/publication decisions, alternatives, consequences, revisit triggers |
| Automated tests and test plan | Tests mapped to A18 IDs and supplemental cases, oracle, fixture isolation, expected versus actual, negative controls and skipped/unverified reasons |
| Database and output evidence | Before/after independent ordered rows, counts, sums, report digests, recovery point, owned temporary paths and cleanup |
| Retry and shutdown evidence | Scripted attempt allowances, delay trace, last cause, stop boundary, budget observation and restart evidence |
| Security and telemetry | Threat checklist, synthetic sentinel check, safe event samples, metric reconciliation, dependency scan status, residual risks |
| Performance report | Workload definition, raw samples, variation, comparable results, correctness check and reasoned optimization decision |
| README and runbook | Clean setup, exact run/recovery commands, expected states, escalation, operator review transcript |
| Release checklist and completion evidence | Release ID, tests, acceptance status, outstanding limitations, reviewer decision and independent defence record |

Use approved shared test-plan, architecture decision, security checklist, project README, code review and completion evidence templates when available. The original shared standards folder is `02-Python Programming & DSA/01-Programming & Computational Thinking/00-Shared_Standards_and_Templates/`; use `test-plan-and-edge-case-template.md`, `architecture-decision-record-template.md`, `security-and-data-handling-checklist.md`, `project-readme-template.md`, `code-review-checklist.md`, and `completion-evidence-template.md` from that folder. If you cannot access an approved template, use the minimum fields above provisionally and record that compliance is pending; do not invent governance approval. Suggested evidence table fields: acceptance ID, test ID, source revision, runtime/platform, input fixture, initial state, command and fault, expected exit/rows/file, actual exit/rows/file, raw evidence location, reviewer, date, pass/fail/blocked, remediation. Never copy expected values into the actual column without executing. Store raw artifacts privately, and share sanitized evidence only. A skipped case is not a pass.

### 12.2 Independent extension challenges (no supplied solutions)

Complete the first two as separate variations before final defence; the third and fourth are reviewer-selected transfer/remediation challenges. Preserve original contract/tests and work in a separate branch or isolated copy. These do not replace the core gates.

| Challenge | Input and constraint | Acceptance and explanation |
|---|---|---|
| C1 — Changed order and identity | Initial three receipts presented in reverse order with a fresh workspace, then replay in ascending order | Same sorted report bytes and three unique effects; explain why report order is deterministic while processing order differs |
| C2 — Stop then recover | Four valid receipts; stop after two commits, recover report, then resume original manifest | Intermediate report shows two; final report four; no duplicates, exact metric partition; explain recovery versus completion |
| C3 — Retry budget boundary | Reviewer changes policy to deadline 55 ms, attempt timeout 50 ms and provides scripted operation durations and jitter | Derive timeline without AI, then test exact allowance and deadline refusal; no real sleep |
| C4 — New report contract | Add one deterministic derived aggregate in an isolated versioned report format without changing business identity | Independently derive expected bytes and document compatibility/migration implications; old tests remain valid for version 1 |

### 12.3 Independent AI-assisted coding verification

First design the interfaces, schema, transaction boundaries, oracle and retry timeline without AI. Implement at least the domain parser, one real transaction integration test, one fake-clock retry test and one recovery test independently. After this, AI may help explain or review code, but you are responsible for inspecting diffs, validating tool/command permissions, checking test assertions and rerunning tests. Never provide an AI agent real credentials, production access or unrestricted commands. Reject proposals to skip tests, mock away SQLite or fsync in the only integration test, change expected output to fit a defect, delete persistent state or claim coverage/security without evidence. Record what was AI-assisted and what you personally verified. Holdout cases remain unchanged; do not adapt tests to pass a hidden scenario by special-casing fixture IDs.

During defence, close AI tools and explain: why stable key differs from run ID; how transaction rollback prevents orphan rows; what happens at each crash boundary; why a report replacement is not a DB transaction; how to reconcile after an uncertain commit; how attempt limits differ from deadlines; how your fake clock proves backoff; why shutdown is cooperative; how the logs and independent database state reconcile; why a digest and passing tests do not prove production readiness. The reviewer selects one unseen valid fixture, one invalid boundary and one controlled failure. Predict outputs on paper, implement or diagnose a focused change without AI, then run regression tests and explain actual evidence. Failure triggers remediation, not a score adjustment.

### 12.4 Proposed local rubric and completion gates

The roadmap's suggested category rubric can be adapted here as a provisional project self-assessment, not a substitute for the approved completion gate. Correctness/test reasoning 25; debugging/root cause 20; defensive security 20; reliability/recovery 20; evidence/independent explanation 15. Suggested threshold 80/100 **plus** all nine mandatory A18 gates and every critical safety/accuracy requirement. A score cannot compensate for duplicate effects, lost committed state in the defined model, secret leakage, unbounded retries, unsafe workspace actions, missing independent reviewer or falsified evidence. An incomplete gate means project acceptance remains pending. No mastery is implied by generated documentation.

Record actual outcome for each gate, evidence path, owner and remaining remediation. If no independent reviewer is available, complete self-rehearsal and mark A18-09 blocked. If cross-platform testing is unavailable, document supported/untested platform and exact skips. The learner should pass the module completion gate after this project and related practice questions; this file does not award module completion. Revisit relevant lesson and repeat failing gate before moving on.

## 13. Engineering transfer and limitations

The same local pattern supports repeatable expense-ledger entries, data transformation checkpoints, API data collection with verified stable identities, and a documented production Python application. These correspond to the stage projects `01-personal-expense-ledger-cli`, `03-data-quality-and-transformation-pipeline`, `07-concurrent-api-data-collector`, and `10-production-python-application`. In data engineering the committed ledger can be analogous to processed-partition state; in ML/MLOps it can represent a completed synthetic preprocessing unit or evaluation run; in AI systems it can record a validated task result. In each new domain redefine identity, side effects, transactional boundaries and recovery model before reuse. A local receipt transaction is not a guarantee against double external API calls, duplicate LLM token spend or distributed worker races.

This design deliberately assumes bounded synthetic data, one trusted local owner and one running writer, verified local SQLite and a private same-directory report destination. Atomic visibility is not universal crash durability; SQLite commit and file replacement are separate, so report staleness is an expected recoverable condition. A fault hook proves only its modeled scenario. Timeout and shutdown are cooperative, and force-kill, OS failure, power loss, hardware faults, concurrent malicious modification and network filesystems are not established by this project. Do not call the resulting application production-ready without the additional environment-specific evidence and controls it would need. The next project document is the project index; the next learner activity is to implement, test and defend this specification, not to advance on the strength of generated material alone.
