# Project 01 — Regression, Property, and Failure Test Suite

> **Module 20 integrated practical project specification**  
> Discipline: 02-Python Programming & DSA / Stage: 01-Programming & Computational Thinking / Category: C05-Software Quality, Security and Production Engineering  
> Scheduled position: 65/69 (category), 13/17 (module).  
> Suggested effort: 25–40 focused hours after prerequisites; remediate gaps separately. This is a learner implementation task, not a delivered production repository or a record of completed learner work.

## 1. Project overview and problem statement

Build and independently defend a risk-based automated test suite for a small local **synthetic reconciliation ledger**. The ledger ingests records representing integer monetary amounts, validates them, records each unique key once, and emits a deterministic summary. A duplicate of the same record is a no-op; a conflicting duplicate is rejected. A controlled transient failure can be retried once without counting a transaction twice. The project is primarily about *verification*, not implementing a feature-rich financial system.

Imagine a data-processing team whose nightly batch produces apparently valid JSON but sometimes counts replayed records twice or rejects a legitimate boundary amount. High line coverage cannot tell the team whether the business rules are correct. A reliable test architecture must test the contract at the pure function, real storage, CLI and process boundaries; it must also demonstrate that deliberately introduced defects are detected. The same engineering problem appears in AI evaluation datasets, feature ingestion, prediction-job bookkeeping and offline data validation. Here, all data are invented and no live service or financial account is involved.

**Deliverable:** a small learner-created Python project plus a requirement-mapped verification suite, reproducible commands, reports, controlled defect evidence, a triage ticket, an architecture decision record and an independent defence. Use earlier local domain, file, job and retry adapters where their semantics match the contract. You may adapt them rather than start over; inventory and record the differences. Do not claim that any earlier lab automatically satisfies this capstone.

### 1.1 Learning objectives

By completion, you should be able to justify meaningful assertions from requirements, distinguish test levels, make generated inputs reproducible, identify inadequate oracles, investigate survivors, assess coverage gaps, verify actual environment combinations, preserve machine-readable evidence and explain a red-to-green correction without AI. A high test count, a green badge and an impressive coverage percentage are not mastery criteria on their own.

### 1.2 Scope and non-goals

One local process, one small domain, a memory fake and SQLite adapter, a CLI and a bounded retry operation are sufficient. No real accounts, financial transactions, network API, cloud deployment, broker, distributed exactly-once processing, encryption scheme, ORM or web framework. Do not implement native fuzzing, comprehensive concurrency infrastructure, enterprise deployment or payment systems. No real customer data or production credentials. Test only code and resources you own or have explicit permission to exercise. The proposed architecture and budgets below are project-specific choices, not universal standards.

## 2. Prerequisites and curriculum integration

Before starting, independently demonstrate a function assertion and exception test, `tmp_path`, a scoped fixture, a local isolated subprocess, a parameterized SQL operation, a monotonic deadline and a worker cleanup procedure. If you cannot explain one, revisit the corresponding lesson. Do not treat access to the files as completed learning.

| Prerequisite | Transfer into this project |
|---|---|
| C01 computational thinking/invariants | State-transition reasoning and finite-domain model |
| M07 CLI, JSON; M08 packaging and environments | Module entry point, isolated interpreter and artifact boundary |
| M09 testing and debugging | Example tests, independent expected values, regression-first workflow, fixture isolation |
| M11/16 contracts/interfaces; M15 parsing | Public API, repository protocol, input grammar |
| M14 time/random; M19 concurrency | Clock/RNG injection, bounded thread coordination; revisit M19 before mandatory concurrency work |
| M17 secure coding | Bounds, trust boundaries, parameterized SQL, dependency provenance, safe diagnostics |
| M18 production habits | Retry policy, idempotency, safe writes, failure recovery, logs and runbooks |

| M20 lesson (original numbering) | Application |
|---|---|
| [01 Coverage](../SC01-Coverage-Mutation-and-Test-Effectiveness/01-coverage-line-branch-and-what-it-really-means.md) | Statement and branch reports, explain omissions |
| [02 Mutation](../SC01-Coverage-Mutation-and-Test-Effectiveness/02-mutation-testing.md) | Selected mutant detection, survivor classification |
| [03 Pytest architecture](../SC02-Pytest-Architecture-Snapshots-and-Isolation/03-pytest-plugins-hooks-and-conftest-architecture.md) | Fixture scope, collection and plugin integrity |
| [04 Snapshots](../SC02-Pytest-Architecture-Snapshots-and-Isolation/04-snapshot-and-golden-file-testing.md) | Reviewed deterministic report |
| [05 Flaky tests](../SC02-Pytest-Architecture-Snapshots-and-Isolation/05-flaky-tests-and-test-isolation.md) | Order independence, cleanup, triage |
| [06 CLI](../SC03-CLI-Time-Randomness-and-Concurrency-Testing/06-testing-cli-and-subprocess-programs.md) | stdout, stderr, exit status, cwd and file effects |
| [07 Time/random/concurrency](../SC03-CLI-Time-Randomness-and-Concurrency-Testing/07-testing-time-randomness-and-concurrency.md) | Fake clocks, local RNG, bounded synchronization |
| [09 Fuzzing](../SC04-Fuzzing-Properties-and-Contract-Testing/09-fuzzing-basics.md) | Local parser campaign and exact replay |
| [10 Hypothesis](../SC04-Fuzzing-Properties-and-Contract-Testing/10-property-based-testing-with-hypothesis-and-invariants.md) | Generated state traces and independent properties |
| [11 Contracts](../SC04-Fuzzing-Properties-and-Contract-Testing/11-contract-tests-and-deterministic-fixture-data.md) | Same suite for memory and SQLite; wire-format fixtures |
| [08 Matrices](../SC05-Runtime-Test-Matrices-CI-and-Failure-Triage/08-test-matrices-with-tox-and-nox.md) | One orchestrator, actual row identities |
| [12 CI](../SC05-Runtime-Test-Matrices-CI-and-Failure-Triage/12-ci-quality-gates-test-reports-and-failure-triage.md) | Required gates, report integrity and triage |

## 3. Behavioral requirements — establish the oracle before implementation

### 3.1 Data model and grammar

A record is an immutable pair `Record(key: str, cents: int)`. Its wire representation is ASCII bytes `KEY:AMOUNT` with no newline. KEY matches `[A-Z][A-Z0-9]{0,7}`. AMOUNT is decimal ASCII digits, one to five digits, no leading zero except `0`, and represents 0 through 10,000 inclusive. Reject non-bytes at the parser boundary, empty inputs, extra separators, whitespace, Unicode digits, negative numbers, decimals, plus signs and noncanonical leading zeros. Bound input before decoding or conversion: at most 24 bytes per record. The grammar's largest valid representation is 14 bytes; the 24-byte guard limits malformed input too. Use exact integer types for direct domain construction, excluding booleans. The guided specimen assumes validated direct records; the full application must enforce validity at its public repository boundary or make construction private and validate all public paths.

Batch input: binary local file, at most 4,096 bytes, at most 100 records, LF-delimited; optional final LF, no empty records, no CRLF normalization unless a later explicitly approved requirement changes this. Empty file is a valid no-op. Reject any oversized batch before processing. Validate all records before writing any. Use bounded `read(4097)` rather than reading an arbitrarily large file and checking afterward. No symlinks or uncontrolled paths in the lab; use regular files under a private test directory. A check of a pathname is not a complete defense against adversarial concurrent path changes; do not extend this toy CLI to hostile shared directories.

Repository state `S` maps unique keys to cents. The full ledger is limited to 100 unique keys per repository. The single-record operation is atomic with respect to its observable contract: new key returns `True`, same pair returns `False`, different amount for existing key raises `Conflict` without modifying state. A new key when at capacity raises `CapacityError` without modification. A matching duplicate at capacity is still a no-op; a conflicting duplicate is still a conflict. The capacity bound applies to the persistent ledger, not merely the current file. Each successful insertion is committed individually; **the batch is not an all-or-nothing transaction**. If a valid batch encounters a conflict, capacity or operational failure, prior committed records remain; stop at first failure and do not process later records. A batch containing malformed syntax causes no writes because prevalidation runs before application.

### 3.2 Requirements and independent examples

| ID | Normative requirement | Positive example | Negative/boundary example |
|---|---|---|---|
| R01 | Parse canonical bounded record | `A:0`, `Z1:10000` | `A:10001`, `A:01`, `A:` rejected |
| R02 | Validate whole batch before effects | `A:1\nB:2\n` | `A:1\nB:-2` leaves initial state unchanged |
| R03 | Insert once and preserve existing amount | new A:500 -> true; replay -> false | A:501 -> Conflict, A remains 500 |
| R04 | Repository parity and bounded capacity | same trace on memory and SQLite; 100th unique accepted | 101st distinct key rejected; existing key replay remains no-op |
| R05 | Deterministic reporting | A:500, B:700 -> 1200, sorted A then B | reversing input must not reorder report; wrong units detected |
| R06 | Bounded retry only for pre-commit transient error | first transient, second succeeds | second transient propagates, permanent conflict no retry |
| R07 | Partial-batch failure and replay | A succeeds, B fails before commit, replay finishes once | conflict stops later C; no hidden rollback of A |
| R08 | CLI contract | status 0, one JSON object on stdout, stderr empty | bad argument/file/input/conflict status 2; controlled operational failure status 1 |
| R09 | Isolation and cleanup | fresh repository and temporary path per test | failure must still close connection and release workers |
| R10 | Controlled time and randomness | fake monotonic clock, explicit seeded local RNG | budget equality rejects another retry; global random state unchanged |
| R11 | Concurrent wrapper (after M19) | two calls on same key, exactly one insert | conflicting values yield exactly one insert and one conflict |
| R12 | Evidence and reporting integrity | reviewed collected IDs, clean report and runtime identity | skipped required test, missing row or changed report rejected |

Public exceptions: `InvalidRecord(ValueError)`, `Conflict(ValueError)`, `CapacityError(ValueError)`, `TransientError(RuntimeError)` for explicitly known pre-commit transient failure, and `BudgetExceeded(RuntimeError)` for retry budget exhaustion. Do not map every database exception to `TransientError`. An ambiguous commit is not assumed safe; halt and investigate the persistent state before any replay. Never retry unknown, permanent or validation failures by default. For SQLite, use a unique key constraint, parameterized queries, explicit transaction control and rollback on failure; test the real adapter, not a mocked SQL query. Reopen and inspect persisted state. Choose and document transaction mode and connection ownership. `with connection` controls transactions but does not automatically close the connection; explicitly close it.

### 3.3 Independent state model and invariants

For each input record `(k, v)`, independently determine the next state from the requirements table: if key absent and capacity available, add it; if same pair, leave it unchanged; if conflicting or capacity exhausted, leave it unchanged and raise the specified exception. Do not call the real parser, repository or report builder to generate expected values. A small dictionary model in tests is acceptable when its decisions are independently derived and reviewed. Avoid copying production control flow line for line; use trace tables, known literal results and metamorphic checks as complementary oracles.

For any valid state, `0 <= len(S) <= 100`; every amount is an exact integer in `[0,10000]`; total cents equals the sum of stored unique values, not the count of incoming records. Thus total is at most 1,000,000 cents. Replay of a conflict-free batch does not change the persistent state; it changes per-run insertion/no-op counts if those are tracked. Permutation invariance applies to conflict-free inputs that do not exceed capacity, not to arbitrary conflicting or capacity-limited traces. On exception the failing record causes no state change; earlier committed records remain. Every generated property must state its domain and preconditions.

### 3.4 Report and CLI contract

Implement `python -m quality_ledger ingest --db ledger.db --input batch.txt` and `python -m quality_ledger report --db ledger.db`. Paths are supplied by the authorized local operator; tests use private temporary regular files only. Ingest success emits the same state report as `report` after completion. Use canonical JSON: UTF-8, `sort_keys=True`, `separators=(',', ':')`, one final LF, stable ordered records, no timestamps, paths, seeds or runtime metadata. Example independently calculated from `B:700\nA:500\nA:500\n`:

```json
{"count":2,"records":[{"cents":500,"key":"A"},{"cents":700,"key":"B"}],"schema_version":1,"total_cents":1200}
```

Exact keys and types: count and total are exact ints, schema_version is exact int 1, records is a list of objects containing only `cents` and `key`, sorted by ASCII key. Reject extra fields in the version-1 consumer contract. Compare semantic JSON as well as bytes for the golden. Error stdout empty; stderr a short stable diagnostic code (e.g. `INVALID_INPUT`, `CONFLICT`, `CAPACITY`, `IO_FAILURE`, `RETRY_EXHAUSTED`), optional sanitized explanation, no raw payload, secret or full path. `--help` is the documented exception to JSON output, status 0. Parser usage errors may use argparse's standard diagnostic and status 2. Status conventions are local to this project. Simulate operational failures at a local adapter seam, not by manipulating real system disks. Report command on a missing database should reject with status 2 and not create it; ingest may create a new database after valid input prevalidation.

## 4. Proposed architecture and implementation boundaries

```text
local synthetic batch / operator arguments
                |
                v
          CLI + bounded input reader  ---> stdout JSON / sanitized stderr
                |
                v
     pure parser + validation (no I/O)
                |
                v
      job service / explicit retry policy <--- monotonic clock / sleeper
                |
                v
      repository contract (apply, snapshot, close)
         |                       |
      memory fake             SQLite adapter ---> private db file
         +-----------+-----------+
                     v
           deterministic report builder

Tests: unit -> integration -> shared contract -> CLI process
       properties / fuzz -> coverage & mutation -> runtime matrix -> CI audit
```

The diagram is proposed, not an implemented system. Keep parsing/reporting pure and inject dependencies at the service boundary; do not add a DI framework. The fake models storage behavior, not SQL transactions or durability. The SQLite adapter owns connection lifecycle. The service does not know SQLite implementation details. Use function-scoped fixture factories to create fresh repositories; immutable expected values can be module-scoped if truly shared without mutation. Tests should not import `conftest.py` or depend on collection ordering. No global random seed or shared mutable database.

### 4.1 Suggested learner repository layout (not new curriculum entries)

```text
quality-ledger-lab/
  pyproject.toml              # build metadata, pytest and coverage configuration
  requirements-dev.txt        # reviewed, recorded dependency versions
  tox.ini                     # OR noxfile.py, not both required
  quality_ledger/
    __init__.py
    __main__.py               # forward status via SystemExit(main())
    domain.py                 # record, exceptions, parser
    repository.py             # protocol, memory implementation
    sqlite_repo.py            # actual local adapter
    job.py                    # prevalidation, application, retry seams
    report.py                 # deterministic serialization
    cli.py                    # argument handling and stream contracts
  tests/
    conftest.py
    unit/
    integration/
    contract/
    e2e/
    fixtures/                 # reviewed synthetic records and golden JSON
  scripts/                    # bounded fuzz / audit / local gate commands
  docs/                       # requirements, test plan, ADR, triage and runbook
  .github/workflows/quality.yml  # or approved equivalent CI
  evidence/                   # sanitized per-run outputs; exclude bulk data from Git
```

Use one module per responsibility only if helpful. All tests belong to reviewed inventory, including property tests; classify by boundary, not just tool. Distinguish e2e local CLI tests from hosted system tests. Use actual SQLite for integration, test doubles for controllable failure schedules, and no live network in tests. If packaging, test an installed wheel separately as in lesson 06; source-tree success is not wheel verification.

## 5. Environment and tools

Target ordinary CPython 3.12 and 3.13 on Linux x86-64; Windows/macOS and free-threaded variants are stretch environments, not implicitly supported. A laptop with a few GB free memory and disk is sufficient for the tiny workload, but installation sizes depend on environment. No GPU or paid cloud resources required. Use Git, a private local workspace, pytest, Coverage.py, `unittest.mock`, Hypothesis, SQLite from the standard library, Python `subprocess`, `random.Random`, and either tox or Nox. Manual selected mutations are accepted by the roadmap; automated mutmut is optional if available and reviewed (record exact release and platform constraints). Ruff/mypy and security checks follow prior modules; configure relevant rules rather than adding tools indiscriminately.

Example baseline dependency targets aligned with preceding labs: pytest 9.0.2, Coverage.py 7.13.3, Hypothesis 6.165.2. These are proposed teaching pins, not verified cross-runtime or current-security guarantees. Confirm the release metadata, supported interpreters and transitive versions before installing; record an approved change if needed. Use a dedicated venv for orchestration and reviewed package source, not a global install. Do not bypass certificate verification or use an unknown index if installation fails. Use an approved wheelhouse/hashes when available. Verify all package names and versions and run `pip check`; it checks declared dependency consistency, not vulnerability freedom. Security/advisory checks need their own evidence and an authorized data source. Do not publish credentials or full environment dumps.

POSIX setup example (Windows use `.venv\Scripts\python.exe`; do not assume every shell command is portable):

```sh
python3.13 -m venv .venv
. .venv/bin/activate
python -m pip install -r requirements-dev.txt
python -m pip check
python -VV
python -m pytest --version
```

Create `requirements-dev.txt` with reviewed versions before running install. If unavailable, record the setup error and use finite-domain verification to continue learning; required Hypothesis execution remains BLOCKED. A missing interpreter or matrix tool also remains BLOCKED; do not mark it as pass or silently narrow the supported matrix. Limit downloads to approved packages; do not run arbitrary generated commands.

## 6. Threat model, resource policy and operational requirements

| Asset / trust boundary | Risk | Required control and test |
|---|---|---|
| Raw bytes -> parser | malformed/oversize data, costly work | size first, strict grammar, invalid-input tests, bounded worker |
| File path -> local filesystem | traversal, symlinks, accidental overwrite | private directory, approved paths, no real data; test only owned fixture paths |
| Input -> SQLite | query injection, incorrect commit | parameter binding, unique key, real adapter tests, rollback and reopen |
| Retry -> state mutation | double insert, ambiguous commit | retry only known pre-commit errors, duplicate contract, stop otherwise |
| CLI -> child process | command injection/hang | explicit argv and interpreter, shell=False, timeout, controlled env, no descendants |
| Logs/reports -> artifacts | private data leakage, false evidence | synthetic data, no raw inputs or credentials, reviewed filenames, separate run IDs |
| Plugins/dependencies -> runner | arbitrary code execution/test suppression | reviewed plugin list, disable uncontrolled autoload, verify inventory, least privilege |
| AI suggestions -> repository | weakened tests, unsafe commands, fabricated results | independent review, no-AI holdout, reject unsupported claims |

Project-specific budgets: batch 4096 bytes / 100 records; record 24 bytes; ledger 100 keys; CLI child timeout 5 s; test worker campaign 5 s wall / 2 s CPU / 128 MiB virtual address space on supported Linux (verify actual resource limit, raise if runner startup fails only with documented justification, never silently disable); core dumps disabled; fuzz at most 300 initial cases plus 60 minimization calls; Hypothesis target `max_examples=80` per property with bounded strategies and per-example diagnostic deadline 200 ms. Hypothesis settings do not guarantee a hard total runtime or exact call count. Use an outer watchdog for whole processes (e.g. 60 s local suite, 5 min CI job, 10 min mutation budget; record any actual adjustment after measurement). A deadline for a future is not thread termination. Use no child descendants in teaching tests; kill/reap direct child on timeout, do not claim a generic process-tree sandbox. Use disposable nonprivileged worker or appropriately configured container/OS limits for fuzzing; `tracemalloc` is not an enforced process memory ceiling. No exhaustion experiments against host resources. Stop if the limit cannot be enforced. Retain bounded logs (e.g. 64 KiB per diagnostic file, 10 MiB evidence per run), keep bulky files out of Git, delete only known owned temporary artifacts; no recursive broad cleanup commands. Record measured runtime and limits, not production SLOs.

Log event name, synthetic run identifier, attempt, result code and elapsed monotonic duration; keep stdout machine-readable. Do not log raw batch contents or full environment. Inject clock, sleeper and RNG. Retry at most twice total (first call plus one retry), fixed 100 ms backoff, 500 ms total retry budget, no jitter in mandatory path. Use monotonic elapsed time; if budget exhausted at equality, no new attempt. A success observed after deadline is not accepted as timely; it may already have committed, so report outcome uncertainty and reconcile state rather than assume rollback. Optional jitter variant uses local seeded RNG and independent delay bounds; cryptographic randomness is not used or replaced. No arbitrary real sleeps for tests. Separate the full deadline policy from the deliberately smaller guided specimen.

## 7. Test architecture and requirement-mapped plan

Prepare a reviewed test plan before adding implementation. For each row record test ID/node ID, requirement, level, data, exact expected behavior, evidence file and risk. Keep IDs stable where possible; do not force a fixed test count across independently implemented solutions.

| Test ID family | Requirements | Level | Essential scenarios and oracle |
|---|---|---|---|
| T01 | R01 | unit | literal valid/invalid/boundary examples; exact exception type |
| T02 | R02 | integration | empty, max batch, malformed second record, >4096 and >100; inspect before/after |
| T03 | R03–04 | contract | same suite for fake and SQLite, same key replay/conflict/full capacity |
| T04 | R04 | integration | real DB reopen, rollback failing operation, parameterized query review |
| T05 | R05 | unit/contract | independent literal JSON; exact types and keys; permutation; golden diff |
| T06 | R06/R10 | unit | mock transient then success, twice transient, permanent error, budget equality, late outcome |
| T07 | R07 | integration | deterministic pre-commit failure at second record; prior commit retained, replay finishes |
| T08 | R08 | e2e | actual child process input, stdout/stderr/status, missing file, invalid CLI, persisted data |
| T09 | R09 | integration | reversed order, function scope, intentional assertion failure cleanup |
| T10 | R01/R03/R05 | properties | canonical parsing, replay, preservation, sum, independent model |
| T11 | R01 | fuzz | bounded random/structured/mutated bytes, crash/semantic oracle, replay |
| T12 | R11 | integration | coordinated workers, conservation, failure propagation, cleanup |
| T13 | R12 | gate self-tests | missing report/row, skip, failure, low coverage, identity mismatch |

Normal, boundary, invalid and failure cases should be explicitly reviewed. Representative table for state `S={A:500}`: `A:500` -> false and same S; `A:501` -> Conflict and same S; `B:700` -> true and S total 1200; with full state existing matching key -> false; distinct key -> CapacityError. Review both semantic result and absence of side effect on rejection. For `A:1\nB:-1`, starting state must be identical after rejection; for `A:1\nB:2\nC:3` where B has deterministic permanent pre-commit failure, A persists and C absent. Check replay separately. Tests should fail for the wrong reason if their own setup is broken; classify setup error separately from product defect.

### 7.1 Isolation, fixtures and golden baseline

Keep literal fixtures under `tests/fixtures/` with version and provenance documented. Derive the golden example above by hand before running the program. Compare bytes (including final LF) and independent semantic keys/types/total/order. Do not normalize order, amounts, schema version or integer types. If a requirement changes, generate candidate output to a separate new file, inspect `git diff --no-index` (status 1 means differences), explain semantic consequences and obtain reviewer approval before changing baseline. Never auto-update on failure. Use temporary repository paths, fake clock instances and local RNG per test. Reverse order of selected tests using explicit node IDs; record actual order and environment. Investigate instability; repeated green results are not proof. If quarantine is necessary, require owner, ticket, expiry, risk disposition and no silent passing of mandatory checks.

## 8. Guided implementation activities — bounded reference specimen

The following two files demonstrate a small subset of the specification: canonical parser, validated-record dictionary transition and one retry on a pre-commit error. They deliberately omit full batch, capacity, SQLite, CLI, deadline, Hypothesis, hosted CI and concurrency implementation. They are not the capstone solution. Run them in a separate scratch directory, not as replacements for your project modules. Predict normal results, boundary failures and mutations first.

### File: `specimen.py`

```python
from dataclasses import dataclass
import re
from typing import Callable

class InvalidRecord(ValueError):
    pass

class Conflict(ValueError):
    pass

class TransientError(RuntimeError):
    pass

@dataclass(frozen=True)
class Record:
    key: str
    cents: int


def parse(raw: bytes) -> Record:
    if type(raw) is not bytes or len(raw) > 24:
        raise InvalidRecord('record type or size')
    match = re.fullmatch(rb'([A-Z][A-Z0-9]{0,7}):([0-9]{1,5})', raw)
    if match is None:
        raise InvalidRecord('record syntax')
    key, number = match.groups()
    if len(number) > 1 and number.startswith(b'0'):
        raise InvalidRecord('noncanonical amount')
    cents = int(number)
    if cents > 10_000:
        raise InvalidRecord('amount out of range')
    return Record(key.decode('ascii'), cents)


def apply_record(state: dict[str, int], record: Record) -> bool:
    # Validated Record only; caller owns the state and serialization.
    if record.key in state:
        if state[record.key] != record.cents:
            raise Conflict('record conflict')
        return False
    state[record.key] = record.cents
    return True


def retry_once(operation: Callable[[], str], sleep: Callable[[float], None]) -> str:
    # Only pre-commit transient errors are retryable under this contract.
    try:
        return operation()
    except TransientError:
        sleep(0.1)
    return operation()
```

### File: `tests/test_specimen.py`

```python
import itertools
import random
from unittest.mock import Mock
import pytest
from specimen import Conflict, InvalidRecord, Record, TransientError, apply_record, parse, retry_once

@pytest.mark.parametrize(('raw','expected'), [(b'A:0',Record('A',0)),(b'Z1:10000',Record('Z1',10000)),(b'ABCDEFG8:9999',Record('ABCDEFG8',9999))])
def test_valid(raw, expected):
    assert parse(raw) == expected

@pytest.mark.parametrize('raw',[b'',b'A:',b'a:1',b'A:-1',b'A:01',b'A:10001',b'A:1\n',b'A:\xff',b'ABCDEFGHI:1',b'A'*25,'A:1'])
def test_invalid(raw):
    with pytest.raises(InvalidRecord):
        parse(raw)

@pytest.mark.parametrize('amount',[0,1,10000])
def test_duplicate(amount):
    state = {}
    rec = Record('A',amount)
    assert apply_record(state,rec) is True
    assert apply_record(state,rec) is False
    assert state == {'A':amount}

def test_conflict_preserves_state():
    state = {'A':1}
    with pytest.raises(Conflict):
        apply_record(state,Record('A',2))
    assert state == {'A':1}

def test_finite_domain():
    for keys in itertools.product(('A','B'),repeat=3):
        for amounts in itertools.product((0,1,2),repeat=3):
            state = {}
            expected = {}
            for key, amount in zip(keys,amounts):
                if key in expected and expected[key] != amount:
                    with pytest.raises(Conflict):
                        apply_record(state,Record(key,amount))
                else:
                    assert apply_record(state,Record(key,amount)) is (key not in expected)
                    expected[key] = amount
                assert state == expected
                assert sum(state.values()) == sum(expected.values())

def test_seeded_bytes():
    rng = random.Random(123)
    for _ in range(100):
        raw = rng.randbytes(rng.randrange(25))
        try:
            record = parse(raw)
        except InvalidRecord:
            continue
        assert 0 <= record.cents <= 10000
        assert raw == f'{record.key}:{record.cents}'.encode('ascii')

def test_retry_success():
    operation = Mock(side_effect=[TransientError(), 'ok'])
    sleep = Mock()
    assert retry_once(operation,sleep) == 'ok'
    assert operation.call_count == 2
    sleep.assert_called_once_with(0.1)

def test_retry_exhausted():
    operation = Mock(side_effect=TransientError)
    sleep = Mock()
    with pytest.raises(TransientError):
        retry_once(operation,sleep)
    assert operation.call_count == 2
    sleep.assert_called_once_with(0.1)

def test_no_retry_permanent():
    operation = Mock(side_effect=Conflict)
    sleep = Mock()
    with pytest.raises(Conflict):
        retry_once(operation,sleep)
    assert operation.call_count == 1
    sleep.assert_not_called()

def test_immediate_success():
    operation = Mock(return_value='ok')
    sleep = Mock()
    assert retry_once(operation,sleep) == 'ok'
    operation.assert_called_once_with()
    sleep.assert_not_called()
```

Run in the specimen root after installing reviewed pytest and Coverage.py:

```sh
PYTEST_DISABLE_PLUGIN_AUTOLOAD=1 python -m coverage run --branch --source=specimen -m pytest -q --junitxml=baseline.xml
python -m coverage report -m
python -m coverage json -o coverage.json
```

The expected correct specimen has 24 collected test items. `test_finite_domain` explores `2^3 × 3^3 = 216` three-operation traces, 648 state transitions; these are not 216 collected pytest items. It is a restricted sequential domain, not Hypothesis. The seeded byte campaign runs 100 bounded cases; it can miss valid input entirely. It is a demonstration, not the supervised full campaign. It does not use OS memory limits, so do not extend it to an untrusted or expensive parser. The independent literal examples detect errors that a simple round-trip oracle can miss. The model in this specimen is intentionally small; improve its independence with explicit state tables and independently specified metamorphic properties in your implementation.

On disposable copies, change `cents > 10_000` to `cents >= 10_000`, disable leading-zero rejection, change duplicate result from `False` to `True`, and broaden the caught exception to include `Conflict`, one at a time. Predict which tests fail, record the actual exit status, restore exact source bytes and rerun baseline. Do not edit both tests and implementation to make a mutant pass. If a mutant survives, first verify it was executed, then decide if it is equivalent under the contract, a missing assertion or a harness issue. A syntax error, timeout or crash is a separate outcome; not automatically a behavioral kill.

## 9. Independent implementation sequence (milestones)

Use the following sequence; the guidance deliberately becomes less prescriptive. Commit one logical change at a time; retain failing reproduction before fix. Each checkpoint requires an evidence artifact and independent explanation.

| Milestone | Work | Evidence / review exit condition |
|---|---|---|
| P0 | Inventory prior adapters, tests and requirements; identify reuse vs new work | baseline commit, requirements R01–R12, risk table and gaps |
| P1 | Build validated domain and state model; test normal/boundary/invalid and exception contracts | literal oracle table, initial regression tests, clean collection |
| P2 | Implement memory + SQLite repositories and job service; preserve partial-batch contract | shared suite on both; real persistence and failure/replay traces |
| P3 | Separate fixtures and report, CLI and test doubles; reverse selected test order | golden diff or baseline approval, CLI statuses, before/after state, cleanup evidence |
| P4 | Add property tests, finite-domain model and supervised local fuzz | actual generated results, replayable counterexamples or honest no finding; budgets |
| P5 | Measure coverage and mutation effectiveness; improve suite | baseline/final coverage, mutant table, survivor reasoning, regression tests |
| P6 | Add fake clock/RNG and bounded concurrency scenario | deterministic retry traces, worker results, cleanup, no schedule-proof claim |
| P7 | Configure one runtime orchestrator, CI gate and report audit | exact required rows, actual runtime identity, deliberate red/green gate |
| P8 | Independent review, no-AI change and defence | reviewed evidence index, holdout results, limitations and remediation |

P0–P2 may use lesson examples for reference, but you own the implementation. P3–P6 require your own code and test decisions; explain any borrowed fragment and adapt the interface. P7–P8 are independent design tasks. Do not ask AI to write the final holdout implementation or assertions. If the concurrency prerequisite is missing, learn the minimum relevant M19 material before P6; record BLOCKED until demonstrated rather than skip the required acceptance ID. A reviewer may approve an explicitly scoped nonconcurrent variant only through recorded requirement change, not silent omission.

## 10. Generated testing, fault simulation and debugging

### 10.1 Hypothesis requirements

Implement at least three meaningful generated properties: (1) canonical valid record parses to independently generated fields and invalid boundary cases reject; (2) conflict-free batch replay/permutation preserves unique-record state and independently computed total; (3) sequential repository operation traces agree with independently justified model, including conflict and capacity exceptions. Generate small key alphabets, cents in bounds, lists up to 20 entries, and a separate boundary strategy near 0/10000 and capacity. Use explicit `@example` for known regressions or ordinary pytest tests. Do not generate expected output by calling SUT. Avoid excessive `assume`; construct valid input directly. For state traces instantiate fresh state inside each generated call; a function-scoped pytest fixture is not automatically recreated for each example. Do not suppress health checks indiscriminately. Full-capacity cases can be example tests instead of expanding every generated trace.

Proposed API pattern (adapt to your implementation; execution requires Hypothesis):

```python
from hypothesis import given, settings, strategies as st

@given(st.integers(min_value=0, max_value=10_000))
@settings(max_examples=80, deadline=200)
def test_canonical_amount(cents):
    from quality_ledger.domain import parse
    record = parse(f"A:{cents}".encode("ascii"))
    assert record.key == "A"
    assert type(record.cents) is int
    assert record.cents == cents
```

Preserve failing literal inputs, seed if used, Hypothesis version and example-database policy. Shrinking attempts to simplify a failure; it is not guaranteed to produce the globally smallest input. Replay with a normal regression test even if the database is missing later. Introduce one disposable mutation and show actual generated failure; if no failure found, improve strategy or oracle and document the result. If tool unavailable, finite enumeration may support partial work, but no Hypothesis acceptance until actual run. Never fabricate minimized output.

### 10.2 Bounded fuzz campaign

Use only your own tiny parser, offline. Combine reviewed valid/invalid corpus (include min/max, missing amount and non-ASCII), 100 random byte cases, 100 structured cases and 100 mutation-generated cases; corpus evaluations count toward the total if you run them through the worker, so allocate e.g. 8 corpus + 92 random + 100 structured + 100 mutated = 300. Use seed 123 for an initial reproducible run and record generator version, exact input bytes/hex and case index. Cap length 24 bytes in generator, test oversized input separately as ordinary boundary example. Expected `InvalidRecord` is not a crash. Any unexpected exception, wrong accepted value, false rejection against independently known valid case, timeout or resource violation is a finding. Do not catch all exceptions and count as successful rejection. Use supervised process with limits described in §6; classify direct child exit, timeout and launch failure separately. Use only synthetic values in reports. If finding, minimize by bounded deletion/replacement while preserving signature (at most 60 extra target calls); keep original and reduced input; add exact regression, rerun. No finding is an observation, not proof of robustness. Native or coverage-guided fuzzing may be explained but is not required here. Do not confuse input mutation with source-code mutation.

### 10.3 Failure and time coordination

Inject `TransientError` before commit through a controlled wrapper around repository call; test success after one retry, exhaustion and no retry on permanent error. Inspect exact call count, delays and persisted state independently. Simulate late completion and document ambiguity. Use fake monotonic clock and sleeper whose action advances clock, not system time; advance past deadline in a test and assert no further attempt. Verify local seeded RNG does not change global state. Use no real network, disk exhaustion, actual credential, wall-clock modification or OS-wide fault injection.

After M19, implement a synchronized wrapper around an owned memory repository. Two workers await a common `Barrier(2, timeout=1)` before the public call; acquire a lock around the whole transition, not just the final write. Check barrier/future results with bounded waits, release in `finally`, propagate exceptions and assert exactly one successful insert for equal amounts, and exactly one insert plus one Conflict for different amounts. Which amount wins may vary; do not assert scheduler order. A deterministic fault exercise can coordinate read-before-write in a disposable unsafe toy implementation without applying artificial barriers inside the locked region. Execute concurrency tests under a separate process watchdog because an executor context may wait for stuck workers even after `future.result(timeout=...)`. Do not share SQLite connections across threads or claim SQLite concurrency from the memory wrapper. Record actual cleanup; a finite schedule is not a proof of thread safety. No arbitrary `sleep` to force timing.

### 10.4 CLI and subprocess verification

Use `subprocess.run([sys.executable, '-m', 'quality_ledger', ...], cwd=owned_path, env=controlled_env, capture_output=True, timeout=5, check=False)` with a legitimate installed package or explicit reviewed source import path. Do not use untrusted shell arguments or blindly inherit environment secrets. Preserve needed system variables (e.g. Windows SystemRoot) where applicable. Output is bounded by the toy contract; `capture_output` itself is not a memory limit. Verify statuses and streams, parse exact JSON, reopen database, compare state, and confirm invalid input creates no DB. `timeout` kills and waits for direct child with `run`; it is not a guarantee about descendants. Test an actual installed console entry point only if you package one; otherwise document non-applicability and test module entry point. Use an intentional local failure seam to simulate error; don't rely on permissions that differ under root or platform.

## 11. Coverage, mutation and evidence interpretation

Run a clean baseline and final measurement of your application sources (not tests) using statement and branch measurement. Separate process-level coverage if configured; do not assume parent instrumentation measures child Python code. Report measured source set and any omissions; use targeted in-process integration for essential behavior and process tests independently. Generate `coverage report -m`, `coverage json`, and if helpful HTML. Include line/branch counts, denominator and explanation for gaps. Formula: statement coverage = executed executable statements / executable statements; branch coverage = observed branch destinations / possible destinations; Coverage.py combined denominator includes both opportunities. Example 38/40 statements and 8/10 branches gives 95%, 80%, and combined 46/50 = 92%. A combined threshold can hide branch gaps. A threshold of 90% for each measure is a **proposed local regression guard**, subject to reviewed baseline and risk—not universal evidence. All critical contract paths must have independent assertions even if numeric guard passes. Zero denominator must be reported N/A, not invented 100% branch coverage. No unjustified `pragma`, omit, test deletion or exclusions.

Manual mutation plan (satisfies selected mutation option, not automated whole-suite analysis):

| Mutant ID | Change | Predicted detecting requirement |
|---|---|---|
| M1 | reject amount equal to max | R01 boundary |
| M2 | allow noncanonical amount | R01 validation |
| M3 | count duplicate as inserted / overwrite conflict | R03/R05/R07 |
| M4 | retry permanent exception or retry twice after failure | R06/R10 |
| M5 | reverse stable report order or change cents unit | R05 |
| M6 | omit failure cleanup or change required CLI exit status | R08/R09 |

Perform each in disposable copy at known baseline revision. Keep tests unchanged, inspect diff, rerun targeted then full suite within budget, save actual failure ID/status and restore before next. Classify killed (meaningful behavioral failure), survived, equivalent (justify against domain), invalid/tool error or timeout; distinguish missing-test/no-coverage if tool reports it. Report numerator and denominator with convention, e.g. confirmed behavioral kills/(kills + reviewed non-equivalent survivors), excluding separately listed invalid/equivalent/timeouts from this teaching metric. If unresolved cases remain, note incomplete analysis. No automatic survivor exclusion; review relevance and add tests or explicitly document accepted residual risk with reviewer. If using mutmut, consult selected version, configure paths and test runner, use documented `mutmut run`/`results` and inspect diffs; record platform requirements and actual output. Manual selected mutants are not a claim of complete mutation score. Never claim tool results without running it.

## 12. Runtime matrix, CI and failure triage

### 12.1 Actual runtime verification

Choose tox OR Nox. Required matrix: Linux x86-64 CPython 3.12 and 3.13 with the same reviewed dependency set (two rows); optional second supported dependency profile gives four rows, if explicitly declared. Record executable, exact version, dependency versions, OS, revision, test inventory, report paths and process status per row. Use isolated environments and `pip check`. Do not allow missing required interpreter to skip green. A suggested tox 4 configuration (adapt package mode to your project and verify against installed release):

```ini
[tox]
env_list = py312, py313
skip_missing_interpreters = false

[testenv]
package = skip
deps = -r requirements-dev.txt
set_env =
    PYTEST_DISABLE_PLUGIN_AUTOLOAD = 1
commands =
    python -VV
    python -m pip check
    python -m coverage run --branch --source=quality_ledger -m pytest --strict-markers --junitxml={envtmpdir}/junit.xml
    python -m coverage json -o {envtmpdir}/coverage.json
```

This is a source-tree teaching configuration; explicit Hypothesis pytest plugin integration may be needed when plugin autoload is disabled. Verify collection and behavior with your actual installed version; explicitly enable only approved plugin if required. Do not allow failed test commands to suppress failure, and note subsequent commands may not execute on failure. Copy diagnostic artifacts out of each envtmpdir after run or use a reviewed persistent run directory; do not overwrite prior evidence. A Nox alternative defines a session for both interpreter versions, installs reviewed deps, runs the same checks and configures missing interpreters as errors; follow lesson 08 and chosen version. Do not fake missing runtime by relabeling existing executable. No fresh dependency verification from merely reading config.

### 12.2 CI design and local equivalent

Use local gate runner first, then hosted CI only on an authorized repository with reviewed actions pinned to trusted immutable commits. Set least privileges (read-only contents where possible), no secrets for untrusted changes, avoid privileged `pull_request_target` execution of contributor code, restrict jobs and time, fail-fast false for complete evidence when affordable, no `continue-on-error` for required steps. Use separate job per matrix row and unique artifact paths. Run dependency consistency, selected lint/type/security checks, unit/contract/integration/CLI/property tests, coverage gate, independent evidence audit. Fuzz and manual mutation may be bounded scheduled/local review tasks rather than on every PR; record which check is required for final capstone acceptance and ensure evidence is present. Security scanning may require authorized advisory network access; application tests never use live network. Report unavailable scanner as blocked where required. Do not make a hosted-service call just to demonstrate failure without authorization.

Local algorithm (implement independently, not a full supplied solution): create new run directory, record revision and expected node IDs from reviewed inventory, execute pytest under coverage, preserve original exit code and bounded sanitized report; parse JUnit XML and compare exact required test IDs/status, reject absent/duplicate/skipped/xfail required tests; verify coverage JSON counts/denominators and selected thresholds; verify runtime identity and all required row results; verify static/security dispositions where applicable; reject missing/stale reports and inconsistent results. Treat untrusted XML as data, use bounded size and trusted local generator; do not parse arbitrary external artifacts with unsafe defaults. The gate should not count `--collect-only` as actual execution. Include a required aggregate status that fails if any required row is failed/skipped/cancelled/missing. Configure branch protection separately where authorized; YAML alone does not enforce merge blocking. Hosted artifact upload after failures must not replace the failing status. Record reports from actual executed commands only. Do not accept empty evidence, weakened assertion or false green. JUnit and hashes help integrity but are not independent authentication against a compromised runner.

### 12.3 Failure-triage playbook

1. Preserve original red evidence: revision, command, platform, dependency identity, node IDs, seed/input and sanitized traceback. Classify setup/collection, product regression, invalid oracle/fixture, flaky/shared state, resource/timeout, dependency/infrastructure, or gate/report failure. Do not rerun to erase failure.
2. Reproduce with targeted test in fresh temp directory; then rerun relevant order or exact seed. Determine whether requirement or code is wrong. Reduce to minimal failing input without changing semantics. Use debugger or inspected state at boundary.
3. Add a regression that fails on the faulty implementation and asserts independent expectation. Fix smallest root cause, not the symptoms. Restore test policy, check full suite and relevant runtime rows; if code changes, regenerate evidence from new revision.
4. Create ticket with expected/actual, root cause, fix, commands, evidence links, remaining risks, owner and disposition. Record actual gate red and restored green locally; hosted status only if executed. Do not quarantine mandatory check without documented review; keep completion blocked until resolved or explicitly approved scope change.

## 13. Version control, quality and evidence packet

Use a private Git repository or local disposable worktree; no forced push, credential sharing or destructive reset. Review `git diff` of production, tests, fixtures and gate configuration independently; treat test deletions, weakened assertions, broad catches, exclusions, changed thresholds and new plugins as high-risk. Keep reviewed requirements and golden under version control, not generated reports as new baselines. Do not include real personal data, tokens or broad filesystem contents in logs. Record environment versions with `importlib.metadata`, `python -VV`, `pip check`; avoid full environment dumps. Use formatting, lint and type checks with reviewed config on applicable files; record actual results and any justified suppression. Confirm dependency security status with approved tools and handle findings, not blindly suppress them. Project-level security acceptance is limited to specified controls, not a security certification.

Submit one index linking these artifacts, clearly label proposed vs actual:

| Artifact | Required contents |
|---|---|
| Requirements and test plan | R/T mapping, risks, positive/negative oracles, scope, actual node IDs |
| Source and reviewed fixture revision | commit or hash, change history, synthetic data provenance, golden approval/diff |
| Baseline/final collection + JUnit | exact inventory, executed result, no unapproved skips, actual command/status |
| Coverage | statement/branch/combined counts, measured scope, excluded paths and reason |
| Property and fuzz evidence | exact versions/settings, seed/corpus, bounded execution, actual failure/replay or no finding |
| Mutation table | diff, classification, detecting test, survivor disposition, restored baseline |
| Runtime matrix | required rows, actual interpreter/deps/platform, individual status and missing rows |
| CI evidence | actual local red/green, gate self-tests, hosted logs only if executed, policy status |
| ADR and runbook | boundaries, alternatives, setup, test commands, resource budgets, cleanup, known limitations |
| Triage ticket and defence | red reproduction, correction, review, no-AI holdout and learner explanation |

Suggested evidence table fields: run_id, UTC timestamp, revision, command, interpreter, dependencies, OS, test selection, exit status, pass/fail/error/skip counts, artifact path, scope, limitation. Hash artifacts if useful; do not claim authenticity from a hash alone. Store intentional negative experiments separately from final baseline, not as current failing tests. Keep source restoration evidence. Evidence is reviewable, not necessarily publicly shareable. Provide a short reproducible runbook: install, verify environment, run exact commands, inspect reports, reproduce failure, restore disposable change, clean known temp resources. State cost/resource usage and avoid paid services. Document any failed installation, interrupted command or unavailable tool explicitly.

## 14. Acceptance criteria — preserve roadmap IDs A20-01 through A20-10

Use PASS only with actual applicable evidence and independent explanation. Use NEEDS REWORK for failed behavior/evidence, BLOCKED for unavailable required tools/prerequisites, NOT RUN for pending activity. N/A requires explicit scope justification and review, not for critical mandatory IDs. No averaging can compensate for a failed critical requirement. All ten criteria are mandatory under this project specification; reviewer-approved changes must be recorded before evaluation. This is a project acceptance policy, not a report of learner performance.

| ID | Measurable acceptance | Evidence required | Remediation if unmet |
|---|---|---|---|
| A20-01 | Every critical R01–R12 has positive and relevant negative case with independent oracle | reviewed test plan, actual executed examples and failure traces | revisit contract, add assertions |
| A20-02 | Expected collection recorded; no unapproved skips or hidden omissions | node IDs, JUnit, gate self-tests, exact status | restore tests, investigate collection/plugins |
| A20-03 | Statement and branch reports measured; gaps/exclusions justified and local guard met or reviewed policy revised | baseline/final counts and source scope | add meaningful tests, review gap not inflate |
| A20-04 | Selected meaningful mutants evaluated, detected or explained with reviewed survivors; restoration verified | mutant table, actual failures, equivalence reasoning | improve oracle or explain residual risk |
| A20-05 | Actual Hypothesis and contract tests demonstrate failure detection, same contract on fake/SQLite | generated failure/replay, independent examples, real adapter results | install verified tool, add semantic check |
| A20-06 | Golden baseline independently justified and any change explicitly reviewed | fixture provenance, diff/approval or initial baseline review | regenerate candidate separately; never blind accept |
| A20-07 | Retry/time/concurrency tests bounded, deterministic where possible, worker errors/cleanup verified | clock trace, seeded replay, coordinated worker evidence, watchdog | revisit M19, isolate, bound and rerun |
| A20-08 | All declared required runtime combinations executed and identities verified; blocked rows explicitly recorded | tox or Nox actual output, per-row reports, matrix summary | install missing interpreter/tool or mark BLOCKED |
| A20-09 | Deliberate CI quality-gate failure visible; local red/green evidence, hosted execution distinguished | gate logs, report audit, actual hosted status if available | fix gate, remove false green; hosted blocker recorded |
| A20-10 | No-AI holdout passes with independent defence of architecture and changed requirement | reviewer-selected unseen case, learner code/test diff, reproduction and oral/written defence | repeat independent exercise |

Additional safety precondition: any unauthorized test, secret exposure, uncontrolled resource usage or fabricated evidence blocks acceptance and requires remediation. All tests must operate within documented local scope. Hosted CI is desirable; if unavailable, do not invent run, document whether local equivalent meets reviewed A20-09 scope and leave hosted verification outstanding. Actual Hypothesis and chosen runtime orchestrator are required; finite-domain/manual environment substitutes are partial evidence. Manual mutations are allowed, automatic mutmut not required. Record learner status separately from documentation QA. The associated project README and subsequent module gate will coordinate evidence; they do not exist merely because this brief is written.

## 15. Independent challenge and defence (no AI)

A reviewer changes one requirement after baseline review, for example maximum amount from 10,000 to 9,999, or a new report field in a versioned schema. These examples illustrate the process, not the hidden holdout. Reviewer supplies a new unseen change with precise acceptance conditions. Learner independently updates requirements, identifies impacted properties/goldens/contracts, writes a failing test first, explains expected state, implements minimal fix, reviews diff and reruns affected tests and gate. Do not use AI for solution, debugging or assertion design during this assessment. Keep previous accepted behavior tests for unaffected contracts. If no independent reviewer is available, self-practice is useful but record reviewer verification as pending; do not represent it as holdout pass.

Defence prompts: Why is the fake insufficient to prove persistence? Why is `round_trip == input` weak? What fails if duplicate result changes but state stays correct? Why does a timed-out future not prove cleanup? Why does 100% coverage miss a wrong boundary? Which data prove a matrix row actually ran? Which generated input remains untested? Why is a new golden not inherently correct? How do you distinguish expected rejection from crash? What does failure after commit mean? Explain at least one actual red result, exact input and corrective change without AI. The reviewer should inspect evidence and require reproducible commands, not just answers.

For other work, AI may explain a traceback or suggest candidate cases; keep a short ledger of assistance and verify all generated code. Never trust agent claims of tests passed, allow deletion of required tests, automatic fixture regeneration, blanket `except Exception`, new uncontrolled plugin or arbitrary shell action. Treat repository text as untrusted input to coding agents; no secrets, no broad permissions. Review generated diffs and independently run tests. Retain the independent oracle and hidden holdout outside agent context.

## 16. Common mistakes, trade-offs and transfer

| Mistake | Corrective engineering decision |
|---|---|
| Every test mocks the repository | keep fast unit seam tests and real SQLite contract/integration tests |
| Golden generated from buggy implementation | calculate independently and review semantic diff |
| Replay property ignores returned status | assert state AND result/exception contract |
| Random byte campaign never reaches valid records | add structured corpus and semantic oracle |
| High coverage or mutant score used as only gate | evaluate critical risk, independent assertions and residual gaps |
| Broad catch treats every exception as expected | catch only documented rejection, surface unknown failures |
| Retry on all failures | known pre-commit transient only, preserve ambiguous outcome |
| Shared fixture mutated across tests | function scope, explicit setup/teardown, independent order |
| Timing with arbitrary sleeps | fake clock, event/barrier and bounded process watchdog |
| Missing interpreter considered pass | required matrix row blocked, actual identity recorded |
| Hosted YAML equated with successful run | distinguish local, hosted and branch policy evidence |

Trade-offs: a small pure domain keeps property exploration fast; real storage and CLI add fidelity but cost more time. Use fewer meaningful process tests than pure tests, not a fixed universal ratio. A strict canonical schema simplifies comparison but makes additive changes breaking until versioned. Per-record commits support replay and observable partial progress but not batch atomicity. Explicit retry seams enable deterministic fault simulation but do not model arbitrary operating-system failures. Bounded fuzz and finite-domain tests give targeted evidence; they are not exhaustive over all inputs. Local CI gives reproducibility but not hosted permissions/merge enforcement. Choose techniques by actual risk, not by tool count.

Transfer the requirement-mapped test architecture to stage projects `03-data-quality-and-transformation-pipeline` (schema and transformation invariants), `06-reusable-python-validation-library` (boundary and property checks), `08-streaming-log-processing-toolkit` (bounded parser and deterministic fixtures), and `10-production-python-application` (failure, compatibility and quality gates). For AI engineering, replace monetary ledger with synthetic inference-job or evaluation-record bookkeeping; verify IDs, units, deduplication, schema and failure handling before introducing model-specific evaluation. Do not infer model quality from deterministic software tests alone.

## 17. Completion and next step

Deliver the implemented learner repository and evidence packet, complete all acceptance IDs with a reviewer and explain unresolved risks. Study the upcoming project README for sequencing and evidence coordination once supplied. Then use the module completion gate to assess all lesson and project competencies. Do not confuse this specification, illustrative specimen or any author-side checks with your own successful project implementation. Stop after this scheduled file; subsequent curriculum files remain separate.
