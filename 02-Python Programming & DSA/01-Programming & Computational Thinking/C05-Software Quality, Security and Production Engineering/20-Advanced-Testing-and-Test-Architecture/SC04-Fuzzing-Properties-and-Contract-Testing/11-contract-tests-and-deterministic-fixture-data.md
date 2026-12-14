# 11 — Contract Tests and Deterministic Fixture Data

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C05-Software Quality, Security and Production Engineering/`  
**Module:** `20-Advanced-Testing-and-Test-Architecture/`  
**Subcategory:** `SC04-Fuzzing-Properties-and-Contract-Testing/`  
**Lesson:** 20.11 | **Category position:** 62/69 | **Module position:** 10/17  
**Level:** Intermediate software quality engineering, from foundational contracts to reusable behavioral and data compatibility tests.  
**Teaching baseline:** CPython 3.13, pytest 9.0.2, Python's `sqlite3` module (SQLite 3.24 or newer for the UPSERT syntax used). These are teaching choices, not claims about the latest versions.  
**Suggested study effort:** 5–8 hours, plus independent practice and remediation.

## 1. Purpose, prerequisites and learning outcomes

Imagine that an application stores payment-like records through a repository interface. Its fast in-memory fake is used in most unit tests. The real local database rejects duplicate IDs; the fake silently overwrites them. Every method has the correct name and parameters. A test of the fake passes, but the application learns the wrong behavior. When an integration test finally reaches the database, the application fails. The problem is not simply that a method was missing. Two implementations disagree on a behavioral obligation.

Contract testing makes these obligations explicit and executable. This lesson establishes a shared suite that can run against different implementations, then applies the same reasoning to a versioned JSON exchange boundary. It builds on test doubles, independent oracles, deterministic output and generated properties rather than repeating their foundations. The purpose is to increase confidence in substitution and compatibility for a declared use case, not to prove that two systems behave identically in all respects.

### 1.1 Readiness and curriculum boundaries

| Prerequisite | Readiness task | Remediation |
|---|---|---|
| M11 interfaces and M16 API design | Write the input, output, errors and observable effects of `insert` and `get` | Review public interfaces and protocol design |
| M09.04/.07/.08/.09 | Explain a fake versus a mock, narrow exception checking and function-scoped isolation | Repeat test-double and boundary exercises |
| M07 JSON, M08 packaging | Read a UTF-8 JSON object, create an isolated venv and run pytest | Revisit data formats and environment setup |
| M17.09/.10 | Use parameterized SQL and explain bounded input and trust boundaries | Review the database-safety lesson; use the short bridge below |
| M18.04/.05/.09 | Explain duplicate handling, transaction boundaries and retry safety | Review reliability and recovery concepts |
| M20.03/.04/.05 | Explain fixture scope, reviewed expected data and state isolation | Repeat the earlier fixture labs |
| M20.09/.10 | Distinguish expected rejection from failure; give a requirement-derived property | Repeat the independent oracle exercises |

M20.08 and M20.12 own comprehensive runtime matrices and CI reporting. Distributed service contract platforms, schema registries, advanced consumer-driven contract brokers, deployment coordination, HTTP network behavior and distributed consistency belong to later backend and distributed systems disciplines. This lesson does not require those tools. Learners who have not studied SQL can follow the minimal `CREATE TABLE`, `INSERT`, `SELECT`, transaction and placeholder explanation in §5 before continuing. This lab does not require previous Hypothesis installation: the contract assertions are ordinary pytest tests.

### 1.2 Learning outcomes

By the end, you should be able to:

- Specify interface, behavior, data, exception and state contracts with independently justified examples.
- Distinguish signature or protocol compatibility from substitutability and observable semantics.
- Apply one shared pytest suite to a fake and a genuine local SQLite implementation using parametrized fixtures.
- Design deterministic, representative, versioned synthetic fixtures with boundary and failure cases.
- Test both sides of a local serialized exchange independently, identify compatibility regressions and explain their direction.
- Detect a broken fake, reproduce and investigate the failure, preserve the original regression test and rerun both implementations.
- Separate conformance evidence from durability, security, performance and distributed correctness claims.
- Defend the test architecture and evidence without AI, including what remains untested.

**Learning sequence:** theory (§§2–4), repository lab (§§5–7), wire compatibility lab (§§8–9), diagnosis and operational trade-offs (§§10–12), independent exercises (§13), project evidence and AI verification (§§14–15), mastery (§16), review (§17). Work in one disposable local workspace. Record expected outcomes before writing code and compare them with observed outcomes afterward.

## 2. First principles — software contracts

### 2.1 What exactly is a contract?

A contract is an agreement about observable obligations at a boundary. The caller must satisfy specified preconditions; the implementation must provide the agreed results, errors and state changes. A contract can be documented in prose, a signature, a schema, examples and executable assertions. None of these alone necessarily expresses the whole agreement.

| Term | Meaning | Repository example |
|---|---|---|
| Interface | Operations and their callable shape | `insert(record) -> None`, `get(record_id) -> Record` |
| Precondition | Requirement on a call or starting state | ID must match `R-` and four ASCII digits |
| Postcondition | Observable result after an operation | A successful insert is readable by ID |
| Invariant | Condition at specified observation boundaries | A committed ID identifies at most one unchanged record |
| Exception contract | Expected rejection type and effect | Duplicate raises `DuplicateRecord`; original remains |
| Data contract | Representation and meaning of exchanged fields | Amount is integer cents, not decimal dollars |
| Protocol | Expected interaction/operation shape; may refer to static typing or wire behavior | Repository `Protocol`; versioned JSON exchange |
| Consumer | Code relying on an interface or representation | Report generator reading a record |
| Provider | Code implementing or producing that boundary | Repository adapter or JSON producer |
| Test oracle | Rule deciding whether observation is correct | Independently specified amount, ID and timestamp |
| Compatibility | A change preserves specified consumer expectations | A tolerant consumer accepts an optional metadata key |

A precondition is not permission to do anything on invalid input if the contract explicitly defines rejection. Our lab defines both the valid domain and several invalid-domain responses. The implementation is obliged to reject these invalid cases without writing state. If a precondition is instead explicitly the caller's responsibility, behavior outside it may be unspecified; do not invent a guarantee in tests.

A contract is not every implementation detail. The fake may use a dictionary while the SQLite adapter uses SQL. An assertion about `_rows` or a specific SQL statement would be unsuitable as a shared business-contract test unless the private detail itself was an explicit requirement. Implementation-specific tests can separately inspect database schema, migration or query behavior where justified. The public contract must remain usable without privileged access to either adapter.

### 2.2 Preconditions, postconditions and state reasoning

Let the abstract state be a finite mapping `S` from record ID to immutable records. We specify operations at completed-call boundaries in one sequential, open repository instance:

```text
insert(r), valid r and r.id absent from S:
    result = None
    S_after = S_before plus (r.id -> r)

insert(r), valid r and r.id present in S:
    raises DuplicateRecord
    S_after = S_before

insert(r), invalid r:
    raises InvalidRecord (even if the supplied ID already exists)
    S_after = S_before

get(i), valid i present in S:
    returns exactly the stored record value
    S_after = S_before

get(i), valid i absent from S:
    raises MissingRecord
    S_after = S_before

get(i), invalid i:
    raises InvalidRecord
    S_after = S_before
```

The cardinality invariant for a successful insertion of a previously absent key is `|S_after| = |S_before| + 1`. Duplicate and invalid insertion preserve cardinality, but checking cardinality alone is too weak: an overwrite can keep the same number of records while corrupting an existing amount. A stronger requirement compares the prior value of each affected observable key and verifies that an unrelated valid insertion is still possible. The example suite checks selected known keys, not the entire private database state. That is an important evidence limit.

Trace: start empty; insert `R-0042` with 1250 cents; insert the same ID with 777 cents; the second call must reject; `get` must still return 1250 cents. If a fake overwrites and returns normally, the caller experiences two broken promises: wrong exception behavior and changed state. Both must be tested. Calling insert twice is not automatically idempotent in the sense of identical successful responses. The state may stay unchanged on a duplicate, yet the response changes from success to a defined exception. The retry policy must know that distinction; never silently change it in a fake.

### 2.3 Interface shape versus behavioral substitutability

A static protocol allows a checker to compare the expected structural interface (method names and types) with implementations without requiring common inheritance. A Python type annotation does not enforce runtime values. `@runtime_checkable` permits an `isinstance` check against a protocol, but that check is shallow: the required attributes must be present, and their argument and result types or behavior are not verified. In particular, it cannot determine whether a duplicate is rejected, whether a quantity is expressed in cents, or whether a timestamp is correct. A method that returns `None` instead of a record may still satisfy the runtime shape test.

Behavioral substitutability means that a consumer using the agreed domain and operations can rely on the same promised observable outcomes. An implementation that demands a stricter input precondition, returns a weaker result, changes expected error taxonomy, or violates an invariant can break that consumer even if its annotations look identical. Equivalence is always relative to a contract and its scope. The memory adapter is an appropriate substitute for a sequential repository user within one open instance, not for a user who needs durable storage after restart or concurrency guarantees.

Example: a consumer expecting all amounts 0–100000 cannot safely use an implementation rejecting 100000. A consumer catching `MissingRecord` cannot reliably use one returning `None`. If an implementation adds a public optional argument, shape might remain usable by existing callers, but the side effects and defaults still require review. Contract tests turn such observations into executable checks; they are evidence, not a mathematical proof of all substitutability.

### 2.4 Contract testing and the wider test system

| Technique | Primary question | Role here |
|---|---|---|
| Unit test | Does one component meet a small requirement? | Validate a record or decode an invalid payload |
| Narrow integration test | Does code work with a real local dependency? | SQLite adapter, file persistence after reopen |
| Contract test | Do implementations or boundary parties meet shared obligations? | Same suite against fake and real adapter |
| Mock interaction test | Did an expected dependency interaction occur? | Useful for consumer orchestration; not sufficient for provider semantics |
| Golden-file test | Did reviewed expected output change? | Exact wire formatting only if required; otherwise compare parsed data |
| Property test | Can generated inputs falsify a general rule? | Extend duplicate or state invariants across bounded inputs later |
| End-to-end test | Does the integrated workflow achieve user-visible behavior? | Separate application scenario, not covered by this lab |

These labels describe purposes or scopes; they are not mutually exclusive. A SQLite contract test is also a local integration test. A fake contract test can be a unit test. A consumer using a mock with a configured return value can prove it handles that value, but cannot prove the real provider returns it. Use the same boundary examples against actual implementations where practical. Do not replace all tests with one test style.

## 3. Contract architecture and independently justified test design

### 3.1 Boundary diagram

```text
                 reviewed requirements and example data
                           /             \
                    shared suite      independent wire oracle
                         |                   |
               parametrized fixture      provider tests
                    /        \               |
              MemoryRepo    SqliteRepo --> provide() --> UTF-8 JSON
                 |             |                           |
              dictionary   temporary DB          consume() <--- independent V1 fixture
                 |             |                           |
                 +------ same observable promises ---------+
```

The suite is the test harness, not the consumer itself. The provider builds output from the repository; the consumer reads bytes. The test must avoid generating all expected output from the provider's own output or calling the implementation's validator as the oracle. In the shared repository suite, important test inputs and expected values are specified independently. Shared validation is reasonable production-code reuse, but any defect in that validator could affect both implementations. Comparing memory output to SQLite output would then agree on the same error. Explicit boundary assertions counter this correlated-failure risk.

### 3.2 Requirements register — establish before implementation

| ID | Contract | Independent check |
|---|---|---|
| R01 | Accept only exact `Record` values with `record_id` matching `R-[0-9]{4}` | Valid lower/upper ID examples, malformed ID and wrong object rejection |
| R02 | Amount is exact built-in integer cents in inclusive range 0–100000 | 0, 1250, 100000, -1, 100001, bool, float, string, None |
| R03 | Timestamp is a real calendar date/time, UTC `YYYY-MM-DDTHH:MM:SSZ`, no fractions/offset alternatives | Leap day, invalid leap day, 24:00, offset and missing-zone cases |
| R04 | Insert returns `None`, read returns exact `Record` with values preserved | Three independently specified fixtures and distinct-key reads |
| R05 | Duplicate raises exact `DuplicateRecord`, message `record already exists`, preserves old record | Same and changed contents, verify original and subsequent valid insert |
| R06 | Missing valid ID raises exact `MissingRecord`, message `record not found` | Read absent key and then insert successfully |
| R07 | Invalid inputs raise `InvalidRecord`, no insertion; validation precedes duplicate detection | Bad amounts, dates, IDs/objects, invalid duplicate |
| R08 | Repository instance starts empty for each test in this harness | Fresh fixture and absent-key tests |
| A01 | SQLite implementation persists successful insert across close/reopen of same file | SQLite-specific integration check, not imposed on memory fake |
| W01 | Provider emits UTF-8 bytes containing exact version-1 fields, integer version and amount; size <=1024 | Parse independently and compare explicit expected values/types |
| W02 | Consumer decodes required fields, checks types and semantics; accepts valid V1 with unknown extra fields | Independent literal bytes, additive-field example, reordering/whitespace |
| W03 | Consumer rejects missing fields, renamed required field, version not exact int 1, invalid amounts/timestamps | Explicit incompatible examples |
| W04 | Reject non-bytes, malformed UTF-8/JSON, non-object, duplicate keys, nonstandard constants, >1024 bytes | Direct input cases, 1024 vs 1025 boundary |
| W05 | A valid but wrong semantic value is detectable only with expected business facts | Compare a plausible but wrong value against independent fixture |
| W06 | Missing provider lookup propagates `MissingRecord`; compatible round trip preserves record | Missing key and round-trip tests, not sole oracle |

The public record shape is deliberately closed: no subclasses, coercion, floats or alternate timestamp spelling. These decisions are local policies, not universal Python or JSON rules. The data consumer is deliberately tolerant of extra JSON keys, while the current provider contract is strict about which keys it emits. There is no conflict: a receiver can accept more than a particular sender is currently required to produce. Whether to broaden the provider guarantee requires a separate contract review.

### 3.3 Choosing a fake and the real dependency

A fake provides a simplified, working implementation of the boundary. `MemoryRepo` has state and realistic domain rules; it is not a single preprogrammed stub response. A mock can check calls such as `insert` once with the correct record; autospeccing can help catch interface misuse, but no automatic mock configuration proves business semantics. Real SQLite is a genuine embedded database engine with its own transactions, uniqueness constraints and file behavior; it is not a production database substitute for PostgreSQL or a remote service. It is the real dependency for this particular adapter and lab.

Design the factory or fixture so tests obtain a fresh repository without knowing its internals. A single list of required adapters gives a stable inventory. Avoid dynamic adapter discovery that silently finds only one implementation. Review collection output and verify expected item counts. If one adapter fails to initialize, the suite should report setup errors, not omit it or mark the entire suite successful. If a required adapter is unsupported in a runtime, report a compatibility blocker rather than changing the list to obtain green results.

### 3.4 Strong and weak oracles

Weak check: `assert repo.get(id) is not None`. It misses an incorrect amount. Stronger: compare exact record values against written requirements and check exact scalar types. Python `True == 1` and `1250.0 == 1250`; dictionary/dataclass equality alone can miss type drift. For a money-like integer field, explicitly check `type(value) is int`. For domains accepting subclasses, use a different deliberate policy. Do not use `assert validate_record(actual)` as an independent oracle; validation is application code and returns `None` on success in this lab. It also cannot determine the correct amount for a particular ID.

A failure test should verify both the exception and subsequent state. `pytest.raises` accepts subclasses, so if the exact type is part of the contract, assert `type(exc.value) is ExpectedError`. Match a message only when stable wording is deliberately part of the public guarantee. Here two domain messages are fixed; invalid-input diagnostic detail is not generally promised. In production, machine-readable error codes are often more stable than prose. Unexpected database errors must propagate rather than masquerade as duplicate/missing domain results.

## 4. Deterministic fixture data and compatibility fundamentals

### 4.1 Fixture function versus fixture dataset

A pytest fixture is a dependency provider with setup, scope and optional teardown. A fixture dataset is a set of input or expected-output values used by tests. Both contribute to reproducibility, but neither implies the other. A deterministic dataset paired with a shared session-scoped mutable repository can still yield order-dependent failures. A function-scoped fixture using current time can still produce varying inputs.

Choose synthetic IDs, fixed UTC timestamps, explicit integer units and intentionally selected boundary values. Avoid production exports, credentials, customer names, identifiers or private prompts. Do not assume hashing sensitive records makes them anonymous. Even a local artifact can leak if committed or uploaded. Here all data is invented; no external endpoint, secrets, random values or live clock are required.

| Case | ID | Cents | Timestamp | Why selected |
|---|---|---:|---|---|
| Minimum | R-0000 | 0 | 2024-02-29T00:00:00Z | Valid leap day, inclusive low amount and ID |
| Ordinary | R-0042 | 1250 | 2025-01-01T12:30:00Z | Nonzero units, leading ID zeroes |
| Maximum | R-9999 | 100000 | 2025-12-31T23:59:59Z | Inclusive high amount and ID, end-of-day |
| Negative | R-0001 | -1 | fixed valid UTC time | Invalid lower boundary |
| Above limit | R-0001 | 100001 | fixed valid UTC time | Invalid upper boundary |
| Duplicate | R-0042 | 777 | fixed valid UTC time | Same key with different value must not overwrite |

Three happy-path records are not representative of every possible workload. They are purposeful examples for this contract. Add separate invalid cases, missing keys and state transitions; avoid making an enormous fixture simply because more rows look realistic. A test should fail with a small interpretable difference. Select cases based on risk, not data volume.

### 4.2 Versioning fixtures and managing change

The dataset is stored in `tests/data/records-v1.json` with a `fixture_version` envelope. This is the test-data format version, not necessarily the application wire version or package version. Keep them distinct. Version control the data and its requirement mapping; review the actual diff, provenance, expected results and downstream consumer effects. A corrected typo in synthetic data can be a reviewed edit to V1; a breaking change to fixture structure may warrant V2 alongside V1. Never regenerate all expected outputs from the new implementation automatically. Retain old fixtures for supported versions; retire them only when policy changes and affected consumers agree.

When a test loads a dataset, assert its expected schema and case count; cap reading. If the data is unexpectedly empty, the suite must not pass a zero-iteration loop as evidence. This lab loads a trusted, locally authored file, bounds it at 8192 bytes, requires three distinct cases and independently asserts their values in parametrized tests. It is not a generalized hostile-file validator. Malformed local fixture files should fail setup, not be silently substituted. Review data changes and associated assertions separately. A checksum identifies bytes, not correctness or authorization; a reviewed version-control reference and provenance are also needed.

For nondeterministic fields, inject clocks or IDs at construction (M20.07); use deterministic fixtures instead of mocking the entire consumer; normalize only fields whose variability is genuinely outside the contract (M20.04). Do not remove timestamps if chronology or timezone is required. If the contract says only that an ID is unique, test uniqueness and syntax rather than forcing a literal value on production code; deterministic IDs in a fixture are a testing tool, not a production identity algorithm. If order is meaningful, retain it; if JSON object key order is irrelevant, parse and compare the object semantics. List order and duplicate object keys are different concerns.

### 4.3 Protocol and data compatibility directions

For a provider `P_old` and consumer `C_old` sharing V1, consider a new provider `P_new` and new consumer `C_new`. Ask explicitly which pair must work. New provider -> old consumer is often called backward compatibility of the provider; old provider -> new consumer is backward compatibility of the consumer. Terminology varies by ecosystem, so name the pair rather than relying on a label alone. Forward compatibility commonly refers to an older component tolerating future representations; it is not a guarantee that every future breaking change is safe.

| Proposed change | V1 consumer receiving new output | Reason |
|---|---|---|
| Reorder JSON keys or change whitespace | Accepts | Order/formatting not a semantic requirement |
| Add `source` metadata with valid existing fields | Accepts within 1024-byte bound | Explicit unknown-key tolerance |
| Rename `amount_cents` to `amount_minor` | Rejects | Required field absent |
| Replace integer 1250 with string `"1250"` | Rejects | Exact integer contract |
| Change cents to whole dollars while keeping key/type | Might accept, misinterpret | Shape unchanged; semantic break |
| Change version 1 to 2 | Rejects | No V2 negotiation or decoder promised |
| Add required new input to a method | May break older callers | Strengthens required input domain |
| Change absent-record error to `None` | Breaks existing exception-handling consumer | Observable behavior changes |

An additive field is not inherently safe: strict decoders may reject it, size limits may be exceeded, old consumers may infer meaning from the presence of fields. In this lab the provider's current exact-key contract still rejects an extra emitted field until its owners deliberately broaden that guarantee; the consumer already tolerates it. Compatibility is a policy decision tested in each direction and for each supported version. A data schema can describe allowed types/ranges, but cannot by itself tell whether `1250` is the true amount for record R-0042. An independent example is essential.

## 5. Guided laboratory A — implement the repository boundary

**Objective:** implement two adapters with the same sequential contract and inspect their differing internal mechanics. **Difficulty:** intermediate. **Timebox:** 60–90 minutes. **Prerequisites:** functions/classes, pytest, basic SQL and exceptions. **Inputs/outputs:** see R01–R08 and A01 in §3; no network or real data. **Resources:** at most three seed records per normal shared trace, plus small negative cases; local temporary storage; SQLite lock-wait setting 1 second (not a total operation deadline); no concurrent DB writers. **Deliverables:** working source, requirement table, baseline test evidence and independent explanation of duplicate handling.

### 5.1 Setup and safe workspace

Create a private disposable directory outside the curriculum tree. The following files are lab artifacts, not new scheduled curriculum files.

```text
contract-lab/
├── repository.py
├── wire.py
└── tests/
    ├── conftest.py
    ├── test_contract.py
    ├── test_wire.py
    └── data/
        └── records-v1.json
```

From the lab root in a terminal, create a virtual environment. Use a trusted approved package index and review dependency provenance as in M17.12/M18.07. Do not install packages from unknown repositories to fix a missing dependency. Commands for POSIX shells:

```bash
python3.13 -m venv .venv
source .venv/bin/activate
python -m pip install pytest==9.0.2
python -m pip check
python -VV
python -c "import sqlite3; print(sqlite3.sqlite_version)"
python -m pytest --version
python -m pip freeze
export PYTEST_DISABLE_PLUGIN_AUTOLOAD=1
unset PYTEST_ADDOPTS PYTHONOPTIMIZE
```

PowerShell alternative: `py -3.13 -m venv .venv`, then use `.venv/Scripts/python.exe -m pip install pytest==9.0.2` and the same interpreter for all Python commands; set `$env:PYTEST_DISABLE_PLUGIN_AUTOLOAD = '1'`, and use `Remove-Item Env:PYTEST_ADDOPTS, Env:PYTHONOPTIMIZE -ErrorAction SilentlyContinue` in the dedicated shell if inherited values exist. If activation is blocked by local policy, use the explicit venv interpreter; do not weaken enterprise policy. No platform outside your verified runtime should be marked passing automatically. The listed pin is not a fully locked dependency graph; freeze captures observed packages, and the next matrix lesson covers repeatable combinations. Verify SQLite >=3.24 and Python >=3.12 for the APIs used, but target 3.13 for the assessed lab. If sqlite3 or pytest is missing, record an infrastructure blocker. Do not skip the required adapter.

Run in the disposable lab directory only. Avoid `python -O`, which can remove ordinary assertions. Disable automatic entry-point plugin loading for this lab; that does not disable pytest's built-ins or explicit project configuration, nor is it a sandbox. Use a clean working directory, verify interpreter and import origin (`python -c "import repository; print(repository.__file__)"` after creating the file). Timebox a suite run to 30 seconds using a trusted local job supervisor where available (on GNU systems `timeout 30s python -m pytest -q`); this is an outer watchdog, not a precise per-case deadline or guaranteed process-tree isolation. The code uses no spawned workers. If timeout occurs, investigate; do not auto-retry until green. Do not run against an existing database or use production credentials.

### 5.2 Minimal database and Python bridge

A relational table stores rows; a primary key identifies a unique row. `CREATE TABLE IF NOT EXISTS` creates the table if absent. `INSERT` adds a row; a conflict on the selected key may be handled explicitly. `SELECT ... WHERE record_id = ?` reads matching rows. `?` placeholders separate SQL syntax from bound values. They are not string interpolation and do not authorize arbitrary identifiers. A transaction groups changes so successful operations commit and failures roll back. The connection owns a database resource and must be closed. A context manager on a SQLite connection manages commit or rollback, not closing. With `autocommit=False`, SQLite's Python driver maintains a transaction, opening a new one after commit/rollback. This lesson chooses explicit behavior instead of relying on an evolving default.

`@dataclass(frozen=True)` makes normal field assignment fail and creates value equality; it is not a security mechanism or deep immutability for arbitrary nested objects. With validated exact primitive fields, sharing the stored object in the fake is acceptable. A `Protocol` describes structural expectations, `...` is a placeholder in its method bodies, and `@runtime_checkable` allows a limited shape check. `raise X from exc` records the causal exception; `from None` hides internal dictionary lookup context in ordinary traceback display. Catch only the error intentionally translated. In a constructor, cleanup on failure followed by re-raising prevents a connection leak; the broad `BaseException` catch here exists solely to clean up, never to report success or swallow a failure.

### `repository.py`

Create this complete file in the temporary lab workspace.

```python
from dataclasses import dataclass
from datetime import datetime
from pathlib import Path
import re
import sqlite3
from typing import Protocol, runtime_checkable


class InvalidRecord(ValueError):
    pass


class DuplicateRecord(ValueError):
    pass


class MissingRecord(LookupError):
    pass


@dataclass(frozen=True)
class Record:
    record_id: str
    amount_cents: int
    created_at: str


def validate_id(record_id: str) -> None:
    if type(record_id) is not str or len(record_id) != 6:
        raise InvalidRecord("invalid record id")
    if re.fullmatch(r"R-[0-9]{4}", record_id) is None:
        raise InvalidRecord("invalid record id")


def validate_record(record: Record) -> None:
    if type(record) is not Record:
        raise InvalidRecord("expected Record")
    validate_id(record.record_id)
    if type(record.amount_cents) is not int or not 0 <= record.amount_cents <= 100_000:
        raise InvalidRecord("invalid amount")
    stamp = record.created_at
    if type(stamp) is not str or len(stamp) != 20 or re.fullmatch(
        r"[0-9]{4}-[0-9]{2}-[0-9]{2}T[0-9]{2}:[0-9]{2}:[0-9]{2}Z", stamp
    ) is None:
        raise InvalidRecord("invalid UTC timestamp")
    try:
        datetime.fromisoformat(stamp)
    except ValueError as exc:
        raise InvalidRecord("invalid UTC timestamp") from exc


@runtime_checkable
class Repository(Protocol):
    def insert(self, record: Record) -> None: ...
    def get(self, record_id: str) -> Record: ...
    def close(self) -> None: ...


class MemoryRepo:
    def __init__(self) -> None:
        self._rows: dict[str, Record] = {}

    def insert(self, record: Record) -> None:
        validate_record(record)
        if record.record_id in self._rows:
            raise DuplicateRecord("record already exists")
        self._rows[record.record_id] = record

    def get(self, record_id: str) -> Record:
        validate_id(record_id)
        try:
            return self._rows[record_id]
        except KeyError:
            raise MissingRecord("record not found") from None

    def close(self) -> None:
        self._rows.clear()


class SqliteRepo:
    def __init__(self, path: Path) -> None:
        self._db = sqlite3.connect(path, timeout=1.0, autocommit=False)
        try:
            with self._db:
                self._db.execute("""
                    CREATE TABLE IF NOT EXISTS records (
                        record_id TEXT PRIMARY KEY NOT NULL,
                        amount_cents INTEGER NOT NULL,
                        created_at TEXT NOT NULL
                    )
                """)
        except BaseException:
            self._db.close()
            raise

    def insert(self, record: Record) -> None:
        validate_record(record)
        with self._db:
            cursor = self._db.execute(
                "INSERT INTO records VALUES (?, ?, ?) "
                "ON CONFLICT(record_id) DO NOTHING",
                (record.record_id, record.amount_cents, record.created_at),
            )
            if cursor.rowcount == 0:
                raise DuplicateRecord("record already exists")

    def get(self, record_id: str) -> Record:
        validate_id(record_id)
        with self._db:
            row = self._db.execute(
                "SELECT record_id, amount_cents, created_at FROM records WHERE record_id = ?",
                (record_id,),
            ).fetchone()
        if row is None:
            raise MissingRecord("record not found")
        return Record(*row)

    def close(self) -> None:
        self._db.close()
```

### 5.3 Walk through the implementation

1. `validate_id` first rejects wrong types or length, then uses an ASCII digit pattern. `[0-9]` is intentionally narrower than Unicode `\d`. This blocks accidental alternate digit representations without asserting comprehensive identity security.
2. `validate_record` rejects non-`Record` objects and amount coercion. `type(True) is bool`, so the integer rule rejects it even though `isinstance(True, int)` is true. The timestamp regex establishes representation; `datetime.fromisoformat` checks actual calendar/time validity for that representation. A regex alone would accept February 29 in a non-leap year. Python 3.13 understands the `Z` suffix. This policy excludes leap seconds and timezone offsets even if they represent the same instant; representation is part of this lab contract.
3. Memory insertion validates before looking up the key. It rejects duplicates rather than replacing the stored value. `get` translates only `KeyError` from dictionary lookup; `close` clears state. The contract does not specify calls after close or repeat close.
4. The SQLite adapter opens a dedicated file, creates the schema inside a transaction, and closes on initialization failure. Its conflict clause handles only the stated `record_id` uniqueness conflict; a row count of zero after this specific insert means nothing was inserted due to that conflict in the lab schema. Raising `DuplicateRecord` inside `with` rolls back the transaction. Do not translate every `IntegrityError` into duplicate; another constraint could fail for a different reason. The lab schema is created from scratch and has no triggers; a changed schema requires a new review.
5. The database read constructs a new `Record` from stored values. It commits the read transaction through the context manager; missing row becomes `MissingRecord`. The memory fake returns the same immutable value object. Identity (`is`) is not part of the contract; equality and exact field types are. The database schema is not a full validation boundary for external writers; validated Python inputs and the unique-key constraint are the only intended write path. Never claim direct SQL writes are safe or validated by this adapter.
6. Both adapters implement explicit cleanup. Tests use fresh state each time. SQLite persistence is checked separately across reopen, not demanded from the fake. A file commit/reopen test is not proof of durability under power loss, filesystem errors or arbitrary crashes.

Predict the result of a valid `Record("R-0042", 1250, "2025-01-01T12:30:00Z")` inserted twice. First returns `None`, second raises `DuplicateRecord`; the old value remains. If the second amount is -1, `InvalidRecord` is raised first. Now inspect the implementation and verify the sequence with the next labs. Make a table of state before/after each step before executing tests.

## 6. Guided laboratory B — create reviewed deterministic fixtures

**Objective:** construct small stable input and expected-output datasets that can be used across both adapters. **Difficulty:** beginner/intermediate. **Timebox:** 30–45 minutes. **Prerequisites:** JSON, pathlib, pytest fixture scopes. **Input:** three synthetic V1 records; **output:** immutable tuple of three `Record` objects; **failure:** setup rejects wrong fixture version, missing/extra record keys, duplicate IDs or oversized fixture. **Constraints:** 8192-byte bounded read; no production snapshots, no current timestamp, no RNG; review file changes. **Deliverables:** fixture file, parametrized setup and a record of why each value was chosen.

### `tests/data/records-v1.json`

Create this complete file in the temporary lab workspace.

```json
{
  "fixture_version": 1,
  "cases": [
    {"id": "R-0000", "amount_cents": 0, "created_at": "2024-02-29T00:00:00Z"},
    {"id": "R-0042", "amount_cents": 1250, "created_at": "2025-01-01T12:30:00Z"},
    {"id": "R-9999", "amount_cents": 100000, "created_at": "2025-12-31T23:59:59Z"}
  ]
}
```

### `tests/conftest.py`

Create this complete file in the temporary lab workspace.

```python
from pathlib import Path
import json
import pytest
from repository import MemoryRepo, SqliteRepo, Record


@pytest.fixture(params=["memory", "sqlite"])
def repo(request, tmp_path):
    adapter = MemoryRepo() if request.param == "memory" else SqliteRepo(tmp_path / "records.db")
    try:
        yield adapter
    finally:
        adapter.close()


@pytest.fixture
def sample_records():
    path = Path(__file__).parent / "data" / "records-v1.json"
    with path.open("rb") as stream:
        raw = stream.read(8193)
    assert len(raw) <= 8192
    data = json.loads(raw.decode("utf-8"))
    assert type(data["fixture_version"]) is int and data["fixture_version"] == 1
    assert len(data["cases"]) == 3
    assert all(set(row) == {"id", "amount_cents", "created_at"} for row in data["cases"])
    records = tuple(Record(row["id"], row["amount_cents"], row["created_at"])
                    for row in data["cases"])
    assert len({r.record_id for r in records}) == 3
    return records
```

### 6.1 Fixture lifetime and execution trace

The fixture parameter `params=["memory", "sqlite"]` produces one item per adapter for each requesting test instance. `request.param` is the selected string. `tmp_path` is unique to a test invocation; the SQLite file therefore has no accidental cross-test history. The default function scope creates fresh state. `yield` passes the repository to a test, then `finally` closes it even when the assertion fails. If the constructor itself fails before `yield`, its own cleanup must handle partially acquired resources; the fixture cannot close an object that never returned. The SQLite constructor implements this. `tmp_path` may be retained by pytest for diagnostics according to its retention policy, so do not assume files disappear instantly. Only synthetic data belongs there; remove disposable directories with normal approved tools after reviewing evidence.

The sample fixture reads at most 8193 bytes to distinguish an acceptable 8192-byte file from a larger one without reading the entire file into memory. It asserts the version, exact case count, keys and unique IDs. It does not call application validation to establish expected correctness; the shared tests supply independent literal values. Setup exceptions or assertions are infrastructure/test-data errors, not a successful rejection by the repository. The tuple and immutable validated records prevent accidental cross-test mutation, and function scope ensures a fresh load per requiring test. For larger datasets one might use session-scoped immutable fixtures, but measure cost and preserve isolation. Do not make the repository session-scoped for speed.

**Guided check:** temporarily change the fixture version to 2 in a disposable copy and run `python -m pytest -q tests/test_contract.py -k insert_read`. Setup must fail, not return empty data. Restore the original data. Predict what happens if the same ID appears twice; the unique-ID check should fail. Compare the independent expected values with the fixture content; if a fixture value is changed but test requirements remain, the relevant assertion should fail. Never fix a test-data error by broadening the expected values without review.

## 7. Guided laboratory C — run one behavioral suite against two implementations

**Objective:** check successful outcomes, exact errors, state preservation, boundaries and local persistence. **Difficulty:** intermediate. **Timebox:** 60–90 minutes. **Requirements:** R01–R08 plus A01. **Inputs:** explicit values, the reviewed dataset and invalid cases; **outputs:** passing/failing pytest items and precise diagnostics. **Constraints:** new repo per invocation, no access to private state, no real records, no broad exception suppression. **Deliverables:** shared tests, per-adapter evidence, requirement mapping, failure investigation in §9.

### `tests/test_contract.py`

Create this complete file in the temporary lab workspace.

```python
from dataclasses import replace
import pytest
from repository import (Record, Repository, InvalidRecord, DuplicateRecord,
                        MissingRecord, SqliteRepo)

STAMP = "2025-01-01T12:30:00Z"


def assert_record(actual, expected):
    assert type(actual) is Record
    assert type(actual.record_id) is str
    assert type(actual.amount_cents) is int
    assert type(actual.created_at) is str
    assert actual == expected


def test_shape(repo):
    assert isinstance(repo, Repository)


@pytest.mark.parametrize("index,expected", [
    (0, Record("R-0000", 0, "2024-02-29T00:00:00Z")),
    (1, Record("R-0042", 1250, STAMP)),
    (2, Record("R-9999", 100000, "2025-12-31T23:59:59Z")),
])
def test_insert_read(repo, sample_records, index, expected):
    assert repo.insert(sample_records[index]) is None
    assert_record(repo.get(expected.record_id), expected)


def test_distinct_records(repo, sample_records):
    for record in sample_records:
        repo.insert(record)
    for record in sample_records:
        assert_record(repo.get(record.record_id), record)


@pytest.mark.parametrize("changed", [False, True])
def test_duplicate_preserves_original(repo, changed):
    original = Record("R-0042", 1250, STAMP)
    repo.insert(original)
    duplicate = replace(original, amount_cents=777) if changed else original
    with pytest.raises(DuplicateRecord, match="^record already exists$") as exc:
        repo.insert(duplicate)
    assert type(exc.value) is DuplicateRecord
    assert_record(repo.get(original.record_id), original)
    other = Record("R-0043", 1, STAMP)
    repo.insert(other)
    assert_record(repo.get(other.record_id), other)


def test_missing(repo):
    with pytest.raises(MissingRecord, match="^record not found$") as exc:
        repo.get("R-0001")
    assert type(exc.value) is MissingRecord
    repo.insert(Record("R-0001", 1, STAMP))
    assert_record(repo.get("R-0001"), Record("R-0001", 1, STAMP))


@pytest.mark.parametrize("bad_id", ["", "R-123", "r-0001", "R-１２３４", None, 123])
def test_invalid_id(repo, bad_id):
    with pytest.raises(InvalidRecord) as exc:
        repo.get(bad_id)
    assert type(exc.value) is InvalidRecord


@pytest.mark.parametrize("bad_amount", [-1, 100001, True, 1.0, "1250", None])
def test_invalid_amount(repo, bad_amount):
    original = Record("R-0042", 1250, STAMP)
    repo.insert(original)
    with pytest.raises(InvalidRecord):
        repo.insert(Record("R-0001", bad_amount, STAMP))
    with pytest.raises(MissingRecord):
        repo.get("R-0001")
    assert_record(repo.get(original.record_id), original)


@pytest.mark.parametrize("bad_stamp", ["2025-02-29T00:00:00Z", "2025-01-01T12:30:00+00:00",
                                      "2025-01-01T12:30:00", "2025-01-01T24:00:00Z", None])
def test_invalid_timestamp(repo, bad_stamp):
    with pytest.raises(InvalidRecord):
        repo.insert(Record("R-0001", 1, bad_stamp))
    with pytest.raises(MissingRecord):
        repo.get("R-0001")


@pytest.mark.parametrize("bad_record", [None, {"record_id": "R-0001"},
                                       Record("bad", 1, STAMP)])
def test_invalid_record(repo, bad_record):
    with pytest.raises(InvalidRecord):
        repo.insert(bad_record)
    with pytest.raises(MissingRecord):
        repo.get("R-0001")


def test_invalid_precedes_duplicate(repo):
    record = Record("R-0042", 1250, STAMP)
    repo.insert(record)
    with pytest.raises(InvalidRecord):
        repo.insert(replace(record, amount_cents=-1))
    assert_record(repo.get(record.record_id), record)


def test_sqlite_reopen(tmp_path):
    path = tmp_path / "persistent.db"
    record = Record("R-0042", 1250, STAMP)
    first = SqliteRepo(path)
    try:
        first.insert(record)
    finally:
        first.close()
    second = SqliteRepo(path)
    try:
        assert_record(second.get(record.record_id), record)
    finally:
        second.close()
```

### 7.1 Read the suite before executing it

`assert_record` checks exact outer type and exact field types, then value equality. This catches wrong scalar types that Python's equality could otherwise treat as equal. `test_insert_read` combines two fixture parameters with three data parameters, yielding six test items. It independently specifies expected data rather than asserting that the input equals whatever was returned after the implementation mutated it. Here the input is immutable, and the literal expected examples are reviewed. `test_distinct_records` exercises multiple keys in the same instance. `test_duplicate_preserves_original` verifies both same-value and changed-value duplicates, including precise exception type, message and unchanged original value, then tests continued usability with a different key.

`test_missing` verifies a missing key and a later valid insert; it does not inspect a dictionary or database. `test_invalid_id` covers malformed IDs on lookup. `test_invalid_amount` checks rejection, absent invalid key and preservation of an existing record. `test_invalid_timestamp` checks calendar and format validity; `test_invalid_record` covers wrong object type and malformed record ID. `test_invalid_precedes_duplicate` documents error precedence and state. `test_sqlite_reopen` is intentionally adapter-specific; it creates a file, inserts, closes and reopens, and checks persistent read. Both `finally` blocks make resource ownership visible. Do not make the fake appear durable to satisfy that test: it does not promise durability.

### 7.2 Commands and expected baseline

```bash
python -m pytest --collect-only -q tests/test_contract.py
python -m pytest -q tests/test_contract.py
python -m pytest -q tests/test_contract.py -k memory
python -m pytest -q tests/test_contract.py -k sqlite
python -m pytest -vv tests/test_contract.py -k duplicate_preserves_original
```

Expected: 59 collected repository items, 59 passes; 29 memory items (30 deselected in the memory selection); 29 shared SQLite items plus one SQLite-only persistence item (30 passed, 29 deselected in the SQLite selection). The targeted duplicate run has four items. Deselecting for diagnosis is deliberate and not full-suite evidence. For this exact lab, `-k` matches node IDs containing the selected adapter name or the adapter-specific test name; it is a substring filter, not a generic adapter-selection policy. Read the actual collection output and verify both adapter IDs. Run the full suite before claiming all requirements passed. If counts differ, inspect configuration, plugin loading, import paths and test edits; do not change the count expectation just to pass.

Logical inventory: 1 shape + 3 valid examples + 1 distinct-key + 2 duplicate + 1 missing + 6 invalid ID + 6 invalid amount + 5 invalid timestamp + 3 invalid object + 1 precedence = 29 shared items per adapter. Total `2 * 29 + 1 = 59`. More adapters multiply shared item count; adapter-specific tests are added separately. The number of tests is not a measure of requirement coverage by itself. For example, no successful test here establishes concurrent access, all invalid timestamp strings, disk-full recovery or equivalence of exception details for every unexpected infrastructure failure.

### 7.3 Debug a failing shared contract

Run the specific node shown in the failing output with `python -m pytest -vv --tb=short 'tests/test_contract.py::test_duplicate_preserves_original[memory-True]'` if that exact node ID exists. Otherwise copy its actual collected ID. Add `--pdb` for a local interactive failure; inspect `original`, `duplicate`, `type(exc.value)` if present, and the stored value through the public interface. Do not print private customer data. Distinguish failure to raise from wrong exception class, wrong returned data, and inconsistent state. Compare equivalent SQLite node. Preserve failure output and requirement ID, make the smallest correction, rerun that node and both adapters. If the two implementations disagree, the independent requirement decides which is wrong, not majority vote. If both fail, inspect common validation and expected-data errors.

## 8. Guided laboratory D — provider and consumer data contracts

**Objective:** verify a versioned UTF-8 JSON boundary and compatibility in both producer and receiver tests without requiring a server. **Difficulty:** intermediate. **Timebox:** 60–90 minutes. **Prerequisites:** JSON, exact types, previous labs. **Inputs:** record ID or bounded bytes; **outputs:** serialized bytes or `Record`, defined domain exceptions. **Constraints:** 1024-byte input limit before parsing; reject duplicate keys and nonstandard constants; accept unknown extra keys only within valid bounded JSON, version 1, required fields valid. Local synthetic data only. **Deliverables:** provider/consumer implementations, independent literal fixture, regression suite and compatibility table.

### 8.1 Wire V1 specification

Provider fields: `version` integer exactly 1, `id` string as R01, `amount_cents` integer as R02, `created_at` string as R03. Encoded as UTF-8 JSON object, <=1024 bytes. Provider currently emits exactly these fields. Consumer accepts valid objects with these required fields and ignores unknown keys; unknown fields have no business meaning in this version. Reject duplicate keys at any object level and JSON `NaN`, `Infinity`, `-Infinity`; reject non-bytes, invalid UTF-8, malformed JSON, non-object and too-large input. No HTTP status, network retry, authentication, schema negotiation, or full parser-hardening guarantee is implied. A record satisfying the shape can still carry the wrong real-world value. Consumer cannot know the true cents without an independent expected record or trusted upstream business context.

### `wire.py`

Create this complete file in the temporary lab workspace.

```python
import json
from repository import InvalidRecord, Record, Repository, validate_record

MAX_BYTES = 1024


def provide(repo: Repository, record_id: str) -> bytes:
    record = repo.get(record_id)
    return json.dumps({
        "version": 1,
        "id": record.record_id,
        "amount_cents": record.amount_cents,
        "created_at": record.created_at,
    }, sort_keys=True, separators=(",", ":"), allow_nan=False).encode("utf-8")


def unique_object(pairs: list[tuple[str, object]]) -> dict[str, object]:
    result = {}
    for key, value in pairs:
        if key in result:
            raise InvalidRecord("duplicate JSON key")
        result[key] = value
    return result


def reject_constant(value: str) -> None:
    raise InvalidRecord("nonstandard JSON number")


def consume(payload: bytes) -> Record:
    if type(payload) is not bytes or len(payload) > MAX_BYTES:
        raise InvalidRecord("invalid payload size or type")
    try:
        data = json.loads(payload.decode("utf-8"), object_pairs_hook=unique_object,
                          parse_constant=reject_constant)
    except (UnicodeError, json.JSONDecodeError, RecursionError) as exc:
        raise InvalidRecord("invalid JSON") from exc
    if type(data) is not dict:
        raise InvalidRecord("expected JSON object")
    if type(data.get("version")) is not int or data["version"] != 1:
        raise InvalidRecord("unsupported version")
    if not {"id", "amount_cents", "created_at"} <= data.keys():
        raise InvalidRecord("missing required field")
    record = Record(data["id"], data["amount_cents"], data["created_at"])
    validate_record(record)
    return record
```

### 8.2 What happens inside the wire boundary?

`provide` calls the repository public interface, builds a dict and serializes JSON using compact separators and sorted keys. This is stable for the chosen records; it is not a general canonical JSON signing scheme. `allow_nan=False` prevents nonstandard numeric constants in emitted output. Valid repository records are already bounded by their contract, so provider output is small; the provider assumes a conforming repository and does not defensively revalidate a malicious arbitrary adapter. The test checks the output size. `MissingRecord` propagates. If the provider must handle untrusted adapter objects, that requires an additional validation boundary and tests.

`consume` checks type and byte count before UTF-8 decode or parsing. A 1024-byte bound limits input volume, not all possible resource costs; recursion or unusual parser behavior still matters, and a service needs outer controls. JSON objects can contain duplicate keys in source text, and the default Python decoder retains the last value; `object_pairs_hook` receives pairs so the code can reject duplicates before collapsing them. The hook is called for nested objects too. `parse_constant` rejects nonstandard numeric constants even in unknown fields. The input size bound also limits the number of digits and nesting; default Python integer conversion settings are assumed (do not change global limits). Catch Unicode/JSON syntax errors and recursion failure narrowly, translate to `InvalidRecord`, leave unrelated failures visible. Check root shape, exact integer version (bool/float excluded), required fields, and validate the resulting record. The consumer ignores extra fields semantically, but still parses them and enforces general JSON rules.

Version check is exact because Python bools and floats may compare equal to integer 1. Likewise a `Record` equality comparison alone is insufficient to establish numeric type. Do not use automatic coercion to preserve compatibility without requirements; `"1250"` as text can conceal producer drift. The timestamp policy is exact representation plus calendar correctness. A tolerant reader is not a reader that silently accepts any malformed input.

### `tests/test_wire.py`

Create this complete file in the temporary lab workspace.

```python
import json
import pytest
from repository import Record, InvalidRecord, MissingRecord
from wire import provide, consume

EXPECTED = {"version": 1, "id": "R-0042", "amount_cents": 1250,
            "created_at": "2025-01-01T12:30:00Z"}
# Independent consumer-owned example, not generated from provide().
V1 = b'{"version":1,"id":"R-0042","amount_cents":1250,"created_at":"2025-01-01T12:30:00Z"}'
RECORD = Record("R-0042", 1250, "2025-01-01T12:30:00Z")


def test_provider_contract(repo):
    repo.insert(RECORD)
    payload = provide(repo, "R-0042")
    assert type(payload) is bytes
    data = json.loads(payload.decode("utf-8"))
    assert data == EXPECTED
    assert type(data["version"]) is int
    assert type(data["amount_cents"]) is int
    assert len(payload) <= 1024


def test_provider_missing(repo):
    with pytest.raises(MissingRecord):
        provide(repo, "R-0042")


def test_consumer_independent_fixture():
    actual = consume(V1)
    assert type(actual) is Record and type(actual.amount_cents) is int
    assert actual == RECORD


def test_round_trip(repo):
    repo.insert(RECORD)
    assert consume(provide(repo, RECORD.record_id)) == RECORD


def test_additive_field():
    payload = json.dumps({**EXPECTED, "source": "synthetic"}).encode()
    assert consume(payload) == RECORD


@pytest.mark.parametrize("change", [{"version": 2}, {"version": True},
                                     {"amount_cents": "1250"}, {"amount_cents": True},
                                     {"amount_cents": 100001}, {"created_at": "yesterday"}])
def test_incompatible_values(change):
    with pytest.raises(InvalidRecord):
        consume(json.dumps({**EXPECTED, **change}).encode())


@pytest.mark.parametrize("missing", list(EXPECTED))
def test_missing_fields(missing):
    with pytest.raises(InvalidRecord):
        consume(json.dumps({k: v for k, v in EXPECTED.items() if k != missing}).encode())


def test_renamed_field():
    payload = {k: v for k, v in EXPECTED.items() if k != "amount_cents"}
    payload["amount_minor"] = 1250
    with pytest.raises(InvalidRecord):
        consume(json.dumps(payload).encode())


@pytest.mark.parametrize("bad", [b"[1]", b"{", b"\xff", b" " * 1025,
                                 V1[:-1] + b',"id":"R-0000"}',
                                 V1[:-1] + b',"extra":NaN}', "not bytes"])
def test_invalid_payload(bad):
    with pytest.raises(InvalidRecord):
        consume(bad)


def test_same_shape_wrong_units():
    wrong = json.dumps({**EXPECTED, "amount_cents": 12}).encode()
    assert consume(wrong).amount_cents == 12  # valid shape, wrong business fact
    assert consume(wrong) != RECORD


def test_consumer_exact_size_boundary():
    assert len(V1) < 1024
    assert consume(V1 + b" " * (1024 - len(V1))) == RECORD
    with pytest.raises(InvalidRecord):
        consume(V1 + b" " * (1025 - len(V1)))


@pytest.mark.parametrize("change", [{"version": 1.0}, {"amount_cents": 1250.0}])
def test_integral_float_not_integer(change):
    with pytest.raises(InvalidRecord):
        consume(json.dumps({**EXPECTED, **change}).encode())


def test_consumer_field_order_not_semantic():
    assert consume(json.dumps(dict(reversed(list(EXPECTED.items()))), indent=2).encode()) == RECORD
```

### 8.3 Independent tests and round-trip limitations

`EXPECTED` and `V1` are hand-authored from the documented example, not generated by `provide`. Provider test parses bytes independently and compares explicit values and exact numeric types. Missing-record behavior is also tested. The consumer test reads literal V1 bytes; it checks returned amount and equality against the independent record. The round-trip tests run against both repositories. They prove the specific pair cooperates for that example; they do not prove that either side complies with the external specification. Two wrong unit conversions can cancel out. The coupled-defect experiment in §9 makes this concrete.

`test_additive_field` verifies an explicitly tolerated new field, not blanket compatibility. `test_incompatible_values`, `test_missing_fields` and `test_renamed_field` check negative compatibility examples. `test_invalid_payload` checks invalid byte input, malformed objects, duplicate keys and nonstandard constants. `test_consumer_exact_size_boundary` constructs valid JSON followed by allowed trailing whitespace to exactly 1024 bytes, then verifies that 1025 is rejected. `test_integral_float_not_integer` covers type confusion at equality boundaries. `test_consumer_field_order_not_semantic` uses reversed dictionary order and whitespace to prove these are not treated as meaningful in the contract. `test_same_shape_wrong_units` is an explanatory contrast: the consumer accepts syntactically/semantically valid amount 12, but it is not the expected independent record. This test does not demand that a general decoder infer a business fact it has no means to know.

```bash
python -m pytest -q tests/test_wire.py
python -m pytest --collect-only -q
python -m pytest -q --junitxml=contract-results.xml
```

Expected wire suite: 31 items. Of these, six are adapter-dependent (three tests each run against two adapters); 25 are consumer-only. Full lab: 59 + 31 = 90 items, all pass with the reference implementation and fixture. Inspect actual exit status, exact node IDs and failure/error/skipped counts. Keep XML in a private lab directory; never treat a generated report as proof by itself. If an external job runner collects reports, verify the same command, source revision and test inventory. Do not edit XML to claim success. A process timeout, collection error or skipped required adapter is not a pass. The shell exit code should be checked immediately (`echo $?` in POSIX shells or `$LASTEXITCODE` in PowerShell).

### 8.4 Consumer/provider workflow in larger systems (awareness)

In an application split across teams, the consumer owns the examples of what it needs, while the provider implements and verifies its promises against those examples. Teams agree on versioning, error semantics, ownership, rollout and retirement. An example may describe a request, required response values, and a provider state in which it is valid. A provider may serve many consumers with different supported versions; verify each required pair. Consumer-driven contract testing makes those consumer expectations executable and shares them with the provider. Tools such as Pact automate parts of that workflow; installation, broker configuration, provider-state orchestration and distributed release policy are explicitly deferred. This local Python exercise is a shared behavioral/representation contract suite and a conceptual miniature of two-sided verification, not an implementation of a full consumer-driven contract platform.

Separate contract checks from actual transport integration tests. A local function exchange cannot detect network failures, authentication misconfiguration, TLS issues, content negotiation, proxy limits, service deployment mismatch, concurrency or distributed timing. Even a successful provider verification against consumer examples cannot establish full real-world workflow correctness. Keep a small number of end-to-end and operational checks where justified. When consumers evolve independently, publish stable requirements and negotiate incompatible changes rather than assuming type compatibility is enough.

## 9. Guided laboratory E — challenge compatibility with deliberate defects

**Objective:** verify the tests reject selected contract violations, distinguish shape from behavior and prove that independent boundary examples add information to round trips. **Difficulty:** intermediate/advanced. **Timebox:** 45–75 minutes. **Prerequisites:** M20.02 mutation reasoning, pytest selection, §7–8. **Safety:** perform only on the small synthetic lab in separate disposable copies; never mutate production files, real databases or shared repositories. Keep the tests and data unchanged. Create a fresh copy for each experiment, excluding the venv, caches, generated XML and any temporary DB. Use the existing lab venv interpreter by its absolute path. No automatic retry or expected-failure suppression. **Evidence:** save exact changed line, selected tests, exit code, actual failure and restored baseline. The results below are expected for the provided code; record your own observed results.

### 9.1 Experiment A — fake drifts from duplicate policy

In a disposable copy, remove only the following two lines from `MemoryRepo.insert` (keep validation and assignment):

```python
if record.record_id in self._rows:
    raise DuplicateRecord("record already exists")
```

Run `python -m pytest -q tests/test_contract.py -k 'memory and (shape or duplicate_preserves_original)'` using the selected interpreter from the copied lab root. Expected: 2 failures, 1 pass. Shape passes; both duplicate cases fail because no `DuplicateRecord` is raised. Independently trace the second insertion: the dictionary now holds 777 instead of 1250 if contents changed. This is not fixed by changing the test to expect overwrite. Restore the original implementation or discard the copy and rerun both adapters in the original workspace. Preserve the duplicate tests permanently.

### 9.2 Experiment B — fake returns `None` for missing values

In a new copy, replace the `raise MissingRecord("record not found") from None` line inside `MemoryRepo.get` with `return None`. Run `python -m pytest -q tests/test_contract.py -k 'memory and (shape or test_missing)'`. Expected: one failure, one pass. The method exists and `isinstance` still succeeds, but the exception contract fails. A caller using `except MissingRecord` would take an unintended path. Restore the original source.

### 9.3 Experiment C — database adapter drifts

In a new copy, replace only `ON CONFLICT(record_id) DO NOTHING` with `ON CONFLICT(record_id) DO UPDATE SET amount_cents=excluded.amount_cents` inside the insert SQL. This is a controlled violation of the duplicate policy in the isolated synthetic DB. Run `python -m pytest -q tests/test_contract.py -k 'sqlite and duplicate_preserves_original'`. Expected two failures. Same contract catches the database implementation too. Do not use this experiment with a pre-existing database. Restore source; temporary databases must remain isolated.

### 9.4 Experiment D — representation regression

In `provide`, change only the value expression for `amount_cents` to `record.amount_cents // 100`, leaving the field name and integer type unchanged. Run `python -m pytest -q tests/test_wire.py -k provider_contract`. Expected two failures (one per repository). This is semantic drift: 1250 cents becomes 12, but shape remains acceptable. The independent oracle detects the wrong value.

In a fresh copy instead rename the output field from `amount_cents` to `amount_minor` without changing the consumer. Run `python -m pytest -q tests/test_wire.py -k 'provider_contract or round_trip'`. Expected four failures: two provider comparisons and two consumer rejections in round trips. A rename of a required field is not an additive compatible change.

Finally, in another copy add `"source": "synthetic",` to the provider dictionary without changing any other field. Run the same selection. Expected two provider failures and two round-trip passes. The receiver tolerates the new field but the original provider contract is intentionally exact. If the product owners approve the additive emission, revise the provider contract and its independent test explicitly, preserve old consumer tests, review the diff and rerun all supported pairs. Do not accept the new field simply to silence a red test.

### 9.5 Experiment E — coupled bugs fool round-trip tests

In one new copy, change the provider amount expression to `record.amount_cents * 100` and the consumer's `Record` construction to use `data["amount_cents"] // 100` instead of `data["amount_cents"]`. For the 1250-cent example, the producer emits 125000, then the consumer divides by 100 to recover 1250. Validation occurs after the conversion in this defective consumer. Both sides share the same incorrect unit convention. Run:

```bash
python -m pytest -q tests/test_wire.py -k 'provider_contract or round_trip or consumer_independent_fixture'
```

Expected: three failures and two passes. The two round trips succeed. The two independent provider assertions reject 125000 instead of 1250; the independent consumer example rejects the conversion of 1250 to 12 by value mismatch (the result remains within valid range). The selected round-trip examples do not reveal that 125000 also exceeds the provider's allowed amount range. This is why an independent specification must be tested on each side. Do not generalize these selected results to all inputs. Restore both lines; the original full suite must pass. The experiment is about selected test sensitivity, not an automated mutation score.

| Experiment | Selected failure | Selected pass | Conclusion |
|---|---:|---:|---|
| Fake overwrites duplicates | 2 | 1 | Interface shape cannot establish state/error semantics |
| Fake returns `None` for missing | 1 | 1 | Missing result and expected exception differ |
| SQLite upserts on duplicate | 2 | 0 | Shared suite rejects same policy violation in actual DB |
| Provider changes cents to dollars | 2 | 0 | Semantic oracle catches a shape-compatible wrong number |
| Provider renames field | 4 | 0 | Required-field removal breaks representation |
| Provider adds field | 2 | 2 | Consumer tolerance and provider promise differ |
| Coupled incorrect unit conversion | 3 | 2 | Round trip cannot establish independent correctness |

These counts apply to the described selections, not the complete mutated suite or all possible defects. If your results differ, examine selection, exact source diff, environment and output. Do not report unexpected collection errors as detected behavioral defects. Use original tests rather than deleting failing items. After discarding copies, rerun the full original 90-test suite and record the result separately.

### 9.6 Guided test-data integrity check

Make a separate copy of the lab and change `fixture_version` from 1 to 2. Run `python -m pytest -q tests/test_contract.py -k insert_read`. All six selected items should report fixture setup errors. Restore and change only the ordinary fixture amount from 1250 to 1251. The two ordinary insert/read cases should fail at the independent comparison; the remaining four should pass. This contrast is important: invalid test metadata is a setup failure; a syntactically valid but wrong fixture is a mismatch with an independent expected value. Neither is proof of an adapter bug. Review intended requirements and dataset provenance before changing code. Restore the dataset and run the entire suite again. Retain both failure classifications in the evidence packet.

## 10. Systematic investigation and failure triage

### 10.1 Triage procedure

When a contract test fails, classify it first, then diagnose. A useful failure report identifies the boundary, requirement ID, test node ID, adapter, fixture version, expected and actual behavior, code revision and runtime/dependencies. Separate setup, collection, test assertion, teardown and infrastructure failures. A test returning a wrong value is a different problem from SQLite being unavailable. Neither becomes green by rerunning until it passes.

```text
Contract run fails
    |
    +-- Collection/setup? --> check interpreter, import origin, fixture, adapter creation
    |
    +-- Assertion/exception? --> inspect requirement, exact input, output/state
    |       |
    |       +-- One adapter? --> compare behavior to contract, inspect that implementation
    |       +-- Both? --> common code, shared fixture, or incorrect expectation
    |
    +-- Teardown? --> inspect resource ownership, open DB and cleanup
    |
    +-- Timeout/infrastructure? --> inspect local resource limits and failure context
    |
    v
Record cause -> minimal regression -> correct -> rerun node -> rerun both sides
```

First reproduce a single node from the failure output. Compare expected record and actual fields, exact types, exception class, and state before/after the operation. `--tb=short` gives concise traceback; `-vv` exposes node IDs; `--pdb` can stop on a local failure to inspect the stack. Use `--collect-only -q` to check both adapters. No external live data is required. The debugger can inspect `Record` values, `request.param`, and the public interface; do not mutate the object to make the test continue. For a wire error, save the exact small synthetic bytes, decode only in the controlled lab, compare keys and values, and inspect any exception cause. A text diff is useful for missing fields but semantic comparison avoids meaningless key-order noise.

### 10.2 Troubleshooting reference

| Symptom | Likely cause | Corrective action |
|---|---|---|
| Only memory tests collected | Required adapter removed or selection retained | Restore required parameter list; clear inherited filters; compare collection inventory |
| `ModuleNotFoundError: repository` | Wrong working directory/interpreter or import conflict | Run `python -m pytest` from lab root; inspect module origin |
| Fixture version assertion fails | Incompatible fixture file or accidental edit | Verify reviewed file, restore or explicitly migrate test data |
| Duplicate does not raise on fake | Assignment overwrites existing key | Restore duplicate guard, verify old value and both adapters |
| Unexpected `sqlite3.OperationalError` | Local DB path, permissions, lock or schema issue | Preserve original error, inspect isolated DB setup; do not remap to `DuplicateRecord` |
| DB remains open after tests | Missing teardown or incorrect belief `with connection` closes it | Restore `finally` and explicit close; verify cleanup |
| Wrong amount but schema valid | Units, rounding or incorrect record mapping | Compare independent expected data and field-level semantics |
| Provider red, consumer round trip green | Tolerant consumer or correlated defects | Identify strict/lenient policy and independent example; do not weaken provider test blindly |
| Tests fail only together | Reused repository, environment or mutable data | Restore function-scoped isolation; run orders separately |
| All tests green after removing expected items | Evidence integrity failure | Compare exact required inventory and reports; restore checks before proceeding |

### 10.3 Recovery, error taxonomy and compatibility changes

If `insert` raises a documented duplicate, the caller may inspect the original record and apply its explicit duplicate policy. It should not blindly retry: the ID is still present. If a transaction fails for an unexpected operational reason, do not assert the write is safe to repeat solely because no result returned. The lesson verifies no state change for selected invalid/duplicate operations, not all failures or crash recovery. A production contract must state commit/acknowledgment semantics and idempotency keys separately. Do not map all SQLite errors to `InvalidRecord`; storage unavailability is not invalid user data. Surface the appropriate failure class for the boundary and preserve diagnostic context without secrets.

When a contract changes intentionally, write the revised requirement, determine affected provider/consumer versions, preserve supported old examples, add new independent cases, review changed schema and expected state, rerun all required pairs, and document release/rollback implications. Update fixture data only after the change is approved, never merely because the implementation output changed. The full matrix and CI mechanism is owned by later lessons. For a breaking change, use a separately versioned boundary or coordinated migration where required; do not assume introducing a version field automatically gives backward compatibility.

## 11. Engineering architecture, resource costs and trade-offs

### 11.1 Risk-based suite composition

Keep contract tests focused on public obligations and a small number of representative state transitions. Use ordinary unit tests for internal pure helpers, independent boundary examples for semantic truth, a real integration test for database behavior, property/fuzz tests for wider input exploration and end-to-end tests for actual workflows. A common suite reduces duplicated test logic and reveals fake drift, but can become a bottleneck if every requirement specific to one adapter is forced into it. Keep shared and implementation-specific tests explicit. Do not test private state for convenience; doing so ties tests to internals and obstructs legitimate refactoring.

A fake is fast, deterministic and local; it is valuable for consumer orchestration. It does not have real disk persistence, lock contention, query performance or database error behavior. SQLite brings real SQL and file integration, but costs initialization and storage per test; it is not a full substitute for a different production database. A shared contract adds confidence for the declared operations but cannot establish exact performance, thread safety, crash durability, authorization, query plan or distributed transaction behavior. Use separate targeted tests for those requirements. Avoid mocks that merely repeat the production algorithm or return whatever the test expects; they can create self-confirming tests.

### 11.2 Complexity and bounded workload

For `n` records, the memory fake uses O(n) stored values and typically constant average-time dictionary lookup/insertion, not a universal worst-case guarantee. SQLite generally uses indexed key lookup via its storage engine; the exact query plan, disk I/O and cost depend on schema, engine and environment. Do not claim a measured performance difference without a controlled benchmark. The lab does not add a list-all operation, so each read returns at most one record. SQLite primary-key lookup and parameter binding reduce unnecessary data handling, but this is not a scalability evaluation. The allowed ID space has 10,000 values (0000–9999), and valid amounts have 100,001 values; their Cartesian product alone is 1,000,010,000 pairs before timestamps. The 90 test items are not exhaustive across that space. Verify that `10000 * 100001 = 1000010000`. Input limits bound one parsed payload to 1024 bytes and one dataset read to 8193 bytes; these are not total memory ceilings for the process. Test count times adapter count determines fixture creation and cleanup cost, not necessarily elapsed time because adapter costs differ.

For `k` implementations and `m` shared items per implementation, a fully parametrized shared suite has `k*m` items; add adapter-specific and consumer-only items separately. This lab has 29 shared repository items plus 3 shared wire items per adapter, one SQLite-only item and 25 consumer-only items: `2*(29+3)+1+25 = 90`. Adding a third conforming adapter would add 32 shared items, not automatically a new persistence test. Count the actual collected nodes rather than treating this arithmetic as execution evidence. If testing N producer versions and M consumer versions, a full Cartesian compatibility table has N*M pairs, but actual policy may require only some pairs. Missing required combinations are blockers; intentionally unsupported combinations should be documented rather than marked passing.

### 11.3 Security, privacy and resource ownership

Assets: fixture correctness, original records, local DB file integrity, error semantics and evidence. Trust boundaries: record input to validation, serialized bytes to decoder, reviewed local file to test loader, database connection to local file, test plugin and dependency loading. Main threats are malformed or oversized inputs, type ambiguity, accidental duplicate writes, SQL injection via unsafe string interpolation, fixture tampering, sensitive data copied to tests, hidden plugin selection and resource leakage. Controls include strict domain validation, parameterized SQL, explicit transaction handling, unique key, input and fixture read caps, local disposable paths, reviewed independent fixtures, explicit close and inventory verification. Residual risks: malicious local file/adapter, unusual parser behavior, unbounded process-level resources, unexpected disk failure, untrusted plugins or dependency packages. Do not frame the example as a complete security solution.

Use only owned local data and paths. Do not run the schema initialization against an existing DB, accept arbitrary paths from users or expose the lab as a network service. The local file is not a safe sandbox for hostile code. The fixture dataset is trusted reviewed input, not untrusted production ingestion. No credentials or real financial records are permitted. Avoid logging raw records in real systems; report bounded synthetic IDs, requirement IDs and safe exception classes. Do not normalize meaningful timestamps, amounts or IDs out of evidence. If unexpected data appears, stop, preserve evidence privately and follow applicable data handling policy; do not upload it to AI tools. Clean up temporary DBs and reports through approved workspace management; no broad recursive deletion commands. Use a separate environment and trusted dependency source; disable unwanted automatic plugins, but understand this does not prevent all code execution. Set explicit external job duration and resource budgets in real CI. The code's SQLite timeout is lock waiting, not a guarantee against hangs or a total resource cap.

## 12. Real-world applications across engineering disciplines

| Discipline | Practical contract | Meaningful test / remaining gap |
|---|---|---|
| Software/backend engineering | Repository insert/read/error semantics | Shared fake and real adapter suite; real deployment/network tests still needed |
| Data engineering | Versioned ingestion record with exact units, schema and missing-field policy | Known synthetic rows, invalid fields and compatibility examples; scale and partition correctness separately |
| DevOps/platform/SRE | CLI or config adapter returns correct exit/error and stable field names | Run same contract across supported implementations/environments; operational failures separately |
| ML engineering | Feature transformer returns expected columns, dtype, unit and missing-value behavior | Explicit expected features for synthetic records, not output generated by the model itself; predictive quality separately |
| MLOps | Model artifact loader consumes declared metadata/version and handles unsupported version | Old/new artifact fixtures and expected error; rollout and monitoring separately |
| Generative AI engineering | Structured model output must satisfy required keys, value types and business constraints | Deterministic synthetic responses and independent expected values; schema conformance does not prove truth or safety |
| AI agent engineering | Tool adapter validates arguments, result and error taxonomy | Same contract for fake and real local tool adapter; authorization and real side effects separately |
| AI infrastructure | Request/response format and usage accounting units agree across adapters | Fixed known usage records and semantic checks; throughput, latency and cost reconciliation under load separately |

In an AI application a fake LLM response may satisfy JSON schema and still provide an incorrect amount or classification. A contract test can check that the response parser accepts valid structured data and rejects malformed inputs, but it cannot establish factual correctness of model outputs, safety against adversarial prompts, fairness or model quality. Use independent task-specific evaluation and real integration verification in the appropriate later disciplines. Likewise, a contract for token counts must state units, tokenizer/version and whether counts include cached or generated tokens; a shape-compatible integer with incorrect meaning can corrupt billing decisions. Use synthetic deterministic examples and never capture private customer prompts as fixtures.

## 13. Independent practical programming exercises (no complete solutions)

Complete these independently after the guided labs. Use the same temporary workspace policy, CPython 3.13 and pytest baseline; no external services, real data or new curriculum directories. Each exercise has explicit input/output, expected failure behavior, resource bounds and acceptance evidence. Use the hints in order only if blocked. Create small files inside separate exercise workspaces, not the curriculum tree. Run compile checks, actual tests and available trusted static tools; if a tool is unavailable record the blocker. Timebox local test runs to 30 seconds, keep fixture files <=8192 bytes and payloads <=1024 bytes unless an exercise explicitly requires a different reviewed limit. Use local synthetic IDs and fixed UTC timestamps. No hidden solution should be generated by AI before you attempt the task.

### Exercise 1 — Read-only feature catalog contract (beginner/intermediate, 45–60 minutes)

**Purpose:** derive a narrow read contract before writing adapters. **Prerequisites:** §§2–7, dicts, fixtures. **Problem:** implement two local catalog adapters, a dictionary-backed fake and an adapter reading a tiny reviewed JSON file. A feature has ID `F-` plus two ASCII digits, non-empty name of length 1–20, and unit `count` or `cents`. Public `get(id)` returns an immutable feature value; missing valid ID raises `MissingFeature`, invalid ID raises `InvalidFeature`. Reading never changes catalog values. Close resources after file loading. No writes required. The file contains three independently selected records, at least one ID at each boundary (`F-00`, `F-99`). Example: `F-00 -> ("requests", "count")`; missing `F-01` raises the missing error if not in fixture. No user-controlled paths, no private data, no oversized file. **Structure:** `catalog.py`, `tests/conftest.py`, `tests/test_catalog.py`, `tests/data/catalog-v1.json` inside the exercise workspace. **Tasks:** write requirements and error precedence, design reviewed fixtures, implement shared parametrization, test exact output/types, missing and malformed input, ensure repeated reads preserve values. Deliberately alter one fake to return a default instead of raising; prove the shared suite detects it. **Hints:** (1) separate a protocol from data validation; (2) use one factory parameter per adapter; (3) independent expected values are not `catalog.get()` output saved to JSON. **Acceptance:** both adapters collect and pass all required cases, deliberate defect fails with correct assertion, restored suite passes; record node IDs, environment and fixture version. Explain why read-only does not prove thread safety or file migration correctness.

### Exercise 2 — Contract evolution without silent coercion (intermediate, 60–75 minutes)

**Purpose:** test compatibility directions and controlled schema evolution. **Prerequisites:** §4, §8. **Problem:** add a separately versioned `V2` wire representation of synthetic inventory records with `quantity` (integer 0–100) and `unit` fixed to `items`. V1 lacks `unit`; the documented V2 consumer must accept valid V1 and infer `items`, and accept V2 only with explicit `unit == "items"`. V1 consumer accepts only V1. All versions use required `version`, `id` and `quantity`; IDs `I-00` through `I-99`. No quantity coercion, malformed JSON or duplicate keys; maximum 1024 bytes. **Inputs:** literal valid V1/V2 payloads, missing unit, wrong version, wrong type, boundary quantities, additive metadata if you explicitly define tolerance. **Outputs:** immutable inventory value or a named validation exception. **Structure:** `inventory_wire.py`, `tests/test_versions.py`, `tests/data/` with reviewed V1/V2 examples. **Tasks:** document both directional compatibility pairs, independently test provider output and consumer inputs, retain old V1 example; introduce a version-2 provider missing its required unit and detect it without altering old fixtures. **Hints:** (1) separate version dispatch from validation; (2) state whether extra fields are allowed; (3) do not derive all test expectations from a round trip. **Acceptance:** old→new and new→new pass for supported examples; new→old rejects as specified, not an unexplained failure; malformed/invalid cases rejected; fixture diff reviewed, deliberate defect caught and restored. Explain why adding a default for an omitted V2 required field would violate the spec.

### Exercise 3 — Error and state contract for a reservation store (intermediate/advanced, 75–100 minutes)

**Purpose:** apply state invariants to substitutable local adapters. **Prerequisites:** M20.10 and §§3–7. **Problem:** implement `reserve(id, count)`, `release(id)`, `remaining()` for two local adapters (dictionary and SQLite). Initial capacity 0–5, count exact int 1–5; valid IDs `S-00`–`S-99`. Duplicate reservation raises `DuplicateReservation`; insufficient capacity raises `InsufficientCapacity`; release of absent valid ID raises `MissingReservation`; invalid input raises `InvalidReservation`. Define validation→duplicate→capacity ordering. Successful reserve reduces remaining by count; release restores count exactly once. Invariant `remaining + sum(active counts) == initial` at completed sequential operations; no concurrent calls in this exercise. Example capacity 2, reserve S-00/2 then S-01/1 must reject and remaining stays 0; release S-00 returns remaining to 2. **Structure:** `reservations.py`, `tests/conftest.py`, `tests/test_reservations.py`. **Tasks:** create shared traces, verify boundary and error ordering, state after rejection, separate persistence if explicitly promised for SQLite, close connections, use parameterized SQL. Use at most 10 operations per trace and 20 reviewed traces; optional property tests only if previous Hypothesis runtime verified. Introduce an error that releases twice; test must catch it. **Hints:** (1) create a small independent sequential model or literal expected trace; (2) use one operation per state observation; (3) distinguish expected domain rejection from unexpected database failure. **Acceptance:** both adapters pass same contract, invariant checked after each tested step, defect detected, final tests pass; document no proof of thread safety or crash recovery. Explain recovery on unexpected transaction failure without claiming every retry safe.

### Exercise 4 — Diagnose a misleading green suite (advanced, 60–90 minutes)

**Purpose:** independently audit the test architecture. **Prerequisites:** M20.01/.02/.03/.04/.10 and this lesson. **Problem:** in a copy of your completed lab, create two coupled defects in an adapter and consumer such that a shape test and one weak round trip still pass. Keep an independently authored expected data fixture and test inventory unchanged. Define a separate strict and tolerant policy for an added optional field; produce a compatibility table. **Inputs/outputs:** at least three small synthetic records, missing/duplicate/failure cases, explicit expected amount and version; errors as specified in original lab. **Structure:** copy existing temporary workspace (no new curriculum files), one short evidence note in your exercise directory. **Tasks:** run weak subset, strong suite, compare actual failures, identify cause, correct smallest implementation change, restore full test suite. Simulate invalid fixture version and explain setup failure vs behavioral failure. Inspect `--collect-only` and XML report without modifying them. **Hints:** (1) equality can hide bool/float drift; (2) two wrong conversions can agree; (3) a green subset does not establish all required checks ran. **Acceptance:** demonstrate at least one weak pass and strong failure, provide exact changed lines and node IDs, independently explain why assertions matter, restore unchanged inventory and full passing suite. Explain any blocked check; do not reduce assertions or delete a required adapter.

## 14. Module project integration and reproducible evidence

Apply this lesson to the scheduled `Projects/01-regression-property-and-failure-test-suite.md` when that project is reached. Do not redesign or complete the project prematurely. The project will require requirement-mapped test architecture, meaningful failure/coverage/mutation evidence, generated properties where applicable, deterministic fixtures and contract verification. The reusable pattern here is a reviewed contract, two adapters, one shared suite, independent wire examples and negative controls. Reuse concepts, not an invented project requirement that every application use SQLite. Choose an actual boundary where multiple implementations or test doubles are justified. Maintain explicit scope: project acceptance requires actual execution of its applicable checks, not only a green sample lab.

Create an evidence note in the temporary learning workspace using the following fields. This is a format example, not a completed record:

| Evidence field | Record your own actual observation |
|---|---|
| Contract/requirement IDs and version | R01–R08, A01, W01–W06 or approved revision |
| Fixture provenance and version | Synthetic reviewed records-v1; diff or revision ID |
| Source identity | Commit/hash or exact copy reference; clean or changed |
| Environment | Python, OS, SQLite, pytest, dependencies and flags |
| Required collected nodes | Exact IDs or saved collection output; expected count |
| Execution | Command, exit status, passed/failed/error/skipped/deselected counts |
| Per-adapter scope | Memory, SQLite, adapter-specific and consumer-only checks |
| Compatibility cases | Producer/consumer pair, expected and actual disposition |
| Controlled defect | Exact source change, selected tests, actual result |
| Correction and restoration | Diff, rerun result, unchanged required inventory |
| Residual risk | Untested environments, scenarios, limitations and blockers |
| Learner defense | Explain expected state, error and why oracle is independent |

Use a private, controlled directory and avoid sensitive artifacts. A hash proves byte identity relative to a recorded value, not correctness. A passing test count is not a percentage of contract completeness. Do not claim 100% conformance without defining finite scope and covering it. If there is an unsupported or unexecuted environment, report it distinctly. Review test data and implementation changes separately; later runtime matrix and CI lessons will formalize orchestration and reporting. Do not advance solely because you copied a successful report.

## 15. AI-assisted coding verification and independent-learning discipline

AI can propose adapters, fixtures and tests, but it can also infer the wrong behavior, weaken errors, introduce coercions, remove a required adapter or generate expected JSON by serializing the implementation itself. Give it the already written requirements, not confidential records. Before asking for implementation, independently design at least three success/failure examples and one state invariant. Inspect every generated diff for modified assertions, skipped tests, fixture changes, hidden plugins and broad exception handling. Check package provenance and never execute untrusted shell instructions. Run selected negative controls you design yourself; do not accept AI claims of execution without actual exit status and output.

**No-AI checkpoint:** implement Exercise 1 or the duplicate guard and independent assertion from memory. Explain why the same interface shape passes despite returning `None`, why exact amount type matters, and why the two coupled conversions defeat round-trip tests. Then diagnose one deliberately altered implementation without AI. If you cannot explain an assertion, rewrite it independently after reviewing the requirement. Save a brief before/after diff. AI may help review your completed work, but must not replace the independent assessment. If an agent suggests changing fixture values to match output or marking a failure `xfail`, require a documented contract change and human approval; otherwise reject that edit. Do not count AI-generated tests that were never run as evidence.

## 16. Knowledge assessment and mastery verification

Answer independently before checking references. For each answer, give a concrete example or counterexample and explain the limit of the test evidence. The following are assessment prompts, not solved exercises.

1. Define an interface contract, behavioral contract and data contract with distinct examples.
2. State the precondition, postcondition and invariant for a successful `insert`.
3. Why can cardinality remain correct when an overwrite violates the repository contract?
4. What does `@runtime_checkable` establish, and what does it not establish?
5. Explain why a memory fake cannot substitute for SQLite when persistence is required.
6. How does a parametrized fixture produce separate test items, and why use function scope?
7. Explain the difference between `tmp_path` and a versioned dataset.
8. Why are fixed timestamps and leading-zero IDs chosen for these examples?
9. Why is `type(value) is int` used rather than integer equality alone?
10. Why does `pytest.raises` not by itself guarantee an exact exception class?
11. How do the SQL conflict policy and transaction context preserve the duplicate contract?
12. Why must a SQLite connection be explicitly closed even when used in a `with` statement?
13. What breaks if both producer and consumer use the wrong unit conversion but round trip passes?
14. Explain the distinction between a valid data shape and correct business values.
15. Why can the V1 consumer accept extra keys while the V1 provider test fails on extra keys?
16. Which old/new compatibility directions should be tested when adding a V2 decoder?
17. Why reject duplicate JSON keys and nonstandard constants? What does a byte limit not guarantee?
18. Calculate shared and total test items for three adapters if all use the same 32 shared items and the original 26 nonshared items remain.
19. How do you distinguish a fixture setup error from a behavioral regression and document both?
20. Name at least four behaviors the passing local contract suite does not establish. How would you extend verification in the appropriate future discipline?

### Mastery gates

| Gate | Required independent evidence | Remediation if incomplete |
|---|---|---|
| G1 Contract reasoning | Written R01–R08-style contract, pre/post/invariant and substitution limitation | Revisit §§2–3, answer Q1–5 |
| G2 Fixture design | Reviewed synthetic fixture with version, boundary rationale and no sensitive data | Revisit §4 and fixture metadata checks |
| G3 Shared suite | Actual per-adapter collection and full passing suite, exact assertions | Revisit §§5–7, reproduce both adapter runs |
| G4 Compatibility | Independent provider and consumer checks plus direction table | Revisit §8, compare explicit V1 examples |
| G5 Negative control | At least one broken fake detected despite shape pass; paired defect defeats round trip | Reproduce §9 in disposable copies; restore |
| G6 Recovery/evidence | Actual setup/behavior classification, original full suite restored, resource ownership explained | Revisit §§10–11 and evidence template |
| G7 Independent implementation | At least two exercises completed without complete AI solution, explain code and tests | Repeat smallest exercise independently |
| G8 Defense and limitations | Answer all questions, defend exact type and state assertions, enumerate unresolved risks | Correct incorrect reasoning, repeat verification |

Pass only when all applicable gates have actual evidence and no unresolved required behavioral failure. If dependency, prerequisite or environment is unavailable, mark BLOCKED or NEEDS REWORK; do not silently omit the test or claim mastery. File creation and reading are not learning completion. Record actual observations and any remaining gaps.

## 17. Summary and subsequent learning progression

A contract defines a boundary's observable obligations. Protocols and schemas describe part of it; meaningful test oracles must also verify error semantics, state transitions, units and independently expected values. A shared behavioral suite can detect drift between a fake and a real local implementation without asserting their private internals. Deterministic fixtures make representative scenarios reproducible, but they must be reviewed and versioned, not blindly regenerated. Compatibility depends on direction and declared tolerance. A round trip can pass when both sides share a defect. Repeated green tests or passing shape checks cannot prove complete substitutability, security, concurrency correctness or durability.

After independently passing the mastery gates, the next scheduled lesson is `SC05-Runtime-Test-Matrices-CI-and-Failure-Triage/08-test-matrices-with-tox-and-nox.md` (category 63/69, module 11/17). It extends the local reproducible test architecture across declared interpreter/dependency/platform combinations. Do not change the original lesson numbering or substitute environment coverage for behavioral evidence. The module project and completion gate are later scheduled activities; await the appropriate instruction.

