# Idempotency and Repeatable Jobs

**Discipline:** 02-Python Programming & DSA  
**Stage:** 01-Programming & Computational Thinking  
**Category:** C05-Software Quality, Security and Production Engineering  
**Module:** 18-Production-Habits-for-Python-Programs  
**Subcategory:** SC03-Idempotency-Safe-Writes-Retries-and-Recovery  
**Lesson:** 18.04 — scheduled file 06/18; category position 40/69 in the generation schedule.  
**Baseline:** CPython 3.13, standard-library SQLite, pytest; local synthetic workloads.  
**Level:** Foundation to intermediate, with production-oriented design reasoning.

---

## 1. Purpose and learning outcomes

A Python job can produce the correct result when executed once and still be unsafe to operate. Consider a daily inventory import. It receives a batch specifying that seven units arrived. The job adds seven units to inventory, commits the change and then loses its response. An operator sees a failure and runs the job again. The same seven units are added again. The program's arithmetic is correct; its operational contract is wrong. A duplicate business effect is a different class of defect from an incorrect calculation.

In SC01 you learned to validate configuration and fail before acquiring operational resources. In SC02 you learned to distinguish a logical job from an execution attempt, and to observe the outcome of a particular run. Now we must make the intended business effect safe to repeat across separate processes and ordinary failures. A run ID and a successful log message are useful diagnostic evidence, but neither prevents duplicate changes.

By the end of this lesson you should independently be able to:

- Define idempotency relative to an intended state and an operation identity, and distinguish it from determinism, repeatability, reentrancy and exactly-once execution.
- Explain duplicate execution, duplicate delivery and duplicate side effects, including an uncertain outcome after a lost acknowledgement.
- Design stable job IDs, operation IDs and idempotency keys; select a namespace, payload comparison policy and retention period; distinguish logical identity from attempt identity.
- Design deterministic input normalization, detect key reuse with different intent, and explain the limitations of fingerprints.
- Use state-based processing, primary keys, transaction boundaries and persistent deduplication rather than process-local sets or success logs.
- Implement a transactional SQLite job that commits a marker and an inventory effect together, returns a replay result on the same key/payload, and rejects conflicting payloads.
- Verify state across connections and processes, inject failures between changes and before commit, recover without duplicates, and reason about a lost result after commit.
- Explain how retries, checkpoints, concurrent writers and separate external resources interact with the idempotency contract.
- Design bounded, secure, observable repeatable jobs and defend the scope and limitations of the implementation without AI assistance.

**Scope boundary:** This is application-level single-node reliability. We use a private, local SQLite database and one business effect per logical job. There is no remote API, payment, message broker, distributed transaction, file-report replacement, automatic retry loop or signal handler. Safe file publication is File 05; retry budgets are File 09; shutdown and partial-failure recovery are File 11. Module 19 owns concurrency in depth. Distributed exactly-once architecture, transactional outbox implementations and enterprise orchestration are later disciplines.

## 2. Prerequisites and study procedure

| Curriculum owner | Required knowledge | Readiness diagnostic |
|---|---|---|
| Computer Fundamentals | Process memory, filesystem persistence, exit status | Explain why a set created in one Python process is not available to another. |
| M02, M04, M06 | Types, functions, exceptions and context managers | Explain why `True` must be rejected by a validator for exact integer quantities; explain `finally`. |
| M07 | CLI, JSON, standard streams and file paths | Parse two arguments and produce a JSON result on stdout. |
| M09 | Independent oracles, pytest, tmp_path, regression tests | Write a test that checks state after a raised exception, not merely the exception. |
| M10–11, M16 | Frozen dataclasses, annotations and separation of concerns | Distinguish a typed request from validation of a request; explain injection of a test-only callback. |
| M14.11, M14.20 | SQLite connection, parameter binding, commit and rollback | Create two tables in a scratch DB, insert into both in one transaction, roll back and inspect from another connection. |
| M14.12 | Hash functions and identifiers | Explain why SHA-256 of the payload is not necessarily a logical operation ID. |
| M17.03, .09, .11 | Trusted local paths, parameterized SQL, safe diagnostics | Identify the trust assumptions of a private lab directory and name values that must never be logged. |
| M18.01, .03, .12, .02, .10 | Validated startup, exit status, safe logging, correlation and metrics | Explain the difference between attempt count and committed effect count. |

If the SQLite diagnostic is difficult, revise M14 before continuing. Do not learn transaction syntax by copying an implementation without understanding where the transaction begins and ends. Study the contract first, calculate expected states by hand, implement the unsafe specimen, run the corrected lab, execute negative tests, then attempt independent exercises and the mini-project. Plan roughly 3–5 hours for the lesson and additional independent practice as needed; this is a suggested workload, not a mastery guarantee.

Use a new private practice directory containing only synthetic data. Never point the examples at a real inventory, payment database, shared writable directory, or business API. Do not delete a database or its journal files to recover a failed operation. Keep learner-created code separate from curriculum Markdown. All commands and outputs below are lab instructions or expected observations unless explicitly collected by you during execution.

## 3. Idempotency from first principles

### 3.1 What is an operation and what is an effect?

An operation is an intended action such as recording one delivery. An execution attempt is one invocation that tries to perform it. A side effect is a change outside a function's local computation: inserting a database row, changing a balance, writing an artifact, publishing a message or making a request that changes remote state. A business effect is the particular change that the application promises to make. One attempt can cause several effects. An idempotency claim is meaningless until you state which of those effects are in scope.

For this lesson, recording a delivery creates exactly one inventory receipt per accepted logical job. The total received is derived from the sum of committed receipt quantities. The application does not increment a separate inventory counter, email a supplier or publish a file in the same operation. That narrow scope lets us reason about the complete business state within one database.

### 3.2 Formal reasoning without advanced mathematics

Let S represent the relevant committed application state and F represent an operation with a fixed identity and validated payload. We call F idempotent with respect to this state if applying it to its successful result again leaves the same intended state:

```text
F(F(S)) = F(S)
```

This equation compares state, not necessarily responses, log timestamps or runtime durations. It assumes the same operation intent and a state satisfying the operation's contract. It does not assert that different operations commute, or that retrying an old absolute assignment after a later legitimate update is harmless. A realistic system also defines how it behaves when the key exists with different parameters, when the record expires, and when an operation fails before producing a successful state.

For a synthetic inventory total initially 10:

| Operation | State after once | State after twice | Idempotent for this state? |
|---|---:|---:|---|
| Add seven (`x + 7`) | 17 | 24 | No |
| Set total to 17 (`x = 17`) | 17 | 17 | Yes, in isolation |
| Add receipt of 7 keyed by delivery D1 if absent | 17 | 17 | Yes, while D1 is retained and payload is the same |

For the first operation, F(F(10)) = (10 + 7) + 7 = 24. For the keyed receipt, the first execution adds 7; the second finds the committed D1 and adds nothing. If another legitimate receipt D2 also specifies 7, the expected total becomes 24: the same quantity does not imply the same operation. The real invariant is one committed receipt per valid logical key, not a constant inventory total forever.

### 3.3 Distinguish closely related concepts

| Concept | Question answered | Counterexample or limitation |
|---|---|---|
| Determinism | Do the same explicit inputs and relevant state produce the same result? | `x + 7` is deterministic but a second application changes state again. |
| Idempotency | Does repeating the same logical operation preserve its intended effect? | Replays may report `replayed` instead of `applied`; response bytes can differ. |
| Repeatability | Can the workflow be performed again under a documented contract and controlled inputs? | A repeatable benchmark or additive job may deliberately have a new result or effect each time. |
| Reproducibility | Can an independent run recreate an outcome from recorded inputs, versions and conditions? | Reproducible model inference does not prevent repeated API billing. |
| Reentrancy/concurrency safety | Can overlapping invocations operate correctly? | A sequentially idempotent check-then-insert can race with a second worker. |
| Exactly-once execution | Was the code invoked exactly once? | Two invocations may yield one committed receipt; code was invoked twice. |
| Deduplication | Are repeated representations of the same logical identity recognized? | Dropping all equal quantities would discard valid independent deliveries. |

These properties overlap but are not interchangeable. An idempotent operation can produce nondeterministic diagnostic data, such as a fresh run identifier. A deterministic job can be costly or destructive if replayed. Idempotency constrains the effect, not the amount of computation, transport deliveries or logging.

### 3.4 Why checking only output is inadequate

Imagine a function returns `{"ok": true}` every time it appends a receipt. Repeated calls return identical text. The persistent receipt count nevertheless grows. Conversely, our corrected application returns `applied` for the first execution and `replayed` for the second; the business state stays constant. A meaningful test reads the database after both calls and asserts the exact rows, totals and relationships, instead of comparing return strings or counting function calls alone.

The same principle applies to HTTP: repeating a method such as PUT or DELETE is intended to preserve the specified server-side effect when used according to its contract. Status codes can differ across attempts; incidental logging may occur on each attempt. POST is not inherently idempotent, but an application can define a keyed operation with safe replay semantics. No HTTP method name by itself makes an arbitrary third-party implementation or external side effect safe to retry.

## 4. Failure, duplicate execution and uncertainty

### 4.1 A realistic lost acknowledgement

```text
Caller                    Job                     Database
  | -- request D1, 7 -----> |                         |
  |                        | -- begin/write --------> |
  |                        | -- commit -------------> |
  |                        | <--- commit succeeds --- |
  |     result lost        |                         |
  | <------- X ------------|                         |
  | -- retry D1, 7 -------> | -- look up D1 ---------> |
  |                        | <--- D1 already exists - |
  | <------ replay --------|                         |
```

From the caller's perspective, a timeout or missing response can mean the request never arrived, the execution failed before committing, or the effect committed but the result was lost. The caller cannot generally distinguish those cases from the transport failure alone. A second request with a new logical ID would mean a new operation. Retaining the original identity allows the system to inspect committed state and decide whether it needs to apply the effect.

Other sources of duplicate execution include an operator rerunning a CLI, a scheduler triggering overlapping runs, a message redelivery, a worker restarting after incomplete progress, and retry policies at several layers. Treat duplicates as part of the contract, not as unusual input to ignore. The correct response depends on identity, payload, state and authorization, not merely on whether a request arrived twice.

### 4.2 Guided unsafe demonstration — duplicate append

Save this complete example as `unsafe_append.py` inside the disposable lab directory. It creates a fresh temporary database, inserts the same receipt twice and closes the connection. No personal files or persistent lab database are touched.

```python
# file: unsafe_append.py
from contextlib import closing
from pathlib import Path
import sqlite3
from tempfile import TemporaryDirectory


def main() -> None:
    with TemporaryDirectory() as folder:
        path = Path(folder) / 'unsafe.sqlite3'
        with closing(sqlite3.connect(path, autocommit=True)) as db:
            db.execute('CREATE TABLE receipts (quantity INTEGER NOT NULL)')
            for _ in range(2):
                db.execute('INSERT INTO receipts VALUES (?)', (7,))
                print('receipt recorded')
            count, total = db.execute(
                'SELECT COUNT(*), SUM(quantity) FROM receipts'
            ).fetchone()
            print(f'receipts={count} total={total}')


if __name__ == '__main__':
    main()
```

Run `python unsafe_append.py`. Expected output:

```text
receipt recorded
receipt recorded
receipts=2 total=14
```

The intended operation was one delivery of seven units. The observed total is double the intended value. Parameter binding prevents SQL values from being interpreted as SQL syntax, but does not provide deduplication. The table has no delivery identity; the database cannot distinguish a duplicate from a legitimate second delivery. A better schema and explicit application contract are required.

### 4.3 Why the obvious fixes fail

- **Process-local set:** `seen.add(job_id)` can suppress sequential calls within one process, but it disappears on restart and provides no shared transactional state. If you add the marker before writing and the write fails, the current process may suppress a needed retry.
- **Check and write in separate transactions:** Two workers can both observe absence. A unique key may protect a marker but not an earlier effect in another transaction. A duplicate-key error after an external effect has already happened does not undo that effect.
- **Mark done before applying:** A crash between marker and effect leaves a false success record; a replay can skip unfinished work.
- **Apply then mark done:** A crash between the two commits leaves an effect without a marker; a replay may repeat it.
- **Catch every IntegrityError and return success:** Constraints can reject malformed data, unrelated schema errors or different payloads. Verify the exact identity and intent, not a generic error category.
- **Replace an existing row:** `INSERT OR REPLACE` is not a universal deduplication strategy. Overwriting prior intent, changing timestamps or invoking additional database behavior can violate the original contract.

Both false suppression and repeated execution are costly. A robust design must prevent duplicate effects while still permitting an operation that never committed to be completed.

## 5. Identity, intent and deterministic payloads

### 5.1 Choose an identity before the first attempt

A logical job ID identifies a business unit of work: for example, an immutable delivery event identified by `daily-001`. An operation ID identifies a particular effect or sub-operation: a job involving many effects might require one ID per item and effect type. An idempotency key is the stable value used by a receiving component to recognize repeated requests under a documented namespace. In this lab all three coincide because each job has one effect. This is an explicit simplification.

| Identity | Lifetime | Example | Used for |
|---|---|---|---|
| Logical job ID | Across retries of the same job | `daily-001` | Receipt identity and reconciliation |
| Operation ID | Across attempts of one effect | `daily-001:receipt` (illustrative, not valid in the lab) | Distinguish multiple effects of one job |
| Idempotency key | Agreed deduplication scope/window | `daily-001` in the single-purpose lab | Unique persisted marker |
| Run/attempt ID | One execution | Internally generated UUID | Correlation, diagnostics and attempt metrics |
| Payload fingerprint | Same normalized content and schema | SHA-256 digest | Detect changed intent or inconsistent persisted metadata |

A client can generate a random UUID once and persist it alongside the original intent before any request is made. Generating a UUID on every retry defeats this purpose. A scheduler can derive a key from an immutable source batch ID plus the operation type and version, but should not derive it from a new current timestamp on each run. A business identifier must remain stable after a crash or scheduler restart. A batch date alone is insufficient if multiple legitimate deliveries can arrive on that date or corrections have different intent.

Define scope explicitly. The lab uses one private database for one operation type and no multiple users. A multi-tenant service would typically scope uniqueness by authenticated tenant, operation type and key; authorization is checked even on replay. A key is not a password, session token or proof of ownership. Even a syntactically valid key must not let one user read or suppress another user's action. Never use secret credentials or personal information as idempotency keys.

### 5.2 Same key, different payload

Suppose D1 originally records quantity 7. If D1 arrives with quantity 8, the system has evidence of incompatible intent, not a valid duplicate. Silently accepting the second payload loses information; replacing the original record changes business state; creating an extra receipt under the same key violates uniqueness. Our policy is to reject the request with a distinct `ConflictError`, preserve state and require operator review. A legitimate correction needs an explicitly defined correction operation and authorization; choosing a new key alone is not a valid way to bypass a conflict.

Two different keys with equal quantities represent two legitimate jobs. Hashing only the payload to choose the key would conflate them. A payload digest supplements an identity; it does not replace one. Conversely, using only a key and not comparing payload permits accidental reuse to appear successful.

### 5.3 Normalize before fingerprinting

A fingerprint is a fixed-size representation of bytes produced by a hash function. Cryptographic SHA-256 yields 32 bytes, usually displayed as 64 hexadecimal characters. It is not encryption, a signature or a secrecy mechanism. The space of possible inputs is larger than the digest space; equal digests are not mathematical proof of equal inputs. Here we also retain and compare the exact validated quantity, so a matching digest alone cannot classify a different quantity as replay.

Our input is deliberately small: an ASCII key of 1–40 characters, and an integer quantity between 0 and 100 inclusive. `True` and `False` are not accepted as integers. No floating values, implicit rounding, signed numbers, whitespace or leading-zero CLI spellings other than zero. Canonical payload bytes encode the schema and exact integer:

```text
{"quantity":7,"version":1}
```

Encoding uses UTF-8, sorted keys and compact separators. The version is included so future schema changes cannot silently redefine the meaning of stored digests. This is a local encoding contract for a tiny known schema, not a general canonical JSON specification. A larger application must choose whether ordering, Unicode normalization, units, default values and numeric precision are semantically significant. Do not blindly sort a list of transactions if their order matters. Persist the source version, stable dataset reference and relevant rules/model version if they determine intent; do not re-read mutable input and assume the same filename means the same batch.

A digest over small, guessable values can be brute-force compared against possible values. Avoid logging fingerprints of sensitive data as if they were anonymous. This lesson stores only synthetic quantities and versioned digests and logs neither payload nor digest in failure diagnostics.

### 5.4 Retention and expiry

The deduplication record must outlive the maximum interval over which a duplicate might legitimately arrive. If D1's marker is deleted but its receipt remains, a retry is no longer safely classifiable. If both are deleted, a replay can recreate an effect that business logic already accounted for. The lab retains markers and receipts together indefinitely; storage grows with distinct accepted keys. A deployed system needs documented retention, archival, late-arrival policy, backups and restore consistency. A finite TTL only guarantees deduplication within its defined window and assumptions; choose an appropriate response to expired or unknown IDs rather than silently retrying everything.

## 6. State-based processing, atomic transactions and concurrency

### 6.1 Persist a marker and its effect together

A transaction groups database changes into a unit of work. The relevant guarantee here is atomicity: both the marker and effect commit, or neither new row commits. Consistency is the application requirement that every committed marker has exactly one matching receipt and correct digest. Isolation controls how concurrent transactions interact. Durability depends on the database, journal/synchronization settings, filesystem and storage guarantees. We do not test power loss in this lab.

```text
Validated JobRequest(key, quantity)
        |
        v
BEGIN IMMEDIATE (reserve a write transaction)
        |
        v
Read marker + effect by key
   | absent           | same payload          | different payload / inconsistent state
   v                  v                       v
Insert marker      Return replay result      Raise specific error
Insert effect      (no new receipt)          (no business changes)
   |                  |                       |
   +---- COMMIT ------+                       +---- ROLLBACK
        |
        v
Publish result (separate from database commit)
```

The commit is the boundary at which the job's intended database state is accepted. The successful response is later. A response is not part of SQLite's transaction and can fail independently. Never claim that an output stream write and a database write constitute one transaction merely because they are in the same Python `try` block.

### 6.2 Schema design and invariants

| Table | Columns | Reason |
|---|---|---|
| `jobs` | `job_id` TEXT primary key, `digest` TEXT not null | One persisted marker per operation, fingerprint of normalized intent |
| `effects` | `job_id` TEXT primary key referencing `jobs`, `quantity` INTEGER not null in [0,100] | One receipt per marker and no new orphan effect when foreign keys are enabled |

A primary key prevents duplicate rows under its uniqueness constraint. Foreign keys prevent a child effect referencing a nonexistent parent when enabled on the writing connection. They do not by themselves enforce that a parent has a child. The application must insert both in the same transaction; replay uses a left join so a marker with missing effect does not become an invisible successful replay. SQLite's type affinity may coerce values, so SQL CHECK constraints are defense in depth rather than a replacement for exact application validation. Do not let unreviewed callers modify the database directly.

Invariants after a successful normal transaction:

1. For every committed job ID, there is exactly one effect row with that ID.
2. Every effect references one marker; both key sets are equal.
3. The marker digest matches the versioned payload of the committed quantity.
4. A replay does not change either table; a conflict or injected pre-commit exception does not change existing committed rows.
5. The business total is the sum of the quantities in `effects`, including zero-valued receipts. A zero receipt still has an identity and must not be mistaken for a missing row.

### 6.3 Concurrency and SQLite transaction mechanics

SQLite allows many readers but serializes writers to a database. `BEGIN IMMEDIATE` requests a write transaction before checking for the key, avoiding the unsafe read-absence/independent-write pattern. A second writer must wait, proceed after the first transaction ends, or fail when lock acquisition cannot complete. Once the first successful commit is visible, the second transaction with the same key reads the existing row and replays or conflicts. The unique keys are an additional invariant. A naive read outside the write transaction would not provide this reasoning. This design does not promise that all competing executions succeed; lock contention is an operational failure, not proof of duplicate work.

The lab explicitly sets `autocommit=True` on the Python SQLite connection (parameter introduced in Python 3.12), then issues SQL `BEGIN IMMEDIATE`, `COMMIT` and `ROLLBACK`. This uses explicit SQLite transaction control; Python `Connection.commit()` and `.rollback()` do not perform those operations when this mode is selected. `connection.in_transaction` reports whether a transaction is active. An alternative is the DB-API style `autocommit=False` with the connection's transaction methods and an appropriately designed concurrency policy; do not combine the two patterns casually. A connection context manager alone does not close the connection. We use `contextlib.closing` to close it, even on failure. We enable foreign keys before opening a transaction, not partway through it.

The connection's `timeout=1.0` specifies a bounded busy wait for locks, not a total job deadline. There is no automatic application retry. Keep the transaction short: do not call a slow external service or sleep while holding a write transaction. Each invocation owns its own connection. No sharing of connection objects across threads is required. An actual same-host contention test appears later, but this is not a throughput benchmark or proof for network filesystems, arbitrary concurrent processes or distributed systems.

### 6.4 Checkpoints and larger jobs

A checkpoint records verified progress, such as the last source item durably processed. It is not simply the number of records read. If a job processes item 1 and 2 but commits only item 1, advancing its checkpoint to 2 would lose work. If item 2 committed but the checkpoint still points to 1, a restart may redeliver item 2; its stable item identity and atomic effect/marker can prevent duplicates. A checkpoint and business effect that reside in different systems need explicit reconciliation.

For an ordered source with immutable version V1, a checkpoint might be `(source_id, version, next_offset)`. Advance it only after the corresponding effects commit, and do not assume an offset still identifies the same data if the source is mutable or reordered. Independent item IDs can be safer than a single contiguous checkpoint when processing out of order; they cost more storage. The mini-project introduces a bounded sequence of per-item jobs, not a distributed checkpoint protocol.

A single transaction for a whole batch offers all-or-nothing visibility but can hold locks longer, consume more journal space and require redoing more work after failure. A transaction per item gives partial progress and limits rollback scope, but requires explicit batch-completion rules and stable item identity. Do not describe an item-wise batch as all-or-nothing. File 11 will develop recovery sequencing further.

## 7. Guided implementation — transactional inventory receipt job

### 7.1 Define the contract before writing code

This lab extends the quantity-validation domain used in SC02 but introduces durable effects. It is a new standalone specimen, not a modification of the earlier read-only batch preview. The input is one logical delivery and one quantity. The effect is a receipt row; the total is a derived query. Use the same local database across repeated executions.

| ID | Behavioral requirement |
|---|---|
| R1 | Accept a key matching ASCII `[a-zA-Z0-9][a-zA-Z0-9_-]{0,39}` and an exact integer in [0,100]. Reject invalid CLI arguments before opening the database. |
| R2 | First valid use of a key commits one marker and one effect; report `applied` only after SQL COMMIT succeeds. |
| R3 | Same key and quantity returns `replayed`, preserves all existing rows, and does not invoke effect-writing hooks. |
| R4 | Same key with different valid quantity raises a conflict; no state change. Different keys with the same quantity are accepted independently. |
| R5 | Failure after marker insertion or effect insertion but before commit rolls back both new rows; replay after a controlled failure applies once. |
| R6 | A missing effect or inconsistent stored digest for the requested key is an operational state error, not a successful replay. |
| R7 | CLI exits 0 for applied/replayed, 2 for invalid input/conflict, 1 for handled operational failure; fixed diagnostics go to stderr, business result to stdout. |
| R8 | A response failure after commit does not undo the database; a repeated original request reports replay and leaves one effect. |
| R9 | Each connection enables FK enforcement and closes on exit; bounded busy wait, no automatic retry, no live network, no secrets. |

Preconditions: private directory owned by the learner, ordinary trusted local database file, compatible schema created by this lab, no concurrent external modifications that bypass the application. Existing incompatible schema is not migrated. Code outside the adapter is trusted; the `fault` callback is a controlled test seam, not a plugin or caller-supplied program. The schema checks are not authorization checks or a full tamper-detection mechanism. On failure a newly opened database file can exist even though no transaction committed; absence of a file is not the criterion for atomicity. Only invalid inputs rejected before database opening guarantee no newly created file in this lab.

### 7.2 Prepare the workspace

Use a new empty private folder, for example `idempotency-lab`. Create a Python 3.13 virtual environment according to M08. Activate it using your platform's documented command or directly invoke its Python executable. Install pytest using an approved package source and reviewed version; the implementation itself has no third-party dependency. Record Python, SQLite and pytest versions, and run from the lab directory. Do not install an unreviewed package just to run this example.

```text
idempotency-lab/
├── unsafe_append.py
├── receipt_job.py
├── inspect_receipts.py
└── test_receipt_job.py
```

After a valid run, SQLite creates `receipts.sqlite3` and may temporarily create database-managed journal files. Do not manually remove those while the database is active. The source code below uses `Path('receipts.sqlite3')` only in the CLI adapter; the application function accepts a trusted `Path` so tests can use isolated locations. The CLI never accepts an arbitrary database path from the command line.

### 7.3 Complete implementation

Save the following block as `receipt_job.py`. First predict what happens when an existing job with quantity zero is replayed. Then implement or type the code, checking every transaction boundary and failure branch.

```python
# file: receipt_job.py
from collections.abc import Callable, Iterator, Sequence
from contextlib import closing, contextmanager
from dataclasses import asdict, dataclass
import hashlib
import json
from pathlib import Path
import re
import sqlite3
import sys
from typing import Literal, TextIO


class ValidationError(ValueError):
    pass


class ConflictError(ValueError):
    pass


class StateError(RuntimeError):
    pass


KEY_PATTERN = re.compile(r'[a-zA-Z0-9][a-zA-Z0-9_-]{0,39}')
QUANTITY_PATTERN = re.compile(r'(?:0|[1-9][0-9]{0,2})')
DB_PATH = Path('receipts.sqlite3')
Stage = Literal['after_marker', 'after_effect']
Fault = Callable[[Stage], None]


def validate_quantity(quantity: object) -> None:
    if type(quantity) is not int or not 0 <= quantity <= 100:
        raise ValidationError('invalid_quantity')


@dataclass(frozen=True)
class JobRequest:
    job_id: str
    quantity: int

    def __post_init__(self) -> None:
        if (type(self.job_id) is not str
                or not 1 <= len(self.job_id) <= 40
                or KEY_PATTERN.fullmatch(self.job_id) is None):
            raise ValidationError('invalid_job_id')
        validate_quantity(self.quantity)


@dataclass(frozen=True)
class JobResult:
    job_id: str
    quantity: int
    outcome: Literal['applied', 'replayed']


def parse_args(argv: Sequence[str]) -> JobRequest:
    if len(argv) != 2:
        raise ValidationError('invalid_arguments')
    key, raw = argv
    if len(raw) > 3 or QUANTITY_PATTERN.fullmatch(raw) is None:
        raise ValidationError('invalid_quantity')
    return JobRequest(key, int(raw))


def payload_bytes(quantity: int) -> bytes:
    validate_quantity(quantity)
    return json.dumps(
        {'version': 1, 'quantity': quantity},
        sort_keys=True, separators=(',', ':'), allow_nan=False,
    ).encode('utf-8')


def fingerprint(quantity: int) -> str:
    return hashlib.sha256(payload_bytes(quantity)).hexdigest()


@contextmanager
def write_transaction(db: sqlite3.Connection) -> Iterator[None]:
    # Requires a connection with explicit SQL transaction control and no
    # transaction already active. A failed BEGIN must not roll back work
    # owned by a different caller.
    db.execute('BEGIN IMMEDIATE')
    try:
        yield
        db.execute('COMMIT')
    except BaseException:
        if db.in_transaction:
            db.execute('ROLLBACK')
        raise


def create_schema(db: sqlite3.Connection) -> None:
    # DDL is part of the caller-owned transaction. No executescript(),
    # no implicit transaction-boundary assumptions, and no migration.
    db.execute('''
        CREATE TABLE IF NOT EXISTS jobs (
            job_id TEXT NOT NULL PRIMARY KEY,
            digest TEXT NOT NULL CHECK(length(digest) = 64)
        )
    ''')
    db.execute('''
        CREATE TABLE IF NOT EXISTS effects (
            job_id TEXT NOT NULL PRIMARY KEY REFERENCES jobs(job_id),
            quantity INTEGER NOT NULL CHECK(
                typeof(quantity) = 'integer' AND quantity BETWEEN 0 AND 100
            )
        )
    ''')


def run_job(path: Path, request: JobRequest, *,
            fault: Fault | None = None) -> JobResult:
    if type(request) is not JobRequest:
        raise ValidationError('invalid_request')
    # Public construction validates the immutable request. The caller and
    # callback are trusted Python code, not hostile in-process plugins.
    digest = fingerprint(request.quantity)
    with closing(sqlite3.connect(path, autocommit=True, timeout=1.0)) as db:
        db.execute('PRAGMA foreign_keys = ON')
        if db.execute('PRAGMA foreign_keys').fetchone() != (1,):
            raise StateError('foreign_keys_unavailable')
        with write_transaction(db):
            create_schema(db)
            row = db.execute('''
                SELECT jobs.digest, effects.quantity
                FROM jobs LEFT JOIN effects USING (job_id)
                WHERE jobs.job_id = ?
            ''', (request.job_id,)).fetchone()
            if row is not None:
                old_digest, old_quantity = row
                if type(old_quantity) is not int or not 0 <= old_quantity <= 100:
                    raise StateError('inconsistent_effect')
                if old_digest != fingerprint(old_quantity):
                    raise StateError('inconsistent_digest')
                if old_quantity != request.quantity:
                    raise ConflictError('job_identity_conflict')
                result = JobResult(request.job_id, request.quantity, 'replayed')
            else:
                db.execute('INSERT INTO jobs(job_id, digest) VALUES (?, ?)',
                           (request.job_id, digest))
                if fault is not None:
                    fault('after_marker')
                db.execute('INSERT INTO effects(job_id, quantity) VALUES (?, ?)',
                           (request.job_id, request.quantity))
                if fault is not None:
                    fault('after_effect')
                result = JobResult(request.job_id, request.quantity, 'applied')
        # Reached only after successful COMMIT; closing still runs.
        return result


def main(argv: Sequence[str] | None = None, *,
         stdout: TextIO | None = None, stderr: TextIO | None = None) -> int:
    args = sys.argv[1:] if argv is None else argv
    out = sys.stdout if stdout is None else stdout
    err = sys.stderr if stderr is None else stderr
    try:
        request = parse_args(args)
        result = run_job(DB_PATH, request)
    except ValidationError:
        print('invalid_input: expected JOB_ID QUANTITY (0..100)', file=err)
        return 2
    except ConflictError:
        print('job_identity_conflict: reconcile original intent', file=err)
        return 2
    except (sqlite3.Error, OSError, StateError):
        print('database_failure: reconcile committed state', file=err)
        return 1
    try:
        print(json.dumps(asdict(result), sort_keys=True), file=out, flush=True)
    except (OSError, ValueError):
        print('result_delivery_failed: reconcile committed state', file=err)
        return 1
    return 0


if __name__ == '__main__':
    raise SystemExit(main())
```

### 7.4 Walk through every mechanism

`JobRequest` makes the application boundary explicit. Its annotations describe intended types, but `__post_init__` enforces them. The exact-type check rejects Boolean values, and the regular expression plus explicit length limit prevents unconstrained identity parsing. No raw input is included in validation messages. `frozen=True` prevents ordinary reassignment of the request attributes; it is not protection from malicious Python code. The data model contains only immutable scalar fields. `parse_args` enforces a narrow lexical grammar before converting the CLI string. The API accepts exact integer values; the CLI accepts canonical unsigned decimal spellings. The two contracts intentionally differ at their boundaries.

`payload_bytes` is a pure function from validated quantity to bytes. `fingerprint` creates a digest using the exact encoded bytes. The digest excludes the key because the key is already the namespace-specific identity in the `jobs` row. The version is part of the fingerprint. `JobResult` contains data about the completed operation, not a connection or mutable global state.

`write_transaction` is a generator-based context manager. On entering `with`, it runs the SQL BEGIN. At the `yield` it transfers control to the body. On normal exit it continues and executes COMMIT. If the body or COMMIT raises, the exception is delivered to the generator; active transaction state is checked, rollback is attempted, and the exception propagates. The broad `BaseException` catch exists solely for cleanup, including ordinary Python interruption, not to suppress failures. If rollback itself fails it may obscure the first error (exception chaining can help investigation); the connection is still closed by the outer context and the operator must reconcile the actual state. No Python handler can guarantee cleanup after every abrupt termination. The context manager is designed for a new transaction on a connection owned by the job, not nested transactions. A failed BEGIN occurs before the try block because the function has not acquired its transaction.

`create_schema` executes two fixed DDL statements using the caller's transaction. The first creates the marker table; the second creates the dependent effect table. On a new database the schema and first job commit together; failure on the first job may leave an empty database file without tables. `IF NOT EXISTS` is convenient for the lab; it does not verify that an existing schema has the right columns or constraints. A production schema must have explicit migrations, startup verification and controlled upgrade/restore policy.

In `run_job`, all SQL inputs use placeholders. The `LEFT JOIN` finds a marker even if its child row is absent, which allows us to reject an inconsistent state rather than attempt to insert another marker or report replay. The quantity zero is valid: we check for an actual row and exact type/range, not truthiness. A stored digest is checked against the stored quantity; then the stored quantity is compared exactly with the request. A consistent but different quantity causes `ConflictError`, while an inconsistent row causes `StateError`. This is a per-key consistency check under a trusted schema, not a full database audit or cryptographic authenticity check. An attacker with write access could change both quantity and digest coherently. Database permissions and integrity verification remain separate controls.

If no marker exists, insert it, call the optional controlled failure hook, insert the effect, call the hook again and construct the result. The hook can raise before either commit point. It never runs on replay. Do not pass arbitrary user-provided callbacks or implement remote effects in the hook. The return occurs outside the transaction context. Thus the successful result is not returned while the transaction is still uncommitted. The outer `closing` context releases the owned connection even if an error escapes.

`main` is the process boundary. Invalid input and conflicting intent share status 2 but have different stable diagnostics. Known database, storage and consistency errors map to 1. Unexpected programming errors are not silently converted into success. A JSON result is written after commit. If result delivery fails, the program returns 1 where it can report that failure; the database may already contain the intended receipt. Real streams can partially write before raising, and interpreter-level flushing or stderr failure can affect the final status. An operator must not treat status 1 as proof of rollback. No raw stack trace, key, path or payload is emitted by handled error paths. The result intentionally contains the synthetic job key and quantity; do not use secret or personal identifiers. The earlier logging and metrics adapter can wrap the job in future exercises; this CLI uses minimal fixed diagnostics rather than adding another logging framework.

### 7.5 Execute and dry-run the state transitions

In a fresh private directory with the saved code, run the following commands individually. They intentionally modify only the lab database. Expected stdout appears below; the conflict is on stderr.

```text
python receipt_job.py daily-001 7
{"job_id": "daily-001", "outcome": "applied", "quantity": 7}

python receipt_job.py daily-001 7
{"job_id": "daily-001", "outcome": "replayed", "quantity": 7}

python receipt_job.py daily-001 8
job_identity_conflict: reconcile original intent

python receipt_job.py daily-002 7
{"job_id": "daily-002", "outcome": "applied", "quantity": 7}

python receipt_job.py daily-003 0
{"job_id": "daily-003", "outcome": "applied", "quantity": 0}
```

Check the exit status immediately after each command (`echo $?` in Bash, `$LASTEXITCODE` in PowerShell, or `echo %ERRORLEVEL%` in cmd.exe). Expected sequence: 0, 0, 2, 0, 0. Status capture must be the next command; a later successful command overwrites it. If you already ran the lab in this directory, earlier keys may be present. Do not erase the database to make the expected output match. Use a new private directory or reason from the current state.

| Invocation | Marker count | Receipt count | Total | New effects |
|---|---:|---:|---:|---:|
| Initial empty state | 0 | 0 | 0 | 0 |
| daily-001, 7 | 1 | 1 | 7 | 1 |
| daily-001, 7 again | 1 | 1 | 7 | 0 |
| daily-001, 8 | 1 | 1 | 7 | 0 |
| daily-002, 7 | 2 | 2 | 14 | 1 |
| daily-003, 0 | 3 | 3 | 14 | 1 |

Verify these states using a separate connection. Save the following complete inspection tool as `inspect_receipts.py`. It assumes the guided run has already created the database and does not create or modify it. Do not point it at real business data. The fixed URI opens the local file read-only, so a missing file is an error rather than silently producing a new database.

```python
# file: inspect_receipts.py
from contextlib import closing
import sqlite3


def main() -> None:
    with closing(sqlite3.connect('file:receipts.sqlite3?mode=ro', uri=True,
                                 autocommit=True)) as db:
        markers = db.execute('SELECT COUNT(*) FROM jobs').fetchone()[0]
        effects, total = db.execute(
            'SELECT COUNT(*), COALESCE(SUM(quantity), 0) FROM effects'
        ).fetchone()
        print(f'markers={markers} effects={effects} total={total}')
        for row in db.execute('SELECT job_id, quantity FROM effects ORDER BY job_id'):
            print(row)


if __name__ == '__main__':
    main()
```

Expected output after the complete sequence in the table:

```text
markers=3 effects=3 total=14
('daily-001', 7)
('daily-002', 7)
('daily-003', 0)
```

The inspection uses two statements and a row query; assume no concurrent writers during inspection. If you need a consistent multi-query snapshot under concurrency, use an explicit read transaction. This inspection checks the displayed state but does not validate every digest or prove global database consistency. The tests next compare complete rows, not just counts. A count equality alone could hide two different key sets.

## 8. Automated testing and independent verification

### 8.1 Build the oracle first

Before reading the test code, write the expected rows after these sequences: same key/same quantity; same key/different quantity; distinct keys/same quantity; failure after marker; failure after effect; failure before first commit; lost result after commit. For each failure, determine whether the database should contain the new job and whether the next execution should apply or replay. Test expected exceptions or statuses in addition to persistent state. A fault injected after the effect but before commit must roll back both rows, not only the marker. A fresh connection is essential because a connection can see its own uncommitted data. A real child process is essential to show that deduplication survives process exit.

Save the following block as `test_receipt_job.py`. All write tests use pytest temporary directories. No external API or actual credentials are needed. The independent expected state uses direct SQL queries and hard-coded expectations, not a second call to the job under test as its own oracle.

```python
# file: test_receipt_job.py
from concurrent.futures import ThreadPoolExecutor
from contextlib import closing
import hashlib
from io import StringIO
import json
from pathlib import Path
import sqlite3
import subprocess
import sys
from threading import Barrier

import pytest
import receipt_job as app


@pytest.fixture
def path(tmp_path):
    return tmp_path / 'receipts.sqlite3'


def state(path):
    with closing(sqlite3.connect(path, autocommit=True)) as db:
        return (
            db.execute('SELECT job_id, digest FROM jobs ORDER BY job_id').fetchall(),
            db.execute('SELECT job_id, quantity FROM effects ORDER BY job_id').fetchall(),
        )


def expected_marker(key, quantity):
    # Independent literal encoding oracle, not app.fingerprint().
    raw = ('{"quantity":' + str(quantity) + ',"version":1}').encode('ascii')
    return (key, hashlib.sha256(raw).hexdigest())


@pytest.mark.parametrize('quantity', [0, 1, 7, 99, 100])
def test_quantity_boundaries(path, quantity):
    req = app.JobRequest('D1', quantity)
    assert app.run_job(path, req).outcome == 'applied'
    assert app.run_job(path, req).outcome == 'replayed'
    assert state(path) == ([expected_marker('D1', quantity)], [('D1', quantity)])


@pytest.mark.parametrize('quantity', [-1, 101, True, False, 7.0, '7', None])
def test_invalid_api_quantity(quantity):
    with pytest.raises(app.ValidationError, match='invalid_quantity'):
        app.JobRequest('D1', quantity)


@pytest.mark.parametrize('key', ['', '-bad', 'a.b', 'a b', 'a\nb', 'é', 'a'*41, 123, None])
def test_invalid_key(key):
    with pytest.raises(app.ValidationError, match='invalid_job_id'):
        app.JobRequest(key, 7)


def test_max_key_length(path):
    req = app.JobRequest('A'*40, 7)
    assert app.run_job(path, req).outcome == 'applied'
    assert state(path)[1] == [('A'*40, 7)]


@pytest.mark.parametrize('raw', ['-1', '101', '07', ' 7', '+7', '7.0', '７', '', '1000'])
def test_invalid_cli_quantity(raw):
    with pytest.raises(app.ValidationError):
        app.parse_args(['D1', raw])


def test_fingerprint_canonical():
    assert app.payload_bytes(7) == b'{"quantity":7,"version":1}'
    assert app.fingerprint(7) == expected_marker('D1', 7)[1]
    assert app.fingerprint(7) != app.fingerprint(8)
    assert len(app.fingerprint(7)) == 64


def test_conflict_preserves_original(path):
    app.run_job(path, app.JobRequest('D1', 7))
    with pytest.raises(app.ConflictError, match='job_identity_conflict'):
        app.run_job(path, app.JobRequest('D1', 8))
    assert state(path) == ([expected_marker('D1', 7)], [('D1', 7)])


def test_distinct_keys_same_payload(path):
    for key in ('D1', 'D2'):
        assert app.run_job(path, app.JobRequest(key, 7)).outcome == 'applied'
    assert state(path) == (
        [expected_marker('D1', 7), expected_marker('D2', 7)],
        [('D1', 7), ('D2', 7)],
    )


def test_replay_does_not_run_hooks(path):
    seen = []
    req = app.JobRequest('D1', 0)
    app.run_job(path, req, fault=seen.append)
    assert seen == ['after_marker', 'after_effect']
    seen.clear()
    assert app.run_job(path, req, fault=seen.append).outcome == 'replayed'
    assert seen == []
    assert state(path)[1] == [('D1', 0)]


class InjectedFailure(RuntimeError):
    pass


@pytest.mark.parametrize('failure_stage', ['after_marker', 'after_effect'])
def test_rollback_then_recovery(path, failure_stage):
    app.run_job(path, app.JobRequest('seed', 4))
    expected_before = ([expected_marker('seed', 4)], [('seed', 4)])
    seen = []

    def fail(stage):
        seen.append(stage)
        if stage == failure_stage:
            raise InjectedFailure(stage)

    req = app.JobRequest('D1', 7)
    with pytest.raises(InjectedFailure, match=failure_stage):
        app.run_job(path, req, fault=fail)
    assert seen[-1] == failure_stage
    assert state(path) == expected_before
    assert app.run_job(path, req).outcome == 'applied'
    assert app.run_job(path, req).outcome == 'replayed'
    assert state(path) == (
        [expected_marker('D1', 7), expected_marker('seed', 4)],
        [('D1', 7), ('seed', 4)],
    )


def test_interrupt_rolls_back(path):
    app.run_job(path, app.JobRequest('seed', 4))

    def interrupt(stage):
        if stage == 'after_effect':
            raise KeyboardInterrupt

    with pytest.raises(KeyboardInterrupt):
        app.run_job(path, app.JobRequest('D1', 7), fault=interrupt)
    assert state(path) == ([expected_marker('seed', 4)], [('seed', 4)])
    assert app.run_job(path, app.JobRequest('D1', 7)).outcome == 'applied'


def test_first_transaction_failure(path):
    def fail(stage):
        if stage == 'after_effect':
            raise InjectedFailure(stage)
    with pytest.raises(InjectedFailure):
        app.run_job(path, app.JobRequest('D1', 7), fault=fail)
    # Database file may exist, but even the schema DDL did not commit.
    assert path.is_file()
    with closing(sqlite3.connect(path, autocommit=True)) as db:
        tables = db.execute(
            "SELECT name FROM sqlite_master WHERE type='table'"
        ).fetchall()
        assert tables == []
    assert app.run_job(path, app.JobRequest('D1', 7)).outcome == 'applied'
    assert state(path)[1] == [('D1', 7)]


def test_invalid_request_type_does_not_open_db(path):
    with pytest.raises(app.ValidationError):
        app.run_job(path, {'job_id': 'D1', 'quantity': 7})
    assert not path.exists()


@pytest.mark.parametrize('corruption', ['missing_effect', 'digest'])
def test_inconsistent_state_rejected(path, corruption):
    req = app.JobRequest('D1', 7)
    app.run_job(path, req)
    # Intentional local test-only corruption, never a recovery procedure.
    with closing(sqlite3.connect(path, autocommit=True)) as db:
        if corruption == 'missing_effect':
            db.execute('DELETE FROM effects WHERE job_id = ?', ('D1',))
        else:
            db.execute('UPDATE jobs SET digest=? WHERE job_id=?', ('0'*64, 'D1'))
    before = state(path)
    with pytest.raises(app.StateError):
        app.run_job(path, req)
    assert state(path) == before


def test_database_constraints(path):
    app.run_job(path, app.JobRequest('D1', 7))
    with closing(sqlite3.connect(path, autocommit=True)) as db:
        db.execute('PRAGMA foreign_keys=ON')
        assert db.execute('PRAGMA foreign_keys').fetchone() == (1,)
        with pytest.raises(sqlite3.IntegrityError):
            db.execute('INSERT INTO effects VALUES (?, ?)', ('D1', 8))
        with pytest.raises(sqlite3.IntegrityError):
            db.execute('INSERT INTO effects VALUES (?, ?)', ('orphan', 8))
        with pytest.raises(sqlite3.IntegrityError):
            db.execute('UPDATE effects SET quantity=101 WHERE job_id=?', ('D1',))
    assert state(path) == ([expected_marker('D1', 7)], [('D1', 7)])


def test_lock_contention_is_failure_not_duplicate(path):
    app.run_job(path, app.JobRequest('D1', 7))
    with closing(sqlite3.connect(path, autocommit=True)) as owner:
        owner.execute('BEGIN IMMEDIATE')
        try:
            with pytest.raises(sqlite3.OperationalError) as info:
                app.run_job(path, app.JobRequest('D2', 9))
            assert info.value.sqlite_errorcode == sqlite3.SQLITE_BUSY
        finally:
            owner.execute('ROLLBACK')
    assert state(path)[1] == [('D1', 7)]
    assert app.run_job(path, app.JobRequest('D2', 9)).outcome == 'applied'
    assert state(path)[1] == [('D1', 7), ('D2', 9)]


def test_commit_busy_rolls_back(path):
    app.run_job(path, app.JobRequest('D1', 7))
    reached = []
    # Force rollback-journal mode for this controlled test only.
    with closing(sqlite3.connect(path, autocommit=True)) as reader:
        assert reader.execute('PRAGMA journal_mode=DELETE').fetchone() == ('delete',)
        reader.execute('BEGIN')
        try:
            assert reader.execute('SELECT quantity FROM effects').fetchall() == [(7,)]
            with pytest.raises(sqlite3.OperationalError) as info:
                app.run_job(path, app.JobRequest('D2', 9), fault=reached.append)
            assert info.value.sqlite_errorcode == sqlite3.SQLITE_BUSY
            # Both inserts ran; the held read lock prevents final commit.
            assert reached == ['after_marker', 'after_effect']
        finally:
            reader.execute('ROLLBACK')
    assert state(path) == ([expected_marker('D1', 7)], [('D1', 7)])
    assert app.run_job(path, app.JobRequest('D2', 9)).outcome == 'applied'
    assert state(path)[1] == [('D1', 7), ('D2', 9)]


def test_two_local_writers(path):
    app.run_job(path, app.JobRequest('seed', 0))
    barrier = Barrier(2, timeout=5)

    def worker():
        barrier.wait()
        try:
            return app.run_job(path, app.JobRequest('D1', 7)).outcome
        except sqlite3.OperationalError as error:
            # Busy is permitted by the contract, other failures are not.
            if error.sqlite_errorcode == sqlite3.SQLITE_BUSY:
                return 'busy'
            raise

    with ThreadPoolExecutor(max_workers=2) as pool:
        first, second = pool.submit(worker), pool.submit(worker)
        outcomes = sorted([first.result(timeout=10), second.result(timeout=10)])
    assert outcomes in (['applied', 'replayed'], ['applied', 'busy'])
    assert state(path) == (
        [expected_marker('D1', 7), expected_marker('seed', 0)],
        [('D1', 7), ('seed', 0)],
    )
    assert app.run_job(path, app.JobRequest('D1', 7)).outcome == 'replayed'


def child(folder, *args, optimized=False):
    program = Path(app.__file__).resolve()
    flags = ['-O'] if optimized else []
    return subprocess.run(
        [sys.executable, *flags, str(program), *args], cwd=folder,
        capture_output=True, text=True, timeout=10, check=False,
    )


def test_cli_across_processes(tmp_path, path):
    first = child(tmp_path, 'D1', '7')
    replay = child(tmp_path, 'D1', '7')
    conflict = child(tmp_path, 'D1', '8')
    assert (first.returncode, replay.returncode, conflict.returncode) == (0, 0, 2)
    assert json.loads(first.stdout) == {'job_id': 'D1', 'quantity': 7, 'outcome': 'applied'}
    assert json.loads(replay.stdout) == {'job_id': 'D1', 'quantity': 7, 'outcome': 'replayed'}
    assert first.stderr == replay.stderr == conflict.stdout == ''
    assert conflict.stderr.strip() == 'job_identity_conflict: reconcile original intent'
    assert state(path) == ([expected_marker('D1', 7)], [('D1', 7)])


@pytest.mark.parametrize('args', [(), ('D1',), ('D1', '7', 'extra'),
                                  ('SYNTHETIC SENTINEL', '7'), ('D1', '101')])
def test_cli_invalid_no_db(tmp_path, path, args):
    proc = child(tmp_path, *args)
    assert proc.returncode == 2 and proc.stdout == ''
    assert proc.stderr.strip() == 'invalid_input: expected JOB_ID QUANTITY (0..100)'
    assert 'SYNTHETIC SENTINEL' not in proc.stderr
    assert not path.exists()


def test_cli_optimized_validation(tmp_path, path):
    proc = child(tmp_path, 'D1', '101', optimized=True)
    assert proc.returncode == 2 and not path.exists()


def test_cli_operational_error(tmp_path, path):
    path.mkdir()  # Controlled wrong file type; no permission assumptions.
    proc = child(tmp_path, 'D1', '7')
    assert proc.returncode == 1 and proc.stdout == ''
    assert proc.stderr.strip() == 'database_failure: reconcile committed state'
    assert path.is_dir()


@pytest.mark.parametrize('failure_phase', ['write', 'flush'])
def test_output_failure_after_commit(tmp_path, path, monkeypatch, failure_phase):
    monkeypatch.chdir(tmp_path)

    class BrokenSink(StringIO):
        def write(self, text):
            if failure_phase == 'write':
                raise OSError('SYNTHETIC-SENTINEL')
            return super().write(text)

        def flush(self):
            if failure_phase == 'flush':
                raise OSError('SYNTHETIC-SENTINEL')
            return super().flush()

    err = StringIO()
    broken = BrokenSink()
    assert app.main(['D1', '7'], stdout=broken, stderr=err) == 1
    if failure_phase == 'flush':
        assert json.loads(broken.getvalue())['outcome'] == 'applied'
    else:
        assert broken.getvalue() == ''
    assert err.getvalue().strip() == 'result_delivery_failed: reconcile committed state'
    assert 'SYNTHETIC-SENTINEL' not in err.getvalue()
    assert state(path) == ([expected_marker('D1', 7)], [('D1', 7)])
    out, err = StringIO(), StringIO()
    assert app.main(['D1', '7'], stdout=out, stderr=err) == 0
    assert json.loads(out.getvalue())['outcome'] == 'replayed'
    assert err.getvalue() == ''
    assert state(path) == ([expected_marker('D1', 7)], [('D1', 7)])
```

### 8.2 Execute and interpret

Run these commands from the lab directory using the same Python interpreter:

```bash
python -m pytest --collect-only -q
python -m pytest -q
python -m pytest -q test_receipt_job.py::test_rollback_then_recovery
python -m pytest -q test_receipt_job.py::test_output_failure_after_commit
```

Read the collected node IDs. Parametrized cases are distinct tests; the expected collection for this specimen is 56 cases (check the actual output rather than relying on this count after modifications). A passed suite exercises selected normal, boundary and failure paths; it does not certify every possible disk, process, security or concurrent failure. A targeted failed test must have failed at the intended behavioral assertion; a missing dependency, import error or no tests collected is not valid negative-control evidence.

The commit-busy test explicitly selects rollback-journal mode on its private database and holds a read transaction while the writer reaches both inserts. The held read lock prevents the writer from completing the commit; the test checks the busy error, the reached hook stages, rollback and later recovery. This does not describe all commit errors or WAL-mode behavior. The interruption test raises a controlled Python `KeyboardInterrupt` inside the transaction; it is not an actual OS signal or hard-kill experiment. The sink tests cover both write and flush exceptions, including a case in which result bytes are already present despite a failed flush.

The busy-lock test acquires a real write transaction using a second connection. It holds the lock while the job attempts to write, then releases it and checks that the new effect is absent. It is intentionally bounded by the busy wait, not an accurate latency benchmark. The two-writer test gives two threads independent connections and uses a barrier to start contenders; either one applies and the other replays, or one applies and the other encounters busy. Its assertion checks the exact committed state. It does not guarantee all possible interleavings or thread scheduling. The 10-second future timeouts bound waiting for each result; the executor's context manager may wait for worker termination, so this is not a general hard cancellation mechanism. If the test fails for an unexpected reason, record the failure rather than weakening the assertion. Real subprocess tests launch the same interpreter, with separate working directories and a timeout; no shell is invoked.

### 8.3 Prove that the tests detect a defect

Make a disposable copy of the lab code, leaving the reference file unchanged. In the copy only, remove the conflict rejection by replacing `if old_quantity != request.quantity:` with `if False:`. Keep the existing tests unchanged. Run the conflict test. It should fail because the changed payload is incorrectly accepted. A passing test after this mutation is a sign that your oracle is weak. Restore the original implementation, rerun the targeted test and the entire suite. Save the failing assertion, the source diff and the restored test result. This is a deliberate negative control, not an automated mutation score. Never leave the defective code in your normal lab directory. Try a second independent mutation later: move the marker insert into a separate committed transaction on paper first, and predict which fault test would expose the false marker.

## 9. Failure recovery, troubleshooting and operational reasoning

### 9.1 Failure timeline and recovery matrix

| Failure point | Committed new receipt? | Correct operator behavior |
|---|---|---|
| Invalid key/quantity before connection | No | Correct input; no database access occurred. |
| Unable to open DB or acquire write lock | No effect by that failed acquisition | Fix environment or wait for a known owner; retry original intent only after checking applicable failure policy. |
| After inserting marker, before inserting effect | No after successful rollback | Verify both tables, retry original key/payload. |
| After inserting effect, before commit | No after successful rollback | Verify both tables, retry original key/payload. |
| COMMIT raises | Do not infer outcome from error alone | Close/reopen, reconcile persisted rows; preserve original identity. |
| After successful COMMIT, result lost | Yes | Replay same key and quantity; do not generate a new job ID. |
| Conflict on reused key | Original effect remains | Compare source intent; escalate correction or identity issue. |
| Missing effect or inconsistent digest | State cannot be trusted | Stop normal replay, inspect backups/schema and escalate; do not delete marker to force success. |

An ordinary injected Python exception plus successful rollback proves a particular controlled case. A killed process, power loss, disk corruption or failed rollback is different. SQLite's transactional mechanisms are designed to preserve atomicity under documented conditions, but a local passing test cannot prove survival of every filesystem, hardware or configuration failure. Do not invent a crash-safe guarantee. In a live system an ambiguous commit should be reconciled through an authoritative consistent read and a documented recovery procedure. Never reset a marker just because the caller did not observe a response.

### 9.2 Systematic debugging procedure

1. Capture the logical key (safe synthetic ID), intended payload/version, attempt ID, exit status and sanitized reason. Keep a separate attempt count; don't infer committed effects from attempt count.
2. Establish whether the failure happened before validation, inside the database transaction or during response publication. Logs can indicate a phase but may themselves be lost.
3. Reproduce with a new private database and one key. Use the fault callback at the phase indicated; do not simulate power failure by tampering with the operating system or real databases.
4. Query the persisted state from another connection. Verify key sets, quantity and digest, not only total. Compare against hand-computed expected rows.
5. Check which transaction owns every write. If a marker and effect appear separately, identify the first unexpected commit. If the same key yields two effects, inspect uniqueness, namespace and concurrent writes.
6. Form a falsifiable hypothesis. Example: a fresh key is being generated on each attempt. Evidence: two different keys for one source identity. Correction: persist a stable key before execution, not after. Re-run negative and positive tests with the same oracle.
7. Verify the original fault, nearby boundaries, independent holdout case and full suite. Record residual risk. Do not manually rewrite state to make a test pass.

### 9.3 Retry decisions

| Condition | Retry the same operation automatically? |
|---|---|
| Invalid request | No; correction is needed. |
| Different intent with existing key | No; reconcile conflict. |
| Inconsistent persisted state | No; investigate integrity. |
| Temporary contention | Possibly, with a bounded retry policy and the same logical identity. |
| Unknown outcome after lost acknowledgement | Reconcile or use the documented idempotent replay path, preserving original key and payload. |
| Permanent storage or authorization error | Not blindly; remediate underlying cause. |

Retries improve availability only when the operation contract and failure classification permit them. Repeating a request still costs CPU, lock time, transport and possibly third-party charges even if no duplicate business effect commits. Retry limits, backoff, jitter and deadlines will be implemented in File 09. This lesson deliberately returns failures rather than looping.

### 9.4 Observability and accounting

Use the earlier lessons' structured event schema to distinguish `attempt_started`, `job_applied`, `job_replayed`, `job_conflict` and `job_failed`. The logical key correlates related attempts (only where safe), and a fresh run ID identifies each attempt. Do not label metrics with individual keys or digests. Use bounded outcomes as labels. A replay is a successful response but not a new receipt. A job whose result could not be delivered may have committed; keep business counts derived from the authoritative state rather than relying on best-effort log or metric delivery. Never treat a missing terminal event as proof the work did not happen.

Illustrative reconciliation: seven attempts consist of three applications, two successful replays, one conflict and one failure before commit. Successful responses = 5, success ratio = 5/7 ≈ 71.43%, committed new effects = 3. If quantities are 7, 7 and 0, total received is 14, not 21; there are three distinct receipts, one of which is zero. If the last failure actually occurred after a fourth commit, the response-based ratio remains 5/7, but the authoritative effect count becomes 4 (assuming that commit had a new key). Never calculate business effects from response counters alone. A rate requires a time window and denominator; a count is not a rate.

## 10. Security, design trade-offs and limitations

### 10.1 Threat model for the lab

Assets: integrity of receipt quantities, stable identity and marker/effect consistency, and the private database file. Entry points: CLI input, trusted Python function parameters, SQLite storage, the result stream and trusted test hook. The application boundary validates shape and range; fixed paths and parameter binding limit untrusted input's influence on the filesystem and SQL grammar. An untrusted caller cannot select arbitrary SQL or paths via this CLI. The process is not an authorization boundary for hostile code already running within it. Use an isolated account and directory; never reuse a writable directory shared with untrusted users.

| Risk | Control | Verification / residual risk |
|---|---|---|
| Duplicate business effect | Durable identity + atomic marker/effect + uniqueness | Replay and rollback tests; only covers this DB and operation. |
| Reused key with changed intent | Exact quantity comparison and digest consistency | Conflict and corruption tests; no authenticating of external callers. |
| SQL injection | Fixed SQL and parameter binding | Narrow key grammar and review; not a substitute for database permissions. |
| Malformed or excessive input | Bounded key and decimal grammar; exact integer range | Boundary tests; OS/process command-line resource limits are separate. |
| Sensitive-data leakage | Fixed handled diagnostics; synthetic IDs; no dumps | Sentinel tests for handled input/output failure; unexpected exceptions and caller behavior remain distinct surfaces. |
| Storage or schema manipulation | Private trusted path; constraints; per-key consistency check | Controlled corruption test; not adversarial tamper protection, full migration validation or hostile symlink defense. |
| Lock contention | Short write transaction, per-connection timeout, no retry loop | Busy-lock and two-writer tests; not end-to-end deadline or fairness guarantee. |
| Lost acknowledgement | Same key replay from durable state | Controlled sink failure; no transport or power-loss proof. |

Access permissions, credential management and encryption of storage are environment decisions beyond this local specimen. The database may contain sensitive data in a real system, including journal and backup copies. Avoid copying or logging those files. Retention must account for privacy, auditing, storage costs and replay requirements. Do not solve confidentiality by hashing a small payload; use authorized access and appropriate security controls.

### 10.2 Design trade-offs and resource reasoning

One database transaction with indexed primary-key lookup performs a bounded number of SQL statements. For N committed keys, indexed search and insertion generally have B-tree logarithmic lookup/update characteristics rather than a linear scan of every prior job; actual cost depends on pages, caching, contention, journal work and storage. Each successful distinct job grows the marker and effect tables, so persistent space is O(N) for fixed-size rows, excluding database overhead and journal allocation. Replaying does not grow the business tables. The payload here is constant-sized, so canonical encoding and hashing cost are bounded; for B bytes in a larger payload, hashing is O(B), and materializing the entire representation uses O(B) memory. The database engine may allocate caches and journal pages; the Python request size alone is not a memory benchmark. `COUNT`/`SUM` inspection can scan many rows and should not be inserted into every hot request. Measure before optimizing in File 06.

| Alternative | Useful when | Trade-off |
|---|---|---|
| Stateless pure recomputation | No durable effect and inputs/version are stable | Repeated compute and external reads may still cost money. |
| Absolute state update | Desired state is authoritative and version/concurrency rules are clear | Stale retries can overwrite newer legitimate state without version checks. |
| Unique effect row only | Effect itself fully represents the identity, payload and receipt | Simpler schema; no need for redundant marker if the single row suffices. |
| Marker plus effect in one transaction | Multiple local rows or separate operation metadata need one commit | More schema and consistency invariants; useful for this lesson and capstone. |
| Batch transaction | All-or-nothing semantics required and workload fits bounds | Long locks and larger redo/rollback scope. |
| Item-wise transaction | Partial progress is acceptable and each item has stable identity | Requires explicit completion and checkpoint semantics. |

The marker/effect split is a deliberate teaching design, not a rule that all production jobs must use two tables. The simplest schema that satisfies the business contract is preferable. A key should be stored durably, but do not use a global mutex or unbounded in-memory set as a substitute for database constraints. Test under intended storage and concurrency conditions before making performance claims.

### 10.3 What local atomicity cannot cover

Suppose the job commits a receipt and then publishes `report.json`. SQLite and that file do not share a transaction. If the report write fails after commit, a replay should regenerate a derived report from the database rather than add another receipt. The safe replacement of the report is the next lesson. It has its own atomicity and durability caveats. Similarly, a local marker cannot make sending email, charging a payment or calling a remote model API atomic with the local database. A remote service may have its own idempotency-key contract or queryable receipts; one must use those mechanisms and reconcile their outcomes. An outbox is a later design in which intended outgoing work is recorded with the local transaction and dispatched separately; its receiver still needs duplicate handling. Do not assume an outbox alone provides exactly-once external execution. Never experiment with real payments or paid API calls to test this concept.

## 11. Applications across engineering disciplines

| Discipline | Example | Correct identity and effect reasoning |
|---|---|---|
| Software/backend engineering | Order creation API | Client-provided operation key scoped to an authorized customer and endpoint; reject conflicting request bodies. |
| Data engineering | Batch import from immutable partition | Persist source/batch version and item keys; replay the same items without duplicate rows; separate checkpoints from read positions. |
| DevOps/SRE | Reconciliation job for desired state | Read actual state, converge to declared state, and use revision checks; avoid blindly repeating incremental changes. |
| ML engineering | Feature extraction or model evaluation | Version input dataset, feature rules and model configuration; distinguish recomputation of a metric from duplicate metric publication. |
| MLOps | Register a model artifact | Use an immutable artifact/version identity and compare metadata; don't create a second registry record for a retry. Artifact storage and registry are separate resources. |
| Generative AI | Submit a document embedding job | Include document/chunk version and embedding configuration in intended payload; prevent duplicate vector rows without confusing distinct documents. Provider billing may still recur. |
| Agent engineering | Execute a tool action | Assign an operation key at authorized intent creation, not at each agent retry; a new run ID must not cause the agent to repeat an irreversible action. |
| AI infrastructure | Schedule an inference or training workload | Persist logical submission ID and normalized resource requirements; track attempt costs separately; reconcile scheduler and billing outcomes. |

These are design applications, not validated implementations of those systems. Future disciplines own their platform-specific storage, service contracts, authorization, distributed coordination and observability. The transferable skill is identifying identity and effect boundaries before selecting a retry mechanism or technology.

## 12. Independent programming exercises

Attempt each without AI or copying the guided implementation wholesale. For every exercise submit a contract, hand-computed oracle, implementation, tests, failure evidence and a short trade-off explanation. Use only disposable files/databases, small synthetic inputs and bounded loops. Keep the guided code unchanged; create separate exercise directories. Hints are provided after the requirements; they are not complete solutions.

### Exercise 1 — Pure state update versus append (foundation)

Write two functions operating on a synthetic receipt state: one unconditionally appends `(key, quantity)`, and one returns a new state with the key inserted only when absent. The latter rejects changed quantity for an existing key and preserves the original input collection. No filesystem or database is needed. Start from empty state; apply D1=7 twice, D2=7 once, then D1=8. Require exact state after each attempt and original object contents unchanged. Include zero and Boolean invalid input. Explain why the pure implementation is not a persistent solution after restart and why returning the same state object is not required for idempotency.

**Hint after attempt:** represent logical identity separately from quantity, and use membership rather than truthiness to distinguish zero from absence.

### Exercise 2 — Transactional correction of a defective job (intermediate)

In a disposable SQLite database, create a small implementation that commits a marker in one transaction and attempts the effect in another. Simulate a controlled exception immediately between commits. Show why a subsequent `seen` check wrongly reports success despite the missing effect. Write a failing regression using two tables, then refactor to one transaction. For the corrected version, failure after marker leaves both absent, successful retry applies once and a later replay changes nothing. Test that an already committed unrelated receipt survives rollback. Do not remove corrupted markers from a real DB; use a separate fresh fixture for each version.

**Hint:** the marker must not have an independently successful commit; test from a new connection, not through the same uncommitted connection. Preserve the failing test unchanged between defect and correction.

### Exercise 3 — Stable identity and payload versioning (intermediate)

Extend the pure request contract with `source_batch`, `item_id`, `quantity` and a fixed `unit='units'`. Choose a composite logical key (tuple or columns rather than ambiguous string concatenation) and versioned payload representation. Define whether two identical quantities from different source batches represent distinct effects. Reject unsupported units and changed quantity for an existing composite key. Use at most 10 items per test. Verify payload equivalence despite dictionary construction order, incompatible intent rejection and distinct key acceptance. Demonstrate why ambiguous concatenation such as `ab` + `c` versus `a` + `bc` is a poor identity encoding. Document a version migration strategy conceptually; do not delete existing markers.

**Hint:** derive key from stable source identity; compare normalized business fields, not an execution timestamp. No real secret hashes or external service access.

### Exercise 4 — Replay-safe operational accounting (challenge)

Wrap a disposable version of the job with the SC02 logging and metrics conventions. Count attempts, successful responses, applied responses, replay responses, conflicts and operational failures separately. Use a new run ID per invocation, a stable synthetic logical key and bounded outcome labels. Inject a local output failure after commit, then retry same intent. Verify with direct SQL that committed effect count is one despite one failed response and one successful replay. Provide exact hand-computed counter values and a reconciliation note; do not silently derive committed effect count from response-based applied counters. Prove that the event schema excludes the sentinel value and that metrics exclude high-cardinality job IDs.

**Hint:** an attempt can commit but fail to return a response. An authoritative business counter may need to come from committed state; a log emitted after commit is not atomic with that commit.

## 13. Mini-project — bounded replayable receipt batch

This is a learner project specification, not an executed implementation. It prepares the module capstone `Projects/01-idempotent-batch-job-with-runbook.md`. Build a small local runner for at most 20 synthetic records of the form `(stable_item_id, quantity)` under one immutable batch ID. Implement item-wise transactions with stable operation IDs, and make the distinction between partial progress and completed batch explicit. No report file replacement yet; publish a read-only summary of committed rows. File 05 will handle file publication. Do not implement automatic retries or distributed workers yet.

### Functional requirements

- Validate the entire bounded input's structure, duplicate item IDs and quantities before opening the operational database. Document input format and version. Reject invalid batches without effects. Use an 8 KiB maximum if accepting JSON from a file, a private fixed input path, and explicit parser/validation errors; do not read unbounded files.
- Use a namespace for `(batch_id, item_id)`; preserve the normalized intent of each item. Define an immutable manifest identity/payload policy so a rerun with a changed item list is detected instead of treated as a new completion of the old batch. If storing a manifest separately, clearly distinguish accepted manifest from completed batch. Never mark the entire batch done before all required items commit.
- Commit each item marker and receipt together. Reject same item key with changed intent. A replay must perform no new item effect. Keep original committed rows during a failure. Return status 2 for invalid input or conflict, 1 for handled operational failure and 0 only for a successfully completed batch response, with a documented machine-readable summary.
- Allow a controlled test failure after two of four items have committed but before the third commits. Use a deterministic failure hook in tests only. Reopen the database and rerun the same full batch. Items already committed replay; the other items apply. Do not use the last observed input offset as proof of committed progress.
- Track safe attempt-level observability using prior lessons, bounded event counts and no raw records in logs. Document the exact count of durable items, not just the count of processed messages. Do not implement a distributed exactly-once claim.

### Acceptance criteria

Use four records A=3, B=0, C=7, D=2. Their final total is 12. Independently verify all committed keys and quantities. For a failure after the second item's successful commit and before the third commit, two rows remain (total 3); rerun applies C and D and replays A and B; a subsequent replay leaves four rows and total 12. A changed payload for C, a removed item from an existing manifest, and a duplicate item ID in a new input batch must be rejected according to your explicit manifest contract without changing previously committed receipts. Another legitimate batch with the same item IDs must be independently accepted under its own namespace. Test invalid input on a fresh directory, a simulated post-commit response failure, and the maximum permitted batch count. Test conflict and partial progress after restarting a Python process, not just inside one invocation.

Suggested responsibilities: input/config loader, pure validation, identity/manifest model, SQLite adapter, job runner, CLI/diagnostics, tests and learner README. These are learner-created artifacts outside the original curriculum tree. Define whether the manifest itself is committed before items and how incomplete work is resumed; ensure the acceptance record and item state cannot be confused with a completed batch. Write a small operator guide: expected states, error categories, read-only reconciliation commands, escalation and safe retry procedure. Keep the database and journal files under the ownership of SQLite. Close resources and remove only your own temporary fixtures after evidence is captured.

### Independent defence

Show the transaction boundary for an item and explain why an accepted manifest is not a completion marker. Give a counterexample to your design if the manifest's retention is too short. Demonstrate failure and recovery with one reviewer-selected input variation, without AI. Explain what changes if the effect is an external API call rather than a local SQLite row. Do not proceed to implementing that external call in this lesson.

## 14. Knowledge assessment and answer guidance

Answer without references first, then use the brief guidance to check your reasoning. Revisit failed topics and repeat the practical diagnostic; do not use definitions alone as proof of mastery.

| Question | Answer guidance (review after attempting) |
|---|---|
| 1. Is a function adding 7 to a balance deterministic? Idempotent? | Deterministic relative to the same inputs; repeated state application adds 7 again, so not idempotent. |
| 2. Can responses differ while an operation is idempotent? | Yes. Compare intended effects, not bytes; `applied` and `replayed` are distinct responses. |
| 3. Why is identical stdout insufficient? | Duplicate receipts can exist even if output is constant. Inspect persisted state. |
| 4. Why not generate a UUID every time? | A new logical key means new intent; use fresh UUID for attempt correlation, stable key for operation. |
| 5. Why not hash quantity as the key? | Two valid deliveries may contain the same quantity; equal payload does not establish equal intent. |
| 6. What does a payload fingerprint establish? | A comparison aid for encoded intent, not confidentiality or absolute equality proof; compare exact data when feasible. |
| 7. What should happen on key reuse with different quantity? | Reject conflict, preserve original effect, reconcile authorized correction. |
| 8. Why not mark done before writing? | A crash can leave a false completion marker and suppress needed work. |
| 9. Why commit marker and effect together? | Either both changes commit or neither does; separate commits create ambiguity and inconsistency. |
| 10. Why must the test query a new connection? | The writer can see its own uncommitted changes; verify persisted committed state independently. |
| 11. Why use `BEGIN IMMEDIATE` before lookup? | Acquire write transaction before deciding absence; concurrent writers serialize or may encounter busy. |
| 12. Does a foreign key enforce both directions of the invariant? | No; it prevents new orphan children when enforced, not parents with no children. |
| 13. Does `with db:` automatically close a connection? | No. Explicit ownership/closing is required; transaction control depends on autocommit mode. |
| 14. Why does `db.commit()` not replace SQL COMMIT in this lab? | Python methods have no effect in selected autocommit=True mode; explicit SQL controls the active transaction. |
| 15. Does a 1-second busy timeout bound total execution time? | No; it controls lock waiting, not all I/O or processing time. |
| 16. What if the process fails after commit but before publishing the result? | Effect may be committed. Reconcile and replay original key/payload. |
| 17. What if a marker exists but no receipt? | State error; do not report replay or silently repair without reconciliation. |
| 18. Why must a checkpoint refer to committed progress? | A checkpoint advanced before commit can skip work; a lagging checkpoint can redeliver work. Stable item keys are needed. |
| 19. Can a local transaction make an HTTP side effect exactly once? | No; separate remote authority and commit boundary require a separate contract and reconciliation. |
| 20. What does a passing fault test establish? | The tested failure, recovery and invariants in a specific environment; not all crash modes or complete security. |

**Calculation challenge:** Starting empty, apply (A,4), (A,4), (B,0), reject (A,6), apply (C,4) and replay (B,0). Predict counts, total and applied/replay/conflict counts. Answer: 3 committed receipts, total 8, 3 applications, 2 replays, 1 conflict. If an additional D=2 commits but its output is lost, then the database contains four receipts totaling 10 even if the caller records failure. A successful replay of D changes the receipt count by zero.

## 15. AI-assisted coding verification and evidence discipline

AI-generated code often looks persuasive even when it incorrectly commits the marker early, catches a broad exception as replay, uses fresh IDs for each invocation, or uses an in-memory set in a persistent job. Ask for a contract and transaction timeline before asking for implementation. Do not send a real database, credentials, production records or private logs to an AI tool. Use synthetic fixtures only.

During review, trace every state-changing statement to its owning transaction, identify which failures can occur before and after commit, and check all return paths. Compare the SQL schema against the invariants; test that uniqueness and FK enforcement are actually active. Verify which Python sqlite3 transaction mode the code uses. Inspect tests for mock-only writes, missing state assertions, tests that change expected output after a defect, broad exception expectations, excessive skips and uncollected cases. Verify generated dependencies and source provenance as taught in M17.12. Do not run a generated command that deletes DB files or changes a real environment.

Create one holdout sequence before reading an AI-proposed implementation. For example, commit D1=0, inject failure for D2=100 after effect insertion, restart, retry D2, replay D1, then submit D2=99. Expected state: two markers and two effects with quantities 0 and 100; final conflict leaves both unchanged. Compute expected state independently and compare after each step. A green test suite alone is not mastery. Independently modify the implementation for a new namespace and defend every change, including its effect on previously stored keys and migrations. If you cannot identify why a failure test detects the defect without AI, return to the transaction and identity sections.

## 16. Completion evidence and mastery gate

A complete learner evidence packet should contain the following. Store only synthetic data and sanitized output. Record actual observed results separately from expected results; include tool versions, Python implementation, SQLite library version, OS, working directory ownership assumptions, relevant schema and transaction settings, test collection/results, red/green negative-control output and limitations. Use the shared curriculum evidence and test-plan templates if available. The lesson and author-side code review are not proof that you personally performed these tasks.

| Evidence ID | Mandatory lesson capability | Passing evidence |
|---|---|---|
| E04-01 | Define identity and idempotency | State diagram, replay/conflict policy and counterexample to determinism equivalence. |
| E04-02 | Implement validated request and payload encoding | Boundary cases and independent expected bytes/digest. |
| E04-03 | Persistent replay | Two actual separate processes, one marker and one effect, exact rows and statuses. |
| E04-04 | Conflict safety | Changed payload rejected and original state unchanged. |
| E04-05 | Atomic rollback and restart | Faults after marker and effect; persisted state unchanged; retry applies once. |
| E04-06 | Unknown outcome handling | Simulated result failure after commit, then replay; one effect persists. |
| E04-07 | Concurrency reasoning | Busy test and two-writer outcomes; explain limits and lock wait. |
| E04-08 | Security and operational reasoning | Threat/control/residual-risk table, no real credentials or uncontrolled files; safe diagnostics. |
| E04-09 | Independent work | Four exercises, mini-project acceptance checks, an unseen variation and verbal defence without AI. |
| E04-10 | Verification integrity | Exact collected tests, full result, deliberate defect failing for expected reason and restored green run; no weakened assertions. |

Capture runtime information with `python --version`, `python -c "import sqlite3; print(sqlite3.sqlite_version)"` and `python -m pytest --version`. Keep the exact command history and actual exit statuses. A test that has not run is unverified. If the environment lacks SQLite or pytest, mark the appropriate exercise blocked and remediate rather than reporting a pass. If a test depends on platform-specific lock or filesystem behavior, record the actual environment; a result on one OS does not imply portability. A passing lesson requires all critical behavioral and safety checks plus independent defence. An unresolved invariant or failed verification is NEEDS REWORK; unavailable prerequisite evidence is BLOCKED. Revisit M14/M09/M17 as necessary before advancing. The module completion gate and approved stage-level policy take precedence where applicable.

## 17. Key takeaways and downstream dependencies

- Idempotency concerns repeated intended effects under the same logical identity and compatible payload; it is not a guarantee of one execution, identical output, free retries or universal crash recovery.
- Store the operation identity with its business effect in the same local transaction; use persistent constraints, compare intent and verify actual committed state across attempts.
- Protect against false completion and duplicate effects, and remember that output publication has a separate failure boundary.
- Retry only within an explicit contract. Keep attempts, responses and committed effects distinct in logs, metrics and tests.
- The next file, `05-safe-file-writes.md`, develops safe publication of a derived report after the database transaction. Later File 09 adds bounded retry policies; File 11 addresses shutdown and partial-failure recovery; the module capstone combines these mechanisms with a runbook. Do not extend this specimen into a distributed system before mastering its single-node invariants.
